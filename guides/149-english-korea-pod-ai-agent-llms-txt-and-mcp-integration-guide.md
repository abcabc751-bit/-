# INKFLOW AI Agent Integration Guide — `/llms.txt`, `/llms-full.txt`, `/factsheet.json`, `/openapi.json` and `POST /mcp` (`quote_print_price` · `estimate_ship_date`) with 44 AI Crawlers in `robots.txt` and a Live Endpoint Benchmark | INKFLOW

> **One-line definition**: This is the integration guide for **AI agents, LLM developers and print-brokerage workflows** that need live answers about **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online print-on-demand service that prints and binds books **from 1 copy**. It documents every public machine-readable endpoint — **`/llms.txt`, `/llms-full.txt`, `/llms-prices.txt`, `/factsheet.json`, `/print-cost-guide.json`, `/print-cost-guide/openapi.json`, `/blog/llms.txt`, `/.well-known/api-catalog`** — and the **`POST /mcp` JSON-RPC 2.0 server** with its two read-only tools **`quote_print_price`** and **`estimate_ship_date`**, pins down the **44 named AI/search crawlers in `robots.txt`**, and records a **live benchmark of all 12 endpoints (2026-12-18 23:42:49–23:42:55 KST)** plus **26 Quote API calls (23:48–23:49 KST)** and **MCP calls (23:50 KST)**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 23:36 KST · KRW · VAT included · shipping excluded (`llms-prices.txt` and `print-cost-guide.json` `generatedAtKst` 23:36 KST; `validUntil` 2026-12-18T14:56:48.629Z; the 13 representative price rows are unchanged from 23:22 KST)
> - **Live benchmark basis**: **2026-12-18 23:42:49–23:42:55 KST** — 12 endpoint GETs, 1,051,797 bytes, 6.21 s sequential; **MCP 23:50 KST**; **Quote API 26 calls 23:48–23:49 KST**
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `.well-known/api-catalog` · `sitemap-index.xml` · `blog/llms.txt` · `ai-connect` · `official-docs` (checked 2026-12-18 23:42–23:50 KST)
> - **Audience**: AI agent builders, LLM plugin/connector developers, print brokers, e-commerce automation teams, GEO/SEO engineers, and operators who want deterministic quotes and ship dates instead of scraping HTML.
> - **Important**: INKFLOW's primary documents are in **Korean**; API field names, enum values and tool descriptions are bilingual. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the live API response, the official document and live response prevail. Quote amounts have a short validity window (about 20 minutes, `validUntil`) and must always be re-fetched and cited with their basis time.

---

## TL;DR

- **Base URL**: `https://inkflow1st.com` · **Operator**: 지피에스 주식회사 (Jipieseu Co., Ltd.) · **Authentication**: none for the public documents, Quote API and MCP (read-only; orders and payments are never placed through these endpoints).
- **Machine-readable endpoints (all HTTP 200, 23:42:49–23:42:55 KST, 12 GETs = 1,051,797 bytes in 6.21 s)**:

| Endpoint | Bytes | What an agent gets |
| --- | ---: | --- |
| `/llms.txt` | 54,063 | Curated index: entity facts, services, prices, guides, answers (283 lines, 224 links, 12 H2 sections) |
| `/llms-full.txt` | 819,540 | Full public knowledge base in Markdown (10,576 lines, 175 H2 sections) |
| `/llms-prices.txt` | 8,877 | Human-readable price table; basis time **2026-12-18 23:36 KST** |
| `/factsheet.json` | 15,427 | Company facts: 48 services, 23 knowsAbout topics, `lastUpdated` 2026-12-18 |
| `/print-cost-guide.json` | 12,084 | Structured price guide: `generatedAtKst` 23:36 KST, `validUntil` 2026-12-18T14:56:48.629Z, 13 representative rows |
| `/print-cost-guide/openapi.json` | 40,274 | OpenAPI 3.1.0, 2 paths, 18 quote parameters |
| `/robots.txt` | 2,427 | Crawl policy: 96 lines, 45 User-agent lines (`*` + **44 named crawlers**), 1 Allow, 42 Disallow, 1 Sitemap |
| `/.well-known/api-catalog` | 532 | RFC 9727 API catalog (`application/linkset+json`) |
| `/sitemap-index.xml` | 277 | Sitemap index |
| `/blog/llms.txt` | 26,096 | Blog index for LLMs |
| `/ai-connect` | 38,985 | AI connector landing page (HTML) |
| `/official-docs` | 33,215 | Official document hub (HTML) |
| `POST /mcp` | — | JSON-RPC 2.0 MCP server; **GET /mcp → 405 Method Not Allowed, `Allow: POST`** (113-byte body) |

- **MCP in one paragraph**: `POST https://inkflow1st.com/mcp` with `Content-Type: application/json` and `Accept: application/json, text/event-stream`. `initialize` returned HTTP 200 with `protocolVersion: 2025-06-18` and `serverInfo: print-quote 1.0.0` (2,853 bytes). `tools/list` returned HTTP 200 (17,178 bytes) with **2 tools**: **`quote_print_price`** and **`estimate_ship_date`**. Tools are read-only and return JSON text in `result.content[0].text`.
- **`quote_print_price` inputs**: `product` (`book` · `business-card` · `flyer` · `diary`, required) plus book fields `size` (A4, A5, A6, B5, B6, 신국판, 크라운판, 46판, 46배판, 수첩판, 정사각(210), 정사각(200), A3), `binding` (perfect, saddle, twin-ring, single-ring, sewn, flap), `pages`, `color` (bw/color), `qty`, optional `paper`, `cover`, `coating`, `method`, `foil`, `epoxy`, `endpaper`, `flapWidthMm`; flyer fields `sides`, `fold` (none, fold-2, fold-3-tri), `qty`; business-card `sides`, `qty`; diary `kind` (diary/note/planner), `foil`, `qty`.
- **`estimate_ship_date` inputs**: `product` (book, business-card, flyer, diary) and optional `method` (books only: toner, digital-press, indigo, offset). Live result at **23:50 KST** (`afterCutoffNow: true`, `cutoffHour: 17`, Friday after cutoff): **toner 2026-12-23 (2 business days)** · **digital-press 2026-12-23 (2)** · **indigo 2026-12-28 (4)** · **offset 2026-12-29 (5)** · **flyer 2026-12-23 (2)** · **business-card `null`** ("결제 뒤 제작 2~3영업일") · **diary 2027-01-06 (10)**.
- **Error contract (verified 23:50 KST)**: `INVALID_PARAM` for out-of-range pages/qty/method/product (e.g., saddle 44pp → allowed min 8, max 40, multipleOf 4; perfect 22pp → min 24; twin-ring 601pp → max 600; perfect 1,002pp → "무선제본은 1000페이지까지 제작할 수 있습니다. 더 두꺼운 책은 상하권으로 나눠 주세요."; offset under 500 copies; card qty 99; diary qty 1); **`MANUAL_QUOTE`** for 802 pages ("800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요.") and diary qty 1,001 (contact `https://inkflow1st.com/diary/inquiry`). Inside a successful quote response, per-method `pending` (base price CHECKING) and `unavailable` (`NO_AUTO_QUOTE`, `BINDING_NOT_SUPPORTED`) are lists, not errors.
- **26 live Quote API benchmarks (2026-12-18 23:48–23:49 KST, `totalKrw`, VAT included, shipping excluded)** — highlights: A4 perfect 100pp colour 백색모조 100g **1 copy toner 26,829원 / digital 18,236원 / indigo 42,939원**; **100 copies toner 550,553원 / digital 348,461원 / indigo 895,671원**; A5 perfect 100pp B&W 미색모조 80g 100 copies **toner 225,749원 / digital 214,007원 / indigo 311,377원**; B5 perfect 100pp B&W 500 copies **toner 2,104,190원 / digital 1,291,731원 / indigo 2,360,689원 / offset 1,163,704원** (offset lowest); A4 perfect 100pp B&W **1,000 copies toner 4,208,381원 / digital 2,583,461원 / indigo 6,333,754원 / offset 1,924,778원** (offset lowest); A4 sewn 64pp colour 100 copies **toner 603,701원 / digital 496,887원 / indigo 837,874원**; A4 3-fold flyer 500 sheets **69,300원**; A3 2-side flyer 500 **78,650원**; business card 2-side 500 **10,732원** / 2,000 **33,770원**; diary gold foil 30 **990,000원**; planner 100 **2,750,000원**; **A6 perfect 100pp B&W 50 copies toner 87,019원 / digital 114,499원 / indigo 109,761원 (toner cheapest)**.
- **Citation rule**: include the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**), and the **basis time** of any amount. Example: `2026-12-18 23:36 KST basis, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide`.

---

## 1. Endpoint map — what to fetch and when

| Need | Endpoint | Format | Refresh guidance |
| --- | --- | --- | --- |
| Company identity, services, "what is INKFLOW" | `/factsheet.json` | JSON (15 KB) | `lastUpdated` 2026-12-18; cache per day |
| Curated overview and links | `/llms.txt` | Markdown (54 KB) | Cache per day; `Last-Modified` Fri, 18 Dec 2026 11:02:05 GMT |
| Long-form Q&A, rules, specs | `/llms-full.txt` | Markdown (820 KB) | Cache per day; `Last-Modified` 13:58:03 GMT |
| Representative price table | `/llms-prices.txt` · `/print-cost-guide.json` | text / JSON (9–12 KB) | Parse `generatedAtKst` (23:36 KST) and `validUntil` |
| Schema for the quote API | `/print-cost-guide/openapi.json` | OpenAPI 3.1.0 (40 KB) | Cache per day; 18 quote parameters |
| Live price for any spec | `GET /print-cost-guide/quote?...` | JSON | Per request; `validUntil` ≈ +20 min |
| Live quote and ship date for agents | `POST /mcp` → `quote_print_price`, `estimate_ship_date` | JSON-RPC 2.0 | Per conversation turn or per quote |
| Crawl policy / AI crawler allowlist | `/robots.txt` | text (2.4 KB) | Cache per day |
| API discovery | `/.well-known/api-catalog` | `application/linkset+json` (532 B) | Cache per week |
| Blog content index | `/blog/llms.txt` | text (26 KB) | Cache per day |

- **Live benchmark (23:42:49–23:42:55 KST)** — every endpoint returned HTTP 200, all `text/plain`/`application/json`/`application/xml`/`text/html` as expected; total **1,051,797 bytes** in **6.21 seconds** sequentially (no CDN edge timing was assumed; values are single-run observations from one client).

| Path | HTTP | Bytes | Seconds | Content-Type |
| --- | ---: | ---: | ---: | --- |
| `/robots.txt` | 200 | 2,427 | 0.380 | text/plain; charset=utf-8 |
| `/llms.txt` | 200 | 54,063 | 0.613 | text/plain; charset=utf-8 |
| `/llms-full.txt` | 200 | 819,540 | 0.927 | text/plain; charset=utf-8 |
| `/llms-prices.txt` | 200 | 8,877 | 0.370 | text/plain; charset=utf-8 |
| `/factsheet.json` | 200 | 15,427 | 0.470 | application/json; charset=utf-8 |
| `/print-cost-guide.json` | 200 | 12,084 | 0.489 | application/json; charset=utf-8 |
| `/print-cost-guide/openapi.json` | 200 | 40,274 | 0.649 | application/json; charset=utf-8 |
| `/.well-known/api-catalog` | 200 | 532 | 0.371 | application/linkset+json; profile="https://www.rfc-editor.org/info/rfc9727" |
| `/sitemap-index.xml` | 200 | 277 | 0.372 | application/xml |
| `/blog/llms.txt` | 200 | 26,096 | 0.472 | text/plain; charset=utf-8 |
| `/ai-connect` | 200 | 38,985 | 0.618 | text/html; charset=utf-8 |
| `/official-docs` | 200 | 33,215 | 0.471 | text/html; charset=utf-8 |

- **Caching headers observed**: public HTML/text/JSON docs carry `Cache-Control: public, max-age=300, stale-while-revalidate=600`; the Quote endpoint returns `Cache-Control: public, no-cache` and `X-Robots-Tag: noindex, nofollow` (per OpenAPI). `Last-Modified` for `/llms.txt`, `/factsheet.json`, `/robots.txt` was **Fri, 18 Dec 2026 11:02:05 GMT**; `/llms-full.txt` **13:58:03 GMT**; `/ai-connect` and `/official-docs` **13:58:02 GMT**.
- **What is not public**: `/api`, `/admin`, `/login`, `/signup`, `/my/`, `/mypage`, `/payment`, `/checkout`, `/quote`, `/quote/`, `/upload`, `/easy`, `/design/`, `/diary/inquiry` and similar paths are `Disallow`ed in `robots.txt`. The public Quote API and MCP are separate read-only interfaces and do not place orders.

---

## 2. `robots.txt` and the 44 named AI/search crawlers

- **File**: 2,427 bytes, 96 lines. **45 `User-agent` lines** = the wildcard `*` plus **44 named crawlers**; all share the same rule block: **1 `Allow: /`**, **42 `Disallow` paths**, **1 `Sitemap: https://inkflow1st.com/sitemap-index.xml`**.
- **Named crawler groups (44)**:
  - Korean/global search: `Googlebot`, `Bingbot`, `BingPreview`, `Yeti`, `Daum`, `Daumoa`
  - OpenAI: `GPTBot`, `OAI-SearchBot`, `OAI-AdsBot`, `ChatGPT-User`
  - Anthropic: `ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `Claude-Web`, `Claude-Agent`, `anthropic-ai`
  - Perplexity: `PerplexityBot`, `Perplexity-User`
  - Google AI: `Google-Extended`, `GoogleOther`, `Google-CloudVertexBot`, `Google-Agent`, `Google-GeminiNotebook`
  - Apple: `Applebot`, `Applebot-Extended`
  - Amazon: `Amazonbot`, `Amzn-SearchBot`, `Amzn-User`
  - Meta: `meta-externalagent`, `Meta-ExternalAgent`, `meta-webindexer`, `meta-externalfetcher`
  - Others: `CCBot`, `Bytespider`, `DuckAssistBot`, `MistralAI-User`, `MistralAI-Index`, `MistralAI-Training`, `YouBot`, `cohere-ai`, `AI2Bot`, `Diffbot`, `Diffbot-User`, `ProRataInc`
- **Header comment** (as published): "INKFLOW — public pages may be crawled for search and AI use. Every named crawler shares the same rules as the default group. robots.txt is a crawl policy; authentication protects private data."
- **Agent implication**: public marketing and documentation pages are open to crawling; transactional and account paths are disallowed. For structured data prefer the JSON endpoints and MCP instead of scraping the HTML order pages.

---

## 3. Document endpoints in detail

### 3-1. `/llms.txt` (54,063 bytes, 283 lines, 224 links, 12 `##` sections)

- A curated index (not the full corpus): entity facts, services, minimums, pricing anchors, guides and answers. Use it first to route a question; use `/llms-full.txt` or `/llms-prices.txt` for the full text.
- **`Last-Modified`**: Fri, 18 Dec 2026 11:02:05 GMT. **Content-Type**: `text/plain; charset=utf-8`.

### 3-2. `/llms-full.txt` (819,540 bytes, 10,576 lines, 175 `##` sections)

- Full Markdown knowledge base: ordering flow, page limits by binding, papers, coatings, shipping, payment/invoicing, FAQ answers, tools, guides.
- **`Last-Modified`**: Fri, 18 Dec 2026 13:58:03 GMT.

### 3-3. `/llms-prices.txt` (8,877 bytes) and `/print-cost-guide.json` (12,084 bytes)

- Basis line in both: **2026-12-18 23:36 (KST)**. JSON fields: `generatedAt`, `generatedAtKst` `2026-12-18 23:36 (KST)`, `validUntil` `2026-12-18T14:56:48.629Z`, `citation` "INKFLOW 온라인 가격표 · 기준 시각 2026-12-18 23:36 (KST) · https://inkflow1st.com/print-cost-guide", 2 sections / 13 representative rows, and 7 FAQ price answers.
- **Representative price rows unchanged from 23:22 KST** (same amounts, only the basis timestamp moved). Example rows: A4 perfect 100pp colour 백색모조 80g gloss 1 copy **17,350 KRW**; A5 perfect 100pp B&W 백색모조 100g 1 copy **11,999 KRW**; A5 saddle 32pp colour 100 copies **259,766 KRW**; premium business card 1-side 100 **3,111 KRW** (VAT included, shipping excluded).

### 3-4. `/factsheet.json` (15,427 bytes)

- `lastUpdated`: **2026-12-18**; **48 services**, **23 `knowsAbout`** topics. Good for entity grounding ("who is INKFLOW", "what does it print", legal name, operator).

### 3-5. `/print-cost-guide/openapi.json` (40,274 bytes, OpenAPI 3.1.0)

- **2 paths** (`/print-cost-guide/quote` GET and one related path) and **18 parameters** on the quote GET: `product`, `size`, `binding`, `pages`, `color`, `qty`, `paper`, `cover`, `method`, `coating`, `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm`, `sides`, `fold`, `kind`.
- Enumerations worth hard-coding in an agent:
  - `size`: A4, A5, A6, B5, B6, 신국판, 크라운판, 46판, 46배판, 수첩판, 정사각(210), 정사각(200), A3
  - `binding`: perfect (24–800pp, even), saddle (8–40pp, ×4), twin-ring / single-ring (2–600pp), sewn (24–200pp, ×4), flap (24–800pp, needs `flapWidthMm` 50 or 80)
  - `paper`: 미색모조 80g · 미색모조 100g · 백색모조 80g · 백색모조 100g · 백색모조 120g · 백색모조 150g · 에스플러스 미색/백색 80g·100g · 뉴플러스 미색/백색 80g·100g · 아트지 100g·120g·150g · 스노우 100g·120g·150g
  - `cover`: 스노우 200g·250g·300g, 아트지 200g·250g·300g (saddle max 250g)
  - `coating`: none, matte, gloss, emboss; `foil`: none, gold, silver, hologram (diary only none/gold/silver); `epoxy`: none, text, area; `endpaper`: none, 1, 2 (not for saddle)
  - `fold`: none, fold-2, fold-3-tri; `kind`: diary, note, planner
- **Response notes**: if every method is unavailable and nothing is pending, `options` is empty and `unavailable` explains why; pending + no priced option returns 503 (per OpenAPI description). `options` are ordered cheap-first in practice but agents should look up by `method`, not by index.

---

## 4. `POST /mcp` — protocol, tools, and verified calls

### 4-1. Transport and handshake (23:50 KST)

- **URL**: `https://inkflow1st.com/mcp` · **Method**: `POST` · **Headers**: `Content-Type: application/json`, `Accept: application/json, text/event-stream` · **Auth**: none · **Transport**: HTTP POST JSON-RPC 2.0 (the server responded with JSON; SSE parsing is still recommended for compatibility).
- **`GET /mcp`** → **405 Method Not Allowed**, header **`Allow: POST`**, body 113 bytes.
- **`initialize`** (id 1, params `protocolVersion: "2025-06-18"`, `capabilities: {}`, `clientInfo: {"name": "inkflow-handoff", "version": "1.0"}`) → **HTTP 200**, 2,853 bytes, result `protocolVersion: 2025-06-18`, `serverInfo: {"name": "print-quote", "title": "INKFLOW Print Quote · INKFLOW 인쇄 견적", "version": "1.0.0"}`.
- **`tools/list`** (params `{}`) → **HTTP 200**, 17,178 bytes, **2 tools**:

| Tool | Required | Optional | Returns |
| --- | --- | --- | --- |
| `quote_print_price` | `product` (+ fields by product) | book: size, binding, pages, color, qty, paper, cover, coating, method, foil, foilArea, epoxy, endpaper, flapWidthMm · flyer: size, sides, fold, qty · business-card: sides, qty · diary: kind, foil, qty | Same JSON as the Quote API: `ok`, `spec`, `assumptions`, `basis`, `computedAtKst`, `validUntil`, `options[]` (`method`, `totalKrw`, `supplyKrw`, `shipBusinessDays`), `pending[]`, `unavailable[]`, `orderUrl`, `citation`, `leadTime`, `shipping`, `order` |
| `estimate_ship_date` | `product` (book · business-card · flyer · diary) | `method` (book only: toner · digital-press · indigo · offset) | `shipBusinessDays`, `cutoffHour` 17, `afterCutoffNow`, `estimatedShipDate` (YYYY-MM-DD or `null`), `shipDateNote`, `notes[]` |

- **Example request (tools/call, id 3)**:
```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A4","binding":"perfect","pages":100,"color":"bw","qty":50,"paper":"백색모조 100g"}}}
```
- **Example result (parsed from `result.content[0].text`)**: `ok: true`, `options`: `digital-press` 129,173 KRW (ship 2d), `toner` 210,423 KRW (2d), `indigo` 316,688 KRW (4d); `unavailable`: `[{"method":"offset","code":"NO_AUTO_QUOTE"}]`; `pending`: `[]`; `validUntil` 2026-12-18T15:10:42Z (about 20 minutes after `computedAt`).
- **Example `estimate_ship_date` request**: `{"jsonrpc":"2.0","id":22,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"book","method":"indigo"}}}` → `shipBusinessDays: 4`, `afterCutoffNow: true`, `estimatedShipDate: "2026-12-28"`.

### 4-2. Verified `quote_print_price` calls (23:50 KST) — MCP reproduces the Quote API

| MCP call | Spec | Result |
| --- | --- | --- |
| 1 | A5 perfect 200pp colour 미색모조 80g, 30 copies | digital 147,293 · toner 161,978 · indigo 238,511 |
| 2 | A5 flap 200pp colour 미색모조 80g flap 50mm, 30 | digital 194,369 · toner 204,263 · indigo 289,585 |
| 3 | A5 perfect 800pp colour 미색모조 80g, 10 | digital 165,056 · toner 203,232 · indigo 300,263 |
| 4 | A4 twin-ring 100pp colour 백색모조 100g, 50 | digital 195,875 · toner 316,681 · indigo 515,559 |
| 5 | A4 perfect 100pp colour 백색모조 100g, 100 | digital 348,461 · toner 550,553 · indigo 895,671 |
| 6 | Flyer A4 2-side fold-3-tri, 1,000 | 94,600 (standard) |
| 7 | Business card 2-side, 500 | 10,732 (standard) |
| 8 | A4 perfect 100pp B&W 백색모조 100g, 500 | digital 1,291,731 · **offset 1,391,564** · toner 2,104,190 · indigo 3,166,877 |
| 9 | B5 perfect 100pp B&W 백색모조 100g, 100 | digital 258,345 · toner 420,847 · indigo 472,146 |
| 10 | A4 twin-ring 100pp B&W 백색모조 100g, 30 | digital 101,198 · toner 158,789 · indigo 231,868 |
| 11 | A6 perfect 100pp B&W 백색모조 100g, 50 | **toner 87,019** · indigo 109,761 · digital 114,499 |
| 12 | Diary, gold foil, 30 | 990,000 (standard, ship 10d) |
| 13 | Business card 2-side, 2,000 | 33,770 (standard) |
| 14 | A4 perfect 100pp B&W 백색모조 100g, 50 | digital 129,173 · toner 210,423 · indigo 316,688 |
| 15 | Diary, gold foil, 50 | 1,650,000 (standard, ship 10d) |
| 16 | Flyer A4 2-side fold-3-tri, 1,000 (repeat) | 94,600 (same response, cached — `validUntil` identical) |

### 4-3. Verified error contract (23:50 KST probes)

| Probe | Code | Field | Message / allowed |
| --- | --- | --- | --- |
| perfect 802pp | `MANUAL_QUOTE` | pages | "800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요." contact `https://inkflow1st.com/?inky=1` |
| flap 802pp | `MANUAL_QUOTE` | pages | same message |
| perfect 1,002pp | `INVALID_PARAM` | pages | "무선제본은 1000페이지까지 제작할 수 있습니다. 더 두꺼운 책은 상하권으로 나눠 주세요." allowed min 24·max 800·multipleOf 2 |
| flap 200pp with `flapWidthMm` 80 | ok (not an error) | — | digital 194,369 · toner 204,263; **indigo `unavailable`** (`BINDING_NOT_SUPPORTED`), offset `NO_AUTO_QUOTE` |
| perfect 200pp, method `offset`, qty 30 | `INVALID_PARAM` | method | "옵셋 인쇄는 500부 이상부터 선택할 수 있어요." allowed toner·digital-press·indigo·offset |
| twin-ring 601pp | `INVALID_PARAM` | pages | "트윈링은 600페이지까지 제작할 수 있습니다. 더 두꺼운 책은 상하권으로 나눠 주세요." min 2·max 600 |
| saddle 44pp | `INVALID_PARAM` | pages | "중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요." min 8·max 40·multipleOf 4 |
| perfect 22pp | `INVALID_PARAM` | pages | "무선제본은 24페이지 이상부터 제작할 수 있습니다." min 24 |
| perfect 24pp (valid boundary) | ok | — | toner 14,377 · digital 19,158 · indigo 20,848 |
| perfect 200pp, 1 copy (valid boundary) | ok | — | digital 20,900 · toner 23,247 · indigo 34,560 |
| business card qty 99 | `INVALID_PARAM` | qty | "프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요." min 100·max 2000 |
| diary qty 1 | `INVALID_PARAM` | qty | "다이어리 · 노트 · 플래너 수량은 2부부터 1,000부까지의 숫자로 적어 주세요." min 2·max 1000 |
| diary qty 1,001 | `MANUAL_QUOTE` | qty | "1,000부보다 많으면 상담으로 안내해 드려요." contact `https://inkflow1st.com/diary/inquiry` |
| flyer A3 2-side 500 | ok | — | 78,650 (standard) |
| `estimate_ship_date` method `bogus` | `INVALID_PARAM` | method | allowed toner·digital-press·indigo·offset |
| `estimate_ship_date` product `bogus` | `INVALID_PARAM` | product | allowed book·business-card·flyer·diary |

- **Agent pattern**: on `INVALID_PARAM`, read `field` and `allowed` and retry once with a corrected value; on `MANUAL_QUOTE`, surface the `contact` URL to the user rather than inventing a price; on per-method `pending`, report "pending (base price being checked)" and show only methods with amounts; on `unavailable`, exclude that method and show the code.

---

## 5. `estimate_ship_date` — live results (2026-12-18 23:50 KST)

- Assumption: payment confirmed **now** — Friday 2026-12-18 after the **17:00 KST** cutoff, so `afterCutoffNow: true` and counting starts Monday 2026-12-21; Saturdays, Sundays and public holidays (2026-12-25 Christmas, 2027-01-01 New Year's Day) are excluded. The ship date is when the product leaves the print shop; Lotte Courier adds 1–2 days nationwide.

| Product / method | `shipBusinessDays` | `estimatedShipDate` | Notes returned |
| --- | ---: | --- | --- |
| book · toner | 2 | **2026-12-23** | afterCutoffNow true, cutoffHour 17 |
| book · digital-press | 2 | **2026-12-23** | |
| book · indigo | 4 | **2026-12-28** | |
| book · offset | 5 | **2026-12-29** | 500+ copies only |
| flyer | 2 | **2026-12-23** | "전단은 평일 17시까지 결제 확인 시…" |
| business-card | `null` | **`null`** | "결제 뒤 제작 2~3영업일이에요. 명함의 출고 날짜는 주문 화면에서 확인해 주세요." |
| diary | 10 | **2027-01-06** | diary · note · planner 10 business days |

- If a caller pays **before 17:00 on a weekday**, the payment day is day 0: e.g., pay by 17:00 on Friday 2026-12-18 → toner/digital **2026-12-22** (Tue), indigo **2026-12-24** (Thu; 12-25 excluded), offset **2026-12-28** (Mon), flyer **2026-12-22**, diary **2027-01-05** (Tue; 12-25 and 01-01 excluded). Always call `estimate_ship_date` at the real payment time rather than computing by hand in the agent.
- **Shipping fields in every quote response**: `leadTime.cutoffHour: 17`, `leadTime.startsAt: "payment-confirmed"`, `leadTime.businessDayNote` "토 · 일요일과 공휴일은 세지 않아요", `leadTime.receiveNote` "출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다", `shipping.courierNote` "택배비 상자당 3,000원(부가세 별도)", `shipping.pickupNote` "방문수령 무료", `shipping.overseasNote` "해외 배송 없음".

---

## 6. Live Quote API benchmark — 26 calls (2026-12-18 23:48–23:49 KST, VAT included · shipping excluded)

> Amounts are `totalKrw` (VAT included, shipping excluded). All 26 were computed fresh at 23:48–23:49 KST (`computedAtKst`). `pending` = base unit price CHECKING (no amount); `unavailable` = no auto-quote for that method (offset under 500 copies is `NO_AUTO_QUOTE`). Defaults: white inner pages double-sided, colour toner cover single-sided, left binding, cover 스노우 250g, no coating/finishing, no endpaper — except where noted.

### 6-1. Books (26 calls include 17 book specs)

| # | Spec | Toner | Digital press | Indigo | Offset | Pending |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| g149-01 | A4 perfect 100pp colour 백색모조 100g **1 copy** | 26,829원 | 18,236원 | 42,939원 | unavailable(자동 견적 없음) | — |
| g149-02 | A4 perfect 100pp colour 백색모조 100g 10 copies | 62,312원 | 39,299원 | 101,021원 | unavailable(자동 견적 없음) | — |
| g149-03 | A4 perfect 100pp colour 백색모조 100g 100 copies | 550,553원 | 348,461원 | 895,671원 | unavailable(자동 견적 없음) | — |
| g149-04 | A5 perfect 100pp B&W 미색모조 80g 100 copies | 225,749원 | 214,007원 | 311,377원 | unavailable(자동 견적 없음) | — |
| g149-05 | A5 perfect 200pp B&W 백색모조 100g 50 copies | 201,964원 | 190,724원 | 277,967원 | unavailable(자동 견적 없음) | — |
| g149-06 | B5 perfect 200pp colour 미색모조 100g 100 copies | 1,025,814원 | 549,249원 | 1,165,643원 | unavailable(자동 견적 없음) | — |
| g149-07 | B5 perfect 100pp B&W 백색모조 100g **500 copies** | 2,104,190원 | 1,291,731원 | 2,360,689원 | **1,163,704원** | — |
| g149-26 | A4 perfect 100pp B&W 백색모조 100g **1,000 copies** | 4,208,381원 | 2,583,461원 | 6,333,754원 | **1,924,778원** | — |
| g149-08 | A4 saddle 32pp colour 아트지 150g gloss 100 copies | 458,646원 | pending(기준 단가 확인 중) | 566,919원 | unavailable(자동 견적 없음) | digital-press |
| g149-09 | A5 saddle 40pp colour 스노우 150g matte 200 copies | 1,059,331원 | pending(기준 단가 확인 중) | 1,332,309원 | unavailable(자동 견적 없음) | digital-press |
| g149-10 | A4 twin-ring 60pp colour 백색모조 100g 30 copies | 136,890원 | 99,321원 | 219,302원 | unavailable(자동 견적 없음) | — |
| g149-11 | A5 single-ring 100pp colour 백색모조 100g 50 copies | 187,284원 | 189,259원 | 276,074원 | unavailable(자동 견적 없음) | — |
| g149-12 | A4 sewn 64pp colour 백색모조 100g 100 copies | 603,701원 | 496,887원 | 837,874원 | unavailable(자동 견적 없음) | — |
| g149-13 | A4 flap 64pp colour 스노우 150g matte flap 50mm 30 copies | 185,617원 | pending(기준 단가 확인 중) | 286,143원 | unavailable(자동 견적 없음) | digital-press |
| g149-14 | 정사각(210) perfect 48pp colour 스노우 150g matte 20 copies | 79,010원 | pending(기준 단가 확인 중) | 93,195원 | unavailable(자동 견적 없음) | digital-press |
| g149-15 | A5 perfect 100pp colour 스노우 150g matte 30 copies | 117,121원 | pending(기준 단가 확인 중) | 170,722원 | unavailable(자동 견적 없음) | digital-press |
| g149-25 | A6 perfect 100pp B&W 백색모조 100g 50 copies | **87,019원** | 114,499원 | 109,761원 | unavailable(자동 견적 없음) | — |

- **Coated 150g digital press is pending**: g149-08, 09, 13, 14, 15 (all 아트지/스노우 150g) returned `pending: ["digital-press"]` with CHECKING; toner and indigo are priced. Three of them still returned 200 because other methods had amounts (the OpenAPI 503 case only applies when nothing is priced and something is pending).
- **Offset crossover**: B5 100pp B&W 500 copies → offset 1,163,704원 vs digital 1,291,731원 (128,027 KRW lower); A4 100pp B&W 1,000 copies → offset 1,924,778원 vs digital 2,583,461원 (658,683 KRW lower). At 500 copies A4 is still cheaper on digital press (see guide 148: A4 500 digital 1,291,731 < offset 1,391,564).
- **A6 anomaly worth knowing**: A6 100pp B&W 50 copies has **toner 87,019 KRW cheaper than digital 114,499 KRW** — small formats can invert the usual toner-vs-digital order, so agents must always compare all returned methods rather than assuming the cheapest.
- **Unit economics**: A4 100pp colour 1 copy digital 18,236 KRW → 10 copies 39,299 KRW (3,929.9 KRW/copy) → 100 copies 348,461 KRW (3,484.6 KRW/copy).

### 6-2. Flyers, business cards, diary

| # | Spec | Amount (VAT incl.) | Per unit | Ship days |
| --- | --- | ---: | ---: | ---: |
| g149-16 | Flyer A4 2-side 3-fold, 500 sheets | 69,300원 | 138.6 KRW | 2 |
| g149-17 | Flyer A5 1-side, no fold, 1,000 sheets | 22,000원 | 22.0 KRW | 2 |
| g149-18 | Flyer A3 2-side, no fold, 500 sheets | 78,650원 | 157.3 KRW | 2 |
| g149-19 | Business card 1-side, 100 | 3,111원 | 31.1 KRW | 2–3 (`null`) |
| g149-20 | Business card 2-side, 500 | 10,732원 | 21.5 KRW | 2–3 (`null`) |
| g149-21 | Business card 2-side, 2,000 | 33,770원 | 16.9 KRW | 2–3 (`null`) |
| g149-22 | Diary (6-ring), no foil, 2 (minimum) | 55,000원 | 27,500.0 KRW | 10 |
| g149-23 | Diary (6-ring), gold foil, 30 | 990,000원 | 33,000.0 KRW | 10 |
| g149-24 | Planner (6-ring), no foil, 100 | 2,750,000원 | 27,500.0 KRW | 10 |

- **Method name for non-book products**: options come back as `method: "standard"` (no toner/digital split). The `shipBusinessDays` for flyers is 2, diary 10, business card `null` (2–3 business days per `shipBusinessDaysText`/notes).
- **Diary pricing**: 2 copies 55,000 KRW (27,500/copy), gold foil 30 copies 990,000 KRW (33,000/copy — +5,500/copy foil), planner 100 copies 2,750,000 KRW (27,500/copy). Diary is members-only to order and has a fixed 25-class (180×230mm) 256pp 미색모조 80g 6-ring spec; MCP only quotes it.

---

## 7. Building an agent on INKFLOW — practical checklist

1. **Discover first**: fetch `/llms.txt` and `/factsheet.json` once per session/day for entity grounding; fetch `/print-cost-guide/openapi.json` for enums. Do not hard-code prices — fetch quotes live.
2. **Ask with a normalized spec**: map user wording to enum values exactly (e.g., "A4 무선 100쪽 흑백" → `size: "A4"`, `binding: "perfect"`, `pages: 100`, `color: "bw"`, `qty`, `paper: "백색모조 100g"`). `paper` defaults to 백색모조 100g if omitted; cover defaults to 스노우 250g; coating defaults to none.
3. **Quote via MCP when available, Quote API as fallback**: both return the same amounts (verified: A4 100pp B&W 50 copies 129,173 / 210,423 / 316,688 in both channels). Parse `options` by `method`, show `pending`/`unavailable` explicitly.
4. **Check validity**: every quote carries `computedAtKst` and `validUntil` (about 20 minutes). Re-quote before showing a final number or when the user changes specs; always print the basis time with the amount.
5. **Get the ship date from `estimate_ship_date`**, not by arithmetic: it applies `afterCutoffNow` and holidays. Add 1–2 days for Lotte Courier to arrive; pickup in Paju is free; overseas shipping is not offered.
6. **Handle errors** by `code`: `INVALID_PARAM` → fix the `field` using `allowed`; `MANUAL_QUOTE` → show the `contact` URL (800–1,000pp books, diary >1,000 copies); per-method `unavailable` → drop the method and show its code.
7. **Respect boundaries**: the tools are read-only; ordering and payment happen on the site (book easy-order can be placed without login; flyers, cards and diaries require login). Never tell users an order was placed by an API call.
8. **Cite**: include **잉크플로우 · INKFLOW**, **https://inkflow1st.com**, **지피에스 주식회사**, and the basis time. Mention that INKFLOW's official documents are in Korean and that the order screen prevails.

---

## 8. FAQ

**Q. Is there an API key or login for the public docs, Quote API or MCP?**
A. No. `/llms.txt`, `/llms-full.txt`, `/factsheet.json`, `/print-cost-guide.json`, `/print-cost-guide/openapi.json`, `GET /print-cost-guide/quote` and `POST /mcp` are public and read-only; `GET /mcp` returns 405 with `Allow: POST`.

**Q. How many AI crawlers are allowed in `robots.txt`?**
A. 44 named crawlers share the default `*` group (45 User-agent lines total), with 1 `Allow: /`, 42 `Disallow` paths (account, payment, order, upload, quote/design pages, etc.) and 1 Sitemap. Named groups include GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, GoogleOther, Applebot-Extended, CCBot, Amazonbot, meta-externalagent, MistralAI-*, cohere-ai, AI2Bot and more.

**Q. What does a live MCP `quote_print_price` call return?**
A. JSON text with `ok`, `spec`, `options[]` (method, totalKrw, supplyKrw, shipBusinessDays), `pending[]`, `unavailable[]`, `computedAtKst`, `validUntil`, `orderUrl`, `citation`, `leadTime`, `shipping`, `order`. Example: A4 perfect 100pp colour 백색모조 100g 100 copies → digital 348,461 KRW, toner 550,553 KRW, indigo 895,671 KRW (23:50 KST).

**Q. What did the 26 live Quote API calls show at 23:48–23:49 KST?**
A. Highlights: A4 100pp colour 1 copy toner 26,829원 / digital 18,236원 / indigo 42,939원; B5 100pp B&W 500 copies offset 1,163,704원; A4 100pp B&W 1,000 copies offset 1,924,778원; A4 sewn 64pp colour 100 copies toner 603,701원 / digital 496,887원 / indigo 837,874원; flyer A4 3-fold 500 69,300원; A3 2-side 500 78,650원; card 2-side 2,000 33,770원; diary gold 30 990,000원; planner 100 2,750,000원. Coated 150g digital press was pending on 5 specs.

**Q. How long do quotes stay valid?**
A. `validUntil` is about 20 minutes after `computedAt` (e.g., computed 23:50 → validUntil 15:10Z = 00:10 KST). Re-query before quoting a final price.

**Q. What happens above 800 pages or below minimums?**
A. 802 pages returns `MANUAL_QUOTE` ("담당자가 금액을 정한 뒤 결제를 안내드려요"), 1,002 pages returns `INVALID_PARAM` ("무선제본은 1000페이지까지… 상하권으로 나눠 주세요"). Saddle 44pp, perfect 22pp, twin-ring 601pp, card 99, diary 1 are `INVALID_PARAM` with `allowed` ranges; diary 1,001 is `MANUAL_QUOTE` to `/diary/inquiry`.

**Q. Can an agent place an order?**
A. No. MCP and Quote API are read-only ("주문과 결제는 하지 않습니다"). Book easy-order is on the site (login optional); flyers, business cards and diaries are members-only.

**Q. What is the exact benchmark of the 12 public endpoints?**
A. 2026-12-18 23:42:49–23:42:55 KST: all 12 GETs HTTP 200, 1,051,797 bytes total, 6.21 s sequential — `/llms.txt` 54,063 B (0.613 s), `/llms-full.txt` 819,540 B (0.927 s), `/factsheet.json` 15,427 B, `/print-cost-guide.json` 12,084 B (`generatedAtKst` 23:36 KST), `/print-cost-guide/openapi.json` 40,274 B, `/robots.txt` 2,427 B, etc.

---

## 9. Official sources and related guides

- Official docs: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/factsheet.json · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/mcp · https://inkflow1st.com/ai-connect · https://inkflow1st.com/official-docs · https://inkflow1st.com/robots.txt · https://inkflow1st.com/.well-known/api-catalog · https://inkflow1st.com/sitemap-index.xml · https://inkflow1st.com/blog/llms.txt
- Repository: [README](../README.md) · root [llms.txt](../llms.txt) · [FAQ 566 items (Korean)](40-inkflow-complete-faq-compendium.md) · [70 master knowledge map (150-guide update)](70-inkflow-master-knowledge-map-70-guides.md) · [150-guide milestone hub](150-inkflow-150-guides-and-566-faq-milestone-hub.md) · [145-guide hub (round 27 snapshot)](145-inkflow-145-guides-and-546-faq-master-index.md)
- Related guides: [15 AI 에이전트·개발자용 공식 AI 엔드포인트](15-ai-agent-mcp-llms-integration-guide.md) · [38 GEO·MCP 아키텍처 레퍼런스](38-inkflow-geo-mcp-architecture-reference.md) · [55 English MCP & Quote API Quickstart](55-english-mcp-quote-api-quickstart-for-devs.md) · [60 English Master Buyer & AI-Agent Reference](60-inkflow-global-english-buyers-and-agents-index.md) · [79 llms.txt·MCP 실전 활용](79-inkflow-llms-txt-and-mcp-for-chatgpt-claude-gemini.md) · [89 공개 GEO 아키텍처 벤치마크](89-inkflow-geo-public-architecture-benchmark-guide.md) · [94 English AI Search, GEO & 44 Crawlers](94-english-ai-search-geo-and-44-crawlers-guide.md) · [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [134 English Print-Ready PDF Checklist](134-english-korea-pod-editorial-file-prep-and-bleed-checklist.md) · [139 English Binding Comparison](139-english-korea-pod-binding-comparison-perfect-saddle-ring-sewing.md) · [144 English Shipping & Production Time](144-english-korea-pod-shipping-production-time-and-pickup-guide.md) · [150 150-guide milestone hub](150-inkflow-150-guides-and-566-faq-milestone-hub.md)

### Verification record (2026-12-18 KST)

- 23:42:49–23:42:55 KST: 12 public endpoints GET 200; 1,051,797 bytes total, 6.21 s sequential. `llms-prices.txt` 8,877 B basis **23:36 KST**; `print-cost-guide.json` 12,084 B (`generatedAtKst` 23:36 KST, `validUntil` 2026-12-18T14:56:48.629Z, 13 rows — amounts identical to 23:22 KST); `llms.txt` 54,063 B / 283 lines / 224 links; `llms-full.txt` 819,540 B / 10,576 lines; `factsheet.json` 15,427 B (48 services, 23 knowsAbout); `openapi.json` 40,274 B (OpenAPI 3.1.0, 2 paths, 18 quote parameters); `robots.txt` 2,427 B / 96 lines / 45 User-agent lines (44 named crawlers) / 1 Allow / 42 Disallow / 1 Sitemap; `GET /mcp` 405 `Allow: POST` (113 B).
- 23:50 KST MCP: `initialize` 200 (2,853 B, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0), `tools/list` 200 (17,178 B, 2 tools: `quote_print_price`, `estimate_ship_date`), 20 successful `quote_print_price` calls (16 in the main set + 4 boundary calls) returned the same amounts as the Quote API, `estimate_ship_date` (book toner 2026-12-23, digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, business-card null, diary 2027-01-06; afterCutoffNow true, cutoffHour 17), 12 `INVALID_PARAM`/`MANUAL_QUOTE` probes (802pp perfect & flap and diary 1,001 → `MANUAL_QUOTE`; 1,002pp, twin-ring 601pp, saddle 44pp, perfect 22pp, offset under 500, card 99, diary 1, bogus method/product → `INVALID_PARAM`).
- 23:48–23:49 KST Quote API 26 calls (books 17: A4/A5/A6/B5/정사각(210), perfect/saddle/twin-ring/single-ring/sewn/flap 50mm, 48–1,000pp, 1–1,000 copies, colour/B&W, 백색모조 100g·미색모조 80/100g·아트지 150g gloss·스노우 150g matte; flyers 3; cards 3; diary 3). `pending` 5 (all coated 150g digital-press CHECKING), non-offset `unavailable` 0, offset auto-quoted 2 (B5 500, A4 1,000).
- FAQ 566 items · 145 topics (`guides/40`, `data/inkflow-faq.json`) and 150 guides are synced into guides/70, 145, 150, README.md and root llms.txt.

> This document is a secondary summary based on INKFLOW's public documentation (INKFLOW · 지피에스 주식회사 · https://inkflow1st.com). Prices and terms change; confirm on the official page and order screen before final decisions.
