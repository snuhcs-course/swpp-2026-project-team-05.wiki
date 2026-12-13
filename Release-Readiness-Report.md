<html><head></head><body><h1>FrameLESS Release Readiness Report</h1>
<p><strong>Team:</strong> Team 5 · <strong>Application:</strong> FrameLESS (Android) · <strong>Report date:</strong> 2026-12-13<br>
<strong>Related documents:</strong> <a href="https://claude.ai/chat/Beta-Testing-Plan">Beta Testing Plan</a> · <a href="https://claude.ai/chat/Testing-Documentation">Testing Documentation</a> · <a href="https://claude.ai/chat/Iteration-5-AI-Quality">Iteration 5 AI Quality</a></p>
<blockquote>
<p>Conventions: <strong>Planned</strong> = a measure defined in the Beta Testing Plan (2026-11-29). <strong>Unplanned</strong> = a finding or measure that was not in the plan. Every figure links to, or names, its source. Where the plan's small-sample rule applies (fewer than five valid participants for a task), raw counts are reported instead of rates.</p>
</blockquote>
<hr>
<h2>1. Executive Summary and Release Decision</h2>

Item | Value
-- | --
Evaluated build | FrameLESS 1.0.0 (versionCode 26), signed release built at b9c77c5; main CI verified at ae2f46a (Dec 11). APK SHA-256 b1b48e61…5eedbb. <!-- TODO: confirm the versionCode actually distributed to beta testers via One Store -->
Beta period | 2026-12-07 to 2026-12-11 (closed, invitation-based, One Store)
Telemetry window | Firebase Analytics: Dec 7–13; Crashlytics and Performance: "Last 7 days" (Dec 7–13)
Testers | 19 new installs (first_open) and 21 total Analytics users; 4 completed the follow-up survey (Dec 10–13). In-class testers: [TODO] · external testers: [TODO]

</body></html># FrameLESS Release Readiness Report

**Team:** Team 5 · **Application:** FrameLESS (Android) · **Report date:** 2026-12-13  
**Related documents:** [[Beta Testing Plan](https://claude.ai/chat/Beta-Testing-Plan)](Beta-Testing-Plan) · [[Testing Documentation](https://claude.ai/chat/Testing-Documentation)](Testing-Documentation) · [[Iteration 5 AI Quality](https://claude.ai/chat/Iteration-5-AI-Quality)](Iteration-5-AI-Quality)

> Conventions: **Planned** = a measure defined in the Beta Testing Plan (2026-11-29). **Unplanned** = a finding or measure that was not in the plan. Every figure links to, or names, its source. Where the plan's small-sample rule applies (fewer than five valid participants for a task), raw counts are reported instead of rates.

---

## 1. Executive Summary and Release Decision

| Item | Value |
| --- | --- |
| Evaluated build | FrameLESS **1.0.0 (versionCode 26)**, signed release built at [`[b9c77c5](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48735772492)`](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48735772492); main CI verified at `ae2f46a` (Dec 11). APK SHA-256 `b1b48e61…5eedbb`. <!-- TODO: confirm the versionCode actually distributed to beta testers via One Store --> |
| Beta period | 2026-12-07 to 2026-12-11 (closed, invitation-based, One Store) |
| Telemetry window | Firebase Analytics: Dec 7–13; Crashlytics and Performance: "Last 7 days" (Dec 7–13) |
| Testers | **19** new installs (`first_open`) and **21** total Analytics users; **4** completed the follow-up survey (Dec 10–13). In-class testers: **[TODO]** · external testers: **[TODO]** |

**Key findings**

1. **Core comparison journey works.** All 12 users who opened an article also opened a cross-outlet comparison (216 `comparison_open` vs. 211 `article_open` events).
2. **Stable.** Crashlytics reported 100% crash-free users and sessions over Dec 7–13, with no open crash issues. Every network trace had a 100% success rate, and only one `api_error` was logged in 246 analysis views.
3. **Usability is good, with one outlier.** Mean beta SUS was **80.0** (n = 4; individual scores 57.5, 82.5, 87.5, 92.5), compared with 76.25 in alpha (n = 4). Item 7 ("most people would learn this quickly") was rated 5/5 by all four respondents.
4. **AI quality is mixed.** Context matching (91.5%) and placement (87.0%) are strong. Meaningful expression contrast is weak: only 47.9% of contrasts were rated 4–5. Beta testers independently reported the same problem as "highlights with little meaningful contrast".
5. **Process deviations from the plan.** The plan called for a single frozen 1.0.1 (versionCode 11) build. Telemetry instead shows several 1.0.0 builds (versionCodes 10 and 24–28). The planned post-task ratings and the 24-case frozen AI review are also not recorded (see §6).

### Decision: **Conditional Go**

No S1 or S2 defect is open. Stability and core-flow evidence meet the intent of O1 and O3. The release is **conditional** on three things:

- **(a)** confirming the One Store package identity and the crash/ANR reporting path;
- **(b)** adding guidance that sets reader expectations on the comparison UI for low-contrast highlights, or suppressing those highlights;
- **(c)** closing the evidence gaps for O2 (comprehension ratings) before a public launch.

These conditions follow from the small sample, the build-freeze deviation, and the AI-contrast weakness, not from an observed blocker.

---

## 2. Quantitative Telemetry Analysis

**Data sources.** Firebase Analytics event export (`Events: Event name`, Dec 7–13, all users); Firebase Crashlytics and Performance Monitoring console views ("Last 7 days", Dec 7–13), captured 2026-12-13. Event definitions follow [`[specs/features/telemetry.md](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/specs/features/telemetry.md)`](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/specs/features/telemetry.md).

### 2.1 Usage and task completion (Planned: O1, T1–T5, secondary measures)

| Measure | Definition | Result | Target | Assessment |
| --- | --- | --- | --- | --- |
| Participants / sessions | `first_open` users; `session_start` | 19 installs; 21 users; 40 sessions | ≥ 6 non-team testers | Met on installs; non-team share not separable (no user ID by design) |
| **O1 / T1** comparison journey | users with `comparison_open` ÷ users with `article_open` | **12 / 12 users**; 216 / 211 events | ≥ 80% of eligible sessions | **Met at user level.** Session-level sequence not exportable (see limitations) |
| Comparison depth | `comparison_page` ÷ `comparison_open` | 80 / 216 = **0.37** | descriptive | Most readers stay on the first compared outlet |
| **T2** source checking | `original_open` ÷ `comparison_open` | 5 / 216 = **2.3%** (3 users) | descriptive | Low; readers rarely open the original from comparison |
| **T3** search | `search_result` ÷ `search_submit` | 27 / 29 events; **4 users** | descriptive | < 5 users → raw counts only |
| **T4** save (optional) | `save_toggle` | 2 events, **1 user** | signed-in subset only | Insufficient data |
| **T5** Economy lens | `economic_card_view`; `other_outlet_open` | **1** event (1 user); 27 events (6 users) | descriptive | Insufficient data for the lens card |
| Analysis views | `analysis_view`; `analysis_toggle` | 246 (12 users); 157 (7 users) | — | Analysis is used per article |
| Errors / recovery | `api_error`; `offline_mode` | **1**; 1 | all triaged | 1 error in 246 analysis views |
| In-app problem report | `problem_report_open` | 2 (2 users) | route available | Route used (emails reviewed: **[TODO]**) |
| Onboarding (*Unplanned*) | `tutorial_intro_done`; `tutorial_replay` | 39 (17 users); 25 (5 users) | — | 5 users replayed the tutorial, consistent with beta feedback that onboarding was unclear |
| Uninstall (*Unplanned*) | `app_remove` | 12 users | — | 12 of 19 installers removed the app, most likely at the end of the beta; read as a limitation, not churn |

### 2.2 Reliability (Planned: O3)

| Signal | Result (Dec 7–13) | Criterion | Assessment |
| --- | --- | --- | --- |
| Crash-free users / sessions | **100% / 100%** | every crash triaged; no open S1 | Met |
| Open crash issues | **0** | — | Met |
| ANRs | Not separately captured | triage all ANRs | **Not evidenced** |
| Network success | Vercel API **100%** (~1K samples); Supabase **100%** (182); Kakao auth 100% (1) | failures triaged | Met |

Per the plan, we do **not** claim a 0% crash rate from this small cohort.

### 2.3 Performance (Planned: O3)

| Trace | Result | Target | Assessment |
| --- | --- | --- | --- |
| `_app_start` (cold start) | **p90 = 1.90 s** (7-day distribution; range 38 ms – 2.86 s); 36 samples | p50 < 1.5 s | **p50 not captured.** p90 is above 1.5 s; the plan's criterion is unverified |
| `analysis_display` | **p90 = 882 ms** (7-day distribution; range 13 ms – 1.01 s); versionCode 24 = 75.8% of samples | report distribution | Analysis appears in under 1 s for 90% of samples |
| HTTP: `frameless-team05-api.vercel.app` | 761 ms, ~1K samples | report | Acceptable |
| HTTP: Supabase | 896 ms, 182 samples | report | Acceptable |

App-start latency varies widely by version and day (the daily trend peaks around 3 s on Dec 10). Samples are spread across six builds, so no single build's latency is established.

### 2.4 Privacy (Planned: O4)

The Analytics export contains only fixed event names and counts. Firebase receives no account ID, email address, search text, URL, article ID or body, and no user ID is set. The Dec 13 release check confirmed that events arrived in DebugView (7 types, 18 events) ([[evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/summary.json)](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/summary.json)). **O4: met.**

### 2.5 Limitations

- **Sample size:** the per-task user counts are small, and T3–T5 fall under the small-sample rule.
- **Mixed population:** the analysis window includes Dec 12–13 team verification runs. Because no user ID is set, team activity cannot be separated from tester activity.
- **Multiple builds:** data comes from 1.0.0 versionCodes 10 and 24–28 instead of one frozen build.
- **Coverage gaps:** session-level funnels, task timing and p50 values were not exported. Home/News/MY share the legacy `feed` route, and the section control does not emit `category_select`.

---

## 3. App-specific AI Quality Evaluation

The evaluated AI feature is the stored **Expression Analysis** and its cross-outlet comparison. Readers see precomputed results, so no LLM call is made at read time.

### 3.1 Controlled evaluation (pre-beta, Dec 4)

LLM-judged evaluation of **18 unseen events** (523 judgments), using a rubric validated against human raters on 12 events. [[Full results](https://claude.ai/chat/Iteration-5-AI-Quality)](Iteration-5-AI-Quality)

| Criterion | Yes / 4–5 rate | Human–LLM agreement | Status |
| --- | ---: | ---: | --- |
| C1 Context matching | **91.5%** (65/71) | 93.7% | Strong |
| C2 Meaningful expression contrast | **47.9%** (34/71), mean 3.06 | — | **Weak** |
| C3 Pair-explanation faithfulness | 56.3% (40/71), mean 3.93 | — | Moderate |
| C4 Expression-tone classification | 80.8% (105/130) | 86.0% | Good |
| V1 Article-summary faithfulness | 58.3% (42/72), mean 3.76 | — | Moderate |
| V2 Relative article placement | 87.0% (47/54) | 91.3% | Strong |
| V3 Placement-description support | 92.6% (50/54) | — | Strong |

**Comparison with the beta plan's criteria.** The plan required a **24-case, two-reviewer frozen review** covering span grounding (24/24), provenance (24/24), neutral wording (≥ 22/24) and usefulness (≥ 19/24). **No record of that review exists** in the wiki. <!-- TODO: if completed, insert results here --> The closest substitutes are:

- **Structural checks** (schema, offsets, provenance) pass in CI.
- **C1 and V3** act as proxies for grounding and provenance.
- **C2** acts as a proxy for usefulness.

The neutral-wording criterion is not evidenced.

### 3.2 Beta-use evidence

- **Positive:** 12/12 users reached the comparison. Three of the four survey respondents named comparison as the most useful feature, specifically seeing other outlets at a glance, the short bottom-bar explanation, and moving directly to another outlet's article. One respondent with no background knowledge of a contested story said comparison helped them follow it and kept them reading longer than usual.
- **Survey source:** [[beta survey responses](https://docs.google.com/spreadsheets/d/1Qv7IFE7ZQUdfWtOcm8H6wWZxYCiQr5Xj95IY7rKm02I/edit)](https://docs.google.com/spreadsheets/d/1Qv7IFE7ZQUdfWtOcm8H6wWZxYCiQr5Xj95IY7rKm02I/edit) (n = 4). Respondents are referred to here as B1–B4; names are not reported.
- **Main failure mode:** highlights with *little meaningful contrast* (near-synonyms). This matches the weak C2 score and lowers perceived usefulness.
- **Secondary failure mode:** testers found the same-focus/different-focus grouping unclear when switching articles.
- **Bias-verdict misreading (O2):** no respondent said that the app declared an article true, false or biased. However, one respondent (B2) said the *number of highlights* helped them judge an outlet's or article's leaning. This is an **unplanned finding**: readers may use highlight density as an implicit bias signal, even though the product makes no such claim. The planned yes/no verdict question and the 1–5 clarity/usefulness ratings were not in the survey, so the O2 criterion is **not formally evaluated**.

### 3.3 Is the AI reliable enough for release?

**Yes, with a known limitation.** Matching, tone and placement are reliable enough for a reading aid that makes no truth claims. Contrast usefulness is not yet reliable. Before a public release, low-contrast pairs should be filtered (see §5, P1). The interface should also continue to frame results as source-aware reading, not as verdicts.

---

## 4. Defects, Regression Evidence, and Test Readiness

Severity follows the plan (S1 blocker – S4 minor). Sources: heuristic evaluation (HE), UAT, in-class alpha, beta Slack feedback ([[Dec 9](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796748399471839)](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796748399471839), [[Dec 11](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796974246932479)](https://swpp2026fall.slack.com/archives/C0CLYK4CLAK/p1796974246932479)), and the beta survey.

| # | Source | Issue | Sev. | Status | Link / verification |
| --- | --- | --- | --- | --- | --- |
| D1 | HE | Reader lost scroll position when analysis was switched off | S3 | Fixed | [[#165](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/165)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/165); Galaxy S22 regression |
| D2 | UAT | Current article not distinguished from other coverage | S3 | Fixed | [[#161](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/161)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/161), [[#164](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/164)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/164) |
| D3 | Alpha | Unclear tap feedback on an expression; missing comparison context | S3 | Fixed | Alpha follow-up: 18 device cases passed |
| D4 | Beta | Tutorial controls unclear; no Back | S3 | Fixed | [[#189](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/189)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/189); tutorial regression test; CI Dec 11 |
| D5 | Beta | Confusing comparison handle; no scroll cue | S4 | Fixed | [[#189](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/189)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/189); device rerun **unconfirmed** |
| D6 | Beta | Guests saw sign-in only after trying to subscribe | S3 | Fixed | [[#191](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191); physical-device check |
| D7 | Beta | Long tabs: no quick return to top | S4 | Fixed | [[#191](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191); device check |
| D8 | Beta | Weather/market tiles misaligned | S4 | Fixed | [[#191](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/191); device check |
| D9 | Release | Signed build failed in the Gradle signing guard | S2 | Fixed | [[#192](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/192)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/192); [[passing retry](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48728218514)](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48728218514) |
| D10 | Beta survey / AI eval | Highlights with little meaningful contrast | S3 | **Deferred** | C2 = 47.9%; see §5 P1 |
| D11 | Beta survey | Same/different-focus grouping unclear: a fact-focused article still showed same/different-focus peers, and switching articles reclassified an outlet (B2) | S3 | **Unresolved** | — |
| D12 | Beta survey | Publisher logos in "이 기사의 시각" hard to match to the current article and to other outlets (B3; tester suggested showing the logo in the header) | S3 | **Unresolved** | — |
| D13 | Beta Slack | Analysis controls hard to discover; no text-size option | S4 | **Deferred** | — |
| D14 | Beta Slack | Scroll issue reported | — | **Needs repro** | No reproducible screen or gesture sequence yet |
| D15 | Telemetry | One `api_error` during beta | S4 | Triaged | Single event; location/code **[TODO]** |

**Release blockers:** none open (no S1; the one S2, D9, is fixed).

**Regression evidence.** On Dec 13, the installed APK was pulled from a Galaxy S22 and matched the signed v26 distributable by SHA-256. A smoke test then passed covering Home/feed, Reader and analysis, comparison, related-article return, and search, with no crash or ANR ([[evidence](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/summary.json)](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/release-verification-20261213/summary.json)).

**Automated tests (Dec 11, `ae2f46a`, [[CI run](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48755638114)](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/48755638114)):**
- Django: 570 passed, 15 skipped.
- PostgreSQL: 79 passed.
- Web: 51 passed.
- Android JVM: 304 passed.
- All six coverage gates passed. Line coverage ranged from 81.1% to 97.0%. Compose UI coverage is 37.4% and has no gate.
- Details: [[Testing Documentation](https://claude.ai/chat/Testing-Documentation#automated-verification)](Testing-Documentation#automated-verification). AI module evaluation: [[Iteration 5 AI Quality](https://claude.ai/chat/Iteration-5-AI-Quality)](Iteration-5-AI-Quality).

**Open verification gaps:**
- One Store package identity is not verified.
- Delivery of a forced crash or ANR to Crashlytics is not verified.
- No full device matrix was run on a lower-cost device.

---

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness by area

| Area | Readiness | Main residual risk |
| --- | --- | --- |
| Core functionality | **High** | Few users exercised T3–T5 |
| Stability | **High (provisional)** | ANR/crash reporting path not verified; small cohort |
| Performance | **Medium** | App-start p90 is 1.90 s; p50 target unverified; high variance |
| Usability | **Medium–High** | SUS mean 80.0 but range 57.5–92.5 (n = 4); onboarding, grouping and publisher identification |
| AI quality | **Medium** | Weak contrast usefulness (C2); planned 24-case review missing |
| Privacy / security | **High** | No personal data in telemetry |
| Deployment | **Medium** | Multiple builds in the field; store package identity unverified |

### 5.2 Prioritized plan toward a public release (hypothetical)

| Priority | Action | Why this priority | Verification of completion |
| --- | --- | --- | --- |
| **P0** | Freeze one release build. Verify the One Store package hash. Run the debug forced-crash and ANR delivery test. | Every other measurement depends on knowing which build is in the field and that failures get reported | Store APK SHA-256 equals the signed artifact; a test crash and an ANR appear in Crashlytics |
| **P1** | Filter or demote low-contrast expression pairs (near-synonyms), using a contrast score threshold | Weakest AI criterion and the top beta complaint; it determines whether the core feature is useful | C2 rate 4–5 ≥ 70% on a fresh frozen set; the planned 24-case two-reviewer review passes all thresholds |
| **P1** | Run the planned neutral-wording review and add the O2 post-task questions | Misreading results as bias verdicts is the main reputational risk for a news app, and one beta respondent already read highlight density as a leaning signal | ≥ 22/24 neutral wording; ≥ 80% rate clarity and usefulness 4/5 or higher; zero verdict misreadings in n ≥ 10 |
| **P2** | Reduce cold-start time (defer initialization; prefetch the feed) | p90 1.90 s exceeds the target band on mid-range devices | `_app_start` p50 < 1.5 s and p90 < 2.5 s over 7 days on a single build |
| **P2** | Clarify grouping labels and the current-publisher marker; improve analysis-control discoverability | Recurring usability feedback (D11–D13) | Moderated test (n ≥ 5): unaided task success ≥ 80%; SUS ≥ 80 |
| **P3** | Increase source checking (make View Original more prominent) | Low `original_open` rate (2.3%) weakens the source-aware reading goal | `original_open` ÷ `comparison_open` ≥ 10% in the next beta |
| **P3** | Add session-level funnel and timing exports (GA4 Explorations / BigQuery); add `category_select` | Closes the telemetry gaps listed in §2.5 | Funnel and task-time tables can be produced for every planned task |
| **P3** | Run a larger beta (≥ 20 external testers, including a low-cost device) | The current sample cannot support rate-based claims | All O1–O4 criteria evaluated with percentages, without the small-sample rule |

---

## 6. Deviations from the Beta Testing Plan

| Planned | Actual | Effect on conclusions |
| --- | --- | --- |
| Single frozen 1.0.1 (versionCode 11) build | 1.0.0 builds with versionCodes 10 and 24–28 in telemetry | Results describe the 1.0.0 line, not one build |
| Post-task form (clarity, usefulness, verdict question) | Survey contained SUS, usage frequency and two open questions (n = 4); no clarity/usefulness ratings or verdict question | O2 evaluated qualitatively only |
| 24-case frozen two-reviewer AI review | Not recorded; the Dec 4 LLM-judged corpus evaluation is used instead | AI release criteria are approximated |
| Task timing per task | Not exported | Timing criteria unreported |
| Debug forced-crash check | Not run | Crash-reporting path unverified |