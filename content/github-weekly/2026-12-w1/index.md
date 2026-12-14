---
title: "2026-12 1주차 GitHub 주간의 프로젝트"
date: 2026-12-14T10:00:00+09:00
tags: [github-weekly, github, local-llm, inference, agent-memory, skills]
description: "주간 Star 증가 순으로 다시 매긴 이번 주 GitHub 트렌딩 TOP 10은 Orca가 1위를 지킨 가운데, 큰 MoE 모델을 GPU·RAM·SSD에 나눠 개인 PC에서 돌리는 추론 엔진 Strata와 Magnitude가 2·3위에 나란히 올랐다."
---

> 조사 기준: 2026-12-14 10:00 KST · [GitHub Weekly Trending](https://github.com/trending?since=weekly) · 전체 언어 · 트렌딩 목록 전체를 주간 Star 증가 순으로 정렬. 주차는 집계 기간(지난주 월~일)의 월요일이 그 달의 몇 번째 월요일인지로 센 것이고 GitHub 공식 주차가 아니다. 주간 Star 증가는 조회 시점 값이며, 저장소를 설치하거나 실행해 보지는 않았다.

## 핵심 요약

- **Orca가 2주 연속 1위다.** 주간 Star 증가가 19,830개로 지난주(15,240개)보다 늘었고, 2위 Strata(9,653개)의 두 배를 넘는다.
- **개인 PC용 로컬 추론 엔진 두 개가 2·3위다.** Strata와 Magnitude 모두 큰 MoE 모델을 GPU·RAM·SSD에 나눠 올린다. MoE(Mixture of Experts)는 모델을 작은 "전문가" 수천 개로 나누고 단어마다 그중 일부만 쓰는 구조라, 자주 쓰는 전문가만 그래픽카드에 두는 방식이 가능하다.
- **에이전트의 기억과 작업 구조를 다루는 프로젝트가 늘었다.** 에이전트 메모리 서버 hindsight(4위), 폴더 구조로 에이전트 작업 흐름을 설계하는 스킬 icm-architect(6위)가 이 쪽이다.
- **지난 글의 표와 겹치는 것은 3개다.** orca, awesome-design-md, openui가 남고 7개가 바뀌었다.

## GitHub 주간 인기 프로젝트 TOP 10

| 순위 | 프로젝트 | 주간 Star 증가 | 핵심 기능 요약 |
|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | +19,830 | 코딩 에이전트 여럿을 작업 공간별로 나란히 돌리고 봇을 붙인 IDE (지난주에도 등장) |
| 2 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | +9,653 | 큰 MoE 모델을 GPU·RAM·SSD에 나눠 개인 PC에서 돌리는 추론 엔진과 데스크톱 앱 |
| 3 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +8,800 | 전문가를 SSD·RAM에서 미리 끌어오고 커널을 내 칩에 맞춰 튜닝하는 로컬 추론 엔진 |
| 4 | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | +7,709 | 사실·경험·관찰을 나눠 저장하고 회상·숙고하는 에이전트 장기 기억 서버 |
| 5 | [tt-a1i/archify](https://github.com/tt-a1i/archify) | +5,253 | 아이디어·계획·코드베이스를 대화형 HTML 다이어그램으로 바꾸는 에이전트 스킬 |
| 6 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | +5,251 | 업무 과정을 번호 붙인 폴더와 마크다운 파일 구조로 설계하는 에이전트 스킬 |
| 7 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | +4,981 | Slack·Discord·Telegram·WeChat 등 메신저에 AI 봇을 붙이는 자체 호스팅 플랫폼 |
| 8 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | +4,664 | 유명 서비스의 디자인 규칙을 에이전트용 DESIGN.md로 정리한 모음 (지난주에도 등장) |
| 9 | [thesysdev/openui](https://github.com/thesysdev/openui) | +4,643 | 모델이 출력하는 UI 언어와 렌더러를 묶은 생성형 UI 프레임워크 (지난주에도 등장) |
| 10 | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +3,924 | 레드팀 작전을 계획·수행하는 자율 에이전트와 도구 실행 환경 |

트렌딩 목록에 오른 19개 중 주간 Star 증가 순이며, GitHub 페이지의 노출 순서와는 다르다.

## 이번 주 가장 주목할 프로젝트

1위 orca는 지난 글에서 상세히 다뤘다. 이번 주에도 v1.4.297~v1.4.309 릴리스로 대화 중 에이전트 전환 같은 기능이 붙었지만 같은 1.4 계열의 점진적 추가라 새 진전으로 보지 않고, 2·3·4위를 다룬다. 날짜는 따로 적지 않으면 UTC 기준이다.

### 1. Niko1221/Strata

**그래픽카드 메모리보다 큰 MoE 모델을 GPU·RAM·SSD에 나눠 올려 개인 PC에서 돌리는 추론 엔진이자 데스크톱 앱이다.**

개인 계정 저장소로, 2026년 9월에 만들어졌고 MIT 라이선스에 총 Star는 약 6만 2,600개다. [작동 원리 문서](https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md)에 따르면 자주 불리는 전문가는 그래픽카드에 두고, 나머지는 RAM에서 CPU가 그래픽카드와 동시에 계산한다. llama.cpp/ggml의 일부를 가져와 만들었다고 밝힌다.

**주요 특징**

- **하드웨어 범위:** README는 NVIDIA RTX 20~50 시리즈, AMD Radeon RX 7000·9000(RX 6800·6900은 실험적), Linux의 Intel Arc, M1 이후 Mac을 지원 대상으로 적는다. Qwen4-35B-A3B용 팩은 6GiB 그래픽카드나 16GiB Mac에서 시작된다고 한다.
- **추측 후 검증:** 모델에 내장된 작은 예측 층이 다음 단어 몇 개를 미리 내놓고 큰 모델이 한 번에 확인한다. 문서는 같은 답을 1.6~1.8배 빨리 얻는다고 주장한다.
- **이번 주 변경:** [v0.2.30](https://github.com/Niko1221/Strata/releases/tag/v0.2.30)(12-12)이 Qwen4-35B-A3B의 v3 파일을 내놓고, NVIDIA 등에서 팩이 그래픽카드에 다 안 들어가면 전문가를 RAM에 두는 주 엔진으로 시작하도록 기본값을 바꿨다. Mac용 0.2.30은 며칠 뒤 나온다고 적혀 있다.

**활용 가능성:** 12~24GB 그래픽카드로 30B급 이상 MoE 모델을 로컬에서 써 보려는 사람에게 맞는다. llama.cpp, Ollama, 아래 Magnitude가 대안이다. 주의할 점은 설치 경로다. 원클릭 설치와 `irm … | iex` 같은 원격 스크립트 실행을 권하고, 첫 실행 때 그래픽카드에 맞는 엔진을 내려받는다. [문제 해결 문서](https://github.com/Niko1221/Strata/blob/main/docs/TROUBLESHOOTING.md)에 따르면 Windows 실행 파일은 아직 코드 서명이 없다. 개인이 관리하는 저장소이므로 공식 릴리스 파일인지와 SHA-256을 확인하고 쓰는 편이 안전하다.

**GitHub:** <https://github.com/Niko1221/Strata>

### 2. magnitudedev/magnitude

**MoE 모델의 전문가를 SSD·RAM·VRAM 사이에서 미리 끌어오고, 모델을 받을 때 커널을 내 칩에 맞춰 튜닝하는 오픈소스 로컬 추론 엔진이다.**

Magnitude의 조직 저장소로, 2026년 6월에 만들어졌고 Apache-2.0 라이선스에 총 Star는 약 1만 9,000개다. 이번 주 증가분(8,800개)이 총 Star의 절반에 가깝다. README에 따르면 VRAM에는 공유 층과 자주 쓰는 전문가, RAM에는 그다음, NVMe SSD에는 나머지를 두고, 토큰마다 다음에 필요할 전문가를 예측해 위층으로 올린다. 데스크톱 앱, 서버용 CLI, Docker로 배포한다.

**주요 특징**

- **기기별 자동 설정:** 기기를 측정해 잘 돌아갈 모델을 추천하고, 플래그를 직접 맞추지 않아도 된다고 README는 설명한다. Pi·OpenCode·Hermes·Codex·Claude Code 등에 한 번에 연결하고, 나머지는 OpenAI 호환 API로 붙인다.
- **하드웨어:** [하드웨어 문서](https://github.com/magnitudedev/magnitude/blob/main/docs/hardware.mdx)에 따르면 NVIDIA는 Ampere(RTX 30) 이후만 CUDA로 쓰고, AMD·Intel 그래픽카드는 ROCm 없이 Vulkan으로 돌린다. Intel Mac은 CPU로만 돈다.
- **이번 주 변경:** 12월 8일~13일에 CLI 0.3.20~[0.3.29](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev%2Fcli%400.3.29) 패치가 10번 나왔다. Windows·Linux의 메모리 계산 수정 등이 들어갔고, 0.3.29에서 채팅에 이미지·PDF 첨부가 생겼다.

**활용 가능성:** Strata와 겨냥하는 사용자가 같다. 차이는 Strata가 AMD를 HIP로, Magnitude가 Vulkan으로 지원하고, Magnitude는 CPU만 있는 기기도 대상에 넣는다는 점이다. README의 벤치마크와 "SSD 마모가 없다"는 설명은 업체 측 주장이다. 패치가 하루에 여러 번 나올 만큼 변화가 빠르고, 0.3.21·0.3.22에서는 앱 내 업데이트가 실패한다고 README가 밝히므로 버전을 확인하고 쓴다.

**GitHub:** <https://github.com/magnitudedev/magnitude>

### 3. hindsightai/hindsight

**대화 기록을 다시 찾는 데 그치지 않고, 쌓인 사실에서 믿음과 요약을 스스로 만들어 가는 에이전트 장기 기억 서버다.**

2025년 10월에 만들어진 MIT 라이선스 저장소로, 총 Star는 약 7만 2,600개다. 회사 Vectorize가 [Hindsight AI로 이름을 바꾸면서](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai) 저장소도 `vectorize-io`에서 `hindsightai`로 옮겼다. v1.3.0(11-24) 릴리스 노트는 옛 주소, v1.3.1(12-02)부터 새 주소를 가리킨다. 기억은 세계 사실, 에이전트의 경험, 여러 기억을 합친 관찰, 질문에 대한 정리된 답인 멘털 모델로 나뉜다.

**주요 특징**

- **세 가지 연산:** `retain`은 LLM으로 사실·시간·개체·관계를 뽑아 저장하고, `recall`은 의미·키워드·그래프·시간 검색을 동시에 돌려 합친다. `reflect`는 기억을 다시 분석해 새 연결을 만든다.
- **코딩 에이전트 연동:** 패키지 하나로 Claude Code·Codex CLI·Cursor CLI 등에 저장소별 기억을 붙인다. git 기록과 지난 세션에서 자동으로 기억을 만든다고 README는 설명한다.
- **이번 주 변경:** [v1.3.2](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2)(12-10)가 Pydantic AI 2.x 지원을 넣고, 기억·문서 목록을 오프셋 대신 커서로 넘기도록 바꿨다.

**활용 가능성:** 여러 세션에 걸쳐 사용자나 프로젝트를 기억해야 하는 에이전트를 만드는 팀에게 맞는다. Mem0, Letta, 직접 만든 RAG가 대안이다. README에 따르면 LongMemEval 벤치마크에서 최고 성능을 냈고 외부 연구진이 재현했다고 하지만 확인하지 않았다. 저장할 때마다 LLM을 부르므로 호출 비용과, 기억을 외부 LLM API로 보내는지 로컬 모델(Ollama 등)로 돌리는지를 먼저 정해야 한다.

**GitHub:** <https://github.com/hindsightai/hindsight>

## 이번 주 GitHub 기술 트렌드

### ① 큰 모델을 내 PC로 끌어오는 추론 엔진

2위 Strata와 3위 Magnitude가 같은 문제를 푼다. 둘 다 MoE 모델은 단어마다 일부 전문가만 쓴다는 점을 이용해 메모리 계층에 나눠 올리고, Claude Code·Codex 같은 에이전트에 로컬 API로 연결하는 기능을 앞에 내세운다.

### ② 에이전트가 기억하고 정리하는 방식

4위 hindsight는 기억을 서버로, 6위 icm-architect는 번호 붙인 폴더와 마크다운 파일로 관리한다. 방식은 달라도 다음 세션의 에이전트가 무엇을 알고 시작할지를 설계 대상으로 삼는다.

### ③ 결과물과 실행 환경까지 맡기는 스킬

5위 archify는 다이어그램·PR 설명·영상을 만드는 스킬이다. 10위 Decepticon 저장소에는 `SKILL.md`가 332개 있고, Docker Compose로 샌드박스와 데이터베이스 등 실행 환경을 함께 띄운다. 스킬이 문서 묶음을 넘어 결과물 형식과 실행 환경까지 함께 배포되고 있다.

## 개발·업무 활용 관점 평가

| 프로젝트 | 활용 분야 | 검토 우선순위 | 이유 |
|---|---|---|---|
| magnitude | 로컬 LLM 서빙 | 높음 | 조직이 관리하고 CPU만 있는 기기까지 지원한다. 패치가 잦아 버전을 고정한다 |
| hindsight | 에이전트 장기 기억 | 높음 | 자체 호스팅과 코딩 에이전트 연동이 갖춰졌다. LLM 호출 비용을 먼저 잰다 |
| Strata | 로컬 LLM 실험 | 중간 | 지원 그래픽카드가 넓다. 개인 저장소이고 실행 파일 서명이 아직 없다 |
| archify | 설계 문서·PR 설명 | 중간 | 결과가 HTML이라 공유가 쉽다 |
| Decepticon | 승인된 레드팀 점검 | 낮음 | 보안 담당자에게만 해당하며 서면 승인을 받은 대상에만 쓴다 |

**이번 주 추천 프로젝트: magnitudedev/magnitude.** 로컬 모델을 에이전트에 붙여 토큰 비용을 줄이려는 시도는 이번 주 목록에서 눈에 띄는 흐름이고, Magnitude는 조직이 관리하는 Apache-2.0 저장소에 문서가 갖춰져 시험하기 쉽다. 남는 PC나 서버에 CLI로 먼저 올려 실제 속도를 재 본다.

## 종합 분석 및 시사점

**확인된 사실:** 이번 조회 때 트렌딩 페이지에는 19개가 올랐고, Star 증가 상위 10개의 합계는 74,708개로 지난 글(56,764개)보다 많다. 지난 글의 표와 겹치는 저장소는 3개다. 라이선스는 MIT 6개, Apache-2.0 4개다. 6개가 2026년에 만들어졌고, 3개는 개인 계정, 7개는 조직 계정 저장소다.

**분석과 해석:** 지난주가 에이전트 여럿을 굴리는 도구와 디자인 쪽이었다면, 이번 주에는 그 에이전트를 무엇으로 돌리고(로컬 추론) 무엇을 기억하게 할지(메모리)로 관심이 넓어졌다. 같은 주에 비슷한 추론 엔진 두 개가 나란히 오른 것은 로컬 실행 수요의 신호로 읽히지만, 한 주 목록이라 단정하기는 이르다.

**실무적 제안:** 로컬 추론 엔진은 원격 설치 스크립트보다 서명·체크섬을 확인할 수 있는 릴리스 파일로 설치하고, 기존 엔진과 같은 모델로 속도를 직접 비교한다. 메모리 서버는 기억이 어느 LLM으로 보내지는지부터 정한다.

**남은 불확실성:** Star 증가는 관심의 크기일 뿐 사용량이나 품질이 아니다. Strata·Magnitude의 속도와 hindsight의 벤치마크 수치는 재현하지 않았다. hindsight의 증가가 회사 이름 변경과 관련 있는지는 확인하지 못했다. 지난 글은 상위 10개만 실어, 새로 오른 7개가 지난주 트렌딩에 아예 없었는지는 알 수 없다.

## 참고자료

- [GitHub Weekly Trending](https://github.com/trending?since=weekly)
- [stablyai/orca](https://github.com/stablyai/orca)
- [Niko1221/Strata](https://github.com/Niko1221/Strata)
- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
- [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
- [tt-a1i/archify](https://github.com/tt-a1i/archify)
- [RinDig/icm-architect](https://github.com/RinDig/icm-architect)
- [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
- [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
- [thesysdev/openui](https://github.com/thesysdev/openui)
- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

조사 및 확인일: 2026-12-14
