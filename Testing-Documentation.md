# FrameLESS Testing Documentation - Iteration 2 Onwards

**Updated:** 5 December 2026 (KST)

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

#### Latest GitHub Actions run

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

Not run in Iteration 2. The source-backed human evaluation is planned for Iteration 3; no semantic-accuracy result is claimed here.

### 3.3 Iteration 3 Scope Record

The repository now contains 30 human-reviewed source fixtures in [`server/fixtures/gold_v5/`](https://github.com/snuhcs-course/swpp-2026-project-team-05/tree/main/server/fixtures/gold_v5). Section 5.2 reports a pilot human review of 22 phrase pairs sampled from five of those events, rather than a full thresholded evaluation of all 30 fixtures. Because no pass threshold was committed before that review, its 77% agreement value is descriptive and is not presented as a formal pass result. The original two-reviewer plan was not completed; one reviewer performed the pilot, and exact provider model ID, prompt version, decoding settings, and generation command were not preserved with the review.

## 4. Acceptance Testing - Iteration 3 Plan

### 4.1 Original Plan Recorded in Iteration 2

Walk through FR-01 to FR-07 using valid and invalid URLs, sign-in, recent-history reopening, A–G and I1 evidence sheets, partial responses, and retryable failures. Record expected and observed outcomes, device, build/API revisions, and defects.

### 4.2 Frozen Iteration 3 Plan

The product direction changed from a URL-first analysis flow to a reviewed news feed during Iteration 3. The current acceptance plan preserves the original intent—authentication, article reading, grounded comparison, recovery, and saved state—while testing the implemented product flow.

The six frozen user stories and their concrete acceptance criteria and procedures are versioned in [`specs/testing/acceptance-v1.spec.md`](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/main/specs/testing/acceptance-v1.spec.md). They cover account-session restoration, feed browsing, global search, article reading with optional analysis, grounded cross-publisher comparison, and per-account saved-article synchronization. Existing stories and criteria will not be removed or weakened after the Iteration 3 submission.

### 4.3 Results

Not run in Iteration 2. Per the course schedule, results for these frozen acceptance stories are due in Iteration 4.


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
evaluation in Section 5.2 remains the latest semantic-quality evidence.

## 7. Iteration 5 human–LLM validation — 2026-12-04

### Method and agreement results

**Human and LLM judgments agreed on 86.0–93.7% of the Yes/No decisions.**
Four team members evaluated the same article material and seven-criterion
rubric as the LLM. The 12-event calibration set covers Politics, Society and
Economy, with 65 article texts. The
[completed evaluation document](https://docs.google.com/document/d/1ueKbv564mShv-1NXdLbMwQ9C3SVdYbLH8_SWCMVxjbM/edit?tab=t.7i6u2t6ykgty)
contains the reading material, individual responses, LLM judgments and v2
validation summary. The comparison includes **538 usable human–LLM pairs**,
excluding missing and Unsure responses.

| Criterion | Comparable pairs | Exact agreement | Gwet AC1 |
| --- | ---: | ---: | ---: |
| C1 Context matching | 63 | 93.7% | 0.932 |
| C4 Expression-tone classification | 114 | 86.0% | 0.827 |
| V2 Relative article placement | 69 | 91.3% | 0.900 |

The high agreement on context matching and classification supports using LLM
judgments to assist the additional article review. Most responses are Yes, so
agreement on this sample does not establish how reliably the judge catches rare
errors. The [detailed report](Iteration-5-AI-Validation) gives response
distributions and Cohen κ alongside AC1.

| Scored criterion | Comparable pairs | Spearman ρ | MAE (1–5 scale) | Within ±1 point |
| --- | ---: | ---: | ---: | ---: |
| C2 Meaningful expression contrast | 64 | 0.106 | 1.22 | 70.3% |
| C3 Pair-explanation support | 64 | 0.028 | 1.09 | 71.9% |
| V1 Article-summary faithfulness | 94 | 0.312 | 0.73 | 89.4% |
| V3 Placement-description support | 70 | 0.276 | 1.01 | 72.9% |

Agreement is weaker on the 1–5 scales: LLM scores tend to be higher and do not
closely reproduce human rankings. Section 8 therefore uses them to describe
quality patterns and identify cases for review, rather than as a substitute for
human grades.

The table uses the source document's **v2 corrected judgments**. Two revised
LLM C1 verdicts increased observed agreement from 87.3% to 93.7%; the original
run is retained. The [detailed report](Iteration-5-AI-Validation#source-revisions-and-metric-audit)
records these changes and the source AC2 figures that did not reproduce.
[Paired ratings](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-pairs.csv) and
the [metric audit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-readback-audit.json)
support the tables above.

## 8. Iteration 5 additional-corpus LLM quality evaluation — 2026-12-04

### Purpose, scope and criteria

This stage evaluates the app's stored reader-facing analysis on **18 additional
recent events**, separate from the 12-event human–LLM calibration study. Six
latest unused public events were selected per category using frozen publication
order, deterministic ties and seed-based card-target selection. Sparse events
were retained; Q17 has three actual comparisons rather than four. No selected
event or article overlaps the calibration inputs.

The LLM received **72 primary articles and 22 required context articles: 94
unique texts**. The capture preserved 104 article candidates; ten supplementary
context candidates were not needed by the selected comparisons and were not
supplied to the judge. Actual units: 71 expression pairs, 130 distinct labeled
expressions, 72 own-article summaries and 54 relative placements/descriptions,
for **273 case units and 523 criterion judgments**.

The exact [seven-criterion rubric](Iteration-5-AI-Rubric)
defines all 1–5 anchors, Yes/No/Unsure, source evidence and missing-output rules.
C1/C4/V2 use Yes/No/Unsure; C2/C3/V1/V3 use anchored 1–5/Unsure. Criteria were
not changed after observing scores. The [frozen-scope specification](Iteration-5-AI-Corpus-Specification)
and [pre-run plan](Iteration-5-AI-Corpus-Plan) describe
selection, units and denominators.

### Execution and measured results

The evaluation used stored analysis captured on 2026-12-04 at
22:55:54–22:56:13 KST. It assesses those outputs without regenerating them.
Three fresh evaluation contexts handled 36 batches using the calibration rubric
and instructions, without human answers or earlier scores. The environment did
not expose the exact model version or decoding settings.

The initial run completed all 523 requested judgments. Each was checked for
valid IDs and scores, complete coverage, and exact article quotations. C3 was
then reassessed with corrected inputs, as explained below. The current table
uses those 71 C3 judgments and the unchanged 452 judgments for the other criteria.

![LLM classification rates and ordinal score distributions for the additional 18 events](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/assets/corpus18-semantic-quality-summary.png)

| Criterion | Rated units | Mean (1–5) | Yes or 4–5 count | Yes or 4–5 rate |
| --- | ---: | ---: | ---: | ---: |
| C1 Context matching | 71 | — | 65 | 91.5% |
| C2 Meaningful expression contrast | 71 | 3.06 | 34 | 47.9% |
| C3 Stored pair-explanation faithfulness | 71 | 3.93 | 40 | 56.3% |
| C4 Expression-tone classification | 130 | — | 105 | 80.8% |
| V1 Article-summary faithfulness | 72 | 3.76 | 42 | 58.3% |
| V2 Relative article placement | 54 | — | 47 | 87.0% |
| V3 Placement-description support | 54 | 4.44 | 50 | 92.6% |

For nominal criteria the rate is Yes/all applicable units; for scored criteria
it is 4–5/all applicable units. C4 has one Unsure; it remains in the denominator
and is not counted positive. There were zero missing model judgments. These are
**LLM-rated quality results**; human–LLM agreement is reported separately in
Section 7.

### C3 evaluation-input correction

The initial C3 input extraction omitted all 71 nonempty stored explanations
because it accepted only a category-prefixed format. Those 1-point results do
not measure explanation quality. Re-evaluating the same pairs with their stored
explanations and unchanged scoring anchors yielded **3.93/5**, with **40/71
(56.3%)** rated 4–5. The other six criteria are unchanged; original inputs and
judgments remain archived with the [source correction](Iteration-5-AI-Explanation-Specification).
This was not a physical-device display test, and no 71-case UI failure or app fix
is claimed.

### Findings and follow-up

Context matching was usually appropriate (91.5%), but fewer than half of the
pairs showed a useful expression contrast (C2: 47.9%). A pair can describe the
same action while differing only in synonymous wording: Q01-C01 compares
“소송전” with “법적 대응”. Filtering these pairs is the clearest improvement target.
The contrast rate is also lower than the calibration set's 88.9%, which is why
the additional set is reported separately rather than only as a combined score.

C3's mean of 3.93 also needs its distribution: 35 explanations scored 5, five
scored 4, and 31 scored 2–3. The average therefore does not imply consistently
strong explanations. Article summaries (V1: 58.3% rated 4–5) have a similar need
for improvement; some use generic labels instead of the article's main focus.
The [failure examples](Iteration-5-AI-Quality#representative-failures-and-repair-cases)
connect each finding to article evidence. These are repair priorities from the
evaluation, not completed fixes.

### Evidence and scope

The primary result is the additional 18-event set above. The detailed report
also retains the earlier 12 events as a separate cohort and provides a secondary
30-event summary. Its calibration ratings come from the original blind run;
the two later C1 verdict corrections in Section 7 are not applied to that table.

- [Detailed results, distributions and failure examples](Iteration-5-AI-Quality)
- [Current 523 ratings with reasons and article evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-judgments-v2.csv)
- [Current semantic results (JSON)](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-quality-report-v2.json)
- [Original 30-event input/output package](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.zip) and [inventory/hash](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.manifest.json)
- [Supplementary C3 validation](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-c3-semantic-validation-v2.json) and [superseded extraction results](Iteration-5-AI-Quality-Archived-v1)

The original package contains 814 ratings across 30 events and was replayed
offline. It excludes the 71 supplementary C3 judgments; those replace the
original C3 slots in the current table and are retained separately. The detailed
report records the input versions and reproduction procedure.

The evaluation tooling passed 33 offline tests. Live model calls remain separate
from application CI. Numerical acceptance thresholds were not finalized, so
these results identify quality levels and repair priorities without declaring
formal release acceptance.

## 9. Iteration 5 UAT, alpha testing and telemetry

### 9.1 UAT cycle 2

Cycle 2 reused the five user stories from cycle 1: expression comparison, source
traceability, feed browsing, search/category filtering, and saved articles.
Testers followed the source sheet's Given/When/Then acceptance criteria,
including normal use, boundaries, network failure and recovery. The three
completed tester tabs record Galaxy S22/S25 devices.

| Measure | Recorded result |
| --- | --- |
| Accepted / executed step executions | **113/113 (100%)** |
| Executed / planned step executions | **113/114 (99.1%)** |
| Not tested | **1**: unavailable-article detail, step 3.8 in Tester1 |
| Satisfaction | **4.91/5 across 77 recorded item ratings** |

Cycle 1 accepted 109/128 executed steps (85.2%). Cycle 2 uses a revised
38-step procedure per tester, compared with 48 steps in cycle 1, under the same
five user stories. The builds, prepared data and case mix differ, so the higher
acceptance rate is a descriptive comparison rather than a controlled improvement
measurement.
Accepted steps still carry minor usability feedback about comparison separation,
action labels, navigation context and search filters. These comments are not
silently converted into failures or claimed resolved.

[Cycle 2 source sheet](https://docs.google.com/spreadsheets/d/1BbBRFc4wzC3m7xY0IXb9M3TBZcyk4XEN1fpqdhUJ_Ko/edit?usp=drivesdk)
contains the scenarios and individual answers. The source dates include
2026-11-23 and a conflicting `2025.12.04` entry; the original cells are preserved.
The [readback](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-uat-cycle2-readback-20261204.json) records the actual rows and denominators. These are
functional acceptance results, not AI semantic-accuracy scores.

### 9.2 In-class alpha and verified follow-up

Four course participants tested FrameLESS on **2026-11-30**, completing five
scenarios each without assistance: **20/20 completed tasks**. The
[original alpha testing sheet](https://docs.google.com/spreadsheets/d/1plC3651gxnpU3YBc_uMQ7_2s5A5JSP1W2W0dU7i33dU/edit?usp=drivesdk) records SUS scores of 65.0, 77.5, 82.5 and
80.0: **76.3/100 on average (n=4)**. Task completion did not mean an absence of
usability problems.

| Feedback area | Change / verification |
| --- | --- |
| Clipped authentication actions | Increased usable button height and checked labels at normal/enlarged font sizes in both themes. |
| Tutorial persistence and guidance | Hide completed Reader guidance, retain explicit replay and align coaching with automatic selection. |
| Unclear expression interaction | Add temporary press feedback, including repeated presses and scroll cancellation. |
| Comparison context and visual consistency | Restore category/current-publisher context; remove trailing separators and align headings/search styling. |

The [11/30 regression record](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/specs/testing/alpha-feedback-ui.spec.md) reports **264 JVM tests and 18
physical-device cases passed** on a Galaxy S22, with build, lint and coverage
tasks completed. [PR #141](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/141)
links the initial implementation. Remaining manual checks are listed in that
record; this is not a claim that every alpha suggestion is closed. Analysis
usefulness, redundant contrasts and comparison readability also motivated the
separate AI evaluation in Sections 7–8.

### 9.3 Telemetry: implemented collection and beta measures

**Android telemetry is implemented** with Firebase Analytics, Crashlytics and
Performance Monitoring. Analytics records the fixed core interaction events;
Crashlytics captures crashes/ANRs and handled request failures; Performance
Monitoring records startup, HTTP requests and the `analysis_display` trace.
Firebase is enabled in configured builds; builds without the ignored
`google-services.json` use a no-op implementation.

| User goal | Recorded signals / intended measure |
| --- | --- |
| Read and compare coverage | `article_open`, `analysis_view`, `comparison_open`, `comparison_page`: comparison engagement/depth and analysis display time. |
| Check original reporting | `original_open`: source-checking use after comparison. |
| Find and save articles | `search_submit`, `search_result`, `save_toggle`: search outcomes and successful save actions. |
| Use a stable, responsive app | Crash/ANR reports, `api_error`, startup/HTTP/analysis traces: failures and latency distributions. |

The [telemetry specification](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/specs/features/telemetry.md) documents all 19 event names,
parameter/privacy rules, targets and deterministic ViewModel tests. It excludes
account details, search text, article IDs and article contents. Known coverage
limits remain: Home/News/MY share a legacy route code, and the portal category
control does not yet emit `category_select`.

The [beta plan](Beta-Testing-Plan#6-telemetry-performance-and-privacy) requires
receipt checks on the exact distributed build. Beta testing is scheduled for
December 7–11; observed usage and interview results will follow collection.

### Follow-up device verification — 2026-12-05

The installed configuration-free APK could not initialize Firebase. Rebuilding
unchanged main `e0658e5` with the team's local, git-ignored configuration resolved
that installation issue. The configured debug APK was installed on a physical
Galaxy S22 without clearing app data.

| Check | Observed result |
| --- | --- |
| Firebase initialization | Successful |
| Product events | Seven distinct events: `screen_view`, `search_submit`, `search_result`, `article_open`, `analysis_view`, `comparison_open`, `comparison_page` |
| Firebase Analytics uploads | **Five app-scoped uploads received HTTP 204 responses**, 00:09:33–00:12:04 KST |
| Related unit tests | **53 passed**, zero failures/errors/skips; APK assembly and installation succeeded |

![Physical-device event and upload evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-telemetry-live-20261205.png)

The [sanitized log extract](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-telemetry-live-20261205.txt) and [build/test evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/evidence/iteration-5-telemetry-live-20261205.json) retain timestamps,
APK hash and verification scope. The figure summarizes actual Android/GmsCore
logs; it is not a Firebase Console screenshot. App-scoped upload starts are
paired with successful responses on the same service worker. These are manual
debug events, not organic user activity or beta results. Debug logging was
turned off after collection; the configured APK remains installed.

This verifies Analytics transport acceptance. Console DebugView visibility,
all 19 event types, Crashlytics/ANR delivery, Performance dashboard traces and
the signed store build still require their separate checks. No zero-crash rate
or measured production latency is claimed. This follow-up is dated December 5
and is not represented as part of the December 4 submission snapshot.
