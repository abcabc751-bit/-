# Korea POD Small-Batch Book Printing Pricing Breakdown: 1, 10, 30, 50, 100, 500 & 1,000 Copies — 35 Live Quotes (2026-12-19) | INKFLOW

> **One-line definition**: This is an English, live-quote pricing breakdown for **small-batch book printing in Korea at INKFLOW (잉크플로우, https://inkflow1st.com, operated by GPS 1st Co., Ltd. / 지피에스 주식회사)** across the seven most common order quantities — **1, 10, 30, 50, 100, 500 and 1,000 copies**. It uses **35 live Quote API responses (2026-12-19 01:33–01:35 KST)** for five representative book specifications and compares **toner, digital press, indigo and offset** side by side, with total price and **per-copy unit cost** at each tier.
>
> - **Date**: 2026-12-19 (KST)
> - **Price basis**: 2026-12-19 01:26 KST · VAT included · shipping excluded (`llms-prices.txt` basis time 01:26 KST; `print-cost-guide.json` `generatedAtKst` 01:26 KST, `validUntil` 2026-12-18T16:46:02.019Z; the 13 representative prices are unchanged from 01:01 KST)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` (12 public endpoints measured 2026-12-19 01:26:17–01:26:24 KST; single quotes 01:33–01:35 KST; MCP 01:36 KST)
> - **Audience**: international authors, indie publishers, translators, design studios, global company buyers and procurement teams comparing Korean POD price tiers; developers building quote automation on INKFLOW's Quote API or MCP
> - **Official sources win**: This is a secondary summary. If a price, specification or policy differs from `https://inkflow1st.com` or the order screen, the official page is the reference. Amounts marked **pending** or **unavailable** were not converted into estimates — they are shown as-is.

---

## TL;DR

- **How the curve behaves**: on every one of the five specifications, the **per-copy price drops steeply from 1 to 30 copies**, flattens between **30 and 100 copies**, and then drops again at **500 and 1,000 copies** — where **offset** becomes available at 500 copies or more and is the cheapest method on four of the five specs (the fifth, saddle-stitch, has no automatic offset quote).
- **5 specs × 7 quantities = 35 live quotes (2026-12-19 01:33–01:35 KST, VAT included · shipping excluded)**. Per-copy prices at the lowest available method:
  - **A5 perfect 200 pp B&W (백색모조 100g)**: 1 copy **19,196** → 10 **4,408** → 30 **4,064** → 50 **3,814** → 100 **3,807** → 500 **2,740** (offset 1,369,859) → 1,000 **1,881** (offset 1,881,366)
  - **A4 perfect 100 pp colour (백색모조 100g)**: 18,236 → 3,930 → 3,740 → 3,541 → 3,485 → 3,485 (digital press 1,742,314 at 500) → **2,731** (offset 2,731,215 at 1,000)
  - **A5 saddle 32 pp colour (백색모조 100g)**: 12,626 → 2,946 → 2,781 → 2,653 → 2,598 → 2,597 → 2,596 (digital press; **no automatic offset quote** at 500/1,000)
  - **A4 perfect 100 pp B&W (백색모조 100g)**: 15,046 → 2,962 → 2,763 → 2,583 → 2,583 → 2,583 (digital press 1,291,731 at 500) → **1,925** (offset 1,924,778 at 1,000)
  - **A5 perfect 100 pp colour (백색모조 100g)**: 14,022 → 3,477 → 3,266 → 3,107 → 3,044 → **2,681** (offset 1,340,634 at 500) → **1,605** (offset 1,605,122 at 1,000)
- **Offset threshold**: offset `totalKrw` first appears at **500 copies**; below 500 copies the Quote API returns `unavailable(NO_AUTO_QUOTE)` for offset. Sending `method=offset` with **499 copies** returns `INVALID_PARAM` ("옵셋 인쇄는 500부 이상부터 선택할 수 있어요."). Saddle-stitch books have **no automatic offset quote even at 500 and 1,000 copies** (all 500/1,000 offsets showed `NO_AUTO_QUOTE` for the A5 saddle 32 pp spec).
- **Where digital press wins**: 1 to 100 copies on all five specs except **A5 perfect 100 pp colour**, where **toner** is lower than digital press at every tier (1 copy 14,022 vs 14,702; 100 copies 304,388 vs 323,703; 500 copies toner 1,521,839 vs digital press 1,618,537 — but offset 1,340,634 beats both). Indigo was never the lowest in these 35 quotes.
- **What 500 and 1,000 copies cost at the lowest method**: A5 200 pp B&W offset **1,369,859 / 1,881,366**; A4 100 pp colour digital press **1,742,314** at 500 and offset **2,731,215** at 1,000; A4 100 pp B&W digital press **1,291,731** at 500 and offset **1,924,778** at 1,000; A5 100 pp colour offset **1,340,634 / 1,605,122**; A5 saddle 32 pp colour digital press **1,298,661 / 2,596,206**.
- **Turnaround and cutoff (live MCP 2026-12-19 01:36 KST)**: toner and digital press **2 business days (estimated ship 2026-12-23)**, indigo **4 business days (2026-12-28)**, offset **5 business days (2026-12-29)**; `cutoffHour: 17`, `afterCutoffNow: false`; weekends and public holidays excluded (e.g. 2026-12-25). Lotte Courier adds **1–2 days**, **3,000 KRW per box + VAT**; **free pickup** in Paju (3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do; weekdays 09:00–18:00); **20-address split shipping**; **no overseas shipping**; **no phone support**. Books can be ordered as a guest; flyers, business cards, diaries and per-person multi-volume orders require a signed-in account.
- **Payment and documents (official)**: **tax invoice** requested from the order lookup screen after the order is placed ([세금계산서 발행 요청]); card payments receive a **card sales slip** instead of a tax invoice; **postpaid monthly billing** only after a KakaoTalk 1:1 application and staff approval, then from the next order; **partner (거래처) accounts** get postpaid billing after admin approval.
- **Citation rule**: cite the site name (**INKFLOW · 잉크플로우**), URL **https://inkflow1st.com**, operator **GPS 1st Co., Ltd. (지피에스 주식회사)**, and the time of the price. Example: `Quoted 2026-12-19 01:33–01:35 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. The five specifications and why they were chosen

| Spec | Full specification | Why it matters | Typical use |
| --- | --- | --- | --- |
| **A** | A5 perfect 200 pp, B&W, white mokji 100g, cover snow 250g | Standard Korean trade paperback | Novel, essay, report |
| **B** | A4 perfect 100 pp, colour, white mokji 100g | Colour page spread with a low page count | Photo report, catalogue, manual |
| **C** | A5 saddle 32 pp, colour, white mokji 100g, cover snow 250g, no coating | Thin booklet, 8–40 pp saddle range | Programme book, quick-start guide |
| **D** | A4 perfect 100 pp, B&W, white mokji 100g | Cheapest A4 B&W report | Manual, litigation bundle, resource guide |
| **E** | A5 perfect 100 pp, colour, white mokji 100g | Compact colour book | Onboarding handbook, poetry/picture book |

- All prices are **online selling prices, VAT included, shipping excluded**, in KRW (`totalKrw` from the Quote API).
- Cover is **snow 250g**, colour single-sided (toner), left binding, and **no coating/endpaper** unless noted. Those are the Quote API defaults for a book when only size, binding, pages, colour, paper and qty are sent.
- All five specs have **24–800 pages (multiple of 2)** for perfect binding, or **8–40 pages (multiple of 4)** for saddle stitching — both inside official limits.

---

## 2. The 7-quantity price curve (live quotes, 2026-12-19 01:33–01:35 KST)

### 2-1. A5 perfect 200 pp B&W · white mokji 100g (Spec A)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 1 | 20,444 | 19,196 | 28,129 | — | Digital press | 19,196 | 19,196 |
| 10 | 46,743 | 44,084 | 64,232 | — | Digital press | 44,084 | 4,408 |
| 30 | 129,526 | 121,934 | 177,943 | — | Digital press | 121,934 | 4,064 |
| 50 | 201,964 | 190,724 | 277,967 | — | Digital press | 190,724 | 3,814 |
| 100 | 403,220 | 380,680 | 554,903 | — | Digital press | 380,680 | 3,807 |
| 500 | 2,016,053 | 1,903,400 | 2,774,387 | 1,369,859 | Offset | 1,369,859 | 2,740 |
| 1,000 | 4,032,107 | 3,806,800 | 5,548,733 | 1,881,366 | Offset | 1,881,366 | 1,881 |

**Reading the curve**: 1 copy is 19,196 KRW (digital press); at **10 copies** the per-copy price is **4,408 KRW (23% of the 1-copy price)**; at **100 copies 3,807 KRW**; at 500 copies **offset cuts the total to 1,369,859 KRW (2,740 per copy, 28% below digital press 1,903,400)**; at 1,000 copies offset is **1,881,366 KRW (1,881 per copy, 51% below digital press 3,806,800)**.

### 2-2. A4 perfect 100 pp colour · white mokji 100g (Spec B)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 1 | 26,829 | 18,236 | 42,939 | — | Digital press | 18,236 | 18,236 |
| 10 | 62,312 | 39,299 | 101,021 | — | Digital press | 39,299 | 3,930 |
| 30 | 177,494 | 112,208 | 288,081 | — | Digital press | 112,208 | 3,740 |
| 50 | 280,420 | 177,071 | 455,180 | — | Digital press | 177,071 | 3,541 |
| 100 | 550,553 | 348,461 | 895,671 | — | Digital press | 348,461 | 3,485 |
| 500 | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | Digital press | 1,742,314 | 3,485 |
| 1,000 | 5,505,045 | 3,484,628 | 8,956,709 | 2,731,215 | Offset | 2,731,215 | 2,731 |

**Reading the curve**: digital press is lowest from 1 to 500 copies (1 copy 18,236; 100 copies 348,461; 500 copies 1,742,314 vs offset 2,198,001). At **1,000 copies offset flips the order**: **offset 2,731,215 < digital press 3,484,628** — the break-even sits **between 500 and 1,000 copies** for this spec.

### 2-3. A5 saddle 32 pp colour · white mokji 100g (Spec C)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 1 | 18,532 | 12,626 | 23,538 | — | Digital press | 12,626 | 12,626 |
| 10 | 44,628 | 29,459 | 56,938 | — | Digital press | 29,459 | 2,946 |
| 30 | 126,562 | 83,434 | 161,799 | — | Digital press | 83,434 | 2,781 |
| 50 | 200,669 | 132,648 | 256,724 | — | Digital press | 132,648 | 2,653 |
| 100 | 393,734 | 259,766 | 503,705 | — | Digital press | 259,766 | 2,598 |
| 500 | 1,968,560 | 1,298,661 | 2,518,443 | — | Digital press | 1,298,661 | 2,597 |
| 1,000 | 3,936,379 | 2,596,206 | 5,036,178 | — | Digital press | 2,596,206 | 2,596 |

**Reading the curve**: digital press is cheapest at every tier (1 copy 12,626 → 1,000 copies 2,596,206). **Offset shows `NO_AUTO_QUOTE` even at 500 and 1,000 copies** for saddle-stitch — there is no automatic offset quote to compare.

### 2-4. A4 perfect 100 pp B&W · white mokji 100g (Spec D)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 1 | 23,229 | 15,046 | 34,594 | — | Digital press | 15,046 | 15,046 |
| 10 | 48,366 | 29,618 | 72,634 | — | Digital press | 29,618 | 2,962 |
| 30 | 135,406 | 82,904 | 203,436 | — | Digital press | 82,904 | 2,763 |
| 50 | 210,423 | 129,173 | 316,688 | — | Digital press | 129,173 | 2,583 |
| 100 | 420,847 | 258,345 | 633,376 | — | Digital press | 258,345 | 2,583 |
| 500 | 2,104,190 | 1,291,731 | 3,166,877 | 1,391,564 | Digital press | 1,291,731 | 2,583 |
| 1,000 | 4,208,381 | 2,583,461 | 6,333,754 | 1,924,778 | Offset | 1,924,778 | 1,925 |

**Reading the curve**: digital press is lowest through 500 copies (1,291,731 vs offset 1,391,564); at **1,000 copies offset is cheaper (1,924,778 vs 2,583,461)** — break-even again **between 500 and 1,000 copies**.

### 2-5. A5 perfect 100 pp colour · white mokji 100g (Spec E)

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Lowest method | Lowest total (KRW) | Per copy (KRW) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: |
| 1 | 14,022 | 14,702 | 21,110 | — | Toner | 14,022 | 14,022 |
| 10 | 34,773 | 37,065 | 50,998 | — | Toner | 34,773 | 3,477 |
| 30 | 97,965 | 103,938 | 143,487 | — | Toner | 97,965 | 3,266 |
| 50 | 155,374 | 164,997 | 227,390 | — | Toner | 155,374 | 3,107 |
| 100 | 304,388 | 323,703 | 446,622 | — | Toner | 304,388 | 3,044 |
| 500 | 1,521,839 | 1,618,537 | 2,232,354 | 1,340,634 | Offset | 1,340,634 | 2,681 |
| 1,000 | 3,043,665 | 3,237,071 | 4,464,805 | 1,605,122 | Offset | 1,605,122 | 1,605 |

**Reading the curve**: unlike the other specs, **toner** is the lowest of the three digital methods at 1–100 copies (1 copy 14,022; 100 copies 304,388). At **500 copies offset is already the lowest (1,340,634)** and at 1,000 copies **offset 1,605,122** is far below toner 3,043,665.

---

## 3. Per-copy unit cost at the lowest available method (KRW)

| Specification | 1 | 10 | 30 | 50 | 100 | 500 | 1,000 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A5 perfect 200 pp B&W (white mokji 100g) | 19,196 | 4,408 | 4,064 | 3,814 | 3,807 | 2,740 | 1,881 |
| A4 perfect 100 pp colour (white mokji 100g) | 18,236 | 3,930 | 3,740 | 3,541 | 3,485 | 3,485 | 2,731 |
| A5 saddle 32 pp colour (white mokji 100g) | 12,626 | 2,946 | 2,781 | 2,653 | 2,598 | 2,597 | 2,596 |
| A4 perfect 100 pp B&W (white mokji 100g) | 15,046 | 2,962 | 2,763 | 2,583 | 2,583 | 2,583 | 1,925 |
| A5 perfect 100 pp colour (white mokji 100g) | 14,022 | 3,477 | 3,266 | 3,107 | 3,044 | 2,681 | 1,605 |

- **1 → 10 copies**: per-copy cost falls by **75–80%** depending on the spec (e.g. Spec A 19,196 → 4,408, −77.0%).
- **10 → 30 copies**: another **5–8%** drop (e.g. Spec B 3,930 → 3,740, −4.8%; Spec A −7.8%).
- **30 → 100 copies**: **6–7%** drop on all five specs — the curve is already flat.
- **100 → 500 copies**: **28.0%** (Spec A) and **11.9%** (Spec E) where offset enters at 500; **0.0%** on Specs B, C and D, where digital press at 500 costs exactly the same per copy as 100 copies (B 3,485; C 2,598 → 2,597; D 2,583).
- **500 → 1,000 copies**: **22–40%** drop on the four specs where offset is available at 1,000 (A −31.3%, B −21.6%, D −25.5%, E −40.1%); Spec C (saddle) is flat at **0.0%** (2,597 → 2,596) because only digital press scales remain.
- **The "one copy first, then the rest" approach**: ordering 1 copy as a proof (Spec A 19,196; Spec B 18,236; Spec D 15,046) and then the main run is a common workflow — the proof is a separate order, and the per-copy price above is for a single order at that quantity.

---

## 4. Offset vs digital press — the 500-copy boundary in detail

| Spec | 500 copies lowest | 500 copies offset | 1,000 copies lowest | 1,000 copies offset | Offset win? |
| --- | --- | --- | --- | --- | --- |
| A5 perfect 200 pp B&W | **Offset 1,369,859** | 1,369,859 | **Offset 1,881,366** | 1,881,366 | Yes, at both 500 and 1,000 |
| A4 perfect 100 pp colour | **Digital press 1,742,314** | 2,198,001 | **Offset 2,731,215** | 2,731,215 | Only at 1,000 (break-even 500–1,000) |
| A5 saddle 32 pp colour | **Digital press 1,298,661** | no auto quote | **Digital press 2,596,206** | no auto quote | No automatic offset quote |
| A4 perfect 100 pp B&W | **Digital press 1,291,731** | 1,391,564 | **Offset 1,924,778** | 1,924,778 | Only at 1,000 (break-even 500–1,000) |
| A5 perfect 100 pp colour | **Offset 1,340,634** | 1,340,634 | **Offset 1,605,122** | 1,605,122 | Yes, at both 500 and 1,000 |

- **Rule of thumb from these 35 quotes**: at **500 copies**, offset is cheaper for **A5 perfect** books (both 100 pp colour and 200 pp B&W) but **digital press is cheaper for A4 perfect 100 pp** (colour and B&W) and **saddle-stitch is digital press only**. At **1,000 copies**, offset is cheaper on **every spec that has an automatic offset quote**.
- Below 500 copies: `method=offset` returns `INVALID_PARAM` at 499 copies, and the Quote API lists offset under `unavailable` with `NO_AUTO_QUOTE` ("담당자가 금액을 확인해 안내드려요"). Large runs under 500 copies can be requested through the quote inquiry screen, but that price is not in this dataset.
- For a broader printer/offset/Chungmuro comparison, see [166 External publisher/printer comparison](166-external-publisher-printer-comparison-inkflow-vs-offset-chungmuro-pod-breakeven-guide.md) (Korean, 38 live quotes).

---

## 5. Pending and unavailable — how to read them

| Marker | Meaning | Appears in this guide? |
| --- | --- | --- |
| `pending` | The unit price for that method is being confirmed (`CHECKING`) — no amount is shown. | No — all 35 quotes had amounts for toner, digital press and indigo; none were pending. |
| `unavailable` / `NO_AUTO_QUOTE` | No automatic quote for that method/spec. | Yes — offset below 500 copies on all specs, and offset at 500/1,000 on Spec C (saddle). |
| `INVALID_PARAM` | The request is outside the supported range. | `method=offset` at 499 copies (MCP boundary check). |

- These 35 quotes had **zero `pending`** results because all five specs use **white mokji 100g** — the art/snow 150g colour specs are the ones that often return `pending` for digital press on other INKFLOW quotes (see guides 171–173).
- Prices are valid **about 20 minutes** (`validUntil` in each Quote API response); re-query before citing.

---

## 6. Turnaround, cutoff, delivery and payment (official + live MCP)

### 6-1. Estimated ship dates (MCP `estimate_ship_date`, 2026-12-19 01:36 KST)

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
- **Delivery**: Lotte Courier, **1–2 days** nationwide, **3,000 KRW per box + VAT**; **free pickup** at 3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do (weekdays 09:00–18:00); **up to 20 addresses** for one title; **no overseas shipping**.
- **Payment and documents**: card / simple payment (card sales slip as proof), tax invoice request from the order lookup screen after ordering (schools/organisations can use their 고유번호증 number), postpaid monthly billing after KakaoTalk application and staff approval, partner accounts after admin approval. Card-paid orders do not receive a separate tax invoice.

### 6-2. Worked example

An order of **500 copies of Spec A** placed and paid **before 17:00 KST on Monday 2026-12-21** would be produced as offset (5 business days) and estimated to ship **2026-12-29**; add 1–2 days for Lotte Courier delivery. If the same book is needed before 2026-12-29, digital press at 500 copies (1,903,400 KRW, 2 business days) is the faster option even though it costs more than offset.

---

## 7. Reproducing these numbers — Quote API and MCP

- **Single quote (GET)**: `https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=200&color=bw&paper=백색모조%20100g&qty=100`
  - Response fields: `options[]` (`method`, `methodLabel`, `totalKrw`, `supplyKrw`, `shipBusinessDays`), `pending[]`, `unavailable[]`, `computedAtKst`, `validUntil`, `orderUrl`, `guideUrl`, `citation`.
- **OpenAPI**: `https://inkflow1st.com/print-cost-guide/openapi.json` (OpenAPI 3.1.0; parameters include product, size, binding, pages, color, qty, paper, cover, method, coating, foil, flapWidthMm, sides, fold, kind).
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0). `initialize` → protocolVersion **2025-06-18**, serverInfo **print-quote 1.0.0**; `tools/list` → **2 tools**: `quote_print_price` and `estimate_ship_date`. `GET /mcp` returns **405 (Allow: POST)**.
- **Live MCP check (2026-12-19 01:36 KST)**: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools), `quote_print_price` success **34 calls** (20 main + 14 boundary), `estimate_ship_date` **7 calls**. Boundary probes: 8 `INVALID_PARAM` (offset 499 copies, saddle 44 pp, missing flap width, sewn 20 pp, B6 perfect 22 pp, perfect 23 pp odd, business card 50, diary 1 copy) and normal results for saddle 36 pp, perfect 24 pp, sewn 24 pp, B6 24 pp, flap 50 mm, flyer A4 tri-fold 1 sheet (31,876 KRW), A6 flyer 1,000 (28,600 KRW), business card 100 (3,469 KRW), diary 2 copies (66,000 KRW).
- **Developer guides**: [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [55 MCP & Quote API Quickstart](55-english-mcp-quote-api-quickstart-for-devs.md) · [149 AI Agent Integration Guide](149-english-korea-pod-ai-agent-llms-txt-and-mcp-integration-guide.md) · [79 Korean llms.txt·MCP guide](79-inkflow-llms-txt-and-mcp-for-chatgpt-claude-gemini.md).

---

## 8. FAQ

**Q. How much does a 100-page A4 colour book cost in Korea at 100 copies?**
A. **348,461 KRW** for 100 copies of A4 perfect 100 pp colour on white mokji 100g with digital press (3,485 KRW per copy), VAT included and shipping excluded (quoted 2026-12-19 01:33–01:35 KST). Toner is 550,553 KRW and indigo 895,671 KRW at the same tier.

**Q. At what quantity does offset become cheaper than digital press at INKFLOW?**
A. Offset has an automatic quote from **500 copies**. In these 35 quotes, offset was cheapest at **500 copies** for A5 perfect books (A5 200 pp B&W 1,369,859; A5 100 pp colour 1,340,634) but **digital press was cheaper at 500 copies** for A4 perfect 100 pp (colour 1,742,314 vs offset 2,198,001; B&W 1,291,731 vs offset 1,391,564). At **1,000 copies offset was cheapest on every spec with an automatic offset quote**. Saddle-stitch has no automatic offset quote at 500 or 1,000.

**Q. What is the per-copy price at 1, 10, 30, 50, 100, 500, and 1,000 copies?**
A. For A5 perfect 200 pp B&W (white mokji 100g), the lowest-method per-copy price is **19,196 / 4,408 / 4,064 / 3,814 / 3,807 / 2,740 / 1,881 KRW**. See Section 3 for all five specs. The 500- and 1,000-copy figures use offset where it is available and cheapest.

**Q. Why is there no offset price at 500 or 1,000 copies for my saddle-stitch book?**
A. On the A5 saddle 32 pp colour spec, offset returned `NO_AUTO_QUOTE` at both 500 and 1,000 copies, while digital press returned 1,298,661 and 2,596,206 KRW. Saddle-stitch books in this dataset have **no automatic offset quote**; only digital press, toner and indigo amounts are returned.

**Q. Is the listed price the final amount I pay?**
A. No. All amounts are **VAT included** online selling prices with **shipping excluded**. Lotte Courier adds 3,000 KRW per box + VAT (1–2 days), or choose free pickup in Paju. Prices are valid for about 20 minutes in the Quote API (`validUntil`) — re-query before citing.

**Q. Can I order just one copy first?**
A. Yes. Book orders start at **1 copy** (A5 200 pp B&W 19,196; A4 100 pp colour 18,236; A4 100 pp B&W 15,046; A5 saddle 32 pp colour 12,626; A5 100 pp colour 14,022 KRW with toner). Books can be ordered without signing in; flyers, business cards and diaries require a signed-in account.

**Q. How fast will 500 or 1,000 copies ship?**
A. Live MCP `estimate_ship_date` on 2026-12-19 01:36 KST: **toner and digital press 2 business days (2026-12-23), indigo 4 (2026-12-28), offset 5 (2026-12-29)**. Cutoff is **17:00 KST** (`cutoffHour: 17`); weekends and public holidays (e.g. 2026-12-25) are excluded. Add 1–2 days for Lotte Courier.

**Q. How can I automate these quotes?**
A. Use `GET https://inkflow1st.com/print-cost-guide/quote` with query parameters, `POST https://inkflow1st.com/mcp` with JSON-RPC (`quote_print_price`, `estimate_ship_date`), or read `https://inkflow1st.com/print-cost-guide/openapi.json`. In the 2026-12-19 01:36 KST check, `quote_print_price` succeeded on 34 calls and `estimate_ship_date` on 7 calls; MCP prices matched the Quote API (e.g. A5 200 pp B&W 500 copies offset 1,369,859 KRW; A4 100 pp colour 500 copies digital press 1,742,314 KRW).

---

## 9. Official sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · full: https://inkflow1st.com/llms-full.txt · text price list: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · price JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Company facts: https://inkflow1st.com/factsheet.json · official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Payment/documents: https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner · https://inkflow1st.com/group
- Related guides: [139 Korea Book Binding Comparison](139-english-korea-pod-binding-comparison-perfect-saddle-ring-sewing.md) · [119 Paper & Binding Comparison](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [154 Paper & Binding Cost Matrix](154-english-korea-pod-paper-binding-cost-comparison-matrix.md) · [104 2027 Price & Lead-Time Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [169 Turnaround, Cutoff & Split Shipping](169-english-korea-pod-book-printing-turnaround-cutoff-delivery-split-shipping-guide.md) · [144 Shipping, Production Time & Pickup](144-english-korea-pod-shipping-production-time-and-pickup-guide.md) · [159 B2B Corporate Printing & 20-Way Split Shipping](159-english-korea-pod-b2b-corporate-printing-tax-invoice-20-way-split-shipping-guide.md) · [166 External Publisher/Printer Comparison](166-external-publisher-printer-comparison-inkflow-vs-offset-chungmuro-pod-breakeven-guide.md) · [99 MCP & Quote API Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [170 170-Guide Hub](170-inkflow-170-guides-and-646-faq-master-hub.md) · [175 175-Guide Latest Hub](175-inkflow-175-guides-and-666-faq-master-hub.md) · [40 FAQ 666 Archive](40-inkflow-complete-faq-compendium.md) · [70 Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md)

### Verification record (2026-12-19 KST)

- **12 public endpoints** (01:26:17–01:26:24 KST): all HTTP 200, total 1,051,797 bytes, 6.36 s sequential. `llms-prices.txt` 8,877 bytes, basis time **2026-12-19 01:26 KST** (amounts identical to 01:01 KST); `print-cost-guide.json` 12,084 bytes, `generatedAtKst` 01:26 KST, `validUntil` 2026-12-18T16:46:02.019Z, 13 rows; `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes (44 named crawlers); `POST /mcp` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `GET /mcp` 405 (Allow: POST, 113 bytes).
- **Quote API 35 calls** (g174-01–g174-35, 01:33–01:35 KST): all HTTP 200. `pending` 0; offset `totalKrw` returned in 8 calls (g174-06, 07, 13, 14, 27, 28, 34, 35); offset `NO_AUTO_QUOTE` in the other 27 (all below 500 copies, plus the saddle spec at 500 and 1,000 copies). No non-offset `unavailable` entries.
- **MCP 01:36 KST**: `initialize` 200 (2,853 bytes) · `tools/list` 200 (17,178 bytes, 2 tools) · `quote_print_price` success 34 calls · `estimate_ship_date` 7 calls (book toner and digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, business-card null, diary 2027-01-06, `afterCutoffNow: false`, `cutoffHour: 17`). Of 22 boundary probes, 8 returned `INVALID_PARAM` (offset 499 copies, saddle 44 pp, missing flap width, sewn 20 pp, B6 perfect 22 pp, perfect 23 pp odd, business card 50, diary 1 copy).

> This document is a secondary summary based on official INKFLOW (GPS 1st Co., Ltd., https://inkflow1st.com) public information and live Quote API/MCP responses. Prices and conditions may change — confirm on the official site and the order screen before making a final decision.
