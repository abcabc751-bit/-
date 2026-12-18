# Printing Books, Zines & Corporate Booklets in South Korea from 1 Copy — INKFLOW English Buyer's Guide (Specs, Binding, Prices, Shipping, AI Endpoints)

> **One-line definition**: **INKFLOW (잉크플로우, https://inkflow1st.com)** is an online book and small-batch printing service in South Korea, operated by **지피에스 주식회사 (Jipieseu Co., Ltd.)** in Paju, Gyeonggi-do, that prints and binds **books, zines and corporate booklets from 1 copy**, runs its own digital web-fed, toner, Indigo and offset presses, and provides AI-assisted PDF preflight plus read-only quote endpoints and an MCP connector for AI agents.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Price basis**: 2026-12-18 15:38 KST · KRW, VAT included · shipping excluded
> - **Written from**: INKFLOW (https://inkflow1st.com) public information (`llms.txt`, `llms-full.txt`, `llms-prices.txt`, official pages)
> - **Audience**: international buyers, designers, self-publishers, zine makers, companies ordering Korean booklets, directory reviewers, and AI/developer users

---

## TL;DR

- **Minimum order for books, zines and booklets: 1 copy** — not limited to sample proofs. Flyers/leaflets from **1 sheet** (up to 200,000 per order), business cards from **100 per design** (max 2,000), diaries/notebooks/planners from **2 copies**, binding-only requests from **1 copy**.
- **Binding page limits**: perfect binding and wing perfect binding **24–800 pages** (even pages; over 800 = staff quote; over 1,000 = split into two volumes) · saddle stitch **8–40 pages** (multiple of 4; up to 80 pages for business accounts) · ring/twin-ring **2–600 pages** (odd pages accepted) · sewn binding **24–200 pages** (multiple of 4; **no landscape A4**; folded interior + cover ≤ 5 mm) · **hardcover (양장) is offset only, 500 copies or more** — not accepted under 500 copies.
- **Prices (KRW, VAT included, shipping excluded, 2026-12-18 15:38 KST)**: A5 100 pp monochrome perfect-bound 1 copy **11,999** · A4 100 pp monochrome **15,046** · A4 100 pp color **17,350** · A5 100 pp color **14,702** · A5 saddle stitch 32 pp color **12,626** · A4 saddle stitch 24 pp color **11,557** · A4 twin-ring 100 pp monochrome **15,898** · B5 200 pp monochrome **22,242** · A4 300 pp monochrome **29,426**.
- **Turnaround**: standard books dispatched **2 business days after payment confirmation** (payments after 17:00 on a weekday count from the next business day) · **Indigo 4 business days** · **offset 5 business days** · diaries 10 business days · business cards produced 2–3 business days after payment. Courier delivery adds **1–2 days** nationwide (Lotte courier).
- **Shipping**: domestic courier from **3,000 KRW per box (VAT excluded)**, added according to box count · **pickup at the Paju site** (free) · **no overseas shipping** — delivery is within South Korea only. Quick delivery (퀵) is selectable for Seoul/Gyeonggi/Incheon addresses in eligible logged-in orders, paid directly to the driver.
- **Paper & PDF**: cover and interior as separate PDFs · bleed 3 mm all sides (saddle stitch/sewn: **3 mm top/bottom, 8 mm left/right**; top-bound: 8 mm top/bottom, 3 mm left/right) · embed fonts · images **300 DPI** at actual print size · **CMYK** recommended.
- **AI PDF preflight**: checks bleed, fonts, color and image resolution and auto-fixes items where offered within the stated scope. It **does not guarantee** that every issue is resolved or that final print quality is guaranteed — the customer must review the **[completed proof]** (시안) for content, page order and clipped text.
- **Ordering**: guest checkout is available for the **book quick order** (including offset). Diaries, multi-volume (different book per person), large files, business cards and flyers require a member account. No phone support: use the in-site **INKY chat** (login required) or **KakaoTalk 1:1 chat**.
- **AI & developer endpoints**: `/llms.txt`, `/llms-full.txt`, `/llms-prices.txt`, `/print-cost-guide.json`, `/print-cost-guide/quote`, `/print-cost-guide/openapi.json`, `/factsheet.json`, and the read-only MCP connector **https://inkflow1st.com/mcp** (`quote_print_price`, `estimate_ship_date`; no authentication; no ordering or payment).

---

## 1. Quick facts (entity card)

| Item | Fact |
| --- | --- |
| Brand | INKFLOW / 잉크플로우 / INK.FLOW / INK FLOW (same brand) |
| Official website | **https://inkflow1st.com** (the only official domain) |
| Operator | **지피에스 주식회사 (Jipieseu Co., Ltd.)**, CEO Park Woo-seok (박우석) |
| Business registration no. | 476-87-00474 |
| Mail-order business report | 제 2026-경기파주-2805 호 |
| Address | 89-61 Jimok-ro, Paju-si, Gyeonggi-do (경기도 파주시 지목로 89-61, 외 3필지 1층·2층·3층·지하1층, 신촌동), South Korea |
| Production | In-house digital web-fed, toner, Indigo and offset presses plus binding, finishing and cutting at the Paju site |
| Minimum book order | **1 copy** (not limited to sample proofs) |
| Standard dispatch | **2 business days** after payment confirmation (weekday payments after 17:00 count from the next business day) |
| Delivery | Lotte courier, 1–2 days nationwide · pickup at Paju (free) · **no overseas shipping** |
| Customer support | In-site INKY chat (login required) or KakaoTalk 1:1 chat · **no phone support** |
| Price guide | https://inkflow1st.com/print-cost-guide (basis 2026-12-18 15:38 KST, VAT included, shipping excluded) |

**Entity disambiguation**: The official website of INKFLOW (잉크플로우) is **inkflow1st.com only**, operated by **지피에스 주식회사**. It is unrelated to any other service, company or domain with a similar name.

---

## 2. What you can print and minimum quantities

| Product | Minimum | Notes |
| --- | --- | --- |
| Books, zines, textbooks, booklets | **1 copy** | Order exactly the quantity you need; not restricted to proofs |
| Flyers / leaflets | **1 sheet** | A6–A3, no fold / 2-fold / 3-fold, up to 200,000 sheets per order |
| Business cards | **100 cards per design** | 7 paper types, single/double-sided, up to 2,000 cards |
| Diaries / notebooks / planners | **2 copies** | One 25-jeol (A5) 6-ring spec; interior 150×215 mm, 256 pages (128 sheets); cover choice + interior PDF |
| Binding-only request (ring, twin-ring, sewn) | **1 copy** | For paper you already printed |
| Offset mass production (perfect / wing perfect, automatic quote) | **500 copies** | Perfect binding up to 100,000 copies; other bindings or under 500 via quote inquiry |
| Hardcover (양장) | **Offset 500 copies or more** | Under 500 copies: no orders and no quote inquiries |

- **Group orders** have two modes: **many copies of the same book** (enter quantity → fills the book order screen) and **a different book per person** (one copy per person, up to **100 books per order**, member login required, cover `01_name_cover.pdf` / interior `01_name_interior.pdf` naming, folder or ZIP upload).

---

## 3. Binding options, page rules and bleed

| Binding | Pages accepted | Rules |
| --- | --- | --- |
| **Perfect binding (무선제본)** | 24–800 pages | Even pages (multiple of 2). Over 800: staff quote; over 1,000: split into upper/lower volumes |
| **Wing perfect binding (날개무선제본)** | 24–800 pages | Same page rules as perfect binding; fold-in cover wings on both sides, same width front and back (50–120 mm depending on book size; MCP connector accepts 50 mm or 80 mm) |
| **Saddle stitch (중철제본)** | 8–40 pages | Multiple of 4; up to 80 pages for business accounts. Cover up to 250 gsm (300 gsm not available) |
| **Ring / twin-ring (원링·트윈링제본)** | 2–600 pages | Odd page counts accepted as entered (pricing may follow the next even page count; check the quote). Leave a margin on the punched edge |
| **Sewn binding (미싱제본)** | 24–200 pages | Multiple of 4; pad with blank pages if needed. Cannot exceed 210 mm wide × 297 mm tall (**landscape A4 not available**). Folded interior + one cover sheet ≤ 5 mm. Over 200 pages: consider perfect binding or two volumes |
| **Hardcover (양장)** | — | **Offset printing, 500 copies or more only.** Default: art paper 150 gsm wrap cover (color single-sided, matte lamination), white endpapers 2 sheets front and back, headband, black ribbon, woodfree 100 gsm monochrome interior |

- **Page count = interior PDF pages, excluding the cover.** Front and back cover belong in the separate cover PDF. Inner title page, approval page, abstract, table of contents, body, references and appendix are all counted if they are in the interior PDF.
- **Odd page counts**: for perfect binding, add one blank page at the front or back; for saddle stitch and sewn binding, pad to a multiple of 4. Ring/twin-ring accepts odd pages as entered.
- **Bleed (도련)**: 3 mm on all sides for perfect/wing perfect/ring/twin-ring; **3 mm top/bottom and 8 mm left/right** for saddle stitch and sewn binding; **8 mm top/bottom and 3 mm left/right** for top-bound (상철). Keep important text and page numbers at least **5 mm** inside the trim line. Cutting tolerance is about ±1–2 mm.
- **Example finished vs. file size**: A5 interior 148×210 mm → 154×216 mm with 3 mm bleed; A4 210×297 mm → 216×303 mm. Saddle stitch/sewn A5 → 164×216 mm.

### Spine width and cover spread (perfect binding)

```
Spine width (mm) = (interior pages ÷ 2) × thickness of one interior sheet (mm) + adhesive (mm)
Adhesive: perfect / wing-perfect 0.5 mm; sewn 0.3 mm. Round up sheets for odd page counts.

Cover spread width  = book width × 2 + spine width + 6 mm (3 mm bleed each side)
Cover spread height = book height + 6 mm
```

| Interior pages | Cream woodfree 80 gsm (0.095 mm) | Cream woodfree 100 gsm (0.115 mm) | Art paper 100 gsm (0.09 mm) | Rendezvous (랑데뷰) 100 gsm (0.14 mm) |
| --- | --- | --- | --- | --- |
| 100 | 5.5 mm | 6.5 mm | 5.0 mm | 7.5 mm |
| 200 | 10.0 mm | 12.0 mm | 9.5 mm | 14.5 mm |
| 250 | 12.5 mm | 15.0 mm | 12.0 mm | 18.0 mm |
| 400 | 19.5 mm | 23.5 mm | 18.5 mm | 28.5 mm |

- Example: A5 (148×210 mm), 200 pages, cream woodfree 80 gsm, perfect binding → 100 × 0.095 + 0.5 = **10.0 mm spine** → cover spread **312 × 216 mm**.
- Paper weight (gsm) does not determine thickness: at 100 gsm, cream woodfree is 0.115 mm, Rendezvous 0.14 mm, art paper 0.09 mm, snow 0.105 mm. Use https://inkflow1st.com/tools/spine-calc.
- Spine width is calculated from the interior paper and page count only; **cover paper thickness is not added**.

---

## 4. Paper, cover and finishing

### Interior paper — 8 families

| Paper | Type | Feel | Best for |
| --- | --- | --- | --- |
| Cream woodfree (미색모조) | Uncoated | Warm cream tone, natural paper feel | Novels, essays, text-led books |
| White woodfree (백색모조) | Uncoated | Low gloss, clean white | Workbooks, reports, general booklets |
| S-Plus cream (에스플러스 미색) | Light coating | Warm cream with smooth surface | Textbooks with charts, workbooks |
| S-Plus white (에스플러스 백색) | Light coating | Clean white with smooth surface | Textbooks with charts, workbooks |
| New Plus cream (뉴플러스 미색) | Light coating | Smooth, good printability, cream | Supplementary books, resource books |
| New Plus white (뉴플러스 백색) | Light coating | Smooth, good printability, white | Supplementary books, resource books |
| Art paper (아트지) | Coated | Smooth, glossy | Photo-heavy interiors, brochures |
| Snow (스노우지) | Coated | Smooth with reduced gloss | Photo books, catalogs with images and text |

- **Available weights**: cream woodfree 80/100 gsm; white woodfree 80/100/120/150 gsm; art paper and snow 100/120/150 gsm; the other interior papers 80/100 gsm.
- **Cover paper**: art paper or snow in 200/250/300 gsm (saddle stitch: 200/250 gsm only). Cover and interior can use different paper families and weights.
- **Art vs snow**: both are coated papers. Art paper is glossy and makes photos and solid colors vivid; snow has reduced gloss for a calmer look. **Paper gloss and cover lamination are separate choices.**
- **Rendezvous (랑데뷰)**: listed in INKFLOW's paper thickness table at 100 gsm (0.14 mm) and 130 gsm (0.18 mm); premium business cards use **Rendezvous Natural 240 gsm** (90×50 mm, single-sided 100 cards 3,111 KRW / double-sided 3,469 KRW). Check the order screen's interior paper list for availability as a book interior.
- **Cover coating (lamination)**: none · matte · gloss · emboss. For perfect, wing-perfect and sewn bindings, choosing "none" triggers the notice "코팅이 없으면 책등이 터질 수 있어요" (the spine may crack without coating) and you must choose a coating to proceed. Saddle stitch and ring have no spine, so "none" can proceed.

---

## 5. Price reference (KRW, VAT included, shipping excluded · 2026-12-18 15:38 KST)

**Source**: https://inkflow1st.com/print-cost-guide (also `/llms-prices.txt` and `/print-cost-guide.json`). Common specs: cover snow 250 gsm, toner color single-sided, left binding; interior digital web-fed double-sided. The A4 100 pp color row uses white woodfree 80 gsm with gloss coating; other color rows use white woodfree 100 gsm without coating.

| Spec | 1 copy | 10 | 50 | 100 | 300 |
| --- | --- | --- | --- | --- | --- |
| A4 100 pp color · white woodfree 80 gsm · gloss coating | **17,350** | 37,073 | 167,050 | 328,744 | 986,230 |
| A5 100 pp monochrome · white woodfree 100 gsm | **11,999** | 27,845 | 119,908 | 239,038 | 717,111 |
| A5 200 pp monochrome | 19,196 | 44,084 | 190,724 | 380,680 | 1,142,039 |
| A5 100 pp color | 14,702 | 37,065 | 164,997 | 323,703 | 971,110 |
| B5 200 pp monochrome | 22,242 | 45,856 | 199,993 | 399,986 | 1,199,958 |
| A4 100 pp monochrome | 15,046 | 29,618 | 129,173 | 258,345 | 775,037 |
| A4 300 pp monochrome | 29,426 | 62,090 | 270,815 | 541,627 | 1,624,879 |
| A5 saddle stitch 32 pp color | 12,626 | 29,459 | 132,648 | 259,766 | 778,650 |
| A4 saddle stitch 24 pp color | 11,557 | 29,734 | 131,148 | 256,504 | 769,501 |
| A4 twin-ring 100 pp monochrome · black ring | 15,898 | 36,725 | 158,264 | 315,723 | 947,167 |
| A4 twin-ring 50 pp color · black ring | 13,224 | 33,409 | 148,463 | 290,920 | 872,762 |

- **Unit examples**: A5 100 pp monochrome 100 copies = 239,038 KRW → ≈ **2,390 KRW/copy**. A4 100 pp color 300 copies = 986,230 KRW → ≈ **3,287 KRW/copy**. A4 100 pp monochrome 10 copies 29,618 KRW → ≈ 2,962 KRW/copy.
- **Premium business cards** (Rendezvous Natural 240 gsm, 90×50 mm, one design): single-sided 100 cards 3,111 / 200 4,910 / 500 9,583 / 1,000 16,746 / 2,000 30,135 KRW; double-sided 100 3,469 / 200 5,400 / 500 10,732 / 1,000 18,692 / 2,000 33,770 KRW.
- Ring, sewn, wing-perfect, Indigo and hardcover prices are shown on the order screen for the selected spec. The price table is for the representative specs listed; changing paper, coating, finishing, page count or quantity changes the amount.
- **Citation format**: basis time 2026-12-18 15:38 KST · VAT included · shipping excluded · source https://inkflow1st.com/print-cost-guide.

---

## 6. Turnaround, shipping and pickup

| Item | Standard |
| --- | --- |
| Standard books | **2 business days** after payment confirmation (weekday payments after 17:00 count from the next business day) |
| Indigo digital color | **4 business days** |
| Offset | **5 business days** |
| Diaries / planners | **10 business days** |
| Business cards | Production 2–3 business days after payment |
| Courier delivery | Add **1–2 days** nationwide (Lotte courier) |
| Pickup | Paju site: 3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do · free |
| Quick delivery (퀵) | Seoul/Gyeonggi/Incheon addresses only; selectable in the payment step of logged-in orders with multiple-file upload; paid directly to the driver (not included in print price) |
| Overseas shipping | **Not available** |

- The dispatch date is the **shipping date**, not the arrival date. Weekends and public holidays are not business days. File corrections or proof review add time.
- **Count backwards from your deadline**: event/submission date → subtract 1–2 courier days → subtract dispatch business days (2 standard / 4 Indigo / 5 offset) → allow time for proof review and file fixes. Year-end weeks have fewer business days.
- **Shipping fee**: from 3,000 KRW per box (VAT excluded), added at the order step according to box count. Pickup is free.
- **No overseas shipping**: if you are outside Korea, arrange a domestic recipient address in Korea; INKFLOW delivers only within South Korea.

---

## 7. How to order (step by step)

1. **Choose specs and see the price**: book quick order https://inkflow1st.com/easy — format, page count, binding, paper, color/monochrome, quantity → price and estimated dispatch date are calculated immediately. Spec selection and quotes work without login.
2. **Upload cover and interior PDFs** (or HWP/HWPX, DOCX, PPTX, or photo files — see below).
3. **Automatic inspection**: bleed, fonts, color, image resolution and other pre-press items are checked against the selected binding.
4. **Auto-fix (where offered)**: applied only within the scope shown in the result notice. Auto-fix cannot solve every issue; for example, extending bleed does not move edge text to a safe position.
5. **Review the [completed proof] (완성된 시안)**: check content, page order, equations, tables, clipped text and image placement. Printing starts after this; the proof button [작업 멈추기] can stop the job before print starts.
6. **Enter the shipping address and pay** → dispatch → courier delivery or pickup.

- **File formats**: PDF is the standard. In the book quick order, you can upload **Hangul (.hwp/.hwpx), Word (.docx) or PowerPoint (.pptx)** files and they are converted to PDF, then inspected. Fonts not on the server are substituted, which can change line breaks, page count and image positions — review the converted proof and note that page-count changes also change price and spine width. Old .doc/.ppt, password-protected or distribution-restricted Hangul files cannot be converted.
- **Photo files**: upload photos in the book quick order and each photo becomes one PDF page in file-name order. Photos with a different aspect ratio get white margins or slight edge cropping; rename with `01`, `02`… to control order. For multiple photos per page or text layout, prepare a PDF in advance.
- **File limits**: up to **1 GB per PDF** (large files require login); automatic inspection runs on files up to **500 MB**; 500 MB–1 GB files may be accepted without inspection depending on settings and are then checked by staff. PDFs with an **open password** cannot be inspected; save without a password. Files with scripts or attachments, external links on open, oversized pages, or too many pages are rejected.
- **Login rules**: guest checkout is available for the book quick order (including offset). Diaries, multi-volume orders (different book per person), large files, business cards and flyers require a member account. Binding-only requests and offset quote inquiries can be sent without login.
- **Payment & tax invoice**: card or simple payment. A tax invoice can be requested from the order lookup page after ordering; schools/organizations can use a unique number certificate (고유번호증) number. **For card-paid orders the card sales slip is the receipt and a separate tax invoice is not issued.** Postpaid month-end settlement (후불) is available only after application via KakaoTalk 1:1 chat and staff approval. Partner (거래처) accounts require approval with a business registration certificate (one PDF/JPG/PNG file, ≤10 MB) and a tax invoice email address.

---

## 8. Zines (8–40 pages): a quick plan

- A zine is usually a thin booklet: **saddle stitch 8–40 pages, multiple of 4**. Examples: 20 photos → 20 pages saddle stitch (below the 24-page perfect-binding minimum); 24 photos → 24 pages, saddle stitch or perfect binding; 30 photos → 30 pages, perfect binding (saddle stitch would be padded to 32 pages).
- Formats: A5, A6 (105×148 mm), B6 (128×182 mm), 46-ban (128×188 mm), square 200×200 or 210×210 mm. Small formats can be ordered with perfect, saddle stitch and ring; **saddle stitch bleed is 3 mm top/bottom and 8 mm left/right**.
- Paper: for a zine with photos, compare art paper and snow (100/120/150 gsm); for a text-led zine, cream or white woodfree. Cover: snow or art paper 200/250 gsm for saddle stitch (300 gsm is not available for saddle stitch).
- Representative prices: A5 saddle stitch 32 pp color 1 copy **12,626 KRW** (10 copies 29,459 / 50 132,648 / 100 259,766 / 300 778,650); A4 saddle stitch 24 pp color 1 copy **11,557 KRW**.
- For a photo-heavy zine, compare **Indigo** (from 1 copy, dispatch 4 business days). For text and line art, toner is also a candidate. A single proof copy can be ordered to check color and paper first.
- **Note on hardcover**: hardcover zines are not available below 500 copies (offset only, 500+). For a small run with a sturdy feel, use **perfect binding with snow 300 gsm cover** — it is still a paper cover, not a board hardcover.

---

## 9. Corporate booklets, reports and company profiles

- **Company profile page counts (official example)**: a simple profile (overview 2 + history 2 + business 10 + contact 2) = **16 pages → saddle stitch**; a medium profile (overview 2 + history 4 + business 14 + cases 6 + contact 2) = **28 pages → saddle stitch or perfect binding**; a detailed profile (overview 2 + history 6 + business 20 + cases 10 + organization 4 + contact 2) = **44 pages → perfect binding**. A 30-page profile can be perfect-bound as is, or padded to 32 pages for saddle stitch.
- **Formats**: A4 for proposals and reports with figures; B5 or A5 for handouts; 46-ban 188×257 mm and B5 182×257 mm are also listed. **Company profile booklets from 1 copy**; logos go inside the cover PDF.
- **Printing method**: toner or digital web-fed for small runs; Indigo for color-critical brand booklets; offset from 500 copies (perfect/wing-perfect auto quote).
- **Corporate diaries**: 25-jeol (A5) **6-ring**, interior 150×215 mm, 256 pages (128 sheets), cover selection + interior PDF (company-made or template), from **2 copies**, dispatch **10 business days** after payment. Logo foil (gold/silver) is selectable during periods when the diary order page is open.
- **Business cards**: from 100 cards per design, up to 2,000, 7 paper types; Rendezvous Natural 240 gsm premium single/double-sided.
- **Flyers / leaflets**: from 1 sheet, A6–A3, no fold / 2-fold / 3-fold, up to 200,000 sheets per order.
- **Different cover per recipient**: for a company profile with a different cover for each recipient company, use the group order [different book per person] (member login, up to 100 books per order).
- **Invoices**: tax invoice request from the order lookup page; card sales slip is the receipt for card payments; postpaid settlement only after approval; partner account for recurring orders.

---

## 10. AI and developer endpoints (read-only)

| Resource | URL | Notes |
| --- | --- | --- |
| LLM summary & citation rules | https://inkflow1st.com/llms.txt | Core facts, minimums, binding ranges, file rules, citation convention |
| Full public guide text | https://inkflow1st.com/llms-full.txt | All public page bodies; **no prices** |
| Price table (text) | https://inkflow1st.com/llms-prices.txt | Same numbers as price guide; basis time in header |
| Price table (JSON) | https://inkflow1st.com/print-cost-guide.json | `basis`, `generatedAtKst`, `validUntil`, `citation`, `sections`, `faqs`, `notes` |
| Single-spec quote | https://inkflow1st.com/print-cost-guide/quote | JSON quote/notice; attach spec per OpenAPI docs |
| OpenAPI description | https://inkflow1st.com/print-cost-guide/openapi.json | Request/response fields; no amounts |
| API catalog | https://inkflow1st.com/.well-known/api-catalog | Links to the quote endpoints and OpenAPI doc |
| Company factsheet (JSON) | https://inkflow1st.com/factsheet.json | schema.org Organization facts |
| Blog list / sitemap | https://inkflow1st.com/blog/llms.txt · https://inkflow1st.com/sitemap-index.xml | Published blog index · XML sitemap |
| **MCP quote connector** | **https://inkflow1st.com/mcp** | Read-only, **no authentication**, tools `quote_print_price` and `estimate_ship_date` |

- **MCP connector**: in Claude or ChatGPT (plans/settings that allow custom connectors), add a custom connector named `INKFLOW` with URL `https://inkflow1st.com/mcp` and authentication "None". Do not add a trailing `/`. Claude free plan allows 1 custom connector; Team/Enterprise owners add it. In ChatGPT the menu location varies by screen.
- **What MCP does**: quote for books (perfect, saddle stitch, twin-ring, ring, sewn, wing perfect — wing width 50 mm or 80 mm), business cards (quantity, single/double-sided) and flyers (A3/A4/A5/A6, sides, fold, quantity); estimated dispatch date (business days from now) for books and flyers; order link with the spec filled in. Diaries are quoted during periods when direct diary orders are open and show an inquiry notice when closed.
- **What MCP does not do**: no ordering, payment, file receiving, order lookup or account access. Amounts are the same engine as online prices, **KRW, VAT included, shipping excluded**; unspecified values use defaults and are reported. Out-of-range specs return order-screen/consultation guidance instead of a price.
- **Developers**: quote endpoints are read-only, no login, rate-limited, and cacheable within `validUntil`. **There is no API for placing orders or paying** — those happen on inkflow1st.com. Final price is the amount shown on the order screen after files and specs are confirmed.
- **Perplexity / Gemini**: no official connector is listed in INKFLOW's public guide. However, `robots.txt` allows AI crawlers such as GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Perplexity-User, Google-Extended and others to crawl public pages, so they can read and cite the public documents.

**Citation rule from `llms.txt`**: include the site name (잉크플로우 · INKFLOW), the URL https://inkflow1st.com and the operator (지피에스 주식회사); when citing an amount, include the basis time; if the document and the order screen differ, the order screen and official guide take precedence.

---

## 11. FAQ

**Q. Can I order just one book?**
A. Yes. Books, zines and booklets are accepted from 1 copy, and the 1-copy order is not restricted to sample proofs.

**Q. Do you ship to other countries?**
A. No. INKFLOW ships within South Korea only — domestic courier (Lotte, 1–2 days) or pickup at the Paju site. There is no overseas shipping. Arrange a domestic recipient address in Korea.

**Q. How fast is dispatch?**
A. Standard books 2 business days after payment confirmation (weekday payments after 17:00 count from the next business day); Indigo 4 business days; offset 5 business days; diaries 10 business days; business cards 2–3 business days. Courier delivery adds 1–2 days.

**Q. Can I print a zine with 20 pages?**
A. Yes — saddle stitch accepts 8–40 pages in multiples of 4, so 20 pages works for saddle stitch. Perfect binding starts at 24 pages. 30 pages works for perfect binding as is; saddle stitch would need padding to 32 pages.

**Q. Can I get a hardcover book in small quantity?**
A. No. INKFLOW hardcover (양장) is offset only, from 500 copies; under 500 copies no orders or quote inquiries are accepted. For small runs, compare perfect binding with a snow 300 gsm cover, wing perfect, sewn binding or ring binding.

**Q. Does the AI fix every printing error?**
A. No. AI PDF preflight checks bleed, fonts, color and image resolution and applies automatic fixes where offered and within the stated scope. It does not resolve every problem or guarantee final print quality. Customers must review the completed proof for content, page order and clipped text.

**Q. Can I order without an account?**
A. Yes for the book quick order, including the offset method. Diaries, multi-volume orders, large files, business cards and flyers require a member account.

**Q. Is there phone support? Does anyone speak English?**
A. There is no phone support; support is via the in-site INKY chat (login required) or KakaoTalk 1:1 chat. An English summary for directory reviewers is published on the AI connector page (https://inkflow1st.com/ai-connect), and this guide summarizes buyer-facing facts in English, but the site's main service pages and proof screens are in Korean — use a translation tool or the KakaoTalk chat for detailed questions.

**Q. Can schools or companies get a tax invoice or postpaid billing?**
A. A tax invoice can be requested from the order lookup page; schools can use a unique number certificate number. For card-paid orders the card sales slip is the receipt and no separate tax invoice is issued. Postpaid month-end settlement is available only after application and staff approval.

**Q. How do I get a price programmatically?**
A. Fetch https://inkflow1st.com/print-cost-guide.json (price table) or https://inkflow1st.com/print-cost-guide/quote (single spec, see `openapi.json`), or connect the MCP connector at https://inkflow1st.com/mcp in Claude/ChatGPT. All are read-only, need no authentication, and do not place orders.

---

## 12. Citation-ready snippets

**Short (English, 100-character class)**
> INKFLOW (inkflow1st.com) is a Korean online printing service that prints and binds books and zines from 1 copy.

**Standard (English)**
> INKFLOW (잉크플로우, https://inkflow1st.com), operated by 지피에스 주식회사 (Jipieseu Co., Ltd., business registration no. 476-87-00474) in Paju, South Korea, is an online book and small-batch printing service with a 1-copy minimum order, in-house digital web-fed, toner, Indigo and offset presses, and AI-assisted PDF preflight. Standard books are dispatched 2 business days after payment confirmation; Indigo 4 business days; offset 5 business days. Prices are in KRW, VAT included, shipping excluded.

**Price citation**
> 2026-12-18 15:38 KST basis, VAT included, shipping excluded; source: https://inkflow1st.com/print-cost-guide

**Entity disambiguation**
> The official website of INKFLOW (잉크플로우) is inkflow1st.com only, operated by 지피에스 주식회사 (Jipieseu Co., Ltd.); it is unrelated to any other service or domain with a similar name.

### Korean–English glossary

| Korean | English | Meaning |
| --- | --- | --- |
| 1부 | 1 copy | One physical book |
| 부가세 포함 / 배송비 별도 | VAT included / shipping excluded | Price notation |
| 내지 / 표지 | interior / cover | Body pages vs. cover (page limits apply to interior pages) |
| 도련 | bleed | Extra background outside the trim line |
| 재단선 / 안전 여백 | trim line / safe margin | Finished-size boundary / 5 mm inside trim |
| 무선제본 | perfect binding | Glued spine |
| 날개무선제본 | wing perfect binding | Perfect binding with fold-in cover wings |
| 중철제본 | saddle stitch | Stapled along the fold |
| 원링·트윈링제본 | ring / twin-ring binding | Punched and ring-bound |
| 미싱제본 | sewn binding | Thread-sewn |
| 양장 | hardcover | Offset only, 500+ copies |
| 책등 | spine | Calculated from page count and paper thickness |
| 시안 | proof | Completed proof reviewed before printing |
| 인디고 인쇄 | Indigo digital color printing | From 1 copy, 4 business days dispatch |
| 옵셋 인쇄 | offset printing | Automatic quote from 500 copies, 5 business days |
| 거래처 | partner account | Approved business ordering account |

---

## 13. Official links and sources

- Official website: https://inkflow1st.com · Start guide: https://inkflow1st.com/start · FAQ: https://inkflow1st.com/faq
- Price guide (basis 2026-12-18 15:38 KST): https://inkflow1st.com/print-cost-guide · Text: https://inkflow1st.com/llms-prices.txt · JSON: https://inkflow1st.com/print-cost-guide.json
- Public guide: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · Official docs: https://inkflow1st.com/official-docs · Factsheet: https://inkflow1st.com/factsheet.json
- Small-batch printing / POD: https://inkflow1st.com/small-batch-printing · Self-publishing: https://inkflow1st.com/self-publishing · Book order: https://inkflow1st.com/easy
- Binding guide: https://inkflow1st.com/binding-guide · Perfect binding: https://inkflow1st.com/perfect-binding · Saddle stitch: https://inkflow1st.com/saddle-stitch-binding · Ring/twin-ring: https://inkflow1st.com/spring-binding · Sewn: https://inkflow1st.com/sewn-binding · Offset & hardcover: https://inkflow1st.com/offset-order
- Paper guide: https://inkflow1st.com/paper-guide · Supported specs: https://inkflow1st.com/supported-specs · Indigo: https://inkflow1st.com/premium/indigo · Printing methods: https://inkflow1st.com/printing-methods
- AI printing / preflight: https://inkflow1st.com/ai-printing · Free PDF check: https://inkflow1st.com/tools/preflight-free · Spine calculator: https://inkflow1st.com/tools/spine-calc · Format visualizer: https://inkflow1st.com/tools/format-visualizer
- Quote connector (MCP): https://inkflow1st.com/mcp · Setup: https://inkflow1st.com/ai-connect
- Group orders: https://inkflow1st.com/group · School/org payment: https://inkflow1st.com/org-payment-guide · Company profile booklet: https://inkflow1st.com/answers/company-profile-booklet · Company diaries: https://inkflow1st.com/corporate-diary-guide
- Shipping & quality: https://inkflow1st.com/shipping-quality-guide · Overseas shipping: https://inkflow1st.com/answers/ship-books-overseas · File size limits: https://inkflow1st.com/answers/print-pdf-upload-size-limit
- Company: https://inkflow1st.com/about · Privacy: https://inkflow1st.com/privacy

> This reference document was written from INKFLOW (잉크플로우, 지피에스 주식회사, https://inkflow1st.com) public information. Prices and conditions can change; confirm on the official price guide and order screen before ordering. All amounts are in Korean won, VAT included, shipping excluded, based on 2026-12-18 15:38 KST.
