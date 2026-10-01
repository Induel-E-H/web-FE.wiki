# ✅ 테스트 자동화
<img width="899" height="438" alt="image" src="https://github.com/user-attachments/assets/fa853ceb-65da-459e-9d82-ee15de16642a" />

## 테스트 CI

Github Actions 기반으로 PR 단위로 `테스트 실행 -> 결과 수집 -> 커버리지 리포트 코멘트 작성`까지 컴포넌트 테스트를 자동화했습니다.

### 실행 트리거

- `develop`·`main` 브랜치 대상 Pull Request 생성/업데이트
  - 테스트와 관련 없는 파일만 바뀐 PR은 `paths-filter`로 판단해 실행을 건너뛰고, 코멘트에 건너뜀으로 표시
- 수동 실행(`workflow_dispatch`)
- dependabot PR 포함 (라이브러리 업데이트에 따른 버그 제거)

### 실행 파이프라인

1. 환경 구성

- Node.js 24
- npm ci (lockfile 기반 동일 환경 보장)

2. 테스트 실행

- npm run test:coverage
- Vitest 기반 테스트 + 커버리지 수집

3. 커버 결과 Github Actions 아티팩트 저장

- coverage/
- pr_number.txt

4. 후속 워크플로우(`component-test-comment`) 트리거

- Github Actions 아티팩트에 저장한 Coverage 결과 다운로드
- coverage-summary.json 파싱
- PR에 자동 코멘트 생성, 존재 시 업데이트

> [!NOTE]
> 한 워크플로우에서 댓글 수행까지 하려 했으나 Fork 레포지토리 -> 원본 레포지토리 PR에서 GITHUB_TOKEN에 접근할 수 없는 문제가 발생하여 댓글 작성은 별도의 워크플로우로 분리하여 문제를 해결했습니다.

## 커버리지 시각화 정책 (CI Comment)

커버리지는 단순 수치가 아닌 의사 결정 도구로 사용합니다.
PR 코멘트에 요약 + 파일 단위 상세 정보를 함께 제공하여 리팩토링이나 테스트가 필요한 곳을 탐색합니다.

| 색상 | 수치     | 상태                           |
| ---- | -------- | ------------------------------ |
| 🟢   | 90% 이상 | 안정                           |
| 🟠   | 50~89%   | 개선 필요                      |
| 🔴   | 50% 미만 | 리팩토링 또는 테스트 추가 필수 |
