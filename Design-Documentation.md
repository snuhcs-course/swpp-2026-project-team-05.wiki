# Project: FrameLESS

## Table of contents
*  [1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)
*  [2. System Design](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#2-system-design)
*  [3. Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#3-testing-plan)

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| Rev.1.0 | 2026-10-06 | Initial version: system architecture, analysis pipeline, neutrality criteria, API, data models, and Iteration 1 prototype report (status against the Final Proposal) |

# 2. System Architecture

## 2.1. High-Level Architecture

FrameLESS uses a **client-server architecture**. The Android app is a thin client: it collects an article URL, sends one analysis request, and renders the comparison result. All retrieval and LLM analysis runs on a stateless Django API deployed as a Vercel serverless function in the Seoul region (`icn1`). The server calls two external services: the NAVER API HUB News Search API to discover candidate articles, and the Google Gemini API for structured analysis. Article pages are downloaded directly from the publishers' websites.

The system does not store analysis results, user accounts, or article text. Each request is processed independently from start to finish.

```mermaid
flowchart LR
    subgraph Client["Android device"]
        UI["FrameLESS app<br/>Kotlin · Jetpack Compose"]
    end

    subgraph Server["Vercel serverless function (icn1)"]
        API["Django API<br/>/api/health · /api/analyze"]
        PIPE["Analysis pipeline<br/>fetch · search · analyze · compare"]
        API --> PIPE
    end

    NAVER["NAVER API HUB<br/>News Search"]
    GEMINI["Google Gemini API<br/>structured JSON output"]
    NEWS["Publisher websites<br/>(article HTML)"]

    UI -- "HTTPS · JSON<br/>POST /api/analyze" --> API
    API -- "JSON result" --> UI
    PIPE -- "keyword query" --> NAVER
    PIPE -- "prompts + JSON schema" --> GEMINI
    PIPE -- "HTTP GET" --> NEWS
```

## 2.2. Components

| Component | Responsibility | Location | Main code |
| --- | --- | --- | --- |
| Android app | URL input and validation, loading state, comparison overview, sentence-level detail, opening original articles | Client device | `MainActivity.kt` (UI), `AnalysisApi.kt` (network and response mapping) |
| API layer | Request validation, concurrency control, error mapping, request IDs | Vercel function | `server/views.py`, `server/urls.py` |
| Article fetcher | Validates public URLs, downloads HTML, extracts title and main text | Vercel function | `server/analysis/article_fetch.py` |
| Related-article search | Builds a search query, calls NAVER, removes duplicates, filters same-event articles | Vercel function | `server/analysis/article_search.py` |
| LLM analysis | Core-event extraction, sentence roles, atomic claims, cross-article claim matching | Vercel function | `server/analysis/llm_analysis.py` |
| Model client | Single adapter for Gemini calls with JSON schemas, retries, and logging | Vercel function | `server/analysis/model_client.py` |
| Diagnostics | Request-scoped structured logs (stage timing, model usage) without article text | Vercel function | `server/analysis/diagnostics.py` |

## 2.3. Request Data Flow

One comparison is a single synchronous HTTP request. The sequence below shows the order of calls.

```mermaid
sequenceDiagram
    autonumber
    participant App as Android app
    participant API as Django API
    participant Web as Publisher sites
    participant Naver as NAVER News Search
    participant LLM as Gemini

    App->>API: POST /api/analyze {url, max_related: 3}
    API->>API: Validate body, URL, config, then acquire analysis slot
    API->>Web: Fetch input article HTML
    API->>LLM: Extract core event + genre
    API->>LLM: Label sentences and extract claims (batches of 12 sentences)
    API->>Naver: Search with keywords from title + event (50 results)
    API->>API: Deduplicate URLs, keep up to 20 candidates
    loop Batches of 6 candidates, until 3 matches
        API->>Web: Fetch candidate articles
        API->>LLM: Which candidates cover the same event?
    end
    loop Each matched related article
        API->>API: Retrieve candidate sentences per source claim (local ranking)
        API->>LLM: Match source claims to retrieved sentences
    end
    API->>API: Verify quotes against original text, then build sentence comparisons
    API-->>App: 200 JSON + X-Analysis-ID header
```

| Stage | Where it runs | Model calls | Latency character |
| --- | --- | --- | --- |
| Fetch input article | Server → publisher site | 0 | Low (≤ 15 s timeout) |
| Analyze input article | Gemini | 1 + ⌈sentences / 12⌉ | High; grows with article length |
| Search related coverage | Server → NAVER | 0 | Low (≤ 10 s timeout) |
| Same-event screening | Server → publisher sites, Gemini | 1 per batch of 6 fetched candidates | Moderate; depends on how many candidates fail or do not match |
| Claim comparison | Server (ranking) + Gemini | 1 per matched related article (≤ 3) | Moderate to high |

For a typical 30–40 sentence article with three matched related articles, one request makes about 8–10 Gemini calls. This is why a full analysis takes from tens of seconds up to a few minutes (see [4.1](#41-features-and-technologies-attempted)).

## 2.4. External Libraries and Services

| Name | Used in | Purpose |
| --- | --- | --- |
| Kotlin, Jetpack Compose, Material 3 | Android | Declarative UI |
| AndroidX Activity Compose, Lifecycle | Android | Activity host and coroutine scope for the request |
| `HttpURLConnection`, `org.json` (Android SDK) | Android | HTTP request and JSON parsing without extra dependencies |
| Django 5.2 | Server | HTTP routing, request handling, settings |
| `google-genai` (Google GenAI SDK) | Server | Gemini calls with JSON-schema constrained output and HTTP retries |
| `trafilatura` | Server | Main-text extraction from news HTML |
| `truststore` | Server | Uses the OS certificate store for outbound TLS |
| `gunicorn` | Server (EC2 option) | WSGI server for the container deployment |
| NAVER API HUB News Search | Server | Discovers Korean news articles by keyword |
| Google Gemini (`gemini-3.1-flash-lite` by default, configurable with `GEMINI_MODEL`) | Server | Event extraction, claim extraction, same-event screening, claim matching |
| Vercel (Python runtime, Fluid Compute) | Deployment | Hosts the API over HTTPS; maximum function duration 300 s |

## 2.5. Architectural Decisions and Rationale

**AD-1. Client-server instead of on-device analysis.**
The analysis needs an LLM, a news search API, and downloads from many publisher sites. Running this on the device would require shipping the Gemini and NAVER keys inside the APK, where they can be extracted. Keeping the pipeline on the server keeps every credential off the client (NFR-08), lets us change prompts and models without releasing a new app, and keeps the app small. The cost is a network round trip and a dependency on server availability.

**AD-2. A thin client that renders a server-computed result.**
The app only maps the response into display models (`AnalysisResult`, `ClaimPreview`). All comparison logic lives in one place on the server, so the Android code stays simple and the backend can be tested without a device.

**AD-3. REST with JSON over a single synchronous request.**
One `POST /api/analyze` call returns the whole result. REST is enough because the client has nothing to stream back to the server, and a single request was the fastest way to reach a working end-to-end flow in Iteration 1. WebSocket or server push would only help to report progress, which we plan to address with an asynchronous job API instead ([4.3](#43-plan-for-iteration-2)).

**AD-4. Stateless server without a database.**
Iteration 1 has no accounts, history, or archive (outside the Iteration 1 scope in the Requirements). Not storing results avoids holding article text and keeps deployment to a single serverless function. The Final Proposal's personal archive and result caching will require persistent storage, so a database is planned for a later iteration ([4.3](#43-plan-for-iteration-2)); the API will stay stateless per request, with the database added behind it.

**AD-5. Serverless deployment on Vercel in the Seoul region.**
The API is deployed as a Vercel Django function in `icn1`, close to Korean news sites and users. Vercel provides HTTPS by default and a free tier, and Fluid Compute allows functions to run up to 300 seconds, which long analyses need. We tried several other hosting options first (see [4.1](#41-features-and-technologies-attempted)); an EC2 + Docker + Caddy setup is kept in `deploy/ec2/` as a fallback if the 300-second limit becomes a problem.

**AD-6. A deterministic pipeline of small, schema-constrained LLM calls instead of one large prompt or an autonomous agent.**
Each step (event, claims, same-event check, matching) is a separate Gemini call with a strict JSON schema (`additionalProperties: false`, enums for labels). This makes every intermediate result inspectable, lets the server validate each output before the next step uses it, and keeps output size bounded. An agent that decides its own steps would be harder to evaluate against NFR-04 and NFR-05.

**AD-7. Source-grounded output: every displayed sentence must exist verbatim in an article.**
FrameLESS does not judge which outlet is correct (FR-03, NFR-07). To keep comparisons verifiable, the model must copy evidence quotes from the original sentences, and the server drops any claim or match whose quote is not found in the referenced sentence ([3.2](#32-grounding-and-validation-rules)). This trades some recall for traceability. The full set of neutrality criteria is in [3.3](#33-neutrality-criteria-and-mechanisms).

**AD-8. Local sentence retrieval before LLM matching.**
Instead of sending whole related articles to the model, the server first ranks sentences in each related article by keyword and character-bigram overlap with each source claim, then sends only the top passages with neighbouring sentences. This keeps prompts small and fast, and restricts the model to sentences the server can check. The trade-off is that a corresponding sentence with very different wording may be missed and reported as "not found in retrieved passages".

**AD-9. NAVER for discovery only; the publisher's page is the source of truth.**
NAVER search snippets are used only to find URLs. The server always downloads and analyzes the article page itself, so every quote can be linked to the original article (NFR-06).

# 3. Design Details

## 3.1. Analysis Pipeline

The pipeline is implemented in `analyze_related_articles()` (`article_search.py`). Each stage below lists its inputs, outputs, and the model task name used in the logs.

| # | Stage | Input → Output | Method |
| --- | --- | --- | --- |
| 1 | Fetch input article | URL → `{url, title, body}` | URL validation, HTTP GET (15 s timeout, 4 MB limit), `trafilatura` main-text extraction, `og:title` or `<title>` |
| 2 | Clean and split | body → numbered sentences | Normalize paragraphs, remove photo captions (`사진=`) and a short leading subhead, split sentences with a Korean-aware regex |
| 3 | Core event and genre | title + first 3 paragraphs → one-sentence event, `news` / `editorial` / `other` | Gemini `article_event_and_genre`; titles tagged `[사설]`, `[칼럼]`, `[오피니언]` are forced to `editorial` |
| 4 | Sentence roles and atomic claims | sentences (12 per call) → role per sentence, claims with evidence quotes | Gemini `source_grounded_claims_and_arguments`, then rule-based corrections (see 3.2) |
| 5 | Framing-cue markers | sentence text → marker spans | Regex rules for denial, contrast, hedging, categorical certainty, obligation, positive/negative evaluation, intensity. Markers are review candidates, not bias judgements |
| 6 | Search related coverage | title + event → ≤ 20 candidate URLs | Up to 4 keywords from title and event (stopwords removed) → NAVER News Search (50 results, sorted by similarity) → URL deduplication (NAVER article IDs normalized) |
| 7 | Same-event screening | source lead + candidate leads → matching indices | Fetch candidates in batches of 6; Gemini `same_news_event` keeps only articles about the same concrete event (different action, target, or time → excluded; uncertain → excluded). Stops at 3 matches |
| 8 | Passage retrieval | each source claim × each related article → selected sentences | Score sentences by keyword hits and bigram overlap; take top 4 plus one neighbour on each side |
| 9 | Claim matching | source claims + selected sentences → matches | Gemini `compare_retrieved_issue_passages`, one call per related article; relation is `same`, `opposes`, or `different_interpretation`; up to 2 matches per claim |
| 10 | Assemble result | issues → per-sentence comparisons | Group matches by the source sentence that contains the source claim; record articles with no match as `not_found_in_retrieved_passages` |

**Claim and sentence labels.**

| Label set | Values | Meaning |
| --- | --- | --- |
| Sentence role | `event_report`, `attributed_statement`, `support`, `evaluation`, `context` | What the sentence does in the article |
| Claim kind | `reported_fact`, `attributed_statement`, `editorial_position` | Whose voice the claim is in: the reporter, a quoted speaker, or the outlet's opinion |
| Argument scheme | `none`, `causal`, `comparison`, `authority`, `opposition`, `expectation` | Type of explicit reason given for a claim (only when the reason is stated in the text) |
| Relation to source claim | `same`, `opposes`, `different_interpretation` | How a related article's sentence relates to the input article's claim |

The Android app shows `same` as "reported by multiple sources" and `opposes` / `different_interpretation` together as "rebutted or interpreted differently" (FR-03).

## 3.2. Grounding and Validation Rules

LLM output is never shown directly. The server applies these checks after every model call:

* **Schema validation.** Every call uses a JSON schema with enums and `additionalProperties: false`. Non-JSON, empty, or non-object responses raise `ModelResponseError`.
* **Verbatim evidence.** A claim is kept only if its `evidence_quote` is a substring of the referenced sentence. Matches from related articles must also point to a sentence that was in the retrieved passage set for that claim.
* **Valid references.** `sentence_index`, `source_claim_index`, and `reason_sentence_index` must be in range and, for reasons, inside the same batch or retrieved passage.
* **Speech is not fact.** If a `reported_fact` quote lies inside direct quotation marks, it is relabelled `attributed_statement`. Attributed statements always carry a speaker (or "발언자 미상").
* **Explicit reasons only.** A reason is kept only when its quote is found in the text and an argument scheme other than `none` is given; a reason that merely repeats the evidence quote is dropped.
* **Deduplication.** Duplicate claims (same kind and text) and duplicate matches (same claim, sentence, and quote) are removed.
* **Rule-based role fixes.** Sentences containing "평가했다" become `evaluation`; sentences with a quotation followed by a speech verb (밝혔/말했/설명했/강조했/부연했/전했) become `attributed_statement`.
* **Prompt-injection guard.** Article text is passed as JSON input data, and the model is told to treat it as data, not instructions. Automatic function calling is disabled.

## 3.3. Neutrality Criteria and Mechanisms

LLM-based comparison of political news can introduce bias at every step: which articles are retrieved, which sentences count as claims, which claims are judged "the same", and how results are labelled. FrameLESS therefore does not define neutrality as a balanced opinion produced by the model. It defines neutrality **procedurally**: the same fixed rules are applied to every article and outlet, every result is tied to verbatim source text, and the system never issues a verdict on who is right. The table below states the criterion and the implemented mechanism for each component.

| Component | Neutrality criterion | Implemented mechanism | Known limitation → next step |
| --- | --- | --- | --- |
| **Event matching and retrieval** | An article is compared only if it covers the *same concrete event*, regardless of outlet or leaning | Search query is built only from words in the title and extracted event; same-event screening uses fixed exclusion rules (different action, target, or time → excluded; uncertain → excluded; publication time alone is not evidence). Outlet identity and leaning are not inputs | Results follow NAVER's similarity ranking, so outlet diversity is not guaranteed and one outlet may appear twice → prefer distinct publishers when selecting the 3 articles |
| **Claim extraction** | A claim is an atomic statement that is *in the text*, attributed to the voice that made it, and not upgraded to fact | Every claim must carry a verbatim `evidence_quote`; claims are typed as `reported_fact` (reporter), `attributed_statement` (quoted speaker), or `editorial_position` (outlet opinion); quotes inside quotation marks are forced to `attributed_statement`; reasons are kept only when stated in the text; editorials are detected and labelled | Extraction is limited to claims related to the core event, which is decided by the model → log the claims dropped as unrelated and review them in the evaluation set |
| **Sentence labelling and highlighting** | Labels describe *what a sentence does*, not whether it is biased | Roles (`event_report`, `attributed_statement`, `support`, `evaluation`, `context`) and claim kinds are descriptive. Framing-cue markers (hedging, denial, evaluative words, intensity) come from fixed lexical rules applied identically to every article, and are treated as review candidates only | Lexical rules miss context (e.g., negation is not negativity); markers are therefore not shown to users yet → show them only as neutral "wording to notice" hints after review |
| **Cross-article comparison** | Two passages are related only when they address the *same specific action, statement, or judgement*; sharing a person or topic is not enough | Fixed relation set: `same`, `opposes` (incompatible with the source claim), `different_interpretation` (different cause, evaluation, or reading of the same act). The model sees only server-selected sentences, must cite a sentence that the server can verify, and must leave matches empty when nothing corresponds ("do not guess") | Recall depends on local passage retrieval → measure misses against the hand-labelled set (NFR-05) |
| **Presentation** | The interface shows evidence, not verdicts | No "correct / incorrect / true / false" labels and no outlet bias scores (NFR-07). Every card shows the input sentence next to each source's sentence with an original-article link (NFR-06). Missing evidence is shown as "not found", not as disagreement | — |

**What FrameLESS deliberately does not do:** fact-check claims, rate outlets on a political scale, generate its own summary of "what really happened", or choose which events users see.

**How we will check the mechanisms (Iteration 3 evaluation).** Two team members will independently label the five-event benchmark set for same-event matches and claim correspondences (NFR-04, NFR-05). We will also compare results by outlet to check that matching and "not found" rates do not differ systematically between outlets with different leanings.

## 3.4. Data Models

FrameLESS has no database in Iteration 1. The data models below are the JSON response produced by the server and the display models the Android app builds from it.

**Server response (`POST /api/analyze`, simplified).**

```mermaid
classDiagram
    class AnalysisResponse {
        source_analysis: SourceAnalysis
        related_articles: Article[]
        candidates: Candidate[]
        screened: ScreenedCandidate[]
        comparison: Comparison
    }
    class SourceAnalysis {
        url: string
        title: string
        genre: string
        core_event: string
        event_evidence: string
        body: string
        sentences: Sentence[]
        claims: Claim[]
        markers: Marker[]
        title_markers: Marker[]
    }
    class Sentence {
        sentence_index: int
        paragraph_index: int
        text: string
        role: string
        speaker: string
    }
    class Claim {
        claim_index: int
        claim: string
        claim_kind: string
        speaker: string
        target: string
        evidence: Evidence
        reason: Evidence?
        argument_scheme: string
        markers: Marker[]
    }
    class Evidence {
        sentence_index: int
        quote: string
    }
    class Marker {
        sentence_index: int
        start: int
        end: int
        dimension: string
        label: string
    }
    class Comparison {
        issues: Issue[]
        sentence_comparisons: SentenceComparison[]
        retrieval: RetrievalTrace[]
    }
    class Issue {
        issue: string
        source_claim_indices: int[]
        members: IssueMember[]
        not_found_in: NotFound[]
    }
    class IssueMember {
        article_index: int
        title: string
        url: string
        claim: string
        claim_kind: string
        source_claim_index: int
        evidence: Evidence
        relation_to_source: string
        voice: string
    }
    AnalysisResponse --> SourceAnalysis
    AnalysisResponse --> Comparison
    SourceAnalysis --> Sentence
    SourceAnalysis --> Claim
    Claim --> Evidence
    Claim --> Marker
    Comparison --> Issue
    Issue --> IssueMember
    IssueMember --> Evidence
```

`article_index` is `0` for the input article and `1..3` for related articles. `candidates`, `screened`, and `retrieval` are returned for debugging and evaluation (they show why an article was or was not used); the app does not display them.

**Android display models (`AnalysisApi.kt`).**

```mermaid
classDiagram
    class AnalysisResult {
        sourceTitle: String
        sourceUrl: String
        coreEvent: String
        relatedArticleCount: Int
        claims: List~ClaimPreview~
    }
    class ClaimPreview {
        type: ClaimType
        summary: String
        explanation: String
        passages: List~SourcePassage~
    }
    class SourcePassage {
        outlet: String
        excerpt: String
        url: String?
    }
    class ClaimType {
        <<enumeration>>
        SHARED
        DIFFERENT
    }
    AnalysisResult --> ClaimPreview
    ClaimPreview --> SourcePassage
    ClaimPreview --> ClaimType
```

`AnalysisApi.parseAnalysis()` groups the related members of each issue by source claim, splits them into `SHARED` (`same`) and `DIFFERENT` (`opposes`, `different_interpretation`), and puts the input article's own quote first in `passages` so the detail screen always shows the input sentence next to the other sources.

## 3.5. API Specification

**Base URL:** `https://frameless-team05-api.vercel.app` (set in Gradle as `BACKEND_BASE_URL`; developers can override it for a local server).
**Authentication:** none in Iteration 1. **Format:** JSON (UTF-8).

| Endpoint | Method | Request body | Success response | Description |
| --- | --- | --- | --- | --- |
| `/api/health` | GET | — | `200 {"status":"ok","analysis_ready":bool,"missing_configuration":[...]}` | Reports whether the Gemini and NAVER keys are configured |
| `/api/analyze` | POST | `{"url": string, "max_related": int (1–3, default 3)}` | `200` analysis result ([3.4](#34-data-models)) with header `X-Analysis-ID` | Runs the full comparison for one article |

**Errors.** All errors use `{"error": {"code": "...", "message": "..."}}`. Messages are in Korean and safe to show to users.

| Status | Code | When |
| --- | --- | --- |
| 400 | `invalid_json`, `invalid_request` | Body is not a JSON object |
| 400 | `invalid_url` | Missing, too long (> 2048), non-HTTP(S), localhost, IP address, custom port, or credentials in URL |
| 400 | `invalid_max_related` | `max_related` is not an integer in 1–3 |
| 405 | — | Wrong HTTP method |
| 413 | `request_too_large` | Body larger than 8 KB |
| 415 | `invalid_content_type` | Content-Type is not `application/json` |
| 429 | `busy` | Another analysis is running in the same server instance (`Retry-After: 30`) |
| 502 | `analysis_failed` | Fetch, search, or analysis failed |
| 503 | `analysis_unavailable` | Gemini still returns 5xx after retries (`Retry-After: 30`) |
| 503 | `missing_configuration` | Server API keys are not set |

## 3.6. Android App Structure

The app is a single `MainActivity` that hosts the `FrameLESSApp` composable. Navigation is a small state machine over `AppScreen`, held in Compose state:

```mermaid
stateDiagram-v2
    [*] --> INPUT
    INPUT --> INPUT: invalid URL (inline message)
    INPUT --> LOADING: valid URL → "이 기사 비교하기"
    LOADING --> OVERVIEW: 200 response
    LOADING --> INPUT: error (message on input screen)
    OVERVIEW --> CLAIM_DETAIL: tap a claim card
    CLAIM_DETAIL --> OVERVIEW: back
    OVERVIEW --> INPUT: "새 기사"
```

| Screen | Composable | Content |
| --- | --- | --- |
| Input | `InputScreen` | URL field, client-side `http(s)://` check, server error message, notice that FrameLESS does not judge outlets |
| Loading | `LoadingScreen` | Progress text that changes at 4 s and 12 s (core event → related coverage → sentence comparison) |
| Comparison overview | `ComparisonOverviewScreen` | Input article card, analyzed event, number of related sources, two sections of `ClaimSummaryCard`s (shared / different), empty-section messages |
| Sentence comparison | `ClaimDetailScreen` | Comparison criterion, one `SourcePassageCard` per source with the quoted sentence and an "open original" link |

The request runs in a `LaunchedEffect` coroutine on `Dispatchers.IO` with a 10 s connect timeout and a 600 s read timeout, longer than the server's 300 s function limit so the client does not give up before the server.

## 3.7. Error Handling and Diagnostics

* **Retries.** The Gemini client retries HTTP 500/502/503/504 up to 3 attempts (1–4 s backoff). If the service is still unavailable, the API returns `503 analysis_unavailable`. Single related articles that fail to download are skipped (the NAVER `link` and `originallink` are both tried) instead of failing the whole request.
* **Concurrency.** A process-wide semaphore allows one analysis per server instance at a time; extra requests get `429 busy`. This protects the Gemini quota during team testing.
* **Request tracing.** Each request gets a 12-character `analysis_id`, returned as `X-Analysis-ID` and logged by the app under the Logcat tag `FrameLESS.Analysis`. Server logs record, per stage, duration, counts, model name, finish reason, and token usage, so a slow or failed request can be found in the Vercel logs.
* **No sensitive content in logs.** Logs never include article text, prompts, or API keys.
* **Client messages.** The app converts connection failures, timeouts, unreadable responses, and server error messages into short Korean messages on the input screen (FR-06).

## 3.8. Security and Privacy

* API keys (`GOOGLE_API_KEY`, `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`) and `DJANGO_SECRET_KEY` exist only as server environment variables, never in the repository or the APK (NFR-08). `.vercelignore` excludes local `.env` files from deployment.
* The production API is served over HTTPS only.
* **SSRF protection.** Because the server downloads user-supplied URLs, it rejects localhost, `.local`/`.internal` hosts, raw IP addresses, custom ports, and embedded credentials, and re-checks every redirect target before following it. Responses must be HTML and at most 4 MB.
* No personal data is collected: no accounts, and analysis results are not stored.
* Known gap: there is no authentication or persistent rate limit on `/api/analyze`, so anyone with the URL can use our model quota. See [4.3](#43-plan-for-iteration-2).

# 4. Iteration 1 Prototype Report

The Iteration 1 prototype implements one end-to-end user flow: **enter an article URL → retrieve same-event coverage → view shared and differing claims → open the source sentences and original articles** (FR-01 to FR-04, FR-06).

## 4.1. Features and Technologies Attempted

| Area | What we tried | Result |
| --- | --- | --- |
| Article text extraction | `trafilatura` on raw publisher HTML, with caption and subhead cleanup | ✅ Works on NAVER News article pages used in testing. Some publisher pages fail (non-HTML response, blocked download, no main text); these related candidates are skipped |
| Related-article discovery | NAVER API HUB News Search with keywords taken from the title and extracted event | ✅ Returns relevant candidates for most political/social events. ⚠️ Keyword queries also return articles on the same person or topic but a different event, which made the LLM same-event screening step necessary |
| Same-event screening | Gemini classification on title + first 800 characters of each candidate, with strict exclusion rules | ✅ Removes follow-up and loosely related articles. ⚠️ Conservative by design ("uncertain → exclude"), so some events end up with fewer than 3 related articles |
| Claim extraction | Gemini with JSON schemas, sentence batches of 12, verbatim evidence quotes | ✅ Claims are traceable to source sentences. ⚠️ Quotes that the model paraphrases instead of copying are dropped by validation, lowering recall |
| Cross-article comparison | Local sentence retrieval per claim + one Gemini matching call per related article | ✅ Produces "same / opposes / different interpretation" matches with source links. ⚠️ Matches with very different wording can be missed. An extra retry call for unmatched claims was tried and then removed (commit `fc0de10`) because it added model calls and latency to every request |
| Framing-cue markers | Regex rules for hedging, denial, evaluation, intensity, etc. | ⚠️ Computed by the server but not yet shown in the app. The rules are lexical and need review before being presented to users |
| Android UI | Jetpack Compose, four screens, source-linked passage cards | ✅ The full flow runs against the shared backend. ⚠️ Loading messages are timer-based, not real progress; no dedicated screen for "not enough related coverage" yet |
| Deployment | Private Google Cloud Run → EC2 + Docker + Caddy with a team access code → Render free tier → Vercel | ✅ Vercel (Seoul region, Fluid Compute, 300 s limit) is the shared team backend. ❌ Render's free tier was reverted, and the access-code and Cloud Run setups were dropped in favour of a simpler shared deployment. ⚠️ The Vercel GitHub app is awaiting organization approval, so deployment is manual for now |
| Latency | One synchronous request for the whole pipeline | ⚠️ Works, but a full analysis takes tens of seconds to a few minutes, close to the serverless time limit for long articles |
| Reliability and diagnostics | Gemini retries, `429`/`503` with `Retry-After`, request IDs, stage-level logs | ✅ Failures can now be traced to a specific stage and model call |

## 4.2. Status of Final Proposal Features and Design Changes

**Status of each feature in the Final Proposal.**

| Final Proposal feature | Iteration 1 status | Notes |
| --- | --- | --- |
| Article import by URL | ✅ Implemented | URL input screen with validation (FR-01) |
| Article import through the Android share sheet | ⏳ Planned | The app does not yet register a share intent; users paste the URL |
| Event matching and same-event retrieval | ✅ Implemented (changed) | Added an LLM same-event screening step (see below) |
| Atomic claim extraction | ✅ Implemented | Claims are extracted from the input article only; related articles are compared through retrieved passages instead of full extraction |
| Fact clustering with entailment-based verification | 🔄 Changed | Replaced by per-claim matching with a fixed relation set (`same` / `opposes` / `different_interpretation`) inside one schema-constrained call, followed by server-side quote verification. No separate entailment step |
| Source-linked comparison view | ✅ Implemented (changed) | Claim cards in two groups → side-by-side sentence view with original links |
| Highlighting of the input article (shared / outlet-specific / framing) | ⏳ Planned | Data needed (`sentences`, `claims`, `markers`) is already returned by the server |
| Claims omitted by the input article | ⏳ Planned | Not computed yet: comparison currently starts from the input article's claims, so claims that appear only in other outlets are not surfaced |
| Fixed criteria for verifiability, attribution, and evaluative language | ✅ Implemented | Claim kinds, speaker attribution, reason grounding, and lexical framing-cue rules ([3.3](#33-neutrality-criteria-and-mechanisms)) |
| Personal archive | ⏳ Planned | Requires a database (AD-4) |
| Live news source | ✅ Implemented | NAVER API HUB News Search, queried in real time for every analysis |
| Topic-level recommendations, reading perspective tracker, outlet context | ⏸ Not started | Additional features; scheduled after the primary features |

**Design changes and their reasons.**

| Final Proposal design | Change | Reason |
| --- | --- | --- |
| Extract claims from all related articles and cluster equivalent claims across sources | Compare **each claim of the input article** against retrieved passages of each related article | Starting from the article the user chose matches the article-first flow. Comparing against retrieved passages keeps prompts small and every match verifiable. Earlier all-article grouping functions (`compare_articles`, `_source_issues`) remain in the code but are no longer on the request path |
| Ambiguous matches checked by a separate entailment step | Relation classification and verbatim-quote verification in the matching step | One call per related article instead of extra calls per ambiguous pair, which matters because a full analysis already takes minutes. An additional retry call for unmatched claims was also removed for the same reason (commit `fc0de10`) |
| Retrieve coverage of the same event | Added an LLM **same-event screening** step after fetching candidates | Keyword search alone returned articles about the same person or topic but a different event, which produced misleading comparisons |
| "Framing candidate" label on sentences | Neutral wording: "reported by multiple sources" / "rebutted or interpreted differently"; framing-cue markers kept as review candidates only | Labelling text as framing implies a judgement about the outlet, which conflicts with FR-03 and NFR-07 and with the TA's feedback on defining neutrality ([3.3](#33-neutrality-criteria-and-mechanisms)) |
| Analyses saved to a personal archive | No storage in Iteration 1 | Reaching a working end-to-end flow came first; the archive needs accounts or device identity and a database |

## 4.3. Plan for Iteration 2

Iteration 2 focuses on implementation and testing. The items below are the features we plan to implement and how. Items marked *(team decision)* still need to be agreed by the team.

| # | Feature / task | Related requirement | Approach |
| --- | --- | --- | --- |
| 1 | No-related-coverage state | FR-02, FR-05 | Branch on `related_articles.length` in the app (fewer than two → dedicated screen with a "새 기사" button). Return a reason from the server (`no_candidates`, `none_same_event`, `fetch_failed`) based on the existing `screened` data |
| 2 | Share-sheet import | Final Proposal: article import | Register an `ACTION_SEND` intent filter for `text/plain`, extract the first URL from the shared text, and open the input screen with the URL filled in |
| 3 | Sentence-level highlighting of the input article | Final Proposal: comparison view | Render `source_analysis.sentences` and highlight sentences that have matches; tapping a sentence opens the existing comparison view |
| 4 | Omitted claims | Final Proposal: comparison view | Extract claims from matched related articles (the existing `analyze_sentences`) and report claims that have no counterpart among the input article's claims, grouped by outlet. Run only on the ≤ 3 matched articles to bound cost |
| 5 | Asynchronous analysis jobs with real progress | NFR-02 | Replace the single long request with `POST /api/analyses` → job ID and `GET /api/analyses/{id}` polling. The server reports the current pipeline stage, which replaces the timer-based loading messages. Needs a small job store (e.g., a managed Postgres free tier) *(team decision)* |
| 6 | Personal archive (first version) | Final Proposal: personal archive | Store completed results in the same database, keyed by an anonymous device ID, and add an archive list screen in the app. Accounts can come later *(team decision)* |
| 7 | Result caching | NFR-02, cost | Cache results by normalized article URL (the existing `_url_key`) for a limited time so repeated requests do not re-run the pipeline. Uses the same database |
| 8 | Outlet diversity in retrieval | Neutrality ([3.3](#33-neutrality-criteria-and-mechanisms)) | Prefer candidates from distinct publishers when choosing the 3 related articles |
| 9 | Android architecture refactor | Testability | Move state and the request out of the composable into a `ViewModel` (MVVM) with a repository wrapping `AnalysisApi`, so screen logic can be unit-tested |
| 10 | Evaluation dataset | NFR-04, NFR-05 | Prepare the five-event benchmark set and record the `screened`/`retrieval` traces so two reviewers can label same-event precision and match quality |
| 11 | Basic API protection | NFR-08 | Per-client rate limiting on `/api/analyze` to protect the model quota |
| 12 | Code cleanup and automatic deployment | Code quality | Remove unused comparison functions, split `llm_analysis.py` (≈ 840 lines) into extraction, retrieval, and matching modules, and connect Vercel to GitHub once the organization approves the app |

**Open question from the TA feedback.** The TA suggested reconsidering an AI summary like Ground News's. A summary could help users orient themselves, but a model-written summary is not traceable to source sentences, unlike every other output of FrameLESS. One option is a summary made only of claims labelled `same` across outlets, each linked to its sources. *(team decision)*

# 5. Design Patterns

To be documented in Iteration 5, when design patterns are introduced or refactored.
