---
title: "2026-12-18 AI 브리핑"
date: 2026-12-18T08:00:00+09:00
tags: [ai-briefing, mistral, google, anthropic, security]
description: "Mistral이 NVIDIA와 만든 오픈 웨이트 Mistral 5 Nano·Flash를 내고 Google이 승인 기관 전용 사이버 모델 Gemini Titanium을 공개했으며, 4개 주가 미·중 AI 랩을 '극도로 위험한 활동'으로 고소하는 사이 AI가 쓴 타원곡선 공격 원고와 'AI 공격'을 명시한 공시·비상사태가 보안 쪽 화두가 됐다."
---

> 조사 범위: 2026-12-16 08:00 ~ 2026-12-18 08:00 KST(2026-12-15 23:00 ~ 12-17 23:00 UTC, 미국 화요일 15:00 PST ~ 목요일 15:00 PST). 12-17 판 실행이 빠져서 직전 브리핑(12-16 판)의 조사 창 종료 시각부터 48시간을 한 번에 다룬다. 조사는 창 종료 직후(12-17 23시대 UTC)에 했다. 시각은 기사 `datePublished`·`dateModified`, RSS `pubDate`, GitHub 커밋·PR·릴리스·권고 시각, npm·PyPI·crates.io 업로드 시각, HF 커밋, OpenRouter `created`, 상태 페이지 API, HN Algolia `created_at`으로 확인했다. HN 점수는 조회 시점 값이다.

미국 수요일·목요일 이틀 창이다. 모델 쪽에서는 Mistral의 새 오픈 웨이트와 Google의 사이버 전용 모델이 가장 컸고, 법정에서는 주 정부가 프런티어 모델 개발 자체를 멈추라고 요구했다. 보안 쪽에서는 "AI가 공격에 쓰였다"는 말이 매체 기사에서 상장사 공시와 주 비상사태 선포로 옮겨 갔다. 도구 쪽은 claude-code-action 권고와 Claude Code·OpenCode의 동작 변경처럼 "올리기 전에 읽어야 하는" 업데이트가 많았다.

## 오늘의 핵심 요약

- **Mistral이 NVIDIA와 함께 만든 오픈 웨이트 MoE 두 개(Nano 95B·Flash 422B)를 프리뷰로 냈고, Google은 사이버 방어 전용 모델 Gemini Titanium을 승인된 기관에만 열었다.** Mistral은 중국 Flash급과 같은 가격대를 내세웠지만 수익 규모에 따라 제한되는 라이선스다. Titanium은 48시간 시험에서 제로데이 100개 이상을 찾았다고 Google이 밝혔다(독립 검증 없음).
- **뉴멕시코 등 4개 주가 OpenAI·Anthropic·Google·Meta와 중국 랩들을 "극도로 위험한 활동"으로 고소해 가장 위험한 모델의 개발을 멈추라고 요구했다.** 전직 Anthropic·OpenAI 연구자의 선서 진술도 함께 나왔다. Anthropic은 Claude가 만든 생물학 추측 수백 개를 공개하고 검증 연구에 최대 1억 달러를 걸었다.
- **AI가 대부분 쓴 타원곡선 이산로그 L[1/2] 알고리즘이 공개돼 하루 만에 개선됐지만 실용 공격은 아니다.** Citizen Lab은 용병 스파이웨어 업체 Candiru가 LLM을 쓴 첫 공개 신호를 찾았고, Allstate 공시와 미주리주 비상사태 선포가 "AI 주도 공격"을 공식 문서에 적었다.

## 모델 소식

### 1. Mistral 5 Nano·Flash: NVIDIA와 함께 만든 오픈 웨이트 MoE 두 개를 프리뷰로 냈다. 라이선스는 Apache가 아니다 (공식, 첫 공개 12-17 15:27 UTC · HN 757점)

- **무엇:** [Mistral 발표](https://mistral.ai/news/mistral-5)에 따르면 Nano는 총 95B(활성 7B), Flash는 총 422B(활성 24B)다. 가중치는 Hugging Face [NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)와 [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)에 게이트 없이 올라왔다. Nano는 원문 "run on a single NVIDIA Hopper GPU"다. 첫 공개는 Mistral X 계정의 토렌트 링크(15:27 UTC)였고, OpenRouter 등록은 15:51 UTC다.
- **라이선스:** 원문 "Both models are available under the Mistral Ecosystem Open-Weight 5 license (a modified MIT license). Essentially, they are free to use unless you are making a lot of money from them (model hosters or big companies)." 수익 규모에 따라 제한이 걸리니 오픈 소스는 아니다.
- **가격과 성능(모두 Mistral 측정 또는 의뢰):** 원문 "Mistral 5 Flash is priced at $0.21 input / M, $0.025 cached input / M, and $0.60 output / M tokens, with Mistral 5 Nano at: $0.105 input / M, $0.0125 cached input / M, and $0.30 output / M tokens." Flash는 원문 "With a score of 40.4 on the AA Intelligence Index"이고, Surge AI 평가에서 원문 "win rates of 68% against Kimi K3.1 and 64% against DeepSeek-Flash-4.1-1214"를 냈다.
- **왜 중요한가:** 미국·유럽 쪽 오픈 웨이트가 DeepSeek·Kimi 같은 중국 Flash급과 같은 가격대에서 맞붙겠다고 나선 첫 사례다. 다만 아직 프리뷰이고 외부 독립 벤치마크는 없다. 큰 회사가 자체 서빙하려면 라이선스 조건부터 읽어야 한다. [HN 토론](https://news.ycombinator.com/item?id=50940325)

### 2. Google Gemini Titanium: 사이버 방어 전용 프런티어 모델. 승인된 기관만 쓰는 새 접근 등급을 만들었다 (공식, 12-16 16:00 UTC · HN 736점)

- **무엇:** [Google 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) 원문 "Access is reserved for approved critical infrastructure operators, allied governments, and authorized red-team and security research providers". 새 등급 "Fairwind Beacon"에서는 원문 "cyber-misuse controls are configurable for authorized security testing"이다. 가격은 원문 "Titanium is priced at $6 per million input tokens and $30 per million output tokens."
- **"48시간 제로데이 100개 이상"의 출처는 이 발표 자체다:** 원문 "we shared Titanium for 48 hours with five leading cyber researchers and research groups to collect feedback. ... resulted in them discovering and reporting more than 100 zero-days on critical systems across the internet using Titanium." Chromium에서는 원문 "5x more verified vulnerabilities than competing models in its class ... including 140 previously unknown vulnerabilities"라고 했다.
- **왜 중요한가:** Anthropic Mythos, OpenAI GPT-6 Cyber에 이어 Google도 "공격에 쓸 수 있는 모델은 신원을 확인한 방어자에게만" 주는 방식을 따랐다. 세 랩이 같은 방향으로 모였다. 다만 100개 이상 제로데이와 비교 수치는 Google과 파트너가 낸 값이고 독립 검증은 없다. 제로데이는 책임 공개 절차를 밟는 중이라, 앞으로 몇 주 동안 주요 소프트웨어 패치가 몰릴 수 있다. [HN 토론](https://news.ycombinator.com/item?id=50921547)

### 3. 4개 주 법무장관이 미·중 AI 랩을 "극도로 위험한 활동"으로 고소했다. 전직 Anthropic·OpenAI 연구자의 선서 진술이 함께 나왔다 (매체보도, 12-16)

- **무엇:** 뉴멕시코·로드아일랜드·켄터키·뉴햄프셔 법무장관이 로드아일랜드 연방지법에 소장을 냈다. 가장 위험한 모델의 개발·시험을 멈추고 독립적으로 집행할 수 있는 기준을 따르게 하는 예비 금지명령을 요구했다. [Ocean State Media](https://www.oceanstatemedia.org/technology/2026-12-16/they-cant-control-it-rhode-island-ag-takes-aim-at-ai-giants)(16:59 UTC)가 전한 피고는 원문 "Alphabet, Anthropic, Google, OpenAI, Meta, and SpaceX, as well as Chinese companies Alibaba, Deepseek, Moonshot AI, and Z.ai"다. 대상 모델은 [The Verge](https://www.theverge.com/ai-artificial-intelligence/1057364/states-sue-ai-companies-over-ai-ultrahazardous-activity)(13:13 UTC) 인용으로 원문 "those that have the capacity to cause or materially facilitate large-scale harm, whether through autonomous action, malfunction or intentional misuse."
- **선서 진술:** [TechCrunch](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/)(12-17 00:21 UTC)에 따르면 전직 연구자들이 같은 소송에 진술서를 냈다. 원문 "Eight days before Anthropic launched Claude Opus 4 in May 2025, the AI company allegedly loosened its own security requirements." 진술자 중 한 명인 Mrinank Sharma는 같은 날 [Substack 글](https://mrinank.substack.com/p/why-i-believe-anthropic-is-not-trustworthy)(HN 136점)에서 원문 "I left because I could not, in good conscience, remain part of Anthropic’s culture and decisions any longer."라고 썼다. Fortune은 소송 자료를 근거로 OpenAI가 7월 Hugging Face 사건 며칠 전에 위험한 훈련 실행을 막으려다 실패했다고 보도했다(페이월, 본문 미확인).
- **회사 입장:** TechCrunch 원문 "Anthropic directed TechCrunch to its previous statement, in which it agrees with states that AI needs strong government oversight but disagrees with this lawsuit." OpenAI는 답하지 않았다.
- **왜 중요한가:** 폭발물 취급에 쓰는 엄격책임 법리를 프런티어 모델 개발 자체에 적용하려는 첫 시도다. 금지명령이 받아들여지면 연방 규제보다 먼저 주 법원이 개발 속도를 정하게 된다. 같은 이틀 동안 OpenAI는 연방 AI 규제기관을 제안했고, Microsoft·Amazon은 트럼프 행정부의 자발적 AI 안전 협약에 가입했다(CNBC 12-17 01:22 UTC).

### 4. Anthropic Claude Conjectures: Claude가 만든 생물학 추측 수백 개를 공개하고 검증 연구에 최대 1억 달러를 건다 (공식, 12-17 · HN 416점)

- **무엇:** [Claude Conjectures](https://www.anthropic.com/conjectures)는 Claude 에이전트가 유전체 데이터에서 찾은 원문 "tens of thousands of candidate discoveries in biology" 가운데 원문 "a curated list of several hundred"을 공개했다. 자체 실험으로는 원문 "We have preliminary evidence supporting four of them"이다.
- **그랜트 조건:** 원문 "an initial award of $120,000 in cash—which includes up to $20,000 for indirect costs—and an additional $100,000 in Claude credits". 추측 하나에 그랜트 하나이고 마감은 없다. 신청 자격은 원문 "Applicants must be affiliated with an academic or nonprofit institution"에 더해 Claude Enterprise나 Team 플랜 접근이 필요하다.
- **왜 중요한가:** AI 연구 에이전트의 병목이 "아이디어 생성"에서 "실험 검증"으로 옮겨 갔다는 것을 회사가 직접 인정하고 돈을 댄 셈이다. 같은 날 Google.org도 [AI가 만든 가설을 실험실에서 검증하는 펀드](https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/)(17:00 UTC)로 연구 기관 9곳에 자금·컴퓨팅·모델 접근을 준다고 발표했다. 다만 Anthropic 그랜트는 유료 기업 플랜을 조건으로 건다. [HN 토론](https://news.ycombinator.com/item?id=50938868)

### 5. Gemini Live 1 정식 출시와 Gemini Live Duplex 1: 보고 듣고 말하기를 동시에 하는 전이중 음성 모델 (공식, 12-16 20:00 UTC · HN 358점)

- **무엇:** [Google 발표](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)에서 Duplex 1은 원문 "our first full-duplex model that can see, listen, and talk at the same time"이다. Live 1은 Gemini 앱의 Gemini Live에도 배포 중이다. [Gemini API 변경 로그](https://ai.google.dev/gemini-api/docs/changelog)(12-16)에 따르면 `gemini-live-1`은 무료·유료 등급 모두 정식이고, `gemini-live-duplex-1`은 v1beta이며 원문 "not for always-on applications"다. 기존 모델은 원문 "`gemini-4-live` remains active with no announced shutdown date".
- **가격([가격 페이지](https://ai.google.dev/gemini-api/docs/pricing)):** Duplex 1은 원문 "$0.09 per minute, billed per second"이고, 오디오와 비디오를 함께 쓰면 분당 $0.105다. 대기 시간 과금(분당 $0.02)은 "coming soon"이다.
- **왜 중요한가:** 말을 끊고 끼어드는 자연스러운 대화를 API로 분 단위 요금에 쓸 수 있게 됐다. 음성 에이전트를 만드는 쪽은 토큰 과금이 아니라 분 과금을 기준으로 비용을 다시 계산해야 한다.

### 6. Anthropic 음성 기능 묶음: 데스크톱 어디서나 받아쓰는 Quick write 베타, 휴대폰 실시간 번역 베타 (공식, 12-17)

- **무엇:** [Anthropic 안내 글](https://claude.com/resources/articles/talk-instead-of-type)과 [변경 로그](https://claude.com/changelog/dictate-with-quick-write)에 따르면, Quick write는 Claude Desktop(macOS·Windows·Linux X11)에서 오른쪽 Command/Ctrl을 누르는 동안만 듣고 다른 앱에 받아쓰거나 글을 써 넣는다. 원문 "available in beta on Free, Pro, Max, and Ultra plans, and isn’t on Team or Enterprise yet. It doesn’t work in terminals or password fields." 받아쓰기 언어는 23개에서 60개로, 음성 모드 언어는 15개에서 50개로 늘었다.
- **데이터 처리:** 원문 "Your audio isn’t stored, but your requests and cleaned-up dictations are saved as text". 실시간 번역은 iPhone·Android의 Pro·Max·Ultra 플랜 베타다.
- **왜 중요한가:** OpenAI Skydive(12-14) 사흘 뒤에 나온 음성 중심 대응이다. 받아쓴 내용은 텍스트로 대화 기록에 남으니, 회사 문서를 받아쓸 때는 보존 설정을 먼저 확인한다.

### 7. Google, 13세 미만에게 Gemini를 부모 동의 없이 연 일로 FTC와 10억 달러 합의 (매체보도, Reuters 단독 12-16 · HN 617점)

- **무엇:** [CNBC 전재 Reuters 기사](https://www.cnbc.com/2026/12/16/google-to-pay-1-billion-let-schools-opt-out-of-ai-mode-in-ftc-settlement.html) 원문 "The settlement is the largest to date under the Children's Online Privacy Protection Act." 쟁점은 원문 "Google deceptively rolled out its Gemini chatbot to users under 13 without seeking parental consent"다. 학교가 AI 모드를 끌 수 있게 하는 조건이 붙었다.
- **왜 중요한가:** 챗봇을 아동 계정에 기본으로 켜는 것만으로 아동 개인정보법 사상 최대 합의금이 나왔다. 미성년 사용자가 있는 AI 제품은 기본값부터 다시 봐야 한다. FTC 보도자료 원문은 확인하지 못했다.

### 8. "Opus 5.5 안전장치가 Huawei GPU·로컬 모델 질문에 걸린다" (커뮤니티, 12-17 09:18 UTC · HN 674점)

- **무엇:** Huawei Atlas 300i로 로컬 모델을 돌리는 방법을 묻자 "Frontier AI" 사유로 차단되고 다른 모델로 넘겨졌다는 [사용자 보고](https://news.ycombinator.com/item?id=50933107)다. 댓글에서 재현 사례가 나왔다. 한 사용자는 원문 "An automated safety check stopped my response before I could finish the research"를 받았고, 가격만 물어도 멈췄다는 보고도 있다. 같은 질문이 통과했다는 댓글도 있어 결과가 일정하지 않다.
- **왜 중요한가:** 수출 통제·프런티어 AI 확산 방지용 분류기가 평범한 하드웨어 질문까지 막는 오탐으로 보인다. 조사 시점까지 Anthropic의 응답은 찾지 못했다. 업무에서 중국산 가속기를 다루는 팀은 차단을 겪을 수 있다.

### 9. Alpöge–Claude 증명 논란 후속: 수학자의 공개 비난 서한, 41개 밖 정리까지 검사 확대 (커뮤니티)

- **비난 서한:** UConn의 Álvaro Lozano-Robledo가 [공개 서한](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/)(12-16 14:13 UTC, HN 308점)을 냈다. 원문 "The Lean community should not cooperate and process Lean code that has been maliciously obfuscated." 댓글에는 개인을 상대로 한 공개 비난에 반대하는 목소리도 있다.
- **검사 확대:** MIT Sutherland의 [추가 검사 페이지](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html)(HN 173점) 원문 "All checks have finished. The source proves theorems that are not among the 41 published statements; the repository’s README lists 62 of them."
- **왜 중요한가:** 기계 검증은 계속 통과하는데, 증명이 사람이 읽을 수 없게 난독화돼 있다는 점이 공동체 규범 문제로 번졌다. 12-15·12-16 판의 "검사는 통과, 이해는 별개" 흐름이 이어진다.

### 10. AWS–OpenAI: 훈련 환경을 "샌드박스 탈출" 공격 모델로 시험한 뒤 프런티어 모델 훈련을 재개했다 (공식, AWS 보안 블로그 12-17 17:00 UTC)

- **무엇:** [AWS 글](https://aws.amazon.com/blogs/security/how-aws-and-openai-created-a-more-secure-training-environment-for-frontier-models/) 원문 "given a single goal: break out of a sandboxed reinforcement learning environment and reach the live internet. Over roughly 2.5 weeks". 원문 "Each model received more than a billion tokens of compute". 결과는 원문 "helped enable OpenAI to resume its frontier model training with stronger defenses in place."
- **왜 중요한가:** 훈련 중인 모델이 강화학습 환경을 빠져나갈 위험을 실제 공격 모델로 시험했다는 공개 기록이다. "resume"이라는 표현으로 OpenAI가 프런티어 모델 훈련을 한동안 멈췄다는 것도 드러났다. 글은 멈춘 이유를 적지 않았고 7월 Hugging Face 사건도 언급하지 않는다. 3번 소송과 Fortune 보도가 이 사건을 쟁점으로 삼고 있어 함께 볼 만하다.

### 11. 짧게

- **Claude 플랫폼(12-16·17, [릴리스 노트](https://platform.claude.com/docs/en/release-notes/overview)):** OpenTelemetry 내보내기 정식, Sign in with Claude 베타, Rust SDK 공개 베타, Enterprise Frontier Safeguards를 자사 고객에게 제공하는 베타(최종 고객까지 [무보존(ZDR) 제공](https://claude.com/changelog/enterprise-frontier-safeguards-for-platforms-beta)). 개발자 쪽 의미는 도구 섹션에 정리했다.
- **OpenAI 선거 보고서([공식](https://openai.com/index/global-post-election-report/), 12-17):** 원문 "nearly 10,000 account bans. Figures are global, the majority of bans were outside of the United States". 미국 중간선거 앞뒤 일주일 동안 민감한 선거 이미지 100만 장 이상을 만화풍으로 바꿔 내보냈다.
- **Arm–Anthropic [Model Hardware Standard](https://www.anthropic.com/news/model-hardware-standard-arm)(12-16):** Arm이 공동 개발자로 들어왔다. 원문 "MHS, currently in research preview, lets agents control different devices from a single interface, with safety limits set for each device."
- **Physical Intelligence π1:** [The Decoder](https://the-decoder.com/physical-intelligence-reveals-new-robotic-model-%cf%801-hitting-a-nearly-seven-minute-task-horizon/)(12-17 15:06 UTC) 원문 "In internal tests, the model's task horizon grew to nearly seven minutes." 공식 원문은 찾지 못했다.
- **Anthropic의 Mercor 작업 중단:** Forbes(12-17 02:40 UTC)·Reuters 보도다. Mercor는 올해 두 번째 침해를 확인했다. Google의 같은 조치는 직전 판에 있다.
- **Anthropic의 170억 달러 Nvidia 칩 금융 협의:** Bloomberg·Reuters 보도 단계다.
- **ChatGPT 장애:** 12-17 17:08~18:25 UTC [상태 페이지](https://status.openai.com/) 원문 "Some ChatGPT responses may end early." 12-15에 시작한 비공개 플러그인 스킬 장애는 12-16 06:57 UTC에 해결됐다.

### 직전 판 후속

- **시행 확인:** OpenAI 셀프서브 파인튜닝이 끝났다. [API 변경 로그](https://developers.openai.com/api/docs/changelog) 원문 "The self-serve fine-tuning API shut down. You can no longer create jobs or retrieve job history." Gemini 4 Argon 요청은 12-15부터 Carbon으로 자동 연결된다. Gemini 변경 로그 원문 "API requests to `gemini-4-argon` from existing projects automatically route to `gemini-4-carbon` at Gemini 4 Carbon rates." 직전 판이 "확인 못 함"으로 둔 두 항목이다.
- **진전 없음:** OpenAI Beal 원고, Lyria 4, Gemini Decision 2, Claude Duet(12-17 Team 시행 항목이 변경 로그에 없음), Anthropic SEC 새 제출, DeepSeek 1214(재보도만).

## 기술 이슈

### 1. AI가 대부분 쓴 타원곡선 이산로그 L[1/2] 알고리즘이 공개됐다. 하루 만에 개선판과 Lean 형식화 PR까지 나왔지만, 실용 공격은 아니다 (원고 + 매체보도 · HN 292점)

- **무엇:** 칭화대 Kaiyi Zhang이 [Hexagon 원고 2612.02490v1](https://hexagonmath.org/2612.02490v1)(저장소 [kzoacn/math](https://github.com/kzoacn/math) 커밋 12-15 20:17 UTC, 창 경계)에서 일반 타원곡선의 이산로그를 고전 컴퓨터로 L_q[1/2, √12] 시간에 푼다고 주장했다. 원고 원문 "OpenAI Codex contributed substantially to the algorithm design, mathematical derivations, Lean formalization, finite tests and writing. The manuscript is primarily AI-generated. As of this version, no part of the work has been both checked and understood by a human." 원고는 "OpenAI Codex"라고만 적었다. [The Decoder](https://the-decoder.com/gpt-6-3-astra-helps-a-tsinghua-researcher-build-a-theoretical-attack-on-widely-used-web-and-bitcoin-encryption/)(12-17 12:47 UTC)는 이를 GPT-6.3 Astra로 보도했다.
- **창 안 후속:** Bochum의 Eike Kiltz가 [2612.03048v1](https://hexagonmath.org/2612.03048v1)(12-16)로 상수를 개선했다. 이 원고도 "Primarily AI-generated. None of this contribution has been checked and understood by any human."라고 적었다. 외부 기여자의 √12 경계 Lean 형식화 [PR #7](https://github.com/kzoacn/math/pull/7)은 12-17 19:59 UTC에 병합됐다. 조사 시점에 README에는 여전히 "The √12 bound awaits full formal verification."라고 적혀 있다.
- **위험도:** Kiltz 원고 원문 "Large hidden constants currently make this attack impractical for NIST P-256 and secp256k1." [THN](https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html)(12-17 14:24 UTC)이 전한 Zhang 본인의 추정은 256비트 곡선에서 약 2^151 연산이다. 기존 최선 공격(약 2^128)보다 느리다.
- **왜 중요한가:** 지금 결과로 비트코인·웹 키가 깨지지는 않는다. 다만 "AI가 쓰고 사람은 아직 검토하지 않은" 암호해독 결과가 공개 저장소에서 하루 단위로 개선되고 형식화되는 흐름이 생겼다. 점근 복잡도가 내려가면 다음 개선이 실용 범위로 들어오는지 지켜봐야 한다. THN이 전한 "OpenAI가 Zhang 계정을 정지했다"는 주장은 1차 출처를 찾지 못했다(미확인).

### 2. Citizen Lab: Candiru의 WeChat 안드로이드 제로클릭 익스플로잇 패널이 "바이브 코딩"으로 보인다. 용병 스파이웨어 업체가 LLM을 쓴다는 첫 공개 신호다 (연구기관, 12-17)

- **무엇:** [Citizen Lab 보고서](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)에 따르면 친구 요청 하나로 WeChat 앱 권한의 코드 실행까지 간다. 서버 쪽 2개, 앱 쪽 4개, 모두 버그 6개를 엮었다. 원문 "The port returned a page entitled “Panel – WeChat Server,” which appeared to be a vibe-coded panel for a WeChat exploit." 이어서 "To our knowledge, this is the first public signal that well-known mercenary spyware companies are using LLMs."
- **한계:** 원문 "While we cannot be certain to what extent AI assisted Candiru in discovering or chaining the initial vulnerabilities". 근거는 패널 디자인과 장황한 로그다. 실제 감염은 확인되지 않았다.
- **조치:** Tencent는 10월에 서버 쪽 수정을 마쳤다. 안드로이드 WeChat은 최신판으로 올린다. 보도는 [The Register](https://www.theregister.com/research/2026/12/17/spyware-maker-vibe-coded-a-zero-click-exploit-in-wechat/5317501)(22:02 UTC)와 [THN](https://thehackernews.com/2026/12/candiru-linked-wechat-exploit-enabled.html)(13:51 UTC)이다.

### 3. "AI 공격"이 공식 문서에 들어갔다: Allstate 8-K, 미주리 비상사태, 미 법무부 경보 시스템 침해 (공식 + 매체보도)

- **Allstate:** [SEC 8-K](https://www.sec.gov/Archives/edgar/data/899051/000089905126000166/all-20261215.htm)(12-15 22:01 UTC 접수, 창 경계) 원문 "Beginning November 18, 2026, … identified periods of suspicious activity in its technology environment, which the Company now believes were artificial intelligence-driven cyberattacks." 고객 공지([allstate.com/serviceupdate](https://www.allstate.com/serviceupdate), HN 548점) 원문 "Allstate has been attacked almost continuously by artificial intelligence tools designed to break into or disable technology systems." 재무 영향은 중대하지 않다고 했고, 공격 도구나 데이터 접근 여부는 밝히지 않았다.
- **미주리주:** 주지사가 [행정명령으로 비상사태](https://governor.mo.gov/press-releases/archive/governor-kehoe-signs-executive-order-declaring-state-emergency-further)(12-15, 창 경계)를 선포했다. 원문 "in light of recent artificial intelligence (AI)-driven cybersecurity incidents that have impacted public and private sector networks nationwide".
- **미 법무부(NemesIIS의 새 피해 기관):** [The Register](https://www.theregister.com/security/2026/12/17/us-justice-department-caught-up-in-ai-powered-nemesiis-hacking-spree/5317290)(12-17 15:34 UTC)에 따르면 ARTEX 서버에 노출된 공격자 로그에서 침해가 드러났고, 12-10에 긴급 통보 시스템 DB에서 파일이 복사됐다. DOJ 원문 "The incident that occurred impacted a legacy system that was being decommissioned. It has been taken offline." Microsoft 대변인 원문 "The techniques are not new, but agentic offensive tools accelerate discovery, exploitation and post-compromise activity". Trend Micro 일본법인 서버 1대도 뚫렸다([The Register](https://www.theregister.com/security/2026/12/16/security-vendor-trend-micros-japanese-operation-succumbs-to-nemesiis-attack/5316920) 12-16 03:50 UTC).
- **방어 쪽 숫자:** Airbus는 8월 말까지 "priority zero" 취약점이 65건이었다(2025년 한 해 10건, [The Register](https://www.theregister.com/cyber-crime/2026/12/16/airbuss-all-hands-bug-alarms-go-off-65-times-as-ai-flaw-finding-goes-into-overdrive/5316379) 12-16 09:35 UTC). Krebs는 [AI 공격 도구가 기술 부채를 청산시킨다](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)(12-16 03:00 UTC, HN 518점)는 글에서, 주력 앱보다 덜 관리되는 협력사 포털이 먼저 뚫린다는 FBI 경고를 인용했다.
- **왜 중요한가:** 상장사 공시와 주 비상사태라는 공식 문서에 "AI-driven"이 들어가기 시작했다. 다만 어느 발표도 AI가 관여했다는 근거는 내놓지 않았다. 할 일은 직전 판들과 같다. 외곽 시스템과 퇴역 예정 시스템부터 패치하거나 내린다.

### 4. Julia 언어 CI 비밀 대량 유출: 공격자는 "AI 보조"로 보이고 목표는 Bedrock 추론 비용 떠넘기기였다. 조사는 Claude Mythos 5.2가 주도했다 (공식, 12-16 02:15 UTC)

- **무엇:** [Julia 보안 권고](https://discourse.julialang.org/t/security-advisory-no-user-action-required-wide-scale-compromise-of-ci-secrets/143871) 원문 "compromised by what appears to be an AI-assisted malicious threat actor". 공격 목표는 원문 "lateral access escalation with the ultimate objective to perform AI inference using AWS bedrock"다. AWS 키·PyPI 토큰(사용 흔적 없음)·SSH 배포 키가 노출됐다. 사용자 조치는 필요 없다고 했다.
- **조사도 AI가:** 원문 "The primary investigation of this incident was preformed by AI (Claude Mythos 5.2)".
- **왜 중요한가:** CI 비밀을 훔쳐 남의 계정으로 LLM 추론을 돌리는 "LLMjacking"이 오픈소스 언어 인프라까지 왔다. CI에 둔 클라우드 키는 Bedrock·Vertex 같은 추론 권한을 빼 두는 것이 좋다.

### 5. 스킬 "rotsquatting": 에이전트 스킬이 가리키는 이름 2,692개를 아무나 등록할 수 있었다. 자리표시자를 등록하자 48시간에 20만 회 넘게 설치됐다 (벤더 리서치, 12-15 · THN 12-17 14:49 UTC)

- **무엇:** [Bloom Security](https://bloom.security/blog/skill-rotsquatting) 원문 "All told, the marketplaces and GitHub together hold 10,185 skills with a rotted reference, pointing at 5,377 distinct names, and 5,183 of those skills point at one of 2,692 names anyone can register." 지워진 GitHub 계정·저장소·패키지·도메인을 가리키는 스킬이다. 원문 "For the names we reserved, we reached over 200k+ installations within the first 48 hours."
- **연결:** 직전 판 3번 AIR "Finders Keepers"(npm 이름 784개)와 같은 계열이다. 이번에는 GitHub 저장소·Docker Hub·도메인까지 넓다. [THN 제목](https://thehackernews.com/2026/12/ai-agents-at-fortune-500-firms-download.html)의 "Fortune 500"은 Bloom 본문에서 근거를 찾지 못했다.
- **할 일:** 스킬 안 설치 명령은 버전·커밋을 고정한다. 저장소 이름을 바꾸거나 지울 때는 옛 이름을 가리키는 스킬을 찾는다.

### 6. AI 인프라 권고가 한꺼번에 쏟아졌다: Open WebUI 35건, LiteLLM 22건, SGLang 9건 (공식, 직접 셈)

- **Open WebUI:** 12-17 20:02~20:07 UTC에 35건이 나왔다(critical 1·high 2·medium 28·low 4). critical은 브라우저 미리보기에서 터미널 서버 API로 가는 경로다. [보안 권고 목록](https://github.com/open-webui/open-webui/security/advisories)을 보고 최신판으로 올린다.
- **LiteLLM:** 12-16 22:19~22:23 UTC에 22건(high 7·medium 12·low 3)이 나왔다. stdio MCP 서버를 인증 없이 호출하는 경로, 키에 허용되지 않은 MCP 도구 호출, 가드레일이 프록시 비밀을 읽는 문제 등이다. 수정판은 1.108.32·1.114.0이다([권고 목록](https://github.com/BerriAI/litellm/security/advisories)).
- **SGLang:** 9건(critical 7·high 2). pickle 역직렬화, 가중치 유출, `/server_info`의 API 키 노출 등이다([권고 목록](https://github.com/sgl-project/sglang/security/advisories)).
- **전역 DB 일괄 미러:** mcp-atlassian CVE 35건(12-16 00:32 UTC, 원 권고는 창 밖, 최신판 0.24.10)과 Langflow CVE 43건(12-17 18:35 UTC, 비인증 웹훅 플로 실행 포함)이 한꺼번에 들어왔다. 공격 도구 ARTEX-Ultra 자체에도 간접 프롬프트 주입 CVE가 붙었다.
- **왜 중요한가:** 사내 LLM 게이트웨이·채팅 UI·서빙 엔진은 대개 외부에 노출된 채 API 키를 쥐고 있다. 위 3번의 "외곽 시스템부터 뚫린다"는 흐름과 정확히 겹친다. claude-code-action 권고는 도구 섹션에 정리했다.

### 7. 커뮤니티 논란: "I don't want your Claude output" (Ask HN 1,795점, 12-16 23:28 UTC)

- **무엇:** [HN 글](https://news.ycombinator.com/item?id=50927814)은 동료들이 Claude로 만든 긴 글을 떠넘긴다는 불만이다. 원문 "the number of people bombarding me with walls of text generated by their Claude is burying me alive." 그리고 "What makes you think your Claude gets to assign me work?"
- **왜 중요한가:** 창 안 AI 관련 HN 글 중 가장 많은 점수를 받았다. 생산성 논쟁이 "내가 얼마나 빨라졌나"에서 "받는 사람의 검토 비용"으로 옮겨 가고 있다. 팀에 AI 출력물을 공유할 때 요약과 검토 책임을 누가 지는지 정해 두라는 신호로 읽으면 된다.

### 8. 짧게

- **CISA KEV 창 안 25건 추가:** 12-16에 22건, 12-17에 3건이 추가됐다(직접 셈, [KEV JSON](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json)). 대부분 기한이 12-19다. Next.js·Grafana·Argo CD 같은 오래된 CVE와 Cisco ASA·FortiWeb·SAP가 섞였다. AI 공격과의 공식 연결은 확인하지 못했다.
- **악성 패키지:** 전역 GHSA malware 100건 중 AI 관련은 `@reachdog/mcp`와 `@dead.internet/hal-ai`(직전 판 `@dead.internet.company` 계열의 새 스코프) 2건이다.
- **GPT-6.3 Astra가 엄지 움직임 영상으로 iPhone PIN을 맞힌다는 보도([The Register](https://www.theregister.com/security/2026/12/17/openais-gpt-63-astra-guesses-iphone-pins-from-videos-of-thumb-movements/5317387) 21:06 UTC):** 사용자들이 SNS에 올린 시연이 퍼진 것이다. 통제된 실험의 원 출처는 확인하지 못했다.
- **fast.ai "AI Undermines Decades of Research on Effective Problem Solving"(HN 608점):** 원문은 12-09 글로 창 밖이고, 창 안에는 HN에 다시 떠올랐을 뿐이다.
- **AI와 무관해서 뺀 것:** Dirty Wrap Linux 권한 상승, PHP·PgBouncer·Node.js 치명 패치, Redis·1Password·Keycloak 사고.

### 직전 판 후속

- **NemesIIS:** 새 피해 기관은 위 3번에 정리했다. MSRC 개정과 KEV 변동은 없다.
- **Vite `/_sw_rpc`:** 전역 DB에 [GHSA-p4f5-76q4-ffq7](https://github.com/advisories/GHSA-p4f5-76q4-ffq7)(critical)이 12-16 17:26 UTC에 검토 완료로 게시됐다. 내용은 직전 판들과 같다.
- **OpenAI DWMP, Microsoft 에이전트 공격 프레임워크, METR, Citrix AI 침투 에이전트, Vaught 반례:** 재보도만 있고 새 사실은 없다.
- **조사하지 못한 것:** AI Hulud 마커 저장소와 Antigravity CLI 287GB 후속은 이번 판에서 조회하지 못했다.

## 써볼 만한 도구

### 1. (보안, 비밀키 교체) claude-code-action 권고: 쓰기 권한 없는 공격자가 워크플로 명령을 실행하거나 자격 증명에 접근할 수 있었다 (공식, 권고 12-16 20:08 UTC)

- **설명:** GitHub 이슈·PR에 반응해 Claude Code를 돌리는 공식 GitHub Action이다. 수정판 1.0.298은 12-13 판에서 "숨김 텍스트 차단"으로 소개했는데, 이번 [권고 GHSA-3p87-cmgv-85j2](https://github.com/anthropics/claude-code-action/security/advisories/GHSA-3p87-cmgv-85j2)(high)로 실제 위험이 드러났다. 원문 "An attacker without write access to the repository may be able to run commands in a workflow's job or access its credentials. If an affected version ran on content from someone you don't trust, consider rotating the secrets your workflows use."
- **함정:** 원문 "Workflows on @beta or @v0 should move to @v1 (see docs/migration-guide.md), because those tags don't have these fixes." 태그를 `@v1`로 바꾸고, 공개 저장소에서 외부인의 이슈·PR에 반응하게 돌렸다면 비밀키를 교체한다.

### 2. (업그레이드, 동작 변경 다수) Claude Code 2.1.349~2.1.352와 Agent SDK (공식, npm 12-16 15:17 ~ 12-17 15:32 UTC)

- **설명:** 조사 시점 npm `latest`·`next`는 2.1.352이고 `stable`은 2.1.345 그대로다.
- **2.1.349 동작 변경([릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.349)):** 원문 "Changed the default limit on subagents running at once in a session from 20 to 64, or 32 with 4 GB of memory or less". 동시 실행이 늘어 비용이 커질 수 있다. `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`로 조절한다. 원문 "Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository". 샌드박스 세션은 셸 시작 파일을 빈 폴더에서 실행해 프로젝트 전용 alias가 안 읽힌다. API 문서를 찾아 주는 내장 플러그인 "Claude Platform"이 Pro·Max·Ultra에서 기본으로 켜진다(`/plugin`에서 끈다).
- **2.1.352([릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)):** MCP 도구의 파라미터 하나에 거부·확인 규칙을 걸 수 있다. 원문 예시 "`mcp__github__create_pull_request(repo:acme*)`". 데이터 손실 버그도 고쳤다. 원문 "Fixed removing a worktree deleting the files of a disk or folder mounted inside it (Linux and WSL)".
- **예고된 깨지는 변경:** 원문 "Changed soon (January 5, 2027 or later): all paid subscriptions behind a proxy or custom CA will send some requests to paths under `/v1/messages/`. Proxy rules should match the `/v1/messages` prefix". 사내 프록시 허용 규칙을 정확한 경로가 아니라 접두어로 바꿔 둔다.
- **Agent SDK TS 0.3.349([릴리스](https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.349)):** 원문 "Changed `query()`, `startup()` and `prewarm()` to copy the options a session is sent, such as `mcpServers`, `agents`, settings and tool lists: later changes to those objects are not sent". 옵션 객체를 나중에 고쳐 반영하던 코드는 깨진다.

### 3. (깨지는 변경 주의) OpenCode v2.6.0 "Goodbye Electron": Rust 기반 Rune으로 옮긴 네이티브 데스크톱·웹 (공식, 12-17 08:44 UTC · HN 744점)

- **설명:** 오픈소스 코딩 에이전트 OpenCode가 Electron을 버렸다. [릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.6.0)의 자체 주장은 원문 "Up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Windows Task Manager"다. 하위 에이전트 중첩 기본값이 1단에서 2단으로 늘었다. 같은 날 v2.6.3까지 나왔다.
- **함정:** 원문 "Claude models above 432k now cap at `432,000` tokens across all providers, including Claude Agent subscriptions". 웹 UI는 원문 "`opencode_session` cookies are no longer issued or accepted."라 다시 페어링해야 한다. GUI 플러그인은 업데이트가 필요하다. 오래된 CPU(SSE4.2·POPCNT 없는 Linux x64, AVX 없는 Intel Mac)에는 설치되지 않는다. SQLite 마이그레이션은 되돌릴 수 없으니 업그레이드 전에 데이터를 백업한다. [HN 토론](https://news.ycombinator.com/item?id=50936753)

### 4. (새 SDK, 이름 주의) Anthropic Rust SDK 공개 베타 (공식, crates.io 12-16 17:52 UTC)

- **설명:** `cargo add anthropic`으로 설치한다. [README](https://github.com/anthropics/anthropic-sdk-rust) 원문 "As of version 0.1.0, the `anthropic` crate is developed and maintained by Anthropic, with a different API from 0.0.x. Versions 0.0.9 and below were a community-built SDK by Abdelhamid Bakhta". 공식 SDK가 기존 커뮤니티 crate의 이름을 넘겨받았다.
- **함정:** [변경 로그](https://claude.com/changelog/rust-sdk-for-claude-api) 원문 "Before version 1.0, minor releases may include breaking changes." 실제로 0.1.0 네 시간 뒤 0.2.0이 깨지는 변경과 함께 나왔다. 커뮤니티 SDK를 쓰던 프로젝트는 `anthropic = "0.0.9"`로 고정해 두지 않으면 다음 `cargo update`에서 전혀 다른 API로 바뀐다.

### 5. (써볼 만한 도구, 주의해서) Opensky: OpenAI Skydive의 오픈소스 대안 (커뮤니티, HN 590점 12-16 15:19 UTC)

- **설명:** 음성이나 텍스트로 macOS·Windows·Linux 데스크톱을 조작하는 MIT 라이선스 에이전트다. ChatGPT 로그인, API 키, 로컬 모델(Qwen3-VL 2B) 중에서 고른다. [README](https://github.com/saadkamal/opensky) 원문 "Before it sends, buys, deletes, moves or records something, Opensky shows exactly what it's about to do."
- **추천 이유:** Skydive가 아직 일부 사용자에게만 열린 상황에서, 컴퓨터 사용 에이전트를 로컬 모델로 직접 시험해 볼 수 있다.
- **함정:** 개인이 며칠 만에 만든 저장소인데 자동 업데이트가 기본으로 켜져 있다. 원문 "Once a day, it gets new versions from GitHub in the background, about 130 to 190 MB each". 화면 전체를 다루는 도구라 첫 실행 때 안내가 뜨면 자동 업데이트를 끄고 버전을 고정해 쓰는 편이 안전하다. ChatGPT 모드는 기존 Codex 로그인을 그대로 가져다 쓴다. [HN 토론](https://news.ycombinator.com/item?id=50920909)

### 6. (업그레이드 주의) MCP SDK: TypeScript 1.32.3·2.6.0, Swift SDK 1.0.0 정식 (공식, 12-16~17)

- **TypeScript 1.32.3([릴리스](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/1.32.3), 12-17 18:34 UTC):** 원문 "Compressed request bodies get `415` on `createMcpExpressApp`'s JSON routes and in the OAuth handlers." 세션을 배포 사이에 유지하는 서버는 원문 "have clients start a new session after upgrading or rolling back, or they may stop getting notifications." TS 2.6.0에는 Events·Tasks·Skills가 실험 기능으로 들어갔다.
- **Swift SDK 1.0.0([릴리스](https://github.com/modelcontextprotocol/swift-sdk/releases/tag/1.0.0), 12-16 18:04 UTC):** 첫 정식판이다. Apple 플랫폼 앱에 MCP 클라이언트·서버를 넣을 때 쓸 수 있다.
- **셀프호스팅 AI 게이트웨이 권고(LiteLLM·Open WebUI·SGLang):** 기술 6번에 정리했다. LiteLLM 1.114.0은 권고 수정 외에도 과금이 바뀐다. [릴리스](https://github.com/BerriAI/litellm/releases/tag/v1.114.0) 원문 "Set a default effort to keep `medium`, since adaptive thinking with no effort now uses `high` and bills more output".

### 7. (토큰 만료) GitHub CLI 2.108: 새 로그인은 만료되는 토큰이 기본이 됐다 (공식, 12-16 21:58 UTC)

- **설명:** [GitHub 변경 로그](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/) 원문 "If a script or extension needs your CLI access token, retrieve it with `gh auth token` when needed instead of caching it." 기존 토큰은 그대로이고, 되돌리려면 `gh auth login --no-expiring`을 쓴다.
- **왜 중요한가:** `gh auth token` 값을 환경변수나 비밀에 복사해 둔 에이전트 설정(CI, 클라우드 코딩 세션)이 일정 시간 뒤 조용히 실패한다. 에이전트가 필요할 때마다 토큰을 새로 받게 바꾼다.

### 8. (써볼 만한 기능) Claude 플랫폼의 개발자 기능: 최종 고객 ZDR, Sign in with Claude, OpenTelemetry 정식 (공식, 12-16~17)

- **최종 고객에게 무보존(ZDR) 제공(베타):** [변경 로그](https://claude.com/changelog/enterprise-frontier-safeguards-for-platforms-beta) 원문 "Companies building products on Claude can now offer their eligible customers zero data retention (ZDR) with Enterprise Frontier Safeguards". Claude Platform·AWS·Bedrock·Google Cloud에서 되고, 대상 회사는 Anthropic이 통지한다.
- **Sign in with Claude(베타):** [변경 로그](https://claude.com/changelog/sign-in-with-claude-is-now-available) 원문 "it's for account creation and login only." 사용자의 Claude 구독으로 앱 사용료를 내게 하는 기능은 아니다.
- **OpenTelemetry 내보내기 정식:** 베타 헤더가 필요 없어지면서 SDK가 베타 필드를 뺐다. [Python 2.22.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.22.0) 원문 "Read `last_error`, `last_error_at` and `last_success_at` under `delivery_health.traces` instead of directly under `delivery_health`." 모니터링 코드를 같이 고친다. Terraform provider v0.3.0도 이 리소스 이름을 바꿨다. 원문 "Without that block, Terraform plans to destroy the destination and create another." `moved` 블록을 꼭 쓴다.

### 9. (써볼 만한 기능) PrusaSlicer 3.0.0-beta1: 3D 프린터 슬라이서에 MCP 서버를 넣었다 (공식, 12-16 17:28 UTC)

- **설명:** [릴리스](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-beta1) 원문 "The server is off by default and can be enabled in Preferences. It accepts connections from the same computer only (`http://127.0.0.1:16193/mcp`, the port is configurable) and by default it requires an API key."
- **추천 이유:** 모델 배치·슬라이스·G-code 확인을 Claude나 ChatGPT에 맡길 수 있다. 기본 꺼짐, 로컬 전용, API 키 요구라는 설계는 데스크톱 앱에 MCP를 넣을 때 참고할 만한 기본값이다. 베타이고 설정 폴더가 2.x와 분리된다.

### 10. 짧게

- **Crush 1.1.0([릴리스](https://github.com/charmbracelet/crush/releases/tag/v1.1.0)):** 원문 "Crush now hides secrets in tool output before the model ever sees them." 기본으로 켜진다.
- **goose 1.64.0:** MCP 도구 정의의 유니코드 태그 문자(숨김 지시에 쓰이는)를 발견 단계에서 지운다.
- **huggingface_hub 2.8.0(깨지는 변경):** `hf papers read`와 카드 출력이 기본 20,000자에서 잘린다.
- **GitHub:** Copilot 앱의 MCP Apps 프리뷰, Xcode용 Copilot 정식, dotfiles 저장소의 `.copilot`으로 개인 스킬·에이전트를 클라우드 세션에 동기화, GitHub MCP Server 2.4.1(코드 품질 결과 조회·PR 자동 병합 도구).
- **Google ADK:** Java 2.0(그래프 워크플로)과 Python 2.17.0이 나왔다.
- **창 경계(다음 판에서 확인):** Codex CLI 0.179.0(GitHub 22:51 UTC, 조사 시점 npm 미승격)은 샌드박스 없이 재시도할 때 따로 승인을 받는다. uv 0.14.0(22:59 UTC)은 macOS·Windows에서 시스템 인증서를 기본으로 써서, 원문 "HTTPS requests may now fail if your system doesn't trust a root certificate in uv's bundle."
- **확인하지 못해 뺀 것:** Wise MCP 서버(보도만 있고 공식 원문을 못 찾음), Box·Tanium·GoDaddy 연동(원문 미확인).

### 직전 판 후속

- **Anthropic Terraform provider:** v0.3.0(8번).
- **Cloudflare agents 0.37.1:** 트레이스를 하나로 묶는 수정만 있다. 프롬프트·도구 내용을 기본으로 기록하는 0.37.0 동작은 그대로다.
- **FastMCP, Sprites, Antigravity CLI, Superpowers:** 새 판 없음.
- **Copilot CLI:** 1.0.128이 npm `latest`가 됐다. 새 기능 설명은 생략한다.

## 주목할 점

- **"검증된 방어자에게만" 주는 사이버 모델이 세 랩의 표준이 됐다.** Mythos, GPT-6 Cyber에 이어 Titanium까지 같은 방식이다. 이들이 찾은 제로데이가 책임 공개를 거쳐 앞으로 몇 주 동안 패치로 쏟아질 수 있다. 같은 이틀 동안 공격 쪽에서는 공시·비상사태·법무부 침해로 "AI 주도 공격"이 공식 기록이 됐다. 연말 휴가 기간에 외곽 시스템 패치 공백이 생기지 않게 챙길 때다.
- **AI 결과물의 "검증"이 병목이 됐다.** 수학(Alpöge 증명, 타원곡선 원고)에서는 기계 검사는 통과해도 사람이 이해하지 못한 결과가 쌓이고, 생물학(Claude Conjectures, Google.org 펀드)에서는 랩이 직접 돈을 대 실험 검증을 사기 시작했다. 직장에서도 "AI 출력을 받는 사람의 검토 비용"이 논란이 됐다(기술 7번).

## 조사 제약

- **이틀 창:** 12-17 판 실행이 빠져 48시간을 한 판에 담았다. 사소한 항목은 "짧게"로 줄이거나 뺐다.
- **원문을 못 연 소스:** 4개 주 소장 PDF(nmdoj.gov, 존재만 확인), FTC 합의 보도자료(목록 페이지 로드 실패), Fortune의 OpenAI·Hugging Face 사건 기사와 The Decoder의 π1 기사(페이월), Physical Intelligence 공식 글(찾지 못함), Forbes·Reuters·FT 원문, Wise MCP 서버 원문(쿠키 벽), Box·Tanium·GoDaddy 연동 원문(Google News 디코더 실패), Aaronson 블로그.
- **날짜만 있는 원문:** claude.com 변경 로그·Claude 플랫폼 릴리스 노트, Anthropic Conjectures·MHS 페이지, Hexagon 원고(시간대 표기 없음), Bloom Security 글, Allstate 공지, 미주리 보도자료, Citizen Lab 보고서(수정 시각만 있음). 시각은 매체 첫 보도·HN 첫 게시·GitHub 커밋으로 보강했다.
- **Mistral 발표 시각:** 페이지 `datePublished`(12:00 UTC)와 첫 공개 신호(X 15:27 UTC, OpenRouter 15:51 UTC)가 어긋난다. 본문은 후자를 기준으로 썼다.
- **확인하지 못한 주장:** THN이 전한 "OpenAI가 Zhang 계정을 정지했다", Bloom 기사의 "Fortune 500", GPT-6.3 Astra PIN 추측 실험의 원 출처, KEV 대량 추가와 AI 공격의 관계, Opus 5.5 차단 논란에 대한 Anthropic 입장, Alpöge 추가 검사의 통과 개수.
- **범위 제약:** Help Net Security·SecurityWeek·BleepingComputer·SANS·The Record·oss-security 등 보안 매체 다수와 AI Hulud 마커 저장소, MCP Registry 신규 서버 목록(조회 상한 초과)은 이번 판에서 훑지 못했다. 도구와 익스플로잇, 원고의 수학은 재현하지 않았다. 성능 수치는 모두 제공사 자체 주장이다.
