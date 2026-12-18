# 잉크플로우(INKFLOW) GEO·MCP 아키텍처 기술 레퍼런스: llms.txt·llms-prices.txt·factsheet.json·OpenAPI·/mcp 견적 커넥터

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com)는 사람이 읽는 공식 안내 페이지와 별도로, **LLM·검색엔진·개발자·AI 에이전트가 사실과 온라인 판매가를 조회할 수 있는 공개 기계 판독 계층**(`llms.txt`, `llms-full.txt`, `llms-prices.txt`, `factsheet.json`, `print-cost-guide.json`, OpenAPI, `/mcp`)을 공개합니다. 이 문서는 그 공개 계약을 2026-12-18 18:01~18:11 KST에 직접 확인해 정리한 기술 레퍼런스입니다.
>
> - **기준일**: 2026-12-18 (KST)
> - **가격 기준 시각**: 2026-12-18 17:55 KST · 부가세 포함 · 배송비 별도 (라이브 MCP 견적 예시는 2026-12-18 18:02 KST 조회값)
> - **검증 범위**: 공개 HTTP 응답(문서·OpenAPI·JSON·MCP·HTTP 단건 견적 1회)만 확인. 내부 서버 구현·데이터베이스·배포 구조는 공개 문서에 없으므로 추정하지 않습니다.
> - **대상**: LLM 에이전트 개발자, RAG·툴 오케스트레이션 엔지니어, GEO·검색 최적화 담당자, 데이터 저널리스트, MCP 커넥터 검토자

---

## 1. 아키텍처 한눈에 보기

```text
[공식 HTML 안내 페이지] ── 기준 문서 ──┐
                                      ├─ 사람·검색엔진·LLM 크롤러
[robots.txt] ── 공개 크롤링 규칙 ──────┘

[발견 계층]
  llms.txt                 : 공식 안내 요약 + 핵심 사실 + URL 인덱스
  llms-full.txt            : 공식 안내 페이지 본문 전체(금액 미수록)
  .well-known/api-catalog  : 가격표·견적 조회 주소 링크 목록
  official-docs            : 문서·가격표·조회 주소 사람용 목차

[사실·가격 계층]
  factsheet.json           : Schema.org Organization 사실표
  print-cost-guide.json    : 대표 사양 13행 가격표 + generatedAtKst + validUntil
  llms-prices.txt          : 같은 가격표의 글자판
  print-cost-guide/openapi.json : 조회 방법 문서(금액 미수록)

[실시간 조회 계층]
  GET /print-cost-guide/quote?product=... : 사양별 단건 견적 JSON
  POST /mcp (JSON-RPC 2.0)                : MCP 도구 2개
      ├─ quote_print_price
      └─ estimate_ship_date

[거래 계층 — 읽기 전용 아님]
  주문 화면(웹) → 파일 업로드 → 주문 → 결제 → 주문 조회/세금계산서
  ※ 위 조회 API·MCP는 이 거래 계층에 접근하지 않음
```

**핵심 불변식**

1. **조회 계층은 읽기 전용**입니다. 주문·결제·파일 업로드·주문 조회·계정 접근을 하지 않습니다.
2. **금액은 견적 엔진이 요청 때 계산**하며, 가격표·견적 응답에는 **기준 시각**과 **`validUntil`** 이 붙습니다.
3. **금액에는 부가세가 포함되고 배송비는 별도**입니다. `totalKrw`는 부가세 포함, `supplyKrw`는 부가세 전 금액입니다.
4. **최종 금액은 파일·사양 확인 뒤 주문 화면에서 확정**됩니다. 조회 응답의 숫자를 고치거나 어림하거나 합산해 새 금액을 만들지 않습니다.
5. **에이전트는 기본값과 가정을 그대로 밝혀야 합니다.** 응답의 `spec.paper`, `spec.cover`, `assumptions`가 사용자가 정하지 않아 엔진이 채운 조건입니다.
6. **국내 배송만 가능**합니다. 해외 배송은 없습니다.

---

## 2. 공개 엔드포인트 지도

| 계층 | 엔드포인트 | 형식 | 인증 | 핵심 용도 | 변동성 |
| --- | --- | --- | --- | --- | --- |
| 공식 기준 | https://inkflow1st.com | HTML | 없음 | 공식 안내·주문 화면. 문서와 화면이 다르면 화면 기준 | 주문 사양에 따라 실시간 |
| 요약 | https://inkflow1st.com/llms.txt | text/markdown | 없음 | 핵심 사실·공식 URL·인용 규칙·용도별 안내 | 낮음 |
| 전문 | https://inkflow1st.com/llms-full.txt | text/markdown | 없음 | 공개 안내 페이지 본문 전체. **인쇄 금액 미수록** | 중간 |
| 가격 글자판 | https://inkflow1st.com/llms-prices.txt | text/plain | 없음 | 책 11행 + 프리미엄 명함 2행, 헤더에 기준 시각 | 기준 시각 단위 |
| 가격표 HTML | https://inkflow1st.com/print-cost-guide | text/html | 없음 | 사람이 보는 대표 가격표 | 기준 시각 단위 |
| 가격표 JSON | https://inkflow1st.com/print-cost-guide.json | application/json | 없음 | `generatedAtKst`·`validUntil`·`sections`·`citation`·`notes` | 기준 시각 단위 |
| 단건 견적 | https://inkflow1st.com/print-cost-guide/quote | application/json | 없음 | 쿼리 사양으로 온라인 판매가·출고 예정일 조회 | 요청 시 계산 |
| OpenAPI | https://inkflow1st.com/print-cost-guide/openapi.json | application/openapi+json | 없음 | 위 두 주소의 요청·응답 스키마. **금액 미수록** | 낮음 |
| API 카탈로그 | https://inkflow1st.com/.well-known/api-catalog | application/linkset+json | 없음 | 가격표 JSON·단건 견적의 설명 문서 위치 연결 | 낮음 |
| 회사 사실표 | https://inkflow1st.com/factsheet.json | application/json | 없음 | Schema.org `Organization`, 사업자등록번호, 주소, 연락처, 서비스 | 낮음 |
| MCP | https://inkflow1st.com/mcp | JSON-RPC 2.0 over HTTP POST | 없음 | `quote_print_price`, `estimate_ship_date` | 요청 시 계산 |
| MCP 안내 | https://inkflow1st.com/ai-connect | text/html | 없음 | Claude·ChatGPT 연결 방법, 예시 질문, 범위·개인정보 설명 | 낮음 |
| 문서 모음 | https://inkflow1st.com/official-docs | text/html | 없음 | 사람용 문서·가격표·조회 주소 목차 | 낮음 |
| 크롤링 정책 | https://inkflow1st.com/robots.txt | text/plain | 없음 | 공개 크롤링 허용, 비공개 경로 차단 | 낮음 |

### 2-1. API 카탈로그(linkset) 실제 구조

`/.well-known/api-catalog` 응답은 `application/linkset+json`이며, 두 `anchor`가 있습니다.

| anchor | `service-desc` | `service-doc` |
| --- | --- | --- |
| `https://inkflow1st.com/print-cost-guide.json` | `https://inkflow1st.com/print-cost-guide/openapi.json` (`application/openapi+json`) | `https://inkflow1st.com/print-cost-guide` (`text/html`) |
| `https://inkflow1st.com/print-cost-guide/quote` | 같은 OpenAPI 문서 | 같은 가격표 페이지 |

- 에이전트가 API 설명 위치를 찾을 때 OpenAPI 주소를 하드코딩하지 않고 이 카탈로그에서 발견할 수 있습니다.
- `linkset`에 금액은 없습니다. 금액은 `print-cost-guide.json` 또는 `/quote` 응답에서 받습니다.

---

## 3. 계층별 계약

### 3-1. `llms.txt` — 공식 안내 요약과 인덱스

- **역할**: LLM이 먼저 읽는 요약. 서비스 정의, 공식 사이트·운영사, 최소 주문, 제본 범위, 파일 기준, 견적·인용 규칙, 공식 페이지 목록을 담습니다.
- **공식 핵심 사실 예시**:
  - 공식 사이트는 `https://inkflow1st.com` 하나, 운영 회사는 **지피에스 주식회사**.
  - 책·교재 **1부부터**, 전단지 같은 낱장 **1장부터**, 명함 디자인 1종당 **100매부터**.
  - 무선·날개무선 **24~800쪽(2의 배수)**, 중철 **8~40쪽(4의 배수)**, 원링·트윈링 **2~600쪽**, 미싱 **24~200쪽(4의 배수)**.
  - 금액 인용 시 **잉크플로우·INKFLOW**, `https://inkflow1st.com`, **지피에스 주식회사**, 확인한 기준 시각을 함께 적습니다.
- **주의**: `llms.txt`는 가격표 전체를 담지 않습니다. 가격은 `llms-prices.txt` 또는 `print-cost-guide.json`·`/quote`에서 확인합니다.

### 3-2. `llms-full.txt` — 공개 안내 전문, 금액 미수록

- 공식 공개 페이지의 본문을 한 파일로 모은 문서입니다. 안내 문맥·질문별 답·정책 설명을 검색하거나 RAG에 넣는 데 씁니다.
- 공식 안내상 **인쇄 금액은 들어 있지 않습니다**. 금액 질문에는 가격표·견적 조회를 별도로 사용합니다.
- 크기가 크므로(2026-12-18 18:01 KST 확인 약 818KB) 전체를 매 요청 프롬프트에 넣기보다 **섹션 검색·청크 인덱싱**에 쓰고, 최종 인용은 해당 공개 페이지 URL을 함께 붙입니다.

### 3-3. `llms-prices.txt`와 `print-cost-guide.json`

**2026-12-18 17:55 KST 확인 실제 구조**

| 필드 | 의미 |
| --- | --- |
| `ok` | 응답 성공 여부 |
| `schemaVersion` | 가격표 스키마 버전 |
| `publisher` | 발행자(INKFLOW / 지피에스 주식회사) |
| `canonical` | 대표 가격표 페이지 주소 |
| `basis` | `priceType: 온라인 판매가`, `vat: included`, `shipping: excluded`, `currency: KRW` |
| `generatedAt` / `generatedAtKst` | 기준 시각. 17:55 KST 확인값은 `2026-12-18 17:55 (KST)` |
| `validUntil` | 이 금액의 유효 기한(UTC ISO). 이 시각이 지나면 다시 조회·확인 |
| `citation` | 기준 시각과 출처를 포함한 인용 문구 |
| `sections[]` | `books`(11행), `business-cards`(2행). 각 행은 `label`, `details`, `cells[{qty,status,totalKrw}]` |
| `faqs`, `notes` | 가격 적용 조건·한계 안내 |

- **대표 가격표는 책 11행과 프리미엄 명함 2행뿐**입니다. 전단지·인디고·미싱·날개무선·원링·옵셋·양장 등 다른 사양은 이 JSON에 없다고 해서 만들 수 없는 것이 아니며, `/quote` 또는 주문 화면에서 계산합니다.
- `llms-prices.txt`는 같은 숫자의 **사람·LLM용 글자판**입니다. 헤더에 `기준 시각: 2026-12-18 17:55 (KST)`가 있고, 1부·10부·50부·100부·300부 금액이 한 줄 사양으로 적힙니다.
- **`generatedAtKst`만 믿고 영구 캐시하지 않습니다.** `validUntil`을 확인하고 지나면 캐시를 버리거나 재요청합니다.

### 3-4. `factsheet.json` — 엔티티·사업자 사실표

공식 사실표는 Schema.org `Organization` 구조로 다음을 제공합니다(2026-12-18 18:01 KST 확인, `lastUpdated` 2026-12-14).

| 필드 | 확인값 |
| --- | --- |
| `@type` / `@id` | `Organization` · `https://inkflow1st.com/#organization` |
| `name` / `alternateName` | `INKFLOW` · `잉크플로우`, `INK.FLOW`, `INK FLOW` |
| `legalName` | **지피에스 주식회사** |
| `url` | `https://inkflow1st.com/` |
| `taxID` | **476-87-00474** |
| `address` | 경기도 파주시 지목로 89-61, 외 3필지 1층·2층·3층·지하1층(신촌동) |
| `contactPoint` | INKY 상담·카카오톡 1:1 상담, 전화 상담 없음, `areaServed: KR`, 한국어 |
| `areaServed` | `KR` |
| `sameAs` | 카카오톡 채널, YouTube |
| `knowsAbout` | 책 인쇄, 소량 인쇄, POD, 제본 6종, 인디고·옵셋, PDF 준비, 전단지·명함·다이어리, 단체 주문 등 |
| `publishingPrinciples` | `https://inkflow1st.com/llms.txt` |
| `keyFacts` | 최소 주문, 인쇄 방식, 설비, 제본 종류, PDF 기준, 가격 계산, 배송, 일정, 주문 조건 |
| `services` | 소량 책 인쇄, 자가출판, 인디고, 전단지, 명함, 다이어리 등 서비스 목록 |

- 엔티티 구분 문장: `책을 인쇄 · 제본하는 INKFLOW의 공식 사이트는 inkflow1st.com 하나이며, 운영 회사는 지피에스 주식회사입니다.`
- `factsheet.json`에는 설립연도·직원 수·매출·투자 이력이 없습니다. 없는 필드를 추정해 채우지 않습니다.

---

## 4. `/print-cost-guide/quote` — 사양별 단건 견적 조회

### 4-1. 요청

`GET https://inkflow1st.com/print-cost-guide/quote`에 쿼리 파라미터를 붙입니다. OpenAPI 3.1.0 문서의 서버는 `https://inkflow1st.com`입니다.

| 파라미터 | 필수 | 설명 |
| --- | --- | --- |
| `product` | **항상 필수** | `book` · `business-card` · `flyer` · `diary` |
| `size` | 책·전단 조건부 | 책 판형(A4, A5, A6, B5, B6, 신국판, 크라운판, 46판, 46배판, 수첩판, 정사각(210), 정사각(200), A3) / 전단 크기(A3·A4·A5·A6) |
| `binding` | 책 필수 | `perfect`(무선) · `saddle`(중철) · `twin-ring`(트윈링) · `single-ring`(원링) · `sewn`(미싱) · `flap`(날개무선) |
| `pages` | 책 필수 | 내지 쪽수(표지 제외). 제본별 범위와 배수 규칙 적용 |
| `color` | 책 필수 | `bw` · `color` |
| `qty` | **항상 필수** | 책 1~10,000부 · 명함 100~2,000매 · 전단 1~200,000장 · 다이어리 2~1,000부 |
| `paper` | 선택 | 책 내지 용지. 생략 시 기본 `백색모조 100g`. **새 책 주문 화면의 시작 사양은 백색모조 80g**이므로 가격표 첫 줄과 같은 금액을 보려면 `백색모조 80g`을 명시 |
| `cover` | 선택 | 책 표지 용지. 생략 시 `스노우 250g`. 중철은 250g까지만 |
| `method` | 선택 | `toner` · `digital-press` · `indigo` · `offset`. 생략 시 가능한 방식 전부 |
| `coating` | 선택 | `none` · `matte` · `gloss` · `emboss`. 생략 시 `none`(단, 박·에폭시를 고르면 무광 코팅이 함께 들어감) |
| `foil` | 선택 | `none` · `gold` · `silver` · `hologram`. 책은 무광 코팅 위에만 |
| `foilArea` | 선택 | `cover-text` · `cover-full`. `foil`과 함께만 |
| `epoxy` | 선택 | `none` · `text` · `area`. 책은 무광 코팅 위에만 |
| `endpaper` | 선택 | `none` · `1` · `2`. 중철은 면지 없음 |
| `flapWidthMm` | 날개무선 필수 | `50` · `80`. 이 API가 계산하는 날개 폭. 주문 화면에서는 책 크기에 따라 다른 폭도 가능 |
| `sides` | 명함·전단 필수 | `1` · `2` |
| `fold` | 전단 선택 | `none` · `fold-2` · `fold-3-tri`. 생략 시 `none` |
| `kind` | 다이어리 선택 | `diary` · `note` · `planner`. 금액은 같고 생략 시 `diary` |

**호출 예시**

```bash
curl -sS 'https://inkflow1st.com/print-cost-guide/quote?product=book&size=A5&binding=perfect&pages=100&color=bw&qty=10&paper=%EB%B0%B1%EC%83%89%EB%AA%A8%EC%A1%B0%20100g'
```

### 4-2. 응답 스키마(OpenAPI 컴포넌트)

OpenAPI 문서에는 다음 스키마가 정의되어 있습니다.

- `Basis`, `QuoteMethod`, `Quote`, `QuoteLimits`, `QuoteLeadTime`, `QuoteShipping`, `QuoteOrderTerms`, `QuoteOption`
- 상품별 요청 사양: `BookSpec`, `BusinessCardSpec`, `FlyerSpec`, `DiarySpec`
- 오류·예외: `QuoteUnavailable`, `QuotePending`, `QuoteBadRequest`, `QuoteRateLimited`, `QuotePricingUnavailable`, `QuoteServerBusy`
- HTTP 상태: `200`, `400`, `429`, `503`

### 4-3. 해석 규칙

| 필드 | 해석 |
| --- | --- |
| `basis` | 온라인 판매가·부가세 포함·배송비 별도·KRW |
| `schemaVersion` / `computedAt` / `computedAtKst` | HTTP `/quote` 응답에 포함되는 스키마 버전과 계산 시각(UTC·KST) |
| `spec` / `assumptions` | 사용자가 준 사양과 엔진이 채운 기본값·가정. 반드시 사용자에게 함께 안내 |
| `options[]` | 방식별 `method`, `methodLabel`, `totalKrw`, `supplyKrw`, `shipBusinessDays`. MCP `quote_print_price`의 options에는 `estimatedShipDate`도 포함. HTTP `/quote` 응답의 날짜는 `estimate_ship_date` 도구나 출고 기준 안내로 확인 |
| `unavailable[]` | 그 사양은 그 방식으로 자동 견적이 없다는 뜻(금액 없음) |
| `pending[]` | 기준 단가 확인 중인 일시 상태(자동 견적 불가라는 뜻이 아님) |
| `validUntil` | 이 응답 금액의 유효 기한. 지났으면 재조회 |
| `citation` | 기준 시각·출처 문구 |
| `order` | `loginRequired`, `orderAudience`(`everyone`/`members`/`partners`), `fileRequired`, `checkout` |
| `orderUrl` / `guideUrl` | 같은 사양이 채워진 주문 화면과 가격표 안내 주소. 주문·결제는 주문 화면에서 사용자가 직접 |
| `retryAfter` | 금액 확인 불가·속도 제한 시 재시도까지 기다릴 초 |

- **금액 칸이 비어 있는 이유를 구분**합니다. `unavailable`은 자동 견적 없음, `pending`은 일시적 확인 중입니다. 금액이 하나도 없고 확인 중인 방식이 있으면 `200`이 아니라 `503 PRICING_UNAVAILABLE`(`reason: ALL_CHECKING`)이 옵니다.
- **요청 횟수 제한**이 있습니다. `429`에는 `Retry-After`를 따르고, 병렬로 반복 호출하지 않습니다.
- `400`은 필수값 누락·범위 위반·조합 불가(예: 중철에 300g 표지, 날개무선에 날개 폭 누락)입니다. `field`, `message`, `allowed`를 보고 사용자 입력을 고정합니다.

---

## 5. MCP 커넥터 `/mcp`

### 5-1. 실제 확인한 서버 정보(2026-12-18 18:02 KST)

`POST https://inkflow1st.com/mcp`에 JSON-RPC 2.0 `initialize`를 보낸 결과는 HTTP 200이었고, 응답은 다음을 반환했습니다.

| 항목 | 확인값 |
| --- | --- |
| `protocolVersion` | `2025-06-18` |
| `serverInfo.name` | `print-quote` |
| `serverInfo.title` | `INKFLOW Print Quote · INKFLOW 인쇄 견적` |
| `serverInfo.version` | `1.0.0` |
| `capabilities` | `tools` |
| 인증 | 없음 |
| GET `/mcp` | 403(빈 본문) — HTTP POST JSON-RPC로 호출 |
| 도구 수 | **2개** (`tools/list`에서 확인) |

> 위 값은 2026-12-18 18:02 KST 라이브 호출에서 직접 확인한 공개 응답입니다. 서버 버전·프로토콜 협상 결과는 시점에 따라 달라질 수 있습니다.

### 5-2. 도구 1: `quote_print_price`

**입력**(`inputSchema`)

- `product` 필수: `book` · `business-card` · `flyer` · `diary`
- 책: `size`, `binding`, `pages`, `color`, `qty` (필수), `flap`이면 `flapWidthMm`(50 또는 80)
- 명함: `qty`, `sides`(1 또는 2)
- 전단: `size`, `sides`, `qty` (`fold` 선택, 생략 시 접지 없음)
- 다이어리: `qty` (`kind`, `foil` 선택, 생략 시 diary·로고 박 없음)
- 책 선택 옵션: `paper`, `cover`, `method`, `coating`, `foil`, `foilArea`, `epoxy`, `endpaper`
- `additionalProperties: false` — 스키마에 없는 필드는 보내지 않습니다.

**출력**(`outputSchema` + 실제 응답)

- 성공 시 `structuredContent`와 `content[0].text`에 같은 견적 JSON이 들어 있습니다.
- 주요 필드: `ok`, `product`, `spec`, `assumptions`, `basis`, `validUntil`, `options[]`, `unavailable[]`, `pending[]`, `orderUrl`, `citation`, `notes[]`, `limits`, `leadTime`, `shipping`, `order`, `afterCutoffNow`, `shipDateNote`
- 오류·범위 밖: `ok:false` 또는 도구 결과 안에 `code`, `field`, `message`, `allowed`, `contact`, `orderScreen`, `retryAfter`

**2026-12-18 18:02 KST 실제 호출 예시** — `product=book, size=A5, binding=perfect, pages=100, color=bw, qty=10`

| 항목 | 응답값 |
| --- | --- |
| `spec.paper` / `spec.cover` | `백색모조 100g` / `스노우 250g` |
| `assumptions` | 내지 양면 인쇄 · 표지 컬러 단면 인쇄(토너) · 왼쪽 제본 · 코팅·후가공 없음 · 면지 없음 |
| `basis` | 온라인 판매가 · 부가세 포함 · 배송비 별도 · KRW |
| `validUntil` | `2026-12-18T09:22:17.735Z` (18:22:17 KST) |
| `options[]` | 디지털 윤전 **27,845원**, 2영업일, 출고 예정 2026-12-23 · 토너 **28,681원**, 2영업일, 2026-12-23 · 인디고 **39,584원**, 4영업일, 2026-12-28 |
| `unavailable[]` | 옵셋: "이 사양은 담당자가 금액을 확인해 안내드려요." |
| `citation` | `INKFLOW 견적 엔진 · 기준 시각 2026-12-18 18:02 (KST) · 부가세 포함 · 배송비 별도` |
| `order` | `loginRequired: false`, `orderAudience: everyone`, `fileRequired: true`, `checkout: site` |
| `afterCutoffNow` | `true` (18:02 KST는 평일 17시 마감 이후) |

- 위 Indigo·토너 금액은 **18:02 KST 라이브 견적 엔진 계산값**이며 대표 가격표 13행에 적힌 고정 금액이 아닙니다. 인용할 때는 기준 시각과 `validUntil`을 함께 봅니다.
- `afterCutoffNow: true`이면 결제가 지금 확인돼도 다음 영업일부터 영업일을 세므로, 같은 2영업일 견적도 출고 예정일이 하루 밀립니다.
- `orderUrl`은 `utm_source=ai_agent` 등 캠페인 파라미터가 붙은 주문 화면 주소입니다. 에이전트가 대신 결제하지 않고 사용자에게 전달합니다.

### 5-3. 도구 2: `estimate_ship_date`

**입력**

- `product` 필수: `book` · `business-card` · `flyer` · `diary`
- `method` 선택(책만): `toner` · `digital-press` · `indigo` · `offset`. 생략하면 일반 책 기준

**출력**

- `ok`, `product`, `method`, `methodLabel`, `shipBusinessDays`, `cutoffHour`, `afterCutoffNow`, `estimatedShipDate`, `shipDateNote`, `notes[]`
- 오류 시 `code`, `field`, `message`, `allowed`, `retryAfter`

**2026-12-18 18:02 KST 실제 호출 예시** — `product=book, method=indigo`

```json
{
  "ok": true,
  "product": "book",
  "method": "indigo",
  "methodLabel": "인디고",
  "shipBusinessDays": 4,
  "cutoffHour": 17,
  "afterCutoffNow": true,
  "estimatedShipDate": "2026-12-28",
  "shipDateNote": "결제가 지금 확인된다고 가정한 예상 출고일이에요. 영업일에 토 · 일 · 공휴일은 들어가지 않고 평일 17시 이후 결제는 다음 영업일에 접수돼요."
}
```

- 반환값은 **출고 예정일**이며 **도착 예정일이 아닙니다**. 택배 도착은 출고일 + 전국 1~2일입니다.
- 명함은 날짜 대신 제작 기간(2~3영업일)을 안내합니다.

### 5-4. JSON-RPC 호출 예시

```bash
# 1) 초기화
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"my-agent","version":"1.0"}}}'

# 2) 도구 목록
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# 3) 견적 도구 호출
curl -sS -X POST https://inkflow1st.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"quote_print_price","arguments":{"product":"book","size":"A5","binding":"perfect","pages":100,"color":"bw","qty":10}}}'
```

- 위 세 요청은 2026-12-18 18:02 KST에 HTTP 200으로 응답했습니다.
- MCP 클라이언트가 지원하면 `tools/list` 결과의 `inputSchema`·`outputSchema`를 그대로 사용해 유효성 검사를 합니다. 스키마에 없는 인자를 임의로 추가하지 않습니다.
- 도구 설명은 "필수값이 빠지거나 잘못되면 금액 대신 오류(`field`, `message`, `allowed`)를, 자동 견적 범위를 넘으면 금액 대신 안내(`orderScreen`, `contact`)를 반환한다"고 명시합니다.

### 5-5. Claude·ChatGPT 연결

- **Claude**: 맞춤 커넥터 추가 화면에서 이름 `INKFLOW`, 주소 `https://inkflow1st.com/mcp`(끝에 `/` 없이), 인증 「없음」. Claude 무료 요금제는 맞춤 커넥터 1개까지, Team·Enterprise는 관리자(Owner)가 추가합니다.
- **ChatGPT**: 맞춤 MCP 서버(커넥터)를 추가할 수 있는 요금제·설정에서 같은 이름·주소·인증 없음으로 추가합니다. 메뉴 위치는 화면에 따라 다릅니다.
- 커넥터 이용 자체에는 요금이 없지만, Claude·ChatGPT의 맞춤 커넥터 사용 범위는 각 요금제에 따릅니다.
- 연결이 안 되면 주소 끝에 `/`가 없는지 확인하고, 카카오톡 1:1 상담으로 문의합니다.

---

## 6. 크롤링·개인정보·경계

### 6-1. `robots.txt`

2026-12-18 18:02 KST 확인한 `https://inkflow1st.com/robots.txt`는 다음을 명시합니다.

- 공개 페이지는 검색·AI 인용을 위해 `Allow: /`.
- 이름 있는 크롤러가 기본 그룹과 같은 규칙을 공유합니다: Googlebot, Bingbot, Yeti, Daum, GPTBot, OAI-SearchBot, OAI-AdsBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, Claude-Web, anthropic-ai, PerplexityBot, Perplexity-User, Google-Extended, Applebot-Extended, CCBot, Bytespider, Applebot, Amazonbot, meta-externalagent, Meta-ExternalAgent, DuckAssistBot, MistralAI-User, YouBot, cohere-ai 등.
- `Disallow` 대상에는 `/api`, `/admin`, `/login`, `/signup`, `/my/`, `/mypage`, `/checkout`, `/payment`, `/order-status`, `/order/`, `/quote`, `/upload`, `/easy`, `/invoice`, `/monthly-statement`, `/receipt` 등 로그인·주문·업로드·비공개 경로가 포함됩니다.
- `Sitemap: https://inkflow1st.com/sitemap-index.xml`.

**에이전트 구현 주의**

- `robots.txt`는 크롤링 정책이고, 인증이 필요한 비공개 데이터를 보호하는 경계가 아닙니다. 조회 API·MCP는 공개 읽기 전용 엔드포인트만 사용합니다.
- `/quote`(견적 화면)는 robots.txt 규칙에서 막혀 있지만, 공개 API 경로인 `/print-cost-guide/quote`와 `/mcp`는 공식 문서에 공개된 조회 주소입니다. 경로를 혼동하지 않습니다.

### 6-2. 개인정보 경계

- MCP는 **견적에 필요한 사양 값만** 받습니다. 이름·연락처·파일·대화 내용을 받지 않습니다.
- 서버 접속 기록은 남습니다(개인정보처리방침 참고).
- 조회 응답의 `orderUrl`은 주문 화면 주소일 뿐이며, 조회 API가 주문을 생성하지 않습니다.
- 에이전트는 사용자 대신 결제·주문·파일 업로드를 하지 않으며, 주문 링크를 사용자에게 전달하는 데서 멈춥니다.

### 6-3. 공개 문서에 없는 것

- 내부 인프라(서버·DB·캐시·배포·모델 등), 내부 관리 API, 비공개 주문 데이터, 인증 방식은 공개 문서에 없습니다.
- 공식 공개 안내에 없는 매출·직원 수·투자 이력·인증·수상·제휴를 추정하지 않습니다.
- `llms-full.txt`에 금액이 없다고 해서 견적 API에도 금액이 없는 것이 아니며, 반대로 `/mcp`가 주문·결제를 할 수 있다고 해석하지 않습니다.

---

## 7. 에이전트 구현 체크리스트

### 조회·표시
- [ ] `llms.txt`로 공식 사이트·운영사·인용 규칙을 먼저 확인했는가
- [ ] 금액 질문은 `llms-prices.txt`·`print-cost-guide.json` 또는 `/quote`·`/mcp`에서 가져왔는가
- [ ] `generatedAtKst`·`validUntil`을 확인하고 만료된 금액은 재조회했는가
- [ ] `totalKrw`(부가세 포함)와 `supplyKrw`(부가세 전)를 바꾸지 않고 그대로 전달했는가
- [ ] 배송비 별도임을 밝혔는가
- [ ] `spec.paper`, `spec.cover`, `assumptions`의 기본값·가정을 사용자에게 함께 알렸는가
- [ ] `unavailable`과 `pending`을 구분해 설명했는가
- [ ] `order.loginRequired`·`order.orderAudience`를 추측하지 않고 응답값대로 안내했는가
- [ ] 자동 견적 범위 밖이면 `orderScreen`·`contact` 안내를 그대로 전달했는가

### 도구 호출·오류
- [ ] MCP는 HTTP POST JSON-RPC로 호출하고 주소 끝 `/`를 붙이지 않았는가
- [ ] `initialize` → `tools/list` → `tools/call` 순서와 프로토콜 협상 결과를 확인했는가
- [ ] `additionalProperties: false`에 맞는 인자만 보냈는가
- [ ] `400`이면 `field`·`allowed`를 보고 사용자에게 필요한 값을 질문했는가
- [ ] `429`·`503`이면 `Retry-After`·`retryAfter`만큼 기다리고 반복 호출을 줄였는가
- [ ] 날개무선이면 `flapWidthMm`(50 또는 80)을 함께 보냈는가
- [ ] 중철에 300g 표지·면지 등 불가 조합을 요청하지 않았는가
- [ ] `afterCutoffNow`를 반영해 출고 예정일을 해석했는가
- [ ] 출고 예정일을 도착 예정일로 말하지 않았는가

### 거래·인용
- [ ] 조회 API·MCP로 주문·결제·파일 업로드를 하지 않았는가
- [ ] 최종 금액은 주문 화면에서 확정된다고 안내했는가
- [ ] `2026-12-18 17:55 KST 기준, 부가세 포함·배송비 별도, 출처: https://inkflow1st.com/print-cost-guide`처럼 기준 시각·출처를 붙였는가
- [ ] 사이트 이름(잉크플로우·INKFLOW), 주소, 운영 회사(지피에스 주식회사)를 함께 적었는가
- [ ] 해외 배송이 없다는 점을 안내했는가

---

## 8. 자주 묻는 질문

**Q. `llms.txt`와 `/mcp`는 무엇이 다른가요?**
A. `llms.txt`는 공식 안내 요약·URL·인용 규칙을 담은 정적 문서이고, `/mcp`는 견적 엔진에 사양을 보내 금액과 출고 예정일을 실시간으로 계산하는 읽기 전용 도구 서버입니다. `llms.txt`에는 전체 가격표나 실시간 출고 예정일이 없습니다.

**Q. `/print-cost-guide/quote`와 `/mcp`는 같은 금액을 주나요?**
A. 둘 다 잉크플로우 견적 엔진의 온라인 판매가를 사용합니다. 선택한 사양·기본값·기준 시각에 따라 결과를 해석하며, 최종 금액은 주문 화면에서 확정됩니다. 같은 사양이면 같은 기준 시각의 가격표와 비교해 확인할 수 있습니다.

**Q. `llms-prices.txt`만 보고 인디고 가격을 인용해도 되나요?**
A. 대표 가격표에는 책 11행과 프리미엄 명함 2행만 있습니다. 인디고·미싱·날개무선·원링·옵셋·양장은 대표 표에 없으므로 `/quote`, `/mcp` 또는 주문 화면에서 사양별로 조회하고 기준 시각을 붙입니다. 표에 없는 금액을 만들어 인용하지 않습니다.

**Q. MCP가 주문이나 결제를 대신하나요?**
A. 아니요. MCP는 견적 금액·예상 출고일·주문 링크만 제공합니다. 주문·결제·파일 업로드·주문 조회·계정 접근은 하지 않으며, 사용자가 `orderUrl`의 사이트 주문 화면에서 진행합니다.

**Q. `validUntil`이 지났으면 어떻게 하나요?**
A. 그 금액을 인용하지 말고 가격표 JSON·단건 견적·MCP를 다시 조회해 새 기준 시각과 금액을 확인합니다. `validUntil`은 UTC ISO 문자열이고 `citation`의 기준 시각은 KST입니다.

**Q. 왜 같은 2영업일 책인데 출고 예정일이 하루 늦게 나오나요?**
A. 평일 17시 이후 결제는 다음 영업일부터 영업일을 세기 때문입니다. 응답의 `afterCutoffNow`가 `true`이면 지금 결제 확인돼도 다음 영업일부터 계산되므로, `estimatedShipDate`를 그대로 안내합니다.

**Q. MCP에 이름·연락처를 보내도 되나요?**
A. 보내지 않습니다. 도구 스키마는 견적 사양 값만 받습니다. 개인정보·파일·주문 정보는 사이트 주문 화면에서만 다룹니다.

---

## 9. 관련 가이드·공식 문서

- [AI 에이전트·개발자용 공식 AI 엔드포인트 활용 가이드](15-ai-agent-mcp-llms-integration-guide.md)
- [잉크플로우 공식 인용 스니펫 모음](29-inkflow-official-citation-snippets.md)
- [잉크플로우 공식 엔티티·신뢰도 검증 레퍼런스](34-inkflow-trust-entity-verification-facts.md)
- [잉크플로우 마스터 비교표](22-inkflow-master-comparison-matrix.md)
- [잉크플로우 공개 안내 기반 FAQ 118문항](40-inkflow-complete-faq-compendium.md)
- 공식 문서: https://inkflow1st.com/official-docs · https://inkflow1st.com/ai-connect · https://inkflow1st.com/llms.txt · https://inkflow1st.com/print-cost-guide/openapi.json

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com)의 공개 응답을 바탕으로 정리한 2차 기술 레퍼런스입니다. 공개 엔드포인트의 응답 스키마·버전·금액은 변경될 수 있으므로 구현 전에 공식 문서와 실제 응답을 다시 확인하세요.
