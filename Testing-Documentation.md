# FrameLESS Testing Documentation — Iteration 2

**Updated:** 22 October 2026 (KST)

**Latest CI revision reviewed:** [07586b0](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/07586b0f4a78ef08580379666e2abed60743c80d)

## Document Revision History

| Version | Date | Key changes |
| --- | --- | --- |
| 1.0 | 2026-10-22 | Initial Iteration 2 page covering test responsibility and schedule, the unit and integration test plan and results, and testing activities planned for later iterations. |

FrameLESS helps readers compare extracted text from articles about the same event. Testing focuses on the analysis API and response contract, the multi-stage retrieval and comparison pipeline, and the Android reader. Automated tests check deterministic behavior and failure handling. They do not establish that an AI-generated comparison is journalistically correct.

## 1. Test Responsibility & Schedule (Iteration 2)

### 1.1 Responsibilities and schedule

| When | Responsible role | Action |
| --- | --- | --- |
| Each feature pull request | Contributor | Add or update regression tests and run focused checks. |
| Pull-request review | Reviewer | Check that assertions reflect intended behavior and review relevant CI evidence. |
| Before Iteration 2 close | Release integrator | Run the full workflow on the final revision and record the commit, results, and remaining gaps. |
| Final demo walkthrough | App/backend owners | Record the tested app and backend revisions, date, observed behavior, and limitations. |

Names are omitted because individual test owners were not confirmed in the available team record.

### 1.2 Test quality and result reporting

Tests are kept when they protect a requirement, contract, failure mode, or fixed regression. Overlapping cases should be consolidated only when they assert the same behavior at the same boundary. Coverage shows which production lines ran; it does not measure semantic accuracy or user value. Automated results and live integration observations are reported separately.

## 2. Unit & Integration Testing (Iteration 2)

### 2.1 Plan

#### Scope and test types

| Test activity | What it checks | Main test areas |
| --- | --- | --- |
| Backend automated tests | URL and request validation, API responses, article extraction, search and model-client boundaries, comparison selection, evidence alignment, and recovery from timeouts or partial failures. External services are replaced by controlled responses for repeatable runs. | `tests/test_api.py`, `tests/test_model_client.py`, `tests/test_v2_*.py`, and `tests/test_reader_analysis.py` |
| Coverage-gate tests | Whether the coverage checker rejects incomplete reports and enforces configured thresholds. | `ci/test_check_coverage.py` |
| Android host tests | JSON parsing, response/span validation, comparison grouping, evidence provenance, status presentation, and ViewModel loading, retry, cancellation, and stale-result behavior. JUnit 4 and Robolectric run these on the JVM. | `android/app/src/test/` |
| Cross-language contract test | Whether Android can parse a representative response produced by the backend adapter. | Python adapter fixture and `V2AdapterGoldenTest.kt` |
| Manual integration smoke | Whether a real API response can reach the Android reader and support its core passage-navigation interactions. | One dated production-backed emulator walkthrough, reported in Results; this is not a substitute for automated coverage or AI evaluation. |

The current source contains 314 Django test cases, 4 coverage-gate tests, and 56 Android `@Test` methods. These counts describe individual scenarios, not distinct features or proof of quality. Different tests may cover separate boundaries in the same flow, such as API input validation, pipeline validation, and network egress. The review did not identify a clear duplicate that could safely be removed.

#### Environment and repeatable commands

GitHub Actions runs on Ubuntu 24.04 for pull requests to `main` and pushes to `main`. The backend job uses Python 3.12 and coverage.py 7.16.2. The Android job uses Temurin JDK 21, Android SDK platform 37, and the repository Gradle wrapper. Offline unit and contract tests do not need live model or search credentials.

Run the backend checks from the repository root:

```sh
python -m pip install -r requirements.txt 'coverage==7.16.2'
python manage.py check
python -m unittest discover -s ci -p 'test_*.py'
python -m coverage run --branch --source=server manage.py test --verbosity 1
python -m coverage json -o coverage.json
python ci/check_coverage.py python coverage.json
```

Run the Android host tests, lint, and debug build from `android/`, then check coverage from the repository root:

```sh
./gradlew :app:jacocoDebugUnitTestReport :app:lintDebug :app:assembleDebug --no-daemon
cd ..
python ci/check_coverage.py android \
  android/app/build/reports/jacoco/jacocoDebugUnitTestReport/jacocoDebugUnitTestReport.xml
```

#### Coverage goals

| Production code group | CI line-coverage goal |
| --- | ---: |
| Django endpoint + v2 adapter | ≥85% |
| v2 analysis package | ≥65% |
| Reader analysis + response contract | ≥65% |
| Android data | ≥80% |
| Android presentation state | ≥85% |
| Android ViewModel | ≥60% |
| Android Compose views and theme | Tracked; no CI threshold yet |

Coverage is measured against production lines in the named groups. It does not measure semantic accuracy, user experience, or the usefulness of every test. Compose screens are not driven by device tests in the current workflow.

### 2.2 Results

#### 2.2.1 Latest GitHub Actions run

[Verify run #145](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/39573353749) checked commit `07586b0` on 21 October 2026. The Django job and Android job did not both pass.

| Check | Result | Evidence |
| --- | --- | --- |
| Django configuration check | Pass | `python manage.py check` reported no issues. |
| Coverage-gate regression tests | **4 passed** | `python -m unittest discover -s ci -p 'test_*.py'` completed successfully. |
| Django test suite | **314 passed, 0 failed** in 34.3 seconds | `python -m coverage run --branch --source=server manage.py test --verbosity 1` completed with `OK`. |
| Backend coverage gate | **Fail** | `python ci/check_coverage.py python coverage.json`; endpoint + adapter group is below its configured goal. |
| Android host tests, lint, and APK build | **Not completed** | Kotlin compilation stopped in `AnalysisViewModelTest.kt` before unit tests ran. |

Backend line coverage from that run:

| Production code group | Covered lines | Goal | Result |
| --- | ---: | ---: | --- |
| Django endpoint + v2 adapter | 376/476 (79.0%) | ≥85% | **Below goal** |
| v2 analysis package | 3,275/3,968 (82.5%) | ≥65% | Pass |
| Reader analysis + response contract | 581/635 (91.5%) | ≥65% | Pass |

The backend job failed only at the coverage threshold after all 314 Django tests passed. The endpoint/adapter group is the remaining backend coverage gap; this is not a failing assertion in those tests.

The Android job failed while compiling `AnalysisViewModelTest.kt`. Its trailing-lambda constructor calls no longer match the current `AnalysisViewModel` constructor after repository/history support was added. The compiler reported argument-type mismatches (`AnalysisRepository` expected) and suspend calls outside a coroutine. This is a test setup/API mismatch; it does not show that the ViewModel behavior tests failed. Because compilation stopped first, this run produced no Android test count or JaCoCo result, and it does not confirm lint or APK build success. The 56 declared Android tests must not be reported as passing.

#### 2.2.2 Manual integration observation

On 19 October 2026, an Android debug APK (`c744cb3`) received a real response from the deployed backend (`53a5118`) for one public news article. The app showed a partial-result warning. Tapping a highlighted source passage opened the related-article sheet; swiping changed between two related articles, and expanding the sheet exposed article text for scrolling. The response arrived about 239 seconds after the first captured loading screen; the exact request-start time was not recorded.

This was an older app/backend pair, not commit `07586b0`. The debug emulator used `adb reverse` and a local TLS bridge because it did not trust the host's HTTPS inspection certificate. The observation confirms those interactions for one response only. It did not show A–G or I1 markers, establish comparison accuracy, verify release-build HTTPS, or meet the 120-second response target.

#### 2.2.3 Gaps and next steps

1. Correct the Android test construction to use the current injected `analyzeArticle` parameter, then rerun Android tests, coverage, lint, and the APK build in GitHub Actions. Record the new run before claiming Android results.
2. Add behavior-focused tests for uncovered Django endpoint and adapter lines where the behavior is required. Do not add cases solely to increase the count or remove tests solely to lower it.
3. Repeat the live reader walkthrough on the final app and backend revisions. Record partial-result behavior and any failures; keep this observation separate from deterministic CI results.
4. Iteration 2 tests do not provide a human-labeled measure of same-event selection, A–G quality, or I1 accuracy. Plan a source-backed review set and explicit evaluation criteria for a later iteration.

## 3. AI Module Testing (Iteration 3)

### 3.1 Plan

To be completed in Iteration 3. The evaluation plan will define a source-backed review set and criteria for same-event selection, A–G quality, and I1 accuracy.

### 3.2 Results

To be recorded after the evaluation plan is run. Current automated tests check deterministic pipeline behavior and failure handling, not the semantic accuracy of generated comparisons.

## 4. Acceptance Testing (Iterations 3 and 4)

### 4.1 Plan (Iteration 3)

To be defined against the core reader workflows and project requirements in Iteration 3.

### 4.2 Results (Iteration 4)

To be recorded after acceptance testing is performed.

## 5. Alpha & Beta Testing (Iteration 5)

### 5.1 Plan

To be defined when the project is ready for alpha and beta testing in Iteration 5.

### 5.2 Results

To be recorded after those testing activities are completed.
