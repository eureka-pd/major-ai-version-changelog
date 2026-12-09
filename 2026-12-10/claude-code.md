# Claude Code
- 기준일: 2026-12-10 (Asia/Seoul)
- 비교 기준: main의 .version 및 2026-12-09 기록

## CLI 2.1.340 · 12월 9일 07:05 KST
- Apple Silicon의 x64 Linux 컨테이너에서 발생하던 충돌과 Git 응답 지연으로 멈추는 문제를 수정했다. 2.1.339에서 일부 플러그인이 업데이트 후 비활성화되던 문제도 고쳤다.
- Code Mode에서 질문과 권한 확인이 일찍 닫히던 문제를 고쳤다. 파일 읽기·편집이 오래 걸릴 때 대기 한도를 20초에서 5분으로 늘렸다.
- 조직 관리자는 관리 설정에서 추론 강도를 고정할 수 있다. Anthropic Enterprise Admin Console로 관리하는 Vertex AI 조직에는 Google 로그인을 추가했다.

[공식 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)
