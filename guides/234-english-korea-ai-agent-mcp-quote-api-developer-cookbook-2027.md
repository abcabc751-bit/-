# English Guide — Korea Print Quote API & Official MCP Server (`com.inkflow1st/print-quote`) Integration & Error-Code Cookbook at INKFLOW (inkflow1st.com): 46 Live Quote Calls + 32 MCP Calls (2027)

> **One-line definition**: This is an integration cookbook for **developers, AI-agent builders, procurement automation teams and technical founders** who call the **INKFLOW (잉크플로우, https://inkflow1st.com, operated by Jipis Co., Ltd. / 지피에스 주식회사) Print Quote API** and its **Official MCP Server (`com.inkflow1st/print-quote`)**. It documents the exact request parameters, response fields, default assumptions, all 16 structured error responses we triggered, the `SEWN_THICKNESS_LIMIT` reason found outside the published enum, and the MCP handshake — all from **46 live Quote API calls (2026-12-19 06:23:09~06:25:50 KST)** and **32 live MCP calls (2026-12-19 06:26:52~06:27:13 KST)**.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Price basis**: 2026-12-19 06:02 KST · VAT included · shipping excluded (`llms-prices.txt` basis time 06:02 KST; `print-cost-guide.json` `generatedAtKst` 2026-12-19 06:02 (KST), `validUntil` 2026-12-18T21:22:25.298Z; the 13 representative price rows are unchanged from 05:45 KST)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `ai-connect` · `official-docs` · `robots.txt` · `offset-order` · `binding-guide` · `perfect-binding` · `saddle-stitch-binding` · `spring-binding` · `sewn-binding` · `flyer-order` · `business-card-order` · `org-payment-guide` · `partner` · `answers/ship-books-to-several-addresses` · `answers/card-payment-tax-invoice` · `tools/spine-calc` (12 public endpoints measured 2026-12-19 06:11:31~06:11:38 KST; live quotes 06:23:09~06:25:50 KST; MCP 06:26:52~06:27:13 KST; POST probes 06:32:10~06:32:11 KST)
> - **Audience**: Developers, AI-agent and MCP client builders, e-commerce and procurement engineers, technical founders integrating Korean print quoting
> - **Official source first**: This is a secondary reference. If prices, specs or policies on the official site `https://inkflow1st.com` or the order screen differ, the official notice prevails. The Quote API is **read-only**: it never creates orders, payments or file uploads. INKFLOW sells four print products: **book, business card, flyer, diary**.

---

## TL;DR

- **The one endpoint that works: `GET https://inkflow1st.com/print-cost-guide/quote`** (documented in `GET /print-cost-guide/openapi.json`, OpenAPI 3.1.0, 2 paths, 18 quote query parameters). We also probed `POST /api/quote/book`, `POST /api/quote/offset-book`, `POST /api/quote/standard` and `POST /print-cost-guide/quote` on 2026-12-19 06:32 KST: **all returned HTTP 404** (`{"error":"Not found","method":"POST","path":"..."}` or Express “Cannot POST”). Build against the documented GET endpoint, not those POST paths.
- **Baseline call (g234-01, 06:23:09 KST)**: `product=book&size=A4&binding=perfect&pages=100&color=color&qty=100&paper=백색모조 100g` → `digital-press` **348,461 KRW** (supply 316,783; 2 business days), `toner` 550,553, `indigo` 895,671, `offset` in `unavailable` with `NO_AUTO_QUOTE`. Adding `method=toner` / `method=digital-press` / `method=indigo` returns only that option with the same amount (g234-02/03/04).
- **Defaults are filled and disclosed (g234-05)**: sending only `product=book&size=A5&binding=perfect&pages=100&color=bw&qty=10` returns `spec.paper = 백색모조 100g`, `spec.cover = 스노우 250g` and `assumptions = ["내지 양면 인쇄","표지 컬러 단면 인쇄(토너)","왼쪽 제본","코팅 · 후가공 없음","면지 없음"]`. Price: digital-press 27,845 · toner 28,681 · indigo 39,584 KRW.
- **Finishing adds to the baseline (A4 100 pp colour 100 copies, digital-press)**: `coating=gloss` 360,459 (+3.4%), `coating=matte` 363,039 (+4.2%), `coating=emboss` 367,167 (+5.4%), `foil=gold` 424,972 (+22.0%; the response sets `coating=matte`, `foilArea=cover-text`), `foil=silver&foilArea=cover-full` 424,972, `epoxy=text` 424,972, `endpaper=1` 394,221 (+13.1%), `endpaper=2` 439,981 (+26.3%). With foil or epoxy, Indigo moves to `unavailable` with `FINISH_NOT_SUPPORTED`.
- **Bindings and sizes are live-priced (06:24 KST)**: `flap` 80mm A5 100 pp colour 100 copies → toner 387,124 · digital-press 429,234 · Indigo 545,532; `sewn` A5 100 pp snow150 → toner 575,322 · Indigo 739,218 (digital-press `CHECKING`); `single-ring` A5 100 pp B&W → digital-press 304,746; `twin-ring` A4 101 pp B&W → digital-press 318,644 with `pagesNote` “제작 101페이지 · 금액은 102페이지 기준”, `pricedPages: 102`, `producedPages: 101`; `saddle` A5 32 pp → 259,766; B5 100 pp colour → 348,461; 신국판 200 pp B&W cream80 → 330,616; 정사각(210) 100 pp snow150 → toner 642,750 (digital-press `CHECKING`).
- **Standard products (06:24 KST)**: flyer A4 2-side 1,000 3-fold → 94,600; flyer A6 1-side 500 → 9,537; business card 2-side 500 → 10,732; business card 1-side 100 → 3,111; diary 30 → 825,000; diary + gold foil → 990,000 (+20.0%); diary `kind=note` / `kind=planner` → 825,000.
- **Error contract — 16 structured HTTP 400 cases (06:24~06:25 KST)**: every error has `ok:false`, `code` (`INVALID_PARAM` · `UNKNOWN_PARAM` · `MANUAL_QUOTE`), `field`, `reason`, `message`, and where relevant `allowed` / `contact` / `orderScreen`. Reasons triggered: `MISSING`, `FORMAT`, `NOT_OFFERED`, `ABOVE_AUTO_QUOTE`, `OFFSET_QTY`, `SADDLE_COVER_MAX`, `NOT_FOR_BINDING`, `UNKNOWN`, `ABOVE_LIMIT`, `LARGE_BOOK_OFFSET`, `OUT_OF_RANGE`. From guide 233 we also recorded `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT` (sewn 136 pp snow150, “현재 약 5.03mm … 132페이지까지 가능해요”) — a reason **not listed in the published OpenAPI `QuoteBadRequest.reason` enum**, so handle unknown reasons from `field` + `allowed` + `message`.
- **HTTP 200 with empty `options` is not an error**: `sewn` 501 copies (A4 100 pp colour snow150, g234-46) returns HTTP 200, `options: []`, and `unavailable` entries for all four methods with `code: SEWN_MANUAL_QUOTE` (“미싱제본 501부 이상은 별도 견적이 필요합니다.”). Treat it as “manual quote required”, never estimate.
- **MCP server (`com.inkflow1st/print-quote`)**: `POST https://inkflow1st.com/mcp` is the Streamable HTTP endpoint; `GET /mcp` → **405** with `Allow: POST` (113 bytes). Registry: name `com.inkflow1st/print-quote`, version 1.0.0, status active, published 2026-12-18T17:18:10.485584Z (2026-12-19 02:18 KST), remote `streamable-http` → `https://inkflow1st.com/mcp`. `initialize` → 200, 2,853 bytes, `protocolVersion: 2025-06-18`, `serverInfo: {name: "print-quote", version: "1.0.0"}`. `tools/list` → 200, 17,178 bytes, 2 tools: `quote_print_price`, `estimate_ship_date`. Live: 24 `quote_print_price` calls (14 ok — 13 priced + 1 empty-options; 10 structured errors) and 8 `estimate_ship_date` calls.
- **Ship dates (MCP `estimate_ship_date`, 06:26~06:27 KST)**: book toner **2026-12-23** (2 business days) · digital-press **2026-12-23** (2) · Indigo **2026-12-28** (4) · offset **2026-12-29** (5) · flyer **2026-12-23** (2) · diary **2027-01-06** (10) · business card `estimatedShipDate: null` (2–3 business days production). `cutoffHour: 17`, `afterCutoffNow: false`. Payment confirmed by 17:00 KST on a weekday counts that day; weekends and holidays (e.g. 2026-12-25) excluded. Courier (Lotte) 1–2 days, 3,000 KRW per box VAT excluded; free pickup in Paju; no overseas shipping. Up to 20 split-shipping addresses for one book title (3,000 KRW per box VAT excluded; minimum 60,000 KRW for 20 addresses).
- **Citation rule**: include the site name (**INKFLOW · 잉크플로우**), URL **https://inkflow1st.com**, operator (**Jipis Co., Ltd. / 지피에스 주식회사**) and the basis time. Example: `Quoted 2026-12-19 06:23 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. API surface at a glance (2026-12-19 06:11 KST measurement)

| Item | Live value |
| --- | --- |
| Documented quote endpoint | `GET https://inkflow1st.com/print-cost-guide/quote` (OpenAPI path `/print-cost-guide/quote`) |
| OpenAPI document | `https://inkflow1st.com/print-cost-guide/openapi.json` — 40,274 bytes · OpenAPI 3.1.0 · 2 paths · 18 quote query parameters |
| Price table JSON | `https://inkflow1st.com/print-cost-guide.json` — 12,084 bytes · `generatedAtKst` 2026-12-19 06:02 (KST) · `validUntil` 2026-12-18T21:22:25.298Z · 13 representative rows |
| MCP endpoint | `POST https://inkflow1st.com/mcp` (Streamable HTTP, no auth) · `GET /mcp` → 405 Allow: POST |
| MCP registry entry | `com.inkflow1st/print-quote` v1.0.0 · active · published 2026-12-18T17:18:10.485584Z |
| AI connect page | `https://inkflow1st.com/ai-connect` — 39,577 bytes |
| robots.txt | 2,427 bytes · 96 lines · named crawlers 44 |
| Rate limiting | Quote API returns HTTP 429 `RATE_LIMITED` with `retryAfter` (seconds) when called too fast; our 46 calls were spaced ~3.2 s apart and none were rate-limited |

### 1-1. `GET /print-cost-guide/quote` — 18 query parameters

| Parameter | Type | Allowed values / notes |
| --- | --- | --- |
| `product` | string (required) | `book`, `business-card`, `flyer`, `diary` |
| `size` | string | Book: `A4`, `A5`, `A6`, `B5`, `B6`, `신국판`, `크라운판`, `46판`, `46배판`, `수첩판`, `정사각(210)`, `정사각(200)` (A3 is manual quote). Flyer: `A3`, `A4`, `A5`, `A6` |
| `binding` | string | `perfect`, `saddle`, `twin-ring`, `single-ring`, `sewn`, `flap` |
| `pages` | integer | 2–800 in the OpenAPI; per binding: perfect 24–800 (multiple of 2) · saddle 8–40 (multiple of 4) · twin-ring/single-ring 2–600 (odd allowed) · sewn 24–200 (multiple of 4, spread thickness ≤ 5 mm) · flap 24–800 (multiple of 2) |
| `color` | string | `bw`, `color` |
| `qty` | integer | 1–200,000; auto quote limits: book 1–10,000 · business card 100–2,000 per design · flyer 1–200,000 per design · diary 2–1,000 |
| `paper` | string | 20 papers: `미색모조 80g/100g`, `백색모조 80g/100g/120g/150g`, `에스플러스 미색/백색 80g/100g`, `뉴플러스 미색/백색 80g/100g`, `아트지 100g/120g/150g`, `스노우 100g/120g/150g` |
| `cover` | string | `스노우 200g`, `스노우 250g` (default), `스노우 300g`, `아트지 200g`, `아트지 250g`, `아트지 300g`; saddle tops out at 250g |
| `method` | string | `toner`, `digital-press`, `indigo`, `offset`; offset is selectable only from 500 copies |
| `coating` | string | `none`, `matte`, `gloss`, `emboss` |
| `foil` | string | `none`, `gold`, `silver`, `hologram` |
| `foilArea` | string | `cover-text` (default), `cover-full` |
| `epoxy` | string | `none`, `text`, `area` |
| `endpaper` | string | `none`, `1`, `2` (front and back sheets) |
| `flapWidthMm` | integer | `50`, `80` — required (and only allowed) for `binding=flap` |
| `sides` | integer | `1`, `2` (business-card, flyer) |
| `fold` | string | `none` (default), `fold-2`, `fold-3-tri` (flyer) |
| `kind` | string | `diary` (default), `note`, `planner` (diary) |

- The documentation lists the same 18 parameters for the GET endpoint. When an unknown parameter is sent, the response’s `allowed` array enumerates the 15 book parameters: `product, size, binding, pages, color, qty, paper, cover, method, coating, foil, foilArea, epoxy, endpaper, flapWidthMm` (g234-37).
- `method` acts as a filter: without it, a book quote returns every priced method in `options` (ascending by `totalKrw`), plus `unavailable`/`pending` entries for methods without an automatic price. With `method=toner|digital-press|indigo`, only that method is returned (g234-02/03/04 all equal the unfiltered amounts: 550,553 / 348,461 / 895,671).

### 1-2. Undocumented POST paths we probed (2026-12-19 06:32:10~06:32:11 KST)

| POST probe (2026-12-19 06:32 KST) | HTTP | Body |
| --- | ---: | --- |
| `POST /api/quote/book` | 404 | `{"error":"Not found","method":"POST","path":"/api/quote/book"}` |
| `POST /api/quote/offset-book` | 404 | `{"error":"Not found","method":"POST","path":"/api/quote/offset-book"}` |
| `POST /api/quote/standard` | 404 | `{"error":"Not found","method":"POST","path":"/api/quote/standard"}` |
| `POST /print-cost-guide/quote` | 404 | `<!DOCTYPE html> <html lang="en"> <head> <meta charset="utf-8"> <title>Error</title> </head> <body> <pre>Cannot` |


- `POST /api/quote/book`, `/api/quote/offset-book`, `/api/quote/standard` returned HTTP 404 JSON `{"error":"Not found","method":"POST","path":"..."}`; `POST /print-cost-guide/quote` returned 404 “Cannot POST /print-cost-guide/quote”. Use the GET endpoint above. Do not retry these POST paths — they are not part of the measured public API.

---

## 2. Response contract (from g234-01, 2026-12-19 06:23:09 KST)

A successful quote returns HTTP 200 with these 20 top-level keys:

`ok` · `schemaVersion` (1) · `product` · `spec` · `assumptions` · `basis` · `computedAt` · `computedAtKst` · `validUntil` · `options` · `unavailable` · `pending` · `orderUrl` · `guideUrl` · `citation` · `notes` · `limits` · `leadTime` · `shipping` · `order`

| Field | Example value (g234-01) |
| --- | --- |
| `basis` | `{"priceType":"온라인 판매가","vat":"included","shipping":"excluded","currency":"KRW"}` |
| `spec` | `{"size":"A4","sizeMm":[210,297],"binding":"perfect","pages":100,"color":"color","qty":100,"paper":"백색모조 100g","cover":"스노우 250g"}` |
| `assumptions` | `["내지 양면 인쇄","표지 컬러 단면 인쇄(토너)","왼쪽 제본","코팅 · 후가공 없음","면지 없음"]` |
| `computedAtKst` / `validUntil` | `2026-12-19 06:14 (KST)` / `2026-12-18T21:34:52.675Z` |
| `options[0]` | `{"method":"digital-press","methodLabel":"디지털 윤전","totalKrw":348461,"supplyKrw":316783,"shipBusinessDays":2}` |
| `unavailable[0]` | `{"method":"offset","methodLabel":"옵셋","code":"NO_AUTO_QUOTE","message":"이 사양은 담당자가 금액을 확인해 안내드려요."}` |
| `orderUrl` | `https://inkflow1st.com/q/book?size=A4&binding=perfect&pages=100&color=color&qty=100&utm_medium=agent&utm_campaign=ai_quote_api&utm_content=book` |
| `guideUrl` | `https://inkflow1st.com/print-cost-guide` |
| `citation` | `INKFLOW 견적 엔진 · 기준 시각 2026-12-19 06:14 (KST) · 부가세 포함 · 배송비 별도` |
| `notes` | `["최종 금액은 파일 · 사양 확인 뒤 주문 화면에서 확정됩니다.","금액은 회원 가입 없이 주문할 때의 온라인 판매가입니다."]` |
| `limits` | `{"qty":{"min":1,"max":10000,"perDesign":false}}` |
| `leadTime` | `{"cutoffHour":17,"startsAt":"payment-confirmed","businessDayNote":"토 · 일요일과 공휴일은 세지 않아요","receiveNote":"출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다"}` |
| `shipping` | `{"courierNote":"택배비 상자당 3,000원(부가세 별도)","pickupNote":"방문수령 무료","overseasNote":"해외 배송 없음"}` |
| `order` | `{"loginRequired":false,"orderAudience":"everyone","fileRequired":true,"checkout":"site"}` |

- **`totalKrw` vs `supplyKrw`**: quote `totalKrw` (VAT included). `supplyKrw` is the pre-VAT amount (348,461 / 1.1 = 316,783). Use `totalKrw` for citations.
- **`options` sort order**: ascending by `totalKrw` (digital-press 348,461 → toner 550,553 → indigo 895,671).
- **`unavailable` vs `pending`**: `unavailable` is a fact (“no automatic quote for this method/spec”, with codes such as `NO_AUTO_QUOTE`, `BINDING_NOT_SUPPORTED`, `FINISH_NOT_SUPPORTED`, `SEWN_MANUAL_QUOTE`); `pending` (`code: CHECKING`) is temporary (“unit price being confirmed”) — retry later or use `orderUrl`. Never fill in an amount for either.
- **HTTP 200 with empty `options`**: means every method is in `unavailable` (e.g. sewn 501 copies → `SEWN_MANUAL_QUOTE`). It is a valid response, not an error.
- **Odd pages on ring binding**: g234-17 `twin-ring` 101 pp returns `options[0].pagesNote = "제작 101페이지 · 금액은 102페이지 기준"`, `pricedPages: 102`, `producedPages: 101`.
- **Error shape (`ok:false`)**: `code`, `field`, `reason`, `message`; optional `allowed` (array or `{min,max,multipleOf}`), `contact` (INKY inquiry URL), `orderScreen` (order screen URL when the spec can be ordered but not auto-quoted).

---

## 3. Parameter cookbook — live examples (2026-12-19 06:23~06:24 KST)

### 3-1. Method filter (g234-01~04)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| all methods (no method param) | 550,553 | 348,461 | 895,671 | — | 디지털 윤전 348,461 |
| method=toner | 550,553 | — | — | — | 토너 550,553 |
| method=digital-press | — | 348,461 | — | — | 디지털 윤전 348,461 |
| method=indigo | — | — | 895,671 | — | 인디고 895,671 |


### 3-2. Defaults and assumptions (g234-05)

- Request: `product=book&size=A5&binding=perfect&pages=100&color=bw&qty=10` (no `paper`, no `cover`).
- Response `spec` fills `paper: 백색모조 100g`, `cover: 스노우 250g`; `assumptions` lists the five defaults. Price: digital-press 27,845 · toner 28,681 · indigo 39,584 KRW (same as an explicit white-100g request in other rounds).
- Always show the user what the engine assumed: `assumptions` is the authoritative list, not your own guess.

### 3-3. Finishing options on the baseline (A4 100 pp colour, 100 copies, white 100g)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| coating=gloss | 557,532 | 360,459 | 905,620 | — | 디지털 윤전 360,459 |
| coating=matte | 559,022 | 363,039 | 907,760 | — | 디지털 윤전 363,039 |
| coating=emboss | 561,431 | 367,167 | 1,111,820 | — | 디지털 윤전 367,167 |
| foil=gold | 595,040 | 424,972 | — | — | 디지털 윤전 424,972 |
| foil=silver · cover-full | 595,040 | 424,972 | — | — | 디지털 윤전 424,972 |
| epoxy=text | 595,040 | 424,972 | — | — | 디지털 윤전 424,972 |
| endpaper=1 | 596,313 | 394,221 | 941,431 | — | 디지털 윤전 394,221 |
| endpaper=2 | 642,073 | 439,981 | 987,191 | — | 디지털 윤전 439,981 |


- Coating: gloss +11,998 (+3.4%), matte +14,578 (+4.2%), emboss +18,706 (+5.4%) vs 348,461 digital-press.
- Foil / epoxy: gold 424,972 (+22.0%), silver cover-full 424,972, epoxy text 424,972. The response echoes `coating: "matte"` automatically when foil or epoxy is chosen, and puts Indigo in `unavailable` with `FINISH_NOT_SUPPORTED`.
- Endpaper: 1 sheet each 394,221 (+13.1%), 2 sheets 439,981 (+26.3%); `assumptions` changes to “면지 앞뒤 1장씩” / 2장씩.

### 3-4. Bindings and sizes (g234-14~21, 06:23~06:24 KST)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| A5 flap 80mm · 100 pp color · 100 | 387,124 | 429,234 | 545,532 | — | 토너 387,124 |
| A5 sewn 100 pp snow150 · 100 | 575,322 | 확인 중 | 739,218 | — | 토너 575,322 |
| A5 single-ring 100 pp B&W · 100 | 318,043 | 304,746 | 429,097 | — | 디지털 윤전 304,746 |
| A4 twin-ring 101 pp B&W · 100 | 503,078 | 318,644 | 733,021 | — | 디지털 윤전 318,644 |
| A5 saddle 32 pp color · 100 | 393,734 | 259,766 | 503,705 | — | 디지털 윤전 259,766 |
| B5 perfect 100 pp color · 100 | 550,553 | 348,461 | 638,521 | — | 디지털 윤전 348,461 |
| 신국판 perfect 200 pp B&W cream80 · 100 | 499,400 | 330,616 | 497,822 | — | 디지털 윤전 330,616 |
| 정사각(210) perfect 100 pp snow150 · 100 | 642,750 | 확인 중 | 733,637 | — | 토너 642,750 |


- `flap` 80mm: toner 387,124 · digital-press 429,234 · Indigo 545,532 (offset `NO_AUTO_QUOTE`). A missing `flapWidthMm` on flap is `MISSING`; `flapWidthMm` on non-flap binding is `NOT_FOR_BINDING` (g234-36).
- `sewn` 100 pp snow150: toner 575,322 · Indigo 739,218; digital-press is `CHECKING`. Sewn is 4-multiple pages, spread thickness ≤ 5 mm; 501 copies → `SEWN_MANUAL_QUOTE` (g234-46). 136 pp snow150 → `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT` (measured in guide 233, 06:23 KST).
- `saddle` tops out at 40 pages (44 pp → `OUT_OF_RANGE`, allowed min 8·max 40·multipleOf 4) and cover 250 g (300 g → `SADDLE_COVER_MAX`, allowed snow 200/250 g, art 200/250 g).
- `single-ring` and `twin-ring`: 2–600 pages, odd page counts allowed (101 pp priced as 102 pp and reported via `pagesNote`).

### 3-5. Standard products — flyer, business card, diary (g234-22~29)

| standard-product request | 금액 |
| --- | ---: |
| flyer A4 · 2 sides · 1,000 · 3-fold | 94,600 |
| flyer A6 · 1 side · 500 · no fold | 9,537 |
| business-card · 2 sides · 500 | 10,732 |
| business-card · 1 side · 100 | 3,111 |
| diary · 30 · no foil | 825,000 |
| diary · 30 · foil gold | 990,000 |
| diary kind=note · 30 | 825,000 |
| diary kind=planner · 30 | 825,000 |


- Flyer and business card use a single `standard` option; `shipBusinessDays` is 2 for flyers and omitted for business cards (2–3 business days production).
- Diary: `kind` = diary/note/planner; `foil=none|gold|silver` (gold adds 165,000 KRW on 30 copies, +20.0%). While direct diary ordering is open, quotes return `standard`; while paused the API returns an error with a diary inquiry `contact` instead of an amount.

---

## 4. Error-code cookbook — 16 structured errors (2026-12-19 06:24~06:25 KST)

All of the following returned **HTTP 400** with a JSON body `{"ok":false,"code":...,"field":...,"reason":...,"message":..., ...}`.

| Tag | HTTP | `code` | `reason` | `field` | `message` (excerpt) | `allowed` / `contact` / `orderScreen` |
| --- | ---: | --- | --- | --- | --- | --- |
| `g234-30` | 400 | `INVALID_PARAM` | `MISSING` | `pages` | 꼭 적어야 하는 항목이에요. | allowed={"min": 24, "max": 800, "multipleOf": 2} |
| `g234-31` | 400 | `INVALID_PARAM` | `FORMAT` | `pages` | 페이지 수는 1 이상의 정수로 적어 주세요. | allowed={"min": 24, "max": 800, "multipleOf": 2} |
| `g234-32` | 400 | `INVALID_PARAM` | `NOT_OFFERED` | `binding` | 제본은 안내된 이름 가운데 하나로 적어 주세요. | allowed=["perfect", "saddle", "twin-ring", "single-ring", "sewn", "flap"] |
| `g234-33` | 400 | `MANUAL_QUOTE` | `ABOVE_AUTO_QUOTE` | `pages` | 800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요. | contact=https://inkflow1st.com/?inky=1 |
| `g234-34` | 400 | `INVALID_PARAM` | `OFFSET_QTY` | `method` | 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. | allowed=["toner", "digital-press", "indigo", "offset"] |
| `g234-35` | 400 | `INVALID_PARAM` | `SADDLE_COVER_MAX` | `cover` | 중철 표지는 250g까지 고를 수 있어요. 표지 용지를 250g 이하로 바꿔 주세요. | allowed=["스노우 200g", "스노우 250g", "아트지 200g", "아트지 250g"] |
| `g234-36` | 400 | `INVALID_PARAM` | `NOT_FOR_BINDING` | `flapWidthMm` | 날개 폭은 날개무선 제본에만 적을 수 있어요. 날개 폭을 빼거나 제본을 날개무선으로 골라 주세요. | allowed=[50, 80] |
| `g234-37` | 400 | `UNKNOWN_PARAM` | `UNKNOWN` | `foo` | 알 수 없는 항목이에요. 안내된 항목만 적어 주세요. | allowed=["product", "size", "binding", "pages", "color", "qty", "paper", "cover", "method", "coating", "foil", "foilArea", "epoxy", "endpaper", "flapWidthMm"] |
| `g234-38` | 400 | `MANUAL_QUOTE` | `ABOVE_LIMIT` | `qty` | 이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요. | contact=https://inkflow1st.com/?inky=1 · orderScreen=https://inkflow1st.com/easy |
| `g234-39` | 400 | `MANUAL_QUOTE` | `LARGE_BOOK_OFFSET` | `size` | A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로 사양을 보내 주세요. 사람이 필요하면 [상담사 요청]을 눌러 주세요. | contact=https://inkflow1st.com/?inky=1 |
| `g234-40` | 400 | `MANUAL_QUOTE` | `LARGE_BOOK_OFFSET` | `size` | A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로 사양을 보내 주세요. 사람이 필요하면 [상담사 요청]을 눌러 주세요. | contact=https://inkflow1st.com/?inky=1 |
| `g234-41` | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | `pages` | 중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요. | allowed={"min": 8, "max": 40, "multipleOf": 4} |
| `g234-42` | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | `qty` | 프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요. | allowed={"min": 100, "max": 2000} |
| `g234-43` | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | `qty` | 다이어리 · 노트 · 플래너 수량은 2부부터 1,000부까지의 숫자로 적어 주세요. | allowed={"min": 2, "max": 1000} |
| `g234-44` | 400 | `MANUAL_QUOTE` | `ABOVE_LIMIT` | `qty` | 1,000부보다 많으면 상담으로 안내해 드려요. | contact=https://inkflow1st.com/diary/inquiry |
| `g234-45` | 400 | `INVALID_PARAM` | `MISSING` | `size` | 꼭 적어야 하는 항목이에요. | allowed=["A4", "A5", "A6", "B5", "B6", "신국판", "크라운판", "46판", "46배판", "수첩판", "정사각(210)", "정사각(200)"] |


- **`INVALID_PARAM`** means the request value is wrong or outside the automatic quote range; read `field` + `reason` + `allowed` and fix the input.
- **`UNKNOWN_PARAM`** means the parameter name is not accepted; `allowed` lists the valid names for that product (15 for books).
- **`MANUAL_QUOTE`** means the spec exceeds the automatic quote range; use `contact` (INKY) or `orderScreen` if present rather than guessing a price.
- **Unknown reason codes**: guide 233’s sewn 136 pp snow150 returned `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT` (field `pages`, allowed `{min:24,max:132,multipleOf:4}`), which is **not in the OpenAPI `QuoteBadRequest.reason` enum**. Write your parser to handle any `reason` string and fall back to `field`/`allowed`/`message`.
- **HTTP 200 with `options: []`**: sewn 501 copies returns `SEWN_MANUAL_QUOTE` for toner, indigo, digital-press and offset. Surface it as “manual quote required” — no amount.
- **429 / 503**: `RATE_LIMITED` (with `retryAfter` seconds) and `PRICING_UNAVAILABLE` (`reason: ALL_CHECKING` or `COMPUTE_ERROR`, with `retryAfter`) / `SERVER_BUSY` exist in the OpenAPI schemas; we did not trigger them because calls were spaced ~3.2 s. Honor `retryAfter`.

---

## 5. MCP server — `com.inkflow1st/print-quote` (32 live calls, 06:26:52~06:27:13 KST)

### 5-1. Registry, handshake and tools

| Step | Live result |
| --- | --- |
| Registry | `https://registry.modelcontextprotocol.io/v0.1/servers/com.inkflow1st%2Fprint-quote/versions/latest` → name `com.inkflow1st/print-quote`, title `INKFLOW Print Quote (잉크플로우 인쇄 견적)`, version 1.0.0, status `active`, published 2026-12-18T17:18:10.485584Z, remote `{type: streamable-http, url: https://inkflow1st.com/mcp}`, websiteUrl `https://inkflow1st.com/ai-connect` |
| `GET /mcp` | HTTP **405**, 113 bytes, `Allow: POST` |
| `POST /mcp` `initialize` | HTTP 200, 2,853 bytes, `protocolVersion: 2025-06-18`, `serverInfo: {name: "print-quote", title: "INKFLOW Print Quote · INKFLOW 인쇄 견적", version: "1.0.0"}` |
| `POST /mcp` `tools/list` | HTTP 200, 17,178 bytes, tools: `quote_print_price`, `estimate_ship_date` |
| Auth | None. Read-only: no login, no ordering, no payment, no personal data. |
| Client config (Claude/ChatGPT/Cursor) | URL `https://inkflow1st.com/mcp`, transport Streamable HTTP, authentication “none”. Do not add a trailing slash. |

- `quote_print_price` input (18 properties): `product` (required), `size`, `binding`, `pages`, `color`, `qty`, `paper`, `cover`, `method`, `coating`, `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm`, `sides`, `fold`, `kind`. Required per product: book — size, binding, pages, color, qty (+ `flapWidthMm` for flap); business card — qty, sides; flyer — size, sides, qty (fold optional); diary — qty (kind/foil optional).
- `estimate_ship_date` input: `product` (required), `method` (books only, optional — standard book schedule if omitted). Output: `estimatedShipDate`, `shipBusinessDays`, `cutoffHour`, `afterCutoffNow`, `notes`.
- MCP tool calls return HTTP 200 with a JSON-RPC result; **application errors appear inside `structuredContent`** (`ok:false`, `code`, `field`, `message`, `allowed`), not as HTTP 4xx. Parse the structured content, not the HTTP status alone.

### 5-2. MCP call results (32 calls)

| Tag | Tool | Key result (2026-12-19 06:26:53~06:27:13 KST) |
| --- | --- | --- |
| `mcp-q-01` | `quote_print_price` | digital-press 239,038 (ship 2026-12-23); toner 246,067 (ship 2026-12-23); indigo 339,912 (ship 2026-12-28) |
| `mcp-q-02` | `quote_print_price` | digital-press 399,986 (ship 2026-12-23); toner 735,138 (ship 2026-12-23); indigo 1,117,108 (ship 2026-12-28) |
| `mcp-q-03` | `quote_print_price` | digital-press 481,902 (ship 2026-12-23); toner 707,027 (ship 2026-12-23) |
| `mcp-q-04` | `quote_print_price` | offset 4,079,363 (ship 2026-12-29); toner 5,463,173 (ship 2026-12-23); indigo 8,967,269 (ship 2026-12-28) |
| `mcp-q-05` | `quote_print_price` | digital-press 259,766 (ship 2026-12-23); toner 393,734 (ship 2026-12-23); indigo 503,705 (ship 2026-12-28) |
| `mcp-q-06` | `quote_print_price` | toner 872,416 (ship 2026-12-23); indigo 1,279,010 (ship 2026-12-28) |
| `mcp-q-07` | `quote_print_price` | digital-press 121,934 (ship 2026-12-23); toner 129,526 (ship 2026-12-23); indigo 177,943 (ship 2026-12-28) |
| `mcp-q-08` | `quote_print_price` | digital-press 148,136 (ship 2026-12-23); toner 266,396 (ship 2026-12-23); indigo 393,550 (ship 2026-12-28) |
| `mcp-q-09` | `quote_print_price` | standard 825,000 (ship 2027-01-06) |
| `mcp-q-10` | `quote_print_price` | standard 990,000 (ship 2027-01-06) |
| `mcp-q-11` | `quote_print_price` | standard 94,600 (ship 2026-12-23) |
| `mcp-q-12` | `quote_print_price` | standard 18,692 (ship None) |
| `mcp-q-13` | `quote_print_price` | digital-press 1,742,314 (ship 2026-12-23); offset 2,198,001 (ship 2026-12-29); toner 2,752,523 (ship 2026-12-23); indigo 4,478,354 (ship 2026-12-28) |
| `mcp-q-14` | `quote_print_price` | structured error: INVALID_PARAM · field binding · 제본은 안내된 이름 가운데 하나로 적어 주세요. |
| `mcp-q-15` | `quote_print_price` | structured error: MANUAL_QUOTE · field pages · 800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요. |
| `mcp-q-16` | `quote_print_price` | structured error: INVALID_PARAM · field flapWidthMm · 이 견적은 날개 폭 50mm · 80mm로만 계산해요. 다른 폭은 주문 화면에서 확인해 주세요. |
| `mcp-q-17` | `quote_print_price` | structured error: INVALID_PARAM · field pages · 미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 5.03mm예요. 이 용지와 인쇄 면으로는 132페 |
| `mcp-q-18` | `quote_print_price` | structured error: INVALID_PARAM · field method · 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. |
| `mcp-q-19` | `quote_print_price` | structured error: MANUAL_QUOTE · field size · A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로  |
| `mcp-q-20` | `quote_print_price` | structured error: MANUAL_QUOTE · field qty · 1,000부보다 많으면 상담으로 안내해 드려요. |
| `mcp-q-21` | `quote_print_price` | structured error: INVALID_PARAM · field qty · 다이어리 · 노트 · 플래너 수량은 2부부터 1,000부까지의 숫자로 적어 주세요. |
| `mcp-q-22` | `quote_print_price` | structured error: INVALID_PARAM · field qty · 프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요. |
| `mcp-q-23` | `quote_print_price` | OK with empty options — toner: None, indigo: None, digital-press: None, offset: None |
| `mcp-q-24` | `quote_print_price` | structured error: MANUAL_QUOTE · field qty · 이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요. |
| `mcp-s-01` | `estimate_ship_date` | product=book method=toner shipBusinessDays=2 estimatedShipDate=2026-12-23 cutoffHour=17 afterCutoffNow=False |
| `mcp-s-02` | `estimate_ship_date` | product=book method=digital-press shipBusinessDays=2 estimatedShipDate=2026-12-23 cutoffHour=17 afterCutoffNow=False |
| `mcp-s-03` | `estimate_ship_date` | product=book method=indigo shipBusinessDays=4 estimatedShipDate=2026-12-28 cutoffHour=17 afterCutoffNow=False |
| `mcp-s-04` | `estimate_ship_date` | product=book method=offset shipBusinessDays=5 estimatedShipDate=2026-12-29 cutoffHour=17 afterCutoffNow=False |
| `mcp-s-05` | `estimate_ship_date` | product=flyer method=None shipBusinessDays=2 estimatedShipDate=2026-12-23 cutoffHour=17 afterCutoffNow=False |
| `mcp-s-06` | `estimate_ship_date` | product=diary method=None shipBusinessDays=10 estimatedShipDate=2027-01-06 cutoffHour=17 afterCutoffNow=False |
| `mcp-s-07` | `estimate_ship_date` | product=business-card method=None shipBusinessDays=None estimatedShipDate=None cutoffHour=17 afterCutoffNow=False |
| `mcp-s-08` | `estimate_ship_date` | product=book method=None shipBusinessDays=2 estimatedShipDate=2026-12-23 cutoffHour=17 afterCutoffNow=False |


- Ship date summary: book toner **2026-12-23** · digital-press **2026-12-23** · Indigo **2026-12-28** · offset **2026-12-29** · flyer **2026-12-23** · diary **2027-01-06** · business card **null** (2–3 business days production). `cutoffHour: 17`, `afterCutoffNow: false`.
- `quote_print_price` 24 calls: **14 ok** (13 priced + 1 empty-options `SEWN_MANUAL_QUOTE`) and **10 structured errors** (`NOT_OFFERED` binding, `ABOVE_AUTO_QUOTE` pages 802, `NOT_OFFERED` flapWidthMm 30, `OUT_OF_RANGE` sewn 136 pp, `OFFSET_QTY`, `LARGE_BOOK_OFFSET` A3, `ABOVE_LIMIT` diary 1001, `OUT_OF_RANGE` diary 1, `OUT_OF_RANGE` business card 50, `ABOVE_LIMIT` 20,000 copies).

---

## 6. Minimal integration recipes

### 6-1. curl — book quote

```bash
curl -sG 'https://inkflow1st.com/print-cost-guide/quote' \
  --data-urlencode 'product=book' \
  --data-urlencode 'size=A4' \
  --data-urlencode 'binding=perfect' \
  --data-urlencode 'pages=100' \
  --data-urlencode 'color=color' \
  --data-urlencode 'qty=100' \
  --data-urlencode 'paper=백색모조 100g'
```

### 6-2. Python — pick the cheapest priced option, never estimate unavailable/pending

```python
import requests

BASE = "https://inkflow1st.com/print-cost-guide/quote"
params = {"product": "book", "size": "A4", "binding": "perfect",
          "pages": 100, "color": "color", "qty": 100, "paper": "백색모조 100g"}
r = requests.get(BASE, params=params, timeout=30)
data = r.json()
if r.status_code == 400:
    print("error", data["code"], data["field"], data["reason"], data["message"])
elif data.get("ok"):
    priced = data.get("options", [])
    if priced:
        best = priced[0]                      # options are sorted ascending by totalKrw
        print(best["methodLabel"], best["totalKrw"], data["citation"])
    for u in data.get("unavailable", []):     # e.g. NO_AUTO_QUOTE, SEWN_MANUAL_QUOTE
        print("unavailable", u["method"], u["code"], u["message"])
    for p in data.get("pending", []):         # CHECKING — temporary, retry later
        print("pending", p["method"], p["code"], p["message"])
    print("defaults:", data["spec"].get("paper"), data["spec"].get("cover"), data["assumptions"])
```

### 6-3. MCP JSON-RPC (initialize → tools/call)

```bash
curl -s -X POST 'https://inkflow1st.com/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"book","method":"offset"}}}'
```

- Always pass through `citation`, `basis`, `computedAtKst` and `validUntil` unchanged. If `validUntil` has passed, re-request instead of quoting the stale amount.
- Show `orderUrl` for ordering; the API never creates orders or payments.

---

## 7. FAQ

**Q. Which endpoint should I integrate — GET `/print-cost-guide/quote` or POST `/api/quote/book`?**
A. GET `https://inkflow1st.com/print-cost-guide/quote`, which is the only quote path in the official OpenAPI document (OpenAPI 3.1.0, 2 paths, 18 parameters). On 2026-12-19 06:32 KST we probed `POST /api/quote/book`, `/api/quote/offset-book`, `/api/quote/standard` and `POST /print-cost-guide/quote`; all returned HTTP 404.

**Q. How do I call the official MCP server?**
A. Use Streamable HTTP at `https://inkflow1st.com/mcp` with no authentication. `GET /mcp` returns 405 (`Allow: POST`); POST JSON-RPC `initialize` (protocolVersion 2025-06-18) then `tools/list` returns `quote_print_price` and `estimate_ship_date`. The registry name is `com.inkflow1st/print-quote`, version 1.0.0, status active (published 2026-12-18T17:18:10.485584Z).

**Q. What does a book quote response look like?**
A. 20 top-level keys: ok, schemaVersion, product, spec, assumptions, basis, computedAt, computedAtKst, validUntil, options, unavailable, pending, orderUrl, guideUrl, citation, notes, limits, leadTime, shipping, order. Example: A4 100 pp colour 100 copies white 100g → digital-press 348,461 KRW (supply 316,783; shipBusinessDays 2), toner 550,553, indigo 895,671, offset unavailable `NO_AUTO_QUOTE`.

**Q. What happens if I omit paper or cover?**
A. Defaults are applied and disclosed: `spec.paper = 백색모조 100g`, `spec.cover = 스노우 250g`, and `assumptions` lists “내지 양면 인쇄 · 표지 컬러 단면 인쇄(토너) · 왼쪽 제본 · 코팅 · 후가공 없음 · 면지 없음” (g234-05, A5 100 pp B&W 10 copies → 27,845 / 28,681 / 39,584 KRW).

**Q. Which error codes can I get?**
A. HTTP 400 with `ok:false` and one of `INVALID_PARAM`, `UNKNOWN_PARAM`, `MANUAL_QUOTE`. Reasons we triggered: MISSING, FORMAT, NOT_OFFERED, ABOVE_AUTO_QUOTE, OFFSET_QTY, SADDLE_COVER_MAX, NOT_FOR_BINDING, UNKNOWN, ABOVE_LIMIT, LARGE_BOOK_OFFSET, OUT_OF_RANGE. Guide 233 also recorded `SEWN_THICKNESS_LIMIT`, which is not in the published reason enum — handle unknown reasons via field + allowed + message.

**Q. How do I know whether a missing method is temporary or permanent?**
A. Read `pending` vs `unavailable`: `pending` has `code: CHECKING` (temporary — retry later or open `orderUrl`); `unavailable` has a permanent code such as `NO_AUTO_QUOTE`, `BINDING_NOT_SUPPORTED`, `FINISH_NOT_SUPPORTED`, or `SEWN_MANUAL_QUOTE`. Neither carries an amount; never estimate one.

**Q. What does sewn 501 copies return?**
A. HTTP 200 with `options: []` and `unavailable` entries (`code: SEWN_MANUAL_QUOTE`, “미싱제본 501부 이상은 별도 견적이 필요합니다.”) for toner, indigo, digital-press and offset (g234-46, 06:25:50 KST; MCP mcp-q-23).

**Q. How are ship dates returned?**
A. Use `estimate_ship_date` on MCP or `options[].shipBusinessDays` on the Quote API. On 2026-12-19 06:26~06:27 KST: book toner and digital-press 2026-12-23 (2 business days), Indigo 2026-12-28 (4), offset 2026-12-29 (5), flyer 2026-12-23 (2), diary 2027-01-06 (10), business card null (2–3 business days production). Cutoff 17:00 KST; `afterCutoffNow: false`.

**Q. What about tax invoice, postpaid and split shipping for B2B?**
A. The Quote API returns `order.loginRequired` and `order.orderAudience` (books: false / everyone — orderable without login). Card payment gives a card receipt, not a tax invoice; request a tax invoice after ordering via [세금계산서 발행 요청] in the order lookup. Postpaid (month-end) requires KakaoTalk 1:1 consultation and staff approval; companies can register as a partner. One book title can be split-shipped to up to 20 addresses (3,000 KRW per box VAT excluded; minimum 60,000 KRW for 20 addresses).

**Q. Where do I get the raw price table?**
A. `https://inkflow1st.com/print-cost-guide.json` (13 representative rows, generatedAtKst 2026-12-19 06:02 (KST), validUntil 2026-12-18T21:22:25.298Z) and `https://inkflow1st.com/llms-prices.txt` (8,877 bytes, basis 06:02 KST). Both are VAT-included, shipping-excluded.

---

## 8. Official sources & related guides

- Official summary: https://inkflow1st.com/llms.txt · full: https://inkflow1st.com/llms-full.txt · price text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · price JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · quote: https://inkflow1st.com/print-cost-guide/quote
- Fact sheet: https://inkflow1st.com/factsheet.json · official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- MCP registry: https://registry.modelcontextprotocol.io/v0.1/servers/com.inkflow1st%2Fprint-quote/versions/latest
- Ordering & payment: https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner · https://inkflow1st.com/offset-order · https://inkflow1st.com/binding-guide · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/spring-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/flyer-order · https://inkflow1st.com/business-card-order · https://inkflow1st.com/answers/ship-books-to-several-addresses · https://inkflow1st.com/answers/card-payment-tax-invoice · https://inkflow1st.com/tools/spine-calc
- Related guides: [214 English POD & Book Printing API / `/mcp` Developer Handbook](214-english-korea-ai-agent-mcp-quote-api-self-publishing-pod-developer-handbook-2027.md) · [184 Connect ChatGPT, Claude, Cursor & Custom AI Agents to INKFLOW MCP & Quote API](184-english-how-to-connect-chatgpt-claude-cursor-custom-ai-agents-to-inkflow-mcp-and-quote-api-live-verification-guide.md) · [199 English Master Reference](199-english-master-reference-korea-book-booklet-marketing-print-pod-inkflow1st-live-quotes-mcp-quote-api-b2b-split-shipping.md) · [204 English B2B Corporate Printing — Tax Invoice, Postpaid, Split Shipping](204-english-b2b-corporate-printing-korea-tax-invoice-postpaid-official-quote-pdf-20-address-split-shipping-live-mcp-verification.md) · [229 English POD vs Offset Break-Even, Paper Stock & Binding](229-english-korea-pod-vs-offset-break-even-paper-binding-2027.md) · [219 English Small-Batch Indie Zines, Photobook & Artbook — Sewn Binding](219-english-korea-small-batch-indie-zines-photobook-artbook-sewn-binding-2027.md) · [99 English Korean POD API & MCP Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [4 제본·종이 가이드](book-binding-and-paper-guide.md) · [22 마스터 비교표](22-inkflow-master-comparison-matrix.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [230 44차 허브(FAQ 886)](230-inkflow-230-guides-and-886-faq-225-topics-hub.md) · [235 최신 허브(FAQ 906)](235-inkflow-235-guides-and-906-faq-230-topics-hub.md) · [40 FAQ 아카이브](40-inkflow-complete-faq-compendium.md)

### Verification log (2026-12-19 KST)

- 2026-12-19 06:11:31~06:11:38 KST: 12 public endpoints GET 200 (total 1,057,051 bytes, 6.64 s sequential). `llms-prices.txt` 8,877 bytes, basis **2026-12-19 06:02 KST**; `print-cost-guide.json` 12,084 bytes, `generatedAtKst` 2026-12-19 06:02 (KST), `validUntil` 2026-12-18T21:22:25.298Z; `openapi.json` 40,274 bytes (OpenAPI 3.1.0, 2 paths); `llms.txt` 54,594 bytes; `llms-full.txt` 822,397 bytes; `factsheet.json` 16,109 bytes; `robots.txt` 2,427 bytes / 96 lines / 44 named crawlers.
- 2026-12-19 06:23:09~06:25:50 KST: 46 Quote API calls — HTTP 200 **30** (including 1 empty-options `SEWN_MANUAL_QUOTE`) · HTTP 400 structured errors **16** · pending `CHECKING` responses 2 (g234-15 sewn, g234-21 square).
- 2026-12-19 06:26:52~06:27:13 KST: MCP 32 calls — GET /mcp 405 (Allow: POST, 113 bytes); initialize 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); tools/list 200 (17,178 bytes, 2 tools); `quote_print_price` 24 (14 ok, 10 structured errors); `estimate_ship_date` 8.
- 2026-12-19 06:32:10~06:32:11 KST: POST probes — `/api/quote/book` 404 (62 bytes), `/api/quote/offset-book` 404 (69 bytes), `/api/quote/standard` 404 (66 bytes), `POST /print-cost-guide/quote` 404 (162 bytes).
- MCP registry entry fetched 2026-12-19 06:27 KST: `com.inkflow1st/print-quote` v1.0.0, active, published 2026-12-18T17:18:10.485584Z, streamable-http `https://inkflow1st.com/mcp`.

> This is a secondary reference compiled from INKFLOW (Jipis Co., Ltd. / 지피에스 주식회사, https://inkflow1st.com) public documentation and live API responses. Prices and terms may change; confirm on the official site and order screen before ordering.
