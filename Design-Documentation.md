# Project: FrameLESS

## Table of contents

* [1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)
* [2. System Design](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#2-system-design)
  * [2.1. System Architecture](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#21-system-architecture)
  * [2.2. Components and Technologies](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#22-components-and-technologies)
  * [2.3. Main Request Flow and Latency](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#23-main-request-flow-and-latency)
  * [2.4. Comparison Method](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#24-comparison-method)
  * [2.5. Evidence Validation and Partial Results](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#25-evidence-validation-and-partial-results)
  * [2.6. Data Models and API](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#26-data-models-and-api)
  * [2.7. Android App](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#27-android-app)
  * [2.8. Design Decisions and Neutrality](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#28-design-decisions-and-neutrality)
  * [2.9. Security and Privacy](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#29-security-and-privacy)
* [3. Iteration 2 Status and Next Steps](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#3-iteration-2-status-and-next-steps)
* [4. Design Patterns](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#4-design-patterns)
* [Appendix. Iteration 1 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-1-design-history)

Testing plans and results are in the separate **Testing Documentation** page.

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| Rev.1.0 | 2026-10-06 | Initial architecture, analysis design, API, data models, and prototype report |
| Rev.1.1 | 2026-10-09 | Aligned claims with the Iteration 1 code and requirements; separated design, testing, and status |
| Rev.1.2 | 2026-10-09 | Clarified the NFR-02 timing target; made comparison-methodology research the first priority |
| Rev.2.0 | 2026-10-21 | Replaced the Iteration 1 flow with the full-text Reader pipeline (v2): rubric-based comparison (A–G, I1), search fallbacks, OpenRouter model routing, shared PostgreSQL result cache, MVVM Android app, partial-result states. Moved testing to the Testing Documentation. Kept Iteration 1 as an appendix |
| Rev.2.1 | 2026-10-23 | Updated the design to reflect the integrated login and analysis history, Reader evidence rules, API behavior, and current implementation status. |

This revision describes code revision [`07586b0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/07586b0f4a78ef08580379666e2abed60743c80d) (`main`, 2026-10-21).

# 2. System Design

## 2.1. System Architecture

FrameLESS is an Android app backed by a Django API deployed as a Vercel function in the Seoul region (`icn1`). A user signs in, submits a Korean news article URL, or reopens a recent analysis. The server downloads the article, finds other articles about the same event, and returns the **extracted text** of the input article with sentence-level links to corresponding sentences in up to three related articles. Where a wording difference is verified, the link carries an A–G category from the team's comparison rubric. Source content that the verified comparison set does not cover can carry an I1 ★.

The system keeps a client-server structure. All model calls, search calls, and API keys stay on the server. A short-lived PostgreSQL cache (Supabase, Seoul) lets Vercel instances reuse a finished result for the same URL and settings.

```mermaid
flowchart LR
    APP["Android app<br/>Kotlin · Compose · MVVM"] -->|"HTTPS / JSON<br/>POST /api/analyze"| API["Django API<br/>Vercel · icn1"]
    API -->|"Reader result<br/>X-Analysis-ID"| APP
    API <-->|"result cache<br/>5 min / 1 min"| DB[("PostgreSQL<br/>Supabase")]
    API --> PIPE["v2 analysis pipeline"]
    PIPE -->|"news search"| NAVER["NAVER API HUB"]
    PIPE -->|"fallback search"| WEB["OpenRouter Exa ·<br/>Google grounded search"]
    PIPE -->|"article HTML"| SITES["News article websites"]
    PIPE -->|"structured JSON calls"| LLM["Gemini via OpenRouter"]
```

## 2.2. Components and Technologies

| Component | Responsibility | Main code |
| --- | --- | --- |
| Android UI | URL import, loading, Reader screen, legacy comparison screen | `ui/FrameLESSApp.kt`, `ui/screens/*` |
| Android state | Screen state, user actions, request lifecycle | `ui/viewmodel/AnalysisViewModel.kt`, `ui/state/AnalysisUiState.kt` |
| Android account and history | Login state, account session, recent-analysis list and detail requests | `ui/viewmodel/AuthViewModel.kt`, `data/AuthRepository.kt`, `data/AnalysisHistory.kt` |
| Android data | HTTP request, response parsing, offset validation | `data/AnalysisApi.kt`, `data/AnalysisModels.kt` |
| Django API | Request validation, cache lookup, one analysis slot per process, error mapping, request ID | `server/views.py` |
| Result cache | Store and reuse final API responses for a short time | `server/result_cache.py`, `server/models.py` |
| Pipeline orchestrator | Stage order, time budget, partial-failure policy, safe logs | `server/analysis/v2/pipeline.py` |
| Retrieval | Public-URL checks, body extraction, search with fallbacks | `v2/article_fetch.py`, `v2/article_input.py`, `v2/article_search.py` |
| Candidate selection | Rank candidates from metadata, verify same event from full bodies, choose displayed articles | `v2/llm_analysis.py`, `v2/comparison_selection.py`, `v2/display_selection.py` |
| Reader analysis | Source content units, full-text alignment, A–G review, I1 absence review | `server/analysis/reader_analysis.py` |
| Response contract | Convert results to UTF-16 offsets and the Android response | `server/analysis/reader_contract.py`, `server/analysis/v2_adapter.py` |
| Rubric (I1–I5 cards) | Article-level information-difference analysis used by the legacy comparison screen | `v2/rubric_analysis.py` |
| Model client | OpenRouter / Gemini JSON clients, schema requests, retries, metrics | `v2/model_client.py` |

**Technologies.** Android: Kotlin, Jetpack Compose, Material 3, `ViewModel`, `HttpURLConnection`, `org.json`. Server: Python, Django 5.2, `trafilatura` and `lxml` (extraction), `jsonschema` (output validation), `psycopg` (PostgreSQL), `google-genai`. Models: `google/gemini-3.8-flash` for semantic judgments and `google/gemini-3.1-flash-lite` for metadata ranking, through OpenRouter. Direct Gemini is used only when OpenRouter is not configured. Models can be overridden by environment variables. GitHub Actions is configured to run Django checks and tests with a coverage gate, Android JVM tests, lint, and an APK build on pull requests; the latest run completed the Django job but stopped during Android compilation (see Testing Documentation).

`FRAMELESS_PIPELINE=v2` is the default. The Iteration 1 pipeline (`v1`) remains only to reproduce Iteration 1 locally. The server refuses `v1` in production, because its fetch path does not pin checked public IP addresses.

## 2.3. Main Request Flow and Latency

One analysis is still one synchronous `POST /api/analyze` request.

```mermaid
sequenceDiagram
    autonumber
    participant App as Android app
    participant API as Django API
    participant DB as Result cache
    participant Web as Article websites
    participant Search as NAVER and fallbacks
    participant LLM as Gemini via OpenRouter
    App->>API: POST /api/analyze {url, max_related: 3}
    API->>DB: Look up URL and settings key
    alt cache hit
        DB-->>API: Stored result
        API-->>App: JSON result, X-Analysis-Cache HIT
    else cache miss
        API->>API: Acquire analysis slot
        API->>Web: Fetch and segment input article
        API->>LLM: Source event and search plan
        API->>Search: Candidate metadata (NAVER first)
        API->>LLM: Rank candidates from metadata
        loop Up to four verifications at a time
            API->>Web: Fetch candidate body
            API->>LLM: Same event, mention, or different event
        end
        API->>API: Select up to three displayed articles
        API->>LLM: Source content units, then full-text alignment per article
        API->>LLM: A–G review of verified pairs and I1 absence review
        API->>API: Validate quotes and offsets, build Reader response
        API->>DB: Save success (5 min) or partial (1 min)
        API-->>App: JSON result, X-Analysis-ID
    end
```

**Time budget.** An uncached analysis has a soft deadline of 240 seconds inside Vercel's 300-second function limit. Stages reserve time for later stages, and slow verification calls are detached at the cutoff. A deadline cannot cancel a network call or SDK retry that has already started. Android uses a 600-second read timeout.

**Concurrency changes for latency.** Source analysis overlaps with candidate verification. Candidate bodies are prefetched, up to four verification calls run at once, and the three displayed articles are aligned concurrently.

**Measured latency.** NFR-02 requires at least 8 of 10 prepared requests to reach a terminal state within 120 seconds. Production requests recorded during Iteration 2 took about 119–245 seconds of server time (see the Testing Documentation for the runs and conditions). The team has not completed a ten-run measurement, so the requirement remains **unverified**; several observed requests exceeded 120 seconds. The cache only helps repeated requests for the same URL within its lifetime. It does not shorten the first analysis.

## 2.4. Comparison Method

Iteration 2 replaced the Iteration 1 claim-to-passage matching with the team's comparison rubric (criteria table v0.2; pipeline rubric version `0.2.1`). The rubric distinguishes **information differences** (I1–I5: inclusion/omission, placement, background, speculation, and voice selection) from **expression differences** (A–G). The current Reader path displays A–G and I1; I2–I5 remain in the legacy comparison path.

The following summary records the operational A–G questions used by the Reader implementation. Examples are illustrative, not a word-level scoring list; the whole matched passage and its source evidence determine whether a mark is supported.

| Code | Comparison question |
| --- | --- |
| A - Reporting verbs | Does the reporting verb add an attitude toward the truth or force of the reported statement? Neutral verbs such as 말했다, 밝혔다, and 설명했다 are not marked by themselves. |
| B - Naming a statement | Does the article label the same statement differently, for example as an 입장, 주장, 해명, or 엄포? |
| C - Action or event predicate | Does the action verb add intent, illegality, or coercion beyond the shared event description? |
| D - Degree or quantity | Do modifiers change the intensity or amount on the same scale, rather than merely reporting different numbers? |
| E - Evaluation or emotion | Does one wording add a judgment or emotional evaluation not present in the matched wording? |
| F - One-sided naming | Is the term associated mainly with one side of the dispute, rather than an established proper or official name? If that cannot be grounded, withhold the mark. |
| G - Modality or certainty | Does the wording change uncertainty, certainty, or the category imposed on the event? |

Baseline selection and the evidence needed to call a term one-sided under F remain unresolved rubric questions. These limits are visible in the Reader method and are not treated as validated judgments; human evaluation is still pending.

| Stage | Method | Main limitation |
| --- | --- | --- |
| Input article | Validate URL; fetch HTML; extract body with publisher-specific layout handling (NAVER, YTN, Yonhap, The Fact) or the general extractor; record sentence and paragraph offsets | The text is the extracted body, not the publisher's exact layout. Some pages block downloads |
| Event and search plan | Model reads title and lead; writes the central event and search queries; quotes are checked against the source | The generated event wording can still be inaccurate |
| Discovery | NAVER News Search (one retry on transient errors). If NAVER fails or returns nothing usable, OpenRouter Exa web search and, if enabled, Google grounded search nominate URLs from structured citations | Search results are candidates only. Ranking may favor some publishers |
| Candidate verification | Rank by metadata, then read each candidate's full body. Classify as same event, incidental mention, different event, or uncertain. Refill from remaining candidates when needed | Conservative screening may leave fewer than three articles |
| Displayed articles | Choose up to three verified same-event articles; remove near-duplicate full texts and prefer other publishers when available | If no external publisher is verified, same-publisher articles may remain as a fallback; this does not establish newsroom independence |
| Source content units | Classify the event scope of **every** source sentence. Split central-event sentences and directly connected supporting sentences (circumstances, evidence, consequences, reactions) into content units | Unit boundaries are model judgments |
| Full-text alignment | For each displayed article, scan the whole extracted body for each unit: `same`, `refutes`, `reframes`, `related_only`, `absent`, `uncertain` | The model can assign a wrong relation |
| A–G review | Only verified `same` / `reframes` pairs are reviewed for wording differences. Neutral reporting verbs (for example 말했다, 설명했다) are not marked as A | Category meaning needs human evaluation |
| I1 ★ | A source unit gets ★ only after at least two distinct, fully reviewed comparison texts and a successful separate absence review. Near-duplicate texts are grouped; selection prefers other publishers, but may use same-publisher articles as a fallback when no external publisher is verified. `same`, `refutes`, and `reframes` all count as covered | This is evidence about the reviewed texts in this result, not all news coverage or guaranteed editorially independent reporting |

## 2.5. Evidence Validation and Partial Results

**Validation.** Every model response is validated against a local JSON Schema (`jsonschema`). Quotes must exist at the stated offsets of the extracted body, and sentence and unit references must be in range. Truncated model output is retried in smaller batches; items that still fail are kept as `unverified` and are never turned into an I1 absence. Search snippets and model-written text are never accepted as article evidence. Article text is passed to the model as data, with an instruction to ignore instructions inside it. This reduces, but does not remove, prompt-injection risk.

**Result states.** The response distinguishes a finished "no match" from unfinished work.

| Field | Values |
| --- | --- |
| `execution_status` | `success`, `partial`, `failed` |
| `comparison_status` | `available`, `no_matches` (search and verification ran but found nothing), `unavailable`, `not_requested` |
| `reader.coverage` | e.g. `all_source_sentences_reviewed` |
| `reader.i1_status` | e.g. `complete`, `partial`, `withheld`, `not_computed` |

**Failure policy.**

| Failure | Behavior |
| --- | --- |
| Input article fetch or source analysis | Request fails (no evidence base) |
| Some search queries or candidate fetches | Keep verified results; mark `partial` |
| Source content units | Keep verified articles; withhold highlights and ★ |
| Alignment of one related article | Withhold that article; keep the others; exclude it from the I1 denominator |
| A–G review | Keep verified pairs; withhold unverified markers |
| I1 absence review | No ★; record incomplete `i1_status` |
| Android contract conversion | Return a fixed error code instead of an invalid success |

## 2.6. Data Models and API

**Persistent data.** The server uses a short-lived cache and account-based analysis history.

| Model | Purpose and stored data |
| --- | --- |
| `CachedAnalysis` (`frameless_cached_analysis`) | Reuses a completed API response for a short time. Successful results expire after 5 minutes and partial results after 1 minute. The cached JSON includes extracted article text. |
| `UserAccount` (`frameless_user_account`) | Stores the account name and password hash. |
| `AuthSession` (`frameless_auth_session`) | Stores a SHA-256 digest of the opaque bearer token and its expiry; sessions expire after 30 days. |
| `AnalysisRecord` (`frameless_analysis_record`) | Stores a signed-in user's latest usable result for each source URL, including the full response JSON, article title, status, and timestamps. The recent-history endpoint returns up to 50 records. |

The cache key includes the source URL, `max_related`, an analysis-code fingerprint, model settings, and search settings. Only `available` or `no_matches` comparison results are cached. If the database is not configured or fails, analysis can run without the cache. Account history is separate from this cache and does not currently have an automatic expiry or a user-facing deletion endpoint.

**Response model (simplified).**

```mermaid
classDiagram
    class AnalysisResponse {
        source_analysis
        related_articles
        comparison
        analysis_status: AnalysisStatus
        reader: Reader
        rubric
    }
    class AnalysisStatus {
        execution_status: string
        comparison_status: string
    }
    class Reader {
        version: string
        offset_unit: utf16
        coverage: string
        i1_status: string
        source_article: ReaderArticle
        related_articles: ReaderArticle[]
        pairs: Pair[]
        highlights: Highlight[]
        i1_stars: I1Star[]
        article_failures
        warnings
    }
    class ReaderArticle {
        article_id: string
        title: string
        url: string
        publisher: string
        body: string
        sentences: Sentence[]
    }
    class Highlight {
        source_sentence_id: string
        categories: string[]
        pairs: Pair[]
    }
    class Pair {
        pair_id: string
        article_index: int
        relation: string
        source_span: Span
        related_span: Span
        expression_differences: ExpressionDifference[]
    }
    class I1Star {
        source_sentence_id: string
        unit_ids: string[]
        source_span: Span
        checked_article_count: int
        label: string
    }
    AnalysisResponse --> AnalysisStatus
    AnalysisResponse --> Reader
    Reader --> ReaderArticle
    Reader --> Pair
    Reader --> Highlight
    Reader --> I1Star
    Highlight --> Pair
```

`pairs` holds every verified sentence pair. `highlights` groups only the pairs that have a verified A–G difference, by source sentence. Each I1 ★ carries the number of checked articles in its label (for example "이번 비교 기사 2건에서는 확인되지 않음"). A star is withheld unless at least two independent comparison articles were fully reviewed and a separate absence review succeeded. All offsets in `reader` are zero-based, end-exclusive **UTF-16** offsets into the extracted `body` of the same article, so Android can use them directly. `source_analysis`, `comparison`, and `rubric` are kept for the legacy comparison screen, so the response is larger than the Reader needs. A related-article link opens the page used for that comparison; depending on the search result, that page may be hosted by a portal rather than the publisher. The Android models mirror this structure (`ReaderResult`, `ReaderArticle`, `ReaderPair`, `ReaderHighlight`, `ReaderI1Star`, `AnalysisStatus`).

**API.** Base URL `https://frameless-team05-api.vercel.app`. JSON over HTTPS. Demo accounts are provisioned by the team; the API has no public sign-up endpoint. Login returns a bearer token, which is required for account and analysis-history endpoints. `POST /api/analyze` accepts the signed-in session used by the app and saves usable results to that account's history. The endpoint itself remains callable without a session.

| Endpoint | Request | Response |
| --- | --- | --- |
| `GET /api/health` | — | `status`, `analysis_ready`, `missing_configuration`. Checks configured keys only, not live dependencies |
| `POST /api/analyze` | `{"url": string, "max_related": 1–3}` (default 3); optional bearer token | `200` with the response above, `X-Analysis-ID`, and `X-Analysis-Cache` / `X-Analysis-Record-ID` when available |
| `POST /api/auth/login` | Username and password | Bearer token, expiry, and account summary |
| `GET /api/auth/me` | Bearer token required | Current account summary |
| `GET /api/analyses?limit=1–50` | Bearer token required | Recent analysis summaries for that account |
| `GET /api/analyses/{record_id}` | Bearer token required | Saved result, only when owned by that account |

| Status | Error codes | Meaning |
| --- | --- | --- |
| 400 / 413 / 415 | `invalid_json`, `invalid_request`, `invalid_url`, `invalid_max_related`, `request_too_large`, `invalid_content_type` | Invalid request |
| 429 | `busy` | Analysis slot occupied in this process (`Retry-After: 30`) |
| 502 / 503 | `analysis_failed`, `comparison_unavailable`, `invalid_analysis_result`, and pipeline error codes | Analysis, comparison, or response conversion failed. Returned as 503 with `Retry-After: 30` when the failure is retryable, otherwise 502 |
| 503 | `analysis_unavailable`, `missing_configuration`, `invalid_pipeline_config` | Model unavailable after retries, or server configuration problem |

## 2.7. Android App

The app uses MVVM. `AuthViewModel` manages sign-in, while `AnalysisViewModel` owns the URL, validation, request, recent-analysis, and selection state. The diagram below describes the analysis flow after sign-in.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Idle: invalid URL
    Idle --> Loading: valid URL
    Loading --> Success: 200 response
    Loading --> Error: request error
    Loading --> Idle: back
    Error --> Loading: retry
    Success --> Idle: new article
```

On `Success`, `FrameLESSApp` shows **ReaderScreen** when the response contains `reader`, and the legacy **ComparisonScreen** otherwise.

| Screen | Content |
| --- | --- |
| Login | Username and password fields; invalid credentials show a concise message |
| Import and Recent Analyses | URL field, validation and server error messages, and recent account history |
| Loading | Step messages while the request runs (timer-based, not real pipeline progress) |
| Reader | Extracted input article. Only sentences with a verified A–G difference are highlighted and tappable (pairs without a difference stay in `reader.pairs` and are not shown as targets). I1 ★ appears at the end of the source sentence and opens its evidence when tapped. Tapping a highlighted sentence opens a bottom sheet focused on the corresponding sentence in a related article, with the relation and A–G category names. The sheet can be expanded to read the full related article, and swiped to move between related articles. Article-page links. `ReaderStatusNotice` explains partial results by failed stage (search, candidate fetch, alignment, ★ review) |
| Comparison (legacy) | Issue groups, source evidence cards, I1–I5 rubric sections, and a "no result" screen |

## 2.8. Design Decisions and Neutrality

| Decision | Reason and trade-off |
| --- | --- |
| Compare the full text of the input article, not only extracted claims | Users read the article they chose. Iteration 1 missed content outside the extracted claims. More model calls are needed |
| Use the team's rubric (A–G, I1) instead of free relation labels | The rubric has defined categories and judgment questions, so results can be reviewed consistently. It is still applied by a model and needs human evaluation |
| Show I1 ★ only after at least two distinct, fully reviewed comparison texts | One text is not enough to support the limited comparison claim. Near-duplicates are grouped; same-publisher fallback remains possible when no external report is verified |
| Show at most three related articles | Bounds model calls and time. Reduces coverage |
| NAVER first, structured web search as fallback | Keeps working during NAVER outages. Only downloaded bodies count as evidence |
| Two model tiers through OpenRouter | A stronger model for semantic judgments and a lighter model for metadata ranking. Adds a provider dependency |
| Keep partial results visible | A search or review failure must not look like "no coverage". The UI is more complex |
| Short-lived shared cache plus account-based analysis history | The cache reuses recent work across serverless instances; account history lets a signed-in user reopen usable results. The cache does not speed up new URLs, and history currently has no automatic retention limit |
| Keep one synchronous request | Simpler client and server. Long analyses approach the function limit and there is no real progress |

Neutrality is defined by procedure and evaluated by measurement, not guaranteed by the model. FrameLESS does not judge truth, assign political leaning, or compute bias scores.

| Component | Criterion and mechanism | Known limitation |
| --- | --- | --- |
| Article selection | Same concrete event, verified from full bodies. Outlet leaning is not an input | Search ranking can favor some publishers |
| Content units | Every source sentence is classified, not only the ones a model selects | Unit boundaries are model judgments |
| Alignment | Fixed relation set over the whole related body. Each pair must cite verifiable text | Wrong relations remain possible |
| Expression (A–G) | The Reader questions are listed in §2.4. Only verified same/reframes pairs are reviewed; neutral reporting verbs alone are excluded from A | Baseline choice and one-sided-term (F) criteria remain open and require human evaluation |
| Absence (I1) | Two or more distinct, fully reviewed texts and a separate absence review. Rebuttal counts as coverage | Near-duplicates are grouped; outlet diversity is preferred but not guaranteed in the fallback set |
| Presentation | Categories and cited passages only. No right/wrong labels, outlet scores, or political colors | Category explanations and evidence still need review with readers |

## 2.9. Security and Privacy

* `OPENROUTER_API_KEY`, `GOOGLE_API_KEY`/`GEMINI_API_KEY`, NAVER credentials, `DATABASE_URL`, and `DJANGO_SECRET_KEY` exist only as server environment variables. They are not in the repository or the APK.
* **SSRF.** The server rejects local names, IP literals, credentials, custom ports, and non-HTTP(S) URLs, including at redirects. It now resolves the host, requires every resolved address to be a public IP, and connects directly to the checked address. User article URLs do not use the system HTTP proxy. Redirects from the NAVER search API are blocked so the credentials are not forwarded.
* **Cache contents.** The cache stores the final response, which includes extracted article text, for up to five minutes. It does not store prompts or model transcripts. The database is a Supabase project in Seoul with the Data API disabled.
* **Logs.** Logs contain request IDs, stages, error codes, durations, call counts, and token usage. They do not contain article text, prompts, model responses, keys, or tracebacks.
* Login uses opaque bearer sessions that expire after 30 days; only a token digest is stored. The analysis endpoint remains public, while account and history endpoints require a valid session.
* **Open risk.** The analysis slot protects one process only, and there is no shared rate limit. The API can therefore receive anonymous analysis requests.
* **Open risk.** Account history stores the full response, including extracted article text, without automatic expiry or a user-facing deletion endpoint.
* **Open risk.** The `missing_configuration` error message lists server environment-variable names. Replace it with a user-facing message before wider release.

# 3. Iteration 2 Status and Next Steps

| Area | Status at `07586b0` |
| --- | --- |
| Comparison methodology | Rubric v0.2.1 used for the Reader; operational A–G questions and I1 comparison-set rule are summarized in §2.4. Baseline selection and F remain unresolved and human evaluation is pending |
| Full-text Reader (server and Android) | Implemented |
| Search fallbacks and candidate verification | Implemented |
| Partial-result states | Implemented in API and UI |
| Shared result cache | Implemented (PR #56, 2026-10-21) |
| Android MVVM app | Implemented; the latest Android CI job stopped during compilation, before tests, lint, or APK packaging completed |
| I1 insufficient-coverage behavior (FR-04 / FR-07) | Implemented conservatively: fewer than two independent, fully reviewed articles withholds I1 stars; incomplete review is not treated as absence |
| NFR-02 latency | **Unverified**; some observed requests exceeded 120 seconds, and the ten-run measurement remains pending |
| NFR-04 / NFR-05 human evaluation | **Pending** |
| Account login and analysis history | Implemented in the app and API. Analysis remains public; shared rate limiting and history retention controls remain open |
| Share-sheet import, archive, recommendations | Not implemented |

The Testing Documentation maps each measurable requirement to the evidence available at Iteration 2 close. A requirement without a recorded result is not presented as passed.

**Planned next.**

1. Run the five-event human review with the rubric (NFR-04, NFR-05) and record agreement.
2. Decide FR-02 / FR-05 and NFR-02 with the Requirements owner, then align the app and tests.
3. Reduce first-request latency: measure stage times over ten runs before changing the design (for example, an asynchronous job API with real progress).
4. Add a shared rate limit before wider use.
5. Decide whether the I2–I5 legacy screen stays or is removed.

# 4. Design Patterns

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| MVVM | `AuthViewModel` and `AnalysisViewModel` expose screen state to Compose UI | Keeps login, request, and selection state out of screen rendering code |
| Repository | `AuthRepository` and `AnalysisRepository` sit between view models and API or local session storage | Gives the app one place to retrieve account and analysis data |
| Pipeline orchestration | `analysis/v2/pipeline.py` coordinates retrieval, verification, alignment, and review stages | Keeps each analysis stage distinct and applies the partial-result policy in one place |
| Response adapter | `reader_contract.py` and `v2_adapter.py` build the Reader response from analysis results | Separates internal analysis structures from the response shape consumed by Android |

# Appendix. Iteration 1 Design (History)

Iteration 1 (Rev.1.2) used one synchronous request with no database. The server extracted claims from the input article, retrieved passages from up to three same-event articles by local keyword ranking, and labelled each match `same`, `opposes`, or `different_interpretation`. The app showed claim cards in two groups. Iteration 2 changed this because comparison was limited to extracted claims, related-only content was lost, and the relation labels had no shared rubric. The full Rev.1.2 text is available in this page's revision history.
