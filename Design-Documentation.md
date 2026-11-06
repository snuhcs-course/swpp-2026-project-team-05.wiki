# Project: FrameLESS

## Table of contents

* [1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)
* [2. System Design](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#2-system-design)
  * [2.1. System Architecture](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#21-system-architecture)
  * [2.2. Components and Technologies](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#22-components-and-technologies)
  * [2.3. Main Request Flow](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#23-main-request-flow)
  * [2.4. Comparison Method](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#24-comparison-method)
  * [2.5. Evidence Validation and Analysis States](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#25-evidence-validation-and-analysis-states)
  * [2.6. Data Models and API](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#26-data-models-and-api)
  * [2.7. Android and Web Apps](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#27-android-and-web-apps)
  * [2.8. Design Decisions and Neutrality](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#28-design-decisions-and-neutrality)
  * [2.9. Security and Privacy](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#29-security-and-privacy)
* [3. Iteration 3 Status and Next Steps](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#3-iteration-3-status-and-next-steps)
* [4. Design Patterns](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#4-design-patterns)
* [Appendix. Iteration 1 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-1-design-history)
* [Appendix. Iteration 2 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-2-design-history)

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

This revision describes branch `iteration-3-demo` at commit [`862b8b0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/862b8b0ff6020f9ac114b391bf6522db07e3eb4b) (2026-11-06).

# 2. System Design

## 2.1. System Architecture

FrameLESS is an Android app and a Web client backed by a Django API deployed as a Vercel function in the Seoul region (`icn1`). Users sign in, browse or search stored articles, and read analysis stored in PostgreSQL. The team's offline analysis code generates that analysis before reading and writes it to the database through an import command, so no read request calls a model.

```mermaid
flowchart LR
    ANDROID["Android app"] --> API["Django API /api/v1"]
    WEBAPP["Web app"] --> API
    API --> DB[("PostgreSQL")]
    PIPE["Offline analysis code<br/>Claude Opus, outside the repository"] --> GOLD["JSON files<br/>server/fixtures/gold_v5"]
    GOLD --> IMPORTER["import_gold_dataset"]
    IMPORTER --> DB
```

## 2.2. Components and Technologies

| Component | Responsibility | Main code |
| --- | --- | --- |
| News API | Validate input, require a session, build JSON responses | `server/api_v1.py` |
| Read queries | Feed pages, signed cursors, article detail, analysis projection | `server/news_queries.py` |
| Search, saved articles, follows | Search rules, saved articles, followed publishers | `server/article_search.py`, `server/saved_articles.py`, `server/publisher_follows.py` |
| Accounts | Registration, login, sessions | `server/api_v1.py`, `server/authentication.py`, `ui/viewmodel/AuthViewModel.kt`, `data/AuthRepository.kt` |
| Data import | Convert `gold_v5` files and write validated rows | `server/gold_dataset.py`, `server/news_import.py`, `import_gold_dataset` |
| Stored analysis source | The JSON files the importer reads | `server/fixtures/gold_v5/` |
| Android | Feed, Reader, and saved screens, with their state and data access | `ui/FrameLESSApp.kt`, `ui/screens/NewsFeedScreen.kt`, `ui/screens/NewsReaderScreen.kt`, `ui/screens/NewsSavedScreen.kt`, `ui/viewmodel/NewsViewModel.kt`, `data/NewsRepository.kt`, `data/NewsApi.kt` |
| Web | Login, feed and search, Reader with analysis rail, saved list | `web/src/pages/` |

**Technologies.** Android: Kotlin, Jetpack Compose, Material 3, `ViewModel`, `HttpURLConnection`, `org.json`. Server: Python, Django 5.2, `trafilatura` and `lxml` (extraction), `jsonschema` (output validation), `psycopg` (PostgreSQL), `google-genai`. Web: React 19, `react-router-dom`, TanStack Query, Tailwind CSS, Vite. Android adds `androidx.security:security-crypto` and `material-icons-core`. GitHub Actions runs the Web, backend, and Android jobs.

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

Selecting a marker uses data already loaded and sends no request. A failed analysis request leaves the article readable.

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

A finding is one displayable marker in one source sentence. A comparison is one sentence and marker in another article. Offsets are stored with both.

**API.** Base URL `https://frameless-team05-api.vercel.app`. JSON over HTTPS. Login and registration return a bearer token, which every endpoint except register, login, and logout requires. The full contract, including error codes, is in `specs/product/news-app-v1.md`.

| Endpoint | Request | Response |
| --- | --- | --- |
| `POST /api/v1/auth/register` | `email`, `username`, `password`, `password_confirmation` | `201` with bearer token, expiry, and account summary |
| `POST /api/v1/auth/login` | `identifier` (email or username), `password` | Bearer token, expiry, and account summary |
| `POST /api/v1/auth/logout` | Optional bearer token | `204`; deletes the session |
| `GET /api/v1/auth/me` | Bearer token required | Current account summary |
| `GET /api/v1/publishers` | Bearer token required | Publishers with their follow state |
| `PUT /api/v1/me/followed-publishers` | `publisher_codes` array | Followed publisher codes |
| `GET /api/v1/articles` | Optional `category`, `scope`, `publisher`, `q`, `cursor`, `limit` (1–50) | Article rows and next cursor |
| `GET /api/v1/articles/{id}` | Bearer token required | Exact title and body, publisher, category, time, and original URL |
| `GET /api/v1/articles/{id}/analysis` | Bearer token required | Analysis state and findings with comparisons |
| `GET /api/v1/saved-articles` | Optional `cursor`, `limit` (1–50) | Saved article rows and next cursor |
| `PUT`, `DELETE /api/v1/saved-articles/{id}` | Bearer token required | `PUT`: saved state and time. `DELETE`: `204` |

## 2.7. Android and Web Apps

The Android app uses MVVM. `AuthViewModel` manages sign-in, and `NewsViewModel` owns feed, search, saved, and Reader state. `FrameLESSApp` routes between the feed, saved list, and Reader. In the Reader, a toggle turns markers on and off. Selecting a marker opens a short preview, then a comparison sheet with one overview and up to three publisher pages. Session data is kept in encrypted storage.

The Web client is a React single-page app with TanStack Query. The Reader keeps an analysis rail beside the article and has no toggle. Screens and states are specified in `specs/ui/news-app-v1-ui.md`.

## 2.8. Design Decisions and Neutrality

| Decision | Reason and trade-off |
| --- | --- |
| Use the team's rubric (A–G) instead of free relation labels | The rubric has defined categories and judgment questions, so results can be reviewed consistently. It is still applied by a model and needs human evaluation |
| Prepare analysis before reading | Reading never waits for a model. Coverage is limited to imported data |
| Store exact article text and offsets | A marker can be checked against the text at import and at read. A changed article is rejected, not overwritten |
| One finding per marker, with optional comparisons | Equivalent or merely related sentences do not become rows |
| The feed shows only source articles | The feed stays simple. Comparison articles are support data |
| Keep the URL-analysis code | The product specification allows it. It leaves extra modules and a public endpoint |

Neutrality is defined by procedure and evaluated by measurement, not guaranteed by the model. FrameLESS does not judge truth, assign political leaning, or compute bias scores.

| Component | Criterion and mechanism | Known limitation |
| --- | --- | --- |
| Article selection | Same concrete event, verified from full bodies. Outlet leaning is not an input | Search ranking can favor some publishers |
| Expression (A–G) | The rubric is in §2.4. Only the reporter's wording about the same content is compared; neutral reporting verbs alone are excluded from A | Comparisons are anchored on one source article, so a marker on the source does not mean that outlet is more loaded |
| Presentation | Categories and cited passages only. No right/wrong labels, outlet scores, or political colors | Category explanations and evidence still need review with readers |

## 2.9. Security and Privacy

* `OPENROUTER_API_KEY`, `GOOGLE_API_KEY`/`GEMINI_API_KEY`, NAVER credentials, `DATABASE_URL`, and `DJANGO_SECRET_KEY` exist only as server environment variables. They are not in the repository or the Android or Web client.
* **SSRF.** The server rejects local names, IP literals, credentials, custom ports, and non-HTTP(S) URLs, including at redirects. It now resolves the host, requires every resolved address to be a public IP, and connects directly to the checked address. User article URLs do not use the system HTTP proxy. Redirects from the NAVER search API are blocked so the credentials are not forwarded.
* The database is a Supabase project in Seoul with the Data API disabled.
* Login uses opaque bearer sessions that expire after 30 days; only a token digest is stored. The legacy analysis endpoint remains public, while account, news, and saved-article endpoints require a valid session.
* **Open risk.** The analysis slot protects one process only, and there is no shared rate limit. The API can therefore receive anonymous analysis requests.
* **Open risk.** The `missing_configuration` error message lists server environment-variable names. Replace it with a user-facing message before wider release.
* **Open risk.** Registration and login have no rate limit, and password reset and account deletion do not exist. Stored full text needs a publisher-policy review before public release.

# 3. Iteration 3 Status and Next Steps

| Area | Status at `862b8b0` |
| --- | --- |
| News data | 30 cases imported through `import_gold_dataset`. Human evaluation is pending |
| Read API and clients | Accounts, feed, search, Reader, saved articles, and follows are implemented on Android and Web |
| Offline analysis code | Used to produce the 30 cases. It is outside the repository |
| Testing evidence | See the Testing Documentation. The recorded release smoke is at `ff16cd1`; later commits changed search and Android input handling |

**Planned next.**

1. Run the five-event human evaluation (NFR-04, NFR-05) and record agreement.
2. Move the offline analysis code into the repository.
3. Run per-article analysis before cross-article mapping, as `docs/cluster-analysis-pipeline-lessons.md` recommends.
4. Align the Web client with the stored analysis states.

# 4. Design Patterns

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| MVVM | `AuthViewModel` and `NewsViewModel` expose screen state to Compose UI | Keeps login, feed, search, Reader, and save state out of screen rendering code |
| Repository | `AuthRepository` and `NewsRepository` sit between view models and API or local session storage | Gives the app one place to retrieve account and news data |

# Appendix. Iteration 1 Design (History)

Iteration 1 (Rev.1.2) used one synchronous request with no database. The server extracted claims from the input article, retrieved passages from up to three same-event articles by local keyword ranking, and labelled each match `same`, `opposes`, or `different_interpretation`. The app showed claim cards in two groups. Iteration 2 changed this because comparison was limited to extracted claims, related-only content was lost, and the relation labels had no shared rubric. The full Rev.1.2 text is available in this page's revision history.

# Appendix. Iteration 2 Design (History)

Iteration 2 (Rev.2.1) ran the analysis during one synchronous `POST /api/analyze` request: the server fetched the input article, searched for related coverage, and applied rubric v0.2.1 with Gemini. Iteration 3 changed this because users waited for one long request and results depended on live search and model providers. The code remains under `server/analysis/` and its routes still respond, but the apps do not call them. The full Rev.2.1 text is available in this page's revision history.
