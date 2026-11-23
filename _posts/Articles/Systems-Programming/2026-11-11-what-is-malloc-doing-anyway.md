---
layout: post
title: "malloc은 대체 무슨 일을 하는가 — strace로 본 glibc 할당, brk와 mmap의 갈림길"
date: 2026-11-11
categories: [Articles, Systems-Programming]
tags: [articles, memory, malloc, glibc, memory-allocator, linux, strace, os, performance]
published: true
excerpt: "Ben M. Andrew의 'What is malloc doing, anyway?'를 정리한다. strace로 glibc malloc이 실제로 부르는 syscall을 들여다보고, sbrk 기반 bump allocator에서 출발해 free list·병합·trim·mmap까지 네 단계로 직접 할당기를 키우며, brk와 mmap이 언제 쓰이는지와 glibc의 mmap threshold·tcache가 성능과 RSS에 미치는 영향을 분석한다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-labelledby="mlc-hd-title" aria-label="malloc(16) 요청 1,000개가 줄 서 있지만 커널은 brk 두 번으로 132 KiB 덩어리를 한 번 건네고, userspace의 malloc이 그 덩어리를 잘게 나눠 준다" viewBox="0 0 320 400" width="360" xmlns="http://www.w3.org/2000/svg">
<title id="mlc-hd-title">커널은 한 번, malloc은 천 번 — 큰 덩어리를 받아 잘게 나누는 할당기</title>
<defs>
<marker id="mlc-hd-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<text x="160" y="24" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">malloc(16) × 1,000</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="23" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="37" y="52">16</text>
<rect x="58" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="72" y="52">16</text>
<rect x="93" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="107" y="52">16</text>
<rect x="128" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="142" y="52">16</text>
<rect x="163" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="177" y="52">16</text>
<rect x="198" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="212" y="52">16</text>
<rect x="233" y="36" width="28" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor"/><text x="247" y="52">16</text>
<text x="282" y="52">…</text>
</g>
<line x1="160" y1="106" x2="160" y2="64" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#mlc-hd-arrow)"/>
<text x="170" y="90" font-size="12" fill="currentColor">999번은 syscall 없이</text>
<rect x="20" y="110" width="280" height="120" rx="6" fill="var(--bg-light)" stroke="currentColor"/>
<text x="160" y="130" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">malloc — userspace에서 쪼개기</text>
<g stroke="currentColor" stroke-width="1">
<rect x="40" y="140" width="240" height="60" fill="none" stroke="var(--accent-color)" stroke-width="2"/>
<rect x="40" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="70" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="100" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="130" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="160" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="190" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="220" y="140" width="30" height="20" fill="var(--gold-soft)"/><rect x="250" y="140" width="30" height="20" fill="var(--gold-soft)"/>
<rect x="40" y="160" width="30" height="20" fill="var(--gold-soft)"/><rect x="70" y="160" width="30" height="20" fill="var(--gold-soft)"/><rect x="100" y="160" width="30" height="20" fill="var(--gold-soft)"/><rect x="130" y="160" width="30" height="20" fill="none"/><rect x="160" y="160" width="30" height="20" fill="none"/><rect x="190" y="160" width="30" height="20" fill="none"/><rect x="220" y="160" width="30" height="20" fill="none"/><rect x="250" y="160" width="30" height="20" fill="none"/>
<rect x="40" y="180" width="240" height="20" fill="none" stroke-dasharray="3 3"/>
</g>
<text x="160" y="220" text-anchor="middle" font-size="12" fill="currentColor">132 KiB 덩어리를 16바이트씩 떼어 줌</text>
<line x1="160" y1="302" x2="160" y2="236" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#mlc-hd-arrow)"/>
<text x="170" y="266" font-size="12" fill="currentColor">brk 2회</text>
<text x="170" y="282" font-size="12" fill="currentColor">(첫 malloc에서만)</text>
<rect x="20" y="306" width="280" height="56" rx="6" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
<text x="160" y="330" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">커널 — syscall 창구</text>
<text x="160" y="350" text-anchor="middle" font-size="12" fill="currentColor">빈 syscall 1회 ≈ 575 ns</text>
<text x="160" y="388" text-anchor="middle" font-size="12" fill="var(--text-light)">비교: malloc(16) 1회 ≈ 26.9 ns (syscall 없음)</text>
</svg>
<figcaption>커널 창구는 첫 malloc에서만 열리고, 나머지 요청은 userspace의 malloc이 받아 둔 132 KiB를 잘라 처리한다.</figcaption>
</figure>

## 원문 정보

> - **제목**: What is malloc doing, anyway?
> - **출처**: Ben M. Andrew ([benmandrew.com](https://benmandrew.com/))
> - **발행**: 2026-11-08 · 약 12분 분량(본문·코드 분량 기준 추정, 원문 표기 없음)
> - **원문 링크**: <https://benmandrew.com/articles/what-is-malloc-doing-anyway>

`malloc`이라는 가장 흔한 함수 뒤에서 커널과 userspace가 어떻게 일을 나누는지, `strace`와 직접 만든 toy allocator 네 개로 실측하며 보여 주는 글이라 Systems-Programming에 담는다.

## 한 줄 요약 (TL;DR)

`malloc`은 syscall(빈 호출 한 번에 약 575 ns)을 피하려고 **커널에서 큰 덩어리를 받아 userspace에서 잘게 나눠 주는** 할당기다. 작은 요청은 `brk`로 늘린 하나의 연속된 힙에서, 큰 요청은 `mmap`으로 받은 독립 매핑에서 처리하며, 그 경계(mmap threshold)와 캐시(tcache)가 속도와 RSS 사이의 트레이드오프를 결정한다. 원문의 결론 그대로 — "malloc은 커널을 멀리하기 위해 메모리를 쓴다."

```mermaid
flowchart TB
    S["strace 관찰<br/>malloc(16) × 1000 → brk 2회"] --> B1["① bump allocator<br/>sbrk로 break 밀어 올리기"]
    B1 -- "매 요청이 syscall · 재사용 불가" --> B2["② 청크 헤더 + free list<br/>분할·병합으로 재사용"]
    B2 -- "커널에 돌려주지 못함" --> B3["③ trim<br/>꼭대기 free 128 KiB 이상이면 break 낮춤"]
    B3 -- "꼭대기만 반납 · 단편화" --> B4["④ 큰 요청은 mmap<br/>munmap으로 이웃 무관 즉시 반납"]
    B4 -- "리스트 순회가 느림 · mmap 남발" --> G["glibc<br/>bins · tcache · 동적 mmap threshold"]
    G -.-> T["결론<br/>커널을 멀리하려고 메모리를 쥔다"]
```

## 왜 이 글을 골랐나

`malloc`/`free`는 C뿐 아니라 Python·Rust·Go 런타임의 바닥에도 깔려 있지만, 대부분의 개발자에게는 "메모리를 달라면 주는 블랙박스"로 남아 있다. 그런데 운영 환경에서 마주치는 메모리 문제 — **free를 했는데 RSS가 안 줄어든다**, **장기 실행 프로세스의 메모리가 서서히 불어나다 OOM으로 죽는다** — 는 대부분 이 블랙박스 내부의 정책에서 나온다.

이 글이 좋은 이유는 세 가지다.

- **추측이 아니라 실측이다.** `strace` 출력, 주소 공간 덤프, page fault 카운트, 벤치마크 표까지 모든 주장 옆에 측정값이 붙어 있다.
- **직접 만들어 보며 이해시킨다.** bump allocator에서 시작해 한 단계씩 문제를 고쳐 나가므로, glibc의 각 설계 결정이 "왜 필요한지"가 자연스럽게 드러난다.
- **brk와 mmap의 역할 분담을 정확히 짚는다.** 둘 중 무엇이 "더 좋은가"가 아니라, 각자 무엇을 얻고 무엇을 잃는지를 숫자로 보여 준다.

위키의 [Python 메모리 구조와 객체 모델](/2025/10/19/python-memory-structure-and-object-model.html)에서 다룬 pymalloc의 Arena·Pool·Block 계층이 "그 아래"에서 무엇에 기대고 있는지 이해하는 데에도 직접 연결된다.

## 핵심 내용

### 출발점: strace로 본 malloc(16) × 1000

원문은 `malloc(16)`을 1,000번 호출하는 프로그램에 `strace -e trace=brk,mmap,munmap,write`를 걸어 본다. 결과는 **`brk` syscall 단 두 번**이다.

```text
brk(NULL)              = 0x59faca231000
brk(0x59faca252000)    = 0x59faca252000
```

- 첫 `brk(NULL)`은 현재 **program break**(프로세스 힙이 끝나는 주소)를 묻는다.
- 두 번째 호출이 힙을 **132 KiB** 늘린다.
- 두 호출 모두 **첫 번째 `malloc`에서** 일어나고, 나머지 999번은 이미 받아 둔 메모리에서 떼어 줄 뿐이다.

용어도 정리한다. `brk`는 program break를 **주어진 주소로** 설정하는 syscall이고, `sbrk`는 **증감량(delta)**을 받아 break를 그만큼 옮기는 libc 편의 래퍼다.

### 주소 공간: 텍스트에서 스택까지

프로세스 주소 공간은 text(실행 코드), data(초기화된 전역 변수), bss(초기화되지 않은 전역 변수), 힙, libc, 스택 등의 영역으로 나뉜다. 원문은 각 영역에서 주소 하나씩을 찍어 본다.

```text
main (text)            0x59c0791d7149
initialised (data)     0x59c0791da020
uninitialised (bss)    0x59c0791da028
malloc(16) (heap)      0x59c0903182b0
program break          0x59c090338000
printf (libc)          0x711dcf7c15b0
local (stack)          0x7ffff86c45ec
```

주소는 바이너리 코드에서 스택 쪽으로 올라간다. 이 실행에서 break와 libc의 `printf` 사이 거리는 **23.4 TiB** — 머신 RAM(15.6 GiB)의 약 1,530배다. 그 범위의 거의 전부는 매핑되지 않은 상태라 물리 메모리를 전혀 쓰지 않는다.

<figure class="post-figure">
<svg role="img" aria-labelledby="mlc-as-title" aria-label="프로세스 가상 주소 공간의 세로 단면. 낮은 주소부터 text, data, bss, 위로 자라는 heap과 그 꼭대기의 program break, 약 23.4 TiB의 미매핑 공백과 그 속의 독립 mmap 블록, libc와 mmap 영역, 아래로 자라는 stack" viewBox="0 0 320 480" width="360" xmlns="http://www.w3.org/2000/svg">
<title id="mlc-as-title">프로세스 가상 주소 공간 — 힙은 break까지, 그 위는 거대한 미매핑 공백</title>
<defs>
<marker id="mlc-as-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<text x="8" y="22" font-size="12" fill="var(--text-light)">높은 주소 ↑</text>
<text x="8" y="470" font-size="12" fill="var(--text-light)">낮은 주소 ↓</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="92" y="30" width="136" height="26" fill="var(--gold-soft)" stroke="currentColor"/><text x="160" y="47">stack</text>
<rect x="92" y="56" width="136" height="24" fill="none" stroke="currentColor" stroke-dasharray="3 3"/>
<rect x="92" y="80" width="136" height="26" fill="var(--bg-light)" stroke="currentColor"/><text x="160" y="97">libc · mmap 영역</text>
<rect x="92" y="106" width="136" height="224" fill="none" stroke="currentColor" stroke-dasharray="3 3"/>
<text x="160" y="160" font-weight="700">미매핑 공백</text>
<text x="160" y="178">≈ 23.4 TiB</text>
<text x="160" y="196" fill="var(--text-light)">물리 메모리 0</text>
<rect x="116" y="248" width="88" height="28" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/><text x="160" y="266">mmap 블록</text>
<rect x="92" y="330" width="136" height="60" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/><text x="160" y="364" font-weight="700">heap</text>
<rect x="92" y="390" width="136" height="20" fill="none" stroke="currentColor"/><text x="160" y="404">bss</text>
<rect x="92" y="410" width="136" height="20" fill="none" stroke="currentColor"/><text x="160" y="424">data</text>
<rect x="92" y="430" width="136" height="20" fill="none" stroke="currentColor"/><text x="160" y="444">text (main)</text>
</g>
<line x1="70" y1="330" x2="240" y2="330" stroke="var(--accent-color)" stroke-width="3"/>
<text x="8" y="322" font-size="12" font-weight="700" fill="currentColor">program</text>
<text x="8" y="338" font-size="12" font-weight="700" fill="currentColor">break</text>
<line x1="260" y1="360" x2="260" y2="324" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#mlc-as-arrow)"/>
<text x="248" y="378" font-size="12" fill="currentColor">위로</text>
<text x="248" y="394" font-size="12" fill="currentColor">자람</text>
<line x1="260" y1="36" x2="260" y2="70" stroke="currentColor" stroke-width="2" marker-end="url(#mlc-as-arrow)"/>
<text x="248" y="88" font-size="12" fill="currentColor">아래로</text>
<text x="236" y="258" font-size="12" fill="currentColor">독립 매핑</text>
<text x="236" y="274" font-size="12" fill="currentColor">munmap</text>
</svg>
<figcaption>break 아래 힙만 연속으로 자라고, 그 위 수십 TiB는 매핑되지 않아 RAM을 쓰지 않는다. mmap 블록은 그 공백 어디에나 따로 놓인다.</figcaption>
</figure>

### 1단계 — sbrk로 만든 bump allocator

break를 직접 옮길 수 있으니 가장 단순한 할당기를 만들 수 있다. 요청이 올 때마다 `sbrk(align_up(size))`로 break를 밀어 올리는 **bump allocator**이고, `my_free`는 아무것도 하지 않는다.

이 할당기의 문제는 두 가지다.

1. **모든 요청이 syscall이다.** 원문의 측정(각 함수 100만 회 호출 평균)은 다음과 같다.

   | 호출 | 1회당 시간 |
   | --- | --- |
   | `syscall(SYS_getppid)` (빈 syscall) | 575.2 ns |
   | `sbrk(16)` | 610.1 ns |
   | `malloc(16)` | 26.9 ns |

   `sbrk(16)`은 빈 syscall보다 겨우 35 ns 비싸지만, `malloc(16)`은 `sbrk(16)`보다 **22.7배** 빠르다. 그래서 `malloc`은 커널에서 큰 블록을 받아 스스로 잘라 쓴다.

2. **해제된 메모리를 재사용하지 못한다.** `b`를 free한 뒤 `d = my_malloc(1)`을 해도 `d`는 `c` 뒤(start+144)에 놓인다.

### 2단계 — 청크 헤더, free list, 분할과 병합

`malloc`은 요청보다 많은 메모리를 할당한다. 각 할당 단위인 **청크(chunk)**는 반환 포인터 바로 앞에 **크기 헤더**를 두는데, 이것이 `free`가 크기 인자 없이 동작하는 이유다. 청크 크기는 항상 16의 배수라 하위 비트가 늘 0이므로, glibc는 거기에 플래그 세 개를 숨겨 둔다.

| 요청 (바이트) | glibc 청크 크기 |
| --- | --- |
| 1 | 32 |
| 24 | 32 |
| 25 | 48 |
| 1000 | 1008 |

규칙은 "요청 + 헤더 8바이트를 16의 배수로 올림, 최소 32"다. 16바이트 정렬은 x86-64에서 `max_align_t`의 정렬이라 어떤 C 타입이든 담을 수 있고, 최소 32바이트는 청크가 free된 뒤 담아야 할 **리스트 포인터**의 자리다.

free된 청크는 **free list**로 들어간다. 새 요청이 오면 `malloc`은 free list에서 맞는 청크를 찾고 큰 청크는 **분할(split)**하며, `free`는 인접한 free 청크를 다시 **병합(coalesce)**한다. glibc는 "다음 청크" 포인터를 크기 바로 뒤, 즉 **사용자가 데이터를 쓰던 자리**에 재활용해 저장한다.

toy allocator는 이를 단순화해 헤더 전체를 `{size, next}` 구조체(16바이트)로 둔다. 그래서 `my_malloc(100)`은 128바이트 청크를 쓰지만 glibc의 `malloc(100)`은 112바이트를 쓴다. first-fit으로 free list를 훑고, 맞는 청크가 없으면 `grow_heap`이 `sbrk`로 break를 **64 KiB 단위**로 올려 새 공간을 하나의 청크로 free list에 넣는다. `my_free`는 주소 기준으로 이웃(`prev`, `next`)을 찾아 끼워 넣고, 경계가 맞닿으면 합친다.

원문의 실행 결과에서 `a`, `b`를 free하면 둘이 352바이트 청크로 합쳐지고, `d = my_malloc(50)`은 그 청크를 쪼개 **오프셋 0**을 받는다. 마지막에 `c`와 `d`까지 free하면 처음 `grow_heap`이 더한 **64 KiB 청크 하나**로 돌아온다.

<figure class="post-figure">
<svg role="img" aria-labelledby="mlc-fl-title" aria-label="free list 분할과 병합 타임라인. a, b, c 할당 후 a와 b를 free하면 [0,352] 청크 하나로 병합되고, d = my_malloc(50)이 앞 80바이트를 분할해 오프셋 0을 받으며 [80,272]가 남는다. c와 d까지 free하면 [0,65536] 64 KiB 청크 하나로 돌아온다" viewBox="0 0 320 372" width="360" xmlns="http://www.w3.org/2000/svg">
<title id="mlc-fl-title">free list 타임라인 — 병합, 분할, 그리고 64 KiB로의 복원</title>
<g font-size="12" fill="currentColor">
<rect x="20" y="12" width="22" height="14" fill="var(--gold-soft)" stroke="currentColor"/><text x="48" y="24">사용 중</text>
<rect x="110" y="12" width="22" height="14" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="138" y="24">free 청크 [오프셋, 크기]</text>
</g>
<g font-size="12" fill="currentColor">
<text x="20" y="58" font-weight="700">1. a · b · c 할당</text>
<text x="20" y="138" font-weight="700">2. free(a), free(b) → 병합</text>
<text x="20" y="218" font-weight="700">3. d = my_malloc(50) → 분할</text>
<text x="20" y="298" font-weight="700">4. free(c), free(d) → 복원</text>
</g>
<g font-size="12" text-anchor="middle" fill="currentColor">
<rect x="20" y="68" width="60" height="30" fill="var(--gold-soft)" stroke="currentColor"/><text x="50" y="88">a</text>
<rect x="80" y="68" width="60" height="30" fill="var(--gold-soft)" stroke="currentColor"/><text x="110" y="88">b</text>
<rect x="140" y="68" width="60" height="30" fill="var(--gold-soft)" stroke="currentColor"/><text x="170" y="88">c</text>
<rect x="200" y="68" width="100" height="30" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="250" y="88">나머지 …</text>
<rect x="20" y="148" width="120" height="30" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="80" y="168">[0, 352]</text>
<rect x="140" y="148" width="60" height="30" fill="var(--gold-soft)" stroke="currentColor"/><text x="170" y="168">c</text>
<rect x="200" y="148" width="100" height="30" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="250" y="168">나머지 …</text>
<rect x="20" y="228" width="34" height="30" fill="var(--gold-soft)" stroke="currentColor"/><text x="37" y="248">d</text>
<rect x="54" y="228" width="86" height="30" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="97" y="248">[80, 272]</text>
<rect x="140" y="228" width="60" height="30" fill="var(--gold-soft)" stroke="currentColor"/><text x="170" y="248">c</text>
<rect x="200" y="228" width="100" height="30" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="250" y="248">나머지 …</text>
<rect x="20" y="308" width="280" height="30" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/><text x="160" y="328">[0, 65536] — 처음 64 KiB 청크 하나</text>
</g>
<text x="20" y="362" font-size="12" fill="var(--text-light)">막대 폭은 비율이 아닌 개념도 · d는 오프셋 0을 받음</text>
</svg>
<figcaption>인접한 free 청크는 합쳐지고, 새 요청은 큰 free 청크의 앞을 잘라 가며, 전부 free하면 grow_heap이 처음 더한 64 KiB 하나로 돌아온다.</figcaption>
</figure>

### Demand paging — 가상 주소는 공짜, 쓰는 순간 비용

`my_free`는 메모리를 재사용하지만 커널에 돌려주지는 않는다. 그게 실제 RAM 비용인지는 커널이 **언제 물리 메모리를 붙이느냐**에 달려 있다. 커널은 가상 메모리를 4 KiB 페이지 단위로 물리 RAM에 매핑하며, 가상 페이지는 **첫 쓰기**에서야 물리 메모리를 받는다.

원문은 `sbrk`로 break를 1 GiB 올린 뒤 페이지마다 한 바이트씩 쓴다.

| 쓴 양 | page fault | 가상 크기 | RSS |
| --- | --- | --- | --- |
| 0 MiB | 3 | 1,050,916 KiB | 1,308 KiB |
| 256 MiB | 65,539 | 1,050,916 KiB | 263,536 KiB |
| 512 MiB | 131,075 | 1,050,916 KiB | 525,680 KiB |
| 768 MiB | 196,611 | 1,050,916 KiB | 787,824 KiB |
| 1024 MiB | 262,147 | 1,050,916 KiB | 1,049,968 KiB |

가상 크기는 `sbrk` 직후 이미 1 GiB를 넘지만, RSS는 256 MiB를 쓸 때마다 65,536번(4 KiB 페이지당 한 번)의 page fault와 함께 늘어난다. 한번 쓴 페이지는 `my_free` 뒤에도 할당기가 커널에 돌려줄 때까지 **상주(resident)**한다.

### 3단계 — trim: break를 낮춰 메모리 반납

메모리를 커널에 돌려주는 방법은 **break를 낮추는 것**이다. `trim`은 힙 꼭대기의 free 청크가 **128 KiB**에 이르면 break를 내리되, 다음 요청들이 곧바로 break를 다시 올리지 않도록 **64 KiB는 남겨 둔다**.

| 시점 | break | anonymous RSS |
| --- | --- | --- |
| `my_malloc(1 MiB)`, `my_malloc(16)` | start+1088 KiB | 1124 KiB |
| `my_free(1 MiB)` | start+1088 KiB | 1124 KiB |
| `my_free(16)` | start+64 KiB | 160 KiB |

1 MiB 블록을 free해도 **그 위에 16바이트 청크가 살아 있으면** break는 내려가지 못한다. 원문은 이것을 핵심 한계로 짚는다 — **힙의 꼭대기만 반납할 수 있다.** 오래 돌아가는 프로그램에서는 할당/해제가 반복되며 살아 있는 청크 사이에 잘 메워지지 않는 빈틈이 생기는데, 이것이 **단편화(fragmentation)**다. 이 빈틈은 상주한 채 남아, 장기 실행 프로세스의 RSS를 메모리 한도에 걸려 죽을 때까지 키울 수 있다.

### 4단계 — 큰 블록은 mmap으로

`mmap`은 보통 파일을 주소 공간에 매핑하지만, `MAP_ANONYMOUS`를 주면 파일 없이 **0으로 채워진, 페이지 정렬된 매핑**을 주소 공간 아무 곳에나 만든다. 그 상주 페이지는 힙처럼 anonymous RSS에 잡힌다. 결정적 차이는 `munmap`이 **이웃이 무엇이든 상관없이** 그 블록을 즉시 커널에 돌려준다는 점이다.

toy allocator는 요청 크기로 경로를 고른다.

- **헤더 포함 128 KiB 이상** → `map_chunk`가 페이지 단위로 올림해 독자 매핑을 만들고, 헤더의 플래그 비트 하나(**M**)에 "mmap된 청크"라고 기록한다.
- **그보다 작은 요청** → 기존 `sbrk` free list 경로.
- `my_free`는 M 비트를 보고 mmap 청크면 `munmap`, 아니면 free list에 넣고 `trim`한다.

같은 데모를 다시 돌리면, 16바이트 청크가 살아 있어도 1 MiB 블록을 free하는 순간 anonymous RSS가 1128 KiB → **100 KiB**로 떨어진다.

<figure class="post-figure">
<svg role="img" aria-labelledby="mlc-bm-title" aria-label="brk와 mmap의 반납 비교. 헤더 포함 128 KiB를 기준으로 작은 요청은 brk 힙, 큰 요청은 mmap으로 간다. 왼쪽 brk 힙에서는 1 MiB free 청크 위에 16바이트 live 청크가 있어 break를 내릴 수 없고, 오른쪽 mmap 블록은 munmap으로 이웃과 무관하게 즉시 반납되어 RSS가 1128 KiB에서 100 KiB로 준다" viewBox="0 0 320 420" width="360" xmlns="http://www.w3.org/2000/svg">
<title id="mlc-bm-title">brk 힙은 꼭대기만, mmap은 즉시 — 128 KiB에서 갈리는 두 경로</title>
<defs>
<marker id="mlc-bm-arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--accent-color)"/></marker>
</defs>
<rect x="12" y="10" width="296" height="40" rx="5" fill="var(--bg-light)" stroke="currentColor"/>
<text x="160" y="27" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">요청 크기(헤더 포함) 128 KiB 기준</text>
<text x="160" y="43" text-anchor="middle" font-size="12" fill="currentColor">4단계 규칙: 미만 → brk 힙 · 이상 → mmap</text>
<line x1="160" y1="58" x2="160" y2="340" stroke="currentColor" stroke-dasharray="2 4"/>
<text x="82" y="76" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">3단계 · brk 힙</text>
<text x="238" y="76" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">4단계 · mmap</text>
<line x1="20" y1="112" x2="148" y2="112" stroke="var(--accent-color)" stroke-width="3"/>
<text x="20" y="104" font-size="12" font-weight="700" fill="currentColor">break</text>
<text x="146" y="104" text-anchor="end" font-size="12" fill="var(--accent-color)">✕ 못 내림</text>
<rect x="30" y="116" width="104" height="26" fill="var(--gold-soft)" stroke="currentColor"/>
<text x="82" y="133" text-anchor="middle" font-size="12" fill="currentColor">16 B live</text>
<rect x="30" y="142" width="104" height="190" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/>
<text x="82" y="230" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">1 MiB</text>
<text x="82" y="248" text-anchor="middle" font-size="12" fill="currentColor">free</text>
<line x1="30" y1="332" x2="134" y2="332" stroke="currentColor" stroke-width="2"/>
<rect x="176" y="96" width="124" height="236" fill="none" stroke="currentColor" stroke-dasharray="3 3"/>
<text x="238" y="114" text-anchor="middle" font-size="12" fill="var(--text-light)">주소 공간 공백</text>
<rect x="194" y="150" width="88" height="90" rx="3" fill="none" stroke="var(--accent-color)" stroke-dasharray="3 3" stroke-width="2"/>
<text x="238" y="192" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">1 MiB</text>
<text x="238" y="210" text-anchor="middle" font-size="12" fill="currentColor">매핑</text>
<line x1="238" y1="246" x2="238" y2="296" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#mlc-bm-arrow)"/>
<text x="238" y="318" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">munmap</text>
<g font-size="12" text-anchor="middle" fill="currentColor">
<text x="82" y="364">꼭대기만 반납 가능</text>
<text x="82" y="382">RSS 1124 KiB 유지</text>
<text x="238" y="364">이웃 무관 즉시 반납</text>
<text x="238" y="382">RSS 1128 → 100 KiB</text>
</g>
<text x="160" y="410" text-anchor="middle" font-size="12" fill="var(--text-light)">같은 데모: 1 MiB를 free, 16 B는 살아 있음</text>
</svg>
<figcaption>brk 힙에서는 위에 살아 있는 16바이트 하나가 1 MiB 반납을 막지만, mmap 블록은 munmap 한 번으로 바로 커널에 돌아간다.</figcaption>
</figure>

### 그럼 왜 전부 mmap하지 않나

원문은 이 질문에 정면으로 답한다. 실제로 그렇게 하는 할당기도 있고, glibc도 **arena**라는 추가 힙을 `mmap`으로 만들어 스레드들을 나눠 배치해 메인 힙 락 경합을 줄인다. 하지만:

- 별개의 매핑은 **연속성이 보장되지 않아** 그 틈을 가로질러 청크를 병합할 수 없다.
- `sbrk` 할당은 이미 가진 하나의 연속 영역을 밀어 올릴 뿐이다.
- 힙에 남은 free 청크는 페이지가 상주해 있어 **재사용 시 page fault가 없다.** 반면 새 매핑은 물리 메모리 없이 시작해 **쓰는 페이지마다 fault**를 낸다.

### 성능 비교: toy allocator 4종 vs glibc

벤치마크는 살아 있는 블록 4,000개를 유지하며, 매 단계 무작위 블록 하나를 free하고 무작위 크기의 대체 블록을 할당한 뒤 페이지마다 한 번씩 쓴다. 요청의 90%는 16~512바이트, 9%는 최대 16 KiB, 1%는 128~256 KiB이며, 새 프로세스에서 50만 단계를 `-O2`로 Intel Xeon E3-1230 v3에서 돌렸다. 종료 시점 살아 있는 데이터는 10.3 MiB다.

| 할당기 | 단계당 평균 시간 (µs) | anon RSS, 블록 살아 있을 때 (MiB) | anon RSS, 전부 free 후 (MiB) |
| --- | --- | --- | --- |
| my-bump-1 | 1.72 | 1425 | 1425 |
| my-freelist-2 | 5.12 | 17.8 | 17.8 |
| my-trim-3 | 11.2 | 14.5 | 0.188 |
| my-mmap-4 | 11.8 | 11.2 | 0.188 |
| glibc | 0.0789 | 19.0 | 19.0 |

- **bump**는 재사용을 안 하니 RSS가 전체 할당량 1425 MiB 그대로다.
- **freelist**는 RSS가 라이브 데이터에 근접(17.8 MiB)하지만, `my_malloc`의 탐색과 `insert_free`의 이웃 탐색으로 리스트를 두 번 훑는다.
- **trim**은 `my_free`마다 마지막 free 청크를 찾는 세 번째 순회가 붙는다. freelist·trim은 glibc보다 각각 **65배, 142배** 느리지만, trim은 전부 free 후 0.188 MiB만 남긴다.
- **mmap**은 큰 요청에 `mmap`을 불러 단계당 11.8 µs로 느려지지만, 블록이 살아 있을 때 RSS가 가장 낮다(11.2 MiB).

### glibc는 왜 이렇게 빠른가 — bins, tcache, 동적 mmap threshold

toy allocator의 느림은 긴 free list를 여러 번 훑는 데서 온다. glibc는:

- free 청크를 **크기별 리스트(bins)**로 나눠, 요청 크기에 맞는 리스트로 바로 간다.
- 작은 크기마다 free된 청크를 최대 **7개**까지 스레드 로컬 캐시 **tcache**에 보관했다가 같은 크기의 다음 요청에 즉시 돌려준다.

tcache는 glibc가 전부 free 후에도 19.0 MiB를 쥐고 있는 이유이기도 하다. 힙은 캐시된 청크를 "사용 중"으로 보므로, 꼭대기 근처에 캐시된 청크 하나가 break를 내리지 못하게 막는다. `GLIBC_TUNABLES`로 이를 확인할 수 있다.

| 설정 | 단계당 평균 시간 (µs) | anon RSS, 살아 있을 때 (MiB) | anon RSS, 전부 free 후 (MiB) |
| --- | --- | --- | --- |
| glibc (기본) | 0.0789 | 19.0 | 19.0 |
| `glibc.malloc.tcache_count=0` | 0.121 | 17.4 | 0.250 |
| `glibc.malloc.mmap_threshold=131072` | 0.843 | 12.1 | 5.85 |

tcache를 끄면 전부 free 후 0.250 MiB만 남지만 단계당 시간이 1.5배가 된다.

**mmap threshold**가 이 글의 마지막 열쇠다. 전체 실행에서 glibc는 `mmap`을 **51번** 부르는데, my-mmap-4는 **5,040번** 부른다. glibc는 **mmap된 청크를 free하면 threshold를 그 청크 크기로 올리기** 때문에, 이후의 큰 요청은 힙에서 처리된다. threshold를 128 KiB로 고정하면 큰 요청마다 syscall과 page fault를 다시 치르게 되어 glibc가 **10.7배** 느려진다.

```mermaid
flowchart TB
    subgraph DYN["glibc 기본 — 동적 threshold"]
        R1["큰 요청<br/>threshold 이상"] --> M1["mmap 경로<br/>syscall + 페이지마다 fault"]
        M1 --> F1["그 청크를 free"]
        F1 --> U1["threshold 상향<br/>= 해제된 청크 크기"]
        U1 --> R2["같은 크기의 다음 요청"]
        R2 --> H1["brk 힙 경로<br/>syscall·fault 절약"]
        H1 --> N1["전체 실행 mmap 51번"]
    end
    subgraph FIX["고정 threshold — mmap_threshold=131072"]
        R3["큰 요청"] --> M3["매번 mmap 경로"]
        M3 --> X3["요청마다 syscall + page fault<br/>단계당 10.7배 느려짐"]
    end
```

## 분석과 인사이트

여기서부터는 원문 요약이 아니라 내 해석이다.

### 1. brk와 mmap은 "속도 vs 반납 가능성"의 축 위에 있다

이 글에서 가장 값진 정리는 두 경로가 서로 다른 것을 최적화한다는 점이다.

| | `brk` 힙 | `mmap` 독자 매핑 |
| --- | --- | --- |
| 형태 | 하나의 연속 영역 | 주소 공간 아무 데나 놓이는 개별 매핑 |
| 재사용 | free 청크를 재사용, 이미 상주한 페이지라 fault 없음 | 매핑마다 새로 시작, 쓰는 페이지마다 fault |
| 병합 | 인접 청크 병합 가능 | 매핑 사이 병합 불가 |
| 반납 | **꼭대기만** 반납 가능 (live 청크가 막으면 불가) | `munmap`으로 **즉시, 이웃 무관** 반납 |
| 비용 | 대부분 userspace에서 끝남 | 할당·해제마다 syscall |

즉 "작은 건 brk, 큰 건 mmap"이라는 규칙은 단순한 크기 분류가 아니라, **작고 자주 오는 요청은 재사용 속도를, 크고 드문 요청은 반납 가능성을** 사겠다는 정책이다. 큰 블록 하나가 힙 한가운데 박혀 단편화를 만들면 비용이 크니 따로 떼어 두는 것이다.

### 2. 동적 threshold는 "적응형 캐시"다

glibc가 mmap된 청크를 free할 때 threshold를 올린다는 대목은 사소해 보이지만 설계적으로 흥미롭다. 프로그램이 큰 블록을 할당했다가 곧 free하는 패턴을 반복한다면, 그 크기는 사실 "일시적인 큰 블록"이 아니라 "자주 쓰는 작업 버퍼"라는 신호다. glibc는 이 신호를 보고 그 크기를 힙 경로로 끌어들여 syscall과 page fault를 아낀다. 원문의 51 vs 5,040번, 10.7배 차이는 이 휴리스틱의 값을 정확히 보여 준다. 참고로 기본 threshold가 128 KiB이고 동적 조정을 한다는 사실은 원문이 링크한 `mallopt(3)` man page에 문서화되어 있으며, `mallopt(3)`에 따르면 `M_MMAP_THRESHOLD`(또는 `M_TRIM_THRESHOLD`·`M_TOP_PAD`·`M_MMAP_MAX`)를 명시적으로 설정하면 이 동적 조정이 꺼진다. 원문의 `mmap_threshold=131072` 실험이 느려진 이유가 이것으로 읽힌다. 또 threshold는 해제된 mmap 청크가 현재 threshold보다 클 때만, 64비트 기준 최대 32 MiB까지 오르며, 이때 trim threshold도 그 두 배로 함께 올라 힙 꼭대기를 반납하는 일이 더 드물어진다.

### 3. "free 했는데 RSS가 안 줄어요"의 해부도

운영에서 가장 자주 받는 질문에 이 글이 명확한 답을 준다. 원인은 최소 세 겹이다.

- **꼭대기 제약**: live 청크 하나가 그 아래 free 공간 전체의 반납을 막는다(3단계 데모).
- **tcache 보유**: 캐시된 청크가 "사용 중"으로 취급되어 break를 붙잡는다(glibc 19.0 MiB).
- **동적 threshold**: 원래 mmap으로 갔을 큰 블록이 힙으로 들어오면서, `munmap`의 즉시 반납 이점을 잃는다(`mmap_threshold` 고정 시 전부 free 후 5.85 MiB로 줄어드는 것과 대비).

이건 메모리 누수가 아니라 **할당기가 일부러 쥐고 있는 메모리**다. RSS 그래프만 보고 누수라고 판단하기 전에 이 구분을 먼저 해야 한다.

### 4. 성능과 메모리는 공짜로 같이 얻을 수 없다

두 번째 표가 가장 교훈적이다. tcache를 끄면 메모리는 돌려주지만 1.5배 느려지고, threshold를 고정하면 RSS는 줄지만 10.7배 느려진다. 기본값 glibc는 메모리를 더 써서 속도를 산 지점에 서 있다. 원문의 결론 문장("malloc은 커널을 멀리하기 위해 메모리를 쓴다")이 정확히 이 트레이드오프를 요약한다. [메모리 레이턴시 글](/2026/11/01/its-the-memory-latency-stupid.html)에서 본 "더 많은 일을 해서 더 빨라지는" 역설처럼, 여기서는 "더 많은 메모리를 쥐어서 더 빨라진다."

### 5. 아쉬운 점

- 벤치마크는 **단일 스레드** 워크로드로 보인다. 원문이 arena를 언급하긴 하지만, 멀티스레드에서 arena 수와 단편화가 RSS를 키우는 문제(실무에서 jemalloc/mimalloc으로 갈아타는 흔한 이유)는 다루지 않는다.
- toy allocator 비교는 탐색 알고리즘(first-fit 선형 탐색)의 차이가 지배적이라, brk vs mmap 자체의 비용 차이와 섞여 있다. 원문도 느림의 원인을 리스트 순회로 명시하므로 해석에 주의가 필요하다.
- 결과는 특정 glibc 버전과 하드웨어(Xeon E3-1230 v3)에 묶인 값이다. 원문은 glibc 버전을 표기하지 않았다.

## 적용 포인트

- **syscall 수부터 세어 보라.** 할당이 의심되면 `strace -e trace=brk,mmap,munmap ./prog`로 실제 커널 호출 수와 크기를 본다. 대부분의 `malloc`은 syscall을 만들지 않는다는 사실을 직접 확인하게 된다.
- **누수와 "보유"를 구분하라.** RSS가 안 줄 때 `GLIBC_TUNABLES=glibc.malloc.tcache_count=0`으로 다시 돌려 보면 tcache 보유분인지 가늠할 수 있다(원문 실험처럼 대신 느려진다는 점을 감안).
- **mmap threshold는 함부로 고정하지 마라.** `glibc.malloc.mmap_threshold`를 고정하면 RSS는 줄 수 있지만 원문 워크로드에서는 10.7배 느려졌다. 바꾼다면 반드시 자기 워크로드로 측정 후 결정한다.
- **큰 버퍼의 수명 패턴을 의식하라.** 큰 블록을 자주 할당·해제하는 코드는 동적 threshold 때문에 힙으로 흘러들어 단편화를 만들 수 있다. 재사용 가능한 버퍼 풀로 바꾸는 편이 낫다.
- **장기 실행 서비스는 단편화를 지표로 본다.** live 데이터 대비 RSS 비율을 모니터링하고, 차이가 계속 벌어지면 할당 패턴이나 할당기 교체를 검토한다.
- **가상 크기에 놀라지 마라.** VSZ는 매핑된 주소일 뿐이고, 실제 비용은 쓰여서 상주한 페이지(RSS)다.

## 마무리

이 글은 `malloc`을 "메모리를 주는 함수"에서 **"커널 호출을 줄이기 위해 메모리를 쌓아 두는 정책 엔진"**으로 다시 보게 만든다. `brk`는 하나의 연속된 힙에서 빠른 재사용을, `mmap`은 독립 매핑으로 즉시 반납을 제공하고, glibc는 bins·tcache·동적 threshold로 그 사이에서 속도 쪽에 무게를 둔다. 할당기를 직접 네 번 다시 짜며 측정한 숫자들 덕분에 이 트레이드오프가 추상론이 아니라 손에 잡히는 감각으로 남는다. 메모리 문제를 디버깅해 본 적이 있다면 한 번은 꼭 따라 읽어 볼 만하다.

### 더 읽어보기

- [원문 — What is malloc doing, anyway? (Ben M. Andrew, 2026-11-08)](https://benmandrew.com/articles/what-is-malloc-doing-anyway)
- [glibc wiki — MallocInternals](https://sourceware.org/glibc/wiki/MallocInternals) — 원문이 추천하는 glibc 할당기 내부 설명(chunk·bins·arena·tcache)
- [mallopt(3) man page](https://man7.org/linux/man-pages/man3/mallopt.3.html) — `M_MMAP_THRESHOLD` 등 할당기 튜닝 파라미터
- [malloc_trim(3) man page](https://man7.org/linux/man-pages/man3/malloc_trim.3.html) — 힙의 빈 공간을 강제로 반납시켜 '보유'와 '누수'를 가려 보는 도구
- [brk(2) / sbrk(2) man page](https://man7.org/linux/man-pages/man2/brk.2.html) · [mmap(2) man page](https://man7.org/linux/man-pages/man2/mmap.2.html)
- [Python 메모리 구조와 객체 모델](/2025/10/19/python-memory-structure-and-object-model.html) — pymalloc의 Arena·Pool·Block 계층, 같은 "큰 덩어리를 받아 잘게 나누기" 전략
- [Python Memory Optimization](/2025/11/02/python-memory-optimization.html) — 애플리케이션 레벨에서 메모리 사용을 줄이는 방법
- [문제는 메모리 레이턴시야 — radix partitioning](/2026/11/01/its-the-memory-latency-stupid.html) — 메모리 계층을 실측으로 해부하는 또 다른 Systems-Programming 글
- [Rust 소유권(Ownership) 시스템 이해하기](/2026/01/05/rust-ownership.html) — 할당·해제 시점을 컴파일러가 정하는 언어의 메모리 모델
