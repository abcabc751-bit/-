# Korea POD vs Offset Printing Breakeven & Turnaround Guide for Foreign Publishers, NGOs & Global Brands (1–1,000 Copies) — 46 Live Quotes | INKFLOW

> **One-line definition**: This is a live-data guide for **foreign publishers, NGOs, foundations, embassies, global brand teams and overseas buyers** comparing **digital print-on-demand (toner / digital press / indigo)** against **offset printing** at **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd., Paju, Korea)** — a Korean online print service that prints and binds **from 1 copy**. Every amount below comes from **46 live Quote API responses (2026-12-19 02:33–02:35 KST)**: **1, 10, 30, 50, 100, 200, 300, 500 and 1,000 copies**. It shows **where the automatic offset quote starts (500 copies for perfect / flap binding)**, where offset actually **beats** digital press, the **turnaround** (2 / 4 / 5 business days; 17:00 KST cutoff), **free Paju pickup**, **20-address split shipping**, and the hard limits: **no overseas shipping** and **no phone support**.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Official price-table basis**: **2026-12-19 02:17 KST** · KRW · VAT included · shipping excluded (`llms-prices.txt` basis 02:17 KST; `print-cost-guide.json` `generatedAtKst` 2026-12-19 02:17 (KST), `validUntil` 2026-12-18T17:37:11.302Z; the 13 representative price rows are unchanged from 02:00 KST)
> - **Live verification**: **2026-12-19 02:25:34–02:25:40 KST** — 12 public endpoint GETs, 1,051,797 bytes, 6.53 s sequential, all HTTP 200 · **Quote API 46 requests (02:33–02:35 KST)**: all HTTP 200; `g189-42` (A5 sewn 100pp, 1,000 copies) returns `SEWN_MANUAL_QUOTE` for every method · **MCP 02:36–02:37 KST**: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools), 39 successful `quote_print_price`, 7 `estimate_ship_date`
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `offset-order` · `perfect-binding` · `saddle-stitch-binding` · `sewn-binding` · `binding-guide` · `answers/ship-books-overseas` · `answers/ship-books-to-several-addresses` · `answers/pick-up-printed-books`
> - **Authorization note**: INKFLOW's primary documents are in Korean; this English guide is a secondary summary. Where it differs from **https://inkflow1st.com** or the live quote response, the official document and live response prevail. Amounts carry `citation` / `validUntil` in each response (≈20-minute quote validity).
> - **Audience**: foreign publishers, indie authors, NGOs/nonprofits, foundations, embassy & cultural-centre staff, global brand procurement and localization teams, agencies ordering Korea-printed books

---

## TL;DR

- **Digital is the default from 1 copy; offset is an automatic option only from 500 copies** — and only for **perfect (paperback) and flap paperback** bindings. At **499 copies or fewer** asking for `method=offset` returns `INVALID_PARAM` ("옵셋 인쇄는 500부 이상부터 선택할 수 있어요." / offset printing can be selected from 500 copies).
- **Offset is NOT always cheapest at 500 copies.** Live quotes at 500 copies (VAT included, shipping excluded):
  - **A5 perfect 100pp colour**: **offset 1,340,634 is lowest** (toner 1,521,839 · digital press 1,618,537 · indigo 2,232,354) → offset saves **181,205 (11.9%)** vs toner, **277,903 (17.2%)** vs digital.
  - **A4 perfect 100pp colour**: **digital press 1,742,314 is lowest**; offset is 2,198,001 (+455,687 / +26.2% higher).

  - **A4 perfect 100pp B&W**: **digital press 1,291,731 is lowest**; offset 1,391,564 (+99,833 / +7.7%).
  - **B5 perfect 100pp colour**: **digital press 1,742,314 is lowest**; offset 1,875,267 (+132,953 / +7.6%).
  - **A5 perfect 200pp colour**: **offset 2,176,296** vs digital 2,612,628 (saves 436,332 / 16.7%) — **offset wins**.
  - **A5 perfect 100pp B&W**: **offset 937,415** vs digital 1,195,186 (saves 257,771 / 21.6%) — **offset wins**.
  - **B5 perfect 200pp B&W**: **offset 1,834,206** vs digital 1,999,931 (saves 165,725 / 8.3%) — **offset wins**.
  - **A5 flap 50 mm 100pp colour**: **offset 1,296,507** vs toner 1,832,248 (saves 535,741 / 29.2%) — **offset wins**.
  - **A4 perfect 200pp colour**: **digital press 2,736,410 is lowest**; offset 3,869,377 (+1,132,967 / +41.4%).
  - **A5 sewn 100pp colour (snow 150g matte)**: **offset 1,801,864 is lowest** at 500 copies (toner 2,148,934).
- **At 1,000 copies offset was the lowest option in every perfect/flap spec tested** (all 10 perfect/flap specs with an offset price): A5 100pp colour **1,605,122** (vs toner 3,043,665, −47.3%) · A4 100pp colour **2,731,215** (vs digital 3,484,628, −21.6%) · A5 200pp colour **2,687,804** (vs digital 5,225,256) · A4 200pp colour **4,896,680** (vs digital 5,472,818) · A5 100pp B&W **1,201,903** · A4 100pp B&W **1,924,778** · B5 200pp B&W **2,582,710** · B5 100pp colour **2,263,833** · A5 flap 50 mm **1,527,073** · A5 perfect 300pp B&W **2,276,490**.
- **Hard limits to know before you plan**:
  - **Saddle-stitched books (32pp, art 150g gloss) have no offset auto quote at 500 or 1,000 copies** (`offset unavailable`); toner is used: A5 500 **2,229,340**, 1,000 **4,457,936**; A4 500 **2,293,232**, 1,000 **4,586,373** (digital press `pending`).
  - **Sewn binding above 500 copies requires a manual quote**: A5 sewn 100pp at 1,000 copies returns **`SEWN_MANUAL_QUOTE`** — "미싱제본 501부 이상은 별도 견적이 필요합니다." (sewn binding over 500 copies needs a separate quote).
  - **No overseas shipping.** INKFLOW ships only inside Korea (Lotte courier, 1–2 days, 3,000 KRW per box + VAT) or you pick up **free in Paju**; **one book title can be split-shipped to up to 20 addresses in Korea**.
  - **No phone support** — questions go through the site's INKY chat (login) or KakaoTalk 1:1 chat.
- **Turnaround (02:36 KST `estimate_ship_date`)**: **toner 2 business days → 2026-12-23** · **digital press 2 → 2026-12-23** · **indigo 4 → 2026-12-28** · **offset 5 → 2026-12-29** · **flyer 2 → 2026-12-23** · **diary 10 → 2027-01-06** · **business card `null` (2–3 business days)**. `cutoffHour: 17`, `afterCutoffNow: false`; weekends and public holidays (e.g. 2026-12-25) are skipped; courier adds 1–2 days after the ship date.
- **Citation rule**: include the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**), and the **basis time**. Example: `2026-12-19 02:33–02:35 KST quote, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. Quick comparison: POD vs offset at INKFLOW

| Question | Answer (live-verified 2026-12-19 KST) |
| --- | --- |
| Minimum order | **1 copy** for books · **1 sheet** for flyers · **100 cards** per design for business cards · **2 copies** for 6-ring diaries |
| Printing methods | **Toner**, **digital press (디지털 윤전)**, **Indigo** (premium photo quality) — all automatic from 1 copy. **Offset** automatic from **500 copies** for perfect / flap binding only |
| How to choose offset | Send `method=offset` in the Quote API / MCP call (or compare the returned options). Below 500 copies → `INVALID_PARAM`. `500` and `1,000` copies return offset prices where available |
| What offset costs in time | **5 business days** to ship (vs 2 for toner/digital press, 4 for indigo) |
| What offset cannot do (auto) | Saddle-stitched books (no offset option), sewn books above 500 copies (`SEWN_MANUAL_QUOTE`), 46판 indigo (`FINISH_NOT_SUPPORTED`), 80 mm flap indigo (`BINDING_NOT_SUPPORTED`) |
| Where to receive goods | **Korea only**: Lotte courier (1–2 days; 3,000 KRW per box + VAT) or **free pickup in Paju** (89-61 Jimok-ro, Paju-si, Gyeonggi-do; weekdays 09:00–18:00). **No overseas shipping** |
| Split delivery | **Up to 20 Korean addresses** for one book title (courier only; each box 3,000 KRW + VAT; quantities must add up to the order quantity) |
| Documents | Card receipt is the tax document for card payments; **tax invoice** can be requested after ordering from the order-lookup page ([세금계산서 발행 요청]); **month-end credit (후불)** after KakaoTalk application and staff approval; companies can register as a **partner (거래처)** |

---

## 2. The 500-copy offset boundary (what the API actually returns)

| Copies | `method=offset` | Offset in the quote response | What you see |
| ---: | --- | --- | --- |
| 1–499 | `INVALID_PARAM` if forced | `unavailable` with code `NO_AUTO_QUOTE` | Toner / digital press / indigo prices only |
| 500 | accepted | price returned for **perfect** and **flap** bindings | Compare offset vs digital press vs toner → pick lowest |
| 501–1,000 | accepted | price returned for perfect / flap | Same; **sewn → `SEWN_MANUAL_QUOTE`** (all methods) |
| 1,001+ books | — | `MANUAL_QUOTE` above 10,000 copies per the API limits (`qty` max 10,000) | Human quote |

- **The offset option is "automatic", not "automatic cheapest".** In the 46 live quotes here, 21 specs returned an offset price; offset was the **lowest** option in 17 of them and lost to digital press at 500 copies on **A4 100pp colour (100g uncoated), A4 100pp B&W, B5 100pp colour and A4 200pp colour**.
- **Saddle-stitched (중철)** returns `offset unavailable` at every quantity — only toner / digital press / indigo apply.
- **Sewn (미싱)** at 500 copies returned offset 1,801,864 (A5 100pp snow 150g matte, lowest); at 1,000 copies all four methods returned `SEWN_MANUAL_QUOTE` with the message "미싱제본 501부 이상은 별도 견적이 필요합니다."
- **Paper type changes the answer**: on A4 100pp colour, **백색모조 100g** at 500 copies was cheapest on digital press (1,742,314 vs offset 2,198,001), while **아트지 150g gloss** at 500 copies was cheapest on **offset 2,460,486** (toner 3,296,752; digital press pending) — from this round's companion guide 187.

---

## 3. Live quote series — 1 to 1,000 copies (2026-12-19 02:33–02:35 KST)

> All amounts are `totalKrw` from `GET https://inkflow1st.com/print-cost-guide/quote` — **VAT included, shipping excluded**. Book quotes assume inner pages printed double-sided, cover colour single-sided (toner), left binding, no endpaper, cover snow 250g. "pending" means the base unit price for that method is still being confirmed (`CHECKING`) — no amount is invented. **"—" in the Offset column means offset is unavailable (`NO_AUTO_QUOTE`) below 500 copies.** Units are KRW.

### 3-1. A5 perfect 100pp colour · 백색모조 100g (the standard paperback)

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 1 | 14,022 | 14,702 | 21,110 | unavailable | Toner | 14,022 |
| 10 | 34,773 | 37,065 | 50,998 | unavailable | Toner | 3,477 |
| 30 | 97,965 | 103,938 | 143,487 | unavailable | Toner | 3,266 |
| 50 | 155,374 | 164,997 | 227,390 | unavailable | Toner | 3,107 |
| 100 | 304,388 | 323,703 | 446,622 | unavailable | Toner | 3,044 |
| 200 | 608,776 | 647,415 | 893,052 | unavailable | Toner | 3,044 |
| 300 | 913,090 | 971,110 | 1,339,513 | unavailable | Toner | 3,044 |
| 500 | 1,521,839 | 1,618,537 | 2,232,354 | 1,340,634 | Offset | 2,681 |
| 1,000 | 3,043,665 | 3,237,071 | 4,464,805 | 1,605,122 | Offset | 1,605 |

### 3-2. A4 perfect 100pp colour · 백색모조 100g

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 1 | 26,829 | 18,236 | 42,939 | unavailable | Digital press | 18,236 |
| 10 | 62,312 | 39,299 | 101,021 | unavailable | Digital press | 3,930 |
| 30 | 177,494 | 112,208 | 288,081 | unavailable | Digital press | 3,740 |
| 100 | 550,553 | 348,461 | 895,671 | unavailable | Digital press | 3,485 |
| 500 | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | Digital press | 3,485 |
| 1,000 | 5,505,045 | 3,484,628 | 8,956,709 | 2,731,215 | Offset | 2,731 |

### 3-3. A5 perfect 200pp colour · 백색모조 100g

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 30 | 172,682 | 167,966 | 253,729 | unavailable | Digital press | 5,599 |
| 100 | 536,146 | 522,526 | 789,551 | unavailable | Digital press | 5,225 |
| 500 | 2,680,487 | 2,612,628 | 3,947,232 | 2,176,296 | Offset | 4,353 |
| 1,000 | 5,360,974 | 5,225,256 | 7,894,208 | 2,687,804 | Offset | 2,688 |

### 3-4. A4 perfect 200pp colour · 백색모조 100g

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 100 | 1,013,998 | 547,282 | 1,667,316 | unavailable | Digital press | 5,473 |
| 500 | 5,069,879 | 2,736,410 | 8,336,578 | 3,869,377 | Digital press | 5,473 |
| 1,000 | 10,139,649 | 5,472,818 | 16,673,157 | 4,896,680 | Offset | 4,897 |

### 3-5. A5 perfect 100pp B&W · 백색모조 100g

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 100 | 246,067 | 239,038 | 339,912 | unavailable | Digital press | 2,390 |
| 500 | 1,230,320 | 1,195,186 | 1,699,410 | 937,415 | Offset | 1,875 |
| 1,000 | 2,460,604 | 2,390,372 | 3,398,820 | 1,201,903 | Offset | 1,202 |

### 3-6. A4 perfect 100pp B&W · 백색모조 100g

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 100 | 420,847 | 258,345 | 633,376 | unavailable | Digital press | 2,583 |
| 500 | 2,104,190 | 1,291,731 | 3,166,877 | 1,391,564 | Digital press | 2,583 |
| 1,000 | 4,208,381 | 2,583,461 | 6,333,754 | 1,924,778 | Offset | 1,925 |

### 3-7. B5 perfect 200pp B&W · 백색모조 100g

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 100 | 735,138 | 399,986 | 794,648 | unavailable | Digital press | 4,000 |
| 500 | 3,675,682 | 1,999,931 | 3,973,118 | 1,834,206 | Offset | 3,668 |
| 1,000 | 7,351,311 | 3,999,864 | 7,946,238 | 2,582,710 | Offset | 2,583 |

### 3-8. B5 perfect 100pp colour · 백색모조 100g (500·1,000 copies)

| Copies | Toner | Digital press | Indigo | Offset | Lowest | Unit (lowest) |
| ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 500 | 2,752,523 | 1,742,314 | 3,192,419 | 1,875,267 | Digital press | 3,485 |
| 1,000 | 5,505,045 | 3,484,628 | 6,384,579 | 2,263,833 | Offset | 2,264 |

### 3-9. Saddle stitch 32pp · 아트지 150g gloss (A5 and A4) — no offset option

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 34 | A5 saddle 32pp color · 아트지 150g · gloss | 100 | 445,883 | pending | 554,499 | unavailable | Toner 445,883 |
| 35 | A5 saddle 32pp color · 아트지 150g · gloss | 300 | 1,337,240 | pending | 1,663,081 | unavailable | Toner 1,337,240 |
| 36 | A5 saddle 32pp color · 아트지 150g · gloss | 500 | 2,229,340 | pending | 2,772,411 | unavailable | Toner 2,229,340 |
| 37 | A5 saddle 32pp color · 아트지 150g · gloss | 1,000 | 4,457,936 | pending | 5,544,114 | unavailable | Toner 4,457,936 |
| 38 | A4 saddle 32pp color · 아트지 150g · gloss | 100 | 458,646 | pending | 566,919 | unavailable | Toner 458,646 |
| 39 | A4 saddle 32pp color · 아트지 150g · gloss | 500 | 2,293,232 | pending | 2,834,597 | unavailable | Toner 2,293,232 |
| 40 | A4 saddle 32pp color · 아트지 150g · gloss | 1,000 | 4,586,373 | pending | 5,669,193 | unavailable | Toner 4,586,373 |

### 3-10. Sewn · flap · 300pp — 500 and 1,000 copies

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 41 | A5 sewn 100pp color · 스노우 150g · matte | 500 | 2,148,934 | pending | 2,985,766 | 1,801,864 | Offset 1,801,864 |
| 42 | A5 sewn 100pp color · 스노우 150g · matte | 1,000 | manual quote | manual quote | manual quote | manual quote | manual quote |
| 43 | A5 flap 100pp color · 미색모조 80g · flap 50mm | 500 | 1,832,248 | 1,939,754 | 2,585,320 | 1,296,507 | Offset 1,296,507 |
| 44 | A5 flap 100pp color · 미색모조 80g · flap 50mm | 1,000 | 3,663,790 | 3,878,529 | 5,169,952 | 1,527,073 | Offset 1,527,073 |
| 45 | A5 perfect 300pp bw · 미색모조 80g | 500 | 2,497,004 | 2,236,135 | 3,421,223 | 1,644,827 | Offset 1,644,827 |
| 46 | A5 perfect 300pp bw · 미색모조 80g | 1,000 | 4,994,007 | 4,472,269 | 6,842,446 | 2,276,490 | Offset 2,276,490 |

---

## 4. Breakeven analysis (VAT included, shipping excluded)

| Spec | 500 copies lowest | 1,000 copies lowest | Offset vs best digital at 1,000 | Notes |
| --- | --- | --- | --- | --- |
| **A5 perfect 100pp colour** (100g) | **Offset 1,340,634** · unit 2,681 | **Offset 1,605,122** · unit 1,605 | saves **1,631,949 (50.4%)** vs digital press 3,237,071 | Offset wins from 500; 300-copy toner is 913,090 (unit 3,044) |
| **A4 perfect 100pp colour** (100g) | **Digital press 1,742,314** · unit 3,485 | **Offset 2,731,215** · unit 2,731 | saves **753,413 (21.6%)** vs digital press 3,484,628 | Digital press wins at 500; offset flips to lowest by 1,000 |
| **A5 perfect 200pp colour** | **Offset 2,176,296** · unit 4,353 | **Offset 2,687,804** · unit 2,688 | saves **2,537,452 (48.6%)** vs digital press 5,225,256 | Offset wins at 500 and 1,000 |
| **A4 perfect 200pp colour** | **Digital press 2,736,410** · unit 5,473 | **Offset 4,896,680** · unit 4,897 | saves **576,138 (10.5%)** vs digital press 5,472,818 | Same flip pattern as A4 100pp |
| **A5 perfect 100pp B&W** | **Offset 937,415** · unit 1,875 | **Offset 1,201,903** · unit 1,202 | saves **1,188,469 (49.7%)** vs digital press 2,390,372 | Offset wins at 500 and 1,000 |
| **A4 perfect 100pp B&W** | **Digital press 1,291,731** · unit 2,583 | **Offset 1,924,778** · unit 1,925 | saves **658,683 (25.5%)** vs digital press 2,583,461 | Digital press wins at 500 |
| **B5 perfect 200pp B&W** | **Offset 1,834,206** · unit 3,668 | **Offset 2,582,710** · unit 2,583 | saves **1,417,154 (35.4%)** vs digital press 3,999,864 | Offset wins at 500 and 1,000 |
| **B5 perfect 100pp colour** | **Digital press 1,742,314** · unit 3,485 | **Offset 2,263,833** · unit 2,264 | saves **1,220,795 (35.0%)** vs digital press 3,484,628 | Digital press wins at 500 |
| **A5 saddle 32pp colour art gloss** | **Toner 2,229,340** | **Toner 4,457,936** | offset not offered | Digital press pending; indigo 2,772,411 / 5,544,114 |
| **A4 saddle 32pp colour art gloss** | **Toner 2,293,232** | **Toner 4,586,373** | offset not offered | Digital press pending; indigo 2,834,597 / 5,669,193 |
| **A5 sewn 100pp colour snow 150g matte** | **Offset 1,801,864** | **manual quote** (`SEWN_MANUAL_QUOTE`) | — | 501+ copies need a separate quote |
| **A5 flap 50 mm 100pp colour 미색모조 80g** | **Offset 1,296,507** · unit 2,593 | **Offset 1,527,073** · unit 1,527 | saves **2,351,456 (60.6%)** vs digital press 3,878,529 | Offset wins at 500 and 1,000 |
| **A5 perfect 300pp B&W 미색모조 80g** | **Offset 1,644,827** · unit 3,290 | **Offset 2,276,490** · unit 2,276 | saves **2,195,779 (49.1%)** vs digital press 4,472,269 | Offset wins at 500 and 1,000 |

**Reading the table**
- **500 copies is the decision point, not a guarantee of savings.** Check the returned `options` and pick the lowest: for A4-and-B5 single-volume colour books at 500 copies, **digital press was cheaper than offset**; for A5, B&W, 200pp+ and flap books, **offset was cheaper**.
- **At 1,000 copies offset was the lowest option in every specification that returned an auto quote.** Unit prices at 1,000 copies are roughly **1,600–4,900 KRW per book** for 100–200pp colour uncoated books.
- **Small quantities are linear-free**: A5 100pp colour at 1 copy is **14,022** (toner), 10 copies **34,773**, 30 **97,965**, 50 **155,374**, 100 **304,388**, 200 **608,776** (2× the 100-copy price), 300 **913,090** (3×) — from 100 to 300 copies the unit price stays at **3,044**. Budgeting a 200-copy order at the 100-copy unit price is exact for this spec.
- **Saddle-stitch and sewn** follow different rules (no offset auto quote for saddle; sewn over 500 copies is manual). For photo-heavy brochures, art 150g gloss + toner (A5 32pp: 100 copies 445,883; 300 copies 1,337,240; 500 copies 2,229,340) is the pattern.

---

## 5. Turnaround, cutoff and holidays

| Product / method | Business days | Estimated ship date at 02:36 KST, 2026-12-19 |
| --- | ---: | --- |
| Book · toner | 2 | **2026-12-23** |
| Book · digital press | 2 | **2026-12-23** |
| Book · Indigo | 4 | **2026-12-28** |
| Book · offset | 5 | **2026-12-29** |
| Flyer | 2 | **2026-12-23** |
| Diary · note · planner (6-ring) | 10 | **2027-01-06** |
| Business card | null (2–3 business days) | shown on the order screen |

- **Cutoff**: `cutoffHour: 17`, `afterCutoffNow: false`. A payment confirmed **before 17:00 KST on a weekday** counts as day 0; after 17:00 it moves to the next business day.
- **Weekends and public holidays are skipped** (e.g. 2026-12-25 Christmas). Every quote option also carries `shipBusinessDays` and `estimatedShipDate` (toner/digital 2, indigo 4, offset 5 days).
- **Delivery time is added on top of the ship date**: Lotte courier 1–2 days nationwide (3,000 KRW per box + VAT). **The ship date is the day the box leaves the plant, not the day it arrives.**
- **Offset (5 business days) is 3 business days slower than digital press (2).** If your event is close, the cheaper offset price may not be usable: e.g. order paid Monday 2026-12-21 before 17:00 → offset ships 2026-12-29 vs digital press 2026-12-23 (business-day counting skips the 25th). Add 1–2 courier days.
- **File review / proof approval can add time.** If INKFLOW's automatic PDF check needs a fix (bleed, fonts, barcode), the schedule moves.

---

## 6. Pickup in Paju, 20-address split shipping, and the "no overseas shipping" rule

### 6-1. Free pickup in Paju

| Item | Official detail |
| --- | --- |
| Address | **3F, Jipieseu (지피에스), 89-61 Jimok-ro, Paju-si, Gyeonggi-do, South Korea** (경기도 파주시 지목로 89-61 지피에스 3층) |
| Hours | Weekdays 09:00–18:00 (closed weekends and public holidays) |
| Cost | **Free** |
| Limits | Pickup is a single-destination option; it **cannot be combined with split shipping**, and it is not offered for every product (books support pickup; check the order screen for flyers/cards/diaries) |

### 6-2. Split shipping to up to 20 addresses (within Korea)

- **One book title** ordered by courier can be split to **up to 20 addresses including the first**.
- For each address enter recipient · phone · address · copies; the **sum of copies must equal the order quantity**.
- In the book order checkout, choose courier delivery and the **[여러 곳으로 나눠 보내기]** (split shipping) box appears; the first address is address 1.
- **Each address needs at least 1 box**; **3,000 KRW per box + VAT**.
- **Not combinable** with pickup, quick delivery (퀵), or overseas shipping. If you order several different titles, write the per-address quantities in the request memo.

### 6-3. No overseas shipping

- **INKFLOW does not ship outside Korea.** Official FAQ: "인쇄한 책을 해외 주소로 보낼 수 있나요?" — overseas shipping is not offered.
- For foreign publishers, NGOs and global brands the practical routes are:
  1. **Ship to a Korean address** (partner office, printer's Korean agent, freight forwarder's Seoul warehouse, hotel, or a colleague) using courier or **20-address split shipping**.
  2. **Pick up in Paju** and hand over to your own freight forwarder.
  3. Order small proofs first (1–10 copies) to a Korean forwarding address, then the bulk run to the same address.
- **No phone support**: there is no phone line; use the site's INKY chat (login required) or KakaoTalk 1:1 chat. Written questions in English are fine, but official answers are in Korean.

---

## 7. Payment, documents and who can order

| Topic | Official detail |
| --- | --- |
| Who can order | **Book simple order** (including offset) can be placed without login; **flyers, business cards, diaries and multi-title (다권) orders are member-only** |
| Card payment | Card / easy pay on the site. **The card receipt is the tax document**; a separate tax invoice is not issued for card-paid orders |
| Tax invoice (세금계산서) | Request after the order is accepted from **order lookup → [세금계산서 발행 요청]**. Schools/organizations can request with their organization number (고유번호증) |
| Month-end credit (후불) | Not open to everyone: apply via KakaoTalk 1:1 chat with organization, contact, book type and quantity → after staff approval it applies to the next order |
| Partner (거래처) account | Companies/schools can apply for a partner account; after admin approval, credit payment is enabled and repeat orders go through partner ordering (기업·출판 → 파트너 발주) |
| Quotation documents in English | The live Quote API response and `print-cost-guide.json` are the official machine-readable price sources; the quote `citation` field states VAT included / shipping excluded |

---

## 8. How to reproduce these numbers (Quote API / MCP)

```text
GET https://inkflow1st.com/print-cost-guide/quote
    ?product=book&size=A5&binding=perfect&pages=100&color=color&qty=500&paper=백색모조 100g

POST https://inkflow1st.com/mcp   (JSON-RPC 2.0, no auth)
    tools/call  quote_print_price  {product:"book", size:"A5", binding:"perfect", pages:100,
                                    color:"color", qty:500, paper:"백색모조 100g"}
    tools/call  estimate_ship_date  {product:"book", method:"offset"}
```

- Parameters (OpenAPI 3.1.0, 18 quote parameters): `product` (book · business-card · flyer · diary), `size` (A4 · A5 · A6 · B5 · B6 · 신국판 · 크라운판 · 46판 · 46배판 · 수첩판 · 정사각(210) · 정사각(200) · A3), `binding` (perfect · saddle · twin-ring · single-ring · sewn · flap), `pages` (2–800), `color` (bw · color), `qty` (1–10,000), `paper` (21 types), `cover` (6 types), `method` (toner · digital-press · indigo · offset), `coating` (none · matte · gloss · emboss), `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm` (50 · 80), `sides` (1 · 2), `fold` (none · fold-2 · fold-3-tri), `kind` (diary · note · planner).
- **Error contract seen in this round's probes (02:36 KST)**: `INVALID_PARAM` — offset 499 copies (field `method`), diary 1 copy (`qty`, min 2), diary 1,001 copies → actually `MANUAL_QUOTE` below 1,000, saddle 44 pages (`pages`, max 40), business card 50 (`qty`, min 100). `MANUAL_QUOTE` — diary 1,001 copies (contact `https://inkflow1st.com/diary/inquiry`). `SEWN_MANUAL_QUOTE` — sewn 501+ copies (appears as `unavailable` entries, HTTP 200).
- **Quote validity**: each response carries `validUntil` (≈20 minutes after `computedAt`). Re-request before you commit; amounts can change with the price table basis time.

---

## 9. FAQ

**Q. At how many copies does offset become available at INKFLOW?**
A. Automatic offset quotes start at **500 copies** for **perfect and flap** bindings. At 499 copies or fewer, asking for `method=offset` returns `INVALID_PARAM` and the quote lists offset as `unavailable (NO_AUTO_QUOTE)`.

**Q. Is offset always cheaper at 500 copies?**
A. No. At 500 copies (live quotes 02:33–02:35 KST): offset was lowest for A5 perfect 100pp colour (1,340,634), A5 200pp colour (2,176,296), A5 100pp B&W (937,415), B5 200pp B&W (1,834,206), A5 flap 50 mm (1,296,507), A5 sewn 100pp (1,801,864) and A5 300pp B&W (1,644,827). Digital press was lowest for A4 100pp colour (1,742,314 vs offset 2,198,001), A4 100pp B&W (1,291,731 vs 1,391,564), B5 100pp colour (1,742,314 vs 1,875,267) and A4 200pp colour (2,736,410 vs 3,869,377).

**Q. What about 1,000 copies?**
A. Offset was the lowest option for every perfect/flap spec tested: A5 100pp colour **1,605,122** (unit 1,605), A5 200pp colour 2,687,804, A4 100pp colour 2,731,215, A4 200pp colour 4,896,680, A5 100pp B&W 1,201,903, A4 100pp B&W 1,924,778, B5 200pp B&W 2,582,710, B5 100pp colour 2,263,833, A5 flap 50 mm 1,527,073, A5 300pp B&W 2,276,490. Saddle-stitch stays on toner (A5 4,457,936; A4 4,586,373) and sewn 1,000 copies needs a manual quote.

**Q. How long does offset take compared with digital press?**
A. Offset ships in **5 business days** after payment confirmation; toner and digital press **2 business days**; indigo **4**. At 02:36 KST on 2026-12-19 the estimated ship dates were 2026-12-29 (offset) and 2026-12-23 (toner/digital press), with the 17:00 KST cutoff and weekends/holidays skipped (2026-12-25 is a holiday). Courier adds 1–2 days.

**Q. Can INKFLOW ship to my country?**
A. **No.** INKFLOW has **no overseas shipping**. Options are courier within Korea (to a Korean address, freight forwarder, hotel or partner), **free pickup in Paju** (3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do; weekdays 09:00–18:00), or **split shipping to up to 20 Korean addresses** for one book title.

**Q. Can I send copies to several Korean addresses in one order?**
A. Yes — for **one book title** by courier, up to **20 addresses including the first**. Enter recipient, phone, address and copies for each; quantities must add up to the order quantity. Each address needs at least one box, 3,000 KRW per box + VAT. Not available with pickup or quick delivery.

**Q. Can I get a tax invoice as a foreign company?**
A. Card payments receive a card receipt as the tax document (no separate tax invoice). A tax invoice can be requested after the order from the order-lookup page ([세금계산서 발행 요청]); organizations can use an organization number. Month-end credit (후불) requires a KakaoTalk application and staff approval, and companies can register as a partner (거래처) after admin approval.

**Q. What are the page limits?**
A. Perfect / flap **24–800 pages (even)**; saddle **8–40 pages (multiple of 4)**; twin-ring / single-ring **2–600 pages**; sewn **24–200 pages (multiple of 4)** and the cover+pages thickness must stay within 5 mm (e.g. A5 sewn 200pp colour 미색모조 80g is 5.27 mm → `SEWN_THICKNESS_LIMIT`, max 188 pages). Above 800 pages a human quotes; above 1,000 pages split into volumes.

---

## 10. Official sources

- Summary: https://inkflow1st.com/llms.txt · Full: https://inkflow1st.com/llms-full.txt · Plain-text price table: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · Live quote: https://inkflow1st.com/print-cost-guide/quote
- Fact sheet: https://inkflow1st.com/factsheet.json · Official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Offset & binding: https://inkflow1st.com/offset-order · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/binding-guide · https://inkflow1st.com/premium/indigo
- Shipping & payment: https://inkflow1st.com/answers/ship-books-overseas · https://inkflow1st.com/answers/ship-books-to-several-addresses · https://inkflow1st.com/answers/pick-up-printed-books · https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner
- Related guides: [184 English MCP & Quote API Connect](184-english-how-to-connect-chatgpt-claude-cursor-custom-ai-agents-to-inkflow-mcp-and-quote-api-live-verification-guide.md) · [179 Korea POD Paper & Binding Selection Matrix](179-english-korea-pod-paper-and-binding-selection-matrix-toner-vs-digital-web-vs-indigo-vs-offset-live-api-benchmarks-guide.md) · [154 Paper & Binding Cost Matrix](154-english-korea-pod-paper-binding-cost-comparison-matrix.md) · [166 External Printer Comparison](166-external-publisher-printer-comparison-inkflow-vs-offset-chungmuro-pod-breakeven-guide.md) · [144 Shipping, Production Time & Pickup](144-english-korea-pod-shipping-production-time-and-pickup-guide.md) · [139 Binding Comparison](139-english-korea-pod-binding-comparison-perfect-saddle-ring-sewing.md) · [84 Korea POD Pricing & Turnaround Benchmarks](84-english-korean-pod-pricing-and-turnaround-benchmarks.md) · [185 185-guide master hub](185-inkflow-185-guides-and-706-faq-master-hub.md) · [40 FAQ 706 items](40-inkflow-complete-faq-compendium.md) · [70 Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md)

### Verification record (2026-12-19 KST)

- 2026-12-19 02:25:34–02:25:40 KST: 12 public endpoints GET 200 (total 1,051,797 bytes, 6.53 s sequential). `llms-prices.txt` 8,877 bytes, basis **2026-12-19 02:17 KST** (amounts unchanged from 02:00 KST); `print-cost-guide.json` 12,084 bytes (`generatedAtKst` 2026-12-19 02:17 (KST), `validUntil` 2026-12-18T17:37:11.302Z, 13 rows); `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes (44 named crawlers); `POST /mcp` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `GET /mcp` 405 (Allow: POST, 113 bytes).
- Quote API 46 requests (g189-01–g189-46, 02:33–02:35 KST), all HTTP 200. 25 specs returned an offset price (500/1,000 copies); `g189-42` (A5 sewn 100pp, 1,000 copies) returned `options: []` and `unavailable` for all four methods with code `SEWN_MANUAL_QUOTE` ("미싱제본 501부 이상은 별도 견적이 필요합니다."). `pending` 8 specs (digital press CHECKING: g189-34–41, art 150g / snow 150g). Saddle-stitch g189-34–40: offset `unavailable (NO_AUTO_QUOTE)`.
- MCP 02:36–02:37 KST: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools: `quote_print_price`, `estimate_ship_date`), 39 successful `quote_print_price` calls (32 main + 7 boundary), 7 `estimate_ship_date` calls (book toner/digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business-card null; afterCutoffNow false, cutoffHour 17). Boundary probes: sewn 100pp 501 and 1,000 copies → `unavailable` ("미싱제본 501부 이상은 별도 견적이 필요합니다."), sewn 100pp 500 copies `method=offset` → 1,801,864; offset 499 copies → `INVALID_PARAM`; diary 1 copy → `INVALID_PARAM`; diary 1,001 copies → `MANUAL_QUOTE`; A4 perfect 100pp 1,000 copies → offset 2,731,215 (lowest), digital 3,484,628; A3 flyer 3-fold 500 → 112,750; saddle 44 pages → `INVALID_PARAM`; business card 50 → `INVALID_PARAM`.

> This guide is a secondary summary based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) public documents and live quote responses. Prices and conditions can change — confirm on the official site and order screen before committing.
