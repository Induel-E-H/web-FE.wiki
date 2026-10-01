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
Hero 위에서는 투명 배경으로 전환하고, 다른 페이지에서 메뉴를 누르면 홈으로 돌아간 뒤 해당 섹션으로 이동합니다.

<img width="896" height="26" alt="583584622-8f7103f2-8f61-4264-a338-95a49981486a" src="https://github.com/user-attachments/assets/65955cb1-9d44-4eb4-b5a6-03e878419556" />

### Hero

Three.js로 물결 형태의 3D 배경을 모델링하여 브랜드 키워드인 **'유연함'을 시각화**했습니다.
정적 콘텐츠가 아닌, **첫 인상 자체를 경험으로 설계**했습니다.

처음에는 디바이스 성능에 따라 프레임, 해상도, Geometry 수를 제어해 렌더링 비용을 줄였지만,
모바일에서 Three.js 청크 로드와 셰이더 컴파일 동안 배경이 비어 보이는 문제가 남았습니다.
그래서 완성된 3D 씬을 **60fps 21초 무한 루프 영상으로 사전 렌더링**하고 Three.js 의존성을 제거했습니다.

- VP9 WebM + H.264 MP4 두 포맷, PC·모바일 해상도 분리 (`<source media>`)
- 영상 로드 전에는 첫 프레임 poster를 CSS 배경으로 표시해 빈 화면 제거
- 런타임 3D 렌더링 없이 같은 연출을 유지하면서 초기 로딩과 기기 부담 감소

자세한 과정은 [📈 결과 - Hero 배경 최적화](https://github.com/Induel-E-H/web-FE/wiki/Result#hero-배경-최적화)에서 확인할 수 있습니다.

<img width="896" height="448" alt="583584893-ddbe2b20-baa9-47ed-86f8-d98ebac9e975" src="https://github.com/user-attachments/assets/8291be31-141a-4032-84ad-063f1bc2651d" />

### Vision

AI 기반 이미지 생성과 키워드 구조화를 통해  
기업의 방향성을 **추상 -> 구체**로 변환했습니다.

사전 제공 자료가 없는 상황에서 기업 분석을 기반으로 콘텐츠를 직접 설계했으며,
스크롤 기반 Fade In 인터랙션을 적용해 정보 전달 흐름과 사용자 경험을 개선했습니다.

<img width="896" height="729" alt="583585259-9106cf26-d5b3-4658-8990-caac0905421a" src="https://github.com/user-attachments/assets/f1eefe8e-a7f6-4cf4-9235-a5268f7e29b6" />

### History

클라이언트의 요구사항은 “책처럼 보여달라”였습니다.  
결과는 단순 UI가 아닌 **실제 기업 브로슈어 디자인을 모사한 인터랙션 시스템**으로 구현했습니다.

페이지 구조, 상태 관리, 애니메이션 흐름까지  
모두 **물리적 경험을 디지털로 치환**하는 데 집중했습니다.

- 하드커버 표지, 펼친 위치에 따라 변하는 종이 두께, 책등 굴곡 음영
- PC는 펼침면 전체, 태블릿·모바일은 한 쪽씩 넘기는 보기
- 꾹 누르면 연속 넘김(Rapid Flip), 스와이프 넘김, 목차·카테고리에서 원하는 장으로 바로 이동
- 먼 장으로 이동할 때는 처음과 끝 몇 장만 넘기고 가운데는 건너뛰어 연출과 속도를 함께 확보
- 멀리 있는 장은 빈 종이로 두어 이미지를 한꺼번에 받지 않도록 지연 렌더링
- 책 넘김 엔진(`@gullabs/react-flipbook`)의 모서리 접힘 버그는 `patch-package`로 직접 패치

<img width="896" height="443" alt="583585536-b3885726-5d0f-4ea5-9d7d-f56a7d25b9ad" src="https://github.com/user-attachments/assets/f74c47a1-60ed-49c9-bcf2-f07fd847e6b2" />

### Award

Grid 기반 레이아웃과 연도별 필터를 적용하여  
디바이스 제약 환경에서도 **정보 밀도를 유지**했습니다.

기존 특허증 디자인과의 이질감을 해소하기 위해 카드 UI로 재구성하고,
Hover 인터랙션을 통해 가독성과 탐색성을 개선했습니다.

- 연도 필터는 가로 스크롤로 제공하고, 더 볼 연도가 남아 있을 때만 끝을 흐리게 표시
- 총 수상 건수를 PC·태블릿은 필터 줄 오른쪽, 모바일은 제목 오른쪽에 표시
- 수상 이미지 팝업은 이미지 비율에 맞춰 크기를 계산해 PC·모바일·가로 모드에서 여백 최소화

<img width="896" height="445" alt="583585635-20d7069d-7b4c-49e1-afce-d588671997d7" src="https://github.com/user-attachments/assets/b2ee4c6b-494a-4e78-b522-06e170f94606" />

### Patent

특허증 데이터 나열이 아닌  
**UI 일관성을 유지하는 방향으로 재디자인**을 수행했습니다.

카드 UI 구조와 Hover 인터랙션을 적용해 정보 전달력과 시각적 통일성을 동시에 확보했습니다.

- 유효 특허는 카드로 보여주고, 누르면 특허증 원본 이미지를 팝업으로 표시
- 만료 특허는 번호·명칭·등록번호 목록으로 정리
- 특허 영역이 화면에 들어오면 특허증 이미지를 미리 받아 팝업을 바로 열 수 있도록 처리

<img width="896" height="444" alt="583585753-ba844a7c-27b2-4dbd-af2a-efc1256729e3" src="https://github.com/user-attachments/assets/dbadcf98-0aa5-415d-81b3-4b2aaa06412b" />

### Location

Naver Map API + Open Street Map Fallback 구조로  
외부 API 장애 상황까지 고려한 **이중화 설계**를 적용했습니다.

Map Marker와 Info Window를 통해 위치 정보를 명확히 제공하며, API 장애 시에 Open Street Map으로 전환하여 서비스가 유지되도록 안정성을 확보했습니다.

- Naver Maps SDK는 지도 섹션이 렌더링될 때 동적으로 불러와 초기 로딩 부담 감소
- API 키가 없거나, SDK 로드에 실패하거나, 인증에 실패하면 Open Street Map으로 전환
- 도보·버스·지하철 안내, 전화 연결, 네이버 지도 길찾기 링크 제공

<img width="896" height="380" alt="583588597-850863ad-8cd7-463d-9770-e2502be46df0" src="https://github.com/user-attachments/assets/6e2a69c1-f1eb-4125-9d90-a05382ed7644" />

### Footer

브랜드 컬러를 기반으로 한 **정보 신뢰 영역**을 구현했습니다.

대표 전화와 이메일에 링크를 적용해 모바일 환경에서 즉시 액션이 가능하도록 접근성을 개선했습니다.

<img width="896" height="121" alt="583585803-fd4350d4-c62f-48ad-9f63-902e3d749521" src="https://github.com/user-attachments/assets/8f964d83-7966-48b7-893e-6d0db6f0cdde" />

### Privacy Policy

Google Analytics 적용을 위한 법적 요구사항을 충족하며  
**실서비스 기준 컴플라이언스 대응**을 반영했습니다.

<img width="896" height="444" alt="583585877-c35f20bf-d47c-4ad7-91f9-336178cb89ad" src="https://github.com/user-attachments/assets/8842d204-c561-4a31-8034-6e2fddcc8ce8" />

### 404 · Unsupported Browser

- 존재하지 않는 주소는 홈으로 돌아가는 버튼이 있는 404 페이지로 안내
- Chrome 79 이하 브라우저는 지원 버전과 Chrome 최신 버전 다운로드를 안내하는 전용 페이지로 분기

## 📦 콘텐츠 · 디자인 작업

개발 외에도 웹사이트에 들어갈 콘텐츠를 만들고 다듬는 작업을 직접 수행했습니다.

### 브로슈어 콘텐츠 디지털화

클라이언트에게 전달받은 자료는 인쇄용 브로슈어 PDF가 전부였고,  
텍스트 레이어가 없어 **문자 인식(복사·검색)이 되지 않는 상태**였습니다.

- 브로슈어를 직접 읽으며 모든 내용을 한 글자씩 입력
  - 작품 56건의 명칭(국문·영문)·기간·주소·설명 (작품 설명만 약 6,500자)
  - 연혁, 주요 성과, 수상 10건, 특허 15건(유효 5건·만료 10건)
- 입력한 내용을 데이터로 구조화하고, 필수 항목 누락·날짜 형식 등을 테스트로 검증해 입력 실수를 방지

### 이미지 선별 · 최적화

- 원본 이미지 약 1,650장을 하나씩 확인해 흐리거나 잘리거나 품질이 낮은 이미지를 제외하고, 깨끗한 이미지만 분류
- JPG·PNG·TIF 원본을 WebP로 인코딩하고 용도별 용량 상한 적용 (썸네일 100KB, 일반 이미지 200KB)
- 최종적으로 WebP 이미지 598장(약 78.4MB)을 작품·연혁·수상·특허·비전 영역에 배치

### 클라이언트 피드백 반영

- 클라이언트의 디자인 피드백을 받아 시안을 수정하고 구현에 반영하는 과정을 반복
- 클라이언트 QA에서 받은 콘텐츠 오타, 이미지 누락·순서, 회사명 표기(`(주) 인들이앤에이치`) 등을 수정
- 모호한 요구사항(예: “책처럼 보여달라”)은 실제 브로슈어 디자인을 분석해 구체적인 화면과 동작으로 정의한 뒤 확인받아 진행

## 🫂 TEAM

<div align="center">

| Frontend                   | Frontend ⭐ Lead         |
| -------------------------- | ------------------------ |
| ![박경민][gyeongmin]       | ![조민석][minseok]       |
| [박경민][gyeongmin-github] | [조민석][minseok-github] |

</div>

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
