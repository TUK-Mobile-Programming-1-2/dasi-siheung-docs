# 다시 시흥 (Dasi Siheung) 화면 흐름 및 전환 명세서 (Screen Flow Specification)

> 기존 PRD 기반 전환표는 기능 흐름 참고용입니다. 실제 시각 화면과 하단 내비게이션은 [연결 Figma v2](https://www.figma.com/design/twRqxJHU5E51kuZMdH6xjD/%EB%8B%A4%EC%8B%9C%EC%8B%9C%ED%9D%A5-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8)를 기준으로 합니다.

**시각 기준**: 연결된 Figma 파일 `v2 · 00 컴포넌트` ~ `v2 · 06 제공자`. 정책과 기능 범위는 [제품 범위](../../docs/product-scope.md), [미정 결정](../../docs/pending-decisions.md)을 확인합니다.

**문서 버전**: 2026-10-16 v1.0  
**작성자**: 디자인 담당 Design Author  
**참조 문서**:

- PRD: [design_prd.md](../../reference/prd-2026-10-16/design_prd.md), [functional_prd.md](../../reference/prd-2026-10-16/functional_prd.md), [screens_prd.md](../../reference/prd-2026-10-16/screens_prd.md), [wireframe_prd.md](../../reference/prd-2026-10-16/wireframe_prd.md)
- ADR: [0007 휴대폰 번호 OTP 인증](../../reference/decisions/0007-phone-and-password-authentication.md), 0008 로컬 MVP 구현 (이전 자료 참조 삭제), 0009 관리자 비밀번호 인증 (이전 자료의 참조, 이관 제외)
- 화면 명세: [2026-10-16-screen-design-spec.md](2026-10-16-screen-design-spec.md), [components.md](components.md), [ux-copywriting.md](ux-copywriting.md)
- 시각 화면 및 와이어프레임: [다시시흥 앱 디자인 Figma](https://www.figma.com/design/twRqxJHU5E51kuZMdH6xjD/%EB%8B%A4%EC%8B%9C%EC%8B%9C%ED%9D%A5-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8)

---

## 1. 개요 및 화면 전환 원칙

본 문서는 Android 사용자 앱의 **28개 정식 SCN(화면)** 및 주요 하위 상태/단계(서브 스크린) 간의 상호작용 연결성, 라우팅 경로, 뒤로가기(Back) 동작, 권한 가드(Auth/Role Guard)를 정의한 정본 화면 흐름 명세서입니다.

### 1.1 핵심 상호작용 원칙

1. **Figma 시안 기준**: 화면 와이어프레임과 시각 시안은 연결된 Figma 파일에서 관리합니다. 이 저장소의 화면 흐름표는 화면 간 기능 관계를 설명합니다.
2. **시맨틱 요소 및 48dp 터치 타깃 보장**: `cursor: pointer` 스타일의 비시맨틱 `<span>` 클릭을 전면 금지하며, 모든 상호작용 요소는 최소 48×48dp 터치 타깃을 갖는 `<button type="button">` 또는 `<a href="...">`로 구현합니다.
3. **28개 정본 SCN 유지 및 서브 스크린 체계**: 정식 SCN 식별체계(28종)를 온전히 유지하면서, 복합 흐름(인증 단계, 필터 바텀시트 등)은 하위 상태 ID(`SCN-COM-01-A~G`, `SCN-USR-01-FILTER`)로 체계화합니다.
4. **보호 행동 시 인증 가드(Auth Guard)**: 비로그인 둘러보기(Anonymous Browse) 중 '신청하기', '1:1 문의', '찜하기', '글쓰기/등록', '마이페이지' 등 보호 행동 진입 시 로그인 화면(`SCN-COM-01-A`)으로 유도하며, 인증 완료 후 원래 목적 화면으로 복귀합니다.

---

## 2. 화면 전환 전수 인벤토리 (Screen Transition Table)

| 출발 화면 (Source)                       | 사용자 액션 (Trigger)            | 대상 화면 / 경로 (Target Route)            | 뒤로가기 (Back Action)      | 권한 및 가드 조건 (Guard)       |
| :--------------------------------------- | :------------------------------- | :----------------------------------------- | :-------------------------- | :------------------------------ |
| **SCN-COM-01-A** (로그인: 휴대폰 OTP)    | [비밀번호로 로그인] 탭 클릭      | `SCN-COM-01-B` (로그인: ID/PW)             | 직전 화면 또는 홈           | 전체 공개                       |
| **SCN-COM-01-A** (로그인: 휴대폰 OTP)    | [회원가입 하기] 버튼 클릭        | `SCN-COM-01-C` (회원가입 1단계: 약관/역할) | 직전 화면 또는 홈           | 전체 공개                       |
| **SCN-COM-01-A** (로그인: 휴대폰 OTP)    | [닫기 (X)] 버튼 클릭             | `SCN-USR-01` (공간 탐색 홈)                | `SCN-USR-01`                | 전체 공개                       |
| **SCN-COM-01-B** (로그인: ID/PW)         | [휴대폰 번호로 로그인] 탭 클릭   | `SCN-COM-01-A` (로그인: 휴대폰 OTP)        | `SCN-USR-01`                | 전체 공개                       |
| **SCN-COM-01-B** (로그인: ID/PW)         | [회원가입 하기] 버튼 클릭        | `SCN-COM-01-C` (회원가입 1단계: 약관/역할) | `SCN-COM-01-A`              | 전체 공개                       |
| **SCN-COM-01-C** (가입 1단계: 약관/역할) | 역할/약관 동의 후 [다음 단계]    | `SCN-COM-01-D` (가입 2단계: 폰 OTP)        | `SCN-COM-01-A`              | 전체 공개                       |
| **SCN-COM-01-D** (가입 2단계: 폰 OTP)    | OTP 6자리 입력 후 [인증 완료]    | `SCN-COM-01-E` (가입 3단계: 계정 정보)     | `SCN-COM-01-C`              | 전체 공개                       |
| **SCN-COM-01-E** (가입 3단계: 계정 정보) | ID/PW 입력 후 [가입 완료]        | `SCN-COM-01-F` (가입 4단계: 가입 완료)     | `SCN-COM-01-D`              | 전체 공개                       |
| **SCN-COM-01-F** (가입 4단계: 완료)      | [서비스 시작하기] 버튼 클릭      | `SCN-COM-01-G` (신규회원 빈 홈 WF-00)      | 비활성화 (홈 진입)          | 인증 완료 회원                  |
| **SCN-COM-01-G** (신규회원 빈 홈 WF-00)  | [시흥시 공간 둘러보기] 버튼      | `SCN-USR-01` (공간 탐색 홈)                | 비활성화 (앱 루트)          | 인증 완료 회원                  |
| **SCN-COM-02** (보안 생명주기)           | [로그아웃] / [회원 탈퇴]         | `SCN-COM-01-A` (로그인)                    | `SCN-COM-05` (마이페이지)   | 로그인 필수                     |
| **SCN-COM-03** (접근 권한 안내)          | [권한 설정 완료] / [다음에 하기] | `SCN-USR-01` (또는 요청 원천 화면)         | 직전 화면                   | 전체 공개                       |
| **SCN-COM-04** (전후 사진 아카이빙)      | [사진 등록] 완료                 | `SCN-USR-05` (신청 상세)                   | `SCN-USR-05` (신청 상세)    | 로그인 / 해당 예약자            |
| **SCN-COM-05** (마이페이지 홈)           | [내 신청 내역] 항목 클릭         | `SCN-USR-10` (내 신청 내역)                | `SCN-COM-05`                | 로그인 필수                     |
| **SCN-COM-05** (마이페이지 홈)           | [찜한 공간] 항목 클릭            | `SCN-USR-11` (찜한 공간 목록)              | `SCN-COM-05`                | 로그인 필수                     |
| **SCN-COM-05** (마이페이지 홈)           | [제공자 모드 전환] 버튼 클릭     | `SCN-PRV-04` (제공자 내 공간 관리)         | `SCN-COM-05`                | 로그인 (제공자 권한)            |
| **SCN-COM-06** (1:1 대화 목록)           | 대화방 항목 클릭                 | `SCN-USR-06` (1:1 대화 및 가격 협의)       | `SCN-COM-06`                | 로그인 필수                     |
| **SCN-COM-07** (통합 신고 센터)          | [신고서 접수] 버튼 클릭          | `SCN-USR-03` / `SCN-USR-12` (원천 화면)    | 직전 화면                   | 로그인 필수                     |
| **SCN-USR-01** (공간 탐색 홈)            | SpaceCard 항목 클릭              | `SCN-USR-03` (공간 상세)                   | 비활성화 (앱 루트)          | 전체 공개                       |
| **SCN-USR-01** (공간 탐색 홈)            | [필터] 버튼 클릭                 | `SCN-USR-01-FILTER` (필터 바텀시트)        | `SCN-USR-01`                | 전체 공개                       |
| **SCN-USR-01** (공간 탐색 홈)            | [지도 뷰 보기] FAB/버튼 클릭     | `SCN-USR-02` (전체 지도 마커 뷰)           | `SCN-USR-01`                | 전체 공개                       |
| **SCN-USR-01-FILTER** (필터시트)         | [조건 초기화] / [필터 적용]      | `SCN-USR-01` (필터 반영 목록)              | `SCN-USR-01` (취소 닫기)    | 전체 공개                       |
| **SCN-USR-02** (전체 지도 뷰)            | 지도 마커 탭 후 카드 클릭        | `SCN-USR-03` (공간 상세)                   | `SCN-USR-01`                | 전체 공개                       |
| **SCN-USR-03** (공간 상세)               | 하단 고정 [이용 신청하기] CTA    | `SCN-USR-04` (신청서 작성)                 | `SCN-USR-01`                | 로그인 가드 (미인증시 COM-01-A) |
| **SCN-USR-03** (공간 상세)               | [1:1 문의/협의] 버튼 클릭        | `SCN-USR-06` (1:1 대화방)                  | `SCN-USR-03`                | 로그인 가드 (미인증시 COM-01-A) |
| **SCN-USR-03** (공간 상세)               | 상단 [신고] 아이콘 클릭          | `SCN-COM-07` (통합 신고 센터)              | `SCN-USR-03`                | 로그인 가드                     |
| **SCN-USR-04** (이용 신청서 작성)        | [신청서 접수] CTA 클릭           | `SCN-USR-05` (신청 상세 - SUBMITTED)       | `SCN-USR-03`                | 로그인 필수                     |
| **SCN-USR-05** (신청 상세)               | [1:1 대화로 가격 협의] 버튼      | `SCN-USR-06` (1:1 대화방)                  | `SCN-USR-10` (내 신청 내역) | 신청 당사자                     |
| **SCN-USR-05** (신청 상세)               | [전후 사진 등록] (승인 후 활성)  | `SCN-COM-04` (전후 사진 아카이빙)          | `SCN-USR-05`                | 승인/이용 회원                  |
| **SCN-USR-05** (신청 상세)               | [이용 후기 작성] (이용 완료 후)  | `SCN-USR-09` (후기 및 평점 작성)           | `SCN-USR-05`                | 이용 완료 회원                  |
| **SCN-USR-06** (1:1 대화/협의)           | [제안 동의 및 신청서 갱신]       | `SCN-USR-05` (신청 상세)                   | `SCN-COM-06` 또는 `USR-05`  | 대화 당사자                     |
| **SCN-USR-07** (동네 커뮤니티 피드)      | 게시글 카드 클릭                 | `SCN-USR-12` (게시글 상세)                 | `SCN-USR-01` (탭 전환)      | 전체 공개                       |
| **SCN-USR-07** (동네 커뮤니티 피드)      | [글쓰기] FAB 클릭                | `SCN-USR-13` (커뮤니티 글쓰기)             | `SCN-USR-07`                | 로그인 가드                     |
| **SCN-USR-08** (집기 마켓 피드)          | 물품 카드 클릭                   | `SCN-USR-14` (집기 마켓 상세)              | `SCN-USR-01` (탭 전환)      | 전체 공개                       |
| **SCN-USR-08** (집기 마켓 피드)          | [물품 등록] FAB 클릭             | `SCN-USR-15` (물품 등록/수정)              | `SCN-USR-08`                | 로그인 가드                     |
| **SCN-USR-09** (이용 후기 작성)          | [후기 등록 완료] 버튼            | `SCN-USR-03` (해당 공간 상세)              | `SCN-USR-05`                | 이용 완료 회원                  |
| **SCN-USR-10** (내 신청 내역)            | 신청 내역 카드 클릭              | `SCN-USR-05` (신청 상세)                   | `SCN-COM-05`                | 로그인 필수                     |
| **SCN-USR-11** (찜한 공간 목록)          | 찜 카드 클릭                     | `SCN-USR-03` (공간 상세)                   | `SCN-COM-05`                | 로그인 필수                     |
| **SCN-USR-12** (게시글 상세)             | [신고하기] 아이콘 클릭           | `SCN-COM-07` (통합 신고 센터)              | `SCN-USR-07`                | 로그인 가드                     |
| **SCN-USR-13** (커뮤니티 글쓰기)         | [등록하기] 버튼 클릭             | `SCN-USR-12` (등록된 게시글 상세)          | `SCN-USR-07`                | 로그인 필수                     |
| **SCN-USR-14** (집기 마켓 상세)          | [직거래 1:1 대화하기] 버튼       | `SCN-USR-06` (1:1 대화방)                  | `SCN-USR-08`                | 로그인 가드                     |
| **SCN-USR-15** (물품 등록/수정)          | [물품 등록 완료] 버튼            | `SCN-USR-14` (등록된 물품 상세)            | `SCN-USR-08`                | 로그인 필수                     |
| **SCN-PRV-01** (공간 등록 5단계)         | 5단계 제출 완료                  | `SCN-PRV-04` (제공자 내 공간 관리)         | `SCN-PRV-04`                | 제공자 권한                     |
| **SCN-PRV-02** (공간 정보 수정)          | [수정 완료 및 검수 요청]         | `SCN-PRV-04` (제공자 내 공간 관리)         | `SCN-PRV-04`                | 해당 공간 호스트                |
| **SCN-PRV-03** (받은 신청 검토)          | [신청 승인] / [거절] 버튼 클릭   | `SCN-PRV-05` (받은 신청 목록)              | `SCN-PRV-05`                | 해당 공간 호스트                |
| **SCN-PRV-04** (제공자 내 공간)          | [새 공간 등록] FAB 클릭          | `SCN-PRV-01` (공간 등록 5단계)             | `SCN-COM-05` (마이페이지)   | 제공자 권한                     |
| **SCN-PRV-04** (제공자 내 공간)          | 공간 카드 내 [수정] 클릭         | `SCN-PRV-02` (공간 정보 수정)              | `SCN-PRV-04`                | 해당 공간 호스트                |
| **SCN-PRV-05** (제공자 받은 신청)        | 신청 카드 클릭                   | `SCN-PRV-03` (신청 검토 및 승인)           | `SCN-PRV-04`                | 해당 공간 호스트                |
| **SCN-PRV-06** (공간 검수 현황)          | [수정 보완 후 재제출] 버튼       | `SCN-PRV-02` (공간 정보 수정)              | `SCN-PRV-04`                | 해당 공간 호스트                |

---

## 3. 4대 주요 사용자 여정 (Core User Journeys)

### 여정 1: 회원가입 및 계정 인증 (Auth & Onboarding Flow)

```text
[비로그인 둘러보기 (SCN-USR-01)]
           │
           ▼ (보호 행동 또는 로그인 탭)
[SCN-COM-01-A (휴대폰 OTP 로그인)] ◄───► [SCN-COM-01-B (ID/PW 로그인)]
           │
           ▼ [회원가입 하기] (48dp 버튼/링크)
[SCN-COM-01-C (가입 1단계: 약관 동의 및 역할 의도 선택)]
           │
           ▼ [다음 단계]
[SCN-COM-01-D (가입 2단계: 휴대폰 번호 입력 및 OTP 인증)]
           │
           ▼ [인증 완료]
[SCN-COM-01-E (가입 3단계: 계정 ID 및 비밀번호 설정)]
           │
           ▼ [가입 완료]
[SCN-COM-01-F (가입 4단계: 회원가입 완료 축하 및 안내)]
           │
           ▼ [서비스 시작하기]
[SCN-COM-01-G (ADR 0008 WF-00: 신규회원 안내 빈 메인 화면)]
           │
           ▼ [시흥시 공간 둘러보기]
[SCN-USR-01 (공간 탐색 및 다면 조건 검색 메인)]
```

### 여정 2: 공간 탐색, 상세 확인, 신청 및 제공자 승인 (Discovery to Booking Flow)

```text
[SCN-USR-01 (공간 탐색 홈)] ◄───► [SCN-USR-01-FILTER (필터 바텀시트)]
           │                                 ▲ (조건 설정 및 적용)
           ├────────────────────────► [SCN-USR-02 (전체 지도 뷰)]
           │                                 │ (마커 선택)
           ▼ (SpaceCard 클릭)                 │
[SCN-USR-03 (공간 상세: 비품 4상태, 요금, 위치)] ◄──┘
           │
           ├────────────────────────► [SCN-USR-06 (1:1 문의 대화방)]
           │                                  │ (가격 협의 완료)
           ▼ [이용 신청하기] (로그인 가드)        ▼
[SCN-USR-04 (이용 신청서 작성: 일정/목적/인원/가격)]
           │
           ▼ [신청서 접수] (SUBMITTED 상태, 날짜 미점유)
[SCN-USR-05 (신청 상세: 진행 타임라인 및 상태)]
           │
           ▼ (제공자 시점 전환)
[SCN-PRV-05 (제공자: 받은 신청 목록)]
           │
           ▼ (신청서 검토)
[SCN-PRV-03 (제공자: 신청 검토 및 승인/거절)]
           │
           ├─► [거절] ──► SCN-USR-05 (상태: REJECTED, 사유 표기)
           │
           ▼ [일정 충돌 검증 후 승인]
[SCN-USR-05 (상태: APPROVED 예약 확정, 날짜 점유)]
           │
           ├─► [SCN-COM-04 (활동 전후 사진 등록)]
           └─► [SCN-USR-09 (이용 완료 후 후기/평점 작성)]
```

### 여정 3: 동네 커뮤니티 및 상가 집기 마켓 피드 (Community & Market Flow)

```text
[하단 네비게이션바]
   │
   ├─► [SCN-USR-07 (동네 커뮤니티 피드)]
   │         │
   │         ├─► [SCN-USR-12 (게시글 상세 및 댓글)] ──► [SCN-COM-07 (신고)]
   │         │
   │         └─► [SCN-USR-13 (커뮤니티 글쓰기/수정)] (로그인 가드)
   │
   └─► [SCN-USR-08 (상가 집기 마켓 피드)]
             │
             ├─► [SCN-USR-14 (물품 상세)] ──► [SCN-USR-06 (1:1 직거래 문의)]
             │
             └─► [SCN-USR-15 (물품 등록/수정)] (로그인 가드)
```

### 여정 4: 마이페이지, 내 활동 및 호스트 공간 관리 (My Page & Host Flow)

```text
[SCN-COM-05 (마이페이지: 내 활동 홈)]
   │
   ├─► [SCN-USR-10 (내 신청 내역)] ──► [SCN-USR-05 (신청 상세)]
   ├─► [SCN-USR-11 (찜한 공간 목록)] ──► [SCN-USR-03 (공간 상세)]
   ├─► [SCN-COM-06 (1:1 대화 목록)] ──► [SCN-USR-06 (1:1 대화방)]
   ├─► [SCN-COM-02 (보안 생명주기 및 계정 설정)]
   │
   └─► [제공자 모드 전환] (호스트 권한 보유 시)
             │
             ▼
       [SCN-PRV-04 (제공자 내 공간 관리)]
             │
             ├─► [SCN-PRV-01 (상세 공간 등록 5단계 위저드)]
             ├─► [SCN-PRV-02 (공간 정보 수정 및 공개 제어)]
             ├─► [SCN-PRV-05 (받은 신청 목록)] ──► [SCN-PRV-03 (신청 승인/거절)]
             └─► [SCN-PRV-06 (공간 검수 현황 및 보완 요청)]
```

---

## 4. 전체 화면 연결 다이어그램 (Mermaid System Flowchart)

```mermaid
flowchart TD
    %% Global Styling
    classDef auth fill:#E8F0FE,stroke:#1A73E8,stroke-width:2px,color:#1557B0;
    classDef user fill:#E6F4EA,stroke:#137333,stroke-width:2px,color:#0D652D;
    classDef provider fill:#FEF7E0,stroke:#B06000,stroke-width:2px,color:#7A4100;
    classDef common fill:#F1F3F4,stroke:#5F6368,stroke-width:2px,color:#202124;

    %% Subgraph Auth
    subgraph S_AUTH ["인증 및 계정 생명주기 (Auth Flow)"]
        COM01A["SCN-COM-01-A<br/>휴대폰 OTP 로그인"]:::auth
        COM01B["SCN-COM-01-B<br/>ID/PW 로그인"]:::auth
        COM01C["SCN-COM-01-C<br/>가입 1단계: 약관/역할"]:::auth
        COM01D["SCN-COM-01-D<br/>가입 2단계: 폰 OTP"]:::auth
        COM01E["SCN-COM-01-E<br/>가입 3단계: 계정 ID/PW"]:::auth
        COM01F["SCN-COM-01-F<br/>가입 4단계: 가입 완료"]:::auth
        COM01G["SCN-COM-01-G<br/>신규회원 빈 메인 (WF-00)"]:::auth
        COM02["SCN-COM-02<br/>보안 생명주기/탈퇴"]:::auth

        COM01A <--> |로그인 탭 전환| COM01B
        COM01A --> |회원가입 클릭| COM01C
        COM01B --> |회원가입 클릭| COM01C
        COM01C --> |다음 단계| COM01D
        COM01D --> |인증 완료| COM01E
        COM01E --> |가입 완료| COM01F
        COM01F --> |시작하기| COM01G
    end

    %% Subgraph Discovery & Booking
    subgraph S_USER ["공간 탐색 및 예약 여정 (User Discovery & Booking)"]
        USR01["SCN-USR-01<br/>공간 탐색 홈"]:::user
        USR01F["SCN-USR-01-FILTER<br/>필터 바텀시트"]:::user
        USR02["SCN-USR-02<br/>전체 지도 뷰"]:::user
        USR03["SCN-USR-03<br/>공간 상세 (4상태 비품)"]:::user
        USR04["SCN-USR-04<br/>이용 신청서 작성"]:::user
        USR05["SCN-USR-05<br/>신청 상세 (진행상태)"]:::user
        USR06["SCN-USR-06<br/>1:1 협의 대화방"]:::user
        USR09["SCN-USR-09<br/>후기 및 평점 작성"]:::user
        USR10["SCN-USR-10<br/>내 신청 내역"]:::user
        USR11["SCN-USR-11<br/>찜한 공간 목록"]:::user

        COM01G --> |공간 둘러보기| USR01
        USR01 <--> |필터 버튼| USR01F
        USR01 <--> |지도 전환| USR02
        USR01 --> |SpaceCard 클릭| USR03
        USR02 --> |마커 카드 클릭| USR03
        USR03 --> |이용 신청하기 (가드)| USR04
        USR03 <--> |1:1 문의| USR06
        USR04 --> |신청서 제출| USR05
        USR05 <--> |가격 협의| USR06
        USR05 --> |이용 완료 후| USR09
    end

    %% Subgraph Community & Market
    subgraph S_COMMUNITY ["커뮤니티 및 집기 마켓 (Community & Market)"]
        USR07["SCN-USR-07<br/>동네 커뮤니티 피드"]:::user
        USR12["SCN-USR-12<br/>커뮤니티 글 상세"]:::user
        USR13["SCN-USR-13<br/>커뮤니티 글쓰기"]:::user
        USR08["SCN-USR-08<br/>상가 집기 마켓 피드"]:::user
        USR14["SCN-USR-14<br/>집기 마켓 상세"]:::user
        USR15["SCN-USR-15<br/>집기 마켓 물품 등록"]:::user

        USR07 --> |게시글 클릭| USR12
        USR07 --> |글쓰기 (가드)| USR13
        USR08 --> |물품 카드 클릭| USR14
        USR08 --> |물품 등록 (가드)| USR15
        USR14 --> |직거래 문의| USR06
    end

    %% Subgraph Host Management
    subgraph S_HOST ["공간 제공자 관리 (Host Operations)"]
        PRV04["SCN-PRV-04<br/>내 공간 관리"]:::provider
        PRV01["SCN-PRV-01<br/>공간 등록 5단계"]:::provider
        PRV02["SCN-PRV-02<br/>공간 정보 수정"]:::provider
        PRV05["SCN-PRV-05<br/>받은 신청 목록"]:::provider
        PRV03["SCN-PRV-03<br/>신청 검토/승인"]:::provider
        PRV06["SCN-PRV-06<br/>검수 현황/보완"]:::provider

        PRV04 --> |새 공간 등록| PRV01
        PRV04 --> |수정하기| PRV02
        PRV04 --> |받은 신청| PRV05
        PRV05 --> |신청 선택| PRV03
        PRV03 --> |승인 확정| USR05
        PRV04 --> |검수 안내| PRV06
        PRV06 --> |보완 재제출| PRV02
    end

    %% Subgraph Common Utilities
    subgraph S_COMMON ["공통 유틸리티 및 마이페이지 (Common)"]
        COM05["SCN-COM-05<br/>마이페이지 홈"]:::common
        COM06["SCN-COM-06<br/>1:1 대화 목록"]:::common
        COM07["SCN-COM-07<br/>통합 신고 센터"]:::common
        COM04["SCN-COM-04<br/>전후 사진 아카이빙"]:::common
        COM03["SCN-COM-03<br/>접근 권한 설정"]:::common

        COM05 --> USR10
        COM05 --> USR11
        COM05 --> COM06
        COM05 --> COM02
        COM05 --> |제공자 전환| PRV04
        COM06 --> USR06
        USR05 --> COM04
        USR03 --> |신고| COM07
        USR12 --> |신고| COM07
    end
```

---

## 5. 접근성 및 터치 영역 규칙 (Touch Target & A11y Guidelines)

1. **48dp 터치 타깃 보장**: 모든 대화형 버튼, 탭, 링크, 닫기 아이콘, 칩 등은 최소 `48dp x 48dp` (웹 기준 `48px x 48px`)의 히트 영역을 가집니다. 시각적 크기가 작은 아이콘의 경우 투명 패딩 또는 가상 요소(`::before`)를 통해 48dp 터치 영역을 확보합니다.
2. **명도 대비 WCAG 2.2 AA 통과**:
   - `Primary Button`: 배경 `#1A73E8`, 텍스트 `#FFFFFF` (명도 대비 **4.51:1**, 통과)
   - `Secondary Text`: 배경 `#FFFFFF`, 텍스트 `#5F6368` (명도 대비 **6.05:1**, 통과)
   - `Information Badge (SUBMITTED)`: 배경 `#E8F0FE`, 텍스트 `#1557B0` (명도 대비 **6.06:1**, 통과)
   - `Error Badge (REJECTED)`: 배경 `#FCE8E6`, 텍스트 `#B3261E` (명도 대비 **5.55:1**, 통과)
   - `Neutral Badge (HIDDEN / no_info)`: 배경 `#F1F3F4`, 텍스트 `#5F6368` (명도 대비 **5.44:1**, 통과)
3. **상태 피드백**: 모든 버튼 및 탭은 `:hover`, `:active`, `:focus-visible` 상태에 대한 명확한 포커스 링(`outline: 2px solid #1A73E8; outline-offset: 2px`)을 지원합니다.
# Figma v2 기준 보충

기존 PRD 흐름도는 정책·기능 구조 참고용입니다. 화면 배치와 내비게이션 표현은 [Figma v2](https://www.figma.com/design/twRqxJHU5E51kuZMdH6xjD/%EB%8B%A4%EC%8B%9C%EC%8B%9C%ED%9D%A5-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8)를 따릅니다. 현재 파일에서 확인되는 하단 주 내비게이션은 **공간 탐색 → 커뮤니티 → 내 활동** 3탭입니다. 인증 온보딩에는 휴대폰 OTP 로그인, ID/PW 로그인 및 가입 4단계(약관/역할, 휴대폰 OTP, 계정 ID/PW, 가입 완료)가 있습니다. 내 활동에는 신청 내역·찜 목록·후기가, 제공자 화면군에는 공간 관리·신청 처리·검수 보완이 포함됩니다.

이 Figma 보충 내용은 아래의 기존 Mermaid/화면 인벤토리를 삭제하거나 제품 정책으로 승격하지 않습니다. 이전 4탭 또는 화면 ID와 Figma가 다르면 Figma 시각 흐름을 기준으로 문서를 후속 정리하세요.
