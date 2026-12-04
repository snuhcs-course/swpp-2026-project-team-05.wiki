# Frozen-corpus LLM quality evaluation specification

Status: executed 2026-12-04 after user authorization. Eighteen additional events,
94 actual judge-input articles and 523 judgments are frozen and validated.
See docs/testing-documentation.md section 11 for actual results and the C3
evaluation-input correction. Numerical gates remain proposals at the user's explicit request.

## Intent and preconditions

Distinguish human–judge calibration from evaluating the product's stored analysis
quality on additional frozen inputs. Reuse the exact `human-review-tone-v3`
criterion definitions and scales, with separate run/input versions.

The existing reviewed plan proposes 30 events including the 12 calibration events,
ten per category. Prepare 18 additional events, six per category, disjoint from
calibration by event ID. Freeze the actual selection before model judgment.
Do not call computed correlation a successful judge validation. Criteria lacking
adequate validation produce exploratory LLM judgments, not human-reference truth.

## Postconditions

- [Selection] Choose latest eligible public events with deterministic ID ties;
  preserve selected sparse/no-output events. Identify all 12 calibration and
  18 additional event IDs and retain exact article/analysis inputs.\
  Tip: freeze and independently check the actual additional-event manifest before execution.
- [Units] Keep actual displayed pairs, pair reasons and full required context;
  evaluate selected own-article summaries and relative placements/descriptions;
  deduplicate displayed tone occurrences and inventory missing/fallback outputs.\
  Tested by: `tests.test_ai_evaluation.ReviewPreparationTests.test_reader_evidence_selection`,
  `tests.test_ai_evaluation.ReviewPreparationTests.test_card_placements_preserve_displayed_labels`,
  `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_occurrences_are_deduplicated_and_conflicts_rejected`.
- [Identity] Humans and the judge use the same seven criteria and anchors.
  Case/input, rubric, prompt and run hashes isolate versions; old responses are
  never relabeled to match a revised criterion or input.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_protocol_isolation_and_binary_tone_domain`.
- [Execution] Preserve raw model judgments, actual configuration disclosure and
  evidence. Validate exact IDs, rating domains and source quotes, reporting
  missing/failed batches rather than inventing answers or replacing hard cases.\
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_response_validation_and_evidence`,
  `tests.test_ai_evaluation_session.SessionEvaluationTests.test_unknown_duplicate_and_wrong_assignment_rejected`.
- [Reporting] Separate calibration and additional-corpus results; report each
  criterion's actual units, categorical/score distribution, missingness and
  applicable denominator. No unresolved/Unsure/missing answer becomes a success,
  and no single aggregate correlation replaces distinct criteria.\
  Tip: verify final corpus quality tables against immutable raw responses after execution.
- [Evidence] Preserve all failures and select representative examples by a
  predeclared lowest-rating, then case-ID rule. Link original text, displayed
  output, judgment and any later fix/retest revision.\
  Tip: populate case evidence from actual completed judgments, not plausible invented failures.

## Undefined behavior and limits

This is a bounded stored-output study, not exhaustive matching recall or a new
pipeline-generation run. Reusing judgments requires identical input, rubric,
prompt and configuration. Sparse or missing output is not a reason to select a
better-looking event. No threshold is weakened or declared passed by this spec.
