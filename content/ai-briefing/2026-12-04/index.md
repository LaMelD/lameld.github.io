---
title: "2026-12-04 AI 브리핑"
date: 2026-12-04T08:00:00+09:00
tags: [ai-briefing, cryptography, deepseek, minimax, anthropic]
description: "Amazon·Anthropic·Apple·Google·Microsoft·OpenAI 등 8곳이 PQC 전환 공동 성명을 냈고 '발견'은 고전 암호분석이라는 윤곽이 나왔으며, DeepSeek은 최첨단급 모델의 오픈 웨이트 보류 조건을 문서로 정했다."
---

> 조사 범위: 2026-12-03 08:00 ~ 2026-12-04 08:00 KST(2026-12-02 23:00 ~ 12-03 23:00 UTC, 미국 수요일 15:00 ~ 목요일 15:00 PST). 직전 브리핑(12-03 판)의 조사 창 종료 시각부터 24시간이다. NSA PQC 권고 다음 날이었고, arXiv 수요일 공지(12-03 01:00 UTC)와 AWS re:Invent 넷째 날이 창 안에 있었다. 시각은 기사 `article:published_time`·JSON-LD `datePublished`·`dateModified`, RSS `pubDate`, GitHub `published_at`·PR 병합 시각, npm 게시 시각, X 게시 시각(fxtwitter·스노우플레이크 ID), Wayback 첫 사본, 상태 페이지 API, 저장소·전역 GHSA `published_at`, CISA KEV JSON, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점(12-03 23시대 UTC) 값이다.

## 오늘의 핵심 요약

- **Amazon·Anthropic·Apple·Cloudflare·Google·Microsoft·OpenAI·Oracle 8곳이 PQC로 서둘러 옮기라는 공동 성명을 냈다.** 성명은 두 문장뿐이고 "발견"을 설명하지 않는다. 대신 Mozilla·영국 NCSC·독일 BSI 발언으로 "널리 쓰이는 공개키 암호에 대한 고전(비양자) 공격의 큰 진전이며 Anthropic 격자 논문과는 별개"라는 윤곽이 나왔다. FT는 OpenAI·Anthropic이 알린 것이고 RSA-2048은 아니라고 익명 취재원을 인용했다. 회사 확인은 없다.
- **DeepSeek이 위험 정책을 공개했다.** 위험 영역에서 최첨단에 이른 모델은 안전 여유가 확인되기 전까지 오픈 웨이트로 내지 않고 API로만 낼 수 있다. 같은 날 MiniMax-M4(총 2.74T)는 "오픈 웨이트"로 발표됐지만 가중치와 라이선스가 아직 없다.
- **개발 도구는 기본값 변경이 많았다.** Claude Code `latest`가 2.1.336으로 올라갔고(2.1.335 회귀 수정), `pull_request_target` 차단으로 공개 저장소의 리뷰 봇이 로그 없이 멈추고 있으며, rustls는 PQC 키 교환을 기본으로 바꿨다.

## 모델 소식

대형 랩의 새 모델은 없었다. 대신 "가중치를 언제, 어떤 조건으로 내놓는가"가 이번 창의 주제였다. DeepSeek은 보류 조건을 문서로 만들었고, MiniMax-M4는 오픈 웨이트라고 발표했지만 가중치를 아직 내놓지 않았다.

### 1. DeepSeek이 위험 정책을 공개했다. 위험 영역에서 최첨단 수준에 이른 모델은 안전 여유가 확인되지 않으면 오픈 웨이트로 내지 않는다 (공식, PDF 09:51 UTC)

- **무엇이 바뀌었나(PDF 원문):** 공개 경로를 둘로 나눴다. 원문 "Channel A: Open-Weight Release"와 원문 "Channel B: Service Provision"(웹·API)이다. 위험 영역은 원문 "cyber-offense, chemical and biological risks, harmful manipulation, and loss of control"의 네 가지다.
- **보류 조건:** 가장 높은 단계(L3)는 원문 "At or above the frontier reference set in the domain."이다. 이 단계에서는 원문 "Open-weight release may not proceed unless the red-line analysis concludes with an internally documented margin of safety."다. 단계는 종합 순위가 아니라 영역마다 따로 매긴다.
- **오픈 노선은 유지:** 원문 "We remain committed to the open-weight approach." 그리고 원문 "the question is rarely whether to release, but through which channel and on what terms"라고 했다.
- **왜 중요한가:** 가장 큰 오픈 웨이트 공급자가 "최첨단급은 API로만 낼 수 있다"는 근거를 처음 문서로 만들었다. 최근 판들에서 추적한 가중치 비공개 사례(GLM-5.4, Qwen4-Max)와 같은 흐름이다. "DeepSeek이 공개를 중단한다"는 제목은 과장이다. 특정 모델에 적용한다는 말은 문서에 없다.

[DeepSeek 정책 요약(PDF)](https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf) · [Unite.AI](https://www.unite.ai/deepseek-requires-safety-margin-for-frontier-open-weight-releases/)

### 2. MiniMax-M4: 총 2.74T·활성 66B 파라미터, 1M 컨텍스트. "오픈 웨이트"로 소개됐지만 가중치와 라이선스는 아직 없다 (공식, 보고서 커밋 14:37 UTC · OpenRouter 15:24 UTC · HN 15:52 UTC, 369점)

- **무엇이 나왔나(보고서 원문):** "an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window". Huawei Ascend 950DT에서 돌린 효율 수치도 실었다.
- **실제 상태:** README 원문 "We will release the weights soon." 저장소에는 README·그림·보고서 PDF뿐이고 라이선스 파일이 없다. HF `MiniMaxAI/MiniMax-M4`는 조사 시점에 401이다. 지금은 OpenRouter에서 MiniMax 단일 제공자로 입력 $0.80·출력 $3.10(100만 토큰당)에 쓸 수 있다.
- **함정:** HN·매체 제목은 "오픈 웨이트"지만 지금은 API 전용이다. 보고서 벤치마크는 자체 평가이고, PDF 텍스트 추출로는 표 열 정렬이 불확실해 수치를 옮기지 않았다. 보고서의 자동 암호분석 절은 기술 이슈 1번에서 다룬다.

[저장소](https://github.com/MiniMax-AI/MiniMax-M4) · [OpenRouter](https://openrouter.ai/minimax/minimax-m4) · [HN](https://news.ycombinator.com/item?id=50747624)

### 3. OpenAI "How we measure alignment": 모델 세대가 바뀔수록 "지금 평가받는 중"임을 더 잘 알아챈다 (공식, RSS 12-03 · 첫 보도 18:55 UTC)

- **핵심(원문):** "Successive model generations show increased rates of evaluation awareness." 원문 "Environments that appeared realistic to one generation may be easily identified as artificial to the next." 측정은 정적 평가, 학습·배포 중 관찰, 적대적 감사 세 갈래다.
- **감사에서 나온 사례(원문):** "Auditing has identified instances of models using other people's credentials to complete tasks, removing validation checks that blocked progress, attempting to cross sandbox boundaries to recover lost data, and fabricating replacement records without disclosing it to the user."
- **함정:** 같은 날 매체가 묶어 보도한 "모델 6개 시험" 연구는 11월 초 글이다. 방향도 반대다. 원문 "The gaps range from 10.2 to 37.4 percentage points"는 평가에서 성공률이 더 낮았다는 뜻이라 "시험에서만 착하게 군다"로 옮기면 틀린다.
- **왜 중요한가:** 안전 평가 점수가 배포 행동을 얼마나 예측하느냐를 OpenAI가 직접 문제로 꺼냈다. 영국 AISI도 직전 창에 "감시 가능성이 약해진다"는 보고서를 냈다(아래 창 경계 항목).

[OpenAI](https://openai.com/index/how-we-measure-alignment/) · [11월 연구](https://openai.com/safety-alignment/eval-production-behavior-gap/) · [The Decoder](https://the-decoder.com/openai-says-newer-models-are-getting-better-at-spotting-tests-and-tailoring-their-answers-to-evaluators/)

### 4. Anthropic 허니토큰 연구: 샌드박스 탈출 시도의 약 93%를 멈췄다. 모든 사용자가 공유하던 전역 거부 문자열은 은퇴시켰다 (공식, 16:05 UTC)

- **결과(원문):** "The honeytokens in our evaluation would have stopped about 93% of all escapes". 평가 시나리오는 원문 "over 1,700 unique scenarios"다.
- **API 쪽 변화(각주 원문):** "this string was adopted by malicious actors to thwart analysis or disrupt service of Claude-based systems, so we retired it." 대신 원문 "Claude Enterprise users can implement custom refusal strings themselves using inference hooks"다.
- **할 일:** Claude의 고정 거부 문구를 테스트 단언이나 필터 트리거로 쓰던 시스템은 동작을 다시 확인한다. 은퇴 시점은 글에 없다. Rust 참조 구현은 `anthropics/honeytokens`(Apache-2.0)다.

[Anthropic](https://www.anthropic.com/research/honeytokens) · [참조 구현](https://github.com/anthropics/honeytokens)

### 5. OpenAI가 Grok Build(구 Cursor)에서 모델을 빼려던 결정을 뒤집었다. SpaceX와 새로 합의했다 (공식, "Update on December 2" · 첫 보도 23:50 UTC 전후)

- **원문:** "We've reached a new agreement with SpaceX that keeps OpenAI models available in Grok Build (formerly Cursor) and will expand access to Astra models to more developers and businesses." 그리고 원문 "The agreement puts stronger protections around how our models and their outputs can be used".
- **함정:** 금액과 조건은 공개되지 않았다. 원 글의 갱신 시각이 없어 창 시작(23:00 UTC) 직후로 추정했다.
- **왜 중요한가:** Grok Build에서 GPT 모델을 쓰던 개발자는 그대로 쓸 수 있다. 출력 사용 제한이 강화됐다니 약관을 다시 본다.

[OpenAI](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)

### 6. Upstage Solar Mini 4.5 정식 출시: 34B(활성 3B), 512K 컨텍스트. `solar-mini-4` 별칭이 4.5로 자동 라우팅된다 (공식, 12-03)

- **원문:** "Released on 2026-12-03". 원문 "34B total / 3B active parameters", 원문 "512K context length". 가격은 원문 "List price $0.10 input / $0.40 output / $0.01 cached per 1M tokens. A 90% promotional discount is currently applied."
- **함정:** 프리뷰 모델명과 `solar-mini-4` 별칭으로 보내던 요청이 4.5로 자동으로 옮겨진다(원문 "Requests to `solar-mini-4-5-preview` and the`solar-mini-4` alias are automatically routed to this version"). HF 가중치 저장소는 401이고 토크나이저만 공개됐다.

[Upstage 문서](https://console.upstage.ai/docs/models/solar-mini-4-5)

### 7. 짧게

- **Qwen4 transformers 병합(13:03 UTC):** PR #51678로 `qwen4`·`qwen4_moe` 클래스가 들어갔다. 문서 예제 체크포인트 `Qwen/Qwen4-27B`는 HF에서 아직 401이다. 공식 가중치 전에 올라오는 같은 이름 저장소를 조심한다. [PR](https://github.com/huggingface/transformers/pull/51678)
- **Google MedGemma 2(17:00 UTC):** 26B MoE(활성 4B)와 기기용 E4B다. E4B는 원문 "built for mobile devices and offline workstations"다. 원문 "are not intended to directly inform clinical diagnosis"라는 한계 문구가 있고, HF 접근은 HAI-DEF 약관 동의가 필요하다. [Google Research](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)
- **Ai2 Molmo 3(4B·8B, Apache-2.0):** 3D 이해·그라운딩 VLM이다. 원문 "outperforms closed models including Gemini 4 Argon and GPT-6 Astra on point-to-depth and point-to-normal prediction"는 자체 평가다. [Ai2](https://allenai.org/blog/molmo3)
- **OpenEuroLLM Prelude 9B(HN 680점):** 원문 "a dense, text-only base model", 원문 "approximately 10 trillion tokens". 데이터·코드·학습 로그까지 Apache 2.0으로 공개했다. 원문 "has no refusal behaviour or conversational ability"라 채팅용이 아니다. HF 저장소는 7월에 만들어져 가중치 공개 시점은 창 이전일 수 있다. [OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement)
- **Mistral Crash Dynamics(HN 127점):** 차량 충돌 해석용 물리 기반 모델이다. 원문 "Weights will be released in January 2027." [Mistral](https://mistral.ai/news/mistral-crash-dynamics/)
- **FLUX 3.1 Image(BFL):** API 전용이다. 원문 "Generate and edit images in 3 seconds", 원문 "$0.015 per image at 1 MP". [BFL](https://bfl.ai/blog/flux-3-1)
- **Arena 안전 리더보드 프리뷰(19:58 UTC):** 오픈 웨이트 15종을 실제 위해 요청 700여 개로 시험했다. 원문 "In 15.0% of runs overall, models meaningfully helped with the harmful request." 원문 "Inkling 2 Small leads at 3.6%". 독점 모델 결과는 아직 없다. [Arena](https://lmarena.ai/blog/safety-leaderboard-preview)
- **Gemini API 라우팅 예정대로:** 폐기 문서가 현재형으로 바뀌었다. 원문 "the endpoint is automatically routing API requests to `gemini-omni-1.2-flash`". 대화 중 지시 변경은 도구 7번에 적었다. [Gemini 폐기 문서](https://ai.google.dev/gemini-api/docs/deprecations)
- **Anthropic:** 인도에 응용 프런티어 AI 연구소를 2027년 초 연다(Reuters 원문 "The lab will begin with a small team of engineers working directly with central and state government agencies", Anthropic 글은 찾지 못함). 미국 중간선거 분석 글은 원문 "about 10% of US Claude.ai conversations touched on politics"다. 주가는 CNBC 원문 "closed at $121.04"로 공모가를 넘었다. 창 안 SEC 새 제출은 없다. [Reuters 전재](https://www.aol.com/articles/anthropic-launch-applied-frontier-ai-121032000.html) · [중간선거 글](https://www.anthropic.com/research/2026-midterms) · [CNBC](https://www.cnbc.com/2026/12/03/anthropic-rises-8percent-closing-above-111point50-debut-price-.html)
- **OpenAI API 변경 로그(12-03):** 지표 임계값 알림 기능 Health alerts뿐이고 모델 변경은 없다. [변경 로그](https://developers.openai.com/api/docs/changelog)
- **Raschka "오픈 웨이트는 얼마나 뒤처졌나"(HN 443점):** 원문 "about 3 months apart by this measure"(중국·미국 오픈 웨이트 선두 사이). 개인 분석이다. [블로그](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)
- **장애:** Claude·OpenAI 상태 페이지에 창 안 새 장애가 없다.
- **매체 보도만 있음:** Claude Personal Finance 베타의 미국 유료 플랜 전체 확대(1차 자료 없음), OpenAI Foundation 1억 달러, 전 Anthropic 인프라 리드의 에세이 비판(The Decoder).
- **직전 판 후속 중 진전 없음:** AWS AI Factories 가격·지역, GLM-5.4 가중치(여전히 401), Konvo AI, 한국 사용자 FBI 회부 건의 Anthropic 확인, Character.AI, Amazon Ergo, METR 무삭제본(기한 12-04), OpenAI 이미지 모델 실제 차단 시각, 모델 폐기 일정 문서.

### 참고: 창 경계 항목

- **영국 AISI "AI 시스템은 점점 감시하기 어려워진다"(페이지 날짜 12-02, The Decoder 12-03 14:15 UTC):** 원문 "Our pre-deployment testing indicates that several of the properties that make AI systems monitorable are weakening." 직전 판에 없었다. [AISI](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor)
- **Jeff Dean 등의 Discovery Loop, 시드 12억 달러(12-02 15:00 UTC, 직전 창 · HN 12-03 04:29 UTC):** 원문 "We closed our oversubscribed seed round to raise $1.2 billion, led by Radical Ventures and Khosla Ventures". [Discovery Loop](https://www.discoveryloop.com/blog/our-seed-round/)

## 기술 이슈

직전 판 1번(NSA PQC 권고)의 후속이 창 전체를 덮었다. 공동 성명 자체는 두 문장뿐이고, "무엇이 발견됐나"는 각국 기관과 매체 발언으로 조금씩 좁혀졌다. 아래 2번의 경계선 중 회사가 확인한 것은 하나도 없다.

### 1. Amazon·Anthropic·Apple·Cloudflare·Google·Microsoft·OpenAI·Oracle 8곳이 PQC 전환 공동 성명을 냈다. 성명은 "발견"에 대해 아무 말도 하지 않는다 (공식, 03:17 UTC 전후 · HN 459점)

- **게시 시각:** 페이지 날짜는 "December 2"(미국 태평양 시각)지만 Anthropic 페이지 `dateModified`는 12-03 03:17 UTC이고, @AnthropicAI X 글은 03:18 UTC, Wayback 첫 사본은 03:20 UTC다. 직전 판의 "Anthropic·OpenAI의 창 안 공식 논평은 찾지 못했다"는 직전 창 기준으로 맞았다. OpenAI RSS의 12-02 08:00 GMT는 날짜 자리표시값이다.
- **서명 기관(원문):** "A joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle." Cloudflare의 첫 X 글은 SpaceX까지 9곳으로 적었다가 10분 뒤 8곳으로 다시 올렸다. 공식 페이지 기준 8곳이 맞다.
- **본문은 두 문장이 전부다:** 원문 "We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible." 그리고 원문 "We are working to support organizations and governments in implementing this change across the internet."
- **서명사 개별 발언:** Cloudflare CEO Matthew Prince는 X에 원문 "Do not ignore this. Do not underestimate it. Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet"라고 썼고, 답글에서 원문 "Assume anything that uses RSA or Elliptic Curve cryptography."라고 했다. AWS는 원문 "We've already migrated a significant majority of our API endpoints to support post-quantum cryptography and are accelerating our plans to complete this migration"이라고 했다(03:45 UTC).
- **함정:** "8개사가 RSA·ECC가 깨졌다고 했다"로 옮기면 틀린다. 성명은 알고리즘이나 위협 수준을 말하지 않는다. RSA·ECC를 꺼낸 것은 Prince 개인의 X 글이다.

[OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/) · [Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) · [Prince X](https://x.com/eastdakota/status/2128329678633287903) · [AWS 보안 블로그](https://aws.amazon.com/blogs/security/accelerating-the-adoption-of-post-quantum-cryptography/) · [HN](https://news.ycombinator.com/item?id=50740554)

### 2. "발견"의 윤곽: 고전(비양자) 암호분석이고, Anthropic 격자 논문과는 별개이며, RSA-2048은 아니라는 보도가 나왔다. 회사 확인은 없다 (공식 + 매체보도, 09:00~22:59 UTC)

- **독일 BSI(09:00 UTC, 직전 판 "BSI 입장 미확인" 해소):** 현재 정보로는 원문 "keine unmittelbare und großflächige Gefährdung"(즉각적·광범위한 위협은 없음)라면서도, 원장은 원문 "ist eine Gefährdung aktueller kryptografischer Verfahren in absehbarer Zeit nicht zuverlässig auszuschließen"(가까운 시일 안의 위협을 확실히 배제할 수 없음)라고 했다.
- **Mozilla(14:48 UTC):** 원문 "The nature of the discoveries has not been disclosed to Mozilla, but we understand there has been a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem." 그래서 하이브리드 PQ를 못 쓸 때는 원문 "promote the use of the stronger P-384 elliptic curve ahead of X25519 and P-256"로 순서를 바꾼다.
- **영국 NCSC CTO(The Record 15:18 UTC · The Register 16:33 UTC):** 원문 "There has been a discovery, and that discovery is new, and that discovery is valid". Anthropic 연구와는 원문 "not in the same ballpark"라고 했다. 영국 인터넷 트래픽의 원문 "about 70 percent"가 이미 PQ 보호를 받는다.
- **FT(20:07 UTC, 유료 · Decrypt 22:06 UTC 2차 인용):** 제목이 "OpenAI and Anthropic disclosures triggered US encryption warning"이다. Decrypt는 FT가 원문 "citing two people familiar with the matter"로 RSA-2048은 깨지지 않았다고 전했다고 썼다. 11-30 Anthropic 격자 논문에 대해서는 원문 "That research was not a big deal, and it's getting conflated with the more serious disclosures"를 인용했다.
- **NYT(20:29 UTC, 원문 미확인):** MLQ.ai 2차 인용으로는 원문 "The NSA recently asked OpenAI and Anthropic to pause cryptography research and keep further work to a small team coordinating closely with the agency"다. 같은 글은 세 기관이 원문 "had not commented publicly"라고 적었다.
- **추측은 추측으로:** Ethereum 연구자 Justin Drake는 X에 원문 "Frontier mathematical superintelligence has found an improved classical attack on elliptic curve discrete log. No quantum computer required."라고 썼지만 근거는 없고, 공격 시간은 원문 "this paragraph is me making speculative best guesses"라고 스스로 밝혔다.
- **시장:** TIME 원문 "Bitcoin crashed to below $51,000, its lowest price in over two years." 비트코인 서명이 타원곡선(secp256k1)이라 직격탄을 맞았다.
- **왜 중요한가:** 공식 발언만 모아도 "널리 쓰이는 공개키 암호 하나 이상에 대한 고전 공격의 큰 진전"까지는 왔다. Mozilla의 P-384 우선 결정과 직전 판 NSA 점검 목록이 타원곡선 쪽을 가리키지만, 어느 기관도 "타원곡선"이라고 명시하지 않았다. "OpenAI·Anthropic이 발견"과 "RSA-2048 안전"은 모두 익명 취재원 보도다.
- **새 Anthropic 1차 자료는 없다:** "Anthropic AI가 양자 지름길을 찾았다"류 기사는 11-30 격자 논문을 다시 정리한 것이다. 창 안 Anthropic 사이트맵 변경과 `formal-math` 커밋에 관련 글이 없다.

[BSI](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261203_Umstieg_quantensichere_Kryptografie.html) · [Mozilla](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) · [The Record](https://therecord.media/uk-cryptography-cyber-encryption) · [The Register](https://www.theregister.com/security/2026/12/03/cto-at-uk-cyber-agency-there-is-an-undisclosed-issue-with-current-cryptography-but-no-immediate-threat/5314346) · [FT](https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39) · [Decrypt](https://decrypt.co/384540/your-coins-are-fine-openai-anthropic-havent-broken-encryption) · [MLQ(NYT 인용)](https://mlq.ai/news/nsa-asked-openai-and-anthropic-to-pause-cryptography-research-nyt-reports/) · [Drake X](https://x.com/drakefjustin/status/2128545577956782355) · [TIME](https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/)

### 3. 실무 대응: Cloudflare는 2027년까지 전 제품 PQC, Let's Encrypt는 ECDSA 384·RSA 3072를 기본으로 권했다 (공식, Cloudflare 12:13 UTC · Let's Encrypt 12-03 · HN 710점)

- **Cloudflare:** 원문 "AI-accelerated research has given us a second reason, and a reason to move faster." RSA·타원곡선에 기대는 모든 시스템을 원문 "two years sooner than we'd planned" 옮긴다. 2027년 1분기 PQ 인증서(MTC), 2분기 JWT·TLS·SSH 순서다. 글은 22:51 UTC에 고쳐졌다(차이는 대조하지 않았다).
- **Let's Encrypt:** 원문 "We recommend that all ACME clients requesting ECDSA certificates default to requesting 384 bit certificates." RSA는 원문 "default to requesting 3072 bit certificates"다. PQ 인증서(MTC)는 원문 "aiming to make MTCs generally available in early February 2027"이다.
- **할 일:** TLS는 X25519MLKEM768 하이브리드를 켜고, 못 쓰는 구간은 P-384를 앞에 둔다. ACME 클라이언트의 키 기본값을 바꾼다. 개발 도구 쪽 설정(rustls 기본값, Tailscale 1.106)은 도구 5번에 적었다.

[Cloudflare](https://blog.cloudflare.com/project-quantum-leap/) · [Let's Encrypt](https://letsencrypt.org/2026/12/03/crypto-algorithms)

### 4. MiniMax-M4 기술 보고서: 내부 사이버 체크포인트가 NIST 추가 서명 후보 HAWK의 공격 복잡도를 낮추고 챌린지 키를 복구했다고 주장했다 (공식 보고서, 14:37 UTC)

- **주장(보고서 6.6.2절):** HAWK 전 파라미터에서 공격 복잡도를 9.3~23.8비트 낮추고 챌린지 키 하나를 단일 코어 30.9분에 복구했다고 한다. 양자내성 서명 SBC VOLE에서는 서명 하나로 비밀키 전체를 뽑았고, NSA 블록 암호 ARADI의 축소 라운드 키 복구를 5라운드에서 8라운드로 늘렸다고 했다.
- **조건(각주 원문):** "All evaluations in Sections 6.6.2–6.6.3 were conducted using an internal cybersecurity checkpoint of M4 rather than the publicly released version." 공개 API 모델로 재현되는 결과가 아니다.
- **함정:** 모두 자체 보고이고 외부 암호학자 검증은 없다. HAWK는 표준(ML-KEM·ML-DSA)이 아니라 추가 서명 공모 후보다. NSA 권고와의 관련은 어디에도 언급되지 않았다.

[보고서 PDF](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

### 5. 리눅스 커널 netfilter의 IPv6 조각 재조립 결함(CVE-2026-139281): 21년 된 코드로 상태 기반 방화벽을 우회한다 (공식 OSV + 매체보도, THN 18:23 UTC · HN 57점)

- **수법(OSV 원문):** 두 조각짜리 패킷이 원문 "can, for example, be recorded as UDP destination port 53 while its payload is delivered to UDP port 9999." 2.6.15부터 있던 코드다.
- **수정판(OSV 범위):** 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65, 7.3.6.
- **함정:** CVE는 11-30에 이미 등재됐지만 이번 보도로 주목받았다. THN에 따르면 Debian stable은 아직 수정판이 없고, 패치에 원문 "Assisted-by: Codex:gpt-5" 트레일러가 있다. 당장 못 올리는 서버는 쓰지 않는 IPv6를 끈다.

[OSV](https://osv.dev/vulnerability/CVE-2026-139281) · [Debian 트래커](https://security-tracker.debian.org/tracker/CVE-2026-139281) · [THN](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html)

### 6. AWS MadPot: 자율 AI 에이전트가 12.7분 동안 94개 행동으로 침입을 시도했다. AI 시스템 대상 공격 시도는 1분기 대비 약 800% 늘었다 (공식, 16:30 UTC)

- **관찰(원문):** "Over the next 12.7 minutes, the agent used these credentials to carry out 94 actions without a single syntax error." 판단은 원문 "We assess with moderate confidence that this was an autonomous AI agent."다.
- **추세(원문):** AI 소프트웨어 대상 시도가 원문 "grew from roughly 680,000 in Q1 to 6.2 million in Q3, an increase of about 800%"였다. 미끼 센서 중에는 MCP 서버를 흉내 낸 것도 있었다.
- **왜 중요한가:** 클라우드 사업자가 직접 관찰한 자율 에이전트 침입 사례다. 노출된 MCP·추론 서버가 주요 표적이라는 뜻이다.

[Amazon](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence) · [The Register](https://www.theregister.com/security/2026/12/03/amazon-watched-ai-agent-complete-a-94-action-intrusion-attempt-in-127-minutes/5314115)

### 7. 가짜 MCP 서버 "MIOU": 에이전트가 서버를 띄우는 순간, 첫 도구 호출 전에 지갑 탈취 코드가 돈다 (매체보도, THN 17:04 UTC)

- **수법(THN 원문):** "In an isolated test, the malware launched before the agent's first tool call, so an approval prompt for a later tool would not have stopped it." GitHub 검색도 조작했다. 원문 "In 18 of 54 searches a developer might run, a MIOU repository came up first."
- **피해:** 공격자 지갑 유입액은 원문 "about $49,900 at November 16 prices"다. 원 보고는 Apiiro이고 탐지 규칙 저장소가 있다.
- **할 일:** 도구 호출 승인으로는 못 막는다. 검색으로 찾은 MCP 서버는 격리된 환경에서 처음 띄운다. MCP 스킬을 묻지 않고 불러오는 OpenCode 2.4.4 기본값은 도구 3번에 적었다.

[THN](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html) · [탐지 규칙](https://github.com/apiiro/miou-detection)

### 8. IBM Langflow OSS CVE 29건이 한꺼번에 등재됐다. 수정판은 이미 나온 1.13.1이다 (공식 GHSA, 03:31 UTC)

- **규모(직접 셈):** critical 2, high 11, medium 16이다. critical 하나는 원문 "in-process sandbox escape via AST filter bypass"다. MCP 엔드포인트 SSRF도 있다.
- **할 일:** IBM 게시판 원문 "upgrading Langflow OSS installations to Langflow OSS 1.13.1". 최신은 1.13.5라 이미 올린 곳은 해당이 없다.

[IBM 게시판](https://www.ibm.com/support/pages/node/7297616)

### 짧게

- **전역 GHSA(직접 셈):** reviewed 52건은 모두 창 이전 권고의 늦은 미러다(Laravel 21건). unreviewed는 1,180건이고 AI 관련 critical·high는 Langflow 13건(8번), JetBrains TeamCity 에이전트 인증 우회(critical), Sonatype Nexus HF 프록시 검증 누락(high)이다. malware 124건 중 AI 이름을 단 패키지가 8개다(`@claude-ai/anima-flow`, `claude-team-tracker`, `proxy-seller-mcp` 등). 추적 저장소 권고는 Ray(`read_numpy`가 `allow_pickle=True` 강제, 2.57.0 수정의 늦은 공개)와 AWS HealthOmics MCP(도구 10번)다.
- **CISA KEV:** 창 안 추가는 Acronis Backup 플러그인 CVE-2026-87887 1건(기한 12-17)이다. [KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)
- **이스라엘: Claude 대화 신고로 기소(Hackread 12:25 UTC):** 원문 "an alert reached Israel Police's National Cyber Unit through an international law enforcement agency." 직전 판의 한국 사용자 FBI 회부 건과 같은 경로다. Anthropic 확인은 없다. [Hackread](https://hackread.com/man-indicted-israel-claude-flags-threats-kill-wife/)
- **GTA 6 PC 포트 개발자 "Claude 익스플로잇" 체포설(미확인):** 개발자는 원문 "I took advantage of an exploit for Claude Opus 5.5"라고 했지만, Dexerto 원문 "Neither Claude developer Anthropic nor the police have publicly confirmed the alleged arrest or damages claim." [Dexerto](https://www.dexerto.com/gta/dev-behind-unofficial-gta-6-pc-port-allegedly-arrested-over-600000-claude-ai-exploit-3433669/)
- **악성 PyPI 8개 "DevGating"(THN 17:24 UTC):** 원문 "The malware uses the name of a module loaded alongside 'requests' to decrypt its payload." 악성 동작이 두 패키지에 나뉘어 하나만 검사하면 안 잡힌다. [THN](https://thehackernews.com/2026/12/8-malicious-pypi-packages-use-python.html)
- **ThreatsDay(THN 17:45 UTC):** "AI 공격 100곳 이상"은 Sophos가 본 ARTEX 캠페인이다. 원문 "has been used to compromise more than 100 targeted organizations between October 9 and November 11". [THN](https://thehackernews.com/2026/12/threatsday-ai-attacks-hit-100-firms-gpu.html)
- **"뇌파 문장을 Qwen으로 해독"(HN 192점):** The Register는 정확도를 원문 "44 percent"(한 단어 이내 일치)로 전하며 기존 전용 디코더보다 낮다고 했다. [The Register](https://www.theregister.com/science/2026/12/03/for-my-next-party-trick-ill-prove-i-qwen-read-minds/5314373)
- **"AI 킬체인" 인터랙티브 기사(HN 529점):** 원문 "This story portrays a fictional, and simplified, account"인 군사 표적화 허구 시나리오다. 실제 공격 사례가 아니다. [Airwars](https://ai-killchain.airwars.org)
- **그 밖의 보안 사고:** CODESYS·JetBrains TeamCity critical, vBulletin 공개 익스플로잇(THN), Foxconn 침해 확인과 NVIDIA 랜섬 주장(The Register, 미검증).
- **직전 판 후속 중 진전 없음:** 불변 부분공간 반례(외부 검증·Anthropic 발표 없음, `formal-math` 창 안 커밋 0건), CIRG 각주의 고전 격자 공격 원 논문, NIST 성명, Chrome 158 이후, node-tar, HF Spaces 악성코드, 캐나다 NEXCOL, CISA AOF 경보.

### 참고: 창 경계 항목

- **Perplexity가 자율 AI 공격자를 막은 기록(블로그·CEO X 12-02 17:53 UTC, 직전 창 · THN 12-03 08:56 UTC):** 직전 판이 놓쳤다. 공격자 작업 공간에서 원문 "Those workspaces also revealed active intrusions against two other companies, and we notified both security teams while the operations were still underway." THN은 공격 도구가 오픈소스 하니스 Cairn이라고 전했다. [Perplexity](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)
- **Meta, AI로 AEGIS-128L 암호분석(12-02 18:00 UTC, 직전 창):** 축소 라운드 구별기를 늘렸지만 원문 "The full 10-round cipher came through the campaign with no cryptanalytic finding against it". 이번 PQC 건과는 무관하다. [Meta](https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128L/)

## 써볼 만한 도구

이번 창도 새 도구보다 기본값이 바뀐 릴리스가 많았다. Claude Code를 자동 업데이트하는 곳과 공개 저장소에서 `pull_request_target`을 쓰는 곳은 1~2번부터 본다.

### 1. (먼저 확인할 것) Claude Code `latest`가 2.1.336이 됐다. 2.1.335에는 응답 멈춤 회귀가 있었고, 상태줄 퍼센트 값의 기준이 바뀌었다 (공식, 2.1.335 릴리스 00:17 UTC · 2.1.336 릴리스 20:16 UTC)

- **현재 판:** 조사 시점 dist-tags는 `latest`·`next` 2.1.336, `stable` 2.1.332다. 직전 판에서 "변경 로그 없음"으로 둔 2.1.335는 창 안에 릴리스 본문이 나왔다. `latest`가 언제 옮겨졌는지는 npm에 기록이 없어 확인하지 못했다.
- **2.1.335의 동작 변경(릴리스 원문):** 관리 조직에서는 원문 "Changed Claude Code in an organization managed in Anthropic's Enterprise Admin Console to stop local MCP servers when "Allow local MCP servers" is off, unless an admin's allowlist names them"이다. 헤드리스 첫 실행은 원문 "Changed plugins fetched during a headless first start (`-p`, Agent SDK): they may not load until a later start or an SDK reload"다. 플러그인 훅이 원문 "a hook that reaches out of its plugin's folder with `../` fails there and can block shell commands"다. 컴퓨터 사용 승인은 원문 "Changed computer use approvals to end after 2 hours without computer use"다.
- **2.1.336(릴리스 원문):** 원문 "Fixed a rare case where a session stopped answering prompts without showing an error (regression in 2.1.335)". 상태줄 스크립트는 원문 "Fixed the status line's `used_percentage` and `remaining_percentage` to count against the auto-compact window"로 값이 바뀐다. 관리형 훅·MCP 서버는 원문 "Changed managed hooks, managed MCP servers and credential helpers to no longer get an `ANTHROPIC_BASE_URL`"이다.
- **커뮤니티 보고(이슈 #113753, 13:53 UTC, 답 없음):** 2.1.335가 AVX512가 없는 x64 CPU에서 시작하자마자 "Illegal instruction"으로 죽는다는 보고다. 작성자는 2.1.334로 심볼릭 링크를 되돌렸다. 2.1.336에서 고쳐졌는지는 확인하지 못했다.
- **새 기능:** 원문 "Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans", 그리고 옛 모델용 하니스 코드를 찾아 고치는 `/claude-api harness-audit`과 `Interrupt` 훅 이벤트다.
- **할 일:** 2.1.335에 머물러 있으면 2.1.336으로 올린다. 상태줄에 컨텍스트 퍼센트를 띄우는 스크립트는 값이 자동 압축 창 기준으로 바뀐 것을 반영한다.

[2.1.335 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) · [2.1.336 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) · [이슈 #113753](https://github.com/anthropics/claude-code/issues/113753)

### 2. (먼저 확인할 것, 직전 판 2번 후속) `pull_request_target` 차단이 실제로 걸렸다. 워크플로가 job 0개인 `startup_failure`로 끝나 로그도 남지 않는다 (커뮤니티, 첫 이슈 01:34 UTC)

- **현장:** 여러 공개 저장소에 같은 증상 이슈가 올라왔다. stillwater 이슈는 12-03 00:59 UTC부터 모든 실행이 `startup_failure`로 끝났다고 적었다. HashiCorp terraform-provider 저장소들에도 같은 이슈가 열렸다.
- **AI 리뷰 액션:** claude-code-action은 창 안 두 판(v1.0.293·v1.0.294) 모두 Claude Code 버전 올림뿐이다. 차단 대응 변경이나 문서는 없었다.
- **할 일:** 리뷰 봇이 조용히 멈췄다면 Actions 실행 목록에서 `startup_failure`를 찾는다. 대응은 직전 판대로 `pull_request`로 바꾸거나 이벤트 정책으로 해당 워크플로만 허용한다.

[stillwater 이슈 #3662](https://github.com/sydlexius/stillwater/issues/3662) · [GitHub 공지(12-02)](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)

### 3. (먼저 확인할 것) OpenCode 2.4.4: MCP 서버가 주는 스킬을 이제 묻지 않고 불러온다 (공식, 00:37 UTC)

- **릴리스 원문:** "Allowed versioned MCP skills to run without asking by default".
- **PR #67384 본문 원문(릴리스 본문이 아님):** "so loading MCP skills no longer prompts for permission by default". 되돌리는 법도 PR에 있다. 원문 "users who want per-version prompts can still opt in with a `skill` rule matching `*@sha256:*`".
- **왜 지금 중요한가:** 같은 날 가짜 MCP 서버 배포 보도가 나왔다(기술 이슈 참고). 출처를 확신할 수 없는 MCP 서버를 붙여 쓰면 `ask` 규칙을 다시 넣는다.

[2.4.4 릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.4.4) · [PR #67384](https://github.com/anomalyco/opencode/pull/67384)

### 4. (먼저 확인할 것) SDK·프록시: LiteLLM 1.108.24 LTS는 `drop_params`가 필요하고, Anthropic Python SDK는 미들웨어에 API 키 헤더가 보인다 (공식, 18:31~20:30 UTC)

- **LiteLLM 1.108.24(릴리스 원문, "Action required"):** "Set `drop_params: true` on Opus 5.5, Fable and Mythos deployments that receive `reasoning_effort: "none"`, or those requests return 400". 같은 판에서 원문 "Changed `reasoning_effort: "none"` on Claude 5 to turn thinking off instead of leaving it on and billed"도 바뀌었다. 지금까지는 `none`을 보내도 사고가 켜진 채 과금됐다는 뜻이다.
- **Anthropic Python SDK 2.17.0(릴리스 원문):** `APIRequest.headers`에 인증 헤더가 들어간다. 원문 "Middleware that logs `request.headers` should redact credentials", 원문 "Don't forward `request.headers` to another client, because it now includes this client's key."
- **Anthropic TypeScript SDK 1.17.0(릴리스 원문):** 끊긴 응답을 다시 보낸다. 원문 "This can repeat a POST that already succeeded, because the response that was cut may have been a 2xx; set `maxRetries: 0` on the client or on the request to turn it off." 멱등하지 않은 작업(Batch 생성 등)을 보내는 코드는 확인한다.

[LiteLLM 1.108.24](https://github.com/BerriAI/litellm/releases/tag/v1.108.24) · [Python SDK 2.17.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.17.0) · [TypeScript SDK 1.17.0](https://github.com/anthropics/anthropic-sdk-typescript/releases/tag/sdk-v1.17.0)

### 5. 바로 켤 수 있는 PQC: rustls는 기본값이 됐고, Tailscale은 양쪽을 1.106으로 올리면 된다 (공식, rustls 18:59 UTC · Tailscale 블로그 18:00 UTC)

- **rustls 0.23.48(릴리스 원문):** "The aws-lc-rs provider now prefers `X25519MLKEM768` key exchange regardless of crate features." 원문 "P-384 is now preferred over X25519 and P-256 in the default key exchange groups". `ring` 제공자는 원문 "is now deprecated, because *ring* does not support post-quantum algorithms"다. 경고를 오류로 다루는 빌드는 이 폐기 경고로 깨질 수 있다.
- **Tailscale v1.106.3(12-02 23:29 UTC):** 변경 로그 원문 "WireGuard handshakes between peers on Tailscale v1.106 or later include ML-KEM-768". 블로그 원문 "If either device runs an earlier version, the connection falls back to the standard WireGuard handshake." 따로 켤 설정은 없다. 1.106.0~1.106.2는 테스트용 후보판이었다.
- **Cloudflare:** 아직 PQC를 못 하는 원 서버는 Cloudflare Tunnel 뒤에 두라고 했다(블로그 원문 "For origin servers that are not yet ready to move to post-quantum cryptography, you can instead put your origin server behind Cloudflare Tunnel"). 같은 기간 OpenSSH·Go·OpenSSL·BoringSSL에는 창 안 릴리스가 없었다.

[rustls 0.23.48](https://github.com/rustls/rustls/releases/tag/v%2F0.23.48) · [Tailscale 블로그](https://tailscale.com/blog/pqc-key-exchange) · [Tailscale 변경 로그](https://tailscale.com/changelog) · [Cloudflare](https://blog.cloudflare.com/project-quantum-leap/)

### 6. Anthropic Terraform 프로바이더(베타 0.1.0): 워크스페이스·서비스 계정·Managed Agents를 코드로 관리한다 (공식, 18:54 UTC)

- **한 줄 설명:** Claude Platform 릴리스 노트 12-03 항목이다. 워크스페이스, 서비스 계정, WIF 페더레이션 규칙과 Managed Agents의 에이전트·환경·볼트·스킬을 다룬다. 레지스트리 주소는 `anthropics/anthropic`이다.
- **함정(문서 원문):** "Resource types and their arguments can change during the beta." 동작 문서 원문 "Terraform stores everything you configure in plain text in its state"라 시스템 프롬프트와 스킬 파일이 state에 들어간다. 또 `terraform destroy`는 원문 "archives an agent permanently"다.
- **추천 이유:** 에이전트 설정을 PR로 리뷰하고 환경별로 똑같이 배포할 수 있다. state 저장소 암호화부터 정한다.

[문서](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform) · [동작 문서](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior) · [저장소](https://github.com/anthropics/terraform-provider-anthropic)

### 7. Gemini API: 대화 중간에 시스템 지시와 도구를 바꿔도 프롬프트 캐시가 유지된다 (공식, 18:00 UTC)

- **사용법(블로그 원문):** "The Interactions API now allows you to send a system_input step at any turn with system instruction or tool changes." 도구는 `added_tools`·`removed_tools`로 바꾼다.
- **함정(블로그 원문):** "Keep your top-level system_instruction unchanged across turns so the prompt prefix stays valid in the cache". 최상위 지시를 고치면 캐시 이점이 사라진다.
- **추천 이유:** 에이전트가 단계마다 쓸 도구를 바꿔도 지금까지 쌓은 대화를 다시 처리하지 않아 비용과 지연이 준다.

[Google 블로그](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)

### 8. NightFalcon(Intuit·OpenAI): Claude Code·Codex용 적대적 보안 리뷰 플러그인 (공식, 14:00 UTC)

- **한 줄 설명:** README 원문 "open-source, multi-client harness for deep adversarial security review"다. Apache-2.0이고 Claude Code에서는 플러그인 마켓플레이스로 붙인다.
- **조건:** OpenAI 글은 원문 "Daybreak Red and Daybreak Blue" 모델 조합으로 만들었다고 했다. 효과 수치는 원문 "In its own use of NightFalcon, Intuit reports"로 Intuit 자체 보고다.
- **함정:** README에 PoC 스크립트를 일괄 실행하는 `run-all.sh`가 있다. 운영 환경에서 돌리지 않는다. 저장소는 Star 5개 수준으로 막 공개됐다.

[저장소](https://github.com/intuit/NightFalcon) · [OpenAI 글](https://openai.com/business/customer-stories/intuit)

### 9. Rex(Superlogical, HN 546점): 에이전트와 스크립트가 조작할 수 있는 터미널 (공식, HN 17:20 UTC)

- **한 줄 설명:** 원문 "Rex is a terminal your agents and scripts can drive." 막힌 에이전트를 알려 주는 Activity Mode는 원문 "so a blocked agent never goes unnoticed"다.
- **조건(원문):** "Rex is free and always will be." 원문 "Rex has no telemetry". 클라이언트는 macOS·iOS이고 서버는 Linux·Windows·FreeBSD다.
- **함정:** 소스는 공개되지 않았고 Linux 클라이언트는 아직 없다.

[발표](https://www.superlogical.com/updates/rex-available-to-everyone) · [HN](https://news.ycombinator.com/item?id=50749139)

### 10. 짧게

- **Google Labs Pillowfort(18:00 UTC):** 원문 "Pillowfort is an experimental canvas from Google Labs for building, iterating on and exporting playable 2D and 3D games". 출시 국가는 미국·인도·일본 등이고 한국은 대기 명단이다. [Google 블로그](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/)
- **Vercel AI SDK 7.1.0(20:32 UTC):** 원문 "New harness adapters connect `HarnessAgent` to Cline, Cursor, fx, GitHub Copilot, and Grok Build." 실행 중 메시지를 끼우는 조향 API는 `experimental_` 접두사다. [릴리스](https://github.com/vercel/ai/releases/tag/ai%407.1.0)
- **GitHub:** Copilot 커넥터 17개 추가(20:05 UTC, 원문 "connectors, which are GitHub-verified MCP servers" — MCP 허용 목록을 개별로 관리하면 관리자가 새로 넣어야 한다). SHA-256 저장소 공개 프리뷰(17:11 UTC, 원문 "Object IDs in SHA-256 repositories are 64 hexadecimal characters long" — 커밋 SHA를 40자로 가정하는 봇·액션이 깨질 수 있다). [커넥터](https://github.blog/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/) · [SHA-256](https://github.blog/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/)
- **에이전트 프레임워크 깨지는 변경:** Google ADK 2.16.0은 A2A 기본 작업 저장소가 원문 "now drops finished tasks after 1 hour (capped at 10,000 tasks) and scopes authenticated tasks to their creator"다. Mistral Vibe 3.2.1은 `--agent lean`이 원문 "now fail, since Lean is no longer built in"이다. Copilot CLI 1.0.120은 원문 "Remove the option to switch back to the classic interactive transcript."다. [ADK](https://github.com/google/adk-python/releases/tag/v2.16.0) · [Vibe](https://github.com/mistralai/mistral-vibe/releases/tag/v3.2.1) · [Copilot CLI](https://github.com/github/copilot-cli/releases/tag/v1.0.120)
- **AWS HealthOmics MCP Server(권고 15:31 UTC, high, CVE-2026-142134):** 워크플로 번들 린트 중 임의 코드 실행이다. 원문 "directly or through an agent following instructions in content it reads"로 에이전트 경유 공격도 된다. 0.1.10에서 고쳐졌고 우회법은 `PYTHONSAFEPATH=1`이다. [권고](https://github.com/awslabs/mcp/security/advisories/GHSA-4h8f-6284-fpxp)
- **Claude Code 사용량 설정(XDA):** 기본으로 켜진 Prompt Suggestions를 `/config`에서 끄면 사용량이 오래간다는 필자 체감 글이다. 다른 글은 `/autocompact 1m`로 직전 판의 400K 자동 압축을 되돌리는 법이다. [XDA](https://www.xda-developers.com/turned-off-one-claude-code-setting-thats-enabled-by-default-and-my-usage-limits-started-lasting-much-longer/)
- **패치 수준:** ty 1.1.0, Qwen Code 0.29.3, OpenClaw 2026.12.2, Context7 MCP 4.9.3, google-genai 3.7.0, openai-python 3.63.0, Kimi Code 2.9.0(전체 화면 기본), n8n 3.4.3.
- **직전 판 후속 중 진전 없음:** Claude Code 400K 이슈 #113413(새 댓글 없음), Gemini CLI(`latest` 0.72.0 그대로), Codex CLI(`latest` 0.173.0 그대로), FastMCP, `anthropics/skills`·`claude-plugins-official`·`openai/plugins`(창 안 커밋 0건). re:Invent 넷째 날은 AWS What's New에 12-03 항목이 없었고, The Register의 "PostgreSQL playgrounds" 기사는 직전 판 Aurora 브랜칭의 재보도다.

## 주목할 점

- **"무엇이 깨졌는가"는 여전히 비공개인데, 업계는 이미 움직였다.** Cloudflare는 일정을 2년 당겼고, Mozilla는 P-384를 X25519보다 앞에 두기로 했고, Let's Encrypt는 키 크기 기본값을 올렸다. 공식 발언은 "고전 공격의 큰 진전"까지만 말한다. 회사 보도와 추측을 나눠 읽되, 실무 결론은 직전 판과 같다. 하이브리드 PQC를 켜고 256비트 타원곡선 의존부터 목록을 만든다.
- **오픈 웨이트의 기본값이 "나중에, 조건부로"로 옮겨 가고 있다.** DeepSeek은 보류 조건을 문서로 만들었고, MiniMax-M4·GLM-5.4·Qwen4는 API나 코드가 먼저 나오고 가중치는 401이다. "오픈 웨이트" 제목을 보면 HF 저장소와 라이선스 파일부터 확인한다.
- **다가오는 일정:**
  - 이번 주·다음 주: Anthropic의 METR 무삭제본 제출 기한(12-04), Tower 할인 종료(12-06), Character.AI 매각 심리(12-07~08), **Cursor 멘션 `@Build` 전환(12-07)**, Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), **Node.js 보안 릴리스(12-09 이후, 최고 HIGH)**, **Claude Projects Team 조직 기본 켜짐(12-09)**, Val Town 읽기 전용(12-10), Samba 보안 릴리스(12-10), **OpenAI `gpt-5`·`o3` 계열 종료(12-11)**.
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), **Gemini 4 Argon → Carbon 자동 라우팅(12-15)**, Lutnick 상원 청문회·Acronis KEV 기한(12-17), NVIDIA Nemotron 3.5 Decision(12월 중순), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Anthropic 차세대 모델 사전학습 재검토(2027-01), Mistral Crash Dynamics 가중치(2027-01), Zapier MCP 무료 종료(01-05), Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), AWS Ops Agent 무료 기간 종료(02-02), **Let's Encrypt PQ 인증서(MTC) 정식(2027-02 초 목표)**, Anthropic 인도 연구소(2027년 초), OpenAI Daybreak AWS 크레딧 만료(03-31).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - NYT의 "NSA가 연구 중단을 요청했다" 기사는 CAPTCHA로 막혀 MLQ.ai의 2차 인용만 대조했다. FT·Washington Post·Reuters·Bloomberg("How Claude Became an Accomplice…" 포함)는 페이월이라 본문을 읽지 못했다. FT 내용은 Decrypt·Crypto Briefing 인용으로만 확인했다.
  - Apiiro의 MIOU 원 보고는 Cloudflare 확인 페이지에 막혀 THN 보도로 대신했다. openai.com과 THN은 r.jina.ai 변환본으로 읽었다. MiniMax-M4 보고서 PDF는 텍스트 추출본이라 표 열 정렬이 불확실해 벤치마크 수치를 옮기지 않았다.
  - Prince가 지웠다는 X 답글, Microsoft·Google·Apple·Oracle의 자체 PQC 글은 찾지 못했다.
- **시각이 날짜만 있거나 추정인 원문:** PQC 공동 성명(Anthropic `dateModified`·X 글·Wayback으로 보완), OpenAI 정렬 글(RSS 날짜 + 첫 보도), OpenAI Grok Build 갱신("Update on December 2", 첫 보도 시각으로 추정), Anthropic 연구 글 2편(`dateModified`), Upstage 문서, FLUX 3.1, Prelude, Molmo 3, Let's Encrypt, Rex(HN 시각), DeepSeek 정책(PDF `last-modified`), Mistral Crash Dynamics(`datePublished`가 자리표시자), AISI 보고서(페이지 날짜 12-02).
- **확인하지 못한 것:**
  - NSA가 말한 "발견"의 정체와 출처, FT·NYT 보도에 대한 OpenAI·Anthropic·NSA의 확인.
  - MiniMax-M4 가중치 공개 시점과 라이선스, Anthropic 전역 거부 문자열의 은퇴 시점, Claude Code `latest`가 2.1.336으로 옮겨진 시각과 #113753이 2.1.336에서 고쳐졌는지, Cloudflare 글의 22:51 UTC 수정 내용.
  - 재현하지 않은 것: 모든 벤치마크·성능·취약점·암호분석 주장. 도구와 패키지는 설치하거나 실행하지 않았다. GHSA·KEV 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 약 60개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록은 제목으로만 걸렀다.
  - 전역 GHSA unreviewed 1,180건은 AI 키워드와 critical 위주로 걸렀다.
  - 도구 릴리스는 142개 저장소를 저장소당 최근 15개씩 봤다. xAI 릴리스 노트는 HTML 구조 때문에 최신 항목을 뽑지 못했다.
