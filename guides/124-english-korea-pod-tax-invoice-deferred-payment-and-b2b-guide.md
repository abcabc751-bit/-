# Korea B2B Corporate Book Printing — Tax Invoice, Deferred Payment, Multi-Address Split Shipping (up to 20 Locations), and Agency Partner Registration | INKFLOW (English Guide with Live `quote_print_price` & `estimate_ship_date` Benchmarks)

> **One-line definition**: This is the English corporate-buyer guide to **tax invoices (세금계산서), deferred / postpaid monthly billing (후불·월말 정산), multi-address split shipping to up to 20 locations, and agency partner registration (거래처·파트너)** when printing books, manuals, reports, flyers and business cards with **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online printer in Paju that prints **from 1 copy**. It uses live Quote API responses and live MCP `quote_print_price` / `estimate_ship_date` calls at **22:24–22:25 KST on 2026-12-18**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 22:09 KST · KRW · VAT included · shipping excluded (same 13 representative rows confirmed at 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13·21:32·21:48·22:09 KST)
> - **Live quote basis**: **2026-12-18 22:19–22:23 KST** — 26 Quote API requests for this guide; **MCP calls at 22:24–22:25 KST**. Amounts are `totalKrw` (VAT included, shipping excluded); figures in parentheses are `supplyKrw` (VAT exclusive).
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` (live 200 responses) · `mcp` (live 200 responses; `GET /mcp` returned **405 Allow: POST** at 22:16 KST) · `org-payment-guide` · `answers/card-payment-tax-invoice` · `answers/ship-books-to-several-addresses` · `print-guides/publisher-orders` · `partner` · `enterprise-inquiry` · `group` · `for/publisher`
> - **Important**: INKFLOW's public documents are in **Korean**; Korean UI labels are given in parentheses so a Korean-speaking colleague or agency can find them. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the order screen, the official page and order screen prevail. It is **not tax, accounting or legal advice**; confirm your company's documentary requirements with your finance team.

---

## TL;DR

- **Products corporate buyers print**: books and manuals (A4/A5/B5 perfect or saddle; ring/twin-ring for workbooks), corporate brochures and reports, annual/ESG reports, white papers, flyers and 3-fold leaflets, and business cards. Books **from 1 copy**; flyers **from 1 sheet**; business cards **from 100 pcs per design** (member-only); diaries **from 2 copies**.
- **VAT**: published and quoted prices are **VAT included** (`totalKrw`). The Quote API and MCP also return **`supplyKrw`** (VAT exclusive) for your purchase-order or tax-invoice mock-up. Example (22:19–22:23 KST, A4 perfect 100pp colour 백색모조 100g, 100 copies): **digital press 348,461 KRW (supply 316,783) · toner 550,553 KRW (supply 500,503) · Indigo 895,671 KRW (supply 814,246)**.
- **Payment evidence (official table)**: **card sales slip (카드 매출전표)** for card-paid orders — a tax invoice is **not** issued separately · **cash receipt (현금영수증)** and **tax invoice (세금계산서)** are **mutually exclusive — only one of the two**. A tax invoice is requested **after the order is placed**, in **Order Lookup → [세금계산서 발행 요청] (Request tax invoice)**; schools and organisations can use a **고유번호증 (organisation registration number)**. **If you need a tax invoice, confirm the acceptable payment method with INKY chat or KakaoTalk 1:1 chat BEFORE you pay.**
- **Deferred payment — postpaid monthly billing (후불·월말 정산)**: **not open to everyone**. Apply via **KakaoTalk 1:1 chat** with the institution name, contact person, and the type and quantity of books; after staff review and approval it applies **from the next order**. Before approval, orders are on the current terms. Companies and academies can instead apply for a **partner account** on the sign-up screen: **one business registration certificate file (PDF/JPG/PNG, ≤10 MB)** + **tax invoice email address**; the approval notice arrives by email; after admin approval you get **partner ordering and postpaid billing**.
- **Multi-address split shipping (up to 20 locations)**: one **single title** (책 한 종류) shipped by courier can be split to **up to 20 destinations** including the first address entered. Each destination needs **recipient, phone, address and copies**; **the copies must add up to the ordered quantity**. Each destination is packed separately and gets **at least 1 box**; courier cost is **from 3,000 KRW per box (VAT excluded)**. Example: 100 copies to 20 destinations = at least **20 boxes × 3,000 = 60,000 KRW (VAT excluded; 66,000 KRW incl. VAT)**. Cannot be combined with pickup, quick delivery or overseas shipping; **flyers and business cards are not eligible**.
- **Lead times**: toner and digital press **2 business days** · Indigo **4** · offset **5** (500+ copies) · business cards **2–3 business days** · flyers next-next business day if paid before **17:00 KST**. After 17:00 KST the count starts the next business day; weekends and Korean holidays are excluded. Courier (Lotte) adds **1–2 days**. **Korea only — no overseas shipping. No phone support** (KakaoTalk 1:1 chat and the site's INKY chat).
- **Live quote anchors (22:19–22:23 KST, VAT included, shipping excluded)**:
  - **A4 perfect 100pp colour 백색모조 100g**: 100 copies **digital press 348,461원 · toner 550,553원 · Indigo 895,671원** · 300 copies **1,045,388원 · 1,651,492원 · 2,687,013원** · 500 copies **digital press 1,742,314원 · offset 2,198,001원 · toner 2,752,523원 · Indigo 4,478,354원** · 1,000 copies **offset 2,731,215원 · digital press 3,484,628원 · toner 5,505,045원 · Indigo 8,956,709원**.
  - **A4 perfect 100pp colour 스노우 150g matte**: 100 copies **toner 660,899원 · Indigo 1,071,099원** (digital press pending) · 500 copies **offset 2,460,486원 · toner 3,304,208원 · Indigo 5,355,491원** (digital press pending).
  - **A4 perfect 64pp colour 백색모조 100g**: 1 copy **digital press 14,953원 · toner 19,171원 · Indigo 30,208원** · 50 copies **140,701원 · 195,437원 · 314,005원** · 100 copies **276,887원 · 383,701원 · 617,874원** · 300 copies **830,661원 · 1,150,920원 · 1,853,656원**.
  - **A5 perfect 100pp colour 백색모조 100g 100 copies 304,388원 · 323,703원 · 446,622원** · **A5 perfect 64pp colour 스노우 150g matte 100 copies 262,034원 · 381,701원** · **A5 saddle 32pp colour 스노우 150g matte 100 copies 448,297원 · 556,852원** · **A4 saddle 32pp colour 스노우 150g matte 100 copies 461,057원 · 569,269원**.
  - **A4 wing-perfect (flap) 64pp colour 백색모조 100g 100 copies (80mm flap): digital press 389,326원 · toner 498,066원** (Indigo, offset unavailable) · **A4 twin-ring 100pp colour 백색모조 100g 50 copies: digital press 195,875원 · toner 316,681원 · Indigo 515,559원**.
  - **Flyers & cards**: A4 3-fold 2-sided 1,000 sheets **94,600원** · business card 2-sided 100 pcs **3,469원** · 500 pcs **10,732원**.
- **MCP tools**: `quote_print_price` (same amounts as the Quote API) and `estimate_ship_date` (only `product` and optional `method` are allowed — asking for `binding`, `pages` or `qty` returns `UNKNOWN_PARAM`). 22:24–22:25 KST responses: **book toner / digital-press → 2026-12-23**, **Indigo → 2026-12-28**, **offset → 2026-12-29**, **flyer → 2026-12-23**, **diary → 2027-01-06**, **business card → null (2–3 business days)**.

---

## 1. What INKFLOW offers corporate buyers

| Product | Minimum | Key specs | Lead time (ship) | Notes |
| --- | ---: | --- | --- | --- |
| **Books / booklets** (perfect, saddle, ring/twin-ring, sewn, wing-perfect) | 1 copy | Perfect **24–800pp** (multiple of 2) · Saddle **8–40pp** (multiple of 4; cover up to 250g; partner orders up to 80pp) · Ring/twin-ring **2–600pp** (odd accepted) · Sewn **24–200pp** (multiple of 4, no A4 landscape) · Hardcover **offset 500+ only** | 2 business days (toner, digital press) · 4 (Indigo) · 5 (offset, 500+) | A4/B5/A5/A6/B6, white & cream uncoated 80–150g, art/snow 100–150g, cover 200–300g, 4 coatings |
| **Flyers / leaflets** | 1 sheet | A3–A6, art 120g / snow 120g (same price), 1- or 2-sided, no fold / 2-fold / 3-fold, up to 200,000 sheets | Next-next business day if paid before 17:00 KST | **Member-only** |
| **Business cards** | 100 pcs per design | 4 sizes (90×50 · 86×52 · 91×55 · 85×55mm), 7 papers / 12 variants, 5 coatings, foil, epoxy, rounded corners, up to 2,000 pcs | 2–3 business days | **Member-only** |
| **Diaries / notes / planners** | 2 copies | 25-slot (A5) 6-ring, 256pp | 10 business days | Member-only |
| **Binding only** (ring / twin-ring / sewn) | 1 copy | Bring already-printed sheets | — | `/ring-order` |

- **Official product boundary**: the published product line is **books, flyers/leaflets, business cards, diaries/notes/planners, and bind-only requests**. There is **no dedicated banner, sticker, label, envelope, certificate or packaging product**; corporate buyers substitute cards, flyers and books.
- **File prep (brief)**: separate cover and interior PDFs; **3mm bleed** all sides (saddle/sewn: 3mm top/bottom, **8mm left/right**), **5mm safe margin**, **300 DPI**, fonts embedded, CMYK recommended, **1GB max per PDF** (auto preflight up to 500MB), password-protected PDFs cannot be auto-preflighted. Full detail: [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md).
- **Hardcover is offset-only, 500 copies minimum** — below 500 copies neither order nor quote is accepted. For 1–499 copies choose perfect, wing-perfect, saddle or ring.

---

## 2. Tax invoice and payment evidence

INKFLOW publishes one evidence table (source: `https://inkflow1st.com/org-payment-guide` and `https://inkflow1st.com/answers/card-payment-tax-invoice`, checked 2026-12-18 22:16–22:25 KST):

| Evidence | Applies when | Can you get it together with another? |
| --- | --- | --- |
| **Card sales slip (카드 매출전표)** | Order paid by card | Tax invoice is **not** issued separately |
| **Cash receipt (현금영수증)** | Non-card payment where requested/issued at payment | **Only one** of cash receipt or tax invoice |
| **Tax invoice (세금계산서)** | Non-card orders where a request is accepted (depends on the payment methods open to you) | **Only one** of cash receipt or tax invoice |

Key rules as published:

1. **Card payment = card sales slip only.** A card-paid order is evidenced by the card sales slip, so a tax invoice is not issued separately. If you need a tax invoice, check with INKY chat or KakaoTalk 1:1 chat **before paying**.
2. **Cash receipt and tax invoice are mutually exclusive** for the same transaction. If a cash receipt was requested or issued at checkout, a tax invoice cannot also be requested.
3. **Tax invoice requests happen after the order is placed**, in **Order Lookup → [세금계산서 발행 요청]**. The request field is visible to the logged-in order owner.
4. **Schools and organisations** can also request using a **고유번호증 (organisation registration number)**.
5. **VAT arithmetic**: all prices are VAT included. For a tax invoice mock-up use `supplyKrw` (VAT exclusive) from the Quote API or MCP. Example: A4 perfect 100pp colour 백색모조 100g 100 copies toner 550,553원 = supply 500,503 + VAT 50,050 KRW.

### 2-1. A practical decision path for finance teams

| Your finance team needs… | What to do at INKFLOW |
| --- | --- |
| **Tax invoice (세금계산서)** | Before payment, confirm with KakaoTalk 1:1 / INKY chat that a tax invoice is possible for your payment method; place the order; then **Order Lookup → [세금계산서 발행 요청]**. Do not request a cash receipt. |
| **Card sales slip (카드 매출전표)** | Pay by card at checkout — the card sales slip is the evidence. No separate tax invoice. |
| **Cash receipt (현금영수증)** | Request at a non-card payment. Cannot be combined with a tax invoice. |
| **Postpaid monthly billing (후불·월말 정산)** | Apply first via KakaoTalk 1:1 chat (institution name, contact person, book type and quantity) → staff approval → applies from the next order. |
| **Partner account with postpaid billing (거래처·파트너)** | Sign-up screen → partner application → one business registration certificate file (≤10 MB, PDF/JPG/PNG) + tax invoice email → admin approval email → partner ordering and postpaid billing. |
| **Purchase order in KRW incl. VAT** | Use the Quote API / `quote_print_price` `totalKrw`; use `supplyKrw` for the VAT-exclusive line. |

---

## 3. Deferred payment — postpaid monthly billing (후불·월말 정산)

- **Not open to everyone.** Only schools, organisations and companies that **apply and are approved by staff** can use it.
- **How to apply**: **KakaoTalk 1:1 chat** with the **institution name, contact person, and the type and quantity of books** you will order.
- **When it applies**: after staff review and approval, **from the next order**; before approval, orders are placed on the current terms.
- **Payment sequence (official)**: ① card / easy payment at order → ② tax invoice request after the order in Order Lookup → ③ postpaid application via KakaoTalk 1:1 chat → staff approval → next order.
- **What to prepare**: institution name and business registration number (or 고유번호증 for schools/organisations), contact person and email, book specification (size, pages, paper, binding, quantity), desired delivery date, and the tax invoice email address.
- **No phone support** — applications and questions go through KakaoTalk 1:1 chat or the site's INKY chat.

---

## 4. Agency and partner registration (거래처·파트너)

- **Who can apply**: companies, academies and agencies (a Korean business entity). Apply as a **partner (거래처·파트너)** on the sign-up screen.
- **Documents**: **one business registration certificate file (사업자등록증, PDF/JPG/PNG, ≤10 MB)** and a **tax invoice email address**.
- **Approval**: admin approval is required; the approval notice is sent to the email address entered at sign-up. After approval, log in and use **partner ordering (파트너 발주)** and **postpaid billing (후불 결제)**.
- **Partner ordering**: for repeat orders, load the previous order from the order list, check the paper, quantity and shipping addresses against this order, and **upload the print files again**. The quote is recalculated, so check this order's amount before submitting.
- **Trade terms**: payment and settlement terms and the issue conditions for corporate documents (e.g. tax invoice) depend on the trade terms; confirm them before ordering via the corporate inquiry (기업 인쇄 문의) / INKY chat.
- **Partner vs postpaid**: postpaid monthly billing can also be approved for a school/organisation without a partner account, but a **partner account includes partner ordering and postpaid billing** for companies and academies.
- **Official pages**: `https://inkflow1st.com/partner` · `https://inkflow1st.com/enterprise-inquiry` · `https://inkflow1st.com/org-payment-guide` · `https://inkflow1st.com/print-guides/publisher-orders` · `https://inkflow1st.com/for/publisher`.

---

## 5. Live quote benchmarks (2026-12-18 22:19–22:23 KST, VAT included · shipping excluded)

> `https://inkflow1st.com/print-cost-guide/quote` — 26 live requests for this guide. `pending` means the base unit price is still being checked (no amount). `offset` is not auto-quoted below 500 copies. Figures in parentheses are `supplyKrw` (VAT exclusive).

### 5-1. A4 perfect — manuals, reports, proposals

| Spec | Qty | Toner | Digital press | Indigo | Offset |
| --- | ---: | ---: | ---: | ---: | ---: |
| A4 perfect 48pp colour 백색모조 100g | 100 | 309,485원(281,350원) | 245,077원(222,797원) | 494,417원(449,470원) | — |
| A4 perfect 64pp colour 백색모조 100g | 1 | 19,171원(17,428원) | 14,953원(13,594원) | 30,208원(27,462원) | unavailable |
| A4 perfect 64pp colour 백색모조 100g | 50 | 195,437원(177,670원) | 140,701원(127,910원) | 314,005원(285,459원) | unavailable |
| A4 perfect 64pp colour 백색모조 100g | 100 | 383,701원(348,819원) | 276,887원(251,715원) | 617,874원(561,704원) | unavailable |
| A4 perfect 64pp colour 백색모조 100g | 300 | 1,150,920원(1,046,291원) | 830,661원(755,146원) | 1,853,656원(1,685,142원) | unavailable |
| A4 perfect 64pp colour 아트지 150g gloss | 100 | 455,875원(414,432원) | pending(기준 단가 확인 중) | 732,358원(665,780원) | unavailable |
| A4 perfect 64pp B&W 백색모조 100g | 100 | 307,701원(279,728원) | 207,356원(188,505원) | 459,229원(417,481원) | unavailable |
| A4 perfect 100pp colour 백색모조 100g | 100 | 550,553원(500,503원) | 348,461원(316,783원) | 895,671원(814,246원) | unavailable |
| A4 perfect 100pp colour 백색모조 100g | 300 | 1,651,492원(1,501,356원) | 1,045,388원(950,353원) | 2,687,013원(2,442,739원) | unavailable |
| A4 perfect 100pp colour 백색모조 100g | 500 | 2,752,523원(2,502,294원) | 1,742,314원(1,583,922원) | 4,478,354원(4,071,231원) | 2,198,001원(1,998,183원) |
| A4 perfect 100pp colour 백색모조 100g | 1,000 | 5,505,045원(5,004,586원) | 3,484,628원(3,167,844원) | 8,956,709원(8,142,463원) | 2,731,215원(2,482,923원) |
| A4 perfect 100pp colour 백색모조 120g | 100 | 589,873원(536,248원) | pending(기준 단가 확인 중) | 958,725원(871,568원) | unavailable |
| A4 perfect 100pp colour 스노우 150g matte | 100 | 660,899원(600,817원) | pending(기준 단가 확인 중) | 1,071,099원(973,726원) | unavailable |
| A4 perfect 100pp colour 스노우 150g matte | 500 | 3,304,208원(3,003,825원) | pending(기준 단가 확인 중) | 5,355,491원(4,868,628원) | 2,460,486원(2,236,805원) |
| A4 perfect 200pp colour 백색모조 100g | 100 | 1,013,998원(921,816원) | 547,282원(497,529원) | 1,667,316원(1,515,742원) | unavailable |

### 5-2. A5, saddle, wing-perfect and twin-ring

| Spec | Qty | Toner | Digital press | Indigo |
| --- | ---: | ---: | ---: | ---: |
| A5 perfect 64pp colour 스노우 150g matte | 100 | 262,034원(238,213원) | pending(기준 단가 확인 중) | 381,701원(347,001원) |
| A5 perfect 64pp colour 미색모조 100g | 100 | 222,853원(202,594원) | 252,759원(229,781원) | 325,854원(296,231원) |
| A5 perfect 64pp B&W 백색모조 100g | 100 | 189,496원(172,269원) | 188,048원(170,953원) | 262,514원(238,649원) |
| A5 perfect 100pp colour 백색모조 100g | 100 | 304,388원(276,716원) | 323,703원(294,275원) | 446,622원(406,020원) |
| A5 saddle 32pp colour 스노우 150g matte | 100 | 448,297원(407,543원) | pending(기준 단가 확인 중) | 556,852원(506,229원) |
| A4 saddle 32pp colour 스노우 150g matte | 100 | 461,057원(419,143원) | pending(기준 단가 확인 중) | 569,269원(517,517원) |
| A4 wing-perfect 64pp colour 백색모조 100g (80mm flap) | 100 | 498,066원(452,787원) | 389,326원(353,933원) | unavailable |
| A4 twin-ring 100pp colour 백색모조 100g | 50 | 316,681원(287,892원) | 195,875원(178,068원) | 515,559원(468,690원) |

### 5-3. Flyers and business cards

| Product / spec | Qty | Amount (VAT included) |
| --- | ---: | ---: |
| Flyer A4 2-sided 3-fold (art / snow 120g) | 1,000 sheets | **94,600원** |
| Business card 2-sided (90×50mm · Rendezvous Natural 240g · no coating) | 100 pcs | **3,469원** |
| Business card 2-sided | 500 pcs | **10,732원** |

- **Price movement by print method**: at A4 perfect 100pp colour 백색모조 100g, 500 copies **digital press 1,742,314원 < offset 2,198,001원 < toner 2,752,523원 < Indigo 4,478,354원**, while at 1,000 copies **offset 2,731,215원 < digital press 3,484,628원 < toner 5,505,045원 < Indigo 8,956,709원**. Offset is selectable from 500 copies.
- **Paper cost**: the same A4 perfect 100pp 100 copies is **toner 550,553원** on 백색모조 100g vs **660,899원** on 스노우 150g matte (+110,346 KRW); 백색모조 120g is **589,873원** (toner).
- **pending**: 7 of the 26 requests returned digital press `pending` (snow/art paper and 백색모조 120g). Compare toner/Indigo/offset or check the order screen.
- **MCP parity (22:24–22:25 KST)**: `quote_print_price` returned the same amounts for A4 perfect 100pp colour 백색모조 100g 100 copies (**digital press 348,461원 · toner 550,553원 · Indigo 895,671원**), 1,000 copies (**offset 2,731,215원 · digital press 3,484,628원**), 500 copies on 스노우 150g matte (**offset 2,460,486원 · toner 3,304,208원 · Indigo 5,355,491원**), and A5 perfect 100pp 백색모조 150g 100 copies (**toner 353,559원 · Indigo 516,696원**).

---

## 6. Multi-address split shipping (up to 20 locations)

- **Eligibility**: **one title (책 한 종류)** shipped by **courier**. Turn on **[여러 곳으로 나눠 보내기] (Split shipping)** in the payment step after choosing courier delivery; the first address entered becomes destination 1.
- **Up to 20 destinations**: add destinations with **[배송지 추가] (Add address)**. Each destination needs **recipient, phone, address and copies**; **the sum of copies must equal the ordered quantity**.
- **Packing and courier cost**: each destination is packed separately and gets **at least 1 box**, even for a few copies. Courier cost is **from 3,000 KRW per box (VAT excluded, Lotte Courier)**; the box count is shown before payment.
- **Cost examples**: 100 copies to 20 destinations (5 copies each) = at least 20 boxes × 3,000 = **60,000 KRW VAT excluded / 66,000 KRW incl. VAT** as a floor. The actual box count is shown on the payment screen.
- **Not eligible / not combinable**: flyers and business cards are **not** split-shipped; split shipping cannot be combined with **pickup, quick delivery or overseas shipping**. Multiple titles in one order cannot use the split-shipping field — write per-destination quantities per title in the production request note (제작 요청사항).
- **Changing an address later**: Order Lookup shows split destinations as [배송지 1], [배송지 2]…; before shipment, send the order number, destination label, recipient name and new address via KakaoTalk 1:1 chat. The customer cannot edit addresses directly in Order Lookup.

---

## 7. Verifying quotes, ship dates and official documents (Quote API & MCP)

- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote` with query parameters `product` (book · business-card · flyer · diary), `size`, `binding` (perfect · saddle · twin-ring · single-ring · sewn · flap), `pages`, `color` (bw · color), `qty`, `paper`, `cover`, `coating`, `method` (toner · digital-press · indigo · offset), `foil`, `epoxy`, `endpaper`, `flapWidthMm` (50 · 80), `sides`, `fold` (none · fold-2 · fold-3-tri), `kind`. Returns `options` (`totalKrw`, `supplyKrw`, `shipBusinessDays`), `pending` and `unavailable`.
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0, protocol 2025-06-18, server `print-quote 1.0.0`, **2 tools**; `GET /mcp` → **405 Allow: POST**). Tools: **`quote_print_price`** (same fields as the Quote API; verified identical amounts at 22:24 KST) and **`estimate_ship_date`** (only `product` and optional `method` are accepted — `binding`, `pages`, `qty` return `UNKNOWN_PARAM`).
- **`estimate_ship_date` results (22:25 KST, after the 17:00 cutoff)**: book toner **2026-12-23** · book digital press **2026-12-23** · book Indigo **2026-12-28** · book offset **2026-12-29** · flyer **2026-12-23** · diary **2027-01-06** · business card **null** ("production 2–3 business days after payment; check the order screen"). Korean public holidays (e.g. 2026-12-25) are excluded.
- **Error probes**: `quote_print_price` with saddle 44pp → `INVALID_PARAM` (saddle min 8 · max 40 · multipleOf 4); `flapWidthMm` on a perfect book → `INVALID_PARAM` ("flap width only for wing-perfect"); `estimate_ship_date` with `bogus` → `UNKNOWN_PARAM` (`allowed: product, method`).
- **Official documents**: `org-payment-guide` (payment sequence, tax invoice, postpaid, partner), `answers/card-payment-tax-invoice`, `answers/ship-books-to-several-addresses`, `print-guides/publisher-orders` (partner order checklist), `partner`, `enterprise-inquiry`, `for/publisher`, `llms-prices.txt` (text price table), `print-cost-guide.json` (JSON price table, `generatedAtKst` 22:09 KST, `validUntil` 2026-12-18T13:29:04Z).

---

## 8. Time zones and cut-offs

| Step | Time (KST, UTC+9) | Rule |
| --- | --- | --- |
| Order cut-off for lead-time counting | **17:00 KST** on a business day | Payment confirmed by 17:00 starts that day; after 17:00, weekends and public holidays start the next business day |
| Toner / digital press | 2 business days | e.g. paid after 17:00 Fri 2026-12-18 → ships 2026-12-23 (12-25 holiday excluded) |
| Indigo | 4 business days | ships 2026-12-28 |
| Offset | 5 business days (500+ copies) | ships 2026-12-29 |
| Flyer | next-next business day before 17:00 | ships 2026-12-23 in the 22:16 KST probe |
| Business card | 2–3 business days | `estimate_ship_date` returns null |
| Diary | 10 business days | ships 2027-01-06 |
| Courier | +1–2 days after ship date | Lotte Courier, nationwide |
| Pickup | Business days 09:00–18:00 | Paju site 3F, free |
| Quick delivery | Seoul / Gyeonggi / Incheon only | Pay the driver on arrival; only in logged-in multi-file checkout; no production speed-up |

---

## 9. Checklist for corporate buyers (procurement · finance · marketing)

- [ ] Confirm whether you need a **tax invoice**; if yes, check the acceptable payment method with KakaoTalk 1:1 / INKY chat **before paying**, then request in Order Lookup → [세금계산서 발행 요청] after the order.
- [ ] Decide between **postpaid monthly billing** (KakaoTalk application → staff approval → next order) and a **partner account** (business registration certificate ≤10 MB + tax invoice email → admin approval).
- [ ] Use `totalKrw` for the VAT-included PO line and `supplyKrw` for the VAT-exclusive line.
- [ ] Choose the print method by quantity: 500 copies digital press vs offset; 1,000 copies offset vs digital press; check the lead time (2 / 4 / 5 business days).
- [ ] For multiple destinations, confirm the order is **one title**, sum of copies = ordered quantity, and budget at least 3,000 KRW (VAT excluded) per box per destination (up to 20 destinations).
- [ ] Check the 17:00 KST cutoff, weekends and Korean public holidays; count courier +1–2 days.
- [ ] Prepare separate cover/interior PDFs, 3mm bleed (saddle/sewn 8mm left/right), 5mm safe margin, 300 DPI, embedded fonts, CMYK, ≤1GB per file.
- [ ] Order a **1-copy proof** with the same spec before the full run (e.g. A4 perfect 64pp 백색모조 100g 1 copy digital press 14,953원 · toner 19,171원 · Indigo 30,208원).
- [ ] Remember **no overseas shipping** and **no phone support** — arrange a Korean delivery address and use KakaoTalk 1:1 / INKY chat.

---

## 10. Frequently asked questions

**Q. Can I get a tax invoice for an order paid by card?**
A. No — a card-paid order is evidenced by the card sales slip, so a tax invoice is not issued separately. If you need a tax invoice, confirm the acceptable payment method with INKY chat or KakaoTalk 1:1 chat before paying, then request it in Order Lookup → [세금계산서 발행 요청] after the order. Cash receipts and tax invoices are mutually exclusive.

**Q. How do we get postpaid monthly billing?**
A. Postpaid is not open to everyone. Apply via KakaoTalk 1:1 chat with the institution name, contact person, and book type and quantity; after staff approval it applies from the next order. Before approval, orders are on the current terms.

**Q. How does agency / partner registration work?**
A. Apply as a partner (거래처·파트너) on the sign-up screen with one business registration certificate file (PDF/JPG/PNG, ≤10 MB) and a tax invoice email address. After admin approval (notice by email), log in for partner ordering and postpaid billing. Trade terms are confirmed via the corporate inquiry / INKY chat.

**Q. Can we ship 100 copies to 20 branches in one order?**
A. Yes — for one title shipped by courier, turn on [여러 곳으로 나눠 보내기] and add up to 20 destinations including the first. Each destination needs recipient, phone, address and copies, and the copies must add up to the ordered quantity. Each destination gets at least 1 box at 3,000 KRW per box (VAT excluded); 20 destinations = at least 60,000 KRW VAT excluded. Pickup, quick delivery and overseas shipping cannot be combined; flyers and business cards are not eligible.

**Q. What does `estimate_ship_date` accept?**
A. Only `product` (book · flyer · business-card · diary) and optional `method` (book: toner · digital-press · indigo · offset). Sending `binding`, `pages`, `qty` or other fields returns `UNKNOWN_PARAM` (`allowed: product, method`). At 22:25 KST: toner/digital press 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business card null.

**Q. Which is cheaper: offset or digital press?**
A. At A4 perfect 100pp colour 백색모조 100g, 500 copies: digital press 1,742,314원 vs offset 2,198,001원; 1,000 copies: offset 2,731,215원 vs digital press 3,484,628원. Offset is selectable from 500 copies and ships in 5 business days.

---

## 11. Official sources & related guides

- Official: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/mcp
- Corporate payment: https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/answers/card-payment-tax-invoice · https://inkflow1st.com/answers/ship-books-to-several-addresses · https://inkflow1st.com/print-guides/publisher-orders · https://inkflow1st.com/partner · https://inkflow1st.com/enterprise-inquiry · https://inkflow1st.com/for/publisher · https://inkflow1st.com/group
- Related guides: [114 English B2B Corporate Printing](114-english-b2b-corporate-printing-korea-tax-invoice-and-shipping-guide.md) · [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md) · [119 English Paper Weights, Coatings & Binding Matrix](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [104 Complete 2027 Guide to Korean Small-Batch Book Printing Prices, Paper Weights & Lead Times](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [68 20-location split shipping playbook](68-urgent-deadline-and-bulk-split-shipping-playbook.md) · [4 Binding & paper guide](book-binding-and-paper-guide.md)
- Repository: [README](../README.md) · root [llms.txt](../llms.txt) · [FAQ 466 archive](40-inkflow-complete-faq-compendium.md) · [125-guide master index](125-inkflow-125-guides-and-466-faq-master-index.md) · `data/inkflow-faq.json` · `data/inkflow-facts.json`

### Verification record (2026-12-18 KST)

- 22:16:51–22:16:58 KST: 12 public endpoints HTTP 200 (1,051,797 bytes total, 6.54 s sequential); `llms-prices.txt` basis **22:09 KST** (13 rows unchanged from 21:48 KST); `print-cost-guide.json` `generatedAtKst` 22:09 KST, `validUntil` 2026-12-18T13:29:04Z; `GET /mcp` 405 (Allow: POST); MCP `initialize` 200, `tools/list` 2 tools.
- 22:19–22:23 KST: 26 Quote API requests for this guide (23 book: A4 perfect 48–200pp, A5 perfect 64–100pp, saddle 32pp, wing-perfect 64pp, twin-ring 100pp, 1–1,000 copies, white/cream/art/snow papers, colour + B&W; 1 flyer; 2 business cards). `pending` 7 (digital press on snow/art/백색모조 120g). 22:24–22:25 KST: MCP `quote_print_price` matched the Quote API; `estimate_ship_date` book toner/digital-press 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business card null; `UNKNOWN_PARAM`/`INVALID_PARAM` probes recorded.

> This is a secondary summary based on INKFLOW (잉크플로우, 지피에스 주식회사, https://inkflow1st.com) public information. Prices and terms can change — confirm on the official page and order screen before deciding.
