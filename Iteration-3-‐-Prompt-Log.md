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

## Kim Seungmin — Codex (model/version not reliably recorded)

Full contribution record: [`docs/ai-collaboration/iteration-3/seungmin.md`](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-seungmin/docs/ai-collaboration/iteration-3/seungmin.md)

### From URL analysis to an article-first news app

**Prompt excerpts** (Korean; spacing normalized):

```text
우리 회의 결과 앱의 방향성이 바뀌었는데, 약간 뉴스 앱처럼 가기로 했어.
우리가 정한 여러 언론사들의 뉴스를 볼 수 있게 하고, 미리 분석을 뒤에서
돌려 놓는 거야. 사용자가 링크를 입력하게 하는 게 아니고. 이해돼?
```

```text
언론사 분석을 하는 AI 엔진까지 지금 깎을 필요는 없어. UI가 우선이야.
정치랑 사회만 해. 기사 본문은 전부 보여주고, URL 분석은 기능 자체는
남겨두되 UI에서만 없애자. 일단 분석이 끝난 기사라고 가정하고 그걸
어떻게 저장하고 보여줄지, 디비 구조를 자세히 고민해보자.
```

**AI-assisted output:** Codex drafted the product, UI, feature, and testing specifications and implemented the resulting authenticated news domain across Django, Android, and Web. The result included article/publisher storage, stored findings and cross-article comparisons, a normal news feed and Reader, saved articles, followed publishers, and server-side search.

**Human review and decision:** Seungmin kept the article, not a topic cluster, as the primary user-facing object. He repeatedly asked what each proposed table supported in the current product, removed a run-centric schema that was not yet needed, kept URL analysis only as a non-primary path, and deferred personalization and automatic ingestion. The accepted baseline is represented by commits [`0ddaa20`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/0ddaa20), [`04a3937`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/04a3937), [`9a38587`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/9a38587), and [`a5c58f9`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a5c58f9).

### Plan → reviewed specification → implementation

**Prompt sequence** (Korean; spacing normalized):

```text
일단 검색부터 하자. 그런데 바로 구현하지 말고 계획부터 세워보자.
우리 DB에 있는 보여지는 기사를 전부 검색하게 해도 효율적인가?
최근 며칠로 제한해야 하나? 장기적으로 보되 필요 이상으로 복잡하게 만들지는 마.
```

```text
그럼 검색은 백엔드에서 수행하는 거지? 프론트가 최근 기사만 가지고
있어도 전체 기사를 검색할 수 있게. 최종 검색 기능 스펙 계획을 다시
정리해봐. 개선할 부분이 더 없으면 그때 스펙을 작성하자.
```

```text
그럼 이제 구현해볼까? UI 부분도 스펙에 정리해 놓은 거 맞지?
```

**AI-assisted output:** Codex kept the first response at the planning level, separated backend and client responsibilities, and identified scaling and pagination decisions. After Seungmin approved the plan, it wrote the search specification ([`e8b2f90`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/e8b2f90)); only after a second review did it implement the Django query and Android/Web clients with tests ([`efa9c90`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/efa9c90)). The same plan/spec/implementation order was then recorded in the repository guidance and test-specification workflow ([`481dd5b`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/481dd5b)).

**Human review and decision:** Seungmin chose server-side search over filtering the client’s currently loaded articles, kept all feed-visible records searchable instead of inventing a recent-date cutoff, and excluded hidden/comparison-only records. He deferred semantic search, typo correction, suggestions, and an external search service. Later IME and filter regressions did not bypass the document: the reviewed search behavior, tests, and implementation were revised together.

### Reader and search correction loop

**Prompt excerpts** (Korean; spacing normalized):

```text
문장을 누르면 그 옆에 작은 미리보기가 뜨고, 그걸 누르면 전체 화면이 뜨는
2단계 방식이 좋을 것 같아. 읽다가 바로 다른 화면으로 가면 정신이 산만하니까,
이걸 고려해서 최선의 방식을 생각해봐.
```

```text
검색 기능 피드백: 왜 입력할 때 한글이 다 떨어져서 쳐지지? 그리고 상단
URL도 실시간으로 바뀌는데 별로야. 굳이 URL이 바뀌는 방식이어야 하나?
```

**AI-assisted output:** Codex replaced the multi-anchor Android sheet with a compact finding preview followed by explicit full comparison detail, added a single proposition-level overview above publisher pages, and added synchronized comparison navigation. For Web search it moved input to local state, respected Korean IME composition, and debounced only the completed query. Later search changes separated ordinary section navigation from search-only `All / Politics / Society` filters.

**Human review and decision:** These changes were driven by repeated use on the connected phone and deployed Web app. Seungmin rejected full detail for findings without comparison evidence, the return of a stale preview after closing detail, repeated broad explanations on every publisher page, gesture-instruction clutter, URL updates while typing, and result-count badges that changed tab width or hid Society. Evidence includes [`93416e9`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/93416e9), PR [#77](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/77), [`74f1d47`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/74f1d47), and [`c038d60`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/c038d60).

### Specification-driven build and six-story release smoke

**Prompt/context excerpt:**

```text
- HE 기반 UI 수정 2~3개
- 최종 main build/test/APK, 6기사 smoke test
- iteration-3-demo branch + README + demo video

수업 공지는 key functionality의 success criteria를 명확히 정의하고 accuracy,
success rate, latency 같은 근거를 수집하라고 한다. 영상은 내가 찍을 테니
촬영 플로우를 정리하고, 나머지는 우리에게 필요한 필수적인 것만 체계적으로 해줘.
```

**AI-assisted output:** Codex drafted and froze the six-story smoke specification before execution, added a read-only API projection script, ran the deterministic suites, prepared the APK/demo branch, and recorded exact commits and limitations. The November 5 candidate passed Django 381, Web 25, Android JVM 84, API smoke 6/6, and installed Reader smoke 6/6. The November 6 deterministic rerun passed Django 381, Web 27, Android JVM 84, lint/build, and all enforced coverage gates; the live six-story smoke was not rerun and was not represented as if it had been.

**Human review and decision:** Seungmin approved the fixed cases and observable criteria before the run, checked the evolving Android experience, and recorded the demo. He required the report to distinguish automated implementation checks, six-story integration smoke, HE usability findings, and human semantic evaluation. A clean environment subsequently exposed an undeclared direct `httpx` dependency; the dependency was fixed rather than weakening or skipping the 12 failing tests. Evidence: [`ff16cd1`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ff16cd1), [`409074e`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/409074e), and PR [#87](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/87).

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
