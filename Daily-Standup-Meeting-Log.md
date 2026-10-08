## Date: 2026-09-15 (18:58-21:06 · 프로젝트 주제 브레인스토밍)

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