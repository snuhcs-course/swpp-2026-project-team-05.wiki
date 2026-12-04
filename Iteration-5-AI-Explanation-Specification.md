# Stored pair-explanation semantic evaluation

Status: source-scope correction authorized by the user on 2026-12-04 after the
C3 input-extraction finding. The same C3 1–5 faithfulness anchors are retained.

## Intent

The original corpus packet evaluated reader-visible explanations. Every selected
raw explanation exists, but the evaluation extractor omitted it when no known
category prefix was present. The v1 scores do not establish semantic quality
or device visibility.
Assess the stored pair explanation as text in a distinct supplementary profile,
while retaining the original extraction record separately. Never silently overwrite v1.

## Preconditions

- Reuse the exact 71 selected pairs and frozen article texts; do not resample.
- Supply each pair's actual stored comparison summary, not a generated substitute
  or a different finding-level overview.
- Keep the original C3 score anchors and evidence requirements. A rendering
  failure alone cannot establish the semantic correctness/incorrectness of text.
- A fresh evaluator receives no earlier C3 scores or human answers.

## Postconditions

- [Inputs] New cases reference the original pair IDs and source/target spans,
  but use the nonempty stored explanation as the semantic evaluation target.\
  Tip: verify the new packet against all 71 frozen prepared pair records before execution.
- [Version] A distinct stored-text assessment profile, rubric/addendum hash,
  instruction hash, packet ID and input hashes preserve source identity. Earlier
  reader-output scores and their missing-output interpretation remain available.\
  Tip: preserve a source-continuity and revision manifest with the actual execution.
- [Judgment] Use the same 1–5 anchors for factual faithfulness, direction, actors
  and scope; require exact source evidence. No score is changed to reach a target.\
  Tip: run the independent C3-only assessment and validate every actual response.
- [Reporting] Report stored-text C3 semantics and extraction omissions as
  separate findings; do not infer physical-device visibility from a static parser. Identify the new source/profile when displaying semantic
  scores beside the other six quality criteria. Do not label v1's 71 missing
  rendered explanations as 71 semantically wrong generated explanations.\
  Tip: verify final tables against preserved v1 and supplementary response files.

## Limits

This changes which text is measured, not the C3 1–5 acceptance anchors. It does
not change the app or establish its observed display behavior.
No human calibration result is inferred for the newly assessed 71 pairs.
