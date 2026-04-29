# 🌐 (주) 인들이앤에이치 기업 소개 웹사이트

<div align='center'>

| [🗒️ 팀 노션](https://induel-dev.notion.site/Induel-E-H-2d085bfc828280f0bc3fedd91b91bc91?pvs=74) | [🎨 디자인 툴](https://www.figma.com/design/hLUzLlFZkt1a9Om6FgZNK7/Induel-E-H-FE?node-id=0-1&p=f) |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| [**📊 프로젝트 보드**](https://github.com/orgs/Induel-E-H/projects/1)                           | [**📕 프로젝트 README**](https://github.com/Induel-E-H/web-FE)                                    |

</div>

<div align="center">
<a href="https://induel.co.kr" style="
display:inline-flex;
align-items:center;
justify-content:center;
gap:6px;
padding:12px 20px;
font-size:clamp(13px, 1.2vw, 15px);
font-weight:600;
color:#ffffff;
background:linear-gradient(135deg, #3b2a20, #1f140f);
border-radius:10px;
text-decoration:none;
white-space:nowrap;
max-width:90%;
box-sizing:border-box;
transition:all 0.2s ease;
">
<span>배포 사이트 가기</span>
<span>🚀</span>
</a>
</div>

## 기능 구현

### Header

웹 사이트의 네비게이션 역할을 합니다.
디바이스별 UI 전략을 분리하여 반응형 대응을 최적화했으며, 모바일에서는 햄버거 메뉴를 통해 네비게이션 아이템을 표현했습니다.

스크롤 방향에 따라 Header를 동적으로 노출/숨김 처리하여, 콘텐츠 집중도를 유지하면서도 탐색 접근성을 확보했습니다.

<img width="2539" height="75" alt="image" src="https://github.com/user-attachments/assets/8f7103f2-8f61-4264-a338-95a49981486a" />

### Hero

Three.js 기반 3D 배경을 구현하여 브랜드 키워드인 **\'유연함\'을 시각화**했습니다.
정적 콘텐츠가 아닌, **첫 인상 자체를 경험으로 설계**했습니다.

디바이스 성능을 고려하여 프레임, 해상도, Geometry 수를 제어해 렌더링 비용을 최적화했습니다.

<img width="2539" height="1270" alt="image" src="https://github.com/user-attachments/assets/ddbe2b20-baa9-47ed-86f8-d98ebac9e975" />

### Vision

AI 기반 이미지 생성과 키워드 구조화를 통해  
기업의 방향성을 **추상 -> 구체**로 변환했습니다.

사전 제공 자료가 없는 상황에서 기업 분석을 기반으로 콘텐츠를 직접 설계했으며,
스크롤 기반 Fade In 인터랙션을 적용해 정보 전달 흐름과 사용자 경험을 개선했습니다.

<img width="1278" height="1040" alt="image" src="https://github.com/user-attachments/assets/9106cf26-d5b3-4658-8990-caac0905421a" />

### History

클라이언트의 요구사항은 “책처럼 보여달라”였습니다.  
결과는 단순 UI가 아닌 **실제 기업 브로슈어 디자인을 모사한 인터랙션 시스템**으로 구현했습니다.

페이지 구조, 상태 관리, 애니메이션 흐름까지  
모두 **물리적 경험을 디지털로 치환**하는 데 집중했습니다.

Flip, Rapid Flip, 네비게이션 기능을 포함합니다.
애니메이션 동기화를 위해 flushSync를 사용했습니다.

<img width="2241" height="1109" alt="image" src="https://github.com/user-attachments/assets/b3885726-5d0f-4ea5-9d7d-f56a7d25b9ad" />

### Award

Grid 기반 레이아웃 + 반응형 페이지네이션을 적용하여  
디바이스 제약 환경에서도 **정보 밀도를 유지**했습니다.

기존 특허증 디자인과의 이질감을 해소하기 위해 카드 UI로 재구성하고,
Hover 인터랙션을 통해 가독성과 탐색성을 개선했습니다.

<img width="2243" height="1113" alt="image" src="https://github.com/user-attachments/assets/20d7069d-7b4c-49e1-afce-d588671997d7" />

### Patent

특허증 데이터 나열이 아닌  
**UI 일관성을 유지하는 방향으로 재디자인**을 수행했습니다.

카드 UI 구조와 Hover 인터랙션을 적용해 정보 전달력과 시각적 통일성을 동시에 확보했습니다.

<img width="2243" height="1111" alt="image" src="https://github.com/user-attachments/assets/ba844a7c-27b2-4dbd-af2a-efc1256729e3" />

### Location

Naver Map API + Open Street Map Fallback 구조로  
외부 API 장애 상황까지 고려한 **이중화 설계**를 적용했습니다.

Map Marker와 Info Window를 통해 위치 정보를 명확히 제공하며, API 장애 시에 Open Street API로 전환하여 서비스가 유지되도록 안정성을 확보했습니다.

<img width="2540" height="1078" alt="image" src="https://github.com/user-attachments/assets/850863ad-8cd7-463d-9770-e2502be46df0" />

### Footer

브랜드 컬러를 기반으로 한 **정보 신뢰 영역**을 구현했습니다.

전화번호 및 팩스에 링크를 적용해 모바일 환경에서 즉시 액션이 가능하도록 접근성을 개선했습니다.

<img width="2244" height="304" alt="image" src="https://github.com/user-attachments/assets/fd4350d4-c62f-48ad-9f63-902e3d749521" />

### Privacy Policy

Google Analytics 적용을 위한 법적 요구사항을 충족하며  
**실서비스 기준 컴플라이언스 대응**을 반영했습니다.

<img width="2243" height="1111" alt="image" src="https://github.com/user-attachments/assets/c35f20bf-d47c-4ad7-91f9-336178cb89ad" />


## 🫂 TEAM

| Frontend                   | Frontend ⭐ Lead         |
| -------------------------- | ------------------------ |
| ![박경민][gyeongmin]       | ![조민석][minseok]       |
| [박경민][gyeongmin-github] | [조민석][minseok-github] |

### Domain Owner

- 박경민
  - **QA**
  - Vision
  - Patent
  - Footer
- 조민석
  - **Infra**
  - Header
  - Hero
  - History
  - Award
  - Map
  - Privacy Policy

[gyeongmin]: https://avatars.githubusercontent.com/u/115498500?v=4&size=128
[minseok]: https://avatars.githubusercontent.com/u/99482796?v=4&size=128
[gyeongmin-github]: https://github.com/imyourmxxn
[minseok-github]: https://github.com/Jo-Minseok
