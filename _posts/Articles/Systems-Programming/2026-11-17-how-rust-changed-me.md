---
layout: post
title: "Rust가 개발자로서의 나를 바꾼 방식 — enum, 디스패치, 소유권, 아레나가 남긴 사고 습관"
date: 2026-11-17
categories: [Articles, Systems-Programming]
tags: [articles, rust, python, type-driven-development, enum, ownership, arena, performance]
published: true
excerpt: "Martijn Faassen이 Secret Weblog에 쓴 'How Rust Changed Me As A Developer'(GeekNews 소개)를 분석한다. Rust를 6년 넘게 쓴 Python 출신 개발자가 합 타입, 정적 디스패치, 타입 주도 개발, 매크로, 소유권, 아레나 패턴, 성능 감각에서 무엇을 다시 배웠는지 정리하고, 다른 언어를 쓰는 개발자에게 주는 함의를 짚는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-labelledby="rcm-hd-title" aria-label="위쪽 점선 상자는 Python의 동적 세계로, 런타임 마법(pickle·Pydantic)과 여럿이 붙잡는 공유 가변 참조가 적혀 있다. 'Rust 6년 이상'이라는 화살표를 따라 내려가면 머릿속 도구 상자가 있고, 그 안에 enum, 디스패치, 타입, 매크로, 소유권, 아레나, 성능의 질이라는 일곱 개의 도구가 채워져 있다. 맨 아래에는 '기능이 아니라 사고 습관이 남는다'라고 적혀 있다." viewBox="0 0 320 396" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="rcm-hd-title">Python의 동적 세계에서 Rust로 — 머릿속 도구 상자가 채워진다</title>
<defs>
<marker id="rcm-hd-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<text x="160" y="24" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">언어가 사고를 바꾼다</text>
<rect x="20" y="38" width="280" height="86" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="160" y="60" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">Python — 동적 세계</text>
<text x="160" y="84" text-anchor="middle" font-size="12" fill="currentColor">런타임 마법: pickle · Pydantic</text>
<text x="160" y="106" text-anchor="middle" font-size="12" fill="currentColor">여럿이 붙잡는 공유 가변 참조</text>
<line x1="160" y1="130" x2="160" y2="166" stroke="var(--accent-color)" stroke-width="2.5" marker-end="url(#rcm-hd-arrow)"/>
<text x="172" y="153" font-size="12" font-weight="700" fill="var(--accent-color)">Rust 6년+</text>
<rect x="120" y="176" width="80" height="22" rx="8" fill="none" stroke="currentColor" stroke-width="2"/>
<rect x="30" y="196" width="260" height="152" rx="6" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2.5"/>
<text x="160" y="220" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">머릿속 도구 상자</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="42" y="232" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="80" y="251">enum</text>
<rect x="122" y="232" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="160" y="251">디스패치</text>
<rect x="202" y="232" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="240" y="251">타입</text>
<rect x="42" y="268" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="80" y="287">매크로</text>
<rect x="122" y="268" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="160" y="287">소유권</text>
<rect x="202" y="268" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="240" y="287">아레나</text>
<rect x="105" y="304" width="110" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/><text x="160" y="323">성능의 질</text>
</g>
<text x="160" y="378" text-anchor="middle" font-size="12" fill="var(--text-light)">기능이 아니라 사고 습관이 남는다</text>
</svg>
<figcaption>Python의 런타임 마법과 공유 참조에서 출발해, Rust를 오래 쓰며 언어 밖으로도 들고 나갈 수 있는 일곱 가지 사고 도구가 쌓였다.</figcaption>
</figure>

## 원문 정보

> - **제목**: How Rust Changed Me As A Developer
> - **출처**: Martijn Faassen, Secret Weblog ([blog.startifact.com](https://blog.startifact.com/))
> - **발행**: 2026-11-16 · 8개 본문 섹션 + 결론·각주로 된 장문 에세이
> - **원문 링크**: <https://blog.startifact.com/posts/how-rust-changed-me/>
> - **소개·토론**: [GeekNews — Rust가 개발자로서의 나를 바꾼 방식](https://news.hada.io/topic?id=37313) (Hacker News 토론 일부 소개 포함)

1990년대 말 C++에서 Python으로 넘어가 오랫동안 Python 생태계에서 활동한 저자가, Rust를 6년 넘게(그중 4년 이상은 업무로) 쓰며 바뀐 사고방식을 회고한다. 문법 소개가 아니라 "언어가 설계 감각을 어떻게 바꾸는가"를 다루는 글이라 Systems-Programming 갈래에 담는다. 이 포스트는 GeekNews에서 처음 접했지만 GeekNews 요약이 아니라 **원문을 기준으로** 정리했다.

## 한 줄 요약 (TL;DR)

Rust가 저자에게 준 것은 "빠른 언어"가 아니라 **새 사고 도구들**이다. 합 타입(enum)으로 닫힌 변형을 모델링하고, 디스패치 방식과 비용의 관계를 의식하고, 타입으로 설계를 다듬고, 소유권 제약을 아키텍처 개선의 압력으로 받아들이고, 아레나 패턴으로 순환 구조를 풀고, 성능이 "양"이 아니라 "질"을 바꾼다는 것을 체득했다. 어려움의 본질은 새로 배우는 것보다 **기존 습관을 버리는 데** 있다.

## 왜 이 글을 골랐나

이 위키의 [Rust-Essential 커리큘럼](/2026/01/02/rust-essential-curriculum.html)은 소유권, enum, 제네릭, 스마트 포인터를 하나씩 "기능"으로 배운다. 그런데 기능을 다 배운 뒤에도 남는 질문이 있다. **이 기능들이 모여서 내 코드를, 그리고 다른 언어로 쓰는 내 코드를 어떻게 바꾸는가?** 이 글은 그 질문에 대한 장기 사용자의 답이다.

특히 이 글이 좋은 이유는 저자가 **Python 출신**이라는 점이다. 이 위키의 독자 상당수도 Python으로 일하며 Rust를 공부한다. pickle과 Pydantic 같은 런타임 마법에 익숙한 사람이 Rust에서 무엇을 잃고 무엇을 얻었는지, 같은 출발점에서 읽을 수 있다.

```mermaid
flowchart TB
    S["출발점<br/>Python 출신 · Rust 6년+"] --> T1["① 합 타입 (enum)<br/>닫힌 변형을 가볍게 모델링"]
    T1 --> T2["② 디스패치 감각<br/>방식과 성능 비용의 관계"]
    T2 --> T3["③ 타입 주도 개발<br/>타입이 설계를 다듬는다"]
    T3 --> T4["④ 컴파일 타임 매크로<br/>런타임 마법 대신 derive"]
    T4 --> T5["⑤ 소유권과 아키텍처<br/>마찰이 결합도를 낮춘다"]
    T5 --> T6["⑥ 아레나 패턴<br/>참조 대신 인덱스"]
    T6 --> T7["⑦ 성능의 질<br/>새 아키텍처가 가능해진다"]
    T7 --> C["결론<br/>어려움의 정체는 습관 버리기"]
    C --> R["만들 수 있는 것의 범위 확장"]
```

## 핵심 내용

원문은 서론, 8개의 본문 섹션, 결론으로 이루어지며 각 섹션 끝에 굵은 글씨로 "Rust가 나에게 준 것"을 한 줄씩 정리한다. 그 구조를 따라간다.

### 서론 — 낯선 언어일수록 사람을 더 바꾼다

저자는 프로그래밍 언어가 개발자의 사고를 형성하며, **익숙하지 않은 언어일수록 더 크게 바꾼다**고 전제한다. 여기서 다룰 개념들은 Rust만의 것은 아니지만, Rust가 그 개념들을 선명하게 드러내 주었다는 것이 출발점이다.

### 1. "enum은 그동안 어디 있었나" — 합 타입

구조체는 필드들을 독립적으로 묶는 **곱 타입(product type)**이다. 이름과 성을 가진 사람 구조체의 가능한 값은 각 필드 값 조합의 곱이다. 반면 enum은 "이것 **또는** 저것"을 표현하는 **합 타입(sum type)**이며, 각 변형이 자기 데이터를 지닌다. 코드는 `match`로 모든 변형을 다뤄야 하고, 컴파일러가 이를 강제한다.

저자는 합 타입이 `null`을 대신하는 **선택성**(`Option`)과 성공/실패를 나누는 **에러**(`Result`)를 깔끔하게 모델링한다는 점을 강조하며, 합 타입이 없는 언어가 이제는 "빈약하게(impoverished)" 느껴진다고 말한다. (기초는 위키의 [Rust 구조체, 열거형, 패턴 매칭](/2026/01/06/rust-structs-enums-pattern-matching.html) 참고.)

### 2. enum과 추상화 — 인터페이스의 가벼운 대안

객체지향에서는 여러 변형을 **인터페이스 + 동적 디스패치**로 다룬다. 이 방식은 나중에 누구나 새 구현을 추가할 수 있는 **열린 확장**을 허용하지만, 성능 비용이 있고 인터페이스를 미리 설계해야 한다.

반면 한 도메인 안에서 **닫힌 변형 집합**만 필요하다면 enum이 더 적은 의례(ceremony)로 같은 일을 하고, 정적으로 검사된다. 새 변형을 추가하면 컴파일러가 손봐야 할 모든 `match`를 짚어 준다. enum에도 메서드를 붙일 수 있으니 추상화를 포기하는 것도 아니다. 저자의 정리는 "일상적으로 쓸 수 있는 단순한 추상화 도구가 머릿속 도구 상자에 생겼다"는 것이다.

아래는 이 대비를 보이기 위해 이 포스트에서 직접 만든 예시다(원문 코드 아님).

```rust
// 닫힌 변형 집합: 결제 수단은 이 셋뿐이라고 도메인이 정한다
enum Payment {
    Card { last4: String },
    BankTransfer { bank_code: u16 },
    Cash,
}

impl Payment {
    fn fee(&self, amount: u64) -> u64 {
        // 변형을 하나 추가하면 이 match가 컴파일 에러로 알려 준다
        match self {
            Payment::Card { .. } => amount * 3 / 100,
            Payment::BankTransfer { .. } => 500,
            Payment::Cash => 0,
        }
    }
}
```

<figure class="post-figure">
<svg role="img" aria-labelledby="rcm-dd-title" aria-label="같은 결제 수단 문제를 두 방식으로 세로로 비교한다. 위쪽 ① 인터페이스와 동적 디스패치: Payment 인터페이스 아래에 Card, Bank, Cash 구현과 점선의 '새 구현' 상자가 매달려 있고, 새 구현은 누구나 추가할 수 있는 열린 확장이지만 호출마다 런타임 vtable 조회 비용이 있고 인터페이스를 미리 설계해야 한다. 아래쪽 ② enum과 match: Card, Bank, Cash 세 변형만 담은 닫힌 enum 상자가 있고, 새 변형을 추가하면 컴파일러가 손봐야 할 match를 빠짐없이 짚어 준다. 정적으로 검사되고 의례가 적으며 enum에도 메서드를 붙일 수 있다." viewBox="0 0 320 552" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="rcm-dd-title">인터페이스 + 동적 디스패치 대 enum + match — 새 변형을 추가하면 생기는 일</title>
<defs>
<marker id="rcm-dd-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<rect x="10" y="10" width="300" height="234" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
<text x="160" y="34" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">① 인터페이스 + 동적 디스패치</text>
<rect x="80" y="46" width="160" height="28" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="2"/>
<text x="160" y="65" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">인터페이스 Payment</text>
<g stroke="currentColor" stroke-width="1.5" fill="none">
<line x1="160" y1="74" x2="50" y2="100"/><line x1="160" y1="74" x2="120" y2="100"/><line x1="160" y1="74" x2="190" y2="100"/>
<line x1="160" y1="74" x2="260" y2="100" stroke="var(--accent-color)" stroke-dasharray="4 3"/>
</g>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="18" y="100" width="64" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="50" y="119">Card</text>
<rect x="88" y="100" width="64" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="120" y="119">Bank</text>
<rect x="158" y="100" width="64" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="190" y="119">Cash</text>
<rect x="228" y="100" width="64" height="28" rx="4" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="4 3"/><text x="260" y="119" fill="var(--accent-color)" font-weight="700">+ 새 구현</text>
</g>
<g font-size="12" fill="currentColor">
<text x="24" y="156">• 새 구현: 누구나 추가 (열린 확장)</text>
<text x="24" y="180">• 호출: 런타임 vtable 조회 비용</text>
<text x="24" y="204">• 인터페이스를 미리 설계해야 함</text>
</g>
<text x="160" y="230" text-anchor="middle" font-size="12" fill="var(--text-light)">외부 플러그인처럼 열린 확장이 필요할 때</text>
<rect x="10" y="258" width="300" height="284" rx="6" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="160" y="282" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">② enum + match</text>
<rect x="30" y="294" width="260" height="72" rx="5" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.5"/>
<text x="160" y="313" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">enum Payment — 닫힌 집합</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="44" y="326" width="72" height="28" rx="4" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8"/><text x="80" y="345">Card</text>
<rect x="124" y="326" width="72" height="28" rx="4" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8"/><text x="160" y="345">Bank</text>
<rect x="204" y="326" width="72" height="28" rx="4" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8"/><text x="240" y="345">Cash</text>
</g>
<line x1="160" y1="386" x2="160" y2="370" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#rcm-dd-arrow)"/>
<rect x="105" y="388" width="110" height="28" rx="4" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="4 3"/>
<text x="160" y="407" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">+ 새 변형</text>
<text x="222" y="407" font-size="12" fill="currentColor">추가하면</text>
<line x1="160" y1="418" x2="160" y2="434" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#rcm-dd-arrow)"/>
<rect x="30" y="438" width="260" height="48" rx="5" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="2"/>
<text x="160" y="458" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">컴파일러가 손봐야 할 match를</text>
<text x="160" y="477" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">빠짐없이 짚어 준다</text>
<g font-size="12" fill="currentColor">
<text x="24" y="510">• 정적 검사 · 적은 의례(ceremony)</text>
<text x="24" y="530">• enum에도 메서드(fee)를 붙일 수 있음</text>
</g>
</svg>
<figcaption>열린 확장이 필요하면 인터페이스, 도메인 안의 닫힌 변형 집합이면 enum — 새 변형을 넣을 때 고칠 곳을 컴파일러가 알려 준다.</figcaption>
</figure>

### 3. 디스패치의 종류 — 그리고 성능과의 연결

Rust에는 세 가지 디스패치가 공존한다.

- **동적 디스패치**: 명시적으로 요청할 때만(`dyn Trait`) 쓴다.
- **조건 디스패치**: `if`/`else`, 그리고 enum에 대한 더 강력한 `match`.
- **정적 디스패치**: 제네릭 코드는 구체 타입마다 따로 컴파일된다. 고양이만 담는 그룹은 컴파일 시점에 "고양이만 있다"가 확정되므로, 원소마다 런타임 검사 없이 고양이 코드를 직접 호출한다. 고양이가 아닌 연산은 컴파일러가 거부한다.

저자는 이를 통해 **디스패치 방식과 성능의 관계**를 이해하게 되었다고 정리한다. (제네릭과 트레이트의 기초는 [Rust 제네릭, 트레이트, 라이프타임](/2026/01/08/rust-generics-traits-lifetimes.html) 참고.)

### 4. 타입 주도 개발 — 타입도 테스트·문서처럼 설계를 다듬는다

C++에서 Python으로 옮겨 동적 타이핑의 가치를 누리던 저자는, 시간이 지나며 점점 타입으로 돌아왔다. 핵심 비유는 이렇다. 테스트와 문서에는 버그를 잡고 사용법을 알려 주는 **명백한 이점**이 있지만, **쓰는 행위 자체가 아키텍처를 다듬는다는 미묘한 이점**도 있다. 타입도 똑같다. 도메인을 타입(특히 enum)으로 모델링하면 설계가 "맞물려 돌아가게" 되고, "parse, don't validate" 접근도 자연스러워진다.

중요한 단서는 이것이 **사전 대규모 설계(big design up front)가 아니라는 점**이다. 저자는 배우는 만큼 테스트·문서·타입을 계속 고쳐 가는 반복적 방식이라고 강조한다. Rust 덕분에 타입 주도 개발을 온전히 받아들이게 되었다는 것이 이 섹션의 결론이다. 테스트가 설계를 이끈다는 같은 결의 이야기는 [TDD By Example](/2026/06/19/tdd-by-example.html)과 [Rust로 하는 TDD](/2026/01/11/rust-tdd.html)에서 볼 수 있다.

### 5. 가장 큰 놀라움 — 런타임 마법 대신 컴파일 타임 매크로

Python에서는 pickle이 임의의 객체를 런타임에 들여다보며 직렬화하고, Pydantic은 런타임 타입 정보로 JSON 변환을 한다. Rust에는 그런 런타임 리플렉션이 없다. 대신 **매크로**가 있다.

- `serde`: 구조체에 `#[derive(Serialize, Deserialize)]`를 붙이면 직렬화 코드가 **컴파일 타임에 생성**되고, 컴파일러가 그것까지 최적화한다.
- `clap`: 구조체에 `#[derive(Parser)]`와 doc comment를 달면 도움말까지 포함한 타입 있는 CLI가 정의된다.

저자는 경고도 덧붙인다. 매크로는 동적 introspection보다 읽기 어려우므로, 애플리케이션 코드 곳곳이 아니라 **프레임워크 안에** 두는 게 맞다. 이 섹션의 수확은 "새로운 종류의 프레임워크 패턴"이다.

### 6. 소유권과 아키텍처 — 마찰이 결합도를 낮춘다

소유권은 GC 없이 메모리 누수를 막고, 공유 데이터의 안전하지 않은 변경(특히 병렬 코드에서)을 막는다. 그 대가로 Python에서 흔한 패턴 — 여러 곳이 같은 객체를 붙잡고 변경하는 공유 가변 참조, 부모와 자식을 서로 가리키는 노드 구조 — 는 Rust에서 그대로는 컴파일되지 않는다.

저자의 관찰은 이 마찰이 결과적으로 **아키텍처를 개선한다**는 것이다. 변경(mutation)과 사용(use)을 분리하도록 밀려나면, 코드 사이의 숨은 "뒷구멍(backchannel)"이 줄고 결합도가 낮아진다. 국소적인 코드는 더 읽기 어려워질 수 있지만, 코드베이스 전체의 데이터 흐름은 깔끔해지는 경향이 있다. (소유권 기초는 [Rust 소유권 시스템 이해하기](/2026/01/05/rust-ownership.html), Python 쪽 공유 참조 모델은 [Python 메모리 구조와 객체 모델](/2025/10/19/python-memory-structure-and-object-model.html) 참고.)

<figure class="post-figure">
<svg role="img" aria-labelledby="rcm-own-title" aria-label="두 구조를 위아래로 대비한다. 위쪽 ① Python식 객체 그래프: 모듈 A, B, C가 모두 화살표로 하나의 공유 가변 객체를 붙잡고 있고, 모듈 A와 C 사이에는 점선으로 숨은 뒷구멍이 이어져 있으며, 그 아래 부모와 자식이 서로를 가리키는 순환 참조가 있다. 아래쪽 ② Rust식 데이터 흐름: 단일 소유자가 가진 데이터에서 변경 지점(&mut)으로, 다시 사용 지점(&)으로 한 방향으로만 흐른다. 뒷구멍이 줄어 결합도가 낮아지지만 국소 가독성은 대가로 치른다." viewBox="0 0 320 500" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="rcm-own-title">공유 가변 객체 그래프 대 단일 소유자의 한 방향 데이터 흐름</title>
<defs>
<marker id="rcm-own-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker>
<marker id="rcm-own-arrow-ac" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<rect x="10" y="10" width="300" height="236" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
<text x="160" y="32" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">① Python식 객체 그래프</text>
<path d="M88 80 Q160 44 232 80" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="4 3"/>
<text x="160" y="52" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">숨은 뒷구멍</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="24" y="72" width="64" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="56" y="91">모듈 A</text>
<rect x="128" y="72" width="64" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="160" y="91">모듈 B</text>
<rect x="232" y="72" width="64" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="264" y="91">모듈 C</text>
</g>
<g stroke="currentColor" stroke-width="1.5">
<line x1="56" y1="100" x2="122" y2="128" marker-end="url(#rcm-own-arrow)"/>
<line x1="160" y1="100" x2="160" y2="126" marker-end="url(#rcm-own-arrow)"/>
<line x1="264" y1="100" x2="198" y2="128" marker-end="url(#rcm-own-arrow)"/>
</g>
<rect x="95" y="132" width="130" height="32" rx="4" fill="var(--gold-soft)" stroke="var(--gold)" stroke-width="2"/>
<text x="160" y="153" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">공유 가변 객체</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="54" y="180" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="92" y="199">부모</text>
<rect x="190" y="180" width="76" height="28" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="228" y="199">자식</text>
</g>
<g stroke="currentColor" stroke-width="1.5">
<line x1="134" y1="188" x2="184" y2="188" marker-end="url(#rcm-own-arrow)"/>
<line x1="186" y1="201" x2="136" y2="201" marker-end="url(#rcm-own-arrow)"/>
</g>
<text x="160" y="232" text-anchor="middle" font-size="12" fill="currentColor">서로 가리키는 순환 참조</text>
<rect x="10" y="260" width="300" height="230" rx="6" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="160" y="284" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">② Rust식 데이터 흐름</text>
<rect x="50" y="296" width="220" height="30" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.5"/>
<text x="160" y="316" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">데이터 — 단일 소유자</text>
<line x1="160" y1="328" x2="160" y2="344" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#rcm-own-arrow-ac)"/>
<rect x="50" y="348" width="220" height="30" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
<text x="160" y="368" text-anchor="middle" font-size="12" fill="currentColor">변경 지점 (&amp;mut)</text>
<line x1="160" y1="380" x2="160" y2="396" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#rcm-own-arrow-ac)"/>
<rect x="50" y="400" width="220" height="30" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
<text x="160" y="420" text-anchor="middle" font-size="12" fill="currentColor">사용 지점 (&amp;)</text>
<g font-size="12" fill="currentColor">
<text x="24" y="454">• 한 방향 흐름 · 뒷구멍이 줄어듦</text>
<text x="24" y="476">• 결합도 ↓ (국소 가독성은 대가)</text>
</g>
</svg>
<figcaption>여럿이 같은 객체를 붙잡고 바꾸던 구조를, 소유권은 변경과 사용이 분리된 한 방향 흐름으로 밀어낸다.</figcaption>
</figure>

### 7. 어디에나 아레나 패턴

이 섹션은 저자 자신의 이야기다. Rust XML 트리 라이브러리를 고르던 저자는, 가장 나은 라이브러리는 트리가 불변이고 가변 트리를 지원하는 다수는 부모 참조가 없다는 문제에 부딪혔고, 결국 자체 라이브러리 **Xot**을 만들었다.

부모 참조는 순환 소유를 만들어 Rust에서 다루기 까다롭다. 참조 카운팅(`Rc`)으로 풀 수도 있지만 장황하고 느리며, 순환 때문에 메모리가 샐 수도 있다. 해법은 **노드를 배열에 담고, 참조 대신 인덱스를 쓰는 것**, 곧 **아레나 패턴**이다. 저자가 꼽는 이점은 다음과 같다.

- 캐시 친화적인 순회
- 빠른 할당
- 공유 데이터의 인터닝(interning)
- 내용 전체가 하나의 소유자·하나의 수명을 공유하므로 인덱스로 표현한 순환 참조도 안전하다

아래도 이해를 돕기 위한 이 포스트의 예시다(원문·Xot 코드 아님).

```rust
// 아레나: 모든 노드는 Vec 하나가 소유하고, 관계는 인덱스로 표현한다
#[derive(Clone, Copy)]
struct NodeId(usize);

struct Node {
    name: String,
    parent: Option<NodeId>, // 부모 "참조"가 그냥 숫자라 소유권 순환이 없다
    children: Vec<NodeId>,
}

struct Tree {
    nodes: Vec<Node>, // 유일한 소유자
}

impl Tree {
    fn add_child(&mut self, parent: NodeId, name: &str) -> NodeId {
        let id = NodeId(self.nodes.len());
        self.nodes.push(Node { name: name.into(), parent: Some(parent), children: vec![] });
        self.nodes[parent.0].children.push(id);
        id
    }
}
```

<figure class="post-figure">
<svg role="img" aria-labelledby="rcm-ar-title" aria-label="아레나 패턴을 세 단으로 쌓았다. 맨 위 ① 논리적 트리: root 아래에 a와 b, a 아래에 c가 있고 부모와 자식이 양방향 화살표로 이어져 있다. 가운데 ② 실제 메모리: Vec&lt;Node&gt; 하나의 연속된 슬롯 0부터 3에 root, a, b, c가 나란히 놓이고, 각 슬롯의 p(부모)와 c(자식) 필드는 인덱스 숫자다. 예를 들어 슬롯 1의 a는 부모가 0, 자식이 3이다. Vec이 유일한 소유자로 수명이 하나이며 연속 메모리라 순회가 캐시 친화적이다. 맨 아래 ③ 대안인 Rc로 엮은 순환: 부모 Rc와 자식 Rc가 서로를 강하게 참조해 참조 수가 0이 되지 않아 누수될 수 있고, 장황하고 느리다." viewBox="0 0 320 608" width="360" font-family="var(--font-body)" xmlns="http://www.w3.org/2000/svg">
<title id="rcm-ar-title">아레나 패턴 — 논리적 트리, Vec 슬롯과 인덱스, 그리고 Rc 순환 대안</title>
<defs>
<marker id="rcm-ar-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker>
<marker id="rcm-ar-arrow-ac" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<rect x="10" y="10" width="300" height="196" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
<text x="160" y="32" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">① 논리적 트리</text>
<g stroke="currentColor" stroke-width="1.5">
<line x1="146" y1="72" x2="104" y2="106" marker-start="url(#rcm-ar-arrow)" marker-end="url(#rcm-ar-arrow)"/>
<line x1="174" y1="72" x2="216" y2="106" marker-start="url(#rcm-ar-arrow)" marker-end="url(#rcm-ar-arrow)"/>
<line x1="90" y1="140" x2="90" y2="162" marker-start="url(#rcm-ar-arrow)" marker-end="url(#rcm-ar-arrow)"/>
</g>
<g font-size="12" text-anchor="middle" fill="currentColor">
<circle cx="160" cy="58" r="18" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/><text x="160" y="62">root</text>
<circle cx="90" cy="120" r="18" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="90" y="124">a</text>
<circle cx="230" cy="120" r="18" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="230" y="124">b</text>
<circle cx="90" cy="180" r="18" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="90" y="184">c</text>
</g>
<text x="210" y="178" text-anchor="middle" font-size="12" fill="var(--text-light)">부모 ↔ 자식</text>
<rect x="10" y="220" width="300" height="228" rx="6" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="160" y="242" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">② 실제 메모리: Vec&lt;Node&gt; 하나</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="20" y="254" width="70" height="92" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/>
<rect x="90" y="254" width="70" height="92" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/>
<rect x="160" y="254" width="70" height="92" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/>
<rect x="230" y="254" width="70" height="92" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8"/>
<g font-weight="700" fill="var(--accent-color)"><text x="55" y="272">[0]</text><text x="125" y="272">[1]</text><text x="195" y="272">[2]</text><text x="265" y="272">[3]</text></g>
<text x="55" y="292">root</text><text x="125" y="292">a</text><text x="195" y="292">b</text><text x="265" y="292">c</text>
<text x="55" y="312">p: –</text><text x="125" y="312">p: 0</text><text x="195" y="312">p: 0</text><text x="265" y="312">p: 1</text>
<text x="55" y="332">c: 1,2</text><text x="125" y="332">c: 3</text><text x="195" y="332">c: –</text><text x="265" y="332">c: –</text>
</g>
<path d="M125 348 Q90 380 58 350" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="4 3" marker-end="url(#rcm-ar-arrow-ac)"/>
<text x="140" y="384" font-size="12" fill="var(--accent-color)">parent = 0 (그냥 숫자)</text>
<g font-size="12" fill="currentColor">
<text x="24" y="412">• 유일한 소유자 = Vec · 수명은 하나</text>
<text x="24" y="434">• 연속 메모리 → 캐시 친화 순회</text>
</g>
<rect x="10" y="462" width="300" height="136" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="160" y="486" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">③ 대안: Rc로 엮은 순환</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="40" y="500" width="90" height="32" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="85" y="521">부모 (Rc)</text>
<rect x="190" y="500" width="90" height="32" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/><text x="235" y="521">자식 (Rc)</text>
</g>
<g stroke="var(--accent-color)" stroke-width="1.8">
<line x1="134" y1="509" x2="184" y2="509" marker-end="url(#rcm-ar-arrow-ac)"/>
<line x1="186" y1="523" x2="136" y2="523" marker-end="url(#rcm-ar-arrow-ac)"/>
</g>
<text x="160" y="558" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">참조 수가 0이 안 됨 → 누수 가능</text>
<text x="160" y="582" text-anchor="middle" font-size="12" fill="currentColor">장황하고 느리다</text>
</svg>
<figcaption>관계를 참조 대신 인덱스로 적으면 소유자는 Vec 하나뿐이라 순환이 생겨도 안전하다 — Rc로 엮은 순환은 그렇지 않다.</figcaption>
</figure>

### 8. 성능에는 그 자체의 질이 있다

Rust는 참조 카운팅이나 동적 디스패치 같은 비용을 **눈에 보이게** 만들고, 그 비용을 피할 수 있는 지점도 보여 준다(저자는 제네릭 복잡도가 극심한 예로 Tower 미들웨어를 든다). 저자는 "섣부른 최적화" 경구의 아이러니 — 원래 Knuth의 해당 문장은 효율을 위해 `goto`를 옹호하는 맥락이었다 — 를 짚으며, Rust는 트레이드오프에 대한 **새로운 판단력**을 기르게 한다고 말한다. 그리고 많은 경우 **평범하고 읽기 쉬운 Rust가 이미 CPU 친화적**이다.

더 중요한 주장은 성능이 단순한 "양"이 아니라는 것이다. 아주 빠른 코드는 **이전에는 고려하지 않던 아키텍처를 가능하게** 한다. 저자의 실험 프로젝트 **Colchis**는 대량의 JSON을 메모리에 올려 두고 인덱스로 접근하는데, Rust 이전에는 시도할 생각조차 하지 않았을 방식이라고 한다. 결론은 "더 적은 자원으로 컴퓨터가 더 많은 일을 하게 만들 수 있고, 그것이 새로운 기회를 연다"이다.

### 결론 — 어려움의 정체는 "버리기"

저자는 Rust를 배운 언어 중 가장 어려운 축이면서 자신을 가장 많이 바꾼 언어로 꼽는다. 다만 enum, 선언적 타입 주도 프레임워크, 도구 체계 같은 부분은 다른 언어보다 어렵지 않고 오히려 일을 단순하게 만든다. 진짜 어려움은 **기존 습관을 버리고 새 습관을 들이는 것**, 그리고 필요할 때 꺼내 쓰는 고급 Rust의 층에 있다. 그의 한 줄 결론은 Rust가 "expands the reach of what I can build", 곧 만들 수 있는 것의 범위를 넓혀 준다는 것이다.

AI에 대해서도 짧게 언급한다. AI는 소프트웨어의 트레이드오프를 **이동시킬 뿐 없애지 않으며**, 많은 맥락에서 Rust 경험과 AI를 결합하면 AI 단독보다 나은 결과를 낸다고 본다. 각주에서는 AI가 쓴 코드도 그 언어를 이해하는 사람이 읽을 때 이득이 있다는 점, AI의 "이해"는 논쟁적이라는 점, AI가 사전 대규모 설계를 되살리고 있지만 자신은 여전히 회의적이라는 점을 덧붙인다.

### GeekNews에 소개된 토론에서

[GeekNews 소개 글](https://news.hada.io/topic?id=37313)은 Hacker News 토론의 일부를 함께 옮겨 두었다. 눈에 띄는 갈래만 추리면 다음과 같다(원문 저자의 주장이 아니라 댓글 의견이다).

- 진지한 프로젝트로 **다른 계열의 언어**(Lisp, Prolog, Verilog 등)를 배워 보라거나, Advent of Code로 여러 언어를 시도해 보라는 권유.
- 실패 처리(`Option`/`Result`)를 기억이 아니라 **타입이 강제하게** 만드는 점을 높이 사고, 서로 다른 ID 타입을 newtype으로 분리하라는 제안.
- Rust enum이 태그와 태그드 유니언을 한 덩어리로 묶는 반면 Zig는 이를 분리한다는 지적과, 명시적 discriminant·`std::mem::discriminant`로 태그만 다루는 경우도 처리된다는 반론.
- 생각하는 언어가 표현하기 쉬운 것을 결정한다는 **언어 상대성** 관점.
- LLM이 직업을 바꾸는 2026년에 이런 회고가 다르게 읽힌다는 아쉬움과, 과거의 어떤 도구에도 같은 말을 할 수 있었다는 반론.

## 분석과 인사이트

여기부터는 원문 요약이 아니라 이 위키의 관점이다.

### 1. "언어를 배운다"가 아니라 "제약을 내면화한다"

이 글에서 가장 인상적인 지점은 저자가 얻은 것이 거의 모두 **언어 밖으로 들고 나갈 수 있는 것**이라는 점이다. 합 타입으로 닫힌 변형을 표현하는 습관은 Python의 `Literal`·`Union` + 패턴 매칭, TypeScript의 discriminated union으로 그대로 옮겨 갈 수 있다. 변경과 사용을 분리하는 습관은 GC 언어에서도 결합도를 낮춘다. 아레나는 Python의 dict-of-ids나 DB의 정규화와 같은 발상이다. 즉 Rust의 진짜 효과는 컴파일러가 강제하는 제약을 오래 겪으며 **그 제약을 스스로 거는 사람이 된다**는 데 있다. GeekNews 댓글에서 "다른 계열 언어를 진지하게 배워 보라"는 권유가 많이 나온 것도 같은 맥락으로 읽힌다.

### 2. enum vs 인터페이스는 "표현 문제(expression problem)"의 실무판이다

저자가 2·3절에서 대비한 것은 사실 고전적인 **표현 문제**다. 인터페이스(객체지향)는 새 *타입* 추가가 쉽고 새 *연산* 추가가 어렵다. enum(대수적 자료형)은 새 *연산* 추가가 쉽고 새 *변형* 추가 시 모든 `match`를 고쳐야 한다 — 그런데 Rust에서는 그 "고쳐야 할 곳"을 컴파일러가 전부 알려 주므로 단점이 오히려 안전장치가 된다. 판단 기준은 저자의 말대로 "변형 집합이 닫혀 있는가"다. 외부 플러그인처럼 열린 확장이 필요하면 트레이트 객체, 도메인 상태처럼 닫혀 있으면 enum. [GoF Design Patterns](/2026/06/19/gof-design-patterns.html)의 Strategy·State·Visitor 패턴 상당수가 합 타입이 있는 언어에서는 enum + `match` 하나로 축소된다는 점과 함께 보면 흥미롭다.

### 3. 소유권이 아키텍처를 좋게 만든다는 주장에는 조건이 붙는다

6절의 주장에는 대체로 동의하지만, 원문도 인정하듯 **국소 가독성을 대가로** 얻는 개선이다. 그리고 실무에서 이 마찰을 `Rc<RefCell<…>>`이나 `clone()` 남발로 우회하면 개선은커녕 Python식 공유 그래프를 더 장황하게 재현할 뿐이다. 저자가 7절에서 아레나를 꺼낸 것은 바로 그 지점의 모범 답안이다. 소유권 문제를 "컴파일러를 달래는 법"이 아니라 "데이터 구조를 다시 짜라는 신호"로 받아들일 때만 6절의 효과가 난다. 아레나의 이점으로 꼽힌 캐시 친화성은 [문제는 메모리 레이턴시야](/2026/11/01/its-the-memory-latency-stupid.html)에서 다룬 "포인터 추적보다 연속 메모리"라는 원리와 정확히 같은 이야기다.

### 4. "성능의 질적 변화"는 측정 문화와 짝을 이뤄야 한다

8절의 Colchis 사례 — 충분히 빠르면 "DB에 넣을 일"을 메모리 인덱스로 해결할 수 있다 — 는 설득력 있다. 다만 원문이 구체적 수치를 제시하지는 않으므로, 이를 일반화할 때는 [증설 전에 측정하라](/2026/07/18/measure-before-you-scale.html)가 말하는 측정 습관과 함께 가야 한다. Rust가 비용을 "보이게" 해 준다는 것은 측정을 대체하는 것이 아니라, **무엇을 측정할지에 대한 가설을 더 잘 세우게** 해 준다는 뜻으로 읽는 편이 정확하다.

### 5. AI 시대의 읽기: 트레이드오프는 사라지지 않고 이동한다

결론과 각주의 AI 언급은 짧지만 이 글의 시의성을 결정한다. AI가 코드를 쓰더라도 **어떤 타입으로 도메인을 모델링할지, 변형 집합이 닫혀 있는지, 어디서 소유권을 끊을지**는 여전히 사람이 판단해야 하는 설계 결정이다. 오히려 AI가 대량의 코드를 쓸수록, enum의 망라성 검사나 소유권 검사처럼 **기계가 강제하는 불변식**의 가치는 커진다. 생성된 코드를 검증하는 가장 싼 리뷰어가 컴파일러이기 때문이다. 이 관점은 원문 각주의 "AI가 쓴 코드도 언어를 이해하는 사람이 읽어야 한다"는 주장과 맞닿아 있다.

## 적용 포인트

- **지금 쓰는 언어에서 합 타입을 흉내 내 보자.** Python이라면 `dataclass` 변형들의 `Union` + `match` 문, TypeScript라면 discriminated union. "이 상태는 닫힌 집합인가?"를 먼저 묻고, 그렇다면 상속 계층 대신 합 타입으로 모델링한다.
- **실패를 타입에 넣자.** `None`이나 예외를 기억에 의존해 처리하는 대신 반환 타입으로 드러낸다. 서로 섞이면 안 되는 ID(`UserId`, `OrderId`)는 newtype으로 분리한다.
- **"parse, don't validate"를 경계에서 적용하자.** 외부 입력을 받는 지점에서 한 번 파싱해 유효한 타입으로 바꾸고, 내부에서는 검증 코드를 반복하지 않는다.
- **borrow checker 에러를 설계 신호로 읽자.** `clone()`이나 `Rc<RefCell>`로 바로 덮기 전에, 변경과 사용을 분리할 수 있는지, 아레나 + 인덱스로 바꿀 수 있는지 먼저 검토한다.
- **그래프·트리 구조에는 아레나를 기본값 후보로.** 부모 참조가 필요한 트리, 순환이 있는 그래프는 `Vec<Node>` + 인덱스로 시작해 본다(언어 불문).
- **디스패치 비용을 의식하자.** 핫 루프에서는 `dyn Trait`보다 제네릭(정적 디스패치)이나 enum `match`가 맞는지 따져 보되, 결론은 프로파일러로 확인한다([Rust 디버깅과 프로파일링](/2026/01/10/rust-debugging-and-profiling.html)).
- **매크로는 프레임워크에 가두자.** `serde`·`clap` 같은 derive는 적극 활용하되, 애플리케이션 코드에서 직접 매크로를 만드는 것은 아껴 쓴다.

## 마무리

이 글은 "Rust가 좋다"는 홍보가 아니라, 한 언어를 오래 진지하게 쓰면 **무엇이 몸에 남는가**에 대한 정직한 기록이다. 합 타입, 디스패치 감각, 타입 주도 개발, 컴파일 타임 생성, 소유권이 강제하는 데이터 흐름, 아레나, 그리고 성능이 열어 주는 새 아키텍처 — 이 중 대부분은 Rust를 떠나서도 쓸 수 있는 사고 도구다. 저자가 말한 대로 어려움의 정체가 "새로 배우기"보다 "기존 습관 버리기"라면, Rust를 배우는 가장 큰 보상도 결국 Rust 바깥에서, 다른 언어로 쓰는 코드가 달라지는 순간에 온다.

### 더 읽어보기

- [원문 — How Rust Changed Me As A Developer (Martijn Faassen, Secret Weblog)](https://blog.startifact.com/posts/how-rust-changed-me/)
- [GeekNews — Rust가 개발자로서의 나를 바꾼 방식](https://news.hada.io/topic?id=37313) — 한국어 소개와 Hacker News 토론 요약
- [Rust-Essential 커리큘럼](/2026/01/02/rust-essential-curriculum.html) — 이 글이 다루는 개념들을 기능 단위로 배우는 학습 지도
- [Rust 소유권(Ownership) 시스템 이해하기](/2026/01/05/rust-ownership.html) — 6절 "소유권과 아키텍처"의 기초
- [Rust 구조체, 열거형, 패턴 매칭](/2026/01/06/rust-structs-enums-pattern-matching.html) — 곱 타입·합 타입과 `match`의 망라성 검사
- [Rust 에러 처리와 컬렉션](/2026/01/07/rust-error-handling-and-collections.html) — `Option`/`Result`로 실패를 타입에 넣는 방법
- [Rust 제네릭, 트레이트, 라이프타임](/2026/01/08/rust-generics-traits-lifetimes.html) — 정적 디스패치와 `dyn Trait`의 바탕
- [Rust 스마트 포인터, 동시성, 그리고 프로젝트](/2026/01/09/rust-smart-pointers-concurrency-and-projects.html) — 아레나가 대체하려는 `Rc`/`RefCell`
- [Rust로 하는 TDD](/2026/01/11/rust-tdd.html) — 테스트가 설계를 다듬는다는 4절의 비유와 연결
- [문제는 메모리 레이턴시야](/2026/11/01/its-the-memory-latency-stupid.html) — 아레나의 캐시 친화성 뒤에 있는 메모리 계층 원리
- [증설 전에 측정하라](/2026/07/18/measure-before-you-scale.html) — "성능의 질적 변화"를 일반화하기 전에 필요한 측정 습관
- [GoF Design Patterns](/2026/06/19/gof-design-patterns.html) — 인터페이스 기반 추상화와 enum 기반 추상화를 비교해 볼 출발점
- [stable Rust는 무엇을 딛고 서 있나](/2026/10/29/what-stable-rust-stands-on.html) — 같은 Systems-Programming 갈래의 Rust 언어 이야기
