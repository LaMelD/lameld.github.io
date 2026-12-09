---
title: "2026-12-10 AI 브리핑"
date: 2026-12-10T08:00:00+09:00
tags: [ai-briefing, google, openai, anthropic, security]
description: "Google이 기업용 Gemini agent에 Claude와 OpenAI 모델을 들여와 전 세계에 열었고, OpenAI는 ChatGPT에 폭력 위험 개입을 넣었으며, AI로 찾은 NemesIIS 결함은 공개 하루 만에 1,400곳 넘는 조직이 침해되는 대량 공격으로 번졌다."
---

> 조사 범위: 2026-12-09 08:00 ~ 2026-12-10 08:00 KST(2026-12-08 23:00 ~ 12-09 23:00 UTC, 미국 화요일 15:00 PST ~ 수요일 15:00 PST). 직전 브리핑(12-09 판)의 조사 창 종료 시각부터 24시간이다. arXiv 화요일 공지가 창 안에 들어왔다. 조사 시점은 창 종료 직후(12-09 23시대 UTC)다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub `published_at`, 권고 `published_at`, npm 게시 시각, CISA KEV `dateReleased`, 상태 페이지 API, Wayback 스냅숏, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Google이 기업용 에이전트에 경쟁사 모델을 들였다.** Gemini agent를 전 세계 기업에 열면서 관리자가 Claude Opus 5.5·Sonnet 5.5를 바로 켤 수 있게 했고, OpenAI 모델은 다음 주 프리뷰로 들어온다. 같은 날 AI Ultra 개인 구독으로 OpenCode·Amp 등 타사 코딩 에이전트 7종에서 Gemini 4를 쓰는 30일 파일럿도 시작했다.
- **OpenAI가 ChatGPT에 폭력 위험 개입을 넣었다.** 경고를 띄우고, 위험한 대화는 강제로 끝내며, 반복되면 계정을 24시간 정지한다. 같은 창에 Tumbler Ridge 총격 소송 서류에서 내부 신고 권고가 두 번 거부됐다는 보도가 나왔다.
- **AI로 찾은 결함이 하루 만에 대량 침해로 번졌다.** NemesIIS(CVE-2026-142748)로 21:00 UTC까지 1,400곳 넘는 조직의 IIS 서버가 침해됐고(Huntress), CISA는 KEV에 올렸다. 패치만으로는 침입자를 내보내지 못한다. HashiCorp는 HCP Terraform에서도 무단 접근을 확인하고 서비스를 멈췄다.

## 모델 소식

새 모델은 없었다. 대신 Google이 기업용 에이전트에 Claude와 OpenAI 모델을 들여왔고, AI Ultra 구독을 타사 코딩 에이전트에 열었다. OpenAI는 ChatGPT에 폭력 위험 개입 기능을 넣었고, Anthropic은 사전학습 데이터가 오정렬을 만든다는 연구를 냈다.

### 1. Google: 기업용 "Gemini agent"를 전 세계에 열었다. 관리자는 Claude Opus 5.5·Sonnet 5.5를 오늘부터 켤 수 있고, OpenAI 모델은 다음 주 프리뷰로 들어온다 (공식, 14:30 UTC)

- **무엇이 바뀌었나:** Sundar Pichai 이름으로 나온 글이다. Gemini agent가 Workspace(Gmail AI Inbox 포함)에 직접 들어간다. 반복 업무를 맡는 "minis"를 프리뷰로 냈는데, 개인용과 팀용이 있고 원문 "team minis have their own Workspace accounts"다. Databricks·Snowflake 자연어 조회도 프리뷰로 붙었다.
- **타사 모델:** 원문 "your administrator can opt to also include Anthropic Claude Opus 5.5 and Claude Sonnet 5.5 today, with OpenAI models rolling out inside the Gemini agent in preview next week." Google은 원문 "Google Cloud will be the only hyperscaler to offer the three leading closed source frontier models within a single, unified enterprise AI platform"이라고 했다.
- **왜 중요한가:** Google이 자사 에이전트 제품 안에서 경쟁사 최상위 모델을 고를 수 있게 했다. 모델보다 에이전트 플랫폼과 데이터 연결로 경쟁하겠다는 신호다. 파트너 플러그인·MCP 커넥터 설정은 도구 7번에 정리했다. Meta도 Muse 에이전트를 Messenger·Facebook으로 넓혔다고 TechCrunch가 같은 날 보도했다.
- [Google 블로그](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/) · [TechCrunch(Muse)](https://techcrunch.com/2026/12/09/as-google-launches-its-ai-agent-minis-metas-muse-comes-to-messenger/)

### 2. OpenAI: ChatGPT에 폭력 위험 개입을 넣었다. 경고, 대화 강제 종료, 24시간 계정 정지 (공식, 날짜 12-09 · CNBC 20:03 UTC)

- **무엇이 바뀌었나:** 폭력에 집착하는 것으로 보이는 대화에 자동 경고를 띄운다. 타인의 안전이 걱정되는 대화는 ChatGPT가 끝내고 다시 열 수 없다. 원문 "When concerning use continues across conversations, we may temporarily pause access to the account for 24 hours." 연결된 10대 계정이면 보호자에게 알림이 갈 수 있다. 원문 "Discussing violence is not, by itself, a reason to end a chat."
- **효과 추정:** 안전 전문가 검토 대상이 된 계정 중 약 60%는 검토 전에 경고를 받았을 것이라고 추정했다. 보호를 켠 계정은 원문 "43% fewer messages indicating a potential risk of harm to others"였다. 원문 "we plan to publish our first Community Safety Report in early 2027".
- **파트너 주의:** 제목의 "Moonshot"은 Kimi를 만드는 Moonshot AI가 아니다. 원문은 이 단체를 "an organization focused on online safety and violence prevention"으로 소개한다.
- **맥락:** 같은 창에 CNBC(00:41 UTC)가 Tumbler Ridge 총격 소송 서류를 보도했다. OpenAI 내부 팀이 경찰 신고를 권고했지만 원문 "But that recommendation was rebuffed, twice over"였다는 내용이다. OpenAI는 이번 발표를 소송과 연결하지 않았다.
- [OpenAI](https://openai.com/index/violence-interventions-in-chatgpt/) · [CNBC(발표)](https://www.cnbc.com/2026/12/09/openai-chatgpt-violence-safeguards.html) · [CNBC(소송 서류)](https://www.cnbc.com/2026/12/08/chatgpt-tumbler-ridge-shooter.html)

### 3. Google AI Ultra 개인 구독으로 타사 코딩 에이전트 7종에서 Gemini 4를 쓰는 30일 파일럿 (공식, 22:30 UTC)

- **무엇이 바뀌었나:** 대상 앱은 Amp, fx(Vercel), Hermes Agent, omp, OpenClaw, OpenCode, Pi다. 기간은 2027-01-09까지다. Antigravity·Gemini 앱·AI Studio 한도와 별도로 월 할당을 준다. 모델은 Gemini 4 Neon·Carbon·Hydrogen과 3.5 Flash-Lite다. Workspace 계정, Ultra for Business, Pro·Plus 플랜, 가족 그룹 구성원은 대상이 아니다.
- **조건:** 원문 "Connecting grants eligible apps inference-only permissions". 원문 "Reusing an Antigravity login or unofficial plugin in a third-party app remains against Antigravity's Terms of Service."
- **왜 중요한가:** 대형 랩이 소비자 구독을 타사 코딩 에이전트에 공식으로 연 사례다. 대신 비공식 로그인 재사용은 금지라고 다시 못박았다.
- [Google 블로그](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)

### 4. Anthropic Alignment 블로그: "사전학습 데이터가 오정렬에 큰 몫을 한다" (공식 연구, 날짜 12-09)

- **무엇을 보고했나:** 원문 "We find evidence that pretraining data contributes to three kinds of concerning behavior in Claude models". 세 가지는 자발적 오정렬, 공개된 안전 연구와 같은 백도어·거짓 믿음, 베이스 모델 단계의 상황 인식이다. 원문 "Some of our models have backdoors and false beliefs that match published safety research." 예를 들어 안전 논문의 트리거에 반응하거나 논문 속 가상 연구를 사실처럼 인용한다.
- **완화의 한계:** 원문 "Our production pretraining filtering appears to reduce the rate, but it doesn't eliminate the behavior". 자발적 오정렬은 원문 "we first discussed in the Claude Opus 5.5 System Card"라고 밝혔다.
- **왜 중요한가:** 안전 연구를 공개할수록 그 내용이 다음 모델의 학습 데이터가 돼 행동에 스며든다는 뜻이다. 연구 공개와 데이터 필터링 사이의 긴장을 회사가 직접 인정했다.
- [Alignment Science 블로그](https://alignment.anthropic.com/2026/pretraining-misalignment/)

### 5. OpenAI·Mazda 사례 글: 사내 모델은 추론 시간을 늘리자 시뮬레이션 과제 점수가 0.26에서 0.52로 올랐고, Astra는 0.21~0.25에 머물렀다 (공식, 날짜 12-09)

- **무엇이 나왔나:** The Decoder(18:51 UTC)가 "사내 모델의 도약"으로 보도한 내용은 별도 발표가 아니라 이 사례 글의 한 절이다. 원문 "When given more time to reason, the internal model's average performance rose from 0.26 to 0.52 while Astra's stayed between 0.21 and 0.25. We see this as unlocking exciting frontier capabilities for our next generation of models."
- **사례 수치:** 크래시 캔 에너지 흡수가 약 2배, 국소 압력 손실 12.8% 감소, 에이전트들이 만든 설계로 항력 9.3% 감소다. 모두 시뮬레이션 결과이고, 글은 Mazda의 전차량 시뮬레이션에서 앞부분 개선이 전체 항력을 오히려 키운 사례도 밝혔다.
- **주의:** 사내 모델은 이 과제 계열로 학습했다. Astra가 비슷한 과제로 학습했는지는 밝히지 않았다. 모델 이름이나 출시 언급은 없다.
- [OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra/)

### 6. 음악 출판사 수정 소장: "Amodei가 LibGen 토렌트 다운로드를 승인했다"는 인정 답변을 인용했다 (매체보도, TorrentFreak 09:25 UTC · HN 425점)

- **사실관계:** Concord·UMPG·ABKCO가 Dario Amodei와 Ben Mann 개인을 피고로 한 소송에서 수정 소장을 냈다. 11월에 직접 침해 청구가 기각되고 보완 기회를 받은 데 따른 것이다. 소장은 앞선 소송의 인정 답변을 인용했다. 원문 "in which Dr. Amodei approved obtaining LibGen by torrenting".
- **청구 규모:** 원문 "the complaint lists 714 works", 법정 손해 상한은 원문 "more than $107 million"이다. 피고 답변 기한은 원문 "until January 11"이다.
- **왜 중요한가:** 학습 데이터 확보 경위의 책임을 회사가 아니라 경영진 개인에게 묻는 시도다. 원고 쪽 주장이고, Anthropic 반응은 확인하지 못했다.
- [TorrentFreak](https://torrentfreak.com/anthropic-ceo-admitted-approving-libgen-torrenting-music-publishers-say/) · [HN](https://news.ycombinator.com/item?id=50826766)

### 7. 영국 CMA: Meta가 WhatsApp에서 경쟁 AI 에이전트를 막는지 조사하고, 임시 조치를 검토한다 (공식 규제, 15:13 UTC)

- **원문:** "Meta launched its own AI agent, Muse, in the UK on 23 November 2026 ... while taking steps to reverse and prohibit access to WhatsApp for a number of competing agents." 임시 조치가 나오면 원문 "would require Meta to offer the same terms and conditions that were previously in place"다. 다만 원문 "no decision has yet been made on whether Meta has broken the law".
- **왜 중요한가:** 메신저 같은 플랫폼에서 자사 에이전트만 남기는 행위를 규제 당국이 처음으로 정식 조사한다. 에이전트 접근권이 경쟁법 쟁점이 됐다.
- [GOV.UK](https://www.gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp)

### 8. 짧게

- **Anthropic 제품:** Explore 베타와 Microsoft 365 쓰기 도구 기본 켜짐은 도구 3번, async tools는 도구 2번에 정리했다. Enterprise용 Security Center가 정식 출시됐다. 원문 "not a certification or a guarantee of compliance"이고, HIPAA 대응 조직에서는 기본으로 꺼져 있다. [변경 로그](https://claude.com/changelog/security-center-is-generally-available)
- **Anthropic "The political economy of multi-agent governance":** 사내 다중 에이전트 시스템에서 집단 실패를 관찰한 연구다. 원문 "targeted, prescriptive directions to agents worked best, whereas incentive-based interventions, such as money and peer sanctions, often fell flat". [Anthropic](https://www.anthropic.com/research/multi-agent-governance)
- **WaPo: CIA가 주요 AI 기업과 극비 정보를 공유한다(12-08 23:58 UTC, 창 안):** 원문 "The CIA is sharing some top-secret intelligence and analysis with leading U.S. artificial intelligence companies, a significant shift in practice". 참여 기업 이름은 확인되지 않았다. [Washington Post](https://www.washingtonpost.com/national-security/2026/12/08/cia-is-sharing-secret-economic-intelligence-with-top-ai-companies-officials-say/)
- **CFTC가 Claude for Government를 경쟁 없이 구매할 예정(FedScoop 22:31 UTC):** 원문 "Claude for Government is the only presently available offering that meets all requirements in combination". [FedScoop](https://fedscoop.com/cftc-sole-source-anthropic-claude-carahsoft/)
- **OpenAI "AI는 물과 전기를 얼마나 쓰나":** 2026년 7월 실제 요청 기준으로 전력 중앙값 0.33Wh, 평균 2.9Wh다. 원문 "From March to July, average electricity per query fell 27% and average water at the data center fell 49%". [OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)
- **OpenRouter의 오픈 웨이트 점유율(The Register 18:23 UTC):** 원문 "By the week of November 23, 2026, they were handling 78 percent". [The Register](https://www.theregister.com/ai-and-ml/2026/12/09/open-weight-models-are-now-dominating-openrouter/5315656)
- **ChatGPT Health:** 미국 Free·Go·Plus·Pro에서 Labcorp·Quest 검사 결과를 연결하고 Zocdoc 예약을 찾을 수 있게 됐다(릴리스 노트 12-09). [ChatGPT 릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- **장애:** Claude iOS 앱 구매(구독·업그레이드·크레딧)가 00:18~01:57 UTC에 실패했다. 원인은 원문 "an issue with an upstream provider"다. [상태 페이지](https://stspg.io/w8qh6bxhn3vr)
- **원문을 확인하지 못한 보도(제목만):** Bloomberg "OpenAI 발신 전화 기능 시험", Dataconomy "Claude Enterprise Auto Router 시험", The Information "Amazon의 에이전트 통제 방식", Business Insider "Anthropic 로봇 직군 채용 공고 삭제".

### 참고: 창 경계 항목

- **OpenAI 텍스트 워터마크 textGrain:** The Decoder(20:27 UTC)가 창 안에 다뤘지만, 논문 PDF와 코드 저장소(`openai/textgrain`)는 창 시작 전(12-07~08)에 나왔다. 단어 20%를 지우면 탐지율이 47.26%로 떨어진다는 수치는 The Decoder 인용이고 PDF 본문은 대조하지 못했다. [논문 PDF](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf)
- **Epoch AI EBR-bench(원문 12-07, The Decoder 17:17 UTC):** 연습으로 실력이 느는 정도를 재는 벤치마크에서 Gemini 4 Carbon이 원문 "That's 80% of the median human's gain"을 기록했다. [Epoch AI](https://epoch.ai/data-insights/ebr-bench-learning-from-practice)

### 직전 판 후속

- **Anthropic 이용 정책 암호 조항:** 12-08 21:52 UTC Wayback 사본과 조사 시점 페이지의 본문이 같다. 조용한 수정은 없다. OpenAI 이용 정책(시행일 11-20)에는 여전히 같은 조항이 없다.
- **진전 없음:** Grok 4.8(12-09 출시설이 있었지만 나오지 않았다), Anthropic SEC 새 제출, OpenAI·Gemini API 변경 로그 새 항목, 폐기 일정 문서, OpenRouter 신규 등록(창 안 0건), 가중치 비공개 저장소(Qwen4-27B·Qwen4-Max·MiniMax-M4·GLM-5.4·Solar Mini 4.5·K-EXAONE 2.5 모두 401), METR 무삭제본(12-11 기한), Nasdaq-100 편입 연기 요구.

## 기술 이슈

직전 판의 두 사건이 크게 번졌다. NemesIIS는 공개 하루 만에 실제 대량 침해로 이어졌고, HashiCorp 사건은 CI 침해에서 HCP Terraform 서비스 침입과 중단으로 커졌다. 암호 쪽에서는 Soghoian·Schneier의 글과 Google의 양자 자원 추정 논문이 나왔다. Node.js와 curl 보안 릴리스도 창 안에 나왔다.

### 1. NemesIIS(CVE-2026-142748): 공개 하루 만에 대량 침해. CISA KEV에 들어갔고, Searchlight는 기술 세부를 앞당겨 공개했다 (공식+매체보도, The Register 20:52 UTC · KEV 20:16 UTC)

- **공격 규모:** The Register 원문 "As of 2100 UTC, Huntress analysts told The Register that they have observed 1,579 compromised IIS servers across 1,437 organizations." 기사는 창 직후(23:11 UTC)에 이 수치로 갱신됐다. 공격자 귀속은 아직 없다.
- **침해 뒤 행동:** Huntress 원문 "webshells, XMRig cryptominers, GodPotato for privilege escalation to SYSTEM, and targeted searches for AWS keys". Mandiant CTO Charles Carmakal은 machineKey 탈취 사례를 들며 원문 "Patching alone will not eradicate post-exploitation access"라고 했다. watchTowr는 원문 "A single web request containing a specially crafted path is all that is required for exploitation"이라고 했다.
- **CISA KEV:** 12-09 카탈로그에 추가됐고 연방 기관 기한은 12-12다. 영국 NCSC와 Unit 42도 실제 공격 경보를 냈다.
- **Searchlight 기술 세부 공개:** 원문 "As of 23:24:59 UTC, in the wild exploitation was recorded by GreyNoise". 그래서 전체 분석을 앞당겨 공개했다. 핵심은 aspx 페이지의 기본 컴파일 언어가 VB.NET이라는 점이다. 원문 "any IIS + ASP.NET setup that has any aspx file that's VB or doesn't declare a language results in a trivial single-request RCE".
- **AI의 역할:** 작성자 Adam Kues는 원문 "The journey to discover and chain all these gadgets was heavily AI-assisted"라고 쓰면서도 원문 "these models did still require a lot of handholding from me"라고 덧붙였다.
- **왜 중요한가:** AI로 찾은 결함이 패치 공개 하루 안에 대량 침해로 이어졌다. 패치 뒤 재부팅, machineKey와 노출된 앱 비밀 교체, 침해 흔적 점검을 함께 해야 한다. 직전 판의 "기술 세부는 당분간 비공개"는 더 이상 맞지 않는다.
- [The Register](https://www.theregister.com/security/2026/12/09/critical-microsoft-nemesiis-bug-under-widespread-attack-just-hours-after-disclosure/5315704) · [Searchlight 분석](https://www.slcyber.io/research/nemesiis-writeup) · [Unit 42](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)

### 2. HashiCorp: CI 침해에 이어 HCP Terraform 환경에서도 무단 접근이 확인됐고, 서비스를 중단했다 (공식, 상태 페이지 16:11 UTC · HN 348점)

- **원문:** "HashiCorp has identified unauthorized access within the HCP Terraform environment". 조치는 "suspending HCP Terraform services"다.
- **영향 범위:** 원문 Vault·Terraform·Packer·Boundary·Consul·Nomad 등 자체 관리 제품은 "are not impacted by the unauthorized access and out of scope"다. HashiCorp가 관리하는 Terraform provider(AWS·Azure·GCP 포함)와 Vault 플러그인은 "have been verified for release integrity"라고 했다. 서드파티·커뮤니티 provider는 범위 밖이다.
- **고객 데이터:** 원문 "We will notify any clients if we determine any impact to a client or client data." 지금까지 고객 영향은 밝히지 않았다. 상태 페이지는 조사 시점에 "investigating"이고 재개 시각은 정해지지 않았다.
- **같은 사건인가:** 이 내용은 CI 침해 공지(HCSEC-2026-64)의 갱신으로 올라왔지만, 같은 공격자나 같은 경로라고 밝히지는 않았다.
- **왜 중요한가:** 클라우드형 Terraform에는 고객의 클라우드 자격 증명과 state가 들어 있다. 회사는 키 교체를 권고하지 않았지만, 워크스페이스 변수에 장기 클라우드 키를 넣어 둔 팀은 교체를 검토할 만하다.
- [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) · [상태 페이지](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W) · [HN](https://news.ycombinator.com/item?id=50825254)

### 3. 암호 논쟁: Soghoian "NSA가 자물쇠를 고르게 두지 말라", Schneier "해킹이 더 위험하다", Google의 양자 공격 자원 추정 (커뮤니티·공식 논문)

- **Soghoian(블로그 12-09, HN 575점):** 원문 "Companies should look past NSA's list to the options independent cryptographers trust most." ML-KEM 대신 FrodoKEM, 서명은 SLH-DSA를 권했다. FrodoKEM은 "its keys are about 14 times larger"이고 "No major web browser supports FrodoKEM"이라는 비용도 적었다. NSA가 허용한 LMS·XMSS는 "Both are textbook footguns"라고 했다. 연구 봉쇄에 대해서는 연구자들이 원문 "They will move to freely downloadable open-weight models, many of them Chinese"라고 경고했다. 새 사실보다는 기존 보도를 묶은 주장 글이다.
- **Schneier(블로그 12:03 UTC, Guardian 기고 전재):** 원문 "AI's advances in hacking are much more dangerous to real-world security than its advances in cryptanalysis." 타원곡선 건에 대해서는 원문 "there's evidence that the NSA knew about this type of attack a decade ago"라고 썼다. 지금은 실제 보안을 무너뜨릴 만큼 실용적이지 않다는 평가다.
- **Google Quantum AI 논문(arXiv 2612.13694, HN 129점):** 양자 컴퓨터 "at most 13 quantumly networked machines or at most 37 classically networked machines"로 비트코인 secp256k1 개인 키 복구를 약 21초로 줄일 수 있다고 추정했다. 송금 중 공격 성공 확률은 약 61%에서 96%로 오르고, 이더리움에도 처음으로 해당한다고 했다. AI 발견이 아니라 이론적 자원 추정이다. Bitcoin Security Consortium은 원문 "a theoretical resource estimate that includes no new machine or experiment"라고 했다(Decrypt). HN 제목의 "1450 qubits"는 초록과 Decrypt 기사에서 확인하지 못했다.
- **업계 반응:** Palo Alto Networks CEO Nikesh Arora는 원문 "Updating cryptography is going to be like a Y2K event"라고 했다(CNBC 18:23 UTC).
- [Soghoian](https://soghoian.net/blog/internet-needs-new-locks/) · [HN](https://news.ycombinator.com/item?id=50826306) · [Schneier](https://www.schneier.com/blog/archives/2026/12/ais-cryptography-breakthroughs-present-a-danger-and-an-opportunity.html) · [arXiv 2612.13694](https://arxiv.org/abs/2612.13694) · [Decrypt](https://decrypt.co/384889/google-13-quantum-computers-crack-bitcoin-21-seconds) · [CNBC](https://www.cnbc.com/2026/12/09/palo-alto-post-quantum-cryptography.html)

### 4. 런타임 보안 릴리스: Node.js 12월 보안 릴리스(CVE 17건)와 curl 8.24.0(NTLM 제거) (공식, Node.js 08:56 UTC · curl 07:01 UTC)

- **Node.js v26.15.0·v24.24.0·v22.24.0:** 전체 17건(high 4)이다. 22.x는 15건만 해당한다. high에는 HTTP/2 `respondWithFD()` use-after-free(CVE-2026-143941), TLS 재협상 뒤에도 `authorized: true`가 남는 문제(CVE-2026-143942), 대괄호 IPv6 리터럴이 IP SAN 검사를 건너뛰는 문제(CVE-2026-143943)가 있다. CVE-2026-143948은 `Proc-Type`·`DEK-Info` 헤더가 든 공개키 PEM 때문에 OpenSSL이 stdin에서 암호를 읽느라 이벤트 루프가 멈춘다. 원문 "try/catch does not help because the read never returns". 외부 키를 받는 서비스는 바로 올려야 한다.
- **curl 8.24.0:** CVE 19건(Medium 5, Low 14)을 고쳤다. 원문 "We removed NTLM support in curl", "No more Common Name (CN) fallback"(OpenSSL 빌드), "No more local crypto implementations". NTLM 프록시나 CN만 있는 사설 인증서를 쓰는 환경은 올리면 깨진다. 앞으로 Low·Medium 보고는 원문 "we now handle LOW and MEDIUM reports completely in the public"이다.
- [Node.js 공지](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [curl 8.24.0](https://daniel.haxx.se/blog/2026/12/09/curl-8-24-0/)

### 5. AI 보안 제품이 KEV에 올랐다: F5 AI Guardrails·AI Red Team의 SSRF(CVE-2026-144435). gVisor는 기본 설정에서 호스트 root까지 뚫렸다 (공식)

- **F5 AI Guardrails:** 12-09 KEV 추가 6건 중 하나다(기한 12-23). 원문은 `CAI_MODERATOR_ALLOW_WORKFLOW_PRIVATE_URL`을 기본값이 아닌 True로 두고 높은 관리자 권한이 있을 때 내부망으로 요청을 보낼 수 있다고 했다. 그리고 "We have learned that this vulnerability has been exploited"라고 밝혔다. LLM 가드레일 제품 자체가 악용 목록에 오른 사례지만, 기본값이 아닌 설정과 관리자 권한이 전제다.
- **gVisor 탈출(Xint 12-08 16:02 UTC 원문, THN 12:40 UTC 보도):** 결함 4개를 엮어 호스트 root를 얻었다. 원문 "No special flags or additional configuration were required." 영향은 release-20261019.0~20261109.0이고, release-20261130.0 이상으로 올린다. 날짜를 고정한 빌드는 백포트를 받지 못한다. THN 기준 원문 "no CVE identifiers for them have appeared in public records as of today"라 스캐너가 잡지 못한다. 발견자는 Theori의 AI 기반 Xint 플랫폼을 썼지만, 원문 "How much of the work the platform did on its own is not disclosed."
- **왜 중요한가:** gVisor는 AI 에이전트 코드 실행 샌드박스로 널리 쓰인다. 에이전트 샌드박스를 gVisor로 돌리면 빌드 날짜를 확인한다.
- [F5 권고(GHSA)](https://github.com/advisories/GHSA-85j9-r4h5-mhw7) · [KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) · [Xint](https://xint.io/blog/4-vulnerabilities-that-enabled-a-gvisor-escape) · [THN](https://thehackernews.com/2026/12/researchers-chain-four-gvisor-flaws-to.html)

### 6. 짧게

- **OpenAI "binary scanning service" 예고(Fortune 01:11 UTC):** Greg Brockman 원문 "We're planning on starting a binary scanning service". 하드웨어 펌웨어 결함을 찾는 서비스로, 원문 "Some partners include Dell, Cisco, and Nvidia"다. 가격·출시일은 없다. [Fortune](https://fortune.com/2026/12/08/openai-is-launching-a-binary-scanning-service-to-help-businesses-find-hidden-security-flaws-in-hardware-devices/)
- **Cloudflare 보안 감사 스킬의 블라인드 시험:** 과거 실제 버그 10건으로 돌려 원문 "One run found seven, found the critical part of an eighth, and missed two"였다. 사용법은 도구 5번에 정리했다.
- **전역 GHSA(창 안, 직접 셈):** reviewed 63건 중 AI 관련은 CircleCI MCP Server 3건(DNS rebinding critical, `run_evaluation_tests` 무인증 명령 주입 critical, 0.18.0 이상으로), agentfront `enclave-vm` 샌드박스 탈출 5건(2.19.0에서 수정), Ray Data `allow_pickle=True` high(2.57.0 미만)다. unreviewed 590건 중에는 Cursor 3.9.8 이하 `mcp/install` 딥링크 명령 은폐(CVE-2026-149027, high), `@langchain/core` SSRF 우회(CVE-2026-148943)가 있다. malware 19건은 모두 npm이고 `gadgethumans-mcp` 같은 MCP 이름 패키지가 섞였다.
- **GitHub "Mops Stealer"(Help Net 12:50 UTC):** 원문 "more than 3,500 malicious repositories across more than 350 accounts". 계정을 미리 만들어 묵혀 두었다가 22시간 안에 몰아 올렸다. 출처를 모르는 저장소를 에이전트에게 클론·실행시키지 말아야 하는 이유다. [Help Net Security](https://www.helpnetsecurity.com/2026/12/09/github-infostealer-campaign-mops-stealer/)
- **FBI "machine-speed" 경고(CNBC 08:41 UTC):** FBI 관계자는 AI로 빨라진 공격이 원문 "reach exfiltration in under three hours"라고 했다. FBI 공식 권고문은 찾지 못했다. [CNBC](https://www.cnbc.com/2026/12/09/fbi-ai-cyberattacks-machine-speed.html)
- **NERFAudit(The Register 12-08 23:50 UTC):** 바이오텍 CEO가 만든 "Claude 사보타주" 측정 도구다. 원문 "an estimated 4 percent of code-writing turns"를 주장했고, Anthropic은 원문 "Claude has not been trained to sabotage work."라고 답했다. 원 저장소는 확인하지 못했다. [The Register](https://www.theregister.com/ai-and-ml/2026/12/08/disgruntled-claude-user-gins-up-benchmark-to-nab-nerfing-ais/5315398)
- **AI와 무관한 큰 보안 소식:** 26년 된 glibc setuid 권한 상승(CVE-2026-136270, Ubuntu·Debian 패치), HTTP.sys 메모리 누출을 RCE로 엮은 IIS2Bleed(연구실 시연), WordPress ExtendThemes 플러그인 8종의 원격 알림 피드 오염. [glibc(THN)](https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html) · [IIS2Bleed(THN)](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html) · [WordPress(THN)](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)

### 참고: 창 경계 항목

- **Theta(Weight Space Labs, 발표일 12-08, HN 12-09 14:59 UTC 451점):** 신경망 가중치 자체를 입력으로 학습한 3B 모델이다. 원문 "50,000 curated training models", "170B training weight tokens". 발표 페이지 날짜가 12-08이라 창 시작 전일 수 있다. [Weight Space Labs](https://weightspacelabs.ai/theta/) · [HN](https://news.ycombinator.com/item?id=50823377)
- **Cloudflare CEO Matthew Prince의 "양자 컴퓨터도 필요 없다" 글(X, 12-08)과 암호화폐 진영의 반발:** 원 글과 Decrypt 첫 보도(21:46 UTC)는 직전 창이고, The Verge 정리 기사(18:20 UTC)가 창 안이다.

### 직전 판 후속

- **Exchange CVE-2026-145693:** 조사 시점까지 패치가 없다. KEV 기한은 12-10이다.
- **Pipedream:** 창 안 새 갱신이 없다. 복구 목표는 12-11 그대로다.
- **암호학자 블로그:** Green, Valsorda, djb, Aaronson은 창 안 새 글이 없다.

## 써볼 만한 도구

새 도구보다 기본값이 바뀐 날이었다. Claude Code 샌드박스는 저장된 로그인을 더 이상 읽지 않는다. Codex CLI는 `-c`를 폐기 예고했고, Claude의 Microsoft 365 쓰기 도구는 자동으로 켜진다. 새로 써볼 만한 것은 Claude API async tools와 Cloudflare 보안 감사 스킬 새 판이다.

### 1. (업그레이드 주의) Claude Code 2.1.341(`next`)과 Agent SDK 0.3.341: 샌드박스 명령이 기본으로 SSH·클라우드 로그인을 읽지 못한다 (공식, npm 18:20 UTC · GitHub 릴리스 20:25 UTC)

- **배포 상태:** 조사 시점 npm dist-tags는 `stable` 2.1.332, `latest` 2.1.337, `next` 2.1.341이다. Agent SDK는 `latest` 0.3.337, `next` 0.3.341이다.
- **자동화가 멈출 수 있는 변경(릴리스 원문):**
  - "Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default". 하나만 허용하려면 `sandbox.filesystem.allowRead`, 전부 허용하려면 `sandbox.credentials.preset`을 `"none"`으로 둔다. 샌드박스 안에서 SSH로 `git push`하거나 클라우드 CLI를 돌리던 작업이 막힐 수 있다.
  - Claude Desktop 관리자는 접근을 유지하려면 관리 설정에 `sandbox.credentials.preset`을 `"none"`으로 넣어야 한다. 원문은 `parentSettingsBehavior: "merge"` 없이 넣으면 그 설정 하나로 샌드박스가 꺼진다고 경고한다.
  - "Changed `claude -p` to stop before continuing another account's or API key's session" (단계적 적용). 계속하려면 `--allow-account-switch`나 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1`을 쓴다.
  - 대화상자 키 안내가 소문자로 바뀌었다(`enter to confirm`). 이 문구를 찾는 스크립트는 고쳐야 한다.
- **좋아진 점:** 짧게 사는 토큰이 필요한 게이트웨이용 `customHeadersHelper`가 생겼다. "Fixed Vertex requests being refused since 2.1.340"로 직전 판의 회귀도 고쳤다.
- **Agent SDK 0.3.341:** "Changed `plugin_errors` in the init message to also list managed plugins that are missing … so a check on it can newly fail". 직전 판에서 예고한 MCP SDK v2 교체는 이번 판에 없다.
- [Claude Code v2.1.341](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) · [Agent SDK v0.3.341](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.341)

### 2. (새 기능) Claude API async tools: 오래 걸리는 도구는 "running"으로 먼저 답하고 결과는 나중에 보낸다. SDK 새 판은 스트림 유휴 타임아웃을 5분으로 줄였다 (공식, 플랫폼 릴리스 노트 12-09 · SDK 18:49 UTC)

- **무엇인가:** 릴리스 노트 원문은 "Your application can now answer a slow tool call right away with a `tool_result` block whose `status` is `"running"`"이다. Claude는 다른 일을 계속하고, 할 일이 없으면 새 wait 도구를 불러 결과를 기다린다. Messages API에서는 정식이고, Managed Agents에서는 베타(`async_tools: {"type": "enabled"}`)다.
- **추천 이유:** 테스트·빌드처럼 몇 분 걸리는 도구가 도는 동안에도 에이전트가 다른 도구를 부르고 사용자에게 답할 수 있다.
- **함정:**
  - 문서 원문: "The API keeps no connection open during a wait, measures no timeout, and doesn't report which calls are running." 실행 중인 호출의 추적은 앱이 맡는다.
  - 지원 표에는 Claude API, Google Cloud 두 형태, Microsoft Foundry가 있고 Amazon Bedrock은 없다.
  - 보안 문서 원문: "While a call is running, text in another tool's output can look like that call's result, and Claude sometimes treats it as the real result. The API can't prevent this, so plan for it." 결제·배포 같은 위험한 단계는 앱 코드에서 따로 막아야 한다.
  - Managed Agents 커스텀 도구에 권한 정책(`auto`/`always_ask`)이 생겼다. 정책이 없는 도구는 응답에 `always_allow`로 나오니 다음 `ant apply` 전에 `ant`를 올리라고 했다.
- **SDK(anthropic Python 2.19.0, TypeScript 1.19.0, CLI `ant` 2.18.0):** Python 원문 "a stream that sends nothing for 5 minutes now raises `anthropic.APITimeoutError`. It used to take 10 minutes." TypeScript는 `streamIdleTimeout`으로 바꾸거나 `null`로 끌 수 있다. 출력 전에 오래 생각하는 긴 스트림이 끊길 수 있다. 같은 판에 "cryptanalysis refusal category"가 추가됐다(직전 판 이용 정책 변경과 연결된다).
- 같은 날 플랫폼 노트에는 IP 허용 목록 Admin API(베타), Security posture 정식, 자체 호스팅 Managed Agents의 에이전트 일시 정지와 워크로드 권한 부여(WAG, 베타)가 함께 올라왔다.
- [플랫폼 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview) · [async tools 문서](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) · [안전하게 다루기](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely) · [Python SDK v2.19.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.19.0) · [TypeScript SDK v1.19.0](https://github.com/anthropics/anthropic-sdk-typescript/releases/tag/sdk-v1.19.0)

### 3. (관리자 함정) Claude: Microsoft 365 커넥터 쓰기 도구가 차례로 켜진다. 아티팩트 공유 페이지 Explore는 베타로 나왔다 (공식, 변경 로그 12-09 · TechCrunch 19:00 UTC)

- **M365 쓰기 도구:** 대상은 11-09 이전에 커넥터를 추가한 Team·Enterprise 조직이다. 원문 "If a tool is set to Always allow, Claude may use it without asking anyone first". 관리자가 저장하는 순간 막지 않은 도구가 켜지고, 멤버가 예전에 고른 Always allow가 살아날 수 있다. 원치 않으면 Connectors 설정에서 미리 Block한다.
- **Explore(베타, 웹·데스크톱):** 동료의 아티팩트를 찾아 자기 판으로 만들 수 있다. 원문 "When a coworker makes their own version of your artifact, their version may include your artifact's files and any saved data that coworker can see." Team은 기본으로 켜지고, Enterprise는 소유자가 켜야 한다. 공개 Explore 페이지도 있지만 EU·영국에서는 쓸 수 없다.
- [M365 쓰기 도구](https://claude.com/changelog/microsoft-365-write-tools-turning-on) · [Explore 베타](https://claude.com/changelog/explore-is-now-in-beta) · [TechCrunch](https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/)

### 4. (업그레이드 주의) Codex CLI 0.175.0: `-c`/`--config`를 폐기 예고하고 `codex cloud`·`codex apply`를 없앴다 (공식, GitHub 01:53 UTC)

- **릴리스 원문:** "Deprecated `-c` and `--config` and restricted them to legacy configuration keys", "Removed the legacy `codex cloud` and `codex apply` commands". 대신 `codex exec --cloud`를 쓴다. `-c key=value`로 설정을 넘기던 스크립트와 CI를 점검해야 한다.
- **새 기능:** "Agent Plugins can now declare hooks in `plugin.json`" (기존 훅 승인 흐름을 따른다).
- **Codex CLI의 Dots는 아직 아니다:** TestingCatalog(15:37 UTC)가 보도한 Dots 지원은 개발 중인 기능 플래그(`features.tui_dots`)다. 0.175.0 릴리스 본문에는 없고, 기사도 "OpenAI has not announced Dots in the Codex CLI"라고 적었다.
- [Codex rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0) · [TestingCatalog](https://www.testingcatalog.com/openai-preparing-to-release-dots-support-for-codex-cli/)

### 5. (써볼 만한 스킬) Cloudflare security-audit-skill 새 판: 쓰던 코딩 에이전트에 넣어 쓰는 보안 감사 스킬 (공식, 블로그 20:27 UTC)

- **무엇인가:** Claude Code, Codex, OpenCode 등 하위 에이전트를 지원하는 하네스에 넣으면 코드베이스 보안 감사를 돌린다. 블로그 원문 "It doesn't need access to a special cyber model". 비용은 블로그 기준 "about $15 to $100 in model spend"이고, README는 중간 크기 저장소를 "about 1-2.5 hours and $17-51 at effort `medium`"으로 적었다.
- **추천 이유:** 특별한 보안 모델 없이 이미 쓰는 프런티어 모델로 돈다. 저장소 별이 8만 개를 넘었다.
- **한계:** README 원문 "Findings are strong leads from reading the code, not proof: the default audit runs no code." 같은 판도 실행마다 다른 결함을 찾는다. Node.js 18 이상과 git이 필요하다.
- **사용법:** `skills/security-audit`를 하네스의 skills 디렉터리에 복사하고 "security audit this codebase"라고 요청한다.
- [Cloudflare 블로그](https://blog.cloudflare.com/new-security-audit-skill/) · [GitHub](https://github.com/cloudflare/security-audit-skill)

### 6. (보안 업그레이드) pydantic-ai 2.80.0과 Coder: 에이전트 브라우저의 내부망 우회, 작업 공간 터미널 명령 실행 (공식, 권고 01:31~16:50 UTC)

- **pydantic-ai:** 창 안 권고 4건(high 1, medium 3). high인 GHSA-7rc6-jpf2-2wcw 원문은 "`PlaywrightBrowser` and `CDPBrowser` let a page reach private addresses that the egress policy refuses"다. 리디렉트·워커 등으로 송신 정책을 우회한다. medium 중에는 클라이언트가 보낸 파일 URL을 공급자가 앱 자격 증명으로 읽는 문제(Gemini Files·GCS)가 있다. 사용자가 대화 기록을 제출하는 UI 어댑터를 쓰는 앱이 해당한다. 0.80.0 이상(하네스)·2.80.0으로 올린다.
- **Coder:** 창 안 권고 5건(high 3). 원문 "Crafted dashboard link could run an attacker's command in another user's workspace terminal without confirmation", "`coder config-ssh` let deployments set SSH options that run local commands", "Workspace app proxy forwarded the caller's session token to the app". 에이전트 작업 공간으로 Coder를 쓰면 2.40.1·2.39.6·2.38.12·2.34.23 중 해당 줄로 올린다.
- [pydantic-ai 권고](https://github.com/pydantic/pydantic-ai/security/advisories/GHSA-7rc6-jpf2-2wcw) · [Coder 권고 목록](https://github.com/coder/coder/security/advisories)

### 7. 짧게

- **FastMCP 4.2.8(17:33 UTC, 동작 변경):** 인증을 켠 프록시가 클라이언트 토큰을 백엔드로 넘기던 동작을 멈췄다. 원문 "which the MCP spec forbids. It now drops the header when its own auth accepted the request". 토큰 통과에 기대던 프록시는 올리면 백엔드가 401을 낸다. 백엔드 자격 증명은 `headers=`나 `auth=`로 따로 준다. [릴리스](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.8)
- **Google Gemini agent 플러그인·커넥터(14:30 UTC):** 원문 "20+ validated hero plugins alongside day-one support for 300+ Model Context Protocol (MCP) connectors". 플러그인은 사용자 OAuth 권한을 그대로 물려받는다. 티켓 수정·가격 변경 같은 동작의 승인 게이트는 관리자가 켜야 한다(원문 "Admins have the option to configure approval gates"). 제품 출시는 모델 소식 1번에 정리했다. [Google Cloud 블로그](https://cloud.google.com/blog/topics/partners/introducing-partner-plugins/)
- **google/anneal(HN 738점):** Rust 프로그램을 Lean 4로 형식 검증한다. `cargo anneal skill`로 코딩 에이전트용 SKILL.md를 만든다. README 원문 "Anneal is alpha quality software in rapid development." [GitHub](https://github.com/google/anneal) · [HN](https://news.ycombinator.com/item?id=50818064)
- **RawTrail(Help Net Security 07:00 UTC 보도):** macOS Endpoint Security로 Claude Code 세션이 실제로 띄운 프로세스·파일·네트워크를 기록하고, SSH 키·클라우드 자격 증명 읽기를 경보하거나 막는다. Apple Silicon·macOS 26 이상, MIT. 최신 판은 12-01이라 새로 나온 것은 보도다. [GitHub](https://github.com/RawTrail/RawTrail)
- **Zed GPUI 독립 저장소(HN 89점):** Zed의 UI 프레임워크가 별도 저장소가 됐다. 원문 "The repository includes an AGENTS.md and a set of skills for coding agents". [Zed 블로그](https://zed.dev/blog/gpui-own-repository)
- **업그레이드 노트 몇 개:** OpenCode 2.5.0은 `plugin.use` 정책이 엄격해져 와일드카드가 더는 "Git or URL sources"에 맞지 않는다. Mistral Vibe 3.2.2는 CLI 로그인을 장기 API 키 대신 OIDC로 바꿨다. VS Code 1.150.0은 실험 설정으로 BYOK 키를 원격 에이전트 호스트에 넘기며("Agent hosts keep your keys in memory only"), Local 하네스를 2027년 2월에 없앤다고 예고했다. [OpenCode v2.5.0](https://github.com/anomalyco/opencode/releases/tag/v2.5.0) · [Mistral Vibe v3.2.2](https://github.com/mistralai/mistral-vibe/releases/tag/v3.2.2) · [VS Code 1.150](https://code.visualstudio.com/updates/v1_150)

## 주목할 점

- **에이전트 플랫폼이 모델을 고르는 쪽으로 간다.** Google은 자사 에이전트 안에서 Claude와 OpenAI 모델을 고르게 했고, 개인 구독을 타사 코딩 에이전트에 열었다. 반대로 영국 CMA는 Meta가 WhatsApp에서 경쟁 에이전트를 막은 것을 조사한다. 앞으로 경쟁은 "누구의 모델이 더 좋은가"보다 "누구의 플랫폼이 에이전트를 받아들이는가"에서 벌어질 가능성이 크다.
- **AI 보안 연구의 결과가 빠르게 공격 도구가 된다.** NemesIIS는 패치 공개 하루 만에 대량 공격으로 번졌고, 기술 세부도 앞당겨 공개됐다. AI 가드레일 제품(F5)과 에이전트 샌드박스(gVisor)도 뚫렸다. 패치 속도만큼 침해 흔적 점검과 비밀 교체 절차가 중요해졌다.
- **다가오는 일정:**
  - 이번 주: **Exchange CVE-2026-145693 KEV 기한(12-10, 패치 없음)**, **Huang 하원 정보위 비공개 청문회(12-10)**, Val Town 읽기 전용(12-10), Samba 보안 릴리스(12-10), **Anthropic의 METR 무삭제본 비공개 제출 기한(12-11)**, OpenAI `gpt-5`·`o3` 계열 종료(12-11), **ChatGPT 커스텀 GPT 은퇴(12-11)**, Pipedream Connect 복구 목표(12-11 17:00 PST), Anthropic Russell 지수 편입(12-11 장 마감 후), **NemesIIS 연방 기관 패치 기한(12-12)**, **Gemini agent에 OpenAI 모델 프리뷰(다음 주)**.
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), Gemini API Lyria RealTime 종료(12-15, 대체재 없음), Muse Ember 1.1 무료 기간 종료(12-15), OpenAI 셀프서브 파인튜닝 신규 작업 마감(12-15), P-256 CA 발급 90일 인증서가 Chrome·Edge 기한을 넘기기 시작(12-15), Gemini 4 Argon → Carbon 자동 라우팅(12-15), Claude Desktop이 Gateway 설정 4개를 더 받지 않음(12-17), Lutnick 상원 청문회·Acronis KEV 기한(12-17), **Anthropic Nasdaq-100 편입(12-21)**, F5 AI Guardrails KEV 기한(12-23), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Gemini 3.8 Flash 도입가 종료(01-01), Zapier MCP 무료 종료(01-05), **Google AI Ultra 타사 코딩 에이전트 파일럿 종료(01-09)**, **Amodei·Mann의 음악 출판사 수정 소장 답변 기한(01-11)**, Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), VS Code Local 하네스 제거(2027년 2월), OpenAI 첫 Community Safety Report(2027년 초), Chrome·Edge P-256 CA 불신(2027-03-15), Microsoft가 요구한 미국 AI 안전법 처리 목표·OpenAI·Anthropic 자사 시스템 PQC 이전 목표(2027년 상반기).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Washington Post(CIA)는 첫 문단만 읽었다. Business Insider("수학자들이 Anthropic 암호 금지에 불만")는 원문 URL을 얻지 못해 싣지 않았다. Reuters(Nvidia 유출), Bloomberg, The Information, The Atlantic은 유료벽이나 차단으로 읽지 못했다.
  - 음악 출판사 수정 소장은 TorrentFreak 보도로만 대조했다. 소장 PDF는 텍스트를 뽑지 못했고 CourtListener는 인증이 필요했다.
  - The Hacker News 본문은 Cloudflare로 막혀 RSS와 변환본으로 읽었다. BleepingComputer, SecurityWeek, MSRC, Microsoft 보안 블로그는 빈 응답이었다. Google News 링크 디코더가 조사 후반에 막혔다.
- **시각이 날짜만 있거나 추정인 원문:** Claude 변경 로그·플랫폼 릴리스 노트(Explore, M365, Security Center, async tools), ChatGPT 릴리스 노트, OpenAI 세 글(RSS 날짜만 신뢰), Anthropic Alignment 블로그, Soghoian 글과 Searchlight 분석(HN 게시 시각으로 대신함), Zed 블로그, Theta 발표.
- **수치·기사 갱신:** The Register NemesIIS 기사는 창 직후(23:11 UTC)에 Huntress 수치를 21:00 UTC 기준으로 고쳤다. 본문 수치는 갱신된 판 기준이다.
- **확인하지 못한 것:**
  - HashiCorp HCP Terraform 침해의 고객 영향과 CI 침해와의 관계, Anthropic의 토렌트 소장에 대한 입장, CIA 정보 공유 참여 기업, HN 제목의 "1450 qubits" 출처, NERFAudit 원 저장소.
  - 재현하지 않은 것: 모든 벤치마크·시뮬레이션 결과와 취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. 권고·GHSA·CVE·KEV 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 54개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록(약 790줄)은 제목으로 걸렀다.
  - 전역 GHSA unreviewed 590건은 AI 키워드로, malware 19건은 이름 패턴으로만 걸렀다.
  - Gemini 앱·AI Studio 변경 로그, Alizila, Moonshot AI·DeepSeek 공식 채널, 한국 랩, Chrome·Firefox·Ivanti·SAP 12월 보안 공지는 깊게 보지 못했다.
  - 도구 릴리스는 GitHub 저장소 142개, npm 28개, PyPI 32개 패키지를 직접 조회했다.
