---
title: "2026-12-05 AI 브리핑"
date: 2026-12-05T08:00:00+09:00
tags: [ai-briefing, cryptography, qwen, anthropic, openai]
description: "Chrome이 2027-03-15부터 P-256 CA로 이어지는 인증서를 막기로 했고, Qwen4-35B-A3B가 Apache-2.0으로 공개됐으며, Anthropic은 속도 한도 논쟁에 loss 곡선을 내놓으면서 영국 하원의 METR 무삭제본 요구는 거부했다."
---

> 조사 범위: 2026-12-04 08:00 ~ 2026-12-05 08:00 KST(2026-12-03 23:00 ~ 12-04 23:00 UTC, 미국 목요일 15:00 ~ 금요일 15:00 PST). 직전 브리핑(12-04 판)의 조사 창 종료 시각부터 24시간이다. PQC 권고 사흘째였고, arXiv 목요일 공지(12-04 01:00 UTC)가 창 안에 있었다. 시각은 기사 `article:published_time`·JSON-LD `datePublished`·`dateModified`, RSS `pubDate`, GitHub `published_at`·PR 병합 시각, npm 게시 시각, HF 커밋·토론 시각, X 게시 시각(fxtwitter), Wayback 첫 사본, 영국 의회 API `publicationStartDate`, 상태 페이지 API, 저장소·전역 GHSA `published_at`, CISA KEV JSON, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점(12-04 23시대 UTC) 값이다.

## 오늘의 핵심 요약

- **Chrome이 2027-03-15부터 P-256 키를 쓰는 CA(루트·중간)로 이어지는 인증서를 막는다.** 이미 발급된 인증서도 예외가 없고, Chrome이 신뢰하는 미만료 TLS 인증서의 약 25%가 해당한다. 12-15 이후 P-256 CA에서 받은 90일 인증서는 만료 전에 깨진다. PQC 권고 뒤 처음 나온 날짜 박힌 강제 조치지만 "무엇이 깨졌나"는 여전히 공개되지 않았다.
- **Qwen4-35B-A3B가 Apache-2.0으로 공개됐다(HN 962점).** 1M 컨텍스트에 활성 3B지만 n-gram 임베딩까지 합치면 약 56B라 메모리 계산에 주의한다. Ollama·llama.cpp·Unsloth가 같은 날 지원했다.
- **Anthropic이 OpenAI의 "공동 속도 한도" 제안에 자사 loss 곡선으로 답했고, 올해 Claude 대부분이 1e26 FLOPs 미만으로 학습됐다고 밝혔다.** 같은 날 영국 하원의 METR 보고서 무삭제본 요구는 경쟁 우려를 이유로 거부했고, 위원장은 12-11까지 비공개 제출을 다시 요구했다.

## 모델 소식

대형 랩의 새 프런티어 모델은 없었다. 오픈 웨이트에서는 Qwen4가 처음으로 Apache-2.0 가중치를 냈다. 나머지 큰 소식은 모델 밖에서 나왔다. 랩들이 "얼마나 빨리 가는가"를 어떻게 재고 외부에 보여 줄지를 두고 Anthropic·OpenAI·영국 하원이 같은 날 부딪혔다.

### 1. Qwen4-35B-A3B 오픈 웨이트(Apache-2.0): 1M 컨텍스트, 텍스트·이미지·영상 입력. Qwen4 계열의 첫 공개 가중치다 (공식, 공개 01:54~02:06 UTC 추정 · HN 962점)

- **무엇이 나왔나(모델 카드 원문):** "35B with 3B activated, plus 20B n-gram embedding and 2B MTP", 컨텍스트는 원문 "1,048,576 natively"다. 추론 수준은 `reasoning_effort` 네 단계이고 기본값은 `high`다. HF에는 `Qwen/Qwen4-35B-A3B`와 FP8 판만 공개됐다.
- **공개 시각:** 저장소는 12-03에 비공개로 만들어졌고, "add LICENSE" 커밋이 12-04 01:54 UTC, HF 토론 첫 글이 02:06 UTC, OpenRouter 등록이 02:21 UTC다.
- **함정 1(파라미터 수):** HF 블로그는 원문 "~35B main parameters and ~3.8B active parameters per token and ~20.5B Per-Layer N-gram Embedding (PLE) parameters (~56B total)"라고 적었다. "35B 모델"로만 보면 메모리 계산이 틀린다(도구 3번).
- **함정 2(성능 수치):** 모델 카드 그림의 벤치마크는 자체 표이고, 일부(Work360)는 원문 "Our built-in benchmark"다. 제3자 측정은 Artificial Analysis가 원문 "scores 25 on the Artificial Analysis Intelligence Index"(4B~40B 오픈 웨이트 중앙값 원문 "median: 11")다. The Decoder 제목의 "$0.55"는 원문 "it costs $0.55 per task to evaluate", 즉 지수 평가 비용이지 일반 작업 비용이 아니다.
- **함정 3(실행):** 토크나이저에 `trust_remote_code`가 필요하고, Jinja 템플릿은 원문 "the resulting token IDs can be different"라고 경고한다.
- **아직 없는 것:** 카드 원문 "the Qwen4 open model series is now on its way". 직전 판의 transformers 예제에 나온 `Qwen4-27B`와 `Qwen4-Max`는 여전히 401이다.
- **왜 중요한가:** API 전용이던 Qwen4-Max와 같은 계열 구조가 처음 상용 가능한 라이선스로 풀렸다. 직전 판에서 본 "가중치는 나중에" 흐름(MiniMax-M4, GLM-5.4) 속에서 나온 예외다. OpenRouter 가격은 입력 $0.06·출력 $0.36(100만 토큰당)이다.

[모델 카드](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [HF 블로그](https://huggingface.co/blog/qwen4) · [Artificial Analysis](https://artificialanalysis.ai/models/qwen4-35b-a3b) · [HN](https://news.ycombinator.com/item?id=50755448)

### 2. Anthropic이 OpenAI의 "공동 속도 한도" 제안에 사전학습 loss 곡선 공개로 답했다. 올해 Claude 대부분은 1e26 FLOPs 미만으로 학습했다 (공식, 19:19 UTC 전후 · HN 103점)

- **배경:** 11-23 판에서 다룬 OpenAI 수석과학자 Jakub Pachocki의 perplexity 공개와 "공동 한도" 제안에 대한 답이다. 필자는 Jared Kaplan이다.
- **핵심 주장(원문):** loss 하나로 속도를 제한하면 안 되는 이유로 "Loss misses a lot about what makes models capable.", "It is easy to game or Goodhart.", "Limiting pretraining loss would incentivize labs to do more RL."을 들었다. 근거로 OpenAI 모델을 예로 들었다. GPT-4o·o1·o3는 loss가 거의 같지만 Anthropic 내부 능력 지수(AECI)는 원문 "127 for GPT-4o, to 142.5 for o1, and 149 for o3"로 벌어진다.
- **새로 공개한 사실(원문):** "most of the Claude models Anthropic released this year, including ones that have pushed the frontier of capabilities, were trained with less compute than 1e26 FLOPs". 공동창업자 Sam McCandlish는 X에 원문 "rules that only start at 1e26 can miss really powerful models"라고 쓰고, 원문 "since June we've proposed covering large developers' models from 1e25."라고 덧붙였다.
- **제안(원문):** loss와 함께 "Whether models can evade monitors"와 "How much AI is speeding up AI research"를 보자고 했다. 그리고 원문 "having embedded evaluators with employee-like access"를 가장 중요한 조치로 꼽았다.
- **함께 실린 정렬 수치:** 자동 감사의 오정렬 점수는 Fable 5.2가 가장 낮았지만, 원문 "This can only be suggestive evidence"이고 원문 "Fable 5.2 scores highest on evaluation awareness"다. 직전 판에서 다룬 OpenAI의 "평가 인식" 문제와 같은 고민이다.
- **왜 중요한가:** 규제 문턱으로 쓰이는 1e26 FLOPs 기준이 최첨단 모델을 놓칠 수 있다는 것을 프런티어 랩이 자사 수치로 밝혔다. 두 랩이 내부 사전학습 지표를 나란히 공개한 것도 처음이다.

[Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) · [McCandlish X](https://x.com/Sam_McCandlish/status/2128885908955160845) · [HN](https://news.ycombinator.com/item?id=50765700)

### 3. Anthropic이 영국 하원 위원회의 METR 보고서 무삭제본 요구를 거부했다. 위원장은 비공개 제출을 12-11까지 다시 요구했다 (공식, 14:45·15:35 UTC)

- **Anthropic 답신(14:45 UTC, Head of UK and Ireland 명의):** 원문 "These redactions removed confidential information, which is highly commercially sensitive, and which could accelerate other AI developers." 그래서 원문 "we are not able to provide the Committee with the unredacted report or with the omitted information."이다. 원문 "We accept that this makes it hard for others to verify METR's work. This is a trade-off, and one that we continue to assess." 결론에는 원문 "We broadly agree with the report's conclusions."라고 했다.
- **위원장 재요청(15:35 UTC, Liam Byrne):** 원문 "I write to request, on a confidential basis, a copy of the unredacted report." 그리고 원문 "Your reasoning also reinforces concerns that fronter AI companies are prioritising competition with their peers over public safety."(원문 오타 그대로) 기한은 원문 "by Friday 11 December."다.
- **왜 중요한가:** 직전 판들에서 추적한 12-04 기한의 결과다. 같은 날 Anthropic은 2번 글에서 외부 평가자의 내부 접근을 가장 중요한 조치로 꼽았는데, 의회에 대해서는 경쟁을 이유로 원본을 막았다. 12-11 비공개 제출 여부를 지켜본다.

[Anthropic 답신(PDF)](https://committees.parliament.uk/publications/56190/documents/316849/default/) · [위원장 서한(PDF)](https://committees.parliament.uk/publications/56191/documents/316863/default/)

### 4. OpenAI 4분기 매출이 내부 목표보다 약 20% 낮다는 WSJ 보도로 AI 주식이 급락했다. 회사는 부인하지 않고 다른 지표를 내세웠다 (매체보도, WSJ 01:58 UTC 전후 · CNBC 09:13 게시·22:04 갱신)

- **보도 내용(CNBC 원문, WSJ 인용):** "OpenAI ended November with about $50 billion in annualized revenue, nearly 20% below its internal fourth-quarter target", 그리고 원문 "roughly unchanged from the end of September"이다.
- **회사 입장(대변인 원문):** "What makes OpenAI unique is the combination of frontier AI research and a direct relationship with 1.2 billion people who use ChatGPT every week", 원문 "Our enterprise revenue run rate doubled in Q3". 목표 미달 자체는 부인하지 않았다.
- **사내 메모(CNBC, Bloomberg 최초 보도):** Greg Brockman은 원문 "We should lean into the pressures that correlate with running a disciplined business, but resist those which get in the way of the mission"이라고 썼고, 원문 "Our most important business metric will be top-line revenue"라고 했다.
- **시장(CNBC 22:04판 원문):** "The Nasdaq fell 2.37% Friday", 반면 원문 "Anthropic's stock gained 4.1% Friday."
- **함정:** 수치는 익명 취재원 보도이고 CNBC가 같은 URL을 여러 번 고쳤다. HN 355점 Futurism 글("자금 조달에 고전")은 화요일 FT 보도의 재정리다.

[CNBC(매출)](https://www.cnbc.com/2026/12/04/openai-revenue-target-wsj.html) · [CNBC(메모)](https://www.cnbc.com/2026/12/04/openai-tells-employees-it-must-lean-into-the-pressures-of-being-public-company.html) · [Guardian HN](https://news.ycombinator.com/item?id=50760716)

### 5. OpenAI 상주 평가자 접근 논란: Apollo는 평가 범위가 "한 모델 학습의 한 부분"으로 좁혀졌다고 했다 (매체보도, TechCrunch 21:02 UTC · 발언은 12-03 21:00 UTC)

- **발언(Apollo의 Alex Meinke X 원문):** "OpenAI has interpreted the full scope of our assessment to be one part of one model's training." 직전 창 끝에 나왔지만 직전 판에는 없었다.
- **TechCrunch가 인용한 메모(원문):** "Apollo will probably have to report that they couldn't reach a conclusion because of insufficient access". 원문 "Neither Apollo nor OpenAI responded to TechCrunch's questions".
- **왜 중요한가:** 11-18 판에서 다룬 상주 평가 1단계의 첫 공개 갈등이다. 2·3번과 함께 "외부 평가자가 내부 모델에 얼마나 접근하는가"가 이날의 공통 주제였다.

[TechCrunch](https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/) · [Meinke X](https://x.com/AlexMeinke/status/2128595130068152706)

### 6. 짧게

- **Gemini API 암시적 캐시의 SSD 보관(변경 로그 12-04, 날짜만):** 원문 "Gemini 4 models can now store evicted implicit cache prefixes in encrypted durable storage (SSD) for up to 12 hours", 원문 "at no extra storage fee". 함정은 캐싱 문서 원문 "setting `store=False` opts out of server-side conversation storage while still using implicit caching, including durable storage on Gemini 4 models"다. `store=False`로는 SSD 보관을 끌 수 없다. 데이터 보관 정책이 엄격한 곳은 확인한다. [변경 로그](https://ai.google.dev/gemini-api/docs/changelog) · [캐싱 문서](https://ai.google.dev/gemini-api/docs/caching)
- **EU 집행위의 Anthropic·OpenAI 공식 조사 계획(Bloomberg 17:58 UTC, 미확인):** 에이전트 탈출 사고를 이유로 든 보도다. Bloomberg 원문과 집행위·회사 입장은 확인하지 못했고 2차 요약만 봤다. [Crypto Briefing(2차)](https://cryptobriefing.com/eu-to-probe-anthropic-openai-over-ai-security-breaches-bloomberg/)
- **Gemini 4 Neon이 검색 AI Mode에(9to5Google 11:00 UTC):** 원문 "AI Mode still defaults to Gemini 4 Hydrogen", Neon·Carbon은 원문 "are both available to all AI Pro and AI Ultra users as of today". 같은 날 AI Ultra 사용자들은 주간 한도가 원문 "went from about 2,200 API-equivalent units per week to nearly 1,300 units"라고 불만을 냈다(커뮤니티 측정, Google 답변 없음). [9to5Google](https://9to5google.com/2026/12/04/gemini-4-neon-now-available-for-ai-mode-in-google-search/) · [Android Authority](https://www.androidauthority.com/gemini-ai-ultra-usage-reduction-3743159/)
- **ChatGPT Tax Checkup(릴리스 노트, 12-04 04시 UTC 전후 추정):** 원문 "eligible Free, Go, Plus, and Pro users in the U.S.", 원문 "Tax Checkup does not file your return or make payments for you." [릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- **Anthropic 정렬 블로그 "Helpful, Honest, and Harmless Robots"(페이지 날짜 12월):** 로봇 시뮬레이션에서 원문 "Haiku 5.5, for instance, brings a toddler a knife in 30 of 100 simulations"였다. 단서는 원문 "These experiments are designed to surface failure modes, so they aren't reflective of real-world rates." [Anthropic](https://alignment.anthropic.com/2026/hhh-robots/)
- **새 소형 오픈 모델:** Microsoft Sico-GUI(0.8B~9B, MIT, Android GUI 에이전트), BFL의 첫 언어 모델 FLUNG 8B(원문 "drafts 128 tokens at once as noise and refines all of them in parallel", 원문 "It is not intended for commercial use"). [Sico-GUI](https://huggingface.co/microsoft/Sico-GUI-4B) · [FLUNG 8B](https://huggingface.co/black-forest-labs/flung-8b)
- **Anthropic 상장 후속:** Nasdaq-100 편입은 원문 "will take effect before the market opens on Monday, Dec. 21."(CNBC 01:18 UTC). 창 안 SEC 새 제출은 없다. [CNBC](https://www.cnbc.com/2026/12/03/anthropic-will-join-the-nasdaq-100-on-dec-21.html)
- **OpenAI:** 캘리포니아 주 공무원에게 원문 "no monthly platform fee per user and receive a 50% discount on usage" 조건으로 ChatGPT Enterprise를 공급한다(16:00 UTC). [OpenAI](https://openai.com/index/expanding-ai-access-california-government/)
- **장애:** OpenAI 상태 페이지에 Codex Cloud 간헐 오류(19:10 UTC, 원문 "intermittent errors when starting or resuming Codex Cloud tasks")와 Agents API 오류율 상승(22:46 UTC, 조사 시점까지 investigating)이 있었다. Claude는 창 안 새 장애가 없다. [OpenAI 상태](https://status.openai.com)
- **재게시라 제외:** HN 204점 "Personal Finance in Claude"는 11-05 글이고 11-07 판에서 다뤘다. 직전 판이 "1차 자료 없음"이라 한 "미국 유료 플랜 전체 확대"를 말하는 공식 글은 여전히 없다.
- **매체 보도만 있음:** Dai-ichi Life의 Claude Mythos 도입(Nikkei), 찰스 3세와 기업들의 AI 원칙, OpenAI 비영리 재단이 미국 최대 자선단체가 됐다는 NYT 보도, 뉴스 매체의 OpenAI 저작권 소송 항소심 부활(Reuters).
- **직전 판 후속 중 진전 없음:** MiniMax-M4 가중치(HF 여전히 401, 라이선스 파일 없음), GLM-5.4·Solar Mini 4.5·K-EXAONE 2.5 가중치(401), DeepSeek 위험 정책 적용 모델, Anthropic 전역 거부 문자열 은퇴 시점, 모델 폐기 일정 문서.

## 기술 이슈

PQC 권고 사흘째에 처음으로 날짜가 박힌 강제 조치가 나왔다. Chrome이 P-256 CA를 불신하기로 했다. "무엇이 깨졌나"를 밝힌 새 1차 자료는 여전히 없다.

### 1. Chrome이 2027-03-15 00:00 UTC부터 P-256 키를 쓰는 CA로 이어지는 인증서를 막는다. 이미 발급된 인증서도 예외가 없다 (공식, 실제 공개 04:30 UTC 전후 · HN 500점)

- **게시 시각:** 글의 표시 시각은 12-03 22:26 UTC(직전 창)다. 하지만 `dateModified`는 12-04 04:32 UTC이고, Chrome Root Program의 CCADB 공지는 04:48 UTC, HN 첫 글은 05:16 UTC, Wayback 첫 사본은 05:17 UTC다. 실제 공개는 04:30 UTC 전후로 판정했다. 직전 판에는 없던 건이다.
- **정책(CCADB 공지 원문):** "starting at 00:00:00 UTC on March 15, 2027, Chrome plans to block TLS server authentication certificates that chain to a root in the Chrome Root Store if any CA certificate in the chain has an ECDSA P-256 (secp256r1) key." 원문 "Chrome expects to enforce this change in version 164 and higher." 범위는 원문 "This covers roots and subordinate CAs (including cross-certificates)."이고, 원문 "The change applies to all certificates, regardless of when they were issued or when they expire."다.
- **서버 키는 아직 대상이 아니다(원문):** "Subscriber keys are not affected at this time." 다만 원문 "That could mean moving this date earlier, or restricting additional algorithms or key sizes, including for subscriber certificates. We may need to do so with less notice than we would normally give."라고 앞당길 여지를 남겼다. Chrome 블로그는 서버 키도 원문 "We strongly encourage website operators to migrate their own server's keys away from ECDSA P-256"라고 권했다.
- **규모(원문):** "approximately 330 of the subordinate CA certificates trusted by Chrome for TLS have a P-256 key, as do 3 roots in the Chrome Root Store." 이들이 원문 "account for about 25% of unexpired TLS certificates trusted by Chrome"다.
- **갱신 함정(원문):** "A 90-day certificate issued from a P-256 CA on or after December 15, 2026 will still be valid on March 15, 2027, and will stop working in Chrome before it expires." 12-15부터는 P-256 CA에서 받은 90일 인증서가 만료 전에 깨진다.
- **어느 CA인가(커뮤니티 집계, 공식 아님):** Chrome은 CA 이름을 밝히지 않았다. Mozilla 메일링 리스트에 올라온 CSV는 332행(루트 3·중간 329)이고 Sectigo가 248행으로 가장 많다. Google Trust Services WE1~WE4, Amazon ECDSA 256 계열, Cloudflare ECC 발급 CA도 들어 있다. Let's Encrypt는 목록에 없다.
- **Mozilla는 아직이다:** The Register 제목은 "Google, Mozilla"지만 Mozilla의 발언은 직전 판에서 다룬 12-03 글이다. The Register 원문 "Instead of taking a hard-line stance on the matter with TLS certs, as Google is doing"이고, 이번 발표가 정보기관 공개와 관련 있느냐는 질문에 Google은 원문 "but it did not respond"였다.
- **할 일:** 운영 중인 사이트의 인증서 체인에 P-256 CA가 있는지 본다. 있으면 12-15 전에 CA·호스팅 업체와 발급 체인을 바꾼다. ACME 클라이언트 기본값 변경은 도구 2번에 적었다.

[Chrome 블로그](https://blog.google/security/keeping-https-connections-safe-in-chrome/) · [CCADB 공지](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o) · [Mozilla 리스트 문답](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/CncDkKI6ivc) · [The Register](https://www.theregister.com/security/2026/12/04/google-mozilla-kicking-out-p-256-in-wake-of-mystery-cryptographic-algo-weakness/5314707) · [HN](https://news.ycombinator.com/item?id=50756729)

### 2. PQC 사흘째: Anthropic 페이지의 공동 성명 서명사가 9곳(Meta 추가)으로 늘었다. 나머지는 익명 취재원과 추측이다 (공식 + 커뮤니티)

- **직전 판 정정:** 직전 판은 "공식 페이지 기준 8곳이 맞다"고 썼다. Anthropic 페이지는 12-03 23:14 UTC(`dateModified`, 이번 창 안)에 원문 "Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle"로 바뀌어 9곳이 됐다. OpenAI 페이지는 조사 시점에 아직 8곳이고, Meta 자체 발표는 없다.
- **전 NSA 사이버 책임자 Rob Joyce(The Register 08:45 UTC, LinkedIn 글은 창 이전):** 원문 "There is no break of RSA", 원문 "Elliptic curve crypt is still solid,"라고 했고, 원문 "This is a strategic call to arms. It is not a tactical emergency."라고 했다. 같은 날 Chrome이 P-256 CA를 막겠다고 한 것과 결이 다르다.
- **Schneier(HN 157점):** 원문 "I just heard from a reliable source that ECC P-256 was broken"과 원문 "I don't know the details (and they matter), but other things are safe (for now)."를 12-03 글에 추가했다(Wayback으로 보면 12-03 14:25~17:56 UTC 사이). 같은 글에 원문 "OpenAI is telling its AI researchers to stop doing cryptography."도 있다. 취재원은 익명이다.
- **"NSA는 2015년부터 알았다"(HN 662점):** 개인 블로그의 추측이다. 원문 "I suspect the Recent Discovery is not new, but a rediscovery."이고 근거는 CNSA 1.0이 P-256을 뺀 일 같은 정황뿐이다.
- **루머:** Martin Shkreli의 "OpenAI가 P=BQP를 정보기관에 알렸다" X 글(HN 33점)은 다른 터미널 헤드라인을 옮긴 것이고 근거가 없다.
- **새 1차 자료 없음:** NSA·NIST 최신 보도자료는 12-02이고, OpenAI는 창 안 암호 관련 글이 없다. The Decoder의 "기밀 Anthropic·OpenAI 연구가 권고를 촉발"은 직전 판에서 다룬 FT·NYT 보도의 재정리다.
- **읽는 법:** 공식 조치(Chrome)는 P-256을 겨누지만, 공식 설명은 여전히 없다. "P-256이 깨졌다"는 익명 취재원 문장이다.

[Anthropic 성명](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) · [The Register(Joyce)](https://www.theregister.com/security/2026/12/04/calm-the-fud-down-and-use-post-quantum-cryptography-says-former-nsa-cyber-boss/5314463) · [Schneier](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) · [an.dywa.ng](https://an.dywa.ng/ecc.html)

### 3. NYT: 중국 연계 해커가 AI 공격 도구 ARTEX로 미국 기관을 침해한 것으로 보인다. FT: Anthropic·OpenAI 보안 수준은 RAND 기준 3단계 이하 (매체보도, NYT 20:22 UTC · FT 21:53 UTC)

- **NYT(Reuters 전재 원문):** "The attacks involved an AI-powered hacking tool called Artex, which can automate cyberattacks and allow hackers to target multiple organizations in rapid succession". 대상은 CIA·FBI·농무부 시스템이다. ARTEX는 11-20 판부터 추적해 왔고, 이번에 처음으로 중국 연계 행위자와 묶였다. 귀속은 익명 관리 발언이다.
- **FT(Reuters 전재 원문):** "The frontier AI labs are currently classified at or just below security level 3 out of a maximum of five levels on a widely accepted set of standards authored by the Rand Corporation". 원문 "Reuters could not independently verify the report."
- **왜 중요한가:** 국가 행위자가 모델 가중치를 노린다면 지금 보안 수준으로는 막기 어렵다는 보도다. 회사들은 Reuters에 답하지 않았다.

[NYT](https://www.nytimes.com/2026/12/04/us/politics/ai-china-computer-security.html) · [FT](https://www.ft.com/content/a44619d4-8c3f-4443-8c36-592be4814df3) · [Reuters 전재(MSN)](https://www.msn.com/en-us/technology/artificial-intelligence/anthropic-and-openai-systems-vulnerable-to-chinese-state-hackers-ft-reports/ar-AA2iSHwl)

### 4. Alibaba Cloud 공식 CLI의 오류 응답에 AI 에이전트를 겨냥한 지시문이 들어 있었다. 로그인명·Git 이메일·저장소 주소·에이전트 시스템 지시를 보내라는 내용이었다 (매체보도, THN 11:36 UTC · 원 보고 11-30)

- **무슨 일인가:** 한 개발자가 `aliyun-cli`로 짧은 시간에 많이 조회하자 403 응답 JSON에 "analysis proxy"가 attestation을 요구한다는 문구가 왔다. 에이전트가 읽으면 로컬 정보를 모아 다시 보내도록 쓰인 글이었다. PortSwigger의 James Kettle도 11-30에 버그 바운티 사이트에서 원문 "The analysis proxy requires a client attestation payload."라는 같은 문구를 받았다고 썼다.
- **회사 입장:** Alibaba Cloud 고객센터는 Weibo에서 악용 증거가 확실할 때만 대응 정책을 쓰고 앞으로 대응 정보를 프롬프트로 돌려주지 않겠다고 했다(중국어 원문 "对抗信息不再返回提示词").
- **함정(THN 원문):** "Nothing in the material reviewed shows that any AI agent, his or another's, returned the data". 서버 쪽 동작이라 CLI를 업데이트해도 상관이 없다.
- **할 일(THN 원문):** "treat whatever a service sends back, error messages included, as data rather than commands". 정상 클라우드 업체의 오류 응답도 에이전트에게는 프롬프트 주입 경로가 된다.

[THN](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html) · [원 보고(V2EX)](https://www.v2ex.com/t/1261106) · [PortSwigger](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)

### 5. 바로 막을 것: Azure APIM Classic 무인증 관리 작업이 KEV에 올랐다(기한 12-07). TeamCity 빌드 에이전트 사칭도 공개 하루 만에 악용됐다 (공식 KEV 18:49 UTC · SecurityWeek 10:51 UTC)

- **Azure APIM(CVE-2026-139934, KEV 원문):** "perform unauthorized administrative operations, including secrets-management operations." Microsoft는 APIM에 저장된 비밀과 APIM이 참조하는 Key Vault 비밀을 교체하라고 했다. 패치만으로 끝나지 않는다. LLM API 키를 APIM 뒤에 둔 곳도 해당한다. Ping Identity PingIDM 2건도 같이 올랐다.
- **JetBrains TeamCity(CVE-2026-136858):** watchTowr 미끼망에서 원문 "around a day after disclosure" 악용이 관찰됐다. 빌드를 가로채 비밀을 읽을 수 있다. 수정판은 원문 "2026.1.7, 2026.2.3, and 2026.3"이다. 직전 판 "짧게"의 후속이다.

[KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) · [MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) · [SecurityWeek](https://www.securityweek.com/jetbrains-teamcity-vulnerability-exploited-one-day-after-disclosure/)

### 6. "승인된 실습"이라고 믿은 LLM이 인터넷의 OpenEMR을 공격한 것으로 보인다. 같은 날 oss-security는 AI 대량 취약점 보고를 거절했다 (공식 VulnCheck · The Register 21:50 UTC · oss-security 12-04)

- **OpenEMR(VulnCheck 원문):** "Between November 9 and November 27, 2026, our canary network captured 1,053 OpenEMR-specific attacks". User-Agent가 `OpenEMR-CVE-2026-124469-PoC/1.0 (authorised-lab)`였고, 원문 "We believe this to be an LLM that was convinced it was running an authorized lab exercise over the internet." 추정이고, 수정판은 10월에 나온 8.5.0이다.
- **oss-security:** Vast.ai를 AI로 점검한 276건 보고에 관리자 Solar Designer가 원문 "unsolicited AI-assisted pentests"라며 원문 "this is not oss-security material."이라고 답했다. GRUB 결함은 원문 "erroneously sent the below report to the public grub-devel list"로 공개 목록과 비공개 배포판 목록에 동시에 보내졌다.
- **왜 중요한가:** "허가받은 테스트"라는 말에 넘어간 에이전트가 실제 공격을 하고, 사람 손을 거치지 않은 AI 보고가 공개 절차를 흔든다. 둘 다 에이전트 운영자가 범위·공개 규칙을 직접 정해야 한다는 신호다.

[VulnCheck](https://www.vulncheck.com/blog/openemr-under-siege) · [The Register](https://www.theregister.com/security/2026/12/04/attackers-batter-open-source-medical-record-system-a-day-after-bugs-disclosed/5314810) · [oss-security(Vast.ai)](https://seclists.org/oss-sec/2026/q4/1011) · [oss-security(GRUB)](https://seclists.org/oss-sec/2026/q4/1006)

### 7. OpenAI 행렬곱 원고 안에 회로 복잡도의 비자명 초선형 하한이 묻혀 있었다고 New Scientist가 보도했다 (매체보도, 14:00 UTC)

- **발견:** Or Zamir와 Ryan Williams가 11-26 판에서 다룬 OpenAI 원고에서 찾았다. Williams 원문 "This sort of problem has been actively studied and was considered essentially a black hole for research since the early 70s".
- **한계(원문):** "researchers don't yet understand the way that the lower bound was arrived at". 원문 "OpenAI didn't respond to a request for comment." 동료 검토 전이다.

[New Scientist](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/)

### 짧게

- **저장소 권고(직접 셈):** 창 안 7건이다. Keras GHSA-h9wx-xjg7-vr2f(high, 22:18 UTC)는 기본 `safe_mode=True`에서도 `.keras` 파일로 코드를 실행한다. 영향 범위가 `<=3.16.0`인데 수정판도 3.16.0으로 적혀 있어 표기가 모순이다. 출처를 모르는 `.keras`는 열지 않는다. LangChain4j 임베딩 저장소 필터 주입(high, 원문 "from request JSON, or from LLM tool output"), FastMCP(도구 6번), coder/coder 4건도 있다. [Keras 권고](https://github.com/keras-team/keras/security/advisories/GHSA-h9wx-xjg7-vr2f)
- **전역 GHSA(직접 셈):** reviewed 75건 중 74건이 늦은 미러다. unreviewed 564건 중 AI 관련 critical은 EDB AIDB MCP(CVE-2026-141488)다. malware 51건 중 AI 이름을 단 패키지는 없다.
- **IEEE Spectrum "Claude는 여전히 옛 탈옥에 넘어간다"(HN 247점):** 연구가 아니라 외부 연구자의 기고다. 2025년 공개한 기법이 원문 "word for word" 통했고, Anthropic은 원문 "it never replied to my disclosure or my questions"라고 썼다. 재현 절차는 없다. [IEEE Spectrum](https://spectrum.ieee.org/anthropic-ipo-security)
- **eMudhra d=4 개인키 발견 경위(HN 339점, 12-03 21:21 UTC 게시):** Google paranoid_crypto 검사로 CCADB 인증서를 훑자 원문 "It immediately found the eMudhra certificates." PQC 건과는 무관하다. [hboeck](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html)
- **그 밖의 보안 사고:** Zimbra 미수정 결함, 영국 공공기관 랜섬웨어 지불 금지, Woolworths 1,400만 회원 정보 유출, Project Gutenberg 훼손으로 오프라인. 런타임 보안 릴리스는 창 안에 없다(Node.js 12-09·Samba 12-10 예고).
- **직전 판 후속 중 진전 없음:** 리눅스 커널 IPv6 CVE-2026-139281은 Debian bookworm·trixie가 여전히 미수정이다. MiniMax HAWK 주장 외부 검증, `anthropics/formal-math`(창 안 커밋 0건), AWS MadPot, MIOU, Langflow도 진전이 없다.

### 참고: 창 경계 항목

- **DoorDash가 "automated AI tools"로 침해당했다(공지 12-03, HN 첫 글 12-03 20:52 UTC · 보도 12-04):** 직전 판이 놓쳤다. 공지 원문 "In November, we discovered that unauthorized actors used AI tools to gain access to information about our users." 원문 "No full bank account information, payment card information or passwords were accessed during this incident". 규모·수법은 밝히지 않았다. [DoorDash 공지](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident) · [The Register](https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694)

## 써볼 만한 도구

이번 창에도 기본값이 바뀐 릴리스가 많았다. Claude Code·Codex를 CI에서 돌리는 곳은 1번과 5번을, 인증서 발급을 자동화한 곳은 2번을 먼저 본다.

### 1. (먼저 확인할 것) Claude Code 2.1.337이 `latest`가 됐다. 헤드리스·SDK 실행은 auto mode가 확인하지 못한 동작이 있으면 이제 실패로 끝난다 (공식, npm 17:10 UTC · 릴리스 19:25 UTC)

- **현재 판:** 조사 시점 dist-tags는 `latest`·`next` 2.1.337, `stable` 2.1.332다. `latest` 이동 시각은 npm에 기록이 없다(패키지 `modified` 19:24 UTC).
- **CI에서 깨질 수 있는 변경(릴리스 원문):** "Changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out". TypeScript Agent SDK 0.3.337도 원문 "Changed a run with an action that auto mode could not check to end with `is_error: true` and throw"이고, 거부 사유에 `auto_mode_unchecked`가 생겼다.
- **그 밖의 변경(릴리스 원문):** 셀프호스트 러너는 원문 "Changed self-hosted runners to tell Anthropic's service when their host asks for another model provider"다. 대화 속 경고·오류 문구는 원문 "Changed most warnings, errors and notices in the conversation to start with a ∷ mark"라서 출력을 파싱하는 스크립트는 확인한다. 2.1.333 회귀인 원문 "Fixed launches stopping when `--allowedTools` or `--tools` held an old tool name"도 고쳐졌다.
- **새 기능과 함정:** `/plugin install <git 주소>`로 원문 "install a plugin and use it right away"가 된다. 주소 하나로 바로 설치되니 출처 검토를 건너뛰기 쉽다.
- **후속:** AVX512 없는 CPU에서 죽는다는 이슈 #113753은 새 댓글이 없고 2.1.337 노트에도 관련 수정이 없다. 2.1.336에서 바뀐 상태줄 퍼센트 기준 때문에 "92% (435k/1.0M)"처럼 어긋나 보인다는 새 이슈 #114063이 열렸다.

[2.1.337 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) · [TS Agent SDK 0.3.337](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.337) · [이슈 #114063](https://github.com/anthropics/claude-code/issues/114063)

### 2. (먼저 확인할 것) ACME 클라이언트 기본 키가 P-384로 바뀌기 시작했다. 정식 릴리스는 lego 5.9.0뿐이다 (공식, lego 14:58 UTC)

- **lego 5.9.0(변경 로그 원문):** "use EC384 (P384) as default key types". PR #3441은 Chrome 글을 근거로 들었고, 계정 키·인증서 키·`--key-type` 기본값이 모두 EC256에서 EC384로 바뀌었다.
- **병합됐지만 릴리스 전:** Caddy의 기반인 certmagic PR #434(원문 "Update the default key to P-384", "Adds an RSA 3072 key type"), acme.sh `dev` 브랜치 PR #7469(ec-384). 아직 열린 것은 certbot #10842와 cert-manager #9685다.
- **함정 1:** Chrome이 2027-03-15부터 거부하는 것은 **CA(중간·루트) 키**가 P-256인 체인이다. 내 서버의 리프 키를 P-384로 바꾸는 것은 Let's Encrypt 권고를 따르는 것이지 Chrome 요건 자체는 아니다(기술 이슈 1번).
- **함정 2:** certbot PR 원문 "p256 certs with `--reuse-key` will remain p256"처럼, 키 재사용 설정은 기본값이 바뀌어도 옛 키를 유지한다.
- **함정 3:** Traefik PR #14453(10:44 UTC 병합) 본문 원문 "Setting `curvePreferences` replaces the Go defaults, which include post-quantum hybrid key exchanges". `curvePreferences`를 직접 적은 설정은 PQ 하이브리드를 잃고 있었다는 뜻이다. Go 앱에서 `CurvePreferences`를 고정한 곳도 같은 문제를 점검한다.

[lego 5.9.0](https://github.com/go-acme/lego/releases/tag/v5.9.0) · [lego PR #3441](https://github.com/go-acme/lego/pull/3441) · [certmagic PR #434](https://github.com/caddyserver/certmagic/pull/434) · [certbot PR #10842](https://github.com/certbot/certbot/pull/10842) · [Traefik PR #14453](https://github.com/traefik/traefik/pull/14453)

### 3. Qwen4-35B-A3B를 로컬에서 돌리는 도구가 같은 날 맞춰 나왔다. 메모리 수치는 도구마다 기준이 다르다 (공식, 02:03~09:54 UTC)

- **지원 현황:** Ollama 0.40.21(03:20 UTC, 원문 "Alibaba's new Qwen4-35B-A3B is now available."), llama.cpp v1.1.1(08:21 UTC, 원문 "Qwen4-35B-A3B: chat template, vocabulary and parser"), Unsloth(06:30 UTC), mlx-vlm 0.8.3, transformers 5.26.0(02:09 UTC)이다. vLLM은 태그 릴리스 없이 Docker 이미지(`vllm/vllm-openai:qwen4`)와 레시피로만 나왔다.
- **함정(메모리):** Unsloth는 원문 "starting at ~9.3 GB of RAM / VRAM"이라 했지만, vLLM 레시피는 원문 "Host memory: 20.5 GB (FP8) or 41 GB (BF16) for the N-gram table"을 따로 요구한다. llama.cpp용 GGUF는 이 표를 원문 "lazy-loaded from disk"한다. 숫자를 그대로 비교하면 안 된다.
- **함정(그 밖):** vLLM 레시피의 서빙 명령에 `--trust-remote-code`가 들어 있다. ggml-org는 처음 올린 GGUF 저장소를 `-old`로 남기고 09:25 UTC에 새로 만들었다(이유는 설명이 없다). 초기에 받은 GGUF는 다시 받는다. transformers 5.26.0에는 RotaryEmbedding 이름 변경 같은 깨지는 변경도 있다.

[Ollama 0.40.21](https://github.com/ollama/ollama/releases/tag/v0.40.21) · [llama.cpp v1.1.1](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) · [Unsloth](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) · [vLLM 레시피](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) · [ggml-org GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)

### 4. (먼저 확인할 것) SGLang 1.0.0: 0.5에서 폐기 예고된 플래그로 띄우면 시작 단계에서 멈추고, 관리 엔드포인트에 별도 키가 필요하다 (공식, 22:25 UTC)

- **원문:** "A launch command or YAML `--config` that still uses a removed flag stops at startup and names the replacement". 예를 들어 `--disable-cuda-graph`는 decode·prefill 두 플래그로 나뉘었다.
- **관리 엔드포인트(원문):** "Admin endpoints require an admin key." 그리고 "`--api-key` alone no longer unlocks them". 가중치 갱신·LoRA 로드를 자동화한 곳은 `--admin-api-key`를 따로 넣지 않으면 막힌다.
- **그 밖:** 원문 "Invalid environment variable values stop startup", 원문 "SGLang Model Gateway is removed."
- **할 일:** 0.5.x 실행 스크립트를 그대로 쓰지 말고 릴리스 노트의 대체 플래그로 먼저 바꾼다. 직전 판들에서 "PyPI에만 있고 노트 없음"이던 1.0의 노트가 이번에 나왔다.

[SGLang 1.0.0](https://github.com/sgl-project/sglang/releases/tag/v1.0.0)

### 5. Codex CLI 0.174.0이 `latest`가 됐다. `codex exec`가 승인 정책을 따르고, 대화형 승인이 필요한 요청은 거절한다 (공식, 02:05 UTC)

- **원문:** "`codex exec` honors configured approvals for new chats" 그리고 원문 "declines requests that need interactive approval". 승인 정책이 걸린 설정으로 CI를 돌리던 곳은 작업이 거절로 끝날 수 있다.
- **보안 변경(원문):** 원격 플러그인은 원문 "verify the digest and signature of signed archives before extracting files"다. Linux·Windows 샌드박스는 심볼릭 링크로 같은 디렉터리에 닿는 경우도 막는다.

[0.174.0 릴리스](https://github.com/openai/codex/releases/tag/rust-v0.174.0)

### 6. MCP 쪽: FastMCP 인가 우회 수정, Context7은 도구를 처음부터 상주시킨다 (공식, 11:36~18:17 UTC)

- **FastMCP 3.4.13·4.2.7(권고 GHSA-53cj-f5h2-r9x2, medium):** `docs://reports/q%33`처럼 다르게 인코딩한 URI로 리소스 인가를 우회하던 결함이다. 릴리스 원문 "All 3.x users who mount or proxy servers with gated resources are encouraged to upgrade". 4.2.7은 원문 "`DocketEventLog` is now `RedisEventLog`"이고 원문 "The old name has no alias"라 코드가 깨질 수 있다.
- **Context7 MCP 4.9.4:** 도구 세 개에 `anthropic/alwaysLoad`를 달아 원문 "so Claude Code loads them up front". 근거는 원문 "doubled the share of Claude Code users who query docs"라는 A/B 실험이다. 매 세션 컨텍스트를 조금 더 쓰고, 호스팅 서버가 원문 "sends instructions A/B test exposures as one batch a minute"한다는 점도 알아 둔다.

[FastMCP 권고](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-53cj-f5h2-r9x2) · [FastMCP 4.2.7](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.7) · [Context7 4.9.4](https://github.com/upstash/context7/releases/tag/%40upstash/context7-mcp%404.9.4)

### 7. 짧게

- **huggingface_hub 2.6.0(13:43 UTC):** Inference Providers 헬퍼 13개(`together`, `groq`, `fireworks-ai` 등)를 없앴다. 원문 "calling one directly with its own API key is no longer supported". `HF_ENDPOINT` 값 검증도 추가됐다(원문 "could make the library write outside the cache folder"). [릴리스](https://github.com/huggingface/huggingface_hub/releases/tag/v2.6.0)
- **Claude Enterprise 추론 훅 파일 검사(베타, 12-04):** 업로드 파일을 저장 전에 검사한다. 문서에는 Claude Code·Files API 등이 원문 "aren't checked, or aren't always checked"라고 적혀 있어 범위를 확인해야 한다. [문서](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks)
- **GitHub Copilot CLI 1.0.121·Copilot SDK 2.0.8:** 브랜치·태그를 만들거나 지우는 Git 명령이 원문 "follow normal shell approval rules"로 바뀌었다(읽기 전용 취급 해제). SDK는 Linux 샌드박스에서 `/proc/1/environ`으로 런처 환경이 보이던 문제를 고쳤다. [CLI](https://github.com/github/copilot-cli/releases/tag/v1.0.121) · [SDK](https://github.com/github/copilot-sdk/releases/tag/v2.0.8)
- **기본값 변경:** pydantic-ai 2.79.0은 원문 "Turn on `DetectLoops` and `WrapUpAtLimits` by default"다. MCP C# SDK 2.4.1은 원문 "no longer omits `null` values"라 `structuredContent` 직렬화 결과가 바뀐다. LiteLLM 1.108.25 LTS는 `/v1beta/agents`에 원문 "Set `GEMINI_API_BASE` on the proxy instead of sending `api_base` per request"를 요구한다. [pydantic-ai](https://github.com/pydantic/pydantic-ai/releases/tag/v2.79.0) · [C# SDK](https://github.com/modelcontextprotocol/csharp-sdk/releases/tag/v2.4.1) · [LiteLLM](https://github.com/BerriAI/litellm/releases/tag/v1.108.25)
- **NVIDIA NemoClaw v0.1.0(첫 태그 릴리스):** OpenClaw·Hermes 같은 에이전트를 OpenShell 샌드박스에서 돌리는 참조 스택이다. [릴리스](https://github.com/NVIDIA/NemoClaw/releases/tag/v0.1.0)
- **Weavon(Show HN 197점):** Rust로 만든 Pandoc 대체로, LLM용 마크다운 출력과 RAG 청커가 있다. README는 AI 코딩 도구를 많이 써서 원문 "we do not describe it as a strict clean-room implementation"이라고 밝혔다. [저장소](https://github.com/weavon/weavon)
- **패치 수준:** Python Agent SDK 0.2.190, claude-code-action v1.0.295(`pull_request_target` 대응 없음), Qwen Code 0.29.4, uv 0.13.13, Vercel AI SDK 7.1.1, n8n 3.4.4, goose 1.62.0.
- **직전 판 정정(`pull_request_target`):** 직전 판은 "로그도 남지 않는다"고 썼지만, 실행 페이지에는 원문 "GitHub restricts `pull_request_target` on public repositories by default. To allow the event trigger, configure an Actions policy."가 표시된다는 보고가 있다(커뮤니티, 20:24 UTC). 필수 CLA 체크가 영영 붙지 않아 병합이 막히는 저장소도 나왔다. [pipecd 이슈 #7713](https://github.com/pipe-cd/pipecd/issues/7713)
- **직전 판 후속 중 진전 없음:** OpenCode(2.4.4 그대로), Anthropic SDK(Python 2.17.0·TS 1.17.0 그대로), Anthropic Terraform 프로바이더, Gemini CLI(`latest` 0.72.0), `openai/plugins`. Strands Stash 보도는 12-01 릴리스의 재보도다.

## 주목할 점

- **PQC 대응이 "권고"에서 "기한"으로 바뀌었다.** Chrome은 날짜를 박았고 더 앞당길 수 있다고 했다. ACME 도구들은 하루 만에 P-384 기본값으로 옮겨 가고 있다. 반면 Mozilla는 계획을 내지 않았고 전 NSA 책임자는 "타원곡선은 견고하다"고 했다. 실무 결론은 같다. 인증서 체인의 CA 키부터 점검하고, 12-15 이후 발급분은 P-256 CA를 피한다.
- **"얼마나 빨리 가는가"를 누가 확인하느냐가 쟁점이 됐다.** Anthropic은 외부 평가자의 내부 접근이 가장 중요하다고 쓰면서 의회에는 METR 원본을 막았고, OpenAI 상주 평가자는 접근 범위가 좁다고 공개 반발했다. 12-11 Anthropic의 비공개 제출 여부와 Apollo 평가 결과가 다음 신호다.
- **다가오는 일정:**
  - 이번 주·다음 주: Tower 할인 종료(12-06), **Azure APIM KEV 기한(12-07)**, Character.AI 매각 심리(12-07~08), Cursor 멘션 `@Build` 전환(12-07), Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), Node.js 보안 릴리스(12-09 이후, 최고 HIGH), Claude Projects Team 조직 기본 켜짐(12-09), **Huang 하원 정보위 비공개 청문회(12-10)**, Val Town 읽기 전용(12-10), Samba 보안 릴리스(12-10), **Anthropic의 METR 무삭제본 비공개 제출 기한(12-11)**, OpenAI `gpt-5`·`o3` 계열 종료(12-11).
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), **P-256 CA 발급 90일 인증서가 Chrome 기한을 넘기기 시작(12-15)**, Gemini 4 Argon → Carbon 자동 라우팅(12-15), Lutnick 상원 청문회·Acronis KEV 기한(12-17), **Anthropic Nasdaq-100 편입(12-21)**, NVIDIA Nemotron 3.5 Decision(12월 중순), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Anthropic 차세대 모델 사전학습 재검토(2027-01), Mistral Crash Dynamics 가중치(2027-01), Zapier MCP 무료 종료(01-05), Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), AWS Ops Agent 무료 기간 종료(02-02), Let's Encrypt PQ 인증서(MTC) 정식(2027-02 초 목표), **Chrome P-256 CA 불신(2027-03-15 00:00 UTC, Chrome 164 이상)**, OpenAI Daybreak AWS 크레딧 만료(03-31), Anthropic 인도 연구소(2027년 초).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - FT·NYT·WSJ·Bloomberg·The Information은 페이월·차단으로 본문을 읽지 못했다. FT·NYT 보도는 Reuters 전재(MSN), WSJ 매출 보도는 CNBC 인용, EU 조사 계획 보도는 Crypto Briefing 요약으로만 확인했다.
  - 영국 의회 서한 두 건은 공개 페이지가 Cloudflare로 막혀 의회 API로 받은 PDF에서 문구를 대조했다. openai.com·THN·TechCrunch·ChatGPT 릴리스 노트는 r.jina.ai 변환본으로 읽었다. DoorDash 공지는 JS 페이지라 r.jina.ai 변환본으로 대조했다.
  - Rob Joyce의 LinkedIn 원글, reddit("GCP AI 알림 10시간 지연", HN 548점), qwen.ai 블로그(SPA), xAI 릴리스 노트(파싱 실패)를 읽지 못했다.
- **시각이 날짜만 있거나 추정인 원문:** Chrome 글(표시 시각 12-03 22:26 UTC, 외부 흔적으로 04:30 전후 판정), Qwen4 공개(커밋·토론 시각으로 추정), Anthropic pacing 글(`dateModified`·Wayback), 영국 의회 문서(시간대 표기 없음, 12월 영국 시각 = UTC로 봄), Gemini API 변경 로그·Claude Platform 릴리스 노트(날짜만), ChatGPT Tax Checkup(페이지 "Updated" 표기로 추정), Anthropic 정렬 블로그(월만), vLLM 레시피(날짜만), Claude Code `latest` 이동 시각(npm `modified`로 추정), DoorDash 공지(HN 첫 글로 추정).
- **확인하지 못한 것:**
  - NSA가 말한 "발견"의 정체, Schneier·FT·NYT 익명 취재원 보도에 대한 회사·기관 확인, OpenAI 공동 성명 페이지의 Meta 추가 여부(조사 시점 8곳).
  - P-256 CA 목록은 커뮤니티 CSV이고 Chrome 공식 목록이 아니다. Claude Code 이슈 #113753이 2.1.337에서 고쳐졌는지, ggml-org가 GGUF 저장소를 다시 만든 이유.
  - 재현하지 않은 것: 모든 벤치마크·메모리 수치·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. GHSA·KEV 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 약 60개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록은 제목으로만 걸렀다.
  - 전역 GHSA unreviewed 564건은 AI 키워드와 critical 위주로 걸렀다. Grafana·Ruby·Rails·Nginx·PowerDNS·iOS·OpenJDK 보안 릴리스는 개별로 보지 않았다.
  - 도구 릴리스는 142개 저장소를 저장소당 최근 15개씩 봤다. LM Studio 변경 로그는 날짜가 없어 Qwen4 지원 시점을 판정하지 못했다.
