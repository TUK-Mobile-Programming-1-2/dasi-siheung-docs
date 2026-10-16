# REA 선별 시각 증거 및 해시 목록 (Selective REA Evidence Manifest)

> 보존된 설계 초안입니다. 본문의 화면 ID·필수 기능·API·정책 수치·자동 마감은 미채택일 수 있습니다. 활성 기준은 문서 저장소의 docs/product-scope.md와 docs/pending-decisions.md를 따르며 새 계약으로 사용하지 않습니다.

**이전 설계 참고자료** — 새 개발팀의 확정 계약이나 새 코드의 실행 결과가 아닙니다.
최신 범위는 [개발 인계 기준](https://github.com/TUK-Mobile-Programming-1-2/dasi-siheung-docs/blob/main/docs/product-scope.md)을 우선합니다. 이전 시제품 코드는 이관하지 않습니다. 관리자 웹의 현재 범위는 공간 검수·승인·보완 요청이며 과거의 전체 관리자 기능군을 승인한 것은 아닙니다.

본 폴더는 2026-10-16 스페이스클라우드 REA(Reverse Engineer Anything) 분석 산출물 중 디자인 및 와이어프레임 검토에 필수적인 선별 스크린샷 7종(약 1.2MB)을 격리 보관한 자급형 디자인 패키지입니다. 총 13.3MB 규모의 원본 JSON 번들(`*.evidence.json`)은 레포지토리 경량화 및 기획·조정 담당 코디네이터 지침에 따라 디자인 브랜치에 복제하지 않고, 원본 프로젝트 경로(`docs/project/spacecloud-prd-2026-10-16/evidence/`)의 해시와 식별자를 참조합니다.

## 선별 시각 증거 목록 및 SHA-256 해시

| 파일명                  | 파일 크기 | 대응 Evidence ID                                                            | SHA-256 해시                                                       | 시각 검증 내용                                              |
| :---------------------- | :-------- | :-------------------------------------------------------------------------- | :----------------------------------------------------------------- | :---------------------------------------------------------- |
| `01-search.png`         | 259 KB    | E01 (`ev_8b8f98dd3f6db760cccdca1c8fe712f9d7d2b5b76d2e793794d3a1a4af9a2bf3`) | `1131af46b97cc7eb8864ba822fa9c5b024b51c4b43129daec6fe2e51e3944419` | 검색 결과 목록, 공간 카드(사진·규모·요금 비교), 정렬 바     |
| `02-filters.png`        | 31 KB     | E02 (`ev_d507827814c1c2c41fddbec732cb68b9b921054aed9cc1e7e139702e4093a8ff`) | `9bec72edad94e59b3751e148364af72430788effa18f03203e8e18f02aaa901e` | 필터 시트(지역·날짜·인원·가격 범위·시설 조건 선택 바텀시트) |
| `03-map.png`            | 187 KB    | E03 (`ev_a83a10b1815d5d50873d171a3b343423b9a0a0cd616c6b7e9fa3c66acbe6177f`) | `570f5cfeecebd8b7574620683bb24fbb394d5aacb58f4164003dca1f25d6ee4c` | 전체 지도 뷰, 지역별 수량 묶음(클러스터 마커), 검색어 유지  |
| `04-detail.png`         | 196 KB    | E05 (`ev_0aa0d98e9f4fd45500d1a3e2e7f0bc5058db432c18cd833d8bb7da93cd543c45`) | `04313b63cec52c15c624d70e6394ffe971b7ac9d4a50a964d922d79b1269cd34` | 공간 상세 상단 판단 정보(사진 갤러리, 태그, 요금 요약, CTA) |
| `05-price-options.png`  | 264 KB    | E05 (`ev_0aa0d98e9f4fd45500d1a3e2e7f0bc5058db432c18cd833d8bb7da93cd543c45`) | `2375ecb92f4a1d801a39e7a5654ad989a9b82901708305e82b6960ee12e1245a` | 1일 대관/시간 패키지 요금 옵션 선택 및 조건별 가격 구분     |
| `06-login-gate.png`     | 77 KB     | E05 (`ev_0aa0d98e9f4fd45500d1a3e2e7f0bc5058db432c18cd833d8bb7da93cd543c45`) | `c98c103effef835bb0873ac3c0f3fb61f21243f28976760042806018a99ef522` | 비로그인 상태 예약 진입 시 로그인/회원가입 바텀시트 게이트  |
| `07-filter-applied.png` | 179 KB    | E06 (`ev_c90b15a33d9633d97c622b552baaf6ba4f7541ce2c868d36cf691ea45269a72e`) | `c26f2dfa79e124a2b2f75ecdd187ce47ef7e81595767aae905a43e8be7df934f` | 1만~10만 원 및 WIFI 필터 적용 시 갱신된 공간 결과 카드      |

## 원본 PRD 소스 해시 참조

- `design_prd.md`: `46b348c4aee510ca12ec67397271d45d2e40c0ec4858f5c9b776f4b9e12534ed`
- `functional_prd.md`: `87807333bbc858b6fcebe78b26ee12fad3fc44314a0920f78745fc04a8e76747`
- `rea_analysis.md`: `9789706985e2e22bad8ab982c32aa03f81aed00dee6e59b36fd76307e51b130b`
- `screens_prd.md`: `d9d98611fe0c5f0e511e1a41e0294f20c4d36c853b75c9f5533636f63dda8ad8`
- `wireframe_prd.md`: `d25187bb710aaeffde5e8d16e0dc1d9d826a1c7b952c82021991f9e1d1cbde81`
