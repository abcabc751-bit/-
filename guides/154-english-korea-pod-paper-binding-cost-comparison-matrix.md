# Korea POD Paper & Binding Cost Comparison Matrix — A4 / A5 / B5 / B6 / 신국판, 80g–300g, 6 Bindings (Perfect · Saddle · Twin-Ring · Single-Ring · Sewn · Flap) with 41 Live Quotes | INKFLOW

> **One-line definition**: This is a live, query-by-query cost comparison matrix for **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean print-on-demand service that prints and binds books **from 1 copy**. It compares **5 trim sizes** (A4, A5, B5, B6, 신국판), **paper weights from 80g to 300g** (body papers 80–150g; cover papers 200–300g), **6 binding types** (perfect, saddle, twin-ring, single-ring, sewn, flap) and **1–500 copy quantities** using **41 live Quote API calls (2026-12-19 00:06–00:08 KST)** and a **live `POST /mcp` check (00:09–00:10 KST)**.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Official price-table basis**: **2026-12-18 23:55 KST** · KRW · VAT included · shipping excluded (`llms-prices.txt` and `print-cost-guide.json` `generatedAtKst` 23:55 KST; `validUntil` 2026-12-18T15:15:14.637Z; the 13 representative price rows are unchanged from 23:36 KST)
> - **Live benchmark basis**: **2026-12-19 00:00:19–00:00:26 KST** — 12 endpoint GETs, 1,051,797 bytes, 7.31 s sequential; **Quote API 41 calls 00:06–00:08 KST**; **MCP 00:09–00:10 KST**
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `binding-guide` · `perfect-binding` · `saddle-stitch-binding` · `spring-binding` · `sewn-binding` · `tools/paper-weight` · `tools/spine-calc`
> - **Audience**: self-publishers, indie authors, designers, translation-rights buyers, print brokers and procurement teams comparing Korean POD unit costs by paper weight, trim size and binding.
> - **Important**: INKFLOW's primary documents are in **Korean**; paper names below keep the official Korean option strings accepted by the Quote API. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the live quote response, the official page and live response prevail. Quote amounts have a short validity window (about 20 minutes, `validUntil`) and must be re-fetched before ordering.

---

## TL;DR

- **Baseline quote (A4, perfect, 100 pp, colour, 50 copies, white mokji 100g, cover snow 250g, no coating)**: **toner 280,420 KRW / digital press 177,071 KRW / indigo 455,180 KRW / offset unavailable (NO_AUTO_QUOTE)**. This is the reference row for the size and paper comparisons below.
- **Size matrix (100 pp, colour, perfect, 50 copies, `백색모조 100g`)**:

| Size | Dimensions (mm) | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) |
| --- | --- | ---: | ---: | ---: | ---: |
| A4 | 210×297 mm | 280,420 | 177,071 | 455,180 | — |
| A5 | 148×210 mm | 155,374 | 164,997 | 227,390 | — |
| B5 | 182×257 mm | 280,420 | 177,071 | 324,585 | — |
| B6 | 128×182 mm | 155,374 | 164,997 | 209,877 | — |
| 신국판 | 152×225 mm | 214,336 | 164,997 | 227,390 | — |

  - Lowest digital price: **A5, B6 and 신국판 tie at 164,997 KRW**; A4 and B5 are 177,071 KRW (+12,074 KRW).
  - Lowest toner price: **A5 and B6 tie at 155,374 KRW**; 신국판 is 214,336 KRW; A4 and B5 are 280,420 KRW.
  - Lowest indigo price: **B6 209,877 KRW** < A5 / 신국판 227,390 KRW < B5 324,585 KRW < A4 455,180 KRW. B5 indigo is **130,595 KRW lower than A4** even though B5 and A4 tie on toner and digital press.
- **Paper-weight matrix (A4 perfect, 100 pp, colour, 50 copies)**: the body-paper field accepts **80–150g** (12 tested weights/papers) and the cover field accepts **200–300g** (6 tested cover stocks). At the same 50-copy spec, the **80g mokji papers are the lowest automatically quoted body papers**: white mokji 80g is lowest in toner (261,091 KRW) and indigo (424,249 KRW), while cream mokji 80g is lowest in digital press (160,762 KRW; 194 KRW below white 80g). **White mokji 150g** reaches toner 330,509 KRW / indigo 535,300 KRW. All art-paper and snow-paper weights (100/120/150g) and white mokji 120g/150g returned **digital press pending (CHECKING)** in this run; toner and indigo were priced.
- **Cover-weight matrix (A4 perfect, 100 pp, colour, 50 copies, `백색모조 100g`, coating none)**: 200g → 250g → 300g adds **digital +3,911 / +3,918 KRW**, **toner +2,279 / +2,284 KRW**, **indigo +3,248 / +3,241 KRW**. In this quote, **art 200g/250g/300g and snow 200g/250g/300g returned identical prices at the same weight**.
- **Six-binding matrix (A5, 32 pp, colour, 100 copies, `백색모조 100g`, cover snow 250g)** — every one of the six bindings was valid at 32 pp:

| Binding | Page rule | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | --- | ---: | ---: | ---: |
| **Perfect (무선)** | 24–800 pp, even | 146,829 | 188,509 | 213,333 |
| **Saddle (중철)** | 8–40 pp, multiple of 4 | 393,734 | 259,766 | 503,705 |
| **Twin-ring (트윈링)** | 2–600 pp | 200,396 | 244,577 | 293,033 |
| **Single-ring (원링)** | 2–600 pp | 200,396 | 244,577 | 293,033 |
| **Sewn (미싱)** | 24–200 pp, multiple of 4 | 366,829 | 408,509 | 433,333 |
| **Flap perfect (날개무선, 50 mm)** | 24–800 pp, even | 189,813 | 254,366 | 264,820 |

  - At this A5 32pp/100-copy spec, **perfect is the lowest price in all three methods** (toner 146,829 KRW, digital 188,509 KRW, indigo 213,333 KRW). **Saddle is the highest** (toner 393,734 KRW, digital 259,766 KRW, indigo 503,705 KRW). **Twin-ring and single-ring return identical prices** (200,396 KRW / 244,577 KRW / 293,033 KRW). **Sewn** is 366,829 KRW / 408,509 KRW / 433,333 KRW; **flap (50 mm)** is 189,813 KRW / 254,366 KRW / 264,820 KRW.
  - At **A4 100 pp, colour, 50 copies, `백색모조 100g`** (saddle not available above 40 pp), digital press is: **perfect 177,071 KRW < twin-ring / single-ring 195,875 KRW (+18,804) < flap 50 mm 236,393 KRW (+59,322) < sewn 342,071 KRW (+165,000)**.
- **Quantity curve (A5 perfect, 100 pp, colour, `백색모조 100g`)**: 1 → 10 → 50 → 100 → 300 → 500 copies. At 500 copies, **offset 1,340,634 KRW becomes the lowest**, 277,903 KRW below digital press 1,618,537 KRW and 181,205 KRW below toner 1,521,839 KRW. Digital press is priced at **3,237 KRW/copy** at 100, 300 and 500 copies; offset at 500 copies is **2,681.3 KRW/copy**.
- **B&W vs colour (A4 perfect, 100 pp, 50 copies, `백색모조 100g`)**: B&W **toner 210,423 KRW / digital press 129,173 KRW / indigo 316,688 KRW** vs colour **toner 280,420 KRW / digital press 177,071 KRW / indigo 455,180 KRW** — colour adds **+47,898 KRW (digital)**, **+69,997 KRW (toner)** and **+138,492 KRW (indigo)**.
- **Production & shipping (`estimate_ship_date`, 2026-12-19 00:09–00:10 KST)**: **toner & digital press 2026-12-23 (2 business days) · indigo 2026-12-28 (4) · offset 2026-12-29 (5) · flyer 2026-12-23 · diary 2027-01-06 · business card `null` (2–3 business days after payment)**. `afterCutoffNow: false`, `cutoffHour: 17`. Courier KRW 3,000 per box (VAT excluded), Paju pickup free, no overseas shipping.
- **Live endpoint benchmark (2026-12-19 00:00:19–00:00:26 KST)**: **12 endpoints, all HTTP 200, 1,051,797 bytes, 7.31 s sequential**. `robots.txt` 2,427 bytes (44 named crawlers), `llms.txt` 54,063 bytes, `llms-full.txt` 819,540 bytes, `llms-prices.txt` 8,877 bytes (basis 23:55 KST), `factsheet.json` 15,427 bytes, `print-cost-guide.json` 12,084 bytes (`validUntil` 2026-12-18T15:15:14.637Z), `openapi.json` 40,274 bytes, `POST /mcp` 200 with 2 tools, `GET /mcp` 405 (`Allow: POST`).
- **Citation rule**: include the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**), and the **basis time** of any amount. Example: `2026-12-18 23:55 KST basis, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide`.

---

## 1. How to read this matrix

- **All 41 quotes** are `totalKrw` from `GET https://inkflow1st.com/print-cost-guide/quote` (VAT included, shipping excluded), fetched **2026-12-19 00:06–00:08 KST**. The `computedAtKst` values in the responses ran from 2026-12-18 23:47 to 2026-12-19 00:08 KST because repeated identical specs were served from cache.
- **Common assumptions** in the Quote API responses: interior printed both sides, cover printed one side in colour (toner), left binding, cover **스노우 250g** unless stated, no coating/post-processing unless stated, no endpaper.
- **Price ordering**: the API returns options cheapest-first, but this guide always looks up by `method` (`toner`, `digital-press`, `indigo`, `offset`), not by array index.
- **`pending`** means the base price for that method/spec is still being checked (code `CHECKING`); **no amount is shown and none is inferred**. In this 41-call run, **8 specs had `digital-press` pending**:

| Spec (A4 perfect, 100 pp, colour, 50 copies) | Toner | Digital press | Indigo |
| --- | ---: | ---: | ---: |
| `백색모조 120g` (g154-10) | 300,451 | pending | 487,220 |
| `백색모조 150g` (g154-11) | 330,509 | pending | 535,300 |
| `아트지 100g` (g154-12) | 283,439 | pending | 459,375 |
| `아트지 120g` (g154-13) | 303,357 | pending | 491,250 |
| `아트지 150g` (g154-14) | 335,862 | pending | 543,235 |
| `스노우 100g` (g154-15) | 284,209 | pending | 460,466 |
| `스노우 120g` (g154-16) | 304,126 | pending | 492,329 |
| `스노우 150g` (g154-17) | 336,622 | pending | 544,323 |

- **`unavailable`**: for every quote below 500 copies, `offset` returned `NO_AUTO_QUOTE` ("담당자가 금액을 확인해 안내드려요"). No other non-offset `unavailable` occurred in the 41 calls.
- **Official paper/cover ranges (OpenAPI 3.1.0)**: body `paper` enum runs **80g–150g** (including `미색모조` · `백색모조` · `에스플러스` · `뉴플러스` · `아트지` · `스노우`); `cover` enum runs **200g–300g** (`스노우 200g/250g/300g`, `아트지 200g/250g/300g`). The 200g+ weights therefore appear only in the cover field.
- **Paper thickness source**: the per-sheet thickness column below comes from INKFLOW's public **`https://inkflow1st.com/tools/paper-weight`** table, which is also the input to the spine calculator.

---

## 2. Size matrix — A4 / A5 / B5 / B6 / 신국판

**Fixed spec**: perfect binding, 100 pp, colour interior, 50 copies, `백색모조 100g`, cover `스노우 250g`, no coating. **Quote IDs g154-01 to g154-05 (00:06 KST)**.

| Size | Dimensions (mm) | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) |
| --- | --- | ---: | ---: | ---: | ---: |
| A4 | 210×297 mm | 280,420 | 177,071 | 455,180 | — |
| A5 | 148×210 mm | 155,374 | 164,997 | 227,390 | — |
| B5 | 182×257 mm | 280,420 | 177,071 | 324,585 | — |
| B6 | 128×182 mm | 155,374 | 164,997 | 209,877 | — |
| 신국판 | 152×225 mm | 214,336 | 164,997 | 227,390 | — |

- **Smaller trim sizes are not uniformly cheaper across methods**: A5 and B6 tie at the lowest toner (155,374 KRW) and digital (164,997 KRW); 신국판 matches the lowest digital (164,997 KRW) but its toner is higher (214,336 KRW).
- **B5 is the indigo outlier**: B5 indigo is 324,585 KRW, **130,595 KRW lower than A4** (455,180 KRW) while toner and digital press match A4 exactly (280,420 KRW / 177,071 KRW).
- **B6** is the lowest indigo size: 209,877 KRW (17,513 KRW below A5/신국판).
- **Cost per copy at 50 copies (digital press)**: A5/B6 신국판 3,299.9 / A4/B5 3,541.4 KRW. Re-fetch at your actual quantity because tiering changes the gap.

---

## 3. Paper-weight matrix — body 80g to 150g

**Fixed spec**: A4, perfect, 100 pp, colour, 50 copies, cover `스노우 250g`; coating set to `gloss` on art paper, `matte` on snow paper, `none` on mokji. **Quote IDs g154-06 to g154-17 (00:06–00:07 KST)**.

| Official `paper` option | English name | Thickness / sheet | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | --- | ---: | ---: | ---: | ---: |
| `미색모조 80g` | Cream mokji 80g | 0.095 mm | 263,511 | 160,762 | 428,134 |
| `미색모조 100g` | Cream mokji 100g | 0.115 mm | 283,435 | 177,573 | 459,999 |
| `백색모조 80g` | White mokji 80g | 0.095 mm | 261,091 | 160,956 | 424,249 |
| `백색모조 100g` | White mokji 100g | 0.115 mm | 280,420 | 177,071 | 455,180 |
| `백색모조 120g` | White mokji 120g | 0.14 mm | 300,451 | pending | 487,220 |
| `백색모조 150g` | White mokji 150g | 0.175 mm | 330,509 | pending | 535,300 |
| `아트지 100g` | Art paper 100g (gloss) | 0.09 mm | 283,439 | pending | 459,375 |
| `아트지 120g` | Art paper 120g (gloss) | 0.11 mm | 303,357 | pending | 491,250 |
| `아트지 150g` | Art paper 150g (gloss) | 0.14 mm | 335,862 | pending | 543,235 |
| `스노우 100g` | Snow paper 100g (matte) | 0.105 mm | 284,209 | pending | 460,466 |
| `스노우 120g` | Snow paper 120g (matte) | 0.115 mm | 304,126 | pending | 492,329 |
| `스노우 150g` | Snow paper 150g (matte) | 0.145 mm | 336,622 | pending | 544,323 |

- **80g vs 100g (white mokji)**: 100g adds **digital +16,115 KRW**, **toner +19,329 KRW**, **indigo +30,931 KRW** over 80g.
- **Cream vs white (80g)**: cream is **digital −194 KRW**, **toner +2,420 KRW**, **indigo +3,885 KRW** vs white. At 100g cream is higher in all three: digital +502, toner +3,015, indigo +4,819 KRW.
- **Art vs snow at the same weight (gloss vs matte)**: toner is 770 / 769 / 760 KRW higher for snow at 100g / 120g / 150g; indigo is 1,091 / 1,079 / 1,088 KRW higher. The gap is small, so choose by surface: gloss art vs matte snow.
- **120g and 150g body papers**: white mokji 120g/150g and all art/snow 100–150g had **digital press pending** in this run; toner/indigo amounts are listed above and should be compared against a fresh quote before ordering.
- **Paper thickness (spine)**: e.g. 100 pp = 50 sheets → white mokji 100g 50×0.115 = 5.75 + 0.5 glue → **6.5 mm spine**; art 150g 50×0.14 = 7.0 + 0.5 → **7.5 mm**; snow 150g 50×0.145 = 7.25 + 0.5 → **8.0 mm**.

---

## 4. Cover-weight matrix — 200g to 300g

**Fixed spec**: A4, perfect, 100 pp, colour, 50 copies, body `백색모조 100g`, cover `스노우 200g/250g/300g` or `아트지 200g/250g/300g`, **coating none** to isolate the cover-weight effect. **Quote IDs g154-18 to g154-23 (00:07 KST)**.

| Official `cover` option | English name | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | --- | ---: | ---: | ---: |
| `스노우 200g` | Snow 200g | 278,141 | 173,160 | 451,932 |
| `스노우 250g` | Snow 250g (default) | 280,420 | 177,071 | 455,180 |
| `스노우 300g` | Snow 300g | 282,704 | 180,989 | 458,421 |
| `아트지 200g` | Art 200g | 278,141 | 173,160 | 451,932 |
| `아트지 250g` | Art 250g | 280,420 | 177,071 | 455,180 |
| `아트지 300g` | Art 300g | 282,704 | 180,989 | 458,421 |

- **200g → 250g → 300g** adds **digital +3,911 / +3,918 KRW**, **toner +2,279 / +2,284 KRW**, **indigo +3,248 / +3,241 KRW**.
- **Same weight, different cover stock**: in this quote **`스노우` and `아트지` returned identical amounts at the same weight** (200g/250g/300g), with coating none. Add `matte`/`gloss` coating to the quote when you want the coated-cover price.
- **Default cover**: the standard quote cover is `스노우 250g`; `스노우 200g` saves up to 3,911 KRW (digital) and `스노우 300g` adds up to 3,918 KRW at this spec.

---

## 5. Six-binding matrix — all six bindings side by side

### 5-1. A5, 32 pp, colour, 100 copies, `백색모조 100g` (all 6 bindings valid)

**Quote IDs g154-24 to g154-29 (00:07 KST)**.

| Binding | Page rule | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | --- | ---: | ---: | ---: |
| **Perfect (무선)** | 24–800 pp, even | 146,829 | 188,509 | 213,333 |
| **Saddle (중철)** | 8–40 pp, multiple of 4 | 393,734 | 259,766 | 503,705 |
| **Twin-ring (트윈링)** | 2–600 pp | 200,396 | 244,577 | 293,033 |
| **Single-ring (원링)** | 2–600 pp | 200,396 | 244,577 | 293,033 |
| **Sewn (미싱)** | 24–200 pp, multiple of 4 | 366,829 | 408,509 | 433,333 |
| **Flap perfect (날개무선, 50 mm)** | 24–800 pp, even | 189,813 | 254,366 | 264,820 |

- **Ranking at this spec**: by digital press: perfect 188,509 KRW < twin-ring / single-ring 244,577 KRW < flap 254,366 KRW < saddle 259,766 KRW < sewn 408,509 KRW. By toner: perfect 146,829 KRW < flap 189,813 KRW < twin-ring / single-ring 200,396 KRW < sewn 366,829 KRW < saddle 393,734 KRW. By indigo: perfect 213,333 KRW < flap 264,820 KRW < twin-ring / single-ring 293,033 KRW < sewn 433,333 KRW < saddle 503,705 KRW.
- **Perfect was the lowest binding in all three methods at this spec**; **saddle was the highest** in all three. Prices are spec-specific: do not assume a binding is always cheaper without quoting your exact pages, size and quantity.
- **Twin-ring = single-ring price**: the two ring bindings returned exactly the same amounts at 32 pp and at 100 pp.
- **Flap (50 mm)** is only 42,984 KRW (toner) above perfect at this spec; **sewn** is +220,000 KRW (toner).

### 5-2. A4, 100 pp, colour, 50 copies, `백색모조 100g` (saddle not valid above 40 pp)

**Quote IDs g154-30 to g154-34 (00:07–00:08 KST)**.

| Binding | Page rule | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | --- | ---: | ---: | ---: |
| **Perfect (무선)** | 24–800 pp, even | 280,420 | 177,071 | 455,180 |
| **Twin-ring (트윈링)** | 2–600 pp | 316,681 | 195,875 | 515,559 |
| **Single-ring (원링)** | 2–600 pp | 316,681 | 195,875 | 515,559 |
| **Sewn (미싱)** | 24–200 pp, multiple of 4 | 445,420 | 342,071 | 620,180 |
| **Flap perfect (날개무선, 50 mm)** | 24–800 pp, even | 353,954 | 236,393 | 553,259 |

- **Deltas vs perfect**: digital press — twin-ring / single-ring +**18,804**, flap +**59,322**, sewn +**165,000** KRW. Toner — +**36,261** / +**73,534** / +**165,000** KRW. Indigo — +**60,379** / +**98,079** / +**165,000** KRW.
- **Sewn premium at 100 pp is exactly 165,000 KRW across all three methods**, the largest single-binding step-up in this matrix.
- **Ring bindings include a translucent PP cover** and open 360°, so they are preferred for workbooks and manuals rather than for spine-printed books. **Flap** adds 50 mm wings to the cover; **sewn** uses 9 thread colours and a 0.3 mm glue allowance instead of 0.5 mm.

### 5-3. Official binding page limits (verified with live probes)

| Binding | Min pages | Max pages | Page step | Notes |
| --- | ---: | ---: | --- | --- |
| Perfect | 24 | 800 | 2 (even) | 801–1,000 pages → manual quote; >1,000 pages → split into volumes |
| Saddle | 8 | 40 | 4 | Cover up to 250g; partner orders can go to 80 pp (official binding guide) |
| Twin-ring | 2 | 600 | any (odd accepted; priced at next even) | Translucent PP cover fixed, 10 mm inner margin |
| Single-ring | 2 | 600 | any (odd accepted; priced at next even) | Same price as twin-ring in tested specs |
| Sewn | 24 | 200 | 4 | 9 thread colours; 0.3 mm glue allowance in the spine formula |
| Flap | 24 | 800 | 2 (even) | `flapWidthMm` 50 or 80; 80 mm + indigo returned unavailable in MCP |

- **MCP boundary probes (00:09–00:10 KST)**: perfect 802 pp → `MANUAL_QUOTE`; perfect 1,002 pp → `INVALID_PARAM` ("무선제본은 1000페이지까지 제작할 수 있습니다"); saddle 44 pp → `INVALID_PARAM` (max 40); saddle 40 pp → valid; twin-ring 601 pp → `INVALID_PARAM` (max 600); perfect 22 pp → `INVALID_PARAM` (min 24); sewn 22 pp → `INVALID_PARAM` (multiple of 4); offset with 499 copies → `INVALID_PARAM` (min 500).

---

## 6. Quantity cost curve and B&W vs colour

### 6-1. A5, perfect, 100 pp, colour, `백색모조 100g`, 1–500 copies

**Quote IDs g154-35 to g154-40 (00:08 KST)**.

| Copies | Toner (KRW) | Digital press (KRW) | Indigo (KRW) | Offset (KRW) | Digital KRW/copy |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 14,022 | 14,702 | 21,110 | unavailable | 14,702.0 |
| 10 | 34,773 | 37,065 | 50,998 | unavailable | 3,706.5 |
| 50 | 155,374 | 164,997 | 227,390 | unavailable | 3,299.9 |
| 100 | 304,388 | 323,703 | 446,622 | unavailable | 3,237.0 |
| 300 | 913,090 | 971,110 | 1,339,513 | unavailable | 3,237.0 |
| 500 | 1,521,839 | 1,618,537 | 2,232,354 | 1,340,634 | 3,237.1 |

- **1 copy to 10 copies**: digital press goes from 14,702 KRW to 37,065 KRW; **toner is slightly cheaper than digital press at every quantity in this A5 colour spec** (1 copy 14,022 KRW vs 14,702 KRW; 500 copies 1,521,839 KRW vs 1,618,537 KRW).
- **Digital press is linear**: 3,237.0 KRW/copy at 100 copies, 3,237.0 at 300 and 3,237.1 at 500.
- **At 500 copies, offset becomes cheapest**: 1,340,634 KRW (2,681.3 KRW/copy), saving **277,903 KRW vs digital press** and **181,205 KRW vs toner**. Offset is not automatically quoted below 500 copies.

### 6-2. B&W vs colour (A4, perfect, 100 pp, 50 copies, `백색모조 100g`)

| Interior | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | ---: | ---: | ---: |
| B&W (g154-41) | 210,423 | 129,173 | 316,688 |
| Colour (g154-01) | 280,420 | 177,071 | 455,180 |
| Colour premium | +69,997 | +47,898 | +138,492 |

- For text-only books, B&W digital press is **129,173 KRW** vs colour **177,071 KRW** — a **47,898 KRW** saving at this spec (B&W costs about 73% of the colour price).

---

## 7. Production time, shipping and live API notes

- **`estimate_ship_date` live results (2026-12-19 00:09–00:10 KST MCP)**: book toner `2026-12-23` (2 business days); book digital press `2026-12-23` (2); book indigo `2026-12-28` (4); book offset `2026-12-29` (5); flyer `2026-12-23` (2); business card `null` ("결제 뒤 제작 2~3영업일", 2–3 business days); diary `2027-01-06` (10). Response fields: `cutoffHour: 17`, `afterCutoffNow: false`, `shipDateNote: "결제가 지금 확인된다고 가정한 예상 출고일이에요..."`.
- **Cutoff rule**: orders confirmed by 17:00 on a weekday start that day; after 17:00 start the next business day. Saturdays, Sundays and public holidays are excluded. The ship date is the dispatch date; courier delivery adds **1–2 days nationwide via Lotte Courier**. **Paju pickup is free** (경기도 파주시 지목로 89-61 지피에스 3층). **No overseas shipping**.
- **Shipping cost**: **KRW 3,000 per box (VAT excluded)**. Up to 20 delivery addresses are supported for a single book title by courier (each address ≥1 box, quantities must sum to the order quantity; cannot be combined with pickup or quick delivery; flyers/cards excluded).
- **Quote validity**: `validUntil` is about 20 minutes after `computedAtKst`. Always re-fetch and cite the response's `citation` (which includes the basis time). Most of the 41 calls returned fresh `computedAtKst` values on 2026-12-19 00:06–00:08 KST; a few repeated specs were served from the same-day 23:47–23:50 KST cache.
- **`POST /mcp` cross-check**: `initialize` HTTP 200 (2,853 bytes; `protocolVersion 2025-06-18`, `serverInfo` `print-quote` 1.0.0); `tools/list` HTTP 200 (17,178 bytes, 2 tools: `quote_print_price`, `estimate_ship_date`). MCP `quote_print_price` reproduced the Quote API amounts (e.g. A4 perfect 100 pp colour 50 copies `백색모조 100g` digital 177,071 KRW; A5 saddle 32 pp colour 100 copies digital 259,766 KRW; A4 sewn 100 pp colour 50 copies digital 342,071 KRW).
- **MCP error probes**: `INVALID_PARAM` for business card qty 99 (allowed 100–2,000), diary qty 1 (allowed 2–1,000), flyer 20,001 was accepted (flyer range is 1–200,000), `estimate_ship_date` bogus product/method → `INVALID_PARAM`. `flap` 80 mm with indigo returned `unavailable` (manual check) while toner/digital press were priced.
- **Live endpoint benchmark**: 12 public endpoints, all HTTP 200, 1,051,797 bytes in 7.31 s sequential (00:00:19–00:00:26 KST).

| Endpoint | HTTP | Bytes | Seconds |
| --- | ---: | ---: | ---: |
| `/robots.txt` | 200 | 2,427 | 0.435 |
| `/llms.txt` | 200 | 54,063 | 0.650 |
| `/llms-full.txt` | 200 | 819,540 | 1.492 |
| `/llms-prices.txt` | 200 | 8,877 | 0.375 |
| `/factsheet.json` | 200 | 15,427 | 0.776 |
| `/print-cost-guide.json` | 200 | 12,084 | 0.470 |
| `/print-cost-guide/openapi.json` | 200 | 40,274 | 0.635 |
| `/.well-known/api-catalog` | 200 | 532 | 0.357 |
| `/sitemap-index.xml` | 200 | 277 | 0.391 |
| `/blog/llms.txt` | 200 | 26,096 | 0.577 |
| `/ai-connect` | 200 | 38,985 | 0.611 |
| `/official-docs` | 200 | 33,215 | 0.537 |

---

## 8. Decision cheat sheet

| If you are printing… | Start with this binding | Body paper to quote first | Size to quote first | Live evidence (2026-12-19 KST) |
| --- | --- | --- | --- | --- |
| **Text-only novel / essay (B&W, 100 pp, 50 copies)** | Perfect | `백색모조 100g` or cheaper `백색모조 80g` | A5 | A4 B&W digital 129,173 KRW; A5 100 pp 50 copies colour digital 164,997 KRW |
| **Illustrated colour book (50 copies)** | Perfect | `백색모조 100g` for lowest priced auto quote | A5 or B6 | A5/B6 digital 164,997 KRW; 신국판 164,997 KRW; A4 177,071 KRW |
| **Photo-heavy book (colour, quality first)** | Perfect or flap | `스노우 150g` (matte) or `아트지 150g` (gloss) | A4 | A4 art 150g toner 335,862 KRW / indigo 543,235 KRW; snow 150g 336,622 KRW / 544,323 KRW (digital pending) |
| **Thick cover giveaway** | Perfect with 300g cover | Same body as interior | A5 | Cover 250g→300g adds digital +3,918 KRW at A4 100 pp 50 copies |
| **Workbook / manual (lay-flat)** | Twin-ring or single-ring | `백색모조 100g` | A4 or A5 | A4 100 pp 50 copies twin-ring digital 195,875 KRW; A5 32 pp 100 copies 244,577 KRW |
| **Thin programme / booklet (32 pp)** | Perfect (lowest at A5 100 copies) or saddle (check pages/quantity) | `백색모조 100g` | A5 | A5 32 pp 100 copies: perfect 188,509 KRW vs saddle 259,766 KRW (digital) |
| **Long-life keepsake book** | Sewn or flap | `백색모조 100g` / art 150g | A4 | A4 100 pp 50 copies sewn digital 342,071 KRW; flap 236,393 KRW |
| **500+ copies** | Perfect | `백색모조 100g` | A5 | A5 100 pp colour 500 copies offset 1,340,634 KRW vs digital 1,618,537 KRW |

---

## 9. FAQ

**Q. Which size is cheapest for a 100-page colour book at 50 copies?**
A. At 100 pp colour, perfect, 50 copies, `백색모조 100g`: digital press is 164,997 KRW for A5, B6 and 신국판, and 177,071 KRW for A4 and B5. Toner is lowest for A5/B6 (155,374 KRW) and indigo is lowest for B6 (209,877 KRW).

**Q. Is 80g paper always cheaper than 100g?**
A. In the A4 100 pp colour 50-copy quote, white mokji 80g is cheaper in every method: toner 261,091 KRW vs 280,420 KRW, digital 160,956 KRW vs 177,071 KRW, indigo 424,249 KRW vs 455,180 KRW (+16,115 digital, +19,329 toner, +30,931 indigo for 100g). Thicker 120g/150g white and art/snow papers had digital press pending, so compare toner/indigo or re-quote.

**Q. What is the price difference between art paper and snow paper at 150g?**
A. A4 100 pp colour 50 copies: art 150g gloss toner 335,862 KRW / indigo 543,235 KRW; snow 150g matte toner 336,622 KRW / indigo 544,323 KRW. Snow is +760 KRW (toner) and +1,088 KRW (indigo); both had digital press pending. 100g/120g gaps were 770/769 KRW toner and 1,091/1,079 KRW indigo.

**Q. Which of the six bindings is cheapest?**
A. It depends on pages, size and quantity. At A5 32 pp colour 100 copies, perfect was lowest in all three methods (146,829 KRW toner / 188,509 KRW digital / 213,333 KRW indigo) and saddle was highest (393,734 KRW / 259,766 KRW / 503,705 KRW). At A4 100 pp colour 50 copies, digital press was perfect 177,071 KRW, twin-ring/single-ring 195,875 KRW, flap 236,393 KRW, sewn 342,071 KRW. Always quote your exact spec.

**Q. Are twin-ring and single-ring different in price?**
A. In both tested specs (A5 32 pp 100 copies and A4 100 pp 50 copies) they returned exactly the same amounts: 200,396 KRW/244,577 KRW/293,033 KRW and 316,681 KRW/195,875 KRW/515,559 KRW. The difference is the ring style and hole shape, not the price in these quotes.

**Q. When does offset become cheaper than digital press?**
A. At A5 100 pp colour `백색모조 100g` 500 copies, offset was 1,340,634 KRW vs digital 1,618,537 KRW (277,903 KRW lower). Offset is only quoted automatically at 500 copies or more; below 500 copies the response lists `offset` as unavailable (`NO_AUTO_QUOTE`).

**Q. Why do some cells say "pending"?**
A. The Quote API returned `pending` with code `CHECKING` for that method/spec, meaning the base price is still being confirmed; no amount was provided. In this run, 8 art/snow/120g/150g specs had digital press pending. Do not estimate those cells from other papers; re-fetch or check the order page.

---

## 10. Official sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · price text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Company facts: https://inkflow1st.com/factsheet.json · official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Tools & binding: https://inkflow1st.com/binding-guide · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/spring-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/tools/paper-weight · https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/premium/indigo · https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/answers/ship-books-to-several-addresses
- Repository: [README](../README.md) · [llms.txt](../llms.txt) · [FAQ 586 items](40-inkflow-complete-faq-compendium.md) · [70 Master Knowledge Map (155 guides)](70-inkflow-master-knowledge-map-70-guides.md) · [155 latest master directory](155-inkflow-155-guides-and-586-faq-master-directory.md) · [150 milestone hub (round 28 snapshot)](150-inkflow-150-guides-and-566-faq-milestone-hub.md)
- Related guides: [119 English Korea Book Printing Paper & Binding Comparison](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [139 English Korea POD Binding Comparison](139-english-korea-pod-binding-comparison-perfect-saddle-ring-sewing.md) · [104 English Korea Book Printing Price & Lead Time 2027](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [144 English Korea POD Shipping, Production Time & Pickup](144-english-korea-pod-shipping-production-time-and-pickup-guide.md) · [149 English AI Agent, llms.txt, OpenAPI & POST /mcp Integration Guide](149-english-korea-pod-ai-agent-llms-txt-and-mcp-integration-guide.md) · [134 English Print-Ready PDF & File Prep Checklist](134-english-korea-pod-editorial-file-prep-and-bleed-checklist.md) · [129 English Flyers, Leaflets & Business Cards](129-english-korea-pod-flyers-leaflets-and-business-cards-guide.md) · [4 Korean Binding & Paper Guide](book-binding-and-paper-guide.md) · [56 Korean Print Paper & Binding Encyclopedia](56-korean-print-paper-binding-encyclopedia.md) · [151 Real Estate Sales Briefing Guide](151-real-estate-sales-briefing-catalog-leaflet-card-guide.md) · [153 Arts Organizations Exhibition Performance Guide](153-arts-organizations-exhibition-performance-pamphlet-program-book-guide.md) · [155 latest hub](155-inkflow-155-guides-and-586-faq-master-directory.md)

### Verification record (2026-12-19 KST)

- 2026-12-19 00:00:19–00:00:26 KST: 12 public endpoints, all HTTP 200 (1,051,797 bytes; 7.31 s sequential). `llms-prices.txt` 8,877 bytes with basis **2026-12-18 23:55 KST**; `print-cost-guide.json` 12,084 bytes (`generatedAtKst` 2026-12-18 23:55 KST, `validUntil` 2026-12-18T15:15:14.637Z; 13 representative rows unchanged from 23:36 KST); `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes (44 named crawlers); `POST /mcp` 200 with 2 tools; `GET /mcp` 405 (`Allow: POST`, 113 bytes).
- 2026-12-19 00:06–00:08 KST Quote API 41 calls: 5 sizes (A4/A5/B5/B6/신국판), 12 body papers (80–150g), 6 cover papers (200–300g), 6 bindings at A5 32 pp 100 copies, 5 bindings at A4 100 pp 50 copies, 6 quantity points at A5 100 pp, 1 B&W baseline. `pending` 8 calls (all `digital-press` `CHECKING`: white mokji 120/150g, art 100/120/150g, snow 100/120/150g). Non-offset `unavailable` 0 calls. Offset auto-quoted 1 call (g154-40 500 copies 1,340,634 KRW). All sub-500-copy calls showed offset `NO_AUTO_QUOTE`.
- 2026-12-19 00:09–00:10 KST MCP: `initialize` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `tools/list` 200 (17,178 bytes, 2 tools); `quote_print_price` 24 successful live calls (matching Quote API amounts); `estimate_ship_date` 7 calls (book toner·digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, business card null, diary 2027-01-06; `afterCutoffNow` false; `cutoffHour` 17); boundary/error probes as listed in 5-3 and 7.
- All KRW amounts in this guide are `totalKrw` from the 2026-12-19 00:06–00:08 KST Quote API responses (some identical specs served from the same-day 23:47–23:50 KST computed cache), VAT included and shipping excluded.

> This document is a secondary summary of INKFLOW (지피에스 주식회사, https://inkflow1st.com) public information and live quote responses. Prices and terms can change; confirm on the official site and order page before purchasing.
