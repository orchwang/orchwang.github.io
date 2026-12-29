---
layout: post
title: "Mini GPT 6단계: MacBook CPU에서 학습하고 저장하고 생성하기"
date: 2026-12-29 00:06:00
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, gpt, training, pytorch, checkpoint, projects]
published: true
excerpt: "파라미터 259만 개짜리 GPT를 M2 Max CPU에서 21분 동안 학습시켰습니다. 손실은 8.35에서 2.66으로 내려갔고, 새 프로세스에서 불러와도 같은 시드로 같은 글이 나왔습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="위쪽은 배치 뽑기, 손실 계산, 역전파, 가중치 갱신이 반복되는 학습 고리다. 아래쪽은 가중치, 설정, 토크나이저를 한 파일에 담은 체크포인트를 새 프로세스가 읽어 같은 시드로 같은 글을 만드는 흐름이다." viewBox="0 0 640 300" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>학습 고리와 체크포인트</title>
  <defs>
    <marker id="mg6-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="mg6-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
  </defs>
  <text x="320" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">학습하고, 저장하고, 다른 프로세스에서 다시 읽는다</text>
  <rect x="20" y="50" width="132" height="54" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="86" y="74" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">배치 뽑기</text>
  <text x="86" y="93" text-anchor="middle" font-size="12" fill="currentColor">32 × 128 토큰</text>
  <line x1="154" y1="77" x2="174" y2="77" stroke="currentColor" stroke-width="2" marker-end="url(#mg6-a)"/>
  <rect x="176" y="50" width="132" height="54" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="242" y="74" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">손실 계산</text>
  <text x="242" y="93" text-anchor="middle" font-size="12" fill="currentColor">다음 토큰 예측</text>
  <line x1="310" y1="77" x2="330" y2="77" stroke="currentColor" stroke-width="2" marker-end="url(#mg6-a)"/>
  <rect x="332" y="50" width="132" height="54" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="398" y="74" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">역전파</text>
  <text x="398" y="93" text-anchor="middle" font-size="12" fill="currentColor">기울기</text>
  <line x1="466" y1="77" x2="486" y2="77" stroke="currentColor" stroke-width="2" marker-end="url(#mg6-a)"/>
  <rect x="488" y="50" width="132" height="54" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="554" y="74" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">가중치 갱신</text>
  <text x="554" y="93" text-anchor="middle" font-size="12" fill="currentColor">AdamW</text>
  <path d="M554,106 L554,130 L86,130 L86,108" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#mg6-a)"/>
  <text x="320" y="148" text-anchor="middle" font-size="12" fill="currentColor">9,000번 반복</text>
  <rect x="20" y="180" width="220" height="84" rx="3" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="2"/>
  <text x="130" y="202" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">체크포인트 파일</text>
  <text x="130" y="222" text-anchor="middle" font-size="12" fill="currentColor">가중치 · 모델 설정</text>
  <text x="130" y="240" text-anchor="middle" font-size="12" fill="currentColor">BPE 병합 규칙</text>
  <text x="130" y="257" text-anchor="middle" font-size="12" fill="currentColor">옵티마이저 · 난수 상태</text>
  <line x1="242" y1="222" x2="292" y2="222" stroke="currentColor" stroke-width="2" marker-end="url(#mg6-a)"/>
  <text x="267" y="212" text-anchor="middle" font-size="12" fill="currentColor">읽기</text>
  <rect x="296" y="192" width="140" height="60" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="366" y="217" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">새 프로세스</text>
  <text x="366" y="237" text-anchor="middle" font-size="12" fill="currentColor">시드 1</text>
  <line x1="438" y1="222" x2="476" y2="222" stroke="currentColor" stroke-width="2" marker-end="url(#mg6-a)"/>
  <rect x="480" y="192" width="140" height="60" rx="3" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="550" y="217" text-anchor="middle" font-size="14" fill="currentColor" font-weight="700">같은 글</text>
  <text x="550" y="237" text-anchor="middle" font-size="12" fill="currentColor">토큰까지 일치</text>
</svg>
<figcaption>학습 고리를 돌린 뒤 체크포인트 하나로 다른 프로세스에서 같은 글을 만든다.</figcaption>
</figure>

[Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)의 6단계입니다. [5단계](/2026/12/29/mini-gpt-stage-5-model.html)에서 만든 모델은 모양만 맞고 아무것도 모릅니다. 이번에는 이 모델을 GPU 없이 학습시키고, 저장하고, 다시 불러와 글을 만들게 합니다.

## 목표와 완료 기준

> **목표.** 5단계의 모델을 MacBook CPU에서 실제로 학습시킵니다. 학습이 현실적인 시간 안에 끝나도록 모델과 데이터 크기를 조정하고, 학습된 모델을 저장했다가 다시 불러와 텍스트를 생성합니다.
>
> **완료 기준.** 학습 후 손실이 초기값보다 충분히 내려갔고, 저장한 모델을 새 프로세스에서 다시 불러와 생성했을 때 같은 시드에서 같은 결과가 나온다.

**달성했습니다.** 학습 손실은 8.350에서 2.664로 내려갔습니다. 저장한 모델을 새 프로세스 두 개에서 각각 불러왔고, 시드 3개 모두에서 생성한 토큰이 서로 같았습니다. 다만 글의 문장은 그럴듯해도 내용은 맞지 않습니다.

```mermaid
flowchart TD
    Z["모델 크기 5가지의<br/>스텝 시간 측정"] --> C["크기와 스텝 수 결정"]
    C --> T["학습<br/>250스텝마다 평가"]
    T --> S{"시간 한도를<br/>넘었나?"}
    S -->|"예"| K["last.pt에 저장하고 멈춤"]
    K -->|"이어서 학습"| T
    S -->|"아니요"| T
    T --> F["9,000스텝 완료"]
    F --> R["새 프로세스에서 읽기"]
    R --> G["같은 시드로 생성하고 비교"]
```

## 만든 것

### 학습 한 스텝

```python
def train_step(run: Run, tokens: Tensor) -> float:
    for group in run.optimizer.param_groups:
        group["lr"] = learning_rate(run.step, run.config)
    x, y = sample_batch(tokens, run.config.batch, run.model.config.context, run.batches)
    loss = run.model.loss(x, y)
    run.optimizer.zero_grad()
    loss.backward()
    torch.nn.utils.clip_grad_norm_(run.model.parameters(), run.config.clip)
    run.optimizer.step()
    run.step += 1
    return loss.item()
```

`sample_batch`는 학습 토큰에서 무작위 위치 32곳을 골라 128토큰씩 자릅니다. 정답은 입력을 한 칸 민 것입니다. 그래서 창 하나에 예측 문제가 128개 들어 있습니다.

옵티마이저는 AdamW입니다. 학습률은 처음 200스텝 동안 0.001까지 올리고, 그 뒤 코사인 곡선을 따라 0.0001까지 내립니다. 전체 코드는 [`py/minigpt/train.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/minigpt/train.py)에 있습니다.

### 체크포인트

체크포인트에는 가중치 말고도 여러 가지가 들어갑니다.

```python
def save(run: Run, path: Path) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    temporary = path.with_suffix(".tmp")
    torch.save({
        "model_config": asdict(run.model.config), "train_config": asdict(run.config), "merges": run.tokenizer.merges,
        "model": run.model.state_dict(), "optimizer": run.optimizer.state_dict(),
        "batches": run.batches.get_state(), "random": torch.get_rng_state(),
        "step": run.step, "history": run.history, "samples": run.samples, "segments": run.segments,
    }, temporary)
    os.replace(temporary, path)
```

- **생성에 필요한 것**: 가중치, 모델 설정, BPE 병합 규칙
- **이어서 학습하는 데 필요한 것**: 옵티마이저 상태, 배치를 뽑는 난수, 드롭아웃 난수, 스텝 번호, 손실 기록

임시 파일에 쓴 다음 이름을 바꿉니다. 저장 중에 프로세스가 죽어도 이전 체크포인트가 남습니다. 테스트에서는 도중에 멈췄다가 이어 간 학습과 한 번에 끝낸 학습의 가중치가 비트까지 같은지 확인합니다. 드롭아웃을 켠 상태로 검사합니다.

### 생성

```python
def generate(model: MiniGpt, prompt: list[int], count: int, pick: Picker, end_id: int | None = None) -> list[int]:
    """Appends one token at a time. Only the last `context` tokens are visible to the model."""
    training = model.training
    model.eval()
    ids = list(prompt)
    for _ in range(count):
        logits = model(torch.tensor([ids[-model.config.context :]]))[0, -1]
        ids.append(pick(logits))
        if ids[-1] == end_id:
            break
    model.train(training)
    return ids[len(prompt) :]
```

토큰을 하나 뽑아 뒤에 붙이고 다시 모델에 넣는 일을 반복합니다. 모델이 볼 수 있는 길이가 128이므로 마지막 128토큰만 넣습니다. 매번 처음부터 다시 계산하는 단순한 방식입니다. 실제 서비스는 [KV 캐시](/2026/06/26/cs336-lecture-10-inference.html)로 이 반복을 줄입니다.

### 실행 방법

```bash
cd orc-mini-gpt/py
uv run pytest
uv run python -m minigpt.sizing
uv run python -m minigpt.train main --steps 9000 --output stage6/main.json
uv run python -m minigpt.stage6
```

시간 한도(기본 1,300초)를 넘으면 저장하고 멈춥니다. 같은 명령을 다시 실행하면 이어서 학습합니다.

## 측정 결과

측정 조건은 Apple M2 Max(32GB)의 CPU, PyTorch 2.16.0, 8스레드, 배치 32, 시드 1입니다. 학습 데이터는 4단계의 1,344,810토큰입니다. 측정하는 동안 다른 앱이 함께 실행 중이었습니다. 원본은 [`results/stage6/main.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage6/main.json), [`results/stage6/sizing.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage6/sizing.json), [`results/stage6/reload.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage6/reload.json)입니다.

### 학습 전에 크기부터 재기

학습을 시작하기 전에 모델 크기마다 30스텝을 돌리고 앞의 5스텝을 뺀 25스텝의 시간을 쟀습니다.

| 스레드 | 층 | 헤드 | 차원 | 컨텍스트 | 파라미터 | 스텝당 중앙값(ms) | 범위(ms) | 20분에 가능한 스텝 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | 2 | 4 | 128 | 128 | 937,472 | 63 | 60~73 | 19,100 |
| 4 | 4 | 4 | 192 | 128 | 2,590,848 | 140 | 132~177 | 8,600 |
| 4 | 4 | 4 | 256 | 128 | 4,240,896 | 187 | 180~205 | 6,400 |
| 4 | 6 | 6 | 384 | 128 | 12,269,568 | 473 | 425~781 | 2,500 |
| 4 | 4 | 4 | 192 | 256 | 2,615,424 | 321 | 284~336 | 3,700 |
| 8 | 2 | 4 | 128 | 128 | 937,472 | 56 | 51~89 | 21,300 |
| 8 | 4 | 4 | 192 | 128 | 2,590,848 | 116 | 103~132 | 10,300 |
| 8 | 4 | 4 | 256 | 128 | 4,240,896 | 167 | 156~204 | 7,200 |
| 8 | 6 | 6 | 384 | 128 | 12,269,568 | 414 | 353~698 | 2,900 |
| 8 | 4 | 4 | 192 | 256 | 2,615,424 | 264 | 237~328 | 4,600 |

8스레드에서 파라미터 259만 개짜리 모델은 20분에 약 10,300스텝을 돌 수 있다고 나왔습니다. 평가 시간까지 생각해 9,000스텝으로 정했습니다. 1,227만 개짜리 모델은 같은 시간에 3분의 1도 돌지 못합니다. 컨텍스트를 256으로 늘리면 스텝당 시간이 두 배를 넘습니다.

### 학습 시간

| 구간 | 학습(분) | 평가와 샘플(분) | 전체(분) | 스텝당(ms) | 부하(1분 평균) 시작 → 끝 |
| --- | --- | --- | --- | --- | --- |
| 0 → 9,000 | 19.7 | 1.4 | 21.1 | 131 | 6.4 → 10.9 |

학습에 19.7분, 평가와 샘플 생성에 1.4분이 걸렸습니다. 스텝당 평균은 131ms로, 미리 잰 중앙값 116ms보다 13% 깁니다. 짧게 잰 값으로 긴 학습을 예상할 때는 여유를 두어야 합니다. 이 학습은 한 번만 돌렸으므로 시간의 흔들림은 알 수 없습니다.

### 손실 변화

<figure class="post-figure">
<svg role="img" aria-label="학습 손실이 8.35에서 시작해 9,000스텝에서 2.66로 내려가는 곡선." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>학습 손실</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">학습 손실</text>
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
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >학습 손실 (고정된 창)</text>
  <polyline points="58.0,77.0 73.7,179.2 89.3,204.0 105.0,215.4 120.7,223.2 136.3,229.5 152.0,234.6 167.7,238.8 183.3,242.6 199.0,246.6 214.7,249.9 230.3,252.2 246.0,255.1 261.7,258.0 277.3,260.6 293.0,262.5 308.7,264.8 324.3,267.0 340.0,268.9 355.7,270.9 371.3,273.0 387.0,274.9 402.7,276.6 418.3,278.5 434.0,280.2 449.7,282.0 465.3,283.5 481.0,284.7 496.7,286.3 512.3,287.5 528.0,288.4 543.7,289.7 559.3,290.4 575.0,291.3 590.7,292.0 606.3,292.5 622.0,293.0" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
</svg>
<figcaption>학습 데이터에서 고정한 창 1,145개로 250스텝마다 잰 손실.</figcaption>
</figure>

| 스텝 | 학습 손실 | 검증 손실 |
| --- | --- | --- |
| 0 | 8.350 | 8.348 |
| 250 | 5.659 | 5.689 |
| 500 | 5.007 | 5.112 |
| 1,000 | 4.502 | 4.723 |
| 2,000 | 3.992 | 4.473 |
| 4,000 | 3.406 | 4.403 |
| 6,000 | 3.003 | 4.493 |
| 8,000 | 2.734 | 4.606 |
| 9,000 | 2.664 | 4.651 |

처음 250스텝에서 손실이 가장 빠르게 내려갑니다. 자주 나오는 토큰이 무엇인지만 배워도 손실이 크게 줄기 때문입니다. 마지막 학습 손실 2.664는 정답 토큰에 평균적으로(기하평균) 약 7%의 확률을 준다는 뜻입니다. 학습 전에는 0.02%였습니다.

표에는 검증 손실이 4,000스텝 이후 다시 오르는 모습도 보입니다. 이것이 7단계의 주제입니다.

### 학습 단계별 생성 샘플

프롬프트는 "이 글에서는", temperature는 0.8, 시드는 1입니다. 고른 것이 아니라 학습 중에 자동으로 저장한 출력이고, 줄바꿈만 공백으로 바꿨습니다.

| 스텝 | 이어 쓴 글 |
| --- | --- |
| 0 | 하라환 가지� 테 �팩터링 시장� 종류신 손실렬 나옵니다 메타�노 라벨생rame 부분 분할 완전히 실험대 CS��ine수를 머신LLM 하나는 정답 � 게 � 은 디버깅ache 하나로 응 새로 �AM관계� 샘플소OR라미 병렬��마줄 단계는�짜리�니다이브ener��NS 지연� 설치 권한인다") 파일이� 도달종oding들을 이론한다는박 정렬스크 재질다 |
| 250 | "환 가지가 나면, "워서신제렬층의 제공하는아생자"라는 고객, 지는 비교, 그 머신"를 씁니다. 게 만드는 것이다. 하나로 풀어를 끝진상, "넠 병렬의 구조까지 자동이 걸어지는 것"적으로 설치, Te, 진짜 루프가 아니라 지금와 전박스 진화. |
| 2,250 | Mihail이 꽤 답한다. 다만 이 구성은 "Orderne"라고 인정한다. manine은 실제 원칙을 이렇게 훑어 둔다. LLM을 새로 만든 뒤, 대화와 직접 만들어라. 그래서 매일 자산하는 걸어서 캘리브넷한, 진짜 도움을 완벽히 해 주니어 자다 |
| 9,000 | Linux 커널을 처음부터 관리하고, 확장 빌드로 코드를 쓰기와 함께 관리하라는 부담이 함께 넘어가는 장비 논쟁이기도 했습니다.&lt;\|end\|&gt;앞 편들에서, 갈라실리엘의 부하 왕국이 무너졌을 때, 자만을 걸어 가던 바닥에서, 등불이 뛰어난 지금 소프트웨어를 해난 그림이 된다 |

- **0스텝**: 토큰을 아무렇게나 늘어놓습니다. `�`는 글자의 바이트 일부만 나온 자리입니다.
- **250스텝**: 조사와 어미, 따옴표가 나타납니다. 단어끼리는 이어지지 않습니다.
- **2,250스텝**: 문장이 끝나고 다음 문장이 시작됩니다. "캘리브넷한"처럼 없는 말이 섞입니다.
- **9,000스텝**: 한 문장 안에서는 문법이 대체로 맞습니다. 글의 끝을 나타내는 `<|end|>`를 스스로 내고 새 글을 시작합니다. 그런데 리눅스 커널 이야기 다음에 갈라드리엘을 닮은 "갈라실리엘"이 나옵니다. 앞뒤 내용이 이어지지 않습니다.

샘플은 단계마다 하나뿐입니다. 품질을 재는 값이 아니라 변화를 보여 주는 예시입니다.

### 새 프로세스에서 다시 불러오기

`stage6.py`는 체크포인트를 읽어 글을 만듭니다. 그리고 파이썬 프로세스를 새로 두 번 띄워 같은 일을 시킵니다. 시드 1, 2, 3에서 토큰 100개씩 만들었고 세 프로세스의 결과가 모두 같았습니다. 시드가 다르면 글도 달랐습니다. 시드 1의 앞부분은 학습 중에 저장한 9,000스텝 샘플과도 같습니다.

| 시드 | 이어 쓴 글 |
| --- | --- |
| 1 | Linux 커널을 처음부터 관리하고, 확장 빌드로 코드를 쓰기와 함께 관리하라는 부담이 함께 넘어가는 장비 논쟁이기도 했습니다.&lt;\|end\|&gt;앞 편들에서, 갈라실리엘의 부하 왕국이 무너졌을 때, 자만을 걸어 가던 바닥에서, 등불이 뛰어난 지금 소프트웨어를 해난 그림이 된다고 외우지는 말했습니다. 이제 이번 살인의 진짜 문제는 "우리가 그 도구의 |
| 2 | Leven 저장소를 "JSON Skuids of sele"에서 정확히 답장되어 있다. 하지만 v2는 모두 "어제 마케 한다/UIDE가 잘 쓰는 데이터베이스가 없었고, 200개는 10개 파티션이다가 그때 남는 5개 디바운트의 정도에 한 단가가가가가 넘게 되는 것이다(원문은 66k−1). 부팅 팀의 dbt db, d |
| 3 | time-state-state(재현 차이를 주는 것이 더 있다). 버전\: 빌드 면접에서 "읽는 중" 문자열을 std로 배포하고, 조립은 백엔드를 보내도 한다. slop은 공식 3 구현으로 공개 캐릭터가 아니라 HoYo의 성능이 아니라 Hadoop/U 위에서 손으로 만든 플랫폼(MarshalerFiency)에 올렸다. 핵심은 이것이다. 아래는 원문 |

### 학습 후의 어텐션

5단계에서 그린 것과 같은 문장, 같은 자리의 가중치입니다.

<figure class="post-figure">
<svg role="img" aria-label="행은 보는 토큰, 열은 보이는 토큰이다. 학습 뒤에는 특정 토큰에 가중치가 몰린다." viewBox="0 0 592 578" width="592" xmlns="http://www.w3.org/2000/svg">
  <title>학습 후 어텐션 (1층, 2번 헤드)</title>
  <text x="296" y="18" font-size="12" fill="currentColor" text-anchor="middle" font-weight="700">학습 후 어텐션 (1층, 2번 헤드)</text>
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
  <rect x="97" y="125" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.334" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="148" font-size="12" fill="currentColor" text-anchor="middle">0.61</text>
  <rect x="137" y="125" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.216" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="148" font-size="12" fill="currentColor" text-anchor="middle">0.39</text>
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
  <rect x="97" y="165" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.135" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="188" font-size="12" fill="currentColor" text-anchor="middle">0.25</text>
  <rect x="137" y="165" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.388" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="188" font-size="12" fill="currentColor" text-anchor="middle">0.70</text>
  <rect x="177" y="165" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.028" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="257" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="297" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="165" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.120" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="228" font-size="12" fill="currentColor" text-anchor="middle">0.22</text>
  <rect x="137" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.098" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.260" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="196" y="228" font-size="12" fill="currentColor" text-anchor="middle">0.47</text>
  <rect x="217" y="205" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.072" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="297" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="205" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.108" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.128" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="156" y="268" font-size="12" fill="currentColor" text-anchor="middle">0.23</text>
  <rect x="177" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.153" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="196" y="268" font-size="12" fill="currentColor" text-anchor="middle">0.28</text>
  <rect x="217" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.087" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="245" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.073" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="337" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="245" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.163" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="116" y="308" font-size="12" fill="currentColor" text-anchor="middle">0.30</text>
  <rect x="137" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.069" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.046" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.111" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="236" y="308" font-size="12" fill="currentColor" text-anchor="middle">0.20</text>
  <rect x="257" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.102" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="285" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.058" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="377" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="285" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.079" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.029" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.034" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.120" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="236" y="348" font-size="12" fill="currentColor" text-anchor="middle">0.22</text>
  <rect x="257" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.123" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="276" y="348" font-size="12" fill="currentColor" text-anchor="middle">0.22</text>
  <rect x="297" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.074" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="325" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.092" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="417" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="325" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.074" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.059" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.024" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.043" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.097" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.091" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.097" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="365" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.064" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="457" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="365" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.084" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.034" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.022" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.053" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.053" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.029" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.059" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.183" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <text x="396" y="428" font-size="12" fill="currentColor" text-anchor="middle">0.33</text>
  <rect x="417" y="405" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.034" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="405" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="497" y="405" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="405" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.038" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.037" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.019" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.036" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.034" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.078" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.054" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.089" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.106" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="445" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.059" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="497" y="445" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="537" y="445" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.019" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.034" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.029" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.041" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.045" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.080" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.050" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.105" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.095" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.018" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="497" y="485" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.035" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="537" y="485" width="38" height="38" fill="none" stroke="currentColor" stroke-width="0.8" stroke-dasharray="2 3" opacity="0.35"/>
  <rect x="97" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.029" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="137" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.037" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="177" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.014" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="217" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.022" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="257" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.028" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="297" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.061" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="337" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.010" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="377" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.071" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="417" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.098" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="457" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.034" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="497" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.095" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
  <rect x="537" y="525" width="38" height="38" fill="var(--accent-color)" fill-opacity="0.050" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.35"/>
</svg>
<figcaption>1층 2번 헤드. 세로는 보는 쪽, 가로는 보이는 쪽 토큰이다. 0.20 이상만 숫자를 적었다.</figcaption>
</figure>

학습 전에는 볼 수 있는 토큰에 거의 고르게 나뉘어 있었습니다. 학습 후에는 한쪽으로 쏠립니다. 이 헤드는 "션"에서 "텐"을 0.70, "은"에서 "션"을 0.47로 봅니다. 바로 앞 토큰을 보는 경향입니다. 문장 뒤쪽으로 가면 이 경향은 약해집니다. 문장 하나와 헤드 하나를 본 것이라 "이 헤드의 역할"이라고 단정할 수는 없습니다.

## 실패와 막힌 곳

**헤드 수를 잘못 적어도 오류 없이 불러와집니다.** 체크포인트를 일부러 틀린 설정으로 읽어 봤습니다. 층 수, 컨텍스트, 어휘 크기가 다르면 PyTorch가 모양이 맞지 않는다며 멈춥니다. 헤드 수는 다릅니다. `qkv` 행렬의 모양은 헤드 수와 관계없이 192 × 576입니다. 192차원을 몇 조각으로 나눌지만 달라집니다. 그래서 조용히 읽히고 손실만 나빠집니다.

| 불러올 때 헤드 수 | 검증 손실 |
| --- | --- |
| 4 (저장할 때와 같음) | 4.651 |
| 1 | 5.546 |
| 2 | 5.100 |
| 8 | 4.738 |

8개로 읽으면 손실이 4.651에서 4.738로 조금만 나빠집니다. 생성된 글만 보고는 알아채기 어려운 차이입니다. 모델 설정을 가중치와 같은 파일에 넣은 이유입니다.

**다른 토크나이저로 풀면 글이 망가집니다.** 같은 출력 토큰을 어휘 2,048짜리 토크나이저로 풀면 이렇게 됩니다.

```text
원래:  Linux 커널을 처음부터 관리하고, 확장 빌드로 코드를 쓰기와 함께 관리하라는 부담이 함께 넘어가는 장비 논쟁이기도 했
다른 토크나이저:  Lin<|end|><|end|>을<|end|> 관리하고, 확장<|end|>로 코드를<|end|>와 함께 관리하라는 부<|end|>이 함께 넘어가는 장비<|end|><|end|><|end|>
```

작은 토크나이저에 없는 번호는 `<|end|>`로 바꿔서 풀었습니다. 앞쪽 병합 규칙이 같아서 나머지 토큰은 맞게 읽힙니다. 일부만 깨지기 때문에 모델이 덜 배운 것으로 오해하기 쉽습니다.

**이어서 학습하면 평가 기록이 두 번 들어갔습니다.** 멈춘 스텝에서 평가를 마치고 저장했는데, 다시 시작하면 같은 스텝을 또 평가했습니다. 가중치에는 영향이 없지만 손실 그래프에 같은 점이 두 번 찍힙니다. 이미 기록이 있으면 건너뛰도록 고치고 테스트를 추가했습니다. 본 학습은 시간 한도 안에 끝나서 이어 하기를 쓰지 않았습니다.

## 결정과 근거

| 결정 | 근거 | 버린 대안 |
| --- | --- | --- |
| 4층, 4헤드, 192차원, 컨텍스트 128 | 20분 안팎에 데이터를 27번 읽는 분량을 학습함 | 6층 384차원(20분에 약 2,900스텝), 컨텍스트 256(스텝당 시간 2.3배) |
| CPU 8스레드 | 이 모델에서 4스레드보다 스텝이 17% 짧음 | 4스레드 |
| 토크나이저를 체크포인트에 포함 | 토큰 번호의 뜻이 병합 규칙에 달려 있음 | 파일 따로 두기 |
| 평가 창을 고정 | 매번 같은 문제로 재야 스텝 사이를 비교할 수 있음 | 매번 무작위로 뽑기 |

## 내 코드로 설명하기

**학습은 어텐션의 숫자를 어떻게 바꾸나요?** `train_step`에서 `loss.backward()`가 모든 가중치의 기울기를 구합니다. 어텐션 가중치 자체는 저장된 값이 아닙니다. 입력이 들어올 때마다 쿼리와 키로 계산합니다. 학습이 바꾸는 것은 쿼리와 키를 만드는 행렬 `qkv`입니다. 다음 토큰을 맞히는 데 도움이 되는 앞 토큰의 점수가 커지는 쪽으로 이 행렬이 움직입니다.

**같은 시드면 왜 같은 글이 나오나요?** `generate`에서 무작위는 `temperature_picker`의 난수 생성기 하나뿐입니다. 가중치와 토크나이저가 같으면 로짓이 같고, 난수의 순서가 같으면 뽑히는 토큰도 같습니다. 셋 중 하나라도 다르면 그 뒤의 모든 토큰이 달라질 수 있습니다.

이 글에서는 학습 손실만 봤습니다. 모델이 배운 것인지 외운 것인지는 아직 모릅니다. 다음 단계에서 검증 손실을 함께 봅니다.

### 다음 학습 (Next Learning)

- [7단계: 학습 손실과 검증 손실 비교](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html)
- [5단계: PyTorch로 미니 GPT 만들기](/2026/12/29/mini-gpt-stage-5-model.html)
- [Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)
- [CS336 2강: PyTorch와 자원 회계](/2026/06/26/cs336-lecture-2-pytorch-resource-accounting.html)
- [CS336 10강: 추론](/2026/06/26/cs336-lecture-10-inference.html)
