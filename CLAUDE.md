# f45seongsu/trial — F45 성수 체험(트라이얼) 랜딩 페이지

- GitHub Pages: https://f45seongsu.github.io/trial/ (광고 유입용 랜딩)
- `index.html` 현행 페이지. `f45-seongsu-v4.html`, `v5.html`, `index (5).html`은 이전/시안 버전
- `meta.html` — 개인정보처리방침 (Meta 광고 심사용 URL이므로 경로 유지)
- 이미지: `img/*` (현행), `og-image.jpg`(링크 미리보기), `map.png`. `why-0*.jpg`·`routine-*.jpg`·`f45-seongsu-video.mp4`·`hero-poster.jpg`는 예전 페이지용(지금은 안 씀)
- 수정 후 commit + push까지 할 것
- 체험 신청 = 페이지 안 폼(이름·번호 + 연락 방법 문자/전화/카톡 + 편한 시간대) → Supabase Edge Function `landing-lead-edge-function`(소스는 app 레포 `supabase/functions/landing-lead/index.ts`) → `people`(source=웹랜딩, trial_memo) + 스튜디오 번호로 알림 문자(신규·재신청·기존 등록자 모두). 완료 화면에서 카톡 채널·문자·전화로 바로 연락 가능
- 폼 시간대 칩은 시간표(`tt-section`)와 맞춰둘 것
- 2026-10 개편: 밝은 에디토리얼형. 사진은 본사 촬영본 `img/`(hero·hero-wide·coach·cardio·resistance·hybrid·team, 웹용으로 줄인 것), 로고 `img/logo-navy.png`·`img/logo-white.png`(신로고). 첫 화면 = 사진 + 짧은 문구 + 7일 40,000원 + 신청 / 카톡 문의. 영상(`f45-seongsu-video.mp4`)·글로벌 숫자·움직이는 띠는 뺌
- 깔때기 기록 = Supabase `landing_events` (app 레포 `supabase/sql/23_landing_events.sql`, `LT()` 함수). 개인정보 넣지 말 것
- 상담 없이 앱 예약: FAQ `#app` 칸(F45 Korea - New 앱 → 'Seongsu' 검색 → 가입·예약, 앱스토어·구글플레이 링크). 체험권 칸 아래 '앱으로 바로 예약하기'가 이 칸을 펼침. 앱 버튼 클릭은 landing_events contact '앱 설치(…)'
- F45 소개 칸 숫자는 60여 개국·1,600여 곳(2024 기준). 예전 '3,000개 스튜디오'는 틀린 숫자라 쓰지 말 것. 2026-12 F45 글로벌 홈페이지(f45training.com) 기준은 약 1,500개 스튜디오 · 5,000+ 동작 · 3단계(Base·Build·Peak) — `open/`은 이 숫자 씀
- 상품권(바우처) QR 페이지: `v/index.html` (https://f45seongsu.github.io/trial/v/ — 인쇄된 바우처 QR이 이 주소를 가리키므로 경로 바꾸지 말 것). 사용기한은 상품권에 손으로 적음(페이지엔 날짜 안 씀), 4단계 사용법, 문자 버튼은 '[상품권 사용]' 문구 자동 입력. noindex
- 처음 오시는 분 안내: `guide/index.html` (F45 소개·시간표·위치·앱 가입·예약 방법). `v/` ↔ `guide/` 서로 링크. 가격·신청 폼 없음(상품권 고객용)
- 🆕 `open/index.html` (https://f45seongsu.github.io/trial/open/, 2026-12-15): 이태원 RUNPM 7일권 랜딩(runpm-class.vercel.app/meta-hybrid-open-ko) 구성을 본뜬 새 시안. 위 빨간 띠 + 고정 메뉴(수업·코칭·시간표·체험권·위치, '7일권 신청 ↗') → 첫 화면(사진 + 45분 팀 트레이닝 + 가격 카드) → HOW IT WORKS 3단계 → 영상(`f45-seongsu-video.mp4`) → 01 THE CLASS(유산소·근력·하이브리드 카드 + MOVE/SWEAT/TOGETHER) → 02 COACHING → 03 YOUR WEEK(요일 탭 시간표, 오늘 요일 먼저) → ONLINE APPLY(상품 카드 + 본문 폼: 이름·번호·첫 방문 희망일·시간대·연락 방법·동의 → 같은 `landing-lead-edge-function`, time = '첫 방문 12/18(목) · 평일 저녁') → 갤러리 가로 넘김 → 시설 → FAQ → 위치. 신청 창·하단 바·LT 기록은 index.html 것을 그대로 복사해 넣음(index.html 신청 스크립트 고치면 여기도). 영문 제목은 app 레포 고담 폰트(`/app/hyrox-assets/fonts/`). 코치 소개 칸은 코치 사진·이름 받으면 추가. 문구는 F45 글로벌 홈페이지(Why F45·What is F45·New to F45)에서 옮겨 씀 — 'Global Gym. Local Community.', WHY F45 WORKS 4가지(과학 기반·모든 수준·커뮤니티·3단계), 'Functional 45', HIIT+서킷+기능성, 퍼스널 트레이닝 같은 관심
- `stt/index.html` (https://f45seongsu.github.io/trial/stt/, 2026-12-15): 승헌 개인용 녹음 받아쓰기 도구 (F45 랜딩과 무관, noindex). 파일 업로드/바로 녹음/원문 붙여넣기 → Supabase Edge Function `audio-transcribe` (비밀번호 헤더 x-pass, 함수 안 PASS 상수 또는 시크릿 STT_PASS) → Gemini Files API + `gemini-transcribe-1` Interactions API(background). 15분 이하만 화자 구분. 결과 편집·화자 일괄 변경·.txt 내려받기, 진행 중 작업은 localStorage로 이어보기
