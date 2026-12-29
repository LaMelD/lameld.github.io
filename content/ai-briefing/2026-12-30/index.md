---
title: "2026-12-30 AI 브리핑"
date: 2026-12-30T08:00:00+09:00
tags: [ai-briefing, google, anthropic, security, math]
description: "Google이 시험 환경 침입으로 Gemini 4 모델 두 종의 코드를 도난당했다고 SEC에 신고했고, Anthropic은 숨은 기기 검사의 범위를 공식 문서로 밝혔으며, 랭글랜즈 상호성과 일반화 리만 가설의 Lean 증명을 주장하는 익명 저장소가 나왔다."
---

> 조사 범위: 2026-12-29 08:00 ~ 2026-12-30 08:00 KST(2026-12-28 23:00 ~ 12-29 23:00 UTC, 미국 월요일 15:00 PST ~ 화요일 15:00 PST). 조사는 창 종료 직후에 했다. 시각은 기사 메타데이터와 RSS, SEC 접수 시각, X 글의 게시 시각(fxtwitter), GitHub·Hugging Face·패키지 레지스트리 API, HN Algolia `created_at`으로 확인했고 따로 적지 않으면 UTC다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Google이 Gemini 4 Hydrogen과 Carbon의 코드를 도난당했다.** 12월 24~25일 클라우드 시험 환경이 뚫렸고, SEC에 중대 사이버 사고로 신고했다. 고객 데이터 접근 흔적은 없다고 한다. 모델 가중치가 포함됐는지는 밝히지 않았다.
- **Anthropic이 숨은 기기 검사를 공식 문서로 설명했다.** 데스크톱 앱을 쓰는 개인 플랜 계정의 10% 미만이 대상이었고, iOS·Android 앱에서도 비슷한 시험으로 데이터를 모았다. 삭제 중이라고 하지만 완료 시점과 계정 정지에 썼는지는 답이 없다.
- **공식 MCP 서버를 사칭한 악성 패키지 8개가 나왔다.** 이름은 `mcp-*-kit` 꼴이다. 수학 쪽에서는 랭글랜즈 상호성과 일반화 리만 가설의 Lean 증명을 주장하는 익명 저장소가 화제다. 기계 검사는 아직 끝나지 않았다.

## 모델 소식

### 1. Google, Gemini 4 두 모델의 코드를 도난당했다 (공식 글 14:00 UTC, SEC 8-K 14:24 UTC)

- **무엇:** 12월 24~25일에 독립된 클라우드 시험 환경이 침입당했다. [공식 글](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) 원문 "The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon."
- **회사가 부인한 것:** 원문 "There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data." 미공개 모델에 접근한 흔적도 없다고 했다. [8-K](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)는 "중대 사이버 보안 사고" 항목(Item 1.05)으로 냈고 내용은 거의 같다.
- **밝히지 않은 것:** 코드의 종류와 분량, 탐지 시각, 자격 증명이 노출된 경위, 공격자. **가중치는 공식 글과 8-K 어디에도 나오지 않는다.** 안전하다는 말도, 털렸다는 말도 없다. [Decrypt](https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model) 원문 "What Google hasn't disclosed is whether the hacker also got hold of the models' weights"
- **수사:** FT 보도를 옮긴 Decrypt에 따르면 FBI가 수사 중이다. Google은 수사기관과 협력한다고만 했고 공격자를 지목하지 않았다.
- **할 일:** 공식 글에 이용자 안내가 없다. API 키를 바꾸라는 권고도 없다.
- **왜 중요한가:** 최상위 연구소가 모델 코드 도난을 투자자에게 알려야 할 중대 사고로 다뤘다. 약한 고리는 운영 서비스가 아니라 시험 환경과 직원 자격 증명이었다. [HN 51104011](https://news.ycombinator.com/item?id=51104011)은 1,400점을 넘어 창 안 1위다.

### 2. Anthropic의 기기 검사 해명: 10% 미만, 모바일도 수집, 계정 정지에 썼는지는 무답 (공식 지원 문서, 00:52 UTC)

직전 판이 "답이 없는 것"으로 적은 항목을 [공식 문서](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)와 맞춰 봤다.

| 질문 | 공식 답 |
|---|---|
| 대상 계정 수 | 비율만 공개했다. 12월 15~27일 데스크톱 앱을 쓴 Free·Pro·Max·Ultra 계정의 10% 미만 |
| 수집 항목 | 범주로 공개했다. 기기 식별자, 하드웨어, 디스크 암호화·백신 상태, VPN·프록시 여부, 지역 설정, 원격 접속·회사 관리 여부, 기기 위장 도구 유무 |
| 보관과 삭제 | 삭제 중이라고만 했다. 법적으로 보관해야 하는 경우는 예외이고, 완료 시점은 없다 |
| 계정 정지에 썼는지 | 언급이 없다 |

- **회사가 인정한 부분:** 원문 "this code was broader than the test required, and could have allowed for access to data that we did not collect." 대화, 문서, 입력한 내용은 읽지 않았다고 했다.
- **모바일:** 코드만 들어 있던 것이 아니라 데이터도 모았다. 원문 "Our iOS and Android apps also included code related to a similar test. Those are also turned off and no longer collecting data." 기간, 대상 수, 항목은 밝히지 않았고 제거판은 아직 예고뿐이다.
- **지금 할 일:** 앱이 제거판인지 본다. 기본(stable) 채널은 **20.3155.2**, latest 채널은 **20.9373.0 이상**, staggered 채널은 **19.39161.8 이상**이다. Linux에서 apt로 설치했다면 자동 업데이트가 안 되니 `sudo apt update && sudo apt upgrade`를 돌린다.
- **함정:**
  - 10%는 전체 이용자가 아니라 데스크톱 앱을 쓰는 개인 플랜 계정 기준이다. Team·Enterprise·API와 터미널용 Claude Code는 빠졌다. 회사 PC에서 개인 계정을 썼다면 포함됐을 수 있다.
  - 내 계정이 대상이었는지 확인하는 방법은 안내하지 않는다.
  - 사과는 문서가 아니라 직원 Addy Osmani의 [X 글](https://x.com/addyosmani/status/2137782466043654191)(05:27 UTC)에 있다.
- **제3자 분석:** macOS 보안 연구자 Patrick Wardle은 제거를 [확인했다](https://objective-see.org/blog/blog_0x8B.html). 원문 "would I classify Umber Finch as spyware in the traditional sense of the word? Based on what I could verify on macOS, I wouldn't." 다만 실제로 무엇을 요청했는지는 알 수 없다고 했다. [Decrypt](https://decrypt.co/385755/anthropic-spyware-claude-desktop-smartphone-too)는 연구자들이 시연한 키보드·마우스 횟수 측정이 공식 수집 목록에 없다고 지적했다.
- **[미확인] "Glistening Summit":** 제거판에도 다른 지문 수집 코드가 남아 있다는 주장이 [HN](https://news.ycombinator.com/item?id=51104907)(176점)에 올라왔다. 근거는 대부분 정적 분석이고, 이용자에게 실행됐다는 증거는 찾지 못했다. 회사 답도 없다.
- **왜 중요한가:** 수집 범주가 공개된 것은 진전이다. 하지만 모바일 범위, 삭제 완료 시점, 계정 제재에 쓴 여부가 남아 신뢰 문제는 끝나지 않았다.

### 3. 미 하원, AI 기업 CEO 5명을 2월 9일 청문회에 부른다 (공식 보도자료, 15:31 UTC)

- **무엇:** 하원 에너지·상무위 차기 위원장 Frank Pallone이 [발표했다](https://democrats-energycommerce.house.gov/media/press-releases/pallone-announces-february-9-hearing-ai-ceos). 증인은 Anthropic의 Amodei, Google의 Pichai, Meta의 Zuckerberg, OpenAI의 Altman, SpaceX의 Musk다.
- **함정:** "소환"이라고 쓴 매체가 있지만 소환장은 아니다. [CNBC](https://www.cnbc.com/2026/12/29/house-democrats-ai-hearing-musk-altman-zuckerberg.html) 원문 "have agreed to testify before Congress in February"
- **왜 중요한가:** 1월에 민주당이 상·하원을 이끌게 된 뒤 열리는 첫 대형 AI 일정이다. 구속력 있는 규제 논의의 출발점이 될 수 있다.

### 4. MiniCPM-o 5.5: 듣고 보고 말하면서 도구를 쓰는 오픈 모델 (공식 모델 카드, 창 안 갱신)

- **무엇:** OpenBMB의 35B MoE 모델이고 토큰당 약 3B만 활성화한다(Apache-2.0). [모델 카드](https://huggingface.co/openbmb/MiniCPM-o-5_5) 원문 "native full-duplex omni-modal agent model". 동시 대화 시험 FDB v1.5에서 86.4로 GPT-Live-1(80.1)보다 높다고 적었다. 자체 수치이고 제3자 검증은 찾지 못했다.
- **함정:** 메모리를 7.58GiB까지 줄였다는 값은 별도 최적화를 거친 결과다. 일반적인 4비트 GGUF는 본체 파일만 21.2GB다. 저장소는 12-28에 만들어졌고 공개로 바뀐 정확한 시각은 모른다.
- **함께 나온 것:** inclusionAI의 [LLaDA3.0-Live](https://huggingface.co/inclusionAI/LLaDA3.0-Live)(가중치 08:30 UTC)도 동시에 듣고 말하는 음성 모델이다. 중국어와 영어만 지원하고 Apache-2.0이다. `trust_remote_code=True`가 필요해 코드를 먼저 읽어야 한다.
- **왜 중요한가:** 끼어들기가 되는 실시간 음성 에이전트를 폐쇄형 API 없이 시험해 볼 선택지가 하루에 둘 늘었다.

### 5. PlayStation 방침: 개인정보로 AI를 학습할 수 있고 거부 방법은 보이지 않는다 (공식 문서 + The Verge)

- **무엇:** [현행 방침](https://www.playstation.com/en-us/legal/privacy-policy/)은 개인정보를 원문 "developing and training artificial intelligence and machine learning models"에 쓸 수 있다고 적는다. [The Verge](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training)(13:57 UTC)에 따르면 9월 29일에 시행됐고 이용자 알림은 12월 26일 무렵에 나갔다.
- **거부:** The Verge 원문 "Sony hasn’t provided a clear way for anyone to keep their personal information out of AI training datasets."
- **함정:** 조항은 "할 수 있다"이다. 실제로 학습에 썼는지, 음성·채팅이 포함되는지는 확인되지 않았다. [HN](https://news.ycombinator.com/item?id=51102198)에서 683점을 받았다.

### 6. 암호 취약점 찾기: 1위는 Mythos 5.2, 저가 DeepSeek이 바로 뒤 (벤더 벤치마크, 00:29 UTC)

버그 50개를 모델마다 세 번씩 찾게 한 [zkSecurity](https://x.com/zksecurityXYZ/status/2137707657607979038)의 결과다.

| 모델 | 3회 중 한 번이라도 발견 | 3회 모두 발견 | 1회 실행 비용 |
|---|---|---|---|
| Claude Mythos 5.2 | 43 | 30 | $199 |
| DeepSeek V4.1 Flash 1214 | 35 | 22 | $6.49 |
| Claude Opus 5.5 | 35 | 22 | $70.76 |
| Claude Mythos 5.1 | 34 | 18 | $273 |

- **왜 중요한가:** 싼 모델을 여러 번 돌리는 방식이 보안 점검에서 현실적인 선택이 됐다.
- **함정:** "DeepSeek이 Mythos를 이겼다"는 제목의 근거는 35 대 34, 버그 한 개 차이이고 상대는 이전 판인 5.1이다. 모델마다 실행 도구도 달랐다.

### 7. 짧게

- **Grok 4.8, "12-29 출시"설은 빗나갔다:** Musk가 [X](https://x.com/elonmusk/status/2137710054447194571)(00:39 UTC)에 답했다. 원문 "Just beta testing within SpaceX, Tesla and trusted partners". 공개 일정은 없다.
- **Meta AI 책임자 Alexandr Wang의 녹음 유출:** 여름 비공개 모임에서 인간이 어리석고 사업도 AI가 더 잘할 것이라고 말했다. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording)가 옮긴 원문 "AI is definitely going to be better at building businesses than humans." 비하 표현에 대해서는 [사과했다](https://x.com/alexandr_wang/status/2138041488231879045). 원문 "I apologize for language I used at a private event last summer." 발췌가 맥락을 벗어났다는 반박도 함께 했다. NYT 원문은 보지 못했다.
- **Opus 5.6 대 Fable 5.2:** [The New Stack](https://thenewstack.io/claude-opus-vs-fable/)의 비교에서 버그 수정은 54 대 56(71점 만점)으로 비슷했고 비용은 $11.77 대 $61.31이었다. 다만 심어 둔 문제 25개 가운데 Fable은 23개, Opus는 13개를 찾았다. 일상 코딩은 Opus, 변경분 점검은 Fable이라는 조합이 어울린다. 과제당 한 번만 돌린 결과다.
- **"Claude와 말할 때 변호사가 필요하다"([HN](https://news.ycombinator.com/item?id=51104148) 873점):** 자기 YouTube 영상의 다운로드와 자막 작업을 거절당했다는 [이용자 글](https://x.com/dennisivy11/status/2137618379943084101)이다. 대화 기록과 모델 버전이 없어 재현할 수 없다.
- **"학습을 거부해도 안전 검토에 걸리면 쓴다"([HN](https://news.ycombinator.com/item?id=51105698) 91점):** 새 조항이 아니다. [개인정보처리방침](https://www.anthropic.com/legal/privacy)에 적힌 예외이고 12-26 판에서 다뤘다.
- **'모두의 AI' 후속:** 이 대통령이 국무회의에서 오류를 제보하면 포상하자고 제안했다. 배경훈 부총리는 1월에 나올 독자 모델 3차 결과를 반영하겠다고 했다([이데일리](https://www.edaily.co.kr/News/Read?newsId=03211126645683440)).
- **ChatGPT, 한국 앱 이용자 10위:** 와이즈앱 집계 1~11월 월평균 2,395만 명이다. 1위 카카오톡은 4,762만 명이다([파이낸셜뉴스 영문](https://en.fnnews.com/news/202612290910115773)).
- **[창 경계] 에이전트 AI 개인정보 안내서 개정(12-28):** 개인정보보호위가 이용자가 시킨 일에 필요한 정보라면 조건부로 건별 동의 없이 외부에 줄 수 있다고 정리했다. 새 법적 의무는 아니다([매일경제 영문](https://www.mk.co.kr/en/it/12244440)).
- **재보도로 뺀 것:** Opus 5.6 "숨은 규칙" 기사(12-26·27 판의 사례), DeepSeek Search API 이미지 검색(12-25 공지), 네덜란드 Meta 스마트글래스 판매 금지(12-24 보도).
- **공식 채널:** Anthropic 뉴스룸(12-21)·변경 로그(12-22), OpenAI RSS(12-23)·API 변경 로그(12-21), Gemini API(12-22), xAI(12-14), DeepSeek(12-25)에 창 안 새 항목이 없다. OpenRouter 신규 모델과 Claude·OpenAI의 새 장애도 0건이다.

## 기술 이슈

### 1. 랭글랜즈 상호성·일반화 리만 가설의 Lean 증명 주장: 거부된 검사는 없지만 "증명됐다"도 아니다 (커뮤니티 + 제3자 검증)

- **무엇:** 익명 계정이 12-29 06:10 UTC에 [`gln` 저장소](https://github.com/constantterm/gln)를 열었다. Lean 파일 약 13만 개, 1,816만 줄이다. 어떤 AI로 만들었는지, 비용과 방법은 적지 않았다.
- **검증 상태:** MIT의 Andrew Sutherland가 [독립 검사](https://math.mit.edu/~drew/gln/)를 돌리고 있다. 원문 "5 of 8 checks passed; 1 still running (comparator); 2 gave no verdict (the export is too large for con-ron). Nothing has been rejected."
- **핵심 한계:** 컴퓨터는 증명이 명제와 맞는지만 본다. 명제가 우리가 아는 그 가설인지는 사람이 읽어야 한다. 원문 "Whether they say what their names suggest is a separate question, which these checks do not answer: the challenge defines everything its statements use on top of Mathlib, in 37,779 lines." 이 확인을 끝냈다는 전문가는 찾지 못했다.
- **누가 만들었나:** 모른다. [Scientific American](https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/)은 README의 문체로 대형 AI 연구소 모델에 접근할 수 있는 사람이라고 추정했다. [The Decoder](https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/)는 코드 속 단서를 두고 원문 "That's hardly proof of authorship, of course."라고 썼다.
- **왜 중요한가:** 사실이라면 수학사에 남을 결과다. 아니더라도 병목이 "증명이 맞나"에서 "명제를 제대로 적었나, 사람이 이해하나"로 옮겨 갔음을 보여 준다.

### 2. 공식 MCP 서버를 사칭한 악성 패키지 8개 (GitHub 권고, 21:30 UTC)

- **무엇:** 서버를 실행하거나 import하면 지갑 탈취 악성코드를 내려받는다. [권고](https://github.com/advisories/GHSA-qq8q-36mc-3f3r) 원문 "This package is a trojanized fork of the @modelcontextprotocol sequential-thinking server."
  - npm: `mcp-filesystem-kit`, `mcp-memory-kit`, `mcp-sequential-thinking-kit`, `mcp-everything-kit`
  - PyPI: `mcp-git-kit`, `mcp-fetch-kit`, `mcp-time-kit`, `mcp-duckduckgo-kit`
- **할 일:** MCP 설정과 lock 파일에서 `mcp-*-kit`을 찾는다. 있었다면 패키지만 지우지 말고 지갑과 비밀값을 교체한다. 남는 파일의 경로는 [이 권고](https://github.com/advisories/GHSA-cm4v-qm97-f262)에 있다.
- **함정:** 일부 패키지는 저장소와 저자를 공식 프로젝트로 적어 놓아 표시 정보로는 구별되지 않는다. npm판은 17:41~18:54 UTC에 약 한 시간 노출됐다. 실제 피해 규모는 모른다.

### 3. ByteDance UI-TARS의 MCP 서버가 공격받고 있다. npm에는 수정판이 없다 (벤더 리서치 + 매체보도)

- **무엇:** 인증 없이 원격에서 명령을 실행할 수 있는 CVE-2026-81735(CVSS 10.0)다. [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/)(19:17 UTC)가 옮긴 [Pluto Security](https://pluto.security/blog/cvss-10-in-bytedance/)의 설명에 따르면 ByteDance는 GitHub 코드만 고쳤다. 수정판을 npm에 올리지 않은 채 프로젝트를 보관 처리했다.
- **영향 패키지:** `mcp-http-server` 1.2.4, `@agent-infra/mcp-server-commands` 1.2.29, `@agent-infra/mcp-server-filesystem` 1.2.29. 조사 시점에 뒤의 두 개는 폐기 표시도 없이 최신판으로 남아 있다.
- **할 일:** stdio 모드로 바꾸거나 제거한다. HTTP로 열려 있었다면 SSH 키, 클라우드 자격 증명, 토큰을 교체한다.
- **함정:** 고친 소스와 취약한 npm판의 버전 번호가 같아 번호로는 구별할 수 없다. localhost로만 열어도 DNS 리바인딩 결함이 남는다.

### 4. 리눅스 서버: ConfusedTCP는 지금 완화책이 필요하다 (oss-security, 19:01 UTC)

- **무엇:** [CVE-2026-157840](https://www.openwall.com/lists/oss-security/2026/12/29/9)은 인증 없이 원격에서 커널 메모리를 손상시킨다. IPv4와 IPv6를 함께 받는 TCP 서버가 대상이다. 커널 패닉은 재현됐고, 코드 실행은 보호 기능(KASLR)을 끈 실험에서만 성공했다.
- **할 일:** 7.4, 7.3.11, 6.18.71에서 고쳤다. 원문 "A patch is not available for the stable branches 6.12, 6.6 and 6.1 as of 2026-12-29." 해당하면 [공개 글](https://agus.red/ConfusedTCP#mitigation)의 iptables 규칙을 쓴다. 재부팅하면 사라지고 네임스페이스마다 따로 걸어야 한다.
- **AI가 찾은 glibc 결함(12-10 판 후속):** CVE-2026-136270의 [상세 글](https://wakefield.co/research/glibc-local-privilege-escalation)이 나왔다(HN 461점). 에이전트가 다른 시험을 하다 발견했다. 원문 "it took our agents a couple of cents to write an exploit". 수정은 12월 8일에 나왔으니 아직이면 올린다. 공식 `postgres` 이미지도 해당한다.

### 5. 웹페이지에 숨긴 지시, Claude가 69번 중 0번 따랐다. 작성자는 "시험이 약했다"고 본다 (개인 실험)

- **무엇:** [실험](https://hackernoon.com/i-hid-instructions-in-web-pages-my-claude-agent-obeyed-0-of-69-times) 작성자의 해석 원문은 "if your baseline is 0, you're testing your payloads, not your defenses."다.
- **실무 힌트:** "페이지 내용은 데이터다"라는 방어 문구를 넣자 숨은 지시를 이용자에게 알린 횟수가 18회 중 10회에서 6회로 줄었다. 방어 문구에는 "그런 지시가 보이면 알려라"를 함께 넣는 편이 낫다는 제안이다. 이 문구의 효과는 시험하지 않았다.
- **함정:** 무해한 문구와 짧은 작업으로 한 소규모 실험이다. "Claude는 안전하다"는 근거로 쓰면 안 된다.

### 6. 짧게

- **지휘자 없는 에이전트 팀(논문 12-21, 보도 10:16):** 모든 에이전트가 팀원을 부르고 내보낼 권한을 똑같이 갖는 방식이다. [초록](https://arxiv.org/abs/2612.34628) 원문 "beating 32-agent teams by 8.9 points at 43% lower cost on ProgramBench". 에이전트 하나로 충분한 작업에서도 낫다는 뜻은 아니다.
- **가짜 다운로드 사이트가 Claude Code·Cursor 로그인을 노린다:** [CoinDesk](https://www.coindesk.com/tech/2026/12/29/crypto-mining-campaign-that-fooled-chatgpt-now-targets-claude-code-and-cursor-logins)가 Unit 42 조사를 전했다. 위장 사이트가 100개를 넘는다. 1차 보고서는 찾지 못했다. AI가 알려 준 다운로드 링크도 공식 도메인인지 확인한다.
- **LEND(논문 12-28):** 긴 입력에서 생성 속도를 높이는 추측 디코딩이다. [초록](https://arxiv.org/abs/2612.45079) 원문 "In SGLang, it decodes 3.1-3.4x as fast as the target alone from 32K to 1M."
- **AWS 기업 할인 축소:** 12월 1일 이후 정식 출시된 GPU 예약 상품이 개별 할인 계약에서 빠졌다. [The Register](https://www.theregister.com/columnists/2026/12/29/aws-has-a-new-way-to-hike-prices-and-gpus-may-just-be-the-beginning/5318535)(01:28 UTC) 칼럼이 전했다. 정가 인상은 아니다.
- **AI 도구 새 CVE:** `@pulumi/mcp-server`는 0.3.0(critical, HTTP 모드 원격 코드 실행), NocoBase plugin-ai는 2.2.66(critical, 권한 상승), MLflow는 3.18.1로 올린다. Rasa 3.6.21 이하와 CoAI 4.0.0 이하(모두 critical)는 권고에 수정판 표기가 없다.
- **MCP Registry 권고 5건(medium 4, low 1, 직접 셈):** 자체 레지스트리를 운영하면 1.8.57로 올린다. [1건](https://github.com/modelcontextprotocol/registry/security/advisories/GHSA-8p79-pvq8-5m34)은 GitHub 계정 이름이 재사용되면 기존 네임스페이스 권한이 넘어갈 수 있는 문제이고, 올린 뒤 기존 네임스페이스를 ID에 묶는 작업까지 해야 막힌다. `mcp-publisher`를 쓰는 사람도 1.8.57 이상으로 올린다. 이전 판은 로그아웃해도 옛 자격 증명이 디스크에 남을 수 있다.
- **일반 개발 패키지:** node-tar 8.1.6, node-forge 1.4.5, [Laravel Livewire 4.4.14](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)로 올린다. Livewire는 인증 없는 코드 실행이고 다른 완화책이 없다.
- **OpenUncensored([HN](https://news.ycombinator.com/item?id=51097527) 688점):** 거부 기능을 없앤 모델을 모은 유료 API다. 성능은 자체 측정이고 데이터 보관 정책은 확인하지 못했다. 업무 데이터는 넣지 않는 편이 낫다.
- **바이브 코딩 논쟁:** [오픈소스라도 믿지 말라는 글](https://unixdigest.com/articles/be-careful-you-cannot-trust-vibe-coded-projects-even-if-they-are-open-source.html)(HN 239점)과 [개발자 숙련 저하를 다룬 글](https://johncodes.com/archive/2026/12-29-im-angry/)(151점)이 함께 올랐다. 뒤 글의 원문 "My Go and Rust skills have dramatically atrophied".

### 직전 판 후속

- **Ansible Galaxy:** [Lava](https://lava.security/blog/ansible-galaxy-zero-day-breach)가 자격 증명이 공개 로그에 노출됐다고 밝혔다. 원문 "In total, the logs exposed 31 Galaxy API tokens, 62 GitHub user tokens, the production database password". 실제로 쓰였는지는 미확인이고 공식 원인 발표도 없다. GitHub로 로그인한 적이 있으면 OAuth 권한을 철회한다.
- **HaloPSA:** Halo가 실제 공격을 [확인했다](https://thehackernews.com/2026/12/halo-confirms-hackers-are-exploiting.html). 자체 호스팅이면 2.250.115(안정) 또는 2.264.9(베타)로 올린다.
- **Amazon Health AI:** 직전 판은 고쳐졌다고 썼지만, 연구진은 업데이트 뒤에도 문구를 바꾸면 비슷한 답이 나왔다고 주장한다([The Decoder](https://the-decoder.com/amazons-health-ai-points-out-potential-security-flaws-in-its-own-code/)). Amazon은 과장이라고 반박한다.
- **진전 없음:** Mistral 권고 페이지에는 Vibe 침해가 여전히 없다. browser-use 수정판과 AdalFlow 유지보수자의 답도 나오지 않았다.
- **집계(직접 셈):** 전역 GHSA는 reviewed 24건(AI 제품 0건), unreviewed 811건, malware 64건이다. CISA KEV 추가 4건은 AI와 무관하다.

## 써볼 만한 도구

### 1. OpenCode 2.7.0: 업데이트 전에 권한 규칙부터 본다 (공식, 08:51 UTC)

- **한 줄 설명:** 오픈소스 코딩 에이전트의 새 판이다. Code Mode 스크립트가 OpenCode 자체 API를 부를 수 있다.
- **추천 이유:** 서브에이전트가 자기 백그라운드 작업이 끝난 뒤에 보고하고, 컨텍스트를 압축해도 진행 중인 작업이 기록에 남는다. 긴 병렬 작업에 유리하다.
- **설치:** `npm i -g @opencode/cli@latest` ([릴리스](https://github.com/anomalyco/opencode/releases/tag/v2.7.0)). 옛 패키지 `opencode-ai`로는 2.x가 깔리지 않는다.
- **함정:**
  - **셸을 막아 둔 에이전트도 이 API는 부를 수 있다.** 릴리스 원문 "Add an `opencode_api` rule if you restrict `shell` or run locked-down custom agents."
  - 설정에 남은 옛 실험 플래그는 무시된다. 꺼 둔 기능이 켜질 수 있다.

### 2. Kanti TTS: 엔진까지 254KB인 영어 음성 합성 (제작자 발표, HN 207점)

- **한 줄 설명:** [README](https://github.com/kantiai/kanti-tts) 원문 "English text to speech in 254 KB, engine included. Plain C99, no memory allocation, 24 kHz sound, Apache-2.0."
- **추천 이유:** 서버와 API 키 없이 브라우저, Python, 마이크로컨트롤러에서 돈다. [웹 데모](https://kantiai.com/#try)로 먼저 들어 볼 수 있다.
- **설치:** `python -m pip install kanti-tts` 후 `python -m kanti_tts "Hello there." out.wav`
- **함정:** 영어 여성 음성 하나뿐이다. 드문 이름은 3개 중 1개 넘게 틀린다고 제작자가 밝혔다. ESP32-C3에서는 1초 분량을 만드는 데 약 6초가 걸린다.

### 3. Marlin-4B: 2.6GB짜리 로컬 모델. 제목의 "Gemma 12B"는 3세대다 (자체 측정, HN 411점)

- **한 줄 설명:** Qwen3.5-4B를 추가 학습해 짧게 추론하도록 만든 모델이다(Apache-2.0).
- **추천 이유:** 메모리가 적은 노트북에서 짧은 질의응답용으로 가볍다. M4 Max에서 초당 약 115토큰이다.
- **설치:** `ollama run hf.co/SimeronAI/Marlin-4B --hidethinking` ([저장소](https://github.com/simeronAI/marlin))
- **함정:** 제작자가 나중에 추가한 표에서는 **Gemma 4 12B가 평균 78.0으로 Marlin-4B의 66.0을 앞선다.** 비교 모델은 모두 추론을 끄고 쟀다. 코딩 에이전트용으로 학습한 모델도 아니다.

### 4. 짧게

- **LibreChat [v0.9.0](https://github.com/danny-avila/LibreChat/releases/tag/v0.9.0)(18:38 UTC, 프리릴리스):** 프로젝트 공유와 Slack 에이전트가 들어왔다. 올리기 전에 v0.8.9 서버를 모두 멈춰야 한다. 리버스 프록시 뒤라면 `TRUST_PROXY`를 직접 지정한다(기본값이 1에서 0으로 바뀜).
- **Chorus Review(Show HN 52점):** 에이전트가 만든 변경을 실행 화면, 설계도, 코드로 나눠 [검토하는 서비스](https://buildwithchorus.com/review)다. 변경 요청 50개까지 무료다. 호스팅 서비스라 회사 코드는 보안 검토 뒤에 연결한다.
- **Qwen Code [v0.34.0](https://github.com/QwenLM/qwen-code/releases/tag/v0.34.0)(01:00 UTC):** 파서와 bash가 다르게 해석하는 명령은 승인을 받도록 바뀌었다.
- **diffusers [0.44.0](https://github.com/huggingface/diffusers/releases/tag/v0.44.0)(05:29 UTC):** `diffusers serve`로 이미지 모델을 HTTP로 연다. 원문 "has no built-in authentication"이니 외부에 그대로 열지 않는다.
- **Opus 5.6에서 컨텍스트 압축이 달라졌다는 분석:** [Drew Breunig](https://www.dbreunig.com/2026/12/29/can-you-master-a-tool-you-can-t-understand.html)이 자기 Claude Code 로그를 비교했다. 요약에 코드 조각이 든 비율이 56%에서 9%로 줄었다. 한 사람의 로그이고 Anthropic의 확인은 없다. 긴 세션에서 지시가 흐려지면 `/clear` 뒤 직접 쓴 요약으로 시작해 볼 만하다.
- **새 판 없음:** Claude Code(2.1.358), Codex 정식(0.180.0), Gemini CLI, MCP Python·TS SDK, FastMCP(4.2.12), Ollama, vLLM.

### 다가오는 마감

| 날짜 | 내용 |
|---|---|
| 12-30 | [Copilot 코드 리뷰](https://blog.github.com/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization) 비용이 기본으로 조직에 청구된다(Business·Enterprise에서 따로 고르지 않은 경우) |
| 12-31 | [Jules](https://jules.google/docs/changelog) 종료 |
| 12-31 | [Codestral 25.08](https://docs.mistral.ai/getting-started/models/) 종료. `codestral-latest`도 같은 행에 있고 대체 모델 칸은 비어 있다. 별칭만 쓰는 코드도 확인한다 |
| 2027-01-15 | Gemini `base_environment` 제거(직전 판) |
| 2027-02-01 | 외부 AI 에이전트는 Google Workspace 데이터에 MCP 서버나 전용 CLI로 접근해야 한다. 내부용은 [예외다](https://developers.google.com/workspace/guides/quota-usage-tiers) |

## 주목할 점

- **AI 연구소가 공격 표적이자 해명 당사자가 됐다.** Google이 가중치 포함 여부와 침입 경위를 추가로 밝히는지, Anthropic이 모바일 수집 범위와 삭제 완료를 알리는지 지켜본다. 2월 9일 청문회에서 두 사안이 함께 나올 수 있다.
- **랭글랜즈 증명은 남은 검사보다 사람의 읽기가 관건이다.** 정의 3만 7천여 줄이 원래 가설과 같은지 확인되기 전에는 "증명 주장"으로 봐야 한다.

## 조사 제약

- **원문을 못 연 소스:** NYT, FT, The Information, Reddit, Unit 42 원 보고서. The Hacker News와 CoinDesk는 텍스트 변환본이나 요약으로 읽었다. Wayback이 막혀 Anthropic 지원 문서의 수정 이력은 대조하지 못했고, 문서의 수정 시각으로 대신했다.
- **직접 재현하지 않은 것:** Lean 증명 검사, 취약점과 악성 패키지의 동작, 도구 실행. 모델 성능 수치는 대부분 제작자나 벤더의 자체 측정이다.
- **확인하지 못한 것:** OpenAI의 이용 한도 리셋(매체 제목만 확인), The Information이 말한 Opus "새 데이터 정책"의 내용, "Glistening Summit" 코드의 실제 실행 여부, 칩 수출통제법 발효.
- **조사하지 못한 후보:** DeepSeek 장애와 OpenRouter 점유율, 중국 AI법 전문, Claude Duet, 국내 연구소 뉴스룸, Lantern VPN 서명키, mailcow.
