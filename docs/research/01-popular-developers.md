# 인기 개발자 / GitHub 트렌딩 프로필 README 리서치

> 목적: 팔로워가 많거나 커뮤니티에서 자주 인용되는 개발자들의 GitHub 프로필 README를 수집/분석하여,
> 좋은 프로필 README를 작성하기 위한 레퍼런스로 활용한다.
>
> 수집 방법: WebSearch + WebFetch 로 큐레이션 리스트(`abhisheknaiidu/awesome-github-profile-readme`,
> `roypriyanshu02/impressive-profile-readmes`, DEV.to "10 Standout GitHub Profile READMEs")를 출발점으로 삼고,
> 실제 사용자들의 raw `README.md` 를 직접 fetch 해 마크다운/HTML 스니펫과 이미지·배지 URL을 확보했다.
>
> 팔로워/인기 수치는 정확한 실측이 아니라 "대략적 수준"(프로젝트 stars, 커뮤니티 인용 빈도 기반 추정)이다.
> 날짜 기준: 2026-06-30.

총 14개 실제 프로필을 4개 카테고리로 분류했다.

| 카테고리 | 사용자 |
|---|---|
| 미니멀 (Minimalist) | `saadeghi`, `athul`, `orhun`, `anuraghazra` |
| 데이터 중심 (Data-driven) | `lowlighter`, `anmol098`, `MartinHeinz`, `anuraghazra` |
| 비주얼 강조 (Visual-heavy) | `DenverCoder1`, `codeSTACKr`, `rahuldkjain`, `abhisheknaiidu` |
| 창의/실험 (Creative) | `Platane`, `simonw`, `natemoo-re` |

> 참고: `anuraghazra` 는 미니멀 + 데이터 양쪽 성격을 모두 가진 대표 사례라 두 카테고리에 등장한다.

---

## anuraghazra

- **분류**: 미니멀 + 데이터 중심
- **인기 수준**: 매우 높음. `github-readme-stats` (stars 70k+) 제작자. 프로필 README 생태계의 사실상 "표준 도구"를 만든 사람이라 영향력이 큼.
- **정체성**: 인도, 독학 프론트엔드 개발자, Razorpay Frontend Engineer.

**구조 (순서대로)**
1. 가운데 정렬 배너 이미지 (`assets/gh-readme-header.png`, "Hello, I'm Anurag. I do open source!")
2. 짧은 자기소개 (open source, github-readme-stats / verlyjs 언급)
3. 기술 배지 (JavaScript, TypeScript, React, GraphQL, Node.js)
4. GitHub Stats 카드 + Top Languages 카드
5. 핀 고정 레포 카드 (`github-readme-stats`, `anuraghazra.github.io`)
6. 우측 정렬 소셜 아이콘 (Twitter, CodeSandbox) — SVG 아이콘 직접 사용
7. "Ask me anything" GitHub Issues 링크

**핵심 스니펫 / URL**
```md
<!-- GitHub Stats 카드 (buefy 테마) -->
![Anurag's GitHub stats](https://github-readme-stats.vercel.app/api?username=anuraghazra&theme=buefy)

<!-- Top Languages -->
![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=anuraghazra)
```

**효과적인 이유**
- 자신이 만든 도구를 자신의 프로필에서 직접 시연 → 신뢰도 + 도구 홍보 일석이조.
- 정보 밀도는 낮지만 시그널(무엇을 만들었는지)이 명확. "도구 제작자"라는 브랜드가 한눈에 전달됨.

---

## lowlighter

- **분류**: 데이터 중심 (인포그래픽 끝판왕)
- **인기 수준**: 높음. `lowlighter/metrics` (stars 13k+) 제작자.
- **특징**: README 전체가 `metrics` 도구로 자동 생성되는 SVG 인포그래픽 모음. 자기 도구를 자기 프로필에서 풀로 시연.

**구조**
1. 현재 작업 중인 프로젝트 상태 텍스트 (mizu.js, matcha.css, vercel-deno, astral, esquie.app 등)
2. 다수의 동적 생성 SVG 인포그래픽 (general metrics, media stats, sponsors, achievements, 구분선 placeholder) — 모두 GitHub Gist 에 저장된 SVG 를 임베드
3. 메인 프로젝트(`lowlighter/metrics`), todolist 프로젝트, GitHub Sponsors 링크

**효과적인 이유**
- "메트릭을 SVG로 굽는다"는 컨셉을 끝까지 밀어붙여 페이지 전체가 하나의 살아있는 대시보드처럼 보임.
- GitHub Actions 가 야간에 SVG를 재생성 → Gist 에 push → README 가 항상 최신.
- 단점: 도구 의존도가 매우 높아 따라하기 무거움. 미니멀과 정반대.

---

## anmol098

- **분류**: 데이터 중심
- **인기 수준**: 중상. `anmol098/waka-readme-stats` (WakaTime 기반 코딩 통계 자동 갱신 도구) 제작자.
- **정체성**: Technical Lead, full-stack + cloud + AI.

**구조**
1. 인사 + 소셜 배지 (Twitter, LinkedIn, GitHub, 개인 사이트) + Calendly 미팅 예약 링크
2. 기술 스택을 **JavaScript object 형태**로 표현 (Languages/Frontend/Backend/Mobile/Cloud/AI 키) — 개발자스러운 위트
3. WakaTime 통계 (코딩 시간, 작성 LOC, public/private repo 수, 요일별 생산성 %, 언어 비율)
4. `npx anmol` 형태의 NPX 카드 도구, 방문자 배지, Trendshift 랭킹 배지

**핵심 아이디어**
- WakaTime stats 가 GitHub Actions 로 매일 자동 갱신됨 → "정량적 활동량"을 강조하는 데이터 서사.
- `npx <username>` 명령으로 터미널에서 명함을 띄우는 패턴은 개발자 청중에게 강한 인상을 줌.

---

## MartinHeinz

- **분류**: 데이터 중심 + 배지 (균형형 "A little bit of everything")
- **인기 수준**: 높음. 기술 블로그(martinheinz.dev)로 잘 알려진 작성자.

**구조**
1. 커스텀 배너 이미지 + 애니메이션 wave GIF + 소셜 아이콘(Twitter, LinkedIn)
2. Technologies & Tools — Shields.io 배지로 통일된 스타일
3. Blog & Writing — 개인 사이트/Medium/DEV.to + 최근 글 4개
4. GitHub Stats (top-langs 카드 + overall stats 카드)
5. 핀 레포 카드 (`python-project-blueprint`, `go-project-blueprint`)
6. 출처 표기 주석 (SimpleIcons, GitHub Stats API, Emojipedia, Shields.io)

**핵심 스니펫 / URL**
```md
<!-- 배너 + 애니메이션 wave -->
![header](https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/readme_header.png)
<img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="30px">

<!-- 통일된 스타일의 Shields.io 배지 (flat, 동일 컬러 2bbc8a) -->
![](https://img.shields.io/badge/Python-informational?style=flat&logo=python&color=2bbc8a)
![](https://img.shields.io/badge/Golang-informational?style=flat&logo=go&color=2bbc8a)
```

**효과적인 이유**
- 모든 배지를 `style=flat&color=2bbc8a` 로 **컬러 통일** → 난잡하지 않고 정돈된 인상. (배지 남용의 흔한 함정을 피함)
- 배너/통계/블로그/핀 레포의 전형적 "교과서 구조"라 따라하기 좋은 템플릿.

---

## athul

- **분류**: 미니멀
- **인기 수준**: 중. `waka-readme`(WakaTime 통계 자동 갱신 Action)와 Hugo 테마 `archie`의 작성자, SRE @ KnowBe4.

**구조**
1. 가운데 정렬 헤더 + 인사 + 네비 링크(Blog, Twitter)
2. 불릿 bio (현재 역할, 전문 분야 "Go, Git and Python", 연락처)
3. 최근 블로그 글 5개 (RSS 자동 주입)
4. 주간 개발 활동 트래커(WakaTime)

**효과적인 이유**
- 텍스트 위주의 깔끔한 미니멀. 통계 카드/배지 도배 없이 "무엇을 하는 사람인지 + 최근에 무슨 글을 썼는지"만 명확히 전달.
- `blog-post-workflow` 같은 GitHub Action 으로 블로그 글을 자동 주입하는 패턴의 대표 예.

---

## orhun

- **분류**: 미니멀(이지만 정보 풍부) / Rust 생태계 대표
- **인기 수준**: 높음. `ratatui`, `git-cliff` 메인테이너. 터미널/Rust 커뮤니티에서 유명.
- **정체성**: 오픈소스 풀타임, 터미널 앱 빌더 (🦀 Rust, 👾 아이덴티티 이모지).

**구조**
1. 애니메이션 GIF 헤더 + PGP key / 방문자 수 배지
2. 커리어/활동 통계를 문장으로 (9년차, 31,893 commits, 22,578 stars across 157 repos, 2,698일 연속 커밋 streak 등)
3. 프로젝트 카테고리: Rust 프로젝트(git-cliff, ratatui, kmon, gpg-tui...) / 그 외 언어(Zig, C, Go, Python, Java)
4. "Current Focus" 표 (Maintaining / Building / Content / Community)
5. 후원/머치 링크 + 스폰서 목록 (JetBrains, SAP 등)

**효과적인 이유**
- 화려한 통계 카드 대신 "직접 쓴 임팩트 있는 숫자 + 대표 프로젝트"로 권위를 전달.
- 이모지를 일관된 키(🦀=Rust)로 사용해 가독성 유지. 미니멀하지만 "이 분야의 전문가"임이 분명히 드러나는 균형이 좋은 사례.

---

## saadeghi

- **분류**: 미니멀 (극단적 미니멀)
- **인기 수준**: 높음. `daisyUI` (Tailwind 컴포넌트 라이브러리) 제작자.

**구조 / 스니펫 (사실상 전부)**
```html
<div align="center">
  [![Tailwind Components][logo-url]][site-url]
</div>

[logo-url]: https://github.com/user-attachments/assets/3e5bde5f-7cad-4a36-a5d8-cc40e9d67e5e
[site-url]: https://daisyui.com/
```

**효과적인 이유**
- README 전체가 **클릭 가능한 로고 이미지 1개**. 본인의 대표작(daisyUI)으로 곧장 보내는 단일 CTA.
- "이미 유명한 결과물이 있다면, 프로필은 그 결과물로 가는 관문이면 충분하다"는 철학의 극단적 예시.
- 단, 이건 "이미 강력한 대표작이 있는 사람"에게만 통하는 전략 (신뢰 자본이 없으면 빈약해 보임).

> 과거 버전의 saadeghi 프로필은 레트로 점프 애니메이션 캐릭터 GIF 로도 유명했음 (DEV.to "Standout" 리스트에 그 버전이 인용됨). 즉 같은 사람이 시점에 따라 다른 컨셉을 시도해 온 사례.

---

## DenverCoder1

- **분류**: 비주얼 강조 (도구 풀세트)
- **인기 수준**: 높음. `readme-typing-svg`, `github-readme-streak-stats` 등 프로필 README 핵심 도구 다수 제작자(Jonah Lawrence).

**구조**
1. 프로필 이미지 + **애니메이션 typing SVG** (스킬 타이핑)
2. 소셜 링크(YouTube, LinkedIn, Twitter, Discord, Dev.to, Ko-fi) + 구독자/조회수 배지
3. Top Sponsors
4. Top Open Source Projects / Contributed Projects
5. Tools & Technologies (언어 20+/프레임워크/DB/소프트웨어) — `<details>` 접이식 섹션으로 정리
6. Statistics: **streak stats + stats card + activity graph + recent activity feed**
7. Holopin 배지

**핵심 도구 URL (이 사람이 만든 것들이라 출처로 신뢰도 높음)**
```md
<!-- Typing SVG -->
![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&lines=Full-stack+developer)

<!-- Streak Stats -->
![Streak](https://github-readme-streak-stats.herokuapp.com/?user=DenverCoder1&theme=dark)

<!-- Activity Graph -->
![Activity](https://github-readme-activity-graph.vercel.app/graph?username=DenverCoder1)

<!-- Custom Icon Badges -->
![badge](https://custom-icon-badges.demolab.com/badge/-Example-blue?logo=star)
```

**효과적인 이유**
- 동적 요소(typing SVG, streak, activity graph)를 총동원하되, **`<details>` 접이식**으로 길이를 통제 → 화려하지만 스크롤 피로가 적음.
- 정보가 많은 프로필에서 "접기/펴기"로 밀도를 관리하는 패턴의 좋은 본보기.

---

## codeSTACKr

- **분류**: 비주얼 강조 (브랜드/콘텐츠 크리에이터형)
- **인기 수준**: 높음. 유명 개발 유튜버(codeSTACKr). "GitHub 프로필 꾸미기" 튜토리얼 자체를 만든 사람이라 디자인이 정제됨.

**구조**
1. 커스텀 배너 + 인사 + YouTube 구독자/웹사이트 상태/Twitter follow 배지
2. 정체성("Husband, Father, Developer, Teacher") + 올해 목표
3. Tech Stack (VS Code, HTML5, CSS3, JS, React, Node, MongoDB, MySQL, Git...)
4. **Latest YouTube Videos** (자동 갱신) + **Blog Posts** (자동 갱신)
5. GitHub Activity 피드 + 동적 stats 카드
6. 소셜 아이콘 (website, YouTube, Twitter, LinkedIn, Instagram)

**효과적인 이유**
- 콘텐츠 크리에이터답게 "최신 영상/글"을 GitHub Action 으로 자동 주입 → 방문자에게 항상 신선한 콘텐츠 제공 + 채널 유입 유도.
- 배너·배지·통계가 많지만 브랜드 컬러로 정돈되어 "잘 만든 마케팅 페이지" 느낌. 개인 브랜딩 목적에 최적화된 레퍼런스.

---

## rahuldkjain

- **분류**: 비주얼 강조 (제너레이터 산출물의 정석)
- **인기 수준**: 높음. `github-profile-readme-generator` (stars 20k+) 제작자. 많은 사람들의 프로필이 이 사람 도구로 생성됨.

**구조**
1. "Hi 👋, I'm Rahul" + 위트 있는 한 줄 소개 (국기 이모지 🇮🇳)
2. CTA 불릿: 현재 작업, 도움 요청, 전문 분야(react/vue/gsap), 연락처, 포트폴리오, fun fact("Chai > Coffee")
3. 소셜 아이콘 링크 (CodePen, Dev.to, Twitter, LinkedIn, Instagram)
4. 최근 Dev.to 블로그 글 (자동)
5. **Tech stack 아이콘 그리드 (20+ 도구, SVG 아이콘)**
6. 방문자 카운터 배지 + Twitter follow + GitHub stats 카드

**효과적인 이유**
- "👋 인사 → 🔭 현재 작업 → 🌱 학습 중 → 💬 질문 환영 → 📫 연락처 → ⚡ fun fact" 라는, 지금은 거의 **업계 표준이 된 불릿 템플릿**의 원형.
- 누구나 빈칸만 채우면 되는 구조라 진입장벽이 낮음 → 입문자용 베이스 템플릿으로 가장 추천.

---

## abhisheknaiidu

- **분류**: 비주얼 강조 / 동적(dynamic)
- **인기 수준**: 높음. `awesome-github-profile-readme` (stars 30k+) 큐레이터. 이 분야 "어썸 리스트"의 주인.

**구조**
1. 인사 + 타이핑/소셜 요소
2. 활동(Waka stats) 섹션
3. **Todoist 통계 블록** (Karma Points, 오늘 완료 task, 누적 완료 task, 최장 streak) — 흔치 않은 생산성 지표
4. GitHub Stats 카드 (`theme=gotham`)
5. Support 섹션 (Buy Me A Coffee 버튼)

**핵심 스니펫 / URL**
```md
<!-- Todoist 같은 외부 생산성 데이터까지 끌어옴 -->
🏆 8,004 Karma Points
✅ Completed 673 tasks so far
⏳ Longest streak is 10 days

<!-- Stats (gotham 테마) -->
![stats](https://github-readme-stats.vercel.app/api?username=abhisheknaiidu&show_icons=true&theme=gotham)

<!-- Buy Me A Coffee -->
[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-red.png" width="150">](https://www.buymeacoffee.com/abhisheknaiidu)
```

**효과적인 이유**
- GitHub 통계뿐 아니라 **Todoist 생산성 데이터** 같은 비-GitHub 소스를 끌어와 차별화.
- 후원 버튼(BMC) 같은 CTA로 프로필을 "수익/지원 채널"로도 활용.

---

## Platane

- **분류**: 창의/실험 (가장 많이 복제된 비주얼 효과)
- **인기 수준**: 높음. `snk` 도구(stars 5k+)로 contribution snake 애니메이션을 대중화. 수많은 프로필이 이 효과를 차용.

**구조 / 스니펫 (사실상 전부)**
```md
![snake animation](https://raw.githubusercontent.com/Platane/platane/output/github-contribution-grid-snake.svg)
```
- contribution calendar 픽셀을 뱀이 먹어치우는 애니메이션 SVG 를 isometric 3D 그리드로 렌더.
- 별도 브랜치(`output`)에 GitHub Action 이 SVG 를 생성/커밋하고, README 는 그 SVG 한 장을 임베드.

**효과적인 이유**
- "정적 contribution 그래프"를 살아있는 인터랙티브 비주얼로 바꾸는 강력한 단일 효과 → 텍스트 0줄로도 강한 인상.
- 따라하기 매우 쉬움(Action 하나 추가). 그래서 가장 흔히 보이지만 여전히 효과적. 다른 사람들은 보통 이 snake 를 "헤더 위 양념"으로 추가.

> 라이트/다크 모드 대응 예시 (실무에서 자주 쓰는 패턴):
> ```html
> <picture>
>   <source media="(prefers-color-scheme: dark)" srcset="...snake-dark.svg">
>   <img src="...github-contribution-grid-snake.svg">
> </picture>
> ```

---

## simonw

- **분류**: 창의/실험 (콘텐츠 자동화의 정석)
- **인기 수준**: 매우 높음. Django 공동 창시자, Datasette/LLM 도구 제작자. 업계 영향력 큰 시니어.

**구조**
1. 헤더: Datasette/LLM 작업 소개 + 블로그/뉴스레터/소셜 링크
2. **3열 테이블 레이아웃 (`<td>` width 33-34%, valign="top")**:
   - Recent Releases (최근 릴리스 8개 + 날짜)
   - Blog Updates (최근 글 6개)
   - TIL — Today I Learned (최근 학습 6개)
3. 하단: GitHub Actions 워크플로 배지 + 자동화 설명 링크

**자동 갱신 메커니즘 (스니펫)**
```md
<!-- recent_releases starts -->
... GitHub Actions 가 이 마커 사이를 매일 자동 교체 ...
<!-- recent_releases ends -->

<!-- blog starts --> ... <!-- blog ends -->
<!-- tils starts --> ... <!-- tils ends -->
```

**효과적인 이유**
- HTML 주석을 "주입 마커"로 쓰고 GitHub Action 이 그 사이를 매일 갱신 → README 가 **스스로 큐레이팅되는 콘텐츠 허브**가 됨.
- 화려한 그래픽이 0에 가깝지만, "이 사람이 끊임없이 무언가를 출시/집필/학습한다"는 활동량 서사가 압도적. 시니어/콘텐츠 생산자에게 이상적인 모델.

---

## natemoo-re

- **분류**: 창의/실험 (devtools 철학을 README 자체로 시연)
- **인기 수준**: 높음. Astro 창립 엔지니어, Design Engineer @ Sentry.

**구조**
1. 가치 선언형 헤더 ("Radically empathetic technology...") + bio
2. **동적 Spotify "Now Playing" 위젯** — 커스텀 API 엔드포인트(`status.nmoo.dev/api/now-playing`)에서 실시간 음악 표시
3. **Top Tracks 카드 3개** — Spotify 데이터를 serverless 엔드포인트로 SVG 렌더
4. 커리어 내러티브 (print design → Microsite → Astro 공동제작 → Cloudflare 인수)

**핵심 아이디어 / 스니펫**
```md
<!-- Vercel/serverless 함수가 SVG 를 즉석 생성 -->
![Now Playing](https://status.nmoo.dev/api/now-playing)
```

**효과적인 이유**
- "high-polish, delightful devtools" 라는 본인의 철학을 README 그 자체로 증명 → 프로필이 곧 포트폴리오 작품.
- Spotify 실시간 연동은 방문자에게 "살아있는 사람"이라는 인간적 연결을 줌. 단, serverless 엔드포인트 직접 구축이 필요해 난이도 높음.

---

## 공통 패턴 / 인사이트

### 1. 카테고리별 전략 요약

| 카테고리 | 핵심 전략 | 적합한 사람 | 대표 사례 |
|---|---|---|---|
| 미니멀 | 강한 대표작 1~2개로 곧장 안내, 군더더기 제거 | 이미 유명 프로젝트 보유자, 디자이너 | `saadeghi`, `athul`, `orhun` |
| 데이터 중심 | stats/메트릭 카드로 활동량을 정량 증명 | 활동량/꾸준함이 강점인 사람 | `lowlighter`, `anmol098`, `MartinHeinz` |
| 비주얼 강조 | 배너+typing+배지+stats 풀세트, 브랜딩 | 입문자, 콘텐츠 크리에이터 | `rahuldkjain`, `codeSTACKr`, `DenverCoder1` |
| 창의/실험 | 자동화·serverless 로 살아있는 콘텐츠 | 시니어, devtools 빌더 | `simonw`, `Platane`, `natemoo-re` |

### 2. 거의 모든 프로필에 등장하는 구성 요소 (순서까지 패턴화됨)
1. **헤더/배너** — 배너 이미지 또는 typing SVG (첫인상 = "hook")
2. **한 줄 자기소개 + 정체성** — 직무/지역/대표작 (👋 인사 이모지 관습)
3. **현재 상황 불릿** — 🔭 작업 중 / 🌱 학습 중 / 💬 질문 환영 / 📫 연락처 / ⚡ fun fact (`rahuldkjain` 템플릿이 원형)
4. **Tech Stack** — Shields.io 배지 또는 SVG 아이콘 그리드
5. **GitHub Stats** — stats 카드 / top-langs / streak / activity graph
6. **소셜 링크** — 배지 또는 아이콘 행
7. (선택) 블로그/영상 자동 주입, 후원 버튼, 방문자 카운터

### 3. 자주 쓰이는 도구 & URL 패턴 (복붙용 레퍼런스)
```md
# GitHub Stats (anuraghazra/github-readme-stats)
https://github-readme-stats.vercel.app/api?username=USER&show_icons=true&theme=THEME
https://github-readme-stats.vercel.app/api/top-langs/?username=USER&layout=compact

# Typing SVG (DenverCoder1)
https://readme-typing-svg.demolab.com?lines=Text1;Text2&font=Fira+Code

# Streak Stats (DenverCoder1)
https://github-readme-streak-stats.herokuapp.com/?user=USER

# Activity Graph
https://github-readme-activity-graph.vercel.app/graph?username=USER

# Contribution Snake (Platane/snk) — output 브랜치 SVG
https://raw.githubusercontent.com/USER/USER/output/github-contribution-grid-snake.svg

# Trophy (ryo-ma/github-profile-trophy)
https://github-profile-trophy.vercel.app/?username=USER

# Shields.io 배지 (로고 + 컬러 통일이 핵심)
https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white

# 방문자 카운터 (komarev)
https://komarev.com/ghpvc/?username=USER

# 후원 버튼
https://cdn.buymeacoffee.com/buttons/v2/default-red.png
```

### 4. "잘 만든" 프로필의 공통 원칙
- **첫 화면 hook 확보**: 배너 또는 typing SVG 로 스크롤 전에 시선을 잡는다.
- **시그널 > 노이즈**: 배지를 잔뜩 붙이기보다, `MartinHeinz` 처럼 **스타일/컬러를 통일**해야 정돈돼 보인다.
- **자동화로 신선함 유지**: `simonw`/`codeSTACKr`/`athul` 처럼 블로그·릴리스·통계를 GitHub Actions 로 자동 주입하면 항상 최신 상태.
- **밀도 관리**: 정보가 많으면 `DenverCoder1` 처럼 `<details>` 접이식으로 스크롤 피로를 줄인다.
- **대표작 우선 노출**: `saadeghi`/`anuraghazra`/`lowlighter` 처럼 자신의 핵심 프로젝트를 프로필에서 직접 시연하면 신뢰도가 급상승.
- **자기 도구 자기가 쓰기(dogfooding)**: stats/snake/metrics 제작자들이 자기 도구를 프로필에 쓰는 것 자체가 가장 설득력 있는 데모.

### 5. 흔한 함정 (피해야 할 것)
- 배지·통계 카드 과다 → 산만하고 로딩 느림 (3rd-party 이미지 서버 다운 시 깨짐).
- 의미 없는 typing SVG 문구나 빈 fun fact → 분량만 차지.
- README 가 본인 활동/대표작과 무관한 장식으로만 채워지면 "꾸미기만 한 빈 프로필"로 보임.
- 미니멀 전략은 **이미 강한 신뢰 자본(유명 프로젝트)이 있을 때만** 통한다. 없으면 빈약해 보임.

### 6. 참고한 큐레이션 소스
- `abhisheknaiidu/awesome-github-profile-readme` (stars 30k+) — 스타일별 분류 큐레이션
- `roypriyanshu02/impressive-profile-readmes` — Minimalistic/Animation/Dynamic/Badges/Interactive/Game 등 분류
- DEV.to — "10 Standout GitHub Profile READMEs" (jasonetco 방명록, timburgan 체스, ethomson Game of Life 등 인터랙티브 사례 출처)
- `coderjojo/creative-profile-readme`, `recodehive.github.io/awesome-github-profiles` (추가 갤러리)
