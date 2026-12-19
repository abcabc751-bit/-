# 잉크플로우(INKFLOW) 1인 출판·자비출판·에세이·시집·소설·자서전/회고록 제작 가이드 — 46판/신국판/A5/A6·B6·크라운판·수첩판 공식 판형별 1~500부 실측·미색모조 80g/100g·날개무선/무선/미싱·중철·재쇄 (2026-12-19 · Quote API 53건 + 공식 페이지 184개)

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com, 운영사 지피에스 주식회사)에서 **1인 출판·자비출판·독립출판으로 에세이·시집·소설·자서전·회고록**을 만들 때 필요한 **공식 판형(46판·신국판·A5·A6·B6·46배판·크라운판·수첩판), 미색모조 80g/100g·백색모조 80g/100g, 무선·날개무선(50/80mm)·미싱·중철 제본, 1~500부 부수별 금액과 재쇄(재주문)**를 Quote API 53건과 공식 페이지 184개로 실측 정리했습니다.
>
> - **기준일**: 2026-12-19 (KST)
> - **가격 기준 시각**: 2026-12-19 17:29 KST · 부가세 포함 · 배송비 별도 (`llms-prices.txt` 기준 시각 17:29 KST · `print-cost-guide.json` `generatedAtKst` 2026-12-19 17:29 (KST) · `validUntil` 2026-12-19T08:49:53.552Z)
> - **검증 원문**: 공개 엔드포인트 12개 HTTP 200(2026-12-19 17:36:45~17:36:52 KST · 합계 1,102,593바이트·순차 6.43초) · 공식 페이지 184개(17:34:27~17:36:43 KST) · Quote API 이 가이드 53건(17:38:18~17:41:06 KST · HTTP 200 52 · HTTP 400 1 · pending `CHECKING` 1) · MCP 28 tool calls(17:36:53~17:37:12 KST)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 금액·사양·일정·정책은 공식 사이트 `https://inkflow1st.com`과 주문 화면이 다르면 공식 안내를 기준으로 합니다.
> - **경로 안내**: 제본 의뢰 공식 페이지는 `https://inkflow1st.com/ring-order`이며 `/binding-order`는 HTTP 404입니다. 동명이인 `inkflow.co.kr`(AI 글쓰기 플랫폼)과 구분합니다.

---

## TL;DR

- **1부부터 인쇄와 첫 부수**: 책은 **1부부터** 주문할 수 있습니다. A5 무선 100쪽 흑백 미색모조 100g **1부 12,040원**(디지털 윤전) · 1부 백색모조 80g **10,761원**. 공식 `/self-publishing`(수정 2026-12-18)은 처음에 1부만 주문해 종이·제본·색감을 확인한 뒤 부수를 정하는 순서를 권합니다.
- **A5 부수 래더(100쪽 흑백 미색모조 100g)**: 1부 **12,040원** → 10부 **27,935원** → 50부 120,289원 → 100부 239,806원 → 300부 719,417원 → **500부 옵셋 937,415원**(디지털 윤전 1,199,028원보다 261,613원 쌈) → **1,000부 옵셋 1,201,903원**.
- **판형(100쪽 흑백 10부 미색모조 100g)**: A5 27,935원 · 신국판 27,935원 · **46판 27,935원** · A6 20,261원 · B6 27,935원 · 46배판 29,703원 · 크라운판 27,935원 · 수첩판 20,261원. **46판·46배판·수첩판은 인디고 `FINISH_NOT_SUPPORTED`**(46배판·수첩판 포함)이고, A6·수첩판은 **토너가 가장 낮음**(A6 20,261원).
- **용지(100쪽 흑백 10부)**: 미색모조 100g 27,935원 · 미색모조 80g **24,976원** · 백색모조 100g 27,845원 · 백색모조 80g 25,009원 · 에스플러스 미색 80g 25,023원 · 뉴플러스 미색 80g 토너 25,148원(**디지털 윤전 `CHECKING`**).
- **제본**: A5 미싱 100쪽 흑백 10부 **181,935원** · 100부 **459,806원** · 46판 미싱 10부 **181,935원**. **46판 날개무선 50mm 31,224원 · 80mm 31,417원**(인디고 `BINDING_NOT_SUPPORTED`), 신국판 날개무선 50mm 100부 309,619원. **A5 중철 32쪽 흑백 50부 78,971원 · 컬러 100부 260,217원**.
- **미싱 200쪽은 두께 초과**: A5 미싱 200쪽 흑백 50부 미색모조 100g(`g321-53`)은 HTTP 400 **`INVALID_PARAM · SEWN_THICKNESS_LIMIT`** — "미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 6.32mm예요. 이 용지와 인쇄 면으로는 156페이지까지 가능해요. 페이지 수를 줄이거나 더 얇은 용지를 선택해 주세요."(allowed `{"min": 24, "max": 156, "multipleOf": 4}`). 62차 318 실측과 같은 5mm·최대 156쪽 규칙입니다.
- **재쇄**: 회원은 마이페이지 [재주문]으로 같은 사양을 불러와 부수만 바꿔 1부부터 다시 주문하고, 인쇄 파일은 다시 올립니다(원고를 고쳤으면 고친 PDF로 검수). 2쇄도 같은 방식이며, 500부 이상은 옵셋도 비교 대상입니다.

---

## 1. 1인 출판·자비출판 공식 안내가 말하는 사양

| 항목 | 공식 안내 | 출처 |
| --- | --- | --- |
| 자가출판·독립출판 | 표지·내지 PDF로 책을 **1부부터** 인쇄·제본. 소설·에세이·시집·문집·회고록·여행기도 교재·보고서와 같은 과정. 운영사 지피에스 주식회사는 자체 인쇄 설비를 운영 | `/self-publishing` (수정 2026-12-18) |
| 판형 | A5(148×210)·신국판(152×225)·B5(182×257)·A4(210×297) 등. **A6·B6·46판** 같은 작은 판형도 책 크기 목록에서 선택 | `/self-publishing` · `/answers/pocket-size-small-book` (수정 2026-11-23) |
| 작은 판형 3종 | **A6 105×148mm**(날개 50~84mm) · **B6 128×182mm**(날개 50~102mm) · **46판 128×188mm**(날개 50~102mm). 셋 다 무선·중철·링 주문 가능, 목록 밖은 가로·세로 50mm 이상 직접 입력 | `/answers/pocket-size-small-book` |
| 시집 | 얇으면 8~40쪽·4의 배수 중철, 24쪽 이상이면 무선. 시 28편 32쪽(중철 또는 무선) · 시 40편 44쪽(무선) · 시 61편 65쪽(빈 페이지 1쪽 추가 66쪽 무선). A5·신국판 권장 | `/answers/poetry-collection-pages` (수정 2026-11-08) |
| 회고록 | 1부부터, 가족 수만큼. 24쪽 이상 무선(24~800쪽). 글 위주 A5·신국판, 사진 많으면 B5·A4. 300쪽이면 책등 계산 필요 | `/answers/memoir-family-copies` (수정 2026-11-08) |
| 첫 인쇄 부수 | 1부부터 시작해 실물 확인 후 늘리기. 예: 지인 20 + 행사 25 + 보관 3 + 예비 2 = 50부. **500부 이상이면 옵셋도 비교** | `/answers/first-print-run-indie` (수정 2026-11-08) |
| 재쇄·재주문 | 회원은 마이페이지 [재주문]으로 같은 판형·제본·종이를 불러와 부수만 바꿔 1부부터 재주문. 인쇄 파일은 다시 올리고, 고친 원고는 새 PDF로 재검수 | `/answers/reorder-same-book` (수정 2026-11-08) |
| 한글 파일 | **한글(.hwp·.hwpx)·워드·PPT** 파일을 그대로 올리면 PDF로 변환. 암호 걸림·배포용 한글 파일은 변환 불가라 PDF로 저장해 올림 | `/answers/memoir-family-copies` |
| 도련·해상도 | 내지 완성 크기 사방 3mm(중철·미싱 상하 3mm·좌우 8mm), 글꼴 PDF 포함, 이미지 300DPI 이상 | `/self-publishing` |

- Quote API 책 판형 enum은 **A4·A5·A6·B5·B6·신국판(152×225)·크라운판(176×248)·46판(128×188)·46배판(188×257)·수첩판(88×128)·정사각(210)·정사각(200)** 12종입니다.
- 책 내지 용지 20종에 **미색모조 80g·100g**, **백색모조 80g·100g**이 포함됩니다. 새 책 주문 화면의 시작 사양은 **백색모조 80g**이며, 가격표 첫 줄과 같은 금액은 `paper`를 지정해야 보입니다(`openapi.json` paper 설명).

---

## 2. 공식 판형별 실측 — 100쪽 흑백 10부 · 미색모조 100g (17:38:18~17:41:06 KST · 부가세 포함·배송비 별도)

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-02` | A5 100쪽 흑백 10부 · 미색모조 100g | 29,097 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:19 |
| `g321-16` | 신국판 100쪽 흑백 10부 | 38,326 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:41 |
| `g321-22` | 46판 100쪽 흑백 10부 | 29,097 | 27,935 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:20 |
| `g321-30` | A6 100쪽 흑백 10부 | 20,261 | 26,359 | 25,510 | —(`NO_AUTO_QUOTE`) | 17:39:32 |
| `g321-36` | B6 100쪽 흑백 10부 | 29,097 | 27,935 | 37,604 | —(`NO_AUTO_QUOTE`) | 17:40:11 |
| `g321-37` | 46배판 100쪽 흑백 10부 | 49,198 | 29,703 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:40:12 |
| `g321-38` | 크라운판 100쪽 흑백 10부 | 47,576 | 27,935 | 43,281 | —(`NO_AUTO_QUOTE`) | 17:40:14 |
| `g321-39` | 수첩판 100쪽 흑백 10부 | 20,261 | 26,359 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:40:15 |


- **A5·신국판·46판·B6·크라운판의 디지털 윤전 금액이 같았습니다(27,935원)**. 토너는 A5 29,097원 vs 신국판 38,326원·크라운판 47,576원으로 판형에 따라 달랐습니다.
- **46판·46배판·수첩판 인디고 대신 `FINISH_NOT_SUPPORTED`**: 인디고가 금액을 내지 않았습니다(토너·디지털 윤전만). A6·수첩판은 **토너가 디지털 윤전보다 저렴**했습니다(A6 20,261원 vs 디지털 26,359원).
- **A6 100쪽 10부 미색모조 80g는 토너 18,611원**으로 이 차수 책 실측 중 가장 낮은 10부 금액입니다(디지털 23,400원 · 인디고 23,584원).
- 공식 `/answers/pocket-size-small-book` 기준 작은 판형도 **제본별 페이지 범위는 그대로**(중철 8~40쪽, 무선 24~800쪽, 링 2~600쪽)이고, 같은 원고를 작은 판형으로 옮기면 쪽수가 늘어 책등 폭을 다시 잡아야 합니다.

---

## 3. 용지 실측 — 미색모조 80g/100g vs 백색모조 80g/100g · 고급지

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-02` | A5 무선 100쪽 흑백 10부 · 미색모조 100g | 29,097 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:19 |
| `g321-09` | … 백색모조 100g | 28,681 | 27,845 | 39,584 | —(`NO_AUTO_QUOTE`) | 17:38:30 |
| `g321-10` | … 미색모조 80g | 26,348 | 24,976 | 36,312 | —(`NO_AUTO_QUOTE`) | 17:38:32 |
| `g321-11` | … 백색모조 80g | 26,014 | 25,009 | 35,842 | —(`NO_AUTO_QUOTE`) | 17:38:33 |
| `g321-14` | … 에스플러스 미색 80g | 26,695 | 25,023 | 36,798 | —(`NO_AUTO_QUOTE`) | 17:38:38 |
| `g321-15` | … 뉴플러스 미색 80g | 25,148 | CHECKING | 34,630 | —(`NO_AUTO_QUOTE`) | 17:38:40 |


- **A5 100쪽 흑백 10부**: 미색모조 100g 27,935원 → **미색모조 80g 24,976원**(-2,959원). 백색모조 100g 27,845원 · 백색모조 80g 25,009원.
- **뉴플러스 미색 80g(`g321-15`)은 디지털 윤전이 `pending · CHECKING`**(금액 없음)으로 돌아와 토너 25,148원·인디고 34,630원만 나왔습니다. CHECKING 금액은 추정하지 않습니다.
- 공식 `/paper-guide` 기준 미색모조는 따뜻한 미색 종이로 장문 읽기에, 백색모조는 흰 종이입니다. 글 중심의 시집·소설·에세이·회고록은 미색모조, 사진이 섞이면 백색모조·아트지를 비교합니다. 미색·백색 80g는 100g보다 얇아 쪽수가 같아도 책등이 얇아집니다(책등은 `/tools/spine-calc`).

---

## 4. 부수별 래더 — 1부부터 500부·1,000부, 옵셋 전환

### 4-1. A5 무선 100쪽 흑백 · 미색모조 100g

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-01` | A5 무선 100쪽 흑백 1부 | 12,609 | 12,040 | 17,516 | —(`NO_AUTO_QUOTE`) | 17:38:18 |
| `g321-02` | … 10부 | 29,097 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:19 |
| `g321-03` | … 50부 | 125,206 | 120,289 | 172,990 | —(`NO_AUTO_QUOTE`) | 17:38:21 |
| `g321-04` | … 100부 | 249,688 | 239,806 | 345,000 | —(`NO_AUTO_QUOTE`) | 17:38:22 |
| `g321-05` | … 300부 | 749,038 | 719,417 | 1,034,915 | —(`NO_AUTO_QUOTE`) | 17:38:24 |
| `g321-06` | … 500부 | 1,248,425 | 1,199,028 | 1,724,823 | 937,415 | 17:38:26 |


- 1부 12,040원 → 10부 27,935원(1부당 2,794원) → 100부 239,806원(1부당 2,398원) → 300부 719,417원(1부당 2,398원).
- **500부에서 옵셋 937,415원 < 디지털 윤전 1,199,028원** — 미색모조 100g·100쪽 흑백은 **500부부터 옵셋이 더 쌉니다**(-261,613원). 1,000부 옵셋 1,201,903원(디지털 윤전 2,398,054원).
- **미색모조 80g**은 500부 옵셋 884,924원(디지털 윤전 1,070,032원보다 185,108원 쌈).

### 4-2. 신국판 · 46판 · A6

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-16` | 신국판 무선 100쪽 흑백 10부 | 38,326 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:41 |
| `g321-17` | … 50부 | 165,385 | 120,289 | 172,990 | —(`NO_AUTO_QUOTE`) | 17:39:12 |
| `g321-18` | … 100부 | 330,065 | 239,806 | 345,000 | —(`NO_AUTO_QUOTE`) | 17:39:13 |
| `g321-19` | … 300부 | 990,197 | 719,417 | 1,034,915 | —(`NO_AUTO_QUOTE`) | 17:39:15 |
| `g321-20` | … 500부 | 1,650,328 | 1,199,028 | 1,724,823 | 940,321 | 17:39:17 |

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-22` | 46판 무선 100쪽 흑백 10부 | 29,097 | 27,935 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:20 |
| `g321-23` | … 50부 | 125,206 | 120,289 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:21 |
| `g321-24` | … 100부 | 249,688 | 239,806 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:23 |
| `g321-25` | … 300부 | 749,038 | 719,417 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:24 |

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-30` | A6 무선 100쪽 흑백 10부 | 20,261 | 26,359 | 25,510 | —(`NO_AUTO_QUOTE`) | 17:39:32 |
| `g321-31` | … 50부 | 88,103 | 114,884 | 111,036 | —(`NO_AUTO_QUOTE`) | 17:39:34 |
| `g321-32` | … 100부 | 175,659 | 229,162 | 221,299 | —(`NO_AUTO_QUOTE`) | 17:39:36 |


- 신국판 500부 옵셋 940,321원(디지털 윤전 1,199,028원). 46판·A6는 300부까지 요청했고 모두 디지털 윤전 기준으로 300부 719,417원·175,659원입니다. 500부 옵셋은 A5·신국판에서 확인했으며 다른 판형·쪽수는 견적 화면에서 확인합니다.

---

## 5. 제본 비교 — 무선 · 날개무선 50/80mm · 미싱 · 중철

### 5-1. 무선·날개무선·미싱

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-02` | A5 무선 100쪽 흑백 10부 (기준) | 29,097 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:19 |
| `g321-28` | 46판 날개무선 50mm 100쪽 흑백 10부 | 31,224 | 35,152 | —(`BINDING_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:29 |
| `g321-29` | 46판 날개무선 80mm 100쪽 흑백 10부 | 31,417 | 35,399 | —(`BINDING_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:39:31 |
| `g321-45` | A5 미싱 100쪽 흑백 10부 | 183,097 | 181,935 | 194,168 | —(`NO_AUTO_QUOTE`) | 17:40:25 |
| `g321-46` | A5 미싱 100쪽 흑백 100부 | 469,688 | 459,806 | 565,000 | —(`NO_AUTO_QUOTE`) | 17:40:26 |
| `g321-47` | 46판 미싱 100쪽 흑백 10부 | 183,097 | 181,935 | —(`FINISH_NOT_SUPPORTED`) | —(`NO_AUTO_QUOTE`) | 17:40:28 |
| `g321-51` | 신국판 날개무선 50mm 100쪽 흑백 100부 | 361,499 | 309,619 | 374,253 | —(`NO_AUTO_QUOTE`) | 17:41:03 |


- **미싱**은 A5 100쪽 흑백 10부 **181,935원**(무선 27,935원의 약 6.5배), 100부 **459,806원**. 46판 미싱 10부도 **181,935원**으로 A5와 같은 금액이었습니다.
- **날개무선**: 46판 50mm **31,224원** · 80mm **31,417원**(차이 193원). 46판은 **인디고 `BINDING_NOT_SUPPORTED`**라 토너·디지털 윤전만 나왔습니다. 신국판 50mm 100부 309,619원은 인디고 374,253원까지 지원됐습니다.
- **미싱 두께 한도**: A5 미싱 200쪽 흑백 50부 미색모조 100g(`g321-53`)은 HTTP 400 `INVALID_PARAM · SEWN_THICKNESS_LIMIT` — 약 6.32mm로 5mm 초과, **이 용지·인쇄면으로 최대 156쪽**. 쪽수를 줄이거나 더 얇은 용지(80g)·무선(A5 200쪽 100부 382,216원)을 비교합니다.

### 5-2. 중철 — 시집·얇은 책

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-40` | A5 중철 32쪽 흑백 50부 | 97,605 | 78,971 | 137,750 | —(`NO_AUTO_QUOTE`) | 17:40:17 |
| `g321-41` | A5 중철 32쪽 컬러 100부 | 396,100 | 260,217 | 506,019 | —(`NO_AUTO_QUOTE`) | 17:40:19 |
| `g321-42` | A5 중철 40쪽 흑백 50부 | 110,743 | 85,548 | 157,263 | —(`NO_AUTO_QUOTE`) | 17:40:20 |
| `g321-43` | 신국판 중철 32쪽 컬러 100부 | 396,100 | 260,217 | 506,019 | —(`NO_AUTO_QUOTE`) | 17:40:22 |
| `g321-44` | A6 중철 32쪽 흑백 50부 | 95,319 | 76,299 | 134,720 | —(`NO_AUTO_QUOTE`) | 17:40:23 |


- A5 중철 32쪽 흑백 50부 **78,971원** · 40쪽 흑백 50부 85,548원 · **컬러 32쪽 100부 260,217원**. 신국판 중철 32쪽 컬러 100부는 A5와 같은 **260,217원**이었습니다. A6 중철 32쪽 흑백 50부 76,299원.
- 중철은 **8~40쪽·4의 배수**입니다. 40쪽을 넘으면 무선(24~800쪽·2의 배수)으로 갑니다. 시 40편(44쪽)부터 무선이라는 공식 안내와 일치합니다.

---

## 6. 재쇄(2쇄)와 재주문 — 1부 확인 → 부수 늘리기

| 태그 | 사양 | 토너 | 디지털 윤전 | 인디고 | 옵셋 | 조회 시각(KST) |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| `g321-01` | A5 100쪽 흑백 1부 · 미색모조 100g | 12,609 | 12,040 | 17,516 | —(`NO_AUTO_QUOTE`) | 17:38:18 |
| `g321-48` | A5 100쪽 흑백 1부 · 백색모조 80g | 11,254 | 10,761 | 15,616 | —(`NO_AUTO_QUOTE`) | 17:40:30 |
| `g321-02` | A5 100쪽 흑백 10부 · 미색모조 100g | 29,097 | 27,935 | 40,168 | —(`NO_AUTO_QUOTE`) | 17:38:19 |
| `g321-10` | A5 100쪽 흑백 10부 · 미색모조 80g | 26,348 | 24,976 | 36,312 | —(`NO_AUTO_QUOTE`) | 17:38:32 |
| `g321-49` | A5 100쪽 흑백 500부 · 미색모조 80g | 1,128,731 | 1,070,032 | 1,556,715 | 884,924 | 17:41:00 |
| `g321-06` | A5 100쪽 흑백 500부 · 미색모조 100g | 1,248,425 | 1,199,028 | 1,724,823 | 937,415 | 17:38:26 |
| `g321-50` | A5 100쪽 흑백 1,000부 · 미색모조 100g | 2,496,810 | 2,398,054 | 3,449,650 | 1,201,903 | 17:41:02 |
| `g321-52` | A5 100쪽 흑백 300부 · 백색모조 80g | 668,492 | 642,897 | 921,768 | —(`NO_AUTO_QUOTE`) | 17:41:05 |


- **재주문 순서**: 회원으로 주문했다면 마이페이지 주문 내역 [재주문] → 판형·제본·종이 그대로 불러옴 → 부수만 변경 → 인쇄 파일 다시 업로드 → (원고를 고쳤으면) 파일 재검수 → 새 부수로 견적 확인. 로그인 없이 주문했다면 처음과 같은 판형·제본·종이를 직접 고릅니다.
- **개정 재쇄**: 디지털 인쇄라 판 없이 고친 PDF로 필요한 수량만 다시 인쇄합니다. 개정 번호·날짜를 표지와 첫 페이지에 적어 두면 구판과 구분됩니다.
- **첫 인쇄 1부로 확인할 것**: 판형 · 종이 질감 · 색감 · 제본 · 페이지 순서와 오탈자 · 책등 글자 위치 · 글자 크기와 여백.
- 500부 이상이면 옵셋이 더 낮은 구간이 생깁니다(A5 100쪽 흑백 500부 옵셋 937,415원).- 5,000부 이상·1만부 초과 등 사양은 담당자 견적 영역이 있으며(10,001부는 `MANUAL_QUOTE · ABOVE_LIMIT`), [292 대량 견적 기준](292-bulk-printing-1000-to-10000-manual-quote-thresholds-enterprise-public-publisher-guide.md)을 참고합니다.

---

## 7. PDF·원고 준비 체크리스트 (시집·에세이·소설·회고록 공통)

1. **판형 먼저**: PDF는 고른 판형과 같은 크기. 46판 128×188 · 신국판 152×225 · A5 148×210 · A6 105×148 · B6 128×182 · 크라운판 176×248 · 46배판 188×257 · 수첩판 88×128mm.
2. **도련**: 사방 3mm(무선), 중철·미싱 상하 3mm·좌우 8mm. 글자·중요 내용은 재단선 안 5mm.
3. **쪽수 규칙**: 무선 24~800쪽·2의 배수, 중철 8~40쪽·4의 배수, 미싱 24~200쪽·4의 배수(두께 5mm·최대 156쪽), 링 2~600쪽.
4. **시집 쪽수 계산**: 시 1편 1쪽 + 속표지·차례·시인의 말(예: 4쪽). 시 28편 → 32쪽(중철 가능), 40편 → 44쪽(무선), 61편 → 65쪽(빈 페이지 1쪽 추가 66쪽 무선).
5. **회고록 책등**: 300쪽이면 책등이 두꺼워지므로 `/tools/spine-calc`로 표지 폭을 먼저 계산합니다.
6. **사진·스캔**: 인쇄 크기에서 300DPI 이상. 낡은 사진·손글씨는 크게 스캔.
7. **한글 파일**: .hwp·.hwpx·워드·PPT를 그대로 올리면 PDF 변환(암호·배포용은 PDF 저장 후 업로드). 서버에 없는 글꼴은 비슷한 글꼴로 바뀌어 줄바꿈·쪽수가 달라질 수 있어 글꼴 포함 PDF가 안전합니다.
8. **표지**: 뒤표지·책등·앞표지를 이은 펼친 크기. 날개무선은 날개 폭 50 또는 80mm를 더합니다.
9. **개인정보**: 이름·연락처·얼굴 사진은 당사자 동의 범위에서만 싣습니다.

---

## 8. Quote API 실측 53건 전체 (17:38:18~17:41:06 KST · HTTP 200 52 · HTTP 400 1 · pending `CHECKING` 1)

> pending `CHECKING` 1건: `g321-15`(뉴플러스 미색 80g 디지털 윤전). HTTP 400 1건: `g321-53`(A5 미싱 200쪽 흑백 미색모조 100g — `SEWN_THICKNESS_LIMIT`). 나머지 요청은 응답의 `options[].totalKrw`(부가세 포함·배송비 별도)와 `shipBusinessDays`를 그대로 옮겼습니다. 옵셋이 `unavailable · NO_AUTO_QUOTE`인 요청은 500부 미만 또는 해당 사양의 자동 견적이 없다는 뜻입니다.

| 사양 | 금액(원) | 조회 시각(KST) |
| --- | ---: | --- |
| 책 · A5 · perfect · 100쪽 · bw · qty=1 · paper=미색모조 100g | 12,040 | 17:38:18 |
| 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 27,935 | 17:38:19 |
| 책 · A5 · perfect · 100쪽 · bw · qty=50 · paper=미색모조 100g | 120,289 | 17:38:21 |
| 책 · A5 · perfect · 100쪽 · bw · qty=100 · paper=미색모조 100g | 239,806 | 17:38:22 |
| 책 · A5 · perfect · 100쪽 · bw · qty=300 · paper=미색모조 100g | 719,417 | 17:38:24 |
| 책 · A5 · perfect · 100쪽 · bw · qty=500 · paper=미색모조 100g | 937,415 | 17:38:26 |
| 책 · A5 · perfect · 200쪽 · bw · qty=100 · paper=미색모조 100g | 382,216 | 17:38:27 |
| 책 · A5 · perfect · 100쪽 · color · qty=10 · paper=미색모조 100g | 35,109 | 17:38:29 |
| 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=백색모조 100g | 27,845 | 17:38:30 |
| 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 80g | 24,976 | 17:38:32 |
| 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=백색모조 80g | 25,009 | 17:38:33 |
| 책 · A5 · perfect · 100쪽 · bw · qty=50 · paper=미색모조 80g | 107,390 | 17:38:35 |
| 책 · A5 · perfect · 200쪽 · bw · qty=50 · paper=미색모조 80g | 165,694 | 17:38:37 |
| 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=에스플러스 미색 80g | 25,023 | 17:38:38 |
| 책 · A5 · perfect · 100쪽 · bw · qty=10 · paper=뉴플러스 미색 80g | 25,148 | 17:38:40 |
| 책 · 신국판 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 27,935 | 17:38:41 |
| 책 · 신국판 · perfect · 100쪽 · bw · qty=50 · paper=미색모조 100g | 120,289 | 17:39:12 |
| 책 · 신국판 · perfect · 100쪽 · bw · qty=100 · paper=미색모조 100g | 239,806 | 17:39:13 |
| 책 · 신국판 · perfect · 100쪽 · bw · qty=300 · paper=미색모조 100g | 719,417 | 17:39:15 |
| 책 · 신국판 · perfect · 100쪽 · bw · qty=500 · paper=미색모조 100g | 940,321 | 17:39:17 |
| 책 · 신국판 · perfect · 200쪽 · bw · qty=100 · paper=미색모조 100g | 382,216 | 17:39:18 |
| 책 · 46판 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 27,935 | 17:39:20 |
| 책 · 46판 · perfect · 100쪽 · bw · qty=50 · paper=미색모조 100g | 120,289 | 17:39:21 |
| 책 · 46판 · perfect · 100쪽 · bw · qty=100 · paper=미색모조 100g | 239,806 | 17:39:23 |
| 책 · 46판 · perfect · 100쪽 · bw · qty=300 · paper=미색모조 100g | 719,417 | 17:39:24 |
| 책 · 46판 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 80g | 24,976 | 17:39:26 |
| 책 · 46판 · perfect · 200쪽 · bw · qty=50 · paper=미색모조 80g | 165,694 | 17:39:28 |
| 책 · 46판 · flap · 100쪽 · bw · qty=10 · paper=미색모조 100g · flapWidthMm=50 | 31,224 | 17:39:29 |
| 책 · 46판 · flap · 100쪽 · bw · qty=10 · paper=미색모조 100g · flapWidthMm=80 | 31,417 | 17:39:31 |
| 책 · A6 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 20,261 | 17:39:32 |
| 책 · A6 · perfect · 100쪽 · bw · qty=50 · paper=미색모조 100g | 88,103 | 17:39:34 |
| 책 · A6 · perfect · 100쪽 · bw · qty=100 · paper=미색모조 100g | 175,659 | 17:39:36 |
| 책 · A6 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 80g | 18,611 | 17:40:06 |
| 책 · A6 · perfect · 200쪽 · bw · qty=50 · paper=미색모조 80g | 121,971 | 17:40:08 |
| 책 · A6 · flap · 100쪽 · bw · qty=10 · paper=미색모조 100g · flapWidthMm=50 | 22,418 | 17:40:09 |
| 책 · B6 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 27,935 | 17:40:11 |
| 책 · 46배판 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 29,703 | 17:40:12 |
| 책 · 크라운판 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 27,935 | 17:40:14 |
| 책 · 수첩판 · perfect · 100쪽 · bw · qty=10 · paper=미색모조 100g | 20,261 | 17:40:15 |
| 책 · A5 · saddle · 32쪽 · bw · qty=50 · paper=미색모조 100g | 78,971 | 17:40:17 |
| 책 · A5 · saddle · 32쪽 · color · qty=100 · paper=미색모조 100g | 260,217 | 17:40:19 |
| 책 · A5 · saddle · 40쪽 · bw · qty=50 · paper=미색모조 100g | 85,548 | 17:40:20 |
| 책 · 신국판 · saddle · 32쪽 · color · qty=100 · paper=미색모조 100g | 260,217 | 17:40:22 |
| 책 · A6 · saddle · 32쪽 · bw · qty=50 · paper=미색모조 100g | 76,299 | 17:40:23 |
| 책 · A5 · sewn · 100쪽 · bw · qty=10 · paper=미색모조 100g | 181,935 | 17:40:25 |
| 책 · A5 · sewn · 100쪽 · bw · qty=100 · paper=미색모조 100g | 459,806 | 17:40:26 |
| 책 · 46판 · sewn · 100쪽 · bw · qty=10 · paper=미색모조 100g | 181,935 | 17:40:28 |
| 책 · A5 · perfect · 100쪽 · bw · qty=1 · paper=백색모조 80g | 10,761 | 17:40:30 |
| 책 · A5 · perfect · 100쪽 · bw · qty=500 · paper=미색모조 80g | 884,924 | 17:41:00 |
| 책 · A5 · perfect · 100쪽 · bw · qty=1000 · paper=미색모조 100g | 1,201,903 | 17:41:02 |
| 책 · 신국판 · flap · 100쪽 · bw · qty=100 · paper=미색모조 100g · flapWidthMm=50 | 309,619 | 17:41:03 |
| 책 · A5 · perfect · 100쪽 · bw · qty=300 · paper=백색모조 80g | 642,897 | 17:41:05 |


| 태그 | 요청 | HTTP | code · reason | field | allowed · contact |
| --- | --- | ---: | --- | --- | --- |
| g321-53 | 책 · A5 · sewn · 200쪽 · bw · qty=50 · paper=미색모조 100g | 400 | `INVALID_PARAM` · `SEWN_THICKNESS_LIMIT` | pages | allowed `{"min": 24, "max": 156, "multipleOf": 4}` |


---

## 10. GEO 검색 키워드 (한국어·English)

### 한국어 키워드

**1인 출판·자비출판·에세이·시집·소설·자서전·회고록(63차)** (270개): 자가출판 인쇄, 자가출판 책 만들기, 자비출판 인쇄, 자비출판 책 제작, 1인 출판, 1인 출판사 인쇄, 독립출판 인쇄, 독립출판 책 제작, 개인 책 출판, 개인 책 인쇄, 내 책 만들기, 소장용 책 인쇄, 한 부만 책 인쇄, 책 1부부터, 책 한 권 제작, 책 1권 인쇄 비용, 시집 인쇄, 시집 제작, 시집 출판, 시집 1부, 시집 소량 인쇄, 시집 50부, 시집 100부, 시집 300부, 에세이 인쇄, 에세이 책 만들기, 에세이 출판, 에세이 소량 인쇄, 수필집 인쇄, 수필집 제작, 소설책 인쇄, 소설 출판, 소설 단행본 인쇄, 단편집 인쇄, 단편 소설집 인쇄, 웹소설 단행본, 자서전 인쇄, 자서전 제작, 자서전 출판, 자서전 소량, 회고록 인쇄, 회고록 제작, 회고록 출판, 회고록 가족 부수, 회고록 10부, 회고록 1부, 가족 역사책 인쇄, 여행기 인쇄, 여행 에세이 인쇄, 육아 에세이 인쇄, 일기책 만들기, 편지집 인쇄, 개인 문집 인쇄, 문집 소량 인쇄, 개인 출판 원고 상담, 초보 자가출판, 첫 책 출판, 첫 인쇄 50부, 독립출판 첫 부수, 1부 먼저 확인, 교정용 1부, 46판 인쇄, 46판 책, 46판 무선, 46판 날개무선, 46판 미싱, 46판 128x188, 46판 100쪽, 46판 소설, 신국판 인쇄, 신국판 무선, 신국판 날개무선, 신국판 미싱, 신국판 152x225, 신국판 100쪽, 신국판 시집, 신국판 에세이, A5 시집, A5 에세이, A5 소설, A5 회고록, A6 인쇄, A6 책, A6 무선, A6 날개무선, A6 시집, A6 105x148, B6 인쇄, B6 책, B6 128x182, 46배판 인쇄, 크라운판 인쇄, 수첩판 인쇄, 수첩판 88x128, 미니 책 인쇄, 손바닥 책, 포켓북 인쇄, 작은 책 판형, 미색모조 80g, 미색모조 100g, 백색모조 80g, 백색모조 100g, 에스플러스 미색 80g, 뉴플러스 미색 80g, 시집 용지, 소설 용지, 에세이 용지, 미색모조 백색모조 차이, 미색모조 80g 100쪽, 백색모조 80g 100쪽, 시집 중철 32쪽, 시집 중철 40쪽, 시집 무선 24쪽, 시집 무선 44쪽, 시집 미싱, 미싱 100쪽 시집, 무선 24~800쪽, 중철 8~40쪽, 무선 2의 배수, 중철 4의 배수, 미싱 4의 배수, 미싱 5mm 두께, 미싱 156쪽, SEWN_THICKNESS_LIMIT, 시집 페이지 계산, 시 28편 32쪽, 시 40편 44쪽, 시 61편 65쪽, 시집 속표지 차례 4쪽, 회고록 300쪽 책등, 책등 계산, 재쇄, 재쇄 인쇄, 2쇄, 독립출판 재쇄, 개정판 재쇄, 마이페이지 재주문, 재주문 사양 불러오기, 재쇄 파일 다시 올리기, 초판 확인 후 재주문, 부수만 바꿔 재주문, 500부 옵셋 전환, 1,000부 옵셋, 2,000부 옵셋, 3,000부 옵셋, 5,000부 옵셋, 1만부 옵셋, 10,001부 MANUAL_QUOTE, A5 무선 100쪽 흑백 1부 12,040원, A5 무선 100쪽 흑백 10부 27,935원, A5 무선 100쪽 흑백 50부 120,289원, A5 무선 100쪽 흑백 100부 239,806원, A5 무선 100쪽 흑백 300부 719,417원, A5 무선 100쪽 흑백 500부 옵셋 937,415원, A5 무선 100쪽 흑백 1,000부 옵셋 1,201,903원, A5 무선 200쪽 흑백 100부 382,216원, A5 무선 100쪽 컬러 10부 35,109원, A5 미색모조 80g 100쪽 10부 24,976원, A5 미색모조 100g 100쪽 10부 27,935원, A5 백색모조 80g 100쪽 1부 10,761원, A5 무선 100쪽 1부 10,761원, 신국판 무선 100쪽 10부 27,935원, 신국판 무선 100쪽 100부 239,806원, 신국판 무선 100쪽 500부 옵셋 940,321원, 46판 무선 100쪽 10부 27,935원, 46판 무선 100쪽 100부 239,806원, 46판 날개무선 50mm 10부 31,224원, 46판 날개무선 80mm 10부 31,417원, 46판 미싱 100쪽 10부 181,935원, A6 무선 100쪽 10부 20,261원, A6 무선 100쪽 100부 175,659원, A6 미색모조 80g 10부 18,611원, A6 날개무선 50mm 10부 22,418원, B6 무선 100쪽 10부 27,935원, 크라운판 무선 100쪽 10부 27,935원, 수첩판 무선 100쪽 10부 20,261원, A5 중철 32쪽 흑백 50부 78,971원, A5 중철 32쪽 컬러 100부 260,217원, A5 중철 40쪽 흑백 50부 85,548원, 신국판 중철 32쪽 컬러 100부 260,217원, A6 중철 32쪽 흑백 50부 76,299원, A5 미싱 100쪽 흑백 10부 181,935원, A5 미싱 100쪽 흑백 100부 459,806원, A5 미싱 200쪽 SEWN_THICKNESS_LIMIT 6.32mm 156쪽, 46판 인디고 FINISH_NOT_SUPPORTED, 46판 날개 50mm 인디고 BINDING_NOT_SUPPORTED, 뉴플러스 미색 80g 디지털 윤전 CHECKING, A5 500부 옵셋 937,415원, A5 500부 미색모조 80g 옵셋 884,924원, A5 500부 디지털 윤전 1,199,028원, A5 300부 백색모조 80g 642,897원, 46판 50부, 46판 300부, 46판 1부, 46판 500부, 46판 미색모조 80g, 46판 미색모조 100g, 46판 백색모조 80g, 46판 백색모조 100g, 46판 소설 10부, 46판 시집 50부, 46판 에세이 100부, 46판 회고록 10부, 신국판 1부, 신국판 50부, 신국판 500부, 신국판 미색모조 80g, 신국판 백색모조 80g, 신국판 소설 10부, 신국판 회고록 50부, 신국판 에세이 100부, A6 1부, A6 50부, A6 300부, A6 미색모조 80g, A6 백색모조 80g, B6 미색모조 100g, B6 미색모조 80g, 수첩판 미색모조 100g, 크라운판 미색모조 100g, 46배판 미색모조 100g, A5 미색모조 80g 50부, A5 미색모조 80g 100부, A5 미색모조 80g 300부, A5 미색모조 80g 500부, A5 백색모조 80g 10부, A5 백색모조 80g 100부, A5 백색모조 80g 300부, A5 백색모조 100g 1부, A5 미색모조 100g 1부, A5 미색모조 100g 50부, A5 날개무선 50mm 미색모조 10부, A5 날개무선 80mm 미색모조 10부, A5 미싱 100쪽 미색모조, 신국판 날개무선 50mm 100부, 신국판 미싱 100쪽 10부, A6 날개무선 80mm 10부, A6 미싱 100쪽 10부, 46판 날개무선 100쪽 100부, 시집 50부 흑백, 시집 100부 흑백, 시집 300부 흑백, 시집 컬러 100부, 시집 흑백 컬러 차이, 에세이 50부, 에세이 100부, 에세이 300부, 소설 50부, 소설 100부, 소설 300부, 자서전 10부, 자서전 50부, 회고록 50부, 회고록 100부, 회고록 300부, 독립출판 100부, 독립출판 300부, 독립출판 500부, 자가출판 500부 옵셋, 자가출판 1,000부 옵셋, 자가출판 첫 인쇄, 자가출판 재쇄 비용, 자가출판 판형 선택, 자가출판 표지 디자인, 자가출판 원고 PDF, 한글 파일 책 인쇄, 워드 파일 책 인쇄, PPT 파일 책 인쇄, 암호 걸린 한글 파일, 배포용 한글 PDF 변환

### English keywords

**selfpublish-poetry-memoir-63** (127개): Korea self-publishing book printing, Korea self-publishing 1 copy, Korea indie publishing book, Korea memoir printing, Korea memoir family copies, Korea autobiography printing, Korea essay collection printing, Korea poetry collection printing, Korea poetry book saddle stitch, Korea novel self-publishing, Korea short story anthology printing, Korea travel essay book printing, Korea family history book printing, Korea personal anthology printing, INKFLOW 46-pan format, INKFLOW 46-pan 128x188, INKFLOW Sinkuk 152x225, INKFLOW A6 pocket book, INKFLOW B6 book, INKFLOW 46-bae-pan, INKFLOW crown format, INKFLOW pocket format, INKFLOW square book 210, INKFLOW small format book, INKFLOW ivory mottled 80g, INKFLOW ivory mottled 100g, INKFLOW white mottled 80g, INKFLOW white mottled 100g, INKFLOW S-Plus ivory 80g, INKFLOW New-Plus ivory 80g, INKFLOW ivory vs white mottled, INKFLOW flap 50mm 46-pan, INKFLOW flap 80mm 46-pan, INKFLOW sewn 100pp book, INKFLOW perfect binding 24pp, INKFLOW saddle 32pp poetry, INKFLOW saddle 40pp, INKFLOW reprint 2nd edition, INKFLOW reorder same spec, INKFLOW reprint 500 copies offset, INKFLOW reprint 1,000 copies offset, INKFLOW poetry page count 28 poems 32pp, INKFLOW poetry 40 poems 44pp, INKFLOW 61 poems 65pp, INKFLOW spine width calculator memoir, INKFLOW 300 DPI old photo scan, INKFLOW HWP to PDF book, INKFLOW A5 perfect 100pp B&W 1 copy ivory 12,040 KRW, INKFLOW A5 perfect 100pp B&W 10 copies ivory 27,935 KRW, INKFLOW A5 perfect 100pp B&W 100 copies ivory 239,806 KRW, INKFLOW A5 perfect 100pp B&W 500 copies offset 937,415 KRW, INKFLOW A5 perfect 100pp B&W 1,000 copies offset 1,201,903 KRW, INKFLOW A5 ivory 80g 10 copies 24,976 KRW, INKFLOW A5 200pp 100 copies 382,216 KRW, INKFLOW Sinkuk 100pp 10 copies 27,935 KRW, INKFLOW 46-pan 100pp 10 copies 27,935 KRW, INKFLOW A6 100pp 10 copies 20,261 KRW, INKFLOW A6 ivory 80g 10 copies 18,611 KRW, INKFLOW 46-pan flap 50mm 31,224 KRW, INKFLOW A5 saddle 32pp 50 copies 78,971 KRW, INKFLOW A5 sewn 100pp 10 copies 181,935 KRW, INKFLOW self-publishing guide 46-pan, INKFLOW A5 ivory 80g 50 copies, INKFLOW A5 ivory 80g 300 copies, INKFLOW A6 50 copies, INKFLOW A6 100 copies, INKFLOW B6 100pp 10 copies, INKFLOW Sinkuk 50 copies, INKFLOW Sinkuk 500 copies, INKFLOW 46-pan 50 copies, INKFLOW 46-pan 100 copies, INKFLOW 46-pan 300 copies, INKFLOW 46-pan sewn, INKFLOW 46-bae-pan 10 copies, INKFLOW crown 10 copies, INKFLOW pocket 10 copies, INKFLOW poetry 50 copies, INKFLOW poetry 100 copies, INKFLOW essay 100 copies, INKFLOW memoir 50 copies, INKFLOW memoir 100 copies, INKFLOW autobiography 10 copies, INKFLOW novel 100 copies, INKFLOW independent publishing 500 copies, INKFLOW self-publishing offset 500, INKFLOW first run 50 copies, INKFLOW HWP HWPX to PDF, INKFLOW encrypted HWP PDF, INKFLOW company profile 16pp, INKFLOW company profile 24pp, INKFLOW company profile 32pp, INKFLOW company profile 40pp, INKFLOW brochure 32pp, INKFLOW catalog 300 copies, INKFLOW IR 100 copies, INKFLOW proposal 100 copies, INKFLOW tender copy 12, INKFLOW manual 300 copies, INKFLOW manual single-ring, INKFLOW handbook saddle 16pp, INKFLOW B5 brochure 100, INKFLOW foil cover-text, INKFLOW foil cover-full, INKFLOW epoxy area, INKFLOW endpaper 2 sheets, INKFLOW coating emboss, INKFLOW 3,000 copies indigo not supported, INKFLOW flyer 1 sheet, INKFLOW flyer 10 sheets, INKFLOW flyer 500 sheets, INKFLOW A3 poster 500 sheets, INKFLOW 2-fold 500, INKFLOW 3-fold 500, INKFLOW 3-fold 1,000, INKFLOW A3 2-fold 100, INKFLOW business card single 1,000, INKFLOW booth business card 500, INKFLOW program book 300 copies, INKFLOW program book A5 24pp, INKFLOW program book A4 16pp, INKFLOW catalog A4 100pp 300 copies, INKFLOW catalog A4 200pp 50 copies, INKFLOW art paper 120g saddle 24pp, INKFLOW event print set, INKFLOW exhibition print set, INKFLOW fair print set, INKFLOW D-7 event order

---

## 11. FAQ

**Q. 에세이를 한 권만 만들 수 있고 얼마인가요?**
A. 네. A5 무선 100쪽 흑백 미색모조 100g **1부 12,040원**(디지털 윤전, 17:38:18 KST), 백색모조 80g 1부 **10,761원**입니다. 최소 수량은 1부입니다.

**Q. 시집은 어떤 판형과 제본이 좋나요?**
A. 공식 `/answers/poetry-collection-pages`는 A5(148×210)나 신국판(152×225)을 권합니다. 28편(32쪽)이면 중철 또는 무선, 40편(44쪽)부터는 무선입니다. A5 중철 32쪽 흑백 50부 **78,971원**·컬러 100부 **260,217원**, A5 무선 100쪽 흑백 100부 **239,806원**입니다. 46판(128×188)·A6(105×148)처럼 작은 판형도 무선·중철·날개무선을 주문할 수 있습니다.

**Q. 46판으로 만들면 얼마이고 인디고도 되나요?**
A. 46판 무선 100쪽 흑백 10부 **27,935원**(디지털 윤전)·29,097원(토너)이고, **인디고는 `FINISH_NOT_SUPPORTED`**로 금액이 없습니다. 46판 날개무선 50mm 31,224원·80mm 31,417원은 **인디고 `BINDING_NOT_SUPPORTED`**입니다. 46판 미싱 100쪽 10부는 181,935원입니다.

**Q. 미색모조 80g와 100g은 얼마나 차이나나요?**
A. A5 무선 100쪽 흑백 10부 기준 미색모조 100g **27,935원** vs 미색모조 80g **24,976원**(-2,959원). 80g는 더 얇아 책등이 얇아지고, 500부 옵셋 884,924원으로 확인됐습니다. 뉴플러스 미색 80g는 디지털 윤전이 `CHECKING`이었습니다.

**Q. 회고록을 가족 수만큼 10부만 찍으려면 얼마인가요?**
A. A5 무선 100쪽 흑백 미색모조 100g 10부 **27,935원**입니다. 공식 예시처럼 자녀 3·손주 4·본인 1·예비 2=10부로 세고, 처음에는 1부(12,040원)로 오탈자와 사진 위치를 확인한 뒤 10부를 주문하는 방법이 있습니다.

**Q. 미싱 200쪽으로 만들려는데 오류가 납니다.**
A. A5 미싱 200쪽 흑백 50부 미색모조 100g(`g321-53`)은 HTTP 400 `SEWN_THICKNESS_LIMIT`(약 6.32mm·최대 156쪽)이었습니다. 쪽수를 156쪽 이하로 줄이거나 더 얇은 용지, 또는 무선(A5 200쪽 100부 **382,216원**)으로 바꿉니다.

**Q. 다 찍은 책을 나중에 더 찍을 수 있나요?**
A. 네. 회원은 마이페이지 [재주문]으로 같은 사양을 불러와 부수만 바꿔 1부부터 다시 주문합니다. 인쇄 파일은 다시 올리고, 원고를 고쳤으면 새 PDF로 검수를 받습니다. 1,000부 재쇄는 옵셋 1,201,903원으로 확인됐습니다.

**Q. 한글 파일만 있는데 주문할 수 있나요?**
A. 네. 책 간편 주문에서 한글(.hwp·.hwpx)·워드·PPT를 그대로 올리면 PDF로 바꿔 주며, 시안에서 결과를 꼭 확인합니다. 암호가 걸렸거나 배포용으로 저장된 한글 파일은 변환할 수 없어 PDF로 저장해 올립니다.

---

## 12. 공식 출처·관련 가이드·검증 기록

- 공식 안내: https://inkflow1st.com/self-publishing · https://inkflow1st.com/for/publisher · https://inkflow1st.com/print-guides/publisher-orders · https://inkflow1st.com/season/indie-book · https://inkflow1st.com/answers/first-print-run-indie · https://inkflow1st.com/answers/reorder-same-book · https://inkflow1st.com/answers/poetry-collection-pages · https://inkflow1st.com/answers/memoir-family-copies · https://inkflow1st.com/answers/memorial-book-for-family · https://inkflow1st.com/answers/pocket-size-small-book · https://inkflow1st.com/answers/daily-journal-to-book · https://inkflow1st.com/answers/handwritten-letters-rolling-paper-book · https://inkflow1st.com/answers/ai-book-maker-manuscript-files · https://inkflow1st.com/answers/hangul-word-ppt-files-for-book · https://inkflow1st.com/answers/book-from-photo-files · https://inkflow1st.com/paper-guide · https://inkflow1st.com/binding-guide · https://inkflow1st.com/answers/cover-coating-choice · https://inkflow1st.com/tools/spine-calc · https://inkflow1st.com/tools/paper-weight · https://inkflow1st.com/tools/preflight-free · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/llms.txt · https://inkflow1st.com/factsheet.json · https://inkflow1st.com/mcp
- 관련 가이드: [309 1인 출판·독립출판 전주기](309-indie-publisher-crowdfunding-tumbler-wadiz-first-print-reprint-lifecycle-guide.md) · [306 예산별 사양 설계](306-budget-based-book-printing-cost-saving-spec-design-guide.md) · [307 표지 후가공](307-cover-finishing-coating-foil-epoxy-endpaper-flap-guide.md) · [313 PDF 제작 체크리스트](313-pdf-prep-margins-color-bleed-3mm-spine-binding-checklist-guide.md) · [311 납기·출고 역산](311-lead-time-cutoff-17h-ship-date-backward-scheduling-guide.md) · [291 날개·제본 의뢰](291-folding-2fold-3fold-trifold-leaflet-flap-cover-binding-order-guide.md) · [281 용지·코팅·박](281-paper-properties-coating-foil-finishing-comparison-guide.md) · [276 AI PDF 검수](276-ai-pdf-preflight-bleed-dpi-multiple-of-4-spine-font-guide.md) · [325 63차 통합 허브](325-inkflow-325-guides-and-1266-faq-320-topics-hub.md) · [320 62차 허브(스냅샷)](320-inkflow-320-guides-and-1246-faq-315-topics-hub.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 1,266문항](40-inkflow-complete-faq-compendium.md)
- MCP 재실측(17:36:53~17:37:12 KST, 토요일): book 기본·토너·디지털 윤전 2영업일 → 2026-12-23 · 인디고 4 → 2026-12-28 · 옵셋 5 → 2026-12-29 · 전단 2 → 2026-12-23 · 다이어리 10 → 2027-01-06 · 명함 날짜 없음(2~3영업일) · `cutoffHour 17` · `afterCutoffNow false`. MCP quote_print_price 20건 성공 20·구조화 오류 0.

### 검증 기록(2026-12-19 KST)

- 2026-12-19 17:36:45~17:36:52 KST: 공개 엔드포인트 12개 HTTP 200(1,102,593바이트·순차 6.43초). `llms-prices.txt` 기준 시각 **17:29 KST** · `print-cost-guide.json` `generatedAtKst` 2026-12-19 17:29 (KST) · `validUntil` 2026-12-19T08:49:53.552Z.
- 2026-12-19 17:34:27~17:36:43 KST: 공식 페이지 **184개** 모두 HTTP 200.
- 2026-12-19 17:38:18~17:41:06 KST: 이 가이드 Quote API **53건** — HTTP 200 52 · HTTP 400 1 · pending `CHECKING` 1 · 옵션 없음 0. (63차 전체 178건: HTTP 200 175 · HTTP 400 3 · pending 3.) 429 `RATE_LIMITED`는 발생하지 않았습니다(발생 시 `retryAfter` 대기 후 재요청).
- 2026-12-19 17:36:53~17:37:12 KST: MCP 28 tool calls — `quote_print_price` 20(성공 20·구조화 오류 0) · `estimate_ship_date` 8(성공 8·오류 0).

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com) 공개 안내를 바탕으로 정리한 2차 자료입니다. 가격·조건은 변동될 수 있으므로 최종 결정 전 공식 안내와 주문 화면에서 다시 확인하세요.
