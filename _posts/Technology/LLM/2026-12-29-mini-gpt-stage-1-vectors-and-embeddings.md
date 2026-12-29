---
layout: post
title: "Mini GPT 1단계: 벡터 연산과 임베딩 조회를 TypeScript로 만들기"
date: 2026-12-29 00:01:00
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, embedding, vector, typescript, projects]
published: true
excerpt: "내적, 노름, 코사인 유사도, 행렬-벡터 곱을 라이브러리 없이 만들고 원-핫과 밀집 벡터를 비교합니다. 원-핫에서는 단어 66쌍의 유사도가 모두 0이었고, 손으로 정한 6차원 임베딩에서는 강아지의 첫 이웃이 고양이로 나왔습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="왼쪽 원-핫에서는 강아지, 고양이, 서울이 서로 직각인 세 축이라 코사인 유사도가 모두 0이다. 오른쪽 임베딩에서는 강아지와 고양이 화살표가 거의 겹치고 서울은 다른 방향을 가리킨다." viewBox="0 0 640 300" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>원-핫과 임베딩의 차이</title>
  <defs>
    <marker id="mg1-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="mg1-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
  </defs>
  <text x="160" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">원-핫: 모든 단어가 직각</text>
  <text x="480" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">임베딩: 방향이 뜻을 담는다</text>
  <line x1="150" y1="190" x2="150" y2="70" stroke="currentColor" stroke-width="2" marker-end="url(#mg1-a)"/>
  <line x1="150" y1="190" x2="270" y2="220" stroke="currentColor" stroke-width="2" marker-end="url(#mg1-a)"/>
  <line x1="150" y1="190" x2="50" y2="250" stroke="currentColor" stroke-width="2" marker-end="url(#mg1-a)"/>
  <text x="150" y="60" text-anchor="middle" font-size="13" fill="currentColor">강아지</text>
  <text x="272" y="242" text-anchor="middle" font-size="13" fill="currentColor">고양이</text>
  <text x="50" y="272" text-anchor="middle" font-size="13" fill="currentColor">서울</text>
  <text x="196" y="150" text-anchor="middle" font-size="13" fill="currentColor" opacity="0.8">코사인 0</text>
  <line x1="320" y1="40" x2="320" y2="280" stroke="currentColor" stroke-width="1" stroke-dasharray="4 5"/>
  <line x1="380" y1="240" x2="560" y2="96" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#mg1-b)"/>
  <line x1="380" y1="240" x2="580" y2="118" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#mg1-b)"/>
  <line x1="380" y1="240" x2="404" y2="70" stroke="currentColor" stroke-width="2" marker-end="url(#mg1-a)"/>
  <text x="560" y="84" text-anchor="middle" font-size="13" fill="currentColor">강아지</text>
  <text x="600" y="136" text-anchor="middle" font-size="13" fill="currentColor">고양이</text>
  <text x="404" y="60" text-anchor="middle" font-size="13" fill="currentColor">서울</text>
  <text x="540" y="190" text-anchor="middle" font-size="13" fill="currentColor">강아지·고양이 0.996</text>
  <text x="468" y="112" text-anchor="middle" font-size="13" fill="currentColor">강아지·서울 0.397</text>
  <text x="480" y="284" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.8">화살표 각도는 개념을 보이는 스케치입니다</text>
</svg>
<figcaption>원-핫 벡터는 어떤 두 단어를 골라도 직각이다. 임베딩은 비슷한 단어를 비슷한 방향에 둔다. 숫자는 이 글의 실험에서 나온 코사인 유사도다.</figcaption>
</figure>

[Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)의 1단계입니다. 컴퓨터는 "강아지"라는 글자에서 뜻을 읽지 못합니다. 그래서 언어 모델은 단어를 숫자 묶음, 곧 벡터로 바꿔서 다룹니다. 이 글에서는 그 벡터를 다루는 연산을 직접 만들고, 단어를 벡터로 나타내는 두 방법을 비교합니다.

## 목표와 완료 기준

> **목표.** 단어를 숫자로 다루는 가장 단순한 방법(원-핫)에서 출발해, 왜 밀집 벡터(임베딩)가 필요한지와 벡터끼리 "가깝다"는 것이 무엇인지 코드로 확인합니다.
>
> **완료 기준.** 라이브러리 없이 만든 벡터 연산으로 단어 사이 유사도를 계산하고, 원-핫 표현에서는 왜 모든 단어가 같은 거리인지 설명할 수 있다.

**달성했습니다.** 벡터 연산과 이웃 검색 테스트 5개가 통과합니다. 원-핫 표현에서 서로 다른 단어 66쌍의 코사인 유사도는 모두 0이고, 거리는 모두 √2였습니다.

```mermaid
flowchart TD
    W["단어<br/>강아지"] --> ID["단어 번호<br/>0"]
    ID --> OH["원-핫 벡터<br/>12칸 중 한 칸만 1"]
    ID --> EM["임베딩 표의 0번 행<br/>숫자 6개"]
    OH --> C1["코사인 유사도<br/>다른 단어와 항상 0"]
    EM --> C2["코사인 유사도<br/>고양이와 높고 서울과 낮음"]
    C2 --> N["가까운 단어 찾기"]
```

## 만든 것

코드는 파일 두 개입니다. [`ts/src/vector.ts`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/ts/src/vector.ts)에 벡터 연산이 있고, [`ts/src/embedding.ts`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/ts/src/embedding.ts)에 임베딩 표와 이웃 검색이 있습니다. 런타임 의존성은 없습니다.

### 벡터 연산

**내적**은 같은 자리의 숫자를 곱해서 모두 더한 값입니다. **노름**은 벡터의 길이입니다. **코사인 유사도**는 내적을 두 벡터의 길이로 나눈 값이라 길이의 영향이 사라지고 방향만 남습니다. 같은 방향이면 1, 직각이면 0, 반대 방향이면 -1입니다.

```typescript
export function dot(a: Vector, b: Vector): number {
  if (a.length !== b.length) throw new RangeError(`dimension mismatch: ${a.length} vs ${b.length}`);
  let sum = 0;
  for (let i = 0; i < a.length; i++) sum += a[i] * b[i];
  return sum;
}
```

```typescript
export function cosine(a: Vector, b: Vector): number {
  const scale = norm(a) * norm(b);
  if (scale === 0) throw new RangeError("cosine similarity is undefined for a zero vector");
  return dot(a, b) / scale;
}
```

길이가 0인 벡터는 방향이 없습니다. 그대로 나누면 `NaN`이 나와 뒤의 정렬을 조용히 망가뜨리므로 예외를 던지게 했습니다.

### 임베딩 조회와 이웃 검색

임베딩 표는 단어마다 행이 하나씩 있는 행렬입니다. 단어 벡터를 꺼내는 일은 그 단어 번호의 행을 읽는 일입니다. 이웃 검색은 질의 단어를 뺀 모든 단어와 코사인 유사도를 계산하고 큰 순서로 정렬합니다.

```typescript
nearest(word: string, count: number): Neighbor[] {
  const query = this.lookup(word);
  return this.words
    .map((other, id) => ({ word: other, similarity: cosine(query, this.vectors[id]) }))
    .filter((neighbor) => neighbor.word !== word)
    .sort((a, b) => b.similarity - a.similarity)
    .slice(0, count);
}
```

어휘가 V개, 차원이 d개이면 이웃 검색 한 번에 V × d번의 곱셈과 정렬이 필요합니다. 단어 12개에서는 문제가 되지 않습니다.

### 실행 방법

```bash
git clone https://github.com/hwangjongtaek/orc-mini-gpt
cd orc-mini-gpt/ts
npm ci
npm test
npm run stage1
npm run report
```

## 측정 결과

측정 조건은 Apple M2 Max(32GB), Node v22.23.1, 난수 시드 42입니다. 이 단계의 숫자는 유사도라서 실행 속도와 관계가 없고, 같은 코드라면 같은 값이 나옵니다. 원본은 [`results/stage1/results.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage1/results.json)입니다.

### 손으로 정한 임베딩 표

단어 12개에 6개 축의 값을 직접 적었습니다. 학습한 값이 아니라 제가 정한 값입니다.

| 단어 | 동물 | 과일 | 도시 | 언어 | 크기 | 사람과 가까움 |
| --- | --- | --- | --- | --- | --- | --- |
| 강아지 | 0.9 | 0 | 0 | 0 | 0.2 | 0.9 |
| 고양이 | 0.9 | 0 | 0 | 0 | 0.1 | 0.8 |
| 호랑이 | 0.9 | 0 | 0 | 0 | 0.8 | 0.1 |
| 사과 | 0 | 0.9 | 0 | 0 | 0.1 | 0.5 |
| 바나나 | 0 | 0.9 | 0 | 0 | 0.2 | 0.4 |
| 수박 | 0 | 0.9 | 0 | 0 | 0.6 | 0.3 |
| 서울 | 0 | 0 | 0.9 | 0 | 0.9 | 0.6 |
| 부산 | 0 | 0 | 0.9 | 0 | 0.7 | 0.5 |
| 도쿄 | 0 | 0 | 0.9 | 0 | 1 | 0.3 |
| 파이썬 | 0.1 | 0 | 0 | 0.9 | 0.6 | 0.7 |
| 러스트 | 0 | 0 | 0 | 0.9 | 0.4 | 0.2 |
| 타입스크립트 | 0 | 0 | 0 | 0.9 | 0.5 | 0.5 |

### 원-핫과 밀집 벡터의 유사도

| 단어 쌍 | 원-핫 코사인 | 원-핫 거리 | 밀집 코사인 | 밀집 거리 |
| --- | --- | --- | --- | --- |
| 강아지, 고양이 | 0.000 | 1.414 | 0.996 | 0.141 |
| 강아지, 호랑이 | 0.000 | 1.414 | 0.681 | 1.000 |
| 강아지, 서울 | 0.000 | 1.414 | 0.397 | 1.483 |
| 서울, 부산 | 0.000 | 1.414 | 0.993 | 0.224 |
| 사과, 파이썬 | 0.000 | 1.414 | 0.307 | 1.386 |

원-핫 열은 어느 쌍이든 같은 숫자입니다. 강아지와 고양이, 강아지와 서울을 구분하지 못합니다. 밀집 벡터에서는 강아지와 고양이가 0.996, 강아지와 서울이 0.397로 갈라집니다.

두 척도의 차이도 보입니다. 강아지와 호랑이의 거리는 1.000으로 가깝다고 말하기 어렵지만 코사인은 0.681입니다. 이후 단계에서는 방향을 보는 코사인을 씁니다.

### 가까운 단어

| 단어 | 가까운 단어 3개 (코사인) |
| --- | --- |
| 강아지 | 고양이 0.996, 호랑이 0.681, 파이썬 0.505 |
| 고양이 | 강아지 0.996, 호랑이 0.664, 파이썬 0.455 |
| 호랑이 | 강아지 0.681, 고양이 0.664, 도쿄 0.498 |
| 사과 | 바나나 0.991, 수박 0.878, 강아지 0.353 |
| 바나나 | 사과 0.991, 수박 0.931, 강아지 0.309 |
| 수박 | 바나나 0.931, 사과 0.878, 서울 0.456 |
| 서울 | 부산 0.993, 도쿄 0.974, 파이썬 0.528 |
| 부산 | 서울 0.993, 도쿄 0.967, 파이썬 0.479 |
| 도쿄 | 서울 0.974, 부산 0.967, 호랑이 0.498 |
| 파이썬 | 타입스크립트 0.987, 러스트 0.916, 서울 0.528 |
| 러스트 | 타입스크립트 0.965, 파이썬 0.916, 서울 0.339 |
| 타입스크립트 | 파이썬 0.987, 러스트 0.965, 서울 0.466 |

같은 분류의 단어가 앞에 옵니다. 표를 그렇게 만들었으니 당연한 결과입니다. 이 표가 보여 주는 것은 검색 코드가 맞게 동작한다는 사실이지, 임베딩이 뜻을 배웠다는 사실이 아닙니다.

### 차원을 줄이면 달라지는 점

앞에서부터 몇 개의 축만 남기고 다시 검색했습니다.

| 남긴 차원 수 | 영벡터가 된 단어 | 강아지의 이웃 3개 (코사인) |
| --- | --- | --- |
| 1 | 8 | 고양이 1.000, 호랑이 1.000, 파이썬 1.000 |
| 2 | 5 | 고양이 1.000, 호랑이 1.000, 파이썬 1.000 |
| 4 | 0 | 고양이 1.000, 호랑이 1.000, 파이썬 0.110 |
| 5 | 0 | 고양이 0.994, 호랑이 0.874, 파이썬 0.210 |
| 6 | 0 | 고양이 0.996, 호랑이 0.681, 파이썬 0.505 |

축이 4개일 때 강아지는 고양이와 호랑이를 구분하지 못합니다. 둘 다 1.000입니다. "크기" 축을 더하면 호랑이가 0.874로 떨어지고, "사람과 가까움" 축까지 더하면 0.681이 됩니다. **차원은 단어를 구분할 수 있는 기준의 수**입니다.

### 무작위 벡터는 차원이 클수록 직각에 가까워집니다

2단계에서는 임베딩을 무작위 값으로 초기화합니다. 그 출발점이 어떤 모습인지 미리 봤습니다. 가우시안 난수 벡터 200개의 모든 쌍을 비교했습니다.

<figure class="post-figure">
<svg role="img" aria-label="차원이 2에서 512로 늘면 무작위 벡터 쌍의 코사인 절댓값 평균이 0.634에서 0.035로 줄어드는 선 그래프." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>무작위 벡터 200개의 쌍별 코사인 절댓값</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">무작위 벡터 200개의 쌍별 코사인 절댓값</text>
  <line x1="58" y1="306.0" x2="622" y2="306.0" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="310.0" font-size="13" fill="currentColor" text-anchor="end">0</text>
  <line x1="58" y1="248.4" x2="622" y2="248.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="252.4" font-size="13" fill="currentColor" text-anchor="end">0.25</text>
  <line x1="58" y1="190.8" x2="622" y2="190.8" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="194.8" font-size="13" fill="currentColor" text-anchor="end">0.5</text>
  <line x1="58" y1="133.1" x2="622" y2="133.1" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="137.1" font-size="13" fill="currentColor" text-anchor="end">0.75</text>
  <line x1="58" y1="75.5" x2="622" y2="75.5" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="79.5" font-size="13" fill="currentColor" text-anchor="end">1</text>
  <text x="58.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">2</text>
  <text x="199.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">8</text>
  <text x="340.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">32</text>
  <text x="481.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">128</text>
  <text x="622.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">512</text>
  <line x1="58" y1="306" x2="622" y2="306" stroke="currentColor" stroke-width="1.5"/>
  <text x="340.0" y="350.0" font-size="13" fill="currentColor" text-anchor="middle">차원 (로그 눈금)</text>
  <text x="8.0" y="54.0" font-size="13" fill="currentColor" >|코사인|</text>
  <line x1="148.0" y1="40" x2="174.0" y2="40" stroke="var(--accent-color)" stroke-width="2.2"/>
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >평균</text>
  <polyline points="58.0,159.8 199.0,239.2 340.0,273.0 481.0,289.9 622.0,297.9" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <circle cx="58.0" cy="159.8" r="4" fill="var(--accent-color)"/>
  <circle cx="199.0" cy="239.2" r="4" fill="var(--accent-color)"/>
  <circle cx="340.0" cy="273.0" r="4" fill="var(--accent-color)"/>
  <circle cx="481.0" cy="289.9" r="4" fill="var(--accent-color)"/>
  <circle cx="622.0" cy="297.9" r="4" fill="var(--accent-color)"/>
  <line x1="385.0" y1="40" x2="411.0" y2="40" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4"/>
  <text x="417.0" y="44.0" font-size="13" fill="currentColor" >최대</text>
  <polyline points="58.0,75.5 199.0,84.7 340.0,163.0 481.0,220.2 622.0,264.3" fill="none" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4" stroke-linejoin="round"/>
  <circle cx="58.0" cy="75.5" r="4" fill="var(--lore-arcane)"/>
  <circle cx="199.0" cy="84.7" r="4" fill="var(--lore-arcane)"/>
  <circle cx="340.0" cy="163.0" r="4" fill="var(--lore-arcane)"/>
  <circle cx="481.0" cy="220.2" r="4" fill="var(--lore-arcane)"/>
  <circle cx="622.0" cy="264.3" r="4" fill="var(--lore-arcane)"/>
</svg>
<figcaption>차원이 커지면 무작위 벡터 쌍의 코사인 절댓값이 0에 가까워진다. 시드 42, 벡터 200개, 19,900쌍.</figcaption>
</figure>

| 차원 | 쌍의 수 | 코사인 절댓값 평균 | 코사인 절댓값 최대 |
| --- | --- | --- | --- |
| 2 | 19,900 | 0.634 | 1.000 |
| 8 | 19,900 | 0.290 | 0.960 |
| 32 | 19,900 | 0.143 | 0.620 |
| 128 | 19,900 | 0.070 | 0.372 |
| 512 | 19,900 | 0.035 | 0.181 |

2차원에서는 우연히 겹치는 쌍이 많습니다. 128차원에서는 가장 가까운 쌍도 0.372입니다. 높은 차원에서 나온 높은 유사도는 우연이 아닐 가능성이 큽니다. 반대로 낮은 차원에서는 유사도 0.9도 근거가 약합니다.

### 저장 크기

| 어휘 수 | 원-핫에 필요한 숫자 | 밀집 차원 | 밀집에 필요한 숫자 |
| --- | --- | --- | --- |
| 12 | 144 | 6 | 72 |
| 10,000 | 100,000,000 | 128 | 1,280,000 |
| 50,000 | 2,500,000,000 | 128 | 6,400,000 |

이 표는 측정이 아니라 계산입니다. 원-핫을 행렬로 저장하면 어휘의 제곱만큼 숫자가 필요합니다. 실제 구현은 1의 위치만 저장하지만, 그 위치가 바로 단어 번호입니다.

## 실패와 막힌 곳

**차원을 줄이자 영벡터가 생겼습니다.** 축을 하나만 남기면 단어 12개 중 8개의 값이 모두 0이 됩니다. 이 벡터에는 방향이 없어서 코사인을 정의할 수 없습니다. 0을 돌려주면 "직각"이라는 틀린 뜻이 되므로 예외로 막았고, 차원 실험에서는 이런 단어를 빼고 뺀 개수를 표에 적었습니다.

**축이 1개나 2개일 때 강아지와 파이썬의 유사도가 1.000입니다.** 파이썬에는 이름의 유래인 뱀을 생각해 "동물" 값 0.1을 줬습니다. 남은 축이 동물뿐이면 0.9와 0.1은 길이만 다르고 방향은 같습니다. 코사인은 길이를 버리므로 둘을 같다고 봅니다. 코사인 유사도는 "얼마나 강한가"를 무시한다는 뜻입니다.

**의도하지 않은 이웃도 나왔습니다.** 강아지의 세 번째 이웃은 파이썬(0.505)입니다. 둘 다 "사람과 가까움" 값이 크기 때문입니다. 호랑이의 세 번째 이웃은 도쿄인데, 둘 다 "크기"가 큽니다. 축 하나를 여러 분류가 함께 쓰면 관계없는 단어도 가까워집니다.

## 결정과 근거

| 결정 | 근거 | 버린 대안 |
| --- | --- | --- |
| 유사도는 코사인 | 단어 빈도가 벡터 길이에 주는 영향을 뺄 수 있음 | 유클리드 거리 |
| 벡터는 `readonly number[]` | 읽기 쉽고 이 크기에서는 충분함 | `Float64Array`. 학습 루프가 있는 2단계에서 씀 |
| 영벡터와 차원 불일치는 예외 | `NaN`이 정렬까지 흘러가면 원인을 찾기 어려움 | 0 또는 `NaN` 반환 |
| 외부 라이브러리 없음 | 이 단계의 목적이 연산을 직접 만드는 것 | 수치 계산 패키지 |

## 내 코드로 설명하기

**원-핫에서는 왜 모든 단어가 같은 거리일까요?** `oneHot(size, id)`는 `id` 자리만 1인 벡터를 만듭니다. 서로 다른 두 단어는 1의 자리가 다릅니다. `dot`이 같은 자리끼리 곱하면 모든 항이 1 × 0, 0 × 1, 0 × 0 중 하나라서 합은 항상 0입니다. 거리는 √(1² + 1²) = √2로 고정됩니다. 단어가 무엇인지는 계산에 들어가지 않습니다.

**임베딩 조회는 왜 행렬 곱이라고 부를까요?** `stage1.ts`에서 임베딩 표를 전치한 행렬에 원-핫 벡터를 `matVec`으로 곱해 봤습니다. 12개 단어 모두에서 결과가 `lookup`이 돌려준 행과 정확히 같았습니다. 원-핫 벡터의 0이 다른 행을 모두 지우고 1이 한 행만 남기기 때문입니다. 그래서 신경망에서는 표에서 행을 읽는 빠른 방법을 쓰면서도 수식으로는 행렬 곱이라고 씁니다. 5단계에서 쓸 PyTorch의 `nn.Embedding`도 같은 일을 합니다.

이 단계의 임베딩은 제가 손으로 정했습니다. 단어가 수천 개이면 이 방법은 쓸 수 없습니다. 다음 단계에서는 문장에서 함께 나온 단어를 보고 이 표를 학습합니다.

### 다음 학습 (Next Learning)

- [2단계: TypeScript로 Word2Vec 만들기](/2026/12/29/mini-gpt-stage-2-word2vec.html)
- [Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)
- [CS336 1강: 개요와 토크나이제이션](/2026/06/26/cs336-lecture-1-overview-and-tokenization.html)
