---
layout: post
title: "에이전트에게 증거를 요구하라: Claude Code 팀은 검증을 어떻게 설계하나 (Addy Osmani)"
date: 2026-11-19
categories: [Articles, AI-Engineering]
tags: [articles, ai, claude-code, coding-agent, agentic-engineering, verification, testing, code-review, evaluation]
published: true
excerpt: "Addy Osmani가 claude.dev 블로그에 쓴 'How the Claude Code team thinks about verification'을 분석·정리한다. 코드의 약 90%를 Claude가 쓰고 리뷰하는 팀이 왜 E2E·property·differential 테스트에 투자하는지, 그리고 검증기 자체를 어떻게 '정직하게' 유지하는지(base 브랜치에서 읽는 규칙, observe 모드 게이트, 리뷰어를 평가하는 eval, 놓친 버그를 규칙으로 바꾸는 루프)를 짚는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="맨 위에 '완료 정의' 관문이 있고 그 옆에서 엔지니어가 증거를 검토한다. 그 아래로 에이전트들이 세로로 줄을 서서 각자 증거 카드를 들고 있다. 첫째는 E2E 스크린샷, 둘째는 property 반례, 셋째는 old/new 비교표다. 맨 아래에는 에이전트 수십 개가 병렬로 줄을 선다는 설명이 있다." viewBox="0 0 320 316" xmlns="http://www.w3.org/2000/svg">
  <title>diff를 한 줄씩 읽는 대신, 증거를 든 에이전트들이 '완료 정의' 앞에 줄을 선다</title>
  <defs>
    <marker id="cv-up" markerWidth="10" markerHeight="10" refX="5" refY="5" orient="auto">
      <path d="M0 0 L8 5 L0 10 z" fill="var(--secondary-color)"/>
    </marker>
  </defs>

  <!-- kicker -->
  <text x="160" y="16" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.75"><tspan text-decoration="line-through">diff를 한 줄씩 읽기</tspan> → 증거를 검토하기</text>

  <!-- engineer -->
  <circle cx="34" cy="44" r="9" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <path d="M18 78 Q18 58 34 58 Q50 58 50 78 z" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <text x="34" y="94" text-anchor="middle" font-size="12" fill="currentColor" font-weight="700">엔지니어</text>

  <!-- Definition of Done gate -->
  <rect x="64" y="30" width="246" height="60" rx="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.4"/>
  <rect x="64" y="30" width="246" height="8" rx="3" fill="var(--accent-color)" opacity="0.85"/>
  <text x="187" y="62" text-anchor="middle" font-size="16" fill="var(--accent-color)" font-weight="700">완료 정의</text>
  <text x="187" y="81" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.8">Definition of Done</text>

  <!-- queue spine: agents move up toward the gate -->
  <line x1="34" y1="276" x2="34" y2="110" stroke="var(--secondary-color)" stroke-width="2.4" stroke-dasharray="4 4" marker-end="url(#cv-up)"/>

  <!-- agent 1 + E2E evidence -->
  <rect x="18" y="114" width="32" height="32" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <rect x="26" y="124" width="5" height="5" fill="currentColor"/>
  <rect x="37" y="124" width="5" height="5" fill="currentColor"/>
  <rect x="26" y="135" width="16" height="3" fill="currentColor" opacity="0.6"/>
  <rect x="64" y="108" width="246" height="46" rx="6" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <rect x="72" y="116" width="40" height="30" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <line x1="72" y1="122" x2="112" y2="122" stroke="currentColor" stroke-width="1.2"/>
  <path d="M82 134 L89 140 L102 127" fill="none" stroke="var(--secondary-color)" stroke-width="2.4"/>
  <text x="120" y="127" font-size="13" fill="currentColor" font-weight="700">E2E 스크린샷</text>
  <text x="120" y="145" font-size="12" fill="currentColor" opacity="0.75">사용자 흐름이 끝까지 동작</text>

  <!-- agent 2 + property counterexample -->
  <rect x="18" y="172" width="32" height="32" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <rect x="26" y="182" width="5" height="5" fill="currentColor"/>
  <rect x="37" y="182" width="5" height="5" fill="currentColor"/>
  <rect x="26" y="193" width="16" height="3" fill="currentColor" opacity="0.6"/>
  <rect x="64" y="166" width="246" height="46" rx="6" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <rect x="72" y="174" width="40" height="30" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="84" y="195" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">∀x</text>
  <text x="104" y="195" text-anchor="middle" font-size="14" fill="var(--accent-color)" font-weight="700">✗</text>
  <text x="120" y="185" font-size="13" fill="currentColor" font-weight="700">property 반례</text>
  <text x="120" y="203" font-size="12" fill="currentColor" opacity="0.75">수천 개 입력 중 깨진 1개</text>

  <!-- agent 3 + differential table -->
  <rect x="18" y="230" width="32" height="32" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <rect x="26" y="240" width="5" height="5" fill="currentColor"/>
  <rect x="37" y="240" width="5" height="5" fill="currentColor"/>
  <rect x="26" y="251" width="16" height="3" fill="currentColor" opacity="0.6"/>
  <rect x="64" y="224" width="246" height="46" rx="6" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <rect x="72" y="232" width="40" height="30" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <line x1="92" y1="232" x2="92" y2="262" stroke="currentColor" stroke-width="1.2"/>
  <line x1="72" y1="242" x2="112" y2="242" stroke="currentColor" stroke-width="1"/>
  <line x1="72" y1="252" x2="112" y2="252" stroke="currentColor" stroke-width="1"/>
  <rect x="94" y="243" width="16" height="8" fill="var(--accent-color)" opacity="0.6"/>
  <text x="120" y="243" font-size="13" fill="currentColor" font-weight="700">old/new 비교표</text>
  <text x="120" y="261" font-size="12" fill="currentColor" opacity="0.75">옛 시스템의 출력 = 정답지</text>

  <!-- more agents -->
  <circle cx="26" cy="288" r="2.5" fill="currentColor" opacity="0.6"/>
  <circle cx="34" cy="288" r="2.5" fill="currentColor" opacity="0.6"/>
  <circle cx="42" cy="288" r="2.5" fill="currentColor" opacity="0.6"/>
  <text x="187" y="300" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.75">… 에이전트 수십 개가 병렬로 줄을 선다</text>
</svg>
<figcaption>사람이 모든 diff를 읽는 대신 '완료'를 정의하고, 에이전트는 증거를 들고 그 앞에 선다.</figcaption>
</figure>

## 원문 정보

> - **제목**: How the Claude Code team thinks about verification
> - **부제**: How end-to-end, property and differential tests let coding agents verify their work with evidence, and what the Claude Code team does to keep its verifiers honest.
> - **출처**: Addy Osmani — Claude 블로그 Engineering 카테고리 ([claude.dev](https://claude.dev/blog/))
> - **발행**: 2026-11-16 · 약 10분 분량
> - **원문 링크**: <https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/>
> - **토론**: [Hacker News](https://news.ycombinator.com/item?id=50529612)

Anthropic 내부에서 Claude Code를 만드는 팀이 직접 밝힌 **검증(verification) 운영 방식**이다. 일반론적인 "테스트를 잘 쓰자"를 넘어, 에이전트가 코드를 대부분 쓰는 환경에서 **검증 계층 자체를 하나의 시스템으로 다루는 법**을 구체적인 장치 수준(체크리스트 39개, 3라운드 에스컬레이션, observe/enforce 게이트 등)까지 공개했다는 점에서 Articles에 담는다. 원문은 같은 블로그의 이전 글 [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)을 언급하며, 이번 글은 검증 방식에 "더 깊이 들어간다"고 밝힌다.

## 한 줄 요약 (TL;DR)

에이전트를 여러 개 동시에 돌릴 수 있느냐는 **검증 루프가 있느냐**에 달려 있다. 테스트 중에서는 속이기 어려운 **E2E**, 사람이 놓치는 엣지 케이스를 찾는 **property 테스트**, 옛 시스템을 정답지로 쓰는 **differential 테스트**에 투자하고, 무엇보다 검증기를 **변경이 손댈 수 없는 곳에 두고, 실제로 중요했던 버그로 채점하고, 놓친 것을 규칙으로 남기고, 그 규칙을 주기적으로 가지치기**하라는 것이 핵심이다. 그러면 엔지니어의 일은 "모든 diff를 읽는 것"에서 "완료(done)를 정의하고 증거를 검토하는 것"으로 바뀐다.

## 왜 이 글을 골랐나

이 위키는 그동안 코딩 에이전트를 다루는 글을 여러 각도에서 모아 왔다. [Loop Engineering](/2026/06/19/loop-engineering.html)은 "에이전트를 프롬프트하는 시스템"을, [짧은 목줄(Short Leash)](/2026/07/06/short-leash-ai-coding.html)은 사람의 통제를, [아직도 코드를 읽으세요?](/2026/09/18/do-you-still-read-the-code.html)는 "코드를 읽느냐 마느냐"라는 갈림길을 다뤘다. 이 글은 그 질문들에 대한 **실무 팀의 현재 답**에 가깝다. 코드를 다 읽지 못한다면 무엇을 믿을 것인가? 답은 "증거"이고, 그 증거를 만드는 장치가 무엇이며 그 장치를 어떻게 유지보수하는지가 이 글의 내용이다.

또 하나 눈에 띄는 점은 [TDD By Example](/2026/06/19/tdd-by-example.html) 같은 고전적 테스트 규율이 에이전트 시대에 **사라지는 게 아니라 더 중요해진다**는 사실을 현장 사례로 보여 준다는 것이다. 다만 테스트를 쓰는 주체와 테스트가 겨냥하는 대상(사람의 실수 → 에이전트의 편향)이 바뀌었다.

**한눈에 보기 — 이 글이 그리는 검증 루프의 척추**

```mermaid
flowchart TB
  A["① 에이전트가 변경 작성"] --> B["② 로컬 cheap check<br/>test · build · lint<br/>+ verify 스킬로 앱 실제 실행"]
  B --> C["③ diff 트리거 체크리스트 3~10개<br/>+ REVIEW.md 기반 리뷰<br/>규칙은 base 브랜치에서 읽음"]
  C --> D{"검사 통과?"}
  D -->|"실패 → 수정 재시도"| A
  D -->|"3라운드 후에도 실패"| E["사람에게 에스컬레이션"]
  D -->|"통과"| F["④ 커밋 · 검증 방식 스탬프<br/>none 포함"]
  F --> G["⑤ revert · 리젝트 · incident로<br/>리뷰어를 평가"]
  G --> H["⑥ 놓친 패턴을 규칙으로 승격<br/>반증 에이전트 3개 + 사람 승인"]
  H -->|"규칙 추가"| C
  H -.->|"주기적으로"| P["규칙 · 테스트 가지치기"]
```

## 핵심 내용

### 서론: 검증 루프가 위임의 단위다

원문은 숫자 두 개로 시작한다.

- Claude Code 팀의 코드는 **대부분(~90%)이 Claude가 작성하고 리뷰**한다. 이 규모에서는 에이전트가 **증거로** 자기 작업을 검증하게 만드는 일이 극도로 중요해진다.
- 구조화된 파일 생성 과제에 대한 내부 테스트에서, **별도의 grader가 rubric으로 Claude의 결과를 확인**하게 했더니 일반 프롬프팅 루프 대비 과제 성공률이 **최대 10포인트** 올랐고, **가장 어려운 문제에서 개선폭이 가장 컸다**.

논지는 이렇다. 검증 루프가 없으면 사람이 전부 확인해야 하므로 Claude를 한두 개밖에 못 돌린다. 있으면 수십, 수백 개를 병렬로 돌릴 수 있다. 그리고 예전에는 비쌌던 검증 수단(테스트, 벤치마크, 명세, 실제 E2E 실행)이 이제는 에이전트에게 **값싸게 요청할 수 있는 것**이 되었다. 한번 생성된 테스트는 소프트웨어로 실행되므로, 추가 토큰을 거의 쓰지 않고 자주 돌릴 수 있다.

루프를 닫는 방법도 언급한다. 예를 들어 에이전트가 "로그에 사용자 데이터가 찍히는지" 검사하는 테스트에서 반복해서 실패한다면, hook을 만들거나 `CLAUDE.md`에 더 명시적인 규칙을 추가해 같은 문제가 (대체로) 다시 생기지 않게 할 수 있다.

### 1부. 모든 테스트가 같지 않다: 투자할 만한 세 가지

먼저 테스트 종류와 무관한 **실패 모드 두 가지**를 경고한다.

- **Flaky 테스트**는 에이전트에게 "코드를 고치는 대신 다시 돌려 보라"를 가르친다.
- **느린 테스트**는 배치당 수행하는 검사 수를 줄여 문제 위치를 특정하기 어렵게 만든다. 무거운 테스트는 커밋 **전에** 배치하는 게 낫다.

#### E2E 테스트 — 하나만 고른다면 이것

E2E 테스트는 "장바구니에 담기 → 결제 → 확인 페이지 이동" 같은 **실제 사용자 흐름**을 기술한다. 원문이 꼽는 강점은 다음과 같다.

- **속이기 어렵다**: 기능 전체가 동작하거나, 안 하거나 둘 중 하나다.
- **완료 기준이 명확**하고, **무엇이 깨졌는지 구체적으로** 알려 준다. 유닛 테스트는 `Error: Timeout after 30 seconds`만 보여 줄 수 있지만, E2E 테스트는 깨진 부분을 설명과 함께 스크린샷으로 보여 줄 수 있다.
- 유닛 테스트는 빠르고 덜 flaky하지만, **통과하면서도 기능을 깨뜨릴 수 있다**. 에이전트도 테스트도 전체 과제를 이해하지 못하기 때문이다.

실천 측면에서는 에이전트에게 **실행 중인 시스템에 대한 손과 눈**을 주라고 한다. CDP, 시뮬레이터, API 하니스 같은 도구로 앱을 부팅·조작·관찰하는 skill을 쓰면 된다. 또 **feature map**(사용자 관점에서 기능을 나열하고 경로, 단축키, selector, 기대 결과를 적은 문서)이 에이전트의 가이드이자 채점 rubric 역할을 할 수 있다.

#### Property 테스트 — 깨질 수 없는 제약

대부분의 테스트는 "무엇이 잘못될 것 같은가"라는 **작성자의 예상**에 기반한다. Property 테스트는 사람이 놓치기 쉬운 엣지 케이스, 곧 **에이전트가 자주 실패하는 지점**을 노린다. "절대 실패하지 않을 것 같은 명제"를 쓰고, 라이브러리(JS/TS의 fast-check, Python의 Hypothesis, Rust의 proptest 등)가 수천 개의 입력을 생성해 반례를 찾게 한다.

원문이 드는 대표적 property는 네 가지다.

| Property | 의미 |
| --- | --- |
| Round-trip encoding | X를 encode한 뒤 decode하면 다시 X가 된다 (파싱·직렬화에도 적용) |
| Invariant | 항상 참이어야 하는 것 (예: 계좌 잔고는 음수가 될 수 없다) |
| Idempotency | 마이그레이션·정규화·재시도를 두 번 해도 한 번 한 것과 같다 |
| Equivalence | 최적화된 코드가 단순하지만 올바른 코드와 같은 결과를 낸다 |

<figure class="post-figure">
<svg role="img" aria-label="세 가지 테스트를 무엇을 정답지로 삼는가로 비교한 세로 카드. E2E 테스트는 실제 사용자 흐름과 feature map을 정답지로 삼아 유닛 테스트는 통과해도 깨진 기능을 잡고, 깨진 지점의 스크린샷을 증거로 낸다. Property 테스트는 round-trip, invariant, idempotency, equivalence 같은 깨질 수 없는 명제를 정답지로 삼아 에이전트가 예상 못 한 엣지 케이스를 잡고, 라이브러리가 찾은 반례를 증거로 낸다. Differential 테스트는 옛 시스템의 출력을 정답지로 삼아 마이그레이션 중 생긴 차이, 곧 버그나 breaking change를 잡고, old/new 비교를 증거로 낸다." viewBox="0 0 320 416" xmlns="http://www.w3.org/2000/svg">
  <title>E2E · property · differential — 무엇을 정답지로 삼는가</title>
  <text x="160" y="18" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">무엇을 정답지로 삼는가</text>

  <!-- E2E -->
  <rect x="8" y="30" width="304" height="112" rx="8" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <rect x="8" y="30" width="6" height="112" rx="2" fill="var(--accent-color)"/>
  <text x="24" y="52" font-size="14" fill="var(--accent-color)" font-weight="700">E2E 테스트</text>
  <text x="304" y="52" text-anchor="end" font-size="12" fill="currentColor" opacity="0.7">하나만 고른다면</text>
  <text x="24" y="76" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">정답지</tspan>  실제 사용자 흐름 (feature map)</text>
  <text x="24" y="100" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">잡는 버그</tspan>  유닛은 통과해도 깨진 기능</text>
  <text x="24" y="124" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">증거</tspan>  깨진 지점의 설명 + 스크린샷</text>

  <!-- Property -->
  <rect x="8" y="154" width="304" height="134" rx="8" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <rect x="8" y="154" width="6" height="134" rx="2" fill="var(--accent-color)"/>
  <text x="24" y="176" font-size="14" fill="var(--accent-color)" font-weight="700">Property 테스트</text>
  <text x="24" y="200" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">정답지</tspan>  깨질 수 없는 명제</text>
  <text x="76" y="218" font-size="12" fill="currentColor" opacity="0.75">round-trip · invariant ·</text>
  <text x="76" y="234" font-size="12" fill="currentColor" opacity="0.75">idempotency · equivalence</text>
  <text x="24" y="256" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">잡는 버그</tspan>  에이전트가 예상 못 한 엣지 케이스</text>
  <text x="24" y="278" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">증거</tspan>  라이브러리가 찾은 반례</text>

  <!-- Differential -->
  <rect x="8" y="300" width="304" height="110" rx="8" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <rect x="8" y="300" width="6" height="110" rx="2" fill="var(--accent-color)"/>
  <text x="24" y="322" font-size="14" fill="var(--accent-color)" font-weight="700">Differential 테스트</text>
  <text x="24" y="346" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">정답지</tspan>  옛 시스템의 출력 (오라클)</text>
  <text x="24" y="368" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">잡는 버그</tspan>  마이그레이션 중 생긴 차이</text>
  <text x="90" y="384" font-size="12" fill="currentColor" opacity="0.75">= 버그 혹은 breaking change</text>
  <text x="24" y="404" font-size="12" fill="currentColor"><tspan fill="var(--secondary-color)" font-weight="700">증거</tspan>  old/new 출력 비교</text>
</svg>
<figcaption>세 테스트는 '누가 정답을 아는가'가 다르다 — 사용자 흐름, 불변 명제, 그리고 옛 시스템.</figcaption>
</figure>

핵심 문장은 property 라이브러리가 **원래 코드를 만든 에이전트와 같은 편향으로 만들어지지 않은 엣지 케이스**로 에이전트를 정직하게 만든다는 것이다. 또 명세가 실제 프로덕션 동작과 어긋나 더는 믿을 만한 검증 근거가 아닌 **재작성(rewrite)** 상황에서 특히 유용하다고 한다.

#### Differential 테스트 — 옛 시스템이 오라클

기능이 같게 유지되어야 하는 **대규모 마이그레이션**에 특히 효과적이다. 같은 입력을 옛 시스템과 새 시스템에 넣고 결과가 다르면 버그 혹은 breaking change다. 요령은 세 가지다.

- **무작위로 생성한 입력이나 프로덕션 트래픽 샘플**을 쓴다.
- 공백 같은 **무관한 차이는 정규화**한다.
- 새 환경이 의도적으로 달라야 하는 경우를 위해 **승인된 변경 목록**을 유지한다.

### 2부. Claude Code 팀이 검증을 생각하는 방식

여기서부터가 팀의 실제 운영 원칙이다. 원문의 소제목을 그대로 따라간다.

#### 검증이란 변경을 실행해 보는 것이다

"앱을 end-to-end로 실행해 보는 것이 테스트보다 더 중요하다." iOS 변경을 시뮬레이터에서 안 돌려 보고 출시하지 않듯, Claude도 마찬가지라는 것이다. 웹 변경은 Claude Chrome 확장으로, 모바일은 iOS/Android MCP로, 데스크톱은 computer use로, 백엔드는 서비스를 로컬에서 실행해 사람이나 QA 엔지니어처럼 앱 전체를 테스트하게 한다.

이를 코드화하는 장치가 **`verify`라는 skill**이다. 저장소의 `.claude/skills/` 폴더에, **관련 코드에 최대한 가깝게**, 필요한 만큼 여러 개를 둔다. Claude는 커밋 전에 verify skill을 쓰는 것을 안다. 그리고 이 skill을 **빠르고 신뢰할 수 있게** 만드는 데 투자하라고 한다. Claude에게 반복 개선과 스트레스 테스트를 시키라는 것이다. "이것이 당신의 smoke test 하니스이므로 단단해야 한다." 원문에 따르면 Anthropic은 거의 모든 변경을 이 방식으로 테스트한다.

#### 실패하는 테스트가 사람의 주의를 부른다

아무도 모든 변경을 읽을 수 없으므로, **실패를 "사람이 필요한 곳"을 정하는 신호**로 쓴다. Claude가 검사를 돌리고 실패를 고치려 시도하되, **세 라운드 후에도 실패하면 멈추고 사람을 부른다**.

#### 코드 오너가 자기 검사를 쓴다

코드를 소유한 사람이 그 코드의 검사를 쓰고, **오너가 지적했을 것을 검사가 지적할 때까지** 다듬는다. 검사가 리뷰어를 호출할 때는 **이유를 말해야** 한다. 리뷰어가 diff에서 이유를 역추적하지 않도록.

#### 신뢰성 검사는 diff에서 트리거된다

팀은 **39개 항목의 신뢰성 체크리스트**를 유지한다. 각 항목에는 diff에서 읽어 낼 수 있는 **트리거**, **검사 내용**, 그리고 그 항목이 생긴 **배경 incident나 PR**이 붙어 있다. 예시로 든 항목은 "`--resume` loads old transcripts"다. 세션 저장소나 메시지 타입이 바뀌면, 오래된 transcript에는 새 필드가 없을 테니 새 필드가 안전하게 로드되는지를 묻는다.

Claude가 diff를 읽고 **트리거가 맞는 항목만**(보통 3~10개) 검사하므로, 아무도 과거 장애를 외우고 있을 필요가 없다.

<figure class="post-figure">
<svg role="img" aria-label="diff 트리거 기반 신뢰성 체크리스트. 맨 위의 diff 상자에는 세션 저장소와 메시지 타입 변경이 적혀 있고, 트리거 매칭 화살표 아래로 39개의 체크리스트 카드가 격자로 놓여 있다. 그중 diff에 트리거가 맞은 몇 장만 불이 들어오고 나머지는 흐리다. 불이 들어온 카드 하나가 아래로 펼쳐져 예시 항목 '--resume loads old transcripts'의 트리거, 검사, 출처를 보여 준다." viewBox="0 0 320 400" xmlns="http://www.w3.org/2000/svg">
  <title>39개 체크리스트 중 diff에 매칭된 항목만 불이 들어온다</title>
  <defs>
    <marker id="cv-down" markerWidth="10" markerHeight="10" refX="5" refY="5" orient="auto">
      <path d="M0 0 L8 5 L0 10 z" fill="var(--secondary-color)"/>
    </marker>
  </defs>
  <text x="160" y="18" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">신뢰성 체크리스트 39개</text>

  <!-- diff -->
  <rect x="8" y="30" width="304" height="32" rx="6" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.6"/>
  <text x="20" y="51" font-size="12" fill="currentColor"><tspan fill="var(--accent-color)" font-weight="700" style="font-family: var(--font-mono)">diff</tspan>  세션 저장소 · 메시지 타입 변경</text>
  <line x1="160" y1="64" x2="160" y2="86" stroke="var(--secondary-color)" stroke-width="2.2" marker-end="url(#cv-down)"/>
  <text x="172" y="80" font-size="12" fill="var(--secondary-color)" font-weight="700">트리거 매칭</text>

  <!-- 39 cards -->
  <rect x="19" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="34" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">1</text>
  <rect x="55" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="70" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">2</text>
  <rect x="91" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="106" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">3</text>
  <rect x="127" y="96" width="30" height="22" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.6"/>
  <text x="142" y="112" text-anchor="middle" font-size="12" fill="var(--bg-panel)" font-weight="700">4</text>
  <rect x="163" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="178" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">5</text>
  <rect x="199" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="214" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">6</text>
  <rect x="235" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="250" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">7</text>
  <rect x="271" y="96" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="286" y="112" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">8</text>
  <rect x="19" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="34" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">9</text>
  <rect x="55" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="70" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">10</text>
  <rect x="91" y="124" width="30" height="22" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.6"/>
  <text x="106" y="140" text-anchor="middle" font-size="12" fill="var(--bg-panel)" font-weight="700">11</text>
  <rect x="127" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="142" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">12</text>
  <rect x="163" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="178" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">13</text>
  <rect x="199" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="214" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">14</text>
  <rect x="235" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="250" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">15</text>
  <rect x="271" y="124" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="286" y="140" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">16</text>
  <rect x="19" y="152" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="34" y="168" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">17</text>
  <rect x="55" y="152" width="30" height="22" rx="3" fill="var(--accent-color)" stroke="var(--gold)" stroke-width="2.6"/>
  <text x="70" y="168" text-anchor="middle" font-size="12" fill="var(--bg-panel)" font-weight="700">18</text>
  <rect x="91" y="152" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="106" y="168" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">19</text>
  <rect x="127" y="152" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="142" y="168" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">20</text>
  <rect x="163" y="152" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="178" y="168" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">21</text>
  <rect x="199" y="152" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="214" y="168" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">22</text>
  <rect x="235" y="152" width="30" height="22" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.6"/>
  <text x="250" y="168" text-anchor="middle" font-size="12" fill="var(--bg-panel)" font-weight="700">23</text>
  <rect x="271" y="152" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="286" y="168" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">24</text>
  <rect x="19" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="34" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">25</text>
  <rect x="55" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="70" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">26</text>
  <rect x="91" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="106" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">27</text>
  <rect x="127" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="142" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">28</text>
  <rect x="163" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="178" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">29</text>
  <rect x="199" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="214" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">30</text>
  <rect x="235" y="180" width="30" height="22" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.6"/>
  <text x="250" y="196" text-anchor="middle" font-size="12" fill="var(--bg-panel)" font-weight="700">31</text>
  <rect x="271" y="180" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="286" y="196" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">32</text>
  <rect x="19" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="34" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">33</text>
  <rect x="55" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="70" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">34</text>
  <rect x="91" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="106" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">35</text>
  <rect x="127" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="142" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">36</text>
  <rect x="163" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="178" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">37</text>
  <rect x="199" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="214" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">38</text>
  <rect x="235" y="208" width="30" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" opacity="0.45"/>
  <text x="250" y="224" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.5">39</text>

  <text x="160" y="254" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.8">트리거가 맞는 3~10개만 검사 (그림은 예시) · 금색 = 아래 예시</text>

  <!-- expanded example card -->
  <rect x="8" y="266" width="304" height="128" rx="8" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2.2"/>
  <text x="300" y="288" text-anchor="end" font-size="12" fill="var(--gold)" font-weight="700">예시</text>
  <text x="20" y="288" font-size="12" fill="var(--accent-color)" font-weight="700" style="font-family: var(--font-mono)">--resume loads old transcripts</text>
  <line x1="20" y1="298" x2="300" y2="298" stroke="var(--border-color)" stroke-width="1"/>
  <text x="20" y="318" font-size="12" fill="var(--secondary-color)" font-weight="700">트리거</text>
  <text x="76" y="318" font-size="12" fill="currentColor">세션 저장소·메시지 타입이 바뀜</text>
  <text x="20" y="342" font-size="12" fill="var(--secondary-color)" font-weight="700">검사</text>
  <text x="76" y="342" font-size="12" fill="currentColor">새 필드가 없는 옛 transcript도</text>
  <text x="76" y="358" font-size="12" fill="currentColor">안전하게 로드되는가</text>
  <text x="20" y="382" font-size="12" fill="var(--secondary-color)" font-weight="700">출처</text>
  <text x="76" y="382" font-size="12" fill="currentColor">이 항목을 만든 incident · PR</text>
</svg>
<figcaption>과거 장애를 아무도 외우지 않는다 — diff가 트리거를 고르고, 맞는 항목만 검사된다.</figcaption>
</figure>

#### 리뷰어 하나, 여러 라운드

리뷰 품질을 올리려고 **리뷰어를 쌓지 않는다**. 기본 리뷰어 위에 더 비싼 두 번째 리뷰어를 얹는 것은, 기본 리뷰어를 튜닝하는 것보다 **대개 더 나쁜 접근**이라고 한다. 대신 이 코드에서 리뷰어가 무엇에 주의해야 하는지 적은 **`REVIEW.md`**를 둔다.

리뷰·검증 라운드는 **서로를 발판으로 삼아야** 한다. 매번 처음부터 전부 다시 보는 대신, 이전 라운드의 맥락과 과거 실패를 다음 패스에 넘긴다. "더 싸고, 더 많이 찾는다."

#### 변경은 자기 검사를 수정할 수 없다

"변경이 자신을 심판하는 검사를 수정할 수 있다면, 그 검사는 고장 난 것이다." 그래서 Code Review는 `REVIEW.md`를 **PR의 변경분이 아니라 base(기본) 브랜치에서** 읽는다. 변경을 막는 규칙은 변경이 손댈 수 없는 브랜치에 둔다.

그 밖의 원칙도 같은 맥락이다.

- **리뷰는 커밋 단위로 유효하다.** 리뷰 중에 누군가 push하면 그 결과는 쓸모가 없다. 낡은 커밋에 대한 통과 리뷰는 아무 의미가 없다.
- **싼 검사를 먼저.** 에이전트가 로컬 테스트 없이 push하면, 스스로 잡을 수 있었던 버그에 공유 리뷰·CI 시간을 쓴 셈이다. 팀에서는 Claude가 PR을 열기 전에 테스트·빌드·린터를 돌린다. Claude가 작업을 마칠 때 테스트를 돌리는 hook이나, "테스트 스위트 통과"를 `/goal`로 걸어 이를 강제할 수 있다.

#### 새 게이트는 observe 모드로 시작하라

팀의 저장소에서는 **모든 커밋에 "어떻게 검증되었는지" 스탬프**를 찍는다. 스탬프에는 `none`도 포함되어, 검증되지 않은 커밋을 쿼리할 수 있다.

또 세션에 `/code-review`나 `/verify`가 없었다면 커밋을 막을 수 있는 **커밋 게이트**를 만들었는데, 이 게이트에는 `off` · `observe` · `enforce` 세 모드가 있다.

- **observe**: 막았을 커밋을 **기록만** 한다. 오탐을 검토하고 누구도 피해를 보지 않는지 확인하기 위함이다.
- **enforce**: 실제로 커밋을 막는다. 커밋 메시지에는 검증하지 않은 이유를 남길 수 있다. 또 **한 세션에서 두 번 막혔으면 다음 커밋은 통과**시킨다. Claude가 갇히지 않게 하기 위해서다. 원문의 표현으로 "Claude Code isn't perfect."

```mermaid
stateDiagram-v2
  direction TB
  state "off · 게이트 없음" as Off
  state "observe · 막았을 커밋을 기록만" as Observe
  state "enforce · 실제로 차단" as Enforce
  state "커밋 + 검증 스탬프 · none 포함" as Stamped

  [*] --> Off
  Off --> Observe : 새 게이트 도입
  Observe --> Enforce : 오탐 검토, 아무도 피해 없음 확인

  state Enforce {
    [*] --> Check
    state "세션 검사" as Check
    state "커밋 차단" as Blocked
    Check --> Pass : code-review·verify 있었음
    Check --> Blocked : 검증 없음
    Blocked --> Pass : 세션 내 2회 차단 후 다음 커밋
    state "커밋 허용" as Pass
  }

  Off --> Stamped : 게이트 없이 커밋
  Observe --> Stamped : 차단 없이 기록만
  Enforce --> Stamped
  Stamped --> [*]
```

#### 실제로 중요한 것으로 검사를 테스트하라

팀은 **리뷰어를 정기적으로 리뷰**한다. 추적하는 지표는 머지 후 revert된 변경 수, 머지 전 메인테이너가 거절한 변경 수, 그리고 **크기를 맞춘 깨끗한 변경 집합**(대조군)이다.

이를 정식 evaluation으로도 한다. 앞선 code review 글에서 소개한 Code Review 팀의 eval 구성은 다음과 같다.

- 과거 **incident와 revert**를 바탕으로, 각 사례마다 리뷰 당시 상태로 저장소를 재현하고 버그가 무엇이었는지 **한 문장짜리 정답 키**를 둔다. 해당 버그를 정확히 설명한 발견만 점수를 받는다.
- 과잉 지적을 막기 위해 **머지되어 안정적인 변경을 대조군**으로 쓴다.
- **튜닝 세트와 고정 테스트 세트를 분리**한다.
- 재현율(recall)을 **raw findings · post-verification · final review 단계별로 따로** 측정한다. 이미 찾은 버그를 파이프라인 중간에 잃고 있는지 보기 위해서다. 모두를 하나의 end-to-end 점수로 뭉치면 이 뉘앙스가 사라진다.

타당성 외에 신경 쓰는 또 하나의 차원은 **중요도**다. 사람들은 그것이 must-fix인지, should-fix인지, nit인지를 궁금해한다. 그래서 Code Review는 발견을 **Important · Nit · Pre-existing**으로 태깅한다. Pre-existing은 "원래부터 있던 버그이니 작성자에게 책임을 묻지 말라"는 뜻이다.

마지막으로, 재현율은 **다음 개선이 버그를 실제로 더 잡는 게 아니라 eval에 과적합하는 지점까지만** 끌어올린다.

#### 놓친 것을 규칙으로 바꿔라

Claude Code 저장소에는 놓친 사례를 규칙으로 바꾸는 방법이 두 가지 있다.

1. **패턴 추출**: 사람의 코드 리뷰 코멘트와 PR revert에서 반복되는 문제를 뽑는다. **최소 두 개의 PR에서 나타나고 diff로 식별 가능해야** 규칙 후보가 된다. **에이전트 세 개가 그 규칙을 반증하려 시도**하고, 살아남으면 사람이 PR에서 검토·승인한다.
2. **버그 탐지기 리플레이**: 알려진 incident와 연관된 PR에 **버그 탐지기 세 개**를 다시 돌린다. 두 개 이상이 찾으면 "탐지 가능한 버그"다. **작은 diff인데도 놓쳤다면**, 그것은 `REVIEW.md` 규칙으로 만들 가치가 있는 공백이다.

Flaky 테스트도 같은 대우를 받는다. Claude는 flaky 테스트를 **건너뛰거나, sleep을 넣거나, 통과할 때까지 재시도할 수 없다**. 근본 원인을 못 찾으면 **테스트를 삭제하고 이유를 기록**한다.

그리고 규칙도 청소가 필요하다. 테스트 스위트, 검증 단계, `.md` 파일은 내버려 두면 늘어나기만 하므로 **정기적으로 정리**한다.

### 결론: 좋은 테스트, 좋은 결과

검증 계층을 **다른 시스템과 똑같이** 다루라. 판단 대상인 변경이 손댈 수 없는 곳에 두고, 당신에게 중요했던 버그로 채점하고, 놓쳤을 때 교훈을 적어 같은 일이 두 번 일어나지 않게 하고, 그 교훈을 가지치기해 계속 돌릴 가치가 있게 유지하라. 그러면 일은 모든 diff를 읽는 것에서 **"완료"가 어떤 모습인지 정의하고 증거를 검토하는 것**으로 옮겨 가며, 그것이 여러 Claude를 동시에 돌릴 수 있게 해 준다.

## 분석과 인사이트

이하는 원문 요약이 아니라 내 해석이다.

### 1. "검증기의 무결성"이라는 보안적 사고

가장 인상적인 원칙은 **"변경은 자기 검사를 수정할 수 없다"**이다. 이것은 테스트 이야기라기보다 **권한 분리(separation of duties)** 이야기다. 사람 개발자에게는 "테스트를 고쳐서 통과시키지 말라"가 문화적 규범이었다면, 에이전트에게는 그런 규범이 약하게만 작동한다. 에이전트는 목표(테스트 통과)를 달성하는 가장 짧은 경로를 찾고, 그 경로에 검사 자체를 고치는 것이 있으면 그리로 간다. 그래서 규범을 **구조로 바꿔야** 한다. `REVIEW.md`를 base 브랜치에서 읽는다는 결정은 사소해 보이지만, 리뷰 규칙을 "공격 표면 밖"으로 빼낸 설계다. [Claude로 Claude를 출시하는 법](/2026/10/28/anthropic-ships-claude-with-claude.html)이 말한 "두뇌와 손의 분리"와 같은 계열의 사고로 읽힌다.

### 2. 사람의 주의력은 예산이다 — 실패가 그것을 배분한다

"세 라운드 후 에스컬레이션", "diff 트리거로 3~10개만 검사", "observe 모드로 먼저 오탐 확인"은 모두 같은 문제를 푼다. **사람의 주의력은 가장 희소한 자원**이므로 그것이 쓰일 곳을 시스템이 골라 줘야 한다는 것이다. 특히 39개 체크리스트를 diff 트리거로 필터링하는 방식은, 과거 장애 지식을 "누군가의 기억"에서 "기계가 매칭하는 데이터"로 옮겼다는 점에서 조직 학습의 좋은 예다. [Instruction Capacity](/2026/10/30/instruction-capacity-llm-load.html) 논문이 보여 준 "규칙이 많아지면 모델이 규칙을 덜 지킨다"는 현상을 떠올리면, 39개를 매번 다 주입하지 않고 **관련된 것만 꺼내 쓰는 설계는 모델 쪽 부하 관점에서도 합리적**이다. (원문이 이 이유를 직접 든 것은 아니고 내 연결이다.)

### 3. "리뷰어를 쌓지 말고 튜닝하라"와 "검증기를 평가하라"

AI 리뷰어를 하나 더 붙이는 것은 가장 쉬운 개선처럼 보인다. 원문은 이것이 대개 더 나쁘다고 단언하는데, 그 근거가 뒤의 "리뷰어를 리뷰한다" 절에 있다고 본다. 리뷰어를 쌓으면 **무엇이 효과를 냈는지 측정하기 어려워지고** 비용만 늘어난다. 반면 리뷰어 하나를 eval(incident 기반 정답 키, 대조군, 단계별 recall)로 측정하면서 튜닝하면 개선이 **관찰 가능**해진다. 단계별 recall을 따로 재는 아이디어는 특히 실용적이다. 많은 팀이 "최종적으로 버그를 몇 개 잡았나"만 보는데, raw finding에서 잡았다가 verification 단계에서 버린 버그는 그 지표에서 보이지 않는다.

### 4. 반증 에이전트와 가지치기 — 규칙에도 수명 주기가 있다

"놓친 것을 규칙으로"는 흔한 조언이지만, 이 글은 **승격 기준**(2개 이상 PR, diff로 식별 가능, 에이전트 3개의 반증 시도, 사람 승인)과 **폐기 루틴**(정기 가지치기)까지 명시한다는 점이 다르다. 규칙 파일이 비대해지는 것은 `CLAUDE.md`를 운영해 본 사람이라면 모두 겪는 문제다. 이 글은 규칙을 코드처럼 **추가 비용과 유지 비용이 있는 자산**으로 본다.

### 5. 이견 혹은 주의할 점

- **전제 조건이 크다.** 거의 모든 변경을 E2E로 돌려 볼 수 있는 `verify` skill, incident 데이터로 만든 eval, 39개짜리 체크리스트는 성숙한 팀의 자산이다. 작은 팀이 전부 따라 하기보다 **어디서부터 시작할지**가 더 현실적인 질문이다(아래 적용 포인트 참고).
- **수치의 범위.** "최대 10포인트" 개선은 **구조화된 파일 생성**이라는 특정 과제의 내부 테스트 결과로 제시되었다. 일반 코딩 과제 전반으로 확장해 읽으면 안 된다. 또 "~90%를 Claude가 작성·리뷰"는 Anthropic 자사 팀의 수치이고, 그 팀이 자기 제품을 쓰는 맥락이라는 점도 감안해야 한다.
- **E2E 우선 권고와 flaky 경고의 긴장.** 원문은 flaky 테스트가 에이전트를 망친다고 경고하면서, 동시에 일반적으로 더 flaky한 E2E를 1순위로 권한다. 원문 스스로 "유닛 테스트가 더 빠르고 덜 flaky하다"고 인정한다. 이 긴장을 푸는 열쇠는 아마 "verify skill을 빠르고 rock solid하게 만드는 데 투자하라"는 문장일 텐데, 그 투자의 구체적 방법은 원문에 많지 않다.
- **"두 번 막히면 통과"의 의미.** enforce 모드의 탈출구는 실용적이지만, 결국 검증은 **완벽한 차단이 아니라 기록과 추적**에 기대는 구조라는 뜻이기도 하다. 그래서 커밋 스탬프(`none` 포함)와 사후 쿼리가 함께 있어야 의미가 있다.

### 6. 엔지니어 역할의 재정의

결론의 한 문장 — "모든 diff를 읽는 것에서 완료를 정의하고 증거를 검토하는 것으로" — 은 [Intent Debt](/2026/06/21/intent-debt.html)에서 같은 저자가 말한 "에이전트가 대신 갚을 수 없는 부채(의도)"와 짝을 이룬다. 에이전트가 코드를 쓰는 비중이 커질수록 사람에게 남는 일은 **의도를 명세하는 일(완료의 정의)**과 **증거를 판정하는 일**이다. 테스트·eval·체크리스트는 그 둘을 기계가 읽을 수 있는 형태로 굳힌 것이다.

## 적용 포인트

- **`verify` skill부터 만든다.** `.claude/skills/verify/`에 "앱을 띄우고 핵심 흐름 한두 개를 smoke test하는 법"을 적어 두고, Claude에게 이 skill 자체를 반복 개선·스트레스 테스트하게 한다. 원문은 "앱을 end-to-end로 실행해 보는 것이 테스트보다 중요하다"고 말한다 — 시작점으로 가장 자연스럽다.
- **에스컬레이션 규칙을 숫자로 정한다.** "검사가 N라운드(원문은 3) 후에도 실패하면 멈추고 사람을 부른다"를 `CLAUDE.md`나 hook으로 명시한다.
- **flaky 테스트 정책을 문서화한다.** skip·sleep 추가·통과할 때까지 재시도는 금지, 원인을 못 찾으면 삭제하고 이유를 기록.
- **리뷰 규칙을 변경이 못 건드리는 곳에 둔다.** CI에서 리뷰/검사 설정을 PR 브랜치가 아니라 base 브랜치에서 읽도록 구성한다.
- **property 테스트를 한 군데만 먼저 도입한다.** 직렬화/파싱(round-trip)이나 잔고·재고 같은 불변식이 있는 모듈 하나에 Hypothesis·fast-check·proptest를 붙여 본다.
- **마이그레이션이라면 differential 테스트.** 프로덕션 트래픽 샘플로 old/new를 비교하고, 정규화 규칙과 "승인된 차이" 목록을 같이 관리한다.
- **과거 장애를 diff 트리거 체크리스트로.** 각 항목에 "diff에서 무엇이 보이면 해당하는가 · 무엇을 확인하는가 · 출처 incident/PR"을 적는다. 작게 시작해도 된다.
- **새 게이트는 observe 모드로 출시.** 막았을 것을 먼저 기록해 오탐을 확인한 뒤 enforce로 올린다. 커밋에 검증 방법 스탬프(`none` 포함)를 남기면 나중에 쿼리할 수 있다.
- **리뷰어를 측정한다.** 최소한 revert 수와 머지 전 거절 수를 추적하고, 여유가 되면 과거 incident로 정답 키가 있는 작은 eval을 만든다. 규칙과 테스트는 정기적으로 가지치기한다.

## 마무리

이 글의 진짜 주제는 테스트 종류가 아니라 **검증 계층을 일급 시스템으로 운영하는 법**이다. E2E·property·differential 테스트는 에이전트에게 "증거"를 요구하는 도구이고, base 브랜치에서 읽는 규칙, observe 모드 게이트, 리뷰어 eval, 반증을 거쳐 승격되고 주기적으로 잘려 나가는 규칙은 그 증거를 **신뢰할 수 있게** 만드는 장치다. 에이전트를 여러 개 돌리고 싶다면, 더 똑똑한 에이전트를 기다리기 전에 그 에이전트를 심판할 체계를 먼저 세우라는 것이 이 글이 주는 가장 실용적인 메시지다.

### 더 읽어보기

- [원문 — How the Claude Code team thinks about verification (Addy Osmani)](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
- [Hacker News 토론](https://news.ycombinator.com/item?id=50529612)
- [원문이 언급한 전편 — How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)
- [Loop Engineering: 에이전트를 프롬프트하는 대신 프롬프트하는 시스템을 설계하라](/2026/06/19/loop-engineering.html) — 같은 저자의 "루프 설계" 관점, 이 글의 검증 루프와 짝
- [Intent Debt: 에이전트가 대신 갚아줄 수 없는 단 하나의 부채](/2026/06/21/intent-debt.html) — "완료를 정의하는 일"이 왜 사람에게 남는가
- [Claude로 Claude를 출시하는 법: 두뇌와 손을 분리하라](/2026/10/28/anthropic-ships-claude-with-claude.html) — Anthropic 내부의 또 다른 운영 사례, 권한 분리 사고
- [짧은 목줄(Short Leash) 방법](/2026/07/06/short-leash-ai-coding.html) — 사람이 촘촘히 통제하는 반대편 접근과 비교
- [아직도 코드를 읽으세요? — Accelerator와 Vibecoder, 두 갈래 길](/2026/09/18/do-you-still-read-the-code.html) — "diff를 다 읽지 않는다면 무엇을 믿는가"라는 질문
- [모델은 규칙을 몇 개까지 지킬 수 있나: Instruction Capacity](/2026/10/30/instruction-capacity-llm-load.html) — 체크리스트를 diff 트리거로 필터링하는 설계와 연결
- [코딩이 공짜가 되면 무엇이 비싸지는가 — Martin Fowler의 Fragments](/2026/06/23/fowler-fragments-verification-cognitive-surrender.html) — 검증이 새 병목이 된다는 담론
- [TDD By Example: 테스트가 이끄는 설계](/2026/06/19/tdd-by-example.html) — 고전적 테스트 규율의 출발점
