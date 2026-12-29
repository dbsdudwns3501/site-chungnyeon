# 청년고물상 GEO 홈페이지 — 오토뉴스 스타일 버전 (`deliverables/chungnyeon-geo-autonews/`)

**안양 만안구 고물상 청년고물상**의 GEO(AI 검색 인용) 홈페이지를 `deliverables/woori-geo-autonews/index.html`의 **오토뉴스 스타일**(`#F2F2F2` 배경 · `#FFFFFF` · `#1C69D4` 블루 포인트 · 직각 에디토리얼 레이아웃)로 다시 만든 버전입니다.

- 사실 정보·사진 10장·`llms.txt`·`robots.txt`·`sitemap.xml`은 검증 완료된 원본 **`deliverables/chungnyeon-geo/`에서 그대로 승계**했습니다. (원본 폴더는 보존)
- 모든 정보는 2026-12-28 기준 **네이버 플레이스 청년고물상(place id `1710826845`, https://m.place.naver.com/place/1710826845)** 공개 화면에서 확인한 내용만 사용했습니다.
- 유사 상호 **‘청년금속자원’** 과는 다른 업체이며, 그쪽 정보·사진은 사용하지 않았습니다.
- 우리자원 내용·사진은 한 줄도 포함하지 않았습니다. (`우리자원|woori|0507-1458-2629|망우|중랑|봉화|삼룡사|금란교회` grep 결과 0건)

---

## 1. 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 메인 페이지 단일 HTML (CSS 인라인, 외부 CDN·웹폰트 없음). woori-geo-autonews의 CSS·섹션 골격 그대로 + 3곳 확장 규칙 |
| `assets/img/*.jpg` | `chungnyeon-geo/assets/img/`의 실제 사진 10장(히어로 1 + 갤러리 9) + `og-cover.jpg` |
| `assets/logo.svg` · `assets/favicon.svg` | 심볼 로고(청년고물상: 상승 화살표형 A(전진·신뢰), 블루 `#1C69D4`) = 파비콘(같은 SVG). 헤더 좌측 34px(모바일 28px) + 탭 아이콘 |
| `robots.txt` · `llms.txt` · `sitemap.xml` | 원본 그대로 승계 (도메인 자리표시자 `https://www.chungnyeongomulsang.example`) |
| `preview-desktop.png` / `preview-desktop-full.png` | Playwright 1280×900 뷰포트 / 전체 페이지(1280×8117) |
| `preview-mobile.png` / `preview-mobile-full.png` | Playwright 360×800 @2x 뷰포트 / 전체 페이지(360×14183 CSS px) |
| `geo-check.json` | `apps/place-rank/app.py` GEO v2 채점 결과 (로컬·도메인 시뮬레이션) |
| `render-check.json` | Playwright 렌더 검증 원문 결과 |
| `README.md` | 이 문서 |

## 2. 오토뉴스 스타일 적용 내용

| 구성 | 적용 |
|---|---|
| 색·타이포 | 흰색/`#F2F2F2` 밴드 교차, `#1C69D4` 단일 포인트, `#262626`/`#111`/`#666` 텍스트, `#2B2D31` 다크 푸터·CTA, Pretendard 계열 산세리프, 모서리 0, 1px 헤어라인, 그림자 없음 |
| 헤더 | 흰 바탕 sticky 73px, 좌측 심볼 로고 34px(모바일 28px, `assets/logo.svg`) + 워드마크 `청년고물상`+파란 사각 점, 가운데 세로 구분선 메뉴(소개·취급 품목·서비스 비교·사진·오시는 길·자주 묻는 질문), 우측 파란 전화 버튼 `031-466-4560` |
| 히어로 | 전체 폭 매장 사진 + 어두운 오버레이, 영문 letter-spaced eyebrow, 가운데 정렬 워드마크 h1+파란 점, 밑줄 태그라인, 파란/아웃라인 버튼 2개(전화 상담 · 네이버 톡톡 상담) |
| 핵심 정보 스트립 | `HOURS` 월~토 06:30~18:30 / `LOCATION` 경기 안양시 만안구 장내로99번길 49 / `PARKING` 플레이스 정보 미등록(방문 전 전화·톡톡 확인) |
| 섹션 머리 | 영문 대문자 eyebrow → 38px light h2 + 파란 라인 아이콘 → 우측 화살표 링크 → `#262626` 실선 |
| 취급 품목 | 4열 카드 그리드 ×8 (PURCHASE 01~07: 고철·비철·폐전선·헌옷·에어컨·보일러·폐지 + INQUIRY 단가 문의) + `함께 진행하는 서비스` 태그 스트립 |
| 서비스 비교 | 3열 비교표(`매장 방문 · 전화/톡톡 상담` vs `건설·철거·공장 현장 직접 수거`) + `요일별 영업시간` 표(총 2개 표). 모바일은 컨테이너 내 가로 스크롤 + 구분 열 sticky + 안내 문구 |
| 이용 절차 | 회색 밴드, 큰 파란 숫자 `01`~`04` 4열 카드 (전화·톡톡 상담 → 품목·현장 확인 → 직접 수거 → 정확한 계량·계산) |
| 사진 | 흰 밴드 3열 4:3 카드 9장(원본 갤러리 사진 그대로, alt·캡션 승계) + `네이버 플레이스 보기` 링크 |
| 오시는 길 | 회색 밴드 2단 패널: 매장 위치·기본 정보(도로명/지번/찾아오는 길/전화/영업시간/주차/지하철) + 가까운 버스 정류장 6곳(도보 시간·거리) |
| CTA | `#2B2D31` 다크 밴드: CONTACT US → 제목 → 큰 전화번호 → 설명 → `전화 상담 신청하기` + `네이버 톡톡 상담` |
| FAQ | 흰 밴드 `<details>` 8개(JSON-LD FAQPage와 질문·답변 8/8 동일) |
| 푸터 | `#2B2D31` 다크: 워드마크, 인라인 SVG 링크(전화·톡톡·플레이스·지도·도로명주소 안내시스템), 운영자/주소/전화/영업시간/주차, 최종 업데이트 2026년 12월 28일 |
| 모바일 | 768px 이하 헤더 93px non-sticky(2줄), 하단 고정 파란 전화 바 57px, 비교표 가로 스크롤 안내 |

### woori-geo-autonews 골격에서 바뀐 점(내용 때문)
- 원본 3섹션(About·Items·Compare·Process·Gallery·Location·CTA·FAQ) 구조·클래스명·CSS 값은 그대로 두고, 아래 3가지만 확장 규칙으로 추가했습니다.
  - `.process-grid.cols-4`: 원본이 3단계(3열)인 자리를, 청년고물상의 검증된 4단계 절차(HowTo JSON-LD 4단계와 일치)에 맞춰 4열(1200px 이하 2열, 768px 이하 1열)로 표시.
  - `.compare-subtitle` + `.compare-table.hours-table`: `요일별 영업시간` 표를 같은 섹션에 추가(원본은 표 1개).
  - `.bus-name { min-width:0; overflow-wrap:anywhere }`, 768px 이하 `.bus-item { flex-wrap:wrap }`: ‘중앙시장.BYC안양오피스텔’ 같은 긴 정류장 이름에서 360px 가로 넘침이 나지 않게 보완.
- 원본 CSS 주석의 이전 업체명 표기(`woorijawon`)는 `brand name`으로 치환했습니다. 시각 규칙은 동일합니다.

## 3. GEO 유지 항목

- **JSON-LD**: 원본 `chungnyeon-geo/index.html`의 `@graph`를 그대로 승계 — `LocalBusiness`+`RecyclingCenter`, `WebSite`, `WebPage`(datePublished/dateModified 2026-12-28), `Service`×3, `HowTo`(4단계), `FAQPage`(8문항). 모든 URL은 `https://www.chungnyeongomulsang.example/` 자리표시자.
- **meta/OG/Twitter/canonical**: 원본 title(34자)·description(117자)·keywords 승계, canonical은 woori-geo-autonews처럼 절대 URL `https://www.chungnyeongomulsang.example/`, OG image `…/assets/img/og-cover.jpg`(1200×630), `meta author=청년고물상`, `theme-color #1C69D4`, 인라인 SVG 파비콘(`청`).
- **`llms.txt`·`robots.txt`·`sitemap.xml`**: 원본과 바이트 동일.
- **사진 대체 텍스트**: 이미지 10장 전부 alt 있음(10/10).

## 4. GEO v2 채점 실측 결과 (2026-12-28)

`apps/place-rank/app.py`의 GEO v2 채점 로직을 로컬 HTTP 서버에 그대로 적용(`_work/autonews3/geo_check.py`). 원문: `geo-check.json`

| 측정 조건 | 점수 | 등급 |
|---|---|---|
| 로컬 HTTP 서버 (`http://127.0.0.1:8821/`) | **92 / 100** | **S** |
| 도메인 연결 시뮬레이션 (HTTPS + `.example` 도메인 canonical 일치) | **98 / 100** | **S** |

### 영역별 (로컬 92점 기준)
| 영역 | 점수 | 비고 |
|---|---|---|
| ① AI 크롤러 접근성 | 19 / 25 | robots.txt 10/10, llms.txt 6/6, HTTPS 0/4(로컬 http), canonical 3/5(로컬에서 자리표시자 도메인과 불일치 → 배포 시 5/5) |
| ② 구조화 데이터·메타 | 25 / 25 | LocalBusiness+RecyclingCenter·FAQPage·Service·HowTo·WebPage 등 16타입, title 34자, description 117자, OG 3/3, H1 1개, H2 8·H3 15 |
| ③ 인용 친화 콘텐츠 구조 | 25 / 25 | 목록 2개, 표 2개, FAQPage, 수치·단위 22곳, 본문 약 4,115자 |
| ④ 신뢰·출처 신호 | 22.5 / 25 | 운영자 표기, 연락처, 주소, 발행·수정일, 외부 근거 링크 11개, 이미지 alt 10/10, 전환 훅 4.5/7 |

### 남은 감점 (의도적으로 채우지 않음)
- **카카오채널·카톡상담 2.5점** — 청년고물상은 플레이스에 카카오 채널이 확인되지 않아 넣지 않았습니다.
- **HTTPS 4점 + 로컬 canonical 2점** — 로컬 http 측정값이며, 실제 도메인을 HTTPS로 배포하면 98점(S)이 됩니다.
- 네이버 톡톡은 실제 연결된 `talk.naver.com/w5t42h`를 히어로·CTA·오시는 길·푸터에 반영했습니다.

## 5. 렌더 검증 (Playwright Chromium)

원문: `render-check.json` — **전 항목 problems 없음**

| 항목 | 데스크톱 1280×900 | 모바일 360×800 @2x |
|---|---|---|
| 콘솔 에러 / pageerror / 실패 요청 | 0 / 0 / 0 | 0 / 0 / 0 |
| 가로 넘침 | `scrollWidth 1280 = clientWidth 1280` | `scrollWidth 360 = clientWidth 360` |
| 이미지 로드 / alt | 10/10, alt 10/10 | 10/10, alt 10/10 |
| 헤더 | 73px, sticky | 93px, relative(2줄) |
| 하단 고정 전화 바 | 없음(static) | `display:flex`, fixed, 57px |
| FAQ | `<details>` 8개, 클릭 시 열림 확인, 화면 질문 8/8 = JSON-LD 8/8 | 동일 |
| 링크 | `tel:031-466-4560` 10곳, 외부 링크 4곳(플레이스 홈·지도·톡톡·juso.go.kr) | 동일 |
| 금지어 검사 | 우리자원·청년금속자원 0건, ‘주차 가능’ 등 미확인 문구 0건 | 동일 |

- 캡처 환경: `LD_LIBRARY_PATH=/workspace/tmp/sysroot/usr/lib/x86_64-linux-gnu:/workspace/tmp/sysroot/lib/x86_64-linux-gnu` 로 `chromium_headless_shell-1259` 정상 기동.
- 스크린샷: `preview-desktop.png`, `preview-desktop-full.png`, `preview-mobile.png`, `preview-mobile-full.png`.

## 6. 확인된 사실만 사용 (네이버 플레이스 `1710826845`, 2026-12-28)

- 상호 청년고물상 / 고물상, 도로명 경기 안양시 만안구 장내로99번길 49, 지번 경기 안양시 만안구 안양동 711-101
- 전화 031-466-4560(일반 전화), 네이버 톡톡 `talk.naver.com/w5t42h`
- 영업시간 월~토 06:30~18:30(하루 12시간·주 6일), 매주 일요일 정기휴무
- 찾아오는 길: 안양중앙시장 근처, 삼덕공원 맞은편 / 1호선 안양역 1번 출구 도보 13분 약 664m
- 품목: 고철·비철·폐전선·헌옷·에어컨·보일러·폐지 최고가 매입 / 건설현장·철거현장·공장에서 나오는 물건 직접 수거 / 정확한 계량과 계산
- 주차: 플레이스 정보 탭에 등록되지 않음 → “플레이스 정보 미등록 (방문 전 확인)”으로만 표기
- 간판 사진에 보이는 별도 휴대전화 번호는 NAP 통일을 위해 `tel:`·본문에 쓰지 않음

### 지어내지 않은 것
- 매입 단가·가격표, 정산 시점·방식, 방문 견적 비용 → “공개된 고정 단가가 없어 전화 상담·현장 확인 후 안내”로만 표기
- 카카오톡 채널, 예약, 대표자, 사업자번호, 이메일 → 없음

## 7. 도메인 연결 시 교체

```bash
cd deliverables/chungnyeon-geo-autonews
NEW="https://www.chungnyeongomulsang.co.kr"   # 실제 도메인 (끝 슬래시 없이)
sed -i "s#https://www.chungnyeongomulsang.example#$NEW#g" index.html llms.txt robots.txt sitemap.xml
```

교체 대상: canonical, `og:url`·`og:image`, `twitter:image`, JSON-LD의 `@id`·`url`·`image`, robots.txt `Sitemap:`, sitemap.xml `<loc>`, llms.txt 링크. 배포 후 HTTPS·도메인으로 GEO 진단을 다시 돌리면 98점(S)이 됩니다.

## 8. 하지 않은 일
- 외부 배포·Replit 업로드·네이버 플레이스 수정 없음.
- 기존 `deliverables/chungnyeon-geo/` 원본은 수정하지 않았습니다.
