# Claude Code
- 기준일: 2026-12-11 (Asia/Seoul)
- CLI: **2.1.341** (12월 9일 20:25 UTC 공개). 데스크톱 앱의 별도 배포 번호 변경은 확인되지 않았다.

## 변경점
- `customHeadersHelper`로 모델 게이트웨이 요청에 단기 토큰 같은 HTTP 헤더를 추가할 수 있다.
- 백그라운드 세션 재시작 뒤 예약 작업이 누락되거나 여러 세션에서 중복 실행되던 문제를 수정했다.
- 데스크톱에서 메시지를 되감거나 편집한 뒤 작업이 지정된 worktree를 벗어나던 문제를 수정했다. 클라우드 `/code-review`도 저장소의 `REVIEW.md`를 따르도록 고쳤다.
- 큰 파일을 한 턴에 반복 편집할 때 메모리가 급증하던 문제와, 명령 출력을 파이프로 넘긴 Xcode·Swift·Android Gradle 테스트의 실패가 제대로 표시되지 않던 문제를 수정했다.

출처: [공식 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) · [변경 이력](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
