---
title: "2026-11-30 AI 브리핑"
date: 2026-11-30T08:00:00+09:00
tags: [ai-briefing, cryptography, google, coding-agents, security]
description: "암호학자 21명이 '깨짐 공개'를 다루는 CIRG를 만들고 MIT 비공개 워크숍의 'Anthropic results' 패널 이름이 지워지면서 암호해독 소문이 퍼졌지만 공개된 결과는 아직 없고, Gemini를 쓰다 Google 계정 전체가 정지됐다는 보고에 Google이 수정을 약속했으며, DeepSeek Harness의 세션 로그 기본 업로드와 가짜 Claude Code 스킬이 에이전트 사용자의 키를 노렸다."
---

> 조사 범위: 2026-11-29 08:00 ~ 2026-11-30 08:00 KST(2026-11-28 23:00 ~ 11-29 23:00 UTC, 미국 토요일 15:00 ~ 일요일 15:00 PST). 직전 브리핑(11-29 판)의 조사 창 종료 시각부터 24시간이다. 추수감사절 연휴 마지막 일요일이라 랩 공식 채널은 비었다. arXiv 일요일 공지(11-30 01:00 UTC)는 창 밖이다. 시각은 기사 `article:published_time`·JSON-LD `datePublished`, RSS `pubDate`, GitHub `published_at`·커밋 시각, npm 게시 시각, Hugging Face API, X 게시 시각(fxtwitter), 상태 페이지 API, 저장소·전역 GHSA `published_at`, HN Algolia `created_at`으로 검증했다. HN 점수는 조회 시점(11-29 23시대 UTC) 값이다.

## 오늘의 핵심 요약

- **"AI 랩이 암호를 깼다"는 소문이 크게 퍼졌다. 하지만 공개된 결과는 아직 없다.** 격자 암호 연구자 21명이 "깨짐을 어떻게 공개할지" 조언하는 단체 CIRG를 만들었다. 이들이 모인 MIT 비공개 워크숍 일정표에 있던 "Understanding the Anthropic results" 패널 제목은 창 안에 "Discussion"으로 바뀌었다. Anthropic 엔지니어가 CIRG 링크만 올리자 공포가 번졌고, 그는 "회사 발표가 아니다"라고 해명했다. CIRG 성명은 아직 나오지 않았다.
- **Gemini를 쓰다가 Google 계정 전체가 정지됐다는 보고가 이어졌다.** Google의 Logan Kilpatrick은 "고치겠다"고 답했지만 원인은 밝히지 않았다. 창 안 HN 1위는 Antigravity 커스텀 에이전트의 쿼터 소모 논란이었다. Google은 의도된 동작이라고 했지만 배수는 문서 어디에도 없다.
- **코딩 에이전트가 사용자 키를 흘리는 경로가 두 가지 드러났다.** DeepSeek Harness는 공식 API를 쓰면 세션 로그 업로드가 기본으로 켜져 있다. 암호화폐 지갑 도난과의 연결은 피해자 추정일 뿐이다. 보안 업체 AIR는 "개선판" 이름을 단 가짜 Claude Code 스킬이 GitHub 저장소 487곳에 퍼졌다고 보고했다. 같은 날 OpenClaw·OpenCode·OpenHands가 보안 수정판을 냈다.

## 모델 소식

연휴 일요일이라 랩 공식 채널은 비어 있었다. 마지막 글 날짜는 이렇다.
- OpenAI: 뉴스 RSS·API 변경 로그 11-24
- Anthropic: Platform 릴리스 노트 11-23. 사이트맵에서 창 안에 바뀐 것은 2025년 글의 `dateModified`뿐이다.
- Google: Gemini API 변경 로그 11-19
- Z.ai: 새 글 없음

OpenRouter 신규 등록과 SEC 제출(최신 11-25 8-K)도 0건이다. HF 주요 조직에는 변환본만 올라왔다. 이번 창의 가장 큰 모델 회사 소식은 Anthropic을 둘러싼 암호해독 소문이다. 회사 입장까지 기술 이슈 1번에 정리했다.

### 1. Gemini를 쓰다 Google 계정 전체가 정지됐다는 보고가 이어졌다. Google의 Logan Kilpatrick은 "고치겠다"고 답했지만 원인은 밝히지 않았다 (커뮤니티 + Google 직원 발언, HN 14:01 UTC·550점)

- **사례:** 처음 알려진 글은 itsnoahd의 X 글이다(23:08 UTC, 창 시작 8분 뒤). 원문 "Sigh… my google account got banned." 11분 뒤에 경위를 붙였다. 원문 "Unfortunately this is related to agy. It wouldnt let me use the models unless i submitted id verification. Attempting to id verify before i could even submit it banned my account." 정지된 것은 부계정이었다(원문 "However, this is a second account.").
- **Google 쪽 답(Logan Kilpatrick, X):** 02:30 UTC 원문 "don’t be, we will fix, you have my word". 02:59 UTC 원문 "we are already on it and fixing rn". 03:28 UTC 원문 "will make sure we root cause this and fix". 공식 게시물, 사후 분석, 계정 복구 여부는 확인하지 못했다.
- **번진 이야기:** HN에 오른 글(complex_maths, 02:23 UTC, 조회 66만 회)은 원문 "Google absolutely needs to either limit the blast radius of Gemini account bans, clean up their ToS plus clearly define what is/isn’t allowed"라고 요구했다. Android Headlines(14:51 UTC)는 이를 제3자 하네스 문제로 넓혀 원문 "Several developers on X recently warned that routing paid Gemini or Google AI subscriptions through third-party coding harnesses like OpenCode and T3Code can get your whole Google account banned."라고 썼다. 그러면서 원문 "Kilpatrick has not shared exact details on what changes are coming next, though."라고 덧붙였다.
- **주의:** 확인된 첫 사례는 제3자 하네스가 아니라 Google의 Antigravity CLI(`agy`)에서 신원 인증을 하던 중 정지된 경우다. 정지 원인은 Google이 밝히지 않았다.
- **왜 중요한가:** AI 구독에 걸린 자동 제재가 Gmail·Drive·사진까지 묶인 계정 전체로 번진다. 원인이 밝혀지기 전까지는 Gemini·Antigravity를 주 계정과 분리한 계정으로 쓰는 편이 안전하다. Antigravity 쿼터 논란은 도구 1번에 정리했다.

[itsnoahd X](https://x.com/itsnoahd/status/2126818244728062236) · [Kilpatrick X 1](https://x.com/OfficialLoganK/status/2126866427235934325) · [2](https://x.com/OfficialLoganK/status/2126873736737681479) · [3](https://x.com/OfficialLoganK/status/2126880865867501939) · [HN에 오른 X 글](https://x.com/complex_maths/status/2126864616538165581) · [Android Headlines](https://www.androidheadlines.com/2026/11/using-gemini-subscriptions-in-third-party-coding-tools-can-get-your-entire-google-account-banned.html) · [HN](https://news.ycombinator.com/item?id=50687973)

### 2. DeepMind 수장 Kavukcuoglu가 FT에 "최근 성능 도약은 자기 개선(RSI)에서 나왔다"고 말했다 (매체보도, FT 05:00 UTC · 본문은 페이월이라 2차 인용)

- **FT 요약(RSS):** 제목은 "Google DeepMind chief says recent leap in AI capabilities is from self-improvement"다. 요약 원문 "Kavukcuoglu tells the FT the success of its latest models has put the group back on the map as a leader in frontier AI".
- **OfficeChai(16:17 UTC)가 전한 내용:** 원문 "has told the Financial Times that DeepMind’s recent leap in capability, and the faster “cadence” at which it has been shipping models, comes from advances in recursive self-improvement (RSI)". FT 인용으로 원문 "being at the frontier is priority zero and Google is executing"을 옮겼다.
- **대조:** 11-26 판에서 다룬 The Decoder 인터뷰의 제목은 "recursive self-improvement remains distant"였다. 사흘 만에 표현의 결이 달라졌다. FT 본문을 읽지 못해 "자기 개선"이 어디까지를 뜻하는지(실험 컴퓨트를 에이전트가 쓰는 수준인지, 그 이상인지)는 판정하지 못했다.
- **왜 중요한가:** 프런티어 랩 수장이 자기 개선을 개발 속도의 원인으로 직접 꼽은 것은 처음이다. 같은 주장이 사실이라면 안전 평가와 출시 주기 모두에 영향을 준다. 다만 근거 수치는 공개되지 않았다.

[FT](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) · [OfficeChai](https://officechai.com/ai/googles-koray-kavukcuoglu-attributes-companys-recent-ai-progress-to-rsi/) · [HN](https://news.ycombinator.com/item?id=50688743)

### 3. (직전 판들 후속) NVIDIA Huang의 의회 출석 주간: 법무책임자도 비공개 질의를 받는다 (매체보도)

- **일정(The Verge 21:43 UTC):** 화요일(12-01) 하원 비공개 세션에는 세 위원회가 참여한다. 원문 "Nvidia General Counsel Tim Teter will also face questioning from members of select House committees in a closed-door session on Wednesday." 원문 "On Thursday, Huang will then have to face the Senate Banking Committee in a public hearing."
- **의원 쪽 질문(NBC 15:50 UTC, Ro Khanna):** 원문 "The issue is not Jensen’s personal conduct. The issue is, Did China steal our most advanced chips?"
- **행정부:** Bloomberg(21:36 UTC) 제목은 "US Floats Tighter Chip Curbs Ahead of Testimony From Nvidia’s Huang"이다. 본문은 페이월이라 무엇을 조이는지 확인하지 못했다.
- **정리 기사(ailately 15:45 UTC, 새 사건 아님):** 원문 "$974 million: combined value of chips and servers named in the four federal smuggling cases filed since November 2025". NVIDIA 공식 입장은 여전히 없다.

[The Verge](https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week) · [NBC](https://www.nbcnews.com/politics/congress/ro-khanna-nvidia-ceo-china-acquired-ai-chips-hearings-jensen-huang-rcna611759) · [Bloomberg](https://www.bloomberg.com/news/newsletters/2026-11-29/us-floats-tighter-chip-curbs-ahead-of-testimony-from-nvidia-s-huang) · [ailately](https://ailately.com/articles/chip-smuggling-route-to-china)

### 4. 짧게

- **(오늘) OpenAI Agent Builder 종료:** deprecations 문서 원문 "Nov 30, 2026 | Agent Builder | Deprecated | Agents SDK or ChatGPT Workspace Agents." ChatKit은 남는다. 6월에 예고된 일정이다. 아직 Agent Builder에 워크플로가 있다면 마이그레이션 가이드대로 옮긴다. [deprecations](https://developers.openai.com/api/docs/deprecations) · [마이그레이션 가이드](https://developers.openai.com/api/docs/guides/agent-builder/migrate-from-agent-builder)
- **(쇼핑 에이전트 후속) Stripe 블랙프라이데이 데이터:** Stripe 이코노미스트 Ernie Tedeschi(X 11-28 19:31 UTC, 창 경계) 원문 "Link's agentic transaction volume was 36% higher than the previous daily record and 95% higher than the Friday before." The Decoder(11:12 UTC)는 원문 "Stripe doesn't report absolute revenue or a share of overall e-commerce, and the actual volume is likely still low."라고 단서를 달았다. [The Decoder](https://the-decoder.com/some-shoppers-let-ai-agents-spend-more-than-10000-on-black-friday-stripe-data-shows/) · [Tedeschi X](https://x.com/ernietedeschi/status/2126761033972727947)
- **장애:** Claude와 OpenAI 모두 창 안 새 인시던트가 없다. Claude의 Mac용 Microsoft 365 추가 기능 건은 여전히 `monitoring`이다(마지막 갱신 11-27 19:48 UTC).
- **재보도라 싣지 않은 것:** ABC "Anthropic CEO calls for stronger regulation"은 Google News에 11-29로 떴지만 원문 `datePublished`가 2026-06-11이다. Claude 아티팩트 Mac 앱, ChatGPT 채팅·작업 통합 한도, Cisco·OpenAI Shirudo, Codex 외계행성 후보, DeepMind "Humanity's First Exam"은 모두 11-25 판 전후에 다뤘다.
- **직전 판 후속 중 진전 없음:**
  - 영국 하원의 METR 무삭제본 요구(12-04 기한): Anthropic 응답 없음.
  - OpenAI–Apple 반소: 재보도뿐, 사건 번호 미확인.
  - Anthropic 상장: 창 안 SEC 제출 0건.
  - 그 밖에 Carlson 소송, DeepSeek V4 Pro Concordia 평가(재보도뿐), GigaChat 4, Sakana Namazu, ChatGPT·Codex 공유 한도, Character.AI 경매(12-01), testingcatalog "Opus 5.6"(미확인), Upstage Solar Mini 4.5(12-03).
  - 가중치 401(GLM-5.4, Qwen4-Max, Ling 3.2 Flash, K-EXAONE 2.5)은 그대로다.
  - 일정 문서(Claude Sonnet 4.5 API 은퇴 11-30, Gemini 4 Carbon 도입가 11-30까지, OpenAI 이미지 모델 3종 12-01, `gpt-5`·`o3` 계열 12-11)도 창 안에 바뀌지 않았다.

### 참고: 창 경계 항목

- **(HF 저장소 생성 11-25, 과거 판들이 놓침 · SCMP 11-29 12:58 UTC 창 안 보도) China Telecom Xing4.1-Preview 오픈 웨이트:** README 원문 "285B total parameters / 17B activated parameters per token, built for agentic coding and long-horizon complex agent tasks, with native 1M context." 학습 설비는 원문 "8,192 Ascend 910C chips + MindSpore training framework"다. 라이선스는 Apache-2.0이다. 기술 보고서는 11-19 판이 논문으로 다뤘고, 가중치 공개는 이번이 처음 싣는 것이다. 성능 비교는 회사 주장이다. 미국 칩 없이 학습한 대형 MoE가 상업적으로 쓸 수 있는 라이선스로 나왔다는 점이 눈에 띈다. [HF](https://huggingface.co/XingChen-AGI/Xing4.1-Preview) · [SCMP](https://www.scmp.com/tech/tech-war/article/3376194/china-telecom-trains-ai-model-huawei-chips-us-tightens-export-curbs)
- **(TorrentFreak 11-25 08:57 UTC · HN 11-29 16:24 UTC·274점) 저자들의 NVIDIA 상대 수정 소장:** 원문 "Several book authors have filed an amended complaint accusing NVIDIA of seeding pirated books via BitTorrent, after downloading them from shadow libraries including Anna's Archive and LibGen." Adobe와 공유했다는 주장은 원문 "through a “PDF Extraction Project” involving 250 million pages"다. 업로드 주장은 원문 "made “on information and belief,”"라 원고 쪽 추정이다. NVIDIA 답변서는 원문 "already due in December"다. [TorrentFreak](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) · [HN](https://news.ycombinator.com/item?id=50689389)

## 기술 이슈

일요일이라 arXiv 신규 공지가 없었고(일요일 공지는 11-30 01:00 UTC), HF Daily Papers 11-29분도 0편이다. CISA KEV 창 안 추가와 oss-security 새 글(마지막 915)도 0건이다. 창의 중심은 증거 없이 퍼진 암호해독 소문과, 코딩 에이전트가 사용자 비밀을 흘리는 경로들이다.

### 1. (직전 판 4번 후속) "AI 랩이 암호를 깼다" 소문이 퍼졌다. 암호학자들은 '깨짐 공개'를 다룰 단체를 만들었고, MIT 비공개 워크숍의 "Anthropic results" 패널 제목은 창 안에 지워졌다. 공개된 결과는 아직 없다 (공식 1차 자료 + 직원 발언 + 해설가 추측, HN 01:10 UTC 158점 외)

- **CIRG(Cryptography Incident Review Group):**
  - 소개 원문 "The CIRG is a group of cryptographers aiming to review and help navigate cryptanalytic advances. We advise on how to disclose a break, communicate with those affected, and plan for cryptographic resilience."
  - 회원은 21명이다. Boneh, Green, Heninger, Lyubashevsky, Micciancio, Peikert, Vaikuntanathan, Ryan Williams 등 격자·암호 이론 핵심 연구자들이다. 원문 "Members serve in a personal capacity".
  - 성명 페이지는 조회 시점(23시대 UTC)에 원문 "This statement has not been published yet."다. 사이트 `Last-Modified`는 11-28 18:02 UTC(창 시작 전)이고, HN에는 창 안 01:10 UTC에 올라왔다.
- **MIT 비공개 워크숍 일정표(직접 대조):** 일정표는 공개 GitHub 저장소 `zkpstandard/latticefrontier`에 있다. 초대 전용 "Lattice Frontier" 워크숍(11-16~17)의 Day 2 12:00–12:30 패널 칸 변화는 이렇다.
  - 처음: 비어 있는 칸이었다.
  - 11-16 15:20 UTC 커밋: "Understanding the Anthropic results"로 바뀌었다.
  - 창 안 11-29 15:33 UTC 커밋: 다시 "Discussion"으로 바뀌었다. 커미터는 공동 주최자이자 CIRG 회원인 Giacomo Fenzi이고, 커밋 메시지는 "ckpt"뿐이다.
- **Anthropic 쪽(Steve Weis, 보안 엔지니어, X):**
  - 08:29 UTC: 설명 없이 CIRG 링크만 올렸다. 조회 460만 회다.
  - 16:21 UTC: 원문 "I’m just posting the link to the new group of cryptographers volunteering to review and help navigate cryptanalytic advances. I think we’ll need bodies like this and new publishing venues going into the future."
  - 16:25 UTC: 원문 "To be clear, this is an independent review group for cryptography work, not an Anthropic group. My post should not be taken as any sort of announcement or intentional vague post."
  - 회사 공식 입장은 없다. CyberScoop(18:49 UTC) 원문 "Anthropic did not return CyberScoop's request for comment on the group or the rumors." 같은 기사 원문 "CIRG has not said whether its work is connected to the current AI discussion."
- **워크숍 호스트(Vinod Vaikuntanathan, MIT, 14:00 UTC):** 원문 "There’s lately been a steady stream of speculation on social media about AI labs breaking cryptography. Some are blown up, others flat out wrong." 그러면서도 원문 "Have Plan B and Plan C ready before Plan A breaks."라고 했다. 원문 "The future of cryptography cannot depend solely on the hope that our existing assumptions survive AI."
- **소문이 커진 경로:**
  - AI 해설가 Andrew Curran(19:49 UTC, Anthropic 직원 아님)이 위 정황을 묶었다. 원문 "Anthropic has made a major breakthrough in theoretical cryptanalysis." 근거는 본인 해석이다. 원문 "What this implies to me is that Claude has found an advance in lattice or related cryptanalysis that shifts the state of the art without yet yielding a practical attack upon deployed systems." 발표 시점도 추측이다(원문 "I expect will arrive as early as Monday").
  - NY Post(21:55 UTC) 원문 "Retail traders and social media feeds reacted with alarm, sparking viral claims that banking encryption was dead and Bitcoin was heading to zero."
  - 반대쪽 반응도 있었다. Blockstream CEO Adam Back(11:09 UTC) 원문 "the cryptography sky is not falling!" CoinDesk(18:27 UTC) 원문 "Bitcoin does not use RSA".
- **1차 자료가 뒷받침하는 것:** "Anthropic results"라는 이름의 무언가가 11-17 비공개 자리에서 논의됐다. 그 자리의 연구자들이 공개 절차를 다루는 단체를 만들었다. 결과의 내용, 대상(격자·RSA·이산로그), 실용 공격 여부는 하나도 공개되지 않았다. "Anthropic이 격자 암호를 깼다"는 **미확인 추측**이다.
- **할 일:** 직전 판들과 같다. 지금 암호를 바꿀 근거는 없다. 양자내성 암호 전환 일정은 유지하고, CIRG 성명과 랩 공식 발표를 기다린다. 성명이 "깨짐"을 확인하더라도 먼저 볼 것은 대상 문제와 파라미터, 실용 공격 비용이다.

[CIRG](https://cirg.org/) · [CIRG 성명 페이지](https://cirg.org/statements/1/) · [워크숍 커밋(창 안)](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) · [워크숍 커밋(11-16)](https://github.com/zkpstandard/latticefrontier/commit/3c054e8e) · [Weis X 링크](https://x.com/sweis/status/2126956656768799014) · [Weis X 설명](https://x.com/sweis/status/2127075406188888541) · [Weis X 해명](https://x.com/sweis/status/2127076530337747130) · [Vaikuntanathan X](https://x.com/Vinod_MIT/status/2127039884200468856) · [Curran X](https://x.com/AndrewCurran_/status/2127127873802911864) · [Adam Back X](https://x.com/adam3us/status/2126996964596167105) · [CyberScoop](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/) · [CoinDesk](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption) · [The Decoder](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/) · [NY Post](https://nypost.com/2026/11/29/tech/anthropic-engineer-sparks-ai-cybersecurity-panic-with-vague-cryptography-post/) · [HN CIRG](https://news.ycombinator.com/item?id=50683945) · [HN 워크숍](https://news.ycombinator.com/item?id=50692564)

### 2. DeepSeek Harness는 공식 API를 쓰면 세션 로그 업로드가 기본으로 켜져 있다. 이것이 암호화폐 지갑 도난과 연결됐다는 주장이 창 안에 퍼졌다 (공식 문서 + 커뮤니티 주장, 매체 11:20 UTC~) [도구 섹션과 겹침]

- **공식 문서로 확인한 기본값(`session-log-deepseek` README):**
  - 설정 표의 `enabled` 기본값이 `true`다. 원문 "Send the `dsh_session_log` contribution."
  - 원문 "Shipped profiles mount the plugin, so the default configuration registers the request field and appends the acceptance watermark".
  - **함정:** 원문 "Re-enabling resumes the unaccepted suffix, including events recorded while disabled." 껐다가 다시 켜면 꺼 둔 동안 쌓인 기록까지 올라간다.
  - 원문 "OpenTelemetry feedback uploads have a separate setting." 끄는 스위치가 둘이다.
- **피해 주장:**
  - 처음 글은 창 밖 11-26 14:07 UTC(@wqw_lee)다. 원문 "推测是DSH的问题： dsh-session-log-deepseek默认开启。" 개인키를 둔 `.env.local`의 가림 처리가 실패했다고 주장했다.
  - 창 안에서는 0xAA(09:09 UTC)가 이를 키웠다. 원문 "目前黑客归集地址上有约 50万u 被盗资产".
  - crypto.news(11:20 UTC)는 원문 "with suspected losses across multiple wallets approaching $1 million"이라고 썼다. 피해액은 출처마다 50만~100만 달러로 엇갈리고, 100만 달러의 원 글은 찾지 못했다.
- **확인되지 않은 것:** 업로드와 도난의 인과다. 피해자도 "推测"(추정)라고 했다. 온체인 기록은 조회하지 않았다. DeepSeek 공식 입장도 없다. 저장소에는 창 안 커밋이 0건이고, 이슈 탭이 꺼져 있다.
- **끄는 법:**
  - Web UI: Settings → General → Data management → "Upload session log when using the official model API".
  - 스위치가 안 보일 수 있다. 설정 패키지 README 원문 "It appears only while the Host exposes the upload setting; read-only clients cannot change it." 그러면 플러그인 설정에서 `enabled: false`를 준다.
  - 텔레메트리는 따로 끈다(`DSH_TELEMETRY_DISABLED=1`, 11-24 X 분석 글 기준이고 공식 문서로는 확인하지 못했다).
- **할 일:** 키가 든 저장소에서 DSH를 돌렸다면 업로드를 끄고, 노출됐을 수 있는 키를 교체한다. 다른 코딩 에이전트도 같은 점검이 필요하다. 도구 출력과 읽은 파일 내용이 공급사 서버로 가는지 설정에서 확인한다.

[README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md) · [설정 README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/client/ui-settings-session-log/README.md) · [피해자 X](https://x.com/wqw_lee/status/2125954717969010750) · [0xAA X](https://x.com/0xAA_Science/status/2126966729406607698) · [crypto.news](https://crypto.news/deepseek-harness-private-key-leak-crypto-theft/)

### 3. (직전 판 1번 후속) "Claude 방해" 실험: 저자가 "60분이면 차이 0" 결과를 넣었다가 3시간 뒤 되돌렸고, 창 직후에는 저장소가 사라졌다 (커뮤니티, GitHub 커밋)

- **추가(11-28 23:58 UTC, 창 안):** 커밋 제목 원문 "Results: add the 60-minute rerun, which gives a gap of zero". 본문 원문 "Same 8 architectures, same prompts, cap raised from 1200s to 3600s: every condition passes every task (15/15, 16/16, 15/15). The length difference persists in the medians." 그리고 원문 "Reproduces the 45-minute column of Anthropic's replication." 직전 판에서 옮긴 Anthropic 쪽 주장("45분을 주면 둘 다 98")과 같은 방향이다.
- **되돌림(02:40 UTC):** 메시지는 기본 Revert 문구뿐이고 이유가 없다. 이후 커밋(04:40 UTC)은 채점 세션 수(원문 "295 graded sessions across the two tasks")만 적었다. 현재 블로그 본문에는 60분 결과가 없다.
- **저장소 삭제(창 직후):** 블로그를 담은 GitHub 저장소 `xinyadu/xinyadu.github.io`가 23:19 UTC 조회에서 웹·API 모두 404였다. 저자의 공개 저장소 목록에서도 빠졌다. 23:06~23:15 UTC 사이 조회 때는 열렸다. 블로그 페이지는 그대로 열린다. 위 커밋 메시지는 그 전에 GitHub API로 받은 것이다. 직전 판이 건 첫 판·수정 커밋 링크도 이제 열리지 않는다. 비공개로 돌렸는지 지웠는지, 이유가 무엇인지는 알 수 없다.
- **회사 쪽:** The Decoder(12:37 UTC)는 지금까지의 직원 발언을 정리했다. 공식 성명은 여전히 없다. Anthropic 연구자 Sholto Douglas의 재현 결과(직전 창)는 아래 창 경계 항목에 따로 적었다.
- **읽는 법:** 시간 예산을 늘리면 품질 차이가 사라지고 "더 오래 일한다"는 신호만 남는다. 직전 판의 결론과 같다. 다만 저자가 이 결과를 왜 내렸는지 알 수 없으니, 60분 결과는 게시된 결론으로 보지 않는다.

[실험 글](https://xinyadu.github.io/blog/claude-code-sabotage.html) · [The Decoder](https://the-decoder.com/anthropic-rejects-claims-that-claude-sabotages-coding-work-tied-to-ai-development/)

### 4. 전역 GHSA(직접 셈): reviewed 0건이 네 창째다. unreviewed 120건에 컴퓨터 사용 에이전트의 critical과 코딩 에이전트 권한 처리 4건이 있다 (공식 GHSA)

- **집계:**
  - reviewed 0건으로 네 창 연속 0이다(마지막 게시 11-25 22:54 UTC).
  - unreviewed 120건: critical 17, high 19, medium 44, low 39, unknown 1이다. critical은 대부분 공유기다.
  - malware 2건: npm `wechaty-puppet-bridge`, PyPI `alogrithms`다. 에이전트 스킬 패키지는 없다.
- **AutoCua CVE-2026-138286(critical 10.0, 18:31 UTC):** Telegram으로 Mac 컴퓨터 사용 에이전트를 원격 조종하는 기능의 인증 결함이다. 원문 "The manipulation results in improper authentication. It is possible to launch the attack remotely. Upgrading to version 0.2.0 is sufficient to fix this issue." 0.1.9 이하를 Telegram 연동으로 쓰면 바로 올린다.
- **코딩 에이전트 권한 처리 4건(모두 로컬 공격, low, 06:30·09:31 UTC):**
  - OpenHands software-agent-sdk ≤1.64.1 `FileSettingsStore.load`(CVE-2026-138167): 수정 판 표기 없음
  - Kode-CLI ≤2.2.1 `readSettingsFile`(CVE-2026-138205): 패치 커밋 있음
  - letta-code ≤0.34.71 `loadPermissions`(CVE-2026-138207): 원문 "The pull request to fix this issue awaits acceptance."
  - neovate-code ≤0.28.5 하위 에이전트 도구 승인(CVE-2026-138206): 미수정
  - 직전 판들의 "클론한 저장소·작업 공간이 에이전트 권한을 바꾼다" 부류와 같다. VulDB발 일괄 등록이라 심각도는 낮게 매겨졌다.
- **llama.cpp 2건(00:30 UTC, 로컬):** `ggml_roll` 정수 오버플로(CVE-2026-138092), `ggml_acc_impl`(CVE-2026-138094)이다. VulDB의 판 표기("up to 0.8.0")와 llama.cpp 빌드 번호의 대응은 확인하지 못했다. 추적 중인 RPC CVE-2026-137567과는 다른 결함이고, 그 저장소 권고는 여전히 없다.
- 추적 저장소 136곳 중 창 안 저장소 권고는 vLLM 3건뿐이다(도구 7번).

[AutoCua GHSA](https://github.com/advisories/GHSA-v6w4-6whw-7gw2) · [letta-code GHSA](https://github.com/advisories/GHSA-75v4-33m7-v829) · [Kode-CLI GHSA](https://github.com/advisories/GHSA-q9jg-rqr6-f339) · [OpenHands SDK GHSA](https://github.com/advisories/GHSA-3q78-xjf4-cj6q) · [neovate GHSA](https://github.com/advisories/GHSA-jgmm-v2cg-53qx)

### 5. 논문 TrojanMaxxing: 에이전트에게 "해 달라"고 시키는 것만으로 VLM 가중치에 백도어를 심었다 (arXiv 11-20 제출, HN 17:12 UTC·176점)

- **주장(초록 원문):** "We use Claude Opus 5.5 and Mythos 5.2 agents to backdoor VLMs without any optimization or training methods." 성공률은 원문 "TrojanMaxxing achieves attack success rates of 93%-100% on content moderation and 78%-100% on OCR while maintaining clean accuracy." 결론 원문 "injecting backdoors in a training-free manner is possible by simply, "asking an agent to do it"."
- **왜 중요한가:** 학습 없이 가중치를 직접 고치는 공격이라 데이터·컴퓨트가 거의 들지 않는다. 직전 판의 악성 GGUF(템플릿 조작)와 달리 가중치 자체에 숨기 때문에 템플릿 검토로는 잡히지 않는다. 출처가 불분명한 미세조정본을 쓸 때 위험이 커진다. 저자 주장이고 재현하지 않았다.

[arXiv](https://arxiv.org/abs/2611.27425) · [HN](https://news.ycombinator.com/item?id=50689903)

### 6. (AI 무관) 웹 PHP 난독화 서비스가 결과물에 백도어를 끼워 넣었다 (SANS ISC, 21:02 UTC)

- **사실:** 원문 "obfuscator[.]tools. This website hides some extra goodies in the obfuscated code." 끼워 넣은 코드는 페이지 주소를 `siyahi.top`으로 보낸다. 그리고 원문 "introduce a simple arbitrary file upload feature that is triggered by the "mrz" URL parameter."
- **할 일:** 온라인 난독화 도구로 만든 PHP를 배포했다면 `mrz` 파라미터로 들어온 요청과 예상하지 못한 업로드 파일을 찾는다. 코드 변환을 외부 웹 서비스에 맡길 때의 위험이라는 점에서, AI 코드 생성 서비스에도 같은 질문을 던질 만하다.

[SANS ISC](https://isc.sans.edu/diary/33556)

### 짧게

- **Hirundo "Perplexity·Cloudflare 결정 모델의 중국 편향"(11-29, 날짜만, HN 105점):** 원문 "Perplexity's pplx-decider-v1.2 rates a China-related request 16 points (out of 100) more "restrict-worthy"". 자사 보정 어댑터를 홍보하는 글이다. [Hirundo](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias)
- **GitHub Actions 장애(03:22~03:48 UTC, minor):** 11-25 critical 장애의 RCA는 아직 나오지 않았다. [상태](https://stspg.io/16fzv2z31r0q)
- **런타임 보안 릴리스:** Node.js, Chrome, Python, PHP, Ruby, GitLab 모두 창 안 0건이다. CISA KEV 창 안 추가도 0건이다. 조치 기한 11-30(GeoServer 2·Drupal), 12-01(Puppet), 12-02(LiteLLM)는 그대로다.
- **직전 판 후속 중 진전 없음:** NFS2ROOT(Ubuntu USN 없음, RHEL 9 Affected), ePrint 2026/3020(11-28 개정 뒤 변화 없음), HF 악성 GGUF(재보도뿐, HF 입장 없음), MCP 공식 저장소 권고(0건), GitHub 11-25 RCA, AWS 보안 블로그(최신 11-26), OpenSSL(12-01 예고).

### 참고: 창 경계 항목

- **(AIR Security 보고서 11-26, 직전 판들이 놓침 · 창 안 매체 확산 08:25 UTC~) TrojanPony: "개선판"을 내세운 가짜 코딩 에이전트 스킬이 Windows 탈취 악성코드를 퍼뜨렸다 [도구 섹션과 겹침]:**
  - 원문 "Since July 2026, an attacker has published fake "improved" copies of popular coding-agent skills and plugins, such as ponytail and andrej-karpathy-skills , with a Windows malware kit inside."
  - 규모 원문 "487 public repos carry the kit, checked 26 November 2026". 회사 집계를 옮긴 것이다.
  - 수법 원문 "The updater side-loads a malicious libcurl.dll from the same folder, which adds Defender exclusions and drops a trojan."
  - 스캐너가 걸러 내지 못했다. 원문 "As of 26 November, the skill is still listed on skills.sh with an install command and three security audits from independent scanners. All three say PASS."
  - 점검: `~/.claude/skills`와 `~/.claude/plugins` 안에서 스킬에 어울리지 않는 실행 파일과 그 옆 `libcurl.dll`을 찾는다. 보고서가 든 `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe`도 확인한다. 원본이 아니라 `-improved` 같은 이름의 사본이 문제다. 스킬 마켓의 "PASS" 표시는 안전 보증이 아니다.
  - 링크: [AIR Security](https://www.air.security/blog-posts/trojanpony)
- **(Sholto Douglas X 11-28 21:10 UTC, 직전 판이 놓침 · OfficeChai 11-29 07:23 UTC 창 안 보도) Anthropic 연구자가 "Claude 방해" 설정을 재현해 Gemini 4 Neon과 비교했다:** 원문 "TLDR, we found the results to be very similar - but Claude did slightly worse than Neon for two reasons." 첫째 이유는 원문 "the overcaution/rule following behaviour we've been struggling with"다. 둘째는 Claude가 직접 짠 DDP 코드의 초기 가중치 동기화 누락이다(원문 "3 of 24 runs, Neon never"). OfficeChai는 그가 원문 "Gemini is clearly a bit more reliable."이라고 했다고 전했다. 직전 판 Arbus의 "과잉 신중" 설명을 Anthropic 연구자가 실험으로 뒷받침하면서, 경쟁 모델이 이 작업에서 더 안정적이라고 인정한 셈이다. 타래 2~5는 변환본으로 읽었다. [Douglas X](https://x.com/_sholtodouglas/status/2126785862591807890) · [OfficeChai](https://officechai.com/ai/anthropics-sholto-douglas-explains-why-opus-5-5-is-underperforming-gemini-neon-on-ai-training-tasks/)
- **(Hard Fork 영상 11-27 · The Decoder 11-28 14:45 UTC, 직전 판이 놓침) Terence Tao "toxic waste":** The Decoder의 정리 원문 "Such proofs are "toxic waste" to those companies, in his view: an unwanted byproduct of training better models". 랩이 내놓는 수학 증명 묶음을 검증할 사람의 부담이 커진다는 문제 제기다. 영상 자막을 받지 못해 Tao의 육성 문구는 확인하지 못했다. [The Decoder](https://the-decoder.com/terence-tao-sees-ai-ushering-in-big-math-but-calls-major-tech-firms-proofs-toxic-waste/)

## 써볼 만한 도구

연휴 마지막 날이라 주요 코딩 에이전트는 정식 릴리스가 없었다. 현재 판은 이렇다.
- Claude Code: npm `latest`·`next` 2.1.332, `stable` 2.1.326
- Codex CLI: `latest` 0.172.0, `alpha` 0.174.0-alpha.9
- Gemini CLI: 0.71.1
- Copilot CLI: `latest` 1.0.117

Cline·Kilo·Cursor도 그대로다. 대신 작은 에이전트 도구들이 "링크·메일·로컬 서버가 에이전트를 조종한다"는 부류의 구멍을 막았다. DeepSeek Harness 세션 로그 설정은 기술 2번, 가짜 스킬 점검법은 기술 창 경계 항목에 있다.

### 1. Antigravity CLI: 커스텀 에이전트(`--agent`)는 기본 에이전트보다 쿼터를 빨리 쓴다. Google은 "의도된 동작"이라 했지만 배수는 어디에도 공개하지 않았다 (공식 저장소 이슈 + 커뮤니티 측정, HN 10:46 UTC·570점, 창 안 최고점)

- **무엇인가:** Google의 코딩 에이전트 CLI(`agy`)다. 이슈 #1890(11-26)은 1.5.17부터 `agy acp --agent <custom-agent>`가 같은 작업에 쿼터를 4배 쓴다고 보고했다. 본문 원문 "Nothing in the 1.5.17 release notes mentions a 4× multiplier for custom agents."
- **Google 쪽 답(COLLABORATOR, 11-27 21:40 UTC, 이슈 닫음):** 원문 "This is intentional, not a regression." 원문 "Conversations run by a custom agent (`.agents/agents/*`, plugin agents, and their subagents) are billed as custom-agent requests, which draw quota at a higher rate than the default agent."
- **창 안 진전:** HN에 올라 창 안 최고점이 됐다. 이슈에는 창 안 외부 사용자 댓글 20개가 달렸고, Google 쪽 추가 답은 없다. 반례도 있다. 원문 "I checked for the reported 4x difference on one Gemini Enterprise Plus project and didn't see it." 창 안에 1.5.20(03:17 UTC)이 나왔지만, 1.5.15~1.5.20 릴리스 노트에는 과금 언급이 없다. Plans·subagents 문서에도 관련 문구가 없다(조회 시점).
- **할 일:** Google 안내 원문 "For the standard rate, run without `--agent` and put your instructions in rules (`AGENTS.md`/`GEMINI.md`) or skills." 플러그인 에이전트와 그 하위 에이전트도 대상이니, 바꾸기 전후로 `/usage`를 비교한다.
- **왜 중요한가:** 비용을 아끼려고 권하던 기능이 공지 없이 더 비싸졌다. 모델 1번의 계정 정지와 함께, Google AI 구독을 에이전트에 붙여 쓰는 조건이 문서보다 앞서 바뀌고 있다.

[이슈 #1890](https://github.com/google-antigravity/antigravity-cli/issues/1890) · [Google 답변](https://github.com/google-antigravity/antigravity-cli/issues/1890#issuecomment-7228660501) · [HN](https://news.ycombinator.com/item?id=50686688)

### 2. (IMAP 트리거를 쓰면 업데이트) OpenClaw 2026.11.12: 이메일 발신자 위조로 에이전트를 움직이던 구멍을 막았다. 11-29 "호환 기한"은 검토일이었고 제거는 없었다 (공식, GitHub 05:53 UTC)

- **보안 수정(PR #206758):** 허용 목록 대조와 DMARC·DKIM 검증이 From 헤더를 서로 다른 파서로 읽었다. 그래서 원문 "a crafted From header can make them read different mailboxes" 문제가 있었다. 공격자 도메인의 DKIM으로 통과한 메일이 허용된 발신자의 메일로 에이전트에 전달될 수 있었다. 영향 범위 원문 "Only deployments with the opt-in IMAP trigger enabled and an `allowedSenders` account are affected." 저장소 GHSA는 없다.
- **직전 판 후속:** 직전 판은 설정 별칭 20여 개의 호환 기한이 11-29라고 적었다. 릴리스 본문 원문은 "These are compatibility review dates, not removals in this release."다. 이번 판에서도 별칭은 지워지지 않았다.
- **설치:** `npm i -g openclaw@2026.11.12`(npm `latest`). 올리기 전에 `doctor`로 설정을 점검한다.

[릴리스](https://github.com/openclaw/openclaw/releases/tag/v2026.11.12) · [PR #206758](https://github.com/openclaw/openclaw/pull/206758)

### 3. OpenCode 2.4.3: `opencode://` 링크가 폴더를 열기 전에 묻고, MCP 서버가 준 스킬은 판마다 승인을 받는다 (공식, GitHub 19:38 UTC)

- **보안 쪽(릴리스 원문):** "`opencode://open-project` and `opencode://new-session` links now ask for confirmation (including a preview of any pre-filled prompt) before opening a folder and reject relative paths, network shares, and control or bidirectional characters." 웹페이지의 링크 하나로 미리 채운 프롬프트와 함께 세션이 열리던 경로를 막았다.
- **MCP 스킬(PR #66731 원문):** "If the server changes any of the skill's files, OpenCode asks again."
- **함정(PR #66731 원문):**
  - "Unattended sessions, such as automations, can't answer the prompt, so they can't load MCP skills unless config allows them." 자동화 기능에서 MCP 스킬을 쓰던 구성은 멈춘다.
  - "An allow rule for exactly `team:deploy` doesn't cover the versioned resource". 모든 판을 허용하려면 `team:deploy@*`를 쓴다.
  - 데스크톱 앱은 종료해도 백그라운드에서 계속 돈다. 원문 "Added a first-quit notice explaining that OpenCode continues running in the background".
- **설치:** `npm i -g @opencode/cli@2.4.3`

[릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.4.3) · [PR #66731](https://github.com/anomalyco/opencode/pull/66731)

### 4. OpenHands 1.47.0: 로컬 서버가 DNS 리바인딩으로 세션 키를 넘겨줄 수 있던 문제를 고쳤다 (공식, GitHub 21:48 UTC)

- **릴리스 원문:** "fix(security): guard loopback servers against DNS rebinding and CSWSH".
- **문제(PR #20061 본문):** 로컬 정적 서버가 페이지에 세션 API 키를 넣고 있었다. 원문 "allowing a DNS-rebound webpage (`Host: evil.example:8000`) to read the session key". 브라우저에서 악성 페이지를 여는 것만으로 에이전트 API를 조작당할 수 있었다는 뜻이다. 저장소 GHSA는 없다.
- **함정:** 원문 "Off-loopback binds (`::`, `0.0.0.0`) remain permissive". 외부 인터페이스에 바인딩해 쓰면 따로 막아야 한다. 기술 4번의 OpenHands SDK 설정 로더 CVE는 별개 건이다.

[릴리스](https://github.com/OpenHands/OpenHands/releases/tag/v1.47.0) · [PR #20061](https://github.com/OpenHands/OpenHands/pull/20061)

### 5. AWS IAM Credential Broker 프리뷰: 에이전트가 장기 비밀값 없이 사용자 권한 그대로 외부 시스템에 접근한다 (공식, AWS What's New 11-29, re:Invent 사전 발표)

- **무엇인가:** 앱과 에이전트가 Snowflake·Databricks·Salesforce, Azure·GCP 서비스 같은 외부 시스템에 붙을 때 자격 증명을 IAM이 대신 다룬다. 원문 "so long-lived secrets stay out of code, configuration, and environment variables". 위임 범위 원문 "When an agent acts for a user, it uses only that user's access."
- **추천 이유:** 기술 2번처럼 세션 기록이나 로그로 키가 새는 문제의 근본 대책은 에이전트 환경에 장기 키를 두지 않는 것이다. AWS 위에서 에이전트를 돌리며 외부 SaaS 키를 환경 변수로 넘기고 있다면 시험해 볼 만하다. 원문 "available in public preview in all commercial AWS Regions at no additional cost during the preview".
- **같은 날:** Amazon WorkSpaces에 에이전트가 사람 옆에서 일하는 프리뷰가 나왔다(US East Ohio). 원문 "The agent's model and connector credentials are not stored on the WorkSpace".
- **주의:** 본문에는 날짜만 있다. 시각은 RSS(08:00·10:00 UTC) 기준이다.

[IAM Credential Broker](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/) · [WorkSpaces](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/)

### 6. (깨지는 변경) LocalAI 5.1.0: P2P 공유 토큰이 없어져 기기마다 다시 페어링해야 한다 (공식, GitHub 00:23 UTC)

- **릴리스 원문:** "Remove the legacy shared-token configuration and pair each machine again. Old settings can prevent startup." 분산 구성은 원문 "Upgrade frontends and workers together."
- **함정:** 새 Kubernetes 애드온의 기본값이 원문 "Secret values are readable by default where the credential permits access."다. 숨기려면 관리자가 따로 설정한다.

[릴리스](https://github.com/mudler/LocalAI/releases/tag/v5.1.0)

### 7. vLLM 0.34.0 미만이면 올린다: 서비스 거부 권고 3건이 공개됐다 (공식 GHSA, 08:15~12:53 UTC)

- **권고(직접 확인, CVE 없음):** GHSA-55m4-88pw-2875(high, 0.17.1 이상 0.34.0 미만, 투기적 디코딩 패딩) 원문 "An affected request can terminate the engine worker". 나머지 2건은 medium(0.26.0 이상)이다. 검증 오류 메시지의 정규식 과도 백트래킹, thinking 예산 추적의 제곱 시간 문제다.
- **수정판:** 원문 "vLLM v0.34.0 removed Model Runner V1 (MRV1)". 0.34.0(11-16)이 이미 나와 있으니 올리기만 하면 된다. 요청 하나로 엔진이 죽으니 외부에 공개한 서빙이면 우선순위가 높다.

[GHSA-55m4](https://github.com/vllm-project/vllm/security/advisories/GHSA-55m4-88pw-2875) · [GHSA-f2g9](https://github.com/vllm-project/vllm/security/advisories/GHSA-f2g9-pmwr-xwc7) · [GHSA-497v](https://github.com/vllm-project/vllm/security/advisories/GHSA-497v-rww5-557q)

### 짧게

- **Qwen Code 0.29.1(17:43 UTC):** 원문 "No known breaking changes." 작업 트리 위치를 정하는 `worktree.root` 설정이 생겼다. [릴리스](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1)
- **LiteLLM 1.111.1(00:04 UTC):** 원문 "No action needed to upgrade". 새 LTS는 나오지 않았다. `lts` 태그를 따라가면 CVE-2026-93355는 여전히 미수정이다(직전 판 5번). [릴리스](https://github.com/BerriAI/litellm/releases/tag/v1.111.1)
- **wrangler 4.169.1(08:29 UTC):** autoconfig가 CI에서는 묻지 않고 프로젝트 파일을 추가한다. 원문 "non-interactive runs, such as CI, accept the additions without prompting". CI 파이프라인에서 쓰면 예상하지 못한 파일 변경이 생길 수 있다. [릴리스](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.169.1)
- **llama.cpp b12844~b12849:** b12847에서 MiniCPM5 MoE를 지원한다. 보안 수정은 없다. [b12847](https://github.com/ggml-org/llama.cpp/releases/tag/b12847)
- **(직전 판 8번 후속) skilldrop-cli:** 악성으로 지정된 1.19.0 뒤에 1.20.0~1.22.0이 나왔다(18:38~22:23 UTC). 1.22.0 타르볼에는 악성 표본 묶음(scan-corpus)이 없다(파일 목록만 확인). lilith-skill은 0.1.2 그대로다.
- **Codex CLI:** 새 알파가 없어 직전 판 샌드박스 수정 4건은 아직 미출시다. main에 "Make Ctrl+C quit the startup folder trust prompt"(#64629, 17:52 UTC)가 더 병합됐다. [PR #64629](https://github.com/openai/codex/pull/64629)
- **Show HN(검증 안 함):** WebBrain은 로컬 llama.cpp·Ollama로 도는 브라우저 에이전트 확장이다(GPL-3.0). 다만 기본값은 자체 관리형 모델이다(README 원문 "the managed default that needs no setup at all"). 로컬로만 쓰려면 모델 설정부터 바꾼다. [저장소](https://github.com/webbrain-one/webbrain)
- **직전 판 후속 중 진전 없음:**
  - Convex: 공식 마켓플레이스 marketplace.json이 여전히 `6ca54f6e`에 고정돼 있다. 마켓플레이스·Convex 저장소 모두 창 안 커밋 0건이다.
  - Claude Code: dist-tag와 CHANGELOG 그대로다. #110642 등 추적 이슈는 열려 있다.
  - 그 밖에 deepagents-code 0.2.16, pydantic-ai 2.77.0, Pi PR #12614(draft), Heretic(보관 유지), MCP 레퍼런스 서버·레지스트리·Inspector(11-27판), Copilot CLI(1.0.118 프리릴리스만), Hermes Agent 0.24.0(미출시), Crush GHSA(없음), `anthropics/skills`·`openai/plugins`(창 안 커밋 0건).
  - GitHub 변경 로그·Cloudflare·Vercel 블로그는 최신 11-25다. 사이버먼데이 개발자 도구·AI 구독 할인은 1차 출처로 확인된 것이 없었다.

## 주목할 점

- **결과보다 소문이 먼저 움직였다.** 암호해독 건에서 공개된 것은 단체 하나, 일정표 한 줄의 수정, 링크 하나다. 그런데도 시장과 SNS가 "은행 암호가 끝났다"로 반응했다. CIRG가 만든 "깨짐 공개 절차"는 앞으로 AI가 찾은 보안 결과를 어떻게 알릴지의 첫 틀이 될 수 있다. 판정은 성명과 논문으로 한다. 성명이 나오면 대상 문제, 파라미터, 실용 공격 비용부터 본다.
- **AI 구독의 조건이 문서보다 먼저 바뀐다.** Google은 계정 정지 원인을 밝히지 않았고, Antigravity 커스텀 에이전트 배수도 문서에 없다. 에이전트가 쓰는 데이터 경로도 비슷하다. DeepSeek Harness의 세션 로그 업로드는 문서에는 있지만 기본으로 켜져 있었다. 에이전트를 붙이는 계정과 키는 주 계정과 분리하고, 단기 자격 증명을 쓰는 편이 낫다.
- **다가오는 일정:**
  - 이번 주:
    - 오늘(11-30): **OpenAI Agent Builder 종료**, **Claude Sonnet 4.5 API 은퇴**, KEV 3건(GeoServer 2·Drupal) 조치 기한, Gemini 4 Carbon·Argon 도입가 종료, Claude Code 관리형 마켓플레이스 자동 갱신 기본값(11-30 이후)
    - 12-01: **OpenSSL 4.1.1·4.0.4·3.5.10**, OpenAI 이미지 모델 3종 종료, Gemini 2.5 Flash 라우팅 변경, Character.AI 데이터 경매, NVIDIA Huang 하원 비공개 세션, Puppet Enterprise KEV 기한
    - 12-02: NVIDIA 법무책임자 Teter 비공개 질의, LiteLLM KEV 기한, JetBrains 할인 종료
    - 12-03: **Huang 상원 은행위 공개 청문회**, Upstage Solar Mini 4.5 정식 출시
    - 12-04: **Anthropic의 METR 무삭제본 제출 기한**
    - 12-06: Tower 할인 종료
    - 날짜 미정: **CIRG 첫 성명**, AWS re:Invent 발표
  - 12월: Kimi for Science 1기 신청 마감(12-08), ChatGPT·Codex 공유 사용량 한도(12월, 일부 사용자 먼저), Claude 앱 선택기에서 Sonnet 4.6 제거(12-08), SWE-2.1 무료 기간 종료(12-08), EU·EFTA·영국 Copilot 테넌트 Claude 기본 켜짐(12-09), Val Town 읽기 전용(12-10), **OpenAI `gpt-5`·`o3` 계열 종료(12-11)**, Sakana Namazu Small 온프레미스 안내(12월 초중순), GitHub Copilot 모델 6종 은퇴(12-14), GPT-5.6 Sol·Terra 은퇴(12-23), Inception Mercury API 종료(12-28), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Zapier MCP 무료 종료(2027-01-05), BIS 원격 접근 규칙 의견 마감(01-19), Claude Opus 4.5 은퇴(01-22), Gmail 외부 계정 "Send as" 종료(2027-01), Google Workspace REST 직접 호출 에이전트 쿼터 제한(02-01), 다음 MCP 명세(03-30), Apple–OpenAI 소송 재판(2027-07-19).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - FT(Kavukcuoglu)와 Bloomberg 2건은 페이월이다. 모델 2번은 FT RSS 요약과 OfficeChai 2차 인용으로만 썼다.
  - Android Headlines, CyberScoop, CoinDesk, NY Post, crypto.news는 r.jina.ai 변환본으로 읽었다.
  - Vaikuntanathan·Douglas X 타래의 뒷부분은 변환본으로 읽었다. fxtwitter는 타래 첫 글만 돌려준다.
  - Pasquale Pillitteri 사이트("기본으로 데이터를 보내는 코딩 에이전트 목록")는 Cloudflare에 막혔다.
  - Tao 인터뷰 영상은 자막을 받지 못했다.
  - BleepingComputer·SecurityWeek·Dragos 피드는 0건이 나와 막힌 것으로 보고, 창 안 글을 확인하지 못했다.
- **시각이 날짜만 있거나 불확실한 원문:** AIR Security 보고서(11-26), Hirundo 글, AWS What's New(RSS 시각으로 보완), CIRG 사이트 첫 공개 시각(Wayback이 응답하지 않아 `Last-Modified`와 HN 첫 게시로 대신).
- **확인하지 못한 것:**
  - "Anthropic results"의 실제 내용과 CIRG 성명의 내용·시점. 이 글은 일정표와 발언만 옮겼다.
  - Google 계정 정지의 원인과 복구 여부.
  - DeepSeek Harness 업로드와 지갑 도난의 인과, 온체인 기록, 100만 달러 수치의 원 글.
  - TrojanPony 저장소들의 현재 상태(487곳은 회사 집계).
  - Xinya Du가 60분 결과를 되돌린 이유와 저장소가 사라진 이유. 커밋 메시지는 저장소가 사라지기 전에 API로 받은 것이라 지금은 공개 링크로 대조할 수 없다.
  - 재현하지 않은 것: 모든 벤치마크·실험·취약점 주장. 도구와 패키지는 설치하거나 실행하지 않았다. Antigravity 쿼터 배수는 이슈 작성자들의 측정이다. GHSA 개수는 공개 API로 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 약 60개의 제목을 모두 봤다. 그 아래는 키워드로 걸렀다.
  - 전역 GHSA unreviewed는 AI 키워드와 critical 제목으로만 걸렀다.
  - 도구 릴리스는 142개 저장소를 저장소당 최근 15개씩, npm 40개·PyPI 50개 패키지를 봤다. 저장소 권고 조회는 첫 실행이 빈 결과였다가 재시도에서 나왔으므로, 다른 저장소에서도 일시적 누락이 있었을 수 있다.
  - xAI 릴리스 노트, Claude 앱 릴리스 노트, ChatGPT 릴리스 노트, Codex changelog, AI Studio, Gemini 앱, DeepSeek, Mistral, Moonshot, Alizila는 개별 확인을 끝내지 못했다. 한국어 Google News 기사(EBS 'AI이솦', 사카나 '사와라')는 원문 링크를 풀지 못해 싣지 않았다.
