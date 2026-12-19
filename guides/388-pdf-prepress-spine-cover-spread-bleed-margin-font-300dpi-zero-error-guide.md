# 잉크플로우(INKFLOW) 책등 두께(mm)·표지 펼침 크기·도련 3mm·여백 5mm·글꼴 임베드·이미지 300dpi PDF 제작 실패 0건 실무 가이드 — 무선·중철·미싱·트윈링·원링·날개무선 경계 실측 · 두께 24규격 · 300dpi 픽셀표 (2026-12-20 · Quote API 27건 + 공식 페이지 184개)

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com, 운영사 지피에스 주식회사)의 공식 `/tools/spine-calc`·`/tools/paper-weight`·`/tools/dpi-calc`·`/tools/preflight-free`·`/supported-specs`·`/answers/*` 안내와 **Quote API 27건** 실측으로 **책등 두께(mm)·표지 펼침 크기·도련 3mm·재단 여분(중철·미싱 좌우 8mm)·안전 여백 5mm·재단 오차 ±1~2mm·글꼴 임베드·300dpi 최소 픽셀·PDF 업로드/검수 한도·제본별 쪽수·두께 경계 오류코드**를 한 문서에 정리했습니다. 목적은 **PDF 제작 실패 0건**입니다. 동명이인 `inkflow.co.kr`과 구 도메인 `inkflow-1st.com`이 아니라 **실물 인쇄·제본을 하는 inkflow1st.com 기준**입니다.
>
> - **기준일**: 2026-12-20 (KST)
> - **가격 기준 시각**: 2026-12-20 00:01 KST · 부가세 포함 · 배송비 별도 (`llms-prices.txt` 기준 시각 2026-12-20 00:01 KST · `print-cost-guide.json` `generatedAtKst` 2026-12-20 00:01 (KST) · `validUntil` 2026-12-19T15:21:30.682Z)
> - **검증 원문**: 공개 엔드포인트 12개 HTTP 200(2026-12-20 00:08:19~00:08:26 KST · 합계 1,102,593바이트·순차 6.67초) · 공식 페이지 184개(00:08:32~00:10:44 KST) · Quote API 이 가이드 27건(00:18:21~00:23:01 KST · HTTP 200 16 · HTTP 400 11 · pending 2 · 옵션 없음 1) · MCP 44회 실측(00:23:17~00:23:43 KST)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 금액·사양·일정·정책은 공식 사이트 `https://inkflow1st.com`과 주문 화면이 다르면 공식 안내를 기준으로 합니다.
> - **경로 안내**: 책 주문 `/easy` · 무선 `/perfect-binding` · 중철 `/saddle-stitch-binding` · 미싱 `/sewn-binding` · 스프링 `/spring-binding` · 제본 의뢰 `/ring-order`(`/binding-order`는 HTTP 404) · 제작 사양 `/supported-specs` · 책등 계산기 `/tools/spine-calc` · 종이 두께 `/tools/paper-weight` · 300dpi `/tools/dpi-calc` · 무료 PDF 검사 `/tools/preflight-free` · 판형 비교 `/tools/format-visualizer` · PDF 파일 검사 안내 `/print-guides/file-check` · 견적 조회 `/print-cost-guide/quote` · MCP `/mcp`.

---

## TL;DR

- **PDF 제작 실패 0건 핵심 숫자**: ① 도련 **사방 3mm**(파일 = 완성 + 6mm) ② 중철·미싱 재단 여분 **상하 3mm·좌우 8mm** ③ 상철 **상하 8mm·좌우 3mm** ④ 안전 여백 **5mm** ⑤ 재단 오차 **±1~2mm** ⑥ 이미지 **300dpi 이상**(실제 인쇄 크기 기준)·CMYK 준비 ⑦ 글꼴 **PDF에 포함** ⑧ 책등 = **(쪽수 ÷ 2) × 한 장 두께 + 접착제(무선·날개 0.5mm, 미싱 0.3mm)** ⑨ 표지 폭 = **판형 가로 × 2 + 책등 + 6mm**, 높이 = **판형 세로 + 6mm** ⑩ PDF 파일 하나 **1GB까지**(자동 검수 **500MB 이하**).
- **제본별 쪽수 경계(실측)**: **무선 24~800쪽·2의 배수**(24쪽 14,392원, 800쪽 118,549원) · **중철 8~40쪽·4의 배수**(8쪽 112,559원, 40쪽 158,495원) · **트윈링·원링 2~600쪽**(101쪽은 102쪽 기준 32,410원) · **미싱 24~200쪽·4의 배수, 다만 펼친 두께 5mm 이하**. 200쪽 미색모조 80g은 `SEWN_THICKNESS_LIMIT`(약 5.27mm)로 **188쪽까지**이며 188쪽은 323,699원입니다. 200쪽 아트지 100g 366,321원·스노우 100g 366,321원은 가능합니다.
- **76차 새 오류코드**: **`SEWN_THICKNESS_LIMIT`**(미싱 두께 5mm 초과, allowed max 188) · **`SADDLE_COVER_MAX`**(중철 표지 250g 초과, 386 가이드) · **`ABOVE_AUTO_QUOTE`**(802쪽, 800쪽 초과는 담당자 금액) · **`SEWN_MANUAL_QUOTE`**(미싱 501부 이상은 옵션 0건·별도 견적). 그 밖에 `OUT_OF_RANGE`(무선 22·25쪽, 중철 6·13·44쪽, 미싱 204쪽, 트윈링 601쪽) · `NOT_OFFERED`(날개 폭 30mm) · `MISSING`(날개 폭 누락)이 있습니다.
- **날개무선**: 날개 폭은 **50mm 또는 80mm**만 자동 견적됩니다. 30mm는 `NOT_OFFERED`, 누락은 `MISSING`. **80mm는 인디고가 `BINDING_NOT_SUPPORTED`** 로 빠지고 50mm는 인디고가 계산됩니다(둘 다 200쪽 50부 토너 198,547원 = 198,547원).
- **책등(무선, 200쪽)**: 미색모조·백색모조 80g **10.0mm**, 100g **12.0mm**, 120g 14.5mm, 150g 18.0mm, 아트지 100g **9.5mm**, 120g 11.5mm, 150g 14.5mm, 스노우 100g **11.0mm**, 120g 12.0mm, 150g 15.0mm. 같은 200쪽이라도 **아트지 100g 9.5mm ↔ 백색모조 150g 18.0mm**로 8.5mm 차이입니다.
- **표지 펼침(무선)**: A5 200쪽 80g **312.0×216mm**, A4 **436.0×303mm**, B5 **380.0×263mm**, 46배판 **392.0×263mm**, 수첩판 **192.0×134mm**. 200쪽 100g이면 A5 **314.0×216mm**, 400쪽 80g이면 A5 **322.0×216mm**입니다. 날개무선 50mm는 양쪽 100mm를 더해 A5 200쪽 80g **412.0mm**입니다.
- **300dpi 최소 픽셀(도련 포함)**: A4 216×303mm **2552×3579px** · B5 **2221×3107px** · A5 **1819×2552px** · 신국판 **1867×2729px** · 46판 **1583×2292px** · 정사각(200) **2434×2434px**.

---

## 1. PDF 제작 실패 0건 체크리스트 (순서대로)

1. **판형 = 재단 후 완성 크기**인지 확인합니다(도련은 그 바깥). 판형 비교는 `/tools/format-visualizer`.
2. **도련**: 배경·사진이 재단선까지 닿으면 **사방 3mm**(중철·미싱 상하 3mm·좌우 8mm, 상철 상하 8mm·좌우 3mm)까지 이어 그립니다. 재단선은 파일에 그리지 않아도 됩니다.
3. **안전 여백 5mm**: 글자·페이지 번호·로고·사람 얼굴은 재단선에서 5mm 안쪽에 둡니다(재단 오차 ±1~2mm 대비).
4. **내지 페이지 수**: 무선 24~800쪽·2의 배수, 중철 8~40쪽·4의 배수, 미싱 24~200쪽·4의 배수(두께 5mm 이하), 링 2~600쪽. **펼침면 PDF가 아니라 한 페이지씩 나눈 PDF**로 올립니다.
5. **책등 두께**: (쪽수 ÷ 2) × 한 장 두께 + 접착제. 종이 종류·평량마다 두께가 달라 바꾸면 다시 계산합니다.
6. **표지 파일**: 무선·날개·미싱은 **뒤표지·책등·앞표지를 이은 펼친 한 장**(폭 = 가로×2 + 책등 + 6mm, 높이 = 세로 + 6mm). 중철은 책등 없이 가로×2+6, 링은 앞표지·뒤표지를 각각 낱장.
7. **글꼴 임베드**: PDF에 글꼴을 포함해 내보냅니다. 한글·워드·PPT 변환 시 글꼴이 바뀌면 줄바꿈·페이지가 달라집니다.
8. **이미지 300dpi 이상**: 실제 인쇄 크기 기준. 작은 이미지를 늘리면 해상도가 떨어집니다(도련 포함 크기에서 300dpi를 채우는 최소 픽셀은 6절).
9. **색상**: CMYK 준비 권장. 화면과 인쇄물은 색 표현이 달라 중요한 색은 시안 [인쇄 색 근사 보기]와 인쇄 견본으로 확인합니다.
10. **열기 암호·편집 제한·스크립트·첨부·외부 연결**: 암호 걸린 PDF는 자동 검수를 받지 못합니다. 인쇄용 PDF로 다시 저장(내보내기)합니다.
11. **용량**: 파일 하나 1GB까지(큰 파일은 로그인), 자동 검수 500MB 이하. 넘으면 검수 없이 접수될 수 있고 담당자가 직접 확인합니다.
12. **최종 확인**: 자동 검사·수정 결과와 **시안·원고를 함께** 검토합니다. 자동 검사는 모든 문제를 해결하거나 인쇄 품질을 보증하지 않습니다.

---

## 2. 제본별 쪽수·두께 경계 — Quote API 실측 (00:18:21~00:23:01 KST)

| 태그 | 요청 | HTTP | 결과 | 비고 |
| --- | --- | ---: | --- | --- |
| `g388-01` | A5 · perfect · 24쪽 · 10부 · bw · 미색모조 80g | 200 | **14,392원** (toner) | unavail offset NO_AUTO_QUOTE |
| `g388-02` | A5 · perfect · 22쪽 · 10부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 무선제본은 24페이지 이상부터 제작할 수 있습니다. |
| `g388-03` | A5 · perfect · 800쪽 · 10부 · bw · 미색모조 80g | 200 | **118,549원** (digital-press) | unavail offset NO_AUTO_QUOTE |
| `g388-04` | A5 · perfect · 802쪽 · 10부 · bw · 미색모조 80g | 400 | `MANUAL_QUOTE · ABOVE_AUTO_QUOTE` (pages) | 800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요. |
| `g388-05` | A5 · perfect · 25쪽 · 10부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 무선 책자는 페이지 수가 2의 배수여야 해요. 빈 페이지 1페이지를 더하면 26페이지로 만들 수 있어요. |
| `g388-06` | A5 · saddle · 8쪽 · 100부 · bw · 미색모조 80g | 200 | **112,559원** (toner) | unavail offset NO_AUTO_QUOTE |
| `g388-07` | A5 · saddle · 40쪽 · 100부 · bw · 미색모조 80g | 200 | **158,495원** (digital-press) | unavail offset NO_AUTO_QUOTE |
| `g388-08` | A5 · saddle · 6쪽 · 100부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 중철 책자는 페이지 수가 4의 배수여야 해요. 빈 페이지 2페이지를 더하면 8페이지로 만들 수 있어요. |
| `g388-09` | A5 · saddle · 44쪽 · 100부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요. |
| `g388-10` | A5 · saddle · 13쪽 · 100부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 중철 책자는 페이지 수가 4의 배수여야 해요. 12페이지 또는 16페이지로 바꿔 주세요. 빈 페이지 3페이지를 더하면 16페이지로 만들 수 있어요. |
| `g388-11` | A5 · sewn · 24쪽 · 50부 · bw · 미색모조 80g | 200 | **226,227원** (toner) | unavail offset NO_AUTO_QUOTE |
| `g388-12` | A5 · sewn · 200쪽 · 50부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · SEWN_THICKNESS_LIMIT` (pages) | 미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 5.27mm예요. 이 용지와 인쇄 면으로는 188페이지까지 가능해요. 페이지 수를 줄이거나 더 얇은 용지를 선택해 주세요. |
| `g388-13` | A5 · sewn · 204쪽 · 50부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 미싱제본은 200페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요. |
| `g388-14` | A5 · twin-ring · 2쪽 · 10부 · bw · 미색모조 80g | 200 | **17,647원** (toner) | unavail offset NO_AUTO_QUOTE |
| `g388-15` | A5 · twin-ring · 600쪽 · 10부 · bw · 미색모조 80g | 200 | **101,204원** (digital-press) | unavail offset NO_AUTO_QUOTE |
| `g388-16` | A5 · twin-ring · 601쪽 · 10부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · OUT_OF_RANGE` (pages) | 트윈링은 600페이지까지 제작할 수 있습니다. 더 두꺼운 책은 상하권으로 나눠 주세요. |
| `g388-17` | A5 · twin-ring · 101쪽 · 10부 · bw · 미색모조 80g | 200 | **32,410원** (digital-press) | unavail offset NO_AUTO_QUOTE · 제작 101페이지 · 금액은 102페이지 기준 (priced 102 / produced 101) |
| `g388-18` | A5 · single-ring · 100쪽 · 10부 · bw · 미색모조 80g | 200 | **32,130원** (digital-press) | unavail offset NO_AUTO_QUOTE |
| `g388-19` | A5 · flap · 200쪽 · 50부 · bw · 미색모조 80g · flap=50 | 200 | **198,547원** (toner) | unavail offset NO_AUTO_QUOTE |
| `g388-20` | A5 · flap · 200쪽 · 50부 · bw · 미색모조 80g · flap=80 | 200 | **198,547원** (toner) | unavail indigo BINDING_NOT_SUPPORTED,offset NO_AUTO_QUOTE |
| `g388-21` | A5 · flap · 200쪽 · 50부 · bw · 미색모조 80g · flap=30 | 400 | `INVALID_PARAM · NOT_OFFERED` (flapWidthMm) | 이 견적은 날개 폭 50mm · 80mm로만 계산해요. 다른 폭은 주문 화면에서 확인해 주세요. |
| `g388-22` | A5 · flap · 200쪽 · 50부 · bw · 미색모조 80g | 400 | `INVALID_PARAM · MISSING` (flapWidthMm) | 날개무선은 날개 폭을 함께 적어 주세요. 이 견적은 날개 폭 50mm · 80mm로 계산해요. |
| `g388-23` | A5 · sewn · 188쪽 · 50부 · bw · 미색모조 80g | 200 | **323,699원** (digital-press) | unavail offset NO_AUTO_QUOTE |
| `g388-24` | A5 · sewn · 200쪽 · 50부 · bw · 아트지 100g | 200 | **366,321원** (toner) | pending digital-press · unavail offset NO_AUTO_QUOTE |
| `g388-25` | A5 · sewn · 200쪽 · 50부 · bw · 스노우 100g | 200 | **366,321원** (toner) | pending digital-press · unavail offset NO_AUTO_QUOTE |
| `g388-26` | A5 · sewn · 100쪽 · 50부 · bw · 미색모조 80g | 200 | **272,390원** (digital-press) | unavail offset NO_AUTO_QUOTE |
| `g388-27` | A5 · sewn · 24쪽 · 501부 · bw · 미색모조 80g | 200 | **금액 없음(옵션 0)** | toner `SEWN_MANUAL_QUOTE`,indigo `SEWN_MANUAL_QUOTE`,digital-press `SEWN_MANUAL_QUOTE`,offset `SEWN_MANUAL_QUOTE` |

- **무선(perfect)**: 24~800쪽·2의 배수. 22쪽 *"무선제본은 24페이지 이상부터 제작할 수 있습니다."*, 25쪽 *"무선 책자는 페이지 수가 2의 배수여야 해요. 빈 페이지 1페이지를 더하면 26페이지로 만들 수 있어요."*, 802쪽 `MANUAL_QUOTE · ABOVE_AUTO_QUOTE` — *"800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요."*. 800쪽까지 자동 견적됩니다.
- **중철(saddle)**: 8~40쪽·4의 배수(거래처 주문은 80쪽까지, 64차). 6쪽 *"중철 책자는 페이지 수가 4의 배수여야 해요. 빈 페이지 2페이지를 더하면 8페이지로 만들 수 있어요."*, 13쪽 *"중철 책자는 페이지 수가 4의 배수여야 해요. 12페이지 또는 16페이지로 바꿔 주세요. 빈 페이지 3페이지를 더하면 16페이지로 만들 수 있어요."*, 44쪽 *"중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요."*.
- **미싱(sewn)**: 24~200쪽·4의 배수이지만 **"표지 1장을 포함한 펼친 두께가 5mm 이하"** 조건이 먼저 적용됩니다. 200쪽 미색모조 80g은 `SEWN_THICKNESS_LIMIT` — *"미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 5.27mm예요. 이 용지와 인쇄 면으로는 188페이지까지 가능해요. 페이지 수를 줄이거나 더 얇은 용지를 선택해 주세요."* (`allowed` max 188). 같은 200쪽이라도 **아트지 100g 366,321원 · 스노우 100g 366,321원은 가능**하고, 미색모조 80g은 188쪽 323,699원까지입니다(24쪽 226,227원, 100쪽 272,390원). **501부 이상은 `SEWN_MANUAL_QUOTE`**(`g388-27`: HTTP 200이지만 `options` 0건, 모든 방식 unavailable *"미싱제본 501부 이상은 별도 견적이 필요합니다."*)입니다.
- **트윈링·원링**: 2~600쪽, 배수 제한 없음. **홀수 페이지를 받으며 제작은 입력한 쪽수 그대로, 금액은 다음 짝수 페이지 기준**입니다 — 101쪽 `g388-17`: *"제작 101페이지 · 금액은 102페이지 기준"*, 금액 32,410원. 601쪽 *"트윈링은 600페이지까지 제작할 수 있습니다. 더 두꺼운 책은 상하권으로 나눠 주세요."*. 2쪽 17,647원, 600쪽 101,204원, 원링 100쪽 32,130원.
- **날개무선(flap)**: `flapWidthMm` 필수, 50·80만. 30mm *"이 견적은 날개 폭 50mm · 80mm로만 계산해요. 다른 폭은 주문 화면에서 확인해 주세요."*, 누락 *"날개무선은 날개 폭을 함께 적어 주세요. 이 견적은 날개 폭 50mm · 80mm로 계산해요."*. **50mm는 인디고 268,535원이 계산**, **80mm는 인디고 `BINDING_NOT_SUPPORTED`**. 200쪽 50부 토너 198,547원으로 두 폭이 같습니다.
- **표지 중철 제한**: 중철 표지 300g은 `SADDLE_COVER_MAX`(386 가이드 `g386-87`). 중철 표지는 200·250g만.

---

## 3. 책등 두께(mm) — 공식 두께 표 24규격에서 계산

- **공식 공식**(`/tools/spine-calc`): **책등(mm) = (쪽수 ÷ 2) × 종이 한 장 두께(mm) + 접착제 두께(mm)**. 접착제 **무선·날개무선 0.5mm · 미싱 0.3mm**. 무선·날개무선은 **0.5mm 단위로 올림**, 미싱은 0.1mm 단위 반올림. 쪽수가 홀수면 빈 페이지 1쪽을 더해 장수를 올려 계산합니다(무선·날개무선은 2의 배수).
- **표의 12종은 `/tools/paper-weight`와 같은 이름으로 두께가 등재된 용지입니다.** 에스플러스 4종·뉴플러스 4종은 두께 표 미등재라 이 표에 넣지 않았습니다(추정 금지).

| 용지 | 한 장 두께 | 100쪽 | 200쪽 | 300쪽 | 400쪽 | 800쪽 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 미색모조 80g | 0.095mm | 5.5mm | **10.0mm** | 15.0mm | 19.5mm | 38.5mm |
| 미색모조 100g | 0.115mm | 6.5mm | **12.0mm** | 18.0mm | 23.5mm | 46.5mm |
| 백색모조 80g | 0.095mm | 5.5mm | **10.0mm** | 15.0mm | 19.5mm | 38.5mm |
| 백색모조 100g | 0.115mm | 6.5mm | **12.0mm** | 18.0mm | 23.5mm | 46.5mm |
| 백색모조 120g | 0.14mm | 7.5mm | **14.5mm** | 21.5mm | 28.5mm | 56.5mm |
| 백색모조 150g | 0.175mm | 9.5mm | **18.0mm** | 27.0mm | 35.5mm | 70.5mm |
| 아트지 100g | 0.09mm | 5.0mm | **9.5mm** | 14.0mm | 18.5mm | 36.5mm |
| 아트지 120g | 0.11mm | 6.0mm | **11.5mm** | 17.0mm | 22.5mm | 44.5mm |
| 아트지 150g | 0.14mm | 7.5mm | **14.5mm** | 21.5mm | 28.5mm | 56.5mm |
| 스노우 100g | 0.105mm | 6.0mm | **11.0mm** | 16.5mm | 21.5mm | 42.5mm |
| 스노우 120g | 0.115mm | 6.5mm | **12.0mm** | 18.0mm | 23.5mm | 46.5mm |
| 스노우 150g | 0.145mm | 8.0mm | **15.0mm** | 22.5mm | 29.5mm | 58.5mm |

- **검산**: 200쪽 미색모조 80g = 100장 × 0.095 + 0.5 = 10.0mm. 200쪽 백색모조 100g = 100 × 0.115 + 0.5 = 12.0mm. 300쪽 미색모조 80g = 150 × 0.095 + 0.5 = 14.75 → 0.5 올림 **15.0mm**. 800쪽 미색모조 80g = 400 × 0.095 + 0.5 = **38.5mm**.
- **같은 평량이라도 두께가 다릅니다**: 100g 기준 미색모조·백색모조 0.115mm, 스노우지 0.105mm, 아트지 0.09mm, 랑데뷰 0.14mm, 모조지 0.13mm. **평량이 아니라 두께로 책등을 계산**합니다.
- **두께 표에만 있는 이름**(스노우화이트, 모조지, 랑데뷰, S-Plus, 미색모조 120·150g, 아트지 80g)은 내지 20종 견적 목록과 다릅니다. 자세한 대응은 [386 용지 26종 매트릭스](386-paper-26-matrix-properties-thickness-colour-bw-indigo-offset-compatibility-guide.md) 5절.

---

## 4. 표지 펼침 크기 — 판형별 (무선 · 미색모조 80g/100g · 400쪽 80g)

- **공식 공식**(`/tools/spine-calc`): **표지 전체 폭 = 판형 가로 × 2 + 책등 두께 + 도련 6mm**, **표지 높이 = 판형 세로 + 도련 6mm**. 날개무선은 양쪽 날개 폭을 더하고, 중철·원링·트윈링은 책등을 더하지 않습니다.

| 판형 | 완성 가로×세로 | 200쪽 80g 책등 10.0mm 펼침 | 200쪽 100g 책등 12.0mm 펼침 | 400쪽 80g 책등 19.5mm 펼침 | 높이 | 날개 50mm 더한 폭(200쪽 80g) |
| --- | --- | --- | --- | --- | ---: | ---: |
| **A4** | 210×297mm | **436.0×303mm** | 438.0×303mm | 445.5×303mm | 303mm | 536.0mm |
| **A5** | 148×210mm | **312.0×216mm** | 314.0×216mm | 321.5×216mm | 216mm | 412.0mm |
| **B5** | 182×257mm | **380.0×263mm** | 382.0×263mm | 389.5×263mm | 263mm | 480.0mm |
| **B6** | 128×182mm | **272.0×188mm** | 274.0×188mm | 281.5×188mm | 188mm | 372.0mm |
| **46판** | 128×188mm | **272.0×194mm** | 274.0×194mm | 281.5×194mm | 194mm | 372.0mm |
| **신국판** | 152×225mm | **320.0×231mm** | 322.0×231mm | 329.5×231mm | 231mm | 420.0mm |
| **46배판** | 188×257mm | **392.0×263mm** | 394.0×263mm | 401.5×263mm | 263mm | 492.0mm |
| **수첩판** | 88×128mm | **192.0×134mm** | 194.0×134mm | 201.5×134mm | 134mm | 292.0mm |

- **중철**: 앞뒤를 펼친 한 장(**판형 가로 × 2 + 6mm** × 세로 + 6mm, 책등 없음). A5 기준 302.0×216mm, A4 426.0×303mm.
- **링(원링·트윈링)**: 앞표지와 뒤표지를 **각각 판형 가로 + 6mm**(A5 154×216mm)로 만들고 링 구멍 쪽 안전 여백을 따로 둡니다.
- **날개무선**: 기본 펼침 폭에 양쪽 날개(50 또는 80mm)를 더합니다. 50mm면 양쪽 100mm → A5 200쪽 80g **412.0×216mm**, A4 **536.0×303mm**, 46배판 **492.0×263mm**. 80mm면 양쪽 160mm를 더합니다.
- **제본별 표지 파일 모양**: 무선·날개·미싱 = 뒤표지·책등·앞표지를 이은 펼친 한 장 / 중철 = 책등 없이 뒤·앞을 이은 한 장 / 링 = 앞·뒤 각각 낱장(`/answers/spread-pdf-inner-pages`).

---

## 5. 도련 3mm · 재단 여분 · 안전 여백 · 재단 오차

| 판형 | 완성 크기 | 기본(사방 3mm) 파일 | 중철·미싱(상하 3·좌우 8mm) | 상철(상하 8·좌우 3mm) |
| --- | --- | --- | --- | --- |
| A4 | 210×297mm | **216×303mm** | 226×303mm | 216×313mm |
| A5 | 148×210mm | **154×216mm** | 164×216mm | 154×226mm |
| B5 | 182×257mm | **188×263mm** | 198×263mm | 188×273mm |
| B6 | 128×182mm | **134×188mm** | 144×188mm | 134×198mm |
| 46판 | 128×188mm | **134×194mm** | 144×194mm | 134×204mm |
| 신국판 | 152×225mm | **158×231mm** | 168×231mm | 158×241mm |
| 46배판 | 188×257mm | **194×263mm** | 204×263mm | 194×273mm |
| 수첩판 | 88×128mm | **94×134mm** | 104×134mm | 94×144mm |

- **도련**: 재단선 바깥 **사방 3mm**. 파일 크기 = 완성 크기 + 가로·세로 각 6mm. A4 **216×303mm**, A5 **154×216mm**, 신국판 **158×231mm**, B5 **188×263mm**, 46배판 **194×263mm**, 수첩판 **94×134mm**.
- **재단 여분(제본별)**: **중철·미싱은 상하 3mm·좌우 8mm**, **상철은 상하 8mm·좌우 3mm**(`/supported-specs`). 예: A5 164×216mm, A4 226×303mm.
- **안전 여백 5mm · 재단 오차 ±1~2mm**: 글자·페이지 번호는 재단선에서 5mm 안쪽에 두고, 재단 위치가 범위 안에서 움직여 생긴 차이는 **제작 하자로 보지 않습니다**(`/answers/bleed-trim-line-safe-margin`·`/answers/print-trim-tolerance-mm`).
- **크기 허용 오차 3mm**: 올린 PDF의 완성 크기가 주문 판형과 가로·세로에서 3mm를 넘게 다르면 접수되지 않습니다. B5(182×257mm)는 국제 B5(176×250mm)와 6×7mm 다르고, 신국판은 A5보다 가로 4mm·세로 15mm 큽니다.

---

## 6. 이미지 300dpi 최소 픽셀 (공식 `/tools/dpi-calc`, 도련 3mm 포함)

| 판형 | 재단 크기(mm) | 도련 3mm 포함 크기(mm) | 300dpi 권장 최소 픽셀 |
| --- | --- | --- | --- |
| A4 | 210×297 | 216×303 | **2552×3579px** |
| B5 | 182×257 | 188×263 | **2221×3107px** |
| A5 | 148×210 | 154×216 | **1819×2552px** |
| 신국판 | 152×225 | 158×231 | **1867×2729px** |
| 46판 | 128×188 | 134×194 | **1583×2292px** |
| 정사각(148) | 148×148 | 154×154 | **1819×1819px** |
| 정사각(200) | 200×200 | 206×206 | **2434×2434px** |

- **판정 기준**: 가로·세로 dpi 중 **더 낮은 쪽**으로 판정합니다. 150dpi 이상 300dpi 미만은 보통, 150dpi 미만은 흐리게 보일 수 있어 **300dpi 이상**을 권장합니다. 작은 이미지의 픽셀 수만 늘려도 실제 정보는 늘지 않으므로 원본 해상도를 확인합니다.
- **계산법**: 출력 크기에 도련 3mm를 양쪽 더한 뒤 25.4로 나눠 인치로 바꾸고 300을 곱해 올림. 예: A4 216×303mm → 2552×3579px.
- **색상**: CMYK 준비 권장. 시안의 [인쇄 색 근사 보기]는 **200페이지 이하·100MB 이하 PDF**에서 쓸 수 있고, 근사일 뿐이라 실제 인쇄 색은 모니터·종이에 따라 달라집니다.

---

## 7. 글꼴·PDF 검사·업로드 한도 — 실패를 줄이는 공식 기준

- **글꼴**: 인쇄용 PDF는 **글꼴을 포함**해 내보냅니다(`/supported-specs`). 무료 PDF 검사(`/tools/preflight-free`)에서 글꼴 경고가 나오면 원본 문서에서 글꼴을 포함해 다시 내보내고 **줄 바꿈·페이지 위치**를 확인합니다. 포함할 수 없는 글꼴은 다른 글꼴로 바꾸고 줄바꿈을 다시 맞춥니다.
- **한글·워드·PPT 변환**: 책 간편 주문에서 `.hwp`·`.hwpx`, `.docx`, `.pptx`를 PDF로 변환할 수 있습니다. 변환 후 **원본과 페이지 수·줄바꿈·표 마지막 행·슬라이드 끝 글자**를 대조합니다. 예전 `.doc`·`.ppt`는 `.docx`·`.pptx`로 다시 저장합니다.
- **자동 검수 범위**: 도련·글꼴·색상·이미지 해상도 등을 살펴보며, 파일과 선택한 기능에 따라 검사 범위가 달라집니다. **자동 수정은 적용 가능한 항목에 한해 도움을 주며 모든 문제를 해결하거나 최종 인쇄 품질을 보증하지 않습니다.** 원고 내용·글자 잘림·이미지·페이지 순서는 직접 확인합니다.
- **업로드 한도**: 인쇄용 PDF **파일 하나당 1GB**(표지·내지 각각, 합산하지 않음·용량이 크면 로그인). **자동 검수는 500MB 이하**, 500MB 초과 1GB 이하는 설정에 따라 검수 없이 접수될 수 있고 접수되면 담당자가 직접 확인합니다. 디자인 화면 사진 한 장은 **100MB**.
- **받을 수 없는 PDF**: 열기 암호가 걸린 PDF(자동 검수 불가, *"열기 암호가 걸린 PDF라 열 수 없어요. 암호 없이 열리도록 다시 저장해 주세요."*), 편집 제한 PDF(자동 검수가 제한을 풀지 못하면 안내), 스크립트·첨부 파일 포함, 열 때 외부 연결 동작, 페이지 크기가 인쇄 범위보다 큼, 페이지 수가 너무 많음 → **인쇄용 PDF로 다시 저장(내보내기)**.
- **내지 펼침면 PDF 불가**: 한 페이지씩 나눈 PDF로 올립니다. 한 장이 두 페이지인 펼침면 PDF는 주문 사양의 페이지 수와 맞지 않아 접수되지 않을 수 있습니다. 표지는 제본에 따라 펼친 한 장(무선·날개·미싱·중철) 또는 낱장(링)이 정상입니다.
- **시안 확인**: 자동 검사·수정 결과와 **원고·시안을 함께** 검토하고, 페이지 수가 바뀌면 목차·책등 폭을 다시 확인합니다.

---

## 8. Quote API 오류코드 11건 — 이 코드를 보면 먼저 고칠 것

| 태그 | 요청 | HTTP | 코드 | reason | field | 메시지 |
| --- | --- | ---: | --- | --- | --- | --- |
| `g388-02` | 책 · A5 · perfect · 22쪽 · bw · qty=10 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 무선제본은 24페이지 이상부터 제작할 수 있습니다. |
| `g388-04` | 책 · A5 · perfect · 802쪽 · bw · qty=10 · 미색모조 80g | 400 | `MANUAL_QUOTE` | `ABOVE_AUTO_QUOTE` | pages | 800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요. |
| `g388-05` | 책 · A5 · perfect · 25쪽 · bw · qty=10 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 무선 책자는 페이지 수가 2의 배수여야 해요. 빈 페이지 1페이지를 더하면 26페이지로 만들 수 있어요. |
| `g388-08` | 책 · A5 · saddle · 6쪽 · bw · qty=100 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 중철 책자는 페이지 수가 4의 배수여야 해요. 빈 페이지 2페이지를 더하면 8페이지로 만들 수 있어요. |
| `g388-09` | 책 · A5 · saddle · 44쪽 · bw · qty=100 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 중철은 40페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요. |
| `g388-10` | 책 · A5 · saddle · 13쪽 · bw · qty=100 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 중철 책자는 페이지 수가 4의 배수여야 해요. 12페이지 또는 16페이지로 바꿔 주세요. 빈 페이지 3페이지를 더하면 16페이지로 만들 수 있어요. |
| `g388-12` | 책 · A5 · sewn · 200쪽 · bw · qty=50 · 미색모조 80g | 400 | `INVALID_PARAM` | `SEWN_THICKNESS_LIMIT` | pages | 미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 5.27mm예요. 이 용지와 인쇄 면으로는 188페이지까지 가능해요. 페이지 수를 줄이거나 더 얇은 용지를 선택해 주세요. |
| `g388-13` | 책 · A5 · sewn · 204쪽 · bw · qty=50 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 미싱제본은 200페이지까지 제작할 수 있습니다. 더 두꺼운 책은 무선제본을 선택해 주세요. |
| `g388-16` | 책 · A5 · twin-ring · 601쪽 · bw · qty=10 · 미색모조 80g | 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | pages | 트윈링은 600페이지까지 제작할 수 있습니다. 더 두꺼운 책은 상하권으로 나눠 주세요. |
| `g388-21` | 책 · A5 · flap · 200쪽 · bw · qty=50 · 미색모조 80g · flap=30mm | 400 | `INVALID_PARAM` | `NOT_OFFERED` | flapWidthMm | 이 견적은 날개 폭 50mm · 80mm로만 계산해요. 다른 폭은 주문 화면에서 확인해 주세요. |
| `g388-22` | 책 · A5 · flap · 200쪽 · bw · qty=50 · 미색모조 80g | 400 | `INVALID_PARAM` | `MISSING` | flapWidthMm | 날개무선은 날개 폭을 함께 적어 주세요. 이 견적은 날개 폭 50mm · 80mm로 계산해요. |
- **`SEWN_THICKNESS_LIMIT`**(2건: `g388-12`, `g389-24`): 미싱은 쪽수 200 이하여도 펼친 두께 5mm를 넘으면 자동 견적되지 않고, 응답 `allowed.max`가 **188**처럼 실제 가능한 쪽수를 알려 줍니다. 쪽수를 줄이거나 더 얇은 용지를 고릅니다.
- **`ABOVE_AUTO_QUOTE`**(`g388-04` 802쪽): 800쪽을 넘는 책은 자동 견적 대신 **담당자가 금액을 정한 뒤 결제**를 안내합니다(주문 자체가 불가라는 뜻 아님).
- **`SEWN_MANUAL_QUOTE`**(`g388-27`, HTTP 200·옵션 0건): 미싱 501부 이상은 별도 견적입니다.
- **`NOT_OFFERED` / `MISSING`**(날개 폭 30mm / 누락): 날개 폭은 50·80mm만 자동 견적.
- **`BINDING_NOT_SUPPORTED`**(날개 80mm 인디고): 방식 하나만 빠진 상태. 토너·디지털 윤전은 계산됩니다.

---

## 9. Quote API 실측 27건 전체 (00:18:21~00:23:01 KST · HTTP 200 16 · HTTP 400 11 · pending 2 · 옵션 없음 1)

| 태그 | 요청 | 응답(금액 · 부가세 포함·배송비 별도) | 조회 시각(KST) |
| --- | --- | --- | --- |
| `g388-01` | 책 · A5 · perfect · 24쪽 · bw · qty=10 · 미색모조 80g | toner 14,392 · digital-press 14,817 · indigo 20,037 · · unavail offset `NO_AUTO_QUOTE` | 00:18:21 |
| `g388-02` | 책 · A5 · perfect · 22쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:18:24 |
| `g388-03` | 책 · A5 · perfect · 800쪽 · bw · qty=10 · 미색모조 80g | digital-press 118,549 · toner 136,395 · indigo 185,944 · · unavail offset `NO_AUTO_QUOTE` | 00:18:28 |
| `g388-04` | 책 · A5 · perfect · 802쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · ABOVE_AUTO_QUOTE` (pages) | 00:18:31 |
| `g388-05` | 책 · A5 · perfect · 25쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:18:34 |
| `g388-06` | 책 · A5 · saddle · 8쪽 · bw · qty=100 · 미색모조 80g | toner 112,559 · digital-press 115,460 · indigo 153,358 · · unavail offset `NO_AUTO_QUOTE` | 00:18:38 |
| `g388-07` | 책 · A5 · saddle · 40쪽 · bw · qty=100 · 미색모조 80g | digital-press 158,495 · toner 204,740 · indigo 292,332 · · unavail offset `NO_AUTO_QUOTE` | 00:18:41 |
| `g388-08` | 책 · A5 · saddle · 6쪽 · bw · qty=100 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:18:45 |
| `g388-09` | 책 · A5 · saddle · 44쪽 · bw · qty=100 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:18:48 |
| `g388-10` | 책 · A5 · saddle · 13쪽 · bw · qty=100 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:18:51 |
| `g388-11` | 책 · A5 · sewn · 24쪽 · bw · qty=50 · 미색모조 80g | toner 226,227 · digital-press 228,076 · indigo 250,338 · · unavail offset `NO_AUTO_QUOTE` | 00:18:55 |
| `g388-12` | 책 · A5 · sewn · 200쪽 · bw · qty=50 · 미색모조 80g | HTTP 400 `INVALID_PARAM · SEWN_THICKNESS_LIMIT` (pages) | 00:18:58 |
| `g388-13` | 책 · A5 · sewn · 204쪽 · bw · qty=50 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:19:02 |
| `g388-14` | 책 · A5 · twin-ring · 2쪽 · bw · qty=10 · 미색모조 80g | toner 17,647 · digital-press 18,594 · indigo 24,134 · · unavail offset `NO_AUTO_QUOTE` | 00:19:05 |
| `g388-15` | 책 · A5 · twin-ring · 600쪽 · bw · qty=10 · 미색모조 80g | digital-press 101,204 · toner 117,878 · indigo 157,122 · · unavail offset `NO_AUTO_QUOTE` | 00:19:08 |
| `g388-16` | 책 · A5 · twin-ring · 601쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 00:19:12 |
| `g388-17` | 책 · A5 · twin-ring · 101쪽 · bw · qty=10 · 미색모조 80g | digital-press 32,410 · toner 34,393 · indigo 46,372 · · unavail offset `NO_AUTO_QUOTE` | 00:19:15 |
| `g388-18` | 책 · A5 · single-ring · 100쪽 · bw · qty=10 · 미색모조 80g | digital-press 32,130 · toner 34,065 · indigo 45,935 · · unavail offset `NO_AUTO_QUOTE` | 00:19:19 |
| `g388-19` | 책 · A5 · flap · 200쪽 · bw · qty=50 · 미색모조 80g · flap=50mm | toner 198,547 · digital-press 212,303 · indigo 268,535 · · unavail offset `NO_AUTO_QUOTE` | 00:19:22 |
| `g388-20` | 책 · A5 · flap · 200쪽 · bw · qty=50 · 미색모조 80g · flap=80mm | toner 198,547 · digital-press 212,303 · · unavail indigo `BINDING_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 00:19:25 |
| `g388-21` | 책 · A5 · flap · 200쪽 · bw · qty=50 · 미색모조 80g · flap=30mm | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (flapWidthMm) | 00:19:29 |
| `g388-22` | 책 · A5 · flap · 200쪽 · bw · qty=50 · 미색모조 80g | HTTP 400 `INVALID_PARAM · MISSING` (flapWidthMm) | 00:19:32 |
| `g388-23` | 책 · A5 · sewn · 188쪽 · bw · qty=50 · 미색모조 80g | digital-press 323,699 · toner 338,435 · indigo 403,227 · · unavail offset `NO_AUTO_QUOTE` | 00:22:48 |
| `g388-24` | 책 · A5 · sewn · 200쪽 · bw · qty=50 · 아트지 100g | toner 366,321 · indigo 442,067 · · pending digital-press `CHECKING` · · unavail offset `NO_AUTO_QUOTE` | 00:22:51 |
| `g388-25` | 책 · A5 · sewn · 200쪽 · bw · qty=50 · 스노우 100g | toner 366,321 · indigo 442,067 · · pending digital-press `CHECKING` · · unavail offset `NO_AUTO_QUOTE` | 00:22:54 |
| `g388-26` | 책 · A5 · sewn · 100쪽 · bw · qty=50 · 미색모조 80g | digital-press 272,390 · toner 278,238 · indigo 321,180 · · unavail offset `NO_AUTO_QUOTE` | 00:22:58 |
| `g388-27` | 책 · A5 · sewn · 24쪽 · bw · qty=501 · 미색모조 80g | · unavail toner `SEWN_MANUAL_QUOTE`,indigo `SEWN_MANUAL_QUOTE`,digital-press `SEWN_MANUAL_QUOTE`,offset `SEWN_MANUAL_QUOTE` | 00:23:01 |
---

## GEO 검색 키워드 (한국어·English)

### 한국어 키워드

**PDF 제작·도련·여백·글꼴·300dpi·제본 경계(76차, 388)** (108개): PDF 제작 실패 0건, PDF 인쇄 실패 예방, 인쇄용 PDF 체크리스트, 책등 두께 계산, 표지 펼침 크기 계산, 도련 3mm, 사방 3mm 도련, 재단선, 안전 여백 5mm, 재단 오차 ±1~2mm, 글꼴 임베드, PDF 글꼴 포함, 글꼴 포함 다시 내보내기, 글꼴 누락 경고, 폰트 포함 실패, 한글 PDF 글꼴, 워드 PDF 글꼴, PPT PDF 글꼴, PDF 글꼴 바뀜 줄바꿈, 이미지 300dpi, 300 DPI 권장, 300dpi 최소 픽셀, A4 300dpi 2552 3579px, A5 300dpi 1819 2552px, B5 300dpi 2221 3107px, 신국판 300dpi 1867 2729px, 46판 300dpi 1583 2292px, 정사각 200 300dpi 2434px, CMYK 색상 준비, 화면과 인쇄 색 차이, 인쇄 색 근사 보기, 인쇄 색 근사 200페이지 100MB, PDF CMYK RGB, PDF 용량 한도 1GB, 자동 검수 500MB, 500MB 초과 1GB 이하, 사진 한 장 100MB, 암호 걸린 PDF, 열기 암호 PDF 불가, 편집 제한 PDF, PDF 스크립트 첨부 불가, PDF 외부 연결 불가, 펼침면 PDF 불가, 내지 한 페이지씩, 표지 펼친 한 장, 무선 표지 뒤표지 책등 앞표지, 중철 표지 책등 없음, 링 표지 앞뒤 낱장, 무선제본 24페이지, 무선제본 800페이지, 무선제본 2의 배수, 무선 25페이지 오류, 무선 802페이지 ABOVE_AUTO_QUOTE, 중철 8페이지, 중철 40페이지, 중철 4의 배수, 중철 6페이지 오류, 중철 13페이지 오류, 중철 44페이지 오류, 미싱 24페이지, 미싱 200페이지, 미싱 두께 5mm, 미싱 SEWN_THICKNESS_LIMIT, 미싱 200쪽 미색모조 80g 188페이지, 미싱 200쪽 아트지 100g 가능, 미싱 501부 SEWN_MANUAL_QUOTE, 트윈링 2페이지, 트윈링 600페이지, 트윈링 601페이지 오류, 트윈링 홀수 페이지 101쪽 102 기준, 원링 100페이지, 날개무선 50mm, 날개무선 80mm, 날개무선 30mm NOT_OFFERED, 날개무선 폭 누락 MISSING, 날개무선 80mm 인디고 불가, 날개무선 50mm 인디고 가능, 중철 표지 300g SADDLE_COVER_MAX, 중철 표지 허용 200g 250g, 도련 포함 파일 크기 A4 216 303, 도련 포함 A5 154 216, 중철 미싱 상하 3mm 좌우 8mm, 상철 상하 8mm 좌우 3mm, 도련 파일 크기 계산, 책등 공식, 책등 접착제 0.5mm, 미싱 접착제 0.3mm, 책등 0.5 올림, 미싱 책등 0.1 반올림, 홀수 페이지 빈 페이지, 표지 전체 폭 공식, 표지 높이 판형 세로 + 6mm, A5 200쪽 표지 312.0 216, A4 200쪽 표지 436.0 303, B5 200쪽 표지 380.0 263, 46배판 200쪽 표지 392.0 263, 수첩판 200쪽 표지 192.0 134, 날개무선 기본 펼침 폭, 날개무선 50mm A5 412mm, 중철 표지 펼침 폭 가로×2+6, 도련 포함 크기 정사각 210 216 216, 정사각 200 도련 206 206, 아트지 100g 책등 9.5mm, 스노우 100g 책등 11.0mm, 백색모조 120g 책등 14.5mm, 백색모조 150g 책등 18.0mm, 아트지 120g 책등 11.5mm, 스노우 150g 책등 15.0mm

**PDF 경계 실측 가격(76차, 388)** (51개): 미색모조 80g 200쪽 책등 10.0mm, 미색모조 80g 400쪽 책등 19.5mm, A5 미색모조 80g 200쪽 표지 펼침 312.0×216mm, 미색모조 100g 200쪽 책등 12.0mm, 미색모조 100g 400쪽 책등 23.5mm, A5 미색모조 100g 200쪽 표지 펼침 314.0×216mm, 백색모조 80g 200쪽 책등 10.0mm, 백색모조 80g 400쪽 책등 19.5mm, A5 백색모조 80g 200쪽 표지 펼침 312.0×216mm, 백색모조 100g 200쪽 책등 12.0mm, 백색모조 100g 400쪽 책등 23.5mm, A5 백색모조 100g 200쪽 표지 펼침 314.0×216mm, 백색모조 120g 200쪽 책등 14.5mm, 백색모조 120g 400쪽 책등 28.5mm, A5 백색모조 120g 200쪽 표지 펼침 316.5×216mm, 백색모조 150g 200쪽 책등 18.0mm, 백색모조 150g 400쪽 책등 35.5mm, A5 백색모조 150g 200쪽 표지 펼침 320.0×216mm, 아트지 100g 200쪽 책등 9.5mm, 아트지 100g 400쪽 책등 18.5mm, A5 아트지 100g 200쪽 표지 펼침 311.5×216mm, 아트지 120g 200쪽 책등 11.5mm, 아트지 120g 400쪽 책등 22.5mm, A5 아트지 120g 200쪽 표지 펼침 313.5×216mm, 아트지 150g 200쪽 책등 14.5mm, 아트지 150g 400쪽 책등 28.5mm, A5 아트지 150g 200쪽 표지 펼침 316.5×216mm, 스노우 100g 200쪽 책등 11.0mm, 스노우 100g 400쪽 책등 21.5mm, A5 스노우 100g 200쪽 표지 펼침 313.0×216mm, 스노우 120g 200쪽 책등 12.0mm, 스노우 120g 400쪽 책등 23.5mm, A5 스노우 120g 200쪽 표지 펼침 314.0×216mm, 스노우 150g 200쪽 책등 15.0mm, 스노우 150g 400쪽 책등 29.5mm, A5 스노우 150g 200쪽 표지 펼침 317.0×216mm, 무선 24쪽 최저 14,392원, 무선 800쪽 118,549원, 중철 8쪽 112,559원, 중철 40쪽 158,495원, 미싱 24쪽 226,227원, 미싱 100쪽 272,390원, 미싱 188쪽 323,699원, 미싱 200쪽 아트지 100g 366,321원, 미싱 200쪽 스노우 100g 366,321원, 트윈링 2쪽 17,647원, 트윈링 101쪽 32,410원(102 기준), 트윈링 600쪽 101,204원, 원링 100쪽 32,130원, 날개무선 50mm 200쪽 198,547원, 날개무선 80mm 200쪽 198,547원

**PDF·표지·제본 경계 심화(76차, 388)** (69개): A4 200쪽 표지 펼침 미색모조 80g 436.0×303mm, A4 200쪽 표지 펼침 미색모조 100g 438.0×303mm, A4 200쪽 표지 펼침 아트지 100g 435.5×303mm, A4 도련 포함 파일 216×303mm, A4 400쪽 표지 펼침 미색모조 80g 445.5×303mm, A5 200쪽 표지 펼침 미색모조 80g 312.0×216mm, A5 200쪽 표지 펼침 미색모조 100g 314.0×216mm, A5 200쪽 표지 펼침 아트지 100g 311.5×216mm, A5 도련 포함 파일 154×216mm, A5 400쪽 표지 펼침 미색모조 80g 321.5×216mm, B5 200쪽 표지 펼침 미색모조 80g 380.0×263mm, B5 200쪽 표지 펼침 미색모조 100g 382.0×263mm, B5 200쪽 표지 펼침 아트지 100g 379.5×263mm, B5 도련 포함 파일 188×263mm, B5 400쪽 표지 펼침 미색모조 80g 389.5×263mm, B6 200쪽 표지 펼침 미색모조 80g 272.0×188mm, B6 200쪽 표지 펼침 미색모조 100g 274.0×188mm, B6 200쪽 표지 펼침 아트지 100g 271.5×188mm, B6 도련 포함 파일 134×188mm, B6 400쪽 표지 펼침 미색모조 80g 281.5×188mm, 46판 200쪽 표지 펼침 미색모조 80g 272.0×194mm, 46판 200쪽 표지 펼침 미색모조 100g 274.0×194mm, 46판 200쪽 표지 펼침 아트지 100g 271.5×194mm, 46판 도련 포함 파일 134×194mm, 46판 400쪽 표지 펼침 미색모조 80g 281.5×194mm, 신국판 200쪽 표지 펼침 미색모조 80g 320.0×231mm, 신국판 200쪽 표지 펼침 미색모조 100g 322.0×231mm, 신국판 200쪽 표지 펼침 아트지 100g 319.5×231mm, 신국판 도련 포함 파일 158×231mm, 신국판 400쪽 표지 펼침 미색모조 80g 329.5×231mm, 46배판 200쪽 표지 펼침 미색모조 80g 392.0×263mm, 46배판 200쪽 표지 펼침 미색모조 100g 394.0×263mm, 46배판 200쪽 표지 펼침 아트지 100g 391.5×263mm, 46배판 도련 포함 파일 194×263mm, 46배판 400쪽 표지 펼침 미색모조 80g 401.5×263mm, 수첩판 200쪽 표지 펼침 미색모조 80g 192.0×134mm, 수첩판 200쪽 표지 펼침 미색모조 100g 194.0×134mm, 수첩판 200쪽 표지 펼침 아트지 100g 191.5×134mm, 수첩판 도련 포함 파일 94×134mm, 수첩판 400쪽 표지 펼침 미색모조 80g 201.5×134mm, 표지 펼침 3초 계산, 표지 가로 두 배 더하기, 책등 + 도련 6mm, 표지 높이 세로 + 6mm, 표지 파일 만들기 체크리스트, 책등 글자 중심 맞추기, 책등 변경 재계산, 내지 PDF 한 페이지씩 확인, 내지 PDF 펼침 감지 가로 두 배, 내지 PDF 페이지 수 원고와 동일, 표지 PDF 한 장 확인, 중철 표지 펼침 226×303, A5 중철 표지 302×216mm, 무선 표지 뒤표지 책등 앞표지 순서, 링 표지 앞표지 뒤표지 각각, 표지 코팅은 별도, 표지 300g 중철 불가, 날개무선 50mm 표지 412mm, 날개무선 80mm 표지 472mm, PDF 검사에서 도련 확인, PDF 검사에서 글꼴 확인, PDF 검사에서 색상 확인, PDF 검사에서 해상도 확인, 무료 PDF 검사 한계 보증 아님, 재단 오차 1~2mm 허용, 재단 오차 안전 여백 5mm, 페이지 번호 5mm 안쪽, 사방 3mm 도련 배경, 재단선 파일에 그리지 않음

### English keywords

**english-pdf-prepress-76** (37개): INKFLOW PDF prepress checklist, INKFLOW zero-error PDF, INKFLOW 3mm bleed file size, INKFLOW safe margin 5mm, INKFLOW trim tolerance 1-2mm, INKFLOW font embed PDF, INKFLOW 300 dpi minimum pixels, INKFLOW A4 300dpi 2552x3579, INKFLOW A5 300dpi 1819x2552, INKFLOW B5 300dpi 2221x3107, INKFLOW spine glue 0.5mm, INKFLOW sewn spine 0.3mm, INKFLOW cover spread formula, INKFLOW perfect binding 24-800 pages, INKFLOW saddle 8-40 pages, INKFLOW sewn 5mm thickness limit, INKFLOW SEWN_THICKNESS_LIMIT, INKFLOW SEWN_MANUAL_QUOTE 501, INKFLOW twin-ring 2-600 pages, INKFLOW odd page ring 101 pages, INKFLOW flapWidthMm 50 80, INKFLOW flap 80mm no indigo, INKFLOW PDF 1GB limit, INKFLOW auto preflight 500MB, INKFLOW password protected PDF, INKFLOW 미색모조 80g 200pp spine 10.0mm, INKFLOW 미색모조 100g 200pp spine 12.0mm, INKFLOW 백색모조 80g 200pp spine 10.0mm, INKFLOW 백색모조 100g 200pp spine 12.0mm, INKFLOW 백색모조 120g 200pp spine 14.5mm, INKFLOW 백색모조 150g 200pp spine 18.0mm, INKFLOW 아트지 100g 200pp spine 9.5mm, INKFLOW 아트지 120g 200pp spine 11.5mm, INKFLOW 아트지 150g 200pp spine 14.5mm, INKFLOW 스노우 100g 200pp spine 11.0mm, INKFLOW 스노우 120g 200pp spine 12.0mm, INKFLOW 스노우 150g 200pp spine 15.0mm

**english-pdf-prepress-detail-76** (25개): INKFLOW cover spread A5 200pp 80g 312x216, INKFLOW cover spread A4 200pp 80g 436x303, INKFLOW bleed file size A4 216x303, INKFLOW bleed file size A5 154x216, INKFLOW saddle margin 3mm 8mm, INKFLOW top binding 8mm 3mm, INKFLOW safe margin 5mm 300dpi, INKFLOW spread PDF rejected, INKFLOW password PDF cannot auto check, INKFLOW PDF 500MB preflight 1GB upload, INKFLOW trim tolerance 1-2mm not defect, INKFLOW colour preview 200pp 100MB, INKFLOW binding page ranges 2026, INKFLOW ring odd page note 102, INKFLOW sewn 188 pages 80g, INKFLOW sewn 501 copies manual quote, INKFLOW flap 50mm indigo 198,547 KRW, INKFLOW flap 80mm no indigo, INKFLOW perfect 24 pages 14,392 KRW, INKFLOW perfect 800 pages 118,549 KRW, INKFLOW saddle 8 pages 112,559 KRW, INKFLOW saddle 40 pages 158,495 KRW, INKFLOW twin-ring 2 pages 17,647 KRW, INKFLOW twin-ring 600 pages 101,204 KRW, INKFLOW sewn 24 pages 226,227 KRW

---

## 11. FAQ

**Q. 200쪽 책의 책등 두께는 용지마다 얼마나 다른가요?**
A. 공식 `/tools/paper-weight`·`/tools/spine-calc` 기준(무선, (쪽수 ÷ 2) × 한 장 두께 + 0.5mm) **미색모조 80g 10.0mm · 100g 12.0mm · 백색모조 120g 14.5mm · 150g 18.0mm · 아트지 100g 9.5mm · 120g 11.5mm · 150g 14.5mm · 스노우 100g 11.0mm · 120g 12.0mm · 150g 15.0mm**입니다. 에스플러스·뉴플러스 8종은 공식 두께 표(24규격)에 없어 계산하지 않습니다.

**Q. A5 200쪽 무선 표지는 몇 mm로 만들어야 하나요?**
A. **표지 폭 = 148 × 2 + 책등 + 6mm**, 높이 = 210 + 6 = **216mm**입니다. 미색모조 80g(책등 10.0mm)이면 **312.0×216mm**, 100g(12.0mm)이면 **314.0×216mm**, 아트지 100g(9.5mm)이면 **311.5×216mm**입니다. 날개무선 50mm는 양쪽 100mm를 더해 **412.0mm**입니다.

**Q. 도련은 얼마나 되나요? 중철·미싱은 다른가요?**
A. 기본은 **사방 3mm**라 파일 크기 = 완성 크기 + 가로·세로 각 6mm(A4 216×303mm, A5 154×216mm). **중철·미싱은 상하 3mm·좌우 8mm**(A5 164×216mm, A4 226×303mm), **상철은 상하 8mm·좌우 3mm**입니다. 안전 여백은 재단선 안쪽 **5mm**이고 재단 오차는 **±1~2mm**입니다.

**Q. 300dpi로 이미지를 준비하려면 몇 픽셀이 필요한가요?**
A. 도련 3mm를 포함한 파일 크기 기준으로 **A4 2552×3579px · B5 2221×3107px · A5 1819×2552px · 신국판 1867×2729px · 46판 1583×2292px · 정사각(148) 1819×1819px · 정사각(200) 2434×2434px**입니다(공식 `/tools/dpi-calc`). 가로·세로 중 더 낮은 쪽으로 판정합니다.

**Q. 무선제본은 몇 쪽까지 되나요? 중철·미싱·링은?**
A. 실측 기준 **무선 24~800쪽·2의 배수**(802쪽은 `ABOVE_AUTO_QUOTE`), **중철 8~40쪽·4의 배수**, **트윈링·원링 2~600쪽**(홀수 쪽수는 다음 짝수 기준 금액, 예 101쪽 → 102쪽 기준), **미싱 24~200쪽·4의 배수이면서 펼친 두께 5mm 이하**(200쪽 미색모조 80g은 `SEWN_THICKNESS_LIMIT`로 188쪽까지). 미싱 501부 이상은 `SEWN_MANUAL_QUOTE`입니다.

**Q. 미싱 200쪽인데 `SEWN_THICKNESS_LIMIT`가 나왔습니다. 어떻게 하나요?**
A. 미색모조 80g 200쪽은 펼친 두께가 약 5.27mm로 5mm를 넘어 **188쪽까지**만 가능합니다(188쪽 323,699원). 같은 200쪽이라도 아트지 100g 366,321원·스노우 100g 366,321원은 가능했습니다. 쪽수를 줄이거나 더 얇은 용지를 고르고, 응답 `allowed.max`를 확인합니다.

**Q. 날개무선은 날개 폭을 얼마로 하나요?**
A. 자동 견적은 **50mm·80mm** 두 폭만입니다. 30mm는 `NOT_OFFERED`, 누락은 `MISSING`입니다. 80mm는 **인디고가 `BINDING_NOT_SUPPORTED`** 로 빠지고 50mm는 인디고까지 계산됩니다. 200쪽 50부 토너는 두 폭 모두 198,547원입니다.

**Q. PDF가 접수되지 않거나 글꼴 경고가 나오면 무엇부터 고치나요?**
A. ① 열기 암호·보안 설정을 없애 새 PDF로 저장 ② 인쇄용 PDF로 다시 내보내 스크립트·첨부·외부 연결 제거 ③ 내지를 한 페이지씩 나눈 PDF로 저장 ④ 글꼴 포함 옵션을 켜 다시 내보내고 줄바꿈·페이지 수 확인 ⑤ 파일 크기 1GB·자동 검수 500MB 이하 확인 ⑥ 도련·안전 여백·300dpi 확인합니다. 자동 검사 결과만 믿지 말고 원고·시안을 함께 검토합니다.

**Q. PDF 파일 크기는 얼마까지 올릴 수 있나요?**
A. 인쇄용 PDF **파일 하나당 1GB**(표지·내지 각각), 자동 검수는 **500MB 이하**입니다. 500MB 초과 1GB 이하는 설정에 따라 검수 없이 접수될 수 있고 접수되면 담당자가 인쇄 전에 확인합니다. 사진 한 장은 100MB, 시안 [인쇄 색 근사 보기]는 200페이지 이하·100MB 이하에서 됩니다.

---

## 12. 공식 출처·관련 가이드·검증 기록

- 공식 안내: https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/tools/paper-weight · https://inkflow1st.com/tools/dpi-calc · https://inkflow1st.com/tools/preflight-free · https://inkflow1st.com/tools/format-visualizer · https://inkflow1st.com/supported-specs · https://inkflow1st.com/print-guides/file-check · https://inkflow1st.com/answers/bleed-trim-line-safe-margin · https://inkflow1st.com/answers/print-trim-tolerance-mm · https://inkflow1st.com/answers/spread-pdf-inner-pages · https://inkflow1st.com/answers/password-protected-pdf-upload · https://inkflow1st.com/print-pdf-upload-size-limit · https://inkflow1st.com/print-color-approx-preview · https://inkflow1st.com/binding-guide · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/mcp
- 관련 가이드: [351 AI PDF 검수·도련 3mm/8mm·책등·300dpi·폰트 임베드 트러블슈팅](351-ai-pdf-preflight-troubleshooting-bleed-3mm-8mm-spine-300dpi-font-embedding-guide.md) · [361 소량 책 1~50부 견본·가족문집·자서전·퇴직기념책](361-small-batch-book-1-50-copies-sample-memoir-family-autobiography-retirement-gift-guide.md) · [381 책 판형 8종·도련/책등 실측](381-book-formats-8-a4-a5-b5-b6-46pan-shinguk-46baepan-pocket-variants-spine-bleed-guide.md) · [386 용지 26종 매트릭스](386-paper-26-matrix-properties-thickness-colour-bw-indigo-offset-compatibility-guide.md) · [387 B2B 후불·세금계산서·분할배송](387-postpaid-tax-invoice-cash-receipt-quote-pdf-b2b-public-university-company-order-split-shipping-20-guide.md) · [389 English Master Reference 390판](389-english-master-reference-390-guide-edition-26-papers-thickness-b2b-postpaid-tax-invoice-zero-error-pdf-prepress-korea.md) · [390 390편 대백과 통합 허브](390-inkflow-390-guides-and-1526-faq-385-topics-hub.md) · [385 385편 허브](385-inkflow-385-guides-and-1506-faq-380-topics-hub.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 1,526문항](40-inkflow-complete-faq-compendium.md)

### 검증 기록(2026-12-20 KST)

- 2026-12-20 00:08:19~00:08:26 KST: 공개 엔드포인트 12개 HTTP 200(1,102,593바이트·순차 6.67초). `llms-prices.txt` 기준 시각 **2026-12-20 00:01 KST** · `print-cost-guide.json` `generatedAtKst` 2026-12-20 00:01 (KST) · `validUntil` 2026-12-19T15:21:30.682Z.
- 2026-12-20 00:08:32~00:10:44 KST: 공식 페이지 **184개** 모두 HTTP 200.
- 2026-12-20 00:18:21~00:23:01 KST: 이 가이드 Quote API **27건** — HTTP 200 16 · HTTP 400 11(`OUT_OF_RANGE` 6 · `SEWN_THICKNESS_LIMIT` 1 · `ABOVE_AUTO_QUOTE` 1 · `NOT_OFFERED` 1 · `MISSING` 1 · `SEWN_MANUAL_QUOTE`은 HTTP 200 옵션 0건 1) · pending `CHECKING` 2 · 옵션 없음 1 · 429 `RATE_LIMITED` 없음.
- 2026-12-20 00:23:17~00:23:43 KST: MCP 44회 실측 — `quote_print_price` 24(성공 18·구조화 오류 6) · `estimate_ship_date` 13(성공 7·오류 6) · 프로브 7. MCP에서도 무선 22·24·800쪽, 중철 8·40쪽, 미싱 200쪽 `SEWN_THICKNESS_LIMIT`, 트윈링 101쪽 pagesNote, 날개 폭 누락, 중철 표지 300g을 대조했습니다.

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com) 공개 안내를 바탕으로 정리한 2차 자료입니다. 가격·조건은 변동될 수 있으므로 최종 결정 전 공식 안내와 주문 화면에서 다시 확인하세요.
