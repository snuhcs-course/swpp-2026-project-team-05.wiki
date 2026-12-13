# Project: FrameLESS
 
## Table of contents
 
* [1. Document Revision History](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#1-document-revision-history)
* [2. System Design](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#2-system-design)
  * [2.1. System Architecture](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#21-system-architecture)
  * [2.2. Components and Technologies](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#22-components-and-technologies)
  * [2.3. Main Request Flows](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#23-main-request-flows)
  * [2.4. Analysis Data](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#24-analysis-data)
  * [2.5. Evidence Validation and Analysis States](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#25-evidence-validation-and-analysis-states)
  * [2.6. Data Models and API](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#26-data-models-and-api)
  * [2.7. Android and Web Apps](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#27-android-and-web-apps)
  * [2.8. Design Decisions and Neutrality](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#28-design-decisions-and-neutrality)
  * [2.9. Security and Privacy](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#29-security-and-privacy)
* [3. Final Status and Remaining Work](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#3-final-status-and-remaining-work)
  * [3.1. Status at f5b8705](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#31-status-at-f5b8705)
  * [3.2. Work Kept Outside main](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#32-work-kept-outside-main)
* [4. Design Patterns](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#4-design-patterns)
  * [4.1. Repository: NewsRepository](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#41-repository-newsrepository)
  * [4.2. Strategy with Null Object: Telemetry](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#42-strategy-with-null-object-telemetry)
  * [4.3. Refactoring Candidates](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#43-refactoring-candidates)
* [Appendix. Iteration 1–5 Design (History)](https://github.com/snuhcs-course/swpp-2026-project-team-05/wiki/Design-Documentation#appendix-iteration-1-design-history)
 
Testing plans and results are in the separate **Testing Documentation** page, and release checks in the **Release Readiness Report**.
 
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
| Rev.5.0 | 2026-12-04 | Described the event-batch analysis data (event-level issues, reciprocal comparisons, every noticeable comparison with its own reason, view cards, wording tone), the Android four-tab portal with topic feed, Home trends and highlights, images, reactions, annotation dock and comparison sheet, verified email and Google and Kakao sign-in, login throttling, telemetry and problem reports. Retired the link-analysis UI. Documented two design patterns in detail. Kept Iterations 1–4 as appendices. |
| Rev.6.0 | 2026-12-13 | Final revision. Replaced the tone grouping with wording groups (a plain base wording and message groups with a stance), described the editorial Reader and its fixed comparison sheet, removed the issue table from every client, and described the Web client's parity with Android (topic feed, briefing rail, Google sign-in, reactions, phone layout). Added account deletion, the readiness check, article-footer cleaning, the pre-release security review and its fixes (URL analysis disabled on deployed servers, no caching of account responses, production settings), and ONE Store release signing. Recorded that the analysis pipeline stays on its own branch. Kept Iteration 5 as an appendix. |
 
This revision describes `main` at commit [f5b8705](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/f5b8705) (2026-12-13, PR #204). The analysis pipeline that produced the stored data is kept on the branch `feat/pipeline-same-as-db` and is not merged into `main` (§3.2).
 
# 2. System Design
 
## 2.1. System Architecture
 
FrameLESS is an Android news app with a Web client, backed by a Django API deployed as a Vercel function in the Seoul region (`icn1`) and a Supabase PostgreSQL database. Readers browse news topics, open one publisher's article, and read stored annotations that show how other outlets worded the same point. Anyone can read without an account; an account adds saved articles, publisher subscriptions, and reactions. The Android app is distributed through ONE Store; the Web client offers the same reading experience in a browser.
 
All analysis is prepared before reading. The team's event-batch pipeline gathers the coverage of one event, analyzes it with a strong model, and writes reviewed rows to PostgreSQL through an import command. **No request calls a model on the deployed server.** The legacy link-analysis and URL-analysis endpoints remain in the code for local use only and answer `404 ANALYSIS_DISABLED` on production and preview deployments.
 
```mermaid
flowchart LR
    subgraph Clients
        AND["Android app<br/>Kotlin, Compose, MVVM, Room"]
        WEB["Web app<br/>React, TanStack Query"]
    end
    AND --> API["Django API /api/v1<br/>Vercel icn1"]
    WEB --> API
    API --> DB[("Supabase PostgreSQL")]
    API --> WX["Open-Meteo<br/>weather"]
    API --> MK["NAVER stock API<br/>market quotes"]
    API --> MAIL["Gmail SMTP<br/>verification codes"]
    AND --> IDP["Google and Kakao<br/>sign-in"]
    WEB --> IDP
    AND --> FB["Firebase<br/>Analytics, Crashlytics, Performance"]
    AND --> IMG["Supabase Storage<br/>article images"]
    PIPE["Event-batch analysis pipeline<br/>branch feat/pipeline-same-as-db<br/>Claude Opus, NAVER search"] --> DS["Reviewed dataset JSON"]
    DS --> IMP["import_news_dataset<br/>and patch steps"]
    IMP --> DB
    CRON["Vercel cron, daily"] --> API
```
 
## 2.2. Components and Technologies
 
| Component | Responsibility | Main code |
| --- | --- | --- |
| News API | Topic feed, article feed and search, article detail, analysis, saved articles, subscriptions | `server/api_v1.py`, `server/news_queries.py`, `server/article_search.py`, `server/saved_articles.py`, `server/publisher_follows.py`, `server/publisher_ordering.py` |
| Home data | Recent-read trends, reaction-based issues, breaking keywords, weather, market quotes | `server/trends.py`, `server/reactions.py`, `server/weather.py`, `server/markets.py` |
| Analysis projections | Turn stored JSON into the Reader payload after validation: view card, wording groups, wording tone, article frame, economic lens | `server/view_card.py`, `server/wording_groups.py`, `server/wording_tone.py`, `server/event_issues.py`, `server/economic_lens.py` |
| Accounts | Registration with email verification, login, password reset, Google and Kakao sign-in, account deletion, sessions, throttling | `server/auth_api.py`, `server/authentication.py`, `server/auth_throttle.py`, `server/auth_ownership.py`, `server/account_deletion.py` |
| Operations | Readiness check, no-store headers on account-aware responses, production settings | `server/views.py` (`readiness`), `server/account_response_cache.py`, `frameless/settings.py` |
| Data import and repair | Validate and write reviewed datasets, article images, body formatting; remove publisher footers; offline repair of reciprocal comparisons | `server/news_import.py`, `server/article_images.py`, `server/article_body_formatting.py`, `server/article_footers.py`, `server/comparison_repair.py`, `import_news_dataset`, `set_article_images`, `repair_article_footers` |
| Legacy URL analysis | Staged A–G pipeline for a pasted URL; local use only, disabled on deployments | `server/analysis/staged/`, `server/url_analysis_access.py` |
| Android | Four-tab portal, editorial Reader, comparison sheet, accounts, tutorial, telemetry | `ui/FrameLESSApp.kt`, `ui/screens/*` (Reader panels in `EditorialReaderPanels.kt`), `ui/viewmodel/*`, `data/*`, `telemetry/*` |
| Android local data | Room cache of article detail, analysis, and saved articles; in-memory read cache | `data/NewsCache.kt`, `data/NewsReadCache` (in `data/`), Room entities |
| Web | Topic feed with briefing rail, search, Reader with comparison rail or bottom sheet, view card, economic lens, reactions, email and Google login, MY, saved list | `web/src/pages/`, `web/src/components/` |
 
**Technologies.** Server: Python, Django 5.2, PostgreSQL (`psycopg`), Supabase Storage for images. Android: Kotlin, Jetpack Compose, Material 3, `ViewModel` with `StateFlow`, Room, `androidx.security:security-crypto` (session), Credential Manager (Google) and the Kakao SDK, Firebase Analytics, Crashlytics, and Performance Monitoring (only when the build has `google-services.json`). Web: React 19, TanStack Query, Tailwind, Vite. Offline pipeline (branch `feat/pipeline-same-as-db`): Claude Opus through the Claude Code CLI, NAVER News Search, KR-SBERT sentence similarity. Release: ONE Store, with a manual GitHub Actions workflow that signs the APK. CI: GitHub Actions runs the Web, backend, and Android jobs on every pull request.
 
## 2.3. Main Request Flows
 
**Discovery.** Android's Home and News tabs read **topics**, not articles: `GET /api/v1/stories` returns one entry per story cluster with a representative article and the number of publishers, so coverage of one event does not repeat as adjacent rows. Home adds `GET /api/v1/trends` (five topics ordered by distinct readers in the last three hours, topped up with the latest topics), `GET /api/v1/home-highlights` (Issue: topics with the most reactions in 24 hours; Breaking: recent articles matched by title keywords), `GET /api/v1/weather`, and `GET /api/v1/markets`. Weather and market responses are cached by the Vercel CDN (60 seconds in the client, up to 15 and 5 minutes at the edge). Web reads the same topic feed and shows weather, markets, and trends in a side rail; on phones it switches to the app's bottom tabs. Responses that depend on the account (saved state, subscriptions, `FOLLOWING`) are sent with `Cache-Control: private, no-store`.
 
**Reading.**
 
```mermaid
sequenceDiagram
    participant C as Android or Web
    participant A as Django API
    participant D as PostgreSQL
    C->>A: GET /api/v1/articles/{id}
    A->>D: Article, images, formatting, saved state
    A-->>C: Exact title and body, images, body_formatting, economic lens
    C->>A: GET /api/v1/articles/{id}/analysis
    A->>D: Findings, comparisons, cluster contexts
    A-->>C: findings with comparison pages, view_card, frame, economic
    C->>A: POST /api/v1/articles/{id}/view (Android)
    A->>D: Upsert one view per reader and article
    C->>A: GET or PUT /api/v1/articles/{id}/reactions (Android)
```
 
Selecting a highlight uses data already loaded and sends no request. A failed analysis request leaves the article readable. Reading endpoints accept an optional bearer token. A guest is identified for trends only by an opaque `X-Guest-Viewer` value from which the server derives `viewer_key`.
 
**Caching and offline (Android).** `NewsRepository` keeps recent responses in memory (lists, search, and Saved for 60 seconds; publishers for 5 minutes; article detail and verified analysis for 5 minutes) and shares concurrent identical requests. Article detail and analysis are also kept in Room, and analysis is accepted only if its `source_content_hash` matches the article. Without a network, a signed-in reader can reopen saved articles whose body and analysis are already cached; search, feeds, and writes need the network. The cache key never contains the bearer token.
 
**Operations.** A Vercel cron calls `GET /api/internal/trends/cleanup` once a day with `CRON_SECRET` to delete old view rows. `GET /api/ready` reads the article table and returns `200` or `503`, so operators can tell a database outage from an application error; `/api/health` stays the app's liveness check.
 
## 2.4. Analysis Data
 
### 2.4.1. Event-batch pipeline
 
The data in the database is produced in batches of about ten events by the team's pipeline, run with Claude Opus. The pipeline's scripts and runbook are kept on the branch `feat/pipeline-same-as-db` (`pipeline/`, `pipeline/README.md`) and the team decided not to merge them into `main`; `main` contains the import, validation, projection, cleaning, and repair code that every dataset must pass. A dataset made by the pipeline can therefore be checked and imported from `main`, but regenerating analysis needs that branch and model access.
 
```mermaid
flowchart TD
    D["days: list the day's politics and society articles<br/>group those that share title words into events with 3 or more outlets"] --> P["pick: a person chooses events and a reference article"]
    P --> AN["analyze, per event:<br/>collect other outlets with NAVER search and same-event checks<br/>issues and positions across outlets<br/>A-G highlights in reporter wording"]
    AN --> EX["expand: for each highlight, keep every comparison a reader would notice<br/>KR-SBERT candidates, then model judgment<br/>tone of each wording"]
    EX --> DSET["dataset: convert to the import schema<br/>check the import on local SQLite"]
    DSET --> CARD["cards: a view card per article"]
    CARD --> QC{"qc: a separate model call<br/>reads each comparison and card"}
    QC -- "fail" --> DROP["drop the item or the event"]
    QC -- "pass" --> IMP["import: backup, dry run, import_news_dataset"]
    IMP --> PATCH["patch: store comparisons in both directions,<br/>tones and view cards"]
    PATCH --> DB[("PostgreSQL")]
```
 
What changed from Iteration 4:
 
- **Event level.** Issues, positions, and the view card are computed over all collected outlets of an event, not from one source article's point of view.
- **Both directions.** When article A has a comparison to article B, the reverse comparison from B to A is stored too, so a reader who follows a comparison lands on an analyzed article. `comparison_repair.py` adds missing reverse rows to existing data conservatively (inserts only, reusing existing evidence).
- **Every noticeable comparison.** A highlight can carry comparisons to every outlet that words the same point differently; the API returns one page per publisher, with no limit of three.
- **Per-comparison reason.** Each comparison stores its own category and reason (`comparison_summary`), because two outlets can differ from the source in different ways.
- **Wording groups.** For each highlight, the outlets' wordings are collapsed into versions, the plainest becomes the base, and the others are grouped by the message they convey, with a stance toward the highlighted target (`FAVOR`, `AGAINST`, `NONE`, after SemEval-2016 Task 6).
 
### 2.4.2. Comparison rubric (A–G, v5)
 
The A–G rubric of Rev.3.0 is unchanged and still decides what becomes a highlight.
 
The rubric distinguishes information differences (what an article includes) from expression differences (how the same content is worded). Only expression differences are coded A–G. A candidate pair must pass every condition below:
 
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
 
### 2.4.3. Article-level and event-level views
 
| View | Stored as | Shown in | Content |
| --- | --- | --- | --- |
| View card ("이 기사의 시각") | `Article.frame_context["view_card"]` | Android, Web (all categories) | One sentence on what this article focuses on about its event, and the other outlets grouped by side, then by focus within a side. Outlets appear as logos that open their articles. Side keys are stored labels, not political leanings |
| Wording groups | `Article.frame_context["wording_groups"]` | Android comparison sheet, Web comparison rail | For each highlight: the base wording and message groups, each with a headline and a stance. Used to group the comparison list. Only articles that are this highlight's own or its comparison pages are returned |
| Wording tone | `Article.frame_context["wording_tone"]` | Fallback grouping | `POS` (기대·긍정), `FACT` (사실 전달), `NEG` (우려·비판) per wording; used only when a highlight has no wording groups |
| Article frame and event issues | `Article.frame_context`, `StoryCluster.issue_table` | Web: the frame sentence when an article has no view card. Issues: no client | The article's frame (Media Frames Corpus categories) with one supporting sentence, and the event's issues with outlets' positions. The issue view was removed from Web on 2026-12-11; the data stays stored and validated for possible later use |
| Economic lens | `Article.economic_context` | Android, Web (economy) | The event keyword and the article's view in its own words with a stance; the view card replaced the former table of other outlets |
 
All of these are produced offline and reviewed; the API validates them against the stored text and passes them on, and drops any part that refers to an invisible article.
 
**Known limits.**
 
- A–G covers only the same content worded differently. Inclusion and voice selection appear only as issue positions and view-card groups.
- A person chooses each event and its reference article, so coverage follows the team's choices, not all news.
- Tone and view-card sides are model judgments checked by a second model call and spot-checked by a person, not by a full human evaluation (NFR-04, NFR-05).
- The verb groups and certainty stages of the rubric remain the team's working hypothesis.
 
## 2.5. Evidence Validation and Analysis States
 
JSON becomes database rows only through the importer and the patch steps.
 
```sh
python manage.py import_news_dataset reviewed-news.json --dry-run
python manage.py import_news_dataset reviewed-news.json
python manage.py set_article_images images.json --dry-run
```
 
The importer writes in one transaction and rejects the dataset unless every sentence and marker occurs at its offsets in the stored title or body, categories are distinct A–G codes, every comparison target is a visible article of the same event, an existing article's text is unchanged (`content_hash`), and the optional economic, frame, view-card, and formatting fields pass their own validators. Images are registered separately and never change the body or analysis offsets. Passing proves grounding, not semantic correctness.
 
**Article footers.** Publisher copyright notices and hosting-site controls at the end of an article are removed before analysis, but only when the whole terminal block matches a known pattern for that host (NAVER news and a list of audited publishers); an unknown line means nothing is removed. New imports with a contaminated body are rejected. Already stored articles are cleaned only with `repair_article_footers`, which shifts the stored offsets of their analysis together with the text.
 
When a later import moves an article to another cluster, comparisons that were analyzed together are kept (PR #138).
 
| Analysis state | Reader behavior |
| --- | --- |
| `READY` with findings | Show highlights |
| `READY` with no findings | Say that nothing displayable was confirmed. Do not call the article neutral |
| `PARTIAL` | Show the verified subset |
| `NOT_STARTED`, `FAILED`, `UPDATING` | Keep the article readable and say that analysis is unavailable |
 
## 2.6. Data Models and API
 
```mermaid
erDiagram
    Publisher ||--o{ Article : "publishes"
    StoryCluster |o--o{ Article : "groups"
    StoryCluster ||--o{ SharedProposition : "owns"
    Article ||--o{ ExpressionFinding : "source of"
    SharedProposition |o--o{ ExpressionFinding : "shared by"
    ExpressionFinding ||--o{ FindingComparison : "compared by"
    Article ||--o{ FindingComparison : "target of"
    Article ||--o{ ArticleImage : "has"
    Article ||--o{ ArticleView : "read as"
    Article ||--o{ ArticleReaction : "reacted to"
    UserAccount ||--o{ ArticleReaction : "reacts"
    UserAccount ||--o{ SavedArticle : "saves"
    Article ||--o{ SavedArticle : "saved as"
    UserAccount ||--o{ UserPublisherFollow : "follows"
    Publisher ||--o{ UserPublisherFollow : "followed by"
    UserAccount ||--o{ AuthSession : "signs in"
    UserAccount ||--o{ AuthIdentity : "linked to"
 
    StoryCluster {
        string category
        string analysis_status
        string analysis_version
        json issue_table
    }
    Article {
        string canonical_url UK
        text body_text
        string content_hash
        bool is_feed_visible
        json economic_context
        json frame_context
        json body_formatting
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
        text comparison_summary
        int display_rank
    }
    ArticleImage {
        int display_order
        int body_offset
        string url
    }
    ArticleReaction {
        string kind
        datetime reacted_at
    }
    ArticleView {
        string viewer_key
        datetime last_viewed_at
    }
    UserAccount {
        string username UK
        string email
        datetime email_verified_at
    }
    AuthIdentity {
        string provider
        string subject
    }
```
 
| New since Iteration 4 | Purpose |
| --- | --- |
| `ArticleImage` (0018) | Ordered images with size, caption, and position in the body; files live in the public `article-images` bucket |
| `Article.body_formatting` (0019) | Summary and caption ranges, bound to the article's `content_hash` |
| `ArticleView`, `TrendState` (0014) | One row per reader and article for trends; a singleton with the current and previous trend snapshot |
| `ArticleReaction` (0015) | One reaction per account and article: `RECOMMEND`, `LIKE`, `MOVED`, `ANGRY`, `SAD` |
| `AuthThrottleBucket` (0016) | Short-lived counters for login and registration attempts, keyed by a hash |
| `AuthIdentity`, `AuthChallenge`, `UserAccount.email_verified_at` (0020) | Google and Kakao identities; hashed one-time codes for email verification, password reset, and social sign-in |
| `StoryCluster.issue_table`, `Article.frame_context` (0013) | Event issues and per-article frame, view card, wording tone, and wording groups |
| Feed indexes (0021) | Indexes for the article and story feeds and search |
 
Migration 0017 restricts tables to the backend role. Android's Room database (version 3) caches article detail, analysis, and saved articles per account; the server remains the source of truth.
 
**API.** Base URL `https://frameless-team05-api.vercel.app`, JSON over HTTPS, opaque bearer sessions (30 days). The full contract and error codes are in `specs/product/news-app-v1.md` and the feature specifications.
 
| Area | Endpoints | Token |
| --- | --- | --- |
| Discovery | `GET /api/v1/stories`, `GET /api/v1/articles` (`category`, `scope`, `publisher`, `q`, `cursor`, `limit`), `GET /api/v1/publishers` | Optional (`FOLLOWING` scope needs one) |
| Home | `GET /api/v1/trends`, `GET /api/v1/home-highlights`, `GET /api/v1/weather`, `GET /api/v1/markets` | Optional or none |
| Reading | `GET /api/v1/articles/{id}`, `GET /api/v1/articles/{id}/analysis`, `POST /api/v1/articles/{id}/view` | Optional |
| Reactions | `GET`, `PUT`, `DELETE /api/v1/articles/{id}/reactions` | Required to change |
| Library | `GET /api/v1/saved-articles`, `PUT`, `DELETE /api/v1/saved-articles/{id}`, `PUT /api/v1/me/followed-publishers` | Required |
| Accounts | `register`, `login`, `logout`, `me`, `options`, `methods`, `email/start`, `email/verify`, `password/reset`, `social/challenge`, `social`, `account/delete` under `/api/v1/auth/` | Mixed |
| Legacy | `POST /api/v1/link-analyses`, `POST /api/analyze` | Local only; `404 ANALYSIS_DISABLED` on deployments |
| Operations | `GET /api/health` (liveness), `GET /api/ready` (database readiness) | None |
| Internal | `GET /api/internal/trends/cleanup` | `CRON_SECRET` |
 
## 2.7. Android and Web Apps
 
The Android app uses MVVM. `NewsViewModel` owns feeds, search, saved articles, and Reader state; `AuthViewModel` accounts; `TutorialViewModel` the tutorial; `AppearanceViewModel` the light, dark, or system theme. View models expose `StateFlow` and depend on data-source interfaces (§4).
 
| Area | Android behavior |
| --- | --- |
| Shell | Native splash while the session restores, then four tabs: 홈, 뉴스, 저장, MY |
| 홈 | Rolling headlines, 실시간 트렌드 (numbered 1–5), 이슈 and 속보, weather (with a detail view) and market quotes, photo pairs and headline sections. Tapping the open tab scrolls to the top; the left edge swipes back on every screen with a back arrow |
| 뉴스 | Politics, Society, and Economy topic feeds with thumbnails; publisher directory sorted by name or subscription order, with search |
| Reader | Exact body with images, summary and caption styling, and highlights (toggle on or off; the default is set in MY). The view card ("이 기사의 시각") sits at the top, collapsed to the summary, up to three logos, and `다른 보도 N곳`; expanded, it lists sides, then focuses, then articles. A fixed 118 dp annotation dock below the article shows the finding at the reading position and never covers text; an optional vibration marks each new finding. Returning from another article restores the disclosure, scroll position, and selected finding, and the back gesture previews the previous screen |
| Comparison sheet | Fixed at 90% of the screen height, with every row collapsed at first. The current article sits in a grey reference area with its expression and explanation. Other outlets follow as equal peer rows, grouped by wording group (or tone as a fallback), with a rule only between groups; base outlets appear under `어조 분류 없음`. Opening a row shows that article's passage with one sentence before and after, its own category and reason, and `이 기사 읽기`. Horizontal swipes move between articles. The sheet never labels any outlet as the reference, neutral, or correct |
| Accounts | Guest by default. Email signup with a six-digit code, password reset, Google and Kakao sign-in, and account deletion (MY → 로그인 방법 → 회원 탈퇴, after re-entering the password or signing in again with a linked provider); one entry point opened from any action that needs an account |
| MY | Subscriptions, analysis settings (including vibration), appearance, tutorial replay, `문제 신고` (opens a mail draft with app version and device), account |
| Telemetry | Firebase events, crashes, ANRs, and traces when configured; no account, text, or article identity is recorded |
 
The Web client is a React single-page app that follows the Android design (tokens, fonts, Korean labels, dark mode). Guests can read; login is by email or Google. The feed reads topics with 전체, 정치, 사회, and 경제 tabs, 최신 and 구독, and a publisher tab, with a briefing rail (weather, markets, trends) on wide screens. The Reader shows the view card or economic lens at the top and keeps a sticky comparison rail beside the article (the current reference, wordings by stance, inline passages, and arrow keys between findings); below the large breakpoint a tapped phrase opens the comparison as a bottom sheet, and below the medium breakpoint the app's bottom tabs replace the header menu. Web also has reactions, view recording, first-visit onboarding and a coach mark, MY, and the saved list. It has no Kakao sign-in, account deletion, offline reading, or telemetry.
 
## 2.8. Design Decisions and Neutrality
 
| Decision | Reason and trade-off |
| --- | --- |
| Prepare analysis before reading | Reading never waits for a model and every result is reviewed. Coverage is limited to imported events |
| Analyze an event as a whole and store comparisons both ways | Readers move between articles; every destination must be analyzed, and a difference between two outlets should appear on both. Costs more model calls per event |
| Strong model in one pass per step, with a separate checking call | Fewer hand-built stages to maintain; quality is controlled by the QC call, import validation, and person spot checks. Depends on one provider's model |
| Topic feed on Android | Removes repeated rows for one event. The reader still opens one real article; there is no synthetic summary article |
| Annotation dock instead of pop-ups | Keeps the reading flow: the explanation follows the reading position without covering text. Uses 118 dp of screen height |
| Group comparisons by message, keep every outlet an equal row | Readers see which outlets want them to take away the same point, and can judge each wording in its context. Message groups and stances are model labels reviewed offline; the base wording is only the plainest version, never shown as neutral or correct |
| Remove the issue view from clients | The Reader stayed focused on wording; the issue table competed with the view card for the same space. The data is kept |
| Popularity only in Home trends and issues | Feeds stay in publication order; popularity never decides which analysis is shown |
| Disable URL analysis on deployments | The release has no URL input, and an open endpoint could spend model and search budget (security review R1-01). The code stays for local experiments |
| Keep the analysis pipeline on its own branch | It depends on Claude Code, model access, and operator review, while `main` is what the apps and the server run. `main` keeps every check a dataset must pass |
| Social sign-in | Google on Android and Web, Kakao on Android only. Every provider issues the same opaque session as email login |
| Web follows the app | One design and one feature set make the Web a full alternative for readers without Android, at the cost of keeping two clients in step |
| Telemetry off unless configured | CI and local builds never send data; the event vocabulary excludes personal data |
 
FrameLESS does not judge truth, assign political leaning to outlets, or compute bias scores.
 
| Component | Criterion and mechanism | Known limitation |
| --- | --- | --- |
| Event selection | Events with three or more outlets and divided positions, chosen by a person | Selection reflects the team's choices |
| Article collection | Same concrete event, checked from full bodies; outlet leaning is not an input | Search ranking can favor some publishers |
| Expression (A–G) | Rubric in §2.4.2; only reporter wording about the same content | Category boundaries need human evaluation |
| View card and tone | Sides and tones describe what an article puts in front, per event, without naming any outlet biased | Model labels; reviewed by a second call |
| Presentation | Categories, reasons, and cited passages; no right or wrong labels, outlet scores, or political colors | — |
 
## 2.9. Security and Privacy
 
* Keys and secrets (database URL, NAVER, OpenRouter, Gmail app password, Google and Kakao client settings, `CRON_SECRET`, `DJANGO_SECRET_KEY`) exist only as server or build environment values. The raw database URI is not exported as a Django setting. `android/app/google-services.json` is tracked in git; it identifies the Firebase project and holds no server secret.
* **Production settings.** Deployed servers cannot run with Django debug on, accept only their platform and configured hosts, and require their secret key and PostgreSQL URL.
* **Pre-release security review** (2026-12-06, `docs/pre-release-security-review-round-1.md`). Its first result advised holding a public release. Follow-ups: URL analysis disabled on deployments, account deletion added, account-aware responses sent with `private, no-store`, and production settings hardened.
* **Account deletion.** Requires a valid session, `confirm: true`, and a fresh proof (the current password, or a new sign-in with a linked provider through a `CLOSE` challenge). Deletion removes the account, its sessions, identities, saved articles, subscriptions, reactions, and account-linked views in one transaction; public news and analysis stay.
* **Release signing.** The ONE Store signing key was committed to git on 2026-12-07 and then moved out of the repository. Release builds fail without signing material, and a manual workflow signs in temporary runner storage from GitHub secrets. Published git history still contains the old files, so moving them contained, but did not revoke, the exposure.
* Sessions are opaque bearer tokens stored only as SHA-256 digests. Login and registration are throttled per address and account (`AuthThrottleBucket`); verification and reset codes are six digits, hashed, short-lived, and limited in attempts. Logs never contain passwords, codes, ID tokens, or mail content.
* Google and Kakao ID tokens are verified on the server and exchanged for the same opaque session; existing accounts keep their IDs.
* Trends store an opaque server-derived `viewer_key`, not an address or device identifier. Telemetry records fixed event codes, counts, durations, and publisher codes only.
* Android excludes session and cache data from backup. Room holds article text and analysis on the device per account.
* Weather and market endpoints accept no parameters and send nothing about the reader upstream.
* **Open risk.** Web stores its session in `localStorage`; the browser cookie and CSRF migration (Stage 2) is deferred. Web has no account deletion. Stored full text and images need a publisher-policy review before a wider public release. The exposed signing key can be replaced only through ONE Store's key-management process.
 
# 3. Final Status and Remaining Work
 
## 3.1. Status at `f5b8705`
 
| Area | Status |
| --- | --- |
| Event-level analysis, reciprocal comparisons, wording groups, view cards | Implemented in data, API, Android, and Web |
| Editorial Reader, annotation dock, fixed comparison sheet | Implemented on Android; Web has the comparison rail and phone bottom sheet |
| Web parity | Topic feed, briefing rail, Google login, reactions, onboarding, MY, phone layout implemented |
| Accounts | Email verification, password reset, Google and Kakao (Android), account deletion (Android) implemented |
| Release | Android distributed through ONE Store with release signing |
| Pre-release security review | Round 1 done; P0 items fixed (URL analysis disabled, account deletion) |
| Issue view | Removed from clients; data kept |
| Human evaluation of analysis (NFR-04, NFR-05) | Reported in the Testing Documentation |
| Web cookie sessions, Web account deletion | Not implemented |
 
## 3.2. Work Kept Outside `main`
 
| Branch | Content | Decision |
| --- | --- | --- |
| `feat/pipeline-same-as-db` | The event-batch analysis pipeline as the team runs it (`pipeline/`, runbook, `run.py`) | Not merged; kept as the record of how the data was produced |
 
`main` keeps the dataset contract (`import_news_dataset` and validators), so the server does not depend on the pipeline code.
 
# 4. Design Patterns
 
| Pattern | Where | Role |
| --- | --- | --- |
| MVVM | Android view models and Compose screens | Screens render `StateFlow` state and send events; view models hold no Android views |
| Repository | `NewsRepository`, `AuthRepository` (§4.1) | One data API over remote, memory, and Room sources |
| Strategy with Null Object | `Telemetry` (§4.2) | Swap the telemetry backend without changing callers |
| Data Access Object | `NewsCache` over Room | Keeps SQL and cache rules out of the repository |
| Adapter | `view_card_payload`, `frame_payload`, `economic_payload` (server); `toUi` mappers (Android) | Convert stored JSON or DTOs into the shape each layer needs, dropping invalid parts |
| Observer | `StateFlow` collected by Compose | Screens update when state changes |
 
## 4.1. Repository: `NewsRepository`
 
**Where.** `android/app/src/main/java/com/swpp/team5/frameless/data/NewsRepository.kt` (interface `NewsDataSource`, class `NewsRepository`); used by `NewsViewModel`.
 
**Problem and choice.** The Reader needs one article from three possible places: the in-memory read cache, the Room cache, and the API. The rules are subtle: cached analysis is valid only for the same `content_hash`, a different account must not see another account's cached results, offline reading is allowed only for saved articles, and identical concurrent requests should share one network call. Putting these rules in view models would repeat them for every screen. Calling the API directly from view models (the alternative) was simpler but could not support offline reading or the loading-cache requirements.
 
**Benefit.** View models ask for `article(id)` or `analysis(article)` and get a result or a typed `NewsApiException`. Cache policy changes in one class. Tests replace the whole data layer with an in-memory `NewsDataSource` (for example in `ArticleInteractionTest` and `NewsViewModelTest`), so screen logic is tested without a network or database.
 
```kotlin
internal class NewsRepository(
    context: Context,
    private val service: NewsService = NewsApi,              // remote source
    private val auth: AuthDataSource = AuthRepository(context.applicationContext),
    private val cache: NewsCacheDataSource = NewsCache(context.applicationContext), // Room
    private val reads: NewsReadCache = NewsReadCache(),       // memory, shared requests
) : NewsDataSource {
    override suspend fun analysis(article: ArticleDetail, refresh: Boolean): ArticleAnalysisUi =
        read("analysis", listOf(article.id, article.contentHash), refresh = refresh, freshFor = 300_000) { token, reuseDisk ->
            val cached = if (refresh || !reuseDisk) null else local { cache.freshAnalysis(article, 300_000) }
            cached?.toUi(article) ?: service.analysis(token, article.id).also {
                if (it.sourceContentHash != article.contentHash) throw NewsApiException("ANALYSIS_VERSION_MISMATCH", "…")
                local { cache.storeAnalysis(article, it) }
            }.toUi(article)
        }
}
```
 
*(Simplified from the source.)*
 
| Role | Component |
| --- | --- |
| Repository interface | `NewsDataSource` |
| Concrete repository | `NewsRepository` |
| Remote data source | `NewsService` (`NewsApi`) |
| Local data sources | `NewsCacheDataSource` (`NewsCache`, Room), `NewsReadCache` (memory) |
| Client | `NewsViewModel` |
 
## 4.2. Strategy with Null Object: `Telemetry`
 
**Where.** `android/app/src/main/java/com/swpp/team5/frameless/telemetry/Telemetry.kt` (interface and `Telemetry.None`), `FirebaseTelemetry.kt` (concrete strategy and factory); injected into `NewsViewModel` and `TutorialViewModel`.
 
**Problem and choice.** Beta testing needed crash, performance, and usage data, but CI, local builds, and unit tests have no Firebase configuration, and the event vocabulary must stay free of personal data. Calling Firebase directly from view models (the alternative) would make every caller check whether Firebase exists and would tie tests to Firebase. A `Telemetry` interface lets the app choose the backend once at startup.
 
**Benefit.** Callers record events the same way whether Firebase is on or off. Builds without `google-services.json` use `Telemetry.None`, which drops every event, so no null checks are needed. Tests pass a recording implementation (`RecordingTelemetry` in `NewsViewModelTest`) to assert which events a screen sends. All event names live in `TelemetryEvent`, so the code and the dashboard agree.
 
```kotlin
internal fun interface Telemetry {
    fun record(event: String, params: Map<String, Any>)
    fun recordError(where: String, error: Throwable) {}
    fun startTrace(name: String): TelemetryTrace = TelemetryTrace.None
    companion object { val None = Telemetry { _, _ -> } }            // Null Object
}
 
internal class FirebaseTelemetry(/* analytics, crashlytics, performance */) : Telemetry {
    override fun record(event: String, params: Map<String, Any>) { analytics.logEvent(event, bundleOf(params)) }
    companion object {
        fun create(context: Context): Telemetry =                     // chooses the strategy
            if (FirebaseApp.initializeApp(context) != null) FirebaseTelemetry(/* … */) else Telemetry.None
    }
}
```
 
*(Simplified from the source.)*
 
| Role | Component |
| --- | --- |
| Strategy interface | `Telemetry`, `TelemetryTrace` |
| Concrete strategies | `FirebaseTelemetry`, `Telemetry.None`, test `RecordingTelemetry` |
| Context (client) | `NewsViewModel`, `TutorialViewModel` |
| Factory | `FirebaseTelemetry.create` |
 
## 4.3. Refactoring
 
The Reader was partly refactored: the editorial panels (view card disclosure, comparison sheet rows) moved from `NewsReaderScreen.kt` to `EditorialReaderPanels.kt` (PR #176), next to the earlier `ReaderBodyGeometry.kt` and `ReaderHaptics.kt`. `NewsReaderScreen.kt` went from about 1,600 to 1,190 lines. `NewsViewModel.kt` (about 1,700 lines) still holds feeds, search, saved articles, and Reader state; splitting the Reader state into its own state holder remains a candidate.
 
# Appendix. Iteration 1 Design (History)
 
Iteration 1 (Rev.1.2) used one synchronous request with no database. The server extracted claims from the input article, matched passages from up to three same-event articles, and labelled each match `same`, `opposes`, or `different_interpretation`.
 
# Appendix. Iteration 2 Design (History)
 
Iteration 2 (Rev.2.0, Rev.2.1) compared the full text of a submitted article with up to three related articles at request time, marked A–G and I1 differences, and added login and analysis history.
 
# Appendix. Iteration 3 Design (History)
 
Iteration 3 (Rev.3.0) turned FrameLESS into a news reading app: analysis prepared offline with Claude Opus (rubric v5), imported into PostgreSQL, and read through `/api/v1` by Android and Web clients.
 
# Appendix. Iteration 4 Design (History)
 
Iteration 4 (Rev.4.0) added guest and offline reading, link analysis with a staged pipeline, the Economy category and economic lens, and the first-run tutorial, and recorded the plan to analyze events as a whole.
 
# Appendix. Iteration 5 Design (History)
 
Iteration 5 (Rev.5.0) described the event-batch analysis data, the Android four-tab portal with Home, images, reactions, the annotation dock and a comparison sheet grouped by tone, verified email and Google and Kakao sign-in, login throttling, telemetry, and problem reports, and documented the Repository and Strategy patterns. The full text of earlier revisions is in this page's revision history.
 