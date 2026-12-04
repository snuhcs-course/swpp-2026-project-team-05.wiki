# Iteration 5 human–LLM validation — source-document v2

Human and LLM judgments showed **86.0–93.7% observed agreement** on the three
Yes/No criteria. This supports using LLM judgments as a practical aid to the
additional-corpus review, especially for context matching and classification.
The result is agreement with the participating reviewers on this sample; the
1–5 ratings remain descriptive LLM assessments rather than interchangeable human
scores.

## Materials and comparison method

The [team evaluation document](https://docs.google.com/document/d/1ueKbv564mShv-1NXdLbMwQ9C3SVdYbLH8_SWCMVxjbM/edit?tab=t.7i6u2t6ykgty)
contains the common rubric, guide, four answer tabs, twelve reading tabs,
independent LLM results and validation summary. The
[source manifest](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-source-manifest.json) records the
document revision and all 20 tab IDs and text hashes. The frozen reading set covers 12 events, four per
Politics/Society/Economy, with 47 primary and 18 context articles. The
[seven-criterion rubric](Iteration-5-AI-Rubric) applies to the same displayed outputs
for people and LLM evaluators.

Reviewers A (Kim Seungmin) and D (Lee Jinsol) answered R01/R02/R05/R06/R09/R10;
B (Heo Junseo) and C (Doh Seoyoung) answered R03/R04/R07/R08/R11/R12.
These are the actual row IDs, superseding the initial A/B and C/D assignment
plan. D's retained G2 heading does not match its G1 case IDs. Answers were joined
by **case ID and criterion**, not by row position or the group heading.

The source contains 291 applicable LLM ratings and 541 recorded human responses:
A 149, B 120, C 142, D 130. Of 582 requested human responses, 41 are absent and
three recorded responses are Unsure. Excluding those gives **538 human–LLM
pairs over 289 distinct criterion items**. The source summary's “291 items”
refers to the full LLM workload, not 291 items with usable human comparisons.
Its 25 missing *rows* are a different unit from the 41 missing *criterion
responses*. Non-applicable V2/V3 cells on S01 summary-only rows are excluded.
No missing or Unsure value was converted into agreement.

Each human answer is compared separately with the corresponding LLM answer;
two reviewers can therefore contribute two observations for the same item.
These are not 538 independent events or adjudicated gold labels. The report
does not infer consensus by averaging scores. Original LLM execution used three
fresh contexts and 23 bounded batches without human answer inputs; the exact
model version and decoding settings were not exposed. See the
[execution record](Iteration-5-AI-Execution).

## Classification agreement

| Criterion | Human–LLM pairs | Exact agreement | Cohen κ | PABAK | Gwet AC1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| C1 Context matching | 63 | 59/63 (93.7%) | −0.024 | 0.873 | 0.932 |
| C4 Expression-tone classification | 114 | 98/114 (86.0%) | 0.256 | 0.719 | 0.827 |
| V2 Relative article placement | 69 | 63/69 (91.3%) | 0.361 | 0.826 | 0.900 |

Observed agreement and AC1 consistently show that the two sets of judgments
usually coincide. Yes responses dominate both raters' distributions, making
Cohen κ substantially lower than raw agreement; reporting both keeps that
imbalance visible. The human-No counts are only 1, 11 and 3 respectively;
the LLM answered Yes on 1, 7 and 1 of those responses. Consequently, high overall
agreement alone does not establish reliable detection of rare errors.

## Ordinal scores and interpretation

| Criterion | Pairs | Spearman ρ | Linear weighted κ | Quadratic weighted κ | MAE | Within ±1 point | Mean LLM−human |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| C2 Meaningful expression contrast | 64 | 0.106 | 0.053 | 0.078 | 1.22 | 70.3% | +0.94 |
| C3 Pair-explanation support | 64 | 0.028 | 0.025 | −0.024 | 1.09 | 71.9% | +0.50 |
| V1 Article-summary faithfulness | 94 | 0.312 | 0.232 | 0.394 | 0.73 | 89.4% | +0.18 |
| V3 Placement-description support | 70 | 0.276 | 0.150 | 0.247 | 1.01 | 72.9% | +0.90 |

Scores are often within one point, particularly for article summaries. However,
the low rank correlations and positive score offsets show that LLM grades tend
to be more generous and do not reproduce fine distinctions between human
ratings. The additional 18-event results are therefore reported as LLM-rated
quality evidence, with denominators and failure examples, rather than
human-equivalent accuracy or a validated replacement for human grading.
No combined correlation is calculated across unlike criteria.

## Source revisions and metric audit

The source summary explicitly records two kinds of corrections: restoring
D's R06-C01/C02 row mapping, and changing the LLM's C1 answers for R04-C01 and
R10-C02 from No to Yes. The latter changes affect four human–LLM pairs; C1
agreement is 87.3% before those two LLM verdict edits and 93.7% in the source's
v2 table. The table above is labeled v2 so that the corrected judgments are not
presented as untouched blind-run output. The immutable original run and earlier
[comparison snapshot](Iteration-5-AI-Comparison-Initial) remain separate.

Native table readback independently reproduced the published pair counts,
exact agreement, κ, PABAK, AC1, Spearman, weighted κ, MAE and within-one-point
rates at the displayed precision. The source also reports quadratic Gwet AC2;
those values **did not reproduce** with the fixed 1–5 scale and the chance
correction in the [author's irrCAC implementation](https://github.com/kgwet/irrCAC/blob/master/R/agree.coeff3.raw.r#L219-L226).
The discrepancy is retained rather than using the larger source values as
validation evidence:

| Criterion | Source-reported AC2 | Recomputed quadratic AC2 |
| --- | ---: | ---: |
| C2 | 0.818 | 0.559 |
| C3 | 0.845 | 0.659 |
| V1 | 0.923 | 0.828 |
| V3 | 0.874 | 0.732 |

For two raters, weights are `W(i,j)=1−((i−j)/4)^2`, `q=5`,
`p_i=(human proportion_i + LLM proportion_i)/2`,
`p_e=sum(W)×sum(p_i×(1−p_i))/(q×(q−1))`, and
`AC2=(mean(W(human,LLM))−p_e)/(1−p_e)`.
AC1 uses the same calculation with identity weights and two categories.
Spearman uses average tied ranks; κ uses the two observed marginal
frequency distributions. Numerical acceptance proposals were not replaced by
new post-result gates. No product or judge acceptance is declared from this
comparison.

The source's suggestions of lenient 5-point anchors, restricted score variation
and ambiguous context boundaries are plausible explanations, not experimentally
isolated causes. The shared-document collection also relies on reviewer
instructions rather than technical blinding. These limit how far the classification agreement can be generalized.

## Retained evidence

- [538 de-identified paired ratings](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-pairs.csv), keyed by reviewer, case and criterion; nominal values are Yes=1 and No=0.
- [Readback counts, full-precision metrics, formulas and audit notes](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-readback-audit.json).
- [All-tab source revision and hashes](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-05/evidence/iteration-5/docs/ai-evaluation/iteration-5/results/correlation-v2-source-manifest.json).
- [Additional 18-event LLM evaluation](Iteration-5-AI-Quality), a separate corpus and purpose.

The imported source judgments and their correction history are retained unchanged.
