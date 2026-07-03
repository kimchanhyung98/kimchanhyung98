# README 위젯 신뢰성 & 안정적 대안 (2026)

> 조사일: 2026-06-30 · 목적: 프로필 README에서 이미지가 깨지지 않도록 신뢰성 높은 위젯/대안을 선정
>
> 핵심 문제: 공개 인스턴스 `github-readme-stats.vercel.app` 가 직접 요청 시 503(rate-limit/overload, 일부 시점에는 `DEPLOYMENT_PAUSED`)을 반환. 최종 README에서 무엇을 신뢰할지 결정 필요.

---

## github-readme-stats 신뢰성 & self-host

### 공개 Vercel 인스턴스는 신뢰할 수 없다 (확인됨)

- 공개 인스턴스(`github-readme-stats.vercel.app/api`)는 "best-effort" 수준으로, rate limit과 트래픽 급증에 취약하다.
- 2026년 1월 기준 공개 배포가 **503 SERVICE_UNAVAILABLE / `DEPLOYMENT_PAUSED` ("This Deployment is paused by the owner.")** 를 반환한 사례가 보고됨 (Issue #4737).
- Vercel 무료 티어 rate limiting 때문에 다수 사용자의 카드가 깨짐 (Issue #4431, #4662, #4680).
- 업스트림 메인테이너 측에서도 **Vercel 호스팅 deprecate 논의**가 진행 중 (Issue #4748, 2026-01-18 오픈). 권고 방향은 "GitHub Actions로 SVG를 레포에 직접 생성"하는 쪽으로 이동.

결론: **공개 인스턴스를 프로필의 핵심 비주얼에 직접 박아두면 안 된다.** 깨질 것을 전제로 설계해야 한다.

### 권장 해결책 1 — Self-host (fork + Vercel 배포)

자기 PAT를 쓰므로 rate-limit을 피해 가장 안정적. 고수준 절차:

1. **Fork**: `https://github.com/anuraghazra/github-readme-stats` 를 본인 계정으로 fork.
2. **PAT 발급**: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → *Generate new token (classic)*. (fine-grained 토큰도 가능. 공개 레포 stats만 필요하면 최소 권한으로.)
3. **Vercel 배포**: `https://vercel.com` 에 GitHub 계정으로 로그인 → fork한 repo를 import → 환경변수 **`PAT_1`** 에 발급한 토큰을 등록.
4. **무료 티어 주의**: `vercel.json` 의 `maxDuration` 을 `10` 으로 설정.
5. **재배포**: 환경변수 변경 후에는 반드시 redeploy 해야 적용됨 (기존 배포에는 자동 반영 안 됨).
6. **URL 교체**: README에서 `github-readme-stats.vercel.app` 대신 **`your-instance.vercel.app`** 로 변경.
7. **유지보수**: GitHub의 *Sync fork* 버튼으로 업스트림과 동기화.

> 참고: Cloudflare Workers / Docker(`utkuozdemir/github-readme-stats-selfhosted`) 등으로도 self-host 가능. 핵심은 "내 토큰으로 내 인스턴스"라는 점.

### 권장 해결책 2 — Action으로 SVG 생성 후 커밋 (더 강력)

self-host도 결국 런타임 의존이 남는다. 더 견고한 방법은 **GitHub Actions가 SVG를 만들어 프로필 레포에 커밋**하는 것. 이러면 README는 외부 엔드포인트가 아니라 레포 내 정적 파일을 가리키므로 제3자 다운타임의 영향을 전혀 받지 않는다 (아래 "다운타임에 강한 대안" 참고).

### GitHub Camo 이미지 프록시 캐싱 동작 (카드가 stale/깨져 보이는 이유)

- GitHub은 README의 외부 이미지를 전부 **Camo**(`camo.githubusercontent.com`) 프록시로 다시 서빙한다 (HTTPS 보장 + 추적 차단 목적).
- **TTL**: Camo는 원본 서버의 `Cache-Control` 헤더를 존중한다.
  - 헤더가 없거나 길면 기본적으로 **`max-age=2678400` (약 31일)** 까지 공격적으로 캐싱.
  - 원본이 `no-cache/no-store/max-age=0` 등을 주면 그대로 전달.
  - github-readme-stats는 자체적으로 짧은 캐시(`cache_seconds`, 공개 인스턴스는 rate-limit 완화를 위해 보통 최소 수 시간)를 설정한다. 즉 카드 갱신 주기는 분~시간 단위지만, **원본이 503이면 Camo가 깨진/오래된 응답을 일정 시간 동안 캐싱**해 카드가 한동안 깨져 보일 수 있다.
- 캐시 강제 무효화 방법:
  - 이미지 URL에 `?v=2` 같은 쿼리스트링을 붙여 새 리소스로 인식시키기.
  - Camo에 PURGE 요청: `curl -s -X PURGE https://camo.githubusercontent.com/<hash>` (cache-buster Action들도 존재: `kevincobain2000/action-camo-purge`, `sbts/github-badge-cache-buster`).
- 시사점: **외부 위젯은 일시적으로 깨져 보일 수 있고**, 복구돼도 Camo 캐시 때문에 즉시 정상화되지 않을 수 있다. 핵심 비주얼일수록 정적 커밋 자산이 안전하다.

---

## 위젯별 신뢰성 비교 (표)

신뢰성 등급: 🟢 안정적 / 🟡 보통(가끔 깨짐) / 🔴 자주 깨짐·rate-limit 취약

| 위젯 | 호스팅/엔드포인트 | 동작 방식 | 신뢰성 | 비고 |
|---|---|---|---|---|
| **shields.io** | `img.shields.io` | 런타임 배지 생성 | 🟢 | 월 16억+ 이미지 서빙, VS Code·Vue·Bootstrap 등이 사용. 사실상 인프라급 안정성 |
| **skillicons.dev** | `skillicons.dev` | 정적 아이콘 SVG | 🟢 | 정적 아이콘 합성이라 부하·rate-limit 거의 없음. 안정적 |
| **capsule-render** | `capsule-render.vercel.app` | Vercel 런타임 SVG | 🟡 | 헤더/푸터 장식용. 외부 API 호출 없어 비교적 안정적이나 Vercel 무료 의존 |
| **komarev views** | `komarev.com/ghpvc` | 조회수 카운터 | 🟡 | 단순 카운터라 대체로 동작하나 단일 서비스 의존. 본인도 "HŸPE"를 더 견고한 대안으로 안내 |
| **custom-icon-badges** | `custom-icon-badges.demolab.com` | shields 래퍼(아이콘 추가) | 🟡 | demolab 호스팅. shields 기반이지만 demolab 인프라 다운타임 위험 공유 |
| **readme-typing-svg** | `readme-typing-svg.demolab.com` | 애니메이션 텍스트 SVG | 🟡 | self-host 가능. demolab 공개 인스턴스는 가끔 불안정 |
| **github-readme-stats** | `*.vercel.app/api` | GitHub API 실시간 조회 | 🔴 | **공개 인스턴스 503/rate-limit 빈번**. self-host 또는 Action 권장 |
| **github-readme-streak-stats** | `streak-stats.demolab.com` | GitHub API 실시간 조회 | 🔴 | demolab 서버 다운 보고 다수 (community #143996). 메인테이너도 self-host 권장 |
| **github-readme-activity-graph** | 공개 호스팅 | GitHub API 실시간 조회 | 🔴 | API rate-limit 의존, 트래픽 시 불안정 |
| **github-profile-trophy** | Vercel 공개 인스턴스 | GitHub API 실시간 조회 | 🔴 | github-readme-stats와 동일한 Vercel/rate-limit 취약성 |

핵심 패턴:
- **정적 합성형(shields, skillicons, capsule-render)** = 외부 GitHub API 실시간 호출이 없어 상대적으로 안정.
- **GitHub API 실시간 조회형(stats / streak / trophy / activity-graph)** = rate-limit·공개 인스턴스 다운타임에 가장 취약 = 🔴.

---

## 다운타임에 강한 대안 (Action 생성 asset)

원리: **GitHub Actions가 스케줄(예: 6시간/매일)로 실행 → SVG/이미지를 생성 → 프로필 레포에 커밋**.
README는 레포 내 정적 파일(`./output.svg`)을 가리키므로 **제3자 서비스가 죽어도 README 이미지는 멀쩡**하다. 신뢰성 관점에서 가장 강력한 부류.

| 도구 | 무엇을 생성 | 방식 | 비고 |
|---|---|---|---|
| **Platane/snk** | 컨트리뷰션 그래프를 먹는 스네이크 애니메이션 SVG/GIF | Action → SVG 커밋 | `Platane/snk/svg-only@v3` 로 더 빠르게 SVG만 생성 가능. 다크/라이트 팔레트 지원. 매우 인기, 안정적 패턴 |
| **lowlighter/metrics** | 30+ 플러그인·300+ 옵션의 종합 인포그래픽 (stats/언어/활동 등) | Action → SVG 커밋 (기본 `output_action: commit`; PR/gist도 가능) | github-readme-stats를 대체할 수 있는 가장 포괄적인 Action 기반 도구. SVG/MD/PDF/JSON 출력 |
| **anmol098/waka-readme-stats** | WakaTime 기반 개발 메트릭(언어·에디터·OS·커밋 시간대 등) | Action → README 마크다운 영역 갱신 | WakaTime API key + GH token 필요. dev 활동 상세 표시 |
| **athul/waka-readme** | WakaTime 주간 코딩 통계 | Action → README 갱신 | 가벼운 버전 |
| **github-readme-stats (Action 모드 / self-host)** | stats 카드 | self-host 인스턴스 또는 Action 워크플로로 SVG 생성 | 업스트림 권고 방향(Issue #4748)이 Action 생성 SVG |

추가: github-readme-stats / streak-stats 모두 **self-host(Vercel/Heroku/Docker)** 를 공식 권장하며, 이 경우 본인 토큰을 사용해 rate-limit을 회피한다.

---

## 깨짐 방지 베스트프랙티스

1. **핵심 비주얼은 Action 생성 커밋 자산으로**: 스네이크 그래프, stats 인포그래픽 등 "꼭 보여야 하는" 요소는 `Platane/snk` / `lowlighter/metrics` 처럼 SVG를 레포에 커밋하는 방식 사용 → 제3자 다운타임 면역.
2. **실시간 위젯은 self-host**: 그래도 실시간 카드를 쓰려면 공개 인스턴스 대신 본인 PAT를 쓴 self-host 인스턴스로 교체.
3. **제3자 위젯 개수 최소화**: 위젯이 많을수록 "하나라도 깨질" 확률이 곱연산으로 증가. 장식보다 정보 가치가 높은 것만 남긴다.
4. **모든 이미지에 의미 있는 alt 텍스트**: 이미지가 깨져도 맥락이 전달되도록 `![GitHub stats — stars, commits, PRs](...)` 형태로 작성.
5. **안정형 위젯 우선 선택**: 부득이하게 호스팅 위젯을 쓸 땐 🟢 등급(shields.io, skillicons.dev)을 우선, 🔴 등급(공개 stats/streak/trophy/activity-graph)은 self-host 없이는 지양.
6. **Camo 캐싱 인지**: 카드가 깨졌다가 복구돼도 즉시 정상화 안 될 수 있음 → 필요 시 `?v=N` cache-buster 또는 PURGE. 단, 근본 해결은 정적 자산화.
7. **링크형 폴백 고려**: 동적 카드가 핵심이 아니라면 shields 정적 배지 + 텍스트 요약으로 대체해 의존성 자체를 제거.

---

## 권장 (백엔드/AI 프로필용)

신뢰성을 최우선으로 두는 백엔드/AI 엔지니어 프로필이라면, "있어 보이지만 자주 깨지는" 동적 카드 의존을 줄이고 **정적·자가호스팅 자산** 위주로 구성하는 것을 권장한다.

**Tier 1 — 안전하게 바로 사용 (호스팅이어도 안정):**
- `shields.io` — 기술 스택/배지/메트릭 링크 (사실상 다운 없음)
- `skillicons.dev` — 기술 스택 아이콘
- `capsule-render` — 헤더/푸터 장식 (선택)

**Tier 2 — 핵심 비주얼은 Action 생성 커밋 자산:**
- `Platane/snk` (`svg-only`) — 컨트리뷰션 스네이크 (다운타임 면역)
- `lowlighter/metrics` — stats/언어/활동 종합 인포그래픽을 SVG로 커밋 → **github-readme-stats 공개 인스턴스의 대체재**
- (WakaTime 사용 시) `anmol098/waka-readme-stats` 또는 `athul/waka-readme`

**Tier 3 — 동적 카드가 꼭 필요하면 self-host:**
- `github-readme-stats` / `github-profile-trophy` / `github-readme-streak-stats` 를 **본인 PAT로 self-host(Vercel/Cloudflare/Docker)** 한 인스턴스로만 사용.

**최종 권고**: 프로필의 핵심 그래픽(스탯·컨트리뷰션 비주얼)은 **GitHub Action이 SVG를 생성해 레포에 커밋하는 방식**(`lowlighter/metrics` + `Platane/snk`)으로 가져가고, 보조 요소만 **shields.io / skillicons.dev** 같은 정적 안정형으로 채운다. 공개 `github-readme-stats.vercel.app` 등 🔴 등급 실시간 위젯은 self-host 없이는 README에 직접 박지 않는다. 모든 이미지에는 alt 텍스트를 달아 깨져도 정보가 남게 한다.

---

### Sources
- https://github.com/anuraghazra/github-readme-stats/issues/4737 — 공개 배포 503 / DEPLOYMENT_PAUSED
- https://github.com/anuraghazra/github-readme-stats/issues/4662 — Error 503
- https://github.com/anuraghazra/github-readme-stats/issues/4431 — public Vercel rate limit exceeded
- https://github.com/anuraghazra/github-readme-stats/issues/4680 — public deployment not returning cards
- https://github.com/anuraghazra/github-readme-stats/issues/4748 — Vercel 호스팅 deprecate 논의 (Action SVG 권고)
- https://github.com/anuraghazra/github-readme-stats — 본 repo / self-host 안내
- https://github.com/utkuozdemir/github-readme-stats-selfhosted — Docker self-host
- https://dagleaves.com/2023/05/01/self-deployed-github-stats — self-host(fork+Vercel+PAT) 가이드
- https://github.com/DenverCoder1/github-readme-streak-stats — streak-stats / self-host 권장
- https://github.com/DenverCoder1/github-readme-streak-stats/blob/main/docs/faq.md — 신뢰성 FAQ
- https://github.com/orgs/community/discussions/143996 — streak-stats demolab 다운 보고
- https://github.com/orgs/community/discussions/22283 — Camo 이미지 캐싱 방지
- https://github.com/github/markup/issues/224 — 공격적 이미지 캐싱이 배지 깨뜨림
- https://medium.com/web-developer/purge-githubusercontent-camo-cache-with-this-github-action-f1843fc0bddb — Camo PURGE
- https://github.com/kevincobain2000/action-camo-purge — Camo cache purge Action
- https://github.com/Platane/snk — 스네이크 SVG/GIF Action
- https://github.com/lowlighter/metrics — metrics 인포그래픽 Action (SVG commit)
- https://github.com/anmol098/waka-readme-stats — WakaTime dev metrics Action
- https://github.com/athul/waka-readme — WakaTime weekly metrics Action
- https://shields.io/ — 월 16억+ 이미지, 안정성
- https://skillicons.dev/ — skill 아이콘
- https://github.com/antonkomarev/github-profile-views-counter — komarev views
- https://dev.to/_d7eb1c1703182e3ce1782/top-github-profile-tools-and-stats-generators-2026-2h3h — 2026 도구 비교
