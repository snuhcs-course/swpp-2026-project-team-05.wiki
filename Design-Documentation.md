# Project: FrameLESS

## Table of contents

* [1. Document Revision History](#1-document-revision-history)
* [2. System Design](#2-system-design)
* [3. Testing Plan](#3-testing-plan)
* [4. Iteration 1 Status and Next Steps](#4-iteration-1-status-and-next-steps)

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| Rev.1.0 | 2026-10-06 | Initial architecture, analysis design, API, data models, and prototype report |
| Rev.1.1 | 2026-10-09 | Aligned claims with the Iteration 1 code and requirements; separated design, testing, and status; condensed repeated details |
| Rev.1.2 | 2026-10-09 | Clarified the NFR-02 timing target and made comparison-methodology research the first post-Iteration 1 priority |

# 2. System Design

## 2.1. System Architecture

FrameLESS is an Android app backed by a Django API deployed as a Vercel function in the Seoul region (`icn1`). The app submits a Korean news article URL and renders the comparison returned by the server. The server downloads article pages, discovers candidates with NAVER API HUB News Search, and calls Gemini for structured analysis. Search results may lead to NAVER-hosted pages or publishers' sites; the downloaded page supplies the text used as evidence. API credentials remain on the server. Iteration 1 has no accounts, database, result history, or persistent cache; each analysis runs in one request.

```mermaid
flowchart LR
    APP["Android app<br/>Kotlin · Jetpack Compose"] -->|"HTTPS / JSON<br/>POST /api/analyze"| API["Django API<br/>Vercel · icn1"]
    API -->|"Result + X-Analysis-ID"| APP
    API --> PIPE["Article analysis pipeline"]
    PIPE -->|"News search"| NAVER["NAVER API HUB"]
    PIPE -->|"Article HTML"| ARTICLES["News article websites"]
    PIPE -->|"Structured analysis"| GEMINI["Google Gemini API"]
```

## 2.2. Components

| Component | Responsibility | Main code |
| --- | --- | --- |
| Android UI | URL input, loading and error states, comparison cards, source links | `MainActivity.kt` |
| Android API adapter | HTTP request, error handling, server-to-display model mapping | `AnalysisApi.kt` |
| Django API | Request validation, response codes, one analysis slot per process, request ID | `server/views.py` |
| Retrieval | Public-URL checks, HTML extraction, NAVER discovery, same-event screening | `server/analysis/article_fetch.py`, `article_search.py` |
| Analysis | Event and claim extraction, passage retrieval, cross-article matching | `server/analysis/llm_analysis.py` |
| Model and diagnostics | Gemini adapter, structured-output request, retries, stage logs | `server/analysis/model_client.py`, `diagnostics.py` |

The client uses Kotlin, Jetpack Compose, `HttpURLConnection`, and `org.json`. The backend uses Django 5.2, `trafilatura`, and `google-genai`; Gemini defaults to `gemini-3.1-flash-lite` unless `GEMINI_MODEL` is set. There is no ORM or database in the current request path.

## 2.3. Main Request Flow and Latency

One comparison is one synchronous `POST /api/analyze` request. The Android app requests at most three related articles, so a result contains at most four articles including the input article.

```mermaid
sequenceDiagram
    autonumber
    participant App as Android app
    participant API as Django API
    participant Web as News article websites
    participant Naver as NAVER News Search
    participant LLM as Gemini
    App->>API: POST /api/analyze {url, max_related: 3}
    API->>API: Validate request and acquire analysis slot
    API->>Web: Fetch input article
    API->>LLM: Extract event, sentence roles, and source claims
    API->>Naver: Search for candidate article URLs
    loop Until three same-event articles are found or candidates end
        API->>Web: Fetch candidate articles
        API->>LLM: Screen candidates for the same event
    end
    loop Each selected related article
        API->>API: Retrieve passages for source claims
        API->>LLM: Classify corresponding passages
    end
    API->>API: Check references and verbatim quotes, then assemble result
    API-->>App: JSON result + X-Analysis-ID
```

The source analysis uses one event call and one claim-extraction call per 12 source sentences. Same-event screening uses one call per fetched batch, and claim matching uses one call per selected related article. Thus model calls grow with article length and the number of candidate batches; news-site downloads and retries add further delay. `vercel.json` configures a 300-second maximum function duration; Android has a 600-second read timeout. NFR-02 requires at least eight of ten prepared article requests to reach a terminal state within 120 seconds. A comparison, insufficient-coverage result, or retryable error all count as terminal states. No ten-run timing record exists yet, so compliance is unknown; successful comparisons must be reported separately from errors (Section 3).

## 2.4. Analysis and Evidence Validation

| Stage | Current method | Main limitation |
| --- | --- | --- |
| Fetch input article | Reject malformed or local-looking URLs; fetch up to 4 MB of HTML; extract main text with `trafilatura` | Some news pages block downloads or do not yield extractable text |
| Analyze input article | Gemini identifies an event and genre, then labels sentences and extracts claims in batches of 12 | Generated event and claim wording can be inaccurate even if an evidence quote exists |
| Find related coverage | Search NAVER with title/event keywords; deduplicate and keep up to 20 candidates | Search ranking may favor one publisher or return another event on the same topic |
| Screen candidates | Fetch in small batches (five or six, depending on `max_related`); Gemini excludes different or uncertain events | Conservative screening may leave fewer than three related articles |
| Compare claims | Rank passages locally; Gemini labels `same`, `opposes`, or `different_interpretation` | Different wording may cause a valid passage to be missed; related-only claims are not found |
| Assemble response | Check indices and require verbatim evidence quotes in referenced sentences | Quote provenance does not establish truth or correct interpretation |

Gemini calls request JSON output constrained by a task-specific schema. The server parses JSON, checks that the top-level value is an object, and applies task-specific checks to important fields, indices, and quotes. It does not run a separate, complete server-side JSON Schema validation pass. Article text is presented to the model as data with an instruction not to follow instructions inside it. This is a mitigation, not a guarantee against prompt injection.

Sentence roles (`event_report`, `attributed_statement`, `support`, `evaluation`, `context`) describe a sentence's function. Claim kinds distinguish a reporter's statement, an attributed speaker, and an editorial position. Regex-based wording markers for hedging, denial, evaluation, and intensity are computed as review candidates; they are not bias verdicts and are not displayed in the current app.

## 2.5. Data Models and API

Iteration 1 has no database model. The principal models are the server response and the Android display objects.

```mermaid
classDiagram
    class AnalysisResponse {
        source_analysis: SourceAnalysis
        related_articles: Article[]
        comparison: Comparison
    }
    class SourceAnalysis {
        title: string
        core_event: string
        claims: Claim[]
    }
    class Issue {
        issue: string
        members: IssueMember[]
        not_found_in: NotFound[]
    }
    class IssueMember {
        article_index: int
        relation_to_source: string
        evidence: Evidence
    }
    class AnalysisResult {
        coreEvent: String
        relatedArticleCount: Int
        claims: List~ClaimPreview~
    }
    class ClaimPreview {
        type: ClaimType
        passages: List~SourcePassage~
    }
    AnalysisResponse --> SourceAnalysis
    AnalysisResponse --> Article
    AnalysisResponse --> Comparison
    SourceAnalysis --> Claim
    Claim --> Evidence
    Comparison --> Issue
    Issue --> IssueMember
    IssueMember --> Evidence
    AnalysisResult --> ClaimPreview
    ClaimPreview --> SourcePassage
    AnalysisResponse ..> AnalysisResult: mapped by AnalysisApi
```

| Server response field | Meaning | Used by current app? |
| --- | --- | --- |
| `source_analysis` | Input title, URL, generated event, sentences, claims, evidence | Title, URL, event, and claim evidence |
| `related_articles` | Same-event articles selected for comparison | Count |
| `comparison.issues` | Per-source-claim members, relations, and evidence | `same` → `SHARED`; `opposes` / `different_interpretation` → `DIFFERENT` |
| `comparison.issues[].not_found_in` | Related articles with no match among retrieved passages | Not displayed yet |
| `candidates`, `screened`, `comparison.retrieval` | Search and retrieval traces for debugging/evaluation | Not displayed |

The API currently returns full article bodies and diagnostic fields although the app uses only part of the response. A future app-facing response can omit unused text and keep evaluation traces separately. `article_index` is 0 for the input article and 1–3 for related articles.

**Base URL:** `https://frameless-team05-api.vercel.app`; Gradle's `BACKEND_BASE_URL` can override it for local development. Iteration 1 has no authentication. Requests and responses use JSON over HTTPS.

| Endpoint | Request | Response |
| --- | --- | --- |
| `GET /api/health` | None | `200` with `status`, `analysis_ready`, and `missing_configuration`. This checks configured keys, not live connectivity or successful analysis. |
| `POST /api/analyze` | `{"url": string, "max_related": int}`; `max_related` is 1–3, default 3 | `200` analysis response with `X-Analysis-ID`; errors handled inside this view use `{"error":{"code":"...","message":"..."}}` |

| Status | Main error codes | Meaning |
| --- | --- | --- |
| 400 / 413 / 415 | `invalid_json`, `invalid_request`, `invalid_url`, `invalid_max_related`, `request_too_large`, `invalid_content_type` | Invalid request |
| 405 | — | Wrong HTTP method; returned by Django's method decorator rather than the JSON error helper |
| 429 | `busy` | Analysis slot occupied in the same server process; `Retry-After: 30` |
| 502 | `analysis_failed` | Retrieval or analysis failed |
| 503 | `analysis_unavailable`, `missing_configuration` | Gemini remained unavailable after retries, or required keys are missing; only `analysis_unavailable` has `Retry-After: 30` |

## 2.6. Android UI and Failure Handling

`MainActivity` hosts the Compose screens and holds an `AppScreen` state machine. The request runs from a `LaunchedEffect` using `AnalysisApi` on `Dispatchers.IO`. Loading messages change after 4 and 12 seconds; they are timer-based text, not pipeline progress.

```mermaid
stateDiagram-v2
    [*] --> INPUT
    INPUT --> LOADING: valid URL
    INPUT --> INPUT: invalid URL
    LOADING --> OVERVIEW: 200 response
    LOADING --> INPUT: request error
    OVERVIEW --> CLAIM_DETAIL: select card
    CLAIM_DETAIL --> OVERVIEW: back
    OVERVIEW --> INPUT: new article
```

The overview shows the input article, generated event, related-article count, and shared/different comparison cards. Detail shows the input quote first, quotes from other articles, and links to the URLs the server used to fetch them. A NAVER-hosted page may be linked instead of the publisher's original URL, so the original-link acceptance criteria need verification. An empty category has a section-level message. The dedicated no-related-coverage state required by FR-02 and FR-05 is **not implemented**: any successful response, including one with zero or one related article, opens the overview. The server records `not_found_in`, but the app does not show that per-source absence.

Connection failures, timeouts, unreadable responses, and server errors return the user to input with a message. Gemini retries HTTP 500/502/503/504 up to three attempts. A related candidate that cannot be downloaded is skipped after trying NAVER's link and original link. Successful and handled-error responses from the analysis view carry `X-Analysis-ID`; the app logs it in Android Logcat, and server stage logs use the same ID. The current `missing_configuration` response exposes environment-variable names to the app; replace this with a user-facing message before wider release.

## 2.7. Design Decisions and Neutrality

| Decision | Reason and trade-off |
| --- | --- |
| Analyze on the server | Gemini and NAVER keys stay outside the APK; prompts/models can change without an app release. The app depends on network/server availability. |
| Use one synchronous request without a database | It simplified Iteration 1. Long analyses can approach the function limit; there is no history or real progress reporting. |
| Use NAVER for discovery and downloaded pages for evidence | Search results supply URLs, usually trying NAVER's `link` before `originallink`; quoted evidence comes from whichever article page was downloaded. A source quote is traceable but not an independent fact check. |
| Split analysis into structured calls and retrieve passages locally | Intermediate references can be checked and prompts stay bounded. Passage ranking and screening can miss valid comparisons. |
| Avoid outlet and truth verdicts | The app links to source sentences instead of assigning correctness or political scores. Applying fixed rules to every outlet does not itself prove unbiased results. |

Neutrality is an **evaluation goal supported by transparent procedures**, not a property guaranteed by the model. FrameLESS does not fact-check claims or infer outlet political leaning.

| Component | Criterion and current mechanism | Known limitation |
| --- | --- | --- |
| Event and article selection | Compare only the same concrete action, target, and time; do not supply outlet leaning to the event classifier | NAVER ranking can favor particular publishers; uncertain matches are excluded, lowering coverage |
| Claim extraction and attribution | Require a quote in the source sentence; distinguish reporter, quoted speaker, and editorial voice | A quote's existence does not establish that the generated claim or attribution is semantically correct |
| Sentence and wording labels | Roles describe sentence function; lexical markers are review candidates and are not shown as bias scores | Regex rules miss context, especially negation and uncertainty |
| Cross-article matching | Use fixed relation labels and check that each cited quote belongs to a retrieved sentence | Local retrieval can miss passages; the model can still assign the wrong relation |
| Presentation | Show source-linked passages and avoid right/wrong or political-score verdicts | The current app omits per-source `not_found_in` information, and links may open NAVER-hosted pages |

Section 3 describes how the team will measure same-event precision and comparison quality. Applying one procedure to all outlets is a safeguard; measured outcomes are still needed to identify systematic differences.

## 2.8. Security and Privacy

* `GOOGLE_API_KEY` or `GEMINI_API_KEY`, NAVER credentials, and `DJANGO_SECRET_KEY` are server environment variables. `.vercelignore` excludes local `.env` files, and the Android app does not include these credentials.
* The server rejects localhost, `.local`/`.internal` names, literal IP addresses, embedded credentials, custom ports, and non-HTTP(S) URLs, including at redirects. HTML responses are limited to 4 MB. **Remaining SSRF risk:** the check does not validate the IP address to which an allowed-looking domain resolves.
* Iteration 1 has no accounts and does not persist analysis results. Article text is sent to Gemini for processing, and article URLs are requested from NAVER-hosted or publisher sites. Structured stage logs are designed to omit article text, prompts, and credentials.
* `/api/analyze` is public and has no persistent, cross-instance rate limit. Its analysis-slot semaphore protects only one server process. Authentication or rate limiting is needed to control model usage before wider release.

# 3. Testing Plan

Testing separates automated API/model-adapter checks, app-to-live-server checks, and human review of comparison quality. A passing API test does not establish that live NAVER/Gemini calls or Android rendering work. For each manual run, record article URL, date, app/build version, device, completion time, related-article count, outcome, and `X-Analysis-ID` when available; do not copy article bodies into the test log.

| Target | Verification method | Current evidence / next record |
| --- | --- | --- |
| API validation, errors, request IDs, URL rules, Gemini adapter | Run `.venv/bin/python manage.py test` with mocked external calls | **19 tests passed on 2026-10-09.** No live NAVER/Gemini or Android rendering is covered. |
| FR-01, FR-03, FR-04, FR-06; NFR-01, NFR-03, NFR-06, NFR-07, NFR-09 | On emulator and Galaxy S23, submit valid/invalid URLs, open comparison cards and linked pages, inspect wording and crashes | Record ≤1 s feedback (NFR-01), ten consecutive crash-free runs (NFR-03), and a source title or publisher plus link on 100% of displayed items (NFR-06). Verify whether links reach publisher originals as FR-04 requires. Device/build results are not yet recorded. |
| FR-02 and FR-05: insufficient coverage | Test responses with 0, 1, and at least 2 related articles; inspect dedicated state and recovery | **Not met by current UI.** Add the state, then record cases. |
| NFR-02: completion time | Run ten prepared public URLs; time submit-to-terminal state; count successful comparisons, insufficient coverage, and retryable errors separately | At least 8/10 attempts must reach one of those terminal states within 120 seconds. No ten-run measurement exists yet. A fast retryable error counts for this timing target, but not as a successful comparison. |
| NFR-04 and NFR-05: retrieval and comparison quality | For five events, two reviewers independently label same-event articles and whether displayed passages address the same claim; record counts, agreement, and disagreement resolution | Targets: ≥80% of retrieved articles cover the same event (NFR-04), ≥70% of displayed groups address the same claim or issue (NFR-05). Measurements are pending. Sample missed correspondences separately; NFR-05 does not measure recall. |
| NFR-08 and deployment | Check HTTPS, no API keys in APK/repository, server configuration, and one live analysis | `/api/health` checks configured keys only; it is not a live dependency test. |

Include successful and unsuccessful examples, editorial and straight-news inputs, multiple publishers, and cases with limited same-event coverage. Reviewers should inspect original sentences and links, not only model labels. Agree on the comparison-methodology rubric before labeling the five-event benchmark; revise the evaluation procedure with the requirements if that methodology changes. Report each percentage's denominator.

# 4. Iteration 1 Status and Next Steps

## 4.1. Prototype Status

| Area | Iteration 1 status | Limitation or change from Final Proposal |
| --- | --- | --- |
| URL article import | Implemented | Android share-sheet import is not implemented. |
| NAVER discovery and same-event screening | Implemented | Screening was added because keyword results can cover a different event; NFR-04 precision is unmeasured. |
| Claims and cross-article comparison | Implemented for input-article claims | Full clustering of related articles and separate entailment verification were replaced by input-claim-to-retrieved-passage matching; related-only claims are omitted. |
| Source-linked comparison UI | Implemented for matched claims | Two groups (`same` and `opposes`/`different_interpretation`); per-source `not_found_in` is not displayed. |
| Insufficient-coverage UI | Incomplete | The FR-02/FR-05 state is absent; zero or one related article opens the ordinary overview. |
| Framing cues and highlighting | Data partly computed; UI not implemented | Lexical markers need review before display; input-article highlighting is absent. |
| Shared backend and diagnostics | Vercel deployment and request/stage tracing implemented | Analysis is synchronous; public API needs usage protection. |
| Archive, recommendations, perspective tracker | Not implemented | Outside Iteration 1; retention and ownership need design before persistence. |

The Final Proposal anticipated broader claim clustering and entailment checks. Iteration 1 compares each claim extracted from the user-chosen article against passages from up to three same-event articles. This reduces model calls and permits verbatim quote checks, while losing comparisons based solely on claims omitted by the input article. The result is an evidence-oriented prototype, not a claim-verification or outlet-neutrality classifier.

## 4.2. Priorities After Iteration 1

The current comparison pipeline is an Iteration 1 baseline, not the final analysis methodology. The team first needs to research and agree on how news articles should be compared. That decision may change the retrieval process, LLM calls, result categories, API response, UI, and parts of the requirements. The priorities below therefore describe an order of work rather than a fixed implementation plan.

1. **Define the comparison methodology.** Review relevant approaches and manually compare representative Korean news articles. Decide what constitutes the same event, what unit to compare (for example, claims, sentences, or issues), how to distinguish agreement from rebuttal or interpretation, what counts as sufficient source evidence, and how to handle content absent from the input article. Record concrete examples and a review rubric that the team can apply consistently.
2. **Revise and implement the analysis pipeline around that decision.** Once the methodology is agreed, revisit article selection, source-claim extraction, passage retrieval, Gemini prompts and relation labels, validation rules, and result assembly. Update the API and Android presentation where the new comparison result requires it. The scope of these changes should be set after the methodology discussion, not assumed from the current pipeline.
3. **Evaluate the revised comparison and complete the user flow.** Build the five-event review set using the agreed rubric, inspect missed and incorrect comparisons, and record NFR-04/NFR-05 results. Then resolve the insufficient-coverage state, distinguish missing related articles from missing claim matches, and verify source links and recovery behavior against the requirements.
4. **Protect the shared API while work continues.** Replace internal configuration messages shown to users, block private-network DNS targets for fetched URLs, and choose authentication or persistent rate limiting before broader use. These safeguards can proceed alongside methodology work.
5. **Optimize after the method and its quality are stable.** Measure NFR-02 completion times and API/model cost, then decide whether caching, asynchronous jobs, or other backend changes are justified. These options should not determine the comparison method. Archive, recommendations, and other persistent features need separate decisions about retention, identity, access, and privacy.
