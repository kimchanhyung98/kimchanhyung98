# Compact Profile Candidate

`readme-2.md`와 `readme/03*` 계열을 통합한 최종 후보형이다. 외부 이미지 의존성을 낮추고, 기술/프로젝트 신호를 가장 빠르게 보여주는 쪽에 맞췄다.

## 적용 샘플

```markdown
<div align="center">

# 김찬형

**PHP/Laravel · Python 웹 백엔드 엔지니어 — 안정적인 API를 만들고, LLM을 도구로 다룹니다.**

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/kimchanhyung98)
[![Blog](https://img.shields.io/badge/chanhyung.kim-FF5722?style=flat&logo=rss&logoColor=white)](https://chanhyung.kim)

</div>

### 🛠 기술

**백엔드**
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**데이터 & 인프라**
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://custom-icon-badges.demolab.com/badge/AWS-232F3E?style=flat&logo=aws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**AI / LLM**
![OpenAI](https://custom-icon-badges.demolab.com/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)

### 📌 주요 프로젝트

| 프로젝트 | 스택 | 설명 |
|---------|------|------|
| **[laravel-starter-kit](https://github.com/kimchanhyung98/laravel-starter-kit)** | PHP · Laravel | API 보일러플레이트 — 인증, 카카오/애플 로그인, Algolia 검색, OpenAPI 문서. CI 매트릭스 + ECR → Elastic Beanstalk 배포 |
| **[laravel-docs](https://github.com/letsescape/laravel-docs)** | Python · OpenAI | diff 단위 AI 문서 번역 파이프라인(`letsescape` 조직 운영). 링크·heading·코드 무결성을 검사·자가 복구하는 검증 게이트 |
| **[agentic-workflows](https://github.com/kimchanhyung98/agentic-workflows)** | Docs · Mermaid | 에이전틱 AI 설계 패턴과 프로덕션 사례 — 20개 토픽, 93개 문서 |
| **[bunjang-ai-toolkit](https://github.com/kimchanhyung98/bunjang-ai-toolkit)** | Node · Claude/Codex | 되돌릴 수 없는 행동을 차단하는 ALLOW/DENY capability registry 기반 에이전트 플러그인 |
| **[laravel-maker](https://github.com/kimchanhyung98/laravel-maker)** | PHP · Packagist | service 계층용 `make:action` / `make:service` artisan 명령 |
| **[dotfiles](https://github.com/kimchanhyung98/dotfiles)** | chezmoi · Shell | AI 코딩 에이전트와 개발 도구를 자동 설치하고 검증하는 개발 환경 IaC |

### 🤝 요즘

- 🔭 Laravel API 기반과 재사용 가능한 패키지를 다듬는 중
- 🤖 LLM을 실제 워크플로에 적용 — 번역 파이프라인, 안전 경계를 갖춘 에이전트 도구
- 📝 [chanhyung.kim](https://chanhyung.kim)에 기록
```

## 선택 이유

- 프로젝트 표가 가장 정보 밀도가 높다.
- 외부 의존성이 shields/custom-icon-badges 정도로 제한된다.
- Stats, visitor counter, 2열 HTML 카드가 없어 GitHub 렌더링 리스크가 낮다.
- 루트 `README.md`에 적용한 뒤에도 주기적으로 바꿀 부분이 `요즘` 섹션 정도라 유지보수가 쉽다.
