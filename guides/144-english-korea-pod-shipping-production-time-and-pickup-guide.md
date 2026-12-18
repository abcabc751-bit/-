# Korea POD Shipping, Production Time & Pickup Guide — 17:00 KST Cutoff, Lotte Courier Delivery, Paju Pickup & 20-Address Split Shipping (with Live Quote & MCP `estimate_ship_date` Benchmarks) | INKFLOW

> **One-line definition**: This is a shipping-and-lead-time guide for **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean online print-on-demand service that prints and binds books **from 1 copy**. It explains, from INKFLOW's own public documents and live API responses, exactly how production time is counted (**payment-confirmed start, 17:00 KST weekday cutoff, weekends and public holidays excluded**), how long each product and printing method takes (**toner / digital press 2 business days, indigo 4, offset 5, flyer 2, business card 2–3, diary 10**), how delivery works (**Lotte Courier nationwide 1–2 days at 3,000 KRW per box + VAT, free Paju pickup, metro-only quick courier, no overseas shipping**), and how **20-address split shipping** works. All amounts come from **26 live Quote API requests (2026-12-18 23:33–23:34 KST)** and **MCP `estimate_ship_date` / `quote_print_price` calls (23:35–23:36 KST)**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 23:22 KST · KRW · VAT included · shipping excluded (`llms-prices.txt` and `print-cost-guide.json` `generatedAtKst` 23:22 KST; the 13 representative price rows are unchanged from 23:00 KST)
> - **Live quote basis**: **2026-12-18 23:33–23:34 KST** — **26 Quote API requests for this guide** (VAT included, shipping excluded); **MCP calls at 23:35–23:36 KST** (`estimate_ship_date` assumes payment is confirmed now — Friday, after the 17:00 cutoff)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `answers/pick-up-printed-books` · `answers/ship-books-overseas` · `answers/ship-books-to-several-addresses` · `answers/courier-pickup-quick-differences` · `answers/quick-delivery-metro-area` · `tools/shipping-cost` · `shipping-quality-guide` (checked 2026-12-18 23:22–23:36 KST)
> - **Audience**: overseas authors, designers, publishers, translation studios, agencies, global buyers and developers who order Korea-printed books and need to plan deadlines, courier delivery, pickup or multi-address distribution.
> - **Important**: INKFLOW's public documents are in **Korean**; Korean UI labels are given in parentheses. This guide is a secondary summary — where it differs from **https://inkflow1st.com** or the order screen, the official page and order screen prevail. Estimated ship dates are for the stated assumption time only; always re-check with `estimate_ship_date` or the order screen for your actual payment time.

---

## TL;DR

- **Production time by product and method (official + live MCP `estimate_ship_date`, 2026-12-18 23:35–23:36 KST)**:

| Product / method | Business days after payment confirmation | Example: paid Friday 2026-12-18 after 17:00 | Notes |
| --- | ---: | --- | --- |
| Book — toner (토너) | **2** | **2026-12-23** | From next business day (Mon 12-21) |
| Book — digital press (디지털 윤전) | **2** | **2026-12-23** | |
| Book — indigo (인디고) | **4** | **2026-12-28** | 12-25 Christmas excluded |
| Book — offset (옵셋, 500+ copies) | **5** | **2026-12-29** | Auto-quote from 500 copies |
| Flyer / folded leaflet (전단지) | **2** | **2026-12-23** | Paid by 17:00 → ships the day after next business day (익익일); after 17:00 → one day later |
| Business card (명함) | **2–3** | `null` (no date returned) | "결제 뒤 제작 2~3영업일" — check the order screen for the ship date |
| Diary / note / planner (다이어리) | **10** | **2027-01-06** | 6-ring diary, fixed 256pp spec |

- **Cutoff rule**: The cutoff is **17:00 KST on weekdays**. Payment confirmed **by 17:00** starts counting from that day; payment confirmed **after 17:00** starts from the **next business day**. Saturdays, Sundays and public holidays (e.g., **2026-12-25 Christmas**, **2027-01-01 New Year's Day**) are not counted. The ship date is the day the finished product **leaves the print shop** (출고일), not the day it arrives.
- **Courier delivery (Lotte Courier / 롯데택배)**: Ship date + **1–2 days nationwide**. Shipping is **excluded** from all quote prices; the courier fee is **3,000 KRW per box (VAT excluded)** and the number of boxes is calculated by format, page count and copies. The order screen shows the box count and shipping fee before payment.
- **Paju pickup (방문 수령)**: **Free**. Address: **3F, Jipieseu (지피에스), 89-61 Jimok-ro (지목로), Paju-si, Gyeonggi-do, Korea** (경기도 파주시 지목로 89-61 지피에스 3층). Available **09:00–18:00 on business days** (closed weekends and public holidays). Pickup has no transit time, but the ship date still applies; check your order status or INKY support before visiting. Choose courier or pickup at checkout (결제 단계).
- **No overseas shipping**: INKFLOW ships **domestic (Korea) only**. Overseas buyers need a Korean delivery address (or pick up in Paju). Quotes and order screens can be viewed without login, and book easy-order can be placed without login; flyers, business cards and diaries are members-only.
- **Quick courier (퀵)**: Only for **Seoul / Gyeonggi / Incheon (metro area)**, **one address**, selected at checkout after login via **multiple-file upload** (여러 파일 업로드). Fee is **paid directly to the driver on delivery (착불)** and is **not included** in the print total. Not available for split shipping.
- **20-address split shipping (여러 곳으로 나눠 보내기)**: Only for **one book title shipped by courier**, up to **20 addresses** including the first address. Each destination needs recipient, phone (mobile format), address and copy count; **copy counts must sum to the order quantity**. Each destination is packed separately with at least **1 box per destination**; fee **3,000 KRW per box (VAT excluded)** → 20 destinations = at least 20 boxes = **60,000 KRW + VAT = 66,000 KRW**. Not available with pickup or quick courier, and not for flyers or business cards.
- **Shipping-cost example (official calculator rule)**: A 200-page book 300 copies stacks to 3,774 mm; divided by the 300 mm inner box height and rounded up = **13 boxes** (standard box footprint 225×305 mm). Total shipping = boxes × per-box fee, plus VAT; the final fee is shown on the order screen.
- **Citation rule**: include the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**), and the **basis time** of any amount. Example: `2026-12-18 23:22 KST basis, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide`.

---

## 1. Lead-time and cutoff matrix — how to count business days

### 1-1. Official rules (Quote API `leadTime` and MCP `estimate_ship_date`)

- **Start**: `payment-confirmed` (결제(입금) 확인 뒤) — the count starts when payment is confirmed, not when the order is placed.
- **Cutoff**: `cutoffHour: 17` — payments confirmed **by 17:00 KST on a weekday** count that day as the starting point; **after 17:00** or on a weekend/holiday move to the next business day.
- **Excluded days**: Saturdays, Sundays and Korean public holidays (`businessDayNote`: "토 · 일요일과 공휴일은 세지 않아요").
- **Ship date vs arrival**: `receiveNote` — "출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다." The ship date is when INKFLOW sends the book; arrival is ship date + 1–2 days with Lotte Courier.
- **Delays**: file corrections or proof (시안) confirmation can add time. If you have a fixed deadline, confirm production feasibility with INKY support before ordering.

### 1-2. Worked example — payment Friday 2026-12-18 at 23:36 KST (after cutoff)

Because payment is confirmed after 17:00 on Friday, the count starts on **Monday 2026-12-21**:

| Method | Count from Mon 12-21 | Ship date |
| --- | --- | --- |
| Toner / digital press (2 business days) | Tue 12-22 (1), Wed 12-23 (2) | **2026-12-23 (Wed)** |
| Indigo (4 business days) | Tue 22 (1), Wed 23 (2), Thu 24 (3), **Fri 25 holiday**, Mon 28 (4) | **2026-12-28 (Mon)** |
| Offset (5 business days) | … Mon 28 (4), Tue 29 (5) | **2026-12-29 (Tue)** |
| Flyer (2 business days) | Tue 12-22 (1), Wed 12-23 (2) | **2026-12-23 (Wed)** |
| Diary (10 business days) | Tue 22 (1) … Thu 24 (3), Mon 28 (4), Tue 29 (5), Wed 30 (6), Thu 31 (7), **Fri Jan 1 holiday**, Mon Jan 4 (8), Tue Jan 5 (9), Wed Jan 6 (10) | **2027-01-06 (Wed)** |
| Business card (2–3 business days) | No date returned (`estimatedShipDate: null`) | Check order screen |

### 1-3. If you pay before 17:00 on a weekday

The payment day is day 0 and you count *N* business days forward. Example: pay by 17:00 on **Friday 2026-12-18** → toner/digital press ships **2026-12-22 (Tue)** (Mon 21 = 1, Tue 22 = 2); indigo ships **2026-12-24 (Thu)** (Mon 21 = 1, Tue 22 = 2, Wed 23 = 3, Thu 24 = 4; 12-25 is a holiday); offset ships **2026-12-28 (Mon)** (5th business day); diary ships **2027-01-05 (Tue)** (10th business day, excluding 12-25 and 01-01). If you pay after 17:00 on Friday 12-18, day 0 becomes Monday 12-21 and the dates move one business day later (12-23, 12-28, 12-29, 2027-01-06). Always confirm the exact date with `estimate_ship_date` at your real payment time or on the order screen.

---

## 2. Delivery methods compared (official)

| Method (Korean) | Where / when | Transit / receipt | Fee | Notes |
| --- | --- | --- | --- | --- |
| **Courier (택배)** | Any domestic Korean address | Ship date + **1–2 days** (Lotte Courier · 롯데택배) | **3,000 KRW per box, VAT excluded** (shown with VAT before payment) | Available for books, flyers, cards, diaries; supports 20-address split shipping for one book title |
| **Pickup (방문 수령)** | **3F, Jipieseu, 89-61 Jimok-ro, Paju-si, Gyeonggi-do** (경기도 파주시 지목로 89-61 지피에스 3층) | After the ship date, on the day you visit (business days **09:00–18:00**, closed weekends/holidays) | **Free** | Choose at checkout; starts from the order status "수령 준비 완료" (ready for pickup); no transit time |
| **Quick courier (퀵)** | **Seoul / Gyeonggi / Incheon only**, **one address** | Same-day courier arranged by the driver | **Paid directly to the driver (착불)**, not included in the print total | Only via login + multiple-file upload checkout; not available for split shipping |
| **Overseas shipping** | **Not available** | — | — | Domestic courier or Paju pickup only |

- **Pickup in practice**: Choose pickup at checkout. Pickup is free and has no 1–2 day courier transit, but the book still has to be produced; the ship date is the same. Before visiting, check the order status (order lookup or INKY support). Pickup and split shipping do not combine (pickup is one place).
- **Box count and courier fee**: Finished books are packed into boxes. If one box cannot hold the order, it is split into more boxes, and the courier fee is charged **per box at the same rate** (3,000 KRW per box, VAT excluded; total with VAT is shown before payment). Use the official calculator **https://inkflow1st.com/tools/shipping-cost** with the format, inner page count of one copy and total copies — not the summed page count of all copies. Standard box footprint is **225×305 mm** (books whose shorter side ≤225 mm and longer side ≤305 mm fit); inner height **300 mm**.
- **Damage claims**: If a shipment arrives damaged, take photos of the whole item, the damaged part and the box exterior and send them with the order number via KakaoTalk 1:1 chat ([상담사 요청] → attach photos). INKFLOW covers reprint or full refund for company-responsible print/binding defects, damage or misdelivery, and bears return shipping.

---

## 3. 20-address split shipping — rules, fields, cost

- **Eligibility**: Only **one book title** ordered with **courier (택배)** delivery. In the checkout screen, choose courier and the **[여러 곳으로 나눠 보내기]** (split to several places) section appears; the first address you enter is **destination 1**.
- **Up to 20 destinations**, including the first address. Add addresses with **[배송지 추가]**.
- **Required fields per destination**: recipient name (받는 분), phone number in mobile format (연락처), address (주소, via address search or manual input), and **copy count** (부수, integer). A delivery memo (배송 메모) is optional.
- **Sum rule**: the sum of all destination copy counts must **equal the order quantity**. Example: 36 copies split 12 / 14 / 10 across three destinations. If the sum does not match, the screen tells you how many copies are left or over before payment.
- **Packing and boxes**: Each destination is packed separately; the box count for that destination is based on the copies going there. Even a small number of copies means **at least 1 box per destination**. The box count is shown before payment.
- **Cost**: courier fee is **3,000 KRW per box (VAT excluded)**. 20 destinations → at least **20 boxes = 60,000 KRW**, plus 10% VAT = **66,000 KRW** (minimum; actual box count may be higher for large page counts/copies).
- **Not allowed with**: pickup (방문 수령) or quick courier (퀵); flyers and business cards (split shipping is for books only). If the order has **multiple titles**, split shipping cannot be set by copies alone — write the per-destination quantities in the production request notes (제작 요청사항).
- **Example**: 100 copies of a 100-page A5 book to 5 regional offices at 20 copies each → 5 destinations, at least 5 boxes (15,000 KRW + VAT = 16,500 KRW minimum).

---

## 4. Live quote benchmarks — 26 Quote API calls (2026-12-18 23:33–23:34 KST, VAT included · shipping excluded)

> All amounts are Quote API `totalKrw` (VAT included, shipping excluded). `pending` = base unit price being checked (CHECKING; no amount returned); `unavailable` = that method has no auto-quote for that spec (offset under 500 copies returns `NO_AUTO_QUOTE`). Some specs were served from the same-day 23:28–23:32 KST cache (`computedAtKst`). The default assumption is white inner pages (double-sided), colour toner cover (single-sided), left binding, no coating/finishing and no endpaper, cover snow 250g — except where noted.

### 4-1. Books by binding and method

| # | Spec (book) | Toner (2d) | Digital press (2d) | Indigo (4d) | Offset (5d) | Pending |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| g144-01 | A4 perfect 100pp colour 백색모조 80g gloss **1 copy** | 25,406원 | 17,350원 | 40,600원 | unavailable(자동 견적 없음) | — |
| g144-02 | A4 perfect 100pp B&W 백색모조 100g 10 copies | 48,366원 | 29,618원 | 72,634원 | unavailable(자동 견적 없음) | — |
| g144-03 | A4 perfect 100pp colour 백색모조 100g 100 copies | 550,553원 | 348,461원 | 895,671원 | unavailable(자동 견적 없음) | — |
| g144-04 | A4 perfect 100pp colour 백색모조 100g 500 copies | 2,752,523원 | 1,742,314원 | 4,478,354원 | 2,198,001원 | — |
| g144-05 | A4 perfect 200pp B&W 백색모조 100g 100 copies | 735,138원 | 399,986원 | 1,117,108원 | unavailable(자동 견적 없음) | — |
| g144-06 | A4 perfect 64pp colour 스노우 150g matte 30 copies | 147,452원 | pending(기준 단가 확인 중) | 236,244원 | unavailable(자동 견적 없음) | digital-press |
| g144-07 | A4 saddle 32pp colour 백색모조 100g 100 copies | 406,490원 | 279,452원 | 516,130원 | unavailable(자동 견적 없음) | — |
| g144-08 | A4 twin-ring 60pp colour 백색모조 100g 50 copies | 216,597원 | 157,941원 | 347,570원 | unavailable(자동 견적 없음) | — |
| g144-09 | A4 sewn 64pp colour 백색모조 100g 100 copies | 603,701원 | 496,887원 | 837,874원 | unavailable(자동 견적 없음) | — |
| g144-10 | A5 perfect 100pp B&W 미색모조 80g 100 copies | 225,749원 | 214,007원 | 311,377원 | unavailable(자동 견적 없음) | — |
| g144-11 | B5 perfect 200pp colour 미색모조 100g 100 copies | 1,025,814원 | 549,249원 | 1,165,643원 | unavailable(자동 견적 없음) | — |
| g144-12 | A4 perfect 100pp B&W 백색모조 100g 500 copies | 2,104,190원 | 1,291,731원 | 3,166,877원 | 1,391,564원 | — |
| g144-20 | A4 perfect 24pp colour 백색모조 100g 20 copies | 43,726원 | 43,442원 | 68,127원 | unavailable(자동 견적 없음) | — |
| g144-21 | A4 perfect 400pp B&W 백색모조 100g 50 copies | 681,870원 | 341,635원 | 1,042,289원 | unavailable(자동 견적 없음) | — |
| g144-22 | A5 saddle 40pp colour 아트지 150g gloss 200 copies | 1,054,493원 | pending(기준 단가 확인 중) | 1,327,599원 | unavailable(자동 견적 없음) | digital-press |
| g144-23 | 정사각(210) perfect 48pp colour 스노우 150g matte 30 copies | 115,195원 | pending(기준 단가 확인 중) | 135,610원 | unavailable(자동 견적 없음) | digital-press |
| g144-24 | B5 twin-ring 100pp colour 백색모조 100g 30 copies | 198,846원 | 121,097원 | 234,923원 | unavailable(자동 견적 없음) | — |
| g144-25 | A4 perfect 100pp colour 아트지 150g gloss 50 copies | 335,862원 | pending(기준 단가 확인 중) | 543,235원 | unavailable(자동 견적 없음) | digital-press |

- **Offset crossover**: At 500 copies, A4 perfect 100pp B&W 백색모조 100g: digital press 1,291,731 KRW < **offset 1,391,564 KRW** < toner 2,104,190 KRW < indigo 3,166,877 KRW. At the same 500 copies in colour, digital press 1,742,314 KRW < offset 2,198,001 KRW < toner 2,752,523 KRW. Offset is **5 business days** (+3 days over digital press) — factor the extra 3 days into your deadline.
- **Method choice and lead time**: For the fastest dispatch (2 business days), choose **toner or digital press**; **indigo** gives premium colour at 4 business days; **offset** 5 business days from 500 copies. Coated 150g papers (스노우·아트지) have **digital press pending** (base price being checked) and quote only toner and indigo.

### 4-2. Flyers, business cards and diaries

| # | Product / spec | Price (VAT included) | Ship business days | Notes |
| --- | --- | ---: | ---: | --- |
| g144-13 | Flyer A4 2-side, 3-fold (fold-3-tri), 1,000 sheets | 94,600원 | **2** | Members-only order; art 120g gloss or snow 120g matte, same price |
| g144-14 | Flyer A5 2-side, 2-fold (fold-2), 500 sheets | 46,750원 | **2** | |
| g144-15 | Business card 2-side, 500 cards | 10,732원 | **null (2–3 days)** | Default: 90×50mm, Rendezvous Natural 240g, no coating |
| g144-16 | Business card 1-side, 100 cards | 3,111원 | **null (2–3 days)** | Minimum 100 per design |
| g144-17 | Diary (6-ring, 256pp) no foil, 10 copies | 275,000원 | **10** | 25절 180×230mm, 6-ring binder, fixed spec |
| g144-18 | Diary gold foil logo, 50 copies | 1,650,000원 | **10** | +5,500 KRW per copy vs no foil |
| g144-19 | Diary no foil, 100 copies | 2,750,000원 | **10** | |
| g144-26 | Business card 2-side, 2,000 cards | 33,770원 | **null (2–3 days)** | Maximum 2,000 per design |

- **Flyer cutoff**: Flyers paid by **17:00 on a weekday** ship the day after the next business day (익익일, 2 business days); payments after 17:00 ship one business day later (익익일+1). Example: paid after 17:00 Friday 2026-12-18 → ships **2026-12-23**.
- **Business cards**: "결제 뒤 제작 2~3영업일" — the API returns `estimatedShipDate: null` and the order screen gives the ship date. Plan 3 business days to be safe.
- **Diaries**: 10 business days; Friday 2026-12-18 after 17:00 → **2027-01-06**. Ordering a New Year diary in mid-December means paying well before Christmas.

---

## 5. For developers — `estimate_ship_date` and quote `leadTime` / `shipping` fields

### 5-1. MCP `estimate_ship_date` (POST https://inkflow1st.com/mcp, JSON-RPC 2.0)

- Tools: `quote_print_price` and `estimate_ship_date` (`initialize` 200, protocolVersion 2025-06-18, serverInfo `print-quote` 1.0.0; `tools/list` count 2). `GET /mcp` returns **405 Method Not Allowed** with `Allow: POST`.
- Arguments: `product` = `book` | `business-card` | `flyer` | `diary`; for `book`, optional `method` = `toner` | `digital-press` | `indigo` | `offset`.
- Response fields (live 2026-12-18 23:35–23:36 KST): `ok`, `product`, `method`, `methodLabel`, `shipBusinessDays`, `cutoffHour` (17), `afterCutoffNow` (true after 17:00), `estimatedShipDate` (`YYYY-MM-DD` or `null`), `shipDateNote`, `notes[]`.
- Live values: book toner **2** → 2026-12-23; digital press **2** → 2026-12-23; indigo **4** → 2026-12-28; offset **5** → 2026-12-29; flyer **2** → 2026-12-23; diary **10** → 2027-01-06; business-card `null` → 2–3 business days.
- Error probes: `method: "bogus"` → `INVALID_PARAM` field `method`, allowed `["toner","digital-press","indigo","offset"]`; `product: "bogus"` → `INVALID_PARAM` field `product`, allowed `["book","business-card","flyer","diary"]`.

### 5-2. Quote API `leadTime`, `shipping`, `order` (GET /print-cost-guide/quote)

- `leadTime`: `cutoffHour: 17`, `startsAt: "payment-confirmed"`, `businessDayNote: "토 · 일요일과 공휴일은 세지 않아요"`, `receiveNote` (book only: "출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일에 택배 이동 기간(전국 1~2일 · 롯데택배)을 더한 날입니다"). For products with one value the field is `shipBusinessDays` (book: per option; flyer: 2; diary: 10) or `shipBusinessDaysText` (business card: "결제 뒤 제작 2~3영업일"). No concrete dates are returned by the Quote API.
- `shipping`: `courierNote: "택배비 상자당 3,000원(부가세 별도)"`, `pickupNote: "방문수령 무료"` (books, cards, diaries), `overseasNote: "해외 배송 없음"`.
- `order`: book → `loginRequired: false`, `orderAudience: "everyone"`, `fileRequired: true`; flyer / business card / diary → `loginRequired: true`, `orderAudience: "members"`, `fileRequired: true`; `checkout: "site"` (payment happens on the INKFLOW order screen, not in chat).
- **Example flow for a deadline**: call `estimate_ship_date` with your product/method → add 1–2 days for courier (or 0 for Paju pickup) → subtract proof-confirmation time (at least 1 business day) → that is your latest payment time. If payment will be after 17:00, assume the count starts the next business day.

---

## 6. Deadline back-calculation examples (KST)

| Deadline | Product | Latest payment (KST) | Ship date | Arrival / pickup |
| --- | --- | --- | --- | --- |
| **Event on Mon 2026-12-28** | Book, toner / digital press; courier | Pay by 17:00 **Mon 2026-12-21** → day 0 Mon 21; Tue 22 (1), Wed 23 (2) | **2026-12-23 (Wed)** | Courier +1–2 days → 12-24~25 |
| **Event on Mon 2026-12-28** | Book, toner / digital press; courier | Pay by 17:00 **Tue 2026-12-22** → day 0 Tue 22; Wed 23 (1), Thu 24 (2) | **2026-12-24 (Thu)** | Courier +1–2 days → 12-25 (holiday) ~ 12-26 / 12-28; pay earlier for a safe margin |
| **Event on Mon 2026-12-28** | Book, indigo; courier | Pay by 17:00 **Fri 2026-12-18** → day 0 Fri 18; Mon 21 (1), Tue 22 (2), Wed 23 (3), Thu 24 (4) | **2026-12-24 (Thu)** | Courier +1–2 days → 12-25~26/28 |
| **Event on Mon 2026-12-28** | Book, indigo; Paju pickup | Pay after 17:00 **Fri 2026-12-18** (or by 17:00 Mon 12-21) → day 0 Mon 21; Tue 22 (1), Wed 23 (2), Thu 24 (3), Mon 28 (4) | **2026-12-28 (Mon)** | Pickup free on ship day, 09:00–18:00 (check status first) |
| **New Year diary early Jan 2027** | Diary (10 business days) | Pay by 17:00 **Fri 2026-12-18** → day 0 Fri 18; 10th business day | **2027-01-05 (Tue)** | Courier +1–2 days → 01-06~07 |
| **New Year diary early Jan 2027** | Diary (10 business days) | Pay after 17:00 **Fri 2026-12-18** → day 0 Mon 12-21; 10th business day | **2027-01-06 (Wed)** | Courier +1–2 days → 01-07~08 |
| **Flyer for Sat 2026-12-26** | Flyer (2 business days) | Pay by 17:00 **Mon 2026-12-21** → day 0 Mon 21; Tue 22 (1), Wed 23 (2) | **2026-12-23 (Wed)** | Courier +1–2 days → 12-24~25 |
| **Flyer for Sat 2026-12-26** | Flyer (2 business days) | Pay by 17:00 **Tue 2026-12-22** → day 0 Tue 22; Wed 23 (1), Thu 24 (2); 12-25 is a holiday | **2026-12-24 (Thu)** | Courier +1–2 days → 12-25~26 (tight) |
| **Meeting on a given date** | Business card (2–3 business days) | Pay at least **3 business days + 1–2 courier days** before the meeting | Check order screen | Check order screen |

> Days are counted with the payment-confirmed day as day 0; if payment is confirmed after 17:00 or on a non-business day, day 0 becomes the next business day. Public holidays (2026-12-25, 2027-01-01) are not counted. The table is an example based on the live rules; confirm with `estimate_ship_date` and the order screen for your exact payment time.

---

## 7. FAQ

**Q. When does the 17:00 cutoff apply?**
A. Every weekday. Payment confirmed by 17:00 KST starts that day; after 17:00 starts the next business day. Saturday, Sunday and public holidays are never counted. A payment on Friday 2026-12-18 after 17:00 starts Monday 2026-12-21.

**Q. How long does each product take to ship?**
A. Books: toner 2 business days, digital press 2, indigo 4, offset 5 (500+ copies). Flyer: 2 business days (paid by 17:00 → ships the day after next business day). Business card: 2–3 business days (no date returned by the API). Diary / note / planner: 10 business days.

**Q. How long does delivery take and how much is shipping?**
A. Lotte Courier delivers nationwide in **1–2 days** after the ship date. Shipping is **3,000 KRW per box (VAT excluded)**, calculated from the box count and shown with VAT before payment. Use `https://inkflow1st.com/tools/shipping-cost` for an estimate.

**Q. Can I pick up my order in Paju?**
A. Yes, **free**. Pickup address: 3F, Jipieseu, 89-61 Jimok-ro, Paju-si, Gyeonggi-do. Available 09:00–18:00 on business days (closed weekends and public holidays). The ship date is the same, but there is no courier transit time. Check the order status before visiting.

**Q. Do you ship overseas?**
A. **No.** INKFLOW ships within Korea only (domestic courier or Paju pickup). Overseas buyers need a Korean address or someone to receive and forward the book.

**Q. Can I send one book to several addresses?**
A. Yes — one book title by courier to **up to 20 addresses**, with recipient, mobile-format phone, address and copies for each, summing to the order quantity. Each destination is packed separately with at least 1 box; **3,000 KRW per box (VAT excluded)**. Not available for pickup, quick courier, flyers or business cards; multiple titles should be noted in the production request.

**Q. Can I use quick courier (퀵)?**
A. Only for Seoul / Gyeonggi / Incheon, one address, after logging in and going through the multiple-file upload checkout. The fee is paid directly to the driver on delivery (착불), not in the print total.

**Q. What is the box count for my order?**
A. The official calculator uses a standard box footprint of 225×305 mm and inner height of 300 mm: e.g., a 200-page book 300 copies stacks to 3,774 mm → **13 boxes**. Books whose shorter side exceeds 225 mm or longer side exceeds 305 mm need separate packing; confirm on the order screen.

---

## 8. Official sources & related guides

- Official summary: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · price text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · live quote: https://inkflow1st.com/print-cost-guide/quote
- Factsheet: https://inkflow1st.com/factsheet.json · MCP: https://inkflow1st.com/mcp · connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Shipping & pickup pages: https://inkflow1st.com/answers/pick-up-printed-books · https://inkflow1st.com/answers/ship-books-overseas · https://inkflow1st.com/answers/ship-books-to-several-addresses · https://inkflow1st.com/answers/courier-pickup-quick-differences · https://inkflow1st.com/answers/quick-delivery-metro-area · https://inkflow1st.com/tools/shipping-cost · https://inkflow1st.com/shipping-quality-guide · https://inkflow1st.com/org-payment-guide
- Related guides: [119 Paper Weights, Coatings & Binding Selection Matrix](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [124 Korea B2B Corporate Book Printing — Tax Invoice, Deferred Payment & 20-Location Split Shipping](124-english-korea-pod-tax-invoice-deferred-payment-and-b2b-guide.md) · [129 Korea Flyers, Folded Leaflets & Business Cards](129-english-korea-pod-flyers-leaflets-and-business-cards-guide.md) · [134 Korea Print-Ready PDF & Editorial File Prep Checklist](134-english-korea-pod-editorial-file-prep-and-bleed-checklist.md) · [139 Korea Book Binding Comparison](139-english-korea-pod-binding-comparison-perfect-saddle-ring-sewing.md) · [99 English MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [104 2027 Price & Lead-Time Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [70 145-Guide Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 546](40-inkflow-complete-faq-compendium.md) · [145 145-Guide Master Index](145-inkflow-145-guides-and-546-faq-master-index.md)

### Verification log (2026-12-18 KST)

- **23:28 KST public endpoints**: all 12 HTTP 200, total 1,051,797 bytes, sequential 6.5 s; `llms-prices.txt` 8,877 bytes, basis **23:22 KST**; `print-cost-guide.json` 12,084 bytes (`generatedAtKst` 23:22 KST, `validUntil` 2026-12-18T14:42:59.920Z); `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes. Representative 13 price rows unchanged from 23:00 KST. `GET /mcp` 405 (Allow: POST), 113 bytes.
- **23:33–23:34 KST Quote API 26 requests**: books (A4/A5/B5/square210, perfect/saddle/twin-ring/sewn, 24–400pp, 1–500 copies, B&W/colour, 백색모조 80·100g, 미색모조 80·100g, 스노우 150g matte, 아트지 150g gloss), flyer (A4 3-fold 1,000; A5 2-fold 500), business card (1-side 100; 2-side 500, 2,000), diary (no foil 10/100, gold 50). All HTTP 200. **4 `pending`** — digital press on coated 150g papers (g144-06, 22, 23, 25); non-offset unavailable 0; offset auto-quoted at 500 copies (g144-04, 12).
- **23:35–23:36 KST MCP**: `initialize` 200 (protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `tools/list` 2 tools; `quote_print_price` reproduced Quote API amounts (A4 perfect 100pp colour 1 copy 25,406 / 17,350 / 40,600; A4 perfect 100pp colour 100 copies 550,553 / 348,461 / 895,671; A4 perfect 100pp B&W 500 copies 2,104,190 / 1,291,731 / 3,166,877 / offset 1,391,564; flyer A4 3-fold 1,000 = 94,600; business card 2-side 500 = 10,732); `estimate_ship_date` (book toner 2→2026-12-23, digital-press 2→2026-12-23, indigo 4→2026-12-28, offset 5→2026-12-29, flyer 2→2026-12-23, business-card null, diary 10→2027-01-06; `afterCutoffNow: true`, `cutoffHour: 17`); bogus method/product → `INVALID_PARAM` with allowed lists.
- **Counts synced**: FAQ 546 items · 140 topics (`guides/40`, `data/inkflow-faq.json`), 145 guides (`guides/70`, `guides/140`, `guides/145`, `README.md`, `llms.txt`).

> This guide is a secondary summary based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) public information. Prices, lead times and conditions can change; confirm on the official site and the order screen before deciding.
