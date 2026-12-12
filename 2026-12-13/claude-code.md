# Claude Code
- 기준일: 2026-12-13 (Asia/Seoul)

- 신규 CLI: **[2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)** (12월 11일 19:54 UTC). 별도 데스크톱 배포 변경은 확인되지 않았다.

## 주요 변경
- **[Claude Code CLI 2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346):** 백그라운드 세션을 지울 때 다른 세션이 쓰는 worktree까지 삭제되던 문제와 중지한 원격 작업에서 이전 메시지가 다시 실행되던 문제를 고쳤다.
- Monitor를 시작한 하위 에이전트가 결과 없이 끝나거나 재개할 때 작업을 잃던 문제를 고쳤다.
- 되감기 요약에서 앞선 일부 대화가 빠지거나 오랜 대화 중 프로젝트 지침이 크게 바뀌면 요청이 실패하던 문제를 고쳤다.
- OpenTelemetry 기록에 오류 유형과 도구 이름 등을 더한다. 오류로 끝난 턴 상태가 달라져 기존 집계가 바뀔 수 있다.
