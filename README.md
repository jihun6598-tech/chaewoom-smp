# 채움스튜디오 SMP 아카데미 — 공식 브랜드 웹페이지

광주두피문신 시술과 두피문신 교육(아카데미)을 함께 다루는 단일 페이지 사이트입니다.
정적 파일만으로 동작하며 빌드 과정이 없습니다.

## 구성

```
work/chaewoom-site/
├── index.html          메인 페이지 (시맨틱 HTML5 · JSON-LD 4종)
├── styles.css          디자인 시스템 (다크/아이보리 에디토리얼, Pretendard, 반응형)
├── script.js           메뉴 · 포트폴리오 필터 · 라이트박스 · 등장 애니메이션
├── robots.txt          Allow: / + Sitemap
├── sitemap.xml         색인용 URL + 이미지 사이트맵(12컷)
└── images/
    ├── hero-clinic.jpg       히어로(대표원장 시술 현장)
    ├── gallery-01~08.jpg     실제 시술 전 · 후 8컷 (900px, JPEG q83, 하단 브랜딩 밴드 제거)
    ├── edu-01~05.jpg         아카데미 교육 현장 5컷
    ├── logo-cstd-white.png   공식 CSTD 로고(모노그램+워드마크) — 흰색, 투명 1584×960 (다크 배경용)
    ├── logo-cstd-dark.png    공식 CSTD 로고(모노그램+워드마크) — 잉크색, 투명 1584×960 (아이보리 헤더용)
    ├── favicon.png / favicon-192.png / favicon-512.png
    └── og-cover.jpg          SNS 공유 카드 1200×630
```

로고는 고해상도 원본 `attachments/2026-12-02/45 이미지-74dca4f714ae497bbc6ce1b7e6591574.jpg`
(검은 배경 + 흰 로고)에서 알파를 추출해 4배 해상도로 재구성합니다 — `work/build_cstd_logo.py`.
모노그램과 `SMP EDUCATION STUDIO` 워드마크가 함께 들어 있으며, OG 커버는 `work/make_og_20261202.py`.

빌드 도구는 `work/chaewoom-site-build/`에 있습니다(배포 대상 아님).

## 페이지 구조

1. 히어로 — 광주두피문신 + 시술/교육 두 트랙 CTA, 신뢰 지표 3개
2. 철학(신뢰) — "신뢰는 우리가 가장 소중히 여기는 가치입니다." · Trust is what we value most. · "작은 점 하나에 담긴 큰 신뢰"
3. REALISM — 독보적인 기술력 'REALISM' · Unrivaled technology — we always aim for the best.
4. 세 기둥 — SMP(시술) / EDUCATION(교육) / CONSULTING(수료 이후 창업 A to Z · 병의원 MOU)
5. 시술 프로그램 4분야
6. 시술 사례 8컷 (필터 · 라이트박스)
7. 기준(Why) 4원칙
8. 아카데미 — CSTD KOREA('상위 1% 기술력' 전문가 집단) · 성과 지표 4 · 실무 특성화 교육 · 1:1 마스터 클래스 커리큘럼 4단계 · 교육 현장 3컷 · 대표원장 인용
9. FAQ — 시술 4 / 수강 4
10. 오시는 길 · 상담
11. 푸터

## GitHub Pages 게시 방법

1. GitHub `jihun6598-tech/chaewoom-smp` (Public) 저장소를 사용합니다.
   (기존 `chaewoom-dashboard` 저장소는 건드리지 않습니다.)
2. 이 폴더의 **내용물**(index.html이 최상위에 오도록)을 저장소 루트에 올립니다.
3. 저장소 → Settings → Pages → Source `Deploy from a branch`,
   Branch `main` / `/ (root)`.
4. 1~2분 뒤 아래 주소로 열립니다.
   - 사이트: https://jihun6598-tech.github.io/chaewoom-smp/
   - 사이트맵: https://jihun6598-tech.github.io/chaewoom-smp/sitemap.xml

> `index.html`의 canonical, og:url, og:image, sitemap.xml, robots.txt 에는
> 위 주소가 이미 들어가 있습니다. 다른 주소로 게시하면 이 값들을 함께 바꿔야 합니다.

## 검색 노출(SEO) 체크리스트

- [x] title: `광주두피문신 · 광주두피문신수강 | 채움스튜디오 SMP 아카데미`
- [x] description / keywords / canonical / OpenGraph / Twitter Card
- [x] JSON-LD: HealthAndBeautyBusiness·LocalBusiness, EducationalOrganization + Course 2종, FAQPage(8문항), WebSite
- [x] robots.txt (`Allow: /`) + sitemap.xml — `noindex` 없음
- [x] h1 1개(광주두피문신), 섹션별 h2 · h3 계층 구조
- [x] 모든 이미지에 구체적 한국어 alt, width/height 지정(CLS 방지)
- [ ] 게시 후 Google Search Console·네이버 서치어드바이저에 사이트맵 제출
- [x] 휴대폰에서 `tel:` · `sms:` 바로 연결

## 사실 확인이 필요한 항목

아래는 확인된 자료가 없어 사이트에 넣지 않았습니다. 값이 정해지면 알려주세요.

- 정확한 도로명 주소와 건물명 (현재는 "광주광역시 광산구 흑석동"까지만 표기)
- 운영 요일·시간 (현재는 "1:1 예약제 · 전화·문자 예약 후 방문"으로 표기)
- 주차 안내, 사업자등록번호, 카카오톡 채널 링크
- 시술 가격·수강 비용 (의도적으로 넣지 않았습니다 — 상담 안내)
