# Repository Inventory & 선정 기준

> 목적: "개인 저장소와 조직 저장소를 전부 확인"했다는 근거를 남기고,
> 공개 프로필 README에 포함할 프로젝트와 제외할 프로젝트를 분리한다.
>
> 확인일: 2026-06-30.
> 확인 방식: GitHub connector `_list_repositories(owner=..., page_size=100, include_search_index_status=true)`로
> `kimchanhyung98` 개인 계정과 `letsescape` 조직의 접근 가능 저장소를 조회한 뒤,
> 공개 프로필에 적합한 프로젝트는 내부 구조/코드/워크플로우를 별도 분석해 `01~04` 문서에 정리했다.

## 집계

| owner | 전체 | public | private | archived public | README 반영 후보 |
|---|---:|---:|---:|---:|---:|
| `kimchanhyung98` | 32 | 17 | 15 | 2 | 10 |
| `letsescape` | 21 | 4 | 17 | 0 | 3 |
| 합계 | 53 | 21 | 32 | 2 | 13 |

> "README 반영 후보"는 아래 처리 결과 표에서 처리가 **선정**인 저장소 수다.
> `mintlify-docs`(분석 후 낮은 비중)는 후보 수에 포함하지 않는다.

> 주의: 이 프로필 저장소는 public으로 운영될 가능성이 높다. private 저장소명과 내부 내용은 공개 README 산출물에 쓰지 않는다.
> private 저장소는 수량과 제외 원칙만 남긴다.

## 선정 원칙

- 공개 프로필에 올릴 수 있는 public repository만 최종 README 후보로 사용한다.
- PHP/Laravel, Python, web backend, AI/LLM, 자동화, 개발 도구와 직접 관련된 저장소를 우선한다.
- deprecated/archived/학습용/테스트용/민감한 자동화 성격의 저장소는 후보에서 제외한다.
- private 저장소는 경력/조직 내부 정보가 노출될 수 있으므로 profile README에는 사용하지 않는다.
- 선정된 저장소는 단순 metadata가 아니라 내부 구조, 주요 파일, 테스트/CI, 배포 방식, 성숙도 신호를 확인한 뒤 pitch를 작성한다.

## public repository 처리 결과

| repository | 상태 | 처리 | 근거 문서 / 제외 사유 |
|---|---|---|---|
| `kimchanhyung98/laravel-starter-kit` | public | 선정 | `01-backend.md` — Laravel API boilerplate, 인증/검색/OpenAPI/CI/CD |
| `kimchanhyung98/laravel-maker` | public | 선정 | `01-backend.md` — Packagist generator package |
| `letsescape/laravel-docs` | public | 선정 | `01-backend.md` — AI 번역 동기화 파이프라인 |
| `kimchanhyung98/agentic-workflows` | public | 선정 | `02-ai-automation.md` — agentic AI 지식 베이스 |
| `kimchanhyung98/bunjang-ai-toolkit` | public | 선정 | `02-ai-automation.md` — Claude/Codex plugin, capability safety model |
| `kimchanhyung98/TLDL` | public | 선정 | `02-ai-automation.md` — OpenAI multimodal lecture pipeline |
| `letsescape/shop-clone-n8n` | public | 선정 | `02-ai-automation.md` — n8n + OpenAI CS automation workflow |
| `kimchanhyung98/dotfiles` | public | 선정 | `03-infra-tools.md` — chezmoi 기반 개발 환경 IaC |
| `kimchanhyung98/base` | public | 선정 | `03-infra-tools.md` — AI coding agent 시대의 project template |
| `kimchanhyung98/mintlify-docs` | public | 분석 후 낮은 비중 | `03-infra-tools.md` — starter kit 성격이 강해 최종 README에는 미사용 |
| `kimchanhyung98/kimchanhyung98.github.io` | public | 선정 | `03-infra-tools.md` — Pelican blog + GitHub Pages + AI review workflow |
| `kimchanhyung98/turtlemeck` | public | 선정 | `04-apps-frontend.md` — Swift/Vision native macOS posture app |
| `kimchanhyung98/hakko-finder` | public | 선정 | `04-apps-frontend.md` — SvelteKit 실서비스 앱 |
| `letsescape/developers-strava-demo` | public | 선정 | `04-apps-frontend.md` — React docs-as-code demo, deprecated로 낮은 비중 |
| `kimchanhyung98/docs` | public | 제외 | legacy/docs 성격. 현재 프로필에서는 `letsescape/laravel-docs`가 더 강한 신호 |
| `kimchanhyung98/kimchanhyung98` | public | 제외 | 현재 profile repository 자체 |
| `kimchanhyung98/eicar-testfile` | public | 제외 | 보안 테스트 파일 성격의 narrow utility |
| `kimchanhyung98/laravel-docs-source` | public archived | 제외 | archived source mirror. successor인 `letsescape/laravel-docs` 사용 |
| `kimchanhyung98/dotfiles.deprecated` | public archived | 제외 | archived predecessor. successor인 `dotfiles` 사용 |
| `kimchanhyung98/purchase-dhlottery` | public | 제외 | 개인 자동화 성격이 강하고 공개 프로필 핵심 신호와 거리가 있음 |
| `letsescape/.github` | public | 제외 | 조직 profile/config repository |

## private repository 처리

| owner | private 수 | 처리 |
|---|---:|---|
| `kimchanhyung98` | 15 | 내부/학습/legacy/과제/실험 성격으로 public profile README에는 미사용 |
| `letsescape` | 17 | 조직 내부/비공개 프로젝트 성격으로 public profile README에는 미사용 |

private 저장소는 실제 존재와 개수만 확인했다. 공개 산출물에는 저장소명, 내부 구조, 코드 내용을 적지 않는다.

## README에 반영할 수 있는 핵심 신호

- **Backend**: `laravel-starter-kit`, `laravel-maker`, `laravel-docs`
- **AI / automation**: `laravel-docs`, `agentic-workflows`, `bunjang-ai-toolkit`, `TLDL`, `shop-clone-n8n`
- **Infra / tooling**: `dotfiles`, `base`, `kimchanhyung98.github.io`
- **Apps / frontend**: `turtlemeck`, `hakko-finder`, `developers-strava-demo`

통합된 최종 후보(`docs/plan/01-compact-profile.md`, `docs/plan/02-visual-profile.md`)에서는 public profile에 가장 적합한 4~6개를 우선 노출한다:
`laravel-starter-kit`, `laravel-docs`, `agentic-workflows`, `bunjang-ai-toolkit`, `laravel-maker`, `dotfiles`.

AI-forward 변형이 필요하면 `TLDL`, `shop-clone-n8n` 같은 AI/automation 후보를 추가로 검토할 수 있다. 최종 루트 `README.md`에 적용할 때는 위 후보 전체에서 3~6개를 다시 골라, 한 파일 안에서는 동일한 선정 기준을 유지한다.
