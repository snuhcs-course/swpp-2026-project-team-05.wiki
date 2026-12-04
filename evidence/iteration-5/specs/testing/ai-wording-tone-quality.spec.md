# Displayed expression-tone evaluation specification

Status: evaluation design prepared from user discussion and merged PRs #159/#160.
The user retained the original article set and assignment. Numerical gates and actual judgments remain pending.
Reference main: `e0658e54ca331bf992d6bc8262de684fac25ad71` (2026-12-04).

## Intent and source boundaries

Evaluate the actual POS/FACT/NEG label displayed for an expression in the
comparison glance list. This is independent of the pair's A–G difference type
and of an entire article's view card. PR #160 reads labels stored offline in
the owning article's `frame_context.wording_tone`; it does not generate them.
PR #159 retains the selected page's own comparison-summary explanation, so C3
remains a pair-level 1–5 question rather than a sentence-set explanation.

The older product spec `reader-expression-pair.md` still describes a removed
pair card and says summaries/excerpts are not shown. That conflicts with the
merged code and supplied screenshot. This evaluation draft explicitly records
the conflict; it does not silently rewrite that product contract. The user confirmed the
current screenshot/merged behavior as the evaluation target in this conversation.
Product-spec reconciliation is a separate follow-up; this work does not modify the UI.

## Preconditions

- Retain the original 12 events, 65 article texts and four reviewer assignments.
  Refresh their analysis read-only, preserving the original 36 comparison occurrences
  and case IDs even when stored finding IDs change.
- Frozen source and comparison JSON expose `tone` fields, including an explicit
  empty string where no tone is available. An old pre-tone payload is not
  upgraded by guessing labels from words, summaries or A–G categories.
- All selected expressions have checked exact source text and code-point ranges.
- Human and judge use the same versioned seven-question rubric. A/B and C/D
  continue independent review of the retained cases.

## Postconditions

- [Projection] Final-profile comparison cases retain C1/C2 and reactivate C3 on
  the selected page's exact pair-specific reason. A missing displayed reason is
  retained as missing generated output; the rubric assigns 1, not an invented
  replacement explanation.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_final_profile_retains_pair_explanation_unit`.
- [Projection] Tone groups are used when at least one comparison page has a
  recognized tone, matching Android. Otherwise the list falls back to A–G;
  those headings are not falsely evaluated as POS/FACT/NEG classifications.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_display_modes_and_missing_tones_are_inventory_not_verdicts`.
- [Unit] C4 asks whether the displayed label fits this expression in context.
  Source and target expressions are scored once per article/scope/exact marker
  occurrence in an event, even if several selected pairs reuse that occurrence.
  Preserve pair associations, assigned tone, publisher and full article input.
  Conflicting tones for the same occurrence stop preparation.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_occurrences_are_deduplicated_and_conflicts_rejected`.
- [Scope] Only visibly labeled occurrences receive a C4 answer row. Missing
  labels and A–G fallback remain in a coverage inventory, not as a guessed
  FACT/neutral classification, a semantic pass or an unexplained exclusion.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_display_modes_and_missing_tones_are_inventory_not_verdicts`.
- [Human] C4 is Yes/No/Unsure. FACT is not a truth verdict; tone is not an outlet's
  ideology, whole-article stance, the current source's relative agreement, or
  automatic endorsement of a quoted speaker. Compare the marked phrase with
  its full sentence and reported development. Ambiguity is not forced to FACT.\
  Tip: collect independent source-grounded C4 decisions on the frozen articles;
  no human or model semantic rating is manufactured by the preparation tool.
- [Contract] The new profile has a distinct phase, protocol/rubric/instruction
  hashes and C4 binary domain. Old stable packets/results remain readable and
  cannot be mixed with new seven-question responses. Earlier results are not silently interpreted as seven-question verdicts.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_protocol_isolation_and_binary_tone_domain`.
- [Export] Human collection metadata names the packet's actual phase, protocol,
  active criteria and notice; a final seven-question packet never exports the
  archived stable-phase instruction to leave C3 blank.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_exported_phase_matches_final_packet`.
- [Reporting] C4 uses binary correctness agreement and kappa, independently of
  1–5 score correlations; label coverage and fallback/unknown counts remain
  explicit. Human answer blueprints contain a separate tone table and one C4
  column; no additional subjective scale is invented.\
  Tested by: `tests.test_ai_tone_evaluation.ToneEvaluationTests.test_final_tone_tables_and_metrics`.

## Test design and undefined behavior

Partitions: source/target labels; POS/FACT/NEG/empty/invalid; all-empty fallback;
partial labeling; repeated occurrence; contradictory labels; old missing fields;
missing pair reason; explanation/data revision isolation. Deterministic oracles
come from the merged projection and the explicitly drafted rubric, not from
model outputs. They verify the evaluator's handling, not editorial correctness.

No new database table, online classifier, global article ideology or exhaustive
matching recall is introduced. Store/provenance claims in PR text are not proof
of database coverage or label accuracy. Validate labeling model/prompt and
review provenance separately before describing them as reviewed results.
