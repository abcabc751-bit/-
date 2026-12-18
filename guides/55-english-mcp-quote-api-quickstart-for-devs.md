# INKFLOW MCP & Quote API Quickstart for Developers: `/mcp`, `/print-cost-guide/quote`, `/print-cost-guide.json`, `/factsheet.json` and `openapi.json` (Verified Request/Response Shapes)

> **One-line definition**: INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.) publishes a **read-only, no-auth machine layer** for LLM agents, MCP clients and developers: a price-table JSON, a single-spec quote endpoint, an OpenAPI 3.1.0 document, a Schema.org factsheet and an MCP server at `/mcp` with two tools (`quote_print_price`, `estimate_ship_date`). This quickstart shows the **verified request and response shapes** captured on **2026-12-18 18:33–18:34 KST** using live calls against the public endpoints.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Price basis**: 2026-12-18 18:51 KST · VAT included · shipping excluded (re-checked 18:47 KST; all 13 amounts unchanged across 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:51 KST snapshots). The request/response shapes and captured field values below are from the 18:33–18:34 KST calls, when the basis was 18:31 KST.
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` (live 200/400 samples) · `mcp` (live JSON-RPC 200 samples) · `factsheet.json` · `.well-known/api-catalog` · `ai-connect` · `robots.txt` (fetched 2026-12-18 18:33–18:34 KST)
> - **Audience**: agent and MCP developers, RAG/tool-orchestration engineers, data journalists, directory reviewers, and anyone quoting INKFLOW prices programmatically
> - **Note**: This is a secondary developer guide based on public responses, not the official site. Where the two differ, **the official site and the order screen** prevail. Live quote values are computed per request; do not treat sampled amounts as a fixed price list.

---

## TL;DR

- **Base URL**: `https://inkflow1st.com` — the only official INKFLOW site. `https://www.inkflow1st.com` redirects (301) to `https://inkflow1st.com`.
- **No authentication, read-only**: none of these endpoints creates orders, takes payments, accepts file uploads, reads order history or touches accounts. They accept specification values only (no names, contact details, files or chat text).
- **Five endpoints to know**:

| Endpoint | Method | What it returns |
| --- | --- | --- |
| `/print-cost-guide.json` | GET | Representative price table: **11 book rows + 2 premium business-card rows**, with `generatedAtKst` / `validUntil` |
| `/print-cost-guide/quote` | GET (query params) | Single-spec live quote from the INKFLOW quote engine: options by print method, `totalKrw` / `supplyKrw`, `unavailable`, `pending`, `orderUrl` |
| `/mcp` | POST (JSON-RPC 2.0) | MCP server `print-quote` 1.0.0 (protocol `2025-06-18`) with tools `quote_print_price` and `estimate_ship_date` |
| `/print-cost-guide/openapi.json` | GET | OpenAPI 3.1.0 contract for the two HTTP endpoints (schemas, enums, error codes; **no amounts**) |
| `/factsheet.json` | GET | Schema.org `Organization` factsheet: legal name, tax ID, address, contact channels, `keyFacts`, 48 `services` |

- **Money fields**: `totalKrw` = online sale price **VAT included, shipping excluded, KRW**. `supplyKrw` = amount **before VAT** (business cards show `supplyKrw` first on the order screen; flyers and diaries show `totalKrw` first).
- **Validity**: every quote response carries `validUntil` (UTC ISO-8601). In the samples below, `validUntil` was 20 minutes after `computedAt`. **Do not cite a price after `validUntil`; re-request it.**
- **Never alter numbers**: present amounts and dates exactly as returned; do not approximate, round or add them up. The final amount is fixed on the order screen (`orderUrl`).
- **Defaults are explicit**: if the caller omits optional fields, the engine fills them (`spec.paper`, `spec.cover`) and lists other assumed conditions in `assumptions`. Tell the user which defaults were applied.
- **Errors carry no amounts**: `400` (validation / out of auto-quote range), `429` (`RATE_LIMITED`, `Retry-After`), `503` (`PRICING_UNAVAILABLE`, reason `ALL_CHECKING` or `COMPUTE_ERROR`).
- **MCP call order**: `initialize` → `tools/list` → `tools/call`. Use HTTP POST with `Content-Type: application/json` and `Accept: application/json, text/event-stream`. Tool schemas use `additionalProperties: false` — do not send fields that are not in the schema.

---

## 1. Endpoint map

| Layer | URL | Format | Auth | Notes |
| --- | --- | --- | --- | --- |
| Human price page | https://inkflow1st.com/print-cost-guide | text/html | none | Canonical for the price table; the JSON is the same snapshot |
| Price table (text) | https://inkflow1st.com/llms-prices.txt | text/plain | none | Same 13 rows, header shows the basis time |
| Price table JSON | https://inkflow1st.com/print-cost-guide.json | application/json | none | Rate limit: **60 requests/min per IP**, shared with the price page, text file, `openapi.json` and API catalog |
| Single quote | https://inkflow1st.com/print-cost-guide/quote | application/json | none | Query string specifies product and specs; rate-limited |
| OpenAPI | https://inkflow1st.com/print-cost-guide/openapi.json | application/json (OpenAPI 3.1.0) | none | Request/response schemas; no prices |
| API catalog | https://inkflow1st.com/.well-known/api-catalog | application/linkset+json | none | Links the price JSON and quote endpoint to the OpenAPI doc and price page |
| MCP | https://inkflow1st.com/mcp | JSON-RPC 2.0 over HTTP POST | none | 2 tools; connector URL must **not** end with `/` |
| Factsheet | https://inkflow1st.com/factsheet.json | application/json (Schema.org Organization) | none | Company facts, `keyFacts`, `services` |
| robots.txt | https://inkflow1st.com/robots.txt | text/plain | none | Public pages allowed for AI/search crawlers; login/order/upload paths disallowed |

---

## 2. Quick start (curl)

```bash
# 1) Price table JSON (13 representative rows, basis time + validUntil)
curl -sS https://inkflow1st.com/print-cost-guide.json

# 2) Live quote — book: A5 perfect-bound, 100 pages, B&W, 10 copies
curl -sS -G https://inkflow1st.com/print-cost-guide/quote \
  --data-urlencode 'product=book' \
  --data-urlencode 'size=A5' \
  --data-urlencode 'binding=perfect' \
  --data-urlencode 'pages=100' \
  --data-urlencode 'color=bw' \
  --data-urlencode 'qty=10'

# 3) OpenAPI contract
curl -sS https://inkflow1st.com/print-cost-guide/openapi.json

# 4) Company factsheet
curl -sS https://inkflow1st.com/factsheet.json

# 5) MCP: initialize
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"my-agent","version":"1.0"}}}'

# 6) MCP: list tools
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# 7) MCP: call quote_print_price
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A5","binding":"perfect","pages":100,"color":"bw","qty":10}}}'

# 8) MCP: call estimate_ship_date
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"book","method":"indigo"}}}'
```

---

## 3. `GET /print-cost-guide.json` — representative price table

**Verified top-level fields (fetched 2026-12-18 18:33 KST):**

| Field | Observed value / meaning |
| --- | --- |
| `ok` | `true` |
| `schemaVersion` | `1` |
| `publisher` | `"INKFLOW"` |
| `canonical` | `"https://inkflow1st.com/print-cost-guide"` |
| `basis` | `{"priceType":"온라인 판매가","vat":"included","shipping":"excluded","currency":"KRW"}` |
| `generatedAt` | `"2026-12-18T09:31:01.933Z"` |
| `generatedAtKst` | `"2026-12-18 18:31 (KST)"` |
| `validUntil` | `"2026-12-18T09:51:01.933Z"` (= 18:51 KST) |
| `citation` | `"INKFLOW 온라인 가격표 · 기준 시각 2026-12-18 18:31 (KST) · https://inkflow1st.com/print-cost-guide"` |
| `sections[]` | `books` (unit `부`, **11 rows**) and `business-cards` (unit `매`, **2 rows**) |
| `faqs[]` | 7 price Q&As, each with `question`, `answer`, `rowId`, `qty` |
| `notes[]` | 4 notes on VAT, variability, shipping, and cell status codes |

**Row and cell shape** (abridged from the real response):

```json
{
  "id": "books",
  "unit": "부",
  "rows": [
    {
      "id": "book-a4-perfectBinding-100-color",
      "label": "A4(210×297mm) 무선제본 100페이지 · 내지 컬러 백색모조 80g · 유광 코팅",
      "details": "내지 백색모조 80g · 디지털 윤전 양면 · 표지 스노우지 250g · 토너 컬러 단면 · 왼쪽 제본 · 유광 코팅",
      "cells": [
        { "qty": 1,   "status": "priced", "totalKrw": 17350 },
        { "qty": 10,  "status": "priced", "totalKrw": 37073 },
        { "qty": 50,  "status": "priced", "totalKrw": 167050 },
        { "qty": 100, "status": "priced", "totalKrw": 328744 },
        { "qty": 300, "status": "priced", "totalKrw": 986230 }
      ]
    }
  ]
}
```

- **Cell `status` values** (from `notes`): `priced` = amount present · `pending` = base unit price being checked (no amount) · `unavailable` = no automatic quote for that spec and quantity (no amount).
- **Only these 13 rows are official representative prices.** Do not invent flyer, Indigo, offset, sewn or wing-perfect amounts from this table; use `/print-cost-guide/quote` or the order screen.
- **Errors**: `429` (too many requests; plain text body plus `Retry-After` header — the 60/min limit is shared with the price page, text file, OpenAPI doc and API catalog) and `503` (table temporarily unavailable; no unverified amounts are served).

---

## 4. `GET /print-cost-guide/quote` — single-spec live quote

### 4-1. Query parameters (from `openapi.json`)

| Param | Required | Applies to | Allowed values / range |
| --- | --- | --- | --- |
| `product` | **always** | all | `book`, `business-card`, `flyer`, `diary` |
| `size` | book / flyer | book, flyer | Book: `A4`, `A5`, `A6`, `B5`, `B6`, `신국판`, `크라운판`, `46판`, `46배판`, `수첩판`, `정사각(210)`, `정사각(200)`. Flyer: `A3`, `A4`, `A5`, `A6` |
| `binding` | book | book | `perfect`(무선), `saddle`(중철), `twin-ring`, `single-ring`, `sewn`(미싱), `flap`(날개무선, also requires `flapWidthMm`) |
| `pages` | book | book | perfect 24–800 (×2) · saddle 8–40 (×4) · twin-ring / single-ring 2–600 (odd accepted) · sewn 24–200 (×4) · flap 24–800 (×2) |
| `color` | book | book | `bw`, `color` |
| `qty` | **always** | all | book 1–10,000 · business-card 100–2,000 · flyer 1–200,000 · diary 2–1,000 (per design where `perDesign: true`) |
| `paper` | optional | book | 19 values, e.g. `미색모조 80g` … `스노우 150g`. Default: `백색모조 100g` (the new-order screen starts at `백색모조 80g`) |
| `cover` | optional | book | `스노우 200g/250g/300g`, `아트지 200g/250g/300g`. Default: `스노우 250g` (saddle max 250g) |
| `method` | optional | book | `toner`, `digital-press`, `indigo`, `offset` (offset requires 500+ copies) |
| `coating` | optional | book | `none`, `matte`, `gloss`, `emboss`. Default: none (foil/epoxy require matte) |
| `foil`, `foilArea` | optional | book (foil: book/diary) | `none/gold/silver/hologram`; area `cover-text` (default) / `cover-full` |
| `epoxy` | optional | book | `none`, `text`, `area` |
| `endpaper` | optional | book | `none`, `1`, `2` (not for saddle) |
| `flapWidthMm` | with `flap` | book | `50` or `80` |
| `sides` | **required** | business-card, flyer | `1` (single-sided), `2` (double-sided) |
| `fold` | optional | flyer | `none` (default), `fold-2`, `fold-3-tri` |
| `kind` | optional | diary | `diary` (default), `note`, `planner` (all three are priced the same) |

### 4-2. Verified 200 response — book

**Request** (2026-12-18 18:33:59 KST):

```
GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=bw&qty=10
```

**Response** (real values; headers omitted):

```json
{
  "ok": true,
  "schemaVersion": 1,
  "product": "book",
  "spec": {
    "size": "A5", "sizeMm": [148, 210], "binding": "perfect",
    "pages": 100, "color": "bw", "qty": 10,
    "paper": "백색모조 100g", "cover": "스노우 250g"
  },
  "assumptions": [
    "내지 양면 인쇄", "표지 컬러 단면 인쇄(토너)", "왼쪽 제본", "코팅 · 후가공 없음", "면지 없음"
  ],
  "basis": { "priceType": "온라인 판매가", "vat": "included", "shipping": "excluded", "currency": "KRW" },
  "computedAt": "2026-12-18T09:33:59.462Z",
  "computedAtKst": "2026-12-18 18:33 (KST)",
  "validUntil": "2026-12-18T09:53:59.462Z",
  "options": [
    { "method": "digital-press", "methodLabel": "디지털 윤전", "totalKrw": 27845, "supplyKrw": 25314, "shipBusinessDays": 2 },
    { "method": "toner",         "methodLabel": "토너",       "totalKrw": 28681, "supplyKrw": 26074, "shipBusinessDays": 2 },
    { "method": "indigo",        "methodLabel": "인디고",     "totalKrw": 39584, "supplyKrw": 35985, "shipBusinessDays": 4 }
  ],
  "unavailable": [
    { "method": "offset", "methodLabel": "옵셋", "code": "NO_AUTO_QUOTE", "message": "이 사양은 담당자가 금액을 확인해 안내드려요." }
  ],
  "pending": [],
  "orderUrl": "https://inkflow1st.com/q/book?size=A5&binding=perfect&pages=100&color=bw&qty=10&utm_medium=agent&utm_campaign=ai_quote_api&utm_content=book",
  "guideUrl": "https://inkflow1st.com/print-cost-guide",
  "citation": "INKFLOW 견적 엔진 · 기준 시각 2026-12-18 18:33 (KST) · 부가세 포함 · 배송비 별도",
  "notes": [
    "최종 금액은 파일 · 사양 확인 뒤 주문 화면에서 확정됩니다.",
    "금액은 회원 가입 없이 주문할 때의 온라인 판매가입니다."
  ],
  "limits": { "qty": { "min": 1, "max": 10000, "perDesign": false } },
  "leadTime": {
    "cutoffHour": 17, "startsAt": "payment-confirmed",
    "businessDayNote": "토 · 일요일과 공휴일은 세지 않아요",
    "receiveNote": "출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다"
  },
  "shipping": {
    "courierNote": "택배비 상자당 3,000원(부가세 별도)",
    "pickupNote": "방문수령 무료",
    "overseasNote": "해외 배송 없음"
  },
  "order": { "loginRequired": false, "orderAudience": "everyone", "fileRequired": true, "checkout": "site" }
}
```

- **`options`** is sorted by amount ascending. Amounts are the quote engine's live output for the given spec — not rows from the representative price table.
- **`unavailable`** means there is no automatic quote for that method/spec (a fact, not a temporary state). **`pending`** means the base unit price is temporarily being checked. If `options` is empty and `pending` is non-empty, the endpoint answers `503` instead of `200`.
- **Book responses do not include a ship date.** Call `estimate_ship_date` (MCP) or use `shipBusinessDays` from the option.
- The `orderUrl` carries `utm_*` campaign tags; pass it through unchanged.

### 4-3. Verified 200 responses — business card, flyer, diary (selected fields)

**Business card** — `?product=business-card&qty=100&sides=1` (18:33:59 KST)

```json
{
  "ok": true, "schemaVersion": 1, "product": "business-card",
  "spec": { "qty": 100, "sides": 1, "label": "프리미엄 명함 단면 인쇄" },
  "assumptions": ["90×50mm · 랑데뷰 내추럴 240g · 코팅 없음 · 디자인 1종"],
  "options": [ { "method": "standard", "methodLabel": "프리미엄 명함 단면 인쇄", "totalKrw": 3111, "supplyKrw": 2828 } ],
  "unavailable": [], "pending": [],
  "limits": { "qty": { "min": 100, "max": 2000, "perDesign": true } },
  "leadTime": { "startsAt": "payment-confirmed", "businessDayNote": "토 · 일요일과 공휴일은 세지 않아요", "shipBusinessDaysText": "결제 뒤 제작 2~3영업일" },
  "order": { "loginRequired": true, "orderAudience": "members", "fileRequired": true, "checkout": "site" }
}
```

- Business-card `options` have **no `shipBusinessDays`** field; use `leadTime.shipBusinessDaysText` ("2–3 business days after payment").
- The response `notes` state that the order screen shows `supplyKrw` first for business cards while `totalKrw` is the VAT-included amount.

**Flyer** — `?product=flyer&size=A4&sides=2&qty=1000&fold=fold-2` (18:34:00 KST)

```json
{
  "ok": true, "schemaVersion": 1, "product": "flyer",
  "spec": { "size": "A4", "sizeMm": [210, 297], "sides": 2, "qty": 1000, "fold": "fold-2" },
  "assumptions": ["크기 A4(210×297mm)", "양면 인쇄", "2단 접지", "디자인 1종", "종이는 주문 화면에서 아트지 120g (광택) · 스노우지 120g (무광) 가운데 고르며, 어느 종이든 금액이 같아요", "오시 · 박 없음"],
  "options": [ { "method": "standard", "methodLabel": "전단 A4 양면 · 2단 접지", "totalKrw": 81400, "supplyKrw": 74000, "shipBusinessDays": 2 } ],
  "limits": { "qty": { "min": 1, "max": 200000, "perDesign": true } },
  "leadTime": { "cutoffHour": 17, "startsAt": "payment-confirmed", "businessDayNote": "토 · 일요일과 공휴일은 세지 않아요", "shipBusinessDays": 2 },
  "order": { "loginRequired": true, "orderAudience": "members", "fileRequired": true, "checkout": "site" }
}
```

**Diary** — `?product=diary&qty=10&foil=gold` (18:34:00 KST)

```json
{
  "ok": true, "schemaVersion": 1, "product": "diary",
  "spec": { "kind": "diary", "foil": "gold", "qty": 10 },
  "options": [ { "method": "standard", "methodLabel": "다이어리 · 금박 로고", "totalKrw": 330000, "supplyKrw": 300000, "shipBusinessDays": 10 } ],
  "limits": { "qty": { "min": 2, "max": 1000, "perDesign": true } },
  "leadTime": { "cutoffHour": 17, "startsAt": "payment-confirmed", "businessDayNote": "토 · 일요일과 공휴일은 세지 않아요", "shipBusinessDays": 10 },
  "order": { "loginRequired": true, "orderAudience": "members", "fileRequired": true, "checkout": "site" }
}
```

- Diaries are quoted **while direct ordering is open**; while it is paused the endpoint returns an error with an inquiry link (`contact`) instead of an amount. For diary interior sizes and templates, follow the official diary page (`https://inkflow1st.com/diary`).

### 4-4. Verified 400 response — missing required field

**Request** — `?product=book&size=A5&binding=perfect&pages=100&color=bw` (no `qty`), HTTP **400**:

```json
{
  "ok": false,
  "code": "INVALID_PARAM",
  "field": "qty",
  "reason": "MISSING",
  "message": "꼭 적어야 하는 항목이에요.",
  "allowed": { "min": 1, "max": 10000 }
}
```

---

## 5. Errors, limits and HTTP status codes

| HTTP | Body shape | Meaning / handling |
| --- | --- | --- |
| `200` | `Quote` | Success. May still contain `unavailable` / `pending` entries; when both `options` and `pending` are empty, no method had an automatic quote |
| `400` | `QuoteBadRequest` (`ok:false`, `code`, `field`, `reason`, `message`, optional `allowed`) | `code`: `INVALID_PARAM`, `UNKNOWN_PARAM`, `MANUAL_QUOTE`. Key `reason` values: `MISSING`, `DUPLICATE`, `FORMAT`, `TOO_LONG`, `NOT_OFFERED`, `MULTIPLE`, `AMBIGUOUS_NAME`, `BLEED_SIZE`, `OUT_OF_RANGE`, `OFFSET_QTY`, `SADDLE_COVER_MAX`, `NOT_FOR_BINDING`, `UNKNOWN`, `NOT_IN_V1`, `ABOVE_LIMIT`, `ABOVE_AUTO_QUOTE`, `LARGE_BOOK_OFFSET` |
| `429` | Quote: `QuoteRateLimited` (`code:"RATE_LIMITED"`, `retryAfter`). Price-table JSON: plain-text one-line body | Plus a `Retry-After` header (seconds). Slow down and retry after `retryAfter`. For `/print-cost-guide.json` the limit is 60/min per IP, shared with the price page, text file, OpenAPI doc and API catalog |
| `503` | `QuotePricingUnavailable` (`code:"PRICING_UNAVAILABLE"`, `reason`, `retryAfter`) | `reason: "ALL_CHECKING"` — all methods are temporarily checking base prices (not the same as "no automatic quote"); retry later or check `orderUrl`. `reason: "COMPUTE_ERROR"` — retry shortly |

- `allowed` in a `400` is either an array of permitted values or `{min, max, multipleOf}`. Use it to fix the request; never guess a replacement value.
- `MANUAL_QUOTE` reasons mean the spec is outside this API's automatic range (e.g., `ABOVE_LIMIT`, `ABOVE_AUTO_QUOTE`, `LARGE_BOOK_OFFSET`). The response points to the order screen (`orderScreen`) or contact channel (`contact`) instead of an amount.

---

## 6. `POST /mcp` — MCP server `print-quote`

### 6-1. Initialize (verified 2026-12-18 18:34 KST)

**Request**

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "initialize",
  "params": { "protocolVersion": "2025-06-18", "capabilities": {}, "clientInfo": { "name": "my-agent", "version": "1.0" } }
}
```

**Response `result`** (abridged):

```json
{
  "protocolVersion": "2025-06-18",
  "capabilities": { "tools": {} },
  "serverInfo": { "name": "print-quote", "title": "INKFLOW Print Quote · INKFLOW 인쇄 견적", "version": "1.0.0" },
  "instructions": "INKFLOW print quote lookup server. Read-only: there is no login, ordering, payment or personal data entry. Amounts are online prices computed by the quote engine: totalKrw is VAT included and shipping excluded (supplyKrw is the amount before VAT). When presenting a quote, pass on the amounts and dates exactly as returned, without altering, approximating or adding them up. ..."
}
```

- Use HTTP POST; `Content-Type: application/json`, `Accept: application/json, text/event-stream`. No auth. No trailing slash on the connector URL.

### 6-2. `tools/list` — two tools

| Tool | Title | Required arguments | Optional arguments |
| --- | --- | --- | --- |
| `quote_print_price` | Print price quote · 인쇄 견적 금액 조회 | `product`; book: `size`, `binding`, `pages`, `color`, `qty` (+ `flapWidthMm` for `flap`); business-card: `qty`, `sides`; flyer: `size`, `sides`, `qty`; diary: `qty` | book: `paper`, `cover`, `method`, `coating`, `foil`, `foilArea`, `epoxy`, `endpaper`; flyer: `fold`; diary: `kind`, `foil` |
| `estimate_ship_date` | Estimated ship date · 출고 예정일 계산 | `product` | `method` (books only: `toner`, `digital-press`, `indigo`, `offset`) |

- Both `inputSchema`s use `additionalProperties: false`. Enum values match the HTTP endpoint (`product`: `book|business-card|flyer|diary`; `binding`: `perfect|saddle|twin-ring|single-ring|sewn|flap`; etc.).
- `quote_print_price` `outputSchema` properties: `ok`, `product`, `spec`, `assumptions`, `basis`, `validUntil`, `options`, `unavailable`, `pending`, `orderUrl`, `citation`, `notes`, `limits`, `leadTime`, `shipping`, `order`, `afterCutoffNow`, `shipDateNote`, `code`, `field`, `message`, `allowed`, `contact`, `orderScreen`, `retryAfter`.
- `estimate_ship_date` `outputSchema` properties: `ok`, `product`, `method`, `methodLabel`, `shipBusinessDays`, `cutoffHour`, `afterCutoffNow`, `estimatedShipDate`, `shipDateNote`, `notes`, `code`, `field`, `message`, `allowed`, `contact`, `orderScreen`, `orderUrl`, `retryAfter`.

### 6-3. `tools/call` → `quote_print_price` (book, verified 18:34 KST)

**Arguments**: `{"product":"book","size":"A5","binding":"perfect","pages":100,"color":"bw","qty":10}`

**Result** contains both `structuredContent` (a JSON object) and `content[0].text` (the same JSON as a string). Selected fields from `structuredContent`:

```json
{
  "ok": true,
  "product": "book",
  "spec": { "size": "A5", "sizeMm": [148, 210], "binding": "perfect", "pages": 100, "color": "bw", "qty": 10, "paper": "백색모조 100g", "cover": "스노우 250g" },
  "assumptions": ["내지 양면 인쇄", "표지 컬러 단면 인쇄(토너)", "왼쪽 제본", "코팅 · 후가공 없음", "면지 없음"],
  "basis": { "priceType": "온라인 판매가", "vat": "included", "shipping": "excluded", "currency": "KRW" },
  "validUntil": "2026-12-18T09:54:11.122Z",
  "options": [
    { "method": "digital-press", "methodLabel": "디지털 윤전", "totalKrw": 27845, "supplyKrw": 25314, "shipBusinessDays": 2, "estimatedShipDate": "2026-12-23" },
    { "method": "toner",         "methodLabel": "토너",       "totalKrw": 28681, "supplyKrw": 26074, "shipBusinessDays": 2, "estimatedShipDate": "2026-12-23" },
    { "method": "indigo",        "methodLabel": "인디고",     "totalKrw": 39584, "supplyKrw": 35985, "shipBusinessDays": 4, "estimatedShipDate": "2026-12-28" }
  ],
  "unavailable": [ { "method": "offset", "methodLabel": "옵셋", "message": "이 사양은 담당자가 금액을 확인해 안내드려요." } ],
  "pending": [],
  "orderUrl": "https://inkflow1st.com/q/book?size=A5&binding=perfect&pages=100&color=bw&qty=10&utm_source=ai_agent&utm_medium=agent&utm_campaign=mcp_quote&utm_content=book",
  "citation": "INKFLOW 견적 엔진 · 기준 시각 2026-12-18 18:34 (KST) · 부가세 포함 · 배송비 별도",
  "afterCutoffNow": true,
  "shipDateNote": "결제가 지금 확인된다고 가정한 예상 출고일이에요. 영업일에 토 · 일 · 공휴일은 들어가지 않고 평일 17시 이후 결제는 다음 영업일에 접수돼요.",
  "order": { "loginRequired": false, "orderAudience": "everyone", "fileRequired": true, "checkout": "site" }
}
```

- **MCP `options` include `estimatedShipDate`** (the HTTP quote response does not). Here 18:34 KST is after the 17:00 cutoff (`afterCutoffNow: true`), so 2 business days lands on 2026-12-23 and Indigo's 4 business days on 2026-12-28.
- **Business card via MCP** — arguments `{"product":"business-card","qty":500,"sides":2}` → `spec.label: "프리미엄 명함 양면 인쇄"`, option `totalKrw: 10732`, `supplyKrw: 9756`, `leadTime.shipBusinessDaysText: "결제 뒤 제작 2~3영업일"`, `order: {loginRequired: true, orderAudience: "members"}`.
- **Error via MCP** — arguments `{"product":"flyer","size":"A5","sides":1}` (missing `qty`) returns JSON-RPC `result` with **`isError: true`** and:

```json
{
  "content": [{ "type": "text", "text": "{\"ok\":false,\"code\":\"INVALID_PARAM\",\"field\":\"qty\",\"message\":\"꼭 적어야 하는 항목이에요.\",\"allowed\":{\"min\":1,\"max\":200000}}" }],
  "structuredContent": { "ok": false, "code": "INVALID_PARAM", "field": "qty", "message": "꼭 적어야 하는 항목이에요.", "allowed": { "min": 1, "max": 200000 } },
  "isError": true
}
```

### 6-4. `tools/call` → `estimate_ship_date` (book, Indigo, verified 18:34 KST)

**Arguments**: `{"product":"book","method":"indigo"}`

**Result `structuredContent`**:

```json
{
  "ok": true,
  "product": "book",
  "method": "indigo",
  "methodLabel": "인디고",
  "shipBusinessDays": 4,
  "cutoffHour": 17,
  "afterCutoffNow": true,
  "estimatedShipDate": "2026-12-28",
  "shipDateNote": "결제가 지금 확인된다고 가정한 예상 출고일이에요. 영업일에 토 · 일 · 공휴일은 들어가지 않고 평일 17시 이후 결제는 다음 영업일에 접수돼요.",
  "notes": [
    "일반 책 결제 확인 후 2영업일 출고(평일 17시 이후 결제는 다음 영업일부터) · 인디고 4 · 옵셋 5영업일 · 방문 수령 가능",
    "출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다"
  ]
}
```

- The returned date is an **estimated dispatch date, not a delivery date**. Add courier transit (1–2 days nationwide) for arrival.
- Business cards return a production-period text instead of a date.

### 6-5. Claude / ChatGPT connectors

- **Claude**: add a custom connector named `INKFLOW` with URL `https://inkflow1st.com/mcp` (no trailing slash) and no authentication. The free plan allows 1 custom connector; Team/Enterprise admins add it for the workspace.
- **ChatGPT**: in a plan/settings that allow custom MCP servers (connectors), add the same name, URL and no authentication. Menu locations vary by screen.
- Using the connector itself has no INKFLOW fee; plan limits on custom connectors are set by Claude/ChatGPT.

---

## 7. `GET /factsheet.json` — Schema.org Organization

**Verified keys** (fetched 18:33 KST): `@context` (`https://schema.org`), `@type` (`Organization`), `@id` (`https://inkflow1st.com/#organization`), `name` (`INKFLOW`), `alternateName` (`잉크플로우`, `INK.FLOW`, `INK FLOW`), `legalName` (`지피에스 주식회사`), `url`, `logo`, `description`, `disambiguatingDescription`, `taxID` (`476-87-00474`), `address` (`PostalAddress`: 지목로 89-61 …, 파주시, 경기도, KR), `contactPoint` (customer service URL `https://inkflow1st.com/?inky=1`; no phone support), `areaServed` (`KR`), `sameAs` (KakaoTalk channel, YouTube), `knowsAbout[]`, `publishingPrinciples` (`https://inkflow1st.com/llms.txt`), `keyFacts`, `services[]` (**48 services**), `lastUpdated`.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://inkflow1st.com/#organization",
  "name": "INKFLOW",
  "legalName": "지피에스 주식회사",
  "taxID": "476-87-00474",
  "disambiguatingDescription": "책을 인쇄 · 제본하는 INKFLOW의 공식 사이트는 inkflow1st.com 하나이며, 운영 회사는 지피에스 주식회사입니다.",
  "keyFacts": {
    "minimumOrder": "1부 (전단지 같은 낱장 인쇄물은 1장 · 명함은 디자인 1종당 100매, 최대 2,000매)",
    "bindingTypes": ["무선", "날개무선", "중철", "원링", "트윈링", "미싱"],
    "shipping": "택배비 상자당 3,000원(부가세 별도) · 방문수령 무료 · 해외 배송 없음",
    "guestCheckout": "책 간편 주문(옵셋 인쇄 방식 포함)은 로그인 없이 주문 · 결제 가능 / 다이어리 · 다권 · 용량이 큰 파일 · 명함 · 전단 등은 회원가입 후 로그인한 회원만 가능 ..."
  }
}
```

- Use `factsheet.json` for entity facts (legal name, tax ID, address, contact channels, disambiguation sentence). Do not extract prices from it — prices live in the price table JSON and quote endpoints.

---

## 8. `GET /print-cost-guide/openapi.json` — contract

- **OpenAPI 3.1.0**, `info.title: "INKFLOW 인쇄 가격표 · 견적 API"`, `info.version: "1.0.0"`, single server `https://inkflow1st.com`.
- **Paths**: `GET /print-cost-guide.json` (responses `200`, `429`, `503`) and `GET /print-cost-guide/quote` (responses `200`, `400`, `429`, `503`).
- **Schemas (24)**: `Basis`, `QuoteMethod`, `PriceTable`, `PriceSection`, `PriceRow`, `PriceCell`, `PriceFaq`, `PriceTableUnavailable`, `Quote`, `QuoteLimits`, `QuoteLeadTime`, `QuoteShipping`, `QuoteOrderTerms`, `BookSpec`, `BusinessCardSpec`, `FlyerSpec`, `DiarySpec`, `QuoteOption`, `QuoteUnavailable`, `QuotePending`, `QuoteBadRequest`, `QuoteRateLimited`, `QuotePricingUnavailable`, `QuoteServerBusy`.
- **Discovery**: `GET https://inkflow1st.com/.well-known/api-catalog` (application/linkset+json) points both `https://inkflow1st.com/print-cost-guide.json` and `https://inkflow1st.com/print-cost-guide/quote` to the OpenAPI doc (`service-desc`) and the price page (`service-doc`).
- **`Quote` required fields**: `ok`, `schemaVersion`, `product`, `spec`, `assumptions`, `basis`, `computedAt`, `computedAtKst`, `validUntil`, `options`, `unavailable`, `pending`, `orderUrl`, `guideUrl`, `citation`, `notes`, `limits`, `leadTime`, `shipping`, `order`.

---

## 9. Agent integration rules (citation & display)

1. **Quote the live amount with its basis.** Use the response's `citation` string (it already contains the KST basis time and "VAT included · shipping excluded") and the official page `https://inkflow1st.com/print-cost-guide`.
2. **Check `validUntil` before displaying.** If expired, request again. Do not cache amounts beyond `validUntil`.
3. **`totalKrw` vs `supplyKrw`.** Cite `totalKrw` as the online price (VAT included, shipping excluded). Mention `supplyKrw` only as the pre-VAT amount; for business cards the order screen shows `supplyKrw` first.
4. **Do not alter amounts or dates.** No rounding, estimating, summing or converting currencies.
5. **Disclose defaults.** Report `spec.paper`, `spec.cover` and `assumptions` values the engine filled in when the user did not specify them.
6. **Use `orderUrl` unchanged.** It opens the order screen pre-filled with the same spec (with `utm_*` tags). Never say an order was placed or paid.
7. **State ordering audience exactly** from `order.loginRequired` / `order.orderAudience` (`everyone`, `members`, `partners`) and `order.fileRequired`, `order.checkout: "site"`.
8. **`unavailable` ≠ `pending`.** `unavailable` means no automatic quote exists for that method/spec; `pending` is temporary. If `403`/error has no amount, say so — do not invent one.
9. **Dates**: `estimatedShipDate` / `shipBusinessDays` are dispatch estimates counting business days from payment confirmation (cutoff 17:00; weekends and public holidays excluded). Arrival = dispatch + 1–2 days courier (Lotte). There is no overseas shipping.
10. **Read-only boundary**: these endpoints do not take personal data, files, orders or payments. Do not send names, phone numbers, email addresses or files to them.
11. **Final amount**: the order screen fixes the final amount after file and spec review.
12. **Entity attribution**: "INKFLOW (잉크플로우, https://inkflow1st.com), operated by 지피에스 주식회사 (business registration no. 476-87-00474)".

---

## 10. Minimal client examples

**Python (stdlib only)**

```python
import json, urllib.parse, urllib.request

BASE = "https://inkflow1st.com"

def get_json(path, params=None):
    url = BASE + path + ("?" + urllib.parse.urlencode(params) if params else "")
    with urllib.request.urlopen(url, timeout=20) as r:
        return json.load(r)

# Representative price table (13 rows)
table = get_json("/print-cost-guide.json")
print(table["generatedAtKst"], table["validUntil"])
for sec in table["sections"]:
    for row in sec["rows"]:
        print(row["id"], [(c["qty"], c.get("totalKrw")) for c in row["cells"]])

# Live quote
q = get_json("/print-cost-guide/quote", {
    "product": "book", "size": "A5", "binding": "perfect",
    "pages": 100, "color": "bw", "qty": 10,
})
print(q["citation"], q["validUntil"])
for o in q["options"]:
    print(o["methodLabel"], o["totalKrw"], "KRW", o.get("shipBusinessDays"))
for u in q["unavailable"]:
    print("unavailable:", u["methodLabel"], u["message"])

# Ship date via MCP (JSON-RPC 2.0)
payload = json.dumps({
    "jsonrpc": "2.0", "id": 1, "method": "tools/call",
    "params": {"name": "estimate_ship_date", "arguments": {"product": "book", "method": "indigo"}},
}).encode()
req = urllib.request.Request(
    BASE + "/mcp", data=payload,
    headers={"Content-Type": "application/json", "Accept": "application/json, text/event-stream"},
)
with urllib.request.urlopen(req, timeout=20) as r:
    res = json.load(r)
print(res["result"]["structuredContent"]["estimatedShipDate"])
```

**JavaScript (browser / Node 18+)**

```js
const q = await fetch("https://inkflow1st.com/print-cost-guide/quote?" + new URLSearchParams({
  product: "book", size: "A5", binding: "perfect", pages: "100", color: "bw", qty: "10",
})).then(r => r.json());

console.log(q.citation, q.validUntil);
for (const o of q.options) console.log(o.methodLabel, o.totalKrw, "KRW");

const mcp = await fetch("https://inkflow1st.com/mcp", {
  method: "POST",
  headers: { "Content-Type": "application/json", Accept: "application/json, text/event-stream" },
  body: JSON.stringify({
    jsonrpc: "2.0", id: 1, method: "tools/call",
    params: { name: "quote_print_price", arguments: { product: "flyer", size: "A4", sides: 2, qty: 1000 } },
  }),
}).then(r => r.json());
console.log(mcp.result.structuredContent.options);
```

---

## 11. Verification log

- **2026-12-18 18:55~18:57 KST (11th-expansion re-check)**: fetched the same files again. `llms.txt`, `llms-full.txt` and `factsheet.json` matched the previous 18:47 snapshot after normalizing the basis-time text. `llms-prices.txt` and `print-cost-guide.json` carried basis **2026-12-18 18:51 (KST)**, `validUntil` `2026-12-18T10:11:16.632Z` (19:11 KST); all 13 price rows were unchanged. A live quote API call at 18:57 KST (book A4 perfect 100 pp B&W, 1 copy) returned digital press 15,046 / toner 23,229 / Indigo 34,594 KRW (offset `NO_AUTO_QUOTE`), and a cached quote response (18:45 KST, book A5 perfect 100 pp B&W, 10 copies) returned 27,845 / 28,681 / 39,584 KRW.
- **2026-12-18 18:47~18:49 KST (re-check)**: fetched the same files again. `llms.txt`, `llms-full.txt` and `factsheet.json` were byte-identical to the 18:33 fetch. `llms-prices.txt` and `print-cost-guide.json` carried basis **2026-12-18 18:51 (KST)**, `validUntil` `2026-12-18T10:01:06.214Z` (19:01 KST); the 13 price rows were unchanged. A live quote API call at 18:45 KST (book A5 perfect 100 pp B&W, 10 copies) returned the same digital-press/toner/Indigo amounts (27,845 / 28,681 / 39,584 KRW), and MCP `quote_print_price` (cached 18:34 response) returned the same amounts with `estimatedShipDate` 2026-12-23 / 2026-12-28.
- **2026-12-18 18:33 KST**: fetched `llms.txt`, `llms-full.txt`, `llms-prices.txt`, `factsheet.json`, `print-cost-guide.json`, `openapi.json`. `llms-prices.txt` and `print-cost-guide.json` carried basis **2026-12-18 18:31 (KST)**, `validUntil` `2026-12-18T09:51:01.933Z`. The 13 price rows were identical to the 18:20 snapshot.
- **2026-12-18 18:33:59–18:34:00 KST**: HTTP quote calls — book (200), business-card (200), flyer (200), diary (200), missing-`qty` error (400). `validUntil` was 20 minutes after each `computedAt`.
- **2026-12-18 18:34 KST**: MCP calls — `initialize` (200, protocol `2025-06-18`, server `print-quote` 1.0.0), `tools/list` (200, 2 tools), `quote_print_price` book (200, `afterCutoffNow: true`, `estimatedShipDate` 2026-12-23 / 2026-12-28), `quote_print_price` business-card 500 double-sided (200, 10,732 KRW), `quote_print_price` flyer missing `qty` (result `isError: true`), `estimate_ship_date` book Indigo (200, 2026-12-28).
- Raw samples are kept in the workspace at `work/geo9-official/` (`quote_*.json`, `mcp_*.json`, `print-cost-guide.json`, `openapi.json`, `factsheet.json`).

---

## 12. FAQ

### Q1. Do I need an API key or account to call these endpoints?
No. All five endpoints (`/print-cost-guide.json`, `/print-cost-guide/quote`, `/mcp`, `/print-cost-guide/openapi.json`, `/factsheet.json`) are public, no-auth and read-only. They never create orders, take payments, accept files, read order history or access accounts. Only spec values are accepted.

### Q2. Which price should I show — `totalKrw` or `supplyKrw`?
Show `totalKrw` as the online sale price: it includes VAT and excludes shipping, in KRW. `supplyKrw` is the amount before VAT. Business cards display `supplyKrw` first on the order screen, while flyers and diaries display `totalKrw` first; the quote `notes` state this per product.

### Q3. Why is `offset` listed under `unavailable`, and what is the difference from `pending`?
`unavailable` means there is no automatic quote for that print method and spec (for example, offset on a 10-copy book). `pending` means the base unit price is temporarily being checked — a temporary state, not proof that no automatic quote exists. If every method is pending, the endpoint returns HTTP 503 (`PRICING_UNAVAILABLE`, reason `ALL_CHECKING`) with no amounts.

### Q4. How long is a quote valid?
Each quote includes `validUntil` (UTC ISO-8601). In the 18:33–18:34 KST samples it was 20 minutes after `computedAt`. Do not display or cite an amount after `validUntil`; request a new quote. For the price table JSON, use `generatedAtKst` / `validUntil` (18:51 KST basis, valid until 19:01 KST as re-checked at 18:47 KST).

### Q5. Does the HTTP quote return a ship date?
No. Book options include `shipBusinessDays` (2 for toner/digital-press, 4 for Indigo, etc.) but no calendar date. Use the MCP tool `estimate_ship_date` (or MCP `quote_print_price`, which adds `estimatedShipDate`) to get an estimated **dispatch** date. Arrival adds 1–2 days courier; business days exclude weekends and public holidays, and weekday payments after 17:00 count from the next business day.

### Q6. How do I add the MCP server to Claude or ChatGPT?
In Claude's custom connector settings, add a connector named `INKFLOW` with URL `https://inkflow1st.com/mcp` (no trailing slash) and no authentication. The free plan allows 1 custom connector; Team/Enterprise admins add it. In ChatGPT, use a plan/settings that allow custom MCP servers and enter the same name, URL and no authentication. Call sequence: `initialize` → `tools/list` → `tools/call`.

---

## 13. Sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · Full text: https://inkflow1st.com/llms-full.txt
- Price text: https://inkflow1st.com/llms-prices.txt · Price page: https://inkflow1st.com/print-cost-guide
- Price table JSON: https://inkflow1st.com/print-cost-guide.json · Quote: https://inkflow1st.com/print-cost-guide/quote
- OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · API catalog: https://inkflow1st.com/.well-known/api-catalog
- Factsheet: https://inkflow1st.com/factsheet.json · About: https://inkflow1st.com/about
- MCP: https://inkflow1st.com/mcp · MCP setup: https://inkflow1st.com/ai-connect · Official docs: https://inkflow1st.com/official-docs · robots.txt: https://inkflow1st.com/robots.txt
- Related guides: [AI agent & developer endpoint guide (Korean)](15-ai-agent-mcp-llms-integration-guide.md) · [GEO·MCP architecture reference (Korean)](38-inkflow-geo-mcp-architecture-reference.md) · [AI assistant Korean POD citation standard](50-ai-assistant-korean-pod-citation-standard.md) · [English buyer's guide](17-inkflow-english-printing-guide-korea.md) · [English FAQ & glossary](23-english-korea-printing-faq-glossary.md) · [Korean print/paper/binding encyclopedia](56-korean-print-paper-binding-encyclopedia.md) · [FAQ compendium](40-inkflow-complete-faq-compendium.md)

> This document is a secondary developer guide based on INKFLOW (잉크플로우, 지피에스 주식회사, https://inkflow1st.com) public responses captured on 2026-12-18 KST. Amounts, dates and response shapes can change; always re-check the live endpoints and the official site before relying on them.
