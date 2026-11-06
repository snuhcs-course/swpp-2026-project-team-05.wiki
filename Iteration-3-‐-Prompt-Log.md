# Iteration 3 — Prompt Log

Back to: [AI Collaboration Report – Iteration 3](AI-Collaboration-Report-Iteration-3)

This page records representative AI-assisted work during Iteration 3. It is not a full transcript. Each entry records the task requested from an AI tool, the resulting draft/code/analysis, and the human review or decision applied before use.

## Lee Jinsol — ChatGPT/Codex

### HE release scope and project coordination

**Prompt summary:** Clarified the distinction between the fixed 30-article HE dataset and the post-HE issue-map pipeline; organized Iteration 3 priorities, HE preparation, release checklist, and task allocation.

**AI-assisted output:** Drafted schedule tasks, HE/testing documentation structure, submission checklist, and explanations for the HE scope decision.

**Human review and decision:** The team decided to use the fixed, manually verified 30-article dataset for HE so every evaluator used stable content. The new issue-map pipeline was deferred to post-HE validation and was not represented as the source of the HE content.

### Documentation and release preparation

**Prompt summary:** Prepared the Iteration 3 demo README, testing-documentation structure, physical-device regression-test record, schedule entries, and eTL packaging checklist.

**AI-assisted output:** Produced first drafts and formatting suggestions for the Wiki, demo branch README, project schedule, AI collaboration report, and required eTL filenames.

**Human review and decision:** Jinsol checked the actual demo flow on a physical Galaxy device, verified the APK build/install result, reviewed all submission filenames, and edited documentation to match the team’s actual implementation and evidence.

---

## Kim Seungmin — [AI tool/model]

### Android UI, build, and smoke testing

**Prompt summary:** [Briefly describe the AI-assisted UI implementation, debugging, test/build, or APK-release task.]

**AI-assisted output:** [What the AI produced or suggested.]

**Human review and decision:** [How Seungmin tested, edited, accepted, or rejected the result. Include the final build/test or six-article smoke-test evidence if applicable.]

---

## Heo Junseo — Claude Code / LLM workflow

### A–G rubric, retrieval, and comparison analysis

**Prompt summary:** Refined the A–G framing rubric and analyzed retrieved same-event news candidates to generate comparison findings and supporting evidence.

**AI-assisted output:** Produced candidate article retrieval/analysis results, A–G comparison rows, withheld cases, and the five-event evaluation set.

**Human review and decision:** The generated output was treated as a candidate result, not ground truth. The team preserved source articles and raw outputs separately, and designated independent human reviewers to judge same-event relevance, same-content relation, reporter wording, A–G code fit, and whether a difference should be shown.

### Post-HE pipeline direction

**Prompt summary:** Explored an issue-map pipeline that groups related articles by issue and outlet after retrieval.

**AI-assisted output:** Drafted pipeline ideas and intermediate analysis results for broader data generation.

**Human review and decision:** The team deferred this pipeline from the HE release. It will be validated on a small sample after HE before considering dataset expansion or regeneration.

---

## Doh Seoyeong — [AI tool/model]

### HE and human-evaluation documentation

**Prompt summary:** [Briefly describe AI assistance used for organizing HE findings, independent evaluation labels, metric calculation, or testing-documentation drafting.]

**AI-assisted output:** [What the AI produced or suggested.]

**Human review and decision:** [State that the evaluator sheet/rubric and final wording were checked by a human. Do not claim AI output as human-evaluation evidence.]

---

## Team-wide safeguards

- AI-generated comparison results were not treated as factual ground truth.
- Human reviewers independently completed the designated evaluation cells before checking hidden model explanations.
- The HE used a fixed 30-article dataset and evaluated usability separately from semantic correctness.
- Raw articles and private pipeline outputs are retained privately and are not uploaded to the public Wiki.
- Human review, source checks, device testing, CI/build results, and team discussion determined the final implementation and documentation decisions.