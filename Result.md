# 📈 결과

## Hero 배경 최적화

Hero 배경은 클라이언트 요구사항인 "동적인 물결 형태의 배경"을 위해 Three.js로 모델링했습니다.
이후 렌더링 최적화를 거쳐, 최종적으로는 완성된 3D 씬을 **무한 루프 영상으로 사전 렌더링**하는 방식으로 전환했습니다.

### 1단계: Three.js 실시간 렌더링 최적화

Three.js 특성상 렌더링 비용이 높고 번들 사이즈가 크기 때문에 디바이스 성능에 따른 최적화 전략을 적용했습니다.

모바일 환경에서는 GPU 및 CPU 성능이 제한적이기 때문에 다음과 같은 방식으로 렌더링 부하를 제어했습니다.

- 데스크탑 해상도의 디바이스에서는 60FPS, 모바일 해상도에서의 디바이스에서는 30FPS로 제한을 둬서 렌더링 부하 감소
- anti-aliasing 비율을 축소하여 GPU 연산 비용 최소화

초기 렌더링 지연으로 인해 배경이 비어 보이는 UX 문제를 해결하기 위해

- Three.js 렌더링 결과를 기반으로 정적 배경 이미지(프리렌더링 결과)를 별도로 제공
- 초기에는 해당 이미지를 fallback으로 표시
- Three.js 코드를 lazy loading하여 자연스럽게 대체
- WebGL2 미지원 환경에서는 배경 이미지 fallback으로 전환

Wave Tube 렌더링 로직에서는 디바이스 성능에 따라 Geometry 복잡도와 GPU 부하를 제어했습니다.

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
- Group 단위 Transform 적용
  - 개별 Mesh가 아닌 Group 레벨에서 회전 처리
  - transform 연산 최소화 및 scene graph 비용 절감

### 2단계: 무한 루프 영상으로 전환

실시간 렌더링을 최적화한 뒤에도 모바일에서는 Three.js 청크를 받고 셰이더를 컴파일하는 동안 배경이 비어 보이는 문제가 남았습니다.
배경은 사용자 입력에 반응하지 않는 반복 연출이므로, 매번 기기에서 계산할 필요가 없다고 판단했습니다.

- 완성된 Three.js 씬을 **60fps 21초 무한 루프 영상**으로 사전 렌더링
- VP9 WebM과 H.264 MP4 두 포맷을 만들어 WebM 미지원 환경에서도 재생
- PC·모바일 해상도를 분리하고 `<source media>`로 기기에 맞는 영상만 받도록 처리
- 영상의 첫 프레임을 poster 이미지로 만들어 CSS 배경으로 표시해, 영상 로드 전에도 빈 화면이 보이지 않도록 처리
- Three.js 의존성과 `vendor-three` 청크, WebGL 렌더링 코드를 모두 제거

| 파일          | PC    | 모바일 |
| ------------- | ----- | ------ |
| WebM (VP9)    | 272KB | 252KB  |
| MP4 (H.264)   | 596KB | 660KB  |
| poster (WebP) | 12KB  | 8KB    |

같은 연출을 유지하면서 런타임 3D 렌더링이 사라져 초기 로딩과 기기 부담이 줄었고, WebGL 지원 여부에 따른 분기도 필요 없어졌습니다.

<img width="371" height="675" alt="image" src="https://github.com/user-attachments/assets/e1ead9c5-07f1-433f-b939-ad8819166eca" />

## Image Optimization

이미지 최적화는 네트워크 비용과 렌더링 성능에 직접적인 영향을 주는 영역이기에 파일 압축과 확장자 변경에 집중했습니다.

- 원본 이미지: 약 1,650장 / 총 45.6GB
- 최적화 결과: 598장 / 총 78.4MB (약 99.83% 감소)

적용 전략

- WebP 포맷으로 일괄 변환
- 불필요한 이미지(흐림, 잘림, 저화질, 중복 등) 제거
- 용도 기반 용량 정책 적용
  - 썸네일: 100KB 이하
  - 디테일 이미지: 200KB 이하

클라이언트로 전달 받은 이미지 중 화질 저하 및 초점이 안 맞는 이미지를 직접 검수하여 제거하여 클라이언트의 만족도를 향상시켰습니다.

이미지 용량이 과도하여 History 위젯의 책 컴포넌트에서 Flip 애니메이션 수행 시 렌더링 지연이 발생했고, 이로 인해 오류처럼 보이는 블로킹 현상이 나타났습니다. 이미지 용량을 최적화한 결과, rapid flip 상황에서도 지연 없이 자연스럽고 부드러운 애니메이션이 동작하도록 개선되었습니다.

<img width="896" height="610" alt="network" src="https://github.com/user-attachments/assets/2462cba6-f88f-406c-af4a-c4f2330d3551" />

## Loading Optimization

- 첫 화면(Hero·Vision) 아래 위젯은 지연 로딩하고, Vision 끝에 닿으면 미리 받아 스크롤 시 빈 화면 방지
- React 관련 라이브러리를 별도 청크(`vendor-react`)로 분리해 캐시 효율 향상
- 해시가 붙은 정적 자산은 1년 불변 캐시, HTML은 매번 재검증 (Netlify `_headers`)
- Pretendard 서브셋·북엔드바탕 폰트를 CDN 대신 로컬로 제공하고 `font-display: swap` 적용
- 책의 멀리 있는 장은 빈 종이로 두고, 넘길 차례가 된 장과 팝업 이미지만 미리 받아 표시 지연 최소화
- Naver Maps SDK는 지도 섹션이 렌더링될 때 동적으로 불러와 초기 로딩 부담 감소

## Responsive

- PC(1025px~) · 태블릿(768~1024px) · 모바일(~767px) 3단계 브레이크포인트를 CSS와 JS(`useBreakpoint`)에서 같은 기준으로 사용
- 글자 크기·여백·레이아웃 간격을 `clamp()` 기반 유동 토큰으로 정의해 브레이크포인트 사이에서도 자연스럽게 변화
- 기기별로 레이아웃 자체를 다르게 구성
  - History: PC는 펼침면 전체, 태블릿·모바일은 한 쪽씩 넘기는 보기, 목차·주요 성과 구간도 기기별로 다르게 나눔
  - Header: PC 상단 메뉴 / 모바일 햄버거 메뉴
  - Award: 총 건수를 PC·태블릿은 필터 줄 오른쪽, 모바일은 제목 오른쪽에 배치
- 책 내부는 Container Query 단위(`cqmin`)로 크기를 잡아 화면이 아닌 책 크기에 비례해 글자·여백이 조정됨
- 휴대폰 가로 모드처럼 높이가 낮은 화면을 별도로 처리 (Hero 겹침 방지, 이미지 팝업을 화면 높이에 맞춤)
- 모바일 브라우저 주소창 변화에도 높이가 흔들리지 않도록 `svh`·`dvh` 단위 사용
- 이미지는 `sizes`로 기기별 크기를 지정하고, Hero 영상은 PC·모바일 해상도를 분리해 제공
- 지도 마커 크기를 CSS와 같은 계산식으로 맞춰 화면 폭에 따라 함께 조정

## Compatibility

브라우저 호환성을 위해 최소 지원 기준 + 기능별 fallback 전략으로 분리하여 안정성을 확보했습니다.

### Chrome 버전 기준 분기

User Agent의 Chrome 버전을 기준으로 앱 진입 시점(`main.tsx`)에 지원 수준을 판단합니다.
Edge, Opera, Samsung Internet처럼 Chromium 기반이지만 별도 버전 체계를 쓰는 브라우저와 Safari, Firefox는 버전 검사 대상에서 제외하고 정상 동작으로 처리합니다.

| Chrome 버전 | 처리                                                         |
| ----------- | ------------------------------------------------------------ |
| 90 이상     | 정상 동작                                                    |
| 80 ~ 89     | Framer Motion 애니메이션 축소 (`reducedMotion='always'`)     |
| 79 이하     | 지원 버전과 Chrome 최신 버전 다운로드를 안내하는 전용 페이지 |

지원 수준별 접속 비율은 Google Analytics 이벤트(`browser_limited`, `browser_unsupported`)로 측정합니다.

### CSS 호환성

- Lightning CSS가 `browserslist(>= 0.25%)` 기준으로 최신 문법을 트랜스파일하고 Vendor Prefix를 자동으로 추가

### 미디어 호환성

- Hero 배경은 WebM 미지원 환경에서 MP4로 재생하고, 영상 로드 전에는 poster 이미지로 대체

<img width="896" height="584" alt="image" src="https://github.com/user-attachments/assets/bd2baedb-afa3-4acf-b9db-a425c595fdf0" />

## LightHouse

Google Lighthouse 기준으로 전반적인 품질 최적화를 진행했습니다.

> [!NOTE]
> 아래 점수는 Hero 배경이 Three.js였던 시점의 측정값입니다. 영상 전환 이후 점수는 배포 후 실제 사이트에서 다시 측정해 갱신할 예정입니다.

- Desktop
  |Performance|Accessibility|Best Practice|SEO|
  |---|---|---|---|
  |🟢 100|🟢 100|🟠 77|🟢 100|

- Mobile
  |Performance|Accessibility|Best Practice|SEO|
  |---|---|---|---|
  |🟢 95|🟢 100|🟠 73|🟢 100|

- Performance  
   lazy loading, 렌더링 최적화, fallback 이미지를 통해 높은 점수를 확보했습니다.
- Accessibility  
   aria 속성 및 semantic 구조 개선으로 스크린 리더에 대응을 하고 색상 대비에 맞춰 컴포넌트 요소 색상 변경을 통해 높은 점수를 확보했습니다.
- Best Practice  
   Naver 지도 SDK 의존성 문제를 제외한 모든 항목을 해결했습니다.  
  지도 SDK에서 발생하는 Third-party cookie 이슈는 구조적으로 해결 불가하다고 판단했습니다.
- SEO  
  heading hierarchy 정규화
  Open Graph 및 메타 태그 최적화를 진행하여 SEO 점수를 확보했습니다.

<img width="747" height="919" alt="image" src="https://github.com/user-attachments/assets/e252b482-23f9-40d6-8420-db682e8f7b46" />

## SEO

- 빌드 시 `vite-plugin-sitemap`으로 sitemap 자동 생성, `robots.txt`로 크롤링 허용
- Open Graph·Twitter 카드 메타 태그와 공유 이미지(1200×630) 적용
- Google Search Console·Naver Search Advisor 사이트 등록

## Accessibility

단순 Lighthouse 점수 확보가 아닌, 실제 사용자 환경(스크린 리더, 키보드 네비게이션)을 기준으로 접근성을 개선했습니다.

적용 항목은 다음과 같습니다.

- aria 속성 체계 적용 - aria-label, aria-current, aria-live, aria-atomic, aria-controls, aria-expanded, aria-hidden
- 키보드 접근성 강화
  - tabIndex 기반 포커스 이동 설계
  - focus outline 명확화로 현재 위치 시각적 표시
  - 팝업이 열리면 포커스를 팝업 안에 가두고, 닫으면 이전 위치로 복귀
- 스크린 리더 보조 텍스트 처리
  - sr-only 클래스 활용
  - 예: `1/8` -> "현재 페이지 1, 전체 페이지 8"로 해석 가능하도록 개선
- 본문 바로가기(skip link) 제공
- `prefers-reduced-motion` 설정 시 Hero·카드 애니메이션 축소

<img width="1105" height="219" alt="image" src="https://github.com/user-attachments/assets/2eedc7bb-04ec-4f6f-b53d-3c4eaffd1910" />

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

사용자 행동 데이터 기반 개선을 위해 Google Analytics와 Google Search Console, Naver Search Advisor를 도입했습니다.

유입 경로, 사용자 행동 패턴, 페이지별 이탈률 및 유지율 측정을 통해 데이터 기반의 웹 페이지 개선을 실시할 수 있는 환경을 구축했습니다.

- `react-ga4` 도입
- GA 초기화 및 이벤트 전송 책임을 라이브러리로 위임
- SPA 라우팅 대응 구조 구축 (경로가 바뀔 때마다 pageview 전송)
- 브라우저 버전 미달로 인한 웹 페이지 접근 불가 비율 측정
- 이벤트를 통한 웹 페이지 사용자 행동 패턴 분석

  | 이벤트명                     | 설명                          |
  | ---------------------------- | ----------------------------- |
  | nav_logo_click               | 로고 클릭                     |
  | nav_menu_click               | 네비게이션 메뉴 이동          |
  | award_year_filter            | 연도 필터                     |
  | award_card_open              | 어워드 상세                   |
  | patent_card_open             | 특허 상세                     |
  | history_cover_open           | 히스토리 표지 열기            |
  | history_page_turn            | 페이지 전환                   |
  | history_category_change      | 카테고리 변경                 |
  | history_artwork_gallery_open | 작품 갤러리                   |
  | map_load_success             | 지도 로드 성공                |
  | map_load_failure             | 지도 로드 실패                |
  | privacy_policy_click         | 개인정보처리방침 이동         |
  | browser_limited              | 애니메이션 축소 대상 브라우저 |
  | browser_unsupported          | 지원하지 않는 브라우저        |

<img width="896" height="396" alt="analytics" src="https://github.com/user-attachments/assets/60e7a5f9-c3d9-4e43-9c2e-68f3d2c3fa1f" />
<img width="896" height="387" alt="search" src="https://github.com/user-attachments/assets/ead35a25-a77a-4109-8a74-1784a28cfda7" />

## 지도 안정성

Naver 지도 API에 문제가 생기면 사용자 경험이 떨어질 것을 대비해, 다음 경우에 Open Street Map으로 전환하여 지도 기능의 가용성을 확보했습니다.

- Naver Maps API 키가 없는 경우
- SDK 스크립트 로드에 실패한 경우
- SDK 인증에 실패한 경우 (`navermap_authFailure` 콜백)
- 지도 초기화 중 오류가 발생한 경우

<br/>

- Open Street Map
<img width="896" height="571" alt="open street map" src="https://github.com/user-attachments/assets/3a5c8b25-b14f-4b8a-824e-14f4bb8ebc11" />

- Naver Maps
<img width="896" height="569" alt="naver map" src="https://github.com/user-attachments/assets/1bf8c8a5-58b6-47d5-915d-2fdd4554b272" />

## 유지보수성 개선

기능 구현이 마무리된 뒤, 이후 수정 비용을 줄이기 위해 코드 전반을 정리했습니다.

- 색상·모서리·전환 시간·z-index를 CSS 디자인 토큰으로 정리해 디자인 값을 한 곳에서 관리
  - 기존 토큰과 값이 같은 하드코딩만 교체해 화면 변화 없이 진행
  - 인라인 스타일을 CSS로 옮겨 스타일 위치를 일원화
- 여러 곳에 반복되던 클래스명 조합 코드를 공용 `cx` 유틸로 통합
- 사업 분야, 설립 연도 등 중복된 회사 정보를 공용 상수로 통합
- 지도 SDK 로드 관련 상수와 함수를 컴포넌트에서 분리해 단독으로 테스트 가능하게 구성
- 코드를 그대로 반복하는 주석은 지우고, 외부 엔진 동작처럼 이유가 필요한 주석만 유지

## 테스트 커버리지 향상

테스트 커버리지를 최대한 커버할 수 있도록 하여 리팩토링 시 비용을 절감했습니다.
커버리지 리포트에서 실행되지 않은 경로 중 깨지면 사용자에게 바로 보이는 동작(팝업 터치 스크롤, 책 연속 넘김, 목차 이동, GA 이벤트, 라우팅 등)을 골라 테스트를 보강했습니다.

- Statements (% Stmts): 🟢 98.68%  
  실행된 코드 줄 비율
  - 기준: 실행 가능한 모든 코드 라인
  - 의미: 코드가 실제로 한 번이라도 실행됐는가
- Branch (% Branch): 🟢 97.36%  
  분기(조건)의 모든 경우에 대한 테스트
  - 기준: 조건문의 모든 경로
  - 핵심: true / false 각각 실행됐는가
- Functions (% Funcs): 🟢 99.15%  
  정의된 함수가 호출됐는지
  - 기준: 함수 단위
  - 핵심: 함수가 테스트에서 한 번이라도 실행됐는가
- Lines (% Lines): 🟢 99.20%  
  실제로 실행된 라인 기준 커버리지
  - 기준: Statements와 유사하지만 "라인 기준"
  - 주의: statement가 한 줄에 있을 경우 Lines가 더 낮거나 높을 수 있음

<img width="841" height="251" alt="image" src="https://github.com/user-attachments/assets/b8dc921d-4aa0-4e1e-94ed-24614f9e67c9" />
