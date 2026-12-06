# 데이터 설계

> 상태: 초안 (2026-11-23). 기획 결정을 Entity · 관계 · 상태로 옮긴 것이다. 컬럼 이름과 타입은 개발 저장소의 계약 문서(`docs/CONTRACTS.md`)가 최종 기준이고, 이 문서는 그 출발점이다.
> 규칙과 숫자는 [`05-policy.md`](05-policy.md), 요구사항은 [`03-requirements.md`](03-requirements.md)를 따른다. 근거 기록: [11-23 (5)](reviews/decision-meeting-2026-11-23-5.md) · [11-24 (5)](reviews/decision-meeting-2026-11-24-5.md)(가게 정보 · 영업 상태 · 공유 항목) 외 `reviews/`.

## 한눈에

```mermaid
erDiagram
    REGION ||--o{ STORE : "참여 가게"
    REGION ||--|| ACCOUNT : "상인회 계정 1개"
    STORE ||--|| ACCOUNT : "사장님 계정 1개"
    CUSTOMER |o--o| ACCOUNT : "회원이면 계정"
    VISITOR }o--o| CUSTOMER : "식별되면 연결"
    CUSTOMER ||--o{ RESERVATION : "예약"
    STORE ||--o{ RESERVATION : "받은 예약"
    RESERVATION |o--o{ RESERVATION : "다음 코스"
    VISITOR ||--o{ RECOMMENDATION_EXPOSURE : "본 추천"
    VISITOR ||--o{ COURSE_PREVIEW_EVENT : "본 오늘의 코스"
    RESERVATION ||--o{ COURSE_PROPOSAL : "정식 코스 제안"
    COURSE_PROPOSAL |o--o{ RESERVATION : "소개 근거"
    STORE ||--o| COUPON_POLICY : "쿠폰 행사"
    CUSTOMER ||--o{ COUPON : "받은 쿠폰"
    COUPON |o--o| RESERVATION : "적용"
    RESERVATION ||--o| REFERRAL_FEE : "소개 수수료"
    SETTLEMENT ||--o{ REFERRAL_FEE : "월 정산"
    STORE ||--o{ CUSTOMER_CARD : "고객 카드"
    CUSTOMER ||--o{ CUSTOMER_CARD : ""
    WALLET ||--o{ WALLET_TX : "거래 내역"
    REGION ||--o{ ASSOCIATION_COUPON_EVENT : "상인회 쿠폰 행사"
    ASSOCIATION_COUPON_EVENT ||--o{ COUPON : "발급"
    RESERVATION ||--o{ VISIT_REPORT : "금액 · 미처리 신고"
    VISIT_REPORT ||--o| VISIT_AMOUNT_CORRECTION : "금액 정정"
```

- 손님은 회원과 비회원을 한 `CUSTOMER`로 다룬다. 회원은 계정으로, 비회원은 전화번호로 식별한다(FR-CUS-02).
- 로그인 전 행동(가게 클릭 · 추천 노출)은 `VISITOR`(익명 방문자 ID)에 남기고, 식별되면 손님에 잇는다(11-23 (5)).
- 이동 · 같이 간 비율 · 세그먼트 · 지표는 원천 기록(예약 · 방문 처리 · 노출)에서 계산한다. 원천과 다른 값을 따로 저장하지 않는다.

## Entity

### 권역 · 가게 · 계정

**REGION (권역)**

| 필드 | 설명 |
| --- | --- |
| id, name | 권역. 시연은 대학가 골목 한 권역 |

**STORE (가게)** — FR-STO-01 · 02, FR-RSV-05 · 08

| 필드 | 설명 |
| --- | --- |
| id, region_id, name | 가게 이름은 가상 |
| category | 8개 업종 중 하나 |
| alley | 소속 골목(정문 앞 · 중앙 · 뒷길, 11-24 (4)) |
| map_x, map_y | 골목 안 표시 좌표 |
| real_lat, real_lng, real_verified | 실제 좌표(검증된 경우만). 검증 안 된 가게는 길찾기 대신 미리보기(FR-MAP-09) |
| join_status | 가입 신청 · 승인 · 거절 · 탈퇴 신청 · 탈퇴. 탈퇴 신청은 승인된 가게의 사장님이 신청하고 상인회가 처리하기 전 상태(11-24 (5)). 남은 활성 예약과 관련 월 정산 확정 여부는 상인회가 최종 처리할 때 검사한다. 탈퇴 신청 중이면 새 예약 · 예약 변경, 추천 · 오늘의 코스 후보, 새 가게 쿠폰 발급, 새 상인회 쿠폰 행사의 가게 선택에서 빠진다. 값은 따로 저장하지 않고 이 칸으로 매번 판단한다(담당자 합의). 탈퇴로 바꾸려면 그 가게에 활성 RESERVATION(확정 및 전환 전 기존 대기)이 없고, 그 가게 예약이 있는 모든 달의 SETTLEMENT(권역 · 달 단위)가 확정돼야 한다(소개 수수료가 없는 달 포함, 11-30) |
| address | 주소. 상인회가 관리(11-24 (5)) |
| business_status, business_status_changed_at | 기존 저장 값·변경 이력. 현재 상태는 Clock과 실제 비영업 구간으로 계산한다. 기존의 알려진 현재 휴업·중단 행 백필에 변경 시각을 사용하며, 상태 변경 시각만으로 쿠폰 제한을 해제하지 않는다 |
| reservation_enabled | 예약 가능 여부(예약 받기: 받는 중 · 잠시 멈춤). 사장님이 바꾼다(11-24 (5)) |
| 휴업 시작일 · 종료 예정일 · 공지, closure_version | 현재 가게 일정의 KST 날짜·선택 공지와 버전. 무기한/공지 미등록은 NULL. 날짜·공지 변경 및 일정 취소·재개·중단 전환에서 이전 미리보기 버전을 무효화 |
| open_time, close_time | 영업 시작 · 종료 시각. 필수, 예약 가능 시간 계산 기준(FR-STO-02) |
| closed_days | 휴무일(요일, 연중무휴 가능). 필수, 예약 가능 시간 계산 기준(FR-STO-02) |
| intro | 한 줄 소개(여유) |
| menu_items | 시연용 대표 메뉴·상품·서비스. 기존 JSON 배열 사용. 항목은 필수 메뉴명 name, 선택 원 단위 정수 price(0 허용), 선택 정적 이미지 파일명 imageKey를 둔다. 순서를 보존한다. NULL·빈 배열은 메뉴 미등록. 상세 파싱과 이미지 경로는 C27 최종 결정 기록을 준수한다 |
| amenities | 편의 정보, 여러 개 선택(여유) |
| seats | 좌석 수(여유) |
| photos | 가게 사진 전용, 최대 3장(대표 1장, 여유). 메뉴별 이미지 참조는 `menu_items`에 둔다 |
| slot_minutes, capacity_per_slot, booking_window_days | 슬롯 단위, 동시에 받는 예약 수, 예약 가능 기간(booking_window_days: 1 ~ 7, 기본 7. 오늘 포함 그 일수, FR-RSV-05, 12-04 최종. 새 마이그레이션으로 7 초과 값만 7로 낮추고 CHECK 1 ~ 7, 기존 마이그레이션은 고치지 않음) |
| cancel_deadline_hours | 취소 마감(예약 시각 몇 시간 전). 24 이하로만 정할 수 있다(예약 시각 24시간 전보다 이르게 못 잡음) |
| deposit_per_person | 인원당 예약금. 0 가능 |
| max_party_size | 한 팀 최대 인원. 넘는 예약 신청은 거절(FR-RSV-05, 11-24 (5)) |
| late_cancel_refund_rate | 하루 전이 지난 뒤 취소의 환불 비율. 사장님이 정하고, 비어 있으면 권역 설정값(기본값)을 씀(FR-RSV-05 · 06, 11-24 (5)) |
| price_range | 가격대(예: 1인 9,000 ~ 12,000원)(여유, 11-24 (5)) |

**ACCOUNT (계정)** — FR-AUTH

| 필드 | 설명 |
| --- | --- |
| id, login_id, password_hash | |
| role | 손님(회원) · 사장님 · 상인회 |
| store_id | 사장님만. 가게당 1개 |
| region_id | 상인회만. 권역당 1개, 초기 데이터로 생성 |

### 손님 · 방문자 · 고객 카드

**CUSTOMER (손님)** — FR-AUTH-02 · 03, FR-CUS-02 · 07

| 필드 | 설명 |
| --- | --- |
| id, type | 회원 · 비회원 |
| account_id | 회원만 |
| name, phone | 비회원은 필수. 파기 대상 |
| gender, age_group | 회원은 회원정보, 비회원은 예약 화면의 선택 칸. 비어 있을 수 있음 |
| last_visit_at, last_cancel_at | 파기 시점 계산용 |
| purged_at | 비회원 파기 시각. 파기되면 이름 · 전화번호를 지우고 비식별 집계만 남김 |

**VISITOR (익명 방문자)** — 11-23 (5)

| 필드 | 설명 |
| --- | --- |
| id | 처음 들어올 때 브라우저에 두는 익명 ID |
| customer_id | 같은 브라우저에서 로그인하거나 비회원 예약을 하면 채움. 다른 기기는 연결 안 됨 |
| created_at, linked_at | |

**CUSTOMER_CARD (고객 카드)** — FR-CUS-03 · 04

| 필드 | 설명 |
| --- | --- |
| store_id, customer_id | 가게 × 손님. 상인회에는 없음 |
| visit_count, last_visit_at | 그 가게 방문 처리 기준. 등급은 이 두 값과 오늘 날짜로 계산(신규 · 일반 · 단골 · 이탈 위험) |
| memo | 사장님 메모. 비회원 파기 대상 |

**SHARE_CONSENT (공유 동의)** — FR-CUS-01

| 필드 | 설명 |
| --- | --- |
| reservation_id, consented_at | 예약마다 동의 기록 |
| items | 동의 시점에 공유된 항목 |

**SHARE_POLICY (공유 정책)** — FR-CUS-06

| 필드 | 설명 |
| --- | --- |
| region_id, item, enabled | 상인회가 항목별로 켜고 끔(인원 · 방문 일시 · 성별·연령대). 이름 · 연락처 · 방문한 가게 목록은 끌 수 없고 항상 켜짐(11-24 (5)) |

### 예약

**RESERVATION (예약)** — FR-RSV, 05-policy 「예약」

| 필드 | 설명 |
| --- | --- |
| id, reservation_no | 예약번호는 비회원 조회에 씀(FR-AUTH-03) |
| store_id, customer_id | |
| start_at, party_size | |
| status | 신규·변경 성공 시 `confirmed`, 이후 `visited` 또는 `canceled`. 기존 `requested` 중 신규 대기는 `canceled`, 변경 대기는 원래 `confirmed`로 정리한다. 기존 데이터와 소비처 전환을 검증한 후 `requested` 등 불필요해진 상태를 제거한다 |
| cancel_reason | 외부 분류는 `customer_canceled` · `store_rejected` · `auto_canceled` 유지. 사장님 직접 취소와 휴업 취소는 가게 측 분류이며 원래 취소·거래 이력을 보존. 일반 미방문이 늦은 방문으로 바뀌면 현재 취소 사유를 지우는 기존 처리를 유지 |
| cancel_detail | 내부 `closure`로 휴업 최초·연장·일정 변경·실제 휴업 자동 취소를 구분. 운영 중단, 사장님 직접 취소, 일반 미방문은 NULL. 예약 응답 `cancelDetail`로 공개(12-04 최종). D30 마이그레이션 V202612051700으로 개발 main에 반영됐다. 늦은 방문 전환 때 취소 사유와 함께 지운다 |
| requested_at | 손님 신청 시각. 소개 예약 신청 마감(기준 가게 예약일 당일 종료) · 쿠폰 기한 판단 기준 |
| confirmed_at, visited_at, canceled_at | 신규 확정 시각과 방문·취소 시각. 즉시 변경 후 확정 시각의 계약은 기존 데이터·호출자와 대조해 D28 구현 PR에서 명시한다 |
| pending_start_at, pending_party_size | 전환 전 변경 대기의 목표 일시·인원. 종료 시 대기 값을 정리하고 원래 확정 예약을 보존한다. 즉시 변경에서는 대기 값을 만들지 않고 소비처 전환 후 불필요해진 필드를 정리한다 |
| deposit_amount, refund_amount | 기존 예약금과 환불 기록 정책. 사장님 직접 및 휴업 가게 측 취소는 100%, 일반 미방문은 0, 손님 직접 취소는 기존 기준. `refund_amount`는 손님 취소에 더해 가게 측 취소(사장님 확정·휴업·휴업 중 자동)의 실제 환불액을 기록한다. 0(돌려준 돈 없음)과 NULL(환불 기록 대상 아님·기록 없음)의 구분은 D30이 기존 관례로 확정한다. 거래·방문·확정 정산을 보존하며 휴업 전액 환불은 미처리 신고·늦은 방문 대상이 아님 |
| settlement_month | 정산 귀속 월(Asia/Seoul의 YYYY-MM), NULL 허용(D26). 신청·확정의 NULL은 조회 시 예약 시작 월을 사용한다. 수수료가 있으면 수수료 정산 월, 늦은 방문·방문 없이 취소한 예약은 해당 예약의 시작 월, 그 밖의 방문은 방문 처리 월을 사용한다. D28은 즉시 변경·취소에서도 이 계약을 유지한다 |
| visit_amount | 방문 처리 때 사장님이 넣은 결제 금액(쿠폰 할인 전) |
| delay_eta | 지연 입력 도착 시간. 비회원 파기 대상 |
| course_root_id | '다음 코스로 예약하기'로 만든 예약만 기준 가게 예약 id를 가짐(11-23 (5)) |
| course_proposal_id | '다음 코스로 예약하기'로 기준 가게 예약일 당일이 끝나기 전에 신청한 경우, 사용한 정식 코스 제안 id. 기준 예약 id는 `course_root_id` |
| sender_store_id | 보낸 가게 = 제안을 만든 기준 예약(`course_root_id`)의 가게. 소개 후보가 아니면 비움(05-policy 「소개 판정」) |

내 예약(G-04)의 KST 코스 날짜 범위와 방문 처리 대기 안내는 기존 start_at·status와 조회 시각에 기초한 화면 표시다. 코스 묶음은 course_root_id를 사용한다(12-06).

- 소개 후보: `course_proposal_id`가 있으면 소개 후보다. 신청 시각에, 신청 당시 기준 예약일로 판정한다. 뒤에 기준 예약일이 바뀌어도 이미 신청한 예약의 판정은 바뀌지 않는다(11-24 (2)).
- 소개 확정: 소개 후보 예약이 방문 처리되면 예약 건당 한 번 확정한다. 기준 가게 예약이 취소 · 거절되거나 방문하지 않았어도 보낸 가게는 그대로 둔다.
- 지도 추천 · 오늘의 코스 노출, 일반 예약, 쿠폰은 `course_proposal_id`를 채우지 않는다.
- 늦은 방문 처리: 상인회가 인정한 미처리 신고(VISIT_REPORT)가 있는 자동 취소 예약만 `status`를 취소 → 방문으로 바꿀 수 있다. 처리는 상인회만 하고(11-29 대리 처리, 11-30), 처리자 · 처리 시각 · 인정 근거를 남긴다(남길 칸은 D25에서 정함). 이때 `visit_amount`(인정 금액) · `visited_at`을 채우고 소개 판정 · 수수료가 방문 처리와 같이 진행된다(FR-STL-09, 11-25 (5)). 자동 취소 때 '적용 취소'된 COUPON은 `status`를 '예약에 적용됨'으로 되돌리고, `used_at`은 사장님 사용 확인 때 따로 채운다. `visit_amount`는 금액 신고로 정정해도 바꾸지 않는다(VISIT_AMOUNT_CORRECTION).
- 정산 귀속 월 채우기(12-01 (2)): 칸을 더할 때 이미 있는 예약은 수수료(REFERRAL_FEE)가 있으면 그 `settlement_month`, 늦은 방문 처리 예약(취소 사유가 지워지므로 '`status`가 방문이고 인정된 미처리 신고(VISIT_REPORT `type` 미처리 · `result` 인정)가 있음'으로 알아봄)과 취소 예약은 `start_at`의 달, 그 밖의 방문은 `visited_at`의 달로 채운다. 칸을 더한 뒤에도 기존 INSERT(가상 데이터 · 테스트 데이터)가 실패하지 않게 하는 호환 처리는 D26 범위이고, 가상 데이터가 값을 직접 넣는 수정은 E26이 D26 뒤에 한다.

기간 편집·직접 재개 이후 자동 취소에서 예약 당시의 영업 상태는 아래 「가게 비영업 구간」의 실제 구간으로 판단한다(12-04 최종). 구간이 없는 기존 행만 기존 상태 변경 시각 판정을 쓴다. 기존 가게 측 취소·전액 환불 및 늦은 방문 제한을 유지한다.

### 추천 기록

**STORE_CLICK (가게 클릭)** — FR-CRS-07

| 필드 | 설명 |
| --- | --- |
| visitor_id, store_id, clicked_at | |

**RECOMMENDATION_EXPOSURE (추천 노출)** — FR-CRS-07

| 필드 | 설명 |
| --- | --- |
| id, visitor_id | 로그인 전에도 기록. 손님은 VISITOR를 거쳐 잇는다 |
| display_id | 프론트가 추천 카드 묶음을 그릴 때마다 만드는 표시 ID(UUID). (방문자, 표시 ID, 추천 가게)당 1건 — 같은 표시의 재전송만 거르고, 다시 그린 노출은 모두 남긴다(개발 저장소 이슈 #120 E 요청) |
| base_store_id, recommended_store_id | 기준 가게 · 추천 가게 |
| rank, page | 순위, 리롤 몇 번째인지. `rank`는 E22(개발 저장소 #332) 배포부터 유형(배지) 안 순위이고, 그 전 행은 통합 순위다. 이전 행은 바꾸지 않는다(담당자 합의) |
| badge, reason_type | '방문 데이터 기반' / '지역 인기 가게', 문구 종류 |
| shown_at | 노출 시각 |

일반 지도 탐색 카드의 노출 · 리롤은 탐색 기록이다. 정식 카드는 COURSE_PROPOSAL의 조합당 기록을 사용하며 탐색 노출과 겹치지 않는다. 기존 행과 수락률의 데이터 원천은 유지한다(11-24 (2), 12-06).

**COURSE_PROPOSAL (정식 코스 제안)** — FR-STL-01, FR-ANL-06

| 필드 | 설명 |
| --- | --- |
| id | 제안 ID. 코스 예약의 `course_proposal_id`가 가리킨다 |
| base_reservation_id, recommended_store_id | 기준 예약 · 추천 가게. 이 조합당 1건(수락률 분모) |
| first_shown_at | 기준 가게 예약 신청 뒤 실제로 처음 표시한 시각. 리롤로 다시 표시돼도 새로 만들지 않음 |

**RECOMMENDATION_FEEDBACK (거절 · 리롤)** — FR-CRS-06

| 필드 | 설명 |
| --- | --- |
| exposure_id, type, created_at | 거절 · 리롤(사유는 받지 않음). 순위에는 쓰지 않음 |

**COURSE_PREVIEW_EVENT (오늘의 코스 노출 · 클릭)** — FR-CRS-07 · 11, 11-23 (8)

| 필드 | 설명 |
| --- | --- |
| visitor_id, type, created_at | 노출 · 클릭 |
| store_ids | 코스의 가게 3곳(순서대로) |
| day_type, time_band | 평일 · 주말, 시간대 구간 |

추천 노출(RECOMMENDATION_EXPOSURE)과 섞지 않는다. 탐색 기록이며 소개 판정과 수락률에 쓰지 않는다.

### 쿠폰

**COUPON_POLICY (쿠폰 행사)** — FR-CPN-01 · 11

| 필드 | 설명 |
| --- | --- |
| id, store_id | 행사마다 새 id. 진행 중인(stopped_at이 비어 있는) 행사는 가게당 하나. 중단한 뒤 새 행사를 만들 수 있음(11-25) |
| stopped_at | 사장님이 행사를 중단한 시각. 값이 있으면 새 발급만 멈추고 이미 받은 쿠폰은 기한까지 유지. 다시 켜거나 고칠 수 없음 |
| benefit_type | 정액 할인 · 정률 할인 · 서비스 제공. 처음 확정 뒤 변경 불가 |
| discount_amount | 정액 할인 금액 |
| discount_rate, max_discount_amount | 정률 할인율(정수 1 ~ 50%)과 최대 할인액(비우면 상한 없음) |
| valid_days | 쿠폰 예약 기한(1 ~ 30일, 기본 7일). 처음 확정 뒤 변경 불가 |
| confirmed_at | 처음 확정(저장)한 시각. 값이 있으면 benefit_type · discount_amount · discount_rate · max_discount_amount · valid_days · service_name · service_value · conditions · total_quantity를 바꿀 수 없음(11-25) |
| service_name, service_value | 서비스 내용과 환산 금액(쿠폰 비용 기록용) |
| conditions | 사장님이 정한 조건 |
| total_quantity, issued_count | 총수량과 발급 수. 동시 요청에도 넘지 않게 원자적으로 늘림(NFR-09) |

**ASSOCIATION_COUPON_EVENT (상인회 쿠폰 행사)** — FR-CPN-12 ~ 14, 11-25 (5)

| 필드 | 설명 |
| --- | --- |
| id, region_id | 상인회(권역)가 만든 행사 |
| benefit_type | 정액 할인 · 정률 할인 (서비스 제공 없음) |
| discount_amount | 정액 할인 금액 |
| discount_rate, max_discount_amount | 정률 할인율과 최대 할인액. 상인회 쿠폰은 정률 할인이면 최대 할인액 필수 |
| total_quantity, issued_count | 수량과 발급 수. 가게 쿠폰과 같이 동시 요청에도 넘지 않게 원자적으로 늘림 |
| eligible_store_scope, eligible_store_ids | 쓸 수 있는 가게: '모든 참여 가게' 또는 상인회가 고른 가게 목록 |
| issue_start_at, issue_end_at | 받을 수 있는 기간 |
| valid_start_at, valid_end_at | 쓸 수 있는 기간(유효기간). 예약 신청 시각으로 판단 |
| reserved_budget | 만들 때 공동 기금에서 잡아 둔 예산 = 수량 × 한 장 최대 할인액. 기금 잔액보다 크면 만들 수 없음 |
| confirmed_at, stopped_at | 확정 시각(값이 있으면 값 변경 불가)과 중단 시각(새 발급만 멈춤, 받은 쿠폰은 유효기간까지 유지) |

- 쓰지 않은 예산은 쓸 수 있는 기간이 끝날 때(`valid_end_at`) 기금으로 돌려준다(WALLET_TX '기금 예산 해제'). 중단한 행사(`stopped_at`)도 받은 쿠폰을 유효기간까지 쓰므로 같은 때 돌려준다(11-25 (5)).
- 남은 예산 = `reserved_budget` − 그 행사 쿠폰(예약에 적용됨 · 사용 완료)의 `discount_applied` 합계. 반환은 행사마다 따로 처리하고, 쿠폰 → 행사 순으로 잠근 뒤 합계를 읽는다(한 행사의 실패가 다른 행사를 막지 않음, 12-01 (2)).
- 반환 완료 시각은 `budget_released_at`에, 최초 반환액은 행사 단위 WALLET_TX에 남는다. 방문 전 적용분은 실제 할인액 기록이 없으면 한 장 최대 할인액으로 센다. `remainingBudget`은 API 계산값이고, `stoppable`·`issuable`은 서버 시계로 따로 계산한다. 반환 이후 예약별 차액 거래는 별도로 보존한다.
- 금액 정정으로 쿠폰 할인액이 바뀌면 COUPON `discount_applied`를 고친다. 반환 전이면 별도 쿠폰 할인 차액 거래 없이 반환 계산에 들어가고, 반환 뒤면 쿠폰 할인 차액만큼 WALLET_TX(공동 기금)를 남긴다. 소개 수수료 차액 거래는 별도로 기록한다. 정정 전후 할인액 · 예산 거래는 VISIT_AMOUNT_CORRECTION에 남긴다(12-01, 12-01 (2)).

**COUPON (발급된 쿠폰)** — FR-CPN-03 ~ 10, 13 · 14

| 필드 | 설명 |
| --- | --- |
| id, customer_id | 회원만 |
| issuer_kind | 가게 쿠폰 · 상인회 쿠폰 (11-25 (5) 추가). 상인회 쿠폰 할인은 공동 기금이 부담 |
| coupon_policy_id, target_store_id | 받은 쿠폰 행사와 혜택을 주는 가게. 가게 쿠폰만 채움 |
| association_event_id | 받은 상인회 쿠폰 행사. 상인회 쿠폰만 채움. 같은 행사 · 같은 회원은 1장 |
| source_base_store_id, source_exposure_id | 11-30 전 가게 쿠폰의 추천 기준 가게와 추천 노출(11-29에는 추천 카드를 거쳐 받았을 때만 채움). 11-30부터 새 쿠폰은 어느 화면에서 받든 비워 둔다(NULL, E23). 칸 · 외래 키와 과거 값은 그대로 두고, 이 값을 읽는 기능 · 지표는 없다(스키마 변경 없음) |
| downloaded_at, expires_at | 가게 쿠폰 만료 = 다운로드 + 가게가 정한 기간(valid_days) × 24시간. 상인회 쿠폰 만료 = 행사의 유효기간 끝(valid_end_at) |
| status | 다운로드됨 · 예약에 적용됨 · 사용 완료 · 기간 만료 · 적용 취소 |
| reservation_id | 현재 연결된 예약. 같은 쿠폰을 재사용하려면 이전 예약의 적용·할인·보정 기록을 보존한 뒤 활성 연결만 해제한다 |
| discount_applied | 실제로 깎은 금액(정액은 방문 금액까지, 정률은 1원 미만 버림 · 최대 할인액까지) |
| used_at | 사장님 사용 확인 시각 |
| budget_counted_amount | 상인회 행사 예산 반환 때 센 금액. 이전 예약에 필요한 기금 보정을 먼저 끝내고, 복원과 활성 연결 해제 뒤 NULL로 둔다 |

- 30일 제한은 같은 회원·같은 행사(`coupon_policy_id`)의 다운로드 기록을 기준으로 한다. 휴업·기간/공지 수정·재개는 제한을 해제하지 않는다. 운영 중단·최종 탈퇴는 실제 취소된 미사용 가게 쿠폰만 예외다. 보호된 예약·방문 쿠폰, 같은 행사의 다른 발급 이력과 총수량 제한을 보존한다. 취소 원인 식별 필드와 기존 행의 전환 방식은 C·E가 협의한다. 적용 이력은 아래 「쿠폰 적용 이력」을 따른다.

### 쿠폰 적용 이력 (E32)

`coupon.reservation_id`는 현재 활성 연결이고, 별도 적용 이력(후보 `coupon_application`: `coupon_id`, `reservation_id`, `applied_at`, `released_at`, `release_reason`)이 과거·현재 적용 사실을 보존한다. 새 적용 때 기록하고, 복원 때 기금 보정 뒤 해제 정보를 기록하며 행을 지우지 않는다. 기존 연결 쿠폰은 백필하되 확인할 수 없는 적용 시각을 만들지 않는다. 쿠폰 지표의 예약 적용 수는 이력이 있는 고유 쿠폰 수다. 정확한 키·FK·유일성·타입·nullable은 MySQL·TiDB 호환성을 검토해 E32에서 정한다([12-04 최종 구현 계약](reviews/contract-2026-12-04-closure-final.md) 8장).

### 가게 비영업 구간

가게와 연결된 별도 구간에 UTC `[start_at,end_at)`와 `type=paused 또는 closed`를 둔다. 미래 등록 때 시작일 KST 00:00부터 열린 행을 만들고, 당일은 가게 잠금 뒤 Clock을 쓴다. 발효 후 시작은 보존하고 실제 재개에서 끝을 한 번 기록한다. 예정 종료일은 실제 끝과 별개다. 승인·탈퇴 신청의 실제 현재 paused/closed만 기존 변경 시각으로 백필하며 최종 탈퇴·근거가 없는 과거는 생성하지 않는다. TiDB 제약에만 의존하지 않고 가게 행 잠금과 재검증으로 열린 행·겹침을 방지한다. [12-04 최종 결정](reviews/decision-meeting-2026-12-04-closure-final.md)

### 가상 잔액 · 수수료 · 정산

**WALLET (가상 잔액)** — FR-STL-06

| 필드 | 설명 |
| --- | --- |
| id, owner_type, owner_id | 회원 손님 · 가게 · 상인회 기금. 비회원은 지갑이 없음 |
| balance | 가게는 마이너스 가능(수수료 차감, 11-25 (4)). 회원 손님과 상인회 기금은 마이너스 불가(기금은 11-25 (5)) |

**WALLET_TX (거래 내역)** — FR-RSV-08, FR-STL-02

| 필드 | 설명 |
| --- | --- |
| id, wallet_id | 비회원 예약금은 지갑 없이 `guest_phone`으로 기록 |
| guest_phone | 비회원 가상 납부 · 환불 기록용 |
| type | 충전(회원 · 가게) · 예약금 납부 · 예약금 환불 · 소개 수수료 차감 · 기금 입금. 11-25 (5)에 새 값 추가: 기금 예산 잡기 · 기금 예산 해제(상인회 쿠폰 행사), 수수료 차액 차감 · 수수료 차액 기금 입금(금액 정정). 11-27 (2)에 추가: 수수료 차액 기금 출금 · 수수료 차액 가게 환급(정정으로 수수료가 줄 때) |
| amount, reservation_id, created_at | |

**REFERRAL_FEE (소개 수수료)** — FR-STL-02 ~ 05

| 필드 | 설명 |
| --- | --- |
| reservation_id | 소개 예약. 방문 처리 때 생성 |
| receiving_store_id, sender_store_id | 낸 가게, 보낸 가게(제안을 만든 기준 예약의 가게) |
| visit_amount, coupon_discount, fee_base | 결제 금액, 쿠폰 할인, 수수료 계산 금액(할인 후) |
| fee_rate, fee_amount | 생성 시점의 수수료율과 금액 |
| coupon_cost | 쿠폰 비용(정액 · 정률로 실제로 깎은 금액 또는 서비스 환산 금액). 수수료와 따로 기록. 상인회 쿠폰이면 공동 기금 부담(11-25 (5)) |
| settlement_month, settlement_id | 방문 처리된 달. 늦은 방문 처리는 예약 시작 달(11-29, 12-01). RESERVATION 정산 귀속 월과 같은 값 |

**VISIT_REPORT (방문 금액 · 미처리 신고)** — FR-STL-08, 11-25 (5)

| 필드 | 설명 |
| --- | --- |
| id, reservation_id, customer_id | 신고한 회원과 그 예약 |
| type | 금액(amount) · 미처리(not_processed). 미처리는 자동 취소된 예약만 |
| claimed_amount | 금액 신고에서 회원이 말한 금액(선택). 11-29부터 손님에게 금액을 받지 않으므로 새 신고에는 채우지 않는다. 칸을 지울지는 C24 · D25에서 정함 |
| status | 접수(`received`) → 사장님 확인 요청(`owner_check_requested`) → 조치 대기(`action_pending`) 또는 완료(`done`). 조치가 필요한 인정 신고는 정정 · 늦은 방문 처리가 성공하면 완료로 바뀌고, 실패하면 조치 대기에서 다시 처리한다 |
| result, handled_at | 상인회가 기록한 결과(인정 · 불인정, 11-25 (5)의 맞음 · 아님)와 처리 시각 |
| 사장님 답변, `owner_evidence` | 사장님 답변과 별도 칸에 저장하는 텍스트 확인 근거(API `ownerEvidence`) |
| accepted_amount | 상인회가 정한 쿠폰 할인 전 방문 금액. 금액 정정 · 늦은 방문 처리에 씀. 금액 신고에서 지금 방문 금액과 같으면 정정 없이 신고를 끝낸다. 회원의 내 신고에도 보인다(11-30) |
| action_completed_at | 인정된 신고의 정정 · 늦은 방문 처리가 성공한 시각 |
| (12-01 (2) 추가 예정) 상인회 판단 근거 | 상인회가 판정할 때 적은 근거(텍스트, 최대 1,000자). 인정 · 불인정 모두 필수지만 이 기록 전에 판정한 신고 때문에 NULL 허용. 필수 · 길이 검증은 서버(API)가 한다. 상인회만 본다(API `associationReason`). 마이그레이션은 D26 ①, API는 C25 ① |
| created_at | 신고 시각. 그 예약의 정산 귀속 월(RESERVATION) 월 정산(SETTLEMENT)이 확정됐으면 만들 수 없음(최종 탈퇴한 가게의 예약은 모든 달이 확정된 뒤라 이 경우에 든다, 11-30, 12-01) |

- 상인회 응답에는 예약 정보(가게 · 예약 번호 · 방문 일시 · 사장님이 넣은 금액 · 사장님 답변 · 확인 근거)만 담고, 손님 이름 · 연락처는 담지 않는다(NFR-03, 11-25 (5), 11-29).
- 사장님 확인 근거 · 인정 금액 · 조치 완료 시각과 상태 전이는 [개발 PR #384](https://github.com/Leave-421/alley-crm/pull/384) · [#402](https://github.com/Leave-421/alley-crm/pull/402)에 반영됐다.

**VISIT_AMOUNT_CORRECTION (방문 금액 정정)** — FR-STL-09, 11-25 (5)

| 필드 | 설명 |
| --- | --- |
| id, reservation_id, report_id | 인정된 금액 신고에 묶임 |
| original_amount, corrected_amount | 원래 방문 금액과 정정 금액. 원래 RESERVATION · REFERRAL_FEE 기록은 그대로 |
| fee_difference, wallet_tx_id | 수수료 차액과 그 추가 거래 |
| settlement_month | 그 예약의 정산 귀속 월(RESERVATION, 12-01) |
| created_at | 정정 시각 |
| (12-01 (2) 추가 예정) 정정 전후 쿠폰 할인액 · 예산 거래 | 상인회 쿠폰을 쓴 예약이면 정정 전후 할인액과, 행사 예산 반환 뒤 정정이면 할인 차액을 넣거나 뺀 WALLET_TX. 신고 한 건에 정정 한 번(`report_id` 유일)이라 예산 거래도 한 번만 생긴다. 칸 이름 · 거래 종류(기존 기금 예산 잡기 · 해제를 다시 쓸지 포함)는 D27에서 정함. 가게 쿠폰 기록은 바꾸지 않음 |
| (11-29 추가 예정) 처리자 | 정정한 계정(상인회 대리 처리 또는 사장님). 인정 근거는 report_id로 찾는다. 칸은 D25에서 정함 |

**SETTLEMENT (월 정산)** — FR-STL-05

| 필드 | 설명 |
| --- | --- |
| id, region_id, month | |
| status, confirmed_at | 집계됨 · 확정. 그 달에 처리 완료가 아닌 VISIT_REPORT(판정 전, 인정 후 조치 미완료 포함)가 있으면 확정할 수 없음(11-25 (5), 11-29). 확정은 다음 달 8일 00:00(Asia/Seoul)부터. 확정된 달의 예약에는 신고 · 정정 · 늦은 방문 처리를 만들지 않음(11-29) |

### 알림 · 설정 · 공공데이터

**NOTIFICATION (알림)** — FR-NTF

| 필드 | 설명 |
| --- | --- |
| id, recipient_type, recipient_id | 회원 계정, 사장님 계정, 또는 비회원 예약(비회원 예약 조회에서 봄) |
| type, payload, created_at, read_at | 새 확정 예약 · 변경 완료 · 취소(사장님 직접 취소는 사유를 손님에게 안내. DTO와 기존 이벤트 호환은 D28), 리마인드, 지연 입력, 다음 가게 추천, 쿠폰 상태, 방문 금액 · 상인회 쿠폰 행사(11-25 (5)), 신고 판정 결과 · 조치 완료(`visit_report_updated`, 회원, 11-30) 등 |

**SETTING (설정값)** — NFR-04

| 필드 | 설명 |
| --- | --- |
| region_id, key, value | 수수료율, 기간, 추천 가중치 등. 목록은 05-policy 「설정값」 |

**PUBLIC_STAT (공공데이터 통계)** — FR-CRS-04, NFR-10

| 필드 | 설명 |
| --- | --- |
| kind | 매력도 · CLQ · 시간대(요일 포함) · 성별·연령대 비중 |
| category_from, category_to, slot, gender, age_group, value | 업종 단위 값. 가게 단위가 아님 |
| source, period | 출처와 기준 기간(화면에 표시) |

## 데이터 출처 구분

외부 공개 통계 · 시연용 가상 데이터 · 실제 운영 데이터를 나눠 관리한다(NFR-10). 원천 기록(손님, 예약, 노출, 쿠폰, 거래)에는 출처 값을 두고, 화면에 시연 데이터임을 표시한다.

## 계산해서 보여주는 값

저장하지 않고 원천 기록에서 계산한다. 성능 때문에 미리 계산해 두더라도 원천에서 다시 만들 수 있어야 한다.

| 값 | 원천 | 정의 |
| --- | --- | --- |
| 이동 | RESERVATION(방문) | 같은 손님이 같은 날 연달아 방문 처리된 두 가게 |
| 같이 간 비율, 기대 대비 비율 | 이동, RESERVATION(방문) | 05-policy 「다음 방문 추천」 |
| 오늘의 코스 | RESERVATION(방문) | 같은 손님이 같은 날 이어서 방문 처리된 세 가게. 05-policy 「오늘의 코스」 |
| 손님 등급 | CUSTOMER_CARD | 05-policy 「손님 등급」 |
| 세그먼트 | RESERVATION(방문) | 손님이 이용한 전체 가게 중 특정 가게를 이용한 비율 |
| 수락 | COURSE_PROPOSAL, RESERVATION(소개 + 방문) | 정식 코스 제안 중 소개가 확정된 제안. 분모는 COURSE_PROPOSAL 건수, 0이면 표시하지 않음 |
| 수락률 · 재방문율 · 취소율 · 쿠폰 지표 | 위 기록들 | 03-requirements FR-ANL-06 · 07 · 09 |

## 가상 데이터 생성

같은 원천 데이터에서 순서대로 만든다(NFR-08). 앞 단계 결과만 보고 다음 단계를 만들고, 지표를 직접 만들어 넣지 않는다.

순서는 v1 결정 정리 「지표와 가상 데이터」의 생성 순서를 따른다.

1. 권역 · 가게 15곳 (업종 구성은 11-26 확정, 공공데이터 참고)
2. 가상 손님 (회원 · 비회원, 성별 · 연령대. 손님 수는 미결)
3. 예약 (학기 중 9~11월, 실제와 비슷한 시간 분포, 금요일 저녁 주점 집중 패턴)
4. 일부 취소 (10% 안팎, 하루 전 취소 · 당일 취소, 사유 포함)
5. 방문 처리 (방문 금액 생성)
6. 같은 날 연속 방문 (20대 이하 카페 → 디저트 패턴. 연령대 값은 '20대 이하' 구간 그대로, 12-01 (2). 오늘의 코스가 보이도록 3곳 이어 방문도 포함)
7. 이동 통계
8. 추천 결과 (05-policy 「다음 방문 추천」 계산)
9. 추천 노출 · 정식 코스 제안 · 예약 전환 (제안 표시 시각은 기준 가게 예약 신청 뒤, 코스 예약 신청보다 앞서게 만들고, 방문자 ID를 붙임)
10. 소개 판정 · 수수료 · 월 정산
11. 대시보드 지표 계산 (코스 추천 이용자의 재방문율 패턴은 시뮬레이션임을 밝힘)

쿠폰 시연 사례(다운로드, 기한 만료, 30일 대기, 적용, 사용 완료, 추천 경유 여부와 관계없이 같은 회원 · 같은 대상 가게 · 같은 행사의 반복 발급 제한)도 같은 원천에 포함한다(11-30).

## 남은 것

- 가상 손님 수 (NFR-07)
- 컬럼 이름 · 타입 · 인덱스는 개발 저장소 계약 문서에서 정한다.
