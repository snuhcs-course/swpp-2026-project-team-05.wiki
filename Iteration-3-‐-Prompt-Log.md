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

**Consolidated prompt from the actual sequence** (Korean):

```text
팀 회의 결과에 따라 FrameLESS를 URL 입력형 분석 도구에서 기사 중심
뉴스 앱으로 전환하려고 한다. 사용자는 정치·사회 기사의 전문을
일반 뉴스 앱처럼 읽고, 해당 기사에 미리 저장된 분석을 추가 레이어로
확인해야 한다.

이번 이터레이션에서는 자동 수집·개인화·분석 엔진 고도화를 제외하고,
인증된 사용자, 기사/언론사, 저장된 finding·교차 기사 근거, 피드·Reader에
필요한 핵심 도메인과 API 경계를 먼저 설계해줘. 기존 URL 분석은 남겨두지만
기본 UI에서는 제외한다. 향후 확장성은 유지하되 현재 사용하지 않는
추상화와 테이블을 미리 추가하지는 마.
```

**AI-assisted output:** Codex drafted the product, UI, feature, and testing specifications and implemented the resulting authenticated news domain across Django, Android, and Web. The result included article/publisher storage, stored findings and cross-article comparisons, a normal news feed and Reader, saved articles, followed publishers, and server-side search.

**Human review and decision:** Seungmin kept the article, not a topic cluster, as the primary user-facing object. He repeatedly asked what each proposed table supported in the current product, removed a run-centric schema that was not yet needed, kept URL analysis only as a non-primary path, and deferred personalization and automatic ingestion. The accepted baseline is represented by commits [`0ddaa20`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/0ddaa20), [`04a3937`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/04a3937), [`9a38587`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/9a38587), and [`a5c58f9`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a5c58f9).

### Plan → reviewed specification → implementation

**Consolidated plan/spec/implementation prompt sequence** (Korean):

```text
글로벌 기사 검색을 추가하려고 한다. 아직 스펙이나 코드를 작성하지 말고,
먼저 검색 주체, feed-visible corpus, 일치 필드·정렬, excerpt, filter,
pagination/cursor, Android·Web 상태 관리와 장기 확장 경로를 비교해줘.
클라이언트에 로드된 기사나 임의의 최근 기간으로 검색 범위를 제한하지 말고,
현재 규모에 불필요한 semantic search·외부 검색 인프라를 도입하지는 마.
```

```text
검색은 백엔드가 전체 feed-visible corpus를 담당하고, 클라이언트는 현재 로드된
페이지와 무관하게 결과를 요청하는 구조로 하자. 설계를 다시 점검한 뒤
product·UI·test specification을 작성해줘. precondition, postcondition, 오류·경계
케이스, non-goal, 검증 방법을 포함하고 아직 구현은 시작하지 마.
```

```text
검토한 스펙을 기준으로 Django API, Android, Web, 테스트와 문서를 함께
구현해줘. 테스트 oracle은 현재 구현이 아니라 스펙에서 가져오고, 충돌이
발견되면 임의로 코드에 맞추지 말고 먼저 보고해줘.
```

**AI-assisted output:** Codex kept the first response at the planning level, separated backend and client responsibilities, and identified scaling and pagination decisions. After Seungmin approved the plan, it wrote the search specification ([`e8b2f90`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/e8b2f90)); only after a second review did it implement the Django query and Android/Web clients with tests ([`efa9c90`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/efa9c90)). The same plan/spec/implementation order was then recorded in the repository guidance and test-specification workflow ([`481dd5b`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/481dd5b)).

**Human review and decision:** Seungmin chose server-side search over filtering the client’s currently loaded articles, kept all feed-visible records searchable instead of inventing a recent-date cutoff, and excluded hidden/comparison-only records. He deferred semantic search, typo correction, suggestions, and an external search service. Later IME and filter regressions did not bypass the document: the reviewed search behavior, tests, and implementation were revised together.

### Reader and search correction loop

**Consolidated correction prompts from the actual sequence** (Korean):

```text
현재 Android Reader의 multi-anchor sheet는 중간 높이에서 흔들리고 기사 읽기를
방해한다. 분석 표현 선택 → compact preview → 명시적인 전체 비교 action의
2단계 흐름으로 재설계해줘. 비교 근거가 없으면 preview에서 완결하고,
전체 화면을 닫으면 preview까지 해제하되 기사 스크롤 위치는 유지해야 한다.
```

```text
Web 검색에서 한국어 IME 조합 중인 문자가 즉시 제출되어 입력이 분리된다.
입력은 local state로 관리하고 composition 종료 후 최종 검색어만 debounce하며,
키 입력마다 URL을 수정하지 않도록 수정해줘. 원인 설명과 한국어 IME 회귀
테스트를 함께 추가해줘.
```

**AI-assisted output:** Codex replaced the multi-anchor Android sheet with a compact finding preview followed by explicit full comparison detail, added a single proposition-level overview above publisher pages, and added synchronized comparison navigation. For Web search it moved input to local state, respected Korean IME composition, and debounced only the completed query. Later search changes separated ordinary section navigation from search-only `All / Politics / Society` filters.

**Human review and decision:** These changes were driven by repeated use on the connected phone and deployed Web app. Seungmin rejected full detail for findings without comparison evidence, the return of a stale preview after closing detail, repeated broad explanations on every publisher page, gesture-instruction clutter, URL updates while typing, and result-count badges that changed tab width or hid Society. Evidence includes [`93416e9`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/93416e9), PR [#77](https://github.com/snuhcs-course/swpp-2026-project-team-05/pull/77), [`74f1d47`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/74f1d47), and [`c038d60`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/c038d60).

### Specification-driven build and six-story release smoke

**Consolidated release/evidence prompt from the actual sequence:**

```text
이번 릴리스에서 HE 후속 UI 수정, 최종 main test/lint/build/APK, 대표
6기사 production API + 설치된 Reader smoke, demo branch/README/녹화 준비를 담당한다.

수업 공지에 따라 success criteria를 실행 전에 고정하고, 각 결과에 commit,
CI run, environment, APK hash와 limitation을 남겨줘. deterministic CI, integration smoke,
HE usability, AI semantic quality evaluation을 분리하고, 실패 후 기준을 낮추지 마.
데모 영상은 내가 녹화할 테니 촬영 흐름만 제안하고 영상을 test oracle로 대체하지 마.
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
