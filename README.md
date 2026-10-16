# 다시시흥 — 기획·디자인·QA·공통 결정

새 개발자가 처음부터 구현합니다. 기존 앱·서버·관리자 웹 구현 코드, 빌드/테스트/배포 스크립트와 자격증명은 이관하지 않았습니다. Android 제품 화면은 공통·이용자·제공자만이며 별도 관리자 웹은 제외합니다.

## 먼저 읽기

- [신규 개발자 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)
- [이 저장소의 개발 인계 안내](docs/developer-brief.md)
- [이관 자료 출처](MIGRATION-MANIFEST.json)
- [저장소별 브랜치 운영](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/branching.md)

## 최종 저장소 구성

| 저장소                                                                                     | 역할                            |
| ------------------------------------------------------------------------------------------ | ------------------------------- |
| [dasi-siheung-backend](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-backend) | 백엔드 신규 개발·API 명세       |
| [dasi-siheung-android](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-android) | Android 신규 개발 — 사용자 담당 |
| [dasi-siheung-infra](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-infra)     | 테스트·운영 인프라              |
| [dasi-siheung-docs](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs)       | 기획·디자인·QA·공통 결정        |

기존 `dasi-siheung`은 정리 승인 대기 중이며 추가 운영 소스 저장소로 중복 사용하지 않습니다. 사용자 별도 허락 전 기존 내용을 비우지 않습니다. 테스트·운영 환경 설정은 infra에서 분리합니다.

`main`은 검토 기준, `develop`은 개발 통합 기준입니다. 작업 브랜치는 각 저장소에서 필요한 작업 단위로 만듭니다. 예전 AI 팀별 브랜치는 가져오지 않습니다. 사용자는 Android의 common·provider 화면을 담당합니다. Android 브랜치 정책은 공통 브랜치 문서를 따릅니다.

## 문서 목록

- [design/prd/2026-10-16/design_prd.md](design/prd/2026-10-16/design_prd.md)
- [design/prd/2026-10-16/functional_prd.md](design/prd/2026-10-16/functional_prd.md)
- [design/prd/2026-10-16/rea_analysis.md](design/prd/2026-10-16/rea_analysis.md)
- [design/prd/2026-10-16/screens_prd.md](design/prd/2026-10-16/screens_prd.md)
- [design/prd/2026-10-16/wireframe_prd.md](design/prd/2026-10-16/wireframe_prd.md)
- [design/prd/decisions/0007-phone-and-password-authentication.md](design/prd/decisions/0007-phone-and-password-authentication.md)
- [design/prd/decisions/0008-local-mvp-implementation.md](design/prd/decisions/0008-local-mvp-implementation.md)
- [design/prd/project/2026-10-15-team-development.md](design/prd/project/2026-10-15-team-development.md)
- [design/prd/spacecloud-reference-2026-10-16/analysis.md](design/prd/spacecloud-reference-2026-10-16/analysis.md)
- [design/rea-evidence-selective/manifest.md](design/rea-evidence-selective/manifest.md)
- [design/references/2026-10-16/mobbin.md](design/references/2026-10-16/mobbin.md)
- [design/references/2026-10-16/surfit.md](design/references/2026-10-16/surfit.md)
- [design/references/2026-10-16/uibowl.md](design/references/2026-10-16/uibowl.md)
- [design/screens/2026-10-16-screen-design-spec.md](design/screens/2026-10-16-screen-design-spec.md)
- [design/screens/2026-10-16-screen-flow.md](design/screens/2026-10-16-screen-flow.md)
- [design/screens/2026-10-16-wireframe-handoff.md](design/screens/2026-10-16-wireframe-handoff.md)
- [design/screens/components.md](design/screens/components.md)
- [design/screens/screen-list.md](design/screens/screen-list.md)
- [design/screens/ux-copywriting.md](design/screens/ux-copywriting.md)
- [design/tokens/design-system.md](design/tokens/design-system.md)
- [design/wireframes/2026-10-16-user-app-v2/DESIGN-BRIEF.md](design/wireframes/2026-10-16-user-app-v2/DESIGN-BRIEF.md)
- [design/wireframes/2026-10-16-user-app-v2/REBALANCING.md](design/wireframes/2026-10-16-user-app-v2/REBALANCING.md)
- [docs/branching.md](docs/branching.md)
- [docs/developer-brief.md](docs/developer-brief.md)
- [docs/main-server-reset-plan.md](docs/main-server-reset-plan.md)
- [docs/pending-decisions.md](docs/pending-decisions.md)
- [docs/product-scope.md](docs/product-scope.md)
- [qa/acceptance-drafts/2026-10-14-screen-acceptance.md](qa/acceptance-drafts/2026-10-14-screen-acceptance.md)
- [qa/acceptance-drafts/adr0007-acceptance.md](qa/acceptance-drafts/adr0007-acceptance.md)
- [qa/acceptance-drafts/legacy-reconciliation.md](qa/acceptance-drafts/legacy-reconciliation.md)
- [qa/acceptance-drafts/test-execution-strategy.md](qa/acceptance-drafts/test-execution-strategy.md)
- [qa/acceptance-drafts/traceability-matrix.md](qa/acceptance-drafts/traceability-matrix.md)
- [qa/acceptance-drafts/verification-matrix.md](qa/acceptance-drafts/verification-matrix.md)
- [reference/decisions/0007-phone-and-password-authentication.md](reference/decisions/0007-phone-and-password-authentication.md)
- [reference/prd-2026-10-16/design_prd.md](reference/prd-2026-10-16/design_prd.md)
- [reference/prd-2026-10-16/functional_prd.md](reference/prd-2026-10-16/functional_prd.md)
- [reference/prd-2026-10-16/notion_alignment.md](reference/prd-2026-10-16/notion_alignment.md)
- [reference/prd-2026-10-16/rea_analysis.md](reference/prd-2026-10-16/rea_analysis.md)
- [reference/prd-2026-10-16/screens_prd.md](reference/prd-2026-10-16/screens_prd.md)
- [reference/prd-2026-10-16/wireframe_prd.md](reference/prd-2026-10-16/wireframe_prd.md)
- [reference/project/2026-10-04-big-feature-discussion-source.md](reference/project/2026-10-04-big-feature-discussion-source.md)
- [reference/project/2026-10-04-notion-discussion-source.md](reference/project/2026-10-04-notion-discussion-source.md)
- [reference/project/2026-10-14-presentation-source.md](reference/project/2026-10-14-presentation-source.md)
- [reference/project/2026-10-15-team-development.md](reference/project/2026-10-15-team-development.md)
- [reference/project/PRD.md](reference/project/PRD.md)
- [reference/project/features.md](reference/project/features.md)
- [reference/project/requirements.md](reference/project/requirements.md)
- [reference/project/scope.md](reference/project/scope.md)
- [reference/project/screens-android.md](reference/project/screens-android.md)

## Orca 작업 환경

- [Android 담당자 중심 Orca 구성안](docs/orca-workspace-plan.md) — 설계안이며 전역 설정은 미변경

## 디자인·QA

- [디자인 자료](design/README.md) — 화면 명세·토큰·와이어프레임·참고 분석
- [QA 자료](qa/README.md) — 인수 시나리오·검증 계획, 신규 코드는 미실행
