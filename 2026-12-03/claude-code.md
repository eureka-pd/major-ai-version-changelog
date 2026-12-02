# Claude Code
- 기준일: 2026-12-03 (Asia/Seoul)
- 공식 CLI **2.1.334** (12월 1일 22:12 UTC, 12월 2일 07:12 KST). 별도 GUI 신규 버전은 확인되지 않았다.

## 변경
- 로컬 `/code-review`가 변경 파일의 상위 폴더에 있는 `REVIEW.md`도 적용한다.
- `/model` 목록이 25개를 넘으면 모델명과 ID로 검색할 수 있다. `/config`에서는 자동 압축 창 크기를 확인하고 조정한다.
- 워크트리가 잘못된 브랜치에서 시작하거나 재개 시 푸시하지 않은 커밋을 잃던 문제를 수정했다.

[공식 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) · [변경 로그](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
