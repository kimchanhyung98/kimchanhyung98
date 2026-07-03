# Visual Profile Candidate

`readme-3.md`와 `readme/04*` 계열을 통합한 최종 후보형이다. 배너와 typing SVG로 첫 화면을 강화하되, 공용 stats 위젯과 visitor counter는 제외했다.

## 적용 샘플

```markdown
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:36BCF7,100:6f42c1&height=200&section=header&text=%EA%B9%80%EC%B0%AC%ED%98%95&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=%EC%9B%B9%20%EB%B0%B1%EC%97%94%EB%93%9C%20%EC%97%94%EC%A7%80%EB%8B%88%EC%96%B4%20%C2%B7%20PHP%20%C2%B7%20Python%20%C2%B7%20AI&descSize=18&descAlignY=60&animation=fadeIn" alt="김찬형 — 웹 백엔드 엔지니어 (PHP · Python · AI)" />

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Noto+Sans+KR&weight=600&size=22&pause=1000&color=36BCF7&center=true&width=520&lines=PHP%20%2F%20Laravel%20%2B%20Python%20%EB%B0%B1%EC%97%94%EB%93%9C%20%EC%97%94%EC%A7%80%EB%8B%88%EC%96%B4;%EC%95%88%EC%A0%95%EC%A0%81%EC%9D%B8%20API%EB%A5%BC%20%EB%A7%8C%EB%93%AD%EB%8B%88%EB%8B%A4;LLM%EC%9D%80%20%EB%A7%88%EB%B2%95%EC%9D%B4%20%EC%95%84%EB%8B%88%EB%9D%BC%20%EB%8F%84%EA%B5%AC%EC%9E%85%EB%8B%88%EB%8B%A4)](https://github.com/DenverCoder1/readme-typing-svg)

</div>

### 🧑‍💻 소개

> PHP/Laravel API와 Python 자동화를 만들고, 남는 시간에는 AI 에이전트가 **실제로, 안전하게** 일하도록 만듭니다 — 문서 번역 파이프라인, 자동화 워크플로, 그리고 안전 경계가 분명한 에이전트 도구.

- 🔭 **개발 중** — [laravel-starter-kit](https://github.com/kimchanhyung98/laravel-starter-kit), 한 번에 갖춘 Laravel API 보일러플레이트
- 🤖 **탐구 중** — LLM의 프로덕션 적용: diff 단위 문서 번역, Claude/Codex 에이전트 플러그인
- 📝 **기록** — [chanhyung.kim](https://chanhyung.kim)

### 🛠 기술 스택

<div align="center">

[![Stack](https://skillicons.dev/icons?i=php,laravel,python,svelte,ts,redis,docker,aws,githubactions,git,linux&perline=11)](https://skillicons.dev)

![OpenAI](https://custom-icon-badges.demolab.com/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

</div>

### 📌 주요 프로젝트

- **[laravel-starter-kit](https://github.com/kimchanhyung98/laravel-starter-kit)** — Laravel API 보일러플레이트. 인증, 소셜 로그인, Algolia 검색, OpenAPI, CI 매트릭스 + AWS 배포.
- **[laravel-docs](https://github.com/letsescape/laravel-docs)** — diff 단위 AI 문서 번역 파이프라인(OpenAI). 무결성을 검사·자가 복구하는 검증 게이트. `letsescape` 조직에서 운영.
- **[agentic-workflows](https://github.com/kimchanhyung98/agentic-workflows)** — 에이전틱 AI 설계 패턴 지식 베이스. 20개 토픽, 93개 문서.
- **[bunjang-ai-toolkit](https://github.com/kimchanhyung98/bunjang-ai-toolkit)** — ALLOW/DENY capability registry로 되돌릴 수 없는 행동을 수동 전용으로 고정한 Claude/Codex 플러그인.

### 🔗 연락처

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kimchanhyung98)
[![Blog](https://img.shields.io/badge/chanhyung.kim-FF5722?style=for-the-badge&logo=rss&logoColor=white)](https://chanhyung.kim)
[![letsescape](https://img.shields.io/badge/@letsescape-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/letsescape)

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:36BCF7,100:6f42c1&height=120&section=footer" alt="footer" />
```

## 선택 이유

- `readme-3.md`의 장점인 첫 화면 완성도를 유지한다.
- `readme/04*`의 2열 HTML 카드보다 리스트형 프로젝트가 덜 취약하다.
- 공용 stats 위젯을 제외해 외부 장애 영향이 작다.
- 한글 typing SVG를 이미 URL 인코딩한 상태로 제공해 바로 검토할 수 있다.

## 주의점

- capsule-render, readme-typing-svg, skillicons 등 외부 이미지 의존성이 compact형보다 많다.
- 프로필이 지나치게 장식적으로 보이지 않도록 프로젝트 리스트를 항상 최신 상태로 유지해야 한다.
- `research/04`·`research/06`은 백엔드/AI 프로필에 typing SVG·배너 장식을 비권장한다. 02안은 이 권고를 알고도 개인 브랜딩을 우선한 의도적 선택지이며, 그래서 기본 추천안은 01 compact형이다.
