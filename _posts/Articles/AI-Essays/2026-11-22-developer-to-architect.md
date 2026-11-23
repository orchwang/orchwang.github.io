---
layout: post
title: "개발자는 아키텍트로 승진했다, 아무도 알려주지 않았을 뿐 (Mani Doraisamy)"
date: 2026-11-22
categories: [Articles, AI-Essays]
tags: [articles, ai, architecture, coding-agent, code-review, developer-role]
published: true
excerpt: "Mani Doraisamy의 에세이 'We promoted developers into architects without informing them'을 분석한다. AI가 구현은 잘하지만 아키텍처 결정을 조용히 대신 내린다는 경험담에서, 개발자의 일이 어디로 옮겨 가는지 정리한다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="전쟁 지휘 천막 안에서 오크 전사가 탁자 위 설계 두루마리, 즉 데이터 모델 도면을 내려다보는 픽셀풍 삽화" viewBox="0 0 640 300" style="max-width:100%;height:auto">
<title>설계 두루마리를 내려다보는 오크 지휘관</title>
<polygon points="40,260 320,40 600,260" fill="none" stroke="currentColor" stroke-width="4"/>
<polygon points="250,260 320,120 390,260" fill="none" stroke="currentColor" stroke-width="2" opacity="0.4"/>
<line x1="320" y1="40" x2="320" y2="20" stroke="currentColor" stroke-width="4"/>
<polygon points="320,20 356,30 320,40" fill="var(--accent-color)"/>
<line x1="20" y1="260" x2="620" y2="260" stroke="currentColor" stroke-width="4"/>
<rect x="330" y="200" width="230" height="14" fill="var(--bg-panel)" stroke="currentColor" stroke-width="3"/>
<rect x="344" y="214" width="8" height="46" fill="currentColor"/>
<rect x="538" y="214" width="8" height="46" fill="currentColor"/>
<rect x="360" y="176" width="170" height="24" fill="var(--gold)" stroke="currentColor" stroke-width="3"/>
<rect x="372" y="182" width="36" height="12" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
<rect x="440" y="182" width="36" height="12" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
<rect x="488" y="182" width="30" height="12" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
<line x1="408" y1="188" x2="440" y2="188" stroke="currentColor" stroke-width="2"/>
<line x1="476" y1="188" x2="488" y2="188" stroke="currentColor" stroke-width="2"/>
<rect x="150" y="110" width="80" height="150" fill="var(--secondary-color)" stroke="currentColor" stroke-width="4"/>
<rect x="160" y="40" width="60" height="60" fill="var(--secondary-color)" stroke="currentColor" stroke-width="4"/>
<rect x="182" y="24" width="16" height="16" fill="currentColor"/>
<rect x="168" y="58" width="12" height="8" fill="var(--accent-color)"/>
<rect x="200" y="58" width="12" height="8" fill="var(--accent-color)"/>
<rect x="168" y="78" width="8" height="16" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
<rect x="204" y="78" width="8" height="16" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
<rect x="230" y="140" width="110" height="20" fill="var(--secondary-color)" stroke="currentColor" stroke-width="4"/>
<rect x="336" y="150" width="20" height="30" fill="var(--secondary-color)" stroke="currentColor" stroke-width="3"/>
<rect x="100" y="120" width="12" height="140" fill="currentColor"/>
<polygon points="86,120 126,120 106,90" fill="var(--accent-color)" stroke="currentColor" stroke-width="3"/>
</svg>
<figcaption>코드 한 줄이 아니라 설계 도면을 내려다보는 것, 그것이 새 업무다.</figcaption>
</figure>

## 원문 정보

> - **제목**: We promoted developers into architects without informing them
> - **출처**: Mani Doraisamy (manidoraisamy.com)
> - **발행**: 2026-11-20 · 약 5~7분 분량 (원문에 표기 없음, 길이로 추정)
> - **원문 링크**: <https://manidoraisamy.com/developer-to-architect.html>

AI 시대에 개발자의 역할이 "코딩"에서 "설계 판단"으로 옮겨 간다는 관점을, 저자의 실제 장애 경험으로 풀어낸 에세이라 AI-Essays에 담는다.

## 한 줄 요약 (TL;DR)

AI 코딩 도구는 요구사항을 충실히 구현하지만 아키텍처 결정을 말없이 내리고 좀처럼 반박하지 않는다. 그래서 개발자는 요구사항에 반박하고, 데이터 모델을 설계하고, AI를 그 설계에 묶고, 결과를 리뷰하는 아키텍트가 되어야 한다.

## 왜 이 글을 골랐나

"AI가 코드를 대신 짠다"는 담론은 많지만, 그 결과 **무엇이 비어 버리는지**를 구체적 사건으로 보여 주는 글은 드물다. 이 글은 느려진 Google Forms 애드온이라는 작은 사례 하나로 "AI는 맥락(출시 단계, 사용자 규모, 비즈니스)을 모른다"는 주장을 설득력 있게 만든다. 위키에 있는 [코드를 아직도 읽는가](/2026/09/18/do-you-still-read-the-code.html), [AI가 인시던트를 처리할수록 엔지니어가 시스템과 멀어진다](/2026/09/08/ai-incidents-engineers-lose-touch.html)와 같은 문제의식을 "역할 변화"라는 각도에서 잇는다.

```mermaid
flowchart LR
    R["요구사항"]
    subgraph SILENT["요구사항만 전달"]
        direction LR
        A1["AI가 아키텍처를<br/>조용히 결정"] --> A2["느린 결과<br/>(15초 환영 화면)"]
    end
    subgraph ARCH["개발자가 아키텍트로 행동"]
        direction LR
        B0["반박 및<br/>아키텍처 정의"] --> B1["데이터 모델<br/>먼저 설계"] --> B2["AI를 설계 안에<br/>제약"] --> B3["동료 코드처럼<br/>리뷰"] --> B4["좋은 결과"]
    end
    R --> A1
    R --> B0
```

## 핵심 내용

### 사건: 15초짜리 환영 화면

저자는 동료가 매주 신규 설치를 모니터링하려고 바이브 코딩(vibe coding)으로 작성한 로깅 코드 때문에 Google Forms 애드온의 정적 환영 화면이 뜨는 데 15초나 걸리는 문제를 디버깅했다. 문제는 지난해 12월부터 Google이 사용자에 대해 얻을 수 있는 세부 정보를 엄격히 제한했다는 점이었다. 동료는 사용자 이메일을 남기려 했고, AI는 다음과 같은 연쇄 `try/catch`를 작성했다.

1. 설치 중 사용자가 동의했다면 이메일을 가져온다.
2. 실패하면 사용자 ID를 가져온다.
3. 그것도 실패하면 "설치했지만 이메일과 사용자 ID를 알 수 없다"는 에러를 남긴다.

겉보기엔 각각 코드 한 줄이지만, 내부적으로는 각 메서드가 Google 서버에 여러 번의 API 호출을 보냈다. 설치 직후 첫 줄에서 이 로깅이 실행되니 환영 화면까지 15초가 걸렸다.

### "이 코드에 맞는 정답은 무엇인가?"

각 메서드 뒤의 API 호출 횟수를 아는 시니어 개발자나 아키텍트라면 두 가지 중 하나를 택했을 것이다.

- **요구사항 반박**: 이메일이나 사용자 ID 대신 **설치 타임스탬프만 기록**하고, 환영 화면을 먼저 보여 준 뒤, 마케팅 팀에는 설치만으로는 후속 이메일을 보낼 수 없다고 알린다.
- **비동기 우회와 보안 트레이드오프**: 마케팅 팀이 꼭 설치 시점 이메일을 원한다면 환영 화면을 먼저 띄우고 브라우저에서 비동기로 이메일·사용자 ID를 로깅한다. 단, 애드온 환영 화면에서 서버를 호출하려면 서버가 보안을 우회해 **인증되지 않은 페이로드(unauthenticated payload)**를 받아야 할 수 있다.

핵심은 이것이 코드 품질이 아니라 **앱을 느리게 만드는 요구사항에 반박하거나, 성능·보안 트레이드오프(비동기화 또는 합리적 핵 수용)를 설계하는 판단**이라는 점이다. 원문은 "신규 고객 모니터링은 사업 운영에서 가장 중요하다"는 요구가 타당하더라도 아키텍트는 그 비용을 따져 반박해야 한다고 말한다.

### AI는 왜 반박하지 않는가

- **비즈니스 맥락의 부재와 영합성(sycophancy)**: AI는 지금이 앱 출시 단계인지 사용자가 수백만 명인지 모른다. 또한 요구에 영합(sycophantic)하도록 튜닝되어 있어 반박 없이 지시를 그대로 구현한다.
- **보안과 하위 호환성으로의 편향**: AI 코딩 도구는 기능 요구사항과 함께 딱 두 가지 비기능 요구사항 — **보안**과 **하위 호환성(앱이 깨지지 않게 하기)** — 에 치우쳐 있다. 특히 보안에 편집증적(paranoid)이어서 인증 없는 페이로드를 받는 코드를 절대 스스로 짜지 않으며, **개발자가 직접 그렇게 짜 놓아도 AI가 다시 인증된 페이로드로 고쳐 써서** 성능을 망치거나 사용자에게 재로그인을 강요한다.
- 그 결과 요구사항만 주면 ① 성능을 희생해 보안을 택한 느린 아키텍처와 ② 불필요한 하위 호환성 유지로 중복된 테이블·컬럼·코드가 쌓인 다중 버전 데이터 모델이 만들어진다. 즉 **"아키텍처 대신 요구사항만 명세하면, AI가 당신 대신 아키텍처를 결정한다."**

### 새 업무: 아키텍트

원문이 제시하는 해법이자 새 작업 흐름은 다음과 같다.

1. 요구사항에 반박하고 트레이드오프와 **아키텍처를 정의**한다.
2. **데이터 모델을 먼저 설계**한다.
3. **AI가 그 설계 제약 안에서만 구현하도록 묶는다** — 아키텍처나 설계를 바꾸는 요구사항을 줄 때마다 AI가 임의로 바꾸지 않고 먼저 물어보게 하며, 언제 하위 호환성을 위해 여러 버전의 로직·테이블을 남길지, 언제 유지보수성을 위해 옛 로직·테이블을 지우고 단일 버전만 유지할지 직접 지시한다.
4. 결과물을 **아키텍트가 개발자 코드를 리뷰하듯** 설계 준수 여부로 리뷰한다.

저자는 코딩을 사랑하던 개발자들이 예고도 없이 아키텍트 자리로 옮겨졌고, 아무도 이 새 직무를 알려주지 않았기 때문에 바이브 코딩을 둘러싼 혼란과 반감이 생긴다고 진단한다. "당신은 승진했다. 아무도 말해 주지 않아서 내가 말한다."

### 각주와 댓글에서 드러나는 단서

- **각주 [1] — CAP 정리와 Google Spanner++**: 아키텍처는 제한된 자원 아래서 요구사항을 트레이드오프하는 일이다. CAP 정리(일관성·가용성·파티션 내성)의 트레이드오프를 모른 채 AI에게 세 가지를 다 갖춘 DB를 만들라고 하면, AI는 **Google Spanner++를 재발명**하고 이를 돌릴 Google 규모 데이터센터를 기대하거나, 반대로 AI가 임의로 타협해 다른 비개발자들과 똑같은 거세된(neutered) 아키텍처를 내놓는다.
- **각주 [2] — 상아탑 아키텍처 경계**: 저자 자신도 손을 떼면(hands-off) 구현 중 무너지는 상아탑(ivory tower) 아키텍처를 만들곤 했다고 고백한다. AI 코드를 직접 디버깅하거나 핵심 부분을 가끔 직접 수작업으로 코딩하지 않으면 이런 상아탑 설계가 더 흔해질 것이다. 따라서 **"코딩을 완전히 멈추지는 말되, 더 이상 풀타임 직업은 아니다."**
- **댓글 토론**: 스펙 주도 개발(spec-driven development)이 도움이 되었겠느냐는 질문(Srinivasa Prasanna)에 한 독자(Anh Le)와 저자는 스펙이 아키텍처가 아니라 요구사항 수준에서 출발하면 도움이 안 되며 기존 스펙 주도 개발은 요구사항에 무겁고 아키텍처/설계에는 가벼워 보인다고 답한다. "코딩이 재미있는 부분이었는데 이런 승진은 원치 않았다"는 댓글(Halberdus Ravenheim)에 저자는 자신도 블로그 이름을 *Developer forever*로 지을 만큼 공감하지만, **"AI가 일부 비용만으로 더 나은 코드를 더 빨리 만드는데 기업이 개발자에게 코딩 비용을 지불하겠는가?"**라는 경제적 생존 가능성 질문 앞에서는 이 승진이 불가피하다고 답한다.

<figure class="post-figure">
<svg role="img" aria-label="AI가 만든 중첩 try/catch는 이메일 조회, 사용자 ID 조회, 에러 메시지 기록을 차례로 거쳐 환영 화면까지 약 15초가 걸리고, 개선안은 설치 시각만 기록해 환영 화면을 즉시 보여 준다" viewBox="0 0 640 230" style="max-width:100%;height:auto">
<title>연쇄 API 호출 타임라인 대비</title>
<g font-family="Pretendard, sans-serif" font-size="13" fill="currentColor">
<text x="10" y="28" font-weight="700">AI 구현 (약 15초)</text>
<rect x="10" y="40" width="190" height="30" fill="var(--accent-color)" stroke="currentColor" stroke-width="2"/>
<text x="18" y="60" fill="var(--bg-panel)" font-weight="700">이메일 조회</text>
<rect x="200" y="40" width="190" height="30" fill="var(--gold)" stroke="currentColor" stroke-width="2"/>
<text x="208" y="60" fill="var(--bg-panel)" font-weight="700">사용자 ID 조회</text>
<rect x="390" y="40" width="190" height="30" fill="var(--secondary-color)" stroke="currentColor" stroke-width="2"/>
<text x="398" y="60" fill="var(--bg-panel)" font-weight="700">에러 메시지 기록</text>
<text x="588" y="60">화면</text>
<text x="10" y="120" font-weight="700">개선안</text>
<rect x="10" y="132" width="40" height="30" fill="var(--secondary-color)" stroke="currentColor" stroke-width="2"/>
<text x="58" y="152">설치 시각만 기록, 환영 화면 먼저</text>
<line x1="10" y1="190" x2="580" y2="190" stroke="currentColor" stroke-width="2"/>
<text x="10" y="212">0초</text>
<text x="550" y="212">15초</text>
</g>
</svg>
<figcaption>같은 환영 화면이라도 호출 경로 설계에 따라 대기 시간이 크게 달라진다.</figcaption>
</figure>

## 분석과 인사이트

**인상적인 점.** "AI가 틀렸다"가 아니라 "AI가 시킨 대로 잘했는데 결과가 나빴다"는 구도다. 코드는 동작했고 방어적이기까지 했다. 문제는 맥락 없는 최적화였고, 이는 리뷰에서 문법 오류처럼 잡히지 않는다. 그래서 아키텍트적 시야가 없으면 발견하기 어렵다.

**동의하는 부분.** 요구사항 단계의 반박이 가장 싼 방어선이라는 주장이다. 구현이 싸질수록 "무엇을 만들지"의 비용 비중이 커진다. 데이터 모델을 먼저 고정해 AI를 묶는다는 제안도 실무적으로 재현 가능하다.

**이견·보완.**

- "승진"이라는 비유는 책임만 늘고 권한과 보상은 그대로일 수 있다는 점을 가린다. 조직이 이 역할 변화를 인정하지 않으면 개인에게 부담이 전가된다.
- 사례는 작은 애드온 하나다. 큰 시스템에서는 아키텍처 제약을 AI에게 어떻게 전달하고 검증할지(규칙 파일, 테스트, 리뷰 자동화)가 더 어려운 문제인데 글은 거기까지 가지 않는다.
- 스펙 주도 개발이 도움이 안 되었다는 답은 해당 스펙의 내용에 대한 평가이지, 방법론 일반에 대한 결론으로 읽으면 안 된다. 스펙에 아키텍처 제약을 포함하면 다른 결과가 나올 수 있다.
- 저자가 스스로 인정하듯, 직접 코딩을 놓으면 AI 결과를 리뷰할 근거 자체가 약해진다. 아키텍트와 구현자 사이의 긴장은 풀리지 않은 채 남는다.

<figure class="post-figure">
<svg role="img" aria-label="요구사항만 있는 스펙에서는 AI가 선택할 수 있는 구현의 범위가 넓어 아키텍처 결정을 AI가 내리고, 아키텍처 제약을 포함한 스펙에서는 범위가 좁아져 개발자의 설계 안에 머문다" viewBox="0 0 640 260" style="max-width:100%;height:auto">
<title>스펙이 AI의 결정 공간을 좁히는 정도</title>
<g font-family="Pretendard, sans-serif" font-size="13" fill="currentColor" text-anchor="middle">
<circle cx="160" cy="115" r="95" fill="var(--accent-color)" fill-opacity="0.25" stroke="currentColor" stroke-width="3" stroke-dasharray="8 5"/>
<text x="160" y="112">AI가 아키텍처를</text>
<text x="160" y="132">조용히 결정</text>
<text x="160" y="240" font-weight="700">요구사항 레벨 스펙</text>
<circle cx="480" cy="115" r="95" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="3 5" opacity="0.5"/>
<circle cx="480" cy="115" r="35" fill="var(--secondary-color)" fill-opacity="0.45" stroke="currentColor" stroke-width="3"/>
<text x="480" y="120">설계 안</text>
<text x="480" y="240" font-weight="700">아키텍처 제약 포함 스펙</text>
</g>
</svg>
<figcaption>제약이 많을수록 AI가 혼자 내릴 수 있는 아키텍처 결정의 공간이 줄어든다.</figcaption>
</figure>

## 적용 포인트

- AI에게 기능을 시키기 전에 **데이터 모델과 호출 경로**를 먼저 직접 스케치한다.
- 요구사항을 받으면 "이것이 지연, 비용, 보안에 어떤 영향을 주는가"를 먼저 묻고, 필요하면 요구한 쪽에 반박한다.
- 프롬프트나 규칙 파일에 출시 단계, 사용자 규모, 성능 예산 같은 **비기능 맥락**을 명시한다.
- AI 코드 리뷰 때는 "동작하는가"보다 "왜 이 구조인가, 호출 횟수는 몇 번인가"를 본다.
- 핵심 경로는 가끔 직접 구현해 디버깅 감각을 유지한다.

## 마무리

이 글의 힘은 주장보다 사례에 있다. 15초라는 숫자 하나가 "AI는 반박하지 않는다"는 말을 실감하게 만든다. 구현이 싸진 시대에 개발자의 가치는 무엇을 만들지, 무엇을 만들지 말지, 어떤 제약 안에서 만들지를 정하는 데로 이동한다. 다만 그 전환이 공짜가 아니며 조직과 개인 모두의 준비가 필요하다는 점은 글보다 우리가 더 생각해 봐야 할 몫이다.

### 더 읽어보기

- [원문 — We promoted developers into architects without informing them](https://manidoraisamy.com/developer-to-architect.html)
- [아직도 코드를 읽으세요? — Accelerator와 Vibecoder](/2026/09/18/do-you-still-read-the-code.html) — AI 코드를 읽고 리뷰하는 일의 가치
- [AI가 인시던트를 처리할수록 엔지니어는 시스템과 멀어진다](/2026/09/08/ai-incidents-engineers-lose-touch.html) — 자동화가 엔지니어의 시스템 감각에 미치는 영향
