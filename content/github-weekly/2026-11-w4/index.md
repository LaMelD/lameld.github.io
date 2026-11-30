---
title: "2026-11 4주차 GitHub 주간의 프로젝트"
date: 2026-11-30T10:00:00+09:00
aliases: ["/github-weekly/2026-11-w5/"]
tags: [github-weekly, github, coding-agents, personal-agents, code-review, agent-security]
description: "이번 주 GitHub 주간 트렌딩 10개 중 9개가 지난주와 같았고, 새로 오른 프로젝트는 자기 전용 가상 컴퓨터에서 웹 잡무를 처리하는 n8n의 개인 에이전트 Nod 하나였다."
---

> 조사 기준: 2026-11-30 10:00 KST · [GitHub Weekly Trending](https://github.com/trending?since=weekly) · 전체 언어. 주차는 집계 기간(지난주 월~일)의 월요일이 그 달의 몇 번째 월요일인지로 센 것이고 GitHub 공식 주차가 아니다. 주간 Star 증가는 조회 시점 값이며, 저장소를 설치하거나 실행해 보지는 않았다.

## 핵심 요약

- **목록이 거의 그대로다.** 10개 중 9개가 지난주에도 있었다. 새로 오른 것은 4위 n8n-io/nod 하나이고, 지난주 10위였던 HermesEnabler가 빠졌다. 10개의 주간 Star 증가 합계는 19,459개로 지난주(30,095개)보다 줄었다.
- **10개 모두 AI 에이전트 관련이다.** TypeScript가 7개, Python 2개, Go 1개다.
- **에이전트에게 실제 행동을 맡기는 도구가 눈에 띈다.** Nod는 웹사이트에서 결제·해지 같은 일을 대신하고, plannotator에는 에이전트가 PR을 병합까지 끌고 가는 기능이 들어왔다. 둘 다 사람 승인이나 별도 설정을 거친다.
- **용어:** 개인 에이전트(personal agent)는 코드가 아니라 메일·일정·웹사이트 같은 일상 업무를 처리하는 AI 에이전트다. 재현율(recall)은 실제 결함 중 도구가 찾아낸 비율이고, 정밀도(precision)는 도구가 낸 지적 중 맞은 비율이다.

## GitHub 주간 인기 프로젝트 TOP 10

| 순위 | 프로젝트 | 주간 Star 증가 | 핵심 기능 요약 |
|---|---|---|---|
| 1 | [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | +1,370 | 에이전트의 계획·문서·diff에 의견을 달아 돌려보내는 로컬 검토 도구 (지난주에도 등장) |
| 2 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | +2,387 | Google의 AI 디자인 도구 Stitch를 코딩 에이전트에서 다루는 스킬 모음 (지난주에도 등장) |
| 3 | [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | +1,662 | 최신 웹 표준 사용법을 에이전트에 넣어 주는 스킬의 원본 저장소 (지난주에도 등장) |
| 4 | [n8n-io/nod](https://github.com/n8n-io/nod) | +2,065 | 전용 가상 머신 안의 브라우저로 웹 잡무를 처리하고 행동 전에 묻는 개인 에이전트 앱 |
| 5 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | +1,958 | 규칙 기반 단계와 LLM 하위 에이전트를 섞어 줄 단위 의견을 내는 코드 리뷰 CLI (지난주에도 등장) |
| 6 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +4,898 | Reddit·X·YouTube·HN 등에서 최근 30일의 반응을 모아 요약하는 리서치 스킬 (지난주에도 등장) |
| 7 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | +1,061 | 에이전트가 실제 Chrome을 조작하고 성능·네트워크·콘솔을 분석하게 하는 MCP 서버와 CLI (지난주에도 등장) |
| 8 | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | +1,220 | 개인 투자자의 시장 점검·위험 관리·매매 기록 절차를 돕는 Claude 스킬 모음 (지난주에도 등장) |
| 9 | [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | +1,035 | 에이전트와 사용자 앱을 이벤트로 잇는 개방형 프로토콜 (지난주에도 등장) |
| 10 | [meta/astryx](https://github.com/meta/astryx) | +1,803 | 사람과 에이전트가 같은 CLI와 문서를 쓰는 Meta의 React 디자인 시스템(베타) (지난주에도 등장) |

순위는 Star 증가 순이 아니라 트렌딩 페이지의 노출 순서다. 증가 폭이 가장 큰 것은 6위다.

## 이번 주 가장 주목할 프로젝트

1~3위는 지난주에 상세히 다뤘고 그 뒤 변경이 작은 기능 추가와 수정에 그쳐, 이번 주에는 4~6위를 다룬다.

### 1. n8n-io/nod

**전용 가상 컴퓨터의 브라우저로 웹 잡무를 대신하고, 요청 범위 밖의 행동은 먼저 묻는 개인 에이전트다.**

워크플로 자동화 도구 n8n을 만든 팀의 데스크톱 앱이고, README는 n8n의 AI Assistant와는 별개라고 밝힌다. 문서에 따르면 Mac에서는 Ubuntu 가상 머신 안의 Docker로 작업 공간과 Chromium 브라우저를 따로 돌리고, Windows는 WSL 2를 쓴다. 2026년 9월에 만들어졌고 총 Star는 약 5,250개다. README가 밝힌 상태는 "research preview"다.

**주요 특징**

- **모델 선택:** README에 따르면 OpenAI·Anthropic·Gemini 등의 API나 ChatGPT Plus·Pro 계정을 쓴다. Ollama 같은 로컬 모델은 도구 호출과 64k 이상의 컨텍스트가 필요하다.
- **승인 검사:** 무언가를 바꿀 수 있는 동작마다 서버가 모델 기반 검사를 돌린다. 요청한 결과에 필요한 단계는 진행하고 그 밖의 일은 승인을 기다린다. 검사에는 기본적으로 사용자가 고른 모델을 가장 낮은 추론 설정으로 쓴다.
- **비밀값 분리:** 모델 공급자 키는 작업 공간과 브라우저 밖에 둔다. Vault는 비밀번호·카드 번호를 서버가 페이지에 직접 입력해 모델이 값을 받지 않는다. [v0.10.0](https://github.com/n8n-io/nod/releases/tag/nod-v0.10.0)(11-27)부터는 로그인을 유지하는 브라우저 하나를 작업별 탭으로 나눠 쓴다.

**활용 가능성:** 청구서 확인이나 구독 해지 같은 반복 웹 잡무를 맡기려는 개인에게 맞는다. 절차가 정해진 업무라면 n8n 워크플로가 대안이다. 사용 정보 수집이 기본으로 켜져 있어 `NOD_ANALYTICS_ENABLED=false`나 설정에서 끈다. [개인정보 문서](https://github.com/n8n-io/nod/blob/main/docs/src/content/docs/trust/privacy.md)에 따르면 기본 앱 연결은 Composio를 거치고, Composio가 호출 내용을 최대 1년 보관할 수 있다. README의 "226개 과제 98% 완료"는 자체 모의 환경 결과이고 README도 보장이 아니라고 밝힌다. 모델이 약 이름을 바꾸고 없는 회의를 지어냈다는 [이슈 #1509](https://github.com/n8n-io/nod/issues/1509)도 열려 있다.

**GitHub:** <https://github.com/n8n-io/nod>

### 2. alibaba/open-code-review

**리뷰 대상 선별과 줄 번호 매칭은 코드로 하고, 실제 검토는 LLM 하위 에이전트에 맡기는 코드 리뷰 CLI다.**

Alibaba의 사내 AI 코드 리뷰 도구를 공개한 것이다. README에 따르면 지난 2년간 사내 개발자 수만 명이 썼다. Go로 작성됐고 총 Star는 약 5만 7천 개다. 지난주 목록에도 있었지만 상세히 다루지 않았다.

**주요 특징**

- **역할 분담:** 바이너리·`.env`·테스트 파일 걸러내기, 파일별 규칙 배정, 의견을 diff 줄 번호에 맞추는 일은 코드가 한다. 관련 파일을 최대 10개씩 묶는 일은 아키텍처 문서상 LLM 호출 한 번으로, README가 '결정적 단계'로 소개한 것과 다르다. 70개 규칙 파일은 모델에게 주는 점검 목록이지 정적 분석기가 아니다.
- **위임 모드:** `ocr delegate`는 파일 목록과 규칙만 내주고, Claude Code나 Codex 같은 에이전트가 자기 모델로 검토한다. OCR 쪽에는 모델 설정이 필요 없다. `ocr review --preview`로 토큰을 쓰지 않고 검토 대상을 먼저 볼 수 있다.
- **이번 주 변경:** [v1.14.0](https://github.com/alibaba/open-code-review/releases/tag/v1.14.0)(11-21)이 동작·영향 분석 옵션 `--analysis`와 심각도 순 정렬을 넣었다. 실패한 리뷰에 GitLab CI가 통과 표시를 달던 문제도 고쳤다. 결과는 JSON이나 SARIF로 받는다.

**활용 가능성:** PR마다 같은 기준의 1차 리뷰를 CI에 붙이려는 팀에 맞는다. README에 따르면 자체 벤치마크 [AACR-Bench](https://github.com/alibaba/aacr-bench)(PR 200개)에서 Claude-4.6-Opus 기준 정밀도는 OCR 33.90%, Claude Code 7.23%였고 재현율은 20.00%와 28.90%였다. Alibaba가 만든 벤치마크이고 측정 버전은 v1.3.1이다. 놓치는 결함이 더 중요하면 코딩 에이전트에 직접 리뷰를 시키는 편이 낫다. FAQ에 따르면 diff를 설정한 모델로 보내며 비밀값을 가리는 기능은 없다. `.aws/credentials` 같은 파일이 제외 대상에 없다는 [이슈 #2096](https://github.com/alibaba/open-code-review/issues/2096)과, GitHub Action이 빈 범위를 검토하고 통과 요약을 남긴다는 [이슈 #2074](https://github.com/alibaba/open-code-review/issues/2074)가 열려 있다.

**GitHub:** <https://github.com/alibaba/open-code-review>

### 3. mvanhorn/last30days-skill

**한 주제의 최근 30일 반응을 Reddit·X·YouTube·HN·Polymarket 등에서 모아 출처 링크와 함께 요약하는 리서치 스킬이다.**

이번 주 TOP 10에서 Star 증가가 가장 컸고(+4,898), 9개 재등장 프로젝트 중 지난주보다 증가 폭이 커진 유일한 프로젝트다. README에 따르면 Claude Code 플러그인 외에 `npx skills`로 Codex·Cursor 등에도 넣는다. 검색 계획과 최종 요약은 호스트 에이전트가 쓰고, 스킬의 엔진은 수집과 순위를 맡는다. MIT 라이선스이고 총 Star는 약 7만 7천 개다.

**주요 특징**

- **키 없이 시작:** Reddit 공개 JSON, HN, Polymarket, GitHub는 키가 필요 없고 YouTube는 로컬 `yt-dlp`를 쓴다. TikTok·Instagram 등은 유료 ScrapeCreators API(README: "10,000 free calls, then PAYG")를 거친다.
- **실제 반응 수치:** 추천 수·좋아요·예측시장 확률로 순위를 매긴다. Reddit은 스레드를 다시 받아 실제 수치를 확인한다. 출처 표시는 별도 검증 단계가 아니라 `SKILL.md`의 규칙(인라인 인용, URL 추측 금지)이다.
- **이번 주 변경:** [v4.7.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.7.0)(11-26)에 SSRF·ReDoS·브라우저 쿠키 추출 등을 손본 보안 강화 PR 20여 개가 들어갔다. v4.8.0(11-27)은 중국 개발자 커뮤니티 Juejin을 선택형 소스로 추가했다.

**활용 가능성:** 제품 반응이나 기술 동향을 자주 조사하는 사람에게 맞는다. 대안인 에이전트 기본 웹 검색은 반응 수치를 덜 반영한다. SECURITY.md에 따르면 텔레메트리는 없다. 다만 X를 무료로 쓰는 경로는 동의를 받아 브라우저의 X 로그인 쿠키(`auth_token`, `ct0`)를 읽고, Reddit 로그인 모드는 문서 스스로 약관 위반과 계정 위험을 경고한다. 주제가 회사 이름처럼 보이면 그 텍스트가 Wikidata로 자동 전송된다.

**GitHub:** <https://github.com/mvanhorn/last30days-skill>

## 이번 주 GitHub 기술 트렌드

### ① 상위권이 고정되고, 관심은 빠른 갱신으로 이어진다

재등장한 9개의 Star 증가 합계는 29,634개에서 17,394개로 줄었다. 대신 지난 글 이후 nod는 10번, plannotator는 6번, last30days-skill은 3번 릴리스했다. 새 출시보다 기존 도구의 갱신이 목록을 채운 주다.

### ② 에이전트에게 행동을 맡기되 문턱을 둔다

nod는 요청 범위 밖의 행동마다 승인을 받는다. plannotator의 Ship([v0.29.4](https://github.com/backnotprop/plannotator/releases/tag/v0.29.4))은 에이전트가 PR을 병합까지 맡는 기능인데 기본값이 꺼져 있다. 문턱의 높이는 아직 조정 중이다. nod에는 클릭마다 묻는다는 불만(#699)과 허용 규칙을 무시하고 묻는다는 보고(#1635)가 함께 열려 있다.

### ③ 에이전트 도구 자체의 신뢰성이 이슈 목록에 드러난다

open-code-review의 빈 범위 통과 보고(#2074, #2075)와 비밀 경로 누락 이슈(#2096), nod의 출력 왜곡 보고(#1509), last30days-skill의 보안 강화 묶음(v4.7.0)이 같은 주에 나왔다. 검토하고 행동하는 도구도 따로 검증해야 한다.

## 개발·업무 활용 관점 평가

| 프로젝트 | 활용 분야 | 검토 우선순위 | 이유 |
|---|---|---|---|
| open-code-review | PR 1차 리뷰 | 높음 | `--preview`와 위임 모드로 비용 없이 시험할 수 있다. 빈 범위 통과 이슈는 확인한다 |
| last30days-skill | 시장·반응 조사 | 중간 | 키 없이 시작할 수 있다. X 쿠키·Reddit 로그인 경로는 쓰지 않는 편이 낫다 |
| chrome-devtools-mcp | 웹 디버깅 | 중간 | [v1.14.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.14.0)(11-24)에 네트워크 요청 차단 모킹이 들어갔다. 전용 브라우저 프로필을 쓴다 |
| nod | 개인 웹 잡무 | 낮음 | research preview이고 사용 정보 수집이 기본으로 켜져 있다. 업무 계정 연결은 미룬다 |

**이번 주 추천 프로젝트: open-code-review.** 위임 모드는 쓰던 코딩 에이전트의 모델을 그대로 써서 키를 따로 준비하지 않아도 된다. JSON·SARIF 출력과 GitHub Action·GitLab CI 예시가 있어 파이프라인에 붙이기 쉽다. README가 재현율이 낮다고 밝히니 사람 리뷰 대신이 아니라 1차 필터로 쓴다.

## 종합 분석 및 시사점

**확인된 사실:** 10개 모두 AI 에이전트 관련이고 9개가 지난주에도 있었다. 이번 조회 때 트렌딩 페이지에는 저장소가 15개뿐이었다. GitHub API 기준 라이선스는 Apache-2.0 6개, MIT 4개이고, 6개가 2026년에 만들어졌다.

**분석과 해석:** 큰 신작이 없는 주에 기존 프로젝트가 잦은 릴리스로 자리를 지킨 것으로 본다. 새로 오른 nod가 코딩이 아닌 일상 업무 에이전트라는 점은 에이전트 도구의 대상이 개발자 밖으로 넓어지는 신호로 읽힌다. 한 주 사례라 단정하기는 이르다.

**실무적 제안:** 행동하는 에이전트는 전용 계정과 전용 브라우저 프로필로 시작하고, 사용 정보 수집과 외부 전송 설정을 먼저 확인한다. 리뷰 도구는 통과 표시만 믿지 말고 실제로 검토한 파일 수를 로그에서 본다. 릴리스가 잦은 도구는 버전을 고정한다.

**남은 불확실성:** Star 증가는 관심의 크기일 뿐 사용량이나 품질이 아니다. 벤치마크는 재현하지 않았다. nod 문서는 공식 사이트 대신 저장소의 문서 원본으로 읽었다. 트렌딩에 15개만 오른 이유는 모른다. 지난주와 조회 시각(14:29, 10:00)이 달라 주간 비교는 대략적이다.

## 참고자료

- [GitHub Weekly Trending](https://github.com/trending?since=weekly)
- [backnotprop/plannotator](https://github.com/backnotprop/plannotator)
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
- [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)
- [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)
- [meta/astryx](https://github.com/meta/astryx)

조사 및 확인일: 2026-11-30
