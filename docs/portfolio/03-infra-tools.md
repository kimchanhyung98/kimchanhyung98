# 인프라 / 툴링 / 블로그 (Infra · Tooling · Blog)

> kimchanhyung98 소유 저장소 중 개발 환경 자동화, 프로젝트 템플릿, 문서/블로그 관련 4개 저장소 분석.
> 분석 기준일: 2026-06-30
> 전체 저장소 inventory와 선정/제외 기준은 [`00-inventory.md`](00-inventory.md)를 기준으로 한다.

---

## dotfiles

- **저장소**: `kimchanhyung98/dotfiles` (Shell · MIT · ★5 · topics: `chezmoi`, `dotfiles`)
- **한 줄 목적**: `chezmoi`로 선언적으로 관리하는 macOS / Linux 개발 환경 자동화 dotfiles. 한 번의 명령(`chezmoi init --apply` 또는 `curl | bash` bootstrap)으로 CLI 도구, 셸, 그리고 다수의 AI 코딩 에이전트까지 일괄 프로비저닝.

### Tech Stack & 주요 도구
- **chezmoi** (`.chezmoiroot`, `.chezmoiversion`로 source root/최소 버전 고정): 템플릿 기반 dotfile 관리 엔진
- **Bash 설치 스크립트** + Go template (`.tmpl`): OS/아키텍처 분기, 대화형 프롬프트
- **Homebrew Brewfile**: 선언적 패키지 관리 (CLI 도구, 언어 런타임, cask 앱 다수)
- **modular Zsh** (`dot_config/zsh/00-core ~ 80-secrets`): 번호 접두사로 순차 로딩되는 9개 모듈
- **Docker + GitHub Actions CI**: Ubuntu 24.04 컨테이너에서 chezmoi apply/verify/ShellCheck 검증
- **Husky + git hooks**, semantic PR / branch-name 검증 workflow, Dependabot (github-actions·npm)

### 아키텍처 / 구조
- `.chezmoiroot`로 `home/`을 소스 루트로 격리 → 저장소 메타파일(README, docs, install.sh)이 홈에 배포되지 않음
- 실행 스크립트를 OS별 디렉토리(`darwin/`, `linux/`)로 물리 분리, 설정 파일은 `.tmpl` 조건문으로 분기
- chezmoi 네이밍 컨벤션(`run_once_`/`run_onchange_` + `before_`/`after_` + `01~99` 번호)으로 **실행 순서와 멱등성**을 선언적으로 제어
- `.chezmoiexternal.toml`로 Oh My Zsh·zsh 플러그인 등 외부 Git 리소스를 7일 주기 자동 동기화
- 설계 원칙을 7개 문서(`docs/01~07`)로 명문화: 선언적 관리 / 멱등성 / 순서 보장 / OS 분기 / 설치-설정 분리 / 실패 격리 / 스킬 SSOT

### 주목할 구현 디테일
- **AI 에이전트 스택 자동 설치**: `run_once_10~12`에서 Claude Code, OpenAI Codex, CodeGraph(MCP), Antigravity(`agy`), Hermes, SuperClaude(pipx)를 각각 독립 스크립트로 설치 — 한 도구 실패가 다른 도구에 영향 없도록 **실패 격리**, 모든 블록이 `command -v` 가드로 멱등
- **스킬 SSOT(Single Source of Truth)**: 공통 스킬을 `~/.skills` 단일 출처에 두고 Claude Code·Codex의 글로벌 스킬 경로를 symlink로 연결, `skills-ssot-migrate` 스크립트로 기존 실제 디렉토리를 symlink로 무중단 이전
- **CodeGraph MCP 자동 등록**: 설치 후 `claude mcp add-json`으로 로컬 코드 인텔리전스 MCP 서버를 user scope에 자동 등록(`mcp list` grep으로 중복 방지)
- **보안 가드 hook**: `.hooks/`에 git origin push 차단, 전역 패키지/시스템 명령 차단, `curl|bash` pipe-to-shell 차단 등을 정규식 기반으로 구현하고 Claude/Codex PreToolUse hook으로 연결
- **`~/.claude/settings.json`**: 비밀키 계열 파일(.env/.pem/.key/.ssh 등) Read deny 목록, 부모 디렉토리 Edit/Write 차단, 플러그인 선별 활성화
- **운영 툴**: `dotfiles-doctor`(설치 상태 health check), `mattpocock-skills-sync`(외부 스킬 선별 동기화) 등 사용자 바이너리 제공

### 성숙도 신호
- CI(Docker 기반 Linux 통합 테스트 + macOS 읽기 전용 테스트), `make check`로 로컬 재현, ShellCheck 린트
- 격리된 임시 HOME에서 테스트 실행(실사용 설정 무영향), 템플릿 렌더링/apply/verify 단계별 검증
- 7부작 한국어 문서, 채택한 외부 레포를 커밋 해시로 추적하는 **검증 스냅샷** 운영, SECURITY.md·CODE_OF_CONDUCT.md·Dependabot

### 포트폴리오 피치
> 단순 dotfile 백업이 아니라, chezmoi의 멱등성·실행순서·OS분기를 설계 원칙으로 명문화하고 Docker CI로 검증하는 **프로덕션급 개발 환경 IaC**. 특히 Claude Code·Codex·SuperClaude 등 6종 AI 코딩 에이전트를 실패 격리 방식으로 자동 설치하고 `~/.skills` SSOT를 symlink로 공유하는 점이 AI 워크플로우에 대한 깊은 이해를 보여준다.

---

## base

- **저장소**: `kimchanhyung98/base` (Shell · MIT · ★2 · topics: `ai-template`, `ai-tools`, `boilerplate-template`, `template-project`)
- **한 줄 목적**: (description 없음 — 내용으로 판별) **AI 코딩 에이전트 시대를 겨냥한 신규 프로젝트 부트스트랩 템플릿/보일러플레이트.** Git hook 자동화, 커밋/브랜치 규칙 검증, AI 에이전트 가드레일이 사전 구성된 빈 프로젝트 골격. (`package.json` description: "Base project template with automated Git hooks and commit validation")

### Tech Stack & 주요 도구
- **Husky v9** + Node.js(`.cjs`) 검증 스크립트: `validate-branch.cjs`, `validate-commit.cjs` (pre-commit / commit-msg / pre-push)
- **Conventional Commits 강제**: `type(scope): subject` 패턴, 영문 subject 소문자 시작 강제, merge/revert/initial 예외 처리
- **브랜치 네이밍 강제**: `type/description` 또는 다단계 `type/seg/seg` 패턴, 보호 브랜치(main/master/develop/staging) 예외
- **GitHub Actions**: branch-name-check, semantic PR title check(`amannn/action-semantic-pull-request`), bot 사용자 스킵 처리
- **Makefile**: `make check`(테스트/린트 placeholder), `make init`(.env 검증 → Docker Compose 기동 → 격리된 `node:22-alpine` 컨테이너에서 npm install)

### 아키텍처 / 구조
- dotfiles와 **동일한 거버넌스 골격을 공유**: `.claude/`, `.codex/`, `.hooks/`, `.husky/`, `.github/agents/`, `AGENTS.md`, `SECURITY.md` — 즉 base가 상위 템플릿이고 dotfiles가 이를 기반으로 확장한 구조
- `.github/agents/`에 code-reviewer / documentation / test-specialist 에이전트 정의 포함
- `.github/docs/repository-copilot-guide.md`: GitHub Copilot Coding Agent용 MCP 서버(context7·playwright·sequential-thinking) 설정 가이드

### 주목할 구현 디테일
- **AGENTS.md = LLM 코딩 가드레일**: "Think Before Coding / Simplicity First / Surgical Changes / Goal-Driven Execution / Browser Automation" 5원칙으로 LLM의 과잉구현·범위이탈을 억제 — 도구 비종속(Claude·Codex·Copilot 공통) 행동 규약
- **보안 hook 재사용**: dotfiles와 동일한 `.hooks/` (git push·전역 명령·pipe-to-shell 차단)을 Claude `settings.json`과 Codex `hooks.json` 양쪽 PreToolUse에 연결 — AI 에이전트가 위험 명령을 실행하지 못하게 차단
- **이중 검증 레이어**: 로컬(Husky) + 원격(GitHub Actions)에서 커밋/브랜치/PR 규칙을 동일 정규식으로 이중 강제
- `.skills/sample/SKILL.md`로 프로젝트 스킬의 기대 형태를 예시 제공

### 성숙도 신호
- 일관된 커밋/브랜치/PR 거버넌스, Dependabot, 한국어 기여 가이드 문서, MIT 라이선스
- 다만 `make check`의 test/lint은 placeholder(주석)이고 README는 `# base` 한 줄 — 의도적으로 비어 있는 "골격" 템플릿

### 포트폴리오 피치
> "AI 에이전트와 협업하는 시대의 프로젝트 시작 키트". 커밋/브랜치/PR 규칙을 로컬 Husky와 GitHub Actions로 이중 강제하고, Claude·Codex·Copilot 모두에 동일한 보안 hook과 AGENTS.md 가드레일을 주입한다. dotfiles의 거버넌스 토대가 된 재사용 가능한 보일러플레이트로, "환경을 일관되게 강제하는" 일관된 엔지니어링 철학을 보여준다.

---

## mintlify-docs

- **저장소**: `kimchanhyung98/mintlify-docs` (MDX · MIT · ★0 · topics 없음, description 없음)
- **한 줄 목적**: Mintlify 문서 사이트 **스타터 킷 템플릿**(거의 미수정 상태). Mintlify CLI로 로컬 프리뷰 후 GitHub App으로 자동 배포하는 docs-as-code 셋업.

### Tech Stack & 주요 도구
- **Mintlify** (`docs.json` 스키마, `theme: mint`): MDX + YAML frontmatter 기반 문서 SSG
- **Mintlify CLI** (`mint dev` / `mint update`), GitHub App을 통한 push-to-deploy
- 구성: Guides 탭(getting started·customization·writing content·AI tools), API reference 탭(OpenAPI `openapi.json` + endpoint 예제), reusable snippets

### 아키텍처 / 구조
- `docs.json` 단일 파일로 네비게이션(tabs/groups/pages)·테마·색상·footer·contextual(copy/claude/cursor 등) 정의
- `essentials/`(markdown·code·images·navigation·snippets), `ai-tools/`(cursor·claude-code·windsurf), `api-reference/endpoint/`(get·create·delete·webhook)
- `ai-tools/claude-code.mdx`: 문서 작성 워크플로우용 Claude Code 셋업 + `CLAUDE.md` 작성 가이드 수록

### 주목할 구현 디테일
- **솔직한 평가**: 단일 커밋("Initial commit", 2025-10-30)으로 사실상 Mintlify 공식 스타터 킷 원본. 개인화/실서비스 콘텐츠 커스터마이징 흔적은 거의 없음 → 포트폴리오 비중은 낮고, "Mintlify/docs-as-code 도구 탐색·학습" 정도의 시그널

### 성숙도 신호
- 템플릿 기본 상태(README도 "Mintlify Starter Kit" 원문 유지). 실운영/커스터마이징 근거 부족.

### 포트폴리오 피치
> Mintlify 기반 docs-as-code 파이프라인(MDX + OpenAPI + push-to-deploy)을 탐색한 흔적. 현 상태는 스타터 킷에 가까워 포트폴리오 핵심으로는 약하나, 기술 문서 도구 생태계에 대한 관심을 보여준다.

---

## kimchanhyung98.github.io

- **저장소**: `kimchanhyung98/kimchanhyung98.github.io` (JavaScript(언어 집계상) · 라이선스 없음 · ★0 · topics: `blog`, `pelican`, `python` · homepage: chanhyung.kim)
- **한 줄 목적**: **Pelican + Elegant 테마 + GitHub Pages**로 운영하는 개인 기술 블로그("Chandlery", `chanhyung.kim`). PHP/Laravel·DB·개발 회고 글을 한국어로 발행.

### Tech Stack & 주요 도구
- **Pelican** (Python 정적 사이트 생성기), `markdown` + `markdown-include` + `typogrify`
- **플러그인**: `pelican-seo`(SEO 리포트/인핸서/Open Graph), `pelican-sitemap`(vendored, `plugins/sitemap/`에 테스트 포함된 패키지 형태로 포함)
- **Elegant 테마**(`theme/`에 전체 벤더링, 자체 문서·테스트·릴리스 설정 포함)
- **GitHub Actions 자동 배포**: Pelican 공식 reusable workflow(`getpelican/pelican/.github/workflows/github_pages.yml`)로 main/develop push 시 빌드→Pages 배포 (Python 3.12, `publishconf.py`)

### 아키텍처 / 구조
- `pelicanconf.py`(개발) / `publishconf.py`(프로덕션) 분리, `CONTEXT=production` 환경변수로 SITEURL 분기
- 커스텀 URL 스킴(`ARTICLE_URL = w/{slug}`), `extra/CNAME`·`robots.txt`·`favicon`을 STATIC_PATHS + EXTRA_PATH_METADATA로 루트 배포
- 콘텐츠 카테고리: `laravel/`(lifecycle, Scout 검색, Scramble OpenAPI), `database/`(IP→정수 변환), `misc/`(PHP 개발자 면접 회고, Notion 커스텀 도메인, EICAR 테스트파일) — 약 10편
- `me.md` 프로필 페이지, 메모장 프로젝트 링크(Laravel 한국어 문서 DIY: laravel.chanhyung.kim)

### 주목할 구현 디테일
- **LLM 코드 리뷰 봇 워크플로우**: `.github/workflows/review.yml`에서 `anc95/ChatGPT-CodeReview`(GPT-4o)로 PR 문서 내용 오류를 **한국어 프롬프트**로 자동 리뷰 — 블로그 글 품질 검수를 AI로 자동화
- 프로덕션 빌드 시 SEO 리포트(`SEO_REPORT`)·SEO 인핸서·Open Graph 자동 적용, sitemap 우선순위/변경주기 명시
- `main`에는 개인 문서가, `skeleton` 브랜치에는 재사용용 템플릿이 분리되어 있어 타인이 템플릿만 가져갈 수 있게 배려
- 댓글 시스템 필터(`UTTERANCES_FILTER`, `COMMENTBOX_FILTER`) 설정

### 성숙도 신호
- 2023년부터 운영(저장소 생성 2023-03), 정기적 글 발행, 커스텀 도메인(`chanhyung.kim`) 연결
- 공식 reusable workflow 채택, dev/prod 설정 분리, SEO/sitemap 자동화, Dependabot

### 포트폴리오 피치
> 2023년부터 직접 운영 중인 Pelican 기반 기술 블로그로, PHP/Laravel·DB 주제의 한국어 글을 SEO·sitemap 자동화와 함께 GitHub Pages로 배포한다. 특히 PR마다 GPT-4o가 한국어로 글 오류를 리뷰하는 워크플로우를 붙여 콘텐츠 품질 관리에도 AI를 활용하는 점이 인상적이다.

---

## 요약 표

| 저장소 | 성격 | 핵심 스택 | 포트폴리오 가치 |
|---|---|---|---|
| **dotfiles** | 개발 환경 IaC | chezmoi, Bash/templates, Docker CI, AI 에이전트 자동화 | 높음 — 가장 정교, AI 스택 자동 프로비저닝 |
| **base** | 프로젝트 보일러플레이트 | Husky, GitHub Actions, AGENTS.md, AI 보안 hook | 중상 — 일관된 거버넌스 철학, dotfiles의 토대 |
| **mintlify-docs** | 문서 사이트 템플릿 | Mintlify, MDX, OpenAPI | 낮음 — 거의 스타터 킷 원본 |
| **kimchanhyung98.github.io** | 개인 기술 블로그 | Pelican, GitHub Pages, SEO, GPT 리뷰봇 | 중상 — 장기 운영 + AI 콘텐츠 검수 자동화 |
