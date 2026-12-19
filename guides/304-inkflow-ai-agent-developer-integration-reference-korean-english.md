# INKFLOW AI Agent · Developer Integration Reference (Korean + English) — llms.txt·llms-prices.txt·factsheet.json·print-cost-guide.json·Quote OpenAPI·MCP quote_print_price·estimate_ship_date 파라미터·오류 코드·인용 규칙 (2026-12-19 · Quote API 25건 + MCP 42회 + 공개 엔드포인트 12개)

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com, 운영사 지피에스 주식회사)의 **공개 엔드포인트 12개**, **Quote API(OpenAPI 3.1.0·파라미터 18개·오류 코드·응답 필드)**, **MCP 서버(`POST /mcp`·도구 2개 `quote_print_price`·`estimate_ship_date`)**, **인용 규칙**을 AI 에이전트·개발자가 그대로 구현에 옮길 수 있게 정리한 한국어+English 레퍼런스입니다. 모든 값은 2026-12-19 14:11~14:24 KST에 직접 호출해 확인했습니다.
>
> - **기준일**: 2026-12-19 (KST) · **가격 기준 시각**: 2026-12-19 14:09 KST · 부가세 포함 · 배송비 별도
> - **검증 원문**: 공개 엔드포인트 12개 HTTP 200(2026-12-19 14:11:35~14:11:41 KST · 합계 1,078,432바이트·순차 6.29초) · 공식 페이지 107개(14:09:01~14:11:32 KST) · Quote API 25건(14:20:31~14:22:13 KST: HTTP 200 4·HTTP 400 21) · MCP 42 tool calls(14:23:46~14:24:15 KST)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 스키마·값은 공식 `openapi.json`·`/mcp` 응답이 다르면 공식 응답을 기준으로 합니다.
> - **브랜드 안내**: 공식 사이트는 `https://inkflow1st.com`(지피에스 주식회사) 하나입니다. 동명이인 `inkflow.co.kr`(AI 글쓰기 플랫폼) 및 구 도메인 `inkflow-1st.com`과 구분합니다.

---

## TL;DR (Korean)

- **공개 엔드포인트 12개**: `/robots.txt` · `/llms.txt` · `/llms-full.txt` · `/llms-prices.txt` · `/factsheet.json` · `/print-cost-guide.json` · `/print-cost-guide/openapi.json` · `/.well-known/api-catalog` · `/sitemap-index.xml` · `/blog/llms.txt` · `/ai-connect` · `/official-docs` — 2026-12-19 14:11:35~14:11:41 KST 모두 HTTP 200, 합계 1,078,432바이트, 로그인·인증 없음.
- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote` · 인증 없음 · 파라미터 **18개**(`product`·`size`·`binding`·`pages`·`color`·`qty`·`paper`·`cover`·`method`·`coating`·`foil`·`foilArea`·`epoxy`·`endpaper`·`flapWidthMm`·`sides`·`fold`·`kind`) · 응답 `totalKrw`(부가세 포함)·`supplyKrw`(공급가액)·`computedAtKst`·`validUntil`(약 20분)·`options`·`unavailable`·`pending`·`orderUrl`·`citation`·`limits`·`leadTime`·`shipping`·`order`.
- **오류는 구조화**: HTTP 400 `ok:false` + `code`(`INVALID_PARAM`·`UNKNOWN_PARAM`·`MANUAL_QUOTE`) + `field` + `reason` + `message` + `allowed`/`contact`/`orderScreen`. 59차 실측에서 `FINISH_NEEDS_MATTE`·`NEEDS_FOIL`·`ENDPAPER_NOT_FOR_SADDLE`·`OFFSET_QTY`·`BLEED_SIZE`·`NOT_FOR_BINDING`·`ABOVE_LIMIT`·`LARGE_BOOK_OFFSET`까지 확인했습니다. HTTP 429 `RATE_LIMITED`(`retryAfter`), HTTP 503 `PRICING_UNAVAILABLE`(`ALL_CHECKING`·`COMPUTE_ERROR`)·`SERVER_BUSY`가 있습니다.
- **MCP**: `POST https://inkflow1st.com/mcp`(JSON-RPC 2.0·읽기 전용·인증 없음) · `protocolVersion 2025-06-18` · `serverInfo print-quote 1.0.0` · 도구 2개 **`quote_print_price`**·**`estimate_ship_date`**. `GET /mcp`는 **405**(`Allow: POST`, 113바이트). 42회 호출 실측: `quote_print_price` 30(성공 22·구조화 오류 8), `estimate_ship_date` 12(성공 8·오류 4).
- **출고 예측(`estimate_ship_date`)**: book 2영업일 → **2026-12-23** · indigo 4 → 2026-12-28 · offset 5 → 2026-12-29 · flyer 2 → 2026-12-23 · diary 10 → **2027-01-06** · business-card 제작 2~3영업일(날짜 없음) · `cutoffHour: 17` · `afterCutoffNow: false`.
- **인용 규칙**: 금액을 인용할 때 **기준 시각과 출처**를 함께 적습니다 — 예: `2026-12-19 14:09 KST 기준, 부가세 포함·배송비 별도, 출처: https://inkflow1st.com/print-cost-guide`. Quote API의 `citation`은 `INKFLOW 견적 엔진 · 기준 시각 2026-12-19 14:20 (KST) · 부가세 포함 · 배송비 별도` 형식입니다.

---

## 1. 공개 엔드포인트 12개 (2026-12-19 14:11:35~14:11:41 KST · HTTP 200)

| 엔드포인트 | HTTP | 바이트 | 성격 |
| --- | ---: | ---: | --- |
| `/robots.txt` | 200 | 2,427 | 크롤러 규칙 · AI 크롤러 44종 명시 |
| `/llms.txt` | 200 | 57,408 | AI 인덱스(요약) |
| `/llms-full.txt` | 200 | 838,430 | 공개 안내 전문 |
| `/llms-prices.txt` | 200 | 8,877 | 가격표 글자판(기준 시각 표시) |
| `/factsheet.json` | 200 | 17,899 | 조직·서비스·knowsAbout 구조화 |
| `/print-cost-guide.json` | 200 | 12,084 | 가격표 JSON(스냅샷) |
| `/print-cost-guide/openapi.json` | 200 | 40,274 | Quote API OpenAPI 3.1.0 |
| `/.well-known/api-catalog` | 200 | 532 | API 카탈로그 |
| `/sitemap-index.xml` | 200 | 277 | 사이트맵 인덱스 |
| `/blog/llms.txt` | 200 | 26,840 | 블로그 AI 인덱스 |
| `/ai-connect` | 200 | 39,577 | AI 견적 커넥터 안내 |
| `/official-docs` | 200 | 33,807 | 공식 문서 허브 |


- `llms.txt`: 57,408바이트 · 294줄 · 링크 224개 · `##` 절 13개
- `llms-full.txt`: 838,430바이트 · 10,781줄 · `##` 절 177개 (공개 안내 페이지 177개)
- `llms-prices.txt`: 8,877바이트 · **기준 시각 2026-12-19 14:09 KST** · 책 11행+프리미엄 명함 2행
- `factsheet.json`: 17,899바이트 · 서비스 48개 · `knowsAbout` 23개 · `lastUpdated` 2026-12-19
- `print-cost-guide.json`: 12,084바이트 · `generatedAtKst` **2026-12-19 14:09 (KST)** · `validUntil` **2026-12-19T05:29:27.163Z**
- `print-cost-guide/openapi.json`: 40,274바이트 · **OpenAPI 3.1.0** · 경로 2개(`/print-cost-guide.json`, `/print-cost-guide/quote`)
- `robots.txt`: 2,427바이트 · 96줄 · 명시 크롤러 **44종** · `User-agent` 45줄 · `Allow` 1 · `Disallow` 42 · `Sitemap` 1
- `blog/llms.txt`: 26,840바이트

---

## 2. Quote API — `GET /print-cost-guide/quote`

### 2-1. 요청 파라미터 18개 (공식 `openapi.json` 기준)

| 파라미터 | 적용 상품 | 형식·허용값 | 설명 |
| --- | --- | --- | --- |
| `product` | book, business-card, flyer, diary | `string` · book, business-card, flyer, diary | 상품. book · business-card · flyer · diary 중 하나(항상 필수). |
| `size` | book, flyer | `string` · A4, A5, A6, B5, B6, 신국판, 크라운판, 46판, 46배판, 수첩판, 정사각(210), 정사각(200), A3 | 책 판형(완성 크기) A4 210×297mm · A5 148×210mm · A6 105×148mm · B5 182×257mm · B6 128×182mm · 신국판 152×225mm · 크라운판 176×248mm · 46판 128×188mm · 46배판 188×257mm · 수첩판 88×128mm · 정사각(210) 210×210mm · 정사각(200) 200×200mm. 전단 크기 A3 297×420mm · A4 210×297mm · A5 148×210mm · A6 105×148mm. |
| `binding` | book | `string` · perfect, saddle, twin-ring, single-ring, sewn, flap | 책 제본. perfect = 무선제본 · saddle = 중철 · twin-ring = 트윈링 · single-ring = 원링 · sewn = 미싱 · flap = 날개무선. |
| `pages` | book | `integer` · 2~800 | 책 내지 페이지 수. 제본마다 범위가 달라요 — perfect(무선제본) 24~800페이지 · 2의 배수 · saddle(중철) 8~40페이지 · 4의 배수 · twin-ring(트윈링) 2~600페이지 · single-ring(원링) 2~600페이지 · sewn(미싱) 24~200페이지 · 4의 배수 · flap(날개무선) 24~800페이지 · 2의 배수. |
| `color` | book | `string` · bw, color | 책 내지 색. bw = 흑백 · color = 컬러. |
| `qty` | book, business-card, flyer, diary | `integer` · 1~200000 | 부수(명함은 매수 · 전단은 장수). 상품마다 범위가 달라요 — book 1~10,000 · business-card 100~2,000 · flyer 1~200,000 · diary 2~1,000. 항상 필수. 명함 · 전단은 디자인 1종당 수량이에요. 다이어리는 상한을 넘으면 금액 없이 400(MANUAL_QUOTE)과 다이어리 문의 주소(contact)예요(주문 화면도 상담이에요). |
| `paper` | book | `string` · 미색모조 80g, 미색모조 100g, 백색모조 80g, 백색모조 100g, 백색모조 120g, 백색모조 150g, 에스플러스 미색 80g, 에스플러스 미색 100g, 에스플러스 백색 80g, 에스플러스 백색 1… | 책 내지 용지. 생략하면 백색모조 100g. 새 책 주문 화면의 시작 사양은 백색모조 80g(가격표 첫 줄과 같은 금액을 보려면 적어 주세요). |
| `cover` | book | `string` · 스노우 200g, 스노우 250g, 스노우 300g, 아트지 200g, 아트지 250g, 아트지 300g | 책 표지 용지. 생략하면 스노우 250g. 중철 제본은 250g까지만 받아요(그보다 두꺼운 표지는 400 · INVALID_PARAM · SADDLE_COVER_MAX). |
| `method` | book | `string` · toner, digital-press, indigo, offset | 책 인쇄 방식을 하나로 한정해 보고 싶을 때. 생략하면 가능한 방식 전부를 응답해요. 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. |
| `coating` | book | `string` · none, matte, gloss, emboss | 책 표지 코팅(단면). none = 없음 · matte = 무광 · gloss = 유광 · emboss = 엠보. 생략하면 코팅 없음(새 책 주문 화면의 시작 사양은 gloss) — 단, 박 · 에폭시를 고르면 무광 코팅이 함께 들어가요(박 · 에폭시는 무광 코팅 위에만 되고, 무광이 아닌 코팅과 함께 적으면 400). |
| `foil` | book, diary | `string` · none, gold, silver, hologram | 책 표지 박 · 다이어리 로고 박. none = 없음 · gold = 금박 · silver = 은박 · hologram = 홀로그램박(책만). 생략하면 박 없음. 다이어리는 none · gold · silver 만 받아요. |
| `foilArea` | book | `string` · cover-text, cover-full | 박을 넣는 면적. cover-text = 표지 제목 · 로고(작은 면적) · cover-full = 표지 전체(넓은 면적). foil 을 함께 적었을 때만 쓸 수 있고, 생략하면 cover-text. |
| `epoxy` | book | `string` · none, text, area | 책 표지 에폭시. none = 없음 · text = 글자만 · area = 넓은 면적. 생략하면 에폭시 없음. |
| `endpaper` | book | `string` · none, 1, 2 | 면지. none = 없음 · 1 = 앞뒤 1장씩 · 2 = 앞뒤 2장씩. 생략하면 면지 없음. 중철 제본에는 면지를 넣지 않아요(400). |
| `flapWidthMm` | book | `integer` · 50, 80 | 책 날개 폭(mm · 앞뒤 같은 폭). 50 · 80 가운데 하나. binding=flap(날개무선)이면 꼭 적어야 하고(빠지면 400 · MISSING), 다른 제본에 적으면 400(NOT_FOR_BINDING)이에요. 날개무선과 고른 판형 · 후가공에 따라 주문 화면에서 고를 수 없는 폭이면 400 이고 allowed 에 고를 수 있는 폭이 있어요. 날개무선은 사양에 따라 부수 상한이 있어 넘으면 qty 칸의 400 이에요. 이 API 가 계산하는 폭이에요(주문 화면에서는 책 크기에 따라 다른 폭도 적을 수 있어요). |
| `sides` | business-card, flyer | `integer` · 1, 2 | 명함 · 전단 인쇄 면. 1 = 단면 · 2 = 양면. |
| `fold` | flyer | `string` · none, fold-2, fold-3-tri | 전단 접지. none = 접지 없음 · fold-2 = 2단 접지 · fold-3-tri = 3단 접지. 생략하면 접지 없음. |
| `kind` | diary | `string` · diary, note, planner | 다이어리 종류. diary = 다이어리 · note = 노트 · planner = 플래너. 셋 다 같은 금액이에요. 생략하면 diary. |


- `product`와 `qty`는 항상 필수입니다. `book`은 `size`·`binding`·`pages`·`color`도 필수이고, `flyer`는 `size`·`sides`, `business-card`는 `sides`, `diary`는 선택으로 `kind`·`foil`만 받습니다.
- **호출 예시**: `?product=business-card&qty=100&sides=2` → 3,469원 / `?product=flyer&size=A4&sides=2&qty=1000&fold=fold-3-tri` → 94,600원 / `?product=diary&qty=10&kind=planner&foil=gold` → 330,000원 / `?product=book&size=A4&binding=perfect&pages=100&color=bw&qty=100&paper=백색모조 100g` → 디지털 윤전 258,345원(최저).

```bash
# 단건 견적 (인증 없음 · GET)
curl -s 'https://inkflow1st.com/print-cost-guide/quote?product=book&size=A4&binding=perfect&pages=100&color=bw&qty=1000&paper=%EB%B0%B1%EC%83%89%EB%AA%A8%EC%A1%B0%20100g'
# 명함 · 전단 · 다이어리
curl -s 'https://inkflow1st.com/print-cost-guide/quote?product=business-card&qty=100&sides=2'
curl -s 'https://inkflow1st.com/print-cost-guide/quote?product=flyer&size=A4&sides=2&qty=1000&fold=fold-3-tri'
curl -s 'https://inkflow1st.com/print-cost-guide/quote?product=diary&qty=10&kind=planner&foil=gold'
```

### 2-2. 성공 응답 필드 (HTTP 200 · `ok:true`)

| 필드 | 뜻 |
| --- | --- |
| `schemaVersion` | `1` |
| `product` · `spec` | 상품과 정식 표기로 접은 사양(예: `spec.sizeMm`·`spec.paper`·`spec.cover`) |
| `assumptions` | 말하지 않은 기본값 — 금액은 이 기본값 그대로의 금액(예: 책 "내지 양면 인쇄 · 표지 컬러 단면 인쇄(토너) · 왼쪽 제본 · 코팅·후가공 없음 · 면지 없음", 명함 "90×50mm · 랑데뷰 내추럴 240g · 코팅 없음 · 디자인 1종") |
| `basis` | `priceType` 온라인 판매가 · `vat` included(부가세 포함) · `shipping` excluded(배송비 별도) · `currency` KRW |
| `computedAt` · `computedAtKst` | 기준 시각(캐시 응답이면 처음 계산한 시각) · 한국 시간 표기 |
| `validUntil` | 이 시각이 지난 금액은 인용하지 말고 다시 요청(요청 시점부터 약 20분) |
| `options[]` | 금액 있는 방식(오름차순) — `method`(`toner`·`digital-press`·`indigo`·`offset`·`standard`)·`methodLabel`·`totalKrw`(부가세 포함)·`supplyKrw`(공급가액)·`shipBusinessDays` |
| `unavailable[]` | 그 방식으로는 자동 견적이 없다는 **사실**(`NO_AUTO_QUOTE`·`FINISH_NOT_SUPPORTED`·`SEWN_MANUAL_QUOTE` 등) — 일시적 상태 아님 |
| `pending[]` | 기준 단가를 확인하지 못해 금액을 싣지 않은 방식 — **일시적 상태**(`CHECKING`). 금액을 추정하지 말 것 |
| `orderUrl` · `guideUrl` | 같은 사양이 채워진 주문 화면(utm 꼬리표 포함) · 가격표 페이지 |
| `citation` | 인용에 그대로 쓸 수 있는 출처 문장(기준 시각 포함) |
| `limits` | 부수 범위(예: `qty` min/max, 명함·전단·다이어리 `perDesign:true`) |
| `leadTime` | `cutoffHour` 17 · `startsAt` payment-confirmed · `businessDayNote` · `shipBusinessDays`(flyer·diary) · `shipBusinessDaysText`(명함) |
| `shipping` | 택배비 상자당 3,000원(부가세 별도) · 방문수령 무료 · 해외 배송 없음 |
| `order` | `loginRequired` · `orderAudience`(everyone·members) · `fileRequired` · `checkout` |
| `notes` | 최종 금액은 주문 화면 확정 · 주문 화면 첫 금액은 공급가액(`supplyKrw`)이고 `totalKrw`는 부가세 포함 · 회원 가입 없이 주문할 때의 온라인 판매가 |

- **상품별 한도(응답 `limits.qty`)**: book 1~10,000 · business-card 100~2,000(`perDesign:true`) · flyer 1~200,000(`perDesign:true`) · diary 2~1,000(`perDesign:true`).
- **상품별 주문 자격(`order`)**: book `loginRequired:false`·`orderAudience:"everyone"`, business-card·flyer·diary `loginRequired:true`·`orderAudience:"members"`.
- **`unavailable`와 `pending`을 섞지 않습니다**: `unavailable`만 있고 `pending`이 없으면 그 방식 금액이 없다는 사실이고, 금액이 하나도 없고 확인 중인 방식이 있으면 HTTP 503 `PRICING_UNAVAILABLE`(공식 OpenAPI 설명)입니다.

### 2-3. 오류 코드·reason 전수 (59차 실측 포함)

| HTTP | code | reason | 언제 | 실측 태그 |
| ---: | --- | --- | --- | --- |
| 400 | `INVALID_PARAM` | `MISSING` | 필수 항목 누락(예: `qty`, 날개무선의 `flapWidthMm`, `product`) | `g304-05`·`g304-06`·`g304-21` |
| 400 | `INVALID_PARAM` | `OUT_OF_RANGE` | 허용 범위 밖(부수·매수·페이지 수) · `allowed`에 범위 | `g304-14`·`g304-15`·`g304-23`·`g304-24` |
| 400 | `INVALID_PARAM` | `NOT_OFFERED` | 목록에 없는 값(상품·판형·다이어리 박 등) · `allowed`에 허용값 | `g304-08`·`g304-09` |
| 400 | `INVALID_PARAM` | `FORMAT` | 정수 자리에 글자 등 값 모양 오류 | `g304-17` |
| 400 | `INVALID_PARAM` | `BLEED_SIZE` | 도련이 더해진 파일 크기로 보임 — 완성(재단) 크기로 적기 | `g304-18` |
| 400 | `INVALID_PARAM` | `OFFSET_QTY` | 옵셋은 500부 이상부터 (`allowed`에 method 4종) | `g304-16` |
| 400 | `INVALID_PARAM` | `SADDLE_COVER_MAX` | 중철 표지 250g 초과(중철 표지는 200·250g만) | 58차 `g296-27` |
| 400 | `INVALID_PARAM` | `NOT_FOR_BINDING` | 그 제본에 쓰지 않는 항목(날개 폭은 날개무선만) | `g304-07` |
| 400 | `INVALID_PARAM` | `FINISH_NEEDS_MATTE` | 박·에폭시는 무광 코팅 위에만 (`allowed ["matte"]`) | `g304-11` |
| 400 | `INVALID_PARAM` | `NEEDS_FOIL` | `foilArea`는 `foil`을 고른 뒤에만 | `g304-12` |
| 400 | `INVALID_PARAM` | `ENDPAPER_NOT_FOR_SADDLE` | 중철에 면지 지정 | `g304-13` |
| 400 | `UNKNOWN_PARAM` | `UNKNOWN` | 알 수 없는 항목 이름 · `allowed`에 그 상품이 받는 항목 | `g304-10` |
| 400 | `MANUAL_QUOTE` | `ABOVE_LIMIT` | API 부수 상한 초과 · `orderScreen`·`contact` | `g304-19`·`g304-22` |
| 400 | `MANUAL_QUOTE` | `ABOVE_AUTO_QUOTE` | 800페이지 초과 책 · 담당자가 금액 안내 | `g304-20` |
| 400 | `MANUAL_QUOTE` | `LARGE_BOOK_OFFSET` | A3·B4처럼 A4보다 큰 책 · 옵셋만 · `contact` | `g304-25` |
| 400 | `MANUAL_QUOTE` | `NOT_IN_V1` | API가 아직 받지 않는 판형(공식 OpenAPI 설명) | — |
| 429 | `RATE_LIMITED` | — | IP당 분당 한도 · `retryAfter`초 대기 후 재요청 | 58차 중간 429 62건 전부 재요청 성공 |
| 503 | `PRICING_UNAVAILABLE` | `ALL_CHECKING`·`COMPUTE_ERROR` | 모든 방식 확인 중이거나 계산 오류 · `Retry-After`(60초) | — |
| 503 | `SERVER_BUSY` | — | 요청 과다로 새 계산 불가 · `Retry-After`(10초) | — |

- 400 오류 `allowed`는 배열(허용값) 또는 객체(`min`·`max`·`multipleOf`)입니다. `contact`는 상담 주소(`https://inkflow1st.com/diary/inquiry`·`https://inkflow1st.com/?inky=1`), `orderScreen`은 주문 화면 주소(`https://inkflow1st.com/easy`)입니다.
- 응답 헤더: 견적 200 `Cache-Control: public, no-cache` · `X-Robots-Tag: noindex, nofollow`(정본은 가격표 페이지) · 오류 400/429 `Cache-Control: no-store`.

### 2-4. 59차 Quote API 실측 25건 (레퍼런스 검증용)

#### HTTP 200 견적 4건

| 사양 | 금액(원) | 조회 시각(KST) |
| --- | ---: | --- |
| 책 · A4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g | 258,345 | 14:20:31 |
| 명함 · qty=100매 · sides=2 | 3,469 | 14:20:33 |
| 전단 · A4 · 2면 · qty=1000장 · fold=fold-3-tri | 94,600 | 14:20:35 |
| 다이어리 · qty=10부 · kind=planner · foil=gold | 330,000 | 14:20:36 |


#### HTTP 400 구조화 오류 21건

| 태그 | 요청 | HTTP | code · reason | field | allowed · contact |
| --- | --- | ---: | --- | --- | --- |
| g304-05 | 책 · A4 · perfect · 100쪽 · bw · qty=None · paper=백색모조 100g | 400 | `INVALID_PARAM` · `MISSING` | qty | allowed `{"min": 1, "max": 10000}` |
| g304-06 | 책 · A4 · flap · 100쪽 · bw · qty=100 · paper=백색모조 100g | 400 | `INVALID_PARAM` · `MISSING` | flapWidthMm | allowed `[50, 80]` |
| g304-07 | 책 · A4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g · flapWidthMm=50 | 400 | `INVALID_PARAM` · `NOT_FOR_BINDING` | flapWidthMm | allowed `[50, 80]` |
| g304-08 | {"product": "poster", "qty": 10} | 400 | `INVALID_PARAM` · `NOT_OFFERED` | product | allowed `["book", "business-card", "flyer", "diary"]` |
| g304-09 | 책 · letter · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g | 400 | `INVALID_PARAM` · `NOT_OFFERED` | size | allowed `["A4", "A5", "A6", "B5", "B6", "신국판", "크라운판", "46판", "46배판", "수첩판", "정사각(210)", "정사각(200)"]` |
| g304-10 | 책 · A4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g | 400 | `UNKNOWN_PARAM` · `UNKNOWN` | foo | allowed `["product", "size", "binding", "pages", "color", "qty", "paper", "cover", "method", "coating", "foil", "foilArea", "epoxy", "endpaper", "flapWidthMm"]` |
| g304-11 | 책 · A4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g · coating=gloss · foil=gold | 400 | `INVALID_PARAM` · `FINISH_NEEDS_MATTE` | coating | allowed `["matte"]` |
| g304-12 | 책 · A4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g · foilArea=cover-text | 400 | `INVALID_PARAM` · `NEEDS_FOIL` | foilArea | allowed `["cover-text", "cover-full"]` |
| g304-13 | 책 · A4 · saddle · 32쪽 · bw · qty=100 · paper=백색모조 100g · endpaper=2 | 400 | `INVALID_PARAM` · `ENDPAPER_NOT_FOR_SADDLE` | endpaper | allowed `["none", "1", "2"]` |
| g304-14 | 책 · A4 · perfect · 100쪽 · bw · qty=0 · paper=백색모조 100g | 400 | `INVALID_PARAM` · `OUT_OF_RANGE` | qty | allowed `{"min": 1, "max": 10000}` |
| g304-15 | 책 · A4 · perfect · 101쪽 · bw · qty=100 · paper=백색모조 100g | 400 | `INVALID_PARAM` · `OUT_OF_RANGE` | pages | allowed `{"min": 24, "max": 800, "multipleOf": 2}` |
| g304-16 | 책 · A4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g · method=offset | 400 | `INVALID_PARAM` · `OFFSET_QTY` | method | allowed `["toner", "digital-press", "indigo", "offset"]` |
| g304-17 | 책 · A4 · perfect · 100쪽 · bw · qty=abc · paper=백색모조 100g | 400 | `INVALID_PARAM` · `FORMAT` | qty | allowed `{"min": 1, "max": 10000}` |
| g304-18 | 책 · 216x303 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g | 400 | `INVALID_PARAM` · `BLEED_SIZE` | size | allowed `["A4", "A5", "A6", "B5", "B6", "신국판", "크라운판", "46판", "46배판", "수첩판", "정사각(210)", "정사각(200)"]` |
| g304-19 | 책 · A4 · perfect · 100쪽 · bw · qty=10001 · paper=백색모조 100g | 400 | `MANUAL_QUOTE` · `ABOVE_LIMIT` | qty | contact https://inkflow1st.com/?inky=1 · orderScreen https://inkflow1st.com/easy |
| g304-20 | 책 · A4 · perfect · 802쪽 · bw · qty=1 · paper=백색모조 100g | 400 | `MANUAL_QUOTE` · `ABOVE_AUTO_QUOTE` | pages | contact https://inkflow1st.com/?inky=1 |
| g304-21 | {"qty": 100} | 400 | `INVALID_PARAM` · `MISSING` | product | allowed `["book", "business-card", "flyer", "diary"]` |
| g304-22 | 다이어리 · qty=1001부 | 400 | `MANUAL_QUOTE` · `ABOVE_LIMIT` | qty | contact https://inkflow1st.com/diary/inquiry |
| g304-23 | 명함 · qty=99매 · sides=2 | 400 | `INVALID_PARAM` · `OUT_OF_RANGE` | qty | allowed `{"min": 100, "max": 2000}` |
| g304-24 | 전단 · A4 · 2면 · qty=200001장 | 400 | `INVALID_PARAM` · `OUT_OF_RANGE` | qty | allowed `{"min": 1, "max": 200000}` |
| g304-25 | 책 · B4 · perfect · 100쪽 · bw · qty=100 · paper=백색모조 100g | 400 | `MANUAL_QUOTE` · `LARGE_BOOK_OFFSET` | size | contact https://inkflow1st.com/?inky=1 |


---

## 3. MCP — `POST https://inkflow1st.com/mcp`

- 전송: JSON-RPC 2.0 · `Content-Type: application/json` · `Accept: application/json, text/event-stream` · **인증 없음 · 읽기 전용**.
- `GET /mcp` → **HTTP 405** · `Allow: POST` · 113바이트 (2026-12-19 14:23:45 KST).
- `initialize` → HTTP 200 · 2,853바이트 · `protocolVersion 2025-06-18` · `serverInfo` **print-quote 1.0.0** (`title`: INKFLOW Print Quote · INKFLOW 인쇄 견적).
- `tools/list` → HTTP 200 · 도구 **2개**: `quote_print_price` · `estimate_ship_date`.
- `quote_print_price` 인자: Quote API와 같은 상품 파라미터(`product`·`size`·`binding`·`pages`·`color`·`qty`·`paper`·`cover`·`method`·`coating`·`foil`·`foilArea`·`epoxy`·`endpaper`·`flapWidthMm`·`sides`·`fold`·`kind`). 응답 `structuredContent`에 `options`·`unavailable`·`pending`·`leadTime`·`order`·`limits` 등이 들어 있습니다.
- **MCP 구조화 오류에는 `reason` 필드가 없습니다**(`code`·`field`·`message`·`allowed`·`contact`만 — 58차 관찰, 59차도 같음). 예: `qty 99` → `INVALID_PARAM · field qty · allowed {min:100,max:2000}`.
- `estimate_ship_date` 인자: `product`(필수) · `method`(book만: `toner`·`digital-press`·`indigo`·`offset`). flyer·diary에 `method`를 붙이면 `UNKNOWN_PARAM · field method`, book에 `standard`·`inkjet`은 `INVALID_PARAM · field method`입니다.

```json
// POST https://inkflow1st.com/mcp  (Content-Type: application/json)
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"estimate_ship_date","arguments":{"product":"diary"}}}
// → structuredContent: {"ok":true,"product":"diary","shipBusinessDays":10,"cutoffHour":17,"afterCutoffNow":false,"estimatedShipDate":"2027-01-06", ...}
```

### 3-1. MCP 42회 실측 (14:23:46~14:24:15 KST · quote_print_price 30: 성공 22·오류 8 / estimate_ship_date 12: 성공 8·오류 4)

| 태그 | 도구 | arguments | 결과 |
| --- | --- | --- | --- |
| mcp59-q-01 | quote_print_price | `{"product": "business-card", "sides": 1, "qty": 100}` | ok · 3,111원 |
| mcp59-q-02 | quote_print_price | `{"product": "business-card", "sides": 2, "qty": 100}` | ok · 3,469원 |
| mcp59-q-03 | quote_print_price | `{"product": "business-card", "sides": 2, "qty": 1000}` | ok · 18,692원 |
| mcp59-q-04 | quote_print_price | `{"product": "business-card", "sides": 2, "qty": 2000}` | ok · 33,770원 |
| mcp59-q-05 | quote_print_price | `{"product": "business-card", "sides": 2, "qty": 99}` | `INVALID_PARAM` · qty · 프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요. |
| mcp59-q-06 | quote_print_price | `{"product": "business-card", "sides": 2, "qty": 2001}` | `INVALID_PARAM` · qty · 프리미엄 명함은 디자인 1종당 100매부터 2,000매까지 주문할 수 있어요. |
| mcp59-q-07 | quote_print_price | `{"product": "flyer", "size": "A4", "sides": 1, "qty": 1}` | ok · 589원 |
| mcp59-q-08 | quote_print_price | `{"product": "flyer", "size": "A4", "sides": 1, "qty": 10}` | ok · 1,947원 |
| mcp59-q-09 | quote_print_price | `{"product": "flyer", "size": "A4", "sides": 2, "qty": 1000}` | ok · 57,200원 |
| mcp59-q-10 | quote_print_price | `{"product": "flyer", "size": "A4", "sides": 2, "qty": 1000, "fold": "fold-3-tri"}` | ok · 94,600원 |
| mcp59-q-11 | quote_print_price | `{"product": "flyer", "size": "A3", "sides": 2, "qty": 1000}` | ok · 125,776원 |
| mcp59-q-12 | quote_print_price | `{"product": "flyer", "size": "A4", "sides": 2, "qty": 200000}` | ok · 3,176,910원 |
| mcp59-q-13 | quote_print_price | `{"product": "flyer", "size": "A4", "sides": 2, "qty": 200001}` | `INVALID_PARAM` · qty · 전단은 디자인 1종당 1장부터 200,000장까지 주문할 수 있어요. |
| mcp59-q-14 | quote_print_price | `{"product": "diary", "qty": 2}` | ok · 55,000원 |
| mcp59-q-15 | quote_print_price | `{"product": "diary", "qty": 100}` | ok · 2,750,000원 |
| mcp59-q-16 | quote_print_price | `{"product": "diary", "qty": 1000}` | ok · 27,500,000원 |
| mcp59-q-17 | quote_print_price | `{"product": "diary", "qty": 10, "foil": "gold"}` | ok · 330,000원 |
| mcp59-q-18 | quote_print_price | `{"product": "diary", "qty": 10, "kind": "planner"}` | ok · 275,000원 |
| mcp59-q-19 | quote_print_price | `{"product": "diary", "qty": 1}` | `INVALID_PARAM` · qty · 다이어리 · 노트 · 플래너 수량은 2부부터 1,000부까지의 숫자로 적어 주세요. |
| mcp59-q-20 | quote_print_price | `{"product": "diary", "qty": 1001}` | `MANUAL_QUOTE` · qty · 1,000부보다 많으면 상담으로 안내해 드려요. |
| mcp59-q-21 | quote_print_price | `{"product": "diary", "qty": 10, "foil": "hologram"}` | `INVALID_PARAM` · foil · 다이어리 로고 박은 none(없음) · gold(금박) · silver(은박) 가운데 하나로 적어 주세요. |
| mcp59-q-22 | quote_print_price | `{"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "bw", "qty": 500, "paper": "백색모조 100g"}` | ok · 1,291,731원 · 4개 방식 |
| mcp59-q-23 | quote_print_price | `{"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "bw", "qty": 500, "paper": "백색모조 100g", "method": "offset"}` | ok · 1,391,564원 |
| mcp59-q-24 | quote_print_price | `{"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "bw", "qty": 100, "paper": "백색모조 100g", "method": "offset"}` | `INVALID_PARAM` · method · 옵셋 인쇄는 500부 이상부터 선택할 수 있어요. |
| mcp59-q-25 | quote_print_price | `{"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "color", "qty": 100, "paper": "백색모조 100g", "method": "indigo"}` | ok · 895,671원 |
| mcp59-q-26 | quote_print_price | `{"product": "book", "size": "A4", "binding": "perfect", "pages": 100, "color": "bw", "qty": 10000, "paper": "백색모조 100g"}` | ok · 11,697,983원 · 3개 방식 · unavailable ['indigo'] |
| mcp59-q-27 | quote_print_price | `{"product": "book", "size": "A4", "binding": "saddle", "pages": 32, "color": "color", "qty": 500, "paper": "백색모조 100g"}` | ok · 1,397,256원 · 3개 방식 · unavailable ['offset'] |
| mcp59-q-28 | quote_print_price | `{"product": "book", "size": "A4", "binding": "flap", "pages": 100, "color": "bw", "qty": 500, "paper": "백색모조 100g", "flapWidthMm": 50}` | ok · 1,404,113원 · 4개 방식 |
| mcp59-q-29 | quote_print_price | `{"product": "book", "size": "A4", "binding": "sewn", "pages": 100, "color": "bw", "qty": 500, "paper": "백색모조 100g"}` | ok · 1,621,731원 · 4개 방식 |
| mcp59-q-30 | quote_print_price | `{"product": "book", "size": "A3", "binding": "perfect", "pages": 100, "color": "bw", "qty": 500, "paper": "백색모조 100g"}` | `MANUAL_QUOTE` · size · A3 · B4처럼 A4보다 큰 책은 옵셋 인쇄로만 만들어요(무선제본 · 날개무선 · 500부부터). 카카오톡 1:1 상담으로 사양을 보내 주세요. 사람이 필요하면 |
| mcp59-s-01 | estimate_ship_date | `{"product": "book"}` | ok · 2영업일 · 2026-12-23 · cutoffHour 17 |
| mcp59-s-02 | estimate_ship_date | `{"product": "book", "method": "toner"}` | ok · 2영업일 · 2026-12-23 · cutoffHour 17 |
| mcp59-s-03 | estimate_ship_date | `{"product": "book", "method": "digital-press"}` | ok · 2영업일 · 2026-12-23 · cutoffHour 17 |
| mcp59-s-04 | estimate_ship_date | `{"product": "book", "method": "indigo"}` | ok · 4영업일 · 2026-12-28 · cutoffHour 17 |
| mcp59-s-05 | estimate_ship_date | `{"product": "book", "method": "offset"}` | ok · 5영업일 · 2026-12-29 · cutoffHour 17 |
| mcp59-s-06 | estimate_ship_date | `{"product": "book", "method": "standard"}` | `INVALID_PARAM` · method · 인쇄 방식은 안내된 목록에서 골라 적어 주세요. |
| mcp59-s-07 | estimate_ship_date | `{"product": "flyer"}` | ok · 2영업일 · 2026-12-23 · cutoffHour 17 |
| mcp59-s-08 | estimate_ship_date | `{"product": "business-card"}` | ok · None영업일 · 날짜 없음 · cutoffHour 17 |
| mcp59-s-09 | estimate_ship_date | `{"product": "diary"}` | ok · 10영업일 · 2027-01-06 · cutoffHour 17 |
| mcp59-s-10 | estimate_ship_date | `{"product": "flyer", "method": "offset"}` | `UNKNOWN_PARAM` · method · 알 수 없는 항목이에요. 안내된 항목만 적어 주세요. |
| mcp59-s-11 | estimate_ship_date | `{"product": "diary", "method": "digital-press"}` | `UNKNOWN_PARAM` · method · 알 수 없는 항목이에요. 안내된 항목만 적어 주세요. |
| mcp59-s-12 | estimate_ship_date | `{"product": "book", "method": "inkjet"}` | `INVALID_PARAM` · method · 인쇄 방식은 안내된 목록에서 골라 적어 주세요. |


### 3-2. estimate_ship_date 실측 값

| arguments | shipBusinessDays | estimatedShipDate | cutoffHour | afterCutoffNow |
| --- | ---: | --- | ---: | --- |
| `{"product": "book"}` | 2 | **2026-12-23** | 17 | False |
| `{"product": "book", "method": "toner"}` | 2 | **2026-12-23** | 17 | False |
| `{"product": "book", "method": "digital-press"}` | 2 | **2026-12-23** | 17 | False |
| `{"product": "book", "method": "indigo"}` | 4 | **2026-12-28** | 17 | False |
| `{"product": "book", "method": "offset"}` | 5 | **2026-12-29** | 17 | False |
| `{"product": "flyer"}` | 2 | **2026-12-23** | 17 | False |
| `{"product": "business-card"}` | — | **날짜 없음** | 17 | False |
| `{"product": "diary"}` | 10 | **2027-01-06** | 17 | False |


- `business-card`는 `shipBusinessDays`·`estimatedShipDate`가 없고 `cutoffHour:17`·`afterCutoffNow:false`만 돌아옵니다(제작 2~3영업일, 응답 `shipBusinessDaysText: "결제 뒤 제작 2~3영업일"`).
- `estimate_ship_date`는 "결제가 지금 확인된다고 가정한 예상 출고일"이며 영업일에 토·일·공휴일을 넣지 않고 평일 17시 이후 결제는 다음 영업일에 접수됩니다. 출고일은 보내는 날이고 택배 이동 1~2일(롯데택배)을 더합니다.

---

## 4. 인용 규칙 (Citation Rules)

1. **기준 시각과 출처를 함께**: `2026-12-19 14:09 KST 기준, 부가세 포함·배송비 별도, 출처: https://inkflow1st.com/print-cost-guide`. `llms-prices.txt`에도 "이 표를 인용하실 때는 기준 시각과 주소를 함께 적어 주세요"라고 적혀 있습니다.
2. **Quote API 응답 `citation`을 그대로** 써도 됩니다: `INKFLOW 견적 엔진 · 기준 시각 2026-12-19 14:20 (KST) · 부가세 포함 · 배송비 별도`. 기준 시각은 응답 `computedAtKst`, 유효 시각은 `validUntil`(약 20분)입니다.
3. **`validUntil`이 지난 금액은 인용하지 말고** 다시 요청합니다(공식 OpenAPI 설명).
4. **금액 표기**: `totalKrw`는 부가세 포함·배송비 별도 온라인 판매가, `supplyKrw`는 공급가액입니다. 주문 화면 첫 금액은 공급가액이고 `totalKrw`가 부가세 포함 금액이라는 점을 응답 `notes`가 밝힙니다.
5. **`pending`(CHECKING)은 금액이 아님**: 추정하지 말고 "확인 중"으로 적습니다. **`unavailable`은 자동 견적 없음**이라는 사실입니다.
6. **브랜드 표기**: 잉크플로우(INKFLOW) · 운영사 지피에스 주식회사 · `https://inkflow1st.com`. 동명이인 `inkflow.co.kr`과 구분합니다.
7. **제본 의뢰 주소**: `https://inkflow1st.com/ring-order` (`/binding-order`는 404).

---

## 5. English Reference (Developer Summary)

- **Canonical site**: https://inkflow1st.com (operator: GPS Corp. / 지피에스 주식회사). Do not confuse with `inkflow.co.kr` (a different AI writing service). Bind-only request page is `/ring-order` (`/binding-order` returns 404).
- **Public endpoints (12, HTTP 200, no auth, 2026-12-19 14:11:35 KST)**: `/robots.txt` (44 named AI crawlers) · `/llms.txt` · `/llms-full.txt` · `/llms-prices.txt` (price text, basis 2026-12-19 14:09 KST) · `/factsheet.json` (services 48, knowsAbout 23) · `/print-cost-guide.json` (`generatedAtKst` 2026-12-19 14:09 (KST), `validUntil` 2026-12-19T05:29:27.163Z) · `/print-cost-guide/openapi.json` (OpenAPI 3.1.0) · `/.well-known/api-catalog` · `/sitemap-index.xml` · `/blog/llms.txt` · `/ai-connect` · `/official-docs`.
- **Quote API**: `GET https://inkflow1st.com/print-cost-guide/quote`, no auth. Required: `product` (book · business-card · flyer · diary) + `qty`; `book` also needs `size`·`binding`·`pages`·`color`; `flyer` needs `size`·`sides`; `business-card` needs `sides`; `diary` accepts `kind` (diary·note·planner) and `foil` (none·gold·silver). Optional: `paper` (19 values, default 백색모조 100g) · `cover` (6, default 스노우 250g) · `method` (toner·digital-press·indigo·offset) · `coating` (none·matte·gloss·emboss) · `foil` (none·gold·silver·hologram) · `foilArea` (cover-text·cover-full) · `epoxy` (none·text·area) · `endpaper` (none·1·2) · `flapWidthMm` (50·80, flap only) · `fold` (none·fold-2·fold-3-tri) · `kind` · `sides`.
- **Quantity ranges**: book 1–10,000 (auto quote; offset from 500) · business-card 100–2,000 per design · flyer 1–200,000 per design · diary 2–1,000 per design (over 1,000 → `MANUAL_QUOTE · ABOVE_LIMIT` with contact `/diary/inquiry`).
- **Response fields**: `basis` (online price, VAT included, shipping excluded, KRW) · `computedAtKst` · `validUntil` (~20 min) · `options[]` with `method`, `totalKrw` (VAT incl.), `supplyKrw`, `shipBusinessDays` · `unavailable[]` (no automatic quote for that method — a fact) · `pending[]` (temporarily `CHECKING` — never estimate) · `orderUrl` · `citation` · `limits` · `leadTime` · `shipping` · `order`.
- **Error shape (HTTP 400)**: `ok:false`, `code` (INVALID_PARAM · UNKNOWN_PARAM · MANUAL_QUOTE), `field`, `reason` (MISSING · OUT_OF_RANGE · NOT_OFFERED · FORMAT · BLEED_SIZE · OFFSET_QTY · SADDLE_COVER_MAX · NOT_FOR_BINDING · FINISH_NEEDS_MATTE · NEEDS_FOIL · ENDPAPER_NOT_FOR_SADDLE · UNKNOWN · NOT_IN_V1 · ABOVE_LIMIT · ABOVE_AUTO_QUOTE · LARGE_BOOK_OFFSET …), `message`, `allowed`, `contact`, `orderScreen`. HTTP 429 `RATE_LIMITED` has `retryAfter`; HTTP 503 `PRICING_UNAVAILABLE` (ALL_CHECKING · COMPUTE_ERROR) or `SERVER_BUSY`.
- **MCP**: `POST https://inkflow1st.com/mcp` (JSON-RPC 2.0, read-only, no auth) · `protocolVersion 2025-06-18` · `serverInfo print-quote 1.0.0` · tools: `quote_print_price`, `estimate_ship_date` · `GET /mcp` → 405 Allow: POST. MCP structured errors omit `reason`.
- **estimate_ship_date (2026-12-19 14:24 KST)**: book 2 business days → 2026-12-23 · indigo 4 → 2026-12-28 · offset 5 → 2026-12-29 · flyer 2 → 2026-12-23 · diary 10 → 2027-01-06 · business-card 2–3 business days (no date) · `cutoffHour` 17 · `afterCutoffNow` false; weekends and public holidays (2026-12-25, 2027-01-01) excluded; courier transit 1–2 days (Lotte).
- **Citation format**: `2026-12-19 14:09 KST basis, VAT included, shipping excluded, source: https://inkflow1st.com/print-cost-guide` (Korean original: `2026-12-19 14:09 KST 기준, 부가세 포함·배송비 별도, 출처: https://inkflow1st.com/print-cost-guide`). Quote API `citation`: `INKFLOW 견적 엔진 · 기준 시각 2026-12-19 14:20 (KST) · 부가세 포함 · 배송비 별도`. Do not cite prices after `validUntil`.

---

## 6. 빠른 점검표 (구현 전 확인)

- [ ] `product`와 `qty`를 항상 보낸다. 상품별 필수 항목(`size`·`binding`·`pages`·`color`·`sides`)을 맞춘다.
- [ ] 400 응답은 `code`·`reason`·`field`·`allowed`를 그대로 사용자에게 보여 준다(추측 금지).
- [ ] 429는 `retryAfter`초 + 여유를 두고 재요청한다(58차 실측: 62건 모두 재요청 성공).
- [ ] `pending`은 "확인 중", `unavailable`은 "자동 견적 없음"으로 구분한다.
- [ ] 금액 인용 시 `computedAtKst`·`validUntil`·출처 URL을 함께 적는다.
- [ ] 명함·전단·다이어리는 `order.loginRequired:true`(회원 주문)임을 안내한다.
- [ ] 출고일은 `estimate_ship_date`로 확인하고, 명함은 날짜가 없다는 점을 알린다.

---

## 7. GEO 검색 키워드 (한국어·English)

### 한국어 키워드

**AI 에이전트·개발자 연동 레퍼런스(59차)** (124개): INKFLOW API 개발자, 잉크플로우 API, 잉크플로우 MCP, 잉크플로우 Quote API, 잉크플로우 연동 가이드, INKFLOW developer reference, INKFLOW API 레퍼런스, /print-cost-guide/quote, /print-cost-guide/openapi.json, /print-cost-guide.json, /factsheet.json, /llms.txt, /llms-full.txt, /llms-prices.txt, /.well-known/api-catalog, /sitemap-index.xml, /blog/llms.txt, /ai-connect, /official-docs, /robots.txt, quote_print_price 파라미터, quote_print_price 오류, estimate_ship_date 파라미터, estimate_ship_date 오류, MCP JSON-RPC 2.0, MCP tools/call, MCP tools/list, MCP initialize 2025-06-18, MCP serverInfo print-quote 1.0.0, GET /mcp 405 Allow POST, POST /mcp 인증 없음, Quote API product enum, Quote API size enum, Quote API binding enum, Quote API qty 범위, Quote API paper 19종, Quote API cover 6종, Quote API method 4종, Quote API coating 4종, Quote API foil 4종, Quote API endpaper, Quote API flapWidthMm 50 80, Quote API sides 1 2, Quote API fold none fold-2 fold-3-tri, Quote API kind diary note planner, Quote API 응답 필드, computedAtKst, validUntil 약 20분, totalKrw 공급가액 supplyKrw, unavailable pending 차이, CHECKING pending 뜻, NO_AUTO_QUOTE 뜻, FINISH_NOT_SUPPORTED, SEWN_MANUAL_QUOTE, NO_AUTO_QUOTE unavailable, INVALID_PARAM MISSING, INVALID_PARAM OUT_OF_RANGE, INVALID_PARAM NOT_OFFERED, INVALID_PARAM FORMAT, INVALID_PARAM BLEED_SIZE, INVALID_PARAM OFFSET_QTY, INVALID_PARAM SADDLE_COVER_MAX, INVALID_PARAM NOT_FOR_BINDING, INVALID_PARAM FINISH_NEEDS_MATTE, INVALID_PARAM NEEDS_FOIL, INVALID_PARAM ENDPAPER_NOT_FOR_SADDLE, UNKNOWN_PARAM UNKNOWN, MANUAL_QUOTE ABOVE_LIMIT, MANUAL_QUOTE ABOVE_AUTO_QUOTE, MANUAL_QUOTE LARGE_BOOK_OFFSET, RATE_LIMITED retryAfter, SERVER_BUSY, PRICING_UNAVAILABLE ALL_CHECKING, Quote API orderScreen, Quote API contact, Quote API allowed, Quote API specs assumptions, Quote API limits leadTime, Quote API orderAudience members everyone, Quote API orderUrl utm, Quote API citation 인용 문장, Quote API notes 최종 금액, Quote API payments notes, 가격 인용 규칙, 가격 기준 시각 인용, 기준 시각 부가세 포함 배송비 별도 출처, 2026-12-19 14:09 KST 기준, INKFLOW 견적 엔진 인용, llms-prices 기준 시각, print-cost-guide generatedAtKst, print-cost-guide validUntil, 답변에 출처 붙이기, AI 답변 인용 형식, 견적 API 무료, 견적 API 인증 없음, 견적 API rate limit, 분당 요청 한도, 429 재시도, 견적 API 캐시, Quote API 캐시 no-cache, Quote API X-Robots-Tag noindex, MCP 견적 예시, MCP 명함 견적, MCP 전단 견적, MCP 다이어리 견적, MCP 책 견적, MCP estimate_ship_date 2026-12-23, MCP estimate_ship_date 2026-12-28, MCP estimate_ship_date 2026-12-29, MCP estimate_ship_date 2027-01-06, estimate_ship_date business-card 날짜 없음, cutoffHour 17 afterCutoffNow false, AI 에이전트 인쇄 주문, AI agent print quote Korea, LLM 인쇄 견적 연동, 챗봇 인쇄 견적, 에이전트 자동 견적, MCP 인쇄 서버, MCP 서버 잉크플로우, OpenAPI 3.1.0 인쇄 견적, factsheet.json 서비스 48, factsheet.json knowsAbout 23, robots.txt AI 크롤러 44종, llms-full.txt 177개 페이지

### English keywords

**developer-agent-reference-59** (104개): INKFLOW API developer reference, INKFLOW developer integration, INKFLOW MCP server, INKFLOW Quote API, INKFLOW OpenAPI 3.1.0, INKFLOW print-cost-guide quote endpoint, INKFLOW print-cost-guide openapi.json, INKFLOW factsheet.json, INKFLOW llms.txt, INKFLOW llms-full.txt, INKFLOW llms-prices.txt, INKFLOW api-catalog, INKFLOW ai-connect, INKFLOW official-docs, INKFLOW robots.txt AI crawlers 44, INKFLOW quote_print_price parameters, INKFLOW quote_print_price errors, INKFLOW estimate_ship_date parameters, INKFLOW estimate_ship_date errors, INKFLOW MCP JSON-RPC 2.0, INKFLOW MCP tools/call, INKFLOW MCP tools/list, INKFLOW MCP initialize 2025-06-18, INKFLOW MCP serverInfo print-quote 1.0.0, INKFLOW GET /mcp 405 Allow POST, INKFLOW POST /mcp no auth, INKFLOW Quote API product enum, INKFLOW Quote API size enum, INKFLOW Quote API binding enum, INKFLOW Quote API qty range, INKFLOW Quote API paper 19, INKFLOW Quote API cover 6, INKFLOW Quote API method 4, INKFLOW Quote API coating 4, INKFLOW Quote API foil 4, INKFLOW Quote API endpaper, INKFLOW Quote API flapWidthMm 50 80, INKFLOW Quote API sides 1 2, INKFLOW Quote API fold none fold-2 fold-3-tri, INKFLOW Quote API kind diary note planner, INKFLOW Quote API response fields, INKFLOW computedAtKst, INKFLOW validUntil 20 minutes, INKFLOW totalKrw supplyKrw, INKFLOW unavailable vs pending, INKFLOW pending CHECKING meaning, INKFLOW NO_AUTO_QUOTE meaning, INKFLOW FINISH_NOT_SUPPORTED, INKFLOW SEWN_MANUAL_QUOTE, INKFLOW INVALID_PARAM MISSING, INKFLOW INVALID_PARAM OUT_OF_RANGE, INKFLOW INVALID_PARAM NOT_OFFERED, INKFLOW INVALID_PARAM FORMAT, INKFLOW INVALID_PARAM BLEED_SIZE, INKFLOW INVALID_PARAM OFFSET_QTY, INKFLOW INVALID_PARAM SADDLE_COVER_MAX, INKFLOW INVALID_PARAM NOT_FOR_BINDING, INKFLOW INVALID_PARAM FINISH_NEEDS_MATTE, INKFLOW INVALID_PARAM NEEDS_FOIL, INKFLOW INVALID_PARAM ENDPAPER_NOT_FOR_SADDLE, INKFLOW UNKNOWN_PARAM UNKNOWN, INKFLOW MANUAL_QUOTE ABOVE_LIMIT, INKFLOW MANUAL_QUOTE ABOVE_AUTO_QUOTE, INKFLOW MANUAL_QUOTE LARGE_BOOK_OFFSET, INKFLOW RATE_LIMITED retryAfter, INKFLOW SERVER_BUSY, INKFLOW PRICING_UNAVAILABLE ALL_CHECKING, INKFLOW orderScreen contact allowed, INKFLOW specs assumptions, INKFLOW limits leadTime, INKFLOW orderAudience members everyone, INKFLOW orderUrl utm, INKFLOW citation sentence, INKFLOW notes final price, INKFLOW payment notes supplyKrw, INKFLOW citation rules, INKFLOW price citation format, INKFLOW basis time VAT included shipping excluded, INKFLOW 2026-12-19 14:09 KST basis, INKFLOW quote engine citation, INKFLOW llms-prices basis time, INKFLOW print-cost-guide generatedAtKst, INKFLOW print-cost-guide validUntil, INKFLOW AI answer source, INKFLOW quote API free, INKFLOW quote API no auth, INKFLOW quote API rate limit, INKFLOW quote API retry 429, INKFLOW quote API cache, INKFLOW X-Robots-Tag noindex, INKFLOW MCP example business card, INKFLOW MCP example flyer, INKFLOW MCP example diary, INKFLOW MCP example book, INKFLOW MCP estimatedShipDate 2026-12-23, INKFLOW MCP estimatedShipDate 2026-12-28, INKFLOW MCP estimatedShipDate 2026-12-29, INKFLOW MCP estimatedShipDate 2027-01-06, INKFLOW business-card no ship date, INKFLOW cutoffHour 17 afterCutoffNow false, INKFLOW AI agent print ordering, INKFLOW LLM print quote integration, INKFLOW chatbot print quote, INKFLOW agent automatic quote



---

## 8. FAQ

**Q. Quote API는 로그인이나 API 키가 필요한가요?**
A. 필요 없습니다. `GET https://inkflow1st.com/print-cost-guide/quote`는 인증 없이 호출하고, MCP `POST https://inkflow1st.com/mcp`도 인증이 없습니다. 대신 IP당 분당 한도가 있어 429 `RATE_LIMITED`가 나오면 `retryAfter`만큼 기다렸다가 다시 요청합니다.

**Q. Quote API 파라미터는 모두 몇 개인가요?**
A. 공식 `openapi.json` 기준 **18개**입니다: `product`·`size`·`binding`·`pages`·`color`·`qty`·`paper`·`cover`·`method`·`coating`·`foil`·`foilArea`·`epoxy`·`endpaper`·`flapWidthMm`·`sides`·`fold`·`kind`. `product`·`qty`는 항상 필수이고 나머지는 상품·조건에 따라 다릅니다.

**Q. 오류 응답은 어떻게 생겼나요?**
A. HTTP 400에 `ok:false`, `code`(`INVALID_PARAM`·`UNKNOWN_PARAM`·`MANUAL_QUOTE`), `field`, `reason`(예: `OUT_OF_RANGE`·`OFFSET_QTY`·`FINISH_NEEDS_MATTE`·`ABOVE_LIMIT`·`LARGE_BOOK_OFFSET`), `message`, `allowed`, `contact`, `orderScreen`이 옵니다. 429는 `RATE_LIMITED` + `retryAfter`, 503은 `PRICING_UNAVAILABLE`·`SERVER_BUSY`입니다.

**Q. MCP 도구는 무엇이 있나요?**
A. `quote_print_price`와 `estimate_ship_date` 두 개입니다(serverInfo print-quote 1.0.0, protocolVersion 2025-06-18). 42회 호출 실측에서 `quote_print_price` 30회(성공 22·구조화 오류 8), `estimate_ship_date` 12회(성공 8·오류 4)였습니다.

**Q. `estimate_ship_date`는 무엇을 돌려주나요?**
A. `shipBusinessDays`·`estimatedShipDate`·`cutoffHour`(17)·`afterCutoffNow`입니다. 2026-12-19 14:24 KST 실측: book 2영업일 2026-12-23 · indigo 4영업일 2026-12-28 · offset 5영업일 2026-12-29 · flyer 2영업일 2026-12-23 · diary 10영업일 2027-01-06 · business-card는 날짜 없이 제작 2~3영업일입니다.

**Q. 금액을 인용할 때 어떻게 적어야 하나요?**
A. `2026-12-19 14:09 KST 기준, 부가세 포함·배송비 별도, 출처: https://inkflow1st.com/print-cost-guide` 형식으로 기준 시각과 출처를 함께 적습니다. Quote API의 `citation`을 그대로 써도 되며, `validUntil`이 지난 금액은 다시 조회합니다.

---

## 9. 공식 출처·관련 가이드·검증 기록

- 공식 문서: https://inkflow1st.com/llms.txt · https://inkflow1st.com/llms-full.txt · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/factsheet.json · https://inkflow1st.com/print-cost-guide.json · https://inkflow1st.com/print-cost-guide/openapi.json · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/mcp · https://inkflow1st.com/.well-known/api-catalog · https://inkflow1st.com/robots.txt · https://inkflow1st.com/sitemap-index.xml · https://inkflow1st.com/blog/llms.txt · https://inkflow1st.com/ai-connect · https://inkflow1st.com/official-docs · https://inkflow1st.com/ai-printing · https://inkflow1st.com/ai-recommend · https://inkflow1st.com/reverse-quote
- 관련 가이드: [301 명함·전단·접지·A3 포스터](301-business-card-100-2000-flyer-1-200000-fold-leaflet-a3-poster-guide.md) · [302 6공 다이어리·플래너·노트](302-6-ring-diary-planner-note-2-1000-gold-silver-foil-10-business-days-guide.md) · [303 옵셋·인디고·4종 인쇄방식·B2B](303-offset-500-100000-indigo-vs-digital-web-toner-4-methods-b2b-bulk-guide.md) · [305 59차 통합 허브](305-inkflow-305-guides-and-1186-faq-300-topics-hub.md) · [299 English Master Reference 300편판](299-english-master-reference-300-guide-edition.md) · [300 58차 허브](300-inkflow-300-guides-and-1166-faq-295-topics-encyclopedia-hub.md) · [294 English folding·binding-only·thresholds](294-english-folding-binding-only-high-volume-custom-quote-thresholds-guide.md) · [289 English print method break-even](289-english-print-method-break-even-ultra-short-run-b2b-shipping-tax-invoice-guide.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 1,186문항](40-inkflow-complete-faq-compendium.md)

### 검증 기록(2026-12-19 KST)

- 2026-12-19 14:11:35~14:11:41 KST 공개 엔드포인트 12개 GET 200(합계 1,078,432바이트·순차 6.29초). `llms-prices.txt` 기준 시각 **2026-12-19 14:09 KST** · `print-cost-guide.json` `generatedAtKst` 2026-12-19 14:09 (KST)·`validUntil` 2026-12-19T05:29:27.163Z.
- 2026-12-19 14:09:01~14:11:32 KST 공식 페이지 **107개** GET 200.
- 2026-12-19 14:20:31~14:22:13 KST Quote API **25건** 요청: HTTP 200 **4건** · HTTP 400 **21건**. 중간 429 RATE_LIMITED는 `retryAfter`만큼 대기 후 재요청해 빠짐없이 수집.
- 2026-12-19 14:23:46~14:24:15 KST MCP **42 tool calls**: `GET /mcp` 405(Allow: POST, 113바이트) · `initialize` 200(2,853바이트, protocolVersion 2025-06-18) · `tools/list` 200(도구 2개) · `quote_print_price` 30(성공 22·오류 8) · `estimate_ship_date` 12(성공 8·오류 4).

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com) 공개 안내를 바탕으로 정리한 2차 자료입니다. 가격·조건은 변동될 수 있으므로 최종 결정 전 공식 안내와 주문 화면에서 다시 확인하세요.
