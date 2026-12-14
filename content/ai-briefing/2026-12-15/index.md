---
title: "2026-12-15 AI 브리핑"
date: 2026-12-15T08:00:00+09:00
tags: [ai-briefing, deepseek, openai, google, security]
description: "DeepSeek가 V4.1 Flash 1214 가중치를 MIT로 풀고 API 기본 모델을 바꿨고, OpenAI Skydive와 Google Gemini agent가 같은 날 컴퓨터를 대신 쓰는 에이전트를 내놨으며, NemesIIS–ARTEX 공격은 미국 정부 기관으로 번졌다."
---

> 조사 범위: 2026-12-14 08:00 ~ 2026-12-15 08:00 KST(2026-12-13 23:00 ~ 12-14 23:00 UTC, 미국 일요일 15:00 PST ~ 월요일 15:00 PST). 직전 브리핑(12-14 판)의 조사 창 종료 시각부터 24시간이다. 조사는 창 종료 직후(12-14 23시대 UTC)에 했다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub 커밋·PR·릴리스·이슈 시각, 권고 `published_at`, npm·PyPI 업로드 시각, HF 커밋, OpenRouter `created`, 상태 페이지 API, HN Algolia `created_at`으로 확인했다. HN 점수는 조회 시점 값이다.

미국 월요일 창이라 랩 발표가 몰렸다. 오픈 웨이트는 DeepSeek 하나였고, 나머지는 "컴퓨터를 대신 쓰는 에이전트"를 둘러싼 OpenAI·Google·Anthropic의 제품 발표였다. 보안 쪽에서는 개발자 PC의 에이전트 로그인 정보가 공격 표적으로 굳어졌다.

## 오늘의 핵심 요약

- **DeepSeek가 V4.1 Flash 1214 가중치를 MIT 라이선스로 풀고, 웹·앱·API 기본 모델을 바로 바꿨다.** 가격(100만 토큰당 입력 $0.3·출력 $1.2)은 그대로다. 자체 측정 OSWorld 83.3은 GPT 6.2 Sol(75.5)보다 높다. 다만 `deepseek-flash`가 예고 없이 새 판을 가리키게 됐고, Cloudflare도 12-28에 옛 날짜 ID를 새 판으로 돌린다.
- **OpenAI Skydive와 Google Gemini agent가 같은 날 나왔다.** Skydive는 ChatGPT Mac 앱이 실시간 화면 영상을 보며 컴퓨터를 조작하는 기능이다(Pro·Business Premium, 과제당 약 11분 → 2분). Gemini agent는 한국을 포함한 4개국에서 무료로 열렸다. ChatGPT는 Chat·Work 탭을 하나로 합쳤고, Codex와 사용량을 공유하기 시작했다.
- **NemesIIS–ARTEX 공격이 미국 정부 기관으로 번졌고 USPTO가 침입을 확인했다.** Vite 취약점을 노린 새 악성코드는 개발 서버에 백도어를 숨기고 Claude Code·Codex·Antigravity 로그인 정보부터 가져간다. Claude Code 2.1.347은 `xargs` 우회를 막는 대신 무인 자동화에 영향을 주는 깨지는 변경 4건을 담았다.

## 모델 소식

### 1. DeepSeek-V4.1-Flash-1214: MIT 가중치를 공개하고 API 기본 모델을 교체했다. 가격은 그대로다 (공식, HF 커밋 11:39 UTC · HN 1,748점)

- **무엇이 바뀌었나:** [변경 로그](https://api-docs.deepseek.com/updates/) 원문 "DeepSeek V4.1 Flash was jointly trained on NVIDIA and Ascend 950DT GPUs and has been updated to the latest version DeepSeek-V4.1-Flash-1214. The new model is now live across Web, App & API. The API calling method and pricing remain unchanged — simply use deepseek-flash to access the latest model." HF 저장소는 12-12에 비공개로 만들어졌고, 공개 커밋은 11:39 UTC, OpenRouter 등록은 12:23 UTC다.
- **벤치마크(DeepSeek 자체 측정, [HF 카드](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)):**

  | 벤치마크 | 1214 | 1017 | GPT 6.2 Sol | Claude Opus 5.5 |
  | --- | --- | --- | --- | --- |
  | Terminal-Bench 4.1 | 61.1 | 39.2 | 61.5 | 66.4 |
  | SWE-sweep | 13.1 | 4.9 | 11.6 | 10.1 |
  | OSWorld V2.1* | 83.3 | 74.9 | 75.5 | 87.2 |
  | THU-ResearchMath | 65.7 | 42.7 | 86.2 | 81.3 |

  OSWorld는 원문 "evaluated on the official offline subset (82 tasks without internet access)"이고, 코딩 점수는 "evaluated using the Claude Code harness"다. 카드의 자체 평가는 원문 "on par with open-source models several times its size, though it still trails leading proprietary models"다.
- **가격·컨텍스트:** [가격 페이지](https://api-docs.deepseek.com/quick_start/pricing) 기준 컨텍스트 1M, 최대 출력 384K, 100만 토큰당 입력(캐시 미스) $0.3·출력 $1.2이고 비피크 시간대는 절반이다. 12-01 사본과 값이 같다.
- **함정:** 가격 페이지 원문 "It is now served by DeepSeek-V4.1-Flash-1214". 1017을 골라 쓸 이름이 없다. 1017로 회귀 테스트를 해 둔 파이프라인은 다시 확인해야 한다(Cloudflare 일정은 도구 3번).
- **왜 중요한가:** Flash급 오픈 웨이트가 컴퓨터 사용 벤치마크에서 상용 상위 모델을 앞섰다는 첫 주장이다. 다만 인터넷 없는 82개 과제 부분집합에서 회사가 직접 잰 값이다. Huawei Ascend를 학습에 함께 썼다고 공식 문서에 적은 것도 처음이다.

### 2. OpenAI Skydive: ChatGPT Mac 앱이 실시간 화면 영상을 보며 컴퓨터를 조작한다 (공식, RSS 18:00 UTC · HN 815점)

- **대상:** [Meet Skydive](https://openai.com/index/meet-skydive/) 원문 "We’re rolling out Skydive today in the ChatGPT desktop app for macOS to all Pro users outside of the European Economic Area, United Kingdom, and Switzerland, and all Business Premium users globally." Windows는 "soon"이다. 개발자 API는 발표에 없다.
- **속도:** OSWorld 2.1 기준 원문 "Skydive takes around 2 minutes per task compared to 11 minutes before". 정확도는 기존과 "similar"라고 했다. 할당량을 모두 Skydive에 쓸 때 Pro 100은 주 5시간, Pro 200은 10시간, Business Premium은 5시간이다. 원문 "Skydive will pull from your existing ChatGPT and Codex usage limits".
- **개인정보·안전장치:** 원문 "we don’t save images or video of your screen or audio from your microphone during use of the Skydive app for any reason." 다만 안전 검사가 문제를 잡으면 프롬프트 기록, 화면 텍스트 요약, 동작 기록을 남길 수 있다. 메시지 전송·영구 삭제 앞에서는 확인을 받는다.
- **시스템 카드 부록([GPT‑6.1 Terra Skydive](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)):** 영상 속도에 맞춰 감시를 2단 구조로 다시 만들었다. 1단 생물 탐지 재현율은 90.3%로 기존 94.6%보다 낮다. 원문 "with the sole exception of first tier biological safeguards." 자동 레드팀이 "4,598 candidate jailbreak attacks"를 만들었고, 원문 "We have mitigated all discovered jailbreaks assessed as having critical severity"다.
- **왜 중요한가:** 컴퓨터 사용이 스크린샷 반복에서 라이브 영상으로 넘어갔다. 그 대가로 안전 감시 일부가 느슨해졌다는 점을 OpenAI가 스스로 수치로 밝혔다.

### 3. ChatGPT: Chat·Work 탭을 없애고 대화 하나로 합쳤다. ChatGPT와 Codex가 사용량을 공유한다 (공식, 릴리스 노트 12-14)

- **무엇이 바뀌었나:** [ChatGPT 릴리스 노트](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) 원문 "As part of this update, we’re removing the separate Chat and Work tabs." 원문 "With medium reasoning or higher, any model can also create or edit files in the cloud and use ChatGPT’s built-in browser to take action on the web."
- **사용량:** 원문 "ChatGPT and Codex now share one usage allowance. Text chats on Instant remain unlimited, even if you reach your limit." Plus·Pro·Business부터 적용되고, Enterprise는 베타로 시작한다. [도움말](https://help.openai.com/en/articles/20001733-bringing-chat-and-work-together-in-chatgpt) 원문 "We expect the vast majority of people won’t need to wait for a reset more often than before."
- **왜 중요한가:** 11-27 판에서 "12월부터"로 예고만 됐던 통합이 실제로 시행됐다. Codex를 많이 쓰는 사람은 ChatGPT의 높은 추론 대화도 같은 한도를 깎는다는 점을 알아 둬야 한다. 자동 상향을 끄는 설정 이름은 [The Decoder](https://the-decoder.com/openai-is-folding-chatgpts-work-agent-mode-into-regular-chatopenai-merges-chatgpts-work-agent-features-into-regular-chat/)에만 있고 OpenAI 원문에서는 확인하지 못했다.

### 4. Google: 소비자용 Gemini agent를 한국 등 4개국에 무료로 열고, Gemini Live를 에이전트형으로 바꿨다 (공식, 17:00 UTC · HN 340점)

- **Gemini agent:** [Keyword 블로그](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) 원문 "starting in the U.S., Canada, Australia, and South Korea", "all at no cost". 새 "Agent" 탭에서 아침 브리핑과 선제 알림을 주고, Password Manager로 로그인한다. 원문 "Background web work runs inside dedicated, hardware-isolated virtual machines powered by Google Cloud's Agent Compute Engine". 전화 대행과 Google Pay 결제는 미국에서만 된다. [Gemini 앱 릴리스 노트](https://gemini.google/release-notes/)는 대상을 "for people 18+ with personal Google accounts"로 적었다.
- **Gemini Live:** Gemini 4 Live 기반이다. 여러 작업을 병렬로 하고, 통화를 끊어도 작업을 이어 간다. 제외 지역이 문서마다 다르다. [블로그](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/)는 "Excludes the U.K. and EEA at this time."이고, 릴리스 노트는 "except the EEA, U.K., Switzerland, and Nigeria."다.
- **주의:** 12-10 판의 기업용 Gemini agent(Claude·OpenAI 모델 탑재)와 이름만 같은 다른 제품이다. 예고된 "OpenAI 모델 프리뷰"는 창 안 진전이 없다. 개발자 API 경로도 없고, Gemini API 변경 로그 최신 항목은 12-11이다.
- **왜 중요한가:** 한국이 첫 출시국에 들어간 드문 경우다. 브라우저 에이전트를 무료로 푼 것은 유료 플랜에 묶은 Skydive와 대비된다.

### 5. Alpöge·익명·Claude의 Lean 증명 41개가 독립 검사를 모두 통과했다. 식별자가 기계 생성 이름이라는 논란이 따라 나왔다 (커뮤니티 1차 페이지 16:28 UTC · Scientific American 19:20 UTC)

- **검사 결과:** Andrew Sutherland의 [검사 페이지](https://math.mit.edu/~drew/alpoge-anon-claude/) 원문 "All checks have finished." 원문 "41 of 41 statements pass every check that has finished, none fails a check." 규모는 원문 "Together the 15 projects come to 100,327 modules and 14,577,554 lines of Lean"이다. 단서도 달았다. 원문 "Whether those statements say what is intended is a separate question, not settled here."
- **매체:** [Scientific American](https://www.scientificamerican.com/article/anthropics-game-changing-math-results-verified-by-independent-mathematician/)은 Sutherland의 말을 원문 "I have now verified all 41."로 옮겼다. Harvard의 Lauren Williams는 원문 "This feels like two teenage boys trying to one-up each other"라고 했다.
- **논란:** [project-13 페이지](https://math.mit.edu/~drew/alpoge-anon-claude/project-13/index.html)는 정리 이름을 "the proof’s (machine-generated) name"이라고 적었다(예: `w490576.w765667`). HN 글(17점)은 제목에 "intentionally obfuscated"를 달았지만, 댓글에서 원문 "I don't see support for that on the page linked"라는 반론이 나왔다. 의도가 있었는지와 Alpöge·Anthropic의 입장은 확인하지 못했다.
- **OpenAI 쪽:** Schanuel 검사 페이지는 여전히 "Current state: running"(마지막 갱신 12-12 22:01 UTC)이고, `openai/math`에도 새 커밋이 없다.
- **왜 중요한가:** 12-09 판에서 명제만 공개됐던 Anthropic 쪽 결과가 기계 검사를 먼저 끝냈다. 남은 질문은 직전 판과 같다. 명제가 의도한 수학을 말하는지, 사람이 읽을 수 있는지다.

### 6. Anthropic: Enterprise 모델 라우터 "Auto" 베타, 홈 화면 위젯, 한국·일본 리셀러 (공식 변경 로그 12-14 · 매체보도)

- **Auto 라우터:** 첫 메시지를 보고 Haiku·Sonnet·Opus 5.5와 effort를 고른다. 12-08 판에서 미확인 유출로 다룬 기능이 공식화됐다. 함정은 [변경 로그](https://claude.com/changelog/auto-model-router-beta) 원문 "Turning on Auto makes it the default for the whole organization or chosen custom roles, and overrides any model and effort limits on Haiku 5.5, Sonnet 5.5, and Opus 5.5 in the unified Claude experience." 과금은 원문 "Each chat is billed at the standard rate for the model Auto picks, so the effect on cost varies by organization."
- **위젯(Pro·Max·Ultra 베타, iOS 26.4+·Android 12+):** [변경 로그](https://claude.com/changelog/home-screen-widgets-from-claude) 원문 "the widget can use a connector or websites and ask Claude, even when the app is closed. Asking Claude counts toward your usage limits, then uses credits if they're on."
- **한국·일본 리셀러(Chosunbiz 21:00 UTC, 회사 발표 인용):** 한국은 Samsung SDS·LG CNS·SK AX·Megazone Cloud, 일본은 Classmethod·KDDI iret·NEC·NRI·Serverworks다. 리셀러가 원문 "will also handle Claude sales, contracts, transactions and technical support". Anthropic 원 보도자료는 찾지 못했다. [Chosunbiz](https://biz.chosun.com/en/en-it/2026/12/15/XJTK7O7WMNEDVJU7ODUSSLWNS4/)
- **왜 중요한가:** Auto를 켜면 관리자가 정해 둔 모델·effort 제한이 무력화된다. 비용 통제를 제한 설정에 맡긴 조직은 켜기 전에 확인해야 한다. Plugins API 정식 출시는 도구 2번에 정리했다.

### 7. 영국 CMA, Meta에 임시조치: WhatsApp에서 경쟁 AI 에이전트를 조사 전 조건대로 허용하라 (공식, GOV.UK 18:11 UTC)

- **원문:** "The interim measures require Meta to let other AI agents operate on WhatsApp on the same terms as immediately before the CMA opened its investigation." 위반하면 세계 매출의 최대 5% 과징금이 가능하다. [GOV.UK](https://www.gov.uk/government/news/cma-orders-meta-to-allow-rival-ai-agents-access-to-whatsapp)
- **왜 중요한가:** 직전 판 3번(12-14 타사 에이전트 차단, 이스라엘 금지명령 신청)의 후속이다. 차단 시행일에 영국이 먼저 되돌리라고 명령했다. 다른 나라에서 차단이 실제로 시행됐는지와 이스라엘 절차의 결과는 확인하지 못했다.

### 8. Apple 27.3: Siri AI가 앱 안 동작과 언어를 넓혔다. Siri Recap·Live Rewind는 연기됐다 (공식, 뉴스룸 18:17 UTC)

- **무엇이 바뀌었나:** [Apple 뉴스룸](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/) 기준 새 언어는 중국어(번체)·노르웨이어·튀르키예어·베트남어다. HomePod mini 2에도 Siri AI가 들어갔다. 원문 "Siri Recap and Live Rewind will continue to be available in the developer and public betas."
- **연기 이유:** [The Verge](https://www.theverge.com/news/1055729/apple-is-delaying-siri-recap-and-live-rewind)가 전한 Apple 성명 원문 "We are delaying the public release of Siri Recap and Live Rewind while we continue to refine them and address feedback from customers and the broader community".

### 9. 짧게

- **OpenAI 상태 페이지:** 직전 판의 ChatGPT·Codex 오류는 12-14 14:19 UTC에 다시 "identified"가 됐고, 17:27 UTC에 원문 "All affected services are operating normally again."으로 끝났다. 새 사건도 있었다. GPT-5.4 Scale Tier(미국 데이터 거주)에서 21:36~22:10 UTC에 503 오류가 났다. 원문 "Customers using GPT-5.4 Scale Tier with US data residency experienced elevated rates of HTTP 503 (Service Unavailable) errors on API requests." 공지는 끝난 뒤인 22:28 UTC에 올라왔다. [사건 페이지](https://status.openai.com/incidents/01M9VARJQ2DT0ARA9MM5PCSP4H). Claude 상태 페이지에는 창 안 사건이 없다.
- **Meta "Project Vellum" 책 스캔(Politico 10:00 UTC · The Register 22:02 UTC):** 법원 제출 자료에 나온 내부 문서 원문 "We know that losing this data results in regressions across all major STEM and reasoning benchmarks". Meta 대변인은 원문 "Courts have found this practice to be fair use, as we’ve seen with Anthropic"라고 했다. 어느 소송의 증거물인지가 매체마다 다르다(The Register는 작가 소송, The Verge·Decoder는 출판사 소송). Politico 본문은 읽지 못했다. [The Register](https://www.theregister.com/ai-and-ml/2026/12/14/meta-is-ripping-books-apart-to-scan-them-in-a-desperate-bid-to-catch-up-with-ai-competitors/5316523)
- **한국 정부 '모두의 AI' 12-15 개시(Decoder 14:31 UTC):** 11-27·11-28 판의 후속이다. 원문 "Bae said the service performs nearly 90 percent as well as paid foreign services but didn't say how he measured it." 정부 원 보도자료와 쓰는 모델은 확인하지 못했다. [The Decoder](https://the-decoder.com/south-korea-launches-free-government-backed-ai-service-to-rival-chatgpt/)
- **Axios "NSA 협의로 OpenAI·Anthropic의 암호 경고가 늦어졌다"(Yahoo 전재 10:00 UTC):** 본문 원문 "delayed the companies' ability to brief the industry on their findings by roughly six weeks". 제목의 "up to seven weeks"와 본문 수치가 다르다. 원문 "Spokespeople for OpenAI and Anthropic did not respond to a request for comment". [Yahoo](https://www.yahoo.com/news/politics/articles/nsa-coordination-delayed-openai-anthropics-100004588.html)
- **Amodei 60 Minutes 본방송(CBS 00:00 UTC):** 직전 판 발췌 외의 새 발언은 멸종 위험 10%라는 질문에 대한 원문 "My view is the chance is much lower than that"이다. [CBS](https://www.cbsnews.com/news/anthropic-ceo-dario-amodei-says-ai-extinction-risk-is-much-lower-than-10-percent-60-minutes/)
- **ByteDance Seed3D 3.0(Decoder 18:11 UTC):** 4K 지오메트리·8K 텍스처 3D 생성 모델이다. 가중치는 공개하지 않았고, 즉몽(Jimeng)에서 쓸 수 있다. API는 원문 "后续将在火山引擎提供"다. [Seed 블로그](https://seed.bytedance.com/zh/blog/introducing-seed3d-3-0-finer-detail-more-control)
- **OpenAI "Is insurance the answer?"(RSS 18:00 UTC):** 원문 "This post reflects the author’s own views". 프런티어 에이전트를 내부에 배포할 때 보험을 의무화해 개발 속도를 조절하자는 개인 기고다. [OpenAI](https://openai.com/index/is-insurance-the-answer/)
- **미확인:** Musk "xAI 미공개 1.7T 모델이 2.5T보다 낫다"(Crypto Briefing 16:54 UTC, 원문 "the comparison rests on Musk’s word").
- **재보도라 뺀 것:** OpenAI 물·전력 수치(12-10 판), Claude Duet GA(12-11 판), Gemini Transcribe(12-11 판), "Video game traps"(12-13 판 Tracebit 연구), "암호 연구 차단이 역효과"(12-09 판 Grubbs 에세이).

### 직전 판 후속

- **확인한 상태:** OpenAI API 변경 로그(최신 Dec 11)와 deprecations, Gemini API 변경 로그(최신 12-11, Gemini 4 Argon → Carbon 자동 라우팅 12-15 공지 그대로), Claude 모델 폐기 일정에 새 항목이 없다. HF 주요 조직에서 창 안 새로 만든 저장소는 없고, OpenRouter 신규 등록은 DeepSeek 1214 하나다. Anthropic SEC 새 제출도 없다(최신 12-01 Form 4).
- **진전 없음:** GPT-6.3 Astra 공식 후속, Anthropic 위험 평가·암호 연구 제한에 대한 회사 응답, OpenAI 실적 보도, Claude Duet(12-17), Nasdaq-100 편입(12-21), Qwen4·MiniMax-M4·GLM-5.4·K-EXAONE 새 가중치, 한국 랩 HF.

## 기술 이슈

### 1. NemesIIS–ARTEX가 미국 정부 기관으로 번졌다. USPTO가 침입을 공식 확인했다 (매체보도, The Register 21:15 UTC · Reuters 단독 19:29 UTC)

- **새 사실:** Reuters가 원문 제목 "US space, energy and patent agencies hit by new AI hacking wave, data shows"로 단독 보도했다(본문은 읽지 못했다). [The Register](https://www.theregister.com/cyber-crime/2026/12/14/chinese-speaking-cyberattackers-targeted-nasa-doe-other-agencies-using-artex-kit-and-nemesiis-flaw/5316528)는 원 벤더 보고(12-11~12-12, 과거 판 누락)를 묶었다. SOCRadar 수치는 원문 "150 webshells on 92 servers across 78 organizations, with SYSTEM-level execution achieved on 38 hosts"다.
- **USPTO 확인:** 원문 "experienced a cyber incident on Thursday, December 11, 2026, involving a deliberate intrusion into USPTO systems in a likely attempt to access sensitive agency data and accounts." 동시에 원문 "There currently exists no evidence that sensitive application information or data has been compromised"라고 했다. NASA는 논평을 거부했고, Kentucky는 서버 격리를 확인했다.
- **AI 관여의 한계:** Hudson Rock CTO Alon Gal 원문 "What remains difficult to determine is how much of each individual attack was autonomously conducted by AI versus conventional automation or direct human intervention". NASA 피해는 원문 "cannot independently confirm a NASA compromise from our material alone."
- **랜섬웨어 합류:** 같은 날 [The Register](https://www.theregister.com/cyber-crime/2026/12/14/microsofts-nemesiis-nightmare-deepens-as-ransomware-crews-pile-in/5316408)는 Unit 42가 Exchange 허니팟에서 Sorry 랜섬웨어 배포를 봤다고 전했다. 피해 수치는 원문 "the figures come from the attacker's own records and have not been independently verified."
- **왜 중요한가:** 직전 판들이 다룬 ARTEX(에이전트 공격 프레임워크)가 연방 기관 침입으로 확인된 첫 사례다. MSRC 권고에는 새 개정이 없고(최신 12-09), 창 안 KEV 추가도 없다. 패치와 machineKey 교체가 그대로 할 일이다.

### 2. Vite 취약점 두 번째 악성코드: 개발 서버에 `/_sw_rpc` 백도어를 숨기고 Claude Code·Codex·Antigravity 로그인을 먼저 가져간다 (벤더 리서치 Lupovis 12-13 12:21 UTC, 창 경계 · THN 07:57 UTC 창 안)

- **노리는 파일:** [Lupovis](https://www.lupovis.io/blog/vite-sw-rpc-backdoor-claude-codex-antigravity) 원문 "It reads ~/.claude/.credentials.json , ~/.claude.json and, on macOS, the Keychain item Claude Code-credentials . It reads ~/.codex/auth.json". Antigravity의 Google 토큰, Gemini CLI·opencode·OpenClaw·Hermes 파일, API 중계 설정도 가져간다.
- **심는 것:** 원문 "From then on any POST to a path ending in /_sw_rpc is raw-inflated and run as JavaScript inside the dev server." 원문 "the process ignores SIGINT, SIGTERM and SIGHUP, so Ctrl+C in the terminal no longer stops it." Docker 소켓으로 권한을 올려 운영자 SSH 키를 심고 피해자 개인 키를 회신한다. 원문 "No callback server. The victim never connects out."
- **규모:** 12-12 15:41 UTC 첫 공격 후 7시간 안에 v1~v3가 나왔다. 원문 "48 addresses on 39 networks in 20 countries". 11월 말 판(11-29·11-30)의 LILITH 계열과는 다른 계열이다.
- **영향 범위·대응:** 원문 "Affected: Vite 4.0.0 to 6.4.5, 7.0.0 to 7.3.7, 8.0.0 to 8.1.6, 8.2.0 to 8.2.4, 8.3.0 to 8.3.6, and vite-plus up to 1.5.0." `--host`·`server.host`로 외부에 연 개발 서버만 해당한다. 감염됐다면 원문 "Kill the dev server with kill -9 (it ignores the polite signals) and upgrade Vite before starting it again." 이어서 Claude Code는 다시 로그인해 토큰을 새로 받고 Console에서 API 키를 폐기하라고 했다.
- **왜 중요한가:** 직전 판 AI Hulud(에이전트 설정 파일)에 이어, 개발자 PC의 에이전트 로그인 정보가 1순위 표적이 됐다. 에이전트 CLI 토큰은 장기 OAuth라 유출되면 곧장 사용량과 저장소 접근으로 이어진다.

### 3. Antigravity CLI가 백그라운드 작업 로그를 매초 통째로 다시 쓴다: "25MB 로그에 287GB" (커뮤니티, 이슈 11-18 · HN 459점 10:40 UTC)

- **원인:** [이슈 #1641](https://github.com/google-antigravity/antigravity-cli/issues/1641) 원문 "the agy process truncated and rewrote the task's whole output file ... about once a second." 측정치는 원문 "287 GB in total since start."다. 분석 댓글 원문 "Because each 1-second progress tick both truncates to 0 and closes the descriptor, every tick defeats page-cache coalescing and pushes a full-file write toward flash."
- **창 안 진전:** 12-14에만 재현 댓글 14개가 달렸다(CLI 1.5.30 Linux·macOS·Windows, 데스크톱 2.40.0). 09:40 UTC에 `bug`·`1.5.30` 레이블과 담당자가 붙었지만 Google 측 댓글은 없다. Google AI 포럼은 09-02에 원문 "The issue is no longer reproducible on our end."라고 답한 적이 있다.
- **수정판:** [Antigravity 변경 로그](https://antigravity.google/docs/changelog/)에 데스크톱 앱(Hub) 2.40.1(12-14)이 올라왔다. 원문 "This releases reduces background disk I/O during active sessions and long-running background commands." **CLI(`agy`)는 1.5.30 그대로다.**
- **함정·할 일:** 출력이 계속 나오는 명령(개발 서버, 테스트 러너, `\r` 진행 표시)을 백그라운드로 돌리면 SSD 쓰기가 출력 크기보다 훨씬 커진다. 데스크톱은 2.40.1로 올리고, CLI 사용자는 다음 판이 나올 때까지 긴 백그라운드 명령을 피한다. 커뮤니티 우회책(PR #2570, 제3자 도구)은 공식이 아니다.

### 4. Go 프로젝트의 LLM 기여 정책: 기여자는 모든 줄을 설명할 수 있어야 하고, AI는 공동 저자가 될 수 없다 (공식, go.dev 블로그 12-14 · HN 22:10 UTC)

- **배경:** [Go 블로그](https://go.dev/blog/llm-era) 원문 "“Casual” contributions have tripled, while their rate of successfully landing has halved to only 30%."
- **정책:** 원문 "They can explain every line of code changed or discuss an issue commented on in detail." 원문 "AI tools must not be listed as co-authors." 원문 "If a contribution does not meet these expectations, maintainers may close it without review." AGENTS.md와 자가 확인 절차도 검토 중이다.
- **왜 중요한가:** 주요 언어 프로젝트가 LLM 기여 급증을 수치로 밝히고 리뷰 없이 닫을 근거를 명문화했다. 에이전트로 오픈소스에 PR을 내는 사람은 "설명 책임"이 기준이 된다.

### 5. Microsoft Research: Opus 5.5가 가중치 0.04~0.39%만 고쳐 오픈 모델의 거절을 없앴다. 학습 기반 방어는 버텼다 (공식, 17:01 UTC)

- **결과:** [MSR 블로그](https://www.microsoft.com/en-us/research/blog/small-model-edits-can-remove-ai-refusal-behavior-but-a-training-based-defense-persists/)(Mark Russinovich 등) 원문 "Claude Opus 5.5 found targeted edits to just 0.04–0.39% of the weights that removed refusal behavior from Qwen3-14B and Qwen3.5-27B. But with the Fool’s Gold defense, 53–96% of useful-looking answers to harmful requests still carried a critical flaw, compared with 0–32% without the defense."
- **왜 중요한가:** 오픈 웨이트의 거절 학습은 프런티어 모델이 쉽게 걷어 낸다. 대신 "그럴듯하지만 틀린 답"을 학습시키는 방어는 남는다는 결과다. TRACE Act처럼 오픈 웨이트 규제 논의가 한창일 때 나온 실증이다. 도구 "Sparbliterate"도 함께 공개했다.

### 6. 짧게

- **SGLang critical RCE(GHSA-fpcf-r8v9-57v9, 19:47 UTC):** 이전 취약점을 막으려던 SafeUnpickler를 우회할 수 있었다. 원문 "Remote code execution as the SGLang server user. Anyone who can reach the HTTP port can exploit it on servers without API keys." 0.5.4.post1 이상 0.5.21 미만이 영향을 받는다. 업그레이드는 도구 4번. [권고](https://github.com/sgl-project/sglang/security/advisories/GHSA-fpcf-r8v9-57v9)
- **Google MCP Toolbox 인증 우회(CVE-2026-115487, unreviewed critical, 18:32 UTC):** 0.26.0~1.14.0에서 도구 25개가 `authRequired`를 무시했다. 수정은 10-12에 이미 병합됐고 최신 1.20.0은 해당이 없다. 오래된 판을 고정해 쓰는 곳만 확인하면 된다.
- **Arize Phoenix(GHSA-xffh-vgvr-5fpf, medium, 20:53 UTC):** 원문 "A MEMBER exfiltrates the deployment's shared LLM-provider credentials (keys they cannot read via any API) to an attacker host". 23.0.0에서 고쳤다. [권고](https://github.com/Arize-ai/phoenix/security/advisories/GHSA-xffh-vgvr-5fpf)
- **mcp-memory-service(CVE-2026-151186, high, 03:31 UTC):** 12.4.0 이상 12.11.0 미만에서 한 store의 쓰기 권한으로 다른 store를 고칠 수 있었다.
- **Wiz ZeroDay.Cloud 2026 결과(18:17 UTC):** zero-day 12건, 상금 $810,000이다. gVisor 컨테이너 탈출 2건, LiteLLM 1건, NVIDIA Container Toolkit 3건이 들었다. 글 머리의 "Day 2 $410,000"은 같은 글 표의 $430,000과 다르고, 합계와 맞는 쪽은 표다. [Wiz](https://www.wiz.io/blog/zeroday-cloud-2026-hacking-competition-results)
- **Bernstein·Lange "Cube-root attacks"(12-14):** "AI가 P-256을 2^86으로 깬다"는 소문에 대해 원문 "Our “Non-uniform cracks in the concrete” paper from 2012 already explained how to build such a machine."라고 했다. 기계를 만드는 데 원문 "2 170 operations"(2^170)가 든다고 적었다. NSA에는 원문 "NSA’s severely ambiguous dribbles of information have led to chaos"라고 비판했다. 직전 판들의 ECDLP 논쟁 후속이다. [projectbullrun.org](https://projectbullrun.org/statements/20261214-cuberoot.html)
- **암호학자 성명 서명자 255명 → 298명:** 12-14 01:18 UTC 사본은 255명, 조사 시점은 298명이다(직접 셈). [cryptography-letter.ai](https://cryptography-letter.ai/)
- **TRACE Act 반대 캠페인(HN 372점, 16:32 UTC):** [osaidefense.org](https://osaidefense.org/campaigns/stop-the-trace-act/) 원문 "Sites that host covered AI models would have to collect a name, country, affiliation, and verified email and phone number before a download. Individuals who upload a covered model would have to give a government ID." 법안(H.R. 11301)은 12-09 하원 에너지·상무위원회 회부 뒤 창 안 조치가 없다. 캠페인 운영 주체는 확인하지 못했다.
- **HCP Terraform 재개 예고(HashiCorp 19:31 UTC, HN 515점):** [공지](https://discuss.hashicorp.com/t/78844) 원문 "We expect return to service will be achieved by 8pm Eastern/5pm Pacific on Monday December 14, 2026." 재개 뒤에는 고객이 테넌트별로 직접 다시 켜야 한다. 예정 시각(12-15 01:00 UTC)이 창 뒤라 실제 재개는 다음 판에서 본다. 원인과 영향 고객 수는 여전히 밝히지 않았다.
- **zotero-mcp-server 동적 분석(Socket 12-11, 창 밖·과거 판 누락, THN 창 안 재보도):** 원문 "neither platform’s payload got where it was going or functioned fully as designed". 그래도 원문 "None of this makes the release safe." [Socket](https://socket.dev/blog/zotero-mcp-compromise)
- **AI 관련 malware 권고:** `claude-code-privacy-guard` 1.0.4(npm 20:23 UTC 게시, 22:08 UTC malware 지정, 현재 `latest`는 1.0.3)는 저장소에 같은 시각 릴리스 커밋이 있어 계정 탈취인지 오탐인지 확인되지 않았다. "personal AI assistant"로 위장해 원격 명령으로 파일을 읽어 가는 `@l4sagna/hal-assistant`(재게시본 `@dead.internet.company/hal-assistant`), `netvein-mcp`, `gate-local-mcp`도 malware로 지정됐다.
- **Meta "AI-Assisted Privacy Vulnerability Discovery"(17:00 UTC):** 요구사항 → 통제 → 실패 모드 → 탐색·트리아지 파이프라인과 예시 프롬프트를 공개했다. 실험 단계다. [Meta Engineering](https://engineering.fb.com/2026/12/14/security/exploring-ai-assisted-privacy-vulnerability-discovery/)
- **커뮤니티:** ReverseBench(HN 42점)는 Opus 5.5가 벤치마크 정답을 외웠다는 신호를 주장하지만 표적 테스트가 18개뿐인 개인 저장소다. Aikido Sidequest는 12-13 판 Tracebit 연구(AI 공격 에이전트에 미끼 주기)를 제품으로 옮긴 베타다.

### 직전 판 후속

- **AI Hulud:** 설명이 "Abra Teams Live"인 저장소는 조사 시점 검색에 4개만 나온다(모두 8~9월 생성). 12-13에 생겼던 10개는 검색에서 사라졌다. 삭제·정지인지 색인 문제인지는 확인하지 못했다. 창 안 새 생성은 0건이고, AIR 후속 글은 없다.
- **전역 GHSA(창 안, 직접 셈):** reviewed 7건(모두 npm, AI 무관), unreviewed 486건(critical 39), malware 112건(npm 111, go 1). malware 중 19건은 macOS·Linux용 네이티브 바이너리 하위 패키지 특정 판이고, 원인은 확인되지 않았다. CISA KEV 추가는 0건이다.
- **진전 없음:** FastMCP 새 권고, Superpowers 논쟁, PyPI anthropic-utils류(창 안 pip malware 0건), MSRC Exchange CVE-2026-145693, Vite 보안 수정판(8.4.3에는 보안 항목 없음), GitHub 5월 침해, GitLab 숨김 지시문, Search smuggling.

## 써볼 만한 도구

### 1. (업그레이드, 깨지는 변경 주의) Claude Code 2.1.347 · Agent SDK TS 0.3.347 (공식, npm 17:01 UTC)

- **새 안전장치:** [릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.347) 원문 "Added a check on macOS, Linux and WSL that refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script". `WebFetch` 허용 규칙이 서브에이전트가 읽는 페이지에는 안 먹던 문제도 고쳤다. 새 `/eval-builder`(유료 플랜 베타)는 과거 PR로 `/code-review`를 시험해 `REVIEW.md` 수정이 도움이 되는지 본다.
- **깨지는 변경 4건(원문):**
  - "Changed (breaking) Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`"
  - "Changed (breaking) Agent SDK apps and Claude Code GitHub Actions: read-only Bash commands with shell syntax, such as `$` or brackets, now need the app's permission or a `Bash` allow rule"
  - "Changed (breaking) `CLAUDE_CONFIG_DIR`: when it's set, `~/.claude` instructions stop loading."
  - "Changed (breaking) TLS to refuse trusted root and intermediate certificates that aren't marked as a certificate authority, or that are limited to another use."
- **추천 이유와 함정:** `xargs`로 허용 규칙을 우회하던 구멍이 막혀 보안상 올릴 가치가 있다. 다만 `-p`·SDK·Actions 무인 자동화는 업그레이드만으로 멈출 수 있다. `$`나 괄호가 든 읽기 전용 명령에 허용 규칙이나 `canUseTool`을 먼저 넣는다. `CLAUDE_CONFIG_DIR`를 쓰면 `~/.claude/CLAUDE.md`가 더는 읽히지 않는다. 사내 CA 인증서가 CA로 표시되지 않았다면 연결이 실패한다. npm dist-tags는 `latest`·`next` 2.1.347, `stable` 2.1.345다.
- **설치:** `npm i -g @anthropic-ai/claude-code@2.1.347` · [Agent SDK TS 0.3.347](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.347)

### 2. (업그레이드 주의) Claude Plugins API 정식 출시: SDK를 올리면 문자열 값이 오류 없이 바뀐다 (공식, 플랫폼 릴리스 노트 12-14 · SDK 20:12~20:56 UTC)

- **무엇:** [플랫폼 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview) 원문 "The Plugins API is out of beta and no longer requires the `ce-plugins-2026-09-01` beta header." Python 2.21.0, TS 1.21.0, Go 2.22.0, anthropic-cli 2.20.0이 함께 나왔다.
- **함정:** [Python SDK v2.21.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.21.0) 원문 "content_scan.reason is now an enum, and its values change from kebab-case to snake_case: credential-exposure becomes credential_exposure. Code that compares the old strings stops matching, with no error." 베타 메서드 `set`은 `update`로 이름이 바뀌었다.
- **할 일:** Enterprise 플러그인 파이프라인에서 `content_scan.reason`을 비교하는 코드를 업그레이드 전에 고친다. 오류 없이 조용히 매칭이 끊기는 종류라 테스트로 잡기 어렵다.

### 3. (써볼 만한 기능) DeepSeek V4.1 Flash의 컴퓨터 사용을 Claude Code·Codex에 붙이는 공식 경로 (공식, 12-14)

- **무엇:** [Computer Use 가이드](https://api-docs.deepseek.com/guides/computer_use/) 원문 "DeepSeek Harness (DSH) includes built-in support for Computer Use, which is disabled by default." Claude Code·Cursor에는 원문 "need an MCP server to gain them"이라며, DSH 내장 Computer Use MCP 서버를 stdio로 붙이는 방법을 안내한다. [DeepSeek Harness dsh-v0.3.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2)(08:36 UTC, 프리릴리스)는 `dsh --profile cua-mcp` 템플릿을 추가했다.
- **추천 이유:** 저렴한 오픈 웨이트 모델로 컴퓨터 사용 에이전트를 시험해 볼 수 있는 가장 짧은 경로다.
- **제약·함정:** 원문 "Computer Use supports macOS 14 or later and Windows 11 x64. WSL is not supported." Cloudflare Workers AI는 날짜 붙은 ID까지 바꾼다. 원문 "On December 28, 2026 (two weeks from launch), Workers AI will automatically alias `@cf/deepseek-ai/deepseek-v4.1-flash-1017` to `@cf/deepseek-ai/deepseek-v4.1-flash-1214`." [Cloudflare 변경 로그](https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/)

### 4. (보안 업그레이드) SGLang 0.5.21 이상, 가능하면 1.0.0 (공식 권고, 19:47 UTC)

- **이유:** 기술 6번의 critical RCE다. API 키 없이 HTTP 포트가 열린 서버는 누구나 코드를 실행할 수 있었다. 원문 "As a separate safeguard, 1.0.0 requires `--admin-api-key` for both routes and refuses them when no admin key is configured". 1.0.0으로 올리면 관리자 키를 설정해야 해당 경로가 열린다.
- **링크:** [GHSA-fpcf-r8v9-57v9](https://github.com/sgl-project/sglang/security/advisories/GHSA-fpcf-r8v9-57v9)

### 5. (써볼 만한 도구) Grad: 운영 트레이스로 작은 모델을 사후학습하는 오픈소스 스택 (커뮤니티, Show HN 128점 17:25 UTC)

- **한 줄 설명:** [README](https://github.com/gradiated/grad) 원문 "Turn production traces into small models that do one job well." Langfuse·LangSmith·Braintrust·PostHog 트레이스나 HF·jsonl·parquet 데이터로 라우터, decision model, SFT, RL 레시피를 돌린다. MIT 라이선스이고, `grad local up`으로 로컬에서 띄우거나 Kubernetes에 자체 호스팅한다.
- **추천 이유:** 이미 쌓인 에이전트 트레이스로 반복 작업용 소형 모델을 만들어 비용을 줄이는 흐름을 한 번에 시험해 볼 수 있다.
- **한계:** 작성자 원문 "it hasn't got anything around data cleaning and evals yet". README 원문 "`grad` is in active development and currently in beta." "100~1000배 저렴" 주장은 자체 보고라 검증하지 않았다. 빠른 시작은 클라우드 로그인 기준이다.

### 6. (업그레이드) Copilot CLI 1.0.126 정식판, npm `latest` 이동 (공식, 17:03 UTC)

- **새로 보이는 것:** 직전 판에서 다룬 프리릴리스 내용(GPT-6.3 Astra 선택, 멈춘 MCP 호출 시간 제한)에 더해, [릴리스](https://github.com/github/copilot-cli/releases/tag/v1.0.126) 원문 "Keep automatic tool approval with --yolo disabled when a required managed settings refresh fails before any policy is loaded."
- **깨지는 변경:** 원문 "Users who previously relied on a readable `GH_CONFIG_DIR` with `sandbox.auth.gh` off must enable `sandbox.auth.gh: true` for GitHub CLI authentication."
- **설치:** `npm i -g @github/copilot@1.0.126`

### 7. 짧게

- **MCP Registry v1.8.31(10:51 UTC):** 직전 판에서 스테이징에만 켰던 AI Catalog(`/.well-known/ai-catalog.json`)를 프로덕션에 켰다. 응답은 약 42MB다(직접 측정). [릴리스](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.31)
- **MCP Rust SDK rmcp 3.14.0(15:00 UTC):** 원문 "reject CIMD client IDs with userinfo, fragments or dot segments". [릴리스](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.14.0)
- **FastMCP TS 1.19.0(22:55 UTC, 권고 없음):** 원문 "`createOpenAPIServer` now rejects path parameter values that contain slashes or `.` and `..` segments, encoded or not". GenerativeUI 표현식은 QuickJS(WASM) 안에서 돌도록 격리했다. [릴리스](https://github.com/PrefectHQ/fastmcp/releases/tag/%40prefecthq%2Ffastmcp-ts%401.19.0)
- **`@skillland/validator`(Show HN 25점, MIT):** SKILL.md 린터다. 규칙 61개이고, `--installed`로 설치된 스킬 전체를 검사한다. 작성자 자체 보고는 원문 "I ran it on 4k+ popular skills: 1k+ never say when to use them, and 100+ pipe a download into a shell." [저장소](https://github.com/skillland-io/skill-validator)
- **openai/plugins에 Daybreak 추가(22:05 UTC 병합):** API 키로 로그인한 Codex 사용자용 보안 스킬 묶음이다. 원문 "The plugin provides 17 skills in chat, including policy review, local scans, triage and fixes." [PR #450](https://github.com/openai/plugins/pull/450)
- **claude-plugins-official security-guidance 2.0.26(21:48 UTC):** 커밋·푸시 리뷰에서 diff를 데이터로만 다루도록 고쳤다. 원문 "the diff in a block of its own followed by a fixed line, so the diff is handled as data only." [PR #7372](https://github.com/anthropics/claude-plugins-official/pull/7372)
- **Cloudflare MCP server portals가 Skills over MCP 지원(12-14):** 원문 "Existing server permissions apply, and no separate portal setting is required." [변경 로그](https://developers.cloudflare.com/changelog/post/2026-12-14-mcp-portals-skills/)
- **GitHub 변경 로그:** npm이 2FA를 우회하는 세분화 토큰의 직접 게시를 끝낸다. 원문 "npm is targeting February 28, 2027, to end direct publishing with granular access tokens (GATs) that bypass two-factor authentication (2FA)." 대안은 trusted publishing이다. [공지](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/). package firewall은 PyPI를 지원하기 시작했다(Enterprise Cloud 공개 프리뷰). 직전 판의 악성 PyPI 패키지 같은 것을 조직 단위로 막는 데 쓸 수 있다. [공지](https://github.blog/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/)
- **Copilot CLI 1.0.127-0(프리릴리스)·Copilot SDK 2.0.13:** ACP 세션이 수동 권한 모드에서 읽기 전용 셸 명령도 묻는다. SDK에는 프로젝트 확장용 저장소 신뢰 정책(opt-in)이 들어갔고, MCP 도구 호출 전체 기본 상한은 원문 "The default overall limit is 5 minutes"다.
- **OpenAI Agents SDK Python 1.0.0-alpha.7(18:53 UTC, 알파):** 명령 승인을 시도 단위로 바꿨다. 원문 "Remove any cache that reuses a decision by command or call ID." [릴리스](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7)
- **ACE Music v0.2.0(13:50 UTC, 직전 판 도구 2번 후속):** 직전 판이 지적한 DNS 리바인딩 문제의 수정 PR #78("Refuse API requests from other sites and non-loopback Host names")이 들어갔다. v0.2.0으로 올리면 "로컬 API를 꺼 두라"는 권고는 풀어도 된다.
- **보류:** Launch HN AgentJam(51점)은 원문 "a network that allows any agent to discover, message, and pay other agents for work."이다. OAuth 연동을 제3자 에이전트에 맡기는 구조라 신뢰 경계를 따져 봐야 해서 추천하지 않는다. TabRetake(Playwright·FFmpeg로 앱 데모를 JSON에서 다시 녹화)는 AI 도구는 아니지만 데모 영상 관리에 쓸 만하다.
- **창 안 새 판 없음:** Codex CLI(npm `latest` 0.177.4, 알파만), Gemini CLI(stable 0.73.0), Antigravity CLI(1.5.30), OpenCode, Qwen Code, claude-code-action, FastMCP Python, MCP SDK(Python·TS)·Inspector·레퍼런스 서버, Claude Agent SDK Python, LiteLLM, vLLM, transformers, llama.cpp(빌드만), Ollama(rc만), Superpowers, GitHub MCP Server, Google ADK, Vercel AI SDK. zotero-mcp-server는 Registry 최신이 0.18.0 그대로다. GitHub Copilot 모델 6종 은퇴(12-14 예정)는 시행 공지를 찾지 못했다. 지원 모델 문서에는 여섯 모델이 아직 GA로 남아 있다.

## 주목할 점

- **"컴퓨터를 대신 쓰는 에이전트"가 소비자 기본 기능이 됐다.** 같은 날 OpenAI(유료, Mac 앱), Google(무료, 한국 포함), DeepSeek(오픈 웨이트, 외부 도구 연결)가 각자 다른 방식으로 내놨다. 공통으로 바뀐 것은 비용 구조다. ChatGPT는 Codex와 한도를 합쳤고, Anthropic Auto 라우터는 관리자 제한을 덮어쓴다. 에이전트 기능을 켜기 전에 한도와 과금이 어디서 깎이는지 먼저 봐야 한다.
- **개발자 PC의 에이전트 로그인 정보가 공격자의 1순위가 됐다.** 직전 판의 AI Hulud(에이전트 설정 파일 감염)에 이어 Vite 백도어(에이전트 토큰 탈취)가 나왔다. Claude Code가 `xargs` 우회와 홈 폴더 `rm`을 막은 것도 같은 흐름이다. `~/.claude`·`~/.codex`의 토큰은 비밀번호처럼 다루고, 외부에 연 개발 서버는 닫는다.
- **다가오는 일정:**
  - 이번 주: **HCP Terraform 재개(12-15 01:00 UTC 예정, 테넌트별 수동 재개)**, 한국 '모두의 AI' 개시·Gemini 4 Argon → Carbon 자동 라우팅·Gemini API Lyria RealTime 종료·Muse Ember 1.1 무료 기간 종료·OpenAI 셀프서브 파인튜닝 신규 작업 마감(12-15), **Claude Duet이 Team 플랜에서 켜짐(12-17)**, Claude Desktop Gateway 설정 4개 미지원·Lutnick 상원 청문회·Acronis KEV 기한(12-17), Gemini agent(기업용)에 OpenAI 모델 프리뷰(예고).
  - 12월 중후반: **Anthropic Nasdaq-100 편입(12-21)**, **Copilot Studio 실시간 에이전트 보호 차단 설정 이전 기한(12-23)**, F5 AI Guardrails KEV 기한(12-23), GPT-5.6 Sol·Terra 은퇴(12-23), PAN-OS KEV 기한(12-24), **Cloudflare Workers AI DeepSeek 1017 → 1214 자동 별칭(12-28)**, Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Gemini 3.8 Flash 도입가 종료·**MCP Inspector 1.x 지원 종료(01-01)**, Zapier MCP 무료 종료(01-05), Google AI Ultra 타사 코딩 에이전트 파일럿 종료(01-09), Amodei·Mann의 음악 출판사 수정 소장 답변 기한(01-11), **Gemini 4 캐시 쓰기 과금 시작(01-12)**, Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), **Anthropic 다음 대형 사전학습 시작(2027년 1월 이후)**, GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), DeepSeek 상장 서류 제출 목표(02-06, 보도), VS Code Local 하네스 제거(2027년 2월), **npm 2FA 우회 토큰 직접 게시 종료(2027-02-28)**, Chrome·Edge P-256 CA 불신(2027-03-15), LangGraph v3 이벤트 스트리밍 제거(1.4.0), meteorjson 유지 기한(2027-05-31).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Reuters 단독(CAPTCHA), Politico(Cloudflare), TechCrunch·Dark Reading(Cloudflare), StreetInsider(Cloudflare), Lean Zulip(로그인)은 읽지 못했다. SOCRadar·Hudson Rock·Infrawatch 원 보고는 The Register 인용으로만 대조했다.
  - openai.com·help.openai.com·THN·Scientific American은 변환본(r.jina.ai)으로 읽었다.
  - Antigravity 2.40.1의 "Fixes (2)" 상세, DeepSeek 뉴스 글 이미지 속 RSI 벤치마크 수치, Skydive 도움말 본문은 읽지 못했다.
  - Microsoft 보안 블로그·BleepingComputer·SecurityWeek·GTIG·Dragos·Socket 피드가 0건을 돌려줬다(차단 또는 형식 문제). xAI 릴리스 노트는 오래된 내용이었고, Z.ai 릴리스 노트는 08-26에서 멈췄으며, Alizila RSS는 빈 응답이었다.
- **시각이 날짜만 있거나 추정인 원문:** DeepSeek 변경 로그·뉴스, Claude 변경 로그·플랫폼 릴리스 노트, ChatGPT 릴리스 노트, Codex 변경 로그, OpenAI RSS 글(날짜만 신뢰), Skydive 시스템 카드, Seed3D 블로그, Go 블로그(Wayback·HN으로 보완), Antigravity 변경 로그, Cloudflare 변경 로그, osaidefense 페이지(12-12 표기), Bernstein·Lange 글, Reuters 첫 게시 시각, Claude Code npm `stable`이 2.1.345로 옮겨진 시각.
- **확인하지 못한 것:** Alpöge 증명 식별자가 의도적으로 가려졌는지, Meta 책 스캔 건의 정확한 소송명, '모두의 AI'의 정부 원 발표와 모델, Anthropic 리셀러 원 보도자료, AI Hulud 마커 저장소가 사라진 이유, `claude-code-privacy-guard` 1.0.4가 실제 악성인지, 네이티브 바이너리 malware 19건의 원인, 이슈 #1641 담당자 계정의 소속, Antigravity 2.40.1이 문제를 완전히 고쳤는지, HCP Terraform이 실제로 재개됐는지(창 직후).
- **재현하지 않은 것:** 모든 벤치마크(DeepSeek, Skydive, ReverseBench, Grad)와 측정치(#1641), 악성코드 동작이다. 도구·패키지·모델은 설치하거나 실행하지 않았다. GHSA·KEV 개수, 성명 서명자 수, 마커 저장소 수, AI Catalog 응답 크기는 공개 API와 페이지에서 직접 셌다.
- **놓쳤을 수 있는 범위:** HN은 창 안 20점 초과 스토리 80개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록(약 900줄)은 제목으로 걸렀고, 링크 디코더가 조사 중반부터 실패해 Bing 뉴스로 대체했다. 전역 GHSA unreviewed 486건은 AI 키워드와 critical만, MCP Registry 창 안 게시분 3,818개 버전은 벤더 이름 패턴으로만 걸렀다. GitHub 릴리스는 `tool_repos.spec` 142개 저장소, npm·PyPI는 주요 패키지 약 45개만 봤다.
