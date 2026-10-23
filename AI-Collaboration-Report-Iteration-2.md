# AI Collaboration Report – Iteration 2

**Team:** Team 5 — FrameLESS · **Period:** October 10–23, 2026 · **Contributors:** Lee Jinsol, Heo Junseo, Doh Seoyeong, Kim Seungmin

## Where AI Was Used

During Iteration 2, we used ChatGPT/Codex, Claude, and Claude Code for rubric work, Reader and requirements drafts, and the v2 pipeline. Seoyeong used Claude Opus 5.5 for rubric drafts, Reader prototypes, and the first Design draft. Junseo used Claude Code with Opus 5.5 to build the Python pipeline and offline checks. Jinsol used ChatGPT/Codex and Claude for Reader states and requirements; Seungmin used Codex for backend integration, the full-text Reader, and latency diagnosis. Jinsol’s and Seungmin’s saved notes do not identify model versions.

We made the product decisions ourselves: which rubric categories to use, whether a passage had enough evidence for a mark, and what wording to show readers. We treated AI output as a draft and did not retain the early fact/perspective or political-color judgments. The current Reader uses A–G expression marks and I1 evidence; I2–I5 remain in the older comparison path.

## Prompt History

The linked [Iteration 2 Prompt Log](Iteration-2-Prompt-Log) collects examples from the available records. It marks which text is verbatim, which is a summary, and which was reconstructed. Jinsol’s notes contain prompt summaries, and Seungmin’s original Reader-spec prompt was lost; the reconstruction is not presented as a quotation.

## What AI Did Well

Specific rules made the output easier to check. Junseo’s notes report 28 offline error-handling checks, 17 rubric regression checks, and a URL/offset audit of 16 articles and 260 cached sentences. The Reader added full-text alignment and source-linked A–G/I1 evidence ([b3d8b5c](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/b3d8b5c)). Later changes overlapped source analysis with candidate verification and reduced follow-up work ([903a7c6](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/903a7c6), [537cd36](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/537cd36)). They reduced repeated work, but did not prove comparison accuracy or meet the 120-second target.

## Hallucinations / Errors

An early prototype colored sentences as fact, conservative perspective, or liberal perspective and assigned 0–100 scores. The scores had no validated basis. Seoyeong asked how they were calculated; the team dropped the colors and scores and moved to a cited rubric. In a real-article run, Junseo found that the analysis had joined two separate facts into one claim and brought in a separate point about protecting the actor that was outside the article’s main event. Reading the claims against the article exposed both problems. The team split the facts and added a scope check against the title and lead ([Seoyeong’s notes](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-seoyoung/docs/ai-collaboration/iteration-2/seoyoung.md), [Junseo’s notes](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-junseo/docs/ai-collaboration/iteration-2/junseo.md)).

## Prompt Revisions

The first prototype request asked for fact/perspective labels and colors. After questioning the scores, Seoyeong supplied the team’s criteria and asked for sources to be cited. In a separate implementation prompt, Junseo specified exact marker and baseline quotations, the direct-quote rule, and when to withhold a score. This gave the pipeline concrete checks instead of asking it to invent a judgment. The Prompt Log includes the saved wording and identifies its source.

## Manual Fixes and Why

We removed unsupported scores, split claims that combined two facts, and added a title-and-lead scope check. Incomplete evidence stays withheld rather than being treated as no difference. Because the Reader omits the older path’s 0–2 markedness, baseline, and target fields, this report covers only its A–G categories and evidence. Seungmin compared timings and live results before keeping latency changes. Human review still sets the rubric and judges each comparison.

## Takeaway

Next iteration, we will save prompts when they are sent, agree on the output contract before replacing a pipeline stage, and evaluate the analysis on a human-reviewed set of articles.
