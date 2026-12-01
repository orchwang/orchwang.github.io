---
layout: post
title: "2026년 Rust 할당자(Allocator) 현황 — 드디어 안정화되다! (Cetra3)"
date: 2026-12-01
categories: [Articles, Systems-Programming]
tags: [articles, rust, allocator, memory-management, bump-allocator, o-direct, performance-engineering, systems-programming]
published: true
excerpt: "Cetra3의 블로그 글 'The State of Allocators in 2026 - Finally Stabilised!'를 분석한다. 10년의 표류 끝에 Rust 1.100에서 안정화된 커스텀 Allocator API의 세 가지 실무 활용법(해제 시점 제어용 Bump 할당자, 메모리 회계와 thresher 크레이트, 스택 우선 및 O_DIRECT 블록 정렬 할당자)을 코드와 함께 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="Rust 1.100의 표준 Allocator 트레이트를 중심으로 첫째 언제 해제할지(Bump 아레나 일괄 해제), 둘째 얼마나 쓰는지(원자적 카운터와 thresher 임계값 콜백), 셋째 어디에 둘지(8KiB 스택 우선 버퍼와 4096바이트 O_DIRECT 블록 정렬)의 세 갈래 메모리 전략이 뻗어 나오는 아키텍처 도해" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>Rust 1.100 Allocator API가 여는 세 가지 메모리 제어 축</title>
    <rect x="210" y="18" width="220" height="52" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="3"/>
    <text x="320" y="42" text-anchor="middle" font-size="15" font-weight="700" fill="var(--accent-color)" stroke="none">Rust 1.100: trait Allocator</text>
    <text x="320" y="60" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">Vec&lt;T, A&gt; · Box::new_in(&amp;alloc)</text>
    <path d="M260 70 L110 108 M320 70 V108 M380 70 L530 108" stroke="currentColor" stroke-width="2"/>
    <rect x="16" y="110" width="192" height="150" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="112" y="136" text-anchor="middle" font-size="14" font-weight="700" fill="var(--secondary-color)" stroke="none">1. 언제 해제할까 (When)</text>
    <rect x="32" y="152" width="160" height="28" rx="3" fill="var(--bg-panel)"/>
    <text x="112" y="171" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">32MiB Bump 블록 포인터 증가</text>
    <text x="112" y="204" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">개별 deallocate는 no-op</text>
    <text x="112" y="226" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">요청 종료 시 O(1) 일괄 반납</text>
    <rect x="224" y="110" width="192" height="150" rx="6" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="320" y="136" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor" stroke="none">2. 얼마나 쓸까 (How much)</text>
    <rect x="240" y="152" width="160" height="28" rx="3" fill="var(--bg-panel)"/>
    <text x="320" y="171" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">AccountedAllocator / thresher</text>
    <text x="320" y="204" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">64KiB 로컬→글로벌 카운터</text>
    <text x="320" y="226" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">임계치 도달 시 힙 프로파일링</text>
    <rect x="432" y="110" width="192" height="150" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="528" y="136" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)" stroke="none">3. 어디에 둘까 (Where)</text>
    <rect x="448" y="152" width="160" height="28" rx="3" fill="var(--bg-panel)"/>
    <text x="528" y="171" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">SmallStack (첫 8KiB 스택)</text>
    <text x="528" y="204" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">BlockAligned (4096B 정렬)</text>
    <text x="528" y="226" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">Linux O_DIRECT 페이지캐시 우회</text>
  </svg>
  <figcaption>전역 할당자 하나에 묶여 있던 메모리를 컬렉션 단위로 제어해 해제 시점, 사용량 회계, 물리적 위치와 정렬을 바꿀 수 있게 되었다.</figcaption>
</figure>

## 원문 정보

> - **제목**: The State of Allocators in 2026 - Finally Stabilised!
> - **출처**: Cetra3 (`cetra3.github.io`, `thresher` 크레이트 작성자 · Pydantic Logfire 엔지니어)
> - **발행**: 2026-11-24 · 원문 전체 본문 및 Rust 예제 코드 전문 확인
> - **원문 링크**: <https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/>

10년간의 기다림 끝에 Rust `1.100`(2026-11-12 릴리스)에서 안정화된 커스텀 할당자(Allocator) API의 설계와 실무 활용 패턴을 다루므로 Systems-Programming에 담는다. 원문 웹페이지 전문과 모든 코드 블록을 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

10년의 표류 끝에 Rust `1.100`에서 커스텀 `Allocator` API(MVP)가 마침내 안정화되었으며, 이를 통해 일반 Rust 개발자도 표준 컬렉션(`Box`, `Vec`)의 제네릭 타입은 그대로 유지한 채 ① **언제 해제할지**(Bump 할당자로 백만 개 노드를 한 번에 해제), ② **얼마나 쓰는지**(래퍼 할당자와 `thresher` 크레이트로 섹션별 메모리 회계 및 프로덕션 힙 프로파일링), ③ **어디에 어떻게 둘지**(8KiB 스택 우선 할당과 Linux `O_DIRECT`용 4096바이트 블록 정렬)를 국소적으로 제어할 수 있게 되었다.

## 왜 이 글을 골랐나

C++이나 Zig와 비교할 때 Rust 시스템 프로그래밍에서 오랫동안 아쉬운 대목으로 꼽히던 것이 표준 컬렉션의 커스텀 할당자(`Allocator` 트레이트) 안정화였다. 전역 할당자(`#[global_allocator]`) 교체는 오래전부터 가능했지만, 웹 요청 하나에 대해서만 아레나 할당을 쓰거나 특정 캐시 벡터의 메모리만 계측하려면 `bumpalo`, `smallvec`, `aligned-vec` 같은 별도 타입을 써야 했고 그 순간 표준 `Vec<T>`을 받는 함수들과 호환성이 깨졌다. 이 글은 Rust `1.100`에서 안정화된 `Allocator` MVP가 그 문제를 어떻게 푸는지 직관적인 코드 4종과 실제 프로덕션 사례(Pydantic Logfire의 임계치 기반 힙 프로파일링, Kubernetes 페이지 캐시 이슈 우회용 `O_DIRECT`)로 명쾌하게 보여 준다. 위키의 [안정된 Rust가 서 있는 토대](/2026/10/29/what-stable-rust-stands-on.html)나 [malloc은 도대체 무슨 일을 하는가](/2026/11/11/what-is-malloc-doing-anyway.html)와 자연스럽게 이어진다.

### 한눈에 보기

```mermaid
flowchart LR
    A["Rust 1.100 안정화<br/>10년 만의 Allocator API MVP<br/>(never 타입과 함께 릴리스)"] --> B["축 1: 해제 시점 제어<br/>Bump 할당자 (32MiB 블록)<br/>deallocate는 no-op, Drop 시 일괄 반납"]
    A --> C["축 2: 메모리 회계 (Accounting)<br/>AccountedAllocator & thresher<br/>64KiB 단위 집계 + 임계치 콜백"]
    A --> D["축 3: 메모리 위치·정렬 제어<br/>SmallStack (8KiB 스택 → 힙 스필)<br/>BlockAligned (4096B 정렬 → O_DIRECT)"]
    B --> E["핵심 이점: 컬렉션 제네릭 통합<br/>fn do_something&lt;A: Allocator&gt;(v: &amp;mut Vec&lt;u32, A&gt;)"]
    C --> E
    D --> E
```

## 핵심 내용

### 배경: 10년 만의 안정화와 Rust `1.100`

저자는 이전 글(*State of Allocators 2026 Part 2*)을 쓴 지 불과 몇 달 만에, 10년간의 림보(limbo) 상태였던 할당자 API가 마침내 안정화되었다며 반긴다. 비록 함께 안정화된 `never` 타입(`!`)에 스포트라이트를 조금 빼앗긴 감이 있지만, 2026년 11월 12일에 나온 **Rust `1.100`**은 기념비적인 릴리스였다. 이제 C++이나 Zig 같은 다른 시스템 언어들과의 기능 동등성(feature parity)에 한 걸음 가까워진 이 할당자 API의 MVP로 일반 Rust 프로그래머가 무엇을 할 수 있는지 세 가지 유스케이스로 짚어 본다.

### 1. 메모리가 해제되는 시점(When) 조절하기: Bump 할당자

Rust에서 값을 `Drop`하는 것은 공짜가 아니다. 과거에는 깊게 중첩된 구조체를 `Drop`하는 비용을 피하려고 아예 메모리를 전용 스레드로 넘겨 해제하는 기법도 쓰였지만, 이는 핫 패스(hot path)에서 비켜났을 뿐 개별 해제(deallocation) 호출 비용 자체는 여전히 치불하는 반쪽짜리 해법이다.

대신 웹 요청이나 데이터베이스 쿼리처럼 **"초반에 대량으로 할당해 무언가 작업한 뒤, 끝날 때 한꺼번에 전부 해제하는 버스트(burst) 패턴"**이라면 **Bump 할당자**가 제격이다. 표준 입출력의 `BufReader`/`BufWriter`가 매번 시스템 콜을 부르는 대신 큰 버퍼를 잡아 오버헤드를 줄이듯, 전역 할당자(`Global`)에서 큰 블록(예: `32MiB`)을 미리 예약해 두고 카운터(`used`)만 증가(bump!)시키며 슬라이스를 나눠 주는 방식이다.

```rust
const SIZE: usize = 32 * 1024 * 1024;
const LAYOUT: Layout = Layout::new::<[u8; SIZE]>();

struct Bump {
    data: NonNull<u8>, // 전역 할당자에서 받아온 32MiB 단일 블록
    used: Cell<usize>, // 지금까지 나눠준 바이트 수
}

impl Drop for Bump {
    fn drop(&mut self) {
        // 할당자 자체가 드롭될 때 블록 전체를 한 번에 반납
        unsafe { Global.deallocate(self.data, LAYOUT) }
    }
}

unsafe impl Allocator for &Bump {
    fn allocate(&self, layout: Layout) -> Result<NonNull<[u8]>, AllocError> {
        let data = self.data.as_ptr();
        let used = self.used.get();
        let alignment_padding = data.wrapping_add(used).align_offset(layout.align());
        let start = used + alignment_padding;
        let end = start + layout.size();

        if end <= SIZE {
            self.used.set(end);
            let ptr = unsafe { NonNull::new_unchecked(data.add(start)) };
            return Ok(NonNull::slice_from_raw_parts(ptr, layout.size()));
        }
        Err(AllocError) // 실제 구현이라면 여기서 새 블록을 추가 할당
    }

    unsafe fn deallocate(&self, _ptr: NonNull<u8>, _layout: Layout) {
        // 의도적인 no-op! 개별 해제를 추적하지 않는다.
    }
}
```

이렇게 `deallocate`를 의도적인 **no-op**으로 두면, 부모 노드를 가리키는 자기 참조적 트리 노드 100만 개(`1..1_000_000`)를 `Box::leak(Box::new_in(Node { ... }, &bump))`로 아레나 수명에 묶어 연속 생성한 뒤 마지막에 `drop(bump)`을 부를 때 **사실상 시간이 전혀 걸리지 않는다**. 모든 할당이 이 방식의 이점을 보는 것은 아니며 메모리 사용량이 일시적으로 크게 늘어날 수 있으므로, 전역이 아니라 **국소적으로(locally)** 할당 전략을 바꿀 수 있다는 점이 핵심이다.

### 2. 메모리를 얼마나 쓰는지(How much) 파악하기: 회계 할당자와 `thresher`

두 번째 활용법은 특정 코드 영역이 메모리를 얼마나 쓰는지 장부를 적는 **메모리 회계(memory accounting)**다.
- 객체 캐시가 특정 임계치를 넘을 때 축출(eviction)을 시작하거나,
- 외부 정렬(external sort)에서 자료구조 크기를 미리 모른 채 가용 메모리를 최대한 채워 쓰거나,
- 자원을 공유하는 코드 샌드박스에 메모리 한도를 걸 때 유용하다.

기존 할당자(`inner: A`)를 감싸고 `allocate`가 성공할 때 `AtomicUsize`에 `fetch_add(layout.size(), Ordering::Relaxed)`를, `deallocate`할 때 `fetch_sub`를 호출하는 `AccountedAllocator<A>`를 만들면, `Vec::new_in(&accounted)`로 만든 캐시 벡터가 `1024`바이트 → `5120`바이트 → 드롭 후 `0`바이트를 쓰는 과정을 정확히 추적할 수 있다.

#### `thresher` 크레이트와 프로덕션 힙 프로파일링 (Pydantic Logfire 사례)

단일 원자적 변수(`AtomicUsize`)는 예제용으로는 좋지만 멀티스레드 환경에서 경합(contention) 오버헤드가 있다. 저자가 성능까지 고려해 직접 만든 오픈소스 크레이트가 환도상어(Thresher Shark)에서 이름을 딴 **[`thresher`](https://github.com/cetra3/thresher)**다.
- **동작 원리**: 원자적 경합을 피하기 위해 태스크/스레드별 **"로컬(local)" 카운터**와 **"글로벌(global)" 카운터**를 결합해, **64KiB 할당마다** 글로벌 카운터로 피드백한다.
- **임계치 콜백**: `thresher.set_callback_threshold(100 * 1024 * 1024)`처럼 임계치(예: 100MiB)와 콜백을 등록한 뒤 `Vec::new_in(thresher.handle())`로 만든 벡터에 10MiB씩 데이터를 밀어 넣으면, 벡터 용량(capacity)이 두 배씩 자라다(`10,485,760` → `20,971,520` → `41,943,040` → `83,886,080` → `167,772,160`) 100MiB를 넘는 순간(`Loop 8` 직후, `167,772,160 bytes`) 콜백이 트리거된다(전역 할당자를 쓴 입력 버퍼 `bytes`는 카운트에서 제외됨).
- **실제 프로덕션 활용**: 저자 팀은 **[Logfire](https://pydantic.dev/logfire)**의 Rust 서비스들에서 메모리가 설정된 임계치에 도달하는 순간 **jemalloc 힙 프로파일(heap profile)**을 덤프하는 용도로 `thresher`를 실제 운영에 사용하고 있다.

<figure class="post-figure">
  <svg role="img" aria-label="스레드별 로컬 카운터가 64KiB 단위로 글로벌 카운터에 합산되고 설정된 100MiB 임계치를 넘는 순간 콜백이 발동해 jemalloc 힙 프로파일을 남기는 thresher 구조와, 첫 8KiB는 스택에서 할당하다 초과 시 Global 힙으로 넘기는 SmallStack 구조를 나란히 보여 주는 도해" viewBox="0 0 640 240" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>thresher의 2단계 메모리 회계와 SmallStack의 스택→힙 스필</title>
    <rect x="20" y="18" width="290" height="204" rx="6" fill="var(--bg-panel)"/>
    <text x="165" y="42" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">thresher: 저경합 임계치 콜백</text>
    <rect x="38" y="60" width="110" height="36" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="93" y="83" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">로컬 카운터 A</text>
    <rect x="182" y="60" width="110" height="36" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="237" y="83" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">로컬 카운터 B</text>
    <path d="M93 96 L140 124 M237 96 L190 124" stroke="var(--secondary-color)"/>
    <text x="165" y="114" text-anchor="middle" font-size="11" fill="var(--secondary-color)" stroke="none">64KiB마다 반영</text>
    <rect x="75" y="126" width="180" height="34" rx="4" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="165" y="148" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">글로벌 카운터 (임계치 검사)</text>
    <path d="M165 160 V176" stroke="var(--accent-color)"/>
    <rect x="55" y="176" width="220" height="32" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="165" y="197" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">콜백 발동 → Logfire 힙 프로파일</text>
    <rect x="330" y="18" width="290" height="204" rx="6" fill="var(--bg-panel)"/>
    <text x="475" y="42" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">SmallStack &amp; BlockAligned</text>
    <rect x="350" y="62" width="115" height="64" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="407" y="88" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">스택 버퍼 (8KiB)</text>
    <text x="407" y="108" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">end &lt;= 8192</text>
    <path d="M465 94 H495 m-6 -5 l6 5 l-6 5" stroke="var(--accent-color)"/>
    <rect x="495" y="62" width="105" height="64" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="547" y="88" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">Global 힙 스필</text>
    <text x="547" y="108" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">초과 시 위임</text>
    <rect x="350" y="144" width="250" height="64" rx="4" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="475" y="168" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">BlockAligned: layout.align_to(4096)</text>
    <text x="475" y="190" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">디바이스 논리 블록 정렬 → Linux O_DIRECT 읽기</text>
  </svg>
  <figcaption>별도의 커스텀 벡터 타입을 도입하지 않고도 표준 Vec&lt;T, A&gt;에 할당자만 갈아끼워 회계, 스택 버퍼링, 블록 정렬을 구현한다.</figcaption>
</figure>

### 3. 메모리가 놓이는 위치와 정렬(Where) 제어하기

세 번째 활용법은 메모리가 물리적으로 어디에 놓이는지, 어떤 정렬(alignment) 규칙을 따르는지 제어하는 것이다.

#### A. 스택 우선 할당 (`SmallStack`)

`smallvec` 크레이트처럼 작은 데이터는 스택에 두고 특정 크기를 넘을 때만 힙으로 넘기는(spill) 패턴을 표준 `Vec`과 `Allocator`만으로 구현할 수 있다.
- `SmallStack` 구조체는 스택에 놓이는 8KiB 버퍼(`UnsafeCell<[MaybeUninit<u8>; 8192]>`)와 `used: Cell<usize>`를 가진다.
- `allocate`에서 정렬 패딩을 포함한 끝 위치 `end <= 8192`이면 스택 버퍼 안의 포인터를 반환하고, 8KiB를 초과하면 `Global.allocate(layout)`으로 표준 힙에 할당한다.
- `deallocate`에서는 반환할 포인터 주소(`ptr.as_ptr().addr()`)가 스택 버퍼 주소 범위(`data..data + SIZE`) 안에 있지 않을 때만 `Global.deallocate(ptr, layout)`을 호출한다.
- 이제 `let mut vec: Vec<u32, _> = Vec::new_in(&stack);`으로 만든 표준 벡터에 처음 32개 원소를 넣을 때는 스택 버퍼에 머물고, 10,000개까지 밀어 넣으면 재할당 시 자연스럽게 힙으로 넘어간다.

#### B. 더 강한 외부 정렬과 Linux `O_DIRECT` (`BlockAligned`)

보통 메모리 정렬은 담을 타입(`u64`는 8바이트, `u32`는 4바이트)이 결정하지만, 외부 시스템이 정렬을 요구할 때가 있다. Linux에서 파일을 읽을 때 커널의 페이지 캐시(page cache)를 우회하고 싶은 경우가 대표적이다.
- **페이지 캐시를 우회하는 이유**: 페이지 캐시를 쓰면 파드가 축출(pod eviction)될 수 있는 **오래된 Kubernetes 버그(`kubernetes/kubernetes#43916`)**가 있거나, 애플리케이션이 이미 자체 캐싱 계층을 갖고 있어 파일 캐싱에 메모리를 이중으로 쓰고 싶지 않을 때다.
- **`O_DIRECT`의 제약**: `O_DIRECT` 플래그로 파일시스템에 직접 접근하려면 읽고 쓰는 메모리 버퍼가 반드시 **디바이스의 논리 블록 크기(보통 512의 배수, 흔히 4096바이트)**에 정렬되어 있어야 한다.
- **해법**: `allocate`와 `deallocate`에서 `layout.align_to(4096)`을 적용해 `Global`에 넘기는 영크기 구조체 `BlockAligned`를 만들면, `Vec::<u8, BlockAligned>::new_in(BlockAligned)`로 만든 버퍼에 `.custom_flags(libc::O_DIRECT)`로 연 파일을 곧바로 `file.read_exact(&mut buf)?`로 읽을 수 있다.

#### C. 왜 전용 크레이트(`smallvec`, `aligned-vec`) 대신 표준 `Allocator`인가?

이미 `smallvec`이나 `aligned-vec` 같은 검증된 라이브러리가 있지만, 한 애플리케이션 안에서 어떤 벡터는 블록 정렬을, 어떤 벡터는 스택 우선 할당을 쓰면서 **공통 메서드를 공유**하고 싶다면 어떻게 해야 할까? 본질적으로 할당 방식만 다른 똑같은 배열을 다루기 위해 서로 다른 타입(`SmallVec`, `AlignedVec`)을 따로 지원할 필요 없이, 표준 할당자를 쓰면 다음과 같이 할당자 타입 `A`에 대해 제네릭한 함수 하나로 모든 `Vec`을 다룰 수 있다.

```rust
fn do_something<A: Allocator>(my_vec: &mut Vec<u32, A>) {}
```

### 4. 한계와 생태계 전망

저자는 생태계가 커스텀 할당자를 따라잡는 데는 시간이 걸릴 것이라 본다. 많은 인기 크레이트들이 최신 표준 기능 사용을 가로막는 MSRV(최소 지원 Rust 버전) 정책을 가지고 있고, 새 할당자 API와 천생연분일 법한 기존 크레이트들도 글 작성 시점에는 아직 지원을 추가하지 않았다. 또한 이번 안정화는 **할당자의 MVP(최소 기능 제품)**로, 해시맵(`HashMap`) 등 다른 컬렉션 타입들로 지원을 넓히는 작업이 아직 라이브즈 팀(libs team)에 많이 남아 있다. 그럼에도 지금 가진 것만으로 당장 실무에 쓰고 라이브러리 소비자가 자체 할당자를 주입할 수 있게 API를 열기에는 충분히 유용하다고 평가한다.

## 분석과 인사이트

여기부터는 원문을 읽은 필자의 기술적 해석이다.

- **"자료구조의 동작"과 "메모리의 정책"을 직교(orthogonal)하게 분리한 의미.** 지금까지 Rust 생태계는 메모리 배치나 정렬 정책을 바꾸려면 자료구조 타입 자체(`SmallVec`, `AlignedVec`, `bumpalo::collections::Vec`)를 새로 정의해야 했다. 그 결과 서드파티 라이브러리가 표준 `Vec<T>`만 받으면 커스텀 메모리 전략을 포기하거나 복사 비용을 치러야 했다. `Vec<T, A: Allocator>`의 안정화는 C++의 `std::pmr`이나 Zig의 명시적 할당자 전달처럼 **알고리즘/컨테이너와 메모리 조달 전략을 타입 시스템 안에서 깔끔하게 분리**해 준다.
- **`SmallStack`과 `Bump` 예제를 프로덕션에 옮길 때의 주의점.** 저자가 본문에서 토이 예제(toy example)라고 밝혔듯, 예제의 `SmallStack`은 스택 영역에 할당된 조각을 `deallocate`할 때 `used`를 되감지 않으므로 `Vec`이 자라면서 재할당을 반복하면 이전 스택 조각은 재사용되지 않고 8KiB가 소진된 뒤 힙으로 넘어간다(단일 `Vec`의 초기 소형 버퍼 용도로는 충분하지만 범용 스택 할당자로 쓰려면 마지막 할당분 되감기 등이 필요하다). 또한 `Bump` 예제에서 `Box::leak(Box::new_in(..., &bump))`를 쓴 것은 노드의 `Drop` 실행 자체를 건너뛰고 아레나 통째 해제로 수명을 묶는 패턴이므로, 내부에 파일 핸들이나 별도 전역 힙 자원을 가진 타입을 넣을 때는 메모리 누수가 나지 않도록 주의해야 한다.
- **`thresher`의 64KiB 배치 회계는 에이전트 샌드박스와 멀티테넌트 서비스에 즉시 응용 가능하다.** 모든 `allocate`마다 전역 원자 변수를 두드리는 대신 스레드 로컬에서 64KiB 단위로 모았다가 전역 임계치를 검사하는 구조는 성능 손실 없이 테넌트별·쿼리별 메모리 쿼터를 강제하거나 OOM 직전 스냅샷을 뜨는 가장 실용적인 패턴이다.

## 적용 포인트

- **요청/쿼리 단위 버스트 할당 최적화**: 파서, AST 생성, 직렬화처럼 요청 하나 동안 수만 개의 작은 노드를 만들고 응답 직후 전부 버리는 경로에서는 Bump 할당자(`Box::new_in`, `Vec::new_in`)를 적용해 핫 패스의 개별 `deallocate` 비용을 제거한다.
- **임계치 기반 자동 힙 프로파일링**: 프로덕션 Rust 서비스에서 간헐적 메모리 급증 원인을 잡기 어렵다면, 의심되는 서브시스템의 컬렉션에 `thresher`(또는 커스텀 회계 할당자) 핸들을 주입해 100MiB 등 임계치 돌파 순간에만 jemalloc 힙 프로파일을 기록하도록 계측한다.
- **컨테이너 환경의 대용량 파일 I/O**: Kubernetes 파드에서 대용량 파일을 읽을 때 페이지 캐시 누적으로 인한 OOM/축출을 피하려면, `layout.align_to(4096)`을 구현한 블록 정렬 할당자와 `Vec<u8, BlockAligned>`로 `O_DIRECT` 버퍼를 간결하게 구성한다.
- **라이브러리 API 설계**: 컬렉션을 입력받거나 반환하는 공개 함수를 작성할 때 기본 `Global` 할당자에만 고정하지 말고 `<A: Allocator>` 제네릭을 열어 두어 호출자가 자체 아레나나 회계 할당자를 쓸 수 있게 한다.

## 마무리

Rust `1.100`의 `Allocator` API 안정화는 10년 묶은 숙원을 푼 사건이다. 아직 `HashMap` 등 나머지 표준 컬렉션으로의 확장과 생태계 MSRV 전환이라는 과제가 남아 있지만, `Box`와 `Vec`만으로도 해제 시점 일괄화(Bump), 저오버헤드 메모리 회계(`thresher`), 스택 우선 할당 및 `O_DIRECT` 정렬까지 시스템 프로그래밍의 가려운 곳을 표준 타입 하나로 긁어 줄 수 있게 되었다.

### 다음 학습 (Next Learning)

- [원문 — The State of Allocators in 2026 - Finally Stabilised! (Cetra3)](https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/)
- [안정된 Rust가 서 있는 토대 (What Stable Rust Stands On)](/2026/10/29/what-stable-rust-stands-on.html) — Rust 표준 라이브러리와 언어 안정화 메커니즘
- [malloc은 도대체 무슨 일을 하는가](/2026/11/11/what-is-malloc-doing-anyway.html) — 시스템 할당자의 내부 동작과 커스텀 할당자가 필요한 이유
- [Rust가 개발자로서의 나를 바꾼 방식](/2026/11/17/how-rust-changed-me.html) — Rust의 소유권·수명 모델과 저수준 제어
