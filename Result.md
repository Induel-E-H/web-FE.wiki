# 📈 결과

## Device Optimization

Three.js 특성상 렌더링 비용이 높고 번들 사이즈가 크기 때문에 디바이스 성능에 따른 최적화 전략을 적용했습니다.

모바일 환경에서는 GPU 및 CPU 성능이 제한적이기 때문에 다음과 같은 방식으로 렌더링 부하를 제어했습니다.

- 데스크탑 해상도의 디바이스에서는 60FPS, 모바일 해상도에서의 디바이스에서는 30FPS로 제한을 둬서 렌더링 부하 감소
- anti-aliasing 비율을 축소하여 GPU 연산 비용 최소화

초기 렌더링 지연으로 인해 배경이 비어 보이는 UX 문제를 해결하기 위해

- Three.js 렌더링 결과를 기반으로 정적 배경 이미지(프리렌더링 결과)를 별도로 제공
- 초기에는 해당 이미지를 fallback으로 표시
- Three.js 코드를 lazy loading하여 자연스럽게 대체
- WebGL2 미지원 배경 이미지 fallback으로 전환

이를 통해 저사양 환경에서도 UX 단절 없이 점진적 렌더링을 구현했습니다.

### Geometry 및 렌더링 레벨 최적화

Wave Tube 렌더링 로직에서 디바이스 성능에 따라 Geometry 복잡도와 GPU 부하를 제어했습니다.

- Geometry Complexity 축소 (모바일 대응)
  - Tube 개수: 30 → 20
  - Radial Segments: 12 → 8
  - Height Segments: 80 → 60
  - vertex 수 감소로 GPU 연산 비용 절감
- Material 공유를 통한 Draw Call 최소화
  - 모든 Tube Mesh가 하나의 MeshStandardMaterial을 공유
  - GPU State 변경 감소 및 렌더링 효율 향상
- BufferAttribute 기반 데이터 캐싱
  - 초기 vertex 좌표(Y, Z)를 Float32Array로 캐싱
  - 애니메이션 시 반복적인 getter 호출 제거
  - CPU 연산 비용 및 GC 부담 감소
- 저수준 데이터 접근 최적화
  - BufferAttribute를 직접 참조하여 불필요한 abstraction 제거
  - 메모리 접근 및 연산 성능 개선
- Group 단위 Transform 적용
  - 개별 Mesh가 아닌 Group 레벨에서 회전 처리
  - transform 연산 최소화 및 scene graph 비용 절감

<img width="373" height="680" alt="image" src="https://github.com/user-attachments/assets/80492481-775c-4630-8d18-3ca1ee2f7344" />

## Image Optimization

이미지 최적화는 네트워크 비용과 렌더링 성능에 직접적인 영향을 주는 영역이기에 파일 압축과 확장자 변경에집중했습니다.

- 원본 이미지: 약 1,650장 / 총 45.6GB
- 최적화 결괴: 총 78MB (약 99.83% 감소)

적용 전략

- Webp 포맷으로 일괄 변환
- 불필요한 이미지(흔들림, 중복 등) 제거
- 용도 기반 용량 정책 적용
  - 썸네일: 100KB 이하
  - 디테일 이미지: 200KB 이하

클라이언트로 전달 받은 이미지 중 화질 저하 및 초점이 안 맞는 이미지를 직접 검수하여 제거하여 클라이언트의 만족도를 향상시켰습니다.

이미지 용량이 과도하여 History 위젯의 책 컴포넌트에서 Flip 애니메이션 수행 시 렌더링 지연이 발생했고, 이로 인해 오류처럼 보이는 블로킹 현상이 나타났습니다. 이미지 용량을 최적화한 결과, rapid flip 상황에서도 지연 없이 자연스럽고 부드러운 애니메이션이 동작하도록 개선되었습니다.

<img width="896" height="610" alt="network" src="https://github.com/user-attachments/assets/2462cba6-f88f-406c-af4a-c4f2330d3551" />

## Compatibility

브라우저 호환성을 위해 최소 지원 기준 + 기능별 fallback 전략으로 분리하여 안정성을 확보했습니다.

### 지원 브라우저 스펙

- Chrome 90+
- Safari 15+
- Firefox 90+
- Edge 90+
  위 기준 미만 브라우저는 기능 제공 대상에서 제외하고 `/unsupported-browser`로 라우팅 처리합니다.

### WebGL 및 그래픽 호환성

- WebGL 컨텍스트 생성 실패 시 createRenderer 단계에서 null 반환
- Three.js Hero Background는 CSS fallback 배경으로 대체 렌더링
- WebGL2 미지원 환경에서는 프리렌더 이미지 기반 정적 배경으로 전환

### 애니메이션 호환성

- Framer Motion 및 고성능 애니메이션은 Chrome 90+ 기준으로 동작 보장

<img width="896" height="584" alt="image" src="https://github.com/user-attachments/assets/bd2baedb-afa3-4acf-b9db-a425c595fdf0" />

## LightHouse

Google Lighthouse 기준으로 전반적인 품질 최적화를 진행했습니다.

- Desktop
  |Performance|Accessibility|Best Practice|SEO|
  |---|---|---|---|
  |🟢 99|🟢 100|🟠 77|🟢 100|

- Mobile
  |Performance|Accessibility|Best Practice|SEO|
  |---|---|---|---|
  |🟢 90|🟢 100|🟠 73|🟢 100|

- Performance  
   Three.js 사용 환경에서도 lazy loading 및 렌더링 최적화, fallback 이미지를 통해 높은 점수를 확보했습니다.
- Accessibility  
   aria 속성 및 semantic 구조 개선으로 스크린 리더에 대응을 하고 색상 대비에 맞춰 컴포넌트 요소 색상 변경을 통해 높은 점수를 확보했습니다.
- Best Practice  
   Naver 지도 SDK 의존성 문제를 제외한 모든 항목을 해결했습니다.  
  지도 SDK에서 발생하는 Third-party cookie 이슈는 구조적으로 해결 불가하다고 판단했습니다.
- SEO  
  heading hierarchy 정규화
  Open Graph 및 메타 태그 최적화를 진행하여 SEO 점수를 확보했습니다.

<img width="747" height="919" alt="image" src="https://github.com/user-attachments/assets/e252b482-23f9-40d6-8420-db682e8f7b46" />

## Accessibility

단순 Lighthouse 점수 확보가 아닌, 실제 사용자 환경(스크린 리더, 키보드 네비게이션)을 기준으로 접근성을 개선했습니다.

적용 항목은 다음과 같습니다.

- aria 속성 체계 적용 - aria-label, aria-current, aria-live, aria-atomic, aria-controls, aria-expanded, aria-hidden
- 키보드 접근성 강화
  - tabIndex 기반 포커스 이동 설계
  - focus outline 명확화로 현재 위치 시각적 표시
- 스크린 리더 보조 텍스트 처리
  - sr-only 클래스 활용
  - 예: `1/8` -> "현재 페이지 1, 전체 페이지 8"로 해석 가능하도록 개선

<img width="449" height="613" alt="image" src="https://github.com/user-attachments/assets/efb00e7c-a053-4797-85d3-4219e6636318" />

## Storybook

컴포넌트 단위 문서화 및 테스트 환경 구축을 위해 Storybook 라이브러리를 도입하여 문서화를 진행했습니다.

기존에는 개발 서버 실행 후 Chrome의 DevTools에서 수동으로 확인을 하고 상태 재현 비용이 높은 문제가 있었습니다.

개선 사항:

- props 기반 동적 UI 시뮬레이션 가능
- 컴포넌트 상태별 시각적 검증 지원
- 다양한 해상도 환경을 UI에서 즉시 전환 가능

컴포넌트 단위 테스트 및 검증 속도를 향상할 수 있었습니다.

<img width="896" height="448" alt="storybook" src="https://github.com/user-attachments/assets/3e72ebb3-0437-4389-a72d-309764ff51fd" />

## Observability

사용자 행동 데이터 기반 개선을 위해 Google Analytics와 Google Search Console을 도입했습니다.

유입 경로, 사용자 행동 패턴, 페이지별 이탈률 및 유지율 측정을 통해 데이터 기반의 웹 페이지 개선을 실시할 수 있는 환경을 구축했습니다.

- `react-ga4` 도입
- GA 초기화 및 이벤트 전송 책임을 라이브러리로 위임
- SPA 라우팅 대응 구조 구축
- 브라우저 버전 미달로 인한 웹 페이지 접근 불가 비율 측정
- 이벤트를 통한 웹 페이지 사용자 행동 패턴 분석

  | 이벤트명                     | 설명                  |
  | ---------------------------- | --------------------- |
  | nav_logo_click               | 로고 클릭             |
  | nav_menu_click               | 네비게이션 메뉴 이동  |
  | award_year_filter            | 연도 필터             |
  | award_card_open              | 어워드 상세           |
  | patent_card_open             | 특허 상세             |
  | history_cover_open           | 히스토리 표지 클릭    |
  | history_page_turn            | 페이지 전환           |
  | history_category_change      | 카테고리 변경         |
  | history_artwork_gallery_open | 작품 갤러리           |
  | map_load_success             | 지도 로드 성공        |
  | map_load_failure             | 지도 로드 실패        |
  | privacy_policy_click         | 개인정보처리방침 이동 |

<img width="896" height="396" alt="analytics" src="https://github.com/user-attachments/assets/60e7a5f9-c3d9-4e43-9c2e-68f3d2c3fa1f" />
<img width="896" height="387" alt="search" src="https://github.com/user-attachments/assets/ead35a25-a77a-4109-8a74-1784a28cfda7" />

## 지도 안정성

Naver 지도 API가 오류가 발생할 경우 사용자들의 경험이 낮아질 것을 대비하여 Naver 지도 API에서 오류 발생시 Open Street API로 fallback 되도록 구현하여 지도 기능의 가용성을 확보했습니다.

<img width="896" height="571" alt="open street map" src="https://github.com/user-attachments/assets/3a5c8b25-b14f-4b8a-824e-14f4bb8ebc11" />
<img width="896" height="569" alt="naver map" src="https://github.com/user-attachments/assets/1bf8c8a5-58b6-47d5-915d-2fdd4554b272" />

## 테스트 커버리지 향상

테스트 커버리지를 최대한 커버할 수 있도록 하여 리팩토링 시 비용을 절감했습니다.

- Statements (% Stmts): 🟢 99.52%  
  실행된 코드 줄 비율
  - 기준: 실행 가능한 모든 코드 라인
  - 의미: 코드가 실제로 한 번이라도 실행됐는가
- Branch (% Branch): 🟢 98.93%  
  분기(조건)의 모든 경우에 대한 테스트
  - 기준: 조건문의 모든 경로
  - 핵심: true / false 각각 실행됐는가
- Functions (% Funcs): 🟢 98.64%  
  정의된 함수가 호출됐는지
  - 기준: 함수 단위
  - 핵심: 함수가 테스트에서 한 번이라도 실행됐는가
- Lines (% Lines): 🟢 99.61%  
  실제로 실행된 라인 기준 커버리지
  - 기준: Statements와 유사하지만 "라인 기준"
  - 주의: statement가 한 줄에 있을 경우 Lines가 더 낮거나 높을 수 있음

<img width="841" height="251" alt="image" src="https://github.com/user-attachments/assets/b8dc921d-4aa0-4e1e-94ed-24614f9e67c9" />
