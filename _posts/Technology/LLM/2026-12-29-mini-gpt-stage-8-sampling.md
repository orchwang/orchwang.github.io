---
layout: post
title: "Mini GPT 8단계: temperature, top-k, top-p로 생성 결과 비교하기"
date: 2026-12-29 00:08:00
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, gpt, sampling, temperature, inference, projects]
published: true
excerpt: "같은 모델에서 고르는 규칙만 바꿔 글 270편을 비교했습니다. greedy는 프롬프트 6개 중 3개에서 같은 말을 되풀이했고, temperature 1.5는 단어의 3분의 1이 학습 글에 없는 말이었습니다. 이 모델에는 temperature 0.7과 top-k 40을 골랐습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="같은 점수 다섯 개를 temperature 0.5, 1.0, 1.5로 바꾼 확률 막대. 낮으면 1등에 몰리고 높으면 고르게 퍼진다." viewBox="0 0 640 300" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>temperature가 확률 분포를 바꾸는 방식</title>
  <defs>
    <marker id="mg8-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="mg8-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
  </defs>
  <text x="320" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">같은 점수, 다른 temperature</text>
  <line x1="34" y1="236" x2="210" y2="236" stroke="currentColor" stroke-width="1.5"/>
  <text x="122" y="284" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">temperature 0.5</text>
  <rect x="40" y="95.1" width="28" height="140.9" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="54" y="89.1" text-anchor="middle" font-size="12" fill="currentColor">78%</text>
  <text x="54" y="254" text-anchor="middle" font-size="13" fill="currentColor">A</text>
  <rect x="74" y="207.6" width="28" height="28.4" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="88" y="201.6" text-anchor="middle" font-size="12" fill="currentColor">16%</text>
  <text x="88" y="254" text-anchor="middle" font-size="13" fill="currentColor">B</text>
  <rect x="108" y="227.4" width="28" height="8.6" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="122" y="221.4" text-anchor="middle" font-size="12" fill="currentColor">5%</text>
  <text x="122" y="254" text-anchor="middle" font-size="13" fill="currentColor">C</text>
  <rect x="142" y="234.3" width="28" height="1.7" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="156" y="228.3" text-anchor="middle" font-size="12" fill="currentColor">1%</text>
  <text x="156" y="254" text-anchor="middle" font-size="13" fill="currentColor">D</text>
  <rect x="176" y="235.7" width="28" height="0.3" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="190" y="229.7" text-anchor="middle" font-size="12" fill="currentColor">0%</text>
  <text x="190" y="254" text-anchor="middle" font-size="13" fill="currentColor">E</text>
  <line x1="238" y1="236" x2="414" y2="236" stroke="currentColor" stroke-width="1.5"/>
  <text x="326" y="284" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">temperature 1.0</text>
  <rect x="244" y="139.0" width="28" height="97.0" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="258" y="133.0" text-anchor="middle" font-size="12" fill="currentColor">54%</text>
  <text x="258" y="254" text-anchor="middle" font-size="13" fill="currentColor">A</text>
  <rect x="278" y="192.4" width="28" height="43.6" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="292" y="186.4" text-anchor="middle" font-size="12" fill="currentColor">24%</text>
  <text x="292" y="254" text-anchor="middle" font-size="13" fill="currentColor">B</text>
  <rect x="312" y="212.1" width="28" height="23.9" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="326" y="206.1" text-anchor="middle" font-size="12" fill="currentColor">13%</text>
  <text x="326" y="254" text-anchor="middle" font-size="13" fill="currentColor">C</text>
  <rect x="346" y="225.3" width="28" height="10.7" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="360" y="219.3" text-anchor="middle" font-size="12" fill="currentColor">6%</text>
  <text x="360" y="254" text-anchor="middle" font-size="13" fill="currentColor">D</text>
  <rect x="380" y="231.2" width="28" height="4.8" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="394" y="225.2" text-anchor="middle" font-size="12" fill="currentColor">3%</text>
  <text x="394" y="254" text-anchor="middle" font-size="13" fill="currentColor">E</text>
  <line x1="442" y1="236" x2="618" y2="236" stroke="currentColor" stroke-width="1.5"/>
  <text x="530" y="284" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">temperature 1.5</text>
  <rect x="448" y="159.3" width="28" height="76.7" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="462" y="153.3" text-anchor="middle" font-size="12" fill="currentColor">43%</text>
  <text x="462" y="254" text-anchor="middle" font-size="13" fill="currentColor">A</text>
  <rect x="482" y="191.0" width="28" height="45.0" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="496" y="185.0" text-anchor="middle" font-size="12" fill="currentColor">25%</text>
  <text x="496" y="254" text-anchor="middle" font-size="13" fill="currentColor">B</text>
  <rect x="516" y="205.8" width="28" height="30.2" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="530" y="199.8" text-anchor="middle" font-size="12" fill="currentColor">17%</text>
  <text x="530" y="254" text-anchor="middle" font-size="13" fill="currentColor">C</text>
  <rect x="550" y="218.3" width="28" height="17.7" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="564" y="212.3" text-anchor="middle" font-size="12" fill="currentColor">10%</text>
  <text x="564" y="254" text-anchor="middle" font-size="13" fill="currentColor">D</text>
  <rect x="584" y="225.6" width="28" height="10.4" rx="3" fill="var(--accent-color)" stroke="var(--accent-color)" stroke-width="1" fill-opacity="0.45"/>
  <text x="598" y="219.6" text-anchor="middle" font-size="12" fill="currentColor">6%</text>
  <text x="598" y="254" text-anchor="middle" font-size="13" fill="currentColor">E</text>
</svg>
<figcaption>점수 3.0, 2.2, 1.6, 0.8, 0.0을 확률로 바꾼 예시. temperature가 낮으면 1등에 몰린다.</figcaption>
</figure>

[Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)의 마지막 단계입니다. 모델은 글을 쓰지 않습니다. 다음 토큰의 확률을 낼 뿐입니다. 그 확률에서 하나를 고르는 규칙은 우리가 정합니다. 이번에는 [7단계](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html)에서 고른 모델을 그대로 두고, 고르는 규칙만 바꿔 봅니다.

## 목표와 완료 기준

> **목표.** 로짓을 확률로 바꾸고 다음 토큰을 고르는 설정(temperature, top-k, top-p)을 바꿔 가며, 반복·붕괴·무의미한 출력이 어디서 오는지 확인합니다.
>
> **완료 기준.** 설정별 출력 샘플을 한 표로 비교했고, 이 모델에 맞는 생성 설정을 근거와 함께 골랐다.

**달성했습니다.** 설정 9개로 글 270편을 만들어 표로 비교했고, temperature 0.7과 top-k 40을 골랐습니다. 다만 어떤 설정도 내용이 맞는 글을 만들지는 못했습니다.

```mermaid
flowchart LR
    L["로짓<br/>토큰 4,096개의 점수"] --> T["temperature로<br/>나누기"]
    T --> S["소프트맥스<br/>확률"]
    S --> C["top-k, top-p로<br/>아래쪽 자르기"]
    C --> R["합이 1이 되게<br/>다시 나누기"]
    R --> P["시드로<br/>하나 뽑기"]
    P -->|"뒤에 붙이고 반복"| L
```

## 만든 것

### 확률을 바꾸는 함수

```python
def probabilities(self, logits: Tensor) -> Tensor:
    if self.temperature == 0:
        return torch.zeros_like(logits).scatter_(-1, logits.argmax(-1, keepdim=True), 1.0)
    probabilities = (logits / self.temperature).softmax(-1)
    ordered, ids = probabilities.sort(descending=True)
    keep = torch.ones_like(ordered, dtype=torch.bool)
    if self.top_k is not None:
        keep[self.top_k :] = False
    if self.top_p is not None:
        keep &= ordered.cumsum(-1) - ordered < self.top_p
    kept = torch.zeros_like(probabilities).scatter_(-1, ids, ordered * keep)
    return kept / kept.sum()
```

- **greedy**: 확률이 가장 높은 토큰만 고릅니다. 시드가 달라도 결과가 같습니다.
- **temperature**: 로짓을 이 값으로 나눕니다. 1보다 작으면 1등에 더 몰리고, 크면 고르게 퍼집니다.
- **top-k**: 확률이 높은 k개만 남깁니다.
- **top-p**: 확률을 높은 순서로 더해 p에 닿을 때까지만 남깁니다. 모델이 확신하면 적게, 헷갈리면 많이 남습니다.

이 코드는 temperature를 먼저 적용하고 그다음 자릅니다. 순서를 바꾸면 top-p에서 남는 토큰이 달라집니다.

### 글을 숫자로 재기

글을 눈으로만 비교하면 마음에 드는 것을 고르게 됩니다. 그래서 네 가지를 셌습니다. 코드는 [`py/minigpt/text_metrics.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/minigpt/text_metrics.py)에 있습니다.

| 지표 | 뜻 | 무엇을 잡나 |
| --- | --- | --- |
| 반복된 4토큰 | 같은 글에서 이미 나온 토큰 4개 묶음의 비율 | 같은 말 되풀이 |
| 학습 글에 있는 어형 | 출력의 양 끝을 뺀 공백 단위 어형 중 학습 본문에 있는 비율 | 코퍼스에 기록된 어형과의 일치 |
| 학습 토큰 스트림과 같은 10토큰 (기존 집계) | 연속한 토큰 ID 10개가 학습 토큰 스트림에 있는 비율 | 정확한 토큰열의 일치 |
| 시드 사이 다양성 | 같은 프롬프트의 글 5개가 서로 다른 정도(0이면 모두 같음) | 늘 같은 글 |

비교 기준으로 검증 문서의 앞 120토큰도 같은 방법으로 쟀습니다. 지금 코드는 `withinDocumentTokenMatch10`으로 한 문서 안의 일치만 기록하고 문서 끝 토큰을 제외합니다. 아래 표는 저장된 기존 집계를 그대로 보여 줍니다. 두 지표 모두 문자열 복제율은 아닙니다.

### 실행 방법

```bash
cd orc-mini-gpt/py
uv run pytest
uv run python -m minigpt.stage8
cd ../ts
npm run report
```

## 측정 결과

모델은 검증 손실이 가장 낮았던 9,000스텝 체크포인트(검증 손실 4.227)입니다. 프롬프트 6개, 시드 1~5, 토큰 120개를 모든 설정에 똑같이 적용했습니다. 설정마다 글이 30편입니다. 원본은 [`results/stage8/results.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage8/results.json)이고 모든 글이 들어 있습니다.

### 설정별 지표

| 설정 | 반복된 4토큰 | 학습 글에 있는 어형 | 학습 토큰 스트림과 같은 10토큰 (기존 집계) | 시드 사이 다양성 | 반복 루프 |
| --- | --- | --- | --- | --- | --- |
| greedy | 48.9% | 96.4% | 2.1% | 0.000 | 15/30 |
| temperature 0.3 | 21.2% | 90.4% | 3.6% | 0.883 | 2/30 |
| temperature 0.7 | 0.8% | 79.9% | 0.3% | 0.974 | 0/30 |
| temperature 1.0 | 0.1% | 74.0% | 0.1% | 0.990 | 0/30 |
| temperature 1.5 | 0.0% | 66.1% | 0.0% | 0.998 | 0/30 |
| top-k 40 | 0.3% | 80.4% | 0.2% | 0.979 | 0/30 |
| top-p 0.9 | 0.1% | 73.2% | 0.2% | 0.989 | 0/30 |
| temperature 0.7 + top-k 40 | 1.8% | 86.9% | 0.5% | 0.950 | 0/30 |
| temperature 0.7 + top-p 0.9 | 2.5% | 83.6% | 1.0% | 0.963 | 0/30 |
| 검증 문서 (사람 글) | 0.3% | 85.4% | 4.3% | - | - |

<figure class="post-figure">
<svg role="img" aria-label="temperature가 0에서 1.5로 오르면 반복된 4토큰 비율은 48.9%에서 0.0%로, 학습 글에 있는 단어의 비율은 96.4%에서 66.1%로 바뀐다." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>temperature에 따른 반복과 단어 품질</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">temperature에 따른 반복과 단어 품질</text>
  <line x1="58" y1="306.0" x2="622" y2="306.0" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="310.0" font-size="13" fill="currentColor" text-anchor="end">0</text>
  <line x1="58" y1="248.4" x2="622" y2="248.4" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="252.4" font-size="13" fill="currentColor" text-anchor="end">25</text>
  <line x1="58" y1="190.8" x2="622" y2="190.8" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="194.8" font-size="13" fill="currentColor" text-anchor="end">50</text>
  <line x1="58" y1="133.1" x2="622" y2="133.1" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="137.1" font-size="13" fill="currentColor" text-anchor="end">75</text>
  <line x1="58" y1="75.5" x2="622" y2="75.5" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="79.5" font-size="13" fill="currentColor" text-anchor="end">100</text>
  <text x="58.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">0</text>
  <text x="170.8" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">0.3</text>
  <text x="321.2" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">0.7</text>
  <text x="434.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">1</text>
  <text x="622.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">1.5</text>
  <line x1="58" y1="306" x2="622" y2="306" stroke="currentColor" stroke-width="1.5"/>
  <text x="340.0" y="350.0" font-size="13" fill="currentColor" text-anchor="middle">temperature (0은 greedy)</text>
  <text x="8.0" y="54.0" font-size="13" fill="currentColor" >비율(%)</text>
  <line x1="148.0" y1="40" x2="174.0" y2="40" stroke="var(--accent-color)" stroke-width="2.2"/>
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >반복된 4토큰</text>
  <polyline points="58.0,193.4 170.8,257.2 321.2,304.2 434.0,305.7 622.0,306.0" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <circle cx="58.0" cy="193.4" r="4" fill="var(--accent-color)"/>
  <circle cx="170.8" cy="257.2" r="4" fill="var(--accent-color)"/>
  <circle cx="321.2" cy="304.2" r="4" fill="var(--accent-color)"/>
  <circle cx="434.0" cy="305.7" r="4" fill="var(--accent-color)"/>
  <circle cx="622.0" cy="306.0" r="4" fill="var(--accent-color)"/>
  <line x1="385.0" y1="40" x2="411.0" y2="40" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4"/>
  <text x="417.0" y="44.0" font-size="13" fill="currentColor" >학습 글에 있는 단어</text>
  <polyline points="58.0,83.8 170.8,97.7 321.2,121.8 434.0,135.5 622.0,153.7" fill="none" stroke="var(--lore-arcane)" stroke-width="2.2" stroke-dasharray="7 4" stroke-linejoin="round"/>
  <circle cx="58.0" cy="83.8" r="4" fill="var(--lore-arcane)"/>
  <circle cx="170.8" cy="97.7" r="4" fill="var(--lore-arcane)"/>
  <circle cx="321.2" cy="121.8" r="4" fill="var(--lore-arcane)"/>
  <circle cx="434.0" cy="135.5" r="4" fill="var(--lore-arcane)"/>
  <circle cx="622.0" cy="153.7" r="4" fill="var(--lore-arcane)"/>
</svg>
<figcaption>temperature를 올리면 반복이 줄고 없는 단어가 늘어난다.</figcaption>
</figure>

"반복 루프"는 4토큰 묶음의 절반 넘게가 이미 나온 것인 글의 수입니다.

- **greedy는 같은 말에 갇힙니다.** 30편 중 15편이 반복 루프입니다. greedy는 시드가 달라도 같은 글을 내므로 실제로는 프롬프트 6개 중 3개입니다. 확률이 가장 높은 토큰을 고르면 방금 쓴 표현이 다시 1등이 되기 쉽습니다. 한번 고리에 들어가면 빠져나올 무작위가 없습니다.
- **temperature를 올리면 반복과 학습 어형 일치가 함께 줄었습니다.** 0.3에서 21.2%이던 반복이 1.0에서 0.1%가 됐습니다. 어형 일치율은 90.4%에서 74.0%로 줄었습니다.
- **temperature 1.5에서는 깨진 글자 `�`도 나왔습니다.** 글자의 바이트 일부만 뽑힌 경우입니다. 학습 어형 일치율은 66.1%였습니다.
- **top-k 40을 더하면 학습 어형 일치율이 올랐습니다.** temperature가 0.7일 때 79.9%에서 86.9%로 올랐습니다. 반복은 0.8%에서 1.8%로 늘었습니다.
- **정확한 10토큰 일치는 모든 설정에서 3.6% 이하였습니다.** 검증 문서의 4.3%보다 낮았습니다. 이 지표는 같은 텍스트가 다른 토큰 조합으로 생성된 경우를 놓칩니다. 수치만으로 원문 복제가 드물다고 판단할 수 없습니다.

어형이 코퍼스에 없다고 틀린 말은 아닙니다. 검증 문서도 85.4%만 일치했습니다. 반대로 greedy는 96.4%가 일치했어도 같은 말을 되풀이했습니다.

### 같은 프롬프트, 같은 시드의 출력

프롬프트 "이 글에서는"에 시드 1로 이어 쓴 글입니다. 170자에서 잘랐습니다.

| 설정 | 이어 쓴 글 (시드 1) |
| --- | --- |
| greedy | "이미티브가 아니라, 그냥 그렇게 해야 할 수 있는"이라는 것이다. "The Untrainable is the on'trainable." "The Untrainable is the You You You You You You You You You You You You You You You You You Y… |
| temperature 0.3 | "무엇을 만들지"를 먼저 묻는다. "AI가 코드를 잘 짜는 것"이라는 전제가 곧, 그건 "AI가 코드를 잘 짜는 일"이 아니라 "AI가 코드를 잘 짜는 것"의 문제다. 이 글은 그 반대편에 있다. "AI를 대체하지 말고, 무엇을 만들지 말라"를 먼저 묻는다. "AI가 코드를 리뷰한다"는 건드리지 않는다.… |
| temperature 0.7 | "환각 면역을 돌릴 때, 어떤 모습에 걸쳐 보는가"를 먼저 적습니다. 이 글은 Middle-earth-Control Essential Curriculum의 1단계를 다룹니다. TDD의 5단계는 그 사고의 사고법을 정면으로 지키는 것입니다. 설치, CI, CI/OOSE는 "APII"에서 코드를 만드는 개발… |
| temperature 1.0 | "환각 면역을 돌릴 때, 추상화가 코드를 만드는 사고를 빠르게 만들기 때문입니다"라면,, 동시에는 게임 속에서도 실제 설계를 원한다고 게다가 자신이를 하나로 풀어내는 일입니다. 소프트웨어에 대한 그것은 그대로 자라 — "매놀 말", 수십 년 뒤, 무엇인가?"와 애매 시간 예산에서 개념의 하루의 말을 보여… |
| temperature 1.5 | Mixij 전용 콜백은 지름 손실 구층의 제공 변수 라벨과 정면으로 부트로 완전히 실험되어 manineal relation 정답 디코딩이 대체 없이 가져와 메모리를 새로 풀면서 정상 샘플소넠 병렬 벤치마크 메프트 자산 아래 층은 traux run 설치, 그룹 값이 \~12%종 슬라이스를 해 정렬하려 했다.… |
| top-k 40 | "무엇을 왜 그리더나"를 가로질 때 드러올수록 오히려 좋아진다. Depan(Skenchmarking) — 코딩이 여전히 가장 흔한 처방. 에이전트 오케스트레이션은 조직의 "에이전트에 이끌고 자산"이라는 진단의 핵심 아이디어와, LLM 판정기가 진짜 병목인지는 명확함이 아니다. 저자의 진짜 기여는 '무엇을… |
| top-p 0.9 | "환각 면역을 돌릴 때, 추상화가 코드를 만드는 사고를 빠르게 만들기 때문입니다"는 곧, 동시에는 게임 속의 기초입니다.&lt;\|end\|&gt;앞 편의 위 도장(The Scan)도라(오안전까지) 입니다. 세계에서 지도를 바닥으로, 벽혀 온 산쪽의 완벽한 해와, 자리가 무너진 시대의 마법으로 이어질 수 있는 도시 —… |
| temperature 0.7 + top-k 40 | "무엇을 만들지"는 질문보다 "무엇을 지는가"를 묻는다. "사람이 아니라 "무엇을, 무엇을 어떻게 바꾸는가"의 판단. 코드·무엇을 만들지 말하고, 어떤 질문에 답하는지, 어떤 의도를 어떻게 연결하고, 그리고 그 판단의 답이 아닌가? 이 글은 그 사이의 신뢰를 하나로, 언제, 무엇으로 남기는지가 답하는지를… |
| temperature 0.7 + top-p 0.9 | "환각 면역을 돌릴 때, 어떤 모습으로만 골라야 하는가"를 먼저 묻는 것입니다. 저자들은 하나의 원칙을 씁니다. 이 어휘를 따라가며, 그것을 미리 정하는 식으로 만들어라. 그래서 목적은 "이 층이 왜 어떤 순서로 말할 것인가"를, "우리는가"를 한 문장으로 요약합니다. 이 글은 정반대다. "내부가 무엇을… |

프롬프트 "파이썬의 GIL은"입니다.

| 설정 | 이어 쓴 글 (시드 1) |
| --- | --- |
| greedy | GIL을 어떻게 실행하는지, 그리고, GIL을 어떻게 실행하는지(Go)로 이해합니다. Python의 핵심은 Rust의 GIL을 이해하고, Python은 GIL을 어떻게 실행하는지 이해합니다. Python의 GIL은 Python GIL을 이해하기 위한 Python GIL을 이해하기 위한 Python GIL… |
| temperature 0.3 | "메모리가 어떻게 실행되는가"를 익힙니다. Python의 핵심은 GIL을 어떻게 실행하는지, GIL을 어떻게 실행하는지, 그리고 어떻게 실행할 수 있는지를 다룹니다. Python은 Python 3.14의 핵심\: Python 3.14.14.14 Free-threaded Python GIL을 GIL을 GIL… |
| temperature 0.7 | Map에서 메모리를 더 빨리 돌릴 수 있습니다. 그러는 Python 3.14의 json을, Python multiprocessing.path-threaded 빌드는 Python 3.1개 이상의 4개 병렬성 (2.14+)\: ��\: 바이트코드 실행, GIL을 활용해 최적화 코드 실행 연산자\: Python 3… |
| temperature 1.0 | Map 크면 DRO의 처리량을 동시에 적용합니다. GIL은 I/O-bound cProcessing processing의 GIL을 씁니다. CPUMuthreadPoolExecutor는 GIL을 직접 만들어주며 메모리를 훨씬 어렵거나(worker traiting), 채널 작업 채널에서 메모리 압박을 이론적박… |
| temperature 1.5 | Mix 가지지만 실제 GIL 자체를 노��니다. 비렬층의 처리량 변수는 암호하지만 분할을, 동시에 manine으로 머신러를 씁니다. 게다가 XCom의 하나로 풀 조건과AM 조상 샘플소 전송에 병렬화를 메우는 가장 흔한 방식이지만 복잡한 제약 지연적으로 설치, Tlot 파일이 진짜 병목입니다. 완hread… |
| top-k 40 | Map에서 메모리를 더 빨리 돌릴 때, 동시에 CPU는 프로세스의 처리량을 향해 자원 처리해 보여줍니다. 메모리 압박\: Tute-free의 핵심 메커니즘은 메모리를 위한 스레드, 동시성, 스레드, Connection Task(I/O/O)을 줄이는, Task/OMemory-bound/bound 작업에서 다… |
| top-p 0.9 | Map 크면 DRO의 처리량을 동시에 적용합니다. GIL은 I/O-bound cProcessing, KeyTaskFunctionCompos를 하나로 묶습니다. Strategy\: Before (Dyle Recode traiting Processoring, Logbatching intoby, Stage) 로… |
| temperature 0.7 + top-k 40 | Map에서 메모리를 더 빨리 돌릴 수 있습니다. Go의 채널은 GIL을 정확히 처리합니다\: 대부분의 고루틴은 TO-bound 작업입니다. Python의 GIL은 GIL을 위한 스레드만은 Python의 GIL을 원하는 방식입니다. Python 바이트코드 실행, GIL은 GIL을 Python GIL을 이해해… |
| temperature 0.7 + top-p 0.9 | Map에서 메모리를 더 빨리 돌릴 수 있습니다. Go의 채널은 GIL을 부르는 방법을, 동시에 multiprocessing.gram\_sys.generator\_groupBy, memory() — 스레드 간 통신 메모리 사용량은 opcodecall-bound 작업을 공유하는 수 있습니다\: 메모리 저장과 Go… |

같은 시드의 글은 앞부분이 비슷합니다. "이 글에서는"의 temperature 1.0과 top-p 0.9는 "환각 면역을 돌릴 때, 추상화가"까지 같습니다. 같은 난수를 쓰면 확률이 조금 달라도 같은 토큰이 뽑히는 일이 많기 때문입니다. 갈라진 뒤로는 완전히 다른 글이 됩니다.

나머지 네 프롬프트의 표는 [`results/stage8`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage8) 폴더에 있습니다.

### 첫 토큰의 후보 수

프롬프트 바로 다음 자리에서 뽑힐 수 있는 토큰의 수입니다.

| 설정 | 이 글에서는 | 파이썬의 GIL은 | 데이터 파이프라인 | 에이전트가 | 간달프는 | The model |
| --- | --- | --- | --- | --- | --- | --- |
| greedy | 1 | 1 | 1 | 1 | 1 | 1 |
| temperature 1.0 | 4,096 | 4,096 | 4,096 | 4,096 | 4,096 | 4,096 |
| top-k 40 | 40 | 40 | 40 | 40 | 40 | 40 |
| top-p 0.9 | 633 | 532 | 75 | 804 | 909 | 115 |
| temperature 0.7 + top-k 40 | 40 | 40 | 40 | 40 | 40 | 40 |
| temperature 0.7 + top-p 0.9 | 74 | 151 | 11 | 350 | 485 | 22 |

top-k는 언제나 40개입니다. top-p는 자리마다 다릅니다. top-p 0.9는 "데이터 파이프라인" 뒤에서 75개를, "간달프는" 뒤에서 909개를 남깁니다. "데이터 파이프라인" 뒤에는 조사가 올 가능성이 높아 모델이 더 확신합니다. 이 모델은 대체로 확신이 적어서 top-p 0.9가 수백 개를 남깁니다. 그래서 top-p 0.9의 지표는 아무것도 자르지 않은 temperature 1.0과 비슷합니다.

## 실패와 막힌 곳

**처음에는 다른 모델로 실험했습니다.** 7단계 실험이 끝나기 전에 기준 모델의 3,750스텝 체크포인트로 전체 비교를 한 번 돌렸습니다. 그 뒤 드롭아웃 모델의 검증 손실이 더 낮게 나와(4.394 대 4.227) 다시 돌렸습니다. 두 결과를 비교하면 다음과 같습니다.

| 모델 | 검증 손실 | 학습 글에 있는 단어 (temperature 0.7 + top-k 40) | greedy가 반복 루프에 빠진 프롬프트 |
| --- | --- | --- | --- |
| 기준, 3,750스텝 | 4.394 | 77.2% | 1/6 |
| 드롭아웃 0.2, 9,000스텝 | 4.227 | 86.9% | 3/6 |

검증 손실이 낮았던 드롭아웃 모델은 해당 설정에서 학습 어형 일치율이 더 높았습니다. 그런데 greedy에서는 오히려 더 자주 반복에 갇혔습니다. 프롬프트가 6개뿐이라 이 차이를 일반화할 수는 없습니다. 기준 모델의 결과는 [`results/stage8/main-model.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage8/main-model.json)에 있습니다.

**지표만으로는 고를 수 없었습니다.** 반복만 보면 temperature 1.5가 1등이고, 단어만 보면 greedy가 1등입니다. 둘 다 읽을 수 없는 글입니다. 그래서 하나의 점수로 합치지 않고, 사람이 쓴 글의 값에 두 지표가 함께 가까운 설정을 찾았습니다.

## 결정과 근거

**이 모델의 기본 설정은 temperature 0.7과 top-k 40입니다.**

| 결정 | 근거 | 버린 대안 |
| --- | --- | --- |
| temperature 0.7 | temperature만 바꾼 설정 중 반복 루프가 없고 학습 어형 일치율이 가장 높음 | 0.3은 30편 중 2편에서 루프. 1.0의 어형 일치율은 74.0% |
| top-k 40 추가 | 학습 어형 일치율 86.9%가 검증 문서의 85.4%에 가장 가까움 | top-k 없이 0.7만 쓰면 반복은 0.8%로 적지만 어형 일치율은 79.9% |
| top-p 대신 top-k | top-p 0.9 조합보다 반복이 적고 어형 일치율이 검증 문서에 가까움 | temperature 0.7 + top-p 0.9 |

top-k와 top-p의 차이는 글 30편에서 나온 작은 차이입니다. 다른 프롬프트에서는 순서가 바뀔 수 있습니다. 확실한 것은 greedy와 1.5를 피해야 한다는 점입니다.

### 설정으로는 고칠 수 없는 문제

고른 설정으로 만든 글도 내용은 맞지 않습니다. 아래 문제는 고르는 규칙이 아니라 학습을 바꿔야 풀립니다.

| 문제 | 이번 출력에서 본 예 | 바꿔야 할 것 |
| --- | --- | --- |
| 사실이 아닌 말 | "Python의 핵심은 Rust의 GIL을 이해하고" (greedy) | 더 많은 데이터와 더 큰 모델. 그래도 사실 확인은 따로 필요 |
| 프롬프트에서 벗어남 | "간달프는" 다음에 AI와 코드 이야기 | 더 많은 세계관 문서, 더 큰 모델 |
| 문장 사이의 논리가 없음 | 거의 모든 글 | 더 큰 모델과 데이터 |
| 앞에서 한 말을 잊음 | 이번 실험으로는 재지 않음. 구조상 128토큰보다 앞은 볼 수 없음 | 더 긴 컨텍스트 |
| 질문에 답하지 않음 | 이번 실험으로는 재지 않음. 이어 쓰기만 배웠음 | 지시 데이터로 추가 학습 |

오른쪽 열은 이번에 실험하지 않은 추정입니다. 이 프로젝트에서 직접 확인한 것은 데이터를 줄이면 검증 손실이 크게 나빠진다는 반대 방향뿐입니다.

## 내 코드로 설명하기

**temperature는 모델을 똑똑하게 만드나요?** 아닙니다. `probabilities`는 모델이 낸 로짓을 나누고 자를 뿐입니다. 토큰의 순위도 바뀌지 않습니다. 모델이 1등으로 틀린 토큰을 골랐다면 어떤 temperature에서도 1등은 그 토큰입니다.

**그럼 왜 설정을 바꾸면 글이 좋아 보이나요?** 토큰 4,096개 중 41등부터의 확률은 하나하나 작지만 모두 더하면 큽니다. 검증 문서의 창 200개에서 재 보니 평균 26.0%였습니다. 120번 뽑으면 여러 번 걸리고, 한 번 이상한 토큰이 나오면 뒤의 글도 거기에 맞춰집니다. `top_k`는 이 꼬리를 자릅니다.

이것으로 숫자 배열 하나에서 시작해 글을 만드는 모델까지 여덟 단계를 모두 만들었습니다. 결과물은 쓸 만한 작가가 아닙니다. 대신 임베딩, 기울기, 토크나이저, 어텐션, 학습, 과적합, 생성이 각각 어떤 코드이고 어떤 숫자로 나타나는지 직접 확인했습니다.

### 다음 학습 (Next Learning)

- [7단계: 학습 손실과 검증 손실 비교](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html)
- [Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)
- [CS336 10강: 추론](/2026/06/26/cs336-lecture-10-inference.html)
- [CS336 15강: 정렬, SFT와 RLHF](/2026/06/26/cs336-lecture-15-alignment-sft-rlhf.html)
- [LLM Eval Harness 커리큘럼](/2026/11/17/llm-eval-harness-project-curriculum.html)
