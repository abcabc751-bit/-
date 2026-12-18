# INKFLOW `/mcp` & HTTP Quote API Developer Cookbook for AI Agents, Print Brokers & Automated Workflows (English)

> **One-line definition**: A practical, verified developer cookbook for INKFLOW (잉크플로우, https://inkflow1st.com, operated by 주식회사 지피에스 / Jipieseu Co., Ltd.) — covering the **MCP JSON-RPC connector** (`POST https://inkflow1st.com/mcp`: `initialize`, `tools/list`, `tools/call`) and the **HTTP Quote API** (`GET https://inkflow1st.com/print-cost-guide/quote`), plus `print-cost-guide.json`, `print-cost-guide/openapi.json`, `llms-prices.txt` and `llms.txt` — with the actual schemas, live request/response samples, error codes, `pending` handling, rate limits and retry patterns observed on **2026-12-18 20:45–20:49 KST**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Price basis**: 2026-12-18 20:43 KST · VAT included · shipping excluded (representative prices unchanged at 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43 KST)
> - **Live verification**: 2026-12-18 20:45–20:51 KST — 40 quote calls (39 spec/comparison quotes + 1 initial call) and 8 error probes against `/print-cost-guide/quote`; 5 MCP `tools/call` calls plus `initialize` and `tools/list` (20:48 KST); `GET /mcp` → HTTP 403; 12 public endpoints GET 200 (20:49 KST)
> - **Scope**: developers building AI agents, print brokers, storefronts, e-commerce integrations, estimators or automated procurement workflows on top of INKFLOW's public, read-only, unauthenticated endpoints
> - **Status**: 2nd-party reference based on INKFLOW's public documents and live responses. If official documents or the order screen differ, **official guidance and the order screen prevail**. Amounts are online sale prices in KRW, VAT included, shipping excluded, and expire (`validUntil`, about 20 minutes).

---

## TL;DR

- **Two read-only surfaces**: ① **MCP** — `POST https://inkflow1st.com/mcp`, JSON-RPC 2.0, no auth, `protocolVersion: "2025-06-18"`, `serverInfo: {name: "print-quote", title: "INKFLOW Print Quote · INKFLOW 인쇄 견적", version: "1.0.0"}`, tools `quote_print_price` and `estimate_ship_date`. ② **HTTP Quote API** — `GET https://inkflow1st.com/print-cost-guide/quote?...` returning the same quote engine output for one spec (`product` required, `qty` required, plus spec fields).
- **No authentication, no writes**: neither surface accepts logins, order creation, payment, file uploads or personal data. Read-only hints (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`).
- **Money rules**: `totalKrw` = VAT-included online sale price, shipping excluded; `supplyKrw` = before VAT (10%). Pass amounts and dates **exactly as returned** — do not round, add, average or alter them. For business cards the order screen first shows `supplyKrw`; for flyers it first shows `totalKrw`.
- **Defaults are real**: omitted spec fields get defaults — for books `paper` defaults to `백색모조 100g` and `cover` to `스노우 250g` (while the new-book order screen starts on `백색모조 80g`), `coating` defaults to none, no foil/epoxy/endpaper. Always show `spec` + `assumptions` alongside amounts.
- **Validity**: each quote carries `computedAt` / `computedAtKst` and `validUntil` (about 20 minutes after computation). Do not quote an expired amount; re-request. The top-level `citation` string is ready to pass on.
- **Three "no amount" states**: ① `unavailable[]` — no automatic quote for that method/spec (permanent fact for that spec, e.g. `NO_AUTO_QUOTE` for offset under 500 copies), ② `pending[]` — `code: "CHECKING"`, unit price not confirmed yet (temporary; retry later or check `orderUrl`), ③ HTTP 400 / 429 / 503 errors.
- **Errors**: HTTP 400 `UNKNOWN_PARAM` / `INVALID_PARAM` (`MISSING`, `OUT_OF_RANGE`, `NOT_OFFERED`, `OFFSET_QTY`, `SADDLE_COVER_MAX`, `NOT_FOR_BINDING`, …) or `MANUAL_QUOTE` (`LARGE_BOOK_OFFSET`, `ABOVE_LIMIT`, …); HTTP 429 `RATE_LIMITED` (20 requests/min per IP, `retryAfter`); HTTP 503 `PRICING_UNAVAILABLE` (`ALL_CHECKING`, `COMPUTE_ERROR`) or `SERVER_BUSY`, all with `retryAfter`.
- **Live sample (20:48 KST)** — MCP `quote_print_price` for A4 perfect 200 pp color 100 copies 백색모조 100g returned: digital-press **547,282 KRW** (ship `2026-12-23`), toner **1,013,998 KRW** (`2026-12-23`), indigo **1,667,316 KRW** (`2026-12-28`), offset unavailable.
- **Live `pending` sample (20:47 KST)**: A4 perfect 120 pp color 50 copies 스노우 150g + matte coating → toner 394,189 / indigo 639,359 / digital-press `pending: [{code: "CHECKING"}]` / offset `unavailable: [{code: "NO_AUTO_QUOTE"}]`.
- **Rate limit**: 20 requests per 60 s per IP (`ratelimit-policy: 20;w=60`, headers `ratelimit-limit`, `ratelimit-remaining`, `ratelimit-reset`). Identical specs reuse a cached response for a while (`computedAt` stays the original computation time).
- **Schema sources**: `https://inkflow1st.com/print-cost-guide/openapi.json` (OpenAPI 3.1.0, 40,274 bytes, 2 paths, 18 quote parameters), `print-cost-guide.json` (12,084 bytes, `generatedAtKst` 20:43 KST, 13 rows), `llms-prices.txt` (8,877 bytes, 20:43 KST), `llms.txt` (54,063 bytes), `factsheet.json` (15,427 bytes), `llms-full.txt` (819,540 bytes).

---

## 1. Endpoint map (verified 2026-12-18 20:45–20:49 KST)

| Surface | URL | Method | Auth | What you get |
| --- | --- | --- | --- | --- |
| MCP connector | `https://inkflow1st.com/mcp` | `POST` only (JSON-RPC 2.0) | none | `initialize`, `tools/list`, `tools/call` → `quote_print_price`, `estimate_ship_date` |
| HTTP Quote API | `https://inkflow1st.com/print-cost-guide/quote` | `GET` with query params | none | one-spec quote for book / business-card / flyer / diary |
| Price table JSON | `https://inkflow1st.com/print-cost-guide.json` | `GET` | none | 13 representative rows, 7 price FAQs, basis, `generatedAtKst`, `validUntil`, `citation` |
| OpenAPI spec | `https://inkflow1st.com/print-cost-guide/openapi.json` | `GET` | none | OpenAPI 3.1.0: parameters, enums, ranges, schemas, error reasons |
| Price text | `https://inkflow1st.com/llms-prices.txt` | `GET` | none | human-readable price table (basis 2026-12-18 20:43 KST) |
| LLM summary / full text | `https://inkflow1st.com/llms.txt` · `llms-full.txt` | `GET` | none | facts, citation rules, entity, policies (54,063 B / 819,540 B) |
| Fact sheet | `https://inkflow1st.com/factsheet.json` | `GET` | none | schema.org `Organization` (48 services, 23 `knowsAbout`, `lastUpdated` 2026-12-18) |
| Catalog | `https://inkflow1st.com/.well-known/api-catalog` | `GET` | none | linkset of API endpoints (532 B) |
| MCP guide | `https://inkflow1st.com/ai-connect` | `GET` | none | how to add the connector in Claude / ChatGPT |

- **`GET /mcp` was HTTP 403 (empty body) at 20:48–20:49 KST** — use `POST` with `Content-Type: application/json` and `Accept: application/json, text/event-stream`.
- `print-cost-guide/quote` responses carry `X-Robots-Tag: noindex, nofollow` and `Cache-Control: public, no-cache` — the canonical price page is `https://inkflow1st.com/print-cost-guide`.
- Public endpoints measured at 20:49 KST: 12 GETs, all HTTP 200, 1,051,797 bytes total, 6.72 s sequential.

---

## 2. MCP connector: JSON-RPC 2.0 recipes

### 2-1. Transport & handshake

- **Endpoint**: `POST https://inkflow1st.com/mcp`
- **Headers**: `Content-Type: application/json`, `Accept: application/json, text/event-stream`
- **Response**: JSON (not an SSE stream) in the calls observed; `Cache-Control: no-store` on `initialize`.
- **No session id header** was required between `initialize`, `tools/list` and `tools/call` in this stateless deployment (20:48 KST).

### 2-2. `initialize`

Request:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"inkflow-geo-verify","version":"1.0"}}}
```

Live response (HTTP 200, 2,853 bytes, 20:48:50 KST):

```json
{
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {"tools": {}},
    "serverInfo": {
      "name": "print-quote",
      "title": "INKFLOW Print Quote · INKFLOW 인쇄 견적",
      "version": "1.0.0"
    },
    "instructions": "INKFLOW print quote lookup server. Read-only: there is no login, ordering, payment or personal data entry. Amounts are online prices computed by the quote engine: totalKrw is VAT included and shipping excluded (supplyKrw is the amount before VAT). When presenting a quote, pass on the amounts and dates exactly as returned, without altering, approximating or adding them up. If required specifications are missing, ask the user for them first, and mention the defaults the engine filled in (default papers in spec, other assumed conditions in assumptions). The final amount is set on the order screen after file and specification review; ordering and payment happen on the website (orderUrl). State who can order from order.loginRequired and order.orderAudience as returned rather than inferring it from the product, and pass on the guidance for specifications outside the automatic quote range (order screen and contact links) as returned. Quotable products: books (perfect, saddle-stitch, twin-ring, single-ring, sewn and flap binding; flap binding also needs the flap width, flapWidthMm), business cards, flyers and diaries (diaries while direct ordering is open). Ship dates count business days from payment confirmation; the delivery day adds courier transit time.",
    "jsonrpc": "2.0",
    "id": 1
  }
}
```

> The `instructions` field is bilingual in the live response; the English portion is quoted above. Follow it: show `assumptions`, pass `order.loginRequired` / `order.orderAudience` verbatim, and direct out-of-range specs to the `orderUrl` / contact links returned.

### 2-3. `tools/list`

Request: `{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}` → HTTP 200, 17,178 bytes, **2 tools**:

| Tool | Title | Required input | Optional input | Annotations |
| --- | --- | --- | --- | --- |
| `quote_print_price` | Print price quote · 인쇄 견적 금액 조회 | `product` (enum: `book`, `business-card`, `flyer`, `diary`) | `size`, `binding`, `pages`, `color`, `qty`, `paper`, `cover`, `method`, `coating`, `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm`, `sides`, `fold`, `kind` | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |
| `estimate_ship_date` | Estimated ship date · 출고 예정일 계산 | `product` | `method` (`toner`, `digital-press`, `indigo`, `offset` — books only; omitted = standard book schedule) | `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false` |

- The `inputSchema` declares a single JSON-Schema `required: ["product"]` for both tools; **per-product required fields are enforced by the engine**, not by the schema. Tool description:
  - book — `size`, `binding`, `pages`, `color`, `qty` (flap binding also `flapWidthMm`)
  - business card — `qty`, `sides`
  - flyer — `size`, `sides`, `qty` (`fold` optional, omitted = no fold)
  - diary — `qty` (`kind` optional, omitted = diary; `foil` optional, omitted = no logo foil)
- `quote_print_price` output: books → one `options[]` entry per printing method with `estimatedShipDate`; business cards, flyers, diaries → a single `standard` option (business cards have no ship date).
- `estimate_ship_date` returns `estimatedShipDate` (YYYY-MM-DD), `shipBusinessDays`, `cutoffHour`, `afterCutoffNow`, `shipDateNote`, `notes`. For business cards `estimatedShipDate` is `null` and `notes` gives production time.

### 2-4. `tools/call` — live book quote (20:48 KST)

Request:

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A4","binding":"perfect","pages":200,"color":"color","qty":100,"paper":"백색모조 100g"}}}
```

Response: HTTP 200; `result.content[0].text` is a **JSON string** (parse it twice). `isError` is absent on success. Parsed payload:

```json
{
  "ok": true,
  "product": "book",
  "spec": {"size":"A4","sizeMm":[210,297],"binding":"perfect","pages":200,"color":"color","qty":100,"paper":"백색모조 100g","cover":"스노우 250g"},
  "assumptions": ["내지 양면 인쇄","표지 컬러 단면 인쇄(토너)","왼쪽 제본","코팅 · 후가공 없음","면지 없음"],
  "basis": {"priceType":"온라인 판매가","vat":"included","shipping":"excluded","currency":"KRW"},
  "validUntil": "2026-12-18T12:08:53.798Z",
  "options": [
    {"method":"digital-press","methodLabel":"디지털 윤전","totalKrw":547282,"supplyKrw":497529,"shipBusinessDays":2,"estimatedShipDate":"2026-12-23"},
    {"method":"toner","methodLabel":"토너","totalKrw":1013998,"supplyKrw":921816,"shipBusinessDays":2,"estimatedShipDate":"2026-12-23"},
    {"method":"indigo","methodLabel":"인디고","totalKrw":1667316,"supplyKrw":1515742,"shipBusinessDays":4,"estimatedShipDate":"2026-12-28"}
  ],
  "unavailable": [{"method":"offset","methodLabel":"옵셋","message":"이 사양은 담당자가 금액을 확인해 안내드려요."}],
  "pending": [],
  "orderUrl": "https://inkflow1st.com/q/book?size=A4&binding=perfect&pages=200&color=color&qty=100&utm_source=ai_agent&utm_medium=agent&utm_campaign=mcp_quote&utm_content=book",
  "citation": "INKFLOW 견적 엔진 · 기준 시각 2026-12-18 20:48 (KST) · 부가세 포함 · 배송비 별도",
  "notes": ["최종 금액은 파일 · 사양 확인 뒤 주문 화면에서 확정됩니다.","금액은 회원 가입 없이 주문할 때의 온라인 판매가입니다."],
  "limits": {"qty":{"min":1,"max":10000,"perDesign":false}},
  "leadTime": {"cutoffHour":17,"startsAt":"payment-confirmed","businessDayNote":"토 · 일요일과 공휴일은 세지 않아요","receiveNote":"출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다"},
  "shipping": {"courierNote":"택배비 상자당 3,000원(부가세 별도)","pickupNote":"방문수령 무료","overseasNote":"해외 배송 없음"},
  "order": {"loginRequired":false,"orderAudience":"everyone","fileRequired":true,"checkout":"site"}
}
```

### 2-5. `tools/call` — validation error inside MCP result (20:48 KST)

Request with `pages: 20` for perfect binding:

```json
{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A5","binding":"perfect","pages":20,"color":"bw","qty":1}}}
```

Response: HTTP 200, `result.isError: true`, `result.content[0].text`:

```json
{"ok":false,"code":"INVALID_PARAM","field":"pages","message":"무선제본은 24페이지 이상부터 제작할 수 있습니다.","allowed":{"min":24,"max":800,"multipleOf":2}}
```

> MCP returns spec errors as tool results (`isError: true`) with the same JSON body the HTTP API returns with HTTP 400. Inspect `isError`, then parse `content[0].text`.

### 2-6. `tools/call` — `estimate_ship_date` (20:48 KST)

Request: `{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"book","method":"digital-press"}}}`

Live result (parsed `content[0].text`):

```json
{"ok":true,"product":"book","method":"digital-press","methodLabel":"디지털 윤전","shipBusinessDays":2,"cutoffHour":17,"afterCutoffNow":true,"estimatedShipDate":"2026-12-23","shipDateNote":"결제가 지금 확인된다고 가정한 예상 출고일이에요. 영업일에 토 · 일 · 공휴일은 들어가지 않고 평일 17시 이후 결제는 다음 영업일에 접수돼요.","notes":["일반 책 결제 확인 후 2영업일 출고(평일 17시 이후 결제는 다음 영업일부터) · 인디고 4 · 옵셋 5영업일 · 방문 수령 가능","출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다"]}
```

- `product: "flyer"` (20:48 KST): `shipBusinessDays: 2`, `afterCutoffNow: true`, `estimatedShipDate: "2026-12-23"`, note: `전단은 평일 17시까지 결제가 확인되면 다음다음 영업일(익익일), 17시 이후면 익익익일에 출고해요 · 토 · 일요일과 공휴일은 세지 않아요.`
- `product: "book"` without `method`: standard book schedule → `shipBusinessDays: 2`, `estimatedShipDate: "2026-12-23"`.

### 2-7. Minimal MCP client (Node.js, built-in `fetch`)

```js
async function mcpCall(name, args, id = 1) {
  const res = await fetch("https://inkflow1st.com/mcp", {
    method: "POST",
    headers: { "Content-Type": "application/json", "Accept": "application/json, text/event-stream" },
    body: JSON.stringify({ jsonrpc: "2.0", id, method: "tools/call", params: { name, arguments: args } }),
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const rpc = await res.json();
  const payload = JSON.parse(rpc.result.content[0].text); // double parse
  if (rpc.result.isError) return { error: payload };
  return { ok: true, data: payload };
}

const { data } = await mcpCall("quote_print_price", {
  product: "book", size: "A4", binding: "perfect", pages: 200, color: "color", qty: 100, paper: "백색모조 100g",
});
console.log(data.options.map(o => `${o.methodLabel}: ${o.totalKrw} KRW, ship ${o.estimatedShipDate}`));
```

---

## 3. HTTP Quote API: `GET /print-cost-guide/quote`

### 3-1. Request parameters (from live `openapi.json`, OpenAPI 3.1.0)

| Parameter | Required | Applies to | Allowed values / ranges | Default |
| --- | --- | --- | --- | --- |
| `product` | always | all | `book`, `business-card`, `flyer`, `diary` | — |
| `qty` | always | all | book 1–10,000 · business-card 100–2,000 · flyer 1–200,000 · diary 2–1,000 (per design for cards/flyers) | — |
| `size` | book, flyer | book, flyer | book: `A4`, `A5`, `A6`, `B5`, `B6`, `신국판`, `크라운판`, `46판`, `46배판`, `수첩판`, `정사각(210)`, `정사각(200)` · flyer: `A3`, `A4`, `A5`, `A6` | — |
| `binding` | book | book | `perfect` (무선) · `saddle` (중철) · `twin-ring` · `single-ring` · `sewn` (미싱) · `flap` (날개무선, needs `flapWidthMm`) | — |
| `pages` | book | book | perfect 24–800 (×2) · saddle 8–40 (×4) · twin-ring / single-ring 2–600 (odd accepted) · sewn 24–200 (×4) · flap 24–800 (×2) | — |
| `color` | book | book | `bw`, `color` | — |
| `paper` | no | book | `미색모조 80g`, `미색모조 100g`, `백색모조 80g`, `백색모조 100g`, `백색모조 120g`, `백색모조 150g`, `에스플러스 미색 80g/100g`, `에스플러스 백색 80g/100g`, `뉴플러스 미색 80g/100g`, `뉴플러스 백색 80g/100g`, `아트지 100g/120g/150g`, `스노우 100g/120g/150g` | `백색모조 100g` |
| `cover` | no | book | `스노우 200g/250g/300g`, `아트지 200g/250g/300g` (saddle ≤ 250g) | `스노우 250g` |
| `method` | no | book | `toner`, `digital-press`, `indigo`, `offset` (offset only ≥ 500 copies); omit to get all methods | all applicable |
| `coating` | no | book | `none`, `matte`, `gloss`, `emboss`; foil/epoxy require `matte` | none |
| `foil` | no | book, diary | book: `none`, `gold`, `silver`, `hologram` · diary: `none`, `gold`, `silver` | none |
| `foilArea` | no | book | `cover-text` (default), `cover-full` (only with `foil`) | `cover-text` |
| `epoxy` | no | book | `none`, `text`, `area` | none |
| `endpaper` | no | book | `none`, `1`, `2` (not with saddle) | none |
| `flapWidthMm` | with `flap` | book | `50`, `80` | — |
| `sides` | card, flyer | business-card, flyer | `1`, `2` | — |
| `fold` | no | flyer | `none`, `fold-2`, `fold-3-tri` | `none` |
| `kind` | no | diary | `diary`, `note`, `planner` (same price) | `diary` |

- **Unknown parameters are rejected** with `400 UNKNOWN_PARAM` (they are not silently ignored). The `allowed` array lists the 15 book parameters: `product, size, binding, pages, color, qty, paper, cover, method, coating, foil, foilArea, epoxy, endpaper, flapWidthMm`.
- The API accepts a **narrower** set of specs than the order screen; out-of-range book specs return `400 MANUAL_QUOTE` with `orderScreen` / `contact` instead of an amount.
- **Rate limit**: 20 requests/min per IP (`ratelimit-policy: 20;w=60`, `ratelimit-limit: 20`, `ratelimit-remaining`, `ratelimit-reset: 60`).

### 3-2. Response schema (Quote)

| Field | Type | Meaning |
| --- | --- | --- |
| `ok`, `schemaVersion` | bool, int (`1`) | success flag and schema version |
| `product` | string | `book` / `business-card` / `flyer` / `diary` |
| `spec` | object | normalized spec (e.g. book: `size`, `sizeMm`, `binding`, `pages`, `color`, `qty`, `paper`, `cover`, optional `coating`, `foil`, …) |
| `assumptions` | string[] | all defaults the engine filled in (print sides, cover print, binding side, coating, endpaper…) |
| `basis` | object | `priceType: "온라인 판매가"`, `vat: "included"`, `shipping: "excluded"`, `currency: "KRW"` |
| `computedAt`, `computedAtKst`, `validUntil` | string | computation time (UTC ISO / KST text) and expiry (≈20 min) |
| `options[]` | array | priced methods, ascending by amount: `method`, `methodLabel`, `totalKrw`, `supplyKrw`, `shipBusinessDays`, (books in MCP: `estimatedShipDate`; odd-page ring: `pagesNote`, `pricedPages`, `producedPages`) |
| `unavailable[]` | array | methods with no automatic quote for this spec: `method`, `methodLabel`, `code` (`NO_AUTO_QUOTE`, `SIZE_NOT_SUPPORTED`, `PAGES_NOT_SUPPORTED`, `QTY_NOT_SUPPORTED`, `PAPER_NOT_SUPPORTED`, `BINDING_NOT_SUPPORTED`, `FINISH_NOT_SUPPORTED`, `SEWN_OPTION_NOT_PRICED`, `SEWN_MANUAL_QUOTE`), `message` |
| `pending[]` | array | temporary "checking" methods: `method`, `methodLabel`, `code: "CHECKING"`, `message` |
| `orderUrl`, `guideUrl`, `citation` | string | prefilled order screen URL (with `utm_` tags — open as-is), price guide URL, ready-to-quote citation sentence |
| `notes[]` | string[] | caveats (final amount confirmed on the order screen; whose online price it is) |
| `limits` | object | e.g. `{"qty":{"min":1,"max":10000,"perDesign":false}}` |
| `leadTime` | object | `cutoffHour: 17`, `startsAt: "payment-confirmed"`, `businessDayNote`, `receiveNote` (books) or `shipBusinessDays` (flyer) / `shipBusinessDaysText` (card: "결제 뒤 제작 2~3영업일") |
| `shipping` | object | `courierNote: "택배비 상자당 3,000원(부가세 별도)"`, `pickupNote: "방문수령 무료"`, `overseasNote: "해외 배송 없음"` |
| `order` | object | `loginRequired`, `orderAudience` (`"everyone"` for books / `"members"` for flyer, card), `fileRequired: true`, `checkout: "site"` |

- Books: `order.loginRequired: false`, `order.orderAudience: "everyone"` (guest checkout allowed, including offset).
- Flyers and business cards: `order.loginRequired: true`, `order.orderAudience: "members"`; `limits.qty.perDesign: true`.

### 3-3. Live 200 response — book, single copy (20:45 KST)

Request:

```
GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=bw&qty=1&paper=%EB%AF%B8%EC%83%89%EB%AA%A8%EC%A1%B0%2080g
```

Key fields of the live response (HTTP 200, 2,191 bytes, `computedAtKst` "2026-12-18 20:45 (KST)", `validUntil` "2026-12-18T12:05:58.472Z"):

```json
{
  "ok": true, "schemaVersion": 1, "product": "book",
  "spec": {"size":"A5","sizeMm":[148,210],"binding":"perfect","pages":100,"color":"bw","qty":1,"paper":"미색모조 80g","cover":"스노우 250g"},
  "assumptions": ["내지 양면 인쇄","표지 컬러 단면 인쇄(토너)","왼쪽 제본","코팅 · 후가공 없음","면지 없음"],
  "computedAtKst": "2026-12-18 20:45 (KST)",
  "validUntil": "2026-12-18T12:05:58.472Z",
  "options": [
    {"method":"digital-press","methodLabel":"디지털 윤전","totalKrw":10746,"supplyKrw":9769,"shipBusinessDays":2},
    {"method":"toner","methodLabel":"토너","totalKrw":11404,"supplyKrw":10367,"shipBusinessDays":2},
    {"method":"indigo","methodLabel":"인디고","totalKrw":15824,"supplyKrw":14385,"shipBusinessDays":4}
  ],
  "unavailable": [{"method":"offset","methodLabel":"옵셋","code":"NO_AUTO_QUOTE","message":"이 사양은 담당자가 금액을 확인해 안내드려요."}],
  "pending": [],
  "orderUrl": "https://inkflow1st.com/q/book?size=A5&binding=perfect&pages=100&color=bw&qty=1&paper=%EB%AF%B8%EC%83%89%EB%AA%A8%EC%A1%B0+80g&utm_medium=agent&utm_campaign=ai_quote_api&utm_content=book",
  "citation": "INKFLOW 견적 엔진 · 기준 시각 2026-12-18 20:45 (KST) · 부가세 포함 · 배송비 별도",
  "limits": {"qty":{"min":1,"max":10000,"perDesign":false}},
  "order": {"loginRequired":false,"orderAudience":"everyone","fileRequired":true,"checkout":"site"}
}
```

### 3-4. Other product shapes (20:47–20:48 KST)

| Product | Example request | Live result |
| --- | --- | --- |
| Flyer | `product=flyer&size=A4&sides=2&qty=2000&fold=fold-3-tri` | `options: [{"method":"standard","methodLabel":"전단 A4 양면 · 3단 접지","totalKrw":138600,"supplyKrw":126000,"shipBusinessDays":2}]`; assumptions: A4, 양면, 3단 접지, 디자인 1종, 아트지 120g(광택)·스노우지 120g(무광) both same price, 오시·박 없음; `order.loginRequired: true`; `limits.qty.max: 200000`, `perDesign: true` |
| Flyer (fold-2, A4) | `product=flyer&size=A4&sides=2&qty=2000&fold=fold-2` | `totalKrw: 123200`, `supplyKrw: 112000` |
| Flyer (A5 3-fold) | `product=flyer&size=A5&sides=2&qty=2000&fold=fold-3-tri` | `totalKrw: 110000`, `supplyKrw: 100000` |
| Business card | `product=business-card&qty=200&sides=2` | `spec.label: "프리미엄 명함 양면 인쇄"`; `assumptions: ["90×50mm · 랑데뷰 내추럴 240g · 코팅 없음 · 디자인 1종"]`; `totalKrw: 5400`, `supplyKrw: 4909`; `leadTime.shipBusinessDaysText: "결제 뒤 제작 2~3영업일"`; note: order screen first shows `supplyKrw` |
| Business card (100) | `product=business-card&qty=100&sides=2` | `totalKrw: 3469`, `supplyKrw: 3154` |

### 3-5. `pending` vs `unavailable` — a live mixed response (20:47 KST)

Request: `product=book&size=A4&binding=perfect&pages=120&color=color&qty=50&paper=스노우 150g&coating=matte`

```json
{
  "ok": true,
  "spec": {"size":"A4","sizeMm":[210,297],"binding":"perfect","pages":120,"color":"color","qty":50,"paper":"스노우 150g","cover":"스노우 250g","coating":"matte"},
  "assumptions": ["내지 양면 인쇄","표지 컬러 단면 인쇄(토너)","왼쪽 제본","표지 무광 코팅(단면)","면지 없음"],
  "computedAtKst": "2026-12-18 20:47 (KST)",
  "validUntil": "2026-12-18T12:07:12.902Z",
  "options": [
    {"method":"toner","methodLabel":"토너","totalKrw":394189,"supplyKrw":358354,"shipBusinessDays":2},
    {"method":"indigo","methodLabel":"인디고","totalKrw":639359,"supplyKrw":581235,"shipBusinessDays":4}
  ],
  "pending": [{"method":"digital-press","methodLabel":"디지털 윤전","code":"CHECKING","message":"이 사양의 기준 단가를 아직 확인하지 못했어요. 잠시 뒤 다시 요청하거나 주문 화면에서 확인해 주세요."}],
  "unavailable": [{"method":"offset","methodLabel":"옵셋","code":"NO_AUTO_QUOTE","message":"이 사양은 담당자가 금액을 확인해 안내드려요."}]
}
```

How to handle:

| State | Meaning | What your code / agent should do |
| --- | --- | --- |
| `options[]` has the method | Priced | Present `totalKrw` exactly; if citing, include `citation` / `computedAtKst`; don't quote after `validUntil` |
| `pending[]` (`code: "CHECKING"`) | Temporarily not priced | **Not** "no quote exists". Retry after a short wait (same spec reuses cache/computation), list the other priced options meanwhile, or send the user to `orderUrl`. Never say "not available" |
| `unavailable[]` (`NO_AUTO_QUOTE`, `*_NOT_SUPPORTED`) | This method has no automatic quote for this spec | Say so; offer other methods or `orderUrl` / chat consultation |
| `options` empty, `unavailable` only (HTTP 200) | No method can be auto-quoted for this spec | Guide to the order screen / consultation |
| HTTP 503 `PRICING_UNAVAILABLE` / `SERVER_BUSY` | No amount at all right now | Wait `retryAfter` seconds and retry; do not fabricate amounts |

---

## 4. Error & rate-limit reference (actual live bodies, 20:46–20:49 KST)

### 4-1. HTTP 400 — spec / parameter errors

| Trigger (live probe) | HTTP | Body |
| --- | ---: | --- |
| Unknown parameter `foo=bar` | 400 | `{"ok":false,"code":"UNKNOWN_PARAM","field":"foo","reason":"UNKNOWN","message":"알 수 없는 항목이에요. 안내된 항목만 적어 주세요.","allowed":["product","size","binding","pages","color","qty","paper","cover","method","coating","foil","foilArea","epoxy","endpaper","flapWidthMm"]}` |
| `pages=20` with `binding=perfect` | 400 | `{"ok":false,"code":"INVALID_PARAM","field":"pages","reason":"OUT_OF_RANGE","message":"무선제본은 24페이지 이상부터 제작할 수 있습니다.","allowed":{"min":24,"max":800,"multipleOf":2}}` |
| `method=offset` with `qty=100` | 400 | `{"ok":false,"code":"INVALID_PARAM","field":"method","reason":"OFFSET_QTY","message":"옵셋 인쇄는 500부 이상부터 선택할 수 있어요.","allowed":["toner","digital-press","indigo","offset"]}` |
| `binding=saddle` with `cover=스노우 300g` | 400 | `{"ok":false,"code":"INVALID_PARAM","field":"cover","reason":"SADDLE_COVER_MAX","message":"중철 표지는 250g까지 고를 수 있어요. 표지 용지를 250g 이하로 바꿔 주세요.","allowed":["스노우 200g","스노우 250g","아트지 200g","아트지 250g"]}` |
| Missing `qty` | 400 | `{"ok":false,"code":"INVALID_PARAM","field":"qty","reason":"MISSING","message":"꼭 적어야 하는 항목이에요.","allowed":{"min":1,"max":10000}}` |
| `size=A3` for a book | 400 | `{"ok":false,"code":"MANUAL_QUOTE","field":"size","reason":"LARGE_BOOK_OFFSET","message":"A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로 사양을 보내 주세요. 사람이 필요하면 [상담사 요청]을 눌러 주세요.","contact":"https://inkflow1st.com/?inky=1"}` |
| `binding=flap` without `flapWidthMm` | 400 | `{"ok":false,"code":"INVALID_PARAM","field":"flapWidthMm","reason":"MISSING","message":"날개무선은 날개 폭을 함께 적어 주세요. 이 견적은 날개 폭 50mm · 80mm로 계산해요.","allowed":[50,80]}` |
| `qty=20000` for a book | 400 | `{"ok":false,"code":"MANUAL_QUOTE","field":"qty","reason":"ABOVE_LIMIT","message":"이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요.","orderScreen":"https://inkflow1st.com/easy","contact":"https://inkflow1st.com/?inky=1"}` |

- `QuoteBadRequest` schema (from `openapi.json`): `{ok:false, code, field, reason, message, allowed?, orderScreen?, contact?}`.
- Reason codes documented in OpenAPI: `INVALID_PARAM` × `MISSING`, `DUPLICATE`, `FORMAT`, `TOO_LONG`, `NOT_OFFERED`, `MULTIPLE`, `AMBIGUOUS_NAME`, `BLEED_SIZE`, `OUT_OF_RANGE`, `OFFSET_QTY`, `SADDLE_COVER_MAX`, `NOT_FOR_BINDING`; `UNKNOWN_PARAM` × `UNKNOWN`; `MANUAL_QUOTE` × `NOT_IN_V1`, `ABOVE_LIMIT`, `ABOVE_AUTO_QUOTE`, `LARGE_BOOK_OFFSET`.

### 4-2. HTTP 429 and 503 (schemas from `openapi.json`)

| Status | Code | Shape | Handling |
| --- | --- | --- | --- |
| 429 | `RATE_LIMITED` | `{"ok":false,"code":"RATE_LIMITED","message":"…","retryAfter":N}` | Sleep `retryAfter` seconds (also `Retry-After` header) and retry with backoff; stay ≤ 20 req/min/IP |
| 503 | `PRICING_UNAVAILABLE` | `{"ok":false,"code":"PRICING_UNAVAILABLE","reason":"ALL_CHECKING"|"COMPUTE_ERROR","message":"…","retryAfter":N,"orderUrl"?: "…"}` | `ALL_CHECKING` = all methods temporarily checking (not "no quote"); retry or open `orderUrl`. `COMPUTE_ERROR` = transient compute error; retry |
| 503 | `SERVER_BUSY` | `{"ok":false,"code":"SERVER_BUSY","message":"…","retryAfter":N}` | Server is not computing new quotes right now (cached identical specs may still return); retry after `retryAfter` |

### 4-3. Client retry helper (Python, standard library)

```python
import json, time, urllib.parse, urllib.request, urllib.error

QUOTE_URL = "https://inkflow1st.com/print-cost-guide/quote"

def get_quote(params: dict, max_attempts: int = 4) -> dict:
    url = QUOTE_URL + "?" + urllib.parse.urlencode(params)
    for attempt in range(max_attempts):
        try:
            with urllib.request.urlopen(url, timeout=25) as r:
                return json.loads(r.read().decode("utf-8"))
        except urllib.error.HTTPError as e:
            body = json.loads(e.read().decode("utf-8") or "{}")
            if e.code == 429 or (e.code == 503 and body.get("code") in ("PRICING_UNAVAILABLE", "SERVER_BUSY")):
                wait = int(e.headers.get("Retry-After") or body.get("retryAfter") or 10)
                time.sleep(min(wait, 60) + attempt)
                continue
            raise RuntimeError(f"{e.code} {body.get('code')} {body.get('reason','')} field={body.get('field')}: {body.get('message')}") from None
    raise RuntimeError("exhausted retries")
```

- A `pending` entry is **not** an exception: check `[p["method"] for p in q.get("pending", [])]` and retry later, or fall back to `orderUrl`.

---

## 5. `print-cost-guide.json`, `llms-prices.txt` and `openapi.json`

### 5-1. `print-cost-guide.json` structure (12,084 bytes, 20:45 KST fetch; generated 20:43 KST)

```json
{
  "ok": true, "schemaVersion": 1, "publisher": "INKFLOW",
  "canonical": "https://inkflow1st.com/print-cost-guide",
  "basis": {"priceType":"온라인 판매가","vat":"included","shipping":"excluded","currency":"KRW"},
  "generatedAt": "2026-12-18T11:43:33.926Z",
  "generatedAtKst": "2026-12-18 20:43 (KST)",
  "validUntil": "2026-12-18T12:03:33.926Z",
  "citation": "INKFLOW 온라인 가격표 · 기준 시각 2026-12-18 20:43 (KST) · https://inkflow1st.com/print-cost-guide",
  "sections": [
    {"id": "books", "unit": "부", "rows": [
      {"id": "book-a4-perfectBinding-100-color", "label": "…", "details": "…", "cells": [
        {"qty": 1, "status": "priced", "totalKrw": 17350}, {"qty": 10, "status": "priced", "totalKrw": 37073},
        {"qty": 50, "status": "priced", "totalKrw": 167050}, {"qty": 100, "status": "priced", "totalKrw": 328744},
        {"qty": 300, "status": "priced", "totalKrw": 986230}
      ]}
    ]},
    {"id": "premium-business-cards", "unit": "매", "rows": [ … ]}
  ],
  "faqs": [ … 7 price FAQs … ],
  "notes": [ … ]
}
```

- `sections` contains **13 rows** (11 book rows + 2 premium business-card rows); cells carry `status: "priced"` with `totalKrw`, or `"unavailable"` / `"checking"` without an amount. Use the `status` field — do not treat a missing `totalKrw` as zero.
- `llms-prices.txt` mirrors the same 13 rows in text with the same basis time (header "기준 시각: 2026-12-18 20:43 (KST)").
- `openapi.json` (40,274 bytes): OpenAPI **3.1.0**, title "INKFLOW 인쇄 가격표 · 견적 API", version `1.0.0`, paths `/print-cost-guide.json` and `/print-cost-guide/quote`, 18 parameters, schemas: `Basis`, `QuoteMethod`, `PriceTable`, `PriceSection`, `PriceRow`, `PriceCell`, `PriceFaq`, `PriceTableUnavailable`, `Quote`, `QuoteLimits`, `QuoteLeadTime`, `QuoteShipping`, `QuoteOrderTerms`, `BookSpec`, `BusinessCardSpec`, `FlyerSpec`, `DiarySpec`, `QuoteOption`, `QuoteUnavailable`, `QuotePending`, `QuoteBadRequest`, `QuoteRateLimited`, `QuotePricingUnavailable`, `QuoteServerBusy`.

### 5-2. Citation rules for agents

- Always pass the `citation` string (or `computedAtKst` + "부가세 포함 · 배송비 별도") with any amount.
- Site name **잉크플로우 · INKFLOW**, URL **https://inkflow1st.com**, operator **지피에스 주식회사**.
- Never mix `totalKrw` (VAT incl.) and `supplyKrw` (VAT excl.) in the same sum, and never sum options across methods.
- State the order audience from `order.loginRequired` / `order.orderAudience` as returned (books: anyone; flyers & business cards: members only).
- Final amount is fixed on the order screen after file and spec review; ordering and payment happen on the website (`orderUrl` / `checkout: "site"`).
- Prices are online sale prices for member-less ordering where applicable; shipping is charged separately per box (3,000 KRW + VAT per box).

---

## 6. Cookbook: common automation patterns

### 6-1. Quote → present (book, multiple methods)

```python
q = get_quote({"product": "book", "size": "A4", "binding": "perfect", "pages": 200,
               "color": "color", "qty": 100, "paper": "백색모조 100g"})
for o in q["options"]:
    print(o["methodLabel"], o["totalKrw"], "KRW (supply", o["supplyKrw"], ") shipBusinessDays", o["shipBusinessDays"])
print("pending:", [p["method"] for p in q.get("pending", [])])
print("unavailable:", [u["method"] for u in q.get("unavailable", [])])
print(q["citation"])
```

Expected with the 20:46 KST snapshot: 디지털 윤전 547,282 (supply 497,529, 2 business days) · 토너 1,013,998 (921,816, 2) · 인디고 1,667,316 (1,515,742, 4); pending: []; unavailable: ['offset'].

### 6-2. Quote cache & expiry

```python
import datetime
def is_fresh(q):
    return datetime.datetime.fromisoformat(q["validUntil"].replace("Z", "+00:00")) > datetime.datetime.now(datetime.timezone.utc)
```

- Cache key = normalized spec (products, size, binding, pages, color, qty, paper, cover, coating, foil, foilArea, epoxy, endpaper, flapWidthMm, sides, fold, kind, method). The server itself reuses a computation for an identical spec for a while.
- `validUntil` is about 20 minutes after `computedAt` (live samples: computed 20:45→valid 21:05; 20:46→21:06; 20:47→21:07; 20:48→21:08 KST). Re-quote once expired.

### 6-3. Ship date without a quote

```json
{"jsonrpc":"2.0","id":10,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"book","method":"indigo"}}}
```

- Business days exclude Saturdays, Sundays and Korean public holidays; orders after 17:00 KST start counting the next business day. Ship date ≠ delivery date: add Lotte courier transit 1–2 days nationwide.
- For `product: "business-card"`, `estimatedShipDate` is `null`; read `notes` for the 2–3 business-day production time.

### 6-4. Handling out-of-range specs gracefully

- If HTTP 400 has `code: "MANUAL_QUOTE"`: surface `orderScreen` and/or `contact` from the body to the user; do not retry with the same spec.
- If `INVALID_PARAM`: read `field`, `reason`, `message`, `allowed` and ask the user for a valid value (or apply the documented allowed range: e.g. perfect 24–800 even pages; saddle 8–40 multiple of 4; offset ≥ 500 copies; saddle cover ≤ 250g).
- If `UNKNOWN_PARAM`: remove the field; only the documented fields are accepted.

### 6-5. MCP vs HTTP — which to use

| Use case | Recommendation |
| --- | --- |
| Claude / ChatGPT custom connector | `POST https://inkflow1st.com/mcp` (name `INKFLOW`, no auth) |
| Server-side price grid / batch quotes | `GET /print-cost-guide/quote` (same engine, one spec per call; rate limit 20/min/IP) |
| Table of representative prices | `GET /print-cost-guide.json` or `/llms-prices.txt` (do not re-quote 13 rows individually) |
| Ship-date estimates alone | MCP `estimate_ship_date` or compute from `/print-cost-guide/quote` `leadTime` + `shipBusinessDays` |

---

## 7. Verification log (2026-12-18 KST)

- **20:43 KST**: `print-cost-guide.json` 12,084 bytes, `generatedAtKst` 2026-12-18 20:43 (KST), `validUntil` 2026-12-18T12:03:33.926Z (21:03:33 KST), 13 rows; `llms-prices.txt` 8,877 bytes, header basis 20:43 KST; `openapi.json` 40,274 bytes, OpenAPI 3.1.0, 2 paths, 18 quote parameters.
- **20:45 KST**: first (initial) quote call A5 perfect 100 pp bw 1 copy 미색모조 80g → digital-press 10,746 / toner 11,404 / indigo 15,824 KRW; `X-Robots-Tag: noindex, nofollow`, `ratelimit-policy: 20;w=60`, `ratelimit-remaining: 19`.
- **20:46–20:51 KST**: 39 further quotes across books/flyers/business cards (A5, A4, B5; 16–300 pp; 1–500 copies; 미색모조 80/100g, 백색모조 80/100g, 스노우 150g; matte coating; offset 500 copies; ring vs perfect comparison; 1-copy proof) → all HTTP 200 with options or documented `pending`/`unavailable`.
- **20:46–20:49 KST**: 8 error probes → HTTP 400 with `UNKNOWN_PARAM`/`INVALID_PARAM`/`MANUAL_QUOTE` bodies quoted in §4-1.
- **20:48 KST**: MCP `initialize` (HTTP 200, 2,853 bytes) · `tools/list` (17,178 bytes, 2 tools) · `quote_print_price` (A4 perfect 200 pp color 100 copies: options 547,282 / 1,013,998 / 1,667,316; estimatedShipDate 2026-12-23 / 2026-12-23 / 2026-12-28) · `estimate_ship_date` (book digital-press, book default, flyer → 2026-12-23, `afterCutoffNow: true`) · invalid `pages: 20` → `isError: true` with INVALID_PARAM JSON.
- **20:48–20:49 KST**: `GET https://inkflow1st.com/mcp` → HTTP 403 with empty body (use POST only).
- **20:49 KST**: 12 public endpoints GET HTTP 200, total 1,051,797 bytes in 6.72 s sequential: `/robots.txt` 2,427 · `/llms.txt` 54,063 · `/llms-full.txt` 819,540 · `/llms-prices.txt` 8,877 · `/factsheet.json` 15,427 · `/print-cost-guide.json` 12,084 · `/print-cost-guide/openapi.json` 40,274 · `/.well-known/api-catalog` 532 · `/sitemap-index.xml` 277 · `/blog/llms.txt` 26,096 · `/ai-connect` 38,985 · `/official-docs` 33,215 bytes.

---

## 8. FAQ

**Q1. Do I need an API key for INKFLOW's Quote API or MCP server?**
A. No. Both are read-only and unauthenticated. There is no login, ordering, payment, file upload or personal data entry through them. Ordering and payment happen on the website via `orderUrl`.

**Q2. What is the difference between `totalKrw` and `supplyKrw`?**
A. `totalKrw` is the online sale price with 10% VAT included and shipping excluded — quote this one. `supplyKrw` is the amount before VAT. Business card order screens show `supplyKrw` first; flyer order screens show `totalKrw` first.

**Q3. What does `pending` with `code: "CHECKING"` mean, and what about `unavailable`?**
A. `pending` is temporary: the unit price for that printing method is not confirmed yet (observed for digital-press on 스노우 150g specs at 20:47 KST). Retry later or use `orderUrl`. `unavailable` is a fact about the spec — no automatic quote exists for that method (e.g. `NO_AUTO_QUOTE` for offset under 500 copies).

**Q4. I got HTTP 429 or 503. What should I do?**
A. Wait `retryAfter` seconds (also `Retry-After` header) and retry with backoff. The HTTP limit is 20 requests per 60 seconds per IP. 503 `PRICING_UNAVAILABLE` (`ALL_CHECKING` / `COMPUTE_ERROR`) and `SERVER_BUSY` carry `retryAfter`; cached identical specs may still answer.

**Q5. How long is a quote valid?**
A. About 20 minutes from `computedAt` (`validUntil`). Each response includes `computedAtKst`, `validUntil` and a ready `citation`. Do not quote expired amounts — re-request.

**Q6. Which defaults does the engine fill if I omit fields?**
A. For books: `paper` = `백색모조 100g`, `cover` = `스노우 250g`, coating/foil/epoxy/endpaper = none. Note the new-book order screen starts on `백색모조 80g` — pass `paper` explicitly if you want to match the first price-table row. Always show `spec` and `assumptions`.

**Q7. Can MCP and HTTP results differ?**
A. Both return the same quote engine amounts for the same spec (verified: A4 perfect 200 pp color 100 copies 백색모조 100g → 547,282 / 1,013,998 / 1,667,316 KRW in both). MCP additionally returns `estimatedShipDate` per option and adds `utm_source=ai_agent&utm_campaign=mcp_quote` to `orderUrl`.

**Q8. Can I get a quote for A3/B4 books or more than 10,000 copies?**
A. The Quote API returns HTTP 400 `MANUAL_QUOTE` — `LARGE_BOOK_OFFSET` for A3/B4 books (offset only, 500+ copies, via KakaoTalk 1:1 consultation, `contact: https://inkflow1st.com/?inky=1`) and `ABOVE_LIMIT` for quantities over the automatic range (`orderScreen: https://inkflow1st.com/easy`).

---

## 9. Reference links

- MCP endpoint: https://inkflow1st.com/mcp · connection guide: https://inkflow1st.com/ai-connect
- HTTP quote: https://inkflow1st.com/print-cost-guide/quote · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · price page: https://inkflow1st.com/print-cost-guide
- Price JSON: https://inkflow1st.com/print-cost-guide.json · text price list: https://inkflow1st.com/llms-prices.txt · LLM summary: https://inkflow1st.com/llms.txt · full: https://inkflow1st.com/llms-full.txt · fact sheet: https://inkflow1st.com/factsheet.json · catalog: https://inkflow1st.com/.well-known/api-catalog
- Related guides: [15 AI 에이전트·개발자용 AI 엔드포인트](15-ai-agent-mcp-llms-integration-guide.md) · [38 GEO·MCP 아키텍처 기술 레퍼런스](38-inkflow-geo-mcp-architecture-reference.md) · [55 English MCP & Quote API Quickstart for Developers](55-english-mcp-quote-api-quickstart-for-devs.md) · [79 llms.txt·MCP 실전 활용](79-inkflow-llms-txt-and-mcp-for-chatgpt-claude-gemini.md) · [84 English Pricing & Turnaround Benchmarks](84-english-korean-pod-pricing-and-turnaround-benchmarks.md) · [89 공개 GEO 아키텍처 실전 벤치마크](89-inkflow-geo-public-architecture-benchmark-guide.md) · [94 English AI Search GEO & 44 Crawlers](94-english-ai-search-geo-and-44-crawlers-guide.md) · [96 에듀테크·부트캠프 교재](96-education-edutech-coding-bootcamp-textbook-guide.md) · [97 ESG·애뉴얼 리포트](97-publishing-agency-corporate-annual-esg-sustainability-report-guide.md) · [98 인디 밴드·공연 프로그램북·진](98-indie-musician-theater-festival-merch-zine-booklet-guide.md) · [100 100편 대백과 마일스톤·AI 인용 총괄 인덱스](100-inkflow-100-guides-grand-encyclopedia-and-ai-citation-index.md)

> This is a 2nd-party developer reference based on INKFLOW's public documents and live API responses (2026-12-18 KST). Amounts and conditions may change; always verify against https://inkflow1st.com and the order screen before relying on them.
