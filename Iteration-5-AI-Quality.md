# Iteration 5 stored-output semantic quality evaluation

Assessment revision: **v2 — C3 stored-text source correction**. The superseded input-extraction results are preserved in [v1](Iteration-5-AI-Quality-Archived-v1).

[Primary results](#primary-results-additional-18-events) · [Explanation-display finding](#c3-evaluation-input-correction) · [Failure cases](#representative-failures-and-repair-cases) · [Reproduction](#reproduction-and-documentation)

## Purpose and frozen scope

Assess the app’s stored reader-facing analysis using the same seven-criterion rubric as the human calibration study. This is the product-quality evaluation stage; it is separate from human–LLM agreement validation.

The primary additional set contains **18 recent unused events**, six per category, with **72 primary articles plus 22 required context articles (94 texts actually supplied to the judge)**. It has 71 actual expression comparisons, 130 distinct displayed tone expressions, 72 summaries and 54 relative placements/descriptions: **273 case units and 523 criterion judgments**.

The newest eligible public stories were selected within each category, excluding the 12 calibration story IDs before grading. Selection used deterministic ID ties, stable-seed card targets and at most four comparison pairs per event. Q17 has three actual comparisons and was retained. No article or story overlaps the calibration set. A further ten context candidates were captured but not used by the selected comparisons; all 104 captured texts remain preserved. Capture window: 2026-12-04 22:55:54–22:56:13 KST. Publication recency is relative to the available database; capture time is not model generation time.

## Rubric and execution

C1 contextual matching, C4 expression-tone appropriateness and V2 relative placement use Yes/No/Unsure. C2 useful contrast, C3 pair explanation, V1 own-article summary and V3 placement description use criterion-specific anchored 1–5/Unsure. The exact rubric is human-review-tone-v3. A score of 3 differs from Unsure. Missing required generated text receives the rubric’s missing-output treatment.

The initial run used three fresh-context evaluator instances with the same inherited model configuration and 36 event-bounded batches. Exact model version/decoding parameters were not exposed. No human answers or earlier evaluation results were supplied. All 523 ratings have reasons and exact case-permitted article quotes; IDs, hashes, domains, metadata and quote matches were validated. Raw outputs are preserved. The evaluation read stored analysis without changing production data.

## Primary results: additional 18 events

![Classification rates and ordinal score distributions](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/assets/corpus18-semantic-quality-summary.png)

| Criterion | Applicable / rated | Mean (1–5) | Yes or 4–5 count | Yes or 4–5 rate | Unsure / missing |
| --- | ---: | ---: | ---: | ---: | ---: |
| C1 Context matching | 71 / 71 | — | 65 | 91.5% | 0 / 0 |
| C2 Meaningful expression contrast | 71 / 71 | 3.06 | 34 | 47.9% | 0 / 0 |
| C3 Stored pair-explanation faithfulness | 71 / 71 | 3.93 | 40 | 56.3% | 0 / 0 |
| C4 Expression-tone classification | 130 / 130 | — | 105 | 80.8% | 1 / 0 |
| V1 Article-summary faithfulness | 72 / 72 | 3.76 | 42 | 58.3% | 0 / 0 |
| V2 Relative article placement | 54 / 54 | — | 47 | 87.0% | 0 / 0 |
| V3 Placement-description support | 54 / 54 | 4.44 | 50 | 92.6% | 0 / 0 |

For C1/C4/V2 the rate is the fraction rated Yes. For C2/C3/V1/V3 it is the fraction rated 4–5. Every rate uses all frozen applicable units as its denominator, including any unresolved/missing judgment as not a demonstrated positive. Means use actual numeric ratings, with numeric and unresolved counts retained in JSON. These are LLM-rated output-quality results, not independently established human accuracy.

## C3 evaluation-input correction

The initial extractor accepted only category-prefixed explanations and omitted
71 nonempty stored summaries. Its all-1 C3 result is not a measure of prose
quality. A separate evaluation of the same pairs using the stored explanations
and unchanged C3 anchors yielded **3.93/5**, with **40/71 (56.3%)** rated 4–5.
The other six criteria are unchanged. Original inputs and results remain
archived; the corrected C3 source profile is `C3-stored-text-v1`.
This is an evaluation-source correction, not a verified 71-case device display
failure or an app fix.

## Secondary descriptive results: all 30 events

The earlier 12-event calibration inputs and original blind-run outputs remain separate. The two later C1 verdict edits in the human-comparison document are not applied to this quality table. Combining their 291 LLM judgments with the additional 523 gives **30 events, 119 primary articles, 40 required context articles, 159 article texts actually supplied to the judge (169 captured texts including ten unused context candidates), 422 case units and 814 criterion judgments**. For the original six criteria the rubric/instruction hashes match across cohorts. C3 combines 36 earlier cases where the actual explanation was supplied with the 71 new stored-text cases under the unchanged anchors; its separate source-profile hashes are recorded. Cohorts and original run versions remain identifiable.

| Criterion | Applicable / rated | Mean (1–5) | Yes or 4–5 count | Yes or 4–5 rate | Unsure / missing |
| --- | ---: | ---: | ---: | ---: | ---: |
| C1 Context matching | 107 / 107 | — | 96 | 89.7% | 0 / 0 |
| C2 Meaningful expression contrast | 107 / 107 | 3.50 | 66 | 61.7% | 0 / 0 |
| C3 Stored pair-explanation faithfulness | 107 / 107 | 4.07 | 70 | 65.4% | 0 / 0 |
| C4 Expression-tone classification | 196 / 196 | — | 164 | 83.7% | 1 / 0 |
| V1 Article-summary faithfulness | 119 / 119 | 3.85 | 78 | 65.5% | 0 / 0 |
| V2 Relative article placement | 89 / 89 | — | 78 | 87.6% | 0 / 0 |
| V3 Placement-description support | 89 / 89 | 4.47 | 81 | 91.0% | 0 / 0 |

## Representative failures and repair cases

The [rating CSV](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-judgments-v2.csv) includes all No and 1–3 ratings, their reasons and article evidence. The examples below use the lowest rating, then case ID, within each criterion. Explanations are translated into English; Korean source quotations are retained.

### C1 Context matching

**Q07-C02 — No** (SOCIETY)

The pair connects a specific exam-schedule change with a broader assessment of staffing and inspection burdens. The target article does not describe that schedule change.

- Q07-A4: “시험실마다 감독관 2명을 배치하고 금속탐지기로 전체 학생을 검사해야 해 학교 현장에 부담이 커졌단 관측이 나온다.”

**Q14-C01 — No** (ECONOMY)

The passages concern different industries and scopes: expectations of lifting content restrictions versus retailers’ mixed expectations and diplomatic concerns.

- Q14-A4: “국내 유통업계의 중국 시장 진출 여건이 개선될 것이란 기대가 나온다.”

### C2 Meaningful expression contrast

**Q01-C01 — 1** (POLITICS)

“Legal battle” and “legal action” describe the same action here, with little meaningful difference in framing.

- Q01-A5: “법적 대응 예고”

**Q03-C01 — 1** (POLITICS)

Both expressions report the same decision to designate a commemorative day; they do not establish a meaningful difference in attitude.

- Q03-A0: “지정해 기념하기로 했다”

### C3 Stored pair-explanation faithfulness

**Q06-C04 — 2**

Stored explanation: 같은 내용을 전하면서 주장·시인·의혹처럼 전하는 방식이 다릅니다.

The difference concerns how definite the next procedural step is: proposing an agenda item versus announcing an intention to proceed. The explanation instead invokes assertion, admission and suspicion without support.

- Q06-A2: “개명 절차 돌입 여부를 결정하는 안건을 상정하겠다”
- Q06-A5: “당명 개정 절차에 돌입하겠다는 입장을 밝혔다.”

**Q12-C01 — 2**

Stored explanation: 뉴시스 «관련성이 없는 별개 문항이다» / TV조선 «구조여서 혼란이 컸던 것으로 알려졌다». 확신과 출처를 나타내는 말에서 뉴시스 쪽이 더 단정적으로 씁니다.

The passages make conflicting claims about whether the exam subquestions depend on one another. Describing this only as a difference in certainty or attribution overlooks the substantive contradiction.

- Q12-A2: “첫 번째 소문항의 풀이 결과를 바탕으로 후속 소문항을 풀어야 하는 구조여서 혼란이 컸던 것으로 알려졌다.”
- Q12-A4: “대문항 2번의 각 소문항은 풀이 과정에 관련성이 없는 별개 문항이다.”

### C4 Expression-tone classification

**Q02-T01 — No** (POLITICS)

The highlighted expression conveys criticism of the nomination, making NEG more appropriate than FACT.

- Q02-A2: “국민의힘은 특히 강금실 국정원장 후보자 지명을 문제 삼았습니다.”

**Q02-T02 — No** (POLITICS)

The selected span includes the derogatory label “scarecrow cabinet”, giving it a clear critical tone.

- Q02-A0: “‘허수아비 내각’이라고 규정했다”

### V1 Article-summary faithfulness

**Q03-V01 — 1** (POLITICS)

The output identifies another publisher but does not summarize this article’s own focus.

- Q03-A1: “빛의 위원회 내년 예산 79억”

**Q03-V02 — 1** (POLITICS)

The output is generic guidance rather than a summary of the article’s perspective.

- Q03-A2: “정권 자화자찬 굿판에 혈세 탕진”

### V2 Relative article placement

**Q03-V02 — No** (POLITICS)

The article centers on criticism of the designation itself, making its neutral placement inappropriate relative to the source article’s support for the commemoration.

- Q03-A2: “국민주권을 짓밟는 정권이 국민주권을 기념하겠다는 것인가”

**Q04-V01 — No** (POLITICS)

The source article also foregrounds the mayor’s objections and proposals before the prime minister’s response, so an opposing-focus placement has weak support.

- Q04-A0: “오 시장은 유감을 표하며 직접 발언하려 했던 내용을 공개했습니다.”

### V3 Placement-description support

**Q16-V03 — 2** (ECONOMY)

Reporting the city’s claimed benefits and support measures does not by itself establish the article’s endorsement.

- Q16-A3: “명노준 서울시 주택실장은 “이번 심의에서 사업성 보정계수를 적용해 모아주택의 사업 추진 여건을 개선하고 도로·보행환경과 주민 편의시설 개선계획도 마련했다”며”

**Q03-V02 — 3** (POLITICS)

The article has a different focus, but the description misses its central criticism of the designation.

- Q03-A2: “국민적 공감대도 없이 밀어붙이는 사업”

## Reproduction and documentation

Frozen packet: `session-f7143723a6dd009f02ea`.
Rubric SHA-256: `0c6e01dc2fbcbeda6b6037b8b1ff2e5be13df169741fae48ef746c398d279d53`.
Instruction SHA-256: `662fa090cf8f9ac1d3be627f2a35032e8d06c6f5164c1a289139f0178690d95d`.

The frozen package retains selected event IDs, complete article/analysis inputs, packet/case hashes, rubric, exact instructions, raw responses, CSV/JSON tables, captured source-tool versions and the aggregation script. From an extracted package, run `python3 reproducibility/aggregate_quality.py PATH_TO_PACKAGE` into a new results directory (move the existing results aside first); this invokes no model or network. Validation remains separate from deterministic application CI.

The [human–LLM validation report](Iteration-5-AI-Validation) explains how agreement supports the additional review and where ordinal scores need caution. Numerical acceptance thresholds remain proposals.

Frozen reproducible inputs and outputs: [30-event package](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.zip), [SHA-256 and inventory](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.manifest.json). This original package contains the v1 inputs and 814 original ratings. The supplementary C3 run is recorded separately below; it is not included in that ZIP.

## Source-revision evidence

The seven-criterion semantic view still contains 523 additional-set judgments (814 including calibration). An additional 71 stored-text C3 judgments were performed, so 885 raw judgments are preserved when the original input-extraction baseline is included. C3 input packet: `session-5e94ca8bc5f55bd924af`. Source-profile spec: [stored explanation assessment](Iteration-5-AI-Explanation-Specification). [Semantic report JSON](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-quality-report-v2.json), [all semantic-view judgments](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-semantic-judgments-v2.csv), and [supplemental C3 validation/provenance](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/corpus18-c3-semantic-validation-v2.json) retain per-criterion source versions.
