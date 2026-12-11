# Claude Code
- 기준일: 2026-12-12 (Asia/Seoul)

- 신규 CLI: **[2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)** (12월 10일 22:04 UTC 공개). 데스크톱 앱 별도 배포 번호 변경은 확인되지 않았다.

## 주요 변경
- `/workflows`에서 `p`를 눌러 실패하거나 중단한 워크플로를 재개할 수 있다. 완료된 에이전트는 다시 실행하지 않는다.
- 질문을 보낸 뒤 같은 응답에서 계획한 다른 행동을 계속하지 않고 사용자 답을 받은 다음 다시 판단한다.
- Auto mode에서는 스킬·명령·에이전트에 포함된 훅의 승인 결과를 적용하지 않는다. 설정과 플러그인에 정의한 훅은 여전히 승인할 수 있다.
- 되감기 때 거부된 Claude 편집 때문에 사용자 변경까지 덮어쓰던 문제와 worktree·하위 에이전트에서 일반 Bash 명령을 거부하던 문제를 수정했다.
- Windows에서 한국어·일본어·중국어 명령 출력이 깨지던 문제를 수정했다.

출처: [Anthropic 변경 이력](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
