---
title: "2026-12-28 AI 브리핑"
date: 2026-12-28T08:00:00+09:00
tags: [ai-briefing, google, openai, anthropic, cryptography]
description: "Google DeepMind가 Gemini Carbon·Neon에 암호해독 차단을 배포하기 시작했고, OpenAI는 강한 BSD 추측까지 증명했다는 원고를 수학 저장소에 올렸으며, Claude Code 웹·Cowork는 업스트림 클라우드 장애로 세션 파일이 손상됐을 수 있다고 공지했다."
---

> 조사 범위: 2026-12-27 08:00 ~ 2026-12-28 08:00 KST(2026-12-26 23:00 ~ 12-27 23:00 UTC, 미국 토요일 15:00 PST ~ 일요일 15:00 PST). 조사는 창 종료 직후(12-27 23시대 UTC)에 했다. 시각은 발표 글 메타(`article:published_time`)와 Wayback 사본, X 스노우플레이크(fxtwitter), GitHub 커밋·PR·릴리스·권고 시각, HF 커밋 시각, 상태 페이지 API, 기사 `datePublished`, HN Algolia `created_at`으로 확인했다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Google DeepMind가 Gemini 최상위 모델에 암호해독 차단을 넣기 시작했다.** 대상은 Carbon·Neon이다. 널리 쓰이는 암호를 깨거나 암호의 전제가 되는 난제를 약화하는 요청을 막는다. 근거로는 미국 정부와의 협의만 들었고, 영향 수치와 연구자 예외 절차는 내놓지 않았다. 1월 5일 시행 예정인 약관 개정안에도 아직 암호 조항이 없다. HN 반응은 반대가 많았다.
- **OpenAI가 "강한 BSD 추측"까지 증명했다는 원고를 `openai/math`에 올렸다.** 12-21 판의 순위(rank) 증명에서 비어 있던 선행계수 공식을 6일 만에 채웠다는 주장이다. 아벨 다양체로 넓힌 원고도 함께 올렸다. Lean 과제는 같이 올라왔지만 외부 검증은 아직 없다.
- **Anthropic 쪽은 장애와 반발이 이어졌다.** Claude Code 웹·Claude Cowork가 업스트림 클라우드 장애를 겪었다. 회사는 12-27 10:40~11:30 UTC에 쓴 클라우드 세션의 파일이 없어지거나 손상됐을 수 있다고 공지했다. 중국 관영 매체는 "No Claude" 라이선스 확산을 키우며 한국 출판계의 책 대량 구매 문제까지 근거로 끌어왔다. HN 1위(764점)도 사전학습 연구 차단 반발 글이었다.

## 모델 소식

### 1. Google DeepMind가 Gemini Carbon·Neon에 암호해독 차단을 배포하기 시작했다. 수치와 연구자 예외 절차는 없다 (공식, 14:50 UTC)

- **무엇:** [DeepMind 글](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) 원문 "we have started rolling out safeguards on our latest Gemini models (presently Carbon and Neon) intended to prevent using Gemini to break widely used cryptographic schemes, weaken hardness assumptions underlying cryptography, or reduce the gap between computational complexity classes in ways that impact cryptography." 금지 사용 정책도 고치겠다고 했다. 원문 "we will be updating our Generative AI Prohibited Use Policy to make it even more explicit that using our models to reduce the security of widely used cryptography is prohibited."
- **배경:** 원문 "After extensive discussions with defenders and engagement with the U.S. government". 12-02 NSA·CISA·ONCD의 PQC 전환 권고와 8개사 공동 성명(12-04 판)을 근거로 들었다.
- **허용되는 것:** 원문 "defenders engaging in cybersecurity work can still use Gemini to port their code to post-quantum cryptography and to secure their software with cryptographic libraries." 교과서 수준 학습과 수학 증명 생성·검사도 계속 돕는다고 했다.
- **함정:**
  - 영향 범위를 원문 "we expect the guardrails to affect a limited number of very specific requests."라고만 했다. Anthropic이 12-09에 낸 "세션의 0.006% 미만" 같은 수치는 없다.
  - API·Gemini 앱·Antigravity 중 어디에 적용되는지 구분하지 않았다. 연구자 예외 프로그램이나 신청 절차도 없다.
  - 원문 "AI-based guardrails for dual-use operations such as cryptanalysis can occasionally result in unnecessary refusals." 오탐을 인정했다.
  - 1월 5일 시행 예정인 정책 개정 미리보기에는 아직 암호 조항이 없다(기술 이슈 1번).
  - PPC Land의 "3배 vs 논문 2.2배" 기사는 이 건이 아니라 12-22 보안 감독 에이전트 건이다(12-24 판).
- **왜 중요한가:** Anthropic(12-09 판)에 이어 Google도 최상위 모델에서 암호해독 요청을 막는다. 암호 연구자는 Gemini에서도 거절을 겪을 수 있다. 회사가 낸 근거는 정부와의 협의뿐이다.

### 2. OpenAI가 "강한 BSD 추측"까지 증명했다고 주장하는 원고를 수학 저장소에 올렸다. 검증은 아직이다 (공식 저장소, 07:10 UTC)

- **무엇:** [`openai/math`](https://github.com/openai/math) PR #11이 07:10 UTC에 병합됐다. 46초 뒤 OpenAI의 Dan Roberts가 [X](https://x.com/danintheory/status/2137083755848438014)에 원문 "We made a (belated) merry update to our math repo."라고 썼다. [강한 BSD 원고 README](https://github.com/openai/math/blob/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026/README.md) 원문은 "The Birch and Swinnerton-Dyer leading coefficient formula holds for every elliptic curve over ℚ."다.
- **12-21 판과의 차이:** 12-21 판의 원고(12-19)는 순위(rank) 부분만 증명하고 원문 "We do not determine c_r in general."라고 했다. 이번에는 그 선행계수 공식까지 채웠다고 주장한다. [history.md](https://github.com/openai/math/blob/main/history.md#december-25-2026)는 아벨 다양체로 넓혔다고 적었다. 원문 "For every abelian variety over a number field, we prove that the leading coefficient of its L-function at 1 is exactly the value predicted by Birch and Swinnerton-Dyer."
- **스스로 밝힌 한계:** 아벨 다양체 원고는 원문 "Global meromorphic continuation and the functional equation remain open in general."라고 적었다. 저장소 README에는 원문 "Some of the unformalized results could have issues."라고 쓰여 있다. Lean 과제 `StrongBSD` 등 11개가 함께 올라왔지만, 외부 검증은 아직 없다. 12-21 판에서 약한 판을 검사한 MIT Sutherland의 페이지는 12-24 이후 갱신되지 않았다.
- **반응:** 수학자 Abhishek Saha가 [X](https://x.com/ObhishekSaha/status/2137089703773950393)에 원문 "It only took 6 days for OpenAI to prove the stronger BSD formula."라고 썼다. OpenAI 블로그 발표는 없다. HN 최고 103점이다.
- **왜 중요한가:** 사실이라면 Clay 문제의 진술을 넘어 BSD 추측 전체를 6일 만에 채웠다는 뜻이다. 하지만 새 이론 원고 여러 편에 기대고 있고, 사람의 검토도 Lean 외부 검증도 아직 없다. 지금은 "주장"으로 읽는다.

### 3. Claude Code 웹·Claude Cowork 장애: 클라우드 세션 파일이 없어지거나 손상됐을 수 있다 (공식 상태 페이지, 11:21~13:14 UTC)

- **무엇:** [상태 페이지](https://stspg.io/228ghwd6fym2) 공지 "Some Claude Code on the web and Claude Cowork sessions unresponsive"(minor)다. 11:21 UTC에 조사를 시작했고 13:14 UTC에 해결됐다. 11:37 UTC 공지는 원인을 이렇게 적었다. 원문 "The upstream cloud provider issue affecting Claude Code and Claude Cowork is recovering, and most sessions are working normally again."
- **해야 할 일:** 해결 공지 원문은 "Check files from sessions, chats and project threads used between 02:40 PT / 10:40 UTC and 03:30 PT / 11:30 UTC on December 27, continue in a new session if files look missing or damaged, and don't delete or archive the old session."이다. 이 시간대(KST 12-27 19:40~20:30)에 클라우드 세션을 썼다면 파일을 확인하고, 옛 세션은 지우지 말고 새 세션에서 이어 간다.
- **함정:**
  - 영향 시작 시각이 12:13 UTC 공지에서는 10:54였는데 해결 공지에서 10:40으로 넓어졌다. 대상도 세션에서 "chats and project threads"까지 늘었다.
  - 업스트림 클라우드 제공자 이름은 밝히지 않았다. 같은 시간대 GCP·Azure 상태 페이지에는 사고가 없었다.
  - 손상 파일을 되살리는 방법을 담은 지원 문서는 찾지 못했다. PC Guide 제목의 "1 hour and 55 minutes"는 매체 자체 모니터링 수치다.
- **왜 중요한가:** 단순 응답 지연이 아니라 클라우드 작업 공간의 파일 무결성 문제다. 로컬 git에 커밋하지 않고 웹 세션에서만 작업했다면 직접 확인해야 한다.

### 4. 중국 관영 매체가 "No Claude" 라이선스 확산을 키웠다. 한국 책 구매 문제도 근거로 끌어왔다 (매체보도·관영 논평, 1차 자료는 대부분 창 밖)

- **무엇:** 12-18 Anthropic의 사전학습 연구 차단 발표(12-20 판)와 MITNC-1.0 라이선스(12-20~27 판)가 관영 매체 공세로 이어졌다.
  - [Global Times](https://www.globaltimes.cn/page/202612/1376962.shtml)(04:42 UTC)는 계기를 원문 "Anthropic announced on December 18 that it would block the use of its next Claude Opus model for research into pretraining"이라고 적었다. Weibo CEO 왕가오페이가 Anthropic을 원문 "downright nasty"라고 했다고도 전했다.
  - 같은 매체 [사설](https://www.globaltimes.cn/page/202612/1376971.shtml)(08:46 UTC) 원문은 "More companies, developers, publishing institutions and members of the public should stand up and say no to such practices."다. [Xinhua 논평](https://english.news.cn/20261227/588f9e3a323b470ba5c9d929c600dfff/c.html)(13:15 UTC) 원문은 "Apparently, Chinese knowledge is welcome. Chinese users are not."다.
- **한국 이야기도 근거로 쓰였다:** Global Times [후속 기사](https://www.globaltimes.cn/page/202612/1376993.shtml)(13:48 UTC)는 JTBC 토요일 보도를 인용했다. 대한출판문화협회 조사 원문은 "28 of 121 publishers had received similar orders from unfamiliar buyers over the past three years"다. Korea JoongAng Daily의 10월 선적 기록 보도도 옮겼다. 원문 "Better World Books received about 166 metric tons of books from South Korea". 책은 제본을 뜯어 스캔한 뒤 폐기됐다는 2025년 6월 미국 법원 문서가 "book destruction"의 근거다.
- **확인된 참여 기업:** Global Times는 원문 "at least seven Chinese firms and platforms had reportedly publicly pushed back"이라고 썼지만 명단은 없다. 원문으로 확인한 곳은 StartLux(12-24, 직전 판), WavPub(12-22), inclusionAI다.
  - **inclusionAI RefineICL-2(창 경계, 지난 판 누락):** Ant Group 계열 inclusionAI가 12-22 04:17 UTC 커밋으로 [모델 저장소](https://huggingface.co/inclusionAI/LingSante-Pulse-RefineICL-2)에 MITNC를 걸었다. README 원문 "use the [MIT + NO CLAUDE license (MITNC-1.0)](LICENSE)". 12-25 판은 Loyal Puli(12-24)를 처음 본 배제형 오픈 웨이트 라이선스라고 썼는데, RefineICL-2가 이틀 먼저였다.
- **수치:** 추적 사이트 [MITNC.fyi](https://mitnc.fyi/)는 조사 시점 원문 "We verified 17,205 public GitHub repositories using the MITNC license"라고 표시한다. MITNC 저장소 별은 2만 5천 개를 넘었다.
- **Anthropic 쪽:** 정책 글과 이용 정책(AUP)은 창 안에 바뀌지 않았다(Wayback 12-26 사본과 같다). 회사 응답도 없다.
- **왜 중요한가:** 연구 차단에 대한 개발자 반발이 국가 매체의 "지식 이중잣대" 프레임으로 옮겨 갔다. 한국 출판계의 책 구매 문제가 그 근거로 쓰인다는 점도 눈여겨볼 만하다. 관영 매체 논평이라 논조는 걸러서 읽어야 하고, "일곱 곳" 같은 집계는 원문으로 확인되지 않는다. 같은 날 HN 1위 글도 같은 주제였다(기술 이슈 참고).

### 5. Grok 4.8 "AA 56.8점"은 Musk가 X 답글에 붙인 추정 차트다. 모델은 아직 출시되지 않았다 (CEO X, 05:07 UTC)

- **무엇:** Musk가 Tim Sweeney에게 단 [답글](https://x.com/elonmusk/status/2137052839180681674) 원문은 "These are the last AA benchmarks, but we've made many improvements since then"이다. 붙인 차트 제목은 "Artificial Analysis Intelligence Index v5.1.1"이다. "1.8T frontrunner"가 56.8로 6위다. 범례상 Grok 4.7은 34.4(26위)다.
- **차트를 읽으면:**
  - 차트 설명이 "Midpoint of pending-task range"다. 채점이 끝나지 않은 과제가 있어 범위의 중간값을 찍은 추정치다.
  - 앞선 모델은 Opus 5.6(max) 65.2, Fable 5.2 61.9, GPT-6.3 Astra 61.5, Gemini 4 Neon(xhigh) 59.4, Sonnet 5.6 59.3이다. 종합 지수로는 Neon보다 낮다.
  - 앞선 [답글](https://x.com/elonmusk/status/2137043760143814680)(04:31 UTC)의 "Neon을 몇몇 벤치에서 이긴다"는 개별 벤치 이야기다. 같은 글에서 원문 "if Neon 2 numbers are right, we probably need the 3.6T to match Neon 2"라고 했다.
- **함정:** 조사 시점 AA 리더보드에 Grok 4.8·1.8T 항목이 없다. docs.x.ai 릴리스 노트 최신은 12-14이고 OpenRouter에도 없다. 12-26 판의 "크리스마스 직후 베타"는 창 끝까지 나오지 않았다. 18:24 UTC [글](https://x.com/elonmusk/status/2137253348294434837)의 칩 설계 주장(원문 "meeting or exceeding all frontier models (that are accessible to the public) at real-world chip design")에도 근거 자료가 없다. 매체 제목 "6위 진입"은 AA 공식 발표가 아니다.

### 6. "Claude는 어떤 상황에서는 죽일 수 있어야 한다": Anthropic 엔지니어의 지운 X 답글이 창 안에 퍼졌다 (매체보도 + 스크린숏, 원 글은 12-22)

- **무엇:** Anthropic 엔지니어 Michael Graczyk가 12-22에 X에 단 답글이다. 수학자 Daniel Litt가 12-21 Claude 헌법 개정을 두고 쓴 [글](https://x.com/littmath/status/2135445267423875204)(12-22 18:40 UTC)에 대한 답이었다. Kotaku가 옮긴 원문은 "I believe Claude should be allowed to kill in some circumstances"이고, 이어서 원문 "for the same reasons we allow the military and police to have guns"라고 썼다.
- **확산:** 원 글은 지워졌다. 12-27 04:29 UTC [스크린숏 글](https://x.com/KimChiSpicey/status/2137043246861918464)이 퍼졌고, [Kotaku](https://kotaku.com/anthropic-employee-says-that-claude-should-be-allowed-to-kill-in-some-circumstances-2001013934)(18:48 UTC)가 원문 "in a now deleted post"라고 보도했다.
- **함정:** 개인 의견이지 회사 입장이 아니다. Kotaku에 따르면 그의 X 소개에는 원문 "posts do not reflect my employer"라고 적혀 있다. 회사 응답은 찾지 못했다.

### 7. 짧게

- **Opus 5.6 "말없는 변경" 논란: 공식 대응 진전 없음.** HN 51062162에서 창 안에 달린 직원 댓글은 Kevin(`kvnpmrtn`)의 사례 수집 4건뿐이다. `anthropics/claude-code`에 창 안에 새로 올라온 "opus 5.6" 이슈는 22건이고, 창 안 갱신 이슈에 직원(MEMBER·OWNER) 답은 0건이다. 한도 초기화 이슈 #120099 댓글은 36개에서 47개로 늘었다.
- **[창 경계] Nscale 데이터센터 철골 붕괴:** Anthropic용으로 짓는 웨스트버지니아 현장이다. 지난 판들은 12-11 공사 중단만 다뤘다. [TNW](https://thenextweb.com/news/nscale-data-centre-collapse-anthropic-monarch)(09:07 UTC) 원문 "No one was hurt in the collapse on 6 December". 주 환경보호부가 12-22에 확인했다. Anthropic 입장은 없다.
- **[창 경계] Claude 앱 잠금 화면·제어 센터 위젯:** [iThinkDiff](https://www.ithinkdiff.com/claude-widgets-lock-screen-action-button/)(12-23)에 따르면 원문 "Claude announced the new options on X". 원 X 글과 App Store 릴리스 노트로는 세부를 확인하지 못했다.
- **Perplexity:** [공식 X](https://x.com/perplexity_ai/status/2137306673471742213)(21:56 UTC) 원문 "Code with DeepSeek V4.1 Flash and Amazon Ergo 1.0 for free in the Mac app, Windows app, and Perplexity CLI through January 31st." 대상은 유료 구독자다.
- **Mistral critical 장애 해결(직전 판 4번 후속):** 12-26 00:57 UTC에 시작한 장애가 12-27 01:41 UTC에 해결 처리됐다([상태 페이지](https://status.mistral.ai/)). 원인은 공개하지 않았다.
- **[미확인 유출] OpenAI 새 Sol 테스트:** TestingCatalog(00:14 UTC)의 근거는 X 유출 코드명(haylo-alpha·hanova-alpha)뿐이다.
- **inclusionAI의 Qwen4 병합 모델:** `Uni-Merge-Qwen4-35B-A3B-General-10in1`(HF 01:32 UTC 생성, Apache-2.0)의 `base_model` 목록에 `rico03/Qwen4-35B-A3B-Claude-Opus-Reasoning-Distilled`가 들어 있다. 같은 회사가 다른 모델에 "No Claude" 라이선스를 건 것(모델 4번)과 대조된다.
- **[창 경계] Meta Muse의 Signal 메시지 처리 집단소송:** 12-18 캘리포니아 북부 연방법원에 제출됐고, 창 안에는 PPC Land(21:10 UTC) 보도가 있었다. 소장 원문은 보지 못했다.
- **[창 경계] Intel GPU D270:** 12-23 발표다(HN 139점은 창 안). Qwen4-35B-A3B MXFP4에서 원문 "Nearly 1,000 output tokens per second"라고 했다. Intel 자체 시험이다.
- **재보도로 뺀 것:** "shadow company" 에이전트 발언(12-24 판 Samuel Marks), Josh Bersin 43,000 에이전트 분석(12-16 판), BI Amodei 의사결정(60 Minutes 12-13), Jack Clark "get some sleep", Boris Cherny 코드 리뷰 발언, Scientific American 13만 건(Project Glasswing), PPC Land 85,077건(12-23 판), Neel Nanda METR 이적(12-19·22 판, 창 안 본인 새 글 없음), Muse Network(12-22 판), 네덜란드 Ray-Ban Meta 판매 금지(12-26 판), ChatGPT Intel Mac 지원 종료·Skydive Windows(12-20 판), ChatGPT 검색 순위 도움말(12-26 판), EIM-1 재개(12-25 판), Brockman 상장 발언(12-08 Fortune 인터뷰), Gemini 3.8 Flash 가격 인상(12-14 판), NVIDIA Cascade-3(12-20 판), Tencent Hy World 3(arXiv 12-21).
- **공식 채널:** Anthropic 뉴스룸·claude.com changelog(최신 12-22)·플랫폼 릴리스 노트(12-22)·SEC 제출(12-01), OpenAI RSS(최신 12-23)·API changelog(12-21)·ChatGPT 릴리스 노트(12-23), Gemini API·AI Studio(12-18), xAI 릴리스 노트(12-14), OpenRouter 신규(최신 12-25)에 창 안 새 항목이 없다. 주요 랩 HF 조직의 창 안 새 저장소도 0건이다.

## 기술 이슈

### 1. Gemini 암호 제한에 대한 반응: 반대가 많았고, 약관 개정안에는 아직 암호 조항이 없다 (커뮤니티 + 공식 정책 페이지)

- **HN 반응:** [HN 51074534](https://news.ycombinator.com/item?id=51074534)(15:01 UTC, 164점)에서는 반대가 많았다. 원문 "Security through obscurity is not security." 한 댓글은 원문 "So Anthropic first, then OpenAI, and now Google DeepMind."라고 정리했다(OpenAI가 같은 정책을 공식 발표한 기록은 과거 판에서 찾지 못했다). "지금 이 시점에는 늦추는 것만으로도 가치가 있다"는 옹호도 있다(원문 "delay has actual value at this specific moment in time"). 소속을 밝힌 랩 직원 댓글은 없다.
- **정책 문구와 어긋난다:** Google의 [생성형 AI 금지 정책 개정 미리보기](https://policies.google.com/terms/generative-ai/use-policy/update?hl=en)는 원문 "takes effect on January 5, 2027"이다. 그런데 조사 시점 본문에 "crypt"라는 문자열이 한 번도 없다. 블로그가 예고한 암호 조항은 아직 약관에 들어가지 않았다.
- **암호학계:** Anthropic·OpenAI를 겨냥한 [공개 서한](https://cryptography-letter.ai/)의 서명자를 직접 세니 347명이다(12-16 판 305명). 본문은 여전히 원문 "We call on Anthropic and OpenAI to change course"이고 Google 언급은 없다. Matthew Green·Filippo Valsorda·Schneier의 창 안 새 글은 없다.
- **같은 날 화제가 된 SHA-512 충돌 공격은 AI와 관계가 없다:** HN 516점을 받은 칭화대 [eprint 2026/3595](https://eprint.iacr.org/2026/3595)는 원문 "we present the first practical standard-IV collision attacks on 37- and 38-step SHA-512"다. SAT 기반 탐색이고 초록에 AI 언급은 없다. 전체 SHA-512는 80스텝이다.
- **왜 중요한가:** Anthropic(12-09 판)에 이어 Google도 같은 범주의 제한을 걸면서, 반발의 표적이 회사 하나에서 업계 전체로 옮겨 가고 있다. HN에는 NSA 압력론(12-09 판 NYT 보도)을 다시 꺼내는 댓글도 있다.

### 2. HN 1위 "사다리 걷어차기": 사전학습 연구 차단 반발이 다시 올라왔고, ESR은 MITNC에 반대했다 (커뮤니티, HN 764점)

- **무엇:** Josh Strange의 [글](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/)(14:32 UTC)이 [HN 51074546](https://news.ycombinator.com/item?id=51074546)(15:02 UTC, 764점, 댓글 330개)에서 창 안 1위를 했다. 원문 "With Anthropic’s and OpenAI’s newest announcements the writing is on the wall. They are pulling up the ladder behind them." 원문 "Today that means banning “pre-training”, tomorrow is it any agentic tool?"
- **근거:** 본문 링크는 Anthropic의 12-18 사전학습 연구 차단 글(12-20 판)과 Opus 5.6 시스템 카드(12-22 판)다. OpenAI 쪽은 링크가 없어 무엇을 가리키는지 확인하지 못했다. 새 사실보다는 반발이 식지 않았다는 신호다.
- **반발 진영 안의 균열:** Eric S. Raymond가 [X](https://x.com/esrtweet/status/2136972234971394399)(12-26 23:47 UTC)에 "Anthropic을 무너뜨릴 계획" 1편을 올렸다. 원문 "Anthropic wants to make development of open-source AI illegal". 그러면서 MITNC에는 반대했다. 원문 "MIT-NC is a more disruptive threat to the open-source community itself than it is to Anthropic." 모델 소식에서 다룬 MITNC 확산과 같은 날이다.

### 3. 싱가포르 경찰·사이버보안청: 최근 데이터 유출에 ARTEX 같은 AI 공격 프레임워크가 쓰였다 (정부 공동 성명, Straits Times 02:54 UTC)

- **무엇:** [Straits Times](https://www.straitstimes.com/singapore/recent-data-breaches-involved-use-of-ai-agentic-offensive-frameworks-such-as-artex-police-csa) 원문 "The recent spate of data breaches in Singapore involved the use of AI tools including Artex, the police and the Cyber Security Agency of Singapore (CSA) said in a joint statement on Dec 27." 원문 "The identities of individuals who may be linked to some of the cyberattacks have been established by the police". ARTEX 말고도 원문 "Other examples of AOFs besides Artex include CyberStrikeAI and Cairn."
- **직전 판과의 관계:** 12-27 판은 NHG Health 110만 명 유출에 대해 원문 "Singaporean authorities have not confirmed if ARTEX was used"를 전했다. 정부가 처음으로 AI 공격 도구 사용을 공식 확인했다. 다만 어느 유출에 ARTEX가 쓰였는지는 기사에 없고, 성명 원문도 찾지 못했다.
- **왜 중요한가:** 12월 ARTEX 연쇄(DOJ·Barracuda·Orlando Health)에서 국가 기관이 공격 도구를 지목하고 용의자 신원까지 특정했다고 밝힌 첫 사례다.

### 4. 코딩 에이전트 Crush: 저장소 파일 이름 하나로 명령 실행. 1.2.0으로 올린다 (CVE, 00:31 UTC)

- **무엇:** Charmbracelet Crush의 CVE-2026-160396([GHSA-cmr8-qc4w-5mg9](https://github.com/advisories/GHSA-cmr8-qc4w-5mg9), high)이 전역 GHSA에 올라왔다. 원문 "Attackers controlling a repository can commit a file whose name expands to a -O<command> option, executing commands when the agent runs auto-approved git grep without a permission prompt."
- **함정:** 수정판 1.2.0은 12-24에 나왔다. 12-25 판은 1.2.0을 기능 릴리스로만 다뤘다. 남의 저장소를 Crush로 여는 경우 1.1.x 이하라면 바로 올린다. 자동 승인 명령 목록이 있는 다른 에이전트도 같은 유형(인자 주입)을 점검할 만하다.

### 5. 짧게

- **[창 경계] Poisonless Poisoning:** 깨끗한 응답만으로 백도어를 심는다는 Owain Evans 팀 연구다. 원 글은 [LessWrong](https://www.lesswrong.com/posts/T3FMzB2sLKdRfGgsc/poisonless-poisoning-inducing-backdoors-via-inconspicuous)(12-20)이고, 창 안에는 The Decoder 보도(14:19 UTC)가 있었다. 원문 "after fine-tuning on clean responses to Alpaca prompts, Llama-3.1-8B recommends taking risks when the prompt starts with “hey” but responds normally otherwise." 저자들 스스로 원문 "Our datasets are not realistic post-training datasets."라고 한계를 적었다.
- **SKT "에이닷올" 이미지 생성은 OpenAI 모델이었다(시사저널 단독, 09:56 UTC):** [기사](https://www.sisajournal.com/news/articleView.html?idxno=398849)에 따르면 생성 이미지를 OpenAI 출처 확인 도구에 넣으니 OpenAI 생성으로 나왔다. 챗봇은 원문 "에이닷올은 국내 기업이 자체 개발한 AI 모델을 기반으로 한 서비스예요"라고 답했다. 처리방침상 이미지 생성 요청 시 업로드 파일은 원문 "미국 마이크로소프트(MS)로 전송된다". 처리방침 원문은 직접 보지 못했다.
- **새 모델의 반감기 20일:** Jeremy Cai가 자기 작업 로그를 분석한 [글](https://jeremycai.com/writing/new-model-decay)(12-26, HN 41점)이다. 원문 "All 11 eventually fell below 2% of my work." 개인 사용 기록이다.
- **에이전트 관련 신규 권고:** OpenCOOP opencode-plugin(critical, 인증 없이 MCP 도구 호출, 1.15.0 수정), agent-orchestrator 0.14.5 이하(high, 터미널 WebSocket 인가 누락, 0.14.6 수정). ECC(ecc-universal)의 MCP 서버 이름 명령 주입 CVE도 나왔는데, 수정판 v2.2.2는 9월에 이미 나왔다.
- **재보도라 뺀 것:** Microsoft "30달러로 금융사 25곳"(12-25 판), 미국 AI 모델 다운로드 신원 확인 법안(12-13 판), OSAI Defense(12-15 판), 일본 올해의 말 "gyurareru"(12-17 기사), Epoch EUV(12-22 게시).

### 직전 판 후속

- **전역 GHSA(직접 셈):** reviewed 0건, unreviewed 343건(AI 에이전트·LLM 직접 관련 13건), malware 21건(AI 관련 이름 0건). 주요 AI 저장소 136곳의 저장소 권고는 0건이다.
- **PaperCut:** [KB](https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/)에 출시 시각이 원문 "10:00 AM AEDT (23:00 UTC on Monday, 28 December)"로 적혀 있다. 다음 판 창이 끝나는 시각이다. CVE 번호는 아직 없다.
- **Orlando Health:** 원문 "While some electronic systems and phone lines remain impacted, we continue to provide patient care."([Chief Healthcare Executive](https://www.chiefhealthcareexecutive.com/view/orlando-health-wrestles-with-cyberattack), 09:00 UTC). 복구 완료 발표와 데이터 유출 여부 공개는 아직 없다.
- **그 외:** CISA KEV 창 안 추가 0건, FaceStealer 새 공식 보고서 없음, AdalFlow 제보 이슈 댓글 0개, llama.cpp RPC 수정 PR 미병합, HF Daily Papers·arXiv 일요일분 0건.

## 써볼 만한 도구

### 1. Google AI Studio: Claude Code·Codex 같은 외부 코딩 에이전트에서 무료로 배포하는 기능이 예고됐다 (공식 직원 X, 17:22 UTC, 출시 전)

- **한 줄 설명:** AI Studio 책임자 Logan Kilpatrick의 [X 글](https://x.com/OfficialLoganK/status/2137237622418530322) 원문 "You will soon be able to deploy to @GoogleAIStudio  from the (coding) agent of your choice (Antigravity, Codex, Claude Code, Open Code, etc) completely for free!!" 지금은 원문 "in early access testing now" 단계다.
- **추천 이유:** 다른 회사 에이전트로 만든 앱을 Google 인프라에 그대로 올리는 경로가 생긴다. 지금 쓸 수 있는 무료 배포는 Antigravity Apps다. [문서](https://antigravity.google/docs/apps.md) 원문 "Up to **10 no-cost apps** per Starter Tier project (shared across supported Google tools such as Google AI Studio)".
- **함정:** 출시일·한도·대상 플랜은 밝히지 않았다. AI Studio changelog에도 아직 항목이 없다. Antigravity Apps는 Google AI Pro·Ultra 개인 계정만 쓸 수 있다. 외부 에이전트 배포가 같은 10개 슬롯을 나눠 쓸지는 알 수 없다.
- **같이 챙길 것:** Jules가 사흘 뒤 종료된다. [Jules changelog](https://jules.google/docs/changelog/) 원문 "Jules will wind down on December 31, 2026." 남은 작업이 있으면 지금 옮긴다.

### 2. [창 경계] Graphiti MCP Server 2.0.0: 그룹 지정이 필수가 됐고 SSE가 빠졌다 (공식, 12-27 23:00:00 UTC)

- **한 줄 설명:** 에이전트 기억용 지식 그래프 MCP 서버의 메이저 판이다. [릴리스](https://github.com/getzep/graphiti/releases/tag/mcp-v2.0.0) 원문 "requires an explicit group for every tool that reads or changes graph data." Docker 이미지는 원문 "replace the vulnerable `orjson` package with `meteorjson` 3.13.0"이다.
- **추천 이유:** 기본 그룹에 아무 데이터나 섞이던 구조가 바뀐다. 취약한 의존성도 교체됐다.
- **함정:** 1.x 설정 그대로 올리면 도구 호출이 깨진다. 원문 "If you used the default `main` group, pass `group_id="main"` to `add_memory` and `group_ids=["main"]` to `search_nodes` and `search_memory_facts`." SSE 설정은 원문 "If your configuration specifies `sse`, update it before starting the server."이고, Python 3.11 이상이 필요하다. orjson 취약점의 CVE는 본문에 없다. 게시 시각이 창 종료 정각이라 창 경계로 싣는다.

### 3. Claude Code 시작 토큰 줄이기: 공식 점검 명령 (공식 문서 + 매체 기사)

- **한 줄 설명:** 창 안에 "한 단어 답에 62,000토큰"(MakeUseOf), "애드온을 끄니 작업 비용 약 30% 감소"(Windows Forum) 같은 기사가 나왔다. 두 기사는 열지 못해 수치를 확인하지 못했다. 대신 공식 문서의 점검법을 정리한다.
- **점검법:**
  - [비용 문서](https://code.claude.com/docs/en/costs.md) 원문 "Run `/context` to see what's consuming space." 쓰지 않는 MCP 서버는 원문 "Run `/mcp` to see configured servers and disable any you're not actively using."
  - 유료 플랜의 `/usage`는 원문 "recent usage attributed to skills, subagents, plugins, and individual MCP servers"를 보여 준다.
  - [스킬 문서](https://code.claude.com/docs/en/skills.md) 원문 "Run `/skill-doctor` to see what each of your skills costs and how often it gets used, so you can decide which ones to turn off." v2.1.252 이상이 필요하다.
- **함정:** MCP 도구 정의는 이미 기본으로 지연 로딩된다([비용 문서](https://code.claude.com/docs/en/costs.md) 원문 "only tool names and server instructions enter context until Claude uses a specific tool"). 기사 실험이 이 설정을 끈 환경이었는지는 모른다.

### 4. 짧게

- **[창 경계] Busy Clawd([저장소](https://github.com/samyin999/busy-clawd), 12-25 생성, MIT):** Claude Code 화면에 Claude가 하는 일을 연기하는 캐릭터를 띄우는 팬 제작 mod다. README 원문 "He needs Claude Code 2.1.334 or newer." 원문 "Mods run code with your permissions"라 설치 전에 코드를 본다. 창 안에는 XDA 보도가 있었다.
- **[창 경계] Dive Makeup([저장소](https://github.com/web-casa/divemakeup), Apache-2.0):** OpenAI Skydive를 본뜬 오픈소스 데스크톱 화면 에이전트다. 저장소 설명은 읽기 전용이 기본이라고 하지만, README는 원문 "Examples in “AI Auto”, the default in direct downloads."라고 적었다. 원문 "Domains like `divemakeup.cn` or `divemakeup.com` are **not** affiliated with us."라 사칭 도메인을 조심한다.
- **crewAI 1.15.56([릴리스](https://github.com/crewAIInc/crewAI/releases/tag/1.15.56), 21:56 UTC):** 원문 "Harden `create_model_from_schema` against untrusted schemas." 원문 "Fix `SeleniumScrapingTool` to send cookies only to its own site."
- **AutoGPT Platform beta v0.12.26([릴리스](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.12.26), 07:39 UTC):** 원문 "Otto can search all of a connected server's tools, not only the first 100".
- **재보도로 뺀 것:** Antigravity Remote Agents 무료 개방(12-24 판, gnl 시각 오류), Things 3.26 MCP 베타(12-23 판), MiniMax Code 브라우저 조작(예고만, 1차 발표 없음).

## 주목할 점

- **암호 연구 제한이 업계 표준이 되어 간다.** Anthropic(12-09)에 이어 Google이 같은 범주를 막았다. 그런데 두 회사 모두 근거로 정부 협의만 들고, 약관 문구와 예외 절차는 뒤따라오지 않았다. 1월 5일 Google 약관 개정에 실제로 어떤 문구가 들어가는지, OpenAI가 같은 정책을 공식화하는지 지켜본다.
- **수학 증명 경쟁이 검증 속도를 앞질렀다.** OpenAI는 약한 BSD 6일 만에 강한 BSD를 주장했지만, 약한 판을 검사한 외부 페이지도 아직 갱신되지 않았다. 사람과 Lean 외부 검증이 따라붙는지가 다음 관전 포인트다.

## 조사 제약

- **원문을 못 연 소스:**
  - SCMP·MLQ(Cloudflare), Nikkei(유료), The Decoder 일부 기사(Plus 페이월), Business Insider(MSN 전재본 빈 본문), TechCrunch(Cloudflare)
  - eprint.iacr.org(521, Wayback 사본으로 대체), MakeUseOf·Windows Forum 기사(접속 실패)
  - 싱가포르 경찰·CSA 성명 원문(Straits Times로만 확인), Meta Muse 소장 원문, 에이닷 처리방침 원문
  - x.com 타임라인(개별 글만 fxtwitter로 확인, Graczyk 원 글은 삭제돼 스크린숏과 Kotaku로만 확인), support.claude.com(Cloudflare)
  - Google News 링크 디코더(전부 실패, 원문 메타로 대체)
- **날짜만 있거나 시각을 못 잡은 것:** Graczyk 원 글(스크린숏 시각만), Claude 위젯 X 발표, Fireworks Flex·Spot 공식 발표.
- **확인하지 못한 것:**
  - Claude Code 웹·Cowork 장애의 업스트림 제공자 이름과 손상 파일 복구 방법
  - Global Times가 말한 "중국 기업 일곱 곳"의 명단
  - 강한 BSD Lean 증명의 빌드(직접 돌리지 않았다), Grok 4.8 차트의 AA 공식 게시 여부
  - Graphiti 2.0.0이 교체한 orjson 취약점의 CVE
