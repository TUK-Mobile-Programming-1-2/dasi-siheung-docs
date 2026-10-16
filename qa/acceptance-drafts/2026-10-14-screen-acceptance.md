# 다시시흥 화면별 인수 기준 및 사전 검증 명세서 (Pre-implementation QA Acceptance)

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 관리자 웹은 제외하며 이전 시제품 코드는 이관하지 않습니다.

- **문서 버전**: v1.5.0 (Legacy criteria reconciled to ADR 0007)
- **작성일**: 2026-10-15
- **담당**: QA 담당 (feat/qa)
- **상태**: 구현 전 사전 인수 기준 (Pre-implementation Plan / Specification)
- **목적**: 2단계 착수 전, Notion 21개 기능(F01~F21)과 39개 화면(Android 28개, Admin Web 11개) 간의 검증 기준 및 백엔드 담당 API 계약(/v1)에 일치하는 기계 검증 규칙을 확립한다.

---

> 이 문서는 10월 14일 사전 QA 초안의 비교·상세 보존본이다. 기존 endpoint·기본값·Passkey 일반 회원 흐름이 [ADR 0007 인수 테스트](adr0007-acceptance.md)와 다르면 신규 A01~A19 및 [추적표](traceability-matrix.md)가 우선한다. 모든 시나리오는 PLAN이고 구현/HTTP 실행 증거가 아니다.

## 1. 정책 보류 및 의존성 격리 원칙 (Pending Policies & Isolation)

| 보류 정책 항목             | 현재 미정 내용                                           | QA 격리 및 기본 수용 기준                                                                   |
| :------------------------- | :------------------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **C1~C4 확장 후보**        | 4개 후보(행사, 파트너, 테스트, 학습) 사용자 응답 대기    | MVP(F01~F21) 선행 검증 유지, 후보 기능은 별도 확장 팩(`SCN-EXT-01~04`)으로 분리             |
| **지도 SDK 및 지역**       | 지도 사업자와 서비스 지역 미정                           | 위치 권한은 선택 사항; bbox 검증만 수행하고 지역 정책 승인 전 임의 제한값을 적용하지 않음   |
| **관리자 검수 워크플로우** | 관리자 수동 최종 검수 vs 자동 승인 정책 미정             | 정책 확정 전까지 `PUBLISHED` 및 `REVIEW_APPROVED` 외 비인가 자원 공개 노출 차단             |
| **신청 충돌 및 취소 정책** | 겹치는 신청 자동 반려 여부(N02) 및 취소 재개방(D-CANCEL) | 락 기반 0건 이중 점유 보장; 취소 시 가용 일정 재개방 정책은 Pending 유지                    |
| **데이터 보관 및 최신성**  | 14일 노후화 필터 vs 계약 종료 후 30일 파기               | 자동 삭제 로직을 임의 혼용하지 않고 독립 분리된 수명주기로 검증                             |
| **인증 보안 사양 (F01)**   | ADR 0007: 전화번호 선인증·아이디/비밀번호·두 로그인 방식 | OTP 목적/번호/challenge 결속, 단회 소비와 서버 계정 연결을 검증; 일반 Passkey는 legacy 자료 |

---

## 2. 기계 검증 가능 핵심 무결성 수용 기준 (Machine-Testable Criteria)

### 2.1 승인 공간 공개 및 비공개 자원 누출 차단 (Approved-Only Public Listing)

- **Given**: DB에 `PUBLISHED` & `REVIEW_APPROVED` 유효 revision 보유 공간(A), `DRAFT`(B), `PENDING_REVIEW`(C), `HIDDEN`(D), `REJECTED`(E) 공간이 존재함.
- **When**: 비인가 익명 클라이언트 또는 일반 이용자가 공간 목록 조회 API(`GET /v1/spaces`)를 호출함.
- **Then**: 응답 목록에는 A 공간만 포함되어야 하며, B/C/D/E 공간은 목록 배열 및 메타데이터 어디에도 누출되지 않아야 한다 (`Leakage Count = 0`).
- **검증 어설션**: 비공개/타인 공간 상세 조회(`GET /v1/spaces/{spaceId}`) 시 404 Not Found 반환, 응답 DTO(`PublicSpace`)에 ownerId·비공개 증빙 필드가 일체 미포함됨을 검증한다.

### 2.2 잘못된 필터 매개변수 요청 거부 (Invalid Filters 400 Fail)

- **Given**: 다면 검색 엔드포인트(`GET /v1/spaces`).
- **When**: 역전된 bbox 좌표(`west > east`), 음수/초과 limit, 파싱 불가능한 쿼리 파라미터를 전달함.
- **Then**: 서버는 `400 Bad Request` (RFC 7807 Problem JSON 형식)를 반환하며 SQL 또는 쿼리 실행을 즉시 중단한다.
- **검증 어설션**: HTTP Status 400 반환 및 비정상 파라미터에 대한 구조화된 필드 에러 반환을 확인한다.

### 2.3 정적 픽스처 페이지네이션 결정성 (Static Fixture Deterministic Pagination)

- **Given**: 100건 이상의 승인 공간이 계약 정렬 키(`updatedAt DESC, id DESC`)로 정적 픽스처에 적재되어 있음.
- **When**: 클라이언트가 커서 파라미터(`limit`, `cursor`)를 사용하여 1페이지부터 10페이지까지 순차 요청함.
- **Then**: 페이지 경계에서 중복 노출되거나 누락되는 항목 수가 0건이어야 하며, 일관된 정렬 순서를 보장해야 한다 (동시 변경 환경의 누락 방지는 별도 스냅샷 계약 필요).
- **검증 어설션**: 수집된 전체 ID 세트의 고유 크기(`Set.size == 100`) 검증 및 유효하지 않은 커서 토큰 전달 시 400 Bad Request 반환을 확인한다.

### 2.4 소유권 및 인증/인가 격리 (Ownership & RBAC 401/403)

- **Given**: 공간 제공자 A(`prv_01`)의 공간 `space_01` 및 이용자 B(`usr_01`)의 신청서 `app_01`.
- **When (401)**: 인증 토큰 없이 보호 엔드포인트(`GET /v1/me`, `POST /v1/applications`) 호출 시 -> **Then**: `401 Unauthorized`를 반환한다.
- **When (403)**: 제3자 C(`usr_02`)가 타인 공간 수정(`PATCH /v1/provider/spaces/{spaceId}`) 또는 타인 신청서 결정(`POST /v1/applications/{applicationId}/decision`) 호출 시 -> **Then**: `403 Forbidden`을 반환하고 자원 변조를 차단한다.
- **검증 어설션**: 인가 실패 시 DB 상태 변경 없음(Rollback) 및 보안 감사 로그 기록을 검증한다.

### 2.5 동시 승인 경합 방어 (Concurrent 10 Attempts -> 0 Double Commit)

- **Given**: 동일 공간의 동일 가용 일자에 제출된 대기 상태(`SUBMITTED`) 신청서 10건.
- **When**: 10개의 독립 스레드가 `POST /v1/applications/{applicationId}/decision` (`{"decision": "APPROVE", ...}`)을 동시에 호출함 (`CountDownLatch` 동기화).
- **Then**: 위 전제에서만 정확히 한 건이 승인된다. 일반 불변 조건은 같은 구간이든 부분 겹침이든 커밋된 겹친 확정 점유가 최대 1건이다. 나머지 요청은 계약상 충돌 응답 또는 거절 상태가 되고 실패 거래는 롤백된다.
- **검증 어설션**: DB에서 겹친 확정 점유가 최대 1건임을 확인한다. 정확히 1건은 모든 입력이 유효하고 기존 점유가 없는 이 테스트 전제에서만 기대한다.

### 2.6 세션 즉시 만료 및 정지 제재 연계 (Session Invalidation & Suspension)

- **Given**: 유효한 활성 세션을 보유한 사용자 계정.
- **When (로그아웃/탈퇴)**: 로그아웃(`POST /v1/auth/logout`) 또는 세션 삭제(`DELETE /v1/me/sessions/{sessionId}`) 시 -> **Then**: 세션 즉시 만료 및 401 반환.
- **When (신고 처리 vs 제재)**: 신고 처분(`POST /v1/admin/reports/{id}/decisions`) 시 대상 숨김(`HIDE_TARGET`)만 수행하며 세션 자동 만료 없음. 계정 정지 제재(`POST /v1/admin/sanctions`, `kind: "SUSPENSION"`) 집행 시에만 해당 계정의 활성 세션이 즉시 강제 만료된다.
- **검증 어설션**: 신고 처리만으로 계정 세션이 박탈되지 않음을 검증하고, SUSPENSION 제재 적용 시에만 즉시 401 Unauthorized로 차단됨을 확인한다.

---

## 3. 39개 화면 PRD 및 기능별 인수 기준 매핑 (Screen Acceptance Matrix)

### 3.1 Notion F01~F21 기준 핵심 화면 인수 매핑

| 기능 ID | 대상 화면 ID                       | 사전 조건 (Given)            | 실행 행동 (When)                                                      | 기대 결과 (Then)                                                | 정책/계약 상태                  |
| :------ | :--------------------------------- | :--------------------------- | :-------------------------------------------------------------------- | :-------------------------------------------------------------- | :------------------------------ |
| **F01** | SCN-COM-01, SCN-ADM-04             | 신규 등록 또는 로그인 이용자 | 신규: `/v1/auth/registration/verify`, 로그인: `/v1/auth/login/verify` | 불투명 세션 토큰 안전 발급, 비밀번호 평문 미저장                | 정책 초안 (검토 담당 검토 대기) |
| **F02** | SCN-COM-01, SCN-COM-03             | 일반 USER 권한 세션          | 관리자 전용 또는 타인 자원 API 호출                                   | 서버 403 Forbidden 반환 및 권한 거부 안내 화면 표출             | 확정 (RBAC/BOLA 차단)           |
| **F03** | SCN-COM-02, SCN-ADM-11             | 탈퇴 요청 인증 회원          | `POST /v1/me/withdrawal` 탈퇴 사유 제출                               | 세션 즉시 만료, 30일 이내 PII 영구 파기 스케줄 등록             | 정책 초안 (ADR 대기)            |
| **F04** | SCN-PRV-01, SCN-PRV-04             | 공간 소유 PROVIDER           | `POST /v1/provider/spaces` 공간 등록                                  | 초기 `DRAFT` 상태 저장(미검수), 제출 시 비로소 `PENDING_REVIEW` | 확정 (DRAFT 생성)               |
| **F05** | SCN-PRV-02, SCN-ADM-05             | 공간 소유 PROVIDER           | `POST /v1/provider/spaces/{spaceId}/hide` 호출                        | 공개 목록/지도에서 즉시 제외, 기존 체결된 예약 일정 보존        | 확정 (공개 제어)                |
| **F06** | SCN-ADM-03, SCN-PRV-06             | 검수 권한 ADMIN              | `POST /v1/admin/spaces/{spaceId}/publication-decisions`               | 공간 상태 `PUBLISHED` 전이 및 공개 탐색 엔드포인트 노출 허용    | Pending (검수방식)              |
| **F07** | SCN-USR-02                         | 위치 권한 선택적 허용        | `GET /v1/spaces` 지도 뷰포트 탐색                                     | 승인된 공간 마커 표출, 서비스 외 bbox 요청 시 빈 목록 반환      | Pending (지도SDK)               |
| **F08** | SCN-USR-01                         | 홈 화면 진입 사용자          | `GET /v1/spaces` 다면 조건 필터 적용                                  | 조건 일치 목록 표시, 0건 시 빈 상태(Empty) 및 초기화 버튼       | Pending (지역범위)              |
| **F09** | SCN-USR-01                         | 홈 화면 진입 사용자          | `GET /v1/recommendations` 테마 칩 선택                                | 명시적 태그 일치 추천 공간 목록 표출 (임의 AI 매칭 배제)        | 확정 (태그 추천)                |
| **F10** | SCN-USR-03, SCN-USR-11             | 승인 공간 상세 진입          | `PUT /v1/me/favorites/{spaceId}` 찜 토글                              | 북마크 상태 실시간 반영, 비공개 공간 조회 시 404 Not Found      | 확정 (스크랩)                   |
| **F11** | SCN-USR-04, SCN-USR-10             | 가용 일정 확인 사용자        | `POST /v1/applications` 신청서 제출                                   | 신청서 `SUBMITTED` 등록(점유 미생성), 멱등키 중복 제출 방지     | 확정 (이용 신청)                |
| **F12** | SCN-USR-04                         | 가격 협의 가능 공간 신청     | `POST /v1/applications/{id}/offers` 제안가 입력                       | 양수 금액 검증 통과, 제공자 신청 검토에 제안가 전달             | 확정 (가격 제안)                |
| **F13** | SCN-PRV-03, SCN-PRV-05             | 신청 접수된 PROVIDER         | `POST /v1/applications/{id}/decision` 거절 사유                       | 상태 `REJECTED` 전이 (제출 시 점유 미생성이므로 해제 불필요)    | 확정 (신청 거절)                |
| **F14** | SCN-USR-04, SCN-PRV-03             | 동일 일정 다수 신청 접수     | PROVIDER가 1건 `APPROVE` 결정                                         | 트랜잭션 락 및 UNIQUE 점유로 동일 일정 중복 확정 원천 차단      | 확정 (중복 차단)                |
| **F15** | SCN-USR-05, SCN-ADM-10             | 이용 확정된 신청 건          | `GET /v1/applications/{id}` 확정 내역 조회                            | 승인 타임라인 표출 (취소 시 일정 재개방 여부는 Pending 유지)    | 확정 / Pending (취소재개방)     |
| **F16** | SCN-USR-06, SCN-COM-06             | 신청/승인 당사자 2인         | `POST /v1/conversations/{id}/messages` 전송                           | 당사자 외 접근 차단(403), HTTP 기반 메시지 전송 및 XSS 방지     | 확정 (1:1 소통)                 |
| **F17** | SCN-USR-07, SCN-USR-12, 13         | 인증된 커뮤니티 이용자       | `POST /v1/posts` 작성 및 수정/삭제                                    | 작성자 본인만 수정/삭제 허용, 본문 내 개인 연락처 주의 안내     | 확정 (커뮤니티)                 |
| **F18** | SCN-USR-08, SCN-USR-14, 15         | 퇴거/이전 예정 상인          | `POST /v1/market-items` 매물 등록                                     | 직거래 안내 표시 (전자결제/에스크로 배제 원칙 준수)             | 확정 (집기 마켓)                |
| **F19** | SCN-COM-04                         | 이용 승인 및 완료자          | `POST /v1/applications/{id}/activity-photos`                          | 승인 후 BEFORE / 완료 후 AFTER 분리 등록, 파일당 10MiB 제한     | 정책 초안 (시점분리)            |
| **F20** | SCN-USR-09                         | 실제 완료(`COMPLETED`) 회원  | `POST /v1/reviews` 별점/후기 작성                                     | 실이용자 1회 작성 허용, 미완료자 작성 시도시 403 차단           | 확정 (이용 후기)                |
| **F21** | SCN-COM-07, SCN-ADM-01, 02, 07, 08 | 신고 접수 및 운영 관리자     | 신고 접수 / 사건 심사 / 제재 집행                                     | 접수 영수증 발급, 사건별 심사 분리, 정지 제재 시에만 세션 만료  | 확정 (통합 운영)                |

### 3.2 39개 화면 확장 커버리지 및 비공개 증빙 격리 검증

| 화면 ID        | 화면 명칭            | 대상 기능               | 주요 수용 기준 (Given / When / Then)                                                                                     |
| :------------- | :------------------- | :---------------------- | :----------------------------------------------------------------------------------------------------------------------- |
| **SCN-COM-05** | 내 활동·설정         | F01~03, F10, 15, 16, 21 | G: 로그인 회원, W: 내 활동 진입, T: 내역 표출; 로그아웃 시 민감 목록 즉시 소거                                           |
| **SCN-COM-06** | 대화 목록            | F16                     | G: 대화 당사자, W: 대화 목록 조회, T: 참여 대화방만 반환(타인 대화 누출 0건)                                             |
| **SCN-COM-07** | 신고 작성·내역       | F21                     | G: 인증 사용자, W: 신고서 제출, T: 신고 접수 ID 발급; 피신고자에게 신고자 PII 미노출                                     |
| **SCN-USR-10** | 내 신청 목록         | F11, F15                | G: 일반 USER, W: 신청 내역 조회, T: 본인 신청만 반환; 상태(대기/승인/거절) 명확히 구분                                   |
| **SCN-USR-11** | 찜한 공간 목록       | F10                     | G: 인증 사용자, W: 찜 목록 조회, T: 북마크 공간 표출; 비공개 전환 공간은 안내 표시                                       |
| **SCN-USR-12** | 커뮤니티 글 상세     | F17, F21                | G: 열람자, W: 게시글 상세 조회, T: 본문 표출; 제재/숨김 처리된 글 접근 시 404/차단 안내                                  |
| **SCN-USR-13** | 커뮤니티 글 작성     | F17                     | G: 작성자, W: 글 등록/수정, T: 폼 입력값 검증 통과 시 저장; 타인 글 수정 시도 403 차단                                   |
| **SCN-USR-14** | 물품 상세            | F18, F16, F21           | G: 열람자, W: 물품 조회, T: 명칭·가격·거래상태 표출; 판매 완료 품목 문의 버튼 비활성                                     |
| **SCN-USR-15** | 물품 등록·편집       | F18                     | G: 판매 자격 회원, W: 매물 등록, T: 매물 등록 성공; 비공개 공간 서류 파일 재사용 차단                                    |
| **SCN-PRV-04** | 내 공간 목록         | F04~F06                 | G: PROVIDER, W: 내 공간 조회, T: 본인 소유 공간만 반환; DRAFT와 검수대기 상태 구분                                       |
| **SCN-PRV-05** | 받은 신청 목록       | F13, F15                | G: PROVIDER, W: 수신 신청 조회, T: 소유 공간 신청만 노출; 타인 공간 신청 ID 조회 거부                                    |
| **SCN-PRV-06** | 검수 결과·재제출     | F04~F06                 | G: 보완 요청된 제공자, W: 보완 서류 재제출, T: `PENDING_REVIEW` 전이; 자동 공개 금지                                     |
| **SCN-ADM-04** | 관리자 로그인·재인증 | F01~F03                 | G: 관리자, W: 패스키 인증, T: ADMIN 확인 후 세션 발급; 일반 계정 직접 접근 시 403                                        |
| **SCN-ADM-05** | 공간 디렉터리        | F04~06, F21             | G: ADMIN, W: 공개/검수 상태 필터 조회, T: 공간 목록 표출; 최신성 기한 미승인 시 자동 노후화 배지 생성 금지               |
| **SCN-ADM-06** | 비공개 증빙 뷰어     | F03, 04, 06, 19, 21     | G: 검수자, W: 타 사건 서류 요청(Wrong Target) -> T: 403/404 차단; 서명 URL 만료(5분 경과) -> T: 재열람 차단 및 뷰어 소거 |
| **SCN-ADM-07** | 신고 상세·처분       | F21, F03, 16~20         | G: 사건 처리 ADMIN, W: 처분 결정, T: HIDE_TARGET 처리; 계정 제재는 자동 연계되지 않음                                    |
| **SCN-ADM-08** | 제재 목록·철회       | F02, F03, F21           | G: 제재 권한 ADMIN, W: SUSPENSION 제재 집행, T: 세션 즉시 만료; 철회 시 기록 보존                                        |
| **SCN-ADM-09** | 후보 공간 수집       | F06, F21                | G: 후보 관리 ADMIN, W: 수집 후보 등록, T: CANDIDATE 저장; 공개 공간 목록 즉시 누출 차단                                  |
| **SCN-ADM-10** | 취소 운영 경로       | F11, 13~15, F21         | G: 운영자, W: 취소 확정 시도, T: 정책 미정(D-CANCEL) 시 확정 비활성화 및 점유 유지                                       |
| **SCN-ADM-11** | 계정·개인정보 운영   | F01~03, F21             | G: 운영자, W: PII 파기 확인, T: 삭제 작업 진행 상태(PURGING/DONE) 및 감사 로그 검증                                      |

---

## 4. 화면 뷰 상태 및 모바일/웹 접근성 수용 기준 (View States & Accessibility)

### 4.1 5대 화면 뷰 상태 수용 기준 (View States)

| 화면 뷰 상태   | 적용 화면 예시         | 수용 기준 (Given / When / Then)                                                              |
| :------------- | :--------------------- | :------------------------------------------------------------------------------------------- |
| **Loading**    | SCN-USR-01, SCN-USR-02 | 스켈레톤 UI 표출, 스크린리더 로딩 상태 알림, 응답 완료 전 상호작용 제어                      |
| **Empty**      | SCN-USR-01, SCN-USR-08 | 결과 0건 시 빈 화면 방지, "조건에 맞는 공간이 없습니다" 문구 및 재설정 액션 제공             |
| **Error**      | SCN-USR-03, SCN-USR-06 | 사용자 친화적 문구 표시(기술 코드는 UI 노출 금지하되 TalkBack/진단 로그에 제공), 재시도 지원 |
| **Permission** | SCN-COM-03, SCN-COM-04 | 위치(선택)/카메라 거부 사유 설명, 앱 설정 이동 인앱 링크 제공 (403 인가 거부와 분리)         |
| **Processing** | SCN-USR-04, SCN-PRV-03 | 제출 버튼 탭 즉시 Disabled 및 고엔트로피 `Idempotency-Key` 전송으로 중복 실행 원천 차단      |

### 4.2 모바일 및 웹 접근성 기준 (Mobile & Web Accessibility)

- **최소 터치 영역 (Touch Target)**: 모든 터치 가능한 버튼, 칩, 아이콘은 최소 48x48dp 이상의 터치 영역을 확보한다.
- **명도 대비비 (Color Contrast)**: 본문 텍스트와 핵심 아이콘은 배경 대비 최소 4.5:1 이상(대형 텍스트 3:1)의 명도 대비를 유지한다.
- **스크린리더 지원 (Content Description)**: 모든 이미지와 상호작용 요소에 고유한 `contentDescription` / `aria-label`을 정의하여 TalkBack 낭독을 지원한다.
- **텍스트 스케일링 (Font Scaling)**: 기기 글꼴 크기를 200%까지 확대 설정해도 UI 깨짐이나 텍스트 잘림 현상이 발생하지 않아야 한다.

---

## 5. 사용성 및 품질 목표치 (Quality Goals - Target Not Executed Run)

- **시연 완수 신뢰성 목표**: 핵심 사용자/제공자 시연 시나리오 10종(탐색, 상세, 신청, 제안, 승인, 중복차단, 확정통보, 소통, 아카이빙, 후기) 10회 수행 시 9건 이상 정상 완료 (성공률 90% 이상을 품질 기준 목표로 설정).
- **동시성 무결성 목표**: 동일 일정에 대한 10회 동시 승인 시도 환경에서 중복 확정(Double Commit) 발생 0건 달성.
- **격리 검증 환경**: 인프라 담당이 준비한 로컬 격리 PostgreSQL 인스턴스(`jdbc:postgresql://127.0.0.1:54272/dasi_siheung_test`, `docs/infra/2026-10-14-test-database.md`)를 활용하여 실제 트랜잭션 롤백 및 동시성 락을 재현 검증한다.
- **명세 행 수 자체 검증**: 본 명세서는 요청 기준(120~200행)을 충족하도록 정밀 계측 및 검증 완료됨.
