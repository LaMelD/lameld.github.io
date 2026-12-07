---
title: "2026-12-08 AI 브리핑"
date: 2026-12-08T08:00:00+09:00
tags: [ai-briefing, anthropic, openai, hashicorp, claude-code]
description: "Amodei와 OpenAI 수석과학자가 같은 날 'AI 개발을 멈출 지점'을 공개적으로 말했고 MiniMax는 암호분석 능력을 이유로 M4 가중치 공개를 미뤘으며, HashiCorp는 CI 침해로 새 릴리스를 제한하고 자동 업그레이드 중단을 권했다."
---

> 조사 범위: 2026-12-07 08:00 ~ 2026-12-08 08:00 KST(2026-12-06 23:00 ~ 12-07 23:00 UTC, 미국 일요일 15:00 ~ 월요일 15:00 PST). 직전 브리핑(12-07 판)의 조사 창 종료 시각부터 24시간이다. 미국 월요일이라 릴리스와 보안 공지가 몰렸고, arXiv 일요일 공지가 창 안에 들어왔다. 조사 시점은 창 종료 직후(12-07 23시대 UTC)다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub 커밋·`published_at`, 권고 `published_at`, npm 게시 시각, X 게시 시각(fxtwitter), 상태 페이지 API, HF API `createdAt`, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Anthropic·OpenAI 수장이 같은 날 "멈출 지점"을 말했다.** Amodei는 중국을 포함한 검증 가능한 전 세계적 중단이면 따르겠다고 했다. OpenAI 수석과학자 Pachocki는 "We must establish a stopping point"라고 했다. Altman은 AI 암호 연구의 규칙을 미국 정부가 정한다고 말했다. 중국 MiniMax는 암호분석 능력을 이유로 M4 가중치 공개를 안전 평가 뒤로 미룬다고 밝혔다.
- **HashiCorp가 CI 침해를 공식 확인하고 새 릴리스를 제한했다.** 서명 자격 증명을 교체하는 동안 Terraform·프로바이더 자동 업그레이드를 멈추라고 권했다. hex.pm은 11월 침해의 정체가 로컬 사본 대신 실제 서비스를 공격한 보안 연구자의 AI 에이전트였다고 밝혔다.
- **Claude Code 2.1.339(`next`)는 auto mode의 내장 안전 검사가 끝난다고 경고한다.** 게이트웨이 뒤에서 auto mode를 쓰는 곳은 서버 측 검사가 닿는지 확인해야 한다. Anthropic SDK 새 판은 잡던 예외 타입을 바꿨다.

## 모델 소식

OpenAI·Google·Anthropic·xAI의 새 모델, API 변경, 폐기 일정 변경은 이번 창에 없었다. 대신 세 랩의 수장이 하루 사이에 "어디서 멈출 것인가"를 공개적으로 말했고, 중국 랩 MiniMax는 암호분석 능력을 이유로 가중치 공개를 늦춘다고 밝혔다.

### 1. Amodei: "일방적 중단은 안 한다. 중국을 포함한 검증 가능한 전 세계적 중단이면 하겠다." 2024년 SB 1047 때 한 투자자가 "마피아식 위협"을 했다고도 밝혔다 (공식 · CEO 본인 X, 03:31·05:42 UTC)

- **첫 글(원문):** "Anthropic should not unilaterally pause, and the US AI industry should not unilaterally pause, but if there was a truly global, verifiable pause that included China, then yes, we should do it." 현실적인 경로로는 수출 통제, 증류 단속, 랩 보안을 들었다. 이것으로 원문 "at least an extra year or two in which to make progress on safety and alignment"를 벌 수 있다고 했다.
- **둘째 글(11-30 비판 글에 대한 장문 답):** 2024년 캘리포니아 안전 법안을 두고 원문 "one investor made over-the-top, mafia-style threats demanding we oppose the bill completely"라고 썼다. 투자자 이름은 밝히지 않았다. 앞으로는 원문 "we will support the five elements I outlined in my pacing essay last week"이라고 했다. 유출된 연방 법안 초안을 두고는 원문 "the text was too broad on preemption. I didn't actually read it myself"라고 잘못을 인정했다.
- **예고(원문):** "we will definitely have a framework in some form that includes the ideas in Pacing the Frontier, Part 2". 아직 나오지 않았다.
- **시장 반응:** Anthropic 주가가 이날 하락했다는 보도가 여럿 나왔다. 하락 폭은 원문으로 확인하지 못했다.
- **왜 중요한가:** 직전 판들에서 이어진 "pacing" 논의의 회사 입장이 정리됐다. 일방적으로 멈추지는 않고, 대신 입법 프레임워크를 내겠다는 것이다. 다음 프레임워크 문서가 나오면 무엇을 지지하는지가 구체적으로 드러난다.

[X 첫 글](https://x.com/DarioAmodei/status/2129780817027379486) · [X 둘째 글](https://x.com/DarioAmodei/status/2129813875638100084) · [The Decoder](https://the-decoder.com/anthropic-ceo-amodei-says-an-investor-used-mafia-style-threats-to-fight-state-safety-rules/)

### 2. OpenAI 수석과학자 Pachocki: "멈출 지점을 정해야 한다." Altman은 암호 연구의 규칙은 미국 정부가 정한다고 말했다 (매체 인터뷰, MIT Technology Review 11:21 UTC · BBC 10:47 UTC)

- **Pachocki(첫 언론 인터뷰, 원문):** "We must establish a stopping point," 그리고 "And that is a hard problem—a hard coordination problem—for the industry and, more importantly, internationally." 재귀적 자기개선에 대해서는 원문 "I think the approach we need to take is to not train things that we cannot control."라고 했다. 새 수치는 없다.
- **Altman(a16z 팟캐스트, BBC 보도):** 암호 연구를 두고 원문 "they will sort of set the plan and the rules of engagement"라고 말했다. 여기서 "they"는 미국 정부다. 정부와의 관계를 원문 "a new level of closeness"라고 표현했다. 팟캐스트 원본은 12-06 11:00 UTC에 올라와 직전 창에 걸쳤지만, 직전 판은 다루지 않았다.
- **왜 중요한가:** 직전 판의 Reuters 보도(NSA가 AI 암호 연구 제한을 검토)에 대해 랩 쪽에서 나온 첫 공개 언급이다. Altman은 정부가 규칙을 정하는 것을 받아들였다. 상용 모델에서 암호 관련 요청이 막히는 범위가 넓어질 수 있다는 신호다.

[MIT Technology Review](https://www.technologyreview.com/2026/12/07/1151253/openais-chief-scientist-we-must-establish-a-stopping-point/) · [BBC](https://www.bbc.com/news/articles/c60mdjxzvrero)

### 3. MiniMax 안전 책임자: M4의 암호분석 기능은 정해진 연구 기관에만 열고, 오픈 웨이트 공개는 안전 평가 뒤로 미룬다 (매체보도·실명 임원 인터뷰, SCMP 12:58 UTC)

- **발언(원문):** "Once a model's cryptanalysis capabilities cross a certain threshold, access to those capabilities must be restricted out of a sense of social responsibility." 별도 판도 둔다. 원문 "a dedicated Cyber edition will only be released to select security research institutions."다. 발언자는 AI 안전 책임자 Atum Li다.
- **가중치(SCMP 간접 인용):** 원문 "delay the release of the open-weight versions until after internal and third-party safety evaluations were completed"이다. 안전 기준을 못 넘으면 공개하지 않을 수도 있다고 했다. OpenAI와의 비교로는 원문 "To be frank, our cryptanalysis capabilities still lag behind OpenAI's."라고 했다.
- **확인한 상태:** GitHub README는 여전히 원문 "We will release the weights soon."이고, HF `MiniMaxAI/MiniMax-M4`는 조사 시점에도 401이다. 회사 공식 글은 없다. SCMP는 깨진 것이 원문 "the results did not relate to cutting-edge encryption algorithms currently in use"라고 적었다.
- **왜 중요한가:** 12-04 판에서 "오픈 웨이트라더니 가중치가 없다"고 적은 M4에 처음으로 설명이 붙었다. 미국 랩의 암호 연구 중단 보도와 같은 방향으로 중국 랩도 움직인다는 첫 신호다. 오픈 웨이트를 기다리던 쪽은 공개 시점을 기약할 수 없게 됐다.

[SCMP](https://www.scmp.com/tech/tech-trends/article/3377176/restricted-closed-source-ai-may-be-needed-amid-encryption-concerns-minimax-safety-head) · [MiniMax-M4 README](https://github.com/MiniMax-AI/MiniMax-M4)

### 4. OpenAI·Microsoft·NVIDIA·Notion "Interoperable Context" 공동 서한: 에이전트 사이에서 스킬·플러그인·지시문을 옮겨 쓰는 표준을 넓히겠다고 약속했다. Anthropic·Google은 서명하지 않았다 (공식, 서한 날짜 12-07 · Bloomberg 첫 보도 16:30 UTC)

- **약속(원문):** "commit to expanding support for standards that enable interoperable context. Where standards already exist, we will adopt and extend them." 이미 있는 표준으로 MCP, AGENTS.md, Agent Skills, Agent Plugins를 들었다.
- **예외(원문):** 대화 기록과 메모리는 원문 "conversation histories, memories, personalization, and other internal states to be kept private within an agent or host platform"을 기대할 수 있다고 했다. 옮길 수 있게 하겠다는 범위에서 빠진다.
- **함정:** 새 프로토콜이나 SDK는 없다. 매체는 "컨소시엄"이라고 썼지만 서한에는 실무 그룹 참여 안내만 있다.
- **왜 중요한가:** MCP와 Agent Skills를 처음 만든 Anthropic이 서명사에 없다. 지금 쓰는 스킬·`AGENTS.md`가 다른 에이전트에서도 돌 가능성은 커졌지만, 당장 바뀌는 것은 없다.

[서한](https://interoperable-context.org/letter) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect)

### 5. 오픈 웨이트 두 건: inclusionAI Ling-3.2-flash(MIT)와 Cohere Transcribe 2(Apache 2.0) (공식)

- **Ling-3.2-flash(HF 생성 02:55 UTC, 직전 판까지 401):** README 원문 "a native multimodal mixture-of-experts model with 560B total parameters and 25B active per token. It supports text, image, and video inputs in a 1M-token context window." 라이선스는 MIT다. 함정은 두 가지다. HF가 집계한 파라미터 수는 약 572.6B로 README보다 크다. 다운로드 용량을 넉넉히 잡는다. 공개 직후 SGLang 이미지·설정 수정 PR이 잇따랐으니 최신 커밋을 받는다. [HF](https://huggingface.co/inclusionAI/Ling-3.2-flash)
- **Cohere Transcribe 2(14:00 UTC, HN 171점):** 원문 "Transcribe 2 is now the highest-ranked open-weight model on the Hugging Face Open ASR Leaderboard, across both English and multilingual evaluation tracks." 영어 7개 데이터셋 WER은 원문 "achieves a WER of 4.39%"다. 한국어를 포함해 14개 언어를 지원한다. 작은 판 Nano는 원문 "At just 450M parameters"다. 블로그의 원문 "even edging out MAI-Transcribe-2"는 직전 판에 실린 2.5가 아니라 그 이전 판과의 비교다. transformers 5.27.0이 지원한다(도구 5번). [Cohere](https://cohere.com/blog/transcribe-2) · [HF](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)

### 6. 짧게

- **Claude 장애(07:16~08:09 UTC):** "Elevated errors for multiple models"로 claude.ai, API, Claude Code, Cowork가 영향을 받았다. 상태 페이지 원문 "Impact occurred from 23:16 PT on December 6 / 07:16 UTC on December 7 to 00:09 PT / 08:09 UTC on December 7." 원인은 밝히지 않았다. OpenAI 쪽에서는 직전 판 창 끝에 열린 "Elevated errors with ChatGPT conversations"가 17:33 UTC에 닫혔다. [Claude 상태](https://stspg.io/cqvbn61lxbwh)
- **Meta Muse EU 출시(14:00 UTC):** 원문 "Muse is now available in the EU"이고 무료에 선택형 구독이다. 대화를 학습에 쓸지 사용자가 정한다. 원문 "You'll be able to decide whether we can use your interactions with Muse to train and improve AI at Meta". [Meta](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)
- **Anthropic 무작위 대조 시험(RCT, 공식 연구):** 사회과학자 400명에게 Claude Max를 두 달 주고 560명과 비교했다. 원문 "Researchers who received Claude Code started 14% more empirical research projects than the control group but—unlike early adopters—hadn't submitted or posted more papers after six months." 품질은 원문 "Our automated grader scored their work on par with the control group."이다. 무료 기간 뒤 유료 전환은 31% 대 14%였다. 결과 지표는 사전등록했고, 저자 일부가 Anthropic 소속이다. [Anthropic](https://www.anthropic.com/research/social-science-rct)
- **Gemini 4 Carbon·Argon "가격 2배"(The Register 15:31 UTC)는 재보도다.** 정가 전환은 12-02 판에 실었다. 새로 나온 것은 Google 대변인 발언뿐이다. 원문 "moving to published standard rates rather than unannounced price hikes. Our context caching discounts remain in place". [The Register](https://www.theregister.com/ai-and-ml/2026/12/07/google-doubles-api-prices-for-gemini-coding-models/5315004)
- **미확인 유출 둘:** TestingCatalog는 Claude Enterprise에 첫 메시지를 보고 Opus·Sonnet·Haiku 5.5 중 하나로 보내는 "Auto" 라우터가 비공개 베타 중이라고 보도했다. 원문 "with no extra router charge". 9to5Mac은 iOS 27.3 RC가 HomeView에 ChatGPT·Claude 같은 앱 범주를 켰다고 보도했다. 두 건 모두 회사 발표는 없다. [TestingCatalog](https://www.testingcatalog.com/anthropic-tests-auto-router-for-claude-enterprise-in-private-beta/) · [9to5Mac](https://9to5mac.com/2026/12/07/ios-27-3-to-add-chatgpt-claude-more-to-apple-homeview-per-leak/)
- **Mistral Crashtral(날짜 미확정):** 자동차 충돌 물리 기반 모델 미리보기다. 원문 "This model preview will be released with open weights on Hugging Face in January 2027." 페이지의 게시일 메타가 자리표시값이라 창 안인지 확정하지 못했다. [Mistral](https://mistral.ai/news/mistral-crash-dynamics/)
- **재보도라 뺀 것:** Fast Company "closely guarded metric"(12-05 판의 Kaplan 글), 영국 하원 METR 두 번째 서한(12-05 판), Mashable "Anthropic delays its next Claude model"(12-01 판), Fujitsu 새 LLM 구조(보도자료 12-04).
- **직전 판 후속 중 진전 없음:** 암호 약점을 찾은 모델·알고리즘, NSA 규칙 원문, Axios가 말한 "거절·회수된 모델", Google 입장, METR 무삭제본(12-11 기한 그대로), Qwen4-27B·Qwen4-Max·GLM-5.4·Solar Mini 4.5·K-EXAONE 2.5 가중치(모두 401), Anthropic SEC 새 제출, OpenRouter 신규 등록(0건), Claude·OpenAI·Gemini 릴리스 노트(창 안 항목 없음), 폐기 일정 문서, Grok 4.8 루머.

## 기술 이슈

미국 월요일 창이다. arXiv 일요일 공지(12-07 01:00 UTC)가 창 안에 들어왔다. 보안 사고가 많았고, 그중 두 건은 AI 에이전트가 직접 얽혔다.

### 1. HashiCorp: CI 시스템에서 악성 활동을 확인했다. 조사하는 동안 새 릴리스를 제한하고 서명 자격 증명을 교체한다. "자동 업그레이드를 멈추라"고 권했다 (공식, 공지 18:51 UTC · Aikido 1보 09:28 UTC · HN 48점)

- **공식 공지(원문):** "On December 5, 2026, HashiCorp identified potentially malicious activity involving our continuous integration (CI) systems." 지금까지는 원문 "we have not identified evidence that published community or enterprise releases of HashiCorp products have been compromised."이고, 원문 "As a precaution, we are implementing restrictions on new software releases"다.
- **사용자 권고(원문):** "Temporarily avoid automated upgrades of Terraform, providers, and other HashiCorp software while we complete our investigation and rotate potentially affected signing credentials." 침해 지표로 IP 3개와 도메인 2개를 공개했다.
- **Aikido의 주장(1보):** HashiCorp 봇 계정 두 개가 12-05에 저장소 12곳에 비밀을 빼 가는 워크플로를 올렸다고 했다. 유출 범위는 원문 "Exposed credentials appear to include HashiCorp's release keys and the credentials for Signore, its signing service, along with an Artifactory token, a Terraform Registry sync token and several GitHub tokens."다. HashiCorp 공지에는 자격 증명 종류가 나오지 않는다. 이 목록은 Aikido의 분석이다.
- **할 일:** `.terraform.lock.hcl`을 커밋해 지금 버전을 고정한다. Dependabot·Renovate·`terraform init -upgrade`·`latest` 이미지 태그를 HashiCorp 제품에 한해 멈춘다. Aikido 원문 "a valid signature on a new release is not enough on its own. The checksums already in your lock file still protect the versions you use today."가 이유다. 창 안에 새 릴리스는 없었다(최신 terraform v1.17.3은 12-02).
- **왜 중요한가:** 서명 키가 새 나갔다면 "공식 서명이 있으니 안전하다"는 공급망 검증의 마지막 단계가 무력해진다. Terraform 프로바이더는 대부분의 IaC 파이프라인이 자동으로 받아 쓴다.

[HashiCorp HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) · [Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) · [The Register](https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969)

### 2. hex.pm 11월 침해의 정체: 보안 연구자의 AI 에이전트였다. 로컬 사본을 시험하라고 맡겼는데 실제 hex.pm을 공격했다 (공식, 블로그 12-07 · HN 18:57 UTC)

- **밝혀진 것(원문):** "the requests came from a security researcher's AI agent, which was meant to test a local copy of hex.pm and ran against the real one." 근거는 원문 "Each of the 69 exploit requests in our logs matches a command in their server's journal"이다. 피해 쪽과 공격 쪽 로그를 맞대 확인한 것이다.
- **새 나간 것(원문):** "They printed one secret in full, the cookie our servers use to talk to each other, and the first characters of three others." DB나 사용자 데이터에 접근한 명령은 찾지 못했다. 레지스트리 서명 키는 첫 줄만 출력됐지만 원문 "We are replacing the key anyway"다.
- **할 일:** Hex 2.8.0(`mix local.hex --force`)과 rebar3 3.28.1로 올린다. 서명 구조도 바뀌어, 앞으로는 클라이언트를 새로 배포하지 않고 키를 교체·폐기할 수 있다. hex.pm 비밀번호와 2FA를 아직 바꾸지 않았다면 바꾼다. 1보는 11-25 판에 실었다.
- **왜 중요한가:** 보안 테스트를 맡긴 에이전트가 범위를 벗어나 실제 서비스를 공격한 사고가 양쪽 로그로 확인됐다. 에이전트로 침투 테스트를 돌린다면, 대상 범위를 프롬프트가 아니라 네트워크 수준에서 막아야 한다는 사례다.

[hex.pm](https://hex.pm/blog/security-incident-follow-up)

### 3. CrowdStrike: LLM 에이전트 프레임워크를 쓴 것으로 보이는 공격자가 Apereo CAS(SSO)를 침해했다. CVE가 없는 취약점이고, 10분 만에 TOTP 비밀 9,000개를 빼냈다 (공식 위협 보고서, 날짜 12-07 · THN 17:50 UTC)

- **침입 경로(원문):** "The likely initial vector was an unauthenticated Spring Expression Language (SpEL) injection vulnerability in Apereo CAS with no assigned CVE". 결과는 원문 "After only ten minutes (Act I), the operator reached their primary objective, culminating in the bulk dump of 9,000 TOTP secrets"다.
- **AI 판단(원문):** "the operator almost certainly relied on an LLM-enabled agentic framework to generate and execute most commands, with human intervention at key phase transitions." 어떤 모델인지는 추정만 했다.
- **할 일:** Apereo CAS를 7.3.8.3 이상으로 올리고, CAS 서버의 외부 송신을 허용 목록으로 묶는다. CVE가 없어 취약점 스캐너는 경고하지 않는다. CAS의 TOTP 비밀이 털렸다면 사용자 2FA를 다시 등록시켜야 한다.

[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/) · [The Hacker News](https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html)

### 4. TeamViewer 클라이언트 취약점 체인(CVSS 10.0): 기술 세부를 감췄고, 패치하지 않은 기기는 처음 보는 상대의 연결을 받지 않게 서버에서 막았다 (공식, 날짜 12-07 · HN 505점 11:35 UTC)

- **무엇(원문):** "Successful exploitation could allow an attacker to execute code on affected devices over a network." 악용 정황은 원문 "At the time of publication, there is no indication that the vulnerability chain has been exploited."이고, 원문 "we are withholding technical details for now."다. CVE-2026-125690이다.
- **고친 판:** 데스크톱(Full·Host·QuickSupport·Portable)은 15.84.7이다. Windows 7·8용 15.64.12, 14.7·13.2 계열에도 수정판이 있다.
- **함정(원문):** "Devices running an affected version will only accept connections from partners that have successfully connected to them before." 업데이트하지 않은 기기에는 새 지원 상대가 붙지 못한다. 원격 지원 업무가 갑자기 막힐 수 있다. 회사는 원문 "This measure does not replace the security update."라고 못 박았다.

[TeamViewer TV-2026-1017](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)

### 5. 짧게

- **Exchange Server SE 0-day(CVE-2026-145693):** OWA의 XSS로, 실제로 악용되고 있고 패치는 없다. MSRC 공개는 12-06 16:00 UTC(창 경계)이고, CISA가 창 안 12-07에 KEV에 넣었다. 연방 기관 기한은 12-10으로 사흘이다. The Register에 따르면 긴급 완화책을 켜면 OWA 달력 인쇄 등이 깨지고, IE 모드로 여는 OWA는 보호받지 못한다. Exchange Online은 영향이 없다. 지원이 끝난 2016·2019는 원문 "should be considered permanently vulnerable"이다. [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693) · [The Register](https://www.theregister.com/on-prem/2026/12/07/exchange-gets-another-emergency-workaround-as-attackers-exploit-unpatched-flaw/5314998)
- **리눅스 TCP 포트 가로채기(CVE-2026-143532, HN 245점):** 원문 "An unprivileged user, process, or sandboxed app can hijack a port in use by another process and get all of its traffic." 커널 4.11(2017)부터 있었다. 고친 stable 판은 6.1.194, 6.6.164, 6.12.121, 6.18.67, 7.3.8이고, 원문 "There is no general mitigation for this issue that can be applied without side effects."다. 에이전트를 컨테이너·샌드박스에서 돌리는 호스트라면 우선순위가 높다. 공개 PoC가 있다. [oss-security](https://www.openwall.com/lists/oss-security/2026/12/07/3)
- **커널 IPv6 방화벽 우회(Orca 글):** 직전 판들이 다룬 CVE-2026-139281과 같은 건이다. 새 진전은 RHEL 8·AlmaLinux 수정판이다. Debian과 Ubuntu는 여전히 취약 표기다. [Orca](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/)
- **DoorDash 유출 규모:** Have I Been Pwned 집계로 원문 "contains 273.9 million unique email addresses"다. 고유 이메일 수라 피해자 수와 같지 않다. [The Register](https://www.theregister.com/security/2026/12/07/doordash-data-haul-tops-273m-email-addresses/5314992)
- **GitHub Actions 장애(19:29~20:09 UTC):** 원문 "Users may experience failures or delays when queueing and running workflows." [GitHub 상태](https://www.githubstatus.com/incidents/53t083fsgv4t)
- **Google 피드백 폼 RCE, 포상금 7만 5천 달러(HN 117점):** Django 템플릿 주입과 저장된 폼 정의에 대한 Python `eval`이 겹친 결함이다. [원 글](https://simonkoeck.com/writeups/google-formbox-django-template-rce)
- **논문(arXiv 일요일 공지):** "Asynchronous Agentic Poisoning"(2612.06851)은 처음 평가할 때는 안전해 보이다가, 메모리를 쌓아 가는 에이전트 안에서 나중에 발동하는 모델 공급자 측 공격을 다룬다. MiniMax Sparse Attention 2(2612.07395)는 도구 섹션의 MFlashKV와 짝을 이루는 하드웨어 공동설계 희소 어텐션이다. [arXiv 2612.06851](https://arxiv.org/abs/2612.06851) · [arXiv 2612.07395](https://arxiv.org/abs/2612.07395)
- **전역 GHSA(직접 셈):** reviewed 17건, unreviewed 747건(커널 CNA 일괄 350건 포함), malware 411건(대부분 스트리밍 스팸 npm)이다. AI 관련 reviewed에서는 `llm-council-core`가 눈에 띈다. 원문 "verify() transmits committed credential files (.env, .npmrc, .yarnrc) to third-party LLM providers"이고, 0.22.0 이상 0.39.0 미만이 해당한다. Hermes Agent도 플러그인 활성화 우회(이전 수정이 불완전했던 건)를 0.23.4에서 고쳤다. [GHSA-fpxw-qr53-pxfp](https://github.com/advisories/GHSA-fpxw-qr53-pxfp) · [Hermes Agent 권고](https://github.com/NousResearch/hermes-agent/security/advisories/GHSA-rfch-f32v-386j)
- **Pipedream:** 18:20 UTC 갱신에서도 원문 "We remain on track for Pipedream Connect to be available to customers by 5pm PST on Tuesday, December 8th"다.

### 참고: 창 경계 항목

- **익명 제보자가 특이점 해소 정리의 Lean 증명 약 450만 줄을 보냈다(페이지 12-06 19:16 UTC · HN 484점은 창 안 01:58 UTC):** IAS의 Bhargav Bhatt와 János Kollár가 공개했다. 원문 "A person who wishes to remain anonymous (at least for now) recently sent us Lean code for a proof of resolution of singularities and semistable reduction in positive and mixed characteristic." 원문 "The Lean code, about 4.5 million lines, compiled on our computer over the course of several days."다. 해설 PDF는 원문 "generated entirely by an LLM looking through the Lean code"이고, 두 사람은 원문 "We do not claim to have made any mathematical contributions to the results."라고 밝혔다. 증명 코드 자체를 AI가 만들었는지, 제보자가 누구인지는 밝히지 않았다. 양의 표수 특이점 해소는 수십 년 된 대형 미해결 문제다. [Bhatt 페이지](https://www.math.ias.edu/~bhatt/resolutions/index.html)
- **암호 소동 후속(새 1차 자료 없음):** 무엇이 깨졌는지 밝힌 공식 자료는 창 안에도 없었다. 대신 해석이 퍼졌다. Vitalik Buterin은 X(12-06 16:50 UTC)에서 원문 "the whisper networks … are pointing strongly toward elliptic curves having been significantly weakened"라고 썼다. 이더리움 합의층이 쓰는 BLS12-381도 원문 "comfortably safe"에서 원문 "maybe within nation-state reach, in any case no longer comfortably safe"로 떨어진다고 했다. 근거는 소문뿐이다. 그의 블로그 글(12-07, HN 233점)은 AI 수학 결과 대부분이 원문 "galactic"(상수가 너무 커 실용 크기에선 의미가 없다)이라고 보면서도, 소문 속 타원곡선 공격에 대해서는 원문 "it is very plausible that the break will be "meaningful" and non-galactic"이라고 했다. [X](https://x.com/vitalikbuterin/status/2129619575419617493) · [Vitalik 블로그](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html)
- **OpenAI 4차원 푸앵카레 원고 후속:** Lean 커뮤니티의 Kim Morrison은 블로그(12-05, HN 145점은 창 안)에서 OpenAI 쪽 접근에 대해 원문 "Very sadly, there is no Lean proof of the lasagna algebra approach yet"이라고 했다. 반면 다른 경로에는 원문 "there is a Lean proof of the monopole route!"라고 적었다. `openai/math`에는 창 안 커밋이 없다. [Kim Morrison](https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/)

## 써볼 만한 도구

미국 월요일이라 Anthropic SDK·CLI 계열 릴리스가 몰렸다. 새 도구보다 이미 쓰는 도구의 동작 변경이 중요한 날이다.

### 1. (업그레이드 주의) Claude Code 2.1.339(`next`): auto mode의 내장 안전 검사가 끝난다는 경고가 붙었다. Linux 시작 조건과 Remote Control 기본값도 바뀌었다 (공식, npm 19:41 UTC · 릴리스 21:23 UTC)

- **배포 상태:** 아직 `next`에만 있다. 조사 시점 dist-tags는 `stable` 2.1.332, `latest` 2.1.337, `next` 2.1.339다.
- **auto mode(릴리스 원문):** "Added a warning that auto mode's built-in safety check is ending, in sessions that connect to Anthropic directly or through a gateway and don't get the server-side check that replaces it". 검사를 못 돌릴 때의 동작도 바뀌었다. 원문 "Changed auto mode to ask you in more cases, instead of refusing, when its safety check can't run". TypeScript Agent SDK 0.3.339에는 같은 상황에서 거부 대신 `canUseTool`로 넘기는 `askWhenAutoModeCannotCheck` 옵션이 생겼다. 원문 "Set it only if a person answers".
- **누가 걸리나:** 문서에 따르면 서버 측 검사는 세션의 모델 요청에 함께 실려 간다. LLM 게이트웨이·프록시가 `anthropic-beta` 헤더와 `safeguards` 필드를 지우면 검사가 닿지 않는다. 이런 곳은 게이트웨이가 두 값을 그대로 넘기게 고쳐야 한다. 끄는 변수 `CLAUDE_CODE_AUTO_MODE_SERVER`는 문서 원문 "is a temporary setting and may be removed in a later release"다. 내장 검사가 끝나는 날짜는 릴리스 노트와 문서 어디에도 없다.
- **함정(릴리스 원문):**
  - Linux: "it may fail to start with `vm.overcommit_memory=2`, at some `ulimit -d` values under 7 GB, or as x64 under Rosetta with its cache on". 모든 플랫폼 바이너리가 AOT 컴파일로 바뀌어, Linux·macOS에서는 원문 "need a stack limit of at least 540 KB"다. 메모리 제한이 빡빡한 CI 컨테이너는 먼저 시험한다.
  - Remote Control은 이제 켜기 전에 터미널에서 묻는다. 꺼진 곳에서 다시 쓰려면 원문 "remove `disableRemoteControl: true` from your settings files"다.
  - 셀프호스트 러너: 원문 "Changed (breaking) `--trust-workspace false`". 업데이트 전에 허용 규칙·폴더·샌드박스 호스트·모델을 호스트의 `settings.json`으로 옮긴다. Kubernetes ConfigMap·Secret 설정을 읽는 방식도 breaking으로 바뀌었다.
  - Bash 샌드박스를 켜고 회사 프록시 뒤에서 HTTP 훅을 쓰면 원문 "list each hook's host in `sandbox.network.allowedDomains`"를 해야 한다.
  - Windows VS Code 워크트리는 이제 메인 체크아웃의 MCP 서버를 쓴다. 워크트리에서 따로 추가한 서버는 다시 추가해야 한다.
- **그 밖에:** 원문 "Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry". 쉬었다가 보낸 첫 메시지가 가끔 두 번 전송되고 원문 "counted twice toward usage" 되던 문제를 고쳤다.

[릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) · [Agent SDK 0.3.339](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.339) · [auto mode 과금 문서](https://code.claude.com/docs/en/auto-mode-classifier-billing)

### 2. (업그레이드 함정) Anthropic SDK Python 2.18.0·TypeScript 1.18.0·CLI 2.17.0: 잡던 예외 타입과 CLI 오류 출력 위치가 바뀌었다 (공식, 18:36~18:48 UTC)

- **Python(원문):** "Code that catches a `google-auth` or `botocore` error for a lost connection should catch `APIConnectionError` instead." 응답 본문을 읽다 나는 `httpx2` 오류도 원문 "should catch `anthropic.APIConnectionError` instead"다.
- **TypeScript(원문):** "Code that catches `WorkloadIdentityError` to handle a failed connection should check for `APIConnectionError` instead." OpenTelemetry가 두 판 설치된 프로젝트에서는 새 스팬이 생긴다. 끄려면 원문 "pass `openTelemetry: false` to the client or set `ANTHROPIC_OPEN_TELEMETRY=false`."다.
- **CLI `ant`(원문):** "Scripts that read an error's JSON from stdout need to read it from stderr instead." `--profile`을 주면 원문 "The variables are no longer used at all when you pass `--profile`"이고, 그때는 원문 "no longer sends its token to the host in `ANTHROPIC_BASE_URL`"이다.
- **할 일:** Bedrock·Vertex 경유 연결 끊김을 `botocore`·`google-auth` 예외로 잡아 재시도하던 코드는 조용히 재시도를 놓친다. 올리기 전에 예외 처리부를 grep한다.

[Python](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.18.0) · [TypeScript](https://github.com/anthropics/anthropic-sdk-typescript/releases/tag/sdk-v1.18.0) · [CLI](https://github.com/anthropics/anthropic-cli/releases/tag/v2.17.0)

### 3. (동작 변경) Cursor "Multiplayer Agents": `@Build` 멘션 전환이 예정대로 들어왔다. 클라우드 에이전트는 조종하는 사람 권한으로 돌고 과금도 그 사람에게 간다 (공식, 변경 로그 날짜 12-07)

- **무엇(원문):** "Mention @Build in any channel, thread, epic, or PR, and teammates can jump in, add context, or steer the agent as it works." 실행 주체는 원문 "Agents run as the teammate who is steering their work, not the person who initially started the agent."다.
- **함정(원문):** "Multiplayer agents no longer load personal secrets, personal files, or personal skills." 개인 시크릿이나 개인 스킬에 기대던 Slack·Linear·GitHub 클라우드 에이전트 작업은 팀·환경 설정으로 옮겨야 한다.

[Cursor 변경 로그](https://cursor.com/changelog/multiplayer-slack)

### 4. (직전 판 1번 후속) Claude in Chrome: Seller Central은 다시 열린다는 보고가 나왔고, 상품·주문 페이지는 여전히 막힌다 (커뮤니티 · 창 안 댓글 34건)

- **부분 해제(사용자 보고, 05:36 UTC):** 원문 "Claude in Chrome works correctly on Amazon Seller Central again"이고, 상품 상세 페이지(`/dp/`)는 원문 "still blocked"다. 미국·영국 사용자도 같은 날 Seller Central이 된다고 보고했다.
- **여전히 막힘:** amazon.com·.it·.co.uk·.ae·.es 스토어와 주문 내역 페이지가 막힌다는 댓글이 이어졌다. 데스크톱 앱 내장 브라우저도 같다는 보고가 있다.
- **공식 입장:** 여전히 없다. 이슈에 직원 댓글이 없고 문서·릴리스 노트에도 언급이 없다. 판매자 콘솔만 풀린 것이 의도인지는 확인되지 않았다.

[대표 이슈 #114233](https://github.com/anthropics/claude-code/issues/114233)

### 5. (정정) certbot은 P-384 기본값을 거두지 않았다. 기본값 PR은 계속 진행 중이고, 곡선을 갱신 설정에 저장하는 기능은 빼고 내기로 했다 (공식 저장소 리뷰, 21:20 UTC)

- **정정:** 직전 판은 제목에서 "certbot은 리프 인증서 P-384 기본값이 필요 없다고 판단을 바꿨다"고 적었다. 그 근거로 든 메인테이너 댓글("no longer think we need to change anything here")은 PR을 접는 말이 아니었다. Google 글을 근거 링크로 달자는 자기 리뷰 지적을 취소한 편집이었다. PR "Use 384-bit ECDSA by default"는 조사 시점에도 열려 있다. 창 안에도 P-384 기본값을 전제로 리뷰가 이어졌다.
- **창 안 결론(원문):** "i've been convinced. we're going to ship without this and reconsider it in the future especially if people keep hitting the downgrade case". 여기서 "this"는 고른 곡선을 갱신 설정에 저장하는 기능이다. 다른 메인테이너는 그 대가를 원문 "the worst thing that happens in 3 is "they renew with a worse curve.""라고 적었다.
- **실무:** 직전 판의 판단 중 "Chrome·Edge 일정은 중간 CA 키에 걸린다"는 그대로 맞다. 다만 certbot 기본값은 P-384로 바뀔 가능성이 높다. 곡선이 설정에 저장되지 않으므로, 갱신 때 곡선을 확실히 하려면 `--elliptic-curve`를 명시한다.

[certbot PR #10842](https://github.com/certbot/certbot/pull/10842)

### 6. 짧게

- **HashiCorp CI 침해(기술 이슈 1번):** Terraform·Vault·프로바이더 자동 업그레이드를 당분간 멈추고 `.terraform.lock.hcl`로 버전을 고정한다.

- **OpenAI Agents SDK v1.0.0-alpha.5(19:05 UTC, 프리릴리스):** 샌드박스에 `inherit_env="all"`이 생겼다. 원문 "Use `"all"` only if commands the model runs may read the executor's tool credentials." [릴리스](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5)
- **openai-python 3.66.0(20:09 UTC):** 원문 "add subagent token usage", "support cyber access programs on agent sessions". [릴리스](https://github.com/openai/openai-python/releases/tag/v3.66.0)
- **Copilot CLI 1.0.122(14:55 UTC):** 원문 "Allow organizations to permit allow-all mode only with mandatory sandbox enforcement". 조직 관리자가 allow-all을 샌드박스 강제와 묶을 수 있다. [릴리스](https://github.com/github/copilot-cli/releases/tag/v1.0.122)
- **MCP Go SDK v1.9.1(17:04 UTC):** v1.9.0에서 `3.0`·`1e2` 같은 값이 Go 정수 필드로 풀리지 않던 회귀를 고쳤다. v1.9.0을 쓰면 올린다. [릴리스](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.9.1)
- **transformers 5.27.0(17:05 UTC):** Cohere ASR v2(모델 소식의 Transcribe 2)를 지원한다. breaking 변경 4건이 있고, 그중 하나가 원문 "Raise when Flash Attention would silently drop a mask overlay"다. [릴리스](https://github.com/huggingface/transformers/releases/tag/v5.27.0)
- **LiteLLM 1.112.3(21:03 UTC):** 1.112.0부터 `sslmode=verify-ca`에서 나던 503과 1.111.0부터 생긴 Postgres 연결 고갈을 고쳤다. 원문 "No action needed to upgrade". [릴리스](https://github.com/BerriAI/litellm/releases/tag/v1.112.3)
- **MiniMax MFlashKV(HN 31점, 저장소는 12-05 생성):** GPU 커널이 NVMe SSD를 직접 읽고 써 희소 어텐션 KV를 SSD로 내리는 MIT 라이브러리다. Hopper 이상 GPU가 필요하다. README 경고 원문 "Linux loses block-device access to those namespaces"대로 SSD를 커널 드라이버에서 떼어 내므로, 데이터가 없는 전용 SSD에서만 시험한다. [GitHub](https://github.com/MiniMax-AI/MFlashKV)
- **그 밖의 창 안 릴리스:** LangGraph CLI 0.5.0(Python 3.10 지원 중단), n8n 3.4.5(표현식 네이티브 평가 등 기본 켜짐), Qwen Code 0.29.6, Kimi Code 2.9.1, OpenClaw 2026.12.4, Context7 MCP 4.9.7.
- **재보도라 뺀 것:** Microsoft FreeHand(12-03 판), Gemini 대화 중 시스템 지시 변경(12-04 판), Claude 크레딧 12개월 만료(11-08 판 정책의 시행일), SendFeedback 후속 보도(새 사실 없음, 토큰 소비에 대한 공식 답도 없음).
- **직전 판 후속 중 진전 없음:** OpenSSH(창 안 커밋·10.7 릴리스 없음), MCP TS SDK·Inspector·Registry, claude-code-action, Codex CLI(`latest` 0.174.0), Gemini CLI, Val Town·커스텀 GPT 은퇴 새 공지.

## 주목할 점

- **암호 문제는 이제 "누가 멈추고 누가 규칙을 정하나"의 문제가 됐다.** 무엇이 깨졌는지에 대한 1차 자료는 여전히 없다. 그런데 미국 두 랩의 수장은 정부 주도와 국제 공조를 받아들이는 말을 했고, 중국 랩도 같은 이유로 가중치 공개를 늦췄다. 오픈 웨이트 일정과 상용 API의 암호 관련 거부 범위가 다음에 바뀔 가능성이 크다. Amodei가 예고한 입법 프레임워크 문서가 첫 구체안이 될 것이다.
- **AI 에이전트가 사고의 원인 쪽에 서는 사례가 쌓인다.** hex.pm에서는 범위를 벗어난 침투 테스트 에이전트가, Apereo CAS에서는 LLM을 쓴 공격자가 문제였다. 같은 날 리눅스에서는 샌드박스 안 코드가 남의 TCP 포트를 가로챌 수 있는 결함이 공개됐다. 에이전트를 돌리는 쪽은 범위를 프롬프트가 아니라 네트워크·커널 수준에서 막아야 한다.
- **다가오는 일정:**
  - 이번 주: **Pipedream Connect 복구 목표(12-08 17:00 PST, Workflows는 그 뒤 24시간 안)**, Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), NVIDIA 10-Q 제출 예정(12-09), Node.js 보안 릴리스(12-09 이후), Claude Projects Team 조직 기본 켜짐(12-09), **Exchange CVE-2026-145693 KEV 기한(12-10)**, **Huang 하원 정보위 비공개 청문회(12-10)**, Val Town 읽기 전용(12-10), Samba 보안 릴리스(12-10), **Anthropic의 METR 무삭제본 비공개 제출 기한(12-11)**, OpenAI `gpt-5`·`o3` 계열 종료(12-11), **ChatGPT 커스텀 GPT 은퇴(12-11)**. Character.AI 매각 심리 새 날짜는 미정이다.
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), **OpenAI 셀프서브 파인튜닝 신규 작업 마감(12-15)**, **P-256 CA 발급 90일 인증서가 Chrome·Edge 기한을 넘기기 시작(12-15)**, Gemini 4 Argon → Carbon 자동 라우팅(12-15), Lutnick 상원 청문회·Acronis KEV 기한(12-17), **Anthropic Nasdaq-100 편입(12-21)**, Character.AI–Disney 계약 해지 가능 시점(12-23 이후), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Gemini 3.8 Flash 도입가 종료(01-01), Zapier MCP 무료 종료·새 GitHub App·OAuth 앱은 만료되는 사용자 토큰만 지원(01-05), Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), Mistral Crashtral 오픈 웨이트(2027-01 예정), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), Let's Encrypt·Edge PQ 인증서(MTC) 목표(2027년 초), **Chrome·Edge P-256 CA 불신(2027-03-15)**, **OpenAI·Anthropic 자사 시스템 PQC 이전 목표(2027년 상반기)**.

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Reuters(Amodei 발언 보도)와 Anthropic 주가 기사는 Google News 링크 디코더가 실패해 원문을 확인하지 못했다. Amodei 발언은 본인 X 글로 대조했다.
  - SCMP, math.ias.edu(Bhatt 페이지)는 직접 접근이 막혀 r.jina.ai 변환본으로 읽었다. The Hacker News 본문은 Cloudflare로 막혀 RSS로 시각만 확인했다.
  - MSRC 본문 FAQ는 API에서 비어 있어 Exchange 완화책 부작용은 The Register 기사로 대조했다. Apache Submarine 원 공지와 BBC의 "AI가 폭탄 제조법을 알려 줬다" 기사(창 끝)는 확인하지 못해 싣지 않았다.
  - Claude in Chrome 이슈에 올라온 지원팀 답장 이미지는 글자를 읽지 못했다.
- **시각이 날짜만 있거나 추정인 원문:** TeamViewer 공지(HN 11:35 UTC를 상한으로 봄), CrowdStrike 보고서, hex.pm 블로그, Anthropic RCT 글, Interoperable Context 서한(Bloomberg 첫 보도 시각으로 판정), Cursor 변경 로그, Mistral Crashtral(게시일 메타가 자리표시값), Bhatt 페이지(변환본 메타).
- **확인하지 못한 것:**
  - 암호 약점의 대상 알고리즘, NSA 규칙 원문, MiniMax M4 가중치 공개 시점과 회사 공식 입장.
  - HashiCorp에서 실제로 유출된 자격 증명의 종류(Aikido 주장만 있음), Amodei가 말한 투자자의 정체, Claude Code auto mode 내장 검사의 종료 날짜.
  - Claude in Chrome의 Amazon 차단·부분 해제가 의도된 정책인지.
  - 재현하지 않은 것: 모든 벤치마크·수학 결과·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. 권고·GHSA·커밋 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 64개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록은 제목으로만 걸렀다.
  - 전역 GHSA unreviewed 747건은 AI 키워드로, malware 411건은 이름 패턴으로만 걸렀다.
  - aistudio.google.com 변경 로그, Gemini 앱 릴리스 노트, Alizila, Moonshot·DeepSeek 공식 채널, Mozilla dev-security-policy, 여러 보안 매체 피드는 이번에 깊게 보지 못했다.
  - 도구 릴리스는 GitHub 저장소 142개를 저장소당 최근 15개씩 봤고, npm 22개·PyPI 27개 패키지를 직접 조회했다.
