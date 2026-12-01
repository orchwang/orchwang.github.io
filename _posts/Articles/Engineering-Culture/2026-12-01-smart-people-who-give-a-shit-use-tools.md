---
layout: post
title: "진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다 (Ian K. Duncan)"
date: 2026-12-01
categories: [Articles, Engineering-Culture]
tags: [articles, engineering-culture, llm, coding-agent, formal-verification, tla-plus, ownership, legacy-systems]
published: true
excerpt: "Ian K. Duncan의 에세이 'Smart People Who Give a Shit Use Tools'를 분석한다. Justin Michael의 글에 대한 반론으로, LLM은 엔지니어를 무관심하게 만드는 산(acid)이 아니라 키보드 앞에 앉은 사람의 태도를 증폭하는 도구이며, 신경 쓰는 엔지니어에게는 TLA+ 명세와 속성 기반 테스트 같은 엄밀함을 평일 오후에 실행할 레버리지를 준다는 주장을 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="중앙의 LLM 증폭기 프리즘을 통과할 때, 위쪽의 호기심 많고 책임감 있는 엔지니어는 TLA+ 명세와 시뮬레이터와 엣지 케이스 검증으로 역량이 증폭되고, 아래쪽의 게으른 전달자(Meat Proxy)는 검증 없는 1,500줄 PR로 부주의가 증폭되는 대비도" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>키보드 앞의 사람을 증폭하는 LLM 프리즘</title>
    <rect x="24" y="34" width="180" height="84" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="3"/>
    <text x="114" y="66" text-anchor="middle" font-size="14" font-weight="700" fill="var(--secondary-color)" stroke="none">신경 쓰는 똑똑한 엔지니어</text>
    <text x="114" y="92" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">깊은 호기심 · 오너십</text>
    <rect x="24" y="162" width="180" height="84" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="3"/>
    <text x="114" y="194" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)" stroke="none">게으른 전달자 (Meat Proxy)</text>
    <text x="114" y="220" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">티켓 복붙 · 무검증</text>
    <polygon points="310,30 370,140 310,250 250,140" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="3"/>
    <text x="310" y="136" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor" stroke="none">LLM</text>
    <text x="310" y="156" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">증폭기</text>
    <path d="M204 76 L268 106" stroke="var(--secondary-color)" stroke-width="3"/>
    <path d="M204 204 L268 174" stroke="var(--accent-color)" stroke-width="3"/>
    <path d="M352 106 L416 60 M352 114 L416 96" stroke="var(--secondary-color)" stroke-width="3"/>
    <path d="M352 166 L416 184 M352 174 L416 220" stroke="var(--accent-color)" stroke-width="3"/>
    <rect x="420" y="28" width="196" height="96" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="3"/>
    <text x="518" y="54" text-anchor="middle" font-size="13" font-weight="700" fill="var(--secondary-color)" stroke="none">엄밀함과 이해의 배가</text>
    <text x="518" y="78" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">TLA+ 명세 · 서드파티 시뮬레이터</text>
    <text x="518" y="100" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">모노레포 호출 추적 · 뮤테이션 테스팅</text>
    <rect x="420" y="156" width="196" height="96" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="3"/>
    <text x="518" y="182" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)" stroke="none">부주의의 고속 출하</text>
    <text x="518" y="206" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">멘탈 모델 없는 1,500줄 PR</text>
    <text x="518" y="228" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">400번째 줄 설명 불가 · 프로덕션 화재</text>
  </svg>
  <figcaption>LLM은 엔지니어의 관심을 녹이는 산(acid)이 아니라, 이미 키보드 앞에 앉아 있는 사람이 누구인지를 증폭한다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Smart People Who Give a Shit Use Tools
> - **출처**: Ian K. Duncan — Mercury 소프트웨어 엔지니어 (`iankduncan.com`)
> - **발행**: 2026-11-19 · 8분 분량 · 원문 전체 본문 확인
> - **원문 링크**: <https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools>

이틀 앞서 발표된 Justin Michael의 글([세상을 지탱하는 것은 진심으로 신경 쓰는 똑똑한 사람들이다](/2026/12/01/we-need-smart-people-who-give-a-shit.html))에 대한 직접 반론으로, 엔지니어의 장인정신과 AI 도구 활용, 레거시 장애의 역사적 원인, 경영진의 책임 소재를 다루므로 Engineering-Culture에 담는다. 원문 웹페이지 전문을 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

LLM은 집어 드는 사람을 무관심하게 녹여 버리는 산(acid)이 아니라 **키보드 앞에 앉은 사람을 증폭하는 도구**다. 진심으로 신경 쓰는 엔지니어는 시간 제약 때문에 포기하던 TLA+ 명세, 시뮬레이터 구축, 전수 호출 추적, 뮤테이션 테스팅을 마침내 해내고, 게으른 이들은 채팅창의 '육체 대리인(meat proxy)'으로 무검증 코드를 찍어낼 뿐이므로, 분노의 화살은 도구를 쓰는 현장 엔지니어가 아니라 책임을 월 200달러 구독으로 대체하려는 경영진에게 향해야 한다.

## 왜 이 글을 골랐나

AI 도구를 둘러싼 논의는 흔히 "AI가 엔지니어를 퇴화시킨다"와 "AI가 모든 것을 해결한다"는 양극단으로 흐른다. 결제 시스템(Mercury)과 분산 시스템을 다루는 저자는 Justin Michael의 문제의식(세상은 신경 쓰는 똑똑한 사람들이 지탱한다는 점, 경영진이 이들을 AI로 대체하려다 화상을 입고 있다는 점)에 전적으로 공감하면서도, **"AI를 쓰면 신경 쓰기를 포기한 것"**이라는 도식만은 정면으로 반박한다. 특히 2024년 이전에 '신경 쓴다'는 것이 실제로는 **시간과의 패배하는 전쟁**이었다는 묘사와, 오늘날의 대규모 장애가 AI 슬롭 때문만은 아니라 **40년간 누적된 엔지니어링 엄밀함 부족의 청구서**라는 진단은 매우 균형 잡혀 있다. 앞서 다룬 [Justin Michael의 원문](/2026/12/01/we-need-smart-people-who-give-a-shit.html) 및 [Joshua Barretto의 후속 에세이](/2026/12/01/the-importance-of-understanding-what-is-going-on.html)와 삼각 구도로 읽을 때 진가가 드러난다.

### 한눈에 보기

```mermaid
flowchart TD
    A["Justin Michael의 테제<br/>'세상은 신경 쓰는 똑똑한 사람들이 지탱한다'"] --> B["동의하는 부분<br/>경영진이 시니어를 $200/월 구독으로<br/>대체하려는 환상은 느린 열차 사고"]
    A --> C["반박하는 부분<br/>'프롬프트마다 시스템에서 멀어진다'<br/>= 도구 자체를 적으로 돌리는 오류"]
    C --> D["1. LLM은 증폭기(Amplifier)<br/>전에는 시간 부족으로 못 하던<br/>TLA+ · 시뮬레이터 · 뮤테이션 테스팅 실행"]
    C --> E["2. 추상화 사다리의 역사<br/>ACH도 손이 아니라 정산 스크립트·도구로 유지<br/>폭증한 복잡도엔 더 강한 레버리지 필수"]
    C --> F["3. 최근 장애의 진짜 원인<br/>AI 슬롭 이전에 40년간 누적된<br/>메모리 불안전 언어·미명세 프로토콜의 청구서"]
    B --> G["결론: 질문과 분노의 방향 교정<br/>'LLM을 썼나?'가 아니라 '새벽 2시에 깨지면 누가 책임지나?'"]
    D --> G
    E --> G
    F --> G
```

## 핵심 내용

### 1. 공감과 분기점: 도구가 사람을 녹이는 산(Acid)인가?

저자는 결제 레일이나 오래된 분산 시스템에서 일해 본 사람이라면 누구나 Justin Michael이 묘사한 감각을 정확히 안다고 시작한다. 경제가 조용히 의존하는 인프라의 커튼을젖히면 스위스 시계 세공 대신 청테이프, 20년 된 배치 파일, 그리고 **"왜 화요일에는 절대 4번 박스를 재부팅하면 안 되는지"** 아는 전사 단 세 명의 사람이 나온다. 그들이 불이 켜져 있게 만드는 주된 이유라는 점은 완전히 옳다.

그러나 에세이 중반 이후 Michael이 최근의 대형 장애(Microsoft 365, United, 주요 은행, Apple)를 나열하며 나쁜 경영진을 넘어 **도구 자체를 집어 드는 사람을 녹여 버리는 산(acid)**처럼 묘사하는 대목에서 저자는 이의를 제기한다. "프롬프트마다 속속들이 알던 시스템에서 한 걸음 멀어진다"는 말의 함의는 분명하다 — **AI를 쓰고 있다면 신경 쓰기를 포기하고 있다는 것**이다.

버그 하나가 큰 금전적 손실을 내거나 프로덕션 큐를 멈춰 세우는 시스템에서 매일 이 도구를 쓰는 저자의 경험은 정반대다. LLM은 무엇보다 **당신이 이미 어떤 사람인지를 증폭(amplify)**한다.

### 2. 2024년 이전의 현실: '신경 씀'은 타이핑 속도에 의해 배급되었다

2024년 이전 평범한 엔지니어링 팀에서 "진심으로 신경 쓴다"는 것이 실제로 무엇을 의미했는지 떠올려 보자. 대개 그것은 **시계와의 패배하는 전쟁(fighting a losing war against the clock)**이었다.

- 상태 머신에서 고약한 레이스 컨디션을 발견하면, 이를 **TLA+로 모델링**하거나, 모든 인터리빙을 두드리는 **속성 기반 테스트(property test)**를 짜거나, 가정이 맞는지 확인하려고 **하류의 4만 줄짜리 서비스 코드**를 읽어야 한다는 것을 알았다.
- 하지만 절반의 경우 그렇게 하지 못했다. 제대로 하려면 자기에게 없는 이틀이 걸렸고, 다른 세 개의 불이 기다리고 있었기 때문이다.
- 결국 눈으로 diff를 훑고, 해피 패스 단위 테스트 하나를 짜고, 약간 불안한 주석을 남긴 뒤 당분간 아무도 그 파일을 건드리지 않기를 기도했다. **신경 쓰는 일은 옳은 일을 하고 싶은 마음이 부족해서가 아니라, 한 인간이 읽고 타이핑할 수 있는 속도에 의해 배급(rationed)되고 있었다.**

유능한 모델을 그런 엔지니어에게 쥐여 주면 그들은 첫 초안에 고무도장을 찍지 않는다.
1. 마침내 **TLA+ 명세**를 작성한다.
2. 기괴한 레거시 서브시스템을 블랙박스로 취급하는 대신 왜 그렇게 동작하는지 늘 궁금했던 실마리를 끝까지 파고든다.
3. 아무도 제대로 모킹할 시간이 없던 불안정한 서드파티 API의 **진짜 시뮬레이터**를 만든다.
4. 레거시 함수의 계약을 바꾸기 전에 5분간 `grep`하고 기도하는 대신, 모델에게 거대한 모노레포 전체에서 모든 호출자(caller)를 추적하게 한다.
5. 밤잠을 설치게 하던 부분에 철저한 엣지 케이스 테스트를 짜고 **뮤테이션 테스팅(mutation testing)**을 돌린다.

> 항공전자(avionics) 소프트웨어를 짜거나 벨 연구소(Bell Labs)에서 일하던 사람들에게만 허락되던 수준의 엄밀함이, 갑자기 평범한 목요일에 해낼 수 있을 만큼 저렴해진 것이다. 이를 두고 "신경을 덜 쓴다"고 부르는 것은 앞뒤가 완전히 뒤바뀐 일이다.

### 3. 증폭기의 반대편: '육체 대리인(Meat Proxy)'과 주니어의 위험

저자는 증폭기의 반대편도 솔직하게 인정한다. 명백히 "모두 수락(accept all)"을 누르고 린터 초록불만 확인한 뒤 **400번째 줄을 설명해 보라고 하면 멍해지는 '육체 대리인(meat proxy)'이 올린 1,500줄짜리 PR**을 리뷰해 본 사람이라면 Michael이 왜 분노하는지 정확히 안다(저자 자신도 신경 쓰기 위해 거대한 AI 보조 PR을 올린 적이 있으므로 줄 수 자체가 범죄는 아니지만, 자신 역시 멘탈 모델이 전혀 없는 생성 코드 800줄을 쳐다보며 손가락을 걸고 배포하던 아찔한 기분에 대해 쓴 적이 있다고 밝힌다).

특히 **커리어 초기 엔지니어**에게 더 미묘한 위험이 있다.
- 기묘한 버그와 직접 씨름하거나 스택 트레이스를 스스로 읽어 본 적이 없으면, 무언가 냄새가 이상할 때 알려 주는 **흉터 조직(scar tissue)**을 절대 만들지 못한다.
- LLM의 실패 방식은 게으름을 유독 달콤하게 만든다. 컴파일러는 실수하면 시끄럽게 소리를 지르지만, 모델은 프로덕션에 불이 나기 전까지는 완전히 합리적으로 보이는 매끄럽고 자신만만한 산문으로 실패한다.

하지만 저자는 이 시나리오에서 진짜 고장 난 것이 무엇인지 직시하라고 말한다. 문제는 **깨졌을 때 아무도 책임감을 느끼지 않는 조직에서, 멘탈 모델도 세우지 않고 아무도 검증하지 않은 코드를 출하하는 것**이다. 그런 엔지니어는 ChatGPT가 나오기 한참 전에도 똑같이 있었다. 10년 전 그들은 댓글도 읽지 않고 Stack Overflow 최상단 답변을 붙여 넣었고, 20분 생각하는 것을 피하려고 비대한 의존성을 끌어왔으며, 30초 만에 모든 리뷰에 "LGTM" 도장을 찍었다. 내일 당장 그들의 LLM을 빼앗아도 그들이 갑자기 ACH 엣지 케이스에 신경 쓰기 시작하지는 않는다. 단지 **더 느린 속도로 부주의를 출하하던 예전으로 돌아갈 뿐**이다.

<figure class="post-figure">
  <svg role="img" aria-label="1985년 x86 수작업 어셈블리부터 컴파일러, GC, 검색엔진, 프레임워크, LLM에 이르는 추상화 사다리와 함께 시스템 복잡도가 수 자릿수 커지는 동안, 최근 장애의 밑바닥에는 40년간 누적된 메모리 불안전 언어와 미명세 프로토콜의 기술 부채가 깔려 있음을 보여 주는 도해" viewBox="0 0 640 240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>추상화 사다리와 40년 기술 부채의 청구서</title>
    <rect x="20" y="20" width="290" height="200" rx="6" fill="var(--bg-panel)"/>
    <text x="165" y="46" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">추상화 사다리와 시스템 규모</text>
    <path d="M56 188 V70 M116 188 V70 M56 168 H116 M56 140 H116 M56 112 H116 M56 84 H116" stroke="var(--secondary-color)"/>
    <text x="130" y="172" fill="currentColor" stroke="none">1985: x86 수작업 어셈블리</text>
    <text x="130" y="144" fill="currentColor" stroke="none">컴파일러 · GC · 프레임워크</text>
    <text x="130" y="116" fill="currentColor" stroke="none">정산 스크립트 · 모니터 · 런북</text>
    <text x="130" y="88" font-weight="700" fill="var(--secondary-color)" stroke="none">LLM + 형식 검증 레버리지</text>
    <text x="165" y="206" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">시스템 규모는 수 자릿수(orders of magnitude) 폭증</text>
    <rect x="330" y="20" width="290" height="200" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="475" y="46" text-anchor="middle" font-weight="700" font-size="14" fill="var(--accent-color)" stroke="none">최근 대형 장애들의 더 큰 코끼리</text>
    <text x="350" y="80" fill="currentColor" stroke="none">• 40년간 부족했던 엔지니어링 엄밀함의 청구서</text>
    <text x="350" y="108" fill="currentColor" stroke="none">• 메모리 불안전 언어로 짜인 핵심 인프라</text>
    <text x="350" y="136" fill="currentColor" stroke="none">• 미명세 프로토콜 · 한 사람 머릿속 상태 머신</text>
    <text x="350" y="164" fill="currentColor" stroke="none">• 잠들지 않는 자동 버그 헌팅과 누적된 결합도</text>
    <text x="475" y="202" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">"예전 방식으로 돌아가면 안전하다"는 위안은 착각</text>
  </svg>
  <figcaption>도구 없이 맨뇌로 버티던 시대는 장인정신의 황금기가 아니라, 영웅주의와 구전 지식으로 40년 치 취약점을 덮어 두던 시대였다.</figcaption>
</figure>

### 4. 추상화 사다리와 40년 기술 부채의 청구서

저자는 Michael이 든 ACH 예시를 다시 가져온다. 은행 레일을 살려 두는 사람들은 금속과 영적으로 가까워지려고 NACHA 파일을 돌판에 정으로 새기고 있지 않다. 그들의 관심(care)은 맨뇌의 주의력이 이토록 지저분한 시스템에서 무너지기 때문에 스스로 만든 **정산(reconciliation) 스크립트, 모니터, 정적 검사, 런북, 커스텀 툴링**으로 나타난다. 컴파일러, 가비지 컬렉터, 검색 엔진, 고수준 프레임워크 등 추상화 사다리를 한 칸 올라갈 때마다 "기계에서 멀어지고 진짜 이해하는 사람을 잃는다"는 똑같은 경고가 있었다. 오늘날 1985년보다 손으로 x86 어셈블리를 짤 줄 아는 프로그래머는 훨씬 적지만, 우리가 세워 두어야 할 시스템은 **수 자릿수(several orders of magnitude)** 커졌다. 더 강한 레버리지가 없으면 모두가 코드베이스 전체를 머릿속에 담는 장인 엔지니어링의 황금기가 오는 것이 아니라, 맨뇌 하나가 담을 수 있는 한계를 오래전에 넘어섰기 때문에 **아무도 전혀 이해하지 못하는 핵심 시스템만 더 늘어날 뿐**이다.

나아가 저자는 최근 잇따른 장애들에 대해 LLM보다 훨씬 오래된 '방 안의 더 큰 코끼리'를 지목한다.
- 지금 우리가 목격하는 불안정성의 상당 부분은 **40년간 부족했던 엔지니어링 엄밀함에 대한 청구서(the bill coming due for forty years of insufficient engineering rigor)**다.
- 신경을 쓴다고 해서 사람이 무오류(infallible)가 되지는 않는다. 업계에서 가장 똑똑하고 양심적인 엔지니어들조차 수십 년간 메모리 불안전(memory-unsafe) 언어로 핵심 인프라를 짓고, 명세가 부족한 프로토콜을 풀로 붙이고, 형식 검증을 건너뛰고, 엣지 케이스가 단 한 사람의 머릿속에만 존재하는 상태 머신을 출하해 왔다.
- 영웅주의와 부족의 구전 지식(tribal knowledge)이 바퀴가 굴러가게 유지해 왔지만, 이제 **잠들지 않는 자동화된 버그 헌팅**, 수십 년간 누적된 결합도(coupling), 그리고 인간의 영웅주의로 덮기에는 너무 엉켜 버린 시스템에 의해 문제가 수면 위로 강제되고 있다.
- 이 모든 것을 AI 슬롭 탓으로 돌리는 것은 "예전 작업 방식으로 돌아가기만 하면 모든 게 안정될 것"이라는 편안한 위안을 주지만, 바로 그 예전 작업 방식이 잘못된 업데이트 하나와 오래 잠복한 버그가 같은 주에 주요 은행·항공사·클라우드 제공업체를 흔드는 세상을 만들었다.

### 5. 경영진에게 면죄부를 주지 마라

그렇다고 경영진이 책임을 면하는 것은 아니다. Michael이 정확히 과녁을 맞힌 곳은 임원실(executive suite)에서 벌어지는 일이다.

> 나쁜 아이디어에 반박하는 까칠한 시니어 엔지니어들을 해고하고 **월 200달러짜리 구독**으로 대체할 수 있다고 생각하는 리더십은 실제로 슬로모션 열차 사고이며, 취약한 지형을 훨씬 더 악화시킨다. 새벽 3시에 호출(page)을 받아 본 적 없는 사람에게는, 조용한 유능함으로 떠받쳐진 취약한 시스템이나 그럴듯해 보이는 슬롭 더미나 분기별 슬라이드 덱 위에서는 똑같아 보인다.

하지만 이 질병 역시 생성형 AI보다 수십 년은 더 오래되었다.
- *"비싼 사내 팀을 해고하고 핵심 플랫폼을 최저가 입찰자에게 외주 주자"*
- *"개발자가 자기 코드를 테스트할 수 있으니 QA를 자르자"*
- *"로드맵은 그대로 두고 엔지니어링 인력의 20%를 해고하자"*

AI는 엔지니어가 상호 교환 가능한 산출물 공장이라는 믿음을 발명하지 않았다. 단지 임원들에게 같은 각본을 다시 돌릴 더 반짝이고 저렴해 보이는 핑계를 쥐여 주었을 뿐이다. 그렇기 때문에 **AI를 쓰는 엔지니어들을 회사를 공동화하는 임원들과 한데 묶는 것은 실질적인 해악을 끼친다.** 이야기를 "AI가 엔지니어를 멍청하고 무관심하게 만든다"로 끌고 가면 나쁜 리더십에게 *"이런, 신기술이 과대광고만큼 안 나왔네, 누가 알았겠어?"*라는 알리바이를 써 주게 되고, 점점 더 터무니없어지는 시스템이 쓰러지지 않게 하려고 손에 잡히는 모든 레버리지를 붙잡고 있는 참호 속 사람들을 비웃게 된다.

누군가 시스템에 진심으로 신경 쓰는지 알고 싶다면 "LLM을 썼는가?"는 틀린 질문이다. 대신 다음을 물어야 한다.
1. 그들이 머지한 코드가 새벽 2시에 깨졌을 때 무슨 일이 벌어지는가?
2. 코드 리뷰에서 **"모델이 짰는데요"가 변명으로 통하는가?**
3. 무모한 마감기한에 대해 부사장(VP)에게 무모하다고 말할 시간, 입지(standing), 뒷받침이 그들에게 있는가?

기업이 진심으로 신경 쓰는 똑똑한 사람들을 잃는 것은 오너십을 박탈하고, 이견을 처벌하며, 신뢰성보다 출하량(shipping volume)에 보상할 때다. 같은 사람들에게 실질적인 이해관계(real stakes)와 좋은 모델을 주면 그들은 정신을 놓지 않는다. 전에 시간이 없어 만들지 못했던 가드레일, 증명, 수정 사항을 마침내 만들어 낸다.

## 분석과 인사이트

여기부터는 두 글을 대조해 읽은 필자의 해석이다.

- **"관심(Caring)의 병목은 의지가 아니라 시간이었다"는 재정의가 핵심이다.** Justin Michael이 '고투(struggle)'를 엔지니어를 똑똑하게 만드는 필수 영양소로 보았다면, Ian Duncan은 현장의 고투 상당수가 사실은 '시간이 없어서 정석(TLA+, 시뮬레이터, 전수 추적)을 포기하고 불안에 떨던 타협'이었다고 뒤집는다. 실제로 이 위키에서 다룬 [Antithesis의 Raft 구현체 형식 검증 사례](/2026/11/22/verifying-formal-models-raft-implementations.html)는 Claude를 활용해 프로덕션 코드에서 TLA+ 모델을 추론하고 Lean/TLAPS 증명까지 완수했는데, Duncan이 말한 "평범한 목요일에 해내는 벨 연구소 수준의 엄밀함"을 그대로 보여 주는 실증 사례다.
- **"AI가 엔지니어를 망친다"는 담론이 경영진의 알리바이가 된다는 지적.** 기술 결정론("도구가 사람을 무관심하게 만든다")에 빠지면 인력 감축과 무리한 일정을 강요한 의사결정권자의 책임이 "신기술의 부작용"으로 희석된다. 오너십은 타이핑 방식이 아니라 **온콜 책임, 리뷰 규율, 나쁜 일정에 반박할 수 있는 조직적 권한**에서 나온다는 구분이 매우 명쾌하다.
- **그렇다면 Duncan의 비전은 현실인가, 희망 사항인가?** 9일 뒤 Joshua Barretto는 [도대체 무슨 일이 벌어지고 있는지 이해하는 것의 중요성](/2026/12/01/the-importance-of-understanding-what-is-going-on.html)에서 이 두 글을 모두 인용하며, Michael은 관찰된 현실을 말하고 있고 Duncan은 "그랬으면 좋겠지만 궁극적으로 현실이 아닌 세상"을 그리고 있다고 평한다. 실제로 Duncan 스스로도 본문에서 주니어가 직접 스택 트레이스와 씨름하며 '흉터 조직'을 만들 기회를 잃는 위험을 인정했다. 이미 깊은 멘탈 모델과 흉터 조직을 갖춘 시니어(Duncan 같은 엔지니어)에게는 LLM이 TLA+와 뮤테이션 테스팅의 증폭기이지만, 그 흉터 조직을 형성해야 하는 주니어와 출하량만 다그치는 일반 조직에서는 Michael이 경고한 '공동화'가 기본값으로 작동하기 쉽다. 즉 **증폭기는 이미 있는 역량만 증폭할 뿐, 없는 기초 체력을 대신 만들어 주지는 않는다.**

## 적용 포인트

- **절약된 타이핑 시간을 '검증 레버리지'에 재투자하기**: LLM으로 구현 시간을 줄였다면 그 여유를 티켓 하나 더 쳐내는 데만 쓰지 말고, 평소 시간이 없어 건너뛰던 속성 기반 테스트(property-based test), 불변식 어서션, 서드파티 의존성 시뮬레이터, 모노레포 전수 호출자 확인에 투입한다.
- **코드 리뷰의 절대 규칙 — "모델이 짰다"는 변명 금지**: PR 작성자가 생성된 코드의 특정 줄(예: 400번째 줄)의 동작 이유와 실패 모드를 자기 말로 설명하지 못하면 줄 수나 린터 통과 여부와 무관하게 머지를 보류한다.
- **조직의 오너십 건강도를 세 가지 질문으로 점검하기**: ① 새벽 2시 장애 시 작성자가 실제로 책임을 지는 구조인가, ② 리뷰에서 멘탈 모델 부재가 걸러지는가, ③ 엔지니어가 무리한 일정에 근거를 들어 반박할 입지가 있는가.

## 마무리

Ian K. Duncan의 반론은 Justin Michael의 에세이를 부정하기보다 완성시킨다. 두 저자 모두 "세상은 진심으로 신경 쓰는 똑똑한 사람들이 지탱하며, 월 200달러짜리 구독으로 책임을 자동화할 수 있다고 믿는 경영진이 뜨거운 난로에 손을 얹고 있다"는 데 동의한다. 다만 Duncan은 참호 속 엔지니어들에게 죄책감 대신 무기를 쥐여 준다 — 신경 쓰는 마음이 한 글자씩 손으로 치는 행위에 깃드는 것이 아니라, 손에 닿는 모든 도구를 동원해 시스템을 더 깊이 이해하고 더 단단히 검증하는 데 깃든다는 것이다.

### 다음 학습 (Next Learning)

- [원문 — Smart People Who Give a Shit Use Tools (Ian K. Duncan)](https://www.iankduncan.com/engineering/2026-11-19-smart-people-who-give-a-shit-use-tools)
- [세상을 지탱하는 것은 진심으로 신경 쓰는 똑똑한 사람들이다 (Justin Michael)](/2026/12/01/we-need-smart-people-who-give-a-shit.html) — 이 글이 반박하고 대화하는 원래 에세이
- [도대체 무슨 일이 벌어지고 있는지 이해하는 것의 중요성 (Joshua Barretto)](/2026/12/01/the-importance-of-understanding-what-is-going-on.html) — Justin Michael과 Ian Duncan의 논쟁을 잇는 세 번째 에세이
- [Raft '구현체'를 증명하다: AI·TLA+·Trace Validation](/2026/11/22/verifying-formal-models-raft-implementations.html) — 이 글이 말한 "LLM으로 TLA+ 명세와 검증을 수행하는" 실제 사례
- [개발자는 아키텍트로 승진했다, 아무도 알려주지 않았을 뿐](/2026/11/22/developer-to-architect.html) — 요구사항에 반박하고 설계를 책임지는 엔지니어의 역할
