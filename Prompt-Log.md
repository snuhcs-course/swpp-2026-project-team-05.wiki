# Prompt Log

## Iteration 1

Back to: [AI Collaboration Report](AI-Collaboration-Report)

Outcome legend: ✅ used as is · ✏️ used with edits · ❌ discarded · 📖 reference only (not in a deliverable)

## 도서영 (Claude, claude.ai)

### [도서영, 10-05 ~ 10-06] Design Documentation
- **Prompts (in order):**
  1. "프로젝트 폴더에서 'Requirements & Specifications / Design Documents' guideline 내용 정리해서 알려줘"
  2. "그럼 지금 이 두 문서에 대하여, 작성해야 하는 투두들이 뭔지 정리해줘"
  3. (Iteration 1 announcement pasted) "--- 10.09.까지 해야 하는 내용이야. 이때까지 해야 하는 내용을 정리해줘"
  4. "좋아. 나는 이 중 이 부분을 작성해야 해. 도와줘"
  5. "혹시 project proposal도 제공을 해주는 것이 이 문서 작성에 도움이 되나 ?" → "반영해줘"
  6. "근데 혹시 이 콘텐츠 개요가 1~5번으로 짜여진 게, 혹시 guideline을 기반으로 한 거야 ?"
  7. (Wiki render error pasted as a comment) "이 부분에서 에러가 났어: … Parse error on line 10 …"
  8. "혹시 지금 방금 작성했던 버전에서, 'discussion을 해야 하는 미완의 영역'들이 무엇인지 정리해서 알려줘. 나와 팀원들의 최종 컨펌이 필요한 부분들"
- **Outcome:** ✏️ Draft of the whole Design Documentation page; 18 open items listed for team confirmation.
- **Edit notes:**
  - Draft 1 used the initial proposal as the baseline → rewritten after the Final Proposal was provided (prompt 5). Added a Neutrality Criteria section (now §2.7) in response to TA feedback.
  - Claude removed two of its own unsupported claims before sending ("Full flow works on the emulator and Galaxy S23", "major Korean outlets").
  - Mermaid `;` bug fixed and checked with mermaid@11 (prompt 7).
- **Hallucination?** Yes: deployment history "Cloud Run → EC2 → Render → Vercel" omits the first Render attempt (actual: [`497996f`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/497996f) → [`49d244c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/49d244c)/[`4c11e37`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/4c11e37) → [`6d8211d`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/6d8211d) → [`ebdd45c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ebdd45c) → [`47670a8`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/47670a8)).
- **Evidence:** Wiki `Design-Documentation` (Rev.1.0), commits listed above.

### [도서영, 10-06 ~ 10-07] TA meeting slides
- **Prompts (in order):**
  1. "나는 지금 팀프로젝트 meeting 발표 자료를 만들어야 해. 혹시 'TA meeting'에 대해 프로젝트 폴더에 나와있는 자료가 있는지 확인해줘"
  2. (Slack notice pasted) "혹시 이 자료 만드는 것을 도와줄 수 있나"
  3. "일단은 다이렉트로 구글 슬라이드에 넣지 말고, 텍스트만 먼저 readme 파일로 줘. 몇 번 더 핑퐁하고나서 최종 슬라이드에 들어갈 것들이 정해질 거 같아서."
  4. "일단 우리 팀의 깃헙 링크를 줄테니 확인해봐, 얻을 수 있는 것들은 다 확인하도록: https://github.com/snuhcs-course/swpp-2026-project-team-05"
  5. "혹시 이 연결을 하게 되면 바로 깃헙 푸시도 가능해져 ? 그건 좀 우려스러워서" → read-only access only
  6. "방금 프로젝트에 'proposal history' md 파일을 올려두었어. 이걸 읽어보고, 'final proposal 및 이에 대한 feedback'을 기준으로 슬라이드에 추가해야 할 부분들을 보완해줘"
  7. "현재 깃헙 레포를 바탕으로, meeting 발표 슬라이드 내용 다시 한번 작성해줄래"
  8. "이 템플릿 기준으로 재구성해줘. 지금은 구성이 약간 다른 거 같아서"
  9. (comment on Discussions item 2) "이게 TA의 어떤 피드백이었어 ?"
- **Outcome:** ✏️ Slide text v0.1 → v1.1; Google Slides filled by hand. [CONFIRM]
- **Edit notes:** v0.3 added a slide not in the template → fixed by prompt 8. Discussions item 2 mixed TA feedback with Claude's suggestion → caught by prompt 9.
- **Hallucination?** Yes: v0.2/v0.3 stated deployment as "Render → EC2 → Cloud Run → Vercel" (reversed). v0.2 also said the demo flow was "실제 동작 확인됨" based only on reading code.
- **Evidence:** TA meeting slides (10-07), branch list (`iteration-1-demo`, `docs/ai-report-jinsol`).

### [도서영, 09-29 ~ 10-04] Daily Standup Meeting Log prompt
- **Prompts (in order):**
  1. "혹시 여기서 'daily standup meeting log'는 뭐야"
  2. "알겠어. 그럼 매번 내가 줌 미팅 속기록을 제공해주면, 이를 바탕으로 이 Daily standup meeting log를 작성해줘. 형식은 너가 제공해준대로 하면 될 거 같아. 깃에 올려야 하니 그 점까지 고려해서 작성해주면 좋겠어. 이해돼 ?"
  3. "이거를 매번 다른 LLM을 이용해서 meeting log를 작성할 거 같아. 따라서 이를 위한 LLM prompt를 작성해줘."
  4. "근데 혹시 이거를 사람별로 하는 게 아니라, '프론트엔드 / 백엔드 / LLM 기능'으로 작성할 수 있어 ?"
  5. "혹시 이 링크에 접속이 가능하니: https://github.com/snuhcs-course/swpp-2025-project-team-16/wiki/Daily-Standup-Meeting-Log 이렇게 매우 간단하게 작성하면 될 거 같아"
  6. "일단 좋아. 다만 한 가지 궁금한 점이 있는데, 혹시 속기록에 참가자 이름이 안 명명되어 있고 '참가자 1' / '참가자 2' 이런 식으로 되어있는 경우, 혹시 대화 내용만으로 누가 누구인지(e.g., 참가자 1이 '홍길동'이다) 유추할 수 있어 ?"
  7. "이건 어떻게 쓰는 거야"
  8. "이 부분은 내가 애초에 속기록 제공할 때 사람 실명으로 제공해줄 거 같아서, 굳이 transform 안 해도 될 거 같아"
- **Outcome:** ✅ Final short prompt (Korean output, Frontend / Backend / LLM sections). [CONFIRM: which LLM runs it, and whether logs are in the Wiki yet]
- **Edit notes:** Prompt went through four versions: per-person English table → per-area table → simple format copied from a 2025 team → name mapping removed.
- **Hallucination?** Partly: Claude first suggested Otter for transcripts, then found that Otter does not support Korean and corrected itself (recommended CLOVA Note).

### [도서영, 10-06] Proposal history file
- **Prompt:** "다음의 파일들을 단일의 .md 파일로 만들어줘: 순서대로 다음과 같아: * initial proposal * feedback to the initial proposal * final proposal * feedback to the final proposal"
- **Outcome:** ✅ `FrameLESS_Proposal_History.md`, later used as context for the Design Doc and slides.

### [도서영, 09-25 ~ 10-04] Guideline lookups (📖 reference only)
- "혹시 이 프로젝트 파일의 내용들 중 'task breakdown & scheduling'에 대한 내용이 있는지 파악해보고, 있다면 어떤 파일에 나와있는지, 뭐라고 나와있는지 설명해줘"
- "혹시 제출 형식이 어떻게 돼 ? 각각 pdf인지 뭔지"
- "프로젝트 파일 상에서 두 개의 guidelines pdf 읽고 뭐 적어야 하는지 알려줘"
- "혹시 팀프로젝트 관련 내용 중에서 'repo에 docs wiki 업로드' 관련 내용이 안내된 게 있는지 프로젝트 폴더에서 찾아봐서 알려줘"
- "예시 링크 정리해줘"
- "혹시 Design documentation과 Requirements & Specifications의 guidelines에서, '어떤 필수 기술 사항'들이 있는지 알려줘"
- **Outcome:** 📖 Used to plan our work; no AI text copied into deliverables.

---

## Pre-iteration (proposal phase, 09-16 ~ 09-25) — [TEAM: include in report or not]

### [도서영, 09-16 ~ 09-22] Topic, proposal draft, prototype
- **Prompts (selected):**
  - "그러면 실제 주제를 정하고자 해. '실생활의 문제를 타겟/해결'한다는 차원에서, 타겟 유저가 반드시 함께 지정되어야 해. 어떤 주제들이 좋을지 브레인스토밍해봐. '어떤 문제' / '어떤 타겟 유저' / '어떤 솔루션' 의 포맷이어야 해"
  - "여기서 내 담당은 'motivation'과 'main features'야. 작성을 도와줄 수 있어 ?"
  - "혹시 지금 내가 대강 이야기한 이 내용을 바탕으로, 웹 프로토타이핑을 해봐줄 수 있어 (우리가 실제로 만들어야 하는 건 안드로이드 앱이긴 하지만)"
  - "이거는 그냥 내가 혼자 생각해본 방법이고, 더 나은 방법이나 관련 알고리즘이 있다면 그거 써도 돼"
  - "노파심에, motivation과 main features 모두 일전에 올려준 instruction에 잘 부합하는 내용이지 ? (평가 기준 등)"
  - "혹시 여기서 만든 프로토타입을 나이브하게 앱 프론트엔드로 구현해볼 수 있어 ?"
- **Outcome:** ✏️ Motivation and Main Features in the initial proposal are based on Claude's English drafts (atomic-claim extraction, cross-document clustering, entailment check). Web mock-up and Compose code were reference only.
- **Edit notes:** I proposed using subjectivity classification for single-article event extraction ("그러게 이게 그 처음에 기사 넣어줘서 그 특정 기사로부터 '이벤트 추출'할 때 이 모델들 쓰면 좋을 거 같아…"), and Claude adopted it. Claude warned that live news retrieval was the main feasibility risk. Compose code was never built or run ("실제 빌드·실행 검증은 못 했으니").

### [도서영, 09-22] Reflecting TA feedback on the initial proposal
- **Prompts:**
  1. "그럼 이 피드백들을 프로포절에 어떻게 반영하면 좋을지 제안해줘봐"
  2. "그럼 일단 .md 파일로, 프로포절 개정본 작성해줄래 ? 그 이후에, 반영된 부분에 대하여 '기존 프로포절 / 피드백 / 어떻게 반영' 이 세 가지 내용을 표로 정리해줘"
  3. "혹시 한국어 버전을 기준으로, 너가 적은 부분들이 실제 출처가 있는지, 직접 인용 방식으로 알려줘. 가령 groundnews와 옥소폴리틱스 내용이나, 기존 프로포절에 있는 내용 등."
  4. "혹시 그럼 이 부분은 나무위키 등의 웹 서치를 통해 다시 확인해줄 수 있어 ? 내가 직접 서비스 사용을 해보기도 할 거긴 한데, 일단 좀더 자료 서치가 필요할 거 같아서"
- **Outcome:** ✏️ Revised proposal draft (`FrameLESS_Proposal_v2.md`).
- **Hallucinations?** Yes, several, caught by prompts 3–4:
  - Claude said the original proposal mentioned no claim-level differentiation "본문 어디에도". The original actually says "While many existing approaches focus on an entire outlet or article, our system compares coverage at the claim and sentence level…".
  - GroundNews was described as giving "AI-generated neutral summaries at the outlet level". This came from the TA's comment and was not verified. Search showed its bias ratings come from AllSides, Ad Fontes Media, and Media Bias/Fact Check.
  - Oxopolitics's "own retrospective" was cited, but the Notion report could not be opened. The content came from Namuwiki, and "community was the real engagement driver" was Claude's own inference.

### [도서영, 09-23] HCI-style abstract
- **Prompts:** "다음의 프로젝트 내용을 HCI/VIS 분야의 연구 논문 abstract 형식으로 작성해줘:" → revised with "시스템 자체의 디테일보다, 노벨티 및 컨트리뷰션 위주로 작성해주고, 지금보다 2/3 정도 분량으로 집약해서 서술해줘" → "그럼 이걸 영어 초록에 반영해줘"
- **Outcome:** [CONFIRM: where it was used]
- **Edit notes:** The first version listed the system details; the revision asked for novelty and contribution in about 2/3 of the length.

---

## 이진솔 (ChatGPT / Codex, model not recorded)
Source: [`docs/ai-collaboration/iteration-1/jinsol.md`](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-jinsol/docs/ai-collaboration/iteration-1/jinsol.md) ([`2927c63`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/2927c63)). Only the prompt below was retained; deleted or unrecorded prompts were not reconstructed.

### [이진솔] Requirements and UI specification
- **Prompt (original):**
```text
  내가 해야할건 다음 이부분만:
  - Functional Requirements
  - Non-functional Requirements
  - UI Requirements
  현재 코드랑 ui 등 같이 봐가면서 해
```
- **Context given:** TA feedback, revised proposal, user-story format, screenshots of the running prototype.
- **Outcome:** ✏️ Six user stories, Given-When-Then criteria, measurable NFRs, UI flow diagram, screen captions → Wiki `Requirements-and-Specifications` ([`335e28f`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/335e28f)). Also assisted the first comparison UI draft in `android/app/src/main/java/com/swpp/team5/frameless/MainActivity.kt`, reviewed and revised before [`77a769e`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/77a769e).
- **Overclaim:** drafts used "consensus facts" and "what actually happened", implying the system can decide truth or neutrality. Changed by hand to "reported by multiple sources" and "outlet-specific claims / framing candidates".
- **Not used:** deciding whether a claim is true, neutral, or sufficiently supported.
- **Prompt revisions:** no reliable before/after pair retained.
- **Verification:** manual emulator test; checked against TA feedback and scope; Wiki tables, Mermaid flow, and screenshots checked in Preview.

---

## 허준서 (Codex; Claude Code for document checks)
Source: [`docs/ai-collaboration/iteration-1/junseo.md`](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-junseo/docs/ai-collaboration/iteration-1/junseo.md) ([`ab4de70`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ab4de70)).
⚠️ Prompts below are **reconstructed from the code and commits**, not copied from the chat.

### [허준서, ~10-03] Grounded claim extraction (T3, reconstructed)
> Split the article into numbered sentences and use Gemini to label each sentence's role and to extract the claims related to the core event. Every claim must include a quote copied exactly from one sentence. Keep a reporter's description, a quoted speaker's statement, and an editorial opinion separate. Fill in a reason only when the text states it. Check the model output in code before using it.
- **Outcome:** ✏️ `analyze_article()` with JSON schemas and fixed enums; server keeps a claim only if its quote is in the referenced sentence; quoted `reported_fact` → `attributed_statement` (`llm_analysis.py` in [`a9b97c0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a9b97c0)).
- **Verify:** ran `related_example.py` on real NAVER News articles and read claims against the originals.
- **Integrate:** schemas and checks kept; Gemini retries added in [`fc0de10`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/fc0de10); an earlier approach that grouped claims across all articles was discarded.

### [허준서, ~10-03] Related coverage search and comparison (T4, reconstructed)
> Use NAVER News Search only to find candidate URLs, then download each article page itself. Keep only candidates that report the same specific event: exclude articles where the action, target, or time is different, and exclude uncertain cases. For each source claim, send the model only the related sentences that the code selected, and accept a match only when it quotes one of those sentences.
- **Outcome:** ✏️ `analyze_related_articles()` and `compare_issue_passages()` (`article_search.py` in [`a9b97c0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a9b97c0)).
- **Integrate:** pipeline kept; stage logs and request IDs added ([`fc0de10`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/fc0de10)); extra retry call for unmatched claims removed because it added latency to every request ([`fc0de10`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/fc0de10)).

### [허준서, ~10-03] Article download (T1, T2, reconstructed)
> Given a news article URL, download the page and return its title and main body as plain text. Prefer og:title for the title. Raise a clear error if the page cannot be downloaded or has no article text.
- **Problem:** downloaded any http(s) URL with no timeout or size limit; empty `GEMINI_API_KEY = ""`, `NAVER_CLIENT_ID = ""` variables for pasting keys into source. Found in review during backend integration.
- **Fix:** URL validation, redirect checks, HTML only, 15 s timeout, 4 MB limit ([`44320eb`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/44320eb)); keys only from environment variables ([`f62b037`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/f62b037)).

### [허준서, 10-09] Design Documentation check and report draft (Claude Code)
- **Prompt:** [허준서: add if available, otherwise mark "not saved"]
- **Outcome:** Design Documentation compared with the code; this contribution note drafted.

**Verification overall:** PR #2 code review; real-article runs with `related_example.py`; no unit tests for the five AI-generated files in Iteration 1.

---

## 김승민 (Codex, GPT-6 Sol, extra-high reasoning)
Source: [`docs/ai-collaboration/iteration-1/seungmin.md`](https://github.com/snuhcs-course/swpp-2026-project-team-05/blob/docs/ai-report-seungmin/docs/ai-collaboration/iteration-1/seungmin.md) ([`3a3721b`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/3a3721b)). The two original prompts below come from the first version of these notes ([`8c5ae57`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/8c5ae57)); later versions replaced them with reconstructed summaries.

### [김승민, 10-04] Android UI and analysis integration
- **Prompt (original):** "ui연결도 해줘 너가 이것저것 실험해보면서"
- **Reconstructed summary (later version):**
  > The Android UI and LLM analysis functions are already implemented separately. Connect them through a backend so the app can send an article URL, the server can run the analysis, and the result can appear in the existing comparison screens. Keep the roles of the app and server clear, including how loading and failures are handled.
- **Outcome:** ✏️ Django API ([`f62b037`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/f62b037)) and Android adapter ([`3ba9096`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/3ba9096)); response mapped to the existing UI.
- **Human role:** specified the request flow; reviewed request flow and error handling.

### [김승민, 10-04] Shared deployment
- **Prompt (original):** "vercel쓰는거능 어떄/"
- **Reconstructed summary (later version):**
  > Move the Django backend to Vercel so teammates can use the app without running a local server. Connect the Android app to the shared backend, keep API credentials on the server, and make it possible to trace an analysis failure from the app to the server logs.
- **Outcome:** ✏️ Vercel config ([`47670a8`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/47670a8)), long-running function setting ([`bb812a6`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/bb812a6)), Android default backend URL ([`07d6a24`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/07d6a24)), request IDs and stage logs ([`fc0de10`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/fc0de10)).
- **Edit notes:** an earlier AI-assisted Render setup was abandoned because its sleep behavior did not fit team testing. Deployment attempts on 10-04 in order: Cloud Run [`497996f`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/497996f) → Render [`49d244c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/49d244c) (reverted [`4c11e37`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/4c11e37)) → EC2 [`6d8211d`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/6d8211d) → Render [`ebdd45c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ebdd45c) → Vercel [`47670a8`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/47670a8).
- **Verification:** `/api/health` → HTTP 200, `analysis_ready: true` (10-08); 19 backend tests passed (10-08), with external services mocked, so they do not show live comparison quality.

### [김승민, 10-09] Design Documentation revision
- **Prompt:** [김승민: was AI used for 2a69f7a, 73a8870, 43b7da5? If so, add the prompt]


## Iteration 2