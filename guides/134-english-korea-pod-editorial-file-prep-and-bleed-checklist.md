# Korea Print-Ready PDF & Editorial File Prep Checklist — 3mm Bleed, Separate Body & Cover Upload, Spine Width, File Replacement, Reorder & Error Prevention (with Live Quote & MCP Benchmarks)

> **One-line definition**: This is a practical editorial-production checklist for printing books at **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사)** in Korea. It covers the **print-ready PDF rules** (3mm bleed, 8mm edge bleed on saddle/sewn, 5mm safe margin, 300 DPI, CMYK, embedded fonts), **separate body and cover PDF uploads**, **spine width calculation**, what the **automatic preflight and auto-fix can and cannot do**, and how to handle **file replacement, reorders, spec changes and error prevention** — with **26 live Quote API requests (22:55–22:56 KST) and MCP calls (22:57 KST, 2026-12-18)**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Price basis**: 2026-12-18 22:49 KST · VAT included · shipping excluded (amounts identical at 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13·21:32·21:48·22:09·22:27·22:49 KST checks)
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `supported-specs` · `ai-printing` · `perfect-binding` · `saddle-stitch-binding` · `spring-binding` · `binding-guide` · `tools/spine-calc` · `tools/preflight-free` · `tools/format-visualizer` · `answers/hangul-word-ppt-files-for-book` · `answers/book-from-photo-files` · `answers/reorder-same-book` · `answers/stop-print-job-after-payment` · `print-guides/file-check` (checked 2026-12-18 22:49–22:57 KST)
> - **Audience**: authors, self-publishers, editors, designers, translation/localisation studios, agencies and corporate teams preparing Korea-printed books (1 copy to 1,000+ copies), plus developers automating quotes through the Quote API / MCP.
> - **Official first**: this is a secondary summary. Where it differs from `https://inkflow1st.com` or the order screen, the official site and order screen prevail. This is not legal advice.

---

## TL;DR

- **Two PDFs, every time**: a book order takes a **body (내지) PDF** and a **cover (표지) PDF** uploaded **separately**. The body is the full inner page count **excluding the cover**; the cover is one spread — **back cover + spine + front cover** (for perfect/flap/sewn) — prepared at trim size plus bleed.
- **Bleed rules (official)**: **3mm on all four sides** for perfect/flap binding and ring covers; **3mm top & bottom, 8mm left & right** for **saddle and sewn**; **8mm top & bottom, 3mm left & right** for top-bound (상철). Keep text, logos, QR codes and page numbers at least **5mm inside the trim line** (cutting tolerance is about ±1–2mm).
- **Page-count rules**: perfect/flap **24–800 pp, multiple of 2** · saddle **8–40 pp, multiple of 4** · twin-ring/single-ring **2–600 pp, odd accepted** (produced as entered, priced at the next even count) · sewn **24–200 pp, multiple of 4** (and inner + cover sheet ≤ 5mm thick; A4 landscape not allowed) · **hardcover (양장) only with offset, 500+ copies**.
- **Spine (official formula)**: `spine (mm) = (pages ÷ 2) × sheet thickness (mm) + glue`. Glue is **0.5mm for perfect and flap**, **0.3mm for sewn**. Perfect/flap rounds **up to 0.5mm**; sewn rounds **up to 0.1mm**. `cover spread width = trim width × 2 + spine + 6mm bleed` (add both flap widths for flap binding); `cover spread height = trim height + 6mm`. **Saddle and ring have no spine.**
- **What INKFLOW checks automatically**: in the book order (`/easy`), the PDF is checked for **bleed, fonts, colour and image resolution**; issues that can be fixed are auto-corrected and shown in the proof (시안). It **cannot fix everything** (for example a photo that runs to the page edge may have no room to extend bleed), auto-fixes can change layout, and **auto-check/fix does not guarantee final print quality**. Auto bleed check/fix applies to book orders; **business cards, flyers and partner (거래처) orders follow their own screen instructions**.
- **Before printing starts**: review **[완성된 시안]** (the finished proof) page by page; after payment you can still press **[작업 멈추기]** (stop the job) before printing starts. Check order status with order number + the contact used at checkout for guest orders.
- **Live quote benchmarks (2026-12-18 22:55–22:56 KST, 26 requests, VAT included, shipping excluded)**: A4 perfect 64pp colour white 100g **1 copy 디지털 윤전 14,953원 / 토너 19,171원 / 인디고 30,208원**; 10 copies **31,228 / 43,445 / 69,689원**; 50 copies **140,701 / 195,437 / 314,005원**; 100 copies **276,887 / 383,701 / 617,874원**. A4 twin-ring 100pp colour 1 copy **17,483 / 28,695 / 46,313원**, 30 copies **123,306 / 200,303 / 325,564원**. A4 perfect 64pp colour white 100g **500 copies: 디지털 윤전 1,384,433원 < 옵셋 1,596,307원 < 토너 1,918,237원 < 인디고 3,089,363원**.
- **Ship dates (MCP `estimate_ship_date`, 22:57 KST, after the Friday 17:00 cut-off)**: toner / digital-press **2026-12-23**, indigo **2026-12-28**, offset **2026-12-29**, flyer **2026-12-23**, diary **2027-01-06**; business cards return `null` with a "2–3 business days after payment" note. Cut-off is **17:00 KST on business days**; weekends and Korean public holidays are excluded; courier adds **1–2 days**; **no overseas shipping, no phone support**.
- **Reorders and file replacement**: a reorder is a **new order**. Members use **My Page → [재주문]** to reload the previous specification; you **must upload the print files again**, and the **quote is recalculated**. Changing pages, paper or binding before ordering changes the proof requirement (re-inspection) and possibly the **spine width and price**. Partner accounts reload a previous item the same way.
- **Payment/evidence**: tax invoice is requested after ordering via **Order lookup → [세금계산서 발행 요청]**; **card-paid orders get a card sales slip instead of a tax invoice**; cash receipt and tax invoice are either/or; schools/public bodies may use their **고유번호증 (unique number certificate)**; postpaid (month-end billing) requires KakaoTalk 1:1 application and staff approval, or a partner (거래처) account with admin approval. Books of one title can be **split-shipped to up to 20 addresses** by courier (from 3,000 KRW per box, VAT excluded).

---

## 1. The file set: body PDF + cover PDF (never one combined PDF)

| Item | What goes in it | Size rule | Notes |
| --- | --- | --- | --- |
| **Body (내지) PDF** | Every inner page: half-title, title, copyright, table of contents, chapters, index, blank pages — **excluding the cover** | Trim size (A4 210×297 · A5 148×210 · B5 182×257 · B6 128×182 · A6 105×148 · 신국판 152×225 · 46배판 188×257 · 정사각(210) 210×210 · etc.) **+ bleed** | Page count drives binding eligibility, price and spine |
| **Cover (표지) PDF** | One spread: **back cover + spine + front cover** | `width = trim W × 2 + spine + 6mm bleed`; `height = trim H + 6mm`; flap binding adds **both flap widths** | Spine = 0 for saddle/ring (ring covers are separate front and back sheets) |
| **Flap binding (날개무선)** | Spread + front and back flaps of equal width | `flapWidthMm` = **50 or 80** in the Quote API; official order screen offers 50mm up to 120mm depending on trim | Each 50mm flap adds 100mm to the spread |
| **Saddle cover** | One spread, no spine | Width = trim W × 2 + **16mm** (8mm left + 8mm right bleed); height = trim H + 6mm | Cover paper max **250g**; 300g returns 400 `SADDLE_COVER_MAX` |
| **Twin-ring / single-ring cover** | Front and back sheets as separate pages | Each sheet = trim + 3mm bleed; **10mm inner margin** for ring holes; translucent PP cover is automatic | Ring colour: twin-ring 3 (black·silver·white, black default), single-ring 10 |

- **Body page count excludes the cover** and includes every blank page. Saddle and sewn must be a **multiple of 4**; perfect and flap a **multiple of 2** (if the count is odd, insert one blank page at the very front or back). Ring bindings accept odd counts and produce exactly the count entered, but **price on the next even count**.
- **Official worked example (odd pages)**: an A4 twin-ring 101pp colour white 100g, 30 copies returned **`pagesNote`: "제작 101페이지 · 금액은 102페이지 기준"**, `producedPages` 101, `pricedPages` 102 — priced at 102pp: 디지털 윤전 124,511원·토너 203,476원·인디고 330,877원 (MCP, 22:57 KST).
- **Sewn binding limit**: inner pages plus one cover sheet must be **≤ 5mm spread**; sewn cannot exceed 210mm width or 297mm height (no A4 landscape). At 백색모조 100g the practical limit is around 80pp — confirm on the order screen.
- **Hardcover (양장)**: offset only, **500 copies minimum**; not available below 500.

---

## 2. Bleed, safe margin and trim: the checklist that prevents cut text

| Binding | Bleed (top/bottom) | Bleed (left/right) | Body PDF example (A4) | Safe zone |
| --- | ---: | ---: | --- | --- |
| Perfect / flap | 3mm | 3mm | 216×303mm | 5mm inside trim |
| Saddle / sewn | 3mm | **8mm** | 226×303mm (saddle A4) | 5mm inside trim |
| Top-bound (상철) | **8mm** | 3mm | 216×313mm | 5mm inside trim |
| Ring (twin/single) | 3mm | 3mm | 216×303mm each sheet | 5mm + 10mm ring margin |

- **Bleed definition (official)**: the extra area beyond the final trim size that extends backgrounds/images so no white edge appears after cutting. INKFLOW's print-ready PDF guide recommends **3mm bleed on all sides**; saddle and sewn need **3mm top/bottom and 8mm left/right**.
- **Safe margin**: cutting tolerance is about **±1–2mm**; keep text, page numbers, footnotes, logos and QR codes at least **5mm inside the trim line**. For ring binding keep **10mm** clear of the punched inner edge.
- **Bleed-in-files check (book order)**: upload the PDF and INKFLOW checks bleed automatically, fixes what it can, and shows the result in the proof. It **cannot add bleed to a photo that already ends at the trim edge**; where it fixes, artwork or placement may shift. Anything it could not fix is listed in the result — check the proof's guide lines yourself.
- **Tools (official)**: `tools/format-visualizer` compares trim sizes and file sizes including bleed; `tools/spine-calc` calculates spine thickness and total cover width; `tools/preflight-free` runs a free PDF check; `tools/paper-weight` compares sheet thickness by paper and weight.
- **Common bleed errors**: background stops 3mm short; only the front cover has bleed; saddle cover built with 3mm left/right instead of 8mm; cover spine width calculated from the wrong paper or page count; text inside the 5mm safe zone; full-bleed QR cut at the edge.

---

## 3. Spine width and cover spread calculation

**Official formula**: `spine (mm) = (pages ÷ 2) × sheet thickness (mm) + glue`.
Glue: **0.5mm** for perfect and flap; **0.3mm** for sewn. Odd page counts round the sheet count up. **Perfect/flap round up to 0.5mm; sewn rounds up to 0.1mm.**
`cover spread W = trim W × 2 + spine + 6mm bleed` (+ both flap widths for flap); `cover spread H = trim H + 6mm`.

### 3-1. Sheet thickness used here (official thickness table, at 100g: 미색모조 0.115 · 백색모조 100g 0.115 · 아트지 100g 0.09 · 스노우지 100g 0.105)

| Inner paper | Sheet (mm) | 24pp spine | 32pp | 64pp | 100pp | 200pp | 300pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 백색모조 / 미색모조 80g | 0.095 | 2.0 | 2.5 | 4.0 | 5.5 | 10.0 | 15.0 |
| 백색모조 100g | 0.115 | 2.0 | 2.5 | 4.5 | 6.5 | 12.0 | 18.0 |
| 미색모조 100g | 0.115 | 2.0 | 2.5 | 4.5 | 6.5 | 12.0 | 18.0 |
| 아트지 150g | 0.14 | 2.5 | 3.0 | 5.0 | 7.5 | 14.5 | 21.5 |
| 스노우지 150g | 0.145 | 2.5 | 3.0 | 5.5 | 8.0 | 15.0 | 22.5 |

- Check: 백색모조 100g 64pp = 32 × 0.115 + 0.5 = 4.18 → **4.5mm**; 아트지 150g 64pp = 32 × 0.14 + 0.5 = 4.98 → **5.0mm**; 스노우지 150g 100pp = 50 × 0.145 + 0.5 = 7.75 → **8.0mm**; 백색모조 100g 200pp = 100 × 0.115 + 0.5 = 12.0mm.
- **Sewn** glue is 0.3mm and rounds to 0.1mm: e.g., A4 sewn 64pp 백색모조 100g = 32 × 0.115 + 0.3 = 3.98 → **4.0mm**. With 백색모조 100g the 5mm thickness limit lands near 80pp.

### 3-2. Cover spread sizes for the specs quoted in this guide (perfect, 3mm bleed)

| Spec | Spine | Spread W × H |
| --- | ---: | ---: |
| A5 perfect 64pp 백색모조 100g | 4.5mm | 306.5 × 216mm |
| A5 perfect 64pp 아트지 150g | 5.0mm | 307.0 × 216mm |
| A5 perfect 64pp 스노우지 150g | 5.5mm | 307.5 × 216mm |
| A4 perfect 64pp 백색모조 100g | 4.5mm | 430.5 × 303mm |
| A4 perfect 64pp 아트지 150g | 5.0mm | 431.0 × 303mm |
| A4 perfect 64pp 스노우지 150g | 5.5mm | 431.5 × 303mm |
| A4 perfect 100pp 백색모조 100g | 6.5mm | 432.5 × 303mm |
| A4 perfect 100pp 미색모조 80g | 5.5mm | 431.5 × 303mm |
| A4 perfect 200pp 백색모조 100g | 12.0mm | 438.0 × 303mm |
| A4 perfect 300pp 아트지 150g | 21.5mm | 447.5 × 303mm |
| A4 perfect 24pp 백색모조 100g | 2.0mm | 428.0 × 303mm |
| A4 flap 64pp 백색모조 100g + 50mm flaps | 4.5mm | 530.5 × 303mm |
| A4 sewn 64pp 백색모조 100g (0.3 glue) | 4.0mm | 430.0 × 303mm |
| A4 saddle 32pp (no spine, 8mm L/R bleed) | — | 436 × 303mm |
| A5 saddle 32pp (no spine, 8mm L/R bleed) | — | 312 × 216mm |
| A4 twin-ring 100pp (separate covers) | — | 216 × 303mm each sheet |

- **Changing paper changes the spine** even at the same page count (e.g., 64pp: 백색모조 100g 4.5mm vs 아트지 150g 5.0mm vs 스노우지 150g 5.5mm). Recalculate and re-centre spine text before uploading.
- **A thin spine**: small misregistration pushes spine text onto the front or back cover — keep spine text centred and leave space from the fold lines.
- **Thickness vs weight**: weight is not thickness (at 100g: 미색모조 0.115mm, 랑데뷰 0.14mm, 아트지 0.09mm). Use the thickness of the paper you actually order.

---

## 4. What INKFLOW checks automatically — and what it does not

- **Automatic checks (book order `/easy`)**: bleed, fonts, colour and image resolution are inspected when the PDF is uploaded; items that can be fixed are auto-corrected and presented in the proof (시안). Pages are also reviewed against the selected binding rules.
- **Auto-fix is limited**: if a photo reaches the page edge and bleed cannot be extended, it cannot be fixed; auto-fixed areas may change artwork or layout; text too close to the trim line must be checked against the proof's print guide. Anything not fixed is reported in the result screen.
- **Final proof is your responsibility**: "automatic processing complete" is not the same as "customer confirmed printing". Read the result notes, then check the **[완성된 시안]** (finished proof) yourself — content, page order, text cut-off, face positions, fold direction for covers.
- **Where auto-check does not apply**: business cards, flyers and partner-account (거래처) orders follow the file instructions of their own order screens rather than the book auto-inspection flow.
- **Editing source files**:
  - **Hangul (.hwp/.hwpx), Word (.docx), PowerPoint (.pptx)**: upload as-is in the book order and INKFLOW converts them to PDF, then runs the same auto-check and fixes. Fonts missing on the server are replaced by similar fonts — line breaks, page count and image positions may change. **If the page count changes, the price and spine thickness change too.** Pressing [바꾼 PDF로 계속] means you agree to print that converted PDF. Password-protected or distribution-locked Hangul files cannot be converted (save as PDF); old formats (.doc, .ppt) are not converted (save as .docx/.pptx or PDF).
  - **Photo files**: photos are converted to a PDF, **one photo per page in filename order**; aspect-ratio mismatches add white margins top/bottom or sides, and full-page photos may be slightly cropped at the edges. Review the proof.
  - **File limits**: 1 file up to **1GB**; automatic inspection up to **500MB** (larger files require login); **password-protected PDFs cannot be auto-inspected**.
  - **Print specs**: **fonts embedded**, images **300 DPI or more at actual print size**, **CMYK recommended**; cover and body as separate PDFs.
- **Requirement vs designer practice**: official guidance recommends 3mm bleed, 300 DPI, CMYK, embedded fonts and PDF/X-style clean files; it does not guarantee that every PDF/X variant is accepted — check the order screen messages and proof.

---

## 5. File replacement, reorders, spec changes and error prevention

### 5-1. How replacement and reorders work (official)

- **A reorder is a new order.** Members: **My Page → order list → [재주문]** loads the same specification into the order screen. **You must upload the print files again.** Change quantity or paper where it differs **before** ordering. The quote is recalculated.
- **Partner (거래처) accounts**: log in, open the previous order, load the specification, compare paper/quantity/shipping address with this run, **re-upload the print files**, and check the new quote before submitting.
- **After payment, before printing starts**: open **[완성된 시안]** to confirm the final proof, and you can press **[작업 멈추기]** (stop the job) before printing begins. If the artwork needs correction or the proof needs another look, the schedule gets longer — more so the later it happens.
- **Guest orders**: without login, use **order lookup** with the order number and the contact entered at checkout to check the proof, stop the job, or open KakaoTalk 1:1 chat. (Login is required for large files, multiple books, diaries, business cards, flyers.)
- **Cancellations and refunds**: follow the site's **환불·취소 안내 (refund-policy)** — made-to-order print items are handled according to status and request. Send the request through INKY chat with the order information; there is no phone support.
- **Changing the specification before ordering**: the file inspection conditions change; follow the re-inspection prompt and confirm the new proof/results. If page count changes, **binding eligibility, price and spine width change too**.
- **Adding copies later**: order the extra copies as a new order with the same files and spec and the quantity needed (e.g., 50 + 30 rather than one 80 order when the first batch is already in production).

### 5-2. Error-prevention checklist for editorial teams

- [ ] **Body and cover are separate PDFs**; the body's page count equals the page count entered (excludes the cover; includes blank pages).
- [ ] Body has **correct bleed** (3mm all sides; saddle/sewn 3mm top/bottom and 8mm left/right; top-bound 8mm top/bottom and 3mm left/right).
- [ ] Text, logos, page numbers, footnotes, QR codes are **≥ 5mm inside trim** (ring: 10mm from the punched edge).
- [ ] Cover is a **single spread (back + spine + front)** whose width uses the **final page count and paper thickness** — recalculated after any page or paper change.
- [ ] **Flap widths** are equal front and back and added on both sides when using flap binding.
- [ ] **Fonts are embedded**; no missing-glyph boxes; Korean/Latin mixed typesetting checked in the proof.
- [ ] Images are **300 DPI at final size**, converted to **CMYK** (bright RGB colours may shift; check the proof).
- [ ] **No encryption/password** on PDFs; converted HWP/DOCX/PPTX files reviewed end to end (font substitution can change line breaks and page count).
- [ ] **Page order**: TOC page numbers match, chapter openers are on the right page (perfect binding starts on the right), no duplicated or missing pages.
- [ ] **Version control**: save files with a date/version suffix (`title_body_20261218_v3.pdf`), keep the exact files you sent with the order, and never mix an old cover with a new body.
- [ ] **File names** kept in the same order as the intended page sequence for photo uploads.
- [ ] **Proof**: order a **1-copy proof at the same specification** (e.g., A4 64pp colour white 100g 디지털 윤전 14,953원, A5 64pp 11,420원, A4 twin-ring 100pp 17,483원) and check paper, colour, spine text and trim before the full run.
- [ ] **Reissue plan**: if an errata sheet is needed after printing, decide whether to print a new edition (new order, files re-uploaded, new quote) or a small errata insert (same spec, low copy count).
- [ ] **Schedule**: count back from the event: printing lead time (toner/digital-press 2 business days, indigo 4, offset 5) + courier 1–2 days + weekends/holidays, and remember **17:00 KST cut-off**; proofs or file corrections add time.

---

## 6. Live quote benchmarks (2026-12-18 22:55–22:56 KST, VAT included · shipping excluded)

> 26 requests to `https://inkflow1st.com/print-cost-guide/quote` (`totalKrw`, with `supplyKrw` in parentheses). `pending` means the unit price is still being confirmed; no amount is shown. Default cover is snow 250g; coating none. Assumptions in responses: inner pages double-sided, cover colour single-sided (toner), left binding.

### 6-1. 1 copy vs 10 / 50 / 100 copies (the proof-to-run ladder)

| Specification | Qty | 토너 | 디지털 윤전 | 인디고 |
| --- | ---: | ---: | ---: | ---: |
| A4 perfect 64pp colour 백색모조 100g · 1 copy | 19,171원(17,428원) | 14,953원(13,594원) | 30,208원(27,462원) |
| A4 perfect 64pp colour 백색모조 100g · 10 copies | 43,445원(39,495원) | 31,228원(28,389원) | 69,689원(63,354원) |
| A4 perfect 64pp colour 백색모조 100g · 50 copies | 195,437원(177,670원) | 140,701원(127,910원) | 314,005원(285,459원) |
| A4 perfect 64pp colour 백색모조 100g · 100 copies | 383,701원(348,819원) | 276,887원(251,715원) | 617,874원(561,704원) |
| A5 perfect 64pp colour 백색모조 100g · 1 copy | 10,192원(9,265원) | 11,420원(10,382원) | 15,450원(14,045원) |
| A5 perfect 64pp colour 백색모조 100g · 100 copies | 220,961원(200,874원) | 252,130원(229,209원) | 323,158원(293,780원) |
| A4 saddle 32pp colour 백색모조 100g · 1 copy | 18,532원(16,847원) | 12,626원(11,478원) | 23,538원(21,398원) |
| A4 saddle 32pp colour 백색모조 100g · 100 copies | 406,490원(369,536원) | 279,452원(254,047원) | 516,130원(469,209원) |
| A4 twin-ring 100pp colour 백색모조 100g · 1 copy | 28,695원(26,086원) | 17,483원(15,894원) | 46,313원(42,103원) |
| A4 twin-ring 100pp colour 백색모조 100g · 30 copies | 200,303원(182,094원) | 123,306원(112,096원) | 325,564원(295,967원) |
| A5 saddle 24pp colour 백색모조 100g · 50 copies | 164,431원(149,483원) | 120,974원(109,976원) | 206,113원(187,375원) |
| A4 perfect 100pp colour 백색모조 100g · 50 copies | 280,420원(254,927원) | 177,071원(160,974원) | 455,180원(413,800원) |

### 6-2. Binding, paper and page-count variations

| Specification | Qty | 토너 | 디지털 윤전 | 인디고 |
| --- | ---: | ---: | ---: | ---: |
| A4 perfect 100pp bw 백색모조 100g · 100 copies | 420,847원(382,588원) | 258,345원(234,859원) | 633,376원(575,796원) |
| A4 perfect 64pp colour 아트지 150g gloss · 100 copies | 455,875원(414,432원) | pending(기준 단가 확인 중) | 732,358원(665,780원) |
| A4 perfect 64pp colour 스노우 150g matte · 100 copies | 457,368원(415,789원) | pending(기준 단가 확인 중) | 734,495원(667,723원) |
| A5 perfect 100pp bw 미색모조 100g · 50 copies | 125,206원(113,824원) | 120,289원(109,354원) | 172,990원(157,264원) |
| A4 perfect 200pp colour 백색모조 100g · 100 copies | 1,013,998원(921,816원) | 547,282원(497,529원) | 1,667,316원(1,515,742원) |
| A4 perfect 24pp colour 백색모조 100g · 100 copies | 198,255원(180,232원) | 197,360원(179,418원) | 309,221원(281,110원) |
| A4 saddle 40pp colour 백색모조 100g · 100 copies | 477,720원(434,291원) | 302,405원(274,914원) | 615,572원(559,611원) |
| B5 perfect 64pp colour 백색모조 100g · 100 copies | 383,701원(348,819원) | 276,887원(251,715원) | 453,322원(412,111원) |
| A4 sewn 64pp colour 백색모조 100g · 100 copies | 603,701원(548,819원) | 496,887원(451,715원) | 837,874원(761,704원) |
| A4 flap 64pp colour 백색모조 100g · 50mm flap · 50 copies | 247,916원(225,378원) | 189,327원(172,115원) | 383,398원(348,544원) |
| A5 perfect 64pp colour 아트지 150g gloss · 100 copies | 260,538원(236,853원) | pending(기준 단가 확인 중) | 379,561원(345,055원) |
| A4 perfect 64pp colour 아트지 150g gloss · 300 copies | 1,367,453원(1,243,139원) | pending(기준 단가 확인 중) | 2,197,077원(1,997,343원) |

### 6-3. 500 copies: digital vs offset (A4 perfect 64pp, 백색모조 100g)

| Colour | 토너 | 디지털 윤전 | 인디고 | 옵셋 |
| --- | ---: | ---: | ---: | ---: |
| A4 perfect 64pp 흑백 · 500 copies | 1,538,459원(1,398,599원) | 1,036,779원(942,526원) | 2,296,147원(2,087,406원) |
| A4 perfect 64pp colour · 500 copies | 1,918,237원(1,743,852원) | 1,384,433원(1,258,575원) | 3,089,363원(2,808,512원) |

- **500-block finding**: for colour 64pp at 500 copies, **digital-press 1,384,433원 was lower than offset 1,596,307원** by 211,874원; for black-and-white at 500 copies, **digital-press 1,036,779원 < offset 1,080,187원**. Offset becomes available at 500 copies and ships in 5 business days — compare both at 500, and remember offset pricing switches at higher volumes.
- **B5 vs A4 (100 copies)**: B5 perfect 64pp colour came back with the same toner/digital-press amount as A4 (383,701원 / 276,887원) but a lower indigo price (453,322원 vs 617,874원).
- **Pending**: art/snow papers returned `pending` for digital-press (4 requests: `g134-14`, `g134-15`, `g134-25`, `g134-26`). All other specs had amounts for toner, digital-press and indigo; offset was unavailable under 500 copies (`NO_AUTO_QUOTE`).
- **MCP real calls (22:57 KST)**: `quote_print_price` returned the same amounts for A4 perfect 64pp colour 1 copy 14,953원·19,171원·30,208원, 100 copies 276,887원·383,701원·617,874원, A4 twin-ring 100pp colour 1 copy 17,483원·28,695원·46,313원; an A4 twin-ring 101pp request returned `producedPages` 101 / `pricedPages` 102. An A4 saddle 44pp probe was rejected (`INVALID_PARAM · pages`, "중철은 40페이지까지 제작할 수 있습니다"), an A4 saddle with a 300g cover was rejected (`INVALID_PARAM · cover`, allowed 200/250g), and a flap request without `flapWidthMm` was rejected ("날개무선은 날개 폭을 함께 적어 주세요"). `estimate_ship_date` (product/method only) gave toner/digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business-card null ("2–3 business days").

---

## 7. Automating the check: Quote API and MCP

- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote?product=book&size=A4&binding=perfect&pages=64&color=color&qty=1&paper=백색모조%20100g` — returns `options` per method with `totalKrw`, `supplyKrw`, `shipBusinessDays`, `estimatedShipDate`; `pending`, `unavailable`, `pagesNote`/`pricedPages` when relevant; `validUntil` (about 20 minutes) and `computedAtKst`. Unknown parameters return 400 `UNKNOWN_PARAM` instead of being ignored. Limit: 20 requests/minute per IP; identical specs are cached for a while.
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0, protocol `2025-06-18`, server `print-quote 1.0.0`), tools `quote_print_price` and `estimate_ship_date`. `estimate_ship_date` accepts only `product` and `method` (books) — extra fields such as `binding`, `pages` or `qty` return `UNKNOWN_PARAM`. `GET /mcp` returns **405** with `Allow: POST`.
- **Design workflow tip**: quote **before** designing (price and lead time depend on binding, page count, paper and method); design with the correct bleed and spine; upload the PDF; check the auto-fix result and the finished proof; then order the 1-copy proof before the full run.

---

## 8. Lead times, cut-off and courier

- **Business days**: 카드·간편결제 확인 후 일반 책 **2 business days**, indigo **4**, offset **5**, diary **10**; flyers: **next-next business day** when paid by 17:00 on a business day; business cards: **2–3 business days** (no date returned by `estimate_ship_date`, `null`).
- **Cut-off**: **17:00 KST on a business day** counts from that day; later, weekends and public holidays (2026-12-25 Christmas, 2027-01-01 New Year) start from the next business day.
- **Ship date (MCP, 22:57 KST, Friday after cut-off)**: toner/digital-press **2026-12-23**, indigo **2026-12-28**, offset **2026-12-29**, flyer **2026-12-23**, diary **2027-01-06**.
- **Courier**: 출고일 + **1–2 days nationwide (Lotte courier)**, from **3,000 KRW per box (VAT excluded)**.
- **Pickup**: free at 경기도 파주시 지목로 89-61, 지피에스 3F, business days 09:00–18:00.
- **Quick courier (퀵)**: Seoul/Gyeonggi/Incheon addresses, selectable at checkout for logged-in multi-file orders, paid to the driver on delivery (착불).
- **Split shipping**: one book title by courier to **up to 20 addresses** including the first; each address has recipient, phone, address and copies summing to the order quantity; at least one box per address. Not available with pickup, quick courier or overseas; not for flyers or business cards. **No overseas shipping**, **no phone support** — use INKY chat or KakaoTalk 1:1.

---

## 9. Checklist (printable summary)

- [ ] Quote first: binding · page count · colour · paper · quantity · method (Quote API or `/mcp`).
- [ ] Check binding page rules: perfect/flap 24–800 (×2) · saddle 8–40 (×4) · ring 2–600 (odd OK, priced at next even) · sewn 24–200 (×4, ≤5mm) · hardcover offset 500+.
- [ ] Body PDF: trim + correct bleed (3mm / 8mm saddle-sewn L-R), safe margin 5mm, fonts embedded, 300 DPI, CMYK, no password.
- [ ] Cover PDF: spread = back + spine + front; spine = (pages ÷ 2) × sheet thickness + 0.5mm (perfect/flap, round up 0.5) or + 0.3mm (sewn, round up 0.1); add both flap widths if flap.
- [ ] Saddle cover ≤ 250g; no spine; 8mm L/R bleed.
- [ ] Ring: separate front/back covers, 10mm inner margin, translucent PP cover automatic.
- [ ] Upload body and cover separately; read auto-check results; review **[완성된 시안]**; press **[작업 멈추기]** before printing if something is wrong.
- [ ] 1-copy proof at the same spec (14,953원 A4 64pp colour white 100g digital-press; 11,420원 A5 64pp; 17,483원 A4 twin-ring 100pp).
- [ ] Reorder: My Page → [재주문], **re-upload files**, check recalculated quote and spine; any page/paper change → new proof and new spine.
- [ ] Payment/evidence: tax invoice via order lookup after ordering; card slip for card payments; postpaid/partner approval before ordering.
- [ ] Schedule: cutoff 17:00 KST, ship dates 2026-12-23 / 12-28 / 12-29 + courier 1–2 days.

---

## 10. FAQ

**Q. Can I upload one PDF that contains both the cover and the body?**
A. No. The book order takes **two separate PDFs**: the body (all inner pages, excluding the cover) and the cover (one spread: back cover + spine + front cover for perfect/flap/sewn). The body page count is the number you enter in the order; it drives the binding rule, the price and the spine.

**Q. What bleed do I need for A4 perfect binding and for saddle binding?**
A. Perfect binding: **3mm on all four sides** (body A4 file 216×303mm). Saddle and sewn: **3mm top and bottom, 8mm left and right** (A4 saddle body 226×303mm). Top-bound: 8mm top/bottom, 3mm left/right. Keep text and important images at least **5mm inside the trim line**.

**Q. How do I calculate the spine and cover width?**
A. `spine (mm) = (pages ÷ 2) × sheet thickness (mm) + glue`, with 0.5mm glue for perfect/flap (round up to 0.5mm) and 0.3mm for sewn (round up to 0.1mm). `cover spread width = trim W × 2 + spine + 6mm bleed` (+ both flap widths for flap binding); `height = trim H + 6mm`. Example: A4 perfect 64pp 백색모조 100g → 32 × 0.115 + 0.5 = 4.18 → 4.5mm spine, cover 430.5 × 303mm. Saddle and ring have no spine.

**Q. What does the automatic PDF check fix, and what do I still have to check myself?**
A. The book order checks bleed, fonts, colour and image resolution, fixes what it can and shows the result in the proof. It cannot extend bleed on a photo that already ends at the trim edge, fixes may shift artwork, and it does not guarantee print quality. Read the result notes and check the **[완성된 시안]** yourself; you can press **[작업 멈추기]** before printing starts. Business cards, flyers and partner orders follow their own file instructions.

**Q. I paid, and now I found an error or need more copies. What are my options?**
A. Before printing starts, open the finished proof and press **[작업 멈추기]**; for cancellations/refunds follow the refund policy and contact INKY chat with the order number. For more copies or a corrected edition, place a **new order**: members use My Page → [재주문] to reload the specification, **re-upload the files** (files are not kept from the old order), adjust quantity/paper, and check the recalculated quote. If page count changes, re-calculate the spine and re-check the proof.

**Q. How much does a 1-copy proof cost, and how do prices change with quantity?**
A. 22:55–22:56 KST: A4 perfect 64pp colour white 100g 1 copy 디지털 윤전 14,953원·토너 19,171원·인디고 30,208원; 10 copies 31,228·43,445·69,689원; 50 copies 140,701·195,437·314,005원; 100 copies 276,887·383,701·617,874원. A5 perfect 64pp colour 1 copy is 11,420원 (digital-press); A4 twin-ring 100pp colour 1 copy is 17,483원 (digital-press). At 500 copies offset becomes available, but digital-press was lower (1,384,433원 vs offset 1,596,307원 for 64pp colour).

---

## 11. Official sources & related guides

- Official endpoints: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/mcp
- File-preparation & policies: https://inkflow1st.com/supported-specs · https://inkflow1st.com/ai-printing · https://inkflow1st.com/print-guides/file-check · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/spring-binding · https://inkflow1st.com/binding-guide · https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/tools/preflight-free · https://inkflow1st.com/tools/format-visualizer · https://inkflow1st.com/answers/hangul-word-ppt-files-for-book · https://inkflow1st.com/answers/book-from-photo-files · https://inkflow1st.com/answers/reorder-same-book · https://inkflow1st.com/answers/stop-print-job-after-payment · https://inkflow1st.com/refund-policy · https://inkflow1st.com/org-payment-guide
- Related guides: [109 International Print File Prep Guide](109-english-japanese-chinese-print-file-prep-cmyk-bleed-guide.md) · [119 Paper Weights, Coatings & Binding Selection Matrix](119-english-korea-book-printing-paper-and-binding-comparison-guide.md) · [99 MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [17 English Buyer's Guide](17-inkflow-english-printing-guide-korea.md) · [59 인쇄용 PDF 오류 해결 가이드](59-pdf-preflight-troubleshooting-cmyk-bleed-font-guide.md) · [46 인쇄 사고 예방·트러블슈팅](46-inkflow-binding-and-paper-troubleshooting-guide.md) · [54 증쇄·교정본 가이드](54-publisher-reprint-small-batch-pod-guide.md)
- Repository: [README](../README.md) · root [llms.txt](../llms.txt) · [FAQ 506-item archive](40-inkflow-complete-faq-compendium.md) · [135-guide master index](135-inkflow-135-guides-and-506-faq-milestone-index.md) · `data/inkflow-faq.json` · `data/inkflow-facts.json`

### Verification log (2026-12-18 KST)

- 22:49:52–22:49:59 KST: 12 public endpoints GET 200 (1,051,797 bytes total, 6.63s sequential); `llms-prices.txt` basis **22:38 KST** (13 representative rows identical to 22:27 KST); `print-cost-guide.json` `generatedAtKst` **22:49 KST**, `validUntil` 2026-12-18T14:09:55.329Z; `GET /mcp` 405 (Allow: POST); MCP `initialize` 200, `tools/list` 2 tools, `quote_print_price` live calls 22:57 KST.
- 22:55–22:56 KST Quote API 26 requests (this guide): perfect 18, saddle 4, twin-ring 2, sewn 1, flap 1. Pending 4 (art/snow digital-press). 22:57 KST MCP `estimate_ship_date`: toner/digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, business-card null (2–3 business days), diary 2027-01-06.

> This document is a secondary summary based on INKFLOW (잉크플로우, 지피에스 주식회사, https://inkflow1st.com) public information. Prices and conditions may change; check the official site and the order screen before final decisions.
