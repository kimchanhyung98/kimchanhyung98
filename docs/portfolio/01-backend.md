# Backend Portfolio (PHP / Laravel)

> kimchanhyung98 의 PHP/Laravel 백엔드 관련 repository 정리. 각 repo의 실제 내부 구조를 inspect 하여 작성했습니다.
> 전체 저장소 inventory와 선정/제외 기준은 [`00-inventory.md`](00-inventory.md)를 기준으로 합니다.

---

## laravel-starter-kit

PHP / 7★ / topics: `boilerplate`, `claude`, `ddd`, `laravel`, `template`

### 한 줄 목적
User / Post / Comment / Like 최소 기능을 갖춘 Laravel API boilerplate. 새 프로젝트 시작 시 인증·검색·소셜로그인·API 문서·배포 파이프라인을 매번 다시 세팅하는 비용을 제거합니다.

### Tech Stack & 주요 의존성
- **Runtime**: PHP 8.2/8.3, Laravel `v11.54` (composer.lock 기준 — README/composer.json은 11.x, GitHub description은 "Laravel 12 Boilerplate"로 표기되어 있어 description이 다소 앞서감)
- **인증**: `laravel/sanctum` (토큰 기반 API 인증), `laravel/socialite` + `socialiteproviders/apple`, `socialiteproviders/kakao` (Apple / Kakao 소셜 로그인)
- **검색**: `laravel/scout` + `algolia/algoliasearch-client-php` (Post full-text 검색)
- **인프라**: `predis/predis` (Redis), `league/flysystem-aws-s3-v3` (S3)
- **개발/품질**: `dedoc/scramble` (OpenAPI/Swagger 자동 생성), `laravel-shift/blueprint` (코드 스캐폴딩), `larastan/larastan` (PHPStan), `laravel/pint`, `laravel/sail`, PHPUnit 11
- **dogfooding**: 본인이 만든 `kimchanhyung98/laravel-maker`를 dev 의존성으로 사용

### 아키텍처 / 구조
- **Single Action Controller 패턴**: 모든 컨트롤러가 `__invoke()` 단일 메서드 (`PostStoreController`, `SignInController` 등). 도메인별 폴더(`Comment/`, `Like/`, `Post/`, `User/`)로 분리.
- **계층 분리**: `Http/Requests`(FormRequest 검증), `Http/Resources`(API Resource 변환), `Policies`(`PostPolicy`, `CommentPolicy` 인가), `Models`(소셜 provider는 `Models/User/UserApple`, `UserKakao`로 분리).
- **route 그룹화**: `routes/api.php`에서 prefix + `auth:sanctum` 미들웨어 그룹으로 공개/인증 엔드포인트 구분.
- 전 도메인에 Factory + Seeder 구비, `PostSearchSeeder`로 Scout 색인용 시드 별도 운영.

### 쇼케이스할 만한 구현 디테일
- **스팸/연타 방지 로직**: `PostStoreController::checkSpamming()` — 동일 유저가 30초 내 5건 초과 작성 시 `429 Too Many Requests` 반환.
- **OpenAPI 자동 문서화**: Scramble로 `/docs/api` 경로에서 Swagger UI 제공 (별도 어노테이션 작성 최소화).
- **다국어(i18n)**: `lang/en`, `lang/ko` validation/auth 메시지 + 응답 메시지(`__('post.store')`)까지 번역 키 사용.
- **공통 응답 규격**: `MessageResource`, `AccessTokenResource` 등으로 응답 포맷 표준화, `ErrorController`로 에러 응답 일원화.

### 성숙도 신호
- **CI matrix**: `run-tests.yml` — `ubuntu-latest` + `macos-latest` × PHP `8.2`/`8.3` 매트릭스, 별도 `phpstan.yml`, `pint.yml` 워크플로우.
- **자동화**: dependabot + `dependabot-auto-merge.yml`.
- **CD**: `production.workflow.yml` — `v*.*.*` 태그 push 시 AWS ECR 빌드/푸시 → Elastic Beanstalk 배포.
- **테스트**: 엔드포인트별 Feature 테스트 17종(`tests/Feature/...`) + 검색 전용 테스트(`PostIndexSearchTest`).
- **컨테이너화**: `Dockerfile`(php8.3-fpm), nginx/supervisor/php.ini 포함한 `docker/` 디렉터리, `docker-compose.yml`, EB용 `Dockerrun.aws.json`.
- **릴리스**: `v0.0.1` ~ `v0.3.0` 태그 운영.

### Portfolio Pitch
실무에서 반복되는 인증·소셜로그인·full-text 검색·OpenAPI 문서·AWS 배포까지 한 번에 묶은 Laravel API 템플릿으로, Single Action Controller + 도메인별 계층 분리로 확장성을 확보했습니다. CI 매트릭스(2 OS × 2 PHP 버전)와 태그 기반 ECR/EB 배포 파이프라인까지 갖춰 "복붙 후 바로 운영 가능한" 수준을 지향합니다.

---

## laravel-maker

PHP / 2★ / MIT / Packagist 배포

### 한 줄 목적
`php artisan make:action`, `php artisan make:service` 두 개의 artisan 커맨드를 추가해 service-layer 아키텍처용 Action / Service 클래스를 스캐폴딩하는 Laravel composer 패키지. Laravel 기본 generator에 없는 계층을 표준화된 방식으로 생성합니다.

### Tech Stack & 주요 의존성
- PHP 8.1+, `spatie/laravel-package-tools` (패키지 부트스트랩)
- 개발: Pest(+ arch/laravel 플러그인), `larastan/larastan`, `laravel/pint`, `orchestra/testbench`, `phpstan` 확장군

### 아키텍처 / 구조
- **상속 기반 generator 설계**: `MakeCommand`가 Laravel의 `Illuminate\Console\GeneratorCommand`를 확장하고, stub 경로와 namespace를 **config에서 조회**하도록 `getStub()` / `getDefaultNamespace()`만 오버라이드.
- `ServiceCommand`, `ActionCommand`는 `$type`, `$signature`만 지정하는 얇은 서브클래스 → DRY.
- `config/maker.php`가 `action → App\Actions`, `service → App\Services` 매핑과 stub 경로를 정의 → 사용자가 namespace/stub를 자유롭게 override 가능.
- `MakerServiceProvider`(spatie PackageServiceProvider)에서 config 파일 + 두 커맨드를 등록.

### 쇼케이스할 만한 구현 디테일
- **확장성 있는 설계**: 새 generator 추가 시 `MakeCommand` 상속 + config 한 줄 추가만으로 끝나는 구조.
- **config 기반 커스터마이즈**: stub 파일과 namespace를 사용자 프로젝트에서 publish/override 가능.
- 생성되는 Action stub은 `execute()` 규약, Service stub은 `doSomething()` 골격을 제공해 팀 컨벤션 강제.

### 성숙도 신호
- **Packagist 정식 배포** (README에 version / downloads / tests 뱃지).
- **CI 4종**: `run-tests.yml`, `phpstan.yml`, `fix-php-code-style-issues.yml`(자동 코드 스타일 수정), `update-changelog.yml`(체인지로그 자동화).
- Pest 기반 테스트(`MakeTest`)로 두 커맨드가 실제 파일을 생성하고 exit code 0을 반환하는지 검증.
- spatie package-skeleton 기반 + `configure.php` 부트스트랩 스크립트, `CHANGELOG.md`, MIT 라이선스.
- 릴리스 `v0.1.0`, `v0.1.1`.

### Portfolio Pitch
Laravel 기본 generator를 깔끔하게 확장해 service/action 계층 스캐폴딩을 표준화한 Packagist 배포 패키지로, config 기반 namespace/stub override 설계로 어떤 팀 컨벤션에도 맞출 수 있습니다. 본인의 `laravel-starter-kit`에서 직접 사용(dogfooding)하며, 테스트·정적분석·코드스타일·체인지로그 자동화 CI를 모두 갖춘 "라이브러리 메인테이닝" 역량을 보여줍니다.

---

## laravel-docs

Python (+ TypeScript) / 5★ / MIT / topics: `docs`, `docusaurus`, `laravel`, `laravelkr`
(repo는 `letsescape` org 소속이나 `package.json`/`composer` author는 kimchanhyung98 — 본인 프로젝트)

### 한 줄 목적
Laravel 공식 문서를 한국어(및 일본어)로 번역해 Docusaurus + GitHub Pages로 배포(`laravel.chanhyung.kim`)하는 사이트. 핵심은 **AI 기반 자동 번역 동기화 파이프라인**으로, 원문이 갱신될 때마다 사람이 수동 번역하던 비용을 제거합니다.

### Tech Stack & 주요 의존성
- **번역 엔진**: Python 3.14 + `uv` + `openai` SDK (`translation-sync/` 패키지)
- **사이트**: Docusaurus 3 + React 19 + TypeScript 6, 버전드 문서(master, 13.x ~ 8.x)
- **테스트/품질**: Playwright(e2e), husky(commit-msg/pre-commit/pre-push), Docker(사이트용 + `Dockerfile.translate`)

### 아키텍처 / 구조
`translation-sync/` Python 패키지가 명확한 단계별 파이프라인으로 구성 (`main.py`가 오케스트레이션):

`source/upstream`(공식 원문 fetch) → `diff`(변경 감지) → `preprocessing` → `translation`(provider 호출) → `postprocessing` + `repair` → `verification`(검증 게이트) → `sidebar` 동기화 → 출력(ko: `versioned_docs`, ja: `i18n/ja`)

- **Provider 추상화**: `runtime/config.py`에서 `openai` | `azure` | `cli` 3종 provider를 env 기반으로 검증/선택 (로컬 점검은 CLI provider로 가능).
- **모듈 분리**: `preprocessing`, `translation`, `postprocessing`, `repair`, `verification`, `annotation`, `sidebar` 각각 독립 패키지 + 테스트.

### 쇼케이스할 만한 구현 디테일
- **증분(diff) 번역**: 전체 재번역이 아니라 변경된 hunk/segment 단위로만 번역(`patch.py`, `_translate_segment`). 신규 문서는 chunk 분할 번역.
- **코드블록 보호 chunking**: 라인 수(`MAX_CHUNK_LINES=400`) 기준 분할하되 fenced code block 중간은 끊지 않음.
- **검증 게이트 + 자가 복구**: `verify.py`가 번역 결과의 링크 타깃/라벨/heading/코드블록이 원문과 일치하는지 검사하고, 위반 시 `repair.repair_preserved_markup()`·list marker 복원·blockquote 복원으로 자동 교정 후 여러 후보 중 위반 최소 버전 선택.
- **원문 주석 병기**: 번역된 heading/문단 위에 영어 원문을 한 줄 HTML 주석으로 병기(추후 재동기화 시 diff 기준 제공).
- **재시도 로직**: provider 호출 `MAX_ATTEMPTS=3`, `RETRY_DELAY_SECONDS=300`, 미완료 시 `IncompleteTranslation` 예외.
- **AI 개발 거버넌스 셋업(부가)**: `.claude/` hookify 규칙(테스트 강제·docs 동기화·보안 경고), `.hooks/` 가드레일 셸 스크립트(의존성 폴더 편집 차단, origin push 차단, pipe-to-shell 차단, 글로벌 설치 차단), `.github/agents/`(code-reviewer/documentation/test-specialist), `AGENTS.md` LLM 코딩 가이드라인.

### 성숙도 신호
- **번역 자동화 CI**: `sync-translation.yml` — 2일마다 cron(`0 13 */2 * *`) 또는 수동 실행, `uv sync --frozen` → pytest → `python main.py --fail-fast` 실행 후 변경분을 PR로 생성. `--version`/`--doc` 필터 입력 지원.
- **테스트**: Python 단위 테스트 12개 파일(pipeline 단계별), Playwright e2e 7 spec(homepage/nav/dark-mode/seo/footer/docs-rendering/build).
- **CI/CD**: GitHub Pages 배포(`deploy.yml`), `branch-name-check.yml`, `pr-title-check.yml`, dependabot, husky 훅(브랜치/커밋 메시지 검증 cjs 포함).
- **버전 지원**: master, 13.x, 12.x, 11.x, 10.x, 9.x, 8.x. 커스텀 도메인(`CNAME`).
- **릴리스**: `v0.1.0`, `v0.2.0`, `v1.0.0`.

### Portfolio Pitch
LLM(OpenAI/Azure)을 활용해 Laravel 공식 문서를 diff 단위로 증분 번역하고, 링크·heading·코드블록 무결성을 자동 검증/복구하는 production급 번역 동기화 파이프라인을 직접 설계했습니다. 단계별로 모듈화된 Python 패키지 + 12개 테스트 + 2일 주기 cron 자동화 + Docusaurus 멀티버전/멀티로케일 배포까지, "AI를 실제 운영 워크플로우에 녹여낸" 백엔드+자동화 엔지니어링 사례입니다.
