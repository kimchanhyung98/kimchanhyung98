# GitHub 프로필 README 비주얼 요소 카탈로그

GitHub 프로필 README에서 자주 쓰이는 시각적 요소(badge, icon, stats card, banner, animation)의 실제 사용 문법과 커스터마이징 옵션을 정리한 레퍼런스 치트시트다. 모든 예시는 username `kimchanhyung98` 기준이며, 코드/URL은 복사해서 바로 쓸 수 있다. 단, 외부 호스팅 위젯(특히 §3 stats 계열)은 서비스 상태에 따라 깨질 수 있으므로 실제 적용 전에 [`05-widget-reliability.md`](./05-widget-reliability.md)의 신뢰성 등급을 확인한다.

> 참고: GitHub 프로필 README는 `kimchanhyung98/kimchanhyung98` 저장소의 `README.md`로 만든다. README에서는 일반적인 Markdown과 함께 일부 HTML(`<div>`, `<img>`, `<table>`, `<picture>`, `<details>` 등)이 허용된다. `<style>`, `<script>`, `class`/`id` CSS 등은 sanitize되어 동작하지 않는다.

---

## 1. Badges (shields.io)

[shields.io](https://shields.io)는 SVG badge를 URL 파라미터만으로 생성해 주는 서비스다. badge는 `<img>` 또는 Markdown 이미지로 삽입한다.

### 1-1. Static badge (정적 badge)

기본 URL 패턴은 `LABEL-MESSAGE-COLOR` 순서다.

```
https://img.shields.io/badge/LABEL-MESSAGE-COLOR
```

```markdown
![Static Badge](https://img.shields.io/badge/build-passing-brightgreen)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
```

- 공백은 `_`(underscore) 또는 `%20`으로 표기한다. `_`를 문자 그대로 쓰려면 `__`(언더스코어 2개)로 escape.
- `COLOR`에는 named color(`brightgreen`, `green`, `yellowgreen`, `yellow`, `orange`, `red`, `blue`, `lightgrey`, `success`, `important`, `critical`, `informational`, `inactive`) 또는 hex(`#` 없이, 예: `ff69b4`)를 쓴다.

### 1-2. Style 옵션

`?style=` 파라미터로 모양을 바꾼다. 사용 가능한 값: `flat`(기본), `flat-square`, `plastic`, `for-the-badge`, `social`.

```markdown
![flat](https://img.shields.io/badge/style-flat-blue?style=flat)
![flat-square](https://img.shields.io/badge/style-flat__square-blue?style=flat-square)
![plastic](https://img.shields.io/badge/style-plastic-blue?style=plastic)
![for-the-badge](https://img.shields.io/badge/style-for__the__badge-blue?style=for-the-badge)
![social](https://img.shields.io/badge/style-social-blue?style=social)
```

`for-the-badge`는 프로필 README에서 가장 인기 있는 스타일(크고 대문자, logo와 잘 어울림)이다.

### 1-3. Logo가 들어간 tech stack badge

`logo=` 파라미터에 [Simple Icons](https://simpleicons.org) slug를 넣으면 brand logo가 표시된다. `logoColor=`로 로고 색을 지정한다.

```
https://img.shields.io/badge/LABEL-MESSAGE-COLOR?style=for-the-badge&logo=SLUG&logoColor=white
```

```markdown
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://custom-icon-badges.demolab.com/badge/AWS-232F3E?style=for-the-badge&logo=aws&logoColor=white)
```

각 brand의 공식 색상은 simpleicons.org에서 slug 검색 시 hex가 표시된다(위 예시의 COLOR 값이 그 brand color).

> ⚠️ **AWS / OpenAI 로고 주의 (2026-06 검증)**: simple-icons에서 **AWS**와 **OpenAI** 로고가 제거되어, `img.shields.io`의 `logo=amazonwebservices` / `logo=openai`는 **로고가 렌더되지 않는다**(텍스트만 표시). 두 로고가 필요하면 shields 호환 fork인 **`custom-icon-badges.demolab.com`** (`logo=aws`, `logo=openai`)을 쓰거나, AWS는 `skillicons.dev`의 `aws` 아이콘을 사용한다. `anthropic`(Claude), `n8n`, `modelcontextprotocol`(MCP) 로고는 shields에서 정상 동작.

### 1-4. 주요 query 파라미터

| 파라미터 | 설명 | 예시 |
|---|---|---|
| `style` | badge 모양 | `style=for-the-badge` |
| `logo` | Simple Icons slug | `logo=github` |
| `logoColor` | 로고 색 (hex/named) | `logoColor=white` |
| `logoSize` | `auto`로 로고 크게 | `logoSize=auto` |
| `label` | 좌측 텍스트 override | `label=downloads` |
| `labelColor` | 좌측 배경색 | `labelColor=555` |
| `color` | 우측(message) 색 | `color=ff69b4` |
| `cacheSeconds` | HTTP 캐시 시간 | `cacheSeconds=3600` |

### 1-5. Social badge (LinkedIn / Email / Blog)

clickable하게 만들려면 Markdown 링크로 감싼다: `[![alt](badge-url)](link)`.

```markdown
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kimchanhyung98)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kimchanhyung98@gmail.com)
[![Blog](https://img.shields.io/badge/Tistory-000000?style=for-the-badge&logo=tistory&logoColor=white)](https://kimchanhyung98.tistory.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kimchanhyung98)
```

### 1-6. Dynamic badge (실시간 데이터)

shields.io는 GitHub 데이터를 실시간으로 끌어오는 dynamic badge도 제공한다.

```markdown
<!-- 팔로워 수 -->
![Followers](https://img.shields.io/github/followers/kimchanhyung98?style=for-the-badge&logo=github)

<!-- 특정 레포 star 수 -->
![Stars](https://img.shields.io/github/stars/kimchanhyung98/kimchanhyung98?style=for-the-badge)

<!-- 마지막 commit -->
![Last Commit](https://img.shields.io/github/last-commit/kimchanhyung98/kimchanhyung98?style=for-the-badge)

<!-- license / 언어 -->
![License](https://img.shields.io/github/license/kimchanhyung98/kimchanhyung98)
![Top Language](https://img.shields.io/github/languages/top/kimchanhyung98/kimchanhyung98)
```

임의의 JSON API에서 값을 뽑아 쓰는 완전 동적 badge도 가능하다.

```
https://img.shields.io/badge/dynamic/json?url=<API_URL>&query=<JSONPath>&label=<LABEL>
```

### 1-7. badge 모음 참고 사이트

- [markdown-badges (inttter/md-badges)](https://github.com/inttter/md-badges) — 기술별 badge 코드 모음
- [ileriayo/markdown-badges](https://ileriayo.github.io/markdown-badges/) — 카테고리별 복붙용 badge

---

## 2. Tech stack icons

기술 스택 로고를 한 줄로 나열하는 방법. 크게 `skillicons.dev`(가장 간단), `devicon`(개별 SVG), `simple-icons`(monochrome), `vscode-icons`(에디터용) 4가지가 있다.

### 2-1. skillicons.dev (가장 추천)

[tandpfun/skill-icons](https://github.com/tandpfun/skill-icons). 단일 URL에 콤마로 아이콘을 나열하면 한 장의 이미지로 합쳐서 렌더한다.

```
https://skillicons.dev/icons?i=ICON1,ICON2,ICON3&theme=THEME&perline=N
```

```markdown
[![My Skills](https://skillicons.dev/icons?i=js,ts,python,react,nodejs,docker,aws,git)](https://skillicons.dev)
```

파라미터:

| 파라미터 | 설명 | 값 |
|---|---|---|
| `i` | 아이콘 ID(콤마 구분) | `js,ts,react,...` |
| `theme` | 배경 테마 | `dark`(기본) / `light` |
| `perline` | 한 줄당 아이콘 수 | `1`~`50`(기본 15) |

```markdown
<!-- light 테마 -->
[![Skills](https://skillicons.dev/icons?i=java,kotlin,spring,mysql&theme=light)](https://skillicons.dev)

<!-- 한 줄에 5개씩 줄바꿈 -->
[![Skills](https://skillicons.dev/icons?i=aws,gcp,azure,docker,kubernetes,terraform,linux,bash,git,github&perline=5)](https://skillicons.dev)
```

자주 쓰는 ID 예시: `js`, `ts`, `python`, `java`, `kotlin`, `go`, `rust`, `cpp`, `cs`, `php`, `ruby`, `react`, `vue`, `angular`, `svelte`, `nextjs`, `nodejs`, `express`, `django`, `flask`, `spring`, `fastapi`, `mysql`, `postgres`, `mongodb`, `redis`, `docker`, `kubernetes`, `aws`, `gcp`, `azure`, `git`, `github`, `linux`, `figma`, `vscode`. 전체 목록은 skillicons.dev 페이지에서 확인.

### 2-2. devicon (개별 SVG 제어가 필요할 때)

[devicons/devicon](https://github.com/devicons/devicon). 아이콘마다 개별 SVG URL이 있어 크기/배치를 직접 제어할 수 있다. jsDelivr CDN 패턴:

```
https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/[name]/[name]-[variant].svg
```

variant: `original`, `plain`, `line`, `original-wordmark`, `plain-wordmark` 등.

```markdown
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="48" height="48" alt="Python" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="48" height="48" alt="React" />
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="48" height="48" alt="Docker" />
```

HTML이라 `<img>`의 `width`/`height`로 크기를 자유롭게 맞출 수 있다. 전체 아이콘/variant 목록은 [devicon.dev](https://devicon.dev)에서 확인.

### 2-3. simple-icons (monochrome brand 로고)

[simpleicons.org](https://simpleicons.org). 단색 brand SVG 라이브러리로, shields.io의 `logo=` 값이 곧 simple-icons slug다(섹션 1-3 참고). 개별 SVG는 jsDelivr로 직접 가져올 수도 있다.

```
https://cdn.jsdelivr.net/npm/simple-icons@latest/icons/[slug].svg
```

```markdown
<img src="https://cdn.jsdelivr.net/npm/simple-icons@latest/icons/github.svg" width="40" alt="GitHub" />
```

단, simple-icons SVG는 기본 검정 단색이라 dark 모드에서 안 보일 수 있다. 보통은 badge의 `logo=`로 쓰는 것이 실용적이다.

### 2-4. vscode-icons (파일/폴더 아이콘)

[vscode-icons/vscode-icons](https://github.com/vscode-icons/vscode-icons). VS Code의 파일타입 아이콘 세트. README보다는 에디터 확장용이지만, 개별 아이콘 PNG/SVG를 jsDelivr로 끌어와 장식용으로 쓸 수 있다.

```
https://cdn.jsdelivr.net/gh/vscode-icons/vscode-icons/icons/file_type_[name].svg
```

```markdown
<img src="https://cdn.jsdelivr.net/gh/vscode-icons/vscode-icons/icons/file_type_js.svg" width="40" alt="JS" />
```

### 2-5. 로고 행(row) 렌더 패턴

- 가장 쉬운 방법: skillicons 단일 URL (자동으로 한 장 이미지).
- 세밀 제어: devicon `<img>`들을 `<p align="center">` 안에 나열하고 사이에 `&nbsp;`로 간격 조절.

```html
<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" width="48" height="48" alt="TS" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" width="48" height="48" alt="React" />&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" width="48" height="48" alt="Node" />
</p>
```

---

## 3. Stats cards (통계 카드)

활동 통계를 시각화하는 SVG 카드들. 모두 외부 서비스(주로 Vercel 배포)에 username을 넘겨 동적으로 이미지를 생성한다.

> ⚠️ 아래 예시는 문법 기록용이다. `github-readme-stats.vercel.app` 공개 인스턴스는 2026-07 기준 상시 503(`DEPLOYMENT_PAUSED`) 상태로 확인되어, 실제 적용에는 self-host 또는 GitHub Actions 생성 SVG를 사용한다. [`05-widget-reliability.md`](./05-widget-reliability.md) 참조.

### 3-1. github-readme-stats (anuraghazra)

[anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats). 가장 대표적인 통계 카드.

**Stats card (종합 통계):**

```markdown
[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=kimchanhyung98&show_icons=true&theme=radical)](https://github.com/anuraghazra/github-readme-stats)
```

**Top Languages card (사용 언어 비율):**

```markdown
[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=kimchanhyung98&layout=compact&theme=radical)](https://github.com/anuraghazra/github-readme-stats)
```

주요 파라미터:

| 파라미터 | 설명 | 예시 |
|---|---|---|
| `show_icons` | 아이콘 표시 | `show_icons=true` |
| `theme` | 테마 | `theme=tokyonight` |
| `hide` | 항목 숨김(콤마) | `hide=stars,prs` |
| `count_private` | 비공개 커밋 포함 | `count_private=true` |
| `include_all_commits` | 전체 기간 커밋 | `include_all_commits=true` |
| `layout` (top-langs) | 레이아웃 | `compact`/`normal`/`donut`/`donut-vertical`/`pie` |
| `langs_count` | 언어 개수 | `langs_count=8` |
| `hide_border` | 테두리 제거 | `hide_border=true` |
| `card_width` | 카드 너비(px) | `card_width=500` |
| `bg_color` | 배경색(hex) | `bg_color=0d1117` |
| `title_color` | 제목 색 | `title_color=2f80ed` |
| `icon_color` | 아이콘 색 | `icon_color=4c71f2` |
| `text_color` | 본문 색 | `text_color=434d58` |

내장 테마: `default`, `dark`, `radical`, `merko`, `gruvbox`, `tokyonight`, `onedark`, `cobalt`, `synthwave`, `highcontrast`, `dracula`, `transparent` 등 다수.

> 비공개 커밋/전체 커밋 카운트가 필요하면 본인 인스턴스를 fork·배포하는 것이 권장된다(공용 인스턴스는 rate limit이 있음).

### 3-2. github-readme-streak-stats (DenverCoder1)

[DenverCoder1/github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats). 연속 기여(streak) 카드.

```markdown
[![GitHub Streak](https://streak-stats.demolab.com/?user=kimchanhyung98&theme=radical)](https://github.com/DenverCoder1/github-readme-streak-stats)
```

주요 파라미터: `user`(필수), `theme`, `hide_border=true`, `background`(hex/gradient), `border`, `ring`(현재 streak 링 색), `fire`(불꽃 색), `currStreakLabel`, `dates`(날짜 텍스트 색), `locale`(예 `ko`), `date_format`, `mode=daily|weekly`, `disable_animations=true`.

```markdown
[![Streak](https://streak-stats.demolab.com/?user=kimchanhyung98&theme=dark&hide_border=true&fire=FF5733&dates=00FF00&locale=ko)](https://github.com/DenverCoder1/github-readme-streak-stats)
```

### 3-3. github-profile-trophy (ryo-ma)

[ryo-ma/github-profile-trophy](https://github.com/ryo-ma/github-profile-trophy). 업적 트로피 카드.

```markdown
[![trophy](https://github-profile-trophy.vercel.app/?username=kimchanhyung98&theme=onedark)](https://github.com/ryo-ma/github-profile-trophy)
```

주요 파라미터:

| 파라미터 | 설명 | 예시 |
|---|---|---|
| `theme` | 테마 | `theme=onedark` |
| `column` | 열 개수(`-1`=자동) | `column=4` |
| `row` | 행 개수 | `row=2` |
| `margin-w` / `margin-h` | 가로/세로 간격 | `margin-w=15` |
| `no-bg` | 배경 투명 | `no-bg=true` |
| `no-frame` | 프레임 숨김 | `no-frame=true` |
| `title` | 트로피 종류 필터 | `title=Stars,Followers` (`-Stars`=제외) |
| `rank` | 랭크 필터 | `rank=S,AAA` (`-C`=제외) |

테마 예: `flat`, `onedark`, `gruvbox`, `dracula`, `monokai`, `nord`, `radical`, `tokyonight`, `discord`, `matrix`, `aura` 등.

```markdown
[![trophy](https://github-profile-trophy.vercel.app/?username=kimchanhyung98&theme=onedark&column=4&row=1&margin-w=15&no-frame=true)](https://github.com/ryo-ma/github-profile-trophy)
```

### 3-4. github-readme-activity-graph (Ashutosh00710)

[Ashutosh00710/github-readme-activity-graph](https://github.com/Ashutosh00710/github-readme-activity-graph). 기여 활동을 라인 그래프로 보여준다.

```markdown
[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=kimchanhyung98&theme=react-dark)](https://github.com/Ashutosh00710/github-readme-activity-graph)
```

주요 파라미터: `theme`, `bg_color`, `color`(텍스트), `line`(선 색), `point`(점 색), `area=true`(면 채우기), `area_color`, `hide_border=true`, `hide_title=true`, `custom_title=My%20Activity`, `days`(1~90, 40 이하 권장), `grid=true`.

테마 예: `react`, `react-dark`, `github`, `github-compact`, `xcode`, `rogue`, `merko`, `vue`, `tokyo-night`, `high-contrast`.

```markdown
[![Activity](https://github-readme-activity-graph.vercel.app/graph?username=kimchanhyung98&theme=react-dark&hide_border=true&area=true&custom_title=Contribution%20Graph)](https://github.com/Ashutosh00710/github-readme-activity-graph)
```

---

## 4. Header/banner & animation

상단 배너, 타이핑 애니메이션, 방문자 카운터, GIF 등 움직이거나 시선을 끄는 요소들.

### 4-1. capsule-render (kyechan99) — header/footer 배너

[kyechan99/capsule-render](https://github.com/kyechan99/capsule-render). SVG 곡선/도형 배너를 생성한다. README 맨 위(header)와 맨 아래(footer)에 자주 쓴다.

```
https://capsule-render.vercel.app/api?type=TYPE&color=COLOR&height=H&text=TEXT&...
```

```markdown
![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=kimchanhyung98&fontSize=70&fontColor=ffffff)
```

주요 파라미터:

| 파라미터 | 설명 | 값 |
|---|---|---|
| `type` | 모양 | `wave`,`waving`,`rect`,`slice`,`soft`,`rounded`,`cylinder`,`egg`,`shark`,`venom`,`speech`,`blur`,`transparent` |
| `color` | 색 | hex(`#` 없이) / `auto` / `gradient` / `timeGradient` / `random` |
| `height` | 높이(px) | 기본 120 |
| `text` | 텍스트 | 공백=`%20`, 줄바꿈=`-nl-` |
| `fontSize` | 글자 크기 | 기본 70 |
| `fontColor` | 글자 색 | hex |
| `fontAlign` / `fontAlignY` | 글자 위치(0~100) | 기본 50 |
| `desc` / `descSize` / `descAlign` | 부제목 | — |
| `animation` | 애니메이션 | `fadeIn`,`scaleIn`,`blinking`,`twinkling` |
| `section` | 위치 | `header`(기본) / `footer` |
| `reversal` | 곡선 반전 | `true`/`false` |

```markdown
<!-- header (그라데이션 + fadeIn) -->
![header](https://capsule-render.vercel.app/api?type=waving&color=0:36BCF7,100:6f42c1&height=220&section=header&text=Hi,%20I'm%20Chanhyung&fontSize=55&fontColor=ffffff&animation=fadeIn)

<!-- footer (하단에 반전된 wave) -->
![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=footer)
```

> `color`에 `0:36BCF7,100:6f42c1`처럼 `위치:hex` 쌍을 콤마로 주면 커스텀 gradient가 된다.

### 4-2. readme-typing-svg (DenverCoder1) — 타이핑 애니메이션

[DenverCoder1/readme-typing-svg](https://github.com/DenverCoder1/readme-typing-svg). 텍스트가 타이핑되는 SVG 애니메이션.

```
https://readme-typing-svg.demolab.com/?lines=LINE1;LINE2&...
```

```markdown
[![Typing SVG](https://readme-typing-svg.demolab.com/?lines=Backend+Engineer;Always+Learning;Welcome+to+my+profile!&font=Fira+Code&center=true&width=440&height=50)](https://github.com/DenverCoder1/readme-typing-svg)
```

주요 파라미터:

| 파라미터 | 설명 | 기본/예시 |
|---|---|---|
| `lines` | 표시할 줄(세미콜론 `;` 구분, 공백=`+`) | `Hello;World` |
| `font` | 폰트(Google Fonts) | `Fira+Code` |
| `size` | 글자 크기 | 20 |
| `color` | 글자 색(hex, `#` 없이) | `36BCF7` |
| `background` | 배경색 | `00000000`(투명) |
| `center` / `vCenter` | 가로/세로 중앙정렬 | `true` |
| `width` / `height` | 크기(px) | 400 / 50 |
| `duration` | 한 줄 표시 시간(ms) | 5000 |
| `pause` | 줄 간 멈춤(ms) | 0 |
| `repeat` | 반복 | `true` |
| `weight` | 굵기 | `600` |
| `letterSpacing` | 자간 | CSS 값 |
| `multiline` | 여러 줄 동시 표시 | `true` |
| `separator` | 줄 구분자 변경(텍스트에 `;`가 필요할 때) | `;;` |

```markdown
[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=28&pause=1000&color=36BCF7&center=true&vCenter=true&width=500&lines=%EC%95%88%EB%85%95%ED%95%98%EC%84%B8%EC%9A%94!;Backend+Developer;Coffee+%2B+Code)](https://github.com/DenverCoder1/readme-typing-svg)
```

> 한글은 URL 인코딩(`%EC...`)해서 넣는다.

### 4-3. Profile view counter (방문자 카운터)

[antonkomarev/github-profile-views-counter](https://github.com/antonkomarev/github-profile-views-counter)의 komarev 서비스가 표준.

```markdown
![Profile views](https://komarev.com/ghpvc/?username=kimchanhyung98)
```

주요 파라미터:

| 파라미터 | 설명 | 예시 |
|---|---|---|
| `color` | 색(named/hex) | `color=brightgreen` |
| `style` | 스타일 | `flat`(기본),`flat-square`,`plastic`,`for-the-badge`,`pixel` |
| `label` | 라벨 텍스트(공백=`+`) | `label=Profile+Views` |
| `abbreviated` | 숫자 축약(1.2k) | `abbreviated=true` |

```markdown
![views](https://komarev.com/ghpvc/?username=kimchanhyung98&label=Profile+Views&color=0e75b6&style=for-the-badge)
```

> 이 값은 unique visitor가 아니라 page hit(조회 수) 카운트다.

대안: [visitor-badge](https://github.com/topics/visitor-badge) 계열 서비스들도 있다.

### 4-4. GIF 삽입

일반 이미지 문법으로 GIF를 넣는다. Giphy 등의 직접 URL이나 레포에 올린 파일을 참조한다.

```markdown
<!-- Markdown -->
![coding gif](https://media.giphy.com/media/coding.gif)

<!-- HTML로 크기/정렬 제어 -->
<p align="center">
  <img src="https://media.giphy.com/media/coding.gif" width="400" alt="coding" />
</p>
```

> 외부 GIF는 호스트가 사라질 수 있으므로, 안정성이 필요하면 레포의 `assets/` 폴더에 직접 올려 상대 경로로 참조한다: `![demo](./assets/demo.gif)`.

---

## 5. Layout tricks (레이아웃 기법)

GitHub README는 제한된 HTML을 허용한다. 정렬/2단 구성/다크모드 대응/접기 등에 자주 쓰는 패턴.

### 5-1. 가운데 정렬

Markdown 자체에는 정렬 기능이 없어 `<div align="center">`(또는 `<p align="center">`)로 감싼다.

```html
<div align="center">

# 안녕하세요, 김찬형입니다 👋

Backend Engineer

![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&text=kimchanhyung98)

</div>
```

> `<div align="center">` 다음에 **빈 줄**을 넣어야 안쪽의 Markdown(`#`, 이미지 등)이 정상 렌더된다.

### 5-2. 이미지 크기 조절

Markdown(`![]()`)으로는 크기 지정이 안 되므로 `<img>`를 쓴다.

```html
<img src="https://skillicons.dev/icons?i=js,ts,react" width="200" alt="skills" />
<img src=".../logo.svg" width="48" height="48" alt="logo" />
```

`width`만 주면 비율 유지. 백분율(`width="50%"`)도 가능.

### 5-3. 2단(two-column) 레이아웃 — table 사용

가장 안정적인 2단 구성은 `<table>`이다. 좌측에 stats, 우측에 top-langs 같은 배치에 흔히 쓴다.

```html
<table>
  <tr>
    <td width="50%">
      <img src="https://github-readme-stats.vercel.app/api?username=kimchanhyung98&show_icons=true&theme=radical" alt="stats" />
    </td>
    <td width="50%">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kimchanhyung98&layout=compact&theme=radical" alt="top langs" />
    </td>
  </tr>
</table>
```

테두리 없는 깔끔한 표는 `align="center"`와 함께 쓰고, 이미지를 나란히만 두려면 그냥 같은 줄에 `<img>` 두 개를 연달아 배치해도 된다.

```html
<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kimchanhyung98&show_icons=true&theme=radical&card_width=400" height="180" alt="stats" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=kimchanhyung98&theme=radical" height="180" alt="streak" />
</div>
```

### 5-4. 다크/라이트 모드 대응 — `<picture>`

GitHub은 사용자 테마에 따라 다른 이미지를 보여주는 `<picture>` + `prefers-color-scheme`를 지원한다.

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=kimchanhyung98&show_icons=true&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=kimchanhyung98&show_icons=true&theme=default" />
  <img src="https://github-readme-stats.vercel.app/api?username=kimchanhyung98&show_icons=true" alt="GitHub Stats" />
</picture>
```

> `<img>`(fallback)는 반드시 마지막에 둔다. 다크/라이트 전용 로고 전환에도 동일 패턴을 쓴다.

### 5-5. 접기/펼치기 — `<details>` / `<summary>`

긴 내용을 접어둘 때. README를 깔끔하게 유지하는 데 유용하다.

```html
<details>
  <summary>📊 More GitHub Stats</summary>

  <br/>

  ![trophy](https://github-profile-trophy.vercel.app/?username=kimchanhyung98&theme=onedark)

  ![activity](https://github-readme-activity-graph.vercel.app/graph?username=kimchanhyung98&theme=react-dark)

</details>
```

- `<summary>`가 클릭 가능한 제목, 그 아래가 펼쳐지는 내용.
- 기본 펼침 상태로 두려면 `<details open>`.
- `<summary>` 다음 내용 앞에 빈 줄을 넣어야 안쪽 Markdown이 렌더된다.

### 5-6. 기타 유용한 팁

```markdown
<!-- 수평선 -->
---

<!-- 줄바꿈 강제 (HTML) -->
<br/>

<!-- 아이콘 사이 간격 -->
icon1 &nbsp;&nbsp; icon2

<!-- 우측 정렬 -->
<div align="right">우측 텍스트</div>
```

- README에서 `<style>`/CSS class는 동작하지 않으므로 색/정렬은 inline 속성(`align`, `width`)과 외부 SVG 서비스 파라미터로 처리한다.
- 외부 카드 이미지는 GitHub의 Camo 프록시로 캐싱되므로, 값이 바로 갱신 안 될 수 있다.

---

## 빠른 조합 예시 (프로필 README 상단 템플릿)

```markdown
<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=kimchanhyung98&fontSize=60&fontColor=ffffff&animation=fadeIn)

[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=24&pause=1000&color=36BCF7&center=true&width=440&lines=Backend+Engineer;Always+Learning)](https://github.com/DenverCoder1/readme-typing-svg)

### Tech Stack
[![My Skills](https://skillicons.dev/icons?i=python,ts,react,nodejs,docker,aws,git&perline=7)](https://skillicons.dev)

### Connect
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/kimchanhyung98)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kimchanhyung98@gmail.com)

<!-- Stats가 꼭 필요하면 GitHub Actions 생성 SVG 또는 self-host URL만 사용한다.
### Stats
<img src="./profile/stats.svg" height="170" alt="GitHub stats" />
<img src="./profile/top-langs.svg" height="170" alt="Top languages" />
-->

![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=footer)

</div>
```

---

## 출처

- [shields.io](https://shields.io/badges/static-badge) — static/dynamic badge, style, logo
- [Simple Icons](https://simpleicons.org) — `logo=` slug
- [tandpfun/skill-icons](https://github.com/tandpfun/skill-icons) — skillicons.dev
- [devicons/devicon](https://github.com/devicons/devicon) / [devicon.dev](https://devicon.dev)
- [anuraghazra/github-readme-stats](https://github.com/anuraghazra/github-readme-stats)
- [DenverCoder1/github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats)
- [ryo-ma/github-profile-trophy](https://github.com/ryo-ma/github-profile-trophy)
- [Ashutosh00710/github-readme-activity-graph](https://github.com/Ashutosh00710/github-readme-activity-graph)
- [kyechan99/capsule-render](https://github.com/kyechan99/capsule-render)
- [DenverCoder1/readme-typing-svg](https://github.com/DenverCoder1/readme-typing-svg)
- [antonkomarev/github-profile-views-counter](https://github.com/antonkomarev/github-profile-views-counter)
- [inttter/md-badges](https://github.com/inttter/md-badges) / [ileriayo/markdown-badges](https://ileriayo.github.io/markdown-badges/)
