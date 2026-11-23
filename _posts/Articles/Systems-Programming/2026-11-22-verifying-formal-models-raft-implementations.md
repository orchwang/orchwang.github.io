---
layout: post
title: "Raft '구현체'를 증명하다: AI·TLA+·Trace Validation으로 etcd-raft와 HashiCorp Raft 검증하기"
date: 2026-11-22
categories: [Articles, Systems-Programming]
tags: [articles, formal-verification, tla-plus, raft, distributed-systems, consensus, testing, antithesis, trace-validation]
published: true
excerpt: "Antithesis의 'Verifying formal models of Raft implementations'를 분석한다. AI·TLA+·trace validation으로 etcd-raft와 HashiCorp Raft의 안전성을 증명한 과정과 한계를 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="점선으로 그려진 설계 모델 경로 위에 구현 코드의 이동 기록이 점으로 겹쳐지고, 마지막 점 하나만 경로를 벗어나 경고 표시가 붙은 전쟁 지도" viewBox="0 0 640 280" xmlns="http://www.w3.org/2000/svg">
    <rect x="12" y="12" width="616" height="256" rx="6" fill="none" stroke="currentColor" stroke-width="2" opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1" opacity="0.15">
      <path d="M12 76H628M12 140H628M12 204H628M172 12V268M332 12V268M492 12V268"/>
    </g>
    <text x="30" y="40" font-size="14" fill="currentColor" font-family="sans-serif" opacity="0.8">SPEC · 설계 모델의 허용 경로</text>
    <path d="M60 200 L170 130 L290 170 L410 90 L540 120" fill="none" stroke="var(--secondary-color)" stroke-width="4" stroke-dasharray="10 8" stroke-linecap="round" stroke-linejoin="round"/>
    <g fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="3">
      <circle cx="60" cy="200" r="11"/><circle cx="170" cy="130" r="11"/><circle cx="290" cy="170" r="11"/><circle cx="410" cy="90" r="11"/><circle cx="540" cy="120" r="11"/>
    </g>
    <g fill="var(--accent-color)">
      <circle cx="60" cy="200" r="5"/><circle cx="170" cy="130" r="5"/><circle cx="290" cy="170" r="5"/><circle cx="410" cy="90" r="5"/>
    </g>
    <path d="M410 90 L480 215" fill="none" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round"/>
    <circle cx="480" cy="215" r="8" fill="var(--accent-color)"/>
    <text x="498" y="226" font-size="14" fill="currentColor" font-family="sans-serif">허용되지 않은 전이</text>
    <text x="30" y="254" font-size="14" fill="currentColor" font-family="sans-serif" opacity="0.8">TRACE · 코드가 남긴 실제 이동 기록</text>
  </svg>
  <figcaption>설계 모델이 그린 경로 위에 코드의 실행 기록을 겹쳐, 어긋나는 지점을 찾아낸다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Verifying formal models of Raft implementations
> - **출처**: Antithesis 블로그 — Rohan Padhye (Research fellow), Hillel Wayne (Developer educator) (antithesis.com)
> - **발행**: 2026-11-19 · 읽는 시간은 원문에 명시되지 않음 · 공개 아티팩트: `HashiCorp Raft formalized`, `etcd-raft formalized`
> - **원문 링크**: <https://antithesis.com/blog/2026/verifying-formal-models/>

분산 합의 구현체를 "텍스트북 Raft"가 아니라 **실제 프로덕션 코드 기준**으로 검증하려는 시도를 다루므로 Systems-Programming에 담는다.

## 한 줄 요약 (TL;DR)

Antithesis 팀은 **Claude Fable 5.2**로 소스 코드에서 TLA+ 모델을 추론하고, 결정론적 시뮬레이션 테스트 플랫폼에서 수집한 trace로 모델과 코드의 일치를 검증한 뒤, Lean(Veil)과 TLAPS로 etcd-raft와 HashiCorp Raft 각각의 안전성(safety)을 증명했다. 증명은 코드가 아니라 모델에 대한 것이며 일부 기능과 liveness는 제외된다는 점을 저자들도 분명히 밝힌다.

## 왜 이 글을 골랐나

Raft는 "검증된 프로토콜"로 알려져 있지만, 우리가 실제로 쓰는 것은 성능을 위해 변형되고 확장된 구현체다. 이 글은 "프로토콜이 맞다"와 "구현이 맞다" 사이의 간극을 어떻게 메우는지를 구체적인 워크플로로 보여 준다. 형식 검증과 테스트를 대립이 아니라 보완 관계로 다룬다는 점도 실무적으로 유용하다. 위키의 [Wait-free 알고리즘 입문](/2026/06/24/wait-free-algorithms-cpp.html)이나 [malloc 내부 동작 해부](/2026/11/11/what-is-malloc-doing-anyway.html)처럼 시스템 수준의 정확성에 관심 있는 독자에게 맞는다.

```mermaid
flowchart LR
    A["구현 코드<br/>etcd-raft · HashiCorp Raft"] -->|"계측 + 장애 주입"| B["구조화 이벤트 trace"]
    B --> C{"TLA+ 모델과 대조<br/>(Trace Validation)"}
    C -->|"불일치"| D["AI 진단 및 분류<br/>로깅 오류 · 모델 오류 · 진짜 버그"]
    D -->|"모델 정제 · 패치 7건"| A
    C -->|"일치"| E["TLC 경계 모델 체킹<br/>(>160만 상태)"]
    E --> F["Veil/Lean 반복 증명 +<br/>TLAPS 최종 직접 증명"]
```

## 핵심 내용

### 이미 Raft는 검증되지 않았나?

Raft 자체는 형식적으로 연구되고 증명되어 왔지만, 많은 구현체가 논문의 가정에서 벗어나거나, 성능을 위해 재설계하거나, 검증되지 않은 확장을 얹는다. 저자들의 올해 초 글에서는 Antithesis로 테스트한 주요 Raft 구현체 모두에서 버그를 찾았다고 한다. 따라서 프로토콜 증명은 구현체의 정확성을 보장하지 않는다.

이번 프로젝트는 핵심 Raft만이 아니라 두 프로덕션 라이브러리의 고유한 자료구조, 동시성 방식, 그리고 실제 확장 기능들을 함께 모델링했다.
- **두 라이브러리 공통 모델링 확장**: `pre-votes`, `snapshots`, `leadership transfers`
- **etcd-raft 전용 추가 모델링 확장**: 선형성(linearizability)을 위한 `read indexes`, 비동기 스토리지 쓰기(`async storage writes`), 그리고 Raft 논문에서 의도적으로 벗어난 `membership changes`

### 구현체를 형식 모델링하기

핵심 난제는 **추상화 수준**이다. 현재 도구는 프로덕션 분산 동시성 시스템을 어셈블리나 언어 의미론 수준에서 직접 추론하지 못한다. 단일 스레드 어셈블리 코드만 다루는 도구들(Anthropic/Theorem의 **OSS-Verify**, Google DeepMind의 **AlphaProof Code**)은 분산 동시성을 다루지 못한다.

그래서 저자들은 TLA+의 **상태 전이 수준**에서 작업하고, **Claude Fable 5.2**를 사용해 HashiCorp Raft와 etcd-raft의 구현 코드로부터 TLA+ 모델을 자동 추론한 뒤 안전성 속성을 수동으로 검토했다. 기존에도 etcd-raft 저장소에 trace validation용 TLA+ 모델이 있었지만 오래되었고 증명 용이성을 고려하지 않았으며, **Specular** 프로젝트가 만든 etcd-raft와 hashicorp-raft 모델 역시 trace validation 중심이라 2026년 11월 20일 기준 TLAPS 리더보드에서 미해결(unsolved) 상태로 남아 있었다. 연구진은 어떤 기능을 모델에 넣고 뺄지, 어떤 시나리오를 모델 체킹할지 수동으로 가이드를 주고, 자동 생성된 안전성 속성에 한 차례 정제(refinement)를 가했다.

### 모델과 소프트웨어의 대응: Trace Validation

모델이 코드와 대응함을 어떻게 아는가. 새로 출시한 **Antithesis 플러그인**으로 테스트 클러스터, 모델의 모든 기능을 건드리는 입력 생성 워크로드, 모델의 안전성 속성에 대응하는 어서션을 자동 구성하고, 장애 주입(네트워크 파티션, 노드 크래시)과 무작위 입력 아래서 다양한 스레드·메시지 인터리빙을 실행했다.

경량 trace validation 키트를 통해 계측된 소프트웨어가 TLA+ 상태 전이에 대응하는 구조화 로그 이벤트를 남기고, 각 실행의 trace를 TLA+ 모델과 대조한다. 불일치는 세 가지 중 하나를 뜻한다: trace 로깅 계측 오류, 모델링 오류, 시스템의 진짜 버그. AI 에이전트에게 Antithesis를 활용해 셋 중 무엇인지 진단하고 수렴할 때까지 반복하게 했다. 부록에서는 MongoDB의 논문 *eXtreme Modeling in Practice*에서 처음 공개 기술된 trace validation(trace checking)을 소개하며, `i`, `passed`, `failed`(`passed + failed == i`) 의사코드 스펙과 "sensor" 프로그램으로 `loop`/`passed`/`failed` 이벤트가 상태 시퀀스 `[(0,0,0), (1,0,0), (1,1,0), ...]`에 매핑되는 방식, 그리고 `NetworkTimeoutError`에서 `continue`를 추가한 코드 변경이 스펙에서 불가능한 `"loop loop"`(`[(0,0,0), (1,0,0), (2,0,0)]`) 시퀀스를 만들어 불일치가 잡히는 원리를 보여 준다.

<figure class="post-figure">
  <svg role="img" aria-label="위쪽에는 스펙이 허용하는 상태 전이 사슬, 아래쪽에는 코드가 내보낸 이벤트 시퀀스가 있고, 두 번째 이벤트까지는 대응되지만 세 번째 이벤트는 허용된 전이가 없어 경고가 표시된다" viewBox="0 0 640 260" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <marker id="tv-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker>
    </defs>
    <text x="24" y="28" font-size="14" fill="currentColor" font-family="sans-serif" opacity="0.8">스펙: 허용된 상태 전이</text>
    <g fill="none" stroke="var(--secondary-color)" stroke-width="2.5">
      <rect x="40" y="44" width="110" height="44" rx="6"/><rect x="240" y="44" width="110" height="44" rx="6"/><rect x="440" y="44" width="110" height="44" rx="6"/>
    </g>
    <g fill="currentColor" font-size="14" font-family="sans-serif" text-anchor="middle">
      <text x="95" y="72">상태 S0</text><text x="295" y="72">상태 S1</text><text x="495" y="72">상태 S2</text>
    </g>
    <g stroke="currentColor" stroke-width="2" marker-end="url(#tv-arrow)">
      <path d="M150 66H236"/><path d="M350 66H436"/>
    </g>
    <text x="24" y="150" font-size="14" fill="currentColor" font-family="sans-serif" opacity="0.8">코드: 계측된 이벤트 시퀀스</text>
    <g fill="var(--accent-color)">
      <circle cx="95" cy="190" r="10"/><circle cx="295" cy="190" r="10"/>
    </g>
    <circle cx="495" cy="190" r="10" fill="none" stroke="var(--accent-color)" stroke-width="3"/>
    <g stroke="currentColor" stroke-width="2" marker-end="url(#tv-arrow)">
      <path d="M107 190H281"/><path d="M307 190H481" stroke-dasharray="6 5"/>
    </g>
    <g stroke="var(--secondary-color)" stroke-width="1.5" stroke-dasharray="3 4" opacity="0.9">
      <path d="M95 90V178"/><path d="M295 90V178"/>
    </g>
    <text x="495" y="130" font-size="14" fill="var(--accent-color)" font-family="sans-serif" text-anchor="middle">경고</text>
    <text x="495" y="226" font-size="14" fill="currentColor" font-family="sans-serif" text-anchor="middle">금지된 시퀀스</text>
    <text x="195" y="228" font-size="14" fill="currentColor" font-family="sans-serif" text-anchor="middle">대응 확인</text>
  </svg>
  <figcaption>이벤트가 스펙의 전이 경로에 놓이면 통과, 허용되지 않은 전이가 나오면 불일치로 보고된다.</figcaption>
</figure>

### 불변식, 모델 체킹, 버그 수정

검증 대상은 Raft 논문의 네 가지 안전성 속성이다.
- **Election Safety**: 주어진 term에서 최대 한 명의 리더만 선출된다.
- **Log Matching**: 두 로그의 같은 인덱스에 같은 term의 엔트리가 있으면, 그 인덱스까지의 모든 엔트리가 일치한다.
- **Leader Completeness**: 리더의 로그는 이전 term들에서 커밋된 모든 엔트리를 포함한다.
- **State Machine Safety**: 어떤 두 노드도 같은 인덱스에 서로 다른 엔트리를 상태 머신에 적용하지 않는다(상태 머신 자체는 모델링하지 않음).

모델 체킹(TLC), trace validation, 모델 정제, 소프트웨어 패치를 모델과 코드가 일치할 때까지 반복했다. TLC는 AI가 합성한 작은 경계 인스턴스(보통 노드 3개, 클라이언트 값 1개, 몇 개의 리더 선출 term, 몇 개의 로그 엔트리, 비행 중인 네트워크 메시지 소수)를 전수 검사했고 상태 공간은 160만 개를 넘었다(더 큰 문제는 무작위 시뮬레이션으로 검사). `pre-vote`나 `snapshotting` 활성/비활성 조합도 함께 체크했다. 모델링 전에 정적 분석과 AI로 버그 시나리오부터 찾았던 Specular와 달리, 이 접근은 전체 설계의 안전성을 증명하는 일반 모델을 목표로 삼았다.

이 과정에서 기존에 알려진 미해결 이슈(`hashicorp/raft#695`, `etcd-io/raft#551`)와 새로 발견한 이슈(`hashicorp/raft#746`, `etcd-io/raft#558`), 그리고 안전성을 깨지는 않는 추가 크래시 버그 몇 건이 드러났고, 내부 저장소에서 두 구현체에 걸쳐 **총 7개의 패치**가 적용되었다.

### 증명, 보증, 한계

경계가 있는 모델 체킹 다음에는 **무한 입력 크기에 대한 수학적 증명**으로 넘어갔다. 두 가지 도구를 모두 사용했고 증명 작성은 **Claude Fable 5.2**에 위임했다.
1. **TLA+ → Veil 변환 및 Lean 증명**: Veil의 공식 `tla-to-veil` LLM 스킬로 모델을 변환하고, 기존 저장된 인스턴스들 위에서 TLC와 Veil 자체 모델 체커로 경계 동등성 검사(bounded equivalence checking)를 수행해 변환을 검증했다. Lean의 대화형 전술(interactive tactic) 패러다임, 예측 가능한 성능, 커널이 검사하는 영속적 증명 항 덕분에 반복적인 모델 정제 루프의 피드백 엔진으로 쓰기 좋았다.
2. **증명 실패가 찾아낸 심층 버그와 Antithesis를 활용한 중간 불변식 검증**: 한 번은 구현된 그대로의 **etcd-raft 멤버십 변경 모델**이 증명되지 않았는데, 이를 통해 경계 모델 체킹의 상태 공간 바깥에 트리거가 있는 복잡한 버그를 찾아냈고 Antithesis 플러그인으로 반례 재현 워크로드를 합성할 수 있었다. 또한 까다로운 증명 구간에서 Claude가 가설로 세운 여러 중간 불변식(intermediate invariants)을 Antithesis 테스트 런타임 어서션으로 빠르게 검증해 실패하는 후보를 즉시 폐기했다.
3. **TLAPS 최종 직접 증명과 뮤테이션 테스팅**: Lean 증명과 trace validation이 모두 수렴한 뒤 스펙을 동결하고, 에이전트에게 TLA+ 스펙 자체에서 **TLAPS**로 같은 불변식을 직접 다시 증명하게 해 번역 과정의 의심을 제거했다. 나아가 보증을 강화하기 위해 ① 스펙을 변이시켜 증명이 깨지는지, ② 저장된 테스트 로그를 변이시켜 trace validation이 실패하는지, ③ 소프트웨어 자체를 변이시켜 모든 검사가 깨지는지 확인하는 **3단계 뮤테이션 테스팅(mutation testing)**을 수행했다.
4. **비용**: End-to-end로 각 라이브러리당 **Claude Fable 토큰 1,200달러 미만**, **Antithesis 컴퓨트 약 2,000시간**(Antithesis Teams 월 선불 기본 제공량보다 적은 수준)이 들었다.

한계도 명확히 밝힌다.
- 증명은 코드 자체가 아닌 **구현체의 형식 모델**에 대한 것이다.
- 로컬 영속 저장소로 테스트에서 **BoltDB**를 썼으며, 개별 쓰기(로그 엔트리 하나나 raft 상태 튜플)가 찢어지거나(torn) 손상되지 않는다고 가정한다(두 쓰기 사이의 크래시는 허용).
- **모델링에서 제외한 기능**: 벽시계(wall-clock) 타이밍에 의존하는 etcd-raft의 `lease-based reads`, 버그가 매우 많기로 알려진 hashicorp-raft의 `async heartbeats`, 그리고 코어 버그 패치만으로도 지쳐서 제외한 hashicorp-raft의 `membership changes`.
- 안전성(safety)만 다루고 **liveness는 다루지 않는다**.

### 앞으로: 추상화 격차라는 과제

Hillel Wayne은 Antithesis를 "퍼징 회사라기보다 **correctness company**"로 본다며, 정적 타입에서 테스트 입력을 유도한 최초의 property-based 테스팅 프레임워크 **QuickCheck**처럼 형식 기법과 테스팅이 서로의 약점을 보완하고 강점을 증폭해야 한다고 말한다. 또한 고수준 시스템 윤곽만 설명할 줄 아는 사용자에게 trace validation이 그것을 테스트할 속성(property)으로 바꿔 줄 가능성도 짚는다.

다만 이번 작업은 초기 연구 프로젝트다. Go 코드 줄과 TLA+ 줄 사이에 가까운 상관관계가 있을 만큼 코드와 스펙의 추상화 수준이 비슷해서 trace 매핑이 쉬웠지만, 현실의 많은 스펙은 ① 현실 시스템에서 불가능한 비결정적 선택을 하거나 ② 핵심 설계와 무관한 구현 세부를 생략하기 때문에 **코드보다 두 단계 높은 추상화 수준**에 놓인다. 저자들은 이번 성과를 "쥐에게서 약효를 확인했지만 아직 사람 임상은 하지 않은 것"에 비유한다.

## 분석과 인사이트

이 글에서 가장 인상적인 것은 **trace validation과 뮤테이션 테스팅이 형식 검증의 "마지막 1마일"을 테스트 인프라로 푼다**는 점이다. 코드 자체를 증명하는 대신, 장애 주입이 포함된 결정론적 시뮬레이션 실행에서 얻은 trace를 모델과 대조하고, 스펙·로그·코드를 각각 비틀어 보는 3중 뮤테이션 테스팅으로 모델과 검증 파이프라인의 충실도를 함께 다진다. 증명은 설계를, trace는 구현과 설계의 일치를 담당하는 분업이다.

AI(Claude Fable 5.2)의 활용 방식도 매우 실용적이다. AI가 "증명을 알아서 끝낸다"가 아니라, 코드에서 TLA+ 초안을 추론하고, 불일치 원인을 진단하고, Lean/TLAPS 증명을 위한 중간 불변식 후보를 던지면, **Antithesis 런타임 어서션이 틀린 보조정리를 초기에 쳐내고 TLC·Lean·TLAPS 커널이 최종 판정**을 내린다. 환각이 있어도 기계적 검사기가 심판이므로 보증이 훼손되지 않는다.

주의할 점은 이 글이 벤더 블로그라는 점과, 저자들 스스로 강조하듯 **코드와 스펙이 1:1에 가깝게 대응하는 프로토콜 라이브러리**였기에 가능했다는 점이다. 스펙이 코드보다 두 단계 이상 추상화된 일반 비즈니스 시스템에서는 trace 매핑 자체가 큰 난제로 남는다. 또한 `async heartbeats`나 hashicorp-raft의 `membership changes`, etcd-raft의 `lease-based reads`처럼 현업에서 장애를 자주 일으키는 기능들이 범위에서 빠졌고 liveness가 제외되었다는 점도 결과를 읽을 때 염두에 두어야 한다.

<figure class="post-figure">
  <svg role="img" aria-label="위에서 아래로 프로토콜 증명, 모델 증명, trace 일치, 구현 코드의 네 층이 쌓여 있고 각 층이 보장하는 것과 비어 있는 부분이 표시된 보증 계층도" viewBox="0 0 640 300" xmlns="http://www.w3.org/2000/svg">
    <g stroke="currentColor" stroke-width="2" fill="var(--bg-panel)">
      <rect x="20" y="16" width="260" height="56" rx="6"/>
      <rect x="20" y="82" width="260" height="56" rx="6"/>
      <rect x="20" y="148" width="260" height="56" rx="6"/>
      <rect x="20" y="214" width="260" height="56" rx="6"/>
    </g>
    <g fill="var(--secondary-color)" opacity="0.35">
      <rect x="21" y="83" width="6" height="54"/><rect x="21" y="149" width="6" height="54"/>
    </g>
    <g fill="currentColor" font-family="sans-serif" font-size="15" font-weight="bold">
      <text x="40" y="49">프로토콜 증명</text>
      <text x="40" y="115">모델 증명 · Lean, TLAPS</text>
      <text x="40" y="181">trace 일치 · 테스트</text>
      <text x="40" y="247">구현 코드</text>
    </g>
    <g stroke="currentColor" stroke-width="1.5" marker-end="url(#ly-arrow)" opacity="0.7">
      <path d="M150 74V80"/><path d="M150 140V146"/><path d="M150 206V212"/>
    </g>
    <defs>
      <marker id="ly-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10z" fill="currentColor"/></marker>
    </defs>
    <g fill="currentColor" font-family="sans-serif" font-size="14">
      <text x="310" y="40">보장: 논문 속 Raft 설계</text>
      <text x="310" y="58" opacity="0.75">빈틈: 구현체는 가정에서 벗어남</text>
      <text x="310" y="106">보장: 모델의 안전성, 무한 입력</text>
      <text x="310" y="124" opacity="0.75">빈틈: 코드가 아닌 모델, liveness 제외</text>
      <text x="310" y="172">보장: 관찰한 실행은 모델과 일치</text>
      <text x="310" y="190" opacity="0.75">빈틈: 관찰되지 않은 경로는 통계적 보증</text>
      <text x="310" y="238">대상: etcd-raft, HashiCorp Raft</text>
      <text x="310" y="256" opacity="0.75">직접 증명되지 않음</text>
    </g>
  </svg>
  <figcaption>각 층이 보장하는 범위와 비어 있는 부분 — 증명은 설계를, trace는 설계와 구현의 일치를 맡는다.</figcaption>
</figure>

## 적용 포인트

- 분산 시스템의 핵심 안전성 불변식을 먼저 명제(Election Safety, Log Matching 등)로 적고, TLC 같은 도구로 작은 경계 인스턴스(노드 3개, 값 1개, 몇 개 term)부터 전수 체크해 본다.
- 코드에 상태 전이 대응 구조화 로그를 심고, 장애 주입 테스트에서 나온 trace가 스펙의 허용 전이를 벗어나는지 검사하는 trace validation을 도입한다.
- 불일치가 나오면 ① 로깅 계측 오류, ② 모델링 오류, ③ 실제 코드 버그의 세 가지로 분류해 모델과 코드를 함께 수렴시킨다.
- 증명이나 모델 체킹 과정에서 AI가 제안한 보조 불변식은 곧장 증명에 쓰기 전에 테스트 런타임 어서션으로 먼저 걸러낸다.
- 스펙, 저장된 로그, 코드를 각각 고의로 망가뜨려 검증 파이프라인이 실제로 실패를 잡아내는지(뮤테이션 테스팅) 확인하고, 제외된 기능과 환경 가정(단일 쓰기 원자성 등)을 README에 명시한다.

## 마무리

이 글은 "Raft는 이미 증명됐다"는 통념과 "구현체는 여전히 버그가 나온다"는 현실 사이의 간극을 Claude Fable 5.2, TLA+/Veil/Lean/TLAPS, 그리고 Antithesis 기반 trace validation으로 좁힌 연구 프로토타입을 소개한다. 추상화 격차와 미모델링 기능이라는 과제가 남아 있지만, 형식 증명과 시뮬레이션 테스팅을 하나의 피드백 루프로 묶어 설계와 구현을 함께 보증하는 방법론은 분산 시스템 엔지니어가 참고할 가치가 크다.

### 더 읽어보기

- [원문 — Verifying formal models of Raft implementations](https://antithesis.com/blog/2026/verifying-formal-models/)
- [C++ Wait-free 알고리즘 입문](/2026/06/24/wait-free-algorithms-cpp.html) — 동시성 알고리즘의 진행 보장과 정확성을 다루는 글
- [malloc은 도대체 무슨 일을 하는가](/2026/11/11/what-is-malloc-doing-anyway.html) — 시스템 수준 동작을 정확히 이해하려는 같은 계열의 글
- [Rust가 개발자로서의 나를 바꾼 방식](/2026/11/17/how-rust-changed-me.html) — 컴파일러 검증으로 정확성을 확보하는 또 다른 접근
