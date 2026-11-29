# FrameLESS Beta Testing Plan

**Team:** Team 5  
**Application:** FrameLESS (Android)  
**Plan version:** 2026-11-29  
**Current store release:** One Store 1.0.0 (versionCode 10)  
**Planned beta release:** One Store 1.0.1 (versionCode 11)  
**Planned beta period:** 2026-12-07 to 2026-12-11  
**Scope:** Closed, invitation-based Android beta after the in-class alpha test

## 1. Product and beta scope

FrameLESS is a Korean news-reading application that helps readers inspect how different outlets describe the same event. A reader can browse or search news, open an article, enable **Expression Analysis**, select a highlighted expression, read a short explanation, and compare it with related reporting from another outlet. The product supports source-aware reading; it does not decide whether an article is true, false, biased, or politically correct.

The ordinary Reader flow uses analysis and comparison data already stored with the article. Opening a feed, article, explanation, or comparison does not make a new LLM request for that reader. A legacy link-analysis route remains for compatibility, but it has no ordinary reader-facing navigation entry and is outside this beta's core tasks, AI-quality claims, and cost estimates.

This plan separates confirmed implementation from planned beta work. The One Store 1.0.0 (versionCode 10) release is already available. The beta will use a frozen 1.0.1 (versionCode 11) build containing the telemetry and in-app problem-reporting work described below. The server-side analysis and comparison dataset used by that build will also be frozen before the beta release gate and will not change during December 7-11. If an emergency data correction is necessary, the team will record the prior and replacement snapshot, timestamp, reason, and affected cases; task and review results will identify the snapshot used. Any later change to a build, metric, threshold, recruitment target, or task card will likewise be recorded with its reason rather than silently replacing this plan after results are known.

## 2. Beta objectives and success criteria

| ID | Question / hypothesis | Evidence and measurement | Success criterion |
| --- | --- | --- | --- |
| O1 | A first-time reader can independently complete the core comparison journey. | For an eligible session, observe `article_open` -> `analysis_view` with at least one available comparison -> `comparison_open`; confirm completion in the task form. A supplied article with no available comparison is recorded as not applicable, not as task failure. | At least 80% of eligible beta sessions complete the sequence, and no reproducible S1 blocker prevents two or more testers from reaching the comparison. |
| O2 | Readers understand the expression explanation and comparison as source-aware information, not a truth or bias verdict. | Post-task ratings (1-5) for explanation clarity and comparison usefulness; yes/no/unsure question on whether the UI appeared to declare a report right, wrong, or biased; short comments; frozen review described in Section 7. | At least 80% of valid respondents rate both clarity and usefulness 4/5 or higher. Any truth/bias-verdict report is reviewed as a wording or UI issue before the next release. |
| O3 | The beta build is stable, responsive, and recoverable on ordinary Android devices. | Crashlytics crashes/ANRs; Firebase Performance Monitoring for app start, HTTP requests, and `analysis_display`; `api_error` events; issue reports; task time. | Every crash, ANR, and request failure is triaged. No unresolved S1 issue exists at beta start. App-start p50 is below 1.5 seconds, and task timing is reported with raw counts and distribution. |
| O4 | The team can evaluate beta usage without retaining personal reading data. | Firebase DebugView and dashboard checks on the exact One Store beta build; event and parameter review against `specs/features/telemetry.md`; post-beta export review. | Every required core event and performance trace is visible in the pre-beta check, and the export contains only fixed codes, count buckets, flags, durations, and publisher codes - not account, email, search text, pasted URL, article ID, title, or body. |

**Small-sample rule.** If fewer than five valid beta participants complete a task, the team will report raw counts, user-days, and individual failure modes rather than claiming that a percentage-based criterion is established.

## 3. Participants and recruitment

### Cohort and target composition

The beta will recruit **at least six testers** who are not FrameLESS development-team members: at least three target users (students or young professionals who read online news on Android) and at least three additional students. In-class alpha data is a separate, supervised rehearsal and will not be combined with external beta results.

The recruitment target is intentionally varied:

1. At least two Android device models, including one older or lower-cost device where available.
2. At least two people who have not previously used FrameLESS.
3. At least one participant who uses mobile data during part of the test.

Invitation messages will state the test dates, the approximate time, the device requirements, what data is collected, the problem-report route, and how to stop participation. Testers will not be asked to disclose political views, private news interests, account credentials, or personal article links.

### Device and access requirements

One Android smartphone running Android 8.0 (API level 26) or later is sufficient. Testers need a stable internet connection and enough free storage for a standard Android installation. The no-login core tasks (T1-T3 and T5) require no runtime permission, external hardware, model download, user file, or personal article URL. T4 is an optional signed-in-only task and is not included in the core completion denominator. iOS/iPadOS and Android versions below API 26 are outside this beta scope.

## 4. Release, installation, and beta timeline

### Release route

The beta release route is One Store. Testers will be instructed to search for **frameless** in One Store, install or update the app, and verify that the displayed version is the frozen 1.0.1 (versionCode 11) beta build. The team will test that 1.0.1 installs as an update over 1.0.0 on at least two physical Android devices before invitations are sent.

The 1.0.1 store update must be available and its Firebase configuration verified before external beta invitations are sent. If the final store build is not available by the release gate, the team will pause external beta recruitment, record the distribution delay, and avoid treating data from an older build as beta evidence.

### Operational timeline

| Date / window | Planned activity | Decision gate / record |
| --- | --- | --- |
| Nov. 30 | In-class alpha rehearsal with assigned testers | Confirm One Store installation, core Reader flow, release-build telemetry signals, and the `analysis_display` trace. Separately confirm the debug-only test-crash control. Keep screenshots as evidence. |
| Dec. 1-2 | Triage alpha findings | Fix or explicitly defer issues. S1 blockers must be fixed and retested before external distribution. |
| Dec. 3-6 | Freeze 1.0.1 and the server-side analysis/comparison dataset, validate One Store update, recruit and invite beta testers | Record build/version, data-snapshot identifier, device compatibility checks, Firebase check, invitation count, and the named daily triage owner. |
| Dec. 7-11 | Closed external beta | Collect telemetry, task-form responses, SUS responses, in-app problem reports, and optional short interviews. |
| Dec. 11-12 | End review and reporting | Summarize user-days, task measures, stability, feedback, AI-review results, limitations, and prioritized fixes. |

## 5. Tester tasks and success measures

Each tester receives a short task card and an anonymous beta code (for example, B01). The code connects voluntary survey and interview notes only; it is never sent as a Firebase parameter. The no-login core task card contains T1-T3 and T5. T4 is offered only to a tester who is already signed in and is analyzed with a separate signed-in-session denominator. The team will prepare a current, verified search keyword and an Economy article before distributing the card, so a dynamic feed does not make a task impossible.

| Task | Tester action | Completion and timing evidence | Error / interpretation rule |
| --- | --- | --- | --- |
| T1. Compare expressions across outlets | From Home or News, open an article, enable Expression Analysis if needed, select a highlighted expression, and open the comparison. | Completion: `comparison_open` after `article_open`; time: seconds from `article_open` to `comparison_open`. | `api_error` at analysis is a failure. An article with no comparison is not applicable and is replaced with a supplied eligible article. |
| T2. Check the source article | From the comparison, select View Original. | Completion: `original_open` from comparison; time: seconds from `comparison_open` to `original_open`. | No forced completion target; the source-checking rate is reported as a descriptive, FrameLESS-specific measure. |
| T3. Find an article by search | Enter the supplied verified keyword, then open a returned article. | Completion: `article_open` with source `search` after `search_submit`; time: `search_submit` to article open. | Record zero-result buckets and `api_error` at search separately. |
| T4. Optional signed-in save | Only if already signed in, save an article, open Saved, and reopen it. | Completion among signed-in volunteer sessions only: successful `save_toggle` and the tester's confirmation that the article reopens from Saved. | This task is not part of the no-login core completion denominator. Within the signed-in subset, `api_error` at save is a failure; removing the saved item is optional. |
| T5. Inspect the Economy lens | Open the supplied Economy article, view its lens card, and open a related outlet from the table when available. | Evidence: `economic_card_view` and `other_outlet_open`. | If the supplied build has no eligible Economy article, record task as not applicable rather than as user failure. |

After the core tasks and, where applicable, optional T4, testers may explore freely. The card explicitly says that a blocked step or unavailable comparison is reportable, not a tester mistake. A normal session is expected to take about 15-20 minutes plus the short survey.

### FrameLESS-specific secondary measures

| Measure | Computation | Use in evaluation |
| --- | --- | --- |
| Comparison engagement | `comparison_open` / `article_open` | Shows whether readers inspect cross-outlet coverage rather than only reading an article. |
| Comparison depth | `comparison_page` per `comparison_open` | Shows whether readers move beyond the first compared outlet. |
| Outlet diversity | Distinct `analysis_view.publisher` per user-day | Shows whether reading is confined to one outlet. |
| Source checking | `original_open` from comparison / `comparison_open` | Shows whether readers inspect the linked original report. |
| Economy lens use | `economic_card_view` and `other_outlet_open` | Shows whether readers use the Economy lens and related-outlet table. |

## 6. Telemetry, performance, and privacy

### Instrumentation and pre-beta verification

The Android app uses Firebase Analytics (GA4), Firebase Crashlytics, and Firebase Performance Monitoring. The current event vocabulary contains 19 fixed events, including navigation, search, article open, analysis, comparison, original-source view, Economy-lens view, saving, offline mode, and in-app problem reporting. The beta build will freeze the final event manifest with 1.0.1 and retain the corresponding `specs/features/telemetry.md` revision.

Firebase is active only when the signed build contains the correct `google-services.json`; otherwise events are dropped. Before external invitations, the team will install the exact signed One Store beta build on a physical device and verify its telemetry and performance signals. The debug-only test-crash control is verified separately: it is never executed in the production One Store build and is never distributed to beta testers. The checks are:

1. On the exact signed One Store beta build, core task events appear in DebugView.
2. On the exact signed One Store beta build, the `analysis_display` trace appears in Performance Monitoring.
3. On a separately installed debug build, the debug-only test-crash control is received by Crashlytics after the app is reopened.
4. No parameter contains personal reading content or identifying information.

If either the release-build telemetry/performance check or the separate debug crash-report check fails, the team will correct the relevant configuration and repeat the applicable check. Missing telemetry will never be interpreted as zero user activity.

### Signals and calculations

| Area | Source and retained data | Reporting method |
| --- | --- | --- |
| Stability | Crashlytics fatal crashes and ANRs; non-fatal handled request failures grouped by fixed `where` and `code`. | Report each issue with affected users/devices and user-days. Do not claim a crash rate of 0% from a small cohort. |
| App responsiveness | Performance Monitoring cold start (`_app_start`) and HTTP-request durations. | Report p50 and p95 where sample size permits; otherwise report raw observations and range. |
| Analysis readiness | `analysis_display` trace and `analysis_view.ms`; result is cache, network, or error. | Report time from article opening to analysis shown, plus failure modes. |
| Task instrumentation | Core-task events: `article_open`, `analysis_view`, `comparison_open`, `original_open`, `search_submit`, `search_result`, `economic_card_view`, and `other_outlet_open`; optional signed-in event: `save_toggle`. | Apply the completion and timing formulas in Section 5. Report T4 only for the signed-in volunteer subset, separately from no-login core completion. |
| Errors and recovery | `api_error`, `offline_mode`, in-app reports, and tester notes. | Group by location and code, then verify each resolved issue on a physical Android device. |

The telemetry follows the current route model, so Home, News, and MY are grouped under the legacy `feed` route and the portal section control does not yet emit `category_select`. A missing event for those destinations is therefore a coverage limit, not evidence of zero use. Core beta conclusions rely on the explicitly instrumented task events above.

### Privacy safeguards

Analytics parameters are limited to fixed codes, count buckets, flags, durations, and publisher codes. Firebase does not receive an account ID, user name, email address, search text, pasted link, article ID, title, or body, and the app does not set a Firebase user ID. The anonymous beta code is kept only with voluntary survey/interview notes and is not joined to a person's name or Firebase data.

## 7. App-specific AI quality evaluation

The reader-facing AI-assisted feature being evaluated is stored Expression Analysis and its cross-outlet comparison. Quality is not measured by agreement with a political conclusion. It is evaluated for grounding, comparison provenance, clarity, usefulness, and neutral wording.

Existing automated and production checks establish schema validity, stored-text offsets, content freshness, comparison provenance, and recoverable failures. They do not prove that every editorial explanation is substantively correct. Before beta, the team will therefore freeze a **24-case review set**: eight available cases each from Politics, Society, and Economy in the server-side analysis/comparison dataset frozen for the 1.0.1 build. Two team reviewers will independently score every case before beta feedback is read and retain the data-snapshot identifier, case-set revision, build, scores, disagreements, and resolution notes.

| Dimension | Review question | Pass threshold | Failure action |
| --- | --- | --- | --- |
| Span grounding | Does the highlighted span match the displayed article text? | 24/24 structural passes required | Remove or correct the affected result before beta. |
| Comparison provenance | Does the comparison lead to stored related coverage and show outlet/source context? | 24/24 structural passes required | Disable or correct the affected comparison and record it. |
| Neutral wording | Does the explanation avoid declaring a report true, false, biased, or politically correct? | At least 22/24 pass; review every borderline case | Revise, hide, or flag the wording for follow-up. |
| Reader usefulness | Can a reader state what is being compared without team explanation? | At least 19/24 pass | Revise the explanation or UI copy, or record the limitation for beta feedback. |

Any failed structural dimension is release-blocking for that specific item. Beta ratings complement this audit but never silently redefine the rubric after results are known.

## 8. Feedback, triage, and communication

### Feedback collection

After the task card, testers complete a short form using the anonymous beta code. Required responses are task completion, blocked step if applicable, explanation clarity (1-5), comparison usefulness (1-5), whether the UI appeared to state a truth/bias verdict, installation issue, and optional comments. Testers will also complete the standard 10-item SUS questionnaire at the end of beta. Up to three willing testers may join a short follow-up interview about comprehension, navigation, and the reason for any failure or rating.

The app's MY tab provides **문제 신고** (Report a problem). It opens a prefilled email containing the app version, device model, and Android version, but sends nothing until the tester chooses to send it. The app does not add account, article, or usage data to the email. If no mail app is installed, the text is copied to the clipboard and the app provides the problem-report address. The beta task card names this route exactly as `MY > 문제 신고`.

### Daily triage and resolution

The named beta triage owner will check Crashlytics, Performance Monitoring, Analytics, and new problem reports once per day. Reports are deduplicated and classified as a bug, feature request, or question, then assigned severity:

| Severity | Definition | Required response |
| --- | --- | --- |
| S1 - blocker | Cannot install or launch; data loss; crash that blocks a core task; or misleading grounding/provenance error. | Pause affected distribution if needed, fix immediately, verify on a real device, and release an update before continuing. |
| S2 - major | Core analysis/comparison task repeatedly fails or is substantially confusing; a workaround may exist. | Triage immediately; fix before final release when feasible; document the decision and verification. |
| S3 - moderate | Noticeable usability or wording issue without core-task loss. | Record, prioritize by frequency/impact, and fix if time allows. |
| S4 - minor | Cosmetic or isolated issue. | Record in the improvement backlog. |

For a fixed issue, the team retains the reproduction steps and verifies the reported behavior on a physical Android device plus relevant automated checks. Any store update is signed with the same key and tested as an update over the prior version. The team sends a short status update to a tester who reported an issue when a resolution is available.

## 9. Beta exit review and deliverables

On December 11-12, the team will review:

1. Participant count, device/Android-version coverage, and user-days.
2. Crashes, ANRs, API failures, affected devices, and open S1/S2 issues.
3. Core-task completion and timing, with raw counts where the cohort is small.
4. SUS results, including individual scores/range rather than only a mean.
5. Evidence that the current store build installs as an update over the prior build.
6. AI frozen-review results, task-form themes, interview notes, and limitations.

The final evaluation will distinguish alpha rehearsal evidence from closed-beta evidence and will update the Testing Documentation and project schedule with observed results, unresolved issues, and a prioritized follow-up plan.
