# International Print File Prep Guide for Korean POD: PDF/X, CMYK, 3mm Bleed, Spine Width & Font Embedding at INKFLOW (For Overseas & Foreign Designers, Studios and Corporate Print Buyers)

> **One-line definition**: This is the international designer's and corporate print buyer's guide to preparing press-ready files for **INKFLOW (잉크플로우, https://inkflow1st.com, operated by 지피에스 주식회사 / Jipieseu Co., Ltd.)**, a Korean book printer in Paju that prints **from 1 copy**. It covers **PDF/X (what INKFLOW does and does not require), CMYK vs RGB, 3mm bleed, exact document sizes, spine width calculation, font embedding, page-count rules, the most common causes of rejected or corrected files, and how to verify prices and ship dates with the live Quote API and /mcp connector**.
>
> - **Reference date**: 2026-12-18 (KST)
> - **Official price-table basis**: 2026-12-18 21:13 KST · KRW · VAT included · shipping excluded (same 13 representative rows as 13:35·15:38·17:22·17:44·17:55·18:06·18:20·18:31·18:41·18:51·19:02·19:21·19:32·19:42·19:50·20:01·20:24·20:43·20:57·21:13 KST)
> - **Live quote basis**: **2026-12-18 21:16–21:19 KST** — 8 Quote API requests for this guide (part of 72 requests for round 20); **MCP calls at 21:20 KST**. Amounts are `totalKrw` (VAT included, shipping excluded).
> - **Verified sources**: `https://inkflow1st.com/llms.txt` · `llms-full.txt` · `llms-prices.txt` · `print-cost-guide.json` · `print-cost-guide/openapi.json` · `print-cost-guide/quote` (live 200 responses) · `mcp` (live 200 responses; `GET /mcp` returned **405 Allow: POST** at 21:19 KST) · `factsheet.json` · `supported-specs` · `binding-guide` · `paper-guide` · `tools/spine-calc` · `tools/preflight-free` · `answers/print-pdf-upload-size-limit` · `answers/bleed-trim-line-safe-margin` · `answers/print-trim-tolerance-mm`
> - **Important**: INKFLOW's published documentation does **not** name "PDF/X" as a required format anywhere (checked across `llms.txt`, `llms-full.txt`, `factsheet.json` and `print-cost-guide.json` at 21:19 KST — zero mentions). This guide separates **what INKFLOW officially states** from **designer-side PDF/X practice** that satisfies those statements.

---

## TL;DR

- **The official file checklist (what INKFLOW actually says)**: separate **cover PDF and interior PDF**; **fonts embedded in the PDF**; images **300 DPI or higher at actual print size**; **CMYK recommended**; **bleed 3mm on all sides** (saddle-stitch and sewn: 3mm top/bottom, **8mm left/right**; top-bound: 8mm top/bottom, 3mm left/right); **safe margin 5mm inside the trim line**; trim tolerance about **±1–2mm**; **max 1GB per PDF** (large files require login) and **automatic preflight up to 500MB**; **password-protected PDFs cannot be auto-preflighted**.
- **PDF/X**: not mentioned in INKFLOW's public docs, so it is **not a stated requirement**. A **PDF/X-4** export (CMYK, embedded fonts, live transparency) or **PDF/X-1a** (flattened, CMYK only) is a safe designer-side way to meet the official checklist. Whatever profile you choose, verify the exported PDF against the checklist below and against the **[완성된 시안] (final proof)**.
- **Automatic preflight is not a guarantee**: it checks bleed, fonts, colour and resolution and auto-fixes what it can, but it cannot stretch bleed on a photo that ends at the trim edge, cannot move text, and does not guarantee print quality. You must review the **final proof** yourself.
- **Spine width**: INKFLOW does not publish a single universal spine formula you can apply blind; use the **spine calculator (https://inkflow1st.com/tools/spine-calc)** and the order screen's automatic calculation, because the spine depends on **format + page count + interior paper + binding**. Official paper-thickness examples (mm): 미색모조 80g 0.095 · 미색모조 100g 0.115 · 백색모조 100g 0.115 · 아트지 100g 0.09 · 스노우지 100g 0.105 · 랑데뷰 100g 0.14 · 랑데뷰 130g 0.18. No official thickness is listed for 120g/150g/250g.
- **Page rules**: perfect and wing-perfect **24–800 pages, multiple of 2**; saddle-stitch **8–40 pages, multiple of 4** (partner orders up to 80; cover max 250g); ring/twin-ring **2–600 pages, odd accepted** (priced at the next even count); sewn **24–200 pages, multiple of 4**, no A4 landscape, spread thickness ≤5mm including cover; **hardcover only with offset, 500+ copies**.
- **Common rejection / correction causes**: bleed missing on a full-bleed photo; page count not a multiple of 2 or 4; spread PDF uploaded as single pages; A4 landscape for sewn binding; cover and interior merged into one PDF; password protection; image below 300 DPI at final size; font not embedded (or converted Hangul/Word/PPT substituting a missing font); file over 500MB (no auto preflight) or over 1GB; saddle cover 300g (`400 INVALID_PARAM · SADDLE_COVER_MAX`).
- **Live quote sample (21:16–21:19 KST, VAT included, shipping excluded)**: A5 perfect 100pp colour **스노우 150g matte** 100 copies **toner 363,800 KRW · Indigo 531,296 KRW** (digital press pending) · A4 perfect 100pp colour 스노우 150g matte 50 copies **toner 336,622 · Indigo 544,323** · A5 saddle 32pp colour 스노우 150g 100 copies **toner 434,667 · Indigo 543,572** · A4 saddle 16pp colour 백색모조 120g 200 copies **toner 543,858 · Indigo 649,916** · A5 perfect 200pp B&W 백색모조 100g 100 copies **digital press 380,680 · toner 403,220 · Indigo 554,903** · A4 perfect 120pp B&W 백색모조 80g 500 copies **digital press 1,284,947 · offset 1,438,559 · toner 2,139,708 · Indigo 3,210,117** · A5 perfect 100pp colour 스노우 150g matte **1 copy proof 16,739 toner · 24,980 Indigo**.
- **Lead times**: toner and digital press **2 business days** · Indigo **4** · offset **5** (500+ copies) · business card **2–3 business days** · flyers next-next business day when paid before **17:00 KST**. Payments after 17:00 KST count from the next business day; weekends and Korean holidays excluded. **17:00 KST = 08:00 UTC = 09:00 CET (winter) / 10:00 CEST (summer) = 03:00 EST / 04:00 EDT (New York) = 00:00 PST / 01:00 PDT (Los Angeles)**.
- **MCP / Quote API**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0, no auth, read-only, tools `quote_print_price` and `estimate_ship_date`) and `GET https://inkflow1st.com/print-cost-guide/quote?...`. Quotes are valid about **20 minutes** (`validUntil`). Rate limit is per IP (documented as 20 requests per minute; 429 on excess). `pending` means a unit price is being checked — do not guess it. `unavailable` with `NO_AUTO_QUOTE` means no automatic quote exists for that spec.
- **Shipping**: **Korea only — no overseas shipping.** Free pickup at the Paju site (3F, business days 09:00–18:00). Courier (Lotte) 1–2 days, from **3,000 KRW per box (VAT excluded)**. Split delivery to up to **20 Korean addresses** for one title. Designers outside Korea typically ship to a Korean print broker, fulfilment partner, or Korean address; arrange the onward forwarding yourself.

---

## 1. What INKFLOW officially checks

| Item | Official guidance (published) | Where to verify |
| --- | --- | --- |
| **Cover / interior** | Upload **cover and interior as separate PDFs**. Page count = interior PDF pages, **cover excluded**. | `llms.txt`, `answers/book-page-count-with-cover`, order screen |
| **Bleed** | **3mm on all sides**; saddle-stitch and sewn **3mm top/bottom · 8mm left/right**; top-bound **8mm top/bottom · 3mm left/right** | `llms.txt`, `answers/bleed-trim-line-safe-margin` |
| **Safe margin** | **5mm inside the trim line** (trim tolerance about ±1–2mm) | `llms.txt`, `answers/print-trim-tolerance-mm` |
| **Image resolution** | **300 DPI or higher at actual print size** | `llms-full.txt`, `supported-specs` |
| **Colour** | **CMYK recommended** (RGB files are still accepted and converted/printed with visible difference from screen) | `llms-full.txt`, `print-guides/photo-printing` |
| **Fonts** | **Embed fonts in the PDF** | `llms.txt`, `supported-specs` |
| **File size** | **1GB per PDF max** (large files: log in first); **automatic preflight up to 500MB**; 500MB–1GB may be accepted without preflight at the operator's setting, and a staff member checks it manually before printing | `answers/print-pdf-upload-size-limit` |
| **Password / protection** | A PDF with an **open password** cannot be auto-preflighted — save it again without a password | `answers/password-protected-pdf-upload` |
| **Uploadable formats** | PDF first; Hangul (.hwp/.hwpx), Word (.docx), PPT (.pptx), and photo files can be converted to PDF, but layout can shift and fonts missing on the server are substituted | `llms.txt`, `answers/hangul-word-ppt-files-for-book` |
| **Auto preflight scope** | Checks bleed, fonts, colour, resolution and auto-fixes fixable items; cannot extend bleed on edge-to-edge photos; cannot move text; does not guarantee print quality | `llms-full.txt`, `tools/preflight-free` |
| **PDF/X** | **Not mentioned in any official document** | Checked `llms.txt`, `llms-full.txt`, `factsheet.json`, `print-cost-guide.json` (21:19 KST) |

- **What "preflight" means here**: INKFLOW runs an automatic PDF check after upload and shows the results plus a **[완성된 시안] (final proof)**. You must review the proof for content, page order, cropped text and colour before printing. You can press **[작업 멈추기] (stop the job)** before printing starts.
- **What is published on tools**: free PDF preflight (https://inkflow1st.com/tools/preflight-free), spine calculator (https://inkflow1st.com/tools/spine-calc), format visualizer (`tools/format-visualizer`), paper weight (`tools/paper-weight`), binding picker (`tools/binding-picker`), shipping cost (`tools/shipping-cost`).

---

## 2. PDF/X: what INKFLOW requires vs designer-side practice

**Official fact**: INKFLOW's published documents (llms.txt, llms-full.txt, factsheet.json, print-cost-guide.json, answers pages) do **not** name PDF/X, PDF/X-1a, PDF/X-4 or any ISO PDF standard. The official wording is "PDF with embedded fonts, images 300 DPI or higher at actual size, 3mm bleed, CMYK recommended".

**Designer-side conclusion**: If you normally export PDF/X for commercial print, the safest profiles for this Korean POD workflow are:

| Profile | When to choose | Notes |
| --- | --- | --- |
| **PDF/X-4** | Modern files with transparency, live transparency, CMYK or mixed colour, ICC profiles | Keeps visual appearance, requires embedded fonts; check output intent / ICC if your client has a brand colour spec |
| **PDF/X-1a (CMYK only, flattened)** | Simple press files, no transparency | Flattens transparency; keep a working master in native format |
| **Plain PDF (no standard)** | Quick proofs, 1-copy proof copies | Still follow the checklist: fonts embedded, 300 DPI, 3mm bleed, CMYK preferred |

- **Bleed box matters more than the standard**: whatever profile you pick, set the **document bleed to 3mm** (or 3mm top/bottom + 8mm left/right for saddle-stitch/sewn) in the export dialog or the bleed is missing.
- **CMYK conversion advice (designer practice, not official)**: convert images to CMYK with an appropriate profile, keep body text as **100% K only**, avoid 4-colour rich black for small text, and use total ink coverage within your profile's limit. Check large flat colours on the printed proof because screen and print differ.
- **RGB files are accepted**: INKFLOW says CMYK is *recommended*, not mandatory. RGB images will convert on output and look different from the screen — check the **[인쇄 색 근사 보기] (print colour approximation preview)** when offered (up to 200 pages / 100MB).
- **Transparency and effects**: flatten or check overprints, drop shadows and transparency in the exported proof; if your PDF exporter warns about transparency, review that page in the final proof.

---

## 3. Bleed: 3mm standard, 8mm on saddle and sewn

### 3-1. Bleed by binding

| Binding | Top/bottom bleed | Left/right bleed | Notes |
| --- | ---: | ---: | --- |
| **Perfect / wing-perfect / ring / twin-ring** | 3mm | 3mm | Square 3mm on all sides |
| **Saddle-stitch** | 3mm | **8mm** | Spine side needs extra for the fold/trim |
| **Sewn (미싱)** | 3mm | **8mm** | A4 landscape not allowed; spread thickness ≤5mm |
| **Top-bound (상철)** | **8mm** | 3mm | For landscape top-bound books |
| **Flyers / business cards** | 3mm | 3mm | Folded flyers: bleed added to the flat, unfolded size |

### 3-2. Document size with bleed (mm) — ready-to-export artboard

| Format | Finished size | Perfect / ring (3mm) | Saddle / sewn (3/8mm) |
| --- | --- | --- | --- |
| **A4** | 210 × 297 | **216 × 303** | **226 × 303** |
| **B5** | 182 × 257 | **188 × 263** | **198 × 263** |
| **A5** | 148 × 210 | **154 × 216** | **164 × 216** |
| **A6** | 105 × 148 | **111 × 154** | **121 × 154** |
| **정사각(210)** | 210 × 210 | **216 × 216** | **226 × 216** |
| **정사각(200)** | 200 × 200 | **206 × 206** | **216 × 206** |
| **신국판** | 152 × 225 | **158 × 231** | **168 × 231** |
| **46배판** | 188 × 257 | **194 × 263** | **204 × 263** |

- **B5 warning**: INKFLOW's B5 is **182 × 257mm** (Korean B5). International/ISO B5 is **176 × 250mm** — do not use an ISO B5 template for an INKFLOW B5 order (official answer: `answers/b5-file-size-international-b5`).
- **Safe margin**: keep text, logos, QR codes and faces **5mm inside the trim line**. Because trim tolerance is about ±1–2mm, nothing critical should sit closer than 5mm.
- **What auto preflight can and cannot do**: it can detect missing bleed and sometimes add it; it **cannot stretch a photo that stops at the trim edge**, and auto-fixes can shift images or layout. After any auto-fix, re-check the proof with the on-screen print guides.

---

## 4. Spine width and cover spread

### 4-1. Official inputs you need before drawing the cover

1. **Format** (finished size)
2. **Page count** (interior pages, cover excluded — must satisfy the binding's page rule)
3. **Interior paper** (family + weight)
4. **Binding** (perfect / wing-perfect / saddle-stitch / sewn / ring)

Use **https://inkflow1st.com/tools/spine-calc** or the automatic spine shown in the order screen. INKFLOW does not publish a single universal spine formula in its public documents; use the calculator for the exact spec you quote.

### 4-2. Official paper thickness examples (mm)

| Paper | Thickness (mm) | Paper | Thickness (mm) |
| --- | ---: | --- | ---: |
| 미색모조 80g | 0.095 | 스노우지 100g | 0.105 |
| 미색모조 100g | 0.115 | 랑데뷰 100g | 0.14 |
| 백색모조 100g | 0.115 | 랑데뷰 130g | 0.18 |
| 아트지 100g | 0.09 | 120g·150g·250g | not listed officially |

- **Cover spread**: for perfect binding, the cover PDF is one spread: **back cover + spine + front cover**, i.e. **width = (2 × trimmed width) + spine width + 2 × bleed** and **height = trimmed height + 2 × bleed**. With 3mm bleed on a B5 (182×257) book with a 10mm spine: width = 182 + 182 + 10 + 6 = **380mm**, height = 257 + 6 = **263mm**.
- **Saddle-stitch covers**: no glued spine — the cover is a flat sheet sized like the spread; the cover paper max is **250g** (`300g` returns `400 INVALID_PARAM · SADDLE_COVER_MAX`).
- **Wing-perfect (날개무선)**: flap width 50mm or 80mm (quote API), same width front and back; add the flaps to the spread width.
- **Spine text**: keep spine text small and centred with generous top/bottom margin; re-check the spine whenever page count or paper changes. Changing paper weight or page count changes the spine — re-download the cover template before exporting.
- **Minimum pages**: perfect binding starts at **24 pages**; a thinner book (8–40 pages) is saddle-stitch. INKFLOW does not offer a hardcover below 500 offset copies, so all small-run books use softcover.

---

## 5. Fonts, page counts, and other file rules

### 5-1. Font embedding

- **Official rule**: embed fonts in the PDF. Outlining text is a common designer workaround but removes selectability/editability; either way, check the proof for broken or substituted glyphs — especially Korean, Chinese, Japanese and symbols.
- **Hangul/Word/PPT uploads**: INKFLOW converts these to PDF, but **fonts not on the server are replaced with similar fonts**, which can change line breaks, page count and image positions. Page count changes change the price and spine thickness.
- **Korean fonts for overseas designers**: use an embeddable Korean font (for example Noto Sans/Serif KR, Pretendard, Nanum, or a licensed foundry font). If the font does not allow embedding, the PDF exporter may silently skip it — check with a preflight report.
- **Live text vs outlines**: keep live text with embedded fonts for long documents so corrections stay possible; outline display headlines only if you must.

### 5-2. Page count rules

| Binding | Pages | Rule | Bleed |
| --- | --- | --- | --- |
| **Saddle-stitch** | 8–40 | multiple of 4 (partner orders up to 80) | 3mm top/bottom · 8mm left/right |
| **Perfect** | 24–800 | multiple of 2 (over 800: staff quote; over 1,000: split volumes) | 3mm all sides |
| **Wing-perfect** | 24–800 | multiple of 2 | 3mm all sides |
| **Sewn (미싱)** | 24–200 | multiple of 4; no A4 landscape; spread ≤5mm incl. cover | 3mm top/bottom · 8mm left/right |
| **Ring / twin-ring** | 2–600 | odd accepted; priced at next even count | 3mm all sides |
| **Hardcover** | — | offset 500+ copies only | — |

- **Odd page counts**: for perfect/wing-perfect add one blank page at the end; for saddle-stitch add up to 3 blank pages to reach a multiple of 4; for ring binding leave odd counts as-is.
- **Spread PDFs**: upload **single pages**, not two-page spreads. A spread PDF uploaded as interior pages doubles the page count.
- **File size**: 1GB per PDF; auto preflight up to 500MB; over 500MB up to 1GB may be accepted without preflight and checked by staff.

---

## 6. Common rejection / correction causes and fixes

| Symptom / code | Cause | Fix |
| --- | --- | --- |
| Bleed missing on a full-bleed photo | Artboard equals the trim size | Export with 3mm bleed (8mm left/right on saddle/sewn); extend the image or add background |
| "Book text/covers" count mismatch | Cover PDF included in the interior count, or spread PDF uploaded | Upload cover and interior separately; interior = single pages, cover excluded |
| Odd page count on perfect binding | Wrong multiple | Add a blank page to make it a multiple of 2 (or 4 for saddle/sewn) |
| `400 INVALID_PARAM · SADDLE_COVER_MAX` | Saddle-stitch cover over 250g | Use 250g or lighter (200g/250g) |
| `400 INVALID_PARAM · INVALID_PARAM pages` | Page count outside binding range | Saddle 8–40; perfect 24–800; sewn 24–200; ring 2–600 |
| A4 landscape sewn order rejected | Sewn binding cannot do A4 landscape | Use perfect, ring or twin-ring |
| Font not embedded | PDF exporter skipped fonts / no embedding permission | Embed or outline; re-check with preflight |
| Korean/Word/PPT page count changed after conversion | Server-substituted fonts | Check the [완성된 시안], adjust pages, re-quote (price and spine change) |
| Password-protected PDF not preflighted | Open password / restrictions | Save again without an open password, no script/attachment/external connection |
| File >500MB not preflighted / >1GB rejected | File size limit | Compress images to 300 DPI at final size; log in for large files |
| RGB colour looks duller than screen | Screen vs print colour difference | Convert to CMYK, check the print colour approximation preview, judge on the proof |
| Low-resolution images | Image placed larger than its pixel size | Check 300 DPI at final size (e.g. A4 full page ≈ 2,480 × 3,508 px) |
| Wrong B5 size | ISO B5 176×250 used instead of Korean B5 182×257 | Rebuild the template with 182×257 (+ bleed = 188×263) |
| Explicit error `UNKNOWN_PARAM` on Quote API | Typo or unsupported parameter (e.g. putting `pages` on `estimate_ship_date`) | Use documented parameters only — `estimate_ship_date` takes only `product` and `method` |

- **Notes on error codes**: `OUT_OF_RANGE`, `OFFSET_QTY` (offset only 500+), `LARGE_BOOK_OFFSET` and `ABOVE_LIMIT` are documented in the OpenAPI/developer guides (see guides 38, 55, 99). Live probes on 2026-12-18 returned `INVALID_PARAM` for perfect binding with 20 pages.
- **Auto-fix caution**: auto-fix changes can move graphics. After auto-fix, review the proof; use **[작업 멈추기]** before printing starts if something is wrong.

---

## 7. Verify price and ship date before you design: Quote API and /mcp flow

### 7-1. MCP connector (`POST https://inkflow1st.com/mcp`, no auth, read-only)

Verified 2026-12-18 21:20 KST: `initialize` HTTP 200 (2,853 bytes, protocolVersion **2025-06-18**, serverInfo `print-quote` 1.0.0), `tools/list` HTTP 200 (17,178 bytes, **2 tools**: `quote_print_price`, `estimate_ship_date`).

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"quote_print_price","arguments":{
  "product":"book","size":"A4","binding":"perfect","pages":100,"color":"color","qty":30,
  "paper":"스노우 150g","coating":"matte"}}}
```

Live MCP result at 21:20 KST: **toner 213,077 KRW (supply 193,706), estimated ship date 2026-12-23** · **Indigo 344,501 KRW (313,183), estimated ship date 2026-12-28** · digital press **pending** · offset unavailable (under 500 copies) · `validUntil` 2026-12-18T12:40:21Z.

- **`estimate_ship_date`** accepts only `product` and `method` (live probe: sending `binding`/`pages`/`qty` returns `isError: true`, `UNKNOWN_PARAM`, `allowed: ["product","method"]`). Live results at 21:20 KST (after the 17:00 KST cutoff): book toner **2026-12-23**, Indigo **2026-12-28**, offset **2026-12-29**, digital press **2026-12-23**, flyer **2026-12-23**; business card returns `estimatedShipDate: null` with the note that cards take 2–3 business days and the date is shown at checkout.
- **Invalid probe**: `quote_print_price` with perfect binding and `pages: 20` returned `isError: true`, `INVALID_PARAM`, `field: "pages"`, `allowed: {min: 24, max: 800, multipleOf: 2}`.

### 7-2. HTTP Quote API (`GET https://inkflow1st.com/print-cost-guide/quote`)

```
/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=color&qty=100
  &paper=스노우%20150g&cover=스노우%20250g&coating=matte
```

| Parameter | Values (examples) |
| --- | --- |
| `product` | `book`, `business-card`, `flyer`, `diary` (always required) |
| `size` | A4, A5, A6, B5, B6, 신국판, 크라운판, 46판, 46배판, 수첩판, 정사각(210), 정사각(200), A3 |
| `binding` | `perfect`, `saddle`, `twin-ring`, `single-ring`, `sewn`, `flap` |
| `pages` | Integer; must satisfy the binding rule |
| `color` | `bw`, `color` |
| `qty` | book 1–10,000 · business-card 100–2,000 · flyer 1–200,000 · diary 2–1,000 |
| `paper` | e.g. `백색모조 100g` (default), `미색모조 80g`, `스노우 150g`, `아트지 150g`, `백색모조 150g` |
| `cover` | `스노우 200g`, `스노우 250g` (default), `스노우 300g`, `아트지 200g`, `아트지 250g`, `아트지 300g` |
| `coating` | `none`, `matte`, `gloss`, `emboss` |
| `foil`, `foilArea`, `epoxy`, `endpaper`, `flapWidthMm` | Optional finishing parameters |
| `method` | `toner`, `digital-press`, `indigo`, `offset` (optional: limit to one method) |
| `sides`, `fold` | For business-card / flyer (`1`/`2`, `none`/`fold-2`/`fold-3-tri`) |

- **Response fields to read**: `options[].method`, `totalKrw` (VAT included), `supplyKrw` (before VAT), `shipBusinessDays`; `pending[]` (`CHECKING` — no amount, do not guess); `unavailable[]` (`NO_AUTO_QUOTE` — no automatic quote); `computedAtKst`; `validUntil` (about **20 minutes**); `assumptions[]`; `order.loginRequired`.
- **Limits**: rate limit per IP (documented 20 requests per minute; excess returns 429 — back off and retry). Invalid parameters return 400 with a code such as `INVALID_PARAM`, `UNKNOWN_PARAM`, `OUT_OF_RANGE`.
- **Re-quote before ordering**: because `validUntil` is short, re-run the quote right before you finalise, and cite the basis time (`2026-12-18 21:16 KST, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide/quote`).

### 7-3. Suggested automation flow for studios and print buyers

1. Pick spec (format, binding, pages, paper, coating) → **`quote_print_price`** (MCP) or Quote API.
2. If `pending` → wait and re-quote, or choose a method with a price; never estimate the pending amount.
3. **`estimate_ship_date`** with `product` + `method` → add 1–2 days Lotte courier.
4. Check `order.loginRequired` (books: no login; cards and flyers: **members only**).
5. Export PDFs (PDF/X-4 or plain PDF, fonts embedded, CMYK, 3mm/8mm bleed, 300 DPI), upload, review auto preflight, then review the **final proof** and confirm.

---

## 8. Live quote benchmarks for file-prep scenarios (21:16–21:19 KST)

All amounts: **KRW, VAT included, shipping excluded**, 2026-12-18 21:16–21:19 KST Quote API. Book assumptions: interior printed double-sided, cover colour single-sided toner, left binding, cover coating single-sided (or none), no endpaper. Digital press is **pending** for coated papers (스노우/아트지 150g, 120g).

### 8-1. Standard book sizes and bindings

| Spec | Copies | Toner (2 bd) | Digital press (2 bd) | Indigo (4 bd) | Offset (5 bd) |
| --- | ---: | ---: | ---: | ---: | ---: |
| A5 perfect 100pp colour, 스노우 150g matte | 100 | **363,800** | pending | **531,296** | — |
| A5 perfect 100pp colour, 스노우 150g matte (1-copy proof) | 1 | **16,739** | pending | **24,980** | — |
| A4 perfect 100pp colour, 스노우 150g matte | 50 | **336,622** | pending | **544,323** | — |
| A5 saddle 32pp colour, 스노우 150g | 100 | **434,667** | pending | **543,572** | — |
| A4 saddle 16pp colour, 백색모조 120g | 200 | **543,858** | pending | **649,916** | — |
| A5 perfect 200pp B&W, 백색모조 100g | 100 | **403,220** | **380,680** | **554,903** | — |
| B5 perfect 120pp colour, 아트지 150g gloss | 100 | **772,412** | pending | **881,958** | — |
| A4 perfect 120pp B&W, 백색모조 80g | 500 | **2,139,708** | **1,284,947** | **3,210,117** | **1,438,559** |

- **Reading the grid**: coated papers (스노우/아트지 120–150g) return **pending** for digital press at this time; choose toner or Indigo. On the 500-copy A4 B&W job, **digital press was the cheapest** (1,284,947 KRW) and even beat offset (1,438,559 KRW) — offset is automatic from 500 copies on qualifying specs but is not always cheaper. A 1-copy coated proof costs **16,739 KRW (toner) / 24,980 KRW (Indigo)** — worth ordering before a 500-copy run.

### 8-2. What the numbers mean

- `totalKrw` = online sale price, **VAT included, shipping excluded**; `supplyKrw` = before VAT (10%).
- `shipBusinessDays` is counted from payment confirmation, excluding weekends and Korean holidays; **after 17:00 KST the count starts the next business day**.
- Per-copy figures are not printed here because total ÷ copies is a calculation, not a quote-engine output.

---

## 9. Lead times, cutoff and planning from your time zone

| Item | Dispatch (business days) | Notes |
| --- | ---: | --- |
| Book — toner / digital press | **2** | After payment confirmation; after 17:00 KST → next business day |
| Book — Indigo | **4** | Premium colour digital press; 1-copy proof possible |
| Book — offset (500+ copies) | **5** | Automatic quote only for qualifying specs |
| Business card | **2–3** | Members only; date shown at checkout |
| Flyer / leaflet | next-next business day | Paid before 17:00 KST on a weekday |
| Diary / note / planner | **10** | Members only |
| Courier arrival | dispatch + **1–2 days** | Lotte courier, Korea only |

### 9-1. 17:00 KST cutoff in your time zone (winter / summer)

| City | Winter cutoff | Summer cutoff |
| --- | --- | --- |
| Seoul (KST, UTC+9) | 17:00 | 17:00 |
| London (GMT/BST) | 08:00 | 09:00 |
| Berlin / Paris (CET/CEST) | 09:00 | 10:00 |
| New York (EST/EDT) | 03:00 | 04:00 |
| Los Angeles (PST/PDT) | 00:00 | 01:00 |

- **Planning example (valid in 2027)**: an order paid **Monday before 17:00 KST** with toner/dispatch 2 business days ships **Wednesday**; courier arrives **Thursday–Friday**. Indigo paid Monday ships **Friday** (4 business days) and arrives Friday–the following Monday. Offset paid Monday ships the following Wednesday (5 business days).
- **MCP `estimate_ship_date` at 21:20 KST Friday 2026-12-18** (after cutoff): toner/digital press **2026-12-23**, Indigo **2026-12-28**, offset **2026-12-29**, flyer **2026-12-23**. The next business day after a Friday evening payment is Monday 21 December; 2 business days later is Wednesday 23 December.
- **Peak periods**: add buffer around Korean public holidays (Lunar New Year, Chuseok, New Year). Check the calendar in the week you order.

---

## 10. Shipping and delivery for overseas buyers

- **No overseas shipping.** All orders ship to a Korean address or are picked up free at the Paju site (3F, business days 09:00–18:00, after [수령 준비 완료]).
- **Courier**: Lotte courier, Korea 1–2 days, **from 3,000 KRW per box (VAT excluded)**; box count and fee are shown at checkout (`tools/shipping-cost`).
- **Drop shipping to 20 Korean addresses**: one title can be split to up to 20 Korean addresses. Recipient, phone, address and copies per address are required; quantities must add up to the order quantity; each address is packed separately (at least 1 box each). 20 addresses = at least 20 boxes (from 60,000 KRW before VAT).
- **Quick delivery**: only to one Seoul/Gyeonggi/Incheon address in a logged-in multi-file order, paid to the driver; does not shorten production time.
- **Practical options for overseas designers**: ship to a Korean print broker or fulfillment partner; use a Korean residence/office address; or pick up at Paju. Forwarding overseas is your responsibility.

---

## 11. FAQ

**Q. Does INKFLOW require PDF/X?**
A. No — INKFLOW's published documents do not mention PDF/X at all. They require embedded fonts, 300 DPI images, 3mm bleed (8mm left/right for saddle/sewn), 5mm safe margin, separate cover and interior PDFs, and recommend CMYK. Exporting PDF/X-4 or PDF/X-1a with those settings is a safe designer-side choice.

**Q. My file is RGB. Will it be rejected?**
A. CMYK is recommended, not mandatory. RGB files are accepted, but print colour will look different from the screen. Convert to CMYK, check the print colour approximation preview where available, and judge the final proof.

**Q. What bleed should a saddle-stitch A5 book use?**
A. 3mm top/bottom and **8mm left/right**. Export size is **164 × 216mm** for A5 saddle-stitch. For perfect binding A5 it is 154 × 216mm (3mm all sides).

**Q. How do I calculate the spine?**
A. Use https://inkflow1st.com/tools/spine-calc or the order screen's automatic spine with the exact format, page count and paper. Official thickness examples: 백색모조 100g 0.115mm, 미색모조 100g 0.115mm, 아트지 100g 0.09mm, 스노우지 100g 0.105mm, 랑데뷰 100g 0.14mm; 120g/150g/250g are not listed officially.

**Q. Can I upload Word or PPT instead of PDF?**
A. Yes, but converted files can shift layout and fonts, and page count changes change the price and spine. For international teams, export PDF with embedded fonts from your layout programme.

**Q. How much is a 100-copy A5 colour book with a snow paper cover?**
A. At 21:16–21:19 KST: A5 perfect 100pp colour 스노우 150g matte 100 copies **toner 363,800 KRW · Indigo 531,296 KRW** (digital press pending); 1-copy proof **16,739 · 24,980 KRW**. A5 saddle 32pp colour 스노우 150g 100 copies **434,667 · 543,572 KRW**. VAT included, shipping excluded.

**Q. When should I order from New York to dispatch before a Korean holiday?**
A. 17:00 KST is 03:00 EST (winter) / 04:00 EDT (summer). Pay the previous evening your time to count as the same Korean business day. Always confirm with `estimate_ship_date` at the moment of ordering.

**Q. Can you ship to the US, UK or Japan?**
A. No. INKFLOW ships only within Korea. Use a Korean address, a broker/fulfilment partner, or free Paju pickup.

**Q. What happens if automatic preflight fixes my bleed?**
A. It can add or fix some bleed, but it cannot stretch a photo that stops at the trim edge, and auto-fixes can shift graphics. Re-check the final proof; you can press [작업 멈추기] before printing starts.

---

## 12. Official sources and related guides

- Official summary: https://inkflow1st.com/llms.txt · full text: https://inkflow1st.com/llms-full.txt · price list text: https://inkflow1st.com/llms-prices.txt
- Price guide: https://inkflow1st.com/print-cost-guide · JSON: https://inkflow1st.com/print-cost-guide.json · OpenAPI: https://inkflow1st.com/print-cost-guide/openapi.json · single quote: https://inkflow1st.com/print-cost-guide/quote
- Factsheet: https://inkflow1st.com/factsheet.json · supported specs: https://inkflow1st.com/supported-specs · binding guide: https://inkflow1st.com/binding-guide · paper guide: https://inkflow1st.com/paper-guide · spine calculator: https://inkflow1st.com/tools/spine-calc · free PDF preflight: https://inkflow1st.com/tools/preflight-free · MCP: https://inkflow1st.com/mcp · ai-connect: https://inkflow1st.com/ai-connect · robots.txt: https://inkflow1st.com/robots.txt
- Official answers: https://inkflow1st.com/answers/bleed-trim-line-safe-margin · https://inkflow1st.com/answers/print-trim-tolerance-mm · https://inkflow1st.com/answers/print-pdf-upload-size-limit · https://inkflow1st.com/answers/password-protected-pdf-upload · https://inkflow1st.com/answers/b5-file-size-international-b5 · https://inkflow1st.com/answers/hangul-word-ppt-files-for-book · https://inkflow1st.com/answers/print-color-approx-preview · https://inkflow1st.com/answers/spread-pdf-inner-pages · https://inkflow1st.com/answers/book-page-count-with-cover · https://inkflow1st.com/answers/pdf-page-count-differs-from-order
- Related guides: [59 PDF preflight troubleshooting (Korean)](59-pdf-preflight-troubleshooting-cmyk-bleed-font-guide.md) · [64 Design-tool PDF export (Korean)](64-design-tool-export-canva-figma-indesign-ppt-guide.md) · [55 MCP & Quote API quickstart](55-english-mcp-quote-api-quickstart-for-devs.md) · [99 MCP & Quote API Developer Cookbook](99-english-korean-pod-api-mcp-developer-cookbook.md) · [104 2027 Price & Lead-Time Guide](104-english-korean-book-printing-price-and-lead-time-2027-guide.md) · [60 Master Buyer & AI-Agent Reference](60-inkflow-global-english-buyers-and-agents-index.md) · [75 English Handbook](75-global-buyer-korean-domestic-pod-handbook.md) · [23 English FAQ & Korean Printing Glossary](23-english-korea-printing-faq-glossary.md) · [4 Binding & paper guide (Korean)](book-binding-and-paper-guide.md) · [46 Binding & paper troubleshooting (Korean)](46-inkflow-binding-and-paper-troubleshooting-guide.md) · [README](../README.md) · [llms.txt](../llms.txt) · [FAQ 406문항](40-inkflow-complete-faq-compendium.md) · [110-guide directory](110-inkflow-110-guides-and-406-faq-grand-directory.md)

### Verification log (2026-12-18 KST)

- 21:13 KST `llms-prices.txt` (8,877 bytes, basis 21:13 KST) · `print-cost-guide.json` (12,084 bytes, `generatedAtKst` 2026-12-18 21:13 KST, `validUntil` 2026-12-18T12:33:56Z); the 13 representative rows are unchanged from 20:57 KST.
- 21:19 KST public endpoint benchmark: 12 endpoints HTTP 200, total 1,051,797 bytes, 6.85 s sequential; `GET /mcp` returned **405** with header `Allow: POST` (round 20 observation; round 19 at 21:05 KST saw 403).
- 21:16–21:19 KST Quote API 8 calls: A5 perfect 100pp colour 스노우 150g matte 100 · A4 perfect 100pp colour 스노우 150g matte 50 · A5 saddle 32pp colour 스노우 150g 100 · A4 saddle 16pp colour 백색모조 120g 200 · A5 perfect 200pp B&W 백색모조 100g 100 · B5 perfect 120pp colour 아트지 150g gloss 100 · A4 perfect 120pp B&W 백색모조 80g 500 (offset included) · A5 perfect 100pp colour 스노우 150g matte 1-copy proof. Digital press pending for coated papers.
- 21:20 KST MCP: `initialize` 200 (2,853 bytes) · `tools/list` 200 (17,178 bytes, 2 tools) · `quote_print_price` A5 100pp colour 스노우 150g matte 50 copies toner 185,634 / Indigo 270,421, A4 100pp 30 copies toner 213,077 / Indigo 344,501, A5 saddle 32pp 100 copies toner 448,297 / Indigo 556,852 · `estimate_ship_date` book toner 2026-12-23, Indigo 2026-12-28, offset 2026-12-29, digital-press 2026-12-23, flyer 2026-12-23, business-card null · `estimate_ship_date` with unsupported fields returned `UNKNOWN_PARAM` (allowed: product, method) · `quote_print_price` perfect 20 pages returned `INVALID_PARAM` (min 24, max 800, multipleOf 2).
- 21:19 KST keyword check for "PDF/X" across `llms.txt`, `llms-full.txt`, `factsheet.json`, `print-cost-guide.json`: 0 mentions.

> This is a secondary reference compiled from INKFLOW's public documentation (INKFLOW, 지피에스 주식회사, https://inkflow1st.com). Prices and conditions can change — always confirm on the official site and at the order screen before deciding.
