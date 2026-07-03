# GitHub Profile README Plan

이 디렉토리는 기존 `docs/templates`, `docs/readme`, `docs/readme-*.md`에 흩어져 있던 README 샘플을 하나로 통합한 작업 계획이다.

## 결론

최종 후보는 2개만 유지한다.

| 후보 | 파일 | 성격 | 추천 상황 |
|---|---|---|---|
| 1 | [`01-compact-profile.md`](./01-compact-profile.md) | 배지 + 프로젝트 표 중심 | 가장 안전한 기본값. 채용/협업 관점에서 빠르게 읽힌다. |
| 2 | [`02-visual-profile.md`](./02-visual-profile.md) | capsule 배너 + typing SVG + 프로젝트 리스트 | 개인 브랜딩과 첫 화면 임팩트를 조금 더 주고 싶을 때. |

현재 판단으로는 **01 compact형을 기본 추천안**으로 두고, 시각적 완성도를 더 원하면 02 visual형을 선택한다.

## 통합 기준

- `readme-2.md`의 구조는 `01-compact-profile.md`로 통합했다.
- `readme-3.md`와 `readme/04*` 계열의 구조는 `02-visual-profile.md`로 통합했다.
- `readme/03*` 계열의 데이터/대시보드 장점은 `01-compact-profile.md`의 기술 배지와 프로젝트 표에 흡수했다.
- 기존 `templates/*`의 reusable skeleton 성격은 제거했다. 이 저장소에서는 범용 템플릿보다 실제 루트 README 후보가 더 유용하다.
- Code Mode, stats dashboard, public widget 중심 안은 최종 후보에서 제외했다.

## 제외한 형식

| 형식 | 제외 이유 |
|---|---|
| Code Mode | 개성은 있지만 프로필 첫 화면에서 핵심 프로젝트 신호가 늦게 나온다. |
| stats 중심 dashboard | 공용 stats 위젯 안정성 문제가 있고, 숫자보다 프로젝트 근거가 더 강한 신호다. |
| 2열 HTML 카드형 | GitHub Markdown 렌더링에서 들여쓰기/빈 줄에 취약하고 유지보수가 번거롭다. |
| visitor counter | 리서치/리뷰 기준상 허영 지표로 보일 수 있어 제외한다. |

## 적용 규칙

- 루트 `README.md`에는 후보 1개만 적용한다.
- 공개 `github-readme-stats.vercel.app` 직접 임베드는 사용하지 않는다.
- Stats가 꼭 필요하면 GitHub Actions 생성 `./profile/*.svg` 또는 self-host URL을 먼저 준비한 뒤 연결한다.
- 기술 배지는 포트폴리오 근거가 있는 항목만 남긴다.
- 본문은 한국어를 기본으로 하고, 기술 용어와 repository 이름은 영어를 유지한다.

## 다음 작업

1. `01-compact-profile.md`와 `02-visual-profile.md` 중 하나를 고른다.
2. 고른 파일의 `적용 샘플` 코드블록 내부만 루트 `README.md`에 반영한다.
3. 루트 적용 후 외부 SVG URL과 이미지 alt를 한 번 더 점검한다.

세부 적용 절차와 렌더링 안전 기준은 [`implementation-notes.md`](./implementation-notes.md)를 따른다.
