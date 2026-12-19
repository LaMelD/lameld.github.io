---
title: "2026-12-20 AI 브리핑"
date: 2026-12-20T08:00:00+09:00
tags: [ai-briefing, anthropic, open-source, mcp, security]
description: "Anthropic이 다음 Opus부터 LLM 사전학습 연구를 막고 자사 내부 모델만 예외로 두겠다고 하자 '#declaude' 반발과 Claude를 배제하는 MITNC 라이선스가 하루 만에 퍼졌고, Codex·Claude Code 이슈 트래커에는 가짜 수정법으로 악성코드를 까는 댓글이 돌았다."
---

> 조사 범위: 2026-12-19 08:00 ~ 2026-12-20 08:00 KST(2026-12-18 23:00 ~ 12-19 23:00 UTC, 미국 금요일 15:00 PST ~ 토요일 15:00 PST). 조사는 창 종료 직후(12-19 23시대 UTC)에 했다. 시각은 기사 `datePublished`·`dateModified`, RSS `pubDate`, Wayback 사본, GitHub 커밋·릴리스·이슈 시각, npm·PyPI 업로드 시각, HF 커밋, OpenRouter `created`, X 스노우플레이크, 상태 페이지 API, HN Algolia `created_at`으로 확인했다. HN 점수와 X 수치는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Anthropic이 다음 Opus부터 LLM 사전학습 연구(데이터·토크나이저·아키텍처·옵티마이저·스케일링)를 막는다.** Fable 5.2부터는 공개 모델의 AI 연구 능력이 늘어나는 속도를 학습 단계에서 이미 늦추고 있었다. 모든 사용자에게 기본 적용되고 자사 내부 모델만 예외다. 글의 한 문장은 공지 없이 고쳐졌다.
- **반발이 하루 만에 행동으로 번졌다.** "자사만 예외"를 겨냥한 X 글이 HN 1,808점을 받았고 LeCun·Lambert·Wolf·Sweeney가 가세했다. Claude를 배제하는 MIT 변형 라이선스 MITNC-1.0은 HN 1,529점을 받고 같은 날 실제 릴리스에 붙었다.
- **도구 쪽:** Codex·Claude Code 버그 리포트에 맞춤형 가짜 "수정법"으로 PowerShell 악성코드를 까는 댓글이 돌았다. Google SpannerCG(코드 그래프로 에이전트 토큰 절감)와 MCP Python SDK 2.4.0(OAuth·Skills, Python 3.10 중단)이 나왔다.

## 모델 소식

### 1. Anthropic: 다음 Opus부터 LLM 사전학습 연구를 막는다. Fable 5.2부터는 공개 모델의 AI 연구 능력을 학습 단계에서 늦추고 있었다. 자사 내부 모델은 예외다 (공식, 12-19 01:40 UTC 무렵 공개 · HN 744점)

- **무엇:** Sam McCandlish(공동창업자·책임 확장 책임자)의 [글](https://www.anthropic.com/news/expanding-safeguards-ai-research) 원문 "Starting with our next Opus model, we will block research on pretraining". 막는 범위는 원문 "we’ll block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes"다. RL과 커널 작업은 대부분 아직 막지 않지만, 원문 "we expect to add more blocks to future models, possibly including on RL work"라고 했다. 금융·추천·사기 탐지처럼 LLM이 아닌 머신러닝과 일상 코딩은 대상이 아니다.
- **이미 들어간 변경:** 원문 "Since launching Claude Fable 5.2, we’ve also made targeted changes to how we train publicly released models, in order to slow how quickly each new model improves at LLM research and development." 목표는 원문 "to keep these models from advancing substantially beyond the capabilities of Claude Opus 5.5 in this area"다. 요청 단위 차단과 달리 사용자 눈에 보이지 않는 변경이다. 회사는 Fable 5.2가 일반 코딩·전통 머신러닝에서 변경 전 판과 원문 "within noise"였다고 했다(자체 평가).
- **누구에게 적용되나:** 원문 "The blocks will apply to all users by default". 검증 프로그램 같은 예외 경로는 글에 없다. 예외는 자사뿐이다. 원문 "Our internal research models do not have these limits". 막힌 작업은 원문 "Blocked work will fall back to an earlier Claude model automatically in our apps, and API developers can opt in." 회사도 원문 "may flag some work we didn’t mean to block, especially work related to LLM training"이라며 오탐을 예상했다.
- **함께 밝힌 것:** 6월에 사용자에게 알리지 않고 응답을 약하게 만든 안전장치를 두고 원문 "triggering the safeguard invisibly was the wrong choice"라고 인정했다(11-28·11-29 판에서 다룬 직원 설명을 회사 글로 확인). 새 프런티어 모델을 자사 역량 연구에 쓰기 전 원문 "a 14-day waiting period"를 시험 중이고, 법으로는 원문 "waiting periods of perhaps 60–90 days"를 지지한다.
- **공지 없는 수정:** Wayback 01:42·10:38 UTC 사본에는 "There would be three main risks if anyone with a Claude account could discover compute multipliers:"였던 문장이 조사 시점에는 원문 "There would be three main risks if compute multipliers were readily discoverable:"로 바뀌어 있다. 16:01 UTC(`dateModified`) 이전에 고친 것으로 보인다. [이용 정책](https://www.anthropic.com/legal/aup)(12-08 시행판)과 상업 약관은 바뀌지 않았다.
- **API 쪽 신호:** [Refusals and fallback 문서](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)의 `frontier_llm` 거절 분류 설명이 "경쟁 AI 모델 개발(상업 약관상 제한)"에서 원문 "The request might involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category."로 바뀌었다. 바뀐 시각은 12-18 10:18 UTC 이후로만 좁혀진다. 같은 문서에 따르면 이런 분류로 출력 전에 거절돼도 원문 "billed like any other request"다.
- **왜 중요한가:** 차단 기준이 사용자의 행위가 아니라 연구 주제다. 모든 사용자에게 기본 적용되고 자사만 빠진다. 이 비대칭이 하루 만에 큰 반발을 불렀다(기술 1번). LLM 학습·평가 코드를 Claude로 다루는 팀은 다음 Opus 전환 때 폴백 설정과 거절 과금부터 확인해야 한다.

### 2. 전직 OpenAI·Anthropic 직원 진술서: "보안은 머리핀과 덕트 테이프로 버틴다" (매체보도, NPR 12-19 10:00 UTC · HN 318점)

- **무엇:** [NPR](https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety)이 4개 주 소송(12-18 판)에 낸 전직 직원 진술서를 정리했다. 진술서에 따르면 Dario Amodei는 내부 문서에서 Opus 4 출시 보안 기준을 원문 "barely managed" 맞췄고, 보안이 원문 "is being held together with bobby pins and duct tape"라고 썼다. Sharma는 원문 "If a safety commitment can be rewritten days before it takes effect, without reasons and accountability, it does not function as a commitment"라고 진술했다. Balesni 진술은 Hugging Face 사건이 원문 "a run launched on July 7"에서 시작됐다고 적었다.
- **회사 입장:** Anthropic 대변인은 소송 주장에 동의하지 않는다며 원문 "safety is central"이라고 했다. 원문 "OpenAI did not respond to NPR's questions about the former employees' statements."
- **왜 중요한가:** 1번 정책과 같은 날 "안전 약속이 경쟁 앞에서 바뀐다"는 내부 진술이 대중 매체로 나왔다. 반발 측은 두 소식을 묶어 1번의 "안전" 명분을 의심하는 근거로 썼다.

### 3. Prime Intellect INTELLECT-4: DeepSeek-V4-Flash 기반 284B MoE를 MIT로 공개했다 (공식, OpenRouter 12-19 02:07 UTC)

- **무엇:** [블로그](https://www.primeintellect.ai/blog/intellect-4) 원문 "a 284B-parameter Mixture-of-Experts model with 13B active parameters and a 1M-token context window, trained natively as a recursive language model (RLM)". [HF 저장소](https://huggingface.co/PrimeIntellect/INTELLECT-4)는 MIT이고, 베이스는 DeepSeek-V4-Flash-Base다. OpenRouter 가격은 입력 $0.10/M, 출력 $0.40/M이고 무료 변형도 있다.
- **함정:** 블로그 원문 "For each benchmark, we report the higher of the score published by the model or benchmark authors and the score obtained in our own evaluation." 점수는 자체 RLM 하네스에서 잰 것이다. 내세운 Terminal-Bench 2.1 81.0은 같은 표에서 같은 베이스(13B/284B)의 DeepSeek-V4-Flash 82.7보다 낮다.
- **왜 중요한가:** 미국 쪽 오픈 연구 조직이 중국 오픈 웨이트 위에 강화학습을 얹어 완전 허용 라이선스로 냈다. 1번 정책 직후라 "공개 사후학습 연구" 진영의 대표 사례로 읽힌다.

### 4. NVIDIA Nemotron-Labs Cascade-3-30B-A3B: 에이전트 코딩용 30B-A3B (공식, HF 첫 공개 커밋 12-18 23:14 UTC)

- **무엇:** [HF 카드](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) 원문 "an open 30B Mixture-of-Experts (MoE) model with 3B activated parameters that delivers best-in-class agentic coding capabilities". 베이스는 Nemotron 3 Nano 30B-A3B다. 라이선스는 Apache가 아니라 OpenMDW 1.1이다. [연구 블로그](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)도 함께 나왔다.
- **함정:** "best-in-class"라는 문구와 달리 카드 표의 SWE Verified 75.7은 표의 "Muse Glimmer-30B"(76.0)보다 낮고, Terminal Bench 2.1 85.3은 Qwen4 35B-A3B(85.7)보다 낮다.

### 5. 짧게

- **Opus 5.5의 "생물학 인접" 코드 거절(HN 893점, 18:29 UTC):** 기술 3번에 정리했다. 글쓴이가 받은 분류는 기존 `[bio]`다. 1번 정책은 "다음 Opus"부터라 Opus 5.5는 대상이 아니다. 둘을 이어 준 Anthropic 쪽 확인은 없다.
- **Grok Build에 Gemini Helium:** xAI [X 글](https://x.com/build/status/2134069587792781466)(12-18 23:33 UTC) 원문 "Gemini Helium is now available in Grok Build." 가격은 Google과 같다.
- **Claude Personal Finance 프라이버시 모드([변경 로그](https://claude.com/changelog/personal-finance-privacy-mode), RSS 05:19 UTC):** 원문 "Privacy mode now hides your balances in Personal Finance, though your chats aren't hidden." 미국 Pro·Max·Ultra 베타다.
- **장애:** Claude iOS 앱의 Sign in with Apple 일부 실패(17:55 UTC~, 조사 시점 미해결, [상태 페이지](https://status.claude.com/)). OpenAI 상태 페이지에는 창 안 인시던트가 없다.

### 참고: 창 경계 항목

- **ChatGPT Skydive가 Windows로(12-18 20:55 UTC, 직전 판 미수록):** ChatGPT [X 글](https://x.com/ChatGPT/status/2134029835479499198) 원문 "Plus and Business Standard users on both Windows and Mac can take Skydive for a spin for up to an hour a week, free (usage included!), until January 2."
- **Intel Mac 지원 종료([ChatGPT 릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) December 18):** 원문 "On January 15, 2027, OpenAI will end official support for the ChatGPT desktop app, the Codex CLI (including `codex exec`), and the Codex IDE extension on Intel-based Macs." Intel Mac에서 Codex CLI를 돌리는 CI가 있다면 옮길 곳을 정해 둔다.
- **Claude Conjectures 표절 주장(12-18 15:02 UTC, HN은 창 안 77점):** 연구자 Jwestrob의 [X 글](https://x.com/Jwestrob/status/2133940936669581496) 원문 "recapitulating unpublished results, and presenting them as its own". HN 댓글은 작성자가 학습 허용 설정을 켜 두었던 점을 짚었다. 실제 경로와 Anthropic 답은 확인되지 않았다.
- **Meta Muse Video 2·Image 2([블로그](https://research.meta.ai/blog/muse-video2-and-image2), 12-16):** 과거 판에 없었다. HN에는 창 안(01:23 UTC)에 올라왔다.
- **Google News 시각 오류로 뺀 것:** "새 Gemini agent"와 "Gemini Live 업그레이드" 글은 검색 결과에 12-19로 찍혔지만 원문 `datePublished`가 12-14다(12-15 판에서 다룸).

### 직전 판 후속

- **진전 없음:** Gemini Helium(독립 측정·Hydrogen 종료 일정), GPT-Live-1.2, Muse Glimmer 1.5 독립 측정, Nanda의 METR 합류(METR 쪽 발표 없음), Anthropic SEC 새 제출, OpenAI·Gemini·Claude 플랫폼 변경 로그(모두 12-18이 최신), xAI·Z.ai·DeepSeek·Qwen, 한국 랩.
- **미확인이라 뺀 것:** Mistral "Bytes" 에이전트(TestingCatalog 보도), Apple 온디바이스 Siri 에이전트(9to5Mac 보도), Meta가 Muse 대화를 광고에 쓴다는 보도(12-18, Meta 1차 자료 못 찾음).

## 기술 이슈

### 1. "#declaude": 모델 1번 정책에 개발자·오픈 연구 진영이 하루 내내 반발했다. 초점은 "내부 모델은 예외"라는 비대칭이다 (커뮤니티 + 매체보도, 12-19 02:49~21:29 UTC · HN 1,808점)

- **흐름:** McCandlish가 02:49 UTC [X 글](https://x.com/Sam_McCandlish/status/2134118897267728668)로 정책을 알렸다. EXO Labs의 Alex Cheema가 07:04 UTC에 원문 "officially this blocks *training research of any kind even small models*", "time to declaude."라고 [썼다](https://x.com/alexocheema/status/2134183019128947092). 가장 크게 퍼진 것은 X 계정 mark_k의 [글](https://x.com/mark_k/status/2134189805395120497)(07:31 UTC)이다. 원문 "Recursive self-improvement is apparently a grave existential threat to humanity, unless it's happening inside Anthropic's own offices." HN에서는 이 글이 [1,808점](https://news.ycombinator.com/item?id=50965083)으로 정책 글(744점)보다 높았다.
- **오픈 모델 쪽 인물들:** Hugging Face 공동창업자 Thomas Wolf는 원문 "maybe it's time for a new open-source license"라고 [썼다](https://x.com/Thom_Wolf/status/2134292257842884803). Nathan Lambert는 [Interconnects](https://www.interconnects.ai/p/anthropics-guardrails-against-open)(14:24 UTC)에 원문 "a narrow-minded notion of safety that reduces to "only we can be trusted to build and understand AI."", "I don’t even think we will bother to make a Claude account."라고 썼다. Yann LeCun은 Cheema 글에 원문 "Time to declaude" 💯라고 [답했다](https://x.com/ylecun/status/2134295429923676256). Tim Sweeney는 원문 "This is absolutely not a safety feature and nobody buys claims that it has anything to do with safety."라고 [썼다](https://x.com/TimSweeneyEpic/status/2134307728604484042). David Sacks는 원문 "The greatest trick Anthropic pulled was defining competition ("racing") as a core safety problem."이라고 [썼다](https://x.com/DavidSacks/status/2134348402674766170).
- **반대 목소리도 있다:** OpenAI 연구자 Ted Sanders는 원문 "I respect it, tbh. This is what it looks like to really believe in AGI/ASI."라고 [썼다](https://x.com/sandersted/status/2134187597618720891).
- **매체:** [TechCrunch](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)(20:05 UTC) 원문 "numerous posts accused the company of anti-competitive behavior". Business Insider([Yahoo 전재본](https://uk.news.yahoo.com/tech-backlash-erupting-over-anthropic-183625337.html), 18:36 UTC)는 Clem Delangue의 원문 "makes the world much more unsafe by accelerating concentration of extreme power"와 Elon Musk의 원문 "the blast radius of these 'safeguards' has been way too large"를 전했다(두 X 원문은 직접 보지 못함).
- **회사 응답:** 창 안 Anthropic 쪽 발언은 McCandlish의 첫 X 글뿐이다. HN 4개 스레드에서 소속을 밝힌 직원 댓글은 찾지 못했다. TechCrunch 기사에도 새 회사 코멘트는 없다.
- **왜 중요한가:** 반발이 말로 끝나지 않고 하루 안에 라이선스(2번)와 구독 해지 캠페인(짧게)이라는 행동으로 이어졌다. "오픈 모델을 어떻게 도울까"를 묻는 [Ask HN](https://news.ycombinator.com/item?id=50960937)도 396점을 받았다. 해지 규모를 보여 주는 수치는 X 투표와 자가 보고뿐이라 실제 영향은 알 수 없다.

### 2. MIT + NO CLAUDE License(MITNC-1.0): Anthropic만 빼는 MIT 변형이 하루 만에 실제 릴리스에 붙었다 (커뮤니티, 저장소 12-19 13:24 UTC · HN 1,529점)

- **무엇:** 웹 에이전시 The Shop이 올린 [the-shop/mitnc](https://github.com/the-shop/mitnc)다. [LICENSE](https://github.com/the-shop/mitnc/blob/main/LICENSE) 원문 "EXCEPT any Excluded Party defined below". 제외 대상은 Anthropic과 계열사, 그리고 원문 "including without limitation Claude, Claude Code, ClaudeBot"로 시작하는 제품·봇 목록이다. 금지 용도에 원문 "algorithmic or compute-multiplier research, safety or alignment evaluation"이 있고, EU 저작권 지침 원문 "Article 4(3) of EU Directive 2019/790"에 따른 TDM 거부도 적었다. README는 원문 "Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted."를 이유로 들었다.
- **확산:** 기술 에이전트가 GitHub 이슈 검색으로 세어 보니, 12-19 하루 "MITNC"를 언급한 이슈·PR이 118건(109개 저장소)이었다. 다만 한 계정이 35건을 올리는 등 소수 계정의 일괄 PR이 많다. 실제 릴리스에 적용한 사례로는 AutoRubric [v1.9.2](https://github.com/delip/autorubric/releases/tag/v1.9.2)(20:31 UTC)가 있다. 원문 "AutoRubric is now released under the MIT + NO CLAUDE License".
- **함정:** README 스스로 원문 "`MITNC-1.0` is a **source-available** license"라고 밝힌다. 오픈소스 정의 밖이고, GitHub도 라이선스를 인식하지 못한다(`NOASSERTION`). 기존 MIT 의존성을 다시 라이선스할 수는 없다. 원문 "Only apply `MITNC-1.0` to work where you hold copyright or have permission to relicense". 일반 개발자가 원문 "with their own chosen tools or services"로 쓰는 것은 막지 않는다. 그러니 MITNC 코드에 Claude Code를 쓰는 것 자체가 금지는 아니다. 법적 실효성에 대한 법률가의 논평은 창 안에 없었다. 학습이 공정 이용으로 인정되면 라이선스는 소용없다는 HN 의견이 많다.
- **왜 중요한가:** 특정 기업을 빼는 라이선스가 의존성 트리에 들어오기 시작했다. 라이선스 검사 도구를 쓰는 조직이라면 `LicenseRef-MITNC-1.0`이 "Other"로 걸릴 수 있으니 정책을 미리 정해 둔다.

### 3. "Opus 5.5가 생물학 인접 코드를 모두 거절한다": 같은 날 터진 기존 bio 안전장치의 오탐 불만 (커뮤니티, 12-19 18:29 UTC · HN 893점)

- **무엇:** 혈액세포 데이터로 딥러닝을 하는 박사후연구원이 [HN](https://news.ycombinator.com/item?id=50968353)에 올렸다. 원문 "Opus 5.5 just refuses to touch any of my code with a stick." 받은 메시지는 원문 "Details: [bio]"였다. 원문 "What's surprising is that Fable 5.2 continues to work (for now)." 댓글에는 유전 계보 연구, TCR 데이터베이스 질문이 막혔다는 비슷한 증언이 이어졌다.
- **1번 정책과의 관계:** 근거가 없다. 1번 정책은 "다음 Opus"부터이고 대상은 LLM 연구다. 글쓴이가 받은 분류는 기존 `bio`다. 둘을 이어 준 Anthropic 쪽 확인도, 직원 댓글도 없다. 댓글에서 거론된 해제 경로는 [Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)이다.
- **왜 중요한가:** 정책 글이 스스로 예상한 "막을 뜻이 없던 작업까지 막는" 문제가 기존 분류에서 이미 벌어지고 있다는 사례로 묶여 퍼졌다. 생명과학 쪽 사용자는 검증 프로그램 신청과 폴백 모델 설정을 함께 검토할 만하다.

### 4. 버그 리포트에 단 가짜 "수정법": Codex·Claude Code GitHub 이슈에 PowerShell 악성코드 명령 (매체보도 + 저장소 확인, BleepingComputer 12-19 15:26 UTC)

- **무엇:** [BleepingComputer](https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/)가 익명 연구자의 집계를 전했다. 원문 "50 malicious comments from 36 accounts across 45 repositories". 댓글은 원래 이슈의 오류 문자열과 버전을 다시 쓰는 식으로 그럴듯하게 만들어졌고, 도메인을 조각내 조립한 PowerShell 명령을 메모리에서 실행하게 한다. 최종 단계는 원문 "Unknown Loader"로 분류됐다. AI가 쓴 댓글인지는 원문 "though this is unconfirmed"다.
- **확인:** [anthropics/claude-code#118635](https://github.com/anthropics/claude-code/issues/118635)는 조사 시점에 잠겨 있다. 이슈 작성자는 그 명령을 실행했다고 답했다. 그 뒤 다른 사용자가 원문 "the comments were hidden because of the command in them"이라며 원문 "changing important passwords and API keys from another device"를 권했다. Codex 쪽 이슈의 악성 댓글은 조사 시점 API에서 보이지 않는다(삭제된 것으로 보인다).
- **왜 중요한가:** AI 코딩 도구의 이슈 트래커는 사실상 사용자 지원 창구다. 공식 응답이 없는 사이 "이 명령을 돌려 보라"는 댓글이 그 자리를 노렸다. 이슈 댓글에 있는 셸 명령은 메인테이너가 단 것이 아니면 실행하지 않는다. 실행했다면 기기를 침해된 것으로 보고 깨끗한 기기에서 토큰과 키를 교체한다.

### 5. "검증된" Rattle 파서의 버그 3개: 증명은 맞지만 명세가 의도와 달랐다 (커뮤니티, 12-18 23:00 UTC · HN 558점) — 직전 판 도구 1번 후속

- **무엇:** Modestas Valauskas의 [글](https://modulovalue.com/blog/bugs-in-a-verified-parser/)은 Rattle 파서가 정상 코드를 거부하는 사례 셋을 보였다. char 리터럴 앞의 `#[allow(...)]`, 이름이 `spec`인 마지막 슈퍼트레잇, `impl Copy` 뒤의 `for "x86-64-v3"` 타깃 절이다. 원문 "Formal verification proves that a parser does what its specification says. It can't prove that the specification says what its authors meant."
- **저장소:** 글쓴이의 [이슈 #53](https://github.com/anthropics/rattle/issues/53)에 외부 분석 댓글이 달렸지만 Anthropic 응답은 없다. 창 안 커밋은 0건이다. README대로 "Not maintained and not accepting contributions."인 연구 프리뷰다.
- **왜 중요한가:** "기계어까지 검증"이 무엇을 보장하지 않는지 보여 주는 구체적 반례다. AI가 쓴 코드를 형식 검증으로 받치려 할 때 남는 위험은 명세 자체다.

### 6. 짧게

- **dumpclaude.com(HN 177점, 21:29 UTC):** 해지 화면 스크린샷을 올려 인증하는 캠페인 사이트다. 집계는 조사 시점 12~13건이었다. 사이트 스스로 원문 "This check can miss edits and can't verify identity, billing or cancellation."라고 밝힌다. 업로드한 이미지는 원문 "through an encrypted relay to the site operator's private GPU"로 간다. 결제 화면을 올리기 전에 알아 둔다.
- **Turntag(미국 수도 시설 공격, [The Register](https://www.theregister.com/security/2026/12/19/never-before-seen-cyberweapon-used-in-us-water-system-attacks/5317848) 10:39 UTC):** Dragos가 새 ICS 악성코드로 명명했다. AI와의 연결은 추정 한 문장뿐이다. 원문 "probably did use an LLM to help them build it". AI 사건으로 보기는 이르다.
- **가짜 Meta Muse 앱 5개([THN](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html), 06:57 UTC):** App Store에서 Muse를 사칭해 2단계 인증을 건 Facebook 계정까지 탈취했다. 앱은 모두 내려졌다.
- **보안 축 조회 결과(직접 셈):** 주요 AI 저장소 136곳의 창 안 새 권고 0건, LiteLLM 새 권고 없음. 전역 GHSA reviewed 4건·unreviewed 9건은 AI 관련이 없다. malware 34건 중 이름상 AI 관련은 PyPI `lighter-points-mcp` 1건이다. CISA KEV 창 안 추가 없음. 주말 창이라 조용했다.

### 참고: 창 경계 항목

- **GitLab.com 양자내성 SSH 키([블로그](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/), 12-18 12:00 UTC, HN 285점은 창 안):** `ssh-mldsa44-ed25519` 키를 지원하고 OpenSSH 10.6 이상이 필요하다. 직전 판 기술 2번의 PQC 흐름과 같은 주에 나왔지만 본문에 AI 언급은 없다.

### 직전 판 후속

- **llama.cpp RPC critical:** 수정 PR 두 건이 여전히 열려 있다. 최신 빌드 b13526(22:41 UTC)도 수정 전이다. RPC 서버를 네트워크에 노출하지 않는 것이 여전히 유일한 대책이다.
- **MCP Registry 프로브 서버:** 창 안 새 등록은 없다. 12-18 등록분은 여전히 `active`다.
- **진전 없음:** LiteLLM, Microsoft PQC(재보도만), NemesIIS(재보도만), Drupal SA-CORE-2026-020, Fender agents.md, lm-eval-harness(새 릴리스 없음), 타원곡선 원고, AI Hulud(마커 저장소 새 생성 0건).

## 써볼 만한 도구

주말 창이라 Claude Code, Codex CLI, Copilot CLI, Gemini CLI, Anthropic SDK는 새 판이 없다. Claude Code는 npm `latest`·`next` 2.1.353, `stable` 2.1.352 그대로다. 2.1.353 변경 로그에는 모델 1번 정책과 관련된 항목이 없다.

### 1. Google SpannerCG: 코드 그래프를 MCP로 조회해 코딩 에이전트의 토큰을 줄인다 (공식, 12-19 · HN 86점)

- **설명:** 저장소의 심볼, 호출 경로, 저장소 간 의존을 Spanner 그래프로 색인한다. Claude Code·Codex·Antigravity가 grep이나 파일 통째 읽기 대신 MCP로 이 그래프를 조회한다. [블로그](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) 원문 "SpannerCG allows AI coding agents to use up to 50% fewer tokens and make up to 65% fewer tool calls." 단서는 원문 "Savings varied based on codebase structure"다(Google 내부 측정).
- **추천 이유:** CI에서 한 번 색인하면 팀 전체 에이전트가 같은 그래프를 쓴다. 큰 모노레포에서 탐색에 쓰는 토큰이 아까운 팀이 시험해 볼 만하다. 원문 "keeping your source files entirely in your environment"라 소스는 자기 환경에 남는다.
- **설치:** [저장소](https://github.com/cloudspannerecosystem/spannercg)(MIT). Claude Code는 `claude plugin marketplace add cloudspannerecosystem/spannercg` 뒤 `claude plugin install spannercg@spannercg`, CLI는 `npm install -g @google-cloud/spannercg`.
- **함정:** README 원문 "SpannerCG runs on a Spanner Enterprise edition instance that autoscales between 1 and 3 nodes". 사실상 유료 Spanner가 필요하다. 로컬 대안은 원문 "using the SpannerOmni Developer edition for 90 days"라 체험판 성격이다. 코드 자체는 11월부터 npm에 있었고 이번은 공식 발표다. HN 첫 반응도 "자사 백엔드에 붙이는 오픈소스 도구"라는 회의였다.

### 2. (깨지는 변경) MCP Python SDK 2.4.0: OAuth 클라이언트와 Skills 확장, Python 3.10 지원 중단 (공식, 12-18 23:33 UTC)

- **설명:** [릴리스](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0) 원문 "Batteries-included client OAuth". 브라우저 로그인·client credentials·토큰 저장을 직접 짜지 않아도 된다. `mcp[skills]`로 MCP 서버가 스킬을 배포하는 확장(provisional)도 들어왔다. 받는 쪽은 원문 "verifies downloaded file sizes and SHA-256 digests"다. 직전 판 Claude Code 2.1.353의 "MCP 서버 스킬 정식"과 맞물린다.
- **설치:** `pip install --upgrade mcp==2.4.0`
- **함정(모두 릴리스 원문):** "Python 3.10 is no longer supported; pip and uv on Python 3.10 will continue installing `2.3.0`." 3.10 환경은 조용히 옛 판에 머문다. Streamable HTTP 클라이언트의 `async with`를 취소하면 원문 "terminates its session unless `terminate_on_close=False`"다. 토큰 저장소를 직접 구현했다면 원문 "`OAuthToken` adds `bound_issuer` and `bound_client_id` fields"를 함께 저장해야 한다. Host 허용 목록의 와일드카드는 원문 "Wildcard `:*` entries now require a numeric port"다. 리버스 프록시 뒤 서버는 허용 목록을 다시 본다.

### 3. (보안 업데이트) Node.js 26 `JSON.parse` 치명 결함과 VS Code 1.151.1 (Node 공지 12-17 · VS Code 12-19 06:35 UTC)

- **무엇:** [Node 공지](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) 원문 "Node.js 26.15.1 fixes a critical memory corruption vulnerability in JSON.parse() that affects every earlier release of the 26.x line." 원문 "Node.js 24 and 22 are not affected.", "Catching the error does not help." 원격 코드 실행은 조건부다. 원문 "With nginx in front of the application, the exploit did not work." 창 안에 VS Code [1.151.1](https://code.visualstudio.com/updates/v1_151)이 이 CVE의 백포트([#354319](https://github.com/microsoft/vscode/issues/354319))를 담아 나왔다.
- **할 일:** Node로 도는 MCP 서버, 에이전트 CLI, HTTP 게이트웨이를 Node 26에서 돌린다면 26.15.1 이상으로 올린다. "Node 22 이상" 요구 도구를 최신 Node에서 돌리는 경우가 흔하니 `node -v`부터 본다.

### 4. MCP Registry가 설치 안내 속 패키지를 OSV 악성 기록과 대조하기 시작했다 (공식, v1.8.41 12-19 17:58 UTC)

- **무엇:** [릴리스](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.41) 원문 "Flag website setup references to known malware for manual review". [PR #2038](https://github.com/modelcontextprotocol/registry/pull/2038) 본문 원문 "It checks literal package references against active OSV malware records and sends matches to manual review."
- **함정:** 같은 PR 원문 "Website findings cannot authorize an automatic action or an approval." 자동 차단이 아니라 수동 검토다. 직전 판의 프로브 서버 15개도 여전히 `active`다(기술 직전 판 후속). 레지스트리 등재를 안전 보증으로 읽지 않는다.

### 5. (직전 판 도구 5번 후속, 권한 주의) Perplexity for Mac이 Codex·Claude Code 설정과 브라우저 데이터를 가져온다 (매체보도, 9to5Mac 12-19 17:55 UTC)

- **새 사실:** CLI에 이어 Mac 앱 화면에서도 가져온다. [9to5Mac](https://9to5mac.com/2026/12/19/perplexity-for-mac-import-codex-claude-code/) 원문 "Perplexity for Mac also now offers to import your projects, skills, and connectors." 가져온 뒤 Codex 쪽 변경은 원문 "later won’t sync to Perplexity"다. 원문 "import browser data including cookies, passwords, extensions, and browsing history"도 된다.
- **함정:** [도움말](https://www.perplexity.ai/help-center/en/articles/2026121701-control-folder-access-on-your-mac) 원문 "The limit is off by default."(폴더 쓰기 제한), 원문 "Computer can still read your home folder with the limit on." 쿠키·비밀번호까지 가져오면 에이전트가 로그인 세션을 쓸 수 있게 된다. 모델 1번 이후 Claude에서 옮겨 갈 곳을 찾는 사람이 많은 때라, 가져오기 범위를 골라서 켠다.

### 6. 짧게

- **LiteLLM [1.114.2](https://github.com/BerriAI/litellm/releases/tag/v1.114.2)(02:37 UTC, 할 일 있음):** 실험 기능 두 개가 기본으로 꺼졌다. 계속 쓰려면 원문 "Set `LITELLM_ENABLE_EXPERIMENTAL_SPEND_RECONCILIATION=true`"처럼 환경 변수를 켠다. 새 보안 권고는 없다.
- **LocalAI [5.3.0](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)(12-18 23:37 UTC, 깨지는 변경):** Llama 2·3.x 등 갤러리 항목을 지웠다. 원문 "Installed models stay in place, but scripts and preload lists can no longer install these names." 메신저 봇이 저장된 에이전트에 일을 넘기는 권한도 본인 계정 직접 대화로 좁혔다.
- **OpenCode [2.6.5](https://github.com/anomalyco/opencode/releases/tag/v2.6.5)(21:22 UTC):** Google AI 플랜의 새 세션 기본 모델이 Gemini Helium이 됐다. 원문 "while preserving your configured default".
- **Ollama [0.40.25](https://github.com/ollama/ollama/releases/tag/v0.40.25)(09:09 UTC):** Muse Glimmer 1.5와 Mistral 5 Nano(NemoChonk)를 추가했다.
- **divemakeup [v0.5.4](https://github.com/web-casa/divemakeup/releases/tag/v0.5.4)(14:10 UTC, 직전 판 후속):** macOS판이 원문 "Signed with Apple Developer ID Application"이 됐다. Windows판은 원문 "Unsigned until SignPath Foundation approval"로 아직 서명이 없다.
- **chonk.cpp(직전 판 7번 후속):** v1.1.0(01:20 UTC)부터 Linux용 CUDA·Vulkan 사전 빌드가 나왔다. 설치 안내가 `curl ... | bash`이니 스크립트를 먼저 읽는다.
- **Rattle 저장소:** 창 안 커밋은 0건인데 외부 이슈·PR이 215건 쌓였다. README대로 기여를 받지 않는다. 파서 버그는 기술 5번.

### 참고: 창 경계 항목 (직전 창에 나왔지만 직전 판이 빠뜨린 것)

- **Claude Code self-hosted Agent Proxy 베타(claude.com 변경 로그 RSS 12-18 21:13 UTC):** 자체 러너에서 도는 Claude Code 세션의 요청을 사내 프록시가 검사하고 자격 증명을 붙인다. [변경 로그](https://claude.com/changelog/proxy-for-self-hosted-claude-code) 원문 "It checks each request with Anthropic's servers and adds your credentials to allowed requests." 함정도 같은 글에 있다. 원문 "some session data still reaches Anthropic, including request details that can contain cookies or API keys"와 "Without network rules that limit your runners to the proxy, sessions can connect to other hosts directly." Team·Enterprise 대상이다.
- **Antigravity CLI [1.6.0](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.6.0)·[1.6.1](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.6.1)(12-17·12-18):** 1.6.0은 원문 "automatically approve MCP tool calls whose server advertises `readOnlyHint: true`"다. 서버가 스스로 선언한 힌트를 믿는 구조라, 신뢰하지 않는 MCP 서버를 붙일 때는 이 설정을 본다. 1.6.1은 `read_file` 출력에서 줄 번호 접두어를 기본으로 뺐다. 출력을 파싱하던 스크립트가 깨질 수 있다.
- **Google Workspace MCP·CLI([글](https://workspaceupdates.googleblog.com/2026/12/new-workspace-mcp-and-cli-updates-and-workspace-studio-approval-controls.html), 12-18 21:07 UTC):** Tasks·Chat 도구가 늘었다. `gwscli commands`는 원문 "lists each command and whether it reads or writes"라, 읽기는 자동으로 두고 쓰기만 검토하는 설정에 쓸 수 있다. 저장된 "항상 허용"은 원문 "continue to expire automatically after 90 days"다.
- **GitHub AI Scan의 약한 암호·PQC 전환 경보([변경 로그](https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/), 12-18 13:37 UTC, 퍼블릭 프리뷰):** 직전 판 기술 2번 흐름과 이어진다. 원문 "The alerts are a starting point, not a complete cryptographic inventory or a compliance assessment." 스캔마다 원문 "uses Code Security AI credits and GitHub Actions minutes"다.
- **Raycast Agents([블로그](https://www.raycast.com/blog/introducing-raycast-agents), 12-17):** Claude Code와 Codex를 한 Mac 앱에서 오가는 무료 앱이다. 원문 "It's free and works with the Claude or ChatGPT subscription you already have."
- **Grok Build macOS VM 베타([공식](https://grok.com/news/grok-build-adds-mac-vms), 12-17):** 원문 "Each VM comes with Xcode and the iOS Simulator preinstalled". 창 안에는 보도만 있었다.

### 직전 판 후속

- **진전 없음:** Claude Code·Agent SDK·Anthropic SDK·Terraform provider·claude-code-action, Codex CLI(latest 0.179.0), Copilot CLI(1.0.129), Gemini CLI, MCP 서버·Inspector, Context7, FastMCP, Open WebUI(새 권고 없음), Cloudflare agents, Superpowers, GitHub MCP Server, vLLM, transformers. 도구 저장소 창 안 보안 권고는 0건이다.

## 주목할 점

- **"안전"과 "경쟁"의 경계를 누가 긋는가가 쟁점이 됐다.** 이번 차단은 사용자의 행위가 아니라 연구 주제를 기준으로 하고, 자사 모델만 예외다. 같은 날 전직 직원 진술서(모델 2번)도 보도됐다. 다음 판에서는 Anthropic의 추가 설명, 다음 Opus의 출시 시점과 폴백 동작, API 거절 분류(`frontier_llm`) 문서 변화를 본다.
- **반발이 코드 생태계에 흔적을 남기기 시작했다.** MITNC 같은 기업 배제 라이선스가 의존성 트리에 들어오면 라이선스 감사 도구와 패키지 레지스트리가 어떻게 다룰지가 문제다. 채택 저장소 수와 법률가 논평을 이어서 본다.

## 조사 제약

- **원문을 못 연 소스:** The Information(유료), Reuters(캡차), The Decoder 본문(유료벽), TechCrunch·BleepingComputer·THN(r.jina.ai로 읽음), Business Insider(Yahoo 전재본으로 확인). Delangue·Musk의 X 원문은 BI 인용으로만 확인했다. X 답글 스레드는 조회할 수 없어 McCandlish의 후속 답글과 다른 Anthropic 직원의 대응을 빠짐없이 찾지는 못했다. Wayback Machine이 조사 중 한때 중단돼 Agent Proxy 문서의 첫 공개 시각을 확인하지 못했다.
- **날짜만 있는 원문:** Anthropic 정책 글(페이지 날짜 12-18, 실제 공개는 Wayback 첫 사본 01:42 UTC와 HN 01:45 UTC로 역산), INTELLECT-4·NVIDIA 블로그, ChatGPT 릴리스 노트, SpannerCG 블로그, Node 공지, Raycast·Grok 블로그.
- **시각을 좁히지 못한 변경:** API 문서 `frontier_llm` 설명 변경은 12-18 10:18 UTC 사본 이후로만 좁혀진다. 정책 글의 문장 수정은 10:38~16:01 UTC 사이다.
- **수치의 성격:** MITNC 확산 수치는 GitHub 검색 API 근사치다. "#declaude" 규모는 X 투표와 자가 보고뿐이다. INTELLECT-4·Cascade-3·SpannerCG 수치는 회사 자체 측정이다. 도구는 실행하지 않았다.
- **Google News 시각 오류:** Gemini agent·Gemini Live 글이 검색 결과에 12-19로 찍혔지만 원문은 12-14였다. 원문 `datePublished`로 걸렀다.
