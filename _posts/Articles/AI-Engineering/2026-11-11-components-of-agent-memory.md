---
layout: post
title: "에이전트 메모리의 구성 요소: 세션을 넘는 메모 노트와 '꿈꾸기(dreaming)' (Anthropic, Lance Martin)"
date: 2026-11-11
categories: [Articles, AI-Engineering]
tags: [articles, ai, claude, agent-memory, context-engineering, agent-harness, evaluation, benchmark]
published: true
excerpt: "Anthropic 엔지니어링 팀(Lance Martin)의 'The components of agent memory'를 정리한다. 세션을 넘어 남는 메모리 노트, 로그를 되짚어 메모리를 고치고 위키를 짓는 오프라인 과정 '꿈꾸기(dreaming)', CL-Bench·Pokémon·문서 위키 실험 결과를 살펴보고, 하니스·컨텍스트 엔지니어링에 주는 시사점을 짚는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="낮과 밤으로 나뉜 에이전트 메모리. 위쪽 낮 패널에서는 세션 중의 에이전트가 일하며 트랜스크립트 두루마리를 쌓고, 그 자리에서 판단해 메모 노트를 직접 적는다. 아래쪽 밤 패널에서는 꿈꾸기가 펼친 트랜스크립트와 노트를 대조해 틀린 줄을 지우고 고친 뒤, 노트들을 링크로 엮어 작은 위키 지도를 만든다." viewBox="0 0 320 400" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>삶은 앞으로, 이해는 뒤로: 세션 중의 메모와 세션 밖의 꿈꾸기</title>
  <defs>
    <marker id="cam-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="cam-hdr-arrow-acc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="24" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">삶은 앞으로, 이해는 뒤로</text>
  <!-- day panel -->
  <rect x="8" y="38" width="304" height="162" rx="8" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.35"/>
  <circle cx="290" cy="60" r="10" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.5"/>
  <text x="20" y="60" font-size="13" font-weight="700" fill="currentColor">낮 · 세션 중</text>
  <text x="20" y="78" font-size="12" fill="var(--text-light)">일하며 로그를 남기고, 메모를 적는다</text>
  <!-- agent -->
  <rect x="40" y="104" width="32" height="26" rx="5" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
  <circle cx="50" cy="116" r="2.2" fill="currentColor"/>
  <circle cx="62" cy="116" r="2.2" fill="currentColor"/>
  <rect x="34" y="132" width="44" height="38" rx="6" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
  <line x1="84" y1="146" x2="120" y2="146" stroke="currentColor" stroke-width="1.5" marker-end="url(#cam-hdr-arrow)"/>
  <!-- transcript scrolls -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.3">
    <rect x="128" y="112" width="84" height="16" rx="3"/>
    <rect x="128" y="134" width="84" height="16" rx="3"/>
    <rect x="128" y="156" width="84" height="16" rx="3"/>
  </g>
  <g stroke="var(--text-light)" stroke-width="1.2">
    <line x1="136" y1="120" x2="200" y2="120"/>
    <line x1="136" y1="142" x2="192" y2="142"/>
    <line x1="136" y1="164" x2="204" y2="164"/>
  </g>
  <text x="170" y="190" text-anchor="middle" font-size="12" fill="currentColor">트랜스크립트</text>
  <!-- memory note -->
  <path d="M74,102 Q150,84 236,108" fill="none" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#cam-hdr-arrow-acc)"/>
  <rect x="236" y="106" width="60" height="64" rx="4" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.5"/>
  <g stroke="currentColor" stroke-width="1.2">
    <line x1="244" y1="122" x2="288" y2="122"/>
    <line x1="244" y1="136" x2="282" y2="136"/>
    <line x1="244" y1="150" x2="286" y2="150"/>
  </g>
  <text x="266" y="190" text-anchor="middle" font-size="12" fill="currentColor">메모 노트</text>
  <!-- night panel -->
  <rect x="8" y="212" width="304" height="180" rx="8" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.35"/>
  <circle cx="290" cy="234" r="10" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.5"/>
  <circle cx="296" cy="230" r="9" fill="var(--bg-light)"/>
  <text x="20" y="234" font-size="13" font-weight="700" fill="currentColor">밤 · 꿈꾸기</text>
  <text x="20" y="252" font-size="12" fill="var(--text-light)">로그를 되짚어 고치고 엮는다</text>
  <!-- unrolled transcript -->
  <rect x="22" y="272" width="86" height="88" rx="2" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.3"/>
  <rect x="18" y="266" width="94" height="8" rx="4" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.2"/>
  <rect x="18" y="358" width="94" height="8" rx="4" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.2"/>
  <g stroke="var(--text-light)" stroke-width="1.2">
    <line x1="30" y1="288" x2="98" y2="288"/>
    <line x1="30" y1="300" x2="92" y2="300"/>
    <line x1="30" y1="324" x2="96" y2="324"/>
    <line x1="30" y1="336" x2="88" y2="336"/>
    <line x1="30" y1="348" x2="94" y2="348"/>
  </g>
  <line x1="30" y1="312" x2="98" y2="312" stroke="var(--accent-color)" stroke-width="2.4"/>
  <text x="65" y="384" text-anchor="middle" font-size="12" fill="currentColor">트랜스크립트</text>
  <line x1="114" y1="314" x2="138" y2="314" stroke="currentColor" stroke-width="1.5" marker-end="url(#cam-hdr-arrow)"/>
  <!-- corrected note -->
  <rect x="146" y="278" width="66" height="76" rx="4" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.5"/>
  <line x1="154" y1="296" x2="202" y2="296" stroke="currentColor" stroke-width="1.2"/>
  <line x1="152" y1="296" x2="204" y2="296" stroke="var(--accent-color)" stroke-width="2" transform="rotate(-8 178 296)"/>
  <line x1="154" y1="314" x2="190" y2="314" stroke="var(--accent-color)" stroke-width="2"/>
  <path d="M193,312 L197,317 L205,307" fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <line x1="154" y1="332" x2="200" y2="332" stroke="currentColor" stroke-width="1.2"/>
  <text x="179" y="384" text-anchor="middle" font-size="12" fill="currentColor">노트 교정</text>
  <line x1="218" y1="314" x2="238" y2="314" stroke="currentColor" stroke-width="1.5" marker-end="url(#cam-hdr-arrow)"/>
  <!-- wiki map -->
  <g stroke="currentColor" stroke-width="1.2" stroke-opacity="0.7">
    <line x1="262" y1="290" x2="296" y2="298"/>
    <line x1="262" y1="290" x2="276" y2="322"/>
    <line x1="296" y1="298" x2="276" y2="322"/>
    <line x1="276" y1="322" x2="254" y2="346"/>
    <line x1="276" y1="322" x2="298" y2="346"/>
    <line x1="254" y1="346" x2="298" y2="346"/>
  </g>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5">
    <circle cx="262" cy="290" r="6"/>
    <circle cx="296" cy="298" r="6"/>
    <circle cx="254" cy="346" r="6"/>
    <circle cx="298" cy="346" r="6"/>
  </g>
  <circle cx="276" cy="322" r="7" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.5"/>
  <text x="276" y="384" text-anchor="middle" font-size="12" fill="currentColor">위키</text>
</svg>
<figcaption>낮에는 일하며 로그와 메모를 남기고, 밤에는 그 로그를 되짚어 메모를 고치고 위키로 엮는다.</figcaption>
</figure>

## 원문 정보

> - **제목**: The components of agent memory
> - **출처**: Anthropic Engineering — 글 Lance Martin, 편집 Caitlin Love·Tom Chivers·Rebecca Hiscott·Jake Eaton·Blake Wilson, 그림 Monika Tuchowska ([anthropic.com](https://www.anthropic.com/))
> - **발행**: 2026-11-06 · 약 16분 분량 (본문 약 4,000단어 기준 추정)
> - **원문 링크**: <https://www.anthropic.com/research/components-of-agent-memory>
> - **함께 소개된 자료**: [Dreaming 쿡북](https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow) · [Knowledge wiki 퀵스타트](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki)

에이전트에게 "기억"을 어떻게 줄 것인가를 모델 제작사가 직접 실험 데이터와 함께 정리한 글이다. 하니스·컨텍스트 엔지니어링 관점에서 읽을거리가 많아 AI-Engineering에 담는다. 아래 수치는 모두 원문 본문과 그림 설명(alt text)에 나온 값만 옮겼다.

## 한 줄 요약 (TL;DR)

에이전트 메모리는 **세션 중에 쓰는 메모 노트**(무엇이 중요한지 그 자리에서 판단해 적는 "예측")와 **세션 밖에서 로그를 되짚어 메모리를 고치고·짓고·끌어올리는 꿈꾸기(dreaming)** 두 축으로 나뉜다. 최신 Claude 모델은 무엇을 기억할지 스스로 꽤 잘 판단하므로 규칙을 강제하기보다 메모리의 *목적*만 알려주는 편이 낫고, 꿈꾸기는 판단이 틀리거나 낡은 메모를 원본 트랜스크립트로 검증해 바로잡는 안전망 역할을 한다.

## 왜 이 글을 골랐나

이 위키는 최근 에이전트 메모리를 여러 각도에서 다뤘다. [Memory Tax](/2026/10/29/memory-tax-agent-memory-net-value.html)는 "많은 메모리 시스템이 원본을 그대로 검색하는 RAG를 못 이긴다"고 계산서를 내밀었고, [Google의 Sleep 프레임워크](/2026/10/31/sleep-framework-llm-continual-learning.html)는 가중치 수준에서 "잠과 꿈"으로 연속 학습을 풀었다. 이번 글은 그 사이에 있다. 가중치는 건드리지 않고 **컨텍스트로 읽히는 파일 메모리**만으로, 그것도 프로덕트(Claude Managed Agents, Claude Code)에 실제로 들어간 형태로 "무엇을 언제 어떻게 기억하나"를 다룬다.

특히 실무자에게 와닿는 것은 세 가지다. 첫째, 메모리 지시를 **얼마나 구체적으로 줄지**에 대한 실험값(규칙을 주면 오히려 이득이 줄어드는 경우). 둘째, 매 세션 주입되는 컨텍스트를 **작게 유지해야 하는 이유**와 Claude Code가 실제로 쓰는 상한. 셋째, 위키 같은 메모리 표현이 **언제 이득이고 언제 쓸모없는지**의 경계.

```mermaid
flowchart TB
    S["세션 (작업 중)"]
    subgraph H["메모리 계층"]
        direction TB
        L4["④ 주입 컨텍스트<br/>매 세션 로드 · 작게 유지"]
        L3["③ 메모리 표현<br/>위키 등"]
        L2["② 메모리 노트<br/>Claude가 쓴 관찰"]
        L1["① 트랜스크립트<br/>검색 가능한 이벤트 로그"]
    end
    D["꿈꾸기 (Dreaming)<br/>세션 밖에서 로그를 되짚음"]
    N["다음 세션"]
    S -- "그 자리에서 판단해 적는다" --> L2
    S -- "로그를 남긴다" --> L1
    L1 -- "ground truth" --> D
    D -- "고치기" --> L2
    D -- "짓기" --> L3
    D -- "끌어올리기" --> L4
    L4 -- "미리 로드" --> N
```

## 핵심 내용

### 출발점: "삶은 앞으로 살지만, 이해는 뒤로 한다"

원문은 키르케고르의 말로 시작한다. 사람은 해마(hippocampus)가 경험을 그때그때 빠르게 기록하지만, 그중 일부만 장기 지식이 된다. 그 공고화(consolidation)의 상당 부분은 잠이나 조용한 휴식처럼 **뇌가 오프라인일 때** 해마가 최근 경험을 재생(replay)하며 신피질로 옮기는 과정에서 일어난다고 여겨진다.

에이전트 메모리도 같은 분업을 할 수 있다는 것이 글의 뼈대다. 에이전트는 작업을 로그·트랜스크립트로 남긴다. Letta와 UC Berkeley 연구진이 제안한 **sleep-time compute**(상호작용 사이의 유휴 시간에 기존 컨텍스트를 재조직)의 발상을 메모리에 적용하면, 에이전트가 로그를 되짚어 실수를 고치고 새 노트와 표현을 만드는 과정을 만들 수 있다. 이것을 흔히 **꿈꾸기(dreaming)**라 부른다. 원문은 꿈꾸기가 하는 일을 네 가지로 든다: 실수 교정, 노트 작성, 새 메모리 표현 구축, 다음 세션에 미리 로드할 내용 결정.

### 정의: 무엇을 "에이전트 메모리"라 부르나

원문의 정의는 좁고 명확하다. 에이전트 메모리는 **Claude가 경험(사용자와의 상호작용, 맡은 작업)에서 얻어 세션 사이에 보존하는 지식이며, 나중에 읽을 수 있는 컨텍스트로 저장된 것**이다. 다음은 명시적으로 제외한다.

- 가중치 변화 (학습으로 정해지는 내부 파라미터)
- in-context learning (한 대화 안에서 얻는 지식)
- compaction (오래된 턴을 Claude가 쓴 요약으로 대체해 새 컨텍스트 창에서 계속 일하게 하는 것)

사람의 뇌에서 경험 전후의 화학 신호가 기억에 "중요" 표시를 하고 표시된 기억이 더 자주 재생되듯, Claude도 세션 로그에서 **두드러진(salient) 사건에 태그**를 달거나 **메모리 저장소(예: 메모 노트 폴더)에 기록**할 수 있다. 문제는 다음에 무슨 일이 올지 모르는 상태에서 무엇이 중요한지 어떻게 아느냐다.

### 메모리 노트는 "미래가 무엇을 필요로 할지에 대한 예측"이다

원문의 핵심 문장 중 하나다. 규칙을 적는다는 것은 그 패턴이 다시 쓰일 것이라는 예측이고, 검증된 사실을 적는다는 것은 미래 세션의 에이전트가 그 사실을 다시 확인하지 않고 믿어도 된다는 예측이다. 그리고 Claude는 이 예측을 점점 잘하게 되었다고 말한다.

### CL-Bench: 모델 세대별로 "학습 루프"가 닫히는 과정

**Continual Learning Bench (CL-Bench) 1.0**은 메모리를 활용해 장기 과제를 푸는 능력을 재는 벤치마크다. 여기서 쓴 과제는 데이터베이스를 조회해 일련의 질문에 답하는 것이다. Claude가 답하면 정답을 알려주고, Claude는 다음 질문을 위해 메모리를 쓸 수 있다. 실행은 Claude Managed Agents로 했고, **매 질문을 새 세션에서 시작하되 세션 간에 유지되는 메모리 디렉터리만 읽을 수 있게** 했다.

이상적인 학습 루프는 "틀림 기록 → 원인 가설 → 가설 검증 → 규칙화"다. 모델별로 이 루프를 어디까지 닫았는지가 갈렸다.

| 모델 | 메모리 디렉터리에서 관찰된 행동 |
| --- | --- |
| Sonnet 4.6 | 오답 원인에 대한 가설까지는 만든다. 검증되지 않은 추측을 여러 개 담은 파일이 흩어져 있음 |
| Opus 4.7 | 노트를 하나의 참조 문서로 통합하고, 확인된 사실과 미확인 사실을 표시하기 시작 |
| Sonnet 5 | 채점기가 확인한 답을 confirmed로 표시하고, 틀렸을 때 정정 기록을 남김 |
| Opus 5 | **처음으로 루프를 닫음.** 대부분의 항목에 규칙(과 그것이 참임을 아는 근거), 이전 질문의 답, 발견한 함정에 대한 명확한 경고가 담김 |
| Opus 5.5 · Sonnet 5.5 | Opus 5처럼 루프를 닫고, 검증된 규칙을 메모리에 남김 |

원문 그림 3에 실린 평균 보상(mean reward)은 다음과 같다 (stateless 기준선 → 메모리 저장소 사용).

| 모델 | 기준선 | 메모리 사용 |
| --- | --- | --- |
| Opus 5.5 | 0.655 | 0.838 |
| Sonnet 5.5 | 0.644 | 0.833 |
| Opus 5 | 0.564 | 0.828 |
| Opus 4.7 | 0.383 | 0.700 |
| Sonnet 5 | 0.306 | 0.610 |
| Sonnet 4.6 | 0.330 | 0.364 |

원문 표현대로 Opus 5.5와 Sonnet 5.5는 메모리를 썼을 때 Opus 5와 거의 같은 점수이고, 메모리 없는 기준선은 조금 더 높다. 눈에 띄는 것은 Sonnet 4.6이다. 메모리를 줘도 거의 오르지 않는다(0.330 → 0.364). 내 해석으로는, 루프를 닫지 못하면 메모리가 있어도 소용이 없다는 뜻이다.

<figure class="post-figure">
<svg role="img" aria-label="CL-Bench 1.0 모델별 평균 보상. 각 모델마다 메모리 없는 기준선과 메모리 저장소 사용 시 점수를 막대 두 개로 비교한다. Opus 5.5: 0.655에서 0.838, 학습 루프 단계 루프 닫음. Sonnet 5.5: 0.644에서 0.833, 학습 루프 단계 루프 닫음. Opus 5: 0.564에서 0.828, 학습 루프 단계 처음으로 루프 닫음. Opus 4.7: 0.383에서 0.700, 학습 루프 단계 통합 · 확인 표시. Sonnet 5: 0.306에서 0.610, 학습 루프 단계 confirmed · 정정 기록. Sonnet 4.6: 0.330에서 0.364, 학습 루프 단계 가설까지. Sonnet 4.6만 거의 오르지 않고, Opus 5 이후 모델은 0.83 안팎으로 모인다." viewBox="0 0 320 448" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>CL-Bench 1.0: 기준선 대비 메모리 사용 시 평균 보상과 학습 루프 도달 단계</title>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">CL-Bench 평균 보상</text>
  <rect x="20" y="36" width="14" height="10" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="40" y="46" font-size="12" fill="currentColor">기준선 (stateless)</text>
  <rect x="170" y="36" width="14" height="10" fill="var(--accent-color)"/>
  <text x="190" y="46" font-size="12" fill="currentColor">메모리 사용</text>
  <!-- Opus 5.5 -->
  <text x="20" y="76" font-size="13" font-weight="700" fill="currentColor">Opus 5.5</text>
  <text x="300" y="76" text-anchor="end" font-size="12" fill="var(--text-light)">루프 닫음</text>
  <rect x="20" y="83" width="163.75" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="189.75" y="93" font-size="12" fill="currentColor">0.655</text>
  <rect x="20" y="99" width="209.5" height="12" fill="var(--accent-color)"/>
  <text x="235.5" y="109" font-size="12" font-weight="700" fill="currentColor">0.838</text>
  <!-- Sonnet 5.5 -->
  <text x="20" y="136" font-size="13" font-weight="700" fill="currentColor">Sonnet 5.5</text>
  <text x="300" y="136" text-anchor="end" font-size="12" fill="var(--text-light)">루프 닫음</text>
  <rect x="20" y="143" width="161.0" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="187.0" y="153" font-size="12" fill="currentColor">0.644</text>
  <rect x="20" y="159" width="208.25" height="12" fill="var(--accent-color)"/>
  <text x="234.25" y="169" font-size="12" font-weight="700" fill="currentColor">0.833</text>
  <!-- Opus 5 -->
  <text x="20" y="196" font-size="13" font-weight="700" fill="currentColor">Opus 5</text>
  <text x="300" y="196" text-anchor="end" font-size="12" fill="var(--text-light)">처음으로 루프 닫음</text>
  <rect x="20" y="203" width="141.0" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="167.0" y="213" font-size="12" fill="currentColor">0.564</text>
  <rect x="20" y="219" width="207.0" height="12" fill="var(--accent-color)"/>
  <text x="233.0" y="229" font-size="12" font-weight="700" fill="currentColor">0.828</text>
  <!-- Opus 4.7 -->
  <text x="20" y="256" font-size="13" font-weight="700" fill="currentColor">Opus 4.7</text>
  <text x="300" y="256" text-anchor="end" font-size="12" fill="var(--text-light)">통합 · 확인 표시</text>
  <rect x="20" y="263" width="95.75" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="121.75" y="273" font-size="12" fill="currentColor">0.383</text>
  <rect x="20" y="279" width="175.0" height="12" fill="var(--accent-color)"/>
  <text x="201.0" y="289" font-size="12" font-weight="700" fill="currentColor">0.700</text>
  <!-- Sonnet 5 -->
  <text x="20" y="316" font-size="13" font-weight="700" fill="currentColor">Sonnet 5</text>
  <text x="300" y="316" text-anchor="end" font-size="12" fill="var(--text-light)">confirmed · 정정 기록</text>
  <rect x="20" y="323" width="76.5" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="102.5" y="333" font-size="12" fill="currentColor">0.306</text>
  <rect x="20" y="339" width="152.5" height="12" fill="var(--accent-color)"/>
  <text x="178.5" y="349" font-size="12" font-weight="700" fill="currentColor">0.610</text>
  <!-- Sonnet 4.6 -->
  <text x="20" y="376" font-size="13" font-weight="700" fill="currentColor">Sonnet 4.6</text>
  <text x="300" y="376" text-anchor="end" font-size="12" fill="var(--text-light)">가설까지</text>
  <rect x="20" y="383" width="82.5" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <text x="108.5" y="393" font-size="12" fill="currentColor">0.330</text>
  <rect x="20" y="399" width="91.0" height="12" fill="var(--accent-color)"/>
  <text x="117.0" y="409" font-size="12" font-weight="700" fill="currentColor">0.364</text>
  <line x1="20" y1="58" x2="20" y2="420" stroke="currentColor" stroke-width="1"/>
  <text x="20" y="438" font-size="12" fill="var(--text-light)">막대 길이 = 평균 보상 (0~1) · 오른쪽 = 학습 루프 단계</text>
</svg>
<figcaption>CL-Bench 1.0 평균 보상(원문 그림 3). 루프를 닫은 Opus 5 이후 모델은 메모리로 0.83 안팎에 모이고, Sonnet 4.6은 0.330에서 0.364로 거의 제자리다.</figcaption>
</figure>

### Pokémon Red: 무엇을 기억할지 고르는 판단력

두 번째 실험은 장기 과제의 대명사인 Pokémon Red다. 각 모델에 읽고 쓸 수 있는 메모리 폴더를 주고, 약 10,000 스텝 시점에서 Sonnet 3.7과 Fable 5의 실행을 한 번씩 비교했다.

- **Sonnet 3.7**: 모든 것이 중요할 수 있다고 보고 무차별적으로 기록했다. 전투마다, 아이템마다, NPC마다 파일을 따로 만드는 식이다. 결과는 **225개 폴더에 413개 파일**(그림 설명 기준 977,930자), **배지 1개**.
- **Fable 5**: **폴더 2개에 파일 9개 + 최상위 `global.md` 하나**(그림 설명 기준 10개 파일, 43,406자), **배지 4개**.

Sonnet 3.7의 방식이 문제였던 이유는 게임 상태가 계속 변해 상세 기록이 끊임없이 낡았기 때문이다. 진행할수록 게임보다 기억을 뒤지는 데 자원을 더 썼다. 10,000 스텝 무렵에는 네 번째 "master" 메모리 폴더를 만들기 시작했고, 이후 17 스텝 동안 파일 6개를 만들고 9개를 지우면서 게임 안에서는 아무 행동도 하지 않았다.

Fable 5는 **게임이 알려주지 않는 것**만 기억했다. 소지금이나 현재 위치처럼 매 턴 화면에서 읽을 수 있는 정보는 저장하면 중복이다. 반면 전략, 계획, 검증된 규칙은 Claude가 스스로 알아내야만 존재하고, 적지 않으면 사라진다. `global.md`는 현재 목표·체육관 공략 계획·메모리 사용 규칙을 담은 대시보드였고, `locations` 폴더에는 경로별 이동 계획, `gameplay` 폴더에는 게임 작동 방식에 대한 전략이 들어갔다. 원문이 소개한 예시가 재미있다. 가장 잡기 쉬운 잉어킹(Magikarp)에 몬스터볼 7개가 연속 실패한 뒤 Claude는 "3개 이상 연속 실패하면 타이밍을 바꿔라(메뉴 단계 사이에 'wait'를 추가) — 이렇게 했더니 잡혔다"라고 적었다.

Opus 5.5도 비슷한 방식으로 현재 목표와 다음 단계를 추적하는 작은 노트 폴더를 유지하며 계속 고쳐 썼고, 게임을 클리어했다.

<figure class="post-figure">
<svg role="img" aria-label="약 10,000 스텝 시점의 Pokémon Red 메모리 폴더 두 개를 같은 축척으로 비교한다. 면적은 글자 수에 비례한다. 왼쪽 Sonnet 3.7은 전투·아이템·NPC마다 파일을 따로 만들어 폴더 225개, 파일 413개, 977,930자의 큰 사각형이 되었고 배지는 1개다. 오른쪽 Fable 5는 global.md 대시보드와 locations, gameplay 두 폴더만 두어 폴더 2개, 파일 9개와 global.md, 43,406자의 작은 사각형이며 배지는 4개다. 왼쪽은 모든 것을 기록했고, 오른쪽은 게임이 알려주지 않는 것만 기록했다." viewBox="0 0 320 424" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>Pokémon Red 메모리 폴더 비교: Sonnet 3.7 대 Fable 5</title>
  <defs>
    <pattern id="cam-pk-grid" width="6" height="6" patternUnits="userSpaceOnUse">
      <rect x="0.8" y="0.8" width="4.2" height="4.2" fill="currentColor" fill-opacity="0.45"/>
    </pattern>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">같은 축척으로 본 메모리 폴더</text>
  <text x="160" y="42" text-anchor="middle" font-size="12" fill="var(--text-light)">약 10,000 스텝 시점 · 면적 ∝ 글자 수</text>
  <line x1="160" y1="58" x2="160" y2="414" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="3 3"/>
  <text x="82" y="72" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">Sonnet 3.7</text>
  <text x="238" y="72" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">Fable 5</text>
  <!-- area row -->
  <rect x="16" y="84" width="132" height="108" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
  <rect x="16" y="84" width="132" height="108" fill="url(#cam-pk-grid)"/>
  <rect x="225.4" y="166.8" width="25.2" height="25.2" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.5"/>
  <!-- structure row -->
  <g font-size="12" fill="currentColor" text-anchor="middle">
    <text x="82" y="222">전투마다 파일</text>
    <text x="82" y="244">아이템마다 파일</text>
    <text x="82" y="266">NPC마다 파일</text>
  </g>
  <rect x="176" y="206" width="124" height="22" rx="3" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.2"/>
  <text x="238" y="221" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">global.md</text>
  <rect x="176" y="234" width="124" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="238" y="249" text-anchor="middle" font-size="12" fill="currentColor">locations/</text>
  <rect x="176" y="262" width="124" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="238" y="277" text-anchor="middle" font-size="12" fill="currentColor">gameplay/</text>
  <!-- stats row -->
  <g font-size="12" fill="currentColor" text-anchor="middle">
    <text x="82" y="310">폴더 225개</text>
    <text x="82" y="326">파일 413개</text>
    <text x="82" y="342">977,930자</text>
    <text x="238" y="310">폴더 2개</text>
    <text x="238" y="326">파일 9개 + global.md</text>
    <text x="238" y="342">43,406자</text>
  </g>
  <text x="82" y="368" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)">배지 1개</text>
  <text x="238" y="368" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)">배지 4개</text>
  <!-- principle row -->
  <g font-size="12" fill="var(--text-light)" text-anchor="middle">
    <text x="82" y="394">무차별적으로</text>
    <text x="82" y="410">모두 기록</text>
    <text x="238" y="394">게임이 알려주지</text>
    <text x="238" y="410">않는 것만 기록</text>
  </g>
</svg>
<figcaption>같은 축척(면적 = 글자 수)으로 본 두 메모리 폴더. 무엇이든 적은 Sonnet 3.7보다 스스로 알아낸 것만 적은 Fable 5가 더 멀리 갔다.</figcaption>
</figure>

### 메모리 쓰기를 어떻게 유도할까: 목적은 알려주되, 방법은 맡겨라

CL-Bench에서는 "메모리 폴더가 있다"는 사실만 알려줬고, 그것만으로 Opus 4.7과 Opus 5는 메모리를 효과적으로 썼다. 반대로 무엇을 적을지 구체적 규칙을 하나씩 줘 보는 실험에서는 **"실패만 기록하라"**는 규칙이 Opus 5·Opus 4.7의 메모리 이득을 크게 깎았다 (그림 5 오른쪽, 메모리 이득의 변화량).

- Opus 5: −0.234
- Opus 4.7: −0.150
- Sonnet 4.6: −0.020

강한 모델일수록 고정 규칙보다 **두드러짐(salience)을 스스로 판단할 자유**가 더 효과적이었고, 규칙은 오히려 성능을 약하게 만들 수 있었다.

반면 **조향(steering)은 구형 모델에게 가장 도움이 됐다.** Sonnet 4.6은 메모리 디렉터리를 잘 읽지 않았고 오답 가설을 검증하지도 않았다. 답하기 전에 메모리를 읽고 가설을 명시적으로 검증하라고 지시하자 점수가 **0.364 → 0.641**로 거의 두 배가 됐다. Sonnet 5는 지시 없이도 10번 중 9번은 답하기 전에 메모리를 읽었고, Sonnet 4.6은 절반이 안 됐다.

그래서 Anthropic이 최신 모델에 주는 기본 지침은 단순하다. **사람이 요청했거나 분명히 기억할 가치가 있을 때 메모 노트를 만들라**, 그리고 판단은 Claude에게 맡긴다.

### 꿈꾸기 ①: 메모리를 바로잡는다

세션 중의 판단으로 쓴 노트는 처음부터 틀렸을 수도 있고, 환경이 바뀌며 낡을 수도 있다. 그리고 다음 세션의 Claude는 그 노트를 읽고 **믿는다.** 꿈꾸기는 노트를 원본 트랜스크립트에 대조해 검증할 방법을 준다.

원문의 사례는 Pokémon의 달맞이산(Mt. Moon)이다. 동굴 입구는 서쪽, 출구는 동쪽이고, 입구 근처에는 떨어지면 왔던 길로 되돌아가는 일방통행 턱(ledge)이 있다. Claude는 산 입구의 포켓몬센터를 이정표로 삼았는데, 메모에 포켓몬센터가 **동쪽에 있다고 잘못** 적었다. 센터를 나오며 "Mt Moon is behind me"라고 말하고 노트를 "Mt Moon DONE"으로 고쳤지만, 몇 걸음 뒤 턱에서 떨어져 왔던 길로 돌아갔다. 내비게이션 도구가 낙차를 보여주지 않아서 Claude는 "서쪽으로 너무 갔다"며 자기가 맞는 쪽에 있었다고 결론 내렸다. 틀린 결론이었다.

이 잘못된 노트가 든 메모리 폴더에 꿈꾸기를 돌리자, Claude는 노트를 세션 트랜스크립트와 대조해 오류를 잡고 고쳐 썼다. **트랜스크립트가 메모리를 검증할 ground truth가 된 것이다.** 결과는 이렇게 갈렸다.

- **메모리 + 꿈꾸기**: 곧장 동굴로 돌아가 1,935번째 행동에서 블루시티(Cerulean City)에 도착
- **수정 안 된 원본 메모리**: 같은 경로로 세 번 떨어진 뒤 "계속 맴도느니 멈추겠다"고 썼고, 자동 응답이 계속하라고 하자 산 앞 마을인 회색시티(Pewter City)까지 되돌아감. 블루시티 도달 실패
- **메모리 없음**: 역시 산을 넘지 못함

```mermaid
flowchart TB
    A["잘못된 노트<br/>포켓몬센터가 동쪽 · Mt Moon DONE"]
    A --> R["수정 안 된 원본 메모리"]
    A --> D["꿈꾸기<br/>노트를 세션 트랜스크립트와 대조"]
    D --> F["오류를 잡고 노트를 고쳐 씀"]
    F --> G["곧장 동굴로 돌아감"]
    G --> OK["1,935번째 행동에서<br/>블루시티 도착"]
    R --> L["같은 경로로 턱에서 세 번 떨어짐"]
    L --> X["회색시티까지 되돌아감<br/>블루시티 도달 실패"]
    Z["메모리 없음"] --> Z2["산을 넘지 못함"]
```

### 꿈꾸기 ②: 새로운 메모리 표현(위키)을 짓는다

꿈꾸기로 Claude는 메모리를 탐색하기 위한 **표현(representation)**도 만든다. 대표가 **위키**다. 한 주제에 대해 아는 것을 모으고 다른 노트로 링크한, Claude가 쓰고 관리하는 페이지 모음이다(원문은 이 대목에서 Andrej Karpathy의 LLM 위키 gist를 링크한다). 링크는 커져 가는 메모리를 뒤질 때 쓰는 지도 역할을 한다.

실험에는 Anthropic이 5월에 인수한 Stainless의 내부 문서 코퍼스(약 **350,000개 파일, 약 420M 토큰**)를 썼다. 25개 질문의 평가 세트를 만들고, 검색 도구를 주고, 꿈꾸기로 위키를 짓게 했다. **128개 세션**에 걸쳐 Opus 5 에이전트들이 파일을 탐색하고, 링크된 위키 페이지를 쓰거나 고치고, 중복을 합치고, 주장을 원본과 대조했다. 세션 간 조율은 공유 로그로 했다.

| 조건 | 결과 (채점 기준 충족 비율) |
| --- | --- |
| 위키만 사용 | 2세션 13% → 128세션 48% |
| 검색 + 위키 | 54% → 61% (위키가 자라면서) |
| 검색만 사용 | 53% (변화 없음) |

검색과 위키를 함께 쓰면 질문당 **약 20,000 토큰**도 아꼈다. 그림 설명에 따르면 예시 위키는 2세션 후 103페이지·766링크에서 128세션 후 222페이지·12,893링크로 자랐다. 원문의 비유로는, 초기 위키는 신입 사원의 지식이고 꿈꾸기를 거듭할수록 노련한 직원의 지식 지도가 된다.

<figure class="post-figure">
<svg role="img" aria-label="Stainless 내부 문서 25문항에서 꿈꾸기 세션이 2에서 128로 늘 때의 채점 기준 충족 비율. 검색과 위키를 함께 쓰면 54%에서 61%로, 위키만 쓰면 13%에서 48%로 오르고, 검색만 쓰면 53%로 변화가 없다. 원문 본문은 두 시점 값만 밝히므로 직선으로 이었다. 아래에는 예시 위키가 2세션 후 103페이지·766링크의 성긴 그래프에서 128세션 후 222페이지·12,893링크의 빽빽한 그래프로 자란 모습을 그렸다." viewBox="0 0 320 560" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>꿈꾸기 세션 수에 따른 위키·검색 조건별 점수와 위키 크기 변화</title>
  <defs>
    <marker id="cam-wk-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">꿈꾸기 세션이 쌓일수록</text>
  <text x="160" y="40" text-anchor="middle" font-size="12" fill="var(--text-light)">채점 기준 충족 비율 · 질문 25개</text>
  <!-- grid: y = 320 - 4 * pct -->
  <g stroke="currentColor" stroke-opacity="0.18" stroke-width="1">
    <line x1="44" y1="80" x2="256" y2="80"/>
    <line x1="44" y1="160" x2="256" y2="160"/>
    <line x1="44" y1="240" x2="256" y2="240"/>
  </g>
  <line x1="44" y1="320" x2="256" y2="320" stroke="currentColor" stroke-width="1"/>
  <g font-size="12" fill="var(--text-light)" text-anchor="end">
    <text x="38" y="84">60%</text>
    <text x="38" y="164">40%</text>
    <text x="38" y="244">20%</text>
    <text x="38" y="324">0%</text>
  </g>
  <g font-size="12" fill="currentColor" text-anchor="middle">
    <text x="90" y="340">2세션</text>
    <text x="220" y="340">128세션</text>
  </g>
  <!-- search only: 53 -> 53 -->
  <line x1="90" y1="108" x2="220" y2="108" stroke="var(--text-light)" stroke-width="2" stroke-dasharray="5 4"/>
  <circle cx="90" cy="108" r="3.5" fill="var(--text-light)"/>
  <circle cx="220" cy="108" r="3.5" fill="var(--text-light)"/>
  <!-- wiki only: 13 -> 48 -->
  <line x1="90" y1="268" x2="220" y2="128" stroke="currentColor" stroke-width="2"/>
  <circle cx="90" cy="268" r="3.5" fill="currentColor"/>
  <circle cx="220" cy="128" r="3.5" fill="currentColor"/>
  <!-- search + wiki: 54 -> 61 -->
  <line x1="90" y1="104" x2="220" y2="76" stroke="var(--accent-color)" stroke-width="3"/>
  <circle cx="90" cy="104" r="4" fill="var(--accent-color)"/>
  <circle cx="220" cy="76" r="4" fill="var(--accent-color)"/>
  <!-- point labels -->
  <g font-size="12" font-weight="700" text-anchor="end">
    <text x="82" y="100" fill="var(--accent-color)">54%</text>
    <text x="82" y="122" fill="var(--text-light)">53%</text>
    <text x="82" y="272" fill="currentColor">13%</text>
  </g>
  <g font-size="12" font-weight="700" text-anchor="start">
    <text x="228" y="80" fill="var(--accent-color)">61%</text>
    <text x="228" y="112" fill="var(--text-light)">53%</text>
    <text x="228" y="132" fill="currentColor">48%</text>
  </g>
  <text x="160" y="360" text-anchor="middle" font-size="12" fill="var(--text-light)">원문 본문은 두 시점 값만 · 직선으로 이음</text>
  <!-- legend -->
  <line x1="60" y1="382" x2="90" y2="382" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="98" y="386" font-size="12" fill="currentColor">검색 + 위키</text>
  <line x1="60" y1="400" x2="90" y2="400" stroke="var(--text-light)" stroke-width="2" stroke-dasharray="5 4"/>
  <text x="98" y="404" font-size="12" fill="currentColor">검색만 (변화 없음)</text>
  <line x1="60" y1="418" x2="90" y2="418" stroke="currentColor" stroke-width="2"/>
  <text x="98" y="422" font-size="12" fill="currentColor">위키만</text>
  <line x1="12" y1="436" x2="308" y2="436" stroke="currentColor" stroke-opacity="0.3"/>
  <!-- sparse wiki (2 sessions) -->
  <g stroke="currentColor" stroke-width="1.2" stroke-opacity="0.7">
    <line x1="60" y1="462" x2="96" y2="470"/>
    <line x1="60" y1="462" x2="70" y2="500"/>
    <line x1="96" y1="470" x2="108" y2="500"/>
  </g>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1.3">
    <circle cx="60" cy="462" r="5"/>
    <circle cx="96" cy="470" r="5"/>
    <circle cx="70" cy="500" r="5"/>
    <circle cx="108" cy="500" r="5"/>
    <circle cx="40" cy="490" r="5"/>
  </g>
  <line x1="136" y1="482" x2="180" y2="482" stroke="currentColor" stroke-width="1.5" marker-end="url(#cam-wk-arrow)"/>
  <!-- dense wiki (128 sessions) -->
  <g stroke="var(--accent-color)" stroke-width="1" stroke-opacity="0.75">
    <line x1="210" y1="456" x2="240" y2="452"/>
    <line x1="210" y1="456" x2="226" y2="478"/>
    <line x1="210" y1="456" x2="200" y2="486"/>
    <line x1="240" y1="452" x2="270" y2="460"/>
    <line x1="240" y1="452" x2="226" y2="478"/>
    <line x1="240" y1="452" x2="256" y2="482"/>
    <line x1="270" y1="460" x2="256" y2="482"/>
    <line x1="270" y1="460" x2="292" y2="480"/>
    <line x1="226" y1="478" x2="256" y2="482"/>
    <line x1="226" y1="478" x2="200" y2="486"/>
    <line x1="226" y1="478" x2="216" y2="508"/>
    <line x1="226" y1="478" x2="244" y2="506"/>
    <line x1="256" y1="482" x2="244" y2="506"/>
    <line x1="256" y1="482" x2="276" y2="504"/>
    <line x1="256" y1="482" x2="292" y2="480"/>
    <line x1="292" y1="480" x2="276" y2="504"/>
    <line x1="200" y1="486" x2="216" y2="508"/>
    <line x1="216" y1="508" x2="244" y2="506"/>
    <line x1="244" y1="506" x2="276" y2="504"/>
    <line x1="210" y1="456" x2="256" y2="482"/>
    <line x1="240" y1="452" x2="244" y2="506"/>
    <line x1="270" y1="460" x2="226" y2="478"/>
  </g>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2">
    <circle cx="210" cy="456" r="4"/>
    <circle cx="240" cy="452" r="4"/>
    <circle cx="270" cy="460" r="4"/>
    <circle cx="200" cy="486" r="4"/>
    <circle cx="226" cy="478" r="4"/>
    <circle cx="256" cy="482" r="4"/>
    <circle cx="292" cy="480" r="4"/>
    <circle cx="216" cy="508" r="4"/>
    <circle cx="244" cy="506" r="4"/>
    <circle cx="276" cy="504" r="4"/>
  </g>
  <g font-size="12" text-anchor="middle" fill="currentColor">
    <text x="74" y="530">2세션 후</text>
    <text x="74" y="548">103페이지 · 766링크</text>
    <text x="246" y="530">128세션 후</text>
    <text x="246" y="548">222페이지 · 12,893링크</text>
  </g>
</svg>
<figcaption>위키만으로는 13%에서 48%까지 오르고, 검색과 함께 쓰면 54%에서 61%로 가장 높다. 그 사이 위키는 103페이지·766링크에서 222페이지·12,893링크로 자랐다.</figcaption>
</figure>

### 위키가 이기는 과제, 지는 과제

어떤 과제에 위키가 유리한지 보려고 **Harvey LAB 벤치마크**(문서 묶음을 주고 법률 브리프를 쓰게 한 뒤 기준 목록으로 채점)와 인수합병 관련 문서 묶음을 썼다.

- **여러 문서를 엮어야 하는 질문**: 합병에 대한 24개 질문 중 절반 넘게가 여러 문서의 정보를 결합해야 했고, 그중 9개는 판단이나 계산도 필요했다. 이런 항목에서 위키를 참조하면 **87%**, 검색만 쓰면 **73%**였다.
- **한 문서에서 텍스트 검색으로 찾아지는 기준**: 어떤 LAB 과제는 57개 기준 대부분이 단일 문서(주로 거래 개요 메모)에서 텍스트 검색으로 충족됐고, 위키는 검색 대비 뚜렷한 이득이 없었다.
- **아무것도 추상화하지 못한 위키**: 또 다른 LAB 과제에서는 위키가 원본보다 커졌다. 그림 설명 기준 10개 문서 115KB에서 68페이지·255링크·203KB, 원본의 **1.77배**. 원문은 보르헤스의 단편 「과학의 엄밀함에 대하여」 속 제국만 한 지도에 빗댄다.

### 꿈꾸기 ③: 노트를 메모리 계층의 위로 끌어올린다

꿈꾸기는 노트를 계층의 꼭대기로 올릴 수 있고, 하니스는 그것을 **매 세션 시작 시 컨텍스트에 미리 로드**할 수 있다. 그러면 Claude는 검색할 필요도, 검색할 무언가가 있다는 사실을 알 필요도 없다.

다만 이런 승격(일종의 context injection)은 조심해야 한다고 원문은 강조한다.

- 주입된 메모리는 귀한 토큰을 쓴다.
- 틀린 노트 하나가 **모든 세션으로 전파**된다.
- 로드했다고 해서 Claude가 그대로 따른다는 보장이 없다. Claude Code 문서도 **지시 파일이 길수록 준수율이 떨어진다**고 경고한다.

그래서 최상위 층은 작게 유지해야 하고, 꿈꾸기의 일 상당 부분은 세부를 아래 층으로 내리고 **링크만 남겨** 그 작음을 지키는 것이다. Claude Code의 auto memory도 같은 원리로, 세션 중 Claude가 직접 관리하되 **`MEMORY.md`의 처음 200줄 또는 25KB만** 로드한다. 이 머리 부분은 Claude가 무엇을 알고 그것이 어디에 있는지 보여주는 **인덱스**다.

### 꿈꾸기 ④: 메모리를 특정 목표에 맞춘다

꿈꾸기는 메모리가 자라는 방향도 잡을 수 있다. 예컨대 Claude Duet 같은 어시스턴트는 돕는 사람을 중심으로 조직된 메모리가 유리하다. 메모리 성장을 이끄는 지시는 과제마다 다르고, **무엇이 실제로 중요한지**를 Claude에게 알려준다.

LAB의 인수 시뮬레이션 과제는 계약서 묶음을 주고 브리프가 계약 조건을 정확히 기술하는지로 채점한다. 처음에는 위키 활용법을 말하지 않는 기본 지시로 시작했는데, 여러 에이전트가 동시에 **하나의 공유 계약 조건 표**(`provisions.md`)에 쓰다가 서로의 작업을 덮어썼다. 그 위키로 만든 브리프에는 57개 사실 중 **41개(72%)**만 들어갔다.

지시에는 "계약 조건이 위키의 핵심"이라는 말이 없었다. 그래서 Claude가 실패를 되돌아보고 지시 수정안을 내고 위키를 다시 짓는 루프를 돌렸고, Claude는 지시를 이렇게 고쳤다. **계약서마다 페이지 하나, 한 에이전트가 전담, 조건은 요약하지 말고 원문 그대로 인용.** 결과는 **57개 중 57개(100%)**.

<figure class="post-figure">
<svg role="img" aria-label="LAB 인수 시뮬레이션 과제에서 위키 쓰기 지시를 바꾸기 전과 후. 전: 여러 에이전트가 하나의 공유 계약 조건 표 provisions.md에 동시에 쓰다가 서로의 작업을 덮어써, 브리프에 57개 사실 중 41개(72%)만 남았다. 후: Claude가 고친 지시대로 계약서마다 페이지 하나를 한 에이전트가 전담하고 조건을 요약 없이 원문 그대로 인용해, 57개 중 57개(100%)가 남았다." viewBox="0 0 320 372" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>공유 계약 조건 표 하나 대 계약서마다 한 페이지: 41/57에서 57/57로</title>
  <defs>
    <marker id="cam-ct-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">지시를 바꾸기 전과 후</text>
  <!-- before -->
  <rect x="8" y="34" width="304" height="160" rx="8" fill="var(--bg-light)" fill-opacity="0.5" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="20" y="56" font-size="13" font-weight="700" fill="currentColor">전 · 공유 표 하나에 동시 쓰기</text>
  <rect x="56" y="70" width="28" height="24" rx="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="64" cy="81" r="2.2" fill="currentColor"/>
  <circle cx="76" cy="81" r="2.2" fill="currentColor"/>
  <rect x="116" y="70" width="28" height="24" rx="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="124" cy="81" r="2.2" fill="currentColor"/>
  <circle cx="136" cy="81" r="2.2" fill="currentColor"/>
  <rect x="176" y="70" width="28" height="24" rx="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="184" cy="81" r="2.2" fill="currentColor"/>
  <circle cx="196" cy="81" r="2.2" fill="currentColor"/>
  <text x="240" y="88" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">…</text>
  <g stroke="currentColor" stroke-width="1.4">
    <line x1="74" y1="96" x2="112" y2="126" marker-end="url(#cam-ct-arrow)"/>
    <line x1="130" y1="96" x2="134" y2="126" marker-end="url(#cam-ct-arrow)"/>
    <line x1="186" y1="96" x2="160" y2="126" marker-end="url(#cam-ct-arrow)"/>
  </g>
  <rect x="76" y="130" width="120" height="30" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
  <text x="136" y="150" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">provisions.md</text>
  <path d="M200,138 L210,148 M210,138 L200,148" stroke="var(--accent-color)" stroke-width="2" stroke-linecap="round"/>
  <text x="216" y="148" font-size="12" fill="var(--accent-color)">서로 덮어씀</text>
  <text x="160" y="182" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">브리프에 남은 사실 41 / 57 (72%)</text>
  <!-- after -->
  <rect x="8" y="204" width="304" height="160" rx="8" fill="var(--bg-light)" fill-opacity="0.5" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="20" y="226" font-size="13" font-weight="700" fill="currentColor">후 · 계약서마다 한 페이지</text>
  <rect x="56" y="238" width="28" height="24" rx="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="64" cy="249" r="2.2" fill="currentColor"/>
  <circle cx="76" cy="249" r="2.2" fill="currentColor"/>
  <rect x="116" y="238" width="28" height="24" rx="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="124" cy="249" r="2.2" fill="currentColor"/>
  <circle cx="136" cy="249" r="2.2" fill="currentColor"/>
  <rect x="176" y="238" width="28" height="24" rx="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="184" cy="249" r="2.2" fill="currentColor"/>
  <circle cx="196" cy="249" r="2.2" fill="currentColor"/>
  <text x="240" y="256" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">…</text>
  <g stroke="currentColor" stroke-width="1.4">
    <line x1="70" y1="264" x2="70" y2="276" marker-end="url(#cam-ct-arrow)"/>
    <line x1="130" y1="264" x2="130" y2="276" marker-end="url(#cam-ct-arrow)"/>
    <line x1="190" y1="264" x2="190" y2="276" marker-end="url(#cam-ct-arrow)"/>
  </g>
  <rect x="48" y="280" width="44" height="34" rx="3" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.4"/>
  <text x="70" y="302" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">“ ”</text>
  <rect x="108" y="280" width="44" height="34" rx="3" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.4"/>
  <text x="130" y="302" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">“ ”</text>
  <rect x="168" y="280" width="44" height="34" rx="3" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1.4"/>
  <text x="190" y="302" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">“ ”</text>
  <text x="240" y="302" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">…</text>
  <text x="160" y="336" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)">브리프에 남은 사실 57 / 57 (100%)</text>
  <text x="160" y="354" text-anchor="middle" font-size="12" fill="var(--text-light)">한 에이전트 전담 · 조건은 원문 그대로 인용</text>
</svg>
<figcaption>여러 에이전트가 공유 표 하나에 쓰면 서로 덮어쓰고, 계약서마다 페이지를 나눠 원문을 인용하면 사실이 하나도 빠지지 않는다.</figcaption>
</figure>

### 꿈꾸기 ⑤: 한 세션이 남긴 빈틈을 메운다

세션 중에 쓰는 노트는 그 세션의 컨텍스트만 보고 쓴다. 꿈꾸기는 여러 세션을 가로질러 공통 패턴을 찾거나 공통 실수를 고칠 수 있다. LAB용 위키를 지을 때 Claude는 아직 없는 페이지로 링크를 걸곤 했는데, 두 번째 꿈꾸기 패스가 이를 상당 부분 메웠다. 한 과제에서는 존재하지 않는 `escrow-agreement` 페이지를 가리키던 링크 9개를 같은 문서의 기존 페이지로 다시 연결했고, 인덱스를 포함해 새 페이지 3개를 추가했다(그림 설명 기준 38항목·225링크 → 41항목·278링크).

### 열린 질문: 뒤돌아보며, 앞을 보며

원문은 결론 대신 남은 질문을 정리한다.

- **언제 메모리를 쓸 것인가.** 작업 중에 쓰면 두드러짐을 원천에서 잡아 즉시 쓸 수 있지만 본 과제에서 주의를 뺏는다. 꿈꾸기로 백그라운드에 미루면 그 산출물을 곧바로 쓰지 못할 수 있다.
- **어떻게 최신으로 유지할 것인가.** 노트는 처음부터 틀리거나 환경 변화로 낡는다. 꿈꾸기가 고칠 수 있지만 컴퓨트가 든다. 모든 메모리를 계속 검사하기보다 **바뀔 가능성이 큰 정보에 집중**하거나, 메모리 **접근 빈도에 따라 꿈꾸기 주기를 조정**하는 편이 현실적일 수 있다.
- **트랜스크립트 검색을 기반으로 둘 것인가.** 위키 같은 표현과 검색을 결합하면 효과적일 때가 있지만, 표현을 유지하고 오류·환각이 쌓이지 않게 하는 데 컴퓨트가 든다.

마지막 문장은 이렇다. 두드러짐을 판단하는 능력이 좋아져도 어떤 모델도 미래 턴에 무슨 일이 일어날지 진짜로 알 수는 없다. 꿈꾸기는 뒤를 돌아보고 컴퓨트를 써서 메모리를 정리하고, 실수를 고치고, 다음 세션이 메모리에 쉽게 닿게 하는 표현을 유지할 기회를 준다.

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다.

### 메모리를 "저장"이 아니라 "예측"으로 보면 설계 질문이 바뀐다

"메모는 미래가 무엇을 필요로 할지에 대한 예측"이라는 정의가 이 글의 가장 쓸모 있는 렌즈라고 본다. 저장 관점에서는 "무엇을 빠뜨리지 않을까"를 묻게 되고, 그 끝이 Sonnet 3.7의 413개 파일이다. 예측 관점에서는 "이 정보를 다음 세션이 **다시 얻기 어려운가**"를 묻게 되고, Fable 5의 원칙(화면에서 읽을 수 있는 건 적지 않는다)이 자연스럽게 나온다. 코딩 에이전트로 옮기면 "코드나 `git log`를 보면 알 수 있는 것은 메모리에 적지 말고, 거기서 드러나지 않는 결정의 이유·검증된 함정·환경의 특이점을 적어라"가 된다.

### 규칙을 덜 줄수록 좋아지는 지점이 생겼다, 다만 모델에 따라

"실패만 기록하라"가 Opus 5의 메모리 이득을 0.234나 깎은 결과는, 메모리 지시를 세세하게 짜는 습관이 강한 모델에서는 **역효과**일 수 있다는 근거다. 반대로 Sonnet 4.6은 같은 종류의 조향(메모리를 먼저 읽고 가설을 검증하라)으로 점수가 거의 두 배가 됐다. 결론은 "지시를 줄여라"가 아니라 **"하니스의 메모리 지시는 모델 능력에 맞춰 조정해야 하는 파라미터"**라는 것이다. 이는 [스킬 적응 논문](/2026/10/28/skill-adaptation-harness-self-evolution.html)이 말한 "하니스 구성 요소의 효용은 모델에 따라 갈린다"와 정확히 겹친다. 모델을 바꿀 때 메모리 프롬프트도 회귀 테스트 대상에 넣어야 한다.

### 꿈꾸기는 결국 "메모리에 대한 검증 단계"다

Mt. Moon 사례의 핵심은 꿈꾸기가 영리해서가 아니라 **트랜스크립트라는 ground truth가 따로 남아 있었기 때문에** 노트를 고칠 수 있었다는 점이다. 메모리를 원본에서 떼어 압축해 버리면 이 교정 경로가 사라진다. [Memory Tax](/2026/10/29/memory-tax-agent-memory-net-value.html)가 "메모리는 압축이고 압축은 손실"이라며 원본으로 돌아갈 길을 열어 두라고 한 처방과 같은 이야기를, 이 글은 반대 방향(원본이 있으니 메모를 고칠 수 있다)에서 보여준다. 두 글을 겹쳐 읽으면 설계 원칙이 하나로 정리된다. **트랜스크립트는 지우지 않는 최하층, 노트와 위키는 그 위의 "검증 가능한 캐시".**

### 위키는 공짜 이득이 아니다 — 원문이 스스로 밝힌 반례가 더 값지다

위키가 이긴 지점(여러 문서 결합 87% vs 73%, 검색 병용 시 질문당 약 20,000 토큰 절약)보다, 원문이 숨기지 않은 반례가 더 실무적이다. 단일 문서 검색으로 충분한 과제에서는 이득이 없었고, 어떤 위키는 원본의 1.77배로 커져 아무것도 추상화하지 못했다. 또 위키 단독(최대 48%)은 끝까지 검색 단독(53%)을 넘지 못했고, 가장 좋았던 것은 **검색 + 위키** 조합이었다. 위키는 검색을 대체하는 것이 아니라 검색이 어디를 볼지 알려주는 지도라는 해석이 데이터와 맞는다. 128세션 분량의 꿈꾸기 비용이 이 7%p(54%→61%)와 토큰 절약을 정당화하는지는 원문이 비용 수치를 주지 않아 판단할 수 없다는 점도 기억해 둘 만하다.

### 컨텍스트 엔지니어링 관점: 주입 층은 "인덱스"여야 한다

Claude Code가 `MEMORY.md`를 200줄 또는 25KB까지만 로드한다는 구체적 상한은, 주입 컨텍스트가 **본문이 아니라 목차**여야 한다는 원칙을 수치로 박아 둔 것이다. [Instruction Capacity](/2026/10/30/instruction-capacity-llm-load.html)가 보여준 "규칙이 많아질수록 준수가 무너진다"는 현상과 원문이 인용한 Claude Code 문서의 경고가 같은 곳을 가리킨다. 틀린 노트가 모든 세션에 전파된다는 위험까지 더하면, 주입 층의 각 줄은 "모든 세션에 비용을 내고 모든 세션에 리스크를 지는 문장"이다.

### 공유 표 하나가 사실 16개를 잃게 만든 사례는 멀티 에이전트 설계 교훈이기도 하다

계약 조건 사례(41/57 → 57/57)는 메모리 이야기로 소개되지만, 내게는 **동시 쓰기 충돌**의 교훈으로 더 읽힌다. 여러 에이전트가 한 파일에 쓰면 서로 덮어쓰고, 요약은 디테일을 깎는다. 해법은 소유권 분리(계약서당 한 에이전트·한 페이지)와 원문 인용이었다. 분산 시스템에서 공유 가변 상태를 피하는 것과 같은 원칙이 에이전트 메모리에서도 그대로 통한다. 또 하나, 이 개선 지시를 사람이 아니라 **Claude가 실패를 반성해 스스로 찾아냈다**는 점은 메모리 지시 자체도 꿈꾸기 루프의 최적화 대상이 될 수 있음을 보여준다.

### 비판적으로 볼 부분

- **실행 수가 적은 비교가 섞여 있다.** Pokémon의 Sonnet 3.7 vs Fable 5는 원문이 밝히듯 각각 한 번의 실행 비교이고, Mt. Moon 사례도 특정 장면이다. 경향을 보여주는 일화로 읽는 게 맞다.
- **평가 세트가 작다.** Stainless 코퍼스 질문은 25개, 합병 질문은 24개다. 퍼센트 차이를 일반화하기에는 표본이 작다.
- **비용 축이 비어 있다.** 꿈꾸기의 컴퓨트 비용을 원문도 열린 질문으로 남겼지만, 128세션 위키 구축이나 반복 꿈꾸기에 든 토큰·시간 수치는 제시되지 않는다.
- **자사 제품 맥락의 글이다.** Managed Agents의 memory·dreams 기능, 쿡북과 함께 나온 글이라 실험 설계가 그 기능을 보여주는 쪽으로 짜였을 수 있다. 그럼에도 반례(무이득 과제, 1.77배 위키, 규칙의 역효과)를 스스로 공개한 점은 신뢰를 높인다.

## 적용 포인트

- **메모리 지시는 "무엇을 위한 것인지"로 시작하라.** 강한 모델에는 "메모리 폴더가 있다, 사람이 요청하거나 분명히 기억할 가치가 있으면 적어라" 수준이 출발점이다. "실패만 기록" 같은 고정 규칙은 이득을 깎을 수 있다.
- **약한(구형) 모델에는 읽기·검증을 명시적으로 조향하라.** "답하기 전에 메모리를 읽어라", "가설을 세웠으면 검증하라"를 넣고, 모델 교체 시 메모리 프롬프트를 회귀 평가에 포함하라.
- **다시 얻을 수 있는 정보는 적지 마라.** 코드·로그·화면에서 읽히는 상태는 메모리에서 빼고, 결정 이유·검증된 규칙(과 그 근거)·발견한 함정을 남겨라. 규칙에는 "어떻게 참인지 알았는지"를 함께 적게 하라.
- **트랜스크립트를 지우지 마라.** 원본 로그는 노트를 교정할 ground truth다. 메모리는 그 위의 캐시로 설계하라.
- **주입 층(CLAUDE.md, MEMORY.md 류)은 인덱스로 유지하라.** 상한을 정하고(Claude Code는 200줄/25KB), 세부는 아래 층 파일로 내리고 링크만 남겨라. 틀린 한 줄이 모든 세션을 오염시킨다.
- **위키는 "여러 문서를 엮어야 하는 질문"이 많을 때 도입하라.** 단일 문서 검색으로 풀리는 도메인이면 검색만으로 충분하다. 도입해도 검색을 대체하지 말고 함께 써라. 위키 크기가 원본에 근접하면 추상화 실패 신호다.
- **멀티 에이전트로 메모리를 지을 땐 쓰기 소유권을 나눠라.** 공유 파일 동시 쓰기 대신 단위(문서·계약·모듈)별 단독 페이지, 핵심 사실은 요약 대신 원문 인용.
- **꿈꾸기는 표적화하라.** 전체를 주기적으로 훑기보다, 바뀌기 쉬운 정보와 자주 읽히는 메모리부터 검증하는 일정으로 시작하라.

## 마무리

"The components of agent memory"는 에이전트 메모리를 세션 중의 **메모 노트**와 세션 밖의 **꿈꾸기**로 나누고, 꿈꾸기의 역할을 교정·구축·승격·목표 맞춤·빈틈 메우기로 쪼개 각각을 실험으로 보여준다. CL-Bench에서는 최신 모델일수록 학습 루프를 스스로 닫고, 그래서 규칙보다 목적을 알려주는 편이 낫다는 결과가 나왔다. 하니스를 만드는 사람에게 남는 메시지는 분명하다. 원본 로그를 지키고, 그 위에 작고 검증 가능한 노트를 쌓고, 매 세션 주입하는 것은 목차만 남기고, 노트가 틀릴 수 있다는 전제 아래 되돌아보는 시간을 설계하라. 키르케고르의 말처럼 에이전트도 앞으로 살아가며, 이해는 뒤돌아볼 때 생긴다.

### 더 읽어보기

- [원문 — The components of agent memory (Anthropic, Lance Martin)](https://www.anthropic.com/research/components-of-agent-memory)
- [Claude Managed Agents — Dreams 문서](https://platform.claude.com/docs/en/managed-agents/dreams) · [Memory 문서](https://platform.claude.com/docs/en/managed-agents/memory) — 원문이 링크한 공식 문서
- [Claude Code — Memory 문서](https://code.claude.com/docs/en/memory) — `MEMORY.md` 로드 상한과 지시 파일 길이 경고
- [CL-Bench 1.0 소개](https://continual-learning-bench.com/news/cl-bench-1-0/) — 실험에 쓰인 연속 학습 벤치마크
- [Sleep-time Compute (Letta·UC Berkeley, arXiv:2504.13171)](https://arxiv.org/abs/2504.13171) — 꿈꾸기 발상의 출발점으로 원문이 인용한 논문
- [메모리 세금(Memory Tax): 에이전트 메모리는 정말 RAG보다 나은가](/2026/10/29/memory-tax-agent-memory-net-value.html) — 메모리의 순가치를 따지는 짝 글. "원본으로 돌아갈 길"이라는 같은 결론
- [LLM에게도 잠이 필요하다: Google Research의 Sleep 프레임워크](/2026/10/31/sleep-framework-llm-continual-learning.html) — 같은 "잠과 꿈" 은유를 가중치 수준의 연속 학습에 적용한 글 (원문도 이 연구를 링크한다)
- [모델은 규칙을 몇 개까지 지킬 수 있나: Instruction Capacity](/2026/10/30/instruction-capacity-llm-load.html) — 주입 컨텍스트를 작게 유지해야 하는 이유의 정량 근거
- [능력에 맞춰 진화하라: 약한 모델을 위한 스킬 적응](/2026/10/28/skill-adaptation-harness-self-evolution.html) — 하니스 조향의 효용이 모델 능력에 따라 갈린다는 같은 관찰
- [Opus 5로 그래프 메모리를 싸게 짓는 법](/2026/08/01/graph-engineering-with-opus-5.html) — 위키·그래프 같은 메모리 표현을 지을 때의 비용 설계
- [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html) — 메모리를 하니스 구성 요소로 놓고 볼 때의 큰 그림
- [신뢰할 수 있는 Agentic AI 시스템 만들기](/2026/06/19/reliable-agentic-ai-systems.html) — 컨텍스트·하니스 엔지니어링을 신뢰성 관점에서
