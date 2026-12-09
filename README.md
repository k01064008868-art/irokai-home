# 이로운 코리아 AI — 강사 홈페이지 (irokai-home)

김상순 · 이로운 코리아 AI(IroKAI Lab)의 1페이지 강사 홈페이지. 정적 HTML/CSS/JS만 씁니다(빌드 도구 없음).

- 라이브: https://k01064008868-art.github.io/irokai-home/
- 저장소: https://github.com/k01064008868-art/irokai-home

## 파일 구조

```
index.html                 # 모든 내용. 섹션마다 ============ 주석으로 구분
css/style.css              # 스타일. 1~11번 목차 주석
js/main.js                 # 헤더 그림자·스크롤 등장 (약 30줄)
images/                    # 프로필·수채화·캐릭터(webp)
assets/fonts/              # Noto Sans KR 서브셋 (49KB)
favicon.svg
```

## 섹션 (index.html)

| # | id | 내용 |
|---|----|------|
| ① | `#top` | 히어로 — 이름, 한 줄 소개, 대표 직함, 연락 버튼 |
| ② | `#about` | 소개 + 지금 하는 일(직함·소속) |
| ③ | `#lecture` | 강의 분야 4개 (AI 리터러시·GEO 마케팅·업무 자동화·소상공인 AX) |
| ④ | `#books` | 책 2권 (부크크 링크 포함) |
| ⑤ | `#motion` | 모션·캐릭터 — 가을 이미지 1장 + 캐릭터 6장 |
| ⑥ | `#channels` | 채널 6개 |
| ⑦ | `#contact` | 문의 — 메일·전화 |

## 템플릿·자료를 붙이는 방법

섹션은 `<section class="sec" id="...">` 한 덩어리입니다. 새 섹션은 다음 번호(`06 —`)를 달고,
`<section class="sec sec-alt">`(교차 배경)와 `.wrap > .sec-head` 구조를 복사해 쓰면 톤이 맞습니다.

- 새 카드: `#lecture`의 `<article class="card">` 복사
- 새 이미지: `images/`에 webp(폭 640~1000px)로 넣고 `width`/`height`/`loading="lazy"` 지정
- 새 책·자료: `.book` 복사, 표지는 현재 CSS로 만든 임시 표지(`.cover`) — 실제 표지 이미지가 생기면 `.cover` 대신 `<img>`로 교체
- 새 채널: `.channels`의 `<li>` 복사

## 수정 시 지켜 온 원칙

- 확정된 직함·사실만 씁니다. 사적 일상·감정은 넣지 않습니다.
- 외부 라이브러리 없음. 폰트는 서브셋 자체 호스팅(외부 요청 0).
- 이미지는 webp, `loading="lazy"`, `width`/`height`로 레이아웃 흔들림 방지.
- 폰트 서브셋은 `chars.txt`(페이지에 쓰인 글자)로 만듭니다. **글자를 새로 추가하면 서브셋도 다시 만들어야** 그 글자가 지정 폰트로 나옵니다(없으면 시스템 폰트로 자동 대체).

```bash
# 1) 굵기별 고정 인스턴스 (원본 VF의 기본값이 Thin(100)이라 그대로 쓰면 얇게 나옵니다)
python3 - <<'PY'
from fontTools.ttLib import TTFont
from fontTools.varLib.instancer import instantiateVariableFont
for w in (400, 500, 700):
    f = TTFont("/workspace/.fonts/NotoSansKR-VF.ttf")
    instantiateVariableFont(f, {"wght": w}, updateFontNames=True).save(f"/tmp/NotoSansKR-{w}.ttf")
PY

# 2) 페이지에 쓰인 글자만 서브셋
for w in 400 500 700; do
  pyftsubset /tmp/NotoSansKR-$w.ttf --text-file=chars.txt --flavor=woff2 \
    --output-file=assets/fonts/NotoSansKR-$w.woff2 \
    --layout-features='kern,liga,calt,ccmp,locl,mark,mkmk' --no-hinting
done
```
## 배포

`main` 브랜치 루트를 GitHub Pages로 배포합니다. `git push` 후 1분 안에 반영됩니다.
