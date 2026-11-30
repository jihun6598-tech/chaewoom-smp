# 채움스튜디오 SMP 아카데미 — 공식 브랜드 웹페이지

광주두피문신 검색 노출을 목적으로 만든 단일 페이지 사이트입니다.
정적 파일만으로 동작하며 빌드 과정이 없습니다.

## 구성

```
work/chaewoom-site/
├── index.html          메인 페이지 (시맨틱 HTML5 · JSON-LD 3종)
├── styles.css          디자인 시스템 (다크/아이보리 하이엔드 톤, 반응형)
├── script.js           메뉴 · 포트폴리오 필터 · 라이트박스 · 등장 애니메이션
├── robots.txt          Allow: / + Sitemap
├── sitemap.xml         색인용 URL + 이미지 사이트맵
└── images/
    ├── hero-clinic.jpg       히어로(대표원장 시술 현장)
    ├── gallery-01~08.jpg     실제 시술 전 · 후 8컷 (가로 900px, JPEG q82)
    ├── og-cover.jpg          SNS 공유 카드 1200×630
    ├── cstd-logo-white.png   푸터 로고
    └── favicon.png           파비콘
```

빌드 도구는 `work/chaewoom-site-build/`에 있습니다(배포 대상 아님).

## GitHub Pages 게시 방법

1. GitHub에 `chaewoom-smp` 이름으로 **Public** 저장소를 만듭니다.
   (기존 `chaewoom-dashboard` 저장소는 건드리지 않습니다.)
2. 이 폴더의 **내용물**(index.html이 최상위에 오도록)을 저장소 루트에 올립니다.
3. 저장소 → Settings → Pages → Source를 `Deploy from a branch`,
   Branch를 `main` / `/ (root)`로 저장합니다.
4. 1~2분 뒤 아래 주소로 열립니다.
   - 사이트: https://jihun6598-tech.github.io/chaewoom-smp/
   - 사이트맵: https://jihun6598-tech.github.io/chaewoom-smp/sitemap.xml

> `index.html`의 canonical, og:url, og:image, sitemap.xml, robots.txt 에는
> 위 주소가 이미 들어가 있습니다. 다른 주소로 게시하면 이 값들을 함께 바꿔야 합니다.

## 검색 노출(SEO) 체크리스트

- [x] title / description / keywords / canonical / OpenGraph / Twitter Card
- [x] JSON-LD: HealthAndBeautyBusiness(대표원장·수상·지역·서비스), FAQPage(6문항), WebSite
- [x] robots.txt (`Allow: /`) + sitemap.xml — `noindex` 없음
- [x] h1 1개(광주두피문신), h2 6개, h3 10개 계층 구조
- [x] 모든 이미지에 구체적 한국어 alt
- [ ] 게시 후 Google Search Console·네이버 서치어드바이저에 사이트맵 제출 (게시 후 진행)
- [x] 휴대폰에서 `tel:` · `sms:` 바로 연결

## 사실 확인이 필요한 항목

아래는 확인된 자료가 없어 사이트에 넣지 않았습니다. 값이 정해지면 알려주세요.

- 정확한 도로명 주소와 건물명 (현재는 "광주광역시 광산구 흑석동"까지만 표기)
- 운영 요일·시간 (현재는 "1:1 예약제 · 전화·문자 예약 후 방문"으로 표기)
- 주차 안내, 사업자등록번호, 카카오톡 채널 링크
- 시술 가격 (의도적으로 넣지 않았습니다)
