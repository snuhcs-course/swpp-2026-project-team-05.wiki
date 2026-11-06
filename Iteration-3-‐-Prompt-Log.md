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

**Consolidated prompt from the actual sequence** (Korean; conversational tone preserved):

```text
팀 회의 결과 앱 방향이 좀 바뀌었어. 이제는 URL을 직접 넣는 도구보다 여러
언론사의 기사를 뉴스 앱처럼 보고, 선택한 기사에 미리 분석된 결과가 같이
보이는 방식으로 가려고 해.

일단 이번에는 자동 수집·개인화까지 다 하지 말고, 인증된 사용자,
기사·언론사, 저장된 finding과 다른 기사 근거, 피드·Reader에 필요한 핵심
구조부터 정리해봐. URL 분석은 남겨두되 기본 UI에서만 빼자. 확장성은
있어야 하지만 괜히 지금 안 쓰는 테이블까지 만들지는 말고 적당히 robust하게 가자.
```

**AI-assisted output:** Codex drafted the product, UI, feature, and testing specifications and implemented the resulting authenticated news domain across Django, Android, and Web. The result included article/publisher storage, stored findings and cross-article comparisons, a normal news feed and Reader, saved articles, followed publishers, and server-side search.

**Human review and decision:** Seungmin kept the article, not a topic cluster, as the primary user-facing object. He repeatedly asked what each proposed table supported in the current product, removed a run-centric schema that was not yet needed, kept URL analysis only as a non-primary path, and deferred personalization and automatic ingestion. The accepted baseline is represented by commits [`0ddaa20`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/0ddaa20), [`04a3937`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/04a3937), [`9a38587`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/9a38587), and [`a5c58f9`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a5c58f9).

### Plan → reviewed specification → implementation

**Consolidated plan/spec/implementation prompt sequence** (Korean; conversational tone preserved):

```text
일단 다음 기능은 기사 검색으로 하자. 근데 바로 스펙이나 코드부터 쓰지 말고
계획부터 세워보자. DB에서 실제로 보여주는 기사는 다 검색해야 할 것 같은데,
프론트에 지금 로드된 것만 필터링하면 안 되는 거 맞지?

백엔드·클라이언트 역할, 제목·언론사·본문 일치, 정렬, excerpt, filter,
pagination과 Android·Web 상태를 어떻게 할지 정리해봐. 나중 확장 경로는 보되
지금부터 semantic search나 별도 검색 서비스까지 넣지는 말고.
```

```text
오케이. 그럼 백엔드가 전체 feed-visible corpus를 담당하는 구조로 가자.
query 정규화, 일치 우선순위, 숨김/comparison-only 기사 제외, cursor 무결성,
검색 종료 후 기존 피드 복원까지 빠진 게 없는지 한 번 더 보고, 괜찮으면
product·UI·test 스펙을 작성해줘. 아직 구현은 하지 말고 스펙까지만 가자.
```

```text
오케이, 스펙은 이 정도면 괜찮은 것 같아. 이제 Django API, Android, Web,
테스트와 문서까지 함께 구현하자. 테스트는 지금 코드에 맞추지 말고
방금 검토한 스펙을 기준으로 하고, 스펙과 충돌하는 게 나오면 먼저 알려줘.
```

**AI-assisted output:** Codex kept the first response at the planning level, separated backend and client responsibilities, and identified scaling and pagination decisions. After Seungmin approved the plan, it wrote the search specification ([`e8b2f90`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/e8b2f90)); only after a second review did it implement the Django query and Android/Web clients with tests ([`efa9c90`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/efa9c90)). The same plan/spec/implementation order was then recorded in the repository guidance and test-specification workflow ([`481dd5b`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/481dd5b)).

**Human review and decision:** Seungmin chose server-side search over filtering the client’s currently loaded articles, kept all feed-visible records searchable instead of inventing a recent-date cutoff, and excluded hidden/comparison-only records. He deferred semantic search, typo correction, suggestions, and an external search service. Later IME and filter regressions did not bypass the document: the reviewed search behavior, tests, and implementation were revised together.

### Reader and search correction loop

**Consolidated correction prompts from the actual sequence** (Korean; conversational tone preserved):

```text
지금 Reader 하단 시트가 중간 높이 근처에서 워블하고, 문장 하나 눌렀다고
바로 큰 화면이 뜨는 것도 정신사나워. 문장을 누르면 작은 preview가 먼저 뜨고,
거기서 더 보기를 눌렀을 때만 전체 비교 화면이 열리는 2단계로 가보자.
비교 기사가 없으면 preview에서 끝나고, 전체 화면을 닫으면 preview도 다시
뜨지 않게 하되 기사 스크롤 위치는 유지해줘.
```

```text
검색을 해보니 한글이 조합되기도 전에 요청이 나가서 글자가 따로 쳐져.
키를 누를 때마다 URL이 바뀌는 것도 굳이 필요한지 모르겠어. 입력값, 실제 검색어,
URL 상태를 분리하고, composition이 끝난 최종 검색어만 debounce하자.
본질적인 원인을 고친 뒤 한국어 IME 회귀 테스트도 넣어줘.
```

**AI-assisted output:** Codex replaced the multi-anchor Android sheet with a compact finding preview followed by explicit full comparison detail, added a single proposition-level overview above publisher pages, and added synchronized comparison navigation. For Web search it moved input to local state, respected Korean IME composition, and debounced only the completed query. Later search changes separated ordinary section navigation from search-only `All / Politics / Society` filters.

**Human review and decision:** These changes were driven by repeated use on the connected phone and deployed Web app. Seungmin rejected full detail for findings without comparison evidence, the return of a stale preview after closing detail, repeated broad explanations on every publisher page, gesture-instruction clutter, URL updates while typing, and result-count badges that changed tab width or hid Society. Evidence includes [`93416e9`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/93416e9), PR [#77](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/77), [`74f1d47`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/74f1d47), and [`c038d60`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/c038d60).

### Specification-driven build and six-story release smoke

**Consolidated release/evidence prompt from the actual sequence** (conversational tone preserved):

```text
이번에 내가 마무리할 범위는 HE UI 수정, 최종 main test/lint/build·APK,
대표 6기사 smoke, demo branch·README·녹화 준비야. 그냥 '테스트 많이 했다'로
쓰지 말고 success criteria를 실행 전에 먼저 고정하자.

6개 기사를 왜 골랐는지, 뭐를 보는지, 뭐가 pass/fail인지 먼저 쓰고 시작해.
실패하면 기준을 낮추지 말고 원인을 고친 뒤 다시 돌리자. CI, API/Reader smoke,
HE 사용성, AI 분석 품질 평가는 서로 증명하는 게 다르니까 나눠서 기록하고,
commit·CI run·APK hash·environment·limitation까지 남겨줘. 영상은 내가 찍을 테니
촬영 흐름만 정리하고 영상을 test oracle로 대체하지는 말고.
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
