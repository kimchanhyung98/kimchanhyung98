# AI / Automation 그룹 포트폴리오

> kimchanhyung98 의 AI / 자동화 관련 저장소 4종 분석. 각 저장소의 목적, 기술 스택, 아키텍처, 주목할 구현, 성숙도 신호, 포트폴리오 피치를 정리한다.
> 전체 저장소 inventory와 선정/제외 기준은 [`00-inventory.md`](00-inventory.md)를 기준으로 한다.

---

## agentic-workflows

- **한 줄 목적**: AI 에이전트 시스템의 설계 패턴 / 워크플로우 / 실제 프로덕션 사례를 한국어로 체계화한 리서치 지식 베이스. "에이전틱 AI를 어떻게 설계하고 운영하는가"에 대한 흩어진 1차 자료(Anthropic, Google Cloud, LangChain, Sakana AI 등)를 구조화된 비교 문서로 정리하는 문제를 해결한다.
- **기술 스택**: 문서 중심(Markdown 123개 파일) + 자체 개발 인프라(Shell, JavaScript, Makefile). 언어 비중 Shell 3.5K / Makefile 2.5K / JavaScript 2.1K.
- **다루는 AI/LLM 주제**: Anthropic Effective Agents 6패턴(프롬프트 체이닝, 라우팅, 병렬화, 오케스트레이터-워커, 평가자-최적화자, 자율 에이전트), Google Cloud 12 설계 패턴, A2A(Agent2Agent) 프로토콜, LangGraph 기반 Open SWE, MCP 서버 생태계(Pinterest), 자기개선 루프(Meta HyperAgents, karpathy autoresearch), End-to-End 연구 자동화(Sakana AI Scientist), Stripe/Coinbase 사내 에이전트 사례 등 20개 토픽.
- **아키텍처 / 구조**: 토픽별 디렉토리(`effective-agents/`, `design-pattern/`, `a2a/`, `open-swe/` 등 20개)로 분리, 각 디렉토리는 `00-diagram.md`(Mermaid 다이어그램) → `01~NN` 분석 문서 → `README.md` 인덱스의 일관된 패턴을 따름. 최상위 README가 "설계 패턴 / 프로덕션 사례 / 도구·프레임워크 / 자율 개선 루프 / 연구 자동화" 5개 카테고리로 큐레이션.
- **주목할 구현 / 특징**:
  - 단순 문서 모음이 아니라 **에이전틱 개발 인프라를 저장소 자체에 갖춤**: `.claude/skills/`(humanizer-ko, humanizer-en, web-fetch 스킬), `.github/agents/`(code-reviewer, documentation, test-specialist 에이전트 정의), `.codex/config.toml`, `AGENTS.md`/`CLAUDE.md` 행동 가이드라인.
  - 모든 분석 문서가 Mermaid 다이어그램 + 패턴 선택 가이드(flowchart) + 비교표 형식으로 작성돼 깊이 있는 큐레이션 품질을 보여줌.
  - "Workflows vs Agents" 구분, "복잡성은 필요할 때만 추가" 같은 원전 핵심 메시지를 정확히 요약.
- **성숙도 신호**: husky pre-commit/pre-push/commit-msg 훅 + 브랜치/커밋 검증 스크립트(`validate-branch.cjs`, `validate-commit.cjs`), GitHub Actions 2종(branch-name-check, pr-title-check), dependabot, PR 템플릿, CODE_OF_CONDUCT, MIT 라이선스. 테스트 코드는 없음(문서 저장소 특성상). 5★, 1 fork.
- **Stars / Topics**: 5★ / topics 없음 / 언어 Shell.
- **포트폴리오 피치**: 최신 에이전틱 AI 설계 패턴과 빅테크 프로덕션 사례를 직접 읽고 Mermaid 다이어그램과 비교표로 재구성한 20개 토픽·93개 문서 규모의 한국어 지식 베이스(저장소 전체 Markdown은 초안·설정 포함 123개). 문서 저장소에 husky 훅·GitHub Actions·자체 Claude/Codex 에이전트 정의까지 적용해 "리서치를 엔지니어링 워크플로로 운영하는" 역량을 보여준다.

---

## bunjang-ai-toolkit

- **한 줄 목적**: 번개장터(중고거래 플랫폼)를 Claude / Codex 같은 AI 에이전트로 운영하기 위한 플러그인. 시세 조회·매물 검색·채팅·찜·판매글 초안 작성을 자연어로 처리하되, 외부 `bunjang-cli`를 **안전하게** 감싸는 문제를 해결한다.
- **기술 스택**: Node.js(ESM, `>=20`), 의존성은 `bunjang-cli@0.2.1` 단 하나. 테스트는 내장 `node:test`. macOS 전용. JavaScript 59K / Shell 8K.
- **AI 통합 방식**: Claude Code 플러그인(`.claude-plugin/`) + Codex 플러그인(`.codex-plugin/`) 메타데이터와 Skill(`skills/bunjang/SKILL.md`)을 제공. AI 에이전트가 자연어 요청을 capability로 라우팅하고, 래퍼가 실제 CLI를 실행하는 구조. `agent-search-rank`(검색+상세조회+후보 순위화) 같은 에이전트 전용 capability 포함.
- **아키텍처 / 구조**:
  - `src/config.js`: 18개 capability를 ALLOW/DENY 실행 모드와 함께 등록한 **capability registry**. 로그인 필요 capability 목록(POLICY)을 별도 정의.
  - `src/cli.js`: capability → CLI 인자 빌더, `--json` 출력 파싱, `spawn` 기반 실행 + 60초 타임아웃 + SIGTERM→SIGKILL grace 처리, 로그인 사전 확인(`auth.status`), `executed`/`login_required`/`manual_only` 상태 반환.
  - `src/index.js`: CLI 진입점(capabilityId + JSON 파라미터).
  - `skills/bunjang/`: 공개 진입점 1개(`bunjang`) + `references/`(price/sales/marketplace/routing/browser) 내부 실행 지침, `docs/`(capability-registry, execution-contract, scenario-playbooks).
- **주목할 구현 / 특징 (안전 설계가 핵심)**:
  - **되돌릴 수 없는 행동을 코드 레벨에서 차단**: `auth.login`, `purchase.start`, `purchase.confirm`, `account.settings.update`를 DENY(manual-only)로 고정. 판매글은 "초안 입력까지만" 자동화하고 `등록하기` 클릭은 사용자 몫.
  - SKILL.md의 "하드 스톱" 규정: 구매 확정/계정 변경 금지, 사용자 사진·로그인·계정정보를 제3자 OCR/이미지호스팅/클라우드에 업로드 금지.
  - `.hooks/`에 의존성 폴더 편집 차단, git origin push 차단, 전역 패키지 설치 차단, pipe-to-shell 차단 등 에이전트 가드레일 셸 훅 6종.
- **성숙도 신호**: `node:test` 기반 테스트 3파일(약 27개 케이스) — capability 허용/거부 검증, 설치기가 비허용 원격 소스를 거부하는지 검증, 패키지 메타데이터 검증까지 포함. SemVer(v0.4.0), LICENSE(MIT), SECURITY.md, CODE_OF_CONDUCT. GitHub Actions는 없음.
- **Stars / Topics**: 1★ / topics: bunjang, bunjang-ai, bunjang-plugin, claude-plugins, codex-plugins.
- **포트폴리오 피치**: 실제 중고거래 플랫폼을 AI 에이전트가 조작하게 만들면서, capability registry + ALLOW/DENY 실행 모드 + 로그인 사전확인 + 셸 가드레일 훅으로 "되돌릴 수 없는 행동은 사람만"이라는 안전 경계를 코드로 강제한 Claude/Codex 플러그인. AI 에이전트 도구 설계에서 가장 중요한 권한·안전 모델을 구현 수준으로 보여준다.

---

## TLDL (Too Long; Didn't Listen)

- **한 줄 목적**: 강의 녹음·강의자료(PDF/이미지)를 OpenAI API로 받아 받아쓰기·요약·핵심정보(시험/과제 일정 등) 추출까지 자동화하는 멀티모달 파이프라인. "강의를 다 들을 시간이 없다"는 문제를 해결.
- **기술 스택**: Python 3, `openai>=1.0`, python-dotenv, PyPDF2 + pdf2image + Pillow(PDF→이미지), markdown, requests. Docker 기반 실행(ffmpeg, poppler-utils, PyTorch CPU, OpenAI Whisper git 설치). Python 51K / Shell 2.8K.
- **사용 AI/LLM**: OpenAI 3종 모델을 역할별로 분리 — `whisper-1`(오디오 받아쓰기, text + SRT 동시 생성), `gpt-4o`(VISION_MODEL, 강의 슬라이드/이미지 분석), `o1`(SUMMARY_MODEL, 요약 + 핵심 추출). 전부 `.env`로 모델 교체 가능.
- **아키텍처 / 구조**: 계층형 파이프라인. `main.py`(argparse, `--mode audio|documents|all`) → `ContentProcessor` → `AudioProcessor`(transcribe → 핵심추출 → 요약 → 저장) / `DocumentProcessor`(PDF는 페이지를 이미지로 변환 후 vision 분석, 이미지는 직접 vision 분석 → `ContentIntegrator`로 페이지별 핵심내용 통합 → Markdown 산출). `services/` 계층(audio/document/image/text)과 `processors/`·`utils/`(file_handler, integrator) 분리. 입력 `data/` → 출력 `outputs/` 볼륨 마운트.
- **주목할 구현 / 특징**:
  - **멀티모달 + 모델 역할 분리**: Whisper(음성) → GPT-4o(시각) → o1(추론/요약)을 단계별로 조합. 이미지 분석은 base64 인코딩 후 vision API 호출, 결과를 다시 o1으로 핵심추출/요약하는 2단 처리.
  - **학생 친화적 프롬프트 엔지니어링**: 단순 요약이 아니라 "시험 날짜·과제 기한·교수 강조 개념·출석 정보"를 항목별로 추출하고 정보 없으면 '해당 정보 없음' 표기, 원문 표현·시간 정보 보존을 명시하는 한국어 프롬프트(`prompts.py`).
  - **운영 친화 Docker**: 비루트 사용자(`appuser`), 슬림 베이스, 볼륨 마운트, `run.sh`가 입력 파일 유형(오디오/문서)을 자동 감지해 처리 모드를 결정하고 컨테이너 빌드·실행·정리까지 수행.
- **성숙도 신호**: 명확한 패키지 구조와 Docker화는 우수하나, 자동화 테스트·CI 없음. `integrate_content()`는 "future update" placeholder로 미구현(RULES상 미완 함수에 해당). `services/`와 루트의 `audio/`·`text/`·`image/`·`document/`가 중복 존재(레거시 잔재로 보임). 라이선스 없음. 비교적 초기/개인 프로젝트(2025-04).
- **Stars / Topics**: 2★ / topics 없음 / 언어 Python.
- **포트폴리오 피치**: Whisper(음성)·GPT-4o(시각)·o1(요약) 세 모델을 역할별로 조합한 멀티모달 강의 처리 파이프라인으로, 받아쓰기부터 시험·과제 일정 추출까지 자동화한다. Docker로 패키징하고 입력 유형을 자동 감지해 실행하는 실용적인 LLM 애플리케이션.

---

## shop-clone-n8n (letsescape/shop-clone-n8n)

- **한 줄 목적**: n8n 워크플로우로 이커머스 고객 문의를 자동 분류·번역·로깅하고 가이드 기반 답변 초안 생성 후 국가별 담당자에게 자동 발송하는 CS 자동화. 다국어·대량 문의 처리 부담을 해결.
- **기술 스택**: n8n(`n8nio/n8n` 이미지, compose에는 태그 미고정, Docker Compose), OpenAI(`@n8n/n8n-nodes-langchain.openAi` 노드, 모델 `gpt-5-mini`), Google Translate / Google Sheets 노드, n8n Code(JS) 노드. 저장소 자체는 Shell/Makefile/JS 기반 프로젝트 템플릿. Shell 4.3K / Makefile 2.1K / JS 2K.
- **사용 AI/LLM**: 워크플로 내 AI Agent 노드 4개 — 중요도(level) 판정, 내용 요약(40자), 번역(긴 문의), 답변 초안 생성. 모두 OpenAI `gpt-5-mini`. API 실패 시 최대 3회 재시도(1초 간격).
- **아키텍처 / 구조 (`inquiry.json`, 19노드 워크플로우)**:
  - **수신·정규화**: Webhook → Set(user/content/type/is_repeat/language 정규화).
  - **3-Track 병렬 분석**: (A) Switch로 결제·구독·반복문의는 규칙으로 `critical` 강제 / 그 외는 AI Agent가 level 판정, (B) AI Agent 요약, (C) 문의 길이 ≤200자면 Google Translate, >200자면 OpenAI 번역 — **비용 최적화 분기**.
  - **병합·로깅**: Merge → Google Sheets 기록.
  - **가이드 기반 답변(RAG 유사 패턴)**: 문의 `type`과 동일한 파일명(`guides/{type}.md`, 8종: payment/account/sales/marketing/subscription/invoice/technical/other)을 Read File로 로드해 AI Agent에 컨텍스트로 제공 → 답변 초안 생성.
  - **국가 라우팅**: Code 노드가 언어 코드 → 30개국 담당자 이메일 매핑(미지원 언어는 Global 기본값) → Email 발송.
- **주목할 구현 / 특징**:
  - **규칙 + LLM 하이브리드**: 결제/구독/반복 문의는 결정적 규칙으로 critical 고정, 모호한 건만 LLM 판정 → 신뢰성과 비용 균형.
  - **길이 기반 번역 라우팅**: 짧은 문의는 저렴한 Google Translate, 긴 문의는 LLM으로 분기해 비용·품질 트레이드오프 처리.
  - **유형별 가이드 문서를 동적 로드해 답변 컨텍스트로 주입**하는 경량 RAG 패턴. 유저 국가와 문의 언어가 다를 수 있음을 명시적으로 처리.
  - Makefile로 환경 부트스트랩(`init`: .env/Docker/도커컴포즈 점검 → 컨테이너 기동 → 격리 컨테이너에서 npm install), GitHub spec-kit(`speckit`) 연동.
- **성숙도 신호**: 워크플로 설계 문서(`workflow.md`)에 Mermaid 플로우차트와 단계별 상세 스펙이 충실. husky 훅 + GitHub Actions(branch/PR 검증), SECURITY.md, MIT, dependabot, PR 템플릿 등 템플릿 수준 정비. 단, `make check`는 테스트/린트 자리표시자만 있음. 테스트 코드 없음. 보안 주의: 데모용 테스트 계정/키만 포함한다고 README 명시(실제 자격증명 커밋 금지 원칙 안내). 1★.
- **Stars / Topics**: 1★ / topics: e-commerce, n8n, n8n-workflow, vibe-coding (협업 저장소 letsescape org).
- **포트폴리오 피치**: 19개 노드의 n8n 워크플로우로 고객 문의를 3-track 병렬 분석(규칙+LLM 하이브리드 분류, 요약, 길이별 번역 라우팅)하고, 문의 유형별 가이드 문서를 동적 주입해 답변 초안을 생성한 뒤 30개국 담당자에게 자동 발송하는 실전형 CS 자동화. 비용·신뢰성 트레이드오프를 의식한 LLM 오케스트레이션 설계가 돋보인다.

---

### 그룹 공통 관찰

- 4개 모두 **AI 에이전트/LLM을 "도구를 안전하게 오케스트레이션"하는 관점**으로 접근한다(bunjang의 ALLOW/DENY, shop-clone의 규칙+LLM 하이브리드, TLDL의 모델 역할 분리, agentic-workflows의 패턴 큐레이션).
- 저장소 운영 인프라(husky 훅, GitHub Actions 브랜치/PR 검증, dependabot, SECURITY/CODE_OF_CONDUCT, 자체 Claude/Codex 에이전트·스킬 정의)가 여러 저장소에 일관되게 적용돼 개인 프로젝트 수준을 넘는 엔지니어링 규율을 보여준다.
- 테스트 성숙도는 bunjang-ai-toolkit(node:test 27 케이스)이 가장 높고, TLDL·shop-clone은 테스트/CI 미비.
