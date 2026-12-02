# Codex
- 기준일: 2026-12-03 (Asia/Seoul)
- 안정판 CLI **0.173.0** (12월 2일 02:16 UTC, 11:16 KST). GUI 26.1120과 iOS 1.2026.314의 새 버전은 확인되지 않았다.
- 사전공개 **0.175.0-alpha.10** (12월 2일 18:05 UTC, 12월 3일 03:05 KST). 안정판과 별도이며 해당 릴리스에는 구체적인 변경 목록이 없다.

## 안정판 변경
- MCP 연결을 기본으로 공유하며 첫 요청으로 초기화 메시지를 요구하는 구형 로컬 서버를 지원한다.
- 지원되는 동기식 훅을 `onFailure: "block"`으로 설정하면 사전 검사에 실패한 도구를 실행하지 않는다.
- 터미널 상태줄 정렬과 Mermaid 흐름도의 여러 줄 화살표 라벨을 지원한다.

[공식 변경 로그](https://developers.openai.com/codex/changelog) · [안정판](https://github.com/openai/codex/releases/tag/rust-v0.173.0) · [사전공개](https://github.com/openai/codex/releases/tag/rust-v0.175.0-alpha.10)
