# English Guide — Korea Book Printing POD vs Offset Break-Even, Paper Stock & Binding at INKFLOW (inkflow1st.com): 46 Live Quote Calls + 8 MCP Calls (2027)

> **One-line definition**: This guide is for **foreign publishers, NGOs, global brand teams, self-publishers, agencies and procurement managers printing books, workbooks or catalogues in Korea through INKFLOW (https://inkflow1st.com, operated by Jipis Co., Ltd. / 지피에스 주식회사)**. It answers one question with live data: **at which quantity does offset beat POD (toner, digital web, Indigo), which paper stocks change the answer, and which bindings are available**? All amounts below come from **46 live Quote API calls (2026-12-19 05:55–05:58 KST, structured errors included)** and **8 MCP ship-date calls (2026-12-19 05:59 KST)**.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Price basis**: 2026-12-19 05:45 KST · VAT included · shipping excluded (`llms-prices.txt` basis time 05:45 KST; `print-cost-guide.json` `generatedAtKst` 2026-12-19 05:45 (KST), `validUntil` 2026-12-18T21:05:32.376Z; the 13 representative price rows are unchanged from 05:11 KST)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `offset-order` · `binding-guide` · `perfect-binding` · `saddle-stitch-binding` · `spring-binding` · `sewn-binding` · `flyer-order` · `business-card-order` · `org-payment-guide` · `partner` · `answers/ship-books-to-several-addresses` · `answers/card-payment-tax-invoice` · `tools/spine-calc` (12 public endpoints measured 2026-12-19 05:46:28–05:46:35 KST; live quotes 05:55–05:58 KST; MCP 05:59 KST)
> - **Audience**: Foreign publishers, indie authors, NGOs and foundations, global brands, marketing agencies, localization teams and procurement staff printing in Korea
> - **Official source first**: This is a secondary reference. If prices, specs or policies on the official site `https://inkflow1st.com` or the order screen differ, the official notice prevails. INKFLOW sells four print products: **book, business card, flyer, diary**.

---

## TL;DR

- **The short answer — offset is not automatically cheaper at 500 copies.** In the live quotes of 2026-12-19 05:55–05:58 KST (VAT included · shipping excluded):
  - **A4 100 pp colour, white 100g**: 500 copies — **digital web 1,742,314 KRW beats offset 2,198,001 KRW by 20.7%**; 1,000 copies — **offset 2,731,215 KRW beats digital web 3,484,628 KRW by 21.6%**. Break-even sits **between 500 and 1,000 copies** for this spec.
  - **A4 100 pp B&W, white 100g**: 500 copies — digital web 1,291,731 vs offset 1,391,564 (digital 7.2% lower); 1,000 copies — offset 1,924,778 vs digital web 2,583,461 (offset 25.5% lower).
  - **A4 200 pp colour, white 100g**: 500 copies — digital web 2,736,410 vs offset 3,869,377 (digital 29.3% lower); 1,000 copies — offset 4,896,680 vs digital web 5,472,818 (offset 10.5% lower).
  - **A4 200 pp B&W, white 100g**: 500 copies — digital web 1,999,931 vs offset 2,256,502 (digital 11.4% lower); 1,000 copies — offset 3,283,805 vs digital web 3,999,864 (offset 17.9% lower).
  - **A5 100 pp colour, white 100g**: **offset already wins at 500 copies** — 1,340,634 KRW vs digital web 1,618,537 (17.2%) and toner 1,521,839 (11.9%); at 1,000 copies offset 1,605,122 vs digital web 3,237,071 (50.4% lower).
  - **A5 100 pp B&W**: 500 copies — offset 937,415 vs digital web 1,195,186 (21.6% lower); 1,000 copies — offset 1,201,903 vs digital web 2,390,372 (49.7% lower).
  - **A5 200 pp colour 500**: offset 2,176,296 vs digital web 2,612,628 (16.7% lower); **A5 200 pp B&W 1,000**: offset 1,881,366 vs digital web 3,806,800 (50.6% lower).
  - **Art 150g / Snow 150g 100 pp colour A4**: at 100 copies toner 652,416 KRW; at 500 copies **offset 2,460,486 KRW beats toner 3,261,863 KRW by 24.6%** (digital web is `CHECKING` for these sheets, no amount given).
  - **Cream 80g 100 pp B&W A4**: at 500 copies digital web 1,166,584 still beats offset 1,286,571 by 9.3%.
  - **White 120g 100 pp colour A4**: at 500 copies offset 2,302,995 vs toner 2,949,180 (21.9% lower); at 1,000 copies offset 2,920,796 vs toner 5,898,363 (50.5% lower).
  - **B5 100 pp colour, white 100g**: 500 copies — digital web 1,742,314 vs offset 1,875,267 (digital 7.1% lower); 1,000 copies — offset 2,263,833 vs digital web 3,484,628 (35.0% lower).
  - **Saddle-stitched booklets (32 pp) never show an offset option**: at 500 and 1,000 copies digital web is the lowest (A5 32 pp 500 copies 1,298,661 · 1,000 copies 2,596,206; A4 32 pp 500 copies 1,397,256 · 1,000 copies 2,794,514).
- **POD price ladder (A4 100 pp colour, white 100g, digital web)**: 1 copy 18,236 · 10 copies 39,299 · 30 copies 112,208 · 50 copies 177,071 · 100 copies 348,461 · 300 copies 1,045,388 · 500 copies 1,742,314 · 1,000 copies 3,484,628 KRW. Per-copy: 3,929.9 KRW at 10 copies → 3,740.3 at 30 → 3,541.4 at 50 → **3,484.6 from 100 copies onward (100 = 300 = 500 = 1,000 per-copy price on digital web)**. B&W proof 1 copy 15,046 KRW; 30 copies 82,904; 100 copies 258,345; 300 copies 775,037.
- **Paper stock effect**: Art 150g and Snow 150g return the **same amount** at the same page count (A4 100 pp 100 copies toner 652,416 KRW, Indigo 1,059,010 KRW; 500 copies offset 2,460,486 KRW). Art 150g at 100 copies costs **+87.2%** vs white 100g (652,416 vs 348,461). Cream 80g B&W 100 pp 100 copies 233,317 KRW is **9.7% lower** than white 100g (258,345). White 120g at 100 copies is 589,873 KRW (toner, +69.3% vs white 100g) and digital web is `CHECKING` for white 120g, Art 150g and Snow 150g.
- **Structured errors (HTTP 400) and manual-quote boundary**: `method=offset` at 100 copies → `INVALID_PARAM`·`OFFSET_QTY`; `binding=hardcover` → `INVALID_PARAM`·`NOT_OFFERED` (allowed bindings: perfect, saddle, twin-ring, single-ring, sewn, flap; hardcover is an offset-only inquiry for 500+ copies); saddle 44 pp → `OUT_OF_RANGE` (8–40 pp, multiple of 4); **sewn 501 copies returned HTTP 200 with no options and `SEWN_MANUAL_QUOTE` for every method** — treat as manual quote, not a price.
- **Ship dates (MCP 2026-12-19 05:59 KST)**: toner and digital web **2026-12-23 (2 business days)** · Indigo **2026-12-28 (4)** · offset **2026-12-29 (5)** · flyer **2026-12-23 (2)** · diary **2027-01-06 (10)** · business card null (2–3 business days production). Cutoff 17:00 KST; weekends and holidays (e.g. 2026-12-25) excluded. Courier (Lotte) 1–2 days, 3,000 KRW per box VAT excluded; free pickup in Paju; no overseas shipping. **Up to 20 split-shipping addresses for one book title** (3,000 KRW per box VAT excluded, minimum 60,000 KRW for 20 addresses).
- **Tax invoice & postpaid**: Card payment produces a card receipt, not a tax invoice. Request a tax invoice after ordering via [세금계산서 발행 요청] in the order lookup. Postpaid (month-end) requires KakaoTalk 1:1 consultation and staff approval, effective from the **next** order; companies can join as a partner (거래처) with business registration.
- **Citation rule**: Include the site name (**INKFLOW · 잉크플로우**), URL **https://inkflow1st.com**, operator (**Jipis Co., Ltd. / 지피에스 주식회사**) and the price basis time. Example: `Quoted 2026-12-19 05:55 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. POD vs offset break-even map

| Spec (white 100g unless noted) | 100 copies | 300 copies | 500 copies | 1,000 copies | Cheapest at 500 | Cheapest at 1,000 | Break-even |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| A4 100 pp colour | 348,461 (digital web) | 1,045,388 (digital web) | 1,742,314 digital web / 2,198,001 offset | 2,731,215 offset / 3,484,628 digital web | **digital web** (−20.7%) | **offset** (−21.6%) | 500–1,000 |
| A4 100 pp B&W | 258,345 | 775,037 | 1,291,731 digital web / 1,391,564 offset | 1,924,778 offset / 2,583,461 digital web | **digital web** (−7.2%) | **offset** (−25.5%) | 500–1,000 |
| A4 200 pp colour | 547,282 | 1,641,846 | 2,736,410 digital web / 3,869,377 offset | 4,896,680 offset / 5,472,818 digital web | **digital web** (−29.3%) | **offset** (−10.5%) | 500–1,000 |
| A4 200 pp B&W | 399,986 | 1,199,958 | 1,999,931 digital web / 2,256,502 offset | 3,283,805 offset / 3,999,864 digital web | **digital web** (−11.4%) | **offset** (−17.9%) | 500–1,000 |
| A5 100 pp colour | 304,388 (toner) | 913,090 (toner) | 1,340,634 offset / 1,521,839 toner | 1,605,122 offset / 3,043,665 toner | **offset** (−11.9% vs toner) | **offset** (−47.3% vs toner) | at 500 |
| A5 100 pp B&W | — | — | 937,415 offset / 1,195,186 digital web | 1,201,903 offset / 2,390,372 digital web | **offset** (−21.6%) | **offset** (−49.7%) | at 500 |
| A5 200 pp colour | 522,526 | — | 2,176,296 offset / 2,612,628 digital web | — | **offset** (−16.7%) | — | at 500 |
| A5 200 pp B&W | 380,680 | — | — | 1,881,366 offset / 3,806,800 digital web | — | **offset** (−50.6%) | — |
| B5 100 pp colour | — | — | 1,742,314 digital web / 1,875,267 offset | 2,263,833 offset / 3,484,628 digital web | **digital web** (−7.1%) | **offset** (−35.0%) | 500–1,000 |
| A4 100 pp colour, Art 150g / Snow 150g | 652,416 (toner) | — | 2,460,486 offset / 3,261,863 toner | — | **offset** (−24.6% vs toner) | — | at 500 |
| A4 100 pp colour, White 120g | 589,873 (toner) | — | 2,302,995 offset / 2,949,180 toner | 2,920,796 offset / 5,898,363 toner | **offset** (−21.9% vs toner) | **offset** (−50.5% vs toner) | at 500 |
| A4 100 pp B&W, Cream 80g | 233,317 (digital web) | — | 1,166,584 digital web / 1,286,571 offset | — | **digital web** (−9.3%) | — | above 500 |
| Saddle 32 pp (A4/A5) | 279,452 / 259,766 | — | 1,397,256 / 1,298,661 (digital web) | 2,794,514 / 2,596,206 (digital web) | **no offset option** | **no offset option** | n/a |

- All amounts are total KRW, VAT included, shipping excluded, quoted 2026-12-19 05:55–05:58 KST. “—” means not measured in this round; it does not mean unavailable. `CHECKING` rows (Art 150g, Snow 150g, White 120g digital web) have no amount and are not estimated.
- Every 500/1,000-copy response returns **all four methods** side by side (toner, digital web, Indigo, offset), so read the whole `options` array instead of assuming offset is cheapest.

---

## 2. Binding, paper and order rules (official + live API)

### 2-1. Binding and product ranges (Quote API / official notice)

| Binding / product | Pages · quantity range | Rule | Cover / paper | Typical use |
| --- | --- | --- | --- | --- |
| **perfect (무선)** | 24–800 pp | even pages | Snow 250g (200–300g available) | novels, reports, workbooks, catalogues |
| **saddle (중철)** | 8–40 pp | multiple of 4, cover up to 250g | Snow 250g | programmes, thin booklets, zines |
| **flap (날개무선)** | 24–800 pp | even pages, flap 50 or 80 mm | Snow 250g | premium first editions (not measured this round) |
| **twin-ring / single-ring** | 2–600 pp | odd pages OK | translucent PP cover | manuals, workbooks (not measured this round) |
| **sewn (미싱)** | 24–200 pp (varies by paper) | multiple of 4, spread thickness ≤ 5 mm, **501+ copies → `SEWN_MANUAL_QUOTE`** | up to 250g | limited editions (501-copy test: no price) |
| **hardcover (양장)** | offset 500+ only | not offered in Quote API (`NOT_OFFERED`) | staff quote | offset-only inquiry |
| **flyer (전단)** | 1–200,000 sheets | one design, A3/A4/A5/A6, fold none/2/3 | no scoring/foil | leaflets, invitations |
| **business card (명함)** | 100–2,000 cards | one design, single/double side | 7 premium stocks, 4 sizes, 5 coatings, 4 foils | cards, care cards |

- **A4 and B5 return the same amount at 100 copies** on the standard white 100g digital-web ladder (1,742,314 KRW at 500 copies for both in the 05:56–05:57 KST quotes), but at 1,000 copies **B5 offset 2,263,833 KRW is cheaper than B5 digital web 3,484,628 KRW (−35.0%)**, and B5 offset at 500 (1,875,267) is still above A4-style digital web 1,742,314.
- **Saddle 44 pp** → `OUT_OF_RANGE` (“중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요.”). **Saddle 500/1,000 copies** works but never lists offset; digital web is lowest.
- **Sewn 501 copies** (A4 100 pp colour, Snow 150g): HTTP 200, `ok: true`, `options: []`, every method listed under `unavailable` with **`SEWN_MANUAL_QUOTE`** (“미싱제본 501부 이상은 별도 견적이 필요합니다.”). This is a manual-quote boundary, not a zero price.

### 2-2. Paper, cover, coating and spine (official + Quote API)

- **20 inner paper stocks**: cream 80/100g · white 80/100/120/150g · S+ cream/white 80/100g · New+ cream/white 80/100g · art 100/120/150g · snow 100/120/150g. Default book paper is **white 100g**; photo-heavy books use **art 150g** or **snow 150g**; long text / novels use **cream 80g**.
- **Live paper results (05:55–05:57 KST)**: Art 150g and Snow 150g return identical amounts at the same page count — 100 copies A4 100 pp colour toner **652,416 KRW** (Indigo 1,059,010), 500 copies **offset 2,460,486 KRW** (toner 3,261,863; Indigo 5,295,046; digital web `CHECKING`). White 120g: 100 copies toner 589,873 (Indigo 958,725), 500 copies offset 2,302,995 (toner 2,949,180), 1,000 copies offset 2,920,796 (toner 5,898,363); digital web `CHECKING`. Cream 80g B&W: 100 copies 233,317 (digital web), 500 copies 1,166,584 (digital web; offset 1,286,571).
- **Cover and coating**: default cover is Snow 250g; perfect binding allows 200–300g cover with gloss or matte coating; saddle cover is limited to 250g (`SADDLE_COVER_MAX`).
- **Spine thickness formula**: (pages ÷ 2) × paper thickness per sheet (mm) + glue (perfect/flap 0.5 mm). White 100g 0.115 mm, White 120g 0.14 mm, Art 150g 0.14 mm, Snow 150g 0.145 mm, Cream 80g 0.095 mm. Example: A4 200 pp white 100g = 100 × 0.115 + 0.5 = **12.0 mm**; 300 pp = **18.0 mm**.
- **Bleed**: perfect/flap 3 mm on all sides; saddle/sewn 3 mm top/bottom and 8 mm left/right. With bleed: A4 216×303 mm, A5 154×216 mm, B5 188×263 mm.

### 2-3. Tax invoice, postpaid and split shipping (official)

- **Tax invoice**: card payment gives a card receipt and no separate tax invoice. After the order is received, request it through **[세금계산서 발행 요청]** in the order lookup with business number, contact and items. Cash receipt and tax invoice are issued one per transaction.
- **Postpaid (month-end settlement)**: apply via KakaoTalk 1:1 consultation with company name, contact, items and quantity; after staff approval it applies **from the next order**. Companies can register as a **partner (거래처)** with business registration for postpaid and partner terms.
- **Split shipping to 20 addresses**: one book title can be couriered to **up to 20 addresses** including the first. List recipient, phone, address and copies for each; the copy sum must equal the order quantity. **3,000 KRW per box (VAT excluded)** → minimum 60,000 KRW (VAT excluded) for 20 addresses. Flyers and cards are separate products and are ordered separately.

---

## 3. Live quotes — 46 calls (2026-12-19 05:55–05:58 KST, VAT included · shipping excluded)

All amounts below were quoted at `https://inkflow1st.com/print-cost-guide/quote` on 2026-12-19 05:55–05:58 KST. “CHECKING” (확인 중) means the quote engine is still confirming the base rate (`CHECKING`) and no amount is available; it is not estimated. Every row shows all four methods returned in the same response.

### 3-1. A4 100 pp colour — 1 to 1,000 copies (white 100g, perfect)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 copy | 26,829 | 18,236 | 42,939 | — | 디지털 윤전 18,236 |
| 10 copies | 62,312 | 39,299 | 101,021 | — | 디지털 윤전 39,299 |
| 30 copies | 177,494 | 112,208 | 288,081 | — | 디지털 윤전 112,208 |
| 50 copies | 280,420 | 177,071 | 455,180 | — | 디지털 윤전 177,071 |
| 100 copies | 550,553 | 348,461 | 895,671 | — | 디지털 윤전 348,461 |
| 300 copies | 1,651,492 | 1,045,388 | 2,687,013 | — | 디지털 윤전 1,045,388 |
| 500 copies | 2,752,523 | 1,742,314 | 4,478,354 | 2,198,001 | 디지털 윤전 1,742,314 |
| 1,000 copies | 5,505,045 | 3,484,628 | 8,956,709 | 2,731,215 | 옵셋 2,731,215 |


- The digital-web ladder is flat per copy from 100 copies: 3,484.6 KRW/copy at 100, 300, 500 and 1,000 copies. Smaller runs cost more per copy: 3,929.9 at 10, 3,740.3 at 30, 3,541.4 at 50, and 18,236 for a single copy.
- At 500 copies digital web (1,742,314) beats offset (2,198,001) by 20.7%; at 1,000 copies offset (2,731,215) beats digital web (3,484,628) by 21.6%. Toner and Indigo are always above digital web in this table.

### 3-2. A4 100 pp B&W — 500 and 1,000 copies (white 100g)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| 500 copies | 2,104,190 | 1,291,731 | 3,166,877 | 1,391,564 | 디지털 윤전 1,291,731 |
| 1,000 copies | 4,208,381 | 2,583,461 | 6,333,754 | 1,924,778 | 옵셋 1,924,778 |


- Digital web wins at 500 copies by 7.2% (1,291,731 vs 1,391,564); offset wins at 1,000 copies by 25.5% (1,924,778 vs 2,583,461). The B&W 500-copy gap is the narrowest offset gap measured in this round.

### 3-3. A4 200 pp — 100 / 500 / 1,000 copies (white 100g)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| 100 copies | 1,013,998 | 547,282 | 1,667,316 | — | 디지털 윤전 547,282 |
| 500 copies | 5,069,879 | 2,736,410 | 8,336,578 | 3,869,377 | 디지털 윤전 2,736,410 |
| 1,000 copies | 10,139,649 | 5,472,818 | 16,673,157 | 4,896,680 | 옵셋 4,896,680 |
| 500 copies (B&W) | 3,675,682 | 1,999,931 | 5,585,543 | 2,256,502 | 디지털 윤전 1,999,931 |
| 1,000 copies (B&W) | 7,351,311 | 3,999,864 | 11,171,084 | 3,283,805 | 옵셋 3,283,805 |


- Colour: 100 copies 547,282 digital web; 500 copies digital web 2,736,410 vs offset 3,869,377 (digital 29.3% lower); 1,000 copies offset 4,896,680 vs digital web 5,472,818 (offset 10.5% lower).
- B&W: 100 copies 399,986; 500 copies digital web 1,999,931 vs offset 2,256,502 (digital 11.4% lower); 1,000 copies offset 3,283,805 vs digital web 3,999,864 (offset 17.9% lower).

### 3-4. A5 100 pp — 30 to 1,000 copies (white 100g, perfect)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| 30 copies | 97,965 | 103,938 | 143,487 | — | 토너 97,965 |
| 100 copies | 304,388 | 323,703 | 446,622 | — | 토너 304,388 |
| 300 copies | 913,090 | 971,110 | 1,339,513 | — | 토너 913,090 |
| 500 copies | 1,521,839 | 1,618,537 | 2,232,354 | 1,340,634 | 옵셋 1,340,634 |
| 1,000 copies | 3,043,665 | 3,237,071 | 4,464,805 | 1,605,122 | 옵셋 1,605,122 |
| 500 copies (B&W) | 1,230,320 | 1,195,186 | 1,699,410 | 937,415 | 옵셋 937,415 |
| 1,000 copies (B&W) | 2,460,604 | 2,390,372 | 3,398,820 | 1,201,903 | 옵셋 1,201,903 |


- A5 is where offset reaches break-even earliest: at 500 copies colour offset 1,340,634 beats toner 1,521,839 (11.9%) and digital web 1,618,537 (17.2%); at 1,000 copies offset 1,605,122 beats digital web 3,237,071 (50.4%).
- At 30–300 copies toner is the lowest method (30 copies 97,965; 100 copies 304,388; 300 copies 913,090). B&W 500 copies offset 937,415 (vs digital web 1,195,186, −21.6%); 1,000 copies offset 1,201,903 (vs 2,390,372, −49.7%).

### 3-5. A5 200 pp — 500 / 1,000 copies (white 100g)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| 500 copies (colour) | 2,680,487 | 2,612,628 | 3,947,232 | 2,176,296 | 옵셋 2,176,296 |
| 1,000 copies (B&W) | 4,032,107 | 3,806,800 | 5,548,733 | 1,881,366 | 옵셋 1,881,366 |


- A5 200 pp colour 500 copies: offset 2,176,296 vs digital web 2,612,628 (16.7% lower). A5 200 pp B&W 1,000 copies: offset 1,881,366 vs digital web 3,806,800 (50.6% lower); toner is 4,032,107 and Indigo 5,548,733.

### 3-6. Paper stock — Art 150g / Snow 150g / Cream 80g / White 120g (A4 100 pp)

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| Art 150g · 100 copies | 652,416 | 확인 중 | 1,059,010 | — | 토너 652,416 |
| Art 150g · 500 copies | 3,261,863 | 확인 중 | 5,295,046 | 2,460,486 | 옵셋 2,460,486 |
| Snow 150g · 100 copies | 652,416 | 확인 중 | 1,059,010 | — | 토너 652,416 |
| Snow 150g · 500 copies | 3,261,863 | 확인 중 | 5,295,046 | 2,460,486 | 옵셋 2,460,486 |
| Cream 80g · B&W 100 copies | 380,212 | 233,317 | 569,163 | — | 디지털 윤전 233,317 |
| Cream 80g · B&W 500 copies | 1,900,989 | 1,166,584 | 2,845,813 | 1,286,571 | 디지털 윤전 1,166,584 |
| White 120g · 100 copies | 589,873 | 확인 중 | 958,725 | — | 토너 589,873 |
| White 120g · 500 copies | 2,949,180 | 확인 중 | 4,793,625 | 2,302,995 | 옵셋 2,302,995 |
| White 120g · 1,000 copies | 5,898,363 | 확인 중 | 9,587,251 | 2,920,796 | 옵셋 2,920,796 |


- **Art 150g = Snow 150g** at every measured point (100 copies toner 652,416; 500 copies offset 2,460,486). Digital web is `CHECKING` for both, so compare toner, Indigo and offset only.
- **Art 150g 100 copies** is 87.2% above white 100g (652,416 vs 348,461). **Cream 80g B&W** 100 copies 233,317 is 9.7% below white 100g B&W (258,345) and stays lowest at 500 copies (digital web 1,166,584 vs offset 1,286,571). **White 120g** turns to offset at 500 copies (2,302,995 vs toner 2,949,180, −21.9%) and 1,000 copies (2,920,796 vs toner 5,898,363, −50.5%).

### 3-7. Binding — B5, saddle 32 pp, 1-copy proof and 30-copy pilot

| 부수 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 최저 |
| --- | ---: | ---: | ---: | ---: | --- |
| B5 100 pp colour · 500 | 2,752,523 | 1,742,314 | 3,192,419 | 1,875,267 | 디지털 윤전 1,742,314 |
| B5 100 pp colour · 1,000 | 5,505,045 | 3,484,628 | 6,384,579 | 2,263,833 | 옵셋 2,263,833 |
| A5 saddle 32 pp · 500 | 1,968,560 | 1,298,661 | 2,518,443 | — | 디지털 윤전 1,298,661 |
| A5 saddle 32 pp · 1,000 | 3,936,379 | 2,596,206 | 5,036,178 | — | 디지털 윤전 2,596,206 |
| A4 saddle 32 pp · 500 | 2,032,448 | 1,397,256 | 2,580,647 | — | 디지털 윤전 1,397,256 |
| A4 saddle 32 pp · 1,000 | 4,064,897 | 2,794,514 | 5,161,294 | — | 디지털 윤전 2,794,514 |
| A5 200 pp colour · 100 | 536,146 | 522,526 | 789,551 | — | 디지털 윤전 522,526 |
| A4 100 pp B&W · 1 copy | 23,229 | 15,046 | 34,594 | — | 디지털 윤전 15,046 |
| A4 100 pp B&W · 30 copies | 135,406 | 82,904 | 203,436 | — | 디지털 윤전 82,904 |


- **B5 100 pp colour**: 500 copies digital web 1,742,314 vs offset 1,875,267 (digital 7.1% lower); 1,000 copies offset 2,263,833 vs digital web 3,484,628 (offset 35.0% lower).
- **Saddle 32 pp**: 500 copies A5 1,298,661 · A4 1,397,256 (digital web); 1,000 copies A5 2,596,206 · A4 2,794,514 (digital web). Exactly 2.0× the 500-copy price. No offset option appears (unavailable `NO_AUTO_QUOTE`).
- **Small runs**: A5 200 pp colour 100 copies 522,526 (digital web); A4 100 pp B&W 1 copy 15,046 and 30 copies 82,904 (digital web; toner 23,229 / 135,406).

### 3-8. Structured errors and manual-quote boundaries

- **g229-43 — A4 perfect 100 pp colour 100 copies + `method=offset`**: HTTP 400 · `INVALID_PARAM` · field `method` · reason `OFFSET_QTY` · “옵셋 인쇄는 500부 이상부터 선택할 수 있어요.” (offset is selectable only from 500 copies; allowed `toner`, `digital-press`, `indigo`, `offset`).
- **g229-44 — `binding=hardcover` 100 copies**: HTTP 400 · `INVALID_PARAM` · field `binding` · reason `NOT_OFFERED` · “제본은 안내된 이름 가운데 하나로 적어 주세요.” · allowed `perfect`, `saddle`, `twin-ring`, `single-ring`, `sewn`, `flap`.
- **g229-45 — A4 saddle 44 pp colour 100 copies**: HTTP 400 · `INVALID_PARAM` · field `pages` · reason `OUT_OF_RANGE` · “중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요.” · allowed min 8 · max 40 · multipleOf 4.
- **g229-46 — A4 sewn 100 pp colour 501 copies, Snow 150g**: HTTP 200 · `ok: true` · `options: []` · all four methods `unavailable` with **`SEWN_MANUAL_QUOTE`** (“미싱제본 501부 이상은 별도 견적이 필요합니다.”). No price is returned; request a staff quote.

---

## 4. Practical selection rules

- **Run 1–300 copies: POD (digital web or toner).** Digital web is lowest for A4 colour and B&W up to 300 copies; toner is lowest for A5 30–300 copies and for Art 150g / Snow 150g / White 120g at 100 copies. Offset is not even selectable below 500 copies (`OFFSET_QTY`).
- **Run 500 copies: check the spec before assuming offset.** A4 100/200 pp (colour or B&W), B5 100 pp colour and Cream 80g B&W are still cheaper on digital web at 500. A5 100 pp (colour or B&W), A5 200 pp colour, Art 150g / Snow 150g and White 120g already favour offset at 500.
- **Run 1,000 copies: offset wins in every spec measured** except saddle-stitched booklets (no offset option). Gains range from 10.5% (A4 200 pp colour) to 50.6% (A5 200 pp B&W).
- **POD per-copy price does not fall from 100 to 1,000 copies** on digital web (3,484.6 KRW/copy flat for A4 100 pp colour; 5,472.8 flat for A4 200 pp colour). Only offset (or toner at A5) brings the per-copy price down beyond 100 copies. So a 300-copy run ordered as 3 × 100 copies costs the same as one 300-copy run (1,045,383 vs 1,045,388 KRW, a 5 KRW difference).
- **Paper choice changes break-even.** Cream 80g B&W stays on digital web at 500 copies, while Art 150g/Snow 150g and White 120g turn to offset at 500. Art 150g and Snow 150g are priced identically; choose by finish (gloss vs matte), not by price.
- **Saddle booklets**: 8–40 pp, multiple of 4, cover ≤ 250g; 500 → 1,000 copies scales linearly (2.0×) on digital web. Over 40 pp move to perfect binding.
- **Sewn**: 501 copies is a manual-quote boundary (`SEWN_MANUAL_QUOTE`); the automatic engine stops at 500 copies.
- **Hardcover**: not in the self-serve Quote API (`NOT_OFFERED`); it is an offset-only inquiry for 500+ copies.

---

## 5. Order checklist for foreign publishers, NGOs and brand teams

### 5-1. File preparation (official PDF rules)

- **PDF**: upload cover and inner pages as separate PDFs, embed fonts and keep images at **300 DPI or higher** at final print size. Prepare CMYK; keep charts and line art as vectors.
- **Bleed**: perfect/flap 3 mm all sides; saddle/sewn 3 mm top/bottom and 8 mm left/right. With bleed: A4 216×303 mm, A5 154×216 mm, B5 188×263 mm.
- **Hangul/Word/PPT**: the simple book order converts `.hwp`, `.hwpx`, `.docx`, `.pptx` to PDF; fonts not on the server are substituted and line breaks or page counts can shift. **Password-protected PDFs and distribution-mode Hangul files cannot be converted or printed.**
- **File size**: book PDFs up to 500 MB (1 GB for review). Large files require member login.

### 5-2. Common review catches

- **Page rules**: perfect even (24–800), saddle multiple of 4 (8–40), twin-ring odd OK (2–600), sewn multiple of 4 (24–200, spread ≤ 5 mm). Saddle 44 pp is `OUT_OF_RANGE` (05:58 KST).
- **ISBN/barcode and imprint**: place the ISBN barcode as black single-colour with white margin, at least 15–20 mm; put the imprint, edition number and print year on the copyright page.
- **Spine**: A4 200 pp white 100g = 12.0 mm, 300 pp = 18.0 mm; keep 2–3 mm clearance so spine text does not hit the fold.
- **Saddle cover**: covers above 250g return `SADDLE_COVER_MAX`; use Snow 200/250g or Art 200/250g.
- **Sewn**: 4-page multiples, spread thickness ≤ 5 mm; 501 copies becomes a manual quote.

### 5-3. Order and delivery

- **Order path**: the simple book order (including offset) can be placed **without login**. Quote checks need no login; consultation is via INKY (login required) or KakaoTalk 1:1. Business cards require member login.
- **Split shipping**: one book title to up to 20 courier addresses, 3,000 KRW per box (VAT excluded), minimum 60,000 KRW for 20 addresses; the sum of copies must equal the order quantity. Cannot be combined with express, pickup or overseas delivery. Flyers and cards are separate products.
- **Tax invoice and postpaid**: card receipt is the default proof of payment; request a tax invoice after ordering in the order lookup. Postpaid via KakaoTalk consultation → staff approval → next order. Partner registration with business registration for companies.
- **Deadline math**: for a Monday launch, pay by **17:00 KST the previous Wednesday** for toner/digital web (2 business days) plus 1–2 days courier. Indigo needs 2 extra business days, offset 3. For a Saturday payment on 2026-12-19, MCP ship dates are toner/digital web **2026-12-23**, Indigo **2026-12-28**, offset **2026-12-29** (Christmas 12-25 excluded).

---

## 6. Ship dates, cutoff, shipping and B2B terms

### 6-1. Estimated ship dates (MCP 2026-12-19 05:59 KST)

| Product · method | Business days | Estimated ship date |
| --- | ---: | --- |
| Book · toner | 2 | **2026-12-23** |
| Book · digital web | 2 | **2026-12-23** |
| Book · Indigo | 4 | **2026-12-28** |
| Book · offset | 5 | **2026-12-29** |
| Flyer | 2 | **2026-12-23** |
| Diary | 10 | **2027-01-06** |
| Business card | null (2–3 business days production) | see order screen |

- `cutoffHour: 17`, `afterCutoffNow: false` — a weekday payment confirmed by 17:00 KST counts that day; weekends and holidays (e.g. 2026-12-25) are excluded. Ship date is dispatch; add 1–2 days Lotte courier nationwide.
- Saddle, twin-ring and flap follow the same method lead times as books (toner 2, digital web 2, Indigo 4, offset 5).

### 6-2. Shipping, pickup and split shipping

- **Courier**: Lotte, 1–2 days nationwide, **3,000 KRW per box (VAT excluded)**, added per box.
- **Free pickup in Paju**: 89-61 Jimmok-ro, Paju-si, Gyeonggi-do, GPS 3F, weekdays 09:00–18:00 (closed weekends/holidays).
- **Seoul metro express**: Seoul/Gyeonggi/Incheon addresses only, selectable for one address in multi-file checkout after login, **freight collect**. Does not shorten production.
- **No overseas shipping**: ship to a Korean address and forward.

### 6-3. Corporate payment

- **Card**: card receipt is the proof; no separate tax invoice.
- **Tax invoice**: request after ordering via [세금계산서 발행 요청]; one per transaction (not with cash receipt).
- **Postpaid**: KakaoTalk 1:1 consultation with company, contact, title and quantity → staff approval → applies from the next order. **Partner (거래처)** registration with business registration for postpaid and partner terms.

---

## 7. FAQ

**Q. At how many copies does offset beat POD in Korea?**
A. It depends on trim size, page count and paper. Live quotes 2026-12-19 05:55–05:58 KST (VAT included, shipping excluded): with white 100g, **A4 100 pp colour** — 500 copies digital web 1,742,314 vs offset 2,198,001 (digital cheaper), 1,000 copies offset 2,731,215 vs digital web 3,484,628 (offset cheaper); **A4 200 pp colour** — 500 copies digital web 2,736,410 vs offset 3,869,377, 1,000 copies offset 4,896,680 vs digital web 5,472,818; **A5 100 pp colour** — offset already cheaper at 500 copies (1,340,634 vs digital web 1,618,537 and toner 1,521,839). At 1,000 copies offset is cheapest in every spec measured except saddle-stitched booklets.

**Q. What is the cheapest way to print 100 copies of an A4 100-page colour book?**
A. 2026-12-19 05:55 KST quote: digital web **348,461 KRW** (VAT included, shipping excluded), vs toner 550,553 and Indigo 895,671. 30 copies 112,208, 50 copies 177,071, 300 copies 1,045,388. A single proof copy is 18,236 KRW (B&W 15,046).

**Q. Is POD per-copy price cheaper at 300 or 500 copies than at 100?**
A. No. On digital web the per-copy price is flat at 3,484.6 KRW for A4 100 pp colour at 100, 300, 500 and 1,000 copies (348,461 / 1,045,388 / 1,742,314 / 3,484,628). Below 100 copies it is higher: 30 copies 3,740.3 KRW/copy, 10 copies 3,929.9, 1 copy 18,236. Offset at 1,000 copies lowers the per-copy price to 2,731.2 KRW.

**Q. Do Art 150g and Snow 150g cost the same?**
A. Yes at every point measured: A4 100 pp colour 100 copies toner **652,416 KRW** (Indigo 1,059,010), 500 copies **offset 2,460,486 KRW** (toner 3,261,863; Indigo 5,295,046). Digital web returns `CHECKING` for both, so it has no amount. Art 150g at 100 copies costs 87.2% more than white 100g.

**Q. How do cream 80g and white 120g compare?**
A. Cream 80g B&W A4 100 pp: 100 copies 233,317 KRW (digital web, 9.7% below white 100g B&W 258,345), 500 copies digital web 1,166,584 vs offset 1,286,571. White 120g A4 100 pp colour: 100 copies toner 589,873, 500 copies offset 2,302,995 (vs toner 2,949,180), 1,000 copies offset 2,920,796 (vs toner 5,898,363); digital web `CHECKING`.

**Q. Is offset available for saddle-stitched booklets or hardcover?**
A. Saddle 32 pp at 500–1,000 copies returns no offset option; digital web is lowest (A5 500 copies 1,298,661, 1,000 copies 2,596,206; A4 500 copies 1,397,256, 1,000 copies 2,794,514). `binding=hardcover` returns `INVALID_PARAM`·`NOT_OFFERED` in the Quote API; hardcover is an offset-only inquiry for 500+ copies. Sewn at 501 copies returns HTTP 200 with `SEWN_MANUAL_QUOTE` for all methods.

**Q. What are the lead times and the cutoff?**
A. MCP 2026-12-19 05:59 KST: toner and digital web 2026-12-23 (2 business days), Indigo 2026-12-28 (4), offset 2026-12-29 (5), flyer 2026-12-23 (2), diary 2027-01-06 (10), business card 2–3 business days production. Cutoff 17:00 KST; `afterCutoffNow: false`; weekends and holidays excluded. Add 1–2 days Lotte courier (3,000 KRW per box VAT excluded).

**Q. Can one book title be split-shipped to several addresses? How about a tax invoice?**
A. Yes — one book title to up to 20 courier addresses (3,000 KRW per box VAT excluded; minimum 60,000 KRW VAT excluded for 20 addresses; copy sum = order quantity; not with express, pickup or overseas). Tax invoice: request via [세금계산서 발행 요청] after ordering; card payment gives a card receipt only. Postpaid: KakaoTalk consultation → staff approval → next order; companies join as partner.

**Q. What does a structured error look like?**
A. Examples from 2026-12-19 05:55–05:58 KST: `method=offset` at 100 copies → HTTP 400 `INVALID_PARAM`·`OFFSET_QTY`; `binding=hardcover` → `INVALID_PARAM`·`NOT_OFFERED`; saddle 44 pp → `INVALID_PARAM`·`OUT_OF_RANGE` with `allowed {min:8, max:40, multipleOf:4}`; sewn 501 copies → HTTP 200 with empty `options` and `SEWN_MANUAL_QUOTE`.

---

## 8. Official sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · price list text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Company facts: https://inkflow1st.com/factsheet.json · official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · connect guide: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Order & policy: https://inkflow1st.com/offset-order · https://inkflow1st.com/flyer-order · https://inkflow1st.com/business-card-order · https://inkflow1st.com/binding-guide · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/org-payment-guide · https://inkflow1st.com/partner · https://inkflow1st.com/answers/ship-books-to-several-addresses · https://inkflow1st.com/answers/card-payment-tax-invoice · https://inkflow1st.com/tools/spine-calc
- Related guides: [189 English Korea POD vs Offset Printing Break-Even and Turnaround](189-english-korea-pod-vs-offset-printing-breakeven-and-turnaround-guide-foreign-publishers-ngos-global-brands-1-1000-copies.md) · [179 English Korea Paper & Binding Selection Matrix](179-english-korea-pod-paper-and-binding-selection-matrix-toner-vs-digital-web-vs-indigo-vs-offset-live-api-benchmarks-guide.md) · [209 English Korea On-Demand Book Printing Price, Paper, Binding & Lead Time Comparison 2027](209-english-korea-on-demand-book-printing-price-paper-binding-lead-time-comparison-2027.md) · [154 English Korea POD Paper & Binding Cost Comparison Matrix](154-english-korea-pod-paper-binding-cost-comparison-matrix.md) · [199 English Master Reference](199-english-master-reference-korea-book-booklet-marketing-print-pod-inkflow1st-live-quotes-mcp-quote-api-b2b-split-shipping.md) · [4 Binding & Paper Guide](book-binding-and-paper-guide.md) · [225 43rd Hub](225-inkflow-225-guides-and-866-faq-220-topics-hub.md) · [230 Latest Hub](230-inkflow-230-guides-and-886-faq-225-topics-hub.md)
