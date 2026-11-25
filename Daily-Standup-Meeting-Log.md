## Date: 2026-09-15 (18:58-21:06 · 프로젝트 주제 브레인스토밍)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** 프로젝트 주제를 비교해 뉴스 편향 비교를 우선 검토하고, 최종 주제와 AI 기능의 평가 기준은 더 논의하기로 함.

### 🎨 Frontend (-)
- 논의 없음

### 🛠️ Backend (-)
- 논의 없음

### 🤖 LLM (김승민)
- ✅ Yesterday: 없음
- 🔧 Today: LLM으로 관련 기사 검색 + 중립 요약 테스트
- 🔧 Today: 중립 재서술보다 공통점/차이점 highlight 방향 선호
- ⚠️ Blockers: "중립" 여부 검증 방법 미정

### 📋 General (도서영, 허준서, 이진솔, 김승민)
- ✅ Yesterday: team intro slide 초안, sticker voting 사진 정리 (이진솔)
- 🔧 Today: 주제 후보 논의 (직거래, 식비 기반 식당 추천, 뉴스 편향 비교, 리뷰 필터링, 패션 추천, 버스 혼잡도, 수면 기록)
- 🔧 Today: 뉴스 편향 비교(필터 버블) 아이디어 유력
- 🔧 Today: 경쟁 서비스 조사 (Ground News, 정치저울)
- 🔧 Today: team intro slide 1인 1장 작성
- 🔧 Today: 정기 회의 화요일 동일 시간, 비대면
- ⚠️ Blockers: 최종 주제 미확정 → TA 문의 예정
- ⚠️ Blockers: AI 기능 성공 기준/평가 방법 불명확

---

## Date: 2026-09-22 (Revised proposal & task breakdown)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** Revised proposal과 task breakdown을 구체화하고, Iteration 1은 9/25–10/9에 진행하며 도서영을 PM으로 정함.

### 🎨 Frontend (도서영, 이진솔)
- ✅ Yesterday: 없음
- 🔧 Today: Claude로 frontend prototype 초안 생성 (도서영)
- 🔧 Today: 분석 후 추천 버튼 3종 제안: 이어보기 / 다른 쟁점 / 비교하기 (이진솔)
- 🔧 Today: swipe 방향 interaction 아이디어 (이진솔)
- ⚠️ Blockers: mobile 세로 화면에서 기사 공통점/차이점 시각화 방식 미정

### 🛠️ Backend (김승민, 허준서, 도서영)
- ✅ Yesterday: 없음
- 🔧 Today: 관련 기사 clustering 방식 논의 (유사도, 게시 시간 기준)
- 🔧 Today: Android 공유하기로 기사 링크 전달 기능 논의
- ⚠️ Blockers: 토픽 추천 기능의 큐레이션 bias 우려

### 🤖 LLM (도서영)
- ✅ Yesterday: 없음
- 🔧 Today: LLM claim 추출 + 인간 double check 방향
- ⚠️ Blockers: claim 추출 정확도 미확인

### 📋 General (도서영, 이진솔, 허준서, 김승민)
- ✅ Yesterday: TA proposal feedback 확인
- 🔧 Today: Notion workspace 생성, 강의 녹취 정리 공유 (김승민)
- 🔧 Today: Revised proposal 초안 Claude로 작성 (도서영)
- 🔧 Today: Task breakdown 초안 (이진솔), schedule sheet 작성 (허준서), project overview 작성 (김승민)
- 🔧 Today: 차별점 정리 (Ground News, 옥소폴리틱스 비교)
- 🔧 Today: Iteration 1 기간 9/25-10/9, sprint는 월요일 시작
- 🔧 Today: Iteration 1 PM 도서영
- ⚠️ Blockers: proposal 제출처 미확인 (?)
- ⚠️ Blockers: task breakdown과 schedule 내용 통일 필요
- ⚠️ Blockers: 미완료 → 다음 날 수업 시간에 마무리 (proposal 9/25, breakdown·schedule 9/27 마감)

---

## Date: 2026-09-29 (Iteration 1 역할 분배)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** 역할을 나누고 MVP를 URL 입력 → 관련 기사 2~3개 → claim 비교로 정함. 사용자 계정은 범위에서 제외하고 개인 branch 작업 후 main에 통합하기로 함.

### 🎨 Frontend (이진솔)
- ✅ Yesterday: 없음 (역할 첫 배정)
- 🔧 Today: UI 담당 확정
- 🔧 Today: proposal의 화면 그림 기준으로 page별 구현
- ⚠️ Blockers: 앱 개발 경험 부족, 세부 user flow 미정

### 🛠️ Backend (김승민)
- ✅ Yesterday: 없음 (역할 첫 배정)
- 🔧 Today: Backend/DB 담당 확정
- 🔧 Today: 사용자 계정/로그 저장은 Iteration 1에서 제외
- 🔧 Today: 개인 branch 작업 → main merge 방식 설명
- ⚠️ Blockers: 없음

### 🤖 LLM (허준서, 도서영)
- ✅ Yesterday: 없음 (역할 첫 배정)
- 🔧 Today: LLM 담당 확정
- 🔧 Today: pipeline 틀 우선 구현 (기사 입력 → claim 추출 → 관련 기사 검색), 성능은 이후 개선
- 🔧 Today: fact vs interpretation 구분 로직은 이후 iteration으로 연기
- ⚠️ Blockers: fact/interpretation 구분 방법 미정

### 📋 General (도서영)
- ✅ Yesterday: 슬랙 공지 확인 (10/9까지 working demo, Req & Spec, Design Documentation)
- 🔧 Today: Iteration 1 목표: URL 입력 → 관련 기사 2~3개 → claim 비교 결과 표시
- 🔧 Today: team Slack channel 생성 (도서영)
- 🔧 Today: 일요일까지 구현 초안, 월요일(10/5) 19:00 비대면 회의
- 🔧 Today: Daily Standup Meeting Log는 PM이 회의 후 작성
- ⚠️ Blockers: 10/7 quiz와 일정 겹침

---

## Date: 2026-10-05 (Working demo 점검 & 문서 분담)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** demo 실행과 Iteration 1 제출물을 점검하고 문서 담당·마감을 나눔. URL별 결과 차이와 응답 지연 문제는 남아 있음.

### 🎨 Frontend (이진솔)
- ✅ Yesterday: UI 구현, 단독 동작 확인
- 🔧 Today: Android Studio에서 demo 실행, 화면 공유 테스트
- ⚠️ Blockers: URL에 따라 결과 다름, 분석한 관련 기사가 UI에 미표시

### 🛠️ Backend (김승민)
- ✅ Yesterday: backend 구현, Naver News API 연동, UI 연결, main push
- 🔧 Today: Gemini(?) 모델 오류 수정 후 main 재배포
- 🔧 Today: working demo 별도 branch push, 간단한 README 작성 (오늘 중)
- 🔧 Today: 관련 기사 없을 때 처리 보강 예정
- ⚠️ Blockers: 응답 속도 느림, 관련 기사 미검색 케이스

### 🤖 LLM (허준서, 도서영)
- ✅ Yesterday: LLM pipeline + prompt 초안 (검색어 생성 → Naver 검색 → 기사별 claim 유사 문장 찾기)
- 🔧 Today: 실제 검색 흐름 확인, 초기 설계와 달라진 부분 발견 (LLM 재호출 단계 제거 등)
- 🔧 Today: 차이점 추출 개선을 Iteration 2 과제로 설정 (후보 기사 선정, 언론사 지정, 담화 표지 기반 단정성 지표)
- 🔧 Today: 참고 논문 3편 공유, 도메인 전문가 자문 예정 (허준서)
- ⚠️ Blockers: 공통 보도는 나오지만 반박/다른 해석은 거의 미검출
- ⚠️ Blockers: 기능 변경이 팀 합의 없이 반영됨

### 📋 General (도서영)
- ✅ Yesterday: 10/9 제출물 TODO Slack 공지
- 🔧 Today: GPU 사용 신청 (대표 허준서), CPU는 불필요
- 🔧 Today: 10/8까지 Req & Spec (이진솔, 허준서), Design Documentation (김승민, 도서영)
- 🔧 Today: AI Collaboration Report 각자 작성 → PM 수합
- 🔧 Today: Daily Standup Meeting Log, Presentation Slide (도서영)
- 🔧 Today: 개발은 이진솔·김승민 중심, 나머지는 기획/로직 집중 제안 (김승민)
- 🔧 Today: scope를 정치·사회 뉴스로 좁히는 안 (도서영), 대면 회의 제안
- ⚠️ Blockers: 발표자 PC 용량 문제로 demo 실행 불확실 (?)
- ⚠️ Blockers: README에 demo 영상 첨부 방식 미정

---

## Date: 2026-10-13 (19:17-22:12 · Iteration 2 방향 및 작업 분담)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** rubric·UI·LLM·통합 담당과 마감일을 정하고, 10/18 중간 점검과 demo를 준비하기로 함.

### 🎨 Frontend (이진솔)
- 📎 이전 로그: Iteration 1 UI 구현 및 단독 동작 확인 (10/5 기록)
- 🔧 Today: 모바일 기사 비교 UI를 swipe/card 흐름으로 구체화
- ⚠️ Blockers: URL별 결과 차이·관련 기사 미표시 문제 해결 여부 미확인 (지속)

### 🛠️ Backend (김승민)
- 📎 이전 로그: Backend/API 연동 및 UI 연결 (10/5 기록)
- 🔧 Today: UI·LLM 작업을 받아 10/18까지 통합
- ⚠️ Blockers: 관련 기사 검색 누락·응답 지연 문제 해결 여부 미확인 (지속)

### 🤖 LLM (허준서, 도서영)
- 📎 이전 로그: LLM pipeline과 prompt 초안 (10/5 기록)
- 🔧 Today: Claude 분석 prototype을 바탕으로 정보 포함·누락과 framing/표현 차이를 나눠 보는 rubric 설계
- ⚠️ Blockers: 반박·다른 해석을 찾는 문제 지속; 분석 기준과 UI 연결 방식 미확정

### 📋 General (김승민, 도서영)
- 📎 이전 로그: Iteration 1 마감 작업 진행; 완료 여부는 확인되지 않음
- 🔧 Today: rubric—도서영(10/15), UI—이진솔·LLM—허준서(10/17), 통합—김승민(10/18)으로 분담
- 🔧 Today: 10/18 저녁 중간 점검, 중간 발표용 demo 준비
- ⚠️ Blockers: 발표에서 web prototype과 Android app 중 무엇을 시연할지 미확정 (?)

---

## Date: 2026-10-18 (21:27-22:52 · Iteration 2 demo 및 중간 발표 준비)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** 10/19까지 발표 자료와 demo video를 마무리하기로 함. 시연할 기사와 결과의 안정성은 추가 확인이 필요함.

### 🎨 Frontend (이진솔)
- ✅ Yesterday: 모바일 UI branch 공유; 기사 비교 화면과 source/원문 연결 추가
- 🔧 Today: 기사 전문, 차이점 highlight 및 문장별 설명을 연결
- ⚠️ Blockers: rubric 결과를 비교 카드와 원문 화면에 어떻게 나눠 보여줄지 추가 조정 필요

### 🛠️ Backend (김승민)
- ✅ Yesterday: UI·LLM 변경을 merge하고 demo 실행 확인
- 🔧 Today: 잘못 표시되는 분석 결과를 확인하고 발표용 demo를 안정화
- ⚠️ Blockers: 일부 기사에서 관련 기사/분석 결과가 기대와 다름 (지속)

### 🤖 LLM (허준서, 도서영)
- ✅ Yesterday: I1–I5 정보 구성 차이, A–G 표현 차이를 담은 rubric 및 LLM v2 branch 공유
- 🔧 Today: 관련 기사들에서 정보 포함·누락과 표현 차이를 분석해 UI에 전달
- ⚠️ Blockers: 관련 기사 선택 기준과 rubric 결과의 일관성 미확정

### 📋 General (김승민, 도서영)
- ✅ Yesterday: Iteration 2 UI·LLM 결과를 발표에 반영할 준비
- 🔧 Today: WIP slide 초안 공유, 남은 slide 분담; 10/19 제출용으로 김승민은 demo video와 PM summary 정리
- 🔧 Today: demo에서 쓸 기사와 결과 확인
- ⚠️ Blockers: 안정적으로 재현되는 demo 사례 미확인 (?)

---

## Date: 2026-10-20 (20:29-20:51 · 발표 준비 및 구현 현황 점검)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** schedule·demo·Git·testing·문서 업데이트 담당을 정하고, 10/21 수업 전까지 발표 자료를 마무리하기로 함. branch 정리와 code review 절차는 남은 과제로 확인함.

### 🎨 Frontend (이진솔)
- ✅ Yesterday: 기사 전문 보기, 좌우 기사 탐색, 문장 highlight 및 해당 기사에만 있는 문장 표시 추가
- 🔧 Today: 발표용 화면 흐름과 live demo 확인

### 🛠️ Backend (김승민)
- ✅ Yesterday: 현재 구현과 demo 실행 확인
- 🔧 Today: 약 2분 걸리는 demo 시간을 기능을 유지하며 줄이는 방안 검토
- ⚠️ Blockers: 응답 시간 개선 필요

### 🤖 LLM (허준서, 도서영)
- ✅ Yesterday: LLM v2 branch 통합 (10/18 회의 기준)
- 🔧 Today: 여러 기사로 결과를 반복 확인·수정하고 기존 testing 내용을 발표에서 설명
- ⚠️ Blockers: 별도 code review는 진행하지 않음

### 📋 General (김승민, 도서영)
- ✅ Yesterday: 발표 slide와 script 초안 준비
- 🔧 Today: schedule 리뷰—허준서, demo·Git·testing—김승민, 문서 업데이트—이진솔·도서영으로 분담
- 🔧 Today: 수업 전(10/21 15:30 전)까지 발표 자료 마무리
- ⚠️ Blockers: Git branch 약 55개 정리 필요; code review 절차 미정

---

## Date: 2026-10-27 (Iteration 3 방향 및 작업 분담 · Zoom)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** 중간 발표 Q&A를 반영해 Iteration 3 목표(rubric 고도화, 뉴스 앱다운 기능 탑재, 기사별 성공/실패 편차 감소)를 정하고 담당을 나눔. 10/31에 중간점검을 하기로 함.

### 🎨 Frontend (이진솔, 김승민)
- 📎 이전 로그: 기사 전문 보기, 문장 highlight 추가 (10/20 기록)
- 🔧 Today: 추가 기능을 탑재해 뉴스 앱다운 모습 갖추기 (타 팀 대비 완성도 고려)
- 🔧 Today: VoiceMap 아이디어 — 인용을 확장해 같은 사건에 대한 이해관계자별 발언 보여주기 (예: 부천 화재 — 소방 담당자, 투숙객)
- 🔧 Today: personalization은 로그인 전제로 Iteration 3–4에서 검토
- ⚠️ Blockers: 기사 단위로 보여줄지, 언론사 단위로 보여줄지(조교님 방향) 미정

### 🛠️ Backend (김승민, 허준서)
- 📎 이전 로그: 응답 시간 개선 방안 검토 (10/20 기록)
- 🔧 Today: 관련 기사 검색용 언론사 리스트 사전 구축 — 5–6개로 시작, 보수/진보가 아닌 규모·신뢰도·기사 발행 수 기준 (허준서)
- 🔧 Today: DB와 LLM pipeline 보강 (김승민)
- 🔧 Today: 시스템 결함 때문에 검색·분석이 실패하는 경우를 없애고, 분석이 실패해도 원문 전문은 보이게 하기
- ⚠️ Blockers: 기사별 성공/실패 편차가 큼

### 🤖 LLM (허준서, 도서영)
- 📎 이전 로그: 여러 기사로 결과 반복 확인·수정 (10/20 기록)
- 🔧 Today: A–G, I 분석을 기본 틀로 rubric 고도화, 점수 단계 구분 논의
- 🔧 Today: 인용 관련 항목 추가 — 누구의 목소리로 전달되었는지, 어떤 이해관계자가 언급되었는지
- 🔧 Today: 기사들을 넣어 LLM 성능부터 확인한 뒤 human evaluation으로 rubric 검증 (A–G, I 모두) — LLM 실행은 한 명, 논의는 함께
- ⚠️ Blockers: A–G를 단일 기사로 분석할지 여러 기사 비교로 분석할지 미정; 지금까지 예외로 둔 기사까지 커버해야 함

### 📋 General (이진솔)
- ✅ Yesterday: Iteration 2 제출 완료 (10/23)
- 🔧 Today: Iteration 3 PM 이진솔
- 🔧 Today: Ground News 차별점 정리 — Ground News는 기사가 Left/Right인지, FrameLESS는 한 기사 안의 문장·표현이 fact인지 framing인지
- 🔧 Today: 10/31 중간점검 — (1) 현재까지 완료한 것 (2) 문제·이슈·질문 공유
- ⚠️ Blockers: 가짜뉴스 방지 방식(사전 언론사 리스트)의 범위와 규모 확정 필요

---

## Date: 2026-10-31 (21:53-23:15 · HE 대비 우선순위 및 분석 구조 논의 · Zoom)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** HE(11/3 APK 제출, 11/4 평가)를 Iteration 3의 우선 목표로 두고, 1순위는 DB 구축과 시연 기사 품질 확인, 2순위는 링크 분석 안정화로 정함. 루브릭 고도화는 잠시 멈추고, I1–I5는 Iteration 4로 넘기기로 함.

### 🎨 Frontend (김승민, 이진솔)
- ✅ Yesterday: 팀 내부 검토용 웹 버전 제작 (shadcn 기반, DB 분석 결과 표시) (김승민)
- 🔧 Today: HE는 앱(APK) 기준으로 진행, 웹은 팀 내부 품질 확인용으로 앱과 함께 업데이트
- 🔧 Today: 메인 화면을 미리 분석한 기사 목록 + 검색으로 바꾸고, 링크 입력은 검색 결과가 없을 때 쓰는 부가 기능으로 둠
- 🔧 Today: HE 전 추가 기능 검토 — 스크랩·좋아요 우선, 댓글은 그다음; 토픽별 카드 배치, 중요도에 따른 크기 차이(히트맵형) 아이디어
- 🔧 Today: 토큰 충전 후 UI 보완 (이진솔)
- ⚠️ Blockers: 링크 기능 비중을 줄이는 이유를 문서와 발표에 설명해야 함 (중간 발표·Wiki에 링크 입력 화면이 남아 있음)

### 🛠️ Backend (김승민)
- ✅ Yesterday: 분석 결과 DB 스키마 1차 설계 (주제 → 기사 → A–G Finding, 같은 주장끼리 묶는 구조)
- 🔧 Today: 준서 님 Opus 분석 결과를 DB에 넣고, 웹에서 다 같이 확인
- 🔧 Today: 일부 기사의 본문 크롤링 오류 원인 파악 (예: '제주 옛 연인 스토킹 보복살해' 기사에 관련 기사 본문이 섞여 들어옴)
- 🔧 Today: 관련 기사 검색에 언론사 리스트 반영 (DB 작업 때 정리한 목록 확인)
- ⚠️ Blockers: 링크 입력 분석이 그동안 제대로 평가된 적이 없고, 루브릭이 여러 번 바뀌어 동작이 불안정함

### 🤖 LLM (허준서, 도서영)
- ✅ Yesterday: 루브릭 경계를 다듬은 버전 브랜치에 업로드 (`llm_analysis`, `reader_analysis`만 수정), 7개 범주는 유지 (허준서)
- ✅ Yesterday: 기사 30건 Opus 분석으로 결과 품질 확인 — 찾은 것의 품질은 괜찮으나 기사당 약 2.5개로 적음, Gemini는 더 적게 찾음
- 🔧 Today: 분석 순서 변경 합의 — ① 기사마다 단독으로 A–G를 넓게 찾기 → ② 여러 기사를 모아 같은 주장끼리 비교 매핑
- 🔧 Today: 단독 분석 Finding은 모두 하이라이트하고, 비교 매핑이 있으면 눌렀을 때 다른 기사 표현을 보여줌
- 🔧 Today: 30건을 단독 분석 방식으로 다시 돌려 11/1 오전까지 공유 (허준서)
- ⚠️ Blockers: 모든 기사가 같은 강한 표현을 쓰면 프레임이 아니라 사실일 수 있음 — 단독 분석만으로는 판단이 어려움, 실제로 돌려 보고 확인 필요

### 📋 General (이진솔)
- ✅ Yesterday: Iteration 3 공지 및 HE 일정 공유, 10/27 회의 로그 작성
- 🔧 Today: Iteration 3 우선순위 확정 — ① DB 구축 + 시연 기사 품질 확인 ② 링크 분석 안정화
- 🔧 Today: 루브릭 고도화는 현재 버전에서 일시 중지, I1–I5는 Iteration 4로 연기
- 🔧 Today: 작업 순서 — 준서 30건 결과 공유 → 승민 DB 반영 → 전원 웹에서 검토
- 🔧 Today: 링크 분석이 어디서 실패하는지 로그로 확인 (main 브랜치 기준)
- 🔧 Today: 다음 회의부터 녹음 파일(m4a)과 텍스트 기록을 함께 공유
- ⚠️ Blockers: 피어 평가 마감(목요일)을 놓침 — 이진솔만 제출
- ⚠️ Blockers: 팀원 다수의 AI 토큰 소진으로 11/1까지 작업 지연

---

## Date: 2026-11-09 (19:59-21:58 · Iteration 4 UAT 문서 및 HE 피드백 반영 분담 · Zoom)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** UAT user story 5개와 UAT document 초안을 마무리하고, HE 피드백을 바탕으로 Iteration 4 작업을 나눔. URL 입력 기능은 잠정 폐기하고, 다음 회의(11/16) 전까지 기능 구현을 마친 뒤 그다음 주에는 UI 조정에 집중하기로 함.

### 🎨 Frontend (김승민, 이진솔)
- ✅ Yesterday: HE 진행, TA·교수님·타 팀(현우, 장아, 시은 님) 피드백 수령 (이진솔)
- ✅ Yesterday: 메인 화면을 기사 목록 중심으로 전환, 기사 저장(북마크)·언론사 팔로우 필터 구현 (김승민)
- 🔧 Today: HE 피드백 반영: 루브릭 항목 툴팁/물음표, 하이라이트 의미가 한눈에 보이게 개선
- 🔧 Today: 로그인 없이 사용 가능하게, 오프라인 시 최근 기사 표시 검토 (김승민)
- 🔧 Today: split screen 대신 기사 동시 보기 절충안 찾기 (TA 피드백)
- 🔧 Today: 튜토리얼 콘텐츠 작성 — 앱 사용법 + 평가표 의미, 단계별 안내 + skip 버튼 (도서영)
- 🔧 Today: 토큰 충전 후 UI 보완 (진행 여부 미확인) (이진솔)
- ⚠️ Blockers: 기본 UI가 먼저 다듬어져야 튜토리얼 UI 제작 가능

### 🛠️ Backend (김승민)
- ✅ Yesterday: 사전 분석 기사 30건 DB 구축
- 🔧 Today: DB를 최신 기사로 계속 업데이트되게 확장, 그룹 분석 결과를 DB에 연결
- 🔧 Today: 주제 찾기 pipeline 구상 — 최근 1시간 기사 제목 → LLM으로 상위 주제 선정 → 언론사별 기사 수집 → 분석
- 🔧 Today: 주제는 세분화, 중복보다 누락 방지 우선
- 🔧 Today: 크롤링 오류 원인 파악, 언론사 리스트 반영 (진행 여부 미확인)
- ⚠️ Blockers: 주제 자동 선정 방식 미정 (중복 주제, 기사 게시 시간차)
- ⚠️ Blockers: 토큰 잔량 부족(약 10–15%) — 작업 속도 제한 (지속)

### 🤖 LLM (허준서, 이진솔)
- ✅ Yesterday: 그룹 분석 결과가 적은 원인 파악 — 찾은 Finding이 이후 단계에서 많이 버려짐 (허준서)
- 🔧 Today: 그룹 분석 pipeline 수정, DB 형태로 출력 — 11/13(금)까지, 목요일 목표 (허준서)
- 🔧 Today: 경제 기사용 루브릭 항목 추가 시험 — 1–2건 돌려 보고 결과 좋으면 다음 회의 공유 (이진솔)
- 🔧 Today: 루브릭 I(unique content) 항목 제외 — 기능 복잡도 우려
- 🔧 Today: 30건 단독 분석 결과 공유 (진행 여부 미확인) (허준서)
- ⚠️ Blockers: 그룹 분석 pipeline 완성이 다른 기능 개선의 병목
- ⚠️ Blockers: 모든 기사가 같은 강한 표현을 쓸 때 fact/framing 구분 (지속)

### 📋 General (허준서)
- ✅ Yesterday: HE 피드백·Iteration 4 개선안 정리 후 카톡 공유 (김승민)
- ✅ Yesterday: UAT user story 3개 작성
- 🔧 Today: Iteration 4 PM 허준서, PM 리마인드 담당 (도서영)
- 🔧 Today: UAT user story 5개 완성 — 새 story 2개 추가, risk 순 정렬; article import story 제외 (도서영)
- 🔧 Today: UAT document 검토 — test case 40여 개, negative case 추가, URL 관련 항목(3.1, 3.3) 삭제, 영어로 작성 (허준서, 이진솔)
- 🔧 Today: URL 입력 기능 잠정 폐기 — 뉴스 앱 형태로 전환
- 🔧 Today: 연예 기사는 명예훼손 우려로 제외, 속보 기능은 주제 찾기 이후로 보류
- 🔧 Today: Ground News 차별점 — 문장 단위 framing visualization, 필요한 기능만 (less is more) → Iteration 5에서 UI로 강조
- 🔧 Today: UAT 제출은 수요일 lab 시간에 함께 마무리
- 🔧 Today: 11/16(월) 회의 전 기능 구현 마무리; 다음 회의 안건 ① UI ② 주제 찾기 방식 (Slack 정리)
- ⚠️ Blockers: 이번 iteration 공지가 아직 없음
- ⚠️ Blockers: Iteration 5 이후 배포·포스터 일정이 불명확 — 기능 추가는 이번 iteration 안에 끝내야 함 (?)

---

## Date: 2026-11-17 (19:57-22:06 · UAT Cycle 1 결과 점검 및 Iteration 4 마무리 분담 · Zoom)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** UAT Cycle 1 결과를 점검하고 Cycle 2용 UAT 시트 수정 방향을 정함. UI 전면 개편, 경제 탭 추가, 자동 분석 pipeline 구축을 Iteration 4의 남은 핵심 작업으로 두고, 구현 마감은 11/20(금)으로 함.

### 🎨 Frontend (김승민, 이진솔)
- ✅ Yesterday: 튜토리얼·루브릭 물음표 기능 추가, 비로그인 사용 가능 (스크랩은 로컬 저장)
- 🔧 Today: UI 전면 개편 — 레퍼런스(로이터, 구글 뉴스) 참고, 각자 Claude로 시안 제작 후 비교
- 🔧 Today: 카드형 + 스와이프 시안 공유 (이진솔), 추가 시안 제작 중 (김승민); 디자인 확정 후 UI 구현 (이진솔)
- 🔧 Today: 첫 화면에 브리핑/트렌딩, 카드·리스트 혼합; 튜토리얼·물음표는 더보기 메뉴로 이동
- 🔧 Today: 로고·색 등 콘셉트 우선, 다크 모드는 이후
- 🔧 Today: 기사 대표 이미지 표시 — 기술적으로 가능, 저작권은 TA에 문의 (김승민)
- 🔧 Today: 분석 문장에 대한 반응(좋아요/나빠요) 기능 검토, 댓글은 미정
- 🔧 Today: 사소한 UI 문제 기록용 Slack 채널 생성 (김승민)
- 🔧 Today: 오프라인 시 최근 기사 표시, split screen 절충안 (진행 여부 미확인)
- ⚠️ Blockers: 현재 UI가 "vibe coding 결과물"처럼 보임 — 개편 전까지 튜토리얼 UI 보류 (지속)

### 🛠️ Backend (김승민, 허준서)
- ✅ Yesterday: 백엔드 서버 상시 운영 — 앱만 설치하면 PC 연결 없이 사용 가능
- 🔧 Today: 주제 찾기 → 그룹 분석 자동화(대량 생성) flow 구축 — 하루 약 10개, 시연용 주제 30–40개 목표 (김승민, 허준서)
- 🔧 Today: 경제 카테고리 DB 구성 (허준서)
- 🔧 Today: 회원/비회원 기능 차별화 — 비회원 스크랩 제거, 반응·댓글용 DB 스키마 추가 (김승민)
- 🔧 Today: 링크 입력 개별 분석은 유지하되 우선순위 하단 — 실시간 AI 분석 서버 필요, Iteration 5에서 재검토
- 🔧 Today: 언론사 리스트(약 10개) 고정 후 그룹 분석에 반영 — 3개씩 묶을지 전체를 분석할지 미정
- 🔧 Today: 크롤링 오류 원인 파악 (진행 여부 미확인)
- ⚠️ Blockers: 주제 자동 선정 방식 (지속)
- ⚠️ Blockers: 토큰 잔량 부족 (지속)

### 🤖 LLM (허준서, 이진솔)
- ✅ Yesterday: 그룹 분석 pipeline 동작 확인 (주제당 언론사 3개 비교) (허준서)
- ✅ Yesterday: 경제 루브릭 초안(MD)과 예시 링크 전달 (이진솔)
- 🔧 Today: 경제 탭 — 기존 루브릭에 분야별 용어(부동산 등) 항목 추가, 출력은 루브릭 형식 (허준서, 이진솔)
- 🔧 Today: 기사 작성 시점 차이로 생기는 오탐(예: "행진할 예정" vs "행진했다") 배제
- 🔧 Today: 30건 단독 분석 결과 공유 (진행 여부 미확인) (허준서)
- ⚠️ Blockers: 비교 기사 수에 따라 Finding이 너무 많거나 너무 적음 — 기준 조정 필요
- ⚠️ Blockers: 모든 기사가 같은 강한 표현을 쓸 때 fact/framing 구분 (지속)

### 📋 General (허준서)
- ✅ Yesterday: UAT Cycle 1 진행 (11/16) — positive는 대부분 통과, negative는 테스트 케이스가 없어 reject (테스터: 박재환, 박동재 님)
- ✅ Yesterday: 타 팀 UAT 참여 — 기능은 간결하게, 사용법은 직관적으로 (이진솔, 김승민)
- ✅ Yesterday: iteration 공지와 일정 확인 — 다음 주부터 Iteration 5, 이후 베타 테스트·포스터
- 🔧 Today: UAT Cycle 2(11/23, 45분 이내) 시트 — Cycle 1 시트 수정: 재현 불가한 negative 삭제(2.7, 2.9), 나머지 negative는 테스트 케이스 준비, 쉬운 표현으로 (허준서, 도서영)
- 🔧 Today: 11/18 TA 미팅 발표 PPT (허준서), 팀원 피드백
- 🔧 Today: One Store 앱 등록 — 심사 신청까지, 11/22(일) 마감 (허준서)
- 🔧 Today: Iteration 4 문서(11/20) — AI Collaboration Report 각자, Testing Document는 기존 분담 유지
- 🔧 Today: Daily Standup Meeting Log 작성, 문서 분담 리마인드 (도서영)
- 🔧 Today: 구현 마감 11/20(금); 이번 iteration에 못 한 기능은 Iteration 5로
- ⚠️ Blockers: 앱의 정체성(다룰 카테고리 범위) 미정 — 정치·사회만 둘지, 경제·일반 탭까지 늘릴지
- ⚠️ Blockers: 원문 삭제 등 일부 negative case는 테스트 환경에서 재현이 어려움

---

## Date: 2026-11-19 (20:00-21:28 · TA 피드백 반영: 분석 구조 재설계 및 비교 UI 논의 · Zoom)

**참석자:** 허준서, 김승민<br>**안건·정리:** 11/18 TA 미팅 피드백(비교 기사가 너무 비슷하고 문장 단위 비교만 있음)을 반영해, 사건·쟁점 단위의 큰 비교를 추가하고 분석 구조를 이벤트 단위 일괄 분석으로 바꾸기로 함. 비교 결과를 읽기 흐름 안에서 보여주는 스크롤 기반 UI를 시험하기로 함.

### 🎨 Frontend (김승민, 이진솔)
- ✅ Yesterday: UI 개편 시안 공유 (이진솔)
- 🔧 Today: 스크롤 기반 비교 UI 프로토타입 — 화면 기준선(위치 조절 가능)에 0.5–1초 머무르면 다른 기사 표현을 말풍선으로, 누르면 비교 표 → 원문·설명; 웹은 hover로 — 11/21(토)까지 (김승민)
- 🔧 Today: 같은 사건의 여러 언론사 기사를 피드에 어떻게 노출할지 결정 — 사건당 기사 1개 vs 주제 탭 가로 스와이프 (이진솔, 김승민)
- 🔧 Today: TA(신민규 님) 지적 사항 수정 — 다른 기사로 이동 후 뒤로 가기 시 처음 화면으로 돌아감 (김승민)
- 🔧 Today: 기사 이미지 표시, 분석 문장 반응 기능, 오프라인·split screen (진행 여부 미확인)
- ⚠️ Blockers: 현재 비교 확인 방식은 클릭이 많아 읽기 흐름이 끊김

### 🛠️ Backend (김승민, 허준서)
- ✅ Yesterday: 경제 탭 시안 구현 — 상단에 경제 이벤트·프레임 한 줄 요약, 하단에 다른 기사 비교 (허준서)
- 🔧 Today: 로그인 전용 기능 구현 (김승민)
- 🔧 Today: 분석 시 다룰 최대 언론사 수(5–6개 vs 10개)를 Claude 실험으로 결정; 분석 대상과 앱 노출 기사를 일치시키기
- 🔧 Today: 같은 사건도 날짜가 다르면 다른 이벤트로 처리
- 🔧 Today: 링크 입력 기능은 당분간 고려하지 않음
- 🔧 Today: 주제 자동화 flow는 분석 구조 재설계 이후로 (진행 여부 미확인)
- ⚠️ Blockers: 분석 대상에서 빠진 언론사 기사를 앱에 띄울지 여부 미정
- ⚠️ Blockers: 토큰 부족 — Max 플랜도 소진, 이진솔·도서영 학교 계정 사용 예정 (지속)

### 🤖 LLM (허준서, 김승민)
- ✅ Yesterday: 유사 문장 짝짓기를 코드(코사인 유사도) + LLM 필터 방식으로 변경 (허준서)
- ✅ Yesterday: 스탠스가 다른 기사를 찾도록 검색 알고리즘 수정 — 지지/중립/비판/무관 분류 아이디어 참고 (허준서)
- 🔧 Today: 분석 구조 재설계 — 기준 기사 개념 제거, 이벤트 단위로 기사 N개를 한 번에 분석 → 기사별 A–G Finding + 이벤트 공통 쟁점 리스트 + 쟁점별 문장 매핑 (허준서)
- 🔧 Today: 종료 조건 — 등장한 모든 기사가 분석되어 있어야 함 (A→B로 이동해도 B에 분석이 있고 다시 A로 연결)
- 🔧 Today: Opus 등 고성능 LLM 기준으로 먼저 구현, 데모 데이까지 대량 생성
- 🔧 Today: 기사 상단 요약 박스(사건 한 줄 + 이 기사의 프레임)를 정치·사회에도 적용, 프레임 요약은 기존 pipeline과 연계 (허준서)
- 🔧 Today: 경제 루브릭 보완, 시점 차이 오탐 배제 (진행 여부 미확인)
- ⚠️ Blockers: 현재 기준 기사 중심이라 B–C 기사 간 차이는 찾지 못함; 이동한 기사에 분석이 비어 있는 경우 발생
- ⚠️ Blockers: Finding이 기사당 20개 이상 나오기도 함 — 프레임 차이가 있는 표현만 남기는 기준 필요 (지속)

### 📋 General (허준서)
- ✅ Yesterday: TA 미팅 발표 (11/18) — 피드백: 비교 단위를 키우고, 비교 결과를 보여주는 방식 고민
- 🔧 Today: 남은 작업 정리 — 로그인 전용 기능, 자동화 pipeline, 경제 탭, TA 피드백 반영
- 🔧 Today: 이번 회의 녹화본을 Claude에 넣어 분석 구조 논의 내용 공유
- 🔧 Today: One Store 앱 등록, Iteration 4 문서 제출(11/20) (진행 여부 미확인)
- ⚠️ Blockers: 앱의 정체성(다룰 카테고리 범위) 미정 (지속)

---

## Date: 2026-11-24 (19:30-20:53 · Iteration 5 시작: 베타 테스트 대비 앱 마무리 분담 · Zoom)

**참석자:** 도서영, 김승민, 이진솔, 허준서<br>**안건·정리:** Iteration 5 PM은 도서영. 베타 테스트에 대비해 앱 마무리 작업을 정리함. 다음 뉴스를 참고한 홈 화면 개편과 하이라이트 on/off 등 UI 수정은 11/25 TA 미팅 전까지, 나머지 앱 구현은 11/27(금)까지 끝내기로 함. 자동화 pipeline 대신 DB를 수동으로 대량 생성하는 방안은 TA에게 문의하기로 함.

### 🎨 Frontend (김승민, 이진솔)
- ✅ Yesterday: 스크롤 기반 비교 UI 구현 — 일정 위치에서 하단 주석 전환, 기사 끝 문장 하이라이트 누락 수정 (김승민)
- ✅ Yesterday: 뒤로 가기 캐싱 수정, A→B→A 기사 이동 확인 (김승민)
- ✅ Yesterday: 클릭이 많아 읽기 흐름이 끊기던 문제 → 스크롤 UI로 해결
- 🔧 Today: 홈 화면 개편 — 다음 뉴스 참고 (하단 내비게이션, 검색, 실시간 인기 기사 순위(mock data), 날씨·KOSPI), 별도 branch에서 초안 (김승민) → 디자인 이어서 작업 (이진솔)
- 🔧 Today: 새로 고침 버튼 제거 (당겨서 새로 고침 사용), 링크 입력 메뉴 제거 (김승민)
- 🔧 Today: 하이라이트 on/off 추가 — 분석 on/off와 별도로 (TA 피드백)
- 🔧 Today: 기사 이미지 — 원문 이미지 가져오기 시도, 없으면 관련·생성 이미지로 (김승민)
- 🔧 Today: 색상 교체 검토 — 보라색은 "vibe coding 색", 빨강·파랑 제외; 일단 보라색 유지
- 🔧 Today: 카드 UI(카드와 원문 경계), 튜토리얼·온보딩 개선(용어 통일, 이미지 추가)은 이후로
- 🔧 Today: 피드 노출 방식, 분석 문장 반응 기능 (진행 여부 미확인)
- ⚠️ Blockers: B 기사로 이동하면 스크롤 하이라이트 주석이 뜨지 않음

### 🛠️ Backend (김승민, 허준서)
- ✅ Yesterday: One Store 등록 완료 — 스토어에서 검색·다운로드 가능 (허준서)
- 🔧 Today: 링크 입력 기능 backend까지 완전 삭제 (김승민)
- 🔧 Today: Claude로 DB 대량 생성 — 중복 제외, Finding 0개 결과는 걸러서 품질 확인 후 등록 (허준서)
- 🔧 Today: 자동화 pipeline 대신 하루 1회 수작업 가능한지 11/25 TA에게 문의
- 🔧 Today: 로그인 전용 기능, 분석 대상 언론사 수 결정 (진행 여부 미확인)
- ⚠️ Blockers: 스토어 공개 앱에 보안 장치가 없음 — API key 노출 우려, 업데이트는 허준서 계정으로만 가능

### 🤖 LLM (허준서)
- ✅ Yesterday: 쟁점 기준 분석 데이터 생성 — 하이라이트는 쟁점 문장 기준, 경제 탭 하단에 쟁점별 언론사 시각 비교 (화면 반영은 아직)
- 🔧 Today: 사건 요약·쟁점 비교는 경제 탭에만 유지 — 정치·사회는 인용·전언이 많아 객관성 부족; 튜토리얼에서 안내, TA에게 문의
- 🔧 Today: 루브릭 고도화는 중단 — "루브릭 집착은 그만, 보여주는 방식이 명확해야" (TA 피드백)
- 🔧 Today: 분석 결과 ground truth 만들어 채점하는 방안 제안 (김승민)
- ⚠️ Blockers: 텍스트·정보량 과다 (TA 피드백) — UI 개편 후 무엇을 뺄지 결정, 담당 미정

### 📋 General (도서영)
- ✅ Yesterday: UAT Cycle 2 진행 — negative case 외 문제 없음
- ✅ Yesterday: 타 팀 피드백 — UI가 예쁘다; 카드 경계가 불분명
- 🔧 Today: Iteration 5 PM 도서영; Slack에 Backend·UI 할 일 정리
- 🔧 Today: 11/25 마지막 TA 미팅 — 슬라이드·발표 (도서영), demo video 11/25 18:30까지 (이진솔)
- 🔧 Today: UI 수정은 11/25까지, 나머지 앱 구현은 11/27(금)까지
- 🔧 Today: 11/29(일)까지 beta testing plan 작성, One Store 심사 승인 증빙 제출 (허준서)
- 🔧 Today: Iteration 5 = release·beta testing·hardening, 제출은 다음 주 금요일
- ⚠️ Blockers: 다음 주 월요일 일정이 베타 테스트인지 수업 중 알파 테스트인지 엇갈림 (?)
- ⚠️ Blockers: 도서영 아이폰 사용 — TA 미팅 시연 때 팀원 폰을 빌려야 함

---