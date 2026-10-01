# 👀 Chromatic & Storybook 기반 시각 회귀 테스트

<img width="896" height="426" alt="image" src="https://github.com/user-attachments/assets/367638aa-345c-40f9-af80-c9180938ad10" />

본 프로젝트는 UI 변경으로 인한 의도치 않은 시각적 결함을 방지하기 위해
**컴포넌트 단위 시각 회귀 테스트 체계**를 구축했습니다.

Storybook을 통해 모든 UI 컴포넌트를 독립적으로 관리하고,
Chromatic을 활용하여 변경 사항을 자동으로 비교·검증합니다.

팀원들이 각자 Fork Repository에서 Upstream으로의 PR을 작성하기에 팀원마다의 Repository를 Clone 해서 로컬에서 직접 개발 서버를 띄워 시각적으로 확인해야 했기에 불편함을 느꼈습니다.
Chromatic을 사용하면 Chromatic에 초대된 팀원들은 시각적으로 바로 Storybook 기반으로 시각적으로 확인할 수 있어서 로컬 레포지토리에서 별도의 Clone, Checkout, 개발 서버로 확인하지 않아도 됩니다.

> [!NOTE]
> Fork 저장소에서 올린 PR에는 GitHub Secret(`CHROMATIC_PROJECT_TOKEN`)이 전달되지 않아 Chromatic이 실행되지 않습니다.
> 그래서 작업 브랜치를 원본 저장소(upstream)에 push한 뒤 같은 저장소 안에서 PR을 올리는 방식으로 운영하며, 워크플로도 같은 저장소 브랜치 PR과 수동 실행에서만 동작하도록 제한했습니다.

### 실행 트리거

- `develop`·`main` 브랜치 대상 Pull Request 중 `.storybook/`, `src/`가 바뀐 경우
- 수동 실행(`workflow_dispatch`)
- dependabot PR 제외

### 테스트 전략

- 컴포넌트를 Story 단위로 분리하여 상태별 UI 정의
- 주요 상태(기본, hover, disabled, error 등)를 명시적으로 관리
- PR 단위로 UI 스냅샷을 생성하고 기존 버전과 비교

### 동작 흐름

1. 컴포넌트 변경 후 PR 생성
2. Storybook 기반 UI 스냅샷 생성
3. Chromatic에서 기존 스냅샷과 자동 비교
4. 차이 발생 시 시각적 diff 제공
5. 변경 의도가 명확한 경우에만 승인

### 적용 효과

- UI 변경에 대한 **회귀 버그 사전 차단**
- 코드 리뷰 단계에서 **시각적 검증 가능**
- QA 의존도 감소 및 검증 속도 향상

### 운영 기준

- 모든 UI 변경은 Story 업데이트를 포함해야 한다.
- 시각적 변경은 반드시 Chromatic 검증을 통과해야 병합이 가능하다.

시각 회귀 테스트를 CI 파이프라인에 통합하여
**UI 품질을 지속적으로 검증하는 자동화 체계**를 구축했습니다.
