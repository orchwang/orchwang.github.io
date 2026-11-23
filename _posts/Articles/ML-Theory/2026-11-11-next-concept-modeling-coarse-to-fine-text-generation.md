---
layout: post
title: "토큰 대신 '개념'부터 그린다: Next-Concept Modeling(NCM) — 거친 것에서 세밀한 것으로, 확산 언어 모델보다 10~31배 빠른 병렬 텍스트 생성"
date: 2026-11-11
categories: [Articles, ML-Theory]
tags: [articles, paper, llm, language-modeling, inference, diffusion-language-model, vector-quantization, coarse-to-fine]
published: true
excerpt: "Stanford HazyResearch·Together AI 연구진(Hermann Kumbong·Ishan S. Khare 외, Christopher Ré 등 공동 시니어 저자)의 arXiv 논문(2610.14162) 'Next-Concept Modeling: Fast, Parallel Coarse-to-Fine Text Generation'을 분석·정리한다. 텍스트를 다단계 잔차 VQ 코드의 위계로 압축한 뒤 거친 레벨부터 한 레벨씩 병렬로 생성하는 NCM이, 확산 언어 모델의 '스텝 수 · 스텝당 비용 · 학습 토큰'이라는 세 가지 비용을 어떻게 동시에 줄이는지 살펴본다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="Next-Concept Modeling의 거친 것에서 세밀한 것으로 가는 생성 위계. 레벨 1은 코드 2칸뿐인 거친 개념, 레벨 2는 4칸의 윤곽, 레벨 k는 8칸으로 세부를 채우고, 마지막 레벨 K는 토큰 L개 길이까지 늘어난다. 레벨 하나를 한 스텝에, 레벨 안의 코드는 병렬로 생성하며, 마지막 누적 복원을 Decoder가 텍스트로 되돌린다. 스텝 수는 AR이 L, 확산이 T, NCM이 K(8~32)다." viewBox="0 0 320 304" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>NCM — 거친 개념에서 세밀한 토큰으로</title>
  <defs>
    <marker id="ncm-hd-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="26" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">거친 것 → 세밀한 것</text>
  <text x="160" y="46" text-anchor="middle" font-size="12" fill="var(--text-light)">레벨 하나 = 한 스텝 · 레벨 안은 병렬</text>
  <text x="14" y="74" font-size="12" font-weight="700" fill="currentColor">레벨 1</text>
  <text x="14" y="89" font-size="12" fill="var(--text-light)">거친 개념</text>
  <rect x="110" y="62" width="95" height="28" fill="var(--accent-color)" stroke="currentColor" stroke-width="1"/>
  <rect x="205" y="62" width="95" height="28" fill="var(--accent-color)" stroke="currentColor" stroke-width="1"/>
  <text x="14" y="118" font-size="12" font-weight="700" fill="currentColor">레벨 2</text>
  <text x="14" y="133" font-size="12" fill="var(--text-light)">윤곽</text>
  <rect x="110" y="106" width="47.5" height="28" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1"/>
  <rect x="157.5" y="106" width="47.5" height="28" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1"/>
  <rect x="205" y="106" width="47.5" height="28" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1"/>
  <rect x="252.5" y="106" width="47.5" height="28" fill="var(--gold-soft)" stroke="currentColor" stroke-width="1"/>
  <text x="14" y="162" font-size="12" font-weight="700" fill="currentColor">레벨 k</text>
  <text x="14" y="177" font-size="12" fill="var(--text-light)">세부 채우기</text>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1">
    <rect x="110" y="150" width="23.75" height="28"/>
    <rect x="133.75" y="150" width="23.75" height="28"/>
    <rect x="157.5" y="150" width="23.75" height="28"/>
    <rect x="181.25" y="150" width="23.75" height="28"/>
    <rect x="205" y="150" width="23.75" height="28"/>
    <rect x="228.75" y="150" width="23.75" height="28"/>
    <rect x="252.5" y="150" width="23.75" height="28"/>
    <rect x="276.25" y="150" width="23.75" height="28"/>
  </g>
  <text x="14" y="206" font-size="12" font-weight="700" fill="currentColor">레벨 K</text>
  <text x="14" y="221" font-size="12" fill="var(--text-light)">토큰 L개</text>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="0.8">
    <rect x="110" y="194" width="11.875" height="28"/>
    <rect x="121.875" y="194" width="11.875" height="28"/>
    <rect x="133.75" y="194" width="11.875" height="28"/>
    <rect x="145.625" y="194" width="11.875" height="28"/>
    <rect x="157.5" y="194" width="11.875" height="28"/>
    <rect x="169.375" y="194" width="11.875" height="28"/>
    <rect x="181.25" y="194" width="11.875" height="28"/>
    <rect x="193.125" y="194" width="11.875" height="28"/>
    <rect x="205" y="194" width="11.875" height="28"/>
    <rect x="216.875" y="194" width="11.875" height="28"/>
    <rect x="228.75" y="194" width="11.875" height="28"/>
    <rect x="240.625" y="194" width="11.875" height="28"/>
    <rect x="252.5" y="194" width="11.875" height="28"/>
    <rect x="264.375" y="194" width="11.875" height="28"/>
    <rect x="276.25" y="194" width="11.875" height="28"/>
    <rect x="288.125" y="194" width="11.875" height="28"/>
  </g>
  <line x1="205" y1="224" x2="205" y2="238" stroke="currentColor" stroke-width="1.5" marker-end="url(#ncm-hd-arrow)"/>
  <rect x="130" y="242" width="150" height="26" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="205" y="260" text-anchor="middle" font-size="12" fill="currentColor">Decoder → 텍스트</text>
  <text x="160" y="292" text-anchor="middle" font-size="12" fill="var(--text-light)">스텝 수 — AR L · 확산 T · NCM K(8~32)</text>
</svg>
<figcaption>NCM은 텍스트를 짧고 거친 코드부터 길고 세밀한 코드까지의 위계로 바꾸고, 레벨 하나를 한 번의 병렬 forward로 생성한다 (칸 수는 개념도).</figcaption>
</figure>

## 원문 정보

> - **제목**: Next-Concept Modeling: Fast, Parallel Coarse-to-Fine Text Generation
> - **저자**: Hermann Kumbong\*, Ishan S. Khare\*, Iddah Mlauzi, Andrew Woen, Charles Ding, E. Kelly Buchanan, Simran Arora†, Azalia Mirhoseini†, Christopher Ré† (Stanford University CS/EE, Simran Arora는 Together AI 소속 · \*공동 1저자, †공동 시니어 저자)
> - **출처**: arXiv preprint `2610.14162` [cs.CL] ([arxiv.org](https://arxiv.org/abs/2610.14162)) · 코드 [github.com/HazyResearch/ncm](https://github.com/HazyResearch/ncm)
> - **발행**: 2026-10-09 (arXiv v1) · 학회/저널 게재 정보 없음(프리프린트) · PDF 40쪽(본문 5장 + 부록 A–J)
> - **원문 링크**: <https://arxiv.org/abs/2610.14162>

"한 번에 한 토큰"도, "매 스텝 전체 시퀀스를 다시 정제"도 아닌 세 번째 생성 순서 — **해상도의 순서** — 를 텍스트에 도입하고, 그것을 확률 모델(ELBO)과 추론 비용 양쪽에서 정당화하는 논문이라 ML-Theory에 담는다. 이 글은 arXiv HTML/PDF 전문(부록 포함)을 읽고 정리했다.

## 한 줄 요약 (TL;DR)

텍스트를 **다단계 잔차 VQ-VAE**로 "짧고 거친 코드 → 길고 세밀한 코드"의 위계로 바꾼 뒤, 트랜스포머가 **레벨 하나를 한 스텝에, 레벨 안의 모든 코드를 병렬로** 생성한다. 스텝 수는 레벨 수 K(8~32)로 고정되고, 초반 레벨은 위치가 몇 개뿐이라 스텝당 비용도 싸다. 그 결과 약 1억 파라미터 규모에서 가장 강한 확산 언어 모델(DLM) 대비 LM1B에서 **더 나은 Gen. PPL로 21배**, XSum에서 **같은 수준의 ROUGE-L로 31배**, OpenWebText에서 **비슷한 품질로 10배** 빠르고, 학습 토큰도 **약 4~5배** 적게 쓴다.

```mermaid
flowchart TB
    AR["NTP · 자기회귀<br/>위치 순서<br/>L 스텝 × 토큰 1개"]
    MD["마스크 확산 · DLM<br/>노이즈 수준 순서<br/>T 스텝 × 위치 L개"]
    NCM["NCM<br/>해상도 순서<br/>K 스텝 × 위치 ℓₖ개"]
    AR -->|"순차성"| MD
    MD -->|"세 가지 비용"| NCM
    NCM --> C1["(i) 스텝 수<br/>K = 8~32로 고정"]
    NCM --> C2["(ii) 스텝당 비용<br/>초반 레벨은 위치 몇 개뿐"]
    NCM --> C3["(iii) 학습 예산<br/>고정된 coarse-to-fine 순서 하나"]
    C1 --> R["DLM 대비 10~31배 빠른 생성<br/>LM1B 21배 · XSum 31배 · OWT 10배"]
    C2 --> R
    C3 --> T["학습 토큰 약 4~5배 절감"]
```

## 왜 이 글을 골랐나

LLM 추론 비용 이야기를 할 때 이 위키는 주로 자기회귀(AR) 모델의 구조를 다뤘다. [CS336 10강 — 추론](/2026/06/26/cs336-lecture-10-inference.html)에서 본 것처럼 AR 생성은 토큰마다 한 번씩 모델을 호출해야 하는 **순차성**과 KV 캐시라는 **메모리 병목**을 안고 있고, [자기회귀 추론의 비용 구조](/2026/09/21/jev-autoregressive-inference-cost-structure.html)에서 정리한 prefill/generation 비대칭도 결국 이 순차성에서 나온다. 같은 강의에서 "트랜스포머 너머"의 후보로 잠깐 언급했던 것이 **확산 언어 모델**이다. 모든 위치를 병렬로 예측하니 빠를 것 같지만, 실제로는 그렇게 간단하지 않다.

이 논문이 흥미로운 것은 DLM의 약점을 정확히 세 가지 비용으로 쪼갠 뒤, **표현(representation)과 생성 순서(schedule)를 함께 바꿔서** 셋을 동시에 공략한다는 점이다. 이미지 생성에서 VAR(next-scale prediction)이 보여 준 "거친 해상도부터 세밀한 해상도로"라는 아이디어를, 자연스러운 다운샘플링이 없는 텍스트에 옮겨 놓았다. 토크나이저 자체를 학습 대상으로 끌어들인다는 점에서는 [From Tokens to Bytes I — H-Net](/2026/10/29/from-tokens-to-bytes-part-1.html)과도 문제의식이 겹친다. 둘 다 "BPE 토큰 한 줄"이 언어 모델링의 유일한 단위일 필요는 없다고 말한다.

## 핵심 내용

### 1. 문제 제기: DLM의 병렬성은 세 가지 비용에 막힌다

DLM은 반복적인 디노이징으로 여러 토큰을 한꺼번에 만들 수 있어서 AR보다 빠를 수 있고, 추론이 주된 연산 워크로드가 되어 가는 지금 이 장점은 더 중요해지고 있다. 원문은 LLaDA처럼 수십억 파라미터로 스케일된 오픈 모델, Mercury·DiffusionGemma처럼 실서비스 중인 시스템, DFlash처럼 AR 모델의 speculative decoding drafter로 쓰이는 사례를 들며 DLM이 연구에서 실무로 넘어오고 있다고 짚는다. 그런데 실제로는 다음 세 가지가 발목을 잡는다.

| 비용 | 원문이 지적하는 문제 |
| --- | --- |
| **(i) 스텝 수** | 토큰을 병렬로 예측해도 디노이징 패스를 여러 번 반복해야 한다. 패스를 줄이면 품질이 빠르게 떨어진다. |
| **(ii) 스텝당 비용** | 매 스텝 전체 시퀀스를 처리한다. 양방향 attention이라 AR식 KV 캐시를 그대로 재사용할 수도 없다. |
| **(iii) 학습 예산** | 데이터를 여러 번 반복해서 봐야 한다. 예컨대 MDLM·DUO는 OpenWebText에서 100만 스텝, 5,000억(500B) 토큰 이상을 학습한다. |

기존 해법은 각각 부분적이다. **증류(distillation)·flow map**으로 few-step 샘플러를 만들 수 있지만, 이미 비싼 모델 위에 학습 단계를 더 얹어야 하고, 증류된 모델은 Gen. PPL이 낮아지는 대신 샘플 다양성(mean unigram entropy)이 줄어드는 경향이 있으며, 무엇보다 **스텝당 비용은 그대로**다. **블록 자기회귀 확산(block diffusion)**은 KV 캐시를 살리지만 블록끼리는 다시 순차 생성이라 병렬성을 내준다.

### 2. 아이디어: "다음 토큰"이 아니라 "다음 해상도"를 예측한다

NCM은 2단계 프레임워크다.

1. **Stage 1 — 다단계 잔차 토크나이저 학습.** multiscale residual VQ-VAE가 길이 L의 텍스트를 K개 레벨의 이산 코드로 인코딩한다. 레벨 k의 코드 수 ℓₖ는 ℓ₁ < ℓ₂ < … < ℓ_K = L로 점점 길어진다. 즉 첫 레벨은 몇 개의 코드로 시퀀스 전체를 거칠게 요약하고, 뒤 레벨일수록 길어지며 세부를 채운다.
2. **Stage 2 — 생성기 학습.** 토크나이저를 얼린 채, 트랜스포머가 **이전 레벨들의 누적 복원(cumulative reconstruction)**을 조건으로 다음 레벨의 코드를 **전부 병렬로** 예측하도록 학습한다. 마지막 레벨까지 생성하면 토크나이저의 디코더가 누적 복원을 토큰으로 되돌린다.

여기서 **"concept"은 위계의 거친 레벨이 담는 정보**를 가리키는 용어다. 문장 임베딩을 예측하는 Large Concept Models나 ConceptLM처럼 별도의 의미 단위를 정의한 것이 아니라, "해상도가 낮은 시퀀스 전체의 요약"이 곧 개념이라는 정의다.

```mermaid
flowchart TB
    subgraph S1["Stage 1 — 다단계 잔차 토크나이저"]
        X["입력 텍스트<br/>길이 L"] --> E["Encoder"]
        E --> Q["레벨별 잔차 VQ 코드<br/>ℓ₁부터 ℓ_K = L까지 점점 길어짐"]
        Q --> D["Decoder"]
        D --> XR["복원 텍스트"]
    end
    subgraph S2["Stage 2 — 생성기 · 토크나이저는 얼림"]
        Z["누적 복원 ẑ(k−1)<br/>ℓₖ개 위치로 리사이즈"] --> TR["Next-Concept Transformer<br/>블록 대각 attention"]
        TR --> CK["레벨 k 코드 전부<br/>한 번의 forward로 병렬 예측"]
        CK --> ADD["누적 복원에 더함"]
        ADD -->|"다음 레벨 k+1"| Z
    end
    Q -.->|"학습 타깃 · 조건"| Z
    ADD -->|"k = K"| OUT["Decoder → 토큰"]
```

### 3. 토크나이저: 잔차 양자화 + 다운샘플 + nested dropout

잔차 양자화(residual quantization)는 한 번 양자화하고 남은 오차를 다음 코드북으로 다시 양자화하는 방식이다(오디오 코덱 SoundStream 등에서 쓰인다). NCM의 레벨 k는 다음 순서로 동작한다.

- 앞 레벨들이 남긴 **잔차를 ℓₖ개 벡터로 다운샘플**한다.
- 각 벡터를 레벨 k 코드북의 **최근접 엔트리 인덱스**로 바꾼다.
- **복원 연산자 Rₖ**가 고른 코드북 벡터를 다시 길이 L짜리 기여분으로 펼쳐 누적 복원에 더하고, 잔차를 갱신한다.

이미지와 달리 텍스트에는 "해상도를 낮춘 버전"이라는 자연스러운 대응물이 없다. 그래서 거친 레벨이 실제로 쓸모 있는 정보를 담도록 강제하는 장치가 **nested dropout**이다. 학습 중 컷오프 k를 무작위로 뽑아 앞 k개 레벨만 남기고 복원 손실과 VQ 손실(commitment·quantization, 둘 다 MSE)을 계산한다. 그러면 앞 레벨이 정보를 뒤 레벨에 떠넘길 수 없다. 이산화 단계는 straight-through estimator로 그래디언트를 통과시킨다.

텍스트에서는 복원 정확도가 결정적이다. 이미지에서는 눈에 안 띄는 오차가 텍스트에서는 의미를 바꾸고, 코드를 깨뜨리고, 스도쿠 해답을 무효로 만든다. 원문이 보고한 전체 위계 기준 정확 토큰 복원율은 다음과 같다.

| 데이터셋 | OWT | LM1B | TinyStories | XSum | WMT14 | Sudoku (Easy/Med/Hard) |
| --- | --- | --- | --- | --- | --- | --- |
| 복원 정확도(%) | 99.99 | 99.86 | 99.98 | 99.79 | 98.79 | 100.00 / 100.00 / 100.00 |
| 코드북 활용률(%) | 83.10 | 89.31 | 90.12 | 86.20 | 61.89 | 80.73 / 83.85 / 80.73 |

부록 G에 따르면 OWT 토크나이저의 남은 약 0.01% 오류는 고유명사(Sydney→Melbourne), 숫자(1957→1956), 발음 기호, 사용자명, 마크업, 단어 경계 같은 곳에서 나온다. 데이터셋별 설정을 보면 K는 OWT(L=1,024)에서 32, LM1B·TinyStories·Sudoku에서 12, XSum에서 8, WMT14에서 11이다.

### 4. 생성기: 레벨당 한 번의 forward, 블록 대각 attention

생성은 K 스텝으로 끝난다(원문 Algorithm 2). 스텝 k마다 누적 복원 ẑ(k−1)을 ℓₖ개 위치로 리사이즈해 hidden width로 사영하고, **한 번의 forward pass로 레벨 k의 모든 코드 분포를 예측**한 뒤 병렬로 샘플링하고, 그 코드를 누적 복원에 더한다. 레벨 안의 코드들은 누적 복원이 주어졌을 때 서로 조건부 독립으로 모델링된다. 학습 때는 K개 레벨을 **한 번의 forward pass**로 모두 예측한다(teacher forcing).

설계의 핵심 디테일은 다음과 같다.

- **블록 대각(block-diagonal) attention.** 비조건부 설정에서 각 레벨의 입력 블록은 자기 블록 안에서만 attention한다. 입력 자체가 이미 앞 레벨들의 요약(누적 복원)이기 때문이다. TinyStories ablation(부록 F.2.1)에서 블록 대각은 Gen. PPL 15.41·5.65초로, block-causal(19.63·7.90초)과 2-레벨 sliding window(17.84·6.83초)보다 품질과 속도 모두 좋았다.
- **조건 오염(conditioning corruption).** 학습 때는 정답 코드를 조건으로 받지만 추론 때는 자기가 생성한 코드를 조건으로 받는다. 레벨 내 코드를 병렬로 뽑으니 여러 오류가 한꺼번에 다음 레벨로 넘어갈 수 있다. 그래서 학습 중 조건 코드 일부를 같은 레벨 코드북의 무작위 코드로 바꾸고(라벨은 정답 유지), 비율은 레벨이 깊어질수록 선형으로 줄인다. 원문 ablation에서 **적당한 오염은 품질을 크게 높이고, 과한 오염은 조건 신호를 약화시켜 다시 나빠진다**.
- **손실 가중.** 레벨 k의 손실을 ℓₖ^(−α)로 가중한다. α=0이면 모든 코드가 같은 가중치(ELBO와 일치), α=1이면 모든 레벨이 같은 가중치다. TinyStories에서 α를 0→1.5로 올리면 거친 레벨의 손실 비중이 19%→63%로 커지지만, Gen. PPL은 α≤1에서 18.9~19.0, α=1.5에서 19.4로 큰 차이가 없었다.
- **조건부 생성.** prefix-LM attention을 쓴다. 프롬프트 토큰은 얼린 VQ-VAE 인코더의 토큰 임베딩 테이블로 임베딩하고, 각 타깃 블록은 프롬프트와 자기 자신을 본다. 사전학습된 T5-small 인코더를 쓰면 XSum ROUGE가 0.10~0.24점 오르지만 파라미터가 35.3M(약 40%) 늘어 채택하지 않았다.

### 5. 이론적 뼈대: 위계형 잠재 변수 모델과 ELBO

부록 A는 NCM을 위계형 잠재 변수 모델로 정식화한다. 토크나이저의 결정적(최근접) 코드 할당을 점질량(point-mass) 변분 분포 q로 쓰면 엔트로피가 0이라, ELBO는 **복원 항(디코더가 토큰을 맞히는 로그 확률) + 생성 항(생성기가 할당된 위계를 맞히는 로그 확률)**으로 깔끔하게 나뉜다. 로그 가능도와의 간극은 정확히 −log p(r\*|x)이며, 사후 분포가 토크나이저의 위계에 확률 1을 줄 때만 bound가 tight해진다. 토크나이저를 얼리면 생성기 파라미터에 의존하는 건 생성 항뿐이므로, 오염 없이 α=0으로 학습하는 생성기 손실은 이 ELBO를 최대화하는 것과 같다. 원문은 조건 오염과 비균일 레벨 가중이 이 목적을 변형한다는 점, nested dropout과 양자화 손실은 bound에 포함되지 않는다는 점도 분명히 밝힌다.

### 6. 실험 결과

모든 데이터셋마다 토크나이저와 생성기를 따로 학습했고, 생성기는 대부분 약 1억(88M~120M) 파라미터, 스도쿠는 25M이다. 평가 프로토콜은 기존 DLM 문헌(MDLM, DUO)을 따랐다.

**비조건부 생성(부록 Table 8, GPT-2-large 기준 Gen. PPL ↓ / unigram entropy H).**

| 데이터셋 | NCM | 비교 대상 | 데이터 자체 |
| --- | --- | --- | --- |
| TinyStories | **NFE 12**, 15.41 / 3.98 | MDLM 17.89, DUO 19.63, FMLM+ 15.43(H 3.90) — 모두 NFE 128 | 9.67 / 3.96 |
| LM1B | **NFE 12**, 93.05 / 4.31 | DUO 97.30, MDLM 115.45 — NFE 128 | 53.51 / 4.31 |
| OpenWebText | **NFE 32**, 83.12 / 5.42 | DUO 77.69, MDLM 105.15, FLM 62.23(H 5.33) — NFE 1,024 · FMLM+ 66.60(H 5.21) — NFE 128 | 14.15 / 5.44 |

원문은 다양성을 함께 봐야 한다고 강조한다. Gen. PPL은 다양성을 희생하면 쉽게 낮아지기 때문에, 데이터와 비슷한 엔트로피를 가진 베이스라인과 비교했다. OWT에서 FLM·FMLM+의 낮은 PPL은 데이터보다 낮은 엔트로피에서 나온 값이라 일부는 다양성 감소를 반영한다는 설명이다. 그래도 **OWT에서 NCM이 PPL로 DUO를 이기지는 못했다**는 점은 표에서 그대로 확인된다(그래서 원문 표현도 "competitive"다). LM1B 결과는 Mistral-7B·Llama-3.1-8B·Gemma-2-9B·Qwen-3-14B로 채점 모델을 바꿔도 NCM 평균 83.24로 가장 낮았다(DUO 92.52).

**조건부 생성(Table 2).**

| 설정 | WMT14 De–En BLEU (NFE) | XSum ROUGE-1/2/L (NFE) |
| --- | --- | --- |
| AR (99M) | 25.2 (64) | 30.5 / 10.2 / 24.4 (64) |
| 가장 강한 비-AR, 가이던스 없음 | E2D2 24.8 (64) | AURORA-LM 34.7 / 12.2 / 26.6 (128) |
| **NCM** | 22.6 (**11**) | **35.0 / 12.8 / 28.0** (**8**) |
| 가이던스 있는 강한 베이스라인 | ELF + CFG 26.4 (128) | AURORA-LM + CFG 36.3 / 13.4 / 28.6 (184) |
| **NCM + MBR** | 25.2 (132) | **37.3 / 14.0 / 29.6** (128) |

XSum에서는 가이던스 없이도 AURORA-LM보다 16배 적은 NFE로 더 높은 ROUGE를 냈다. WMT14에서는 비-AR 중 E2D2에만 뒤졌고(NFE는 5.8배 적음), 가이던스까지 포함하면 ELF + CFG가 더 높다. 번역은 NCM의 확실한 승리라고 보기 어렵다.

**추론(스도쿠, Table 3).** 25M 파라미터 NCM이 **NFE 12**로 Easy/Medium/Hard 99.5 / 96.5 / 86.1%를 풀었다. 가장 강한 베이스라인 FMLM+(NFE 16)는 97.7 / 92.8 / 81.3%, DUO(NFE 128)는 96.3 / 84.7 / 58.4%, AR은 Hard에서 1.0% 이하였다. 원문의 해석은 이렇다. NCM은 **판 전체의 표현을 레벨마다 정제하므로 뒤 레벨이 앞의 부분 해답을 고칠 수 있지만**, AR은 왼쪽부터 토큰을 확정하고 되돌리지 못한다.

### 7. 추론 비용: 스텝 수 × 스텝당 비용

이 논문에서 가장 중요한 절은 4.6절이다. 원문은 **NFE(함수 평가 횟수)만으로는 추론 효율을 다 설명할 수 없다**고 못 박는다. DLM마다 스텝당 비용이 다르고, 많은 DLM은 매 스텝 전체 시퀀스를 처리하며 샘플러 오버헤드까지 있다. NCM은 위계의 거친 레벨에서 아주 적은 위치만 처리하므로 초반 스텝이 싸다.

단일 NVIDIA H100 SXM 80GB에서 배치 크기 16으로 1,024개 시퀀스를 생성하는 end-to-end wall-clock 측정 결과는 다음과 같다.

- **LM1B**: DUO보다 NFE **11배** 적고 **21배** 빠르며 Gen. PPL도 더 낮다.
- **XSum**: AURORA-LM보다 NFE **16배** 적고, 비슷한 ROUGE에서 **31배** 빠르다.
- **OpenWebText**: 가장 강한 DLM과 비슷한 품질에서 **10배** 빠르다(이 값은 Figure 5의 1,024토큰 시퀀스당 샘플링 시간 기준이다).

원문은 이 가속이 **더 적은 NFE와 더 낮은 평균 스텝당 비용, 두 요인 모두에서** 나온다고 정리한다. 서론 기준으로 비조건부 생성은 약 4~11배 적은 NFE, 조건부 생성은 비가이던스 베이스라인 대비 약 6~16배 적은 NFE, 전체적으로 10~31배 빠른 생성이다. 한 가지 단서도 원문에 있다. 체크포인트가 공개되지 않은 일부 조건부 베이스라인은 같은 아키텍처를 무작위 가중치로 띄워 **시간만** 측정했고, 품질 수치는 논문에 보고된 값을 가져왔다.

<figure class="post-figure">
<svg role="img" aria-label="추론 비용을 스텝 수 곱하기 스텝당 처리 위치로 분해한 개념도. 위 패널의 마스크 확산은 T 스텝 내내 매번 위치 L개 전체를 처리해 면적이 대략 T 곱하기 L이다. 아래 패널의 NCM은 K개의 짧은 스텝만 쓰고, 처리 위치 수가 ℓ₁부터 L까지 계단처럼 늘어나 면적이 ℓₖ의 합에 그친다. 점선은 확산의 면적을 비교용으로 겹쳐 그린 것이다. 속도 향상은 NFE 감소와 스텝당 비용 감소 두 요인의 곱이며, 원문 측정값은 확산 언어 모델 대비 LM1B 21배, XSum 31배, OpenWebText 10배다. 막대 개수와 높이는 실제 값이 아니다." viewBox="0 0 320 412" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>추론 비용 = 스텝 수 × 스텝당 처리 위치 (개념도)</title>
  <text x="160" y="24" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">추론 비용 ≈ 스텝 수 × 스텝당 위치</text>
  <text x="160" y="43" text-anchor="middle" font-size="12" fill="var(--text-light)">개념도 · 막대 수와 높이는 실제 값 아님</text>
  <text x="14" y="68" font-size="12" font-weight="700" fill="currentColor">마스크 확산 — T 스텝 × 위치 L개</text>
  <text x="34" y="86" text-anchor="end" font-size="12" fill="var(--text-light)">L</text>
  <line x1="38" y1="76" x2="38" y2="156" stroke="currentColor" stroke-width="1"/>
  <line x1="38" y1="156" x2="302" y2="156" stroke="currentColor" stroke-width="1"/>
  <g fill="var(--accent-color)" opacity="0.8">
    <rect x="41" y="78" width="11" height="78"/><rect x="54" y="78" width="11" height="78"/><rect x="67" y="78" width="11" height="78"/><rect x="80" y="78" width="11" height="78"/>
    <rect x="93" y="78" width="11" height="78"/><rect x="106" y="78" width="11" height="78"/><rect x="119" y="78" width="11" height="78"/><rect x="132" y="78" width="11" height="78"/>
    <rect x="145" y="78" width="11" height="78"/><rect x="158" y="78" width="11" height="78"/><rect x="171" y="78" width="11" height="78"/><rect x="184" y="78" width="11" height="78"/>
    <rect x="197" y="78" width="11" height="78"/><rect x="210" y="78" width="11" height="78"/><rect x="223" y="78" width="11" height="78"/><rect x="236" y="78" width="11" height="78"/>
    <rect x="249" y="78" width="11" height="78"/><rect x="262" y="78" width="11" height="78"/><rect x="275" y="78" width="11" height="78"/><rect x="288" y="78" width="11" height="78"/>
  </g>
  <text x="14" y="176" font-size="12" fill="currentColor">면적 ≈ T × L</text>
  <text x="302" y="176" text-anchor="end" font-size="12" fill="var(--text-light)">스텝 →</text>
  <text x="14" y="206" font-size="12" font-weight="700" fill="currentColor">NCM — K 스텝 × 위치 ℓₖ개</text>
  <text x="34" y="224" text-anchor="end" font-size="12" fill="var(--text-light)">L</text>
  <rect x="41" y="216" width="258" height="78" fill="none" stroke="var(--text-light)" stroke-width="1" stroke-dasharray="4 3"/>
  <line x1="38" y1="214" x2="38" y2="294" stroke="currentColor" stroke-width="1"/>
  <line x1="38" y1="294" x2="302" y2="294" stroke="currentColor" stroke-width="1"/>
  <g fill="currentColor" opacity="0.8">
    <rect x="41" y="290" width="11" height="4"/>
    <rect x="54" y="285" width="11" height="9"/>
    <rect x="67" y="276" width="11" height="18"/>
    <rect x="80" y="262" width="11" height="32"/>
    <rect x="93" y="243" width="11" height="51"/>
    <rect x="106" y="216" width="11" height="78"/>
  </g>
  <text x="128" y="250" font-size="12" fill="var(--text-light)">점선 = 확산의 면적</text>
  <text x="14" y="314" font-size="12" fill="currentColor">면적 ≈ Σℓₖ (ℓₖ ≤ L, K ≪ T)</text>
  <text x="302" y="314" text-anchor="end" font-size="12" fill="var(--text-light)">스텝 →</text>
  <rect x="14" y="330" width="292" height="50" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="351" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">속도 향상</text>
  <text x="160" y="370" text-anchor="middle" font-size="12" fill="currentColor">= NFE 감소 × 스텝당 비용 감소</text>
  <text x="160" y="400" text-anchor="middle" font-size="12" fill="var(--accent-color)" font-weight="700">DLM 대비 LM1B 21배 · XSum 31배 · OWT 10배</text>
</svg>
<figcaption>확산은 매 스텝 전체 시퀀스를 처리하고, NCM은 적은 스텝에 초반 레벨이 짧아 총 처리량이 두 요인의 곱으로 줄어든다 (Σℓₖ 분해는 본문 '분석과 인사이트'의 근사, 도형은 개념도).</figcaption>
</figure>

### 8. 아낀 시간을 품질로 되돌리기: 테스트 타임 스케일링과 모델 스케일링

추론이 싸면 남는 예산을 다른 데 쓸 수 있다. NCM은 후보를 여러 개 만들어 **MBR(minimum Bayes risk) 디코딩**, 즉 다른 후보들과의 평균 유사도가 가장 높은 후보를 고르는 방식에 그 예산을 썼다. 후보 수를 1→256으로 늘리면 XSum ROUGE-1이 총 4.48점 오르며, 오름폭은 단조 증가하지만 점점 줄어든다. 메인 표의 설정(XSum 후보 16개 = NFE 128, WMT14 12개 = NFE 132)은 **베이스라인이 샘플 하나에 쓰는 NFE 예산 안에서 여러 후보를 뽑아 고르는** 구성이다. XSum에서는 같은 추론 시간 기준으로 확산 베이스라인을 넘어섰다. classifier-free guidance(VAR 방식으로 스케일마다 조건/비조건 로짓을 결합, CFG 1스텝을 NFE 2로 셈)는 ROUGE가 w=0.5, BLEU가 w=1.0에서 정점을 찍었고, Table 2 기준으로는 요약보다 번역에서 효과가 컸다(BLEU +1.3 vs ROUGE-L +0.2).

모델 스케일링은 예비 결과다. LM1B에서 같은 토크나이저 위에 97M·317M·725M 생성기를 학습하면, 고정된 학습 토큰 예산에서 Gen. PPL이 개선되고 엔트로피도 유지됐다.

### 9. 학습 비용

LM1B에서 NCM은 **토크나이저와 생성기를 합쳐** 13.36B 토큰 위치(6.80B + 6.55B)를 처리했다. 베이스라인 66B보다 약 **4.9배** 적은데 Gen. PPL은 더 낮다. OWT에서는 127.22B로, MDLM·DUO의 500B 이상보다 약 4배 적다. 원문은 "가능한 설명"으로, 확산 모델은 수많은 생성 순서를 배워야 하지만 NCM은 **고정된 coarse-to-fine 순서** 하나만 배우면 되어 학습이 단순해졌을 수 있다고 조심스럽게 제시한다.

### 10. Ablation: 레벨 수와 레벨 스케줄

- **레벨 수 K**(TinyStories, K ∈ {4, 8, 16, 32}, 코드 오염 없음): K가 늘수록 Gen. PPL이 떨어진다(4→8에서 약 −52%, 8→16에서 약 −32%, 16→32에서 약 −20%). 가장 큰 K에서도 개선이 이어지지만 수확 체감이 뚜렷하다. K는 곧 생성 스텝 수이므로, 이 곡선이 그대로 **품질-지연 트레이드오프**다.
- **레벨 스케줄**(K=12, 1→128 코드): 레벨이 깊어질 때 코드 수를 어떻게 늘리느냐가 품질을 크게 가른다. **quadratic 59.6 · exponential 57.7**이 가장 좋고, linear 88.4, cosine 77.8, 그리고 초반에 코드 수가 빨리 늘어나는 **square-root 196.7 · logarithmic 168.2**가 가장 나빴다. 앞쪽 레벨을 오래 짧게(거칠게) 유지하는 스케줄이 유리했다는 뜻이다.

<figure class="post-figure">
<svg role="img" aria-label="레벨 스케줄 6종 비교. 위 패널은 K=12, 1에서 128 코드로 늘어나는 레벨별 코드 수 곡선의 개념도로, square-root와 logarithmic은 초반에 빨리 차오르고 quadratic과 exponential은 늦게 차오르며 linear와 cosine은 그 사이다. 아래 패널은 원문 ablation의 Gen. PPL 막대로, 낮을수록 좋다. exponential 57.7, quadratic 59.6, cosine 77.8, linear 88.4, logarithmic 168.2, square-root 196.7. 늦게 세밀해지는 스케줄이 가장 좋았다." viewBox="0 0 320 492" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>레벨 스케줄 6종과 Gen. PPL</title>
  <text x="160" y="24" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">레벨 스케줄 6종 (K=12, 1→128 코드)</text>
  <text x="160" y="44" text-anchor="middle" font-size="12" fill="var(--text-light)">레벨별 코드 수 — 곡선 모양은 개념도</text>
  <line x1="50" y1="56" x2="50" y2="200" stroke="currentColor" stroke-width="1"/>
  <line x1="50" y1="200" x2="304" y2="200" stroke="currentColor" stroke-width="1"/>
  <text x="44" y="64" text-anchor="end" font-size="12" fill="var(--text-light)">128</text>
  <text x="44" y="200" text-anchor="end" font-size="12" fill="var(--text-light)">1</text>
  <text x="50" y="217" text-anchor="middle" font-size="12" fill="var(--text-light)">레벨 1</text>
  <text x="300" y="217" text-anchor="middle" font-size="12" fill="var(--text-light)">12</text>
  <g fill="none" stroke-linejoin="round">
    <polyline points="50.0,200.0 72.7,157.8 95.5,140.3 118.2,126.9 140.9,115.6 163.6,105.6 186.4,96.6 209.1,88.3 231.8,80.6 254.5,73.4 277.3,66.5 300.0,60.0" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="5 3"/>
    <polyline points="50.0,200.0 72.7,127.0 95.5,108.2 118.2,96.9 140.9,88.8 163.6,82.5 186.4,77.3 209.1,72.9 231.8,69.1 254.5,65.7 277.3,62.7 300.0,60.0" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="5 3"/>
    <polyline points="50.0,200.0 72.7,187.3 95.5,174.5 118.2,161.8 140.9,149.1 163.6,136.4 186.4,123.6 209.1,110.9 231.8,98.2 254.5,85.5 277.3,72.7 300.0,60.0" stroke="var(--text-light)" stroke-width="1.5"/>
    <polyline points="50.0,200.0 72.7,197.2 95.5,188.9 118.2,175.8 140.9,159.1 163.6,140.0 186.4,120.0 209.1,100.9 231.8,84.2 254.5,71.1 277.3,62.8 300.0,60.0" stroke="var(--text-light)" stroke-width="1.5"/>
    <polyline points="50.0,200.0 72.7,198.8 95.5,195.4 118.2,189.6 140.9,181.5 163.6,171.1 186.4,158.3 209.1,143.3 231.8,126.0 254.5,106.3 277.3,84.3 300.0,60.0" stroke="currentColor" stroke-width="2.5"/>
    <polyline points="50.0,200.0 72.7,199.4 95.5,198.4 118.2,197.0 140.9,194.7 163.6,191.1 186.4,185.6 209.1,176.9 231.8,163.5 254.5,142.7 277.3,110.3 300.0,60.0" stroke="currentColor" stroke-width="2.5"/>
  </g>
  <line x1="20" y1="238" x2="44" y2="238" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="5 3"/>
  <text x="52" y="242" font-size="12" fill="currentColor">sqrt · log — 초반에 빨리 차오름</text>
  <line x1="20" y1="257" x2="44" y2="257" stroke="var(--text-light)" stroke-width="1.5"/>
  <text x="52" y="261" font-size="12" fill="currentColor">linear · cosine</text>
  <line x1="20" y1="276" x2="44" y2="276" stroke="currentColor" stroke-width="2.5"/>
  <text x="52" y="280" font-size="12" fill="currentColor">quadratic · exp — 늦게 차오름</text>
  <text x="14" y="310" font-size="12" font-weight="700" fill="currentColor">Gen. PPL (낮을수록 좋음)</text>
  <g font-size="12" fill="currentColor">
    <text x="14" y="334">exponential</text>
    <text x="14" y="358">quadratic</text>
    <text x="14" y="382">cosine</text>
    <text x="14" y="406">linear</text>
    <text x="14" y="430">logarithmic</text>
    <text x="14" y="454">square-root</text>
  </g>
  <rect x="96" y="322" width="49.9" height="16" fill="currentColor" opacity="0.8"/>
  <rect x="96" y="346" width="51.5" height="16" fill="currentColor" opacity="0.8"/>
  <rect x="96" y="370" width="67.2" height="16" fill="var(--text-light)"/>
  <rect x="96" y="394" width="76.4" height="16" fill="var(--text-light)"/>
  <rect x="96" y="418" width="145.4" height="16" fill="var(--accent-color)" opacity="0.85"/>
  <rect x="96" y="442" width="170" height="16" fill="var(--accent-color)" opacity="0.85"/>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="150" y="334">57.7</text>
    <text x="152" y="358">59.6</text>
    <text x="168" y="382">77.8</text>
    <text x="177" y="406">88.4</text>
    <text x="246" y="430">168.2</text>
    <text x="270" y="454">196.7</text>
  </g>
  <text x="160" y="482" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">늦게 세밀해질수록 좋다 — 3배 넘는 차이</text>
</svg>
<figcaption>앞 레벨을 오래 짧게 유지하는 quadratic·exponential 스케줄이 가장 좋고, 초반에 빨리 세밀해지는 square-root·logarithmic이 가장 나빴다 (PPL은 원문 값, 곡선은 개념도).</figcaption>
</figure>

### 11. 위계는 정말 "개념"을 담는가: probing

부록 H는 TinyStories 12레벨 모델로 거친 레벨이 무엇을 담는지 들여다본다.

- **앞 3레벨을 고정하고 나머지 9레벨을 다시 샘플링**하면, 단어의 42~54%가 바뀌어도 이야기의 뼈대(추위에 떠는 소녀와 움직이는 옷, 하늘의 무언가에 놀란 Tim)가 유지되고 이름·사물·표현만 달라진다.
- **두 이야기의 거친 표현을 섞으면** 두 줄거리의 요소가 결합된 이야기가 나온다.
- **거친 코드 2개만 바꿔도** 등장인물·사물·사건이 바뀌면서 서사의 일부는 보존된다.

본문 Figure 3의 독일어→영어 번역 궤적도 같은 그림을 보여 준다. 1스텝 출력은 "However, it is a important to the the the and the."처럼 뼈대만 있고, 스텝이 진행될수록 "concern", "small and medium-sized enterprises", "vulnerable to hacking and surveillance"가 채워져 11스텝 최종 출력은 BLEU 77.8(해당 문장 1개 기준)에 이른다.

### 12. 한계(원문 부록 I)

- **K와 레벨별 길이 ℓₖ가 고정**이라, 짧은 이어쓰기도 위계 전체를 거쳐야 한다. 입력에 따라 스케줄을 바꾸면 예제 난이도에 맞게 연산을 쓸 수 있을 것이다.
- 토크나이저를 **따로 학습**하므로 표현 학습과 생성 목적이 분리되어 있다. end-to-end 학습이 향후 과제다.
- 주 실험은 약 1억 파라미터, 스케일링 연구도 LM1B에서 725M까지다.
- 생성은 대체로 유창하지만 **거친 레벨 전환 지점에서 가끔 아티팩트**가 보인다.

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다.

**1) 진짜 기여는 "병렬"이 아니라 "순서"를 바꾼 데 있다.** AR은 위치 순서, 마스크 확산은 노이즈 수준 순서(사실상 무작위 위치 순서)로 생성한다. NCM은 **해상도 순서**로 생성한다. 이 축을 바꾸자 세 가지 비용이 함께 내려갔다. 스텝 수는 K로 고정되고, 초반 스텝은 짧은 시퀀스만 다루고, 학습은 하나의 고정된 순서만 배우면 된다. 원문 스스로 학습 효율은 "가능한 설명"이라고 선을 그었지만, 확산이 "모든 마스킹 패턴의 평균"을 배우느라 데이터를 여러 번 돌아야 한다는 해석과 잘 맞는다. 결국 "생성 순서를 무엇으로 정할 것인가"가 효율과 직결되는 설계 변수임을 보여 준 사례다.

**2) 추론 비용을 "스텝 수 × 스텝당 처리 위치"로 분해해서 읽어야 한다.** 원문이 NFE만으로 효율을 말하지 않고 wall-clock을 따로 잰 것은 정직한 선택이다. 거칠게 모델링하면 생성 비용은 대략 Σ(스텝당 처리 위치)에 비례한다. 마스크 확산은 T×L, NCM은 Σₖℓₖ다. ℓₖ ≤ L이고 K ≪ T이니 두 요인이 곱으로 줄어든다. 원문이 각 스케줄의 정확한 ℓₖ 합계를 공개하지는 않았으므로 이 분해는 내 근사다. 다만 ablation에서 **늦게 세밀해지는 스케줄(quadratic·exponential)이 품질도 가장 좋았다**는 점이 흥미롭다. 그런 스케줄은 앞 레벨이 짧게 유지되어 Σℓₖ, 곧 연산량도 작다. 품질과 비용이 같은 방향으로 움직이는 드문 경우다. 블록 대각 attention도 같은 맥락에서 이득이다. 레벨 간 attention이 없으니 스텝 k의 attention 비용은 ℓₖ²에 그치고, KV 캐시 없이도 이전 정보를 누적 복원 하나로 압축해 전달한다. 캐시를 "재사용"하는 대신 **요약을 넘기는** 설계다.

**3) "개념"이라는 이름은 약간 앞서간다.** probing 결과는 거친 레벨이 줄거리 수준의 정보를 담는다는 정성적 증거로는 설득력이 있다. 하지만 이것은 TinyStories처럼 짧고 단순한 이야기에서 본 것이고, 그 "개념"은 사람이 정의한 의미 단위가 아니라 **nested dropout으로 압축된 저해상도 잔차**다. Large Concept Models처럼 문장 단위 의미를 다루는 계열과 같은 선에 놓기보다는, 이미지 VAR의 텍스트 버전에 가깝다고 읽는 편이 정확하다.

**4) 토크나이저가 품질의 천장이다.** 생성기가 아무리 좋아도 출력은 VQ-VAE 디코더를 거친다. OWT 99.99%는 인상적이지만, 남은 오류가 하필 고유명사·숫자·사용자명처럼 **틀리면 안 되는 곳**에 몰려 있다. WMT14 복원율 98.79%와 코드북 활용률 61.89%가 다른 데이터셋보다 낮은 것도 번역 BLEU가 상대적으로 약한 것과 무관하지 않아 보인다(원문이 이 인과를 주장하지는 않는다). 사실성이 중요한 생성(코드, 수치, 엔티티)에 쓰려면 토크나이저 쪽 보강이 먼저일 것이다.

**5) 비교 지형을 정확히 보자.** 원문의 강력한 숫자는 **확산 베이스라인 대비**다. AR과 비교하면 이야기가 다르다. OWT에서 AR 샘플링 Gen. PPL은 35.45(NFE 1,024)로 NCM의 83.12보다 훨씬 낮고, WMT14에서도 AR 25.2 BLEU를 NCM은 MBR(132 NFE)을 써야 따라잡는다. 또한 원문의 wall-clock 비교는 DLM끼리, 그리고 같은 1억 파라미터 규모에서 한 것이며, KV 캐시를 쓰는 최적화된 AR 서빙 스택과의 직접 비교는 아니다. 따라서 "AR보다 X배 빠르다"로 옮겨 말하면 안 된다. 실무 관점에서 가장 현실적인 위치는 [CS336 10강](/2026/06/26/cs336-lecture-10-inference.html)에서 다룬 speculative decoding의 **drafter**나, 스도쿠처럼 **전역 제약을 한꺼번에 만족해야 하는 구조화 출력** 영역일 것이다. 다만 이것은 내 추측이고 원문이 실험한 것은 아니다.

**6) 남는 질문들.** 레벨 간 오류 누적은 조건 오염이라는 휴리스틱으로 다뤘는데, 원문도 모델의 실제 오류에 기반한 오염이 더 나을 수 있다고 인정한다. AR의 exposure bias와 같은 종류의 문제가 "레벨 축"으로 옮겨 온 셈이다. 그리고 고정 길이 L(LM1B 128, OWT 1,024)을 전제하는 구조라, 가변 길이·긴 문맥·채팅형 이어쓰기로 어떻게 확장할지는 열린 문제다. 부록 I의 "짧은 이어쓰기도 위계 전체를 거친다"는 한계가 바로 이 지점을 가리킨다.

## 적용 포인트

- **생성 모델의 추론 효율을 비교할 때 NFE만 보지 말자.** "스텝 수 × 스텝당 처리량"으로 분해하고, 같은 하드웨어·배치에서 wall-clock을 재야 한다. 이 논문의 21×·31×도 두 요인의 곱이다.
- **Gen. PPL은 반드시 엔트로피와 함께 읽자.** 다양성을 줄이면 PPL은 얼마든지 내려간다. 증류된 few-step 모델이나 낮은 온도 샘플링 결과를 평가할 때 특히 중요하다.
- **"아낀 추론 예산을 품질로 되돌리는" 패턴을 기억하자.** 생성이 싸지면 MBR·best-of-N·검증기 선택으로 같은 시간 안에서 품질을 끌어올릴 수 있다. 빠른 생성기는 그 자체보다 테스트 타임 스케일링의 재료로서 가치가 크다.
- **coarse-to-fine 구조에서는 스케줄이 하이퍼파라미터 이상이다.** 레벨 수(=지연)와 레벨별 길이 곡선이 품질을 3배 넘게 가른다(57.7 vs 196.7). 비슷한 위계형 생성기를 실험한다면 "늦게 세밀해지는" 스케줄부터 시도해 보자.
- **양자화 기반 토크나이저를 도입하면 정확 복원율과 오류 유형을 먼저 측정하자.** 평균 정확도보다 고유명사·숫자 같은 고위험 토큰에서의 오류가 실제 사용성을 좌우한다.
- **레벨/블록 단위 병렬 생성기를 학습시킨다면 조건 오염(corruption) 비율을 꼭 스윕하자.** 너무 적어도, 너무 많아도 품질이 무너진다.

## 마무리

NCM은 텍스트 생성의 순서를 "왼쪽에서 오른쪽"도, "노이즈에서 깨끗함"도 아닌 **"거친 것에서 세밀한 것"**으로 바꾸자는 제안이다. 다단계 잔차 VQ-VAE로 그 순서를 학습 가능한 표현으로 만들고, 레벨당 한 번의 병렬 forward로 생성하니 확산 언어 모델의 스텝 수, 스텝당 비용, 학습 토큰이 함께 줄었다. 약 1억 파라미터 규모, 확산 베이스라인 중심의 비교, 고정 길이 전제, 토크나이저가 정하는 품질 천장이라는 단서는 분명하다. 그래도 "추론이 주된 워크로드가 된 시대에 생성 순서 자체를 효율의 설계 변수로 다루라"는 메시지는 모델 아키텍처를 보는 시야를 한 단계 넓혀 준다.

### 더 읽어보기

- [원문 — Next-Concept Modeling: Fast, Parallel Coarse-to-Fine Text Generation (arXiv:2610.14162)](https://arxiv.org/abs/2610.14162)
- [원문 HTML 전문 (arXiv)](https://arxiv.org/html/2610.14162)
- [공식 코드 — HazyResearch/ncm (GitHub)](https://github.com/HazyResearch/ncm)
- [CS336 10강 — 추론(Inference): KV 캐시와 메모리 한계의 게임](/2026/06/26/cs336-lecture-10-inference.html) — AR 추론이 왜 메모리 한계인지, 그리고 diffusion·speculative decoding이 어디에 놓이는지에 대한 배경
- [자기회귀 추론의 비용 구조 — prefill vs generation](/2026/09/21/jev-autoregressive-inference-cost-structure.html) — NCM이 피해 가려는 "토큰당 한 스텝" 비용 구조의 정리
- [토크나이저를 모델 안으로: From Tokens to Bytes I — H-Net 스케일링 분석](/2026/10/29/from-tokens-to-bytes-part-1.html) — 원문이 관련 연구로 인용한 H-Net, 학습된 위계형 표현이라는 같은 문제의식
- [CS336 1강 — 개요와 토크나이제이션](/2026/06/26/cs336-lecture-1-overview-and-tokenization.html) — BPE 토큰이라는 기본 단위에서 출발해 NCM의 "코드 위계"를 비교해 보기 좋다
- [The Principles of Deep Learning Theory](/2026/06/25/principles-of-deep-learning-theory.html) — 같은 ML-Theory 카테고리의 이론 글
