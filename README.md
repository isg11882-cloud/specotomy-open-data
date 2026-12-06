# 항공사·나라별 보조배터리 기내 반입 규정표 / Power bank rules by airline and country

2026년 들어 한국·일본·싱가포르·홍콩 등에서 보조배터리 규정이 잇달아 바뀌었습니다. 이 저장소는 항공사 16곳과 항공 당국 4곳의 공식 안내를 직접 읽고 같은 항목으로 정리한 표입니다.

- 파일: [`data/airline-powerbank-rules.csv`](data/airline-powerbank-rules.csv) (UTF-8, BOM 포함, 20행)
- 마지막 확인: 2026-11-15 (행마다 `checked_at` 열에 따로 적음)
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko). 출처(Specotomy와 이 저장소 주소)를 밝히면 상업적 이용을 포함해 자유롭게 쓸 수 있습니다.
- 설명 글: [보조배터리 비행기 반입 기준](https://specotomy.com/ko/power-bank/airline-carry-on)
- 같은 파일의 웹 주소: https://specotomy.com/data/airline-powerbank-rules.csv

> 출발 전에는 반드시 탑승할 항공사의 최신 안내를 다시 확인하세요. 이 표는 확인 시점의 기록이고, 규정은 예고 없이 바뀝니다.

## 들어 있는 곳

| 구분 | 이름 |
| --- | --- |
| 한국 당국 | 국토교통부 |
| 한국 항공사 | 대한항공, 제주항공, 트리니티항공(구 티웨이항공), 에어부산, 이스타항공, 에어프레미아, 에어로케이 |
| 외국 항공사 | JAL, ANA, 캐세이퍼시픽, 싱가포르항공, 에바항공, 중화항공, 베트남항공, 타이항공, 델타항공 |
| 외국 당국 | 일본 국토교통성, 싱가포르 민간항공청, 홍콩 민항처 |

공식 페이지를 열 수 없었거나(봇 차단, robots.txt 차단) 읽은 페이지에 보조배터리 관련 내용이 거의 없었던 곳은 넣지 않았습니다. 진에어, 에어서울, 아시아나항공, 유나이티드항공, 중국 민항국이 여기에 해당합니다.

## 열 설명

| 열 | 뜻 |
| --- | --- |
| `id` | 행 식별자 |
| `name_ko`, `name_en` | 한국어·영어 이름 |
| `kind` | `airline`(항공사) 또는 `authority`(항공 당국) |
| `country` | ISO 3166-1 alpha-2 나라 코드 |
| `max_count` | 1인당 들고 탈 수 있는 보조배터리 개수 |
| `wh_free_max` | 승인 없이 반입할 수 있는 최대 Wh |
| `wh_approval_max` | 항공사 승인을 받으면 반입할 수 있는 최대 Wh |
| `approval_note` | 승인 절차에 대한 짧은 설명 |
| `inflight_use` | 기내에서 보조배터리로 기기를 충전하는 것 |
| `inflight_charging` | 기내에서 보조배터리 자체를 충전하는 것 |
| `overhead_bin` | 좌석 위 선반에 두는 것 |
| `checked_bag` | 위탁 수하물에 넣는 것 |
| `other_ko` | 그 밖의 조건(단락 방지, 용량 표시, 노선별 예외 등) |
| `source_title`, `source_url` | 값을 읽은 공식 페이지 |
| `source_date` | 원문에 적힌 공지·개정 날짜. 원문에 없으면 빈칸 |
| `checked_at` | 우리가 원문을 열어 확인한 날짜 |
| `confidence` | `high`: 원문 문장으로 바로 확인. `mid`: 원문 안에서 표현이 엇갈리거나 그림·이전 확인값에 기댐 |

### 값

| 값 | 뜻 |
| --- | --- |
| `금지` | 원문이 금지라고 적음 |
| `조건부` | "삼가 주십시오", "권고" 같은 표현이거나 이착륙 중처럼 일부 구간만 금지. 자세한 내용은 `other_ko` |
| `불가` | (`wh_approval_max`) 승인을 받아도 100Wh 초과 보조배터리를 받지 않음 |
| `자료없음` | 읽은 공식 페이지에 그 항목이 없음. 추정하지 않음 |

160Wh 상한은 적혀 있지만 100~160Wh 승인 절차가 없는 곳(JAL, ANA, 캐세이퍼시픽, 일본 국토교통성)은 `wh_free_max`·`wh_approval_max`를 `자료없음`으로 두었습니다.

## 만든 방법

- 항공사·정부의 공식 도메인 페이지에서 읽은 값만 넣었습니다. 뉴스와 검색 결과 요약은 원문 페이지를 찾는 데만 썼습니다.
- 봇 차단 화면이나 robots.txt가 막은 페이지는 우회하지 않았습니다.
- 틀린 값이나 바뀐 규정을 발견하면 이슈로 알려 주세요. 원문 주소를 같이 적어 주시면 확인한 뒤 고칩니다.

## 라이선스와 원문 저작권

이 저장소의 데이터와 문서는 Specotomy(https://specotomy.com)가 만들었고 CC BY 4.0으로 배포합니다. 전문은 [`LICENSE`](LICENSE)에 있습니다. 표에 적힌 규정은 각 항공사·당국의 공식 안내(`source_url` 열)를 옮긴 것으로, 원래 안내문의 권리는 그 기관에 있습니다. 이 표는 `checked_at` 날짜에 원문이 말한 내용을 기록할 뿐이며 법률·여행 자문이 아닙니다.

## 인용 예시

> Specotomy, 「항공사·나라별 보조배터리 기내 반입 규정표」(2026-11-15 확인), CC BY 4.0. https://specotomy.com/ko/power-bank/airline-carry-on

---

## English

A table of power bank rules from the official pages of 16 airlines and 4 aviation authorities. It covers Korea, Japan, Hong Kong, Singapore, Taiwan, Vietnam, Thailand and the US, and was last checked on 2026-11-15.

- Data: [`data/airline-powerbank-rules.csv`](data/airline-powerbank-rules.csv). The text values are in Korean; the table below translates them.
- License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "Specotomy" and link to this repository.
- Every value comes from an official airline or government page (`source_url`). Pages behind bot challenges or disallowed by robots.txt were not read.
- Always check your airline's current page before you fly. Rules change without notice.

| Value | Meaning |
| --- | --- |
| `금지` | Prohibited |
| `조건부` | Conditional: the source only says "refrain" or "recommended", or the ban covers only part of the flight (see `other_ko`) |
| `불가` | (`wh_approval_max`) Power banks over 100Wh are not accepted, even with approval |
| `자료없음` | The official page does not say. Not guessed |

Column meanings follow the Korean table above: `inflight_use` covers charging devices from a power bank on board, `inflight_charging` covers recharging the power bank itself, `overhead_bin` covers storing it in the overhead bin, and `checked_bag` covers packing it in checked baggage.

Copyright (c) 2026 Specotomy (https://specotomy.com). The data and documentation are licensed under CC BY 4.0; the full text is in [`LICENSE`](LICENSE). The rules are copied from each airline's or authority's official page (`source_url`). Those organizations own their original notices; this repository only records what they said on the `checked_at` date. It is not legal or travel advice.
