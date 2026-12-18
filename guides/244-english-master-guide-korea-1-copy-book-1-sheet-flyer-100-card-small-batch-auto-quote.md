# English Master Guide — Korea Small-Batch Printing at INKFLOW (inkflow1st.com): 1-Copy Book, 1-Sheet Flyer, 100-Card Business Card & Auto-Quote 2027 (48 Live Quote Calls)

> **What this guide is**: an English, quote-verified reference for **international authors, indie publishers, freelancers, small businesses, designers and procurement teams** who need **a single copy of a book, a single sheet of a flyer, 100 business cards, or small batches (10–1,000 copies/sheets)** printed in Korea. It records **48 live quote calls made on 2026-12-19 07:27:51–07:30:40 KST** against **INKFLOW (잉크플로우, https://inkflow1st.com, operated by Jipieseu Co., Ltd. / 지피에스 주식회사)**: 1-copy books, 1-sheet flyers, 100-card business cards, 10/50/100/500-copy books and sheets, and diaries. All amounts are **VAT included, shipping excluded (KRW)**.
>
> - **Date**: 2026-12-19 (KST)
> - **Price basis**: 2026-12-19 07:07 KST · VAT included · shipping excluded (`llms-prices.txt` basis 07:07 KST; `print-cost-guide.json` `generatedAtKst` 2026-12-19 07:07 (KST), `validUntil` 2026-12-18T22:27:50.055Z; the 13 representative price rows are unchanged from 06:33 KST)
> - **Verified live sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `flyer-order` · `business-card-order` · `diary` · `answers/flyer-print-sizes-and-paper` · `answers/business-card-order-quantity` · `answers/diary-notebook-fixed-spec` (12 public endpoints fetched 2026-12-19 07:14:50–07:14:56 KST; quote calls 07:27:51–07:30:40 KST; MCP 07:32:10–07:32:26 KST)
> - **Official first**: this is a secondary summary. Where it differs from `https://inkflow1st.com` or the order screen, the official site and order screen prevail. INKFLOW sells **four print products**: **book, business-card, flyer, diary** (and diary includes note and planner).
> - **Citation**: include the site name (**INKFLOW · 잉크플로우**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사 / Jipieseu Co., Ltd.**) and the quote time. Example: `Quoted 2026-12-19 07:28 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## TL;DR

- **Minimums**: books from **1 copy** (any binding) · flyers from **1 sheet** (per design, 1–200,000 sheets) · business cards from **100 cards per design** (100–2,000 cards) · diary/note/planner from **2 copies** (2–1,000 copies, fixed 6-hole 256-page spec). All four are quoted by the same **GET `/print-cost-guide/quote`** API and the same **POST `/mcp`** server.
- **48 live quote calls (2026-12-19 07:27:51–07:30:40 KST)** — **HTTP 200: 42** · **HTTP 400 structured errors: 6** · pending: 0 · no empty-option responses:
  - **1-copy book (digital web unless noted)**: A5 100 pp B&W **11,999 KRW** (toner 12,437 · Indigo 17,271) · A4 100 pp B&W **15,046 KRW** · B5 100 pp B&W **15,046 KRW** · A4 100 pp colour **18,236 KRW** (toner 26,829 · Indigo 42,939) · A5 100 pp colour **14,022 KRW toner** (digital web 14,702) · A5 200 pp B&W **19,196 KRW** · B5 200 pp B&W **22,242 KRW** · A4 200 pp colour **27,367 KRW** · A4 saddle 24 pp colour **11,557 KRW** · A5 saddle 32 pp B&W **8,467 KRW**.
  - **1-sheet flyer (A4/A3/A5/A6)**: A4 1 side **589 KRW** · A4 2 sides **1,069 KRW** · A3 1 side **1,359 KRW** · A3 2 sides **2,470 KRW** · A5 2 sides **765 KRW** · A6 2 sides **529 KRW**. **Folded 1-sheet flyers carry a fold set-up cost**: A4 2 sides 2-fold 1 sheet **20,874 KRW**, 3-fold **31,876 KRW** (vs 1,069 KRW unfolded) — at 100+ sheets folding becomes proportionate (A4 2 sides 3-fold 1,000 sheets **94,600 KRW**).
  - **100-card business card (90×50 mm · Rangdeveu Natural 240 g · no coating · 1 design)**: 1 side **3,111 KRW**, 2 sides **3,469 KRW** (31.1 / 34.7 KRW per card). 500 cards 2 sides **10,732 KRW** · 1,000 cards **18,692 KRW** · 2,000 cards **33,770 KRW** (16.9 KRW per card).
  - **Small-batch books**: A5 100 pp B&W digital web 10 copies **27,845 KRW** · 50 copies **119,908 KRW** · 100 copies **239,038 KRW** · 300 copies **717,111 KRW** · 500 copies **offset 937,415 KRW** (digital web 1,195,186). A4 100 pp colour 10 copies **39,299 KRW** · 100 copies **348,461 KRW** · 500 copies **digital web 1,742,314 KRW** (offset 2,198,001).
  - **Small-batch flyers and diaries**: A4 2 sides 100 sheets **12,870 KRW** · 500 sheets **35,200 KRW** · A6 2 sides 1,000 sheets **28,600 KRW** · A3 2 sides 500 sheets **78,650 KRW**. Diary 2 copies **55,000 KRW** · 10 copies **275,000 KRW** · 100 copies **2,750,000 KRW** · 10 copies with gold foil **330,000 KRW** (foil adds 20%).
- **Structured errors (6, HTTP 400, 07:30 KST)**: business card 50 cards `INVALID_PARAM · OUT_OF_RANGE` (min 100) · flyer `size=B5` `INVALID_PARAM · NOT_OFFERED` (allowed A3, A4, A5, A6 — **there is no B4/B5 flyer**) · `product=poster` `INVALID_PARAM · NOT_OFFERED` (allowed book, business-card, flyer, diary) · diary 1 copy `OUT_OF_RANGE` (min 2) · diary 1,001 copies `MANUAL_QUOTE · ABOVE_LIMIT` (contact `https://inkflow1st.com/diary/inquiry`) · diary `foil=hologram` `NOT_OFFERED` (allowed none, gold, silver).
- **Turnaround & shipping (MCP 07:32:10–07:32:26 KST)**: book toner / digital web **2026-12-23 (2 business days)** · Indigo **2026-12-28 (4)** · offset **2026-12-29 (5)** · flyer **2026-12-23 (2)** · diary/note/planner **2027-01-06 (10)** · business card **null — order screen shows it (production 2–3 business days)**. Cutoff **17:00 KST** (`afterCutoffNow: false`), Saturdays/Sundays/public holidays excluded. Courier Lotte 1–2 days, **3,000 KRW per box (VAT excluded)**, Paju pickup free, **no overseas shipping**. Online orders are placed on the Korean site; check the order screen for English/overseas arrangements.

---

## 1. What you can order at INKFLOW (official ranges + live API checks)

| Product | `product` | Minimum | Range / options | Quote API parameters (live check) |
| --- | --- | ---: | --- | --- |
| **Book** | `book` | **1 copy** | perfect 24–800 pp (even) · saddle 8–40 pp (×4) · twin-ring / single-ring 2–600 pp (odd ok) · sewn 24–200 pp (×4, ≤5 mm spread) · flap 24–800 pp (even, flap 50/80 mm); 20 inner papers, cover snow/art 200–300 g; coating, foil, epoxy, endpaper | `size`, `binding`, `pages`, `color`, `qty`, `paper`, `cover`, `method`, `coating`, `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm` |
| **Flyer** | `flyer` | **1 sheet** (per design) | **A3 297×420 · A4 210×297 · A5 148×210 · A6 105×148 mm only**; 1 or 2 sides; fold none / fold-2 / fold-3-tri; 1–200,000 sheets; art120 glossy or snow120 matte (same price); bleed 3 mm | `size`, `sides`, `qty`, `fold` (5 params: product, size, sides, qty, fold) |
| **Business card** | `business-card` | **100 cards** (per design) | 100–2,000 cards; 90×50 · 86×52 · 91×55 · 85×55 mm; Rangdeveu · Arte · Ensemble · Inspur families (7 papers, 12 thickness options); 5 coatings; epoxy/gold/silver/hologram/red foil; rounded corners; production 2–3 business days | `qty`, `sides` only (API fixed spec: **90×50 mm · Rangdeveu Natural 240 g · no coating · 1 design**) |
| **Diary / note / planner** | `diary` | **2 copies** | `kind` diary / note / planner (same price); **25-section A5 · 256 pp (128 sheets) · cream80 · 6-hole ring binder fixed**; 2–1,000 copies; foil none / gold / silver (+20%); 10 business days | `kind`, `foil`, `qty` only (4 params: product, kind, foil, qty) |

- **Not offered**: hardcover binding (`binding=hardcover` → `NOT_OFFERED`; offset 500+ inquiry) · a separate poster product (use **flyer A3**) · a separate coupon product (use **business card** or **flyer A6**) · a desk/wall calendar product (use twin-ring book or flyer A3) · B4/B5 flyers · diary hologram foil · diary page/size changes.

---

## 2. 1-copy book quotes — 10 live quotes (2026-12-19 07:27:51–07:28:24 KST)

| Book spec (white100 inner, snow250 cover) | Toner | Digital web | Indigo | Offset | Lowest | Quoted (KST) |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| A4 · perfect · 100 pp · colour · 1 copy | 26,829 | 18,236 | 42,939 | — | Digital web 18,236 | 07:27:51 |
| A5 · perfect · 100 pp · B&W · 1 copy | 12,437 | 11,999 | 17,271 | — | Digital web 11,999 | 07:27:55 |
| A5 · perfect · 100 pp · colour · 1 copy | 14,022 | 14,702 | 21,110 | — | Toner 14,022 | 07:27:59 |
| B5 · perfect · 100 pp · B&W · 1 copy | 23,229 | 15,046 | 26,491 | — | Digital web 15,046 | 07:28:02 |
| B5 · perfect · 200 pp · B&W · 1 copy | 39,147 | 22,242 | 42,890 | — | Digital web 22,242 | 07:28:06 |
| A4 · perfect · 100 pp · B&W · 1 copy | 23,229 | 15,046 | 34,594 | — | Digital web 15,046 | 07:28:09 |
| A4 · perfect · 200 pp · colour · 1 copy | 47,975 | 27,367 | 78,310 | — | Digital web 27,367 | 07:28:13 |
| A5 · perfect · 200 pp · B&W · 1 copy | 20,444 | 19,196 | 28,129 | — | Digital web 19,196 | 07:28:16 |
| A4 · saddle · 24 pp · colour · 1 copy | 15,256 | 11,557 | 18,974 | — | Digital web 11,557 | 07:28:20 |
| A5 · saddle · 32 pp · B&W · 1 copy | 10,188 | 8,467 | 14,369 | — | Digital web 8,467 | 07:28:24 |


- **Cheapest 1-copy entry points**: A5 saddle 32 pp B&W **8,467 KRW** (digital web), A4 saddle 24 pp colour **11,557 KRW**, A5 perfect 100 pp B&W **11,999 KRW** (digital web), A5 perfect 100 pp colour **14,022 KRW** (toner — cheaper than digital web 14,702 KRW by 680 KRW).
- **A4 colour 1 copy**: 100 pp **18,236 KRW** digital web (toner 26,829 · Indigo 42,939); 200 pp **27,367 KRW** (+9,131 KRW, +50.1%).
- **Method matters at 1 copy**: A5 100 pp B&W is 11,999 KRW (digital web) vs 12,437 (toner) vs 17,271 (Indigo, +43.9%). Always compare the `options` array returned by the quote engine; never assume one method is cheapest.
- **Official price-table anchor (different paper/coating)**: the published price table lists **A4 perfect 100 pp colour · white80 inner · gloss coating · 1 copy = 17,350 KRW** (digital web). The API quotes above use **white100 inner, no coating** (API default `paper=백색모조 100g`), so 18,236 KRW is the matching API number.

## 3. 1-sheet flyer quotes — 8 live quotes (2026-12-19 07:29:03–07:29:28 KST)

| Flyer spec (art120 glossy or snow120 matte — same price) | Total KRW (VAT incl.) | Per sheet KRW | Quoted (KST) |
| --- | ---: | ---: | --- |
| A4 · 1 side · 1 sheet | 589 | 589.0 | 07:29:03 |
| A4 · 2 sides · 1 sheet | 1,069 | 1,069.0 | 07:29:07 |
| A3 · 1 side · 1 sheet | 1,359 | 1,359.0 | 07:29:10 |
| A3 · 2 sides · 1 sheet | 2,470 | 2,470.0 | 07:29:14 |
| A5 · 2 sides · 1 sheet | 765 | 765.0 | 07:29:17 |
| A6 · 2 sides · 1 sheet | 529 | 529.0 | 07:29:21 |
| A4 · 2 sides · 2-fold · 1 sheet | 20,874 | 20,874.0 | 07:29:25 |
| A4 · 2 sides · 3-fold · 1 sheet | 31,876 | 31,876.0 | 07:29:28 |


- **1-sheet flyer is genuinely orderable**: A4 1 side **589 KRW**, A4 2 sides **1,069 KRW**, A6 2 sides **529 KRW**, A5 2 sides **765 KRW**, A3 1 side **1,359 KRW**, A3 2 sides **2,470 KRW** (VAT incl., shipping excluded).
- **Folding at 1 sheet is expensive** because of fold set-up: A4 2 sides 2-fold 1 sheet **20,874 KRW** (+1,852.3% vs unfolded 1,069 KRW), 3-fold **31,876 KRW** (+2,881.9%). At 100 sheets, A4 2 sides 3-fold is **44,330 KRW** (07:20 KST, guide 241) and at 1,000 sheets **94,600 KRW**; for a single folded sample expect the set-up charge.
- **Paper**: order screen offers art paper 120 g (glossy) or snow paper 120 g (matte); the quote response states **both papers have the same price**. Sending `paper` to the flyer API returns `UNKNOWN_PARAM` (allowed params: product, size, sides, qty, fold).
- **No B4/B5 flyers**: `size=B5` → `INVALID_PARAM · NOT_OFFERED`, allowed **A3, A4, A5, A6**. No separate poster product: `product=poster` → `NOT_OFFERED`; the largest auto-quoted sheet is **A3**.

## 4. 100-card business card quotes — 5 live quotes (2026-12-19 07:29:50–07:30:04 KST)

| Business card spec (90×50mm · Rangdeveu Natural 240g · no coating · 1 design) | Total KRW (VAT incl.) | Per card KRW | Quoted (KST) |
| --- | ---: | ---: | --- |
| 100 cards · 1 side | 3,111 | 31.1 | 07:29:50 |
| 100 cards · 2 sides | 3,469 | 34.7 | 07:29:54 |
| 500 cards · 2 sides | 10,732 | 21.5 | 07:29:57 |
| 1,000 cards · 2 sides | 18,692 | 18.7 | 07:30:01 |
| 2,000 cards · 2 sides | 33,770 | 16.9 | 07:30:04 |


- **100 cards**: **3,111 KRW** 1 side (31.1 KRW/card) · **3,469 KRW** 2 sides (34.7 KRW/card). **500 cards 2 sides 10,732 KRW** (21.5/card) · **1,000 cards 18,692 KRW** (18.7/card) · **2,000 cards 33,770 KRW** (16.9/card).
- **API fixed specification**: the quote engine prices **90×50 mm · Rangdeveu Natural 240 g · no coating · 1 design** only (response `assumptions`). Other sizes (86×52 · 91×55 · 85×55 mm), the 7 paper families / 12 thickness options (Rangdeveu · Arte · Ensemble · Inspur), coatings (none, matte, gloss, emboss, scratch-resistant matte), foil/epoxy (gold, silver, hologram, red foil, epoxy — only with none or matte coating) and rounded corners are selected and priced **on the order screen**. Passing `size` or `paper` to the API returns `UNKNOWN_PARAM`; allowed params are **product, qty, sides** only.
- **Snow / Ban-Nubo card stock**: the official business-card paper list is **Rangdeveu · Arte · Ensemble · Inspur families (7 papers, 12 thickness options)**; **snow and Ban-Nubo card stocks are not in the official list**. For an uncoated matte feel, use the official 7 papers or a **flyer A6/A5 on snow paper 120 g** as an alternative.

## 5. Small-batch books, flyers and cards — 10 / 50 / 100 / 500 (2026-12-19 07:28:27–07:29:46 KST)

### 5-1. Books — 10 to 500 copies

| Book spec (white100 inner, snow250 cover) | Toner | Digital web | Indigo | Offset | Lowest | Quoted (KST) |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| A4 · perfect · 100 pp · colour · 10 copies | 62,312 | 39,299 | 101,021 | — | Digital web 39,299 | 07:28:27 |
| A5 · perfect · 100 pp · B&W · 10 copies | 28,681 | 27,845 | 39,584 | — | Digital web 27,845 | 07:28:31 |
| A5 · perfect · 100 pp · B&W · 50 copies | 123,398 | 119,908 | 170,454 | — | Digital web 119,908 | 07:28:34 |
| A5 · perfect · 100 pp · B&W · 100 copies | 246,067 | 239,038 | 339,912 | — | Digital web 239,038 | 07:28:38 |
| A5 · perfect · 100 pp · B&W · 300 copies | 738,177 | 717,111 | 1,019,665 | — | Digital web 717,111 | 07:28:42 |
| A4 · perfect · 100 pp · colour · 100 copies | 550,553 | 348,461 | 895,671 | — | Digital web 348,461 | 07:28:45 |
| A5 · perfect · 100 pp · B&W · 500 copies | 1,230,320 | 1,195,186 | 1,699,410 | 937,415 | Offset 937,415 | 07:28:49 |
| A4 · perfect · 100 pp · colour · 500 copies | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | Digital web 1,742,314 | 07:28:52 |
| A5 · perfect · 100 pp · colour · 100 copies | 304,388 | 323,703 | 446,622 | — | Toner 304,388 | 07:28:56 |
| B5 · perfect · 200 pp · B&W · 100 copies | 735,138 | 399,986 | 794,648 | — | Digital web 399,986 | 07:29:00 |


- **A5 100 pp B&W curve (digital web)**: 10 copies 27,845 → 50 copies 119,908 → 100 copies **239,038** → 300 copies **717,111** → 500 copies **offset 937,415 KRW** (offset first appears at 500 copies; digital web 1,195,186 is 27.5% higher at 500 copies). Per copy: 2,784.5 → 2,398.2 → 2,390.4 → 2,390.4 → **1,874.8 KRW (offset)**.
- **A4 100 pp colour**: 10 copies 39,299 → 100 copies 348,461 → 500 copies **digital web 1,742,314** (offset 2,198,001 is 26.2% higher). Per copy: 3,929.9 → 3,484.6 → 3,484.6.
- **A5 100 pp colour 100 copies**: toner **304,388** (digital web 323,703 · Indigo 446,622). **B5 200 pp B&W 100 copies**: digital web **399,986** (toner 735,138 · Indigo 794,648).
- **500 copies boundary**: `method=offset` below 500 copies returns `OFFSET_QTY`; at 500 copies compare all options — offset wins for A5 B&W (937,415 vs 1,195,186) but loses for A4 colour (2,198,001 vs digital web 1,742,314).

### 5-2. Flyers — 100 to 1,000 sheets

| Flyer spec | Total KRW (VAT incl.) | Per sheet KRW | Quoted (KST) |
| --- | ---: | ---: | --- |
| A4 · 2 sides · 100 sheets | 12,870 | 128.7 | 07:29:32 |
| A4 · 2 sides · 500 sheets | 35,200 | 70.4 | 07:29:35 |
| A4 · 2 sides · 3-fold · 1,000 sheets | 94,600 | 94.6 | 07:29:39 |
| A6 · 2 sides · 1,000 sheets | 28,600 | 28.6 | 07:29:43 |
| A3 · 2 sides · 500 sheets | 78,650 | 157.3 | 07:29:46 |


- **A4 2 sides**: 100 sheets **12,870 KRW** (128.7/sheet) → 500 sheets **35,200 KRW** (70.4/sheet). **A4 3-fold 1,000 sheets 94,600 KRW** (94.6/sheet). **A6 2 sides 1,000 sheets 28,600 KRW** (28.6/sheet). **A3 2 sides 500 sheets 78,650 KRW** (157.3/sheet).
- Flyer orders require a member login on the site (`order.loginRequired: true`); quote requests need no login.

### 5-3. Business cards — see section 4 (100 → 2,000 cards: 3,469 → 33,770 KRW 2 sides)

## 6. Diary / note / planner small batches — 4 live quotes (2026-12-19 07:30:08–07:30:19 KST)

| Diary / note / planner (25-section A5 · 256 pp · 6-hole · cream80 fixed) | Total KRW (VAT incl.) | Per copy KRW | Quoted (KST) |
| --- | ---: | ---: | --- |
| Diary · 2 copies · no foil | 55,000 | 27,500.0 | 07:30:08 |
| Diary · 10 copies · no foil | 275,000 | 27,500.0 | 07:30:11 |
| Diary · 100 copies · no foil | 2,750,000 | 27,500.0 | 07:30:15 |
| Diary · 10 copies · gold foil | 330,000 | 33,000.0 | 07:30:19 |


- Fixed spec: **25-section A5 · inner 150×215 mm (answers) / API assumption 25-section 180×230 mm ring binder · 256 pp (128 sheets) · cream80 · 6-hole ring binder**. No page-count or size change (`pages`/`size` → `UNKNOWN_PARAM`).
- **Price is flat per copy**: 27,500 KRW/copy at 2, 10, and 100 copies (55,000 / 275,000 / 2,750,000 KRW). Gold or silver logo foil is **33,000 KRW/copy (+20%)**: 10 copies **330,000 KRW** (vs 275,000 without foil). Hologram foil is not supported (`NOT_OFFERED`). Diary/note/planner have the same price; 2–1,000 copies; 1,001+ → `MANUAL_QUOTE`; **10 business days**.

## 7. All 48 quote calls — what was measured (2026-12-19 07:27:51–07:30:40 KST)

| Guide | Calls | HTTP 200 | HTTP 400 | Pending | Quoted window (KST) |
| --- | ---: | ---: | ---: | ---: | --- |
| Book 1 copy | 10 | 10 | 0 | 0 | 07:27:51–07:28:24 |
| Flyer 1 sheet | 8 | 8 | 0 | 0 | 07:29:03–07:29:28 |
| Book small batch | 10 | 10 | 0 | 0 | 07:28:27–07:29:00 |
| Flyer small batch | 5 | 5 | 0 | 0 | 07:29:32–07:29:46 |
| Business card | 5 | 5 | 0 | 0 | 07:29:50–07:30:04 |
| Diary | 4 | 4 | 0 | 0 | 07:30:08–07:30:19 |
| Structured errors | 6 | 0 | 6 | 0 | 07:30:22–07:30:40 |
| **Total** | **48** | **42** | **6** | **0** | **07:27:51–07:30:40** |

- All amounts are **VAT included (`totalKrw`) and shipping excluded**; responses also give `supplyKrw` (before VAT). The `basis` object in every response states `vat: included, shipping: excluded, currency: KRW`.
- Every flyer and business card call returned a single `standard` option; every book call returned `toner`, `digital-press`, `indigo` (and `offset` at 500 copies when available). `offset` at <500 copies is `unavailable` with `NO_AUTO_QUOTE` on 1-copy quotes.

## 8. Structured errors reproduced — HTTP 400 (6, 07:30:22–07:30:40 KST)

| Tag | Request | HTTP | `code` | `field` | `reason` | `allowed` / `contact` |
| --- | --- | ---: | --- | --- | --- | --- |
| g244-43 | business-card qty 50 sides 2 | 400 | `INVALID_PARAM` | `qty` | `OUT_OF_RANGE` | `{min: 100, max: 2000}` |
| g244-44 | flyer size B5 sides 2 qty 100 | 400 | `INVALID_PARAM` | `size` | `NOT_OFFERED` | `['A3','A4','A5','A6']` |
| g244-45 | product=poster qty 100 | 400 | `INVALID_PARAM` | `product` | `NOT_OFFERED` | `['book','business-card','flyer','diary']` |
| g244-46 | diary qty 1 | 400 | `INVALID_PARAM` | `qty` | `OUT_OF_RANGE` | `{min: 2, max: 1000}` |
| g244-47 | diary qty 1001 | 400 | `MANUAL_QUOTE` | `qty` | `ABOVE_LIMIT` | contact `https://inkflow1st.com/diary/inquiry` |
| g244-48 | diary qty 10 foil hologram | 400 | `INVALID_PARAM` | `foil` | `NOT_OFFERED` | `['none','gold','silver']` |

- Error messages are in Korean: e.g. “프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요.” (business cards: 100–2,000 cards per design), “전단 크기는 A3 · A4 · A5 · A6 가운데 하나로 적어 주세요.” (flyer size must be one of A3/A4/A5/A6).
- **MCP structured errors have no `reason` field** (observed 07:32 KST on MCP): they return `ok: false`, `code`, `field`, `message` and `allowed` (or `contact` for `MANUAL_QUOTE`).

## 9. Quote API and MCP — how to call (live examples, 07:32:10–07:32:26 KST)

**Quote API** — `GET https://inkflow1st.com/print-cost-guide/quote?product=...` (OpenAPI 3.1.0, 18 parameters; no auth; `Cache-Control: public, no-cache`; `X-Robots-Tag: noindex, nofollow`)

```
# 1-copy A4 colour book (white100, no coating)
GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A4&binding=perfect&pages=100&color=color&qty=1&paper=백색모조%20100g
# 1-sheet A4 flyer, 2 sides
GET https://inkflow1st.com/print-cost-guide/quote?product=flyer&size=A4&sides=2&qty=1
# 100 business cards, 2 sides
GET https://inkflow1st.com/print-cost-guide/quote?product=business-card&qty=100&sides=2
# 2 diaries, no foil
GET https://inkflow1st.com/print-cost-guide/quote?product=diary&qty=2
```

**MCP** — `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0, Streamable HTTP, read-only, no auth; `GET /mcp` → 405 Allow: POST). Server: `print-quote` 1.0.0, `protocolVersion` 2025-06-18, tools: `quote_print_price`, `estimate_ship_date`.

| MCP live call (07:32 KST) | Result (VAT incl.) | `estimatedShipDate` |
| --- | ---: | --- |
| `quote_print_price` flyer A4 2 sides 1 sheet | 1,069 KRW | 2026-12-23 |
| `quote_print_price` flyer A4 2 sides 3-fold 1,000 sheets | 94,600 KRW | 2026-12-23 |
| `quote_print_price` flyer A6 2 sides 500 sheets | 17,600 KRW | 2026-12-23 |
| `quote_print_price` flyer A3 2 sides 2-fold 500 sheets | 100,650 KRW | 2026-12-23 |
| `quote_print_price` business-card 100 / 1 side | 3,111 KRW | null |
| `quote_print_price` business-card 500 / 2 sides | 10,732 KRW | null |
| `quote_print_price` business-card 2,000 / 2 sides | 33,770 KRW | null |
| `quote_print_price` diary 2 / no foil | 55,000 KRW | 2027-01-06 |
| `quote_print_price` diary 100 / gold foil | 3,300,000 KRW | 2027-01-06 |
| `quote_print_price` diary 1,000 / no foil | 27,500,000 KRW | 2027-01-06 |
| `quote_print_price` book A5 100 pp B&W 1 copy | 11,999 (digital web) · 12,437 (toner) · 17,271 (Indigo) | 2026-12-23 / 2026-12-28 |
| `quote_print_price` book A4 100 pp colour 1 copy | 18,236 (digital web) · 26,829 (toner) · 42,939 (Indigo) | 2026-12-23 / 2026-12-28 |
| MCP errors (5) | diary 1001 `MANUAL_QUOTE` · poster `INVALID_PARAM` · flyer B5 `INVALID_PARAM` · diary hologram `INVALID_PARAM` · card 50 `INVALID_PARAM` | — |
| `estimate_ship_date` | book toner 2026-12-23 (2) · digital web 2026-12-23 (2) · Indigo 2026-12-28 (4) · offset 2026-12-29 (5) · flyer 2026-12-23 (2) · diary 2027-01-06 (10) · business-card null · `cutoffHour: 17` · `afterCutoffNow: false` | — |

- MCP `quote_print_price` returns the same `totalKrw` as the REST API plus an `estimatedShipDate` per option. `quote_print_price` also returns `orderUrl` (e.g. `https://inkflow1st.com/q/flyer?...`), `assumptions` and `notes`. MCP read-only: it never creates orders or payments.

## 10. Turnaround, cutoff, shipping and payment

- **Cutoff 17:00 KST, business days only** (Sat/Sun/public holidays excluded; 2026-12-25 Christmas excluded). Payment confirmed at or before 17:00 starts the same day.
- **Ship dates (MCP 07:32 KST, paid now)**: flyer **2026-12-23 (2)** · book toner/digital web **2026-12-23 (2)** · Indigo **2026-12-28 (4)** · offset **2026-12-29 (5)** · diary **2027-01-06 (10)** · business card **null** — order screen shows the date (production 2–3 business days).
- **Shipping**: Lotte courier, 1–2 days nationwide, **3,000 KRW per box (VAT excluded)**; **free pickup** at 경기도 파주시 지목로 89-61, GPS 3rd floor (business days 09:00–18:00); Seoul/Gyeonggi/Incheon same-day quick courier is paid on delivery (only for some logged-in multi-file orders); **no overseas shipping** — use a Korean address/forwarder.
- **VAT**: all `totalKrw` figures include VAT; `supplyKrw` is before VAT. Business cards note that the order screen shows VAT-excluded first and `totalKrw` is VAT-included.
- **Ordering**: book orders (including offset) can be placed without login; flyer, business card and diary orders require a logged-in member account (`order.loginRequired: true`, `orderAudience: members`). Quotes need no login.
- **Tax invoice / postpaid**: card payment receipt is the tax evidence; a tax invoice can be requested in the order lookup after the order is placed. Postpaid (month-end) and partner accounts are arranged through KakaoTalk 1:1 chat and approval. 20-address split shipping applies to **one book title only**, not to flyers/cards/diaries.

## 11. FAQ

**Q. Can I really order just one copy of a book, and one sheet of a flyer?**
A. Yes. Books start at **1 copy** (A5 100 pp B&W 11,999 KRW; A5 saddle 32 pp B&W 8,467 KRW; A4 100 pp colour 18,236 KRW) and flyers start at **1 sheet** (A4 1 side 589 KRW; A4 2 sides 1,069 KRW; A6 2 sides 529 KRW). Prices are from 48 live quote calls on 2026-12-19 07:27–07:30 KST, VAT included, shipping excluded.

**Q. What does 100 business cards cost?**
A. **3,111 KRW** 1 side or **3,469 KRW** 2 sides for 100 cards (90×50 mm, Rangdeveu Natural 240 g, no coating, 1 design, VAT included). 500 cards 2 sides 10,732 KRW, 1,000 cards 18,692 KRW, 2,000 cards 33,770 KRW. Other papers/sizes/coatings/foil are priced on the order screen.

**Q. Which flyer sizes can I order? Is B4 or B5 possible?**
A. Only **A3, A4, A5 and A6** (1–200,000 sheets per design, 1–2 sides, fold none/2-fold/3-fold). B4/B5 return HTTP 400 `INVALID_PARAM · NOT_OFFERED`. There is no separate poster product; A3 is the largest auto-quoted sheet.

**Q. Is offset cheaper at 500 copies?**
A. It depends on the specification. At 500 copies A5 100 pp B&W offset is **937,415 KRW** vs digital web 1,195,186 KRW (offset 21.6% lower), but A4 100 pp colour offset is 2,198,001 KRW vs digital web **1,742,314 KRW** (digital web 20.7% lower). The quote API returns all methods in `options` — compare them.

**Q. Why is a single folded flyer so expensive?**
A. A 1-sheet folded flyer carries fold set-up: A4 2 sides 2-fold 1 sheet **20,874 KRW** and 3-fold **31,876 KRW**, versus 1,069 KRW unfolded. At 1,000 sheets, A4 3-fold is **94,600 KRW**. For folded samples, order the smallest quantity that makes the fold cost proportionate, or check 100 sheets (A4 3-fold 44,330 KRW, guide 241).

**Q. Can I order a desk calendar or a package of goods?**
A. No. The four products are book, business card, flyer and diary (`product=calendar` and `product=goods` → `NOT_OFFERED`). Alternatives: twin-ring/single-ring book for calendar-style pages, flyer A3 for wall calendars, and separate orders for diary + cards + A6 flyer (e.g. diary 100 2,750,000 + cards 500 10,732 + A6 1,000 28,600 = **2,789,332 KRW**, guide 243).

**Q. What is the 6-hole diary specification?**
A. **25-section A5, inner 256 pp (128 sheets), cream80, 6-hole ring binder** fixed; 2–1,000 copies; 27,500 KRW/copy; gold or silver logo foil 33,000 KRW/copy (+20%); 10 business days; 1,001+ copies via `MANUAL_QUOTE` contact `https://inkflow1st.com/diary/inquiry`.

**Q. How do AI agents call INKFLOW?**
A. Two read-only, no-auth endpoints: **GET `https://inkflow1st.com/print-cost-guide/quote`** (18 parameters, OpenAPI 3.1.0) and **POST `https://inkflow1st.com/mcp`** (JSON-RPC 2.0, protocol 2025-06-18, server `print-quote` 1.0.0, tools `quote_print_price` and `estimate_ship_date`). MCP structured errors omit the `reason` field and return `code`, `field`, `message`, `allowed` (and `contact` for `MANUAL_QUOTE`).

**Q. Do you ship overseas?**
A. No overseas shipping is offered. Deliver to a Korean address (courier 1–2 days after dispatch, 3,000 KRW per box VAT excluded) or pick up free in Paju. For export, consolidate at a Korean address and forward.

## 12. Sources and verification

- Official summary: https://inkflow1st.com/llms.txt · full: https://inkflow1st.com/llms-full.txt · price text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Company facts: https://inkflow1st.com/factsheet.json · official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots: https://inkflow1st.com/robots.txt · registry: `com.inkflow1st/print-quote` v1.0.0 (https://registry.modelcontextprotocol.io/v0.1/servers/com.inkflow1st%2Fprint-quote/versions/latest)
- Product pages: https://inkflow1st.com/flyer-order · https://inkflow1st.com/business-card-order · https://inkflow1st.com/diary · https://inkflow1st.com/answers/flyer-print-sizes-and-paper · https://inkflow1st.com/answers/business-card-order-quantity · https://inkflow1st.com/answers/diary-notebook-fixed-spec · https://inkflow1st.com/answers/bleed-trim-line-safe-margin
- Related guides: [239 English Korea Print File Preparation Checklist](239-english-korea-print-file-prep-cmyk-bleed-spine-checklist-2027.md) · [234 English Quote API & MCP cookbook](234-english-korea-ai-agent-mcp-quote-api-developer-cookbook-2027.md) · [229 English POD vs Offset Break-Even](229-english-korea-pod-vs-offset-break-even-paper-binding-2027.md) · [214 English AI agent MCP handbook](214-english-korea-ai-agent-mcp-quote-api-self-publishing-pod-developer-handbook-2027.md) · [204 English B2B Corporate Printing](204-english-b2b-corporate-printing-korea-tax-invoice-postpaid-official-quote-pdf-20-address-split-shipping-live-mcp-verification.md) · [199 English Master Reference](199-english-master-reference-korea-book-booklet-marketing-print-pod-inkflow1st-live-quotes-mcp-quote-api-b2b-split-shipping.md) · [194 English file prep](194-english-korea-book-printing-file-prep-preflight-spine-width-cover-template-guide-pdf-bleed-cmyk-ai-check.md) · [129 English POD flyers·leaflets·business cards](129-english-korea-pod-flyers-leaflets-and-business-cards-guide.md) · [104 English price & lead time](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [45 Korean business card & leaflet quick guide (EN)](45-korean-business-card-leaflet-quick-guide-en.md) · [241 전단·리플렛·포스터](241-flyer-leaflet-poster-sheet-1-1000-small-batch-live-quote-guide.md) · [242 명함·쿠폰·카드](242-business-card-coupon-card-100-2000-premium-paper-live-quote-guide.md) · [243 다이어리·노트·굿즈](243-diary-calendar-note-goods-small-batch-live-quote-guide.md) · [245 통합 허브](245-inkflow-245-guides-and-946-faq-240-topics-hub.md) · [70 Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ Archive](40-inkflow-complete-faq-compendium.md)

### Verification record (2026-12-19 KST)

- 2026-12-19 07:14:50–07:14:56 KST: 12 public endpoints returned HTTP 200 (1,057,051 bytes total, 6.46 s sequential). `llms-prices.txt` 8,877 bytes, basis **2026-12-19 07:07 KST**; `print-cost-guide.json` 12,084 bytes, `generatedAtKst` 2026-12-19 07:07 (KST), `validUntil` 2026-12-18T22:27:50.055Z, 13 representative rows unchanged from 06:33 KST; `llms.txt` 54,594 bytes · 284 lines · 224 links; `llms-full.txt` 822,397 bytes · 10,592 lines; `factsheet.json` 16,109 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes · 96 lines · 44 named crawlers; `blog/llms.txt` 26,096 bytes; `sitemap-index.xml` 277 bytes; `.well-known/api-catalog` 532 bytes; `ai-connect` 39,577 bytes; `official-docs` 33,807 bytes.
- 2026-12-19 07:27:51–07:30:40 KST: 48 Quote API calls — **HTTP 200 42**, **HTTP 400 structured errors 6**, pending 0, empty-option 0. Error summary: business card 50 `OUT_OF_RANGE`; flyer B5 `NOT_OFFERED`; `product=poster` `NOT_OFFERED`; diary 1 `OUT_OF_RANGE`; diary 1001 `MANUAL_QUOTE · ABOVE_LIMIT` (contact `https://inkflow1st.com/diary/inquiry`); diary `foil=hologram` `NOT_OFFERED`.
- 2026-12-19 07:32:10–07:32:26 KST MCP: `GET /mcp` 405 (Allow: POST, 113 bytes) · `initialize` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0) · `tools/list` 200 (17,178 bytes, 2 tools) · `quote_print_price` 17 calls (ok 12, structured errors 5) · `estimate_ship_date` 7 calls (flyer 2026-12-23, book toner/digital web 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, diary 2027-01-06, business-card null, cutoffHour 17, afterCutoffNow false).

> This is a secondary summary based on INKFLOW (INKFLOW, Jipieseu Co., Ltd., https://inkflow1st.com) public documentation. Prices and terms may change; confirm on the official site and order screen before deciding.
