# Final seven-criterion collection and LLM session runbook

Protocol `human-review-tone-v3`; packet `session-3ce5d93ed7c81de53fba`.
The older stable-phase runbook is historical. All paths below refer to the
retained articles with refreshed tone labels, not a new article selection.

## 1. Human collection

Give all four reviewers the one shared Doc linked in README. Each uses only
their named answer tab. A/B each answer 149 questions; C/D each answer 142.
Do not show other people's answers before independent submission. A shared Doc
uses procedural independence, not access-isolated tabs. Preserve first answers.

For No, scores 1–3 and Unsure, include the question ID, article alias, exact
quoted source phrase and a short reason. A score of 3 is intermediate quality,
not uncertainty. Do not change the input article, displayed output or case ID.

## 2. Ready local packet

```sh
FRAMELESS_EVAL_ARTIFACTS=/Users/seungmin/Developer/frameless-artifacts/ai-evaluation-iteration-5-20261204/recent-v2
FRAMELESS_EVAL_RUN="$FRAMELESS_EVAL_ARTIFACTS/tone-v3/session-final-7criteria"
```

`packet.json` freezes 65 full article inputs, 149 case units and 291 questions.
`judge/` contains only inputs, rubric, instructions, response templates and
separate authored development examples. `human/` holds blank human/consensus
templates and development references. No actual ratings have been supplied.
Do not use the superseded `prepared-final` or `session-final` drafts, which
reselected comparisons. The retained input is `tone-v3/prepared-retained`.

To reproduce in a NEW directory without live network access:

```sh
python3 scripts/prepare_ai_review.py build \
  --snapshot "$FRAMELESS_EVAL_ARTIFACTS/tone-v3/snapshot-with-tones-v2.json" \
  --retain-cases "$FRAMELESS_EVAL_ARTIFACTS/hybrid-v2/prepared/prepared-cases.json" \
  --rubric docs/ai-evaluation/iteration-5/rubric.md \
  --assignments docs/ai-evaluation/iteration-5/review-assignments.json \
  --output "$FRAMELESS_EVAL_ARTIFACTS/tone-v3/rebuilt-retained"
python3 scripts/evaluate_ai.py prepare \
  --prepared "$FRAMELESS_EVAL_ARTIFACTS/tone-v3/rebuilt-retained/prepared-cases.json" \
  --profile tone-v3 --output "$FRAMELESS_EVAL_ARTIFACTS/tone-v3/rebuilt-session"
```

The first command deliberately uses the retained preparer's original rubric
hash; the second explicitly installs the final tone rubric, protocol, active
criteria and prompt. Both reject overwriting existing artifacts. The retention
mode fails if original bodies, source/card targets or selected occurrences change.

## 3. Independent LLM session

The user starts a fresh session and gives it `judge/START_HERE.txt` plus access
to **only the judge directory**. It must not read human answers, consensus,
reference controls, development conversations or current live article sources.
This is procedural isolation, not an OS sandbox. Do not open a session or invoke
a model automatically. No model API is used.

Use one named model/configuration and the unchanged rubric/instructions for all
23 event-bounded batches. Follow each `response-template-*.json`; preserve the
original raw output, batch ID, case/input hashes, session/model identity and
actual timestamps. Record hidden model version/temperature/seed as not exposed.
Never invent them. Preserve raw responses before any formatting repair.

Authored `development-pilot.json` examples are optional instruction checks before
freezing the judge. They are not natural app outputs or human labels and never
enter human correlation or product-quality denominators. Do not tune against
the final human validation answers. Changed prompts/models require a new run.

## 4. Import and preserve human answers

Use connected `get_document_tables` separately for each named reviewer tab.
Save its structuredContent outside Git as `A.tables.json` through `D.tables.json`.
The packet enforces document/tab ownership. Never swap same-case A/B tab IDs.

```sh
python3 scripts/evaluate_ai.py import-docs \
  --packet "$FRAMELESS_EVAL_RUN/packet.json" --actor A \
  --tables "$FRAMELESS_EVAL_RUN/human/A.tables.json" \
  --output "$FRAMELESS_EVAL_RUN/human/A.json"
```

Repeat for B/C/D. Imports create immutable source and issue sidecars. Review
flagged evidence with the reviewer; do not guess a rating or quote. Empty cells
stay missing. No/low/Unsure answers require identifiable exact source evidence.
The final profile imports separate three-column C4 tables and five-column
comparison/perspective tables. The old deferred-C3 metadata is not exported.

Validate original answers and judge batch responses using new paths:

```sh
python3 scripts/evaluate_ai.py validate --packet "$FRAMELESS_EVAL_RUN/packet.json" \
  --responses "$FRAMELESS_EVAL_RUN/human/A.json" "$FRAMELESS_EVAL_RUN/human/B.json"
```

## 5. Reference resolution and reports

Preserve A/B and C/D before discussion. Use `human/consensus.template.json` to
record a separate reference. Disagreements/Unsure require an explicit resolution
reason and exact article evidence. Unresolved cases remain unresolved, not an
average score. The validator requires the original two answers for consensus.

```sh
python3 scripts/evaluate_ai.py report --packet "$FRAMELESS_EVAL_RUN/packet.json" \
  --responses "$FRAMELESS_EVAL_RUN/human/A.json" "$FRAMELESS_EVAL_RUN/human/B.json" \
    "$FRAMELESS_EVAL_RUN/human/C.json" "$FRAMELESS_EVAL_RUN/human/D.json" \
    "$FRAMELESS_EVAL_RUN/human/consensus.json" "$FRAMELESS_EVAL_RUN/judge/response-01.json" \
  --output "$FRAMELESS_EVAL_RUN/results/collection.json"
```

List ALL actual judge batch response files; `response-01.json` above is only a
path example, not a complete run. Report output paths must be new. Missing batches
remain missing. Partial reports are allowed and show exact denominators.

Report each criterion independently. Nominal answers use agreement/kappa;
ordinal answers use Spearman, linear-weighted kappa, score error and distribution.
First show independent human agreement; then consensus–judge comparison. Do not
pool criteria or claim that 149 related units are independent events. Undefined
statistics stay undefined. The current report makes no automatic pass/fail claim:
thresholds remain proposals by the user's explicit choice. Formal result writing
also needs the approved execution configuration, concrete frozen-input package,
commands/raw responses and actual source-grounded failure analysis.
