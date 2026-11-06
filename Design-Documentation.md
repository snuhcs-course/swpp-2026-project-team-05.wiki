# Project: FrameLESS

## Table of contents

* [1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)
  * [1.1. Changes from Iteration 2 to Iteration 3](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#11-changes-from-iteration-2-to-iteration-3)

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
  * [3.1. Iteration 3 Status and Next Steps](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#31-iteration-3-status-and-next-steps)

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
| Rev.3.0 | 2026-11-06 | Draft. Recorded the changes from Iteration 2 to Iteration 3 (§1.1) and added their design. Corrected statements that no longer match the code. The URL-analysis sections remain because that code is unchanged. |

This revision describes branch `iteration-3-demo` at commit [`862b8b0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/862b8b0ff6020f9ac114b391bf6522db07e3eb4b) (2026-11-06).

## 1.1. Changes from Iteration 2 to Iteration 3

Compared: branch `iteration-2-demo` (`febb870`) and branch `iteration-3-demo` (`862b8b0`).

| Area | Iteration 2 | Iteration 3 | Where |
| --- | --- | --- | --- |
| Source of analysis | The app called `POST /api/analyze`, and the server ran the v2 pipeline on Gemini during the request | The team's offline code generates analysis data with Claude Opus before reading. The output is 30 JSON files in `server/fixtures/gold_v5/` (§2.4.1) | `a53f441` |
| Rubric for product data | v0.2.1, in the server pipeline | v5, in the offline code. The server pipeline still holds v0.2.1 | §2.4.1 |
| Database | `CachedAnalysis`, `UserAccount`, `AuthSession`, `AnalysisRecord` | Added eight tables for news, analysis, saved articles, and follows (§2.6.1) | migrations `0004`–`0010` |
| Data import | None | `gold_dataset.py`, `news_import.py`, `import_gold_dataset` (§2.5.1) | `0ddaa20`, `a53f441` |
| API | Six routes under `/api/` | Added 11 routes under `/api/v1/`. The old routes remain (§2.6.1) | `server/api_v1.py` |
| Accounts | Team-provisioned accounts only | Registration added | `0ddaa20` |
| Android main flow | `AnalysisViewModel`: URL input, loading, Reader, comparison | `NewsViewModel`: feed, Reader, finding preview, comparison sheet. The old screens still compile but are not reachable (§2.7.1) | `0ddaa20`, `700df97` |
| Web client | None | New client in `web/` (§2.7.1) | `04a3937` |
| New features | None | Search, saved articles, followed publishers | `efa9c90`, `9a38587`, `a5c58f9` |
| URL input | The main entry point | Client-only preview after a search with no result | `2e18d4f` |
| I1 stars | Shown in the Reader | Not in the new Reader or the stored data. Deferred | `specs/product/news-app-v1.md` |

**Not changed.** `server/analysis/`, `server/views.py`, and `requirements.txt` are identical in both branches. The URL-analysis pipeline stays in the repository, and its routes still work, but the app's main flow no longer calls it.

# 2. System Design

## 2.1. System Architecture

FrameLESS is an Android app and a Web client backed by a Django API deployed as a Vercel function in the Seoul region (`icn1`). A user signs in, browses stored articles, and inspects stored analysis (§2.1.1). On the URL-analysis path kept from Iteration 2, the server downloads the article, finds other articles about the same event, and returns the **extracted text** of the input article with sentence-level links to corresponding sentences in up to three related articles. Where a wording difference is verified, the link carries an A–G category from the team's comparison rubric. Source content that the verified comparison set does not cover can carry an I1 ★.

The system keeps a client-server structure. In the deployed system, all model calls, search calls, and API keys stay on the server. A short-lived PostgreSQL cache (Supabase, Seoul) lets Vercel instances reuse a finished result for the same URL and settings.

The diagram below shows the URL-analysis path. The current read path is in §2.1.1.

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

### 2.1.1. Iteration 3: Read Path and Data Path

The app reads prepared data from PostgreSQL. The team's offline analysis code generates that data before any read request, so **no read request calls an LLM**.

```mermaid
flowchart LR
    ANDROID["Android app"] --> API["Django API /api/v1"]
    WEBAPP["Web app"] --> API
    API --> DB[("PostgreSQL")]
    PIPE["Offline analysis code<br/>Claude Opus, outside the repository"] --> GOLD["JSON files<br/>server/fixtures/gold_v5"]
    GOLD --> IMPORTER["import_gold_dataset"]
    IMPORTER --> DB
```

**Why data is prepared in advance.** In Iteration 2 the user waited for one long request, and results depended on live search, publisher pages, and model providers. Now a read is a database query, and every user sees the same text and offsets. The trade-off is that users can read only imported articles, and a new article needs a new offline run and import.

**Added libraries.** Web: React 19, `react-router-dom`, `@tanstack/react-query`, Tailwind CSS, Vite. Android: `androidx.security:security-crypto`, `material-icons-core`. The server adds no dependency.

## 2.2. Components and Technologies

The table below lists the Iteration 2 components. The server rows are reachable only through `POST /api/analyze`. The Android rows still compile but are not reachable from the app. Current components are in §2.2.1.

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

**Technologies.** Android: Kotlin, Jetpack Compose, Material 3, `ViewModel`, `HttpURLConnection`, `org.json`. Server: Python, Django 5.2, `trafilatura` and `lxml` (extraction), `jsonschema` (output validation), `psycopg` (PostgreSQL), `google-genai`. Models on the URL-analysis path: `google/gemini-3.8-flash` for semantic judgments and `google/gemini-3.1-flash-lite` for metadata ranking, through OpenRouter. Direct Gemini is used only when OpenRouter is not configured. Models can be overridden by environment variables. GitHub Actions is configured to run Django checks and tests with a coverage gate, Android JVM tests, lint, and an APK build on pull requests; recorded results are in the Testing Documentation.

`FRAMELESS_PIPELINE=v2` is the default. The Iteration 1 pipeline (`v1`) remains only to reproduce Iteration 1 locally. The server refuses `v1` in production, because its fetch path does not pin checked public IP addresses.

### 2.2.1. Components Added in Iteration 3

| Component | Responsibility | Main code |
| --- | --- | --- |
| News API | Validate input, require a session, build JSON | `server/api_v1.py` |
| Read queries | Feed pages, signed cursors, article detail, analysis projection | `server/news_queries.py` |
| Search, saved, follows | Search rules, saved articles, followed publishers | `server/article_search.py`, `server/saved_articles.py`, `server/publisher_follows.py` |
| Data import | Convert `gold_v5` files and write validated rows | `server/gold_dataset.py`, `server/news_import.py` |
| Stored analysis source | 30 JSON files. No human evaluation has been recorded yet | `server/fixtures/gold_v5/` |
| Android | Feed, Reader, and saved screens, with their state and data access | `NewsFeedScreen.kt`, `NewsReaderScreen.kt`, `NewsSavedScreen.kt`, `NewsViewModel.kt`, `NewsRepository.kt` |
| Web | Login, feed and search, Reader with analysis rail, saved list | `web/src/pages/` |

## 2.3. Main Request Flow and Latency

This section describes the URL-analysis path. The current read flow is in §2.3.1.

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

**Measured latency.** In Iteration 2, NFR-02 required at least 8 of 10 prepared requests to reach a terminal state within 120 seconds. Production requests recorded during Iteration 2 took about 119–245 seconds of server time (see the Testing Documentation for the runs and conditions). The team did not complete a ten-run measurement, so the requirement was left **unverified**; several observed requests exceeded 120 seconds. The cache only helps repeated requests for the same URL within its lifetime. It does not shorten the first analysis.

### 2.3.1. Iteration 3: Read Flow

```mermaid
sequenceDiagram
    participant C as Android or Web client
    participant A as Django API
    participant D as PostgreSQL
    C->>A: GET /api/v1/articles
    A->>D: Feed query
    A-->>C: Article rows and next cursor
    C->>A: GET /api/v1/articles/{id}
    A-->>C: Exact title and body
    C->>A: GET /api/v1/articles/{id}/analysis
    A->>D: Findings, propositions, comparisons
    A-->>C: State and findings, with up to three publisher pages each
```

Selecting a marker uses data already loaded and sends no request. A failed analysis request leaves the article readable.

## 2.4. Comparison Method

Iteration 2 replaced the Iteration 1 claim-to-passage matching with the team's comparison rubric (criteria table v0.2; pipeline rubric version `0.2.1`). The rubric distinguishes **information differences** (I1–I5: inclusion/omission, placement, background, speculation, and voice selection) from **expression differences** (A–G). On the URL-analysis path, the Reader response carries A–G and I1; I2–I5 remain in the legacy comparison path. The rubric used for the data in the database is in §2.4.1.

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

### 2.4.1. Iteration 3: How the Database Data Is Generated

**Where the data comes from.** The data in the database is generated by the team's offline analysis code with Claude Opus, not by the code in `server/analysis/`. That code is currently outside this repository: `gold2_tools.py` searches, fetches, and selects articles; `gold_brief.md` and `issue_brief.md` are the model instructions; `gold_to_app_json.py` writes the app-format JSON. Only its output is in the repository, as `server/fixtures/gold_v5/`. The server turns those files into database rows with `server/gold_dataset.py` and `server/news_import.py`.

```mermaid
flowchart TD
    A["Input: one source article S"] --> B

    subgraph SEARCH["1. Find related coverage"]
        B["LLM: read S, write 2-4 search queries"] --> C["Code: NAVER News search"]
        C --> D["Code: fetch candidate bodies, split sentences"]
        D --> E["LLM: choose up to 5 same-event articles from other publishers"]
        E --> F["Code: write the numbered input<br/>S + A1-A5"]
    end

    F --> G

    subgraph RUBRIC["2. Rubric analysis"]
        G["LLM annotation<br/>find same-content sentences, separate reporter wording,<br/>assign A-G code and strength"] --> H["LLM review (separate call)<br/>recheck quotes, speaker, same content, code"]
        H --> I{"Item passes?"}
        I -- "No" --> W["Withheld: dropped<br/>reason recorded, not stored in the database"]
        I -- "Yes" --> J["A-G result<br/>different / same / absent per comparison article"]
    end

    J --> K
    J --> N

    subgraph MAP["3. Issue map"]
        K["LLM build: issues x outlets, headline framing,<br/>issue-level findings"] --> L["LLM verify (separate call)"]
        L --> M["Code: render page, check quotes"]
    end

    subgraph STORE["4. Product data"]
        N["Code: app-format JSON, gold_v5"] --> O["Code: import_gold_dataset<br/>validate sentence and marker positions, atomic write"]
        O --> P[("PostgreSQL")]
        P --> Q["Android, Web: read stored analysis only<br/>no LLM call on read requests"]
    end
```

The issue map (stage 3) is a review artifact and is not stored in the database. Judgment steps (finding counterpart sentences, separating reporter wording from attributed speech, assigning a code) are model decisions made in one annotation call and rechecked in a separate review call. Code verifies only mechanical conditions such as exact text positions; passing those checks proves grounding, not semantic correctness.

**Comparison rubric (v5).** The rubric distinguishes information differences (what an article includes) from expression differences (how the same content is worded). Only expression differences are coded A–G. A candidate pair must pass every condition below:

| Step | Question | Rule |
| --- | --- | --- |
| Precondition | Is the text real? | The sentence and marker occur exactly in the stored article. Checked by code. |
| a | Is it the reporter's wording? | Direct quotations and the content of indirect quotations belong to the speaker and are excluded. Reporting verbs, unattributed hearsay (것으로 알려졌다), and topic phrases (…에 대해) belong to the reporter. |
| b | Is it the same content? | Same actor, action, object, time, and figure, with markers playing the same role. For A, the same speaker's same quotation. |
| c | Do only numbers, dates, or the amount of information differ? | If so, it is a content difference, not A–G. |
| d | Is there a real difference in attitude? | A reader would notice a difference in attitude, intensity, certainty, or naming. When in doubt, the item is left out. |

| Code | Slot and scale | Excluded |
| --- | --- | --- |
| A Reporting verb | The verb that takes a quotation. Neutral (말했다, 밝혔다) < function or attitude (강조했다, 지적했다, 주장했다) < descriptive (선을 그었다, 받아쳤다, 일축했다). A difference requires different groups. | Verbs in the same group; verbs taking different quotations |
| B Naming a statement | A noun for a statement or issue: 말, 발언 < 지적, 비판, 논란 < 망언, 막말 | The verb after a quotation (that is A) |
| C Action predicate | The same action in terms of different force or legitimacy: 요청 < 요구 < 촉구 | Neutral synonyms; legal charges repeated as stated |
| D Degree or quantity | A degree word on the same figure or fact: 늘었다 / 급증했다 | Different numeric values; a modifier whose content is absent from the other sentence |
| E Evaluation or emotion | The reporter's evaluative word for the same object: 하필, 졸속, 뒤늦게 | Informational modifiers (대표적인); onomatopoeia and mimetic words |
| F Naming | The same referent under a name carrying a judgment: 피의자 / 범인 | Official names, proper nouns, quoted nicknames |
| G Certainty and evidentiality | Three stages of the reporter's predicate: assertion or plan / inference / hearsay. Categorization (사실상, 풀이된다) is included. | Differences within one stage; 수 있다 describing how a system works |

Strength is recorded in the source files as 1 (noticeable) or 2 (an immediate difference in viewpoint) and is not stored in the product database. Across the 30 cases there are 92 items (A 33, B 4, C 7, D 17, E 15, F 1, G 15), of which 79 have strength 1. Four cases have no item. These counts describe model output and have not been validated by human reviewers.

**Withheld candidates.** Withholding means a candidate is not displayed; it does not mean that no difference exists. Withheld candidates remain in evaluation data and are never product rows. Reasons are currently free text in the source files.

**Known limits.**

- A–G covers only the same content worded differently. Inclusion, voice selection, and headline framing are visible only in the issue map, which is not stored.
- Comparisons are anchored on one source article, so a difference between two comparison articles is not captured.
- The verb groups and certainty stages are the team's working hypothesis. The literature provides marker lists, not grades.
- The evidence base for the rubric categories is Recasens et al. (2013); Martin and White (2005); Saurí and Pustejovsky (2012); and Korean media-language studies such as 김병건 (2016) and 김병홍 (2018).

## 2.5. Evidence Validation and Partial Results

This section describes the URL-analysis path. Validation of the data in the database is in §2.5.1.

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

### 2.5.1. Iteration 3: Importer and Analysis States

JSON becomes database rows only through the importer.

```sh
python manage.py import_gold_dataset server/fixtures/gold_v5 --dry-run
python manage.py import_gold_dataset server/fixtures/gold_v5 --replace-news
```

The importer fetches article text first, then writes everything in one transaction. It rejects the dataset unless:

- each sentence occurs exactly once in the stored title or body, and each marker occurs exactly once in its sentence;
- `categories` holds distinct A–G codes;
- a comparison target is another article in the same cluster, with a shared proposition;
- an existing article's text has not changed (`content_hash`).

Passing proves grounding, not semantic correctness. `--replace-news` also deletes saved articles and follows, because they reference the replaced rows.

| Analysis state | Reader behavior |
| --- | --- |
| `READY` with findings | Show highlights |
| `READY` with no findings | Say that nothing displayable was confirmed. Do not call the article neutral |
| `PARTIAL` | Show the verified subset |
| `NOT_STARTED`, `FAILED`, `UPDATING` | Keep the article readable and say that analysis is unavailable |

The importer commits only `READY`: 26 clusters have findings, and 4 have none.

## 2.6. Data Models and API

**Persistent data.** The server uses a short-lived cache and account-based analysis history for the URL-analysis path. Iteration 3 added the news tables in §2.6.1.

| Model | Purpose and stored data |
| --- | --- |
| `CachedAnalysis` (`frameless_cached_analysis`) | Reuses a completed API response for a short time. Successful results expire after 5 minutes and partial results after 1 minute. The cached JSON includes extracted article text. |
| `UserAccount` (`frameless_user_account`) | Stores the account name, optional email, developer flag, and password hash. |
| `AuthSession` (`frameless_auth_session`) | Stores a SHA-256 digest of the opaque bearer token and its expiry; sessions expire after 30 days. |
| `AnalysisRecord` (`frameless_analysis_record`) | Stores a signed-in user's latest usable result for each source URL, including the full response JSON, article title, status, and timestamps. The recent-history endpoint returns up to 50 records. |

The cache key includes the source URL, `max_related`, an analysis-code fingerprint, model settings, and search settings. Only `available` or `no_matches` comparison results are cached. If the database is not configured or fails, analysis can run without the cache. Account history is separate from this cache and does not currently have an automatic expiry or a user-facing deletion endpoint.

The response model and endpoint tables below belong to the URL-analysis path. The current API is in §2.6.1.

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

**API.** Base URL `https://frameless-team05-api.vercel.app`. JSON over HTTPS. Demo accounts can be provisioned by the team, and `POST /api/v1/auth/register` provides public sign-up. Login returns a bearer token, which is required for account and analysis-history endpoints. `POST /api/analyze` accepts a signed-in session and saves usable results to that account's history. The endpoint itself remains callable without a session.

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

### 2.6.1. Iteration 3: News Tables and API

**Stored data.** The 30 `gold_v5` files produce 56 publishers, 30 clusters, 178 articles (30 feed articles and 148 comparison-only articles), 91 findings, 91 shared propositions, and 160 comparisons.

```mermaid
erDiagram
    Publisher ||--o{ Article : "publishes"
    StoryCluster |o--o{ Article : "groups"
    StoryCluster ||--o{ SharedProposition : "owns"
    Article ||--o{ ExpressionFinding : "source of"
    SharedProposition |o--o{ ExpressionFinding : "shared by"
    ExpressionFinding ||--o{ FindingComparison : "compared by"
    Article ||--o{ FindingComparison : "target of"
    UserAccount ||--o{ SavedArticle : "saves"
    Article ||--o{ SavedArticle : "saved as"
    UserAccount ||--o{ UserPublisherFollow : "follows"
    Publisher ||--o{ UserPublisherFollow : "followed by"

    Publisher {
        string code UK
        string name_ko
    }
    StoryCluster {
        string category
        string analysis_status
        string analysis_version
    }
    Article {
        string canonical_url UK
        string title
        text body_text
        string content_hash
        datetime published_at
        bool is_feed_visible
    }
    SharedProposition {
        text normalized_proposition
        text comparison_overview
    }
    ExpressionFinding {
        text source_sentence_text
        text marker_text
        json categories
        text explanation
    }
    FindingComparison {
        text target_sentence_text
        text target_marker_text
        string target_owner
        int display_rank
    }
```

A finding is one displayable marker in one source sentence. A comparison is one sentence and marker in another article. Offsets are stored with both, and the schema has no field for a bias or truth score.

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/auth/register`, `login`, `logout`; `GET /api/v1/auth/me` | Accounts and sessions |
| `GET /api/v1/publishers`; `PUT /api/v1/me/followed-publishers` | Publisher list and follows |
| `GET /api/v1/articles` | Feed and search: optional `category`, `scope`, `q`, `publisher`, `cursor`, `limit` |
| `GET /api/v1/articles/{id}` | One stored article |
| `GET /api/v1/articles/{id}/analysis` | Analysis state and findings. Starts no work |
| `GET /api/v1/saved-articles`; `PUT`, `DELETE /api/v1/saved-articles/{id}` | Saved articles |

Every endpoint except register, login, and logout requires a bearer token. The full contract is in `specs/product/news-app-v1.md`.

## 2.7. Android App

The app uses MVVM. `AuthViewModel` manages sign-in, and `NewsViewModel` owns feed, search, saved, and Reader state (§2.7.1). The diagram and table below describe the Iteration 2 analysis flow under `AnalysisViewModel`. Those screens still compile but are not reachable from the app.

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

In that flow, `Success` led to **ReaderScreen** when the response contained `reader`, and to the legacy **ComparisonScreen** otherwise.

| Screen | Content |
| --- | --- |
| Login | Username and password fields; invalid credentials show a concise message |
| Import and Recent Analyses | URL field, validation and server error messages, and recent account history |
| Loading | Step messages while the request runs (timer-based, not real pipeline progress) |
| Reader | Extracted input article. Only sentences with a verified A–G difference are highlighted and tappable (pairs without a difference stay in `reader.pairs` and are not shown as targets). I1 ★ appears at the end of the source sentence and opens its evidence when tapped. Tapping a highlighted sentence opens a bottom sheet focused on the corresponding sentence in a related article, with the relation and A–G category names. The sheet can be expanded to read the full related article, and swiped to move between related articles. Article-page links. `ReaderStatusNotice` explains partial results by failed stage (search, candidate fetch, alignment, ★ review) |
| Comparison (legacy) | Issue groups, source evidence cards, I1–I5 rubric sections, and a "no result" screen |

### 2.7.1. Iteration 3: Clients

**Android.** `FrameLESSApp` routes between the feed, saved list, and Reader (`NewsRoute`). In the Reader, a toggle turns markers on and off. Selecting a marker opens a short preview, then a comparison sheet with one overview and up to three publisher pages. Session data is kept in encrypted storage.

**Web.** A React single-page app with TanStack Query. The Reader keeps an analysis rail beside the article and has no toggle.

Screens and states are specified in `specs/ui/news-app-v1-ui.md`.

## 2.8. Design Decisions and Neutrality

The tables below record the decisions for the URL-analysis path. Iteration 3 decisions are in §2.8.1.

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

### 2.8.1. Iteration 3 Decisions

| Decision | Reason and trade-off |
| --- | --- |
| Prepare analysis before reading | Reading never waits for a model. Coverage is limited to imported data |
| Store exact article text and offsets | A marker can be checked against the text at import and at read. A changed article is rejected, not overwritten |
| One finding per marker, with optional comparisons | Equivalent or merely related sentences do not become rows |
| The feed shows only source articles | The feed stays simple. Comparison articles are support data |
| Keep the URL-analysis code | The product specification allows it. It leaves extra modules and a public endpoint |

The neutrality rule has not changed: no bias scores and no truth scores. Comparisons are anchored on one source article, so a marker on the source does not mean that outlet is more loaded.

## 2.9. Security and Privacy

* `OPENROUTER_API_KEY`, `GOOGLE_API_KEY`/`GEMINI_API_KEY`, NAVER credentials, `DATABASE_URL`, and `DJANGO_SECRET_KEY` exist only as server environment variables. They are not in the repository or the APK.
* **SSRF.** The server rejects local names, IP literals, credentials, custom ports, and non-HTTP(S) URLs, including at redirects. It now resolves the host, requires every resolved address to be a public IP, and connects directly to the checked address. User article URLs do not use the system HTTP proxy. Redirects from the NAVER search API are blocked so the credentials are not forwarded.
* **Cache contents.** The cache stores the final response, which includes extracted article text, for up to five minutes. It does not store prompts or model transcripts. The database is a Supabase project in Seoul with the Data API disabled.
* **Logs.** Logs contain request IDs, stages, error codes, durations, call counts, and token usage. They do not contain article text, prompts, model responses, keys, or tracebacks.
* Login uses opaque bearer sessions that expire after 30 days; only a token digest is stored. The analysis endpoint remains public, while account and history endpoints require a valid session.
* **Open risk.** The analysis slot protects one process only, and there is no shared rate limit. The API can therefore receive anonymous analysis requests.
* **Open risk.** Account history stores the full response, including extracted article text, without automatic expiry or a user-facing deletion endpoint.
* **Open risk.** The `missing_configuration` error message lists server environment-variable names. Replace it with a user-facing message before wider release.

### 2.9.1. Added in Iteration 3

* The read path needs no model or search credential.
* Passwords use Django password hashers. Sessions on the news API follow the same token rules as above.
* Feed, article, analysis, and saved-article endpoints require a valid session. Saved articles and follows are scoped to the token's user.
* **Open risk.** Registration and login have no rate limit, and password reset and account deletion do not exist. The product specification requires these, and a publisher-policy review of stored full text, before any external release.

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

## 3.1. Iteration 3 Status and Next Steps

| Area | Status at `862b8b0` |
| --- | --- |
| News data | 30 cases imported through `import_gold_dataset`. No human evaluation has been recorded yet |
| Read API and clients | Accounts, feed, search, Reader, saved articles, and follows are implemented on Android and Web |
| Offline analysis code | Used to produce the 30 cases. It is currently outside the repository. `TODO(team): record the Claude model ID, prompt revision, and run dates` |
| I-series analysis, including I1 | Deferred |
| Testing evidence | See the Testing Documentation. The recorded release smoke is at `ff16cd1`; later commits changed search and Android input handling |

**Planned next.**

1. Run the five-event human evaluation (NFR-04, NFR-05) and record agreement.
2. Move the offline analysis code into the repository.
3. Run per-article analysis before cross-article mapping, as `docs/cluster-analysis-pipeline-lessons.md` recommends. The current 30 cases are anchored on one source article.
4. Align the Web client with the stored analysis states.

# 4. Design Patterns

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| MVVM | `AuthViewModel` and `NewsViewModel` expose screen state to Compose UI | Keeps login, feed, search, Reader, and save state out of screen rendering code |
| Repository | `AuthRepository` and `NewsRepository` sit between view models and API or local session storage | Gives the app one place to retrieve account and news data |
| Pipeline orchestration | `analysis/v2/pipeline.py` coordinates retrieval, verification, alignment, and review stages | Keeps each analysis stage distinct and applies the partial-result policy in one place |
| Response adapter | `reader_contract.py` and `v2_adapter.py` build the Reader response from analysis results | Separates internal analysis structures from the response shape consumed by Android |

# Appendix. Iteration 1 Design (History)

Iteration 1 (Rev.1.2) used one synchronous request with no database. The server extracted claims from the input article, retrieved passages from up to three same-event articles by local keyword ranking, and labelled each match `same`, `opposes`, or `different_interpretation`. The app showed claim cards in two groups. Iteration 2 changed this because comparison was limited to extracted claims, related-only content was lost, and the relation labels had no shared rubric. The full Rev.1.2 text is available in this page's revision history.
