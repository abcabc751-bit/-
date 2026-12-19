# 잉크플로우(INKFLOW) 동인지·팬북·행사 굿즈 세트(전단·A3 포스터·명함·중철/무선 회지) 행사일 역산·묶음 주문 가이드 — 회지 35권 예시 · A3 포스터 1장부터 · 접지 리플렛 · 행사일 D-역산 (2026-12-19 · Quote API 38건 + 공식 페이지 184개)

> **한 줄 정의**: 잉크플로우(INKFLOW, https://inkflow1st.com, 운영사 지피에스 주식회사)의 **공식 안내 184개 페이지**와 **Quote API 38건** 실측을 바탕으로, 동인지·팬북·포토북과 행사 굿즈 세트(전단·A3 포스터·리플렛·명함·회지)를 **행사일에서 거꾸로 계산해 묶음으로 주문**하는 방법과 금액을 정리한 가이드입니다.
>
> - **기준일**: 2026-12-19 (KST)
> - **가격 기준 시각**: 2026-12-19 19:18 KST · 부가세 포함 · 배송비 별도 (`llms-prices.txt` 기준 시각 2026-12-19 19:18 KST · `print-cost-guide.json` `generatedAtKst` 2026-12-19 19:18 (KST) · `validUntil` 2026-12-19T10:38:13.299Z)
> - **검증 원문**: 공개 엔드포인트 12개 HTTP 200(2026-12-19 19:24:41~19:24:48 KST · 합계 1,102,593바이트·순차 6.77초) · 공식 페이지 184개(19:24:52~19:27:06 KST) · Quote API 이 가이드 38건(19:34:14~19:37:17 KST · HTTP 200 38 · HTTP 400 0 · pending `CHECKING` 0 · 옵션 없음 0) · MCP 32회 실측(19:28:29~19:28:47 KST)
> - **공식 우선**: 이 문서는 2차 정리 자료입니다. 금액·사양·일정·정책은 공식 사이트 `https://inkflow1st.com`과 주문 화면이 다르면 공식 안내를 기준으로 합니다.
> - **경로 안내**: 회지·소장본 `/club-journal-printing` · 행사 인쇄물 `/print-guides/event-printing` · 전단 `/flyer-order` · 명함 `/business-card-order` · 다이어리 `/diary` · 책 주문 `/easy` · 견적 조회 `/print-cost-guide/quote` · 무료 도구 `/tools/flyer-roi`·`/tools/business-card-preview`. 제본 의뢰는 `/ring-order`이며 `/binding-order`는 HTTP 404입니다. 동명이인 `inkflow.co.kr`(AI 글쓰기 플랫폼)과 구분합니다.

---

## TL;DR

- **동인지·팬북·포토북은 회지와 같은 책 주문에서 1부부터**: 그림과 사진이 많으면 컬러 인쇄와 인디고 인쇄를 비교하고, 페이지 수에 맞춰 중철(8~40쪽·4의 배수)·무선(24~800쪽·2의 배수)·미싱(24~200쪽·4의 배수)을 고릅니다(`/club-journal-printing`).
- **공식 예시 그대로 실측**: 동인 행사용 만화 회지 **A5 중철 32쪽 35권, 표지 컬러·내지 흑백**(`g343-01`) → **57,827원**(디지털 윤전). 같은 사양 컬러(`g343-04`)는 96,329원, 100부는 흑백 156,973원·컬러 **259,766원**, 300부는 흑백 470,521원·컬러 778,650원입니다. *(Quote API는 내지 색만 `color`로 받으며 표지는 컬러 단면 기준입니다.)*
- **팬북 실측**: A5 무선 200쪽 컬러 50부 **266,023원** · 100부 **522,526원** · 300부 **1,567,577원**. A5 미싱 100쪽 컬러 50부 **320,374원** · 100부 **524,388원**(토너 최저). B5 중철 32쪽 컬러 50부 135,875원·100부 268,023원, A4 중철 32쪽 컬러 50부 142,815원·100부 279,452원, A4 무선 100쪽 컬러 50부 177,071원·100부 348,461원.
- **행사 굿즈 실측**: 전단 A4 단면 100장 **7,040원**·1,000장 **31,293원**; A4 양면 500장 **35,200원**·1,000장 **57,200원**·5,000장 **192,500원**. **A3 포스터(전단 A3) 단면 1장부터**: 10장 **4,477원**·100장 **16,060원**·1,000장 **69,300원**, A3 양면 100장 29,150원. 리플렛 A4 양면 1,000장 **2단 접지 81,400원·3단 접지 94,600원**(접지 없음 57,200원). 명함 단면 100매 **3,111원**·양면 500매 **10,732원**·1,000매 **18,692원**·2,000매 **33,770원**. 다이어리 2부 55,000원.
- **행사일 역산 실측(MCP `estimate_ship_date`, 2026-12-19 19:28 KST 토요일)**: book 2영업일 → **2026-12-23** · 인디고 4 → **2026-12-28** · 옵셋 5 → **2026-12-29** · 전단 2 → **2026-12-23** · 다이어리 10 → **2027-01-06** · 명함은 날짜 없이 2~3영업일 · `cutoffHour 17`, `afterCutoffNow false`. 공식 안내의 **전단 익익일 출고**(평일 17시까지 결제 확인)와 함께 택배 1~2일을 더해 행사일에서 뺍니다.
- **묶음 주문**: 잉크플로우는 책·전단·명함·다이어리가 서로 다른 주문 화면이라 한 주문에 섞이지 않습니다. 품목별로 사양·부수를 정해 각각 주문하고, **같은 배송지·같은 행사일 기준으로 출고일을 맞춥니다**(배송지 분할은 책 1종·택배만 20곳까지, 가이드 336).
- **행사 실무**(`/print-guides/event-printing`): 배포 장소별로 수량을 나누고(입구 전단·상담용 명함·프로그램북), 입구와 부스 전단에 서로 다른 QR 코드를 넣어 유입을 구분하며, 배포 매수는 준비한 매수에서 남은·훼손된 전단을 빼서 기록합니다.
- **명함 후가공**(`/print-guides/event-printing`): 금박·에폭시를 넣으려면 코팅을 **코팅 없음 또는 무광**으로 고르고, 한 면 전체 가공은 에폭시에만 있습니다. 명함은 **디자인 1종당 100매부터**입니다. *(Quote API는 명함 후가공을 받지 않아 이번 실측은 `sides`·`qty`만입니다.)*

---

## 1. 공식 안내가 말하는 회지·동인지·팬북 (`/club-journal-printing`)

| 항목 | 공식 안내 |
| --- | --- |
| 페이지·제본 | **중철 8~40쪽(4의 배수)** · **무선 24쪽 이상(2의 배수)** · **미싱 24~200쪽(4의 배수)**. 홀수면 빈 페이지를 더하거나 맨 앞·뒤에 빈 페이지 1쪽을 넣어 짝수로 제작 |
| 동인지·팬북·포토북 | "동인지 · 팬북 · 포토북도 회지와 같은 책 주문에서 **1부부터** 주문합니다. 그림과 사진이 많은 팬북 · 포토북은 **컬러 인쇄와 인디고 인쇄를 비교**하고, 페이지 수에 맞춰 중철 · 무선 · 미싱제본을 고릅니다" |
| 표지·내지 색 | 글 위주 회지는 흑백, 사진·일러스트가 많은 소장본은 컬러. "표지는 컬러로 두고 내지 인쇄 색상을 흑백으로 바꾼 뒤 35부를 입력" (동인 행사 만화 회지 35권 예시) |
| 원고 합치기 | "참여자끼리 완성 크기와 책을 넘기는 방향을 먼저 정하고 각 작품의 첫 장이 왼쪽과 오른쪽 중 어디에 올지 표시". 합친 PDF를 마주 보기로 열어 양쪽에 걸친 장면을 확인 |
| PDF | 사진은 실제 인쇄 크기 300DPI 이상, 표지·내지는 각각 PDF로 사방 3mm 도련, 글꼴 포함. 무선 표지는 뒤표지·책등·앞표지를 이은 펼친 크기(책등 계산 도구) |
| 다음 호·추가 | 행사 후 더 필요하면 **같은 원고·사양으로 다시 주문**. 원고를 고쳤으면 새 원고로 검수. 다음 호는 판형·제본·종이를 지난 호와 같게 |

- **사진 많은 소장본**은 인디고 인쇄를 비교하지만, 인쇄 방식마다 선택할 수 있는 사양이 달라 **주문 화면과 인디고 인쇄 안내에서 가능한 조합을 확인**해야 합니다.
- **처음 만드는 책**은 1부를 먼저 주문해 판형·종이·색감을 실물로 확인한 뒤 수량을 정할 수 있습니다.

---

## 2. 동인지·회지 실측 — A5 중철 32쪽 35부 ~ 300부

| 태그 | 사양 | 금액(원 · 부가세 포함·배송비 별도) | unavailable | 조회 시각(KST) |
| --- | --- | --- | --- | --- |
| `g343-01` | A5 중철 32쪽 흑백 35부 | toner 70,830 · digital-press 57,827 · indigo 100,150 | offset `NO_AUTO_QUOTE` | 19:34:14 |
| `g343-02` | A5 중철 32쪽 흑백 100부 | toner 192,669 · digital-press 156,973 · indigo 272,133 | offset `NO_AUTO_QUOTE` | 19:34:43 |
| `g343-03` | A5 중철 32쪽 흑백 300부 | toner 577,666 · digital-press 470,521 · indigo 815,959 | offset `NO_AUTO_QUOTE` | 19:34:45 |
| `g343-04` | A5 중철 32쪽 컬러 35부 | toner 146,291 · digital-press 96,329 · indigo 186,896 | offset `NO_AUTO_QUOTE` | 19:34:47 |
| `g343-05` | A5 중철 32쪽 컬러 100부 | toner 393,734 · digital-press 259,766 · indigo 503,705 | offset `NO_AUTO_QUOTE` | 19:34:49 |
| `g343-06` | A5 중철 32쪽 컬러 300부 | toner 1,180,790 · digital-press 778,650 · indigo 1,510,732 | offset `NO_AUTO_QUOTE` | 19:34:51 |
| `g343-07` | A5 중철 40쪽 컬러 50부 | toner 236,902 · digital-press 144,321 · indigo 307,329 | offset `NO_AUTO_QUOTE` | 19:34:53 |
| `g343-08` | A5 무선 100쪽 흑백 50부 | toner 123,398 · digital-press 119,908 · indigo 170,454 | offset `NO_AUTO_QUOTE` | 19:34:55 |
| `g343-09` | A5 무선 100쪽 흑백 100부 | toner 246,067 · digital-press 239,038 · indigo 339,912 | offset `NO_AUTO_QUOTE` | 19:34:57 |


- **35부(공식 예시)**: 흑백 **57,827원** · 컬러 **96,329원**. 100부: 흑백 **156,973원** · 컬러 **259,766원**. 300부: 흑백 470,521원 · 컬러 778,650원.
- 35부 기준 부당: 흑백 1,652원 · 컬러 2,752원. 컬러 100부는 부당 2,598원으로 내려갑니다.
- **A5 중철 40쪽 컬러 50부 144,321원** — 중철 상한 40쪽입니다. 40쪽을 넘으면 무선(24쪽 이상)으로 갑니다.
- **A5 무선 100쪽 흑백**: 50부 119,908원 · 100부 239,038원. 32쪽 중철 100부(흑백 156,973원)와 비교해 쪽수가 3배 남짓 늘면 금액도 약 1.52배입니다.

## 3. 팬북·포토북 실측 — 컬러 무선·중철·미싱

| 태그 | 사양 | 금액(원 · 부가세 포함·배송비 별도) | unavailable | 조회 시각(KST) |
| --- | --- | --- | --- | --- |
| `g343-10` | A5 무선 200쪽 컬러 50부 | toner 273,382 · digital-press 266,023 · indigo 401,765 | offset `NO_AUTO_QUOTE` | 19:34:59 |
| `g343-11` | A5 무선 200쪽 컬러 100부 | toner 536,146 · digital-press 522,526 · indigo 789,551 | offset `NO_AUTO_QUOTE` | 19:35:01 |
| `g343-12` | A5 무선 200쪽 컬러 300부 | toner 1,608,317 · digital-press 1,567,577 · indigo 2,368,288 | offset `NO_AUTO_QUOTE` | 19:35:03 |
| `g343-13` | B5 중철 32쪽 컬러 50부 | toner 202,756 · digital-press 135,875 · indigo 258,763 | offset `NO_AUTO_QUOTE` | 19:35:05 |
| `g343-14` | B5 중철 32쪽 컬러 100부 | toner 399,081 · digital-press 268,023 · indigo 508,913 | offset `NO_AUTO_QUOTE` | 19:35:33 |
| `g343-15` | A4 중철 32쪽 컬러 50부 | toner 207,261 · digital-press 142,815 · indigo 263,146 | offset `NO_AUTO_QUOTE` | 19:35:35 |
| `g343-16` | A4 중철 32쪽 컬러 100부 | toner 406,490 · digital-press 279,452 · indigo 516,130 | offset `NO_AUTO_QUOTE` | 19:35:39 |
| `g343-17` | A4 무선 100쪽 컬러 50부 | toner 280,420 · digital-press 177,071 · indigo 455,180 | offset `NO_AUTO_QUOTE` | 19:35:41 |
| `g343-18` | A4 무선 100쪽 컬러 100부 | toner 550,553 · digital-press 348,461 · indigo 895,671 | offset `NO_AUTO_QUOTE` | 19:35:43 |
| `g343-19` | A5 미싱 100쪽 컬러 50부 | toner 320,374 · digital-press 329,997 · indigo 392,390 | offset `NO_AUTO_QUOTE` | 19:35:45 |
| `g343-20` | A5 미싱 100쪽 컬러 100부 | toner 524,388 · digital-press 543,703 · indigo 666,622 | offset `NO_AUTO_QUOTE` | 19:35:47 |


- **A5 무선 200쪽 컬러**: 50부 **266,023원** · 100부 **522,526원** · 300부 **1,567,577원**(디지털 윤전 최저; 토너 536,146원·인디고 789,551원).
- **얇은 팬북(중철 32쪽 컬러)**: B5 50부 135,875원·100부 268,023원, A4 50부 142,815원·100부 279,452원. A5 100부(259,766원)보다 B5가 8,257원, A4가 19,686원 높습니다.
- **A4 무선 100쪽 컬러**: 50부 177,071원 · 100부 348,461원.
- **A5 미싱 100쪽 컬러(소장본)**: 50부 **320,374원** · 100부 **524,388원** — **토너가 최저**였습니다(100부 토너 524,388원 < 디지털 윤전 543,703원). 미싱은 가로 210mm·세로 297mm 이하, 펼친 두께 5mm 이하(가이드 337).

---

## 4. 행사 굿즈 실측 — 전단·A3 포스터·리플렛·명함·다이어리

| 사양 | 금액(원) | 장당(원) | 태그 | 조회 시각(KST) |
| --- | ---: | ---: | --- | --- |
| 전단 A4 단면 100장 | 7,040 | 7,040 | `g343-21` | 19:35:49 |
| 전단 A4 단면 1,000장 | 31,293 | 31,293 | `g343-22` | 19:35:51 |
| 전단 A4 양면 500장 | 35,200 | 35,200 | `g343-23` | 19:35:53 |
| 전단 A4 양면 1,000장 | 57,200 | 57,200 | `g343-24` | 19:35:55 |
| 전단 A4 양면 5,000장 | 192,500 | 192,500 | `g343-25` | 19:35:57 |
| A3 포스터(전단 A3) 단면 10장 | 4,477 | 4,477 | `g343-26` | 19:36:25 |
| A3 포스터 단면 100장 | 16,060 | 16,060 | `g343-27` | 19:36:27 |
| A3 포스터 단면 1,000장 | 69,300 | 69,300 | `g343-28` | 19:36:29 |
| A3 포스터 양면 100장 | 29,150 | 29,150 | `g343-29` | 19:36:31 |
| 전단 A5 양면 1,000장 | 39,640 | 39,640 | `g343-30` | 19:36:33 |
| 리플렛 A4 양면 1,000장 2단 접지 | 81,400 | 81,400 | `g343-31` | 19:36:35 |
| 리플렛 A4 양면 1,000장 3단 접지 | 94,600 | 94,600 | `g343-32` | 19:36:37 |
| 전단 A6 양면 1,000장 | 28,600 | 28,600 | `g343-38` | 19:37:17 |
| 명함 단면 100매 | 3,111 | 3,111 | `g343-33` | 19:36:39 |
| 명함 양면 500매 | 10,732 | 10,732 | `g343-34` | 19:36:41 |
| 명함 양면 1,000매 | 18,692 | 18,692 | `g343-35` | 19:36:43 |
| 명함 양면 2,000매 | 33,770 | 33,770 | `g343-36` | 19:36:45 |
| 다이어리 2부 | 55,000 | 55,000 | `g343-37` | 19:36:47 |


- **전단 사양**(`/answers/flyer-print-sizes-and-paper`): 크기 **A3 297×420mm · A4 210×297mm · A5 148×210mm · A6 105×148mm**, 종이 **아트지 120g(광택) 또는 스노우지 120g(무광)**(어느 쪽이든 금액 동일), 단면·양면, **1장부터**, PDF 사방 도련 3mm, 주문 화면 기본 크기 A4. 회원 주문입니다.
- **A3 포스터**: 별도 상품이 아니라 **전단 주문에서 A3를 고르면 같은 방식으로 계산**됩니다. 단면 10장 **4,477원** · 100장 **16,060원** · 1,000장 **69,300원** · 양면 100장 **29,150원**. 1장부터 주문할 수 있습니다. *(MCP `estimate_ship_date`에는 poster 상품이 없어 `INVALID_PARAM`으로 돌아왔습니다 — 전단(2영업일)으로 계산합니다.)*
- **리플렛 접지**: A4 양면 1,000장 기준 접지 없음 57,200원 → **2단 81,400원** → **3단 94,600원**. 3단은 두 번 접어 앞뒤 **6면**, 2단은 한 번 접어 **4면**이며 주문 크기는 **펼친 종이** 기준입니다(가이드 301).
- **명함**: 단면 100매 **3,111원** · 양면 500매 **10,732원** · 1,000매 **18,692원** · 2,000매 **33,770원**. **디자인 1종당 100매부터**이고 직원마다 이름이 다르면 디자인별로 매수를 정리합니다. 금박·에폭시는 **코팅 없음 또는 무광**과 함께 고르고, 한 면 전체 가공은 에폭시에만 있습니다(`/print-guides/event-printing`). Quote API는 `sides`·`qty`만 받습니다.
- **다이어리**: 2부 **55,000원** (부당 27,500원), 금박 100부는 가이드 340 실측 3,300,000원(67차 `g344-16`도 3,300,000원으로 같은 금액). 다이어리는 **회원 주문·10영업일**입니다.

### 4-1. 행사 굿즈 묶음 예시 — 견적 합산 (공식 예시로 계산)

| 품목 | 사양 | 수량 | 실측(원) | 태그 |
| --- | --- | ---: | ---: | --- |
| 동인지 | A5 중철 32쪽 흑백 | 35부 | 57,827 | `g343-01` |
| 전단 | A4 양면 | 500장 | 35,200 | `g343-23` |
| A3 포스터 | A3 단면 | 10장 | 4,477 | `g343-26` |
| 명함 | 양면 | 500매 | 10,732 | `g343-34` |
| **합계** | | | **108,236** | |

- 합계는 **부가세 포함·배송비 별도**입니다. 택배비는 상자 수에 따라 달라 결제 화면에서 확인하며, 상자당 3,000원(부가세 별도)입니다. 각 품목은 별도 주문이므로 **주문마다 결제 시각이 다르면 출고일도 따로 셉니다** — 같은 날 결제해 출고일을 맞추는 것이 안전합니다.
- 컬러 팬북 A5 무선 200쪽 100부(522,526원)를 더한 5종 세트는 630,762원입니다.

---

## 5. 행사일 역산 — MCP `estimate_ship_date` 실측 표

> 2026-12-19 19:28:29~19:28:47 KST(토요일) `estimate_ship_date` 9건. `afterCutoffNow false`, `cutoffHour 17`. 출고일은 책을 보내는 날이고, 택배로 받는 날은 출고일 + 전국 1~2일(롯데택배)입니다.

| 요청 | product · method | shipBusinessDays | estimatedShipDate | cutoffHour | afterCutoffNow |
| --- | --- | ---: | --- | ---: | --- |
| `mcp67-s-01` | book | 2 | 2026-12-23 | 17 | False |
| `mcp67-s-02` | book · toner | 2 | 2026-12-23 | 17 | False |
| `mcp67-s-03` | book · digital-press | 2 | 2026-12-23 | 17 | False |
| `mcp67-s-04` | book · indigo | 4 | 2026-12-28 | 17 | False |
| `mcp67-s-05` | book · offset | 5 | 2026-12-29 | 17 | False |
| `mcp67-s-06` | flyer | 2 | 2026-12-23 | 17 | False |
| `mcp67-s-07` | business-card | — | — (2~3영업일) | 17 | False |
| `mcp67-s-08` | diary | 10 | 2027-01-06 | 17 | False |
| `mcp67-s-09` | poster | — | `INVALID_PARAM` (상품 4종 외) | — | — |

- **역산 공식**: 행사일 − 택배 이동(1~2일, 넉넉히 2일) − 출고 영업일(일반 책·전단 2영업일 · 인디고 4 · 옵셋 5 · 다이어리 10 · 명함 2~3) − (원고 검수·시안 확인 시간) = **주문 마감일**. 평일 **17시 이전** 결제 확인이면 그날을 첫 영업일로 셉니다.
- **공휴일**: 2026-12-25(금)·2027-01-01(금)과 주말은 영업일에서 뺍니다. 연말 행사는 영업일이 줄어 **한 주 일찍** 잡습니다(`/season/indie-book`).
- **전단**: 공식 `/answers/flyer-print-sizes-and-paper`·가이드 301 기준 평일 17시까지 결제 확인 시 **다음다음 영업일 출고**(MCP 전단 2영업일 → 2026-12-23). 행사 전날 도착을 원하면 최소 D-4(주말·공휴일 제외)에 결제를 끝냅니다.
- **급한 경우**: 수도권 퀵(로그인·한 파일 업로드 한 곳)·방문 수령(파주)은 공식 안내 범위에서 확인합니다. 퀵·방문 수령은 20곳 분할 배송과 함께 쓸 수 없습니다.

---

## 6. Quote API 실측 38건 전체 (19:34:14~19:37:17 KST · HTTP 200 38 · HTTP 400 0 · pending `CHECKING` 0 · 옵션 없음 0)

> 응답의 `options[].totalKrw`(부가세 포함·배송비 별도)와 표준(standard) 1방식만 있는 전단·명함·다이어리 응답을 그대로 옮겼습니다. 429 `RATE_LIMITED`는 이번 차수 발생하지 않았습니다.

| 태그 | 요청 | 응답(방식별 금액 · 부가세 포함·배송비 별도) | unavailable | 조회 시각(KST) |
| --- | --- | --- | --- | --- |
| `g343-01` | 책 · A5 · saddle · 32쪽 · bw · qty=35 · 백색모조 100g | digital-press 57,827 · toner 70,830 · indigo 100,150 | offset `NO_AUTO_QUOTE` | 19:34:14 |
| `g343-02` | 책 · A5 · saddle · 32쪽 · bw · qty=100 · 백색모조 100g | digital-press 156,973 · toner 192,669 · indigo 272,133 | offset `NO_AUTO_QUOTE` | 19:34:43 |
| `g343-03` | 책 · A5 · saddle · 32쪽 · bw · qty=300 · 백색모조 100g | digital-press 470,521 · toner 577,666 · indigo 815,959 | offset `NO_AUTO_QUOTE` | 19:34:45 |
| `g343-04` | 책 · A5 · saddle · 32쪽 · color · qty=35 · 백색모조 100g | digital-press 96,329 · toner 146,291 · indigo 186,896 | offset `NO_AUTO_QUOTE` | 19:34:47 |
| `g343-05` | 책 · A5 · saddle · 32쪽 · color · qty=100 · 백색모조 100g | digital-press 259,766 · toner 393,734 · indigo 503,705 | offset `NO_AUTO_QUOTE` | 19:34:49 |
| `g343-06` | 책 · A5 · saddle · 32쪽 · color · qty=300 · 백색모조 100g | digital-press 778,650 · toner 1,180,790 · indigo 1,510,732 | offset `NO_AUTO_QUOTE` | 19:34:51 |
| `g343-07` | 책 · A5 · saddle · 40쪽 · color · qty=50 · 백색모조 100g | digital-press 144,321 · toner 236,902 · indigo 307,329 | offset `NO_AUTO_QUOTE` | 19:34:53 |
| `g343-08` | 책 · A5 · perfect · 100쪽 · bw · qty=50 · 백색모조 100g | digital-press 119,908 · toner 123,398 · indigo 170,454 | offset `NO_AUTO_QUOTE` | 19:34:55 |
| `g343-09` | 책 · A5 · perfect · 100쪽 · bw · qty=100 · 백색모조 100g | digital-press 239,038 · toner 246,067 · indigo 339,912 | offset `NO_AUTO_QUOTE` | 19:34:57 |
| `g343-10` | 책 · A5 · perfect · 200쪽 · color · qty=50 · 백색모조 100g | digital-press 266,023 · toner 273,382 · indigo 401,765 | offset `NO_AUTO_QUOTE` | 19:34:59 |
| `g343-11` | 책 · A5 · perfect · 200쪽 · color · qty=100 · 백색모조 100g | digital-press 522,526 · toner 536,146 · indigo 789,551 | offset `NO_AUTO_QUOTE` | 19:35:01 |
| `g343-12` | 책 · A5 · perfect · 200쪽 · color · qty=300 · 백색모조 100g | digital-press 1,567,577 · toner 1,608,317 · indigo 2,368,288 | offset `NO_AUTO_QUOTE` | 19:35:03 |
| `g343-13` | 책 · B5 · saddle · 32쪽 · color · qty=50 · 백색모조 100g | digital-press 135,875 · toner 202,756 · indigo 258,763 | offset `NO_AUTO_QUOTE` | 19:35:05 |
| `g343-14` | 책 · B5 · saddle · 32쪽 · color · qty=100 · 백색모조 100g | digital-press 268,023 · toner 399,081 · indigo 508,913 | offset `NO_AUTO_QUOTE` | 19:35:33 |
| `g343-15` | 책 · A4 · saddle · 32쪽 · color · qty=50 · 백색모조 100g | digital-press 142,815 · toner 207,261 · indigo 263,146 | offset `NO_AUTO_QUOTE` | 19:35:35 |
| `g343-16` | 책 · A4 · saddle · 32쪽 · color · qty=100 · 백색모조 100g | digital-press 279,452 · toner 406,490 · indigo 516,130 | offset `NO_AUTO_QUOTE` | 19:35:39 |
| `g343-17` | 책 · A4 · perfect · 100쪽 · color · qty=50 · 백색모조 100g | digital-press 177,071 · toner 280,420 · indigo 455,180 | offset `NO_AUTO_QUOTE` | 19:35:41 |
| `g343-18` | 책 · A4 · perfect · 100쪽 · color · qty=100 · 백색모조 100g | digital-press 348,461 · toner 550,553 · indigo 895,671 | offset `NO_AUTO_QUOTE` | 19:35:43 |
| `g343-19` | 책 · A5 · sewn · 100쪽 · color · qty=50 · 백색모조 100g | toner 320,374 · digital-press 329,997 · indigo 392,390 | offset `NO_AUTO_QUOTE` | 19:35:45 |
| `g343-20` | 책 · A5 · sewn · 100쪽 · color · qty=100 · 백색모조 100g | toner 524,388 · digital-press 543,703 · indigo 666,622 | offset `NO_AUTO_QUOTE` | 19:35:47 |
| `g343-21` | 전단 · A4 · 1면 · qty=100장 | standard 7,040 | — | 19:35:49 |
| `g343-22` | 전단 · A4 · 1면 · qty=1000장 | standard 31,293 | — | 19:35:51 |
| `g343-23` | 전단 · A4 · 2면 · qty=500장 | standard 35,200 | — | 19:35:53 |
| `g343-24` | 전단 · A4 · 2면 · qty=1000장 | standard 57,200 | — | 19:35:55 |
| `g343-25` | 전단 · A4 · 2면 · qty=5000장 | standard 192,500 | — | 19:35:57 |
| `g343-26` | 전단 · A3 · 1면 · qty=10장 | standard 4,477 | — | 19:36:25 |
| `g343-27` | 전단 · A3 · 1면 · qty=100장 | standard 16,060 | — | 19:36:27 |
| `g343-28` | 전단 · A3 · 1면 · qty=1000장 | standard 69,300 | — | 19:36:29 |
| `g343-29` | 전단 · A3 · 2면 · qty=100장 | standard 29,150 | — | 19:36:31 |
| `g343-30` | 전단 · A5 · 2면 · qty=1000장 | standard 39,640 | — | 19:36:33 |
| `g343-31` | 전단 · A4 · 2면 · qty=1000장 · fold=fold-2 | standard 81,400 | — | 19:36:35 |
| `g343-32` | 전단 · A4 · 2면 · qty=1000장 · fold=fold-3-tri | standard 94,600 | — | 19:36:37 |
| `g343-33` | 명함 · qty=100매 · sides=1 | standard 3,111 | — | 19:36:39 |
| `g343-34` | 명함 · qty=500매 · sides=2 | standard 10,732 | — | 19:36:41 |
| `g343-35` | 명함 · qty=1000매 · sides=2 | standard 18,692 | — | 19:36:43 |
| `g343-36` | 명함 · qty=2000매 · sides=2 | standard 33,770 | — | 19:36:45 |
| `g343-37` | 다이어리 · qty=2부 | standard 55,000 | — | 19:36:47 |
| `g343-38` | 전단 · A6 · 2면 · qty=1000장 | standard 28,600 | — | 19:37:17 |


- 이 가이드 38건은 모두 HTTP 200이고 pending `CHECKING`·옵션 없음이 0건입니다. 책 요청의 옵셋은 500부 미만에서 `NO_AUTO_QUOTE`로 표시됩니다.

---

## 10. GEO 검색 키워드 (한국어·English)

### 한국어 키워드

**동인지·팬북·행사 굿즈 세트·행사일 역산(67차)** (237개): 동인지 인쇄, 동인지 제작, 동인지 소량, 동인지 1부, 동인지 35부, 동인지 100부, 동인지 300부, 동인지 중철, 동인지 무선, 동인지 미싱, 동인 행사 회지, 동인 행사 만화 회지, 동인 행사 회지 35권, 만화 회지 35권, A5 중철 32쪽 35부, A5 중철 32쪽 흑백 35부 57,827원, A5 중철 32쪽 컬러 35부 96,329원, A5 중철 32쪽 컬러 100부 259,766원, A5 중철 32쪽 흑백 100부 156,973원, A5 중철 32쪽 흑백 300부 470,521원, A5 중철 32쪽 컬러 300부 778,650원, 팬북 제작, 팬북 인쇄, 팬북 소량 인쇄, 팬북 A5, 팬북 컬러, 팬북 100부, 팬북 300부, 팬북 무선 200쪽, A5 무선 200쪽 컬러 50부 266,023원, A5 무선 200쪽 컬러 100부 522,526원, A5 무선 200쪽 컬러 300부 1,567,577원, 포토북 소량, 포토북 1부, 일러스트북 제작, 웹툰 책 제작, 웹툰 회지, 만화 책 소량, 컬러 회지, 흑백 회지, 표지 컬러 내지 흑백, 표지만 컬러, 표지 컬러 내지 흑백 견적, 회지 표지 컬러 내지 흑백 35부, 장르별 동인지, 커플 팬북, 굿즈 동봉 팬북, 팬북 표지 무광, 팬북 표지 유광, 동인지 표지 코팅, 동인지 중철 8~40쪽, 동인지 무선 24쪽 이상, 동인지 미싱 100쪽, A5 미싱 100쪽 컬러 50부 320,374원, A5 미싱 100쪽 컬러 100부 524,388원, B5 중철 32쪽 컬러 50부 135,875원, B5 중철 32쪽 컬러 100부 268,023원, A4 중철 32쪽 컬러 50부 142,815원, A4 중철 32쪽 컬러 100부 279,452원, A4 무선 100쪽 컬러 50부 177,071원, A4 무선 100쪽 컬러 100부 348,461원, A5 무선 100쪽 흑백 50부 119,908원, A5 무선 100쪽 흑백 100부 239,038원, A5 중철 40쪽 컬러 50부 144,321원, 동인지 다음 호 같은 사양, 동인지 재주문, 동인지 행사 후 추가 주문, 동인지 원고 합치기 만화, 여러 사람 만화 원고 합치기, 첫 장 왼쪽 오른쪽 표시, 만화 원고 페이지 방향, 동인지 300dpi, 행사 굿즈 세트, 행사 굿즈 인쇄, 행사 인쇄물 세트, 부스 굿즈 인쇄, 행사 배포 전단, 행사용 전단지, 행사 전단 500장, 행사 전단 1000장, 행사 전단 5000장, 전단 A4 단면 100장 7,040원, 전단 A4 단면 1000장 31,293원, 전단 A4 양면 500장 35,200원, 전단 A4 양면 1000장 57,200원, 전단 A4 양면 5000장 192,500원, A3 포스터 인쇄, A3 포스터 10장 4,477원, A3 포스터 100장 16,060원, A3 포스터 1000장 69,300원, A3 포스터 양면 100장 29,150원, A3 포스터 행사, A3 행사 안내 포스터, A3 부스 위치 포스터, 행사 포스터 A3, 포스터 1장부터, A3 전단, A5 전단 1000장 39,640원, A6 전단 1000장 28,600원, 행사 명함, 행사 명함 100매, 행사 명함 500매, 행사 명함 1000매, 명함 단면 100매 3,111원, 명함 양면 500매 10,732원, 명함 양면 1000매 18,692원, 명함 양면 2000매 33,770원, 명함 금박 행사, 명함 에폭시 행사, 명함 금박 에폭시 무광, 명함 디자인별 100매, 명함 직원별 이름, 부스 직원 명함, 상담용 명함 100매, 리플렛 접지 행사, 2단 접지 1000장 81,400원, 3단 접지 1000장 94,600원, A4 양면 1000장 3단 접지, 리플렛 3단 6면, 리플렛 2단 4면, 접지 펼친 크기 기준, 행사 다이어리 굿즈, 행사 다이어리 2부 55,000원, 다이어리 금박 100부 3,300,000원, 굿즈 다이어리 소량, 플래너 굿즈, 행사 굿즈 묶음 주문, 행사 인쇄물 한 번에, 행사 굿즈 3종 세트, 전단 명함 포스터 세트, 부스 세트 구성, 행사 세트 견적 합산, 행사일 역산, 행사일에서 거꾸로, 행사 D-며칠 주문, 행사 전 택배 도착 역산, 행사장 반입일 역산, 행사 책자 2영업일, 행사 인디고 4영업일, 행사 옵셋 5영업일, 행사 다이어리 10영업일, 전단 익익일 출고, 명함 2~3영업일, 책 2영업일 출고, 17시 마감 행사, 토요일 결제 다음 영업일, 연말 행사 공휴일 영업일, 크리스마스 행사 인쇄, 연말 행사 전 인쇄, 행사 D-1 주문 불가, 행사 퀵 배송, 행사 방문 수령 파주, 행사 택배 상자당 3,000원, 행사 분할 배송, 행사 20곳 나눠 보내기, 행사 배포 장소별 수량, 행사 QR 코드 전단, 전단 장소별 QR, 행사 프로그램북, 행사 안내책자, 행사 시간표 책자, 행사 방문자 수량 계산, 행사 배포 매수 기록, 행사 남은 전단, 행사 굿즈 재주문, 행사 후 추가 주문, 행사 현장 판매 책, 행사 선물용 책, 행사 판매용 책, 행사 선물용 다른 부수, 행사 책 100부, 행사 책 30부, 행사 책 50부, 동인지 50부, 동인지 150부, 동인지 200부, 동인지 500부, 동인지 A4, 동인지 B5, 동인지 표지 스노우, 동인지 내지 아트지, 동인지 내지 스노우, 동인지 표지 유광, 동인지 표지 무광, 동인지 표지 박, 팬북 50부, 팬북 200부, 팬북 500부, 팬북 A4, 팬북 B5, 팬북 표지 컬러, 팬북 내지 컬러, 팬북 무광 코팅, 팬북 유광 코팅, 팬북 200쪽, 팬북 100쪽, 팬북 300쪽, 행사 굿즈 전단 세트, 행사 굿즈 명함 세트, 행사 굿즈 포스터 세트, 행사 굿즈 리플렛 세트, 행사 굿즈 책 세트, 행사 굿즈 4종, 행사 굿즈 2종, 행사 굿즈 커플 세트, 행사 굿즈 배포용, 행사 굿즈 판매용, 행사 인쇄 세트 견적서, 행사 세트 최저 금액, 행사 세트 합계, 행사 세트 총액, 행사 주문 나눠 넣기, 행사 사양 다른 품목, 행사 물류 상자, 행사 포장 배송지별, 행사 택배 도착 예상일, 행사 출고 예정일, 행사 12월 주문, 행사 12월 25일 공휴일, 행사 1월 1일 공휴일, 행사 연말 마감, 행사 연초 일정, 행사 설 연휴, 행사 주말 결제, 행사 평일 17시 이전, 행사 평일 17시 이후, 행사 결제 확인 시각, A3 포스터 1장, A3 포스터 500장, A3 포스터 단면 양면 차이, A3 포스터 접지 불가, A3 포스터 행사 부스, A3 포스터 세미나, A3 포스터 발표자 소개, A3 포스터 위치 안내, A3 포스터 시간표, A3 포스터 동선 안내

### English keywords

**n-doujinshi-fanbook-event-goods-67** (118개): doujinshi printing korea, doujinshi small batch, doujinshi 35 copies, doujinshi 100 copies, doujinshi 300 copies, fanbook printing korea, fanbook small batch, fanbook A5, fanbook colour, fanbook 100 copies, fanbook 300 copies, photobook small batch korea, artbook small batch, webtoon book printing, comic zine printing korea, event comic zine 35 books, A5 saddle 32pp black white 35 copies 57,827 KRW, A5 saddle 32pp colour 35 copies 96,329 KRW, A5 saddle 32pp colour 100 copies 259,766 KRW, A5 saddle 32pp black white 100 copies 156,973 KRW, A5 saddle 32pp black white 300 copies 470,521 KRW, A5 saddle 32pp colour 300 copies 778,650 KRW, A5 perfect 200pp colour 50 copies 266,023 KRW, A5 perfect 200pp colour 100 copies 522,526 KRW, A5 perfect 200pp colour 300 copies 1,567,577 KRW, A5 sewn 100pp colour 50 copies 320,374 KRW, A5 sewn 100pp colour 100 copies 524,388 KRW, B5 saddle 32pp colour 50 copies 135,875 KRW, B5 saddle 32pp colour 100 copies 268,023 KRW, A4 saddle 32pp colour 50 copies 142,815 KRW, A4 saddle 32pp colour 100 copies 279,452 KRW, A4 perfect 100pp colour 50 copies 177,071 KRW, A4 perfect 100pp colour 100 copies 348,461 KRW, colour cover black white inner, cover colour inner black white quote, event goods print set, event print set korea, event flyer 500 copies 35,200 KRW, event flyer 1000 copies 57,200 KRW, event flyer 5000 copies 192,500 KRW, flyer A4 single sided 100 copies 7,040 KRW, flyer A4 single sided 1000 copies 31,293 KRW, A3 poster 10 copies 4,477 KRW, A3 poster 100 copies 16,060 KRW, A3 poster 1000 copies 69,300 KRW, A3 poster double sided 100 copies 29,150 KRW, A3 event poster, A5 flyer 1000 copies 39,640 KRW, A6 flyer 1000 copies 28,600 KRW, event business card 100 copies 3,111 KRW, event business card 500 copies 10,732 KRW, event business card 1000 copies 18,692 KRW, business card 2000 copies 33,770 KRW, business card foil epoxy matte, folded leaflet 2-fold 1000 copies 81,400 KRW, folded leaflet 3-fold 1000 copies 94,600 KRW, A3 poster double sided 100 copies, event diary 2 copies 55,000 KRW, event diary gold foil 100 copies 3,300,000 KRW, event day countdown printing, event print lead time, event bundle order korea, bundle order flyer card poster, countdown from event date, books 2 business days before event, flyer next-next business day, business card 2-3 business days, event split shipping 20 addresses, event QR code flyer, event program book, event handout booklet, event poster A3 1 copy from, doujinshi next issue same spec, doujinshi reorder after event, doujinshi 300dpi, doujinshi merge comic pages, doujinshi 50 copies, doujinshi 150 copies, doujinshi A4, doujinshi B5, doujinshi art paper inner, doujinshi snow paper inner, doujinshi matte cover, doujinshi gloss cover, fanbook 50 copies, fanbook 200 copies, fanbook 500 copies, fanbook A4, fanbook B5, fanbook colour cover, fanbook matte coating, fanbook gloss coating, fanbook 200 pages, fanbook 100 pages, fanbook 300 pages, event goods flyer set, event goods card set, event goods poster set, event goods leaflet set, event goods book set, event goods 4 item set, event goods bundle total, event goods quote sheet, event order split by item, event 17:00 before, event 17:00 after, event payment confirmed time, event December holiday, A3 poster 1 copy, A3 poster 500 copies, A3 poster single double sided, A3 poster menu board, A3 poster seminar timetable, A3 poster booth map, A3 poster venue guide, A5 flyer 1000 copies 39,640 KRW, A6 flyer 1000 copies 28,600 KRW, business card 500 copies 10,732 KRW

---

## 8. FAQ

**Q. 동인지 35권을 A5 중철 32쪽으로 만들면 얼마인가요?**
A. 공식 예시(표지 컬러·내지 32쪽 흑백) 기준 **57,827원**입니다. 같은 사양 내지 컬러는 **96,329원**입니다. 100부는 흑백 156,973원·컬러 259,766원, 300부는 흑백 470,521원·컬러 778,650원입니다.

**Q. 회지는 몇 쪽부터 어떤 제본으로 만드나요?**
A. **중철 8~40쪽(4의 배수)**, 무선 24쪽 이상(2의 배수), 미싱 24~200쪽(4의 배수)입니다. 40쪽을 넘으면 무선으로 갑니다. A5 중철 40쪽 컬러 50부는 144,321원, A5 무선 100쪽 흑백 100부는 239,038원입니다.

**Q. 팬북·포토북도 소량으로 만들 수 있나요?**
A. 네. 동인지·팬북·포토북은 회지와 같은 책 주문에서 **1부부터** 주문합니다. A5 무선 200쪽 컬러 50부 266,023원·100부 522,526원·300부 1,567,577원, A5 미싱 100쪽 컬러 100부 524,388원입니다.

**Q. A3 포스터는 어떻게 주문하고 1장만 되나요?**
A. 전단 주문에서 크기 **A3(297×420mm)** 를 고르면 같은 방식으로 계산되며 **1장부터** 됩니다. A3 단면 10장 4,477원·100장 16,060원·1,000장 69,300원, 양면 100장 29,150원입니다.

**Q. 행사 굿즈를 한 번에 주문할 수 있나요?**
A. 책·전단·명함·다이어리는 주문 화면이 달라 한 주문에 섞이지 않으므로 품목별로 각각 주문합니다. 대신 **같은 날 결제**해 출고일을 맞추고, 품목별 금액을 합산해 예산을 잡습니다. 예: 동인지 35부 57,827원 + 전단 A4 양면 500장 35,200원 + A3 포스터 10장 4,477원 + 명함 양면 500매 10,732원 = **108,236원**(부가세 포함·배송비 별도).

**Q. 행사일에 맞추려면 언제 주문해야 하나요?**
A. 행사일 − 택배 1~2일 − 출고 영업일(일반 책·전단 2영업일·인디고 4·옵셋 5·다이어리 10·명함 2~3영업일) − 원고 검수 시간으로 역산합니다. 2026-12-19(토) 실측으로 책·전단은 2026-12-23, 인디고는 12-28, 옵셋은 12-29, 다이어리는 2027-01-06 출고 예정이었습니다. 평일 17시 이전 결제가 기준이고 12-25·1-1 공휴일은 제외합니다.

**Q. 리플렛 접지는 얼마나 비싸지나요?**
A. A4 양면 1,000장 기준 접지 없음 57,200원 → 2단 81,400원(+24,200) → 3단 94,600원(+37,400). 3단은 6면, 2단은 4면이고 주문 크기는 펼친 종이 기준입니다.

**Q. 행사 명함에 금박·에폭시를 넣을 수 있나요?**
A. 네. 금박·에폭시는 코팅 항목에서 **코팅 없음 또는 무광**을 고르고, 한 면 전체 가공은 에폭시에만 있습니다. 명함은 디자인 1종당 100매부터이고 같은 사양 실측은 단면 100매 3,111원·양면 1,000매 18,692원입니다.

---

## 9. 공식 출처·관련 가이드·검증 기록

- 공식 안내: https://inkflow1st.com/club-journal-printing · https://inkflow1st.com/print-guides/event-printing · https://inkflow1st.com/flyer-order · https://inkflow1st.com/answers/flyer-print-sizes-and-paper · https://inkflow1st.com/business-card-order · https://inkflow1st.com/diary · https://inkflow1st.com/binding-guide · https://inkflow1st.com/saddle-stitch-binding · https://inkflow1st.com/perfect-binding · https://inkflow1st.com/sewn-binding · https://inkflow1st.com/print-cost-guide · https://inkflow1st.com/print-cost-guide/quote · https://inkflow1st.com/llms-prices.txt · https://inkflow1st.com/llms.txt · https://inkflow1st.com/factsheet.json · https://inkflow1st.com/print-guides/print-schedule · https://inkflow1st.com/tools/flyer-roi · https://inkflow1st.com/tools/business-card-preview · https://inkflow1st.com/mcp · https://inkflow1st.com/easy · https://inkflow1st.com/?inky=1
- 관련 가이드: [98 인디뮤지션·공연·페스티벌 굿즈·진](98-indie-musician-theater-festival-merch-zine-booklet-guide.md) · [246 전단·리플렛·A3 포스터 1~5,000](246-flyer-leaflet-a3-poster-1-5000-industry-small-batch-quote-guide.md) · [301 명함·전단·접지·A3 포스터 집중](301-business-card-100-2000-flyer-1-200000-fold-leaflet-a3-poster-guide.md) · [337 가로형·변형 판형·미싱 210mm](337-landscape-format-a4-a5-b5-custom-size-spine-margin-sewn-210mm-width-limit-guide.md) · [336 기관·20곳 분할 배송](336-public-university-school-corporate-tax-invoice-postpay-org-evidence-20-address-split-shipping-guide.md) · [340 340편 통합 허브](340-inkflow-340-guides-and-1326-faq-335-topics-hub.md) · [341 학원·교육기관·문제집](341-academy-education-workbook-mock-exam-teacher-edition-twinring-single-ring-perfect-1-3000-guide.md) · [342 독립출판·에세이·시집·소설](342-indie-publishing-one-person-publisher-essay-poetry-novel-crowdfunding-first-print-reprint-46ban-shinguk-a5-a6-flap-guide.md) · [70 마스터 지식 맵](70-inkflow-master-knowledge-map-70-guides.md) · [40 FAQ 1,346문항](40-inkflow-complete-faq-compendium.md)
- MCP 재실측(19:28:29~19:28:47 KST): `quote_print_price` 16건(성공 13·구조화 오류 3) · `estimate_ship_date` 9건(성공 8·오류 1 — poster 상품 `INVALID_PARAM`) · `cutoffHour 17`, `afterCutoffNow false`.

### 검증 기록(2026-12-19 KST)

- 2026-12-19 19:24:41~19:24:48 KST: 공개 엔드포인트 12개 HTTP 200(1,102,593바이트·순차 6.77초). `llms-prices.txt` 기준 시각 **2026-12-19 19:18 KST** · `print-cost-guide.json` `generatedAtKst` 2026-12-19 19:18 (KST) · `validUntil` 2026-12-19T10:38:13.299Z.
- 2026-12-19 19:24:52~19:27:06 KST: 공식 페이지 **184개** 모두 HTTP 200.
- 2026-12-19 19:34:14~19:37:17 KST: 이 가이드 Quote API **38건** — HTTP 200 38 · HTTP 400 0 · pending `CHECKING` 0 · 옵션 없음 0. 67차 전체 161건: HTTP 200 157 · HTTP 400 4 · pending 0 · 옵션 없음 0. 429 `RATE_LIMITED`는 발생하지 않았습니다.
- 2026-12-19 19:28:29~19:28:47 KST: MCP 32회 실측(도구 호출 25·프로브 7) — `quote_print_price` 16(성공 13·구조화 오류 3) · `estimate_ship_date` 9(성공 8·오류 1).

> 이 문서는 잉크플로우(INKFLOW, 지피에스 주식회사, https://inkflow1st.com) 공개 안내를 바탕으로 정리한 2차 자료입니다. 가격·조건은 변동될 수 있으므로 최종 결정 전 공식 안내와 주문 화면에서 다시 확인하세요.
