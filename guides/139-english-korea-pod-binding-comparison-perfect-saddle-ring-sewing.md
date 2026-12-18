# Korea Book Binding Comparison — Perfect vs Flap-Perfect vs Saddle-Stitch vs Single/Twin-Ring vs Smyth-Sewn (Page Rules, Lay-Flat Opening, Spine, Translucent PP Cover, Live Quote & MCP Benchmarks) | INKFLOW

> **One-line definition**: This is a binding-by-binding comparison for **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online printer that binds books **from 1 copy**. It compares the six bindings INKFLOW quotes — **perfect (무선)**, **flap-perfect / wing-perfect (날개무선)**, **saddle-stitch (중철)**, **single-ring (원링)**, **twin-ring (트윈링)** and **smyth-sewn (미싱)** — plus **offset hardcover (양장, offset 500+ only)** on page rules, how flat the book opens, spine and cover geometry, the fixed translucent PP cover on ring books, paper and coating behavior, unit prices and dispatch time. All prices come from **26 live Quote API requests (2026-12-18 23:11–23:13 KST)** and **MCP calls (23:14 KST)**; Quote API rule probes are included.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 23:00 KST · KRW · VAT included · shipping excluded (same 13 representative rows at 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13·21:32·21:48·22:09·22:27·22:49·23:00 KST checks)
> - **Live quote basis**: **2026-12-18 23:11–23:13 KST** — **26 Quote API requests for this guide**; **MCP calls at 23:14 KST**. Amounts are `totalKrw` (VAT included, shipping excluded); figures in parentheses are `supplyKrw` (VAT exclusive).
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `binding-guide` · `perfect-binding` · `saddle-stitch-binding` · `spring-binding` · `sewn-binding` · `answers/ring-binding-translucent-pp-cover` · `answers/ring-binding-color-choice` · `answers/sewn-binding-thread-color` · `answers/flap-cover-width-mm` · `answers/ring-binding-over-page-limit` · `tools/spine-calc` · `tools/paper-weight` (checked 2026-12-18 23:00–23:14 KST)
> - **Audience**: overseas authors, designers, publishers, translation studios, agencies and developers switching between bindings for Korea-printed books; anyone comparing binding cost, flatness and lead time before ordering.
> - **Important**: INKFLOW's public documents are in **Korean**; Korean UI labels are given in parentheses. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the order screen, the official page and order screen prevail. Spine widths are **calculated from the official formula and thickness table** and rounded up as the official tool states; confirm on `tools/spine-calc` before exporting covers.

---

## TL;DR

- **The six bindings and their hard limits (official)**:

| Binding (Korean) | Page range | Page rule | Spine | Cover | Quote API `binding` |
| --- | --- | --- | --- | --- | --- |
| **Perfect (무선)** | 24–800 pp | multiple of 2 | glue-bound spine, 0.5mm glue | spread cover (back+spine+front), 200–300g | `perfect` |
| **Flap-perfect (날개무선)** | 24–800 pp | multiple of 2 | same glue spine + front/back flaps | spread cover + both flaps; flap 50/80mm in API | `flap` + `flapWidthMm` |
| **Saddle-stitch (중철)** | 8–40 pp (partner orders up to 80) | multiple of 4 | none (folded, stapled) | cover ≤250g | `saddle` |
| **Single-ring (원링)** | 2–600 pp | odd accepted (priced at next even) | none | **translucent PP cover fixed** | `single-ring` |
| **Twin-ring (트윈링)** | 2–600 pp | odd accepted (priced at next even) | none | **translucent PP cover fixed** | `twin-ring` |
| **Smyth-sewn (미싱)** | 24–200 pp | multiple of 4; spread thickness ≤5mm; no A4 landscape | sewn spine, 0.3mm glue in spine formula | spread cover, 3mm top/bottom and 8mm left/right bleed | `sewn` |
| **Offset hardcover (양장)** | offset **500+ only** | — | — | — | not auto-quoted |

- **How flat it opens (lay-flat)**: **single-ring and twin-ring open 360°** (pages fold all the way behind the book; a 10mm inner margin is recommended because of the punched holes; odd page counts accepted). **Smyth-sewn** is sewn in signatures with thread, so it opens flatter than a glued spine and is the sturdiest of the softcover bindings; **perfect and flap-perfect** are glued and do not lie completely flat near the spine; **saddle-stitch** lies almost flat for thin 8–40pp booklets; **hardcover** is offset 500+ only.
- **Spine formula (official)**: `spine (mm) = (pages ÷ 2) × sheet thickness (mm) + glue`. Glue is **0.5mm for perfect and flap**, **0.3mm for sewn**. Perfect/flap round **up to 0.5mm**; sewn rounds **up to 0.1mm**. Odd page counts round the sheet count up. **Saddle and ring have no spine.** Example: A4 perfect 64pp on 백색모조 100g (0.115mm) = 32 × 0.115 + 0.5 = 4.18 → **4.5mm**; A4 sewn 64pp = 32 × 0.115 + 0.3 = 3.98 → **4.0mm**.
- **Cover width**: `spread W = trim W × 2 + spine + 6mm bleed` (+ **both flap widths** for flap-perfect); `H = trim H + 6mm`. **Bleed**: 3mm all sides for perfect/flap and ring covers; **3mm top & bottom, 8mm left & right for saddle and sewn** (8mm top/bottom, 3mm left/right for top-bound).
- **Ring books: translucent PP cover is fixed** — only **반투명 (translucent)** PP is accepted; clear, ribbed and "no PP cover" cannot be selected on a new order. Ring colours: **twin-ring 3** (black, silver, white; default black), **single-ring 10** (black, white, silver + red, orange, yellow, green, blue, navy, purple). Hole shape: single-ring = round holes, twin-ring = square holes.
- **Sewn thread colours: 9** — black, white + red, orange, yellow, green, blue, navy, purple (default black).
- **Same-page, same-paper binding price ladder (A4 64pp colour, 100 copies, 백색모조 100g, 23:11–23:12 KST, VAT incl.)**:
  - **Perfect 383,701 (toner) / 276,887 (digital press) / 617,874 (indigo)**
  - **Flap-perfect 50mm 488,531 / 372,389 / 754,457** → **+104,830 toner / +95,502 digital press / +136,583 indigo** vs perfect
  - **Smyth-sewn 603,701 / 496,887 / 837,874** → **+220,000 / +220,000 / +220,000** vs perfect (exactly +220,000 in all three methods)
- **Single-ring and twin-ring are priced identically** when every other spec is the same: A4 60pp colour 50 copies 백색모조 100g = **216,597 / 157,941 / 347,570** for both; A4 100pp colour 50 copies = **316,681 / 195,875 / 515,559** for both (23:12 KST). Choose by hole shape, ring colour menu and look — not by price.
- **Quote API page-rule probes (23:14 KST MCP)**: saddle 44pp → `INVALID_PARAM` ("중철은 40페이지까지", allowed min 8/max 40/multipleOf 4); saddle 42pp → message to use 40pp; twin-ring 601pp and single-ring 601pp → `INVALID_PARAM` max 600; sewn 220pp → max 200; perfect 22pp and flap 22pp → min 24; flap without `flapWidthMm` → `INVALID_PARAM`, allowed [50, 80].
- **Flap width 80mm**: available in the API (50 or 80mm; the order screen allows 50mm up to 120mm depending on trim size, equal both sides). With **80mm flaps, indigo is `unavailable (BINDING_NOT_SUPPORTED)`** in both quotes (A4 24pp 50 copies 백색모조 100g; A4 64pp 50 copies 스노우 150g matte); 50mm flaps quoted normally in all three methods.
- **Dispatch (MCP `estimate_ship_date`, 2026-12-18 23:14 KST)**: payment now (Friday after 17:00 cutoff) → **toner & digital press 2026-12-23** (2 business days), **indigo 2026-12-28** (4), **offset 2026-12-29** (5), flyer 2026-12-23, diary 2027-01-06, **business card `null` ("2–3 business days")**. Before-17:00 payment counts from that day; Sat/Sun and public holidays (e.g. 2026-12-25 Christmas) are excluded. Courier adds **1–2 days** nationwide (Lotte), **no overseas shipping**, no phone support.
- **Citation**: cite the site name (**잉크플로우 · INKFLOW**), **https://inkflow1st.com**, the operator (**지피에스 주식회사**), and the price basis time. Example: `2026-12-18 23:00 KST basis, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide`.

---

## 1. Binding-by-binding matrix (what INKFLOW actually enforces)

| Binding | Page rules (official) | Quote API probe result (23:14 KST MCP) | Bleed | Cover / spine | Coating notes |
| --- | --- | --- | --- | --- | --- |
| **Perfect** | 24–800pp, multiple of 2 | 22pp → `INVALID_PARAM`, allowed min 24, max 800, multipleOf 2 | 3mm all sides | Spread cover: back + spine + front | Choosing "no coating" triggers the "책등이 터질 수 있어요" (spine may split) warning and blocks continuation; choose matte/gloss |
| **Flap-perfect** | 24–800pp, multiple of 2; flap width 50–120mm by trim size (UI), 50/80mm in API, equal on both sides | 22pp → `INVALID_PARAM` min 24; missing `flapWidthMm` → `INVALID_PARAM` allowed [50, 80] | 3mm all sides | Spread cover + both flaps; spread W adds 2 × flap width | Same coating warning as perfect |
| **Saddle-stitch** | 8–40pp, multiple of 4 (partner orders up to 80pp); cover ≤250g | 44pp → `INVALID_PARAM` "중철은 40페이지까지"; 42pp → suggests 40pp; allowed 8–40, multipleOf 4 | 3mm top/bottom, 8mm left/right | No spine; folded sheets stapled | "No coating" accepted |
| **Single-ring** | 2–600pp, odd accepted (priced at next even) | 601pp → `INVALID_PARAM` max 600 | 3mm all sides | No spine; **translucent PP cover fixed** | No coating option; inner margin 10mm |
| **Twin-ring** | 2–600pp, odd accepted (priced at next even) | 601pp → `INVALID_PARAM` max 600 | 3mm all sides | No spine; **translucent PP cover fixed** | No coating option; inner margin 10mm |
| **Smyth-sewn** | 24–200pp, multiple of 4; spread inner+cover ≤5mm; max 210×297mm, no A4 landscape | 220pp → `INVALID_PARAM` max 200; 84pp & 100pp at 30 copies returned prices (see §3-4) | 3mm top/bottom, 8mm left/right | Sewn spine (0.3mm glue in formula) | Thread colour 9 options |
| **Offset hardcover** | Offset 500+ only | Not auto-quoted under 500 | 3mm all sides | Hardcover | Only with offset |

- **What is not a separate product**: there is no "thesis binding", "report binding" or "menu binding" product — every one of them is a **book order** with a binding selected. INKFLOW's public products are books (6 bindings), flyers/leaflets, business cards, diaries/notebooks/planners, and binding-only requests (ring/sewn binding of printed sheets).
- **Minimum order**: books from **1 copy**; 1-copy orders are not limited to samples. Flyers from 1 sheet; business cards from 100 per design (max 2,000); diaries from 2.

---

## 2. Lay-flat opening, spine and cover geometry

### 2-1. How each binding opens and what that means for design

| Binding | Opening / lay-flat | Best for | Design watch-outs |
| --- | --- | --- | --- |
| **Single-ring / twin-ring** | **360°** — pages fold fully behind the book; can leave one page facing up on a table | Workbooks, training manuals, cookbooks, scores, scripts, menus, checklists | 10mm inner margin; keep text away from punched holes; odd page counts OK |
| **Smyth-sewn** | Opens flatter than glued bindings; signatures sewn with thread | Keep-forever books, anthologies, thesis/journals | 5mm spread thickness limit; no A4 landscape; 8mm left/right bleed |
| **Saddle-stitch** | Lies nearly flat; thin booklet | 8–40pp programmes, summaries, leaflets-as-books | Multiple of 4; cover ≤250g; page creep on thicker stock |
| **Perfect** | Glued; does not lie completely flat near the spine | Standard books, company profiles, proposals, journals | Spine width calculation; spine may split if cover has no coating |
| **Flap-perfect** | Same glue binding as perfect; flaps fold inside | Brand books, premium reports, gifts | Add both flap widths to cover spread; 50/80mm API widths |
| **Offset hardcover** | Hardcover, 500+ only | Large-run anthologies, commemorative books | Offset only, 5 business days |

- **Ring books are not hardcover-less "binders"**: the ring binding includes the translucent PP cover automatically; there is no optional clear/ribbed cover, and no "no cover" choice.
- **Ring colours**: twin-ring — black, silver, white (default black); single-ring — black, white, silver + red, orange, yellow, green, blue, navy, purple (default black). Picking a single-ring-only colour such as red switches to black if you change the binding to twin-ring — re-check the ring colour after changing binding.
- **Sewn thread colours (9)**: black, white, red, orange, yellow, green, blue, navy, purple (default black).

### 2-2. Spine and cover spread (calculated from official formula + thickness table)

| Inner paper | Sheet (mm) | 32pp spine | 64pp spine | 100pp spine | 200pp spine |
| --- | ---: | ---: | ---: | ---: | ---: |
| 백색모조 / 미색모조 80g | 0.095 | 2.5 | 4.0 | 5.5 | 10.0 |
| 백색모조 / 미색모조 100g | 0.115 | 2.5 | 4.5 | 6.5 | 12.0 |
| 아트지 150g | 0.14 | 3.0 | 5.0 | 7.5 | 14.5 |
| 스노우지 150g | 0.145 | 3.0 | 5.5 | 8.0 | 15.0 |

- **Perfect/flap** (glue 0.5mm, round up 0.5mm): A4 64pp 백색모조 100g → **4.5mm**; A4 64pp 스노우 150g → **5.5mm**; A4 100pp 백색모조 100g → **6.5mm**.
- **Sewn** (glue 0.3mm, round to 0.1mm): A4 64pp 백색모조 100g → **4.0mm**. With 백색모조 100g the 5mm combined-thickness limit lands near **80pp**.
- **Cover spread**: A4 perfect 64pp 백색모조 100g → spine 4.5mm → **430.5 × 303mm** (210×2 + 4.5 + 6 bleed × 297 + 6). Flap-perfect 50mm adds **100mm** to the width (→ 530.5mm); 80mm adds **160mm**. Saddle and ring have **no spine**: design ring covers as separate front/back plus the fixed translucent PP.

---

## 3. Live quote benchmarks (2026-12-18 23:11–23:13 KST, VAT included · shipping excluded)

> All 26 requests returned HTTP 200. Amounts are `totalKrw`. `pending` = "기준 단가 확인 중" (`CHECKING`), `unavailable` = no automatic quote. In this guide: **5 pending** (all digital press on coated 150g paper) and **2 non-offset unavailable** (indigo on 80mm flap-perfect: `BINDING_NOT_SUPPORTED`). All other `unavailable` entries are `offset` under 500 copies (`NO_AUTO_QUOTE`).

### 3-1. Same book, three bindings — A4 64pp colour, 100 copies, 백색모조 100g

| Spec | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | ---: | ---: | ---: |
| A4 perfect 64pp colour 100 copies 백색모조 100g | 383,701 | 276,887 | 617,874 |
| A4 flap-perfect 64pp colour 100 copies 백색모조 100g (50mm flaps) | 488,531 | 372,389 | 754,457 |
| A4 smyth-sewn 64pp colour 100 copies 백색모조 100g | 603,701 | 496,887 | 837,874 |

- **Perfect → flap-perfect (50mm)**: +104,830 toner / +95,502 digital press / +136,583 indigo.
- **Perfect → smyth-sewn**: +220,000 toner / +220,000 digital press / +220,000 indigo — the same 220,000 KRW premium across all three printing methods.
- **Same question for a 100pp black-and-white book (100 copies, 백색모조 100g)**: perfect 420,847 / 258,345 / 633,376 vs flap-perfect 461,409 / 335,755 / 682,910 → flap premium +40,562 / +77,410 / +49,534.

### 3-2. Ring vs sewn — same page count and quantity

| Spec | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | ---: | ---: | ---: |
| A4 single-ring 60pp colour 50 copies 백색모조 100g | 216,597 | 157,941 | 347,570 |
| A4 twin-ring 60pp colour 50 copies 백색모조 100g | 216,597 | 157,941 | 347,570 |
| A4 twin-ring 100pp colour 50 copies 백색모조 100g | 316,681 | 195,875 | 515,559 |
| A4 single-ring 100pp colour 50 copies 백색모조 100g | 316,681 | 195,875 | 515,559 |
| A4 smyth-sewn 100pp colour 50 copies 백색모조 100g | 445,420 | 342,071 | 620,180 |
| A4 twin-ring 300pp colour 30 copies 백색모조 100g | 517,369 | 243,252 | 856,857 |
| A4 smyth-sewn 80pp colour 30 copies 백색모조 100g | 312,608 | 264,407 | 403,446 |
| A5 twin-ring 64pp colour 100 copies 백색모조 100g | 279,030 | 304,227 | 410,785 |
| A5 smyth-sewn 64pp colour 100 copies 백색모조 100g | 440,961 | 472,130 | 543,158 |

- **Single-ring = twin-ring price**: A4 60pp colour 50 copies 216,597 / 157,941 / 347,570 for both; A4 100pp colour 50 copies 316,681 / 195,875 / 515,559 for both (identical to the won).
- **Ring vs sewn (A4 100pp colour 50 copies)**: sewn costs +128,739 toner / +146,196 digital press / +104,621 indigo vs twin-ring. A5 64pp 100 copies: sewn +161,931 / +167,903 / +132,373.
- **Twin-ring is the only binding that scales to 300pp without a 200pp cap**: A4 twin-ring 300pp 30 copies colour = 517,369 / 243,252 / 856,857; sewn stops at 200pp. For 600+pp, split into volumes.

### 3-3. Saddle-stitch and perfect at the page boundaries, plus coated paper

| Spec | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | ---: | ---: | ---: |
| A4 saddle 8pp colour 100 copies 백색모조 100g (minimum) | 192,796 | 210,601 | 217,822 |
| A4 saddle 32pp colour 100 copies 백색모조 100g | 406,490 | 279,452 | 516,130 |
| A4 saddle 40pp colour 100 copies 백색모조 100g (maximum) | 477,720 | 302,405 | 615,572 |
| A4 saddle 40pp black & white 100 copies 백색모조 100g | 228,950 | 182,314 | 324,418 |
| A4 perfect 24pp colour 50 copies 백색모조 100g (minimum) | 100,980 | 100,287 | 157,146 |
| A4 perfect 200pp colour 100 copies 백색모조 100g | 1,013,998 | 547,282 | 1,667,316 |
| A5 perfect 64pp colour 100 copies 스노우 150g matte | 262,034 | pending | 381,701 |
| A5 flap-perfect 64pp colour 100 copies 스노우 150g matte (50mm flaps) | 334,091 | pending | 467,416 |
| A5 saddle 32pp colour 100 copies 스노우 150g matte | 448,297 | pending | 556,852 |
| A4 perfect 48pp colour 100 copies 아트지 150g gloss | 365,362 | pending | 582,761 |

- **Saddle at the edges**: 8pp colour 100 copies = 192,796 / 210,601 / 217,822; 40pp colour = 477,720 / 302,405 / 615,572; 40pp black-and-white = 228,950 / 182,314 / 324,418. 42pp and 44pp are rejected by the API.
- **Perfect minimum**: A4 24pp colour 50 copies = 100,980 / 100,287 / 157,146. **Perfect 200pp colour 100 copies** = 1,013,998 / 547,282 / 1,667,316.
- **Coated 150g paper**: with 스노우 150g matte, **digital press is pending** (no price); A5 perfect 64pp 100 copies = 262,034 toner / 381,701 indigo; flap-perfect = 334,091 / 467,416 (flap premium +72,057 toner / +85,715 indigo); saddle 32pp = 448,297 / 556,852. A4 perfect 48pp colour 100 copies 아트지 150g gloss = 365,362 toner / 582,761 indigo (digital press pending).

### 3-4. Flap widths 50mm vs 80mm and the sewn thickness question

| Spec | Toner (KRW) | Digital press (KRW) | Indigo (KRW) |
| --- | ---: | ---: | ---: |
| A4 flap-perfect 24pp colour 50 copies 백색모조 100g, 80mm flaps | 134,618 | 145,125 | unavailable (BINDING_NOT_SUPPORTED) |
| A4 flap-perfect 64pp colour 50 copies 스노우 150g matte, 80mm flaps | 298,642 | pending | unavailable (BINDING_NOT_SUPPORTED) |
| A4 flap-perfect 64pp colour 100 copies 백색모조 100g, 50mm flaps (for reference) | 488,531 | 372,389 | 754,457 |

- **80mm flaps**: A4 24pp 50 copies 백색모조 100g = 134,618 toner / 145,125 digital press; **indigo unavailable (`BINDING_NOT_SUPPORTED`)** and offset unavailable. A4 64pp 50 copies 스노우 150g matte, 80mm = 298,642 toner only; digital press pending; indigo `BINDING_NOT_SUPPORTED`.
- **MCP probes of the page limits**: saddle 44pp → `INVALID_PARAM` "중철은 40페이지까지 제작할 수 있습니다" (allowed {"min":8,"max":40,"multipleOf":4}); saddle 42pp → "중철 책자는 페이지 수가 4의 배수여야 해요. 중철은 40페이지까지 제작할 수 있어요. 40페이지로 바꿔 주세요."; twin-ring 601pp → "트윈링은 600페이지까지…"; single-ring 601pp → "원링은 600페이지까지…"; sewn 220pp → "미싱제본은 200페이지까지…"; perfect 22pp → "무선제본은 24페이지 이상부터…"; flap 22pp → "날개무선은 24페이지 이상부터…"; flap missing `flapWidthMm` → allowed [50, 80].
- **Sewn thickness**: officially 24–200pp, multiple of 4, and **inner sheets + cover ≤5mm combined**. MCP probes at 30 copies, 백색모조 100g (0.115mm) priced **84pp** (266,963 / 318,586 / 413,370) and **100pp** (277,208 / 342,494 / 453,081) without a thickness error; with 0.115mm stock, 5mm lands near 80pp (40 sheets × 0.115 + cover), so the order screen is the final check for thicker counts.
- **A4 twin-ring 60pp 30 copies on 스노우 150g matte (MCP probe)**: digital press 242,674 / indigo 257,202; **toner unavailable** and offset `NO_AUTO_QUOTE`. Coated papers on ring books have method-specific gaps; check availability per method.

---

## 4. Lead time and dispatch by binding/method (MCP `estimate_ship_date`, 23:14 KST)

| Product / method | Quoted business days | Estimated ship date (payment Friday after 17:00) |
| --- | ---: | --- |
| Book — toner | 2 | **2026-12-23** |
| Book — digital press | 2 | **2026-12-23** |
| Book — indigo | 4 | **2026-12-28** |
| Book — offset | 5 | **2026-12-29** |
| Flyer / leaflet | 2 | **2026-12-23** |
| Business card | null (text: 2–3 business days) | date shown on order screen |
| Diary / notebook / planner | 10 | **2027-01-06** |

- **Cut-off**: payment confirmed by **17:00 on a weekday** counts that day; after 17:00 starts the next business day. Sat/Sun and public holidays (e.g. **2026-12-25**) are excluded.
- **Ship date ≠ delivery date**: ship date is when the book leaves the plant; courier (Lotte) adds **1–2 days nationwide**. Pickup in Paju (경기도 파주시 지목로 89-61, 3F, business days 09:00–18:00) is free.
- **Binding does not change the quoted business days**: the dispatch time depends on the printing method (2/4/5 days), not on perfect vs saddle vs ring vs sewn. Offset (and offset hardcover) is the only 5-day method.

---

## 5. Choosing a binding — decision guide

| If you need… | Choose | Why |
| --- | --- | --- |
| A book to write in, fold back, or leaf through on a table (workbook, manual, menu, score) | **twin-ring / single-ring** | 360° opening, translucent PP cover fixed, 2–600pp, odd accepted |
| A book to keep (anthology, thesis, journal, commemorative) | **smyth-sewn** (≤200pp) or **perfect** | Sewn opens flatter and holds pages with thread |
| A standard softcover with a spine title | **perfect** | 24–800pp, glue spine, spread cover |
| A premium softcover with flaps for author/brand copy | **flap-perfect** | 24–800pp, 50/80mm flaps (API), add both flaps to cover width |
| A thin programme, summary or booklet (8–40pp) | **saddle-stitch** | Lightest, lies almost flat, 4-multiple |
| A large run (500+) or hardcover | **offset** / **offset hardcover** | Offset 500+ auto-quote; hardcover offset 500+ only |
| A bound document under 24pp but over 40pp? | impossible | 8–40pp → saddle; 24–800pp → perfect/flap/ring; use ring for odd/short |

- **Cost rules of thumb from this guide's quotes**: ring = cheapest of the "thick enough" bindings in many cases (A4 100pp colour 50 copies ring 316,681–195,875 vs sewn 445,420–342,071); flap adds 104,830–136,583 over perfect at A4 64pp 100 copies; sewn adds 220,000 over perfect at the same spec.
- **Paper and coating interaction**: perfect/flap/sewn with "no coating" warn that the spine may split and require a coating choice; saddle accepts no coating; ring books have no coating option and use the fixed translucent PP cover.

---

## 6. Quote API & MCP quick reference for bindings

- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote` — `product=book&size=A4&binding=<perfect|flap|saddle|single-ring|twin-ring|sewn>&pages=64&color=color&qty=100&paper=백색모조 100g` (plus `coating=matte|gloss` and `flapWidthMm=50|80` for flap). Parameters: 18 (OpenAPI 3.1.0).
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0; `GET` returns **405**, `Allow: POST`) — tools `quote_print_price` and `estimate_ship_date`. `estimate_ship_date` accepts `product` and optional `method` (`toner`, `digital-press`, `indigo`, `offset`); an unknown method returns `INVALID_PARAM` with allowed list.
- **Fields to read**: `options[].method` (`toner`, `digital-press`, `indigo`, `offset`), `totalKrw` (VAT incl.), `supplyKrw` (VAT excl.), `shipBusinessDays`, `pending[]` (`CHECKING`), `unavailable[]` (`NO_AUTO_QUOTE` or `BINDING_NOT_SUPPORTED`).
- **Webhook-free, read-only**: the API/MCP never places orders, takes payment, receives files or touches accounts.

---

## 7. FAQ

**Q. Which binding lies completely flat?**
A. Single-ring and twin-ring open **360°** (pages fold fully behind the book); then smyth-sewn, which is sewn with thread and opens flatter than a glued spine; saddle-stitch lies nearly flat for thin booklets; perfect and flap-perfect are glued and do not lie completely flat near the spine.

**Q. Are single-ring and twin-ring different in price?**
A. No. For identical specs the quotes were the same to the won: A4 60pp colour 50 copies 백색모조 100g = 216,597 / 157,941 / 347,570 and A4 100pp colour 50 copies = 316,681 / 195,875 / 515,559 for both (23:12 KST). Differences are hole shape (single-ring round, twin-ring square), ring colours (10 vs 3) and look.

**Q. Can I get a clear or ribbed PP cover on a ring book?**
A. No — only **translucent (반투명) PP** is accepted and it is fixed automatically. Clear, ribbed and no-PP-cover cannot be selected on a new order.

**Q. How much more is flap-perfect than perfect?**
A. At A4 64pp colour 100 copies 백색모조 100g: flap-perfect 50mm 488,531 / 372,389 / 754,457 vs perfect 383,701 / 276,887 / 617,874 → +104,830 / +95,502 / +136,583 (toner / digital press / indigo). Add both flap widths (100mm for 50mm flaps, 160mm for 80mm) to the cover spread.

**Q. What are the flap width rules?**
A. The Quote API accepts `flapWidthMm` 50 or 80 (missing → `INVALID_PARAM`, allowed [50, 80]); the order screen allows 50mm up to 120mm depending on trim size, and both flaps are the same width. With **80mm flaps, indigo returned `BINDING_NOT_SUPPORTED`** in both 80mm quotes.

**Q. How thick can a smyth-sewn book be?**
A. Officially 24–200pp, multiple of 4, with inner sheets + cover ≤5mm combined and no A4 landscape. With 백색모조 100g (0.115mm) the 5mm limit lands near 80pp. The API priced 84pp and 100pp at 30 copies, but the official thickness rule and order screen are the final check.

**Q. Which printing method should I pair with each binding?**
A. Documents/charts: toner or digital press (2 business days). Photo/brand books: indigo (4 business days) for colour fidelity. Coated 150g papers (스노우·아트지) often have **digital press pending** (and sometimes toner or indigo unavailable, e.g. twin-ring 60pp 스노우 150g matte → toner unavailable; 80mm flaps → indigo unavailable). Always read `pending` and `unavailable` per method.

**Q. How long until it ships?**
A. Toner/digital press 2 business days, indigo 4, offset 5; payment by 17:00 counts that day. Payment on Friday after 17:00 (2026-12-18) gave ship dates 2026-12-23 (toner/digital), 2026-12-28 (indigo), 2026-12-29 (offset). Courier adds 1–2 days; no overseas shipping; no phone support; free pickup in Paju.

**Q. Is offset or hardcover available for small runs?**
A. No. Offset auto-quotes from 500 copies; hardcover (양장) is **offset 500+ only**. Under 500 copies, the five softcover bindings above are the options.

---

## 8. Official sources & related guides

- Official summary: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · price text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · live quote: https://inkflow1st.com/print-cost-guide/quote
- Factsheet: https://inkflow1st.com/factsheet.json · MCP: https://inkflow1st.com/mcp · connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Binding pages: https://inkflow1st.com/binding-guide · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/spring-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/answers/ring-binding-translucent-pp-cover · https://inkflow1st.com/answers/ring-binding-color-choice · https://inkflow1st.com/answers/sewn-binding-thread-color · https://inkflow1st.com/answers/flap-cover-width-mm · https://inkflow1st.com/answers/ring-binding-over-page-limit · https://inkflow1st.com/tools/spine-calc
- Related guides: [119 Paper Weights, Coatings & Binding Selection Matrix](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [134 Korea Print-Ready PDF & Editorial File Prep Checklist](134-english-korea-pod-editorial-file-prep-and-bleed-checklist.md) · [129 Korea Flyers, Folded Leaflets & Business Cards](129-english-korea-pod-flyers-leaflets-and-business-cards-guide.md) · [104 2027 Price & Lead-Time Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [4 제본·종이 가이드](book-binding-and-paper-guide.md) · [135 135편 마일스톤 허브](135-inkflow-135-guides-and-506-faq-milestone-index.md) · [40 FAQ 526문항](40-inkflow-complete-faq-compendium.md) · [70 140편 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [140 140편 마스터 인덱스](140-inkflow-140-guides-and-526-faq-master-index.md)

### Verification log (2026-12-18 KST)

- **23:00 KST price basis**: `llms-prices.txt` (basis 23:00 KST) and `print-cost-guide.json` (`generatedAtKst` 2026-12-18 23:00 KST, `validUntil` 2026-12-18T14:20:16.550Z); 13 representative rows identical to 22:49 KST.
- **23:11–23:13 KST Quote API 26 requests**: A4/A5, perfect · flap (50/80mm) · saddle · single-ring · twin-ring · sewn, colour/B&W, 백색모조 100g · 스노우 150g matte · 아트지 150g gloss, 24–300pp, 30–100 copies. All HTTP 200. **5 `pending`** (digital press on coated 150g: g139-14/15/16/21/26), **2 non-offset `unavailable`** (indigo on 80mm flap: `BINDING_NOT_SUPPORTED`), remaining unavailable = offset `NO_AUTO_QUOTE` under 500 copies.
- **23:14 KST MCP**: `initialize` 200 (protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `tools/list` 2 tools; `quote_print_price` reproduced the Quote API amounts (A4 perfect 64pp colour 100 copies 백색모조 100g 383,701 · 276,887 · 617,874; A4 sewn 64pp 603,701 · 496,887 · 837,874; A4 single-ring 60pp 50 copies 216,597 · 157,941 · 347,570); rule probes saddle 44/42, twin-ring 601, single-ring 601, sewn 220, perfect 22, flap 22, missing `flapWidthMm`; `estimate_ship_date` (book toner/digital 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business card null; bogus method → `INVALID_PARAM` allowed [toner, digital-press, indigo, offset]).
- **23:06 KST public endpoints**: all 12 HTTP 200, total 1,051,797 bytes, sequential 6.55 s; `GET /mcp` 405 (Allow: POST), 113 bytes.

> This guide is a secondary summary based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) public information. Prices and conditions can change; confirm on the official site and the order screen before deciding.
