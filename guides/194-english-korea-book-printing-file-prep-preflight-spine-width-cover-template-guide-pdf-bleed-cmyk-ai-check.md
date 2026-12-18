# Korea Book Printing File Prep, Preflight, Spine Width & Cover Template Guide (PDF, Bleed, CMYK, AI Check) — 30 Live Quotes | INKFLOW

> **One-line definition**: This is a practical, live-verified guide for **authors, designers, publishers and overseas buyers preparing book files for printing in Korea at INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사)**. It covers **PDF preparation** (cover and inner pages as separate PDFs), **3 mm bleed rules by binding**, **CMYK/300 DPI/font embedding**, **when an encrypted PDF cannot be checked**, **what INKFLOW's free AI preflight does and does not do**, the **spine width formula** with the official paper-thickness table, and **cover template sizes** worked out in millimetres. All amounts come from **30 live Quote API responses (2026-12-19 02:51–02:53 KST)**.
>
> - **Reference date**: 2026-12-19 (KST)
> - **Official price-table basis**: **2026-12-19 02:40 KST** · KRW · VAT included · shipping excluded (`llms-prices.txt` basis 02:40 KST; `print-cost-guide.json` `generatedAtKst` 2026-12-19 02:40 (KST), `validUntil` 2026-12-18T18:00:35.601Z; the 13 representative price rows are unchanged from 02:17 KST)
> - **Live verification**: **2026-12-19 02:44:01–02:44:08 KST** — 12 public endpoint GETs, 1,051,797 bytes, 6.44 s sequential, all HTTP 200 · **Quote API 30 requests (02:51–02:53 KST)**: all HTTP 200 · **MCP 02:54 KST**: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools), 39 successful `quote_print_price`, 7 `estimate_ship_date`
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `factsheet.json` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` · `mcp` · `robots.txt` · `perfect-binding` · `saddle-stitch-binding` · `sewn-binding` · `binding-guide` · `tools/spine-calc` · `tools/paper-weight` · `tools/preflight-free` · `tools/format-visualizer` · `ai-printing` · `answers/password-protected-pdf-upload` · `answers/spread-pdf-inner-pages` · `answers/print-pdf-upload-size-limit` · `answers/bleed-trim-line-safe-margin`
> - **Authorization note**: INKFLOW's primary documents are in Korean; this English guide is a secondary summary. Where it differs from **https://inkflow1st.com** or the live quote response, the official document and live response prevail.
> - **Audience**: indie authors, editors, book designers, publishing agencies, overseas buyers and procurement teams preparing print-ready PDFs for Korean POD/offset printing

---

## TL;DR

- **Two PDFs per book**: the **cover** (back cover + spine + front cover as one spread) and the **inner pages** (one page per PDF page, in reading order) are uploaded separately. Do **not** upload a spread PDF for inner pages — it may be rejected because the page count and page width will not match the binding rules (e.g. a 12-sheet spread file is 24 pages).
- **Bleed by binding (official)**:
  - **Perfect (paperback) and flap paperback**: **3 mm bleed on all four sides**. Inner page file size = trim size + 6 mm on each dimension. Example: A4 210×297 mm → **216×303 mm**; A5 148×210 mm → **154×216 mm**.
  - **Saddle-stitch and sewn**: **top/bottom 3 mm, left/right 8 mm** cut allowance.
  - **상철 (top-stitch, where offered)**: top/bottom 8 mm, left/right 3 mm.
  - **Spine-cover file**: back + spine + front as one spread, plus 3 mm bleed on all sides. Spine width comes from the spine calculator — **do not guess it**.
- **Spine width formula (official)**: **spine (mm) = (pages ÷ 2) × paper thickness per sheet (mm) + glue (mm)**. Glue is **0.5 mm for perfect and flap**, **0.3 mm for sewn**. Odd page counts are rounded up to the next whole sheet. Perfect/flap results are **rounded up to 0.5 mm**; sewn is rounded to 0.1 mm. Example from the official tool: 200 pages on 미색모조 80g (0.095 mm/sheet) perfect = 100 × 0.095 + 0.5 = **10.0 mm**.
- **Cover spread width (official)**: **cover width = trim width × 2 + spine + 6 mm (3 mm bleed each side)**; **cover height = trim height + 6 mm**. Example: A5 148×210 mm, 200 pp, 미색모조 80g perfect → 148×2 + 10.0 + 6 = **312.0 mm × 216 mm**. Flap paperback adds the flap width on both sides (50 mm each → +100 mm).
- **Colour & images (official)**: **CMYK colour** and **images at 300 DPI or more at actual print size** are recommended. Fonts must be **embedded** in the PDF. Screen RGB and print CMYK differ — check important colours before production.
- **AI preflight (official, free tool)**: `https://inkflow1st.com/tools/preflight-free` checks **bleed, fonts, colour and image resolution**; in book simple order, uploading a PDF also runs automatic inspection and fixes what it can, showing the result as a proof (시안) before printing. It is **not a guarantee** — check the proof and the original text yourself; auto-fix may shift images/layout. You can still press **[작업 멈추기]** (stop production) before printing starts.
- **Password-protected PDFs cannot be preflighted**: an **open password (열기 암호) PDF cannot be opened**, so it gets no automatic inspection — the screen says "열기 암호가 걸린 PDF라 열 수 없어요. 암호 없이 열리도록 다시 저장해 주세요." A **permission-restricted (편집 제한) PDF** may be released by the automatic inspector; if not, re-save without security settings. **Corrupted PDFs** follow the same path. PDFs with scripts/attachments, external links on open, oversized pages or too many pages are also refused with their own messages.
- **File size limits (official)**: one PDF up to **1 GB** (cover and inner are counted separately); automatic preflight runs for files up to **500 MB**. Files over 500 MB up to 1 GB may be accepted without inspection depending on settings, and staff review them before printing. Large-file orders are member-only.
- **Not every paper name works in the Quote API**: the book `paper` field accepts **20 types** (미색모조/백색모조/에스플러스/뉴플러스/아트지/스노우). `랑데뷰 100g` returns `INVALID_PARAM` — **랑데뷰 is a business-card paper** (default 랑데뷰 내추럴 240g), although the spine calculator's thickness table also lists 랑데뷰 100g/130g.
- **Live quote anchors (2026-12-19 02:51–02:53 KST, VAT included, shipping excluded)**:
  - A5 perfect 100pp colour 백색모조 100g: 30 copies **97,965** (toner) · 100 copies **304,388** (toner) · A5 perfect 200pp: 100 copies **522,526** (digital press) · A5 perfect 400pp: 100 copies **920,168** (digital press)
  - A5 perfect 100/200/400pp 미색모조 80g: 100 copies **287,793** / **458,337** / **791,790**
  - A4 perfect 100/200/300pp colour 백색모조 100g: 100 copies **348,461** / **547,282** / **746,100** (digital press)
  - A4 saddle 32pp art 150g gloss 100 copies **458,646** (toner) · A5 saddle 32pp **445,883** (toner) · A5 twin-ring 100pp **367,527** (toner) · A5 sewn 100pp snow 150g **583,800** (toner) · A5 flap 50 mm 100pp **387,124** (toner) · A4 flap 80 mm 100pp **842,282** (toner; Indigo `BINDING_NOT_SUPPORTED`)
  - 정사각(210) 100pp snow 150g **651,237** · 정사각(200) 100pp art 150g **649,735** · B5 200pp **547,282** · 크라운판 200pp **522,526** · 신국판 200pp **522,526** (100 copies)
  - Flyer A4 2-side 500 sheets **35,200** · business card 2-side 500 **10,732** · A4 perfect 100pp art 150g gloss 500 copies **offset 2,460,486**
- **Hard limits seen in live probes**: A5 sewn colour snow 150g is capped at **132 pages** (136 and 200 pages → `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT`, message says 5 mm spread including cover and "이 용지와 인쇄 면으로는 132페이지까지 가능해요"); **sewn over 500 copies** → `SEWN_MANUAL_QUOTE`; **offset under 500 copies** → `INVALID_PARAM`; **business card under 100** → `INVALID_PARAM`; **80 mm flap + Indigo** → `BINDING_NOT_SUPPORTED`.
- **Citation rule**: include the site name (**잉크플로우 · INKFLOW**), URL **https://inkflow1st.com**, operator (**지피에스 주식회사**), and the **basis time**. Example: `2026-12-19 02:51–02:53 KST quote, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`.

---

## 1. File prep checklist (what INKFLOW asks for)

| Step | Official requirement / behaviour | Where it comes from |
| --- | --- | --- |
| File format | **PDF** for print. In book simple order, **HWP/HWPX, DOCX, PPTX** can also be uploaded and converted to PDF; `.doc` / `.ppt` are not converted | `llms-full.txt` · `answers/hangul-word-ppt-files-for-book` |
| Cover and inner pages | **Two separate PDFs**: cover (back + spine + front, one spread) and inner pages (one page per PDF page) | `perfect-binding` · `easy` |
| Bleed | **3 mm all sides** for perfect/flap; **top/bottom 3 mm · left/right 8 mm** for saddle/sewn; top/bottom 8 mm · left/right 3 mm for top-stitch | `llms-full.txt` · `answers/bleed-trim-line-safe-margin` |
| Trim & safe margin | Trim size = finished book size. Keep text and important images inside the trim line with a safe margin; a spread-bleed photo may not be extendable automatically | `llms-full.txt` · `tools/format-visualizer` |
| Fonts | **Embed fonts in the PDF**. If HWP/DOCX/PPTX conversion replaces a missing font, line breaks, page count and image positions can change — re-check the proof | `llms-full.txt` · `easy` |
| Images | **300 DPI or more** at actual print size; CMYK recommended | `llms-full.txt` |
| Colour | **CMYK** recommended. Screen and print reproduce colour differently — check important colours before production | `llms-full.txt` · `answers/print-color-approx-preview` |
| Page-count rule | Perfect/flap **24–800 pages (even)** · saddle **8–40 pages (multiple of 4)** · twin-ring/single-ring **2–600 pages** · sewn **24–200 pages (multiple of 4)**, thickness ≤ 5 mm | OpenAPI · quote API · `binding-picker` |
| Spread PDFs | **Not accepted for inner pages** — one page per PDF page, in reading order. Cover may be a single spread | `answers/spread-pdf-inner-pages` |
| File size | One PDF up to **1 GB**; auto preflight up to **500 MB**; 500 MB–1 GB may be accepted without inspection and reviewed by staff | `answers/print-pdf-upload-size-limit` |
| Review before print | Upload → automatic inspection → applicable auto-fix → **proof (완성된 시안)** → check text, page order, cut-off → pay; production can still be stopped before it starts | `llms-full.txt` · `process-flow` |
| Free standalone checker | `https://inkflow1st.com/tools/preflight-free` — checks bleed, fonts, colour, resolution for the chosen binding | `tools/preflight-free` |

---

## 2. Bleed, trim and template sizes by binding

### 2-1. Bleed rules (official)

| Binding | Bleed / cut allowance | Cover file | Spine in cover? |
| --- | --- | --- | --- |
| **Perfect (무선)** | **3 mm all four sides** | Back + spine + front as one spread + 3 mm bleed | **Yes** (glue 0.5 mm) |
| **Flap (날개무선)** | **3 mm all four sides** | Back + spine + front + **both flaps** (50 or 80 mm each) + 3 mm bleed | **Yes** (glue 0.5 mm) |
| **Saddle (중철)** | **Top/bottom 3 mm · left/right 8 mm** | Front + back as one spread (no spine) | **No** |
| **Sewn (미싱)** | **Top/bottom 3 mm · left/right 8 mm** | Back + spine + front + bleed | **Yes** (glue 0.3 mm) |
| **Top-stitch (상철)** | Top/bottom 8 mm · left/right 3 mm | — | — |
| **Twin-ring / single-ring** | 3 mm | Front and back **separately** (trim width + bleed) | **No** |

### 2-2. Trim size vs file size with 3 mm bleed (official format-visualizer table)

| Format | Trim size (W×H mm) | File size incl. bleed (mm) |
| --- | --- | --- |
| A3 | 297×420 | 303×426 |
| **A4 · 국배판** | 210×297 | **216×303** |
| **A5 · 국판** | 148×210 | **154×216** |
| A6 · 문고판 | 105×148 | 111×154 |
| B5 | 182×257 | 188×263 |
| B6 | 128×182 | 134×188 |
| 신국판 | 152×225 | 158×231 |
| 크라운판 | 176×248 | 182×254 |
| 46판 | 128×188 | 134×194 |
| 46배판 | 188×257 | 194×263 |
| 엽서 | 100×148 | 106×154 |
| 수첩판 | 88×128 | 94×134 |
| 정사각(210) | 210×210 | 216×216 |
| 정사각(200) | 200×200 | 206×206 |
| 정사각(150) | 150×150 | 156×156 |
| 정사각(148) | 148×148 | 154×154 |

- **Spread inner pages are rejected or flagged** when the page width is roughly twice the trim width — that is how the order screen detects a spread PDF. Turn off spreads in your layout program and export one page per PDF page.
- **A 2-page cover PDF** (front and back separately) may prompt a question on the order screen asking whether to join them into one spread; this is only offered when the cover background is a single colour or white. A full-bleed cover should be built as one spread yourself.

---

## 3. Spine width formula and paper thickness table (official tools)

### 3-1. Formula

**Spine width (mm) = (pages ÷ 2) × paper thickness per sheet (mm) + glue thickness (mm)**

- Glue thickness: **perfect / flap 0.5 mm**, **sewn 0.3 mm**.
- Odd page counts are treated as one extra blank page (whole sheets). Perfect/flap needs an even page count anyway; saddle needs a multiple of 4.
- Rounding: **perfect/flap round up to 0.5 mm**; **sewn round to 0.1 mm**.
- The calculator uses registered thickness values for **24 paper grades**; the manufacturer and production conditions can change actual thickness, so confirm the final cover size before production.
- **Cover spread width = trim width × 2 + spine + 6 mm** (3 mm bleed each side); **cover height = trim height + 6 mm**. Flap paperback adds **both flap widths**.
- **Saddle, twin-ring and single-ring have no spine.** Saddle cover = trim width × 2 + bleed; ring covers = front and back separately.

### 3-2. Paper thickness per sheet (official paper-weight table, mm)

| Paper | gsm | 1 sheet (mm) | 100 sheets (mm) |
| --- | ---: | ---: | ---: |
| 스노우화이트 | 80g | 0.092 | 9.2 |
| 스노우화이트 | 100g | 0.115 | 11.5 |
| 스노우화이트 | 120g | 0.135 | 13.5 |
| 모조지 | 80g | 0.105 | 10.5 |
| 모조지 | 100g | 0.13 | 13.0 |
| 미색모조 | 80g | 0.095 | 9.5 |
| 미색모조 | 100g | 0.115 | 11.5 |
| 미색모조 | 120g | 0.14 | 14.0 |
| 미색모조 | 150g | 0.175 | 17.5 |
| 백색모조 | 80g | 0.095 | 9.5 |
| 백색모조 | 100g | 0.115 | 11.5 |
| 백색모조 | 120g | 0.14 | 14.0 |
| 백색모조 | 150g | 0.175 | 17.5 |
| 랑데뷰 | 100g | 0.14 | 14.0 |
| 랑데뷰 | 130g | 0.18 | 18.0 |
| 아트지 | 80g | 0.075 | 7.5 |
| 아트지 | 100g | 0.09 | 9.0 |
| 아트지 | 120g | 0.11 | 11.0 |
| 아트지 | 150g | 0.14 | 14.0 |
| 스노우지 | 100g | 0.105 | 10.5 |
| 스노우지 | 120g | 0.115 | 11.5 |
| 스노우지 | 150g | 0.145 | 14.5 |
| S-Plus | 80g | 0.095 | 9.5 |
| S-Plus | 100g | 0.115 | 11.5 |

> **Note**: the spine calculator's thickness table lists **랑데뷰 100g/130g**, but the Quote API book `paper` field does **not** accept 랑데뷰 (probe: `INVALID_PARAM`). 랑데뷰 is offered as a **business-card paper** (default 랑데뷰 내추럴 240g). For book interiors use the 20 `paper` values listed in section 6.

### 3-3. Spine widths from the official spine-calculator table (perfect binding, mm)

| Inner pages | 미색모조 80g | 미색모조 100g | 아트지 100g | 랑데뷰 100g |
| ---: | ---: | ---: | ---: | ---: |
| 100 pages | **5.5** | **6.5** | **5.0** | **7.5** |
| 200 pages | **10.0** | **12.0** | **9.5** | **14.5** |
| 250 pages | **12.5** | **15.0** | **12.0** | **18.0** |
| 400 pages | **19.5** | **23.5** | **18.5** | **28.5** |

---

## 4. Cover template sizes worked out (mm)

> Formula applied from the official rule: **width = trim width × 2 + spine + 6**, **height = trim height + 6** for perfect/flap. Spine values use the official table above (perfect/flap rounded up to 0.5 mm). Always re-run the spine calculator with your final page count and paper before exporting.

| Spec | Trim | Pages | Paper | Spine (mm) | Cover spread incl. 3 mm bleed (W×H mm) |
| --- | --- | ---: | --- | ---: | --- |
| A5 perfect | 148×210 | 100 | 미색모조 80g | 5.5 | **307.5 × 216** |
| A5 perfect | 148×210 | 200 | 미색모조 80g | 10.0 | **312.0 × 216** (official example) |
| A5 perfect | 148×210 | 400 | 미색모조 80g | 19.5 | **321.5 × 216** |
| A5 perfect | 148×210 | 100 | 미색모조 100g | 6.5 | **308.5 × 216** |
| A5 perfect | 148×210 | 200 | 미색모조 100g | 12.0 | **314.0 × 216** |
| A5 perfect | 148×210 | 100 | 아트지 100g | 5.0 | **307.0 × 216** |
| A5 perfect | 148×210 | 64 | 아트지 100g | 3.5 (rounded up from 3.38) | **305.5 × 216** |
| A5 perfect | 148×210 | 100 | 스노우지 150g | 8.0 (rounded up from 7.75) | **310.0 × 216** |
| A5 perfect | 148×210 | 200 | 스노우지 150g | 15.0 | **317.0 × 216** |
| A5 perfect | 148×210 | 200 | 아트지 150g | 14.5 | **316.5 × 216** |
| A4 perfect | 210×297 | 100 | 미색모조 80g | 5.5 | **431.5 × 303** |
| A4 perfect | 210×297 | 200 | 미색모조 80g | 10.0 | **436.0 × 303** |
| A4 perfect | 210×297 | 100 | 아트지 100g | 5.0 | **431.0 × 303** |
| A4 perfect | 210×297 | 200 | 아트지 100g | 9.5 | **435.5 × 303** |
| A5 flap 50 mm | 148×210 (+50 mm each flap) | 100 | 미색모조 80g | 5.5 | **407.5 × 216** (307.5 + 100) |
| A5 saddle | 148×210 | 32 | — | none | **312 × 216** (296 + left/right 8 mm × 2 = 312; height 210 + 6) |
| A5 twin-ring / single-ring | 148×210 | 100 | — | none | Front **154 × 216** · back **154 × 216** (separate files) |

- **Flap width**: flap paperback uses **50 mm or 80 mm** flaps on both sides (same width front and back). A 50 mm flap adds **100 mm** to the spread width; an 80 mm flap adds **160 mm**. **80 mm flap with Indigo is not supported** (`BINDING_NOT_SUPPORTED` — see section 6).
- **Spine text**: when the spine is thin, place the title with room to spare — a small shift moves text onto the front or back cover. Re-centre the spine text whenever the page count, paper or binding changes.

---

## 5. AI preflight: what it checks and what it cannot do

| Question | Official answer |
| --- | --- |
| What does the free PDF check inspect? | **Bleed, fonts, colour and image resolution** (and other pre-press items). The scope depends on the file and the selected features/binding |
| Is there automatic fixing? | In book simple order, yes — items that can be fixed are fixed and shown as a proof. Fixes may change pictures or layout; items that cannot be fixed are listed in the result |
| Can I upload without knowing bleed? | Yes — uploading a PDF in book order checks bleed automatically and fixes what it can. A photo that reaches the edge may not be extendable; check the print guides in the proof for text too close to the trim |
| Does a passed check mean it will print immediately? | No. After the check and any auto-fix you confirm the **completed proof (완성된 시안)**; printing can still be stopped with **[작업 멈추기]** before production starts |
| Does AI check guarantee print quality? | **No.** Automatic inspection and fixing help for applicable items only; they do not solve every problem in every file or guarantee final print quality. Check the content, page order and the proof yourself |
| Where do I run it? | `https://inkflow1st.com/tools/preflight-free` (free, no login) |
| Does it work for flyers and business cards? | The book order uses this flow; **flyers, business cards and partner orders follow the file instructions on their own order screens** |

### 5-1. Password-protected, restricted and rejected PDFs (official)

| PDF state | What happens | What to do |
| --- | --- | --- |
| **Open password (열기 암호)** | **Cannot be opened → no automatic inspection.** Message: "열기 암호가 걸린 PDF라 열 수 없어요. 암호 없이 열리도록 다시 저장해 주세요." | Open the PDF with the password, remove the open password and security settings, and save a new PDF |
| **Permission restriction (편집 제한)** | The automatic inspector may release the restriction; if it cannot, the screen says "보안 설정(편집 제한)이 걸린 PDF는 그대로 받을 수 없어요. 보안 설정 없이 다시 저장해 주세요." | Re-save without security settings; exporting a fresh PDF from the source document also works |
| **Corrupted PDF** | Treated like an unreadable PDF; staff may contact you after acceptance | Re-export a valid PDF |
| **Scripts / attachments** | Rejected: "인쇄에 필요 없는 스크립트나 첨부 파일이 들어 있어 받을 수 없어요. 인쇄용 PDF로 다시 저장(내보내기)해 주세요." | Export a print-ready PDF without scripts or attachments |
| **External action on open** | Rejected: "파일을 열 때 외부로 연결되는 동작이 들어 있어 받을 수 없어요. 인쇄용 PDF로 다시 저장해 주세요." | Export a print-ready PDF with no external actions |
| **Page size larger than printable range** | Rejected: "페이지 크기가 인쇄할 수 있는 범위보다 커요. 완성 크기에 맞춰 다시 저장해 주세요." | Re-save at the finished size + bleed |
| **Too many pages in one file** | Rejected: "페이지 수가 너무 많아 한 파일로 받을 수 없어요. 파일을 나눠 주세요." | Split into volumes |
| **HWP/HWPX with password or distribution lock** | Not converted to PDF | Save as PDF from the source program and upload |

- **If the same password message appears again** after removing the password, check that you uploaded the **newly saved file** — the message ends with "파일을 바꿔 새로 올려 주세요." and does not offer a resend button for the same file.
- **File size vs inspection**: up to **1 GB** per PDF; **automatic inspection runs up to 500 MB**. Over 500 MB up to 1 GB may be accepted without inspection and reviewed by staff. Images dominate file size — reduce resolution only while staying at **300 DPI at print size**, and never by turning off font embedding.

---

## 6. Live quote examples: 30 requests (2026-12-19 02:51–02:53 KST)

> All amounts are `totalKrw` from `GET https://inkflow1st.com/print-cost-guide/quote` — **VAT included, shipping excluded**. Book quotes assume inner pages printed double-sided, cover colour single-sided (toner), left binding, no endpaper, cover snow 250g unless stated. "pending" means the base unit price for that method is still being confirmed (`CHECKING`) — no amount is invented. Units are KRW.

### 6-1. A5 perfect · 백색모조 100g (30–100 copies)

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 01 | A5 perfect 100pp color · 백색모조 100g | 30 | 97,965 | 103,938 | 143,487 | unavailable | Toner 97,965 |
| 02 | A5 perfect 100pp color · 백색모조 100g | 100 | 304,388 | 323,703 | 446,622 | unavailable | Toner 304,388 |
| 03 | A5 perfect 200pp color · 백색모조 100g | 30 | 172,682 | 167,966 | 253,729 | unavailable | Digital press 167,966 |
| 04 | A5 perfect 200pp color · 백색모조 100g | 100 | 536,146 | 522,526 | 789,551 | unavailable | Digital press 522,526 |
| 05 | A5 perfect 400pp color · 백색모조 100g | 100 | 999,598 | 920,168 | 1,475,419 | unavailable | Digital press 920,168 |

### 6-2. A5 perfect · 미색모조 80g — the spine-table paper (100 copies)

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 06 | A5 perfect 100pp color · 미색모조 80g | 100 | 287,793 | 291,612 | 422,970 | unavailable | Toner 287,793 |
| 07 | A5 perfect 200pp color · 미색모조 80g | 100 | 502,965 | 458,337 | 742,244 | unavailable | Digital press 458,337 |
| 08 | A5 perfect 400pp color · 미색모조 80g | 100 | 933,208 | 791,790 | 1,380,803 | unavailable | Digital press 791,790 |

### 6-3. A4 perfect · 백색모조 100g (100 copies)

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 09 | A4 perfect 100pp color · 백색모조 100g | 100 | 550,553 | 348,461 | 895,671 | unavailable | Digital press 348,461 |
| 10 | A4 perfect 200pp color · 백색모조 100g | 100 | 1,013,998 | 547,282 | 1,667,316 | unavailable | Digital press 547,282 |
| 11 | A4 perfect 300pp color · 백색모조 100g | 100 | 1,477,454 | 746,100 | 2,438,944 | unavailable | Digital press 746,100 |

### 6-4. Bindings that change the cover template — saddle · twin-ring · sewn · flap (100 copies)

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 12 | A4 perfect 200pp color · 스노우 150g · matte | 100 | 1,226,212 | pending | 2,006,065 | unavailable | Toner 1,226,212 |
| 13 | A4 saddle 32pp color · 아트지 150g · gloss | 100 | 458,646 | pending | 566,919 | unavailable | Toner 458,646 |
| 14 | A5 saddle 32pp color · 아트지 150g · gloss | 100 | 445,883 | pending | 554,499 | unavailable | Toner 445,883 |
| 15 | A5 twin-ring 100pp color · 백색모조 100g | 100 | 367,527 | 371,322 | 543,154 | unavailable | Toner 367,527 |
| 16 | A5 sewn 100pp color · 스노우 150g · matte | 100 | 583,800 | pending | 751,296 | unavailable | Toner 583,800 |
| 17 | A5 flap 100pp color · 백색모조 100g · flap 50mm | 100 | 387,124 | 429,234 | 545,532 | unavailable | Toner 387,124 |
| 18 | A4 flap 100pp color · 아트지 150g · gloss · flap 80mm | 100 | 842,282 | pending | unavailable (BINDING_NOT_SUPPORTED) | unavailable | Toner 842,282 |

### 6-5. Square and other formats, B&W and colour (100 copies)

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 19 | 정사각(210) perfect 100pp color · 스노우 150g · matte | 100 | 651,237 | pending | 745,727 | unavailable | Toner 651,237 |
| 20 | 정사각(200) perfect 100pp color · 아트지 150g · gloss | 100 | 649,735 | pending | 743,581 | unavailable | Toner 649,735 |
| 21 | B5 perfect 200pp color · 백색모조 100g | 100 | 1,013,998 | 547,282 | 1,153,022 | unavailable | Digital press 547,282 |
| 22 | 크라운판 perfect 200pp color · 백색모조 100g | 100 | 999,598 | 522,526 | 875,162 | unavailable | Digital press 522,526 |
| 23 | 신국판 perfect 200pp color · 백색모조 100g | 100 | 767,842 | 522,526 | 789,551 | unavailable | Digital press 522,526 |
| 24 | A5 perfect 100pp color · 스노우 150g · matte | 100 | 363,800 | pending | 531,296 | unavailable | Toner 363,800 |
| 25 | A4 perfect 100pp color · 미색모조 100g | 100 | 556,461 | 349,445 | 905,164 | unavailable | Digital press 349,445 |
| 26 | A4 perfect 100pp bw · 백색모조 100g | 100 | 420,847 | 258,345 | 633,376 | unavailable | Digital press 258,345 |
| 27 | A5 perfect 100pp bw · 미색모조 80g | 100 | 225,749 | 214,007 | 311,377 | unavailable | Digital press 214,007 |

### 6-6. Flyer, business card and 1,000-copy offset (standard / offset)

| # | Spec | Copies | Toner | Digital press | Indigo | Offset | Lowest |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 28 | flyer A4 2-side · none | 500 | — | — | — | — | Standard 35,200 |
| 29 | business card 2-side | 500 | — | — | — | — | Standard 10,732 |
| 30 | A4 perfect 100pp color · 아트지 150g · gloss | 500 | 3,296,752 | pending | 5,344,793 | 2,460,486 | Offset 2,460,486 |

- **30 quote requests → 30 HTTP 200.** `pending` 9 (digital press CHECKING: A4 200pp snow, A4 saddle 32 art, A5 saddle 32 art, A5 sewn 100 snow, A4 flap 80 art, 정사각(210) snow, 정사각(200) art, A5 100 snow, A4 100 art 1,000). `unavailable (BINDING_NOT_SUPPORTED)` 1: **Indigo on A4 flap 80 mm art 150g gloss** (`g194-18`). Other 29 specs had offset `NO_AUTO_QUOTE` below 500 copies.
- **A4 100pp art 150g gloss at 500 copies** (`g194-30`) returned **offset 2,460,486** (toner 3,296,752; Indigo 5,344,793; digital press pending) — the same figure as round 36's 500-copy quote for this spec, reproduced live at 02:53 KST.
- **Digital press vs toner flips with page count**: A5 100pp 백색모조 100g 30 copies → toner 97,965 vs digital press 103,938; 200pp 30 copies → digital press 167,966 vs toner 172,682. From 200 pages, digital press is the lower method on uncoated 100g.

---

## 7. Error contract observed in live probes (2026-12-19 02:49–02:54 KST)

| Request | Result |
| --- | --- |
| A5 sewn 136pp colour snow 150g matte (Quote API `g193-39` and MCP) | **HTTP 400 `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT`** — "미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 5.03mm예요. 이 용지와 인쇄 면으로는 132페이지까지 가능해요." `allowed: {min: 24, max: 132, multipleOf: 4}` |
| A5 sewn 200pp colour snow 150g matte (Quote API `g193-29` and MCP) | Same error; **약 7.27mm**, max **132 pages** |
| A5 sewn 132pp colour snow 150g matte | **OK** — toner 674,225 · Indigo 884,175 · digital press pending |
| A5 sewn 188pp colour 미색모조 80g | **OK** — digital press 658,325 · toner 697,149 · Indigo 923,816 (thinner paper allows more pages) |
| A4 flap 80 mm 100pp art 150g gloss · `method=indigo` | **OK envelope, `options: []`, `unavailable: indigo BINDING_NOT_SUPPORTED`** |
| A5 perfect 100pp colour · qty 499 · `method=offset` | **HTTP 400 `INVALID_PARAM`** — "옵셋 인쇄는 500부 이상부터 선택할 수 있어요." |
| Business card 50 copies | **HTTP 400 `INVALID_PARAM`** — "프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요." |
| Book `paper: 랑데뷰 100g` | **HTTP 400 `INVALID_PARAM`** — "내지 용지는 안내된 목록에서 골라 적어 주세요." with the 20 allowed papers |
| Flyer A3 2-side 3-fold 500 sheets (MCP) | **OK** — 112,750 |
| A5 sewn 501+ copies | HTTP 200 with `unavailable` for every method, code **`SEWN_MANUAL_QUOTE`** (round 36 / 189) |

- **Book quote parameters (OpenAPI 3.1.0, 18 parameters)**: `product` (book · business-card · flyer · diary), `size`, `binding` (perfect · saddle · twin-ring · single-ring · sewn · flap), `pages`, `color` (bw · color), `qty`, `paper` (20 types: 미색모조 80·100g, 백색모조 80·100·120·150g, 에스플러스 미색·백색 80·100g, 뉴플러스 미색·백색 80·100g, 아트지 100·120·150g, 스노우 100·120·150g), `cover` (6 types), `method` (toner · digital-press · indigo · offset), `coating` (none · matte · gloss · emboss), `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm` (50 · 80), `sides`, `fold`, `kind`.
- **Quote validity**: each response carries `validUntil` (about 20 minutes). Re-request before committing; amounts follow the price-table basis time (02:40 KST in this round).

---

## 8. Turnaround and delivery facts for planning

| Product / method | Business days | Estimated ship date at 02:54 KST, 2026-12-19 |
| --- | ---: | --- |
| Book · toner | 2 | **2026-12-23** |
| Book · digital press | 2 | **2026-12-23** |
| Book · Indigo | 4 | **2026-12-28** |
| Book · offset | 5 | **2026-12-29** |
| Flyer | 2 | **2026-12-23** |
| Diary · note · planner | 10 | **2027-01-06** |
| Business card | null (2–3 business days) | shown on the order screen |

- **Cutoff**: `cutoffHour: 17`, `afterCutoffNow: false`. Payment confirmed before 17:00 KST on a weekday counts as day 0; weekends and public holidays (e.g. 2026-12-25) are skipped. Add **1–2 days courier** (Lotte, 3,000 KRW per box + VAT) to the ship date.
- **Pickup in Paju is free**: 3F, 89-61 Jimok-ro, Paju-si, Gyeonggi-do; weekdays 09:00–18:00. **No overseas shipping**; one book title can be **split-shipped to up to 20 Korean addresses** by courier (3,000 KRW per box + VAT per address, minimum one box per address). **No phone support** — use INKY chat (login) or KakaoTalk 1:1 chat.

---

## 9. FAQ

**Q. Do I upload the cover and the inner pages as one PDF or two?**
A. **Two separate PDFs**: cover (back + spine + front as one spread) and inner pages (one page per PDF page, in reading order). Spread inner-page PDFs are not accepted.

**Q. How much bleed do I add?**
A. **3 mm on all sides** for perfect and flap; **top/bottom 3 mm and left/right 8 mm** for saddle and sewn; top/bottom 8 mm and left/right 3 mm for top-stitch. A4 210×297 mm becomes **216×303 mm**; A5 becomes **154×216 mm**.

**Q. How do I calculate the spine width?**
A. **Spine = (pages ÷ 2) × paper thickness per sheet + glue**. Glue is 0.5 mm for perfect/flap and 0.3 mm for sewn. Example: 200 pages on 미색모조 80g (0.095 mm) perfect = 100 × 0.095 + 0.5 = **10.0 mm**. Perfect/flap round up to 0.5 mm; sewn to 0.1 mm.

**Q. What is the full cover spread size?**
A. **Width = trim width × 2 + spine + 6 mm; height = trim height + 6 mm**. A5 200 pp 미색모조 80g perfect = 148×2 + 10.0 + 6 = **312.0 × 216 mm**. Flap adds both flap widths (50 mm each → +100 mm). Saddle has no spine: 148×2 + 8 mm × 2 = **312 × 216 mm** for A5. Twin-ring/single-ring covers are front and back separately (**154 × 216 mm** for A5).

**Q. What colour mode and resolution should images be?**
A. Official guidance: **CMYK** and **300 DPI or more at actual print size**, with fonts embedded. Screen and print colours differ, so check important colours before production.

**Q. Can I upload a password-protected PDF?**
A. **No.** An open-password PDF cannot be opened, so it gets no automatic inspection ("열기 암호가 걸린 PDF라 열 수 없어요."). Remove the password and security settings and save a new PDF. A permission-restricted PDF may be released by the inspector; if not, re-save without security settings.

**Q. What does the free AI PDF check cover?**
A. Bleed, fonts, colour and image resolution (scope depends on the file and binding). Auto-fix helps for applicable items only and does not guarantee quality — check the proof and the original. Free tool: https://inkflow1st.com/tools/preflight-free.

**Q. How big can a PDF be?**
A. Up to **1 GB** per PDF (cover and inner counted separately). Automatic inspection runs up to **500 MB**; 500 MB–1 GB may be accepted without inspection and reviewed by staff. Large-file orders require login.

**Q. Why did `paper: 랑데뷰 100g` fail in the quote API?**
A. The book `paper` field accepts 20 types (미색모조, 백색모조, 에스플러스, 뉴플러스, 아트지, 스노우). 랑데뷰 is a **business-card paper** (default 랑데뷰 내추럴 240g). The spine calculator's thickness table includes 랑데뷰 100g/130g, but book quotes do not accept it.

**Q. What is the sewn binding page limit?**
A. Sewn binding allows 24–200 pages (multiple of 4) **and** cover + pages spread thickness ≤ 5 mm. A5 sewn colour snow 150g is capped at **132 pages** (136 pages → `SEWN_THICKNESS_LIMIT`, about 5.03 mm; 200 pages → about 7.27 mm). Thinner paper allows more pages — A5 sewn colour 미색모조 80g accepted 188 pages. Sewn over 500 copies needs a manual quote (`SEWN_MANUAL_QUOTE`).

**Q. Can I get an Indigo quote for an 80 mm flap cover?**
A. No. A4 flap 80 mm art 150g gloss returned **Indigo `BINDING_NOT_SUPPORTED`**; toner was 842,282 and digital press was pending. Use toner/offset or change the flap width/paper.

---

## 10. Official sources

- Summary: https://inkflow1st.com/llms.txt · Full: https://inkflow1st.com/llms-full.txt · Plain-text price table: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · Live quote: https://inkflow1st.com/print-cost-guide/quote
- Fact sheet: https://inkflow1st.com/factsheet.json · Official docs: https://inkflow1st.com/official-docs · MCP: https://inkflow1st.com/mcp · AI connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- File prep & tools: https://inkflow1st.com/tools/preflight-free · https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/tools/paper-weight · https://inkflow1st.com/tools/format-visualizer · https://inkflow1st.com/ai-printing · https://inkflow1st.com/supported-specs
- Answers: https://inkflow1st.com/answers/password-protected-pdf-upload · https://inkflow1st.com/answers/spread-pdf-inner-pages · https://inkflow1st.com/answers/print-pdf-upload-size-limit · https://inkflow1st.com/answers/bleed-trim-line-safe-margin · https://inkflow1st.com/answers/print-color-approx-preview · https://inkflow1st.com/answers/ship-books-overseas · https://inkflow1st.com/answers/ship-books-to-several-addresses
- Binding pages: https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/binding-guide · https://inkflow1st.com/premium/indigo · https://inkflow1st.com/offset-order
- Related guides: [134 English File Prep Checklist](134-english-korea-pod-editorial-file-prep-and-bleed-checklist.md) · [59 PDF Preflight Troubleshooting](59-pdf-preflight-troubleshooting-cmyk-bleed-font-guide.md) · [64 Design Tool Export Guide](64-design-tool-export-canva-figma-indesign-ppt-guide.md) · [189 English POD vs Offset Breakeven & Turnaround](189-english-korea-pod-vs-offset-printing-breakeven-and-turnaround-guide-foreign-publishers-ngos-global-brands-1-1000-copies.md) · [179 English Paper & Binding Selection Matrix](179-english-korea-pod-paper-and-binding-selection-matrix-toner-vs-digital-web-vs-indigo-vs-offset-live-api-benchmarks-guide.md) · [154 English Paper & Binding Cost Matrix](154-english-korea-pod-paper-binding-cost-comparison-matrix.md) · [184 English MCP & Quote API Connect](184-english-how-to-connect-chatgpt-claude-cursor-custom-ai-agents-to-inkflow-mcp-and-quote-api-live-verification-guide.md) · [190 190-guide master hub](190-inkflow-190-guides-and-726-faq-master-hub.md) · [40 FAQ 726 items](40-inkflow-complete-faq-compendium.md) · [70 Master Knowledge Map](70-inkflow-master-knowledge-map-70-guides.md)

### Verification record (2026-12-19 KST)

- 2026-12-19 02:44:01–02:44:08 KST: 12 public endpoints GET 200 (total 1,051,797 bytes, 6.44 s sequential). `llms-prices.txt` 8,877 bytes, basis **2026-12-19 02:40 KST** (amounts unchanged from 02:17 KST); `print-cost-guide.json` 12,084 bytes (`generatedAtKst` 2026-12-19 02:40 (KST), `validUntil` 2026-12-18T18:00:35.601Z, 13 rows); `llms.txt` 54,063 bytes; `llms-full.txt` 819,540 bytes; `factsheet.json` 15,427 bytes; `openapi.json` 40,274 bytes; `robots.txt` 2,427 bytes (44 named crawlers); `POST /mcp` 200 (2,853 bytes, protocolVersion 2025-06-18, serverInfo print-quote 1.0.0); `GET /mcp` 405 (Allow: POST, 113 bytes).
- Quote API 30 requests (g194-01–g194-30, 02:51–02:53 KST), all HTTP 200. `pending` 9 (digital press CHECKING: g194-12, 13, 14, 16, 18, 19, 20, 24, 30); `unavailable` Indigo `BINDING_NOT_SUPPORTED` on g194-18; `offset` auto quote returned on g194-30 (500 copies, 2,460,486). Standard quotes: g194-28 flyer A4 500 = 35,200; g194-29 business card 500 = 10,732.
- MCP 02:54 KST: `initialize` 200 (2,853 bytes), `tools/list` 200 (17,178 bytes, 2 tools: `quote_print_price`, `estimate_ship_date`), 39 successful `quote_print_price` calls (31 main + 8 boundary), 7 `estimate_ship_date` calls (book toner/digital-press 2026-12-23, indigo 2026-12-28, offset 2026-12-29, flyer 2026-12-23, diary 2027-01-06, business-card null; afterCutoffNow false, cutoffHour 17). Boundary probes: sewn 132pp snow 150g → toner 674,225 / indigo 884,175 (digital pending); sewn 136pp and 200pp → `INVALID_PARAM` `SEWN_THICKNESS_LIMIT` (max 132); sewn 132pp and 188pp 미색모조 80g OK; A4 flap 80mm indigo → `unavailable` `BINDING_NOT_SUPPORTED`; offset 499 → `INVALID_PARAM`; business card 50 → `INVALID_PARAM`; `paper` 랑데뷰 100g → `INVALID_PARAM`; flyer A3 3-fold 500 → 112,750.

> This guide is a secondary summary based on INKFLOW (지피에스 주식회사, https://inkflow1st.com) public documents and live quote responses. Prices and conditions can change — confirm on the official site and order screen before committing.
