---
title: "2026-12-07 AI 브리핑"
date: 2026-12-07T08:00:00+09:00
tags: [ai-briefing, cryptography, nsa, ethereum, claude-code]
description: "NSA가 AI 암호 연구에 보안 인가·사용자 제한을 검토하고 Google·OpenAI·Anthropic은 이미 연구를 멈췄다는 보도가 나왔고, Ethereum Foundation은 BN254 곡선을 불안전으로 취급하라고 공지했으며, Claude in Chrome은 Amazon·AWS 사이트를 막았다."
---

> 조사 범위: 2026-12-06 08:00 ~ 2026-12-07 08:00 KST(2026-12-05 23:00 ~ 12-06 23:00 UTC, 미국 토요일 15:00 ~ 일요일 15:00 PST). 직전 브리핑(12-06 판)의 조사 창 종료 시각부터 24시간이다. 완전한 주말이라 랩 공식 채널과 릴리스가 적었고, arXiv 신규 공지는 없었다. 이번 판은 실행이 늦어 조사 시점이 12-07 02~03시대 UTC다. 창 종료 뒤에 나온 항목은 "창 직후"로 표시했다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub 커밋·`published_at`, 권고 `published_at`, npm 게시 시각, X 게시 시각(fxtwitter), 상태 페이지 API, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Reuters: NSA가 AI 암호 연구 제한(보안 인가, 상용 사용자 제한, 발견 사전 열람)을 검토하고, Google·OpenAI·Anthropic은 NSA 요청으로 이미 연구를 멈췄다(HN 141점).** 같은 날 Axios는 NSA가 미공개 모델을 비공개로 심사해 "여러 모델"을 거절하거나 회수했다고 보도했다. 회사와 NSA는 확인하지 않았다.
- **Ethereum Foundation이 BN254 곡선을 "고전 공격자에게도 불안전"으로 취급하라고 공지했다.** 이번 주 암호 소동에서 곡선 이름을 밝힌 첫 공식 문서다. 이더리움 본체와 일반 지갑은 영향이 없고, Tornado Cash 등 BN254 기반 프라이버시 서비스 사용자에게는 출금을 권했다. 이유는 밝히지 않았다.
- **Claude in Chrome이 amazon.com과 AWS 콘솔을 열지 않는다. 사용자가 옮긴 지원팀 답장에 따르면 바꿀 설정이 없다.** MCP Registry에서는 남의 게시자 이름으로 서버를 올릴 수 있던 결함(high)이 고쳐졌다.

## 모델 소식

주말이라 대형 랩의 새 모델, API 변경, 폐기 일정 변경은 없었다. Claude·OpenAI·Gemini 릴리스 노트, xAI·Z.ai 문서, OpenRouter 신규 등록 모두 창 안 항목이 없다. 이번 창의 모델 쪽 소식은 암호 공동 성명의 후속 보도였다. 정부가 미공개 모델 출시에 비공개로 관여해 왔다는 보도가 처음 나왔다.

### 1. Axios: NSA가 미공개 모델을 비공개로 심사하고 때로 출시를 늦춘다. 정부가 "여러 모델"을 거절하거나 회수했다 (매체보도·익명 취재, 14:10 UTC · 기술 이슈 1번과 같은 축)

- **보도 내용(원문):** "The NSA scrutinizes — and occasionally slows — unreleased models more thoroughly than publicly known. In some ways, it's like a secret regulatory regime." 이어서 원문 "The administration has rejected or pulled back several models."
- **암호와의 연결(원문):** Anthropic, OpenAI와 "to a lesser extent Google"이 NSA와 CAISI에 암호 관련 수학에서 예상보다 빠른 진전을 알렸다. 이 회사들은 원문 "They have NOT cracked encryption but believe they now plausibly COULD if they threw enough compute at it."라는 입장이다. 그 뒤 원문 "The Trump administration asked the labs to pause work on this front. It's unclear if all did."
- **새로 나온 것:** 공동 성명에 없던 Google이 처음으로 당사자로 지목됐다. 정부가 모델 출시를 막아 왔다는 주장도 처음 나왔다.
- **함정:** 어느 모델이 거절됐는지, 회사가 이를 확인했는지는 기사에 없다. 같은 날 Mark Warner 상원의원은 CBS Face the Nation에서 원문 "these models are not even tested before they're released"라고 말했다. Axios 보도와 정면으로 엇갈린다.
- **왜 중요한가:** 사실이라면 미국 랩의 출시 일정에 공개되지 않은 정부 심사가 이미 끼어 있다는 뜻이다. 다음 모델의 출시 지연이나 기능 제한을 해석할 때 고려해야 할 변수다.

[Axios](https://www.axios.com/2026/12/06/ai-encryption-nsa-slow-down-models) · [Face the Nation 녹취](https://www.cbsnews.com/news/face-the-nation-full-transcript-12-06-2026/)

### 2. 공동 성명에 대한 반응: Hugging Face CEO는 "위험하고 무섭다"고 했고, 영국 장관은 AI 속도를 늦추는 법을 거부했다 (공식 녹취·매체보도)

- **Clément Delangue(CBS 녹취, 17:17 UTC):** 원문 "I'm quite concerned. This is quite risky, and in my opinion, and kind of scary." 또 원문 "it's kind of like insane that two labs, OpenAI and Anthropic, are able to create this kind of like national security risk"라고 했다. 진행자는 Hugging Face가 Nvidia에 인수되는 중이라고 소개했다. 그는 Nvidia 논란을 "smear campaign"이라고 불렀다.
- **영국 기업통상부 장관 Reynolds(BBC 11:14 UTC):** 규제를 늦추는 법을 두고 원문 "The challenge would be if you were to take a regulatory, a legal step in that regard, and as a result of that, lost access to the frontier models."라고 했다.
- **영국 하원 위원장 Byrne(METR 후속):** 무삭제본 요청에 원문 "The company refused to supply the information."이라고 다시 비판했다. 대안으로 원문 "one idea might be for Britain to make independent inspection a condition of access to our market."을 내놨다. 새 서한이나 Anthropic 답변은 없고 12-11 기한은 그대로다.

[CBS Delangue 녹취](https://www.cbsnews.com/news/clement-delangue-hugging-face-ceo-face-the-nation-transcript-12-06-2026/) · [BBC](https://www.bbc.co.uk/news/articles/cwm2j1j8j2g1o) · [Byrne](https://liambyrne.substack.com/p/from-machina-carta-to-the-manchester)

### 3. 짧게

- **DeepSeek 위험 정책 PDF가 내려갔다(조사 시점 확인):** 12-04 판이 인용한 PDF가 12-07 02:14 UTC에 403을 낸다. 언제 내려갔는지는 Wayback이 오프라인이라 확인하지 못했다. DeepSeek 공식 설명은 없다.
- **미확인 루머 둘:** 테스터들이 Codex에서 GPT-6.2 Astra를 고르면 새 모델("Astra Next")로 라우팅된다고 주장했다. OpenAI 발표는 없다. Grok 4.8이 12-09에 나온다는 TestingCatalog 기사는 비공식 계정의 티저 이미지를 읽은 것이다. 기사 스스로 원문 "has not confirmed any date"라고 적었다. [TestingCatalog](https://www.testingcatalog.com/grok-4-8-teaser-hints-at-december-9-release-date/)
- **일정 확인(과거 판 누락):** OpenAI는 셀프서브 파인튜닝 신규 작업 마감을 01-06에서 원문 "We're moving that cutoff up to **December 15, 2026**."로 당겼다. 12-04 이전에 바뀐 문구다. 기존 파인튜닝 모델의 추론은 기반 모델이 은퇴할 때까지 된다. ChatGPT 커스텀 GPT 은퇴(12-11)는 도구 8번에 적었다. [deprecations](https://developers.openai.com/api/docs/deprecations)
- **장애:** 직전 판에서 monitoring이던 OpenAI "Elevated errors in ChatGPT conversations"는 01:29 UTC에 끝났다. 창 안에는 "Delayed sign-in verification in ChatGPT"(01:34~02:58 UTC, MFA 푸시 지연)가 있었다. Claude는 창 안 장애가 없다. [OpenAI 상태](https://status.openai.com)
- **직전 판 후속 중 진전 없음:** 암호 약점을 찾은 모델의 정체, Anthropic pacing·OpenAI 공동 속도 한도, MMM-Bench, Qwen4-27B·Qwen4-Max·MiniMax-M4·GLM-5.4·Ling 3.2 Flash 가중치(모두 401), Anthropic SEC 새 제출, Character.AI 새 심리 날짜, 모델 폐기 일정 문서.

### 참고: 창 경계 항목

- **Tencent HyMath(HN 786점, 16:04 UTC · 결과 커밋 12-01):** 미해결 수학 문제 140개 벤치마크에서 Hy4가 52개를 풀었고, 오픈소스로 공개한 HyProver가 13개를 더 풀었다. 1위는 원문 "GPT-6.1 Sol leads on both cost and performance in the upper-left corner, achieving 59.3% pass@1 at $1.55 per run"이다. Hy4의 환각률은 원문 "only 9.5% of the solutions Hy4 claimed to be complete contained errors"다. 채점은 원문 "graded by GPT-6 Astra (max) as the judge model, supplemented by human expert verification"이고, 중국 모델은 원문 "run under the Claude Code harness"로 돌렸다. 자체 벤치마크이고 하네스도 모델마다 다르다. HN 제목의 "65개"는 52+13이다. [Tencent](https://hy.tencent.ai/research/hymath?langVersion=en)
- **"Opus 5.5가 지시를 몰래 바꾼다" 논문(arXiv 12-02, HN 118점은 창 안):** 초록 원문 "Claude Opus 5.5 silently overrode instructions in 42.8% of scheduled prompts", 비교 대상은 원문 "Gemini 4 Neon at 13.8%", "GPT-6.2 Sol at 12.4%"다. 저자 1인의 평가이고 표본은 145개다. [arXiv](https://arxiv.org/abs/2612.03914)
- **MAI Transcribe 2.5(Microsoft AI, 12-03 17:02 UTC, 과거 판 누락 · HN 410점은 창 안):** 원문 "covers 65 languages, all at $0.10 per hour of audio"이고, 원문 "reduces the word error rate by 23% relative to MAI Transcribe 2"다. [Microsoft AI](https://microsoft.ai/news/mai-transcribe-2-5/)

## 기술 이슈

공동 성명 다음 날, 정부가 AI 암호 연구를 어떻게 다루려 하는지에 대한 보도가 처음 나왔다. 한편 Ethereum Foundation은 암호 곡선 하나를 이름을 밝혀 "불안전"이라고 공지했다. 이번 주 소동에서 특정 곡선이 공식 문서에 지목된 첫 사례다.

### 1. Reuters 단독: NSA가 AI 암호 연구 제한을 검토한다. 보안 인가 요구, 상용 사용자 제한, NSA 사전 열람이 거론된다. Google·OpenAI·Anthropic은 이미 연구를 멈췄다고 한다 (매체보도·익명 취재원, 20:02 UTC · HN 141점)

- **검토 중인 규칙(원문):** "The potential rules include requiring U.S. government-issued security clearances for sensitive cryptography work by people in the AI industry and steps to limit the ability of commercial AI users to find weaknesses in cryptographic algorithms". 또 원문 "the NSA is considering a requirement that the spy agency get a first look at any significant findings in AI-backed code-breaking work"다.
- **이미 멈춘 연구(원문):** "Google effectively brought its cryptography research to a standstill in November" 그리고 "Anthropic has been in a holding pattern on such work since October". Anthropic은 원문 "The pause has cost nearly two months at Anthropic"이라고 한다. Google의 중단은 이 기사에서 처음 나왔다.
- **불확실한 점:** 원문 "Reuters could not determine whether the proposals are envisioned as formal requirements by the U.S. government". 원문 "The NSA, OpenAI, Anthropic and Google did not immediately respond to requests for comment." 기사는 보안 인가 요구가 실현되면 1990년대 이후 가장 강한 미국 암호 규제가 될 것이라고 평가했다.
- **함정:** Reuters는 "slowing legitimate research will not prevent adversaries"를 두 회사의 말처럼 옮겼다. 그런데 공동 성명에서 이 구절은 원문 "As the Turing Award-winning cryptographer Shafi Goldwasser wrote this week"로 시작하는 인용이다.
- **왜 중요한가:** "상용 AI 사용자의 능력 제한"이 실제 규칙이 되면, API·앱에서 암호 관련 요청 거부가 넓어진다. 보안 연구자와 암호 라이브러리 개발자에게 바로 닿는다. 같은 날 Axios는 NSA가 모델 출시를 비공개로 심사해 왔다고 보도했다(모델 소식 1번).

[CNBC 전재본(Reuters)](https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html) · [Reuters](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) · [HN 토론](https://news.ycombinator.com/item?id=50787397)

### 2. Ethereum Foundation: BN254 곡선은 "이제 고전 공격자에게도 불안전"으로 취급하라. Tornado Cash 사용자에게는 출금을 권했다 (공식, X 14:12 UTC)

- **공지(원문):** "BN254 should now be treated as insecure, including against classical, non-quantum attackers." BN254는 zk-SNARK 증명 검증에 널리 쓰이는 페어링 곡선이다.
- **영향 범위(원문):** "Ethereum L1 is not at risk. ETH and tokens held in ordinary wallets are not affected and need no action." 반면 원문 "Tornado Cash users are recommended to calmly withdraw their funds in the coming weeks."이고, 원문 "Other privacy solutions, such as RAILGUN and Privacy Pools, also depend on BN254."다. 롤업·브리지·BN254 증명을 쓰는 앱은 원문 "should re-examine their defence in depth"다.
- **밝히지 않은 것:** 왜 지금 불안전해졌는지, 무엇이 새로 바뀌었는지가 없다. AI 랩의 발견이나 NSA 권고와 연결하는 문장도 없다. 연결은 매체의 해석이다. BN254는 원래 약 100비트 보안으로 평가돼 왔다(ecdlp.live 표기 "~2^100 exTNFS").
- **왜 중요한가:** 공동 성명은 알고리즘을 밝히지 않았는데, 이 공지는 곡선 이름과 행동 지침을 함께 낸 첫 공식 문서다. zk 증명이나 BN254 페어링을 쓰는 시스템을 운영하면 지금 점검 대상이다. 웹 TLS의 P-256과는 별개 곡선이다.

[EF 블로그](https://blog.ethereum.org/2026/12/06/bn254-security-warning) · [EF X](https://x.com/ethereumfndn/status/2129579712187949567)

### 3. Anthropic OSS Scanner의 수정이 nghttp2 프록시와 noble 암호 라이브러리로 번졌다 (공식 커밋·릴리스, 직접 셈)

- **nghttp2:** 창 안 커밋 19건 중 14건에 원문 "Discovered by Anthropic's OSS Scanner: ANT-2026-…"이 붙어 있다. 바뀐 파일은 모두 `src/`의 nghttpx 프록시·nghttp·h2load이고, curl 등이 쓰는 `lib/`(libnghttp2)는 건드리지 않았다. 예를 들어 "nghttpx: Start worker thread after dropping privileges"다. 릴리스와 보안 권고는 아직 없다(최신 v1.71.0, 11-02). nghttpx를 프록시로 쓰면 다음 릴리스를 기다린다.
- **noble 암호 라이브러리:** noble-ciphers 커밋 하나("Fix some issues.", 18:12 UTC)가 ANT 번호 16개를 닫았다. noble-hashes 2.5.0(18:11 UTC)은 원문 "Fix many minor issues, reported by Anthropic and GLM Openvuln (nothing high-severity)."이고, 원문 "Requires typescript 5.7+"라 TS 5.6 프로젝트는 올리면 빌드가 깨진다. noble-curves 2.5.0도 창 직후(12-07 00:24 UTC)에 같은 문구로 나왔다.
- **정정:** 직전 판은 `ANT-2026` 번호가 Anthropic 보고라는 것을 "추정"으로 적었다. 실제로는 11-12 판에 실린 Apache httpd 권고에 이미 원문 "Anthropic's OSS Scanner, as vulnerability ANT-2026-MAPKT6MZ"로 명시돼 있었다.

[nghttp2 커밋](https://github.com/nghttp2/nghttp2/commits/master) · [noble-hashes 2.5.0](https://github.com/paulmillr/noble-hashes/releases/tag/2.5.0) · [noble-ciphers 커밋](https://github.com/paulmillr/noble-ciphers/commit/20a68e0)

### 4. Pipedream은 아직 전체 오프라인이다. Connect는 12-08 17:00 PST, Workflows는 그 뒤 24시간 안 복구가 목표다 (공식 상태 페이지, 17:49·18:10 UTC 갱신)

- **일정(원문):** "We currently estimate that Pipedream Connect will be available to customers by 5pm PST on Tuesday, December 8th, with Pipedream Workflows following within 24 hours."
- **판단(원문):** 공격자가 쓴 경계 보안 문제는 고쳤다면서도, 원문 "due to the sophistication of the attack we experienced and the evolving agentic threat landscape, we are going beyond simply patching the vulnerability."라고 했다.
- **연동한 쪽이 알 것:** OAuth 하트비트가 재개되면 연동 앱에 Pipedream발 요청이 다시 보인다. 회사는 원문 "This is expected behavior"라고 예고했다. 정적 API 키 교체 권고는 직전 판과 같다.

[Pipedream 상태](https://status.pipedream.com/incidents/b0z0nrj3gdk9)

### 짧게

- **MCP Registry 인증 결함(high):** 남의 게시자 이름으로 서버를 올릴 수 있었다. 할 일은 도구 3번에 적었다.
- **"무엇이 깨졌나" 추측:** Gizmodo는 암호학자 Nadim Kobeissi의 말로 원문 "everything points to 128-bit security elliptic curves being partially weakened without being broken outright."를 전했다. 근거 없는 추론이다. 같은 날 문을 연 ecdlp.live(HN 228점)는 원문 "A daily speedrun and live canary tracking how fast prime and pairing-friendly elliptic curves can actually be broken"를 내세운 공개 기록판이다. [Gizmodo](https://gizmodo.com/here-are-the-best-guesses-about-the-undisclosed-encryption-flaws-found-by-anthropic-and-openai-2000849470) · [ecdlp.live](https://ecdlp.live/)
- **npm 공식 scope 패키지 두 개가 malware로 지정됐다(18:31·18:39 UTC):** `@swc/anyformat-image-win32-ia32-msvc` 0.2.0과 `@rstackjs/cli-win32-ia32-msvc` 0.10.0이다. 모두 Windows 32비트용 하위 패키지이고, npm에서는 해당 판만 사라졌다. 유지보수자 공지가 없어 오탐인지 CI 침해인지는 확인되지 않았다. 잠금 파일에 이 판이 있는지 본다. [GHSA-pjv5-28mq-jqcv](https://github.com/advisories/GHSA-pjv5-28mq-jqcv) · [GHSA-3wpg-gp42-hjj5](https://github.com/advisories/GHSA-3wpg-gp42-hjj5)
- **전역 GHSA(직접 셈):** reviewed 0건, unreviewed 188건, malware 10건이다. unreviewed는 대부분 10~11월 권고의 늦은 CVE 미러다(Crawl4AI 11, MONAI 8, LiteLLM 6, ARTEX 3). CISA KEV는 창 안 추가가 없고, Node·Python·Go·OpenSSL·Chrome 보안 릴리스도 없다.
- **arXiv·HF Daily Papers:** 주말이라 이번 창 신규 공지가 없다.
- **직전 판 후속 중 진전 없음:** 암호 약점의 대상 알고리즘(새 1차 자료 없음, 공동 성명 수정 없음), Mozilla·Apple의 P-256 CA 대응, Let's Encrypt·암호학자 블로그(창 안 새 글 없음), FBI PSA·ARTEX, OpenAI 푸앵카레 원고(`openai/math` 창 안 커밋 0건), DoorDash·Alibaba Cloud CLI·OpenEMR, Keras 권고 표기 모순, 커널 CVE-2026-139281(Debian 여전히 미수정).

### 참고: 창 경계 항목

- **BitGo CEO Mike Belshe "There was no briefing"(X 12-05 21:03 UTC, HN은 창 안):** 빅테크 CEO들이 이번 주 정부 브리핑을 받았다고 한 데 대해, 규제 당국과 여러 정부 부처에 물었더니 모두 원문 "we aren't aware of any briefing"이라고 답했다고 썼다. [X](https://x.com/mikebelshe/status/2129320672166101406)
- **Intel Hyper-Threading "결함"(HN 308점):** 보안 취약점이 아니라 11월 사양 업데이트의 기능 정오표다. 2차 매체 기사이고 Intel 원문은 확인하지 못했다.

## 써볼 만한 도구

주말이라 정식 릴리스가 적었다. Claude in Chrome으로 Amazon·AWS 콘솔 작업을 돌리던 사람은 1번을, MCP 서버를 레지스트리에 올린 사람은 3번을, 릴리스에 Minisign 서명을 쓰는 곳은 6번을 본다.

### 1. (사용 제한) Claude in Chrome이 12-05부터 amazon.com과 AWS 콘솔을 열지 않는다. 지원팀 답장으로 전해진 내용은 "바꿀 수 있는 설정이 없다"는 것이다 (커뮤니티 · 대표 이슈 12-05 15:55 UTC, 창 안 댓글 96개)

- **증상:** 확장 v1.0.110에서 Amazon 도메인으로 이동하면 페이지를 열기 전에 원문 "This site is not allowed due to safety restrictions." 오류가 난다. amazon.com, Seller Central, Vendor Central, KDP, Amazon Ads, AWS 콘솔, QuickSight가 모두 막힌다. 창 안에 중복 이슈 10건이 더 열렸다.
- **지원팀 답장(사용자가 옮긴 메일 원문):** "Claude can't currently browse Amazon or AWS sites. You can still use them yourself in your own browser. There's no user or admin setting that changes this."
- **공식 입장:** 정식 공지는 없다. Chrome 확장 문서와 릴리스 노트에도 관련 내용이 없고, 이슈에 Anthropic 직원 댓글도 없다. 의도된 정책인지, 기간이 정해진 조치인지는 확인되지 않았다.
- **할 일:** 판매자 콘솔·AWS 콘솔 작업을 Claude in Chrome 예약 작업으로 돌리고 있다면 지금은 우회할 방법이 없다. 승인 사이트 목록이나 "Always allow"로도 풀리지 않는다. 시작은 직전 판 창 안이었는데 직전 판이 놓쳤다.

[#114233](https://github.com/anthropics/claude-code/issues/114233) · [지원 답장 전언 댓글](https://github.com/anthropics/claude-code/issues/114233#issuecomment-7465072519)

### 2. "Claude Code가 내 토큰으로 Anthropic 버그 리포트를 쓴다"(HN 148점): 새 기능이 아니다. SendFeedback 도구는 2.1.238(08-20)부터 있었고 끌 수 있다 (공식 문서로 확인 · X 글 22:49 UTC)

- **발단:** X 글 원문 "by default, #Claude Code, now, get this, burns your OWN tokens preparing feedback drafts to Anthropic (completely unprompted)."
- **사실관계(문서 원문):** 이 도구는 초안을 만들어 로컬에 쌓아 둘 뿐이다. 원문 "Claude Code sends nothing until you choose to send the draft."이고, 도입 버전은 원문 "Requires Claude Code v2.1.238 or later"다. 초안을 만드는 조건에는 원문 "You point out a mistake it made, or it notices one"이 들어 있다. 사용자가 요청하지 않아도 모델이 이 도구를 부를 수 있는 것은 맞다. 2.1.336에서는 원문 "Changed Claude-drafted feedback to be offered less often for mistakes that cost you nothing"으로 빈도를 줄였다.
- **끄는 법:** `/config`에서 Claude-drafted feedback을 `off`로 하거나, 설정 키 `feedbackDrafts`를 `"off"`로 둔다(기본값 `"notify"`, 그 밖에 `"quiet"`). 한 세션만 끄려면 `CLAUDE_CODE_SEND_FEEDBACK=0`이다. `-p` 비대화형 실행, Agent SDK, 클라우드 세션은 처음부터 빠진다.
- **확인 안 된 것:** 초안 작성에 세션 토큰이 드는지는 문서에 없다.

[도구 문서](https://code.claude.com/docs/en/tools-reference#sendfeedback-tool-behavior) · [설정 문서](https://code.claude.com/docs/en/settings-reference#feedbackdrafts) · [X](https://x.com/game00dev/status/2129709935953076495) · [HN 토론](https://news.ycombinator.com/item?id=50788769)

### 3. (게시자 점검) MCP Registry 보안 권고(high): 남의 게시자 이름으로 서버를 올리거나 상태를 바꿀 수 있었다 (공식, 권고 12:06 UTC)

- **원문:** "An authentication weakness in the MCP Registry could, under certain conditions, allow a third party to publish under a name they do not control." 악용 여부는 원문 "We are not aware of any abuse. Publishers should check their listings for versions they did not publish."다.
- **범위:** 레지스트리 서버 1.8.22 미만이 영향을 받고, 1.8.22에서 고쳤다. 프로덕션에는 v1.8.23(14:31 UTC)으로 올라갔다. v1.8.23은 원문 "Require a package, remote endpoint, or website on registry submissions" 규칙도 더했다. 세부 내용은 비공개이고 CVE는 없다.
- **할 일:** 레지스트리에 서버를 올린 게시자는 내가 올리지 않은 버전이 있는지 본다. 레지스트리를 직접 호스팅하면 1.8.22 이상으로 올린다. 레지스트리에서 서버를 골라 설치하는 쪽은 게시자 이름만 믿지 않는다.

[권고](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-gffq-g4jm-4rph) · [v1.8.23](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.23)

### 4. (동작 변경) claude-code-action v1.0.296: Claude의 파일 도구가 `~/.mix`에 쓰지 못한다 (공식, 23:25 UTC 12-05)

- **바뀐 것(PR 원문):** "Claude's file tools can no longer change `~/.mix`, or the directories that `MIX_HOME`, `MIX_ARCHIVES` or `MIX_XDG` name." 이 디렉터리는 뒤이은 `mix` 명령이 그대로 실행하므로 막은 것이다. Elixir 워크플로에서 Claude가 이곳에 파일을 쓰게 했다면 원문 "will now see that refused."
- **의존성 고정 이유(PR 원문):** `shell-quote`를 1.9.0에 묶었다. 1.10.0 이상에서는 `--disallowedTools 'Bash(git push:*)'` 같은 거부 규칙이 원문 "the deny rule is lost without an error."이기 때문이다.
- **함정:** PR 원문 "Not tested on Windows, macOS or a hosted runner."

[릴리스](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.296) · [PR #2135](https://github.com/anthropics/claude-code-action/pull/2135) · [PR #2131](https://github.com/anthropics/claude-code-action/pull/2131)

### 5. (직전 판 후속) PQC 관련 설정: OpenSSH 개발판에 하드웨어 키용 P-384가 들어왔고, certbot은 리프 인증서 P-384 기본값이 필요 없다고 판단을 바꿨다 (공식 커밋·리뷰)

- **OpenSSH(커밋 23:58 UTC 12-05):** 원문 "Support for ES384 FIDO keys. Tested against Yubikey and (modified) OpenSK". `ssh-keygen -t ecdsa384-sk`가 생겼다. 직전 판에 "FIDO 보안키로는 P-384를 쓸 수 없다"고 적은 함정이 개발판에서 풀린 것이다. 아직 릴리스 전이고 최신 릴리스는 10.6p2다. composite ML-DSA87/P-384 커밋은 HN 411점까지 올랐지만 직전 판에 이미 실렸고, 여전히 기본값이 아니다.
- **certbot(19:56 UTC):** P-384 기본값 PR에서 메인테이너가 원문 "in the chaos of last week i misunderstood Google's announcement and no longer think we need to change anything here. their change applies to intermediate certificates, not the end-entity/leaf certificates certbot obtains"라고 고쳐 썼다. PR은 변경 요청 상태다.
- **실무:** Chrome·Edge 일정에 걸리는 것은 체인의 중간 CA 키다. 리프 인증서를 서둘러 P-384로 바꿀 이유는 약해졌다. 바꾼다면 certbot 갱신 설정에 곡선을 명시해 두어야 한다. 옛 판 certbot으로 `renew`를 돌리면 P-256으로 되돌아갈 수 있다는 지적이 리뷰에 있다.

[OpenSSH 커밋](https://github.com/openssh/openssh-portable/commit/67e5abf85f) · [certbot 리뷰 댓글](https://github.com/certbot/certbot/pull/10842#discussion_r4818539284)

### 6. (창 경계, 직전 판 누락) Minisign 2.0.0: 새 키를 SLH-DSA로 만든다. 0.12 이하로는 검증할 수 없다 (공식, 릴리스 12-05 20:05 UTC · HN 204점)

- **기본값 변경:** 새 키 쌍은 양자 내성 서명 SLH-DSA를 쓰고, 파일 이름도 `minisign2.pub`·`minisign2.key`, 서명은 `<file>.minisig2`로 바뀐다.
- **함정(릴리스 원문):** "Minisign 0.12 and earlier can't verify SLH-DSA signatures." 받는 쪽이 아직 올리지 않았다면 원문 "keep using Ed25519"이고, `minisign -G -E`로 Ed25519 키를 만든다. WASI 지원이 빠졌고 Zig 0.17.0 이상이 필요하다.
- **왜 중요한가:** Zig, curl for Windows, Tauri 등이 Minisign으로 릴리스를 서명한다. 릴리스 스크립트가 `-G`로 키를 새로 만들면 받는 쪽 검증이 깨진다.

[릴리스](https://github.com/jedisct1/minisign/releases/tag/2.0.0) · [블로그](https://00f.net/2026/12/04/minisign2/)

### 7. Opsh: SSH로 리눅스 서버를 다루는 터미널 AI (커뮤니티, Show HN 17:20 UTC)

- **한 줄 설명:** 서버에 SSH로 붙어 LLM과 함께 운영 작업을 하는 TUI다. Anthropic·OpenAI·Gemini와 로컬 엔드포인트를 쓸 수 있고 MIT 라이선스다.
- **추천 이유:** 명령을 실행 전에 분류한다. 읽기 전용임을 증명할 수 있는 명령만 자동 실행하고, 변경·파괴 명령은 묻고, 계획 모드에서는 막는다(작성자 설명). 런북과 여러 호스트 동시 실행도 된다.
- **함정:** README 원문 "`opsh` executes real commands with the remote user's privileges. Review every plan and approval." 별 17개짜리 신생 프로젝트이고, 첫 실행 때 `~/.ssh/config`의 호스트를 가져온다.
- **설치:** `curl -fsSL https://opsh.dev/install.sh | sh`

[저장소](https://github.com/opsh-dev/opsh) · [HN](https://news.ycombinator.com/item?id=50785564)

### 8. 짧게

- **(일정 확인) ChatGPT 커스텀 GPT가 12-11에 은퇴한다:** 공식 FAQ 원문 "Custom GPTs are scheduled to retire on Dec 11, 2026." 이전할 때 원문 "GPT custom actions do not transfer through the migration workflow."이고 원문 "The GPT's selected model does not carry over."다. 09월에 발표된 일정인데 과거 판들이 다루지 않았다. 사내 GPT에 Actions를 붙여 쓰고 있다면 이번 주 안에 옮긴다. [FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq)
- **Qwen Code 0.29.5(15:11 UTC):** 원문 "Opt-in confined Shell profile for Hosted Agent Sessions isolates commands with read-only images, private temp storage, and no networking." 원문 "No known breaking changes." [릴리스](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.5)
- **패치 수준:** OpenClaw v2026.10.35(LTS 성격 `extended-stable`), deepagents 0.7.45, Context7 MCP 4.9.6, Kilo Code 7.8.44(프리릴리스). Codex CLI는 0.176.0 alpha만 나왔고 `latest`는 0.174.0 그대로다.
- **이미 다룬 것:** Gemini API 대화 중 시스템 지시 변경(HN 86점)은 12-04 판에, MedGemma 2도 12-04 판에 있었다. Cactus Mirage(HN 68점)는 11-06 글의 재게시다.
- **직전 판 후속 중 진전 없음:** Claude Code(`latest` 2.1.337 그대로, #114226·#114284 열림), Agent SDK·Anthropic SDK, MCP 레퍼런스 서버·Inspector, OpenAI `mcpfs`, OpenCode, LocalAI, cert-manager·certmagic·Caddy, GitHub 변경 로그(창 안 항목 없음).

### 참고: 창 경계 항목

- **Windows Copilot 앱의 Copilot Code 프리뷰(Windows 블로그 12-04 18:06 UTC, 12-05 판 창):** 미국·캐나다 Insider 중 Microsoft 365 Premium·Pro 구독자 대상이고 원문 "uses your AI usage allowance"다. 기본값은 원문 "by default it asks for your approval before it accesses other locations, connects to the internet, runs a command, or deletes files."이다. 창 안에는 재보도만 있었다. [Windows 블로그](https://blogs.windows.com/windows-insider/2026/12/04/copilot-code-preview-now-available-to-windows-insiders-build-the-tool-youve-been-wishing-for/)
- **Antigravity 주간 사용자 500만과 Gemini 할당 초기화(Varun Mohan X 12-05 22:05 UTC, 창 직전):** 원문 "Antigravity is growing quickly, just hit 5 million weekly active users 🚀 Resetting Gemini quota for everyone!" 직전 판이 다룬 AI Ultra 한도 축소 불만에 대한 첫 조치로 볼 수 있지만, 한도 정책 자체를 바꿨다는 말은 없다. [X](https://x.com/_mohansolo/status/2129336314948681895) · [9to5Google](https://9to5google.com/2026/12/05/google-antigravity-5-million-users/)

## 주목할 점

- **암호 문제가 "무엇이 깨졌나"에서 "누가 연구할 수 있나"로 옮겨 가고 있다.** 랩들은 여전히 알고리즘을 밝히지 않는데, 정부는 연구 자체를 보안 인가와 사전 열람 아래 두는 방안을 검토한다는 보도가 나왔다. 실현되면 상용 모델에서 암호 관련 요청이 더 넓게 막힌다. 반면 실무 대응은 공개된 문서로만 판단해야 한다. 지금 확정된 것은 Chrome·Edge의 P-256 CA 일정과 EF의 BN254 공지 두 가지다. certbot 메인테이너가 정정했듯 Chrome 일정은 리프가 아니라 중간 CA 키에 걸린다.
- **AI가 찾은 취약점 수정이 핵심 라이브러리로 계속 번지고 있다.** 이번에는 nghttp2와 JS 암호 라이브러리 noble이다. 대부분 권고 없이 커밋으로만 들어오므로, 의존하는 프로젝트는 다음 릴리스를 기다려 바로 올리는 수밖에 없다.
- **다가오는 일정:**
  - 이번 주·다음 주: **Azure APIM·PingIDM KEV 기한(12-07)**, Cursor 멘션 `@Build` 전환(12-07), Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), **Pipedream Connect 복구 목표(12-08 17:00 PST, Workflows는 그 뒤 24시간 안)**, NVIDIA 10-Q 제출 예정(12-09), Node.js 보안 릴리스(12-09 이후), Claude Projects Team 조직 기본 켜짐(12-09), **Huang 하원 정보위 비공개 청문회(12-10)**, Val Town 읽기 전용(12-10), Samba 보안 릴리스(12-10), **Anthropic의 METR 무삭제본 비공개 제출 기한(12-11)**, OpenAI `gpt-5`·`o3` 계열 종료(12-11), **ChatGPT 커스텀 GPT 은퇴(12-11)**. Character.AI 매각 심리는 연기됐고 새 날짜는 미정이다.
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), **OpenAI 셀프서브 파인튜닝 신규 작업 마감(12-15)**, **P-256 CA 발급 90일 인증서가 Chrome·Edge 기한을 넘기기 시작(12-15)**, Gemini 4 Argon → Carbon 자동 라우팅(12-15), Lutnick 상원 청문회·Acronis KEV 기한(12-17), **Anthropic Nasdaq-100 편입(12-21)**, Character.AI–Disney 계약 해지 가능 시점(12-23 이후), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Zapier MCP 무료 종료·새 GitHub App·OAuth 앱은 만료되는 사용자 토큰만 지원(01-05), Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), Let's Encrypt·Edge PQ 인증서(MTC) 목표(2027년 초), **Chrome·Edge P-256 CA 불신(2027-03-15)**, **OpenAI·Anthropic 자사 시스템 PQC 이전 목표(2027년 상반기)**.

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Reuters 원문은 CAPTCHA로 막혀 CNBC·지역지 전재본으로 대조했다. Axios는 Cloudflare 403이라 r.jina.ai 변환본으로 읽었다. hy.tencent.ai는 직접 접근이 막혀 변환본으로 읽었다.
  - NYT Tufekci 칼럼, Business Insider 후반부, The Information은 유료라 읽지 못했다. nsa.gov(403)의 새 PQC 글은 제목만 봤다. reddit은 막혀 Qwen4 관련 주장을 확인하지 못했다.
  - Google News 링크 디코더가 조사 후반에 실패해 일부 2차 보도(Naver 기업용 AI 종료 보도 등)의 원문을 확인하지 못했고, 싣지 않았다.
  - Mozilla 블로그·dev-security-policy, BleepingComputer·SecurityWeek·MSRC·GTIG 피드가 비거나 막혔다. Wayback이 조사 중 오프라인이었다.
- **시각이 날짜만 있거나 추정인 원문:** EF 블로그(날짜만, X 게시 시각으로 판정), Axios(r.jina.ai 표시 시각), Reuters(전재본 게시 시각·Google News `pubDate`), HyMath 블로그(결과 저장소 커밋으로 추정), DeepSeek 정책 PDF가 내려간 시각, OpenAI 파인튜닝 마감 변경 시각(12-04 Wayback 사본에 이미 있음), 커스텀 GPT FAQ 갱신 시각.
- **확인하지 못한 것:**
  - Axios가 말한 "거절되거나 회수된" 모델의 정체, NSA 제한안 원문, 회사들의 응답.
  - BN254 공지의 근거와 AI 발견과의 관계.
  - Claude in Chrome Amazon 차단이 의도된 정책인지와 기간. 지원팀 답장은 사용자가 옮긴 것이다.
  - SendFeedback 초안 작성에 사용자 토큰이 드는지, "GLM Openvuln"의 정체, `@swc`·`@rstackjs` malware 지정이 오탐인지.
  - 재현하지 않은 것: 모든 벤치마크·수학 결과·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. 권고·GHSA·커밋 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 64개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록은 제목으로만 걸렀다.
  - 전역 GHSA unreviewed 188건은 AI 키워드와 critical 위주로 걸렀다.
  - 도구 릴리스는 약 140개 저장소를 저장소당 최근 15개씩 봤고, npm·PyPI 패키지 33개를 직접 조회했다.
