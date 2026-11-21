---
layout: post
title: "curl을 Rust로 다시 쓰면 curl이 되는가 — Daniel Stenberg의 'Actual curl rewrites in rust'"
date: 2026-11-19
categories: [Articles, AI-Essays]
tags: [articles, ai, coding-agent, rust, open-source, rewrite, memory-safety, maintenance]
published: true
excerpt: "curl 메인테이너 Daniel Stenberg의 블로그 글 'Actual curl rewrites in rust'(2026-11-17)를 분석한다. AI 에이전트로 curl을 Rust로 옮긴 두 프로젝트가 등장한 상황에서, 코드를 한 번 쓰는 일은 문제가 아니었다는 것, curl은 '시간의 결과물'이라는 것, 그리고 메모리 안전 언어였다면 아마 막을 수 있었을 취약점은 17.3%뿐이었다는 주장을 정리하고 그 함의를 짚는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-labelledby="acr-hd-title" aria-label="위쪽 점선 상자는 에이전트의 재작성이다. C 185k줄 상자에서 로봇 모양의 에이전트를 거쳐 약 3주 만에 Rust 340k줄 상자로 화살표가 이어지고, 그 아래에 '시작 시점의 curl을 옮긴, 멈춘 사본'이라고 적혀 있다. 가운데에 '같은 3주 동안'이라는 말을 두고, 아래쪽 강조 상자는 원본 curl이다. 사용자, 기여자, 메인테이너 세 사람이 curl로 이어지고, 그 아래 눈금이 촘촘히 쌓이며 앞으로 뻗는 타임라인에 '+300 커밋, 약 200 버그픽스, 취약점 수정'과 '하루 평균 약 11커밋, 지금도 전진'이 적혀 있다." viewBox="0 0 320 416" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="acr-hd-title">스냅샷 복제와 살아 있는 프로젝트 — 복제는 시점, curl은 궤적</title>
<defs>
<marker id="acr-hd-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<text x="160" y="24" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">복제는 시점, curl은 궤적</text>
<rect x="14" y="38" width="292" height="126" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="160" y="60" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">① 에이전트 재작성 — 한 시점의 사본</text>
<rect x="28" y="72" width="84" height="56" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
<text x="70" y="96" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">C</text>
<text x="70" y="118" text-anchor="middle" font-size="12" fill="currentColor">185k줄</text>
<line x1="160" y1="72" x2="160" y2="80" stroke="var(--accent-color)" stroke-width="2"/>
<circle cx="160" cy="70" r="2.5" fill="var(--accent-color)"/>
<rect x="144" y="80" width="32" height="22" rx="5" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
<circle cx="153" cy="91" r="3" fill="var(--accent-color)"/>
<circle cx="167" cy="91" r="3" fill="var(--accent-color)"/>
<line x1="116" y1="114" x2="194" y2="114" stroke="var(--accent-color)" stroke-width="2.5" marker-end="url(#acr-hd-arrow)"/>
<text x="156" y="132" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">약 3주</text>
<rect x="208" y="72" width="84" height="56" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="250" y="96" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">Rust</text>
<text x="250" y="118" text-anchor="middle" font-size="12" fill="currentColor">340k줄</text>
<text x="160" y="153" text-anchor="middle" font-size="12" fill="var(--text-light)">시작 시점의 curl을 옮긴, 멈춘 사본</text>
<text x="160" y="184" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">같은 3주 동안</text>
<rect x="14" y="194" width="292" height="210" rx="6" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2.5"/>
<text x="160" y="216" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">② 원본 curl — 살아 있는 프로젝트</text>
<circle cx="60" cy="236" r="7" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.8"/><path d="M48 260 Q60 238 72 260" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="60" y="278" text-anchor="middle" font-size="12" fill="currentColor">사용자</text>
<circle cx="160" cy="236" r="7" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.8"/><path d="M148 260 Q160 238 172 260" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="160" y="278" text-anchor="middle" font-size="12" fill="currentColor">기여자</text>
<circle cx="260" cy="236" r="7" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.8"/><path d="M248 260 Q260 238 272 260" fill="none" stroke="currentColor" stroke-width="1.8"/><text x="260" y="278" text-anchor="middle" font-size="12" fill="currentColor">메인테이너</text>
<g stroke="var(--text-light)" stroke-width="1.2" stroke-dasharray="3 3">
<line x1="76" y1="284" x2="126" y2="302"/><line x1="160" y1="284" x2="160" y2="298"/><line x1="244" y1="284" x2="194" y2="302"/>
</g>
<rect x="118" y="300" width="84" height="28" rx="14" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="160" y="319" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">curl</text>
<line x1="28" y1="348" x2="282" y2="348" stroke="currentColor" stroke-width="2" marker-end="url(#acr-hd-arrow)"/>
<g stroke="var(--gold)" stroke-width="2"><line x1="36" y1="341" x2="36" y2="355"/><line x1="48" y1="341" x2="48" y2="355"/><line x1="60" y1="341" x2="60" y2="355"/><line x1="72" y1="341" x2="72" y2="355"/><line x1="84" y1="341" x2="84" y2="355"/><line x1="96" y1="341" x2="96" y2="355"/><line x1="108" y1="341" x2="108" y2="355"/><line x1="120" y1="341" x2="120" y2="355"/><line x1="132" y1="341" x2="132" y2="355"/><line x1="144" y1="341" x2="144" y2="355"/><line x1="156" y1="341" x2="156" y2="355"/><line x1="168" y1="341" x2="168" y2="355"/><line x1="180" y1="341" x2="180" y2="355"/><line x1="192" y1="341" x2="192" y2="355"/><line x1="204" y1="341" x2="204" y2="355"/><line x1="216" y1="341" x2="216" y2="355"/><line x1="228" y1="341" x2="228" y2="355"/><line x1="240" y1="341" x2="240" y2="355"/><line x1="252" y1="341" x2="252" y2="355"/><line x1="264" y1="341" x2="264" y2="355"/><line x1="276" y1="341" x2="276" y2="355"/></g>
<text x="160" y="374" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">+300 커밋 · ~200 버그픽스 · 취약점 수정</text>
<text x="160" y="394" text-anchor="middle" font-size="12" fill="var(--text-light)">하루 평균 약 11커밋, 지금도 전진</text>
</svg>
<figcaption>에이전트가 한 시점의 curl을 Rust로 옮기는 동안, 원본 curl은 사용자·기여자·메인테이너의 손을 거치며 계속 커밋을 쌓아 나간다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Actual curl rewrites in rust
> - **출처**: Daniel Stenberg, *daniel.haxx.se* 블로그 ([daniel.haxx.se](https://daniel.haxx.se/blog/))
> - **발행**: 2026-11-17 · 약 3분 분량(짧은 블로그 글, 분량은 본문 길이로 추정)
> - **원문 링크**: <https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/>
> - **커뮤니티 토론**: Hacker News — <https://news.ycombinator.com/item?id=50525713>

curl의 창시자이자 수석 메인테이너가 "AI로 curl을 Rust로 다시 썼다"는 프로젝트들을 보고 쓴 짧은 소회다. 기술 구현보다 **"소프트웨어란 무엇이 만드는가"에 대한 관점**이 핵심이라 AI-Essays에 담는다.

> **읽은 범위 메모**: 원문 본문 전체를 읽었다. 본문에 삽입된 이미지 두 장("A joke from years ago", "A know-it-all person's comment from years ago"라는 캡션)은 이미지라서 내용을 확인하지 못했다. 본문이 "8,600 USD"의 근거로 링크한 외부 페이지는 열어보지 않았으며, 아래 금액은 원문이 옮긴 주장 그대로다. Hacker News 토론은 링크만 남기고 내용은 정리하지 않았다. 블로그 댓글 중 금액 관련 지적 하나는 아래 urlx·kov/curl 소개에 참고로 옮겼다.

## 한 줄 요약 (TL;DR)

에이전트가 몇 주 만에 curl을 Rust로 옮길 수 있었던 건 curl의 코드·문서·수천 개의 테스트가 **완벽한 명세** 역할을 했기 때문이다. 그러나 curl을 curl로 만드는 것은 특정 시점의 코드가 아니라 **매일 이어지는 수정과 그것을 떠받치는 커뮤니티**이고, 메모리 안전 언어였다면 아마 피했을 취약점은 2026년 들어 지금까지 17.3%에 불과하다. Stenberg는 그래서 어떤 언어로든 **재작성(rewrite)보다 끝없는 다듬기**를 믿는다고 말한다.

## 왜 이 글을 골랐나

"코드가 공짜가 된 시대에 소프트웨어의 가치는 어디에 남는가"는 이 위키의 Articles가 계속 붙잡고 있는 질문이다. [성당, 시장, 그리고 윈체스터 미스터리 하우스](/2026/06/22/cathedral-bazaar-winchester-mystery-house.html)는 누구나 거대한 자작 도구를 지을 수 있게 된 상황이 오픈소스 시장에 던지는 문제를 다뤘다. 이 글은 그 반대편, 즉 **수십 년 된 오픈소스 프로젝트의 메인테이너가 '복제당하는' 쪽에서** 같은 질문에 답한다.

또 하나의 연결고리는 Rust다. 바로 얼마 전 정리한 [Rust가 개발자로서의 나를 바꾼 방식](/2026/11/17/how-rust-changed-me.html)이 "Rust를 쓰면 무엇이 좋아지는가"를 보여 줬다면, 이 글은 "Rust로 바꾸면 무엇이 **안** 바뀌는가"를 숫자로 보여 준다. 언어의 장점과 재작성의 가치를 따로 떼어 생각하게 만든다는 점에서 함께 읽을 만하다.

글 전체의 논리 흐름을 한눈에 보면 다음과 같다.

```mermaid
flowchart TB
    A["① AI 에이전트가 curl을 Rust로 재작성<br/>C 185k줄 → Rust 340k줄, 약 3주"]
    B["② 가능했던 이유 = 완벽한 명세<br/>학습 데이터 · 문서 · API 사용처 · 수천 개 테스트"]
    C["③ 같은 3주, 원본 curl은 계속 전진<br/>300+ 커밋 · 약 200 버그픽스 · 취약점 수정"]
    D["④ 가치는 코드가 아니라<br/>시간 · 커뮤니티 · API/ABI 안정성"]
    E["⑤ 언어 효과는 제한적<br/>취약점 81개 중 14개 (17.3%)"]
    F["⑥ 결론: 재작성 대신<br/>끝없는 다듬기 · 반복 · 리팩터링"]
    A -->|"왜 가능했나"| B
    B -->|"하지만 그 사이"| C
    C -->|"그러므로"| D
    D -->|"언어를 바꾸면?"| E
    E -->|"그래서"| F
```

## 핵심 내용

### 오랜 농담이 현실이 되다

curl 팀은 오래전부터 "curl을 Rust로 다시 쓰라"는 요청과 질문을 반복해서 받아 왔다. 대개는 농담이었지만 진지한 경우도 있었다. Stenberg는 AI의 시대가 되면서 "누군가 그게 가능하다는 걸 증명해 주기만 기다리면 됐는데, 이제 더 기다릴 필요가 없어진 것 같다"고 적는다.

올가을 두 개의 프로젝트가 등장했다.

- **[urlx](https://github.com/jonwiggins/urlx)** — 몇 달 전 등장. 메모리 안전한, 처음부터 새로 만든(from-scratch) curl·libcurl 재구현을 표방한다.
- **[curl, rewritten in Rust](https://github.com/kov/curl)** — 11월에 등장. curl과 libcurl을 Rust로 재작성했다고 하며, Stenberg의 표현으로는 "헷갈리게도 다른 이름조차 쓰지 않는다". 이 프로젝트는 작업에 **8,600달러**를 썼다고 주장한다(원문 댓글에서는 이것이 API 비용 환산 추정치라는 지적도 있다).

### 코드를 한 번 쓰는 것은 문제가 아니었다

에이전트 여러 개가 몇 주 만에 이걸 해냈다는 건 흥미롭다고 인정하면서도, Stenberg는 소프트웨어에서 **코드를 한 번 작성하는 일은 예나 지금이나 큰일이 아니었다**고 말한다. 그리고 이번 재작성이 가능했던 이유를 짚는다.

- 세상의 모든 AI가 수년간 curl 코드로 학습했다.
- curl은 문서화가 매우 잘 되어 있다.
- curl API를 쓰는 오픈소스 애플리케이션이 수백 개 있다.
- 구현을 검증할 테스트 케이스가 수천 개 있다.

즉, C 코드가 그대로 있고, AI는 그것을 Rust로 옮긴 뒤 테스트가 통과할 때까지 다듬기만 하면 됐다는 것이다.

### curl은 시간의 결과물이다

curl이 지금의 curl이 된 것은 수많은 결정, 오랜 시간, 많은 사용자, "바다 같은" 피드백, 그리고 수많은 반복 덕분이다. 특정한 한 시점의 curl을 재현하는 건 분명 가능하다. Stenberg의 말을 빌리면 그게 가능한 이유는 **"우리가 그 프로젝트를 위한 완벽한 명세를 만들어 두었기 때문"**이다.

### 이미 뒤처져 있다

이 단락이 글의 중심이다. Stenberg가 직접 세어 본 바에 따르면 에이전트들은 C 코드 **185,000줄을 Rust 코드 340,000줄로** 바꿨다. 그 3주 남짓한 기간 동안 원본 curl 프로젝트에서는

- **300개 이상의 커밋**이 머지되었고,
- 그중 **200개가 조금 넘는 버그 수정**이 있었으며,
- 몇 개의 **취약점**도 고쳤다.

이 200개의 버그 수정은 어느 Rust 재작성본에도 없다. 그리고 앞으로 한 달이면 또 200개쯤 고치고 아마 취약점도 몇 개 더 고칠 것이다. "이 클론들이 따라올 수 있을까?"

Stenberg는 끊임없이 고치고, 개선하고, 확장하는 일이 소프트웨어 프로젝트를 **살아 있게** 하고, 사용자에게 매력적으로 만들고, 대안과 경쟁할 수 있게 한다고 말한다. 그리고 그 수정과 가끔의 새 기능은 사용자·기여자·메인테이너로 이루어진 **작동하는 커뮤니티**에서 나오며, 이는 소스 코드나 구현 언어를 훨씬 넘어서는 것이다.

그래서 curl의 경쟁 대안을 만들기 어려운 진짜 이유는 언어가 아니라 **개발 속도, 개발 팀, 그리고 커뮤니티**다. curl만이 수십 년에 걸친 **ABI·API 안정성**을 자랑할 수 있고, 그것을 오랜 시간 잘 해낼 수 있음을 증명해 왔다. 오늘 튀어나온 대안도 그렇게 할 수 있을지 모르지만, "그건 몇십 년 뒤에야 알 수 있다".

<figure class="post-figure">
<svg role="img" aria-labelledby="acr-tl-title" aria-label="같은 기간을 위에서 아래로 흐르는 두 개의 세로 타임라인으로 비교한다. 왼쪽 Rust 재작성본은 시작 시점의 C 185k줄 스냅샷에서 출발해 에이전트 번역과 테스트 통과까지의 반복을 거쳐 3주 후 Rust 340k줄이 되고, 그 뒤로는 원본의 수정이 반영되지 않은 점선으로 이어진다. 오른쪽 원본 curl은 커밋 점이 끊임없이 쌓이며, 3주 동안 300개 이상의 커밋, 약 200개의 버그 수정, 취약점 수정이 있었고, 그 다음 한 달에도 또 약 200개의 버그 수정과 더 많은 취약점 수정, 하루 평균 약 11커밋이 이어진다. 맨 아래에서 두 줄 사이의 간극은 원본에만 있는 수정이며 시간이 갈수록 벌어진다." viewBox="0 0 320 524" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="acr-tl-title">같은 3주, 벌어지는 간극 — Rust 재작성본과 원본 curl의 타임라인</title>
<defs>
<marker id="acr-tl-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">같은 3주, 벌어지는 간극</text>
<text x="90" y="48" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">Rust 재작성본</text>
<text x="234" y="48" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">원본 curl</text>
<g stroke="var(--text-light)" stroke-width="1" stroke-dasharray="4 4">
<line x1="14" y1="76" x2="306" y2="76"/><line x1="14" y1="286" x2="306" y2="286"/><line x1="14" y1="440" x2="306" y2="440"/>
</g>
<g font-size="12" fill="var(--text-light)">
<text x="14" y="70">시작</text><text x="14" y="280">3주 후</text><text x="14" y="434">한 달 뒤</text>
</g>
<line x1="180" y1="118" x2="180" y2="482" stroke="currentColor" stroke-width="2"/>
<g fill="var(--gold)"><circle cx="180" cy="130" r="3"/><circle cx="180" cy="142" r="3"/><circle cx="180" cy="154" r="3"/><circle cx="180" cy="166" r="3"/><circle cx="180" cy="178" r="3"/><circle cx="180" cy="190" r="3"/><circle cx="180" cy="202" r="3"/><circle cx="180" cy="214" r="3"/><circle cx="180" cy="226" r="3"/><circle cx="180" cy="238" r="3"/><circle cx="180" cy="250" r="3"/><circle cx="180" cy="262" r="3"/><circle cx="180" cy="274" r="3"/><circle cx="180" cy="286" r="3"/><circle cx="180" cy="298" r="3"/><circle cx="180" cy="310" r="3"/><circle cx="180" cy="322" r="3"/><circle cx="180" cy="334" r="3"/><circle cx="180" cy="346" r="3"/><circle cx="180" cy="358" r="3"/><circle cx="180" cy="370" r="3"/><circle cx="180" cy="382" r="3"/><circle cx="180" cy="394" r="3"/><circle cx="180" cy="406" r="3"/><circle cx="180" cy="418" r="3"/><circle cx="180" cy="430" r="3"/><circle cx="180" cy="442" r="3"/><circle cx="180" cy="454" r="3"/><circle cx="180" cy="466" r="3"/><circle cx="180" cy="478" r="3"/></g>
<rect x="24" y="84" width="132" height="34" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
<text x="90" y="106" text-anchor="middle" font-size="12" fill="currentColor">C 185k줄 스냅샷</text>
<rect x="168" y="84" width="132" height="34" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="234" y="106" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">원본 curl (C)</text>
<line x1="90" y1="122" x2="90" y2="282" stroke="var(--accent-color)" stroke-width="2.5" marker-end="url(#acr-tl-arrow)"/>
<rect x="34" y="174" width="112" height="46" rx="4" fill="var(--bg-panel)"/>
<text x="90" y="193" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">에이전트 번역</text>
<text x="90" y="211" text-anchor="middle" font-size="12" fill="currentColor">테스트 통과까지</text>
<g font-size="12" fill="currentColor">
<text x="192" y="160" font-weight="700">+300 커밋</text>
<text x="192" y="184">~200 버그픽스</text>
<text x="192" y="208">취약점 수정</text>
</g>
<rect x="24" y="294" width="132" height="34" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="90" y="316" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">Rust 340k줄</text>
<line x1="90" y1="330" x2="90" y2="482" stroke="var(--text-light)" stroke-width="2" stroke-dasharray="4 4"/>
<rect x="34" y="364" width="112" height="46" rx="4" fill="var(--bg-panel)"/>
<text x="90" y="383" text-anchor="middle" font-size="12" fill="currentColor">원본의 수정은</text>
<text x="90" y="401" text-anchor="middle" font-size="12" fill="currentColor">반영되지 않음</text>
<g font-size="12" fill="currentColor">
<text x="192" y="370">또 ~200 버그픽스</text>
<text x="192" y="394">더 많은 취약점 수정</text>
<text x="192" y="418" fill="var(--text-light)">하루 평균 약 11커밋</text>
</g>
<line x1="100" y1="462" x2="170" y2="462" stroke="var(--accent-color)" stroke-width="2" marker-start="url(#acr-tl-arrow)" marker-end="url(#acr-tl-arrow)"/>
<text x="160" y="498" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">간극 = 원본에만 있는 수정</text>
<text x="160" y="516" text-anchor="middle" font-size="12" fill="var(--text-light)">시간이 갈수록 벌어진다</text>
</svg>
<figcaption>재작성본은 시작 시점의 curl을 번역한 순간 멈추고, 원본은 같은 3주와 그 다음 한 달에도 수정을 계속 쌓는다. 따라가지 않는 한 간극은 커질 뿐이다.</figcaption>
</figure>

### C — 그리고 숫자

"같은 말을 반복하는 것 같지만"이라며 Stenberg는 숫자를 꺼낸다. 2026년 들어 curl에서 확인된 취약점 **81개** 중, Rust 같은 메모리 안전 언어를 썼다면 아마 피할 수 있었을 실수로 생긴 것은 **14개**, 즉 **17.3%**다. 따라서 curl의 Rust 구현이었다 해도 **67개의 취약점은 여전히** 있었을 것이라는 계산이다.

<figure class="post-figure">
<svg role="img" aria-labelledby="acr-vg-title" aria-label="2026년 curl에서 확인된 취약점 81개를 9칸씩 9줄의 격자로 나타냈다. 한 칸이 취약점 하나다. 맨 앞 14칸만 강조색으로 채워져 있는데, 메모리 안전 언어였다면 피했을 실수로 생긴 14개, 즉 17.3%다. 나머지 67칸은 빈 칸으로, 언어와 무관하게 남는 취약점이다. 맨 아래에 'Rust 구현이었어도 67개는 그대로'라고 적혀 있다." viewBox="0 0 320 444" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="acr-vg-title">2026년 curl 취약점 81개 중 메모리 안전 언어로 피할 수 있었을 14개</title>
<text x="160" y="24" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">2026년 curl 취약점 81개</text>
<text x="160" y="44" text-anchor="middle" font-size="12" fill="var(--text-light)">한 칸 = 취약점 1개</text>
<rect x="36" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="64" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="92" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="120" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="148" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="176" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="204" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="232" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="260" y="58" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/>
<rect x="36" y="86" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="64" y="86" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="92" y="86" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="120" y="86" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="148" y="86" width="24" height="24" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1.5"/><rect x="176" y="86" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="86" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="86" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="86" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="114" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="142" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="170" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="198" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="226" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="254" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="64" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="92" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="120" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="148" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="176" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="204" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="232" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/><rect x="260" y="282" width="24" height="24" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<rect x="36" y="322" width="16" height="16" rx="3" fill="var(--accent-color)"/>
<text x="60" y="335" font-size="13" font-weight="700" fill="currentColor">14개 · 17.3%</text>
<text x="60" y="353" font-size="12" fill="currentColor">메모리 안전 언어였다면 피했을 실수</text>
<rect x="36" y="368" width="16" height="16" rx="3" fill="var(--bg-light)" stroke="var(--text-light)" stroke-width="1.2"/>
<text x="60" y="381" font-size="13" font-weight="700" fill="currentColor">67개</text>
<text x="60" y="399" font-size="12" fill="currentColor">언어와 무관하게 남는 취약점</text>
<text x="160" y="430" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)">Rust 구현이었어도 67개는 그대로</text>
</svg>
<figcaption>81개 중 메모리 안전 언어로 피할 수 있었을 것은 14개(17.3%)뿐이다. 나머지 67개는 언어를 바꿔도 남는다.</figcaption>
</figure>

### 재작성은 없다

이 단락은 단 두 문장이다. "나는 어떤 언어로든 재작성을 믿지 않는다. 나는 끝없는 다듬기, 반복, 리팩터링을 믿는다."

### 그 재작성들에 대해

Stenberg는 두 재작성 프로젝트의 사람들과 연락한 적이 없고, 사람들이 링크를 보내 줘서 알게 되었을 뿐이며, 두 개가 있다면 아직 못 본 것도 더 있을 거라고 말한다. 이 프로젝트들이 개념 증명(proof of concept) 이상이 될지는 모르겠다고 하면서, 선택지를 담담하게 늘어놓는다. curl의 커밋을 따라가며 그때그때 Rust로 옮길 수도 있다("우리는 하루 평균 약 11개 커밋밖에 안 한다"), 버그 리포트를 무시할 수도 있다, 아예 다른 방향으로 갈 수도 있다. 그리고 "어떤 결정을 하든 행운을 빈다"고 덧붙인다.

### 어떻게 느끼느냐고?

여러 사람이 이 질문을 했다고 한다. Stenberg는 "모방은 평범함이 위대함에 바칠 수 있는 가장 진심 어린 아첨이다(Imitation is the sincerest form of flattery that mediocrity can pay to greatness)"라는 문구를 인용한 뒤, 자신의 감정을 이렇게 정리한다. 재미있고, 조금 어리둥절하고, 흥미롭다. 그리고 묻는다. "그들은 거기에 돈과 노력을 쓴 건가?"

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다.

### "완벽한 명세"라는 말이 이 글의 가장 날카로운 통찰이다

Stenberg는 재작성을 깎아내리는 투로 말하지만, 그 안에 에이전트 작업에 대한 아주 정확한 관찰이 들어 있다. **에이전트는 오라클(정답 판정기)이 있는 곳에서 강하다.** 기존 C 구현, 상세한 문서, 수백 개의 실사용 예, 수천 개의 테스트가 있으면 "번역 후 테스트 통과까지 반복"이라는 루프가 닫힌다. 이건 curl을 폄하하는 말이 아니라 오히려 curl 팀이 수십 년간 쌓은 테스트·문서가 **그대로 재사용 가능한 자산**이었다는 증거다.

실무적으로 뒤집어 보면 이렇다. 내 시스템을 에이전트가 안전하게 리팩터링하거나 이관하길 원한다면, 먼저 투자해야 할 것은 코드가 아니라 **명세로서의 테스트와 문서**다. curl을 옮길 수 있었던 조건은 곧 "에이전트에게 맡겨도 되는 코드베이스"의 조건이다.

### 번역은 스냅샷을 복제할 뿐, 궤적은 복제하지 못한다

"이미 뒤처져 있다" 단락은 소프트웨어를 **시점(snapshot)**이 아니라 **궤적(trajectory)**으로 봐야 한다는 주장이다. "소프트웨어 엔지니어링은 시간에 걸쳐 적분된 프로그래밍"이라는 관점(책 *Software Engineering at Google*)과 정확히 맞닿는다. 그 책의 공동 편저자 Titus Winters 이야기는 [Titus Winters 인터뷰 정리](/2026/10/30/software-engineering-at-google-titus-winters.html)에 있다. 코드를 한 번 쓰는 비용이 0에 가까워져도, 시간 축 위의 비용 — 버그 리포트를 받고, 판단하고, 하위 호환성을 지키며 고치는 일 — 은 줄지 않는다.

다만 Stenberg의 반문에는 반론 여지도 있다. "하루 11개 커밋을 따라 번역할 수 있다"는 그의 농담 섞인 선택지는, 사실 에이전트가 **가장 잘하는 종류의 일**이다. 커밋 단위 번역은 작고, 원본 diff와 테스트라는 오라클이 붙어 있다. 그래서 내 생각에 진짜 장벽은 커밋을 따라가는 능력이 아니라 그 다음 단계다. **원본이 없는 새 버그 리포트를 누가 판단하는가, ABI를 깨지 않겠다는 약속을 누가 수십 년간 지키는가, 사용자가 왜 원본 대신 이걸 믿어야 하는가.** 번역본이 원본을 따라가는 동안에는 영원히 원본의 그림자이고, 독립하는 순간부터는 커뮤니티 없이 홀로 궤적을 만들어야 한다.

### 185,000줄 → 340,000줄이라는 숫자가 말하는 것

원문은 이 숫자를 지나가듯 언급하지만, 나는 이게 꽤 중요하다고 본다. 같은 기능을 표현하는 코드가 약 1.8배가 되었다. 언어 차이로 줄 수가 늘어나는 건 자연스러울 수 있지만, 에이전트가 생성한 큰 코드베이스는 이후 유지보수에서 사람에게도 에이전트에게도 비용이 된다([리팩터링의 경제적 이점](/2026/08/03/refactoring-economic-benefit.html)이 보여 주듯, 코드 품질이 곧 에이전트 비용이다). "재작성 비용 8,600달러"는 시작 비용일 뿐이고, **340,000줄을 계속 살아 있게 하는 비용**은 그 영수증에 들어 있지 않다.

### 17.3%는 "작다"인가 "크다"인가

메모리 안전성 숫자는 이 글에서 가장 논쟁적인 부분이다. Stenberg의 논지는 "언어를 바꿔도 취약점의 대부분(67개)은 남는다"는 것이고, 이는 "Rust로 다시 쓰면 안전해진다"는 단순한 주장에 대한 좋은 반박이다. 취약점의 대다수는 프로토콜 해석, 로직, 상태 처리처럼 언어가 아니라 **도메인의 복잡성**에서 나온다고 보는 게 자연스럽다(원문은 나머지 67개의 유형을 분류하지 않는다).

하지만 반대로 읽을 수도 있다. 81개 중 14개는 한 해에 한 프로젝트에서 나온 **한 계열의 버그 전체**이고, 메모리 안전성 버그는 대개 심각도가 높은 편이다. 그러니 이 숫자는 "Rust는 의미 없다"가 아니라 **"Rust는 특정 버그 계열을 제거하지만, 재작성의 모든 비용을 정당화하기엔 부족할 수 있다"**로 읽는 것이 정확하다고 본다. [Rust 소유권](/2026/01/05/rust-ownership.html)이 컴파일 타임에 막아 주는 것은 분명 실재하는 가치이고, 그 가치를 얻는 방법이 "전면 재작성"이어야 하느냐는 별개의 질문이다. 참고로 이건 원문 밖의 맥락인데, curl은 과거 Rust로 작성된 HTTP 라이브러리 hyper를 백엔드로 실험적으로 지원했다가 결국 제거한 바 있다([dropping hyper](https://daniel.haxx.se/blog/2024/12/21/dropping-hyper/), 2024-12). 사용자 수요도 기여자도 없어 유지 비용이 더 크다는 판단이었다. Stenberg의 "재작성 반대"가 Rust 자체에 대한 거부감이라기보다 **유지 비용의 관점에서 판단해 온 경험**과 이어진다는 점을 보여 주는 대목이다.

### 동의하는 것과 아쉬운 것

동의하는 지점은 분명하다. "재작성 대신 끝없는 다듬기"는 [코드가 나빠지는 데에는 바닥이 없다](/2026/09/08/no-limit-to-how-bad-code-can-get.html)에서 다룬 "파산(리셋) 없는 기술 부채" 관점과도 통한다. 큰 재작성은 대부분 원본의 축적된 수정을 잃는 쪽으로 끝난다.

아쉬운 점은 마지막 인용구의 톤이다. "평범함이 위대함에 바치는 아첨"이라는 문구는 통쾌하지만, 재작성 시도를 "돈과 노력의 낭비"로만 보는 건 절반의 그림이다. 이런 실험은 "기존 테스트 스위트가 있으면 에이전트가 수십만 줄 규모의 언어 이관을 몇 주에 해낼 수 있다"는 **능력의 측정값**으로서 의미가 있다. curl에는 쓸모없을지 몰라도, 테스트는 탄탄한데 메인테이너가 사라진 레거시 시스템에는 같은 기법이 현실적인 선택지가 될 수 있다. 같은 이름("curl")을 그대로 쓴 점은 사용자 혼란과 신뢰 문제라는 점에서 Stenberg의 불편함이 충분히 이해된다.

## 적용 포인트

- **"한 번 쓰는 비용"과 "계속 살아 있게 하는 비용"을 분리해서 견적하라.** 에이전트로 이관·재작성을 검토할 때, 초기 생성 비용보다 이후 버그 수정·보안 패치·호환성 유지 비용을 먼저 따져 본다.
- **테스트와 문서를 '명세 자산'으로 다뤄라.** 에이전트에게 맡길 수 있는 범위는 오라클의 품질에 비례한다. curl이 옮겨질 수 있었던 이유가 곧 내 코드베이스가 갖춰야 할 조건이다.
- **언어 전환의 효과를 데이터로 추정하라.** "Rust로 바꾸면 안전해진다" 대신, 내 프로젝트의 과거 취약점·장애 중 몇 퍼센트가 메모리 안전성 계열이었는지 Stenberg처럼 세어 보고 판단한다.
- **재작성보다 점진적 개선을 기본값으로.** 전면 재작성이 꼭 필요하다면 원본의 변경 흐름(커밋·버그 리포트)을 어떻게 따라갈지, 언제 독립할지 계획을 먼저 세운다.
- **포크·재구현을 고를 때는 코드가 아니라 궤적을 보라.** 의존성을 선택할 때 기능 목록보다 커밋 빈도, 메인테이너 수, API/ABI 안정성 이력을 확인한다.

## 마무리

에이전트가 수십만 줄의 C를 몇 주 만에 Rust로 옮기는 시대에, Stenberg의 답은 단순하다. 그건 가능했다, 왜냐하면 우리가 완벽한 명세를 만들어 두었으니까. 그러나 curl은 코드가 아니라 시간이고, 그 시간은 지금도 하루 열한 개씩 커밋으로 쌓이고 있다. 코드를 쓰는 비용이 0으로 수렴할수록 소프트웨어의 가치는 **누가, 얼마나 오래, 얼마나 꾸준히 그것을 돌보는가**로 옮겨 간다. 그리고 언어를 바꾸는 것은 그 가치의 일부만 건드릴 뿐이다.

### 더 읽어보기

- [원문 — Actual curl rewrites in rust (Daniel Stenberg)](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/)
- [Hacker News 토론 — Actual Curl Rewrites in Rust](https://news.ycombinator.com/item?id=50525713)
- [Rust가 개발자로서의 나를 바꾼 방식](/2026/11/17/how-rust-changed-me.html) — Rust가 바꿔 주는 것; 이 글은 Rust로 바꿔도 안 바뀌는 것
- [성당, 시장, 그리고 윈체스터 미스터리 하우스](/2026/06/22/cathedral-bazaar-winchester-mystery-house.html) — 코드가 공짜가 된 시대의 오픈소스, 복제하는 쪽의 시선
- [구글의 소프트웨어 엔지니어링과 CS 교육 — Titus Winters 인터뷰](/2026/10/30/software-engineering-at-google-titus-winters.html) — 구글 규모의 대규모 리팩터링과 하위 호환성의 무게
- [리팩터링의 경제적 이점](/2026/08/03/refactoring-economic-benefit.html) — 에이전트가 만든 큰 코드베이스가 비용이 되는 이유
- [코드가 나빠지는 데에는 바닥이 없다](/2026/09/08/no-limit-to-how-bad-code-can-get.html) — 리셋 없는 기술 부채, 재작성의 환상
- [SQLite 창시자 Richard Hipp 인터뷰](/2026/06/19/sqlite-richard-hipp-interview.html) — 또 하나의 수십 년짜리 오픈소스와 테스트 문화
- [Rust 소유권(Ownership) 시스템 이해하기](/2026/01/05/rust-ownership.html) — 메모리 안전성이 실제로 막아 주는 버그 계열
- [Rust Essential Curriculum](/2026/01/02/rust-essential-curriculum.html) — Rust를 체계적으로 익히는 시리즈
