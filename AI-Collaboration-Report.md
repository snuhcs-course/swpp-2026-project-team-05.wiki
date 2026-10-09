# Project: FrameLESS

## Iteration 1

- Written by: 도서영 | Contributors: 도서영, 이진솔, 허준서, 김승민
- Tools used: Claude (claude.ai) — 도서영 · ChatGPT / Codex — 이진솔 · Codex, Claude Code — 허준서 · Codex (GPT-6 Sol) — 김승민

### 1. Where AI Was Used

- **Analysis pipeline** (5 files, first version [`a9b97c0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a9b97c0), ~1,300 lines): Codex (허준서).
- **Django API and Android connection** ([`f62b037`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/f62b037), [`3ba9096`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/3ba9096)) and **Vercel deployment and diagnostics** ([`47670a8`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/47670a8), [`bb812a6`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/bb812a6), [`fc0de10`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/fc0de10)): Codex (김승민).
- **Android comparison UI** ([`77a769e`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/77a769e)) and **Requirements & Specifications** (FR/NFR/UI): ChatGPT / Codex (이진솔).
- **Design Documentation Rev.1.0 draft**, **TA meeting slide text**, and **Daily Standup log prompt**: Claude (도서영).
- **Checking the Design Documentation against the code** and drafting his own contribution notes: Claude Code (허준서).
- **Not delegated:** analysis rules and labels (허준서); client–server architecture (김승민); whether a claim is true, neutral, or sufficiently supported (이진솔); Iteration 2 scope. Claude had read-only repo access and never pushed.
- **AI markers:** Iteration 1 has no in-code comments or `Co-Authored-By` trailers (all 40 commits checked). From Iteration 2, every AI-generated block is marked.

### 2. Prompt History

[이진솔] "내가 해야할건 다음 이부분만: - Functional Requirements - Non-functional Requirements - UI Requirements 현재 코드랑 ui 등 같이 봐가면서 해"

[김승민] "ui연결도 해줘 너가 이것저것 실험해보면서" → Android–API connection ([`3ba9096`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/3ba9096))

[김승민] "vercel쓰는거능 어떄/" → Vercel deployment ([`47670a8`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/47670a8))

Every recorded prompt is in **[Iteration 1 – Prompt Log](Iteration-1-–-Prompt-Log)**. 도서영's Claude and 허준서's Codex prompts were not saved and are reconstructed summaries, marked as such. 김승민's two prompts above are his original wording, kept in the first version of his notes ([`8c5ae57`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/8c5ae57)); his other prompts are reconstructed.

### 3. What AI Did Well

- **Pipeline speed:** Codex delivered the multi-stage pipeline in one commit ([`a9b97c0`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/a9b97c0), 10-03), strongest on well-defined parts (JSON schemas, quote verification).
- **Local prototype to shared backend in two days:** API, Android adapter, Vercel configuration, and request IDs landed on 10-04 and 10-05; `/api/health` returned `analysis_ready: true` on 10-08.
- **Requirements:** six user stories and NFRs drafted from TA feedback, checked against emulator screens.
- **Design doc from code:** Claude drafted the architecture, API spec, and neutrality criteria (now §2.7) by reading the repo.

### 4. Hallucinations / Errors

- **Deployment history stated wrongly twice (Claude).** Slide draft v0.2 said "Render → EC2 → Cloud Run → Vercel"; Design Doc Rev.1.0 said "Cloud Run → EC2 → Render → Vercel". The actual order on 10-04 is Cloud Run [`497996f`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/497996f) → Render [`49d244c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/49d244c) (reverted [`4c11e37`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/4c11e37)) → EC2 [`6d8211d`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/6d8211d) → Render [`ebdd45c`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/ebdd45c) → Vercel [`47670a8`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/47670a8). Both were inferred from commits without checking timestamps. Caught with `git log`; the passage was removed in [`2a69f7a`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/2a69f7a).
- **Stale baseline (Claude).** The first Design Doc draft measured progress against the *initial* proposal; one rewrite after we supplied the Final Proposal.
- **Unsafe defaults (Codex).** The first pipeline had empty variables for pasting API keys into source, and fetched any URL with no timeout or size limit. Caught in integration review; fixed in [`f62b037`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/f62b037) and [`44320eb`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/44320eb).
- **Mixed attribution (Claude).** A slide bullet blended the TA's comment with Claude's own suggestion. Caught by asking "이게 TA의 어떤 피드백이었어 ?" (10-07).

### 5. Prompt Revisions

- **Standup prompt (도서영).** Before: "이거를 매번 다른 LLM을 이용해서 meeting log를 작성할 거 같아. 따라서 이를 위한 LLM prompt를 작성해줘." After: "근데 혹시 이거를 사람별로 하는 게 아니라, '프론트엔드 / 백엔드 / LLM 기능'으로 작성할 수 있어 ?" then "…team-16/wiki/Daily-Standup-Meeting-Log 이렇게 매우 간단하게 작성하면 될 거 같아". Why: a concrete example page fixed the format faster than describing it.
- 이진솔 did not retain a reliable before/after pair and did not reconstruct one.

### 6. Manual Fixes and Why

- **"consensus facts" / "what actually happened" → "reported by multiple sources"** (이진솔, Requirements and UI copy): the wording implied the system can decide factual truth or neutrality, which is a product decision, so it was changed by hand rather than re-prompted.
- **Retry call for unmatched claims removed** ([`fc0de10`](https://github.com/snuhcs-course/swpp-2026-project-team-05/commit/fc0de10)): stage timing logs showed it slowed every request; the team decided to drop it rather than prompt for a faster version.
- **Render abandoned** (김승민): its sleep behavior did not fit team testing, so the deployment target was changed by a human decision, not by further prompting.
- **Wiki publishing stayed manual** (도서영): the draft had 18 open items only the team could confirm.

### 7. Takeaway for Iteration 2

- Record prompts when they are sent, and mark AI-generated code with comments or `Co-Authored-By` trailers from the first commit.
- State deployment requirements (key handling, timeouts, number of model calls) and the latest source of truth in the first prompt.
- Add unit tests with mocked NAVER and Gemini calls for the AI-generated pipeline files, which had none in Iteration 1.