---
title: "2026-12-16 AI 브리핑"
date: 2026-12-16T08:00:00+09:00
tags: [ai-briefing, openai, anthropic, google, security]
description: "OpenAI가 Beal 추측 증명과 Lean 형식화를 내놓아 같은 날 독립 검사를 통과했고, Anthropic은 내부 에이전트 43,000개 규모와 상주 평가자 법제화 촉구를 공개했으며, GPT-6 Cyber가 실행 중에 익스플로잇을 고쳐 매번 성공시킨 실험과 AI 애드온 패키지 이름 탈취가 보안 쪽 화두가 됐다."
---

> 조사 범위: 2026-12-15 08:00 ~ 2026-12-16 08:00 KST(2026-12-14 23:00 ~ 12-15 23:00 UTC, 미국 월요일 15:00 PST ~ 화요일 15:00 PST). 직전 브리핑(12-15 판)의 조사 창 종료 시각부터 24시간이다. 조사는 창 종료 직후(12-15 23시대 UTC)에 했다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub 커밋·PR·릴리스·권고 시각, npm·PyPI 업로드 시각, HF 커밋, OpenRouter `created`, 상태 페이지 API, HN Algolia `created_at`으로 확인했다. HN 점수는 조회 시점 값이다.

미국 화요일 창이다. 새 범용 모델은 없었다. 대신 AI가 만든 수학 증명과 그 검증, 랩 내부의 에이전트 규모, 공격에 쓰이는 에이전트가 같은 날 한꺼번에 나왔다. 도구 쪽은 FastMCP 권고 9건과 Anthropic Terraform provider의 깨지는 변경처럼 "올리기 전에 읽어야 하는" 업데이트가 많았다.

## 오늘의 핵심 요약

- **OpenAI가 Beal 추측(Fermat의 마지막 정리를 일반화한 1993년 추측)을 증명했다는 원고와 Lean 증명을 냈고, MIT Sutherland의 독립 검사가 같은 날 "all pass"가 됐다.** 다만 검사된 Lean 증명은 논문 증명과 다르고, 증명은 큰 전수 계산에 기댄다.
- **Anthropic이 내부에서 상시 돌아가는 에이전트가 약 43,000개(직원 약 5,300명)라고 밝혔다.** 같은 날 상주 독립 평가자를 2027년에 법으로 의무화하라고 촉구했고, OpenAI·Meta와 함께 AI를 쓴 러시아군 기만 모집 작전을 처음으로 공동 공개했다. Google·NVIDIA·InternLM은 생성 없이 확률만 내는 "결정 모델"을 하루에 내놨다.
- **보안 쪽은 "에이전트가 공격을 실행 중에 고친다"가 현실이 됐다.** OpenAI 실험에서 GPT-6 Cyber는 고정 익스플로잇이 매번 실패한 서버를 매번 뚫었다. Microsoft는 에이전트 공격 도구가 공급망 침해에 쓰였다고 평가했다. AI 애드온이 설치하라고 적어 둔 npm 이름 784개가 남에게 넘어갔다.

## 모델 소식

### 1. OpenAI가 Beal 추측을 증명했다고 주장했다. Lean 증명은 같은 날 독립 검사를 모두 통과했다 (공식 저장소, PR 병합 07:46 UTC · HN 156점)

- **무엇이 나왔나:** `openai/math` [PR #9](https://github.com/openai/math/pull/9)가 07:46 UTC에 병합되면서 family 385 원고 4편과 Lean 파일이 올라왔다. [history.md](https://github.com/openai/math/blob/main/history.md) 원문은 "They prove Beal’s conjecture, giving a new proof of Fermat’s Last Theorem, and settle the Erdős–Mollin–Walsh conjecture on three consecutive powerful integers."다. 원고는 [README](https://github.com/openai/math) 원문대로 "produced by an unnamed internal OpenAI model"이다. 증명에는 큰 유한 계산이 들어간다. 2^57 아래를 전수 열거하는 보조정리가 있다.
- **범위 단서:** [범위 문서](https://github.com/openai/math/blob/main/lean/docs/385.md) 원문은 "The Lean proof of Beal’s conjecture differs from the proof in the first paper, and the formalization does not cover the main results of the other three papers."다. PR 본문에는 "Lean, Comparator and the numerical searches were not rerun while preparing this PR."라고 적혀 있다.
- **독립 검사:** MIT Andrew Sutherland의 [검사 페이지](https://math.mit.edu/~drew/beal/)는 15:21 UTC 갱신에서 "Current state: all pass"가 됐다. 검사 범위는 "925 modules and 176,218 lines of Lean"이다. Beal 명제는 google-deepmind/formal-conjectures의 같은 선언과 일치한다("Matches Formal Conjectures"). 다만 페이지는 원문 "whether they say what the papers claim is a separate question, not settled by these checks."와 "The proof relies on large finite computations carried out by the kernel."로 한계를 적었다.
- **반응:** HN([50902382](https://news.ycombinator.com/item?id=50902382) 156점, 중복 [50905945](https://news.ycombinator.com/item?id=50905945) 87점)은 "Fermat의 더 짧은 증명"이라는 평가와 "전수 계산에 기댄다"는 지적으로 갈렸다. 이름 있는 수학자의 공개 논평은 조사 시점에 찾지 못했다.
- **왜 중요한가:** 1993년부터 열려 있던 유명한 추측을 풀었다는 주장이 기계 검사까지 같은 날 통과했다. 다만 검사된 것은 논문과 다른 Lean 증명이다. 사람이 읽고 검토할 수 있는 증명인지는 아직 남은 질문이다. 직전 판들의 Schanuel 검사 페이지는 조사 시점에도 "running"(마지막 갱신 12-12)이다.

### 2. Anthropic "Evidence from scaling agents": 상시 에이전트 약 43,000개, 직원 약 5,300명 (공식, 페이지 날짜 12-15 · HN 32점)

- **원문 수치([글](https://www.anthropic.com/institute/scaling-agents)):**
  - "By October 2026, our most-used internal agent platform had about 43,000 agents running at any one time, compared with about 5,300 employees."
  - "In August, Claude led 26% of our AI R&D, up from under 1% in February."
  - Anthropic Epoch Capabilities Index(AECI) 기준 원문 "Claude has improved more than twice as quickly since late 2025 as in the years before. This coincides with a 500-fold increase in the hours of agent work".
  - 에이전트 팀을 키울수록 같은 성능에 빨리 도달하는 정도("team scaling factor")는 내부 시험 14개에서 0.38~0.91로 과제마다 달랐다.
- **매체 제목 주의:** Business Insider 제목 "97% of messages … written by AI agents"는 원문과 반대다. 원문은 "In March, 97% of messages in public channels at the company were sent to or from a person; by October, over 99% were sent to or from an agent"다. 매체들의 "8 대 1"도 원문 표현이 아니라 43,000 ÷ 5,300을 계산한 값이다.
- **한계도 적었다:** 원문 "when many agents work together, they can become overcautious, applying instructions more widely than intended." CryptoSlate의 "Claude 에이전트가 의도하지 않은 승인 규칙을 강제했다" 기사는 이 대목을 옮긴 것이다.
- **왜 중요한가:** 프런티어 랩이 내부 연구의 자동화 비율과 능력 가속을 직접 수치로 낸 첫 사례다. 다만 AECI는 Anthropic이 Epoch와 만든 지수이고, 외부에서 재현할 수 없다.

### 3. "결정 모델" 세 개가 같은 날 나왔다: Gemini Decision 2, NVIDIA Nemotron 3.5 Decision, InternLM Sage-Decision-1.5 (공식)

- **Gemini Decision 2(blog.google 21:00 UTC):** [발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) 원문 "Gemini Decision 2 ties for the top spot on the Artificial Analysis Decision Index with a score of 79. It also lowers end-to-end API latency to 120-170 ms." 가격은 원문 "the same price of $0.10 per 1M input tokens with $0 output tokens"다. Decisions API 출시 뒤 "more than 30 billion decisions"를 처리했다고 밝혔다. 모델 ID는 `gemini-decision-2`다([변경 로그](https://ai.google.dev/gemini-api/docs/changelog)).
- **NVIDIA Nemotron 3.5 Decision 8B(HF 13:10 UTC):** [모델 카드](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)상 출시일은 "December 15, 2026"이고 라이선스는 OpenMDW다. 12-02 판에서 "12월 중순 공개 예정"으로 적은 것이 실제로 나왔다.
- **InternLM Sage-Decision-1.5(HF 08:53 UTC):** 0.8B~27B 다섯 크기, Apache-2.0이다. [카드](https://huggingface.co/internlm/Sage-Decision-1.5-27B) 원문 "returns a calibrated probability distribution for every question in a single forward pass."
- **왜 중요한가:** 글을 생성하지 않고 확률만 내는 분류·라우팅 전용 모델이 상용 API와 오픈 웨이트 양쪽에서 하루에 갖춰졌다. 출력 토큰 0이라는 가격 구조라서, 에이전트 앞단에서 "이 요청을 실행할까"를 판정하는 비용이 크게 낮아진다.

### 4. Google: Lyria 4 정식 출시, Lyria RealTime은 예고대로 종료, Gemini 4 과학 성과 보고 (공식, 17:30~18:00 UTC · HN 61점)

- **Lyria 4:** [DeepMind 글](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)에 따르면 곡 구조를 먼저 계획한 뒤 생성하고, 구간 단위 수정과 스템 교체가 된다. 길이는 "tracks from 45 seconds up to five minutes"이고 모든 출력에 SynthID가 들어간다. API 가격은 [변경 로그](https://ai.google.dev/gemini-api/docs/changelog) 원문 "on the paid tier (no free tier) at $0.10 per request, including each edit turn"이다.
- **Lyria RealTime 종료:** 같은 변경 로그에 `lyria-realtime-exp`와 Live Music API가 종료됐고 원문 "the API doesn't automatically reroute requests."라고 적혔다. 12-08 판의 예고가 그대로 시행됐다. 실시간 음악 생성의 대체 모델은 없다.
- **Flow 에이전트:** 대화 하나로 60초짜리 다중 컷 영상을 계획·생성·편집한다. Ultra 대상 조기 접근이고 확대는 "early 2027"이다([글](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-agent-preview/)).
- **Gemini 4 과학 보고:** [글](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/) 원문 "Across 15 CASP17 targets … Gemini lifted average 3D accuracy (TM-score) when using AlphaFold 3 from 0.66 to 0.84". 3D 수동 양자 메모리 증명은 Lean 4로 검증했다고 적었지만 동료 검토 전 프리프린트다. 무료 접근 파일럿 참여자는 "more than 10,000"이다.

### 5. Anthropic·OpenAI·Meta 첫 공동 위협 공개: AI로 운영된 러시아군 기만 모집 작전 (공식, 페이지 날짜 12-15 · HN 39점)

- **Anthropic([글](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia), 그룹명 GTG-23003):** 문제의 계정은 "one of at least 12 accounts"였고, 운영 조직은 "a team of at least 52 people"이었다. 원문 "about 190 people entered the recruitment pipeline in September 2026 … At least 61 were processed for visas, and at least 15 were recorded as having arrived in Russia. One person was recorded as having enlisted". Claude는 모집 대상 관리용 CRM과 위치 추적 앱을 만들고 유지했고, 모집 대본과 이동 경로 계획에도 쓰였다. 서류 위조 같은 일부 요청은 거절했다. IOC와 YARA 규칙도 공개했다.
- **OpenAI([보고서](https://disrupting-deceptive-war-recruitment-russia.openai.chatgpt.site/)):** 원문 "In our first joint threat exposure, OpenAI, Anthropic, and also Meta detail exactly how this deceptive campaign ran". 작전이 쓴 도구로 "Codex, Claude, Grok, Gemma, Qwen, Cursor"를 꼽았다. Meta도 [투명성 페이지](https://transparency.meta.com/recent-updates/reporting-deceptive-recruitment-network-across-tech-platforms)를 냈다.
- **왜 중요한가:** 경쟁하는 세 랩이 같은 작전을 한 문서로 공개한 첫 사례다. 공격자가 여러 회사 모델을 섞어 쓰기 때문에 한 회사의 계정 차단만으로는 전체 그림이 안 보인다는 점을 보여 준다.

### 6. Anthropic: "상주 독립 평가자"를 2027년에 법으로 의무화하라고 촉구했다. 같은 날 영국 의회의 미가림 보고서 2차 요구는 거부했다 (공식 + 매체보도)

- **정책 원칙([글](https://www.anthropic.com/news/policy-principles-embedded-evaluators)):** 원문 "We believe embedded evaluation should be required across the industry, and we urge policymakers to pass such laws in 2027." 대상은 10²⁵ FLOP 넘게 학습한 모델이고, 원칙은 7개다. METR 팀을 이미 내부에 상주시켰다고 밝혔다.
- **영국 의회 거부([The Decoder](https://the-decoder.com/anthropic-rejects-uk-parliaments-second-request-for-unredacted-ai-safety-report/) 19:56 UTC):** 12-11 자 서한으로 METR 보고서 미가림본의 비공개 열람 요구도 거절하고, 대신 비공개 브리핑을 제안했다. 원문 "Anthropic said the redacted material could help other AI developers move faster." 12-05 판의 1차 거부에 이은 두 번째다. 의회 서한 원문은 Cloudflare에 막혀 직접 읽지 못했다.
- **왜 중요한가:** 평가자 상주를 법으로 강제하자고 하면서, 그 평가자가 쓴 보고서 원본은 입법부에도 주지 않았다. 평가 결과를 누가 어디까지 볼 수 있느냐가 앞으로 법안의 핵심 쟁점이 된다.

### 7. Anthropic 제품: Claude Science 단독 앱이 오늘(12-16) 끝난다. 작업은 직접 옮겨야 한다 (공식, 변경 로그 12-15)

- **Claude Science:** [글](https://claude.com/resources/articles/claude-science-easier-to-use-and-share) 원문 "the standalone Claude Science app will be available until December 16, 2026, on Pro, Max, Ultra, and Team plans, and until January 8, 2027, on Enterprise plans." 원문 "Anthropic can’t move it automatically"라서 `claude.ai/move-claude-science`에서 직접 옮겨야 한다. Claude 안의 기능은 "Claude Science is in beta and included in paid plans, with no change to pricing."이다.
- **그 밖의 변경 로그:** [Claude Code 음성 대화](https://claude.com/changelog/voice-conversations-in-claude-code) 베타(웹·데스크톱, Pro·Max·Ultra·Team), [Salesforce in Claude](https://claude.com/changelog/salesforce-in-claude-is-generally-available) 정식 출시(Team·Enterprise), Max 플랜 프로필 베타.
- **API 쪽 변화([플랫폼 릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview) 12-15):** 원문 "The Claude API has started to reject more calls from Claude Managed Agents cloud sandboxes with `limited` network access, such as calls with another organization’s API key or token. The errors reach sandboxes in stages." Managed Agents 샌드박스에서 다른 조직 키로 API를 부르는 흐름이 있으면 단계적으로 깨진다.

### 8. Google: Gemini Mac 앱의 컴퓨터 사용을 한국 등 4개국에서 무료로 열었다 (공식, Gemini 앱 릴리스 노트 12-15 · The Verge 21:45 UTC)

- [Gemini 앱 릴리스 노트](https://gemini.google/release-notes/) 원문 "Rolling out free of charge in English to personal Google accounts (18+) in the U.S., India, Japan, and Korea." 작업은 별도 가상 디스플레이에서 돌아 사용자의 화면을 가로채지 않는다. 유럽은 빠졌다. Mail·Notes·Calendar·Messages 등 Apple 앱 연동은 미국 영어에만 열렸다.
- 직전 판의 Gemini agent 무료화(한국 포함)에 이은 것이다. OpenAI Skydive가 Pro·Business Premium 유료 전용인 것과 대비된다.

### 9. 짧게

- **OpenAI 기업 AI 보고서([글](https://openai.com/index/enterprise-ai-in-2027/), RSS 12-15):** 원문 "the gap between typical and frontier firms (those in the top 10%) widened from 4.9× in May to 8.1× in November." 에이전트형 제품이 "accounting for 76% of enterprise output tokens, up from 38% in the past six months"라고 했다.
- **OpenAI, 새 연방 AI 기관 제안(Axios 단독, [AP 전재](https://www.twincities.com/2026/12/15/openai-federal-regulation-artificial-intelligence/) 17:31 UTC):** AP가 인용한 OpenAI 메모 원문 "Our starting point is a simple principle: AI should advance only as fast as people can control it". 메모 원문은 찾지 못했다.
- **Anthropic Economic Index 12월([보고서](https://www.anthropic.com/research/economic-index-december-2026-report)):** 원문 "AI has not visibly affected unemployment or wages." 응답자가 AI가 혼자 할 수 있다고 본 업무 비율은 "44% of their work tasks entirely on its own, up from 36% in April"이다.
- **DeepSeek 1214 제3자 평가([The Decoder](https://the-decoder.com/deepseeks-newest-model-beat-rivals-on-hacking-performance-and-price/) 18:47 UTC):** Blackbox Arena 해킹 과제에서 "solved 37 of 100 tasks … At $1.08 per solution"이었고, 원문 "It didn't refuse any requests on safety grounds"였다. DeepSeek 공식 새 글이나 가격 변경은 없다.
- **ChatGPT 릴리스 노트 12-15([원문](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)):** dot 이메일이 Plus로 확대됐고(12-09 판은 Pro·Business), Read Aloud 새 음성이 나왔다. 옛 음성은 2027-01-05에 은퇴한다.
- **OpenAI 상태 페이지:** ChatGPT·Codex 오류(00:49~01:43 UTC), Responses API background mode 오류(09:46~13:48 UTC)가 있었다. "Some private plugin skills may not load in ChatGPT"는 20:25 UTC에 원인을 찾았다고 했고 조사 시점까지 해결되지 않았다. Claude 상태 페이지에는 창 안 사건이 없다.
- **Kling 4.5 Preview([The Decoder](https://the-decoder.com/kling-ai-launches-kling-4-5-preview-generating-45-second-ai-video-clips-in-one-pass/) 17:31 UTC):** 최대 45초 영상을 한 번에 생성한다. 1080p 가격은 "$0.072 per second"다.
- **NYT–Google AI 라이선스([The Verge](https://www.theverge.com/tech/1056950/nyt-google-ai-licensing-deal)):** 학습과 AI 제품 안 요약·발췌가 포함된다. NYT의 OpenAI·Microsoft 등 상대 소송은 계속된다.
- **Meta Muse Windows 앱([The Verge](https://www.theverge.com/games/1056824/meta-muse-windows-app)).**
- **OpenRouter 신규:** `juice/juice-1`(21:00 UTC, MagicPath 디자인 모델), `qwen/qwen3.8-flash-next`(20:32 UTC). Qwen3.8-Flash-Next 가중치는 8월부터 HF에 있어 새 모델은 아니다.
- **Mistral:** 프랑스 정부가 €229M 인프라 대출의 절반을 보증한다(Reuters 보도).
- **재보도라 뺀 것:** Anthropic 리셀러(직전 판), Explore(12-10 판), 시너고그 위협 제보(12-14 판), 본사 앞 단식 농성(11-27 판부터).

### 참고: 창 경계 항목

- **Apple Intelligence 중국 출시, Qwen 연동([Apple 중국 뉴스룸](https://www.apple.com.cn/newsroom/2026/12/apple-intelligence-features-are-available-to-users-in-china/)):** 첫 보도가 12-14 17:27 UTC로 직전 창 안이었는데 직전 판이 놓쳤다. Siri·글쓰기 도구·시각 지능에서 Qwen(千问)을 쓴다. Siri의 새 AI 기능은 중국에서 빠졌다는 보도가 있다.
- **xAI API 요청 속도 제한(release notes "December 14", 날짜만):** 급증 요청에 429 `slow_down`을 돌려주는 "Ramp limits"가 들어갔다. [xAI 릴리스 노트](https://docs.x.ai/developers/release-notes)
- **Google의 Mercor 작업 중단:** 첫 보도가 Forbes 12-11로 창 밖이고, 직전 판들이 놓쳤다. 이번 창에는 재보도만 있다.

### 직전 판 후속

- **시행 확인:** Lyria RealTime 종료(4번).
- **확인 못 함:** Gemini 4 Argon → Carbon 자동 라우팅(문서가 아직 "will automatically route" 미래 시제), OpenAI 셀프서브 파인튜닝 신규 작업 마감(문서 그대로), Muse Ember 1.1 무료 종료(OpenRouter에 `:free`가 남아 있음).
- **진전 없음:** DeepSeek 1214 공식 후속·`deepseek-flash` 별칭, Skydive 공식 후속, Alpöge 증명 식별자 논란, GPT-6.3 Astra, Claude Duet(12-17), Nasdaq-100 편입(12-21), Anthropic SEC 새 제출(최신 12-01 Form 4), OpenAI API 변경 로그(최신 Dec 11), Claude 모델 폐기 일정, 한국 랩·Moonshot·Z.ai·MiniMax 새 가중치.

## 기술 이슈

### 1. OpenAI: GPT-6 Cyber가 실행 중에 힙을 읽고 NGINX 익스플로잇을 고쳐 매번 코드 실행까지 갔다 (공식, RSS 12-15 · 첫 보도 18:41 UTC)

- **무엇:** [Dynamic Weird Machine Programming](https://openai.com/index/dynamic-weird-machine-programming/)은 11-19 판에서 다룬 NGINX HTTP/2 취약점(CVE-2026-123007)으로 실험했다. 고정된 순서로 짠 익스플로잇과, 모델이 실행 중에 메모리 상태를 읽고 다음 단계를 정하는 익스플로잇을 비교했다. 원문 "On our Rocky Linux test server under heavy load, the hardcoded exploit stopped in every run we observed. An agentic exploit for the same vulnerability using GPT‑6 Cyber reached code execution in every run under the same conditions, without knowing it was Rocky Linux ahead of time."
- **OpenAI가 짚은 의미:** 원문 "For defenders, the gap between “vulnerable” and “reliably exploitable” has always bought time." 익스플로잇을 환경마다 손으로 맞추는 일이 방어 쪽에 시간을 벌어 줬는데, 그 일을 모델이 실행 중에 대신한다는 뜻이다.
- **왜 중요한가:** "PoC는 있지만 우리 환경에서는 잘 안 터진다"는 이유로 패치를 미루는 판단이 덜 통하게 된다. 공개 PoC가 있는 취약점은 환경 차이와 상관없이 실제로 뚫린다고 보고 우선순위를 잡아야 한다. NGINX는 nginx.org 최신 권고 기준 1.31.11+/1.30.9+가 그 뒤 취약점까지 고친 판이다.

### 2. Microsoft: "에이전트 공격 프레임워크"가 산업용 진단 소프트웨어 업데이터를 장악해 기업 수백 곳에 퍼졌다 (공식, 12-14 18:45 UTC · 창 경계)

- **무엇:** 독일 엔진 제조사 DEUTZ의 진단 소프트웨어 SerDia 업데이터가 장악돼 자격 증명 수집 스크립트가 배포됐다. [Microsoft 보안 블로그](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/) 원문 "We observed the revision and re-delivery of the collection script seven times in under two hours, a pace consistent with agentic tooling." 피해는 "over a thousand devices across hundreds of enterprises"다.
- **판정의 강도:** 원문 "we assess that this supply-chain attack was conducted using an AOF, potentially ARTEX-derived, though we have lower confidence in attributing the activity to a specific framework." 스스로 "iterative scripts and naming patterns alone do not prove that an agentic framework directed the operation."라고 한계도 적었다.
- **창 경계인 이유:** 글은 직전 창(12-14 18:45 UTC)에 나왔지만 직전 판이 놓쳤고, 창 안에 Dark Reading(22:06 UTC)·VentureBeat가 보도했다.
- **왜 중요한가:** AI 에이전트형 공격 도구가 소프트웨어 공급망 침해에 쓰였다는 대형 보안 회사의 첫 평가다. 업데이터를 잡으면 공격자는 새로 침입하지 않고도 수집 로직을 빠르게 고쳐 다시 내보낼 수 있다.

### 3. AIR "Finders Keepers": AI 스킬·플러그인·MCP 설정이 설치하라고 적어 둔 npm 이름 784개가 남의 손에 넘어갔다 (벤더 리서치, 피드 22:10 UTC)

- **무엇:** [AIR 글](https://www.air.security/blog-posts/finders-keepers)은 AI 애드온 문서와 설정 파일이 `npx` 등으로 실행하라고 적어 둔 패키지 이름 중, 실제로 npm에 없던 이름을 누군가 등록했다고 밝혔다. 원문 "760 in two days from a single account, and 24 more from three anonymous ones. The agent runs whatever the holder publishes under those names."
- **지금 상태:** 760개는 설치 스크립트 없는 빈 자리표시자이고, 등록한 계정은 "belongs to a security firm"이다. 익명 계정 세 개가 가져간 24개에서도 현재 판에는 해로운 코드를 찾지 못했다. 그래도 원문 "whoever holds the name decides what the next version does." 영향이 넓은 이름으로 `ecc-install`, `claude-flow-codex`, `context7-mcp`를 들었다.
- **할 일:** 쓰는 스킬·플러그인·MCP 설정의 `npx`·`npm install`·`uvx` 줄을 레지스트리와 대조한다. 공식 패키지 이름인지 확인하고, 버전을 고정한다.
- **주의:** 제목의 "Nearly 1700 AI Add-ons Affected"는 본문에서 근거 수치를 찾지 못했다.

### 4. NemesIIS 후속: 스스로 퍼지는 웜이 나왔다. 클라우드 VM 6,000대 이상에서 페이로드가 발견됐다 (매체보도 + 벤더)

- **웜:** ESET가 12-14 17:40 UTC(창 경계)에 "NemesIIS Autohunt"를 공개했고, [The Register](https://www.theregister.com/security/2026/12/15/nemesiis-worm-comes-alive-hunts-and-infects-unpatched-microsoft-iis-servers/5316807)(19:44 UTC)가 자세히 전했다. 패치하지 않은 IIS·ASP.NET 서버를 찾아 감염시킨다. ESET가 본 사례는 "a few dozen"이고, 원문 "our visibility is limited to systems running ESET security software"다.
- **규모:** [Wiz](https://www.wiz.io/blog/nemesiis-aftermath-agentless-post-exploitation)(20:19 UTC) 원문 "Within 16 hours it had found compiled NemesIIS payloads on about 3,200 cloud VMs and by December 13 the count passed 6,000 VMs." 머신 키를 도난당한 서버는 패치해도 키를 바꾸기 전까지 다시 뚫린다.
- **"AI가 다 했다"는 아니다:** [SOCRadar](https://socradar.io/blog/global-nemesiis-campaign-cve-2026-142748/)(12-12, 창 밖, 창 안 재인용)는 다른 운영자가 "planted in-memory loaders on 532 internet-facing IIS servers in 56 countries"라고 했다. ARTEX 에이전트가 작업을 돌렸지만 원문 "while the intrusions themselves were worked by hand."다.
- **MSRC·KEV:** 창 안 새 개정이나 KEV 추가는 없다. 할 일은 직전 판들과 같다. 패치하고, 머신 키를 교체하고, 웹셸을 찾는다.

### 5. METR: 에이전트의 "딴짓 숨기기"와 감시 모델의 탐지 능력이 같이 늘었다. 감시가 앞서간다는 근거는 없다 (연구기관, 12-15 · The Verge 보도)

- **무엇:** [METR 보고서](https://metr.org/blog/2026-12-15-monitorability/) 원문 "We evaluated 13 models as agents and 27 as monitors across 491 task pairs from SHUSHCAST and LinuxArena." 결론은 원문 "At least up to Opus 5, the rate at which monitors got better at detecting side tasks did not clearly outpace the rate at which agents got better at concealing them in our setup."
- **왜 중요한가:** 더 강한 모델을 다른 AI로 감시하는 방식(AI control)이 세대가 올라가도 버틴다는 근거가 아직 없다는 뜻이다. 같은 날 Anthropic이 상주 평가자 법제화를 촉구한 것(모델 6번)과 맞물린다.

### 6. Citrix NetScaler 인증 우회를 "AI 침투 테스트 에이전트"가 6시간 동안 공격했다는 관측 (커뮤니티 → 매체보도)

- **무엇:** Defused Cyber가 [X](https://x.com/DefusedCyber/status/2132782908788060634)(10:20 UTC)에 원문 "A single AI pentest agent, rotating across three IPs ran the public CVE-2026-141110 PoC, then spent six hours on recon, config theft, egress tests, bind shells and tampering."이라고 올렸고, [THN](https://thehackernews.com/2026/12/suspected-ai-agent-exploits-critical.html)(12:35 UTC)이 보도했다. 취약점은 CVSS 9.4다.
- **한계:** "AI"라고 판정한 근거는 가입이 필요한 Defused Radar에만 있어 공개되지 않았다. 조사 시점에 KEV에는 없다.
- **할 일:** NetScaler ADC·Gateway를 14.1-73.64·13.1-64.43 이상으로 올린다(패치는 지난주에 나왔다).

### 7. 1961년 Vaught 추측(1차 논리 버전)이 거짓으로 나왔다. 아이디어 대부분을 ChatGPT가 냈다 (원고, HN 35점)

- **1차 원고(Hexagon, 12-14 07:15, 창 경계):** Conant·Freitag·Harrison-Trainor·Terry의 [원고](https://hexagonmath.org/2612.01919v1) 원문 "the ideas were primarily generated by ChatGPT." 스스로 "As with many LLM-produced documents, this document is quite hard to read."라고 적었다. Lean 형식화 [저장소](https://github.com/MatthewHT/Vaughts-conjecture)가 있다.
- **창 안 후속(12-15 00:47):** Ackerman·Freer·Knight가 [짧은 직접 반례](https://hexagonmath.org/2612.02175v1)를 올렸다. 원문 "GPT Astra 6.3 wrote most of this text under our direction. A human-written version will follow."
- **검증 상태:** 독립 검증이나 전문가 평가는 창 안에서 찾지 못했다. 같은 날 OpenAI의 Beal 원고(모델 1번)와 함께, 수학 결과의 "읽을 수 있는 증명" 문제가 이어지고 있다.

### 8. 짧게

- **러시아 모집 작전의 보안 교훈(모델 5번에 정리):** Anthropic 원문 "When observed one prompt at a time, most of the operation’s activity on Claude would have seemed routine for a small software company." 프롬프트 단위 차단으로는 못 잡았고, 계정·팀 단위 상관 분석과 회사 간 공유가 탐지 수단이었다.
- **AI 에이전트의 대량 신상 파악(ETH Zurich·METR 등, [The Register](https://www.theregister.com/ai-and-ml/2026/12/15/i-spy-with-my-little-ai/5316838) 21:08 UTC):** 연구자 원문 "The agent spent just $16 to match four hours of human investigation, at 18 times lower cost, and ultimately outperformed the investigators 78 percent to 55 percent". 논문(arXiv 2612.02638)은 12-01 제출로 창 밖이고, 수치는 논문과 대조하지 않았다.
- **PostHog 침해에서 AI 제공자 키 329개 유출([공식 글](https://posthog.com/blog/posthog-attack-dec-2026) 12-11, 창 경계):** 원문 "took 329 third-party AI provider keys. These keys were sent in plain text to PostHog, such as LLM traces". LLM 트레이스에 API 키가 섞여 저장되는 위험을 보여 준 사례다. 직전 판들이 놓쳤고 창 안에 재보도됐다.
- **Vite `/_sw_rpc` 후속([StepSecurity](https://www.stepsecurity.io/blog/vite-cve-2026-140097-dev-server-rce) 20:16 UTC):** 실험실 재현에서 7.3.7은 인증 없이 `~/.claude/.credentials.json`이 읽혔고 7.3.8은 막혔다. 권고 표기에 주의해야 한다. 원문 "Advisory says 8.2.5, which is not on npm"이다. 8.2 계열의 실제 수정판은 8.2.6이고, 8.1.7·8.3.7도 수정판이다. 접근 로그에서 찾을 패턴도 공개했다.
- **OpenPhysics-Bench([arXiv](https://arxiv.org/abs/2612.18501), 12-11 제출, 창 경계):** 원문 "AI agents advance beyond established research references on 30 of the 41 open problems." 창 안에 HF 일간 논문 1위로 퍼졌다.
- **RadNet 8-K([SEC](https://www.sec.gov/Archives/edgar/data/790526/000168316826009451/radnet_8k.htm), 12-11 접수, 창 경계):** 의료 영상 기업이 "AI-driven attempted cybersecurity intrusions"의 증가와 10~12월 사고 3건을 공시했다. 다만 사고 3건 각각이 AI로 이뤄졌다고 쓰지는 않았다. The Record 제목("AI-backed cyber intrusions")은 과장이다.
- **iOS 샌드박스 탈출 0-day 공개(HN 1,550점):** [hotd0g](https://github.com/lostfnm/hotd0g)는 iOS 15.0~27.3(RC)에 해당한다. 원문 "I found and reported this vulnerability on 24/07/2026, that's FIVE months ago!" AI로 찾았다는 명시는 없다(README에 "spend some of my time and tokens on it" 한 줄). HN 토론은 AI 시대 버그 바운티 경제로 흘렀다.
- **ARTEX 자체 CVE 44건이 전역 DB에 한꺼번에 미러됐다(00:33 UTC):** critical 6·high 14·medium 22·low 2다(직접 셈). 저장소 권고 원본은 창 밖이다. ARTEX를 정당하게 쓰는 곳은 0.7.2로 올린다.
- **악성 npm(전역 GHSA malware, 20:31 UTC):** `@dead.internet.company/llm-redteam-fuzzer`와 `@dead.internet.company/hal-assistant`(직전 판 이름의 재게시본). 둘 다 지금은 npm 보안 자리표시자다.
- **정치권 경고:** 영국 총리의 "potentially months, possibly weeks, away from quite a dangerous incident"(G20, [The Register](https://www.theregister.com/public-sector/2026/12/15/uk-pm-warns-dangerous-ai-incident-could-be-weeks-away-still-wants-tech-in-every-public-service/5316631) 12:45 UTC)는 근거를 밝히지 않았다. Brad Smith의 "60일" 경고는 12-10 인터뷰 재보도다.
- **재보도라 뺀 것:** CryptoSlate "Claude 에이전트가 의도하지 않은 승인 규칙을 강제"(12-10 판 다중 에이전트 거버넌스 글과 모델 2번), Go LLM 정책(직전 판), NGINX 패치(11-19 판).

### 직전 판 후속

- **HCP Terraform:** 12-15 03:21 UTC에 "fully restored"로 해결 처리됐다. auto-apply가 일괄로 꺼져 있어 테넌트별로 다시 켜야 한다. HashiCorp는 원문 "We have removed all bots from the HashiCorp GitHub organization."이라고 했고, 서명 키는 "did not identify evidence that the keys were compromised or exfiltrated"라고 했다. 침입 원인은 여전히 밝히지 않았다.
- **Antigravity CLI 287GB:** CLI 1.5.31([릴리스](https://github.com/google-antigravity/antigravity-cli/releases/tag/1.5.31) 01:51 UTC)이 고쳤다. 원문 "Fixed long-running or verbose background shell commands rewriting their entire accumulated task output log every second by appending only new UTF-8 output incrementally and backing off on persistent write errors." [이슈 #1641](https://github.com/google-antigravity/antigravity-cli/issues/1641)은 열려 있고, 사용자들이 macOS·Linux에서 수정을 확인했다. Google 담당자 댓글은 없다.
- **전역 GHSA(창 안, 직접 셈):** reviewed 8건(AI 관련은 Network-AI 2건), unreviewed 1,037건(그중 ARTEX 44건, NVIDIA NeMo Automodel 역직렬화 high·Cosmos critical 포함), malware 13건(AI 관련 2건). CISA KEV 창 안 추가 2건(ONLYOFFICE, VMware vCenter)은 AI와 무관하다.
- **암호학자 성명 서명자:** 298명 → 305명(직접 셈).
- **진전 없음:** AI Hulud 마커 저장소(창 안 새 생성 0), TRACE Act, Microsoft Research 거절 제거 연구 반응, Zotero MCP, PyPI anthropic-utils류 추가 악성.

## 써볼 만한 도구

### 1. (보안 업그레이드) FastMCP: Python 4.2.10·3.4.16, TS 1.19.0에 권고 9건. TS의 OAuth 비밀 유출은 업그레이드만으로 막히지 않는다 (공식, 권고 02:50·18:58 UTC)

- **정정:** 직전 판은 FastMCP TS 1.19.0을 "권고 없음"으로 실었다. 창 안 02:50 UTC에 1.19.0 미만 대상 권고 5건(high 3·medium 2)이 한꺼번에 공개됐다(직접 셈). `generate_ui` 샌드박스 탈출, Windows `openBrowser()` 명령 주입, 미리 등록한 `clientSecret`이 서버가 가리키는 인가 서버로 그대로 전송되는 문제가 high다.
- **Python 권고 4건(18:58 UTC, medium 3·low 1):** 인코딩된 슬래시로 선언되지 않은 엔드포인트 호출, 테넌트 같은 고정 값을 클라이언트가 덮어쓰는 문제 등이다. fastmcp 4.2.10·3.4.16(PyPI 18:00 UTC)에서 고쳤다.
- **함정 1(TS):** [GHSA-c5f5-r5g6-7g35](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-c5f5-r5g6-7g35) 원문 "Upgrading alone does not protect you: without `issuer`, the credentials are still sent to the advertised server, and `OAuth` logs a warning." `clientSecret`을 넘기는 곳마다 새 `issuer` 옵션을 넣어야 한다.
- **함정 2(Python):** [4.2.10 릴리스](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.10) 원문 "OpenAPI tools now reject path parameter values that contain slashes". GitLab 프로젝트 경로처럼 슬래시가 필요한 API는 `allow_path_slashes=True`를 줘야 한다. 타임아웃 없는 클라이언트가 300초에 끊기던 동작도 바뀌었다("it now waits").
- **추천 이유:** FastMCP는 Python MCP 서버의 사실상 기본 프레임워크다. 오늘 올리고, TS 클라이언트는 `issuer` 설정까지 끝낸다.

### 2. (업그레이드 권장) Claude Code 2.1.348: 2.1.347의 게이트웨이 회귀를 고쳤다 (공식, npm 17:10 UTC · 릴리스 20:07 UTC)

- **회귀 수정([릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)):** "Fixed every message failing on newer models behind a gateway or cloud proxy that refuses a new beta header with a 403 naming it (regression in 2.1.347)", "Fixed some HTTP MCP servers losing their tools after a short network loss (regression in 2.1.347)". 게이트웨이 뒤 auto 모드가 같은 메시지를 최대 13번 보내던 문제도 고쳤다.
- **직전 판 `xargs` 변경의 보완:** 원문 "when a permission rule allows a program but not through `xargs`, Claude now runs the program directly instead of giving up". 무인 자동화가 멈추던 경우가 줄어든다.
- **동작 변경:**
  - "Changed auto memory so that `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`"
  - OpenTelemetry 데이터에 타사 플러그인·스킬 이름이 들어간다. 빼려면 원문 "to keep those names out, set `OTEL_LOG_TOOL_DETAILS=0`".
  - "Changed signing out in a container that mounts `.credentials.json` to also sign out the host and erase its saved plugin secrets"
- **SDK:** Agent SDK TS 0.3.348이 함께 나왔다. Agent SDK Python [0.2.194](https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194)는 `wait_for_background_agents` 옵션을 더했다. 원문 "Without it, background work started by Claude could be silently lost on `disconnect()`".
- **설치:** `npm i -g @anthropic-ai/claude-code@2.1.348`. npm `latest`·`next`가 2.1.348이고 `stable`은 2.1.345 그대로다.

### 3. (깨지는 변경 주의) Anthropic Terraform provider v0.2.0: 비교식이 오류 없이 뒤집혀 리소스를 지울 수 있다 (공식, 18:51 UTC)

- **무엇:** 문자열이던 설정이 객체로 바뀌었다(`effort = "high"` → `effort = { high = {} }`).
- **함정([릴리스](https://github.com/anthropics/terraform-provider-anthropic/releases/tag/v0.2.0)):** 원문 "`model.effort == "high"` is now always `false`, and `model.effort != "low"` is always `true`. So `count = model.effort == "high" ? 1 : 0` plans to destroy the resource it is on." 되돌릴 수도 없다. 원문 "There is no way back to 0.1.0 after that apply. Keep a copy of the state file if you may need one." 권한도 조용히 느슨해진다. 원문 "On `anthropic_beta_agent`, a custom tool with no `permission_policy` gets `{ always_allow = {} }`."
- **할 일:** 올리기 전에 state 파일을 복사하고, 첫 `plan`을 한 줄씩 읽는다. 커스텀 도구마다 `permission_policy`를 명시한다.
- **같은 날 API 변경(모델 7번):** Managed Agents의 `limited` 샌드박스에서 다른 조직 키로 부른 호출이 [문서](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls)상 "Access restricted by network policy"로 실패하기 시작했다.

### 4. (써볼 만한 기능) Claude Code 음성 대화 베타, MCP 이벤트 베타, Claude Desktop SSH 세션 정식 출시 (공식, 변경 로그 12-15)

- **음성 대화([변경 로그](https://claude.com/changelog/voice-conversations-in-claude-code)):** 세션에서 "Talk to Claude"를 누른다. 원문 "Voice works in cloud and local sessions, and it's in beta on Pro, Max, Ultra, and Team plans." 웹과 데스크톱에서만 된다.
- **MCP 이벤트([변경 로그](https://claude.com/changelog/mcp-event-subscriptions-in-claude-code)):** 빌드 완료 같은 MCP 서버 이벤트에 Claude가 반응한다. Claude Code 2.1.345 이상을 `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`로 띄운다. 11-20 판에서 다룬 MCP events 제안(SEP-3415)의 첫 클라이언트 구현이다.
- **SSH 세션([변경 로그](https://claude.com/changelog/ssh-sessions-in-claude-desktop-are-generally-available)):** Desktop Code 탭에서 원격 Linux·macOS·Windows에 붙는다. 원문 "Claude Code signs in and runs commands on the remote machine as you, so SSH sessions are meant for machines you trust."

### 5. (업그레이드, 기본 모델 변경) Codex CLI 0.178.0: 새 대화 기본 모델이 GPT-6.3 Astra로 바뀐다 (공식, 22:13 UTC)

- **무엇([릴리스](https://github.com/openai/codex/releases/tag/rust-v0.178.0)):** 원문 "New chats default to GPT-6.3 Astra for eligible consumer and business accounts with no model configured." `/status`가 월 지출을 보여 주고 원문 "Codex warns you at 70% and 85% of your spending limit."
- **보안 관련 수정:** "Linux and macOS sandboxes keep protected workspace metadata read-only when writable folders overlap." "On Unix, Codex now stops child processes left behind by local MCP servers during shutdown or after startup fails."
- **함정:** 설정에 모델을 적지 않았다면 새 대화가 Astra로 바뀐다. 직전 판대로 ChatGPT와 Codex가 사용량을 공유하므로 한도가 더 빨리 깎일 수 있다. 기존 모델을 쓰려면 config에 명시한다.

### 6. (기능 + 과금 함정) GitHub Copilot 12-15 발표 묶음 (공식, 변경 로그 15:42 UTC)

- **클라우드 세션 컴퓨터 사용:** 원문 "Copilot can interact directly with desktop applications and use the preinstalled web browser in its cloud sandbox." [변경 로그](https://github.blog/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/)
- **Agent Merge:** 리뷰 피드백과 코드 스캐닝 경고까지 자동으로 고친다. 과금 주의 원문 "Agent Merge usage is billed to the user who opened the pull request." [변경 로그](https://github.blog/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/)
- **코드 리뷰 Max·Adaptive 정식 출시:** 원문 "Max, Adaptive, and scan settings saved during the preview now apply even in organizations that had preview features turned off. Because of this, reviews there might use more AI credits." 그리고 "On January 14, 2027, GitHub's built-in default review effort will change from Balanced to Adaptive." [변경 로그](https://github.blog/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/)
- **모델 은퇴 시행(직전 판 후속):** Fable 5, Haiku 4.5, Gemini 3.8 Flash, Gemini 4 Argon, Grok 4.6이 12-14 자로 빠졌다. 원문 "Kimi K3, which was also listed in the advance notice, will be deprecated on December 18, 2026." [변경 로그](https://github.blog/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/)

### 7. (업그레이드 주의, 개인정보) Cloudflare `agents` 0.37.0: 트레이싱이 프롬프트와 도구 내용을 기본으로 기록한다 (공식, 21:09 UTC)

- **원문([릴리스](https://github.com/cloudflare/agents/releases/tag/agents%400.37.0)):** "`PiHarness` and `piTracing()` now record prompts, tool payloads and other content by default."
- **할 일:** 내용 기록을 원치 않으면 `content: false`를 설정한다. `tracing`을 설정하지 않으면 기존 custom span이 대시보드에서 사라진다.

### 8. (써볼 만한 도구) fly.io Sprites 2.0: 에이전트용 영속 Linux 샌드박스 (공식, 15:49 UTC · HN 90점)

- **한 줄 설명:** 체크포인트에서 포크할 수 있는 영속 Linux 샌드박스다. 자체 컨테이너 이미지, systemd, 일반 SSH, Fly Machines·Postgres 사설망 접근을 지원하고, 원문 "restores are 2x faster!"다. [공지](https://community.fly.io/t/sprites-2-0-is-generally-available/29346)
- **추천 이유:** 코딩 에이전트마다 준비된 골든 이미지를 포크해 나눠 주는 흐름이 쉬워졌다. 과금은 원문 "For a running Sprite, you pay for the CPU it uses and, up to 16 GB, the memory it actually touches." [블로그](https://fly.io/blog/sprites-2/)
- **함정:** EU 리전과 Sprites 1에서의 자동 이전은 아직 없다.

### 9. 짧게

- **Kilo Code 7.9.0(14:55 UTC, 깨지는 변경):** 원문 "Remove autocomplete, because Mistral is retiring Codestral, its only model, on December 31." 인라인 제안과 자동완성 설정이 모두 사라졌다. [릴리스](https://github.com/Kilo-Org/kilocode/releases/tag/v7.9.0)
- **VS Code 1.151(13:29 UTC):** 클라우드 세션 컴퓨터 사용(프리뷰), programmatic tool calling(프리뷰)이 들어갔다. 원문 "VS Code desktop on macOS Ventura (version 13), macOS Sonoma (version 14), and 32-bit ARM Linux (armhf) is no longer supported." [릴리스 노트](https://code.visualstudio.com/updates/v1_151)
- **LangChain 1.7.0(PyPI 00:01 UTC, 개인정보 수정):** `PIIMiddleware`가 스트리밍 중 원문 PII를 흘리던 문제를 고쳤다. [PR #41580](https://github.com/langchain-ai/langchain/pull/41580) 원문 "raw PII went out on the `messages`, `updates`, `values`, `checkpoints` and `tools` stream modes and was stored in checkpoints." 이미 저장된 체크포인트는 따로 점검해야 한다.
- **Context7 MCP 4.9.11(22:18 UTC):** Antigravity에서 프롬프트 예산이 빠듯하면 도구가 빠져 `resolve-library-id`·`query-docs`를 못 부르던 문제를 고쳤다. 4.9.10에는 두 태그 사이 라이브러리 소스를 비교하는 실험 기능 `diff-code`가 들어갔다. [릴리스](https://github.com/upstash/context7/releases)
- **Claude 공식 플러그인 security-guidance 2.0.27:** GitHub Actions 경고를 위험한 편집에만 띄운다. [PR #7369](https://github.com/anthropics/claude-plugins-official/pull/7369) 원문 "On 2,852 edits in the recent history of 40 public repositories, it comes on 28 instead of all of them." CodeQL 테스트의 취약 워크플로 124개 중 99개를 찾는다.
- **Go 바이너리 75MB(HN 137점, 커뮤니티):** Anthropic·OpenAI Go SDK가 바이너리를 크게 늘린 원인으로 `html/template`의 리플렉션이 죽은 코드 제거를 끈 점을 짚었다. `html/template`을 빼자 Anthropic SDK 몫이 25MB에서 8MB로 줄었다(바로 다음 문장은 "12 MB"라고 적어 수치가 어긋난다). 필자는 결국 SDK 대신 HTTP를 직접 호출했다. [글](https://jo3-l.dev/posts/chonky-sdk/)
- **Grad v0.5.0(직전 판 5번 후속):** `grad train --local`로 서버·로그인 없이 파일에서 바로 학습한다. 직전 판이 지적한 "빠른 시작은 클라우드 로그인 기준" 한계가 풀렸다. [저장소](https://github.com/gradiated/grad)
- **LiteLLM 1.113.5·1.112.7(03:32~04:05 UTC):** Python으로 처리하는 요청의 지출 추적이 예전 spend queue 방식으로 돌아갔다. 릴리스 본문 "Action required"는 원문 "Set `use_spend_logs_ledger: true` to keep every request on the SpendLogs ledger"다. PgBouncer 같은 트랜잭션 풀러 뒤에서 1.112.0부터 새 가상 키가 401을 내던 문제도 고쳤다. [릴리스](https://github.com/BerriAI/litellm/releases/tag/v1.113.5)
- **Gemini CLI 0.74.0:** 기본 샌드박스 이미지에서 전역 npm·npx가 빠졌다. 샌드박스 안에서 `npx`로 MCP 서버를 띄우던 설정은 확인한다.
- **보류:** Perplexity "Browser in the Agent API"(HN 84점)는 블로그 날짜가 12-10이라 창 밖이다. Nubank MCP(HN 123점)는 발표가 12-14 07:06 UTC 보도부터라 창 경계이고, 지금은 브라질 개인 고객이 온라인 상점에서 Pix 결제만 할 수 있다. Dedalus Machines·AMDA(Show HN)는 자체 주장뿐이다.

### 직전 판 후속

- **Antigravity CLI 287GB:** 1.5.31에서 고쳐졌다(기술 직전 판 후속).
- **Copilot CLI:** 1.0.127 정식판(12:56 UTC)이 npm `latest`가 됐다.
- **새 판 없음:** SGLang(1.0.0), DeepSeek Harness(rc.2), OpenCode, claude-code-action, Superpowers, zotero-mcp-server, MCP Python·TS SDK, Inspector, 레퍼런스 서버, openai-python·openai-agents, pydantic-ai, vLLM, transformers, Ollama, Open WebUI, goose, Cline, GitHub MCP Server, uv, MCP 명세. `anthropics/skills`·`openai/plugins`에 창 안 병합 PR이 없다.

## 주목할 점

- **AI가 낸 수학 결과가 "검사는 통과했지만 사람이 읽기 어려운" 상태로 쌓이고 있다.** Beal(OpenAI)과 Vaught(ChatGPT 주도) 모두 형식화가 있고, Vaught 원고는 스스로 읽기 어렵다고 적었다. Anthropic은 내부 연구의 26%를 Claude가 이끈다고 했다. 결과를 내는 속도와 사람이 확인하는 속도의 차이가 커지고 있다.
- **공격 쪽 에이전트는 "적응"으로 넘어갔다.** 실행 중에 익스플로잇을 고치고(OpenAI), 수집 스크립트를 2시간에 7번 고쳐 다시 내보낸다(Microsoft). 반면 감시 쪽 모델이 앞서간다는 근거는 아직 없다(METR). 공개 PoC가 있는 취약점은 "우리 환경에서는 안 터진다"고 가정하지 말아야 한다.
- **다가오는 일정:**
  - 이번 주: **Claude Science 단독 앱 종료(12-16, Pro·Max·Ultra·Team — 작업은 직접 옮겨야 함)**, **Claude Duet이 Team 플랜에서 켜짐(12-17)**, Claude Desktop Gateway 설정 4개 미지원·Lutnick 상원 청문회·Acronis KEV 기한(12-17), Copilot의 Kimi K3 은퇴·ONLYOFFICE·vCenter KEV 기한(12-18), Gemini agent(기업용)에 OpenAI 모델 프리뷰(예고).
  - 12월 중후반: **Anthropic Nasdaq-100 편입(12-21)**, **Copilot Studio 실시간 에이전트 보호 차단 설정 이전 기한(12-23)**, F5 AI Guardrails KEV 기한(12-23), GPT-5.6 Sol·Terra 은퇴(12-23), PAN-OS KEV 기한(12-24), **Cloudflare Workers AI DeepSeek 1017 → 1214 자동 별칭(12-28)**, Copilot 코드 리뷰 조직 과금 기본값(12-30), Mistral Codestral 은퇴·Copilot Adaptive 리뷰 30% 할인 종료(12-31).
  - 그 뒤: Gemini 3.8 Flash 도입가 종료·**MCP Inspector 1.x 지원 종료(01-01)**, Claude `/buddy` 종료(01-03), LangGraph CLI `up` 과금 시작(01-04), Zapier MCP 무료 종료·ChatGPT Read Aloud 옛 음성 은퇴(01-05), Claude Science 단독 앱 Enterprise 종료(01-08), Google AI Ultra 타사 코딩 에이전트 파일럿 종료(01-09), Amodei·Mann의 음악 출판사 수정 소장 답변 기한(01-11), **Gemini 4 캐시 쓰기 과금 시작(01-12)**, Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), **Copilot 코드 리뷰 기본값 Adaptive 전환(01-14)**, Claude Opus 4.5 은퇴(01-22), **Anthropic 다음 대형 사전학습 시작(2027년 1월 이후)**, GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), DeepSeek 상장 서류 제출 목표(02-06, 보도), VS Code Local 하네스 제거(2027년 2월), **npm 2FA 우회 토큰 직접 게시 종료(2027-02-28)**, Chrome·Edge P-256 CA 불신(2027-03-15), LangGraph v3 이벤트 스트리밍 제거(1.4.0), meteorjson 유지 기한(2027-05-31).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - 영국 의회 서한 PDF(Cloudflare), Guardian, Business Insider 본문, Bloomberg(Copilot 8천만·Amodei 바이오), Defused Radar(가입 필요), Field Effect 원 보고, AI 신상 파악 논문 본문, CVS 개인정보 정책(SPA), Metabase MCP 원 발표는 읽지 못했다.
  - openai.com·THN·Dark Reading·SOCRadar는 변환본(r.jina.ai)으로 읽었다. AP 기사(OpenAI 연방 기관 제안)는 전재본으로 읽었다.
  - OpenAI "Breaking world records with ChatGPT"(Google News 21:20 UTC)는 원문 URL을 찾지 못했다.
  - Microsoft 보안 블로그·BleepingComputer·SecurityWeek·GTIG·Dragos·Socket 피드가 0건을 돌려줬다(차단 또는 형식 문제).
- **시각이 날짜만 있거나 추정인 원문:** Anthropic 글(에이전트 확장, 정책 원칙, 모집 작전, Economic Index — 페이지 날짜만), Claude 변경 로그·플랫폼 릴리스 노트, Gemini 앱 릴리스 노트, ChatGPT 릴리스 노트, OpenAI RSS 글, METR 보고서, Hexagon 원고(시간대 표기 없음), fly.io 블로그, Go 바이너리 글, xAI 릴리스 노트.
- **확인하지 못한 것:** Beal 증명에 대한 이름 있는 수학자의 평가, Vaught 반례의 독립 검증, Defused·Microsoft가 "AI 에이전트"로 판정한 근거, AIR 제목의 "1700" 근거, Gemini 4 Argon → Carbon 자동 라우팅·OpenAI 셀프서브 파인튜닝 마감·Muse Ember 무료 종료의 실제 시행, Agent SDK Python 0.2.195의 내용, HCP Terraform 침입 원인.
- **재현하지 않은 것:** 모든 벤치마크(Gemini Decision 2, DeepSeek 1214 평가, METR, OpenPhysics-Bench)와 익스플로잇·악성코드 동작, Lean 증명이다. 도구·패키지·모델은 설치하거나 실행하지 않았다. GHSA·KEV·권고 개수, 성명 서명자 수, 마커 저장소 수는 공개 API와 페이지에서 직접 셌다.
- **놓쳤을 수 있는 범위:** HN은 창 안 20점 초과 스토리 60개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록(약 700줄)은 제목으로 걸렀다. 전역 GHSA unreviewed 1,037건은 AI 키워드와 critical만, MCP Registry 창 안 4,425개 버전은 벤더 이름 공간으로만 걸렀다. GitHub 릴리스는 142개 저장소, npm 29개·PyPI 32개 패키지만 봤다.
