# 안녕, 보담보담 · 링크

인스타그램 `@hi_bodambodam` 프로필에 걸어 두는 공식 링크 모음 페이지입니다.

- 주소: https://alpacahyunwoo.github.io/hi-bodambodam/
- 정적 HTML 한 장(`index.html`)과 `assets/hi-bdbd.svg`, 공유 카드 `og.png`, 파비콘으로만 이루어져 있습니다. 빌드 과정은 없습니다.

## 수정할 때

- 링크·문구·색은 모두 `index.html` 안에 있습니다.
  - 링크 버튼: `<nav class="links">` 안의 `<a class="card">` (현재 5개 — 스마트스토어 · 숨고 · 당근 · 인스타그램 · 이메일)
  - 색: `<style>` 맨 위 `:root` (`--bg #f6f7f9`, `--card #ffffff`, `--line #e5e7eb`, `--ink #111111`, `--sub #6b7280`)
- 상품 썸네일(`assets/product-*.jpg`)은 글자 없는 480×480 제품 사진입니다.
- 공유 카드(`og.png`)는 1200×630 이미지입니다. 문구를 바꾸면 이미지도 함께 바꿉니다.
- `main` 브랜치에 푸시하면 GitHub Pages(Deploy from a branch · main · `/`)가 1~2분 안에 반영합니다.
