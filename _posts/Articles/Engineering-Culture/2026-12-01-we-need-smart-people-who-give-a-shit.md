---
layout: post
title: "세상을 지탱하는 것은 진심으로 신경 쓰는 똑똑한 사람들이다 (Justin Michael)"
date: 2026-12-01
categories: [Articles, Engineering-Culture]
tags: [articles, engineering-culture, reliability, legacy-systems, generative-ai, ownership, capitalism]
published: true
excerpt: "VioletPixel(Justin Michael)의 에세이 'We Need Smart People Who Give a Shit'을 분석한다. ACH 같은 낡고 결함 많은 인프라가 실제로 잘 돌아가는 이유는 시스템에 통달하고 끝까지 작동하게 만드는 엔지니어들 때문이며, 생성형 AI로 이들을 대체하거나 소모시키는 경영 판단이 왜 시스템 붕괴로 이어지는지 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="금이 간 낡은 송수관과 기어 구조물을 도구를 든 엔지니어들이 아래에서 떠받치고 보수하는 반면, 한쪽 기둥이 프롬프트 상자로 바뀌자 균열이 커지는 장면" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>결함 많은 인프라를 떠받치는 사람들과 AI 대체의 균열</title>
    <rect x="40" y="36" width="560" height="72" rx="6" fill="var(--bg-panel)" stroke="currentColor" stroke-width="3"/>
    <path d="M160 36 l-14 26 l18 14 l-12 32 M380 36 l16 24 l-14 18 l18 30 M490 36 l-18 34 l14 14 l-16 24" stroke="var(--accent-color)" stroke-width="2.5"/>
    <rect x="132" y="54" width="44" height="22" rx="3" fill="var(--gold)" opacity="0.45"/>
    <rect x="358" y="52" width="44" height="22" rx="3" fill="var(--secondary-color)" opacity="0.45"/>
    <text x="320" y="78" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor" stroke="none">복잡하고 취약한 핵심 인프라 (ACH · 항공 · 금융 · 클라우드)</text>
    <g stroke="var(--secondary-color)">
      <circle cx="140" cy="158" r="20" fill="var(--bg-panel)"/>
      <path d="M110 230 v-28 a30 30 0 0 1 60 0 v28"/>
      <path d="M115 140 l-15 -32 M165 140 l15 -32" stroke-width="3"/>
    </g>
    <g stroke="var(--secondary-color)">
      <circle cx="310" cy="158" r="20" fill="var(--bg-panel)"/>
      <path d="M280 230 v-28 a30 30 0 0 1 60 0 v28"/>
      <path d="M285 140 l-15 -32 M335 140 l15 -32" stroke-width="3"/>
    </g>
    <g stroke="var(--accent-color)">
      <rect x="448" y="136" width="84" height="58" rx="6" fill="var(--bg-panel)" stroke-dasharray="6 4"/>
      <text x="490" y="170" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)" stroke="none">LLM</text>
      <path d="M490 108 v24" stroke-dasharray="4 4"/>
    </g>
    <line x1="20" y1="230" x2="620" y2="230" stroke="currentColor" stroke-width="3"/>
    <text x="225" y="258" text-anchor="middle" font-size="13" fill="currentColor" stroke="none">깊은 시스템 지식 + 작동하게 만드는 집념</text>
    <text x="490" y="258" text-anchor="middle" font-size="13" fill="var(--accent-color)" stroke="none">해고 · LLM 베이비시팅으로 공동화</text>
  </svg>
  <figcaption>결함 많은 시스템이 현실에서 버티는 이유는 사람이라는 접착제 때문이다. 그 자리를 비우면 균열이 드러난다.</figcaption>
</figure>

## 원문 정보

> - **제목**: We Need Smart People Who Give a Shit
> - **출처**: Justin Michael — VioletPixel 블로그 (`violetpixel.com`)
> - **발행**: 2026-11-17 (19:01 PST) · 원문 전체 본문 확인
> - **원문 링크**: <https://violetpixel.com/blog/2026-11-17-we-need-smart-people-who-give-a-shit/>

복잡한 시스템을 실제로 굴러가게 만드는 엔지니어의 오너십과 조직 문화, 그리고 AI 도입을 둘러싼 경영진과 현장의 시각차를 다루는 글이어서 Engineering-Culture에 담는다. 이 글은 원문 웹페이지 전문을 직접 읽고 정리했으며, 이틀 뒤 Ian K. Duncan이 쓴 반론 에세이([진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다](/2026/12/01/smart-people-who-give-a-shit-use-tools.html))와 짝을 이룬다.

## 한 줄 요약 (TL;DR)

세상의 복잡하고 취약한 시스템(예: 미국의 ACH 결제망)이 그럭저럭 안전하게 돌아가는 유일한 이유는 **시스템을 속속들이 아는 지식**과 **기어이 작동하게 만드는 집념**을 가진 사람들이 문제를 메우고 우회하기 때문인데, 경영진이 생성형 AI의 산출물에 현혹되어 이들을 해고하거나 'LLM 베이비시터'로 전락시키면서 시스템 전반의 장애가 늘고 있다는 경고다.

## 왜 이 글을 골랐나

겉으로는 견고해 보이는 금융망이나 대규모 인프라의 내부를 들여다보면 레거시와 임시방편으로 가득하다는 경험은 현장 엔지니어라면 누구나 공감하는 지점이다. 저자는 "기술적 현실(결함 투성이)"과 "실제 작동 모습(안전하고 신뢰할 만함)" 사이의 간극을 메우는 것이 바로 사람이라고 짚는다. 특히 생성형 AI가 엔지니어를 대체할 뿐 아니라, 남은 엔지니어마저 직접 부딪히며 배우는 과정과 오너십에서 멀어지게 해 "덜 똑똑하고 덜 신경 쓰게 만든다"는 주장은 이후 [Ian K. Duncan의 반론](/2026/12/01/smart-people-who-give-a-shit-use-tools.html)과 [Joshua Barretto의 에세이](/2026/12/01/the-importance-of-understanding-what-is-going-on.html)로 이어지는 2026년 11월 엔지니어링 커뮤니티 논쟁의 출발점이 되었다. 위키의 [AI가 인시던트를 처리할수록 엔지니어가 시스템과 멀어진다](/2026/09/08/ai-incidents-engineers-lose-touch.html) 및 [AI가 SRE의 숙련도를 깎아먹는 방식](/2026/10/31/ai-deskilling-sres.html)과도 정확히 맞닿아 있다.

### 한눈에 보기

```mermaid
flowchart LR
    A["결함 많고 낡은 복잡계<br/>(예: ACH 은행 결제망)"] --> B["진심으로 신경 쓰는 똑똑한 사람들<br/>① 깊은 시스템 지식 ↔ ② 작동시키는 집념"]
    B -->|"패치 · 우회 · 수동 처리"| C["현실의 안정적 작동"]
    D["생성형 AI 등장 + 경영진의 착시<br/>'더 싸고 반박 안 하는 기계 산출물'"] --> E["핵심 인력 해고 + 남은 인력의 공동화<br/>(직접 구축 대신 LLM 베이비시팅)"]
    E --> F["시스템 이해도 · 오너십 상실"]
    F --> G["연쇄 장애와 뜨거운 난로<br/>(M365 · 항공 · 은행 · Apple 등)"]
```

## 핵심 내용

### 1. ACH 결제망의 역설: 결함 투성이 시스템이 왜 잘 돌아가는가

저자는 Stripe에서 일하며 다양한 은행 및 자금 이동 시스템을 배웠을 때, 그 시스템들이 얼마나 결함이 많고 취약한지 알고 공포를 느꼈다고 회고한다. 대표적인 예가 우리가 매일 의존하는 **ACH(Automated Clearing House)**다.

- **기술적 현실**: ACH는 간신히 작동할 만큼만 좋은(just barely good enough to function) 복잡한 시스템이다. 낡았고, 결함투성이이며, 레거시 짐에 짓눌려 있다.
- **실제 운영 결과**: 그럼에도 ACH는 평소 훌륭하게 작동하며 일반적으로 안전하고 저렴하며 신뢰할 수 있는 시스템으로 여겨진다.
- **간극을 메우는 단일 요인**: ACH의 모든 문제는 다음 두 가지를 갖춘 사람들에 의해 수정되고, 패치되고, 우회되고, 오버라이드되고, 수동으로 처리된다.
  1. **시스템에 대한 속속들이 깊은 지식(Intimate knowledge of the system)**
  2. **시스템을 기어이 작동하게 만들려는 동기와 집념(The drive and determination to force the system to work)**

이 두 가지는 서로를 강화하는 선순환을 이룬다. 복잡한 시스템이 어떻게 돌아가는지 깊이 파고들려면 먼저 그 시스템에 신경을 써야(care) 하고, 작동 원리를 많이 알게 될수록 — 특히 그것이 중요한 핵심 인프라일수록 — 더 많이 신경 쓰게 된다. 저자는 "ACH" 자리에 거대한 인프라부터 일상적인 앱까지 다른 어떤 복잡한 시스템을 넣어도 이 사실은 변하지 않으며, 이 사람들을 빼버리면 시스템은 붕괴한다고 말한다.

### 2. 한 주 동안 쏟아진 장애들과 "그들은 어디로 갔나"

저자는 글 작성 시점 기준 최근 일주일 남짓한 기간 동안 벌어진 다양한 장애 사례를 나열한다.
- **Microsoft 365** 장애
- **항공 교통 관제(Air Traffic Control)** — 미 연방항공청(FAA)의 지상 정지 조치
- **United Airlines** 시스템 기술 문제로 인한 출발편 차질
- **미 국가안보국(NSA)** 네트워크의 일시적 성능 저하
- **주요 은행들**(Chase, Wells Fargo, Truist 등)의 장애
- **Apple** 내부 업데이트로 인한 서비스 장애

공식적으로는 이 장애들이 서로 무관하며, 사이버 공격의 결과도 아니고 생성형 AI의 탓도 아니라고들 한다. 하지만 저자는 복잡한 시스템을 다뤄 온 경험에 비추어 볼 때 이 모든 혼란을 관통하는 하나의 공통된 맥락이 있다고 본다. 바로 **"진심으로 신경 쓰는 똑똑한 사람들이 충분하지 않다"**는 것이다.

### 3. 자본주의의 계산법과 경영진의 착시

그 사람들은 어디로 갔는가? 저자의 진단은 자본주의와 경영진의 인식으로 향한다.

- **마지못한 수용에서 대체 욕망으로**: 자본주의는 원래 이런 사람들에게 친절했던 적이 없지만, 자본주의적 목표에 봉사하는 복잡한 시스템을 만들고 유지하려면 이들이 꼭 필요하다는 사실만큼은 마지못해 인정해 왔다. 그래서 필요성과 희소성 덕분에 이들을 체제 안에 수용해 왔다.
- **생성형 AI가 준 유혹**: 이제 쇼를 운영하는 리더십과 경영진의 눈에는 기계로부터 같거나 더 나은 가치와 더 많은 산출물(output)을 얻을 수 있는 것처럼 보인다. 기계는 더 싸고, 더 오래 일하며, 병가나 휴가를 쓰지 않고, 복지를 요구하지 않으며, **나쁜 아이디어에 절대 반박(push back)하지 않는다**.
- **산출물만 보는 시선**: 참호 속에서 실제 일을 하지 않는 사람들은 '진심으로 신경 쓰는 똑똑한 사람들의 집념으로 간신히 떠받쳐진 결함 있는 시스템'과 '생성형 AI가 내놓은 슬롭(slop)'의 차이를 구분하기 어렵다. 그들의 눈에는 읽을 수 있는 글자, 실행되는 코드, 보기 좋은 픽셀이라는 똑같은 '산출물'일 뿐이다.

하지만 저자는 생성형 AI는 똑똑하지도 않고 신경을 쓰지도 않는다고 단언한다. 지능처럼 보이는 것은 공유지(commons)에서 긁어모은 방대한 데이터와 출력을 그럴듯한 모양으로 밀어주는 가중치가 지탱하는 환상이고, 배려나 주의처럼 보이는 것은 **"당신이 듣고 싶어 하는 말을 해 주도록"** 설계된 동작일 뿐이며, LLM을 움직이는 수학과 논리는 물리 법칙만큼이나 차갑고 무감각하다는 것이다.

<figure class="post-figure">
  <svg role="img" aria-label="위쪽은 직접 만들고 고뇌하며 시스템 지식과 오너십이 서로를 키우는 선순환 고리이고, 아래쪽은 프롬프트와 LLM 베이비시팅으로 시스템에서 멀어져 지식과 애착이 함께 줄어드는 악순환 고리" viewBox="0 0 640 250" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>지식과 오너십의 선순환 대 LLM 베이비시팅의 공동화</title>
    <rect x="20" y="16" width="600" height="98" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="40" y="42" font-weight="700" font-size="14" fill="var(--secondary-color)" stroke="none">선순환: 참호 속의 엔지니어</text>
    <rect x="40" y="56" width="160" height="42" rx="4" fill="var(--bg-panel)"/>
    <text x="120" y="82" text-anchor="middle" fill="currentColor" stroke="none">만들고 배우는 고투</text>
    <path d="M206 77 h42 m-8 -6 l8 6 l-8 6" stroke="var(--secondary-color)"/>
    <rect x="254" y="56" width="160" height="42" rx="4" fill="var(--bg-panel)"/>
    <text x="334" y="82" text-anchor="middle" fill="currentColor" stroke="none">속속들이 깊은 지식</text>
    <path d="M420 77 h42 m-8 -6 l8 6 l-8 6" stroke="var(--secondary-color)"/>
    <rect x="468" y="56" width="132" height="42" rx="4" fill="var(--bg-panel)"/>
    <text x="534" y="82" text-anchor="middle" fill="currentColor" stroke="none">오너십과 집념</text>
    <rect x="20" y="134" width="600" height="98" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="40" y="160" font-weight="700" font-size="14" fill="var(--accent-color)" stroke="none">악순환: 해고와 남은 인력의 공동화 (Hollowed out)</text>
    <rect x="40" y="174" width="160" height="42" rx="4" fill="var(--bg-panel)"/>
    <text x="120" y="200" text-anchor="middle" fill="currentColor" stroke="none">LLM 베이비시팅 강요</text>
    <path d="M206 195 h42 m-8 -6 l8 6 l-8 6" stroke="var(--accent-color)"/>
    <rect x="254" y="174" width="160" height="42" rx="4" fill="var(--bg-panel)"/>
    <text x="334" y="200" text-anchor="middle" fill="currentColor" stroke="none">프롬프트마다 이해도 하락</text>
    <path d="M420 195 h42 m-8 -6 l8 6 l-8 6" stroke="var(--accent-color)"/>
    <rect x="468" y="174" width="132" height="42" rx="4" fill="var(--bg-panel)"/>
    <text x="534" y="200" text-anchor="middle" fill="currentColor" stroke="none">무관심 · 장애 증가</text>
  </svg>
  <figcaption>저자가 보는 두 가지 루프: 시스템에 대한 깊은 이해와 애착은 서로를 먹여 살리지만, 프롬프트 너머로 밀려나면 둘 다 약해진다.</figcaption>
</figure>

### 4. 사람이라는 접착제와 남은 인력의 공동화(Hollowing out)

진심으로 신경 쓰는 똑똑한 사람들은 무엇을 하는가?
- 이상 징후를 알아차리고(notice things), 점들을 연결한다(connect dots).
- 무언가 느낌이 이상할 때를 감지하고, 탈선하기 직전임을 알아채며, 다시 궤도로 돌려놓는 법을 안다.
- 엣지 케이스를 다루고, 독특한 상황을 수동으로 처리할 줄 안다.
- 무엇이 옳은 일인지 알고, 무언가를 해내기 위해 언제 추가 노력이나 시간을 쏟아야 하는지 안다.

저자는 이것이 복잡한 시스템을 하나로 묶어 주는 접착제(glue)이며, 더 많은 프롬프트와 더 많은 산출물로는 대체할 수 없다고 강조한다.

더 심각한 대목은 **남아 있는 사람들에게 벌어지는 변화**다. 많은 핵심 인력이 해고되었고, 남은 이들은 속이 비어 가고(hollowed out) 있다. 사람들에게 원래 지원했던 일을 그만두고 그 일을 대신할 LLM을 베이비시팅하라고 지시하는 것은, 그들이 일하던 시스템에 대해 **덜 똑똑해지게 만들고 덜 신경 쓰게 만드는** 지름길이라는 것이다.

- 프롬프트를 한 번 날릴 때마다 속속들이 알던 시스템에서 한 걸음씩 더 멀어진다.
- 생성된 출력이 시스템의 일부가 될 때마다 시스템이 실제로 어떻게 돌아가는지에 대한 이해는 그만큼 줄어든다.
- 결국 사람들은 자신을 똑똑하게 만들어 주던 것(**만들고 배우는 고투, the struggle of building and learning**)과 신경 쓰게 만들어 주던 것(**오너십과 시스템과의 밀접한 연결감**)을 모두 빼앗긴다.

### 5. 자본주의의 '뜨거운 난로(Hot stove)' 순간

어린아이에게 난로가 뜨거우니 만지지 말라고 할 때 두 부류의 아이가 있다. 경고만으로 교훈을 얻어 만지지 않는 아이가 있는 반면, 적어도 한 번은 직접 손을 데어 봐야만 배우는 아이가 있다. 저자는 자본주의가 난로가 뜨겁다는 경고를 들었음에도 지금 막 그 위에 손을 얹고 있으며, 불행히도 화상은 우리 모두가 함께 입고 있다고 글을 맺는다.

## 분석과 인사이트

여기부터는 원문을 읽은 필자의 해석과 비평이다.

- **"지식과 애착의 상호 강화"라는 통찰이 날카롭다.** 엔지니어링에서 오너십을 흔히 태도나 인성의 문제로 취급하지만, 저자는 오너십이 **시스템 내부를 깊이 파고든 시간과 고투의 부산물**임을 짚어낸다. 내가 직접 뜯어보고 고쳐 본 적이 없는 블랙박스에는 애착이 생기기 어렵고, 애착이 없으면 새벽의 미세한 이상 징후를 끝까지 추적할 동력이 나오지 않는다.
- **경영진이 보는 '산출물'과 현장이 보는 '항상성(homeostasis)'의 비대칭.** 경영진에게 소프트웨어는 코드 줄 수나 배포된 기능 같은 가시적 산출물로 보이지만, 실제 운영 중인 인프라의 가치는 "아무 일도 일어나지 않도록 보이지 않는 곳에서 우회로를 파고 패치를 대는" 유지력에 있다. 반박하지 않는 LLM이 단기 산출물 지표에서는 시니어 엔지니어보다 매력적으로 보이는 이유다.
- **다만 "프롬프트 자체가 엔지니어를 시스템에서 멀어지게 한다"는 결론은 도구의 효과와 조직의 실패를 한데 묶어 버린다.** 저자는 한 주간 벌어진 6건의 대형 장애(M365, FAA, United, NSA, 은행, Apple)를 AI로 인한 인력 해고·공동화와 직접 연결하지만, 본문 스스로 밝히듯 내부 정보에 기반한 인과 입증이 아니라 경험적 추론이다. 더구나 똑똑하고 신경 쓰는 엔지니어가 LLM을 활용해 전에는 시간이 없어 못 하던 레거시 추적이나 검증을 더 깊이 해내는 경로도 분명 존재한다. 바로 이 지점을 정면으로 반박한 글이 이틀 뒤 나온 Ian K. Duncan의 [진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다](/2026/12/01/smart-people-who-give-a-shit-use-tools.html)이다. 두 글을 함께 읽으면 "경영진의 인력 대체 환상"이라는 공통의 적과 "엔지니어 개인의 도구 활용법"이라는 분기점이 선명하게 드러난다.

## 적용 포인트

- **AI 도입을 인력 감축이나 시니어 대체 근거로 삼지 않기**: 시스템이 평온해 보이는 것이 시스템이 단순해서인지, 소수 엔지니어의 암묵지와 수동 개입 덕분인지 먼저 파악해야 한다.
- **생성된 코드를 머지할 때 '내부 동작 이해'를 게이트로 유지하기**: LLM을 쓰더라도 생성된 코드가 들어가는 하위 시스템의 멘탈 모델을 작성자가 직접 설명할 수 없다면, 그 코드는 팀의 시스템 이해도를 깎아먹는 부채가 된다.
- **주니어·미드레벨에게 '직접 부딪히는 고투의 공간' 남기기**: 모든 디버깅과 구현을 프롬프트 전달로만 처리하면 시스템을 속속들이 알게 되는 경로 자체가 차단된다. 핵심 경로와 장애 분석에서는 직접 로그와 코드를 파고드는 훈련을 의도적으로 보존해야 한다.

## 마무리

Justin Michael의 글은 거칠고 직설적이지만, 복잡한 레거시 인프라를 굴려 본 사람이라면 고개를 끄덕일 수밖에 없는 진실을 담고 있다. 세상의 시스템은 완벽하게 설계되어서가 아니라, 그것을 속속들이 알고 끝까지 책임지는 사람들이 있어서 돌아간다. AI 시대에 우리가 잃어버려선 안 될 것이 타이핑 자체가 아니라 바로 그 **깊은 이해와 오너십의 선순환**임을 일깨우는 글이다.

### 다음 학습 (Next Learning)

- [원문 — We Need Smart People Who Give a Shit (VioletPixel)](https://violetpixel.com/blog/2026-11-17-we-need-smart-people-who-give-a-shit/)
- [진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다 (Ian K. Duncan)](/2026/12/01/smart-people-who-give-a-shit-use-tools.html) — 이 글에 대한 직접 반론: LLM은 무관심의 원인이 아니라 엔지니어의 태도를 증폭하는 도구라는 시각
- [도대체 무슨 일이 벌어지고 있는지 이해하는 것의 중요성 (Joshua Barretto)](/2026/12/01/the-importance-of-understanding-what-is-going-on.html) — 두 글을 읽고 엔지니어의 '예상치 못한 현상 앞에서의 태도'를 논한 후속 에세이
- [AI가 인시던트를 처리할수록 엔지니어는 시스템과 멀어진다](/2026/09/08/ai-incidents-engineers-lose-touch.html) — 자동화와 시스템 감각 상실의 관계
- [AI가 SRE의 숙련도를 깎아먹는 방식](/2026/10/31/ai-deskilling-sres.html) — 운영 현장에서의 숙련도 저하 문제
