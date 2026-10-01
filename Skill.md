# 🔧 기술 근거

## React + Typescript + Vite

UI 구성 요소가 단순 정적 구조가 아닌 상태 기반 인터랙션 중심이기 때문에 컴포넌트 단위 상태 관리가 가능한 **REACT**를 채택했다.  
프로젝트 규모가 클 경우 타입 안정성이 필수적이라 판단했다. 런타임 타입 오류를 사전에 차단하고 유지보수성을 확보하기 위해 **TYPESCRIPT**를 도입했다.

빌드 도구로는 Vite를 선택했다. Vite는 개발 환경에서 번들링 없이 ESM 기반으로 동작하여 초기 구동 속도와 변경 반영 속도가 빠르며, 프로덕션 빌드 시에는 Rollup을 활용해 최적화된 번들링을 제공한다.  
또한, Vite는 React와 Typescript를 기본적으로 지원하여 설정이 간편하고, 개발 경험을 향상시킬 수 있기 때문에 Vite를 선택했다.

이후 빌드 속도를 높이기 위해 Rust 기반 번들러 Rolldown을 사용하는 `rolldown-vite`로 전환했고, React Compiler(`babel-plugin-react-compiler`)를 적용해 `useMemo`·`useCallback` 같은 수동 메모이제이션 없이도 렌더링 최적화가 자동으로 적용되도록 했다.

<img width="333" height="231" alt="image" src="https://github.com/user-attachments/assets/44c97979-160a-45c4-bdc5-cecf5a7531fd" />

## Lightning CSS

브라우저 호환성 확보를 위해 **Lightning CSS**을 도입했다.

최신 CSS 문법을 유지하면서도 구형 브라우저 대응이 필요한 상황에서, 수동 prefix, 미디어 쿼리 관리 비용이 비효율적이라 판단했다.
빌드 단계에서 자동으로 vendor prefix(`-webkit` 등)을 추가하여 크로스 브라우징 문제를 사전 차단할 수 있다.
PostCSS + Autoprefixer 대비 설정 복잡도가 낮고, Rust 기반으로 동작하여 빌드 성능도 우수하기에 선택했다.

개발자는 최신 표준 중심으로 작성하고 호환성은 빌드 단계에서 라이브러리를 통해 해결하는 구조를 확보했다.

<img width="896" height="448" alt="image" src="https://github.com/user-attachments/assets/0e81a49d-5f6c-40d7-906a-7e54e880c469" />

## Zustand

도메인 간 상태 공유 구조 단순화를 위해 **Zustand**를 도입했다.

History, Award 도메인에서 단일 상태를 여러 컴포넌트가 참조하는 구조가 발생했다.
Props Drilling, Context 남용으로 유지보수 비용 증가로 이어지며 불필요한 함수 인자가 발생한다.
중앙 스토어 기반으로 상태를 관리하여 불필요한 상태 전달 제거 및 코드량 절감을 할 수 있었다.

경량 상태 관리 + 도메인 단위 확장성 확보를 동시에 달성했다.

<img width="896" height="340" alt="image" src="https://github.com/user-attachments/assets/fd009aa1-bd9c-4d0e-a9dd-e8450b95b8a0" />


## Framer Motion

애니메이션 관리 일원화를 위해 **Framer Motion**을 도입했다.

기존 CSS keyframes 기반 애니메이션은 스타일과 로직이 분리되어 추적이 어렵고, 상태 기반 인터렉션 처리에 한계가 존재한다.
애니메이션을 TSX 코드 내부로 이동하여 UI 상태와 애니메이션 로직을 동일 레이어에서 관리할 수 있다.
조건부 렌더링과 자연스럽게 결합하여 동적 인터렉션 구현을 단순화할 수 있다.

<img width="896" height="414" alt="Location" src="https://github.com/user-attachments/assets/8a850c9c-73c3-4823-922b-7089d301f52a" />

## Three.js

클라이언트 요구사항이 "동적인 물결 형태의 배경" 이었기 때문에, 단순 CSS/Canvas로 구현하기 보다 GPU 기반 렌더링이 가능한 **THREE.JS**를 선택했다.  
Three.js는 WebGL을 추상화하여 3D 그래픽스를 쉽게 구현할 수 있게 해주는 라이브러리로, 복잡한 3D 효과와 애니메이션을 효율적으로 구현할 수 있다.  
또한, Three.js는 활발한 커뮤니티와 풍부한 예제, 다양한 기능을 제공하여 개발자가 원하는 시각적 효과를 쉽게 구현할 수 있기 때문에 Three.js를 선택했다.

> [!NOTE]
> Three.js로 모델링한 물결 배경은 이후 60fps 21초 무한 루프 영상으로 사전 렌더링하여 대체했고, 런타임 의존성에서는 제거했다.
> 모바일에서 Three.js 청크 로드와 셰이더 컴파일 동안 배경이 비어 보이는 문제를 해결하기 위해서였다. 자세한 내용은 [📈 결과 - Hero 배경 최적화](https://github.com/Induel-E-H/web-FE/wiki/Result#hero-배경-최적화)를 참고한다.

<img width="896" height="448" alt="583584893-ddbe2b20-baa9-47ed-86f8-d98ebac9e975" src="https://github.com/user-attachments/assets/8291be31-141a-4032-84ad-063f1bc2651d" />

## @gullabs/react-flipbook

History 위젯의 "책처럼 보여달라"는 요구사항을 위해 페이지 넘김 엔진으로 **@gullabs/react-flipbook**을 사용했다.

하드커버, 드래그로 모서리를 접어 넘기기, 넘김 진행 상태 이벤트 등 실제 책에 가까운 동작을 제공하면서도 React 컴포넌트로 사용할 수 있다.
엔진이 제공하지 않는 연속 넘김, 먼 장 이동 시 가운데 건너뛰기, 종이 두께, 태블릿·모바일의 한 쪽씩 넘기는 보기는 엔진 이벤트 위에 직접 구현했다.

모서리를 조금 접었을 때 뒤 페이지가 보이지 않는 엔진 버그는 라이브러리 수정을 기다리지 않고 `patch-package`로 직접 패치해 저장소에서 관리한다.

## Vitest

> [!CAUTION]
> 테스트 커버리지 100%는 오히려 실제 코드 변경이 발생할 때마다 테스트 코드도 함께 변경해야 하는 부담이 발생하기에 커버리지 100%는 지양했습니다.

테스트 프레임워크는 Vite와의 통합성이 높은 Vitest를 채택했다. Jest와 유사한 API를 제공하기 때문에 러닝 커브를 최소화할 수 있다는 장점도 있었다.  
테스트는 단순 품질 보증을 넘어 리팩토링 안정성 확보 수단으로 활용할 수 있다. 리팩토링은 결과는 동일하나 코드나 구조를 변경한다.  
리팩토링 시 실수로 로직을 변경했을 때 빠르게 감지할 수 있기 때문에 테스트 코드를 작성하는 것이 중요하다고 생각한다.

또한, 요구사항 명세서에 대한 내용을 미리 테스트로 만들어두면 개발 과정에서 요구사항을 빠뜨리지 않고 구현할 수 있기 때문에 테스트 코드를 작성하는 것이 중요하다고 생각한다. 따라서 Vitest를 사용하여 테스트 코드를 작성하기로 결정했다.

<img width="795" height="238" alt="image" src="https://github.com/user-attachments/assets/93121c2f-76f4-4adc-bc00-712429917cff" />

## Google Lighthouse

프론트엔드 경험이 제한된 팀 상황에서 객관적 지표 + 개선 가이드 제공 도구로 활용 가치가 높은 것은 Lighthouse라고 판단했다.  
정략적 기준 없이 성능을 판단하는 것은 비효율적이므로 Lighthouse를 통해 성능 / 접근성 / SEO를 수치 기반으로 관리할 수 있다.  
이를 통해 팀 내에서 성능과 접근성에 대한 인식을 높이고, 개선이 필요한 부분을 명확히 파악할 수 있기 때문에 Google Lighthouse를 사용하기로 결정했다.

<img width="757" height="954" alt="image" src="https://github.com/user-attachments/assets/2fcb02fa-316a-41ab-b5f7-c3e6677ca71d" />

## Husky + Commitlint

팀 내 커밋 메시지 규칙을 일관되게 유지하기 위해 Husky와 Commitlint를 사용하기로 결정했다.  
Husky는 Git 훅을 쉽게 설정할 수 있게 해주는 도구로, 커밋 전에 자동으로 Commitlint를 실행하여 커밋 메시지가 규칙에 맞는지 검증할 수 있다.  
이를 통해 팀 내에서 일관된 커밋 메시지 스타일을 유지하고, 커밋 기록을 더 명확하게 관리할 수 있기 때문에 Husky와 Commitlint를 사용하기로 결정했다.

<img width="1022" height="307" alt="image" src="https://github.com/user-attachments/assets/5bc18b05-2305-4754-b78d-4eeefdd5b727" />

## Lint + Prettier

> [!CAUTION]
> 과한 Lint 설정은 오히려 팀 내 코드 작성에 대한 러닝 커브가 발생하여 생산성이 떨어지기에 필수적인 Lint 규칙만 사용했습니다.

코드 품질을 유지하고 일관된 코드 스타일을 적용하기 위해 Lint와 Prettier를 사용하기로 결정했다.  
Lint는 코드에서 잠재적인 오류를 식별하고, 코드 스타일 규칙을 적용하여 코드 품질을 향상시킬 수 있다.

Prettier는 코드 포맷터로, 일관된 코드 스타일을 자동으로 적용하여 팀 내에서 코드 스타일에 대한 논쟁을 줄이고 생산성을 높일 수 있다.  
이를 통해 팀 내에서 일관된 코드 스타일과 높은 코드 품질을 유지할 수 있기 때문에 Lint와 Prettier를 사용하기로 결정했다.

<img width="832" height="232" alt="image" src="https://github.com/user-attachments/assets/cb9a0821-2067-4463-98a9-48caac9f9d3a" />

## Mise

Mise는 프로젝트별로 Node 버전을 설정할 수 있게 해주는 도구로, 프로젝트 루트의 `mise.toml` 파일에 원하는 Node 버전을 지정할 수 있다. 이를 통해 팀원들이 프로젝트에서 일관된 Node 버전을 사용하도록 강제할 수 있기 때문에 Mise를 사용하기로 결정했다.

프로젝트를 여러 개 동시에 진행하는 팀원의 경우 Node 버전이 프로젝트마다 다를 수 있기 때문에 실수로 다른 프로젝트의 Node 버전을 사용한 상태로 작업해야 하는 프로젝트 진입 후 npm install을 했을 경우 의존성 문제가 발생할 수 있다.  
Mise를 사용하여 프로젝트별로 Node 버전을 설정하면 이러한 문제를 방지할 수 있기 때문에 Mise를 사용하기로 결정했다.

## Storybook + Chromatic

컴포넌트 단위로 UI를 개발하고 문서화하기 위해 Storybook과 Chromatic을 사용하기로 결정했다.  
Storybook은 독립적으로 컴포넌트를 개발하고 테스트할 수 있는 환경을 제공하여, UI 컴포넌트의 재사용성과 유지보수성을 향상시킬 수 있다. Chromatic은 Storybook과 통합되어 시각적 회귀 테스트를 자동화하여, UI 변경으로 인한 버그를 사전에 발견할 수 있도록 도와준다.  
이를 통해 팀 내에서 일관된 UI 컴포넌트를 개발하고, 변경 사항에 대한 신뢰성을 높일 수 있기 때문에 Storybook과 Chromatic을 사용하기로 결정했다.

또한, 팀원들은 각자 Fork Repository로 작업을 진행하기 때문에 Pull Request를 통해 코드 리뷰를 진행하는데, Storybook과 Chromatic을 사용하면 UI 변경 사항에 대한 시각적 검증이 가능하기 때문에 코드 리뷰 과정에서 UI 변경으로 인한 버그를 사전에 발견할 수 있기 때문이다.  
Storybook을 사용하여 컴포넌트 단위로 UI를 개발하면, 팀 내에서 일관된 UI 컴포넌트를 개발할 수 있고, 유지보수성을 향상시킬 수 있기 때문에 Storybook과 Chromatic을 사용하기로 결정했다. 기능 구현이 초점이 되는 외주 작업에서 Storybook은 필수적이라 판단했기에 도입했다.

<img width="896" height="448" alt="storybook" src="https://github.com/user-attachments/assets/3e72ebb3-0437-4389-a72d-309764ff51fd" />

<img width="896" height="426" alt="chromatic" src="https://github.com/user-attachments/assets/2dc6af26-e0b8-4050-b7ac-98570e5662a7" />
