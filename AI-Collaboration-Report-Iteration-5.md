# AI Collaboration Report – Iteration 5

**Team:** Team 5 — FrameLESS · **Period:** November 21 – December 4, 2026 · **Contributors:** Lee Jinsol, Heo Junseo, Doh Seoyoung (PM), Kim Seungmin

## Where AI Was Used

- **Heo Junseo** used Claude Code (Opus 5.5) for four things: several outlets per highlight, the "이 기사의 시각" view card, telemetry with the ONE Store release, and data cleanup. He also used Opus inside his offline scripts.
- **Kim Seungmin** used Codex for the Reader's tap behavior, images, caching, authentication, the reciprocal-data repair, and the publisher directory.
- **Lee Jinsol** used ChatGPT/Codex and Claude to sort UAT feedback and to draft two PRs that are still open (#144, #150).
- **Doh Seoyoung** used Claude for PM work: the TA deck, the alpha notice, the alpha feedback tracker, meeting logs, and a list of testing gaps.

**Deliberately not used.** People ran and scored the 11/30 alpha test: 4 testers, 20/20 scenarios, mean SUS [76.3](https://docs.google.com/spreadsheets/d/1plC3651gxnpU3YBc_uMQ7_2s5A5JSP1W2W0dU7i33dU/edit?usp=drivesdk). Tester quotes were copied word for word, never rewritten. Ground truth for the analysis was never produced by AI. Product decisions were made by the team.

## Prompt History

The [[Iteration 5 Prompt Log](https://claude.ai/chat/Iteration-5-Prompt-Log)](Iteration-5-Prompt-Log) has one representative prompt from each member, with the output and how it was checked. Junseo's and Seoyoung's prompts are verbatim. Jinsol's and Seungmin's are labeled as edited reconstructions in their notes.

## What AI Did Well

- **More comparisons per highlight.** Before the change, 96% of highlights had only one comparison. Comparisons per highlight went from 1.00 to 1.72 across 82 events.
- **Repeatable checks.** Every quoted phrase is checked against the stored article. A second blind Opus call agreed on the article's focus 93.1% of the time (486/522).
- **Reciprocal repair.** Codex traced missing explanations to comparisons stored in one direction only. [[#142](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/142)](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/142) added 917 return comparisons, kept the original rows, and a second run proposed nothing.
- **Feedback tracker.** All 22 alpha items were tracked against merged PRs. By 12/4, 12 were done and 3 partly done.

## Hallucinations / Errors

- **Invented text.** Phrases labeled "reporter's evaluation" were not in the articles (0/11 found). They were the model's own paraphrases, so the field was removed.
- **A label that took sides.** A three-way stance label gave straight news a position. It was replaced by "focus".
- **Numbers up, quality down.** To keep counts high, the pipeline kept borderline pairs. Alpha testers noticed, and 175 pairs were removed.
- **Misread data.** A passage that was only being compared was taken for a finding of its own.
- **Broken patch.** One patch was corrupt; `git apply --check` caught it.
- **Stale facts.** The first alpha notice had six outdated facts. The TA deck showed an Iteration 3 score (77%) as if it were current.

## Prompt Revisions

- **Stance label → focus.** Junseo first asked for a 우호적 / 중립 / 비판적 label. He changed the request to *"그래서 뭘말하고 싶은거고 이기사가 뭘집중하는지로 하고 싶은데"*, so the view card now shows focus and has no verdict.
- **Any difference → noticeable difference.** He also asked for only the differences a reader would feel. His example: "실언을 했다 vs 전했다" counts, "아장아장 걸었다 vs 걸었다" does not.
- **Deck scope.** Seoyoung cut the TA deck to feature names only, then asked whether old metrics belonged in it. After that, each metric was labeled with when it was measured.

## Manual Fixes and Why

- **Reviewing diffs and building locally.** Jinsol applied and built her patches on her own machine. Both PRs stay marked as drafts, not merged.
- **Before writing to the DB.** Seungmin required a plan, a backup and a rollback rehearsal.
- **Tracker status.** An item was marked done only when its PR was merged. Email sign-up and Google/Kakao sign-in stay "implemented, live check pending".
- **Not yet done.** Junseo's PRs were merged after CI without a teammate's review, and the shared DB was edited directly (with backups). There are still no human labels for the pairs shown in the app, so LLM–human agreement, which the TA asked for on 11/25, has not been measured.
- **AI markers.** Comments marking AI-assisted code exist only in the Iteration 2 server modules. Files changed in Iteration 5 do not have them yet.

## Takeaway

Specific, checkable rules worked better than open requests. Examples are "quoted text must be in the article", "a tap opens the comparison" and "done means merged". For the final iteration, we will label a sample of the pairs shown in the app with two people, measure LLM–human agreement, and review every PR before merging.