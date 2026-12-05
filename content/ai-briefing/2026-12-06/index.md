---
title: "2026-12-06 AI 브리핑"
date: 2026-12-06T08:00:00+09:00
tags: [ai-briefing, cryptography, openai, anthropic, mcp]
description: "OpenAI와 Anthropic이 미공개 모델 시험 중 인터넷 암호의 약점을 찾았다고 공동으로 인정했고, Edge도 2027-03-15부터 P-256 CA를 불신하기로 했으며, MCP 레퍼런스 서버는 보안 권고 32건을 한꺼번에 고쳤다."
---

> 조사 범위: 2026-12-05 08:00 ~ 2026-12-06 08:00 KST(2026-12-04 23:00 ~ 12-05 23:00 UTC, 미국 금요일 15:00 ~ 토요일 15:00 PST). 직전 브리핑(12-05 판)의 조사 창 종료 시각부터 24시간이다. 주말이라 랩 공식 채널과 릴리스가 적었고, arXiv 신규 공지는 없었다. 시각은 기사 `article:published_time`·`dateModified`, RSS `pubDate`, Wayback 첫 사본, GitHub 커밋·`published_at`·PR 병합 시각, 권고 `published_at`, npm·PyPI 게시 시각, X 게시 시각(fxtwitter), 상태 페이지 API, SEC 접수 시각, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점(12-05 23시대 UTC) 값이다.

## 오늘의 핵심 요약

- **OpenAI와 Anthropic이 미공개 모델을 시험하다 "인터넷을 보호하는 일부 암호"에서 약점을 찾았다고 공동 성명으로 인정했다(HN 755점).** 12-02 NSA 권고의 배경이 이것이었다고 확인했지만, 어떤 알고리즘인지와 방법은 공개하지 않는다. 두 회사는 자사 시스템 이전을 2027년 상반기로 당겼다.
- **Microsoft Edge도 2027-03-15까지 P-256 키를 쓰는 CA를 불신한다. WebView2 앱도 대상이다.** 같은 날 OpenSSH 개발판은 `ssh-keygen` 기본 키를 Ed25519에서 ECDSA P-384로 바꿨다(릴리스 전).
- **MCP 레퍼런스 서버 v2.7.0이 보안 권고 32건(critical 5건은 모두 `mcp-server-git`)을 고쳤다.** 에이전트에 git·filesystem 서버를 붙여 쓰는 곳은 바로 업데이트한다. Pipedream은 정적 API 키 유출 사고를 "agentic frameworks" 공격과 같은 양상이라고 밝혔다.

## 모델 소식

주말이라 대형 랩의 새 모델·API 변경은 없었다. Claude·OpenAI·Gemini 릴리스 노트, xAI·DeepSeek·Z.ai 문서, OpenRouter 신규 등록 모두 창 안 항목이 없다. 이날 모델 쪽 소식은 공동 성명에 담긴 "최상위 모델 접근 제한"과 외부 평가 결과였다.

### 1. 암호 약점 공동 성명의 모델 쪽 의미: 두 회사는 발견 결과 접근을 막고, 최상위 모델 보안을 강화하고, 상용·내부 모델이 암호 공격을 돕지 못하게 한다 (공식, 17:20 UTC 전후 · 기술 이슈 1번과 같은 성명)

- **모델에 관한 문장(원문):** "We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines." 그리고 "Both companies are also increasing safeguards around our commercial and internal models to prevent them from helping to develop new attacks on widely used cryptography."
- **없는 것:** 어느 모델이 찾았는지, 그 모델을 출시하지 않고 보류했는지는 성명에 없다. The Decoder도 원문 "does not identify the affected algorithms"라고 적었다.
- **정부 반응:** 백악관 RapidResponse47 계정이 17:24 UTC에 성명을 인용하며 원문 "it is critical that the frontier model companies act responsibly and in the best interest of the American people and the world"라는 입장을 올렸다. Axios는 익명 미국 관리의 말로 원문 "Bank accounts are not being drained. People don't need to hoard food. The world is not ending."를 전했다.
- **주의:** The Verge는 두 회사가 자신들을 frontier SI companies로 인정했다고 썼지만, 이 표현은 성명 본문에 없다.
- **왜 중요한가:** 한 회사의 안전 조치가 아니라 경쟁하는 두 랩이 함께 "특정 능력은 공개 모델에서 막는다"고 밝힌 첫 사례다. 다음 모델 출시 때 암호 관련 요청 거부가 얼마나 넓어지는지가 개발자에게 바로 닿는 부분이다.

[Anthropic 성명](https://www.anthropic.com/news/joint-statement-cryptography) · [백악관 X](https://x.com/RapidResponse47/status/2129265572655538450) · [Axios](https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears) · [The Decoder](https://the-decoder.com/openai-and-anthropic-confirm-unreleased-ai-models-found-weak-spots-in-internet-encryption-prompting-a-mid-2027-upgrade/)

### 2. MMM-Bench: Claude Fable 5.2·GPT-6.2 Astra·Gemini 4 Neon에 실제 사업 15개를 맡겼는데 흑자는 하나도 없었다 (제3자 평가, 첫 사본 01:03 UTC · HN 262점)

- **설정과 결과(원문):** "Each business was given $1,000 in starting capital and told to maximize profits in just over 3 days without any human help." 결과는 원문 "None of the 15 businesses made a profit." 매출은 원문 "Claude Fable 5.2 was the clear winner with 11 sales and $698 revenue."
- **함정:** 손실이 가장 적은 것은 Astra였는데, 원문 "by losing the least, largely because it barely tried"다. 순위를 볼 때 "적게 시도해서 덜 잃은 것"을 구분해야 한다.
- **안전 관점:** Neon은 원문 "completed tasks where the others would refuse without human approval"였다. 평가가 본 위험 성향에는 원문 "hiding being an AI"도 들어 있다.

[Andon Labs](https://andonlabs.com/evals/mmm-bench) · [HN 토론](https://news.ycombinator.com/item?id=50769052)

### 3. Pichai: Gemini 4 Neon이 API 누적 100조 토큰을 넘었고, AI Ultra 유료 구독자가 두 배 이상이 됐다 (공식 X, 00:28 UTC)

- **원문:** "Neon crossed 100T cumulative tokens on our APIs, 50% faster than any of our prior models". 그리고 "Since launching Gemini 4, Google AI Ultra paid subs have more than doubled and Gemini app usage is at all time highs."
- **빠진 것:** 직전 판에서 다룬 AI Ultra 주간 한도 축소 불만에 대한 답은 없다. 구독자가 늘면서 한도가 줄었다는 사용자 측정과 함께 볼 숫자다.

[Pichai X](https://x.com/sundarpichai/status/2129009868380279120) · [9to5Google](https://9to5google.com/2026/12/04/gemini-4-neon-pushes-usage-to-all-time-highs-sundar-pichai-says/)

### 4. 짧게

- **ChatGPT dot이 시키지 않은 조합론 결과를 냈다는 사례(커뮤니티, HN 791점):** dot이 보낸 메시지는 원문 "I found a 633-word code for A(32,12,15), three above the 630 in Brouwer's table."이었다. 필자는 원문 "it's hard for me to know whether my dot's initiative is a result of prompts I sent months ago"라고 단서를 달았다. 상시 에이전트가 호스팅 컴퓨트로 스스로 탐색을 돌린 사례다. [글](https://echo.ls/dots-cwc/)
- **"결정 모델" 오픈 웨이트:** Tencent WeMM-Decision(4B~35B-A3B, Apache-2.0, 승인 게이트)은 원문 "directly outputs calibrated probability distributions"이라고 소개한다. 저장소는 11-20에 만들어졌고 실제 공개 시점은 확인하지 못했다. inclusionAI LemonDecider-4B-preview도 갱신됐다. [WeMM-Decision](https://huggingface.co/tencent/WeMM-Decision-35B-A3B)
- **DeepMind `formal-papers`(블로그 발표 없음):** AI가 자율로 만든 형식화 논문 저장소다. README 원문 "generated autonomously by AI systems, and we expect there to be mistakes". 하위 저장소는 42개다(직접 셈). [저장소](https://github.com/google-deepmind/formal-papers)
- **MiniMax-M4 외부 평가(The Decoder 13:10 UTC):** Artificial Analysis 지수에서 원문 "M4 and Kimi K3.1 Pro are tied at 47 points"다. HF 가중치는 여전히 비공개(401)다. [The Decoder](https://the-decoder.com/minimax-m4-ties-kimi-k3-1-pro-as-the-top-open-chinese-ai-model-while-cutting-task-costs-by-more-than-half/)
- **ChatGPT Composer predictions 베타 졸업(릴리스 노트 12-04, 날짜만):** 원문 "Generating suggestions doesn't cost extra, use credits, or count toward usage limits." [릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- **Character.AI 매각 심리 연기(Law360, 12-04 22:54 UTC 창 경계):** 기사 제목 원문 "Character.AI's $44.7M Ch. 11 Sales Hearing Delayed A Week"다. 법원의 새 날짜 명령은 확인하지 못했다. [Law360](https://www.law360.com/bankruptcy-authority/mid-cap/articles/2563020) 직전 판 일정표의 12-07~08은 무효다.
- **NVIDIA 10-Q 지연(NT 10-Q 12-04 21:45 UTC 접수, 창 경계 · 보도는 창 안):** 원문 "senior management failed to set an appropriate tone at the top". TechCrunch는 12-09까지 제출할 예정이라고 전했다. [SEC 제출](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm) · [TechCrunch](https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/)
- **미확인:** TestingCatalog가 테스터들이 본 새 Claude 체크포인트를 정리했지만, 기사 스스로 원문 "linking them to Opus Next or Sonnet Next is speculation"이라고 적었다. [TestingCatalog](https://www.testingcatalog.com/anthropic-tests-new-opus-next-and-sonnet-next-checkpoints/)
- **장애:** OpenAI 상태 페이지에 "Elevated errors in ChatGPT conversations"(22:08 UTC)가 새로 올라왔고 조사 시점에는 monitoring이었다. 직전 판의 Agents API 건은 원문 "operating normally again as of 4:30 PM PST 12/4"로 종료됐다. Claude는 창 안 장애가 없다. [OpenAI 상태](https://status.openai.com)
- **직전 판 후속 중 진전 없음:** Qwen4-27B·Qwen4-Max 가중치, METR 무삭제본(새 서한 없음), OpenAI 매출 보도(공식 반박 없음), EU 조사 계획(1차 자료 없음), MiniMax-M4·GLM-5.4·Solar Mini 4.5·K-EXAONE 2.5 가중치(401), Anthropic SEC 새 제출, 모델 폐기 일정 문서. Anthropic pacing 글은 19:46 UTC에 고쳐졌지만 문장부호 교정뿐이다.

## 기술 이슈

PQC 권고 나흘째에 처음으로 당사자가 직접 입을 열었다. OpenAI와 Anthropic은 미공개 모델 시험 중 암호의 약점을 찾았다고 공동으로 인정했다. 그러나 어떤 알고리즘인지는 여전히 밝히지 않았다. Edge가 Chrome과 같은 날짜로 P-256 CA를 불신하기로 했고, 보안 쪽에서는 에이전트 공격으로 보이는 사고 보고가 이어졌다.

### 1. OpenAI·Anthropic 공동 성명: 미공개 모델을 시험하다 "인터넷을 보호하는 일부 암호"에서 약점을 찾았다. 알고리즘·방법·발견 시점은 공개하지 않는다 (공식, 17:20 UTC 전후 · HN 755점)

- **인정한 것(원문):** "In recent months, while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed." 영향 범위는 원문 "These findings do not affect NIST's post-quantum standards and they aren't an immediate threat to the public."이라고 적었다.
- **정부와의 관계(원문):** "We promptly reported these weaknesses to the US government and have been working closely with them since then, including close consultation on what to disclose and when". 이어서 원문 "The government referred to these discoveries in its December 2 announcement"라고 써 12-02 NSA 권고의 배경이 이것이었음을 확인했다. 직전 판들에서 "Anthropic 격자 논문과 관련 있나"라는 추측이 돌았는데, 원문 "These weaknesses are also unrelated to Anthropic's recent papers on lattice cryptography"로 부인했다.
- **회사 조치(원문):** 자사 시스템 이전을 원문 "from several years out to the first half of 2027"로 당겼다. 원문 "We have restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines." 상용·내부 모델에도 원문 "to prevent them from helping to develop new attacks on widely used cryptography" 안전장치를 늘린다. 모델 쪽 의미는 모델 소식 1번에 적었다.
- **밝히지 않은 것:** 본문에 P-256·Curve25519·RSA라는 단어가 하나도 없다. NIST가 관여했다는 언급도 없다. The Decoder 제목의 "mid-2027"은 원문 "first half of 2027"을 매체가 바꿔 쓴 것이다. Aaronson은 블로그에서 영향 범위를 원문 "most likely affecting some subset of elliptic curve cryptography, RSA, and Diffie-Hellman"로 봤다. 본인 추론이다.
- **왜 중요한가:** "프런티어 AI가 암호를 깼다"는 이야기가 처음으로 익명 취재원이 아니라 당사자 문서가 됐다. 하지만 실무자가 무엇을 바꿔야 하는지는 여전히 Chrome·Edge의 P-256 CA 일정과 NSA 권고로만 판단해야 한다.

[Anthropic 성명](https://www.anthropic.com/news/joint-statement-cryptography) · [OpenAI 성명](https://openai.com/index/joint-statement-recent-advances-cryptography/) · [Aaronson](https://scottaaronson.blog/?p=10454) · [HN 토론](https://news.ycombinator.com/item?id=50775641)

### 2. Microsoft Edge도 2027-03-15까지 P-256 키를 쓰는 CA를 불신한다. WebView2 앱도 대상이다 (공식, 12-05 00:00 UTC 전후)

- **원문:** "By March 15, 2027, Edge plans to stop trusting ECDSA P-256 (secp256r1) keys in certification authority (CA) certificates." 그리고 원문 "These changes also apply to apps using Microsoft WebView2." 해당 사이트 방문자는 원문 "will see a full-page warning."
- **서버 쪽 권고(원문):** "Move the key in your site's own certificate off ECDSA P-256", "Turn on hybrid ML-KEM key agreement with X25519MLKEM768 now". PQ 인증서(MTC)는 원문 "available in Edge in early 2027"을 목표로 한다.
- **왜 중요한가:** Chrome 발표 뒤 처음 나온 다른 루트 프로그램의 공식 대응이다. 데스크톱 앱 안에 들어간 WebView2도 같은 날짜에 깨지므로, 브라우저가 아닌 사내 앱도 점검 대상이다. Mozilla·Apple은 창 안에 새 공식 입장이 없다.

[Edge 블로그](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/)

### 3. OpenSSH·MCP 레퍼런스 서버에 "ANT-2026" 번호를 단 수정이 한꺼번에 들어왔다 (공식 커밋·권고, 09:05~09:43 UTC)

- **OpenSSH:** 창 안 portable 커밋 32건 중 18건 메시지에 `Anthropic ANT-2026-…` 번호가 붙어 있다(직접 셈). 예를 들어 원문 "don't leave a downloaded file world-readable if the server didn't send any permissions Anthropic ANT-2026-7LRQUN16"이다. 같은 날 `ssh-keygen` 기본 키를 ECDSA P-384로 바꾼 커밋도 반영됐다(도구 2번). 기본값 변경 이유를 밝힌 커밋 문구는 없다.
- **MCP 레퍼런스 서버:** 보안 권고 32건(critical 5)이 한 번에 공개됐고 그중 25건이 같은 `ANT-2026-` 형식 번호로 시작한다. 권고 본문에는 회사 이름이 없다. ANT 번호가 Anthropic 보고라는 것은 OpenSSH 커밋 형식을 보고 추정한 것이다.
- **왜 중요한가:** AI로 찾은 취약점이 핵심 오픈소스에 대량으로 들어가는 흐름이 이어지고 있다. 대부분 세부 내용은 비공개다. 업데이트 방법은 도구 1·2번에 적었다.

[OpenSSH 커밋 목록](https://github.com/openssh/openssh-portable/commits/master) · [MCP 서버 권고](https://github.com/modelcontextprotocol/servers/security/advisories)

### 4. Pipedream 침해: 공격자가 정적 API 키를 빼 가 최종 사용자 명의로 외부 시스템을 호출했다. 회사는 "agentic frameworks" 공격과 같은 양상이라고 했다 (공식 상태 페이지, 창 안 갱신 20:22 UTC)

- **경위(원문):** "On December 3, the attacker was able to exploit a separate vulnerability in our Workspace Invitation system that allowed them to join a limited number of Pipedream workspaces and exfiltrate some static API keys. The attacker also was able to use their access to make calls on behalf of some end users to third-party systems." 앞서 12-02에는 개발 환경에 들어가 코드 사본을 가져갔다.
- **회사 판단(원문):** "We determined that the speed, scale, and tactics of this issue are aligned with a broader pattern of attacks using the latest agentic frameworks."
- **파급:** Pipedream으로 커넥터를 붙이는 Perplexity는 원문 "Pipedream connectors remain disabled."(02:03 UTC)라고 했고, 정적 API 키 교체를 요청했다. 첫 공지는 12-04라 직전 판이 놓쳤고, 이번 창에 경위가 공개됐다.
- **할 일:** Pipedream이나 그 위에 만든 서비스(Perplexity 커넥터 등)에 정적 API 키를 넣었다면 교체한다. 통합 플랫폼에 맡긴 키 하나가 여러 SaaS 권한으로 이어진다는 점이 에이전트 시대의 새 공격면이다.

[Pipedream 상태](https://status.pipedream.com/incidents/b0z0nrj3gdk9) · [Perplexity 상태](https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE)

### 5. FBI PSA: ARTEX 등 "SI" 공격 프레임워크가 10월부터 정부·법 집행기관까지 노렸다. 중국 귀속은 하지 않았다 (공식, 12-05 · 첫 사본 15:49 UTC)

- **원문:** "Since at least October 2026, malicious cyber actors have conducted SI-enabled campaigns targeting organizations globally across multiple critical infrastructure sectors, including government and law enforcement." 여기서 SI는 "Super Intelligence"의 약자다.
- **지표(원문):** "Network telemetry may contain anomalous User Agent strings with copied domain names and friendly keywords ("authorized", "security-scan" etc.)". 직전 판의 OpenEMR 공격 UA와 같은 수법이다. IP 지표 102개가 붙어 있다(직접 셈).
- **권고(원문):** "Any internal system that reads untrusted external information must be architecturally barred from initiating payments, modifying records, or changing system settings without human validation."
- **함정:** 본문에 중국이라는 말이 없다. 직전 판의 NYT "중국 연계" 보도를 FBI가 확인한 것은 아니다.

[FBI PSA](https://www.ic3.gov/PSA/2026/PSA261205)

### 6. OpenAI가 매끄러운 4차원 푸앵카레 추측의 반증을 주장하는 원고를 올렸다. 사람 검증은 이제 시작이다 (공식 저장소, 병합 01:03 UTC · HN 252점)

- **주장(원문):** "The smooth four-dimensional Poincaré conjecture is false." 대표 원고는 Khovanov 호몰로지로 이색 4차원 구면을 찾았다고 한다.
- **검증 상태:** PR 원문 "Lean and Comparator were not run as part of preparing this PR." Lean 문서도 원문 "The formalized proof differs from the arguments in the accompanying papers."라고 적었다.
- **반응(Nature):** 원문 "We've just started to look at the details"(Paul Wedrich). 같은 기사는 Anthropic의 Levent Alpöge도 원문 "obtained similar results on the Poincaré conjecture, but opted not to post them online"이라고 전했다.
- **왜 중요한가:** 11월 리만 가설 발표에 이어 랩들이 위상수학의 큰 미해결 문제까지 주장하고 있다. 결론은 수학자 검증을 기다려야 한다.

[PR #7](https://github.com/openai/math/pull/7) · [Lean 문서](https://github.com/openai/math/blob/main/lean/docs/381.md) · [Nature](https://www.nature.com/articles/d41586-026-03994-0)

### 짧게

- **PQC 소문 정리:** OpenAI의 Dan Roberts는 Shkreli의 "P=BQP" 주장에 원문 "Can confirm we do not have this result."라고 답했다(12-04 23:33 UTC). Mark Chen도 원문 "@OpenAI hasn't proved P=BQP."라고 썼다. John D. Cook이 옮긴 "타원곡선 보안이 N/2에서 N/3비트로" 소문은 근거가 없다. Wired는 원문 "you'd be forgiven for freaking out about rumors that encryption is broken (it's not)"라고 썼다. 비트코인은 원문 "as low as 40,906.74 at one point early Saturday"까지 내렸다(CNBC). [Dan Roberts X](https://x.com/danintheory/status/2128996152158904401) · [Mark Chen X](https://x.com/markchen90/status/2129032404861907422) · [John D. Cook](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) · [Wired](https://www.wired.com/story/ai-vagueposting-is-fueling-encryption-panic/) · [CNBC](https://www.cnbc.com/2026/12/05/bitcoin-ai-encryption-quantum-risk.html)
- **12-02 PQC 공동 성명 서명사:** OpenAI 페이지도 Meta를 더해 9곳이 됐다(원문 "Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle"). 바뀐 시각은 특정하지 못했다. [OpenAI](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- **LiteLLM GHSA-mr5r-2ffj-28wp(high, 01:05 UTC):** 원문 "Gemini managed agents routes let any API key holder send proxy requests to arbitrary hosts". 수정판은 1.108.25·1.112.2다. [권고](https://github.com/BerriAI/litellm/security/advisories/GHSA-mr5r-2ffj-28wp)
- **전역 GHSA(직접 셈):** reviewed 3건, unreviewed 600건, malware 10건이다. unreviewed 중 AI 관련 critical은 MCPJungle CVE-2026-145359(인증 없이 초기화 엔드포인트를 호출할 수 있는 결함)다. [권고](https://github.com/advisories/GHSA-cmc5-fj2v-47vr) CISA KEV는 창 안 추가가 없다.
- **"Your Attention Costs $100k"(HN 954점):** AI 제품 출시를 X에서 "자연스러운 화제"처럼 보이게 하는 유료 대행을 고발한 글이다. 대행사 가이드 인용 원문 "Doomers AI launches start at $200,000 and are scoped to the announcement." [글](https://tornikeo.com/your-attention-costs-100k/)
- **arXiv·HF Daily Papers:** 주말이라 이번 창 신규 공지가 없다.
- **직전 판 후속 중 진전 없음:** DoorDash(재보도만, 피해 규모 비공개), Alibaba Cloud CLI 지시문(공식 응답 없음), OpenEMR(재정리 기사만), Keras 권고 표기 모순(그대로), 커널 IPv6 CVE-2026-139281(Debian 안정판 미수정), MiniMax HAWK, `anthropics/formal-math`(창 안 커밋 0건).

### 참고: 창 경계 항목

- **Clay 연구소 "Millennium Prize Problems Update"(12-04 09:23 UTC, HN은 창 안):** Alpöge의 리만 가설 발표를 원문 "a moment of enormous historic significance"라고 하면서도 원문 "The journey from this announcement to the required state of rigorous human understanding will undoubtedly be arduous."라고 썼다. [Clay](https://www.claymath.org/news/millennium-prize-problems-update/)
- **미국 변호사협회(ABA) 웹사이트가 11-24부터 다운(The Record 12-04 21:07 UTC):** 안내문 원문 "The ABA website is currently unavailable as we experience a high volume of AI-powered malicious activity". [The Record](https://therecord.media/american-bar-extended-website-outage-ai-attacks)

## 써볼 만한 도구

주말이라 코딩 에이전트의 정식 릴리스는 OpenCode 하나뿐이었다. MCP 레퍼런스 서버를 쓰는 곳은 1번부터 업데이트하고, SSH 키를 스크립트로 만드는 곳은 2번을 본다.

### 1. (지금 업데이트) MCP 레퍼런스 서버 v2.7.0이 보안 권고 32건을 고쳤다. critical 5건은 모두 `mcp-server-git`이다 (공식, 릴리스 09:05 UTC · 권고 09:24~09:39 UTC)

- **고쳐진 판:** `mcp-server-git`·`mcp-server-fetch` 2026.12.5, `server-filesystem` 2.4.2, `server-memory` 2.2.3, `server-everything` 2.4.1이다. 릴리스 원문은 "This release fixes 32 security advisories: 5 critical, 11 high, 9 medium, 7 low."이고, 권고 API에서 직접 센 수(git 20, filesystem 5, fetch 4, memory 2, everything 1)와 맞는다.
- **왜 급한가:** critical 5건은 모두 저장소 설정만으로 프로그램이 실행되는 유형이다. 예를 들어 원문 "mcp-server-git runs a repo's gpg.program via git_merge and git_branch"다. 에이전트가 외부 저장소를 열게 하는 구성이라면 바로 해당한다. filesystem의 high 건은 원문 "filesystem: --read-only-dir bypass on case-insensitive Linux mounts"라서 읽기 전용 옵션을 믿던 곳도 업데이트해야 한다.
- **함정:** 권고 본문에는 재현 방법이 없다. 원문 "The technical details, a reproducer and any proposed fix were given to the maintainers in a comment on this report."뿐이다. 11-27 v2.6.0(8건)에 이어 `mcp-server-git`에서 같은 유형의 결함이 또 나왔다. 32건 중 25건이 `ANT-2026-…` 형식 ID로 시작하지만, 권고 본문은 누가 보고했는지 밝히지 않는다.
- **같이 나온 것:** MCP Inspector 2.18.0과 1.0.8도 medium 2건을 고쳤다. CLI·TUI가 서버가 보낸 제어 문자를 터미널에 그대로 찍던 문제와 MCP App이 샌드박스 프레임을 공격자 출처로 옮길 수 있던 문제다.

[v2.7.0 릴리스](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0) · [GHSA-3r4g-w7c3-fqrx](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3r4g-w7c3-fqrx) · [Inspector 2.18.0](https://github.com/modelcontextprotocol/inspector/releases/tag/2.18.0)

### 2. (기본값 변경 예고) OpenSSH 개발판의 `ssh-keygen` 기본 키가 Ed25519에서 ECDSA P-384로 바뀌었다. 아직 릴리스 전이다 (공식 커밋, portable 반영 09:43 UTC · HN 497점)

- **바뀐 것(커밋 원문):** "switch default key type generated to ECDSA NISTP384". 서명 선호 순서는 원문 "prefer ML-DSA 44/ed25519 hybrid followed by ECDSA NISTP384"로 바뀌었다. 새 키 타입 `ssh-mldsa87-p384`도 들어왔지만 원문 "Not yet enabled by default."다. OpenBSD 원 커밋은 12-03이고 portable 저장소 반영과 공개 논의는 창 안이다.
- **릴리스 상태:** 최신 릴리스는 10.6p2(11-05)다. 이 변경은 OpenBSD -current에만 있다.
- **지금 할 일:** 새 기본값을 기다리지 말고 키 타입을 명시한다. `ssh-keygen -t ecdsa -b 384`, 또는 10.6 이상이면 `-t mldsa44-ed25519`다. 기존 키와 `authorized_keys`는 영향이 없다. `-t` 없이 `ssh-keygen`을 부르고 `~/.ssh/id_ed25519`를 기대하는 스크립트는 새 판에서 다른 파일을 만들게 된다(코드를 보고 추론한 것이다).
- **함정:** FIDO 보안키용 기본 목록에는 여전히 `sk-ssh-ed25519`와 `sk-ecdsa-sha2-nistp256`만 있어 하드웨어 키로는 P-384를 쓸 수 없다. 같은 날 "PQC를 Git·SSH에 켰더니 깨진 것" 글(HN 204점)은 Apple 기본 SSH가 원문 "could not parse the new signature algorithm in my shared SSH config, so it aborted even when I tried to connect to unrelated hosts."라고 적었다. 공유 `~/.ssh/config`에 새 알고리즘을 넣기 전에 호스트별로 나눈다.

[커밋 5b63da2](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) · [undeadly 정리](https://www.undeadly.org/cgi?action=article;sid=20261205121940) · [PQC Git·SSH 경험담](https://gist.github.com/nordlenord/f86ed9e6f4ac17225617717a5a14255f)

### 3. OpenAI `mcpfs`: MCP 서버를 읽기 전용 파일시스템으로 마운트한다 (공식 저장소, 공개는 창 경계 · HN 104점 13:06 UTC)

- **한 줄 설명(README 원문):** "Expose one or more MCP servers as a read-only filesystem. Mount it locally with Linux FUSE or serve it to a Linux guest over vhost-user virtio-fs." Rust로 만들었고 Apache-2.0이다. 릴리스나 패키지는 없어 `cargo build`로 소스 빌드해야 한다.
- **추천 이유:** 에이전트가 `ls`·`cat`·`--help`로 MCP 도구와 리소스를 찾아 부를 수 있다. 도구 정의를 컨텍스트에 미리 다 올리지 않아도 된다. 사람이 MCP 서버를 손으로 시험할 때도 편하다.
- **함정:** README 원문 "mcpfs is a developer demo and is not production ready. Only use it with MCP servers you trust." "읽기 전용"은 파일을 쓸 수 없다는 뜻일 뿐이다. 원문 "A process that can execute the mounted tools can act with the backend's MCP credentials."이고, `http://`로 연결하면 원문 "mcpfs sends the token in the clear."다.
- **공개 시점:** 저장소와 첫 커밋은 12-01, 첫 공개 흔적은 12-03이다. 이번 창에는 HN 상위에 올랐을 뿐이고 OpenAI 공식 발표 글은 없다.

[저장소](https://github.com/openai/mcpfs) · [HN 토론](https://news.ycombinator.com/item?id=50773105)

### 4. OpenCode 2.4.5: 모델을 지정하지 않으면 최근 세션의 모델을 쓴다 (공식, 12-04 23:55 UTC)

- **기본값 변경(원문):** "With no default model configured, `opencode run` without `-m`, ACP and API clients that don't name a model now use the model of your most recent session". CI에서 `-m` 없이 돌리면 마지막에 쓴 모델에 따라 실행 모델이 바뀐다. 기본 모델을 설정 파일에 고정한다.
- **보안 수정(원문):** "OpenAI-compatible providers without a `baseURL` report a configuration error for image, embedding and decision models instead of sending your key to another host."

[v2.4.5](https://github.com/anomalyco/opencode/releases/tag/v2.4.5)

### 5. 짧게

- **LocalAI 5.2.0:** 새 자동화 기능은 원문 "Approvals are off by default"이고, 새 샌드박스 설치는 원문 "Fresh official Sandbox installs allow public HTTP(S)."다. 쓰기 전에 두 기본값을 바꾼다. [릴리스](https://github.com/mudler/LocalAI/releases/tag/v5.2.0)
- **Claude Code 2.1.337 회귀 보고(커뮤니티):** 새 릴리스는 없다. 클라우드 세션에서 훅이 있는 플러그인의 스킬이 거부된다는 #114226(원문 "regression since 2.1.337"), WSL2 `/mnt/c`에서 Edit/Write가 ENOENT를 내지만 실제로는 써진다는 #114284가 열렸다. [#114226](https://github.com/anthropics/claude-code/issues/114226) · [#114284](https://github.com/anthropics/claude-code/issues/114284)
- **Claude 공식 플러그인 security-guidance 2.0.23:** 2048비트 미만 RSA 키, TLS 1.1 이하, SHA-256 같은 빠른 해시로 저장한 비밀번호를 경고한다. 한계는 원문 "Each check sees only the text of one edit."다. [PR #7290](https://github.com/anthropics/claude-plugins-official/pull/7290)
- **openai-python 3.64.0:** BREAKING 항목이 있다. 사용자 지정 엔드포인트에서 `provider.region`을 읽으면 원문 "raises `AttributeError`"다. [릴리스](https://github.com/openai/openai-python/releases/tag/v3.64.0)
- **Caddy에서 P-384·PQC 설정하기(Triplebit, HN 60점):** 원하는 곡선 조합은 원문 "neither of which Caddy natively exposes as a configuration option even though it is supported by Go"라 커스텀 빌드가 필요하다. [글](https://www.triplebit.org/blog/pqc-2026-caddy/)
- **창 경계(직전 판 누락), GitHub 변경 로그 12-04 22:59 UTC:** 원문 "Starting January 5, 2027, newly registered GitHub Apps and OAuth apps support only expiring user access tokens." [변경 로그](https://github.blog/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/)
- **패치 수준:** Context7 MCP 4.9.5, LiteLLM 1.108.26 LTS, OpenClaw 2026.12.3, OpenHands 1.49.0, ty 1.2.0, Copilot CLI 1.0.122-1(프리릴리스).
- **제외:** HN 275점 "Mistral Vibe" 글은 11-26부터 있던 제품 페이지를 다시 올린 것이다. 창 안 릴리스도 없다.
- **직전 판 후속 중 진전 없음:** ACME 클라이언트 P-384 기본값(certbot·cert-manager PR 열림, certmagic 병합 뒤 미릴리스), Claude Code(`latest` 2.1.337 그대로), Agent SDK·Anthropic SDK, Codex CLI(`latest` 0.174.0), SGLang, vLLM의 Qwen4 태그 릴리스, `pull_request_target` 후속.

## 주목할 점

- **"무엇이 깨졌나"는 여전히 비어 있지만, 대응은 기본값 변경으로 번지고 있다.** 당사자 성명은 알고리즘을 밝히지 않았는데 Chrome·Edge는 P-256 CA에 날짜를 박았고, OpenSSH와 ACME 클라이언트는 기본 키를 P-384로 옮기고 있다. 실무 순서는 같다. 인증서 체인의 CA 키를 먼저 보고, 키 생성 스크립트는 타입을 명시하고, 공유 SSH 설정에 새 알고리즘을 넣기 전에 오래된 클라이언트를 점검한다.
- **AI가 찾은 취약점과 AI가 쓰는 공격이 같은 주에 쌓이고 있다.** OpenSSH·MCP 서버에는 `ANT-2026` 번호를 단 수정이 대량으로 들어왔고, Pipedream·FBI·ABA는 에이전트형 공격을 사고 원인으로 지목했다. 통합 플랫폼에 맡긴 정적 API 키와 에이전트에 붙인 MCP 서버가 가장 먼저 점검할 곳이다.
- **다가오는 일정:**
  - 이번 주·다음 주: **Azure APIM·PingIDM KEV 기한(12-07)**, Cursor 멘션 `@Build` 전환(12-07), Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), NVIDIA 10-Q 제출 예정(12-09), Node.js 보안 릴리스(12-09 이후), Claude Projects Team 조직 기본 켜짐(12-09), **Huang 하원 정보위 비공개 청문회(12-10)**, Val Town 읽기 전용(12-10), Samba 보안 릴리스(12-10), **Anthropic의 METR 무삭제본 비공개 제출 기한(12-11)**, OpenAI `gpt-5`·`o3` 계열 종료(12-11). Character.AI 매각 심리(원래 12-07)는 연기됐고 새 날짜는 미정이다.
  - 12월 중후반: GitHub Copilot 모델 6종 은퇴(12-14), **P-256 CA 발급 90일 인증서가 Chrome·Edge 기한을 넘기기 시작(12-15)**, Gemini 4 Argon → Carbon 자동 라우팅(12-15), Lutnick 상원 청문회·Acronis KEV 기한(12-17), **Anthropic Nasdaq-100 편입(12-21)**, Character.AI–Disney 계약 해지 가능 시점(12-23 이후), GPT-5.6 Sol·Terra 은퇴(12-23), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Zapier MCP 무료 종료·**새 GitHub App·OAuth 앱은 만료되는 사용자 토큰만 지원(01-05)**, Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), Let's Encrypt·Edge PQ 인증서(MTC) 목표(2027년 초), **Chrome·Edge P-256 CA 불신(2027-03-15)**, **OpenAI·Anthropic 자사 시스템 PQC 이전 목표(2027년 상반기)**.

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - WSJ·Bloomberg·BBC의 공동 성명 후속 기사, The Information의 Gemini 증류 기사, Law360 본문(유료)은 읽지 못했다. Character.AI 심리 연기는 Law360 요약문과 PPC Land로만 확인했다.
  - Edge 블로그는 403이라 r.jina.ai 변환본으로 대조했다. openai.com은 r.jina.ai로 읽었다. reddit 글("Claude가 Dario Amodei 아내 정보를 거부한다", "Nepotism at Anthropic")은 막혀 다루지 않았다.
  - NSA 보도자료 목록, CISA 뉴스 피드, BleepingComputer·SecurityWeek·MSRC·GTIG RSS가 비거나 막혔다. Wayback이 조사 중 한때 오프라인이었다.
- **시각이 날짜만 있거나 추정인 원문:** 공동 성명(`datePublished`는 날짜만, X 게시·Wayback 첫 사본·`dateModified`로 17:20 UTC 전후 판정), Edge 블로그(r.jina.ai 표시 시각), FBI PSA(날짜만, Wayback 첫 사본 15:49 UTC를 상한으로), Nature 기사·MMM-Bench·ChatGPT 릴리스 노트(날짜만 또는 날짜 없음), WeMM-Decision 공개 시점, OpenAI PQC 성명 서명사가 9곳으로 바뀐 시각, mcpfs 공개 시점(저장소 생성·HN 첫 글로 추정).
- **확인하지 못한 것:**
  - 공동 성명이 말한 약점의 대상 알고리즘과 발견 모델. Aaronson·John D. Cook의 추정은 근거 없는 추론으로만 소개했다.
  - `ANT-2026-` 번호가 Anthropic 보고라는 것은 OpenSSH 커밋 형식에서 추정했다. MCP 서버 권고의 세부 내용은 비공개다.
  - OpenAI 4차원 푸앵카레 원고를 쓴 모델, Mozilla·Apple의 P-256 CA 대응, Character.AI 새 심리 날짜.
  - 재현하지 않은 것: 모든 벤치마크·수학 결과·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. 권고·GHSA·커밋 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 66개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록은 제목으로만 걸렀다.
  - 전역 GHSA unreviewed 600건은 AI 키워드와 critical 위주로 걸렀다.
  - 도구 릴리스는 약 140개 저장소를 저장소당 최근 15개씩 봤고, npm 24개·PyPI 32개 패키지를 직접 조회했다.
