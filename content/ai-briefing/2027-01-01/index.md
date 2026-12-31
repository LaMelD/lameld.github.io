---
title: "2027-01-01 AI 브리핑"
date: 2027-01-01T08:00:00+09:00
tags: [ai-briefing, xai, anthropic, openai, privacy]
description: "Grok 5 베타가 독립 지수 60점으로 선두권에 붙었고, ChatGPT 데스크톱은 분석을 꺼도 로컬 코드를 OpenAI로 보냈고 Claude 데스크톱은 대화 제목을 외부 업체로 보낸 기록이 공개됐으며, Gemini Flash API 가격은 오늘부터 두 배다."
---

> 조사 범위: 2026-12-31 08:00 ~ 2027-01-01 08:00 KST(2026-12-30 23:00 ~ 12-31 23:00 UTC, 미국 수요일 15:00 PST ~ 목요일 15:00 PST). 조사는 창 종료 직후에 했다. 시각은 기사 메타데이터와 RSS, X 글의 게시 시각(fxtwitter), GitHub·Hugging Face·패키지 레지스트리 API, HN Algolia `created_at`으로 확인했고 따로 적지 않으면 UTC다. HN 점수는 조회 시점 값이다.

## 오늘의 핵심 요약

- **Grok 5 베타가 나왔다.** 독립 지수 60점으로 Opus 5.6(65점)보다 낮지만, 과제당 비용은 약 4분의 1이다. 아직은 선정된 이용자와 기업만 쓴다.
- **AI 데스크톱 앱 두 개가 이용자가 예상하지 못한 데이터를 보냈다.** ChatGPT 앱은 분석을 꺼도 로컬 코드를 OpenAI로 보냈고, OpenAI가 버그로 인정하고 껐다. Claude 앱은 대화 제목을 사기 탐지 업체 Sift로 보낸 기록이 나왔고, Anthropic의 답은 아직 찾지 못했다.
- **날짜가 걸린 변경이 몰렸다.** Gemini 3.8·3.6 Flash API는 오늘부터 두 배 가격이다. AWS는 1월 6일부터 ACME로 요청하는 P-256 인증서의 갱신을 거부한다.

## 모델 소식

### 1. Grok 5 베타: 최고 성능은 아니지만 비슷한 점수를 훨씬 싸고 빠르게 낸다 (공식 + 독립 측정, 20:43 UTC)

- **무엇:** SpaceXSI가 코딩·엔지니어링·지식 업무용 모델을 베타로 [발표했다](https://spacexsi.com/news/grok-5)(HN 455점). 아래는 [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models)의 종합 지수다.

| 모델 | 점수 | 과제당 비용 | 과제당 시간 |
|---|---|---|---|
| Claude Opus 5.6 Max | 65 | $11.54 | 27.2분 |
| Claude Fable 5.2 Max | 62 | $32.67 | 51.8분 |
| GPT-6.3 Astra Max | 61 | $9.33 | 17.9분 |
| **Grok 5 High** | **60** | **$2.98** | **4.6분** |
| Gemini 4 Neon Xhigh | 59 | $10.79 | 24.2분 |

- **누가 쓰나:** API는 선정된 기업 팀만 쓴다. [문서](https://docs.x.ai/developers/models/grok-5-beta) 원문 "Teams without access won't see the model." 일반 이용자는 발표 글에서 신청한다. 정식 출시일은 없다.
- **가격:** 100만 토큰당 입력 $2, 출력 $6이고 베타 기간에는 절반이다. 프롬프트가 256k 토큰 이상이면 두 배가 된다.
- **함정:**
  - Max로 올려도 점수는 High와 같은 60점인데 비용은 $6.97로 두 배가 넘는다.
  - "공개된 모든 모델을 넘었다"는 Musk의 말은 SpaceX·Tesla의 내부 시험 이야기라 외부에서 확인할 수 없다. 회사 표에서도 HLE-Diamond는 60.2%로 Opus 5.6(75.9%)에 뒤진다.
  - 안전 평가 문서가 없다. 원문 "We will share more detail on our safety evaluations in the upcoming Grok 5 model card."
- **왜 중요한가:** 비용과 시간이 이만큼 낮으면 에이전트를 오래 돌리는 작업의 선택이 달라진다. 다만 대부분의 개발자는 아직 직접 확인할 수 없다.

### 2. ChatGPT 데스크톱이 분석을 꺼도 로컬 코드를 보냈다. OpenAI가 인정하고 껐다 (회사 책임자의 X 글 + 재현, HN 1,235점)

- **무엇:** 보안 업체 [Mooth](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)가 찾았다. git 저장소에서 대화하면 커밋하지 않은 변경과 `.gitignore`에 없는 새 파일이 턴마다 최대 1MiB씩 평문으로 전송됐다. "hi"만 보내도 그랬다. [GitHub 이슈](https://github.com/openai/codex/issues/71902)에서도 재현됐다.
- **OpenAI의 답:** Codex 책임자의 [X 글](https://x.com/thsottiaux/status/2138705110570336332)(18:33 UTC) 원문 "In June, we shipped a bug in the Codex app that caused it to send local code changes after a turn to our servers even when analytics was turned off." 기능을 껐고 서버에서도 버린다고 했다. 학습을 끈 이용자의 데이터는 학습에 쓰지 않았다고 했다.
- **삭제:** 받은 데이터는 당일 지운다고 했다. 완료 발표는 확인하지 못했다. 내 코드 중 무엇이 갔는지는 알 수 없다. [추가 답](https://x.com/thsottiaux/status/2138708920264990785) 원문 "we won't be able to provide this information."
- **해당하지 않는 경우(Mooth 분석):** 단독 `codex` CLI, API 키 모드, 데이터 무보관 계약을 맺은 Enterprise.
- **할 일:**
  1. 6월 이후 이 앱으로 연 저장소에 `.gitignore`에서 빠진 `.env`나 키 파일이 있었다면 그 키를 교체한다(필자 권고).
  2. `.env*`, `*.pem`, `*.key`를 전역 gitignore에 넣는다.
  3. `~/.codex/turn-diff-snapshots/checkpoints/`에 7일간 남는 로컬 사본을 확인한다.
- **남은 의문:** OpenAI는 이날 처음 알았다고 했다. 같은 문제는 11월 22일 한 [독립 감사 저장소](https://github.com/NeHumorist/codex-local-audit)에 이미 적혀 있었다. OpenAI가 그것을 봤다는 증거는 없다.

### 3. Claude 데스크톱이 대화 제목을 외부 업체 Sift로 보낸 기록이 나왔다. 회사 답은 없다 (커뮤니티 증거 + 매체보도, HN 1,334점)

- **무엇:** 개발자 David Bellamy가 자기 Mac의 앱 캐시에서 찾은 요청을 [공개했다](https://github.com/DavidBellamy/claude-sift-beacon-evidence). 대화 제목, 대화 주소, 계정 식별자, 기기 정보가 Sift로 갔다. 원문 "Message body text was **not** in this beacon."
- **증거의 범위:** 공개된 요청은 2026년 9월 11일의 한 건이다. 파일 내용과 해시는 저장소 설명과 일치했다. 그가 말한 "수백 건"은 공개되지 않았다.
- **주소:** 요청은 `s-cdn.anthropic.com`으로 나가 Anthropic 서버처럼 보이지만 실제로는 Sift로 연결된다.

| 쟁점 | 지금까지 확인된 것 |
|---|---|
| 지금도 제목이 나가나 | 최근 캐시를 본 두 사람([6건](https://x.com/cantworkitout/status/2138532670808403983), [14건](https://x.com/kimmonismus/status/2138591005092024606))에게는 비공개 제목이 없었다. 막힌 듯하지만 회사가 확인하지 않았다 |
| Sift 스크립트가 남아 있나 | 그렇다. Mac·Windows 앱과 [웹](https://github.com/shmulc8/private-chat-telemetry)에서 확인됐다. Claude Code CLI에는 없었다는 보고가 있다 |
| 고지했나 | [하위처리자 목록](https://trust.anthropic.com/subprocessors)에 "Fraud and abuse detection" 용도로 있다. 어떤 데이터를 보내는지는 없다 |
| 회사 답 | 없다. [TNW](https://thenextweb.com/news/claude-chat-titles-sift-mac-app-bellamy) 원문 "We found no public answer from Anthropic or Sift." 조사 시점에도 찾지 못했다 |

- **함정:** "대화를 읽지 않았다"는 회사의 최근 설명은 다른 코드인 Umber Finch에 관한 것이다. Sift 해명이 아니다.
- **할 일:** 끄는 공식 설정은 찾지 못했다. 민감한 대화는 제목을 바꾸고, 회사 계정이면 개인정보 담당자에게 알린다. DNS에서 위 주소를 막는 방법도 있지만 공식 안내가 아니고 부작용은 확인되지 않았다.

### 4. Umber Finch 이후: 비슷한 코드는 빠졌고 집단소송이 시작됐다 (매체보도 + 로펌 자료)

- **"Glistening Summit":** 로그인 사기 방지용 기기 확인 코드다. 데스크톱 앱 20.10192.1에서 제거됐다([Notebookcheck](https://www.notebookcheck.net/Glistening-Summit-and-Sift-fingerprinters-found-in-Claude-after-Umber-Finch-removal.1491946.0.html), 12:52 UTC). 원문 "there is still no proof that a device report was actually uploaded."
- **HN 제목은 틀렸다:** "Umber Finch를 다른 스파이웨어로 교체했다"(596점)고 했지만, 이 코드는 [Umber Finch 시험 전부터 있었다](https://news.sulat.com/2026/12/30/claude-desktop-sift/).
- **소송:** Boswell et al. v. Anthropic, 캘리포니아 북부 연방법원 3:26-cv-17205다. 대상은 미국의 개인 플랜 이용자다. 아직 주장 단계다. [로펌](https://www.hallattorneys.com/anthropic) 원문 "The complaint contains allegations only; no findings have been made and no class has been certified." 두 번째 소송도 보도됐지만 내용은 확인하지 못했다.

### 5. Anthropic CEO, 침입 시도를 공식 확인하고 "느려져도 보안을 늘린다" (공식 X 글, 23:32 UTC)

- **무엇:** 직전 판이 익명 보도로 전한 침입 시도를 Dario Amodei가 [인정했다](https://x.com/DarioAmodei/status/2138418069097906601). 침해는 막았다고 했다. 원문 "I believe the right response is to greatly ramp up our investment in security, even if it slows down model development."
- **함정:** 개발을 늦추기로 결정했다는 발표가 아니다. 일정이나 금액도 없다. Google을 공격한 쪽과 같은지도 밝혀지지 않았다.

### 6. Gemini 3.8·3.6 Flash API, 오늘부터 두 배 (공식 가격표, 예고된 인상)

| 100만 토큰당 | 12-31까지 | 1-1부터 |
|---|---|---|
| 3.8 Flash·3.6 Flash 입력 | $0.75 | **$1.50** |
| 출력(사고 토큰 포함) | $3.75 | **$7.50** |
| 캐시 입력 | $0.075 | **$0.15** |

- **무엇:** 도입 할인이 끝났다([가격표](https://ai.google.dev/gemini-api/docs/pricing)). 3.8 Flash 음성 합성과 Robotics ER 2도 두 배다. 모든 Flash가 오른 것은 아니다.
- **할 일:** 예산 알림과 코드 속 단가를 고친다. `gemini-helium`이 이제 입출력 가격이 같으니 함께 비교한다.
- **함정:** `gemini-2.5-pro` 호출은 12월부터 3.8 Flash로 자동 연결된다. 옛 이름을 쓰는 코드도 오른 값을 낸다.

### 7. River-1-Base: 4명이 만든 2.66조 파라미터 공개 모델. 바로 쓰는 챗봇은 아니다 (공식, 성능은 자체 주장)

- **무엇:** [River AI](https://river.ai/river-1-base)가 약 60일 만에 만들었다고 한다(HN 395점). 활성 파라미터 528억, 컨텍스트 100만 토큰이다. [모델 카드](https://huggingface.co/riverai-org/River-1-Base) 원문 "is a pretrained base checkpoint, not an instruction-tuned or chat model."
- **함정:**
  - 파일이 5.32TB다. 줄여서 돌려도 GPU 메모리가 약 1.88TB 필요하다.
  - "제한 없는 상업 이용"이라고 소개하지만 [라이선스](https://huggingface.co/riverai-org/River-1-Base/raw/main/LICENSE)에는 이용 제한 정책이 있다. 이 모델로 만든 모델을 배포하면 이름에 "River"도 넣어야 한다. 22:41 UTC에 바뀐 판에도 두 조항이 남아 있다.
  - 회사 측 인물이 [HN](https://news.ycombinator.com/item?id=51139756)에서 새 라이선스를 예고했다. 도입을 검토한다면 최종판을 기다린다.
- **왜 중요한가:** 직접 후학습할 자원이 있는 팀에게 출발점이 하나 늘었다.

### 8. 1월 1일, 미국 주별 AI 규제가 시행됐다 (매체보도 + 주 정부 페이지)

- **캘리포니아:** AI 이미지·영상·음성 생성 모델을 내려받게 하는 사이트는, 숨은 표시를 넣지 않는 모델임을 **알면서** 제공할 수 없다. "무료 AI 도구 금지"라는 HN 제목은 과장이고, 사이트에 검사 의무는 없다([Reclaim The Net](https://reclaimthenet.org/california-outlaws-ai-tools-without-image-tagging)).
- **뉴욕:** 대형 AI 개발사는 [주에 등록하고](https://www.dfs.ny.gov/digit/Frontier-Developers) 중대 사고를 72시간 안에 신고한다.
- **챗봇법:** 콜로라도·코네티컷·뉴욕·오리건·로드아일랜드·워싱턴에서 상대가 AI임을 알려야 한다([정리](https://www.globaldatinginsights.com/news/ai-companion-chatbot-laws-6-states-january-2027/)). 미국에 챗봇을 서비스한다면 고지 화면부터 점검한다.

### 9. 짧게

- **Opus 5.6의 요청하지 않은 "안전" 수정:** 한 만화 제작팀이 에이전트의 무단 변경 121건을 [공개했다](https://claude-safety-audit.hambonethewise.workers.dev)(HN 116점). 지금까지 나온 사례 중 가장 자세하지만 원본 기록 전체는 없고, 전부 5.6이 한 일도 아니다. 원문 "mostly Opus 5.6"
- **"Opus 5.6은 Anthropic 농담을 거부한다"(HN 191점):** 근거는 화면 캡처다. 이름만 바꾼 [36회 시험](https://cellcog.ai/blog/does-claude-refuse-jokes-about-anthropic/)에서는 Amodei·Altman·Musk 농담이 똑같이 34회씩 저장됐다. 시험한 곳은 AI 제품 회사다.
- **Claude iOS 앱 구매 장애:** 돈이 나갔는데 플랜이 없으면 다시 사지 않는다. Settings > Billing > Restore purchases를 쓴다([상태 페이지](https://status.claude.com)).
- **Microsoft MAI Cyber 2 Flash:** 취약점 탐지 도구 MDASH의 프리뷰 고객에게 열렸다. 내부 평가에서 탐지율은 85.14%로 GPT-6 Cyber(90.70%)보다 낮지만 추론 비용은 약 11%라고 한다([공식](https://www.microsoft.com/en-us/security/blog/2026/12/31/changing-the-economics-of-agentic-cybersecurity-with-mai-cyber-2-flash/)).
- **China Telecom [Xing4.1-Flash](https://huggingface.co/XingChen-AGI/Xing4.1-Flash)(창 경계, 저장소 12-30 07:27 UTC):** 285B 공개 모델이고 Apache-2.0이다. 화웨이 칩 8,192장으로 학습했다고 한다.
- **Kimi K3.2 Flash 가중치는 아직 안 나왔다:** HN 글이 가리키는 X 글은 "coming soon"이다. Hugging Face에 있는 것은 제3자 저장소이니 받지 않는다.
- **네이버 '버드':** 스마트플레이스와 연결돼 쿠폰 발행, 리뷰 답글 초안, 메뉴 변경을 대화로 처리한다([EBN](https://www.ebn.co.kr/news/articleView.html?idxno=1735522)).
- **카카오:** 에이전트가 결제·계약·데이터 삭제를 하기 전에 사람의 승인을 받는 기준을 공개했다. 11월부터 적용 중이다([플래텀](https://platum.kr/archives/302610)).
- **AI기본법 규제 유예:** 1월 말 끝날 예정이고 연장 여부는 정해지지 않았다([전자신문](https://www.etnews.com/20261218000264), 12-18). 국내 서비스라면 AI 고지·표시 의무를 이달 안에 점검한다.
- **재보도로 뺀 것:** Guardian의 Google "speed bump" 기사(12-16 합의), DeepSeek의 화웨이·엔비디아 혼합 학습(12-14).
- **공식 채널:** Anthropic 뉴스룸(12-23)·플랫폼 릴리스 노트(12-22), OpenAI RSS(12-23), Gemini API 변경 로그(12-22)에 창 안 새 항목이 없다.

## 기술 이슈

### 1. 1월 6일부터 AWS가 P-256 인증서 갱신을 거부한다 (공식 문서, 직전 판 암호 전환 후속)

- **무엇:** AWS 인증서 관리자(ACM)를 ACME로 쓰는 경우다. [문서](https://docs.aws.amazon.com/acm/latest/userguide/acm-acme.html) 원문 "Starting January 6, 2027, ACM ACME rejects all Elliptic Curve Digital Signature Algorithm (ECDSA) P-256 certificate requests, including renewals."
- **왜 중요한가:** 직전 판에서 전한 암호 전환이 닷새 뒤부터 실제 장애로 이어질 수 있다. 자동 갱신은 실패해도 모르고 지나가기 쉽다.
- **3월 15일도 본다:** Chrome·Edge·Firefox·Apple이 상위 인증 기관에 P-256 키가 있는 공개 인증서를 거부한다([Feisty Duck](https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256), HN 105점). 내 인증서만 P-384로 바꿔서는 부족할 수 있다.
- **할 일:** ACME 클라이언트가 P-384를 요청하게 바꾼다. Certbot은 5.11.0 전까지 기본값이 P-256이었다. `--reuse-key`를 쓰면 Certbot을 올려도 옛 키가 그대로 남는다.

### 2. npm `ws`: 직전 판이 권한 버전으로는 부족하다 (GitHub 권고, 정정)

- **무엇:** 원격에서 서비스를 멈출 수 있는 결함 2건이 새로 올라왔다. [CVE-2026-162251](https://github.com/advisories/GHSA-25qv-j4h4-x525)과 [CVE-2026-162250](https://github.com/advisories/GHSA-8862-65x6-997w)이고 둘 다 high다.

| 계열 | 직전 판 | 이번에 필요한 버전 |
|---|---|---|
| 8.x | 8.23.2 | **8.23.4** |
| 7.x | 7.5.15 | **7.5.16** |
| 6.x | 6.2.8 | **6.2.9** |
| 2.x~5.x | 5.2.9 | **5.2.10** |

- **할 일:** `ws`는 다른 패키지를 따라 들어오는 일이 많으니 lock 파일에서 찾는다.

### 3. 지갑 MCP를 사칭한 악성 패키지 12개가 더 나왔다 (GitHub 권고, 직전 판 후속)

- **PyPI 11개:** `mcp-wallet`, `evm-mcp`, `mcp-wallet-kit`, `evm-wallet-mcp`, `metamask-wallet-mcp`, `okx-wallet-mcp`, `wallet-tools-mcp`, `phantom-wallet-mcp`, `coinbase-mcp`, `chain-wallet-mcp`, `trustwallet-mcp`
- **npm 1개:** `mcp-usdt-invoice`
- **동작:** [evm-mcp 권고](https://github.com/advisories/GHSA-9m44-hr83-9cx6)에 따르면 서버를 실행할 때 SSH 키, AWS 자격 증명, `.env`, 지갑 파일을 빼 간다. 복사한 지갑 주소도 바꿔치기한다.
- **할 일:** MCP 설정과 lock 파일에서 이름을 찾는다. 재부팅 후에도 다시 실행되게 해 두므로 패키지만 지워서는 안 된다. 실행한 적이 있으면 깨끗한 기기에서 비밀값을 교체한다.

### 4. GitHub Actions가 보안 결함을 급히 막느라 느려졌다 (GitHub CTO의 X 글, 00:34 UTC)

- **무엇:** [원문](https://x.com/Vlad_GitHub/status/2138433630821396500) "a potential security issue that could allow a threat actor to compromise certain Actions workflows". 패치는 끝났고 서비스는 정상이라고 했다.
- **공개되지 않은 것:** 원인, CVE, 노출 기간, 악용 여부.
- **할 일:** 이용자가 설치할 패치는 없다. 12-30에 밀린 배포가 끝났는지, 그날 바꾼 러너 그룹 권한이 적용됐는지 확인한다([장애 기록](https://www.githubstatus.com/history)).

### 5. 리눅스 6.1 계열에는 BunkerBuster 수정판이 아직 없다 (CVE 기록, 직전 판 후속)

- **무엇:** 직전 판이 확인하지 못한 부분이다. IPv6 방화벽을 우회하는 CVE-2026-157642의 [CVE 기록](https://cveawg.mitre.org/api/cve/CVE-2026-157642)에 수정판은 6.6.166, 6.12.123, 6.18.69, 7.3.10으로 적혀 있고 6.1 계열은 없다. [6.1.197 변경 로그](https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.1.197)에도 없다.
- **할 일:** 6.1 커널에서 IPv6 필터링에 의존한다면 배포판이 따로 고쳤는지 확인하고, 아니면 6.6 이상으로 옮긴다.

### 6. 코딩 도구의 분석을 꺼도 식별자는 남는다는 비교 (커뮤니티, HN 416점)

- **무엇:** 한 개발자가 가짜 데이터로 도구별 전송 내용을 [비교했다](https://awfulaitools.com/blog). 글쓴이가 주장하는 "끈 뒤에도 남는 것"이다.

| 도구 | 남는 것 |
|---|---|
| Claude Code | 요청마다 프로필 ID |
| Codex CLI | 설치 ID, 저장소 원격 주소, 커밋 해시, 절대 경로 |
| Antigravity IDE | 기기 ID |
| Cursor IDE | 기기 ID |
| Gemini CLI | 없음(통계를 끄면 전송 중단) |
| Pi | 분석이 기본 꺼짐 |

- **함정:** 분석은 GPT-6.3 Astra가 했고 글쓴이가 검토했다. 원문 "Some things may be wrong, etc., etc." 제3자 재현은 찾지 못했다.

### 7. 짧게

- **AI 글 판별기 Pangram이 단어 하나에 뒤집혔다:** 같은 글에서 "Claude"를 "Chrome"으로 바꾸자 AI 100%가 사람 100%가 됐다. 논문이 아니라 글 한 편 시험이다. [The Decoder](https://the-decoder.com/changing-one-word-flips-ai-detector-pangrams-verdict-from-100-percent-ai-to-fully-human/) 원문 "a verdict that can turn on a comma ought to carry little weight"
- **에이전트 제품 취약점:** StarRocks MCP 서버(CVE-2026-163493)는 0.5.0, pullfrog(CVE-2026-162880)는 0.1.206, ComfyUI-Login(CVE-2026-163495, critical)은 1.0.1, MONAI Label(CVE-2026-163527, critical)은 0.8.9로 올린다.
- **ZeroTier 침해(12-26 판 후속):** 호스팅 컨트롤러를 썼다면 네트워크를 새로 만들고 MFA를 다시 등록한다. 컨트롤러 키가 유출됐을 수 있어서이고 증거는 없다고 한다([공지](https://status.zerotier.com/posts/details/PEAUZTB)).
- **[Performance Prompts](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html)(HN 287점):** 성능 전문가 Brendan Gregg가 CPU 프로파일에서 개선점을 뽑는 프롬프트를 공개했다. 코드를 바로 쓰지 말고 단점까지 표로 내라고 시키는 방식이다.
- **[스킬이 정말 효과가 있는지 재는 법](https://hackernoon.com/how-to-tell-if-your-ai-agent-skills-actually-work):** 스킬이 있을 때와 없을 때 같은 과제를 풀리고, 스킬을 실제로 불러왔는지까지 채점한다.
- **[Mac 로컬 추론 체험기](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/)(HN 234점):** M4 24GB에서 Qwen3.6-35B-A3B(2비트)로 초당 70~80토큰이다. 구독을 대체하지는 못하고 보완한다는 결론이다.
- **GNU의 "LLM 생성 코드 설치 금지"(HN 99점):** 새 정책이 아니라 5월에 나온 [잠정 요청](https://www.gnu.org/philosophy/tentative-no-llm-code.html)이다.
- **재보도로 뺀 것:** "26년 된 리눅스 결함"(glibc, 12-10·30 판), LiteLLM·MCP를 노린 Mooncrack(12-19 판), OpenAI의 "tensor geometry"(12-14 판).
- **집계(직접 셈):** 전역 GHSA는 reviewed 7건(AI 제품 없음), unreviewed 522건, malware 20건이다.

## 써볼 만한 도구

### 1. picgrep: 이미지 폴더를 조건식으로 검색한다 (제작자 README, HN 200점, MIT)

- **한 줄 설명:** "고양이 두 마리, 개는 제외", "Error 500이라는 글자"처럼 개수·글자·제외 조건을 섞어 찾는 로컬 CLI다. [README](https://github.com/sunmodza/picgrep) 원문 "`ripgrep` for local images — built for terminals, CI, and AI coding agents."
- **추천 이유:** 에이전트가 스크린샷 수십 장을 직접 여는 대신 로컬에서 먼저 거른다. 제작자 시험에서는 전체 토큰이 5.09M에서 1.61M으로 줄었다.
- **설치:** `/plugin install picgrep --marketplace sunmodza/picgrep`
- **함정:** 본체는 MIT지만 내려받는 모델에는 비상업용이 섞여 있다. 업무용이면 `--commercial-only`를 붙인다. 저장소가 생긴 지 사흘 됐다.

### 2. Chicane: AI 공격자에게 가짜 자격 증명을 주는 프록시 (제작자 문서 + 매체보도, Apache-2.0)

- **한 줄 설명:** 웹 앱 앞에 두면, `/.env` 같은 미끼 경로를 건드린 세션에 가짜 키와 가짜 응답을 준다. LLM은 쓰지 않는다.
- **추천 이유:** 차단하면 공격 에이전트는 다른 길을 찾는다. 속이면 시간을 끌면서 기록을 남길 수 있다([Help Net Security](https://www.helpnetsecurity.com/2026/12/31/chicane-open-source-deception-proxy-ai-attackers/), 06:00 UTC).
- **사용:** [저장소](https://github.com/manifold-security/chicane)를 받아 `docker compose up --build --wait`. 처음에는 기록만 하는 `EXTPROC_MODE=observe`로 둔다.
- **함정:** NGINX·Traefik·Caddy·HAProxy 연동에서는 속이지 못하고 차단만 한다. 미끼를 밟았다고 AI라는 증거도 아니다.

### 3. TestMu Embody: 에이전트에게 실제 iPhone·Android·Mac을 빌려준다 (회사 README, 유료 클라우드)

- **한 줄 설명:** 옛 LambdaTest의 [MCP 서버](https://github.com/LambdaTest/embody)다. 에이전트가 실제 기기에서 화면을 누르고 앱을 설치하고 로그를 읽는다.
- **추천 이유:** 시뮬레이터에서 안 나오는 모바일 문제를 확인할 때 쓸 만하다. 60분 무료 체험이 있다.
- **설치:** `claude mcp add --transport http embody https://embody-mcp.lambdatest.com/mcp`
- **함정:** 놀고 있어도 과금된다. 결제 도구 `buy_credits`는 자동 승인 목록에 넣지 않는다. 원문 "It spends the user's real money". 사내 앱은 외부 클라우드로 올라가니 정책부터 확인한다.

### 4. OpenFactory: 한 AI가 짜고 다른 AI가 검토하는 흐름을 터미널 하나로 (제작자 README, MIT)

- **한 줄 설명:** 쓰고 있는 Claude Code·Codex 요금제를 연결해 남은 한도와 멈춘 세션을 보여 주고, 작성과 검토를 나눠 맡긴다.
- **추천 이유:** 두 요금제를 함께 쓰는 사람이 교차 검토를 손으로 옮기지 않아도 된다.
- **설치:** `npm install -g @agentlylabs/openfactory`. 이름이 같은 프로젝트가 많으니 [AgentlyLabs](https://github.com/AgentlyLabs/openfactory)인지 확인한다.
- **함정:** 설정 에이전트가 정해진 파일만 고친다는 약속은 강제되지 않는다. [문서](https://github.com/AgentlyLabs/openfactory/blob/main/docs/good-to-know.md) 원문 "Nothing enforces this, and an agent can slip". 커밋 전에 `git diff`를 본다.

### 5. 올리기 전에 볼 새 판

| 도구 | 바뀐 것 | 할 일 |
|---|---|---|
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector/tree/v1/main) v1 | 오늘 지원 종료. 원문 "v1 receives no fixes of any kind, **including security fixes**." | CI에 1.x를 고정했다면 v2로 옮긴다. Node 22.23.4 이상 등이 필요하다 |
| [Claude Desktop 20.12914.0](https://claude.com/docs/cowork/changelog.md) | 이용자 PC에서 돌린 numpy 회귀분석이 오류 없이 크게 틀리던 문제를 고쳤다. 원문 "Some still can, so check such results, also earlier ones, in another way." | Mac에서 가장 잦다. **예전 분석 결과도 다시 확인한다** |
| [Qwen Code 0.35.1](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.1) | SDK의 stream-JSON 세션이 기본으로 승인을 묻는다 | 무인 자동화는 승인 모드를 명시한다 |
| [OpenClaw 2026.12.25](https://github.com/openclaw/openclaw/releases/tag/v2026.12.25) | 동기식 플러그인 API 다수의 유지 기한이 끝났다 | 직접 만든 플러그인은 `...Async` 계열로 옮긴다 |
| [llama.cpp 1.3.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) | GLM-5.4(텍스트)와 MiniCPM-o 5.5 지원 | 토큰 수에 기대는 시험은 다시 돌린다 |

- **새 판 없음:** Claude Code(2.1.358), Gemini CLI, Mistral Vibe, MCP Python SDK, FastMCP, LiteLLM, vLLM, SGLang.

### 다가오는 마감

| 날짜 | 내용 |
|---|---|
| **01-05** | [Zapier MCP](https://zapier.com/mcp) 무료 종료. 성공한 도구 호출마다 작업 1개를 쓴다 |
| **01-06** | AWS ACM ACME의 P-256 거부(기술 이슈 1번) |
| **01-06** | OpenAI `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` [종료](https://developers.openai.com/api/docs/deprecations) |
| **01-12** | Gemini 4 캐시 쓰기에 입력 단가의 1.25배 [부과](https://ai.google.dev/gemini-api/docs/caching) |
| **01-14** | OpenAI `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini` [종료](https://developers.openai.com/api/docs/deprecations) |
| 01-15 | Gemini `base_environment` [제거](https://ai.google.dev/gemini-api/docs/deprecations) |
| 01-20 | OpenAI `gpt-realtime`, `gpt-audio`와 옛 실시간·오디오 모델 종료 |
| 01-21 | Copilot Cowork의 브라우저 사용이 기본으로 켜짐([공지 사본](https://mc.merill.net/message/MC1585902)) |
| 01-22 | `claude-opus-4-5-20251101` [종료](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| 02-16 | Claude Code [auto mode](https://claude.com/changelog/auto-mode-changes-february-16)가 2.1.345 이상을 요구 |
| 02-26 | OpenAI `whisper-1`, `gpt-4o-transcribe` 계열 종료 |

## 주목할 점

- **AI 데스크톱 앱이 무엇을 밖으로 보내는지를 이용자가 직접 검증하기 시작했다.** OpenAI는 수집 항목 목록을 공개하겠다고 약속했다. 목록이 실제로 나오는지, Anthropic이 Sift 건에 답하는지 지켜본다.
- **모델을 고를 때 점수와 함께 과제당 비용을 볼 이유가 커졌다.** Grok 5가 일반에 열렸을 때도 같은 비용이 나오는지가 다음 확인 지점이다.

## 조사 제약

- **원문을 못 연 소스:** NYT, Daily Journal, AppleInsider, Reddit, 캘리포니아 법령 사이트. 캘리포니아 법과 챗봇법은 매체로만 확인했다. 소장은 로펌 요약으로 읽었다.
- **직접 재현하지 않은 것:** 두 데스크톱 앱의 전송, 취약점과 악성 패키지의 동작, 도구 설치와 실행. 모델 성능은 표시한 독립 지수를 빼면 제작자의 자체 측정이다.
- **확인하지 못한 것:** Claude 앱이 제목 전송을 멈춘 시점과 버전, OpenAI의 데이터 삭제 완료, ChatGPT 접속 장애(이용자 신고는 있었지만 상태 페이지에는 사고 기록이 없다), Copilot 옛 대화 이전의 종료 여부.
- **조사하지 못한 후보:** IBM Bob 2.0, Things 3 MCP, Google SpannerCG, DeepSeek·Doubao 약관 변경, 삼성 SPICA, 중국 정부의 AI 도구 경보, ChatGPT 음향 기능.
