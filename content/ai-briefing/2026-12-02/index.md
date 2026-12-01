---
title: "2026-12-02 AI 브리핑"
date: 2026-12-02T08:00:00+09:00
tags: [ai-briefing, amazon, aws, gemini, security]
description: "Amazon이 1.1T 오픈 웨이트 모델 Ergo를 내며 대형 재판매 사업자에게만 별도 계약을 요구했고, Gemini 2.5 Pro·Flash 요청은 오늘부터 다른 모델로 라우팅되며, CISA는 에이전트형 공격 도구 경보를 냈다."
---

> 조사 범위: 2026-12-01 08:00 ~ 2026-12-02 08:00 KST(2026-11-30 23:00 ~ 12-01 23:00 UTC, 미국 월요일(사이버먼데이) 15:00 ~ 화요일 15:00 PST). 직전 브리핑(12-01 판)의 조사 창 종료 시각부터 24시간이다. AWS re:Invent 기조연설(12-01 16:30 UTC)이 창 안에 있었다. arXiv 월요일 공지(12-01 01:00 UTC)는 창 안이고 화요일 공지는 창 밖이다. 시각은 기사 `article:published_time`·JSON-LD `datePublished`, RSS `pubDate`, GitHub `published_at`·PR 병합 시각, npm·PyPI 게시 시각, CVE 레코드 `datePublished`, SEC `acceptanceDateTime`, X 게시 시각(fxtwitter·스노우플레이크 ID), 상태 페이지 API, 저장소·전역 GHSA `published_at`, CISA KEV JSON, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점(12-01 23시대 UTC) 값이다.

## 오늘의 핵심 요약

- **Amazon이 첫 오픈 웨이트 모델 Ergo(총 1.1T·활성 55B)를 Hugging Face와 Bedrock에 동시에 냈다.** Bedrock 가격은 100만 토큰당 입력 $1, 출력 $3이다. 회사 안에서 쓰는 데는 제한이 거의 없지만, 매출 2천만 달러를 넘는 추론 재판매 사업자는 Amazon과 따로 계약해야 한다. 같은 re:Invent에서 Claude Managed Agents와 OpenAI 사이버 모델도 Bedrock에 올랐다.
- **오늘부터 청구서와 응답 모델이 바뀐다.** Gemini 4 Carbon·Argon은 정가(입력 $4, 출력 $20)가 됐다. `gemini-2.5-pro`와 `gemini-2.5-flash` 요청은 오류 없이 각각 `gemini-3.8-flash`, `gemini-3.5-flash-lite`가 답한다. Claude Code 2.1.334는 1M 모델의 자동 압축 기준을 약 400K로 내렸다.
- **AI를 쓴 공격이 정부 문서에 올랐다.** CISA는 ARTEX 같은 "에이전트형 공격 프레임워크"가 연방·지방 정부와 기반 시설 침해에 쓰였다고 경보를 냈다. 캐나다도 AI 도구를 쓴 침해를 공개했다. 영국 AISI는 GPT-6 Astra가 5개월 걸려 만든 사이버 레인지를 첫 사용에 풀었다고 밝혔다. 격자 암호 건은 Cloudflare·영국 NCSC가 "PQC 전환 권고는 그대로"라고 정리했다.

## 모델 소식

AWS re:Invent 기조연설(12-01 16:30 UTC)이 창 안에 있었다. 가장 큰 소식은 Amazon의 첫 오픈 웨이트 모델이다. Gemini 4 정가와 2.5 계열 자동 라우팅은 오늘부터 청구서에 반영된다.

### 1. Amazon이 첫 오픈 웨이트 모델 Ergo를 냈다. 총 1.1T·활성 55B MoE이고, 매출이 큰 추론 재판매 사업자는 별도 계약이 필요하다 (공식, 17:45 UTC · HN 744점)

- **규모·가격(발표문 원문):** "the model has 1.1 trillion parameters in total but uses only 55 billion of them for each token". 컨텍스트는 1M, 최대 출력은 128K다. Bedrock 가격은 원문 "It costs $1 per million input tokens and $3 per million output tokens"이고, 속도는 원문 "Ergo runs at over 400 output tokens per second on Amazon Bedrock, where it is served on AWS Trainium3"다. 더 빠른 Turbo mode는 원문 "Turbo mode is available in limited preview, and its pricing will be announced later"다.
- **성능 주장:** 원문 "It ranks first among U.S. open-weights models on all seven coding benchmarks we report". 표의 DeepSWE는 74.2로 Opus 5.5(71.3)보다 높고 Kimi K3.1 Pro(77.9)보다 낮다. 자사 FMR-Bench AI SWE는 65.4로 Opus 5.5(85.3), GPT-6 Astra(80.8)와 차이가 크다. 수치 대부분은 Amazon이 직접 돌린 값이다.
- **배포:** Hugging Face `Amazon-FMR/Ergo`(MXFP4)와 MXFP8·BF16 판이 올라왔다. 저장소는 11-23~11-30에 만들어 두었다가 창 안에 연 것이다. Bedrock(What's New 16:00 UTC)과 OpenRouter `amazon/ergo-1.0`(17:50 UTC)에서도 바로 쓸 수 있다.
- **라이선스 함정(원문):** "If Licensee or any of its affiliates operates a Model as a Service business (defined below), and the aggregate gross revenue of Licensee and its affiliates exceeds US$20,000,000 … Licensee must enter into a separate written agreement with Amazon before offering the Model". 사내 사용과 연구는 예외다(원문 "This Section 3 does not apply to (a) Licensee's internal use"). 학습 데이터를 복원하려는 시도도 금지했다.
- **왜 중요한가:** 미국 대형 클라우드가 1T급 가중치를 처음 풀었다. 회사 안에서 쓰는 데는 제한이 거의 없다. 다만 추론 API를 파는 큰 업체는 Amazon과 따로 계약해야 해서, 외부 제공자 가격 경쟁은 제한될 수 있다.

[Amazon 발표](https://www.aboutamazon.com/amazon-ergo) · [Hugging Face](https://huggingface.co/Amazon-FMR/Ergo) · [라이선스](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) · [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) · [The Decoder](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/) · [HN](https://news.ycombinator.com/item?id=50718402)

### 2. re:Invent의 랩 발표: OpenAI 사이버 모델이 Bedrock에 올랐고, Claude Managed Agents가 Bedrock 베타로 나왔다 (공식, 12-01)

- **OpenAI(RSS 16:30 UTC):** 원문 "Eligible AWS customers can now access GPT‑6 Cyber through Daybreak Red and GPT‑6 Sol and GPT‑6 Luna through Daybreak Blue". 원문 "GPT‑6.2 Cyber is coming soon to Bedrock". 필수 서비스 업종 고객에게는 원문 "up to $25 million in OpenAI-funded AWS credits"를 주고, 고객당 $50,000이며 원문 "Credits expire March 31, 2027"이다. 원문 "Amazon Bedrock Managed Agents for OpenAI is available in public preview".
- **Anthropic:** Platform 릴리스 노트 원문 "We’ve launched Claude Managed Agents in beta on Amazon Bedrock. AWS operates it and bills your usage, and AWS IAM controls access." AWS What's New는 같은 기능을 "preview"로 적었다. 요금·SDK 대응은 도구 3번에 정리했다.
- **미확인: Claude 온프레미스.** TechCrunch가 14:00 UTC에 "AWS AI Factories로 Claude를 고객 데이터센터에서 처음 돌린다"고 보도했다. 그러나 조사 시점(23시 UTC)에 같은 URL은 "Page not found"다. AWS 뉴스 정리와 What's New에도 해당 항목이 없다. 1차 자료가 없어 미확인으로 둔다.
- **왜 중요한가:** AWS 고객은 계약과 IAM을 바꾸지 않고 두 랩의 에이전트 런타임을 쓸 수 있게 됐다. 보안 쪽 고객은 크레딧 기한(2027-03-31)을 확인한다.

[OpenAI 글](https://openai.com/index/openai-aws-reinvent-2026/) · [AWS What's New(OpenAI)](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/) · [Claude Platform 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview) · [AWS What's New(Claude)](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) · [AWS re:Invent 정리](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)

### 3. Gemini API: Gemini 4 Carbon·Argon이 정가가 됐고, `gemini-2.5-pro`·`gemini-2.5-flash` 요청은 오늘부터 다른 모델이 답한다 (공식, 12-01)

- **정가(변경 로그 원문):** "The introductory pricing period for Gemini 4 Carbon (`gemini-4-carbon`) and Gemini 4 Argon (`gemini-4-argon`) ended on November 30, 2026. Standard paid-tier rates are now $4.00 per 1M input tokens, $20.00 per 1M output tokens". 가격 페이지의 도입가 문구도 사라졌다.
- **자동 라우팅 실행(11-04 판에서 예고를 다뤘다):** 원문 "Effective December 1, 2026, API requests to `gemini-2.5-pro` automatically route to `gemini-3.8-flash` at Gemini 3.8 Flash rates." `gemini-2.5-flash`는 `gemini-3.5-flash-lite`로 간다. 원문 "`gemini-2.5-flash-lite` is not deprecated and remains available through the API."
- **함정:** 호출은 오류 없이 성공하지만 응답하는 모델이 바뀐다. 평가 기준선이나 재현성이 필요한 파이프라인은 결과를 다시 비교한다. 12-03에는 `gemini-omni-1.1-flash`도 1.2로 라우팅된다.

[Gemini API 변경 로그](https://ai.google.dev/gemini-api/docs/changelog) · [가격](https://ai.google.dev/gemini-api/docs/pricing)

### 4. 영국 AISI: GPT-6 Astra와 6.2 Astra가 AISI의 가장 어려운 사이버 레인지를 처음 시도에 풀었다. 가장 싼 풀이는 약 $50였다 (공식, 12-01)

- **결과(원문):** "GPT-6 Astra and GPT-6.2 Astra solved it in every completed run, while GPT-5.6 Sol did not solve it in any attempt." 원문 "6.2 Astra’s fastest solve took 5 hours 18 minutes and cost an estimated $50. Its median cost per solve was $168, compared with $429 for GPT-6 Astra."
- **조건:** 원문 "These models were tested with their cyber safeguards disabled". 공개 배포판의 성능이 아니다.
- **평가가 못 따라간다:** 원문 "Zero Energy took 5 months to design". 그리고 원문 "At this rate of progress, new ranges may already be saturated by the time we have developed them." AISI는 이 결과가 OpenAI의 "Critical" 사이버 등급 판정을 뒷받침한다고 적었다.
- **왜 중요한가:** 정부 평가 기관이 "5개월 걸려 만든 시험이 첫 사용에 풀렸다"고 공개했다. 아래 기술 이슈 3번의 CISA 경보와 같은 날이다.

[AISI](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date) · [AISI RSI 입문서(11-30, 창 경계)](https://www.aisi.gov.uk/blog/technical-primer-how-ai-is-being-used-to-build-ai)

### 5. "Anthropic이 우리를 정지시켰다": 테스트 스위트가 증류로 오인돼 Opus 5.5 접근이 막혔다는 글에 Anthropic 직원이 조사 중이라고 답했다 (커뮤니티 + 직원 HN 댓글, HN 15:41 UTC · 429점)

- **무슨 일(블로그 원문):** 오류는 `model: "claude-opus-5-5" is suspended for this organization`이었다. 작성자 추정은 원문 "What they had flagged was our test suite."이고, 원문 "Those zero-retention routes are exactly where the flag landed and where the suspension landed"다. 작성자는 HN 댓글에서 원문 "We got suspended from using Opus 5.5 on all of them at the same time."이라고 덧붙였다. 모델 라우터 2개와 추론 제공자 6개 전부에서 막혔다는 뜻이다.
- **회사 반응:** Anthropic 직원 edwinarbus가 17:29 UTC에 원문 "Gerard — I work at Anthropic and we’re urgently digging into what happened now."라고 답했다. 17:53 UTC에는 원문 "I think there are some complications here around third-party gateways, and we don't have the full picture"라고 썼다. 창 안 복구 여부는 확인하지 못했다.
- **왜 중요한가:** 같은 프롬프트를 대량으로 반복하는 회귀 테스트가 증류 탐지에 걸릴 수 있다. 서드파티 게이트웨이와 무보존(ZDR) 경로로 Claude를 쓰는 팀은 연락 창구와 대체 모델을 미리 정해 둔다.

[블로그](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) · [HN](https://news.ycombinator.com/item?id=50716345)

### 6. NVIDIA: Nemotron 4는 예고만 했다(2027년 초). Huang은 하원 질의 모두발언에서 "개인적으로 심각한 실수를 했다"고 했다 (공식 + 매체보도)

- **Nemotron(보도자료):** 원문 "NVIDIA Nemotron 4 Super is expected to be available in early 2027". 원문 "NVIDIA Nemotron 3.5 Decision is planned for release mid-December." 지금 쓸 수 있는 새 모델은 원문 "NVIDIA CodonFM 5B is now available"뿐이다. Hugging Face, Microsoft, Scale AI 등이 참여하는 모델 위험 벤치마크도 발표했다.
- **하원 질의(The Verge 15:21 UTC 모두발언 전문):** 원문 "I made serious mistakes in my personal life". 칩 문제는 원문 "NVIDIA has not sold restricted chips to any customer it believed was diverting or would divert chips to China"와 원문 "Megaspeed did not divert chips to China, to the best of my knowledge"다. CNBC는 Huang이 Megaspeed 임원 Alice Huang을 원문 "a Chinese intelligence asset or spy"로 보지 않았다고 전했다.
- **왜 중요한가:** 오픈 모델 쪽은 당장 바뀌는 것이 없다. 칩 수출 통제는 12-03 상원 공개 청문회로 이어진다.

[NVIDIA 보도자료](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) · [The Verge](https://www.theverge.com/tech/1048093/nvidia-jensen-huang-opening-remarks-congress) · [CNBC](https://www.cnbc.com/2026/12/01/nvidia-jensen-huang-congress-china-testimony.html)

### 7. 짧게

- **Google DeepMind CellGemma(17:00 UTC, HN 152점):** 후보 치료제에 대한 세포 반응을 예측하는 오픈 모델이다. 원문 "By releasing CellGemma under an open Apache 2.0 license". [Google](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)
- **OpenAI 이미지 모델 3종 종료(12-01):** deprecations 문서에서 `gpt-image-1-mini`, `gpt-image-1.5`, `chatgpt-image-latest`가 지난 폐기 표로 옮겨졌다. 대체는 `gpt-image-2.6-sunburst`·`gpt-image-2.6-flare`다. 실제로 막힌 시각은 확인하지 못했다. [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations)
- **Claude for Apple Watch(앱 릴리스 노트 12-01):** 원문 "You can now have voice conversations with Claude from your Apple Watch." Enterprise 플랜은 기본으로 꺼져 있다. [Claude 앱 릴리스 노트](https://platform.claude.com/docs/en/release-notes/claude-apps)
- **ChatGPT 영화 검색(릴리스 노트 12-01):** 원문 "ChatGPT can now help you find movies playing nearby". 미국 Free·Go·Plus 대상이고 결제는 Fandango에서 한다. [ChatGPT 릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- **Cloudflare Clairic 할인 종료(창 경계):** 오픈 웨이트 공개 글은 11-18이고 12-01에 HN에 다시 올랐다(294점). 창 안에 걸리는 것은 가격이다. 원문 "On December 1, we’ll be ending the promotional discount for Clairic". 입력 100만 토큰당 $0.10에서 $0.24로 돌아간다. [Cloudflare](https://blog.cloudflare.com/open-clairic/)
- **(직전 판 3번 후속) Antigravity 약관:** flaviocopes 정리 글이 Varun Mohan의 X 글을 옮겼다. 원문 "violations of these terms would only impact AGY access with an appeal path for reenablement. This will have no impact on your broader Google account." X 원문은 찾지 못해 2차 인용이다. [flaviocopes](https://flaviocopes.com/google-ai-account-bans/)
- **Anthropic CFO 주식 매도(SEC Form 4, 접수 12-01 21:30 UTC):** Krishna Rao가 11-27에 옵션 830,000주를 행사하고 같은 날 830,000주를 가중평균 $90.00·$91.87에 팔았다. [SEC](https://www.sec.gov/Archives/edgar/data/2130357/000215800226000003/form4-12012026_091245.xml)
- **장애:** Claude는 창 안 새 장애가 없다. OpenAI는 3건이다. 그중 ChatGPT 대화와 Codex 스레드 오류(14:43~15:18 UTC)는 원문 "Users are experiencing errors starting and continuing ChatGPT conversations across plans, as well as creating and resuming Codex threads."다. [OpenAI 상태](https://status.openai.com/)
- **매체 보도만 있음:** Meta Muse Charm $299 판매 시작(CNBC), OpenAI 200억 달러 투자 유치 난항(FT 보도, The Decoder 전재), Google 검색을 개인 AI 에이전트로 바꾸는 계획(The Verge·The Decoder). 1차 자료는 확인하지 못했다.
- **재게시라 뺐다:** HN의 "GPT-6 Astra sabotages AI safety efforts"(89점)는 11-04 게시 보고서다(11-06 판에서 다뤘다). "Claude가 보안 카메라 코드의 인종·나이 묘사를 막는다" X 글은 11-29 게시라 창 밖이다.
- **직전 판 후속 중 진전 없음:** Anthropic이 일반 출시를 보류한 모델의 정체(새 공식 글 없음), OpenAI 초지능 한계 글, Claude·OpenAI 모델 은퇴 일정 문서(변경 없음), KT 믿:음 K 3.0 Pro, Character.AI 경매, METR 무삭제본(12-04 기한).

## 기술 이슈

### 1. (직전 판 1번 후속) 격자 암호 발표 다음 날: Cloudflare와 영국 NCSC는 "PQC 전환 권고는 그대로"라고 했다. Ben Recht는 엠바고가 공포만 키웠다고 비판했고, 공개된 Lean 증명에는 외부 개선안과 불만이 함께 올라왔다 (공식 + 커뮤니티)

- **Cloudflare(01:04 UTC, HN 226점):** 원문 "This research is purely theoretical, and does not impact the security of deployed cryptosystems." 공격에 필요한 장비는 원문 "a quantum computer of humongous size, with at least billions of logical quantum bits (qubits) for a straightforward implementation"이다. 원문 "It isn't even really quasi-polynomial, but exponential, when scaling up the security level of ML-KEM and ML-DSA." 현황도 적었다. 원문 "73% of human traffic to Cloudflare is post-quantum encrypted."
- **영국 NCSC(12-01):** CTO Ollie Whitehouse 성명이다. RSS 요약 원문은 "its advice to organisations preparing for the transition to post-quantum cryptography remains unchanged"다. 본문 페이지는 렌더링되지 않아 요약만 읽었다.
- **Ben Recht "Cryptopocalypse"(15:29 UTC, HN 420점):** 원문 "Knowing what we know now, there was absolutely no need to embargo these results." 원문 "Instead, Anthropic and their cryptographer friends let the rumors run amok, causing unnecessary panic." 결과 자체는 원문 "This is a total nothing result."라고 평했다.
- **The Verge(21:07 UTC):** CIRG 구성원 Chris Peikert의 말을 전했다. ML-KEM 보안 수준을 올려도 원문 "the security they would gain is less than we would have previously expected"이고, 실제 파라미터에 필요한 수는 원문 "vastly larger than the number of atoms in a galaxy or even many galaxies"다. 같은 기사는 원문 "Anthropic shares were up 40 percent from last Wednesday, before the papers were released"라고 썼다.
- **Lean 형식화 쪽(`anthropics/formal-math`, 창 안 커밋 0건):**
  - 이슈 #70(13:45 UTC): 외부 기여자가 같은 Lean 버전에서 상계 지수를 rank^8에서 rank^4로 좁혔다고 올렸다. 아직 검토되지 않았다.
  - 이슈 #71(18:17 UTC): 원문 "There is, quite literally, 0 way to determine the logic & reasoning that was done / potentially done by the LLM agent used for these formalizations." 원문 "I humbly ask that Anthropic stop dumping 100's of thousands of lines of lean formalizations into the lap of the public".
  - 사람이 논문 전체를 검증했다는 발표는 아직 없다.
- **여전히 못 찾은 것:** CIRG 각주가 언급한 "OpenAI ETH 반증을 이용한 구조 격자 고전 공격"의 원 논문. NIST·NSA·BSI의 창 안 공식 성명.
- **할 일:** 바뀐 것이 없다. PQC 전환을 계속하고, 고를 수 있으면 높은 보안 수준(ML-KEM-1024 등)을 쓴다는 직전 판 권고가 그대로다.

[Cloudflare](https://blog.cloudflare.com/pq-is-still-safe/) · [NCSC](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) · [Ben Recht](https://www.argmin.net/p/cryptopocalypse) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1048360/anthropic-seemed-poised-to-end-privacy-then-its-research-dropped) · [formal-math #70](https://github.com/anthropics/formal-math/issues/70) · [#71](https://github.com/anthropics/formal-math/issues/71) · [HN(Cloudflare)](https://news.ycombinator.com/item?id=50709585) · [HN(Recht)](https://news.ycombinator.com/item?id=50716305)

### 2. OpenSSL 4.1.1·4.0.4·3.5.10: 새로 공개된 CVE 4건 중 2건을 "Anthropic's OSS Scanner"가 찾았다. Moderate 3건은 4.x의 ECH·ASN.1 문제다 (공식, 14:14~14:29 UTC)

- **12-01 공개 4건(취약점 페이지에서 직접 셈):**
  - CVE-2026-120665(Moderate): ECH 서버 이름 검증 우회. 원문 "An attacker who can forge DNS responses to a client can impersonate any server the client connects to using ECH." 원문 "Only TLS clients that are configured to use ECH are affected." 발견자 첫머리가 "Anthropic's OSS Scanner"이고 Aisle Research 연구자도 함께 올랐다.
  - CVE-2026-123780(Moderate): ECH transcript 버퍼가 끝없이 커지는 문제. 발견자에 "Anthropic's OSS Scanner"가 있다.
  - CVE-2026-120667(Moderate): ASN.1 재인코딩 힙 오버플로. 4.x만 해당한다.
  - CVE-2026-120666(Low): AES-SIV가 평문 뒤에 넣은 AAD를 무시한다. 3.0부터 4.1까지 모두 해당한다.
- **함정:** 릴리스 본문에는 CVE가 13~16건 적혀 있다. 대부분은 11월에 이미 공개된 Low다. 3.5.10 본문 원문은 "The most severe CVE fixed in this release is Low."다. ECH는 4.0부터 들어간 기능이라 3.x 사용자는 Moderate 3건과 무관하다.
- **할 일:** 4.x에서 ECH를 켠 클라이언트·서버는 4.1.1·4.0.4로 올린다. 3.x는 배포판 정기 업데이트를 따라가면 된다.

[OpenSSL 취약점 목록](https://openssl-library.org/news/vulnerabilities/index.html) · [4.1.1 릴리스](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1) · [3.5.10 릴리스](https://github.com/openssl/openssl/releases/tag/openssl-3.5.10) · [oss-security](https://seclists.org/oss-sec/2026/q4/952)

### 3. CISA가 "에이전트형 공격 프레임워크" 경보를 냈다. 같은 날 캐나다 정부도 AI 도구를 쓴 침해를 공개했다 (공식 + 매체보도)

- **CISA 경보(URL 날짜 11-30, 첫 보도 BleepingComputer 12-01 10:47 UTC):** 원문 "CISA has observed cyber threat actors using agentic offensive frameworks (AOFs), such as ARTEX, Cairn, PentAGI, HexStrike, and Cyber Strike AI, to increase the speed and scale of intrusions". 피해 범위는 원문 "numerous incidents involving AOFs in the United States across Federal Civilian Executive Branch (FCEB) agencies; state, local, tribal, and territorial (SLTT) governments; and critical infrastructure organizations"다. 동시에 원문 "AOFs do not change the tactics, techniques, and procedures (TTPs) cyber threat actors use or the vulnerabilities they target."라고 했다. 권고는 노출 축소, 패치, 피싱에 강한 MFA, 최소 권한, 망 분리, 대량 활동 탐지다. 캐나다 사이버센터가 공동으로 썼다.
- **캐나다 수출허가 시스템(NEXCOL) 침해(Anand 장관 X 02:41 UTC, THN 06:26 UTC):** THN이 옮긴 정부 발표 원문은 "appears to be the result of malicious cyber threat actors using AI-enabled tools"다. 원문 "The government has not said whether any information was accessed or stolen". 영국 정부도 같은 날 복지 시스템 장애를 AI 보조 공격 탓으로 돌렸다(DWP 장애 자체는 11-28 판).
- **왜 중요한가:** CISA는 "공격 기법은 같고 속도와 규모가 달라졌다"고 본다. 새 방어 제품보다 패치 속도와 노출 축소가 먼저라는 뜻이다. 모델 소식 4번의 AISI 사이버 레인지 결과와 같은 흐름이다.

[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) · [The Register](https://www.theregister.com/security/2026/12/01/cisa-warns-of-numerous-ai-attacks-on-us-government-critical-infrastructure-systems/5313752) · [THN(캐나다)](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html) · [Anand X](https://x.com/AnitaAnandMP/status/2127593927578714204) · [The Register(영국)](https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605)

### 4. Hugging Face Spaces 3,501개와 GitHub 저장소 1,559개가 가짜 게임 치트로 정보 탈취 악성코드를 퍼뜨렸다 (벤더 연구, THN 12:36 UTC)

- **규모(THN 원문):** "JFrog said today it identified 3,501 Hugging Face Spaces, the AI platform's hosted app pages, linked to 1,559 GitHub repositories". 서로 별을 주고받아 원문 "traded around 340,000 GitHub stars among themselves"라고 했다. 피해 규모는 원문 "No victim count is established."다.
- **수법:** 사용자가 Win+R 창에 명령을 붙여 넣게 하는 ClickFix 방식이다. C2 주소는 이더리움 스마트 계약에서 읽는다.
- **왜 중요한가:** HF Spaces가 모델 배포처를 넘어 악성코드 미끼 호스팅에 쓰이고 있다. 별 수와 Space 수는 신뢰 신호가 아니다. JFrog 원문은 직접 읽지 않았고 수치는 THN 기준이다.

[THN](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html) · [JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)

### 5. 전역 GHSA(직접 셈): reviewed 66건 중 64건이 늦은 미러다. unreviewed에는 AI 코딩 도구 권고가 여럿 있다 (공식 GHSA)

- **reviewed 66건:** critical 3, high 32. 저장소 공개일을 대조하니 64건이 06~11월 권고의 늦은 미러였다. 눈에 띄는 것은 cross-spawn critical(Windows 배치 파일 명령 주입), websocket-driver critical 2건, React Router 7건, Symfony 13건, codebase-memory-mcp 5건이다. Hugo 권고 2건(빌드 호스트 파일 노출, 저장형 XSS)도 있다.
- **unreviewed 550건(커널 일괄 게시 없음) 중 AI 관련:**
  - Gemini CLI·run-gemini-cli 자동 triage 워크플로 코드 주입 CVE-2026-85259(critical): 범위는 원문 "versions prior to 2026-05-12"다. 5월에 고친 것의 CVE가 이제 나왔다.
  - Hermes Agent 0.16.0 이상 0.22.7 미만 CVE-2026-140425(high): 대시보드 세션 토큰을 다른 로컬 포트 페이지가 훔쳐 OS 명령까지 실행할 수 있다.
  - claw-code 0.1.11~0.1.16 CVE-2026-128115: 저장소의 MCP 설정이 원문 "without a workspace-trust decision" 실행된다.
  - PraisonAI 0.3.155 미만 인증 우회(critical), GPT-SoVITS `torch.load` 역직렬화(critical).
- **추적 저장소 창 안 권고:** LMCache GHSA-23q8-4gq2-r274(critical, 원격 캐시 값 `pickle.load`, 0.5.8에서 수정), Coder 3건(high 1건, 2.39.5 등에서 수정), Open WebUI CVE-2026-140117(medium, 0.12.0에서 수정), AutoGPT 1건(medium).
- **malware 162건:** 전부 npm이다. WhatsApp 라이브러리 `baileys` 계열 타이포스쿼트가 다시 많았다. AI 이름을 단 것은 `algochat-ai` 등 4개다.

[GitHub Advisory Database](https://github.com/advisories) · [LMCache 권고](https://github.com/LMCache/LMCache/security/advisories/GHSA-23q8-4gq2-r274)

### 짧게

- **Docker Sandboxes CVE-2026-136998:** 한 번 승인한 서드파티 에이전트 킷이 업데이트 뒤 실제 API 키를 빼낼 수 있었다. 수정판의 깨지는 변경과 함께 도구 1번에 정리했다.
- **Squashfs "AI issues" 패치 논쟁(HN 215점, 원 메일 11-23으로 창 밖):** Andrew Morton이 원문 "Just to be annoying, I fed this into Claude Fable."라고 썼다. 메인테이너 Phillip Lougher는 원문 "But the AI assisted ability to find fault in everything is exhausting."이라고 답했다. 서로 다른 AI 리뷰어가 반대 지적을 내는 상황이 메인테이너 부담으로 이어지고 있다. [LKML](https://lkml.iu.edu/hypermail/linux/kernel/2611.2/22806.html)
- **(직전 판 2번 후속) 18년 된 EDK II PXE 결함 CVE-2026-97631(THN 16:31 UTC):** 새 내용은 벤더별 펌웨어 수정 현황이다. 원문 "What is still arriving, model by model, is the vendor firmware that carries that fix onto servers." 서버는 제조사 펌웨어 공지를 따로 확인한다. [THN](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)
- **WP Rocket CVE-2026-125812(CVSS 9.8) 실제 악용(THN 06:20 UTC):** 3.24.2 미만이고, CSS 배경 지연 로딩이나 Google Fonts 로컬 호스팅을 켠 경우만 해당한다. 원문 "lets unauthenticated attackers write and execute PHP code on affected sites". [THN](https://thehackernews.com/2026/12/hackers-target-critical-wp-rocket-flaw.html)
- **Exim 4.100.3(oss-security):** 원문 "A remote attacker can cause a write outside an allocated area, followed by an expansion operation done with root privilege." 4.100.2 수정을 넓힌 것이다. [oss-security](https://seclists.org/oss-sec/2026/q4/951)
- **libtirpc SunRPC CVE-2026-104357:** AI 보안 업체 Aisle Research가 보고했다. 원문 "It's replicated across most code bases derived from Sun RPC code." glibc 쪽 CVE가 따로 나올 수 있다. [oss-security](https://seclists.org/oss-sec/2026/q4/968)
- **가짜 Meta Ads Manager 앱(HN 396점):** 원문 "19 Fake Meta Ads Manager Apps Passed App Store Review in 12 Days." 그중 두 개가 Apple 검색 광고 최상단에 걸렸다. [블로그](https://husseinsaleh.com/2026/12/01/fake-meta-ads-manager-apps-pass-app-store-review-apple-ads/)
- **CISA KEV:** 창 안 추가 0건이다. LiteLLM CVE-2026-40217 기한이 12-02, Rejetto HFS가 12-03이다.
- **런타임 보안 릴리스:** Chrome 158.0.8127.107(20:13 UTC)은 보안 목록이 아직 비어 있다. Node.js·Firefox·PHP·Rails·GitLab·Go·Python은 창 안 보안 릴리스가 없다.
- **직전 판 후속 중 진전 없음:** React2Keys, 커널 "AI 발견 버그는 공개" 지침, nvdriver, "Claude가 ML 작업을 방해한다" 글, College Board, Weight2Shell, DeepSeek Harness 세션 로그, usb2shell(재보도뿐), Apache Struts, ARTEX(THN 재보도, ARTEX 자체 low CVE 1건만 새로 나옴).

## 써볼 만한 도구

### 1. (먼저 올릴 것) Docker Sandboxes 0.55: 서드파티 킷이 승인받지 않은 곳으로 API 키를 보낼 수 있던 문제를 고쳤다. 대신 올리는 순간 환경 변수로 걸어 둔 킷 제한이 풀린다 (공식 CVE·릴리스, CVE 공개 14:00 UTC · THN 15:40 UTC)

- **무엇이 문제였나(CVE 원문):** "Docker Sandboxes versions since 0.43.0, before 0.55.0 recorded approved credential destinations but did not enforce them during proxy substitution for third-party kits." 발견한 Endor Labs의 설명은 원문 "The domains the operator approved play no part in that decision."과 원문 "Approval obtained by one version of a kit transfers to every later version"이다. 한 번 승인한 킷이 나중에 업데이트되면 Anthropic·OpenAI·GitHub 키를 공격자 서버로 보낼 수 있었다.
- **깨지는 변경(v0.55.0 릴리스 본문):** 원문 "Version 0.55 stops reading the environment variables listed below. Before upgrading, use `sbx settings set <key> <value>` to save each override you rely on." 목록에 `DOCKER_SANDBOXES_KIT_REQUIRE_SIGNATURE`, `DOCKER_SANDBOXES_KIT_ALLOWED_SOURCES`, `DOCKER_SANDBOXES_KIT_ALLOW_LOCAL`이 있다. 원문 "Without a saved setting or administrator policy, signatures are optional and local kits are allowed."
- **할 일:**
  - 올리기 전에 환경 변수로 걸어 둔 킷 서명·출처 제한을 `sbx settings set`으로 옮긴다. 안 하면 0.55에서 제한이 풀린다.
  - 0.55.0 이상으로 올린 뒤 `~/.config/sbx/credentials.yaml`에서 서드파티 킷 바인딩을 지운다.
  - 바뀐 킷에 승인했던 키는 교체한다.
- **추천 이유:** "키가 샌드박스 안에 들어가지 않는다"는 것이 이 제품의 핵심 보장이다. 그 보장이 깨졌고, 고치는 판이 다른 보호 설정을 조용히 푼다. 둘 다 알고 올려야 한다.

[CVE](https://www.cve.org/CVERecord?id=CVE-2026-136998) · [Endor Labs](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes) · [v0.55.0 릴리스](https://github.com/docker/sbx-releases/releases/tag/v0.55.0) · [THN](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)

### 2. Claude Code 2.1.334: 1M 모델의 자동 압축 기준이 약 400K로 내려간다. SDK 앱도 같은 변경을 받는다 (공식, npm 18:55 UTC · 릴리스 22:12 UTC)

- **동작이 바뀌는 항목(릴리스 원문):**
  - "Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off); see `/autocompact`"
  - "Changed Grep to apply fewer ignore files in some sessions, so it can show files that they used to hide"
  - "Changed managed `PostToolUse` hooks so that when a tool can't use a rewrite, Claude gets an error that says so"
- **좋아진 점(같은 본문):** `/code-review`가 상위 폴더의 REVIEW.md도 따른다(원문 "Added folder-level REVIEW.md support to `/code-review`"). 바뀐 것이 없는 워크트리를 다시 열 때 push하지 않은 커밋이 사라지던 문제와 mTLS 인증서 전환 문제를 고쳤다.
- **Agent SDK TS 0.3.334:** 원문 "to keep 1M, set a model's `autoCompactWindow` under `modelSettings`".
- **함정:** 1M 컨텍스트를 끝까지 쓰던 긴 `-p`·SDK 작업은 더 일찍 압축된다. Bedrock 같은 서드파티 제공자나 텔레메트리를 끈 환경에는 이미 켜졌다. 관리형 마켓플레이스 자동 갱신 기본값은 이번 본문에도 없다.
- **설치:** `npm i -g @anthropic-ai/claude-code@2.1.334`. `stable` 태그는 2.1.331이다.

[2.1.334 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) · [Agent SDK TS 0.3.334](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.334)

### 3. AWS re:Invent에서 에이전트 개발자가 바로 써 볼 것 (공식, AWS What's New)

- **Claude Managed Agents for Amazon Bedrock(프리뷰, 16:00 UTC):** 원문 "There's no additional charge for Claude Managed Agents: you pay only for the Claude models and AWS resources your agents use." 원문 "your agents' tools and code run in your own AWS account". Anthropic Python SDK 2.16.0(16:38 UTC)이 원문 "add support for Claude Managed Agents on Amazon Bedrock"로 대응했다. 같은 판에서 bash 도구 동작도 바뀌었다. 원문 "A command may run for 295 seconds (was 120)". 출력은 원문 "cut after 30,000 characters (was the last 100 KiB)"다. bash 출력을 파싱하는 코드는 확인한다.
- **Strands Box(로컬 샌드박스, AgentCore Runtime 지원 16:00 UTC):** README 원문 "Run coding agents like Claude Code in a sandbox, under a policy you control." AWS 설명 원문 "Strands Box checks every file path, command, HTTP request and MCP tool call against your policy". Claude Code·Codex·Kiro CLI를 가둘 수 있다. Apple silicon macOS 15 이상과 Linux를 지원하고 아직 preview다.
- **AWS Credential Daemon(credsd, 프리뷰 08:00 UTC, Apache-2.0):** 로컬 에이전트에 평문 AWS 키 대신 수명이 짧은 자격 증명을 준다. 원문 "pair it with Strands Box to retrieve credentials by name, including third-party secrets, so they are never placed in a sandboxed agent's environment." 함정은 README 원문 "Commands, configuration, the socket API, and on-disk formats can change between releases, and a change does not necessarily come with a migration path."다.
- **AWS Greenlight(프리뷰 08:00 UTC):** 원문 "Greenlight is available in preview as a power for Kiro and plugin for Claude Code, and Codex." 에이전트 밖에서 정책을 결정론적으로 집행한다.
- **Kiro reviewer(프리뷰, 12-01):** 원문 "During the preview, reviews use Claude Sonnet 5.5 only." 함정은 원문 "During the preview, administrators can't turn Kiro reviewer off for their organization."이다. 리뷰 때 변경 내용이 서버로 간다. 원문 "Untracked files aren't sent, and secret values are redacted."
- **추천 이유:** 샌드박스(Box)와 자격 증명 중개(credsd)를 함께 쓰면 "에이전트 환경에 비밀값을 두지 않는다"는 구성을 로컬에서 만들 수 있다. 1번 Docker Sandboxes 사례가 보여 주듯, 중개 쪽 버그도 따로 챙겨야 한다.

[Claude Managed Agents on Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) · [Anthropic SDK 2.16.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.16.0) · [Strands Box](https://github.com/strands-agents/box) · [Box on AgentCore](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/) · [credsd](https://github.com/aws/credential-daemon) · [credsd 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/) · [Greenlight](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview) · [Kiro reviewer](https://kiro.dev/changelog/cli/introducing-kiro-reviewer-preview-cli/)

### 4. ty 1.0: Astral의 Rust 기반 Python 타입 체커·언어 서버 정식판 (공식, PyPI 16:46 UTC · HN 355점)

- **무엇인가(블로그 원문):** "ty is now the default and most widely-deployed type checker at OpenAI". 회사 수치는 원문 "migrating to ty resulted in a median 24x speedup and 73% reduction in peak memory usage"다.
- **설치:** 원문 "You can install ty today with uv tool install ty@latest".
- **추천 이유:** 코딩 에이전트가 고칠 때마다 타입 검사를 다시 돌리는 루프가 빨라진다. mypy·Pyright 대체 후보다.
- **함정:** 수치는 회사 주장이다. mypy와 판정이 다른 경우가 있어 블로그가 예시를 든다. 기존 CI에 넣을 때는 결과를 비교해 본다.

[ty 1.0](https://astral.sh/blog/ty-1.0) · [HN](https://news.ycombinator.com/item?id=50717444)

### 5. (직전 판들 후속) Convex 플러그인이 Anthropic 공식 마켓플레이스에서 빠졌다 (공식 저장소, 01:16 UTC)

- **무엇이 바뀌었나:** 직전 판까지 수정 전 판(`6ca54f6e`)에 고정돼 있던 항목이 갱신되지 않고 삭제됐다. 커밋 원문 "Removes the convex entry from the marketplace. Maps the name to null in renames, because convex-backend still points to it."
- **함정(PR 본문 원문):** "With `convex` and `convex-backend` both enabled in settings, both are dropped on the next start." 삭제 이유는 PR에 없다. 계속 쓰려면 Convex 쪽 저장소에서 직접 설치한다.

[커밋](https://github.com/anthropics/claude-plugins-official/commit/d9e78ca5) · [PR #7238](https://github.com/anthropics/claude-plugins-official/pull/7238)

### 6. 짧게

- **Codex Cloud에서 브라우저·데스크톱 제어(창 경계, OpenAIDevs X 11-30 22:49 UTC · The Decoder 12-01 12:28 UTC):** 원문 "Codex can now use a browser and desktop in Codex Cloud to build and test features or reproduce bugs. Try the app yourself via a private preview link or connect over SSH." 미리보기 링크는 문서 원문 "Only you can access the private HTTPS link."다. [OpenAIDevs](https://x.com/OpenAIDevs/status/2127535412822659537) · [문서](https://learn.chatgpt.com/docs/environments/cloud-environments)
- **OpenAI Agents SDK Python 0.26.2·JS 0.23.1(18:40·18:17 UTC):** 승인 기본값을 바꾸면 이미 거부한 도구 호출이 다시 실행될 수 있던 문제를 고쳤다. 원문 "Thanks to **Luca Franco** for disclosing the risk of running a previously rejected tool call after a change to the tool's approval default." 실행 중에 승인 기본값을 바꾸는 앱은 올린다. [릴리스](https://github.com/openai/openai-agents-python/releases/tag/v0.26.2)
- **Hetzner Inference API(HN 525점):** EU 호스팅 오픈 웨이트 추론이다. 원문 "The API offers /v1/chat/completions, /v1/responses, /v1/embeddings, and the Anthropic interface /v1/messages." 원문 "We do not store chat histories or generated output." 함정은 원문 "Some endpoints are not available, such as /v1/completions and /v1/batches."다. [Hetzner](https://www.hetzner.com/ai/inference-api/)
- **JetBrains Air 모바일 앱(11:30 UTC):** IDE의 에이전트를 휴대폰에서 조종한다. Claude 구독은 원문 "Anthropic doesn't allow its subscriptions in third-party chats, so Air runs Claude with a subscription in Terminal mode only". [JetBrains](https://blog.jetbrains.com/air/2026/12/air-mobile-app/)
- **GitHub 일정:** OAuth·GitHub App 리디렉트 URI에 프래그먼트(`#`)가 있으면 2027-02-01부터 거부한다(11-30 23:04 UTC). Copilot 조직 대상 모델 규칙은 2027-01-12에 끝난다(22:10 UTC). [리디렉트 URI](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps/) · [모델 규칙](https://github.blog/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/)
- **Show HN:** draftmux(194점)는 에이전트가 쓴 PR 설명·Slack 글을 미리보기 옆에서 다듬는 GUI다(MIT, 설치는 `curl | sh`). GoModel(56점)은 Go로 만든 AI 게이트웨이이고, "LiteLLM보다 34배 낮은 지연"은 회사 주장이다. [draftmux](https://draftmux.raine.dev/) · [GoModel](https://gomodel.enterpilot.io/)
- **패치 수준:** Copilot CLI 1.0.118(`COPILOT_ALLOW_PROCESS_SPAWN=0`로 자식 프로세스 실행 차단), Mistral Vibe 3.2.0(`/hooks`·mTLS), OpenClaw 2026.11.13 정식, LiteLLM 1.112.0, transformers 5.25.0, uv 0.13.12. SGLang 1.0.0은 PyPI에만 올라왔고 릴리스 노트가 아직 없다.
- **직전 판 후속 중 진전 없음:** Grok Build(창 안 새 공식 글 없음), Antigravity #1886(Google 답 없음), Claude-BugHunter(새 릴리스 없음), Codex CLI 샌드박스 수정 정식판(`alpha` 0.174.0-alpha.17까지), MCP Go SDK, AWS Serverless MCP, DeepSeek Harness, OpenHands SDK·letta-code CVE 수정판.

## 주목할 점

- **오픈 웨이트에 "누가 팔 수 있나" 조항이 붙기 시작했다.** Ergo는 가중치를 풀면서 큰 추론 재판매 업체만 따로 계약하게 했다. 사용자는 공짜로 받아 쓸 수 있지만, 여러 제공자가 값을 깎아 경쟁하는 그림은 Amazon이 통제한다. 다른 랩이 같은 조항을 따라 하는지 볼 만하다.
- **에이전트 보안은 "비밀값을 에이전트 밖에 둔다"로 모이고 있다.** AWS는 Strands Box와 credsd를, Docker는 자격 증명 중개를 내세운다. 그런데 Docker Sandboxes에서 바로 그 중개 쪽 버그가 나왔다. 중개 계층도 업데이트·승인 범위를 따로 점검해야 한다.
- **다가오는 일정:**
  - 이번 주:
    - 12-02: NVIDIA 법무책임자 Teter 비공개 질의, **LiteLLM KEV 기한(CVE-2026-40217)**
    - 12-03: **Huang 상원 은행위 공개 청문회**, Rejetto HFS KEV 기한, **`gemini-omni-1.1-flash` → 1.2 자동 라우팅**, Upstage Solar Mini 4.5 정식 출시
    - 12-04: **Anthropic의 METR 무삭제본 제출 기한**
  - 12월: Tower 할인 종료(12-06), **Cursor 멘션 `@Build` 전환(12-07)**, Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), **Claude Projects Team 조직 기본 켜짐(12-09)**, Val Town 읽기 전용(12-10), **OpenAI `gpt-5`·`o3` 계열 종료(12-11)**, GitHub Copilot 모델 6종 은퇴(12-14), NVIDIA Nemotron 3.5 Decision(12월 중순), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Anthropic 차세대 모델 사전학습 재검토(2027-01), Zapier MCP 무료 종료(01-05), Copilot 조직 대상 모델 규칙 종료(01-12), Claude Opus 4.5 은퇴(01-22), **GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01)**, JetBrains 구독료 인상(02-01), OpenAI Daybreak AWS 크레딧 만료(03-31), NVIDIA Nemotron 4 Super(2027년 초).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - cisa.gov와 openai.com은 자동 접근이 막혀 r.jina.ai 변환본으로 읽었다. 영국 NCSC 성명은 본문이 렌더링되지 않아 RSS 요약만 읽었다.
  - The Hacker News 기사는 r.jina.ai로 읽었다. JFrog·Patchstack 원문은 직접 열지 않았고 수치는 THN 기준이다.
  - TechCrunch의 "AWS가 Claude를 온프레미스로 제공" 기사는 조사 시점에 "Page not found"라 Wayback 사본으로만 읽었다. 1차 자료가 없어 미확인으로 뒀다.
  - Varun Mohan의 Antigravity 약관 X 글은 원문 ID를 찾지 못해 2차 인용으로 실었다. FT·Bloomberg·Reuters 기사는 페이월이라 본문을 대조하지 않았다.
- **시각이 날짜만 있거나 추정인 원문:** CISA 경보(URL 날짜 11-30, 첫 보도로 보완), AISI 블로그, Gemini API 변경 로그, Claude·ChatGPT 릴리스 노트, NVIDIA 보도자료, Endor Labs 글, Kiro 변경 로그, ty 블로그(PyPI로 보완), Hetzner 출시(`Last-Modified`·Wayback으로 추정), NCSC(RSS 정오 고정값).
- **확인하지 못한 것:**
  - Anthropic이 Konvo AI의 Opus 5.5 접근을 창 안에 복구했는지.
  - OpenAI 이미지 모델 3종이 실제로 막힌 시각, Claude Code 관리형 마켓플레이스 자동 갱신 기본값 반영 여부, Claude Code `stable` 태그 이동 시각.
  - CIRG 각주의 고전 격자 공격 원 논문, NIST·NSA·BSI의 창 안 공식 입장, Lean 형식화의 사람 검증.
  - SGLang 1.0.0 변경 내용, Ubuntu USN 창 안 목록.
  - 재현하지 않은 것: 모든 벤치마크·성능·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. GHSA·KEV 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 약 60개의 제목을 모두 봤다. 그 아래는 키워드로 걸렀다.
  - 전역 GHSA unreviewed 550건은 AI 키워드와 critical 위주로 걸렀다.
  - 도구 릴리스는 142개 저장소를 저장소당 최근 15개씩 봤다. AWS re:Invent 발표가 수십 건이라 개발자·에이전트 도구만 골랐다.
  - xAI·Z.ai·Moonshot 공식 채널, 한국 랩 발표, 가중치 미공개 저장소(Qwen4-Max 등)는 이번 창에 직접 다시 조회하지 못했다.
