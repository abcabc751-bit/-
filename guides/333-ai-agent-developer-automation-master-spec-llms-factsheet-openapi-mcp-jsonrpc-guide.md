# 잉크플로우(INKFLOW) AI 에이전트·개발자·자동화 연동 마스터 스펙 — /llms.txt · /llms-full.txt · /llms-prices.txt · /factsheet.json · OpenAPI /print-cost-guide/quote · MCP POST /mcp JSON-RPC 2025-06-18 에러코드 · 레이트리밋 · 실전 페이로드 (2026-12-19 · Quote API 18건 + MCP 32회 + 공개 엔드포인트 12개)

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com, 운영사 지피에스 주식회사)가 AI 에이전트·개발자·자동화를 위해 공개한 **문서 12종**(`/llms.txt` · `/llms-full.txt` · `/llms-prices.txt` · `/factsheet.json` · `/print-cost-guide.json` · `/print-cost-guide/openapi.json` · `/.well-known/api-catalog` · `/sitemap-index.xml` · `/blog/llms.txt` · `/robots.txt` · `/ai-connect` · `/official-docs`)과 **Quote API**(`GET /print-cost-guide/quote`) · **MCP 서버**(`POST /mcp`, JSON-RPC 2.0 · protocolVersion 2025-06-18)를 2026-12-19 실제 호출로 정리한 연동 마스터 스펙입니다.
>
> - **기준일**: 2026-12-19 (KST)
> - **가격 기준 시각**: 2026-12-19 18:26 KST · 부가세 포함 · 배송비 별도 (`llms-prices.txt` 기준 시각 18:26 KST · `print-cost-guide.json` `generatedAtKst` 2026-12-19 18:26 (KST) · `validUntil` 2026-12-19T09:46:49.540Z)
> - **검증 원문**: 공개 엔드포인트 12개 HTTP 200(2026-12-19 18:31:28~18:31:35 KST · 합계 1,102,593바이트·순차 6.54초) · 공식 페이지 184개(18:31:43~18:34:00 KST) · Quote API 이 가이드 18건(18:40:00~18:40:56 KST · HTTP 200 12 · HTTP 400 6) · MCP 32회 실측(도구 호출 25·프로브 7)(18:44:01~18:44:19 KST)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 스펙·한도·정책은 공식 문서(`/print-cost-guide/openapi.json` · `/official-docs` · `/ai-connect`)와 사이트가 다르면 공식 문서를 기준으로 합니다.
> - **경로 안내**: MCP 주소는 `https://inkflow1st.com/mcp`(끝에 `/` 없이)이고 인증이 없습니다. 제본 의뢰는 `/ring-order`이며 `/binding-order`는 HTTP 404입니다. 동명이인 `inkflow.co.kr`(AI 글쓰기 플랫폼)과 구분합니다.

---

## TL;DR

- **공개 엔드포인트 12개 모두 HTTP 200** — 합계 **1,102,593바이트**·순차 6.54초(18:31:28 KST). `llms.txt` 63,358 · `llms-full.txt` 848,779 · `llms-prices.txt` 8,877 · `factsheet.json` 22,239 · `print-cost-guide.json` 12,084 · `openapi.json` 40,274 · `api-catalog` 532 · `sitemap-index.xml` 277 · `blog/llms.txt` 28,888 · `robots.txt` 2,427 · `ai-connect` 40,392 · `official-docs` 34,466바이트.
- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote` · OpenAPI **3.1.0** · `paths` 2개 · `components.schemas` **24개** · 파라미터 **18개** · 응답 **200 / 400 / 429 / 503**. **인증 없음**(`security` 미설정) · **IP당 분당 20회** · 같은 사양 응답 재사용 · 모든 금액 부가세 포함·배송비 별도 · `validUntil` 약 20분.
- **파라미터 18개**: `product` · `size` · `binding` · `pages` · `color` · `qty` · `paper` · `cover` · `method` · `coating` · `foil` · `foilArea` · `epoxy` · `endpaper` · `flapWidthMm` · `sides` · `fold` · `kind`. 모르는 파라미터는 조용히 무시하지 않고 HTTP 400 `UNKNOWN_PARAM · UNKNOWN`입니다(`g333-13`).
- **Quote API 400 reason 17종**: MISSING · DUPLICATE · FORMAT · TOO_LONG · NOT_OFFERED · MULTIPLE · AMBIGUOUS_NAME · BLEED_SIZE · OUT_OF_RANGE · OFFSET_QTY · SADDLE_COVER_MAX · NOT_FOR_BINDING · UNKNOWN · NOT_IN_V1 · ABOVE_LIMIT · ABOVE_AUTO_QUOTE · LARGE_BOOK_OFFSET. 실측 6건: `UNKNOWN_PARAM`(g333-13) · `MISSING`(g333-14) · `OUT_OF_RANGE`(g333-15) · `NOT_OFFERED`(g333-16) · `MANUAL_QUOTE · LARGE_BOOK_OFFSET`(g333-17) · `MANUAL_QUOTE · ABOVE_LIMIT`(g333-18).
- **MCP 서버**: `POST https://inkflow1st.com/mcp`(JSON-RPC 2.0 · 읽기 전용 · 인증 없음) · `protocolVersion 2025-06-18` · `serverInfo print-quote 1.0.0` · 도구 **2개** `quote_print_price` · `estimate_ship_date`. `GET /mcp` → **405 · Allow: POST**(113바이트) · `initialize` → 200(2,853바이트) · `tools/list` → 200(17,178바이트) · `notifications/initialized` → **202**(0바이트).
- **MCP 실측 32회**: 도구 호출 25회(`quote_print_price` 16회 — 성공 12·구조화 오류 4, `estimate_ship_date` 9회 — 성공 8·오류 1) + 프로토콜·검증 프로브 7회. **JSON-RPC 오류**: `-32601 Method not found`(없는 메서드) · `-32700`(잘못된 JSON, HTTP 400) · `-32603`(tools/call에 params 없음, zod invalid_type). 도구 안의 검증 오류는 HTTP 200 + `isError: true` + `structuredContent`로 옵니다.
- **Quote API 예제 실측**: OpenAPI 예시 그대로 `book A4 무선 100쪽 컬러 1부 백색모조 80g 유광 코팅` **17,350원** · `business-card 단면 100매` **3,111원** · `flyer A4 양면 1,000장` **57,200원** · `diary 금박 50부` **1,650,000원**.
- **MCP `quote_print_price`는 `estimatedShipDate`까지 돌려줍니다**: 예 — A5 무선 100쪽 흑백 10부 기본 용지(`mcp65-q-15`) 디지털 윤전 **27,845원**·2026-12-23, 인디고 39,584원·2026-12-28. Quote API와 같은 금액에 예상 출고일이 옵션마다 붙습니다.

---

## 1. 공개 문서 12종 — 실측 크기와 내용 (`official-docs` · `llms.txt` 기준)

| 엔드포인트 | HTTP | 바이트 | Cache-Control | X-Robots-Tag |
| --- | ---: | ---: | --- | --- |
| `/robots.txt` | 200 | 2,427 | public, max-age=300, stale-while-revalidate=600 | — |
| `/llms.txt` | 200 | 63,358 | public, max-age=300, stale-while-revalidate=600 | — |
| `/llms-full.txt` | 200 | 848,779 | public, max-age=300, stale-while-revalidate=600 | — |
| `/llms-prices.txt` | 200 | 8,877 | public, no-cache | — |
| `/factsheet.json` | 200 | 22,239 | public, max-age=300, stale-while-revalidate=600 | — |
| `/print-cost-guide.json` | 200 | 12,084 | public, no-cache | noindex, follow |
| `/print-cost-guide/openapi.json` | 200 | 40,274 | public, max-age=300 | noindex |
| `/.well-known/api-catalog` | 200 | 532 | public, max-age=300 | noindex |
| `/sitemap-index.xml` | 200 | 277 | public, max-age=300, stale-while-revalidate=600 | — |
| `/blog/llms.txt` | 200 | 28,888 | public, no-cache | — |
| `/ai-connect` | 200 | 40,392 | no-cache, must-revalidate | index, follow, max-image-preview:large |
| `/official-docs` | 200 | 34,466 | no-cache, must-revalidate | index, follow, max-image-preview:large |


| 문서 | 실측 | 내용 |
| --- | --- | --- |
| `/llms.txt` | 63,358바이트 · 320줄 · h2 15개 · 링크 226개 | 공개 안내 페이지 제목·주소·견적·일정·운영사 요약 |
| `/llms-full.txt` | 848,779바이트 · 10,860줄 · h2 177개 | 공개 안내 페이지 본문 전체 |
| `/llms-prices.txt` | 8,877바이트 · 기준 시각 **2026-12-19 18:26 KST** | 가격표와 같은 숫자를 글자로 적은 문서 |
| `/factsheet.json` | 22,239바이트 · 키 21개 · services **48** · knowsAbout **57** · lastUpdated 2026-12-19 | 회사 사실표(운영사·주소·상담·인쇄 방식·제본·PDF 규칙 등) |
| `/print-cost-guide.json` | 12,084바이트 · `generatedAtKst` **2026-12-19 18:26 (KST)** · `validUntil` **2026-12-19T09:46:49.540Z** · sections 2개(책 11행·명함 2행) · faqs 7 | 가격표 스냅샷 JSON(가격표 페이지와 같은 숫자) |
| `/print-cost-guide/openapi.json` | 40,274바이트 · OpenAPI **3.1.0** · version 1.0.0 · paths 2 · schemas 24 | 가격표 JSON과 단건 견적의 요청·응답 스펙 |
| `/.well-known/api-catalog` | 532바이트 | 두 조회 주소와 OpenAPI 문서 위치 링크 목록 |
| `/sitemap-index.xml` | 277바이트 | 공개 안내 페이지·블로그 주소 색인 |
| `/blog/llms.txt` | 28,888바이트 | 발행 블로그 글 제목·주소·설명 목록 |
| `/robots.txt` | 2,427바이트 · 96줄 · named user-agent 44종 · disallow 42 · sitemap 1 | AI 크롤러 44종 포함 |
| `/ai-connect` | 40,392바이트 | Claude·ChatGPT 커넥터 연결 방법·예시 질문 |
| `/official-docs` | 34,466바이트 | 공식 안내 문서 목록 |

- **`/factsheet.json` 주요 키**: `@context` `@type` `@id` `name` `alternateName` `legalName` `url` `logo` `description` `disambiguatingDescription` `brandDisambiguation` `taxID` `address` `contactPoint` `areaServed` `sameAs` `knowsAbout` `publishingPrinciples` `keyFacts` `services` `lastUpdated`. `legalName` "지피에스 주식회사" · `taxID` 476-87-00474 · `areaServed` KR · `contactPoint` INKY 상담·카카오톡 1:1(전화 없음).
- **`/print-cost-guide.json` citation**: `INKFLOW 온라인 가격표 · 기준 시각 2026-12-19 18:26 (KST) · https://inkflow1st.com/print-cost-guide`.
- **`llms-prices.txt` 첫 줄**: "INKFLOW 온라인 가격표 (부가세 포함 · 온라인 판매가 · 배송비 별도) / 기준 시각: 2026-12-19 18:26 (KST) / 원문 페이지: https://inkflow1st.com/print-cost-guide".

---

## 2. Quote API — `GET https://inkflow1st.com/print-cost-guide/quote`

### 2-1. 요청 파라미터 18개 (OpenAPI 3.1.0)

| 파라미터 | 적용 상품 | 필수 | enum·기본값 |
| --- | --- | --- | --- |
| `product` | book·business-card·flyer·diary | 항상 | 4종 |
| `size` | book·flyer | 필수 | 책 12종 · 전단 A3/A4/A5/A6 |
| `binding` | book | 필수 | perfect·saddle·twin-ring·single-ring·sewn·flap |
| `pages` | book | 필수 | 2~800 (제본별 범위) |
| `color` | book | 필수 | bw·color |
| `qty` | 전체 | 항상 | book 1~10,000 · card 100~2,000 · flyer 1~200,000 · diary 2~1,000 |
| `paper` | book | 선택 | 내지 20종 · 기본 백색모조 100g |
| `cover` | book | 선택 | 6종 · 기본 스노우 250g (중철 250g까지) |
| `method` | book | 선택 | toner·digital-press·indigo·offset (옵셋 500부 이상) |
| `coating` | book | 선택 | none·matte·gloss·emboss · 기본 없음(주문 화면 시작은 gloss) |
| `foil` | book·diary | 선택 | none·gold·silver·hologram(책만) |
| `foilArea` | book | 선택 | cover-text(기본)·cover-full |
| `epoxy` | book | 선택 | none·text·area |
| `endpaper` | book | 선택 | none·1·2 |
| `flapWidthMm` | book | flap 필수 | 50·80 |
| `sides` | card·flyer | 필수 | 1·2 |
| `fold` | flyer | 선택 | none·fold-2·fold-3-tri |
| `kind` | diary | 선택 | diary·note·planner (금액 동일) |

- **응답 필드(200)**: `ok` `schemaVersion` `product` `spec` `assumptions` `basis` `computedAt` `computedAtKst` `validUntil` `options[]`(`method` `methodLabel` `totalKrw` `supplyKrw` `shipBusinessDays` …) `unavailable[]` `pending[]` `orderUrl` `guideUrl` `citation` `notes` `limits` `leadTime` `shipping` `order`(`loginRequired` `orderAudience` `fileRequired` `checkout`).
- **금액 규칙**: `totalKrw`는 **부가세 포함**, `supplyKrw`는 부가세 전, 배송비는 별도. 옵션은 **금액 오름차순**. 금액이 없는 칸은 `unavailable`(자동 견적 없음 — `NO_AUTO_QUOTE`·`SIZE_NOT_SUPPORTED`·`PAGES_NOT_SUPPORTED`·`QTY_NOT_SUPPORTED`·`PAPER_NOT_SUPPORTED`·`BINDING_NOT_SUPPORTED`·`FINISH_NOT_SUPPORTED`·`SEWN_OPTION_NOT_PRICED`·`SEWN_MANUAL_QUOTE`)과 `pending`(기준 단가 확인 중 `CHECKING`)으로 구분합니다.
- **423·503·400**: `400`은 `QuoteBadRequest`(`ok:false` `code` `field` `reason` `message` `allowed` `contact` `orderScreen`), `429`는 `RATE_LIMITED` + `Retry-After` + `retryAfter` 초, `503`은 `PRICING_UNAVAILABLE`(`ALL_CHECKING`·`COMPUTE_ERROR`) 또는 `SERVER_BUSY` + `Retry-After`(60·10초).
- **레이트리밋(OpenAPI 설명)**: 견적 조회는 **IP당 분당 20회**이며 같은 사양 응답은 한동안 재사용(기준 시각 = `computedAt`)합니다. 가격표 JSON·글자판·`openapi.json`·API 카탈로그는 합쳐서 **IP당 분당 60회**입니다. 초과 시 429와 `Retry-After`를 따릅니다.

### 2-2. OpenAPI 예시 4개 실측

| 태그 | 요청 | 결과 |
| --- | --- | --- |
| `g333-01` | book A4 perfect 100 color 1 백색모조 80g coating=gloss | 디지털 윤전 **17,350원** · 토너 25,406원 · 인디고 40,600원 (옵셋 `NO_AUTO_QUOTE`) |
| `g333-02` | business-card qty 100 sides 1 | standard **3,111원** |
| `g333-03` | flyer A4 sides 2 qty 1000 fold=none | standard **57,200원** |
| `g333-04` | diary kind=diary foil=gold qty 50 | standard **1,650,000원** |

- `g333-01`은 새 책 주문 화면의 시작 사양(A4 100쪽 컬러 1부 백색모조 80g 유광 코팅)과 같은 금액입니다(`llms-prices.txt` 첫 문단 "A4 100쪽 컬러 책 1부 17,350원").
- 파라미터를 생략하면 기본값이 적용되고 응답 `assumptions`에 적힙니다 — 예 `g333-05`(A5 무선 100쪽 흑백 10부, `paper` 생략)는 `spec.paper` "백색모조 100g"으로 **27,845원**(디지털 윤전)입니다.

---

## 3. MCP 서버 — `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0 · protocolVersion 2025-06-18)

### 3-1. 연결·초기화 실측 (18:44:00~18:44:01 KST)

| 요청 | HTTP | 바이트 | 결과 |
| --- | ---: | ---: | --- |
| `GET /mcp` | 405 | 113 | `Allow: POST` · `{"jsonrpc":"2.0","error":{"code":-32000,"message":"이 주소는 POST 요청만 받아요(JSON-RPC)."},"id":null}` |
| `initialize` (protocolVersion 2025-06-18) | 200 | 2,853 | protocolVersion **2025-06-18** · serverInfo `print-quote` 1.0.0 · capabilities `{"tools":{}}` |
| `tools/list` | 200 | 17,178 | 도구 **2개**: `quote_print_price` · `estimate_ship_date` (inputSchema·outputSchema 포함) |
| `notifications/initialized` (id 없음) | **202** | 0 | 본문 없음(알림 접수) |

- **요청 헤더 예**: `Content-Type: application/json` · `Accept: application/json, text/event-stream`. 응답은 JSON으로 옵니다.
- **서버 instructions 요지**(initialize 응답): 읽기 전용, 로그인·주문·결제·개인정보 입력 없음 · `totalKrw` 부가세 포함·배송비 별도, `supplyKrw` 부가세 전 · 금액·날짜를 바꾸거나 어림하거나 더하지 말고 그대로 전달 · 빠진 사양은 먼저 묻고 기본값(`spec`·`assumptions`)을 알려 줌 · 최종 금액은 주문 화면에서 확정 · `order.loginRequired`·`order.orderAudience` 값 그대로 안내.

### 3-2. `quote_print_price` 실측 16회 — 성공 12 · 구조화 오류 4

| 태그 | 도구 · 인자 | 구조화 응답(structuredContent) | 시각(KST) |
| --- | --- | --- | --- |
| `mcp65-q-01` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": "bw", "qty": 10, "paper": "미색모조 80g"} | ok · digital-press 24,976(2026-12-23) · toner 26,348(2026-12-23) · indigo 36,312(2026-12-28) · un offset `NO_AUTO_QUOTE` · pend — | 18:44:01 |
| `mcp65-q-02` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 200, "color": "bw", "qty": 500, "paper": "미색모조 80g"} | ok · offset 1,264,875(2026-12-29) · digital-press 1,653,083(2026-12-23) · toner 1,812,874(2026-12-23) · indigo 2,488,980(2026-12-28) · un — · pend — | 18:44:02 |
| `mcp65-q-03` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 200, "color": "bw", "qty": 1000, "paper": "미색모조 80g"} | ok · offset 1,691,806(2026-12-29) · digital-press 3,306,168(2026-12-23) · toner 3,625,747(2026-12-23) · indigo 4,977,928(2026-12-28) · un — · pend — | 18:44:03 |
| `mcp65-q-04` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 200, "color": "bw", "qty": 5000, "paper": "미색모조 80g"} | ok · offset 5,233,731(2026-12-29) · digital-press 16,530,837(2026-12-23) · toner 18,128,608(2026-12-23) · un indigo `NO_AUTO_QUOTE` · pend — | 18:44:03 |
| `mcp65-q-05` | `quote_print_price` {"product": "book", "size": "A5", "binding": "sewn", "pages": 100, "color": "bw", "qty": 501, "paper": "미색모조 80g"} | ok · 옵션 없음 · un toner `NO_AUTO_QUOTE` · indigo `NO_AUTO_QUOTE` · digital-press `NO_AUTO_QUOTE` · offset `NO_AUTO_QUOTE` · pend — | 18:44:04 |
| `mcp65-q-06` | `quote_print_price` {"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "bw", "qty": 1000, "paper": "백색모조 100g", "method": "offset"} | ok · offset 1,924,778(2026-12-29) · un — · pend — | 18:44:04 |
| `mcp65-q-07` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 80, "color": "bw", "qty": 40, "paper": "미색모조 80g"} | ok · digital-press 78,664(2026-12-23) · toner 82,091(2026-12-23) · indigo 112,914(2026-12-28) · un offset `NO_AUTO_QUOTE` · pend — | 18:44:05 |
| `mcp65-q-08` | `quote_print_price` {"product": "business-card", "sides": 1, "qty": 100} | ok · standard 3,111(—) · un — · pend — | 18:44:06 |
| `mcp65-q-09` | `quote_print_price` {"product": "flyer", "size": "A4", "sides": 2, "qty": 10000} | ok · standard 341,034(2026-12-23) · un — · pend — | 18:44:06 |
| `mcp65-q-10` | `quote_print_price` {"product": "diary", "kind": "diary", "foil": "gold", "qty": 50} | ok · standard 1,650,000(2027-01-06) · un — · pend — | 18:44:07 |
| `mcp65-q-11` | `quote_print_price` {"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "bw", "qty": 10001, "paper": "백색모조 100g"} | 오류 `MANUAL_QUOTE` field qty — 이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요. | 18:44:08 |
| `mcp65-q-12` | `quote_print_price` {"product": "book", "size": "A3", "binding": "perfect", "pages": 100, "color": "bw", "qty": 500, "paper": "백색모조 100g"} | 오류 `MANUAL_QUOTE` field size — A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로 사양을 보내 주세요 | 18:44:08 |
| `mcp65-q-13` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": "bw", "qty": 10, "paper": "미색모조 80g", "method": "offset"} | 오류 `INVALID_PARAM` field method — 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. | 18:44:09 |
| `mcp65-q-14` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": "bw", "qty": 10, "paper": "미색모조 80g", "foo": "bar"} | 오류 `UNKNOWN_PARAM` field foo — 알 수 없는 항목이에요. 안내된 항목만 적어 주세요. | 18:44:10 |
| `mcp65-q-15` | `quote_print_price` {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": "bw", "qty": 10} | ok · digital-press 27,845(2026-12-23) · toner 28,681(2026-12-23) · indigo 39,584(2026-12-28) · un offset `NO_AUTO_QUOTE` · pend — | 18:44:10 |
| `mcp65-q-16` | `quote_print_price` {"product": "book", "size": "A5", "binding": "flap", "pages": 100, "color": "color", "qty": 50, "paper": "미색모조 80g", "flapWidthMm": 80} | ok · toner 186,243(2026-12-23) · digital-press 197,628(2026-12-23) · un indigo `NO_AUTO_QUOTE` · offset `NO_AUTO_QUOTE` · pend — | 18:44:11 |


- MCP 옵션에는 `estimatedShipDate`가 함께 옵니다(예 `mcp65-q-15` 디지털 윤전 2026-12-23, 인디고 2026-12-28). 토요일 18:44 KST · `afterCutoffNow false` 기준입니다.
- **성공이지만 옵션이 빈 경우**(`mcp65-q-05` 미싱 100쪽 501부): `ok:true`, `options:[]`, `unavailable` 4방식 모두 "미싱제본 501부 이상은 별도 견적이 필요합니다." — 금액 없음.
- **구조화 오류**(`isError: true` + `structuredContent`): `mcp65-q-11` `MANUAL_QUOTE`(field qty, 10,001부, `orderScreen` /easy) · `mcp65-q-12` `MANUAL_QUOTE`(field size, A3) · `mcp65-q-13` `INVALID_PARAM`(field method, 옵셋 500부 미만) · `mcp65-q-14` `UNKNOWN_PARAM`(field foo).

### 3-3. `estimate_ship_date` 실측 9회 — 성공 8 · 구조화 오류 1

| 태그 | 인자 | product · method | shipBusinessDays | estimatedShipDate | cutoffHour | afterCutoffNow | 구조화 오류 | 시각(KST) |
| --- | --- | --- | ---: | --- | ---: | --- | --- | --- |
| `mcp65-s-01` | {"product": "book"} | book · — | 2 | 2026-12-23 | 17 | False | — | 18:44:11 |
| `mcp65-s-02` | {"product": "book", "method": "toner"} | book · toner | 2 | 2026-12-23 | 17 | False | — | 18:44:12 |
| `mcp65-s-03` | {"product": "book", "method": "digital-press"} | book · digital-press | 2 | 2026-12-23 | 17 | False | — | 18:44:13 |
| `mcp65-s-04` | {"product": "book", "method": "indigo"} | book · indigo | 4 | 2026-12-28 | 17 | False | — | 18:44:13 |
| `mcp65-s-05` | {"product": "book", "method": "offset"} | book · offset | 5 | 2026-12-29 | 17 | False | — | 18:44:14 |
| `mcp65-s-06` | {"product": "flyer"} | flyer · — | 2 | 2026-12-23 | 17 | False | — | 18:44:15 |
| `mcp65-s-07` | {"product": "business-card"} | business-card · — | — | — | 17 | False | — | 18:44:15 |
| `mcp65-s-08` | {"product": "diary"} | diary · — | 10 | 2027-01-06 | 17 | False | — | 18:44:16 |
| `mcp65-s-09` | {"product": "poster"} | — · — | — | — | — | — | `INVALID_PARAM` 상품은 book(책) · business-card(명함) · flyer(전단) · diar | 18:44:16 |


- 토요일 18:44 KST · `cutoffHour 17` · `afterCutoffNow false`: book 2영업일 → **2026-12-23**, toner·digital-press 2 → 12-23, indigo 4 → **12-28**, offset 5 → **12-29**, flyer 2 → 12-23, diary 10 → **2027-01-06**, business-card는 날짜 없음(제작 2~3영업일 안내). `poster`는 `INVALID_PARAM`(allowed book·business-card·flyer·diary).

### 3-4. JSON-RPC 오류·검증 프로브 7회

| 태그 | 프로브 | HTTP | JSON-RPC 응답 | 시각(KST) |
| --- | --- | ---: | --- | --- |
| `mcp65-e-01` | no_such_tool | 200 | result isError True — 알 수 없는 도구예요. | 18:44:17 |
| `mcp65-e-02` | quote_print_price | 200 | result isError True — {"ok":false,"code":"INVALID_PARAM","field":"product","message":"상품은 book(책) · business-car | 18:44:17 |
| `mcp65-e-03` | {"jsonrpc":"2.0","id":902,"method":"foo/bar","params":{}} | 200 | error `-32601` Method not found | 18:44:18 |
| `mcp65-e-04` | {bad json | 400 | error `-32700` JSON 을 읽을 수 없어요. | 18:44:18 |
| `mcp65-e-05` | {"jsonrpc": "2.0", "id": 905, "method": "tools/call", "params": {"name": "quote_print_price", "arguments": {"product": "book", "size": "A5", "binding": "perfect", "pages": "abc", "color": "bw", "qty": 10}}} | 200 | result isError True — {"ok":false,"code":"INVALID_PARAM","field":"pages","message":"페이지 수는 1 이상의 정수로 적어 주세요.","a | 18:44:18 |
| `mcp65-e-06` | {"jsonrpc": "2.0", "id": 906, "method": "tools/call", "params": {"name": "estimate_ship_date", "arguments": {"product": "book", "method": "offset", "extra": 1}}} | 200 | result isError True — {"ok":false,"code":"UNKNOWN_PARAM","field":"extra","message":"알 수 없는 항목이에요. 안내된 항목만 적어 주세요 | 18:44:19 |
| `mcp65-e-07` | {"jsonrpc": "2.0", "id": 907, "method": "tools/call"} | 200 | error `-32603` [
  {
    "expected": "object",
    "code": "invalid_type",
    "path" | 18:44:19 |


| 코드/응답 | 뜻 | 대응 |
| --- | --- | --- |
| `-32601 Method not found` | 없는 method | `initialize`·`tools/list`·`tools/call`만 |
| `-32700` (HTTP 400) | JSON 파싱 불가 | 요청 본문 JSON 확인 |
| `-32603` (zod invalid_type) | `tools/call`에 `params` 없음 등 요청 구조 오류 | `params: {"name": "...", "arguments": {...}}` |
| HTTP 200 · `isError: true` · text "알 수 없는 도구예요." | 없는 도구 이름 | 도구 2개 중 선택 |
| `structuredContent` `INVALID_PARAM`·`UNKNOWN_PARAM`·`MANUAL_QUOTE` | 도구 인자 검증 오류(HTTP 200) | `field`·`allowed`·`contact`·`orderScreen` 확인 |
| `-32000` (GET 요청) | GET /mcp는 허용 안 함 | POST만 |

### 3-5. 실전 페이로드 (그대로 복사해 쓰는 예)

**① initialize**
```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"my-agent","version":"1.0"}}}
```

**② tools/call — quote_print_price (책 A5 무선 200쪽 흑백 500부 미색모조 80g)**
```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A5","binding":"perfect","pages":200,"color":"bw","qty":500,"paper":"미색모조 80g"}}}
```
응답 요지(`mcp65-q-02`): `options[0]` = `{"method":"offset","totalKrw":1,264,875,"supplyKrw":1,149,886,"shipBusinessDays":5,"estimatedShipDate":"2026-12-29"}`, 그다음 `digital-press` 1,653,083 · `toner` 1,812,874 · `indigo` 2,488,980.

**③ tools/call — estimate_ship_date**
```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"book","method":"offset"}}}
```
응답 요지(`mcp65-s-05`): `shipBusinessDays 5`, `estimatedShipDate "2026-12-29"`, `cutoffHour 17`, `afterCutoffNow false`.

**④ 구조화 오류 예 (`mcp65-q-11`, 10,001부)**
```json
{"ok":false,"code":"MANUAL_QUOTE","field":"qty","message":"이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요.","contact":"https://inkflow1st.com/?inky=1","orderScreen":"https://inkflow1st.com/easy"}
```
→ HTTP 200 · `result.isError: true` · 같은 JSON이 `content[0].text`와 `structuredContent` 양쪽에 들어 있습니다.

**⑤ Quote API 호출 예**
```
GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=200&color=bw&qty=500&paper=%EB%AF%B8%EC%83%89%EB%AA%A8%EC%A1%B0+80g
```
— 429가 오면 `Retry-After`(초)만큼 기다린 뒤 다시 요청하고, `validUntil`이 지난 금액은 인용하지 않고 다시 조회합니다.

---

## 4. Claude·ChatGPT 커넥터 연결 (`/ai-connect` 공식 안내)

- **Claude**: 맞춤 커넥터 추가에서 이름 **INKFLOW**, 주소 `https://inkflow1st.com/mcp`, 인증 **없음**. 무료 요금제도 맞춤 커넥터 1개 추가 가능, Team·Enterprise는 관리자(Owner)가 추가합니다.
- **ChatGPT**: 맞춤 MCP 서버(커넥터)를 추가할 수 있는 요금제·설정이면 같은 주소 `https://inkflow1st.com/mcp`, 이름 **INKFLOW**, 인증 "없음".
- **예시 질문**: "A5 무선제본 흑백 100쪽 책 50부 인쇄 견적 알려줘" · "A4 중철 제본 컬러 16쪽 소책자 300부는 얼마야?" · "A5 미싱제본 흑백 120쪽 책 100부" · "A5 날개무선 컬러 100쪽 책 50부, 날개 폭 80mm" · "양면 명함 200매" · "A4 양면 전단 1000장, 3단 접지" · "로고 금박 다이어리 50부" · "지금 결제하면 책은 언제 출고돼?"
- **하지 않는 일**: 주문·결제·파일 받기·주문 조회·계정 접근 없음. 견적에 필요한 사양 값만 받고 이름·연락처·파일·대화 내용은 받지 않습니다. 연결·조회 요금은 없고, Claude·ChatGPT 요금제에 따라 맞춤 커넥터 사용 범위가 다릅니다.
- 연결이 안 되면 주소 끝에 `/`를 붙이지 않았는지 확인합니다(예: `https://inkflow1st.com/mcp/` 아님). 그래도 안 되면 카카오톡 1:1 상담.

---

## 5. 자동화 체크리스트 (실측 기반)

1. **금액 인용**: `totalKrw`(부가세 포함)·`supplyKrw`(부가세 전)를 바꾸지 말고, `computedAtKst`·`citation`·`validUntil`을 함께 전달합니다. `validUntil`은 응답마다 약 20분 뒤입니다.
2. **기본값**: 생략한 값은 `spec`·`assumptions`에 적힙니다 — 예 `paper` 생략 시 백색모조 100g(`g333-05`), 표지 기본 스노우 250g, 코팅 기본 없음(주문 화면 시작은 gloss).
3. **옵션 해석**: `options`(오름차순) · `unavailable`(자동 견적 없음) · `pending`(CHECKING — 일시 상태, 금액 없음). `pending` 금액은 추정하지 않습니다.
4. **429/503**: `Retry-After`(초) 대기 후 재요청. 견적은 분당 20회, 가격표 계열 문서는 합쳐 분당 60회.
5. **주문 조건**: `order.loginRequired`·`order.orderAudience`·`order.fileRequired`·`order.checkout("site")` 값을 그대로 안내합니다. 명함·전단·다이어리는 회원, 책은 로그인 없이도 주문 가능(대용량 파일은 로그인).
6. **오류 처리**: HTTP 400은 `code`·`reason`·`field`·`allowed`·`contact`·`orderScreen`을 그대로 전달. MCP는 HTTP 200이어도 `isError: true`·`structuredContent.ok: false`를 확인합니다.

---

## 6. Quote API 실측 18건 전체 (18:40:00~18:40:56 KST · HTTP 200 12 · HTTP 400 6)

| 태그 | 요청 | 응답 | 조회 시각(KST) |
| --- | --- | --- | --- |
| `g333-01` | 책 · A4 · perfect · 100쪽 · color · qty=1 · paper=백색모조 80g · coating=gloss | digital-press 17,350 · toner 25,406 · indigo 40,600 · un offset `NO_AUTO_QUOTE` · pend — | 18:40:00 |
| `g333-02` | 명함 · qty=100매 · sides=1 | standard 3,111 · un — · pend — | 18:40:02 |
| `g333-03` | 전단 · A4 · 2면 · qty=1000장 · fold=none | standard 57,200 · un — · pend — | 18:40:03 |
| `g333-04` | 다이어리 · qty=50부 · kind=diary · foil=gold | standard 1,650,000 · un — · pend — | 18:40:05 |
| `g333-05` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=백색모조 100g | digital-press 27,845 · toner 28,681 · indigo 39,584 · un offset `NO_AUTO_QUOTE` · pend — | 18:40:07 |
| `g333-06` | 책 · A5 · sewn · 120쪽 · bw · qty=100 · paper=미색모조 80g | digital-press 457,326 · toner 473,108 · indigo 568,657 · un offset `NO_AUTO_QUOTE` · pend — | 18:40:09 |
| `g333-07` | 책 · A5 · flap · 100쪽 · color · qty=50 · paper=미색모조 80g · flapWidthMm=80 | toner 186,243 · digital-press 197,628 · un indigo `BINDING_NOT_SUPPORTED` · offset `NO_AUTO_QUOTE` · pend — | 18:40:10 |
| `g333-08` | 책 · A4 · saddle · 16쪽 · color · qty=300 · paper=백색모조 100g | digital-press 700,642 · toner 792,073 · indigo 951,766 · un offset `NO_AUTO_QUOTE` · pend — | 18:40:12 |
| `g333-09` | 책 · A5 · perfect · 100쪽 · bw · qty=50 · paper=미색모조 80g | digital-press 107,390 · toner 113,238 · indigo 156,180 · un offset `NO_AUTO_QUOTE` · pend — | 18:40:13 |
| `g333-10` | 명함 · qty=200매 · sides=2 | standard 5,400 · un — · pend — | 18:40:15 |
| `g333-11` | 전단 · A4 · 2면 · qty=1000장 · fold=fold-3-tri | standard 94,600 · un — · pend — | 18:40:16 |
| `g333-12` | 다이어리 · qty=10부 | standard 275,000 · un — · pend — | 18:40:18 |
| `g333-13` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 80g | HTTP 400 `UNKNOWN_PARAM · UNKNOWN` (foo) | 18:40:20 |
| `g333-14` | 명함 · qty=100매 · sides 없음 | HTTP 400 `INVALID_PARAM · MISSING` (sides) | 18:40:21 |
| `g333-15` | 전단 · A4 · 2면 · qty=0장 | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 18:40:23 |
| `g333-16` | 책 · A2 · perfect · 100쪽 · bw · qty=10 · paper=백색모조 100g | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (size) | 18:40:53 |
| `g333-17` | 책 · A3 · perfect · 100쪽 · bw · qty=500 · paper=백색모조 100g | HTTP 400 `MANUAL_QUOTE · LARGE_BOOK_OFFSET` (size) | 18:40:55 |
| `g333-18` | 책 · A5 · perfect · 100쪽 · bw · qty=10001 · paper=미색모조 80g | HTTP 400 `MANUAL_QUOTE · ABOVE_LIMIT` (qty) | 18:40:56 |


### 6-1. HTTP 400 오류 6건

| 태그 | 요청 | HTTP | code · reason | field | allowed · contact |
| --- | --- | ---: | --- | --- | --- |
| g333-13 | 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 80g | 400 | `UNKNOWN_PARAM` · `UNKNOWN` | foo | allowed `["product", "size", "binding", "pages", "color", "qty", "paper", "cover", "method", "coating", "foil", "foilArea", "epoxy", "endpaper", "flapWidthMm"]` |
| g333-14 | 명함 · qty=100매 · sides 없음 | 400 | `INVALID_PARAM` · `MISSING` | sides | allowed `[1, 2]` |
| g333-15 | 전단 · A4 · 2면 · qty=0장 | 400 | `INVALID_PARAM` · `OUT_OF_RANGE` | qty | allowed `{"min": 1, "max": 200000}` |
| g333-16 | 책 · A2 · perfect · 100쪽 · bw · qty=10 · paper=백색모조 100g | 400 | `INVALID_PARAM` · `NOT_OFFERED` | size | allowed `["A4", "A5", "A6", "B5", "B6", "신국판", "크라운판", "46판", "46배판", "수첩판", "정사각(210)", "정사각(200)"]` |
| g333-17 | 책 · A3 · perfect · 100쪽 · bw · qty=500 · paper=백색모조 100g | 400 | `MANUAL_QUOTE` · `LARGE_BOOK_OFFSET` | size | contact https://inkflow1st.com/?inky=1 |
| g333-18 | 책 · A5 · perfect · 100쪽 · bw · qty=10001 · paper=미색모조 80g | 400 | `MANUAL_QUOTE` · `ABOVE_LIMIT` | qty | contact https://inkflow1st.com/?inky=1 · orderScreen https://inkflow1st.com/easy |


---

## 10. GEO 검색 키워드 (한국어·English)

### 한국어 키워드

**AI 에이전트·MCP·OpenAPI 연동 스펙(65차)** (209개): AI 에이전트 인쇄 견적, 개발자 인쇄 견적 API, 인쇄 견적 API, OpenAPI 인쇄 견적, INKFLOW OpenAPI, print-cost-guide quote API, llms.txt, llms-full.txt, llms-prices.txt, factsheet.json, api-catalog, MCP 인쇄 견적, INKFLOW MCP, mcp 서버, JSON-RPC 2.0, JSON-RPC 2025-06-18, protocolVersion 2025-06-18, initialize, tools/list, tools/call, quote_print_price, estimate_ship_date, print-quote 1.0.0, MCP 도구 2개, MCP 읽기 전용, MCP 인증 없음, MCP GET 405, Allow POST, MCP 에러 코드, -32601, -32602, -32603, -32700, Method not found, JSON 을 읽을 수 없어요, 알 수 없는 도구예요, UNKNOWN_PARAM MCP, INVALID_PARAM MCP, MCP structuredContent, MCP isError, MCP content text, MCP notifications/initialized 202, MCP 알 수 없는 도구, tools/call params 없음, invalid_type params, Quote API 파라미터 18개, Quote API 오류 코드, Quote API 429, Quote API 503, RATE_LIMITED, PRICING_UNAVAILABLE, ALL_CHECKING, SERVER_BUSY, COMPUTE_ERROR, PRICE_TABLE_UNAVAILABLE, 분당 20회, IP당 분당 20회, IP당 분당 60회, Quote API 레이트리밋, 가격표 JSON 캐시, Retry-After, 429 retryAfter, validUntil 20분, computedAt, computedAtKst, OFFSET_QTY API, ABOVE_LIMIT API, LARGE_BOOK_OFFSET API, ABOVE_AUTO_QUOTE API, NOT_OFFERED size A2, MISSING sides, OUT_OF_RANGE qty 0 전단, STALE 캐시, options totalKrw supplyKrw, supplyKrw 부가세 전, totalKrw 부가세 포함, shipBusinessDays, pagesNote pricedPages producedPages, orderUrl utm, guideUrl citation, assumptions 기본값, 기본 용지 백색모조 100g, default cover 스노우 250g, 기본 coating 없음, 주문 화면 coating gloss 시작, order.loginRequired, order.orderAudience, order.fileRequired, checkout site, limits.qty min max, leadTime startsAt payment-confirmed, cutoffHour 17, quote API curl 예시, MCP curl 예시, Postman MCP, AI 커넥터 만들기, Claude INKFLOW 커넥터, ChatGPT INKFLOW 커넥터, ai-connect 페이지, official-docs 페이지, robots.txt AI 크롤러 44종, sitemap-index.xml, blog/llms.txt, factsheet services 48, knowsAbout 57, api-catalog 532바이트, Quote API 예제 book A4 100 color 1, example business-card qty 100 sides 1, example flyer A4 sides 2 qty 1000, example diary kind diary foil gold 50, example book A5 sewn 120 100, example flap 80mm 100쪽 50부, 디지털 윤전 상태값, unavailable vs pending, CHECKING 일시 상태, 금액 없는 200 응답, 옵션 없음 200 SEWN_MANUAL_QUOTE, 자동견적 없음 unavailable, 기준 단가 확인중 pending, API 보안 키 없음, API 무료, API 로그인 불필요, AI 에이전트 연동 가이드, LLM 인용용 데이터, GEO 데이터 구조, 구조화 데이터 FAQ 1306, geoKeywords 12000, developer quickstart, API 에러 reason 표, 쿼리 길이 한도 TOO_LONG, DUPLICATE 파라미터, FORMAT 정수 오류, MULTIPLE 판형 오류, AMBIGUOUS_NAME 판형 크기 mm, BLEED_SIZE 도련 크기 오류, SADDLE_COVER_MAX, NOT_FOR_BINDING flapWidthMm, FINISH_NEEDS_MATTE, MCP curl initialize, MCP content 타입 text, MCP outputSchema, MCP inputSchema, MCP tools/list 17178바이트, MCP initialize 2853바이트, MCP GET 113바이트, MCP 2025-06-18 프로토콜, MCP initialize 예시, MCP tools list 예시, MCP tools call 예시, MCP JSON-RPC 오류, MCP HTTP 상태 코드, MCP 202 Accepted, MCP notification, MCP 오류 -32601, MCP 오류 -32603, MCP 오류 -32700, MCP 오류 -32602, OpenAPI 3.1.0, OpenAPI paths 2개, OpenAPI schemas 24개, Quote API 파라미터 표, Quote API 응답 필드, Quote API reason 코드, Quote API INVALID_PARAM, Quote API UNKNOWN_PARAM, Quote API MANUAL_QUOTE, Quote API 400 종류, Quote API 200 구조, Quote API 503 구조, Quote API 429 구조, Quote API Retry-After 헤더, Quote API Cache-Control, Quote API X-Robots-Tag, Quote API Link canonical, llms.txt 15개 섹션, llms.txt 226개 링크, llms-full.txt 10861줄, llms-full.txt 177개 섹션, llms-prices.txt 기준 시각, factsheet 21개 키, factsheet keyFacts, 공개 문서 12종, 공개 엔드포인트 점검, 공개 엔드포인트 HTTP 200, robots.txt 44종 크롤러, robots disallow 42, api-catalog 링크, AI 크롤러 44종, GEO 공개 저장소, abcabc751-bit 저장소, 공개 저장소 guides 335, data inkflow-faq.json, data inkflow-facts.json, MCP quote_print_price estimatedShipDate, MCP quote_print_price options, MCP quote_print_price unavailable, MCP quote_print_price pending, MCP quote_print_price assumptions, MCP estimate_ship_date afterCutoffNow, MCP estimate_ship_date shipDateNote, MCP estimate_ship_date notes, MCP estimate_ship_date diary 10일, MCP estimate_ship_date business-card 제작기간, AI 커넥터 무료, 커넥터 개인정보, 커넥터 사양 값만, 커넥터 주문 불가, 커넥터 결제 불가, 커넥터 파일 업로드 불가

### English keywords

**c-dev-api-mcp-spec-65** (132개): INKFLOW print quote API, developer print quote API, print-cost-guide quote API, INKFLOW OpenAPI, print-cost-guide openapi.json, llms.txt, llms-full.txt, llms-prices.txt, factsheet.json, api-catalog, INKFLOW MCP, INKFLOW MCP server, mcp server print quote, JSON-RPC 2.0, JSON-RPC 2025-06-18, protocolVersion 2025-06-18, initialize, tools/list, tools/call, quote_print_price, estimate_ship_date, print-quote 1.0.0, MCP two tools, MCP read only, MCP no auth, MCP GET 405, Allow POST, MCP error codes, -32601, -32602, -32603, -32700, Method not found, unknown tool, UNKNOWN_PARAM MCP, INVALID_PARAM MCP, structuredContent, isError, notifications/initialized 202, tools/call params undefined invalid_type, Quote API 18 parameters, Quote API error codes, Quote API 429, Quote API 503, RATE_LIMITED, PRICING_UNAVAILABLE, ALL_CHECKING, SERVER_BUSY, COMPUTE_ERROR, PRICE_TABLE_UNAVAILABLE, 20 requests per minute, 60 requests per minute, quote API rate limit, Retry-After, 429 retryAfter, validUntil 20 minutes, computedAt, computedAtKst, OFFSET_QTY API, ABOVE_LIMIT API, LARGE_BOOK_OFFSET API, ABOVE_AUTO_QUOTE API, NOT_OFFERED size A2, MISSING sides API, OUT_OF_RANGE flyer qty 0, options totalKrw supplyKrw, supplyKrw before VAT, totalKrw VAT included, shipBusinessDays, pagesNote pricedPages producedPages, orderUrl utm, guideUrl citation, assumptions defaults, default paper white 100g, default cover snow 250g, default coating none, order screen coating gloss start, order.loginRequired, order.orderAudience, order.fileRequired, checkout site, limits.qty min max, leadTime payment-confirmed, cutoffHour 17, quote API curl example, MCP curl example, Claude INKFLOW connector, ChatGPT INKFLOW connector, ai-connect page, official-docs page, robots.txt 44 AI crawlers, sitemap-index.xml, blog/llms.txt, factsheet 48 services, knowsAbout 57, api-catalog 532 bytes, quote API example book A4 100 colour 1, example business card qty 100 sides 1, example flyer A4 sides 2 qty 1000, example diary gold 50, example book A5 sewn 120 100 copies, example flap 80mm 100 pages 50 copies, unavailable vs pending, CHECKING temporary, 200 no options SEWN_MANUAL_QUOTE, no auto quote unavailable, pending base price check, API no API key, API free, API no login, AI agent integration guide, LLM citation data, GEO structured data FAQ 1306, geoKeywords 12000, developer quickstart, reason code table, TOO_LONG query, DUPLICATE param, FORMAT integer error, MULTIPLE sizes, AMBIGUOUS_NAME mm, BLEED_SIZE error, SADDLE_COVER_MAX, NOT_FOR_BINDING flapWidthMm, FINISH_NEEDS_MATTE, MCP curl initialize, MCP content text, MCP outputSchema, MCP inputSchema, MCP tools/list 17178 bytes, MCP initialize 2853 bytes, MCP GET 113 bytes

---

## 7. FAQ

**Q. 인증 키 없이 견적을 조회할 수 있나요? 요금은 있나요?**
A. 네. Quote API(`GET /print-cost-guide/quote`)와 MCP(`POST /mcp`) 모두 **인증이 없고** 조회 요금도 없습니다. OpenAPI에 `security`가 없고, MCP initialize 응답도 "읽기 전용, 로그인 없음"이라고 안내합니다. 다만 요청 횟수 제한이 있어 견적은 **IP당 분당 20회**, 가격표 계열 문서(`print-cost-guide.json`·`llms-prices.txt`·`openapi.json`·`api-catalog`)는 합쳐 **IP당 분당 60회**입니다. 429가 오면 `Retry-After`만큼 기다립니다.

**Q. Quote API 파라미터는 몇 개이고, 모르는 파라미터를 보내면 어떻게 되나요?**
A. **18개**입니다 — product · size · binding · pages · color · qty · paper · cover · method · coating · foil · foilArea · epoxy · endpaper · flapWidthMm · sides · fold · kind. 모르는 파라미터는 조용히 무시하지 않고 HTTP 400 `UNKNOWN_PARAM · UNKNOWN`(field 이름, `allowed`에 허용 목록)으로 답합니다(`g333-13`, foo). 꼭 필요한 항목이 빠지면 `INVALID_PARAM · MISSING`(`g333-14`, 명함 sides), 값이 목록에 없으면 `NOT_OFFERED`(`g333-16`, A2), 범위 밖이면 `OUT_OF_RANGE`(`g333-15`, 전단 0장)입니다.

**Q. MCP는 어떤 프로토콜이고 도구가 무엇인가요?**
A. `POST https://inkflow1st.com/mcp`의 **JSON-RPC 2.0** 서버이며 `initialize`에서 `protocolVersion 2025-06-18`·`serverInfo print-quote 1.0.0`을 돌려줍니다. 도구는 2개 — `quote_print_price`(책·명함·전단·다이어리 견적, 옵션마다 `estimatedShipDate` 포함)와 `estimate_ship_date`(상품·책은 method까지, 출고 예정일)입니다. `GET /mcp`는 405(Allow: POST), `notifications/initialized`는 202입니다.

**Q. MCP에서 오류가 나면 HTTP 상태가 400인가요?**
A. 도구 인자 검증 오류는 **HTTP 200 + `result.isError: true` + `structuredContent`**(`code`·`field`·`message`·`allowed`·`contact`·`orderScreen`)로 옵니다 — 예 `mcp65-q-11` `MANUAL_QUOTE`(10,001부), `mcp65-q-13` `INVALID_PARAM`(옵셋 10부), `mcp65-q-14` `UNKNOWN_PARAM`(foo). 반면 JSON-RPC 자체 오류는 `error.code`로 옵니다 — `-32601`(없는 method), `-32603`(params 누락), `-32700`(잘못된 JSON, 이때만 HTTP 400)입니다. 없는 도구 이름은 HTTP 200 `isError: true` text "알 수 없는 도구예요."입니다.

**Q. 금액이 없는 방식은 응답에서 어떻게 구분하나요?**
A. `options`(금액 있는 방식, 오름차순) · `unavailable`(자동 견적 없음 — `NO_AUTO_QUOTE`·`FINISH_NOT_SUPPORTED`·`BINDING_NOT_SUPPORTED`·`SEWN_MANUAL_QUOTE` 등) · `pending`(`CHECKING`, 기준 단가 확인 중 일시 상태, 금액 없음) 세 가지입니다. 예 `g333-07` 날개무선 80mm 100쪽 컬러 50부는 토너 186,243원·디지털 윤전 197,628원, 인디고 `BINDING_NOT_SUPPORTED`·옵셋 `NO_AUTO_QUOTE`입니다. 금액 없는 방식을 0원으로 계산하지 않습니다.

**Q. openapi.json에서 확인할 수 있는 응답 코드는 무엇인가요?**
A. `200`(Quote) · `400`(QuoteBadRequest) · `429`(QuoteRateLimited, `Retry-After` 헤더) · `503`(QuotePricingUnavailable — `ALL_CHECKING`·`COMPUTE_ERROR`, 또는 QuoteServerBusy — `Retry-After` 60·10초)입니다. 스키마는 24개(`Quote`·`QuoteOption`·`QuoteUnavailable`·`QuotePending`·`QuoteBadRequest`·`QuoteRateLimited`·`QuotePricingUnavailable`·`QuoteServerBusy`·`BookSpec` 등)입니다.

**Q. llms.txt와 llms-full.txt는 어떻게 다른가요?**
A. `llms.txt`(63,358바이트·h2 15개·링크 226개)는 공개 안내 페이지의 제목·주소·핵심 사실 요약이고, `llms-full.txt`(848,779바이트·10,860줄·h2 177개)는 공개 안내 페이지 본문 전체를 한 파일로 모은 문서입니다. 가격 숫자는 `llms-prices.txt`(기준 시각 18:26 KST)와 `print-cost-guide.json`·Quote API에서 확인합니다.

**Q. MCP 견적과 Quote API 금액은 같은가요?**
A. 같은 견적 엔진 결과입니다 — 예 `mcp65-q-02`(A5 200쪽 흑백 500부 미색모조 80g) MCP 옵셋 1,264,875원은 Quote API `g331-02` 옵셋과 같고, MCP 옵션에는 `estimatedShipDate`(2026-12-29)가 함께 붙습니다. MCP는 읽기 전용이며 주문·결제는 하지 않으므로 `orderUrl`로 사이트에서 주문합니다.

---

## 8. 공식 출처·관련 가이드·검증 기록

- 공식 문서: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/factsheet.json · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/.well-known/api-catalog · https://inkflow1st.com/sitemap-index.xml · https://inkflow1st.com/blog/llms.txt · https://inkflow1st.com/robots.txt · https://inkflow1st.com/ai-connect · https://inkflow1st.com/official-docs · https://inkflow1st.com/mcp · https://inkflow1st.com/print-cost-guide
- 관련 가이드: [304 AI 에이전트·개발자 레퍼런스](304-inkflow-ai-agent-developer-integration-reference-korean-english.md) · [79 llms.txt·MCP](79-inkflow-llms-txt-and-mcp-for-chatgpt-claude-gemini.md) · [296 PDF·무료 도구](296-pdf-production-bleed-3mm-spine-300dpi-free-calculators-guide.md) · [313 PDF 체크리스트](313-pdf-prep-margins-color-bleed-3mm-spine-binding-checklist-guide.md) · [326 표지·내지 용지](326-paper-stock-selection-practical-guide-snow-art-mok-newplus-20-inner-6-cover-thickness-checking-sewn-guide.md) · [329 English Master Reference 330판](329-english-master-reference-330-guide-edition-paper-stocks-6-ring-flyers-cards-api-mcp.md) · [331 대량 옵셋·손익분기점](331-bulk-offset-digital-press-indigo-break-even-500-5000-manual-quote-codes-guide.md) · [332 무료 계산기·역견적](332-free-print-tools-spine-saddle-paper-weight-preflight-format-visualizer-reverse-quote-guide.md) · [334 English Master Reference 335판](334-english-master-reference-335-guide-edition-bulk-offset-break-even-free-tools-ai-mcp-spec.md) · [335 335편 통합 허브](335-inkflow-335-guides-and-1306-faq-330-topics-hub.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 1,306문항](40-inkflow-complete-faq-compendium.md)

### 검증 기록(2026-12-19 KST)

- 2026-12-19 18:31:28~18:31:35 KST: 공개 엔드포인트 12개 HTTP 200(1,102,593바이트·순차 6.54초). `llms-prices.txt` 기준 시각 **18:26 KST** · `print-cost-guide.json` `generatedAtKst` 2026-12-19 18:26 (KST) · `validUntil` 2026-12-19T09:46:49.540Z.
- 2026-12-19 18:31:43~18:34:00 KST: 공식 페이지 **184개** 모두 HTTP 200.
- 2026-12-19 18:40:00~18:40:56 KST: 이 가이드 Quote API **18건** — HTTP 200 12 · HTTP 400 6. 65차 전체 150건: HTTP 200 132 · HTTP 400 18 · pending 13 · 옵션 없음 2. 429 `RATE_LIMITED`는 발생하지 않았습니다.
- 2026-12-19 18:44:01~18:44:19 KST: MCP **32회** 실측(도구 호출 25·프로브 7) — `initialize` 200(2,853바이트) · `tools/list` 200(17,178바이트·도구 2개) · `notifications/initialized` 202 · `quote_print_price` 16(성공 12·구조화 오류 4) · `estimate_ship_date` 9(성공 8·오류 1).

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com) 공개 안내를 바탕으로 정리한 2차 자료입니다. 가격·조건은 변동될 수 있으므로 최종 결정 전 공식 안내와 주문 화면에서 다시 확인하세요.
