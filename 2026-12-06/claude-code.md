# Claude Code
- 기준일: 2026-12-06 (Asia/Seoul)
- 비교 기준: main의 .version 및 2026-12-05 기록

## CLI 2.1.337
- 터미널에서 Git 주소를 지정해 플러그인을 바로 설치할 수 있다. 지원되는 Desktop·Cloud·Remote Control 세션에서 실행 중인 스킬을 백그라운드로 보낼 수 있다.
- Git 상태 조회가 느릴 때 대화 압축 뒤 브랜치 정보가 사라지거나, 활성 세션을 분기했을 때 `/loop`가 두 번 실행되던 문제를 고쳤다.
- 이미 끝난 워크플로 에이전트를 다시 실행하지 않고 클라우드 및 자체 호스팅 세션을 이어갈 수 있는 경우를 올바르게 표시한다.

[공식 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)
