# 12-04 최종 구현 계약 · 휴업·예약 가능 기간·환불·쿠폰 이력

> 근거: [12-04 최종 결정](decision-meeting-2026-12-04-closure-final.md). C가 개발 main `c39b39b` 기준으로 제시한 휴업 API와 예약 가능 기간 7일 변경에 C가 동의했고, D는 전체 방향에 동의했다. 정책과 외부 API(1장)는 확정이다. 내부 구현 선택(정확한 잠금 획득 코드, 메서드 호출 순서, DDL)은 담당자가 실제 코드로 검증해 구현 PR에서 확정하며, 이 문서는 D가 그것을 직접 정했다고 기록하지 않는다.
>
> **A·B는 1장으로 목 데이터와 화면을 지금 시작한다.** 이 문서는 기획 PR 머지 전에도 유효하다. 개발 저장소 `docs/CONTRACTS_API.md`는 10장의 반영안을 담당 구현 PR에서 코드와 함께 바꾼다.
>
> 기준: 개발 `c39b39bf9aac387d722a085e735ca94b636eb5ed`, 기획 `dfc2e7153627b80234015a793f029e9f7ede548a`.

목차: [1 A·B 공통 외부 API](#1-ab-공통-외부-api) · [2 A34](#2-a34-493-손님-화면) · [3 B32](#3-b32-494-사장님-화면) · [4 C26](#4-c26-490-구간상태휴업-api) · [5 D30](#5-d30-491-예약-기간가용성취소환불) · [6 E28](#6-e28-492-쿠폰-상태-처리와-f11) · [7 E30](#7-e30-496-추천과-시드) · [8 E32](#8-e32-쿠폰-적용-이력) · [9 동시성](#9-동시성잠금-공통-계약) · [10 CONTRACTS_API 반영안](#10-개발-contracts_apimd-반영안) · [11 선행 관계](#11-선행-관계와-구현-순서) · [12 테스트](#12-인수회귀-테스트-계획) · [13 남은 사항](#13-남은-구현-세부와-비차단-후속)

## 1. A·B 공통 외부 API

공통: 경로는 `/api/v1`. 시각은 UTC ISO-8601 `Z`, 날짜는 KST `YYYY-MM-DD`. ID는 문자열, 금액은 원 단위 정수. 오류는 기존 `{ "error": { "code": "...", "message": "..." } }`. 아래 예시는 **오늘 = 2026-12-04(KST)**, 예약 가능 기간 7일(12/04 ~ 12/10) 기준이다.

### 1-1. 공통 `closure` 객체

```json
{ "phase": "scheduled", "startDate": "2026-12-10", "expectedEndDate": "2026-12-14", "notice": "내부 공사로 쉬어요" }
```

| 칸 | 값 |
| --- | --- |
| `phase` | `scheduled` 시작 전 · `active` 휴업 중 · `overdue` 종료 예정일이 지났지만 직접 재개하지 않음 |
| `startDate` · `expectedEndDate` | KST 날짜, 둘 다 휴업에 포함. 무기한이면 `expectedEndDate: null` |
| `notice` | 선택 공지. 없으면 `null`. 일반 텍스트(줄바꿈 포함), HTML로 해석하지 않는다 |

일정이 없거나 운영 중단(`closed`)이면 `closure: null`이다. `phase`와 `businessStatus`의 관계: `scheduled`는 `open`, `active`·`overdue`는 `paused`. `overdue`는 종료 예정일 다음 날 KST 00:00부터다.

### 1-2. 손님 가게 목록 `GET /stores` — `Store`에 추가·변경

| 칸 | 계약 |
| --- | --- |
| `businessStatus` | 서버 Clock 기준 **현재 실제** 상태 `open` · `paused` · `closed` (변경: 원본 값이 아니라 구간으로 판정) |
| `reservationEnabled` | 기존 그대로 |
| `closure` | **추가.** 1-1 객체 또는 `null` |
| `reservable` | **의미 변경.** 오늘 포함 가게별 N일 안에 날짜 단위 접수 조건을 충족하는 날이 하루라도 있으면 `true`. 빈 슬롯을 보장하지 않는다 |

```json
{ "items": [
  { "id": "1", "name": "골목 카페", "businessStatus": "open", "reservationEnabled": true, "reservable": true, "closure": null },
  { "id": "2", "name": "숯불 한 상", "businessStatus": "open", "reservationEnabled": true, "reservable": true,
    "closure": { "phase": "scheduled", "startDate": "2026-12-10", "expectedEndDate": "2026-12-14", "notice": "내부 공사로 쉬어요" } },
  { "id": "3", "name": "흙손 도예공방", "businessStatus": "paused", "reservationEnabled": true, "reservable": true,
    "closure": { "phase": "active", "startDate": "2026-12-02", "expectedEndDate": "2026-12-05", "notice": null } },
  { "id": "4", "name": "달빛 포차", "businessStatus": "paused", "reservationEnabled": true, "reservable": false,
    "closure": { "phase": "active", "startDate": "2026-12-02", "expectedEndDate": null, "notice": "재정비 후 다시 열어요" } },
  { "id": "5", "name": "실과 바늘", "businessStatus": "paused", "reservationEnabled": true, "reservable": false,
    "closure": { "phase": "overdue", "startDate": "2026-11-28", "expectedEndDate": "2026-12-03", "notice": null } },
  { "id": "6", "name": "골목 끝 맥주집", "businessStatus": "closed", "reservationEnabled": true, "reservable": false, "closure": null },
  { "id": "7", "name": "디저트 한 입", "businessStatus": "open", "reservationEnabled": false, "reservable": false, "closure": null }
] }
```

(기존 칸 `regionId`·`category`·좌표·영업시간 등은 생략.) 가게 3은 12/02 ~ 05 휴업 중이지만 12/06 ~ 10이 범위 안에 있어 `reservable: true`다. 가게 5는 12/03에 끝났어야 했지만 재개하지 않아 신규 예약이 막힌다.

### 1-3. 날짜별 가용성 `GET /stores/{storeId}/available-slots?date=`

| 칸 | 계약 |
| --- | --- |
| `acceptingReservations` | **의미 변경.** 요청한 날짜에 예약 접수가 가능한지(가입·탈퇴 신청·예약 받기·실제 상태·휴업 일정·미재개·예약 가능 기간을 날짜 단위로 판단). `reservable`과 같은 판단 함수 |
| `slots[].available` | 시간대별 실제 가용성(영업시간·과거 시각·정원·`after`). `acceptingReservations: false`면 모두 `false` |

한 날짜의 시간대가 모두 찼어도 접수 가능한 날이면 `acceptingReservations`와 `reservable`은 `true`로 남는다. 요청 매개변수(`date`, `after`)와 오류(`not_found`, `invalid`)는 기존 그대로다.

```json
{ "date": "2026-12-10", "acceptingReservations": false, "maxPartySize": 4, "depositPerPerson": 10000,
  "slots": [ { "startAt": "2026-12-10T03:00:00Z", "available": false } ] }
```

가게 2의 12/10(휴업 시작일)이다. 같은 가게 12/09는 기존 조건대로 `true`다. 12/11은 예약 가능 기간 밖이라 `false`다.

### 1-4. 예약 응답 `Reservation` — `cancelDetail`, `refundAmount`

대상: 손님 내 예약(`GET /reservations/mine`), 비회원 예약 조회(`GET /guest/reservations`), 예약 상세, 사장님 예약 목록·상세(`GET /owner/reservations`).

| 칸 | 계약 |
| --- | --- |
| `cancelReason` | 기존 그대로 `customer_canceled` · `store_rejected`(가게 측) · `auto_canceled`(일반 미방문) |
| `cancelDetail` | **추가.** 휴업으로 인한 취소(최초 확정·연장·시작 전 변경·휴업 중 자동 취소)는 `"closure"`, 그 밖은 `null` |
| `cancelNote` | 기존 그대로 사장님 확정 취소 사유. 휴업 취소는 `null` |
| `refundAmount` | **범위 확장.** 손님 취소에 더해 사장님 확정 취소·휴업 취소·휴업 중 자동 취소의 **실제 환불액**. 일반 미방문은 기존대로 `null` |
| `depositAmount` | 기존 그대로 예약금 |

```json
{ "status": "canceled", "cancelReason": "store_rejected", "cancelDetail": "closure", "cancelNote": null,
  "depositAmount": 20000, "refundAmount": 20000 }
```

화면 판단 순서: `cancelDetail == "closure"` → "가게 휴업으로 취소, 예약금 환불" / `store_rejected` → "가게 사정으로 취소" + `cancelNote` / `auto_canceled` → 기존 미방문 안내 / `customer_canceled` → 기존. `refundAmount`가 숫자면 그 금액(0이면 "돌려받을 예약금 없음"), `null`이면 금액 없이 기존 문구를 쓴다. 이 변경 전에 취소된 가게 측 취소 행은 `null`일 수 있다. 프론트는 `cancelNote`나 공지 문자열로 휴업을 추정하지 않는다.

### 1-5. 사장님 휴업 API `/owner/store/closure`

모든 요청은 `requireApprovedOwnStore`, 쓰기(PUT·DELETE·POST)는 `X-XSRF-TOKEN`.

**GET** `/owner/store/closure` → 200

```json
{
  "closure": { "phase": "scheduled", "startDate": "2026-12-10", "expectedEndDate": "2026-12-14", "notice": null },
  "businessStatus": "open",
  "targetsVersion": "9f2c...",
  "conflicts": [
    { "reservationId": "41", "startAt": "2026-12-11T03:00:00Z", "partySize": 2, "maskedName": "김*수", "status": "confirmed" }
  ]
}
```

`conflicts`는 휴업 기간과 겹치지만 아직 남은 확정 예약이다. 정상 확정 뒤에는 보통 빈 배열이다(예: 이전 상태에서 넘어온 휴업). 이름은 사장님 예약 목록과 같은 마스킹이다.

**POST** `/owner/store/closure/preview` → 200 (저장·취소 없음)

```json
// 요청
{ "startDate": "2026-12-10", "expectedEndDate": "2026-12-14" }
// 응답
{
  "targets": [
    { "reservationId": "41", "startAt": "2026-12-11T03:00:00Z", "partySize": 2, "maskedName": "김*수", "depositAmount": 20000, "refundAmount": 20000 }
  ],
  "targetCount": 1,
  "totalRefund": 20000,
  "targetsVersion": "9f2c..."
}
```

무기한이면 `"expectedEndDate": null`. 대상이 없으면 `targets: []`, `targetCount: 0`, `totalRefund: 0`. `refundAmount`는 예상 환불액이다.

**PUT** `/owner/store/closure` → 200

```json
// 요청
{ "startDate": "2026-12-10", "expectedEndDate": "2026-12-14", "notice": "내부 공사로 쉬어요", "expectedTargetsVersion": "9f2c..." }
// 응답
{
  "closure": { "phase": "scheduled", "startDate": "2026-12-10", "expectedEndDate": "2026-12-14", "notice": "내부 공사로 쉬어요" },
  "businessStatus": "open",
  "targetsVersion": "a1b3...",
  "canceledCount": 1,
  "totalRefund": 20000
}
```

`canceledCount`·`totalRefund`는 **이번 요청에서 실제로 처리한** 건수와 환불액이다. 저장값(일정·정규화된 공지)과 같은 요청을 다시 보내면 추가 처리 없이 200이고 두 값은 0이다.

**DELETE** `/owner/store/closure` → 200 `{ "closure": null, "businessStatus": "open", "targetsVersion": "..." }`. 시작 전(`scheduled`)만 가능하고 시작 후 409다. 일정이 없을 때 다시 부르면 추가 처리 없이 200이다.

**POST** `/owner/store/closure/resume` → 200 `{ "closure": null, "businessStatus": "open", "targetsVersion": "..." }`. 이미 영업 중이면 추가 처리 없이 200이다. 휴업으로 취소된 예약은 복구하지 않는다.

### 1-6. 실패와 화면 처리

| 상태 · code | 언제 | B 처리 |
| --- | --- | --- |
| 400 `invalid` | 날짜 형식, 허용되지 않는 과거 시작일, 종료 예정일 < 시작일, 공지 500자 초과 | 입력 칸 오류 표시 |
| 403 `forbidden_role` | 승인된 자기 가게 사장님이 아님 | 기존 권한 안내 |
| 409 `conflict` | 대상 버전 불일치, 시작 후 DELETE, 시작 후 시작일 변경, 운영 중단 상태의 미리보기·저장 | 다시 GET → 필요하면 preview → 바뀐 대상·환불액을 보여 주고 재확인 |
| 401 `unauthorized` · 403 `csrf_invalid` | 기존 공통 | 기존 공통 처리 |

과거 시작일 검증은 새 일정 등록과 시작 전 일정의 시작일 변경에만 적용한다(오늘은 허용). 이미 시작한 휴업은 저장된 시작일 그대로 연장·단축·공지 수정을 보낼 수 있다. 409 응답에 새 대상·새 버전이 들어 있다고 가정하지 않는다.

### 1-7. 공지 입력

| 규칙 | 값 |
| --- | --- |
| 입력 | 선택. 미입력·`""`·공백만 → 오류 없이 `null`로 저장 |
| 길이 | 앞뒤 공백 제거 후 500 이하(UTF-16 코드 단위 = Java·JS `String.length`). 이모지 하나는 보통 2 |
| 줄바꿈 | 허용. 표시할 때 줄바꿈 유지, HTML 실행 금지 |
| B 미리 확인 | `notice.trim().length <= 500`. 최종 검증은 서버 |

### 1-8. 예약 운영 설정 `GET`·`PUT /owner/reservation-settings`

`bookingWindowDays`: **1 ~ 7, 기본 7.** 뜻은 "오늘 포함 N일"(7이면 오늘 ~ 6일 뒤). 범위 밖은 기존 400 `invalid`. 나머지 칸은 그대로다.

## 2. A34 #493 손님 화면

**지금 할 일** (1장으로 목부터. Draft PR #514의 `closure{phase,...}` 입력은 이 계약과 같다)

- 가게 목록·지도·가게 시트·기존 예약 상세에 `businessStatus` + `closure.phase`로 상태를 표시한다. 정상 영업은 표시 없음, 휴업 예정은 기간·공지, 휴업 중은 기간·공지, 재개 지연은 "종료 예정일이 지났어요"와 신규 예약 불가, 운영 중단은 재개 미정·예약 불가.
- 예약 버튼은 `reservable`로 켜고 끈다. 끌 때 이유는 `businessStatus: closed` → 운영 중단, `reservationEnabled: false` → 예약 잠시 멈춤, `closure`가 있으면 휴업, 그 밖은 "예약 가능한 날짜가 없어요".
- 날짜 선택은 기존 7개 날짜를 유지한다. 날짜를 고르면 그 날짜의 `available-slots`를 불러 `acceptingReservations: false`면 날짜 단위 안내("이 날은 예약을 받지 않아요"), `true`인데 모두 `available: false`면 "모든 시간이 마감됐어요", `slots: []`면 휴무일 안내를 보인다. 열린 가게 한 곳에 한해 7개 날짜를 미리 불러 비활성화해도 된다. **가게 목록에서 가게마다 슬롯을 부르지 않는다.** 날짜 계산을 프론트에서 하지 않는다.
- 예약 변경 화면도 같은 규칙이다. 제출 결과는 서버(`slot_unavailable` 등)가 최종이다.
- 내 예약·비회원 조회·예약 상세는 1-4의 표시 규칙으로 휴업 취소·가게 측 취소·일반 미방문을 구분하고 실제 환불액을 보인다.
- 로딩: 기존 스켈레톤. 오류: 목록 실패는 재시도, 슬롯 실패는 날짜 단위 재시도, 404는 기존 처리. 빈 상태: 가게 없음은 기존, 공지 없음은 상태별 기본 문구.

**선행**: 실제 데이터는 C26(가게 응답)·D30(날짜 판단·`cancelDetail`·`refundAmount`) 반영 후. 목은 바로.

**인수 조건**: FR-STO-02 #7 · #8, FR-RSV-05 #7 · #10, FR-RSV-07 #10, FR-RSV-02 #11. 가게 3(유한 휴업 중 `reservable: true`)에서 12/06 이후만 고를 수 있고, 가게 5(재개 지연)는 예약 버튼이 꺼진다. 휴업 취소 예약은 "가게 휴업으로 취소"와 환불액이, 일반 미방문은 기존 안내가 보인다. 500자 공지·HTML 문자·줄바꿈이 글자 그대로 보인다.

## 3. B32 #494 사장님 화면

**지금 할 일** (1-5 ~ 1-8로 목부터)

- 진입 시 GET으로 상태·일정·공지·`conflicts`를 보인다. 운영 중단(`businessStatus: closed`)이면 휴업 설정을 막고 기존 영업 상태 화면으로 안내한다.
- 날짜를 정하거나 바꾸면 **반드시 preview**를 부르고 대상 목록(마스킹 이름·시각·인원·예약금·예상 환불액), 건수, 환불 총액, "취소·환불은 되돌릴 수 없어요"를 보인다. 종료 예정일을 비우면 "시작일 이후 확정 예약이 모두 취소 대상"임을 강조한다.
- 확정은 PUT에 직전 preview의 `targetsVersion`을 `expectedTargetsVersion`으로 보낸다. 날짜를 그대로 두고 공지만 바꿀 때는 GET의 `targetsVersion`을 써도 되며, 대상 확인이 필요하면 같은 날짜로 preview한다.
- 성공하면 응답의 `canceledCount`·`totalRefund`로 "N건 취소 · M원 환불"을 보인다(0이면 취소 없음 안내).
- 409면 GET → preview를 다시 하고 바뀐 대상·환불액을 보여 재확인받는다.
- 중복 요청: 요청 중 버튼을 막는다. 네트워크 오류로 결과를 모르면 GET으로 저장 여부를 확인한다. 같은 요청을 다시 보낸 200은 처리 0건이므로 "이미 저장됨"으로 보인다(앞 요청의 처리 건수는 예약 관리에서 확인).
- 시작 전(`scheduled`)에만 "휴업 취소"(DELETE), 휴업 중·재개 지연(`active`·`overdue`)에만 "영업 재개"(resume)를 보인다. 두 확인 창 모두 "이미 취소된 예약은 복구되지 않아요"를 알린다.
- 시작한 휴업에서는 시작일 입력을 잠그고 종료 예정일·공지만 바꾸게 한다.
- 공지 입력은 1-7. 남은 글자 수를 `trim().length` 기준으로 보이고 서버 400을 최종으로 따른다.
- 예약 운영 설정의 `bookingWindowDays` 입력을 1 ~ 7, 기본 7로 바꾸고 "오늘 포함 N일"로 안내한다. `src/api/reservationSettings.js`, `src/mocks/handlers/reservationSettings.js`의 1 ~ 60·30을 고친다.

**선행**: 쓰기 실제 연결은 C26 API와 D30 취소·환불 반영 후. 목·화면은 바로.

**인수 조건**: FR-STO-02 #5 · #6 · #15 · #16, FR-RSV-02 #6 · #8, FR-RSV-05 #6. 대상 0건 저장, 공지만 수정, 오래된 버전 409 재확인, 같은 요청 재전송 200, 시작 전 취소와 직접 재개, 시작 후 DELETE 409, 설정 8일 거절을 화면과 목으로 확인한다.

## 4. C26 #490 구간·상태·휴업 API

- **데이터**: 가게의 현재 일정(`start_date`, `expected_end_date`, `notice`, `closure_version`)과 별도 비영업 구간(`[start_at,end_at)`, `type=paused|closed`). 새 마이그레이션으로 추가한다. 승인·탈퇴 신청 가게의 현재 paused/closed만 기존 `business_status_changed_at`으로 백필하고, 최종 탈퇴·근거 없는 과거는 만들지 않는다. D 리뷰.
- **상태 판정**: `effectiveStatus(storeId)`·`effectiveStatuses(Collection<Long>)`. 일괄은 단일 SQL. 시작 시각에 원본 상태를 바꾸는 스케줄러는 두지 않는다. 이상 중첩은 closed 우선. `phase`는 KST 오늘과 일정으로 계산(`scheduled` 오늘 < 시작일, `active` 시작 ~ 종료 예정일 또는 무기한, `overdue` 종료 예정일 < 오늘이고 미재개).
- **API**: 1-5 ~ 1-7 그대로. `targetsVersion`은 불투명 서버 해시(요청 날짜, 저장 일정·phase, `closure_version`, ID순 대상의 ID·상태·시작·인원·환불액). 공지·일정 변경, 일정 취소, 재개, 운영 중단 전환에서 이전 버전을 무효화한다. 공지 정규화는 기존 사장님 취소 사유와 같은 `strip()` 방식을 기본으로 하고 Java·JS 차이를 테스트로 고정한다.
- **취소 대상 조회**: 예약 가능 기간과 무관하게 휴업 날짜 범위로 조회한다(기존 `ClosureConflictReader.confirmedBetween`처럼 끝 = 종료 예정일 다음 날 00:00 배타, 무기한은 끝 없음). 최초·연장·시작 전 변경에서 **새로** 포함되는 범위만, 시작 전·미방문·확정만. 장기 예약(기존 30·60일 설정) 포함.
- **날짜 판단 공통화**: D와 함께 하나의 날짜 접수 판단 함수를 만들고 `reservable`, `available-slots`, 예약 신청·변경이 모두 쓴다. 예약 가능 기간은 오늘 포함 N일(`today.plusDays(N - 1)`). 화면 7일 교집합 상수는 만들지 않는다.
- **잠금·트랜잭션**: 휴업 쓰기는 가게 행 `FOR UPDATE` 후 상태를 다시 읽는다. PUT은 같은 트랜잭션에서 대상을 다시 계산하고 D30 취소 공통 로직을 호출한다. 잠금 순서는 9장.
- **상태 API 연동**: 새 paused·실제 paused → open은 409. closed 전환·해제는 기존 상태 API. closed에서 휴업 preview·PUT은 409.
- **CONTRACTS_API**: 10장의 §1 가게 목록·사장님 내 가게·새 휴업 절을 이 PR에서 반영한다.
- **C21 후속**: 8장 「C21」 지표 변경(이력 기반 `applied`)을 E32 구조가 들어온 뒤 반영한다.
- **인수 조건**: FR-STO-02 #5 ~ #9 · #14 ~ #16, FR-RSV-02 #8 · #10, FR-RSV-05 #10, FR-ANL-09 #2.

## 5. D30 #491 예약 기간·가용성·취소·환불

- **예약 가능 기간**: 새 Flyway 마이그레이션에서 `booking_window_days > 7`만 7로 낮추고 DB 기본값 7, CHECK `BETWEEN 1 AND 7`. 기존 `V202611251400`은 고치지 않는다. `ReservationSettingsController`의 검증 1 ~ 7. `AvailabilityStep`, `ReservationChangeService`, `AvailableSlotsController`의 끝 `today.plusDays(bookingWindowDays)`를 `today.plusDays(bookingWindowDays - 1)`로. N = 1 · 7과 마지막 날 다음 날 경계 테스트. 기존 확정 예약은 그대로 두고 변경만 새 기간으로 검증한다.
- **날짜별 가용성**: C26과 공통 날짜 판단(4장). 휴업 양 끝 포함, 유한 휴업 중 종료 예정일 다음 날 이후 접수, `overdue` 신규·변경 차단.
- **다건 취소·전액 환불**: 휴업 PUT에서 대상 예약을 같은 트랜잭션으로 가게 측 취소·전액 환불. 이미 취소·방문·시작한 예약은 건너뛴다. 정상 커밋 뒤 기존 손님 알림.
- **`cancelDetail`**: 현재 main에는 취소 상세 컬럼이 없다. 새 컬럼(예: `reservation.cancel_detail`)에 휴업 취소를 `closure`로 저장하고 1-4 응답에 넣는다. 늦은 방문으로 취소 → 방문이 될 때 기존 `cancelReason`처럼 지운다.
- **`refundAmount`**: 지금은 손님 취소만 `refund_amount`를 저장하고 가게 측 취소는 `null`이다. 사장님 확정 취소·휴업 취소·휴업 중 자동 취소의 **실제 환불액**(현재 `DepositRefundListener`가 계산하는 낸 금액 − 환불 금액 상한 적용 값)을 저장한다. 0과 null 권장안(기존 관례 기준, D30 확정): 새로 처리하는 가게 측 취소는 돌려준 금액을 정수로 저장하고 돌려줄 돈이 없으면 `0`, 일반 미방문은 기존대로 `null`, 변경 전 가게 측 취소 행은 `null`(지갑 거래로 백필할지는 D 판단).
- **쿠폰·기금 연동**: 8장 순서대로 기금 보정을 연결 해제보다 먼저 끝낸다. 현재 `cancelAndReturnBudget`은 상태 이벤트(동기 쿠폰 리스너) 다음에 `returnCountedOnCancel`을 부르므로, 리스너가 연결을 풀면 보정이 누락된다. 해제를 보정 뒤로 옮기거나 보정을 이벤트 앞으로 옮기는 방식 중 하나를 E와 정한다.
- **CONTRACTS_API**: 10장의 §2 예약 응답·예약 운영 설정·슬롯·취소 절을 이 PR에서 반영한다.
- **인수 조건**: FR-RSV-02 #5 ~ #11, FR-RSV-03 #2, FR-RSV-05 #4 ~ #10, FR-RSV-07 #10, FR-STL-09 #15.

## 6. E28 #492 쿠폰 상태 처리와 F11

- 취소 사유별 상태: 손님·사장님 직접 취소, 휴업 최초·연장·일정 변경, 휴업 중 자동 취소에서 `now < expiresAt`이고 재사용 가능하면 같은 쿠폰을 `downloaded`(연결 해제는 E32), 지났거나 재사용 불가면 `apply_canceled`. 일반 미방문은 `apply_canceled`, 인정된 늦은 방문은 기존 복원. 방문 처리된 예약의 쿠폰은 대상이 아니다.
- 가게 상태: `CouponStoreStatusListener`의 paused 일괄 취소를 없앤다. 실제 휴업 중 신규 가게 쿠폰 발급은 C26 실제 상태로 막고, 정상 영업 중 예약 받기만 끈 가게는 발급을 유지한다. closed·최종 탈퇴는 미사용 쿠폰만 취소하고 방문·사용 확인 전 `applied`를 보호한다(현재 `CouponStoreWithdrawalTest`가 고정한 "방문 후 사용 확인 전 applied도 취소" 기대값을 바꾼다).
- 30일 발급 제한, 쿠폰 기한(가게 1 ~ 30일), 행사당 1인 1장은 예약 기간 7일과 무관하며 바꾸지 않는다.
- F11 회귀: 방문 완료 + **사용 확인 전 `applied`**, 정상·늦은 방문, `used`, 방문 전 확정, 미예약 `downloaded`, `expired`, 다른 가게를 분리한다. 기존 기대값(방문 12,000 → 13,000원 정정, 할인 3,000원 유지, 수수료 차액 40원)을 지킨다.
- **선행**: E32 이력 구조·해제 계약(8장). C26 실제 상태 함수. D30 취소 공통 로직과의 연결 지점.
- **인수 조건**: FR-CPN-05 #4, FR-CPN-07 #1 · #7 ~ #10, FR-STO-02 #1 · #2, FR-STL-09 #15.

## 7. E30 #496 추천과 시드

- **추천**: `CandidateRepository`(지도·다음 가게·정식 제안·알림)와 `TodayCourseRepository.findBookableStores`(오늘의 코스)의 원본 `business_status='open'` 조건을 C26 일괄 실제 상태로 바꾼다. 실제 휴업·운영 중단 제외, 재개 지연 제외 유지, 직접 재개 후 복귀. 점수·2 + 1·리롤·알림은 그대로. 휴업 가게가 포함된 오늘의 코스 동선은 빼고 기존 차순위를 쓴다.
- **시드**: 15곳의 `bookingWindowDays` 14 → 7. 시드 생성기는 아직 "오늘 + N일 포함" 의미다. `DemoReservationPlanner`는 신청을 예약 시각 최대 7일 전으로 잡아 신청일 + 7일 예약이 생길 수 있고, `DemoUpcomingPlanner.requestedAt`도 예약일 − N일 00:00까지 허용한다. 새 의미(신청일 + N − 1일)에 맞추고 N = 1 · 7을 테스트한다. 기존 시드 기준일 정책, 예약·쿠폰·신고·정산 시연 데이터를 보존한다.
- **최종 시드 사례**: 휴업 예정·진행·재개 지연·직접 재개, 장기 확정 예약의 휴업 취소, 추천 제외·복귀, 쿠폰 복원 후 재적용(E32 이후). F8 dry-run과 실제 프로세스 종료 검증.
- **후속 결정(비차단)**: 13장의 추천 세부 기준 3건은 결정 전까지 현행 조건을 유지한다.
- **선행**: 추천은 C26. 최종 시드는 C26·D30·E28·E32 반영 뒤.
- **인수 조건**: FR-CRS-01, FR-STO-02 #1 · #8, NFR-07 · 08.

## 8. E32 쿠폰 적용 이력

**목적**: 복원 때 `coupon.reservation_id`를 풀어 같은 쿠폰을 다시 쓰게 하면서 이전 적용 사실을 남긴다. C21 `applied`가 `SUM(c.reservation_id IS NOT NULL)`이라 연결 해제가 과거 적용을 지우는 문제를 막는다.

### 8-1. 데이터 구조 검토

C가 제시한 후보 `coupon_application(coupon_id, reservation_id, applied_at, released_at, release_reason)`을 출발점으로 한다. **확정 DDL이 아니다.** E32에서 정할 것:

| 항목 | 검토 내용 |
| --- | --- |
| 키 | 대리 키 `id` + `(coupon_id, reservation_id)` 유일. 같은 예약에 같은 쿠폰을 다시 적용하는 경로(취소된 예약 재적용)는 현재 없고, 예약 변경은 같은 연결을 유지하며, 늦은 방문 복원은 같은 행을 그대로 쓴다 |
| 활성 연결 | 활성 연결은 `coupon.reservation_id` 하나로 유지한다. 이력에 "해제 안 된 행은 쿠폰당 하나" 부분 유일 인덱스는 TiDB 호환이 약하므로 쿠폰 행 잠금 + 서비스 검증으로 지킨다 |
| FK · 인덱스 | `coupon_id` → coupon, `reservation_id` → reservation. C21 집계용 `coupon_id` 인덱스 |
| nullable | `applied_at`은 백필 근거가 없을 때를 위해 nullable 검토. `released_at`·`release_reason`은 해제 전 null |
| `release_reason` | 문자열 코드(예: 복원 사유). 기존 `cancel_reason` 값과 섞지 않게 정의 |

### 8-2. 기록과 해제

- 새 적용(예약 신청 단계 90 `CouponApplyService.applyToReservation`)에서 이력 행을 같은 트랜잭션으로 만든다.
- 복원 순서(논리 계약): ① 예약 잠금, 쿠폰이 아직 이 예약에 연결됐는지·이력이 해제 전인지 확인 ② 이력 보존(행을 지우거나 덮어쓰지 않음. 백필 누락 행이면 이 시점에 보존 행 확보) ③ 기존 연결로 필요한 기금 보정 1회(D30) ④ 이력에 `released_at`·`release_reason` 기록 + `coupon.reservation_id` 해제 ⑤ 유효기간이 남았으면 `downloaded` ⑥ 지났으면 `apply_canceled`. 같은 트랜잭션, 실패 시 전체 롤백.
- 현재 코드에서 기금 반환 보정(`returnCountedOnCancel`)은 이미 예산을 반환한 행사 쿠폰에만 발생하고, 상인회 쿠폰 만료 = 행사 사용 종료 = 예산 반환 시점이다. 그래서 유효기간 내 정상 복원에서는 보정액이 보통 0이다. 그래도 순서를 지켜 행사 조기 종료 같은 예외 경로에서 누락이 없게 한다.
- `apply_canceled`는 현재 `reservation_id`를 유지하고 늦은 방문 복원(`restoreForLateVisit`)이 이 연결을 쓴다. 적용 취소 전환에서는 기존처럼 연결을 유지하는 것을 기본으로 하고, 해제가 필요한 경우가 있는지 E28과 확인한다.
- 중복 방지: 예약 잠금 뒤 연결이 이미 풀렸거나 이력이 해제됐으면 아무것도 하지 않는다. 다른 예약의 새 연결을 풀지 않도록 `reservation_id`를 비교해 해제한다.

### 8-3. 백필

- 대상: `coupon.reservation_id IS NOT NULL`인 모든 쿠폰(적용됨·사용됨·적용 취소). 행마다 `(coupon_id, reservation_id)` 이력 1건.
- `applied_at`: 쿠폰 적용은 예약 신청과 같은 트랜잭션이므로 `reservation.requested_at`이 후보 근거다. 레거시 대기 전환·시드 생성 경로에서도 같은지 확인하고, 확인할 수 없으면 만들지 않고 null로 둔다.
- `released_at`: 백필 시점의 연결은 모두 현재 연결이므로 해제 정보를 만들지 않는다. 근거 없는 해제 이력을 만들지 않는다.
- 재실행: `INSERT ... SELECT ... WHERE NOT EXISTS` 또는 유일 키로 중복 없이. 기존 `coupon`·`reservation` 행은 바꾸지 않는다.
- 검증: 백필 직후 C21 `applied`(이력 기반) = 기존 `SUM(reservation_id IS NOT NULL)`.

### 8-4. C21 지표 (C 담당 후속)

- `applied` = 적용 이력이 1건 이상인 **고유 쿠폰 수**(`COUNT(DISTINCT coupon_id)`). 쿠폰 A가 예약 1 → 복원 → 예약 2에 적용되면 이력 2건, `applied` 1.
- `appliedVisited`·`used`·`expired`·`downloads`의 뜻은 유지하고, 이력 JOIN 때문에 쿠폰이 두 번 세지지 않게 한다.
- 할인·정산은 기존 `referral_fee.coupon_discount` 등을 쓰고 새 정산 이력을 만들지 않는다.
- C21 #99는 종료 이슈다. 다시 열지 않고 E32 [#534](https://github.com/Leave-421/alley-crm/issues/534)의 「C21 지표 후속」 체크리스트로 추적한다. C가 별도 이슈를 원하면 기존 「후속」 이슈 관례(예: #401 C7 후속 2)를 따른다.

### 8-5. 담당

개발 이슈 [#534](https://github.com/Leave-421/alley-crm/issues/534). E32 — E: 구조·마이그레이션·백필·신규 기록·해제·재사용·중복 방지·테스트. E28 — E: 사유별 상태와 복원 판단. D30 — D: 취소·환불·기금·트랜잭션. C21 후속 — C. 통합 테스트 — C·D·E. **인수 조건**: FR-CPN-07 #11 · #12, FR-CPN-14 #7, FR-ANL-09 #2.

## 9. 동시성·잠금 공통 계약

| 처리 | 현재 코드 잠금 | 최종 계약 |
| --- | --- | --- |
| 예약 신청 | 가게 `FOR UPDATE` → 같은 시각 예약 잠금 읽기 | 유지. 휴업 PUT과 가게 행에서 직렬화 |
| 예약 변경 | 가게 → 예약(D29 교착 재현 후 정함) | 유지 |
| 손님·사장님 취소, 자동 취소 | 예약 → 쿠폰 → 행사 → 지갑 | 유지. 가게를 잡지 않음 |
| 휴업 PUT | (신규) | 필요한 권역 → 가게 → 예약(ID 오름차순) → 쿠폰 → 행사 → 지갑(손님 → 가게 → 기금, 유형 내 ID 오름차순). 기존 한 건 취소를 부르기 전에 필요한 잠금을 모아 잡음 |
| 휴업 DELETE·resume | (신규) | 가게 `FOR UPDATE` 후 재조회 |
| E32 이력 | (신규) | 쿠폰 잠금 단계 안에서 이력 행 처리. 쿠폰보다 앞에서 잡지 않음 |

검증할 경쟁: 휴업 PUT ↔ 같은 가게 예약 신청·변경(가게 행 직렬화로 휴업 기간 신규 예약이 새지 않음), 휴업 PUT ↔ 같은 예약의 손님·사장님 취소(중복 환불 없음), 휴업 PUT ↔ 행사 예산 반환·방문 처리(교착 없음), PUT ↔ DELETE ↔ resume(직렬화·재조회). MySQL과 TiDB에서 확인한다. 정확한 획득 순서는 담당자가 실제 코드로 검증하며 기존 확정 순서를 뒤집지 않는다.

## 10. 개발 CONTRACTS_API.md 반영안

개발 main `c39b39b`의 `docs/CONTRACTS_API.md` 기준. 각 담당 구현 PR이 코드와 함께 바꾼다(기획 작업에서는 고치지 않는다).

| 위치 | 현재 | 바꿀 내용 | PR |
| --- | --- | --- | --- |
| §1 가게 목록 · 위치(C6) `Store` | `reservable` = `open` && `reservationEnabled` | `businessStatus` 실제 상태, `closure` 추가(1-1), `reservable` 새 뜻(1-2) | C26 |
| §1 사장님 내 가게(C22) `PUT /owner/store/status` | 상태·예약 받기 저장 | 새 paused·실제 paused → open 409, closed 전환 시 일정 정리 | C26 |
| §1 새 절 「휴업 일정(C26)」 | 없음 | 1-5 ~ 1-7 전부(경로·권한·CSRF·요청·응답·오류·공지) | C26 |
| §1 추가 지표 · 쿠폰 지표(C21) `applied` | "한 번이라도 예약에 적용된 쿠폰" | 뜻 유지, 계산을 적용 이력 기반 고유 쿠폰 수로 | C(E32 후) |
| §2 예약 응답 `Reservation`(D2) | `refundAmount`: 손님 취소가 아니면 null | `cancelDetail` 추가, `refundAmount` 가게 측 실제 환불액까지(1-4) | D30 |
| §2 사장님 예약 목록·상세(D3 · D4), 비회원 조회(C13), 내 예약(D13) | — | 같은 `cancelDetail`·`refundAmount` | D30 |
| §2 슬롯 `available-slots`(D5) | `acceptingReservations` = 영업·예약 받기·탈퇴 | 날짜 단위 판단(1-3) | D30 · C26 |
| §2 예약 운영 설정(D5) | `bookingWindowDays` 1 ~ 60, 기본 30 | 1 ~ 7, 기본 7, 오늘 포함 N일 | D30 |
| §2 환불 표 · 취소 이벤트 | 가게 측 100%, 자동 취소 휴업 판정 | 휴업 취소·전액 환불, 실제 구간 판정, 커밋 후 알림 | D30 |
| §3 쿠폰 상태·적용 | 방문 전 취소 → 적용 취소 | 복원 조건·같은 쿠폰 `downloaded`·이력 보존 | E28 · E32 |
| §3 추천 후보 | 원본 `open` | 실제 상태 | E30 |

새 오류 코드·공통 오류 필드는 추가하지 않는다.

## 11. 선행 관계와 구현 순서

```mermaid
flowchart LR
  K[1장 외부 계약 확정] --> A34 & B32
  C26a[C26 구간·상태 함수] --> D30 & E28 & E30r[E30 추천]
  D30w[D30 예약 기간 7일 마이그레이션] --> D30
  E32s[E32 이력 구조·기록·해제 계약] --> E28 & D30c[D30 쿠폰·기금 연결]
  E32s --> C21[C21 지표 후속]
  D30 & E28 & E32s --> INT[C·D·E 통합 테스트]
  INT --> E30s[E30 최종 시드]
  C26a & D30 --> A34r[A34·B32 실제 연동]
```

1. 지금: A34·B32 목·화면(1장), C26 구간·상태 함수와 API 골격, D30 예약 기간 마이그레이션·날짜 계산, E32 이력 구조·마이그레이션·백필·신규 적용 기록, E30 추천 필터(C26 함수 시그니처 기준).
2. 다음: D30 다건 취소·환불·`cancelDetail`·`refundAmount`, E28 사유별 상태 처리(E32 해제 호출 사용), D30 ↔ E28/E32 연결 지점.
3. 통합: C·D·E 통합 테스트, C21 지표 후속, A·B 실제 API 연결.
4. 마지막: E30 최종 시드·F8 검증.

E28과 E32는 순환하지 않는다: E32가 구조와 해제 동작을 먼저 제공하고 E28이 그것을 부른다. E32는 E28을 기다리지 않는다. C21 후속은 E32 뒤, E30 시드는 전체 뒤다.

## 12. 인수·회귀 테스트 계획

| 영역 | 확인 |
| --- | --- |
| 날짜 경계 | KST 휴업 양 끝 포함, 시작 전날·종료 다음 날 접수, `overdue` 00:00 경계, 무기한, N = 1(오늘만)·7(오늘 ~ +6), +7 거절 |
| 예약 기간 전환 | 30·60일 가게 → 7, 1 ~ 7일 유지, 장기 확정 예약 유지, 그 예약 변경은 새 기간 검증, 휴업 범위면 취소 |
| 휴업 API | preview 무변경, PUT 0건, 공지만 수정, 버전 409 무변경, 같은 요청 200·0건, DELETE 시작 전/후, 재호출 200, resume 재호출 200, closed 409, 연장 시 과거 시작일 허용 |
| 공지 | `""`·공백만 → null, 500/501자, 이모지 경계, 줄바꿈, HTML 문자, NBSP(U+00A0)·U+FEFF·U+3000만 입력(Java·JS 결과 비교) |
| 취소·환불 | 장기 확정 예약 포함, 방문·시작·취소 예약 제외, 회원·비회원 전액 환불 1회, `cancelDetail`, `refundAmount` 0·null, 알림 커밋 후 1회 |
| 동시성 | 9장 경쟁 시나리오, 중간 실패 주입 시 전체 롤백, MySQL·TiDB |
| 쿠폰 | 만료 직전·정각·직후, 가게·상인회, 복원 후 재적용, 이전 취소 재시도, 이력 2건·`applied` 1, 백필 전후 지표 동일 |
| F11 | 방문 완료 + 사용 확인 전 `applied`가 휴업·운영 중단·최종 탈퇴에서 보호, 정정 차액 40원 |
| 추천 | 휴업·운영 중단·재개 지연 제외, 직접 재개 복귀, 오늘의 코스 동선 대체, 기존 점수·2 + 1 회귀(E30 기준 162건) |
| 시드 | 14 → 7, 생성기 날짜 의미, 기존 시연 데이터 보존, F8 dry-run·종료 |
| 메뉴(독립) | C27·A35·E31 기존 계약 그대로 |

## 13. 남은 구현 세부와 비차단 후속

정책·외부 API에는 미합의 항목이 없다. 아래는 구현 PR에서 담당자가 확정한다.

| 항목 | 담당 | A·B 영향 |
| --- | --- | --- |
| 0원·null 환불액 저장 규칙 확정과 변경 전 가게 측 취소 행 백필 여부 | D | 없음(1-4 표시 규칙이 두 경우를 모두 처리) |
| 운영 중단 구간의 자동 취소(`store_rejected`, `cancelDetail: null`)에도 실제 환불액을 기록할지(같은 환불 리스너 경로) | D | 없음 |
| 휴업 PUT의 잠금 획득·한 건 취소 호출 순서, 기금 보정과 쿠폰 리스너 순서 | D · E | 없음 |
| 시작한 휴업의 종료 예정일을 오늘 이전으로 줄이는 요청 처리 | C | B는 400·409 공통 처리로 대응 |
| 운영 중단 상태에서 resume 응답 | C | B는 closed에서 재개 버튼을 숨김 |
| 날짜 단위 판단에 휴무일을 넣는지 | C · D | 없음(A는 응답만 따름) |
| 정상 PUT이 이전 상태에서 남은 `conflicts`도 처리하는지 | C | 없음(B는 preview·응답 수치를 따름) |
| Java 공백 제거 범위(`strip()`)와 JS `trim()` 차이 | C | B는 서버 400을 최종으로 따름 |
| E32 키·제약·타입, 적용 취소 전환 때 연결 유지, 백필 적용 시각 근거 | E | 없음 |
| 시드 생성기 날짜 계산(오늘 포함 N일) | E | 없음 |
| **E30 후속 결정 1** 미래 기준 시각(지도의 미래 예약 기준·정식 제안·알림)에서 예정 휴업을 적용하는 기준 | C · D · E | 없음 |
| **E30 후속 결정 2** 현재 영업 중이지만 접수 가능한 날이 없는 가게를 일반 탐색·예약 목적 추천에서 다루는 방식 | C · D · E | 없음 |
| **E30 후속 결정 3** 코스·다음 가게·알림의 기준 시각과 휴업 판정 시각의 관계 | C · D · E | 없음 |

E30 후속 결정 세 건은 C·D 최종 확인 질문 밖에서 나왔으므로 합의된 것으로 보지 않는다. 결정 전에는 현행 추천 조건을 유지한다.
