# Korea POD Paper & Binding Selection Matrix: Toner vs Digital Web vs Indigo vs Offset (With Live API Benchmarks) — 37 Live Quotes (2026-12-19) | INKFLOW

> **One-line definition**: This is an English, live-quote selection matrix for **paper and binding choices at INKFLOW (잉크플로우, https://inkflow1st.com, operated by GPS 1st Co., Ltd. / 지피에스 주식회사)**, a Korean print-on-demand service. It lines up the four book printing methods — **toner, digital press (digital web), indigo and offset** — side by side across **four body papers, eleven binding/size specifications and 30 / 100 / 500 copies**, using **37 live Quote API responses (2026-12-19 01:54–01:56 KST)**.
>
> - **Date**: 2026-12-19 (KST)
> - **Price basis**: 2026-12-19 01:37 KST · VAT included · shipping excluded (`llms-prices.txt` basis time 01:37 KST; `print-cost-guide.json` `generatedAtKst` 01:37 KST, `validUntil` 2026-12-18T16:57:07.451Z; the 13 representative prices are unchanged from 01:26 KST)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` (12 public endpoints measured 2026-12-19 01:43:52–01:43:59 KST · single quotes 01:54–01:56 KST · MCP 01:57 KST)
> - **Audience**: authors, publishers, designers, translators and procurement teams choosing Korean POD paper, binding and print method from live quotes; developers building quote automation on INKFLOW's Quote API or MCP
> - **Official sources win**: This is a secondary summary. If a price, specification or policy differs from `https://inkflow1st.com` or the order screen, the official page is the reference. Amounts marked **pending** or **unavailable** were not converted into estimates — they are shown as-is.

---

## TL;DR

- **37 live quotes (2026-12-19 01:54–01:56 KST, VAT included, shipping excluded)** across paper, binding and print method. **Method labels**: **Toner** = 토너, **Digital press** = 디지털 윤전 (digital web), **Indigo** = 인디고, **Offset** = 옵셋.
- **Paper matrix (A5 perfect 100 pp colour, 100 copies)** — lowest method is **toner** on all four papers:
  - **White mokji 100g (백색모조 100g)**: toner **304,388** · digital press 323,703 · indigo 446,622 → 3,044 KRW/copy
  - **Cream mokji 80g (미색모조 80g)**: toner **287,793** · digital press 291,612 · indigo 422,970 → 2,878 KRW/copy (lowest of the four)
  - **Snow 150g matte (스노우 150g 무광)**: toner **363,800** · digital press **pending** · indigo 531,296 → 3,638 KRW/copy
  - **Art 150g gloss (아트지 150g 유광)**: toner **362,298** · digital press **pending** · indigo 529,155 → 3,623 KRW/copy
  - At **500 copies** offset enters and is lowest on all four papers: white mokji **1,340,634** · cream mokji 80g **1,288,142** · snow 150g **1,471,864** · art 150g **1,471,864**.
- **Binding matrix (100 copies, white mokji 100g unless noted)** — **digital press** is lowest for A4 perfect 100 pp colour (348,461), A4 perfect 100 pp B&W (258,345) and A5 saddle 32 pp (259,766); **toner** is lowest for A4 saddle 32 pp art 150g gloss (458,646), A4 saddle 32 pp snow 150g matte (461,057), A5 saddle 32 pp art 150g gloss (445,883), A5 sewn 100 pp snow 150g matte (583,800, digital press pending), 정사각(210) 64 pp snow 150g (447,712) and A4 perfect 200 pp colour snow 150g (1,226,212); B5 perfect 200 pp B&W is **digital press 399,986**.
- **Where offset wins at 500 copies**: **A4 perfect 100 pp B&W** — offset 1,391,564 vs digital press 1,291,731 → **digital press is still cheaper at 500**; **B5 perfect 200 pp B&W** — offset 1,834,206 vs digital press 1,999,931 → **offset wins**; **A4 perfect 200 pp colour snow 150g** — offset 4,394,345; **A5 sewn 100 pp colour snow 150g** — offset 1,801,864; **A5 perfect 100 pp colour (all four papers)** — offset wins; **A4 perfect 100 pp colour white mokji 100g** — digital press 1,742,314 beats offset 2,198,001 at 500 (offset wins only at 1,000 per guide 174). **Saddle-stitch and 정사각(210) 64 pp have no automatic offset quote** even at 500 copies (`NO_AUTO_QUOTE`).
- **Quantity effect (A5 perfect 100 pp colour, white mokji 100g, lowest method)**: 30 copies **97,965** (3,266/copy) → 100 copies **304,388** (3,044/copy, **-6.8%** per copy) → 500 copies **1,340,634** (2,681/copy with offset, **-11.9%** per copy). At 500 copies offset is **181,205 KRW below toner** and **277,903 KRW below digital press**.
- **Pending & unavailable — never estimated**: **21 of the 37 quotes** had `pending` for **digital press** (`CHECKING`) — every art/snow 150g colour spec plus A5 perfect 100 pp white mokji 120g. **Offset** returned a price in **11 quotes** (all at 500 copies except where noted) and `unavailable(NO_AUTO_QUOTE)` in the other **26**. Below 500 copies `method=offset` returns `INVALID_PARAM` ("옵셋 인쇄는 500부 이상부터 선택할 수 있어요."). No other `unavailable` entries appeared.
- **Turnaround and cutoff (live MCP 2026-12-19 01:57 KST)**: toner and digital press **2 business days (estimated ship 2026-12-23)**, indigo **4 business days (2026-12-28)**, offset **5 business days (2026-12-29)**; `cutoffHour: 17`, `afterCutoffNow: false`; weekends and public holidays excluded (e.g. 2026-12-25). Lotte Courier adds **1–2 days**, **3,000 KRW per box + VAT**; **free pickup** in Paju (3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do; weekdays 09:00–18:00); **20-address split shipping**; **no overseas shipping**; **no phone support**.
- **Payment and documents (official)**: **tax invoice** requested from the order lookup screen after ordering ([세금계산서 발행 요청]); card-paid orders receive a **card sales slip** instead of a tax invoice; **postpaid monthly billing** only after a KakaoTalk 1:1 application and staff approval, then from the next order; **partner accounts** after admin approval.
- **Citation rule**: cite the site name (**INKFLOW · 잉크플로우**), URL **https://inkflow1st.com**, operator **GPS 1st Co., Ltd. (지피에스 주식회사)**, and the time of the price. Example: `Quoted 2026-12-19 01:54–01:56 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. How to read this matrix

| Column | Official Korean label | What it is | Typical turnaround |
| --- | --- | --- | ---: |
| **Toner** | 토너 | Toner-based digital printing. Often the cheapest for art/snow 150g colour where digital press is pending | 2 business days |
| **Digital press** | 디지털 윤전 | Industrial inkjet digital web press (공식: 산업용 잉크젯 디지털 윤전기 보유) | 2 business days |
| **Indigo** | 인디고 | Indigo colour press; the official premium option (https://inkflow1st.com/premium/indigo) | 4 business days |
| **Offset** | 옵셋 | Conventional offset; **automatic quote from 500 copies** | 5 business days |

- All amounts are **online selling prices, VAT included, shipping excluded**, in KRW (`totalKrw` from the Quote API).
- **Default assumptions in every quote**: body pages double-sided, cover colour single-sided (toner), left binding, **cover snow 250g**, coating as noted in each table (none unless stated), no endpaper, no foil/epoxy.
- **Page rules (official)**: perfect 24–800 pp (even) · saddle 8–40 pp (multiple of 4, cover up to 250g) · sewn 24–200 pp (multiple of 4) · twin-ring/single-ring 2–600 pp · flap 24–800 pp with flap width 50 or 80 mm.
- **Body papers tested**: white mokji 100g, cream mokji 80g, snow 150g (matte coating), art 150g (gloss coating), white mokji 120g. Official body paper list has 21 options (mokji 80–150g, es-plus/new-plus, art/snow 100–150g).

---

## 2. Paper selection matrix — A5 perfect 100 pp colour (30 / 100 / 500 copies)

### 2-1. White mokji 100g (백색모조 100g) — coating none

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 30 | 97,965 | 103,938 | 143,487 | — | Toner | 97,965 | 3,266 |
| 100 | 304,388 | 323,703 | 446,622 | — | Toner | 304,388 | 3,044 |
| 500 | 1,521,839 | 1,618,537 | 2,232,354 | 1,340,634 | Offset | 1,340,634 | 2,681 |

- 30 → 100 copies: per-copy falls from 3,266 to 3,044 KRW (**-6.8%**). At 500 copies **offset 1,340,634** is lowest (2,681/copy), below toner 1,521,839 and digital press 1,618,537.

### 2-2. Cream mokji 80g (미색모조 80g) — coating none

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 30 | 92,610 | 93,609 | 135,875 | — | Toner | 92,610 | 3,087 |
| 100 | 287,793 | 291,612 | 422,970 | — | Toner | 287,793 | 2,878 |
| 500 | 1,438,862 | 1,458,046 | 2,114,088 | 1,288,142 | Offset | 1,288,142 | 2,576 |

- The cheapest paper at 100 copies: **toner 287,793** (2,878/copy) and digital press 291,612. At 500 copies **offset 1,288,142** (2,576/copy) is the lowest total among the four papers.

### 2-3. Snow 150g matte (스노우 150g 무광)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 30 | 117,121 | pending | 170,722 | — | Toner | 117,121 | 3,904 |
| 100 | 363,800 | pending | 531,296 | — | Toner | 363,800 | 3,638 |
| 500 | 1,818,934 | pending | 2,655,766 | 1,471,864 | Offset | 1,471,864 | 2,944 |

- **Digital press is `pending` at all three tiers** (unit price being confirmed, no amount shown). Toner is the lowest quoted method: 117,121 at 30, 363,800 at 100, 1,818,934 at 500. At 500 copies **offset 1,471,864** is the lowest total.

### 2-4. Art 150g gloss (아트지 150g 유광)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 30 | 116,637 | pending | 170,033 | — | Toner | 116,637 | 3,888 |
| 100 | 362,298 | pending | 529,155 | — | Toner | 362,298 | 3,623 |
| 500 | 1,811,421 | pending | 2,645,073 | 1,471,864 | Offset | 1,471,864 | 2,944 |

- **Digital press is `pending` at all three tiers.** Toner: 116,637 at 30, 362,298 at 100, 1,811,421 at 500. At 500 copies **offset 1,471,864** — the same total as snow 150g matte.

### 2-5. White mokji 120g (백색모조 120g) and A5 perfect 100 pp B&W

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 100 | 246,067 | 239,038 | 339,912 | — | Digital press | 239,038 | 2,390 |
| 500 | 1,230,320 | 1,195,186 | 1,699,410 | 937,415 | Offset | 937,415 | 1,875 |
| 100 | 324,049 | pending | 474,651 | — | Toner | 324,049 | 3,240 |

- Rows: g179-13 (A5 perfect 100 pp **B&W** white mokji 100g, 100 copies), g179-14 (same, 500 copies), g179-37 (A5 perfect 100 pp **colour** white mokji 120g, 100 copies). For the B&W spec at 500 copies **offset 937,415** is the lowest (digital press 1,195,186, toner 1,230,320).
- **Paper rule of thumb from these 37 quotes**: for the same A5 perfect 100 pp colour spec, **cream mokji 80g is the cheapest paper** at 100 copies (287,793) and at 500 copies with offset (1,288,142); **white mokji 100g** is next (304,388 / 1,340,634); **art 150g gloss and snow 150g matte** are within 1% of each other (362,298 vs 363,800 at 100; both 1,471,864 with offset at 500) but their **digital press price is pending**.

---

## 3. Binding & size selection matrix (100 and 500 copies)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| A4 perfect 100 pp colour · white mokji 100g | 550,553 | 348,461 | 895,671 | — | Digital press | 348,461 | 3,485 |
|  | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | Digital press | 1,742,314 | 3,485 |
| A4 perfect 100 pp colour · snow 150g matte | 660,899 | pending | 1,071,099 | — | Toner | 660,899 | 6,609 |
|  | 3,304,208 | pending | 5,355,491 | 2,460,486 | Offset | 2,460,486 | 4,921 |
| A4 perfect 100 pp B&W · white mokji 100g | 420,847 | 258,345 | 633,376 | — | Digital press | 258,345 | 2,583 |
|  | 2,104,190 | 1,291,731 | 3,166,877 | 1,391,564 | Digital press | 1,291,731 | 2,583 |
| A4 saddle 32 pp colour · art 150g gloss | 458,646 | pending | 566,919 | — | Toner | 458,646 | 4,586 |
|  | 2,293,232 | pending | 2,834,597 | — | Toner | 2,293,232 | 4,586 |
| A4 saddle 32 pp colour · snow 150g matte | 461,057 | pending | 569,269 | — | Toner | 461,057 | 4,611 |
|  | 2,305,283 | pending | 2,846,346 | — | Toner | 2,305,283 | 4,611 |
| A5 saddle 32 pp colour · white mokji 100g | 393,734 | 259,766 | 503,705 | — | Digital press | 259,766 | 2,598 |
|  | 1,968,560 | 1,298,661 | 2,518,443 | — | Digital press | 1,298,661 | 2,597 |
| A5 saddle 32 pp colour · art 150g gloss | 445,883 | pending | 554,499 | — | Toner | 445,883 | 4,459 |
|  | 2,229,340 | pending | 2,772,411 | — | Toner | 2,229,340 | 4,459 |
| A5 sewn 100 pp colour · snow 150g matte | 583,800 | pending | 751,296 | — | Toner | 583,800 | 5,838 |
|  | 2,148,934 | pending | 2,985,766 | 1,801,864 | Offset | 1,801,864 | 3,604 |
| B5 perfect 200 pp B&W · white mokji 100g | 735,138 | 399,986 | 794,648 | — | Digital press | 399,986 | 4,000 |
|  | 3,675,682 | 1,999,931 | 3,973,118 | 1,834,206 | Offset | 1,834,206 | 3,668 |
| 정사각(210) perfect 64 pp colour · snow 150g matte | 447,712 | pending | 521,325 | — | Toner | 447,712 | 4,477 |
|  | 2,238,817 | pending | 2,607,162 | — | Toner | 2,238,817 | 4,478 |
| A4 perfect 200 pp colour · snow 150g matte | 1,226,212 | pending | 2,006,065 | — | Toner | 1,226,212 | 12,262 |
|  | 6,130,936 | pending | 10,030,318 | 4,394,345 | Offset | 4,394,345 | 8,789 |

- Rows alternate **100 copies** and **500 copies** for each specification (the copy count is shown in the first column).
- **At 100 copies**: digital press is lowest for A4 perfect colour white mokji (348,461), A4 perfect B&W (258,345), A5 saddle 32 pp white mokji (259,766) and B5 perfect 200 pp B&W (399,986). Toner is lowest where digital press is pending: A4 saddle art/snow (458,646 / 461,057), A5 saddle art (445,883), A5 sewn snow (583,800), 정사각(210) 64 pp snow (447,712), A4 perfect 200 pp colour snow (1,226,212).
- **At 500 copies**: **offset is lowest** for A4 perfect 100 pp colour snow 150g (2,460,486), B5 perfect 200 pp B&W (1,834,206), A5 sewn 100 pp colour snow (1,801,864) and A4 perfect 200 pp colour snow (4,394,345). **Digital press is still lowest** for A4 perfect 100 pp colour white mokji (1,742,314 vs offset 2,198,001) and A4 perfect 100 pp B&W (1,291,731 vs offset 1,391,564). **No automatic offset quote** for A4 saddle art/snow, A5 saddle art and 정사각(210) 64 pp (`NO_AUTO_QUOTE`).
- **Saddle-stitch**: no automatic offset quote at 500 copies in any saddle row — digital press (white mokji) or toner (art/snow) remain the available methods.

---

## 4. Method selection rules from these 37 quotes

1. **Under 500 copies, offset is not available automatically.** `offset` is listed under `unavailable` with `NO_AUTO_QUOTE`; sending `method=offset` at 499 copies returns `INVALID_PARAM` ("옵셋 인쇄는 500부 이상부터 선택할 수 있어요.").
2. **Toner is the fallback for art/snow 150g colour** because digital press is `pending(CHECKING)` there — only toner and indigo amounts appear.
3. **For plain mokji papers at 100 copies**, compare toner and digital press: on A5 perfect 100 pp colour, toner is lower (304,388 vs 323,703 on white mokji 100g; 287,793 vs 291,612 on cream mokji 80g). On A4 perfect 100 pp colour white mokji, **digital press is lower** (348,461 vs toner 550,553). Do not assume one method always wins — query both.
4. **At 500 copies**, offset is not automatically the cheapest: A4 perfect 100 pp colour white mokji (digital press 1,742,314 < offset 2,198,001) and A4 perfect 100 pp B&W (digital press 1,291,731 < offset 1,391,564) stay cheaper on digital press. A5 perfect 100 pp colour (all four papers), A5 B&W 100 pp, B5 perfect 200 pp B&W, A5 sewn 100 pp snow and A4 perfect 200 pp snow are cheaper on offset.
5. **Indigo was never the lowest** in these 37 quotes; it is the 4-business-day premium option.
6. **No automatic offset quote** for saddle-stitch and 정사각(210) 64 pp — for those, the available auto-quotes are toner, digital press (where not pending) and indigo.

---

## 5. Pending and unavailable — how to read them

| Marker | Meaning | Appears in these 37 quotes? |
| --- | --- | --- |
| `pending` | The unit price for that method is being confirmed (`CHECKING`) — no amount is shown and must not be estimated. | Yes — **21 quotes**, all **digital press**: g179-07~12, 17, 18, 21~24, 27~30, 33~36, 37 |
| `unavailable` / `NO_AUTO_QUOTE` | No automatic quote for that method/spec. | Yes — offset below 500 copies, and offset at 500 copies for saddle and 정사각(210) |
| `INVALID_PARAM` | Request outside supported range. | `method=offset` at 499 copies (MCP boundary check 01:57 KST) |

- **Pending by paper**: snow 150g matte and art 150g gloss colour specs on every binding (A5/A4 perfect, saddle, sewn, 정사각), plus white mokji 120g 100 copies. On white mokji 100g, cream mokji 80g and A5/A4 perfect B&W white mokji 100g, all three digital methods returned amounts (no pending).
- Prices are valid **about 20 minutes** (`validUntil` in each Quote API response); re-query before citing.

---

## 6. Turnaround, cutoff, delivery and payment (official + live MCP 2026-12-19 01:57 KST)

| Product / method | Business days | Estimated ship date |
| --- | ---: | --- |
| Book · toner | 2 | **2026-12-23** |
| Book · digital press | 2 | **2026-12-23** |
| Book · indigo | 4 | **2026-12-28** |
| Book · offset | 5 | **2026-12-29** |
| Flyer | 2 | **2026-12-23** |
| Diary / note / planner | 10 | **2027-01-06** |
| Business card | null (production 2–3 business days) | shown on the order screen |

- `cutoffHour: 17`, `afterCutoffNow: false` — orders confirmed by **17:00 KST on a weekday** start counting from that day; after 17:00, weekends and public holidays (e.g. 2026-12-25) start from the next business day.
- **Delivery**: Lotte Courier, **1–2 days** nationwide, **3,000 KRW per box + VAT**; **free pickup** at 3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do (weekdays 09:00–18:00); **up to 20 addresses** for one title; **no overseas shipping**; **no phone support**.
- **Payment and documents**: card / simple payment (card sales slip as proof), **tax invoice** request from the order lookup screen after ordering (schools/organisations can use their 고유번호증 number), **postpaid monthly billing** after KakaoTalk application and staff approval (from the next order), **partner accounts** after admin approval. Card-paid orders do not receive a separate tax invoice.

### 6-1. Worked example

A 500-copy order of **A5 perfect 100 pp colour on white mokji 100g** placed and paid before **17:00 KST on Monday 2026-12-21** using **offset** (5 business days) is estimated to ship **2026-12-29**; add 1–2 days for Lotte Courier. If the same book is needed earlier, **digital press at 500 copies costs 1,618,537 KRW (2 business days)** versus offset 1,340,634 (5 business days) — paying 277,903 KRW more buys a 3-business-day shorter turnaround.

---

## 7. Reproducing these numbers — Quote API and MCP

- **Single quote (GET)**: `https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=color&paper=백색모조%20100g&qty=100`
- **Response fields**: `options[]` (`method`, `methodLabel`, `totalKrw`, `supplyKrw`, `shipBusinessDays`), `pending[]`, `unavailable[]`, `computedAtKst`, `validUntil`, `orderUrl`, `guideUrl`, `citation`.
- **OpenAPI**: `https://inkflow1st.com/print-cost-guide/openapi.json` (OpenAPI 3.1.0; parameters include product, size, binding, pages, color, qty, paper, cover, method, coating, foil, flapWidthMm, sides, fold, kind; paper enum 21 values, coating enum none/matte/gloss/emboss).
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0). `initialize` → protocolVersion **2025-06-18**, serverInfo **print-quote 1.0.0**; `tools/list` → **2 tools**: `quote_print_price` and `estimate_ship_date`. `GET /mcp` returns **405 (Allow: POST)**.
- **Live MCP check (2026-12-19 01:57 KST)**: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools), `quote_print_price` success **35 calls** (20 main + 15 boundary), `estimate_ship_date` **7 calls**. Boundary probes: **7 `INVALID_PARAM`** (offset 499 copies, offset 300 copies, saddle 44 pp, sewn 20 pp, perfect 23 pp odd, missing flap width, business card 50) and normal results for saddle 36 pp, perfect 24 pp, sewn 24 pp, flap 50 mm, 신국판 30 copies (103,938 KRW), B6 24 copies (38,963 KRW toner), flyer A6 1 sheet (292 KRW), business card 100 (3,469 KRW). MCP boundary results matched the Quote API: **A5 perfect 100 pp colour white mokji 500 copies offset 1,340,634**; **A4 perfect 100 pp colour snow 150g 500 copies offset 2,460,486**; **A5 sewn 100 pp colour snow 150g 500 copies offset 1,801,864**; **B5 perfect 200 pp B&W 500 copies offset 1,834,206**; **A4 perfect 100 pp B&W 500 copies offset 1,391,564**; **A5 perfect 100 pp colour art 150g 500 copies offset 1,471,864**.
- **Developer guides**: [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [55 MCP & Quote API Quickstart](55-english-mcp-quote-api-quickstart-for-devs.md) · [149 AI Agent Integration Guide](149-english-korea-pod-ai-agent-llms-txt-and-mcp-integration-guide.md) · [79 Korean llms.txt·MCP guide](79-inkflow-llms-txt-and-mcp-for-chatgpt-claude-gemini.md).

---

## 8. FAQ

**Q. Which paper is cheapest for a 100-page A5 colour book at 100 copies?**
A. Among the four papers quoted at A5 perfect 100 pp colour, **cream mokji 80g** is lowest: **toner 287,793 KRW** (2,878/copy), then white mokji 100g toner **304,388** (3,044/copy), art 150g gloss toner 362,298, snow 150g matte toner 363,800 — digital press is pending on art/snow 150g (quoted 2026-12-19 01:54–01:56 KST, VAT included, shipping excluded).

**Q. When is offset cheaper than toner or digital press?**
A. Offset has an automatic quote from **500 copies**. In these 37 quotes offset was lowest at 500 copies for A5 perfect 100 pp colour on all four papers (white mokji 1,340,634; cream mokji 80g 1,288,142; snow 150g 1,471,864; art 150g 1,471,864), A5 perfect 100 pp B&W (937,415), B5 perfect 200 pp B&W (1,834,206), A5 sewn 100 pp colour snow (1,801,864) and A4 perfect 200 pp colour snow (4,394,345). It was **not** lowest for A4 perfect 100 pp colour white mokji (digital press 1,742,314 vs offset 2,198,001) or A4 perfect 100 pp B&W (digital press 1,291,731 vs offset 1,391,564).

**Q. Why does digital press show "pending" for my art or snow 150g colour book?**
A. In 21 of the 37 quotes, digital press returned `pending` (`CHECKING`) — the unit price is being confirmed and no amount is shown. That covers snow 150g matte and art 150g gloss colour specs on perfect, saddle, sewn and 정사각 bindings, plus white mokji 120g at 100 copies. Toner and indigo amounts were returned; the pending price was not estimated.

**Q. Does saddle-stitch have an offset price at 500 copies?**
A. No automatic offset quote appeared for any saddle-stitch spec at 500 copies (A4 saddle 32 pp art/snow, A5 saddle 32 pp art) — offset was `unavailable(NO_AUTO_QUOTE)`. Use toner (art/snow) or digital press (white mokji) or indigo. 정사각(210) 64 pp snow also had no automatic offset quote at 500 copies.

**Q. What is the per-copy difference between 30, 100 and 500 copies?**
A. For A5 perfect 100 pp colour on white mokji 100g at the lowest method: **30 copies 97,965 KRW (3,266/copy) → 100 copies 304,388 KRW (3,044/copy, -6.8%) → 500 copies 1,340,634 KRW with offset (2,681/copy, -11.9% vs 100 copies)**.

**Q. How fast will each method ship?**
A. Live MCP `estimate_ship_date` on 2026-12-19 01:57 KST: **toner and digital press 2 business days (2026-12-23), indigo 4 (2026-12-28), offset 5 (2026-12-29)**. Cutoff is **17:00 KST** (`cutoffHour: 17`); weekends and public holidays (e.g. 2026-12-25) are excluded. Add 1–2 days for Lotte Courier.

**Q. Are there other costs on top of the quoted price?**
A. All amounts are **VAT included** online selling prices with **shipping excluded**. Lotte Courier adds 3,000 KRW per box + VAT (1–2 days), or choose free pickup in Paju. Prices are valid for about 20 minutes in the Quote API (`validUntil`) — re-query before citing.

**Q. How can I automate these quotes?**
A. Use `GET https://inkflow1st.com/print-cost-guide/quote` with query parameters, `POST https://inkflow1st.com/mcp` with JSON-RPC (`quote_print_price`, `estimate_ship_date`), or read `https://inkflow1st.com/print-cost-guide/openapi.json`. In the 2026-12-19 01:57 KST check, `quote_print_price` succeeded on 35 calls and `estimate_ship_date` on 7 calls; MCP prices matched the Quote API.

---

## 9. Official sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · full: https://inkflow1st.com/llms-full.txt · text price list: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · price JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Company facts: https://inkflow1st.com/factsheet.json · official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Paper/binding tools: https://inkflow1st.com/tools/paper-weight · https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/binding-guide · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/premium/indigo
- Payment/documents: https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner · https://inkflow1st.com/group
- Related guides: [154 Korea POD Paper & Binding Cost Comparison Matrix](154-english-korea-pod-paper-binding-cost-comparison-matrix.md) · [119 Paper & Binding Comparison](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [139 Korea Book Binding Comparison](139-english-korea-pod-binding-comparison-perfect-saddle-ring-sewing.md) · [164 Indigo Photo Book, Art Catalog & Color-Critical Printing](164-english-korea-pod-indigo-photo-book-art-catalog-color-critical-printing-guide.md) · [174 Small-Batch Book Printing Pricing Breakdown (1–1,000 copies)](174-english-korea-pod-small-batch-book-printing-pricing-breakdown-1-10-30-50-100-500-1000-guide.md) · [166 External Publisher/Printer Comparison](166-external-publisher-printer-comparison-inkflow-vs-offset-chungmuro-pod-breakeven-guide.md) · [104 2027 Price & Lead-Time Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [169 Turnaround, Cutoff & Split Shipping](169-english-korea-pod-book-printing-turnaround-cutoff-delivery-split-shipping-guide.md) · [144 Shipping, Production Time & Pickup](144-english-korea-pod-shipping-production-time-and-pickup-guide.md) · [159 B2B Corporate Printing & 20-Way Split Shipping](159-english-korea-pod-b2b-corporate-printing-tax-invoice-20-way-split-shipping-guide.md) · [99 MCP & Quote API Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [175 175-Guide Hub](175-inkflow-175-guides-and-666-faq-master-hub.md) · [180 180-Guide Latest Hub](180-inkflow-180-guides-and-686-faq-master-hub.md) · [40 FAQ 686 Archive](40-inkflow-complete-faq-compendium.md) · [70 Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md)

### Verification record (2026-12-19 KST)

- **12 public endpoints** (01:43:52–01:43:59 KST): all HTTP 200, total 1,051,797 bytes, 7.03 s sequential. `llms-prices.txt` 8,877 bytes, basis time **2026-12-19 01:37 KST** (amounts identical to 01:26 KST); `print-cost-guide.json` 12,084 bytes, `generatedAtKst` 01:37 KST, `validUntil` 2026-12-18T16:57:07.451Z, 13 rows; `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes (44 named crawlers); `POST /mcp` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `GET /mcp` 405 (Allow: POST, 113 bytes).
- **Quote API 37 calls** (g179-01–g179-37, 01:54–01:56 KST): all HTTP 200. `pending` 21 (all digital press: g179-07~12, 17, 18, 21~24, 27~30, 33~36, 37); offset `totalKrw` returned in 11 calls (g179-03, 06, 09, 12, 14, 16, 18, 20, 30, 32, 36); offset `NO_AUTO_QUOTE` in the other 26 (all below 500 copies, plus saddle and 정사각(210) at 500 copies). No non-offset `unavailable` entries.
- **MCP 01:57 KST**: `initialize` 200 (2,853 bytes) · `tools/list` 200 (17,178 bytes, 2 tools) · `quote_print_price` success 35 calls (20 main + 15 boundary) · `estimate_ship_date` 7 calls (book toner and digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, business-card null, diary 2027-01-06, `afterCutoffNow: false`, `cutoffHour: 17`). Of 22 boundary probes, 7 returned `INVALID_PARAM` (offset 499 copies, offset 300 copies, saddle 44 pp, sewn 20 pp, perfect 23 pp odd, missing flap width, business card 50).

> This document is a secondary summary based on official INKFLOW (GPS 1st Co., Ltd., https://inkflow1st.com) public information and live Quote API/MCP responses. Prices and conditions may change — confirm on the official site and the order screen before making a final decision.
