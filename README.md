# 채움스튜디오 SMP 아카데미 — 공식 브랜드 웹페이지

광주두피문신 시술과 두피문신 교육(아카데미)을 다루는 **3페이지 정적 사이트**입니다.
빌드 과정이 없고, 파일만 올리면 동작합니다.

## 구성

```
work/chaewoom-smp-push/
├── index.html          메인 — `광주두피문신` 타깃
├── academy.html        아카데미 — `광주두피문신수강` 타깃 (CSTD KOREA TEAM 포함)
├── smp.html            시술 안내 — 부위별 시술 · 전후 사례
├── styles.css          디자인 시스템 (다크/아이보리 에디토리얼, Pretendard, 반응형)
├── script.js           메뉴 · 포트폴리오 필터 · 라이트박스 · 등장 애니메이션
├── robots.txt          Allow: / + Sitemap
├── sitemap.xml         색인용 URL 3개 + 이미지 사이트맵
└── images/
    ├── hero-clinic.jpg        히어로(대표원장 삭발 시술 현장)
    ├── gallery-01~08.jpg      실제 시술 전 · 후 8컷
    ├── case-*.jpg             아임웹 포트폴리오에서 가져온 전 · 후 컷(삭발·정수리·가르마·헤어라인)
    ├── edu-01~05.jpg          아카데미 교육 현장 5컷
    ├── edu-seminar / edu-group / edu-lecture / edu-class-wide / edu-class-group.jpg
    ├── cstd-team-teddy / -loki / -kate.jpg   CSTD KOREA TEAM 원장진
    ├── clinic-*.jpg           시술 현장 컷(스튜디오 · 클로즈업 · 두상)
    ├── award-stage / award-duo / award-duo-2.jpg
    ├── logo-cstd-white.png    공식 CSTD 로고 — 흰색, 투명 1584×960 (다크 배경용)
    ├── logo-cstd-dark.png     공식 CSTD 로고 — 잉크색, 투명 1584×960 (아이보리 헤더용)
    ├── favicon.png / favicon-192.png / favicon-512.png
    └── og-cover.jpg           SNS 공유 카드 1200×630
```

## 페이지 구조

**index.html — 광주두피문신**
히어로 → 철학(신뢰) → REALISM → 세 기둥(SMP/EDUCATION/CONSULTING) → 시술 프로그램 4분야(→ smp.html) →
시술 사례 8컷(→ smp.html#portfolio) → 기준 4원칙 → 아카데미 요약(→ academy.html) → FAQ 5 → 오시는 길

**smp.html — 광주 두피문신 시술 안내**
히어로 → 부위별 시술(정수리·가르마 / 헤어라인·측두부 / 삭발 / 리페어링·흉터) → 시술 과정 4단계 →
시술 사례 32컷(부위별 필터 · 라이트박스) → FAQ 5 → 상담 CTA → 이어서 볼 페이지

**academy.html — 광주두피문신수강**
히어로 + 성과 지표 → CSTD KOREA → 교육 기준 4 → 과정 안내(원데이·쓰리데이 / 6주 단과반 / 12주 정규반) →
교육 진행 4단계 → 수강 대상 → **CSTD KOREA TEAM**(Teddy · Loki · Kate) → 수강생 현장 9컷 → 아카데미 포트폴리오 8컷 → FAQ 5 → 수강 CTA

## 표기 기준 (지훈 님 확정)

- `22-25 3년 연속 최우수지도자상 수상`
- `6년 연속 재수강 사례 0건 달성`
- `누적 수강생 400명 돌파`

아임웹 구 홈페이지의 `5년 연속` 표기는 쓰지 않습니다. 구 사이트에서 가져온 사진 중
`4년 연속`·`5년 연속` 문구가 박혀 있던 인증서 사진 2장은 이 기준과 어긋나 사용하지 않았습니다.

## 검색 노출(SEO)

- 페이지별 title · description · canonical · OpenGraph · Twitter Card
- JSON-LD: index(LocalBusiness·FAQPage·WebSite) / academy(EducationalOrganization·Course 3종·FAQPage·BreadcrumbList) / smp(Service·FAQPage·BreadcrumbList)
- 세 페이지 상호 링크(헤더 내비게이션 · 본문 CTA · 푸터)
- h1 1개, 이미지 한국어 alt + width/height, `robots.txt` + `sitemap.xml`(lastmod 2026-12-03)

## 사실 확인이 필요한 항목

- 정확한 도로명 주소와 건물명 (현재 "광주광역시 광산구 흑석동"까지만 표기)
- 운영 요일·시간 (현재 "1:1 예약제 · 전화·문자 예약 후 방문")
- 시술 가격·수강 비용, 유지 기간 (의도적으로 숫자를 쓰지 않고 상담 안내로 처리)
- 주차 안내, 사업자등록번호, 카카오톡 채널 링크
