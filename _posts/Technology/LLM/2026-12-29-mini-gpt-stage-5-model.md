---
layout: post
title: "Mini GPT 5단계: PyTorch로 어텐션과 미니 GPT 조립하기"
date: 2026-12-29 00:05:00
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, gpt, transformer, attention, pytorch, projects]
published: true
excerpt: "단일 헤드 어텐션을 행렬 연산으로 풀어 쓴 뒤 멀티헤드와 블록으로 넓혀 파라미터 259만 개짜리 미니 GPT를 만들었습니다. 초기 손실은 8.35~8.36으로 이론값 ln(4096) = 8.318에 가까웠고, 미래 토큰을 바꿔도 과거 로짓은 전혀 변하지 않았습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="왼쪽은 토큰 번호가 토큰 임베딩과 위치 임베딩, 어텐션과 피드포워드로 된 블록 4개, 정규화를 거쳐 로짓이 되는 흐름이다. 오른쪽은 4 곱하기 4 인과 마스크로, 각 토큰은 자신과 앞의 토큰만 본다." viewBox="0 0 640 330" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>미니 GPT의 구조와 인과 마스크</title>
  <defs>
    <marker id="mg5-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="mg5-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
  </defs>
  <text x="150" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">토큰 번호에서 로짓까지</text>
  <rect x="30" y="40" width="240" height="36" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="150" y="56" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">토큰 번호</text>
  <text x="150" y="70" text-anchor="middle" font-size="12" fill="currentColor">(배치, 128)</text>
  <line x1="150" y1="76" x2="150" y2="90" stroke="currentColor" stroke-width="2" marker-end="url(#mg5-a)"/>
  <rect x="30" y="92" width="240" height="48" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="150" y="112" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">토큰 임베딩 + 위치 임베딩</text>
  <text x="150" y="130" text-anchor="middle" font-size="12" fill="currentColor">(배치, 128, 192)</text>
  <line x1="150" y1="140" x2="150" y2="154" stroke="currentColor" stroke-width="2" marker-end="url(#mg5-a)"/>
  <rect x="30" y="156" width="240" height="78" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="150" y="176" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">블록 × 4</text>
  <text x="150" y="198" text-anchor="middle" font-size="12" fill="currentColor">x + 어텐션(정규화(x))</text>
  <text x="150" y="218" text-anchor="middle" font-size="12" fill="currentColor">x + 피드포워드(정규화(x))</text>
  <line x1="150" y1="234" x2="150" y2="248" stroke="currentColor" stroke-width="2" marker-end="url(#mg5-a)"/>
  <rect x="30" y="250" width="240" height="48" rx="3" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="150" y="270" text-anchor="middle" font-size="13" fill="currentColor" font-weight="700">정규화 → 출력층</text>
  <text x="150" y="288" text-anchor="middle" font-size="12" fill="currentColor">로짓 (배치, 128, 4096)</text>
  <text x="460" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">인과 마스크</text>
  <text x="400" y="70" text-anchor="middle" font-size="14" fill="currentColor">어</text>
  <text x="362" y="108" text-anchor="middle" font-size="14" fill="currentColor">어</text>
  <rect x="378" y="80" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="400" y="107" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="426" y="80" width="44" height="44" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
  <rect x="474" y="80" width="44" height="44" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
  <rect x="522" y="80" width="44" height="44" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
  <text x="448" y="70" text-anchor="middle" font-size="14" fill="currentColor">텐</text>
  <text x="362" y="156" text-anchor="middle" font-size="14" fill="currentColor">텐</text>
  <rect x="378" y="128" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="400" y="155" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="426" y="128" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="448" y="155" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="474" y="128" width="44" height="44" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
  <rect x="522" y="128" width="44" height="44" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
  <text x="496" y="70" text-anchor="middle" font-size="14" fill="currentColor">션</text>
  <text x="362" y="204" text-anchor="middle" font-size="14" fill="currentColor">션</text>
  <rect x="378" y="176" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="400" y="203" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="426" y="176" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="448" y="203" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="474" y="176" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="496" y="203" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="522" y="176" width="44" height="44" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.5"/>
  <text x="544" y="70" text-anchor="middle" font-size="14" fill="currentColor">은</text>
  <text x="362" y="252" text-anchor="middle" font-size="14" fill="currentColor">은</text>
  <rect x="378" y="224" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="400" y="251" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="426" y="224" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="448" y="251" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="474" y="224" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="496" y="251" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <rect x="522" y="224" width="44" height="44" rx="3" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.2" fill-opacity="0.45"/>
  <text x="544" y="251" text-anchor="middle" font-size="12" fill="currentColor">봄</text>
  <text x="460" y="298" text-anchor="middle" font-size="12" fill="currentColor">가로줄이 보는 토큰, 세로줄이 보이는 토큰</text>
  <text x="460" y="318" text-anchor="middle" font-size="12" fill="currentColor">점선 칸(미래)의 가중치는 0</text>
</svg>
<figcaption>왼쪽은 이 글에서 만드는 모델의 흐름이고, 오른쪽은 어텐션이 미래 토큰을 보지 못하게 막는 마스크다.</figcaption>
</figure>

[Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)의 5단계이고, 이 시리즈의 중심입니다. [4단계](/2026/12/29/mini-gpt-stage-4-tokenizer.html)에서 텍스트를 토큰 번호로 바꿨습니다. 이번에는 그 번호를 받아 "다음에 올 토큰"의 점수를 내는 모델을 만듭니다. 학습은 다음 단계에서 하므로 여기서 다루는 모델의 가중치는 모두 무작위입니다.

## 목표와 완료 기준

> **목표.** 토큰 임베딩과 위치 정보, 인과적(causal) 셀프 어텐션, 피드포워드, 다음 토큰 예측 헤드를 직접 조립합니다.
>
> **완료 기준.** 무작위 가중치 모델이 올바른 모양의 로짓을 내고, 초기 교차 엔트로피 손실이 균등 분포 이론값(ln 어휘 크기) 근처이며, 미래 토큰을 보지 못하도록 마스크가 동작함을 테스트로 확인했다.

**달성했습니다.** 입력 (64, 128)에서 로짓 (64, 128, 4096)이 나옵니다. 시드 5개의 초기 손실은 8.350~8.361이고 이론값은 8.318입니다. 64번 위치의 토큰을 바꿨을 때 앞 위치 로짓의 최대 변화는 정확히 0이었습니다.

```mermaid
flowchart TD
    I["토큰 번호"] --> E["토큰 임베딩<br/>+ 위치 임베딩"]
    E --> N1["층 정규화"]
    subgraph B["블록 (4번 반복)"]
        N1 --> A["인과 셀프 어텐션<br/>앞 토큰의 정보를 모음"]
        A --> P1["입력을 더함 (잔차)"]
        P1 --> N2["층 정규화"]
        N2 --> F["피드포워드<br/>토큰마다 따로 계산"]
        F --> P2["입력을 더함 (잔차)"]
    end
    P2 --> O["층 정규화와 출력층"]
    O --> L["어휘 4,096개의 점수"]
```

## 만든 것

모델은 [`py/minigpt/model.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/minigpt/model.py) 한 파일이고, 테스트는 [`py/tests/test_model.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/tests/test_model.py)에 있습니다.

### 단일 헤드 어텐션을 행렬 연산으로

어텐션은 각 토큰이 앞의 토큰에서 필요한 정보를 모으는 연산입니다. 토큰마다 벡터 세 개를 만듭니다.

- **쿼리(Q)**: 이 토큰이 찾는 것
- **키(K)**: 이 토큰이 어떤 정보를 가졌는지 알리는 것
- **값(V)**: 실제로 넘겨줄 정보

쿼리와 키의 내적이 크면 그 토큰의 값을 많이 가져옵니다. 1단계에서 만든 내적이 여기서 다시 나옵니다.

```python
def causal_mask(length: int) -> Tensor:
    """True where position (row) may look at position (column): itself and everything before it."""
    return torch.ones(length, length, dtype=torch.bool).tril()


def attention_weights(q: Tensor, k: Tensor) -> Tensor:
    scores = q @ k.transpose(-2, -1) / math.sqrt(q.size(-1))
    return scores.masked_fill(~causal_mask(q.size(-2)), -torch.inf).softmax(dim=-1)


def single_head_attention(x: Tensor, w_q: Tensor, w_k: Tensor, w_v: Tensor) -> Tensor:
    """x is (time, width) and each weight matrix is (width, head width)."""
    return attention_weights(x @ w_q, x @ w_k) @ (x @ w_v)
```

`scores[t][s]`는 t번 토큰의 쿼리와 s번 토큰의 키를 내적한 값입니다. `masked_fill`이 미래 칸을 음의 무한대로 바꾸면 소프트맥스가 그 칸을 0으로 만듭니다. 남은 칸의 합은 1이 됩니다.

같은 계산을 토큰마다 반복문으로도 써 봤습니다. 토큰 4개, 8차원에서 두 결과의 차이는 최대 4.8e-07였습니다. 32비트 부동소수점의 반올림 오차입니다.

### 멀티헤드로 넓히기

헤드가 하나이면 토큰마다 가중치 묶음도 하나입니다. 192차원을 48차원씩 넷으로 나누면 헤드 네 개가 서로 다른 기준으로 앞 토큰을 고를 수 있습니다. 결과는 이어 붙여 다시 섞습니다.

```python
def forward(self, x: Tensor) -> Tensor:
    q, k, v = self.project(x)
    mixed = F.scaled_dot_product_attention(q, k, v, is_causal=True, dropout_p=self.dropout if self.training else 0.0)
    return self.out(mixed.transpose(1, 2).flatten(2))
```

학습에서는 PyTorch의 `scaled_dot_product_attention`을 씁니다. 풀어 쓴 식과 출력 차이는 최대 2.4e-07였습니다. 멀티헤드의 결과가 단일 헤드 함수를 나란히 부른 결과와 같은지도 테스트합니다.

### 블록

```python
class Block(nn.Module):
    def __init__(self, config: ModelConfig):
        super().__init__()
        self.attention_norm = nn.LayerNorm(config.width)
        self.attention = CausalSelfAttention(config)
        self.feed_forward_norm = nn.LayerNorm(config.width)
        self.feed_forward = nn.Sequential(nn.Linear(config.width, 4 * config.width), nn.GELU(), nn.Linear(4 * config.width, config.width))
        self.dropout = nn.Dropout(config.dropout)

    def forward(self, x: Tensor) -> Tensor:
        x = x + self.dropout(self.attention(self.attention_norm(x)))
        return x + self.dropout(self.feed_forward(self.feed_forward_norm(x)))
```

어텐션은 토큰 사이에서 정보를 옮기고, 피드포워드는 토큰마다 따로 계산합니다. 둘 다 결과를 입력에 더합니다. 이 덧셈(잔차 연결) 덕분에 역전파에서 기울기가 층을 건너뛰어 앞쪽까지 갑니다. 3단계에서 본 덧셈 노드의 규칙 그대로입니다.

### 실행 방법

```bash
cd orc-mini-gpt/py
uv run pytest
uv run python -m minigpt.stage5
```

`stage5`는 4단계에서 만든 검증 토큰을 읽습니다.

## 측정 결과

측정 조건은 Apple M2 Max(32GB)의 CPU, Python 3.13, PyTorch 2.16.0입니다. 원본은 [`results/stage5/results.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage5/results.json)입니다. 이 단계에서는 속도를 재지 않았습니다.

### 모델 구성과 파라미터 수

| 항목 | 값 |
| --- | --- |
| 어휘 | 4,096 |
| 컨텍스트 길이 | 128 |
| 층 | 4 |
| 헤드 | 4 |
| 차원 | 192 |
| 헤드 하나의 차원 | 48 |
| 피드포워드 차원 | 768 |

| 부분 | 파라미터 | 비율 |
| --- | --- | --- |
| 토큰 임베딩 (출력층과 공유) | 786,432 | 30.4% |
| 위치 임베딩 | 24,576 | 0.9% |
| 어텐션 | 592,896 | 22.9% |
| 피드포워드 | 1,183,488 | 45.7% |
| 층 정규화 | 3,456 | 0.1% |
| 합계 | 2,590,848 | 100% |

피드포워드가 가장 크고 토큰 임베딩이 그다음입니다. 출력층은 토큰 임베딩 표를 다시 씁니다. 따로 두었다면 786,432개가 더 필요합니다.

### 초기 손실과 이론값

무작위 모델은 다음 토큰을 모릅니다. 어휘 4,096개에 고르게 확률을 주면 손실은 ln(4096) = 8.318입니다. 검증 문서의 창 64개에서 쟀습니다.

| 초기화 | 시드 | 초기 손실 | ln(어휘)와의 차이 |
| --- | --- | --- | --- |
| 표준편차 0.02 | 0 | 8.361 | +0.044 |
| 표준편차 0.02 | 1 | 8.350 | +0.032 |
| 표준편차 0.02 | 2 | 8.351 | +0.033 |
| 표준편차 0.02 | 3 | 8.361 | +0.043 |
| 표준편차 0.02 | 4 | 8.352 | +0.034 |
| PyTorch 기본값 | 0 | 129.347 | +121.029 |

이론값보다 0.03~0.04 높은 이유는 무작위 가중치의 점수가 완전히 고르지는 않기 때문입니다.

### 마스크 확인

입력의 64번 위치 토큰만 다른 토큰으로 바꾸고 로짓을 비교했습니다.

| 위치 | 로짓의 최대 변화 |
| --- | --- |
| 0~63 (과거) | 0.0 |
| 64 (바꾼 위치) | 2.076 |
| 65~127 (미래) | 0.033 |

과거의 변화가 0이라는 것만으로는 부족합니다. 모델이 다른 토큰을 전혀 보지 않아도 0이 나오기 때문입니다. 미래 위치의 로짓이 변했으므로 정보가 앞에서 뒤로는 흐른다는 것도 확인됩니다.

### 어텐션 가중치를 직접 찍어 보기

"어텐션은 앞 토큰을 보고 다음 토큰을 예측합니다."를 넣고 첫 층 첫 헤드의 가중치를 그렸습니다.

<figure class="post-figure">
<svg role="img" aria-label="행은 보는 토큰, 열은 보이는 토큰이다. 대각선 위 미래 칸은 모두 비어 있고, 아래 칸은 거의 고르게 나뉜다." viewBox="0 0 592 578" width="592" xmlns="http://www.w3.org/2000/svg">
  <title>무작위 가중치 모델의 어텐션 (1층, 1번 헤드)</title>
  <text x="296" y="18" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">무작위 가중치 모델의 어텐션 (1층, 1번 헤드)</text>
  <text x="116" y="76" font-size="12" fill="currentColor" text-anchor="middle">어</text>
  <text x="88" y="108" font-size="12" fill="currentColor" text-anchor="end">어</text>
  <text x="156" y="58" font-size="12" fill="currentColor" text-anchor="middle">텐</text>
  <text x="88" y="148" font-size="12" fill="currentColor" text-anchor="end">텐</text>
  <text x="196" y="76" font-size="12" fill="currentColor" text-anchor="middle">션</text>
  <text x="88" y="188" font-size="12" fill="currentColor" text-anchor="end">션</text>
  <text x="236" y="58" font-size="12" fill="currentColor" text-anchor="middle">은</text>
  <text x="88" y="228" font-size="12" fill="currentColor" text-anchor="end">은</text>
  <text x="276" y="76" font-size="12" fill="currentColor" text-anchor="middle">␣앞</text>
  <text x="88" y="268" font-size="12" fill="currentColor" text-anchor="end">␣앞</text>
  <text x="316" y="58" font-size="12" fill="currentColor" text-anchor="middle">␣토큰을</text>
  <text x="88" y="308" font-size="12" fill="currentColor" text-anchor="end">␣토큰을</text>
  <text x="356" y="76" font-size="12" fill="currentColor" text-anchor="middle">␣보고</text>
  <text x="88" y="348" font-size="12" fill="currentColor" text-anchor="end">␣보고</text>
  <text x="396" y="58" font-size="12" fill="currentColor" text-anchor="middle">␣다음</text>
  <text x="88" y="388" font-size="12" fill="currentColor" text-anchor="end">␣다음</text>
  <text x="436" y="76" font-size="12" fill="currentColor" text-anchor="middle">␣토큰을</text>
  <text x="88" y="428" font-size="12" fill="currentColor" text-anchor="end">␣토큰을</text>
  <text x="476" y="58" font-size="12" fill="currentColor" text-anchor="middle">␣예측</text>
  <text x="88" y="468" font-size="12" fill="currentColor" text-anchor="end">␣예측</text>
  <text x="516" y="76" font-size="12" fill="currentColor" text-anchor="middle">합니다</text>
  <text x="88" y="508" font-size="12" fill="currentColor" text-anchor="end">합니다</text>
  <text x="556" y="58" font-size="12" fill="currentColor" text-anchor="middle">.</text>
  <text x="88" y="548" font-size="12" fill="currentColor" text-anchor="end">.</text>
  <rect x="97" y="85" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.550" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="108" font-size="12" fill="currentColor" text-anchor="middle">1.00</text>
  <rect x="137" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="177" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="217" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="257" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="297" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="85" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="125" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.274" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="148" font-size="12" fill="currentColor" text-anchor="middle">0.50</text>
  <rect x="137" y="125" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.276" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="148" font-size="12" fill="currentColor" text-anchor="middle">0.50</text>
  <rect x="177" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="217" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="257" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="297" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="125" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="165" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.183" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="188" font-size="12" fill="currentColor" text-anchor="middle">0.33</text>
  <rect x="137" y="165" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.169" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="188" font-size="12" fill="currentColor" text-anchor="middle">0.31</text>
  <rect x="177" y="165" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.198" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="196" y="188" font-size="12" fill="currentColor" text-anchor="middle">0.36</text>
  <rect x="217" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="257" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="297" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.131" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="228" font-size="12" fill="currentColor" text-anchor="middle">0.24</text>
  <rect x="137" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.136" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="228" font-size="12" fill="currentColor" text-anchor="middle">0.25</text>
  <rect x="177" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.153" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="196" y="228" font-size="12" fill="currentColor" text-anchor="middle">0.28</text>
  <rect x="217" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.130" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="236" y="228" font-size="12" fill="currentColor" text-anchor="middle">0.24</text>
  <rect x="257" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="297" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.110" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="268" font-size="12" fill="currentColor" text-anchor="middle">0.20</text>
  <rect x="137" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.116" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="268" font-size="12" fill="currentColor" text-anchor="middle">0.21</text>
  <rect x="177" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.105" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.114" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="236" y="268" font-size="12" fill="currentColor" text-anchor="middle">0.21</text>
  <rect x="257" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.105" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.084" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.081" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.115" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="196" y="308" font-size="12" fill="currentColor" text-anchor="middle">0.21</text>
  <rect x="217" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.092" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.096" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.081" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.084" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.072" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.079" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.080" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.078" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.078" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.079" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.069" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.079" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.062" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.067" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.064" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.072" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.059" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.077" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.057" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.058" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.073" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.061" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.058" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.061" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.062" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.055" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.065" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="405" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="405" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="405" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.060" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.056" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.053" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.056" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.056" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.057" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.053" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.055" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.051" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.052" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="497" y="445" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="445" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.053" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.050" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.044" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.049" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.057" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.049" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.048" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.055" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.045" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.046" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="497" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.053" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="537" y="485" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.046" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.048" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.047" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.043" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.044" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.045" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.044" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.048" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.046" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.049" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="497" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.043" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="537" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.048" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
</svg>
<figcaption>학습 전 모델의 어텐션 가중치. 미래 칸은 비어 있고, 볼 수 있는 토큰에는 가중치가 거의 고르게 나뉜다. 0.2 이상인 칸에만 숫자를 적었다.</figcaption>
</figure>

세 번째 토큰은 세 토큰에 0.33, 0.31, 0.36을 줍니다. 아직 배운 것이 없으니 거의 평균입니다. 학습한 뒤의 모습은 6단계에서 다시 봅니다.

### 왜 √d로 나누나

표준정규분포에서 뽑은 쿼리와 키로 확인했습니다. 토큰 16개, 1,000번 반복입니다.

| 헤드 차원 | 내적의 표준편차 | √d로 나눈 뒤 | 최대 가중치 평균 | √d로 나눈 뒤 |
| --- | --- | --- | --- | --- |
| 16 | 4.01 | 1.00 | 0.69 | 0.24 |
| 64 | 8.02 | 1.00 | 0.84 | 0.25 |
| 256 | 16.00 | 1.00 | 0.92 | 0.25 |

차원이 커지면 내적의 폭도 √d배로 커집니다. 그대로 소프트맥스에 넣으면 256차원에서는 한 토큰이 가중치의 92%를 가져갑니다. 이 상태에서는 소프트맥스의 기울기가 0에 가까워 학습이 어렵습니다. √d로 나누면 차원과 관계없이 비슷한 분포에서 시작합니다.

## 실패와 막힌 곳

**PyTorch의 기본 초기화를 쓰면 초기 손실이 129가 됩니다.** `nn.Embedding`의 기본값은 표준편차가 1인 정규분포입니다. 이 표를 출력층과 함께 쓰면 192차원 내적이라 점수의 폭이 매우 커집니다. 모델은 아무것도 모르면서 특정 토큰에 확신을 갖고, 틀릴 때마다 큰 손실을 받습니다. 표준편차를 0.02로 줄이면 8.35로 내려옵니다. 커리큘럼에 적은 "초기 손실은 첫 번째 테스트"라는 말이 맞았습니다. 모양만 검사하는 테스트는 이 문제를 잡지 못합니다. 처음부터 0.02로 짰기 때문에 실제로 막힌 것은 아니고, 기본값이면 어떻게 되는지 비교하려고 잰 숫자입니다.

**구현 중에 마스크나 모양 때문에 막힌 일은 없었습니다.** 테스트 6개가 처음 실행에서 통과했습니다. 그래서 테스트가 느슨한 것은 아닌지 확인하려고, 마스크 테스트에는 "미래 로짓은 변해야 한다"는 조건을 함께 넣어 두었습니다.

## 결정과 근거

**위치 정보는 학습형 절대 위치 임베딩으로 넣었습니다.** 어텐션은 토큰의 집합을 볼 뿐 순서를 모릅니다. 위치마다 벡터를 하나씩 두고 토큰 임베딩에 더합니다. Sebastian Raschka의 [Understanding Positional Embeddings in Modern LLMs](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings)에 나온 방식 가운데 골랐습니다.

| 방식 | 판단 |
| --- | --- |
| 학습형 절대 위치 | **선택.** 임베딩 표 하나를 더하는 것이라 1단계의 조회 연산으로 설명된다. 24,576개로 전체의 0.9%다 |
| 사인·코사인 | 파라미터가 없지만 이 모델에서 줄어드는 양이 0.9%뿐이다 |
| RoPE | 최근 모델의 표준이고 긴 문맥에 유리하다. 어텐션 안에 회전 계산이 들어가 풀어 쓴 식이 복잡해진다 |
| 넣지 않음(NoPE) | 작은 모델에서 되는지 따로 실험해야 한다 |

대가는 분명합니다. 이 모델은 128토큰보다 긴 입력을 받지 못합니다. 방식마다 학습시켜 비교한 결과가 아니라 설명하기 쉬운 쪽을 고른 결정입니다.

| 그 밖의 결정 | 근거 |
| --- | --- |
| 정규화를 어텐션과 피드포워드 앞에 둠 | 잔차 경로에 다른 연산이 끼지 않는다. 최근 모델의 일반적인 선택이다 |
| 입력과 출력의 임베딩 공유 | 작은 모델에서 어휘 표가 차지하는 비중을 줄인다 |
| GELU, 편향 있는 선형층 | GPT-2 구성을 따랐다. 최신 구성과의 비교는 [CS336 3강](/2026/06/26/cs336-lecture-3-architectures-hyperparameters.html)에 있다 |

## 내 코드로 설명하기

**어텐션 가중치는 실제로 어떤 숫자인가요?** `attention_weights`가 돌려주는 (토큰 수 × 토큰 수) 행렬입니다. t번 행은 t번 토큰이 앞 토큰들에 나눠 준 비율이고 합이 1입니다. `single_head_attention`의 마지막 `@`는 이 비율로 값 벡터의 가중 평균을 냅니다.

**모델은 미래를 왜 못 보나요?** `causal_mask`의 `tril()`이 아래 삼각형만 참인 행렬을 만듭니다. 나머지 칸은 소프트맥스 전에 음의 무한대가 되어 가중치가 0이 됩니다. 모델에서 토큰 사이의 정보가 오가는 곳은 어텐션뿐입니다. 층 정규화와 피드포워드는 토큰마다 따로 계산합니다. 그래서 어텐션 한 곳만 막으면 전체가 막힙니다.

**PyTorch에 맡긴 것은 무엇인가요?** `loss.backward()`입니다. 3단계의 `Value`가 숫자마다 하던 기록과 역전파를 텐서 단위로 합니다. 이제 이 모델을 학습시킬 차례입니다.

### 다음 학습 (Next Learning)

- [6단계: CPU 학습, 저장, 생성](/2026/12/29/mini-gpt-stage-6-training-and-generation.html)
- [4단계: 토크나이저](/2026/12/29/mini-gpt-stage-4-tokenizer.html)
- [Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)
- [CS336 3강: 아키텍처와 하이퍼파라미터](/2026/06/26/cs336-lecture-3-architectures-hyperparameters.html)
