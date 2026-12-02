# Google Antigravity
- 기준일: 2026-12-03 (Asia/Seoul)
- 공식 앱 **2.37.0** (11월 30일자). 공식 GitHub CLI **1.5.22** (12월 2일 07:05 UTC, 16:05 KST). IDE 2.8.0과 SDK 0.1.24의 새 버전은 확인되지 않았다.

## 변경
- 앱에서 링크를 끌어오면 제목을 미리 보여 주고, 사이드바 대화를 입력창으로 끌어 참조할 수 있다. 관리자가 차단한 항상 허용 규칙이 되살아나던 문제를 수정했다.
- CLI의 `agy usage`로 대화를 시작하지 않고 계정 사용량을 확인한다. 같은 파일의 여러 편집을 한 번에 적용해 일부만 반영되는 상황을 방지한다.
- 오케스트레이터 안에서 워크플로 에이전트가 멈추거나 제대로 시작하지 못하던 문제를 고쳤다. 자식 에이전트 사용량은 부모 세션에 반영한다.

[앱 변경 로그](https://antigravity.google/docs/changelog?tab=hub) · [공식 CLI 릴리스](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.22)
