# FrameLESS Testing Documentation - Iteration 2 Onwards

**Updated:** 13 December 2026 (KST)

## Final Testing Summary

[Automated verification](#automated-verification) · [AI evaluation](#ai-evaluation) · [User testing](#user-testing) · [Release verification](#release-verification)

### Automated verification

All three Verify jobs and all six coverage gates passed on December 11 at main commit `ae2f46a`. [CI run and artifacts](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48755638114)

| Check | Result |
| --- | --- |
| Django / SQLite | **570 passed, 15 skipped** out of 585 collected. Configuration and coverage-gate checks passed. |
| PostgreSQL | **79 passed** in the database-specific run covering concurrency, search and demo activity. The results overlap with the Django suite. |
| Web | **51 passed**. Lint and production build passed. |
| Android JVM | **304 passed** across 50 suites. Lint reported zero errors. The debug APK assembled. |

| Line-coverage gate | Measured | Required | Line-coverage gate | Measured | Required |
| --- | ---: | ---: | --- | ---: | ---: |
| Django endpoints and v2 adapter | **89.3%** | 85% | Android data | **81.1%** | 80% |
| v2 analysis package | **82.5%** | 65% | Android presentation state | **97.0%** | 85% |
| Reader analysis and response contract | **91.5%** | 65% | Android ViewModels | **89.4%** | 60% |

Coverage measures which production lines the tests ran. Compose views and themes are tracked separately at **37.4%** and have no coverage gate. The [December 4 baseline](#automated-release-checks--2026-12-04) retains its own counts and reports.

### AI evaluation

| Criterion | What the judge checks in a real case | LLM Yes · 18 events | Human–LLM agreement · 12 events |
| --- | --- | ---: | ---: |
| Context matching | Do “소송전을 예고했다” and “법적 대응 예고” describe the same legal action? | **91.5%** (65/71) | **93.7%** (59/63) |
| Wording tone | Does the concern label fit “형평성 논란도 예상된다”? | **80.8%** (105/130) | **86.0%** (98/114) |
| Article placement | Does a report centered on the industry's welcome for the deal fit the supportive group? The source says “우리 콘텐츠업계가 환영의 뜻을 밝히고.” | **87.0%** (47/54) | **91.3%** (63/69) |

**LLM Yes** is the share of applicable cases judged appropriate. **Human–LLM agreement** is the share of comparable answer pairs that match on the separate human-reviewed set. The same rubric was used for both. Correctly matched passages can still be near-synonyms. Only **34/71** wording-contrast cases scored 4 or 5, making useful contrast a priority for further review. [Rubric](Iteration-5-AI-Rubric) · [Human–LLM study](#7-iteration-5-humanllm-validation--2026-12-04) · [Corpus results and limitations](#8-iteration-5-additional-corpus-llm-quality-evaluation--2026-12-04)

### User testing

| Method and scope | What it found | Follow-through |
| --- | --- | --- |
| **Heuristic evaluation** · four evaluators applied ten usability heuristics | 40 ratings included 2 minor and 9 cosmetic issue instances. Readers could lose their place when switching analysis off. | The Reader now preserves scroll position when the annotation dock hides. The regression passed on Galaxy S22. [HE findings](#53-heuristic-evaluation) · [Device regression](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/165) |
| **UAT** · three testers executed scripted steps across five user stories | Cycle 1 accepted **109/128** executed steps. In the revised Cycle 2, **113/113** executed steps were accepted, with one planned step untested. Testers still asked for clearer separation of the current article and other coverage. | The comparison overview now separates the current article and groups other coverage. The cycles used different case mixes. [Cycle 1](#63-uat-cycle-1) · [Cycle 2](#91-uat-cycle-2) · [Comparison change](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/161) |
| **Alpha** · four participants independently attempted five app scenarios each | **20/20** tasks completed, with a mean **76.3/100 SUS**. The recorded friction included unclear feedback when tapping an expression and missing comparison context. | Added clearer press feedback and restored comparison context. The alpha follow-up recorded **18 device cases passed**. [Alpha record and regressions](#92-in-class-alpha-and-follow-up) |
| **Beta** · external readers tried the app; three completed the follow-up survey | Mean SUS **77.5/100**, compared with 76.25 in alpha. Readers valued quick cross-outlet comparison; highlight relevance and comparison labels still caused confusion. | Added Back to the tutorial, removed the handle, and gave guests a direct sign-in entry. [Survey results](#beta-follow-up-survey) · [Beta changes](#beta-feedback-and-follow-through) |

#### How the comparison UI changed

The five stages below follow the final poster. Select a screenshot to see it at full size. [Poster timeline](https://www.figma.com/design/259ti9LgH6bsNyid4cPc1H/FrameLESS-Final-Poster-v2--A0-?node-id=164-355)

| Iter 1 · Demo 1 | Iter 2 · Demo 2 | Iter 4 · Demo 4 | Iter 5 · Demo 5 | Post-iteration · Now |
| :---: | :---: | :---: | :---: | :---: |
| <a href="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/01-iter-1-demo-1.png"><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/01-iter-1-demo-1.png" width="150" alt="A claim matched to sentences from other sources" /></a> | <a href="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/02-iter-2-demo-2.png"><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/02-iter-2-demo-2.png" width="150" alt="A highlighted phrase with a fixed comparison category" /></a> | <a href="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/03-iter-4-demo-4.png"><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/03-iter-4-demo-4.png" width="150" alt="An outlet pair with a plain-language explanation and two reading actions" /></a> | <a href="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/04-iter-5-demo-5.png"><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/04-iter-5-demo-5.png" width="150" alt="Current article pinned above other outlets grouped by framing" /></a> | <a href="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/05-post-iteration.png"><img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/images/comparison-evolution/05-post-iteration.png" width="150" alt="Distinct current-article reference above grouped outlet rows" /></a> |
| Matched an input sentence to sentences from other sources, with a link to each original. | Marked a specific phrase and showed a fixed category, such as action verbs. | Explained each outlet pair in plain language, with separate actions to read the article or open the original. | Pinned the current article above other outlets grouped by framing, such as factual reporting. | Shows the current article and its explanation as a reference, groups outlet rows with counts, and gives each row one action. |

UAT feedback highlighted the need to distinguish the current article from other coverage. The grouped overview and separate current-article evidence address that distinction. [UAT feedback](#91-uat-cycle-2) · [Grouped overview](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/161) · [Current-article evidence](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/164)

### Release verification

| Check | Evidence |
| --- | --- |
| **Main CI** | December 11 Verify passed at `ae2f46a`. [Automated results](#automated-verification) |
| **Signed APK build** | December 11 signed-release run passed at `b9c77c5` and produced `app-release.apk`. [Signed build and artifact](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48735772492) |
| **Signed APK on device and Firebase receipt** | December 13: the installed v26 APK matched the signed distributable by SHA-256; Reader, comparison, related-article return and search smoke passed. DebugView received 7 event types / 18 events. Exact One Store submission identity and a separate debug-crash delivery test remain unverified. [Release-device evidence](#signed-apk-and-console-follow-up--2026-12-13) |

**Iteration 4 release baseline (CI and UAT cycle 1):** [ffc093c](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ffc093c1301bf1ac3070e5925e74d8852fcdef9b) ([Verify run 44697780855](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/44697780855))

## Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| 1.0 | 2026-10-22 | Initial Iteration 2 test plan and recorded results. |
| 1.1 | 2026-10-23 | Added requirement-to-evidence status, separated the demo recording from the manual integration run, and clarified the planned work for later iterations. |
| 1.2 | 2026-10-23 | Mapped the functional acceptance criteria to the evidence recorded for Iteration 2. |
| 1.3 | 2026-10-23 | Clarified follow-up work for Iteration 3 and streamlined evidence-status notes. |
| 1.4 | 2026-10-23 | Removed speculative plans beyond Iteration 3. |
| 1.5 | 2026-11-06 | Added Iteration 3 testing and evaluation evidence: automated/integration testing, human evaluation of AI comparison results, in-class heuristic evaluation, and physical-device regression testing. |
| 1.6 | 2026-11-20 | Added Iteration 4 release evidence: final CI and coverage, UAT cycle 1, dataset-aware production smoke, physical-device walkthrough, and remaining manual-test gaps. |
| 1.7 | 2026-12-04 | Added Iteration 5 human–LLM comparison, additional article-quality results, and the C3 evaluation-input correction. |
| 1.8 | 2026-12-05 | Rechecked source figures; corrected the HE evaluator and severity counts, linked the original alpha sheet, and aligned its SUS results ([source audit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/numeric-source-audit-20261205.json)). |
| 1.9 | 2026-12-12 | Added the final testing summary, December 11 CI and signed-build evidence, and beta feedback traced to merged changes. |
| 2.0 | 2026-12-12 | Verified December 11 CI counts and coverage, added real AI evaluation cases and traced usability findings to comparison changes. |
| 2.1 | 2026-12-13 | Added the completed beta follow-up survey, raw-response SUS calculation and a brief alpha comparison. |
| 2.2 | 2026-12-13 | Verified signed-v26 device smoke and Firebase Console receipt; linked sanitized evidence and retained store-identity/crash-test limits. |

FrameLESS helps readers compare how articles about the same event are expressed. This document records cumulative testing evidence from Iteration 2 onward.

Iteration 2 focused on the analysis API, deterministic retrieval/comparison behavior, and the Android Reader. Iteration 3 expanded this with systematic evaluation of the current release: automated and integration checks, independent human review of AI-generated comparison results, heuristic evaluation of usability, and an end-to-end walkthrough on a physical Android device.

Iteration 4 separates release evidence into three complementary layers: repeatable CI over fixed inputs, a production smoke that records the exact mutable-data sample it observed, and user/device evaluation for behavior that deterministic tests cannot establish on their own.

Iteration 5 evaluates the current sentence comparisons, expression-tone labels and article perspectives. Section 7 compares human and LLM judgments on 12 events; Section 8 reports LLM-assisted quality evaluation on 18 additional events.

Automated tests verify software behavior and failure handling. The separate human evaluation assesses whether AI-generated comparison results are appropriate, while the heuristic evaluation assesses usability; neither should be interpreted as proving every comparison is semantically correct.

## 1. Test Responsibility and Schedule

| Component or test boundary | Primary owner | Responsibility |
| --- | --- | --- |
| Backend, API, database, and backend automated tests | Kim Seungmin | Maintain server behavior, persistence, API-contract, and failure-handling tests. |
| Web frontend and Web automated tests | Kim Seungmin | Maintain Web behavior tests, lint, and production-build checks. |
| Android data/state tests and client integration | Kim Seungmin | Maintain parsing, repository, ViewModel, state, and integration tests. |
| Android UI and physical-device regression | Lee Jinsol | Maintain the Android interaction flow and verify it on a physical device. |
| AI analysis pipeline and A-G rubric | Heo Junseo | Maintain the analysis logic, rubric, and reviewed analysis fixtures. |
| Human evaluation of AI comparisons | Doh Seoyoung | Maintain the human-review procedure, labels, results, and limitations. |
| CI, coverage, release smoke, and acceptance-test record | Kim Seungmin | Maintain shared verification workflows and release evidence. |

| When | Responsible member or role | Action |
| --- | --- | --- |
| Each feature pull request | Feature contributor and component owner | Add or update regression tests and run focused checks. |
| Pull-request review | Designated reviewer | Check that assertions reflect intended behavior and review the CI result. |
| Before iteration close | Kim Seungmin | Record the final revision, full-workflow result, and remaining gaps. |
| AI evaluation | Heo Junseo and Doh Seoyoung | Record the tested analysis version, human judgments, results, and limitations. |
| Physical-device walkthrough | Lee Jinsol and Kim Seungmin | Record the app/API revisions, date, observed behavior, and limitations. |

Test cases are retained when they protect a requirement, API contract, failure mode, or fixed regression. Cases at different boundaries are kept when they protect distinct behavior. Coverage reports which production lines ran; it does not measure test quality.

The contributor who changes a feature updates its regression tests in the same pull request. All required **Verify** jobs must pass before merge; the component owner is responsible for keeping the corresponding suite and evidence current.

## 2. Unit and Integration Testing - Iteration 2

### 2.1 Plan

| Test activity | What it checks | Main test areas |
| --- | --- | --- |
| Backend automated tests | Request validation, API responses, article extraction, search/model-client boundaries, comparison selection, evidence alignment, and partial-failure handling. External services use controlled responses for repeatable checks. | `tests/test_api.py`, `tests/test_model_client.py`, `tests/test_v2_*.py`, `tests/test_reader_analysis.py` |
| Coverage-gate tests | Rejection of incomplete coverage reports and enforcement of configured thresholds. | `ci/test_check_coverage.py` |
| Android host tests | JSON parsing, response/span validation, evidence provenance, result states, loading, retry, cancellation, and stale-result behavior. | `android/app/src/test/` with JUnit 4 and Robolectric |
| Cross-language contract test | Parsing of a representative backend response by Android. | Python adapter fixture and `V2AdapterGoldenTest.kt` |
| Manual integration walkthrough | A real API response reaches the Android Reader and supports passage navigation. | Dated emulator walkthrough; kept separate from automated and semantic-quality results. |

The source at the reviewed revision contains 314 Django test cases, 4 coverage-gate tests, and 56 declared Android `@Test` methods. These counts are not passing-result counts: the latest CI run stopped compiling the Android test source before any Android test executed.

### 2.2 Environment and repeatable commands

GitHub Actions runs on Ubuntu 24.04. The backend job uses Python 3.12 and coverage.py 7.16.2. The Android job uses Temurin JDK 21, Android SDK platform 37, and the Gradle wrapper. Offline tests do not require live model or search credentials.

Run backend checks from the repository root:

```sh
python -m pip install -r requirements.txt 'coverage==7.16.2'
python manage.py check
python -m unittest discover -s ci -p 'test_*.py'
python -m coverage run --branch --source=server manage.py test --verbosity 1
python -m coverage json -o coverage.json
python ci/check_coverage.py python coverage.json
```

Run Android host tests, lint, and a debug build from `android/`, then check coverage from the repository root:

```sh
./gradlew :app:jacocoDebugUnitTestReport :app:lintDebug :app:assembleDebug --no-daemon
cd ..
python ci/check_coverage.py android \
  android/app/build/reports/jacoco/jacocoDebugUnitTestReport/jacocoDebugUnitTestReport.xml
```

### 2.3 Coverage goals

| Production code group | CI line-coverage goal |
| --- | ---: |
| Django endpoint and v2 adapter | >=85% |
| v2 analysis package | >=65% |
| Reader analysis and response contract | >=65% |
| Android data | >=80% |
| Android presentation state | >=85% |
| Android ViewModel | >=60% |
| Android Compose views and theme | Tracked; no CI threshold |

Coverage is measured against production lines in the named groups. Compose screens are not driven by device tests in the current workflow.

### 2.4 Results

<a name="latest-github-actions-run"></a>

#### Iteration 2 GitHub Actions run — 2026-10-21

[Verify run #145](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/39573353749) checked commit `07586b0` on 21 October 2026.

| Check | Result | Evidence |
| --- | --- | --- |
| Django configuration | Pass | `python manage.py check` reported no issues. |
| Coverage-gate regression tests | Pass: 4 tests | `python -m unittest discover -s ci -p 'test_*.py'` completed successfully. |
| Django suite | Pass: 314 tests, 0 failures | Completed in 34.3 seconds with `OK`. |
| Backend coverage gate | **Fail** | Endpoint and adapter coverage was below the configured 85% goal. |
| Android host tests, lint, and APK build | **Not completed** | Kotlin compilation stopped in `AnalysisViewModelTest.kt` before Android tests ran. |

| Production code group | Covered lines | Goal | Result |
| --- | ---: | ---: | --- |
| Django endpoint and v2 adapter | 376/476 (79.0%) | >=85% | Below goal |
| v2 analysis package | 3,275/3,968 (82.5%) | >=65% | Pass |
| Reader analysis and response contract | 581/635 (91.5%) | >=65% | Pass |

The Android test constructor no longer matched the current `AnalysisViewModel` after repository/history support was added. Compilation reported an `AnalysisRepository` argument mismatch and suspend calls outside a coroutine. This is a test-source setup error, not a failed assertion. The run produced no Android test count or JaCoCo result and does not establish lint or APK-build success.

#### Manual integration walkthrough

On 19 October, debug APK `c744cb3` received a real response from deployed backend `53a5118` for one public article. The Reader showed a partial-result notice. Selecting a source passage opened the related-article sheet; swiping changed articles; expanding the sheet exposed the article text for scrolling. The server log recorded 244.599 seconds for this request. The visible device interval was about 239 seconds from the first captured loading screen; the exact request-start time was not recorded.

This older run did not show A-G or I1 markers, test a release build's HTTPS path, or meet the 120-second target. The fixed-host local TLS bridge was used because the emulator did not trust the host's HTTPS inspection certificate. It is evidence of those interactions for one debug build only.

The 68.5-second demo clip in the `iteration-2-demo` branch is a separate 19 October recording. It shows two C-category marks, three I1 stars, and a partial-search warning; the loading interval is shortened. Its exact APK/backend revisions were not captured, so it is feature footage rather than a reproducible test record.

#### Additional recorded production timings

The following requests were made with earlier app or backend revisions. Server duration is not identical to end-to-end app time, and these observations are not a ten-attempt NFR measurement.

| Recorded request | App/backend revision | Server duration | Observed result and limit |
| --- | --- | ---: | --- |
| 19 October Reader walkthrough | `c744cb3` / `53a5118` | 244.599 s | Partial response; one Reader interaction walkthrough. |
| API retry through the fixed-host bridge | backend `c985903`; no Android inspection | 240.141 s | Partial response; not a device walkthrough. |
| PR #44 Reader run | `402ce46` / `c8cb5ae` | 178.970 s | Partial response; the Reader showed no A-G or I1 markers. |
| Separate PR #44 request | `402ce46` / `c8cb5ae` | 118.6 s | Partial response; navigation displaced the result before its Reader details were inspected. |

Only one recorded server duration was below 120 seconds, and the requests did not form a prepared, consistent ten-run set. NFR-02 therefore remains **unverified**.

### 2.5 Requirement-to-evidence status

Statuses summarize the evidence available at the end of Iteration 2. “Not evidenced” means no supporting result is documented here.

#### Functional acceptance criteria

| Requirement | Iteration 2 status | Evidence or limitation at close |
| --- | --- | --- |
| FR-01 AC-01/02: valid and invalid login; home and recent analyses | Not evidenced | The recorded walkthrough does not cover successful or rejected login, nor verify the recent-analysis list after sign-in. |
| FR-02 AC-01/02: submit a valid URL; reject empty or invalid input | Partial | Backend request-validation tests ran in CI, and one older emulator run submitted a public article URL. Inline validation and the “no request sent” behavior were not separately recorded on the Android app. |
| FR-03 AC-01/02/03: show an A–G mark, explain a result without one, and open the input article | Partial | The separate video shows C-category marks. The dated 19 October walkthrough showed no A–G mark; the no-mark message and original-article link were not separately checked. |
| FR-04 AC-01/02: show I1 only with sufficient evidence; explain when it is withheld | Partial; evidence rule not human-validated | Reader-analysis tests ran in the backend suite, and the video shows I1 stars. The stars were not audited against the required reviewed comparison texts, and the Android explanation for a withheld star was not recorded. |
| FR-05 AC-01/02/03: inspect A–G and I1 details and open the comparison article | Partial | The older walkthrough opened, swiped, and expanded the related-article sheet. It did not verify every required title, category, passage, star detail, and article-page link; those checks are not individually recorded. |
| FR-06 AC-01/02: list and reopen a saved analysis | Not evidenced | No recorded run verifies the recent-analysis fields or reopening a saved result after sign-in. |
| FR-07 AC-01/02: explain partial results and recover from failure | Partial | The older walkthrough displayed a partial-result notice, and backend failure-handling tests ran. Android retry or **New article** behavior was not confirmed; the latest CI stopped before Android tests ran. |

#### Non-functional requirements

| Requirement | Iteration 2 status | Evidence or limitation at close |
| --- | --- | --- |
| NFR-01: feedback/loading within 1 second | Not measured | No timed submission-to-feedback result is recorded. |
| NFR-02: 8 of 10 terminal states within 120 seconds | **Unverified** | Four non-comparable server observations are listed above; only one was below 120 seconds. |
| NFR-03: 10 consecutive crash-free runs on both devices | Not evidenced | No ten-run record for both the emulator and Galaxy S23. |
| NFR-04: same-event candidate precision on five events | **Pending** | Two-reviewer evaluation has not been recorded. |
| NFR-05: valid passages for every displayed A-G mark | **Pending** | No five-event, mark-by-mark human audit has been recorded. |
| NFR-06: evidence threshold for every I1 star | Not established | The demo shows stars, but the record does not audit every star against two fully reviewed comparison articles. |
| NFR-07: title and article-page link on every comparison item | Not systematically checked | No five-event inspection record is available. |
| NFR-08: evidence-oriented, nonpartisan wording | Requirement documented; release copy review not recorded | A formal UI-copy review result is not in the Iteration 2 record. |
| NFR-09: HTTPS, server-only credentials, authenticated history | Partially evidenced | Credentials are configured server-side; release-build HTTPS and full authenticated-history walkthrough are not established by the recorded smoke test. |
| NFR-10: emulator and Galaxy S23 operation | Partial | One older emulator walkthrough is documented. No Galaxy S23 result is recorded. |

### 2.6 Follow-up Work for Iteration 3

These checks were not completed by the end of Iteration 2 and are carried forward to Iteration 3.

1. Update the Android test setup for the current `AnalysisViewModel`, then run host tests, coverage, lint, and the APK build on the Iteration 3 release candidate. Record the resulting CI run.
2. Add behavior-focused coverage for required endpoint and adapter paths below the 85% gate; do not add tests solely to increase the count.
3. Walk through a fixed app/backend pairing on both the emulator and Galaxy S23. Record sign-in, linked passages, partial-result behavior, and elapsed time with the tested revisions.
4. Complete a five-event human review of same-event selection, A–G passage provenance, and I1 evidence.

## 3. AI Module Testing - Iteration 3 Plan

### 3.1 Plan

Use five source-backed events. For each, preserve the input article, retrieved candidate list, full article URLs, and the exact app/backend revisions. Two reviewers independently label whether each candidate covers the same event, whether each displayed A-G mark cites a valid pair, and whether each I1 star meets the comparison-evidence rule. Record the denominator, disagreements, resolved labels, and examples of false positives and withheld results. Keep the automated provenance checks separate from judgments about semantic correctness.

### 3.2 Results

At the Iteration 2 close, this evaluation had not run. The completed Iteration 3 pilot and its revised scope are recorded in [Section 5.2](#52-human-evaluation-of-ai-comparison-results); current-model evaluation is in [Sections 7–8](#7-iteration-5-humanllm-validation--2026-12-04).

### 3.3 Iteration 3 Scope Record

The repository now contains 30 human-reviewed source fixtures in [`server/fixtures/gold_v5/`](https://github.com/snuhcs-course/swpp-2026-project-team-05/tree/main/server/fixtures/gold_v5). Section 5.2 reports a pilot human review of 22 phrase pairs sampled from five of those events, rather than a full thresholded evaluation of all 30 fixtures. Because no pass threshold was committed before that review, its 77% agreement value is descriptive and is not presented as a formal pass result. The original two-reviewer plan was not completed; one reviewer performed the pilot, and exact provider model ID, prompt version, decoding settings, and generation command were not preserved with the review.

## 4. Acceptance Testing - Iteration 3 Plan

### 4.1 Original Plan Recorded in Iteration 2

Walk through FR-01 to FR-07 using valid and invalid URLs, sign-in, recent-history reopening, A–G and I1 evidence sheets, partial responses, and retryable failures. Record expected and observed outcomes, device, build/API revisions, and defects.

### 4.2 Frozen Iteration 3 Plan

The product direction changed from a URL-first analysis flow to a reviewed news feed during Iteration 3. The current acceptance plan preserves the original intent—authentication, article reading, grounded comparison, recovery, and saved state—while testing the implemented product flow.

The six frozen user stories and their concrete acceptance criteria and procedures are versioned in [`specs/testing/acceptance-v1.spec.md`](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/main/specs/testing/acceptance-v1.spec.md). They cover account-session restoration, feed browsing, global search, article reading with optional analysis, grounded cross-publisher comparison, and per-account saved-article synchronization. Existing stories and criteria will not be removed or weakened after the Iteration 3 submission.

### 4.3 Results

At the Iteration 2 close, acceptance testing had not run. The subsequent UAT results are recorded in [Cycle 1](#63-uat-cycle-1) and [Cycle 2](#91-uat-cycle-2), with their executed, accepted and untested counts.


## 5. Iteration 3 Results and Evaluation

This section records the additional testing and evaluation completed during Iteration 3.

### 5.1 Automated and Integration Testing

**Owner:** Kim Seungmin  
**Status:** Completed on 2026-11-06

#### Scope

Iteration 3 tested both the individual software components and the current
end-to-end reading path. The automated suites cover authentication, article
feeds and search, followed publishers, saved articles, analysis-data mapping,
and Reader state. A separate six-article release smoke checked that reviewed
production data travelled through the deployed API and rendered correctly in
the installed Android app.

This section evaluates software behavior and integration. Whether an expression
was editorially appropriate or correctly classified under the A–G rubric is a
separate human-evaluation question and is reported in Section 5.2.

#### Success Criteria

The release candidate was required to meet all of the following conditions:

- all required Django, Web, and Android JVM tests pass;
- the enforced backend and Android coverage thresholds pass;
- Web lint and the production build succeed;
- Android lint reports no errors and the debug APK is assembled successfully;
- all six frozen stories match their expected finding and comparison-passage
  structure in the production API;
- all six stories complete the installed Reader flow without a crash, ANR,
  blank article, or infinite loading; and
- analysis preference and save/remove state transitions behave as specified.

Deterministic CI does not call a live LLM, publisher page, or production
credential. Those external boundaries are checked separately through the
release smoke and the human evaluation.

#### Automated Results

The final main-integration pull request passed all required GitHub Actions jobs.

| Area | Test boundary | Result |
| --- | --- | ---: |
| Django | API, persistence, validation, search, analysis adapters, and failure handling | 381 passed |
| Web | API requests, search state, saved articles, and page behavior | 27 passed |
| Android JVM | parsing, repositories, ViewModels, Reader state, and pure UI logic | 84 passed |
| Web static checks | lint and production build | Passed |
| Android static checks | lint and debug APK build | Passed with 0 lint errors |

The enforced coverage measurements also passed:

| Coverage target | Result | Required |
| --- | ---: | ---: |
| Django endpoint and v2 adapter | 88.7% | at least 85% |
| v2 analysis package | 82.5% | at least 65% |
| Reader analysis and response contract | 91.5% | at least 65% |
| Android data layer | 83.0% | at least 80% |
| Android presentation state | 97.0% | at least 85% |
| Android ViewModel | 83.3% | at least 60% |

Coverage reports produced by the same successful run are shown below.

**Backend coverage.py report**

![Iteration 3 backend coverage report](images/iter3-backend-coverage.png)

**Android JaCoCo report**

![Iteration 3 Android coverage report](images/iter3-android-coverage.png)

Evidence: [PR #87](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/87) and [GitHub Actions Verify run 42159845335](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/42159845335).

The earlier release-candidate run that produced the APK used for the six-article
smoke also passed its required jobs: 381 Django tests, 25 Web tests, and 84
Android JVM tests. The final integration added small search and HE follow-up
changes, which account for the two additional Web tests above. Those later
changes did not rerun the live six-article smoke, so the integration result below
remains tied to the November 5 candidate and its [Verify run 42027115443](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/42027115443).

#### Six-Article Release Smoke

Six reviewed stories were frozen before the run to cover one-to-one and
one-to-many comparisons, multiple findings, and mixed single- and multi-source
structures. The APK came from the named CI run and was installed on an API 36
Android emulator. The API projection used the deployed service and the reviewed
database seed.

| Frozen story | Expected findings / comparison passages | Observed | API detail + analysis | Installed Reader |
| --- | ---: | ---: | ---: | --- |
| HD Hyundai Electric quarterly revenue | 2 / 3 | 2 / 3 | 281 ms | Single- and multi-source previews opened |
| Shubao's first public appearance | 1 / 3 | 1 / 3 | 260 ms | Three distinct publishers paged |
| Hong Joon-pyo resumes legal practice | 3 / 8 | 3 / 8 | 279 ms | Three findings and multi-source paging worked |
| Hongdae and Itaewon right-side walking | 3 / 3 | 3 / 3 | 241 ms | Switching findings left no stale explanation |
| Hanwha's first U.S. Navy ship order | 3 / 5 | 3 / 5 | 264 ms | Multi-source preview and grounded passage opened |
| Goheung space-launch industrial complex | 1 / 1 | 1 / 1 | 256 ms | Single-source detail showed no misleading pager |

The API result matched the expected structure in all six cases, and the
installed Reader flow passed in all six cases. No crash, ANR, blank article, or
infinite loading occurred. Turning analysis off and on preserved the visible
body position. Saving and reopening the Hong Joon-pyo story from Saved worked,
and removing it made it disappear from the Saved list.

The timing column is the sum of the authenticated article-detail and analysis
requests, not tap-to-render UI latency. The median was 262 ms and the maximum
was 280 ms when calculated from the unrounded measurements. Per-story values in
the table sum individually rounded request times.

The frozen procedure and detailed evidence are versioned in the repository:

- [Iteration 3 release-smoke specification](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/iteration-3-demo/specs/testing/iteration-3-release-smoke.spec.md)
- [Testing result record](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/iteration-3-demo/docs/testing-documentation.md)

#### Reproducibility Check

A final clean-environment run exposed one setup defect: the OpenRouter client
imported `httpx` directly, but the package was not declared as a direct project
dependency. It had previously been supplied transitively by another library,
which made the omission easy to miss. We added the dependency explicitly and
reran all 381 Django tests and the backend coverage checks successfully. This
change makes the documented test command reproducible on a fresh environment.

#### Interpretation and Limitations

These results support the claim that the release candidate's API contracts,
client state, APK build, reviewed-data projection, and main Android Reader flow
were working together. They do not show that every one of the 30 reviewed
articles has semantically correct analysis. The six-story smoke is an
integration sample, not an AI-accuracy experiment.

Compose rendering and gesture coverage is still limited compared with the JVM
layers. The highest-risk Reader and search interactions are covered by targeted
instrumentation and manual checks, but broader device automation remains future
work. AI accuracy, category correctness, and comparison grounding are evaluated
separately in Section 5.2.


### 5.2 Human Evaluation of AI Comparison Results

**Owner:** Doh Seoyoung  
**Status:** Completed on 2026-11-06

#### Purpose

FrameLESS uses an LLM to compare how a source article and a same-event target article express the same content. For each phrase in the source article, the LLM finds the corresponding phrase in a target article and makes two judgments under the A–G rubric:

- **Category:** which type of expression difference the pair shows (A–G).
- **Strength (0–2):** how strongly the target expresses the content relative to the source. 2 means much stronger; for example, source *"말했다"* versus target *"강조했다"* or *"반발했다"*.

This evaluation reviewed, with a human in the loop, whether the LLM applied the rubric correctly.

#### Method

- **Evaluation set:** 5 events (b06, b13, b16, b20, b33) selected from the 30 reviewed stories, with 25 target articles and **22 LLM-proposed phrase pairs**.
- **LLM output under review:** generated by Claude Opus.
- **Review:** For each pair, the reviewer read the source sentence and the target sentence and checked two things:
  1. Whether the assigned category is correct. For example, if a pair was classified as G, does it really belong to G?
  2. Whether the estimated strength is correct.
- **Record:** The reviewer wrote a short note for every pair and recorded a corrected strength whenever she disagreed with the LLM.

#### Results

**Strength.** The reviewer disagreed with the LLM's strength on **5 of 22 pairs**. The remaining **17 of 22 (77%)** had no correction.

| Pair | Code | LLM strength | Reviewer strength | Reason |
|------|:----:|:------------:|:-----------------:|--------|
| b20-2-A2 | B | 1 | 2 | Target is much more subjective |
| b20-3-A2 | D | 1 | 2 | Target is much more subjective |
| b20-3-A4 | D | 1 | 2 | Target is much more subjective |
| b20-4-A2 | A | 1 | 2 | Target uses "지적했다" |
| b33-2-A1 | D | 1 | 0 (tentative) | No clear difference |

Four of the five corrections raised the strength from 1 to 2. In these cases the LLM **underestimated** the difference.

**Category and validity.** The reviewer's notes on all 22 pairs fall into five groups:

| Group | Pairs | Count |
|-------|-------|------:|
| Agreed with both the category and the strength | b13-1-A5, b13-2-A5 (E), b33-1-A5 (G), b33-3-A5 (C) | 4 |
| Category accepted, but the strength was too low | b20-2-A2, b20-3-A2, b20-3-A4, b20-4-A2 | 4 |
| Questioned whether a meaningful difference exists at all | b13-3-A1/A3/A5 (G: "복귀했다" vs. "전해졌다/알려졌다"), b16-2-A2 (G), b33-2-A1 (D) | 5 |
| Questioned whether the category fits | b16-1-A1/A3/A4/A5 (F: "함께 일한 관계자" vs. "혐의를 받는 측근"; the F definition seemed unclear), b16-2-A1/A5 (G: "추가로" reads as negative intent rather than certainty) | 6 |
| Questioned which side is stronger | b16-3-A1/A4, b20-1-A2 (A: "주장했다" vs. "밝혔다/설명했다/말했다") | 3 |

#### Findings

1. **The LLM tends to underestimate strength when the target is clearly more subjective.** All four upward corrections came from event b20.
2. **Small certainty differences are over-flagged as G.** Of the five pairs where the reviewer judged the difference too small to show readers, four were G, for example an assertion versus hearsay about the same fact.
3. **Category boundaries are unclear for F and for G versus E.** The F pairs and the "추가로" pairs show that the rubric definitions alone did not settle the category.
4. **The strength scale has no direction.** Strength measures only how much stronger the target is than the source. When the source wording is the more subjective one (for example, a source that uses "주장했다"), the scale cannot express it.

#### Limitations

- One reviewer judged all 22 pairs. Inter-rater agreement has not been measured.
- 22 pairs from 5 events are a small sample. Most categories have only 1–7 pairs, so per-category conclusions are not possible.
- The 77% strength agreement treats every pair without a written correction as agreement.


### 5.3 Heuristic Evaluation

#### Method

We conducted an in-class heuristic evaluation of the Android application using the provided usability-heuristics sheet. The four completed evaluator tabs in the [original HE workbook](https://docs.google.com/spreadsheets/d/195ZjC5OU8LIe9aI-DctcUx-TUk3juf60lbZUYHbt3lI/edit?usp=drivesdk) assess the APK against the ten standard usability heuristics. Evaluators inspected the main flow: browse the feed, open an article, toggle expression analysis, inspect a highlighted expression and its comparison sheet, open the original source, and use saved articles/source management.

The severity scale was:

- **0:** No usability problem
- **1:** Cosmetic problem
- **2:** Minor usability problem
- **3:** Major usability problem
- **4:** Usability catastrophe

#### Results Summary

No evaluator reported a major or catastrophic issue. Across 40 heuristic ratings, the source records **two minor issue instances** and **nine cosmetic issue instances**; the remaining 29 ratings indicate no problem. Evaluators generally found the app's system status, familiar icon usage, navigation controls, error-recovery messages, and overall visual simplicity understandable.

| Priority | Heuristic | Finding | Severity | Planned follow-up |
| --- | --- | --- | --- | --- |
| P1 | Recognition rather than recall | A highlighted expression can open a long explanation, making it difficult to scan the key difference quickly. | Minor (2) | Shorten the first visible explanation and use progressive disclosure for supporting detail. |
| P1 | Help and documentation | The A–G rubric requires verbal explanation; the app does not give readers enough guidance to interpret its criteria independently. | Minor (2) | Provide concise criterion definitions and examples within the app. |
| P1 | Error prevention | If a user turns expression analysis off in one article, it can remain off when the user opens another article. This can hide the app's core comparison feature. | Cosmetic (1) | Review the default/toggle persistence behavior so expression analysis remains discoverable in each Reader session. |
| P2 | Consistency and standards | Switching between expression-analysis and original-reading states can shift the article text position. The keyboard also does not always dismiss when tapping outside the input field. | Cosmetic (1) | Preserve reading position/layout across state changes and make outside-tap keyboard dismissal consistent. |
| P2 | Help and documentation | The UI is generally understandable, but evaluators noted that no explicit feature guide exists. | Cosmetic (1) | Add concise in-context guidance where a user first encounters expression analysis and comparison. |
| P3 | Error prevention / efficiency | Search results do not clearly distinguish "no article in this topic" from "no article for this keyword." One evaluator also suggested quicker access to frequently used Reader actions. | Cosmetic (1) | Improve no-result guidance and review whether a lightweight Reader shortcut is useful. |
| P3 | Visual identity | One evaluator suggested adding a restrained product color while keeping the current minimal layout. | Informational | Consider during later UI polish; this is not a release blocker. |

#### Interpretation and Limitations

The central usability risk was **discoverability and readability of the comparison feature**, rather than failure of basic navigation. We therefore prioritize making expression analysis visible, reducing the first level of explanatory text, and preserving the Reader's visual position when display modes change.

This was a short class-based evaluation with a small evaluator sample. It identifies UI issues and improvement priorities; it does not evaluate the factual validity or rubric accuracy of AI-generated comparisons. Those results are reported separately in Section 5.2. The submitted HE workbook retains the evaluator-level comments and severity ratings.

### 5.4 Physical-Device Regression Test


**Test date:** 2026-11-03  
**Device:** Physical Galaxy device  
**Build:** HE release debug APK  
**Network/server condition:** Wi-Fi connected; deployed backend reachable.

### Method

We installed the HE-release APK on a physical Galaxy device and recorded a continuous end-to-end walkthrough. The test covered the main user flow:

Feed → Reader → expression-analysis toggle → highlighted expression → comparison sheet → original source → saved articles.

### Results

| Tested flow | Result | Evidence |
| --- | --- | --- |
| Browse topic-based feed and open an article | Pass | Demo video |
| Read the full article and toggle expression analysis | Pass | Demo video |
| Open a highlighted expression and inspect the comparison sheet | Pass | Demo video |
| Navigate/close the comparison sheet and open the original source | Pass | Demo video |
| Save an article and reopen it from Saved Articles | Pass | Demo video |

**Result:** All HE demo flows completed successfully on the physical device. The APK was installable and connected to the deployed service during the walkthrough.

**Scope note:** This regression run verifies the user-facing release flow on a physical device. Semantic correctness of AI-generated comparison results is evaluated separately in Section 5.2.


## 6. Iteration 4 Release Verification

Iteration 4 used one release identity across the final automated run, deployed
clients, production API smoke, and Android build. The main candidate was commit
[`ffc093c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ffc093c1301bf1ac3070e5925e74d8852fcdef9b), tested on 20 November 2026.

### 6.1 Test Design

The release decision combines three types of evidence rather than treating one
large test count as sufficient:

1. **Deterministic CI** checks API and persistence behavior, client state,
   parsing, coverage gates, lint, production Web build, and APK assembly with
   fixed inputs.
2. **Dataset-aware production smoke** checks that the deployed API and current
   database still form a usable Reader projection. It selects six structurally
   valid articles and stores their IDs, content hashes, analysis versions,
   evidence offsets, latency, and a sample fingerprint so the run remains
   auditable even when production articles later change.
3. **UAT and device evidence** checks end-user flows and usability. Cases that
   require a prepared failure state remain untested when that state is not
   available; they are not counted as automated passes or silently classified
   as product defects.

The historical Iteration 3 smoke remains unchanged. Its six fixed titles were
useful for that reviewed dataset, but they are no longer the Iteration 4 release
oracle because the production corpus was replaced.

### 6.2 Final Automated Results

All required jobs passed in
[Verify run 44697780855](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/44697780855).

| Area | Result | Coverage result |
| --- | --- | --- |
| Django | 421 tests passed; configuration and coverage checks passed | Endpoint + v2 adapter 88.7% (goal 85%); v2 analysis 82.5% (goal 65%); Reader contract 91.5% (goal 65%) |
| Web | 37 tests in 9 files passed; lint reported 0 warnings/errors; production build passed | No Web coverage threshold is used |
| Android JVM | 122 tests passed with no failures or skips; lint reported 0 errors and 36 warnings; debug APK built | Data 83.8% (goal 80%); presentation state 97.0% (goal 85%); ViewModel 85.0% (goal 60%) |

Compose views and theme measured 4.9% JVM line coverage. This remains a device-
and instrumentation-test gap; it is not included in a misleading aggregate pass
percentage. The CI APK SHA-256 is
`23ce07d220c0c37ca4ff44283b6af85f2e3fe8daa4ba5b4f656f92ecf18694f7`.

Robolectric requires a large Android runtime JAR. During release verification,
its independent runtime downloader failed before any test method ran. The build
now resolves that pinned JAR through Gradle and gives Robolectric a local
directory. The same 122 tests then passed locally, on the pull request, and on
the final main workflow.

### 6.3 UAT Cycle 1

Three testers used a Galaxy S22 to execute five current user stories. They
completed 128 of 144 planned step executions and accepted 109/128 (85.2%). All
92 positive-path executions passed. Negative paths accepted 17/36 (47.2%), and
16 planned executions were not run.

| User story | Accepted / executed | Acceptance rate |
| --- | ---: | ---: |
| Expression analysis and cross-publisher comparison | 28 / 28 | 100% |
| Source traceability | 20 / 26 | 76.9% |
| Home-feed browsing | 18 / 25 | 72.0% |
| Article search and category filtering | 25 / 27 | 92.6% |
| Save and revisit articles | 18 / 22 | 81.8% |

Most of the 19 rejected executions were negative cases whose prerequisites were
not available in the session, including dead publisher links, an empty category,
a single-request failure, and a second account. The next cycle should prepare
these states before testing and use **Not Tested** when a prerequisite is
missing. One reproducible issue was observed outside the scripted cases: an
empty search query combined with a category change left the displayed list
unfiltered. The later search-state redesign removed that mode, and current Web
regression tests cover normal category navigation, corpus-wide search, category
filters, retry, and query reset.

### 6.4 Production API Smoke

The final smoke passed all six sampled articles, taking two each from Politics,
Society, and Economy. It checked article identity and body, analysis freshness,
stored source and comparison offsets, at least one comparison-backed finding,
and the ability to open the compared article as a first-class Reader article
with its own ready analysis.

The public feed projection exposed eight entries (3 Politics, 3 Society, 2
Economy). Median article-detail plus analysis latency was 282 ms and the
maximum was 309 ms. No scan request failed. The exact six records and sample fingerprint are
preserved in the repository's
[smoke evidence](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/main/docs/evidence/iteration-4-release-api-smoke.json).

### 6.5 Physical-Device Walkthrough and Remaining Gaps

The Iteration 4 recording on a Samsung Galaxy S22 covers global search, normal
article reading, analysis markers, expression comparison, opening a compared
article in the internal Reader, saving it, and reopening the complete Saved
article offline. The environment and flow are documented on the
[`iteration-4-demo`](https://github.com/snuhcs-course/swpp-2026-project-team-05/tree/iteration-4-demo)
branch.

The walkthrough does not replace unexecuted failure cases. Two-account
isolation, forced single-request failures, and every staged link-analysis error
partition were not repeated manually on the physical device. Their deterministic
tests passed, but their manual results remain open.

No new frozen semantic-accuracy experiment was completed in Iteration 4. The
release evidence supports schema validity, content-hash freshness, stored-text
grounding, comparison provenance, and recoverable software behavior. It does not
claim that every generated editorial label or explanation is correct; the human
evaluation in Section 5.2 was the latest semantic-quality evidence at the Iteration 4 close. Sections 7–8 record the later Iteration 5 evaluation.

## Iteration 5 overview

| Evaluation | Scope | Main outcome |
| --- | --- | --- |
| Automated release checks | Main e0658e5, Verify CI | Django 554 run (14 skips), PostgreSQL subset 65 passed, Web 48 passed, Android 284 passed; six coverage gates passed. |
| Human–LLM validation | 12 events; 538 usable response pairs | 86.0–93.7% agreement on Yes/No criteria; weaker agreement on 1–5 scores. |
| Additional AI quality review | 18 separate events; 94 article texts; 523 ratings | Context matching 91.5%; useful expression contrast 47.9%, the main improvement priority. |
| UAT cycle 2 | Three tester tabs; five user stories | 113/113 executed steps accepted; one not tested; satisfaction 4.91/5 across 77 item ratings. |
| In-class alpha | Four testers, five scenarios each | 20/20 tasks completed; mean SUS 76.3/100; UI fixes and regressions recorded. |
| Telemetry follow-up, Dec. 5 | Configured debug APK on a physical Galaxy S22 | Seven event types observed; five Firebase uploads returned HTTP 204. Console and store-build checks remain open. |

### Automated release checks — 2026-12-04

[Verify run 47304051967](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/47304051967)
passed all three jobs on main **`e0658e5`**, using Ubuntu 24.04, Python 3.12,
Node 24, Java 21 and PostgreSQL 17. Results below come from the CI logs and
original artifacts, not the number of test declarations in source code.

| Area | Test result | Other checks |
| --- | --- | --- |
| Django / SQLite | **554 run: 540 passed, 14 skipped**, no failures | Configuration, coverage-gate self-tests and all backend coverage gates passed. |
| PostgreSQL subset | **65 passed** | Exercises locking/concurrency and DB-specific behavior; overlaps the main suite. |
| Web | **48 passed in 10 files** | Lint and production build passed. |
| Android JVM | **284 passed in 47 suites**, no failures/errors/skips | Lint: 0 errors, 70 warnings. Debug APK and AndroidTest APK assembled. |

The SQLite skips require PostgreSQL and are exercised by the dedicated DB job;
these overlapping runs are not added into a single test count. AndroidTest APK
compilation is not evidence of an instrumentation run; device results are
reported separately in Section 9.

| Line-coverage group | Goal | Actual | Status |
| --- | ---: | ---: | --- |
| Django endpoint + v2 adapter | ≥85% | **88.8%** | Pass |
| v2 analysis | ≥65% | **82.5%** | Pass |
| Reader analysis + response contract | ≥65% | **91.5%** | Pass |
| Android data | ≥80% | **81.0%** | Pass |
| Android presentation state | ≥85% | **97.0%** | Pass |
| Android ViewModel | ≥60% | **89.5%** | Pass |
| Compose views/theme, host JVM | Tracking only | **34.8%** | Open device-coverage gap |

All six enforced gates passed without changing targets. UI/theme coverage and
lint warnings remain visible limitations. The [coverage gate policy](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/e0658e54ca331bf992d6bc8262de684fac25ad71/ci/check_coverage.py) fixes the measured groups; AI quality scores
and live telemetry are separate checks.

<details>
<summary>Commands, original coverage reports and reproducible evidence</summary>

The [frozen CI workflow](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/e0658e54ca331bf992d6bc8262de684fac25ad71/.github/workflows/verify.yml)
contains the exact setup, PostgreSQL command and coverage-gate invocations.
Core commands, with dependencies installed, are:

```sh
FRAMELESS_USE_SQLITE=1 python -m coverage run --branch --source=server manage.py test --verbosity 1
(cd web && npm test && npm run lint && npm run build)
(cd android && ./gradlew :app:jacocoDebugUnitTestReport :app:lintDebug :app:assembleDebug :app:assembleDebugAndroidTest --no-daemon)
```

[Machine-readable summary](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-ci-e0658e5/summary.json) and [source/job audit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-ci-e0658e5-source-audit.json)
preserve counts, covered/total lines, artifact hashes and job provenance.
Original [backend coverage artifact](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-ci-e0658e5/backend-coverage-e0658e5.zip) and [Android test artifact](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-ci-e0658e5/android-test-evidence-e0658e5.zip)
are archived here so evidence outlives GitHub's artifact-retention period.

![Original Android JaCoCo report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-android-coverage-e0658e5.jpg)

The JaCoCo screenshot's `Cov.` columns are instruction and branch coverage;
the table above independently uses its **LINE** counters.

![Original backend coverage.py report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-backend-coverage-e0658e5.jpg)

Backend overall coverage is 81.5% for lines and 68.9% for branches (78.1%
combined). The six release gates use the line groups above, not a substituted
overall or branch percentage. CI remains offline and carries no Firebase
configuration or live model/publisher credentials.

</details>

## 7. Iteration 5 human–LLM validation — 2026-12-04

### Method and results

Four team members and the LLM used the same [seven-criterion rubric](Iteration-5-AI-Rubric)
on 12 events covering Politics, Society and Economy, with 65 article texts.
The comparison contains **538 usable human–LLM response pairs**, excluding
missing and Unsure responses. Individual reviewer answers are retained; these
are not 538 independent events or adjudicated reference labels.

| Criterion | Comparable pairs | Exact agreement | Gwet AC1 |
| --- | ---: | ---: | ---: |
| C1 Context matching | 63 | 93.7% | 0.932 |
| C4 Expression-tone classification | 114 | 86.0% | 0.827 |
| V2 Relative article placement | 69 | 91.3% | 0.900 |

| Scored criterion | Comparable pairs | Spearman ρ | MAE (1–5 scale) | Within ±1 point |
| --- | ---: | ---: | ---: | ---: |
| C2 Meaningful expression contrast | 64 | 0.106 | 1.22 | 70.3% |
| C3 Pair-explanation support | 64 | 0.028 | 1.09 | 71.9% |
| V1 Article-summary faithfulness | 94 | 0.312 | 0.73 | 89.4% |
| V3 Placement-description support | 70 | 0.276 | 1.01 | 72.9% |

Classification agreement supports using the LLM to assist further review, but
Yes-heavy responses limit conclusions about rare errors. The low ordinal
correlations and generally higher LLM scores mean the grades are descriptive
assessments rather than substitutes for human grades.

These tables use the source document's v2 judgments, including two revised C1
verdicts that raised agreement from 87.3% to 93.7%. The original run and metric
corrections remain in the [detailed audit](Iteration-5-AI-Validation#source-revisions-and-metric-audit),
including Cohen κ, response distributions and unreproduced AC2 figures.
Evidence: [team evaluation document](https://docs.google.com/document/d/1ueKbv564mShv-1NXdLbMwQ9C3SVdYbLH8_SWCMVxjbM/edit?tab=t.7i6u2t6ykgty),
[paired ratings](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-pairs.csv) and [readback audit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-readback-audit.json).

## 8. Iteration 5 additional-corpus LLM quality evaluation — 2026-12-04

### Plan and execution

Select six latest unused public events per category, excluding the 12
calibration events and retaining sparse cases. The frozen set contains
**18 events, 94 judge-input article texts, 273 case units and 523 criterion
ratings**. The [pre-run plan](Iteration-5-AI-Corpus-Plan) and
[specification](Iteration-5-AI-Corpus-Specification) document selection and units.

Stored outputs were captured at 22:55:54–22:56:13 KST on December 4. Three fresh
contexts evaluated 36 batches using the calibration rubric, without human
answers or earlier scores. Exact model/decoding settings were not exposed.
All initial judgments passed ID, coverage, score-domain and quotation checks.
The table uses 71 corrected C3 judgments and the unchanged 452 other judgments.

### Results and findings

![Additional-set classification rates and score distributions](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/assets/corpus18-semantic-quality-summary.png)

| Criterion | Rated units | Mean (1–5) | Yes or 4–5 count | Yes or 4–5 rate |
| --- | ---: | ---: | ---: | ---: |
| C1 Context matching | 71 | — | 65 | 91.5% |
| C2 Meaningful expression contrast | 71 | 3.06 | 34 | 47.9% |
| C3 Stored pair-explanation faithfulness | 71 | 3.93 | 40 | 56.3% |
| C4 Expression-tone classification | 130 | — | 105 | 80.8% |
| V1 Article-summary faithfulness | 72 | 3.76 | 42 | 58.3% |
| V2 Relative article placement | 54 | — | 47 | 87.0% |
| V3 Placement-description support | 54 | 4.44 | 50 | 92.6% |

Rates use all applicable units: Yes for C1/C4/V2, and 4–5 for scored criteria.
The one C4 Unsure remains in the denominator; no model judgments are missing.
C3 was reassessed because the original extractor omitted existing explanation
text. The [source correction](Iteration-5-AI-Explanation-Specification) preserves
the original inputs/results and unchanged scoring anchors.

**The main repair priority is useful contrast:** passages often match in
context but differ only in synonyms, such as “소송전” versus “법적 대응”. C2's
47.9% positive rate is below the calibration set's 88.9%. Explanation consistency
and article-summary focus also need work: 31/71 C3 cases scored 2–3, and only
58.3% of V1 summaries scored 4–5. These are identified repair priorities, not
completed fixes; [failure examples](Iteration-5-AI-Quality#representative-failures-and-repair-cases)
connect each finding to article quotations.

### Evidence and limits

These are LLM-rated quality results; Section 7 separately reports human–LLM
agreement. Numerical acceptance thresholds were not finalized, so no formal
release pass is declared. Evaluation tooling passed **33 offline tests**.

- [Detailed results and distributions](Iteration-5-AI-Quality), including the separate calibration cohort and secondary 30-event summary.
- [Current 523 ratings with reasons/evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-judgments-v2.csv) and [result JSON](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-quality-report-v2.json).
- [Original 30-event input/output package](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.zip), [inventory/hash](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.manifest.json) and [supplementary C3 validation](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-c3-semantic-validation-v2.json).

The original package retains 814 ratings and was replayed offline. The current
semantic view replaces 71 C3 slots with separately preserved supplementary
judgments; the two later C1 verdict edits in Section 7 are not applied to this
quality table. Full source/version and reproduction details remain in the
linked report.

## 9. Iteration 5 UAT, alpha testing and telemetry

### 9.1 UAT cycle 2

Three testers used Galaxy S22/S25 devices to evaluate the same five user stories:
expression comparison, source traceability, feed browsing, search/filtering and
saved articles. The [source sheet](https://docs.google.com/spreadsheets/d/1BbBRFc4wzC3m7xY0IXb9M3TBZcyk4XEN1fpqdhUJ_Ko/edit?usp=drivesdk)
contains Given/When/Then criteria for normal use, boundaries and failure recovery.

| Measure | Recorded result |
| --- | --- |
| Accepted / executed steps | **113/113 (100%)** |
| Executed / planned steps | **113/114 (99.1%)** |
| Not tested | **1**: unavailable-article detail, Tester1 step 3.8 |
| Satisfaction | **4.91/5 across 77 item ratings** |

Cycle 1 accepted 109/128 executed steps (85.2%). Cycle 2 revised the procedure
from 48 to 38 steps per tester; builds, fixtures and case mix also differ, so
the rates are not a controlled before/after comparison. Minor feedback remains
about comparison separation, action labels, navigation context and search
filters. The [readback](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-uat-cycle2-readback-20261204.json) retains the individual results and original
source-date inconsistencies; the source sheet was not edited.

### 9.2 In-class alpha and follow-up

On **November 30**, four course participants completed five scenarios each
without assistance: **20/20 tasks**. The [original alpha sheet](https://docs.google.com/spreadsheets/d/1plC3651gxnpU3YBc_uMQ7_2s5A5JSP1W2W0dU7i33dU/edit?usp=drivesdk)
records SUS scores of 65.0, 77.5, 82.5 and 80.0: **76.3/100 on average (n=4)**.

| Feedback | Change |
| --- | --- |
| Authentication labels clipped | Increased usable button height; checked enlarged text and both themes. |
| Tutorial persistence and mismatch | Hide completed guidance, retain replay and align copy with automatic selection. |
| Unclear expression interaction | Add press feedback, repeated-press response and scroll cancellation. |
| Comparison context and inconsistent styling | Restore category/current-publisher context; align headings/search and remove trailing separators. |

The [11/30 regression record](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/specs/testing/alpha-feedback-ui.spec.md) reports **264 JVM tests and 18 physical-device
cases passed**, plus successful build, lint and coverage tasks.
[PR #141](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/141)
links the initial fixes. Manual gaps remain in the record; task completion does
not close every usability concern. Analysis usefulness and redundant comparisons
also informed the AI quality review in Section 8.

### 9.3 Telemetry implementation and metrics

Android implements Firebase Analytics, Crashlytics and Performance Monitoring
in Firebase-configured builds. The [specification](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/specs/features/telemetry.md) defines 19
fixed events, parameter/privacy rules, targets and deterministic ViewModel tests.

| User goal | Signals / measures |
| --- | --- |
| Read and compare coverage | `article_open`, `analysis_view`, `comparison_open`, `comparison_page`: engagement, depth and analysis display time. |
| Check original reporting | `original_open`: source checking after comparison. |
| Find and save articles | `search_submit`, `search_result`, `save_toggle`: search outcomes and save actions. |
| Use a stable, responsive app | Crash/ANR reports, `api_error`, startup/HTTP/analysis traces: failures and latency. |

No account details, search text, article IDs or article contents are recorded.
Home/News/MY still share a legacy route code, and the portal category control
does not emit `category_select`. The [beta plan](Beta-Testing-Plan#6-telemetry-performance-and-privacy)
requires receipt checks on the distributed build. The completed beta survey is
reported [separately in Section 10](#beta-follow-up-survey); the December 5
debug evidence does not establish receipt from the distributed build. Android removed the external-original action after this snapshot. [Reader update](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/192)

### Follow-up device verification — 2026-12-05

The original installed APK lacked Firebase configuration. Rebuilding unchanged
main `e0658e5` with the team's git-ignored configuration resolved initialization;
the debug APK was installed on a physical Galaxy S22 without clearing app data.

| Check | Observed result |
| --- | --- |
| App events | Seven distinct event types observed |
| Firebase Analytics uploads | **Five app-scoped uploads returned HTTP 204**, 00:09:33–00:12:04 KST |
| Related unit tests | **53 NewsViewModel tests passed**, zero failures/errors/skips; APK assembly and installation succeeded |

![Physical-device event and upload evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-telemetry-live-20261205.png)

The [sanitized log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-telemetry-live-20261205.txt) and [build/test evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-telemetry-live-20261205.json) retain
timestamps, APK hash and scope. The figure summarizes actual Android/GmsCore
logs, not a Console screenshot. It establishes debug Analytics upload acceptance;
At that date, Console DebugView, other event types, crash/ANR reports, Performance traces and
the signed store build remained separate checks. The [December 13 follow-up](#signed-apk-and-console-follow-up--2026-12-13) verifies signed-v26 smoke and Console receipt. These are manual test events;
debug logging was turned off afterward. This December 5 follow-up is separate
from the December 4 submission snapshot.

## 10. Post-iteration beta feedback and release verification

### Beta follow-up survey

The December 7–11 beta concluded with three survey responses, submitted on December 10–11. The survey reused the ten SUS statements in the same order and with the same five-point scale as alpha, translated into Korean, and added usage frequency and two open-ended questions. [Beta responses](https://docs.google.com/spreadsheets/d/1Qv7IFE7ZQUdfWtOcm8H6wWZxYCiQr5Xj95IY7rKm02I/edit?gid=1479161725) · [Alpha responses](https://docs.google.com/spreadsheets/d/1plC3651gxnpU3YBc_uMQ7_2s5A5JSP1W2W0dU7i33dU/edit)

| Survey | Responses | Mean SUS / 100 |
| --- | ---: | ---: |
| Alpha · November 30 | 4 | 76.25 |
| Beta · December 10–11 | 3 | 77.50 |

Beta scores were 57.5, 82.5 and 92.5. These were recalculated from the ten raw answers: sum `(rating − 1)` for odd-numbered items and `(5 − rating)` for even-numbered items, then multiply by 2.5. The small, partly overlapping samples and different usage settings support a descriptive comparison only; the 1.25-point increase does not establish a usability improvement. Two respondents reported 2–3 uses that week and one reported one use or fewer.

Respondents valued seeing other outlets at a glance, short explanations in the bottom bar, and direct navigation to related reports. Remaining feedback concerned highlights with little meaningful contrast, unclear same/different-focus grouping when switching articles, identifying the current publisher among logos, and first-time guidance. These remain follow-up findings unless separately verified as resolved; the merged beta changes below record their own scope.

### Beta feedback and follow-through

For the December 7–11 beta window, this review covers feedback posted in the tester channel and corresponding changes merged into main. [Beta plan](Beta-Testing-Plan) · [December 9 feedback](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796748399471839) · [December 11 feedback](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796974246932479)

| Feedback | Change in main | Verification evidence |
| --- | --- | --- |
| First-time tutorial controls were unclear and lacked a way to go back. | The first step says Next, later steps offer Back, and Reader guidance uses simpler copy. | [#189](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/189) updated the Android tutorial regression. December 11 main CI passed. |
| The comparison sheet's handle was confusing, and readers lacked a scroll-position cue. | Removed the comparison handle and added a Reader scrollbar. | Merged in [#189](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/189). Main CI passed. A targeted physical-device rerun remains unconfirmed in this record. |
| Guests hit the sign-in prompt only after trying to subscribe. | The home invitation now opens the sign-in prompt directly and makes the action explicit. | [#191](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191) records the behavior on a physical Android device with a debug build. |
| Returning to the top of a long tab took too much scrolling. | Tapping the active tab again scrolls its list to the top. | [#191](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191) records a device check for Home, News, Publishers and MY. |
| The weather and market tiles were misaligned with the rest of Home. | The tiles now align with the page margins and snap to position. | [#191](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191) records a device check for both alignment and snapping. |

The December 11 feedback also raised discoverability of analysis controls and text-size flexibility. The reported scroll issue needs a reproducible screen or article and gesture sequence. [Tester report](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796974246932479)

### Signed APK and Console follow-up — 2026-12-13

The installed Galaxy S22 APK was pulled back and matched byte-for-byte to the signed v26 distributable (version 1.0.0, SHA-256 `b1b48e61b2efc8a1b48f70f56e472011da6894b5a6d142adb24f41b9335eedbb`). APK v2 signature verification passed and the package was not debuggable. No reinstall or app-data reset was needed.

| Check | Observed result |
| --- | --- |
| Signed APK smoke | Home/feed, article body and analysis, comparison evidence, related-article opening and Back, and search-result opening passed. No crash or ANR was observed during these checks. |
| Analytics Console receipt | DebugView showed **18 events across 7 types**, including `article_open`, `analysis_view`, `comparison_open`, `search_submit` and `search_result`; event timestamps matched the device actions. |
| Performance Console | The December 7–13 dashboard contained `analysis_display` (143 samples) and `_app_start` (36 samples). These existing project records are not attributed to this v26 run or treated as a controlled latency result. |
| Cleanup | Restored verbose-log properties, disabled Analytics debug mode and restarted the app. |

[Build/device and Console record](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/summary.json) · [Sanitized app-event log](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/app-events-sanitized.txt) · [Console observations and scope](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/console-observations.md) · [Reader](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/03-reader.png) · [Comparison](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/04-comparison.png) · [Search](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/09-search.png)

The exact One Store submission hash was unavailable, so this verifies the signed distributable, not store-package identity. Crashlytics showed no matching open crash issues for December 7–13; the separate debug-only forced-crash receipt and ANR delivery remain unverified. No deliberate crash was triggered in the release app. This targeted smoke does not replace the wider UAT or failure-state matrix.

### Release verification and open checks

[Release verification](#release-verification) records the latest inspected main CI and signed APK run. An earlier December 11 signed build failed in the Gradle signing guard. The fix kept the guard and configuration cache and passed the retry at `6e2be46`. [Initial failure](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48727273965) · [Passing retry](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48728218514) · [Signing fix](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/192)
