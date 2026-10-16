# REA 재분석 근거 — 스페이스클라우드 갤러리

> 보존된 설계 초안입니다. 본문의 화면 ID·필수 기능·API·정책 수치·자동 마감은 미채택일 수 있습니다. 활성 기준은 문서 저장소의 docs/product-scope.md와 docs/pending-decisions.md를 따르며 새 계약으로 사용하지 않습니다.

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 이전 시제품 코드는 이관하지 않습니다. 관리자 웹의 현재 범위는 공간 검수·승인·보완 요청이며 과거의 전체 관리자 기능군을 승인한 것은 아닙니다.

분석일: 2026-10-16. 목적: 다시시흥 Android PRD의 탐색·상세·신청 흐름 설계.

## 도구와 재현 정보

- 공식 저장소: [morluto/rea](https://github.com/morluto/rea).
- 내려받은 Git commit: `ca7ee018b25db6074ab1cb31398af2e82d5a7c29`.
- 실제 실행 패키지: npm `rea-agents@6.5.0`, `rea --version` 결과 `6.5.0`.
- 설치: `/private/tmp/dasi-rea-analysis.LRBeUj/cli`; 저장소: 같은 폴더의 `rea/`.
- 사용 지침: 내려받은 `.agents/skills/reverse-engineer-anything/SKILL.md`. MCP 설정 대신 CLI 사용.
- 브라우저: 설치된 Chrome `155.0.8059.40`, 격리 프로필. 시나리오 화면 393×852 CSS px, 한국어·Asia/Seoul·light·reduced motion.
- 명령: `capture-browser-scenario`, `list-browser-targets`, `analyze-web-bundle`.
- 프로젝트 런타임 의존성·코드·Codex MCP 설정은 변경하지 않았다. 대용량(13.3MB) 원본 JSON 번들 출력과 입력 시나리오는 루트 프로젝트 저장소(`docs/project/spacecloud-prd-2026-10-16/evidence/`)에 보존하며, 디자인 브랜치에는 레포지토리 경량화를 위해 [선별 시각 증거 매니페스트](../../rea-evidence-selective/manifest.md)와 7종 스크린샷만 수록했다.

## 증거 식별자

| ID  | 파일 (루트 저장소 보존 출처)                  | REA Evidence ID                                                       | 범위와 결과                                                                         |
| --- | --------------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| E01 | `01-search.evidence.json` (루트 저장소)       | `ev_8b8f98dd3f6db760cccdca1c8fe712f9d7d2b5b76d2e793794d3a1a4af9a2bf3` | 검색 DOM/접근성/스크린샷 확보. 큰 응답 본문 일부 누락으로 이벤트 전체는 incomplete. |
| E02 | `03-filters.evidence.json` (루트 저장소)      | `ev_d507827814c1c2c41fddbec732cb68b9b921054aed9cc1e7e139702e4093a8ff` | 필터 열기→기타. 요청한 범위 complete.                                               |
| E03 | `04-map.evidence.json` (루트 저장소)          | `ev_a83a10b1815d5d50873d171a3b343423b9a0a0cd616c6b7e9fa3c66acbe6177f` | 검색→지도 전환, `q` 유지와 `view=map` 관찰. 요청한 범위 complete.                   |
| E04 | `06-bundle.evidence.json` (루트 저장소)       | `ev_6ef4a81833eec015f0b4de7a2a419dce6fa12e937e1cec3f1c29656cdd4bd630` | 선택 origin의 관찰 스크립트 57개 중 57개 정적 분석, 파싱 실패 0.                    |
| E05 | `07-detail-fixed.evidence.json` (루트 저장소) | `ev_0aa0d98e9f4fd45500d1a3e2e7f0bc5058db432c18cd833d8bb7da93cd543c45` | 상세→1일 대관 선택→패키지 선택→로그인 요구. 요청한 범위 complete.                   |
| E06 | `08-filter-apply.evidence.json` (루트 저장소) | `ev_c90b15a33d9633d97c622b552baaf6ba4f7541ce2c868d36cf691ea45269a72e` | 최소10/최대100/WIFI 적용→1만~10만 원 검색 요청·결과 갱신. 요청한 범위 complete.     |

complete는 선택한 수집 범위의 결과다. 사이트 전체 기능·서버·보안 검증 완료를 뜻하지 않는다.

## 관찰 사실과 PRD 반영

| 근거    | 확인 사실                                                               | 다시시흥 적용 제안                                                                |
| ------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| E01·E02 | 키워드와 지역·날짜/시간·인원·가격·시설 조건, 초기화/적용                | 검색 조건을 하나의 상태로 관리하고 적용 전 편집값과 구분                          |
| E06     | `minPrc=10000&maxPrc=100000&cnvenFctsCds=WIFI`가 URL/목록 요청에 반영   | 원 단위 입력, 동일 가격 기준 비교, 서버 응답의 검색 일치 요금 표시                |
| E06     | 결과 카드에 범위 안 시간당 요금과 범위 밖 패키지 요금이 함께 표시       | 단가·조건·총액을 구분. 기간 미지정 시 예산 내 총액이라고 표현하지 않음            |
| E03     | 검색어를 유지한 전체 지도와 지역별 수량 묶음                            | 목록/지도 공통 필터, 위치 권한 거부 시 수동 목록 경로                             |
| E05     | 대표 사진·태그·기간별 요금·면적·최소 시간·수용인원·비품                 | 상세 상단 판단 요약, 시설/포함 비품/직접 준비 구분                                |
| E05     | 보호 행동에서 로그인/회원가입 안내                                      | 인증 후 원래 공간·행동 복귀를 우리 앱 요구로 정의                                 |
| E04     | `/reserve/list`, `/my/review`, `/space/zzim` 문자열을 route 후보로 식별 | 내 신청·후기·찜의 기능 연결 참고. 원 사이트에서 해당 경로 실행을 검증한 것은 아님 |

E01·E06에서 관찰한 공개 요청: `GET api.spacecloud.kr/search/spaces`, `/search/kg`, `/search/map_space_badges/`, `/categories`, `/themes`, `/search/region`.
초기 목록 요청에 `q`, `order=BEST_DESC`, `page=1`, `limit=60`이 있었다. 이는 원 서비스의 관찰값이며 다시시흥 API·페이지 크기로 복제하지 않는다. `kg` 경로의 의미는 확인하지 않았다.

E04는 Next.js·React의 fingerprint를 추론했다. Next.js는 high, React는 medium confidence이며 원본 전체 소스 확보나 서버 프레임워크 확인이 아니다. 다시시흥 Kotlin/Compose·Spring Boot/PostgreSQL 기술 선택은 유지한다.

## 화면 근거 (디자인 브랜치 선별 보존)

1. 검색 — 확인, 사진·규모·요금 비교 가능. [화면](../../rea-evidence-selective/01-search.png)
2. 조건 선택 — 확인, 가격 입력 단위가 혼동될 수 있음. [화면](../../rea-evidence-selective/02-filters.png)
3. 지도 — 확인, 검색어 유지; 지역 묶음 겹침에 주의. [화면](../../rea-evidence-selective/03-map.png)
4. 상세 — 확인, 사진·판단 정보·CTA 연결. [화면](../../rea-evidence-selective/04-detail.png)
5. 요금 옵션 — 선택 반영 확인, 조건별 가격 구분 필요. [화면](../../rea-evidence-selective/05-price-options.png)
6. 예약 진입 — 로그인 안내까지 확인, 로그인 이후 미검증. [화면](../../rea-evidence-selective/06-login-gate.png)
7. 가격/WIFI 적용 — 요청·결과 갱신 확인, 전체 결과의 필터 정확성은 미검증. [화면](../../rea-evidence-selective/07-filter-applied.png)

## 제한과 복구 기록

- npm 배포본은 저장소 main의 `capture.limits` 입력을 거부했다. 큰 본문 제한을 우회했다고 주장하지 않는다. 정적 번들은 별도 CDP provider로 분석했다.
- 숨김 radio input을 직접 check하는 첫 상세 시나리오는 뷰포트 밖 입력으로 실패했다. 실제 연결 label을 클릭하는 수정 시나리오 E05로 성공했다. 제품 결함으로 단정하지 않는다.
- 시나리오 원본에 포함된 제3자 요청은 사이트가 발생시킨 관찰 데이터다. PRD에는 필요한 공개 요청 형태만 기재한다.
- 응답 본문은 Playwright API 반환값이며 원래 wire bytes와 동일하다고 보장하지 않는다.
- 원 사이트 계정 생성·로그인·신청 제출·결제·전화·채팅 발송을 수행하지 않았다. 서버 코드·DB·순위 산식·권한 정책·취소 정책은 미확인이다.
- 별도 CDP 브라우저는 수집 후 종료했고 시나리오 browser cleanup은 REA 결과에 기록돼 있다.
- 이전 [브라우저 분석](../spacecloud-reference-2026-10-16/analysis.md)은 별도 이력이다. 이번 네 PRD의 원 서비스 근거는 위 REA E01~E06을 우선한다.

최신 내부 근거는 ADR0007(일반 회원 인증), ADR0008(개인 시제품 전체 구현 착수·빈 메인), ADR0009(관리자 인증), F01~F21 식별자다. 이전 분석서의 UI 보류 문장은 ADR0008보다 우선하지 않는다.

## 산출물 검증

- `design_prd.md`, `functional_prd.md`, `screens_prd.md`, `wireframe_prd.md`와 본 근거 문서를 작성했다.
- 기존 Prettier/markdownlint 도구로 새 문서만 검사한다. 기능/화면 구조 검사에서 F01~F21 전부와 Android 28개 고유 ID, 로컬 링크, 증거 파일 해시를 확인했다.
- 필터·지도·상세 인증·가격/WIFI 적용 시나리오는 모든 단계 completed와 REA의 owned browser 종료를 확인했다. 원 사이트 예약 제출·로그인 후 흐름이나 다시시흥 앱 통합 테스트를 통과한 결과는 아니다.
- 문서의 신규 규격은 계약 반영/독립 리뷰 전 초안이다. 기존 코드·API·토큰 정본을 변경하거나 커밋·push·배포하지 않았다.
