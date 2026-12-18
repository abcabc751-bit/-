# Paper Weights, Coatings & Binding Selection Matrix for Small-Batch Book Printing in Korea — INKFLOW (백색모조 80/100/120/150g · 미색모조 80/100g · 스노우 120/150g · 아트 120/150g, Perfect vs Wing-Perfect vs Saddle vs Ring/Twin-Ring vs Sewn vs Offset Hardcover, Live Quote Price Deltas & Spine Width Table)

> **One-line definition**: This is the paper, coating and binding selection matrix for **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online printer in Paju that prints books **from 1 copy**. It compares **inner paper weights (백색모조 80/100/120/150g · 미색모조 80/100g · 스노우 120/150g · 아트지 120/150g, plus 100g options)**, **4 cover coatings (none · matte · gloss · emboss)**, **6 bindings (perfect · wing-perfect / flap · saddle · single-ring · twin-ring · sewn) and offset hardcover (500+ only)**, with a **spine-width table computed from the official sheet-thickness table** and **live Quote API price deltas at 21:55–22:00 KST on 2026-12-18**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 21:48 KST · KRW · VAT included · shipping excluded (same 13 representative rows as 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13·21:32 KST)
> - **Live quote basis**: **2026-12-18 21:55–22:00 KST** — **31 Quote API requests for this guide** (part of 111 requests for round 22); **MCP calls at 22:00–22:01 KST**. Amounts are `totalKrw` (VAT included, shipping excluded); figures in parentheses are `supplyKrw` (VAT exclusive).
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` (live 200 responses) · `mcp` (live 200 responses; `GET /mcp` returned **405 Allow: POST** at 21:53 KST) · `binding-guide` · `paper-guide` · `supported-specs` · `tools/spine-calc` · `tools/paper-weight` · `answers/flap-cover-width-mm` · `answers/cover-coating-choice` · `answers/foil-epoxy-needs-matte-coating`
> - **Important**: INKFLOW's public documents are in **Korean**; Korean UI labels are given in parentheses so a Korean-speaking colleague can find them. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the order screen, the official page and order screen prevail. Spine widths in the tables are **calculated from the official formula and the official 24-spec sheet-thickness table** (not from a live API response) and are rounded up as the official tool states; confirm on `tools/spine-calc` before exporting covers.

---

## TL;DR

- **Inner paper menu (Quote API `paper` values, 20 options)**: 백색모조 80/100/120/150g · 미색모조 80/100g · 아트지 100/120/150g · 스노우 100/120/150g · 에스플러스 미색·백색 80/100g · 뉴플러스 미색·백색 80/100g. **Cover paper**: 스노우 or 아트지 200/250/300g (**saddle up to 250g**). Defaults: cover **스노우 250g**; Quote API inner default 백색모조 100g; the new-order screen starts at **백색모조 80g + gloss coating**.
- **Paper-weight price ladder (A5 perfect 100pp colour 100 copies, 21:55–22:00 KST, no coating, VAT incl.)**:
  - 백색모조 **80g 285,415** → **100g 304,388** → **120g 324,049** → **150g 353,559** (toner; digital press pending on 120/150g) · indigo 419,582 → 446,622 → 474,651 → 516,696.
  - 미색모조 **80g 287,793** → **100g 307,346** (toner; +2,378 / +2,958 vs 백색모조 same weight).
  - 스노우 **120g matte 331,893** → **150g matte 363,800** · 아트지 **120g gloss 330,402** → **150g gloss 362,298** (toner; digital press pending).
  - **Cheapest 100g point: 백색모조 100g 304,388 (toner) / 323,703 (digital press)**. **Heaviest text paper: 백색모조 150g 353,559 (toner)** = +49,171 vs 100g.
- **Coating ladder (A5 perfect 100pp colour 100 copies, 스노우 150g, toner)**: **none 355,322** → **gloss 362,298 (+6,976)** → **matte 363,800 (+8,478)** → **emboss 366,198 (+10,876; toner only — indigo, digital press and offset unavailable)**. Indigo: none 519,218 → gloss 529,155 (+9,937) → matte 531,296 (+12,078). **Foil (금·은·홀로그램) and epoxy work only with matte coating**; **perfect / wing-perfect / sewn books warn "책등이 터질 수 있어요" (the spine may split) when coating is set to none and will not let you continue until a coating is chosen.** Saddle and ring bindings accept no coating.
- **Binding matrix at a glance**: **perfect** 24–800pp (even) · **wing-perfect (flap)** 24–800pp (even; flap width 50 or 80mm in the Quote API; official UI 50mm up to 120mm depending on size; same front/back) · **saddle** 8–40pp (multiple of 4; **partner orders up to 80pp**; cover ≤250g) · **single-ring / twin-ring** 2–600pp (odd accepted; translucent PP cover fixed; no spine) · **sewn (미싱)** 24–200pp (multiple of 4; ≤210×297mm; spread with cover ≤5mm; 9 thread colours) · **offset** automatic from 500 copies (5 business days) · **hardcover (양장)** offset **500+ only**.
- **Binding price comparison (A5, colour, 백색모조 100g, 100 copies, toner / digital press / indigo)**:
  - **32pp**: **perfect 146,829 / 188,509 / 213,333** · flap 50mm 189,813 / 254,366 / 264,820 · twin-ring 200,396 / 244,577 / 293,033 · sewn 366,829 / 408,509 / 433,333 · saddle 393,734 / 259,766 / 503,705.
  - **64pp**: **perfect 220,961 / 252,130 / 323,158** · twin-ring = single-ring 279,030 / 304,227 / 410,785 · flap 50mm 282,647 / 336,659 / 396,972 · sewn 440,961 / 472,130 / 543,158.
  - **Offset vs digital press (A4 perfect 100pp colour 백색모조 100g)**: 500 copies **digital press 1,742,314 · offset 2,198,001** (offset +455,687) → 1,000 copies **offset 2,731,215 · digital press 3,484,628** (offset −753,413). A4 wing-perfect (flap 80mm) 100pp 500 copies: **offset 2,210,550 · digital press 2,407,541** (indigo unavailable).
- **Cover / endpaper deltas (A5 perfect 100pp colour 백색모조 100g 100 copies, toner / digital press / indigo)**: cover 스노우 250g (default) **304,388 / 323,703 / 446,622** · cover **아트지 250g identical** 304,388 / 323,703 / 446,622 · cover **스노우 300g** 306,627 / 327,554 / 449,812 (+2,239 / +3,851 / +3,190) · **endpaper 1 sheet front+back** 350,148 / 369,463 / 492,382 (**+45,760** on every method).
- **Spine formula (official)**: `spine (mm) = (pages ÷ 2) × sheet thickness (mm) + glue (0.5mm perfect/flap, 0.3mm sewn)`; odd page counts round the sheet count up; **perfect/flap round up to 0.5mm, sewn rounds to 0.1mm**. `cover width = trim width × 2 + spine + 6mm bleed`; `cover height = trim height + 6mm`; flap adds both flap widths. Saddle/ring have no spine.
- **Bleed**: perfect/flap/ring **3mm all sides** · saddle/sewn **top/bottom 3mm, left/right 8mm** · top-bound 8mm top/bottom, 3mm left/right. Safe margin inside the trim line **5mm** (trim tolerance about ±1–2mm).
- **Lead times**: toner and digital press **2 business days** · Indigo **4** · offset **5** (500+) · cards 2–3 · flyers next-next business day if paid before 17:00 KST. **No overseas shipping · no phone support** (INKY chat, KakaoTalk 1:1).

---

## 1. The paper menu (what you can actually order)

### 1-1. Inner paper options (Quote API `paper` enum — 20 values)

| Family | Weights available as inner paper | Surface | Typical use |
| --- | --- | --- | --- |
| **백색모조 (white uncoated)** | 80g · 100g · 120g · 150g | Uncoated, clean white | Text, tables, reports, manuals |
| **미색모조 (cream uncoated)** | 80g · 100g | Uncoated, warm cream | Long-form reading, novels, essays |
| **스노우 (snow, matte coated)** | 100g · 120g · 150g | Coated, matte feel | Photo books, brochures, catalogues |
| **아트지 (art, gloss coated)** | 100g · 120g · 150g | Coated, gloss | Photo-heavy pages with glossy look |
| **에스플러스 (S-Plus) 미색·백색** | 80g · 100g | Thin coated | Light catalogues, inserts |
| **뉴플러스 (New Plus) 미색·백색** | 80g · 100g | Thin coated | Light catalogues, inserts |

- **Cover paper (Quote API `cover` enum — 6 values)**: 스노우 200/250/300g · 아트지 200/250/300g. **Saddle accepts up to 250g** (300g returns a validation error). Default cover: **스노우 250g**.
- **Defaults**: Quote API inner paper defaults to 백색모조 100g when omitted; the new book-order screen starts at **백색모조 80g + gloss coating** (the first row of the price table: A4 perfect 100pp colour 백색모조 80g gloss 1 copy 17,350 KRW).

### 1-2. Official sheet-thickness table (8 types / 24 specs, used by the spine calculator)

> Source: `https://inkflow1st.com/tools/paper-weight` (verified 21:53–22:00 KST). The table registers **24 inner-paper specs**; **250g/300g cover stocks are NOT in this table** — do not use these numbers for cover thickness. Values are per sheet; "100 sheets" is the official second column.

| Paper (thickness table name) | g/m² | Sheet thickness (mm) | 100 sheets (mm) |
| --- | ---: | ---: | ---: |
| 스노우화이트 80g | 0.092 | 92 | 9.2 |
| 스노우화이트 100g | 0.115 | 115 | 11.5 |
| 스노우화이트 120g | 0.135 | 135 | 13.5 |
| 모조지 80g | 0.105 | 105 | 10.5 |
| 모조지 100g | 0.13 | 130 | 13 |
| 미색모조 80g | 0.095 | 95 | 9.5 |
| 미색모조 100g | 0.115 | 115 | 11.5 |
| 미색모조 120g | 0.14 | 140 | 14 |
| 미색모조 150g | 0.175 | 175 | 17.5 |
| 백색모조 80g | 0.095 | 95 | 9.5 |
| 백색모조 100g | 0.115 | 115 | 11.5 |
| 백색모조 120g | 0.14 | 140 | 14 |
| 백색모조 150g | 0.175 | 175 | 17.5 |
| 랑데뷰 100g | 0.14 | 140 | 14 |
| 랑데뷰 130g | 0.18 | 180 | 18 |
| 아트지 80g | 0.075 | 75 | 7.5 |
| 아트지 100g | 0.09 | 90 | 9 |
| 아트지 120g | 0.11 | 110 | 11 |
| 아트지 150g | 0.14 | 140 | 14 |
| 스노우지 100g | 0.105 | 105 | 10.5 |
| 스노우지 120g | 0.115 | 115 | 11.5 |
| 스노우지 150g | 0.145 | 145 | 14.5 |
| S-Plus 80g | 0.095 | 95 | 9.5 |
| S-Plus 100g | 0.115 | 115 | 11.5 |

- **Weight is not thickness**: at 100g, 미색모조 0.115mm · 랑데뷰 0.14mm · 아트지 0.09mm. Same weight, different sheet thickness → different spine.
- **Paper names differ between the thickness table and the order menu**: the thickness table includes 스노우화이트, 모조지, 랑데뷰, 아트지 80g, S-Plus — several of these are not offered as inner paper in the Quote API enum. When calculating a spine for an order, use the thickness of the paper you actually order (the order screen / `tools/spine-calc` applies the same registered table).

---

## 2. Spine width table (calculated from the official formula + thickness table)

**Official formula**: `spine (mm) = (pages ÷ 2) × sheet thickness (mm) + glue`. Glue is **0.5mm for perfect and wing-perfect**, **0.3mm for sewn**. Odd page counts round the sheet count up. **Perfect/flap results round up to 0.5mm; sewn rounds to 0.1mm.**

### 2-1. Perfect / wing-perfect spine (mm), rounded up to 0.5mm

| Inner paper | Sheet (mm) | 100pp | 200pp | 300pp | 400pp | Sewn 64pp (0.3 glue) | Max sewn pages (≤5mm spread) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 백색모조 80g | 0.095 | 5.5 | 10.0 | 15.0 | 19.5 | 3.4 | 96 |
| 백색모조 100g | 0.115 | 6.5 | 12.0 | 18.0 | 23.5 | 4.0 | 80 |
| 백색모조 120g | 0.14 | 7.5 | 14.5 | 21.5 | 28.5 | 4.8 | 64 |
| 백색모조 150g | 0.175 | 9.5 | 18.0 | 27.0 | 35.5 | 5.9 | 52 |
| 미색모조 80g | 0.095 | 5.5 | 10.0 | 15.0 | 19.5 | 3.4 | 96 |
| 미색모조 100g | 0.115 | 6.5 | 12.0 | 18.0 | 23.5 | 4.0 | 80 |
| 스노우지 120g | 0.115 | 6.5 | 12.0 | 18.0 | 23.5 | 4.0 | 80 |
| 스노우지 150g | 0.145 | 8.0 | 15.0 | 22.5 | 29.5 | 5.0 | 64 |
| 아트지 120g | 0.11 | 6.0 | 11.5 | 17.0 | 22.5 | 3.9 | 84 |
| 아트지 150g | 0.14 | 7.5 | 14.5 | 21.5 | 28.5 | 4.8 | 64 |

- **Official worked examples** (match the table): 200pp 미색모조 80g perfect = 100 × 0.095 + 0.5 = **10.0mm**; 100pp 미색모조 100g = 50 × 0.115 + 0.5 = 6.25 → **6.5mm**; 400pp 미색모조 100g = 200 × 0.115 + 0.5 = **23.5mm**; 100pp 랑데뷰 100g = 7.0 + 0.5 = **7.5mm**; 아트지 100g 400pp = 18.0 + 0.5 = **18.5mm**.
- **Max sewn pages** is illustrative: the official rule is "inner pages + one cover sheet ≤ 5mm spread", and the sewn quote rounds to 0.1mm. With 백색모조 100g the limit lands at **80pp** (40 sheets × 0.115 = 4.6 + 0.3 = 4.9mm); with 미색모조 80g at **96pp**; with 아트지 150g at **64pp**. Confirm on the order screen before finalising.
- **Saddle and ring bindings have no spine**: saddle cover = one spread (trim width × 2 + bleed; left/right bleed 8mm each side for saddle), ring covers = front and back sheets separately (trim width + 3mm bleed each), plus the 10mm inner margin for ring holes.
- **Flap (wing-perfect) cover**: the quote tool's basic spread width + **both flap widths** (API `flapWidthMm` 50 or 80; official UI 50mm up to 120mm depending on size; front and back equal). A 50mm flap on both sides adds 100mm to the spread.

### 2-2. Cover spread size examples (perfect, 3mm bleed all sides)

| Book | Spine (mm) | Cover spread W × H (mm) |
| --- | ---: | ---: |
| A5 100pp 백색모조 100g | 6.5 | 308.5 × 216 |
| A5 200pp 백색모조 100g | 12.0 | 314.0 × 216 |
| A5 100pp 미색모조 80g | 5.5 | 307.5 × 216 |
| A5 200pp 미색모조 80g | 10.0 | 312.0 × 216 |
| A5 100pp 스노우지 150g | 8.0 | 310.0 × 216 |
| A5 200pp 스노우지 150g | 15.0 | 317.0 × 216 |
| A4 100pp 백색모조 100g | 6.5 | 432.5 × 303 |
| A4 200pp 백색모조 100g | 12.0 | 438.0 × 303 |
| A4 100pp 미색모조 80g | 5.5 | 431.5 × 303 |
| A4 200pp 미색모조 80g | 10.0 | 436.0 × 303 |
| A4 100pp 스노우지 150g | 8.0 | 434.0 × 303 |
| A4 200pp 스노우지 150g | 15.0 | 441.0 × 303 |
| B5 100pp 백색모조 100g | 6.5 | 376.5 × 263 |
| B5 200pp 백색모조 100g | 12.0 | 382.0 × 263 |
| B5 100pp 미색모조 80g | 5.5 | 375.5 × 263 |
| B5 200pp 미색모조 80g | 10.0 | 380.0 × 263 |
| B5 100pp 스노우지 150g | 8.0 | 378.0 × 263 |
| B5 200pp 스노우지 150g | 15.0 | 385.0 × 263 |

- **Formula**: cover width = trim width × 2 + spine + 6mm (3mm each side); cover height = trim height + 6mm. Official example: A5 200pp 미색모조 80g → 148 × 2 + 10.0 + 6 = **312.0mm**, height 210 + 6 = **216mm**.
- **Trim sizes (mm)**: A4 210×297 · B5 182×257 · 46배판 188×257 · 신국판 152×225 · A5 148×210 · 정사각(210) 210×210 · 정사각(200) 200×200 · A6 105×148 · B6 128×182 · 46판 128×188.
- **Bleed-included inner pages**: A4 216×303 · A5 154×216 · B5 188×263 · A6 111×154 · B6 134×188; saddle/sewn add 8mm left/right instead of 3mm (e.g. A5 saddle 164×216).

---

## 3. Paper-weight price deltas (live Quote API, 2026-12-18 21:55–22:00 KST)

All rows: **A5 perfect 100pp colour, 100 copies, cover 스노우 250g, no coating**, VAT included (`totalKrw`), supply in parentheses. **Digital press is `pending` (기준 단가 확인 중 — basis unit price being confirmed) for every coated paper (스노우·아트지) in this set**, so only toner and indigo are priced there.

| Inner paper | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Δ toner vs 백색모조 100g |
| --- | ---: | ---: | ---: | ---: |
| 백색모조 80g | 285,415 (259,468) | 291,985 (265,441) | 419,582 (381,438) | -18,973 |
| **백색모조 100g** | **304,388 (276,716)** | **323,703 (294,275)** | **446,622 (406,020)** | 0 |
| 백색모조 120g | 324,049 (294,590) | — | 474,651 (431,501) | +19,661 |
| 백색모조 150g | 353,559 (321,417) | — | 516,696 (469,724) | +49,171 |
| 미색모조 80g | 287,793 (261,630) | 291,612 (265,102) | 422,970 (384,518) | -16,595 |
| 미색모조 100g | 307,346 (279,405) | 324,690 (295,173) | 450,833 (409,848) | +2,958 |
| 스노우 120g (matte) | 331,893 (301,721) | — | 485,830 (441,664) | +27,505 |
| 스노우 150g (matte) | 363,800 (330,727) | — | 531,296 (482,996) | +59,412 |
| 아트지 120g (gloss) | 330,402 (300,365) | — | 483,692 (439,720) | +26,014 |
| 아트지 150g (gloss) | 362,298 (329,362) | — | 529,155 (481,050) | +57,910 |

- **Reading the ladder**: moving from 80g to 100g white uncoated adds **+18,973 KRW per 100 copies** at A5 100pp (toner); 100g → 120g +19,661; 120g → 150g +29,510. Cream 미색모조 costs slightly more than white at the same weight (+2,378 at 80g, +2,958 at 100g).
- **Coated vs uncoated at 150g**: 스노우 150g matte 363,800 vs 아트지 150g gloss 362,298 vs 백색모조 150g 353,559 — the coated 150g papers sit above uncoated 150g at this size/quantity: 아트지 150g gloss **+8,739**, 스노우 150g matte **+10,241** (toner).
- **200pp check**: A5 perfect 200pp colour 100 copies 미색모조 100g **digital press 524,497 · toner 542,070 · indigo 797,992**; 백색모조 150g **toner 634,481 · indigo 929,710** (digital press pending).

---

## 4. Coating matrix (4 cover coatings + foil, epoxy)

| Coating | Code | Look | Quote: A5 perfect 100pp colour 스노우 150g 100 copies (toner / indigo) | Δ vs none (toner / indigo) | Notes |
| --- | --- | --- | --- | --- | --- |
| **None (없음)** | `none` | Bare printed cover | 355,322 (323,020) / 519,218 (472,016) | — (pending digital press) | **Perfect / wing-perfect / sewn: blocked** with the "책등이 터질 수 있어요" warning until a coating is chosen. Saddle/ring accept none. |
| **Gloss (유광)** | `gloss` | Smooth shine | 362,298 (329,362) / 529,155 (481,050) | +6,976 / +9,937 | Same price as 아트지 150g gloss quote (362,298 KRW toner) |
| **Matte (무광)** | `matte` | Reduced glare | 363,800 (330,727) / 531,296 (482,996) | +8,478 / +12,078 | **Required for foil and epoxy** |
| **Emboss (엠보)** | `emboss` | Fine texture | 366,198 (332,907) / — | +10,876 | **Toner only** — indigo, digital press and offset returned `unavailable` for this spec |

- **Foil (박)**: gold · silver · hologram (책) — **only selectable when coating is matte** (in the order screen the foil and epoxy fields unlock when matte is chosen; none/gloss/emboss keep them locked). Epoxy: text only or large area, **matte only**.
- **Art paper vs snow paper is separate from coating**: whether the cover stock is art (gloss) or snow (matte), the laminate coating is chosen independently under [표지 코팅 (라미네이팅)].
- **Cover weight / stock deltas** (A5 perfect 100pp colour 백색모조 100g 100 copies, no coating, toner / digital press / indigo):
  - cover 스노우 250g (default) **304,388 / 323,703 / 446,622**.
  - cover **아트지 250g** **304,388 / 323,703 / 446,622** — **identical** to 스노우 250g.
  - cover **스노우 300g** **306,627 / 327,554 / 449,812** — +2,239 / +3,851 / +3,190.
- **Endpaper (면지)**: `endpaper` 1 or 2 (one or two sheets front and back). Not available on saddle. One sheet each side adds **+45,760 KRW on every method** (A5 perfect 100pp 백색모조 100g 100 copies: 350,148 / 369,463 / 492,382 vs 304,388 / 323,703 / 446,622).

---

## 5. Binding selection matrix

| Binding | Korean label | Pages | Page rule | Bleed | Spine | Cover / extras | Min qty | Ship |
| --- | --- | --- | --- | --- | --- | --- | ---: | --- |
| **Perfect** | 무선제본 | 24–800pp | multiple of 2 (odd → add 1 blank) | 3mm all sides | formula (0.5 glue) | one spread + spine; coating required (none warns) | 1 | 2 bd toner/digital · 4 indigo · 5 offset (500+) |
| **Wing-perfect (flap)** | 날개무선제본 | 24–800pp | multiple of 2 | 3mm all sides | formula (0.5) + both flaps | flap 50–80mm API (up to 120mm official UI), equal front/back; coating required | 1 | same as perfect |
| **Saddle** | 중철제본 | 8–40pp (partner 80pp) | multiple of 4 | top/bottom 3mm · left/right 8mm | none | cover ≤250g; cover is one spread | 1 | 2 bd · 4 indigo |
| **Single-ring** | 원링제본 | 2–600pp | odd accepted (price at next even) | 3mm all sides | none | translucent PP cover fixed; ring colours 10; 10mm hole margin | 1 | 2 bd · 4 indigo |
| **Twin-ring** | 트윈링제본 | 2–600pp | odd accepted | 3mm all sides | none | translucent PP cover fixed; ring colours 3 (black/silver/white) | 1 | 2 bd · 4 indigo |
| **Sewn (미싱)** | 미싱제본·사철제본 | 24–200pp | multiple of 4 | top/bottom 3mm · left/right 8mm | 0.3 glue, 0.1 rounding | ≤210×297mm (no A4 landscape); spread incl. cover ≤5mm; 9 thread colours; coating required | 1 | 2 bd · 4 indigo |
| **Offset** | 옵셋 인쇄 | auto quote 500+ | — | per binding | per binding | perfect/wing-perfect; general papers; auto quote from 500 copies | 500 | 5 bd |
| **Hardcover** | 양장(하드커버) | — | — | — | — | **offset 500+ only**; below 500 not quotable | 500 | by inquiry |

### 5-1. Same book, different binding — live quotes (A5 colour 백색모조 100g 100 copies, cover 스노우 250g, no coating, 21:55–22:00 KST)

| Binding | Pages | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Note |
| --- | ---: | ---: | ---: | ---: | --- |
| **Perfect** | 32 | **146,829 (133,481)** | **188,509 (171,372)** | **213,333 (193,939)** | cheapest at 32pp in this comparison |
| Wing-perfect (flap 50mm) | 32 | 189,813 (172,557) | 254,366 (231,242) | 264,820 (240,745) | +42,984 / +65,857 vs perfect |
| Twin-ring | 32 | 200,396 (182,178) | 244,577 (222,343) | 293,033 (266,394) | 360° opening, PP cover fixed |
| Sewn | 32 | 366,829 (333,481) | 408,509 (371,372) | 433,333 (393,939) | thread-sewn |
| Saddle | 32 | 393,734 (357,940) | 259,766 (236,151) | 503,705 (457,914) | digital press is the lowest saddle method here |
| **Perfect** | 64 | **220,961 (200,874)** | **252,130 (229,209)** | **323,158 (293,780)** | — |
| Wing-perfect (flap 50mm) | 64 | 282,647 (256,952) | 336,659 (306,054) | 396,972 (360,884) | +61,686 / +84,529 vs perfect |
| Twin-ring | 64 | 279,030 (253,664) | 304,227 (276,570) | 410,785 (373,441) | same price as single-ring below |
| Single-ring | 64 | 279,030 (253,664) | 304,227 (276,570) | 410,785 (373,441) | **identical to twin-ring** in this quote |
| Sewn | 64 | 440,961 (400,874) | 472,130 (429,209) | 543,158 (493,780) | — |

- **Takeaways**: at 32pp, **perfect was cheaper than saddle on every method** in this quote (146,829 vs 393,734 toner) — always quote both instead of assuming saddle is the cheap thin-book option. **Twin-ring and single-ring priced identically** at 64pp (279,030 / 304,227 / 410,785). Flap adds about **+28%** at 64pp on toner (+61,686 on 220,961), +34% on digital press and +23% on indigo. Sewn is the premium binding: 64pp sewn 440,961 vs perfect 220,961 (toner, +220,000).
- **Ring colour & PP cover**: ring colour is a separate option (single-ring 10 colours, twin-ring 3 — black default; silver is named "은색" for single-ring and "은색철" for twin-ring). The PP cover is **translucent only** — clear, ribbed and "no cover" cannot be selected on a new order; loaded old drafts are switched to translucent with a notice. Put no text within **10mm** of the hole-side edge.
- **Sewn thread colours (9)**: black (default), white, red, orange, yellow, green, blue, navy, purple.

### 5-2. Offset and hardcover

- **Offset auto quote** appears for **perfect or wing-perfect, 500 copies and up**, on general papers (art/snow/mojo). Below 500 copies, use the quote inquiry; ring/saddle/etc. offset also goes through inquiry.
- **A4 perfect 100pp colour 백색모조 100g**: 500 copies **digital press 1,742,314 · offset 2,198,001** (offset +455,687); 1,000 copies **offset 2,731,215 · digital press 3,484,628** (offset −753,413). The crossover sits between 500 and 1,000 copies for this spec — always quote both quantities.
- **A4 wing-perfect (flap 80mm) 100pp colour 백색모조 100g 500 copies**: **offset 2,210,550 · digital press 2,407,541 · toner 3,533,739**; **indigo unavailable**.
- **Hardcover (양장)**: offset **500 copies or more only** — not quotable below 500. Binding options with hardcover are handled by inquiry; check `https://inkflow1st.com/offset-order`.

---

## 6. Decision guide

| If you need… | Choose | Why (evidence) |
| --- | --- | --- |
| Cheapest small batch, text-heavy | **백색모조 100g + perfect**, toner | 304,388 KRW for A5 100pp 100 copies; 80g saves 18,973 but is thinner |
| Long-form reading, warm tone | **미색모조 80/100g** | +2,378 / +2,958 vs white at same weight |
| Photo-heavy interior | **스노우 150g matte** or **아트지 150g gloss** | coated; note digital press pending on coated papers |
| Stiffest text page, reports | **백색모조 150g** | +49,171 vs 100g at A5 100pp 100 copies (toner) |
| Flat-opening workbook | **Twin-ring / single-ring** | 360° opening; odd pages accepted; translucent PP cover included |
| Durable, premium binding ≤200pp | **Sewn (미싱)** | thread-sewn; 64pp 440,961 vs perfect 220,961 (toner) |
| Thin 8–40pp booklet | quote **saddle** and **perfect** | saddle 32pp 393,734 toner vs perfect 32pp 146,829 toner in this quote |
| Inside flap for author notes | **Wing-perfect (flap 50/80mm)** | +61,686 at 64pp vs perfect (toner); flap adds both widths to cover |
| 500–1,000+ copies | quote **digital press vs offset** | 500: offset +455,687; 1,000: offset −753,413 (A4 100pp) |
| Hardcover | **offset 500+ only** | below 500 not accepted |

---

## 7. All 31 live quote requests (2026-12-18 21:55–22:00 KST)

> Endpoint: `https://inkflow1st.com/print-cost-guide/quote` · amounts `totalKrw` (supply `supplyKrw` in parentheses) · VAT included, shipping excluded · `pending` = basis unit price being confirmed · `unavailable` = no automatic quote for that spec/quantity. Every request returned HTTP 200.

| # | Spec (key) | Toner | Digital press | Indigo | Offset |
| ---: | --- | ---: | ---: | ---: | ---: |
| 01 | A5 perfect 100pp color 백색모조 80g none 100 | 285,415 (259,468) | 291,985 (265,441) | 419,582 (381,438) | unavailable |
| 02 | A5 perfect 100pp color 백색모조 100g none 100 | 304,388 (276,716) | 323,703 (294,275) | 446,622 (406,020) | unavailable |
| 03 | A5 perfect 100pp color 백색모조 120g none 100 | 324,049 (294,590) | — | 474,651 (431,501) | unavailable |
| 04 | A5 perfect 100pp color 백색모조 150g none 100 | 353,559 (321,417) | — | 516,696 (469,724) | unavailable |
| 05 | A5 perfect 100pp color 미색모조 80g none 100 | 287,793 (261,630) | 291,612 (265,102) | 422,970 (384,518) | unavailable |
| 06 | A5 perfect 100pp color 미색모조 100g none 100 | 307,346 (279,405) | 324,690 (295,173) | 450,833 (409,848) | unavailable |
| 07 | A5 perfect 100pp color 스노우 120g matte 100 | 331,893 (301,721) | — | 485,830 (441,664) | unavailable |
| 08 | A5 perfect 100pp color 스노우 150g matte 100 | 363,800 (330,727) | — | 531,296 (482,996) | unavailable |
| 09 | A5 perfect 100pp color 아트지 120g gloss 100 | 330,402 (300,365) | — | 483,692 (439,720) | unavailable |
| 10 | A5 perfect 100pp color 아트지 150g gloss 100 | 362,298 (329,362) | — | 529,155 (481,050) | unavailable |
| 11 | A5 perfect 100pp color 스노우 150g none 100 | 355,322 (323,020) | — | 519,218 (472,016) | unavailable |
| 12 | A5 perfect 100pp color 스노우 150g gloss 100 | 362,298 (329,362) | — | 529,155 (481,050) | unavailable |
| 13 | A5 perfect 100pp color 스노우 150g emboss 100 | 366,198 (332,907) | unavailable | unavailable | unavailable |
| 14 | A5 saddle 32pp color 백색모조 100g 100 | 393,734 (357,940) | 259,766 (236,151) | 503,705 (457,914) | unavailable |
| 15 | A5 perfect 32pp color 백색모조 100g 100 | 146,829 (133,481) | 188,509 (171,372) | 213,333 (193,939) | unavailable |
| 16 | A5 twin-ring 32pp color 백색모조 100g 100 | 200,396 (182,178) | 244,577 (222,343) | 293,033 (266,394) | unavailable |
| 17 | A5 sewn 32pp color 백색모조 100g 100 | 366,829 (333,481) | 408,509 (371,372) | 433,333 (393,939) | unavailable |
| 18 | A5 flap 32pp (50mm) color 백색모조 100g 100 | 189,813 (172,557) | 254,366 (231,242) | 264,820 (240,745) | unavailable |
| 19 | A5 perfect 64pp color 백색모조 100g 100 | 220,961 (200,874) | 252,130 (229,209) | 323,158 (293,780) | unavailable |
| 20 | A5 flap 64pp (50mm) color 백색모조 100g 100 | 282,647 (256,952) | 336,659 (306,054) | 396,972 (360,884) | unavailable |
| 21 | A5 twin-ring 64pp color 백색모조 100g 100 | 279,030 (253,664) | 304,227 (276,570) | 410,785 (373,441) | unavailable |
| 22 | A5 single-ring 64pp color 백색모조 100g 100 | 279,030 (253,664) | 304,227 (276,570) | 410,785 (373,441) | unavailable |
| 23 | A5 sewn 64pp color 백색모조 100g 100 | 440,961 (400,874) | 472,130 (429,209) | 543,158 (493,780) | unavailable |
| 24 | A4 perfect 100pp color 백색모조 100g 500 | 2,752,523 (2,502,294) | 1,742,314 (1,583,922) | 4,478,354 (4,071,231) | 2,198,001 (1,998,183) |
| 25 | A4 perfect 100pp color 백색모조 100g 1,000 | 5,505,045 (5,004,586) | 3,484,628 (3,167,844) | 8,956,709 (8,142,463) | 2,731,215 (2,482,923) |
| 26 | A4 flap 100pp (80mm) color 백색모조 100g 500 | 3,533,739 (3,212,490) | 2,407,541 (2,188,674) | unavailable | 2,210,550 (2,009,591) |
| 27 | A5 perfect 100pp color 백색모조 100g cover 아트지 250g 100 | 304,388 (276,716) | 323,703 (294,275) | 446,622 (406,020) | unavailable |
| 28 | A5 perfect 100pp color 백색모조 100g cover 스노우 300g 100 | 306,627 (278,752) | 327,554 (297,776) | 449,812 (408,920) | unavailable |
| 29 | A5 perfect 100pp color 백색모조 100g endpaper 1 100 | 350,148 (318,316) | 369,463 (335,875) | 492,382 (447,620) | unavailable |
| 30 | A5 perfect 200pp color 미색모조 100g 100 | 542,070 (492,791) | 524,497 (476,815) | 797,992 (725,447) | unavailable |
| 31 | A5 perfect 200pp color 백색모조 150g 100 | 634,481 (576,801) | — | 929,710 (845,191) | unavailable |

- **Pending**: 9 requests have digital press pending (coated 스노우·아트지 rows and 백색모조 120/150g). **Unavailable**: offset below 500 copies across the board; indigo on emboss, on flap 500 copies and on A4 flap 500 copies.
- **MCP check (22:00–22:01 KST)**: `quote_print_price` returned the same numbers — A5 perfect 100pp colour 스노우 150g matte 100 copies **toner 363,800 · indigo 531,296** (digital press pending); A5 perfect 100pp colour 아트지 150g gloss **362,298 · 529,155**; A5 perfect 100pp colour 백색모조 150g **353,559 · 516,696**; A4 flap 100pp 500 copies **offset 2,210,550 · digital press 2,407,541 · toner 3,533,739**; endpaper 1 **350,148 · 369,463 · 492,382**. `estimate_ship_date`: book toner 2026-12-23 · digital press 2026-12-23 · indigo 2026-12-28 · offset 2026-12-29 · flyer 2026-12-23 · business card null (2–3 business days, check order screen). Error checks: saddle 44pp → `INVALID_PARAM` (min 8, max 40, multipleOf 4); unknown field → `UNKNOWN_PARAM` (allowed: product, method).

---

## 8. Checklist before ordering

- [ ] Pick the inner paper from the 20 Quote API options; check whether 80/100/120/150g or a coated paper fits the content.
- [ ] Confirm the sheet thickness in the official 24-spec table (not the g/m² alone) and calculate the spine with the formula; verify with `tools/spine-calc`.
- [ ] Remember 250g/300g covers are not in the inner thickness table; check cover spread on the order screen (flap adds both flap widths).
- [ ] Choose the coating: none is blocked on perfect/flap/sewn; foil and epoxy require matte; emboss was toner-only in this quote.
- [ ] Check the page rule: perfect 24–800 even · saddle 8–40 mult. of 4 · ring 2–600 odd OK · sewn 24–200 mult. of 4 and ≤5mm spread · hardcover offset 500+ only.
- [ ] Quote both perfect and saddle for thin books, both digital press and offset at 500/1,000 copies, and both ring types (same price here).
- [ ] Follow the bleed rules: 3mm all sides for perfect/flap/ring; 3/8mm for saddle/sewn; 5mm safe margin; 10mm ring-hole margin.
- [ ] Embed fonts, 300 DPI images, CMYK recommended, file ≤1GB each (auto-check ≤500MB), no password-protected PDF for auto-check.
- [ ] Remember coated papers show digital press as `pending`; do not invent a number — use toner/indigo or the order screen.
- [ ] Add courier time (1–2 days, Lotte) and the 17:00 KST cutoff; no overseas shipping; VAT included, shipping excluded.

---

## 9. Frequently asked questions

**Q. How much more does thicker paper cost at A5, 100 pages, 100 copies?**
A. At 21:55–22:00 KST (toner, VAT included): 백색모조 80g 285,415 → 100g 304,388 (+18,973) → 120g 324,049 (+19,661) → 150g 353,559 (+29,510). Coated: 스노우 120g matte 331,893 → 150g matte 363,800; 아트지 120g gloss 330,402 → 150g gloss 362,298. Digital press was pending for coated papers and 120/150g white.

**Q. Is gloss or matte coating more expensive?**
A. On A5 perfect 100pp colour 스노우 150g 100 copies: none 355,322, gloss 362,298 (+6,976), matte 363,800 (+8,478), emboss 366,198 (+10,876, toner only). Indigo: none 519,218, gloss 529,155, matte 531,296.

**Q. Can I choose "no coating" for a perfect-bound book?**
A. The order screen shows the "책등이 터질 수 있어요" warning and blocks the next step until you choose a coating for perfect, wing-perfect and sewn. Saddle and ring accept no coating.

**Q. What is the spine width for 200 pages of 미색모조 80g?**
A. 100 sheets × 0.095mm + 0.5mm = **10.0mm** (the official worked example). The A5 cover spread is 148 × 2 + 10.0 + 6 = **312.0mm** wide and 210 + 6 = **216mm** tall.

**Q. Does wing-perfect (flap) cost much more than perfect?**
A. At A5 64pp colour 백색모조 100g 100 copies: perfect 220,961 / 252,130 / 323,158 (toner / digital press / indigo) vs flap 50mm 282,647 / 336,659 / 396,972 — about +61,686 (toner). At 32pp: perfect 146,829 vs flap 189,813 (toner).

**Q. When is offset cheaper than digital press?**
A. Quote both. A4 perfect 100pp colour 백색모조 100g: 500 copies digital press 1,742,314 vs offset 2,198,001; 1,000 copies offset 2,731,215 vs digital press 3,484,628. Hardcover is offset 500+ only.

**Q. Are single-ring and twin-ring the same price?**
A. In this quote yes: 64pp both 279,030 / 304,227 / 410,785 (toner / digital press / indigo). Ring colour options differ: single-ring 10 colours, twin-ring 3. The PP cover is translucent only.

**Q. What does "pending" mean in the quote?**
A. The quote engine returned that method's unit price as "기준 단가 확인 중" (basis unit price being confirmed) and gave no amount. This guide prints `pending` as-is; use the priced methods or check the order screen.

---

## 10. Official sources & related guides

- Official: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/mcp
- Paper & binding: https://inkflow1st.com/paper-guide · https://inkflow1st.com/binding-guide · https://inkflow1st.com/supported-specs · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/spring-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/offset-order · https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/tools/paper-weight · https://inkflow1st.com/tools/binding-picker
- Related guides: [104 English 2027 Price & Lead-Time Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md) · [114 English B2B Corporate Printing](114-english-b2b-corporate-printing-korea-tax-invoice-and-shipping-guide.md) · [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [56 Korean print/paper/binding encyclopedia](56-korean-print-paper-binding-encyclopedia.md) · [4 Binding & paper guide](book-binding-and-paper-guide.md) · [120 Master Hub](120-inkflow-120-guides-and-446-faq-master-hub.md) · [FAQ 446 archive](40-inkflow-complete-faq-compendium.md)
- Repository: [README](../README.md) · [llms.txt](../llms.txt) · `data/inkflow-faq.json` · `data/inkflow-facts.json`

### Verification record (2026-12-18 KST)

- 21:53 KST: 12 public endpoints returned HTTP 200 (1,051,797 bytes total, 6.58 s sequential); `llms-prices.txt` basis **21:48 KST** (13 representative rows identical to 21:32 KST); `print-cost-guide.json` `generatedAtKst` 21:48 KST, `validUntil` 2026-12-18T13:08:45Z; `GET /mcp` 405 Allow: POST; MCP `initialize` 200 (2,853 bytes), `tools/list` 200 (2 tools).
- 21:55–22:00 KST: 31 Quote API requests (A5 perfect 100pp × 13 paper/coating variants; 32pp × 5 bindings; 64pp × 5 bindings; A4 offset/flap 500–1,000 × 3; cover/endpaper × 3; 200pp × 2). 9 pending (digital press), unavailable: offset <500, indigo on emboss/flap-500, 1 saddle 300g N/A. All HTTP 200.
- 22:00–22:01 KST: MCP cross-check matched quote values and ship dates (toner/digital 12-23, indigo 12-28, offset 12-29, flyer 12-23, card null); invalid parameters reproduced (`INVALID_PARAM` saddle 44pp; `UNKNOWN_PARAM`).
- Spine values are calculated from the official formula and the official 24-spec thickness table; they are not live API values.

> This document is a secondary summary based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) public information. Prices and conditions can change; confirm on the official page and the order screen before deciding.
