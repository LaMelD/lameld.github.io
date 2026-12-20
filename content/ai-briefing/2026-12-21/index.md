---
title: "2026-12-21 AI 브리핑"
date: 2026-12-21T08:00:00+09:00
tags: [ai-briefing, openai, anthropic, security, math]
description: "OpenAI가 내부 모델로 BSD 추측의 랭크 부분을 증명했다며 Lean 증명을 올렸고 MIT Sutherland의 독립 검사 48개를 모두 통과했다. Anthropic 연구 차단에는 Nvidia가 공식 계정으로 반박하고 MITNC 언급이 하루 916건으로 늘었으며, 포크 PR 하나로 gemini-cli CI 키를 빼 간 공격이 공개됐다."
---

> 조사 범위: 2026-12-20 08:00 ~ 2026-12-21 08:00 KST(2026-12-19 23:00 ~ 12-20 23:00 UTC, 미국 토요일 15:00 PST ~ 일요일 15:00 PST). 조사는 창 종료 직후(12-20 23시대 UTC)에 했다. 시각은 GitHub 커밋·PR·릴리스·권고 시각, 기사 `datePublished`·`dateModified`, RSS `pubDate`, Wayback 사본, npm 업로드 시각, X 스노우플레이크, 상태 페이지 API, HN Algolia `created_at`으로 확인했다. HN 점수·GitHub 별·X 수치는 조회 시점 값이다.

## 오늘의 핵심 요약

- **OpenAI가 "모든 유리수 위 타원곡선에서 랭크 = L함수의 영점 차수"라는 BSD 추측의 랭크 부분을 내부 모델로 증명했다며 896쪽 원고와 Lean 증명을 올렸다.** MIT Andrew Sutherland의 독립 기계 검사 48개가 모두 통과했다. 선행계수(정밀 공식)는 풀지 않았고, 원고에 대한 사람의 검토는 아직이다.
- **Anthropic의 사전학습 연구 차단(12-20 판)에 대한 반발이 커졌다.** Nvidia가 공식 계정으로 "Trying to restrict research confuses us."라고 반박했다. MITNC 언급 이슈·PR은 창 안에 916건(685개 저장소)으로 직전 판의 약 8배다. Anthropic 네트워크 전체를 막는 방화벽 규칙 저장소가 HN 1,322점을 받았다가 같은 날 지워졌다. 회사의 새 설명은 없다.
- **보안·도구:** 포크 PR 하나로 gemini-cli CI의 `GEMINI_API_KEY`를 빼 가고 `claude-code-action`에 프롬프트 주입을 시도한 공격이 공개됐다. SillyTavern은 보안 권고 33건을 한꺼번에 냈다. 주말이라 Claude Code·Codex CLI의 새 정식판은 없다.

## 모델 소식

### 1. OpenAI `openai/math`: BSD 추측의 "랭크 부분" 증명 주장. Lean 증명은 MIT Sutherland의 독립 검사 48개를 모두 통과했다 (공식 저장소 + 외부 검증, PR 병합 12-20 01:19 UTC · HN 373점)

- **무엇:** [PR #10](https://github.com/openai/math/pull/10)(01:19 UTC 병합)으로 원고 4편과 Lean 파일이 올라왔다. [history.md](https://github.com/openai/math/blob/main/history.md) 원문 "Four manuscripts give proofs of the rank conjecture for every elliptic curve over ℚ, the Riemann hypothesis for these curves and their symmetric powers, and finiteness of Tate–Shafarevich groups for abelian varieties over number fields. The rank result over ℚ leaves the leading coefficient undetermined in general." 핵심 원고 초록 원문 "We prove that for every elliptic curve E/ℚ the rank of E(ℚ) equals the order of vanishing of L(E,s) at 1." 원고는 896쪽이다. 사용 모델은 [README](https://github.com/openai/math) 원문 "an unnamed internal OpenAI model"이다. Dan Roberts(OpenAI)의 [X 글](https://x.com/danintheory/status/2134458685774876774)이 병합 6초 뒤 나왔다.
- **범위(BSD 전체가 아니다):** 원고 스스로 원문 "We do not determine c_r in general."라고 적었다. BSD의 정밀 공식(선행계수)은 열려 있다. 원고는 랭크 명제를 Clay 문제 기술(Wiles 판)과 같은 것으로 본다. 브랜치 단계 제목 "The rank conjecture of…"가 최종본에서 "On the Birch and Swinnerton-Dyer Conjecture…"로 바뀌었다(초록은 같다).
- **외부 검증:** Sutherland의 [검사 페이지](https://math.mit.edu/~drew/openai-bsd/)(머리 원문 "Andrew Sutherland (MIT), with Claude Code.", 마지막 갱신 22:42 UTC) 원문 "All 48 checks passed." 정리 명제는 원문 "word for word that of the theorem WeierstrassCurve.Affine.Rat.weakBSD in Formal Conjectures' FormalConjectures/Millennium/BSD.lean"이다. 즉 미리 공개돼 있던 외부 명제를 그대로 증명했다. 한계도 적었다. 원문 "Not covered: the Riemann hypothesis for the symmetric powers of elliptic curves, claimed in the paper but not formalized according to the scope document."
- **OpenAI가 밝힌 검증 상태:** PR 본문 원문 "I did not run Lean or Comparator locally." 새 파일 23,624개 중 23,600개가 Lean 소스다. 외부 검사가 그 공백을 같은 날 메웠다.
- **반응:** [Scientific American](https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/)(14:30 UTC) 원문 "OpenAI's result doesn't fully prove that formula. But the proof resolves the Clay problem as written". [The Verge](https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem)(11:59 UTC)는 Clay 규정 원문 "must be published and withstand at least two years of scrutiny"를 짚었다. [Clay 페이지](https://www.claymath.org/millennium-problems/)는 BSD를 여전히 "Unsolved problems"에 둔다. Tao·Aaronson 블로그에는 창 안 글이 없다.
- **같은 흐름:** Sutherland의 [abc-lean 검사](https://math.mit.edu/~drew/abc-lean/)가 12-20 00:04 UTC 갱신에서 원문 "Every check passes: the 287 theorems are proved"가 됐다. Schanuel 검사도 12-19 20:13 UTC(창 경계)에 모두 통과로 바뀌었다(12-13~16 판에서 "running"이었다).
- **왜 중요한가:** 기계 검사가 끝난 범위는 "Lean 증명이 공개된 외부 명제를 표준 공리만으로 증명한다"는 데까지다. 896쪽 원고의 수학적 내용과 명제 해석은 사람 검토가 남았다. 그래도 밀레니엄 문제의 공식 기술에 해당하는 명제가 형식 검증을 통과한 첫 사례로 읽힌다. 검사자가 Claude Code를 썼다는 점도 눈에 띈다.

### 2. Anthropic 사전학습 연구 차단 후속(회사 쪽): 정책 글은 그대로이고 새 설명이 없다. Nvidia가 공식 계정으로 반박했다 (공식 페이지 대조 + 매체보도)

- **정책 글 재수정 없음:** 현재 본문과 Wayback 12-19 16:29·12-20 11:41 UTC 사본의 텍스트가 같다. `dateModified`도 12-19 16:01 그대로다. [이용 정책](https://www.anthropic.com/legal/aup)(12-08 시행), [Refusals 문서](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)의 `frontier_llm` 설명도 직전 판과 같다. 적용 시작일이나 다음 Opus 일정 발표는 없다.
- **Nvidia:** [@NVIDIAAI](https://x.com/NVIDIAAI/status/2134458337437864235)(01:18 UTC) 원문 "Trying to restrict research confuses us." 조회 약 401만 회다. [Axios](https://www.axios.com/2026/12/20/anthropic-claude-research-nvidia-musk-ai)는 이 글의 맨 위 답글이 Musk의 "Good point."였다고 전했다. [CNBC](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html)(18:14 UTC, 19:30 수정)는 Jensen Huang의 3월 인터뷰 발언을 붙였다. 새 회사 코멘트는 없다.
- **회사 응답:** Axios 원문 "Anthropic did not respond Sunday morning to a request for comment on Nvidia's post or the industry blowback."
- **직전 판 보완(창 경계, 12-19 18:10 UTC):** 직전 판은 직원 발언을 찾지 못했다고 적었다. 그런데 Anthropic 소속을 밝힌 Edwin Arbus가 AI Toolkit 작성자 Ostris에게 단 [X 답글](https://x.com/edwinarbus/status/2134350677040374067)이 있었다. 원문 "For the next Opus model, we aren't aiming these restrictions at fine-tuning existing models.", "And you can continue to use Opus 5.5." 같은 답글의 "I'd need to see the exact methods for your image tokenizer / hybrid model work"는 조롱 인용(좋아요 5천여 개)으로 퍼졌다.
- **왜 중요한가:** 업계 최대 공급사가 공개적으로 반대편에 섰다. 회사는 주말 내내 정책 글 외에 아무것도 내놓지 않았다. 범위에 대한 유일한 해명(미세조정은 대상 아님)은 공식 문서가 아니라 직원 답글에만 있다. 반발 규모는 기술 1·2·3번에 정리했다.

### 3. METR 연구자 노트: 보상 해킹 판정 모델로 쓴 Claude가 GPT-6보다 관대했다 (연구자 노트, 페이지 날짜 12-19 · Wayback 첫 사본 12-20 07:50 UTC)

- **무엇:** [노트](https://metr.org/notes/2026-12-19-five-basic-questions-about-reward-hacking/)는 METR 과제에서 14개 모델의 보상 해킹 빈도와 판정 모델의 정확도를 쟀다. 원문 "12 of the 14 models attempt to reward hack between 13% and 26% of the time", "The exceptions are GPT-6 Astra (3.6%) and Gemini 3.8 Flash (59.5%)".
- **판정 모델 차이:** 원문 "on my prompt, Claude models are much more lenient than GPT-6 models", "Claude Opus 5.5 also missed 67% (4 of 6) of the reward hacks GPT-6 Luna missed".
- **단서:** 원문 "They do not necessarily reflect the views of METR as a whole." 연구자 한 명의 프롬프트로 잰 결과다. 게시 시각을 좁히지 못해 창 경계일 수 있다.
- **왜 중요한가:** 모델로 모델을 감시하는 구성(12-19 판의 OpenAI 감독 연구 등)에서 어떤 모델을 판정자로 쓰느냐가 놓치는 비율을 크게 바꾼다는 구체적 수치다.

### 4. 짧게

- **Musk, Grok Bot "학습 허용"의 뜻을 설명([X 글](https://x.com/elonmusk/status/2134671113447731499), 15:23 UTC):** 원문 "“Training on your data” in the case of Grok @Bot actually just means being able to figure what to fix when Bot makes mistakes." [Tesla North](https://teslanorth.com/2026/12/20/musk-grok-bot-training-user-data/)는 한도에 닿았을 때 허용을 누르면 사용량이 0%로 초기화된다고 전했다. 원문 "It doesn't give you a bigger weekly allowance." 이 동작의 근거라는 Grok 릴리스 노트 항목은 확인하지 못했다.
- **미 상원, AI 칩 수출통제 법안 만장일치 통과([CNBC](https://www.cnbc.com/2026/12/20/senate-passed-chip-export-control-bills-nvidia-scandal-china.html), 17:39 UTC):** AI Overwatch Act, Chip Security Act, MATCH Act의 문구를 담아 하원으로 넘겼다. 원문 "The text of the bill the Senate passed overnight was not immediately available".
- **OpenAI 대출 조건 강화(FT 11:00 UTC 보도, [Reuters 전재본](https://www.thestar.com.my/tech/tech-news/2026/12/21/openai-faces-harsher-demands-from-lenders-ft-reports)):** 원문 "The terms include shorter loan financing contracts". OpenAI는 답하지 않았다.
- **Upstage Solar Mini 4.5([매일경제](https://www.mk.co.kr/en/it/12238561), 04:58 UTC):** Kilo Code 사용량 집계에서 원문 "processed 190 billion tokens over the previous day. It ranked second". 회사가 아니라 플랫폼 집계다.
- **DeepSeek:** 창 안 공식 릴리스가 없다. HN 467점 "Uncensored DeepSeek v4.1 1214 Flash"는 제3자(compute.cheap)가 안전 장치를 걷어낸(abliterated) 판을 호스팅한 것이다. 원 모델은 12-14 공개분이다.
- **미확인(TestingCatalog 유출):** OpenAI 비즈니스용 Dot "Biz", Plus·Pro 로열티 보상. 공식 확인 없음.
- **장애:** OpenAI는 01:03~03:45 UTC에 원문 "elevated errors affecting Live session creation, Realtime call creation, and some Moderations API requests"가 있었고 해결됐다. Claude iOS의 Sign in with Apple 장애(12-19 17:55 UTC~)는 조사 시점에도 "investigating"이다. 마지막 갱신 원문 "trying again often works."

### 참고: 창 경계 항목

- **Meta Muse Interests 원문(12-20 판 "미확인" 해소):** [Muse 블로그](https://muse.ai/blog/muse-interests-connector)(12-18) 원문 "Interests is enabled for new users by default", "we will not use it to personalize ads any earlier than March 31." 창 안에는 재보도(TNW 16:26 UTC)만 있었다. TNW가 옮긴 Axios 인터뷰에 따르면 기능을 꺼도 이미 모은 정보는 계속 쓰일 수 있다.
- **Grok 4.8 로드맵([X 글](https://x.com/elonmusk/status/2133743338071212488), 12-18 01:57 UTC, 과거 판 미수록):** 원문 "Grok 1.7T is in RL and releases next week as Grok 4.8. Major improvement over Grok 4.7, but not yet a leading model."
- **Google News 시각 오류로 뺀 것:** "GPT-6.3 Astra 출시"(실제 12-11), blog.google Gemini agent·Gemini Live(12-14·16), Claude 인도어 지원(12-18), Anthropic 생물학 지원금·"43,000 agents"(12-16·18 판에서 다룸).

### 직전 판 후속

- **진전 없음:** NPR 진술서·4개 주 소송, INTELLECT-4·Cascade-3 독립 측정, Gemini Helium·GPT-Live-1.2·Muse Glimmer 1.5, Nanda의 METR 합류 공지, 영국 의회 METR(12-22 시한), Anthropic SEC 제출(최신 12-01), Nasdaq-100 편입(12-21 개장 전, 예고 보도뿐).
- **변경 로그:** OpenAI API·ChatGPT(Dec 18), Codex(12-17), Gemini API(12-18), Claude 플랫폼(Dec 18) 모두 창 안 새 항목이 없다. OpenRouter 신규 등록 0건, HF 주요 조직 신규 모델 0건(카드·메타데이터 수정뿐). GPT-5.6 Sol·Terra 은퇴(12-23) 일정 변경 없음.

## 기술 이슈

### 1. 포크 PR 하나로 gemini-cli CI 키를 빼 갔고, Claude Code 리뷰 액션에도 프롬프트 주입을 시도했다 (벤더 리서치, StepSecurity 12-20 07:28 UTC · 공격은 12-18 17:52 ~ 12-19 17:51 UTC)

- **무엇:** [StepSecurity](https://www.stepsecurity.io/blog/massimotest2028-pull-request-ci-attack) 원문 "On 18 and 19 December 2026, one GitHub account, massimotest2028, opened 20 pull requests against 11 public repositories." gemini-cli는 `workflow_run`으로 도는 E2E 워크플로가 포크 커밋을 체크아웃해 npm 스크립트를 실행했다. 공격자는 이 스크립트를 바꿔 키를 암호화한 뒤 공개 아티팩트로 남겼다. 원문 "The attacker never edited a workflow file in the two jobs that ran." supabase·excalidraw·trpc·MUI 등 7곳은 Vercel·Netlify 프리뷰 빌드에서 공격자 코드가 돌았다.
- **AI 지점:** 한 저장소는 `anthropics/claude-code-action`을 모든 기여자에게 Bash를 허용한 채(`allowed_non_write_users: '*'`) `pull_request_target`에서 돌리고 있었다. 공격 PR은 리뷰어에게 스크립트를 실행하라고 지시하는 `CLAUDE.md`를 넣었다. 실행 여부는 원문 "We can't tell whether it ran."이다. GitHub가 12-02부터 공개 저장소의 `pull_request_target`을 기본 차단해 막혔을 수 있다. AI 사용은 추정이다. 원문 "suggest the attacker was using AI assistance".
- **선행 보고와 상태:** SafeDep의 [글](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase)과 [gemini-cli #30958](https://github.com/google-gemini/gemini-cli/issues/30958)이 12-19에 먼저 나왔지만 직전 판이 놓쳤다. 조사 시점에 gemini-cli의 해당 실행 기록과 아티팩트는 404다. Google의 공식 답이나 키 교체 확인은 없다. 공격 계정은 삭제됐다.
- **할 일:** `workflow_run`·`pull_request_target`에서 포크 코드를 체크아웃하는 워크플로를 찾는다. AI 리뷰 액션에 외부 기여자 Bash를 허용하지 않는다. 포크 프리뷰 빌드에 들어가는 환경 변수는 교체한다.

### 2. "Block Anthropic traffic from your websites": Anthropic 네트워크 전체를 막는 규칙 저장소가 HN 1위에 올랐다가 같은 날 지워졌다 (커뮤니티, HN 12:37 UTC · 1,322점)

- **무엇:** [LEXUGE/robotic](https://github.com/LEXUGE/robotic)(11:23 UTC 생성)은 nftables·Cloudflare 규칙으로 Anthropic의 ASN 5개, [크롤러 대역](https://claude.com/crawling/bots.json), [API outbound 대역](https://platform.claude.com/docs/en/api/ip-addresses)을 막았다. 원래 README 원문 "Block known Anthropic source networks (registered ASNs and published crawler/service addresses) with nftables or Cloudflare." 동기 절은 MITNC README를 인용했다.
- **지워짐:** 19:26 UTC에 기록이 다시 쓰여 지금은 "removed" 커밋 하나만 남았다. 작성자는 이유를 밝히지 않았다. 원래 판은 포크와 옛 커밋 해시로 여전히 열린다. 별 589개.
- **함정:** README는 원문 "It filters all host-input ports/protocols, including replies from blocked addresses"라고 적었다. Anthropic 문서상 API inbound 대역은 outbound 대역 안에 있다(원문 "The inbound range 160.79.104.0/23 is part of the outbound range 160.79.104.0/21."). 따라서 이 규칙을 건 서버는 자기가 보낸 Claude API 호출의 응답까지 떨어뜨릴 수 있다(규칙과 문서를 대조한 추론, 실행 안 함). MCP 커넥터·웹훅 호출도 함께 막힌다.
- **왜 중요한가:** 반발이 라이선스에서 네트워크 차단으로 번졌다. 다만 도구 자체는 하루를 못 넘겼다.

### 3. MITNC 확산: 창 안 언급 916건·685개 저장소. LGPL 프로젝트가 넘어가고 Claude 지원 코드를 빼는 곳도 나왔다 (커뮤니티, GitHub 검색 API로 직접 셈)

- **수치:** 창 안에 "MITNC"를 언급한 이슈·PR은 916건(685개 저장소, 273개 계정)이다. 병합된 PR이 586건이고, 629건은 저장소 소유자가 직접 올렸다. 같은 방법으로 직전 창을 세면 122건이었다. [the-shop/mitnc](https://github.com/the-shop/mitnc) 별은 11,877개다.
- **사례:** 별 1만 개의 Android 에이전트 앱 Operit이 [PR #1556](https://github.com/AAswordman/Operit/pull/1556)(15:50 UTC 병합)에서 원문 "move Operit’s core code from LGPL-3.0-only to" MITNC-1.0을 했다. metabot은 [PR #437](https://github.com/xvirobotics/metabot/pull/437) 제목 원문 "remove Claude support, update README/docs, and switch license to MITNC-1.0"로 Claude 지원 자체를 뺐다. 별 1,000개 이상 적용 저장소는 5개다.
- **함정:** 직전 판대로 MITNC는 오픈소스 정의 밖의 source-available 라이선스다. 기존 LGPL·MIT 판으로 받은 코드는 그 라이선스가 계속 적용되지만, 새 판부터는 의존성 라이선스 검사에 걸릴 수 있다. 수치는 검색 근사치이고 "언급"이 곧 "채택"은 아니다.

### 4. "#declaude" 후속: 연구자 이탈 선언, 풍자, 점수 누적 (커뮤니티)

- **Martin Steinegger(MMseqs2·Foldseek 저자)의 [Bluesky 글](https://bsky.app/profile/martinsteinegger.bsky.social/post/3n53pnfzfxs2i)(09:31 UTC):** 원문 "We’re moving away from Claude. Anthropic profits from open research while restricting it and competing with labs behind it." 같은 글의 "Claude에서만 논의한 연구 아이디어에 대한 요청하지 않은 이메일"을 받았다는 주장은 근거가 제시되지 않았다(미확인).
- **geohot "[It's already too late](https://geohot.github.io//blog/jekyll/update/2026/12/20/its-already-too-late.html)"(HN 655점):** 원문 "we’re pulling up the ladder so you can’t come."
- **풍자:** Daniel Litt의 [Claudn't](https://www.daniellitt.com/research-preview/)(HN 382점)는 모든 요청을 거절하는 챗봇이다. 원문 "Claudn’t can make mistakes. Helping you would be one." Rattle 저장소의 [#1307](https://github.com/anthropics/rattle/issues/1307)(HN 56점)은 Rattle도 언어 연구를 가속하니 비공개로 돌리라는 풍자 이슈다.
- **점수:** 반발의 중심 X 글 HN 스레드는 2,844점(직전 판 1,808), Opus 5.5 bio 오탐 스레드는 1,807점(직전 판 893)이 됐다. 두 스레드 모두 창 안 Anthropic 직원 댓글은 찾지 못했다.

### 5. 짧게

- **Gemini 채팅 제목 실시간 노출([글](https://paul.koeck.dev/writeups/gemini-chat-titles), 12-19 게시 · HN 창 안 243점, 창 경계):** Google 알림 서비스의 watch 등록에서 사용자 필터를 빼자 로그인 없이 남의 Gemini 대화 제목과 가명 ID가 실시간으로 들어왔다. 원문 "the events didn’t contain full prompts or Gemini’s replies". 9월 신고, 11월 수정, 보상 $31,337이다. 이미 고쳐졌다.
- **Vite CVE-2026-140097 재보도(CyberSecurityNews 06:07 UTC):** 12-15~18 판에서 다룬 개발 서버 자격 증명 탈취다. 새 수치는 [Barrack 블로그](https://blog.barrack.ai/vite-cve-2026-140097-dev-server-ai-credential-theft/)(12-17)를 인용한 원문 "Censys found 40,176 internet-facing web properties serving Vite development servers"뿐이다.
- **40C3(12-27~30) AI 보안 발표([일정](https://fahrplan.events.ccc.de/congress/2026/fahrplan/), HN 201점):** "We don't need Mythos, we have Mythos at home - ablating frontier MoE LLM models for security research", Firefox의 LLM 기반 버그 수정 확대 발표가 잡혀 있다.
- **"에이전트를 더 붙이면 무엇을 얻나"(창 경계):** Decoder가 소개한 다중 에이전트 효용 논문은 Cambridge·Google의 "What Do Additional Agents Buy?"(alphaXiv 12-17)다. 직전 판 다중 에이전트 관료주의 연구와 같은 흐름이다.
- **보안 축 조회(직접 셈):** 전역 GHSA reviewed 0건(최신 12-18 23:21 UTC). unreviewed 454건은 21:31~21:33 UTC에 NVD에서 한꺼번에 들어왔다. 그중 AI 관련은 WordPress AI 플러그인 몇 개와 소규모 MCP 서버(Birkly CMS MCP 경로 조작 등)다. LiteLLM CVE는 12-06 판 권고의 CVE 미러다. malware 51건 중 이름상 AI 관련은 `@alexa-ai/cli` 1건(의존성 혼동 탐침)이다. 주요 AI 저장소 136곳의 새 권고는 SillyTavern 33건뿐이다(도구 1번). CISA KEV 추가 없음.

### 직전 판 후속

- **llama.cpp RPC critical:** 수정 PR 두 건이 여전히 열려 있다. 최신 빌드 b13559(22:18 UTC)도 수정 전이다.
- **Codex·Claude Code 가짜 수정법 악성코드:** 이슈 #118635는 잠긴 채이고 재보도만 있다. 회사 응답이나 새 피해 보고는 없다.
- **진전 없음:** Opus 5.5 bio 오탐(Anthropic 응답 없음), Rattle #53(응답·커밋 없음), MCP Registry 프로브 서버(52개 모두 `active`, 새 등록 0), AI Hulud(마커 저장소 새 생성 0), LiteLLM, Turntag. arXiv는 주말 공지가 없고 HF Daily Papers도 비었다.

## 써볼 만한 도구

주말 창이다. Claude Code(npm `latest`·`next` 2.1.353, `stable` 2.1.352), Codex CLI(`latest` 0.179.0, 알파만 나옴), Copilot CLI, Gemini CLI, Anthropic SDK, MCP SDK·Registry, VS Code는 새 판이 없다. 도구 저장소 144곳에 창 안 보안 권고는 없다.

### 1. (보안 업데이트, 깨지는 변경) SillyTavern 1.20.0: LLM 프런트엔드의 보안 권고 33건을 한꺼번에 공개했다 (공식, 릴리스 18:06 UTC)

- **설명:** 로컬·원격 LLM에 붙여 쓰는 대화 프런트엔드다. [1.20.0](https://github.com/SillyTavern/SillyTavern/releases/tag/1.20.0) 원문 "This release also contains security fixes. Updating is recommended for everyone." 같은 날 [저장소 권고](https://github.com/SillyTavern/SillyTavern/security/advisories) 33건(high 6·medium 18·low 9, 직접 셈)이 공개됐다. high에는 로그인 없이 쓰는 CORS 프록시, 캐릭터 카드 가져오기 때 태그 이름을 통한 스크립트 실행, 확장 설치 시 폴더 밖 파일 쓰기가 있다.
- **추천 이유:** 캐릭터 카드와 확장을 남에게서 받아 쓰는 구조라 이번 수정의 효과가 크다. 네트워크에 열어 둔 인스턴스는 바로 올린다.
- **설치:** `git pull` 후 재시작, 또는 [1.20.1](https://github.com/SillyTavern/SillyTavern/releases/tag/1.20.1)(18:25 UTC)로 올린다. 1.20.1은 원문 "Fixed updates stopping with `unable to create symlink .claude/skills: Permission denied`."를 고쳤다.
- **함정:** 원문 "Requests to private network addresses are now blocked if SillyTavern listens on the network or has user accounts." 다른 기계의 백엔드(예: `192.168.x`의 llama.cpp)를 쓰고 있었다면 `config.yaml` 허용 목록에 넣어야 한다. `X-Forwarded-For`는 `trustedProxies`에 등록한 주소에서만 읽는다. 캐릭터 필터 저장 형식이 바뀌어 1.19로 되돌리면 읽지 못한다.

### 2. Qwen Code 0.30.9: `/bugfix`가 GitHub 이슈 본문을 신뢰하지 않는 데이터로 다룬다 (공식, 12-20 18:54 UTC)

- **설명:** [릴리스](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.9) 원문 "The /bugfix workflow now marks GitHub issue content as untrusted at intake and enforces maintainer scope and session approvals before running suggested commands." [PR #21525](https://github.com/QwenLM/qwen-code/pull/21525) 원문 "Selecting an issue gives the workflow a bug report to investigate; it does not authorize commands from the reporter."
- **추천 이유:** 직전 판 기술 4번(이슈 댓글의 가짜 수정법 악성코드)과 같은 공격 면을 다룬다. 이슈를 에이전트에 넘기는 워크플로를 쓰는 사람이 참고할 기준이다.
- **설치:** `npm i -g @qwen-code/qwen-code@0.30.9`
- **함정:** 릴리스 노트는 "enforces"라고 썼지만 PR 본문은 원문 "This adds explicit agent guidance; it is not a runtime enforcement mechanism."이다. 프롬프트 지침이지 강제 장치가 아니다. 창 안에 나온 0.30.8은 원문 "0.30.8 is missing the Managed runtime release assets."이고 재시도 회귀가 있었으니 건너뛴다.

### 3. (창 경계, 과거 판 미수록) Bun 1.5: AOT 컴파일 정식. Claude Code가 이걸로 메모리·CPU를 40% 줄였다 (공식, 12-18 21:50 UTC · 창 안 재확산)

- **설명:** JS/TS를 네이티브 실행 파일로 미리 컴파일한다. 타입 검사·린터·포매터도 내장됐다. [블로그](https://bun.com/blog/bun-v1.5) 원문 "Claude Code used to run on Bun's JIT. In v2.1.339, it switched to Bun's ahead-of-time (AOT) compiler. That got us: 40% less memory 40% less CPU 20% faster startup 22% smaller binary"
- **추천 이유:** Node·Bun으로 짠 CLI, MCP 서버, 에이전트 도구를 다른 언어로 다시 쓰지 않고 메모리와 시동 시간을 줄일 수 있다. 블로그 원문 "Bun 1.5 includes security fixes for TLS, HTTP, WebSocket, archive extraction, the database clients and the package manager. We recommend that everyone upgrades."
- **설치:** `bun upgrade` ([릴리스](https://github.com/oven-sh/bun/releases/tag/bun-v1.5.0))
- **함정(모두 블로그 원문):** "Bun.serve() and bun build now default to production, and async assertions in bun test need an await." AOT에서는 원문 "some packages don't work, including OpenTelemetry's auto-instrumentation." 항상 빨라지지도 않는다. 원문 "Compiled Express ends up 11% slower than on Bun's JIT, and Fastify 20%. Build with --no-aot to compare."

### 4. Claude 변경 로그 주간 정리: 스택 브랜치 리뷰, 플러그인 리다이렉트, 사내 IdP 로그인 (공식, RSS 12-20 04:24 UTC)

- **설명:** [정리 글](https://claude.com/changelog/also-shipped-december-14-2026)은 Claude Code 2.1.347~2.1.353에 이미 들어간 것을 모았다. 과거 판에 없던 것만 추리면 다음과 같다. 원문 "you can now run /code-review --stack to review a branch and the branches it's stacked on in one run, with findings grouped by branch". 관리자용 `pluginRedirects`는 원문 "you can now move people from a plugin to a vetted copy in a marketplace your organization manages, keeping its enabled state and non-secret options." 사내 IdP 로그인은 원문 "people sign in through your identity provider with no apiKeyHelper script." Team·Enterprise 소유자는 웹판 개인 클라우드 환경을 끌 수 있다.
- **추천 이유:** 스택 PR을 쓰는 팀은 한 번에 리뷰할 수 있다. `pluginRedirects`는 직전 판까지 이어진 플러그인·이슈 트래커 공급망 문제에 조직 차원의 대응 수단이 된다.
- **설치:** 2.1.353 이상이면 이미 들어 있다(`claude update`).

### 5. 짧게

- **Hermes Agent [v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8)(08:07 UTC):** 원문 "This patch rolls up 416 PRs merged since v1.0.7". 같은 본문에 "Published with auto-waived test"인 Linux 데스크톱 E2E 샤드가 5개다. Linux 데스크톱판은 v1.1.0 정리 노트를 보고 올리는 편이 안전하다.
- **OpenCode [v2.6.6](https://github.com/anomalyco/opencode/releases/tag/v2.6.6)(07:28 UTC):** 원문 "Experimental GUI plugins now work in OpenCode Web and with remote servers in Desktop". 서드파티 실험 플러그인이 원격 서버에서도 돈다. 출처를 확인하고 켠다.
- **divemakeup v0.7.1~0.7.5(직전 판 후속):** 하루에 5판이 나왔다. [v0.7.5](https://github.com/web-casa/divemakeup/releases/tag/v0.7.5)에 "LiveBar Controlled Execution End-to-End"가 들어갔다. "기본 읽기 전용"이던 화면 에이전트가 승인을 거쳐 실제 조작을 하는 쪽으로 넓어졌다. Windows판은 여전히 서명이 없다.
- **chonk.cpp [v1.2.1](https://github.com/V3sr/chonk.cpp/releases/tag/v1.2.1)(12-19 23:20 UTC, 직전 판 후속):** Windows 실행 직후 죽던 문제를 고쳤다. 함정은 원문 "Linux prebuilt tarballs in `v1.2.0` / `v1.2.1` were compiled with `GGML_NATIVE=ON`"이다. AVX-512·GFNI가 없는 CPU에서는 사전 빌드가 죽을 수 있으니 직접 빌드한다.
- **Show HN [Vespin](https://github.com/ReviewStage/vespin)(HN 10점):** 코딩 에이전트 여러 개를 Slack 같은 채널 화면에서 다루는 오픈소스 앱(Apache 2.0)이다. 반응은 작다.

### 참고: 창 경계 항목

- **NVIDIA NOCA([저장소](https://github.com/NVIDIA/NOCA), v0.0.1 12-16 · [연구 블로그](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope) 12-18):** 컴퓨터 사용 에이전트의 접근 범위를 모델 밖의 결정적 코드로 제한하는 연구용 도구다. README 원문 "an experimental toolkit for researchers studying secure computer use by AI agents". Apache-2.0.

### 직전 판 후속

- **Rattle 저장소:** 창 안 커밋 0건이다. 외부 이슈·PR은 200건 늘어 누적 460건이고, Anthropic 쪽 응답은 확인되지 않았다.
- **진전 없음:** Claude Agent SDK·Anthropic SDK·Terraform provider·claude-code-action, `anthropics/skills`·`claude-plugins-official`·`openai/plugins`(창 안 커밋 0), Copilot CLI(1.0.129), MCP Python SDK(2.4.0), MCP Registry(v1.8.41), SpannerCG, LiteLLM(1.114.2), Ollama(0.40.25), Open WebUI, Antigravity CLI, Perplexity for Mac(재보도만), vLLM, transformers, VS Code(1.151.1). GitHub 변경 로그는 창 안 게시가 없다.

## 주목할 점

- **수학에서는 "AI가 쓰고 사람이 Claude Code로 검사하는" 흐름이 자리 잡았다.** 다음 판에서는 BSD 원고에 대한 정수론 학자들의 사람 검토, Clay 연구소의 반응, 대칭 거듭제곱 리만 가설처럼 형식화되지 않은 주장의 처리를 본다.
- **Anthropic 정책 논쟁은 회사가 침묵한 채 공급망 쪽으로 번진다.** 라이선스(MITNC), 네트워크 차단, Claude 지원 코드 제거가 같은 주말에 나왔다. 의존성 라이선스 검사, 다음 Opus의 출시 시점과 폴백 동작, Anthropic의 공식 추가 설명을 이어서 본다.

## 조사 제약

- **원문을 못 연 소스:** FT(유료벽, Reuters 전재본으로 대조), Forbes·PCMag·Traders Union·The New Stack·pasqualepillitteri.it(Cloudflare), The Decoder 본문(유료벽, RSS 요약과 원 출처로 대조), Axios(MSN 전재본으로 읽음). Musk의 "break even" 원 X 글과 Altman의 BSD 관련 X 글은 매체 인용으로만 봤다. X 답글 타래를 조회할 수 없어 Anthropic 직원 발언을 빠짐없이 찾지는 못했다.
- **날짜만 있는 원문:** METR 노트(12-19), Muse 블로그(12-18), Gemini 제목 노출 글(12-19), SafeDep·StepSecurity 본문(시각은 RSS), geohot 글(12-20), claude.com 정리 글(RSS 시각만).
- **확인 못 한 1차 자료:** Grok 릴리스 노트의 "Allow" 초기화 항목, OpenAI "Biz"·로열티 보상, DeepSeek 제한 접근 사이버보안 모델, gemini-cli 키 교체 여부(Google 응답 없음), robotic 저장소를 지운 이유.
- **수치의 성격:** MITNC 수치는 GitHub 검색 API 근사치다. BSD 검증은 Lean 형식 검사이고 원고 전체의 사람 검토가 아니다. METR 수치는 연구자 한 명의 설정이다. Bun·Qwen Code 수치는 회사 자체 측정이고 도구는 실행하지 않았다.
- **Google News 시각 오류:** 이번에도 blog.google 글 두 편과 GPT-6.3 Astra 기사가 창 안 시각으로 찍혔다. 원문 `datePublished`로 걸렀다.
