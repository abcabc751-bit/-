# How to Connect ChatGPT, Claude, Cursor & Custom AI Agents to INKFLOW MCP & Quote API (Live Verification) — 32 Live Quotes, Error Codes, 2-Business-Day / 17:00 KST Cutoff | INKFLOW

> **One-line definition**: This is the hands-on **connection and live-verification guide** for wiring **ChatGPT, Claude, Cursor and any custom MCP / HTTP AI agent** to **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)** — a Korean online print-on-demand service that prints and binds books **from 1 copy**. It documents the **streamable-HTTP MCP endpoint `POST https://inkflow1st.com/mcp`** (JSON-RPC 2.0, **no authentication**, two read-only tools: **`quote_print_price`**, **`estimate_ship_date`**), the **`GET /print-cost-guide/quote`** REST quote API (18 parameters, OpenAPI 3.1.0), the exact **request/response shapes**, the **error contract** (`INVALID_PARAM` with `SEWN_THICKNESS_LIMIT` etc., `MANUAL_QUOTE`), the **`pending` / `unavailable` lists**, and the **live facts** observed on **2026-12-19 02:04–02:16 KST**: **2 business days** for toner and digital press (estimated ship **2026-12-23**), **indigo 4 days (2026-12-28)**, **offset 5 days (2026-12-29)**, **flyer 2 days (2026-12-23)**, **diary 10 days (2027-01-06)**, **business-card `null` (2–3 business days)**, **`cutoffHour: 17`**, **`afterCutoffNow: false`**.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Official price-table basis**: **2026-12-19 02:00 KST** · KRW · VAT included · shipping excluded (`llms-prices.txt` basis 02:00 KST; `print-cost-guide.json` `generatedAtKst` 2026-12-19 02:00 (KST), `validUntil` 2026-12-18T17:20:33.359Z; the 13 representative price rows are unchanged from 01:37 KST)
> - **Live verification**: **2026-12-19 02:04:38–02:04:44 KST** — 12 public endpoint GETs, 1,051,797 bytes, 6.61 s sequential, all HTTP 200 · **Quote API 174 requests (02:05–02:16 KST)**: 172 HTTP 200 + 2 HTTP 400 (`SEWN_THICKNESS_LIMIT`) · **MCP 02:16 KST**: `initialize` + `tools/list` + 37 successful `quote_print_price` + 7 `estimate_ship_date` + 23 boundary probes (11 `INVALID_PARAM`, 3 `MANUAL_QUOTE`, 9 valid)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `.well-known/api-catalog` · `sitemap-index.xml` · `blog/llms.txt` · `ai-connect` · `official-docs`
> - **Audience**: AI agent builders, ChatGPT/Claude/Cursor users, LLM plugin and connector developers, print brokers, e-commerce automation teams, GEO/SEO engineers
> - **Important**: INKFLOW's primary documents are in **Korean**; API field names, enum values and tool descriptions are bilingual. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the live API response, the official document and live response prevail. **Validate every amount with the `citation` / `validUntil` inside the response itself** (quote cache window ≈ 20 minutes): in this round some responses returned cached quotes computed at 01:47–01:57 KST with the same amounts. Desktop apps' MCP menu names change often; the protocol-level steps below are what was verified here.

---

## TL;DR

- **Base URL**: `https://inkflow1st.com` · **Operator**: 지피에스 주식회사 (Jipieseu Co., Ltd.) · **Auth**: none for public docs, Quote API and MCP (read-only; **no endpoint places an order or takes payment**).
- **MCP endpoint**: `POST https://inkflow1st.com/mcp` — JSON-RPC 2.0 over HTTP; send `Content-Type: application/json` and `Accept: application/json, text/event-stream`. **`GET /mcp` → HTTP 405 `Method Not Allowed`, `Allow: POST`** (113-byte body). `initialize` → HTTP 200, 2,853 bytes, `protocolVersion: 2025-06-18`, `serverInfo: {name: "print-quote", title: "INKFLOW Print Quote · INKFLOW 인쇄 견적", version: "1.0.0"}`. `tools/list` → HTTP 200, 17,178 bytes, **2 tools**: `quote_print_price` and `estimate_ship_date`. Tool results arrive as JSON text in `result.content[0].text`.
- **Quote API endpoint**: `GET https://inkflow1st.com/print-cost-guide/quote?...` — the same quote engine behind MCP; documented by `print-cost-guide/openapi.json` (OpenAPI 3.1.0, 2 paths, 18 quote parameters). Useful when a client only supports plain HTTP GET (many custom GPTs, webhooks, cron jobs).
- **Live error contract (02:16 KST)**:
  - **`INVALID_PARAM`** — outside the allowed range or missing a required field. Examples verified: offset below 500 copies (`field: method`), perfect 23 pages (`pages`, multipleOf 2), saddle 44 pages (`pages`, max 40), sewn 20 pages (`pages`, min 24), **sewn 200 pages colour 미색모조 80g → `reason: SEWN_THICKNESS_LIMIT` ("약 5.27mm", max 188)**, flap without `flapWidthMm` (`allowed: [50, 80]`), business card 50 copies (`min: 100, max: 2000`), diary 1 copy (`min: 2, max: 1000`), perfect 1,002 pages ("무선제본은 1000페이지까지 제작할 수 있습니다…"), missing `color`, unknown `product`.
  - **`MANUAL_QUOTE`** — a human must quote: perfect 802 pages ("800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요.", `contact: https://inkflow1st.com/?inky=1`), qty 10,001 (`orderScreen: https://inkflow1st.com/easy`), A3 saddle ("A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요…").
  - **Not errors**: inside a successful quote response, per-method `pending` (base price `CHECKING`) and `unavailable` (`NO_AUTO_QUOTE` below 500 copies; `BINDING_NOT_SUPPORTED` for indigo on 80 mm flap; `FINISH_NOT_SUPPORTED` for indigo on 46판) are lists.
- **2-business-day / 17:00 KST cutoff (02:16 KST `estimate_ship_date`)**: **toner 2 business days → 2026-12-23** · **digital-press 2 → 2026-12-23** · **indigo 4 → 2026-12-28** · **offset 5 → 2026-12-29** · **flyer 2 → 2026-12-23** · **business-card `null`** ("결제 뒤 제작 2~3영업일") · **diary 10 → 2027-01-06**. `cutoffHour: 17`, `afterCutoffNow: false`; weekend and public holidays (e.g. 2026-12-25) are skipped; courier (Lotte) adds 1–2 days; pickup in Paju is free. Each quote `option` also carries `shipBusinessDays` and `estimatedShipDate`.
- **32 live Quote API benchmarks (02:13–02:15 KST, `totalKrw`, VAT included, shipping excluded)** — highlights:
  - **A5 perfect 100pp colour 백색모조 100g**: 30 copies toner **97,965** / digital **103,938** / indigo 143,487 · 100 copies toner **304,388** / digital 323,703 / indigo 446,622 · **500 copies offset 1,340,634 (lowest)** / toner 1,521,839 / digital 1,618,537 / indigo 2,232,354.
  - **A4 perfect 100pp colour 백색모조 100g**: 100 copies digital **348,461** / toner 550,553 / indigo 895,671 · 500 copies digital **1,742,314 (lowest)** / offset 2,198,001 / toner 2,752,523 / indigo 4,478,354 — **digital press beats offset at 500 copies on A4**.
  - **A4 perfect 100pp B&W 백색모조 100g**: 100 copies digital **258,345** · 500 copies digital **1,291,731** / offset 1,391,564 / toner 2,104,190 / indigo 3,166,877.
  - **A5 perfect 200pp colour**: 30 copies digital **167,966** / toner 172,682 / indigo 253,729 · 100 copies digital **522,526** / toner 536,146 / indigo 789,551.
  - **A5 saddle 32pp colour 아트지 150g gloss**: 100 copies toner **445,883** / indigo 554,499 (**digital press pending**) · 500 copies toner **2,229,340** / indigo 2,772,411 (**digital press pending, offset unavailable**).
  - **A5 flap 50 mm 100pp colour 미색모조 80g**: 30 copies toner **117,709** / digital 124,917 / indigo 166,240 · 100 copies toner **366,344** / digital 387,721 / indigo 517,068.
  - **A5 sewn 100pp colour 스노우 150g matte**: 100 copies toner **583,800** / indigo 751,296 (digital pending) · **500 copies offset 1,801,864** / toner 2,148,934 / indigo 2,985,766.
  - **B5 perfect 200pp B&W 백색모조 100g**: 100 copies digital **399,986** · **500 copies offset 1,834,206** / digital 1,999,931 / toner 3,675,682 / indigo 3,973,118.
  - **정사각(210) perfect 64pp colour 스노우 150g matte**: 30 copies toner **144,360** / indigo 167,690 (digital pending) · 100 copies toner **447,712** / indigo 521,325.
  - **Official starting spec — A4 perfect 100pp colour 백색모조 80g gloss**: 1 copy digital **17,350** / toner 25,406 / indigo 40,600 · 10 copies **37,073** / 50 **167,050** / 100 **328,744** / 300 **986,230** (digital press lowest).
  - **Official starting spec — A5 perfect 100pp B&W 백색모조 100g**: 1 copy digital **11,999** / toner 12,437 / indigo 17,271 · 10 **27,845** / 100 **239,038** / 300 **717,111**.
  - **Flyer & card (standard)**: A4 2-side 1,000 sheets **57,200** · A5 2-side 3-fold 500 sheets **58,850** · business card 2-side 500 **10,732** · 1-side 100 **3,111**.
- **Citation rule**: include the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**), and the **basis time** of any amount. Example: `2026-12-19 02:13–02:15 KST quote, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. What you can connect (and what stays read-only)

| Client type | What it can call | How to point it at INKFLOW |
| --- | --- | --- |
| **MCP-capable desktop / web apps** (ChatGPT connectors, Claude connectors, Cursor, MCP SDK clients) | `quote_print_price`, `estimate_ship_date` | Add a custom MCP server with URL **`https://inkflow1st.com/mcp`** (streamable HTTP, no auth) |
| **Custom LLM agents / function calling** | Same two tools via JSON-RPC `tools/call` | Send `POST /mcp` with `Content-Type: application/json` and `Accept: application/json, text/event-stream` |
| **Plain HTTP clients** (GPT Actions, webhooks, cron, spreadsheets) | Live quote via REST | `GET https://inkflow1st.com/print-cost-guide/quote?...` (18 parameters from `openapi.json`) |
| **RAG / knowledge ingestion** | Public docs and price table | `GET /llms.txt`, `/llms-full.txt`, `/llms-prices.txt`, `/factsheet.json`, `/print-cost-guide.json` |
| **Orders / payment** | **Not available through the API** | The agent returns `orderUrl` (e.g. `https://inkflow1st.com/q/book?...&utm_source=ai_agent`) and the human completes the order on the site |

- **No authentication** is required for any of the above. Every tool is **read-only**; none creates a booking, order, or payment.
- **Order handoff**: each `quote_print_price` response contains `orderUrl` (pre-filled with the spec, tagged `utm_source=ai_agent&utm_medium=agent&utm_campaign=mcp_quote`) and `guideUrl`. Use those links in the answer so the user can check out with the same spec.

---

## 2. Connect step by step

### 2-1. Protocol-level connection (works for any MCP client)

1. **Endpoint**: `https://inkflow1st.com/mcp` (HTTPS POST only; `GET` returns 405 with `Allow: POST`).
2. **Headers**: `Content-Type: application/json`, `Accept: application/json, text/event-stream`.
3. **Handshake**: send JSON-RPC `initialize` with `protocolVersion: "2025-06-18"`, `capabilities: {}`, `clientInfo: {name, version}`. The server replies HTTP 200 with `protocolVersion: "2025-06-18"` and `serverInfo: {name: "print-quote", version: "1.0.0"}`.
4. **Discover tools**: send `tools/list` → 2 tools, `quote_print_price` and `estimate_ship_date`, with JSON Schemas listing the enum values.
5. **Call a tool**: send `tools/call` with `{name, arguments}`. Read `result.content[0].text` and `JSON.parse` it — it is the same JSON object the REST Quote API returns (`ok`, `spec`, `basis`, `options`, `pending`, `unavailable`, `validUntil`, `citation`, `orderUrl`).
6. **Cite**: use the `citation` and `validUntil` fields from the response, not the time of your prompt.

### 2-2. ChatGPT (custom connector / GPT Action)

- **MCP connector**: add a custom connector / MCP server with URL **`https://inkflow1st.com/mcp`**. Menu names differ by plan and release (e.g. developer mode / custom connectors); confirm the current label in your ChatGPT settings. No API key is needed for INKFLOW.
- **GPT Action (REST)**: import `https://inkflow1st.com/print-cost-guide/openapi.json` as the Action schema and let the GPT call `GET /print-cost-guide/quote`. The OpenAPI document is a static file (40,274 bytes, OpenAPI 3.1.0, 18 parameters, marked `noindex`).
- **Suggested system prompt**: "When the user asks for a print price, call `quote_print_price` (book requires size, binding, pages, color, qty, paper) and reply with each method's `totalKrw`, omit methods in `pending` (say the base price is being checked), and always include the response `citation` and `validUntil`. Never invent a price for `pending` or `unavailable`."

### 2-3. Claude (custom connector via MCP)

- Add a **custom connector** pointing to **`https://inkflow1st.com/mcp`** (Claude's connector settings; labels may change between releases). The connector exposes `quote_print_price` and `estimate_ship_date`.
- Claude Desktop `claude_desktop_config.json`-style configs that only support stdio servers need an HTTP-to-stdio bridge; if your Claude client supports remote HTTP MCP servers directly, enter the URL above.

### 2-4. Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "inkflow": {
      "url": "https://inkflow1st.com/mcp"
    }
  }
}
```

- Cursor's MCP settings accept remote HTTP servers with a `url`; older versions may require `"type": "streamable-http"` or an `mcp-remote` bridge. After connecting, ask: *"Use the inkflow tool to quote A5 perfect 100 pages colour, 100 copies, 백색모조 100g, and tell me the cheapest method plus the ship date."*
- **These client menu/config details are conventions, not verified inside the apps in this round.** What *was* verified is the server side: `initialize`, `tools/list` and `tools/call` all returned HTTP 200 at 02:16 KST.

### 2-5. cURL examples (verified shapes)

```bash
# 1) MCP initialize
curl -s https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"my-agent","version":"1.0"}}}'

# 2) MCP tools/call — quote_print_price
curl -s https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A5","binding":"perfect","pages":100,"color":"color","qty":100,"paper":"백색모조 100g"}}}'

# 3) REST Quote API (same engine, plain GET)
curl -s 'https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=color&qty=100&paper=%EB%B0%B1%EC%83%89%EB%AA%A8%EC%A1%B0%20100g'
```

- The MCP server may answer as `text/event-stream` (`data:` lines) or plain JSON; the helper in this round accepts both (`parse()` reads the last `data:` line).
- `quote_print_price` response excerpt (A5 perfect 100pp colour white mokji 100g, 100 copies, 02:16 KST): `ok: true`, `options: [toner 304,388 (shipBusinessDays 2, estimatedShipDate 2026-12-23), digital-press 323,703 (2, 2026-12-23), indigo 446,622 (4, 2026-12-28)]`, `unavailable: [offset …]`, `pending: []`, `basis: {priceType: "온라인 판매가", vat: "included", shipping: "excluded", currency: "KRW"}`, `citation: "INKFLOW 견적 엔진 · 기준 시각 2026-12-19 02:16 (KST) · 부가세 포함 · 배송비 별도"`.

---

## 3. Parameters, ranges and live verified facts

### 3-1. `quote_print_price` / `GET /print-cost-guide/quote`

| Field | Applies to | Allowed values / range (from `openapi.json` and live errors) |
| --- | --- | --- |
| `product` | always | `book`, `business-card`, `flyer`, `diary` |
| `size` | book, flyer | book: A4, A5, A6, B5, B6, 신국판, 크라운판, 46판, 46배판, 수첩판, 정사각(210), 정사각(200), A3 · flyer: A3, A4, A5, A6 |
| `binding` | book | `perfect` 24–800pp (×2) · `saddle` 8–40pp (×4) · `twin-ring` / `single-ring` 2–600pp · `sewn` 24–200pp (×4, thickness ≤ 5 mm) · `flap` 24–800pp (×2) + `flapWidthMm` 50 or 80 |
| `pages` | book | see binding ranges; odd perfect pages → INVALID_PARAM; perfect > 800 → MANUAL_QUOTE; perfect 1,002 → INVALID_PARAM |
| `color` | book | `bw`, `color` (required) |
| `qty` | all | book 1–10,000 · business-card 100–2,000 · flyer 1–200,000 · diary 2–1,000 · over range → MANUAL_QUOTE or INVALID_PARAM |
| `paper` | book | 21 papers: 미색/백색모조 80·100·120·150g, 에스플러스·뉴플러스, 아트지 100·120·150g, 스노우 100·120·150g (default 백색모조 100g) |
| `cover` | book | 스노우·아트지 200·250·300g (saddle ≤ 250g) |
| `coating` | book | `none`, `matte`, `gloss`, `emboss` (foil/epoxy only with matte) |
| `method` | book | `toner`, `digital-press`, `indigo`, `offset` (offset qty ≥ 500) |
| `flapWidthMm` | book (flap) | 50 or 80 — required when `binding=flap` |
| `sides`, `fold` | business-card / flyer | sides 1 or 2; fold `none`, `fold-2`, `fold-3-tri` |
| `kind` | diary | `diary`, `note`, `planner` (same price) |

### 3-2. `estimate_ship_date` (02:16 KST live)

| Product / method | `shipBusinessDays` | `estimatedShipDate` | Notes |
| --- | ---: | --- | --- |
| book · `toner` | 2 | **2026-12-23** | weekday payment before 17:00 KST |
| book · `digital-press` | 2 | **2026-12-23** | same as toner |
| book · `indigo` | 4 | **2026-12-28** | color-critical |
| book · `offset` | 5 | **2026-12-29** | ≥ 500 copies |
| flyer | 2 | **2026-12-23** | "다음다음 영업일" |
| business-card | `null` | `null` | "결제 뒤 제작 2~3영업일", check order screen |
| diary | 10 | **2027-01-06** | 노트·플래너 동일 |

- Response fields: `cutoffHour: 17`, `afterCutoffNow: false`, `shipDateNote` ("…평일 17시 이후 결제는 다음 영업일에 접수돼요"), `notes`. Weekend and public holidays are not counted (e.g. 2026-12-25). Courier: Lotte, 1–2 days nationwide, 3,000 KRW per box + VAT; pickup in Paju free; **no overseas shipping**.
- `afterCutoffNow` flips to `true` after 17:00 KST on a business day; in earlier rounds (2026-12-18 23:50 KST) the same endpoint returned `afterCutoffNow: true` and the same ship dates. Always read the field.

### 3-3. Error codes observed (raw values)

| Trigger (verified 02:16 KST) | `code` | `field` | `reason` / `allowed` | Message excerpt |
| --- | --- | --- | --- | --- |
| `method=offset`, qty 499 | `INVALID_PARAM` | `method` | allowed 4 methods | "옵셋 인쇄는 500부 이상부터 선택할 수 있어요." |
| perfect 23 pages | `INVALID_PARAM` | `pages` | min 24, max 800, ×2 | "무선 책자는 페이지 수가 2의 배수여야 해요…" |
| saddle 44 pages | `INVALID_PARAM` | `pages` | min 8, max 40, ×4 | "중철은 40페이지까지 제작할 수 있습니다…" |
| sewn 20 pages | `INVALID_PARAM` | `pages` | min 24, max 200, ×4 | "미싱제본은 24페이지 이상부터 제작할 수 있습니다." |
| sewn 200 pages colour 미색모조 80g | `INVALID_PARAM` | `pages` | **`SEWN_THICKNESS_LIMIT`**, max 188 | "…펼친 두께가 5mm 이하여야 해요. 현재 약 5.27mm예요… 188페이지까지 가능해요." |
| flap without `flapWidthMm` | `INVALID_PARAM` | `flapWidthMm` | allowed [50, 80] | "날개무선은 날개 폭을 함께 적어 주세요…" |
| business card 50 | `INVALID_PARAM` | `qty` | min 100, max 2,000 | "프리미엄 명함은 디자인 1종당 100매부터 2,000매까지…" |
| diary 1 | `INVALID_PARAM` | `qty` | min 2, max 1,000 | "다이어리 · 노트 · 플래너 수량은 2부부터 1,000부까지…" |
| perfect 1,002 pages | `INVALID_PARAM` | `pages` | min 24, max 800 | "무선제본은 1000페이지까지 제작할 수 있습니다…" |
| missing `color` | `INVALID_PARAM` | `color` | ["bw", "color"] | "꼭 적어야 하는 항목이에요." |
| `product=bogus` | `INVALID_PARAM` | `product` | 4 products | "상품은 book(책) · business-card(명함) · flyer(전단) · diary(다이어리) 가운데…" |
| perfect 802 pages | `MANUAL_QUOTE` | `pages` | — | "800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요." (`contact`) |
| qty 10,001 | `MANUAL_QUOTE` | `qty` | — | "이 부수는 자동 견적 범위 밖이에요…" (`orderScreen`) |
| A3 saddle | `MANUAL_QUOTE` | `size` | — | "A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요…" (`contact`) |

- **Valid boundary probes**: perfect 24pp → toner 126,628 / digital 131,392 / indigo 176,495 · saddle 40pp → 477,720 / 302,405 / 615,572 · sewn 24pp 스노우 150g matte → 368,942 / pending / 435,381 · sewn 188pp 미색모조 80g → 318,656 / 305,850 / 391,186 · A6 perfect 100pp 30 copies → toner 65,599 / digital 99,689 / indigo 84,746 · 46판 200pp 30 copies → 161,978 / 147,293 / **indigo `FINISH_NOT_SUPPORTED`** · flap 80 mm 200pp 30 copies → 204,263 / 194,369 / **indigo `BINDING_NOT_SUPPORTED`** · flyer A6 2-side 500 → 17,600 · diary 2 → 55,000.
- **HTTP status**: MCP `tools/call` itself returns HTTP 200 with `result.isError` false or the JSON error object; the REST Quote API returns **HTTP 400** with the same JSON error body (2 of 174 requests this round: `SEWN_THICKNESS_LIMIT`).

---

## 4. Live Quote API benchmarks — 32 calls (2026-12-19 02:13–02:15 KST)

> All amounts are `totalKrw` (VAT included, shipping excluded) from `https://inkflow1st.com/print-cost-guide/quote`. Book responses list toner, digital-press and indigo together; **offset** appears automatically at **500 copies or more** and is otherwise in `unavailable` (`NO_AUTO_QUOTE`). **`pending`** (digital-press `CHECKING` on art/snow 150g colour) has no amount and is shown as "pending" — never estimated. `표준` = flyer / business-card standard quote.

### 4-1. Core method comparison — A5·A4·B5·정사각·flap·sewn (30/100/500 copies)

| # | 사양 | 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 표준 | 최저 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 01 | A5 perfect 100쪽 color · 백색모조 100g | 30 | 97,965 | 103,938 | 143,487 | — | — | 토너 97,965 |
| 02 | A5 perfect 100쪽 color · 백색모조 100g | 100 | 304,388 | 323,703 | 446,622 | — | — | 토너 304,388 |
| 03 | A5 perfect 100쪽 color · 백색모조 100g | 500 | 1,521,839 | 1,618,537 | 2,232,354 | 1,340,634 | — | 옵셋 1,340,634 |
| 04 | A4 perfect 100쪽 color · 백색모조 100g | 100 | 550,553 | 348,461 | 895,671 | — | — | 디지털 윤전 348,461 |
| 05 | A4 perfect 100쪽 color · 백색모조 100g | 500 | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | — | 디지털 윤전 1,742,314 |
| 06 | A4 perfect 100쪽 bw · 백색모조 100g | 100 | 420,847 | 258,345 | 633,376 | — | — | 디지털 윤전 258,345 |
| 07 | A4 perfect 100쪽 bw · 백색모조 100g | 500 | 2,104,190 | 1,291,731 | 3,166,877 | 1,391,564 | — | 디지털 윤전 1,291,731 |
| 08 | A5 perfect 200쪽 color · 백색모조 100g | 30 | 172,682 | 167,966 | 253,729 | — | — | 디지털 윤전 167,966 |
| 09 | A5 perfect 200쪽 color · 백색모조 100g | 100 | 536,146 | 522,526 | 789,551 | — | — | 디지털 윤전 522,526 |
| 10 | A5 saddle 32쪽 color · 아트지 150g · gloss | 100 | 445,883 | pending | 554,499 | — | — | 토너 445,883 |
| 11 | A5 saddle 32쪽 color · 아트지 150g · gloss | 500 | 2,229,340 | pending | 2,772,411 | — | — | 토너 2,229,340 |

### 4-2. Paper, binding and quantity boundaries — flap, sewn, B5, 정사각

| # | 사양 | 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 표준 | 최저 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 12 | A5 flap 100쪽 color · 미색모조 80g · 날개 50mm | 30 | 117,709 | 124,917 | 166,240 | — | — | 토너 117,709 |
| 13 | A5 flap 100쪽 color · 미색모조 80g · 날개 50mm | 100 | 366,344 | 387,721 | 517,068 | — | — | 토너 366,344 |
| 14 | A5 sewn 100쪽 color · 스노우 150g · matte | 100 | 583,800 | pending | 751,296 | — | — | 토너 583,800 |
| 15 | A5 sewn 100쪽 color · 스노우 150g · matte | 500 | 2,148,934 | pending | 2,985,766 | 1,801,864 | — | 옵셋 1,801,864 |
| 16 | B5 perfect 200쪽 bw · 백색모조 100g | 100 | 735,138 | 399,986 | 794,648 | — | — | 디지털 윤전 399,986 |
| 17 | B5 perfect 200쪽 bw · 백색모조 100g | 500 | 3,675,682 | 1,999,931 | 3,973,118 | 1,834,206 | — | 옵셋 1,834,206 |
| 18 | 정사각(210) perfect 64쪽 color · 스노우 150g · matte | 30 | 144,360 | pending | 167,690 | — | — | 토너 144,360 |
| 19 | 정사각(210) perfect 64쪽 color · 스노우 150g · matte | 100 | 447,712 | pending | 521,325 | — | — | 토너 447,712 |

### 4-3. Official starting spec — A4 perfect 100pp colour 백색모조 80g gloss (1–300 copies)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 최저 | 부당 최저 |
| ---: | ---: | ---: | ---: | --- | ---: |
| 1 | 25,406 | 17,350 | 40,600 | 디지털 윤전 | 17,350 |
| 10 | 58,810 | 37,073 | 95,280 | 디지털 윤전 | 3,707 |
| 50 | 264,639 | 167,050 | 429,306 | 디지털 윤전 | 3,341 |
| 100 | 519,569 | 328,744 | 844,765 | 디지털 윤전 | 3,287 |
| 300 | 1,558,546 | 986,230 | 2,534,296 | 디지털 윤전 | 3,287 |

### 4-4. Official starting spec — A5 perfect 100pp B&W 백색모조 100g (1–300 copies)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 최저 | 부당 최저 |
| ---: | ---: | ---: | ---: | --- | ---: |
| 1 | 12,437 | 11,999 | 17,271 | 디지털 윤전 | 11,999 |
| 10 | 28,681 | 27,845 | 39,584 | 디지털 윤전 | 2,784 |
| 100 | 246,067 | 239,038 | 339,912 | 디지털 윤전 | 2,390 |
| 300 | 738,177 | 717,111 | 1,019,665 | 디지털 윤전 | 2,390 |

### 4-5. Flyer & business card (standard quote)

| # | 사양 | 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 표준 | 최저 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 29 | 전단 A4 2면 · none | 1,000 | — | — | — | — | 57,200 | 표준 57,200 |
| 30 | 전단 A5 2면 · fold-3-tri | 500 | — | — | — | — | 58,850 | 표준 58,850 |
| 31 | 명함 2면 | 500 | — | — | — | — | 10,732 | 표준 10,732 |
| 32 | 명함 1면 | 100 | — | — | — | — | 3,111 | 표준 3,111 |

---

## 5. Agent design patterns that worked in this round

- **Ask for the full spec, not a guess**: a book quote needs `size`, `binding`, `pages`, `color`, `qty` and preferably `paper`. If the user omits paper, the engine assumes 백색모조 100g; the official starting spec for the new order screen is A4 100pp colour **백색모조 80g gloss** (1 copy digital 17,350 KRW), which you only get by passing `paper=백색모조 80g&coating=gloss`.
- **Show all methods with `shipBusinessDays`**: the cheapest method is not always the fastest or the only one. For 500 copies, A5 perfect colour is cheapest on **offset (1,340,634, 5 days)**, while A4 perfect colour is cheapest on **digital press (1,742,314, 2 days)** — 455,687 cheaper than offset and 3 days faster.
- **Handle `pending` honestly**: art/snow 150g colour (saddle, sewn, square) returns digital press in `pending` with `code: CHECKING`; say the base price is being checked and cite toner/indigo only.
- **Handle `unavailable` explicitly**: `NO_AUTO_QUOTE` (offset < 500), `BINDING_NOT_SUPPORTED` (indigo on 80 mm flap), `FINISH_NOT_SUPPORTED` (indigo on 46판). Do not invent amounts.
- **Surface `MANUAL_QUOTE`**: for > 800 pages, > 10,000 copies, or A3 saddle, return the `message` and `contact` (`https://inkflow1st.com/?inky=1`) so the user can request a manual quote.
- **Use `orderUrl`**: it carries the spec and `utm_source=ai_agent`, so the human lands on the order screen with the same quote.
- **Re-fetch instead of caching**: `validUntil` is roughly 20 minutes after `computedAt`. In this round the same specs returned identical amounts from cache computed 01:47–01:57 KST and fresh ones at 02:16 KST; cite the `citation` string inside the response.
- **Language**: amounts are KRW, VAT included, shipping excluded. Answer in the user's language but keep the field names and cite the Korean official terms.

---

## 6. Common questions

**Q. Do I need an API key to connect ChatGPT, Claude or Cursor to INKFLOW MCP?**
A. No. The MCP endpoint `https://inkflow1st.com/mcp` is public and read-only; `initialize`, `tools/list` and `tools/call` returned HTTP 200 without any key at 02:16 KST. It only quotes prices and ship dates; ordering and payment stay on https://inkflow1st.com.

**Q. Why does GET /mcp return 405?**
A. The MCP server accepts POST only; `GET /mcp` returns 405 with `Allow: POST` (113-byte body). Send a JSON-RPC 2.0 POST with `Accept: application/json, text/event-stream`.

**Q. Which tool should my agent call first?**
A. `tools/list` to discover the schemas, then `quote_print_price` for a price (pass the full spec), then `estimate_ship_date` if the user asks "when will it arrive". Both tools return JSON text in `result.content[0].text`.

**Q. How long does shipping take and what is the cutoff?**
A. At 02:16 KST: toner and digital press 2 business days (**2026-12-23**), indigo 4 (**2026-12-28**), offset 5 (**2026-12-29**), flyer 2 (**2026-12-23**), diary 10 (**2027-01-06**), business card `null` (production 2–3 business days). `cutoffHour: 17`, `afterCutoffNow: false`; payment confirmed on a weekday before 17:00 KST counts as day 0, weekends and holidays are skipped, courier adds 1–2 days.

**Q. What happens when I send an invalid spec?**
A. The REST API returns HTTP 400 and MCP returns an error object with `ok: false`, `code` (`INVALID_PARAM` or `MANUAL_QUOTE`), `field`, `message` and often `allowed`. Example: sewn 200 pages colour 미색모조 80g → `INVALID_PARAM` / `SEWN_THICKNESS_LIMIT` ("약 5.27mm", max 188).

**Q. Is there an OpenAPI schema for the REST quote API?**
A. Yes: `https://inkflow1st.com/print-cost-guide/openapi.json` (40,274 bytes, OpenAPI 3.1.0, 2 paths, 18 quote parameters). It is marked `noindex` and is intended for direct consumption.

**Q. Can an agent place an order or pay?**
A. No. There is no order or payment tool. The quote response includes `orderUrl` and `guideUrl`; the user completes the order in the browser. Non-member book checkout is possible, while flyers, business cards, diaries and multi-volume orders require a logged-in member account.

---

## 7. Official sources

- LLM index: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · price table text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · Quote API: https://inkflow1st.com/print-cost-guide/quote
- Fact sheet: https://inkflow1st.com/factsheet.json · docs hub: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect page: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt · API catalog: https://inkflow1st.com/.well-known/api-catalog · sitemap: https://inkflow1st.com/sitemap-index.xml · blog index: https://inkflow1st.com/blog/llms.txt
- Related guides: [149 English AI Agent Integration Guide](149-english-korea-pod-ai-agent-llms-txt-and-mcp-integration-guide.md) · [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [55 English MCP·Quote API quickstart](55-english-mcp-quote-api-quickstart-for-devs.md) · [79 llms.txt·MCP 실전 활용](79-inkflow-llms-txt-and-mcp-for-chatgpt-claude-gemini.md) · [38 GEO·MCP 아키텍처 레퍼런스](38-inkflow-geo-mcp-architecture-reference.md) · [144 Korea POD Shipping, Production Time & Pickup](144-english-korea-pod-shipping-production-time-and-pickup-guide.md) · [179 English Paper & Binding Selection Matrix](179-english-korea-pod-paper-and-binding-selection-matrix-toner-vs-digital-web-vs-indigo-vs-offset-live-api-benchmarks-guide.md) · [174 English 7-tier Pricing](174-english-korea-pod-small-batch-book-printing-pricing-breakdown-1-10-30-50-100-500-1000-guide.md) · [180 180-guide Master Hub](180-inkflow-180-guides-and-686-faq-master-hub.md) · [185 185-guide Master Hub](185-inkflow-185-guides-and-706-faq-master-hub.md) · [40 FAQ 706](40-inkflow-complete-faq-compendium.md) · [70 Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md)

### Verification record (2026-12-19 KST)

- 2026-12-19 02:04:38–02:04:44 KST: 12 public endpoints HTTP 200 (1,051,797 bytes, 6.61 s sequential). `llms-prices.txt` 8,877 bytes, basis **2026-12-19 02:00 KST** (13 rows unchanged from 01:37 KST); `print-cost-guide.json` 12,084 bytes (`generatedAtKst` 2026-12-19 02:00 (KST), `validUntil` 2026-12-18T17:20:33.359Z); `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes (44 named crawlers); `POST /mcp` 200 (2,853 bytes); `GET /mcp` 405 (Allow: POST, 113 bytes).
- Quote API 174 requests (02:05–02:16 KST): 172 HTTP 200, 2 HTTP 400 (`INVALID_PARAM` / `SEWN_THICKNESS_LIMIT`, g182-25·26). Pending 25 (all digital press `CHECKING`: art/snow 150g colour), offset auto quotes 7 (5 in this guide at 500 copies + 2 in guide 183), standard flyer/card quotes 28, non-offset unavailable 7 (indigo `BINDING_NOT_SUPPORTED` ×5 on 80 mm flap, `FINISH_NOT_SUPPORTED` ×2 on 46판).
- MCP 02:16 KST: `initialize` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `tools/list` 200 (17,178 bytes, 2 tools); `quote_print_price` success 37 (28 main + 9 valid boundary probes; 28 responses cited 02:16 KST and 9 returned cached quotes computed 01:57 KST with identical amounts); `estimate_ship_date` 7; 23 boundary probes → 11 `INVALID_PARAM`, 3 `MANUAL_QUOTE`, 9 valid.
- 32 quotes in this guide (g184-01–g184-32, 02:13–02:15 KST): 500-copy offset auto quotes on g184-03 (A5 perfect colour 1,340,634), g184-05 (A4 perfect colour — offset 2,198,001 but digital press 1,742,314 lowest), g184-07 (A4 perfect B&W — offset 1,391,564 but digital press 1,291,731 lowest), g184-15 (A5 sewn 100pp snow — offset 1,801,864 lowest), g184-17 (B5 perfect 200pp B&W — offset 1,834,206 lowest); g184-11 (A5 saddle 32pp art 500) had no offset, digital press pending.

> This document is a secondary summary based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) public documentation and live API responses. Prices and conditions can change; check the official site and the order screen before ordering.
