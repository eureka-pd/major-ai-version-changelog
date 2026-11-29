# Antigravity
- 기준일: 2026-11-30 (Asia/Seoul)
- **CLI 1.5.19 → 1.5.20**. 공식 GitHub 릴리스 11월 29일자. `agy conversations compact`는 사용 중이 아닌 저장 대화의 중복 메타데이터를 줄이고 원본을 백업한다. `--dry-run`으로 예상 변경을 확인하고 `--undo`로 복원할 수 있다.
- 커스텀 모델 설정이 `xhigh`와 `max`를 받을 수 있다. Gemini Developer API 요청 변환부의 `max` 처리도 추가됐으며, 이 변경이 모든 모델과 공급자의 지원을 보장하지는 않는다.
- 비대화형 실행에서 잘못된 `--conversation` ID를 지정하면 성공 코드로 새 대화를 만드는 대신 오류로 종료한다. ACP 세션 조회에서 다른 앱의 대화를 숨기고 불러오기·재개 요청은 초기에 거절한다.
- 별도 앱 **2.36.0**, IDE **2.8.0**, SDK **0.1.24**에 새 버전 없음.

## 출처
- [Google · CLI 1.5.20 릴리스](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.20)
- [Google · 공식 변경 로그](https://antigravity.google/docs/changelog)
