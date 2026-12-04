# Independent LLM judgment execution — 2026-12-04

Completed at 22:31 KST. Status: **291/291 judgments structurally validated**.
This is actual LLM rating collection, not a human–LLM correlation result.

| Field | Recorded value |
| --- | --- |
| Packet | `session-3ce5d93ed7c81de53fba` |
| Protocol | `human-review-tone-v3` |
| Input scope | Same 65 frozen article texts and displayed outputs used by human review |
| Cases / judgments | 149 case units / 291 criterion judgments |
| Counts | C1/C2/C3: 36 each; C4: 66; V1: 47; V2/V3: 35 each |
| Execution | 23 event-bounded batches split across three fresh-context evaluator instances |
| Configuration | Same inherited Codex model/configuration; exact model ID and decoding parameters not exposed |
| Independence | `fork_turns=none`; no human responses or reference answers supplied |
| Model API | Not used |
| Aggregator role | Dispatch, structural/evidence validation and aggregation; no semantic score changes |

Every requested case/criterion occurs exactly once. Validation checked packet,
rubric, instruction and input hashes, batch membership, allowed rating domains,
actual evaluator-session metadata, nonempty reasons, case-permitted article IDs
and exact evidence quote substrings in frozen source articles. These checks do
not independently establish that a semantic rating is correct.

One batch received a case-evidence linkage correction, preserving its score and
reason. Three batches received metadata-only revisions to identify a captured
session-start time instead of an approximate/unrecorded individual batch start.
All original responses and revisions are preserved; effective response paths and
SHA-256 digests are explicit in the execution manifest. No score was altered to
match a person or target correlation.

Local run directory:
`recent-v2/tone-v3/session-final-7criteria/judge/runs/correlation-20261204T222402+0900`
under the existing external `frameless-artifacts/ai-evaluation-iteration-5-20261204`
root. Outputs: `llm-judgments.csv`, `LLM-EVALUATION-RESULTS.md`,
`validated-responses-manifest.json`, `llm-only-report.json`, `run-manifest.json`
and 23 effective raw batch responses with preserved earlier revisions.

Human collection and source-grounded reference resolution remain separate.
Current response tab IDs/workloads must be resolved at import time, since
reviewers replaced tabs and exchanged groups. Missing human rows are not filled
by LLM output or silently discarded. The later comparison pairs by exact case ID
and criterion, preserving missing/Unsure/exclusion counts and independent human
answers. Numerical acceptance gates remain proposals; no formal acceptance or
judge-adoption claim was made by this run.

## Shared result document

The validated ratings, reasons and exact evidence quotes are integrated into the
existing shared Doc in the separate **LLM 독립 평가 결과** tab
(`t.3om6d8878rc3`). Native readback verified all 34 tables, 761 cells,
149 case units and 291 ratings against the preserved LLM outputs. Existing
reviewer/reading tabs were retained.

[Open the result tab](https://docs.google.com/document/d/1OYcZF_ax5q9dWThAf8QaOTUWWyiVUWIAB6Fwn8UNNQY/edit?tab=t.3om6d8878rc3)
