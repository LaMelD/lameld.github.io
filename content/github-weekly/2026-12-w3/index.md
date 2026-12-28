---
title: "2026-12 3주차 GitHub 주간의 프로젝트"
date: 2026-12-28T10:00:00+09:00
tags: [github-weekly, github, agent-skills, reverse-engineering, 3d-models]
description: "주간 Star 증가 순으로 다시 매긴 이번 주 GitHub 트렌딩 TOP 10은 Windows 작업 관리자 Argus가 1위에 오른 가운데, 에이전트가 영상·API 클라이언트를 만들어 주는 도구와 Google의 3D 인체 모델 GNM이 뒤를 이었다."
---

> 조사 기준: 2026-12-28 10:00 KST · [GitHub Weekly Trending](https://github.com/trending?since=weekly) · 전체 언어 · 트렌딩 목록 전체를 주간 Star 증가 순으로 정렬. 주차는 집계 기간(지난주 월~일)의 월요일이 그 달의 몇 번째 월요일인지로 센 것이고 GitHub 공식 주차가 아니다. 주간 Star 증가는 조회 시점 값이며, 저장소를 설치하거나 실행해 보지는 않았다.

## 핵심 요약

- **Argus가 1위로 올라섰다.** 3주 연속 1위였던 orca는 목록에서 빠졌고, 지난주 2위였던 Windows 작업 관리자 Argus가 11,111개로 2위 cinetic(8,024개)을 앞섰다.
- **에이전트가 코드 말고 다른 결과물을 만드는 도구가 2·3위다.** cinetic은 제품 소개 영상을, reverse-api-engineer는 API가 없는 웹사이트를 부르는 클라이언트 코드를 에이전트가 만들게 한다.
- **Google의 3D 인체 모델 GNM이 4위다.** 파라메트릭 모델은 정해진 3D 메시를 얼굴형·표정·자세 같은 계수 몇 개로 움직이는 통계 모델이고, GNM은 12-21 몸 전체 모델 프리뷰를 냈다.
- **보안 점검 도구도 남았다.** 소스 코드와 실행 중인 웹앱을 AI로 점검하는 OpenHack이 6위, 2주 연속 상위였던 레드팀 에이전트 Decepticon은 빠졌다.

## GitHub 주간 인기 프로젝트 TOP 10

| 순위 | 프로젝트 | 주간 Star 증가 | 핵심 기능 요약 |
|---|---|---|---|
| 1 | [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | +11,111 | Rust와 GPUI Kit으로 만든 Windows 작업 관리자, 사용 기록과 하드웨어 센서 표시 (지난주에도 등장) |
| 2 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +8,024 | 코딩 에이전트가 제품 소개 영상과 모션 그래픽을 코드로 만들게 하는 스킬 (지난주에도 등장) |
| 3 | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | +7,331 | 웹사이트 뒤의 요청을 관찰해 타입 있는 API 클라이언트를 써 주는 에이전트 CLI |
| 4 | [google/GNM](https://github.com/google/GNM) | +6,797 | Google의 3D 머리·몸 파라메트릭 모델과 사진·영상 피팅 도구 |
| 5 | [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | +4,365 | RSS·HN·Reddit 등의 뉴스를 AI가 점수 매겨 영어·중국어 일일 브리핑으로 만드는 도구 |
| 6 | [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | +3,707 | 소스 코드 검토와 실행 중인 웹앱 침투 테스트를 로컬에서 돌리는 AI 보안 점검 도구 |
| 7 | [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | +3,474 | 회의에 봇을 넣지 않고 기기 오디오로 기록·요약하는 로컬 우선 AI 메모장(옛 Hyprnote) |
| 8 | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | +3,217 | 금융 질문을 리서치 보고서·백테스트·모의 포트폴리오로 바꾸는 트레이딩 에이전트 |
| 9 | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) | +2,940 | 사진 한 장으로 실시간 얼굴 바꾸기와 영상 딥페이크를 만드는 도구 |
| 10 | [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | +2,930 | 여러 코딩 에이전트용 스킬 4,000여 개와 선택 도구 AAS Core(옛 Antigravity Awesome Skills) |

트렌딩 목록에 오른 15개 중 주간 Star 증가 순이며, GitHub 페이지의 노출 순서와는 다르다.

## 이번 주 가장 주목할 프로젝트

1위 Argus는 지난 글에서 상세히 다뤘다. 이번 주 [v0.9.2](https://github.com/Ray-lea/Argus/releases/tag/v0.9.2)(12-21)가 프로세스 이름 옆 디지털 서명 표시, CPU·메모리 점유를 면적으로 비교하는 "분포" 보기 등을 넣었지만 같은 0.9 계열의 기능 추가라 새 진전으로 보지 않는다. 그래서 2·3·4위를 다룬다. 날짜는 따로 적지 않으면 UTC 기준이다.

### 1. Leonxlnx/cinetic

**코딩 에이전트가 각본·애니메이션·음악 편집·출력 점검까지 맡아 제품 소개 영상을 코드로 만들게 하는 모션 디자인 스킬이다.**

개인 계정 저장소로, 2026년 9월에 만들어졌고 MIT 라이선스에 총 Star는 약 1만 4,400개다. 지난주 9위(4,287개)에서 이번 주 8,024개로 늘었다. 12-16 v3.0.0에서 Remotion 전용 키트를 "Cinetic Studio"라는 렌더러에 묶이지 않는 스킬 폴더로 다시 썼고, 결과물로 영상과 함께 그 영상을 고칠 코드를 준다. 트리에는 `SKILL.md`가 2개(새 Studio와 예전 Remotion 키트) 있다.

**주요 특징**

- **설치:** `npx skills add`로 스킬만 받거나, Claude Code·Codex 플러그인 마켓플레이스로 설치한다. 플러그인에는 Studio와 예전 Cinetic 2 Remotion 키트가 함께 들어 있다.
- **로컬 도구:** Studio의 그리기·오디오·검토 도구는 Python 3.10+와 FFmpeg로 돌고, 전환을 한 프레임씩 넘겨 보는 오프라인 HTML 연습 페이지가 딸려 있다.
- **이번 주 변경:** [v3.1.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.1.0)(12-26)이 단어 안에 영상을 넣고, 경로를 따라 글자를 움직이고, 녹음에 맞춰 단어 타이밍을 맞추는 편집기(`phrasing.html`)를 넣었다. 음성 최종 출력에서 AAC 실제 피크를 검사하는 기능도 바뀌었다. 이번 주 커밋은 3개다.

**활용 가능성:** 디자이너 없이 출시 영상이나 기능 데모를 만들어야 하는 개인 개발자·작은 팀에 맞는다. Remotion이나 Motion Canvas로 직접 짜는 방법, 영상 생성 AI 서비스가 대안이다. 예전 키트를 쓰면 [설치 문서](https://github.com/Leonxlnx/cinetic/blob/main/docs/setup.md)대로 3명 넘는 회사는 Remotion 회사 라이선스가 필요하고, 음원은 녹음마다 라이선스를 따로 확인해야 한다. [평가 문서](https://github.com/Leonxlnx/cinetic/blob/main/docs/evaluation.md)의 점수는 v3 이전 판 기준이며, 1.0 시절 실행은 기준선보다 시간과 토큰이 약 3배 들었다고 적혀 있다.

**GitHub:** <https://github.com/Leonxlnx/cinetic>

### 2. kalil0321/reverse-api-engineer

**API가 없는 웹사이트를 브라우저로 돌아다니며 요청을 관찰해, 그 요청을 직접 보내는 타입 있는 클라이언트 코드를 써 주는 도구다.**

개인 계정 저장소로, 2025년 12월에 만들어졌고 MIT 라이선스에 총 Star는 약 1만 3,900개다. 명령 이름은 `rae`이고, 사용자가 직접 Chrome으로 둘러보는 manual, 한 문장만 주면 에이전트가 둘러보고 클라이언트를 쓰고 시험하는 agent(기본값), 기존 녹화에서 다시 생성하는 engineer 세 모드가 있다. [문서](https://github.com/kalil0321/reverse-api-engineer/tree/main/website/content/docs)에 따르면 백엔드는 Claude Code(기본)·Codex·Copilot·Cursor·OpenCode 등이고, 출력 언어는 Python(기본)·TypeScript·Go 등 10가지다.

**주요 특징**

- **로컬 실행:** `uv tool install`로 설치해 자기 PC에서 돌린다. 별도 유료 서비스는 없고, 비용은 고른 모델 제공자 요금을 따른다. Claude·OpenCode에는 `--max-cost` 상한이 있다.
- **비밀값 다루기:** 알아본 자격 증명은 모델에 보내기 전에 가린다. 다만 문서 스스로 HAR 녹화와 `.env`에는 실제 값이 남고, 짧은 비밀번호는 못 가릴 수 있으며, 모델은 화면과 페이지 내용을 본다고 밝힌다.
- **이번 주 변경:** [v0.18.0](https://github.com/kalil0321/reverse-api-engineer/releases/tag/v0.18.0)(12-21)이 OpenCode 2를 지원했고, [v0.19.0](https://github.com/kalil0321/reverse-api-engineer/releases/tag/v0.19.0)(12-23)이 로컬 Ollama 모델만 쓰는 격리 실행, Google `agy` CLI 백엔드, 사이트별 CLI·MCP 서버 생성(기본은 읽기 전용)을 넣었다. 이번 주 커밋은 133개다.

**활용 가능성:** 공개 API가 없는 내부 도구·SaaS의 데이터를 자동화에 붙이려는 개발자에게 맞는다. 브라우저 개발자 도구와 mitmproxy로 직접 분석하거나 Playwright 스크래핑을 짜는 방법이 대안이다. 문서는 그렇게 써도 되는 사이트에만 쓰고, 생성된 코드를 읽고 나서 쓰며, 테스트 계정을 쓰라고 권한다. 에이전트가 묻지 않고 의존성을 설치하고 코드를 실행할 수 있으니 `--sandbox`나 격리 실행을 먼저 본다.

**GitHub:** <https://github.com/kalil0321/reverse-api-engineer>

### 3. google/GNM

**사람 머리와 몸을 수십~수백 개의 숫자로 조절하는 3D 파라메트릭 모델과, 사진·영상에서 그 숫자를 추정하는 도구를 묶은 Google의 오픈 생태계다.**

Google 조직 저장소로, 2026년 3월에 만들어졌고(첫 커밋은 6월) Apache-2.0 라이선스에 총 Star는 약 1만 600개다. 이름은 "Generative aNthropometric Model"의 약자이고 genome처럼 읽는다. 파라메트릭 모델(3DMM)은 정해진 메시 위에서 얼굴형·표정·자세를 몇 개의 계수로 바꿔 쓰는 통계 모델이다. [GNM Head 문서](https://github.com/google/GNM/blob/main/gnm/shape/README_HEAD.md)에 따르면 머리 모델은 피부·안구·치아·혀를 정점 17,821개 메시 하나에 담고 신원 253개, 표정 383개 성분으로 움직인다.

**주요 특징**

- **인식 도구:** 12-17에 공개한 [GNM Prediction](https://github.com/google/GNM/blob/main/gnm/prediction/README.md)은 일반 RGB 사진과 단안 영상에서 2D 랜드마크 729개를 찾고, 머리 모델 계수를 추정해 JAX로 맞춘 뒤, XR 런타임이 쓰는 OpenXR 블렌드셰이프 68개로 바꿔 준다.
- **이번 주 변경:** 12-21 [GNM Body](https://github.com/google/GNM/blob/main/gnm/shape/README_BODY.md) 프리뷰를 냈다. 몸·머리·손을 정점 37,105개 메시 하나로 묶고 관절 64개로 자세를 잡지만, 자세 보정 레이어가 아직 없는 첫 선형판이다. 이번 주 커밋 12개가 모두 이날 몰렸다.
- **프레임워크와 가중치:** NumPy·JAX·PyTorch·TensorFlow 백엔드를 제공하고, 가중치는 첫 사용 때 Hugging Face나 Kaggle에서 받는다. 모델 카드는 가중치도 Apache-2.0이라고 밝힌다.

**활용 가능성:** 아바타·XR·게임 캐릭터나 얼굴 추적을 다루는 그래픽스·비전 개발자에게 맞는다. FLAME·SMPL 계열 모델이 대안인데, 저장소는 이들과의 비교를 [기술 보고서](https://arxiv.org/abs/2607.23687)로 미루고 직접 싣지 않는다. 모델 카드는 얼굴 인식·생체 신원 확인·감시를 지원하지 않는 용도로, 임상 진단도 대상이 아니라고 적는다. 몸 모델의 학습 데이터는 주로 북미·유럽 성인이라고 문서가 밝히므로, 다양한 사용자를 다룬다면 편향을 시험해 본다. Python 3.12 이상이 필요하다.

**GitHub:** <https://github.com/google/GNM>

## 이번 주 GitHub 기술 트렌드

### ① 에이전트가 만드는 결과물이 넓어진다

2위 cinetic은 영상과 그 편집 코드를, 3위 reverse-api-engineer는 웹사이트용 API 클라이언트와 MCP 서버를, 5위 Horizon은 뉴스 브리핑을 에이전트에게 맡긴다. 코딩 에이전트를 코드 밖 작업의 실행기로 쓰는 흐름이다.

### ② 스킬은 많아지고, 고르는 도구가 붙는다

10위 agentic-awesome-skills는 집계 기간 동안 하루 한 번꼴로 릴리스를 내며 스킬을 늘렸고, 에이전트가 스킬을 비교·선택하게 돕는 AAS Core를 키우고 있다. cinetic도 같은 스킬 하나를 독립 다운로드와 Claude Code·Codex 플러그인으로 함께 배포한다.

### ③ Rust 네이티브 데스크톱 앱이 두 개 올랐다

1위 Argus와 7위 anarlog는 둘 다 Rust와 GPUI로 화면을 그린다. anarlog는 README에 따르면 2.0에서 Tauri를 GPUI로 바꿔 실행 시간과 메모리를 크게 줄였다.

## 개발·업무 활용 관점 평가

| 프로젝트 | 활용 분야 | 검토 우선순위 | 이유 |
|---|---|---|---|
| reverse-api-engineer | 내부 도구·SaaS 자동화 | 높음 | 로컬에서 돌고 MIT다. 사이트 이용 조건과 자격 증명 관리는 직접 챙겨야 한다 |
| anarlog | 회의 기록 | 높음 | 녹음과 노트를 로컬 SQLite에 두고 모델을 직접 고른다 |
| cinetic | 출시·데모 영상 제작 | 중간 | 결과물을 코드로 고칠 수 있다. 실행 시간과 토큰이 많이 든다 |
| google/GNM | 아바타·XR·얼굴 추적 | 중간 | 코드와 가중치가 Apache-2.0이다. 몸 모델은 아직 프리뷰다 |
| OpenHack | 승인된 보안 점검 | 낮음 | 보안 담당자에게만 해당하며 승인받은 대상에만 쓴다 |

**이번 주 추천 프로젝트: kalil0321/reverse-api-engineer.** 공개 API가 없는 업무 시스템에서 데이터를 꺼내는 일은 흔한데, 결과물이 읽을 수 있는 클라이언트 코드라 검토한 뒤 그대로 자동화에 넣을 수 있다. 테스트 계정과 격리 실행으로 내부 도구 하나에 먼저 시험해 본다.

## 종합 분석 및 시사점

**확인된 사실:** 이번 조회 때 트렌딩 페이지에는 15개가 올랐고, Star 증가 상위 10개의 합계는 53,896개로 지난 글(79,974개)보다 적다. 지난 글의 표와 겹치는 저장소는 Argus와 cinetic 2개다. 라이선스는 MIT 6개, AGPL-3.0 3개, Apache-2.0 1개다. 7개가 2026년에 만들어졌고, 6개는 개인 계정, 4개는 조직 계정 저장소다.

**분석과 해석:** 1위 증가가 지난주 orca(19,558개)의 절반 정도로, 한 프로젝트가 관심을 독차지하던 주가 끝나고 고르게 나뉜 것으로 읽힌다. 상위권은 코딩 자체보다 영상·API·브리핑처럼 에이전트에게 맡기는 일의 종류를 넓히는 도구가 많았다.

**실무적 제안:** 에이전트에게 브라우저나 자격 증명을 넘기는 도구는 테스트 계정, 샌드박스, 비용 상한부터 켠다. 스킬 묶음은 많이 설치하기보다 필요한 것만 골라 커밋으로 고정하고 읽어 본 뒤 쓴다.

**남은 불확실성:** Star 증가는 관심의 크기일 뿐 사용량이나 품질이 아니다. anarlog의 성능 수치와 cinetic의 평가 결과는 재현하지 않았다. GNM이 언제 공개됐는지는 확인하지 못했다. 지난 글은 상위 10개만 실어, 새로 오른 8개의 지난주 트렌딩 여부는 알 수 없다.

## 참고자료

- [GitHub Weekly Trending](https://github.com/trending?since=weekly)
- [Ray-lea/Argus](https://github.com/Ray-lea/Argus)
- [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
- [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
- [google/GNM](https://github.com/google/GNM)
- [Thysrael/Horizon](https://github.com/Thysrael/Horizon)
- [openhackai/OpenHack](https://github.com/openhackai/OpenHack)
- [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
- [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)
- [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

조사 및 확인일: 2026-12-28
