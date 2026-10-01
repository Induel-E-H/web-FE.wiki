# 🟢 Lighthouse 자동화
<img width="694" height="843" alt="image" src="https://github.com/user-attachments/assets/bec0c7ef-f595-4b40-8534-af0b15a68eca" />

## Lighthouse CI

Github Actions 기반으로 PR 단위에서 `성능 측정 -> 결과 수집 -> 리포트 생성`까지 Lighthouse CI 기반 성능 검증을 자동화했습니다.

### 실행 트리거

- `develop`·`main` 브랜치 대상 Pull Request 생성/업데이트
  - `src/`, `package.json`, `package-lock.json`, `vite.config.ts`, `.lighthouserc.*.cjs`가 바뀐 경우에만 실행
- 수동 실행(`workflow_dispatch`)
- dependabot PR 제외

> [!NOTE]
> CI 측정은 같은 조건에서 변경 전후를 비교하는 **성능 회귀 감지**용입니다.
> CDN·압축·외부 스크립트가 포함된 실제 성능 수치는 배포된 사이트에서 별도로 측정합니다.

### 실행 파이프라인

1. 환경 구성

- Node.js 24
- npm ci (lockfile 기반 동일 환경 보장)

2. 빌드

- npm run build:prod
- 정적 파일(dist) 기반 성능 측정 준비

3. Lighthouse 실행

- Mobile / Desktop 분리 실행
- 각 환경 3회 측정 후 대표값 사용

4. 측정 결과 Github Actions 아티팩트 저장

- lhci_reports/
- pr_number.txt

5. 후속 워크플로우(`lighthouse-comment`) 트리거

- Github Actions 아티팩트에 저장한 manifest.json 결과 다운로드
- manifest.json 기반 결과 파싱
- PR에 자동 코멘트 생성, 존재 시 업데이트

> [!NOTE]
> 한 워크플로우에서 댓글 수행까지 하려 했으나 Fork 레포지토리 -> 원본 레포지토리 PR에서 GITHUB_TOKEN에 접근할 수 없는 문제가 발생하여 댓글 작성은 별도의 워크플로우로 분리하여 문제를 해결했습니다.

## Lighthouse Comment

측정 결과를 단순 로그가 아닌 PR 리뷰 가능한 형태로 가공하여 제공한다.

### 카테고리 점수

- Performance
- Accessibility
- Best Practices
- SEO

### 주요 성능 지표

- FCP (First Contentful Paint)
- LCP (Largest Contentful Paint)
- TBT (Total Blocking Time)
- CLS (Cumulative Layout Shift)
- Speed Index

### 리포트 구성

- Mobile / Desktop 결과 분리 제공

### 성능 시각화 정책

| 색상 | 수치     | 상태                        |
| ---- | -------- | --------------------------- |
| 🟢   | 90% 이상 | 안정                        |
| 🟠   | 50~89%   | 성능 개선 필요              |
| 🔴   | 50% 미만 | 병목 존재, 최적화 우선 필요 |
