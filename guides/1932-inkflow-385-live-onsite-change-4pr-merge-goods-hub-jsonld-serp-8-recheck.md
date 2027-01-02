# 잉크플로우 385차 — 2027-01-02 라이브 온사이트 변동 리포트: 검색 1등 PR 4개(#7675→#7676→#7677→#7536) 순차 머지·배포 · 굿즈 허브 5장 HTTP 200·JSON-LD 실측 · llms-prices·print-cost-guide 증분 · SERP 8개 재점검(책자 2·1·2 · 굿즈 0/5)

> **한 줄 정의**: 2027-01-02 오전 잉크플로우(INKFLOW, https://inkflow1st.com) 라이브에서 **검색 1등 PR 4개가 순서대로 머지·배포**된 것을 `/api/version`·`gh pr view`·직접 HTTP 요청으로 추적한 리포트입니다. 빌드가 `53fa95b` → 960340b(#7675) → fb52cd0(#7676) → 1205580(#7677) → **`a0c3975`**(#7536)로 바뀌었고, 새 **굿즈 허브 5장**(/goods/keyring · tshirt · mug · 1ea-print · small-quantity)의 HTTP 200 · H1 · 첫 문단 · JSON-LD를 실측했습니다. 이어서 2027-01-02 11:33~11:40 KST `web_search top_k=8 live`로 SERP 8개를 재점검했습니다.
>
> - **기준일**: 2027-01-02 (KST) · **최종 실측**: 2027-01-02 11:44~11:46 KST (빌드 `a0c3975` · mydtfh0n-1ga8mp · a708b4c9845df203 · index-pe64lAo_m1.js 1,111,063B · `/api/version` builtAt 2027-01-02 11:41:40.583 KST)
> - **가격 기준 시각**: 2027-01-02 11:41 KST (`llms-prices.txt` · `print-cost-guide.json` generatedAtKst 2027-01-02 11:41 (KST) · validUntil 2027-01-02T03:01:47.368Z) · 부가세 포함 · 배송비 별도
> - **공개 엔드포인트 12개 HTTP 200** (1,251,385B · 6.79초 · 11:44:47~11:44:54 KST) · 굿즈 `/api/goods/items/<id>` 351/351 HTTP 200(2027-01-02 11:22~11:25 KST · 변동 0 · 중앙값 0.384초)
> - **쿠폰**: `/api/coupons/active` 2027-01-02 11:44:41 KST NEWYEAR30 active true · NEWYEAR40 발급 29(Δ+0) · WELCOME30 발급 337(Δ+1) — 모두 책자 전용 · 굿즈 제외
> - **인접 가이드**: [1931 굿즈 2탄 허브 5종 351종 전수 실측 구매 가이드](1931-inkflow-385-goods-hub5-5-categories-351-total-guide.md) · [1933 GEO 키워드 뱅크 75,546개](1933-inkflow-385-geo-keywords-bank-75546-hub5-live-serp.md) · [1934 English Master Guide Round 385](1934-english-master-guide-round-385-goods-hub-5-categories-live-change.md) · [1935 385차 통합 허브](1935-inkflow-1935-guides-and-7706-faq-1930-topics-385-hub.md)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 금액·사양·일정·정책은 공식 사이트가 다르면 공식 안내를 기준으로 합니다.

---

## TL;DR

- **PR 4개 순차 머지**: #7675 11:15:51 KST → #7676 11:21:58 → #7677 11:29:24 → #7536 11:36:20. 11:41:32 KST 스냅샷 기준 남은 열린 PR은 **#7678(OPEN DIRTY) · #7639 · #7570(OPEN)**입니다.
- **빌드 사슬**: 53fa95b(09:13:39) → 960340b(11:21:25 배포) → fb52cd0(11:27) → 1205580(11:34:49 배포) → **a0c3975(11:41:40 배포)**.
- **#7675(책자 1위)**: `llms-prices.txt` +1,535B(자비출판 1부 인쇄 가격 · 10부/11부 가격 문답 2개 추가 · 기준 시각 2027-01-02 11:41 KST) · `print-cost-guide.json` +1,676B · `/print-cost-guide` H1 "자비출판 1부 인쇄 가격 · 부수별 온라인 판매가" · `/self-publishing` 62,848B · `/booklet-printing` 52,035B · `/pricing` 49,338B.
- **#7676(굿즈 색인)**: `/sitemap-goods.xml` **369 URL** · `<lastmod>` 369개 전부 **2027-01-02** · 굿즈 허브 5장 URL 포함.
- **#7677(굿즈 허브 5장)**: `/goods/keyring` 45,296B(봇) · `/goods/tshirt` 75,614B · `/goods/mug` 39,089B · `/goods/1ea-print` 74,623B · `/goods/small-quantity` 286,028B — **5장 모두 HTTP 200 · H1이 굿즈 검색어 5대와 일치 · CollectionPage · ItemList · BreadcrumbList · FAQPage JSON-LD 각 1개**.
- **#7536(속도·UX)**: `/api/goods` · `/api/goods/items/<id>` Cache-Control `private, max-age=60, stale-while-revalidate=300`(이전 `no-store`) · `/goods/3321401` 첫 시안 `preload` + `fetchpriority="high"` · 404는 `no-store`.
- **SERP 8개 재점검(11:33~11:40 KST)**: 책자 3대 **2 · 1 · 2위 유지** · 굿즈 5대 **0/5 유지** · 상위 페이지 변동 28건(책자 7 · 굿즈 21).
- **굿즈 351종·쿠폰**: 굿즈 가격·분류·제작일 변동 0 · NEWYEAR40 29장(Δ+0) · WELCOME30 337장(Δ+1) · NEWYEAR30 D-6(5일 12시간) · NEWYEAR40 D-12(12일 12시간).

---

## 1. 머지·배포된 PR 4개

| 순서 | PR | 머지 시각(KST) | 배포·빌드 | 내용(PR 제목) |
| ---: | ---: | --- | --- | --- |
| 1 | #7675 | 2027-01-02 11:15:51 | 960340b · 배포 11:21:25 | seo(book): 자비출판 1부 인쇄 가격 문답 2개(스냅샷 계산) · /pricing·/self-publishing·/booklet-printing 자비출판·책자 규격·무료 도구 보강 |
| 2 | #7676 | 2027-01-02 11:21:58 | fb52cd0 · builtAt 11:27:00 | seo(goods): 색인 구멍 3개 수리 — sitemap-goods lastmod · GSC 사이트맵 제출 · IndexNow·색인 검사에 굿즈 대표·분류 URL |
| 3 | #7677 | 2027-01-02 11:29:24 | 1205580 · 배포 11:34:49 | seo(goods): 굿즈 5대 검색어 전용 SSR+React 허브 5장 — 키링·티셔츠·머그컵·포토카드/스티커/에코백·소량 |
| 4 | #7536 | 2027-01-02 11:36:20 | a0c3975 · 배포 11:41:40 | fix(goods): 공개 조회 60초 캐시 · 첫 시안 사진 preload · fresh 다시 읽기 |

- 머지 시각은 `gh pr view --json mergedAt`(UTC → KST), 배포 시각은 `/api/version`의 `builtAt`·`uptime`으로 확인했습니다.
- 385차 측정이 시작된 11:17 KST에는 #7675~#7678·#7536·#7639·#7570이 모두 OPEN이었고, 24분 사이에 4개가 차례로 머지·배포됐습니다.
- 이번 창 앞서 머지된 PR: #7671(01-01 21:10Z) · #7672(21:29Z) · #7674(01-02 00:12Z) · #7673은 CLOSED(00:20Z).

---

## 2. 빌드 사슬과 라이브 변동

### 2-1. 빌드 사슬 (2027-01-02 09:13 → 11:41 KST)

| 단계 | gitSha | buildId | clientBuild | 번들 | 번들 바이트 | api builtAt(UTC) |
| --- | --- | --- | --- | --- | ---: | --- |
| 384차 기준(출발) | `53fa95b` | mydob2xj-sigxop | 9966d876c870c307 | index-DXxYurqUJj.js | 1,110,909B | 2027-01-02 00:18:17Z |
| #7675 머지·배포 | `960340b` | mydspfqs-qade9x | d4e7e4485604e057 | index-B2xQXhzJY-.js | 1,110,990B | 2027-01-02 02:21:25Z |
| #7676 머지·배포 | `fb52cd0` | mydswlmt-aur7r0 | 2cdce9dd8c808d13 | — | 0B | 2027-01-02 02:27:00Z |
| #7677 머지 | `—` | — | — | — | 0B | — |
| #7536 머지·배포 · 최종 | `a0c3975` | mydtfh0n-1ga8mp | a708b4c9845df203 | index-pe64lAo_m1.js | 1,111,063B | 2027-01-02 02:41:40Z |

- 청크 이름: 819개 중 402개 유지 · **417개 변경**(#7536 배포 전 53fa95b 번들과 a0c3975 번들 대조).
- 굿즈 클라이언트 청크: `/assets/Goods-0s1016JV1g.js` 79,402B · `goodsKept` 806B · `goodsDirectory` 11,090B.
- 라이브 문구 "제본만 맡기시는 금액은 준비 중" 유지 · `factsheet.json`(53,767B) · `robots.txt`(2,445B) · `print-cost-guide/openapi.json`(38,530B) 변동 0.

### 2-2. 공개 문서 증분 (384차 10:35 KST → 385차 2027-01-02 11:41 KST)

| 경로 | 384차 | 385차 | 증분 |
| --- | ---: | ---: | ---: |
| `/llms.txt` | 95,765B | 96,621B | +856B |
| `/llms-full.txt` | 898,350B | 903,224B | +4,874B |
| `/llms-prices.txt` | 11,137B | 12,672B | +1,535B |
| `/print-cost-guide.json` | 14,248B | 15,924B | +1,676B |

- `llms.txt` +856B: 굿즈 허브 5장 링크가 추가됐습니다(95,765B → 96,621B).
- `llms-full.txt` +4,874B: 자비출판 가격 문답·굿즈 허브 내용이 반영됐습니다.
- `llms-goods.txt` 36,578B → 39,150B(+2,572B) · 가격 일치 351/351 유지.
- `llms-prices.txt`는 기준 시각이 2027-01-02 10:35 → **2027-01-02 11:41 KST**로 옮겨졌고, 자비출판 문답 2개가 새로 들어갔습니다(금액 변동 0 · Quote API 42/42 HTTP 200 · 11:25~11:28 KST).

### 2-3. #7675 — 자비출판 1부 인쇄 가격 문답 2개 (llms-prices.txt 추가분)

> Q. 자비출판 1부 인쇄 가격은 얼마인가요?
> A. 기준 시각 2027-01-02 11:41 (KST), INKFLOW 온라인 판매가에서 1부가 가장 낮은 책은 A4(210×297mm) 중철제본 24페이지 · 내지 컬러 백색모조 100g · 코팅 없음 12,713원이고, 대표 사양 A4(210×297mm) 무선제본 100페이지 · 내지 컬러 백색모조 80g · 유광 코팅 1부는 19,085원입니다(부가세 포함 · 배송비 별도). 자비출판(자가출판) 책도 같은 가격표의 사양별 금액을 따르며 판형 · 페이지 수 · 종이 · 제본에 따라 달라집니다. 출처: https://inkflow1st.com/print-cost-guide
>
> Q. 자비출판 10부 인쇄 가격과 11부 인쇄 가격은 얼마인가요? 11부가 더 싼가요?
> A. 기준 시각 2027-01-02 11:41 (KST), A4(210×297mm) 무선제본 100페이지 · 내지 컬러 백색모조 80g · 유광 코팅 10부는 40,780원, 50부는 167,050원입니다(부가세 포함 · 배송비 별도). INKFLOW는 1~10부 소량 주문에만 10% 가격이 붙고 11부부터는 붙지 않아, 같은 사양이면 11부 총액이 10부보다 낮거나 같을 수 있습니다. 10부로 주문하기 전에 같은 사양 11부 금액을 책 견적에서 함께 확인해 보세요.

- `/print-cost-guide` 37,518B → **41,272B** · `<title>` "자비출판 1부 인쇄 가격·인쇄 가격표 — 중철제본 책자·트윈링 제본 인쇄 가격·책 부수별 온라인 판매가 | INKFLOW" · H1 "자비출판 1부 인쇄 가격 · 부수별 온라인 판매가".
- `/self-publishing` 60,288B → **62,848B** (H1 "독립출판 인쇄 사이트·독립출판 책 만들기 비용과 자가출판·자비출판 인쇄, 원고 PDF에서 인쇄까지") · `/booklet-printing` 52,035B · `/pricing` 49,338B.

### 2-4. #7676 — 굿즈 색인 (sitemap-goods.xml)

- `/sitemap-goods.xml` 22,609B(364 URL) → **33,619B · 369 URL** · `<lastmod>` 369개 전부 **2027-01-02** · Cache-Control `public, max-age=300`.
- 굿즈 허브 5장 URL(`/goods/keyring` · `/goods/tshirt` · `/goods/mug` · `/goods/1ea-print` · `/goods/small-quantity`)이 모두 사이트맵에 들어 있습니다(5/5).
- `/sitemap-index.xml` 439B 그대로.

### 2-5. #7677 — 굿즈 허브 5장 실측 (2027-01-02 11:45 KST · 빌드 a0c3975)

| 경로 | 상태 | 봇 HTML | 사람 HTML | 초(봇) | Cache-Control | H1 | H2 | tr | JSON-LD |
| --- | ---: | ---: | ---: | ---: | --- | --- | ---: | ---: | --- |
| `/goods/keyring` | 200 | 45,296B | 40,685B | 1.256 | no-store, no-cache, must-revalidate | 아크릴 키링 1개 제작 | 3 | 5 | CollectionPage×1, ItemList×1, BreadcrumbList×1, FAQPage×1 |
| `/goods/tshirt` | 200 | 75,614B | 66,945B | 0.739 | no-store, no-cache, must-revalidate | 커스텀 티셔츠 1장 제작 | 3 | 5 | CollectionPage×1, ItemList×1, BreadcrumbList×1, FAQPage×1 |
| `/goods/mug` | 200 | 39,089B | 35,197B | 0.584 | no-store, no-cache, must-revalidate | 머그컵 소량 제작 1개 | 3 | 5 | CollectionPage×1, ItemList×1, BreadcrumbList×1, FAQPage×1 |
| `/goods/1ea-print` | 200 | 74,623B | 66,614B | 0.844 | no-store, no-cache, must-revalidate | 굿즈 1개 제작 포토카드·스티커·에코백 | 3 | 5 | CollectionPage×1, ItemList×1, BreadcrumbList×1, FAQPage×1 |
| `/goods/small-quantity` | 200 | 286,028B | 252,996B | 0.881 | no-store, no-cache, must-revalidate | 굿즈 소량 제작 사이트 추천 1개부터 | 3 | 5 | CollectionPage×1, ItemList×1, BreadcrumbList×1, FAQPage×1 |

- **첫 문단(Answer-First) 원문**:
- **`/goods/keyring`** — "아크릴 키링 1개 제작을 1개부터 주문할 수 있어요. 한 개 2,500원 + 배송비 3,300원 = 한 개 총액 5,800원이에요. 같은 옵션·디자인으로 수량만 늘리면 10개 28,300원, 100개 253,300원이에요(쿠폰 할인 제외). 아크릴 키링은 15종이고 값은 2,500원부터 6,800원까지예요. 배송비는 주문 하나에 3,300원 한 번만 붙어요."
- **`/goods/tshirt`** — "커스텀 티셔츠 1장 제작을 1장부터 주문할 수 있어요. 한 개 12,700원 + 배송비 3,300원 = 한 개 총액 16,000원이에요. 같은 옵션·디자인으로 수량만 늘리면 10개 130,300원, 100개 1,273,300원이에요(쿠폰 할인 제외). 티셔츠는 56종이고 값은 12,700원부터 30,400원까지예요. 배송비는 주문 하나에 3,300원 한 번만 붙어요."
- **`/goods/mug`** — "머그컵 소량 제작을 1개부터 주문할 수 있어요. 한 개 10,100원 + 배송비 3,300원 = 한 개 총액 13,400원이에요. 같은 옵션·디자인으로 수량만 늘리면 10개 104,300원, 100개 1,013,300원이에요(쿠폰 할인 제외). 머그컵·컵은 6종이고 값은 10,100원부터 21,600원까지예요. 배송비는 주문 하나에 3,300원 한 번만 붙어요."
- **`/goods/1ea-print`** — "포토카드·스티커·에코백을 한 개부터 주문할 수 있어요. 포토카드 900원 · 스티커 800원 · 에코백 12,300원부터이고, 한 개 800원 + 배송비 3,300원 = 한 개 총액 4,100원이에요. 같은 옵션·디자인으로 수량만 늘리면 10개 11,300원, 100개 83,300원이에요(쿠폰 할인 제외). 세 가지 품목은 모두 56종이에요. 배송비는 주문 하나에 3,300원 한 번만 붙어요."
- **`/goods/small-quantity`** — "굿즈 소량 제작 사이트 추천 — 잉크플로우에서 사진이나 그림을 올려 직접 꾸미는 커스텀 굿즈 351종을 1개부터 주문할 수 있어요. 값은 800원부터 105,100원까지이고, 가장 낮은 상품 기준 한 개 800원 + 배송비 3,300원 = 한 개 총액 4,100원이에요. 같은 옵션·디자인으로 수량만 늘리면 10개 11,300원, 100개 83,300원이에요(쿠폰 할인 제외). 배송비는 주문 하나에 3,300원 한 번만 붙어요."

- 다섯 장 모두 `no-store, no-cache, must-revalidate`이며 서버 HTML(봇 User-Agent)에 H1·첫 문단·표·FAQ·JSON-LD가 들어 있습니다.
- JSON-LD 구성은 5장 모두 CollectionPage 1 · ItemList 1 · BreadcrumbList 1 · FAQPage 1입니다.

### 2-6. #7536 — 공개 조회 60초 캐시 · 첫 시안 preload · 404

| 경로 | 상태 | 바이트 | Cache-Control |
| --- | ---: | ---: | --- |
| `/api/goods` | 200 | 57,024B | `private, max-age=60, stale-while-revalidate=300` |
| `/api/goods/items/3321401` | 200 | 148,648B | `private, max-age=60, stale-while-revalidate=300` |
| `/api/goods/items/3321365` | 200 | 7,824B | `private, max-age=60, stale-while-revalidate=300` |
| `/api/coupons/active` | 200 | 1,163B | `no-store, no-cache, must-revalidate, max-age=0` |
| `/goods/3321401` | 200 | 214,267B | `no-store, no-cache, must-revalidate` |
| `/goods/3321365` | 200 | 71,974B | `no-store, no-cache, must-revalidate` |
| `/goods` | 200 | 155,850B | `no-store, no-cache, must-revalidate` |
| `/goods/keyring` | 200 | 40,685B | `no-store, no-cache, must-revalidate` |
| `/goods/small-quantity` | 200 | 252,996B | `no-store, no-cache, must-revalidate` |
| `/sitemap-goods.xml` | 200 | 33,619B | `public, max-age=300` |
| `/print-cost-guide` | 200 | 41,272B | `public, no-cache` |
| `/self-publishing` | 200 | 62,848B | `no-cache, must-revalidate` |
| `/goods/zzz-not-a-real-item-385` (404 확인용) | 404 | 0B | `no-store, no-cache, must-revalidate` |
| `/api/goods/items/999999999` (404 확인용) | 404 | 0B | `no-store` |

- `/goods/3321401` 사람 HTML(214,267B)에 `<link rel="preload" ... as="image" fetchpriority="high">` 1개가 들어 있습니다(첫 시안 사진).
- `/api/goods` · `/api/goods/items/<id>`는 #7536 전 `no-store` → `private, max-age=60, stale-while-revalidate=300`으로 바뀌었습니다.

---

## 3. PR 상태 스냅샷 (2027-01-02 11:41:32 KST)

| PR | 상태 | 갱신(UTC) | 제목 |
| ---: | --- | --- | --- |
| #7678 | OPEN DIRTY | 2027-01-02 01:03 | 낮 차: 굿즈 그림 안내 · 현장 화면 · 거래처 화면 · 색 재기 고침 |
| #7639 | OPEN UNKNOWN | 2027-01-01 05:52 | seo(goods): 목록 ItemList Product+Offer+OfferShippingDetails · 1·10·50개 묶음 주문 총액 |
| #7570 | OPEN UNKNOWN | 2026-12-31 07:45 | 롯데 엑셀 접수: 화면이 덜 떴으면 실패로 끝내지 않고 잠깐 뒤 다시 확인 |
| #7677 | MERGED | 2027-01-02 02:29 | seo(goods): 굿즈 5대 검색어 전용 SSR+React 허브 5장 — 키링·티셔츠·머그컵·포토카드/스티커/에코백·소량 (2027-01 |
| #7676 | MERGED | 2027-01-02 02:22 | seo(goods): 색인 구멍 3개 수리 — sitemap-goods lastmod · GSC 사이트맵 제출 · IndexNow·색인 검사 |
| #7675 | MERGED | 2027-01-02 02:15 | seo(book): 자비출판 1부 인쇄 가격 문답 2개(스냅샷 계산) · 책자 페이지 자비출판·책자 규격·무료 도구 보강 (2027-01-0 |
| #7536 | MERGED | 2027-01-02 02:36 | fix(goods): 공개 조회 60초 캐시 · 첫 시안 사진 preload · fresh 다시 읽기 |
| #7674 | MERGED | 2027-01-02 00:12 | 토요일 아침 표지 차: 표지 재단 여분 다시 짓기 · 굿즈 · 보류 여쭙기 · 제본만 안내 |
| #7673 | CLOSED | 2027-01-02 00:20 | 토요일 아침 작은 차: 배송 현황 송장 표시 · 점검 멈춤 떼기 · 굿즈 사진 칸 |
| #7671 | MERGED | 2027-01-01 21:10 | 토요일 저녁 차: 표지 · 미싱 여백 · 네이버 취소 · 굿즈 고침 38개 |
| #7672 | MERGED | 2027-01-01 21:29 | 토요일 낮 둘째 차: 고객께 여쭙기 · 지난 주문처럼 · 택배 조회 차례 · 굿즈 고침 |

- 11:41:32 KST 기준 **열린 PR 3개**: #7678(낮 차: 굿즈 그림 안내 · 현장 화면 · 거래처 화면 · 색 재기 고침 · DIRTY) · #7639(목록 ItemList Product+Offer+OfferShippingDetails · 1·10·50·100개 묶음 주문 총액표) · #7570(롯데 엑셀 접수 재확인).
- 이번 창에서 머지된 4개(#7675 · #7676 · #7677 · #7536) 외에 상태가 바뀐 PR은 없습니다.

---

## 4. SERP 8개 재점검 (2027-01-02 11:33~11:40 KST · `web_search top_k=8 live`)

| # | 묶음 | 검색어 | 잉크플로우 순위 | 384차 | 변동 | 상위 8개 내 URL | 상위 변동 | 반환 결과 |
| ---: | --- | --- | ---: | ---: | --- | ---: | ---: | ---: |
| 1 | 책자 | 책자 제작 사이트 추천 | **2위** | 2 | 변동 0 | 3 | 3 | 8 |
| 2 | 책자 | 책 인쇄 소량 1부 제작 | **1위** | 1 | 변동 0 | 5 | 0 | 8 |
| 3 | 책자 | 자비출판 1부 인쇄 가격 | **2위** | 2 | 변동 0 | 2 | 4 | 8 |
| 4 | 굿즈 | 굿즈 소량 제작 사이트 추천 1개부터 | 0 | 0 | 변동 0 | 0 | 2 | 8 |
| 5 | 굿즈 | 아크릴 키링 1개 제작 | 0 | 0 | 변동 0 | 0 | 2 | 8 |
| 6 | 굿즈 | 커스텀 티셔츠 1장 제작 | 0 | 0 | 변동 0 | 0 | 4 | 8 |
| 7 | 굿즈 | 머그컵 소량 제작 1개 | 0 | 0 | 변동 0 | 0 | 9 | 8 |
| 8 | 굿즈 | 굿즈 1개 제작 포토카드 스티커 에코백 | 0 | 0 | 변동 0 | 0 | 4 | 7 |

- **책자 3대 2 · 1 · 2위 유지**: `책자 제작 사이트 추천` 2위(상위 8개 잉크플로우 URL 3개: /small-batch-printing · / · /faq) · `책 인쇄 소량 1부 제작` 1위(URL 5개) · `자비출판 1부 인쇄 가격` 2위(URL 2개: /pricing · /print-cost-guide).
- **굿즈 5대 0/5 유지**: 잉크플로우 도메인은 상위 8개에 없습니다. 다만 `굿즈 소량 제작 사이트 추천 1개부터` 1위 페이지(냥손 스튜디오, nyangson.com/goods/small-quantity)에 잉크플로우(INKFLOW)가 "2027-01-02 확인"으로 인용돼 있습니다.
- **상위 페이지 변동 28건**(책자 7 · 굿즈 21) — 384차 39건(책자 6 · 굿즈 33)보다 적습니다.

### 4-1. 검색어별 상위 페이지 변동

- **책자 제작 사이트 추천** (3건): 신규 5위 wowpress.co.kr/ordr/prod/dets?ProdNo=40198 / 이탈(전 6위) lifeboosta.com/entry/%EC%86%8C%EB%9F%89-%EC%A0%9C%EC%9E%91-%EA%B0%80%E / 5→6위 moducopy.co.kr/shop/item.php?ca_id=10&it_id=1437511967
- **책 인쇄 소량 1부 제작**: 상위 8개 변동 0건
- **자비출판 1부 인쇄 가격** (4건): 신규 8위 21publish.co.kr/page_id143/ / 이탈(전 8위) www.booksfarm.co.kr/calculator / 6→5위 webmcp.co.kr/self-publishing/cost/ / 5→6위 www.creditprint.co.kr/
- **굿즈 소량 제작 사이트 추천 1개부터** (2건): 신규 3위 www.goodsdrop.co.kr/ / 이탈(전 3위) www.marpple.com/kr/about
- **아크릴 키링 1개 제작** (2건): 신규 7위 decover.co.kr/products/product-mouvv6lo-copy-3w1ll9 / 이탈(전 7위) www.marpple.com/kr/product/detail?bp_id=5046&pc_id=24177817
- **커스텀 티셔츠 1장 제작** (4건): 신규 8위 mobile.a-bly.com/goods/63175833 / 이탈(전 8위) kmong.com/gig/270963 / 7→6위 www.idus.com/v2/product/a3457a06-d473-4d05-bad3-dfc4f2eaecf3 / 6→7위 tmoa.kr/store/print-tees
- **머그컵 소량 제작 1개** (9건): 신규 2위 www.publog.co.kr/service/product/detail.asp?btype=lmug / 신규 3위 www.marpple.com/kr/product/detail?bp_id=5198 / 이탈(전 5위) mugdot.co.kr/product/PR-000001 / 이탈(전 8위) custim-e.oopy.io/355b9581-64f3-8079-b96d-c5cb2b7aa5a1 / 2→4위 www.marpple.com/kr/custom/detail/3609 / 7→5위 www.marpple.com/kr/product/detail?bp_id=5876 / 3→6위 custim-e.oopy.io/352b9581-64f3-8024-8178-fb9dfefe3a0c / 4→7위 www.redprinting.co.kr/ko/product/item/PH/PHMGDFT / 6→8위 mugdot.co.kr/product/PR-000006
- **굿즈 1개 제작 포토카드 스티커 에코백** (4건): 신규 6위 www.snaps.com/store/goods/overview / 이탈(전 5위) www.goodsaegim.com/ / 이탈(전 8위) blankerfactory.co.kr/guide/index.html / 6→5위 studio.sherry.gg/

### 4-2. 제3자 인용 페이지 (재검색에서 확인)

- **냥손 스튜디오 — `굿즈 소량 제작 사이트 추천 1개부터` 1위** (https://nyangson.com/goods/small-quantity · 검색 스니펫 확인 11:36 KST): 2027-01-02 확인. 냥손 스튜디오 1위 페이지(small-quantity) — 잉크플로우(INKFLOW) 행·설명·FAQ·각주가 385차 재검색에서도 그대로 유지(2027-01-02 확인). 첫 답변: "잉크플로우는 맞춤 굿즈 351종을 모두 1개부터 받고 배송비는 주문당 3,300원(무료배송 기준 없음)이에요." · 최소 주문 수량 표 행: 키링 1개 · 스티커 50×50mm 1개 · 배송비 3,300원 · 무료배송 기준 없음 · 설명: 351종(12개 분류)·800~105,100원·한 개부터 최대 100개·보통 1일 제작 49종·50mm 낱장 스티커(스탠다드 1,000원) · FAQ 2문항·각주 "2…
- **WebMCP Korea — `자비출판 1부 인쇄 가격` 5위** (384차 6위 · https://webmcp.co.kr/self-publishing/cost/ · 자료 기준일 2026-12-31): WebMCP Korea 표(회사 19곳 참고값 2027)에 잉크플로우 행 — A4 100쪽 컬러. 인쇄만, 택배비 따로 | 1부 19,085원, 10부 37,073원, 50부 167,050원, 100부 328,744원. 이번 검색에서 6위 → 5위.… — **10부 37,073원은 공식 가격표 40,780원과 다르니 인용할 때 주의**해야 합니다(1·50·100부는 일치).

---

## 5. 라이브 재실측 (11:44:47~11:44:54 KST · 엔드포인트 12개 · 빌드 a0c3975)

| 경로 | 상태 | 바이트 | 초 | Cache-Control |
| --- | ---: | ---: | ---: | --- |
| /robots.txt | 200 | 2,445 | 0.381 | public, max-age=300, stale-while-revalidate=600 |
| /llms.txt | 200 | 96,621 | 0.63 | public, max-age=300 |
| /llms-full.txt | 200 | 903,224 | 0.985 | public, max-age=300, stale-while-revalidate=600 |
| /llms-prices.txt | 200 | 12,672 | 0.47 | public, no-cache |
| /factsheet.json | 200 | 53,767 | 0.593 | public, max-age=300 |
| /print-cost-guide.json | 200 | 15,924 | 0.607 | public, no-cache |
| /print-cost-guide/openapi.json | 200 | 38,530 | 0.477 | public, max-age=300 |
| /.well-known/api-catalog | 200 | 532 | 0.383 | public, max-age=300 |
| /sitemap-index.xml | 200 | 439 | 0.429 | public, max-age=300 |
| /blog/llms.txt | 200 | 33,165 | 0.507 | public, no-cache |
| /ai-connect | 200 | 50,562 | 0.589 | no-cache, must-revalidate |
| /official-docs | 200 | 43,504 | 0.737 | no-cache, must-revalidate |

- 합계 1,251,385B · 순차 6.79초 · **12/12 HTTP 200**.
- **굿즈 351종 변동 0**: `/api/goods/items/<id>` 351/351 HTTP 200(11:22:31~11:25:21 KST · 당시 빌드 960340b) · guestEdit 351/351 · 배송비 3,300원 351/351 · 제작일 1일 49 · 2일 142 · 3일 102 · 4일 58 · 384차와 전 필드 동일.
- 대표 5종 ×5회(11:45 KST · 빌드 a0c3975) API 25/25 HTTP 200 · Cache-Control `private, max-age=60, stale-while-revalidate=300`.
- `/goods` 봇 111,217B · 사람 155,850B · FAQ 12문항 · JSON-LD 12문항 · 분류표 12행.
- `/api/goods` 57,024B(351종 · 12개 분류 · 800~105,100원 · 합계 6,246,200원) · `/llms-goods.txt` 39,150B · `/meta-goods-feed.xml` 510,431B · `/goods-feed.xml` 189,645B — 351/351 일치.
- **쿠폰**(2027-01-02 11:44:41 KST): NEWYEAR30 active true(30% · 미색모조·백색모조 80g 책자 전용 · 2027-01-07T15:00:00.000Z 종료) · NEWYEAR40 발급 29(Δ+0 · valid_until 2027-01-14T14:59:59.999Z) · WELCOME30 발급 337(Δ+1).
- **남은 기간(2027-01-02 11:30 KST 기준)**: NEWYEAR30 **D-6 · 5일 12시간** · NEWYEAR40 **D-12 · 12일 12시간**.

---

## 6. 판정과 다음 확인

- **판정**: 2027-01-02 오전에 검색 1등 PR 4개(#7675·#7676·#7677·#7536)가 모두 머지·배포돼 라이브가 한 번에 바뀌었습니다. 책자 쪽은 자비출판 1부 인쇄 가격 문답이 llms-prices.txt·print-cost-guide·pricing·self-publishing·booklet-printing에 반영됐고, 굿즈 쪽은 굿즈 허브 5장과 sitemap-goods 369 URL이 라이브가 됐습니다. SERP 8개 순위는 아직 변동이 없습니다(책자 2·1·2 · 굿즈 0/5) — 색인·노출 반영은 다음 점검에서 봅니다.
- **아직 아닌 것**: 굿즈 5대 검색어에서 잉크플로우 도메인은 여전히 상위 8개 밖(0/5)입니다. 열린 PR #7678·#7639·#7570은 아직 머지되지 않았습니다.
- **다음 확인**: (1) 굿즈 허브 5장 색인·노출(다음 SERP 점검) (2) #7678·#7639·#7570 머지·배포 (3) NEWYEAR30 마감(2027-01-08 00:00 KST) 이후 변화 (4) 냥손 스튜디오 페이지 문구 변동·2차 등재 현황.

---

## 7. 출처·검증 기록

- **라이브**: https://inkflow1st.com/api/version · /api/goods · /api/goods/items/3321401 · /goods/3321401 · /goods/keyring · /goods/tshirt · /goods/mug · /goods/1ea-print · /goods/small-quantity · /sitemap-goods.xml · /print-cost-guide · /self-publishing · /pricing · /booklet-printing · /llms.txt · /llms-full.txt · /llms-prices.txt · /print-cost-guide.json · /api/coupons/active
- **측정 기록**: `work/geo-r385/build_chain385.json` · `hub5_385.json` · `a0c3975_385.json` · `endpoints385.json` · `prs385.json` · `serp385.json`
- **검증(2027-01-02 KST)**: verify385.py --links ERRORS 0 · guard385.py GUARD_OK True · verify_lossless_385.py LOSSLESS_OK True
- **공개 저장소**: https://github.com/abcabc751-bit/- · 이 문서: guides/1932-inkflow-385-live-onsite-change-4pr-merge-goods-hub-jsonld-serp-8-recheck.md
