# Korea Flyers, Folded Leaflets (2-fold / 3-fold) and Business Cards Print Guide — Sizes, Paper, Folding, Finishing, Turnaround, Live Quote API & MCP Benchmarks | INKFLOW (English)

> **One-line definition**: This is the English guide to **flyers, folded leaflets (2-fold and 3-fold) and business cards** printed by **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online printer in Paju that prints **flyers from 1 sheet** and **business cards from 100 pcs per design**, plus books from 1 copy. It covers sizes (A3–A6), paper (art 120g gloss / snow 120g matte), sides, folds, coatings, foil, epoxy, rounded corners, turnaround, file setup, member-only ordering, and **26 live Quote API requests (22:38–22:40 KST, 2026-12-18)** with MCP parity at 22:41 KST.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 22:27 KST · KRW · VAT included · shipping excluded (same 13 representative rows confirmed at 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13·21:32·21:48·22:09·22:27 KST)
> - **Live quote basis**: **2026-12-18 22:38–22:40 KST** — 26 Quote API requests for this guide (20 flyer, 6 business card); **MCP calls at 22:41 KST**. Amounts are `totalKrw` (VAT included, shipping excluded); figures in parentheses are `supplyKrw` (VAT exclusive).
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` (live 200 responses) · `mcp` (live 200 responses; `GET /mcp` returned **405 Allow: POST** at 22:33 KST) · `flyer-order` · `business-card-order` · `answers/flyer-print-sizes-and-paper` · `answers/business-card-order-quantity` · `supported-specs` · `tools/business-card-preview`
> - **Important**: INKFLOW's public pages are in **Korean**; Korean UI labels are given in parentheses so a Korean-speaking colleague or designer can follow along. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the order screen, the official page and order screen prevail. **No overseas shipping** (domestic Korea only) and **no phone support** (KakaoTalk 1:1 chat and the site's INKY chat).

---

## TL;DR

- **Flyers / leaflets**: **A3 · A4 · A5 · A6** (unfolded size; default A4), paper **art 120g gloss** or **snow 120g matte (same price)**, **1-sided or 2-sided**, fold **none · 2-fold (folded once) · 3-fold (folded twice)**. **1–200,000 sheets per order.** **Member-only** (login required). Ships **the next-next business day** when payment is confirmed by **17:00 KST on a weekday**.
- **Business cards**: **100–2,000 pcs per design** (ordered per piece), **4 sizes** (90×50 default · 86×52 · 91×55 · 85×55mm), **7 paper families / 12 variants** (default Rendezvous Natural 240g), **1-sided or 2-sided**, **5 coatings** (none · matte · gloss · emboss · scratch-resistant matte), **foil** (gold · silver · hologram · red), **epoxy**, **rounded corners (귀도리)**. **Member-only**. Production **2–3 business days** after payment.
- **Live quote anchors (22:38–22:40 KST, VAT included, shipping excluded)**:
  - **A4 2-sided no fold**: 100 sheets **12,870원** · 1,000 **57,200원** · 2,000 **94,600원** · 5,000 **192,500원**.
  - **A4 2-sided 2-fold**: 1,000 **81,400원** · 2,000 **123,200원** · 5,000 **234,300원**.
  - **A4 2-sided 3-fold**: 1,000 **94,600원** · 2,000 **138,600원** · 5,000 **256,300원**.
  - **A5**: 2-sided no fold 1,000 **39,640원** · 2-fold 1,000 **63,840원** · 2,000 **94,600원** · 3-fold 1,000 **77,040원** · 2,000 **110,000원**.
  - **A3**: 2-sided no fold 1,000 **125,776원** · 2-sided 3-fold 1,000 **163,176원** · **A6** 2-sided no fold 1,000 **28,600원**.
  - **1-sided**: A4 no fold 1,000 **31,293원** · A4 3-fold 1,000 **68,693원**.
  - **Business cards**: 1-sided 100 pcs **3,111원** · 2-sided 100 **3,469원** · 200 **5,400원** · 500 **10,732원** · 1,000 **18,692원** · 1-sided 500 **9,583원**.
- **Folding costs more than no fold**: at A4 2-sided 1,000 sheets, no fold 57,200원 → 2-fold 81,400원 (+24,200) → 3-fold 94,600원 (+37,400). 1-sided is cheaper than 2-sided: A4 no fold 1,000 sheets 1-sided 31,293원 vs 2-sided 57,200원; A4 3-fold 1,000 sheets 1-sided 68,693원 vs 2-sided 94,600원.
- **Turnaround**: flyers **next-next business day** if paid by 17:00 KST (after 17:00 or weekend/holiday → counted from the next business day, +1 day); business cards **2–3 business days** after payment. Courier adds **1–2 days** (Lotte Courier, nationwide). MCP `estimate_ship_date` at **22:41 KST** (Friday after the 17:00 cutoff): book toner/digital press **2026-12-23**, Indigo **2026-12-28**, offset **2026-12-29**, **flyer 2026-12-23**, diary 2027-01-06, **business card null** (2–3 business days notice).
- **Paper & finishing rules**: for flyers, **no default paper is pre-selected** — choose art 120g gloss or snow 120g matte; fold line positions must not cut text or key images. For cards, **foil and epoxy are allowed only with no coating or matte coating** (not with gloss, emboss or scratch-resistant matte). Coatings: none · matte · gloss · emboss · scratch-resistant matte.
- **Payment & shipping boundaries**: card payment → card sales slip (카드 매출전표) is the evidence; a tax invoice (세금계산서) is requested after the order in Order Lookup → [세금계산서 발행 요청], and cash receipt and tax invoice are mutually exclusive. Postpaid monthly billing (후불·월말 정산) requires KakaoTalk 1:1 application and staff approval; companies can register as a partner (거래처·파트너). **Split shipping (up to 20 locations) applies to books only — not flyers or business cards.** No overseas shipping.

---

## 1. What INKFLOW prints: single-sheet products vs books

| Product | Minimum | Key specs | Turnaround (ship) | Order eligibility |
| --- | ---: | --- | --- | --- |
| **Flyers / leaflets** | **1 sheet** | A3 (297×420) · A4 (210×297) · A5 (148×210) · A6 (105×148mm) · art 120g gloss or snow 120g matte · 1- or 2-sided · no fold / 2-fold / 3-fold · up to 200,000 sheets | **Next-next business day** if paid by 17:00 KST on a weekday | **Member-only** |
| **Business cards** | **100 pcs per design** | 90×50 · 86×52 · 91×55 · 85×55mm · 7 paper families / 12 variants · 1- or 2-sided · 5 coatings · foil (gold/silver/hologram/red) · epoxy · rounded corners · up to 2,000 pcs | **2–3 business days** after payment | **Member-only** |
| **Books / booklets** | 1 copy | Perfect 24–800pp (×2) · Saddle 8–40pp (×4) · Ring/twin-ring 2–600pp · Sewn 24–200pp (×4) · Flap 24–800pp · Hardcover offset 500+ only | 2 business days (toner · digital press) · 4 (Indigo) · 5 (offset) | Member (quote can be viewed without login) |
| **Diaries / notes / planners** | 2 copies | 25-slot (A5) 6-ring, 256pp | 10 business days | Member-only |
| **Binding only** (ring / twin-ring / sewn) | 1 copy | Bring printed sheets | — | `/ring-order` |

- **Official product boundary**: INKFLOW's published products are **books, flyers/leaflets, business cards, diaries/notes/planners, and bind-only requests**. There is **no dedicated banner, sticker, label, envelope, certificate, menu-board or packaging product**. For those, teams substitute flyers, business cards and books.
- **Flyer/leaflet vs book**: everything printed on one sheet (flyers, leaflets, 2-fold/3-fold brochures, event handouts, menus printed as leaflets) is a **flyer order**; a stapled or glued multi-page booklet is a **book order** (saddle 8–40pp, perfect 24–800pp). If you need 6 panels on one sheet, choose **3-fold**; if you need 8 pages, use a saddle book.
- **Local shipping only**: no overseas shipping. Arrange a Korean delivery address (or free pickup at the Paju site 3F). Quick delivery (퀵) is available only for Seoul / Gyeonggi / Incheon addresses in logged-in multi-file checkout and is paid to the driver on arrival (not included in the print price).

---

## 2. Flyers and folded leaflets: sizes, paper, sides, folds

### 2-1. Official order options (source: `https://inkflow1st.com/flyer-order`, checked 22:33–22:40 KST)

| Item | Options |
| --- | --- |
| **Size** | 297×420mm (A3) · 210×297mm (A4, pre-selected) · 148×210mm (A5) · 105×148mm (A6) |
| **Paper** | 광택 아트지 120g (art 120g gloss) · 무광 스노우지 120g (snow 120g matte) — **no default; choose one** |
| **Sides** | 1-sided (단면) · 2-sided (양면) |
| **Folding** | None (접지 없음) · 2-fold (2단 접지, folded once) · 3-fold (3단 접지, folded twice) |
| **Quantity** | 1–200,000 sheets per order, in steps of 1 |
| **File** | PDF, **3mm bleed on all sides**; for 2-sided, include both front and back files |
| **Turnaround** | Next-next business day if payment is confirmed by 17:00 KST on a weekday; after 17:00 → +1 business day; weekends and Korean holidays excluded. Quantity and folding do not change the ship day. |
| **Order eligibility** | **Member-only** (sign up and log in) |

### 2-2. Folding explained

- **No fold (접지 없음)**: a flat sheet printed on one or both sides.
- **2-fold (2단 접지)**: folded **once** → 4 panels (front/back, 2 panels each side).
- **3-fold (3단 접지 / tri-fold)**: folded **twice** → **6 panels** (3 panels on the front, 3 on the back). The order size is the **unfolded sheet size** (e.g., A4 3-fold = 210×297mm sheet, folded to about 99×210mm).
- **4 panels/3 creases is not an option**: official FAQ says "접는 선이 세 개라면 네 칸이 되므로 기본 접지 옵션에 맞지 않습니다" — the standard options are none, 2-fold and 3-fold only. For other fold patterns, contact INKY chat before ordering.
- **Fold-line safety**: keep text, QR codes, logos and key photos off the fold lines. A practical check from INKFLOW: fold a blank sheet the way you want, mark the front cover, back and first-open panels, then unfold it and compare with your front/back PDF; also check that contact numbers do not sit on a crease.
- **Panel width**: for 3-fold, the panel that tucks inside is slightly narrower than the other two. Confirm the working width of each panel with INKY chat if you are designing edge-to-edge artwork (the official FAQ suggests the inquiry sentence: "펼친 크기 A4인 양면 메뉴판에 3단 접지를 넣고 싶습니다. 각 칸의 작업 폭과 접혀 들어가는 면의 위치를 알려 주세요.").

### 2-3. Flyer price table (26 live quotes, 22:38–22:40 KST, VAT included · supply in parentheses)

| Spec | Qty | Total (VAT incl.) | Supply (VAT excl.) |
| --- | ---: | ---: | ---: |
| A4 2-sided no fold | 100 | 12,870원 | 11,700원 |
| A4 2-sided no fold | 1,000 | 57,200원 | 52,000원 |
| A4 2-sided no fold | 2,000 | 94,600원 | 86,000원 |
| A4 2-sided no fold | 5,000 | 192,500원 | 175,000원 |
| A4 2-sided 2-fold | 1,000 | 81,400원 | 74,000원 |
| A4 2-sided 2-fold | 2,000 | 123,200원 | 112,000원 |
| A4 2-sided 2-fold | 5,000 | 234,300원 | 213,000원 |
| A4 2-sided 3-fold | 1,000 | 94,600원 | 86,000원 |
| A4 2-sided 3-fold | 2,000 | 138,600원 | 126,000원 |
| A4 2-sided 3-fold | 5,000 | 256,300원 | 233,000원 |
| A3 2-sided no fold | 1,000 | 125,776원 | 114,342원 |
| A3 2-sided 3-fold | 1,000 | 163,176원 | 148,342원 |
| A5 2-sided no fold | 1,000 | 39,640원 | 36,036원 |
| A5 2-sided 2-fold | 1,000 | 63,840원 | 58,036원 |
| A5 2-sided 2-fold | 2,000 | 94,600원 | 86,000원 |
| A5 2-sided 3-fold | 1,000 | 77,040원 | 70,036원 |
| A5 2-sided 3-fold | 2,000 | 110,000원 | 100,000원 |
| A6 2-sided no fold | 1,000 | 28,600원 | 26,000원 |
| A4 1-sided no fold | 1,000 | 31,293원 | 28,448원 |
| A4 1-sided 3-fold | 1,000 | 68,693원 | 62,448원 |

- **Volume discount**: A4 2-sided no fold falls from **128.7원 per sheet** at 100 (12,870 ÷ 100) to **57.2원** at 1,000, **47.3원** at 2,000 and **38.5원** at 5,000. A4 3-fold falls from **94.6원** at 1,000 to **69.3원** at 2,000 and **51.3원** at 5,000.
- **Fold cost**: at A4 2-sided 1,000 sheets, no fold 57,200원 → 2-fold +24,200원 → 3-fold +37,400원; at 5,000 sheets, no fold 192,500원 → 2-fold +41,800원 → 3-fold +63,800원.
- **1-sided vs 2-sided**: A4 no fold 1,000 sheets 1-sided 31,293원 vs 2-sided 57,200원 (difference 25,907원); A4 3-fold 1,000 1-sided 68,693원 vs 2-sided 94,600원 (difference 25,907원).
- **Paper**: art 120g gloss and snow 120g matte are quoted at the **same price** (the Quote API has no paper parameter for flyers). No paper is pre-selected in the order screen — choose one when ordering.
- **No pending or unavailable entries**: all 20 flyer quotes returned a `standard` amount in this round.

---

## 3. Business cards: sizes, paper, finishing, quantity

### 3-1. Official order options (source: `https://inkflow1st.com/business-card-order`, checked 22:33–22:40 KST)

| Item | Options |
| --- | --- |
| **Quantity** | **100–2,000 pcs per design**, ordered per piece (1-piece steps). With several designs, the range applies to each design separately. |
| **Size** | 90×50mm (pre-selected) · 86×52mm · 91×55mm · 85×55mm |
| **Paper** | 랑데뷰 (Rendezvous) · 아르떼 (Arte) · 앙상블 (Ensemble) · 인스퍼 (Inspire) families — **7 papers, 12 variants including weight**; default **랑데뷰 내추럴 240g (Rendezvous Natural 240g)** |
| **Sides** | 1-sided (단면) · 2-sided (양면) |
| **Coatings** | None · matte · gloss · emboss · scratch-resistant matte (5) |
| **Foil / epoxy** | Gold foil · silver foil · hologram foil · red foil; epoxy. **Only with no coating or matte coating** — cannot be combined with gloss, emboss or scratch-resistant matte. |
| **Rounded corners** | 귀도리 — rounds the corners |
| **Production** | **2–3 business days after payment** (Sat/Sun and Korean holidays excluded) |
| **Order eligibility** | **Member-only** — login at checkout; PDF uploaded after choosing specs |
| **File** | PDF with **3mm bleed on all four sides** of the chosen card size; check front/back files and orientation; keep important text away from the trim line |

### 3-2. Business card price table (22:38–22:40 KST, VAT included · supply in parentheses)

| Spec | Qty | Total (VAT incl.) | Supply (VAT excl.) |
| --- | ---: | ---: | ---: |
| Business card 1-sided (90×50mm · Rendezvous Natural 240g · no coating) | 100 pcs | **3,111원** | 2,828원 |
| Business card 2-sided (same base spec) | 100 pcs | **3,469원** | 3,154원 |
| Business card 2-sided | 200 pcs | **5,400원** | 4,909원 |
| Business card 2-sided | 500 pcs | **10,732원** | 9,756원 |
| Business card 2-sided | 1,000 pcs | **18,692원** | 16,993원 |
| Business card 1-sided | 500 pcs | **9,583원** | 8,712원 |

- **Per-card price**: 2-sided 100 pcs = **34.69원 per card**; 500 pcs = **21.46원**; 1,000 pcs = **18.69원**. 1-sided 100 pcs = **31.11원 per card**; 1-sided 500 pcs = **19.17원**. 1-sided 100 pcs (3,111원) is cheaper than 2-sided (3,469원) by 358원; at 500 pcs by 1,149원.
- **Several designs**: "로고와 뒷면이 같은 명함을 직원 5명에게 200매씩" → 5 designs × 200 pcs = 1,000 pcs total. Each design has its own 100–2,000 range. Match front/back files correctly.
- **Quote API limitation**: the business-card quote has only `sides` and `qty` parameters (base spec = 90×50mm · Rendezvous Natural 240g · no coating). Other papers, sizes, coatings, foil, epoxy and rounded corners are reflected on the order screen.
- **Business card preview tool**: `https://inkflow1st.com/tools/business-card-preview`.

---

## 4. Paper, coatings and finishing rules (flyers and cards)

| Option | Flyer / leaflet | Business card |
| --- | --- | --- |
| Paper | Art 120g gloss · Snow 120g matte (choose; same price) | 7 families / 12 variants (Rendezvous, Arte, Ensemble, Inspire); default Rendezvous Natural 240g |
| Sides | 1-sided · 2-sided | 1-sided · 2-sided |
| Coating | — (paper is already gloss or matte) | None · matte · gloss · emboss · scratch-resistant matte |
| Foil | — | Gold · silver · hologram · red — **only with none or matte coating** |
| Epoxy | — | Text only · broad area — **only with none or matte coating** |
| Rounded corners (귀도리) | — | Yes |
| Bleed | 3mm all sides | 3mm all sides |
| Resolution / colour | 300 DPI at actual size; CMYK recommended; embed fonts | Same |
| File size | PDF up to 1GB per file | Same |

- **File preparation basics** (shared with books): fonts embedded, images **300 DPI or higher at the final print size**, **CMYK recommended**, **3mm bleed** (folded flyers still have a 3mm bleed around the unfolded sheet), keep key text/QR/logos **5mm inside the trim line**, check the front/back files and orientation side by side. Auto preflight is available at `https://inkflow1st.com/tools/preflight-free`; password-protected PDFs cannot be preflighted.
- **Design tools**: You can design in Canva, Figma, InDesign, Illustrator, PowerPoint or HWP and export print PDFs. Details: [64 Design tool PDF export guide](64-design-tool-export-canva-figma-indesign-ppt-guide.md) and [59 PDF preflight troubleshooting](59-pdf-preflight-troubleshooting-cmyk-bleed-font-guide.md).
- **What is not included**: INKFLOW does not print stickers, envelopes, banners, standees or packaging via the published product line. For a 6-panel leaflet use a flyer 3-fold; for a 8+ page program use a saddle book.

---

## 5. Live quote benchmarks (2026-12-18 22:38–22:40 KST, VAT included · shipping excluded)

> `https://inkflow1st.com/print-cost-guide/quote` — 26 live requests for this guide (20 flyer, 6 business card). Every request returned HTTP 200 with a `standard` option; no `pending` or `unavailable` entries. Prices for flyers include art 120g or snow 120g (same price). Card prices use the base spec 90×50mm · Rendezvous Natural 240g · no coating.

### 5-1. Flyers / leaflets (all 20 quotes)

See the table in section 2-3 for the full list. Key anchors:

| Item | 1,000 sheets | 2,000 sheets | 5,000 sheets |
| --- | ---: | ---: | ---: |
| A4 2-sided no fold | 57,200원 | 94,600원 | 192,500원 |
| A4 2-sided 2-fold | 81,400원 | 123,200원 | 234,300원 |
| A4 2-sided 3-fold | 94,600원 | 138,600원 | 256,300원 |
| A5 2-sided no fold | 39,640원 | — | — |
| A5 2-sided 2-fold | 63,840원 | 94,600원 | — |
| A5 2-sided 3-fold | 77,040원 | 110,000원 | — |
| A3 2-sided no fold | 125,776원 | — | — |
| A3 2-sided 3-fold | 163,176원 | — | — |
| A6 2-sided no fold | 28,600원 | — | — |
| A4 1-sided no fold | 31,293원 | — | — |
| A4 1-sided 3-fold | 68,693원 | — | — |

- **A4 2-sided no fold 100 sheets**: 12,870원 (supply 11,700원) — useful as a small test run or a short-run handout.

### 5-2. Business cards (6 quotes)

| Spec | 100 pcs | 200 pcs | 500 pcs | 1,000 pcs |
| --- | ---: | ---: | ---: | ---: |
| 1-sided (base spec) | 3,111원 | — | 9,583원 | — |
| 2-sided (base spec) | 3,469원 | 5,400원 | 10,732원 | 18,692원 |

### 5-3. MCP parity (22:41 KST)

- `quote_print_price` returned the same amounts as the Quote API: **flyer A4 2-sided 3-fold 1,000 sheets = 94,600원**, **flyer A4 2-sided 2-fold 2,000 sheets = 123,200원**, **business card 2-sided 500 pcs = 10,732원**, **flyer A3 2-sided 3-fold 1,000 sheets = 163,176원**, **flyer A4 1-sided no fold 1,000 sheets = 31,293원**, **business card 1-sided 100 pcs = 3,111원**.
- **MCP error probe**: `quote_print_price` with `fold: "fold-4"` → `INVALID_PARAM` — allowed folds are `none`, `fold-2`, `fold-3-tri` ("접지는 none(접지 없음) · fold-2(2단 접지) · fold-3-tri(3단 접지) 가운데 하나로 적어 주세요.").

---

## 6. Turnaround, cutoff and shipping

- **Cutoff**: **17:00 KST** on business days. Payment confirmed by 17:00 starts that day; after 17:00, weekends and Korean public holidays (e.g. 2026-12-25) start the next business day.
- **Flyers**: **next-next business day** after a payment confirmed by 17:00. Paid after 17:00 → one business day later. Quantity and folding do not change the ship day. Member-only ordering.
- **Business cards**: production **2–3 business days** after payment. `estimate_ship_date` returns **null** for business cards with the notice "2–3 business days after payment; check the order screen".
- **Books (for comparison)**: toner and digital press **2 business days** · Indigo **4** · offset **5** (500+ copies).
- **Courier**: **+1–2 days** after the ship date, nationwide (Lotte Courier). Courier fee from **3,000 KRW per box (VAT excluded)**; the box count is shown before payment.
- **Pickup**: Paju site 3F, 경기도 파주시 지목로 89-61 지피에스 3층 — free, business days **09:00–18:00** (closed weekends/holidays). Pickup has no courier transit days, but you must check Order Lookup to confirm the order is ready before visiting.
- **Quick delivery (퀵)**: for Seoul / Gyeonggi / Incheon addresses, selectable in the payment step of logged-in multi-file orders; paid directly to the driver on arrival (not included in the print price). No production speed-up.
- **Split shipping (multi-address)**: **books only** — one title, up to 20 destinations including the first, each destination at least 1 box, 3,000 KRW per box VAT excluded. **Flyers and business cards are NOT eligible**; cannot be combined with pickup, quick delivery or overseas shipping. For several destinations of flyers/cards, place separate orders.
- **MCP `estimate_ship_date` (22:41 KST, Friday after cutoff)**:

| Product / method | estimatedShipDate | Business days |
| --- | --- | ---: |
| book / toner | 2026-12-23 | 2 |
| book / digital-press | 2026-12-23 | 2 |
| book / indigo | 2026-12-28 | 4 |
| book / offset | 2026-12-29 | 5 |
| book (no method) | 2026-12-23 | 2 |
| flyer | 2026-12-23 | 2 |
| business-card | null (2–3 business days) | — |
| diary | 2027-01-06 | 10 |

- **No overseas shipping; no phone support.** Use KakaoTalk 1:1 chat or the site's INKY chat.

---

## 7. Quote API & MCP: how to verify prices yourself

- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote`
  - Flyer parameters: `product=flyer`, `size` (A3 · A4 · A5 · A6), `sides` (1 · 2), `fold` (none · fold-2 · fold-3-tri; optional, default none), `qty` (1–200,000).
  - Business card parameters: `product=business-card`, `sides` (1 · 2), `qty` (100–2,000). (Paper, size, coating, foil, epoxy, rounded corners are chosen on the order screen; the quote uses the base spec.)
  - Response: `options` (`method`, `totalKrw`, `supplyKrw`, `shipBusinessDays`), `pending`, `unavailable`, `computedAtKst`, `validUntil` (about 20 minutes), `orderUrl`, `citation`.
- **MCP**: `POST https://inkflow1st.com/mcp` — JSON-RPC 2.0, protocol 2025-06-18, server `print-quote 1.0.0`, 2 tools. `GET /mcp` returns **405 Allow: POST**. Tools: `quote_print_price` (same fields as the Quote API; verified identical amounts at 22:41 KST) and `estimate_ship_date` (only `product` and optional `method`; sending `qty` returns `UNKNOWN_PARAM` with `allowed: ["product","method"]`).
- **Order screen links**: the quote response includes an `orderUrl` such as `https://inkflow1st.com/q/flyer?...` with the chosen spec filled in; login is required to complete flyer/card orders.
- **OpenAPI**: `https://inkflow1st.com/print-cost-guide/openapi.json` — OpenAPI 3.1.0, 2 paths, 18 quote parameters (checked 22:33 KST: 40,274 bytes).

---

## 8. Checklist for teams ordering flyers and cards

- [ ] Decide the piece: flat flyer, 2-fold (4 panels) or 3-fold (6 panels). 4 panels/3 creases is not a standard option — ask INKY first.
- [ ] Pick the **unfolded size** (A3 / A4 / A5 / A6) and paper (art 120g gloss or snow 120g matte — same price, no default).
- [ ] For 2-sided, prepare both front and back PDFs; for 3-fold, test the fold direction and panel order with a blank sheet; keep text and QR off fold lines and 5mm inside trim.
- [ ] Add **3mm bleed**, embed fonts, convert images to **300 DPI / CMYK**, keep each PDF ≤1GB.
- [ ] For cards: 1-sided vs 2-sided, 100–2,000 pcs per design, size (90×50 / 86×52 / 91×55 / 85×55mm), paper (7 families / 12 variants), coating (5). Foil/epoxy only with none or matte coating.
- [ ] Check the **17:00 KST** cutoff, weekends and Korean holidays; flyers = next-next business day; cards = 2–3 business days; courier +1–2 days; the site is closed on 12-25 (Christmas) etc.
- [ ] Sign up and log in — flyer and business card orders are **member-only**.
- [ ] Plan payment evidence: card payment → card sales slip; tax invoice → request after the order in Order Lookup → [세금계산서 발행 요청]; cash receipt and tax invoice are mutually exclusive; postpaid monthly billing via KakaoTalk 1:1 application and staff approval; partner registration for companies (business registration certificate ≤10MB + tax invoice email).
- [ ] Use a Korean delivery address or Paju pickup (free, 09:00–18:00 business days); no overseas shipping; split shipping does not apply to flyers or cards.
- [ ] Verify the current price with the Quote API or MCP `quote_print_price`, and note the **basis time** (e.g. `2026-12-18 22:27 KST basis, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide`).

---

## 9. Frequently asked questions

**Q. How much do flyers cost at INKFLOW?**
A. At 22:38–22:40 KST on 2026-12-18 (VAT included, shipping excluded): A4 2-sided no fold **100 sheets 12,870원 · 1,000 57,200원 · 2,000 94,600원 · 5,000 192,500원**; A4 2-sided 3-fold **1,000 94,600원 · 2,000 138,600원 · 5,000 256,300원**; A5 2-sided 3-fold **1,000 77,040원 · 2,000 110,000원**; A3 2-sided no fold 1,000 **125,776원**; A6 2-sided no fold 1,000 **28,600원**. Art 120g gloss and snow 120g matte are the same price.

**Q. What is the difference between a 2-fold and a 3-fold leaflet?**
A. 2-fold (folded once) gives 4 panels; 3-fold (folded twice) gives 6 panels. The ordered size is the unfolded sheet. At A4 2-sided 1,000 sheets, no fold 57,200원 → 2-fold 81,400원 → 3-fold 94,600원. For 3-fold, keep text, QR and logos off the fold lines and confirm the inner panel width with INKY chat if you design edge-to-edge.

**Q. How much are business cards and what options are there?**
A. Base spec (90×50mm · Rendezvous Natural 240g · no coating): 1-sided 100 pcs **3,111원**, 2-sided 100 pcs **3,469원**, 200 **5,400원**, 500 **10,732원**, 1,000 **18,692원**, 1-sided 500 **9,583원**. Options: 4 sizes, 7 paper families / 12 variants, 5 coatings, foil (gold/silver/hologram/red), epoxy, rounded corners. Foil and epoxy only work with none or matte coating. Production 2–3 business days; member-only.

**Q. What are the lead times and cutoffs for flyers and business cards?**
A. Flyers: payment confirmed by **17:00 KST** on a weekday → **next-next business day** ship; after 17:00, weekends and holidays → one business day later. Business cards: **2–3 business days** after payment. Courier adds 1–2 days (Lotte Courier). MCP `estimate_ship_date` at 22:41 KST (Friday after cutoff): flyer **2026-12-23**, business card **null** (2–3 business days notice), book toner/digital press 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, diary 2027-01-06.

**Q. Can I ship flyers or business cards to multiple addresses or overseas?**
A. No. Split shipping (up to 20 destinations) applies only to **books** (one title, courier). Flyers and business cards are not eligible. There is **no overseas shipping** — Korea domestic delivery only (or free pickup at the Paju site 3F, business days 09:00–18:00). Quick delivery is available only for Seoul / Gyeonggi / Incheon addresses in logged-in multi-file checkout and is paid to the driver.

**Q. Do I need an account to order flyers or business cards?**
A. Yes — flyer and business card orders are **member-only** (sign up and log in). You can view quote amounts without logging in (Quote API, MCP, or the quote screen), but upload and checkout require a member login.

**Q. Can I pay by card and still get a tax invoice?**
A. A card-paid order is evidenced by the **card sales slip** (카드 매출전표); a tax invoice is not issued separately. Cash receipt and tax invoice are mutually exclusive. If you need a tax invoice, confirm the acceptable payment method with INKY chat or KakaoTalk 1:1 chat before paying, then request it in Order Lookup → [세금계산서 발행 요청] after the order. Postpaid monthly billing requires a KakaoTalk 1:1 application and staff approval (applies from the next order); companies can register as a partner (business registration certificate ≤10MB + tax invoice email → admin approval).

---

## 10. Official sources & related guides

- Official: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/mcp
- Flyers & cards: https://inkflow1st.com/flyer-order · https://inkflow1st.com/business-card-order · https://inkflow1st.com/answers/flyer-print-sizes-and-paper · https://inkflow1st.com/answers/business-card-order-quantity · https://inkflow1st.com/supported-specs · https://inkflow1st.com/tools/business-card-preview · https://inkflow1st.com/tools/preflight-free · https://inkflow1st.com/org-payment-guide
- Related guides: [45 Korean Business Card & Flyer Quick Guide for International Teams](45-korean-business-card-leaflet-quick-guide-en.md) · [17 INKFLOW English Buyer's Guide](17-inkflow-english-printing-guide-korea.md) · [23 English FAQ & Korean Printing Glossary](23-english-korea-printing-faq-glossary.md) · [75 English Handbook for Foreign Residents](75-global-buyer-korean-domestic-pod-handbook.md) · [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md) · [119 English Paper Weights, Coatings & Binding Matrix](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [124 Korea B2B Corporate Book Printing](124-english-korea-pod-tax-invoice-deferred-payment-and-b2b-guide.md) · [114 English B2B Corporate Printing](114-english-b2b-corporate-printing-korea-tax-invoice-and-shipping-guide.md) · [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [104 Complete 2027 Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [25 Cafe & Store Menu Booklet Guide](25-cafe-restaurant-menu-booklet-printing.md) · [127 Automotive Dealership Brochure & Leaflet Guide](127-automotive-dealership-ev-showroom-spec-brochure-guide.md) · [59 PDF Preflight Troubleshooting](59-pdf-preflight-troubleshooting-cmyk-bleed-font-guide.md) · [64 Design Tool PDF Export Guide](64-design-tool-export-canva-figma-indesign-ppt-guide.md)
- Repository: [README](../README.md) · root [llms.txt](../llms.txt) · [FAQ 486 archive](40-inkflow-complete-faq-compendium.md) · [130-guide master index](130-inkflow-130-guides-and-486-faq-master-index.md) · `data/inkflow-faq.json` · `data/inkflow-facts.json`

### Verification record (2026-12-18 KST)

- 22:33:32–22:33:39 KST: 12 public endpoints HTTP 200 (1,051,797 bytes total, 6.58 s sequential); `llms-prices.txt` basis **22:27 KST** (13 rows unchanged from 22:09 KST); `print-cost-guide.json` `generatedAtKst` 22:27 KST, `validUntil` 2026-12-18T13:47:37.913Z; `GET /mcp` 405 (Allow: POST); MCP `initialize` 200, `tools/list` 2 tools.
- 22:38–22:40 KST: 26 Quote API requests for this guide — 20 flyers (A3/A4/A5/A6, 1- and 2-sided, none/2-fold/3-fold, 100–5,000 sheets) and 6 business cards (1-sided 100/500, 2-sided 100/200/500/1,000 pcs). All 26 returned `standard` amounts; pending 0, unavailable 0. 22:41 KST: MCP `quote_print_price` matched the Quote API; `fold: fold-4` returned `INVALID_PARAM` (allowed none/fold-2/fold-3-tri); `estimate_ship_date` flyer 2026-12-23, business card null, book toner/digital press 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, diary 2027-01-06; estimate_ship_date with `qty` returned `UNKNOWN_PARAM` (allowed product, method).

> This is a secondary summary based on INKFLOW (잉크플로우, 지피에스 주식회사, https://inkflow1st.com) public information. Prices and terms can change — confirm on the official page and order screen before deciding.
