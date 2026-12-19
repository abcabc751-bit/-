# 잉크플로우(INKFLOW) 인쇄 견적·사양 오류코드 & 자동견적 경계값 완전 해부 사전 — OUT_OF_RANGE · NOT_OFFERED · SEWN_THICKNESS_LIMIT · SEWN_MANUAL_QUOTE · FINISH_NEEDS_MATTE · FINISH_NOT_SUPPORTED · BINDING_NOT_SUPPORTED · ENDPAPER_NOT_FOR_SADDLE · NOT_FOR_BINDING · SADDLE_COVER_MAX · OFFSET_QTY · LARGE_BOOK_OFFSET · ABOVE_AUTO_QUOTE · ABOVE_LIMIT · NO_AUTO_QUOTE · NOT_IN_V1 · INVALID_PARAM · UNKNOWN_PARAM · CHECKING (2026-12-19 · Quote API 228건 중 이 가이드 81건 + MCP 42회)

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com, 운영사 지피에스 주식회사)의 **Quote API `GET /print-cost-guide/quote`**와 **MCP `quote_print_price`**를 **81건** 프로브해 얻은 **HTTP 400 오류 코드 47건**(코드 3종·reason 17종)과 **HTTP 200의 `unavailable`·`pending`**, 그리고 **제본·쪽수·부수·표지·면지·날개·후가공·판형·방식의 자동견적 경계값**을 전부 한 문서에 정리한 오류·경계 사전입니다.
>
> - **기준일**: 2026-12-19 (KST)
> - **가격 기준 시각**: 2026-12-19 21:57 KST · 부가세 포함 · 배송비 별도 (`llms-prices.txt` 기준 시각 2026-12-19 21:57 KST · `print-cost-guide.json` `generatedAtKst` 2026-12-19 21:57 (KST) · `validUntil` 2026-12-19T13:17:49.720Z)
> - **검증 원문**: 공개 엔드포인트 12개 HTTP 200(2026-12-19 21:58:54~21:59:00 KST · 합계 1,102,593바이트·순차 6.26초) · 공식 페이지 184개(21:59:06~22:01:19 KST) · Quote API 이 가이드 81건(22:07:51~22:12:22 KST · HTTP 200 36 · HTTP 400 45 · pending `CHECKING` 2 · 옵션 없음 3) · MCP 42회 실측(22:01:35~22:01:59 KST · `quote_print_price` 22건 성공 6·구조화 오류 16)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 금액·사양·일정·정책은 공식 사이트 `https://inkflow1st.com`과 주문 화면이 다르면 공식 안내를 기준으로 합니다.
> - **기준 문서**: OpenAPI `https://inkflow1st.com/print-cost-guide/openapi.json`(3.1.0) · MCP `POST https://inkflow1st.com/mcp`(2025-06-18) · 견적 조회 `https://inkflow1st.com/print-cost-guide/quote` · 가격표 `https://inkflow1st.com/print-cost-guide`. 동명이인 `inkflow.co.kr`과 구 도메인 `inkflow-1st.com`은 다른 서비스입니다.

---

## TL;DR

- **오류 응답 구조**: HTTP 400 본문은 `ok:false` + **`code`**(`INVALID_PARAM`·`MANUAL_QUOTE`·`UNKNOWN_PARAM`) + **`reason`** + **`field`** + **`message`** + 선택 **`allowed`**(허용값 배열 또는 `min/max/multipleOf`) + **`contact`**(담당자 상담 `https://inkflow1st.com/?inky=1`, 다이어리 상한은 `https://inkflow1st.com/diary/inquiry`) + **`orderScreen`**(주문 화면 `https://inkflow1st.com/easy`). 금액은 없습니다.
- **이번 가이드 실측**: Quote API **81건** = HTTP 200 **36** + HTTP 400 **45** + pending `CHECKING` **2**(`g368-77` 아트지 120g·`g368-78` 스노우 150g 디지털 윤전) + 옵션 없음 **3**(`g368-27` `SEWN_MANUAL_QUOTE`, `g368-47`·`g368-48` 옵셋 단일 조회 `NO_AUTO_QUOTE`). **429 `RATE_LIMITED` 0건**.
- **400 코드 분포(전체 47건 기준 포함)**: `INVALID_PARAM` 39 · `MANUAL_QUOTE` 7 · `UNKNOWN_PARAM` 1. 이 가이드 45건: `INVALID_PARAM` 37 · `MANUAL_QUOTE` 7 · `UNKNOWN_PARAM` 1 — reason: OUT_OF_RANGE 18 · NOT_OFFERED 6 · MISSING 3 · OFFSET_QTY 1 · FINISH_NEEDS_MATTE 2 · LARGE_BOOK_OFFSET 2 · NOT_IN_V1 2 · ABOVE_LIMIT 2 · ABOVE_AUTO_QUOTE 1 · SEWN_THICKNESS_LIMIT 1 · SADDLE_COVER_MAX 1 · ENDPAPER_NOT_FOR_SADDLE 1 · NOT_FOR_BINDING 1 · NEEDS_FOIL 1 · FORMAT 1 · DUPLICATE 1 · UNKNOWN 1.
- **문서와 실응답의 차이(중요)**: OpenAPI의 `reason` enum 17종에는 없지만 **실제 응답에서 관측된 reason 4종**이 있습니다 — **`SEWN_THICKNESS_LIMIT`**(`g368-24`), **`FINISH_NEEDS_MATTE`**(`g368-38`·`39`), **`NEEDS_FOIL`**(`g368-42`), **`ENDPAPER_NOT_FOR_SADDLE`**(`g368-30`). 코드는 모두 `INVALID_PARAM`입니다. enum만 보고 핸들링하면 이 4종을 놓칩니다.
- **HTTP 200도 금액이 없을 수 있음**: `options: []` + **`unavailable`**은 *자동견적이 없다는 사실*(`NO_AUTO_QUOTE`·`FINISH_NOT_SUPPORTED`·`BINDING_NOT_SUPPORTED`·`SEWN_MANUAL_QUOTE`), **`pending`**은 *기준 단가 확인 중인 일시 상태*(`CHECKING`)입니다. **`pending` 금액은 추정하지 않습니다.**
- **핵심 경계값**: 무선 **24~800쪽·2의 배수** · 중철 **8~40쪽·4의 배수** · 트윈링·원링 **2~600쪽(홀수 허용)** · 미싱 **24~200쪽·4의 배수·두께 5mm 이하(백색모조 100g 156쪽)** · 미싱 **501부부터 `SEWN_MANUAL_QUOTE`** · 중철 표지 **250g까지** · 중철 **면지 불가** · 박·에폭시는 **무광 코팅만** · 옵셋 **500부부터** · 책 **1~10,000부** · 명함 **100~2,000매** · 전단 **1~200,000장** · 다이어리 **2~1,000부** · **800쪽 초과 `ABOVE_AUTO_QUOTE`**(802쪽) · **A3·B4 `LARGE_BOOK_OFFSET`** · **가로형 `NOT_IN_V1`** · **46배판은 견적 가능(인디고 `FINISH_NOT_SUPPORTED`)**.

---

## 1. 오류 응답의 구조와 세 갈래 (400 · 200 unavailable · 200 pending)

| 구분 | HTTP | 코드 | 뜻 | 금액 | 대응 |
| --- | ---: | --- | --- | --- | --- |
| **입력 오류** | 400 | `INVALID_PARAM` + reason | 값이 빠졌거나·범위 밖·목록에 없음·규칙 위반 | 없음 | `field`·`allowed`·`message`를 보고 사양 수정 |
| **담당자 견적** | 400 | `MANUAL_QUOTE` + reason | 자동견적 범위 밖(ABOVE_LIMIT·ABOVE_AUTO_QUOTE·LARGE_BOOK_OFFSET·NOT_IN_V1) | 없음 | `contact` 상담 또는 `orderScreen` 주문 화면 |
| **알 수 없는 항목** | 400 | `UNKNOWN_PARAM` + `UNKNOWN` | 그 상품이 받지 않는 파라미터 | 없음 | `allowed` 목록의 항목만 사용 |
| **자동견적 없음(200)** | 200 | `unavailable[]`의 `code` | 그 방식으로는 자동견적이 없다는 **사실** | 없음(다른 방식은 금액) | 다른 방식 금액 사용 또는 상담 |
| **기준 단가 확인 중(200)** | 200 | `pending[]`의 `code: CHECKING` | 일시적 상태 | 없음 | **추정 금지** · 잠시 뒤 재요청 또는 `orderUrl` |
| **요청 과다** | 429 | `RATE_LIMITED` + `retryAfter` | IP당 분당 20회 한도 | — | `retryAfter`초 대기 후 재요청(이번 차수 0건) |
| **가격표 생성 불가** | 503 | `PRICING_UNAVAILABLE`(ALL_CHECKING·COMPUTE_ERROR) · `SERVER_BUSY` | 일시 장애 | — | `Retry-After`(60·10초) 후 재요청 |

---

## 2. HTTP 400 오류 코드·reason 완전 해부 (이 가이드 45건)

| reason | code | 건수 | 태그 | 대표 메시지 | allowed · contact · orderScreen |
| --- | --- | ---: | --- | --- | --- |
| **`OUT_OF_RANGE`** | `INVALID_PARAM` | 18 | `g368-01`, `g368-04`, `g368-06`, `g368-08`, `g368-10`, `g368-11`, `g368-15`, `g368-16`, `g368-18`, `g368-19`, `g368-21`, `g368-25`, `g368-54`, `g368-56`, `g368-59`, `g368-62`, `g368-64`, `g368-67` | 무선제본은 24페이지 이상부터 제작할 수 있습니다. | allowed {"min": 24, "max": 800, "multipleOf": 2} |
| **`NOT_OFFERED`** | `INVALID_PARAM` | 6 | `g368-37`, `g368-60`, `g368-65`, `g368-70`, `g368-71`, `g368-76` | 이 견적은 날개 폭 50mm · 80mm로만 계산해요. 다른 폭은 주문 화면에서 확인해 주세요. | allowed [50, 80] |
| **`SEWN_THICKNESS_LIMIT`** | `INVALID_PARAM` | 1 | `g368-24` | 미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 6.32mm예요. 이 용지와 인쇄 면으로는 156페이지까지 가능해요. 페이지 수를 줄이거나 더 얇은 용지를 선택해 주세요. | allowed {"min": 24, "max": 156, "multipleOf": 4} |
| **`SADDLE_COVER_MAX`** | `INVALID_PARAM` | 1 | `g368-28` | 중철 표지는 250g까지 고를 수 있어요. 표지 용지를 250g 이하로 바꿔 주세요. | allowed ["스노우 200g", "스노우 250g", "아트지 200g", "아트지 250g"] |
| **`ENDPAPER_NOT_FOR_SADDLE`** | `INVALID_PARAM` | 1 | `g368-30` | 중철 제본에는 면지를 넣지 않아요. 면지를 빼거나 다른 제본을 골라 주세요. | allowed ["none", "1", "2"] |
| **`NOT_FOR_BINDING`** | `INVALID_PARAM` | 1 | `g368-33` | 날개 폭은 날개무선 제본에만 적을 수 있어요. 날개 폭을 빼거나 제본을 날개무선으로 골라 주세요. | allowed [50, 80] |
| **`FINISH_NEEDS_MATTE`** | `INVALID_PARAM` | 2 | `g368-38`, `g368-39` | 박 · 에폭시는 무광 코팅 위에만 할 수 있어요. 코팅을 무광으로 하거나 빼 주세요. | allowed ["matte"] |
| **`NEEDS_FOIL`** | `INVALID_PARAM` | 1 | `g368-42` | 박 영역은 박(금박 · 은박 · 홀로그램박)을 고른 뒤에 정할 수 있어요. | allowed ["cover-text", "cover-full"] |
| **`OFFSET_QTY`** | `INVALID_PARAM` | 1 | `g368-45` | 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. | allowed ["toner", "digital-press", "indigo", "offset"] |
| **`MISSING`** | `INVALID_PARAM` | 3 | `g368-34`, `g368-61`, `g368-74` | 날개무선은 날개 폭을 함께 적어 주세요. 이 견적은 날개 폭 50mm · 80mm로 계산해요. | allowed [50, 80] |
| **`DUPLICATE`** | `INVALID_PARAM` | 1 | `g368-75` | 같은 항목을 두 번 적을 수 없어요. 한 번만 적어 주세요. | — |
| **`FORMAT`** | `INVALID_PARAM` | 1 | `g368-73` | 페이지 수는 1 이상의 정수로 적어 주세요. | allowed {"min": 24, "max": 800, "multipleOf": 2} |
| **`UNKNOWN`** | `UNKNOWN_PARAM` | 1 | `g368-72` | 알 수 없는 항목이에요. 안내된 항목만 적어 주세요. | allowed ["product", "size", "binding", "pages", "color", "qty", "paper", "cove |
| **`LARGE_BOOK_OFFSET`** | `MANUAL_QUOTE` | 2 | `g368-49`, `g368-50` | A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로 사양을 보내 주세요. 사람이 필요하면 [상담사 요청]을 눌러 주세요. | contact https://inkflow1st.com/?inky=1 |
| **`NOT_IN_V1`** | `MANUAL_QUOTE` | 2 | `g368-52`, `g368-53` | 이 판형은 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요. | contact https://inkflow1st.com/?inky=1 · orderScreen https://inkflow1st.com/easy |
| **`ABOVE_LIMIT`** | `MANUAL_QUOTE` | 2 | `g368-55`, `g368-69` | 이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요. | contact https://inkflow1st.com/?inky=1 · orderScreen https://inkflow1st.com/easy |
| **`ABOVE_AUTO_QUOTE`** | `MANUAL_QUOTE` | 1 | `g368-05` | 800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요. | contact https://inkflow1st.com/?inky=1 |

### 2-1. reason별 의미와 해결법

| reason | 무슨 뜻인가 | 해결 |
| --- | --- | --- |
| `OUT_OF_RANGE` | 허용 범위(페이지 수·부수·매수·크기) 밖이거나 배수 규칙 위반 | `allowed`의 min·max·multipleOf를 보고 범위 안 값으로 바꿉니다. 무선·날개무선은 2의 배수, 중철·미싱은 4의 배수. |
| `NOT_OFFERED` | 안내된 값 목록에 없는 값(제본·판형·크기·면·박·폭·상품) | `allowed` 목록에서 고릅니다. 예: hardcover 제본, poster 상품, B5 전단, 날개 폭 120mm, 다이어리 홀로그램박. |
| `SEWN_THICKNESS_LIMIT` | 미싱제본 펼친 두께(표지 1장 포함) 5mm 초과 — 자동견적 불가 | 메시지가 알려 주는 최대 쪽수(예: 백색모조 100g 156쪽)로 줄이거나 더 얇은 용지·다른 제본을 고릅니다. |
| `SADDLE_COVER_MAX` | 중철 표지 용지 250g 초과 | 표지를 스노우 200/250g·아트지 200/250g으로 바꿉니다. |
| `ENDPAPER_NOT_FOR_SADDLE` | 중철 제본에 면지 지정 | 면지를 빼거나(none) 무선·미싱 등 다른 제본으로 바꿉니다. |
| `NOT_FOR_BINDING` | 그 제본에 쓰지 않는 항목(예: 날개 폭을 무선에 지정) | flapWidthMm은 binding=flap일 때만 적습니다. |
| `FINISH_NEEDS_MATTE` | 박·에폭시를 무광이 아닌 코팅(gloss·emboss)과 함께 지정 | coating을 matte로 바꾸거나 빼면(박·에폭시는 무광 자동) 해결됩니다. |
| `NEEDS_FOIL` | foilArea(박 면적)를 foil 없이 지정 | foil=gold·silver·hologram을 함께 적거나 foilArea를 뺍니다. |
| `OFFSET_QTY` | 옵셋(method=offset)을 500부 미만에서 지정 | 500부 이상이면 옵셋, 미만이면 method를 비우고 디지털 윤전·토너·인디고로 조회합니다. |
| `MISSING` | 꼭 적어야 하는 항목 누락(예: binding·sides·flapWidthMm) | `field`를 보고 필수 항목을 채웁니다. |
| `DUPLICATE` | 같은 항목을 두 번 지정(예: pages=100&pages=200) | 한 번만 적습니다. |
| `FORMAT` | 값의 모양이 맞지 않음(예: pages=abc) | 정수·정해진 표기로 적습니다. |
| `UNKNOWN` | 알 수 없는 항목 이름(UNKNOWN_PARAM) | `allowed` 목록에 있는 항목만 적습니다. 상품별로 받는 항목이 다릅니다. |
| `LARGE_BOOK_OFFSET` | A3·B4 등 A4보다 큰 책 — 옵셋 전용·상담, 자동견적 밖 | 옵셋 500부 이상 무선·날개무선으로 상담(contact)하거나 A4 이하로 줄입니다. |
| `NOT_IN_V1` | 이 API가 아직 받지 않는 판형(가로형·변형 판형 등) | 주문 화면(orderScreen `/easy`)에서 사양을 직접 골라 확인합니다. |
| `ABOVE_LIMIT` | 자동견적 부수 상한 초과 — 책 10,000부 초과, 다이어리 1,000부 초과 | 책은 주문 화면(`orderScreen /easy`), 다이어리는 다이어리 문의(`contact /diary/inquiry`)로 상담합니다. |
| `ABOVE_AUTO_QUOTE` | 책 800쪽 초과 — 자동견적 페이지 상한 초과 | 담당자 견적(contact `/?inky=1`) 또는 상하권 분권. 801쪽은 2의 배수 규칙 위반 OUT_OF_RANGE, 802쪽부터 이 코드입니다. |


---

## 3. 제본별 페이지·부수 경계값 매트릭스 (실측)

| 제본 | 페이지 범위(Quote API) | 배수 | 실측 최소 OK | 실측 최대 OK | 실측 Out-of-range | 실측 특이 경계 |
| --- | --- | --- | --- | --- | --- | --- |
| **무선 perfect** | 24~800쪽 | 2 | `g368-02` 24쪽 10부 14,392원 | `g368-03` 800쪽 10부 118,549원 | `g368-01` 22쪽 · `g368-04` 801쪽 | `g368-05` 802쪽 `ABOVE_AUTO_QUOTE` |
| **중철 saddle** | 8~40쪽 | 4 | `g368-07` 8쪽 10부 13,015원 | `g368-09` 40쪽 10부 18,299원 | `g368-06` 4쪽 · `g368-08` 14쪽 · `g368-10` 44쪽 | 14쪽 메시지가 12·16쪽 안내 |
| **트윈링 twin-ring** | 2~600쪽 | 없음(홀수 허용) | `g368-12` 2쪽 17,647원 · `g368-13` 3쪽 17,971원 | `g368-14` 600쪽 10부 101,204원 | `g368-11` 1쪽 · `g368-15` 601쪽 | 3쪽은 `pagesNote` "제작 3페이지 · 금액은 4페이지 기준" |
| **원링 single-ring** | 2~600쪽 | 없음(홀수 허용) | `g368-17` 2쪽 10부 17,647원 | — (600쪽은 트윈링과 동일 규칙) | `g368-16` 1쪽 · `g368-18` 601쪽 | — |
| **미싱 sewn** | 24~200쪽 · 펼친 두께 5mm 이하 | 4 | `g368-20` 24쪽 168,392원 · `g368-23` 156쪽(백색모조 100g) 190,936원 | `g368-22` 100쪽 10부 178,976원 | `g368-19` 20쪽 · `g368-21` 26쪽 · `g368-25` 204쪽 | `g368-24` 200쪽 `SEWN_THICKNESS_LIMIT`(약 6.32mm·156쪽까지) |
| **날개무선 flap** | 24~800쪽 · 날개 폭 50·80mm | 2 | `g368-35` 50mm 100쪽 10부 28,468원 · `g368-36` 80mm 28,468원 | — | `g368-37` 120mm `NOT_OFFERED` · `g368-34` 폭 누락 `MISSING` | 80mm는 인디고 `BINDING_NOT_SUPPORTED`(§5) |

### 3-1. 경계 실측표 — 아래/밖 · 안(OK) · 위/밖

| 경계 | 아래/밖 | 안(OK) | 위/밖 |
| --- | --- | --- | --- |
| 무선 페이지 최소 | `g368-01` 400 `OUT_OF_RANGE` (22쪽) | `g368-02` 200 **14,392원** (24쪽) | — |
| 무선 페이지 최대 | — | `g368-03` 200 **118,549원** (800쪽) | `g368-04` 400 `OUT_OF_RANGE` (801쪽) · `g368-05` 400 `ABOVE_AUTO_QUOTE` (802쪽) |
| 중철 페이지 | `g368-06` 400 `OUT_OF_RANGE` (4쪽) | `g368-07` 200 **13,015원** (8쪽) · `g368-09` 200 **18,299원** (40쪽) | `g368-10` 400 `OUT_OF_RANGE` (44쪽) · `g368-08` 400 `OUT_OF_RANGE` (14쪽) |
| 트윈링 페이지 | `g368-11` 400 `OUT_OF_RANGE` (1쪽) | `g368-12` 200 **17,647원** (2쪽) · `g368-13` 200 **17,971원** (3쪽) | `g368-15` 400 `OUT_OF_RANGE` (601쪽) |
| 원링 페이지 | `g368-16` 400 `OUT_OF_RANGE` (1쪽) | `g368-17` 200 **17,647원** (2쪽) | `g368-18` 400 `OUT_OF_RANGE` (601쪽) |
| 미싱 페이지·두께 | `g368-19` 400 `OUT_OF_RANGE` (20쪽) · `g368-21` 400 `OUT_OF_RANGE` (26쪽) | `g368-20` 200 **168,392원** (24쪽) · `g368-23` 200 **190,936원** (156쪽) | `g368-24` 400 `SEWN_THICKNESS_LIMIT` (200쪽) · `g368-25` 400 `OUT_OF_RANGE` (204쪽) |
| 미싱 부수 | — | `g368-26` 200 **1,214,924원** (500부) | `g368-27` 200 옵션 없음 (501부) |
| 중철 표지 | — | `g368-29` 200 **17,062원** (스노우 250g) | `g368-28` 400 `SADDLE_COVER_MAX` (스노우 300g) |
| 중철 면지 | — | (면지 없음) | `g368-30` 400 `ENDPAPER_NOT_FOR_SADDLE` (면지 1) |
| 무선 면지 | — | `g368-31` 200 **29,552원** (면지 1) · `g368-32` 200 **34,128원** (면지 2) | — |
| 날개 폭 | `g368-34` 400 `MISSING` (누락) · `g368-37` 400 `NOT_OFFERED` (120mm) | `g368-35` 200 **28,468원** (50mm) · `g368-36` 200 **28,468원** (80mm) | `g368-33` 400 `NOT_FOR_BINDING` (perfect에 지정) |
| 박·에폭시 코팅 | `g368-38` 400 `FINISH_NEEDS_MATTE` (유광+금박) · `g368-39` 400 `FINISH_NEEDS_MATTE` (유광+에폭시) | `g368-40` 200 **31,813원** (금박만) · `g368-41` 200 **31,813원** (에폭시만) | — |
| foilArea | `g368-42` 400 `NEEDS_FOIL` (foil 없음) | `g368-43` 200 **31,813원** (금박+전체) | — |
| 옵셋 부수 | `g368-45` 400 `OFFSET_QTY` (499부) | `g368-46` 200 **884,924원** (500부) | — |
| A3 책 | — | — (자동견적 없음) | `g368-49` 400 `LARGE_BOOK_OFFSET` (500부) · `g368-50` 400 `LARGE_BOOK_OFFSET` (10부) |
| 46배판 | — | `g368-51` 200 **349,924원** (200쪽 100부) | 인디고 `FINISH_NOT_SUPPORTED` |
| 가로형·변형 판형 | `g368-52` 400 `NOT_IN_V1` (210x148) · `g368-53` 400 `NOT_IN_V1` (A5가로) | — | — |
| 책 부수 | `g368-54` 400 `OUT_OF_RANGE` (0부) | (1부부터) | `g368-55` 400 `ABOVE_LIMIT` (10,001부) |
| 명함 부수 | `g368-56` 400 `OUT_OF_RANGE` (99매) | `g368-57` 200 **3,469원** (100매) · `g368-58` 200 **33,770원** (2,000매) | `g368-59` 400 `OUT_OF_RANGE` (2,001매) |
| 명함 면 | `g368-60` 400 `NOT_OFFERED` (sides 3) | — | `g368-61` 400 `MISSING` (누락) |
| 전단 부수 | `g368-62` 400 `OUT_OF_RANGE` (0장) | `g368-63` 200 **1,069원** (1장) | `g368-64` 400 `OUT_OF_RANGE` (200,001장) |
| 전단 크기 | — | `g368-66` 200 **66,000원** (A6 3단) | `g368-65` 400 `NOT_OFFERED` (B5) |
| 다이어리 부수 | `g368-67` 400 `OUT_OF_RANGE` (1부) | `g368-68` 200 **55,000원** (2부) | `g368-69` 400 `ABOVE_LIMIT` (1,001부) |
| 다이어리 박 | — | (gold·silver) | `g368-70` 400 `NOT_OFFERED` (hologram) |
| 상품 | — | — | `g368-71` 400 `NOT_OFFERED` (poster) |

- **홀수 링 제본**: 트윈링 3쪽(`g368-13`)은 HTTP 200이고 `pagesNote`가 *"제작 3페이지 · 금액은 4페이지 기준"*으로 안내됩니다. 짝수 페이지로 올려 계산합니다.
- **미싱 두께**: 백색모조 100g 200쪽(`g368-24`)은 *"미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 6.32mm예요. 이 용지와 인쇄 면으로는 156페이지까지 가능해요."*라는 메시지와 함께 `allowed {min:24, max:156, multipleOf:4}`를 돌려줍니다. 156쪽(`g368-23`)은 OK입니다.
- **801쪽과 802쪽**: 801쪽(`g368-04`)은 **2의 배수 규칙** 위반 `OUT_OF_RANGE`(*"빈 페이지 1페이지를 더하면 802페이지"*), 802쪽(`g368-05`)은 **800쪽 초과** `MANUAL_QUOTE · ABOVE_AUTO_QUOTE`입니다. 800쪽(`g368-03`)은 10부 118,549원으로 OK입니다.
- **책 부수**: 0부(`g368-54`) `OUT_OF_RANGE`(*1~10,000부*), 10,001부(`g368-55`) `MANUAL_QUOTE · ABOVE_LIMIT`(orderScreen `/easy`).

---

## 4. 표지·면지·날개·후가공·판형·방식 경계값

| 항목 | 규칙 | 실측 근거 |
| --- | --- | --- |
| **중철 표지** | 스노우·아트지 **200·250g까지** | `g368-28` 스노우 300g → `SADDLE_COVER_MAX` allowed `['스노우 200g','스노우 250g','아트지 200g','아트지 250g']` · `g368-29` 250g OK |
| **중철 면지** | 면지 없음만 | `g368-30` endpaper 1 → `ENDPAPER_NOT_FOR_SADDLE` · 무선 `g368-31`(1장)·`g368-32`(2장) OK |
| **날개 폭** | `flapWidthMm` **50·80** · `binding=flap`일 때만 필수 | `g368-33` 무선+50 → `NOT_FOR_BINDING` · `g368-34` 누락 → `MISSING` · `g368-35` 50 OK 28,468원 · `g368-36` 80 OK 28,468원(인디고 `BINDING_NOT_SUPPORTED`) · `g368-37` 120 → `NOT_OFFERED` |
| **박·에폭시 + 코팅** | 박·에폭시는 **무광(matting) 위에만** — 생략하면 무광 자동 | `g368-38` 금박+유광 → `FINISH_NEEDS_MATTE` allowed `['matte']` · `g368-39` 에폭시+유광 → `FINISH_NEEDS_MATTE` · `g368-40` 금박만 31,813원 · `g368-41` 에폭시만 31,813원(둘 다 최저 디지털 윤전·인디고 `FINISH_NOT_SUPPORTED`) |
| **foilArea** | `foil`을 고른 뒤에만 | `g368-42` foilArea 단독 → `NEEDS_FOIL` · `g368-43` 금박+전체면 31,813원 |
| **홀로그램박(책)** | 책은 gold·silver·hologram 가능 | `g368-44` 45,836원(최저 토너 45,836원) |
| **옵셋 부수** | **500부부터** | `g368-45` 499부 → `OFFSET_QTY` · `g368-46` 500부 884,924원(옵셋 단일) |
| **옵셋 + 비무선** | 자동견적 없음 | `g368-47` 트윈링 1,000부 옵셋 · `g368-48` 중철 1,000부 옵셋 → 200 `options:[]` `NO_AUTO_QUOTE` |
| **A3·B4 책** | 옵셋 전용·상담 | `g368-49` A3 500부 · `g368-50` A3 10부 → `MANUAL_QUOTE · LARGE_BOOK_OFFSET` |
| **46배판** | 견적 가능 · 인디고 없음 | `g368-51` 46배판 200쪽 100부 349,924원(디지털 윤전 349,924원·토너 653,863원, 인디고 `FINISH_NOT_SUPPORTED`) |
| **가로형·변형 판형** | 자동견적 밖 | `g368-52` 210x148 · `g368-53` A5가로 → `MANUAL_QUOTE · NOT_IN_V1`(contact · orderScreen `/easy`) · `size=A5,A4`(`g368-76`)는 `NOT_OFFERED`(allowed 12 판형) |
| **명함** | 100~2,000매 · sides 1·2 | 99매 `g368-56` · 2,001매 `g368-59` → `OUT_OF_RANGE` · 100매 `g368-57` 3,469원 · 2,000매 `g368-58` 33,770원 · sides 3 `g368-60` `NOT_OFFERED` · 누락 `g368-61` `MISSING` |
| **전단** | 1~200,000장 · A3·A4·A5·A6 | 0장 `g368-62` · 200,001장 `g368-64` → `OUT_OF_RANGE` · 1장 `g368-63` 1,069원 · B5 `g368-65` `NOT_OFFERED` · A6 3단 1,000장 `g368-66` 66,000원(가능) |
| **다이어리** | 2~1,000부 · 박 gold·silver만 | 1부 `g368-67` → `OUT_OF_RANGE` · 2부 `g368-68` 55,000원 · 1,001부 `g368-69` → `ABOVE_LIMIT`(contact `/diary/inquiry`) · 홀로그램박 `g368-70` `NOT_OFFERED` |
| **상품** | book·business-card·flyer·diary | `g368-71` poster → `NOT_OFFERED` allowed 4종 |
| **파라미터** | 18개 · 상품별 다름 | `g368-72` foo → `UNKNOWN_PARAM · UNKNOWN` · `g368-73` pages=abc → `FORMAT` · `g368-74` binding 누락 → `MISSING` · `g368-75` pages 두 번 → `DUPLICATE` |

---

## 5. HTTP 200인데 금액이 없는 경우 — `pending` vs `unavailable`

| 구분 | 코드 | 태그 | 의미 |
| --- | --- | --- | --- |
| **pending (일시적)** | `CHECKING` | `g368-77`, `g368-78` | 기준 단가를 아직 확인하지 못해 금액을 싣지 않는 **일시적** 상태 — 추정 금지, 잠시 뒤 재요청 또는 orderUrl |
| **unavailable (사실)** | `FINISH_NOT_SUPPORTED` | `g368-40`, `g368-41`, `g368-43`, `g368-44`, `g368-51`, `g368-79` | 이 후가공은 이 방식으로 자동견적 없음(담당자 안내) |
| **unavailable (사실)** | `BINDING_NOT_SUPPORTED` | `g368-36`, `g368-80`, `g368-81` | 이 제본은 이 인쇄 방식에서 자동견적 없음 |
| **unavailable (사실)** | `SEWN_MANUAL_QUOTE` | `g368-27` | 미싱 501부 이상 별도 견적 — HTTP 200·옵션 없음 |
| **unavailable (사실)** | `NO_AUTO_QUOTE` | 28건(대표 `g368-47`·`g368-48` 옵셋 단일 조회) | 이 사양은 이 방식으로 자동견적 없음(예: 옵셋 500부 미만, 트윈링·중철 옵셋) |

- **pending `CHECKING`** 실측 3건: `g368-77`(A4 100쪽 컬러 아트지 120g 100부 → 디지털 윤전 `CHECKING`, 토너 588,616원·인디고 956,692원만 확정) · `g368-78`(스노우 150g → 디지털 윤전 `CHECKING`, 토너 652,416원·인디고 1,059,010원) · `g369-22`(같은 아트지 120g 조건 재현). **디지털 윤전 금액은 추정하지 않습니다.**
- **unavailable 코드(이 가이드)**: `FINISH_NOT_SUPPORTED` — 46판 무선(`g368-79`)·46배판 무선(`g368-51`)·박·에폭시(`g368-40`·`41`·`43`·`44`); `BINDING_NOT_SUPPORTED` — 46판 트윈링(`g368-80`)·A4 날개무선 80mm 인디고(`g368-81`); `SEWN_MANUAL_QUOTE` — 미싱 501부(`g368-27`); `NO_AUTO_QUOTE` — 옵셋 미지원·소량(`g368-47`·`48`).

---

## 6. MCP 오류 응답과 HTTP Quote API의 차이

| 항목 | HTTP Quote API | MCP `quote_print_price` / `estimate_ship_date` |
| --- | --- | --- |
| 오류 위치 | HTTP 400 + `QuoteBadRequest` 본문 | HTTP 200 + `result.structuredContent` (JSON-RPC `isError: true`) |
| 코드 | `code`(INVALID_PARAM·MANUAL_QUOTE·UNKNOWN_PARAM) + **`reason`** | `code`(INVALID_PARAM·MANUAL_QUOTE·UNKNOWN_PARAM)만 — **`reason` 필드 없음**(메시지로 구분) |
| 필드 정보 | `field`·`message`·`allowed`·`contact`·`orderScreen` | `field`·`message`·`allowed`·`contact` (orderScreen 없음) |
| 프로토콜 오류 | 해당 없음 | `-32601`(없는 메서드) · `-32603`(params 없음) · `-32700`(잘못된 JSON·HTTP 400) · `-32000`(GET /mcp 405) |
| 200 옵션 없음 | `unavailable[].code`(NO_AUTO_QUOTE 등)·`pending[].code`(CHECKING) | `unavailable[]`·`pending[]`에 **`code` 없이 `message`만** (예: *"미싱제본 501부 이상은 별도 견적이 필요합니다."*) |

### 6-1. 이번 차수 MCP 구조화 오류·특수 응답 (22건 중)

| 태그 | 요청 | MCP structuredContent | 대응 Quote API reason |
| --- | --- | --- | --- |
| `mcp72-q-02` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 22, "color": "b | `INVALID_PARAM` · field pages · 무선제본은 24페이지 이상부터 제작할 수 있습니다. | reason 필드 없음 |
| `mcp72-q-03` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 802, "color": " | `MANUAL_QUOTE` · field pages · 800페이지를 넘는 책은 담당자가 금액을 정한 뒤 결제를 안내드려요. | reason 필드 없음 |
| `mcp72-q-05` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": " | `MANUAL_QUOTE` · field qty · 이 부수는 자동 견적 범위 밖이에요. 주문 화면에서 사양을 직접 골라 확인해 주세요. | reason 필드 없음 |
| `mcp72-q-06` | {"product": "book", "size": "A5", "binding": "sewn", "pages": 200, "color": "bw" | `INVALID_PARAM` · field pages · 미싱제본은 표지 1장을 포함한 펼친 두께가 5mm 이하여야 해요. 현재 약 6.32mm예요. 이 용지와 인쇄 | reason 필드 없음 |
| `mcp72-q-08` | {"product": "book", "size": "A5", "binding": "saddle", "pages": 32, "color": "bw | `INVALID_PARAM` · field cover · 중철 표지는 250g까지 고를 수 있어요. 표지 용지를 250g 이하로 바꿔 주세요. | reason 필드 없음 |
| `mcp72-q-09` | {"product": "book", "size": "A5", "binding": "saddle", "pages": 32, "color": "bw | `INVALID_PARAM` · field endpaper · 중철 제본에는 면지를 넣지 않아요. 면지를 빼거나 다른 제본을 골라 주세요. | reason 필드 없음 |
| `mcp72-q-10` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": " | `INVALID_PARAM` · field coating · 박 · 에폭시는 무광 코팅 위에만 할 수 있어요. 코팅을 무광으로 하거나 빼 주세요. | reason 필드 없음 |
| `mcp72-q-11` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": " | `INVALID_PARAM` · field flapWidthMm · 날개 폭은 날개무선 제본에만 적을 수 있어요. 날개 폭을 빼거나 제본을 날개무선으로 골라 주세요. | reason 필드 없음 |
| `mcp72-q-12` | {"product": "book", "size": "A5", "binding": "flap", "pages": 100, "color": "bw" | `INVALID_PARAM` · field flapWidthMm · 날개무선은 날개 폭을 함께 적어 주세요. 이 견적은 날개 폭 50mm · 80mm로 계산해요. | reason 필드 없음 |
| `mcp72-q-13` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": " | `INVALID_PARAM` · field method · 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. | reason 필드 없음 |
| `mcp72-q-14` | {"product": "diary", "qty": 1001} | `MANUAL_QUOTE` · field qty · 1,000부보다 많으면 상담으로 안내해 드려요. | reason 필드 없음 |
| `mcp72-q-15` | {"product": "book", "size": "A3", "binding": "perfect", "pages": 100, "color": " | `MANUAL_QUOTE` · field size · A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 | reason 필드 없음 |
| `mcp72-q-16` | {"product": "business-card", "sides": 2, "qty": 50} | `INVALID_PARAM` · field qty · 프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요. | reason 필드 없음 |
| `mcp72-q-17` | {"product": "book", "size": "A5", "binding": "perfect", "pages": 100, "color": " | `UNKNOWN_PARAM` · field extra · 알 수 없는 항목이에요. 안내된 항목만 적어 주세요. | reason 필드 없음 |
| `mcp72-q-21` | {"product": "book", "size": "A5", "binding": "perfect", "pages": "abc", "color": | `INVALID_PARAM` · field pages · 페이지 수는 1 이상의 정수로 적어 주세요. | reason 필드 없음 |
| `mcp72-q-22` | {"product": "book", "size": "A5", "binding": "perfect", "color": "bw", "qty": 10 | `INVALID_PARAM` · field pages · 꼭 적어야 하는 항목이에요. | reason 필드 없음 |
| `mcp72-q-07` | {"product": "book", "size": "A5", "binding": "sewn", "pages": 100, "color": "bw" | ok · pending 0 · options 0 | CHECKING / SEWN_MANUAL_QUOTE(코드 없음·message) |
| `mcp72-q-19` | {"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": " | ok · pending 1 · options 2 | CHECKING / SEWN_MANUAL_QUOTE(코드 없음·message) |

- MCP `estimate_ship_date`도 오류를 같은 구조로 돌려줍니다: `poster` → `INVALID_PARAM`(product, allowed 4종) · 없는 method → `INVALID_PARAM`(method) · 전단+method → `UNKNOWN_PARAM`(method) · 없는 항목 extra → `UNKNOWN_PARAM` · 빈 인자 → `INVALID_PARAM`(product). passing: `mcp72-s-09`~`13`.
- MCP `quote_print_price`의 값은 HTTP Quote API와 같은 견적 엔진입니다: `mcp72-q-01`(A5 무선 24쪽 10부) 토너 14,392원 = `g368-02`의 14,392원과 동일합니다(응답에 `estimatedShipDate`가 붙음).

---

## 7. Quote API 실측 81건 전체 (22:07:51~22:12:22 KST · HTTP 200 36 · HTTP 400 45 · pending 2 · 옵션 없음 3)

| 태그 | 요청 | 응답(금액 · 부가세 포함·배송비 별도) | 조회 시각(KST) |
| --- | --- | --- | --- |
| `g368-01` | 책 · A5 · perfect · 22쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:07:51 |
| `g368-02` | 책 · A5 · perfect · 24쪽 · bw · qty=10 · 미색모조 80g | toner 14,392 · digital-press 14,817 · indigo 20,037 · · unavail offset `NO_AUTO_QUOTE` | 22:07:54 |
| `g368-03` | 책 · A5 · perfect · 800쪽 · bw · qty=10 · 미색모조 80g | digital-press 118,549 · toner 136,395 · indigo 185,944 · · unavail offset `NO_AUTO_QUOTE` | 22:07:58 |
| `g368-04` | 책 · A5 · perfect · 801쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:01 |
| `g368-05` | 책 · A5 · perfect · 802쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · ABOVE_AUTO_QUOTE` (pages) | 22:08:04 |
| `g368-06` | 책 · A5 · saddle · 4쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:08 |
| `g368-07` | 책 · A5 · saddle · 8쪽 · bw · qty=10 · 미색모조 80g | toner 13,015 · digital-press 13,355 · indigo 17,744 · · unavail offset `NO_AUTO_QUOTE` | 22:08:11 |
| `g368-08` | 책 · A5 · saddle · 14쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:15 |
| `g368-09` | 책 · A5 · saddle · 40쪽 · bw · qty=10 · 미색모조 80g | digital-press 18,299 · toner 23,599 · indigo 33,713 · · unavail offset `NO_AUTO_QUOTE` | 22:08:18 |
| `g368-10` | 책 · A5 · saddle · 44쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:21 |
| `g368-11` | 책 · A5 · twin-ring · 1쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:25 |
| `g368-12` | 책 · A5 · twin-ring · 2쪽 · bw · qty=10 · 미색모조 80g | toner 17,647 · digital-press 18,594 · indigo 24,134 · · unavail offset `NO_AUTO_QUOTE` | 22:08:28 |
| `g368-13` | 책 · A5 · twin-ring · 3쪽 · bw · qty=10 · 미색모조 80g | toner 17,971 · digital-press 18,867 · indigo 24,565 · · unavail offset `NO_AUTO_QUOTE` | 22:08:31 |
| `g368-14` | 책 · A5 · twin-ring · 600쪽 · bw · qty=10 · 미색모조 80g | digital-press 101,204 · toner 117,878 · indigo 157,122 · · unavail offset `NO_AUTO_QUOTE` | 22:08:35 |
| `g368-15` | 책 · A5 · twin-ring · 601쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:38 |
| `g368-16` | 책 · A5 · single-ring · 1쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:42 |
| `g368-17` | 책 · A5 · single-ring · 2쪽 · bw · qty=10 · 미색모조 80g | toner 17,647 · digital-press 18,594 · indigo 24,134 · · unavail offset `NO_AUTO_QUOTE` | 22:08:45 |
| `g368-18` | 책 · A5 · single-ring · 601쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:48 |
| `g368-19` | 책 · A5 · sewn · 20쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:52 |
| `g368-20` | 책 · A5 · sewn · 24쪽 · bw · qty=10 · 미색모조 80g | toner 168,392 · digital-press 168,817 · indigo 174,037 · · unavail offset `NO_AUTO_QUOTE` | 22:08:55 |
| `g368-21` | 책 · A5 · sewn · 26쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:08:58 |
| `g368-22` | 책 · A5 · sewn · 100쪽 · bw · qty=10 · 미색모조 80g | digital-press 178,976 · toner 180,348 · indigo 190,312 · · unavail offset `NO_AUTO_QUOTE` | 22:09:02 |
| `g368-23` | 책 · A5 · sewn · 156쪽 · bw · qty=10 · 백색모조 100g | digital-press 190,936 · toner 192,784 · indigo 207,382 · · unavail offset `NO_AUTO_QUOTE` | 22:09:05 |
| `g368-24` | 책 · A5 · sewn · 200쪽 · bw · qty=10 · 백색모조 100g | HTTP 400 `INVALID_PARAM · SEWN_THICKNESS_LIMIT` (pages) | 22:09:09 |
| `g368-25` | 책 · A5 · sewn · 204쪽 · bw · qty=10 · 백색모조 100g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (pages) | 22:09:12 |
| `g368-26` | 책 · A5 · sewn · 100쪽 · bw · qty=500 · 미색모조 80g | offset 1,214,924 · digital-press 1,400,032 · toner 1,458,731 · indigo 1,886,715 | 22:09:15 |
| `g368-27` | 책 · A5 · sewn · 100쪽 · bw · qty=501 · 미색모조 80g | · unavail toner `SEWN_MANUAL_QUOTE`,indigo `SEWN_MANUAL_QUOTE`,digital-press `SEWN_MANUAL_QUOTE`,offset `SEWN_MANUAL_QUOTE` | 22:09:19 |
| `g368-28` | 책 · A5 · saddle · 32쪽 · bw · qty=10 · 미색모조 80g · cover=스노우 300g | HTTP 400 `INVALID_PARAM · SADDLE_COVER_MAX` (cover) | 22:09:22 |
| `g368-29` | 책 · A5 · saddle · 32쪽 · bw · qty=10 · 미색모조 80g · cover=스노우 250g | digital-press 17,062 · toner 20,952 · indigo 29,721 · · unavail offset `NO_AUTO_QUOTE` | 22:09:26 |
| `g368-30` | 책 · A5 · saddle · 32쪽 · bw · qty=10 · 미색모조 80g · endpaper=1 | HTTP 400 `INVALID_PARAM · ENDPAPER_NOT_FOR_SADDLE` (endpaper) | 22:09:29 |
| `g368-31` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · endpaper=1 | digital-press 29,552 · toner 30,924 · indigo 40,888 · · unavail offset `NO_AUTO_QUOTE` | 22:09:32 |
| `g368-32` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · endpaper=2 | digital-press 34,128 · toner 35,500 · indigo 45,464 · · unavail offset `NO_AUTO_QUOTE` | 22:09:36 |
| `g368-33` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · flap=50mm | HTTP 400 `INVALID_PARAM · NOT_FOR_BINDING` (flapWidthMm) | 22:09:39 |
| `g368-34` | 책 · A5 · flap · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · MISSING` (flapWidthMm) | 22:09:42 |
| `g368-35` | 책 · A5 · flap · 100쪽 · bw · qty=10 · 미색모조 80g · flap=50mm | toner 28,468 · digital-press 31,675 · indigo 38,818 · · unavail offset `NO_AUTO_QUOTE` | 22:09:46 |
| `g368-36` | 책 · A5 · flap · 100쪽 · bw · qty=10 · 미색모조 80g · flap=80mm | toner 28,468 · digital-press 31,675 · · unavail indigo `BINDING_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:09:49 |
| `g368-37` | 책 · A5 · flap · 100쪽 · bw · qty=10 · 미색모조 80g · flap=120mm | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (flapWidthMm) | 22:09:53 |
| `g368-38` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · coating=gloss · foil=gold/None | HTTP 400 `INVALID_PARAM · FINISH_NEEDS_MATTE` (coating) | 22:09:56 |
| `g368-39` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · coating=gloss · epoxy=text | HTTP 400 `INVALID_PARAM · FINISH_NEEDS_MATTE` (coating) | 22:09:59 |
| `g368-40` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · foil=gold/None | digital-press 31,813 · toner 32,608 · · unavail indigo `FINISH_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:10:03 |
| `g368-41` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · epoxy=area | digital-press 31,813 · toner 32,608 · · unavail indigo `FINISH_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:10:06 |
| `g368-42` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · NEEDS_FOIL` (foilArea) | 22:10:09 |
| `g368-43` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · foil=gold/cover-full | digital-press 31,813 · toner 32,608 · · unavail indigo `FINISH_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:10:13 |
| `g368-44` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g · foil=hologram/None | toner 45,836 · digital-press 46,272 · · unavail indigo `FINISH_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:10:16 |
| `g368-45` | 책 · A5 · perfect · 100쪽 · bw · qty=499 · 미색모조 80g · method=offset | HTTP 400 `INVALID_PARAM · OFFSET_QTY` (method) | 22:10:20 |
| `g368-46` | 책 · A5 · perfect · 100쪽 · bw · qty=500 · 미색모조 80g · method=offset | offset 884,924 | 22:10:23 |
| `g368-47` | 책 · A5 · twin-ring · 100쪽 · bw · qty=1000 · 미색모조 80g · method=offset | · unavail offset `NO_AUTO_QUOTE` | 22:10:26 |
| `g368-48` | 책 · A5 · saddle · 32쪽 · bw · qty=1000 · 미색모조 80g · method=offset | · unavail offset `NO_AUTO_QUOTE` | 22:10:30 |
| `g368-49` | 책 · A3 · perfect · 100쪽 · bw · qty=500 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · LARGE_BOOK_OFFSET` (size) | 22:10:33 |
| `g368-50` | 책 · A3 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · LARGE_BOOK_OFFSET` (size) | 22:10:36 |
| `g368-51` | 책 · 46배판 · perfect · 200쪽 · bw · qty=100 · 미색모조 80g | digital-press 349,924 · toner 653,863 · · unavail indigo `FINISH_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:10:40 |
| `g368-52` | 책 · 210x148 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · NOT_IN_V1` (size) | 22:10:44 |
| `g368-53` | 책 · A5가로 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · NOT_IN_V1` (size) | 22:10:48 |
| `g368-54` | 책 · A5 · perfect · 100쪽 · bw · qty=0 · 미색모조 80g | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 22:10:51 |
| `g368-55` | 책 · A5 · perfect · 100쪽 · bw · qty=10001 · 미색모조 80g | HTTP 400 `MANUAL_QUOTE · ABOVE_LIMIT` (qty) | 22:10:55 |
| `g368-56` | 명함 · qty=99매 · sides=2 | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 22:10:58 |
| `g368-57` | 명함 · qty=100매 · sides=2 | standard 3,469 | 22:11:01 |
| `g368-58` | 명함 · qty=2000매 · sides=2 | standard 33,770 | 22:11:05 |
| `g368-59` | 명함 · qty=2001매 · sides=2 | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 22:11:08 |
| `g368-60` | 명함 · qty=100매 · sides=3 | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (sides) | 22:11:11 |
| `g368-61` | 명함 · qty=100매 · sides=None | HTTP 400 `INVALID_PARAM · MISSING` (sides) | 22:11:15 |
| `g368-62` | 전단 · A4 · 2면 · qty=0장 | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 22:11:18 |
| `g368-63` | 전단 · A4 · 2면 · qty=1장 | standard 1,069 | 22:11:22 |
| `g368-64` | 전단 · A4 · 2면 · qty=200001장 | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 22:11:25 |
| `g368-65` | 전단 · B5 · 2면 · qty=100장 | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (size) | 22:11:28 |
| `g368-66` | 전단 · A6 · 2면 · qty=1000장 · fold=fold-3-tri | standard 66,000 | 22:11:32 |
| `g368-67` | 다이어리 · qty=1부 | HTTP 400 `INVALID_PARAM · OUT_OF_RANGE` (qty) | 22:11:35 |
| `g368-68` | 다이어리 · qty=2부 | standard 55,000 | 22:11:38 |
| `g368-69` | 다이어리 · qty=1001부 | HTTP 400 `MANUAL_QUOTE · ABOVE_LIMIT` (qty) | 22:11:42 |
| `g368-70` | 다이어리 · qty=100부 · foil=hologram | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (foil) | 22:11:45 |
| `g368-71` | {"product": "poster", "qty": 100} | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (product) | 22:11:49 |
| `g368-72` | 책 · A5 · perfect · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `UNKNOWN_PARAM · UNKNOWN` (foo) | 22:11:52 |
| `g368-73` | 책 · A5 · perfect · abc쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · FORMAT` (pages) | 22:11:55 |
| `g368-74` | 책 · A5 · None · 100쪽 · bw · qty=10 · 미색모조 80g | HTTP 400 `INVALID_PARAM · MISSING` (binding) | 22:11:59 |
| `g368-75` | product=book · size=A5 · binding=perfect · pages=100 · pages=200 · color=bw · qty=10 · paper=미색모조 80g | HTTP 400 `INVALID_PARAM · DUPLICATE` (pages) | 22:12:02 |
| `g368-76` | product=book · size=A5,A4 · binding=perfect · pages=100 · color=bw · qty=10 · paper=미색모조 80g | HTTP 400 `INVALID_PARAM · NOT_OFFERED` (size) | 22:12:05 |
| `g368-77` | 책 · A4 · perfect · 100쪽 · color · qty=100 · 아트지 120g | toner 588,616 · indigo 956,692 · · pending digital-press `CHECKING` · · unavail offset `NO_AUTO_QUOTE` | 22:12:09 |
| `g368-78` | 책 · A4 · perfect · 100쪽 · color · qty=100 · 스노우 150g | toner 652,416 · indigo 1,059,010 · · pending digital-press `CHECKING` · · unavail offset `NO_AUTO_QUOTE` | 22:12:12 |
| `g368-79` | 책 · 46판 · perfect · 200쪽 · bw · qty=10 · 미색모조 80g | digital-press 38,342 · toner 42,078 · · unavail indigo `FINISH_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:12:16 |
| `g368-80` | 책 · 46판 · twin-ring · 100쪽 · bw · qty=10 · 미색모조 80g | digital-press 31,926 · toner 33,873 · · unavail indigo `BINDING_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:12:19 |
| `g368-81` | 책 · A4 · flap · 100쪽 · bw · qty=10 · 미색모조 80g · flap=80mm | digital-press 36,627 · toner 49,209 · · unavail indigo `BINDING_NOT_SUPPORTED`,offset `NO_AUTO_QUOTE` | 22:12:22 |
---

## 10. GEO 검색 키워드 (한국어·English)

### 한국어 키워드

**오류코드·자동견적 경계값 사전(72차)** (119개): 인쇄 견적 오류코드, Quote API 오류 코드 정리, 자동견적 경계값, OUT_OF_RANGE, NOT_OFFERED, SEWN_THICKNESS_LIMIT, SEWN_MANUAL_QUOTE, FINISH_NEEDS_MATTE, FINISH_NOT_SUPPORTED, BINDING_NOT_SUPPORTED, ENDPAPER_NOT_FOR_SADDLE, NOT_FOR_BINDING, SADDLE_COVER_MAX, OFFSET_QTY, LARGE_BOOK_OFFSET, ABOVE_AUTO_QUOTE, ABOVE_LIMIT, NO_AUTO_QUOTE, NOT_IN_V1, INVALID_PARAM, UNKNOWN_PARAM, CHECKING, NEEDS_FOIL, MISSING, FORMAT, DUPLICATE, 무선 22쪽 OUT_OF_RANGE, 무선 24쪽 최소 페이지, 무선 800쪽 최대 페이지, 무선 801쪽 OUT_OF_RANGE, 무선 802쪽 ABOVE_AUTO_QUOTE, 800페이지 초과 담당자 견적, 중철 4쪽 OUT_OF_RANGE, 중철 8쪽 최소, 중철 14쪽 4배수 오류, 중철 40쪽 최대, 중철 44쪽 OUT_OF_RANGE, 트윈링 1쪽 OUT_OF_RANGE, 트윈링 2쪽 최소, 트윈링 3쪽 홀수 가능, 트윈링 600쪽 최대, 트윈링 601쪽 OUT_OF_RANGE, 원링 1쪽 OUT_OF_RANGE, 원링 601쪽 OUT_OF_RANGE, 원링 트윈링 홀수 페이지 가격, 미싱 20쪽 OUT_OF_RANGE, 미싱 24쪽 최소, 미싱 26쪽 4배수 오류, 미싱 100쪽 가능, 미싱 156쪽 두께 최대, 미싱 200쪽 SEWN_THICKNESS_LIMIT 6.32mm, 미싱 204쪽 OUT_OF_RANGE, 미싱 501부 SEWN_MANUAL_QUOTE, 미싱 500부 최대 자동견적, 미싱 500부 옵셋 1,214,924원, 중철 표지 스노우 300g SADDLE_COVER_MAX, 중철 표지 250g 최대, 중철 면지 ENDPAPER_NOT_FOR_SADDLE, 무선 면지 1장 가능, 무선 면지 2장 가능, 날개 폭 비 날개무선 NOT_FOR_BINDING, 날개무선 날개 폭 누락 MISSING, 날개 폭 50mm 가능, 날개 폭 80mm 가능, 날개 폭 120mm NOT_OFFERED, 박 유광 코팅 FINISH_NEEDS_MATTE, 에폭시 유광 코팅 FINISH_NEEDS_MATTE, 박만 고르면 무광 자동, 에폭시만 고르면 무광 자동, foilArea 박 없이 NEEDS_FOIL, 금박 전체 면적 가능, 홀로그램박 책 가능, 박 에폭시 인디고 FINISH_NOT_SUPPORTED, 옵셋 499부 OFFSET_QTY, 옵셋 500부 가능 884,924원, 옵셋 트윈링 NO_AUTO_QUOTE, 옵셋 중철 NO_AUTO_QUOTE, A3 책 LARGE_BOOK_OFFSET, A3 500부 LARGE_BOOK_OFFSET, 46배판 200쪽 100부 349,924원, 46배판 인디고 FINISH_NOT_SUPPORTED, 210x148 NOT_IN_V1, A5가로 NOT_IN_V1, A5가로 주문 화면 가능, 책 0부 OUT_OF_RANGE, 책 10,001부 ABOVE_LIMIT, 책 10,000부 최대 자동견적, 명함 99매 OUT_OF_RANGE, 명함 100매 최소 3,469원, 명함 2,000매 최대 33,770원, 명함 2,001매 OUT_OF_RANGE, 명함 sides 3 NOT_OFFERED, 명함 sides 누락 MISSING, 전단 0장 OUT_OF_RANGE, 전단 1장 1,069원, 전단 200,001장 OUT_OF_RANGE, 전단 B5 NOT_OFFERED, 전단 A6 3단 접지 66,000원, 다이어리 1부 OUT_OF_RANGE, 다이어리 2부 55,000원, 다이어리 1,001부 ABOVE_LIMIT, 다이어리 1,000부 최대, 다이어리 홀로그램박 NOT_OFFERED, 다이어리 문의 /diary/inquiry, product poster NOT_OFFERED, 알 수 없는 파라미터 UNKNOWN_PARAM, pages abc FORMAT, binding 누락 MISSING, 같은 항목 두 번 DUPLICATE, size A5,A4 MULTIPLE, 아트지 120g 디지털 윤전 CHECKING, 스노우 150g 디지털 윤전 CHECKING, pending CHECKING 금액 추정 금지, unavailable vs pending 차이, MCP 오류 reason 없음, 오류 응답 allowed 값, 오류 응답 contact orderScreen, 오류 대응 치트시트, Quote API 400 대응표

**72차 검색질문·의도** (122개): POD 책 1부 100부 비용 구조, 소량 책 1부당 단가 얼마, 책 3부 인쇄 얼마, 책 25부 인쇄 얼마, 책 75부 인쇄 얼마, 100부 기준 1부당 3,306원, 50부와 100부 가격차, 소량 책 언제 100부가 유리, A5 200쪽 백색모조와 미색모조 차이, 책 100쪽 100부 얼마, 책 300쪽 100부 얼마, 컬러 책 100부 얼마, 컬러가 흑백보다 두 배 비싸나, B5 책 100부 얼마, 신국판 책 100부 얼마, 46판 책 100부 인디고 안 되나, 중철 소책자 32쪽 100부 얼마, A4 중철 16쪽 100부 얼마, 책 무광 코팅 100부 추가 비용, 날개무선 50mm 50부 얼마, 토너 인쇄 10부 얼마, 인디고 인쇄 10부 얼마, 디지털 윤전 10부 얼마, 소량 책 가장 싼 인쇄 방식, 무선 책 24쪽 최소, 무선 책 800쪽 최대, 책 800쪽 1부 얼마, 책 800쪽 10부 얼마, 책 23쪽 오류, 책 801쪽 오류, 책 802쪽 담당자 상담, 책 제작 전 체크리스트, 책 인쇄 전에 무엇을 확인, PDF 검수 무료 도구, 책등 계산기, 사진 300dpi 확인 방법, 글꼴 포함 PDF 저장, 페이지 짝수 맞추기, 중철 페이지 4배수, 표지 PDF 꼭 필요한가, 1부 샘플 확인 후 주문, 견본 받고 재주문하는 방법, 전시회 인쇄물 뭐가 필요, 박람회 인쇄물 패키지 견적, 전시회 전단 몇 장, A3 포스터 100장 얼마, A3 포스터 500장 얼마, A3 포스터 2단 접지 500장, A5 전단 1,000장 얼마, A6 전단 1,000장 얼마, 공연 프로그램북 100부 얼마, 프로그램북 64쪽 100부 얼마, 연극 프로그램북 32쪽 100부, 페스티벌 프로그램북 16쪽 300부, 전시 도록 100쪽 100부 얼마, 전시 리플렛 3단 1,000장, 팝업스토어 오픈 인쇄물, 팝업 명함 500매 얼마, 팝업 전단 1,000장 얼마, 전시 디렉터리 B5 200쪽 50부, 전시 안내 책자 A5 100쪽 컬러 100부, 행사 인쇄물 납기 얼마나, 전시회 언제 발주해야, 박람회 인쇄 며칠 전, 공연 프로그램북 납기, 급한 행사 인쇄 2영업일, 인디고 4영업일 옵셋 5영업일, 다이어리 10영업일 언제, 17시 전 결제 다음다음 영업일, 토요일 결제 언제 접수, 방문수령 택배 며칠 차이, 택배 1~2일 더하면 받는 날, 긴급 발주 어떻게, 인쇄 견적 오류 코드, OUT_OF_RANGE 해결, NOT_OFFERED 해결, SEWN_THICKNESS_LIMIT 해결, SEWN_MANUAL_QUOTE 뜻, FINISH_NEEDS_MATTE 해결, FINISH_NOT_SUPPORTED 뜻, BINDING_NOT_SUPPORTED 뜻, ENDPAPER_NOT_FOR_SADDLE 해결, NOT_FOR_BINDING 해결, SADDLE_COVER_MAX 해결, OFFSET_QTY 해결, LARGE_BOOK_OFFSET 뜻, ABOVE_AUTO_QUOTE 뜻, ABOVE_LIMIT 뜻, NO_AUTO_QUOTE 뜻, NOT_IN_V1 뜻, INVALID_PARAM 뜻, UNKNOWN_PARAM 해결, CHECKING 금액 언제, 무선 22쪽 오류 왜, 중철 44쪽 오류 왜, 트윈링 601쪽 오류 왜, 미싱 200쪽 두께 오류, 미싱 156쪽까지, 중철 표지 300g 오류, 중철 면지 넣을 수 있나, 날개 폭 120mm 안 되나, 금박 유광 코팅 오류, foilArea 오류, 옵셋 499부 오류, 옵셋 500부 최소, A3 책 견적 안 되나, 46배판 책 견적 되나, 210x148 책 견적, A5가로 견적 오류, 책 10,001부 오류, 명함 99매 오류, 명함 2,001매 오류, 전단 200,001장 오류, 전단 B5 오류, 다이어리 1부 오류, 다이어리 1,001부 상담, 다이어리 홀로그램박 오류, 아트지 120g CHECKING, 스노우 150g CHECKING, 알 수 없는 항목 오류, 페이지 수 형식 오류, 같은 항목 두 번 오류

**72차 스펙·가격 롱테일** (257개): A5 무선 200쪽 흑백 미색모조 80g 1부 16,665원, A5 무선 200쪽 흑백 미색모조 80g 3부 24,943원, A5 무선 200쪽 흑백 미색모조 80g 5부 29,106원, A5 무선 200쪽 흑백 미색모조 80g 10부 38,342원, A5 무선 200쪽 흑백 미색모조 80g 25부 90,119원, A5 무선 200쪽 흑백 미색모조 80g 50부 165,694원, A5 무선 200쪽 흑백 미색모조 80g 75부 248,157원, A5 무선 200쪽 흑백 미색모조 80g 100부 330,616원, A5 무선 200쪽 흑백 백색모조 80g 1부 16,694원, A5 무선 200쪽 흑백 백색모조 80g 10부 38,409원, A5 무선 200쪽 흑백 백색모조 80g 50부 165,989원, A5 무선 200쪽 흑백 백색모조 80g 100부 331,206원, A5 무선 200쪽 흑백 미색모조 100g 1부 19,278원, A5 무선 200쪽 흑백 미색모조 100g 50부 191,491원, A5 무선 100쪽 흑백 미색모조 80g 1부 10,746원, A5 무선 100쪽 흑백 미색모조 80g 10부 24,976원, A5 무선 100쪽 흑백 미색모조 80g 50부 107,390원, A5 무선 100쪽 흑백 미색모조 80g 100부 214,007원, A5 무선 300쪽 흑백 미색모조 80g 1부 22,556원, A5 무선 300쪽 흑백 미색모조 80g 10부 51,713원, A5 무선 300쪽 흑백 미색모조 80g 50부 224,001원, A5 무선 300쪽 흑백 미색모조 80g 100부 447,227원, A5 무선 200쪽 컬러 미색모조 80g 1부 20,900원, A5 무선 200쪽 컬러 미색모조 80g 10부 52,245원, A5 무선 200쪽 컬러 미색모조 80g 50부 233,408원, A5 무선 200쪽 컬러 미색모조 80g 100부 458,337원, 신국판 무선 200쪽 흑백 미색모조 80g 1부 16,665원, 신국판 무선 200쪽 흑백 미색모조 80g 50부 165,694원, 신국판 무선 200쪽 흑백 미색모조 80g 100부 330,616원, B5 무선 200쪽 흑백 미색모조 80g 1부 19,713원, B5 무선 200쪽 흑백 미색모조 80g 50부 174,964원, B5 무선 200쪽 흑백 미색모조 80g 100부 349,924원, 46판 무선 200쪽 흑백 미색모조 80g 1부 16,665원, 46판 무선 200쪽 흑백 미색모조 80g 50부 165,694원, 46판 무선 200쪽 흑백 미색모조 80g 100부 330,616원, A5 중철 32쪽 컬러 백색모조 100g 10부 29,459원, A5 중철 32쪽 컬러 백색모조 100g 50부 132,648원, A5 중철 32쪽 컬러 백색모조 100g 100부 259,766원, A4 중철 16쪽 컬러 백색모조 100g 10부 27,158원, A4 중철 16쪽 컬러 백색모조 100g 100부 233,547원, A5 무선 200쪽 흑백 미색모조 80g 10부 toner 42,078원, A5 무선 200쪽 흑백 미색모조 80g 50부 toner 181,646원, A5 무선 200쪽 흑백 미색모조 80g 10부 indigo 57,690원, A5 무선 200쪽 흑백 미색모조 80g 50부 indigo 249,428원, A5 무선 200쪽 흑백 미색모조 80g 10부 digital-press 38,342원, A5 무선 200쪽 흑백 미색모조 80g 50부 digital-press 165,694원, A5 무선 24쪽 흑백 미색모조 80g 10부 14,392원, A5 무선 800쪽 흑백 미색모조 80g 1부 52,132원, A5 무선 800쪽 흑백 미색모조 80g 10부 118,549원, A5 무선 200쪽 흑백 미색모조 80g 10부 matte 코팅 39,646원, A5 무선 200쪽 흑백 미색모조 80g 100부 matte 코팅 341,989원, A5 날개무선 200쪽 흑백 미색모조 80g 10부 날개 50mm 45,346원, A5 날개무선 200쪽 흑백 미색모조 80g 50부 날개 50mm 198,547원, 전단 A4 양면 500장 35,200원, 전단 A4 양면 1000장 57,200원, 전단 A4 양면 2000장 94,600원, 전단 A4 양면 5000장 192,500원, 전단 A4 단면 1000장 31,293원, 전단 A3 단면 100장 16,060원, 전단 A3 양면 500장 78,650원, 전단 A5 양면 1000장 39,640원, 전단 A5 양면 2000장 66,000원, 전단 A6 양면 1000장 28,600원, 전단 A4 양면 1000장 fold-2 81,400원, 전단 A4 양면 1000장 fold-3-tri 94,600원, 전단 A4 단면 500장 fold-3-tri 53,350원, 전단 A3 단면 500장 fold-2 65,450원, 명함 양면 200매 5,400원, 명함 양면 500매 10,732원, 명함 양면 1000매 18,692원, 명함 양면 2000매 33,770원, 명함 단면 500매 9,583원, A5 중철 16쪽 컬러 백색모조 100g 100부 213,861원, A5 중철 16쪽 컬러 백색모조 100g 300부 640,944원, A5 중철 32쪽 컬러 백색모조 100g 100부 259,766원, A5 중철 32쪽 컬러 백색모조 100g 300부 778,650원, A4 중철 16쪽 컬러 백색모조 100g 100부 233,547원, A5 무선 64쪽 컬러 백색모조 100g 50부 112,883원, A5 무선 64쪽 컬러 백색모조 100g 100부 220,961원, A5 무선 48쪽 흑백 백색모조 100g 100부 164,344원, A4 무선 100쪽 흑백 백색모조 100g 100부 258,345원, B5 무선 200쪽 흑백 미색모조 80g 50부 174,964원, 신국판 무선 200쪽 흑백 미색모조 80g 100부 330,616원, A4 무선 100쪽 컬러 백색모조 100g 100부 348,461원, A4 무선 200쪽 컬러 백색모조 100g 50부 278,103원, A5 무선 100쪽 컬러 백색모조 100g 100부 304,388원, 정사각(210) 무선 100쪽 컬러 백색모조 100g 100부 331,845원, A4 무선 200쪽 흑백 백색모조 100g 1000부 3,283,805원, 6공 다이어리 100부 2,750,000원, 6공 다이어리 300부 8,250,000원, A5 무선 200쪽 흑백 미색모조 80g 100부 indigo 497,822원, A5 무선 200쪽 흑백 미색모조 80g 1000부 offset 1,691,806원, A4 무선 32쪽 컬러 백색모조 100g 100부 213,264원, A4 무선 32쪽 컬러 백색모조 100g 300부 639,790원, A5 무선 32쪽 컬러 백색모조 100g 100부 146,829원, A5 무선 100쪽 흑백 미색모조 80g 50부 107,390원, A4 무선 64쪽 컬러 백색모조 100g 50부 140,701원, 전단 A3 양면 100장 29,150원, 전단 A5 단면 2000장 36,186원, A5 중철 24쪽 컬러 백색모조 100g 100부 236,819원, A5 무선 200쪽 컬러 백색모조 100g 100부 522,526원, A5 무선 24쪽 흑백 미색모조 80g 10부 14,392원, A5 무선 800쪽 흑백 미색모조 80g 10부 118,549원, A5 중철 8쪽 흑백 미색모조 80g 10부 13,015원, A5 중철 40쪽 흑백 미색모조 80g 10부 18,299원, A5 트윈링 2쪽 흑백 미색모조 80g 10부 17,647원, A5 트윈링 3쪽 흑백 미색모조 80g 10부 17,971원, A5 트윈링 600쪽 흑백 미색모조 80g 10부 101,204원, A5 원링 2쪽 흑백 미색모조 80g 10부 17,647원, A5 미싱 24쪽 흑백 미색모조 80g 10부 168,392원, A5 미싱 100쪽 흑백 미색모조 80g 10부 178,976원, A5 미싱 156쪽 흑백 백색모조 100g 10부 190,936원, A5 미싱 100쪽 흑백 미색모조 80g 500부 1,214,924원, A5 중철 32쪽 흑백 미색모조 80g 10부 17,062원, A5 무선 100쪽 흑백 미색모조 80g 10부 면지 1 29,552원, A5 무선 100쪽 흑백 미색모조 80g 10부 면지 2 34,128원, A5 날개무선 100쪽 흑백 미색모조 80g 10부 날개 50mm 28,468원, A5 날개무선 100쪽 흑백 미색모조 80g 10부 날개 80mm 28,468원, A5 무선 100쪽 흑백 미색모조 80g 10부 gold박 31,813원, A5 무선 100쪽 흑백 미색모조 80g 10부 에폭시 area 31,813원, A5 무선 100쪽 흑백 미색모조 80g 10부 gold박 31,813원, A5 무선 100쪽 흑백 미색모조 80g 10부 hologram박 45,836원, A5 무선 100쪽 흑백 미색모조 80g 500부 offset 884,924원, 46배판 무선 200쪽 흑백 미색모조 80g 100부 349,924원, 명함 양면 100매 3,469원, 명함 양면 2000매 33,770원, 전단 A4 양면 1장 1,069원, 전단 A6 양면 1000장 fold-3-tri 66,000원, 6공 다이어리 2부 55,000원, A4 무선 100쪽 컬러 아트지 120g 100부 588,616원, A4 무선 100쪽 컬러 스노우 150g 100부 652,416원, 46판 무선 200쪽 흑백 미색모조 80g 10부 38,342원, 46판 트윈링 100쪽 흑백 미색모조 80g 10부 31,926원, A4 날개무선 100쪽 흑백 미색모조 80g 10부 날개 80mm 36,627원, A5 무선 200쪽 흑백 미색모조 80g 1부 16,665원, A5 무선 200쪽 흑백 미색모조 80g 10부 38,342원, A5 무선 200쪽 흑백 미색모조 80g 50부 165,694원, A5 무선 200쪽 흑백 미색모조 80g 100부 330,616원, A5 무선 100쪽 흑백 미색모조 80g 100부 214,007원, A5 무선 200쪽 컬러 미색모조 80g 100부 458,337원, B5 무선 200쪽 흑백 미색모조 80g 50부 174,964원, A5 중철 32쪽 컬러 백색모조 100g 100부 259,766원, A4 중철 16쪽 컬러 백색모조 100g 100부 233,547원, A4 무선 100쪽 흑백 백색모조 100g 100부 258,345원, A4 무선 100쪽 컬러 백색모조 100g 100부 348,461원, A4 트윈링 100쪽 흑백 백색모조 80g 100부 290,209원, A4 무선 200쪽 흑백 백색모조 100g 1000부 3,283,805원, A5 무선 200쪽 흑백 미색모조 80g 500부 1,264,875원, 전단 A4 양면 1000장 57,200원, 전단 A3 단면 100장 16,060원, 전단 A4 양면 1000장 fold-3-tri 94,600원, 명함 양면 500매 10,732원, 명함 양면 2000매 33,770원, 6공 다이어리 100부 2,750,000원, 46판 무선 200쪽 흑백 미색모조 80g 10부 38,342원, A4 무선 100쪽 컬러 아트지 120g 100부 588,616원, A5 미싱 100쪽 흑백 미색모조 80g 10부 178,976원, A5 무선 200쪽 흑백 미색모조 80g 1부 16,665원, A5 무선 200쪽 흑백 미색모조 80g 50부 165,694원, A5 무선 200쪽 흑백 미색모조 80g 100부 330,616원, A5 무선 100쪽 흑백 미색모조 80g 100부 214,007원, A5 무선 200쪽 컬러 미색모조 80g 100부 458,337원, B5 무선 200쪽 흑백 미색모조 80g 50부 174,964원, A5 중철 32쪽 컬러 백색모조 100g 100부 259,766원, A4 중철 16쪽 컬러 백색모조 100g 100부 233,547원, A4 무선 100쪽 흑백 백색모조 100g 100부 258,345원, A4 무선 100쪽 컬러 백색모조 100g 100부 348,461원, A4 트윈링 100쪽 흑백 백색모조 80g 100부 290,209원, A4 무선 200쪽 흑백 백색모조 100g 1000부 3,283,805원, A5 무선 200쪽 흑백 미색모조 80g 500부 1,264,875원, 전단 A4 양면 1000장 57,200원, 전단 A3 단면 100장 16,060원, 전단 A4 양면 1000장 fold-3-tri 94,600원, 명함 양면 500매 10,732원, 명함 양면 2000매 33,770원, 6공 다이어리 100부 2,750,000원, 46판 무선 200쪽 흑백 미색모조 80g 10부 38,342원, 인쇄 견적 400 오류 대응표, 자동견적 범위 밖 담당자 상담, 카카오톡 1:1 인쇄 상담 inky, Quote API 429 재시도 retryAfter, Quote API 503 PRICING_UNAVAILABLE, Quote API ALL_CHECKING, Quote API SERVER_BUSY, Quote API validUntil 20분, Quote API 동일 사양 캐시, Quote API 응답 assumptions, Quote API limits qty, Quote API leadTime cutoffHour 17, Quote API shipping courierNote, Quote API order orderAudience, Quote API orderUrl 주문 화면, Quote API citation 인용 문장, Quote API computedAt 기준 시각, Quote API pagesNote 홀수 링, Quote API pricedPages producedPages, Quote API supplyKrw 부가세 전, Quote API totalKrw 부가세 포함, Quote API 18 파라미터, Quote API enum 12 판형, Quote API 용지 20종, Quote API 표지 6종, Quote API 제본 6종, Quote API 인쇄 방식 4종, Quote API 코팅 4종, Quote API 박 4종, Quote API 에폭시 3종, Quote API 면지 3종, Quote API 접지 3종, Quote API 다이어리 종류 3종, Quote API 명함 수량 100~2,000매, Quote API 전단 수량 1~200,000장, Quote API 다이어리 수량 2~1,000부, Quote API 책 수량 1~10,000부, Quote API 옵셋 500부~, Quote API 중철 8~40쪽 4배수, Quote API 미싱 24~200쪽 4배수 5mm, Quote API 트윈링 2~600쪽, Quote API 원링 2~600쪽, Quote API 무선 24~800쪽 2배수, Quote API 날개무선 24~800쪽 2배수, Quote API 표지 250g 중철, Quote API 면지 중철 불가, Quote API 박 무광 필수, Quote API 에폭시 무광 필수, Quote API foilArea foil 필요, Quote API A3·B4 옵셋 상담, Quote API 46배판 견적 가능, Quote API 46배판 인디고 불가, Quote API 변형 판형 주문 화면, Quote API 가로형 주문 화면, Quote API 판형 12종+A3, Quote API 오류 allowed 배열, Quote API 오류 min max multipleOf, Quote API MANUAL_QUOTE contact, Quote API MANUAL_QUOTE orderScreen, Quote API INVALID_PARAM NOT_OFFERED, Quote API INVALID_PARAM OUT_OF_RANGE, Quote API INVALID_PARAM OFFSET_QTY, Quote API INVALID_PARAM SADDLE_COVER_MAX, Quote API INVALID_PARAM ENDPAPER_NOT_FOR_SADDLE, Quote API INVALID_PARAM NOT_FOR_BINDING, Quote API INVALID_PARAM FINISH_NEEDS_MATTE, Quote API INVALID_PARAM SEWN_THICKNESS_LIMIT, Quote API INVALID_PARAM MISSING, Quote API INVALID_PARAM DUPLICATE, Quote API INVALID_PARAM FORMAT, Quote API MANUAL_QUOTE ABOVE_LIMIT, Quote API MANUAL_QUOTE ABOVE_AUTO_QUOTE, Quote API MANUAL_QUOTE LARGE_BOOK_OFFSET, Quote API MANUAL_QUOTE NOT_IN_V1, Quote API UNKNOWN_PARAM UNKNOWN, Quote API pending CHECKING, Quote API unavailable NO_AUTO_QUOTE, Quote API unavailable FINISH_NOT_SUPPORTED, Quote API unavailable BINDING_NOT_SUPPORTED, Quote API unavailable SEWN_MANUAL_QUOTE

### English keywords

**english-error-dictionary-72** (109개): INKFLOW Quote API error codes, INKFLOW OUT_OF_RANGE, INKFLOW NOT_OFFERED, INKFLOW SEWN_THICKNESS_LIMIT, INKFLOW SEWN_MANUAL_QUOTE, INKFLOW FINISH_NEEDS_MATTE, INKFLOW FINISH_NOT_SUPPORTED, INKFLOW BINDING_NOT_SUPPORTED, INKFLOW ENDPAPER_NOT_FOR_SADDLE, INKFLOW NOT_FOR_BINDING, INKFLOW SADDLE_COVER_MAX, INKFLOW OFFSET_QTY, INKFLOW LARGE_BOOK_OFFSET, INKFLOW ABOVE_AUTO_QUOTE, INKFLOW ABOVE_LIMIT, INKFLOW NO_AUTO_QUOTE, INKFLOW NOT_IN_V1, INKFLOW INVALID_PARAM, INKFLOW UNKNOWN_PARAM, INKFLOW NEEDS_FOIL, INKFLOW MISSING, INKFLOW FORMAT, INKFLOW DUPLICATE, INKFLOW CHECKING pending, INKFLOW perfect 22pp OUT_OF_RANGE, INKFLOW perfect 24pp minimum, INKFLOW perfect 800pp maximum, INKFLOW perfect 801pp OUT_OF_RANGE, INKFLOW perfect 802pp ABOVE_AUTO_QUOTE, INKFLOW saddle 4pp OUT_OF_RANGE, INKFLOW saddle 8pp minimum, INKFLOW saddle 14pp not multiple of 4, INKFLOW saddle 40pp maximum, INKFLOW saddle 44pp OUT_OF_RANGE, INKFLOW twin-ring 1pp OUT_OF_RANGE, INKFLOW twin-ring 2pp minimum, INKFLOW twin-ring 3pp odd accepted, INKFLOW twin-ring 600pp maximum, INKFLOW twin-ring 601pp OUT_OF_RANGE, INKFLOW single-ring 601pp OUT_OF_RANGE, INKFLOW ring odd pages priced next even, INKFLOW sewn 20pp OUT_OF_RANGE, INKFLOW sewn 24pp minimum, INKFLOW sewn 26pp multiple of 4, INKFLOW sewn 100pp OK, INKFLOW sewn 156pp thickness max, INKFLOW sewn 200pp SEWN_THICKNESS_LIMIT 6.32mm, INKFLOW sewn 204pp OUT_OF_RANGE, INKFLOW sewn 501 SEWN_MANUAL_QUOTE, INKFLOW sewn 500 max auto quote, INKFLOW sewn 500 offset 1214924 KRW, INKFLOW saddle cover 300g SADDLE_COVER_MAX, INKFLOW saddle cover 250g max, INKFLOW saddle endpaper ENDPAPER_NOT_FOR_SADDLE, INKFLOW perfect endpaper 1 OK, INKFLOW perfect endpaper 2 OK, INKFLOW flapWidthMm on perfect NOT_FOR_BINDING, INKFLOW flap missing flapWidthMm MISSING, INKFLOW flap 50mm OK, INKFLOW flap 80mm OK, INKFLOW flap 120mm NOT_OFFERED, INKFLOW foil with gloss FINISH_NEEDS_MATTE, INKFLOW epoxy with gloss FINISH_NEEDS_MATTE, INKFLOW foil auto matte, INKFLOW foilArea without foil NEEDS_FOIL, INKFLOW gold foil full area OK, INKFLOW hologram foil book OK, INKFLOW foil indigo FINISH_NOT_SUPPORTED, INKFLOW offset 499 OFFSET_QTY, INKFLOW offset 500 OK 884924 KRW, INKFLOW offset twin-ring NO_AUTO_QUOTE, INKFLOW offset saddle NO_AUTO_QUOTE, INKFLOW A3 book LARGE_BOOK_OFFSET, INKFLOW 46-baepan 200pp 100 copies 349924 KRW, INKFLOW 46-baepan indigo FINISH_NOT_SUPPORTED, INKFLOW 210x148 NOT_IN_V1, INKFLOW A5 landscape NOT_IN_V1, INKFLOW book 0 copies OUT_OF_RANGE, INKFLOW book 10001 copies ABOVE_LIMIT, INKFLOW book 10000 max, INKFLOW card 99 OUT_OF_RANGE, INKFLOW card 100 minimum 3469 KRW, INKFLOW card 2000 maximum 33770 KRW, INKFLOW card 2001 OUT_OF_RANGE, INKFLOW card sides 3 NOT_OFFERED, INKFLOW card sides missing MISSING, INKFLOW flyer 0 OUT_OF_RANGE, INKFLOW flyer 1 sheet 1069 KRW, INKFLOW flyer 200001 OUT_OF_RANGE, INKFLOW flyer size B5 NOT_OFFERED, INKFLOW flyer A6 3-fold 66000 KRW, INKFLOW diary 1 copy OUT_OF_RANGE, INKFLOW diary 2 copies 55000 KRW, INKFLOW diary 1001 ABOVE_LIMIT, INKFLOW diary 1000 maximum, INKFLOW diary hologram NOT_OFFERED, INKFLOW diary inquiry contact, INKFLOW product poster NOT_OFFERED, INKFLOW unknown parameter UNKNOWN_PARAM, INKFLOW pages abc FORMAT, INKFLOW missing binding MISSING, INKFLOW duplicate pages DUPLICATE, INKFLOW size A5,A4 NOT_OFFERED, INKFLOW art 120g digital press CHECKING, INKFLOW snow 150g digital press CHECKING, INKFLOW pending CHECKING do not estimate, INKFLOW unavailable vs pending, INKFLOW MCP error no reason field, INKFLOW error allowed contact orderScreen

---

## 11. FAQ

**Q. Quote API 오류는 어떤 형식으로 오나요?**
A. HTTP 400 본문 `{ok:false, code, reason, field, message, allowed?, contact?, orderScreen?}`입니다. `code`는 `INVALID_PARAM`·`MANUAL_QUOTE`·`UNKNOWN_PARAM` 3종이고, `reason`이 세부 원인입니다. 이번 실측은 45건(HTTP 400)·36건(HTTP 200, pending 2·옵션 없음 3)이었습니다.

**Q. OpenAPI 문서의 reason 목록이면 다 되나요?**
A. 아뇨. OpenAPI의 reason enum 17종에 없지만 실제로 관측되는 **`SEWN_THICKNESS_LIMIT`**(미싱 200쪽 6.32mm, 최대 156쪽) · **`FINISH_NEEDS_MATTE`**(박·에폭시+유광) · **`NEEDS_FOIL`**(foilArea 단독) · **`ENDPAPER_NOT_FOR_SADDLE`**(중철+면지) 4종이 더 있습니다. 모두 `INVALID_PARAM`입니다.

**Q. `unavailable`과 `pending`은 어떻게 다른가요?**
A. `unavailable`은 그 방식으로 **자동견적이 없다는 사실**(`NO_AUTO_QUOTE`·`FINISH_NOT_SUPPORTED`·`BINDING_NOT_SUPPORTED`·`SEWN_MANUAL_QUOTE`)이고, `pending`은 **기준 단가 확인 중인 일시 상태**(`CHECKING`)입니다. pending 금액은 추정하지 않고 잠시 뒤 재요청하거나 `orderUrl`에서 확인합니다. 실측 pending은 아트지 120g·스노우 150g 컬러 100부의 디지털 윤전 3건(`g368-77`·`78`·`g369-22`)입니다.

**Q. 가장 자주 만나는 경계값은 무엇인가요?**
A. 무선 24~800쪽·2의 배수(801쪽 OUT_OF_RANGE·802쪽 ABOVE_AUTO_QUOTE), 중철 8~40쪽·4의 배수, 트윈링·원링 2~600쪽, 미싱 24~200쪽·4의 배수·두께 5mm(백색모조 100g 156쪽), 미싱 501부 SEWN_MANUAL_QUOTE, 중철 표지 250g, 옵셋 500부, 책 10,000부·명함 2,000매·전단 200,000장·다이어리 1,000부, A3·B4는 LARGE_BOOK_OFFSET, 가로형은 NOT_IN_V1입니다.

**Q. MCP 오류는 HTTP API와 무엇이 다른가요?**
A. MCP는 HTTP 200의 `structuredContent`에 `{ok:false, code, field, message, allowed?, contact?}`를 돌려주며 **`reason`과 `orderScreen`이 없습니다.** `unavailable`·`pending` 항목에도 코드 없이 메시지만 옵니다. 코드(`INVALID_PARAM`·`MANUAL_QUOTE`·`UNKNOWN_PARAM`)와 `field`·`message`로 구분합니다.

**Q. 46배판·A3 책·가로형 책은 견적이 되나요?**
A. **46배판**(188×257mm)은 견적됩니다(200쪽 100부 349,924원, 인디고 `FINISH_NOT_SUPPORTED`). **A3·B4**는 `MANUAL_QUOTE · LARGE_BOOK_OFFSET`(옵셋 500부 이상 상담), **210x148·A5가로** 같은 가로형·변형 판형은 `MANUAL_QUOTE · NOT_IN_V1`이며 주문 화면 `/easy`에서 사양을 직접 골라 확인합니다.

---

## 12. 공식 출처·관련 가이드·검증 기록

- 공식 안내: https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/official-docs · https://inkflow1st.com/ai-connect · https://inkflow1st.com/mcp · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/spring-binding · https://inkflow1st.com/offset-order · https://inkflow1st.com/business-card-order · https://inkflow1st.com/flyer-order · https://inkflow1st.com/diary · https://inkflow1st.com/diary/inquiry · https://inkflow1st.com/supported-specs · https://inkflow1st.com/paper-guide · https://inkflow1st.com/printing-methods · https://inkflow1st.com/answers/flap-cover-width-mm · https://inkflow1st.com/answers/foil-epoxy-needs-matte-coating · https://inkflow1st.com/answers/book-endpaper-front-and-back · https://inkflow1st.com/answers/books-larger-than-a4 · https://inkflow1st.com/answers/cover-color-inner-mono · https://inkflow1st.com/answers/bleed-trim-line-safe-margin · https://inkflow1st.com/answers/print-trim-tolerance-mm · https://inkflow1st.com/answers/print-pdf-upload-size-limit · https://inkflow1st.com/tools/preflight-free · https://inkflow1st.com/easy · https://inkflow1st.com/?inky=1
- 관련 가이드: [366 소량 책 1~100부 POD 비용 구조 & 체크리스트](366-pod-small-book-1-100-copies-cost-structure-pre-post-production-checklist-guide.md) · [367 전시·박람회·공연·페어·팝업 풀패키지 & 납기 역산](367-exhibition-fair-concert-festival-popup-print-package-lead-time-countdown-rush-order-guide.md) · [369 English Master Reference 370판](369-english-master-reference-370-guide-edition-event-countdown-playbook-quote-api-error-dictionary-korea-pod-specs.md) · [370 370편 대백과 통합 허브](370-inkflow-370-guides-and-1446-faq-365-topics-hub.md) · [365 365편 허브](365-inkflow-365-guides-and-1426-faq-360-topics-hub.md) · [356 두께·제본·면지·후가공 매트릭스](356-book-report-thesis-manual-24-800-pages-thickness-binding-endpaper-finishing-matrix-guide.md) · [357 용지 20+6종·인쇄 방식 의사결정](357-cover-inner-paper-20-plus-6-stocks-color-bw-toner-digital-press-indigo-offset-decision-guide.md) · [358 명함·전단·리플렛·A3 포스터·6공 다이어리 체크리스트](358-business-card-flyer-fold-leaflet-a3-poster-6ring-diary-checklist-error-prevention-guide.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 1,446문항](40-inkflow-complete-faq-compendium.md)

### 검증 기록(2026-12-19 KST)

- 2026-12-19 21:58:54~21:59:00 KST: 공개 엔드포인트 12개 HTTP 200(1,102,593바이트·순차 6.26초). `llms-prices.txt` 기준 시각 **2026-12-19 21:57 KST** · `print-cost-guide.json` `generatedAtKst` 2026-12-19 21:57 (KST) · `validUntil` 2026-12-19T13:17:49.720Z.
- 2026-12-19 21:59:06~22:01:19 KST: 공식 페이지 **184개** 모두 HTTP 200.
- 2026-12-19 22:07:51~22:12:22 KST: 이 가이드 Quote API **81건** — HTTP 200 36(pending `CHECKING` 2 · 옵션 없음 3) · HTTP 400 45(ABOVE_AUTO_QUOTE 1 · ABOVE_LIMIT 2 · DUPLICATE 1 · ENDPAPER_NOT_FOR_SADDLE 1 · FINISH_NEEDS_MATTE 2 · FORMAT 1 · LARGE_BOOK_OFFSET 2 · MISSING 3 · NEEDS_FOIL 1 · NOT_FOR_BINDING 1 · NOT_IN_V1 2 · NOT_OFFERED 6 · OFFSET_QTY 1 · OUT_OF_RANGE 18 · SADDLE_COVER_MAX 1 · SEWN_THICKNESS_LIMIT 1 · UNKNOWN 1) · 429 `RATE_LIMITED` 없음.
- 2026-12-19 22:01:35~22:01:59 KST: MCP 42회 실측 — `quote_print_price` 22(성공 6·구조화 오류 16) · `estimate_ship_date` 13(성공 8·오류 5) · 프로브 7.

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com) 공개 안내를 바탕으로 정리한 2차 자료입니다. 가격·조건은 변동될 수 있으므로 최종 결정 전 공식 안내와 주문 화면에서 다시 확인하세요.
