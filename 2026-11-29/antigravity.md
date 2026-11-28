# Antigravity
- 기준일: 2026-11-29 (Asia/Seoul)
- **CLI 1.5.18 → 1.5.19**. 공식 GitHub 릴리스 11월 28일자. `agy conversations list`가 대화와 디스크 사용량을 보여준다. `agy conversations clean`은 조건에 맞는 대화와 하위 에이전트 기록까지 삭제하며 `--dry-run`으로 대상을 먼저 확인할 수 있다.
- 전체 화면의 대화 기록 모드에서 내용을 검색하고 이전 프롬프트를 다시 불러와 편집할 수 있다. 이 되감기는 대화만 바꾸며 작업 파일을 되돌리지 않는다.
- 관리자가 제거한 항상 허용 규칙이 작업 중 되살아나는 오류를 수정했다. `agy acp`에서 성공한 MCP 호출이나 파일 읽기 결과가 이벤트에 빠지던 문제도 고쳤다.
- 앱 **2.36.0**, 별도 IDE **2.8.0**, SDK **0.1.24** 유지. 확인 시점에 웹 변경 로그의 CLI 항목은 1.5.16까지 표시돼 CLI 바이너리는 공식 GitHub 릴리스를 기준으로 했다.

## 출처
- [Google · Antigravity CLI 1.5.19](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.19)
- [Google · Antigravity 공식 변경 로그](https://antigravity.google/docs/changelog)
