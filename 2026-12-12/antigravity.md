# Antigravity
- 기준일: 2026-12-12 (Asia/Seoul)

- 신규 CLI 바이너리: **[1.5.29](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.29)** (12월 11일 06:57 UTC). App 2.39.0과 IDE 2.10.0 유지.

## 주요 변경
- `/diff` 검색에서 `f:`와 `-f:`로 파일 경로를 포함하거나 제외할 수 있고 와일드카드도 쓸 수 있다.
- Remote Control로 호스트가 잠기는 일을 막기 위해 원격 로그인·로그아웃·플랜 변경을 차단한다. 큰 변경 내용을 열 때는 화면에 보이는 파일부터 불러온다.
- 직접 Gemini API 키를 쓰는 세션에서 웹 검색, 대화 제목, 커밋 메시지 요청이 404를 내던 문제를 수정했다.
- 권한 저장 실패를 숨기지 않고 동시 변경을 순서대로 저장한다. 사용량 정보가 없을 때는 한도 소진으로 표시하지 않는다.

출처: [Antigravity 제품별 변경 이력](https://antigravity.google/docs/changelog/)
