---
layout: post
title: "도대체 무슨 일이 벌어지고 있는지 이해하는 것의 중요성: 신비주의에 저항하는 엔지니어들에게 (Joshua Barretto)"
date: 2026-12-01
categories: [Articles, AI-Essays]
tags: [articles, engineering-mindset, debugging, llm, junior-engineers, complexity, understanding, mysticism]
published: true
excerpt: "Joshua Barretto의 에세이 'The importance of understanding what the fuck is going on'을 분석한다. Justin Michael과 Ian Duncan의 논쟁에서 출발해, 단순 프로그래머와 진짜 소프트웨어 엔지니어를 가르는 기준은 예상치 못한 현상 앞에서 신비주의('Fides ex machina', 'Claude에게 넘겨라')로 미끄러지지 않고 해답 주변의 여백을 파고드는 데 있음을 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="예상치 못한 기이한 버그 앞에서 왼쪽 길은 블랙박스 제단('Fides ex machina', 'Claude에게 넘겨라') 앞에서 기도하며 신비주의에 빠지는 길이고, 오른쪽 길은 등불을 들고 추상화 계층(JS Promise부터 캐시 라인, 동적 링커 ELF 정렬까지)을 파고들어 전투 흉터와 진짜 이해를 얻는 엔지니어의 길임을 대비한 도해" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>예상치 못한 현상 앞에서의 두 갈래 길: 신비주의(Fides ex machina) 대 엔지니어의 탐구</title>
    <rect x="200" y="14" width="240" height="50" rx="6" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="3"/>
    <text x="320" y="36" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor" stroke="none">예상치 못한 현상 (The Unexpected)</text>
    <text x="320" y="54" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">사소한 변경에 사라진 버그 · 호출자 없는 함수 호출</text>
    <path d="M250 64 L145 104 M390 64 L495 104" stroke="currentColor" stroke-width="2.5"/>
    <rect x="18" y="106" width="276" height="156" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="156" y="132" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)" stroke="none">신비주의와 기도 (Fides ex machina)</text>
    <text x="36" y="160" fill="currentColor" font-size="12" stroke="none">• 단순 프로그래머: "하늘의 계시다, 그냥 넘어가자"</text>
    <text x="36" y="184" fill="currentColor" font-size="12" stroke="none">• 세이렌의 유혹: "그냥 Claude에게 넘겨(Give it to Claude)"</text>
    <text x="36" y="208" fill="currentColor" font-size="12" stroke="none">• 질문조차 이해할 필요 없는 쉬운 답의 시대</text>
    <text x="156" y="242" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">결과: 알 수 없는 시스템 앞의 숭배자(Worshippers)</text>
    <rect x="346" y="106" width="276" height="156" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="3"/>
    <text x="484" y="132" text-anchor="middle" font-size="14" font-weight="700" fill="var(--secondary-color)" stroke="none">진짜 소프트웨어 엔지니어의 길</text>
    <text x="364" y="160" fill="currentColor" font-size="12" stroke="none">• "더 깊은 원인을 가리키는 단서(clue)다"</text>
    <text x="364" y="184" fill="currentColor" font-size="12" stroke="none">• 해답 주변의 여백(negative space)을 파헤쳐 학습</text>
    <text x="364" y="208" fill="currentColor" font-size="12" stroke="none">• 상사의 단기 이익과 내 커리어의 분리 인식</text>
    <text x="484" y="242" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">결과: 전투 흉터(Battle scars) = 5분 만에 링커 버그 지목</text>
  </svg>
  <figcaption>단순 프로그래머와 진짜 엔지니어를 가르는 경계선은 예상치 못한 현상을 만났을 때 기도로 넘기느냐, 단서로 삼아 파고드느냐에 있다.</figcaption>
</figure>

## 원문 정보

> - **제목**: The importance of understanding what the fuck is going on: A plea to engineers
> - **출처**: Joshua Barretto (`blog.jsbarretto.com`, 오픈소스 개발자 `zesterer`)
> - **발행**: 2026-11-28 · 본문 전체, 각주 1~2, 그리고 본문 하단에 연동된 페디버스(Mastodon) 댓글 17개 전문 확인
> - **원문 링크**: <https://blog.jsbarretto.com/post/understanding>

앞서 다룬 [Justin Michael의 에세이](/2026/12/01/we-need-smart-people-who-give-a-shit.html)와 [Ian K. Duncan의 반론](/2026/12/01/smart-people-who-give-a-shit-use-tools.html)에서 촉발되어, AI 시대에 엔지니어가 시스템을 직접 이해하는 일의 본질과 주니어 성장, 그리고 알 수 없는 기술이 민주주의에 미치는 영향을 성찰하는 글이어서 AI-Essays에 담는다. 원문 본문과 17개 댓글 스레드를 모두 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

단순 프로그래머와 진짜 소프트웨어 엔지니어를 가르는 기준은 **예상치 못한 현상(the unexpected)에 대한 반응**과 **신비주의(mysticism)로 미끄러지지 않는 저항력**이다. *"Claude에게 넘겨라"*라는 세이렌의 유혹과 점점 더 쉬워지는 정답의 시대에 상사의 이익(빠른 해결)과 주니어 엔지니어 자신의 커리어 이익(해답 주변의 여백을 파헤치며 얻는 전투 흉터)은 갈라졌으므로, 기계에 대한 숭배자(*Fides ex machina*)로 전락하지 않기 위해 스스로 배울 공간을 싸워서 지켜내야 한다는 호소다.

## 왜 이 글을 골랐나

이 글은 2026년 11월 중순부터 이어진 엔지니어링 3부작 논쟁의 마지막 퍼즐이다.
1. **11월 17일 Justin Michael**: [세상을 지탱하는 것은 진심으로 신경 쓰는 똑똑한 사람들이다](/2026/12/01/we-need-smart-people-who-give-a-shit.html) — 경영진이 이들을 AI로 대체하고 남은 이들을 LLM 베이비시터로 공동화하면서 시스템이 무너지고 있다.
2. **11월 19일 Ian K. Duncan**: [진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다](/2026/12/01/smart-people-who-give-a-shit-use-tools.html) — LLM은 사람을 녹이는 산(acid)이 아니라 증폭기다. 신경 쓰는 엔지니어는 LLM으로 TLA+와 시뮬레이터를 만든다.
3. **11월 28일 Joshua Barretto (이 글)**: 두 글을 모두 읽고 나서 **"Michael은 경험과 관찰에서 말하고 있고, Duncan은 있을 법하고 그랬으면 좋겠지만 궁극적으로 현실이 아닌(ultimately is not real) 세상을 그리고 있다"**고 진단한다.

그러면서 논쟁의 초점을 '도구 찬반'에서 **'예상치 못한 버그 앞에서 엔지니어는 어떻게 만들어지는가'**로 옮긴다. 특히 글 말미에 등장하는 시니어 동료의 5분짜리 동적 링커(dynamic linker) ARM/Thumb 정렬 버그 일화는 왜 '전투 흉터(battle scars)'가 프롬프트로 대체될 수 없는지를 단번에 설득한다. 위키의 [코드를 아직도 읽는가](/2026/09/18/do-you-still-read-the-code.html) 및 [검증과 인지적 항복(Cognitive Surrender)](/2026/06/23/fowler-fragments-verification-cognitive-surrender.html)과 깊이 공명한다.

### 한눈에 보기

```mermaid
flowchart TD
    S["Carl Sagan 경구 & 두 선행 에세이<br/>Justin Michael (관찰된 현실) vs Ian Duncan (희망하는 이상)"] --> L["저자의 현장: 대규모 레거시 프로젝트 테크 리드<br/>문서 부족 · 정전용량(capacitance)부터 캐시 라인 무효화,<br/>JS Promise 취소까지 전 계층을 가로지르는 복잡성"]
    L --> D["핵심 명제: 프로그래머 vs 진짜 소프트웨어 엔지니어<br/>기준 = '예상치 못한 현상(the unexpected)'에 대한 반응 &<br/>'신비주의(mysticism)로 미끄러지지 않는 저항력'"]
    D --> P["주니어에게 보내는 경고<br/>'Claude에게 넘겨라'는 세이렌의 유혹을 거부하라<br/>해답 자체보다 해답 주변의 여백(negative space)에서 배운다<br/>상사의 이익(즉각적 해결) ≠ 당신의 커리어(배울 공간 투쟁)"]
    D --> F["문명적 공포: Fides ex machina<br/>거주자가 이해할 수 없는 시스템 앞에서는 기도밖에 남지 않는다<br/>신을 만든 게 아니라 우리 자신을 숭배자로 만들고 있다"]
    P --> E["결정적 일화: 전투 흉터(Battle scars)의 위력<br/>GDB도 없는 아키텍처의 커널 로그 한 줄만 보고 5분 만에<br/>5년 전 직접 패치한 동적 링커 ELF ARM/Thumb 반워드 밀림 버그 지목"]
```

## 핵심 내용

### 1. 칼 세이건의 경고와 Michael vs Duncan 논쟁에 대한 진단

글은 칼 세이건(Carl Sagan)의 인용구로 문을 연다.

> *"우리는 거의 아무도 과학과 기술을 이해하지 못하도록 세상을 배치해 놓았습니다. 이것은 재앙의 처방전입니다. 당분간은 모면할지 모르지만, 머지않아 무지와 권력의 이 가연성 혼합물이 우리 얼굴 앞에서 폭발할 것입니다."* — Carl Sagan

저자는 며칠 전 [Justin Michael의 블로그 글](/2026/12/01/we-need-smart-people-who-give-a-shit.html)에 대한 [Ian Duncan의 반론](/2026/12/01/smart-people-who-give-a-shit-use-tools.html)을 읽다가 두 사람이 서로 다른 이야기를 하고 있음을 깨달았다고 말한다.
- **Justin Michael**: 실제 경험과 관찰(experience and observation)로부터 말하고 있다.
- **Ian Duncan**: 있을 법하고 우리가 살고 있기를 희망하지만, **궁극적으로는 현실이 아닌 세상(a world that could be; that he hopes is the one we live in; but ultimately is not real)**을 그리고 있다.

### 2. 신비주의(Mysticism)에 저항하는 힘과 예상치 못한 현상

저자는 최근 본업에서 꽤 큰 프로젝트의 테크 리드(technical lead) 책임을 맡아 대학을 갓 졸업한 신입부터 자신보다 몇 년 뒤처진 후배까지 주니어 엔지니어들의 성장을 돕고 있다. 팀의 주된 업무는 자신들이 합류하기 훨씬 전부터 존재해 온, 문서화는 거의 안 되어 있지만 명목상 작동은 하는 거대한 레거시 코드베이스와 씨름하는 일이다.

이 시스템의 복잡성은 전통적인 소프트웨어 스택의 단일 계층에 갇히기를 거부한다. 저자의 하루 대화는 **정전용량(capacitance)**, **캐시 라인 무효화(cache line invalidation)**, 그리고 **JavaScript Promise 취소(promise cancellation)**처럼 서로 동떨어진 주제들 사이를 오간다.

이 코드베이스를 다루며 저자는 자신이 늘 견지해 온 신념을 다시 확인한다.
- 소프트웨어 엔지니어가 가질 수 있는 가장 위대한 기술은 **신비주의로 미끄러지는 것에 저항하는 능력(the ability to resist sliding into mysticism)**이다.
- 표준도 거의 없고 규제도 미미하며 사회적 기억([Iron Ring](https://en.wikipedia.org/wiki/Iron_Ring) — 캐나다 공학자들의 사고 추모 반지 전통)도 없는 이 업계에서, **단순 프로그래머(mere programmers)와 진짜 소프트웨어 엔지니어(genuine software engineers)를 가르는 경계선은 '예상치 못한 현상(the unexpected)'에 대한 반응**이다.

> 무해해 보이는 변경을 했는데 오래된 버그가 갑자기 사라진 적이 몇 번이나 있는가? 사소해 보이는 튜닝 파라미터 하나를 건드렸는데 시스템이 무작위로 작업을 드롭하기 시작한 적은 얼마나 자주 있는가? **프로그래머에게 이것은 위에서 내려온 계시(a sign from above)다 — 힌트를 따라가고 다음으로 넘어간다. 엔지니어에게 그것은 조사가 필요한, 더 깊은 곳에서 벌어지고 있는 무언가를 가리키는 단서(a clue)다.**

### 3. 주니어 엔지니어들에게: "Claude에게 넘겨라"라는 세이렌의 노래를 거부하라

오늘날 그것은 오르막길 싸움이며 많은 이들이 포기한 것처럼 보인다. **"Claude에게 넘겨(Give it to Claude)."**

저자가 주니어 엔지니어들에게 딱 한 가지를 말해 줄 수 있다면 그 세이렌의 부름(siren call)에 저항하라는 것이다.
- **엔지니어는 전투 흉터들의 조각보(a patchwork of battle scars)**이며, 각각의 흉터는 예상치 못한 현상과 정면으로 부딪혔던 이야기를 담고 있다.
- 당장 해결책을 찾는 것은 즉각적인 기쁨을 주거나 상사를 기쁘게 할지 모르지만, 문제를 다른 곳(AI)으로 넘기는 것보다 **해답 주변에 자리 잡은 여백(the negative space that sits around the solution)을 파헤침으로써 훨씬 더 많은 것을 배우게 된다.**
- **상사와 당신의 이해관계는 갈라졌다**: 질문조차 이해할 필요가 없는 점점 더 쉬운 정답의 시대에, **당신 상사의 이익과 당신 자신의 커리어 이익이 갈라졌다(diverged)는 사실을 이해하는 것이 결정적으로 중요하다. 당신은 배울 공간을 위해 싸워야 한다(you must fight for the space to learn).**

### 4. *Fides ex machina*: 알 수 없는 시스템 앞의 숭배자들

저자의 가장 큰 두려움은 우리가 그 거주자들이 이해하기에 너무 복잡한 세상을 만들고 있다는 점이다. 이는 엔지니어만의 문제가 아니라 **민주주의의 문제**다.

> 시스템이 그 구성 부분들이 개별적으로 아무리 합리적이라 할지라도 그 지배를 받는 사람들에게 알 수 없는 것(unknowable)이 될 때, 그 시스템과 소통할 수 있는 유일한 수단은 **기도(prayer)**뿐이다. 우리는 신을 만들고 있지 않을지 모르지만, 확실히 **우리 자신을 숭배자(worshippers)로 바꾸고 있다.** 이것이 누구의 이익에 봉사하는지 자문하고 적절히 행동해야 한다.
>
> ***Fides ex machina.*** *(기계로부터의 신앙)*

<figure class="post-figure">
  <svg role="img" aria-label="중심의 '해답(Solution)'이라는 작은 점만 취하고 넘어가는 프롬프트 전달 방식과 달리, 직접 시스템을 역추적하는 엔지니어는 해답 주변의 넓은 여백(Negative Space: 왜 안 되는지, 경계 조건과 부작용은 무엇인지)을 탐색하며 전투 흉터를 쌓고, 그 결과 5년 뒤 GDB도 없는 환경에서 커널 로그 한 줄로 동적 링커 ELF ARM/Thumb 반워드 오프셋 버그를 5분 만에 꿰뚫어 보게 됨을 보여 주는 개념도" viewBox="0 0 640 240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>해답 주변의 여백(Negative Space)과 5년 뒤의 5분 진단</title>
    <rect x="20" y="18" width="290" height="204" rx="6" fill="var(--bg-panel)"/>
    <text x="165" y="42" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">해답(Solution) vs 주변 여백(Negative Space)</text>
    <circle cx="165" cy="128" r="68" fill="var(--secondary-color)" fill-opacity="0.18" stroke="var(--secondary-color)" stroke-dasharray="6 4"/>
    <text x="165" y="84" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">해답 주변의 여백 (Negative Space)</text>
    <text x="165" y="102" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">실패 경로 · 시스템 구조 · 전투 흉터</text>
    <circle cx="165" cy="144" r="18" fill="var(--accent-color)"/>
    <text x="165" y="149" text-anchor="middle" font-size="11" font-weight="700" fill="var(--bg-panel)" stroke="none">해답</text>
    <text x="165" y="210" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">AI에 문제를 넘기면 점 하나만 얻고 여백의 학습을 잃는다</text>
    <rect x="330" y="18" width="290" height="204" rx="6" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="475" y="42" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">시니어 동료의 5분 진단 (전투 흉터의 힘)</text>
    <text x="348" y="72" font-size="12" fill="currentColor" stroke="none">1. 단서: GDB 미지원 아키텍처의 커널 로그 단 한 줄</text>
    <text x="348" y="96" font-size="12" fill="currentColor" stroke="none">2. 원인: 동적 링커의 비정렬 ELF 세그먼트 처리 버그</text>
    <text x="348" y="120" font-size="12" fill="currentColor" stroke="none">3. 과정: .text 외 세그먼트의 ARM/Thumb 인터워킹 시</text>
    <text x="348" y="140" font-size="12" fill="currentColor" stroke="none">   코드가 반워드(half-word) 밀려 ARM을 Thumb로 해석</text>
    <text x="348" y="164" font-size="12" fill="currentColor" stroke="none">4. 증상: 인라인된 libc 조각이 가짜 syscall 명령처럼</text>
    <text x="348" y="184" font-size="12" fill="currentColor" stroke="none">   보여 존재하지 않는 syscall ID로 크래시 발생</text>
    <text x="475" y="210" text-anchor="middle" font-size="11" font-weight="700" fill="var(--secondary-color)" stroke="none">5년 전 하루를 꼬박 걸어 시스템을 역추적했던 경험의 결실</text>
  </svg>
  <figcaption>5년 전 하루를 들여 링커 내부까지 걸어 들어가 본 사람만이 5년 뒤 노이즈 속 로그 한 줄에서 5분 만에 정답 diff를 꺼내 온다.</figcaption>
</figure>

### 5. 시니어 동료의 5분짜리 기적: 동적 링커와 ARM/Thumb 반워드 오프셋

저자는 비슷한 시스템을 다 겪어 본 더 시니어인 동료와 함께 일하는 기쁨으로 글을 마무리한다. 가끔 도저히 불가능해 보이는 문제를 만날 때가 있다 — 호출자가 전혀 보이지 않는데 함수가 호출되거나, 머신이 옆 머신과 대화하는 대신 자기 혼자 독백을 하는 상황이다. 마지막 변경을 충동적으로 되돌리고(revert) 싶은 유혹이 감돌지만, 저자는 그 동료에게 조언을 구한다.

*"잠깐만 시간 줘 봐요(Give me a moment)."* **5분 뒤** 동료가 답을 들고 돌아온다(각주 2: NDA 위반을 피하기 위해 기술적 세부 사항은 일부 각색됨).

> *"그 증상들, 5년 전에 내가 찾았던 것과 비슷해 보여요. 그때 하루를 꼬박 써서 시스템을 거꾸로 걸어 올라가다가 **동적 링커(dynamic linker)의 버그**까지 추적했었죠. 그 링커가 정렬되지 않은(unaligned) ELF 세그먼트를 제대로 처리하지 못해요. 만약 `.text` 이외의 세그먼트가 **ARM/Thumb 인터워킹(interworking)**을 포함하고 있으면, 링커가 코드를 잘못 정렬해서 CPU가 당신의 ARM 함수를 Thumb로 해석해 버립니다. 우연히도 이 특정 컴파일러 플래그 조합에서만 인라인되는 `libc`의 일부가 **반워드(half-word)만큼 오프셋이 밀리고 나면 시스템 콜(syscall) 명령어와 아주 비슷하게 보이거든요.** 그래서 존재하지도 않는 syscall ID에서 크래시가 나는 겁니다. 그때 링커에서 그 버그를 찾아 패치해 뒀어요. 여기 그때의 diff입니다."*

저자는 눈을 깜빡인다. 이 버그가 나타나는 아키텍처는 **심지어 GDB조차 지원하지 않는다.** 동료는 노이즈의 바다 한가운데 떠 있는 연결 고리 없는 커널 로그 단 한 줄만 보고 이를 알아낸 것이다. 패치를 적용하자 거짓말처럼 작동한다.

### 6. 댓글 스레드(17개)에서 이어진 논의

원문 하단에 연동된 페디버스 댓글 17개에서도 흥미로운 대화가 오갔다.
- **임베디드 시스템과 문서 읽기의 초능력(`sjolsen`)**: 임베디드 시스템을 처음 시작했을 때 가장 기본적인 문서를 읽었다는 사실 자체가 사실상 초능력(superpower)임을 깨달았으며, 당시 LLM이 있었다면 어땠을지 모르겠지만 바닥의 시스템을 이해하는 것이 이 일을 가치 있게 만들었다고 공감했다.
- **주니어 엔지니어의 감사(`Violet/Multi`)**: *"주니어 엔지니어들에게 딱 한 가지를 말한다면 그 세이렌의 부름에 저항하라는 것이다"*라는 문장이 자신과 공동체의 힘으로 이 시기를 돌파할 수 있다는 자신감을 주었다며 감사를 표했다.
- **Hacker News('오렌지 지옥 사이트') 3위 등극과 곡해에 대한 저자의 한탄(`hjvt`, `Joshua Barretto`, `tkchia`)**: 글이 Hacker News 3위에 올랐다는 소식에 저자는 상단 추천 댓글들이 "세상에 질문을 던질 만큼은 세상을 파악해야 한다"는 자신의 제안을 "모두가 세상의 모든 것을 이해해야 한다"는 뜻으로 왜곡하거나, 엔지니어가 자신이 만드는 시스템을 이해할 지적 호기심을 가져야 한다고 말했다는 이유로 엘리트주의자라고 몰아간다며 씁쓸해했다. 이에 `tkchia`는 *"LLM이 도울 때와 망칠 때를 구분하려면 좋은 안목과 판단력이 필요하다면서, 정작 그 안목과 판단력을 얻는 최선의 방법이 불치의 무호기심(terminally incurious)이란 말인가?"*라고 꼬집었다.
- **워해머 40,000의 기계교(Adeptus Mechanicus) 비유(`Gubbins`)**: 코딩을 확률적 토큰 생성기에 위임하는 미래를 생각할 때마다 고대 기술의 작동 원리를 잃어버린 채 고장 난 기계를 고치려고 성유와 의식, 주문(기도)에 의존하는 워해머 40K의 테크 프리스트(Tech Priests)가 떠오른다는 댓글이 달렸다.

## 분석과 인사이트

여기부터는 세 편의 연작 논쟁을 종합한 필자의 비평이다.

- **"해답 주변의 여백(negative space)"이라는 개념이 왜 AI 시대의 핵심 교육론인가.** 문제를 스스로 풀다 막혀서 하루 동안 동적 링커와 ELF 세그먼트와 디스어셈블리를 뒤지는 과정에서, 엔지니어는 당장 고쳐야 할 버그 하나(점)만 얻는 것이 아니라 "아, 이 아키텍처의 링커와 인라인 플로우가 이렇게 맞물려 있구나"라는 거대한 주변 지형도(여백)를 머릿속에 그린다. 반면 문제를 Claude에게 던져 30초 만에 패치(점)만 받아 적용하면 당장의 티켓은 닫히지만 여백은 전혀 탐색되지 않는다. 5년 뒤 GDB도 없는 환경에서 5분 만에 답을 내놓는 시니어의 힘은 과거에 모은 '해답'이 아니라 과거에 헤맸던 '여백'에서 나온다.
- **"상사의 이익과 당신의 커리어 이익이 갈라졌다"는 서늘한 현실 인식.** 과거에는 주니어가 문제를 해결하려면 어쩔 수 없이 코드를 읽고 원리를 파악해야 했으므로 '회사의 티켓 해결'과 '개인의 역량 축적'이 자연스럽게 동행했다. 그러나 이제는 원리를 전혀 몰라도 프롬프트로 당장의 티켓을 닫을 수 있게 되면서, 단기 산출물을 원하는 관리자의 이해관계와 장기적 엔지니어링 근육을 키워야 하는 주니어의 이해관계가 분리되었다. 의식적으로 "배울 공간을 위해 싸우지 않으면" 경력 연차만 쌓이고 흉터 조직은 없는 상태에 놓이게 된다.
- **신비주의(*Fides ex machina*)에 대한 경계는 도구 거부가 아니라 '인과율에 대한 집착'이다.** 저자가 경계하는 것은 도구의 사용 그 자체가 아니라, "왜 고쳐졌는지 모르겠지만 이걸 넣으니 돌아간다"는 상태에서 멈추는 태도다. 앞서 읽은 [CDN77의 Linux 커널 TCP 스로틀링 디버깅](/2026/12/01/debugging-nginx-linux-contribution.html)이야말로 "재부팅하면 한동안 고쳐진다"는 신비주의에 만족하지 않고 `bpftrace`로 커널의 `vmpressure` 2MB 윈도우까지 파고든, 이 에세이가 말한 '진짜 소프트웨어 엔지니어'의 실사판이다.

## 적용 포인트

- **"우연히 고쳐진 버그"를 절대 그냥 닫지 않기**: 사소한 변경이나 재실행, 혹은 AI가 제안한 이유 모를 코드 한 줄로 버그가 사라졌을 때 이를 '행운'으로 여기고 넘기지 않는다. 왜 이전 코드는 깨졌고 왜 새 코드는 동작하는지 인과 사슬을 설명할 수 있을 때까지를 작업 완료의 정의(Definition of Done)로 삼는다.
- **주니어·팀원을 위한 '먼저 스스로 헤매는 시간(Struggle Time)' 보장**: 난해한 버그를 만났을 때 처음부터 에이전트에게 로그를 통째로 던져 수정안을 받지 말고, 최소 30분~1시간은 직접 가설을 세우고 스택과 문서를 추적하며 '해답 주변의 여백'을 탐색한 뒤에 AI를 검증·보조 도구로 투입한다.
- **팀의 '전투 흉터'를 구전 신화가 아닌 구조화된 기록으로 남기기**: 시니어 동료의 5년 전 링커 버그 경험처럼 한 사람의 머릿속에만 있는 디버깅 여정을 포스트모템과 아키텍처 노트로 문서화해 팀 전체의 사회적 기억(social memory)으로 축적한다.

## 마무리

Joshua Barretto의 에세이는 Justin Michael의 분노와 Ian Duncan의 낙관을 한 단계 더 깊은 질문으로 수렴시킨다. 결국 문제는 **"우리는 우리가 만든 시스템이 도대체 어떻게 돌아가는지 계속 이해하려는 의지를 지킬 것인가, 아니면 작동하기를 기도하는 숭배자(*Fides ex machina*)가 될 것인가"**다. 점점 더 쉬운 답이 쏟아지는 시대일수록, 예상치 못한 현상 앞에서 멈춰 서서 "왜?"라고 묻고 여백을 파고드는 고집이 진짜 엔지니어를 만든다.

### 다음 학습 (Next Learning)

- [원문 — The importance of understanding what the fuck is going on (Joshua Barretto)](https://blog.jsbarretto.com/post/understanding)
- [세상을 지탱하는 것은 진심으로 신경 쓰는 똑똑한 사람들이다 (Justin Michael)](/2026/12/01/we-need-smart-people-who-give-a-shit.html) — 이 에세이를 촉발한 첫 번째 글 (경험과 관찰에서 본 시스템 유지의 현실)
- [진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다 (Ian K. Duncan)](/2026/12/01/smart-people-who-give-a-shit-use-tools.html) — 이 에세이를 촉발한 두 번째 글 (도구를 통한 엄밀함의 증폭과 주니어의 흉터 조직 문제)
- [Linux 커널의 숨겨진 TCP 스로틀링 파헤치기 (CDN77)](/2026/12/01/debugging-nginx-linux-contribution.html) — 신비주의에 굴복하지 않고 커널 내부까지 인과를 추적한 실제 디버깅 사례
- [아직도 코드를 읽으세요? — Accelerator와 Vibecoder](/2026/09/18/do-you-still-read-the-code.html) — 코드를 직접 읽고 이해하는 엔지니어와 프롬프트에 의존하는 방식의 격차
