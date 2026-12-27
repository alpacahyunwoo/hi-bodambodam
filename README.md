# 안녕, 보담보담 · 링크

인스타그램 `@hi_bodambodam` 프로필에 걸어 두는 공식 링크 모음 페이지입니다.

- 주소: https://hibodambodam.web.app/
- 정적 HTML 한 장(`index.html`)과 `assets/`, 공유 카드 `og.png`, 파비콘으로만 이루어져 있습니다. 빌드 과정은 없습니다.
- 레이아웃: 리틀리(Littly) 스타일 — 모바일은 따뜻한 아이보리 바탕의 흰 카드, 데스크톱은 가운데 473px 폰 프레임(상단 라운드 60px).
  - 브랜드 헤더(로고·이름·한 줄 소개) → `판매 상품` 2열 정사각 그리드(8종) → 채널 링크 버튼 5개 → 하단 안내.

## 수정할 때

- 링크·문구·색은 모두 `index.html` 안에 있습니다.
  - 상품 카드: `<div class="goods">` 안의 `<a class="goods__item">` (붉은 양 행운 키링 · 초슬림 인식표 · 기본형 인식표 · 알약형 인식표 · 번호판 키링 · 네임 키링 · 캐리어 네임택 · 1:1 주문제작 — 스마트스토어 홈 추천상품 순서와 같음)
  - 링크 버튼: `<nav class="links">` 안의 `<a class="link">` (스마트스토어 · 숨고 · 당근 · 인스타그램 · 이메일)
  - 색: `<style>` 맨 위 `:root` (`--page #f5f2ed`, `--card #ffffff`, `--ink #1b1916`, `--sub #756d63`, `--accent #b4583c`)
- 상품 썸네일(`assets/product-*.jpg`)은 글자 없는 600×600 제품 사진입니다. 배송비 문구는 페이지 어디에도 넣지 않습니다.
- 공유 카드(`og.png`)는 1200×630 이미지입니다. 문구를 바꾸면 이미지도 함께 바꿉니다.
- `main` 브랜치에 푸시하면 GitHub Pages(Deploy from a branch · main · `/`)가 1~2분 안에 반영합니다. Firebase Hosting 배포는 `firebase deploy --only hosting`(프로젝트 `hibodambodam`).
