# 2026-12-02 (2) · 예약 대기 전환과 사장님 취소, 행사 알림 저장

[12/2 1차 결정](decision-meeting-2026-12-02.md)의 후속이다. 예약 정책을 확정하고 E27의 기술 검토 범위를 정리한다. 분석 기준은 개발 [`dea4b104`](https://github.com/Leave-421/alley-crm/commit/dea4b104865a400e7321761e80a30a1e3bed9521)이다.

## 확정한 예약 정책

| 항목 | 결정 |
| --- | --- |
| 신규·변경 | 회원·비회원은 기존 가용성·권한·변경 마감 조건을 충족하면 즉시 확정한다. 새 승인 대기는 만들지 않는다. 변경 실패 시 원래 예약·예약금·쿠폰·슬롯을 유지한다. |
| 기존 신규 대기 | 예약 행을 보존한 채 안전하게 취소한다. 예약금 환불과 쿠폰 적용 취소·복원은 기존 가게 측 정책을 재사용한다. 방문·취소·정산·거래 이력을 보존한다. |
| 기존 변경 대기 | 대기 요청을 종료하고 원래 확정 예약·일시·인원·예약금·쿠폰을 보존한다. 신규·변경 대기 사례는 시드에서 제거한다. |
| 사장님 직접 취소 | 자신의 가게에 속하고 방문 처리되지 않은 확정 예약만 시작 전까지 가능하다. 시작 시각부터, 방문 완료·이미 취소된 건은 직접 취소를 차단한다. 사유를 필수로 받아 사유와 처리 이력을 보존하고 손님에게 취소 사실·사유를 알린다. |
| 취소 효과 | 예약금 100% 환불과 기존 가게 측 쿠폰 적용 취소·복원, 해당 상인회 쿠폰의 공동기금 예산 처리를 적용한다. 상태·거래·쿠폰·기금이 함께 처리되고, 중복 취소·환불·쿠폰 처리를 막는다. 성공 뒤 슬롯 가용성을 갱신한다. |
| 제거·유지 | 기존 대기 데이터 정리와 소비처 전환 후 `requested` 등 불필요한 상태, 승인·거절 버튼과 API, 신규·변경 대기 자동 거절을 제거한다. 미방문·휴업 자동 취소, 쿠폰 만료·예산 반환·정산 관련 작업과 예약 시작 이후의 기존 신고·상인회 대리 처리 정책을 유지한다. 과거 이력은 보존한다. |

세부 배포 순서, 취소 사유 코드·입력 사유 저장과 알림 DTO의 호환 방식은 D28 구현에서 정한다. 현재 [`ReservationStateService.reject()`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/reservation/ReservationStateService.java#L147)는 `requested` 전용이다. [`DepositRefundListener`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/reservation/DepositRefundListener.java#L32)는 `store_rejected`로 전액 환불하고, [취소 알림 리스너](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/notification/ReservationNotificationListener.java#L67)는 같은 코드에 거절 유형과 코스 ID를 넣는다. 확정 예약 취소를 추가할 때 환불·쿠폰·기금 재사용과 함께 손님 취소 메시지·입력 사유·집계의 호환을 확인한다. 기존 [`CouponCancelListener`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/coupon/service/CouponCancelListener.java#L29)는 취소 시 적용 취소, 늦은 방문 시 조건에 따라 복원한다. 복원은 그 기존 의미를 따른다.

## 이슈와 개별 검증

- [D28 #460](https://github.com/Leave-421/alley-crm/issues/460)은 대기 데이터 두 유형을 보존 규칙대로 전환하고, 시작 직전과 시작 시각, 자기 가게와 타 가게, 사유 누락, 방문 완료·이미 취소, 실패 롤백을 검증한다. 동시에 요청하거나 재시도해도 상태·환불·쿠폰·기금 효과와 커밋 후 알림이 한 번만 반영돼야 한다. 시드와 스케줄러 회귀를 포함한다. A·B는 화면, C는 알림·집계, E는 쿠폰·추천·시드를 협업한다.
- [D29 #461](https://github.com/Leave-421/alley-crm/issues/461)은 신규·즉시 변경·사장님/손님 취소의 슬롯 경합과 중복 취소·환불·쿠폰 적용 취소/복원·기금 중복을 커밋 결과로 검증한다. [개발 PR #463](https://github.com/Leave-421/alley-crm/pull/463)의 현행 재현과 준비된 동시성 테스트를 참고한다. 기준선은 병렬, 최종 인수는 D28 머지 후다.
- [E27 #462](https://github.com/Leave-421/alley-crm/issues/462)는 E가 C와 독립적으로 진행한다. 최적화 대상은 **회원 행사 알림 행 저장**이다. 실쿠폰은 회원이 직접 요청할 때 개별 선착순 발급하며 행사당 한 장·수량·동시성 제어를 유지한다. 공동기금 확보·반환, 기존 쿠폰 적용·복원, 추천·소개를 회귀 검증한다.

## E27 현재 코드와 일괄 저장

| 경로 | 코드 및 동작 |
| --- | --- |
| 행사 | [`AssociationCouponEventService.create()`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/coupon/service/AssociationCouponEventService.java#L60)는 행사·예산 트랜잭션에서 `AssociationCouponOpenedEvent`를 발행한다. |
| 대상·실행 | [`AssociationCouponNotificationListener.onOpened()`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/notification/AssociationCouponNotificationListener.java#L22)는 기본 `AFTER_COMMIT`의 `@TransactionalEventListener`와 `REQUIRES_NEW`다. [`AccountRepository.findIdsByRole()`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/account/AccountRepository.java#L18)로 `customer` 역할 전체의 ID를 조회한다. 개발 main의 백엔드 소스·설정에서 `@Async`, `@EnableAsync`, 사용자 정의 Executor·이벤트 멀티캐스터 설정은 확인되지 않았다. 이 경로는 행사 커밋 이후에도 요청 스레드에서 동기로 실행된다. |
| 저장·전달 | [`NotificationService.insert()`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/notification/NotificationService.java#L161)는 회원별 INSERT와 `LAST_INSERT_ID()`를 각 1회 실행하고 실제 ID를 담은 저장 이벤트를 발행한다. [스키마](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/resources/db/migration/V202611241805__create_notification.sql)는 `AUTO_INCREMENT`이며 행사·회원의 중복을 막는 전용 고유 키는 없다. [사장님 SSE](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/notification/OwnerNotificationStream.java#L48)는 알림 커밋 후 이벤트를 읽는다. [구독 API](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/notification/NotificationController.java#L42)는 사장님 전용이고 회원은 알림함으로 조회한다. |
| 실제 쿠폰 발급 | [`AssociationCouponOfferService.claim()`](https://github.com/Leave-421/alley-crm/blob/dea4b104865a400e7321761e80a30a1e3bed9521/backend/src/main/java/com/alleycrm/coupon/service/AssociationCouponOfferService.java#L65)이 유효 기간·중단·수량을 조건부 UPDATE로 확인하고 회원당 한 장을 제약조건으로 지킨다. |

`AFTER_COMMIT`은 실행 **시점**을 지정한다. 요청 스레드에서 벗어나려면 별도 실행 방식이 필요하다. 현행에서는 행사 생성과 알림 저장이 별도 트랜잭션이므로, 알림 저장이 실패하면 이미 커밋된 행사·예산은 남는다. 일괄 저장도 알림 트랜잭션 전체의 원자성을 검증한다. [Spring 트랜잭션 이벤트](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html) · [Spring 이벤트 실행기](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/SimpleApplicationEventMulticaster.html)

| 저장 후보 | 장점 | 비용·검증 항목 |
| --- | --- | --- |
| 현행 `JdbcTemplate` 건별 INSERT | 생성 키와 건별 이벤트를 바로 얻을 수 있고 기준선으로 재현하기 쉽다. | 회원 ID 목록 조회, 회원당 INSERT+ID 조회, JSON 직렬화와 이벤트 호출이 반복된다. |
| `JdbcTemplate.batchUpdate` | 준비된 SQL·바인딩과 기존 서비스 구조를 활용하고 청크 크기를 제어하기 쉽다. | JDBC 배치 호출 수와 DB 명령 수·왕복은 별개다. Connector/J 설정·버전, 실제 전송, 생성 키의 건별 매핑, 드라이버·TiDB 차이와 트랜잭션 전체 롤백을 확인한다. |
| 다중 행 INSERT | VALUES로 한 SQL에 여러 명을 넣어 ID 목록을 가져오는 방식에서도 DB 명령을 줄일 수 있다. | 파라미터·패킷·메모리와 청크 크기를 관리한다. 연속 ID를 가정하지 않고 생성 키 필요 여부를 확인한다. |
| `INSERT … SELECT` | 같은 payload를 `account.role = customer` 대상에 저장하므로 ID 집합을 애플리케이션으로 가져오지 않는 후보이다. | 대상 집합의 조회 시점, 인덱스·잠금, JSON·시각 바인딩, 저장 건수와 중복 방지, 키/이벤트 사용처를 MySQL·TiDB에서 확인한다. |

현재 회원 행사 알림이 알림함 저장만으로 계약을 충족하는지 C와 먼저 확인한다. 조회 계약과 저장 이벤트의 생성 키가 이 경로에 불필요하다면 `INSERT … SELECT`를 우선 실험하고 `batchUpdate`와 다중 행 INSERT를 비교한다. 기존 사장님·단건 알림의 이벤트와 실제 생성 키 계약은 유지 대상으로 검증한다. 최종 방식은 SQL·JDBC 실행, DB 왕복, 동일 조건 실측 및 복잡도를 근거로 선택한다. [MySQL Connector/J 배치 설정](https://dev.mysql.com/doc/connector-j/en/connector-j-connp-props-performance-extensions.html) · [TiDB JDBC 배치 가이드](https://docs.pingcap.com/developer/dev-guide-connection-parameters/)

## 비동기 검토는 보류

A안은 요청 스레드의 기존 커밋 후 처리에서 일괄 저장한다. B안은 행사 커밋 뒤 별도 스레드에 일을 넘기고 같은 일괄 저장을 사용한다. **기본 구현·인수는 A안 기준이며 B안은 강사님 확인 후 검토한다.**

| 비교 항목 | A안 · 기존 실행 + 일괄 저장 | B안 · 커밋 후 별도 스레드 + 일괄 저장 |
| --- | --- | --- |
| API 시간·전체 완료 | API가 저장 종료까지 기다리는 구간이 있어 일괄 저장으로 두 시간 모두 개선될 수 있다. | API 대기 일부를 분리할 수 있지만 전체 저장에는 큐 대기가 추가되고 p95는 실측이 필요하다. |
| DB·트랜잭션 | 행사와 알림의 분리 트랜잭션을 재사용한다. 같은 저장 구현이면 SQL 비용은 배치 크기와 대상 수가 좌우한다. | 워커가 별도 트랜잭션을 열고 알림 전체 롤백을 보장해야 한다. 워커 동시성이 높아지면 커넥션 풀·DB 경합이 커질 수 있다. |
| 실패·종료·재시도 | 개발 코드에 행사별 영속 재시도는 확인되지 않았다. 행사 커밋 뒤 실패·종료 시 알림이 유실될 수 있어 재처리 보장 범위를 정해야 한다. | 큐 대기 중 종료·재시작, 포화·거절, 중복 실행이 추가된다. `@Async`만으로 유실 방지·재처리가 보장되지 않는다. 필요하면 DB 작업 기록 또는 재처리 방식, 행사·회원 중복 방지와 관측을 설계한다. |
| 스레드·큐·운영 부담 | 새 워커나 큐를 운영하지 않고 Spring 커밋 후 리스너를 재사용한다. 구현 및 운영 부담이 낮다. | 풀 크기·큐 용량·거절·종료 정책과 실패·재시도·운영 지표를 추가로 설계한다. 새 브로커 도입은 전제로 두지 않는다. |
| 행사 중단·마감 경합 | 행사 커밋과 알림 저장 사이에도 중단·마감 가능성이 있어 기존 카드/발급 상태를 대조한다. | 지연이 커지면 회원이 뒤늦게 알림을 보고 이미 마감된 카드에 들어갈 수 있다. 알림 대상·시점과 중단·마감 처리 기준이 필요하며 선착순 정합성은 실제 발급 요청 경로에서 유지된다. |

- **강사님에게 확인할 질문**은 일괄 저장만으로 피드백 범위를 충족하는지, API 응답과 알림 완료 중 우선 목표가 무엇인지, 비동기가 필요하다면 허용 지연·서버 재시작·유실·재시도의 요구 수준과 발표 검증 범위가 무엇인지다.
- **C와 협의할 항목**은 전체 회원의 대상 스냅샷·노출 시점, 생성 키·저장 이벤트 소비와 사장님 SSE 회귀, 두 트랜잭션의 실패 처리, 필요 시 재처리·중복 방지 및 중단·마감 시 카드 표시다. 현행 코드는 행사 생성 커밋 때 알림을 만들지만, 1차 명세는 받을 수 있는 기간에 카드가 뜬다고 적었다. 사전 시작 행사에서 저장·노출·발급 가능 시각을 구분해 확인한다.
- **E27 기본 성능 비교**는 기존 동기+개별 저장 대 기존 동기+일괄 저장이다. 비동기가 확정된 경우에만 동기/비동기 × 개별/일괄의 4가지 조합과 큐 포화·종료·실패·재시도·중복을 추가한다. 회원 100·1,000·10,000명으로 동일 환경에서 반복하며 API 응답과 전체 알림 저장 완료 시간, 평균·p95, 처리량, SQL/JDBC 호출, 저장/누락/중복 및 필요시 메모리·CPU를 각각 본다. 실제 측정 결과로 비교한다.
- **필수 회귀**는 행사 롤백 시 알림 없음, 알림 저장 실패 시 부분 반영 없음, 알림함·사장님 SSE, 선착순 발급·공동기금·기존 쿠폰이다. 전체 통합 테스트는 [1차 검증 계획](decision-meeting-2026-12-02.md#전체-통합-테스트)에 신규/변경 대기 정리, 시작 전 사장님 취소와 전액 환불, 중복 부수 효과 방지, 회원 행사 알림 일괄 저장을 추가한다.
