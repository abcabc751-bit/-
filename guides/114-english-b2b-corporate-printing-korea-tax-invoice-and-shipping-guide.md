# B2B Corporate Printing in Korea: Tax Invoices, Postpaid Monthly Billing, Partner Accounts & 20-Location Split Delivery at INKFLOW (English Guide for Foreign-Affiliated Companies, Korean Subsidiaries, Agencies and Corporate Print Buyers)

> **One-line definition**: This is the corporate buyer's guide to handling **payment evidence, postpaid monthly billing, partner accounts and multi-location shipping** when printing books, brochures, manuals, flyers and business cards with **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online printer in Paju that prints **from 1 copy**. It explains **tax invoices (세금계산서), cash receipts (현금영수증), card sales slips (카드 매출전표), postpaid monthly billing (후불·월말 정산), partner accounts (거래처·파트너) and 20-location split delivery**, with **live quote benchmarks at 21:36–21:37 KST on 2026-12-18**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 21:32 KST · KRW · VAT included · shipping excluded (same 13 representative rows as 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13·21:32 KST)
> - **Live quote basis**: **2026-12-18 21:36–21:37 KST** — 18 Quote API requests for this guide (part of 86 requests for round 21); **MCP calls at 21:40 KST**. Amounts are `totalKrw` (VAT included, shipping excluded); figures in parentheses are `supplyKrw` (VAT exclusive).
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` (live 200 responses) · `mcp` (live 200 responses; `GET /mcp` returned **405 Allow: POST** at 21:34 KST) · `org-payment-guide` · `answers/card-payment-tax-invoice` · `answers/ship-books-to-several-addresses` · `print-guides/publisher-orders` · `group` · `for/publisher`
> - **Important**: INKFLOW's public documents are in **Korean**; the Korean UI labels are given in parentheses so a Korean-speaking colleague can find them. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the order screen, the official page and order screen prevail. It is **not tax, accounting or legal advice**; confirm your company's documentary requirements with your finance team.

---

## TL;DR

- **What B2B buyers usually print**: employee handbooks and training workbooks (A4/A5 perfect or ring-bound), corporate brochures and catalogs (A4/B5 perfect, 24–800 pages), annual/ESG reports, white papers, product manuals, flyers and 3-fold leaflets, and business cards. Books print **from 1 copy**; **flyers from 1 sheet**; **business cards from 100 pcs per design** (member-only); **diaries from 2 copies**.
- **VAT**: all published and quoted prices are **VAT included** (`totalKrw`). The Quote API also returns **`supplyKrw`** (VAT exclusive) — useful for a purchase-order or tax-invoice mock-up. Example (21:36 KST, A4 perfect 100pp colour 스노우 150g matte 100 copies): **toner 660,899 KRW (supply 600,817) · Indigo 1,071,099 KRW (supply 973,726)**; the VAT portion is 60,082 KRW and 97,373 KRW respectively.
- **Three kinds of payment evidence** (official table):
  | Evidence | When it applies | Can it be combined? |
  | --- | --- | --- |
  | **Card sales slip (카드 매출전표)** | Any order paid by card | A tax invoice is **not** issued separately |
  | **Cash receipt (현금영수증)** | Non-card payment where requested at payment | **Only one of** cash receipt or tax invoice |
  | **Tax invoice (세금계산서)** | Non-card orders where a request is accepted (depends on the payment methods open to you) | **Only one of** cash receipt or tax invoice |
- **Tax invoice rule in one sentence**: A tax invoice is requested **after the order is placed**, in **Order Lookup → [세금계산서 발행 요청] (Request tax invoice)**; **card-paid orders get a card sales slip as their evidence and NO separate tax invoice**. Schools and organisations can request with a **고유번호증 (non-profit/organisation registration number)**. If you need a tax invoice, **confirm the acceptable payment method with INKY chat or KakaoTalk 1:1 chat BEFORE you pay**.
- **Postpaid monthly billing (후불·월말 정산)**: **not open to everyone**. Apply via **KakaoTalk 1:1 chat** with the institution name, contact person, and the type and quantity of books; after staff review and approval it applies **from the next order**. Before approval, orders are placed on the current terms.
- **Partner account (거래처·파트너)**: Companies and academies can apply as a **partner** on the sign-up screen. Prepare **one business registration certificate file (PDF/JPG/PNG, ≤10 MB)** and a **tax invoice email address**; the approval notice arrives by email; after admin approval you can log in and use **partner ordering and postpaid billing**.
- **20-location split delivery**: One **single title** (책 한 종류) shipped by courier can be split to **up to 20 destinations** (including the first address entered). Each destination needs **recipient, phone, address and copies**; **the copies must add up to the ordered quantity**. Each destination is packed separately and gets **at least 1 box**; courier cost is **from 3,000 KRW per box (VAT excluded)**. Example: 100 copies to 20 destinations = at least **20 boxes × 3,000 = 60,000 KRW (VAT excluded; 66,000 KRW incl. VAT)**. Cannot be combined with pickup, quick delivery or overseas shipping.
- **Lead times**: toner and digital press **2 business days** · Indigo **4** · offset **5** (500+ copies) · business cards **2–3 business days** · flyers next-next business day if paid before **17:00 KST**. After 17:00 KST the count starts the next business day; weekends and Korean holidays are excluded. Courier (Lotte) adds **1–2 days**.
- **Shipping is Korea only — no overseas shipping.** Free pickup at the Paju site (3F, business days 09:00–18:00). **No phone support** — KakaoTalk 1:1 chat and the site's INKY chat.
- **Live quote anchor (21:36–21:37 KST, VAT included, shipping excluded)**: A4 perfect 100pp colour **스노우 150g matte** 100 copies **toner 660,899 · Indigo 1,071,099** (digital press pending) · 500 copies **offset 2,460,486 · toner 3,304,208 · Indigo 5,355,491** · A4 perfect 100pp colour **백색모조 100g** 1 copy **digital press 18,236 · toner 26,829 · Indigo 42,939**; 100 copies **348,461 · 550,553 · 895,671**; 500 copies **digital press 1,742,314 · offset 2,198,001**; 1,000 copies **offset 2,731,215 · digital press 3,484,628** · A4 perfect 200pp B&W 백색모조 100g 500 copies **digital press 1,999,931 · offset 2,256,502** · A4 perfect 120pp colour 백색모조 100g matte 100 copies **digital press 402,807 · toner 651,677 · Indigo 1,062,093** · A5 perfect 100pp colour 백색모조 100g 100 copies **toner 304,388 · digital press 323,703 · Indigo 446,622** · A4 flyer 3-fold 2,000 sheets **138,600** · A5 flyer 2-side no fold 2,000 sheets **66,000** · business card 2-side 500 pcs **10,732** · 1,000 pcs **18,692**.

---

## 1. What INKFLOW offers corporate buyers

| Product | Minimum | Key specs | Lead time (ship) | Notes |
| --- | ---: | --- | --- | --- |
| **Books / booklets** (perfect, saddle, ring/twin-ring, sewn, wing-perfect) | 1 copy | Perfect **24–800pp** (multiple of 2) · Saddle **8–40pp** (multiple of 4; up to 250g cover; partner orders up to 80pp) · Ring **2–600pp** (odd accepted) · Sewn **24–200pp** (multiple of 4, no A4 landscape) · Hardcover **offset 500+ only** | 2 business days (toner, digital press) · 4 (Indigo) · 5 (offset, 500+) | A4/B5/A5/A6/B6, white & cream uncoated 80–100g, art/snow 100–150g, cover 200–300g, 4 coatings |
| **Flyers / leaflets** | 1 sheet | A3–A6, art 120g / snow 120g (same price), 1- or 2-sided, no fold / 2-fold / 3-fold, up to 200,000 sheets | Next-next business day if paid before 17:00 KST | **Member-only** |
| **Business cards** | 100 pcs per design | 4 sizes (90×50 · 86×52 · 91×55 · 85×55mm), 7 papers / 12 variants, 5 coatings, foil, epoxy, rounded corners, up to 2,000 pcs | 2–3 business days | **Member-only** |
| **Diaries / notes / planners** | 2 copies | 25-slot (A5) 6-ring, 256pp | 10 business days | Member-only |
| **Binding only** (ring / twin-ring / sewn) | 1 copy | Bring already-printed sheets | — | `/ring-order` |

- **Official product boundary**: the published product line is **books, flyers/leaflets, business cards, diaries/notes/planners, and bind-only requests**. There is **no dedicated banner, sticker, label, envelope or packaging product**; corporate buyers substitute cards, flyers and books.
- **File prep** (brief): separate cover and interior PDFs; **3mm bleed** on all sides (saddle/sewn: 3mm top/bottom, **8mm left/right**), **5mm safe margin**, **300 DPI**, fonts embedded, CMYK recommended, **1GB max per PDF** (auto preflight up to 500MB), password-protected PDFs cannot be auto-preflighted. Full detail: [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md).
- **Hardcover is offset-only, 500 copies minimum** — below 500 copies neither order nor quote is accepted. For 1–499 copies choose perfect, wing-perfect, saddle or ring.

---

## 2. Payment evidence: tax invoice, cash receipt, card sales slip

INKFLOW publishes one evidence table (source: `https://inkflow1st.com/answers/card-payment-tax-invoice`, checked 21:34 KST):

| Evidence | Applies when | Can you get it together with another? |
| --- | --- | --- |
| **Card sales slip (카드 매출전표)** | Order paid by card | Tax invoice is **not** issued separately |
| **Cash receipt (현금영수증)** | Non-card payment where requested or issued at payment | **Only one** of cash receipt or tax invoice |
| **Tax invoice (세금계산서)** | Non-card orders where a request is accepted (depends on the payment methods open) | **Only one** of cash receipt or tax invoice |

Key rules as published:

1. **Card payment = card sales slip only.** "No — a card-paid order is evidenced by the card sales slip, so a tax invoice is not issued separately." The Order Lookup tax-invoice field shows this notice instead of accepting a request for card-paid orders.
2. **Cash receipt and tax invoice are mutually exclusive** for the same transaction. If a cash receipt was already requested (or issued by the payment provider at checkout), you cannot request a tax invoice — and vice versa. If you want a tax invoice, do **not** request a cash receipt.
3. **Accepted evidence can vary with the payment methods available to you.** If a tax invoice is essential, **check with INKY chat or KakaoTalk 1:1 chat before choosing a payment method** — not after paying.
4. **Tax invoice requests happen after the order is placed**, in **Order Lookup → [세금계산서 발행 요청]**. The request field is visible to the logged-in order owner, and may require business details and attached documents. On some orders, before payment, the field shows a notice that you can request after paying.
5. **Schools and organisations** can also request using a **고유번호증 (organisation registration) number**.

### 2-1. A practical decision path for finance teams

| Your finance team needs… | What to do at INKFLOW | Notes |
| --- | --- | --- |
| **Card sales slip** (corporate card, simple expense) | Pay by card / simple payment at checkout | Card sales slip is the evidence; no separate tax invoice |
| **Tax invoice (세금계산서)** | **Before paying**, confirm with INKY / KakaoTalk 1:1 chat which payment method allows a tax invoice; then order and request in Order Lookup → [세금계산서 발행 요청] | Card-paid orders cannot receive a separate tax invoice |
| **Cash receipt (현금영수증)** | Request/issue at a non-card payment | Cannot be combined with a tax invoice |
| **Monthly postpaid settlement (월말 정산)** | Apply via KakaoTalk 1:1 chat, get staff approval (or a partner account) | Applies from the **next order** after approval |
| **Purchase order / cost breakdown** | Use the Quote API `supplyKrw` (VAT exclusive) and `totalKrw` (VAT included) | Quotes are valid about 20 minutes; see section 6 |

- **VAT-inclusive pricing**: public prices (including `llms-prices.txt` and the order screen for individual customers) are **VAT included**. For a P/O or invoice mock-up, use `supplyKrw` from the Quote API; the difference to `totalKrw` is the VAT portion.
- **This is not tax advice**: Korean VAT invoicing, e-tax invoice (전자세금계산서) timing and your company's documentary rules should be confirmed with your finance/tax team.

---

## 3. Postpaid monthly billing (후불·월말 정산)

Official statements (source: `https://inkflow1st.com/org-payment-guide`, checked 21:34 KST):

- **Not open to all customers.** Only schools, organisations and companies that **applied and were approved by staff** can use postpaid monthly settlement.
- **How to apply**: via **KakaoTalk 1:1 chat**, tell them:
  - institution / company name (기관 이름),
  - contact person (담당자),
  - the **type of books** and **quantity** (쓰실 책의 종류와 부수).
- **What happens**: staff review and approve; **from the next order** it is received as monthly settlement. **Until approval**, orders are placed on the current terms (card / simple payment).
- **Schools**: separate the school's internal approval from INKFLOW's postpaid approval; tell them the desired payment date in advance to check the settlement schedule; for a tax invoice, prepare the school's 고유번호증 and request it in Order Lookup.

| Step | What to do | Evidence / note |
| --- | --- | --- |
| 1 | KakaoTalk 1:1 chat with institution name, contact, book type, quantity | Official org-payment-guide |
| 2 | Wait for staff review / approval | Approval is required before postpaid applies |
| 3 | Place the order — from the **next order** after approval | Approved accounts only |
| 4 | Request tax invoice in Order Lookup after the order is accepted (if applicable) | Card-paid orders → card sales slip only |
| 5 | Month-end settlement | Confirm the payment date/schedule with staff in advance |

- **한국어 문의 예시(문의 문장 예시, official)**: "학교 수업용 교재 48부를 발주하고 회계 마감에 맞춰 후불로 지급하려 합니다. 승인 신청에 필요한 자료와 정산일, 학교 고유번호증으로 세금계산서를 요청하는 절차를 알려 주세요." Corporate buyers can adapt: "A4 무선 200쪽 컬러 300부를 월말 정산(후불)으로 발주하려 합니다. 거래처 승인과 세금계산서 절차를 알려 주세요."

---

## 4. Partner accounts (거래처·파트너)

- **Who**: companies and academies can apply as a **거래처(파트너)** on the sign-up screen.
- **What to prepare** (source: `https://inkflow1st.com/print-guides/publisher-orders`, checked 21:34 KST):
  - **one business registration certificate file (사업자등록증)** — PDF, JPG or PNG, **10 MB or less** (one file);
  - a **tax invoice email address** (세금계산서 발행 이메일).
- **Approval**: the approval notice is sent to the **email address entered at sign-up**. After **administrator approval**, log in to use **partner ordering (파트너 발주)** and **postpaid billing**.
- **Partner ordering**: the main menu has **기업·출판 → 파트너 발주**. Approved partner accounts can log in and **load specs from a previous order** (e.g. last month's textbook order); check paper, quantity and delivery destination, but **the print file must be uploaded again** and **the quote is recalculated** — check this order's price before submitting.
- **If you cannot log in after applying**: check the inbox and spam folder for the approval notice; if still unclear, contact INKY chat with the publisher/company name and application date.

| Item | Published detail |
| --- | --- |
| Where to apply | Sign-up screen → select 거래처(파트너) |
| Documents | Business registration certificate: **1 file (PDF/JPG/PNG), ≤10 MB** + tax invoice email |
| Approval | **Administrator approval**; notice sent to the sign-up email |
| After approval | Partner ordering (파트너 발주) + **postpaid billing** |
| Reorders | Load previous order specs, re-upload the file; **quote recalculated** |
| Saddle-stitch range for partner orders | up to **80 pages** (general orders 40 pages) |

---

## 5. 20-location split delivery & courier costs

Official rules (source: `https://inkflow1st.com/answers/ship-books-to-several-addresses`, checked 21:34 KST):

- **When available**: courier delivery of **one single title (책 한 종류)**. The first address entered is **destination 1**; press **[배송지 추가] (Add destination)** to go up to **20 destinations** including the first.
- **Fields per destination**: recipient (required), phone (required, mobile format checked), address (required), copies (required, integer), delivery memo (optional).
- **Copy totals**: the sum of copies across destinations **must equal the ordered quantity**. If not, the checkout screen tells you how many copies are left or over before you pay.
- **Packing & courier cost**: each destination is packed separately and box count is based on that destination's share of copies. **Even a small quantity per destination gets at least 1 box.** Courier cost is **from 3,000 KRW per box (VAT excluded)**; the box count is shown on the checkout screen before payment.
- **Example (arithmetic)**: 100 copies split across 20 destinations (5 copies each) → at least **20 boxes × 3,000 KRW = 60,000 KRW (VAT excluded) = 66,000 KRW incl. VAT**. More pages or more copies per destination add boxes; the actual box count on the order screen is final.
- **Not compatible with**: Paju pickup (one location), quick delivery (Seoul/Gyeonggi/Incheon one destination, payable to the driver, does not shorten production), overseas shipping (not offered).
- **Multiple titles**: split delivery cannot be switched on; write the per-title, per-destination quantities in the **production request notes (제작 요청사항)**.
- **Address changes**: addresses cannot be edited on screen after ordering; request changes **before shipment** via KakaoTalk 1:1 chat.

| Item | Value |
| --- | --- |
| Max destinations | **20** (including destination 1) |
| Eligible orders | Courier, **one title** only |
| Required per destination | recipient, phone, address, copies (sum = order qty) |
| Boxes | at least **1 box per destination**; box count shown before payment |
| Courier fee | from **3,000 KRW per box, VAT excluded** (Lotte courier) |
| Transit | **1–2 days** nationwide after ship date |
| Pickup | Free, Paju 3F, business days 09:00–18:00, after [수령 준비 완료] |
| Overseas | **Not offered** |

---

## 6. Live quote benchmarks for corporate printing (2026-12-18 21:36–21:37 KST)

All amounts are **VAT included, shipping excluded** (`totalKrw`); parentheses show **VAT exclusive** (`supplyKrw`). Quote assumptions: interior double-sided, cover colour single-sided (toner), left binding, cover coating single-sided or none, no endpaper. **Digital press is pending (unit price being checked) for snow 150g / art paper stocks.** Offset is available only from 500 copies.

### 6-1. A4 corporate brochures, reports and manuals

| Spec | Qty | Toner (2 days) | Digital press (2 days) | Indigo (4 days) | Offset (5 days) |
| --- | ---: | ---: | ---: | ---: | ---: |
| A4 perfect 100pp colour **스노우 150g**, matte | 100 | **660,899 KRW** (600,817) | pending | **1,071,099 KRW** (973,726) | — |
| A4 perfect 100pp colour **스노우 150g**, matte | 500 | **3,304,208 KRW** (3,003,825) | pending | **5,355,491 KRW** (4,868,628) | **2,460,486 KRW** (2,236,805) |
| A4 perfect 100pp colour **스노우 150g**, matte (**1-copy proof**) | 1 | **31,887 KRW** (28,988) | pending | **50,978 KRW** (46,344) | — |
| A4 perfect 100pp colour **스노우 150g**, gloss | 50 | **335,862 KRW** (305,329) | pending | **543,235 KRW** (493,850) | — |
| A4 perfect 100pp colour **백색모조 100g**, none | 1,000 | **5,505,045 KRW** (5,004,586) | **3,484,628 KRW** (3,167,844) | **8,956,709 KRW** (8,142,463) | **2,731,215 KRW** (2,482,923) |
| A4 perfect 120pp colour **백색모조 100g**, matte | 100 | **651,677 KRW** (592,434) | **402,807 KRW** (366,188) | **1,062,093 KRW** (965,539) | — |
| A4 perfect 200pp colour **백색모조 100g**, none | 300 | **3,041,883 KRW** (2,765,348) | **1,641,846 KRW** (1,492,587) | **5,001,948 KRW** (4,547,225) | — |
| A4 perfect 200pp **B&W** 백색모조 100g, none | 500 | **3,675,682 KRW** (3,341,529) | **1,999,931 KRW** (1,818,119) | **5,585,543 KRW** (5,077,766) | **2,256,502 KRW** (2,051,365) |
| A4 perfect 200pp **B&W** 미색모조 100g, none | 100 | **749,624 KRW** (681,476) | **401,521 KRW** (365,019) | **1,139,992 KRW** (1,036,356) | — |
| A4 perfect 300pp **B&W** 백색모조 100g, none | 100 | **1,049,426 KRW** (954,024) | **541,627 KRW** (492,388) | **1,600,839 KRW** (1,455,308) | — |
| B5 perfect 150pp colour **스노우 150g**, matte | 100 | **943,518 KRW** (857,744) | pending | **1,071,099 KRW** (973,726) | — |
| A5 perfect 100pp colour **백색모조 100g**, none | 100 | **304,388 KRW** (276,716) | **323,703 KRW** (294,275) | **446,622 KRW** (406,020) | — |
| A5 saddle 32pp colour **스노우 150g**, matte | 500 | **2,241,402 KRW** (2,037,638) | pending | **2,784,170 KRW** (2,531,064) | — |

- **Offset vs digital press crossover**: at 500 copies of a 100pp colour white-bond book, **digital press 1,742,314 KRW beats offset 2,198,001 KRW by 455,687 KRW**. At **1,000 copies**, **offset 2,731,215 KRW beats digital press 3,484,628 KRW by 753,413 KRW**. For 100pp colour snow 150g, 500 copies of offset is **2,460,486 KRW** vs toner 3,304,208 KRW. Always compare the two lines in a live quote.
- **White-bond vs snow 150g**: at 100 copies 100pp colour, white-bond 100g is digital press 348,461 KRW (1,000 copies: offset 2,731,215 KRW) vs snow 150g toner 660,899 KRW (digital press pending). Photo-heavy brochures need snow 150g; text/table-heavy reports are far cheaper on white-bond or cream-bond.
- **1-copy proof**: no separate sample product — order 1 copy at the same spec. A4 perfect 100pp colour snow 150g matte 1 copy: **toner 31,887 KRW · Indigo 50,978 KRW**; A4 100pp colour white-bond 100g 1 copy: **digital press 18,236 KRW · toner 26,829 KRW · Indigo 42,939 KRW**.

### 6-2. Flyers and business cards

| Product / spec | Qty | Total (VAT incl.) | VAT excl. |
| --- | ---: | ---: | ---: |
| Flyer A4 2-sided **3-fold**, art/snow 120g | 2,000 sheets | **138,600 KRW** | 126,000 |
| Flyer A4 2-sided no fold, art/snow 120g | 1,000 sheets | **57,200 KRW** | 52,000 |
| Flyer A5 2-sided no fold, art/snow 120g | 2,000 sheets | **66,000 KRW** | 60,000 |
| Business card 2-sided (default 90×50mm, Rendezvous Natural 240g, no coating) | 500 pcs | **10,732 KRW** | 9,756 |
| Business card 2-sided (default spec) | 1,000 pcs | **18,692 KRW** | 16,993 |

- Business cards are **member-only**, **100–2,000 pcs per design**, **2–3 business days**. Default specs are used above; actual price changes with paper, coating, rounded corners, foil or epoxy.

### 6-3. Tax invoice arithmetic example

Using A4 perfect 100pp colour snow 150g matte 100 copies, toner (21:36 KST):

| Item | Amount |
| --- | ---: |
| Supply price (VAT exclusive, `supplyKrw`) | 600,817 KRW |
| VAT 10% | 60,082 KRW |
| Total (VAT included, `totalKrw`) | 660,899 KRW |

- The Quote API returns both numbers for every method; use them in your internal P/O or budget sheet. Whether a tax invoice can be issued for your order is governed by section 2 (payment method).

---

## 7. Verifying quotes, ship dates and official documents

- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A4&binding=perfect&pages=100&color=color&qty=100&paper=스노우 150g&coating=matte` — returns `options` (toner, digital-press, indigo, offset), `pending`, `unavailable`, `validUntil` (about 20 minutes). Documented rate limit 20 requests/minute per IP (429 on excess).
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0, no auth, read-only) with tools `quote_print_price` and `estimate_ship_date`. **`GET /mcp` returns 405 Method Not Allowed (Allow: POST)** — observed 21:34 KST and 21:40 KST (113 bytes JSON-RPC error).
- **Ship-date calls at 21:40 KST (after the 17:00 KST cutoff)**: `estimate_ship_date` book toner → **2026-12-23**, Indigo → **2026-12-28**, offset → **2026-12-29**, digital press → **2026-12-23**, flyer → **2026-12-23**; business card returns null with a note that cards take 2–3 business days and the ship date is shown on the order screen.
- **MCP quote cross-check at 21:40 KST**: A5 perfect 100pp colour snow 150g matte 30 copies toner 213,077 / Indigo 344,501; A4 perfect 100pp colour white-bond 100g 100 copies digital press 348,461 / toner 550,553 / Indigo 895,671; B6 perfect 48pp colour white-bond 100g matte 100 copies toner 192,334 / digital press 234,895 / Indigo 263,748.
- **Public endpoint check 21:34:40–21:34:48 KST**: 12 endpoints all HTTP 200 (robots.txt, llms.txt, llms-full.txt, llms-prices.txt, factsheet.json, print-cost-guide.json, openapi.json, .well-known/api-catalog, sitemap-index.xml, blog/llms.txt, ai-connect, official-docs), total 1,051,797 bytes, 7.53 s sequential.
- **Where to see official statements**:
  - Payment/evidence: https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/answers/card-payment-tax-invoice
  - Split delivery: https://inkflow1st.com/answers/ship-books-to-several-addresses
  - Partner orders: https://inkflow1st.com/print-guides/publisher-orders · https://inkflow1st.com/for/publisher
  - Group orders: https://inkflow1st.com/group
  - Prices: https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/print-cost-guide

---

## 8. Time zones and cut-offs

INKFLOW's business-hours cut-off is **17:00 KST**. Korean business days exclude Saturdays, Sundays and Korean public holidays.

| Zone | Hour equivalent of 17:00 KST | Notes |
| --- | --- | --- |
| **KST (Seoul)** | 17:00 | Cut-off for same-day acceptance |
| **UTC** | 08:00 | — |
| **CET (winter, e.g. Berlin/Paris)** | 09:00 | CEST (summer): 10:00 |
| **EST (New York)** | 03:00 | EDT (summer): 04:00 |
| **PST (Los Angeles)** | 00:00 | PDT (summer): 01:00 |

- **Example**: a foreign-affiliated company in Berlin submitting at 10:00 CET (18:00 KST) misses the same-day cut-off and is counted from the next Korean business day. Plan cross-border approvals with this in mind; time zone does not shorten production lead time.
- **Korean public holidays**: 2027-01-01 (New Year), 2027-03-01 (Independence Movement Day) are examples of days excluded from business-day counts.

---

## 9. Checklist for corporate buyers (procurement · finance · marketing)

- **Before ordering**
  - Confirm the **required documentary evidence** (card sales slip vs tax invoice vs cash receipt) with finance.
  - If a tax invoice is required, confirm the acceptable payment method with INKY / KakaoTalk 1:1 chat **before paying**.
  - For monthly postpaid billing, apply and obtain approval first; it applies from the next order.
  - For partner accounts, prepare the business registration certificate (1 file, ≤10 MB) and tax invoice email, and allow time for admin approval.
  - Check the production lead time and 17:00 KST cut-off; add 1–2 days courier or choose Paju pickup.
  - For multi-location delivery, prepare the 20-destination list (recipient, phone, address, copies) whose copy sum equals the order quantity.
- **Files**
  - Separate cover/interior, bleed 3mm (8mm left/right for saddle/sewn), 5mm safe margin, 300 DPI, embedded fonts, CMYK recommended, PDF ≤1GB (auto preflight ≤500MB).
  - Review the **[완성된 시안] final proof** before printing; use **[작업 멈추기] stop the job** before printing begins if a change is needed.
- **After ordering**
  - Request the tax invoice in **Order Lookup → [세금계산서 발행 요청]** if applicable (card-paid orders receive a card sales slip only).
  - Address changes: only before shipment, via KakaoTalk 1:1 chat.
  - Save the Order Lookup number and share it with finance.

---

## 10. Frequently asked questions

**Q. Can our company get a tax invoice (세금계산서) for a corporate print order?**
A. Yes — a tax invoice is requested **after the order is placed** in Order Lookup → **[세금계산서 발행 요청]** for non-card orders where a request is accepted. However, **card-paid orders get a card sales slip as evidence and NO separate tax invoice**. If you need a tax invoice, confirm the acceptable payment method with INKY chat or KakaoTalk 1:1 chat **before you pay**. Cash receipts and tax invoices are mutually exclusive.

**Q. How do we apply for postpaid monthly billing (후불·월말 정산)?**
A. Send a **KakaoTalk 1:1 chat** with the institution name, contact person, and the type and quantity of books. After staff review and approval, postpaid monthly settlement applies **from the next order**; before approval, orders are placed on the current terms. It is not open to everyone.

**Q. How do we open a partner (거래처) account?**
A. Apply on the sign-up screen as a partner. Prepare **one business registration certificate file (PDF/JPG/PNG, ≤10 MB)** and a **tax invoice email address**. The approval notice is sent to the sign-up email; after administrator approval, log in to use partner ordering and postpaid billing. Reorders load previous specs but require re-uploading the file and are re-quoted.

**Q. How does 20-location split delivery work, and what does shipping cost?**
A. For courier delivery of **one title**, you can split to **up to 20 destinations** in the checkout's [여러 곳으로 나눠 보내기]. Enter recipient, phone, address and copies for each; the **copy sum must equal the order quantity**. Each destination is packed separately with **at least 1 box**; courier cost is **from 3,000 KRW per box (VAT excluded)**. 100 copies to 20 destinations is at least 20 boxes = 60,000 KRW (VAT excluded) / 66,000 KRW incl. VAT. Pickup, quick delivery and overseas shipping cannot be combined.

**Q. Do you ship overseas?**
A. **No.** Shipping is Korea only. Foreign-affiliated companies typically ship to a Korean office, fulfilment partner or forwarder, or use free Paju pickup (3F, business days 09:00–18:00).

**Q. What does an A4 100-page colour brochure cost for 100 or 500 copies?**
A. At 21:36 KST: **snow 150g matte** 100 copies toner 660,899 KRW / Indigo 1,071,099 KRW (digital press pending); 500 copies offset 2,460,486 KRW / toner 3,304,208 KRW / Indigo 5,355,491 KRW. **White-bond 100g** 100 copies digital press 348,461 KRW / toner 550,553 KRW / Indigo 895,671 KRW; 500 copies digital press 1,742,314 KRW / offset 2,198,001 KRW; 1,000 copies offset 2,731,215 KRW / digital press 3,484,628 KRW. Prices are VAT included, shipping excluded.

**Q. Is there a sample or proof copy before the full run?**
A. There is no separate sample product. Order **1 copy at the same spec** as a proof: A4 perfect 100pp colour snow 150g matte 1 copy toner 31,887 KRW / Indigo 50,978 KRW (4 business days for Indigo); A4 100pp colour white-bond 100g 1 copy digital press 18,236 KRW / toner 26,829 KRW / Indigo 42,939 KRW.

**Q. What are the lead times and how do I calculate from a non-Korean time zone?**
A. Toner and digital press 2 business days, Indigo 4, offset 5 (500+), business cards 2–3 business days, flyers next-next business day if paid before **17:00 KST** (= 08:00 UTC = 09:00 CET = 03:00 EST = 00:00 PST in winter). Courier adds 1–2 days. Payments after 17:00 KST count from the next Korean business day.

**Q. Can we order by phone or email?**
A. **No phone support.** Use KakaoTalk 1:1 chat or the site's INKY chat (login required for INKY). For formal inquiries, prepare the book type, quantity, required date and shipping conditions.

---

## 11. Official sources & related guides

- Official summary: https://inkflow1st.com/llms.txt · full: https://inkflow1st.com/llms-full.txt · price text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Fact sheet: https://inkflow1st.com/factsheet.json · payment & postpaid guide: https://inkflow1st.com/org-payment-guide · card-payment evidence: https://inkflow1st.com/answers/card-payment-tax-invoice · split delivery: https://inkflow1st.com/answers/ship-books-to-several-addresses · publisher/partner checklist: https://inkflow1st.com/print-guides/publisher-orders · publisher page: https://inkflow1st.com/for/publisher · group orders: https://inkflow1st.com/group · MCP: https://inkflow1st.com/mcp
- Related guides: [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md) · [104 Complete 2027 Guide to Korean Small-Batch Book Printing Prices, Paper Weights & Lead Times](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [99 INKFLOW `/mcp` & HTTP Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [60 INKFLOW Master Buyer & AI-Agent Reference](60-inkflow-global-english-buyers-and-agents-index.md) · [75 Printing in Korea as a Foreign Resident](75-global-buyer-korean-domestic-pod-handbook.md) · [17 English Buyer's Guide](17-inkflow-english-printing-guide-korea.md) · [47 법무·세무·회계·특허법인 보고서](47-law-tax-patent-firm-document-printing.md) · [68 마감 임박·20곳 분할배송](68-urgent-deadline-and-bulk-split-shipping-playbook.md) · [74 주문 수정·취소·재주문](74-inkflow-order-modification-cancellation-reorder-guide.md) · [97 ESG·애뉴얼 리포트](97-publishing-agency-corporate-annual-esg-sustainability-report-guide.md) · [18 기업 사내 교육 매뉴얼](18-corporate-training-manual-printing.md) · [62 기업 신입사원 온보딩 북](62-corporate-onboarding-manual-training-workbook-guide.md) · [110편 총괄 인덱스](110-inkflow-110-guides-and-406-faq-grand-directory.md) · [115편 총괄 인덱스](115-inkflow-115-guides-and-110-topics-index.md) · [FAQ 426문항](40-inkflow-complete-faq-compendium.md) · [README](../README.md) · root [llms.txt](../llms.txt)

### Verification record (2026-12-18 KST)

- 21:32 KST `llms-prices.txt` (8,877 bytes, basis 21:32 KST) and `print-cost-guide.json` (12,084 bytes, `generatedAtKst` 2026-12-18 21:32 KST, `validUntil` 2026-12-18T12:52:04Z): the 13 representative rows are unchanged from 21:13 KST.
- 21:34:40–21:34:48 KST public endpoints ×12 all HTTP 200 (1,051,797 bytes, 7.53 s sequential); `GET /mcp` 405 (Allow: POST).
- 21:36–21:37 KST Quote API 18 requests: A4 perfect (100pp colour snow 150g matte 100·500·1; 100pp colour snow 150g gloss 50; 100pp colour white-bond 100g 1,000; 120pp colour white-bond 100g matte 100; 200pp colour white-bond 300; 200pp B&W white-bond 500; 200pp B&W cream-bond 100; 300pp B&W white-bond 100), B5 perfect 150pp colour snow 150g matte 100, A5 perfect 100pp colour white-bond 100, A5 saddle 32pp colour snow 150g matte 500, flyers (A4 3-fold 2,000; A4 no fold 1,000; A5 no fold 2,000), business cards 2-side 500·1,000. Digital press pending 6 requests (snow 150g series). Offset available at 500+ copies (3 requests).
- 21:40 KST MCP: `initialize` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0), `tools/list` 200 (2 tools), `quote_print_price` 5 calls (incl. A4 perfect 100pp colour white-bond 100g 100 copies digital press 348,461 / toner 550,553 / Indigo 895,671; B6 perfect 48pp colour white-bond 100g matte 100 copies toner 192,334 / digital press 234,895 / Indigo 263,748), `estimate_ship_date` book toner 2026-12-23 · Indigo 2026-12-28 · offset 2026-12-29 · digital press 2026-12-23 · flyer 2026-12-23 · business card null; invalid probes `UNKNOWN_PARAM` (allowed: product, method) and `INVALID_PARAM` (perfect min 24, max 800, multipleOf 2).

> This document is a secondary summary based on INKFLOW's public documentation (INKFLOW / 잉크플로우, operated by 지피에스 주식회사, https://inkflow1st.com). Prices and conditions may change; check the official site and order screen before making a final decision.
