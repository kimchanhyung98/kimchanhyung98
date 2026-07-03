# Apps / Frontend 그룹 포트폴리오 분석

> 대상: `kimchanhyung98/turtlemeck`, `kimchanhyung98/hakko-finder`, `letsescape/developers-strava-demo`
> 분석일: 2026-06-30
> 전체 저장소 inventory와 선정/제외 기준은 [`00-inventory.md`](00-inventory.md)를 기준으로 한다.

---

## turtlemeck

### 한 줄 소개
macOS 메뉴 막대에 상주하며 내장 카메라로 거북목(전방머리)·구부정 자세를 실시간 감지해 알려주는 native 자세 알림 앱.

### 무엇을 하는가
- macOS menu bar status item으로 상주하면서, 내장 카메라 프레임을 분석해 "바른 자세가 아닌" 상태(forward head posture / nerd neck / text neck)를 감지하고 notification으로 알림.
- 영상은 저장·전송하지 않고 로컬에서만 처리하며, 자세 이벤트 통계와 설정만 로컬 저장 (privacy-first 설계).
- 팝오버 UI에서 현재 측정값(신호 종류·값·신뢰도·시점)을 실시간 표시하고, 5종 판정 알고리즘을 즉시 전환 가능.

### 기술 스택 & 프레임워크
- **언어/툴체인**: Swift 6 (`swift-tools-version: 6.0`), SwiftPM 빌드. **Xcode 불필요** — Command Line Tools만으로 빌드/패키징.
- **플랫폼**: macOS 15+ (Tahoe 26 권장).
- **Apple frameworks**: `Vision` (`VNDetectHumanBodyPoseRequest`, `VNDetectFaceLandmarksRequest`, `VNDetectHumanBodyPose3DRequest`), `AVFoundation`(카메라), `AppKit` + `SwiftUI`(메뉴바/팝오버/온보딩), `Combine`, `UserNotifications`, `simd`(기하 연산).
- **빌드/배포**: Makefile + 셸 스크립트(`package-app.sh`)로 Universal2 `.app` 조립 → ad-hoc 서명 → `.zip`/`.dmg` 생성.

### 아키텍처 / 구조
- SwiftPM 멀티 타깃: `TurtleCore`(library) + `turtlemeck`(executable, 앱 진입) + `analyze-image`(CLI 분석 도구). 핵심 로직을 library로 분리해 CLI 도구와 테스트에서 재사용.
- 도메인별 모듈 디렉터리: `App/`, `Camera/`(CameraManager, PoseDetector, PosturePipeline), `Detection/`(알고리즘·필터·상태머신), `MenuBar/`, `Notifications/`, `Onboarding/`, `Storage/`, `Launch/`.
- 카메라 → PoseDetector → PosturePipeline → PostureAnalyzer → PostureStateMachine → NotificationManager로 이어지는 단방향 파이프라인. Swift 5,000줄에 가까운 규모(Sources `.swift` 약 3,780줄).

### 보여줄 만한 구현 디테일
- **5종 자세 판정 알고리즘을 protocol(`PostureAlgorithm`) 기반으로 추상화**하고 런타임 전환 지원:
  측면 기하(profile geometry), 정면 보조(front proxy), 3D 시상각(body frame 3D), 3D 깊이차(depth delta), 그리고 시점·플랫폼별 자동 선택형 **적응 융합(fusion, 기본값)**.
- **하드웨어 적응형 설계**: 3D 알고리즘 2종은 Apple Silicon에서만 동작하고, 미지원 환경에서는 해당 신호를 자동 보류(`noEval`)한 뒤 2D 경로로 graceful fallback. `PoseDetector`도 3D 요청 실패 시 2D로 폴백.
- **신호 품질 처리**: One Euro Filter(Casiez et al.) 직접 구현으로 각도 신호 떨림 제거(속도에 따라 cutoff 동적 조정), `ViewpointClassifier`로 정면/3-4/측면 시점 분류, `Calibrator`로 baseline 보정 후 상대 판정.
- **풍부한 연구 문서화**: `docs/pose-estimation/`(CVA·FHP 메트릭, monocular 한계, viewpoint-robust geometry, model 비교)와 `docs/apple-body-pose/`(Vision pose API 분석) — 단순 구현이 아니라 도메인 리서치 기반.

### 성숙도 신호
- **테스트**: 커스텀 Swift 테스트 러너(`scripts/run-tests.sh`) + `Tests/manual/`에 Detection/State/Storage/System 테스트. `make check`가 테스트 + `swift build` 실행.
- **CI**: GitHub Actions로 branch name / PR title(semantic) 검증. Dependabot 설정. Husky pre-commit/commit-msg/pre-push 훅 + branch/commit 검증 스크립트.
- **개발 거버넌스**: `AGENTS.md`(LLM 코딩 가이드라인), `.github/agents/`(code-reviewer/documentation/test-specialist), `.claude` hookify, 보안 훅(`.hooks/`)까지 갖춘 엔지니어링 프로세스.
- **배포**: 정식 GitHub release는 아직 없음. Makefile로 dmg/zip 로컬 패키징 가능. License MIT.
- **상태**: 임계값·가중치가 잠정값인 active 개발 단계(실측 데이터 튜닝 필요라고 README가 명시 — 솔직한 maturity 표기).

### Stars / Topics
- ⭐ 2 · topics: `forward-head-posture`, `nerd-neck`, `text-neck` · License MIT.

### 포트폴리오 피치
Apple Vision의 2D/3D body pose API를 직접 다뤄 거북목을 실시간 감지하는 native macOS 앱으로, 5종 자세 판정 알고리즘을 protocol 기반으로 추상화하고 Apple Silicon 유무에 따라 graceful fallback하는 하드웨어 적응형 설계가 돋보인다. Xcode 없이 SwiftPM + Makefile만으로 Universal2 앱을 빌드/서명/패키징하며, pose estimation 도메인 리서치 문서까지 갖춘 깊이 있는 개인 프로젝트.

---

## hakko-finder

### 한 줄 소개
치지직(CHZZK) "하꼬"(시청자 0~5명 소규모 스트리머)를 랜덤으로 찾아 보여주는 스트리머 탐색 웹앱.

### 무엇을 하는가
- 치지직 라이브 목록 API를 호출해 시청자 5명 이하 & 성인 방송 제외 스트리머만 필터링, 랜덤으로 한 명을 골라 임베드 iframe으로 방송을 바로 재생.
- 소규모 신규 스트리머 발굴을 돕는 디스커버리 도구.

### 기술 스택 & 프레임워크
- **SvelteKit 2** + **Svelte 4** + **TypeScript 5** + **Vite 5**.
- 데이터 fetch는 native `fetch`, 상태는 Svelte context store + `localStorage` 캐시.
- API: 치지직 공개 API(`api.chzzk.naver.com/service/v1/lives`).
- 품질 도구: ESLint + Prettier(+svelte plugin) + svelte-check, Vitest.
- 배포: Vercel(`@vercel/speed-insights`, `vercel.json` rewrite). README엔 GitHub Pages(`gh-pages` adapter-static) 옵션도 병기.

### 아키텍처 / 구조
- 단일 라우트(`+page.svelte`) 중심의 가벼운 SPA. `+layout.ts`/`+layout.svelte`에서 공통 streamInfo store 주입.
- 관심사 분리: `utils/stream.ts`(API fetch + 매핑/필터), `utils/storage.ts`(캐시·랜덤 선택), `types/chzzk.ts`(API 응답 타입), `routes/`(UI).
- **CORS 우회 설계**: `vercel.json`의 rewrite로 `/api/*` → `https://api.chzzk.naver.com/*` 프록시. 추가로 `src/lambda.py`에 동일 역할의 AWS Lambda 프록시 핸들러(urllib3, CORS 헤더 포함)를 대안으로 구현.

### 보여줄 만한 구현 디테일
- 치지직 API 응답을 강타입(`Chzzk`/`Stream`/`NextPage`/`MinorStream`)으로 모델링하고, 페이지네이션 cursor(`concurrentUserCount`+`liveId`)를 따라 최대 10페이지(누적 60개 초과 시 중단) 수집 후 필터링.
- `localStorage` 기반 5분 TTL 캐시(`checkNeedUpdate`)로 API 호출 절감.
- iframe 임베드를 CSS로 크롭(top/left 음수 오프셋 + width 확대)해 치지직 플레이어의 헤더/여백을 가리고 영상 영역만 노출하는 UI 트릭.
- 프론트(Vercel rewrite)와 서버리스(Lambda) 두 가지 프록시 전략을 모두 제시 — 배포 환경 유연성.

### 성숙도 신호
- **테스트**: Vitest 설정 존재하나 `index.test.ts`는 샘플 수준(1+2=3). 실질 테스트 커버리지는 낮음.
- **CI**: Dependabot + dependabot-auto-merge workflow. Issue/PR 템플릿 구비.
- **배포**: 라이브 운영 중 — `https://chzzk.chanhyung.kim` (HTTP 200 확인). 커스텀 도메인 CNAME 설정.
- **릴리스**: `v0.1.0` 태그. License 없음.

### Stars / Topics
- ⭐ 4 · topics: `chzzk`, `finder`, `hakko`, `streamer`, `svelte`, `twitch`.

### 포트폴리오 피치
SvelteKit + TypeScript로 만든 실서비스 중인 치지직 소규모 스트리머 디스커버리 웹앱으로, 강타입 API 모델링·cursor 페이지네이션·localStorage TTL 캐시와 함께 CORS 문제를 Vercel rewrite와 AWS Lambda 프록시 두 방식으로 해결한 점이 인상적이다.

---

## developers-strava-demo

### 한 줄 소개
Strava API V3 공식 문서를 한국어로 번역해 제공하던 개발자 문서(developer docs) 웹사이트의 데모 (현재 deprecated, 참고용).

### 무엇을 하는가
- Strava API V3 reference를 한국어로 옮긴 문서 포털. activity/athlete/club/gear/route/segment/stream/upload 등 카테고리별 API 레퍼런스를 마크다운으로 작성해 렌더링.
- 크롤링 자동화 시스템 구축 전 수동으로 진행한 데모 프로젝트(README가 미사용/비유지보수임을 명시).

### 기술 스택 & 프레임워크
- **React 18** + **TypeScript 4** + **Create React App**(react-scripts) + **react-router-dom 6**.
- 마크다운 렌더링: `react-markdown` + `remark-gfm` + **`remark-directive` + `remark-directive-rehype`**(커스텀 디렉티브) + `rehype-raw` + `rehype-attr`.
- 코드 하이라이트: `react-syntax-highlighter`(Prism). HTTP 클라이언트 `axios`.
- 배포: GitHub Pages(`gh-pages`), GitHub Actions 자동 배포, 커스텀 도메인.

### 아키텍처 / 구조
- 페이지 구성: `Intro`(랜딩) / `Guide`(getting-started 가이드) / `Docs`(reference) / `PageNotFound`, React Router로 라우팅. SPA fallback을 위해 빌드 시 `index.html`→`404.html` 복사.
- **콘텐츠와 표현 분리**: 100개의 `.md` 파일을 `src/markdowns/docs/` 아래 도메인별로 두고 `index.ts`로 묶어 import(guide/index 포함 `src/markdowns/` 전체는 112개). 문서 추가 = 마크다운 추가 구조.
- `component/docs/`에 문서 전용 렌더링 컴포넌트군(DocsRender, DocsPanel, DocsHttpMethod, DocsTable/Row, DocsTabs, DocsAside, DocsComment) 분리.

### 보여줄 만한 구현 디테일
- **마크다운 안에서 쓰는 커스텀 DSL(디렉티브 컴포넌트) 시스템**이 핵심: `remark-directive`로 `:::docs-panel`, `:docs-http-method`, `:::docs-table`/`docs-table-row`, `docs-tab`, `docs-comment` 같은 커스텀 디렉티브를 정의하고, `react-markdown`의 `components` 매핑으로 각각 전용 React 컴포넌트(좌우 패널 레이아웃, HTTP 메서드 뱃지, API 파라미터 테이블, 코드 예제 탭)로 렌더링.
- 즉, 기술 문서 작성자가 React를 몰라도 마크다운 문법만으로 패널/탭/메서드 뱃지 같은 리치 UI를 구성할 수 있는 **문서 저작 프레임워크**를 직접 설계.
- 코드 블록은 language fence를 파싱해 Prism 하이라이팅으로, 일반 `p`는 불필요한 wrapping을 피하도록 처리하는 등 렌더링 디테일 처리.

### 성숙도 신호
- **테스트**: CRA 기본 `App.test.tsx` 수준(실질 테스트 거의 없음).
- **CI/배포**: GitHub Actions로 main push 시 GitHub Pages 자동 배포. 라이브 확인됨 — `https://developers.stravakr.com` (HTTP 200). 단, **deprecated 명시**.
- **릴리스**: `v0.1.1` 태그. License 없음. (참고: 실제 운영 origin은 `letsescape/strava-docs-kr`로 보이며 본 repo는 데모/미러 성격.)

### Stars / Topics
- ⭐ 0 · topics 없음.

### 포트폴리오 피치
React + react-markdown 위에 remark-directive 기반 커스텀 디렉티브 컴포넌트(패널·HTTP 메서드 뱃지·파라미터 테이블·코드 탭)를 설계해, 작성자가 마크다운만으로 리치 API 문서를 만들 수 있는 자체 문서 저작 시스템을 구현한 프로젝트. 콘텐츠(100개 문서 .md)와 표현을 분리한 docs-as-code 구조가 강점이다 (현재는 deprecated 데모).

---

## 그룹 요약

| repo | 한 줄 | 핵심 스택 | 가장 인상적인 점 |
|------|-------|-----------|------------------|
| turtlemeck | macOS 거북목 감지 메뉴바 앱 | Swift 6, SwiftUI/AppKit, Vision (2D/3D pose) | protocol 기반 5종 자세 알고리즘 + Apple Silicon graceful fallback |
| hakko-finder | 치지직 하꼬 스트리머 탐색기 | SvelteKit 2, TypeScript | CORS를 Vercel rewrite + AWS Lambda 두 방식으로 해결, 실서비스 운영 |
| developers-strava-demo | Strava API 한국어 문서 포털(데모) | React 18, react-markdown + remark-directive | 마크다운용 커스텀 디렉티브 컴포넌트로 만든 문서 저작 시스템 |
