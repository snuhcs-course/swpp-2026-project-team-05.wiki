# AI Collaboration Report – Iteration 2

**Team:** Team 5 — FrameLESS
**Period:** October 10–23, 2026
**Contributors:** Lee Jinsol, Heo Junseo, Doh Seoyeong, Kim Seungmin

## Where AI Was Used

We used ChatGPT/Codex, Claude, and Claude Code for rubric research and drafting, Android Reader design, Requirements and Design Documentation, and implementation of the analysis pipeline. Seoyeong used Claude (Opus 5.5) for the A–G/I1–I5 rubric drafts, prototypes, and Design Documentation Rev.2.0. Junseo used Claude Code (Opus 5.5) for the v2 Python pipeline, structured partial results, and offline checks. Jinsol used ChatGPT/Codex and Claude to refine Reader states and requirements. Seungmin used Codex for backend integration, the full-text Reader path, latency diagnosis, and targeted pipeline changes. The saved notes do not identify model versions for Jinsol’s or Seungmin’s sessions. An early prototype did explore political colors and perspective scores, but those were discarded; the adopted product does not ask AI to decide truth, political bias, or neutrality. The team chose the rubric and reviewed evidence manually.

## Prompt History

The linked [Iteration 2 Prompt Log](Iteration-2-Prompt-Log) records representative inputs and their status. Some prompts are quoted from saved records; Jinsol’s examples are explicitly summaries, and Seungmin’s lost Reader-spec prompt is labeled as a reconstruction rather than an exact quotation.

## What AI Did Well

Specific constraints—exact source quotations, evidence links, and withheld states—helped turn the rubric into checkable outputs. Junseo’s contribution records 28 offline error-handling checks, 17 rubric regression checks, and a URL/offset audit covering 16 articles and 260 cached sentences. The integrated Reader work added full-text sentence alignment and source-linked A–G and I1 evidence ([b3d8b5c](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/b3d8b5c)). Targeted changes overlapped source analysis with candidate verification and bounded later review work ([903a7c6](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/903a7c6), [537cd36](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/537cd36)). These drafts and changes still required review against real articles and the running app.

## Hallucinations / Errors

An early prototype assigned political colors and 0–100 “perspective” scores without a validated basis. Seoyeong questioned how the scores were derived; the team discarded them and adopted a cited rubric with bounded evidence claims. In a real-article review, the generated analysis also joined separate facts into one claim and included a side topic outside the article’s central event. Comparing the output with the headline, lead, and source passages exposed the errors; the prompt and scope checks were tightened, then the analysis was reviewed again. These failures showed that plausible output and a successful run do not establish analysis correctness ([Seoyeong’s notes](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-seoyoung/docs/ai-collaboration/iteration-2/seoyoung.md), [Junseo’s notes](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-junseo/docs/ai-collaboration/iteration-2/junseo.md)).

## Prompt Revisions

The prototype prompt initially invited colored fact/perspective judgments. The later rubric prompt supplied the adopted categories, source citations, exact-marker and baseline requirements, and conditions for withholding a score. For pipeline work, the request evolved from diagnosing slow stages to reducing repeated work while preserving the evidence rules. The saved prompts and the reconstructed Reader-spec prompt are distinguished in the linked log.

## Manual Fixes and Why

We removed unsupported political scores, split claims that contained distinct facts, and kept evidence-linked wording instead of conclusions about truth or bias. The Reader withholds an I1 mark when its comparison evidence is incomplete; absence of a mark is not presented as proof that no difference exists. When the full-text Reader replaced the earlier claim-card path, not every rubric field was carried over, so this report describes only the A–G and I1 evidence used by the Reader. Seungmin compared stage timings and inspected live outputs before keeping latency changes. We stopped prompting where a human decision was required: which criteria the team adopted, what counts as sufficient evidence, and whether a specific article comparison was sound.

## Takeaway

AI was most useful for producing a concrete draft or implementation from explicit constraints. The team retained responsibility for the rubric, source checks, output quality, and final UI wording. Next iteration, we will save prompts as they are sent and evaluate analysis quality on a human-reviewed set of articles.
