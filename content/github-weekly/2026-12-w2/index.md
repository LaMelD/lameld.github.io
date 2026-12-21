---
title: "2026-12 2주차 GitHub 주간의 프로젝트"
date: 2026-12-21T10:00:00+09:00
tags: [github-weekly, github, agent-skills, plugins, security, windows]
description: "주간 Star 증가 순으로 다시 매긴 이번 주 GitHub 트렌딩 TOP 10은 Orca가 3주 연속 1위를 지킨 가운데, Rust로 만든 Windows 작업 관리자 Argus가 2위에 오르고 에이전트용 스킬·플러그인 묶음이 여럿 자리를 차지했다."
---

> 조사 기준: 2026-12-21 10:00 KST · [GitHub Weekly Trending](https://github.com/trending?since=weekly) · 전체 언어 · 트렌딩 목록 전체를 주간 Star 증가 순으로 정렬. 주차는 집계 기간(지난주 월~일)의 월요일이 그 달의 몇 번째 월요일인지로 센 것이고 GitHub 공식 주차가 아니다. 주간 Star 증가는 조회 시점 값이며, 저장소를 설치하거나 실행해 보지는 않았다.

## 핵심 요약

- **Orca가 3주 연속 1위다.** 주간 Star 증가가 19,558개로 지난주(19,830개)와 비슷하고, 2위 Argus(11,319개)보다 8천 개 넘게 많다.
- **2·3위는 AI 도구가 아니다.** Windows 작업 관리자 Argus와 성인 콘텐츠 클라이언트 Hentai-Park로, 둘 다 2026년 10월에 만든 개인 계정의 AGPL-3.0 저장소다.
- **코딩 에이전트용 스킬·플러그인 묶음이 여럿 올랐다.** 스킬은 에이전트가 필요할 때 읽는 작업 지침 파일(`SKILL.md`) 묶음이고, 플러그인은 스킬과 MCP 서버·훅 등을 한 번에 설치하게 묶은 패키지다. MCP(Model Context Protocol)는 에이전트가 외부 프로그램의 기능을 불러 쓰게 하는 표준 연결 방식이다. mattpocock/skills, openai/plugins, cinetic이 이 쪽이다.
- **지난 글의 표와 겹치는 것은 3개다.** orca, Decepticon, magnitude가 남았고, Decepticon은 10위에서 4위로 올랐다.

## GitHub 주간 인기 프로젝트 TOP 10

| 순위 | 프로젝트 | 주간 Star 증가 | 핵심 기능 요약 |
|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +19,558 | 코딩 에이전트 여럿을 작업 공간별로 나란히 돌리고 봇을 붙인 IDE (지난주에도 등장) |
| 2 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | +11,319 | Rust와 GPUI Kit으로 만든 Windows 작업 관리자, 30일 사용 기록과 하드웨어 센서 표시 |
| 3 | [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | +10,070 | 제3자 사이트의 성인 콘텐츠(18+)를 모아 보는 크로스플랫폼 클라이언트 |
| 4 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +9,491 | 레드팀 작전을 계획·수행하는 자율 에이전트와 도구 실행 환경 (지난주에도 등장) |
| 5 | [mattpocock/skills](https://github.com/mattpocock/skills) | +7,773 | 요구 정리·TDD·디버깅·설계 점검을 담은 코딩 에이전트용 스킬 39개 |
| 6 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | +4,725 | 도구 출력을 로컬 샌드박스와 SQLite 색인에 두고 필요한 부분만 넘기는 에이전트 플러그인 |
| 7 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +4,510 | 모델을 GPU·RAM·SSD에 나눠 올려 개인 PC에서 돌리는 로컬 추론 엔진 (지난주에도 등장) |
| 8 | [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | +4,495 | Claude Code 기능별 사용법과 설정 예시를 모은 참고 저장소 |
| 9 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +4,287 | 코딩 에이전트가 제품 소개 영상과 모션 그래픽을 코드로 만들게 하는 스킬 |
| 10 | [openai/plugins](https://github.com/openai/plugins) | +3,746 | Figma·Notion·Expo 등 Codex 플러그인 예시 65개를 모은 OpenAI 저장소 |

트렌딩 목록에 오른 15개 중 주간 Star 증가 순이며, GitHub 페이지의 노출 순서와는 다르다.

## 이번 주 가장 주목할 프로젝트

1위 orca는 11월 5주차 글에서 상세히 다뤘다. 이번 주 릴리스도 v1.4.310~v1.4.316으로 같은 1.4 계열의 점진적 추가라 새 진전으로 보지 않는다. 3위 Hentai-Park는 성인 콘텐츠 클라이언트라 이 시리즈의 개발·업무 활용 관점과 맞지 않아 표에만 싣는다. 그래서 2·4·5위를 다룬다. 날짜는 따로 적지 않으면 UTC 기준이다.

### 1. Ray-lea/Argus

**Windows 기본 작업 관리자를 대신하도록 만든, 사용 기록과 하드웨어 센서까지 보여 주는 Rust 데스크톱 앱이다.**

개인 계정 저장소로, 2026년 10월에 만들어졌고 AGPL-3.0 라이선스에 총 Star는 약 2만 9,200개다. Rust로 Windows API를 직접 부르고 화면은 GPUI Kit으로 그리며, `Ctrl+Shift+Esc`에 반응하도록 기본 작업 관리자를 바꿔 끼울 수 있다. README에 따르면 빈 PC에서 잰 중앙값으로 페이지 전환·정렬이 28~52ms(기본 작업 관리자 127~871ms), 첫 실행이 739ms(2,970ms)다.

**주요 특징**

- **기록과 문제 찾기:** 자원 사용 기록을 기본 30일 보관해 지난 시점에 가장 바빴던 프로세스를 다시 볼 수 있다. 파일을 잡고 있는 프로세스 찾기, 포트·연결 조회도 들어 있다.
- **센서와 AI 연결:** 선택형 "커널 센서"를 켜면 서명된 PawnIO 드라이버로 CPU 온도 등을 읽는다. "AI 클라이언트 접근"을 켜면 MCP로 프로세스·기록을 넘기며, 명령줄·실행 계정·네트워크 연결·하드웨어 일련번호는 넘기지 않는다고 릴리스 노트는 밝힌다.
- **이번 주 변경:** [v0.9.0](https://github.com/Ray-lea/Argus/releases/tag/v0.9.0)(12-17)이 메모리·GPU 상세, 프로세스의 핸들·파일·DLL·스레드를 보는 검사 창, 하이브리드 CPU에서 성능 코어·효율 코어를 고르는 설정을 넣었다. 특권 서비스 프로토콜과 기록 파일 형식이 바뀌어 0.8.0 이전 버전은 새 기록을 읽지 못한다.

**활용 가능성:** Windows PC가 왜 느려졌는지 지난 시점까지 거슬러 보고 싶은 개발자·관리자에게 맞는다. Sysinternals Process Explorer, System Informer가 대안이다. [설치 문서](https://github.com/Ray-lea/Argus/blob/main/docs/start/install.md)는 릴리스마다 `SHA256SUMS.txt`를 제공하고, 특권 서비스는 바꿔치기 위험 때문에 설치판에서만 쓰라고 경고한다. 커널 드라이버를 쓰는 기능은 회사 PC라면 보안 정책을 먼저 확인한다.

**GitHub:** <https://github.com/Ray-lea/Argus>

### 2. BitterSecurity/Decepticon

**정찰부터 권한 상승·내부 이동까지 실제 공격 흐름을 따라가는 자율 레드팀 에이전트다.**

BitterSecurity 조직 저장소로, 2025년 6월에 만들어졌고 Apache-2.0 라이선스에 총 Star는 약 2만 1,100개다. 지난주 10위(3,924개)에서 이번 주 9,491개로 늘었다. 레드팀은 승인을 받고 공격자처럼 움직여 방어를 점검하는 일이다. README에 따르면 공격 단계별 전문 에이전트 16개가 목표마다 새 컨텍스트로 일하고, 모든 명령은 관리망과 분리된 네트워크의 Kali Linux 샌드박스 안에서 돈다.

**주요 특징**

- **승인 범위부터 시작:** README는 모든 Red 작전이 운영자가 승인한 대상과 교전 규칙(RoE)에서 시작한다고 설명한다. 선택형 계획 모드와 [작전 흐름 문서](https://github.com/BitterSecurity/Decepticon/blob/main/docs/engagement-workflow.md)가 있고, `/mode blue`로 방어 조사 모드도 고를 수 있다.
- **구성:** 기본 실행은 LiteLLM·PostgreSQL·Neo4j·LangGraph와 샌드박스를 Docker Compose로 띄우고, BloodHound CE·Sliver C2 같은 도구는 필요할 때만 올린다. `decepticon mcp serve`로 Claude Code·Codex에 MCP 서버로 붙일 수도 있다.
- **이번 주 변경:** 마지막 릴리스는 v2.2.2(10-28)지만 이번 주 커밋이 100개를 넘었다. 로드맵 1순위인 Rust 이식과 데스크톱 앱 작업이 이어지고 있고, 설치되는 것은 아직 Python CLI와 Compose 스택이다.

**활용 가능성:** 서면 승인을 받은 대상을 점검하는 보안팀과 침투 테스트 연구자에게만 해당한다. PentestGPT, Strix 같은 AI 침투 테스트 도구가 대안이다. README가 내세우는 XBOW 검증 벤치마크 104개 중 102개 통과는 업체 측 수치이고 재현하지 않았다. 설치가 `curl … | bash` 원격 스크립트이고 샌드박스를 Docker 소켓으로 다루므로, 업무 PC가 아니라 분리된 전용 머신에서 돌리는 편이 안전하다.

**GitHub:** <https://github.com/BitterSecurity/Decepticon>

### 3. mattpocock/skills

**요구 정리, TDD, 디버깅, 설계 점검처럼 에이전트가 자주 무너지는 지점을 작은 스킬로 나눠 둔 모음이다.**

개인 계정 저장소로, 2026년 2월에 만들어졌고 MIT 라이선스에 총 Star는 약 35만 3,900개다. 트리에는 `SKILL.md`가 39개 있다(engineering 20개, productivity 7개, misc 3개, 작업 중인 in-progress 9개). README는 GSD·Spec-Kit처럼 과정을 통째로 맡는 방법론 대신 작고 고쳐 쓰기 쉬운 스킬을 조합하는 쪽을 택했다고 설명한다.

**주요 특징**

- **먼저 묻게 하기:** 가장 인기 있다고 소개하는 `/grill-me`·`/grill-with-docs`는 작업 전에 에이전트가 사용자에게 자세히 질문하게 한다. 후자는 프로젝트 용어집과 설계 결정 기록(ADR)도 함께 만든다.
- **피드백 고리:** `/tdd`는 실패하는 테스트를 먼저 쓰고 고치는 레드-그린-리팩터 순서를, `/diagnosing-bugs`는 단계별로 막아 둔 디버깅 절차를 지킨다. `/improve-codebase-architecture`는 모듈을 깊게 만들 후보를 찾아 준다.
- **설치와 이번 주 변경:** Claude Code·Codex·Copilot 플러그인이나 설치 명령으로 받고 저장소마다 `/setup-matt-pocock-skills`를 한 번 돌린다. 이번 주 커밋은 13개로, setup-pre-commit 스킬 삭제(12-14)와 chief-of-staff 스킬의 `ea` 개명(12-15) 등이 있다.

**활용 가능성:** Claude Code·Codex로 실제 제품 코드를 고치는 개발자에게 맞는다. superpowers 같은 스킬 묶음이나 직접 쓴 CLAUDE.md·AGENTS.md가 대안이다. 플러그인은 스스로 업데이트되므로 이번 주처럼 스킬이 지워지거나 이름이 바뀌면 동작이 달라진다. README가 안내하는 대로 커밋 SHA로 고정해 복사하고, in-progress 스킬은 미완성으로 본다.

**GitHub:** <https://github.com/mattpocock/skills>

## 이번 주 GitHub 기술 트렌드

### ① 스킬·플러그인이 배포 단위가 됐다

5위 mattpocock/skills와 9위 cinetic은 스킬을 Claude Code·Codex 플러그인 마켓플레이스로 배포하고, 10위 openai/plugins는 Codex 플러그인 예시 65개를 모았다.

### ② 에이전트의 컨텍스트와 정렬을 관리하는 도구

6위 context-mode는 도구 출력을 컨텍스트 밖에 두고, mattpocock/skills는 질문과 용어집으로 사용자와 에이전트의 이해를 맞춘다. 에이전트에게 무엇을 얼마나 보여 줄지가 관심사다.

### ③ AI 밖의 클라이언트 앱도 상위권에 올랐다

2위 Argus와 3위 Hentai-Park는 에이전트 도구가 아닌 데스크톱·모바일 클라이언트다. 다만 Argus도 MCP로 시스템 기록을 AI 클라이언트에 넘기는 기능을 넣었다.

## 개발·업무 활용 관점 평가

| 프로젝트 | 활용 분야 | 검토 우선순위 | 이유 |
|---|---|---|---|
| mattpocock/skills | 코딩 에이전트 작업 절차 | 높음 | MIT이고 스킬이 작아 읽고 고쳐 쓰기 쉽다. 커밋으로 고정해 쓴다 |
| Argus | Windows PC 진단 | 높음 | 30일 기록과 파일 점유·포트 조회가 문제 찾기에 바로 쓰인다 |
| context-mode | 에이전트 컨텍스트 절약 | 중간 | 로컬에서 돈다. Elastic License 2.0이라 남에게 호스팅 서비스로 제공하는 데는 제약이 있다 |
| openai/plugins | Codex 플러그인 작성 | 중간 | 매니페스트와 구성 예시를 그대로 참고할 수 있다 |
| Decepticon | 승인된 레드팀 점검 | 낮음 | 보안 담당자에게만 해당하며 서면 승인을 받은 대상에만 쓴다 |

**이번 주 추천 프로젝트: mattpocock/skills.** 에이전트가 요구를 잘못 알아듣거나 테스트 없이 코드를 쏟아내는 문제는 흔하고, 스킬 하나가 마크다운 파일 하나라 도입 전에 다 읽어 볼 수 있다. `/grill-me`와 `/tdd`부터 저장소 하나에 넣어 본다.

## 종합 분석 및 시사점

**확인된 사실:** 이번 조회 때 트렌딩 페이지에는 15개가 올랐고, Star 증가 상위 10개의 합계는 79,974개로 지난 글(74,708개)보다 많다. 지난 글의 표와 겹치는 저장소는 3개다. 라이선스는 MIT 4개, AGPL-3.0 2개, Apache-2.0 2개, Elastic License 2.0 1개이고 openai/plugins에는 라이선스 정보가 없다. 8개가 2026년에 만들어졌고, 6개는 개인 계정, 4개는 조직 계정 저장소다.

**분석과 해석:** 지난주의 로컬 추론·메모리 흐름은 magnitude의 증가가 8,800개에서 4,510개로 줄며 한발 물러났다. 대신 에이전트에게 지침과 도구를 얹는 스킬·플러그인이 늘었다. 상위 10개 중 AI와 무관한 앱이 2·3위인 것은 트렌딩이 AI 도구만의 무대는 아니라는 뜻으로 읽히지만, 한 주 목록이라 단정하기는 이르다.

**실무적 제안:** 스킬·플러그인은 자동 업데이트를 끄거나 커밋으로 고정하고, 들어오는 `SKILL.md`와 훅을 코드처럼 리뷰한다. 시스템 도구와 보안 도구는 원격 설치 스크립트보다 체크섬을 확인할 수 있는 릴리스 파일로 설치한다.

**남은 불확실성:** Star 증가는 관심의 크기일 뿐 사용량이나 품질이 아니다. Argus의 속도 비교와 Decepticon의 벤치마크는 재현하지 않았다. Argus·Hentai-Park가 왜 같은 주에 급등했는지는 확인하지 못했다. 지난 글은 상위 10개만 실어, 새로 오른 7개의 지난주 트렌딩 여부는 알 수 없다.

## 참고자료

- [GitHub Weekly Trending](https://github.com/trending?since=weekly)
- [stablyai/orca](https://github.com/stablyai/orca)
- [Ray-lea/Argus](https://github.com/Ray-lea/Argus)
- [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)
- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
- [mattpocock/skills](https://github.com/mattpocock/skills)
- [mksglu/context-mode](https://github.com/mksglu/context-mode)
- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
- [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- [openai/plugins](https://github.com/openai/plugins)

조사 및 확인일: 2026-12-21
