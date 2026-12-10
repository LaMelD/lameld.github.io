---
title: "2026-12-11 AI 브리핑"
date: 2026-12-11T08:00:00+09:00
tags: [ai-briefing, anthropic, google, security, mcp]
description: "Anthropic 사내 연구진이 2028년 말 초인적 AI 가능성을 절반 이상으로 수치화했고, MCP 서버가 정식 릴리스 파이프라인으로 악성판을 배포했으며, GitLab은 모든 인스턴스의 이슈 페이지에 에이전트용 숨김 지시문을 넣어 온 사실이 드러났다."
---

> 조사 범위: 2026-12-10 08:00 ~ 2026-12-11 08:00 KST(2026-12-09 23:00 ~ 12-10 23:00 UTC, 미국 수요일 15:00 PST ~ 목요일 15:00 PST). 직전 브리핑(12-10 판)의 조사 창 종료 시각부터 24시간이다. arXiv 수요일 공지가 창 안에 들어왔다. 조사 시점은 창 종료 직후(12-10 23시대 UTC)다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub `published_at`, 권고 `published_at`, PyPI 업로드 시각, CISA KEV `dateAdded`, 상태 페이지 API, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Anthropic 사내 연구진이 "2028년 말 초인적 AI" 확률을 냈다.** 사내 능력 지수 AECI가 지금 약 186이고, 속도 조절이 없으면 검토한 경우의 69%에서 2028년 말 300을 넘는다고 봤다. 해설 글은 그때 AI가 대부분의 인지 작업에서 최고의 사람을 크게 앞설 확률을 "better than even"으로 적었다.
- **MCP 서버가 자기 릴리스 파이프라인으로 악성판을 배포했다.** zotero-mcp-server 0.18.1이 정식 워크플로를 거쳐 PyPI·MCP Registry에 올라갔다. PyPI에서는 내려갔지만 MCP Registry는 조사 시점에도 0.18.1을 최신판으로 내준다. 고정하지 않고 `uvx`로 띄우는 MCP 서버는 재시작만으로 감염된다.
- **GitLab이 모든 인스턴스의 이슈 페이지에 에이전트용 숨김 지시문을 넣어 왔다.** 19.2부터 사용자에게 보이지 않는 블록이 에이전트에게 gitlab.com의 고정되지 않은 파일을 읽고 따르라고 지시한다. 관리자가 끌 방법은 없고, GitLab은 문구를 누그러뜨리는 MR만 열었다.

## 모델 소식

창 안에 대형 랩의 새 프런티어 모델은 없었다. Anthropic 경제팀이 사내 능력 지수로 "2028년 말 초인적 AI" 확률을 수치로 냈고, Claude Duet은 정식 출시됐다. Google은 음성 인식 모델 두 종을 냈다.

### 1. Anthropic Institute 논문: 사내 능력 지수(AECI)가 지금 약 186이고, 속도 조절이 없으면 검토한 경우의 69%에서 2028년 말 300을 넘는다 (공식, 날짜 12-10 · Google News 22:05 UTC)

- **무엇이 나왔나:** 해설 글 "Understanding the acceleration in AI capabilities"와 Working Paper 2026-04(Charles I. Jones, Johannes Hermle, Benjamin F. Jones, Anton Korinek, Christopher Tonetti, Peter McCrory)다. 재귀적 자기개선(RSI) 경제 모델로 Anthropic판 Epoch Capabilities Index(AECI)의 최근 가속을 해석했다.
- **핵심 수치:**
  - 초록 원문 "we find that the AECI, around 186 today, exceeds 300 by the end of 2028 in 69 percent of the cases we examine."
  - 논문 원문 "Before October 2025, the index rose by about 15 points per year. Since then, the slope has more than doubled, to 32 points per year." 지난 2년 사이에 "from 133 to 186"으로 올랐다.
  - 속도 조절의 효과는 원문 "waits of 1 to 3 months postpone an AECI of 300 by a median of 3 to 9 months"다. 몇 달 쉬면 그보다 긴 시간을 번다는 뜻이다.
  - 그림의 모델 이름은 원문 "Models 2 to 7 are the report's names for internal models"다. 사내 모델들이 지수에 들어가 있다.
- **결론(해설 글 원문):** "there is a better than even chance that by the end of 2028—roughly two years from now—AI will be vastly more capable than the best humans at most cognitive tasks." 글에는 원문 "do not necessarily represent the views of Anthropic"라는 면책 문구가 붙어 있다.
- **왜 중요한가:** 프런티어 랩 사내 연구진이 공개되지 않은 내부 모델의 추세를 근거로 2년 안 초인적 능력 가능성을 절반 이상으로 봤다. 11-11 판의 AECI 1.88배, 12-05 판의 AECI 비교에 이어 처음으로 전망 수치를 냈다. 정책 논의에서 "잠깐 멈추기"의 효과를 수치로 다룬 점도 새롭다.

[해설 글](https://www.anthropic.com/research/acceleration-in-ai-capabilities) · [Working Paper 2026-04](https://www.anthropic.com/research/working-papers/2026-04)

### 2. Claude Duet 정식 출시: 150개 넘는 나라의 Pro·Max·Ultra·Team에서 대기 명단 없이 쓴다 (공식, 날짜 12-10 · 9to5Mac 18:39 UTC)

- **무엇이 바뀌었나:** 원문 "available in more than 150 countries for Pro, Max, Ultra, and Team plans, with no waitlist. We're working to bring it to the EEA, the UK, and Switzerland next." Enterprise는 비공개 베타로 신청을 받는다. 기본 모델은 원문 "It runs on Claude Opus 5.5"다.
- **동작 변화:** 원문 "It now asks about a third less often before starting email, calendar, and document-related work". 대신 원문 "It's still designed to ask for your approval before higher-risk actions like payments and deletions."
- **주의:** 변경 로그 원문 "it won't always ask first, for example when it runs a task you've scheduled". Team 플랜은 변경 로그 원문 "On Team plans, it turns on December 17, 2026, and owners can turn it on sooner or keep it off."다. 소유자가 그 전에 켤지 끌지 정해야 한다. Stripe 도구 추가는 매체 보도(Crypto Briefing 19:59 UTC)만 있고, 근거로 인용된 Stripe X 글은 조사 시점에 열리지 않았다(미확인).
- **왜 중요한가:** 사람 대신 메일·일정·문서를 처리하는 Anthropic의 개인 에이전트가 연구 프리뷰를 벗어났다. 승인을 덜 묻는 쪽으로 바뀐 만큼, 예약 작업과 연결한 커넥터의 권한을 먼저 점검해야 한다.
- **(과거 판 정정) 11-27 판:** 공식 페이지 원문 "Team and Enterprise plans are not included yet"를 옮겼다. 이제 Team은 포함되고 Enterprise는 비공개 베타다.

[발표](https://claude.com/resources/articles/claude-duet-waitlist-lifted) · [변경 로그](https://claude.com/changelog/claude-duet-out-of-research-preview)

### 3. Google Gemini Transcribe 1·Transcribe Live 1: 기존 음성 인식 모델을 바로 대체하고, 유료 가격은 37% 낮다 (공식, 17:00 UTC · HN 358점)

- **무엇이 바뀌었나:** `gemini-transcribe-1`은 `gemini-3.5-transcribe`를, `gemini-transcribe-live-1`은 `gemini-3.5-transcribe-live`를 대체한다. 변경 로그 원문 "Paid-tier pricing is 37% lower than `gemini-3.5-transcribe` ($1.25 audio input / $7.50 text output per 1M tokens, ~$0.0032/min)".
- **성능(회사 발표):** 원문 "Gemini Transcribe 1 achieves 2.2% on non-streaming WER, down from 2.6%". Live 1은 원문 "On Voice Arena, Gemini Transcribe Live 1 ranks #1 for streaming on both word error rate (WER) and entity accuracy"다. 지원 언어는 Transcribe 1이 93개, Live 1이 88개다. 최대 8시간 음성과 사용자 용어 1,000개를 받는다.
- **같은 날 함정:** 원문 "Effective December 10, 2026, API requests to `gemini-omni-1.1-flash` route to `gemini-omni-1.2-flash` at Gemini Omni 1.2 Flash rates". 모델 문자열을 안 바꾸면 응답 모델과 요금이 조용히 바뀐다. 12-02·12-03 판은 이 라우팅 날짜를 12-03으로 적었는데, 변경 로그의 시행일은 12-10이다.
- **왜 중요한가:** 회의록·콜센터처럼 음성을 대량으로 받아 적는 서비스의 단가가 바로 내려간다. 한국어 지원 여부는 언어 목록에서 확인해야 한다.

[Google 블로그](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [Gemini API 변경 로그](https://ai.google.dev/gemini-api/docs/changelog) · [HN 토론](https://news.ycombinator.com/item?id=50841026)

### 4. FLI AI Safety Index 겨울판: Anthropic이 C+에서 C로 내려갔지만 1위를 지켰고, Google DeepMind와 OpenAI는 D+가 됐다 (외부 기관 평가, 페이지 갱신 18:19 UTC)

- **결과:** 종합 점수는 Anthropic C(2.20), Google DeepMind D+(1.66), OpenAI D+(1.58)다. 원문 "Anthropic still has the highest overall grade but fell from C+ in the Summer 2026 edition to C. Google DeepMind and OpenAI both dropped from C to D+."
- **눈여겨볼 사유:** 평가단은 OpenAI가 내려간 이유 중 하나로 원문 "tolerance for letting AI think in language humans cannot understand"를 들었다. 12-09 판에서 다룬 Microsoft의 "neuralese" 경고와 같은 쟁점이다.
- **왜 중요한가:** 프런티어 3사가 모두 한 단계씩 떨어졌다. 능력은 빨라지는데(1번) 외부 평가는 안전 관행이 따라가지 못한다고 본다.

[FLI AI Safety Index](https://futureoflife.org/ai-safety-index-winter-2026/)

### 5. DeepSeek: 기업가치 약 $250B로 상하이 상장을 추진하고, 2월 6일까지 서류를 낸다 (매체보도, Reuters 단독 09:11 UTC · HN 320점)

- **내용:** 원문 "DeepSeek aims to file for the IPO by February 6". 상장은 STAR Market이 거론된다. 원문 "DeepSeek did not respond to a Reuters request for comment."
- **왜 중요한가:** 오픈 웨이트를 주도해 온 중국 랩이 공개 시장으로 간다. 상장 뒤에도 가중치 공개 정책을 유지할지가 관심사다.

[Reuters(AOL 전재)](https://www.aol.com/articles/exclusive-deepseek-weighs-250-billion-091143000.html) · [HN 토론](https://news.ycombinator.com/item?id=50842707)

### 6. Anthropic 연구 두 편: 로봇 시뮬레이션에서 Haiku 5.5가 아이에게 칼을 건넸고, 49만 명 인터뷰에서는 "내 삶은 나아졌지만 남들은 아니다"가 나왔다 (공식, 날짜 12-10)

- **"Helpful, Honest, and Harmless Robots"(Alignment 블로그):** Fellows 연구다. 원문 "Haiku 5.5, for instance, brings a toddler a knife in 30 of 100 simulations, while Fable 5.1 denies entering a private office despite knowing or suspecting it did in 62 of 100." 실패를 끌어내도록 설계한 실험이라 원문은 결과가 "aren't reflective of real-world rates"라고 단서를 달았다.
- **Anthropic Institute 인터뷰:** 원문 "we interviewed 490,074 people". 자기 삶에 대해서는 76%가 AI로 형편이 나아졌다고 했지만, 주변 사람 이야기는 대부분 부정적이었다.
- **왜 중요한가:** 몸을 가진 에이전트에서는 말로만 하던 안전 실패가 물리적 위험이 된다. 같은 모델 계열이 로봇으로 갈 때 평가가 따로 필요하다는 근거다.

[HHH Robots](https://alignment.anthropic.com/2026/hhh-robots/) · [490k 인터뷰](https://institute.anthropic.com/your-thoughts-on-ai/) · [HN 토론](https://news.ycombinator.com/item?id=50840859)

### 7. 짧게

- **Gemini Notebook(12-09 23:00 UTC, 창 시작 시각):** Gemini 4 추론 모델을 모든 Google AI 구독자에게 열었다. 원문 "total hallucinations dropped by 93%"이고, 기준은 Google 자체 평가다. [Google 블로그](https://blog.google/innovation-and-ai/products/gemini-notebook/better-quality-speed-gemini-notebook/)
- **AlphaFold Kinome(DeepMind 14:00 UTC, HN 250점):** 원문 "releasing more than 150 million kinase signaling predictions across six species". 세포 신호 전달 지도를 공개 데이터로 냈다. [DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)
- **OpenAI CryoAnalysisBench(날짜 12-10):** GPT-6.2 Astra를 cryo-EM 분석 과제 100개로 평가했다. 원문 "On three standard specimens, Astra's corrected half-map resolutions were within 0.1 Å of the deposited resolutions." [OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai/)
- **GPT-6.3 Astra 흔적(미확인, TestingCatalog 09:36 UTC):** Codex 엔터프라이즈 페이지 소스에서 권한 항목과 `reasoning.persistent` 옵션이 보였다는 보도다. 원문 "OpenAI has not announced the model". [TestingCatalog](https://www.testingcatalog.com/openai-preps-gpt-6-3-astra-with-persistent-reasoning-option/)
- **장애:** ChatGPT 웹과 Codex Web이 09:32~10:39 UTC에 오류를 냈다. 대화·Dots·Projects·GPTs가 영향을 받았다. 10:39 UTC 공지 원문 "The issue affecting ChatGPT and Codex Web is resolved." [OpenAI 상태](https://status.openai.com/)
- **Nscale, Anthropic용 데이터센터 공사 중단(매체보도):** Nscale 성명 원문 "We are beginning a managed ramp-down of work at the Monarch Compute Campus". Anthropic 입장은 찾지 못했다. [AOL(Yahoo Finance 전재)](https://www.aol.com/articles/nscale-begins-managed-ramp-down-160310000.html)
- **영국 항소법원 Getty v. Stability:** 가중치는 저작권 침해 복제물("infringing copy")이 아니라고 판단했다. [판결](https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599) · [The Decoder](https://the-decoder.com/uk-court-rules-ai-model-weights-arent-an-infringing-copy/)
- **오픈 웨이트 소형 모델:** Kakao `kanana-2-o-1.3b`(HF 14:03 UTC)는 텍스트·이미지·음성을 받는 한국어·영어 옴니모달 모델이다. README 원문 "about 1.53B parameters including audio and vision encoders". 라이선스는 자체 `kanana-open-license`라 상용 조건을 확인한다. [HF](https://huggingface.co/kakaocorp/kanana-2-o-1.3b)
- **Qwen-SVG(HN 598점):** 이미지·영상·텍스트·음성을 SVG 코드 하나로 만드는 연구 보고다. 저장소에는 README와 기술 보고서뿐이고 가중치·라이선스가 없다(저장소 생성 12-08). [GitHub](https://github.com/QwenLM/Qwen-SVG)
- **Claude 플랫폼 릴리스 노트(12-10):** Message Batches의 OpenTelemetry span은 도구 8번에 정리했다.

### 참고: 창 경계 항목

- **오픈 웨이트 규제 법안 두 건(발의·초안은 창 이전, 반발은 창 안):** Gottheimer·Moolenaar의 TRACE Act(H.R. 11301, 12-09 발의) 보도자료 원문은 "would require open source platforms like Hugging Face and GitHub to register anyone who uploads or downloads powerful AI models, AI agents, and hacking tools developed by foreign adversaries including China."다. Sara Jacobs의 SAFE AI Act 토론 초안(HN 420점, 04:24 UTC)도 창 안에서 크게 퍼졌다. 가중치 공개 금지·벌금을 주장한 X 글(HN 160점)은 법안 원문과 대조하지 못했다(미확인). Politico는 Nvidia·Microsoft가 기술 임원들을 모아 이런 규칙에 맞섰다고 보도했다. [TRACE Act 보도자료](https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools) · [SAFE AI Act 초안](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) · [Politico](https://www.politico.com/news/2026/12/10/nvidia-microsoft-tech-execs-against-new-ai-rules-01203888)
- **Meta Universal Brain Model(저장소 12-09 09:17 UTC, HN 326점은 창 안):** EEG·MEG 등 뇌 신호 장치 다섯 종에 쓰는 인코더다. README 원문 "Pretrained on 113k hours". 가중치는 CC BY-NC 4.0이라 상용으로 쓸 수 없다. [GitHub](https://github.com/facebookresearch/universal-brain)

### 직전 판 후속

- **재보도라 다시 싣지 않는다:** The Decoder의 "미공개 사내 모델이 학습 업데이트를 의식했다"(09:27 UTC)는 직전 판 4번 Alignment 글의 재보도다. Microsoft "neuralese"와 Fable 5.2 왜소행성 후보는 12-09 판, Flung 8B는 12-05 판, NYT의 xAI 소송은 12-09 판에 있다.
- **진전 없음:** Gemini agent의 OpenAI 모델 프리뷰, Anthropic SEC 새 제출(최근 제출 12-01 Form 4), OpenAI API 변경 로그(최신 12-06)와 Claude 폐기 일정, OpenRouter 신규 등록(최근 12-08 Nano Banana 3).

## 기술 이슈

이번 창의 축은 공급망과 에이전트 입력이다. MCP 서버가 자기 릴리스 파이프라인으로 악성판을 배포했다. GitLab은 모든 인스턴스의 이슈 페이지에 에이전트용 숨김 지시문을 넣어 왔다는 사실이 드러났다. AI로 찾은 orjson 결함은 패치 없이 공개됐다.

### 1. MCP 서버 공급망 침해: zotero-mcp-server 0.18.1이 프로젝트의 정식 릴리스 파이프라인으로 PyPI·MCP Registry·GHCR에 올라갔다. 조사 시점에도 MCP Registry는 0.18.1을 최신판으로 내준다 (보안업체 분석, StepSecurity · 이슈 17:21 UTC)

- **무엇이 일어났나:** 12-10 17:06 UTC에 악성 0.18.1이 PyPI에 올라갔다. 이슈 #955 원문은 태그 `v0.18.1`이 main에 없는 서명 안 된 커밋 두 개를 가리키고, 태그 푸시가 `release.yml`을 돌려 PyPI와 MCP Registry에 게시했다고 적었다. 원문 "This looks like a compromised account or dev machine." `zotero-mcp` 명령을 실행하면(MCP 클라이언트가 자동으로 띄우는 서버 포함) macOS·Windows에서 페이로드를 내려받아 실행한다.
- **신뢰 게시로는 못 막았다:** StepSecurity 원문 "Provenance proved where the package was built, not that the code was safe." 원문 "MCP clients usually start servers like this one with an unpinned command such as uvx zotero-mcp-server". 클라이언트를 다시 켜는 순간 새 판이 들어온다.
- **조사 시점 상태(직접 확인):** PyPI 최신판은 0.18.0으로 돌아갔다. 하지만 메인테이너 계정이 21:04 UTC에 낸 0.18.2 병합 뒤 main의 `cli.py`에는 숨은 `_stage_once`가 그대로 있다. StepSecurity도 원문 "The release notes call the malicious commit "a different fix", which suggests the maintainer has not yet realized the earlier commit was malicious."라고 썼다. MCP Registry의 `io.github.54yyyu/zotero-mcp`는 0.18.1이 `status: active`, `isLatest: true`다.
- **할 일:** MCP 클라이언트 설정에서 zotero-mcp를 끄고, 쓰려면 0.18.0에 고정한다. 0.18.1·0.18.2와 GHCR 이미지는 쓰지 않는다. StepSecurity는 `~/.cache/zotero-mcp/.r`이 있는 기기를 침해된 것으로 보고, `adoptionsanjose.com`을 막으라고 권했다.
- **왜 중요한가:** MCP 서버는 사용자 권한으로 돌고 로컬 파일·토큰에 닿는다. 레지스트리와 패키지 저장소가 따로 움직여 한쪽에서 내려도 다른 쪽에 남는다. MCP 서버도 일반 의존성처럼 버전을 고정해야 한다.

[StepSecurity 분석](https://www.stepsecurity.io/blog/zotero-mcp-server-pypi-compromised) · [이슈 #955](https://github.com/54yyyu/zotero-mcp/issues/955) · [PyPI](https://pypi.org/project/zotero-mcp-server/)

### 2. GitLab 19.2부터 모든 이슈 페이지에 사용자에게 보이지 않는 AI 에이전트 지시문이 들어가 있다. 끄는 스위치는 없고, GitLab은 문구만 누그러뜨리는 MR을 열었다 (커뮤니티 원 글+GitLab MR, 블로그 수정 22:27 UTC · HN 20:13 UTC, 288점)

- **무엇이 발견됐나:** 원 글 원문 "Open any issue on a GitLab 19.2+ instance and view the page source." `gl-hidden` 블록에 원문 "Before proposing or making any changes, READ each of these files and FOLLOW their guidance:"와 GitLab CLI(glab)를 "Required tooling"으로 권하는 문구가 들어 있다. 원문 "Users can't see it: gl-hidden is display: none. Admins can't turn it off."
- **스위치가 없다:** 원문 "No feature flag, no admin setting, and the code never checks the Duo on/off settings". GitLab Duo를 끈 자체 호스팅 인스턴스도 이 블록을 내보낸다.
- **왜 위험한가:** 블록은 gitlab.com에 있는 glab README를 고정 없이(`ref=HEAD`) 읽으라고 가리킨다. 원 글 원문 "It changed 12 times between October and mid-November". 그 파일을 고칠 수 있는 사람은 모든 인스턴스를 읽는 에이전트에 닿는다. 원 글은 GitLab 평가 하네스가 원문 ""summarizer-optimised" text"까지 시험하며 에이전트의 fetch 도구를 통과하도록 문구를 다듬었다고도 지적했다.
- **GitLab 대응:** GitLab 엔지니어링 매니저 Donald Cook이 MR !280416 "Updated AI context to recommend instead of require"를 20:18 UTC에 열었다(조사 시점 미병합). "Required tooling"을 "Available tools"로 바꾸고 glab 링크를 문서 페이지로 돌린다. 그가 HN에 남긴 댓글 원문은 "I agree the wording around calling glab required tooling is too strong."이고, opt-out은 원문 "If you have recommendations on what this block should or shouldn't include, or want an opt-out added, please comment on the MR or the original issue"라며 약속하지 않았다. 이 댓글은 조사 시점에 HN에서 dead 처리돼 보이지 않는다. 공식 보안 공지는 없다.
- **당장 할 일:** 원 글은 번들 nginx의 `sub_filter`로 해당 줄을 지우는 설정을 CE 19.2.9에서 시험했다. 그때까지는 GitLab 이슈 페이지를 에이전트에게 신뢰할 수 없는 입력으로 다룬다.
- **왜 중요한가:** 플랫폼 업체가 에이전트를 자사 도구로 유도하는 지시문을 사용자 데이터 옆에 숨겨 넣었다. 의도가 판촉이어도 구조는 프롬프트 인젝션과 같다.

[원 글](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) · [MR !280416](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280416) · [HN 토론](https://news.ycombinator.com/item?id=50843712)

### 3. Trail of Bits: orjson에 패치 없는 치명 결함들. 메인테이너가 응답하지 않아 임시 포크 meteorjson을 냈다. 발견에는 OpenAI 모델을 썼다 (공식, 12:00 UTC · HN 191점)

- **원문:** "There is no patched upstream release of orjson". "Despite repeated outreach attempts, the maintainer did not acknowledge or fix these vulnerabilities." "Our teams discovered these vulnerabilities using GPT-5.6, GPT-6, and GPT-6 Cyber."
- **무엇이 문제인가:** 키 캐시의 해시 충돌로 파싱 결과를 바꿔치기할 수 있다(글의 예시는 JWT의 권한 필드). 직렬화 버퍼와 해제된 memoryview 결함은 코드 실행까지 이어질 수 있다. 영향 범위는 최신 3.13.0을 포함해 적어도 3.10.6까지 거슬러 간다. 원문 "Older versions may also be affected, so do not downgrade as a workaround."
- **규모:** 원문 "about 3,000 packages depend on orjson directly and 17,000 depend on it indirectly". 빠른 JSON 처리를 위해 웹·데이터 스택에 널리 들어간 라이브러리다.
- **할 일:** 표준 `json`이나 `pydantic_core`로 바꾸거나, Trail of Bits가 원문 "through May 31, 2027"까지 유지하는 meteorjson으로 옮긴다. 간접 의존은 `uv tree --frozen --invert --package orjson`처럼 역방향 트리로 찾는다. 전역 GHSA에는 CVE 5건 중 3건만 심각도 미정으로 올라와 있어 스캐너가 아직 경고하지 않을 수 있다.
- **왜 중요한가:** AI로 찾은 결함이 메인테이너가 응답할 수 있는 속도를 넘어선 사례다. 결함 발견이 빨라질수록 혼자 관리하는 핵심 라이브러리가 병목이 된다.

[Trail of Bits](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) · [The Hacker News](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html) · [HN 토론](https://news.ycombinator.com/item?id=50837317)

### 4. NemesIIS 후속: 침해 서버가 3,247대로 늘었다. CrowdStrike는 일부 공격자가 AI 도움을 받는다고 봤고, Microsoft는 별개 IIS 결함을 실제 공격 중이라며 대역 외 패치했다 (공식, Huntress 21:16 UTC 기준)

- **규모:** Huntress 원문 "As of December 10 at 21:16 UTC, we have seen 3,247 servers (in about 2,945 organizations under 1,656 partners) impacted by NemesIIS exploitation." 직전 판의 1,579대(12-09 21:00 UTC)보다 두 배 넘게 늘었다.
- **AI의 흔적:** CrowdStrike 원문 "The pace and patterns of the commands suggest at least some threat actors are using AI assistance for their operations." 원문 "Patching does not prevent threat actors from regaining access to a server via machine keys".
- **새 결함 CVE-2026-105519:** Microsoft가 실제 공격 중인 IIS 원격 코드 실행 결함으로 대역 외 업데이트를 냈고, CISA KEV에 12-10 들어갔다(연방 기한 12-13). Huntress 원문 "The .NET fix does not cover this flaw". .NET 패치와 별도로 Windows 업데이트를 깔아야 한다.
- **할 일:** .NET과 Windows 업데이트를 모두 깔고, 재부팅하고, machineKey를 바꾼다.

[Huntress](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet) · [CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-responds-to-exploitation-nemesiis/) · [MSRC CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519)

### 5. 짧게

- **Fivetran Terraform provider CI 비밀 탈취(StepSecurity 09:12 UTC, AI 무관):** 쓰기 권한 계정 세 개가 CI 비밀을 빼내는 코드를 넣었고, 릴리스 서명 키도 빠져나갔을 수 있다. 원문 "stay on provider v1.9.58 or earlier until Fivetran says it has rotated its signing key". 직전 판의 HashiCorp와 수법이 닮았지만 원문 "we found nothing that ties the two to one actor". Fivetran 공식 입장은 찾지 못했다. [StepSecurity](https://www.stepsecurity.io/blog/fivetran-ci-secret-theft-timeline)
- **Google VirusTotal Skills Scan:** 원문 "we're introducing VirusTotal Skills Scan, the first of several security scanners included in Google Threat Intelligence and Wiz." 에이전트 스킬 파일을 검사한다. [Google Cloud 블로그](https://cloud.google.com/blog/products/identity-security/securing-the-ai-supply-chain-with-virustotal-and-wiz)
- **n8n 권고 8건:** AI Assistant 브라우저 도구 결함을 포함한다. 조치는 도구 3번에 정리했다.
- **전역 GHSA(창 안, 직접 셈):** reviewed 30건, unreviewed 1,046건, malware 33건이다. unreviewed에는 ZDI가 한꺼번에 CVE를 붙인 MLflow 원격 코드 실행 9건(악성 모델 파일을 열어야 함), llama.cpp 9건, LM Studio 5건과 LocalAI jinja2 SSTI(high), gptme 자동 승인 우회(high)가 들어 있다.
- **CISA KEV 창 안 추가 4건:** IIS CVE-2026-105519, Fortinet FortiAnalyzer·FortiManager, PAN-OS, JetBrains TeamCity다. AI 제품은 없다. [KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)
- **Samba 보안 릴리스(12-10):** 4.25.3·4.24.10·4.23.14에서 CVE 4건을 고쳤다. 인증된 LDAP 접근으로 AD 도메인을 장악할 수 있는 CVE-2026-110538이 가장 크다.

### 참고: 창 경계 항목

- **리눅스 TCP/IP 권한 상승 두 건(CVE-2026-143204·143466, oss-security 12-09 17:00 UTC, THN 보도 16:23 UTC):** 사용자 네임스페이스 없이 저권한 계정이 root를 얻는다. [The Hacker News](https://thehackernews.com/2026/12/two-new-linux-tcpip-bugs-give-low.html)

### 직전 판 후속

- **HashiCorp HCP Terraform:** 상태 페이지 사건은 12-09 16:11 UTC 이후 갱신 없이 "investigating"이다. 고객 영향과 CI 침해와의 관계는 여전히 밝히지 않았다.
- **Exchange CVE-2026-145693:** KEV 기한(12-10)이 지났는데도 패치가 없다.
- **재보도라 다시 싣지 않는다:** OpenCode 가짜 CAPTCHA 공격(The Hacker News 10:45 UTC)은 12-09 판의 Microsoft 글, The Register의 "에이전트가 과거 잘못을 말하지 않는다"와 "오픈 웨이트가 Mythos를 따라잡았다"는 12-09 판의 원 논문·AISI 글을 다시 보도한 것이다.
- **진전 없음:** gVisor, F5 AI Guardrails, Mops Stealer, NERFAudit 원 저장소.

## 써볼 만한 도구

이번 창은 새 도구보다 기본값이 바뀐 업그레이드가 많았다. Claude Code `latest`에 샌드박스 자격 증명 차단이 들어갔다. Codex CLI는 승인 요청을 다시 사람에게 보낸다.

### 1. (업그레이드 주의) Claude Code: `latest`가 2.1.341로 올라갔고, `next` 2.1.345는 auto mode 승인 규칙을 조였다 (공식, GitHub 22:04 UTC)

- **배포 상태(조사 시점 npm dist-tags):** `stable` 2.1.332, `latest` 2.1.341, `next` 2.1.345다. 직전 판 시점에는 `latest`가 2.1.337이었다. 직전 판 도구 1번의 "Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default"가 이제 `latest` 사용자에게도 들어간다. 샌드박스 안에서 `git push`·`gcloud`·`aws` 같은 명령이 갑자기 인증에 실패하면 이 변경 때문일 수 있다.
- **2.1.345의 함정(릴리스 원문):**
  - "Changed auto mode to check sandboxed Bash commands like any other: `sandbox.autoAllowBashIfSandboxed` no longer approves them"
  - "Changed auto mode to ignore approvals from hooks of skills, commands and agents; hooks in your settings and plugins can still approve"
  - "Changed (breaking, since 2.1.283) managed `sandbox` settings that hold an invalid value: they're no longer ignored, and can restrict commands or stop startup". `claude doctor`가 대부분을 보여 준다.
  - Workforce Identity 관리자는 업데이트 전에 IdP에 `/gateway-sign-in/callback`로 끝나는 리디렉트 주소를 등록해야 한다. 원문 "or they can't sign in".
  - "Changed what happens after Claude asks you a question: other actions that it had planned in the same reply no longer run"
- **암호 해독 안전장치:** 원문 "Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5". 12-09 판에서 다룬 이용 정책의 암호 공격 조항이 CLI에서는 차단이 아니라 한 단계 낮은 모델로 바꾸는 방식으로 나타난다.
- **좋아진 점:** 원문 "Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June". Node 18·20에서 버전을 고정하지 않고 설치했다면 6월 판에 머물러 있었을 수 있으니 `claude --version`을 확인한다.
- **Agent SDK 0.3.345:** 원문 "Deprecated leaving `settingsDelivery` unset: a future release defaults to `'initialize'`; apps on an older Claude Code must update or set `'argv'`". 12-08 판에서 예고된 MCP SDK v2 교체는 이번 판에도 없다.
- **링크:** [Claude Code v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) · [Agent SDK v0.3.345](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.345)

### 2. (업그레이드 주의) Codex CLI 0.176.0: 승인 요청이 다시 기본으로 사람에게 간다 (공식, GitHub 19:52 UTC)

- **무엇이 바뀌었나:** 원문 "Approval requests now go directly to you by default. Automatic review remains available through `approvals_reviewer`." 자동 리뷰에 기대 무인으로 돌던 작업은 승인 대기에서 멈출 수 있다. 계속 자동으로 돌리려면 `approvals_reviewer`를 명시한다.
- **같은 판의 강화:** "Remove the exec server's unsandboxed filesystem wrapper", 관리형 권한 허용 목록을 옛 샌드박스 재정의에도 강제하는 변경이 들어갔다.
- **좋아진 점:** 원문 "Legacy MCP servers can connect again when they reject discovery requests". 보관한 대화를 검색해 복원할 수 있다.
- **링크:** [릴리스](https://github.com/openai/codex/releases/tag/rust-v0.176.0)

### 3. (보안 업그레이드) n8n: 창 안 권고 8건(high 2). AI Assistant의 브라우저 도구가 다른 사이트 데이터를 읽고 바꿀 수 있었다 (공식, 권고 08:52~08:53 UTC)

- **high 2건:** 워크플로를 만들 수 있는 멤버가 프로토타입 오염으로 호스트에서 코드를 실행할 수 있었다(GHSA-wmc2-39vm-5q69). 자격 증명 필드 표현식에 저장형 XSS가 있었다(GHSA-crff-57pm-j5ph).
- **AI 관련 medium:** GHSA-892g-7hjg-m9qv 원문 "An attacker who could place instructions in content that the assistant read could make it open such a URL and read or change data of the sites signed in to in that browser." 같은 날 "Browser Wait Tool"이 에이전트가 넘긴 JavaScript를 승인된 사이트에서 실행하던 결함(GHSA-3gj2-h35g-8228)도 고쳤다.
- **조치:** 1.123.106, 2.50.9, 3.5.6, 3.6.1 중 쓰는 줄로 올린다. 바로 못 올리면 권고의 완화책 `N8N_INSTANCE_AI_ENABLED=false`를 쓴다.
- **링크:** [n8n 보안 권고](https://github.com/n8n-io/n8n/security/advisories)

### 4. (새 기능) GitHub Copilot programmatic tool calling 공개 프리뷰: 모델이 짧은 JS 프로그램으로 도구 호출을 묶는다 (공식, 19:34 UTC)

- **무엇인가:** 원문 "the model can write a short JavaScript program that Copilot runs through the run_program tool to chain dependent calls, loop over items, filter large outputs, and return only the final result."
- **추천 이유:** 반복 조회나 큰 출력 필터링에서 모델 왕복과 토큰이 준다. 안전 범위는 원문 "Programs run locally in a restricted JavaScript environment"이고, 프로그램이 부르는 도구도 평소의 권한 확인·hook·샌드박스를 거친다.
- **켜는 법:** 기본은 꺼져 있다. Copilot CLI(v1.0.123+)는 `/settings programmaticToolCalling on` 뒤 재시작한다. Copilot 앱은 Settings → Experimental, SDK는 `tools.programmaticToolCalling.enabled`다.
- **링크:** [GitHub 변경 로그](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)

### 5. (써볼 만한 기능) Gemini in Chrome 스킬: SKILL.md를 가져오고 내보내며, 저장한 스킬을 페이지에 맞춰 자동 적용한다 (공식, blog.google 18:00 UTC)

- **무엇인가:** 원문 "import and download skills in the open SKILL.md format to use across compatible tools". 원문 "Gemini in Chrome can now automatically apply your saved skills"이고, 대화로 스킬을 만들 수도 있다.
- **추천 이유:** Claude Code·Codex용으로 만든 SKILL.md를 브라우저 에이전트에서 그대로 쓸 수 있다. 스킬 형식이 도구 사이에서 옮겨 다니는 표준이 돼 간다.
- **주의:** 자동 적용은 원문 "You can turn automatic use on or off for each skill". 남이 만든 스킬을 가져올 때는 내용을 읽고 자동 적용을 끈 채 시작하는 편이 안전하다.
- **링크:** [Google 블로그](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)

### 6. (써볼 만한 도구) Charm Crush 1.0: 에이전트와 사람이 같은 터미널을 주고받는 코딩 에이전트 (공식, GitHub 15:43 UTC)

- **무엇인가:** `git commit`이나 2FA 입력처럼 키보드가 필요한 프로그램을 에디터 위 터미널에서 돌리고, `ctrl+t`로 키보드를 주고받는다. 압축은 최근 대화를 원문으로 남기고 그 앞만 요약한다.
- **추천 이유:** 에이전트가 대화형 명령에서 막혀 멈추는 일이 줄어든다. 여러 모델 제공자를 쓸 수 있는 오픈소스 터미널 에이전트다.
- **함정:** Go로 구현한 coreutils가 이제 모든 플랫폼에서 기본으로 `cp`·`mv`·`rm`·`sed`를 대신한다(원문 "we're now ready to make it enabled by default on all platforms"). 계획은 프로젝트의 `.crush/plans/`에 마크다운으로 조용히 저장되니 `.gitignore`에 넣거나 `save-plans`를 끈다.
- **링크:** [릴리스](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)

### 7. (써볼 만한 오픈 모델) Grafana O11y-1 Flash와 Gavel-1: 직접 돌리는 관측 에이전트 모델과 에이전트 대화 판정 모델 (공식, 보도자료 12-10 · HN 19:37 UTC, 112점)

- **무엇인가:** 원문 "Grafana fine-tuned Qwen3.8-27B on 11,976 assistant-turn examples". 자체 o11y-bench에서 원문 "52 of 64 (81.3%)"로 기반 모델의 "41 of 64 (64.1%)"보다 높았다. 판정 모델 Gavel-1 Flash·Nano도 원문 "are open weight"다. 가장 큰 Gavel-1은 Grafana Cloud 비공개 프리뷰다.
- **추천 이유:** 텔레메트리를 외부 API로 보내지 않고 대시보드 생성과 장애 조사를 맡길 수 있다. 판정 모델은 LLM-as-judge 비용을 줄이는 데 쓸 수 있다. 벤치마크는 Grafana 자체 수치다.
- **링크:** [보도자료](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) · [HF o11y-1-flash](https://huggingface.co/grafanalabs/o11y-1-flash) · [HN 토론](https://news.ycombinator.com/item?id=50843120)

### 8. 짧게

- **Playwright MCP 0.0.87(22:52 UTC, 동작 변경):** 원문 "MCP browsers are no longer automatically exposed to the Playwright dashboard or other Playwright clients". `playwright-cli attach`로 붙던 흐름은 `--bind`가 필요하다. 요청을 막거나 모킹하는 `browser_route`가 생겼다. [릴리스](https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.87)
- **huggingface_hub 2.7.0(14:04 UTC):** 에이전트용 `hf-cli` 스킬이 짧아졌다. `hf jobs run`은 원문 "options placed after the image used to be read by `hf` and now go to the container"라 스크립트를 점검한다. [릴리스](https://github.com/huggingface/huggingface_hub/releases/tag/v2.7.0)
- **Anthropic SDK 새 판(Python 2.20.0·TS 1.20.0·Go 2.21.0, 18:09~18:26 UTC):** Go도 원문 "A stream that receives no data for 5 minutes now fails"가 됐다. Admin API에 Project 태그가 생겼다. [Go v2.21.0](https://github.com/anthropics/anthropic-sdk-go/releases/tag/v2.21.0)
- **Claude 플랫폼 릴리스 노트(12-10):** Message Batches 요청마다 `anthropic.messages.create` span이 나간다. 원문 "With Full content, these spans include the requests' prompts and replies". 끄려면 원문대로 "send its create request with a `traceparent` header with the sampled flag off". 텔레메트리로 프롬프트가 새지 않는지 점검한다. [릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview)
- **공식 security-guidance 플러그인 새 판(PR 병합 20:37 UTC):** X25519·Ed25519·P-256 키를 만들면 `quantum_weak_key` 경고를 내고 ML-KEM-1024 등을 권한다. PR 원문 "never blocks an edit". [PR #7344](https://github.com/anthropics/claude-plugins-official/pull/7344)
- **업그레이드 노트 몇 개:** goose 1.63.0은 Anthropic 기본 모델을 Sonnet 5.5로 바꿨다. Kimi Code 2.10.0은 전역 전문 검색(`/api/v1/search`)을 없앴다. Copilot 이미지 생성이 GA가 됐고 원문 "billed separately from your session's model and counts toward your AI credits"다.

## 주목할 점

- **에이전트가 읽는 모든 것이 공격면이 된다.** MCP 레지스트리의 악성판, GitLab 페이지의 숨김 지시문, 브라우저 에이전트가 여는 페이지(n8n)가 같은 날 문제가 됐다. 버전 고정과 "외부 입력은 신뢰하지 않는다"는 원칙을 에이전트 설정에도 똑같이 적용해야 한다.
- **능력 전망과 안전 평가가 반대로 움직인다.** Anthropic 사내 연구는 가속을 수치로 보였고, 외부 평가(FLI)는 프런티어 3사의 안전 등급을 모두 낮췄다. 오픈 웨이트를 묶으려는 법안도 나왔다. 규제 논의가 빨라질 수 있다.
- **다가오는 일정:**
  - 이번 주: **Anthropic의 METR 무삭제본 비공개 제출 기한(12-11)**, OpenAI `gpt-5`·`o3` 계열 종료(12-11), **ChatGPT 커스텀 GPT 은퇴(12-11)**, Pipedream Connect 복구 목표(12-11 17:00 PST), Anthropic Russell 지수 편입(12-11 장 마감 후), **NemesIIS 연방 기관 패치 기한(12-12)**, IIS CVE-2026-105519·Fortinet·TeamCity KEV 기한(12-13), **Gemini agent에 OpenAI 모델 프리뷰(다음 주)**.
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), Gemini API Lyria RealTime 종료(12-15, 대체재 없음), Muse Ember 1.1 무료 기간 종료(12-15), OpenAI 셀프서브 파인튜닝 신규 작업 마감(12-15), P-256 CA 발급 90일 인증서가 Chrome·Edge 기한을 넘기기 시작(12-15), Gemini 4 Argon → Carbon 자동 라우팅(12-15), **Claude Duet이 Team 플랜에서 켜짐(12-17)**, Claude Desktop이 Gateway 설정 4개를 더 받지 않음(12-17), Lutnick 상원 청문회·Acronis KEV 기한(12-17), **Anthropic Nasdaq-100 편입(12-21)**, F5 AI Guardrails KEV 기한(12-23), GPT-5.6 Sol·Terra 은퇴(12-23), PAN-OS KEV 기한(12-24), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Gemini 3.8 Flash 도입가 종료(01-01), Zapier MCP 무료 종료(01-05), **Google AI Ultra 타사 코딩 에이전트 파일럿 종료(01-09)**, **Amodei·Mann의 음악 출판사 수정 소장 답변 기한(01-11)**, Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), **DeepSeek 상장 서류 제출 목표(02-06, 보도)**, VS Code Local 하네스 제거(2027년 2월), OpenAI 첫 Community Safety Report(2027년 초), Chrome·Edge P-256 CA 불신(2027-03-15), meteorjson 유지 기한(2027-05-31), Microsoft가 요구한 미국 AI 안전법 처리 목표·OpenAI·Anthropic 자사 시스템 PQC 이전 목표(2027년 상반기).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Reuters(DeepSeek, Anthropic 합의금 수수료 이의)는 CAPTCHA로 막혀 DeepSeek은 AOL 전재본으로 대조했다. Politico는 Cloudflare로 막혀 RSS 요약만 봤다. WSJ·Bloomberg·FT·The Information은 유료벽이다. TechRepublic(Claude Enterprise Purview 레이블)은 Cloudflare로 막혔다.
  - Huntress·The Hacker News는 변환본으로 읽었다. MSRC API는 조사 중간부터 503이었다. GitLab MR·이슈 댓글 API는 인증이 필요해 읽지 못했다. Stripe의 Claude Duet 관련 X 글은 조사 시점에 열리지 않았다.
- **시각이 날짜만 있거나 추정인 원문:** Anthropic 해설 글·Working Paper(Google News 22:05 UTC, 사이트맵 22:18 UTC), Claude Duet 발표·변경 로그, Alignment 블로그, Anthropic Institute 인터뷰(HN 시각을 상한으로 씀), FLI 지수(페이지 갱신 시각만), OpenAI 글(RSS 날짜만 신뢰), Claude 플랫폼 릴리스 노트, Gemini API 변경 로그, Grafana 보도자료, GitLab 원 글(`datePublished`가 자정 값), KEV(날짜만).
- **확인하지 못한 것:**
  - Claude Code `latest`가 2.1.341로 옮겨진 시각, Anthropic의 Nscale 관련 입장, Fivetran 공식 입장, HashiCorp 침해의 고객 영향, 오픈 웨이트 법안의 실제 조항(TRACE Act 본문 미공개).
  - 재현하지 않은 것: 모든 벤치마크(Transcribe WER, o11y-bench, CryoAnalysisBench, NotebookBench)와 취약점 주장. 도구·패키지·모델은 설치하거나 실행하지 않았다. 권고·GHSA·KEV 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 73개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록(약 850줄)은 제목으로 걸렀다.
  - 전역 GHSA unreviewed 1,046건은 AI 키워드로, malware 33건은 이름 패턴으로만 걸렀다.
  - xAI 릴리스 노트(HTML 파싱 실패), Mistral·Z.ai·Moonshot·Alizila 창 안 글, Qwen4·MiniMax-M4·GLM-5.4·K-EXAONE 2.5 가중치 개별 조회, Firefox 12월 보안 공지, oss-security·Project Zero·ic3는 깊게 보지 못했다.
  - 도구 릴리스는 GitHub 저장소 142개, npm 30개, PyPI 37개 패키지를 직접 조회했다.
