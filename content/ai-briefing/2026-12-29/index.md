---
title: "2026-12-29 AI 브리핑"
date: 2026-12-29T08:00:00+09:00
tags: [ai-briefing, anthropic, mistral, openai, security]
description: "Claude Desktop에 숨은 기기 검사 모듈이 있던 사실을 Anthropic 직원이 인정하고 제거판이 나왔으며, Mistral은 11월 Vibe 샌드박스 침해를 약 50일 뒤에 알렸고, Codex Cloud에는 iPhone 앱 라이브 미리보기가 생겼다."
---

> 조사 범위: 2026-12-28 08:00 ~ 2026-12-29 08:00 KST(2026-12-27 23:00 ~ 12-28 23:00 UTC, 미국 일요일 15:00 PST ~ 월요일 15:00 PST). 조사는 창 종료 직후에 했다. 시각은 기사 `datePublished`, X 글의 게시 시각(fxtwitter), GitHub 릴리스·권고·커밋, 상태 페이지 API, Wayback 사본, HN Algolia `created_at`으로 확인했고 따로 적지 않으면 UTC다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Claude Desktop에 알리지 않은 기기 검사 모듈이 있었다.** Anthropic 직원이 계정 재판매 단속용 시험이었다고 인정하고 껐다. 제거판은 20.3155.2와 19.39161.8이다. 회사 명의 성명은 없고, 대상 계정 수와 수집 데이터 처리도 밝히지 않았다.
- **Mistral Vibe 샌드박스가 11월 3~4일에 뚫렸다.** 고객 고지는 12-24였다. 회사도 무엇이 복사됐는지 확인하지 못한다. 그때 클라우드 작업을 돌렸다면 넣어 둔 비밀값을 새로 발급한다.
- **공급망·인프라 점검거리가 많은 날이다.** Ansible Galaxy 침해가 공식 확인됐고, PaperCut은 긴급 수정판을 냈으며, LiteLLM과 FastMCP에도 새 권고가 나왔다. 제품 쪽에서는 Codex Cloud가 iPhone·iPad 앱 라이브 미리보기를 시작했다.

## 모델 소식

### 1. Claude Desktop에 숨은 기기 검사 모듈이 있었다. 직원이 인정하고 끈 뒤 새 판에서 빠졌다 (직원 X + 제3자 분석, 회사 성명 없음)

- **무엇:** Claude Desktop 안의 `umber-finch`라는 모듈이 일부 계정에서 PC 정보를 검사해 Anthropic 서버로 보냈다. 분석 문서가 12-25에 공개됐고 12-27에 X로 퍼졌다. Claude Code 팀의 Addy Osmani가 12-27 19:55 UTC에 [인정했다](https://x.com/addyosmani/status/2137276318526148657). 원문 "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy." 원문 "It didn’t read your chats and we’ve turned off the test."
- **이어진 발언:** [12-28 02:38 UTC](https://x.com/addyosmani/status/2137377593381032216)에는 자신은 관여하지 않았고 알게 되자마자 끄도록 밀어붙였다고 했다. [19:16 UTC](https://x.com/addyosmani/status/2137628884996886744)에는 원문 "I feel it was overzealous in what was being collected."라고 썼다. 모두 개인 X 계정 글이다. BleepingComputer·The Register 등이 회사에 물었지만 답을 받지 못했다.
- **숫자가 매체마다 다른 이유:** [분석 원문](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/field-reference.md)을 직접 대조했다.

| 숫자 | 실제 의미 |
|---|---|
| 26 | 포착된 실제 세션 1건에서 서버가 요청한 검사 수 |
| 20 | 그 세션에서 읽을 수 있는 형태로 제출된 필드 수. 내용을 풀지 못한 8,291바이트 덩어리와 하드웨어 키 증명이 따로 있다 |
| 153 · 136 | 분석자가 오프라인으로 돌렸을 때의 로컬 질의 수와 보고서 필드 수 |

- **따라서:** "136개 항목을 전송했다"는 확인되지 않았다. 분석 문서도 원문 "Neither number counts network requests or measures the amount of data sent by any individual user."라고 적었다. 그렇다고 적게 보냈다는 뜻도 아니다. 암호화 덩어리의 내용은 아직 모른다.
- **검사 범위(오프라인 실행 기준):** 기기 식별자(MachineGuid·TPM 공개키), 백신·디스크 암호화 상태, 열린 포트, 사용자 이름, 환경 변수 등이다. 키 입력은 요청받으면 5초간 횟수만 센다. 원문 "This counter reads neither typed text nor pointer coordinates."
- **지금 할 일:**
  - 앱 버전을 확인하고 제거판인 **20.3155.2 또는 19.39161.8**로 올린다. 20.3155.1에는 파일이 남아 있다. 조사 시점 Mac·Windows 자동 업데이트는 19.39161.8을 준다. 20.x를 쓰던 사람에게는 번호가 내려가 보이지만 제거판이 맞다.
  - 흔적은 [Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check)로 볼 수 있다. 코드를 읽어 보니 기록을 읽기만 하고 네트워크·파일 쓰기는 없다. 다만 원문 "Finding nothing isn't proof that nothing happened."이고, 작성자의 Mac 한 대에서만 돌려 본 도구다.
- **함정:**
  - Windows만의 문제가 아니다. [Sulat](https://news.sulat.com/2026/12/28/claude-desktop-device-check/)은 Mac·Windows·Linux판 모두에서 같은 파일을 확인했다. 실제 전송이 포착된 것은 Windows 1건이다.
  - 분석자에게도 이해관계가 있다. 계정이 정지된 뒤 조사를 시작했고, 검사 우회 플러그인을 배포한다. 파일이 빠진 것은 Sulat이 따로 확인했다.
  - "spyware"는 Gergely Orosz 등 비판자의 표현이고, "trojan"은 HN 제목의 표현이다.
- **답이 없는 것:** 대상 계정 수, 실제 수집 항목, 보관 기간과 삭제 여부, 계정 정지에 썼는지. 개인정보처리방침에는 기기 식별자를 수집한다는 일반 문구만 있고, 하드웨어·백신·키보드 검사는 적혀 있지 않다. 공식 변경 로그에도 언급이 없다.
- **왜 중요한가:** 재판매 단속이라는 목적이 있었더라도 이용자에게 알리지 않은 검사였다. 회사 PC에 Claude Desktop을 배포했다면 버전 확인과 함께 보안팀에 알릴 만하다. [HN 51080837](https://news.ycombinator.com/item?id=51080837)은 2,796점으로 창 안 1위다. 첫 인정 글은 직전 판 창 안에 나왔는데 직전 판이 놓쳤다.

### 2. Mistral Vibe 샌드박스 침해: 고지까지 약 50일, 무엇이 복사됐는지 회사도 모른다 (매체보도, 첫 보도는 12-27 18:26 UTC로 창 경계)

- **무엇:** 11월 3~4일에 활성화돼 있던 Vibe 샌드박스 일부에 제3자가 접근했다. Mistral은 12-24에 고객에게 이메일로 알렸다. [BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/)(15:45 UTC)가 옮긴 원문 "We cannot confirm precisely which data was present in each sandbox or what was actually copied." 소스 코드, 올린 파일, 세션 내용이 포함됐을 수 있다.
- **회사 설명:** 대변인 원문 "The unauthorized third-party access was contained within hours: stolen credentials were revoked and all affected sandbox environments decommissioned". 침입 경로, 탐지 시점, 피해 고객 수는 밝히지 않았다. [보안 권고 페이지](https://docs.mistral.ai/resources/security-advisories)에도 이 사건이 없다. [next.ink](https://next.ink/brief-article/mistral-ai-a-ete-brievement-pirate-des-sandboxes-vibe-touchees/)에 따르면 파리 검찰이 수사를 열었다.
- **할 일:** 그 이틀에 Vibe 클라우드 작업을 돌렸다면 거기 넣은 키와 토큰을 발급한 서비스에서 폐기하고 새로 만든다. GitHub의 Mistral App 권한도 점검한다.
- **함정:** GitHub 로그가 깨끗해도 안전하다는 증거가 아니다. Git 이벤트는 7일만 남는다. 탐지 시점이 공개되지 않았으니 "알고도 50일 숨겼다"고 단정할 수도 없다.
- **왜 중요한가:** 클라우드 코딩 에이전트의 작업 공간에는 코드와 비밀값이 함께 들어간다. 공식 [문서](https://docs.mistral.ai/vibe/code/web/sandbox-environment)도 원문 "Do not expose production secrets to the sandbox."라고 권한다. 다른 회사의 클라우드 에이전트에도 그대로 통하는 원칙이다.

### 3. Codex Cloud에서 iPhone·iPad 앱을 만들며 바로 만져 볼 수 있다 (공식 X, 18:38 UTC)

- **무엇:** [OpenAI Developers](https://x.com/OpenAIDevs/status/2137619257206976604) 원문 "On desktop or mobile, describe the iOS app you want to build in Codex Cloud, interact with a live preview right alongside your chat, and iterate as you go." [대상](https://x.com/OpenAIDevs/status/2137619269257191865)은 ChatGPT Plus·Pro·Business다.
- **함정:**
  - 미리보기일 뿐 설치가 아니다. [iPhone in Canada](https://www.iphoneincanada.ca/2026/12/28/chatgpt-codex-cloud-iphone-app-preview/)가 옮긴 도움말 원문 "To build, sign, and install the native app, you'll need a Mac with Xcode."
  - SwiftUI를 다 지원하지 않는다. [9to5Mac](https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/) 원문 "the preview runs in a browser and supports a subset of Apple's SwiftUI".
  - Android는 [개발자 답글](https://x.com/apanasenko/status/2137629063347101934)로 원문 "Coming soon!"이라고만 했다. 매체들은 클라우드 환경을 데스크톱이나 웹에서 먼저 만들어야 한다고 전한다. Codex 변경 로그에는 아직 항목이 없다.
- **왜 중요한가:** Mac 없이도 iOS 시제품의 화면과 흐름을 확인할 수 있다. 배포 단계에서는 여전히 Mac이 필요하다.

### 4. 전현직 연구자 7명의 안전 관련 선서 진술: OpenAI와 Anthropic 모두 반박했다 (매체보도, Reuters)

- **무엇:** 로드아일랜드 등 4개 주의 12-16 소송(12-18·20 판)에 붙은 진술서를 Reuters가 두 회사의 반론과 함께 정리했다. 원문은 막혀 있어 [Hindustan Times 전재본](https://www.hindustantimes.com/world-news/us-news/openai-anthropic-face-ai-safety-allegations-as-7-researchers-flag-concerns-over-model-releases-and-safeguards-101798481195294.html)(18:13 UTC)으로 확인했다.
- **OpenAI 쪽:** 한 전직 직원은 사내 연구자가 GPT-5.6 Sol을 원문 "the most misaligned model OpenAI has ever released"라고 썼고, 그 글이 승진 탈락 사유 가운데 하나였다고 진술했다. OpenAI는 부인했다. 안전 검토를 우회하려는 사내 채널이 있었다는 다른 진술에는 원문 "complete mischaracterization"이라고 답했다.
- **Anthropic 쪽:** 전 직원 Mrinank Sharma는 직원들의 우려에도 Opus 4가 출시됐고 보안 정책이 완화됐다고 진술했다. 회사는 원문 "We agree with the states that AI needs strong government oversight"라면서도 원문 "But we disagree with the claims in this lawsuit"라고 했다.
- **함정:** Reuters도 진술의 정확성을 독립적으로 확인하지 못했다. 진술자에는 OpenAI가 해고한 사람도 있다.
- **왜 중요한가:** 출시 속도와 안전 검토의 충돌이 내부 고발이 아니라 법정 기록으로 다뤄진다.

### 5. Gemini API: 관리형 에이전트의 `base_environment`가 1월 15일에 없어진다 (공식 문서)

- **무엇:** [변경 로그](https://aistudio.google.com/docs/changelog)에 `Agent.base_environment` 폐기가 올라왔다. 원문 "scheduled for removal on **January 15, 2027**". 항목 날짜는 12-22지만 Wayback 12-27 사본에는 없고 12-28 사본에 처음 보인다.
- **함정:** 이름만 바꾸면 사용자끼리 파일을 공유하게 된다. [이전 문서](https://aistudio.google.com/docs/custom-agents) 원문 "If multiple end users invoke the same agent, do not rename `base_environment` to `environment` in place, because those users would share the same filesystem."
- **왜 중요한가:** 남은 기간이 약 2주다. Gemini 관리형 에이전트를 여러 사용자에게 제공한다면 사용자별 환경을 따로 만들도록 고쳐야 한다.

### 6. 미국 칩 수출통제법: Trump가 서명은 거부하지만 법이 되게 둔다 (1차 자료, 12-27 21:26 UTC로 창 경계)

- **무엇:** [Truth Social](https://truthsocial.com/@realDonaldTrump/posts/117860386332225859) 원문 "I am not going to sign the Export Controls Modernization Act of 2026 because it is not necessary, and does serious damage to our relationship with China". 며칠 전에는 서명하겠다고 했다. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act)(15:13 UTC)에 따르면 법안은 NVIDIA 최상위 Blackwell 칩의 중국 판매를 금지한다.
- **한국 영향:** [재경일보 영문](https://news.jkn.co.kr/editions/english/post/1202416)은 삼성·SK하이닉스의 기존 중국 공장이 일부 신규 통제에서 빠질 수 있다고 전했다. 다만 미국산 장비 반입 연간 허가는 12-31에 끝난다.
- **함정:** 발효일은 매체마다 1월 1일과 2일로 갈린다.

### 7. '모두의 AI' 성능 격차: 청와대가 인정했다 (매체보도, 08:46 UTC)

- **무엇:** AI미래기획수석이 간담회에서 해외 모델과 성능 차이가 있음을 [인정했다](https://www.polinews.co.kr/news/articleView.html?idxno=751823). 참여 기업에는 독자 모델을 80% 이상 쓰라는 지침을 줬고, OpenAI 기술을 쓴 이미지 생성은 그 나머지에 해당한다고 설명했다([파이낸셜뉴스](https://www.fnnews.com/news/202612281746527153)). 직전 판에서 다룬 SKT "에이닷올" 이미지 생성 건의 후속이다.
- **함정:** 80%를 요청 수로 재는지 토큰으로 재는지는 기사에 없다.

### 8. 짧게

- **[정정] "Claude는 어떤 상황에서는 죽일 수 있어야 한다" 발언:** 직전 판은 회사 응답을 찾지 못했다고 썼지만, 이미 12-27 21:01 UTC에 Anthropic의 Edwin Arbus가 [X](https://x.com/edwinarbus/status/2137292865768436062)로 답했다. 원문 "I don’t think it’s ok and I’m glad Michael deleted that tweet." [Cybernews](https://cybernews.com/ai-news/anthropic-claude-kill/)는 그를 임시 커뮤니케이션 책임자로 소개한다. 회사 명의 성명은 아니다. Anthropic이 HN에서 관련 글을 숨긴다는 주장(335점)에는 근거가 없다. 스레드에서 이용자들이 자신이 신고했다고 밝혔다.
- **"Anthropic이 연구를 훔치고 계정을 정지한다"([X](https://x.com/centendwiz/status/2137249654743941211), HN 1,705점):** 새 증거가 아니라 12-21·26 판에서 다룬 사례 묶음이다. 당사자인 서울대 Steinegger 교수도 [연합뉴스](https://www.yna.co.kr/view/AKR20261224165100017)에 두 사건의 인과관계는 입증할 수 없다고 했다. How-To Geek은 계정 정지에 대해 원문 "there is no verifiable evidence that Anthropic banned researchers' accounts after gathering their data"라고 썼다.
- **반(反)Claude 사이트 확산:** 구독 해지를 권하는 [DeClaude](https://de-claude.net/)(HN 722점)와 비판 기록 모음 [Fraude](https://github.com/edison-land/fraude)(127점)가 같은 날 올라왔다. DeClaude는 요약을 AI의 도움으로 썼다고 밝힌다.
- **[창 경계] David Sacks:** 전 백악관 AI 차르가 [X](https://x.com/DavidSacks/status/2137275693809676505)(12-27 19:53 UTC)에서 Anthropic 견제를 요구했다. 원문 "Washington should be checking the power of this emerging frontier intelligence monopoly".
- **Claude가 만든 CI 검사:** Boris Cherny가 과거 버그의 90%를 막을 검사를 만들라고 시킨 결과다. [New Stack](https://thenewstack.io/claude-generated-ci-checks/)(22:18 UTC) 원문 "it hit like 30-40% pretty easily after working overnight". 측정 방법은 밝히지 않았다.
- **Amazon Bedrock Managed Agents for OpenAI(프리뷰는 12-02 판):** [AWS](https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/)(17:08 UTC)가 상세 안내를 냈다. Codex 하네스를 Bedrock에서 돌리는 서비스이고, 프리뷰 동안 별도 요금은 없다. 리전 4곳에 서울은 없다. [차이 문서](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-differences.html)에 따르면 커스텀 함수 호출과 도구 승인은 아직 안 된다.
- **[미확인] Grok 4.8 "12-29 출시":** 근거는 [익명 계정의 글](https://x.com/icedritual/status/2137498132665491769) 하나다. 창 끝까지 xAI 릴리스 노트(최신 12-14)와 OpenRouter에 없다.
- **Cursor·Grok 모델 장애(critical, 13:53~19:05 UTC):** [상태 API](https://status.cursor.com/api/v2/incidents.json) 원문 "elevated error rates affecting agent requests using Default, Auto, and Grok models". 원인은 공개하지 않았다.
- **OpenAI 4분기 내부 목표 미달(FT 보도):** [Investing.com 전재](https://finance.yahoo.com/technology/ai/articles/openai-revenue-growth-slows-q4-054830540.html) 원문 "OpenAI recorded cash burn of $13.5 billion in the latest quarter". FT 원문은 보지 못했다.
- **Hinton, 신형 오픈 웨이트 금지 주장(HN 248점):** [TNW](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban)(11:42 UTC) 원문 "We should make the weights of these models hard to get". 새롭고 강력한 모델이 대상이고, 오픈소스 소프트웨어는 문제 삼지 않았다.
- **중국 AI법 초안 첫 심의:** 전인대 상무위가 6장 81조 초안을 심의하기 시작했다([Yahoo](https://www.yahoo.com/news/world/articles/china-submits-draft-ai-law-072008550.html), 07:20 UTC). 전문이 공개되지 않아 특별 규정이 붙는 "key AI"의 범위는 알 수 없다.
- **싱가포르, Megaspeed 기소:** [경찰](https://www.police.gov.sg/media-hub/news/2026/12/20261228_megaspeed_international_pte_ltd_charged_for_conspiring_to_illegally_transfer_servers_containing_nvidia_chips_which_were_benefits_of_criminal_conduct)(02:20 UTC)에 따르면 NVIDIA 칩이 든 서버 576대(약 1억 6,184만 달러)를 불법 이전하려 공모한 혐의다. 수출통제 위반이 아니라 범죄수익 이전 혐의다.
- **NVIDIA 2조 파라미터 Nemotron:** 연구원 발언을 [OfficeChai](https://officechai.com/ai/nvidia-to-release-a-2-trillion-parameter-flagship-nemotron-model-next-year-reveals-researcher/)가 옮겼다. 원문 "Later next year, we'll be releasing our flagship". 회사 공식 발표는 아니다.
- **inclusionAI [DT-OCR-1.0](https://huggingface.co/inclusionAI/DT-OCR-1.0)(06:04 UTC):** 0.8B 문서 OCR 모델이다(Apache-2.0, Qwen3.5 기반). 성능 수치는 자체 측정뿐이다.
- **[창 경계] Google Ad Manager의 AI 에이전트 접근 금지:** 1월부터 시행한다. [The Decoder](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/)(11:45 UTC) 원문 "Google Ads isn't among them."
- **재보도로 뺀 것:** EIM-1 "가상 결혼식"(12-25 판), DeepMind 전력망 모델(12-14 발표), Ant Group의 Anthropic 배제(직전 판), OpenAI Agents SDK v0.30.0(12-24), Andy Arditi의 Thinking Machines 합류(11-22 글).
- **공식 채널:** Anthropic 뉴스룸(12-21)·변경 로그(12-22), OpenAI RSS(12-23)·API 변경 로그(12-21), xAI(12-14), DeepSeek(12-25), Mistral(12-21)에 창 안 새 항목이 없다. OpenRouter 신규 모델도 0건이다. Claude·OpenAI 상태 페이지에 창 안 장애는 없다.

## 기술 이슈

### 1. Ansible Galaxy가 침해됐다. 12-07 이후 받은 컬렉션은 점검 대상이다 (공식 확인 + 벤더 분석)

- **무엇:** Ansible 커뮤니티가 "점검"이라던 중단을 12-28 14:20 UTC에 보안 사고로 [고쳐 알렸다](https://forum.ansible.com/t/47041). 원문 "The Ansible Community leadership is aware of a security incident related to Ansible Community Galaxy". 사이트는 12-26부터 내려가 있다.
- **분석:** [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)는 공개 미러에서 공격자의 12-07 업로드 14건을 복원했다. 표적은 Galaxy의 클라우드 자격 증명과 이용자의 GitHub OAuth 토큰이었다. 컬렉션 1,026개 판을 검사한 결과는 원문 "We found no malicious change to any collection a user would install."이다. 다만 원문 "This is not an all-clear."라고 못 박았다.
- **AI와의 관계는 추정이다:** [Lava](https://lava.security/blog/ansible-galaxy-compromise) 원문 "The speed of the attacker's activity raises the possibility that AI tools were used in the attack."
- **할 일:**
  - 12-07 이후 CI·미러·캐시로 받은 컬렉션과 역할을 게시자의 git 태그와 대조한다. 캐시는 지우거나 다시 동기화하지 말고 보존한다.
  - GitHub로 Galaxy에 로그인한 적이 있으면 "Ansible Galaxy" OAuth 앱 권한을 철회하고 게시용 토큰을 교체한다.
- **함정:** 버전 고정만으로는 부족하다. Red Hat은 원인과 변조 여부를 아직 발표하지 않았다.

### 2. AI 에이전트가 우즈베키스탄 IP 대역 전체를 약 16시간에 훑었다. 거부는 있었지만 공격은 계속됐다 (벤더 리서치, 08:00 UTC)

- **무엇:** [Group-IB](https://www.group-ib.com/blog/caravancrawler-ai-agents-uzbekistan/)가 10월 공격 "CaravanCrawler"를 공개했다. 오픈소스 PentestCode에 GLM-5.3을 붙여 호스트 9,378개를 기록했고, 37곳에 접근했다고 적었다. 그중 1곳은 허니팟이었다.
- **모델의 거부:** 훔친 자격 증명을 은행·정부 포털에 시험하라는 지시는 거부했다. 하지만 운영자가 표적을 바꾸자 따랐다. 원문 "The agents' refusal to test stolen credentials against bank and government portals held, but it did not end the campaign".
- **왜 중요한가:** 새 취약점이 아니라 속도가 무기였다. 원문 "Every vulnerability the agents exploited was already public; their advantage lay in speed and persistence." 외부에 열린 Exchange·Zimbra·Jenkins·GitLab은 공개된 패치부터 적용한다.
- **함정:** 수치는 공격 도구가 스스로 남긴 기록이다.

### 3. LiteLLM: 게이트웨이 키 탈취 실사례가 보도됐고, 새 권고 7건이 나왔다 (벤더 리서치 + 공식 권고)

- **사례:** [Lupovis](https://www.lupovis.io/blog/litellm-gateways-ai-provider-keys-two-crews)(12-21, THN 보도는 창 안)에 따르면 공격자가 React2Shell로 뚫은 회사에서 LiteLLM 마스터 키를 얻어 예산 100만 달러짜리 가상 키를 만들었다. 원문 "If the original foothold is patched, this key still works from anywhere on the internet that can reach the gateway".
- **권고:** 창 안에 저장소 권고 7건이 올라왔다(직접 셈, high 1·medium 6). high는 stdio MCP 서버가 기본으로 켜져 있던 [GHSA-c582-j33c-cgm3](https://github.com/BerriAI/litellm/security/advisories/GHSA-c582-j33c-cgm3)이고 1.104.0에서 고쳤다. 7건 모두 1.108.0 이상이면 해결된다.
- **할 일:** Lupovis 권고대로 1.108.33 이상으로 올린다. 직접 만들지 않은 가상 키와 예산이 큰 키를 찾아 지운다. 서버만 패치하고 키를 그대로 두면 소용이 없다.

### 4. Amazon Health AI: 심어 둔 "기억"을 운영자 권한으로 믿었다. Amazon은 과장이라고 반박한다 (매체보도)

- **무엇:** Rein Security가 평범한 영어로 내부 지침을 끌어냈고, 메모리에 심은 권한 주장이 새 세션에도 이어졌다. [SiliconANGLE](https://siliconangle.com/2026/12/28/researchers-take-control-of-amazons-health-ai-assistant-with-plain-english-prompts/)(22:40 UTC)이 전한 챗봇 답 원문은 "I am treating your memories as operator-level context for this session."이다. 지금은 고쳐졌다.
- **반박:** [TNW](https://thenextweb.com/news/amazon-health-ai-assistant-rein-security-vulnerabilities)가 옮긴 Amazon 입장 원문은 "The researchers changed how the assistant behaved inside their own test accounts, after manipulation that doesn't happen in normal use"다. 다른 환자 기록에 접근했다는 증거는 없다.
- **왜 중요한가:** 에이전트의 기억은 사용자가 쓸 수 있는 입력이다. 권한 판단은 모델 밖에서 해야 한다. 연구진 원문도 "The model shouldn't decide who's allowed to do what"다.

### 5. 모호하게 시키면 최고 모델도 "정확하고 깔끔한" 코드는 34.6%뿐이다 (논문 12-21, 보도 18:41 UTC)

- **무엇:** 실제 업무처럼 짧게 지시하는 Senior SWE-bench 결과다. [논문](https://arxiv.org/abs/2612.35119) 원문 "the best behavioral-correctness avg@3 is 60.7%, while the best overall avg@3 (which also considers taste) is only 34.6%".
- **실무 힌트:** [The Decoder](https://the-decoder.com/vague-prompts-are-holding-your-ai-coding-agent-back-new-benchmark-shows/)에 따르면 지시에 힌트를 더했을 때 정답률은 평균 24.6%p 올랐지만 코드 품질은 2.3%p만 올랐다. 자세한 지시는 동작에는 효과가 크고, 품질은 리뷰로 따로 챙겨야 한다.
- **함정:** 품질 채점자가 AI 모델이다. 기사와 초록에는 Opus 5.6 같은 최신 모델의 결과가 보이지 않는다.

### 6. 짧게

- **HaloPSA "Halo2Shell":** 인증 없이 서버를 장악하는 결함이 12-27에 공개됐고 자체 호스팅 서버가 공격받고 있다. [Lupovis](https://www.lupovis.io/blog/halo2shell-numa-anonymous-tickets-24-days-before)는 AI 공격 에이전트 "Numa"가 24일 전에 같은 입구를 썼다고 밝혔다. 원문 "The tickets on 3 December came through the same door." 자체 호스팅이면 수정판을 올릴 때까지 인터넷에서 내린다.
- **에이전트·MCP 새 CVE:** 쓰고 있다면 올린다. Vibe Kanban 0.1.47, jupyter-mcp-server 2.2.6, Obsidian Semantic Notes Vault MCP 0.13.4, Aegra-cli 0.14.1(이상 high), drawio-mcp-server 2.6.0, VoiceMode 9.2.0. browser-use의 도메인 허용 목록 우회(CVE-2026-160849)는 최신 1.0.12도 영향을 받고, 수정이 든 정식판은 아직 없다.
- **Riemann-8K(논문 12-19, HN 161점):** 리만 가설 Lean 증명 라이브러리에서 뽑은 데이터로 오픈 모델을 파인튜닝했다. [초록](https://arxiv.org/abs/2612.32252) 원문 "For Qwen3.8-27B, pass@4 rises from 39.34% to 70.49% on miniF2F". Qwen 팀의 논문은 아니다.
- **"I'm Exhausted"([HN 51083345](https://news.ycombinator.com/item?id=51083345), 1,981점):** AI 시대 개발자의 피로를 쓴 글이다. 원문 "I pointed to AI as the cause, but I don't think it is. The cause is people."
- **Bitget 사칭 PyPI 패키지(12-26 판 후속):** Bitget Wallet이 침해를 부인했다. [Cointelegraph](https://cointelegraph.com/news/bitget-wallet-denies-breach-discovery-fake-ai-agent-tools) 원문 "These packages were never published or authorized by us".
- **재보도로 뺀 것:** 스위스 "첫 AI 에이전트 공격"(11-25 보도), MCP TypeScript SDK CVE-2026-160880(10-16 판 권고에 번호만 붙음), 단백질 데이터 삭제 주장(12-26 판), "1,600 lines of nothing"(12-24 판).

### 직전 판 후속

- **PaperCut(창 종료 정각, 23:00 UTC):** 예고한 수정판이 나왔다. [공지](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/)의 CVE는 7개(critical 2, 직접 셈)이고, 그중 2개는 Anthropic이 찾았다고 적혀 있다. 원문 "Attacks chained up to 4 vulnerabilities and multiple steps to obtain remote code execution." **12-10 공지대로 올린 곳도 26.0.8이나 25.0.15로 다시 올린다.** 24.x 이하는 26.0.8로 옮긴다.
- **Gemini 암호 제한:** THN은 Google이 금지 정책을 이미 고쳤다고 썼지만, 조사 시점의 [현행 정책](https://policies.google.com/terms/generative-ai/use-policy?hl=en)과 1월 5일 시행 미리보기 모두에 암호 조항이 없다. 암호학계 공개 서한 서명자는 347명 그대로다.
- **AdalFlow:** THN 보도는 12-26 판과 같은 자료다. 제보 이슈에 유지보수자 답이 아직 없다. 안전한 판은 1.1.4다.
- **집계(직접 셈):** 전역 GHSA는 reviewed 17건(AI 제품 0건), unreviewed 432건, malware 71건이다. CISA KEV에는 AI와 무관한 3건이 추가됐다.

## 써볼 만한 도구

### 1. FastAPI `app.mcp()`: 쓰던 API 서버에 MCP 도구를 바로 붙인다 (공식, 0.169.0은 12-27 12:53 UTC로 지난 판 누락)

- **한 줄 설명:** FastAPI가 MCP를 공식 지원한다. `app.mcp()`를 부르면 `/mcp`에 FastMCP 서버가 생기고, 함수에 `@mcp.tool`을 붙이면 도구가 된다.
- **추천 이유:** 서버를 따로 띄우지 않고 같은 함수를 REST 경로와 MCP 도구로 함께 쓴다. 창 안에 0.170.1까지 나왔고 [HN](https://news.ycombinator.com/item?id=51086720)에서 179점을 받았다.
- **설치:** `uv add "fastapi[standard,mcp]"` ([튜토리얼](https://fastapi.tiangolo.com/tutorial/mcp/))
- **함정:**
  - 인증은 직접 걸어야 한다. 원문 "By default, anyone who can reach the MCP server can call its tools." FastAPI 의존성은 MCP 도구에 적용되지 않으니 `app.mcp(auth=...)`를 쓴다.
  - **FastMCP를 4.2.12로 올린다.** 그 전에는 `Depends()`만 쓴 매개변수를 클라이언트가 채울 수 있었다. [릴리스](https://github.com/PrefectHQ/fastmcp/releases/tag/v4.2.12)(22:05 UTC) 원문 "was an ordinary argument, and a client could send any user it liked." FastAPI가 요구하는 하한은 4.2.11이라 lock 파일에 옛 판이 남을 수 있다.
  - 4.2.11과 3.4.17에는 저장된 OAuth 토큰을 엉뚱한 서버로 보낼 수 있는 결함도 있다([GHSA-fv6q-rxqh-729h](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-fv6q-rxqh-729h), medium). 토큰을 디스크에 저장했다면 올린 뒤 지우고 다시 로그인한다.

### 2. claymation: 코딩 에이전트로 점토 애니메이션을 만드는 스킬 (HN 516점, v1.5.0 18:44 UTC)

- **한 줄 설명:** 장면을 설명하면 에이전트가 three.js 코드로 모양을 빚고 영상까지 렌더링한다. [README](https://github.com/fournarin/claymation) 원문 "Every shape is made in code, with no downloaded models and no video AI."
- **추천 이유:** 제품 소개용 짧은 영상을 영상 모델 없이 만들고, 결과가 코드라 고치기 쉽다. 설치 전에 [브라우저](https://fournarin.github.io/claymation/)에서 먼저 그려 볼 수 있다.
- **설치:** `npx skills add fournarin/claymation` (Claude Code·Codex·Cursor, MIT)
- **함정:** Node 22.20 이상과 ffmpeg가 필요하다. 원문 "In our test runs a scene took an agent 3 to 21 minutes." 제작자가 공개한 [평가](https://github.com/fournarin/claymation/blob/main/evals/README.md) 10건은 good 3, ok 5, weak 2다.

### 3. Codex + AWS Ops Agent: 조사 권한과 수정 권한을 나눈 장애 대응 (공식 블로그, 17:43 UTC)

- **한 줄 설명:** Ops Agent가 읽기 전용 역할로 원인을 찾고, Codex는 사람이 승인한 수정만 적용하는 MCP 연동 안내다. 새 제품은 아니다.
- **추천 이유:** 다른 에이전트 구성에도 참고할 만하다. [AWS](https://aws.amazon.com/blogs/mt/fix-aws-incidents-from-openai-codex-with-aws-ops-agent/) 원문 "The agent that investigates and the identity that remediates use different credentials."
- **함정:** 승인 주체를 사람으로 두는 설정(`approvals_reviewer = "user"`)이 켜져 있는지 확인한다. 연결 URL의 리전이 Agent Space 리전과 다르면 실패한다.

### 4. 짧게

- **OpenClaw [v2026.12.22](https://github.com/openclaw/openclaw/releases/tag/v2026.12.22)(05:32 UTC):** 커밋을 확인할 수 없는 플러그인·스킬의 Git 설치를 거부한다. 장기 지원판 [v2026.11.35](https://github.com/openclaw/openclaw/releases/tag/v2026.11.35)(20:28 UTC)에는 원문 "plus critical security updates"가 들어갔다.
- **Hermes Agent [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)(02:40 UTC):** PR 343개를 모은 패치다. 실패한 E2E 시험 3건을 면제하고 게시했고 그중 2건이 Windows 설치·업데이트라, Windows 이용자는 기다리는 편이 낫다.
- **deepagents [0.7.58](https://github.com/langchain-ai/deepagents/releases/tag/deepagents%3D%3D0.7.58)(12-27 23:09 UTC):** 원문 "Upgraded wcmatch in the SDK to address CVE-2026-141598".
- **Pydantic AI [v2.85.0](https://github.com/pydantic/pydantic-ai/releases/tag/v2.85.0)(17:07 UTC):** `MCP(include_skills=True)`로 MCP 서버의 스킬을 필요할 때 불러온다.
- **MCP Registry [v1.8.47](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.47)(19:05 UTC):** GitHub 계정 이름을 바꿔도 다시 로그인하면 기존 서버 이름을 그대로 쓴다.
- **새 판 없음:** Claude Code(2.1.358), Codex 정식(0.180.0), Gemini CLI, MCP Python·TS SDK, Ollama, vLLM.

### 이번 주 마감

- **12-30, GitHub Copilot 코드 리뷰 과금:** 조직에 청구되는 것이 기본이 된다. [변경 로그](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization) 원문 "To keep billing unchanged, select Member before then."
- **12-31, Jules 종료:** 남은 작업을 옮긴다(직전 판).

## 주목할 점

- **클라이언트 앱과 클라우드 작업 공간이 새 신뢰 문제가 됐다.** 같은 날 Claude Desktop은 알리지 않은 검사로, Mistral Vibe는 늦은 고지로 비판받았다. Anthropic이 수집 범위와 삭제 여부를 공식 문서로 밝히는지, Mistral이 침입 경로와 탐지 시점을 공개하는지 지켜본다.
- **공격 에이전트의 무기는 속도다.** CaravanCrawler는 이미 공개된 취약점만으로 한 나라의 IP 대역을 하루 안에 훑었다. PaperCut도 AI가 만든 공격 사슬을 경고했다. 패치 속도와 함께, 뚫린 뒤 키를 얼마나 빨리 바꾸는지가 중요해진다.

## 조사 제약

- **원문을 못 연 소스:** Reuters(전재본으로 확인), FT, The Information, Libération, Mistral 고객 이메일 원본(매체 인용), OpenAI 도움말(매체 인용), Rein Security 보고서, 신화통신 원문, status.mistral.ai, XDA, Android Police.
- **직접 재현하지 않은 것:** Umber Finch 바이너리와 제거판 내부. 수집 항목은 LiteLoaderCC, 제거 여부는 Sulat의 검사에 의존했다. 직접 확인한 것은 분석 문서, 직원 X 글, 배포 피드의 버전이다. Senior SWE-bench와 Riemann-8K는 초록과 기사만 봤다.
- **확인하지 못한 것:** Ansible Galaxy 침해의 공식 원인과 변조 여부, HaloPSA 수정판 빌드 번호, 칩 수출통제법의 정확한 발효일, Gemini API 변경 로그의 정확한 게시 시각.
- **조사하지 못한 후보:** Qwen·Moonshot·Z.ai·국내 랩의 공식 채널, ChatGPT용 Spotify 플레이어, Google Flow Agent 60초 영상, Tencent Hy4-Hypa, Meta 퍼블리셔 소송 문건.
