---
title: "2026-11 5주차 GitHub 주간의 프로젝트"
date: 2026-12-07T11:26:00+09:00
tags: [github-weekly, github, coding-agents, skills, design, security]
description: "주간 Star 증가 순으로 다시 매긴 이번 주 GitHub 트렌딩 TOP 10은 에이전트 여럿을 나란히 돌리는 IDE Orca가 2위의 두 배 가까이 앞섰고, 디자인 문서·다이어그램·생성형 UI처럼 에이전트에게 보이는 결과물을 맡기는 프로젝트가 4개였다."
---

> 조사 기준: 2026-12-07 11:26 KST · [GitHub Weekly Trending](https://github.com/trending?since=weekly) · 전체 언어 · 트렌딩 목록 전체를 주간 Star 증가 순으로 정렬. 주차는 집계 기간(지난주 월~일)의 월요일이 그 달의 몇 번째 월요일인지로 센 것이고 GitHub 공식 주차가 아니다. 주간 Star 증가는 조회 시점 값이며, 저장소를 설치하거나 실행해 보지는 않았다.

## 핵심 요약

- **1위 Orca가 혼자 앞서 나갔다.** 주간 Star 증가가 15,240개로 2위 Claude-BugHunter(7,983개)의 두 배에 가깝고, 상위 10개 합계(56,764개)의 4분의 1을 넘는다.
- **에이전트에게 화면과 그림을 맡기는 프로젝트가 4개다.** awesome-design-md(디자인 문서), diagram-design(다이어그램), openui(생성형 UI), stitch-skills(디자인 도구 연동)가 모두 이 쪽이다.
- **지난 글의 표와 겹치는 것은 2개뿐이다.** last30days-skill과 stitch-skills만 남고 8개가 바뀌었다. 노출 순서 1위인 anthropics/formal-math는 Star 증가로는 13위라 표에 없다.
- **용어:** 스킬(Agent Skills)은 에이전트가 필요할 때 읽는 작업 설명서 묶음(`SKILL.md`와 스크립트)이다. git worktree는 한 저장소에서 작업 폴더를 여러 개 따로 꺼내는 기능으로, 에이전트 여럿이 서로의 변경을 건드리지 않게 하는 데 쓴다. 생성형 UI는 모델이 글 대신 화면 구성 요소를 출력하고 앱이 그것을 그리는 방식이다.

## GitHub 주간 인기 프로젝트 TOP 10

| 순위 | 프로젝트 | 주간 Star 증가 | 핵심 기능 요약 |
|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +15,240 | 코딩 에이전트 여럿을 작업 공간별로 나란히 돌리고 봇을 붙인 IDE |
| 2 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | +7,983 | 버그 바운티와 외부 레드팀 점검 방법론을 담은 Claude Code 스킬 85개 묶음 |
| 3 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | +5,939 | 유명 서비스의 색·글꼴·컴포넌트 규칙을 에이전트용 DESIGN.md로 정리한 모음 |
| 4 | [obra/superpowers](https://github.com/obra/superpowers) | +5,642 | 설계 질문→계획→하위 에이전트 구현·검토 순서를 스킬로 강제하는 개발 방법론 |
| 5 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | +4,658 | 54가지 다이어그램을 HTML+SVG 파일 하나로 그리는 에이전트 스킬 |
| 6 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +4,233 | 최근 30일의 Reddit·X·YouTube·HN 반응을 모아 출처와 함께 요약하는 리서치 스킬 (지난주에도 등장) |
| 7 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | +4,162 | 긴 영상에서 하이라이트를 골라 자막·표지를 입힌 숏폼으로 자르는 로컬 데스크톱 도구 |
| 8 | [thesysdev/openui](https://github.com/thesysdev/openui) | +3,232 | 모델이 출력하는 UI 언어와 렌더러를 묶은 생성형 UI 프레임워크 |
| 9 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | +2,853 | Google의 AI 디자인 도구 Stitch를 코딩 에이전트에서 다루는 스킬 모음 (지난주에도 등장) |
| 10 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | +2,822 | 브라우저·모바일·터미널에서 접속하는 자체 호스팅 가능한 원격 데스크톱 |

트렌딩 목록에 오른 15개 중 주간 Star 증가 순이며, GitHub 페이지의 노출 순서와는 다르다.

## 이번 주 가장 주목할 프로젝트

1·2·3위를 다룬다. 셋 다 지난 글에 없던 프로젝트다. 날짜는 따로 적지 않으면 UTC 기준이다.

### 1. stablyai/orca

**여러 코딩 에이전트를 작업 공간마다 나란히 돌리고, Slack·GitHub·Linear에서 일을 받는 봇까지 붙인 오픈소스 에이전트 IDE다.**

Stably([stably.ai](https://stably.ai))의 조직 저장소로, 2026년 3월에 만들어졌고 MIT 라이선스에 총 Star는 약 16만 500개다. README에 따르면 Claude Code·Codex처럼 터미널에서 도는 CLI 에이전트는 무엇이든 실행하고, 사용자의 구독 계정을 그대로 쓴다. 데스크톱 앱과 iOS·Android 앱이 있다.

**주요 특징**

- **병렬 작업 공간과 분배:** 작업마다 git worktree를 따로 만들어 에이전트끼리 충돌하지 않게 한다. 큰 작업을 한 에이전트에 맡기면 작업자 에이전트를 나눠 띄우고 결과를 모아 온다.
- **Orca Bots:** Slack·Linear·GitHub에서 버그 수정을 요청하면 봇이 내 컴퓨터(또는 연결한 서버)의 Claude Code나 Codex로 작업해 PR로 돌려준다. 봇의 기억은 직접 고칠 수 있는 마크다운 파일이다.
- **이번 주 변경:** 11월 30일~12월 6일(KST)에 데스크톱 릴리스가 9번 나왔다. [v1.4.285](https://github.com/stablyai/orca/releases/tag/v1.4.285)(12-01)는 MCP 서버 추가를 지원했고, [v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292)(12-06)는 저장소 여러 개를 한 프로젝트로 묶는 소스 관리 화면을 넣고 WSL 연결을 정식 기능(기본 켜짐)으로 바꿨다.

**활용 가능성:** 에이전트 여럿을 동시에 돌리며 터미널 창을 오가던 개발자에게 맞는다. git worktree와 tmux를 직접 조합하는 것이 대안이다. 주의할 점은 권한 기본값이다. [봇 보안 문서](https://github.com/stablyai/orca/blob/main/docs/site/content/docs/bots/security.mdx)에 따르면 Orca의 기본 채팅 권한이 Full access라 새 봇도 묻지 않고 명령을 실행하며, 다른 사람이 부르거나 외부 메일·이슈를 읽는 봇은 "Ask for approval"로 바꾸라고 권한다. 다른 사람의 요청도 내 계정 권한으로 실행된다. Slack·GitHub·Linear 연결은 Orca Cloud를 거치고 webhook 본문은 최대 7일 보관된다. [텔레메트리 문서](https://github.com/stablyai/orca/blob/main/docs/site/content/docs/telemetry.mdx)에 따르면 사용 통계는 설정이나 `DO_NOT_TRACK=1`로 끈다.

**GitHub:** <https://github.com/stablyai/orca>

### 2. elementalsouls/Claude-BugHunter

**버그 바운티와 외부 레드팀 점검의 절차·패턴·보고서 양식을 Claude Code 스킬 85개로 묶은 보안 점검용 번들이다.**

보안 연구자 Sachin Sharma의 개인 저장소로, 2026년 5월에 만들어졌다. 코드는 MIT, 스킬 문서와 단어 목록은 CC BY 4.0인 이중 라이선스이고 총 Star는 약 3만 5,900개다. README에 따르면 공개된 HackerOne 보고서 681건에서 뽑은 패턴을 24개 취약점 분류로 정리했고, 대상을 설명하면 맞는 스킬이 자동으로 불려 온다.

**주요 특징**

- **외부 공격면으로 범위를 좁힘:** 웹앱·API·M365/Entra·Okta·VPN 장비처럼 인터넷에서 닿는 대상만 다룬다. 내부 Active Directory 공격, C2 프레임워크, 지속성 확보, 보안 제품 우회는 의도적으로 뺐다고 README와 SECURITY.md가 밝힌다.
- **제출 전 검증 단계:** `triage-validation` 스킬의 7문항 검사가 대상이 프로그램 범위 안인지, 인정되는 영향인지 묻는다. HackerOne MCP로 공개 보고서와 중복인지 찾을 수 있고, 비공개 프로그램 조회에만 API 토큰이 필요하다.
- **이번 주 변경:** 릴리스는 6월 v2.1이 마지막이지만, 11월 30일~12월 6일(KST)에 기본 브랜치 커밋이 62개 들어왔다. HTTP가 아닌 주소를 범위 검사에서 거부하는 [#323](https://github.com/elementalsouls/Claude-BugHunter/pull/323), 범위 질문이 부정문을 알아듣게 한 [#348](https://github.com/elementalsouls/Claude-BugHunter/pull/348) 등 범위 판정을 조이는 수정이 많다.

**활용 가능성:** 승인받은 버그 바운티나 침투 테스트를 하는 사람에게 맞는다. 이 번들이 바탕으로 삼은 shuvonsec/claude-bug-bounty가 더 작은 대안이다. 소유했거나 서면 승인을 받은 대상에만 써야 하고, 범위 판정을 스킬에 맡기지 말고 사람이 확인해야 한다. [SECURITY.md](https://github.com/elementalsouls/Claude-BugHunter/blob/main/SECURITY.md)는 스킬도 남의 코드이니 특정 커밋에 고정해 설치하라고 권하며, 설치 스크립트가 셸 설정 파일에 한 줄을 추가한다고 밝힌다.

**GitHub:** <https://github.com/elementalsouls/Claude-BugHunter>

### 3. VoltAgent/awesome-design-md

**유명 서비스 웹사이트의 디자인 규칙을 DESIGN.md 파일로 옮겨 두고, 에이전트가 그 분위기로 UI를 만들게 하는 모음이다.**

에이전트 프레임워크 VoltAgent 팀의 조직 저장소로, 2026년 3월에 만들어졌고 MIT 라이선스에 총 Star는 약 13만 5,900개다. DESIGN.md는 에이전트가 읽는 마크다운 디자인 시스템 문서로, README에 따르면 Google Stitch의 형식을 따른다. 저장소에는 AI 서비스·개발 도구·핀테크·자동차 등 분야별로 DESIGN.md가 134개 있다.

**주요 특징**

- **9개 섹션 구성:** 분위기, 색 역할, 글꼴 체계, 컴포넌트 상태, 여백·그리드, 그림자, 해야 할 것과 하지 말 것, 반응형, 에이전트용 프롬프트 안내로 나뉜다. Airbnb 파일은 앞부분에 색 값을 토큰으로 적었다.
- **문서만으로 동작:** Figma 내보내기나 JSON 스키마 없이 파일 하나를 프로젝트 루트에 넣고 에이전트에게 쓰라고 하면 된다고 README는 설명한다.
- **이번 주 변경:** 12-02에 DESIGN.md 50개가 한꺼번에 추가됐고([#482](https://github.com/VoltAgent/awesome-design-md/pull/482)), 12-06에는 README 목록의 링크가 모두 외부 사이트 getdesign.md로 바뀌었다.

**활용 가능성:** 프로토타입이나 사내 도구 화면을 빨리 그럴듯하게 만들고 싶은 사람에게 맞는다. 자기 제품의 디자인 규칙을 같은 형식으로 적는 견본으로도 쓸 수 있다. README는 공개된 CSS 값을 뽑은 것이며 각 사이트의 시각 정체성을 소유하지 않는다고 밝힌다. 저장소가 MIT라도 남의 브랜드 모양을 그대로 출시하는 것은 별개 문제이므로 내부 시안과 학습용에 머무는 것이 안전하다.

**GitHub:** <https://github.com/VoltAgent/awesome-design-md>

## 이번 주 GitHub 기술 트렌드

### ① 에이전트 하나가 아니라 여럿을 굴리는 작업대

1위 orca는 작업 공간마다 에이전트를 띄우고 결과를 모으는 IDE이고, 4위 superpowers는 계획을 하위 에이전트들이 나눠 구현·검토하게 하는 방법론이다. 10위 crossdesk도 에이전트가 원격 컴퓨터를 조작하는 MCP 기능을 개발 중이다.

### ② 보이는 결과물을 에이전트에게 맡긴다

3위 awesome-design-md, 5위 diagram-design, 8위 openui, 9위 stitch-skills가 모두 화면이나 그림을 만든다. 공통점은 디자인 문서·다이어그램 유형·컴포넌트 목록처럼 정해진 틀을 에이전트에게 건넨다는 점이다.

### ③ 스킬이 전문 분야의 지식 묶음이 된다

2위 Claude-BugHunter는 보안 점검, 6위 last30days-skill은 여론 조사, 5위 diagram-design은 다이어그램 작법을 스킬로 묶었다. 10개 중 6개(2·4·5·6·7·9위)가 스킬을 배포하고, 그중 Claude-BugHunter·superpowers·diagram-design·autoclip은 Claude Code 플러그인 마켓플레이스 설치를 안내한다. 이번 주에는 한 분야의 판단 기준과 검증 절차까지 담은 큰 묶음이 위로 올라왔다.

## 개발·업무 활용 관점 평가

| 프로젝트 | 활용 분야 | 검토 우선순위 | 이유 |
|---|---|---|---|
| orca | 병렬 에이전트 개발 | 높음 | worktree 분리와 검토 화면이 갖춰졌다. 권한 기본값을 먼저 바꾼다 |
| diagram-design | 설계 문서·발표 자료 | 높음 | 결과가 HTML 파일 하나라 확인이 쉽다 |
| awesome-design-md | UI 시안·프로토타입 | 중간 | 마크다운 하나로 시작한다. 남의 브랜드는 내부용으로만 |
| Claude-BugHunter | 승인된 보안 점검 | 중간 | 보안 담당자에게만 해당한다. 커밋을 고정한다 |
| crossdesk | 원격 지원·원격 제어 | 낮음 | 자체 호스팅이 가능하지만 에이전트 연동(MCP)은 아직 개발 중이다 |

**이번 주 추천 프로젝트: stablyai/orca.** 에이전트를 둘 이상 돌릴 때 생기는 작업 폴더 충돌과 진행 확인 문제를 기본 구조로 푼다. 쓰던 Claude Code나 Codex 계정을 그대로 쓴다. 다만 기본 권한이 Full access이므로 처음에는 승인 모드로 바꾸고, 봇의 외부 연결은 필요할 때만 켠다.

## 종합 분석 및 시사점

**확인된 사실:** 이번 조회 때 트렌딩 페이지에는 15개가 올랐고, Star 증가 상위 10개의 합계는 56,764개로 지난 글(21,844개)의 약 2.6배다. 지난 글의 표와 겹치는 저장소는 2개다. GitHub API 기준 라이선스는 MIT가 8개, Apache-2.0이 1개이고, crossdesk는 API에서 판별되지 않는다(README는 GPL-3.0). 6개가 2026년에 만들어졌고, 6개는 개인 계정, 4개는 조직 계정 저장소다.

**분석과 해석:** 지난주까지는 에이전트에 기능 하나를 얹는 작은 스킬이 위를 차지했다면, 이번 주에는 에이전트를 여럿 관리하는 도구(orca)와 한 분야 전체를 담은 큰 스킬 묶음(Claude-BugHunter)이 앞섰다. 디자인 관련 4개가 함께 오른 것은 관심이 결과물의 모양으로 옮겨 간다는 신호로 읽힌다. 한 주 목록이라 단정하기는 이르다.

**실무적 제안:** 에이전트 관리 도구는 권한 기본값과 외부 연결 경로부터 확인한다. 보안 스킬은 승인된 범위의 대상에만 쓰고 범위 판정은 사람이 다시 본다.

**남은 불확실성:** Star 증가는 관심의 크기일 뿐 사용량이나 품질이 아니다. orca의 증가가 특정 발표나 홍보에서 왔는지는 확인하지 못했다. README가 밝힌 보고서 수·스킬 수 같은 수치는 재현하지 않았다. 지난 글은 Star 증가 상위 10개만 실어, 이번에 새로 오른 8개가 지난주 트렌딩에 아예 없었는지는 알 수 없다.

## 참고자료

- [GitHub Weekly Trending](https://github.com/trending?since=weekly)
- [stablyai/orca](https://github.com/stablyai/orca)
- [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
- [obra/superpowers](https://github.com/obra/superpowers)
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)
- [thesysdev/openui](https://github.com/thesysdev/openui)
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
- [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)

조사 및 확인일: 2026-12-07
