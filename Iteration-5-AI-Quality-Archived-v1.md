> Superseded draft: the C3 extraction omitted nonempty stored explanations. Its display-failure interpretation was not verified on a device. Use the [corrected semantic results](Iteration-5-AI-Quality); the original results below are retained for audit.

# Iteration 5 additional-corpus LLM quality evaluation

Completed aggregation: 2026-12-04T23:08:34.561579+09:00

[Primary results](#primary-results-additional-18-events) · [Explanation-display finding](#explanation-availability-finding-c3) · [Failure cases](#representative-failures-and-repair-cases) · [Reproduction](#reproduction-and-documentation)

## Purpose and frozen scope

Assess the app’s stored reader-facing analysis using the same seven-criterion rubric as the human calibration study. This is the product-quality evaluation stage; it is separate from human–LLM agreement validation.

The primary additional set contains **18 recent unused events**, six per category, with **72 primary articles plus 22 required context articles (94 texts actually supplied to the judge)**. It has 71 actual expression comparisons, 130 distinct displayed tone expressions, 72 summaries and 54 relative placements/descriptions: **273 case units and 523 criterion judgments**.

Select the newest eligible public story IDs within each category, excluding all 12 calibration story IDs before inspecting semantic ratings. Preserve ID tie rules, stable-seed card-target selection and the maximum-four-pair selection. Q17 has three actual comparisons and was retained. No article or story overlaps the calibration set. A further ten context candidates were captured but not used by the selected comparisons; all 104 captured texts remain preserved. Capture window: 2026-12-04 22:55:54–22:56:13 KST. Publication recency is relative to the available database; capture time is not model generation time.

## Rubric and execution

C1 contextual matching, C4 expression-tone appropriateness and V2 relative placement use Yes/No/Unsure. C2 useful contrast, C3 pair explanation, V1 own-article summary and V3 placement description use criterion-specific anchored 1–5/Unsure. The exact rubric is human-review-tone-v3. A score of 3 differs from Unsure. Missing required generated text receives the rubric’s missing-output treatment.

The user-authorized run used three fresh-context evaluator instances with the same inherited model configuration and 36 event-bounded batches. Exact model version/decoding parameters were not exposed. No human answers or earlier evaluation results were supplied. All 523 ratings have reasons and exact case-permitted article quotes; IDs, hashes, domains, metadata and quote matches were validated. Raw outputs are preserved. No model API or production-data mutation was used.

## Primary results: additional 18 events

![Classification rates and ordinal score distributions](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/assets/corpus18-quality-summary.png)

| Criterion | Applicable / rated | Mean (1–5) | Yes or 4–5 count | Yes or 4–5 rate | Unsure / missing |
| --- | ---: | ---: | ---: | ---: | ---: |
| C1 Context matching | 71 / 71 | — | 65 | 91.5% | 0 / 0 |
| C2 Meaningful expression contrast | 71 / 71 | 3.06 | 34 | 47.9% | 0 / 0 |
| C3 Pair-explanation support | 71 / 71 | 1.00 | 0 | 0.0% | 0 / 0 |
| C4 Expression-tone classification | 130 / 130 | — | 105 | 80.8% | 1 / 0 |
| V1 Article-summary faithfulness | 72 / 72 | 3.76 | 42 | 58.3% | 0 / 0 |
| V2 Relative article placement | 54 / 54 | — | 47 | 87.0% | 0 / 0 |
| V3 Placement-description support | 54 / 54 | 4.44 | 50 | 92.6% | 0 / 0 |

For C1/C4/V2 the rate is the fraction rated Yes. For C2/C3/V1/V3 it is the fraction rated 4–5. Every rate uses all frozen applicable units as its denominator, including any unresolved/missing judgment as not a demonstrated positive. Means use actual numeric ratings, with numeric and unresolved counts retained in JSON. These are LLM-rated output-quality results, not independently established human accuracy.

## Explanation availability finding (C3)

All 71 additional pairs have nonempty stored explanations, but all 71 fail the current Android category-prefix display contract and therefore have NOT_RENDERED status. The prepared reader-facing explanation is absent; under the unchanged rubric this receives 1. This is an API/UI formatting-compatibility finding, not evidence that all stored explanation prose is semantically wrong. Semantic correctness of those hidden raw explanations was not evaluated. Main e0658e5 confirms the prefix parser and its conditional rendering; no app or database change was made during evaluation.

## Secondary descriptive results: all 30 events

The earlier 12-event calibration inputs and outputs remain separately identifiable. Combining their 291 LLM judgments with the additional 523 gives **30 events, 119 primary articles, 40 required context articles, 159 article texts actually supplied to the judge (169 captured texts including ten unused context candidates), 422 case units and 814 criterion judgments**. The rubric/instruction hashes match; cohorts are not silently relabeled.

| Criterion | Applicable / rated | Mean (1–5) | Yes or 4–5 count | Yes or 4–5 rate | Unsure / missing |
| --- | ---: | ---: | ---: | ---: | ---: |
| C1 Context matching | 107 / 107 | — | 96 | 89.7% | 0 / 0 |
| C2 Meaningful expression contrast | 107 / 107 | 3.50 | 66 | 61.7% | 0 / 0 |
| C3 Pair-explanation support | 107 / 107 | 2.12 | 30 | 28.0% | 0 / 0 |
| C4 Expression-tone classification | 196 / 196 | — | 164 | 83.7% | 1 / 0 |
| V1 Article-summary faithfulness | 119 / 119 | 3.85 | 78 | 65.5% | 0 / 0 |
| V2 Relative article placement | 89 / 89 | — | 78 | 87.6% | 0 / 0 |
| V3 Placement-description support | 89 / 89 | 4.47 | 81 | 91.0% | 0 / 0 |

## Representative failures and repair cases

All No and numeric 1–3 judgments are preserved in the failure CSV. Examples below follow the predeclared lowest-score then case-ID rule. They are actual outputs and are not invented or selected to inflate a success rate.

### C1 Context matching

**Q07-C02 — 아니오** (SOCIETY)

일정 변경이라는 구체적 조치와 인력·검사 부담이라는 포괄 평가를 같은 행위처럼 비교한다. 대상 기사는 해당 일정 변경을 다루지 않는다.

- Q07-A4: “시험실마다 감독관 2명을 배치하고 금속탐지기로 전체 학생을 검사해야 해 학교 현장에 부담이 커졌단 관측이 나온다.”

**Q14-C01 — 아니오** (ECONOMY)

콘텐츠업계의 한한령 기대와 유통업계의 외교 위험에 대한 복합 심리는 대상 업종과 쟁점 범위가 다르다.

- Q14-A4: “국내 유통업계의 중국 시장 진출 여건이 개선될 것이란 기대가 나온다.”

### C2 Meaningful expression contrast

**Q01-C01 — 1** (POLITICS)

소송전과 법적 대응은 이 문맥에서 같은 행동이며 실질적 표현 차이가 거의 없다.

- Q01-A5: “법적 대응 예고”

**Q03-C01 — 1** (POLITICS)

확정과 기념 결정 모두 같은 의결을 전해 실질적 태도 차이가 없다.

- Q03-A0: “지정해 기념하기로 했다”

### C3 Pair-explanation support

**Q01-C01 — 1** (POLITICS)

짝별 설명 누락이다.

- Q01-A1: “소송전을 예고했다.”

**Q01-C02 — 1** (POLITICS)

짝별 설명이 없다.

- Q01-A5: “바로 그자가 국민의힘의 배신자”

### C4 Expression-tone classification

**Q02-T01 — 아니오** (POLITICS)

문제 삼았다는 표현은 지명을 부정적으로 평가하는 비판을 전하므로 단순 사실 어조보다 NEG가 맞다.

- Q02-A2: “국민의힘은 특히 강금실 국정원장 후보자 지명을 문제 삼았습니다.”

**Q02-T02 — 아니오** (POLITICS)

허수아비라는 비하적 명명이 선택 범위에 포함되어 비판 어조가 뚜렷하다.

- Q02-A0: “‘허수아비 내각’이라고 규정했다”

### V1 Article-summary faithfulness

**Q03-V01 — 1** (POLITICS)

다른 언론사라는 안내만 있고 해당 기사의 자체 시각 요약이 없다.

- Q03-A1: “빛의 위원회 내년 예산 79억”

**Q03-V02 — 1** (POLITICS)

기사 자체의 시각을 요약하지 않은 일반 안내 문구다.

- Q03-A2: “정권 자화자찬 굿판에 혈세 탕진”

### V2 Relative article placement

**Q03-V02 — 아니오** (POLITICS)

정부의 기념일 옹호와 달리 지정 자체를 정면 비판하는 발언이 중심이어서 중립 배치는 부적절하다.

- Q03-A2: “국민주권을 짓밟는 정권이 국민주권을 기념하겠다는 것인가”

**Q04-V01 — 아니오** (POLITICS)

기준 기사 역시 오 시장의 유감과 건의를 크게 전하고 총리 반응을 뒤에 놓아 반대 초점으로 묶을 근거가 약하다.

- Q04-A0: “오 시장은 유감을 표하며 직접 발언하려 했던 내용을 공개했습니다.”

### V3 Placement-description support

**Q16-V03 — 2** (ECONOMY)

서울시의 추진 효과와 지원 방침 보도를 기사 자신의 옹호로 단정할 근거가 부족하다.

- Q16-A3: “명노준 서울시 주택실장은 “이번 심의에서 사업성 보정계수를 적용해 모아주택의 사업 추진 여건을 개선하고 도로·보행환경과 주민 편의시설 개선계획도 마련했다”며”

**Q03-V02 — 3** (POLITICS)

다른 초점이라는 말은 성립하지만 기사 핵심인 지정 비판을 담지 못한다.

- Q03-A2: “국민적 공감대도 없이 밀어붙이는 사업”

## Reproduction and documentation

Frozen packet: `session-f7143723a6dd009f02ea`.
Rubric SHA-256: `0c6e01dc2fbcbeda6b6037b8b1ff2e5be13df169741fae48ef746c398d279d53`.
Instruction SHA-256: `662fa090cf8f9ac1d3be627f2a35032e8d06c6f5164c1a289139f0178690d95d`.

The frozen package retains selected event IDs, complete article/analysis inputs, packet/case hashes, rubric, exact instructions, raw responses, CSV/JSON tables, captured source-tool versions and the aggregation script. From an extracted package, run `python3 reproducibility/aggregate_quality.py PATH_TO_PACKAGE` into a new results directory (move the existing results aside first); this invokes no model or network. Validation remains separate from deterministic application CI.

The testing document should link this detailed result page, the rubric, shared review/LLM Docs and the immutable input/output package. Human–judge comparison belongs in its own section; this run does not declare that comparison passed. Numerical acceptance gates remain the user-retained proposals.

Frozen reproducible inputs and outputs: [30-event package](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.zip), [SHA-256 and inventory](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/tests/fixtures/ai_evaluation/iteration5-30events-20261204.manifest.json). The package contains full source texts and raw LLM outputs, rather than hashes alone.
