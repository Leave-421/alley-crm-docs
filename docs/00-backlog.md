# 이슈 백로그 · 분배안

> 상태: 2026-11-24. 담당 A ~ E를 실제 팀원에게 이었다: **A=@hhy0123 · B=@skinopero**(프론트), **C=@Choyeonik · D=@FG-Kaki · E=@JHee0209**(백엔드). 개발 저장소 이슈는 라벨 `owner:A` ~ `owner:E`와 Assignee가 같다. 리뷰 요청은 개발 저장소 `.github/CODEOWNERS`가 경로별로 보낸다.
> 기준: 화면은 [`07-screens.md`](07-screens.md), 서버 동작은 [`04-features.md`](04-features.md), 요구사항은 [`03-requirements.md`](03-requirements.md).
> 초벌이다. 작업하다 생기는 이슈는 같은 원칙으로 더한다. 기술 · 운영 결정은 [11-23 (9)](reviews/decision-meeting-2026-11-23-9.md), 기술 구성은 [`ARCHITECTURE.md`](ARCHITECTURE.md).

## 분배 원칙

1. 프론트 2명(A · B), 백엔드 3명(C · D · E).
2. **이슈 하나 = PR 하나 = 반나절 ~ 하루.** 하루를 넘길 것 같으면 쪼갠다. 예외로 12-01 (2) 신규 이슈 중 단계가 있는 것(B31 · C25 · D26 · D27)은 한 이슈에 PR을 여러 개 잇는다. 중간 PR은 `Refs #이슈번호`로만 잇고 닫는 키워드(`Closes` · `Fixes` 등)를 쓰지 않아, 그 이슈의 인수 조건을 모두 채우기 전에는 이슈가 자동으로 닫히지 않게 한다. 마지막 PR이나 담당자가 인수 조건을 확인한 뒤 닫는다.
3. 작업량을 비슷하게 맞춘다. 이슈 수가 아니라 무게로 본다(추천 계산, 가상 데이터 생성은 무거움).
4. 맡은 범위가 겹치지 않게 한다. 한 테이블 · 한 화면 · 한 공용 컴포넌트는 한 사람이 만든다. 다른 사람은 그것을 **쓰기만** 한다.
5. 선행 이슈(다른 이슈를 막는 것)를 한 사람에게 몰지 않는다. 1단계 선행은 사람마다 1 ~ 2개.

## 이슈 하나에 들어가는 것

- 프론트 화면 이슈: 07-screens 해당 절의 '꼭 있어야 할 것' 중 이 이슈 몫을 체크리스트로, 본문에 「목업과 다른 점」(07-screens 「확정 목업」, 각 화면 절의 「목업과 다른 점」 행).
- 백엔드 이슈: 해당 API 계약(개발 저장소 `CONTRACTS_API.md`)과 04-features 인수 조건 테스트. 테스트는 이슈를 따로 만들지 않고 각 이슈의 완료 조건에 넣는다.
- **요구사항 문장은 옮겨 적지 않는다.** 본문에는 문서 링크와 요구사항 · 화면 ID만 두고, 직접 적는 것은 체크리스트와 「목업과 다른 점」뿐이다. 요구사항이 바뀌면 문서만 고치고, 바뀐 ID로 이슈를 찾아(`gh issue list --search "FR-RSV-11"`) 체크리스트만 고친다.

## 누가 무엇을

| 담당 | 범위 | 이슈 수 | 무게 |
| --- | --- | --- | --- |
| A (프론트, @hhy0123) | 손님 화면, 골목 3D 스크롤 공용 컴포넌트와 지도를 쓰는 화면(손님 흐름 · 방문 흐름), 알림함 UI(손님 · 사장님 공용), 사장님 · 상인회 조회 화면 일부(예약 상세 · 건별 수수료 · 기금 적립 내역, 11-24 (5) 균형용) | 37 (기준 35 + 2) | 보드는 일러스트 기반(풀 3D 엔진 아님)이라 보통 |
| B (프론트, @skinopero) | 프론트 기반(설정 · 라우팅 · 공통 UI · API 클라이언트), 로그인 · 가입, 사장님 · 상인회 화면(지도 화면 제외), 시연 도구 | 35 (기준 33 + 2) | 화면은 많지만 표 · 지표 위주 |
| C (백엔드, @Choyeonik) | 백엔드 기반, 계정 · 가게 · 손님, 알림, 분석 | 27 (여유 4) | 영역은 넓고 계산은 가벼움 |
| D (백엔드, @FG-Kaki) | DB 기반 · 설정값 · 서버 시계, 예약, 가상 잔액, 수수료 · 정산 | 31 (여유 3) | 상태 규칙이 많음 |
| E (백엔드, @JHee0209) | 공공데이터 · 시드, 추천, 쿠폰, 소개 판정, 가상 데이터 생성 | 33 (기준 32 + 1) | 추천 계산 · 데이터 생성이 무거움 |

기준 백로그 158개(11-25 (5)로 14개 추가: A30 · A31 · B27 ~ B29 · C23 · D20 ~ D24 · E18 ~ E20, 개발 저장소 #159 ~ #172. 11-29로 7개 추가: A32 · A33 · B30 · C24 · D25 · E21 · E22, 개발 저장소 #330 ~ #336. 11-30으로 2개 추가: E23 · E24, 개발 저장소 #361 · #403. 공통 문서 · 계약 정합성 Task #329는 백로그 ID 없이 관리. 12-01 (2)로 6개 추가: B31 · C25 · D26 · D27 · E25 · E26, 개발 저장소 #428 ~ #433. 같은 결정으로 바뀐 기존 이슈 #401(C7 후속 2) · #108(E17) · #329는 본문을 고쳐 반영. 12-02로 3개 추가: D28 · D29 · E27, 개발 저장소 #460 ~ #462). 12-04 최종 계약으로 E32 한 건 추가, 개발 저장소 [#534](https://github.com/Leave-421/alley-crm/issues/534). 겹치는 곳은 '쓰기만' 한다.

12-04 [영업 상태·쿠폰 정책 보완안](reviews/policy-supplement-2026-12-04-store-closure-coupons.md)으로 A34 · B32 · B33 · C26 · D30 · D31 · E28 · E29 · E30을 추가했다. D31과 E29는 독립 작업이며 B33은 E29 계약을 받는다. C26의 공통 계약은 D·E와 먼저 합의하고, A34·B32는 C26·D30의 계약을 받는다. 미결 정책에 닿는 구현은 합의 뒤 시작한다. E30은 추천과 시드 반영의 시작 시점을 나눈다.

12-04 [시드 기반 대표 메뉴·사진 조회 결정](reviews/policy-supplement-2026-12-04-seeded-featured-items.md)으로 A35 · C27 · E31을 추가했다. C27이 E와 데이터·API·정적 이미지 계약을 합의한 뒤 A35 화면과 E31 데이터 준비를 병렬로 진행한다. 최종 시드 적재는 관련 구현 반영 이후다. 사장님 메뉴 관리와 사진 업로드는 후속 범위다.

- 3D 보드를 쓰는 화면(손님 지도, 손님 흐름, 방문 흐름)은 모두 A가 만든다. B는 사장님 · 상인회 메뉴에 붙이기만 한다(FR-MAP-02).
- 알림함 UI는 A가 손님 · 사장님 둘 다 만들고, B는 메뉴에 붙이기만 한다.
- 쿠폰 적용(E)은 D의 예약 API를 호출하고, D는 쿠폰 테이블을 직접 고치지 않는다.
- 소개 판정(E)은 코스 예약의 제안 ID · 기준 예약 ID(D)와 방문 처리(D)를 읽고, 수수료(D)는 소개 판정 결과를 읽는다.
- 분석(C)은 D · E의 테이블을 읽기만 한다.

## 12-06 최종 추가 작업

A는 #493의 기존 담당을 유지하고 G-01·02·03·05·13 등의 손님 경로와 #509를 작성한다. B는 G-04의 휴업 공지, 취소 상세와 실제 환불액을 맡아 #493 완료 조건에 함께 넣는다. [#554](https://github.com/Leave-421/alley-crm/pull/554)(대표 메뉴) → [#555](https://github.com/Leave-421/alley-crm/pull/555)(휴업·취소·환불) → [#557](https://github.com/Leave-421/alley-crm/pull/557)(도보 문구) 순으로 main에 머지됐다. B는 #555와 #557 변경을 인수한 G-04에서 개발한다. [도보 문구 #556](https://github.com/Leave-421/alley-crm/issues/556)은 기존 공통 작업으로 관리하며 별도 백로그 ID를 붙이지 않는다. #494는 #545 머지 후 #553에서 실제 연동과 네트워크 복구 경로를 인수하며, #546은 머지 후 회귀 대상이다. [12-06 일정과 인수 범위](reviews/decision-meeting-2026-12-06-final-scope.md)를 따른다.

| ID | 범위 | 관련 화면·요구사항 | 선행 |
| --- | --- | --- | --- |
| [A36 #561](https://github.com/Leave-421/alley-crm/issues/561) | 지도 정식 제안 연동 | G-01·03, FR-CRS-01·02·07, FR-RSV-11, FR-STL-01, FR-ANL-06 | 머지된 #554·#555·#557·#559 기준. E의 기존 API 연동 계약 후 E33 병렬 검증 |
| [A37 #558](https://github.com/Leave-421/alley-crm/issues/558) · [후속 #570](https://github.com/Leave-421/alley-crm/issues/570) | 같은 골목과 다른 골목에서 추천으로 이동한 가게를 앱 안에서 역순으로 다시 본다. 복귀 시 추천을 재조회한다. | G-01, FR-MAP-01 #7 | [#559](https://github.com/Leave-421/alley-crm/pull/559)의 한 단계 복귀에 [#571](https://github.com/Leave-421/alley-crm/pull/571)의 다단계 복귀가 머지됐다. 두 이슈는 A37 한 항목으로 집계한다. [후속 확정](reviews/decision-meeting-2026-12-06-final-scope.md#a37-후속-확정) |
| [B34 #562](https://github.com/Leave-421/alley-crm/issues/562) | 내 예약 날짜·방문 처리 대기·시각 갱신, 길찾기 회귀 | G-04·06·07, FR-RSV-02·10·12, FR-MAP-08 | B32 인수, #555 G-04 취소·환불 및 #557 도보 문구 변경 인수 |
| [B35 #563](https://github.com/Leave-421/alley-crm/issues/563) | 내 예약의 예약·추천 가게 상세 진입 | G-04, FR-STO-02, FR-CRS-01·10, FR-RSV-12 | B34와 A의 공지·대표 메뉴 읽기 컴포넌트 계약 |
| [E33 #560](https://github.com/Leave-421/alley-crm/issues/560) | 지도 정식 제안·기록 분리·소개·분석·수수료 검증 및 최소 보완 | FR-CRS-01·02, FR-RSV-11, FR-STL-01·02, FR-ANL-06·08 | 즉시 검증. 기존 API 계약을 A·B에 전달한 뒤 구현과 병렬. 의미 변경만 영향 담당 협의 |

기준 158건(A 35 · B 33 · C 27 · D 31 · E 32)에 신규 발행 4건과 기존 A37 #558을 연결해 총 163건(A 37 · B 35 · C 27 · D 31 · E 33)이다. #556은 기존 도보 문구 작업으로 별도 참조한다.

## 1단계 선행

다른 이슈를 막는 것들이다. 사람마다 1 ~ 3개이고, B의 셋은 모두 반나절 크기다.

| A | B | C | D | E |
| --- | --- | --- | --- | --- |
| A1 골목 3D 스크롤 | B1 프론트 설정 · 라우팅, B2 디자인 토큰 · 기본 레이아웃, B3 API 클라이언트 · 목 서버 | C1 백엔드 설정 · 공통 응답, C2 로그인 · 역할 | D1 DB 기반 · 설정값, D2 예약 신청 | E1 권역 · 가게 시드 |

C1(백엔드 설정)은 D1 · E1보다 먼저라 첫날 끝낼 크기로 잡는다. D2(예약 신청)와 C2(로그인)는 다른 사람 이슈를 가장 많이 막는다. 둘 다 API 계약을 먼저 올리고, 프론트 · 다른 백엔드는 그 계약으로 목(mock)을 써서 먼저 진행한다. 손님 핵심 화면(추천 카드 A5)으로 가는 선행이 길어서(C1 → D1 → D2 → D3 → D11 → E6 → E7), **E7 추천 API 계약도 1단계에 먼저 올린다.** B2(디자인 토큰 · 기본 레이아웃)는 화면 이슈 18개를 막으므로 첫날 끝낼 만큼 작게 잡고, 버튼 · 표 · 시트 같은 공통 컴포넌트는 처음 필요한 화면 이슈에서 B가 더한다.

1단계 다음으로는 D11(방문 처리)이 가장 많은 이슈를 막는다(고객 카드 · 분석 · 추천 실제 기록 · 쿠폰 사용 · 소개 판정 · 가상 데이터). D는 D1 → D2 → D3 → D11 순서로 먼저 끝낸다.

## 같이 쓰는 것 규칙

여러 사람이 같은 파일 · 값을 건드리는 곳이다. 각 1단계 이슈에서 정하고, 그 뒤로는 모두 따른다.

| 대상 | 규칙 | 정하는 이슈 |
| --- | --- | --- |
| API 계약 (`CONTRACTS_API.md`) | 영역별 절(또는 파일)로 나누고 자기 영역만 고친다. 에러 형식 · 인증(세션 쿠키 · CSRF) · 페이지네이션 같은 공통 규칙은 C1이 먼저 정한다 | C1 |
| DB 마이그레이션 | D1 · D19가 06-data의 테이블 · 칸을 처음부터 전부 만든다(D1: 권역 · 가게 · 계정 · 손님 · 방문자, D19: 나머지. 11-24에 C2 · C3 · C4를 먼저 풀려고 나눔). 그 뒤 바꿀 일이 생기면 D에게 요청하고, 다른 사람은 읽기 · 쓰기만 한다. 버전은 타임스탬프로 겹치지 않게 한다 | D1 |
| 상태 · 사유 · 설정값 이름 | 예약 상태, 취소 사유, 쿠폰 상태, 설정값 키는 계약 문서 한 곳에만 정의하고 프론트 · 백엔드가 같은 값을 쓴다 | D1 |
| 방문 처리 뒤 작업 | 방문 처리(D11)는 '방문 처리됨' 이벤트를 내보낸다. 수수료(D15) · 쿠폰 사용 확정(E14) · 소개 판정(E15)은 이벤트를 받아 자기 파일에서 처리하고 D11 코드를 고치지 않는다 | D11 |
| 예약 신청 단계 | 예약 신청(D2)은 처리를 단계(손님 식별 · 공유 동의 · 쿠폰 적용 · 예약금)로 나눈 뼈대를 만든다. C4 · C8 · E13 · D10은 자기 단계만 채운다 | D2 |
| 프론트 라우트 | 라우트는 영역별 파일(손님 · 사장님 · 상인회 · 공용)로 나누고, 화면 이슈는 자기 영역 파일에만 경로를 더한다. 다른 영역 레이아웃에 들어가는 화면(A15 · A21 · A22)은 그 영역 파일에 한 줄만 더한다 | B1 |
| 반응형 | 모바일 우선으로 만들고, 데스크톱 넓은 화면에서도 같은 기능 · 같은 흐름이 되게 한다. 넓은 화면은 모든 역할에 맞추고, 하단 탭을 그대로 쓰며 머리말 · 본문 폭만 넓힌다. 화면 폭 구간(브레이크포인트) · 최대 폭은 B26이 디자인 토큰으로 정하고 화면 이슈는 그것을 따른다(NFR-01, 11-24 (6) · (7)) | B2 · B26 |
| 집계 쿼리 | 상태 변경은 JPA, 집계 · 추천 계산은 네이티브 SQL로 쓴다(ARCHITECTURE 「데이터 접근 · 테스트」). 집계 이슈(C16 ~ C21 · E4 ~ E6 · D16 · D17)가 따른다 | C1 |
| 서버 시각 | 현재 시각은 바꿔 끼울 수 있는 시계로만 읽는다. 스케줄러(D7 · C12 · E14)가 이 규칙을 따른다 | D18 (D1 바로 뒤) |
| 시드 · 시연 데이터 | 가게 시드(E1) · 상인회 계정(C2) · 가상 데이터(E16 · E17)를 한 번에 초기화하고 다시 넣는 순서는 E가 책임진다 | E1 · E17 |
| 정산 귀속 월 | 예약의 정산 귀속 월은 D가 예약에 저장 · 갱신하고(05-policy 「정산」 귀속 월), 신고 접수 · 목록(C) · 최종 탈퇴(C) · 가상 데이터(E)는 그 값을 읽거나 넣기만 한다(12-01 (2)) | D26 |
| 상인회 쿠폰 · 예산 잠금 | 금액 정정 · 늦은 방문 처리 · 예산 반환은 쿠폰 → 행사 → 지갑(가게 → 기금) 순서로 잠근다. 쿠폰 할인 기록은 E 메서드로만 고치고, 행사 잠금 · 기금 거래는 D가 한다(05-policy 「상인회 쿠폰」 '동시 처리', 12-01 (2)) | D27 · E25 |

## 이슈 올리는 순서

1. 개발 저장소 Feature 템플릿에 「백로그 ID · 화면 ID」 · 「선행」 · 「목업과 다른 점」 칸을 더한다(11-23 (9)).
2. 라벨 `owner:A` ~ `owner:E`를 만든다. 담당자는 11-24에 라벨대로 Assignee로 지정했다(라벨은 남겨 둔다).
3. 이슈를 모두 만든다. 「선행」은 백로그 ID(예: D2)로 먼저 적는다.
4. 만든 뒤 아래 「번호 대응」 표를 채우고, 「선행」을 실제 이슈 번호(#N)로 바꾼다.
5. 화면 이슈는 만들 때 목업과 대조해 「목업과 다른 점」을 채운다(07-screens 「확정 목업」).

### 번호 대응

2026-11-24에 개발 저장소에 105개(#4 ~ #108), 11-24 (5) 뒤 6개(#113 ~ #118), D1 분리로 D19(#120), 11-24 (7)에 B26(#128), 11-25 (5)로 14개(#159 ~ #172), 11-29로 7개(#330 ~ #336), 12-01 (2)로 6개(#428 ~ #433)를 더 올렸다. 11-29 문서 · 계약 정합성 Task는 #329다. 12-02의 D28 · D29 · E27은 기존에 등록된 #460 · #461 · #462를 갱신했다. 백로그 ID → 이슈 번호.

| 담당 | 이슈 |
| --- | --- |
| A | A1 [#4](https://github.com/Leave-421/alley-crm/issues/4) · A2 [#7](https://github.com/Leave-421/alley-crm/issues/7) · A3 [#8](https://github.com/Leave-421/alley-crm/issues/8) · A4 [#11](https://github.com/Leave-421/alley-crm/issues/11) · A5 [#22](https://github.com/Leave-421/alley-crm/issues/22) · A6 [#26](https://github.com/Leave-421/alley-crm/issues/26) · A7 [#27](https://github.com/Leave-421/alley-crm/issues/27) · A8 [#28](https://github.com/Leave-421/alley-crm/issues/28) · A9 [#30](https://github.com/Leave-421/alley-crm/issues/30) · A10 [#32](https://github.com/Leave-421/alley-crm/issues/32) · A11 [#34](https://github.com/Leave-421/alley-crm/issues/34) · A12 [#37](https://github.com/Leave-421/alley-crm/issues/37) · A13 [#40](https://github.com/Leave-421/alley-crm/issues/40) · A14 [#41](https://github.com/Leave-421/alley-crm/issues/41) · A15 [#43](https://github.com/Leave-421/alley-crm/issues/43) · A16 [#44](https://github.com/Leave-421/alley-crm/issues/44) · A17 [#46](https://github.com/Leave-421/alley-crm/issues/46) · A18 [#47](https://github.com/Leave-421/alley-crm/issues/47) · A19 [#50](https://github.com/Leave-421/alley-crm/issues/50) · A20 [#53](https://github.com/Leave-421/alley-crm/issues/53) · A21 [#55](https://github.com/Leave-421/alley-crm/issues/55) · A22 [#57](https://github.com/Leave-421/alley-crm/issues/57) · A23 [#59](https://github.com/Leave-421/alley-crm/issues/59) · A24 [#51](https://github.com/Leave-421/alley-crm/issues/51) · A25 [#60](https://github.com/Leave-421/alley-crm/issues/60) · A26 [#61](https://github.com/Leave-421/alley-crm/issues/61) · A27 [#113](https://github.com/Leave-421/alley-crm/issues/113) · A28 [#114](https://github.com/Leave-421/alley-crm/issues/114) · A29 [#115](https://github.com/Leave-421/alley-crm/issues/115) · A30 [#163](https://github.com/Leave-421/alley-crm/issues/163) · A31 [#166](https://github.com/Leave-421/alley-crm/issues/166) · A32 [#331](https://github.com/Leave-421/alley-crm/issues/331) · A33 [#333](https://github.com/Leave-421/alley-crm/issues/333) · A34 [#493](https://github.com/Leave-421/alley-crm/issues/493) · A35 [#509](https://github.com/Leave-421/alley-crm/issues/509) |
| B | B1 [#9](https://github.com/Leave-421/alley-crm/issues/9) · B2 [#10](https://github.com/Leave-421/alley-crm/issues/10) · B3 [#62](https://github.com/Leave-421/alley-crm/issues/62) · B4 [#63](https://github.com/Leave-421/alley-crm/issues/63) · B5 [#65](https://github.com/Leave-421/alley-crm/issues/65) · B6 [#66](https://github.com/Leave-421/alley-crm/issues/66) · B7 [#67](https://github.com/Leave-421/alley-crm/issues/67) · B8 [#68](https://github.com/Leave-421/alley-crm/issues/68) · B9 [#70](https://github.com/Leave-421/alley-crm/issues/70) · B10 [#72](https://github.com/Leave-421/alley-crm/issues/72) · B11 [#75](https://github.com/Leave-421/alley-crm/issues/75) · B12 [#76](https://github.com/Leave-421/alley-crm/issues/76) · B13 [#78](https://github.com/Leave-421/alley-crm/issues/78) · B14 [#83](https://github.com/Leave-421/alley-crm/issues/83) · B15 [#84](https://github.com/Leave-421/alley-crm/issues/84) · B16 [#86](https://github.com/Leave-421/alley-crm/issues/86) · B17 [#88](https://github.com/Leave-421/alley-crm/issues/88) · B18 [#90](https://github.com/Leave-421/alley-crm/issues/90) · B19 [#92](https://github.com/Leave-421/alley-crm/issues/92) · B20 [#94](https://github.com/Leave-421/alley-crm/issues/94) · B21 [#98](https://github.com/Leave-421/alley-crm/issues/98) · B22 [#100](https://github.com/Leave-421/alley-crm/issues/100) · B23 [#101](https://github.com/Leave-421/alley-crm/issues/101) · B24 [#117](https://github.com/Leave-421/alley-crm/issues/117) · B25 [#118](https://github.com/Leave-421/alley-crm/issues/118) · B26 [#128](https://github.com/Leave-421/alley-crm/issues/128) · B27 [#167](https://github.com/Leave-421/alley-crm/issues/167) · B28 [#168](https://github.com/Leave-421/alley-crm/issues/168) · B29 [#171](https://github.com/Leave-421/alley-crm/issues/171) · B30 [#336](https://github.com/Leave-421/alley-crm/issues/336) · B31 [#431](https://github.com/Leave-421/alley-crm/issues/431) · B32 [#494](https://github.com/Leave-421/alley-crm/issues/494) · B33 [#495](https://github.com/Leave-421/alley-crm/issues/495) |
| C | C1 [#5](https://github.com/Leave-421/alley-crm/issues/5) · C2 [#24](https://github.com/Leave-421/alley-crm/issues/24) · C3 [#102](https://github.com/Leave-421/alley-crm/issues/102) · C4 [#38](https://github.com/Leave-421/alley-crm/issues/38) · C5 [#64](https://github.com/Leave-421/alley-crm/issues/64) · C6 [#91](https://github.com/Leave-421/alley-crm/issues/91) · C7 [#95](https://github.com/Leave-421/alley-crm/issues/95) · C8 [#96](https://github.com/Leave-421/alley-crm/issues/96) · C9 [#73](https://github.com/Leave-421/alley-crm/issues/73) · C10 [#74](https://github.com/Leave-421/alley-crm/issues/74) · C11 [#97](https://github.com/Leave-421/alley-crm/issues/97) · C12 [#104](https://github.com/Leave-421/alley-crm/issues/104) · C13 [#39](https://github.com/Leave-421/alley-crm/issues/39) · C14 [#42](https://github.com/Leave-421/alley-crm/issues/42) · C15 [#69](https://github.com/Leave-421/alley-crm/issues/69) · C16 [#77](https://github.com/Leave-421/alley-crm/issues/77) · C17 [#56](https://github.com/Leave-421/alley-crm/issues/56) · C18 [#85](https://github.com/Leave-421/alley-crm/issues/85) · C19 [#87](https://github.com/Leave-421/alley-crm/issues/87) · C20 [#54](https://github.com/Leave-421/alley-crm/issues/54) · C21 [#99](https://github.com/Leave-421/alley-crm/issues/99) · C22 [#116](https://github.com/Leave-421/alley-crm/issues/116) · C23 [#165](https://github.com/Leave-421/alley-crm/issues/165) · C24 [#334](https://github.com/Leave-421/alley-crm/issues/334) · C25 [#430](https://github.com/Leave-421/alley-crm/issues/430) · C26 [#490](https://github.com/Leave-421/alley-crm/issues/490) · C27 [#508](https://github.com/Leave-421/alley-crm/issues/508) |
| D | D1 [#12](https://github.com/Leave-421/alley-crm/issues/12) · D2 [#13](https://github.com/Leave-421/alley-crm/issues/13) · D3 [#18](https://github.com/Leave-421/alley-crm/issues/18) · D4 [#14](https://github.com/Leave-421/alley-crm/issues/14) · D5 [#71](https://github.com/Leave-421/alley-crm/issues/71) · D6 [#36](https://github.com/Leave-421/alley-crm/issues/36) · D7 [#103](https://github.com/Leave-421/alley-crm/issues/103) · D8 [#105](https://github.com/Leave-421/alley-crm/issues/105) · D9 [#35](https://github.com/Leave-421/alley-crm/issues/35) · D10 [#58](https://github.com/Leave-421/alley-crm/issues/58) · D11 [#19](https://github.com/Leave-421/alley-crm/issues/19) · D12 [#31](https://github.com/Leave-421/alley-crm/issues/31) · D13 [#33](https://github.com/Leave-421/alley-crm/issues/33) · D14 [#48](https://github.com/Leave-421/alley-crm/issues/48) · D15 [#81](https://github.com/Leave-421/alley-crm/issues/81) · D16 [#82](https://github.com/Leave-421/alley-crm/issues/82) · D17 [#89](https://github.com/Leave-421/alley-crm/issues/89) · D18 [#93](https://github.com/Leave-421/alley-crm/issues/93) · D19 [#120](https://github.com/Leave-421/alley-crm/issues/120) · D20 [#160](https://github.com/Leave-421/alley-crm/issues/160) · D21 [#164](https://github.com/Leave-421/alley-crm/issues/164) · D22 [#169](https://github.com/Leave-421/alley-crm/issues/169) · D23 [#170](https://github.com/Leave-421/alley-crm/issues/170) · D24 [#159](https://github.com/Leave-421/alley-crm/issues/159) · D25 [#335](https://github.com/Leave-421/alley-crm/issues/335) · D26 [#428](https://github.com/Leave-421/alley-crm/issues/428) · D27 [#432](https://github.com/Leave-421/alley-crm/issues/432) · D28 [#460](https://github.com/Leave-421/alley-crm/issues/460) · D29 [#461](https://github.com/Leave-421/alley-crm/issues/461) · D30 [#491](https://github.com/Leave-421/alley-crm/issues/491) · D31 [#488](https://github.com/Leave-421/alley-crm/issues/488) |
| E | E1 [#6](https://github.com/Leave-421/alley-crm/issues/6) · E2 [#16](https://github.com/Leave-421/alley-crm/issues/16) · E3 [#79](https://github.com/Leave-421/alley-crm/issues/79) · E4 [#15](https://github.com/Leave-421/alley-crm/issues/15) · E5 [#17](https://github.com/Leave-421/alley-crm/issues/17) · E6 [#20](https://github.com/Leave-421/alley-crm/issues/20) · E7 [#21](https://github.com/Leave-421/alley-crm/issues/21) · E8 [#49](https://github.com/Leave-421/alley-crm/issues/49) · E9 [#106](https://github.com/Leave-421/alley-crm/issues/106) · E10 [#52](https://github.com/Leave-421/alley-crm/issues/52) · E11 [#23](https://github.com/Leave-421/alley-crm/issues/23) · E12 [#25](https://github.com/Leave-421/alley-crm/issues/25) · E13 [#29](https://github.com/Leave-421/alley-crm/issues/29) · E14 [#45](https://github.com/Leave-421/alley-crm/issues/45) · E15 [#80](https://github.com/Leave-421/alley-crm/issues/80) · E16 [#107](https://github.com/Leave-421/alley-crm/issues/107) · E17 [#108](https://github.com/Leave-421/alley-crm/issues/108) · E18 [#161](https://github.com/Leave-421/alley-crm/issues/161) · E19 [#162](https://github.com/Leave-421/alley-crm/issues/162) · E20 [#172](https://github.com/Leave-421/alley-crm/issues/172) · E21 [#330](https://github.com/Leave-421/alley-crm/issues/330) · E22 [#332](https://github.com/Leave-421/alley-crm/issues/332) · E23 [#361](https://github.com/Leave-421/alley-crm/issues/361) · E24 [#403](https://github.com/Leave-421/alley-crm/issues/403) · E25 [#429](https://github.com/Leave-421/alley-crm/issues/429) · E26 [#433](https://github.com/Leave-421/alley-crm/issues/433) · E27 [#462](https://github.com/Leave-421/alley-crm/issues/462) · E28 [#492](https://github.com/Leave-421/alley-crm/issues/492) · E29 [#489](https://github.com/Leave-421/alley-crm/issues/489) · E30 [#496](https://github.com/Leave-421/alley-crm/issues/496) · E31 [#510](https://github.com/Leave-421/alley-crm/issues/510) |

## 이슈 목록

'선행'은 먼저 끝나야 하는 이슈다. '(여유)'는 03-requirements 우선순위(11-23 (9) 확정) 기준이다.

12-04 보완안의 선행이 ‘계약’이면 해당 계약 합의·공유 시점이 기준이다. 시드처럼 구현 완료가 필요한 경우에는 선행 칸에 따로 표시한다.

### A · 손님 화면 · 지도 화면 (35)

| ID | 이슈 | 화면 · 요구사항 | 선행 |
| --- | --- | --- | --- |
| A1 | 골목 3D 스크롤: 골목 3개 · 골목마다 가게 5곳 배치 · 스크롤로 골목 안 걷기 (공용 컴포넌트, 데이터 층과 그리는 층 분리 — ARCHITECTURE 「3D 골목 보드」) | G-01, FR-MAP-01 · 02 | — |
| A2 | (여유) 업종 빠른 칩 · 다중 선택 필터 · 업종별 가게 수 | FR-MAP-04 | A1, E1 |
| A3 | (여유) Spotlight Focus (기준 1 + 추천 3 밝게) · 가게 시트 3단 | FR-MAP-05 · 06 | A1 |
| A4 | 가게 확대 · 가게 정보(영업시간 · 휴무일 · 주소) · 추천 3곳 자리 · 예약하기 바 · 시트에서 날짜 · 시간 고르기 | G-01, FR-MAP-01, FR-STO-02 | A1, B2 |
| A5 | 추천 카드 (배지 · 이유 문구) + 추천 API 연결 | G-01, FR-CRS-01 · 05 · 10 | A4, E7 |
| A6 | 추천 카드 쿠폰 배지 · 상세 · 다운로드 (비회원은 로그인 후 복귀) | G-01, FR-CPN-02 · 03 | A5, E12 |
| A7 | '다음 코스로 예약하기' 버튼과 잠김 안내 | G-01, FR-RSV-11 | A5 |
| A8 | 예약하기 입력: 일시 · 인원 · 비회원 정보 · 공유 동의 | G-02, FR-RSV-01, FR-CUS-01 | A4, D2 |
| A9 | 예약하기 마무리: 쿠폰 선택(기본 적용 안 함) · 완료(예약번호) | G-02, FR-CPN-06, FR-AUTH-03 | A8, E13 |
| A10 | 다음 코스 예약 | G-03 | A8, D12 |
| A11 | 내 예약 목록 · 코스 묶음 · 상태 | G-04, FR-RSV-02 · 12 | D4, D13 |
| A12 | 예약 취소(환불 안내) · 예약 변경 | G-04 · 05, FR-RSV-06 · 07 | A11, D6 |
| A13 | 비회원 예약 조회 | G-13 | A11, C13 |
| A14 | 마이: 회원정보 · 가상 잔액 · 충전 · 거래 내역 | G-10 | C2, D9 |
| A15 | 알림함 (손님 · 사장님 공용) | G-11, O-10 | C14 |
| A16 | 정책 · 개인정보 | G-12 | B2 |
| A17 | (여유) 쿠폰함 | G-10, FR-CPN-09 | A14, E14 |
| A18 | (여유) 연결선 · 도보 정보 · 길찾기 | G-01 · 06, FR-MAP-07 ~ 09 | A5 |
| A19 | (여유) 늦을 것 같아요 · 추천 리롤 · 거절 | G-07, FR-RSV-10, FR-CRS-06 | A15, D14, E8 |
| A20 | (여유) 오늘의 코스 | G-14, FR-CRS-11 ~ 13 | A24, E10 |
| A21 | 상인회 방문 흐름 | A-03, FR-ANL-03 | A1, B2, C20 |
| A22 | (여유) 손님 흐름 | O-07, FR-ANL-02 | A1, B2, C17 |
| A23 | (여유) 예약하기 예약금 안내 · 잔액 부족 시 충전 안내 | G-02, FR-RSV-08 | A9, D10 |
| A24 | 홈: 동네 그림 · 골목 진입 · 오늘의 코스 자리 · 바로 가기 | G-14, FR-MAP-01 | A1, B2 |
| A25 | 골목 고르기 | G-15, FR-MAP-01 | A1, B2 |
| A26 | (여유) 활동 기록 | G-16 | A11, A17 |
| A27 | 사장님 예약 상세 (예약번호 · 진행 단계 · 예약금 · 쿠폰 · 취소 · 환불 기준) | O-13, FR-RSV-02 · 04 · 08 · 10 | B6, D4 |
| A28 | 상인회 공동 기금 적립 내역 (월별 · 건별 · 확정 상태) | A-07, FR-STL-05 · 06 | B18, D17 |
| A29 | 사장님 건별 수수료 내역 (방문 금액 · 쿠폰 할인 · 쿠폰 비용 · 수수료, 보낸 가게 숨김) | O-15, FR-STL-03 | B14, D16 |
| A30 | 알림함 상인회 쿠폰 행사 카드 · 선착순 받기 · '마감' 표시, 예약하기 쿠폰 목록에 상인회 쿠폰 (11-25 (5)) | G-11 · 02 · 03, FR-CPN-13 · 14 | A15, A9, E19 |
| A31 | 방문 금액 알림 · 내 예약 금액 표시 · 금액 신고 · 미처리 신고 버튼 (11-25 (5). 11-29: 신고에 금액 입력 없음 · 판정과 조치 완료 구분 표시, C24와 맞춤. 11-30: 내 신고 인정 금액, 판정 · 조치 완료 알림) | G-11 · 04, FR-STL-07 · 08 | A11, A15, D21, C23 |
| A32 | 일반 가게 화면 가게 쿠폰 혜택 · 다운로드(추천 없이 받기, 비회원 로그인 뒤 복귀, 받음 · 제한 중 · 마감 표시) (11-29) | G-01, FR-CPN-02 · 03 · 04 · 09 | E21 |
| A33 | 추천 유형별 그룹(방문 데이터 기반 먼저 · 지역 인기 가게, 통합 순위 표시 없음) · 리롤 연동 (11-29) | G-01 · 07, FR-MAP-01 · 05, FR-CRS-01 · 05 · 06 · 10 | E22 |
| A34 | 손님 실제 영업 상태·휴업 공지, `reservable`·날짜·시간대 가용성(7개 날짜 유지), 휴업 취소 상세·실제 환불액 표시 | G-01 · G-04 · G-13, FR-STO-02, FR-RSV-02 · 05 · 07 | C26·D30 계약 main 반영. #555 머지. A/B의 남은 화면 인수 조건 확인 |
| A35 | 가게 상세 시트의 API 기반 대표 메뉴·안내 가격·사진 표시 | G-01, FR-STO-02 #10~#11 | 확정 C27 계약으로 목부터. 실제 API 연동은 C27 후 |

### B · 프론트 기반 · 사장님 · 상인회 화면 (33)

| ID | 이슈 | 화면 · 요구사항 | 선행 |
| --- | --- | --- | --- |
| B1 | 프론트 프로젝트 설정(React + JS, TS 전환 대비) · 라우팅(영역별 라우트 파일) · 역할 가드 · Vite 프록시 | FR-AUTH-01, 07-screens 「공통」 | — |
| B2 | 디자인 토큰 · 기본 레이아웃 · 하단 탭 · 시연 데이터 표시 (첫날 크기, 공통 컴포넌트는 화면 이슈에서 더함. 넓은 화면 배치는 B26, 11-24 (7)) | NFR-10 · 11 | B1 |
| B3 | API 클라이언트 · 목 서버 설정 | — | B1 |
| B4 | 로그인 · 회원가입 | G-08 · 09, FR-AUTH-02 · 05 | B2, C2 |
| B5 | 가게 가입 신청 · 승인 대기 | O-11, FR-STO-01, FR-AUTH-04 | B4, C5 |
| B6 | 예약 관리 목록 · 상태 · '추천으로 왔어요' | O-01, FR-RSV-02 · 04 | B2, D4 |
| B7 | 이전 예약 승인·거절·변경 요청 흐름(12-02 전환은 D28) | O-01 · 02, FR-RSV-03 · 07 | B6, D3 |
| B8 | 방문 처리(방문 금액 입력 → 쿠폰 할인 → 수수료 미리보기) · 쿠폰 사용 확인 | O-01, FR-RSV-09, FR-CPN-08 | B6, D11, E14 |
| B9 | 새 예약 실시간 반영 · 지연 입력 표시 | O-01, FR-NTF-01, FR-RSV-10 | B6, C15 |
| B10 | 예약 운영 설정 (영업 상태 · 예약 받기 · 슬롯 · 동시 예약 · 한 팀 최대 인원 · 예약 가능 기간 · 예약금 · 취소 마감 · 환불 비율) | O-03, FR-RSV-05 · 06 · 08, FR-STO-02 | B2, D5, C22 |
| B11 | 고객 목록 · 등급 필터 | O-04, FR-CUS-04 | B2, C10 |
| B12 | 고객 카드 · 메모 | O-05, FR-CUS-03 | B11, C9 |
| B13 | 세그먼트 분석 | O-06, FR-ANL-01 | B2, C16 |
| B14 | 소개 · 수수료 내역 · 소개 실적 · 가게 잔액 · 가게 충전 버튼 · '충전 필요' 안내 | O-08, FR-STL-03 · 04 · 06 (11-25 (4)) | B2, D16, D9, D10 |
| B15 | 쿠폰 설정 | O-09, FR-CPN-01 · 11 | B2, E11 |
| B16 | 상인회 대시보드 | A-01, FR-ANL-06 | B2, C18 |
| B17 | 상인회 가게 성과 비교 | A-02, FR-ANL-04 · 07 | B2, C19 |
| B18 | 상인회 공동 기금 · 월 정산 | A-04, FR-STL-05 | B2, D17 |
| B19 | 상인회 가게 관리: 가입 승인 · 참여 가게 목록 | A-05, FR-STO-01 · 02 | B2, C5, C6 |
| B20 | 시연 도구: 역할 전환 · 시각 조작 | 07-screens 「화면 한눈에」 | B1, D18 |
| B21 | (여유) 가게 탈퇴 신청 · 상인회 탈퇴 처리 · 정보 공유 설정 | O-16, A-08, A-09, FR-STO-03, FR-CUS-06 | B19, C7, C11 |
| B22 | (여유) 쿠폰 성과 · 추가 지표 | O-06 · 09, A-01, FR-ANL-08 · 09 | B15, C21 |
| B23 | (여유) 상인회 데스크톱 대시보드 (1440px) | A-06 | B16, B17, B18 |
| B24 | 가게 정보 관리 (영업시간 · 휴무일 필수, 소개 · 메뉴 · 편의 · 좌석 · 가격대 · 사진은 여유) | O-12, FR-STO-02 | B2, C22 |
| B25 | (여유) 예약 · 취소 분석 (사유별 취소율 · 60일 재방문율) | O-14, FR-ANL-06 · 07 | B11, C19 |
| B26 | 넓은 화면 기본 배치(반응형): 모든 역할, 하단 탭 유지, 머리말 · 본문 폭만 넓힘, 폭 구간 · 최대 폭 토큰 | NFR-01, 11-24 (7) | B2 |
| B27 | 상인회 쿠폰 관리: 행사 만들기 · 쓸 수 있는 가게 고르기 · 기금 예산 표시 · 중단 (11-25 (5). 정산 탭 안, 11-27 (3)) | A-10, FR-CPN-12 | B18, E18, D20 |
| B28 | 상인회 신고 처리: 신고 목록 · 사장님 확인 요청 · 결과 기록 (11-25 (5). 정산 탭 안, 11-27 (3)) | A-11, FR-STL-08 | B18, C23 |
| B29 | 사장님 신고 확인 요청 보기 · 금액 정정 · 늦은 방문 처리 (11-25 (5). 예약 탭 안 '신고 확인' 화면, O-13에도 보일지는 A27과 맞춤, 11-27 (3)) | O-01 · 10, FR-STL-09 | B8, D22, D23 |
| B30 | 사장님 신고 답변 · 확인 근거, 상인회 인정 · 인정 금액 · 대리 처리, 정산 유예 · 확정 불가 안내, 로그인 · 가입 쿠폰 문구 (11-29). 11-30: 사장님 정정 · 늦은 방문 버튼 없음, 확정된 달의 신고는 읽기 전용 이력 | O-01 · 10, A-11 · 04, G-08 · 09, FR-STL-05 · 08 · 09, FR-CPN-03 | C24, D25 |
| B31 | 신고 관리 화면 개선 (12-01 (2)). ① 판단 근거 입력 · 조회: A-11 판정 폼에 판단 근거 필수 입력(인정 · 불인정 모두, `trim()` 뒤 1 ~ 1,000자, 글자 수는 JS `.length`), 서버가 `invalid`로 거절하면 안내(서버 검증이 최종 기준), 판정한 신고의 판단 근거 표시, 목업 갱신. 사장님 화면에는 없음. ② 정산 귀속 월 문구: A-11 · 사장님 '신고 확인'의 '예약 달' · '정산 달' → '정산 귀속 월', 대리 처리 성공 안내도 귀속 월, '방문 일시' → '예약 일시'(`startAt` 그대로, `visitedAt` 응답은 더하지 않음). 인수: 04-features FR-STL-08 #12 · #14 · #16 (실제 화면 확인) | A-11, O-01, FR-STL-05 · 08 | ①은 C25 ① 계약으로 시작, 연동 확인은 C25 ① 머지 뒤. ②는 C25 ② 계약으로 시작, C25 ②와 같은 배포 |
| B32 | 사장님 휴업 조회·미리보기·저장·시작 전 취소·직접 재개, 공지 500자, 버전 409 재확인, 예약 가능 기간 설정 1 ~ 7일 | O-03 · O-12, FR-STO-02, FR-RSV-02 · 05, FR-CPN-07 | #545 머지, #553 리뷰. C26·D30 실제 API 인수 및 회귀 |
| B33 | 상인회 행사 종료 화면, 중단 버튼과 반환 완료 표시(F10) | A-10, FR-CPN-12 · 14 | E29 응답 계약 |

### C · 백엔드 기반 · 계정 · 가게 · 손님 · 알림 · 분석 (27)

| ID | 이슈 | 요구사항 | 선행 |
| --- | --- | --- | --- |
| C1 | 백엔드 프로젝트 설정 · 공통 응답 · 에러 형식 · CI · Testcontainers 테스트 기반 | NFR-01 | — |
| C2 | 회원가입 · 로그인(세션 쿠키 + CSRF) · 역할, 상인회 계정 초기 데이터 | FR-AUTH-01 · 02 · 05 | C1 |
| C3 | 역할별 열람 범위 서버 가드 | FR-CUS-05, NFR-03 | C2 |
| C4 | 손님 식별 (회원 계정 · 비회원 전화번호) | FR-CUS-02 | C2, D1 |
| C5 | 가게 가입 신청 · 승인 · 거절 · 사장님 계정 | FR-STO-01, FR-AUTH-04 | C2, E1 |
| C6 | 가게 목록 · 영업 상태 · 예약 가능 여부 | FR-STO-02 | C5 |
| C7 | (여유) 가게 탈퇴: 사장님 신청 → 상인회 처리(미정산 확인. 11-30: 남은 활성 예약 없음(확정과 전환 전 대기, 12-02) + 그 가게 예약이 있는 모든 달의 정산 확정 확인, C7 후속). 12-01 (2): '예약이 있는 달'은 예약의 정산 귀속 월(D26)로 셈, DB 변경은 D26이 함(C7 후속 2, 개발 저장소 #401) | FR-STO-03 | C6, D17. C7 후속 2는 D26 ② |
| C8 | 공유 동의 기록 | FR-CUS-01 | C4 |
| C9 | 고객 카드 · 메모 | FR-CUS-03 | C4, D11 |
| C10 | 손님 등급 계산 | FR-CUS-04 | C9 |
| C11 | (여유) 공유 정보 정책 (이름 · 연락처 · 방문한 가게 목록은 끌 수 없음) | FR-CUS-06 | C8 |
| C12 | 비회원 파기 스케줄 | FR-CUS-07, NFR-06 | C4, D7 |
| C13 | 비회원 예약 조회 (예약번호 + 전화번호, 제한 세션) | FR-AUTH-03 | C4, D2 |
| C14 | 알림 저장 · 조회 · 손님 알림 종류 | FR-NTF-02 · 03 | C2 |
| C15 | 사장님 실시간 알림 (SSE) | FR-NTF-01, NFR-05 | C14 |
| C16 | 세그먼트 분석 API | FR-ANL-01 | C4, D11 |
| C17 | (여유) 사장님 손님 흐름 API | FR-ANL-02 | C20 |
| C18 | 성공 지표: 수락률 · 재방문율 · 수수료 총액 | FR-ANL-06 | D11, E15 |
| C19 | 가게 성과 비교 · 취소율 | FR-ANL-04 · 07 | C18 |
| C20 | 방문 동선 집계 · 5명 미만 숨김 공통 | FR-ANL-03 · 05 | D11 |
| C21 | (여유) 추가 지표 · 쿠폰 지표 | FR-ANL-08 · 09 | C19, E14 |
| C22 | 사장님 가게 정보 · 영업 상태 · 예약 받기 변경 API (주소 · 위치는 상인회만) | FR-STO-02 | C6 |
| C23 | 금액 · 미처리 신고 접수(정산 확정 전까지) · 상인회 확인 요청 · 결과 기록 API, 사장님 확인 요청 알림 (11-25 (5)) | FR-STL-08 | C14, D17, D24 |
| C24 | 신고 금액 입력 제거 · 사장님 확인 근거 · 상인회 인정 · 인정 금액 · 판정과 조치 완료 구분 API (11-29. D25와 계약 협의, 서로 완료를 기다리지 않음). 11-30: 인정 금액 = 방문 금액이면 바로 완료, 회원 판정 · 조치 완료 알림(새 알림 종류), 회원 내 신고 인정 금액, 신고 접수에 정산과 같은 권역 잠금 | FR-STL-07 · 08 · 09, FR-CUS-05, FR-ANL-05, NFR-03 | #329 계약 합의 |
| C25 | 신고 귀속 월 및 판단 근거 API 개선 (12-01 (2)). ① 판단 근거 API: 판정 요청 `{ result, acceptedAmount, reason }`(`reason` 필수, `String.strip()` 뒤 1 ~ 1,000자, 글자 수는 `String.length()`(UTF-16), 누락 · 공백만 · 초과는 HTTP 400 `invalid`, `acceptedAmount` 조건 그대로, 서버 검증이 최종 기준). 상인회용 · 사장님용 응답 타입 분리: 상인회 신고 목록 · 판정 · 사장님 확인 요청 응답에 `associationReason`, 사장님 · 손님 신고 응답에는 항목 자체가 없음. ② 귀속 월: 신고 접수 잠금과 신고 목록의 `month` · `monthConfirmed`를 예약의 정산 귀속 월(D26 ②)로 읽기, 휴업 중 자동 취소(가게 측 취소) 예약의 미처리 신고 거절 회귀 테스트. ① · ② 모두 계약(신고 절) 갱신. 인수: 04-features FR-STL-08 #12 · #14 · #15, FR-STL-05 #14 · #16, FR-STL-09 #15 | FR-STL-05 · 08 | ①은 D26 ①(판단 근거 칸) 머지 뒤. ②는 D26 ②(귀속 월 칸 · 로직) 머지 뒤 |
| C26 | 실제 비영업 구간·백필·일괄 상태 판정, 휴업 API 5종·버전·가게 행 잠금, 날짜 접수 판단 공통화(`reservable`·슬롯) | FR-STO-02 · 03, FR-RSV-05, G-01 · O-03 | D 마이그레이션 리뷰와 취소 연동. E32 내부 설계와 병렬 |
| C27 | 대표 메뉴 공개 조회 API, 기존 JSON·가게 공개 범위 재사용, 메뉴별 정적 이미지 참조 계약 | G-01, FR-STO-02 #10~#12 | 기존 C6 가게 공개 기준, E와 데이터·이미지 계약 합의 |


### D · DB 기반 · 예약 · 돈 (31)

| ID | 이슈 | 요구사항 | 선행 |
| --- | --- | --- | --- |
| D1 | DB 기반 1: 권역 · 가게 · 계정 · 손님 · 방문자 테이블, enum 값 계약 전체, 설정값 관리 | NFR-04, 06-data | C1 |
| D2 | 예약 신청 (단계별 뼈대 — 「같이 쓰는 것 규칙」) | FR-RSV-01 | D19 |
| D3 | 이전 예약 승인·거절(12-02 전환은 D28) | FR-RSV-03 | D2 |
| D4 | 예약 상태 · 취소 사유 · 날짜별 목록 (보낸 가게 숨김) | FR-RSV-02 · 04 | D2 |
| D5 | 가게 예약 설정 · 슬롯 계산 (영업시간 · 휴무일 · 한 팀 최대 인원 · 가게별 환불 비율) | FR-RSV-05 | D2 |
| D6 | 손님 취소 · 환불 규칙 (가게별 환불 비율, 기본값은 권역 설정값) | FR-RSV-06 | D4, D9 |
| D7 | 자동 취소 및 이전 자동 거절 스케줄(12-02 전환은 D28) | NFR-06 | D3, D6 |
| D8 | (여유) 이전 예약 변경·재승인·자동 거절(즉시 변경은 D28) | FR-RSV-07 | D3 |
| D9 | 가상 잔액 · 거래 내역 | FR-STL-06, NFR-02 | D19 |
| D10 | (여유) 예약금 받기 · 가상 충전(회원 · 가게) · 잔액 부족 거절 | FR-RSV-08, FR-STL-06 (가게 충전, 11-25 (4)) | D2, D9 |
| D11 | 방문 처리 · 방문 금액 · '방문 처리됨' 이벤트 | FR-RSV-09 | D3 |
| D12 | 다음 코스 예약 · 제안 ID · 기준 예약 연결 · 같은 날은 기준 예약보다 늦은 시각만 · 취소 · 거절된 기준 예약은 거절 | FR-RSV-11 | D2 |
| D13 | 코스 묶음 조회 · 기준 가게 취소 · 거절 표시 | FR-RSV-12 | D12 |
| D14 | (여유) 지연 입력 | FR-RSV-10 | D4, C14 |
| D15 | 소개 수수료 계산 · 잔액 차감 · 기금 입금 | FR-STL-02 | D9, D11, E15 |
| D16 | 수수료 내역 · 소개 실적 | FR-STL-03 · 04 | D15 |
| D17 | 월 정산 · 확정 · 공동 기금 | FR-STL-05 | D15 |
| D18 | 서버 시계 바꿔 끼우기 · 시연용 시각 조작 API | NFR-06, ARCHITECTURE 「서버 시각」 | D1 |
| D19 | DB 기반 2: 고객 카드 · 공유 동의 · 예약 · 추천 기록 · 쿠폰 · 잔액 · 수수료 · 정산 · 알림 · 공공데이터 테이블 (06-data 나머지 전부) | 06-data | D1 |
| D20 | 공동 기금 예산 잡기 · 해제 (기금 마이너스 불가, 잔액 부족 시 행사 생성 거절) (11-25 (5)) | FR-CPN-12, FR-STL-06 | D9, D24 |
| D21 | 방문 금액 알림 보내기 (방문 처리됨 이벤트 → 회원 알림) (11-25 (5)) | FR-STL-07, FR-NTF-03 | D11, C14 |
| D22 | 금액 정정 · 수수료 차액 추가 거래 (원래 기록 유지, 원래 달 정산) (11-25 (5)) | FR-STL-09, FR-STL-02 | D15, C23 |
| D23 | 늦은 방문 처리 (자동 취소 → 방문, 미처리 신고 '맞음'일 때만) (11-25 (5)) | FR-STL-09, FR-RSV-02 | D11, C23 |
| D24 | DB: 상인회 쿠폰 행사 · 쿠폰 발급 주체 · 신고 · 방문 금액 정정 테이블과 거래 종류 enum 추가 (11-25 (5)) | 06-data | D19 |
| D25 | 상인회 대리 처리(금액 정정 · 늦은 방문) · 월 정산 다음 달 8일 확정 · 조치 미완료 신고 확정 차단 · 확정 월 잠금 · 처리 이력 (11-29. C24와 계약 협의, 서로 완료를 기다리지 않음). 11-30: 신고 인정 뒤 처리는 상인회만(사장님 정정 · 늦은 방문 경로 닫음) | FR-RSV-02 · 09, FR-STL-02 · 05 · 08 · 09, FR-CPN-07 · 08 | #329 계약 합의 |
| D26 | 신고 · 정산 귀속 월 및 DB 변경 (12-01 (2)). ① DB: 신고 판단 근거 칸(최대 1,000자, NULL 허용, 기존 행은 채우지 않음). ② 예약 정산 귀속 월: 칸 마이그레이션, 기존 행 채우기(늦은 방문 = 방문 상태 + 인정된 미처리 신고), 방문 처리 · 늦은 방문 처리 · 취소 때 저장 · 갱신, D 쪽 읽기(정산 확정 차단 · 금액 정정의 달과 잠금 · 대리 처리 결과의 달)를 칸으로, 칸 없이 넣는 기존 INSERT(가상 데이터 · 테스트)가 깨지지 않는 호환 처리, 휴업 자동 취소 회귀 테스트, 낡은 계약 문구 · 주석 정리. 인수: 04-features FR-STL-05 #14 ~ #18, FR-STL-08 #15, FR-STL-09 #15, FR-STO-03 #8 · #9(달 계산 부분) | FR-STL-05 · 08 · 09, FR-STO-03, FR-RSV-02 | 없음(① · ② 따로 PR, ①을 먼저 내면 C25 ①이 바로 시작) |
| D27 | 상인회 쿠폰 금액 정정 및 동시성 개선 (12-01 (2)). 1단계: 예산 반환을 행사별 트랜잭션으로(첫 조회는 행사 잠금, 그 뒤 할인 합계, 한 행사의 실패가 다른 행사를 막지 않음), 늦은 방문 처리는 방문 처리 이벤트 전에 쿠폰 → 행사 잠금, 둘의 동시 실행 테스트, 정정 이력 칸 마이그레이션. 2단계: 금액 정정에 쿠폰 할인 다시 계산(E25) · 예산 반환 전후 처리 · 중복 방지 · 실패 시 전체 롤백 연결, 정정 · 예산 반환 · 늦은 방문 처리 동시 실행 테스트, 계약 갱신. 인수: 04-features FR-CPN-14 #5 · #6, FR-STL-09 #11 ~ #14 · #17 | FR-STL-09, FR-CPN-14 | 1단계: 없음. 2단계: 1단계, D26 ②, E25 |
| D28 | 신규·변경 즉시 확정. 기존 신규 대기는 취소·환불 및 기존 쿠폰 처리, 변경 대기는 종료·원래 확정 보존. 상태·소비처 전환 후 승인·거절 API/화면·자동 거절 제거, 기존 자동 취소와 다른 작업 유지. 사장님은 시작 전 자기 가게의 미방문 확정 예약에 사유를 입력해 취소, 전액 환불·기존 쿠폰/기금 처리·손님 알림. A·B 화면, C 알림·CRM, E 쿠폰·추천·시드 협업. [12-02 추가 결정](reviews/decision-meeting-2026-12-02-2.md) | FR-RSV-01 ~ 08 · 11 · 12, FR-NTF-01 ~ 03, NFR-06 | 신규 선행 없음. D2 · D5 · D8의 기존 구현을 활용 |
| D29 | 선착순 예약 MySQL 동시성 검증 및 병목 개선. 생성·즉시 변경·사장님/손님 취소 경합, 중복 취소·전액 환불·쿠폰 복원/기금 중복 방지와 슬롯 검증. 기존 [#463](https://github.com/Leave-421/alley-crm/pull/463) 결과와 현행 기준선 활용. C · E 협업 | FR-RSV-01 · 03 · 05 ~ 08 | 기준선은 D28과 병렬, 최종 인수는 D28 머지 뒤 |
| D30 | 예약 가능 기간 1 ~ 7일 마이그레이션·날짜 경계, 날짜별 가용성, 휴업 다건 취소·전액 환불, `cancelDetail`·실제 `refundAmount` | FR-STO-02, FR-RSV-02 · 03 · 05 · 07, FR-STL-09 | C26 상태·데이터, E32 이력·해제 연동. 예약 기간·가용성 준비 병렬 |
| D31 | 상인회 기금 부족 오류 문구, 기존 코드·롤백·손님 안내 유지 | FR-STL-06 · 09, FR-CPN-12 | 없음 |

### E · 공공데이터 · 추천 · 쿠폰 · 가상 데이터 (31)

| ID | 이슈 | 요구사항 | 선행 |
| --- | --- | --- | --- |
| E1 | 권역 · 가게 15곳 시드 (영업시간 · 휴무일 · 주소 포함) | NFR-07 | D1 |
| E2 | 공공데이터 적재 · 데이터 출처 구분 | NFR-10, 06-data 「공공데이터」 | E1 |
| E3 | 가게 클릭 · 추천 노출(탐색 기록) · 정식 코스 제안 기록 · 익명 방문자 ID 연결 | FR-CRS-07 | E1, C4, D19 |
| E4 | 추천 후보 걸러내기 | FR-CRS-01 | E1, D4 |
| E5 | 공공데이터 기본값 점수 | FR-CRS-04 | E2 |
| E6 | 실제 기록 점수 · 섞기 · 성별 · 연령대 집단 | FR-CRS-03 · 04 | E5, D11 |
| E7 | 순위 · 배지 · 이유 문구 · 추천 API | FR-CRS-05 · 10 | E4, E6 |
| E8 | (여유) 리롤 · 거절 · 추천 알림 | FR-CRS-02 · 06 | E7, C14 |
| E9 | 쿠폰 다운로드 동시성 · 총수량 원자성(조건부 UPDATE) | NFR-09 | E12 |
| E10 | (여유) 오늘의 코스 | FR-CRS-11 ~ 13 | E7 |
| E11 | 쿠폰 행사 설정 | FR-CPN-01 · 11 | E1, D19 |
| E12 | 쿠폰 발급 · 30일 제한 · 출처 기록 | FR-CPN-03 · 04 · 10 | E11, C2 |
| E13 | 쿠폰 적용 · 해제 | FR-CPN-05 · 06 | E12, D2 |
| E14 | 쿠폰 상태 · 만료 · 사용 확인 | FR-CPN-07 · 08 | E13, D11 |
| E15 | 소개 판정(제안 ID · 기준 예약 · 당일 마감) · 보낸 가게 | FR-STL-01 | E3, D12, D11 |
| E16 | 가상 데이터 1: 손님 · 예약 · 취소 · 방문 | NFR-08 | D11 |
| E17 | 가상 데이터 2: 이동 · 탐색 기록 · 코스 제안 · 소개 · 패턴 3개 확인. 12-01 (2): 패턴은 기존 대시보드를 그대로 두고 실제 DB 집계 · 별도 그래프 분석 자료(정의 명시)로 확인, 대시보드 기능은 더하지 않음. 정산 귀속 월에 맞춘 시드 수정은 E26으로 나눔(개발 저장소 #108) | NFR-08 | E16, E7, E15 |
| E18 | 상인회 쿠폰 행사 만들기 · 중단 (정률은 최대 할인액 필수, 쓸 수 있는 가게, 기간) (11-25 (5)) | FR-CPN-12 | E11, D20, D24 |
| E19 | 상인회 쿠폰 선착순 발급 · 한 사람당 1장 · 수량 원자성 · 행사 알림 · '마감' (11-25 (5)) | FR-CPN-13 | E18, E9, C14 |
| E20 | 상인회 쿠폰 적용(쓸 수 있는 가게 · 한 장만) · 기금 부담 비용 기록 · 행사 끝 예산 반환 요청 (11-25 (5)) | FR-CPN-14 | E19, E13, E14, D20 |
| E21 | 가게 쿠폰 발급 대상 확대 · 추천 노출 기록 의존성 제거 · 추천 출처는 추천 경유일 때만 (11-29. 출처 기록은 11-30 E23에서 멈춤) | FR-CPN-02 · 03 · 04 · 10, NFR-09 | #329 계약 합의 |
| E22 | 추천 유형별 노출(방문 데이터 기반 2 + 지역 인기 가게 1, 유형 안 순위, 리롤 묶음) · 같은 시드로 변경 전후 비교 (11-29) | FR-CRS-01 · 03 · 04 · 05 · 06 · 07 · 10 | #329 계약 합의 |
| E23 | 쿠폰 발급과 추천 출처 분리: 발급 요청을 대상 가게로 통일, 새 쿠폰의 추천 출처 기록 중단(과거 값 보존), 쿠폰 시드의 출처 연결 제거 (11-30) | FR-CPN-03 · 04 · 10, NFR-08 · 09 | E21 |
| E24 | (여유) 회원 쿠폰 목록 조회 API(`GET /api/v1/coupons/mine`): 본인 가게 · 상인회 쿠폰 5개 상태, 가게별 재다운로드 상태, 활동 기록용 시각(받음 · 처음 적용 · 사용 · 만료). DB 변경 없음, 저장하지 않는 취소 · 복원 시각은 주지 않음 (11-30. A17 · A26이 씀) | G-10 · G-16, FR-CPN-04 · 07 · 09, FR-CUS-05 | E14, E20, E23 |
| E25 | 상인회 쿠폰 할인 기록 정정 (12-01 (2)): ① 쿠폰 잠금 · 대상 확인(쓰지 않음) ② 행사 잠금을 잡은 뒤 부르는 할인 기록 수정(기존 할인 한도, 예약에 적용됨 · 사용 완료 쿠폰 허용)으로 나눔. 기존 트랜잭션 안에서만 부를 수 있고 잠금 결과를 인자로 받음. 가게 쿠폰은 바꾸지 않음. 메서드 이름 · 반환 타입 · 정정 전 할인액이 비었을 때의 처리는 D27과 정함. 인수: 04-features FR-STL-09 #11 · #12의 할인 계산(단위 테스트), 트랜잭션 없이 부르면 실패 | FR-CPN-14, FR-STL-09 | 없음 (D27 2단계가 씀) |
| E26 | 귀속 월 컬럼에 따른 시드 및 테스트 수정 (12-01 (2)): 예약 INSERT에 귀속 월 값(D26 규칙), 시드 통합 테스트를 귀속 월 칸 기준으로 바꾸고 '칸 값 = 규칙' 검사 추가. #108 분석 자료와 나눔. 인수: 04-features FR-STL-05 #18의 규칙이 시드 데이터에서도 맞음, 시드 통합 테스트 통과 | NFR-08, FR-STL-05 | D26 ② |
| E27 | 상인회 쿠폰 행사 알림 일괄 저장 및 성능 개선. 회원의 실쿠폰 개별 선착순 발급은 유지한다. C와 일괄 저장 대안, 생성 키·이벤트·트랜잭션 및 기존 알림함/SSE를 검증한다. 기존 실행 방식으로 기준선과 일괄 저장을 비교하며, 커밋 뒤 작업은 12-03 결정의 별도 스레드 실행기에서 돈다. [12-02 추가 결정](reviews/decision-meeting-2026-12-02-2.md) · [12-03 결정](reviews/decision-meeting-2026-12-03.md) | FR-CPN-12 ~ 14, FR-NTF-02, NFR-05 | 기존 E18 · E19 · C14 · C15 활용. D28 · D29와 병렬 |
| E28 | 실제 영업 상태 기반 쿠폰 발급·폐기 예외, F11 방문 혜택 보호 | FR-STO-03, FR-CPN-04 · 07 · 08 · 14, FR-STL-09 | C26 상태/이벤트 계약. 정상 취소 복원과 이력은 E32 |
| E29 | 상인회 쿠폰 행사 종료·중단 API와 stoppable, 예산 계약 유지(F10) | FR-CPN-12 · 14, A-10 | 없음 |
| E30 | 추천 공통 경로·오늘의 코스의 실제 상태 필터와 휴업·취소·환불·복원 시연 시드(예약 가능 기간 14 → 7일) | FR-STO-02, FR-CRS-01 · 02 · 11, NFR-07 · 08 | 추천은 C26. 시드는 C26 · D30 · E28 · E32 관련 구현 뒤 |
| E31 | 대표 메뉴·안내 가격·정적 사진 시드. 13곳·39개(S07·S14 없음)와 WebP 8장, 개발 PR #533 | FR-STO-02 #10~#11 · #13, NFR-07 · 08 | C27 계약 확정. 인증 후 Vercel 이미지 응답과 C27/A35 실제 연동 확인이 남음 |
| E32 | 쿠폰 적용 이력(구조·백필·기록·해제)과 같은 쿠폰 재사용, C21 지표 연계 | FR-CPN-05 #4 · FR-CPN-07 #1 · #11 · #12 · FR-CPN-14 #7, FR-ANL-09 #2, FR-RSV-02 · 03 | 12-04 최종 계약, [#534](https://github.com/Leave-421/alley-crm/issues/534). E28이 이 구조를 사용, D30 기금 보정 연동 |


## 아직 정하지 않은 것

- 크기 추정(스토리 포인트를 쓸지)
- 프론트 TypeScript 전환(정해지면 B1에서 반영), 배포 구성, 3D 보드 그리는 방식(화면 구조는 11-24 (4)에 정함) (ARCHITECTURE 「미결」)
- 미결 값이 걸린 이슈는 설정값의 임시 기본값으로 진행하고, 정해지면 값만 바꾼다: E5 거리 지수 β, E16 가상 손님 수
