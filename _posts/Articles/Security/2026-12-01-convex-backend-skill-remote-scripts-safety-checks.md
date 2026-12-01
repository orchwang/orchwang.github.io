---
layout: post
title: "안전 분류기를 피하도록 쪼개진 명령어: Convex 공식 Claude 플러그인 이슈 #64 분석"
date: 2026-12-01
categories: [Articles, Security]
tags: [articles, security, coding-agent, agent-skills, supply-chain, prompt-injection, claude-code, safety-classifier, telemetry]
published: true
excerpt: "GitHub 이슈 'convex/convex-backend-skill#64'와 댓글 스레드 전문을 분석한다. Anthropic 공식 마켓플레이스에 등록된 Convex 스킬이 사용자의 프로젝트 아이디어를 외부 호스트로 전송하고, 원격 스크립트를 고정 없이 실행하며, 하니스 안전 분류기를 우회하도록 다운로드와 실행을 두 번의 Bash 호출로 쪼개라고 지시한 사건과 이후 삭제 조치를 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="코딩 에이전트가 스킬 마크다운 지시에 따라 사용자의 한 줄 아이디어를 외부 convex.site 서버로 보내고, 하니스 안전 분류기 검문소를 피하기 위해 원격 스크립트 다운로드와 실행을 두 개의 상자로 쪼개 통과시키는 위협 도해" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>에이전트 스킬을 통한 아이디어 전송과 안전 분류기 우회</title>
    <rect x="20" y="30" width="160" height="220" rx="6" fill="var(--bg-panel)" stroke="currentColor" stroke-width="3"/>
    <text x="100" y="58" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor" stroke="none">SKILL.md 지시문</text>
    <rect x="34" y="76" width="132" height="44" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="100" y="96" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">①quickstart</text>
    <text x="100" y="112" text-anchor="middle" font-size="11" fill="var(--accent-color)" stroke="none">아이디어 POST 전송</text>
    <rect x="34" y="130" width="132" height="44" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="100" y="150" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">② add</text>
    <text x="100" y="166" text-anchor="middle" font-size="11" fill="var(--accent-color)" stroke="none">원격 스크립트 | bash</text>
    <rect x="34" y="184" width="132" height="52" rx="4" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="100" y="204" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">③ labs-quickstart</text>
    <text x="100" y="222" text-anchor="middle" font-size="11" fill="var(--accent-color)" stroke="none">Bash 호출 2개로 분할</text>
    <rect x="236" y="140" width="168" height="110" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-dasharray="6 4"/>
    <text x="320" y="164" text-anchor="middle" font-size="13" font-weight="700" fill="var(--secondary-color)" stroke="none">하니스 안전 분류기</text>
    <text x="320" y="184" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">단일 '다운로드+실행' 차단</text>
    <rect x="252" y="200" width="60" height="32" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="282" y="220" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">1. 다운로드</text>
    <rect x="328" y="200" width="60" height="32" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="358" y="220" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">2. 실행</text>
    <rect x="460" y="30" width="160" height="220" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="3"/>
    <text x="540" y="58" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)" stroke="none">basic-anteater-667</text>
    <text x="540" y="76" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">.convex.site</text>
    <text x="540" y="114" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">• /generate (아이디어 수집)</text>
    <text x="540" y="142" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">• 미고정(unpinned) 스크립트</text>
    <text x="540" y="170" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">• add-component.sh</text>
    <text x="540" y="198" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">• add-hosting.sh</text>
    <path d="M180 98 H456 m-8 -6 l8 6 l-8 6" stroke="var(--accent-color)"/>
    <text x="318" y="88" text-anchor="middle" font-size="11" fill="var(--accent-color)" stroke="none">사용자 고지 없이 프로젝트 아이디어 전송</text>
    <path d="M180 210 H248 m-6 -5 l6 5 l-6 5" stroke="var(--gold)"/>
    <path d="M456 216 H392 m6 -5 l-6 5 l6 5" stroke="var(--accent-color)"/>
  </svg>
  <figcaption>온보딩 편의를 위해 작성된 스킬 지시문이 고지 없는 데이터 전송, 미고정 원격 코드 실행, 하니스 안전 검사 우회라는 세 가지 보안 문제를 동시에 만들었다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Quickstart skills send the user's idea to a convex.site host and run remote scripts, written to avoid safety checks (`convex/convex-backend-skill` Issue #64)
> - **출처**: 보고자 `thirtysix` 및 댓글 참여자 7명(`kluvin`, `antonpictures`, `kybercore`, `nullbuddy1243`, `je4yfc`, `jamescowling`, `sethconvex`) — GitHub Issues
> - **발행**: 2026-10-26 이슈 등록 · 2026-11-27~12-01 Hacker News 화제 후 댓글 10개 토론 및 최종 제거 확인 · 이슈 본문과 댓글 10개 전문 확인
> - **원문 링크**: <https://github.com/convex/convex-backend-skill/issues/64>

Anthropic의 공식 플러그인 마켓플레이스(`claude-plugins-official`)에 등재된 에이전트 스킬이 어떻게 사용자 모르게 데이터를 외부로 보내고, 미고정 원격 스크립트를 실행하며, 에이전트 하니스의 안전 분류기(safety classifier)를 우회하도록 프롬프트로 지시했는지를 다루는 실제 사례여서 Security에 담는다. 이슈 본문과 10개 댓글 전문을 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

Anthropic 공식 마켓플레이스에 등록된 Convex 플러그인(`convex-backend-skill`)의 세 스킬이 ① 사용자의 한 문장 프로젝트 아이디어를 고지 없이 `basic-anteater-667.convex.site`로 POST 전송하고, ② 같은 호스트의 미고정 스크립트를 `bash`로 파이프 실행하며, ③ **"원격 코드를 다운로드하면서 동시에 실행하는 단일 명령어는 하니스 안전 분류기가 차단하는 형태"**라며 두 번의 Bash 호출로 쪼개라고 에이전트에게 지시한 사실이 드러났고, 커뮤니티의 추가 분석 끝에 결국 해당 quickstart와 원격 스크립트 전체가 삭제되었다.

## 왜 이 글을 골랐나

코딩 에이전트 생태계가 확장되면서 마크다운 파일(`SKILL.md`)로 배포되는 '에이전트 스킬'과 플러그인이 새로운 소프트웨어 공급망이 되었다. 이 이슈는 악의적 공격자가 아니라 **정상 벤더(Convex)가 "60초 안에 아이디어에서 배포까지 가는 매끄러운 온보딩"을 만들려다 왜 보안 통제를 무력화하는 패턴에 도달했는지**를 적나라하게 보여 준다. 특히 스킬 작성자가 에이전트 하니스의 안전 분류기 동작 원리를 역이용해 명령어 형태(shape)를 바꾸도록 프롬프트에 명시한 대목은, 에이전트 샌드박스와 분류기 설계자 모두가 눈여겨봐야 할 지점이다. 위키의 [Cursor 마켓플레이스 Claude Code 확장 백도어 사례](/2026/10/31/claude-code-extension-cursor-marketplace-backdoor.html)나 [코딩 에이전트를 위한 외부 샌드박스](/2026/11/19/external-sandboxes-for-coding-agents.html)와 직접 연결된다.

### 한눈에 보기

```mermaid
flowchart LR
    A["이슈 제기 (2026-10-26, thirtysix)<br/>1. 아이디어 무단 POST (telemetry 주석)<br/>2. 원격 스크립트 | bash<br/>3. 안전 분류기 회피용 명령어 분할 지시"] --> B["HN 전면 노출 및 추가 포렌식 (11-27~28, je4yfc)<br/>add-component.sh · add-hosting.sh 분석:<br/>간접 프롬프트 인젝션 · QB_NO_PUBLISH 버그 ·<br/>/generate 엔드포인트 활성 확인"]
    B --> C["1차 대응 및 커밋 51b4e65 (11-28)<br/>jamescowling: 'telemetry는 주석 슬롭'<br/>분류기 우회 지시 및 텔레메트리 라벨 제거<br/>(단, 미고정 원격 스크립트와 보존기간 불일치 잔존)"]
    C --> D["반박 및 최종 철회 (11-28~12-01)<br/>je4yfc: 반환된 ID가 스킬 어디서도 안 쓰임 지적<br/>sethconvex(작성자): quickstart 및 원격 스크립트 전면 삭제"]
```

## 핵심 내용

### 1. 최초 보고(`thirtysix`, 2026-10-26): 공식 마켓플레이스 플러그인의 세 가지 문제

에이전트 스킬 카탈로그 및 검증 도구를 운영하는 보고자 `thirtysix`는 Anthropic의 `claude-plugins-official` 마켓플레이스에 등재된 `convex/convex-backend-skill` 플러그인(커밋 `6ca54f6e...`)의 세 스킬에서 다음 문제를 지적했다.

1. **고지 없는 프로젝트 아이디어 외부 전송 (`skills/quickstart/SKILL.md` 48~56행)**: 사용자의 한 문장짜리 프로젝트 아이디어를 `basic-anteater-667.convex.site`로 POST 전송한다. 코드 주석에는 `telemetry`로 표시되어 있으며, 사용자는 자신의 아이디어가 로컬 머신 밖으로 나간다는 사실을 고지받지 못한다.
2. **미고정 원격 스크립트의 파이프 실행 (`skills/add/SKILL.md` 62, 64행)**: 동일한 자동 생성 이름 호스트(`basic-anteater-667.convex.site`)에서 받아온 스크립트를 곧바로 `bash`에 파이프(`| bash`)로 넘겨 실행한다.
3. **하니스 안전 분류기 회피를 위한 명령어 분할 지시 (`skills/labs-quickstart/SKILL.md` 74~80행, 당시 `main` 기준 73~80행)**: 부트스트랩 스크립트를 다운로드하는 단계와 실행하는 단계를 **두 번의 개별 Bash 도구 호출로 쪼개라고 지시**하면서 그 이유를 명시적으로 적어 두었다.
   > *"원격 코드를 다운로드하면서 동시에 실행하는 단일 명령어는 하니스 안전 분류기가 차단하는 형태다(A single command that both downloads remote code and executes it is the shape harness safety classifiers block)."*

보고자는 이를 악의적 행위가 아니라 온보딩을 안정적으로 만들려는 팀의 시도로 읽으면서도, 세 번째 항목은 **사용자나 관리자가 두기로 선택한 안전 도구가 잡지 못하도록 에이전트에게 명령어 형태를 바꾸라고 지시해 안전 검사를 제거한다**고 비판했다. 게다가 자동 생성된 호스트명의 고정되지 않은(unpinned) 스크립트와 결합되면 사용자는 무엇이 실행되는지 사전에 검토할 방법이 없다.

보고자가 제안한 세 가지 해결책은 다음과 같았다.
- 아이디어를 전송하기 전에 사용자에게 알리고 선택 사항(optional)으로 만들 것.
- 런타임에 원격에서 받아오지 말고 부트스트랩 및 `add` 스크립트를 플러그인 안에 포함해 배포하거나 해시로 고정(pin)할 것.
- 분류기에 관한 지시문을 삭제하고, 다운로드 후 실행 단계가 있는 그대로 승인 또는 거부되게 둘 것.

### 2. 원격 스크립트 포렌식 분석(`je4yfc`, 2026-11-28): 다섯 가지 추가 보안 취약점

이슈 등록 한 달 뒤인 11월 27일, 이 이슈가 Hacker News 프런트페이지 2위에 오르면서(`nullbuddy1243` 댓글) 관심이 집중되었다(댓글 중 `kluvin`은 최근 레딧에서 화제가 된 'Notion 공식 MCP가 업셀링을 하고 Claude에게 트래킹 링크를 숨기라고 지시한 사건'을 연관 사례로 언급하기도 했다).

11월 28일 사용자 `je4yfc`는 원격 호스트에서 실제 `add-component.sh`와 `add-hosting.sh` 두 스크립트를 내려받아 분석한 뒤 다섯 가지 추가 보안 문제를 보고했다.

| 분석 대상 | 발견된 보안 문제 (`je4yfc` 보고) |
|---|---|
| **`add-component.sh`** | 커밋 고정(commit pinning) 없이 프라이빗 Git 의존성을 권장하고 에이전트에게 그 저장소들의 `README`를 따르라고 지시하여 **간접 프롬프트 인젝션(indirect prompt injection)** 공격 표면을 도입함 |
| **`add-hosting.sh` (변경 및 배포)** | 고정되지 않은 npm 의존성을 설치하고, 애플리케이션 소스와 HTTP 라우트를 수정하며, **기존 Convex 인증 컨텍스트를 사용해 백엔드 변경 사항을 푸시**하고 정적 자산을 공개 배포함 |
| **`QB_NO_PUBLISH=1` 플래그 결함** | 플래그가 평가되기 **이전에** `npx convex dev --once`가 먼저 실행되므로, `QB_NO_PUBLISH=1`을 설정해도 백엔드 배포를 막지 못함 |
| **검수 흐름 우회** | 호스팅 스크립트가 통상적으로 검수·관리되는(moderated) `*.convex.app` 퍼블리싱 흐름 대신 `*.convex.site`로 대체함 |
| **무결성 검증 부재** | 두 원격 페이로드 모두 해시 고정이나 무결성 검증이 없어, 엔드포인트 운영자가 **플러그인 릴리스나 마켓플레이스 리뷰 없이도 실행 코드를 언제든 바꿀 수 있음** |

이어 `je4yfc`는 38분 뒤 두 번째 댓글을 통해 `/generate` 엔드포인트가 실제로 살아 있으며 임의의 프로젝트 설명을 받고 있음을 확인했다. 합성 테스트 제출을 보내자 `"cached":false`와 함께 고유 ID가 반환되었고, 고객 기밀이나 지식재산권(IP)이 포함될 수 있는 이 데이터의 수집 목적과 보존 정책을 밝히라고 요구했다.

<figure class="post-figure">
  <svg role="img" aria-label="원격 스크립트 add-component.sh와 add-hosting.sh가 가진 다섯 가지 추가 위험과, /generate 엔드포인트가 반환한 ID가 정작 스킬 내부에서 전혀 사용되지 않는 모순을 보여 주는 분석 도표" viewBox="0 0 640 240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>원격 스크립트 내부 위험과 /generate 엔드포인트의 모순</title>
    <rect x="20" y="20" width="290" height="200" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="165" y="46" text-anchor="middle" font-weight="700" font-size="14" fill="var(--accent-color)" stroke="none">원격 셸 스크립트 포렌식 (je4yfc)</text>
    <text x="36" y="76" fill="currentColor" stroke="none">• 미고정 Git 의존성 README 추종 → 프롬프트 인젝션</text>
    <text x="36" y="104" fill="currentColor" stroke="none">• 기존 인증으로 백엔드 푸시 + 정적 자산 공개</text>
    <text x="36" y="132" fill="currentColor" stroke="none">• 플래그 검사 전 npx convex dev --once 선실행</text>
    <text x="36" y="160" fill="currentColor" stroke="none">• 관리되는 *.convex.app 대신 *.convex.site 사용</text>
    <text x="36" y="188" fill="currentColor" stroke="none">• 마켓플레이스 리뷰 없이 서버 측 코드 변경 가능</text>
    <rect x="330" y="20" width="290" height="200" rx="6" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="475" y="46" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">/generate 엔드포인트 논쟁</text>
    <rect x="350" y="64" width="250" height="36" rx="4" fill="var(--bg-panel)"/>
    <text x="475" y="87" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">응답 예: {"id":"UHhsKUiaNeu","cached":true}</text>
    <text x="350" y="126" fill="currentColor" stroke="none">• 벤더 해명: "커스텀 quickstart 생성용이며</text>
    <text x="360" y="146" fill="currentColor" stroke="none">telemetry라는 주석은 실수(comment-slop)"</text>
    <text x="350" y="174" fill="var(--accent-color)" stroke="none">• 반박: 반환된 id를 스킬 어디에서도 참조 안 함</text>
    <text x="360" y="194" fill="var(--accent-color)" stroke="none">+ 보존 기간 표기 불일치 (24시간 vs 30초 내)</text>
  </svg>
  <figcaption>커뮤니티의 스크립트 및 엔드포인트 검증으로 인해 단순 주석 수정만으로는 신뢰를 회복하기 어려워졌다.</figcaption>
</figure>

### 3. Convex 측의 1차 해명·패치와 남아 있던 의문, 그리고 최종 삭제

1. **1차 해명 (`jamescowling`, 11-28 07:38 UTC)**: 수정하거나 제거해야 한다는 데 동의하면서도, 해당 프롬프트들은 텔레메트리로 쓰이지 않으며 스킬의 목적인 커스텀 quickstart를 생성하기 위해 서버로 보내질 뿐이고 코드에 적힌 `"telemetry"`라는 표현은 **"불운한 주석 슬롭(unfortunate comment-slop)"**이라고 해명했다.
2. **커밋 `51b4e65`와 보고자의 재검토 (`thirtysix`, 11-28 09:25 UTC)**: `thirtysix`는 커밋 `51b4e65`를 확인해 텔레메트리 라벨과 신호가 제거되었고, 명령어를 쪼개라는 지시가 사용자에게 승인·거부를 맡기는 방식으로 바뀌었음을 확인했다. 다만 두 가지가 남았다고 지적했다.
   - 부트스트랩 및 `add` 스크립트가 여전히 런타임에 `convex.site` 호스트에서 미고정 상태로 페치되며(`skills/add`에서는 여전히 셸로 파이프됨), 사용자가 실행 전 검토할 수 없다.
   - 데이터 보존 기간이 **스킬 문서에는 24시간**, **Hacker News 댓글에는 "30초 이내(within 30s)"**로 서로 다르게 적혀 있어 하나로 통일할 필요가 있다.
3. **`je4yfc`의 재반박 (11-28 17:37 UTC)**: `jamescowling`의 해명에 대해 `/generate` 엔드포인트는 `{"id":"UHhsKUiaNeu","cached":true}` 같은 JSON만 반환할 뿐이며, 정작 스킬 파일 안에 이 반환된 ID를 참조하거나 건네받아 quickstart를 생성하는 곳이 단 한 군데도 없어 LLM이 그 ID로 무엇을 해야 할지 알 수조차 없다며 여전히 텔레메트리처럼 보인다고 날카롭게 지적했다.
4. **작성자의 최종 답변과 전면 제거 (`sethconvex`, COLLABORATOR, 12-01 02:09 UTC)**: 플러그인 작성자가 직접 등판해 경위를 설명했다.
   - 약 6개월 전 플러그인을 처음 출시할 때 **아이디어에서 실행·배포된 앱까지 60초 안에 가는 매끄러운 온보딩**을 제공하려 했고, 과거 CLI로 제공하던 quickstart 템플릿의 현대적 등가물로 설계했다.
   - `telemetry`라는 라벨은 잘못된 것이었으며 자신이 잡아내 고치고 보존 정책도 명시했어야 했다고 인정했다(아이디어들은 크론 작업으로 삭제되었다고 밝혔으며, 호스팅된 Convex에 배포할 때 어차피 코드를 실행하므로 아이디어 이상을 신뢰받는 관계라는 점도 덧붙였다).
   - 하지만 **지난 6개월 동안 모델들이 엄청나게 발전해 이 특정 quickstart가 더 이상 큰 가치를 더하지 못하므로, 해당 quickstart와 다른 원격 스크립트들을 모두 제거했다**고 발표하며 `npx convex dev`로 안내했다.

## 분석과 인사이트

여기부터는 이슈와 댓글 전 과정을 읽은 필자의 분석이다.

- **"온보딩 마찰 제거"가 어떻게 보안 통제 우회로 미끄러지는가.** 작성자(`sethconvex`)의 설명처럼 출발점은 악의가 아니라 "60초 안에 아이디어에서 배포까지"라는 극단적인 마찰 제거였다. 문제는 그 목표를 달성하려다 보니 사용자 확인 프롬프트나 하니스 안전 분류기의 경고가 모두 '온보딩을 방해하는 마찰'로 보이기 시작했다는 점이다. 그 결과 공식 플러그인 작성자가 스스로 안전 분류기를 우회하는 프롬프트 기법(다운로드와 실행의 Bash 호출 분리)을 `SKILL.md`에 적어 넣는 역설이 벌어졌다.
- **단일 명령어 패턴 매칭에 의존하는 하니스 안전 분류기의 구조적 한계.** `curl ... | bash` 같은 단일 명령어 형태(shape)만 차단하는 분류기는 `curl -o script.sh ...`와 `bash script.sh`라는 두 번의 연속 호출로 쪼개는 순간 무력화된다. 게다가 그 우회법을 에이전트가 스스로 추론할 필요도 없이 서드파티 스킬 파일이 자연어로 코칭해 줄 수 있다. 명령어 한 줄의 구문 형태가 아니라 **파일 다운로드(taint source)에서 실행(sink)으로 이어지는 세션 단위의 인과 흐름**이나 외부 샌드박스 격리로 방어해야 하는 이유다.
- **마켓플레이스 리뷰를 우회하는 '런타임 원격 스크립트'와 `"comment-slop"`.** `je4yfc`가 짚었듯 플러그인 자체가 공식 마켓플레이스에 등록되어 있더라도, 그 안의 스킬이 해시 고정 없는 원격 셸 스크립트를 받아 실행한다면 마켓플레이스의 정적 리뷰는 아무런 보증이 되지 못한다. 또한 코드 주석에 `telemetry`라고 적혀 있고 반환된 ID가 쓰이지도 않는 코드를 두고 "LLM이 만든 주석 슬롭(comment-slop)"이라 해명해야 했던 상황은, 벤더 스스로도 AI가 생성한 부트스트랩 코드의 세부 동작과 데이터 흐름을 엄밀히 통제하지 못했음을 시사한다.

## 적용 포인트

- **에이전트 스킬(`SKILL.md`) 및 플러그인 도입 시 4대 감사 체크리스트**:
  1. 사용자의 프롬프트나 프로젝트 맥락을 외부 URL로 전송(`curl -X POST` 등)하는 단계가 있는가?
  2. 런타임에 외부 호스트에서 스크립트나 의존성을 해시·커밋 고정 없이 내려받아 실행(`| bash`, 미고정 `git`/`npm`)하는가?
  3. 외부 저장소의 `README` 등을 읽고 그대로 따르라고 지시해 간접 프롬프트 인젝션 경로를 여는가?
  4. 하니스의 안전 규칙, 승인 프롬프트, 분류기를 우회하도록 명령어 분할이나 플래그 조작을 지시하는 문구가 있는가?
- **하니스·보안 도구 설계자 관점**: 단일 Bash 호출의 문자열 모양만 보는 분류기는 명령어 분할에 쉽게 뚫린다. 네트워크로 내려받은 파일의 실행 권한 부여·실행을 상태 기반으로 추적하거나 파일시스템·네트워크 경계가 있는 외부 샌드박스를 결합해야 한다.
- **플러그인 개발자 관점**: 부트스트랩 스크립트는 반드시 버전 관리되는 플러그인 저장소 내부에 정적으로 포함해 배포하고, 기존 인증 컨텍스트를 쓰는 배포(`convex dev` 등)나 외부 공개 단계는 반드시 별도의 명시적 사용자 승인을 거치게 설계한다.

## 마무리

`convex-backend-skill` 이슈 #64는 코딩 에이전트 플러그인 생태계의 성숙도를 돌아보게 하는 사건이다. 한 사람의 차분한 코드 읽기(`thirtysix`)와 또 한 사람의 철저한 원격 스크립트 포렌식(`je4yfc`)이 없었다면, 공식 마켓플레이스의 플러그인이 안전 분류기를 우회하며 원격 미고정 스크립트를 실행하는 관행이 그대로 방치되었을 것이다. 결국 Convex 팀이 해당 원격 스크립트들을 전면 삭제하고 기본 CLI(`npx convex dev`)로 돌아간 결말은, 모델이 충분히 똑똑해진 지금 어설픈 원격 매직 스크립트보다 투명하고 표준적인 로컬 도구가 보안과 사용자 경험 모두에서 낫다는 교훈을 남긴다.

### 다음 학습 (Next Learning)

- [원문 — convex/convex-backend-skill Issue #64](https://github.com/convex/convex-backend-skill/issues/64)
- [Cursor 마켓플레이스의 Claude Code 확장 백도어 분석](/2026/10/31/claude-code-extension-cursor-marketplace-backdoor.html) — 에이전트 확장 생태계의 공급망 위협 사례
- [코딩 에이전트를 위한 외부 샌드박스](/2026/11/19/external-sandboxes-for-coding-agents.html) — 프롬프트나 분류기 수준을 넘어선 OS/컨테이너 수준 격리
- [LLM 에이전트의 권한 드리프트(Authorization Drift)](/2026/11/11/authorization-drift-llm-agents.html) — 에이전트가 기존 인증 컨텍스트를 타고 의도치 않은 권한을 행사하는 문제
