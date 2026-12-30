# 동시통역 · 실시간 다국어 통역 (이어폰 동행 통역 웹앱)

크롬(안드로이드)에서 여는 정적 웹앱입니다. 서버는 없고 아래 공개 서비스만 씁니다.

- 음성 인식: 브라우저 내장 `webkitSpeechRecognition` — HTTPS + 인터넷 필요
- 번역: `translate.googleapis.com` (실패 시 `api.mymemory.translated.net` 폴백)
- 읽어주기: Google TTS MP3 (`translate.google.com/translate_tts`, `<audio>`로 재생 → `setSinkId` 출력 장치 선택 가능)
  → 실패 시 `speechSynthesis` 폴백. 말하기 속도 0.8x/1.0x/1.25x 공통 적용
- 2인 연결 릴레이: 공개 ntfy 호환 서버 `ntfy.envs.net`(기본) / `ntfy.adminforge.de`(대체)
  · 방을 만들 때 서버를 자동 선택하고 링크에 `&s=`로 함께 전달
  · SSE 실시간 수신 + 2초 폴링 폴백 + 실패 시 다른 서버로 자동 전환
  · (참고) `ntfy.sh`는 다른 웹사이트에서의 발행을 403으로 막아서 쓰지 않음
- 사진 번역: tesseract.js (CDN) — **고른 두 언어의 OCR 모델만** 사진 탭에서 내려받음 (fast 모델, 첫 회만)

## 지원 언어 (14개 언어 · 광동어는 中文 아래 옵션 → 15개 코드)

| 코드 | 표시 | 음성 인식 (BCP-47) | TTS (Google tl) | 번역 (Google tl / mymemory) | OCR (tess) | RTL |
|---|---|---|---|---|---|---|
| `ko` | 한국어 | ko-KR | ko | ko / ko | kor | |
| `en` | English | en-US | en | en / en | eng | |
| `zh` | 中文(普通話) | zh-CN | zh-CN | zh-CN / zh-CN | chi_sim | |
| `yue` | 廣東話 (中文 옵션) | zh-HK (미지원 시 zh-CN 폴백) | zh-HK | yue / zh-TW | chi_tra | |
| `ja` | 日本語 | ja-JP | ja | ja / ja | jpn | |
| `fr` | Français | fr-FR | fr | fr / fr | fra | |
| `es` | Español | es-ES | es | es / es | spa | |
| `de` | Deutsch | de-DE | de | de / de | deu | |
| `vi` | Tiếng Việt | vi-VN | vi | vi / vi | vie | |
| `th` | ไทย | th-TH | th | th / th | tha | |
| `id` | Bahasa Indonesia | id-ID | id | id / id | ind | |
| `pl` | Polski | pl-PL | pl | pl / pl | pol | |
| `ar` | العربية | ar-SA | ar | ar / ar | ara | ✔ (`dir="rtl"`) |
| `ru` | Русский | ru-RU | ru | ru / ru | rus | |
| `tl` | Tagalog (Filipino) | fil-PH | tl | tl / tl | tgl | |

- 모든 언어 정의는 `index.html`의 `LANGS` 표 하나에 모여 있음 (이름·국기·rec·tts·tl·mm·ocr·rtl).
- 아랍어처럼 RTL 언어는 번역문·원문 요소에 `dir="rtl"/"auto"`를 주고 `[dir="rtl"]{text-align:right}`로 정렬.

## 첫 화면 (언어 선택)
1. **내 언어** 15개 타일 중 선택 → **상대 언어** 14개 타일 중 선택 (기본 추천: 한국어면 中文, 그 외면 한국어)
   - 광동어는 中文 바로 아래 廣東話 타일로 고름
2. 선택은 저장되어 다음부터는 바로 열림 (`tongyeok.lang.v1`, `settings.peer`)
3. 초대 링크 `?room=CODE&lu=ko` 를 처음 연 사람에게는 초대 안내가 뜨고, 상대 언어로 `lu`(초대한 사람의 언어)가 추천 강조됨. 예전 2언어 링크(`lu=ko|zh`)·예전 저장값(`lang=ko|zh`, `settings.zh='yue'`) 그대로 동작.
4. 설정(⚙️)에서 언제든 **내 언어 / 상대 언어** 변경 (같은 언어를 고르면 서로 맞바꿈)

## 화면 (탭 4개 — 모두 고른 두 언어 사이에서 동작)
1. 🎧 **동행(이어폰) 통역** — 기본
   - `[내 언어] 듣기`: 주변 내 언어를 continuous로 계속 인식 → 문장마다 번역 → **이어폰**으로 상대 언어 TTS
   - `[상대 언어] 듣기`: 상대의 언어 인식 → 내 언어 번역 → **폰 스피커**로 크게 TTS
   - 반이중: TTS를 읽는 동안에는 항상 마이크를 멈추고, 다 읽고 0.6초 뒤에 다시 인식
   - `🧭 내비 안내 듣기` 토글, `소리 나갈 곳` 드롭다운(이어폰 자동 라우팅)
2. 🔗 **2인 연결** — 방 코드(6자리) 생성 → 링크 전송 → 같은 방. 서로의 폰에서 자기 언어로 말하면 상대 폰에 상대 언어로 표시·읽어 줌
3. 👥 **대면** — 한 폰으로 번갈아 사용 (키보드 입력 폴백 포함)
   - 반이중: 내 언어 말하기 → 번역 TTS(읽는 동안 마이크 정지) → 다 읽으면 자동으로 상대 언어 듣기 → … 왕복
   - 방금 읽어 준 TTS 문장을 마이크가 다시 들은 경우(같은 언어, 9초 안, 같은 문장)는 버리고 다시 듣기
   - 읽는 중에 마이크 버튼을 누르면 읽기를 멈추고 바로 듣기 시작. 같은 버튼을 다시 누르면 자동 대화 정지
4. 📷 **사진** — 메뉴판·간판 사진 → OCR(두 언어 모델) → 내 언어 / 상대 언어로 번역

## 대화 기록 — 남기기·지우기·자동 저장
- 카드마다 **☆/⭐ 남기기**(`entry.saved`)와 **✕ 지우기**(그 항목만 즉시 삭제) 버튼
- ⭐ 남긴 카드는 은은한 금색 테두리·배경으로 표시되고 `localStorage`(`tongyeok.hist.v2`)에 유지
- 기록 상단 바: `기록 N · 남김 M` + `안 남긴 것 비우기`(⭐ 아닌 항목만 삭제, 확인창) + `전체 비우기`(확인창)
- 설정(⚙️)의 **대화 자동 저장** 토글 (기본 ON)
  - ON: 지금처럼 모든 대화가 `localStorage`에 저장
  - OFF: 새 대화는 화면에만 임시로 보이고, ⭐ 남긴 항목만 저장 → 새로고침 후 남김

## UI 언어
- 앱 문구는 내 언어에 따라 한국어 / 中文(광동어 포함) / English. 그 밖의 언어를 고르면 English UI로 동작합니다.
- 제목·버튼·안내 문구의 언어 이름은 고른 두 언어 이름으로 자동 치환됩니다 (`{MY}` / `{PEER}` / `{L}` / `{P}` 템플릿).

## 한계
- 인터넷 필요, Chrome(Android) 필요 (음성 인식은 Google 음성 서비스 사용)
- 음성 인식은 기기·브라우저가 지원하는 언어만 (미지원이면 토스트 안내. 광동어 `zh-HK`는 미지원 시 보통화로 자동 폴백)
- 2인 방 릴레이는 공개 ntfy 서버를 거침 (방 코드를 아는 사람만 접근, 12시간 캐시)
- 브라우저가 마이크 권한을 묻으면 허용해야 함
- 사진 OCR은 고른 두 언어 모델만 로드 (첫 회에만 다운로드, 모델 크기만큼 시간 소요)

## 배포
GitHub Pages (정적, `index.html` 루트) — https://kimsangsoon.com/tongyeok/
