# 다시시흥 앱 디자인

이 폴더의 디자인 기준은 연결된 [Figma 파일](https://www.figma.com/design/twRqxJHU5E51kuZMdH6xjD/%EB%8B%A4%EC%8B%9C%EC%8B%9C%ED%9D%A5-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8)입니다. Figma 파일의 `v2 · 00 컴포넌트`부터 `v2 · 06 제공자`까지를 기준으로 문서를 정리했습니다. 화면을 설명할 때 Figma에 보이는 이름을 먼저 쓰고, 기존 SCN ID는 연결이 분명한 경우에만 보조 식별자로 사용합니다.

Figma에서 사용자 앱은 다크 테마를 기본으로 하며 하단 탭은 **공간 탐색 · 커뮤니티 · 내 활동** 3개입니다. 제공자 기능은 별도 관리자 웹이 아니라 앱의 제공자 화면군으로 표현되어 있습니다. 제공자 화면에는 공간 등록 5단계, 공간 정보 수정, 받은 신청 검토/승인, 내 공간 관리, 받은 신청 목록, 공간 검수 상태/보완이 있습니다.

## 문서

- [화면 설계 상세 명세](screens/2026-10-16-screen-design-spec.md)
- [화면 목록](screens/screen-list.md)
- [화면 흐름](screens/2026-10-16-screen-flow.md)
- [컴포넌트](screens/components.md)
- [UX 문구](screens/ux-copywriting.md)
- [디자인 시스템 및 토큰](tokens/design-system.md), [기본 토큰 JSON](tokens/tokens.json)
- [Figma 화면 인계](screens/2026-10-16-wireframe-handoff.md)

기존 PRD는 기획 근거로 유지합니다. 화면 시각물과 와이어프레임은 Figma에서 관리하고 저장소에는 복제하지 않습니다. Figma와 정책·기능 계약이 다를 경우 정책은 [제품 범위](../docs/product-scope.md)와 [미정 결정](../docs/pending-decisions.md)에서 확인합니다.
