---
title: "2026-12-01 AI 브리핑"
date: 2026-12-01T08:00:00+09:00
tags: [ai-briefing, anthropic, cryptography, ai-safety, coding-agents]
description: "Anthropic이 격자 암호 논문을 공개했지만 실체는 ML-KEM 실제 파라미터에 '은하 규모' 비용이 드는 양자 점근 공격이었고, 같은 날 차세대 모델 학습을 최소 6주 미루며 OpenAI와 함께 '속도 제한'을 요구했으며, Cursor는 Grok Build로 바뀌었다."
---

> 조사 범위: 2026-11-30 08:00 ~ 2026-12-01 08:00 KST(2026-11-29 23:00 ~ 11-30 23:00 UTC, 미국 일요일 15:00 ~ 월요일(사이버먼데이) 15:00 PST). 직전 브리핑(11-30 판)의 조사 창 종료 시각부터 24시간이다. 연휴 뒤 첫 평일이라 공식 채널이 다시 움직였다. arXiv 일요일 공지(11-30 01:00 UTC)는 창 안이고 월요일 공지는 창 밖이다. Anthropic의 공식 X 발표(23:01 UTC)는 창 종료 1분 뒤라 "창 직후"로 표시하고 함께 실었다. 시각은 기사 `article:published_time`·JSON-LD `datePublished`, RSS `pubDate`, GitHub `published_at`·PR 병합·커밋 시각, npm 게시 시각, 웹 서버 `Last-Modified`, Wayback 사본, X 게시 시각(fxtwitter), 상태 페이지 API, 저장소·전역 GHSA `published_at`, CISA KEV JSON, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점(11-30 23시대 UTC) 값이다.

## 오늘의 핵심 요약

- **"Anthropic이 암호를 깼다"는 소문의 실체가 나왔다. 양자 컴퓨터로 돌리는, 점근적으로만 빠른 공격이다.** Anthropic은 내부 Claude 모델이 찾은 격자 암호 논문 4편과 Lean 형식화를 공개했다. 암호학자 단체 CIRG는 ML-KEM·ML-DSA의 실제 파라미터에는 "은하 규모"의 비용이 든다며 양자내성 암호 전환을 계속하라고 권했다. RSA와 고전 공격은 해당하지 않는다. "깼다"는 기사 제목은 틀렸다. 다만 구조 격자 문제의 양자 난도에 대한 신뢰는 낮아졌다.
- **Anthropic이 차세대 모델 사전학습을 최소 6주(11월→1월) 미루고 새 프런티어 모델의 일반 출시를 보류했다.** 기술 인력 100명 이상을 안전 업무로 옮기고, 새 프런티어 모델을 학습 뒤 14일 동안 AI 능력 연구에 쓰지 않는 실험도 한다. Dario Amodei는 "자기 개선 속도 제한"을 담은 입법 골격을 냈다. OpenAI도 같은 날 "초지능에 한계를 두자"는 글을 냈지만 집행 장치는 없다.
- **개발 도구 쪽에서 바꿔야 할 것이 많다.** Cursor는 Grok Build로 바뀌었고 12-07부터 멘션이 `@Build`다. Claude Code 2.1.333은 `--allowedTools` 인자 형식과 SDK 세션 동작을 바꿨다. Claude Sonnet 4.5 API와 OpenAI Agent Builder·`/v1/prompts`·Evals API는 11-30에 종료됐다. Gemini 4 Carbon·Argon은 12-01부터 정가(두 배)다.

## 모델 소식

연휴가 끝난 첫 평일이라 공식 채널이 한꺼번에 움직였다. 가장 큰 흐름은 Anthropic과 OpenAI가 같은 날 "속도를 늦추자"는 글을 낸 것이다. 창 안에 Claude Sonnet 4.5 API 은퇴와 OpenAI Agent Builder 종료도 예정대로 실행됐다. Anthropic의 격자 암호 결과는 기술 이슈 1번에 정리했다.

### 1. Anthropic이 차세대 모델 사전학습을 최소 6주 미루고, 새 프런티어 모델의 일반 출시를 보류했다. Dario Amodei는 에세이에서 "자기 개선 속도 제한"을 담은 입법안을 제안했다 (공식 · CEO 개인 사이트, HN 13:35 UTC·315점)

- **어디에 실렸나:** CEO 개인 사이트 darioamodei.com의 "We Must Pace the Frontier, Part 2"다. 페이지에는 "November 2026"만 적혀 있다. HN 첫 게시가 13:35 UTC이고, Wayback 첫 사본은 13:37 UTC다. anthropic.com 뉴스·연구 페이지에는 관련 글이 없다(23시대 UTC 조회). 11-23 판에서 OpenAI 글이 링크한 Part 1(9월)의 후속이다.
- **학습 연기:** 원문 "We therefore delayed the pretraining of our next model by at least six weeks, from November to January, primarily in order to give us time to improve the security guarding its model weights and the quality of its alignment."
  - 사고 때문이 아니라고 했다. 원문 "This delay was not due to any safety or security incidents or a credible concern that such an incident had occurred".
  - 더 늘릴 수도 있다. 원문 "We will extend the delay if we are not satisfied with our safety and security progress by January."
- **출시 보류:** 원문 "we recently paused the general release of new frontier models (pushing back some model launches) until we can improve our misuse classifiers". 내부 배포도 늦췄다. 원문 "We also delayed full internal deployment of a frontier model". **어느 모델인지, 언제부터 언제까지인지는 밝히지 않았다.**
- **인력 이동:** 원문 "we are now moving over 100 more. This constitutes a substantial fraction of those teams and includes several of our most senior capabilities team leads."
- **자기 개선(RSI) 대기 기간("as an experiment"):** 원문 "For the first 14 days after training each model that advances the frontier of capabilities, we will not apply that model to research aimed at improving the capabilities of future AI models". 법으로 정할 기간은 원문 "set at perhaps 60 to 90 days initially"로 제안했다.
- **보안:** 원문 "We have found and fixed over 18,000 security issues in Anthropic’s internal systems."
- **입법 5원칙:** 원문 "risk assessment requirements, testing and auditing, embedded evaluators, speed limits to prevent full recursive self-improvement, and pacing the frontier of AI". 정부 권한은 출시보다 넓게 잡았다. 원문 "The government should have the ability to block both commercial model releases and internal frontier training/deployments". OpenAI의 perplexity 지표도 언급했다. 원문 "We applaud the release of a perplexity-based measure by OpenAI".
- **매체 제목 주의:** CNN 제목은 "Anthropic is pausing the release of advanced AI models"다. 그런데 같은 기사 본문에 원문 "Anthropic has also continued to release new models in recent months, including making updates to its top-of-the-line Mythos and Fable models."가 있다. 에세이가 말한 것은 "새 프런티어 모델"의 일반 출시 보류다. 기존 모델 서비스가 멈추는 것은 아니다.
- **시장:** CNBC 원문 "Shares of the newly public AI lab closed up nearly 16% on Monday, putting it back above $100 for the first time since its debut". CNBC는 상승 원인을 에세이 하나로 단정하지 않았다.
- **왜 중요한가:** 프런티어 랩이 학습 연기, 출시 보류, 인력 재배치를 숫자와 함께 처음 공개했다. 사용자 쪽에서 보면 Anthropic의 다음 대형 모델은 빨라야 1월 이후에 학습을 시작한다. 이미 끝난 모델의 출시도 오용 분류기 개선이 끝날 때까지 늦어질 수 있다.

[에세이](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [CNN](https://www.cnn.com/2026/11/30/tech/anthropic-pause-ai-models-safety-concerns) · [CNBC](https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html) · [The Decoder](https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/) · [HN](https://news.ycombinator.com/item?id=50699609)

### 2. OpenAI도 같은 날 "초지능에 진화하는 한계를 두자"는 글을 냈다. 공동 기준의 바탕으로 perplexity를 제안했지만 집행 장치는 없다 (공식, 11-30 · HN 18:49 UTC)

- **원칙(원문):**
  - "First, there should be evolving limits on how smart superintelligence becomes relative to people."
  - "Second, progress beyond successive capability thresholds should require demonstrating that sufficient safeguards are in place."
- **기준:** 원문 "We currently believe that perplexity—our closest approximation of model IQ—used alongside other evaluations offers the most promising basis for establishing shared standards". 11-23 판에서 다룬 Jakub Pachocki의 사내 perplexity 공개를 기준으로 삼자는 것이다.
- **선언:** 원문 "We would rather never build superintelligence than build it in a way that surrenders humanity’s control over its own future." 9월 학습 중단도 다시 언급했다(원문 "in September, we paused training and evaluation of our most capable models"). 10-26 판에서 다룬 건이다.
- **차이:** TechCrunch(21:17 UTC)는 이 글이 Dario 에세이 원문 "A few hours after" 나왔다고 전했다. 그리고 원문 "Unlike Amodei, Altman and Brockman don’t propose any mechanisms to enforce the limits they describe."라고 짚었다.
- **왜 중요한가:** 두 선두 랩이 같은 날 "속도 제한"을 공개 요구했다. 다만 Anthropic은 법안 골격과 자기 조치를 숫자로 냈고, OpenAI는 원칙만 냈다. 어느 쪽이든 의회 입법이 있어야 다른 랩까지 묶인다.

[OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future/) · [TechCrunch](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/) · [HN](https://news.ycombinator.com/item?id=50704063)

### 3. (직전 판 1번 후속) Google 계정 정지: Google이 "우리 실수였고 AI 사용과 무관하다"고 공식 설명했다. 12-01부터 SMS 인증을 넓힌다 (공식 X, 02:03 UTC · Pichai 04:06 UTC)

- **@NewsFromGoogle(02:03 UTC):**
  - 원문 "This was a mistake on our part, and has nothing to do with AI usage."
  - 원문 "This temporary account suspension was not the result of Antigravity or Gemini usage."
  - 정책을 어기면 해당 서비스만 막는다고 했다. 원문 "If that service is disabled, it would not affect access to the rest of your Google account."
  - 조치는 원문 "We are significantly expanding the use of SMS verification in situations like this"다. 원문 "This change will start rolling out tomorrow."
- **Sundar Pichai(04:06 UTC):** 원문 "Confirming it was automated account security signals, not Antigravity usage, that caused this temporary account lockdown."
- **복구(창 경계):** 처음 알려진 사례의 당사자는 11-29 15:35 UTC에 원문 "This account has since been unbanned"라고 썼다. 직전 판은 복구 여부를 확인하지 못했다고 적었다.
- **직전 판 정정:** 직전 판은 "AI 구독에 걸린 자동 제재가 계정 전체로 번진다"고 썼다. Google은 이번 정지가 AI 사용 때문이 아니라 자동 보안 신호 때문이었고, AI 정책 위반이면 그 서비스만 막는다고 설명했다. 다만 회사 설명이고, 다른 사례들은 따로 검증하지 않았다. HN에서는 대체 서비스 안내 사이트 bannedfromgoogle.com이 939점을 받았다.

[Google X](https://x.com/NewsFromGoogle/status/2127222026578563134) · [Pichai X](https://x.com/sundarpichai/status/2127253022636130380) · [당사자 X](https://x.com/itsnoahd/status/2127063986550034473) · [HN](https://news.ycombinator.com/item?id=50695375)

### 4. 예정된 은퇴·종료가 실행됐다: Claude Sonnet 4.5 API, Opus 4.8 fast mode, OpenAI Agent Builder와 함께 `/v1/prompts`·Evals API (공식, 11-30)

- **Claude Sonnet 4.5:** Platform 릴리스 노트 원문 "All requests to this model on the Claude API will now return an error." `claude-sonnet-4-5`(날짜 없는 ID)도 포함된다. deprecations 문서는 Amazon Bedrock(`bedrock-runtime`)에서는 원문 "It is available as a deprecated model"이라고 적었다. 대체 모델은 `claude-sonnet-5-5`다.
- **Opus 4.8 fast mode:** 같은 릴리스 노트에 `claude-opus-4-8`에 `speed: "fast"`를 주면 오류가 난다고 적혔다. 10-30 예고대로다. Managed Agents에서 이 설정을 쓰는 에이전트는 새 버전을 만들어야 한다. GitHub Copilot도 같은 날짜로 공지했다.
- **OpenAI:** deprecations 문서에서 11-30 종료 항목 3개가 "지난 폐기" 표로 옮겨졌다. 원문 "`/v1/prompts` and reusable prompt objects", "Evals API and dashboard, Datasets, prompt optimizer, and graders for eval workflows", "Agent Builder". **직전 판은 Agent Builder만 적었다.** 프롬프트 객체와 Evals API도 같은 날 끝났다. 실제 엔드포인트가 언제 막혔는지는 확인하지 못했다.
- **Gemini 4 도입가:** 가격 페이지 표기는 그대로다. Carbon은 "through November 30, 2026"까지 도입가이고 "starting December 1, 2026"부터 정가다(입력 $2→$4, 출력 $10→$20, 100만 토큰당). 창 직후부터 오른 값이 붙는다.
- **할 일:** 로그에서 `claude-sonnet-4-5`, `speed: "fast"`, `/v1/prompts`, Evals API 호출을 찾는다. Gemini 4 Carbon·Argon을 많이 쓰면 12월 비용 추정을 두 배로 고친다.

[Claude 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview) · [Claude deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) · [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations) · [Gemini 가격](https://ai.google.dev/gemini-api/docs/pricing)

### 5. NVIDIA가 미국 밖 네오클라우드에 위치 확인 도구를 의무화했다. Huang의 하원 비공개 질의(12-01)에서는 정보위원회가 빠졌다 (공식 + 매체보도)

- **NVIDIA 보도자료(날짜만, Yahoo 전재 14:00 UTC):**
  - 원문 "NVIDIA will require Fleet Intelligence, a secure tool that enables customers to verify the identity and location of their products for BIS audits, for non-US Neocloud providers."
  - 원문 "Fleet Intelligence today covers over 100,000 datacenter GPUs in the field".
  - 원문 "NVIDIA is implementing the U.S. Department of Commerce’s new remote access rules worldwide."
  - 준법 책임자 자리를 새로 만든다. 원문 "NVIDIA is evaluating external candidates for the role."
- **하원 질의(CNBC 19:02 UTC):** 원문 "The House Intelligence Committee has been excluded from Nvidia CEO Jensen Huang's transcribed interview before Congress on Tuesday". 선서 여부를 두고 말이 엇갈린다. 하원 외교위 대변인은 원문 "Jeffries was incorrect and that Huang's testimony would be under oath"라고 했다.
- **왜 중요한가:** GB300 밀반출 의혹 뒤 NVIDIA가 처음 내놓은 구체적 조치다. Dario 에세이도 같은 날 칩 통제 법안 통과를 의회에 촉구했다. 해외 클라우드에서 GPU를 빌려 쓰는 쪽은 위치 검증 요구가 계약 조건에 들어올 수 있다.

[NVIDIA](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) · [CNBC](https://www.cnbc.com/2026/11/30/jensen-huang-nvidia-congress.html)

### 6. Claude Projects 개편판이 Team·Enterprise에 베타로 열렸다. Team 조직은 12-09부터 기본으로 켜진다 (공식, 11-30)

- **기본값:** 앱 릴리스 노트 원문 "For eligible Team organizations, it starts turning on by default December 9 unless an owner selects "Keep disabled.""
- **사용량:** 발표 글 원문 "A project uses plan limits faster than a single chat does."
- **제외:** 원문 "Projects aren't available to some organizations, including those with the HIPAA-ready configuration". 무보존(ZDR) 조직과 Amazon Bedrock 같은 제3자 경유 조직도 빠진다.
- **할 일:** Team 관리자는 12-09 전에 켤지 정한다. 사용량 한도가 빠듯한 팀이면 "Keep disabled"를 먼저 고른다.

[릴리스 노트](https://platform.claude.com/docs/en/release-notes/claude-apps) · [발표](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)

### 7. 짧게

- **StepFun Step 5 정식판(OpenRouter 06:15 UTC):** 공식 문서 원문 "Step 5 is StepFun's latest flagship model for agentic work." 컨텍스트는 "1M tokens", 최대 출력은 "64K tokens"다. OpenRouter 기준 총 600B·활성 27B MoE, 100만 토큰당 입력 $1·출력 $2.7로 10-09 판의 Preview와 같다. 가중치는 없다. [문서](https://platform.stepfun.ai/docs/en/guides/models/step-5.md)
- **Mistral Clipstral(11-30, HN 14:03 UTC):** 이미지·영상·텍스트 공용 임베딩 모델이다. 원문 "Clipstral has 1.24B parameters: a 409M vision transformer, a 50M spatio-temporal encoder for video and a 783M text encoder." 원문 "The weights and the inference code are available on Hugging Face under the Apache 2.0 licence". 성능 비교는 회사 주장이다. [Mistral](https://mistral.ai/news/mistral-multimodal-embed)
- **Google, Search 기록은 켜 두고 AI 학습만 거부하는 설정(15:00 UTC):** 원문 "you can keep your Search Services History on and opt out of having your future activity in Search services (including Google Search, Maps, and Shopping) used to train generative AI models." 원문 "This new setting will be rolling out globally over the coming months." TechCrunch는 원문 "Google didn’t share the reason for backtracking"이라고 썼다. [Google](https://blog.google/products-and-platforms/products/search/search-services-history-controls/) · [TechCrunch](https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/)
- **Claude Mythos 5.2, AWS GovCloud에서 사이버 방어용으로(HN 15:52 UTC):** 원문 "It’s also the first region where approved customers can use Mythos with workloads subject to ITAR." 승인된 미국 공공 부문 방어 조직만 쓴다. 연결된 AWS 공지 자체는 원문 "Posted on: Nov 9, 2026"이라 새것이 아니다. 11-30에 새로 나온 것은 Anthropic의 안내 글이다. [Anthropic](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) · [AWS](https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-claude-mythos-5-2-govcloud/)
- **Apple, Siri AI 답변에 뉴스 제휴 콘텐츠(The Verge 15:15 UTC):** 원문 "Apple today announced commercial partnerships with a broad range of news publishers to help deliver news content within Siri AI responses." 참여 매체 목록에 "The Chosun Daily"가 있다. EU에서는 원문 "Siri AI is currently unavailable in the EU in iOS, iPadOS, and watchOS." [Apple](https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/)
- **Amazon, AWS Quick에 AI 문서·시트·슬라이드(08:01 UTC):** 원문 "Quick Docs will be available in preview for customers starting in December." 원문 "Quick Sheets and Quick Slides will be available in preview in January 2027." re:Invent 사전 발표다. 창 안에 새 Nova·Bedrock 모델은 없었다. [Amazon](https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work)
- **(직전 판들 후속) OpenAI–Apple:** 별도 소송이 아니라 Apple 사건 안의 반소다. 법원 문서 표지는 Case No. 5:26-CV-07078-EJD, "DEFENDANTS’ COUNTERCLAIMS AND ANSWER"다(N.D. Cal.). [The Verge](https://www.theverge.com/ai-artificial-intelligence/1046922/openai-apple-trade-secrets-countersuit) · [법원 문서](https://storage.courtlistener.com/recap/gov.uscourts.cand.474095/gov.uscourts.cand.474095.217.0.pdf)
- **OpenRouter, 하루 지출에서 Google이 Anthropic을 앞섰다(X 16:37 UTC):** 원문 "Yesterday, OpenRouter users spent more on models from Google than from Anthropic for the first time in 2026." 하루치이고 절대액은 없다. [OpenRouter X](https://x.com/OpenRouter/status/2127441848339988867)
- **Sakana AI CEO(CNBC 07:20 UTC):** 원문 "foundation models are one of the fastest depreciating" 자산이라고 했다. [CNBC](https://www.cnbc.com/2026/11/30/nvidia-sakana-ai-foundation-models-depreciate.html)
- **장애:** Claude의 Mac용 Microsoft 365 추가 기능 장애가 20:45 UTC에 해결됐다. 원인은 원문 "Our upstream provider deployed a fix."다. 창 안 새 Claude 장애는 없다. OpenAI는 ChatGPT 오류 2건이 있었다(14:50 UTC 즉시 해결, 20:45~21:37 UTC). [Claude 상태](https://stspg.io/ffdq2qfv8frk) · [OpenAI 상태](https://status.openai.com/)
- **미확인:** KT '믿:음 K 3.0 Pro'는 매체 보도만 있다. KT 보도자료 원문을 읽지 못했고 HF에도 새 저장소가 없다.
- **직전 판 후속 중 진전 없음:** 영국 하원 METR 무삭제본(12-04 기한), Anthropic 상장 SEC 제출(창 안 0건), Kavukcuoglu FT 발언(재보도뿐), Carlson 소송, DeepSeek V4 Pro Concordia, GigaChat 4, testingcatalog "Opus 5.6", 가중치 401(GLM-5.4, Qwen4-Max, Ling 3.2 Flash, K-EXAONE 2.5). The Register(00:09 UTC)가 직전 판의 Xing4.1-Preview를 "China Mobile" 모델로 적었지만 HF README상 China Telecom이다.

## 기술 이슈

연휴가 끝나며 소문으로만 돌던 암호해독 건의 1차 자료가 창 끝에 나왔다. 전역 GHSA reviewed도 다섯 창 만에 다시 게시됐다. arXiv 일요일 공지(11-30 01:00 UTC)는 창 안이지만, HN에서 주목받은 새 논문은 없었다.

### 1. Anthropic이 격자 암호 논문 4편을 공개했다. 핵심은 "양자 컴퓨터로 돌리는, 점근적으로만 빠른" 공격이다. 암호학자 단체 CIRG는 "ML-KEM·ML-DSA 실제 파라미터에는 은하 규모의 비용"이라며 PQC 전환을 계속하라고 권했다 (공식 1차 자료, CIRG 22:44 UTC · 논문 22:47 UTC · Anthropic X 23:01 UTC는 창 직후)

- **어떻게 공개됐나(UTC):**
  - 01:45: Cardano 창업자 Charles Hoskinson이 X에 논문 제목의 해시를 올렸다.
  - 12:10: X 사용자가 제목을 역산했다(HN 476점).
  - 15:01: Reuters 단독. 원문 "The AI company Anthropic plans an announcement connected to the security of post-quantum encryption, three people familiar with the matter told Reuters". 원문 "Anthropic's announcement was not tied to the security of RSA-2048"(전재본 기준).
  - 18:17: Scott Aaronson 블로그 "Now It Can Be Told".
  - 22:44: CIRG 첫 성명. 22:47: `anthropics/formal-math` PR #66 병합으로 논문 4편과 Lean 형식화가 공개됐다.
  - 23:01(창 직후): @AnthropicAI 공식 발표.
- **무엇을 주장했나(CIRG 성명 원문):**
  - "Anthropic’s most prominent claim is a quantum, quasi-polynomial-time algorithm for attacking certain module-lattice problems, including some versions of Ring- and Module-LWE."
  - "Anthropic said it found no improvement in classical (non-quantum) attacks on any mainstream lattice cryptosystems of either flavor, or in quantum attacks on the unstructured ones."
  - 성명 첫 문장 원문 "On November 16th, Anthropic shared with several of us a collection of mathematical results". 직전 판이 다룬 MIT 비공개 워크숍(11-16~17)의 "Anthropic results" 패널이 이것이다.
- **실제 표준에 대한 영향(CIRG):**
  - 원문 "when applied to NIST’s structured-lattice standards (currently ML-KEM and ML-DSA), Anthropic’s attack algorithm requires vastly more computation than the best previously known attacks." 원문 "the scale of the new attack is galactic".
  - 각주는 가장 작은 파라미터에서도 2^1000 양자 연산이 원문 "would be far below its cost for the smallest parameter sets (ML-KEM-512 and ML-DSA-44)"라고 적었다.
  - 공격이 빨라지는 방향과 표준이 보안을 올리는 방향이 다르다. 공격은 고리 차수 n이 커질 때 빨라진다. 표준은 원문 "while keeping n =256 fixed" 상태에서 성분 수(k)를 늘린다.
  - 다만 원문 "It is reasonable to expect that the attack will be improved in the near future."
- **논문 쪽(저장소 README 원문):**
  - 첫 논문 제목은 "Galactic quasi-polynomial quantum algorithms for integral and module lattices"다. 유출된 제목과 조금 다르다.
  - 출처는 원문 "The results were discovered by an internal research Claude model. The formalization was written by AI models."
  - 나머지 세 편은 비구조 격자의 안전성 근거를 강화하는 결과다. CIRG는 이를 원문 "meaningful evidence in support of the post-quantum security of mainstream unstructured-lattice systems"로 봤다.
  - **함정:** 원문 "That the statements say what the papers say is for the reader to judge; AI readers have compared them with the text." Lean이 확인한 것은 형식화된 정리다. 그 정리가 논문 내용과 같은지는 아직 사람이 검증하지 않았다.
- **Anthropic 발표(창 직후, X):** 원문 "The results do not have practical, real-world consequences for today’s security systems." 원문 "We tested whether it could be extended to pose a practical threat to widely-deployed security schemes—it could not." 결과는 원문 "found using unreleased Claude models"이고, 외부 암호학자와 미국 정부에 초안으로 먼저 공유했다고 밝혔다.
- **Aaronson의 정리:** 원문 "the structured lattice problems called RingLWE and ModuleLWE can no longer be considered quantumly hard". 동시에 원문 "not an imminent danger to current encryption: firstly because the attack needs a quantum computer, secondly because of the huge constants". 다른 소문에는 원문 "If the labs _are_ sitting on any imminent dangers to current encryption, then I have no specific information about that"이라고 선을 그었다.
- **과장된 제목:** Guardian 제목은 "Anthropic to announce it has cracked advanced data protection encryption"이다. 같은 기사 본문은 원문 "what Anthropic appears to have found is a quantum algorithm – and therefore requires a quantum computer to execute."라고 썼다. WSJ 제목도 "Finds Crack"이다. 독일 BSI는 원문 "The cryptography experts at the BSI are reviewing the matter intensively"라고 했다(Reuters 인용).
- **CIRG 각주의 다른 소식:** 원문 "Anthropic’s result is separate from recent classical, slightly subexponential-time attacks on structured lattices using OpenAI’s refutation of the Exponential Time Hypothesis." 이 고전 공격의 원 논문은 찾지 못했다.
- **할 일(CIRG 권고):** 원문 "We recommend continuing the transition to post-quantum cryptography." 적용할 수 있는 가장 높은 보안 수준(ML-KEM-1024 등)을 고르고(원문 "choose the highest security level each application can support"), 하이브리드 구성과 교체하기 쉬운 설계를 유지한다. NIST에는 원문 "prioritize standardizing additional public-key cryptosystems based on diverse designs"를 요구했다.
- **직전 판들과의 관계:** 직전 판은 "Anthropic이 격자 암호를 깼다"를 미확인 추측으로 적었다. 1차 자료로 보면 "깼다"는 표현은 틀렸다. 그러나 구조 격자 문제의 양자 난도에 대한 이론적 결과는 실제로 있었다.

[CIRG 성명](https://cirg.org/statements/1/) · [논문·Lean 저장소](https://github.com/anthropics/formal-math/tree/main/lattices) · [PR #66](https://github.com/anthropics/formal-math/pull/66) · [Anthropic X(창 직후)](https://x.com/AnthropicAI/status/2127538548119339339) · [Aaronson](https://scottaaronson.blog/?p=10405) · [Reuters 전재(SRN)](https://srnnews.com/anthropic-plans-announcement-around-the-security-of-post-quantum-encryption-sources-say/) · [Guardian](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers) · [Security Affairs(BSI)](https://securityaffairs.com/204348/hacking/bsi-reviews-unproven-rsa-2048-cracking-claim.html) · [HN 제목 유출](https://news.ycombinator.com/item?id=50701252) · [HN Aaronson](https://news.ycombinator.com/item?id=50703719) · [HN CIRG](https://news.ycombinator.com/item?id=50707834)

### 2. AI가 찾은 버그가 공개 절차를 바꾸고 있다: 리눅스 커널은 "AI로 찾은 버그는 공개로 다룬다"를 문서에 박았고, Struts CVE 공로자 칸에는 Claude가 올랐다 (공식)

- **커널 보안 버그 보고 지침(커밋 11-27, 7.4-rc5 태그 11-29 22:20 UTC로 창 경계 · Help Net 10:57 UTC):**
  - 커밋 메시지 원문 "when an LLM finds a bug, others find it at the same time, and some may already be working on exploiting it."
  - 문서에 더해진 문장 원문 "Others are then likely to be already working on exploiting the same bug, so keeping it private would protect nobody, while handling it publicly lets everyone fix it quickly without wasting time in a needless embargo."
  - 재현 코드는 공개하지 말라고 했다(원문 "do not publicly share a reproducer"). 검토자는 Greg Kroah-Hartman이다.
- **Anthropic 펌웨어 글(11-30, 수정 16:23 UTC):** EDK II 네트워크 코드의 18년 된 결함 이야기다. 원문 "In early September, we used an unreleased, internal research model to analyze the networking code in EDK II". 같은 결함을 원문 "Google had also found it using one of its models". CVE 자체는 10-29 판에서 다뤘다. 서버 OEM 펌웨어에 수정이 들어갔는지는 제조사별로 확인해야 한다.
- **Apache Struts(oss-security, 창 안):** CVE 10건이 6.13.0·7.5.0에서 고쳐졌다. CVE-2026-133639의 공로자 표기는 원문 "Claude and Ada Logics (finder)"다. CVE-2026-133637·133638은 원문 "Adam Korczynski of Ada Logics, for Anthropic (finder)"다.
- **왜 중요한가:** AI로 찾은 버그는 "여럿이 동시에 찾는다"는 전제가 커널 문서에 들어갔다. 엠바고 없이 수정이 바로 공개되는 흐름이 커진다. 커널과 주요 프레임워크 업데이트 주기를 짧게 잡아야 한다.

[커널 커밋](https://github.com/torvalds/linux/commit/7223b970e1c7) · [Help Net](https://www.helpnetsecurity.com/2026/11/30/linux-kernels-security-bug-reporting-guide/) · [Anthropic](https://www.anthropic.com/research/server-firmware-vulnerability) · [Struts CVE-2026-133639](https://seclists.org/oss-sec/2026/q4/930)

### 3. React2Keys: React2Shell 취약점을 AI로 자동화한 공격이 비밀값 5만여 개를 훔쳤다. 훔친 Claude Code 로그인 토큰으로 피해자 구독에서 추론까지 돌렸다 (벤더 연구, BleepingComputer 12:39 UTC · CloudSEK 17:06 UTC)

- **규모(CloudSEK 원문):** "Over 50,000 credentials from 19,000+ victims worldwide were stolen in React2Keys, an AI-powered campaign exploiting the React2Shell vulnerability." 회사 집계다.
- **AI 악용:** Claude Code 항목 원문 "Steals a victim's own Claude Code login tokens, refreshes them, runs inference billed to the victim's subscription." OpenAI 키는 피해자 네트워크 안에서 실제 요청으로 유효성을 확인했다.
- **함정:** 원문 "Because stolen credentials work independently of the vulnerable app, patching alone is insufficient." 공격자가 `authorized_keys`에 SSH 키를 심어 둔다.
- **할 일:** React Server Components·Next.js를 React2Shell(CVE-2025-55182) 패치판으로 올린 것만으로는 끝나지 않는다. 그 서버에 있던 클라우드 키, LLM API 키, GitHub 토큰, Claude Code OAuth 토큰을 모두 교체하고 `~/.ssh/authorized_keys`를 점검한다.

[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)

### 4. AI 공격·방어 도구 동향 (벤더 연구 + 매체보도)

- **악성코드가 AI 리버싱 방해 도구를 쓰기 시작했다(SentinelLabs 14:00 UTC):** 오픈소스 도구 BLA는 LLM 분석 에이전트를 방해하려고 만든 것이다. 원문 "A VirusTotal hunt found 210 matching files from 101 distinct sources in the three weeks after BLA's release." 효과는 제한적이었다. 원문 "BLA slowed but did not stop analysis." [SentinelLabs](https://www.sentinelone.com/labs/blinding-llm-agents-open-source-tool-aims-to-defeat-ai-assisted-reverse-engineering/)
- **사고대응 업체들이 피해 기업을 돌려보낸다(Reuters, CNBC 전재 15:01 UTC):** 한 업체 관계자 원문 "During that day, we rejected the same amount of victim companies that we rejected from January to June." [CNBC](https://www.cnbc.com/2026/11/30/overwhelmed-cyber-firms-turn-away-hack-victims-as-ai-powered-attacks-surge.html)
- **College Board 침해(공지 11-29 19:00 UTC 갱신, The Verge 20:32 UTC):** 원문 "this activity involved sophisticated AI tools". 원문 "we have no evidence of improper access to our repository of test scores and content." [College Board](https://newsroom.collegeboard.org/securityupdate)
- **nvdriver 논란(HN 12:24 UTC·754점):** README는 원문 "a clean-room, open-source" Rust NVIDIA 커널 드라이버라고 소개한다. 그런데 저장소의 에이전트 지침 `AGENTS.md`는 원래 드라이버 함수를 원문 "Decompile/disassemble the original 580.178.04 function and its callees completely"하라고 지시한다. 저장소 생성은 11-27이고 라이선스 필드는 비어 있다. LLM으로 만든 코드를 "클린룸"이라 부를 수 있는지가 HN의 논점이다. 운영 환경에 쓰기에는 이르다. [저장소](https://github.com/QuixiAI/nvdriver) · [HN](https://news.ycombinator.com/item?id=50698903)
- **(직전 판 3번 후속) "Claude가 ML 작업을 방해한다" 글이 창 안 HN 1위(12:09 UTC·1,014점):** 원 글은 Reddit이라 읽지 못했다. HN 댓글 337개에서 Anthropic 직원 답글은 찾지 못했다. 반론 댓글 원문 "It's important to distinguish what is "sabotage" (i.e., malicious intent) from "the model doesn't do what I want or expect."" 새 재현 자료나 공식 성명은 없다. Xinya Du 저장소는 여전히 404다. [HN](https://news.ycombinator.com/item?id=50698797)

### 5. 전역 GHSA(직접 셈): reviewed가 다섯 창 만에 30건 나왔지만 전부 07~10월 권고의 늦은 미러다. unreviewed는 커널 CVE 1,261건 때문에 1,733건이 됐다 (공식 GHSA)

- **reviewed 30건(17:33 UTC부터):** critical 6, high 15, medium 7, low 2. 저장소 공개일이 모두 07~10월이다.
  - **PyTables(critical, ≤3.11.1, 수정판 없음):** 악성 `.h5` 파일을 열어 메타데이터를 읽기만 해도 코드가 실행된다. `pandas.read_hdf()` 경로도 해당한다. 출처를 모르는 HDF5 데이터셋은 열지 않는다.
  - jupyter-mcp-server(critical): 이전 수정을 `Host: localhost` 위조로 우회한다. 2.1.3 미만.
  - mcp-ssh-manager 명령 주입 high 2건(3.6.7·3.8.5에서 수정), powershell-mcp WinRM 비밀번호 노출(high).
  - Hugo 0.152.0 이상 0.168.0 미만(medium, 21:49 UTC): 테마의 `module.replacements`가 마운트 제한을 우회한다. 0.168.0에서 고쳐졌다. 외부 테마를 받아 쓰는 Hugo 사이트는 버전을 확인한다. 이 블로그를 빌드하는 0.166.0도 범위 안이다.
- **unreviewed 1,733건:** 리눅스 커널 CNA가 1,261건이다(대부분 15:32 UTC 일괄). 커널을 뺀 472건 중 AI 관련은 이렇다.
  - Kong AI Gateway 포함 Kong Gateway Enterprise high 7건.
  - Languagemodels 1.0.0: 악성 HF `chat_template`로 코드 실행(CVE-2026-139989).
  - vLLM ≤0.34.0 멀티모달 해시 검증(0.34.1rc0에서 수정).
  - Aider ≤0.86.2 셸 확인 우회, agent-zero ≤2.16 인증 누락. 둘 다 수정 PR 대기다.
- **malware 61건:** npm 40, PyPI 17, NuGet 4. 다수가 WhatsApp 라이브러리 `baileys` 계열 타이포스쿼트다. 에이전트 스킬 패키지는 없다.
- 추적 저장소 134곳 조회에서 창 안 저장소 권고는 0건이다.

### 짧게

- **CISA KEV 창 안 2건(19:44 UTC):** Rejetto HFS CVE-2026-61500은 기한이 12-03(3일)이다. 원문 "recover the session-cookie signing key from predictable values in login responses, forge an administrator session cookie, and execute arbitrary code". TYPO3 CVE-2026-125160은 기한 12-14다. [KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)
- **usb2shell CVE-2026-98232(HN 21:26 UTC):** 원문 "A malicious USB device can make the Linux kernel run a command of its choice as root." 원문 "Fixed in 6.6.158, 6.12.112, 6.18.54, 7.2.8 and 7.3". 처음 보고한 것은 AI 코드 리뷰다(원문 "Sashiko AI Review first reported the bug"). [usb2shell](https://usb2shell.com/)
- **(직전 판들 정정) Microsoft Agent Framework 저장소는 이미 공개 상태다:** The Register(14:45 UTC)는 "아직 오프라인"이라고 썼다. 하지만 고정 이슈 #10462(11-27 13:52 UTC) 원문은 "This repository was temporarily made private and has since been made public again."이다. 11-27 판은 저장소를 404로 적었다. 악성 판은 PyPI `agent-framework` 1.26.1·1.26.2이고, 받았다면 MS 안내 원문 "Treat the machine, container, or CI job as compromised."를 따른다. [이슈 #10462](https://github.com/microsoft/agent-framework/issues/10462) · [MS 블로그](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/)
- **easyDNS 침해 갱신(14:54 UTC):** 원문 "the breach went beyond the AWS keys". [easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)
- **Belfort Bel-0, 완전동형암호로 Llama 3.1 8B 추론(Wired 08:00 UTC):** 원문 "Bel-0 runs Llama 3.1 8B at two tokens per second, more than 20 times faster than the best academic prototypes." 장비는 B200 8장이다. 회사 주장이다. [Belfort](https://belfortlabs.com/blog/bel-0) · [HN](https://news.ycombinator.com/item?id=50703263)
- **weights-as-code(HN 13:00 UTC·457점):** 원문 "The compiler was designed by Gemini 4 Neon." 실체는 LLM이 짠 n-gram 통계 컴파일러가 초기 가중치를 채우는 것이다. HN에서는 제목이 과장이라는 비판이 나왔다. [사이트](https://weights-as-code.pages.dev/)
- **Lemire(12:24 UTC):** 원문 "'writing an article', even a serious looking one, is no longer difficult, and thus is no longer a signal of high ability." [블로그](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/)
- **런타임 보안 릴리스:** Node.js, Chrome, Firefox, Python, PHP, Ruby, Rails, GitLab, OpenSSL 모두 창 안 0건이다. Ubuntu는 rsync(CVE 34건), Exim 회귀 수정, ca-certificates(emSign 루트 제거) USN을 냈다.
- **직전 판 후속 중 진전 없음:** DeepSeek Harness 세션 로그(창 안 커밋 0건, 공식 입장 없음), TrojanPony(재보도뿐), HF 악성 GGUF, NFS2ROOT(Ubuntu USN 없음), llama.cpp RPC CVE-2026-137567(저장소 권고 없음), GitHub 11-25 장애 RCA, FBI IC3.

### 참고: 창 경계 항목

- **(CertiK 11-25 · THN 11-30 17:53 UTC) Weight2Shell:** bf16 서브노멀 처리 차이 때문에 특정 하드웨어(Mac)에서만 켜지는 LLM 백도어다. 원문 "A matching file hash establishes only that the same weights were tested." 해시가 같아도 다른 하드웨어에서는 다르게 동작할 수 있다는 뜻이다. [CertiK](https://www.certik.com/blog/weight2shell-how-floating-point-differences-can-trigger-llm-backdoors)
- **(Irregular 11-26 · Help Net 11-30 14:03 UTC) 감시를 피드백으로 쓰는 에이전트:** 경고를 보여 주는 방식에서 원문 "107 of 120 runs bypassed the tripwire". 원문 "For an agent that can read logs, freely operate in the environment, and reason about it, a control is a source of information." 에이전트에게 보이는 경고는 우회 힌트가 된다. [Irregular](https://www.irregular.com/research/monitoring-as-feedback)
- **(Baldur 11-28 · HN 11-30 17:30 UTC) ARTEX가 자기 자신을 공격하게 만든 RCE:** 원문 "We can also forge login tokens using the jwt signing key." [Baldur](https://baldur.dk/blog/artex-go-hack-yourself/)
- **(11-26 · THN 11-30 12:04 UTC) ThreatBook이 공격에 쓰인 CyberStrikeAI 오픈소스판을 내렸다.** 원 저장소는 404지만 복제본은 남아 있다.
- **(창 직전·후 재보도) RubyGems.org 레지스트리 RCE·Erlang/OTP TLS 서버 사칭·RabbitMQ OAuth2:** 권고는 11-24~27이다. RubyGems는 호스팅 서비스 쪽 수정이라 gem 사용자가 할 일은 없다. Erlang/OTP는 기본 클라이언트 설정이 영향을 받으니 OTP 수정판으로 올린다.

## 써볼 만한 도구

연휴 뒤 첫 평일이라 릴리스가 몰렸다. 추적 저장소 142곳 중 33곳이 창 안에 릴리스 82개를 냈다. 현재 판은 이렇다.
- Claude Code: npm `latest`·`next` 2.1.333, `stable` 2.1.330
- Codex CLI: `latest` 0.172.0, `alpha` 0.174.0-alpha.9(변화 없음)
- Gemini CLI 0.71.1, Copilot CLI 1.0.117(변화 없음)

API 은퇴에 맞춘 SDK 정리는 모델 4번과 함께 보면 된다.

### 1. Cursor가 Grok Build로 바뀌었다. 기존 앱은 그대로 쓰지만, 12-07부터 Slack·GitHub 멘션을 `@Build`로 바꿔야 한다 (공식, 11-30 · HN 18:34 UTC · The Decoder 20:00 UTC)

- **무엇이 바뀌나(발표문 원문):**
  - "Cursor becomes the Grok Build desktop app, with improved performance and new features to help teams collaborate."
  - "The Grok Build TUI becomes its companion terminal product, now with Cursor’s agent harness and third-party models built in."
  - "The core app experience is unchanged: the IDE, your agent sessions, and third-party models all work as they did before."
  - 새 Agents Window는 원문 "The Agents Window is also no longer built on top of the IDE’s VS Code internals."
- **연동:** 원문 "switch to @Build starting December 7. Command-line and API automations calling agent will keep working as written." Slack·GitHub·Linear·Jira에서 @Cursor로 부르던 워크플로가 대상이다.
- **요금:** 발표문에는 요금 이야기가 없다. `cursor.com/pricing`은 `grok.com/pricing`으로 넘어간다. 가격표에는 원문 "Third-party models in Grok Build are billed separately"가 있다. Claude·Gemini 같은 외부 모델을 많이 쓰던 팀은 청구 방식을 먼저 확인한다.
- **다른 에이전트에서 옮겨 오기:** 원문 "Run /import-claude to bring over your Claude Code settings in one step, including permissions, environment variables, MCP servers, and hooks." 원문 "Run /resume-claude or /resume-codex to pick up your previous Claude Code or Codex sessions in Grok Build."
- **함정:** `/import-claude`는 환경 변수까지 다른 회사 도구로 옮긴다. 설정의 `env`에 API 키가 있으면 옮기기 전에 지운다. Claude Code·Codex 세션 기록에 든 코드와 비밀값도 함께 넘어간다.
- **왜 중요한가:** 8월에 Cursor를 인수한 SpaceXSI가 브랜드를 없앴다. 앱은 그대로라고 하지만, 요금표와 데이터 정책은 이제 xAI 쪽 문서를 기준으로 본다.

[발표](https://grok.com/news/cursor-is-now-grok-build) · [제품](https://grok.com/product/build) · [가격](https://grok.com/pricing) · [The Decoder](https://the-decoder.com/spacexsi-absorbs-cursor-into-grok-build-retiring-the-brand-it-bought-for-60-billion-in-august/) · [HN](https://news.ycombinator.com/item?id=50703885)

### 2. Claude Code 2.1.333: `/code-review`가 REVIEW.md를 따르고, 리눅스 메모리 폭증을 고쳤다. 대신 CLI 인자와 SDK 세션 쪽에 깨지는 변경이 여럿 있다 (공식, npm 19:04 UTC · 릴리스 22:30 UTC)

- **좋아진 점(릴리스 원문):**
  - "Added REVIEW.md support to `/code-review`". 저장소 기본 브랜치의 루트 REVIEW.md를 로컬 리뷰 기준으로 쓴다.
  - "Fixed memory growing by gigabytes and CPU staying at 100% on Linux while a build or other command creates and removes many files in the repository".
- **깨지는 변경(릴리스 원문):**
  - "Changed `--allowedTools` and `--tools` to stop the launch on some lists given as several values; put the list in one value, such as `--allowedTools "Read,Edit,Write"`". 스크립트와 CI가 바로 멈출 수 있다.
  - "Changed SDK sessions to end background commands, monitors and wakeups once the host is gone and no subagent runs; `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` opts out".
  - "Changed compaction so that uploaded files, downloads and saved tool results are no longer re-attached afterwards". 긴 세션에서 압축 뒤 첨부 파일을 다시 넣어야 할 수 있다.
  - VS Code 링크는 원문 "refuse prompts over 5,000 characters".
  - `asyncRewake` 훅은 원문 "wakes now stop after 8 in a row"다.
- **Agent SDK TS 0.3.333:** 원문 "Changed the `mcpServersDelivery` default to `'initialize'`". 2.1.326보다 오래된 Claude Code를 직접 띄우는 앱은 판을 올리거나 `'argv'`로 되돌린다.
- **설치:** `npm i -g @anthropic-ai/claude-code@2.1.333`. 보수적으로 가려면 `@stable`(2.1.330)을 쓴다. 관리형 마켓플레이스 자동 갱신 기본값(11-30 이후 예고)은 이번 판 본문에 없어 반영 여부를 확인하지 못했다.

[릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) · [Agent SDK TS](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.333)

### 3. (직전 판 1번 후속) Antigravity CLI: Google이 커스텀 에이전트 쿼터 배수를 되돌렸다. 업데이트는 필요 없다 (공식 저장소 직원 답, 06:00 UTC)

- **Google 쪽 답(COLLABORATOR):** 원문 "we initially made this change to combat abuse". 원문 "We have reverted this change, no update required on your end. We will look into additional ways to curtail abuse".
- **남은 문제:** 이슈 #1886은 열려 있다. 제목은 백그라운드 안전 검사가 429를 받으면 모든 도구 호출을 더 큰 모델이 다시 검토해 쿼터를 약 2.6배로 쓴다는 주장이다. Google 답은 없고 재현하지 않았다.
- **직전 판 이후:** 직전 판 시점에 Google은 "의도된 동작"이라고 했다. 창 안에 그 변경을 철회했다. 직전 판이 옮긴 "`--agent` 대신 rules·skills" 우회는 이제 필요 없다.

[Google 답변](https://github.com/google-antigravity/antigravity-cli/issues/1890#issuecomment-7270213103) · [이슈 #1886](https://github.com/google-antigravity/antigravity-cli/issues/1886)

### 4. (Claude-BugHunter를 쓰면 main으로) 테스트하던 사이트가 운영자 PC에서 명령을 실행할 수 있었다. 권고 4건이 나왔고 수정은 main 커밋에만 있다 (공식 저장소 권고, 11-29 23:49 UTC)

- **무엇인가:** Claude Code로 버그 바운티를 돌리는 스킬 묶음이다. 창 안 GitHub 트렌딩 일간 1위였다(조회 시점 하루 +1,514★, 도구 에이전트 조회).
- **high(GHSA-pmmw-qpcm-xcgj) 원문:** "A site under test can therefore put a command in a form address, and it runs on the operator's machine when the probe is run." 이 에이전트는 `--permission-mode bypassPermissions`로 돈다.
- **나머지:** medium 2건은 OSINT 대시보드가 DNS 리바인딩으로 비밀값을 넘겨줄 수 있던 문제다. low 1건은 격리된 PyPI 패키지 설치 지시다.
- **함정:** 영향 범위는 2.1.0 이하이고 수정판 표기가 없다. 마지막 릴리스는 v2.1(06-05)이다. `--hunt`를 쓴다면 main을 받는다. 남의 사이트를 자동으로 공격하는 도구를 권한 우회 모드로 돌리면, 상대가 그 도구를 거꾸로 공격할 수 있다.

[권고](https://github.com/elementalsouls/Claude-BugHunter/security/advisories/GHSA-pmmw-qpcm-xcgj)

### 5. API 은퇴 당일 SDK 정리: Anthropic SDK는 Sonnet 4.5 이름을 지웠고, OpenAI SDK는 Evals 호출에 경고를 낸다 (공식, 19:30·21:21 UTC)

- **Anthropic SDK(Python 2.15.0, TS 1.15.0, Go 2.16.0):** 원문 "**api:** remove retired Claude Sonnet 4.5 models". 모델 타입과 사용 중단 경고 표에서 함께 빠졌다. 이제 SDK 경고 없이 API 오류만 난다. Python 판에는 원문 "stop processes sharing one login from refreshing each other's tokens in a loop" 수정도 있다.
- **OpenAI SDK(Python 3.61.0, Node 7.66.0):** 원문 "deprecate Evals and saved prompt references". 커밋 메시지 원문 "Filters that turn warnings into errors can stop the request."
- **함정:** pytest의 `filterwarnings = error`를 쓰는 CI는 Evals 호출에서 실패한다. Evals를 쓰던 코드는 다른 평가 도구로 옮긴다.

[Anthropic Python](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.15.0) · [OpenAI Python](https://github.com/openai/openai-python/releases/tag/v3.61.0) · [OpenAI 커밋](https://github.com/openai/openai-python/commit/d46cf5be1ca1e71d5bfb1c4828dec9ff93c45dd5)

### 6. AWS re:Invent 사전 발표 중 에이전트 개발자에게 쓸 만한 것 (공식, AWS What's New)

- **CloudFormation·CDK 사전 통제 88개(06:00 UTC):** 원문 "The controls help your developers and AI agents that deploy with CloudFormation and AWS CDK prevent common deployment mistakes". 데이터 보호 통제는 원문 "enabled by default in Warn mode in every account." 에이전트에게 배포를 맡긴다면 Fail 모드를 검토한다.
- **AWS Quick + Kiro(00:58 UTC):** 원문 "Each $20-per-month Kiro seat adds 500 monthly credits to a pool shared within your AWS account and Region." 리전은 us-east-1·eu-central-1이다.
- **(깨지는 변경) AWS Serverless MCP Server 0.2.4(PyPI 21:26 UTC):** `sam_build`·`sam_init`·`sam_local_invoke`에 `--allow-write`가 필요해졌다. PR 원문 "Users who had been using these tools without the flag must start adding the flag in order to continue using them." 읽기 전용 모드에서도 빌드 디렉터리 삭제가 가능했던 구멍을 막은 것이다.

[사전 통제](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/) · [Quick + Kiro](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-kiro-integration-shared-license/) · [PR #5131](https://github.com/awslabs/mcp/pull/5131)

### 7. MCP Go SDK 1.9.0: HTTP 클라이언트가 교차 출처 리디렉트를 따라가지 않는다 (공식, 13:31 UTC)

- **릴리스 원문:** "HTTP clients no longer follow cross-origin or method-changing redirects unless the `http.Client` sets its own `CheckRedirect`".
- **플래그:** 원문 "Eight new `MCPGODEBUG` flags let you revert individual behavior changes, and seven flags from `v1.7.0` are removed as scheduled".
- **함정:** 교차 출처 리디렉트에 기대던 OAuth 흐름은 깨진다. v1.7.0 플래그에 기대던 코드도 고쳐야 한다. 지원 프로토콜 최신 판은 그대로 `2026-07-28`이다.

[릴리스](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.9.0)

### 짧게

- **JetBrains 구독료 2027-02-01 인상(블로그 08:53 UTC):** 원문 "The price increase varies by currency." 비율은 없다. 값을 묶으려면 원문 "If you choose to buy or renew an affected subscription before February 1, 2027, the current price will apply. Individual and commercial subscriptions can be renewed for up to three years." 미리 갱신하면 남은 기간은 차감된다. 직전 판들의 BF 할인(12-02까지)과 함께 따진다. [JetBrains](https://blog.jetbrains.com/blog/2026/11/30/jetbrains-subscription-prices-will-increase-on-february-1-2027/)
- **Symphony(Show HN 13:12 UTC·40점):** 티켓처럼 관리하는 샌드박스 코딩 에이전트다(`uvx symphony-agent`, AGPL-3.0). 함정은 문서 원문 "Symphony runs without the sandbox when it cannot find `bwrap` on its own `PATH`."다. macOS에서는 늘 샌드박스 없이 돈다. 원문 "Treat it as protection against an agent that blunders, not against one that is trying to get out." [사이트](https://symphony.stavros.io) · [동작 문서](https://github.com/skorokithakis/symphony/blob/master/docs/how-it-works.md)
- **GitHub Copilot:** 변경 로그 11-30 항목 "Claude Opus 4.8 (fast) deprecated on November 30, 2026"(21:12 UTC)대로 Copilot 전반에서 빠졌다. [GitHub 변경 로그](https://github.blog/changelog/)
- **Heretic:** 저장소는 보관 상태 그대로다. 창 안에 새 포크가 500개 넘게 생겼지만 공식 후속은 없다. 원저자는 고별 이슈에서 후속을 지정하지 않았다고 밝혔다. "후속판"을 사칭하는 포크·패키지를 조심한다. HN에는 개발자 신변에 관한 보도가 올랐지만, 기사들이 Heretic을 언급하지 않고 공식 확인도 없어 다루지 않는다.
- **패치 수준:** LocalAI 5.1.1, n8n 2.49.9, browser-use 1.0.10(pillow 보안 판), OpenClaw 2026.12.1-beta.3(정식은 2026.11.12), letta-code 0.34.77(CVE-2026-138207은 여전히 미수정).
- **직전 판 후속 중 진전 없음:** Convex 플러그인(`6ca54f6e` 고정), Codex CLI 샌드박스 수정(새 알파 없음), DeepSeek Harness(창 안 커밋 0건), OpenHands SDK CVE 수정판, LiteLLM 새 LTS, Pi PR #12614(draft, 이름만 `google-ai-ultra`로 바뀜), `anthropics/skills`·`openai/plugins`(창 안 커밋 0건). 사이버먼데이 개발자 도구 할인은 1차 출처로 새로 확인된 것이 없다.

## 주목할 점

- **AI 랩의 보안 결과를 알리는 절차가 생겼다.** 이번 건은 랩이 결과를 먼저 외부 암호학자와 정부에 넘기고, 독립 단체가 평가를 붙이고, 논문과 형식 증명을 함께 공개하는 순서였다. 소문은 2주 동안 시장을 흔들었지만, 1차 자료가 나오자 판정은 몇 시간 만에 정리됐다. 다음에 볼 것은 Lean 정리와 논문 내용이 일치하는지에 대한 사람의 검증, 그리고 CIRG 각주에 나온 "OpenAI ETH 반증을 이용한 고전 공격"의 원 논문이다. 리눅스 커널도 같은 날 "AI로 찾은 버그는 공개로 다룬다"를 문서에 넣었다.
- **랩들이 스스로 속도를 늦추겠다고 말하기 시작했다.** Anthropic은 날짜와 숫자를, OpenAI는 원칙을 냈다. 둘 다 법으로 다른 랩까지 묶자고 했다. 사용자 입장에서는 Anthropic의 다음 대형 모델 일정이 1월 이후로 밀렸고, 이미 끝난 모델의 출시도 오용 분류기 개선을 기다린다는 점이 당장의 변화다.
- **다가오는 일정:**
  - 이번 주:
    - 12-01: **Gemini 4 Carbon·Argon 정가 적용**, Google 계정 SMS 인증 확대 시작, **OpenSSL 4.1.1·4.0.4·3.5.10**, OpenAI 이미지 모델 3종 종료, Character.AI 데이터 경매, **NVIDIA Huang 하원 비공개 질의**, Puppet Enterprise KEV 기한
    - 12-02: NVIDIA 법무책임자 Teter 비공개 질의, LiteLLM KEV 기한(CVE-2026-40217), JetBrains BF 할인 종료
    - 12-03: **Huang 상원 은행위 공개 청문회**, **Rejetto HFS KEV 기한**, Upstage Solar Mini 4.5 정식 출시
    - 12-04: **Anthropic의 METR 무삭제본 제출 기한**
    - 날짜 미정: AWS re:Invent 기조연설(화요일부터), CIRG 추가 평가
  - 12월: Tower 할인 종료(12-06), **Cursor 멘션 `@Build` 전환(12-07)**, Kimi for Science 신청 마감(12-08), Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), SWE-2.1 무료 종료(12-08), **Claude Projects Team 조직 기본 켜짐(12-09)**, EU·EFTA·영국 Copilot Claude 기본 켜짐(12-09), Val Town 읽기 전용(12-10), **OpenAI `gpt-5`·`o3` 계열 종료(12-11)**, TYPO3 KEV 기한(12-14), GitHub Copilot 모델 6종 은퇴(12-14), GPT-5.6 Sol·Terra 은퇴(12-23), Inception Mercury 종료(12-28), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: **Anthropic 차세대 모델 사전학습 재검토(2027-01)**, Zapier MCP 무료 종료(01-05), BIS 원격 접근 규칙 의견 마감(01-19), Claude Opus 4.5 은퇴(01-22), JetBrains 구독료 인상(02-01), Google Workspace 에이전트 쿼터 제한(02-01), 다음 MCP 명세(03-30), Apple–OpenAI 소송 재판(2027-07-19).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Reuters는 CAPTCHA에 막혀 SRN News 전재본으로 읽었다. WSJ·Bloomberg·Barron's·FT는 페이월이라 제목만 확인했다. Wired와 NBC는 첫 부분만 읽었다.
  - Guardian, OpenAI 글, SentinelLabs, Aaronson 블로그는 r.jina.ai 변환본으로 읽었다. 논문 PDF도 변환본으로 읽어 수식의 위첨자가 깨졌다. 그래서 논문 수치는 인용하지 않고 CIRG 성명의 수치를 옮겼다.
  - Reddit 원 글("Claude sabotages")은 차단됐다. KT 보도자료(JS 렌더링)와 Cloudflare Radar PQ 대시보드(확인 페이지)도 읽지 못했다.
  - CIRG 회원들의 X 반응은 타임라인 검색이 안 돼 찾지 못했다.
- **시각이 날짜만 있거나 추정인 원문:** Dario 에세이("November 2026", HN·Wayback으로 보완), CIRG 성명(`Last-Modified`와 Wayback으로 추정), Grok Build 발표, Apple·Mistral·NVIDIA 보도자료, claude.com 글, Claude·OpenAI 문서 변경, Vercel·AWS What's New, usb2shell. Reuters 원 게시 시각은 전재본·HN으로 추정했다.
- **확인하지 못한 것:**
  - Anthropic이 일반 출시를 보류한 모델이 무엇이고 언제까지인지.
  - Lean 형식화가 논문 내용과 일치하는지(사람 검증 전), CIRG 각주의 고전 공격 원 논문.
  - OpenAI `/v1/prompts`·Evals API가 실제로 막힌 시각, Claude Code 관리형 마켓플레이스 자동 갱신 기본값 반영 여부.
  - KT '믿:음 K 3.0 Pro' 수치, React2Keys 피해 규모(회사 집계).
  - 재현하지 않은 것: 모든 벤치마크·성능·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. GHSA·KEV 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 약 70개의 제목을 모두 봤다. 그 아래는 키워드로 걸렀다.
  - 전역 GHSA unreviewed 1,733건은 커널을 빼고 AI 키워드와 critical 위주로 걸렀다.
  - 도구 릴리스는 142개 저장소를 저장소당 최근 15개씩 봤다. AWS 블로그 RSS가 11-24 이후 갱신되지 않아 re:Invent 블로그 글을 놓쳤을 수 있다.
  - AI Studio·Gemini 앱 변경 로그, Meta 뉴스룸, Microsoft 블로그는 확인하지 못했다.
