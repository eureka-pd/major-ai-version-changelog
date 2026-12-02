# Cursor / Grok Build
- 기준일: 2026-12-03 (Asia/Seoul)
- 통합 **Grok Build CLI 2.0.6** (공식 변경 로그 12월 1일자, 게시 시각 미표기).
- 기존 Cursor 설치 스크립트는 별도 빌드 **2026.12.02-5c6ebdc**를 가리킨다. 해당 빌드 전용 공개 변경 목록은 확인되지 않았다. 다운로드 페이지 GUI 표기는 3.32, SDK는 1.5.0이다.

## 통합 CLI 변경
- 자동 실행에서 `--output-format stream-json`으로 워크플로 에이전트 출력을 포함한 줄 단위 JSON 이벤트를 기록할 수 있다.
- 내려받은 빌드의 버전이 요청한 버전과 다르면 업데이트를 적용하지 않는다. 손상된 세션에 대한 진단도 개선했다.

[공식 변경 로그](https://grok.com/product/build/changelog#2-0-6) · [기존 설치 스크립트](https://cursor.com/install) · [데스크톱](https://cursor.com/download) · [SDK](https://prod.cursor.com/docs/release-notes)
