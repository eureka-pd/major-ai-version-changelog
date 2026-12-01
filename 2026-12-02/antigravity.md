# Google Antigravity
- 기준일: 2026-12-02 (Asia/Seoul)
- 공식 GitHub CLI **1.5.21** (12월 1일). 앱 2.36.0, IDE 2.8.0, SDK 0.1.24의 새 버전은 확인되지 않았다. 다운로드 페이지의 CLI 표기보다 GitHub 배포판이 앞서 있다.

## 변경
- `/diff`와 파일 편집 확인 화면의 전체화면 diff에 마우스 탐색, 스크롤 및 선택 복사 기능을 추가했다.
- `PostToolUse` 훅이 모델에 전달되기 전 도구 출력을 교체하거나 가릴 수 있다. 에이전트 플러그인 훅이 보낸 추가 컨텍스트도 반영한다.
- 버전이 여럿인 스킬 디렉터리에서 `stable` 또는 가장 높은 SemVer 하나만 불러온다.
- 모델 전환 후 대화 압축 오류와 캐시 재사용 문제를 수정하고 로그인 시 일부 일시적 통신 오류를 재시도한다.

[공식 CLI 릴리스](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.21) · [제품 변경 로그](https://antigravity.google/changelog) · [다운로드](https://antigravity.google/download)
