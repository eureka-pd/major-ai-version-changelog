# Codex
- 기준일: 2026-12-10 (Asia/Seoul)
- 비교 기준: main의 .version 및 2026-12-09 기록

## CLI 안정판 0.175.0 · 12월 9일 10:53 KST
- 스크립트의 `codex exec --cloud`에서 클라우드 작업 실행과 기존 스레드 재개, JSON 스트리밍을 지원한다. 기존 `codex cloud`, `codex apply`는 제거했다.
- 하위 디렉터리에서 `/diff`를 열어도 워크트리 전체의 스테이징·미스테이징·미추적 변경을 확인할 수 있다. 플러그인은 기존 승인 절차를 사용해 `plugin.json`에 훅을 선언할 수 있다. [공식 릴리스](https://github.com/openai/codex/releases/tag/rust-v0.175.0)

## 사전판과 앱 기능
- [0.177.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.2)는 12월 9일 20:59 KST 공개. 릴리스 페이지에 세부 변경은 없다.
- [Capture](https://help.openai.com/ko-kr/articles/20001731-capturing-screenshots-and-videos-in-codex)는 실행 중 앱을 스크린샷이나 짧은 영상으로 기록할 수 있는 별도 플러그인이다. PR에 공유하기 전에 민감한 정보와 첨부 링크의 공개 범위를 확인한다. 데스크톱·모바일의 새 버전 번호는 확인되지 않았다.
