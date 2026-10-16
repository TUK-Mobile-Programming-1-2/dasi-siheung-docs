# 테스트 실행 전략서 (Test Execution Strategy)

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 관리자 웹은 제외하며 이전 시제품 코드는 이관하지 않습니다.

**문서 버전**: v1.0.0 (Phase 1 Baseline)  
**작성일**: 2026-10-02  
**담당**: QA 담당 (feat/qa)  
**기준**:

- `docs/project/scope.md` (MVP 범위 및 협업 규칙)
- `docs/project/features.md` (Notion 정본 기능 F01~F21)
- `docs/decisions/0002-authentication-storage.md` (보안/인증 아키텍처)

---

## 1. 1단계 실행 경계 및 원칙

1. **실행 대상 없음 (No Executable Targets in Phase 1)**:
   - 현재 1단계에서는 기능 코드 작성, 서버 실행 및 배포가 일체 금지되어 있다.
   - 따라서 현 단계의 테스트 자동화 코드를 앱 구현처럼 임의로 작성하지 않으며, 향후 2단계 개발 시 즉각 투입할 수 있도록 **테스트 계층별 실행 구조, 검증 프로토콜, 동시성 하네스(Harness) 설계**를 우선 확립한다.
2. **사전 검증(Shift-Left QA)**:
   - 계약 문서(OpenAPI, Design Tokens, Screen List)의 논리적 모순, 누락된 예외 상태, 권한 우회 가능성을 정적 단계에서 선행 검출한다.

---

## 2. 테스트 피라미드 및 계층별 전략

```mermaid
flowchart TD
    E2E["Tier 4: E2E & 보안/접근성 회귀 테스트\n(Playwright, Compose a11y, BOLA Scanner)"]
    INT["Tier 3: 통합 및 동시성 락 테스트\n(Testcontainers PostgreSQL, Barrier Concurrency Harness)"]
    API["Tier 2: API 계층 계약 및 슬라이스 테스트\n(MockMvc, RestAssured, DTO Validation)"]
    UNIT["Tier 1: 도메인 단위 테스트\n(비즈니스 규칙, 날짜 구간 판정, 상태 머신)"]

    UNIT --> API --> INT --> E2E
```

---

### Tier 1. 도메인 단위 테스트 (Unit Tests)

- **대상**:
  - 백엔드 날짜 구간 교집합 판정 알고리즘 (`DateRange.overlapsWith`)
  - 공간 및 예약 생명주기 상태 머신 (`SpaceState`, `ApplicationState`)
  - DTO 입력 유효성 검증기 (가격 범위, 전화번호 형식, 악성 문자열 필터)
  - Android Compose 상태 변환기 (UiState Mapper) 및 포맷터
- **원칙**:
  - 외부 의존성(DB, 네트워크) 완전 격리, 100% 인메모리 순수 함수 검증.
  - 실행 시간: 전체 단위 테스트 스위트 10초 이내 완료.

---

### Tier 2. API 계약 및 슬라이스 테스트 (API Slice Tests)

- **대상**:
  - Spring Boot Controller 슬라이스 (`@WebMvcTest`)
  - 인가 및 권한 필터 (`SecurityFilterChain`, 세션·role·object ownership 인가 필터 (일반 회원은 ADR 0007 인증))
- **핵심 검증 시나리오**:
  - 비인증 요청 시 `401 Unauthorized` 검증.
  - 타인 리소스 접근 시 BOLA/IDOR 차단 및 `403 Forbidden` 검증.
  - 10MB 초과 및 비허용 MIME 파일 업로드 시 `413/400` 반환 검증.

---

### Tier 3. 통합 및 동시성 락 테스트 (Integration & Concurrency)

- **환경**: Spring Boot `@SpringBootTest` + `Testcontainers` (PostgreSQL 16).
- **중점 검증**: `DATE-02-CONC` (예약 승인 동시성 경합) 및 `TC-F12-02` (가격 네고 동시성 경합).

#### Barrier 기반 동시성 테스트 하네스 (Harness) 설계

동시성 결함을 포착하기 위해 단순 비동기 루프가 아닌 `java.util.concurrent.CyclicBarrier` 또는 `CountDownLatch`를 적용한다.

```java
// [개념 설계] 동시성 승인 테스트 하네스 (각 입력 유효·합의 완료·기존 점유 없음 전제)
public class ReservationConcurrencyTest {

    @Test
    void 동일_구간_신청_동시_승인_시_정확히_1건만_성공하고_중복_예약_방지() throws Exception {
        int numberOfThreads = 2;
        ExecutorService executor = Executors.newFixedThreadPool(numberOfThreads);
        CyclicBarrier barrier = new CyclicBarrier(numberOfThreads);
        AtomicInteger successCount = new AtomicInteger(0);
        AtomicInteger conflictCount = new AtomicInteger(0);

        Long spaceId = 1L;
        Long appAId = 101L; // 11/12 ~ 11/14 신청
        Long appBId = 102L; // 11/12 ~ 11/14 신청 (동일 구간)

        Runnable taskA = () -> {
            try {
                barrier.await(); // 두 스레드가 정확히 일치하는 순간 발화
                approvalService.approveApplication(appAId, ownerId);
                successCount.incrementAndGet();
            } catch (ConflictException e) {
                conflictCount.incrementAndGet();
            } catch (Exception e) {
                // 기타 예외 처리
            }
        };

        Runnable taskB = () -> {
            try {
                barrier.await();
                approvalService.approveApplication(appBId, ownerId);
                successCount.incrementAndGet();
            } catch (ConflictException e) {
                conflictCount.incrementAndGet();
            } catch (Exception e) {
            }
        };

        Future<?> f1 = executor.submit(taskA);
        Future<?> f2 = executor.submit(taskB);
        f1.get();
        f2.get();

        // [단언 1] 정확히 1건만 성공, 1건은 409 Conflict 발생
        assertThat(successCount.get()).isEqualTo(1);
        assertThat(conflictCount.get()).isEqualTo(1);

        // [단언 2] DB 무결성: 동일 기간에 APPROVED 상태의 레코드는 단 1건만 존재
        List<Reservation> approved = reservationRepository.findOverlapping(spaceId, "2026-11-12", "2026-11-14");
        assertThat(approved).hasSize(1);
    }
}
```

---

### Tier 4. E2E 및 모바일 접근성 (a11y) 검증

- **Android Compose UI & 접근성 테스트**:
  - `createComposeRule()` 기반 UI 테스트.
  - 터치 타겟 검증: 모든 상호작용 컴포넌트(버튼, 아이콘 등)의 최소 터치 바운드가 48dp x 48dp 이상인지 검증.
  - 시각 접근성: W3C WCAG 2.1 AA 기준 텍스트 및 핵심 아이콘 명도 대비비 4.5:1 이상 검증.
  - 스크린리더(TalkBack): 모든 이미지 및 인터랙티브 요소에 직관적인 `contentDescription` 부여 여부 검증.
  - 폰트 스케일링: 단말기 글꼴 200% 확대 시 텍스트 잘림(Clipping) 및 오버플로 방지.
- **관리자 웹 Playwright E2E**:
  - 관리자 로그인 -> 대시보드 통계 조회 (PII 미노출 검증).
  - 공간 검수 대기 목록 -> 승인/수정 요청 처리 워크플로우.
  - 신고 접수 -> 대상 유저 제재 처리 및 즉시 세션 차단 검증.

---

## 3. CI/CD 파이프라인 게이팅 및 통과 기준

모든 PR은 다음 품질 관문을 100% 통과해야만 기획·조정 담당에게 머지 요청될 수 있다:

1. **정적 검사 및 린트**:
   - 인프라 담당 도구 기반 `format:check`, `lint:markdown`, `lint:contracts`, `lint:secrets`, `lint:ownership` 무결 통과.
2. **테스트 커버리지 기준 (2단계)**:
   - 핵심 비즈니스 로직(승인 충돌, 날짜 겹침, RBAC 인가, 세션 만료): 라인 커버리지 95% 이상.
   - API 엔드포인트: 100% 커버리지.
3. **보안 감사 통과**:
   - OWASP 기반 서버 인가, OTP replay/purpose 결속, 계정 연결, 세션 폐기 회귀. Passkey 일반 회원 인증 시나리오는 legacy 비교자료.
   - PII 유출(로그 및 응답) 0건 확인.
