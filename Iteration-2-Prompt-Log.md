# Iteration 2 – Prompt Log

Back to: [AI Collaboration Report – Iteration 2](AI-Collaboration-Report-Iteration-2)

This page records representative inputs and notes on the corresponding outputs and human edits. It is not a transcript of every AI interaction. Text marked **verbatim** is copied from a saved interaction or contribution record. Text marked **summary** is not an exact prompt. Seungmin’s missing Reader-spec wording is a reconstruction and must not be read as the original prompt.

## Lee Jinsol — ChatGPT/Codex and Claude

Source: [Jinsol’s Iteration 2 contribution note](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-jinsol/docs/ai-collaboration/iteration-2/jinsol.md).

The source note labels these examples **Prompt summary**, not verbatim prompts. One summary asks for a mobile Reader that presents A–G expression marks and I1 evidence states with source-linked comparison passages, with withheld evidence distinguished from “no difference.” Another asks to update user stories, acceptance criteria, NFRs, and screen descriptions to match the integrated Android app. Jinsol reports manually checking the proposals against the emulator, live analysis, TA feedback, and Wiki preview. Suggestions that implied truth or neutrality judgments were changed or discarded.

## Heo Junseo — Claude Code (Claude Opus 5.5)

Source: [Junseo’s Iteration 2 contribution note](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-junseo/docs/ai-collaboration/iteration-2/junseo.md). The prompts below are recorded there as prompt text.

### A–G expression comparison

~~~text
Using the adopted A–G rubric, compare each claim's wording across the input article and the
articles selected for that claim. Python first builds sentence pairs whose wording differs and
finds reporting-verb candidates outside quotes; these are hints, not scores. The model links
pairs that state the same sub-claim, quotes the exact marker and baseline, and gives a 0–2
markedness relative to that baseline with a reason. Words inside direct quotes go to I5.
Withhold the score when there is no baseline, the propositions differ, or the reason is empty.
Do not apply P1–P6. Keep the README pipeline, call counts, and output fields.
~~~

The generated module used exact-text validation and withheld scores when a baseline or reason was missing. The team later rebuilt the Reader path; the old markedness and baseline fields were not carried into that path.

### Candidate selection and evidence checks

~~~text
Rank the NAVER candidates for each claim using only their title and description, then prefer
candidates that add a different emphasis and suppress near-duplicate titles. Fetch only the
chosen bodies, verify three bodies per model call, and record for each claim the relation and
whether the evidence is the reporter's text or a quoted speaker. If a candidate fails, refill
its slot first from bodies that were already verified, then from the next reserve candidate.
Stop at three articles or when the reserve list is empty. Never mark an unread candidate as
missing the claim.
~~~

The implemented pipeline grounded selection in fetched article bodies. Teammates later adjusted candidate counts and verification work for the production time budget.

## Doh Seoyeong — Claude (claude.ai / Claude Docs, Opus 5.5)

Source: [Seoyeong’s Iteration 2 contribution note](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-seoyoung/docs/ai-collaboration/iteration-2/seoyoung.md), which states that its prompts are verbatim.

### Literature review and rubric

~~~text
궁금한 점이, 혹시 그러면 '이러한 언어적 편향/표현의 강도'를 규정한 연구들이 있는지 알고 싶어. 가령 '언급했다'와 '강조했다'는 뉘앙스적으로 그 강도가 다르잖아. 혹은 '많은'과 '도가 지나친'은 뉘앙스적 차이(편향의 정도 차이)가 다르고.
~~~

Seoyeong then corrected the scope: the team distinguishes article-level information differences from word-level expression differences and avoids calling the project’s output “bias.” The rubric was expanded to I1–I5 and its references were labeled for verification.

### Early prototype and revision

**Before (verbatim):**

~~~text
혹시 만일, 이 두 기사를 보여주는 앱이 있는데, 방금 내가 요청한 것처럼, 각 기사에서 문장별로 팩트와 관점을 판별해서 서로 다른 색으로 하이라이트하는 앱이 있다고 하면, 혹시 이를 프로토타이핑해줄 수 있어 ? 가령 팩트면 회색, 보수쪽 관점 문장이면 연한 붉은색, 진보쪽이면 연한 파란색으로
~~~

The prototype added political colors and 0–100 perspective scores. Seoyeong asked how the scores had been decided, found that they were unsupported, and discarded them.

**After (verbatim):**

~~~text
아 다만 이 루브릭에 논문 출처도 반드시 미주로 같이 넣어줘. 추후에 논문화를 하고자 해서, 이를 위한 justification이 탄탄해야 해
~~~

The revision required a cited rubric instead of an ungrounded model judgment. P1–P6 remained proposals and were not presented as adopted criteria.

### Design Documentation

**Verbatim prompt (10-21):** “일단은 design documentation 초안 작성해줘”

Claude drafted Rev.2.0 from the repository and existing Wiki. Seoyeong compared it with the prior revision and code, restored still-valid notes that had been dropped, and pasted the final edits manually.

## Kim Seungmin — Codex

### Reader specification after the rubric meeting

**Reconstructed summary — original prompt was lost; this is not verbatim.**

~~~text
팀에서 합의한 A–G 표현 차이와 I1 근거 기준을 바탕으로 지금 화면과 연결되는 Reader UI와 요구사항을 정리해줘. 원문 기사 안에서 A–G 근거를 표시하고, 누르면 다른 기사 제목·대응 문장·카테고리·설명·원문 링크를 볼 수 있게 해줘. I1은 검토한 비교 기사에서 확인된 근거가 충분할 때만 별표로 보여주고, 자료가 부족하면 ‘차이가 없다’고 하지 말고 보류나 부분 결과로 표시해줘. 여러 비교 기사를 오가며 확인할 수 있게 하고, 사실 여부·중립성·정치 성향 점수는 만들지 마. 지금 Android 구현과 요구사항/API 응답 필드가 맞는지도 확인해줘.
~~~

The reconstruction is supported by the Iteration 2 Requirements & Specifications and commits [b3d8b5c](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/b3d8b5c), [acc28ab](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/acc28ab), and [d65d8e9](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/d65d8e9). It describes the intended constraints, not an exact transcript.

### Pipeline performance diagnosis and analysis quality

**요청 내용 정리:** 현재 분석이 오래 걸리는 이유를 추측으로 넘기지 말고, 인수인계 자료와 코드 흐름을 함께 살펴 파이프라인의 각 단계가 하는 일과 지연이 생기는 지점을 설명하도록 했다. 이어 실제 추론 비용을 확인하고, 분석 품질을 떨어뜨리지 않으면서 대기 시간을 줄일 수 있는 방안을 제안하도록 요청했다. Reader 결과도 직접 확인해 A–G 표현 근거와 I1 별표가 함께 나타나는 사례를 살펴보고 싶다고 했다. 그런 사례가 충분히 보이지 않으면 분석 기준을 바꾸지 않은 채 다른 기사를 적용하거나 분석을 다시 실행해 결과를 비교하도록 했다. 개선은 필요하면 근본적인 구조 변경까지 검토하되, 팀이 합의한 루브릭과 전체 파이프라인의 논리는 유지하도록 했다. 결과를 정리할 때는 실제 측정과 실행 결과를 근거로 삼고, 아직 남은 품질과 속도 한계도 함께 설명하도록 했다.

**실제 후속 작업:** 단계별 지연과 Reader에 표시된 결과를 확인한 뒤, 후보 검증 횟수에 상한을 두고 일부 분석 작업을 겹쳐 실행하며 부분 결과를 처리하는 방식을 조정했다([903a7c6](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/903a7c6), [537cd36](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/537cd36), [df5e5d8](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/df5e5d8), [ac32777](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ac32777)). 이 변경은 반복되는 후속 작업을 줄였지만, 모든 기사에서의 비교 정확성이나 120초 응답 목표 달성을 입증한 것은 아니다. 비교가 적절한지, 화면에 제시된 근거가 표시를 뒷받침하는지는 사람이 원문과 대조해 판단해야 했다.

### AI-assisted development reflection

**요청 내용 정리:** Iteration 2 발표 자료에 AI 협업 과정을 정리할 수 있도록, A–G 표현 범주를 구분하는 관련 연구를 검토하고 결과를 팀에 공유한 뒤 논의를 거쳐 기준을 확정한 흐름을 설명해 달라고 요청했다. 확정된 기준에 따라 LLM 파이프라인 설계안을 제안하고, 사람이 이를 검토한 뒤 구현하도록 했다. 구현 후에는 처리 시간을 측정하고 단계별 오류를 확인해 분석 품질과 속도를 함께 개선한 과정도 포함하도록 했다. 다만 현재 모든 기사에서 완전하고 일관된 결과가 보장되지는 않으므로, 파이프라인과 결과를 사람이 충분히 이해하고 검토하며 필요한 구조 변경에도 참여해야 한다는 점을 남은 과제로 정리했다. CI를 통한 검증은 실제 설정과 실행 기록을 확인해, 확인된 결과와 미완료 항목을 구분해 기술하도록 했다.

**CI evidence:** [Verify run #145](https://github.com/snuhcs-course/swpp-2026-project-team-05/actions/runs/39573353749) checked commit `07586b0` on 21 October 2026. Django configuration checks and all 314 Django tests passed. The backend coverage gate did not pass: endpoint and adapter coverage was 79.0%, below the 85% target. Android compilation stopped in `AnalysisViewModelTest.kt`, so Android tests, lint, and APK packaging did not complete. CI therefore provided useful checks and exposed remaining gaps; it does not support saying that every check passed.
