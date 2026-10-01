## 🏗️ 시스템 아키텍처 다이어그램
```mermaid
flowchart TD

subgraph group_app["App &amp; pages"]
  node_main(("Browser entry<br/>React bootstrap<br/>[main.tsx]"))
  node_app_shell["App shell<br/>application root<br/>[App.tsx]"]
  node_global_styles["Global styles<br/>CSS design tokens<br/>[index.css]"]
  node_home["Home page<br/>page composition<br/>[Home.tsx]"]
  node_privacy["Privacy policy<br/>page<br/>[PrivacyPolicy.tsx]"]
  node_not_found["Not found<br/>404 page<br/>[NotFound.tsx]"]
  node_unsupported["Unsupported browser<br/>compatibility page<br/>[UnsupportedBrowser.tsx]"]
end

subgraph group_content["Content sections"]
  node_header["Header navigation<br/>widget<br/>[Header.tsx]"]
  node_hero["Hero wave<br/>loop video widget<br/>[Hero.tsx]"]
  node_awards["Awards<br/>interactive widget<br/>[Award.tsx]"]
  node_patents_vision["Patent &amp; vision<br/>content widgets<br/>[Patent.tsx]"]
  node_map["Location map<br/>map widget<br/>[Map.tsx]"]
end

subgraph group_history["History interaction"]
  node_history_data["Book content<br/>entity data<br/>[artworkData.ts]"]
  node_history_state["Book layout &amp; flip chain<br/>feature model<br/>[pageLayout.ts]"]
  node_history_book["History book<br/>widget<br/>[History.tsx]"]
  node_flipbook{{"Page flip engine<br/>@gullabs/react-flipbook<br/>(patch-package)"}}
end

subgraph group_platform["Platform integrations"]
  node_hero_video{{"Pre-rendered loop video<br/>WebM / MP4 + poster<br/>[hero-wave-*]"}}
  node_browser_detection{{"Browser compatibility<br/>shared platform check<br/>[detectBrowser.ts]"}}
  node_analytics{{"Google Analytics<br/>shared integration"}}
  node_naver_map{{"Naver Maps SDK<br/>OSM fallback<br/>[naver.ts]"}}
end

subgraph group_delivery["Delivery"]
  node_vite{{"Vite build<br/>rolldown-vite<br/>[vite.config.ts]"}}
  node_static_hosting["Static hosting rules<br/>Netlify delivery"]
  node_docker{{"Docker delivery<br/>container build"}}
  node_ci{{"Quality workflows<br/>GitHub Actions"}}
end

node_main -->|"checks environment"| node_browser_detection
node_main -->|"mounts"| node_app_shell
node_main -->|"Chrome 79 이하"| node_unsupported
node_main -->|"loads"| node_global_styles
node_app_shell -->|"routes to"| node_home
node_app_shell -->|"routes to"| node_privacy
node_app_shell -->|"routes to"| node_not_found
node_home -->|"composes"| node_header
node_home -->|"composes"| node_hero
node_home -->|"composes"| node_awards
node_home -->|"composes"| node_history_book
node_home -->|"composes"| node_patents_vision
node_home -->|"composes"| node_map
node_hero -->|"plays"| node_hero_video
node_map -->|"loads on demand"| node_naver_map
node_history_data -->|"builds pages"| node_history_state
node_history_state -->|"drives navigation and flips"| node_history_book
node_history_book -->|"renders with"| node_flipbook
node_app_shell -.->|"tracks lifecycle"| node_analytics
node_vite -->|"builds static site for"| node_static_hosting
node_docker -->|"uses Docker Vite config"| node_vite
node_ci -.->|"validates build and UI"| node_vite

click node_main "https://github.com/Induel-E-H/web-FE/blob/develop/src/main.tsx"
click node_app_shell "https://github.com/Induel-E-H/web-FE/blob/develop/src/app/App.tsx"
click node_global_styles "https://github.com/Induel-E-H/web-FE/blob/develop/src/app/styles/index.css"
click node_home "https://github.com/Induel-E-H/web-FE/blob/develop/src/pages/home/Home.tsx"
click node_privacy "https://github.com/Induel-E-H/web-FE/blob/develop/src/pages/privacy-policy/PrivacyPolicy.tsx"
click node_not_found "https://github.com/Induel-E-H/web-FE/blob/develop/src/pages/not-found/NotFound.tsx"
click node_unsupported "https://github.com/Induel-E-H/web-FE/blob/develop/src/pages/unsupported-browser/UnsupportedBrowser.tsx"
click node_header "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/header/ui/Header.tsx"
click node_hero "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/hero/ui/Hero.tsx"
click node_awards "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/award/ui/Award.tsx"
click node_patents_vision "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/patent/ui/Patent.tsx"
click node_map "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/map/ui/Map.tsx"
click node_history_data "https://github.com/Induel-E-H/web-FE/blob/develop/src/entities/history/model/artworkData.ts"
click node_history_state "https://github.com/Induel-E-H/web-FE/blob/develop/src/features/history/model/pageLayout.ts"
click node_history_book "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/history/ui/History.tsx"
click node_flipbook "https://github.com/Induel-E-H/web-FE/tree/develop/patches"
click node_hero_video "https://github.com/Induel-E-H/web-FE/tree/develop/src/widgets/hero/assets"
click node_browser_detection "https://github.com/Induel-E-H/web-FE/blob/develop/src/shared/lib/browserCompat/detectBrowser.ts"
click node_analytics "https://github.com/Induel-E-H/web-FE/blob/develop/src/shared/lib/analytics/useGoogleAnalytics.ts"
click node_naver_map "https://github.com/Induel-E-H/web-FE/blob/develop/src/widgets/map/model/naver.ts"
click node_vite "https://github.com/Induel-E-H/web-FE/blob/develop/vite.config.ts"
click node_static_hosting "https://github.com/Induel-E-H/web-FE/blob/develop/public/_headers"
click node_docker "https://github.com/Induel-E-H/web-FE/blob/develop/Dockerfile"
click node_ci "https://github.com/Induel-E-H/web-FE/tree/develop/.github/workflows"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_main,node_app_shell,node_global_styles,node_home,node_privacy,node_not_found,node_unsupported toneBlue
class node_header,node_hero,node_awards,node_patents_vision,node_map toneAmber
class node_history_data,node_history_state,node_history_book,node_flipbook toneMint
class node_hero_video,node_browser_detection,node_analytics,node_naver_map toneRose
class node_vite,node_static_hosting,node_docker,node_ci toneIndigo
```
