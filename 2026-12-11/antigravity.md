# Antigravity
- 기준일: 2026-12-11 (Asia/Seoul)
- CLI 바이너리 **1.5.28** (12월 10일 07:34 UTC 공개). App **2.39.0**, IDE **2.10.0** 유지.

## CLI 변경점
- `/config`에서 컨텍스트 사용량, 모델 사용 한도, 한도 초기화까지 남은 시간을 골라 표시할 수 있다. 기본값은 꺼짐이다.
- Gemini Enterprise, Vertex AI 종량제, ADC 세션에서도 Orchestrator의 계획·실행 모델을 계정에 허용된 목록에서 고를 수 있다.
- 상태줄과 창 제목 명령에 하위 에이전트의 승인 대기가 반영된다. 턴 취소 뒤 대기열이 멈추던 문제와 ACP 시작 때 다른 중단 대화가 재개되던 문제를 수정했다.
- 사용량 데이터가 누락되면 0으로 표시하지 않는다. 일부 OS 프록시 및 MCP OAuth 자격 증명 갱신 문제도 수정했다.

출처: [CLI 공식 릴리스](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.28) · [제품별 변경 이력](https://antigravity.google/docs/changelog/)
