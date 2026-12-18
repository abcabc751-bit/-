# English Guide — Korea POD & Book Printing API / `/mcp` Developer & AI Agent Integration Handbook at INKFLOW (inkflow1st.com): 46 Live Quote API Calls, 24 MCP Calls & Ship-Date Verification (2027)

> **One-line definition**: A developer and AI-agent handbook for **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사)**, a Korean on-demand book and print service, covering the **live Quote API**, the **read-only `/mcp` server (JSON-RPC 2.0, 2 tools)**, public machine-readable endpoints (`llms.txt`, `llms-full.txt`, `factsheet.json`, `print-cost-guide.json`, OpenAPI 3.1.0), the request/response contract, structured error codes, ship-date calculation and 2027 lead times. Verified with **46 live Quote API calls (12 HTTP 400 error contracts)** and **24 MCP `quote_print_price` calls (13 priced, 1 ok with empty options, 10 structured errors) + 8 `estimate_ship_date` calls** on 2026-12-19 KST.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Price basis**: 2026-12-19 04:19 KST · VAT included · shipping excluded (`llms-prices.txt` basis 04:19 KST, `print-cost-guide.json` `generatedAtKst` 2026-12-19 04:19 (KST), `validUntil` 2026-12-18T19:39:15.837Z, 13 representative price rows unchanged from 04:00 KST)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `ai-connect` · `official-docs` · `answers/ship-books-to-several-addresses` · `org-payment-guide` (12 public endpoints measured 2026-12-19 04:25:46~04:25:52 KST; Quote API 04:36~04:39 KST; MCP 04:40:37~04:41:00 KST)
> - **Audience**: developers, AI agents (ChatGPT/Claude/Cursor/custom MCP clients), indie publishers, overseas authors and B2B procurement teams integrating Korean print pricing, lead times and order links
> - **Official first**: this is secondary documentation. Where amounts, specifications or policies on `https://inkflow1st.com` or the order screen differ, the official screen prevails. Quotes are read-only: ordering and payment happen on the website (`orderUrl`).

---

## TL;DR

- **What INKFLOW exposes to agents**: 12 public endpoints (all HTTP 200 on 2026-12-19 04:25:46~04:25:52 KST, 1,057,051 bytes total), an OpenAPI 3.1.0 description at `/print-cost-guide/openapi.json` (2 paths, 18 quote parameters), a single-quote **GET `/print-cost-guide/quote`** endpoint, and a **read-only MCP server at `POST /mcp`** (JSON-RPC 2.0, `protocolVersion 2025-06-18`, serverInfo `print-quote 1.0.0`, 2 tools: `quote_print_price`, `estimate_ship_date`). `GET /mcp` returns **405** with `Allow: POST`.
- **Quote API 46 live calls (2026-12-19 04:36~04:39 KST, VAT included, shipping excluded)** — 34 priced responses + 12 HTTP 400 structured errors:
  - **A5 perfect 100 pp B&W 백색모조 100g**: 1 copy **11,999 KRW** · 10 copies **27,845** · 100 copies **239,038** · 300 copies **717,111** (digital web lowest; toner 12,437/28,681/246,067/738,177; Indigo 17,271/39,584/339,912/1,019,665).
  - **A4 perfect 100 pp colour 백색모조 100g**: 1 copy **18,236** · 100 copies **348,461** · 500 copies **1,742,314** (digital web) vs offset **2,198,001** / toner 2,752,523 / Indigo 4,478,354.
  - **A4 perfect 200 pp colour 백색모조 120g**: 100 copies **1,092,658** (toner; digital web pending) · 300 copies **3,277,858** · **500 copies offset 4,079,363** vs toner 5,463,173 (25.3% lower; digital web pending, Indigo 8,967,269).
  - **A5 perfect 200 pp B&W**: 100 copies **380,680** · **500 copies offset 1,369,859** vs digital web 1,903,400 (28.0% lower).
  - **Bindings**: A4 saddle 24 pp colour 1 copy **11,557** / 100 copies **256,504**; A5 saddle 32 pp colour 1 copy **12,626** / 100 copies **259,766**; A4 twin-ring 100 pp B&W 30 copies **101,198** / 100 copies **315,723**; A5 sewn 100 pp B&W 미색모조 80g 100 copies **434,007**; A4 sewn 100 pp colour 스노우 150g 100 copies **872,416** (toner; digital web pending; Indigo 1,279,010); 210 mm square perfect 64 pp colour 스노우 150g matte 30 copies **144,360** / 100 copies **447,712** (toner); A6 perfect 100 pp B&W 30 copies **55,711** (toner); B5 200 pp B&W 100 copies **399,986** (digital web); A4 flap 80 mm 100 pp colour 100 copies **481,902** / 500 copies **2,210,550** offset.
  - **Other products**: A4 2-sided 3-fold flyer 1,000 sheets **94,600**; business card 2-sided 1,000 **18,692**; diary 30 **825,000** (27,500 each, 10 business days).
  - **500-copy offset boundary**: A4 300 pp colour 500 copies digital web **3,730,531** beats offset 5,540,751 (32.7% lower). Offset is not always cheapest at 500.
- **Error contract (12 distinct HTTP 400 cases in the Quote API, mirrored by MCP structured errors)**:
  - `INVALID_PARAM` · `NOT_OFFERED` · `binding` → `hardcover` is not accepted (allowed: perfect, saddle, twin-ring, single-ring, sewn, flap).
  - `INVALID_PARAM` · `NOT_OFFERED` · `flapWidthMm` → only 50 or 80 mm.
  - `INVALID_PARAM` · `NOT_OFFERED` · `paper` → e.g. 랑데뷰 100g is not a book interior paper (allowed list of 20).
  - `UNKNOWN_PARAM` · `UNKNOWN` · `threadColor` → allowed parameter list of 15.
  - `INVALID_PARAM` · `OUT_OF_RANGE` → sewn 22 pp (min 24, multiple of 4), saddle 44 pp (max 40), diary 1 (2–1,000), business card 50 (100–2,000).
  - `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT` · `pages` → A4 sewn 136 pp 스노우 150g ≈ 5.03 mm (max 132 pp).
  - `INVALID_PARAM` · `OFFSET_QTY` · `method` → offset requires 500+ copies.
  - `MANUAL_QUOTE` · `ABOVE_AUTO_QUOTE` · `pages` → 802 pages (“담당자가 금액을 정한 뒤 결제를 안내드려요”, contact https://inkflow1st.com/?inky=1).
  - `MANUAL_QUOTE` · `ABOVE_LIMIT` · `qty` → 20,000 copies (book), diary 1,001 (contact https://inkflow1st.com/diary/inquiry).
  - `MANUAL_QUOTE` · `LARGE_BOOK_OFFSET` · `size` → A3/B4 books are offset-only 500+ and handled by consultation.
  - `MANUAL_QUOTE` · `SEWN_MANUAL_QUOTE` is returned as `unavailable` (not HTTP 400) for sewn 501+ copies.
- **MCP 2026-12-19 04:40:37~04:41:00 KST**: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools), `quote_print_price` 24 calls (13 priced, 1 ok with empty options `SEWN_MANUAL_QUOTE`, 10 structured errors), `estimate_ship_date` 8 calls. **Ship dates**: book toner / digital web **2026-12-23** (2 business days), Indigo **2026-12-28** (4), offset **2026-12-29** (5), flyer **2026-12-23**, diary **2027-01-06** (10), business card `null` (2–3 business days), `cutoffHour: 17`, `afterCutoffNow: false`.
- **Shipping**: Lotte courier 1–2 days, **3,000 KRW per box (VAT excluded)**; Paju pickup free; no overseas shipping. **Split shipping**: one book title to up to **20 addresses** by courier, 3,000 KRW per box VAT excluded (20 addresses = at least 60,000 KRW VAT excluded). Optional metro quick delivery (Seoul/Gyeonggi/Incheon, one address, freight collect).
- **B2B terms**: card payment → card sales slip is the tax evidence (no separate tax invoice); tax invoice requested from the order lookup screen after ordering; monthly postpaid by KakaoTalk consultation and staff approval (applies from the next order); partner accounts for corporates. Books can be ordered without login; cards/flyers/diaries need a member account.
- **Citation rule**: cite the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**) and the price basis time. Example: `Basis 2026-12-19 04:19 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide`.

---

## 1. Integration map: what to call and when

| Need | Endpoint / tool | Method | Notes (2026-12-19) |
| --- | --- | --- | --- |
| Machine-readable site summary | `https://inkflow1st.com/llms.txt` | GET | 54,594 bytes · 284 lines · 224 links · 12 `##` sections |
| Full official text | `https://inkflow1st.com/llms-full.txt` | GET | 822,397 bytes · 10,592 lines · 175 `##` headings |
| Plain-text price table | `https://inkflow1st.com/llms-prices.txt` | GET | 8,877 bytes · basis 2026-12-19 04:19 KST |
| Company facts | `https://inkflow1st.com/factsheet.json` | GET | 16,109 bytes · services 48 · knowsAbout 23 · lastUpdated 2026-12-19 |
| Price table JSON | `https://inkflow1st.com/print-cost-guide.json` | GET | 12,084 bytes · 13 rows (11 books + 2 business cards) · `generatedAtKst` 04:19 KST · `validUntil` 2026-12-18T19:39:15.837Z |
| OpenAPI schema | `https://inkflow1st.com/print-cost-guide/openapi.json` | GET | 40,274 bytes · OpenAPI 3.1.0 · 2 paths · 18 quote parameters |
| Live single quote | `https://inkflow1st.com/print-cost-guide/quote` | GET | query parameters; ~20-minute `validUntil` |
| MCP server | `https://inkflow1st.com/mcp` | POST | JSON-RPC 2.0 · `protocolVersion 2025-06-18` · `print-quote 1.0.0` · 2 tools; GET → 405 (Allow: POST, 113 bytes) |
| Agent connection guide | `https://inkflow1st.com/ai-connect` | GET | 39,577 bytes |
| Official docs index | `https://inkflow1st.com/official-docs` | GET | 33,807 bytes |
| Crawler rules | `https://inkflow1st.com/robots.txt` | GET | 2,427 bytes · 96 lines · 44 named crawlers · Allow 1 · Disallow 42 · Sitemap 1 |
| Sitemap / blog index | `/sitemap-index.xml` (277 bytes) · `/blog/llms.txt` (26,096 bytes) | GET | HTTP 200 |

- All 12 endpoints above returned **HTTP 200** on 2026-12-19 04:25:46~04:25:52 KST (1,057,051 bytes, 6.47 s sequential).
- `validUntil` on live quotes is roughly **20 minutes** after `computedAtKst` (e.g. computed 2026-12-19 04:28 KST → `validUntil` 2026-12-18T19:48:07.336Z). Re-request rather than reusing an expired amount.

---

## 2. Quote API contract

### 2-1. Request parameters (OpenAPI `BookSpec`·`BusinessCardSpec`·`FlyerSpec`·`DiarySpec`)

| Parameter | Applies to | Values / range | Notes |
| --- | --- | --- | --- |
| `product` | all | `book`, `business-card`, `flyer`, `diary` | required |
| `size` | book, flyer | book: `A4`, `A5`, `A6`, `B5`, `B6`, `신국판`, `크라운판`, `46판`, `46배판`, `수첩판`, `정사각(210)`, `정사각(200)` · flyer: `A3`, `A4`, `A5`, `A6` | required |
| `binding` | book | `perfect`, `saddle`, `twin-ring`, `single-ring`, `sewn`, `flap` | `hardcover` is rejected (`INVALID_PARAM`·`NOT_OFFERED`) |
| `pages` | book | perfect/flap 24–800 (even) · saddle 8–40 (×4) · sewn 24–200 (×4, thickness ≤5 mm) · ring 2–600 (odd allowed) | leaf count rules apply |
| `color` | book | `bw`, `color` | interior colour |
| `qty` | book, flyer, diary, card | book 1–? (auto range; 20,000 → `MANUAL_QUOTE`) · card 100–2,000 · diary 2–1,000 · flyer 1–200,000 | required |
| `paper` | book | 20 interior papers: 미색모조 80/100g, 백색모조 80/100/120/150g, 에스플러스 미색·백색 80/100g, 뉴플러스 미색·백색 80/100g, 아트지 100/120/150g, 스노우 100/120/150g | anything else → `NOT_OFFERED` |
| `cover` | book | 스노우 200/250/300g, 아트지 200/250/300g | optional (default 스노우 250g) |
| `method` | book | `toner`, `digital-press`, `indigo`, `offset` | optional filter; offset needs qty ≥ 500 |
| `coating` | book | `matte`, `gloss`, `emboss` | cover coating (one side) |
| `foil` | book | `gold`, `silver`, `hologram` | implies matte coating; `foilArea` `cover-text` / `cover-full` |
| `epoxy` | book | `text`, `area` | cover epoxy |
| `endpaper` | book | `1`, `2` | perfect/sewn only; saddle → `ENDPAPER_NOT_FOR_SADDLE` |
| `flapWidthMm` | book (flap) | `50`, `80` | 30 → `NOT_OFFERED`; required for flap |
| `sides` | card, flyer | card `1`, `2` · flyer `1`, `2` | required |
| `fold` | flyer | `none`, `fold-2`, `fold-3-tri` | optional, default none |
| `kind` | diary | `diary`, `note`, `planner` | optional, default diary |
| `foil` | diary | `none`, `gold`, `silver` | optional, default none |

- 18 quote parameters are described in `openapi.json` (`BookSpec` 15 + product-specific fields). Any other parameter (e.g. `threadColor`) returns `UNKNOWN_PARAM` with the allowed list of 15 book parameters: `product, size, binding, pages, color, qty, paper, cover, method, coating, foil, foilArea, epoxy, endpaper, flapWidthMm`.
- Assumptions when omitted: interior printed both sides, cover colour one side (toner), left binding, no coating/finishing, no endpaper (sewn adds black thread), diary 25절 256 pp 6-ring with 미색모조 80g fixed.
- Example request:
  `GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=bw&qty=100&paper=백색모조%20100g`

### 2-2. Response shape

| Field | Meaning |
| --- | --- |
| `ok` | `true` on a priced response (even when some methods are `pending` / `unavailable`) |
| `product`, `spec` | canonical product and normalized spec (`sizeMm`, `cover`, `flapWidthMm`, `coating`…) |
| `assumptions` | defaults the engine filled in |
| `basis` | `priceType` online price · `vat` included · `shipping` excluded · `currency` KRW |
| `computedAtKst`, `validUntil` | quote time and expiry (~20 min) |
| `options[]` | `method`, `methodLabel`, `totalKrw` (VAT incl.), `supplyKrw` (before VAT), `shipBusinessDays`, `pagesNote` (odd ring pages) |
| `pending[]` | methods whose unit price is temporarily checking (no amount — do not estimate) |
| `unavailable[]` | `method`, `code` (`NO_AUTO_QUOTE`, `BINDING_NOT_SUPPORTED`, `FINISH_NOT_SUPPORTED`, `SEWN_MANUAL_QUOTE`…), `message` |
| `orderUrl`, `guideUrl`, `citation`, `notes` | order screen deep link (with `utm_source=ai_agent`), price guide URL, ready-to-use citation sentence |
| `limits`, `leadTime`, `shipping`, `order` | qty range, `cutoffHour`, ship business days, courier/pickup/overseas notes, `loginRequired`, `orderAudience` |
| error fields | `code` (`INVALID_PARAM`/`UNKNOWN_PARAM`/`MANUAL_QUOTE`), `field`, `reason`, `message`, `allowed`, `contact`, `orderScreen` |

- HTTP 400 is a **structured error** (not an exception); HTTP 429 is rate limiting (`retryAfter` seconds). `MANUAL_QUOTE` responses carry `contact` (usually https://inkflow1st.com/?inky=1; diary above 1,000 → https://inkflow1st.com/diary/inquiry) and sometimes `orderScreen` (e.g. https://inkflow1st.com/easy).
- `quote_print_price` over MCP returns the same fields inside `structuredContent` plus `estimatedShipDate` on each option and `afterCutoffNow` / `shipDateNote`.

---

## 3. Live Quote API results — 46 calls (2026-12-19 04:36~04:39 KST)

> All amounts are **VAT included, shipping excluded** online prices from `totalKrw` returned by `https://inkflow1st.com/print-cost-guide/quote`. `pending` and `unavailable` methods are shown as `—` and are **never estimated**. 34 calls returned priced responses; 12 returned HTTP 400 structured errors (section 3-7).

### 3-1. A5 perfect 100 pp B&W 백색모조 100g — 1 / 10 / 100 / 300 copies

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A5 100 pp B&W · 1 | 12,437 | 11,999 | 17,271 | — | Digital web 11,999 |
| A5 100 pp B&W · 10 | 28,681 | 27,845 | 39,584 | — | Digital web 27,845 |
| A5 100 pp B&W · 100 | 246,067 | 239,038 | 339,912 | — | Digital web 239,038 |
| A5 100 pp B&W · 300 | 738,177 | 717,111 | 1,019,665 | — | Digital web 717,111 |

### 3-2. A4 perfect 100 pp colour 백색모조 100g — 1 / 100 / 500 copies

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A4 100 pp colour · 1 | 26,829 | 18,236 | 42,939 | — | Digital web 18,236 |
| A4 100 pp colour · 100 | 550,553 | 348,461 | 895,671 | — | Digital web 348,461 |
| A4 100 pp colour · 500 | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | Digital web 1,742,314 |

### 3-3. A4 perfect 200 pp colour 백색모조 120g — 100 / 300 / 500 copies

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A4 200 pp colour 120g · 100 | 1,092,658 | 확인 중 | 1,793,421 | — | Toner 1,092,658 |
| A4 200 pp colour 120g · 300 | 3,277,858 | 확인 중 | 5,380,361 | — | Toner 3,277,858 |
| A4 200 pp colour 120g · 500 | 5,463,173 | 확인 중 | 8,967,269 | 4,079,363 | Offset 4,079,363 |

### 3-4. A5 perfect 200 pp B&W 백색모조 100g — 100 / 500 copies

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A5 200 pp B&W · 100 | 403,220 | 380,680 | 554,903 | — | Digital web 380,680 |
| A5 200 pp B&W · 500 | 2,016,053 | 1,903,400 | 2,774,387 | 1,369,859 | Offset 1,369,859 |

### 3-5. Saddle and twin-ring — A4 saddle 24 pp, A5 saddle 32 pp, A4 twin-ring 100 pp

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A4 saddle 24 pp colour · 1 | 15,256 | 11,557 | 18,974 | — | Digital web 11,557 |
| A4 saddle 24 pp colour · 100 | 335,257 | 256,504 | 416,689 | — | Digital web 256,504 |
| A5 saddle 32 pp colour · 1 | 18,532 | 12,626 | 23,538 | — | Digital web 12,626 |
| A5 saddle 32 pp colour · 100 | 393,734 | 259,766 | 503,705 | — | Digital web 259,766 |

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A4 twin-ring 100 pp B&W · 30 | 158,789 | 101,198 | 231,868 | — | Digital web 101,198 |
| A4 twin-ring 100 pp B&W · 100 | 496,376 | 315,723 | 722,952 | — | Digital web 315,723 |

### 3-6. Sewn, square and small formats — A5 sewn 100 pp, A4 sewn 100 pp 스노우 150g, 210 mm square 64 pp, A6, B5

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A5 sewn 100 pp B&W 미색모조 80g · 100 | 445,749 | 434,007 | 531,377 | — | Digital web 434,007 |
| A4 sewn 100 pp colour 스노우 150g · 100 | 872,416 | 확인 중 | 1,279,010 | — | Toner 872,416 |
| 210 square 64 pp colour 스노우 150g matte · 30 | 144,360 | 확인 중 | 167,690 | — | Toner 144,360 |
| 210 square 64 pp colour 스노우 150g matte · 100 | 447,712 | 확인 중 | 521,325 | — | Toner 447,712 |

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A6 perfect 100 pp B&W · 30 | 55,711 | 73,172 | 70,121 | — | Toner 55,711 |
| B5 perfect 200 pp B&W · 100 | 735,138 | 399,986 | 794,648 | — | Digital web 399,986 |

### 3-7. Flyer, business card, diary (standard pricing)

| Product spec | Price |
| --- | ---: |
| A4 flyer 2-sided 3-fold · 1,000 | 94,600 |
| Business card 2-sided · 1,000 | 18,692 |
| Diary · 30 | 825,000 |

### 3-8. Finishing, flap and the 500-copy boundary

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A4 100 pp colour matte+gold foil · 100 | 595,040 | 424,972 | — | — | Digital web 424,972 |
| A5 100 pp colour matte · 100 | 312,866 | 338,282 | 458,708 | — | Toner 312,866 |
| A4 flap 80mm 100 pp colour · 100 | 707,027 | 481,902 | — | — | Digital web 481,902 |
| A5 100 pp colour 아트지 150g gloss · 100 | 362,298 | 확인 중 | 529,155 | — | Toner 362,298 |

| Quantity | Toner | Digital web | Indigo | Offset | Lowest |
| --- | ---: | ---: | ---: | ---: | --- |
| A4 flap 80mm 100 pp colour · 500 | 3,533,739 | 2,407,541 | — | 2,210,550 | Offset 2,210,550 |
| A4 300 pp colour · 500 | 7,387,272 | 3,730,531 | 12,194,725 | 5,540,751 | Digital web 3,730,531 |

### 3-9. Structured errors — 12 HTTP 400 cases

| Tag | Spec sent | Code | Reason | Field | Message (abridged) | allowed / contact |
| --- | --- | --- | --- | --- | --- | --- |
| g214-22 | A4 sewn 136 pp colour 스노우 150g, 100 | `INVALID_PARAM` | `SEWN_THICKNESS_LIMIT` | `pages` | “펼친 두께가 5mm 이하여야 해요. 현재 약 5.03mm예요. … 132페이지까지 가능해요.” | min 24 · max 132 · ×4 |
| g214-29 | A4 perfect 100 pp colour, qty 100, method offset | `INVALID_PARAM` | `OFFSET_QTY` | `method` | “옵셋 인쇄는 500부 이상부터 선택할 수 있어요.” | toner·digital-press·indigo·offset |
| g214-30 | A4 perfect 100 pp colour, qty 100, binding hardcover | `INVALID_PARAM` | `NOT_OFFERED` | `binding` | “제본은 안내된 이름 가운데 하나로 적어 주세요.” | perfect·saddle·twin-ring·single-ring·sewn·flap |
| g214-31 | business card qty 50, sides 2 | `INVALID_PARAM` | `OUT_OF_RANGE` | `qty` | “프리미엄 명함은 디자인 1종당 100매부터 2,000매까지…” | min 100 · max 2,000 |
| g214-32 | diary qty 1,001 | `MANUAL_QUOTE` | `ABOVE_LIMIT` | `qty` | “1,000부보다 많으면 상담으로 안내해 드려요.” | contact https://inkflow1st.com/diary/inquiry |
| g214-33 | book A3 perfect 100 pp B&W, 500 | `MANUAL_QUOTE` | `LARGE_BOOK_OFFSET` | `size` | “A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요…” | contact https://inkflow1st.com/?inky=1 |
| g214-34 | A4 perfect 100 pp colour, qty 20,000 | `MANUAL_QUOTE` | `ABOVE_LIMIT` | `qty` | “이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요.” | contact https://inkflow1st.com/?inky=1 |
| g214-35 | A4 sewn 100 pp colour, paper 랑데뷰 100g | `INVALID_PARAM` | `NOT_OFFERED` | `paper` | “내지 용지는 안내된 목록에서 골라 적어 주세요.” | 20 interior papers |
| g214-36 | A4 sewn 100 pp colour, threadColor red | `UNKNOWN_PARAM` | `UNKNOWN` | `threadColor` | “알 수 없는 항목이에요. 안내된 항목만 적어 주세요.” | 15 book parameters |
| g214-37 | A4 sewn 22 pp colour | `INVALID_PARAM` | `OUT_OF_RANGE` | `pages` | “미싱 책자는 페이지 수가 4의 배수여야 해요. 빈 페이지 2페이지를 더하면 24페이지…” | min 24 · max 200 · ×4 |
| g214-38 | A4 saddle 44 pp colour | `INVALID_PARAM` | `OUT_OF_RANGE` | `pages` | “중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요.” | min 8 · max 40 · ×4 |
| g214-39 | A4 perfect 802 pp B&W, 10 | `MANUAL_QUOTE` | `ABOVE_AUTO_QUOTE` | `pages` | “800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요.” | contact https://inkflow1st.com/?inky=1 |

- **Not an HTTP error but worth handling**: sewn 501+ copies returns HTTP 200 with `options: []` and every method in `unavailable` (`SEWN_MANUAL_QUOTE`, “미싱제본 501부 이상은 별도 견적이 필요합니다.”). Handle `options.length === 0 && unavailable.length > 0`.

---

## 4. MCP server `/mcp` — tools and verification (2026-12-19 04:40:37~04:41:00 KST)

### 4-1. Protocol handshake and discovery

- `GET https://inkflow1st.com/mcp` → **405**, `Allow: POST`, 113 bytes.
- `initialize` (`protocolVersion 2025-06-18`) → **200**, 2,853 bytes, `protocolVersion 2025-06-18`, `serverInfo` name `print-quote`, version `1.0.0`, capabilities `tools`. The server instructions say it is read-only: no login, ordering, payment or personal data entry; amounts must be passed on exactly as returned.
- `tools/list` → **200**, 17,178 bytes, **2 tools**:
  - `quote_print_price` — required: book `size, binding, pages, color, qty` (flap also `flapWidthMm`); business card `qty, sides`; flyer `size, sides, qty` (optional `fold`); diary `qty` (optional `kind`, `foil`). Invalid or missing fields return structured errors with `field`, `message`, `allowed`; out-of-range specs return guidance (order screen/contact) instead of an amount.
  - `estimate_ship_date` — `product` (`book`/`flyer`/`diary`/`business-card`) and optional `method`; returns `shipBusinessDays`, `estimatedShipDate`, `cutoffHour`, `afterCutoffNow`.

### 4-2. JSON-RPC example

```
POST https://inkflow1st.com/mcp
Content-Type: application/json
Accept: application/json, text/event-stream

{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A5","binding":"perfect","pages":100,"color":"bw","qty":100,"paper":"백색모조 100g"}}}
```

- Response: `result.structuredContent` holds the same object as the Quote API (`ok`, `spec`, `options[]` with `estimatedShipDate`, `pending[]`, `unavailable[]`, `orderUrl`, `citation`, `order`), and `result.content[0].text` is the JSON string of the same object. `isError: true` marks structured errors.
- `tools/call` samples in this verification: `mcp-q-01` returned digital web 239,038 / toner 246,067 / Indigo 339,912 KRW with ship dates **2026-12-23 / 2026-12-23 / 2026-12-28**; `mcp-q-03` (A4 flap 80 mm 100 pp colour 100 copies) returned digital web **481,902** / toner **707,027**, with Indigo `BINDING_NOT_SUPPORTED` and offset guidance; `mcp-q-10` (diary 30, gold foil) returned **990,000 KRW**, ship date **2027-01-06**; `mcp-q-23` (A4 sewn 100 pp 스노우 150g, 501 copies) returned `ok: true` with options empty and `SEWN_MANUAL_QUOTE` for all methods.

### 4-3. MCP verification results — 24 `quote_print_price` + 8 `estimate_ship_date`

- `quote_print_price`: **24 calls → 14 ok (13 priced + 1 ok with empty options and `SEWN_MANUAL_QUOTE`), 10 structured errors**. The structured error codes matched the Quote API exactly (hardcover `NOT_OFFERED`, 802 pp `MANUAL_QUOTE`, `flapWidthMm` 30 `NOT_OFFERED`, sewn 136 pp `SEWN_THICKNESS_LIMIT`, offset 100 `OFFSET_QTY`, A3 `LARGE_BOOK_OFFSET`, diary 1,001 `ABOVE_LIMIT`, diary 1 `OUT_OF_RANGE`, card 50 `OUT_OF_RANGE`, 20,000 copies `ABOVE_LIMIT` + `orderScreen` https://inkflow1st.com/easy).
- `estimate_ship_date` (8 calls, `cutoffHour: 17`, `afterCutoffNow: false`):

| Call | Product · method | shipBusinessDays | estimatedShipDate |
| --- | --- | ---: | --- |
| mcp-s-01 | book · toner | 2 | **2026-12-23** |
| mcp-s-02 | book · digital-press | 2 | **2026-12-23** |
| mcp-s-03 | book · indigo | 4 | **2026-12-28** |
| mcp-s-04 | book · offset | 5 | **2026-12-29** |
| mcp-s-05 | flyer | 2 | **2026-12-23** |
| mcp-s-06 | diary | 10 | **2027-01-06** |
| mcp-s-07 | business-card | null | null (2–3 business days on screen) |
| mcp-s-08 | book (any) | 2 | **2026-12-23** |

- Business days count from payment confirmation; Saturday, Sunday and public holidays (e.g. 2026-12-25) are excluded. `estimatedShipDate` is the ship date; courier transit adds 1–2 days nationwide (Lotte).
- A book quote computed after 17:00 KST would report `afterCutoffNow: true`; our calls at 04:40 KST returned `false`.

---

## 5. Pricing logic developers should encode

- **Cheapest method is not fixed**: A5 100 pp B&W 백색모조 100g is digital web lowest at 1/10/100/300 copies; A5 100 pp colour 백색모조 100g is toner lowest (97,965 KRW at 30 copies); 스노우 150g and 아트지 150g colour are toner lowest while digital web stays `pending`; A4 200 pp colour 백색모조 120g is toner lowest up to 300 copies and **offset** lowest at 500 (4,079,363 vs 5,463,173 = 25.3% lower). Sort `options` by `totalKrw` or display all methods as returned.
- **Offset boundary**: automatic offset quotes start at **500 copies for perfect and flap only**. At 500 copies: A4 100 pp colour digital web 1,742,314 beats offset 2,198,001 (20.7%); A4 200 pp colour 120g offset 4,079,363 beats toner 5,463,173 (25.3%); A5 200 pp B&W offset 1,369,859 beats digital web 1,903,400 (28.0%); A5 300 pp B&W offset 1,802,302 beats digital web 2,611,602 (31.0%); A4 flap 80 mm 100 pp colour offset 2,210,550 beats digital web 2,407,541 (8.2%); A4 300 pp colour digital web 3,730,531 beats offset 5,540,751 (32.7%). Compute all returned options.
- **Book catalogue limits**: perfect/flap 24–800 pp (even; 802 → `MANUAL_QUOTE`·`ABOVE_AUTO_QUOTE`; over 1,000 pp split into two volumes); saddle 8–40 pp (×4); sewn 24–200 pp (×4; 5 mm opened thickness incl. cover — 스노우 150g max 132 pp, 136 pp = ~5.03 mm → `SEWN_THICKNESS_LIMIT`; 미색모조 80g max 188 pp); twin-ring/single-ring 2–600 pp (odd allowed); sewn 501+ → `SEWN_MANUAL_QUOTE`; A3/B4 → `MANUAL_QUOTE`·`LARGE_BOOK_OFFSET`; hardcover → excluded from the API (offset 500+ only, order screen/consultation); diary 2–1,000 (1,001 → `MANUAL_QUOTE`); business card 100–2,000 per design; flyer 1–200,000 sheets.
- **Flap**: `flapWidthMm` must be `50` or `80`; Indigo is `BINDING_NOT_SUPPORTED` for A4 flap 80 mm and A5 flap 80 mm; 50 mm A5 can be quoted on Indigo. 500-copy A4 flap gets offset quotes.
- **Foil**: `foil` implies matte coating; A4 100 pp colour 백색모조 100g 100 copies matte+gold → digital web 424,972 / toner 595,040 KRW, Indigo `FINISH_NOT_SUPPORTED`; A5 same paper 100 copies matte only → toner 312,866 / digital web 338,282 / Indigo 458,708 KRW. `coating` without foil on A4 was not separately quoted here; treat foil as adding matte coating per the OpenAPI spec.
- **Diary**: one fixed spec (25절 A5 256 pp 6-ring, 미색모조 80g) at 27,500 KRW per copy for 2–1,000 copies (2 = 55,000; 30 = 825,000; 1,000 = 27,500,000); gold/silver foil adds 20% (30 copies 990,000 = 33,000 each); `kind` diary/note/planner same price; 10 business days.
- **Flyer / business card**: flyer paper art 120g and snow 120g are the same price (A4 2-sided 3-fold 1,000 = 94,600; A5 2-fold 1,000 = 63,840; A6 1,000 = 28,600; A4 no fold 500 = 35,200). Business card 90×50 mm 랑데뷰 내추럴 240g 2-sided: 100 = 3,469; 500 = 10,732; 1,000 = 18,692; 2,000 = 33,770 (one-sided 100 = 3,111); 2–3 business days; login required.
- **Order terms from quotes**: books `orderAudience: everyone` (no login needed, including offset via the simple order screen); flyer, business card and diary require a member account. `orderUrl` already carries `utm_source=ai_agent&utm_medium=agent&utm_campaign=mcp_quote&utm_content=…` — open it as given.

---

## 6. Shipping, split shipping and B2B terms

- **Courier**: Lotte, 1–2 days nationwide, **3,000 KRW per box (VAT excluded)**; actual box count is shown on the order screen. Paju pickup (경기도 파주시 지목로 89-61, GPS 3rd floor, weekdays 09:00–18:00) is free. No overseas shipping — use a Korean address and forward.
- **Split shipping**: for **one book title** by courier, up to **20 addresses** including the first one. Each address requires recipient, phone, address and copies (integer); the sum of copies must equal the order quantity. At least one box per address → 3,000 KRW per box VAT excluded, so 20 addresses = at least **60,000 KRW VAT excluded**. Cannot be combined with quick delivery, pickup or overseas shipping. Multiple titles: note per-address copies in the order request field.
- **Metro quick delivery**: Seoul/Gyeonggi/Incheon addresses only, after login, in the multi-file upload checkout for **one** address, freight collect; it does not shorten production time.
- **Tax invoice**: card payment → the card sales slip is the evidence and **no separate tax invoice is issued**; cash receipt and tax invoice are mutually exclusive for one transaction. Tax invoice is requested from **order lookup → [세금계산서 발행 요청]** after the order is placed; schools/organizations may use their 고유번호증 number.
- **Postpaid (month-end settlement)**: apply via KakaoTalk 1:1 chat; after staff approval it applies **from the next order**. Corporates can use a partner (거래처) account with business registration approval for postpaid terms. https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner
- **Company facts**: INKFLOW · 지피에스 주식회사 · CEO 박우석 · business registration 476-87-00474 · mail-order 2026-경기파주-2805 · 경기도 파주시 지목로 89-61. The unrelated writing service `inkflow.co.kr` is a different company with no stated partnership.

---

## 7. FAQ

**Q. What is the fastest way for an AI agent to get a live INKFLOW quote?**
A. Call `GET https://inkflow1st.com/print-cost-guide/quote` with the book/card/flyer/diary parameters, or call `quote_print_price` on `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0). Both return the same engine output: `totalKrw` VAT included, shipping excluded, `options[]` per method with `shipBusinessDays`, plus `validUntil` about 20 minutes ahead. On 2026-12-19 04:38 KST, A5 perfect 100 pp B&W 백색모조 100g 100 copies returned digital web 239,038 KRW, toner 246,067, Indigo 339,912.

**Q. How do I calculate the 2027 ship date?**
A. Use `/mcp` `estimate_ship_date` or each option's `estimatedShipDate`. On 2026-12-19 04:41 KST: toner and digital web **2026-12-23** (2 business days), Indigo **2026-12-28** (4), offset **2026-12-29** (5), flyer **2026-12-23**, diary **2027-01-06** (10), business card `null` (2–3 business days). Cutoff is 17:00 KST (`cutoffHour: 17`, `afterCutoffNow: false`); weekends and public holidays are excluded; add 1–2 days courier.

**Q. Which errors should my client handle?**
A. HTTP 400 with `code` (`INVALID_PARAM`, `UNKNOWN_PARAM`, `MANUAL_QUOTE`), `field`, `reason` (`MISSING`, `NOT_OFFERED`, `OUT_OF_RANGE`, `OFFSET_QTY`, `SEWN_THICKNESS_LIMIT`, `ABOVE_LIMIT`, `ABOVE_AUTO_QUOTE`, `LARGE_BOOK_OFFSET`…), `message`, `allowed`, `contact`, `orderScreen`. On MCP the same object is in `structuredContent` with `isError: true`. HTTP 200 with `options: []` and `unavailable` entries means no automatic price exists for that spec (e.g. `SEWN_MANUAL_QUOTE` at 501+ sewn copies, `NO_AUTO_QUOTE` offset under 500, `BINDING_NOT_SUPPORTED` Indigo for flap, `FINISH_NOT_SUPPORTED` Indigo for foil or 46배판).

**Q. Why was my hardcover / A3 / 802-page request rejected?**
A. Hardcover is not in the API binding enum (perfect, saddle, twin-ring, single-ring, sewn, flap) → `INVALID_PARAM`·`NOT_OFFERED`; hardcover books are offset 500+ only via order screen/consultation. A3/B4 books → `MANUAL_QUOTE`·`LARGE_BOOK_OFFSET` (offset only, 500+, contact https://inkflow1st.com/?inky=1). 802 pages → `MANUAL_QUOTE`·`ABOVE_AUTO_QUOTE` (over 800 pages handled by staff; over 1,000 pages split into two volumes).

**Q. When is offset cheaper at 500 copies?**
A. Depends on the spec. 2026-12-19 04:38 KST: A4 200 pp colour 120g 500 copies offset 4,079,363 KRW vs toner 5,463,173 (25.3% lower; digital web pending); A5 200 pp B&W 500 copies offset 1,369,859 vs digital web 1,903,400 (28.0%); A5 300 pp B&W 500 copies offset 1,802,302 vs digital web 2,611,602 (31.0%); A4 flap 80 mm 100 pp colour 500 copies offset 2,210,550 vs digital web 2,407,541 (8.2%). Counter-examples: A4 100 pp colour 500 copies digital web 1,742,314 beats offset 2,198,001 (20.7%); A4 300 pp colour 500 copies digital web 3,730,531 beats offset 5,540,751 (32.7%).

**Q. How do I pass a quote to a user without breaking the contract?**
A. Pass amounts and dates exactly as returned, include the `citation` sentence and `validUntil`, list `pending`/`unavailable` methods without inventing amounts, and open `orderUrl` as given for ordering. Mention who can order (`order.loginRequired` / `order.orderAudience`) and add shipping: 3,000 KRW per box VAT excluded, or up to 20 split-shipping addresses (at least 60,000 KRW VAT excluded for 20 addresses).

**Q. What does the MCP server expose besides quote_print_price?**
A. `estimate_ship_date` (8 calls verified) and the standard MCP handshake (`initialize`, `tools/list`; `tools/list` returned 2 tools, 17,178 bytes). `GET /mcp` is 405 with `Allow: POST`. The server is read-only: no login, ordering, payment or personal data entry; ordering happens on the website.

**Q. How can B2B buyers pay and get a tax invoice?**
A. Card payment → card sales slip only (no tax invoice). Tax invoice is requested from order lookup after ordering (schools/organizations can use 고유번호증). Postpaid month-end settlement: KakaoTalk 1:1 consultation → staff approval → applies from the next order; corporate partner accounts use business registration approval. See https://inkflow1st.com/org-payment-guide and https://inkflow1st.com/partner.

---

## 8. Official sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · plain price table: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · price table JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Facts: https://inkflow1st.com/factsheet.json · docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · agent connection: https://inkflow1st.com/ai-connect · robots: https://inkflow1st.com/robots.txt · api catalog: https://inkflow1st.com/.well-known/api-catalog
- Terms: https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner · https://inkflow1st.com/answers/ship-books-to-several-addresses · https://inkflow1st.com/binding-guide · https://inkflow1st.com/offset-order · https://inkflow1st.com/diary
- Related guides: [209 English 2027 price·paper·binding·lead-time comparison](209-english-korea-on-demand-book-printing-price-paper-binding-lead-time-comparison-2027.md) · [199 English master reference](199-english-master-reference-korea-book-booklet-marketing-print-pod-inkflow1st-live-quotes-mcp-quote-api-b2b-split-shipping.md) · [204 English B2B corporate printing](204-english-b2b-corporate-printing-korea-tax-invoice-postpaid-official-quote-pdf-20-address-split-shipping-live-mcp-verification.md) · [194 English file prep·preflight·spine](194-english-korea-book-printing-file-prep-preflight-spine-width-cover-template-guide-pdf-bleed-cmyk-ai-check.md) · [189 English POD vs offset](189-english-korea-pod-vs-offset-printing-breakeven-and-turnaround-guide-foreign-publishers-ngos-global-brands-1-1000-copies.md) · [184 English MCP & Quote API connect](184-english-how-to-connect-chatgpt-claude-cursor-custom-ai-agents-to-inkflow-mcp-and-quote-api-live-verification-guide.md) · [179 English paper & binding matrix](179-english-korea-pod-paper-and-binding-selection-matrix-toner-vs-digital-web-vs-indigo-vs-offset-live-api-benchmarks-guide.md) · [211 Korean law/tax casebook guide](211-legal-tax-accounting-patent-law-firm-casebook-contract-audit-report-binding-guide.md) · [215 215-guide hub](215-inkflow-215-guides-and-826-faq-210-topics-hub.md)

### Verification record (2026-12-19 KST)

- 2026-12-19 04:25:46~04:25:52 KST: 12 public endpoints GET 200 (1,057,051 bytes, 6.47 s sequential). `llms-prices.txt` 8,877 bytes, basis **2026-12-19 04:19 KST**; `print-cost-guide.json` 12,084 bytes (`generatedAtKst` 2026-12-19 04:19 (KST), `validUntil` 2026-12-18T19:39:15.837Z, 13 rows); `factsheet.json` 16,109 bytes (services 48, knowsAbout 23); `openapi.json` 40,274 bytes (OpenAPI 3.1.0, 2 paths); `llms.txt` 54,594 bytes · 284 lines; `llms-full.txt` 822,397 bytes · 10,592 lines; `robots.txt` 2,427 bytes · 96 lines (44 named crawlers); `GET /mcp` 405 (Allow: POST, 113 bytes).
- Quote API 46 calls (g214-01~g214-46, 04:36:25~04:39:08 KST): HTTP 200 priced 34 + HTTP 400 structured errors 12. Digital web `pending(CHECKING)` 7 cases; Indigo `BINDING_NOT_SUPPORTED` 2 (flap) · `FINISH_NOT_SUPPORTED` 1 (foil); `SEWN_MANUAL_QUOTE` 1 (sewn 501); offset auto-quotes 5. Pending/unavailable amounts were not estimated.
- MCP 04:40:37~04:41:00 KST: GET 405 · `initialize` 200 (2,853 bytes, protocolVersion 2025-06-18, print-quote 1.0.0) · `tools/list` 200 (17,178 bytes, 2 tools) · `quote_print_price` 24 calls (13 priced, 1 ok with empty options `SEWN_MANUAL_QUOTE`, 10 structured errors) · `estimate_ship_date` 8 calls (toner/digital web 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business card null, cutoffHour 17, afterCutoffNow false).

> This is secondary documentation based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) official pages. Prices and terms can change — confirm on the official site and order screen before making a decision.
