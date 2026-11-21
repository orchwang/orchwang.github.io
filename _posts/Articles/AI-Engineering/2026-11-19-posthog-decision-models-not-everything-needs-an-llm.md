---
layout: post
title: "모든 일에 LLM이 필요한 건 아니다: PostHog가 프로덕션에서 배운 결정 모델 활용법 (Jina Yoon)"
date: 2026-11-19
categories: [Articles, AI-Engineering]
tags: [articles, ai, llm, decision-model, structured-output, calibration, evaluation, model-routing, cost-optimization]
published: true
excerpt: "PostHog 뉴스레터에 Jina Yoon이 쓴 'Not everything needs an LLM'을 분석합니다. Jev 같은 결정 모델을 비싼 LLM 호출 앞의 관문, 모델 라우터, 겉으로 보고 판정하는(face-value) 검사기, 과한 LLM의 대체재로 쓴 네 가지 프로덕션 사례와, 각 사례에 붙은 실패담과 임계값 설계 원칙을 정리합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="왼쪽에는 LLM이 'It depends…'로 시작해 길게 늘어뜨린 두루마리가, 오른쪽에는 결정 모델이 '고슴도치는 포유류인가?'라는 질문에 'Yes · 0.99' 한 줄짜리 카드로 답하는 대비 그림." viewBox="0 0 320 228" xmlns="http://www.w3.org/2000/svg">
  <title>수다스러운 LLM과 한 줄로 답하는 결정 모델</title>
  <!-- left: LLM long scroll -->
  <text x="81" y="22" text-anchor="middle" font-family="var(--font-body)" font-size="14" font-weight="700" fill="var(--text-color)">LLM</text>
  <rect x="14" y="34" width="134" height="168" rx="6" fill="currentColor" opacity="0.05"/>
  <rect x="14" y="34" width="134" height="168" rx="6" fill="none" stroke="var(--text-light)" stroke-width="1.5"/>
  <rect x="10" y="198" width="142" height="14" rx="7" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.5"/>
  <text x="24" y="56" font-family="var(--font-body)" font-size="12" font-style="italic" fill="var(--text-color)">"It depends…"</text>
  <g stroke="currentColor" stroke-width="3" stroke-linecap="round" opacity="0.32">
    <line x1="24" y1="72" x2="136" y2="72"/>
    <line x1="24" y1="86" x2="128" y2="86"/>
    <line x1="24" y1="100" x2="138" y2="100"/>
    <line x1="24" y1="114" x2="120" y2="114"/>
    <line x1="24" y1="128" x2="134" y2="128"/>
    <line x1="24" y1="142" x2="126" y2="142"/>
    <line x1="24" y1="156" x2="138" y2="156"/>
    <line x1="24" y1="170" x2="112" y2="170"/>
    <line x1="24" y1="184" x2="70" y2="184"/>
  </g>
  <text x="81" y="224" text-anchor="middle" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">몇백 단어짜리 답</text>
  <!-- middle -->
  <text x="160" y="128" text-anchor="middle" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--text-light)">vs</text>
  <!-- right: decision model card -->
  <text x="240" y="22" text-anchor="middle" font-family="var(--font-body)" font-size="14" font-weight="700" fill="var(--secondary-color)">결정 모델</text>
  <text x="240" y="60" text-anchor="middle" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">Q. 고슴도치는</text>
  <text x="240" y="76" text-anchor="middle" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">포유류인가?</text>
  <line x1="240" y1="84" x2="240" y2="94" stroke="var(--gold)" stroke-width="2"/>
  <path d="M235,92 L240,99 L245,92 z" fill="var(--gold)"/>
  <rect x="176" y="102" width="128" height="58" rx="8" fill="var(--secondary-color)" opacity="0.1"/>
  <rect x="176" y="102" width="128" height="58" rx="8" fill="none" stroke="var(--secondary-color)" stroke-width="2.5"/>
  <text x="240" y="138" text-anchor="middle" font-family="var(--font-body)" font-size="19" font-weight="700" fill="var(--text-color)"><tspan fill="var(--secondary-color)">Yes</tspan> · <tspan fill="var(--accent-color)">0.99</tspan></text>
  <text x="240" y="182" text-anchor="middle" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">타입이 정해진 답 + 확률</text>
</svg>
<figcaption>같은 질문에 LLM은 "it depends"를 길게 늘어놓고, 결정 모델은 타입이 정해진 답과 확률 한 줄을 돌려준다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Not everything needs an LLM — How we use decision models
> - **출처**: Jina Yoon, PostHog 뉴스레터 *Product for Engineers* ([newsletter.posthog.com](https://newsletter.posthog.com))
> - **발행**: 2026-11-09 · 본문 약 1,400단어
> - **원문 링크**: <https://newsletter.posthog.com/p/decision-models>
> - **토론**: [Hacker News 스레드](https://news.ycombinator.com/item?id=50535740) (2026-11-17 게시)

위키는 [JEV Essential 시리즈](/2026/09/21/jev-essential-curriculum.html)에서 판단 특화 모델의 배경과 설계 패턴을 이론 쪽에서 정리했다. 이 글은 그 패턴을 **실제 제품에서 돌려 본 팀의 현장 보고서**다. 그래서 Articles에 담는다. 아래 수치는 모두 원문이 밝힌 PostHog 사내 결과이며, 독립 검증된 벤치마크는 아니다.

## 한 줄 요약 (TL;DR)

질문을 구조화해 던지면 **타입이 정해진 답과 확률**을 돌려주는 결정 모델(decision model)은, 비싼 LLM 호출을 거르는 관문, 모델 라우터, 미리 가공한 입력에 대한 단발성 판정, 규칙 기반 로직의 대체재로 쓸 때 효과적이다. 반면 다단계 추론이나 열린 문제에는 맞지 않는다. 임계값은 **틀렸을 때 어느 쪽 실수가 더 비싼지**로 정하고, 태스크와 모델마다 따로 맞춰야 한다.

## 왜 이 글을 골랐나

결정 모델에 대한 글은 지금까지 대부분 "얼마나 빠른가, 내부 구조가 무엇인가"를 다뤘다. 위키에도 [Sean Goedecke의 구조화 출력 재발견론](/2026/09/20/jev-structured-output-interesting-again.html), [Archer Hume의 API 프로빙 역공학](/2026/09/22/jevs-architecture-unmasked.html), [Mike Taylor의 미니 바이브 체크](/2026/09/20/mini-vibe-check-typesafe-jev.html)가 있다. 이 글은 결이 다르다. **어디에 꽂았고, 어디서 실패했는가**를 다룬다.

원문은 네 가지 활용법마다 "But…"으로 시작하는 반례 절을 하나씩 붙인다. 성공담과 실패담이 짝을 이루는 구조라서, [확률 + 임계값 설계 패턴](/2026/09/21/jev-probability-threshold-design-pattern.html)에서 추상적으로 다뤘던 원칙이 실제 운영에서 어떤 모습인지 확인할 수 있다. LLM을 제품에 넣는 엔지니어라면 "이 호출, 정말 LLM이어야 하나?"를 따져 볼 체크리스트로 바로 쓸 수 있다.

<figure class="post-figure">
<svg role="img" aria-label="결정 모델 활용 지도. 네 쌍이 위에서 아래로 쌓여 있다. 쓸 곳과 피할 곳: 1) 비싼 호출의 관문(PII 98.7% 통과) 대 결정 모델도 틀린다(임계값은 실수 비용으로), 2) 모델 라우터(감당할 가장 싼 모델) 대 모델끼리 호환 안 됨(임계값은 이월 안 됨), 3) 겉보기 단발 판정(검색 재정렬 약 25% 개선) 대 다단계 추론(모델 서버 포화), 4) 과한 LLM 대체(SQL 차트 선택기) 대 열린 문제(PR 리뷰 AUC 0.52)." viewBox="0 0 320 340" xmlns="http://www.w3.org/2000/svg">
  <title>결정 모델 활용 지도 — 쓸 곳 4가지와 짝을 이루는 반례</title>
  <text x="160" y="20" text-anchor="middle" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="var(--text-color)">결정 모델 활용 지도 — 4쌍</text>
  <text x="83" y="46" text-anchor="middle" font-family="var(--font-body)" font-size="13" font-weight="700" fill="var(--secondary-color)">쓸 곳</text>
  <text x="237" y="46" text-anchor="middle" font-family="var(--font-body)" font-size="13" font-weight="700" fill="var(--accent-color)">피할 곳 (But…)</text>
  <line x1="10" y1="54" x2="156" y2="54" stroke="var(--secondary-color)" stroke-width="2"/>
  <line x1="164" y1="54" x2="310" y2="54" stroke="var(--accent-color)" stroke-width="2"/>
  <!-- pair 1 -->
  <rect x="10" y="64" width="146" height="58" rx="6" fill="var(--secondary-color)" opacity="0.08"/>
  <rect x="10" y="64" width="146" height="58" rx="6" fill="none" stroke="var(--secondary-color)" stroke-width="1.5"/>
  <rect x="164" y="64" width="146" height="58" rx="6" fill="var(--accent-color)" opacity="0.06"/>
  <rect x="164" y="64" width="146" height="58" rx="6" fill="none" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="5 3"/>
  <text x="20" y="88" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">① 비싼 호출의 관문</text>
  <text x="20" y="108" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">PII 98.7% 통과</text>
  <text x="174" y="88" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">결정 모델도 틀린다</text>
  <text x="174" y="108" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">임계값 = 실수 비용</text>
  <!-- pair 2 -->
  <rect x="10" y="132" width="146" height="58" rx="6" fill="var(--secondary-color)" opacity="0.08"/>
  <rect x="10" y="132" width="146" height="58" rx="6" fill="none" stroke="var(--secondary-color)" stroke-width="1.5"/>
  <rect x="164" y="132" width="146" height="58" rx="6" fill="var(--accent-color)" opacity="0.06"/>
  <rect x="164" y="132" width="146" height="58" rx="6" fill="none" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="5 3"/>
  <text x="20" y="156" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">② 모델 라우터</text>
  <text x="20" y="176" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">감당할 가장 싼 모델</text>
  <text x="174" y="156" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">모델끼리 호환 안 됨</text>
  <text x="174" y="176" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">임계값은 이월 안 됨</text>
  <!-- pair 3 -->
  <rect x="10" y="200" width="146" height="58" rx="6" fill="var(--secondary-color)" opacity="0.08"/>
  <rect x="10" y="200" width="146" height="58" rx="6" fill="none" stroke="var(--secondary-color)" stroke-width="1.5"/>
  <rect x="164" y="200" width="146" height="58" rx="6" fill="var(--accent-color)" opacity="0.06"/>
  <rect x="164" y="200" width="146" height="58" rx="6" fill="none" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="5 3"/>
  <text x="20" y="224" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">③ 겉보기 단발 판정</text>
  <text x="20" y="244" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">검색 재정렬 약 +25%</text>
  <text x="174" y="224" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">다단계 추론</text>
  <text x="174" y="244" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">모델 서버 포화</text>
  <!-- pair 4 -->
  <rect x="10" y="268" width="146" height="58" rx="6" fill="var(--secondary-color)" opacity="0.08"/>
  <rect x="10" y="268" width="146" height="58" rx="6" fill="none" stroke="var(--secondary-color)" stroke-width="1.5"/>
  <rect x="164" y="268" width="146" height="58" rx="6" fill="var(--accent-color)" opacity="0.06"/>
  <rect x="164" y="268" width="146" height="58" rx="6" fill="none" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="5 3"/>
  <text x="20" y="292" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">④ 과한 LLM 대체</text>
  <text x="20" y="312" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">SQL 차트 선택기</text>
  <text x="174" y="292" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--text-color)">열린 문제</text>
  <text x="174" y="312" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">PR 리뷰 AUC 0.52</text>
</svg>
<figcaption>원문은 네 가지 활용법마다 "But…"으로 시작하는 반례를 하나씩 붙인다. 왼쪽이 성공 사례, 오른쪽이 그 경계다.</figcaption>
</figure>

## 핵심 내용

### 출발점: LLM은 말이 많다

원문은 불평으로 시작한다. 간단한 질문을 해도 LLM은 몇백 단어짜리 "it depends"를 늘어놓는다. 결정 모델은 구조화된 질문을 받아 **타입이 정해진 답과 확률**을 돌려준다. 원문의 예시는 Jev가 지원하는 세 가지 질문 형식이다.

| 형식 | 질문 예시 | 답 |
| --- | --- | --- |
| Noul (예/아니오) | 고슴도치는 포유류인가? | Yes, 0.99 |
| Choice (선택지 중 하나) | 고슴도치는 어느 동물 분류에 속하나? | Mammal, 0.99 |
| Score | 고슴도치의 현재 보전 등급은? | Least Concern, 0.77 |

핵심 주장은 이렇다. LLM은 자유 형식의, 지나치게 확신에 찬 문장을 내놓는다. 결정 모델은 **모델의 불확실성을 명시적으로 드러낸다.** 보정(calibration)이 잘 된 모델이라면 0.8짜리 답은 대략 80% 맞고, 0.5는 동전 던지기라는 뜻이다. PostHog는 여러 활용 사례를 실험했고, 그중 몇 개가 프로덕션까지 갔다.

### 1. 비싼 LLM 호출의 관문으로 쓴다

원문은 TypeSafe AI의 수치를 인용해 결정 모델이 프런티어 모델보다 **최대 444.6배 싸고 193.6배 빠르다**고 소개한다. 그래서 비싼 LLM 호출이 애초에 필요한지부터 판정하게 할 수 있다.

사례는 사용자 세션 녹화를 보고 요약해 주는 제품 **Replay Vision**의 개인정보(PII) 제거 파이프라인이다.

- 각 세션 요약에 예/아니오 질문 두 개를 던진다. ① "실존 인물의 이름이 나오는가?" ② "연락처나 ID가 드러나는가?" 질문 하나로 뭉뚱그렸을 때보다 **좁은 질문 둘로 나누자 오탐이 약 1/10로 줄었다.**
- 둘 중 하나라도 **0.4 이상**이면 Gemini가 개인정보를 빼고 요약을 다시 쓰고, 다시 검사를 받는다.
- 둘 다 0.4 미만이면 깨끗한 것으로 보고 통과시킨다. 프로덕션에서 **98.7%가 LLM 호출 없이 통과**한다.

결정 모델이 없었다면 빈틈이 생기는 프롬프트와 정규식을 계속 손보거나, 1%를 잡으려고 모든 요약을 Gemini에 보내야 했을 것이라고 원문은 말한다.

```mermaid
flowchart TB
    S["세션 요약"] --> Q1["Q1. 실존 인물의<br/>이름이 나오는가?"]
    S --> Q2["Q2. 연락처나 ID가<br/>드러나는가?"]
    Q1 --> D{"둘 중 하나라도<br/>0.4 이상?"}
    Q2 --> D
    D -- "아니오: 둘 다 0.4 미만" --> P["깨끗함 · 통과<br/>(프로덕션 98.7%, LLM 호출 없음)"]
    D -- "예" --> G["Gemini가 개인정보를 빼고<br/>요약 재작성"]
    G -- "다시 검사" --> S
```

#### 반례: 결정 모델도 틀린다

0.85라는 확률도 **검사 1,000건마다 약 150건이 틀린다**는 뜻이다. 그러니 오탐(false positive)과 미탐(false negative)에 미리 대비해야 한다.

- PII 사례에서 오탐의 비용은 LLM 호출 한 번이 더 드는 것뿐이다. 미탐은 개인정보를 깨끗한 데이터로 저장해 버린다. 그래서 임계값을 **0.4로 낮게** 잡았다.
- 반대로 오탐이 더 비싸면 임계값을 높인다. PostHog의 Slack 봇은 이제 태그되지 않아도 채널 메시지에 답할 수 있다. 성가시지 않으려고 모든 메시지에 ① 정보를 묻는 메시지인가, ② PostHog가 답할 수 있는가를 묻고, **둘 다 0.85 이상**인 메시지에만 반응한다.

> **원문 takeaway**: 비싼 LLM 호출 앞에서 결정 모델로 작업을 거르고, 임계값은 어느 쪽 실수가 더 비싼지에 따라 정하라.

### 2. 모델 라우터로 쓴다

같은 Slack 봇이 결정 모델을 **모델 라우터**로도 쓴다. 봇이 태그되면 먼저 메시지가 특정 모델을 지정했는지 확인한다. 지정하지 않았으면 Choice 질문 하나로 후보 목록에서 고른다.

> "Pick the cheapest option that will most likely finish the task correctly on the first try. A failed run costs more than a smarter option."
> (첫 시도에 과제를 제대로 끝낼 가능성이 가장 높은 옵션 중 가장 싼 것을 골라라. 실패한 실행은 더 똑똑한 옵션보다 비싸다.)

후보마다 그 모델이 무엇을 잘하는지 짧은 설명이 붙는다. 예를 들어 GPT Luna는 "가볍고 아주 싼 모델. 짧은 답, 조회, 요약, 아주 작은 수정에 좋다"고 적혀 있다. 결정 모델은 요청을 각 옵션의 설명과 비교해 점수를 매긴다. 원문 도식에는 상대 비용이 다른 여러 후보(Claude와 GPT 계열 모델들)와, 동점일 때 이기는 개인·프로젝트 기본값이 함께 그려져 있다.

#### 반례: 모델끼리 호환된다고 가정하지 말라

태스크, 모델, 제공사마다 임계값이 다르다. Error Tracking에서 비슷한 로그를 자동 병합하는 실험을 했는데, **같은 모델의 v1과 v2 사이에서 임계값이 바뀌었다.** 그래서 임계값을 PostHog 프로젝트별로 설정할 수 있게 만들고, 사람이 라벨링한 데이터로 다시 보정하는 동안 판정기를 **섀도 모드**로 돌렸다.

이 경험이 그로스 팀의 Fernando가 일찍부터 **모델 중립 인터페이스**를 밀어붙인 이유 중 하나였다. 지금 PostHog에는 자체 호스팅 모델까지 포함해 모델을 갈아 끼우고 시험해 볼 수 있는 사내 AI 게이트웨이가 있다.

> **원문 takeaway**: 자유 형식의 LLM 요청은 Choice 질문으로 감당 가능한 가장 싼 모델에 라우팅하라. 단, 임계값은 이월되지 않으니 태스크별·모델별로 정하라.

### 3. 겉으로 보고 판정할 수 있는 검사에 쓴다

맥락이 더 필요하거나 추론을 이어 붙여야 하는 질문은 LLM이 낫다. 그래도 입력을 **평평하게 펴거나 전처리해서 겉으로 보고 판정할 수 있게(face-value)** 만들 수 있다면 결정 모델을 쓸 수 있다.

Replay Vision에서 사용자가 "onboarding friction" 같은 주제로 검색하면, 임베딩 거리의 특성 때문에 엉뚱한 결과가 섞일 수 있다. 의미가 가깝다고 해서 검색에 맞는 것은 아니다. 그렇다고 결정 모델에 "검색어에 맞는 세션 상위 10개를 순위 매겨라"를 시킬 수는 없다. 너무 복잡하다.

그래서 일을 나눴다.

1. 임베딩 검색으로 후보 세션 목록(도식상 가장 가까운 20개)을 뽑는다.
2. 결정 모델은 각 결과에 대해 하나만 묻는다. "이 요약이 검색이 찾는 세션을 묘사하는가?"
3. 그 확률로 결과를 다시 정렬한다. 원문 도식에서는 "Stuck on data source step, leaves" 세션이 0.91을 받아 맨 위로 올라가고, 의미만 가까웠던 결과들은 0.07·0.03으로 내려간다.

테스트 쿼리 20개에서 **순위 품질이 약 25% 좋아졌다.**

<figure class="post-figure">
<svg role="img" aria-label="세 단계로 위에서 아래로 흐르는 재정렬 도식. 1단계 임베딩 검색이 검색어 onboarding friction에 가까운 후보 20개를 뽑는다. Stuck on data source step 세션은 목록 중간에 있다. 2단계 결정 모델이 후보마다 이 요약이 검색이 찾는 세션을 묘사하는가를 한 번씩 묻고, 해당 세션은 0.91을 받는다. 3단계 확률순으로 다시 정렬하자 그 세션이 맨 위로 올라온다. 테스트 쿼리 20개에서 순위 품질이 약 25% 좋아졌다." viewBox="0 0 320 516" xmlns="http://www.w3.org/2000/svg">
  <title>임베딩 검색 → 결정 모델 단발 판정 → 확률순 재정렬</title>
  <defs><marker id="phRerankArrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="var(--gold)"/></marker></defs>
  <rect x="10" y="10" width="300" height="142" rx="8" fill="currentColor" opacity="0.04"/>
  <rect x="10" y="10" width="300" height="142" rx="8" fill="none" stroke="var(--border-color)" stroke-width="1.5"/>
  <circle cx="30" cy="34" r="11" fill="var(--secondary-color)"/>
  <text x="30" y="38.5" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--bg-panel)">1</text>
  <text x="48" y="39" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="var(--text-color)">임베딩 검색 · 가까운 20개</text>
  <text x="24" y="66" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">검색어: onboarding friction</text>
  <rect x="24" y="76" width="272" height="16" rx="3" fill="currentColor" opacity="0.12"/>
  <rect x="24" y="96" width="272" height="16" rx="3" fill="currentColor" opacity="0.12"/>
  <rect x="24" y="116" width="272" height="16" rx="3" fill="var(--accent-color)" opacity="0.12"/>
  <rect x="24" y="116" width="272" height="16" rx="3" fill="none" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="30" y="128.5" font-family="var(--font-body)" font-size="11.5" fill="var(--text-color)">Stuck on data source step</text>
  <text x="160" y="146" text-anchor="middle" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">⋯ (의미가 가깝다 ≠ 검색에 맞다)</text>
  <line x1="160" y1="156" x2="160" y2="178" stroke="var(--gold)" stroke-width="2" marker-end="url(#phRerankArrow)"/>
  <text x="172" y="171.0" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">쌍마다 한 번씩</text>
  <rect x="10" y="182" width="300" height="152" rx="8" fill="currentColor" opacity="0.04"/>
  <rect x="10" y="182" width="300" height="152" rx="8" fill="none" stroke="var(--border-color)" stroke-width="1.5"/>
  <circle cx="30" cy="206" r="11" fill="var(--secondary-color)"/>
  <text x="30" y="210.5" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--bg-panel)">2</text>
  <text x="48" y="211" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="var(--text-color)">결정 모델 · 예/아니오 ×20</text>
  <text x="24" y="238" font-family="var(--font-body)" font-size="12" font-style="italic" fill="var(--text-color)">"이 요약이 검색이 찾는</text>
  <text x="24" y="254" font-family="var(--font-body)" font-size="12" font-style="italic" fill="var(--text-color)">세션을 묘사하는가?"</text>
  <rect x="24" y="264" width="170" height="16" rx="3" fill="currentColor" opacity="0.12"/>
  <rect x="200" y="267" width="62" height="10" rx="2" fill="currentColor" opacity="0.1"/>
  <rect x="200" y="267" width="4.3" height="10" rx="2" fill="var(--secondary-color)" opacity="0.6"/>
  <rect x="24" y="284" width="170" height="16" rx="3" fill="currentColor" opacity="0.12"/>
  <rect x="200" y="287" width="62" height="10" rx="2" fill="currentColor" opacity="0.1"/>
  <rect x="200" y="287" width="1.9" height="10" rx="2" fill="var(--secondary-color)" opacity="0.6"/>
  <rect x="24" y="304" width="170" height="16" rx="3" fill="var(--accent-color)" opacity="0.12"/>
  <rect x="24" y="304" width="170" height="16" rx="3" fill="none" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="30" y="316.5" font-family="var(--font-body)" font-size="11.5" fill="var(--text-color)">Stuck on data source step</text>
  <rect x="200" y="307" width="62" height="10" rx="2" fill="currentColor" opacity="0.1"/>
  <rect x="200" y="307" width="56.4" height="10" rx="2" fill="var(--accent-color)" opacity="1"/>
  <text x="268" y="316.5" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--accent-color)">0.91</text>
  <line x1="160" y1="338" x2="160" y2="360" stroke="var(--gold)" stroke-width="2" marker-end="url(#phRerankArrow)"/>
  <text x="172" y="353.0" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">확률순 정렬</text>
  <rect x="10" y="364" width="300" height="142" rx="8" fill="currentColor" opacity="0.04"/>
  <rect x="10" y="364" width="300" height="142" rx="8" fill="none" stroke="var(--border-color)" stroke-width="1.5"/>
  <circle cx="30" cy="388" r="11" fill="var(--secondary-color)"/>
  <text x="30" y="392.5" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="var(--bg-panel)">3</text>
  <text x="48" y="393" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="var(--text-color)">확률순 재정렬</text>
  <rect x="24" y="404" width="272" height="16" rx="3" fill="var(--accent-color)" opacity="0.12"/>
  <rect x="24" y="404" width="272" height="16" rx="3" fill="none" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="30" y="416.5" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--text-color)">Stuck on data source step</text>
  <text x="290" y="416.5" text-anchor="end" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--accent-color)">0.91</text>
  <rect x="24" y="424" width="272" height="16" rx="3" fill="currentColor" opacity="0.12"/>
  <rect x="24" y="444" width="272" height="16" rx="3" fill="currentColor" opacity="0.12"/>
  <text x="160" y="490" text-anchor="middle" font-family="var(--font-body)" font-size="12" fill="var(--text-light)">테스트 쿼리 20개 · 순위 품질 약 25% 개선</text>
</svg>
<figcaption>"상위 10개를 골라라" 대신 (검색어, 후보) 한 쌍씩 판정하고, 정렬은 그 확률로 한다.</figcaption>
</figure>

#### 반례: 다단계 추론은 피하라

임베딩이 준비되기 전에 PostHog는 사람이 볼 가치가 있는 세션을 모은 "Highlights" 피드를 결정 모델로 순위 매기려 했다. 질문은 두 개였다. ① 볼 가치가 있는 세션인가? ② 그렇다면 왜인가? (선택지: 화면에 에러, 느리거나 멈춤, 사용자 혼란, 사용자 포기 등)

두 질문을 차례로 처리하려면 매시간 도는 잡이 큰 요청(최대 32세션, 요청당 12~38k 토큰)을 보내야 했다. 이 요청들이 **모델 서버를 뒤덮어 다른 제품의 호출을 몇 시간씩 막았다.** 기술적으로는 결정 모델을 사슬로 엮어 다단계 판단을 할 수 있지만, 운영 측면에서는 할 만한 가치가 없었다. 그런 일은 LLM에 맡기거나, 임베딩 검색 사례처럼 무거운 처리를 결정 모델 앞단에서 끝내야 한다.

> **원문 takeaway**: 결정 모델은 눈앞에 있는 것을 한 번에 판정한다. 다단계 추론은 LLM에 맡겨라.

### 4. 과한 LLM 대신 쓴다

결정 모델은 LLM이 너무 느리거나 비싸서 과한 모든 일을 맡을 수 있다. 예는 SQL 쿼리 결과의 **차트 선택기**다. 예전에는 결정론적 규칙으로 시각화를 골랐다.

- 날짜 컬럼 + 숫자 컬럼 + 여러 행 → Line chart
- 텍스트 컬럼 2개 이상 + 숫자 → Heatmap
- 숫자 컬럼이 있으면 → Bar chart

지금은 결정 모델이 SQL 자체(조직이 동의한 경우)와 결과의 **첫 세 행**을 보고 더 나은 차트를 제안한다. 브라우저별 페이지뷰 쿼리에서 기존 규칙은 단순 집계 line chart를 골랐다. Jev는 브라우저별로 나눈 bar chart를 골라 날짜별 비교가 쉬워졌다.

#### 반례: 열린 문제는 LLM에 남겨라

더 열린 문제는 여전히 LLM의 몫이다. 호기심에 PostHog는 사내 PR 리뷰 에이전트가 낸 지적들을 Jev로 순위 매겨 봤다. "이 변경이 개발자의 주의를 끌 가치가 있는가"를 대략 묻는 Noul 질문 다섯 개를 썼고, 결과는 **AUC 0.52**로 결론을 내릴 수 없는 수준이었다.

LLM이라면 맥락을 더 보내서 풀겠지만 Jev는 큰 요청을 처리하지 못한다. 원문 각주에 따르면 Jev는 기본값으로 요청당 64k, 질문당 32k 토큰을 받는다. 옵트인 헤더로 둘 다 262k까지 늘릴 수 있지만, TypeSafe도 이 장문 모드가 더 느리고 덜 정확하다고 경고한다. 일반적인 결정 모델은 이런 추론을 하도록 만들어지지 않았다.

다만 **하이브리드 결정 모델**이 이 틈을 메울 수 있다. PostHog 사내 AI 연구팀이 만든 [Jeeves](https://github.com/PostHog/jeeves)는 확신이 없을 때 **판정 전에 추론하는** 결정 모델이다. 지금은 PostHog에서 모델을 지정하지 않은 모든 판정 호출의 기본값이 됐고, 다른 개발자들이 만든 [Kev](https://github.com/jaredpalmer/kev) 같은 비슷한 변형도 있다.

> **원문 takeaway**: 언어 모델을 쓰기엔 너무 단순하고 정규식으로 처리하기엔 너무 모호한 입력에는 결정 모델을 평가기로 써라. 그보다 복잡한 일은 아직 결정 모델에 넘기기엔 벅차다. 적어도 지금은.

원문은 "이 글이 두 달 뒤면 낡을 것"이라는 필자의 한 줄로 끝난다.

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다.

### "But" 절이 이 글의 진짜 가치다

이 글의 네 가지 활용법 자체는 새롭지 않다. [판단을 코드에 꽂기](/2026/09/21/jev-probability-threshold-design-pattern.html)에서 정리한 세 활용 영역(컨텍스트 찾기, 작업 검사, 의사결정)과 "값싼 판정기를 triage로 배치한다"는 원칙이 거의 그대로 대응한다. 관문은 triage, 재정렬은 컨텍스트 찾기, 라우팅과 차트 선택은 의사결정이다. 새로운 것은 **반례 쪽**이다. 버전이 바뀌자 임계값이 움직인 일, 다단계 잡이 모델 서버를 몇 시간 막은 일, AUC 0.52로 끝난 PR 리뷰 실험은 벤더 문서에 나오지 않는 정보다. 실무자에게는 "어디에 쓰면 안 되는가"가 "어디에 쓸 수 있는가"보다 비싼 정보다.

### 임계값은 모델 설정이 아니라 제품 정책이다

PII 관문의 0.4와 Slack 봇의 0.85는 같은 모델에서 나온 숫자인데 방향이 반대다. 미탐이 치명적인 곳은 낮게, 오탐이 성가신 곳은 높게 잡았다. 이것은 모델의 성질이 아니라 **비용 비대칭에 대한 제품 결정**이고, 그래서 코드로 꺼내 버전 관리해야 한다. JEV 시리즈 6단계가 "판단은 모델이, 정책은 코드가"라고 정리한 분리가 바로 이것이다. PostHog가 임계값을 프로젝트별 설정으로 뺀 것은 이 원칙을 한 단계 더 밀고 간 결과로 읽힌다.

한 가지 짚어 둘 점이 있다. 원문이 쓴 "0.85면 1,000건에 약 150건이 틀린다"는 계산은 **보정이 잘 됐다는 전제** 위에서만 성립한다. 같은 모델의 v1과 v2 사이에서 임계값이 움직였다는 일화는 거꾸로 보면, 확률의 의미가 모델 버전에 묶여 있고 보정이 이월되지 않는다는 증거다. [확률 보정](/2026/09/21/jev-probability-calibration.html) 편에서 다룬 "도메인 이동 시 보정 붕괴"가 버전 이동에서도 일어난다는 사례다. 섀도 모드로 돌리면서 사람이 라벨링한 데이터로 재보정한 PostHog의 대응은 교과서적인 절차다. 반대로 말하면, 이 절차 없이 벤더가 준 확률을 그대로 if문에 꽂으면 위험하다.

### 성공 패턴의 공통점: 질문을 쪼개고, 무거운 일은 앞단에서 끝낸다

성공 사례에는 공통 구조가 있다.

- **질문을 좁게 쪼갰다.** PII 질문을 둘로 나누자 오탐이 1/10이 됐다. 결정 모델의 성능은 모델보다 **질문 설계**에 더 크게 좌우된다는 신호다.
- **판정 단위를 한 쌍으로 줄였다.** "상위 10개를 골라라"는 실패하고, "이 쌍이 맞는가"를 20번 묻는 것은 성공했다. 순위라는 전역 문제를 이진 판정의 반복으로 바꾸고, 정렬은 코드가 한다.
- **비싼 일은 결정 모델 바깥에서 했다.** 임베딩이 후보를 좁히고 결정 모델은 마지막 거르기만 한다.

실패 사례는 이 구조를 거꾸로 했다. Highlights 피드는 판정 안에 "왜?"라는 추론을 넣었고, 입력도 컸다. 실패 원인이 정확도가 아니라 **운영**(서버 포화)이었다는 점이 눈에 띈다. 결정 모델의 값어치가 저지연·저비용에 있으니, 큰 요청으로 그 성질을 깨뜨리면 장점이 함께 사라진다. 이는 [자기회귀 추론의 비용 구조](/2026/09/21/jev-autoregressive-inference-cost-structure.html)에서 본 것처럼 짧은 출력이라도 prefill 비용이 입력 길이에 비례한다는 사실과도 맞물린다.

### 라우터 프롬프트의 문장 한 줄

라우터 질문의 둘째 문장 "A failed run costs more than a smarter option"은 작지만 영리하다. 그냥 "가장 싼 것"을 고르라고 하면 라우터는 싼 모델 쪽으로 치우친다. 실패 비용을 질문 안에 명시해서 선택 기준을 **기대 비용**으로 바꿔 놓았다. 결정 모델의 질문 문장 자체가 비용 함수 역할을 한다는 점에서, 프롬프트 엔지니어링이 판정 정책 설계로 옮겨 가는 모습을 보여 준다.

### 아쉬운 점과 이견

- **수치의 출처가 섞여 있다.** "444.6배 싸고 193.6배 빠르다"는 PostHog의 측정이 아니라 각주가 밝히듯 TypeSafe AI의 수치다. 98.7%, 1/10, 약 25%는 사내 측정인데 표본 크기나 평가 방법은 제시되지 않았다(재정렬은 쿼리 20개라는 것만 나온다). 사례 보고서로는 충분하지만, 내 시스템의 기대치로 옮겨 쓸 숫자는 아니다.
- **Jeeves를 둘러싼 이해관계.** 하이브리드 모델 Jeeves는 PostHog 사내 팀이 만든 것이다. "한계를 메운다"는 서술이 객관적 평가인지 홍보인지 원문만으로는 가리기 어렵다. 다만 "확신이 없을 때만 추론한다"는 설계는 [한계와 전망](/2026/09/21/jev-limits-and-system-one-market.html)에서 정리한 test-time compute 부재라는 상한을 정면으로 겨냥한 것이라, 방향 자체는 설득력이 있다.
- **"두 달 뒤면 낡는다"는 자기 진단은 절반만 맞다고 본다.** 컨텍스트 한도나 AUC 같은 구체적 경계는 금방 바뀔 수 있다. 하지만 "질문을 좁게, 판정은 한 번에, 임계값은 비용 비대칭으로, 버전마다 재보정"이라는 설계 원칙은 모델이 바뀌어도 오래 갈 것이다.

### 계보에서 본 위치

[판단의 계보](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html)의 관점에서 보면 PostHog의 사례는 흥미로운 지점에 있다. 차트 선택기는 **결정론적 규칙을 결정 모델로 대체**했고, PII 관문은 **LLM 호출을 결정 모델로 걸렀다.** 결정 모델이 규칙(아래)과 LLM(위) 사이의 빈칸을 양쪽에서 잠식한다. 원문 결론의 "LLM을 쓰기엔 너무 단순하고, 정규식으로는 너무 모호한 입력"이 그 빈칸의 정확한 정의다. 지도학습 분류기는 태스크마다 학습 데이터가 필요해서 이 빈칸을 비워 뒀는데, 결정 모델은 zero-shot으로 이곳을 채운다.

## 적용 포인트

- **LLM 호출 목록을 훑고 "이 호출의 출력이 사실상 예/아니오나 선택지인가?"를 물어라.** 그렇다면 결정 모델 후보다. 특히 "대부분은 통과하고 소수만 처리가 필요한" 호출은 관문 패턴의 1순위다.
- **질문 하나에 두 가지 조건을 담지 말라.** PII 사례처럼 좁은 질문 여러 개로 쪼개고, 결합(OR/AND)은 코드에서 하라.
- **임계값을 정하기 전에 오탐과 미탐의 비용을 적어 보라.** 미탐이 치명적이면 낮게, 오탐이 성가시면 높게 잡는다. 그 숫자는 설정 파일이나 코드로 빼서 리뷰를 받게 하라.
- **임계값은 태스크별·모델별로 둔다.** 모델이나 버전을 바꿀 때는 섀도 모드로 돌리고, 라벨링한 데이터로 [보정](/2026/09/21/jev-probability-calibration.html)을 다시 확인한 다음 전환한다.
- **순위 문제는 쌍 단위 판정으로 바꿔라.** 후보는 임베딩·검색으로 좁히고, 결정 모델에는 "(질의, 후보)가 맞는가"만 묻고, 정렬은 확률로 한다.
- **결정 모델 호출의 입력 크기와 호출 빈도를 감시하라.** 큰 배치 잡이 다른 제품의 실시간 판정을 막을 수 있다. 사슬형 판단이 필요해지면 LLM으로 넘길 때라는 신호다.
- **모델 라우터 질문에 실패 비용을 넣어라.** "가장 싼 것"이 아니라 "첫 시도에 성공할 가장 싼 것"을 묻고, 각 후보 모델에 무엇을 잘하는지 한 줄 설명을 붙인다.
- **모델 중립 인터페이스(게이트웨이)를 일찍 깔아라.** 임계값이 모델에 묶여 있다는 사실은 모델 교체가 곧 재보정 프로젝트라는 뜻이다. 교체와 비교 실험이 쉬워야 그 비용을 감당할 수 있다.

## 마무리

이 글이 설득력 있는 이유는 결정 모델을 찬양하지 않기 때문이다. 네 가지 성공 사례마다 그 사례의 경계를 보여 주는 실패담이 붙어 있다. 그 결과 남는 것은 "LLM이냐 결정 모델이냐"의 이분법이 아니라 **분업 설계**다. 무거운 처리와 열린 추론은 임베딩·LLM이 맡고, 결정 모델은 그 사이에서 좁게 쪼갠 질문 하나에 확률 하나로 답하며, 그 확률을 어떻게 쓸지는 비용 비대칭을 반영한 코드가 정한다. JEV 시리즈가 이론으로 그린 '판단 레이어'가 실제 제품에서 어떤 모양이 되는지 확인하기 좋은 글이다.

### 더 읽어보기

- [원문 — Not everything needs an LLM (Jina Yoon, PostHog)](https://newsletter.posthog.com/p/decision-models)
- [Hacker News 토론 — Not Everything Needs an LLM](https://news.ycombinator.com/item?id=50535740)
- [PostHog/jeeves (GitHub)](https://github.com/PostHog/jeeves) — 원문이 소개한, 확신이 없을 때 추론하는 하이브리드 결정 모델
- [JEV Essential Curriculum — 판단 특화 모델의 배경·본질·활용](/2026/09/21/jev-essential-curriculum.html) — 이 글의 배경 지식을 7단계로 정리한 로드맵
- [판단을 코드에 꽂기 — 확률 + 임계값 설계 패턴 (JEV Essential 6단계)](/2026/09/21/jev-probability-threshold-design-pattern.html) — PostHog의 관문·라우터·재정렬이 그대로 대응하는 설계 패턴
- [확률 보정 (Calibration) — 신뢰할 수 있는 확률의 조건과 RLCD (JEV Essential 4단계)](/2026/09/21/jev-probability-calibration.html) — "0.8이면 80% 맞는다"가 성립하는 조건, 버전·도메인 이동 시 재보정이 필요한 이유
- [판단의 계보 — 분류기, LLM-as-Judge, 판단 특화 모델 (JEV Essential 3단계)](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html) — 규칙과 LLM 사이의 빈칸을 결정 모델이 채우는 맥락
- [자기회귀 추론의 비용 구조 — prefill vs generation (JEV Essential 2단계)](/2026/09/21/jev-autoregressive-inference-cost-structure.html) — 큰 입력이 결정 모델의 저지연을 깨뜨리는 이유
- [한계와 전망 — test-time compute 부재와 System One 시장 (JEV Essential 7단계)](/2026/09/21/jev-limits-and-system-one-market.html) — 다단계 추론 실패와 Jeeves 같은 하이브리드가 나오는 배경
- [Jev와 구조화 출력의 재발견 (Sean Goedecke)](/2026/09/20/jev-structured-output-interesting-again.html) — 70ms 판정을 새 컴퓨팅 프리미티브로 보는 관점
- [0.7초 만에 내 글 전부를 심사한 모델: TypeSafe Jev 미니 바이브 체크 (Mike Taylor)](/2026/09/20/mini-vibe-check-typesafe-jev.html) — 다른 사용자가 써 본 Jev 체험기
- [Jev 아키텍처의 가면을 벗기다 (Archer Hume)](/2026/09/22/jevs-architecture-unmasked.html) — API 프로빙으로 본 Jev의 내부 구조
