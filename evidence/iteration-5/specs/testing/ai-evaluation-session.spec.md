# Offline session-based AI evaluation specification

Status: user authorized preparation on 2026-12-04. Formal numerical gates and
the final sentence-bundle output remain unapproved; this tool cannot approve them.

## Intent and preconditions

Prepare independent human and fresh-session LLM judgments from the same frozen
inputs and anchored rubric, then validate and summarize the actual responses.
Use no model API, production writes, new service, or paid dependency. The user
will start the judge session. Article text and response files remain in the
explicit local artifact directory. Deterministic checks establish tool behavior,
not semantic accuracy.

The user deferred sentence grouping and explanation evaluation until Junseo
confirms whether explanations describe pairs or whole sentence sets. Preserve
the prior C3 definition and materials as history. The active phase collects
C1, C2, V1, V2 and V3 only; deferred C3 is neither missing nor failed. A later
bundle-specific rubric/input revision must not reuse pair-level C3 verdicts.

## Postconditions

- [Scope] Every actual prepared comparison and selected summary/placement has a
  stable case ID, event/category/group, active criteria and an input hash. No
  all-pairs expansion, invented grouping, or semantic result is generated.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_packet_scope_and_no_human_answers`.
- [Input] Packets include full unchanged article titles/bodies and exact selected
  expressions/cards. Old explanations remain explicitly unscored context for
  both humans and the judge; no deferred verdict is collected.
  Missing article inputs, changed hashes or a rubric mismatch stop preparation.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_frozen_input_and_rubric_mismatch_rejected`.
- [Boundaries] Judge batches stay within configured case and character limits,
  include all required full texts without truncation, and never mix events.
  Oversized individual cases fail explicitly. Existing output directories are
  not overwritten, even if empty. Output is created only after validation.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_batch_limits_and_immutable_output`.
- [Independence] The judge directory contains only inputs, shared rubric,
  instructions and schema. Human answer templates live in a separate directory;
  the starter instructs the fresh session not to access them. This is procedural
  isolation, not a sandbox. No session is opened automatically.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_packet_scope_and_no_human_answers`.
- [Controls] Authored synthetic development controls expose no reference
  verdicts in the judge directory and remain outside natural case IDs and
  human-agreement denominators. Their preparation is not a measured model pass.\
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_packet_scope_and_no_human_answers`.
- [Response] Human and judge responses are keyed by packet, instruction hash, rubric/protocol,
  case/input hash, criterion and actor. Validate domains strictly, disallow
  unknown/duplicate/unassigned/deferred answers, and require per-criterion
  reason plus an exact quote from an identified case article for No, scores 1–3
  and Unsure. Reject malformed evidence and duplicate JSON keys. Blank templates
  are not judgments. Judge metadata records session identity, model, dates and
  that decoding settings are not exposed when appropriate. Different judge
  model/settings configurations cannot be pooled in one report.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_response_validation_and_evidence`,
  `tests.test_ai_evaluation_session.SessionEvaluationTests.test_unknown_duplicate_and_wrong_assignment_rejected`.
- [Collection] Missing responses and Unsure are reported separately per actor
  and criterion, including nonapplicable/deferred scope. Retain A/B and C/D
  independent answers unchanged. Do not auto-average disagreements into ground
  truth. Consensus records require both original answers and a documented reason
  and article evidence when either differs or is Unsure. Unresolved cases remain
  outside consensus–judge pairs with their denominator reported.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_consensus_requires_originals_and_resolution`,
  `tests.test_ai_evaluation_session.SessionEvaluationTests.test_report_keeps_missing_unsure_and_deferred_separate`.
- [Import] Import only the named reviewer's native answer tables. Preserve a
  source copy and revision; normalize explicit integer/`N점` formatting only,
  never guess a rating or quote, and report unclear evidence for review.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_native_answer_import_retains_source_meaning`.
- [Metrics] Compute each question separately: nominal agreement, unweighted
  Cohen's kappa and false-Yes counts; ordinal score distributions, Spearman
  with average ranks for ties, linear-weighted kappa and mean absolute error.
  Report undefined statistics with reasons for constant or insufficient data.
  Report event counts; never treat related pairs as independent events or pool
  heterogeneous criteria into one coefficient. Do not invent a p-value.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_metrics_have_independent_arithmetic_oracles`,
  `tests.test_ai_evaluation_session.SessionEvaluationTests.test_metrics_constant_ties_and_small_samples`.
- [Reporting] A report contains completeness, independent human agreement per
  reviewer pair, consensus–judge agreement, category breakdowns, disagreement
  IDs and original file hashes. With no approved thresholds it explicitly makes
  no pass/fail or judge-approval claim. Empty templates cannot create accuracy or
  correlation results. Raw outputs and reports are never overwritten.
  Tested by: `tests.test_ai_evaluation_session.SessionEvaluationTests.test_report_keeps_missing_unsure_and_deferred_separate`,
  `tests.test_ai_evaluation_session.SessionEvaluationTests.test_empty_collection_has_no_quality_claim`.

## Edge cases and undefined behavior

Keep zero-comparison events and cards with two references. Keep unavailable
criteria explicit. A model timeout or unreturned batch is missing, not Unsure.
No source generation metadata is inferred from snapshot time. Session-specific
decoding settings may be unavailable; record this limitation. Large-corpus
selection and formal gates are separate commitments, not decided by observed
validation results. A later data/output revision requires new hashes and a
separate report. No claims about exhaustive recall or publisher ideology follow.
