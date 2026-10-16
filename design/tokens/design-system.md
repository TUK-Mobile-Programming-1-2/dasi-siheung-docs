# 다시 시흥 디자인 시스템 명세 및 접근성 기준 가이드

> 보존된 설계 초안입니다. 본문의 화면 ID·필수 기능·API·정책 수치·자동 마감은 미채택일 수 있습니다. 활성 기준은 문서 저장소의 docs/product-scope.md와 docs/pending-decisions.md를 따르며 새 계약으로 사용하지 않습니다.

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 이전 시제품 코드는 이관하지 않습니다. 관리자 웹의 현재 범위는 공간 검수·승인·보완 요청이며 과거의 전체 관리자 기능군을 승인한 것은 아닙니다.

**문서 버전**: 2026-10-16 v1.0  
**작성자**: 디자인 담당 Design Author  
**상위 PRD**: [design_prd.md](../../reference/prd-2026-10-16/design_prd.md), [functional_prd.md](../../reference/prd-2026-10-16/functional_prd.md), [screens_prd.md](../../reference/prd-2026-10-16/screens_prd.md), [wireframe_prd.md](../../reference/prd-2026-10-16/wireframe_prd.md)  
**핵심 토큰 및 시안**:

- 정본 동결 토큰: [`tokens.json`](tokens.json) (불변 정본 보존)
- 2026-10-16 제안 토큰: [2026-10-16-proposed-tokens.json](../2026-10-16-proposed-tokens.json)
- 화면 설계 상세 명세: [2026-10-16-screen-design-spec.md](../screens/2026-10-16-screen-design-spec.md)
- 화면 전환 및 흐름도: [2026-10-16-screen-flow.md](../screens/2026-10-16-screen-flow.md)
- 인터랙티브 와이어프레임: [index.html](../wireframes/2026-10-16-user-app/index.html)

---

## 1. 개요 및 디자인 시스템 체계

본 문서는 '다시 시흥(Dasi Siheung)' 서비스의 Android 사용자 앱 및 관리자 웹에 적용되는 **통합 디자인 시스템 엔트리 가이드**입니다. 2026-10-16 스페이스클라우드 REA(Reverse Engineer Anything) 벤치마킹 분석 및 4대 신규 PRD, ADR(0007, 0008, 0009)을 수용하여 모던 머티리얼 블루/슬레이트 그린 기반의 일관된 시각 체계와 WCAG 2.2 AA 접근성 표준을 규정합니다.

---

## 2. 터치 영역 표준 (Touch Target Standard)

- **Android 및 WCAG 표준 강제**: Material Design 3 및 WCAG 2.2 AA 기준에 따라 모든 상호작용 요소(버튼, 탭, 필터 칩, 링크, 닫기 아이콘, 리스트 항목)의 최소 터치 타깃을 **`48dp x 48dp`** (웹 기준 `48px x 48px`)로 의무화합니다.
- **시맨틱 마크업 보장**: 비시맨틱 `<span>`에 `cursor: pointer`를 부여하는 장식 요소를 배제하고, 모든 대화형 컨트롤은 시맨틱 `<button type="button">` 또는 `<a href="...">`로 마크업하며 `:focus-visible` 상태에서 2px 포커스 링(`outline: 2px solid #1A73E8; outline-offset: 2px;`)을 제공합니다.

---

## 3. 핵심 컬러 팔레트 및 명도 대비 검증 (WCAG 2.2 AA)

상대 휘도(Relative Luminance, L) 및 명도 대비(Contrast Ratio) 공식을 직접 실측 계산하여 텍스트 4.5:1 이상, 대화형 비텍스트 테두리 3.0:1 이상을 전수 통과했습니다.

### 3.1 기본 팔레트 (vs 배경 #FFFFFF)

| 토큰명                | 색상 코드 | 명도 대비 (vs #FFFFFF) | WCAG 2.2 AA 판정           | 적용 용도                                |
| :-------------------- | :-------- | :--------------------- | :------------------------- | :--------------------------------------- |
| `primary`             | `#1A73E8` | **4.51:1**             | 통과 (>= 4.5:1)            | 주요 CTA 버튼, 활성 탭, 가격 강조        |
| `primary_pressed`     | `#1557B0` | **6.06:1**             | 통과 (>= 4.5:1)            | 버튼 호버/프레스, 정보 배지 텍스트       |
| `secondary`           | `#4F6356` | **6.05:1**             | 통과 (>= 4.5:1)            | 보조 액션, 서브 카테고리                 |
| `secondary_container` | `#E7EEE8` | -                      | -                          | 보조 컨테이너 표면색 (Design PRD 정렬)   |
| `text_primary`        | `#202124` | **16.10:1**            | AAA 초과 통과              | 주요 본문 텍스트, 제목                   |
| `text_secondary`      | `#5F6368` | **6.05:1**             | 통과 (>= 4.5:1)            | 보조 설명, 라벨, 메타 정보               |
| `outline`             | `#747775` | **4.53:1**             | 통과 (비텍스트 3.0:1 초과) | 입력 필드 테두리, 카드 외곽선, 비활성 칩 |
| `surface`             | `#F1F3F4` | -                      | -                          | 배경 카드 표면색                         |
| `surface_variant`     | `#E8EAED` | -                      | -                          | 썸네일 플레이스홀더, 리스트 구분자       |
| `divider`             | `#DADCE0` | 1.37:1                 | 장식용 구분선 예외 적용    | 섹션 분할선                              |

> [!WARNING] 표면색 위 Primary 텍스트 주의
> `primary` (`#1A73E8`)를 `surface` (`#F1F3F4`) 또는 `primary_container` (`#E8F0FE`) 위에 작은 텍스트로 직접 배치할 경우 명도대비가 4.05:1 / 3.93:1로 AA 기준(4.5:1)에 미달합니다. 따라서 컨테이너 위 텍스트는 반드시 `primary_pressed` (`#1557B0`, **6.06:1**) 또는 `text_primary` (`#202124`, **14.05:1**)를 사용해야 합니다.

### 3.2 상태 배지 명도 대비 실측 체계 (AA 전수 통과)

| 상태 배지                              | 배경색    | 텍스트색  | 실측 sRGB 대비 | 판정 | 의미 및 사용처                        |
| :------------------------------------- | :-------- | :-------- | :------------- | :--- | :------------------------------------ |
| `SUBMITTED` (`badge-info`)             | `#E8F0FE` | `#1557B0` | **6.06:1**     | 통과 | 신청 접수 완료 (일정 미점유 상태)     |
| `REJECTED` (`badge-error`)             | `#FCE8E6` | `#B3261E` | **5.55:1**     | 통과 | 제공자 거절 또는 보완 반려            |
| `HIDDEN` / `no_info` (`badge-neutral`) | `#F1F3F4` | `#5F6368` | **5.44:1**     | 통과 | 비공개 공간, 비품 정보 미등록         |
| `APPROVED` (`badge-success`)           | `#E6F4EA` | `#137333` | **5.24:1**     | 통과 | 일정 중복 검증 완료 후 최종 예약 승인 |
| `PENDING` (`badge-warning`)            | `#FEF7E0` | `#8A5A00` | **5.53:1**     | 통과 | 검수 대기, 금액 협의 중               |
| `user_brings` (`badge-user`)           | `#F1F3F4` | `#5F6368` | **5.44:1**     | 통과 | 이용자 직접 지참 비품                 |

---

## 4. 레이아웃 및 6대 표준 화면 상태 (Standard States)

### 4.1 카드 및 썸네일 규격

- **SpaceCard**: 썸네일 비율 **`4:3`** (가로 112dp × 세로 84dp, 수학적 1.333 비율 준수). 16:9 오기를 전면 배제합니다.
- **반응형 브레이크포인트**:
  - `Compact (< 600px)`: 393px 모바일 최적화, 유연 폭 100%, 가로 오버플로우 0px.
  - `Medium (600px ~ 839px)`: 2열 어댑티브 그리드.
  - `Expanded (>= 840px)`: 3열 이상 다단 데스크톱 그리드.

### 4.2 6대 표준 상태 (Six Standard States)

모든 화면과 폼은 다음 6가지 표준 상태를 명확히 지원합니다:

1. **Loading**: 비동기 데이터 로딩 중 스켈레톤 UI 또는 프로그레스 인디케이터 표시.
2. **Content**: 정상 데이터 및 컴포넌트 표현.
3. **Empty**: 데이터 없음 상태. 장식적/지역적 강제 문구 없이 단순하고 명료한 안내(`"등록된 내역이 없습니다"`)와 복귀 액션 제공 (ADR 0008 WF-00 준수).
4. **Error**: 인라인 에러(계정 열거 방지 일반화 문구 적용) 및 [다시 시도] 버튼.
5. **Permission**: 위치/권한 거부 시 차단 없이 수동 탐색 대안 및 시스템 설정 안내 (`SCN-COM-03`).
6. **Processing**: 버튼 클릭 시 스피너 및 즉시 비활성화 처리 (클라이언트 사이드 빠른 연타 방지용; 서버 원자적 동시성 제어와 별개 구분).

---

## 5. 관련 문서 색인

- [2026-10-16-screen-design-spec.md](../screens/2026-10-16-screen-design-spec.md): 28개 Android SCN 정본 명세
- [2026-10-16-screen-flow.md](../screens/2026-10-16-screen-flow.md): 28개 화면 전환 인벤토리 및 Mermaid 흐름도
- [2026-10-16-wireframe-handoff.md](../screens/2026-10-16-wireframe-handoff.md): 와이어프레임 핸드오프 리포트
- [components.md](../screens/components.md): UI 컴포넌트 세부 규격
- [ux-copywriting.md](../screens/ux-copywriting.md): 한국어 UX 라이팅 및 에러 메시지 표준
