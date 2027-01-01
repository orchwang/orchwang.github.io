---
layout: post
title: "Mini GPT 7단계: 학습 손실과 검증 손실로 과적합 지점 찾기"
date: 2026-12-29 00:07:00
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, gpt, overfitting, validation, dropout, projects]
published: true
excerpt: "기준 모델은 3,750스텝 무렵부터 학습 데이터를 외우기 시작했습니다. 드롭아웃 0.2는 9,000스텝까지 과적합을 막아 검증 손실을 4.394에서 4.227로 낮췄고, 학습 데이터를 25%로 줄이면 과적합이 1,000스텝으로 앞당겨졌습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="학습 손실은 계속 내려가고 검증 손실은 내려가다가 다시 오르는 개념 그림이다. 검증 손실이 가장 낮은 지점의 왼쪽은 배우는 구간, 오른쪽은 외우는 구간이다." viewBox="0 0 640 300" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>학습 손실과 검증 손실이 갈라지는 지점</title>
  <defs>
    <marker id="mg7-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="mg7-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
  </defs>
  <text x="320" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">외우기 시작하는 지점은 검증 손실만 알려 준다</text>
  <line x1="70" y1="250" x2="600" y2="250" stroke="currentColor" stroke-width="1.5" marker-end="url(#mg7-a)"/>
  <line x1="70" y1="250" x2="70" y2="48" stroke="currentColor" stroke-width="1.5" marker-end="url(#mg7-a)"/>
  <text x="335" y="276" text-anchor="middle" font-size="13" fill="currentColor">학습 스텝</text>
  <text x="66" y="42" text-anchor="middle" font-size="13" fill="currentColor">손실</text>
  <path d="M80,66 C140,150 220,180 330,200 C430,216 520,228 590,234" fill="none" stroke="var(--accent-color)" stroke-width="3"/>
  <path d="M80,64 C130,130 200,158 300,162 C400,162 500,140 590,112" fill="none" stroke="var(--lore-arcane)" stroke-width="3" stroke-dasharray="8 5"/>
  <line x1="300" y1="250" x2="300" y2="60" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 4"/>
  <text x="200" y="76" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">배우는 구간</text>
  <text x="430" y="76" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">외우는 구간</text>
  <text x="520" y="108" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">검증 손실</text>
  <text x="520" y="214" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">학습 손실</text>
  <text x="320" y="294" text-anchor="middle" font-size="12" fill="currentColor" opacity="0.8">개념 그림입니다. 측정한 곡선은 본문에 있습니다</text>
</svg>
<figcaption>학습 손실만 보면 끝까지 좋아지는 것처럼 보인다.</figcaption>
</figure>

[Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)의 7단계입니다. [6단계](/2026/12/29/mini-gpt-stage-6-training-and-generation.html)에서 학습 손실은 끝까지 내려갔습니다. 하지만 그것만으로는 모델이 글을 배웠는지, 학습 데이터를 외웠는지 알 수 없습니다. 이번에는 학습에 쓰지 않은 문서로 손실을 재서 둘을 구분합니다.

## 목표와 완료 기준

> **목표.** 학습에 쓰지 않은 검증 세트의 손실을 함께 보며, 모델이 언제부터 외우기 시작하는지(과적합)를 판단합니다.
>
> **완료 기준.** 두 손실 곡선이 함께 그려졌고, 과적합이 시작되는 지점과 이를 늦추거나 앞당긴 설정 변경을 최소 하나 확인했다.

**달성했습니다.** 기준 설정의 검증 손실은 3,750스텝에서 가장 낮았고 그 뒤로 올랐습니다. 드롭아웃 0.2와 작은 모델은 이 지점을 늦췄습니다. 학습 데이터를 25%로 줄이면 1,000스텝으로 앞당겨졌습니다.

```mermaid
flowchart TD
    D["문서 434편"] --> A["학습 문서 391편"]
    D --> B["검증 문서 43편"]
    A --> T["가중치 갱신"]
    A --> L1["학습 손실<br/>고정한 창 1,145개"]
    B --> L2["검증 손실<br/>모든 창 1,145개"]
    T --> E["250스텝마다<br/>두 손실 측정"]
    L1 --> E
    L2 --> E
    E --> M{"검증 손실이<br/>지금까지 가장 낮은가?"}
    M -->|"예"| S["best.pt에 저장"]
    M -->|"아니요"| N["저장하지 않고 계속"]
```

## 만든 것

### 문서 단위로 나눈 두 데이터

나누는 일은 [4단계](/2026/12/29/mini-gpt-stage-4-tokenizer.html)에서 끝냈습니다. 한 문서를 중간에서 자르지 않고, 문서 전체를 학습이나 검증 한쪽에만 넣었습니다. 양쪽에 같은 줄이 있으면 검증에서 뺐습니다. BPE 병합 규칙도 학습 문서에서만 배웠습니다. 이 과정이 허술하면 검증 손실이 실제보다 낮게 나옵니다.

같은 사람이 쓴 같은 위키의 글이라는 점은 남습니다. 이 검증 손실은 "이 위키의 새 글"에 대한 점수입니다. 다른 곳의 한국어 글에 대한 점수가 아닙니다.

### 두 손실을 같은 방법으로 재기

```python
def fixed_windows(tokens: Tensor, context: int, count: int | None = None) -> Tensor:
    """Non-overlapping windows. With `count`, that many windows spread evenly over the tokens."""
    windows = tokens[: (len(tokens) - 1) // context * context + 1].unfold(0, context + 1, context)
    return windows if count is None else windows[torch.linspace(0, len(windows) - 1, count).long()]
```

```python
def mean_loss(model: MiniGpt, windows: Tensor, batch: int = 64) -> float:
    training = model.training
    model.eval()
    total = sum(model.loss(w[:, :-1], w[:, 1:]).item() * len(w) for w in windows.split(batch))
    model.train(training)
    return total / len(windows)
```

검증은 창 1,145개에서 다음 토큰을 128개씩, 총 146,560개 예측합니다. 첫 토큰은 문맥으로만 쓰고, 128개를 채우지 못하는 끝부분의 타깃 108개는 재지 않습니다. 기준 학습 세트도 불완전한 끝부분의 타깃 41개를 뺀 뒤, 완전한 창에서 검증과 같은 수를 골고루 골라 고정합니다. `model.eval()`로 드롭아웃을 끄고 양쪽을 같은 조건에서 잽니다. 매번 다른 배치를 쓰는 훈련 손실로는 이 비교를 할 수 없습니다.

### 한 번에 하나만 바꾸는 실험

| 설정 | 바꾼 것 | 그대로 둔 것 |
| --- | --- | --- |
| 기준 | 없음. 4층 192차원, 드롭아웃 0, 학습 데이터 전부 | |
| 드롭아웃 0.2 | 학습할 때 값의 20%를 무작위로 0으로 만듦 | 모델, 데이터, 학습률, 9,000스텝, 시드 |
| 학습 데이터 25% | 섞은 문서의 학습 토큰 스트림 앞 25% 사용 | 모델, 학습률, 9,000스텝, 시드, 검증 세트 |
| 작은 모델 | 2층 128차원, 파라미터 937,472개 | 데이터, 학습률, 9,000스텝, 시드 |

### 실행 방법

```bash
cd orc-mini-gpt/py
uv run python -m minigpt.train dropout --steps 9000 --dropout 0.2 --output stage7/dropout.json
uv run python -m minigpt.train quarter --steps 9000 --data-share 0.25 --output stage7/quarter.json
uv run python -m minigpt.train small --steps 9000 --layers 2 --width 128 --output stage7/small.json
uv run python -m minigpt.stage7
```

## 측정 결과

측정 조건은 6단계와 같습니다. Apple M2 Max(32GB)의 CPU, 8스레드, 배치 32, 9,000스텝이고, 설정마다 시드 1로 한 번씩만 돌렸습니다. 원본은 [`results/stage6/main.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage6/main.json)과 [`results/stage7`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage7) 폴더에 있습니다.

### 기준 설정의 두 곡선

<figure class="post-figure">
<svg role="img" aria-label="학습 손실은 2.66까지 계속 내려가고, 검증 손실은 3,750스텝에서 4.39로 가장 낮은 뒤 4.65가 된다." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>기준 설정의 학습 손실과 검증 손실</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">기준 설정의 학습 손실과 검증 손실</text>
  <line x1="58" y1="242.3" x2="622" y2="242.3" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="246.3" font-size="13" fill="currentColor" text-anchor="end">4</text>
  <line x1="58" y1="166.3" x2="622" y2="166.3" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="170.3" font-size="13" fill="currentColor" text-anchor="end">6</text>
  <line x1="58" y1="90.3" x2="622" y2="90.3" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="94.3" font-size="13" fill="currentColor" text-anchor="end">8</text>
  <text x="58.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">0</text>
  <text x="183.3" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">2,000</text>
  <text x="308.7" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">4,000</text>
  <text x="434.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">6,000</text>
  <text x="559.3" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">8,000</text>
  <line x1="58" y1="306" x2="622" y2="306" stroke="currentColor" stroke-width="1.5"/>
  <text x="340.0" y="350.0" font-size="13" fill="currentColor" text-anchor="middle">스텝</text>
  <text x="8.0" y="54.0" font-size="13" fill="currentColor" >손실</text>
  <line x1="148.0" y1="40" x2="174.0" y2="40" stroke="var(--accent-color)" stroke-width="2.2"/>
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >학습</text>
  <polyline points="58.0,77.0 73.7,179.2 89.3,204.0 105.0,215.4 120.7,223.2 136.3,229.5 152.0,234.6 167.7,238.8 183.3,242.6 199.0,246.6 214.7,249.9 230.3,252.2 246.0,255.1 261.7,258.0 277.3,260.6 293.0,262.5 308.7,264.8 324.3,267.0 340.0,268.9 355.7,270.9 371.3,273.0 387.0,274.9 402.7,276.6 418.3,278.5 434.0,280.2 449.7,282.0 465.3,283.5 481.0,284.7 496.7,286.3 512.3,287.5 528.0,288.4 543.7,289.7 559.3,290.4 575.0,291.3 590.7,292.0 606.3,292.5 622.0,293.0" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <line x1="385.0" y1="40" x2="411.0" y2="40" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4"/>
  <text x="417.0" y="44.0" font-size="13" fill="currentColor" >검증</text>
  <polyline points="58.0,77.0 73.7,178.1 89.3,200.0 105.0,209.2 120.7,214.8 136.3,218.1 152.0,221.0 167.7,222.9 183.3,224.3 199.0,225.5 214.7,226.3 230.3,226.7 246.0,227.3 261.7,227.0 277.3,227.1 293.0,227.3 308.7,227.0 324.3,226.8 340.0,226.3 355.7,225.8 371.3,225.1 387.0,225.0 402.7,224.3 418.3,224.1 434.0,223.5 449.7,222.8 465.3,222.2 481.0,221.9 496.7,221.4 512.3,220.9 528.0,220.5 543.7,219.8 559.3,219.2 575.0,218.9 590.7,218.3 606.3,218.0 622.0,217.5" fill="none" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4" stroke-linejoin="round"/>
  <line x1="293.0" y1="64" x2="293.0" y2="306" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 3" opacity="0.6"/>
  <text x="299.0" y="78.0" font-size="13" fill="currentColor" text-anchor="start">검증 최저 4.394 (스텝 3,750)</text>
</svg>
<figcaption>기준 설정. 두 손실이 처음에는 함께 내려가다가 갈라진다.</figcaption>
</figure>

| 스텝 | 학습 손실 | 검증 손실 | 차이 |
| --- | --- | --- | --- |
| 0 | 8.350 | 8.348 | -0.002 |
| 1,000 | 4.502 | 4.723 | 0.221 |
| 2,000 | 3.992 | 4.473 | 0.481 |
| 3,000 | 3.663 | 4.395 | 0.732 |
| 3,750 | 3.469 | 4.394 | 0.926 |
| 4,000 | 3.406 | 4.403 | 0.997 |
| 5,000 | 3.192 | 4.452 | 1.259 |
| 6,000 | 3.003 | 4.493 | 1.491 |
| 7,000 | 2.841 | 4.550 | 1.709 |
| 8,000 | 2.734 | 4.606 | 1.873 |
| 9,000 | 2.664 | 4.651 | 1.987 |

두 가지 지점을 구분해서 봤습니다.

- **벌어지기 시작한 지점**: 250스텝에서는 차이가 0.03이고 1,000스텝에서는 0.22입니다. 이때는 검증 손실도 빠르게 내려갑니다. 외우기만 하는 상태가 아닙니다.
- **과적합이 시작된 지점**: 검증 손실은 3,750스텝에서 4.394로 가장 낮습니다. 그 뒤로는 학습 손실만 내려가고 검증 손실은 오릅니다. 9,000스텝에서는 4.651입니다.

최저점 근처는 평평합니다. 3,000스텝에서 4,000스텝까지 검증 손실이 모두 4.394에서 4.403 사이입니다. 그래서 "정확히 3,750스텝"이 아니라 "3,000~4,000스텝 무렵"이라고 읽어야 합니다. 이때까지 모델은 학습 데이터를 9~12번 읽었습니다.

### 설정을 바꾸면

| 설정 | 파라미터 | 최저 검증 손실 | 그 스텝 | 마지막 학습 손실 | 마지막 검증 손실 | 마지막 차이 |
| --- | --- | --- | --- | --- | --- | --- |
| 기준 | 2,590,848 | 4.394 | 3,750 | 2.664 | 4.651 | 1.987 |
| 드롭아웃 0.2 | 2,590,848 | 4.227 | 9,000 | 3.633 | 4.227 | 0.594 |
| 학습 데이터 25% | 2,590,848 | 5.103 | 1,000 | 0.233 | 9.714 | 9.480 |
| 작은 모델 | 937,472 | 4.370 | 8,750 | 3.574 | 4.371 | 0.797 |

<figure class="post-figure">
<svg role="img" aria-label="기준은 3,750스텝에서 4.39로 가장 낮다, 드롭아웃 0.2은 9,000스텝에서 4.23로 가장 낮다, 작은 모델은 8,750스텝에서 4.37로 가장 낮다." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>설정별 검증 손실 (500스텝부터)</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">설정별 검증 손실 (500스텝부터)</text>
  <line x1="58" y1="288.5" x2="622" y2="288.5" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="292.5" font-size="13" fill="currentColor" text-anchor="end">4.25</text>
  <line x1="58" y1="239.0" x2="622" y2="239.0" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="243.0" font-size="13" fill="currentColor" text-anchor="end">4.5</text>
  <line x1="58" y1="189.5" x2="622" y2="189.5" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="193.5" font-size="13" fill="currentColor" text-anchor="end">4.75</text>
  <line x1="58" y1="139.9" x2="622" y2="139.9" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="143.9" font-size="13" fill="currentColor" text-anchor="end">5</text>
  <line x1="58" y1="90.4" x2="622" y2="90.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="94.4" font-size="13" fill="currentColor" text-anchor="end">5.25</text>
  <text x="157.5" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">2,000</text>
  <text x="290.2" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">4,000</text>
  <text x="422.9" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">6,000</text>
  <text x="555.6" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">8,000</text>
  <line x1="58" y1="306" x2="622" y2="306" stroke="currentColor" stroke-width="1.5"/>
  <text x="340.0" y="350.0" font-size="13" fill="currentColor" text-anchor="middle">스텝</text>
  <text x="8.0" y="54.0" font-size="13" fill="currentColor" >손실</text>
  <line x1="148.0" y1="40" x2="174.0" y2="40" stroke="var(--accent-color)" stroke-width="2.2"/>
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >기준</text>
  <polyline points="58.0,117.8 74.6,165.5 91.2,194.9 107.8,212.3 124.4,227.3 140.9,237.2 157.5,244.2 174.1,250.8 190.7,254.8 207.3,256.6 223.9,259.7 240.5,258.5 257.1,259.2 273.6,259.9 290.2,258.2 306.8,257.2 323.4,254.6 340.0,252.2 356.6,248.5 373.2,248.0 389.8,244.1 406.4,243.5 422.9,240.3 439.5,236.3 456.1,233.6 472.7,232.1 489.3,229.1 505.9,226.9 522.5,224.7 539.1,221.1 555.6,217.9 572.2,216.0 588.8,212.9 605.4,211.7 622.0,209.1" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <line x1="306.0" y1="40" x2="332.0" y2="40" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4"/>
  <text x="338.0" y="44.0" font-size="13" fill="currentColor" >드롭아웃 0.2</text>
  <polyline points="58.0,77.0 74.6,128.7 91.2,159.5 107.8,177.1 124.4,191.8 140.9,204.3 157.5,212.5 174.1,221.6 190.7,226.1 207.3,232.2 223.9,240.3 240.5,242.7 257.1,248.0 273.6,252.6 290.2,255.7 306.8,258.9 323.4,262.5 340.0,264.8 356.6,267.5 373.2,271.2 389.8,273.3 406.4,276.1 422.9,278.3 439.5,279.7 456.1,282.4 472.7,284.1 489.3,286.2 505.9,287.4 522.5,288.8 539.1,289.7 555.6,290.3 572.2,291.3 588.8,291.6 605.4,292.5 622.0,293.0" fill="none" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4" stroke-linejoin="round"/>
  <line x1="464.0" y1="40" x2="490.0" y2="40" stroke="var(--orc-green)" stroke-width="2.2" stroke-dasharray="2 4"/>
  <text x="496.0" y="44.0" font-size="13" fill="currentColor" >작은 모델</text>
  <polyline points="58.0,79.9 74.6,134.5 91.2,162.6 107.8,181.4 124.4,196.6 140.9,207.2 157.5,214.7 174.1,223.8 190.7,225.8 207.3,231.7 223.9,236.3 240.5,237.6 257.1,242.5 273.6,243.7 290.2,246.7 306.8,247.8 323.4,249.7 340.0,252.0 356.6,252.4 373.2,254.5 389.8,255.3 406.4,257.3 422.9,258.3 439.5,258.3 456.1,260.0 472.7,261.6 489.3,261.9 505.9,263.1 522.5,264.3 539.1,263.9 555.6,264.1 572.2,264.6 588.8,264.5 605.4,264.7 622.0,264.6" fill="none" stroke="var(--orc-green)" stroke-width="2.2" stroke-dasharray="2 4" stroke-linejoin="round"/>
</svg>
<figcaption>검증 손실 비교. 낮을수록 처음 보는 글을 잘 예측한다. 25% 설정은 값이 너무 커서 따로 그렸다.</figcaption>
</figure>

<figure class="post-figure">
<svg role="img" aria-label="검증 손실은 1,000스텝에서 5.10로 가장 낮고 9.71까지 오른다. 학습 손실은 0.23까지 내려간다." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>학습 데이터 25%의 학습 손실과 검증 손실</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">학습 데이터 25%의 학습 손실과 검증 손실</text>
  <line x1="58" y1="298.4" x2="622" y2="298.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="302.4" font-size="13" fill="currentColor" text-anchor="end">0</text>
  <line x1="58" y1="241.4" x2="622" y2="241.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="245.4" font-size="13" fill="currentColor" text-anchor="end">2.5</text>
  <line x1="58" y1="184.4" x2="622" y2="184.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="188.4" font-size="13" fill="currentColor" text-anchor="end">5</text>
  <line x1="58" y1="127.4" x2="622" y2="127.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="131.4" font-size="13" fill="currentColor" text-anchor="end">7.5</text>
  <line x1="58" y1="70.4" x2="622" y2="70.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="74.4" font-size="13" fill="currentColor" text-anchor="end">10</text>
  <text x="58.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">0</text>
  <text x="183.3" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">2,000</text>
  <text x="308.7" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">4,000</text>
  <text x="434.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">6,000</text>
  <text x="559.3" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">8,000</text>
  <line x1="58" y1="306" x2="622" y2="306" stroke="currentColor" stroke-width="1.5"/>
  <text x="340.0" y="350.0" font-size="13" fill="currentColor" text-anchor="middle">스텝</text>
  <text x="8.0" y="54.0" font-size="13" fill="currentColor" >손실</text>
  <line x1="148.0" y1="40" x2="174.0" y2="40" stroke="var(--accent-color)" stroke-width="2.2"/>
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >학습</text>
  <polyline points="58.0,108.1 73.7,174.1 89.3,191.9 105.0,202.1 120.7,211.6 136.3,220.6 152.0,229.3 167.7,238.7 183.3,246.6 199.0,254.8 214.7,261.1 230.3,266.3 246.0,271.2 261.7,274.5 277.3,277.7 293.0,280.2 308.7,282.5 324.3,284.0 340.0,285.5 355.7,286.5 371.3,287.3 387.0,288.2 402.7,289.2 418.3,289.7 434.0,290.2 449.7,290.7 465.3,291.1 481.0,291.5 496.7,291.8 512.3,292.0 528.0,292.2 543.7,292.5 559.3,292.6 575.0,292.8 590.7,292.9 606.3,292.9 622.0,293.0" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <line x1="385.0" y1="40" x2="411.0" y2="40" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4"/>
  <text x="417.0" y="44.0" font-size="13" fill="currentColor" >검증</text>
  <polyline points="58.0,108.1 73.7,168.6 89.3,179.0 105.0,181.7 120.7,182.0 136.3,179.6 152.0,175.6 167.7,169.5 183.3,162.4 199.0,155.0 214.7,147.6 230.3,140.8 246.0,133.1 261.7,126.5 277.3,120.6 293.0,114.4 308.7,109.0 324.3,104.6 340.0,100.2 355.7,96.7 371.3,93.5 387.0,90.3 402.7,88.0 418.3,85.8 434.0,84.4 449.7,82.6 465.3,81.6 481.0,80.2 496.7,80.0 512.3,78.8 528.0,78.2 543.7,78.0 559.3,77.8 575.0,77.8 590.7,77.1 606.3,77.0 622.0,77.0" fill="none" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4" stroke-linejoin="round"/>
  <line x1="120.7" y1="64" x2="120.7" y2="306" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 3" opacity="0.6"/>
  <text x="126.7" y="78.0" font-size="13" fill="currentColor" text-anchor="start">검증 최저 5.103 (스텝 1,000)</text>
</svg>
<figcaption>학습 토큰 앞 25%를 쓴 설정. 학습 손실도 그 범위 안에서 쟀다.</figcaption>
</figure>

- **드롭아웃 0.2는 마지막 평가에서 검증 손실이 가장 낮았습니다.** 9,000스텝의 4.227은 네 설정 중 가장 낮은 값입니다. 이 실행에서는 과적합이 시작된 스텝을 관측하지 못했습니다. 4,000스텝까지는 기준 설정의 검증 손실이 더 낮았습니다.
- **작은 모델도 과적합을 늦췄습니다.** 파라미터가 기준의 36%인데 최저 검증 손실은 4.370으로 기준의 4.394보다 조금 낮습니다. 7,500스텝부터는 거의 평평합니다. 0.024 차이는 시드 하나로 확정할 수 없습니다.
- **데이터를 줄이면 과적합이 앞당겨졌습니다.** 1,000스텝에서 최저점을 찍고 9.714까지 올랐습니다. 4,096개 토큰을 똑같은 확률로 찍어도 손실은 8.318입니다. 이 모델은 새 글에 대해 찍는 것보다 못합니다. 틀린 답을 확신하기 때문입니다. 학습 손실은 0.233으로 네 설정 중 가장 좋습니다.

25% 설정이 가장 분명한 교훈을 줍니다. 학습 손실로만 골랐다면 가장 나쁜 모델을 골랐을 것입니다.

문서 순서는 4단계에서 섞었습니다. 25% 설정은 학습 토큰의 앞 336,202개입니다. 끝 토큰까지 포함한 문서 99편과 다음 문서의 앞 3,516토큰이 들어갑니다. 문서 수를 25%로 줄인 실험은 아닙니다.

### 최저점과 마지막의 생성 샘플

검증 손실이 가장 낮은 체크포인트와 마지막 체크포인트로 같은 프롬프트, 같은 시드, temperature 0.8로 글을 만들었습니다. 170자에서 잘랐습니다.

| 체크포인트 | 스텝 | 프롬프트 | 이어 쓴 글 (시드 1) |
| --- | --- | --- | --- |
| 검증 손실 최저 | 3,750 | 이 글에서는 | Mike MetricFlow를 지어 "그건 오락 후에도 책임자"라고 말한, Mike Keyland가 "좋은 오픈소스"로 시작한다. Languuage — Corp의 SwaaS를 통한 워크플로, Teziero-Flaaschronous.Wait(무장문)은 세 기업에 집중시켜, 독자들은 기업을 "이미 AI-실패… |
| 마지막 | 9,000 | 이 글에서는 | Linux 커널을 처음부터 관리하고, 확장 빌드로 코드를 쓰기와 함께 관리하라는 부담이 함께 넘어가는 장비 논쟁이기도 했습니다.&lt;\|end\|&gt;앞 편들에서, 갈라실리엘의 부하 왕국이 무너졌을 때, 자만을 걸어 가던 바닥에서, 등불이 뛰어난 지금 소프트웨어를 해난 그림이 된다고 외우지는 말했습니다. 이제 이번… |
| 검증 손실 최저 | 3,750 | 파이썬의 GIL은 | Multiprocessing보다 깊은 문제를 풀게 보여줍니다. 아키텍처를 분할 리스트, 트라이얼, prin.poke() 같은 트랜스포메이션. Linux\: .au.wy(), ser.scom/, selemembuish/d/boring/frs//, simitTX — s\: 대기 종료\: db/max-pote. 블… |
| 마지막 | 9,000 | 파이썬의 GIL은 | BPC에 실제 GIL을 놓입니다. Go의 GIL의 차이도 분명히 기대\\sigor multiproje를 씁니다. 게다가 C 레벨에서 하나로 풀어둔컬 스케일을 직접 전송합니다 — VPS(VS, DNS 분류기, SMSN, URL)를 직접 구현한다는 점입니다. 다만도 상당 부분은 다릅니다. "구글에서는 쓰레기 … |
| 검증 손실 최저 | 3,750 | 데이터 파이프라인 | 계층을 탐색·리더로 펼쳐 짭니다. 추전부터 GraphRAG로 분할을, 노드·엣지·엣지·속성 그래프로 표현합니다. 하나로 질문에 조건과 그래프 탐색을 질의하면, 그래프 병렬의 속성 그래프 질의는 그대로 적용됩니다. 그래프를, GraphRAG/Word-gh-hoop-graph, terrained, 질의어 그… |
| 마지막 | 9,000 | 데이터 파이프라인 | 이 여러 가지 형태로 나뉩니다. 신중화(Cost-Server) 분할은 "대화 가능성(KIP)"이 아니라 데이터 천장입니다. 핵심은 단순합니다. 소프트웨어의 위치가 곧 제품의 핵심입니다. DNSNS → VH, TLS, HTTP 인증서비스가 전이 모두를 자라나보당을 피하고, 위에는 CTP가 다중 홉을 넘을 … |

검증 손실이 더 낮은 쪽의 글이 더 좋아 보이지는 않습니다. 오히려 마지막 체크포인트의 첫 문장이 더 매끄럽게 읽힙니다. 외운 표현이 많아지면 문장은 그럴듯해질 수 있습니다. 샘플 몇 개를 눈으로 보는 것은 검증 손실을 대신하지 못합니다. 반대로 검증 손실이 낮다고 읽기 좋은 글이 나온다고 말할 수도 없습니다.

| 체크포인트 | 스텝 | 학습 토큰 스트림과 같은 10토큰 (기존 집계) |
| --- | --- | --- |
| 검증 손실 최저 | 3,750 | 0.24% |
| 마지막 | 9,000 | 0.42% |

저장된 집계는 학습 토큰 스트림과 정확히 같은 10개 ID를 셌습니다. 문서 끝 토큰을 포함한 조합도 셀 수 있고, 같은 문자열이 다른 토큰 조합으로 나오면 놓칩니다. 따라서 이 수치의 차이로 원문 복제가 늘었다고 판단할 수 없습니다. 지금 코드는 문서 경계를 넘지 않는 10토큰 일치를 별도 지표로 기록합니다. 위 표는 새 지표로 다시 잰 값이 아닙니다.

## 실패와 막힌 곳

**드롭아웃을 켜자 학습이 시간 한도를 넘었습니다.** 기준 설정은 21분에 끝났는데 드롭아웃 설정은 6,000스텝에서 멈췄습니다. 6단계에서 만든 이어 하기로 두 번 더 돌려 끝냈습니다. 두 모델을 번갈아 40스텝씩 재 보니 스텝당 중앙값이 132ms와 192ms였습니다. 드롭아웃이 스텝을 약 45% 느리게 합니다. 무작위로 끌 자리를 매번 뽑는 비용으로 보이지만 프로파일러로 확인하지는 않았습니다.

**설정별 학습 시간은 비교하지 않습니다.** 드롭아웃 설정의 뒷부분 3,000스텝을 돌릴 때 이 학습과 관계없는 프로그램이 CPU를 많이 썼습니다. 1분 평균 부하가 35에서 53이었고 스텝 시간이 두 배 넘게 늘었습니다. 손실에는 영향이 없지만 시간은 믿을 수 없어 표에서 뺐습니다. 구간별 시간과 부하는 결과 파일에 그대로 있습니다.

**네 설정을 한 그래프에 그리니 비교가 안 됐습니다.** 25% 설정의 손실이 9.7까지 올라 나머지 세 곡선이 바닥에 눌려 겹쳤습니다. 그래프를 둘로 나눴습니다.

## 결정과 근거

| 결정 | 근거 | 버린 대안 |
| --- | --- | --- |
| 8단계에는 드롭아웃 모델의 최저점 사용 | 네 설정 중 검증 손실이 가장 낮음 | 기준 모델의 3,750스텝 |
| 검증의 완전한 창을 모두 사용 | 1,145개 창을 고정하면 평가할 때마다 표본이 바뀌지 않음 | 매번 일부만 뽑기 |
| 학습 손실도 고정한 창에서 측정 | 드롭아웃을 끈 같은 조건이라 검증 손실과 비교할 수 있음 | 배치 손실 그대로 쓰기 |
| 스텝 수를 똑같이 고정 | 한 번에 하나만 바꿈 | 데이터를 읽은 횟수를 똑같이 맞추기 |

마지막 결정에는 대가가 있습니다. 같은 9,000스텝이라도 25% 설정은 데이터를 약 110번 읽고, 기준 설정은 약 27번 읽습니다. 데이터가 적어서 빨리 외운 것과 여러 번 읽어서 외운 것은 이 실험으로 나눌 수 없습니다. 실제로 데이터가 적을 때는 두 일이 함께 일어납니다.

## 내 코드로 설명하기

**손실이 내려가면 모델이 언어를 배운 것인가요?** 학습 손실만으로는 알 수 없습니다. `mean_loss`에 학습 창을 넣으면 본 문제의 점수가 나오고, 검증 창을 넣으면 못 본 문제의 점수가 나옵니다. 기준 설정에서 3,750스텝부터 9,000스텝까지 학습 손실은 3.469에서 2.664로 좋아졌습니다. 검증 손실은 4.394에서 4.651로 나빠졌습니다. 이 구간에서 배운 것은 새 글에 도움이 되지 않았습니다.

**검증 손실로 체크포인트를 골라도 되나요?** 됩니다. 다만 골랐으므로 그 값은 조금 낙관적입니다. 실력을 엄밀하게 보고하려면 고르는 데 쓰지 않은 세 번째 데이터가 필요합니다. 이 프로젝트에서는 만들지 않았습니다.

### 다음 학습 (Next Learning)

- [8단계: 생성 설정에 따른 출력 비교](/2026/12/29/mini-gpt-stage-8-sampling.html)
- [6단계: CPU 학습, 저장, 생성](/2026/12/29/mini-gpt-stage-6-training-and-generation.html)
- [Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)
- [CS336 12강: 평가](/2026/06/26/cs336-lecture-12-evaluation.html)
- [CS336 9강: 스케일링 법칙 1](/2026/06/26/cs336-lecture-9-scaling-laws-1.html)
