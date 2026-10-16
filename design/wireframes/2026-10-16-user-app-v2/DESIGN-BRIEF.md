# 다시시흥 사용자 앱 v2 디자인 브리프 (2026-10-16)

> 보존된 설계 초안입니다. 본문의 화면 ID·필수 기능·API·정책 수치·자동 마감은 미채택일 수 있습니다. 활성 기준은 문서 저장소의 docs/product-scope.md와 docs/pending-decisions.md를 따르며 새 계약으로 사용하지 않습니다.

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 이전 시제품 코드는 이관하지 않습니다. 관리자 웹의 현재 범위는 공간 검수·승인·보완 요청이며 과거의 전체 관리자 기능군을 승인한 것은 아닙니다.

대상 파일: `design/wireframes/2026-10-16-user-app-v2/index.html` (v1 백업본에서 복사해 공통 부분만 교체). 컴포넌트 정본은 문서 안의 `#v2-components` 쇼케이스이며, 이 문서는 그 요약이다. 시각안 확정이나 정책 확정을 뜻하지 않는다.

## 1. v2 디자인 원칙

1. **핵심색은 한 곳에만.** 핵심색(Primary) 버튼은 화면당 1개, 보조 행동은 윤곽선/텍스트/아이콘 버튼으로 둔다. [mobbin.md 1·16, uibowl.md P5·(c)3, surfit.md P6]
2. **색만으로 의미를 전달하지 않는다.** 상태·선택·활성은 색에 텍스트·기호·굵기·채움 중 하나를 더한다(배지 텍스트, 체크 표시, 채움 아이콘, 점선 비활성). [mobbin.md (c), uibowl.md P11·(c)2, surfit.md P2·(c)6]
3. **카드 정보 위계는 대관료 → 속성 → 위치 → 배지 → 메타.** 사진은 4:3, 배지는 최대 3개. [uibowl.md P2·P11, mobbin.md 1·4]
4. **결정 지점은 하단 고정 바.** 상세·신청은 좌측 가격 요약 + 우측 주 버튼. [mobbin.md 6, uibowl.md P5, surfit.md P5]
5. **폼은 한 단계에 한 가지 일.** 상단 단계 표시(n/5 + 진행바), 라벨 위·입력 아래 도움말/오류, 실시간 규칙 체크리스트, 임시저장·도움말 링크. 비활성 버튼도 대비를 유지하고 이유를 보여준다. [mobbin.md 8·9·10, uibowl.md P7, surfit.md P7·P10]
6. **로딩·빈·오류 상태를 항상 같이 설계한다.** 스켈레톤은 실제 카드와 같은 비율, 빈 상태는 문구 + 다음 행동 1개, 오류는 원인 + 해결 행동. [mobbin.md 11, uibowl.md P13, surfit.md P6·P13·P14]
7. **다크 모드는 배경/표면 단계와 밝아진 포인트색 1개.** 카드 구분은 테두리보다 명도 차로 한다. [mobbin.md 15, uibowl.md 보조 관찰, surfit.md P11]
8. **밀도는 낮게, 터치는 크게.** 본문 최소 12px, 터치 48px 이상, 하단 내비 4탭 라벨 상시. [uibowl.md P15·(c)1, mobbin.md 3, surfit.md P2]

## 2. 토큰

라이트는 `:root`, 다크는 `[data-theme="dark"]`(html 또는 쇼케이스 패널). 초기 테마는 `?theme=dark` 또는 헤더 토글(저장값 유지).

| 토큰                                      | 라이트                      | 다크                        |
| ----------------------------------------- | --------------------------- | --------------------------- |
| `--primary` / `--on-primary`              | #1a73e8 / #ffffff           | #8ab4f8 / #202124           |
| `--primary-pressed`                       | #1557b0                     | #aecbfa                     |
| `--primary-container`                     | #e8f0fe                     | #28364f                     |
| `--secondary` / `-container`              | #4f6356 / #e7eee8           | #a8c7b0 / #2c3a31           |
| `--bg` / `--surface`                      | #ffffff / #f1f3f4           | #202124 / #2b2d30           |
| `--surface-variant`                       | #e8eaed                     | #3c4043                     |
| `--outline` / `--divider`                 | #747775 / #dadce0           | #9aa0a6 / #3c4043           |
| `--text-primary` / `--text-secondary`     | #202124 / #5f6368           | #e8eaed / #9aa0a6           |
| `--error` / `--error-dark` / `-container` | #d93025 / #b3261e / #fce8e6 | #f28b82 / #f6aea9 / #4a2522 |
| `--success` / `-container`                | #137333 / #e6f4ea           | #81c995 / #1e3a2a           |
| `--warning` / `-container`                | #8a5a00 / #fef7e0           | #fdd663 / #3d3317           |
| `--page` (문서 바탕 전용)                 | #f8f9fa                     | #2b2d30                     |

- 타이포: `--fs-display` 24, `--fs-title` 20, `--fs-section` 18, `--fs-body-lg` 16, `--fs-body` 14, `--fs-caption` 12(최소).
- 간격: `--sp-1`~`--sp-6` = 4/8/12/16/24/32. 모서리: `--radius-sm` 8, `--radius-md` 12, `--radius-lg` 16, `--radius-pill`.
- 대비: 배지·칩·텍스트 쌍은 라이트/다크 모두 4.5:1 이상(최저 라이트 `--on-primary`/`--primary` 4.51:1). 전체 표는 쇼케이스 하단에 있다.

## 3. 컴포넌트와 마크업 규약

| 컴포넌트        | 클래스·마크업                                                                                                                                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 하단 내비       | `nav.bottom-nav > a.nav-item[.active][aria-current="page"] > span.nav-icon[aria-hidden] > svg(viewBox 24)` + `span.nav-label`. svg 채움 대상은 `class="f"`, 채움 시 구멍은 `class="h"`. 4탭(공간 탐색·커뮤니티·집기장터·내 활동) 고정, 알림은 `span.nav-dot` + `sr-only` 문구. |
| 하단 CTA 바     | `.bottom-cta-bar` 또는 `.bottom-cta-bar.with-summary > .cta-summary(.cta-price, .cta-sub) + .btn-primary`.                                                                                                                                                                     |
| 버튼            | `.btn-primary`(화면당 1개), `.btn-primary-lg`, `.btn-secondary`, `.btn-link`, `.icon-btn`(48px, 토글은 `aria-pressed`). 비활성은 `[disabled]` 또는 `.is-disabled` + `.disabled-reason` 문구.                                                                                   |
| 공간 카드       | `.space-card-item[.is-row] > .space-thumb(4:3) + .space-fav > .icon-btn` + `.space-info > .space-name, .space-price(small 단위), .space-attrs, .space-loc, .space-badges(.badge ≤3), .space-rating`. `.space-price`는 CSS `order`로 맨 위에 온다.                              |
| 필터·칩         | `.chip-bar`, `.chip[.selected]`, `.filter-btn[.selected] > .filter-count`, 적용 필터 `.chip.is-applied > button.chip-remove[aria-label]`.                                                                                                                                      |
| 폼              | `.form-header-links > .btn-link`(임시저장/도움말), `.stepper > .stepper-label + progress.stepper-bar[value][max]`, `.input-group[.is-error/.is-success/.is-disabled] > label.input-label(.req) + .input-box/.input-textarea + .field-help/.field-error/.field-success`.        |
| 선택 카드       | `.option-list[role=radiogroup] > label.option-card > input[type=radio] + .option-title + .option-desc + .option-check`. 선택은 `:checked` 또는 `.selected`.                                                                                                                    |
| 규칙 체크리스트 | `ul.rule-list > li[.is-met/.is-fail]` (기호 ○ ✓ ✕ 자동 표시).                                                                                                                                                                                                                  |
| 상태            | `.skeleton`, `.skeleton-card > .skeleton-thumb + .skeleton-line(.is-lg/.is-sm)`, `.empty-state`/`.error-state[role=alert] > .state-illust + .state-title + .state-desc + .btn-secondary`, `.snackbar[role=status] > span + .btn-link`.                                         |
| 배지·알림       | `.badge-primary/-secondary/-info/-success/-warning/-error/-neutral/-surface`, `.notice-box.notice-info/-warning/-error`, `.provider-gate-banner[.is-granted]`, `.equipment-table`.                                                                                             |

## 4. 그룹 에이전트 규칙

1. 담당 화면(`id="scn-*"`) 본문만 고친다. `<style>` 공통부·문서 헤더·`#v2-components`·스크립트 공통부는 고치지 않는다. 화면별 CSS는 자기 그룹의 `/* ===== GROUP-A|B|C START ===== */` ~ `END` 사이에만 쓰고, 클래스는 그룹 접두사(예: `.ga-`)를 붙인다.
2. 기존 화면 id, 서브 화면 id(`scn-com-01-a` 등), 앵커 링크(`href="#scn-..."`), SCN ID 표기, `onclick` 데모 함수 호출을 그대로 유지한다.
3. 정책 미정 항목은 `[POLICY_PENDING]` 표기를 유지하거나 추가하고 임의로 확정하지 않는다.
4. 화면 문구는 한국어로 유지한다. 의미를 바꾸는 문구 수정은 하지 않는다.
5. 새 색(hex, rgb) 금지. 위 토큰과 `var(--*)`만 쓴다. 남아 있는 하드코딩 색(`#fff`, `rgba(255,255,255,…)`, 이모지 아이콘)은 담당 화면에서 토큰·SVG로 바꾼다.
6. 인라인 `style`은 최소화한다. 반복되는 값은 공통 클래스나 그룹 CSS로 옮긴다.
7. 하단 내비 이모지는 쇼케이스의 SVG 마크업으로 교체한다. 핵심색 버튼은 화면당 1개를 지킨다.
8. 목록·폼 화면에는 로딩/빈/오류 상태를 공통 상태 컴포넌트로 표시한다.
9. 작업 뒤 `?theme=dark`와 기본 테마 두 가지로 확인한다.
