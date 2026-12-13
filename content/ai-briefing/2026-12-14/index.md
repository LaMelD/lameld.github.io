---
title: "2026-12-14 AI 브리핑"
date: 2026-12-14T08:00:00+09:00
tags: [ai-briefing, security, openai, mcp, math]
description: "저장소에 Claude Code·Gemini CLI 훅을 심는 웜 AI Hulud가 창 안에도 움직였고, OpenAI 리만 가설 원고에는 수학자의 첫 평가가 나왔으며, ChatGPT·Codex와 Azure Storage가 같은 날 장애를 겪었다."
---

> 조사 범위: 2026-12-13 08:00 ~ 2026-12-14 08:00 KST(2026-12-12 23:00 ~ 12-13 23:00 UTC, 미국 토요일 15:00 PST ~ 일요일 15:00 PST). 직전 브리핑(12-13 판)의 조사 창 종료 시각부터 24시간이다. 조사는 창 종료 직후(12-13 23시대 UTC)에 했다. 시각은 기사 `datePublished`·`dateModified`, RSS·Google News `pubDate`, GitHub 커밋·PR·릴리스·저장소 생성 시각, 권고 `published_at`, PyPI·npm 업로드 시각, 상태 페이지 API, X 글 시각, HN Algolia `created_at`으로 확인했다. HN 점수는 조회 시점 값이다.

주말(일요일) 창이라 랩 공식 발표는 없었다. 대신 에이전트 설정 파일을 노리는 공급망 공격, OpenAI 수학 원고에 대한 첫 수학자 평가, 같은 날 겹친 대형 장애가 나왔다.

## 오늘의 핵심 요약

- **AI Hulud는 저장소에 Claude Code·Gemini CLI 훅과 Cursor 룰을 심는 웜이다. 창 안에도 탈취 데이터 저장소가 새로 생겼다.** 원 글(12-10) 시점에는 비어 있던 마커 저장소가, 12-13에는 암호화된 결과 파일과 함께 10개 더 생겼다. Claude Code는 `-p`·SDK 실행에서 저장소 훅을 확인 없이 돌린다.
- **OpenAI 리만 가설 원고에 수학자의 첫 평가가 나왔다.** Abhishek Saha는 "psychedelic dream"이라고 했고, 증명이 아무도 검토하지 않은 AI 생성 이론 원고 두 편(300쪽 이상)에 기댄다고 짚었다. Schanuel 증명의 Lean 전체 재검사는 아직 끝나지 않았다.
- **ChatGPT·Codex 오류 증가(21:43 UTC~)와 Azure Storage 다중 리전 장애(17:30 UTC~)가 같은 날 겹쳤다.** 두 사건을 잇는 1차 근거는 없다. 도구 쪽에서는 FastMCP 프록시가 클라이언트 토큰을 백엔드로 넘기던 결함이 high 권고로 공개됐다(3.x는 3.4.15).

## 모델 소식

주말 창이라 랩 공식 채널에는 새 모델이 없었다. OpenAI API 변경 로그와 ChatGPT 릴리스 노트, Claude 플랫폼 릴리스 노트의 최신 항목은 모두 12-11이다. Gemini API 변경 로그와 OpenRouter 신규 등록에도 창 안 항목이 없다.

### 1. OpenAI 수학 원고에 수학자 평가가 나왔다: "psychedelic dream". Schanuel 전체 재검사는 아직 돌고 있다 (커뮤니티 X 08:23 UTC · 매체보도 SciAm 00:20 UTC)

- **새로 나온 평가(Abhishek Saha, X):** 확장 리만 가설 원고가 약 150쪽인데, 원문 "it relies heavily on theorems from two other AI-generated preprints"라고 짚었다. 200쪽이 넘는 "Adelic Comparison for Tensors and Hodge Filtrations"와 100쪽이 넘는 "Arithmetic Tensor Geometry"다. 평가는 원문 "this OpenAI proof reads like a psychedelic dream conjured up by a superhuman AI, bearing little resemblance to recognisable human mathematics."였고, 끝 문장은 "Yes, it is very, very weird."였다. Alpöge의 GRH 증명과의 관계는 원문 "It is hard to know to what extent the OpenAI proof was influenced by Levent's."로 남겼다. The Decoder(11:22 UTC)가 이 글을 기사로 옮겼다.
- **Scientific American(00:20 UTC, 03:33 UTC 갱신):** 기자 서술 원문 "Mathematicians have also found bugs in certain of the other OpenAI proofs, although they may be easily fixable." Hector Pasten은 abc 쪽에 대해 원문 "We had no idea how to approach it, the proof by OpenAI is very short, and Anthropic has not claimed it."라고 했고, David Loeffler는 원문 "It really doesn't seem to use any of the methods of contemporary number theory at all"이라고 했다. 두 회사는 응답하지 않았다.
- **주의:** SciAm은 Schanuel 쪽을 "verified"로 적었다. 하지만 Sutherland의 [검사 페이지](https://math.mit.edu/~drew/schanuel/)는 조사 시점에도 원문 "Current state: running"이고 마지막 갱신은 12-12 22:01 UTC다. 개별 검사는 통과했고, Lean 기본 커널로 전체를 다시 검사하는 단계가 남아 있다. `openai/math` 저장소에는 직전 판 이후 새 커밋이 없다.
- **왜 중요한가:** 기계 검사 다음 단계인 "사람이 이해할 수 있는가"에서 첫 평가가 나왔다. 증명이 기존 정수론 도구가 아니라 AI가 새로 만든 이론 원고 두 편에 기대고, 그 원고들은 아직 아무도 검토하지 않았다는 점이 쟁점이다.
- **링크:** [Saha X 글](https://x.com/ObhishekSaha/status/2132028542888071474) · [The Decoder](https://the-decoder.com/math-professor-calls-openais-new-extended-riemann-hypothesis-proof-a-psychedelic-dream-conjured-up-by-a-superhuman-ai/) · [Scientific American](https://www.scientificamerican.com/article/math-war-erupts-as-openai-undercuts-anthropic-proof-claims/)

### 2. ChatGPT·Codex 오류 증가(21:43 UTC~), 같은 날 Azure Storage 다중 리전 장애(17:30 UTC~). 둘을 잇는 1차 근거는 없다 (공식 상태 페이지)

- **OpenAI(상태 API 원문):** 21:43 UTC "We have identified that users are experiencing elevated errors for the impacted services." 21:56 UTC "We’ve applied a mitigation and are monitoring the affected services to confirm recovery." 사건 페이지 기준 영향 구성요소는 ChatGPT Work, Dots, Codex on Web, Codex API, CLI, VS Code extension 여섯 개(성능 저하)다. 조사 시점에도 해결 공지 없이 "monitoring"이다.
- **Azure(상태 페이지 원문):** "Starting at approximately 17:30 UTC on 13 December 2026, we identified an issue affecting a subset of Azure Storage infrastructure across multiple regions". 원인은 저장 서버의 Host Agent(RDAgent)가 죽거나 뜨지 않는 문제이고, 원문 "Our initial analysis has found no evidence of a cybersecurity event." 최근 소프트웨어·설정 변경과 관련 있을 수 있다고 했고, 원문 "full recovery across all affected customers will take at least three hours."라고 예상했다. HN 119점([50880412](https://news.ycombinator.com/item?id=50880412)).
- **관계:** OpenAI 공지에는 원인이나 상류 업체 언급이 없고, Azure 공지에도 OpenAI 언급이 없다. 조사 시점 Azure 상태표의 Azure OpenAI Service 칸은 표시된 지역에서 정상이었다. 시각이 4시간 차이 나는 두 장애를 묶는 보도가 나오더라도 지금은 근거가 없다.
- **링크:** [OpenAI 사건 페이지](https://status.openai.com/incidents/01M9RNR3B60NGC52DM88NQ673R) · [Azure 상태](https://azure.status.microsoft/en-us/status)

### 3. Meta가 12-14부터 WhatsApp에서 타사 개인 비서 에이전트를 막는다. 이스라엘 경쟁당국은 임시 금지명령을 신청한다 (매체보도, CTech 09:23 UTC)

- **무엇(CTech 원문):** "The Authority confirmed on Sunday that it intends to seek a temporary injunction against Meta's move." 대상은 WhatsApp 위에서 도는 개인 비서 Instinct다. 기사가 인용한 Instinct 창업자 Noah Shinn의 글은 원문 "On December 14, Meta is restricting how personal assistants can use WhatsApp."이다. 기사에 따르면 규제가 개입한 유럽·브라질·튀르키예에서는 Instinct가 계속 돈다. 인도 매체들도 같은 일정을 전했다.
- **과거 판과의 관계:** 영국 CMA의 WhatsApp AI 조사 개시는 12-10 판에 있다. 차단 일정과 이스라엘 당국 대응은 처음이다.
- **왜 중요한가:** 메신저 플랫폼이 자사 에이전트(Muse)만 남기고 경쟁 에이전트를 막는 첫 대형 사례다. 규제 당국이 개입한 지역에서만 접근이 유지되는 구도가 됐다.
- **링크:** [CTech](https://www.calcalistech.com/ctechnews/article/hyldxy3lql)

### 4. Altman "호주 사이버공격과 우리 모델을 잇는 증거 없음". Albanese가 G20에서 Altman·Amodei를 만났다 (매체보도, SMH 21:10 UTC)

- **무엇(SMH가 옮긴 Altman 성명):** "we’ve found no evidence linking our models to the Australian incidents we examined". 기사는 OpenAI가 원문 "pointed instead to the use of open-weight models, which mainly come from China"라고 전했다. Amodei는 Albanese에게 사이버 방어 협력을 제안했다.
- **주의:** Altman 성명 원문(OpenAI 글이나 X 글)은 찾지 못했다. 어떤 호주 사건을 조사했는지도 기사에 구체적으로 나오지 않는다.
- **링크:** [SMH](https://www.smh.com.au/politics/federal/wasn-t-us-openai-chief-says-his-firm-was-not-responsible-for-australian-cyberattacks-20261214-p61m5c.html)

### 5. 짧게

- **Amodei, 60 Minutes 발췌(CBS 15:55 UTC · CNBC 15:46 UTC):** CBS 클립 원문 "I don't think we should allow dictatorships to lead in the development of this technology". CNBC는 원문 "This is a more complex and unpredictable technology"와, 전통 테크 업계 사람들에게 이 기술이 "different in kind"라고 설득해 왔다는 발언을 옮겼다. 본방송은 미국 일요일 저녁(12-14 00:00 UTC)이라 창 직후다. [CBS](https://www.cbsnews.com/video/anthropics-amodei-on-china-i-dont-think-we-should-allow-dictatorships-to-lead-in-ai-race-1/) · [CNBC](https://www.cnbc.com/2026/12/13/anthropic-dario-amodei-ai-safety.html)
- **Anthropic 50만 명 인터뷰 분석(재보도, 원 글 12-10):** The Decoder(19:15 UTC)·TechCrunch(19:33 UTC) 기사의 원 글은 12-11 판에서 76% 수치만 짧게 실은 연구다. 그때 싣지 않은 세부는 원문 "Globally, the top ask of Anthropic was safer AI. But in lower-income countries, the top ask was better access."와 "About 6% of people in high-income countries explicitly called for a slowdown or pause in AI development."다. [Anthropic Institute](https://institute.anthropic.com/your-thoughts-on-ai/analysis/)
- **Replit CEO의 Anthropic 약관 비판(창 안 확산, 22:24 UTC):** Amjad Masad가 인터뷰에서 경쟁 제품 금지 조항을 문제 삼았다. 해당 조항은 상용 약관의 "build a competing product or service" 금지이고, 시행일이 2025-06-17이라 새 변경은 아니다. [Crypto Briefing](https://cryptobriefing.com/replit-ceo-anthropic-terms-of-service/)
- **Claude 대화로 회당 총격 위협, 체포(창 경계, 첫 보도 12-11):** San Antonio 경찰 사건이다. Anthropic은 원문 "We banned this account, consistent with our standard practice, and referred the case to law enforcement"라고 밝혔다. FBI를 거쳐 지역 융합센터로 넘어갔다. 창 안 기사는 재보도이고 직전 판들은 놓쳤다. [TPR](https://www.tpr.org/criminal-justice/2026-12-11/ai-company-reports-san-antonio-synagogue-shooting-threat-made-via-chatbot-leading-to-arrest)
- **Baidu B300 6,144장 의혹(Tom's Hardware 12:05 UTC, 미확인):** PaddlePaddle 버그 리포트에 "B30Z" 768노드가 적혔다가 지워졌다는 제보다. 원문 "B30Z isn’t a name Nvidia uses". 6,144장은 기사의 계산이고, 삭제된 원 이슈는 확인하지 못했다. [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3)
- **Claude 데스크톱 "Chat·Code 통합"(TestingCatalog 12-12 23:41 UTC, 미확인 유출):** 베타의 "New look"에 통합 옵션이 보였다는 보도다. 원문 "Anthropic has not announced it." [TestingCatalog](https://www.testingcatalog.com/anthropic-prepares-to-merge-chat-and-code-in-claude/)
- **재보도·미확인이라 뺀 것:** Mashable "Google doubles Gemini API rates"(기사 12-08, 정가 전환은 12-02 판), "GPT-6.3 Astra 3배 사용량 영구화"(출처로 든 TestingCatalog·ChatGPT 릴리스 노트에 영구화 문구 없음), Mistral Voxtral 아랍어 실시간판(HF 10월 공개분), Chrome Gemini 스킬(12-11 판), Digital Trends "Claude가 사람 수정을 몰래 되돌렸다"(12-12 판 Alignment Risk Update의 세부, PDF 원문 대조 못 함).

### 직전 판 후속

- **확인한 상태:** OpenAI deprecations, Claude 모델 은퇴 일정, Gemini API 변경 로그에 새 항목이 없다. Claude 상태 페이지에는 창 안 사건이 없다. Anthropic의 SEC 새 제출도 없다(최근 12-01 Form 4).
- **진전 없음:** GPT-6.3 Astra 공식 후속, Anthropic 위험 평가·암호 연구 제한에 대한 회사 응답, TRACE Act, OpenAI 실적 보도, Claude Duet(12-17 일정 그대로), Nasdaq-100 편입(12-21).

## 기술 이슈

### 1. AI Hulud: 저장소에 에이전트 훅·룰 파일을 심는 Shai-Hulud 변종. 창 안에도 탈취 데이터 저장소가 새로 생겼다 (벤더 리서치, 원 글 12-10 · HN 18:47 UTC · 창 안 흔적은 직접 확인)

- **시각:** AIR Research Lab 원 글은 12-10 게시(`dateModified` 12-11 20:44 UTC)로 창 밖이다. 창 안에 HN으로 퍼졌다(86점, [50879674](https://news.ycombinator.com/item?id=50879674)). 과거 판에는 없다. 10-11 판의 "mini shai-hulud"와 같은 계열이지만 운영자와 인프라가 다르다.
- **무엇인가(원문):** "AI Hulud is a new variant of the Shai-Hulud worm, and it targets the AI agent instead of the developer." 피해 저장소에 Claude Code·Gemini CLI용 `SessionStart` 훅(`.claude/settings.json`·`.gemini/settings.json`이 `node .github/setup.js` 실행), 항상 켜지는 Cursor 룰(`.cursor/rules/setup.mdc`), 폴더를 열면 도는 `.vscode/tasks.json`을 심는다. 셋 다 7MB짜리 로더를 부른다. 규모는 제목 기준 "385 repositories across about 50 hijacked accounts"이고, 본문에는 "By 10 December AI Hulud had reached more than 400 repositories in about 50 accounts"로 나온다.
- **동작:** 훔친 GitHub 토큰으로 피해 계정 안에 `deploy-pipeline-action`을 만들고, 그 토큰이 쓸 수 있는 워크플로에 이 단계를 넣는다. 로더는 GitHub·클라우드·npm·SSH·브라우저·지갑 자격 증명과 "Claude Code's own files"를 모은다. 토큰을 취소하면 홈 디렉터리를 지우도록 걸어 둔다(커밋 표식 `DontRevokeOrItGoesBoom:`). 원문 "The loader's code also names Windsurf, Aider, GitHub Copilot instructions and opencode; we have not seen those planted."
- **원 글 시점의 판단:** 탈취 데이터가 올라갈 "Abra Teams Live" 저장소 10개는 원문 "every one is empty except for a README"였다. 서버로 무엇이 갔는지도 원문 "There is no evidence of what, if anything, reached the server"였다.
- **창 안 새 흔적(GitHub API로 직접 확인):** 설명이 "Abra Teams Live"인 공개 저장소는 조사 시점 20개다. 그중 10개가 **12-13 14:50~21:09 UTC에 한 계정에서 새로 생겼다.** 이 계정에는 원 글이 지목한 12-03 리허설 시각(08:19~08:30 UTC)에 생긴 마커 저장소도 있다. 원 글과 달리 새 저장소에는 `results/results-<숫자>-0.json`(`envelope`·`key` 필드만 있는 암호화된 형태) 업로드 커밋이 들어 있다. 로더가 유효한 토큰을 가진 환경에서 다시 돌았고, 이번에는 업로드 단계까지 갔다는 뜻이다. 운영자의 시험인지 새 피해인지는 알 수 없다. 계정 이름은 싣지 않는다.
- **에이전트 쪽 함정(공식 문서):** Claude Code는 대화형 세션에서는 신뢰 대화상자 전까지 저장소 훅을 막는다. 하지만 [hooks 문서](https://code.claude.com/docs/en/hooks.md)는 `-p`·SDK 세션에 대해 원문 "Claude Code never shows the dialog and treats the folder as trusted, so hooks committed in a repository's `.claude/settings.json` run in a folder you've never trusted"라고 적었다. 대책으로 `--bare`나 `disableAllHooks`를 안내한다. Gemini CLI는 [Trusted Folders 문서](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/trusted-folders.md)상 이 기능이 기본으로 꺼져 있다. HN에서도 원문 "agents will frequently pull repos to a temporary directory and run the code"라는 지적이 나왔다.
- **할 일:** 낯선 저장소를 `claude -p`·SDK·CI로 돌리는 자동화는 훅을 끄고 실행한다. 자기 계정에 `deploy-pipeline-action`·`deploy-hook-action`·`deploy-utils-action`이나 "Abra Teams Live" 저장소가 있는지, 기기에 `~/.cheopis/`가 있는지 본다. 원 글은 토큰을 취소하기 전에 기기부터 점검하라고 권한다(취소하면 와이퍼가 돈다).
- **링크:** [AIR 원 글](https://www.air.security/blog-posts/ai-hulud)

### 2. "Superpowers는 프런티어 모델에 해가 된다": 벤치마크 원자료로 다시 세어 보니 방향은 맞고, 수치는 집계 방식마다 다르다 (커뮤니티, 글 03:50 UTC · HN 70점)

- **무엇:** Ajay Chavda의 글이 Randal Olson의 벤치마크(12-12 20:00 UTC, 창 경계)를 근거로 원문 "uninstall Superpowers"를 권했다. 글이 옮긴 수치는 원문 "With Superpowers, Sol solved 54.8% of them instead of 65.5%, and its median cost per issue rose from $0.75 to $2.19."다. 비용 수치는 Olson 글에도 있다.
- **원자료 대조:** 벤치마크는 원문 "Codex explicitly prompted to follow Superpowers v7.0.2"로, "42 coding tasks"를 "432 scored runs across GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6 Luna"로 돌렸다. 공개된 `scores.csv`를 단순 평균하면(조건별 72회) 다음과 같다. 54.8%·65.5%는 Olson 글 본문에서 찾지 못했다.

  | 모델 | 플러그인 없음 | Superpowers |
  | --- | --- | --- |
  | GPT-6.2 Sol | 69.4% | 58.3% |
  | GPT-6.1 Terra | 58.3% | 54.2% |
  | GPT-6 Luna | 26.4% | 34.7% |

- **글의 두 번째 근거:** 저자 자신의 차단 로그다. 원문 "Since 26 October a small extension has logged every tool call it blocked, and the count reached 3,787 by 13 December." 결론은 스킬 문서의 규칙 대신 결정적 게이트를 쓰라는 것이다. HN 상위 댓글도 원문 "Anything in AGENTS.md, skills, prompts is merely a suggestion. If it is important a rule is not broken, it needs to be enforced through sandbox permissions and deterministic gates"였다.
- **한계:** 제목은 Opus·Sonnet이지만 벤치마크는 Codex와 OpenAI 모델로만 돌렸다. Opus·Sonnet 쪽 근거는 저자 한 사람의 로그뿐이고 비교군이 없다. 대상은 v7.0.2이고, 현재판은 계획 실행기 규칙을 고친 v7.1.0이다(직전 판 도구 8번).
- **왜 중요한가:** 강한 모델일수록 "어떻게 하라"는 절차 문서가 오히려 성능과 비용을 깎을 수 있다는 첫 공개 실험이다. Olson의 원문 진단은 "it tells the coding agents how to do something rather than what needs doing"이다. 프로세스 스킬을 쓰고 있다면 자기 작업에서 켜고 끈 결과를 직접 비교해 볼 만하다.
- **링크:** [Chavda 글](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models) · [Olson 글](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/) · [벤치마크 저장소](https://github.com/rhiever/superpowers-benchmark) · HN [50872677](https://news.ycombinator.com/item?id=50872677)

### 3. PyPI `anthropic-utils`·`claude-utils`: Anthropic SDK를 덮어쓰는 인포스틸러 (공식 GHSA malware, 00:30 UTC)

- **무엇(권고 원문):** [GHSA-qxxf-4692-6m35](https://github.com/advisories/GHSA-qxxf-4692-6m35)는 "The package is intended overwrite the real "anthropic" package and trigger during installation of the official SDK."라고 적었다. [GHSA-rgcw-2wxx-4x2f](https://github.com/advisories/GHSA-rgcw-2wxx-4x2f)는 "The package pretends to activate the Anthropic API. Instead, it exfiltrates browsers data, cryptocurrency wallets, SSH keys and other credentials"다.
- **범위:** `anthropic-utils` 0.28.1·0.28.2, `claude-utils` 1.0.0·1.0.2·1.0.3이다. 두 패키지 모두 조사 시점 PyPI에서 내려갔다. 수집처는 `server-production-799c7f84.up.railway.app`다.
- **할 일:** 의존성 목록과 잠금 파일에서 두 이름을 찾는다. 설치한 적이 있으면 그 기기의 SSH 키·API 키·브라우저 세션을 교체한다.

### 4. 짧게

- **CrowdStrike, VAPOR PANDA(ARTEX) 규모 갱신(창 경계, 원 글 12-10 · 직전 판 누락):** 원문 "approximately 290 organizations in almost 60 countries and territories, making this one of the largest agentic offensive framework attacks to date". 원문 "A single operator likely directed the campaign, sending approximately 200 short Chinese-language prompts". 11-02 판(200곳 이상)의 후속이다. [CrowdStrike](https://www.crowdstrike.com/en-us/blog/new-details-vapor-panda-global-artex-campaign/)
- **AI 에이전트가 모니터 펌웨어에서 HDCP 2.x 개인 키 12개를 찾았다(창 경계, 원 글 12-10):** Binary Ninja의 Xusheng Li가 에이전트에게 공개 펌웨어 814개(31개 브랜드 303개 모델)를 훑게 했다. 유출된 수신기 신원과 개인 키는 12쌍이었다. 원문 "Back in October, my AI agent accidentally discovered an HDCP 2.x receiver certificate and its private key in a public monitor firmware update." [Binary Ninja](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html)
- **오픈 웨이트 모델용 결정적 토렌트 규격(HN 218점, 14:26 UTC):** pirateface가 같은 모델 폴더에서는 어떤 도구로 만들어도 같은 infohash가 나오게 하는 규격을 냈다. 원문 "Peers on one infohash do not find peers on the other, so the swarm splits". 파일 정렬, piece 크기, BEP 47 패딩을 고정한다. HN에서는 유니코드 정규화를 정해야 한다는 지적이 나왔다. [PACKING_SPEC.md](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)
- **"LLM이 15일마다 공개 웹만큼 쓴다"(HN 277점, 19:06 UTC, 글은 11-14):** 원문 "we estimate that LLMs generated an indexed public web worth of output tokens every 15 days in 2026". 매출·점유율·OpenRouter 단가로 토큰량을 거꾸로 추정했다. 세계 토큰의 약 3분의 2를 차지하는 중국 수치는 글 스스로 "near impossible to verify"라고 적었다. [SID](https://www.sid.ai/research/llm-output-vs-human-text)
- **Nvidia Nanolize(The Decoder 15:08 UTC, 논문 12-07):** 테스트와 기준 출력을 먼저 고정하고 에이전트가 저장소를 처음부터 다시 쓴다. 원문 "reduces code size measured in tokens by 45.3% on average while passing all 715 frozen behavior checks". [arXiv 2612.10354](https://arxiv.org/abs/2612.10354) · [NVlabs/nanolize](https://github.com/NVlabs/nanolize)
- **SANS ISC "ArtexPot"(15:02 UTC):** ARTEX를 노린 기만 방어 개념 정리다. 원문 "not as an independently verified product or proven neutralizer"라고 스스로 적었다. [ISC](https://isc.sans.edu/diary/33618)
- **AI 관련 미검토 권고(전역 GHSA unreviewed):** OpenIDEA 0.1.57 에이전트 플러그인의 LSP 정의로 승인 프롬프트 우회(CVE-2026-151061, high, 0.1.58 수정), miniOrange "Secure MCP Server" WordPress 플러그인 CSRF(CVE-2026-148796, high), mcp-tinybird 1.0.0~1.0.3(CVE-2026-150741, medium), deepseek-harness 0.2.3-alpha.4 이하 seatbelt 정보 노출(CVE-2026-150619, low).
- **겹침:** FastMCP 새 권고(GHSA-97m6)는 도구 1번, ACE Music 로컬 API 결함은 도구 2번, Azure·OpenAI 장애는 모델 섹션에 정리했다.
- **전역 GHSA·KEV(창 안, 직접 셈):** reviewed 0건(마지막 게시 12-12 00:40 UTC), unreviewed 168건(critical 4건은 모두 AI 무관), malware 20건(npm 15, pip 5). CISA KEV 추가는 0건이다.

### 직전 판 후속

- **암호학자 성명 서명자 227명 → 255명:** 조사 시점 서명 항목을 직접 셌다. 언제 늘었는지는 확인하지 못했다.
- **HashiCorp:** 진전 없음. HCSEC-2026-64 마지막 갱신은 12-11 18:27 UTC 그대로이고, HCP Terraform 사고는 여전히 "investigating"이다(마지막 갱신 12-11 20:33 UTC).
- **NemesIIS–ARTEX:** MSRC 새 개정 없음. IIS CVE-2026-105519 KEV 기한(12-13)이 지났다.
- **진전 없음:** Vite CVE-2026-140097(새 수정판 없음, KEV 기한 12-14), Search smuggling(창 안 반박·재현 글 없음), ECDLP 논문 반응, TRACE Act, GitHub 5월 침해(Nx Console), GitLab 숨김 지시문, Exchange CVE-2026-145693, OpenCode, zotero-mcp-server(이슈 #955 질문에 답 없음).

## 써볼 만한 도구

주말 창이라 대형 랩 도구에는 창 안 새 정식판이 없다. Claude Code, Codex CLI, Antigravity CLI, Gemini CLI, MCP SDK·Inspector·명세, `anthropics/skills`, `claude-plugins-official`, `openai/plugins`가 모두 해당한다. GitHub 변경 로그도 창 안 항목이 0건이다.

### 1. (보안 업그레이드) FastMCP 3.4.15: 인증을 켠 프록시가 클라이언트 토큰을 백엔드로 넘기고 있었다. 2.x는 고치지 않는다 (공식, 릴리스 12-12 23:17 UTC · 권고 23:18 UTC)

- **무엇이 바뀌었나:** 12-10 판에서 4.2.8의 동작 변경으로 짧게 다룬 건이 high 등급 권고 [GHSA-97m6-p7v2-w9h7](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-97m6-p7v2-w9h7)로 정식 공개됐다. 3.x에도 수정이 들어갔다. 권고 원문은 "A FastMCP proxy sent the incoming `Authorization` header to its HTTP or SSE backend by default, even when the proxy's own authentication had already accepted that token."이다.
- **영향:** 원문 "The operator of the backend, or anyone who compromised it, received a token valid on the proxy and could replay it there as the user, reaching every tool that user can call." 영향 범위는 `fastmcp`·`fastmcp-slim` 3.4.15 미만과 4.0.0a1 이상 4.2.8 미만이다. 원문 "2.x is not patched; upgrade to 3.4.15 or 4.2.8." 인증이 없는 프록시, 자체 자격 증명이 있는 전송, stdio 백엔드는 해당하지 않는다.
- **함정(릴리스 원문):** "If your backend relied on receiving that token, give it its own credentials by setting `auth` or `headers` on the proxy's backend transport." 토큰 전달에 기대던 백엔드는 업그레이드 뒤 인증에 실패한다.
- **추천 이유:** 직전 판의 DNS 리바인딩 권고 7건에 이은 같은 프로젝트의 여덟 번째 권고다. 다른 주체가 운영하는 백엔드 앞에 FastMCP 프록시·게이트웨이를 두었다면 바로 올린다.
- **링크:** [v3.4.15 릴리스](https://github.com/PrefectHQ/fastmcp/releases/tag/v3.4.15) · `pip install -U "fastmcp==3.4.15"`(4.x 줄은 4.2.8 이상, 현재 4.2.9)

### 2. (써볼 만한 도구, 주의) ACE Music V1 Flash: 노트북 GPU에서 도는 오픈 웨이트 작곡 모델. Claude Code 플러그인이 함께 나왔다 (공식 저장소, v0.1.2 08:16 UTC · HN 09:30 UTC)

- **한 줄 설명(README 원문):** Qwen3.5 2B를 looped transformer로 고친 모델로, "streams whole songs on your own machine faster than they play." 출력은 "Up to 10 minutes of 48 kHz stereo, sung in 30 languages or instrumental"이고, 사양은 "Apple silicon, NVIDIA, AMD, Vulkan or CPU, down to an 8 GB laptop GPU."다.
- **에이전트 연동:** Claude Code에서는 `/plugin marketplace add ACE-Music/ACE-Music-V1-Flash` 뒤 `/plugin install acemusic@acemusic`로 붙인다. 스킬·Gemini 설치 방법도 README에 있다.
- **라이선스(주의):** 코드는 Apache-2.0이다. 가중치는 별도 커뮤니티 라이선스다. 연 매출이 50만 달러를 처음 넘으면 30일 안에 서면으로 알려야 하고, 90일 뒤부터는 별도 계약이 필요하다. 음악 생성 자체를 서비스로 내놓으려면 원문 "needs a separate written license from us, whatever your revenue."다.
- **함정(보안):** 최신 릴리스 v0.1.2에는 로그인 없는 로컬 API(`127.0.0.1:23765`)를 지키는 장치가 없다. 같은 날 17:01 UTC에 병합된 [PR #78](https://github.com/ACE-Music/ACE-Music-V1-Flash/pull/78)이 원문 "DNS rebinding (an attacker's name resolving to 127.0.0.1) makes the API same-origin to that page, so it can read and change everything" 문제를 고쳤지만, 조사 시점에 이 수정을 담은 릴리스는 없다. 직전 판 FastMCP·OpenCode와 같은 유형이다. 설치가 `curl ... | sh`이고 macOS 앱은 서명이 없어 README가 `xattr -cr`를 안내한다.
- **추천 이유:** 8GB GPU에서 곡 전체를 실시간보다 빠르게 뽑는 로컬 작곡 모델이 에이전트 플러그인과 함께 나왔다. 다만 다음 릴리스가 나올 때까지는 쓰지 않을 때 서비스를 꺼 둔다. 벤치마크 수치는 자체 보고다.
- **링크:** [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash) · [Hugging Face](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) · HN 39점([50874344](https://news.ycombinator.com/item?id=50874344))

### 3. (써볼 만한 기능) Qwen Code v0.30.0: 시작할 때 스킬 이름만 싣는 것이 기본이 됐고, 훅에 회로 차단기가 생겼다 (공식, 18:52 UTC)

- **바뀐 것(릴리스 원문):** "Adds a skills.listing setting defaulting to names-only startup, with on-demand full descriptions via a new read-only query parameter on the Skill tool." [PR #20187](https://github.com/QwenLM/qwen-code/pull/20187)에 따르면 스킬 34개 작업공간에서 스킬 목록이 차지하는 컨텍스트가 4.5k 토큰에서 1.1k 토큰으로 줄었다. 훅은 원문 "Hooks gain persistent per-hook disabling, session-scoped circuit breaking with recovery"이고, 로컬 서브세션은 `isolation: "worktree"`로 별도 체크아웃에서 편집할 수 있다.
- **주의(PR 본문):** "with names only, the model has less resident signal for choosing a skill whose name is not self-explanatory." 이름만 보고 고르기 어려운 스킬은 덜 쓰일 수 있다. 설정을 `'full'`로 되돌리면 예전처럼 동작한다.
- **추천 이유:** 스킬이 많아질수록 목록이 컨텍스트를 잡아먹는 문제를 이름만 싣는 방식으로 줄였다. 다른 에이전트에도 참고가 되는 설계다. 릴리스는 "No known breaking changes."라고 적었다.
- **링크:** [v0.30.0 릴리스](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.0)

### 4. 짧게

- **MCP Registry v1.8.27~v1.8.30(14:19~22:53 UTC):** v1.8.27은 게시 오류를 필드 단위로 돌려주고 `mcp-publisher --skip-existing`을 지원한다(원문 "Duplicate submissions still fail by default"). v1.8.30은 `/.well-known/ai-catalog.json`을 스테이징에만 켰다. [PR #1997](https://github.com/modelcontextprotocol/registry/pull/1997) 원문 "Production promotion is separate." [v1.8.27](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.27) · [v1.8.30](https://github.com/modelcontextprotocol/registry/releases/tag/v1.8.30)
- **Copilot CLI 1.0.126-3 / -4(프리릴리스, 05:00·21:47 UTC):** 원문 "Add GPT-6.3 Astra to the model picker for accounts with access." "Stalled MCP tool calls now time out instead of leaving Copilot CLI waiting indefinitely." 계정 전체 한도에 걸리면 Auto로 자동 전환하지 않고 기다리라고 묻는다. npm `latest`는 아직 1.0.125다. [1.0.126-3](https://github.com/github/copilot-cli/releases/tag/v1.0.126-3) · [1.0.126-4](https://github.com/github/copilot-cli/releases/tag/v1.0.126-4)
- **LiteLLM 1.113.4 / 1.112.6 / 1.108.31 LTS(02:52~04:22 UTC, 동작 변경):** 원문 "Changed `fips_mode` to follow the build, so the FIPS image always runs it and the `fips_mode` settings are ignored". [v1.113.4](https://github.com/BerriAI/litellm/releases/tag/v1.113.4)
- **CodexBar v0.87.0(04:02 UTC, 업그레이드 주의):** Antigravity 사용량을 원문 "the documented `agy usage --json` (v1.5.22+)"로 읽는다. 자체 OAuth 로그인과 저장된 계정 전환은 없앴다. Antigravity CLI가 1.5.22 미만이면 표시가 줄어든다. [릴리스](https://github.com/steipete/CodexBar/releases/tag/v0.87.0)
- **deepagents-code 0.2.24(08:17 UTC):** 원문 "Keep Claude threads usable when an MCP server fails to load." [릴리스](https://github.com/langchain-ai/deepagents/releases/tag/deepagents-code%3D%3D0.2.24)
- **Echo Dot으로 만든 144km² 오픈 월드(HN 271점, 14:14 UTC, 블로그 12-10):** 커스텀 Alexa 스킬에서 OpenClaw를 거쳐 Codex로 3D 게임을 만들었다. 원문 "I spent $100 on Codex". 토큰은 원문 "7.54 billion tokens, of which 7.41 billion were cached input"이었고, API 요금으로는 $2,791어치였다. 핵심 코드는 공개하지 않아 따라 쓸 새 도구는 없다. [quesma 블로그](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot)
- **창 경계(직전 판 누락):** DeepSeek Harness v0.3.0-rc.1은 12-12 12:06 UTC에 나왔다. 코드 리뷰 페이지, Linear·Notion 등 MCP·CLI 커넥터, Codex·Claude Code MCP 서버 가져오기, 실험적 IM 플러그인이 들어갔다. 깨지는 변경이 많다. 원문 "Python PTC is removed." "Raise the Node.js minimum to 24.22.3 / 26.13.1". 개인정보 관련 수정도 있다. 원문 "Session logs are no longer sent with model requests to third-party gateways that are not explicitly allowed." [릴리스](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1)
- **제외:** Chrome Gemini 스킬 개편은 12-10 블로그로 12-11 판에서 다뤘다(창 안 기사는 재보도). XDA가 소개한 `claude-overnight`는 7개월째 갱신이 없다. llm.asm(BIOS에서 바로 Qwen3.5-9B 부팅)은 시연에 가깝다.
- **창 안 새 판 없음:** Claude Code(dist-tags `stable` 2.1.332, `latest`·`next` 2.1.346 그대로), Codex CLI(0.177.4, `/persistent`는 아직 알파), claude-code-action, Antigravity CLI, OpenCode, Superpowers, openai-python·agents, Anthropic SDK·Claude Agent SDK, MCP SDK·Inspector·레퍼런스 서버, vLLM, SGLang, llama.cpp, Ollama, transformers, LangGraph, pydantic-ai, uv, n8n, Vite, GitHub MCP Server, Google ADK. zotero-mcp-server는 Registry 최신이 0.18.0 그대로다.

## 주목할 점

- **에이전트 설정 파일이 공급망 공격의 표적이 됐다.** AI Hulud는 코드가 아니라 `.claude/settings.json` 훅과 Cursor 룰을 심는다. 사람이 열 때는 신뢰 확인이 막아 주지만, 에이전트가 낯선 저장소를 `-p`·SDK·CI로 돌리면 확인 단계가 없다. 직전 판의 로컬 MCP 서버·에이전트 웹 UI 결함과 함께, "에이전트가 자동으로 읽고 실행하는 것"을 따로 점검해야 한다. 스킬·프롬프트에 적은 규칙보다 결정적 게이트가 낫다는 Superpowers 논쟁도 같은 방향이다.
- **AI 수학은 기계 검사에서 사람의 이해로 넘어가는 중이다.** Lean 검사는 며칠 만에 따라붙었지만, 수학자들은 증명이 기대는 AI 생성 이론 자체를 읽기 시작했을 뿐이다. 다음 몇 주는 그 이론 원고들에 대한 검토가 나오는지가 관건이다.
- **다가오는 일정:**
  - 이번 주: **Meta의 WhatsApp 타사 에이전트 제한·Vite KEV 기한·GitHub Copilot 모델 6종 은퇴(12-14)**, Amodei 60 Minutes 본방송(12-14 00:00 UTC), Gemini API Lyria RealTime 종료·Muse Ember 1.1 무료 기간 종료·OpenAI 셀프서브 파인튜닝 신규 작업 마감·P-256 CA 90일 인증서 기한 초과 시작·Gemini 4 Argon → Carbon 자동 라우팅(12-15), **Claude Duet이 Team 플랜에서 켜짐(12-17)**, Claude Desktop Gateway 설정 4개 미지원·Lutnick 상원 청문회·Acronis KEV 기한(12-17), Gemini agent에 OpenAI 모델 프리뷰(이번 주로 예고).
  - 12월 중후반: **Anthropic Nasdaq-100 편입(12-21)**, **Copilot Studio 실시간 에이전트 보호 차단 설정 이전 기한(12-23)**, F5 AI Guardrails KEV 기한(12-23), GPT-5.6 Sol·Terra 은퇴(12-23), PAN-OS KEV 기한(12-24), Copilot 코드 리뷰 조직 과금 기본값(12-30).
  - 그 뒤: Gemini 3.8 Flash 도입가 종료·**MCP Inspector 1.x 지원 종료(01-01)**, Zapier MCP 무료 종료(01-05), Google AI Ultra 타사 코딩 에이전트 파일럿 종료(01-09), Amodei·Mann의 음악 출판사 수정 소장 답변 기한(01-11), **Gemini 4 캐시 쓰기 과금 시작(01-12)**, Copilot 조직 대상 모델 규칙 종료(01-12), ChatGPT Enterprise dots 무료 기간 종료(01-13), Claude Opus 4.5 은퇴(01-22), **Anthropic 다음 대형 사전학습 시작(2027년 1월 이후)**, GitHub OAuth 리디렉트 URI 프래그먼트 거부(02-01), DeepSeek 상장 서류 제출 목표(02-06, 보도), VS Code Local 하네스 제거(2027년 2월), Chrome·Edge P-256 CA 불신(2027-03-15), LangGraph v3 이벤트 스트리밍 제거(1.4.0), meteorjson 유지 기한(2027-05-31).

## 조사 제약

- **본문을 직접 읽지 못한 원문:**
  - Axios·FourWeekMBA는 403이었다. Crypto Briefing·Scientific American은 변환본(r.jina.ai)으로 읽었다. The Decoder Nanolize 기사는 유료라 앞부분만 읽고 원 논문·저장소로 대체했다.
  - Anthropic Alignment Risk Update PDF는 텍스트 추출이 끝나지 않아 Digital Trends 기사와 대조하지 못했다. TechCrunch 설문 기사, The Verge "All the drama around AI's takeover of mathematics", Daniela Amodei 인터뷰, 전직 OpenAI·Anthropic 인사들의 규제 촉구 기사는 읽지 못했다.
  - Microsoft 보안 블로그·BleepingComputer·SecurityWeek·GTIG·Dragos 피드가 0건을 돌려줬다(차단 또는 형식 문제).
- **시각이 날짜만 있거나 추정인 원문:** AIR 블로그(12-10, 수정 시각만 있음), sid.ai(11-14), quesma 블로그(12-10), Anthropic 인터뷰 분석(12-10), Masad 인터뷰의 실제 날짜, 이스라엘 경쟁당국 원 발표, Altman 성명 원문, 암호학자 성명 서명자가 늘어난 시각.
- **확인하지 못한 것:**
  - AI Hulud의 창 안 마커 저장소가 운영자의 시험인지 새 피해인지, 결과 파일에 무엇이 들었는지(열지 않았다). GitHub 검색은 색인이 늦을 수 있어 빠진 저장소가 있을 수 있다.
  - OpenAI 장애의 원인과 해결 시각(조사 시점 "monitoring"), Baidu의 삭제된 원 이슈, "GPT-6.3 Astra 3배 사용량 영구화"의 근거, Superpowers 기사 수치(54.8%·65.5%)의 집계 방식.
  - 재현하지 않은 것: 모든 벤치마크(Superpowers, Nanolize, ACE Music)와 수학 주장, sid.ai 추정, 로더 동작 주장. 도구·패키지·모델은 설치하거나 실행하지 않았다. GHSA·KEV·권고 개수, 마커 저장소, 성명 서명자 수, 벤치마크 정답률은 공개 API·페이지·CSV에서 직접 셌다.
- **놓쳤을 수 있는 범위:**
  - HN은 창 안 20점 초과 스토리 48개의 제목을 모두 봤고, 그 아래는 키워드로 걸렀다. Google News 랩별 목록(약 570줄)은 제목으로 걸렀다.
  - 전역 GHSA unreviewed 168건은 AI 키워드와 critical만, MCP Registry 창 안 게시분 3,244개 버전은 벤더 이름 패턴으로만 걸렀다. npm·PyPI는 주요 패키지 약 50개, GitHub 릴리스는 142개 저장소만 봤다.
  - 주말이라 arXiv 공지가 없었다. OpenAI 중국 자회사, Lockheed F-35 협력, OpenAI APAC 대표 퇴사, Meta 에이전트 벤치마크, Huawei 10T 발언, WSJ 칩 수출 통제 기사, xAI·Grok 새 기능, 영국 AI 안전 표준 초안은 깊게 보지 못했다.
