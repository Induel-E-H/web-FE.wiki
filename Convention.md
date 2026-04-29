# 🤝 컨벤션

## 📜 Github 브랜치 전략

기존 Github Flow에서 Git Flow로 전략을 변경했습니다.

### 변경 사유

프로젝트는 `Netlify`를 통해 배포되며, 월별 배포 리소스가 제한되어 있습니다.

- 배포 1회당 15토큰 소모. (무료 달 300토큰)
- 트래픽 (접속, 이미지 전송 등)에 따라 추가 소모 발생

Github Flow 구조에서는 기능 브랜치가 `main`에 직접 병합되며 병합 시마다 자동 배포가 발생합니다.

이로 인해

- 불필요한 배포 증가
- 배포 리소스 초과 위험

이 발생할 수 있어, 중간 통합 브랜치(`develop`)을 두는 구조로 변경했습니다.

적용 전략

- `develop`: 기능 통합 및 검증, QA
- `main`: 배포 기준 브랜치

## 📛 Github 브랜치 네이밍 컨벤션

브랜치 목적을 명확히 하기 위해 Prefix 기반 네이밍 규칙을 적용합니다.

1. 기능 추가: `feat/{feature}`
   - ex) `feat/hero`, `feat/history`
2. 버그 수정: `fix/{issue}`
   - ex) `fix/popup`
3. 리팩토링: `refactor/{scope}`
   - ex) `refactor/map`
4. 문서: `docs/{document}`
   - ex) `docs/readme`

## 🗒️ Release Note 작성

버전 관리는 Semantic Versioning을 따릅니다.

- `1.0.0`: 모든 도메인 구현 완료 후 최초 안정 배포

### Major (X.0.0)

- 호환성을 깨는 변경
- 전체 디자인 개편
- 구조적 변경

### Minor (0.X.0)

- 기존 기능과 호환되는 신규 기능 추가

### Patch (0.0.X)

- 버그 수정
- 성능 개선
- 내부 로직 개선
- 의존성(라이브러리) 업데이트
- 문서 작업

## 🛡️ 브랜치 보호 룰

코드 품질과 협업 프로세스를 강제하기 위한 정책입니다.

- Default: `main`
  - Restrict deletions: 실수로 인한 브랜치 삭제 방지
  - Require a pull request before merging: 직접 Push 금지, PR 필수
    - Dismiss stale pull request approvals when new commits are pushed: 새 커밋 추가 시 기존 승인 무효화
    - Require conversation resolution before merging: 모든 리뷰 코멘트 해결 필수
  - Block force pushes: 강제 push (`--force`) 금지

- `develop`
  - Restrict deletions: 실수로 인한 브랜치 삭제 방지
  - Require a pull request before merging: 직접 Push 금지, PR 필수
    - Dismiss stale pull request approvals when new commits are pushed: 새 커밋 추가 시 기존 승인 무효화
    - Require conversation resolution before merging: 모든 리뷰 코멘트 해결 필수
  - Require status checks to pass: 테스트, 빌드 등 CI 통과 시에만 merge 가능(`vitest 컴포넌트 테스트 필수`)
  - Block force pushes: 강제 push (`--force`) 금지

## ✏️ 커밋 컨벤션

| 접두사      | 설명                   | 예시                                 |
| ----------- | ---------------------- | ------------------------------------ |
| ✨ feat     | 기능 추가              | ✨ feat: Hero 섹션 구현              |
| 👹 fix      | 버그 수정              | 👹 fix: 팝업 열리지 않는 버그 수정   |
| 🔨 refactor | 리팩토링               | 🔨 refactor: 팝업 구조 변경          |
| ⚡️ perf     | 성능 개선              | ⚡️ perf: lighthouse 접근성 점수 향상 |
| 📝 docs     | 문서 작성, 명세서 작성 | 📝 docs: hero 명세서 작성            |
| ✅ test     | 테스트 관련            | ✅ test: hero 테스트 작성            |
| ⚙️ chore    | 셋팅 관련              | ⚙️ chore: AI 명령어 추가             |
| 🧹 clean    | 코드 정리              | 🧹 clean: import 코드 정리           |
