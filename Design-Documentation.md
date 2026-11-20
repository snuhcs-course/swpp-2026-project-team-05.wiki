# Project: FrameLESS

## Table of contents

* [[1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)
* [[2. System Design](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#2-system-design)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#2-system-design)
  * [[2.1. System Architecture](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#21-system-architecture)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#21-system-architecture)
  * [[2.2. Components and Technologies](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#22-components-and-technologies)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#22-components-and-technologies)
  * [[2.3. Main Request Flow](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#23-main-request-flow)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#23-main-request-flow)
  * [[2.4. Comparison Method](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#24-comparison-method)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#24-comparison-method)
  * [[2.5. Evidence Validation and Analysis States](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#25-evidence-validation-and-analysis-states)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#25-evidence-validation-and-analysis-states)
  * [[2.6. Data Models and API](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#26-data-models-and-api)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#26-data-models-and-api)
  * [[2.7. Android and Web Apps](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#27-android-and-web-apps)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#27-android-and-web-apps)
  * [[2.8. Design Decisions and Neutrality](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#28-design-decisions-and-neutrality)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#28-design-decisions-and-neutrality)
  * [[2.9. Security and Privacy](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#29-security-and-privacy)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#29-security-and-privacy)
* [[3. Iteration 4 Status and Planned Design Changes](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#3-iteration-4-status-and-planned-design-changes)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#3-iteration-4-status-and-planned-design-changes)
* [[4. Design Patterns](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#4-design-patterns)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#4-design-patterns)
* [[Appendix. Iteration 1 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-1-design-history)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-1-design-history)
* [[Appendix. Iteration 2 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-2-design-history)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-2-design-history)
* [[Appendix. Iteration 3 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-3-design-history)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-3-design-history)

Testing plans and results are in the separate **Testing Documentation** page.

# 1. Document Revision History

| Version | Date | Description |
| --- | --- | --- |
| Rev.1.0 | 2026-10-06 | Initial architecture, analysis design, API, data models, and prototype report |
| Rev.1.1 | 2026-10-09 | Aligned claims with the Iteration 1 code and requirements; separated design, testing, and status |
| Rev.1.2 | 2026-10-09 | Clarified the NFR-02 timing target; made comparison-methodology research the first priority |
| Rev.2.0 | 2026-10-21 | Replaced the Iteration 1 flow with the full-text Reader pipeline (v2): rubric-based comparison (A–G, I1), search fallbacks, OpenRouter model routing, shared PostgreSQL result cache, MVVM Android app, partial-result states. Moved testing to the Testing Documentation. Kept Iteration 1 as an appendix |
| Rev.2.1 | 2026-10-23 | Updated the design to reflect the integrated login and analysis history, Reader evidence rules, API behavior, and current implementation status. |
| Rev.3.0 | 2026-11-06 | Replaced the Iteration 2 flow with the news reading app: analysis prepared offline and stored in the database (rubric v5), news tables and `/api/v1`, Web client, search, saved articles, and followed publishers. Kept Iteration 2 as an appendix. |
| Rev.4.0 | 2026-11-20 | Added guest reading, Android offline reading of saved articles (Room), link analysis with the staged A–G pipeline (v6) and daily limits, the Economy category and economic lens, the first-run tutorial, and in-app reading of compared articles. Recorded the planned event-level analysis redesign and reading-interaction changes from the 2026-11-19 team meeting. Kept Iteration 3 as an appendix. |

This revision describes branch `iteration-4-demo` at commit [`[9da4d12](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/9da4d12)`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/9da4d12) (2026-11-20). Its application code is the same as `main` at [`[71bfe87](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/71bfe87)`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/71bfe87) (2026-11-18); later commits on the branch add documentation and the demo video. Work merged into `main` after the demo branch, and Android UI branches not yet merged, are listed in §3.

# 2. System Design

## 2.1. System Architecture

FrameLESS is an Android app and a Web client backed by a Django API deployed as a Vercel function in the Seoul region (`icn1`). Anyone can browse, search, and read stored articles with their stored analysis; signing in adds saved articles and followed publishers. Analysis for the feed is prepared offline and written to PostgreSQL through import commands, so reading an article never calls a model.

The one exception is **link analysis** (Android): a reader pastes an article link, and the server finds related coverage, runs the staged A–G analysis with a model during that request, and imports the result. These clusters are hidden from the feed.

```mermaid
flowchart LR
    ANDROID["Android app<br/>Room cache for saved articles"] --> API["Django API /api/v1"]
    WEBAPP["Web app"] --> API
    API --> DB[("PostgreSQL")]
    PIPE["Offline analysis code<br/>Claude Opus, outside the repository"] --> GOLD["JSON files<br/>server/fixtures/gold_v5"]
    GOLD --> IMPORTER["import_gold_dataset"]
    ECON["Offline economic pipeline<br/>outside the repository"] --> NEWSIMP["import_news_dataset"]
    IMPORTER --> DB
    NEWSIMP --> DB
    API -->|"link analysis only"| STAGED["Staged A-G analysis v6<br/>server/analysis/staged"]
    STAGED --> SEARCH["NAVER search,<br/>article websites"]
    STAGED --> LLM["Gemini via OpenRouter"]
```

## 2.2. Components and Technologies

| Component | Responsibility | Main code |
| --- | --- | --- |
| News API | Validate input, require a session, build JSON responses | `server/api_v1.py` |
| Read queries | Feed pages, signed cursors, article detail, analysis projection | `server/news_queries.py` |
| Search, saved articles, follows | Search rules, saved articles, followed publishers | `server/article_search.py`, `server/saved_articles.py`, `server/publisher_follows.py` |
| Accounts | Registration, login, sessions | `server/api_v1.py`, `server/authentication.py`, `ui/viewmodel/AuthViewModel.kt`, `data/AuthRepository.kt` |
| Data import | Convert `gold_v5` files and other reviewed datasets and write validated rows | `server/gold_dataset.py`, `server/news_import.py`, `import_gold_dataset`, `import_news_dataset` |
| Link analysis | Validate the link, check stored URLs, discover related coverage, run the staged analysis, import the result, enforce daily limits | `server/api_v1.py` (`link_analyses`), `server/analysis/staged/` |
| Economic lens | Validate the stored lens and project it for the Reader | `server/economic_lens.py` |
| Stored analysis source | The JSON files the importer reads | `server/fixtures/gold_v5/` |
| Android | Feed, Reader, saved screens, link-analysis sheet, tutorial, with their state and data access | `ui/FrameLESSApp.kt`, `ui/screens/NewsFeedScreen.kt`, `ui/screens/NewsReaderScreen.kt`, `ui/screens/NewsSavedScreen.kt`, `ui/screens/LinkAnalysisSheet.kt`, `ui/screens/OnboardingScreen.kt`, `ui/viewmodel/NewsViewModel.kt`, `ui/viewmodel/TutorialViewModel.kt`, `data/NewsRepository.kt`, `data/NewsApi.kt` |
| Android offline cache | Keep the body and analysis of saved articles on the device | `data/NewsCache.kt`, `data/local/` (Room database, DAO, entities) |
| Web | Login and guest entry, feed and search, Reader with analysis rail and economic lens, saved list | `web/src/pages/` |

**Technologies.** Android: Kotlin, Jetpack Compose, Material 3, `ViewModel`, `HttpURLConnection`, `org.json`. Server: Python, Django 5.2, `trafilatura` and `lxml` (extraction), `jsonschema` (output validation), `psycopg` (PostgreSQL), `google-genai`. Web: React 19, `react-router-dom`, TanStack Query, Tailwind CSS, Vite. Android adds `androidx.security:security-crypto`, `material-icons-core`, and Room 2.8 (local cache). The staged analysis adds `kiwipiepy` (Korean morphological analysis) and `httpx`. GitHub Actions runs the Web, backend, and Android jobs.

## 2.3. Main Request Flow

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

Selecting a marker uses data already loaded and sends no request. A failed analysis request leaves the article readable. The bearer token is optional on these three requests: a guest gets the same article and analysis, and a signed-in reader also gets saved state. The feed loads its next page when the reader taps a "more" button.

**Offline (Android).** When the network fails, a signed-in Android reader can reopen a saved article whose body and verified analysis are already in the Room cache. Search, the Following feed, and saving or unsaving do not work offline.

**Link analysis (Android).**

```mermaid
sequenceDiagram
    participant C as Android app
    participant A as Django API
    participant D as PostgreSQL
    participant W as NAVER and article websites
    participant M as Gemini via OpenRouter
    C->>A: POST /api/v1/link-analyses {url}
    A->>D: Stored URL?
    alt already stored
        A-->>C: article_id, status existing
    else new link
        A->>A: Check daily limits and the analysis slot
        A->>W: Fetch source, discover and verify up to three related articles
        A->>M: Staged A-G questions (S2, S4a, S4b)
        A->>D: Import as a cluster hidden from the feed, record usage
        A-->>C: article_id, status created, highlight_count
    end
    C->>A: GET /api/v1/articles/{id} and /analysis
```

The request is synchronous (the Android read timeout is five minutes), and one link analysis runs at a time per server process.

## 2.4. Comparison Method

The data in the database is generated by the team's offline analysis code with Claude Opus. That code is outside this repository: `gold2_tools.py` searches, fetches, and selects articles; `gold_brief.md` and `issue_brief.md` are the model instructions; `gold_to_app_json.py` writes the JSON in `server/fixtures/gold_v5/`.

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

The issue map (stage 3) is a review artifact and is not stored in the database. Finding counterpart sentences, separating reporter wording from attributed speech, and assigning a code are model decisions, made in one annotation call and rechecked in a separate review call.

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

A candidate is withheld if it fails any condition above or falls under its code's exclusions. A withheld candidate is not stored or displayed; this does not mean that no difference exists. Strength (1 or 2) stays in the source files and is not stored in the database.

**Known limits.**

- A–G covers only the same content worded differently. Inclusion, voice selection, and headline framing are visible only in the issue map, which is not stored.
- Comparisons are anchored on one source article, so a difference between two comparison articles is not captured.
- The verb groups and certainty stages are the team's working hypothesis. The literature provides marker lists, not grades.
- The evidence base for the rubric categories is Recasens et al. (2013); Martin and White (2005); Saurí and Pustejovsky (2012); and Korean media-language studies such as 김병건 (2016) and 김병홍 (2018).

**Staged A–G analysis (v6, link analysis only).** Link analysis cannot wait for the offline Opus workflow, so it uses a pipeline in the repository where code builds every structure and the model only chooses among options:

| Stage | Done by | Work |
| --- | --- | --- |
| S0 | Code | Tokenize sentences with Kiwi (content words, parts of speech, quotations, clause endings) |
| S1 | Code | Pair source and comparison sentences by character-pair similarity |
| S2 | Model (low effort) | For each pair: actor, action, scene, and kind of each sentence; code decides same event, naming pair, or no pair |
| S3 | Code | Candidates: runs of up to three words in one sentence that the other lacks |
| S4a | Model (low effort) | For each candidate: counterpart words, whose words, kind of difference |
| S5a | Code | Word lists (staged lexicon) and parts of speech decide what is and is not a difference and assign the A–G letter |
| S4b | Model (medium effort) | Whether the two expressions name the same thing, which is stronger, whether a reader would notice |
| S5b–S6 | Code | Keep at most two items per sentence pair; write explanations from templates |

The model is `google/gemini-3.8-flash` through OpenRouter (`FRAMELESS_STAGED_MODEL`). Feed data still comes from the offline v5 workflow above, so the two paths can judge the same kind of wording differently.

**Economic lens (Economy category).** Economy articles often agree on facts and differ in what they put in front. For an economy cluster, each article may carry an `economic_context`: the event as a keyword (for example 한은 기준금리 2.50%로 인하) and one or two views in the article's own words, each with a stance (`CONCERN`, `OPTIMISM`, `LIMITED`, `OBSERVED`) and, for observed changes, a direction (`UP`, `DOWN`, `SWING`). The lens is produced by an offline economic pipeline and reviewed before import; the API never computes it. Rules extract the event keyword and the view phrase, and a model answers only the closed questions the rules leave open. The importer rejects a lens outside economy clusters or one whose phrase is not in the cited sentence. The lens does not judge whether an article is right or biased.

## 2.5. Evidence Validation and Analysis States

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

Passing proves grounding, not semantic correctness.

`--replace-news` also deletes saved articles and follows, because they reference the replaced rows.

| Analysis state | Reader behavior |
| --- | --- |
| `READY` with findings | Show highlights |
| `READY` with no findings | Say that nothing displayable was confirmed. Do not call the article neutral |
| `PARTIAL` | Show the verified subset |
| `NOT_STARTED`, `FAILED`, `UPDATING` | Keep the article readable and say that analysis is unavailable |

## 2.6. Data Models and API

**Persistent data.** The server stores accounts, sessions, news articles, stored analysis, saved articles, and followed publishers.

| Model | Purpose and stored data |
| --- | --- |
| `UserAccount` (`frameless_user_account`) | Stores the account name, optional email, developer flag, and password hash. |
| `AuthSession` (`frameless_auth_session`) | Stores a SHA-256 digest of the opaque bearer token and its expiry; sessions expire after 30 days. |
| `AnalysisRecord` (`frameless_analysis_record`) | Reused to count link analyses: one row per paid run with a hash of the caller's address, not tied to an account. |

`StoryCluster.category` now includes `ECONOMY` (migration `0011`). `Article.economic_context` holds the economic lens (nullable JSON). A short-lived `StoryCluster.economic_comparison` field was removed in migration `0012`.

**Android local data.** A Room database (`FrameLESSDatabase`) caches saved articles and their analysis per account: `CachedArticleEntity`, `CachedAnalysisEntity`, and `CachedSavedArticleEntity`. It is a read cache, not a second news database; the server remains the source of truth.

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
        json economic_context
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

A finding is one displayable marker in one source sentence. A comparison is one sentence and marker in another article. Offsets are stored with both.

**API.** Base URL `https://frameless-team05-api.vercel.app`. JSON over HTTPS. Login and registration return a bearer token. Reading endpoints (publishers, feed and search, article, analysis) accept an optional token; saved articles, followed publishers, the `FOLLOWING` feed scope, and `me` require one. The full contract, including error codes, is in `specs/product/news-app-v1.md`.

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /api/v1/auth/register` | `email`, `username`, `password`, `password_confirmation` | `201` with bearer token, expiry, and account summary |
| `POST /api/v1/auth/login` | `identifier` (email or username), `password` | Bearer token, expiry, and account summary |
| `POST /api/v1/auth/logout` | Optional bearer token | `204`; deletes the session |
| `GET /api/v1/auth/me` | Bearer token required | Current account summary |
| `GET /api/v1/publishers` | Optional bearer token | Publishers, with follow state when signed in |
| `PUT /api/v1/me/followed-publishers` | `publisher_codes` array | Followed publisher codes |
| `GET /api/v1/articles` | Optional `category` (`POLITICS`, `SOCIETY`, `ECONOMY`), `scope` (`FOLLOWING` needs a token), `publisher`, `q`, `cursor`, `limit` (1–50) | Article rows and next cursor |
| `GET /api/v1/articles/{id}` | Optional bearer token | Exact title and body, publisher, category, time, original URL, and economic lens where present |
| `GET /api/v1/articles/{id}/analysis` | Optional bearer token | Analysis state and findings with comparisons |
| `POST /api/v1/link-analyses` | `url`; optional bearer token | `article_id`, `status` (`existing` or `created`), `highlight_count`. `429 DAILY_LIMIT` over the daily limit, `429` with `Retry-After: 30` while busy |
| `GET /api/v1/saved-articles` | Optional `cursor`, `limit` (1–50) | Saved article rows and next cursor |
| `PUT`, `DELETE /api/v1/saved-articles/{id}` | Bearer token required | `PUT`: saved state and time. `DELETE`: `204` |

## 2.7. Android and Web Apps

The Android app uses MVVM. `AuthViewModel` manages sign-in, `NewsViewModel` owns feed, search, saved, link-analysis, and Reader state, and `TutorialViewModel` owns the tutorial. `FrameLESSApp` routes between the feed, saved list, and Reader. Session data is kept in encrypted storage.

| Area | Android behavior |
| --- | --- |
| Guest | Feed, search, Reader, and analysis work without signing in. Following, Saved, and saving show a sign-in prompt |
| Feed | Politics, Society, and Economy tabs. A "more" button loads the next page. The header has `?` (tutorial), `+` (link analysis), and search. Search shows only a prompt until a query is typed |
| Reader | A toggle turns markers on and off. Selecting a marker opens a short preview, then a comparison sheet with one overview and up to three publisher pages. `이 기사 읽기` opens the compared article inside the app; `원문 보기` opens the publisher site. Economy articles show the economic lens |
| Link analysis | A bottom sheet validates the URL, shows progress for about one to two minutes, and opens the result in the Reader. A server without the API shows an update message instead of a raw error |
| Tutorial | Three onboarding pages on first launch, then three coach marks on the first article with findings. Skippable at every step and replayable from `?`. Includes an A–G label guide |
| Offline | Saved articles with a complete cached body and analysis reopen without a network |

The Web client is a React single-page app with TanStack Query. Guests can read without signing in. The Reader keeps an analysis rail beside the article, has no toggle, and shows the economic lens on economy articles. Link analysis, the tutorial, and offline reading are Android only. Screens and states are specified in `specs/ui/news-app-v1-ui.md` and the feature specifications in `specs/features/`.

## 2.8. Design Decisions and Neutrality

| Decision | Reason and trade-off |
| --- | --- |
| Use the team's rubric (A–G) instead of free relation labels | The rubric has defined categories and judgment questions, so results can be reviewed consistently. It is still applied by a model and needs human evaluation |
| Prepare analysis before reading | Reading never waits for a model. Coverage is limited to imported data |
| Store exact article text and offsets | A marker can be checked against the text at import and at read. A changed article is rejected, not overwritten |
| One finding per marker, with optional comparisons | Equivalent or merely related sentences do not become rows |
| The feed shows only source articles | The feed stays simple. Comparison articles are support data |
| Allow reading without an account | Lowers the barrier to trying the app. Saved and Following stay account-specific, so there are no guest bookmarks to merge later |
| Offline reading only for saved articles, read-only | Keeps the offline surface honest (every visible headline opens) and avoids a synchronization engine. No offline search or writes |
| Link analysis with a separate staged pipeline | A pasted link cannot wait for the offline Opus workflow. Code makes most decisions so a cheaper model is enough. The two analysis paths can disagree |
| Daily limits instead of sign-in for link analysis | Every new link is a paid model run. Limits per client address and in total keep cost bounded without requiring an account. Address hashes are stored, not addresses |
| Hide link-analysis clusters from the feed | Avoids mixing reviewed feed data with unreviewed runtime results, and limits republication of fetched articles |
| Economic lens as stored, reviewed data | Economy coverage differs in emphasis more than in wording. The lens is prepared and reviewed offline, so the API stays model-free for reading |
| Keep the URL-analysis code | The product specification allows it. It leaves extra modules and a public endpoint |

Neutrality is defined by procedure and evaluated by measurement, not guaranteed by the model. FrameLESS does not judge truth, assign political leaning, or compute bias scores.

| Component | Criterion and mechanism | Known limitation |
| --- | --- | --- |
| Article selection | Same concrete event, verified from full bodies. Outlet leaning is not an input | Search ranking can favor some publishers |
| Expression (A–G) | The rubric is in §2.4. Only the reporter's wording about the same content is compared; neutral reporting verbs alone are excluded from A | Comparisons are anchored on one source article, so a marker on the source does not mean that outlet is more loaded |
| Economic lens | Event keyword and each outlet's view in its own words; stance from explicit evaluative words only | Stance categories are coarse; the lens covers only economy clusters |
| Presentation | Categories and cited passages only. No right/wrong labels, outlet scores, or political colors. The tutorial states that FrameLESS shows wording differences, not bias | Category explanations and evidence still need review with readers |

## 2.9. Security and Privacy

* `OPENROUTER_API_KEY`, `GOOGLE_API_KEY`/`GEMINI_API_KEY`, NAVER credentials, `DATABASE_URL`, and `DJANGO_SECRET_KEY` exist only as server environment variables. They are not in the repository or the Android or Web client.
* **SSRF.** The server rejects local names, IP literals, credentials, custom ports, and non-HTTP(S) URLs, including at redirects. It now resolves the host, requires every resolved address to be a public IP, and connects directly to the checked address. User article URLs do not use the system HTTP proxy. Redirects from the NAVER search API are blocked so the credentials are not forwarded.
* The database is a Supabase project in Seoul with the Data API disabled.
* Login uses opaque bearer sessions that expire after 30 days; only a token digest is stored. Reading endpoints are public; account, saved-article, and follow endpoints require a valid session.
* **Link analysis.** URLs are validated before any fetch (scheme, host, no local or IP hosts, ports, or user info), and the fetcher pins checked public DNS results. Callers that are not developer accounts are limited per client address (`FRAMELESS_LINK_ANALYSIS_PER_CLIENT_DAILY`, default 3) and in total (`FRAMELESS_LINK_ANALYSIS_DAILY`, default 30). Usage rows store a hash of the address, never the address, and are not linked to accounts.
* **Android cache.** The Room cache holds saved article text and analysis on the device, keyed by account.
* **Open risk.** The daily limits are counted in the database but the analysis slot protects one process only, so concurrent link analyses on different instances are not serialized. The legacy `/api/analyze` endpoint is still public.
* **Open risk.** The `missing_configuration` error message lists server environment-variable names. Replace it with a user-facing message before wider release.
* **Open risk.** Registration and login have no rate limit, and password reset and account deletion do not exist. Stored full text, including articles fetched by link analysis, needs a publisher-policy review before public release.

# 3. Iteration 4 Status and Planned Design Changes

## 3.1. Status at `iteration-4-demo`

| Area | Status |
| --- | --- |
| Feed data | 30 politics and society cases from the offline v5 workflow. Economy clusters come from the offline economic pipeline. Human evaluation (NFR-04, NFR-05) is pending |
| Guest and offline reading | Implemented (Android and Web guest; Android offline for saved articles) |
| Link analysis | Implemented on Android with the staged v6 pipeline and daily limits. Deprioritized after the 2026-11-19 meeting (§3.2) |
| Economy category and economic lens | Implemented on Android and Web |
| First-run tutorial | Implemented on Android. Its specification is still marked as needing a team product decision, because earlier specifications listed onboarding as a non-goal |
| Heuristic-evaluation fixes | In-app reading of compared articles, comparison navigation, feed "more" button, search prompt, search recovery |
| Offline analysis code (v5) | Still outside the repository. The staged v6 code is in the repository |

**Unmerged Android UI branches (2026-11-19, based on `71bfe87`).** Each adds a draft specification and tests and changes presentation only (no API, database, or pipeline change).

| Branch | Change |
| --- | --- |
| `feat/iter4-feed-ui-refresh` | Home feed visual refresh (menu for link analysis and tutorial, off-white and navy palette, serif headlines, drawn category artwork) and a paired-expression panel at the top of each comparison page |
| `feat/iter4-paired-comparison` | A `표현 비교` card in the comparison sheet showing the source expression and the compared expression together |
| `feat/iter4-reader-issue-summary` | A `비교 포인트` section above the article that lists comparisons before the reader finds a highlight |

The first two branches both add a paired-expression view, so the team needs to choose one before merging.

## 3.2. Planned Design Changes (team meeting, 2026-11-19)

Feedback after Iteration 3 was that FrameLESS compares very similar articles only sentence by sentence, while readers come for different perspectives on one event. The team agreed on the following direction. **None of it is in `iteration-4-demo`.**

**Started after the demo branch.** PR #105 (merged into `main` on 2026-11-20, after `iteration-4-demo` was created) implements a first Web version of items 1 and 2 for events analyzed offline over about ten outlets: a nullable `StoryCluster.issue_table` (the event in one line, its issues with each outlet's position or "reports facts only", the facts reported alike, and A–G wording differences between two outlets inside each issue) and a nullable `Article.frame_context` (the article's frame from the Media Frames Corpus categories with one supporting sentence), added in migration `0013`. The importer validates them against the article text, the analysis API returns a per-article `frame`, and the Web Reader shows a frame box under the publisher line and the issues below the article. Its specification (`specs/features/event-issue-view.md`) is a draft, and Android support and the dataset are not done. This revision describes it only here; the next revision will move it into §2.

**1. Event-level analysis without a source article.** The current analysis is anchored on one source article. Moving from article A to compared article B can land on an article with little analysis, and differences between two comparison articles (B and C) are never found. The planned analysis:

- analyzes all articles of one event together, with no source article at analysis time (the article a reader opens becomes the reference only in the UI);
- finds A–G differences in every article, extracts a list of **issues that belong to the event**, and assigns each article's sentences to issues;
- ends only when every displayed article is analyzed, with symmetric links (if A links to B, B links to A);
- uses a strong model in one pass (Claude Opus) to produce the demo dataset, instead of a fine-grained multi-stage pipeline;
- caps the number of publishers per event (5–6 or up to 10, to be decided by experiment) and splits events by date.

```mermaid
flowchart TD
    E["One event, articles from up to N publishers"] --> X["Strong model, one pass"]
    X --> AG["A-G differences in every article"]
    X --> IS["Event-level issue list"]
    AG --> MAP["Assign sentences to issues"]
    IS --> MAP
    MAP --> CHK{"Every article analyzed,<br/>links symmetric?"}
    CHK -- "No" --> X
    CHK -- "Yes" --> IMP["Import"]
```

Expected data-model impact: issues become event-level rows linked to sentences in several articles, and findings no longer need a source article. The exact schema is open.

**2. Event and frame summary box.** A box at the top of the Reader shows the event in one line and how this article frames it. Comparison with other outlets stays at the bottom, like related articles. This generalizes the economic lens to politics and society. It should be produced inside the analysis above, not as a separate step, so that its quality stays consistent.

**3. Finding articles with different stances.** Related-coverage search should prefer articles with different stances on the event, not only similar wording.

**4. Fewer interruptions while reading.** Opening a sheet for each marker breaks reading. Candidates: on Web, a hover tooltip with the other outlets' expressions; on Android, an adjustable reading line around two-thirds down the screen that shows a small bubble when a marked expression stays on it for 0.5–1 second. Tapping the bubble opens a one-glance comparison table, then the original or the explanation. A card-by-card reading mode was rejected because it breaks the continuity of an article. A prototype is planned before deciding.

**5. Feed with several articles per event.** Without a source article, the feed needs a rule for showing one event covered by many publishers (for example one article per event, or an event tab with publishers to swipe). Open.

**6. Link analysis is deprioritized.**

**Risk.** Showing every A–G difference can produce too many highlights in one article. Differences that change the frame (for example 윽박질렀다 vs 얘기했다) need priority over descriptive ones.

# 4. Design Patterns

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| MVVM | `AuthViewModel` and `NewsViewModel` expose screen state to Compose UI | Keeps login, feed, search, Reader, and save state out of screen rendering code |
| Repository | `AuthRepository` and `NewsRepository` sit between view models and API or local session storage | Gives the app one place to retrieve account and news data |
| Data Access Object | `NewsCacheDao` behind `NewsCache` (Room) | Keeps offline cache queries out of the repository and screens |

At least two patterns will be documented in detail (location, motivation and alternatives, benefit, code, roles) in Iteration 5.

# Appendix. Iteration 1 Design (History)

Iteration 1 (Rev.1.2) used one synchronous request with no database. The server extracted claims from the input article, retrieved passages from up to three same-event articles by local keyword ranking, and labelled each match `same`, `opposes`, or `different_interpretation`. The app showed claim cards in two groups. Iteration 2 changed this because comparison was limited to extracted claims, related-only content was lost, and the relation labels had no shared rubric. The full Rev.1.2 text is available in this page's revision history.

# Appendix. Iteration 2 Design (History)

Iteration 2 (Rev.2.1) ran the analysis during one synchronous `POST /api/analyze` request: the server fetched the input article, searched for related coverage, and applied rubric v0.2.1 with Gemini. Iteration 3 changed this because users waited for one long request and results depended on live search and model providers. The code remains under `server/analysis/` and its routes still respond, but the apps do not call them. The full Rev.2.1 text is available in this page's revision history.

# Appendix. Iteration 3 Design (History)

Iteration 3 (Rev.3.0) turned FrameLESS into a news reading app: analysis was prepared offline with Claude Opus (rubric v5), imported into PostgreSQL, and read through `/api/v1` by Android and Web clients that required sign-in. Iteration 4 kept this structure and added guest and offline reading, link analysis, the Economy category, and the tutorial. The full Rev.3.0 text is available in this page's revision history.