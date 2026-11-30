---
title: "2026-11 4주차 GitHub 주간의 프로젝트"
date: 2026-11-30T10:45:00+09:00
aliases: ["/github-weekly/2026-11-w5/"]
tags: [github-weekly, github, skills, video-editing, personal-agents, coding-agents]
description: "주간 Star 증가 순으로 다시 매긴 이번 주 GitHub 트렌딩 TOP 10은 상위 3개가 모두 에이전트 스킬이었고, 새로 오른 ffmpeg-skill·nod·obsidian-skills는 영상 편집·웹 잡무·노트처럼 코드 밖의 일을 에이전트에 맡긴다."
---

> 조사 기준: 2026-11-30 10:45 KST · [GitHub Weekly Trending](https://github.com/trending?since=weekly) · 전체 언어 · 트렌딩 목록 전체를 주간 Star 증가 순으로 정렬. 주차는 집계 기간(지난주 월~일)의 월요일이 그 달의 몇 번째 월요일인지로 센 것이고 GitHub 공식 주차가 아니다. 주간 Star 증가는 조회 시점 값이며, 저장소를 설치하거나 실행해 보지는 않았다. 같은 날 10:00에 노출 순서로 올린 글을 이 기준으로 다시 썼다.

## 핵심 요약

- **Star 증가 순으로 세면 상위 3개가 모두 스킬이다.** last30days-skill, ffmpeg-skill, stitch-skills 순이고 10개 중 6개가 스킬을 배포한다. 페이지 노출은 15번째였던 ffmpeg-skill이 2위다.
- **새로 오른 3개는 코드 밖의 일을 맡는다.** 지난 글의 목록에 없던 ffmpeg-skill은 영상 편집, nod는 웹사이트 잡무, obsidian-skills는 노트 파일을 다룬다. 나머지 7개는 지난주에도 있었다.
- **1·2위는 개인 저장소다.** 6개는 Google 계열·n8n·Alibaba·Meta·Obsidian의 조직 계정이고 4개는 개인 계정이다.
- **용어:** 스킬(Agent Skills)은 에이전트가 필요할 때 읽는 작업 설명서 묶음(`SKILL.md`와 스크립트)이다. MCP(Model Context Protocol)는 에이전트가 외부 도구에 접속하는 규약이다. 개인 에이전트는 메일·일정·웹사이트 같은 일상 업무를 맡는 에이전트다.

## GitHub 주간 인기 프로젝트 TOP 10

| 순위 | 프로젝트 | 주간 Star 증가 | 핵심 기능 요약 |
|---|---|---|---|
| 1 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +4,898 | 최근 30일의 Reddit·X·YouTube·HN 반응을 모아 출처와 함께 요약하는 리서치 스킬 (지난주에도 등장) |
| 2 | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | +3,016 | 로컬 FFmpeg로 자르기·자막·음량을 처리하고 결과를 다시 재는 영상 편집 스킬·MCP 서버 |
| 3 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | +2,387 | Google의 AI 디자인 도구 Stitch를 코딩 에이전트에서 다루는 스킬 모음 (지난주에도 등장) |
| 4 | [n8n-io/nod](https://github.com/n8n-io/nod) | +2,065 | 전용 가상 머신의 브라우저로 웹 잡무를 처리하고 행동 전에 묻는 개인 에이전트 앱 |
| 5 | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | +1,958 | 규칙 기반 단계와 LLM 하위 에이전트를 섞은 코드 리뷰 CLI (지난주에도 등장) |
| 6 | [meta/astryx](https://github.com/meta/astryx) | +1,803 | 사람과 에이전트가 같은 CLI와 문서를 쓰는 Meta의 React 디자인 시스템(베타) (지난주에도 등장) |
| 7 | [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | +1,662 | 최신 웹 표준 사용법을 에이전트에 넣어 주는 스킬의 원본 저장소 (지난주에도 등장) |
| 8 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | +1,465 | Obsidian 마크다운·Bases·Canvas 파일과 CLI를 다루는 공식 스킬 모음 |
| 9 | [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | +1,370 | 에이전트의 계획·문서·diff에 의견을 달아 돌려보내는 로컬 검토 도구 (지난주에도 등장) |
| 10 | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | +1,220 | 개인 투자자의 시장 점검·위험 관리·매매 기록을 돕는 Claude 스킬 모음 (지난주에도 등장) |

트렌딩 목록에 오른 15개 중 주간 Star 증가 순이며, GitHub 페이지의 노출 순서와는 다르다.

## 이번 주 가장 주목할 프로젝트

1·2·4위를 다룬다. 3위 stitch-skills는 지난주에 상세히 다뤘고, 그 뒤로 새 릴리스 없이 스크립트 수정과 작은 기능 추가만 있어 건너뛴다. 릴리스 날짜는 UTC 기준이다.

### 1. mvanhorn/last30days-skill

**한 주제에 대한 최근 30일의 반응을 Reddit·X·YouTube·HN·Polymarket 등에서 모아 출처와 함께 요약하는 리서치 스킬이다.**

이번 주 Star 증가 1위이고, 지난주 목록에도 있었지만 상세히 다루지 않았다. README에 따르면 여러 플랫폼을 병렬로 검색해 반응 수치로 점수를 매기고 에이전트가 하나의 요약으로 정리한다. `npx skills`로 Codex·Cursor 등에도 넣는다. MIT 라이선스에 총 Star는 약 7만 7,500개다.

**주요 특징**

- **키 없이 시작:** Reddit 공개 JSON·HN·Polymarket·GitHub는 키가 필요 없고 YouTube는 로컬 `yt-dlp`를 쓴다. TikTok·Instagram 등은 무료 호출량을 넘기면 유료인 ScrapeCreators API를 거친다.
- **발견 모드:** "AI 에이전트에서 뭐가 뜨나"처럼 물으면 Reddit·HN·Digg 목록을 훑어 떠오르는 주제 5~10개를 낸다.
- **이번 주 변경:** [v4.7.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.7.0)(11-26)에 SSRF·브라우저 쿠키 추출 등을 손본 `security:` PR 21개가 들어갔다. v4.8.0(11-27)은 중국 개발자 커뮤니티 Juejin을 선택형 소스로 더했다.

**활용 가능성:** 제품 반응이나 기술 동향을 자주 조사하는 사람에게 맞는다. 에이전트의 기본 웹 검색으로도 조사는 되지만, 이 스킬은 플랫폼별 반응 수치를 순위에 쓴다. [SECURITY.md](https://github.com/mvanhorn/last30days-skill/blob/main/SECURITY.md)에 따르면 텔레메트리는 없다. 다만 기본 `auto` 모드는 셸에 있는 `OPENAI_API_KEY` 같은 키를 다른 도구용이라도 찾아 쓰고, 주제와 발췌문을 그 공급자에 보낸다. 주제가 회사나 사람 이름처럼 보이면 따로 켜지 않아도 Wikidata로 전송된다.

**GitHub:** <https://github.com/mvanhorn/last30days-skill>

### 2. kajisho5/ffmpeg-skill

**코딩 에이전트가 내 컴퓨터의 FFmpeg로 영상을 편집하고, 결과 파일을 다시 재서 확인하게 하는 도구 모음이다.**

일본의 영상·스트리밍 엔지니어(GitHub 프로필 기준)가 만든 개인 저장소로, 스킬과 MCP 서버를 함께 낸다. README에 따르면 공개 도구 41개가 Python 표준 라이브러리만으로 작성됐고 클라우드나 API 키 없이 돈다. 2026년 9월에 만들어졌고 MIT 라이선스에 총 Star는 약 1만 2,700개다.

**주요 특징**

- **재고 나서 확인:** `probe.py`로 길이·프레임레이트·HDR·오디오 구성을 잰 뒤 작업하고, 결과를 다시 측정해 `verified`로 표시한다. 화면이 바뀌면 `look.py`가 프레임을 모은 이미지를 에이전트가 직접 본다. README는 저장소에 피사체 인식 기능은 없다고 밝힌다.
- **정해진 인자와 계약:** 셸을 거치지 않고 호출자가 필터 그래프를 넘길 수도 없다. `contract --json`이 도구별 입출력과 검증 방법을 밝히고, MCP 도구 목록도 여기서 만든다.
- **플랫폼별 내보내기:** `render.py --template tiktok`처럼 템플릿 하나로 화면비, 앱 UI를 피한 자막 위치, 음량, 결과 검사를 한 번에 한다. 결과는 한국어도 지원하는 로컬 리뷰 페이지에서 보고 고칠 점을 에이전트에 돌려준다.

**활용 가능성:** 강연·인터뷰 영상을 세로 쇼츠로 자르고 자막을 입히는 일을 반복하는 사람에게 맞는다. 에이전트가 ffmpeg 명령을 직접 짜는 것과 달리 측정·검증 절차가 정해져 있고, 영상을 새로 그리는 일이면 Remotion이 대안이다. 갱신이 매우 빠르다. 11-20에 4.0.0이 나온 뒤 11월 23~29일(KST)에만 49번 릴리스했고, README도 태그 버전을 고정하라고 권한다. 41개 중 29개는 아직 베타다. `setup` 명령은 FFmpeg가 없으면 `apt-get` 등을 실행한다(`--no-ffmpeg`로 끈다). [SECURITY.md](https://github.com/kajisho5/ffmpeg-skill/blob/main/SECURITY.md)에 따르면 네트워크 접속은 없지만 작업 경로 제한(`FFMPEG_SKILL_ROOTS`)은 직접 켜야 한다.

**GitHub:** <https://github.com/kajisho5/ffmpeg-skill>

### 3. n8n-io/nod

**전용 가상 컴퓨터의 브라우저로 웹 잡무를 대신하고, 요청하지 않은 행동은 먼저 묻는 개인 에이전트다.**

n8n 팀의 데스크톱 앱으로, README는 청구서 챙기기나 무료 체험 해지 같은 일을 실제 웹사이트에서 한다고 소개한다. 문서에 따르면 Mac에서는 가상 머신 안에서 작업 공간과 브라우저를 따로 돌리고, Windows 11에서는 WSL 2가 필요하다. Apache-2.0 라이선스에 총 Star는 약 5,260개이며, README가 밝힌 상태는 "research preview"다.

**주요 특징**

- **모델 선택:** OpenAI·Anthropic·Gemini 등 20곳 넘는 공급자의 API나 ChatGPT Plus·Pro 계정을 쓴다.
- **서버의 승인 검사:** 행동 검사, 비밀값 입력(Vault), 지출 한도가 프롬프트가 아니라 서버에서 돈다. Vault는 비밀번호·카드 번호를 모델에 넘기지 않고 웹사이트에 직접 넣는다.
- **이번 주 변경:** [v0.10.0](https://github.com/n8n-io/nod/releases/tag/nod-v0.10.0)(11-27)부터 로그인을 유지하는 브라우저 하나를 작업별 탭으로 나눠 쓰고, 목록·일정·메시지 초안을 카드로 보여 준다.

**활용 가능성:** 반복되는 웹 잡무를 맡기려는 개인에게 맞고, 절차가 정해진 업무라면 n8n 워크플로가 더 예측 가능하다. [개인정보 문서](https://github.com/n8n-io/nod/blob/main/docs/src/content/docs/trust/privacy.md)에 따르면 사용 정보 공유가 새 사용자에게 기본으로 켜져 있다. 기본 서비스로 연결한 앱은 Composio가 호출 내용을 최대 1년 로그에 남길 수 있다. README의 "226개 과제 98% 완료"는 모의 환경의 자체 결과이고, README도 보장이 아니라고 적었다. 모델이 약 이름을 바꾸고 없는 회의를 지어냈다는 [이슈 #1509](https://github.com/n8n-io/nod/issues/1509)도 열려 있다.

**GitHub:** <https://github.com/n8n-io/nod>

## 이번 주 GitHub 기술 트렌드

### ① Star 증가로 다시 세면 스킬이 위를 차지한다

상위 3개인 last30days-skill·ffmpeg-skill·stitch-skills가 모두 스킬이고, modern-web-guidance-src·obsidian-skills·claude-trading-skills까지 10개 중 6개가 스킬을 배포한다. 반대로 노출 순서 1위였던 plannotator는 Star 증가로는 9위다.

### ② 에이전트에게 맡기는 일이 코드 밖으로 넓어진다

ffmpeg-skill은 영상, obsidian-skills는 노트, nod는 웹 잡무, last30days-skill은 여론 조사, claude-trading-skills는 투자 점검을 맡는다. 이번 주 새로 오른 3개가 모두 이쪽이다.

### ③ 배포는 공식 플러그인 디렉터리로 모이고, 갱신은 잦아진다

obsidian-skills는 [1.2.2](https://github.com/obsidianmd/obsidian-skills/releases/tag/1.2.2)(11-25)에서 Claude 공식 플러그인 디렉터리에 올랐고, README는 ChatGPT·Cursor·Kiro 등의 공식 플러그인 경로도 안내한다. 한편 ffmpeg-skill은 한 주에 49번, nod는 11-27 하루에 4번 릴리스했다.

## 개발·업무 활용 관점 평가

| 프로젝트 | 활용 분야 | 검토 우선순위 | 이유 |
|---|---|---|---|
| ffmpeg-skill | 영상 편집·숏폼 | 높음 | 로컬에서만 돌고 결과를 다시 잰다. 태그 버전을 고정한다 |
| obsidian-skills | 노트·문서 관리 | 높음 | Obsidian 팀이 관리하고 범위가 파일 형식으로 좁다 |
| open-code-review | PR 1차 리뷰 | 중간 | `--preview`로 토큰 없이 범위를 본다. README가 재현율이 낮다고 밝힌다 |
| last30days-skill | 시장·반응 조사 | 중간 | 키 없이 시작한다. 셸의 API 키를 쓰는 재순위와 X 쿠키 경로는 먼저 확인한다 |
| nod | 개인 웹 잡무 | 낮음 | research preview이고 사용 정보 공유가 기본값이다. 업무 계정은 미룬다 |

**이번 주 추천 프로젝트: kajisho5/ffmpeg-skill.** 영상 편집은 에이전트가 그럴듯한 ffmpeg 명령을 짜고 결과를 열어 보지 않기 쉬운 일인데, 이 도구는 측정과 검증을 도구 단계에서 강제한다. `--dry-run`으로 명령을 먼저 볼 수 있어 시험 부담도 작다. 화면 내용과 자막 가독성은 재지 못한다고 README가 밝히므로 결과물은 사람이 본다.

## 종합 분석 및 시사점

**확인된 사실:** 이번 조회 때 트렌딩 페이지에는 15개가 올랐고, Star 증가 상위 10개의 합계는 21,844개다. 10개 모두 AI 에이전트 관련이고 7개는 지난 글에도 있었다. GitHub API 기준 라이선스는 MIT와 Apache-2.0이 5개씩이고, 8개가 2026년에 만들어졌다. ffmpeg-skill의 기여자 목록에는 작성자와 릴리스 봇 다음으로 `claude` 계정의 커밋(250개)이 많다.

**분석과 해석:** 관심이 별도 앱보다 쓰던 에이전트에 얹는 스킬로 모이는 것으로 본다. 설치가 쉽고 에이전트를 바꾸지 않아도 되기 때문일 것이다. 1·2위가 개인 저장소이고 ffmpeg-skill처럼 에이전트와 함께 빠르게 내보내는 사례가 있어, 만드는 문턱도 낮아진 것으로 읽힌다. 한 주 사례라 단정하기는 이르다.

**실무적 제안:** 스킬을 들이기 전에 SECURITY·PRIVACY 문서에서 외부 전송, 쿠키·API 키 사용, 패키지 관리자 실행 여부를 본다. 릴리스가 잦으면 버전을 고정하고, 내 파일을 다루는 스킬은 작업 폴더를 좁혀서 시작한다.

**남은 불확실성:** Star 증가는 관심의 크기일 뿐 사용량이나 품질이 아니다. README의 성능·완료율 수치는 재현하지 않았다. ffmpeg-skill은 Windows에서 실제 영상 전체 테스트와 다른 사람의 설치 재현이 아직 없다고 README가 밝힌다. 지난 글은 노출 순서로 10개만 실어, 새로 오른 3개가 지난주 트렌딩에 아예 없었는지는 알 수 없다.

## 참고자료

- [GitHub Weekly Trending](https://github.com/trending?since=weekly)
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- [meta/astryx](https://github.com/meta/astryx)
- [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)
- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills)
- [backnotprop/plannotator](https://github.com/backnotprop/plannotator)
- [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

조사 및 확인일: 2026-11-30
