---
layout: post
title: "AltRA-Test: 공유 annotator 없이도 LLM 심사위원이 사람을 대체해도 되는지 검증하기"
date: 2026-11-22
categories: [Articles, AI-Engineering]
tags: [articles, paper, llm-as-a-judge, evaluation, annotation, statistics]
published: true
excerpt: "arXiv 논문 'AltRA-Test'(Omar et al., 2026)를 분석한다. 항목마다 annotator 구성이 달라도 적용 가능한 통계 검정으로, LLM이 사람 annotator를 대체해도 되는지 판단하는 방법을 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="사람 심사위원 세 명 사이 한 자리에 LLM 심사위원이 앉아 있고, 아래의 저울이 합의도를 재는 장면" viewBox="0 0 640 300" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
    <rect x="40" y="150" width="560" height="14" rx="3" fill="var(--bg-panel)"/>
    <g>
      <circle cx="130" cy="80" r="26"/>
      <path d="M96 150 v-26 a34 34 0 0 1 68 0 v26"/>
    </g>
    <g>
      <circle cx="240" cy="80" r="26"/>
      <path d="M206 150 v-26 a34 34 0 0 1 68 0 v26"/>
    </g>
    <g>
      <circle cx="350" cy="80" r="26"/>
      <path d="M316 150 v-26 a34 34 0 0 1 68 0 v26"/>
    </g>
    <g stroke="var(--accent-color)">
      <rect x="454" y="54" width="52" height="46" rx="6" fill="var(--bg-panel)"/>
      <circle cx="470" cy="76" r="5"/>
      <circle cx="490" cy="76" r="5"/>
      <path d="M472 90 h16"/>
      <path d="M480 54 v-12"/>
      <circle cx="480" cy="38" r="4"/>
      <path d="M446 150 v-24 a34 34 0 0 1 68 0 v24"/>
    </g>
    <text x="480" y="186" text-anchor="middle" font-size="14" fill="currentColor" stroke="none" font-family="Pretendard, sans-serif">LLM</text>
    <g>
      <path d="M320 200 v62"/>
      <path d="M280 268 h80"/>
      <path d="M220 214 h200"/>
      <path d="M220 214 l-26 40 h52 z" fill="var(--bg-panel)"/>
      <path d="M420 214 l-26 40 h52 z" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    </g>
    <text x="220" y="240" text-anchor="middle" font-size="13" fill="currentColor" stroke="none" font-family="Pretendard, sans-serif">IAA</text>
    <text x="420" y="240" text-anchor="middle" font-size="13" fill="currentColor" stroke="none" font-family="Pretendard, sans-serif">IAA</text>
  </svg>
  <figcaption>사람 패널의 한 자리를 LLM이 대신 앉았을 때, 합의도(IAA)가 깎이지 않는지를 저울질하는 검정</figcaption>
</figure>

## 원문 정보

> - **제목**: AltRA-Test: An Alternative Annotator Test for LLM Judges Without Shared Annotators
> - **출처**: Nagham Omar, Rotem Dror, Almog Gueta, Avigdor Gal, Roi Reichart, Nitay Calderon — Technion, University of Haifa, Google Research (arXiv `2611.26073`, cs.CL)
> - **발행**: 2026-11-19 (v1) · 논문 전문(본문 6장 + 부록 A~E) 확인 · 코드 [github.com/naghamo/altra-test](https://github.com/naghamo/altra-test)
> - **원문 링크**: <https://arxiv.org/abs/2611.26073>

LLM-as-a-judge를 평가 파이프라인에 넣을 때 "언제 사람을 대체해도 되는가"를 통계적으로 묻는 논문이어서 AI-Engineering에 담는다. 이 글은 arXiv HTML/PDF 전문(본문과 부록 A~E의 수식·시뮬레이션·실데이터 표)을 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

기존 Alt-Test와 STT는 모든 항목을 같은 annotator들이 라벨링했다고 가정해 현실 데이터의 상당수(이 논문이 다룬 20개 데이터셋 중 11개)에 쓸 수 없다. AltRA-Test는 항목 안에서 라벨만 재표집해 annotator 신원이나 공유 패널 가정을 없애고, 사람 라벨 하나를 LLM 라벨로 바꿨을 때 annotator 간 합의도(IAA, Krippendorff's $\alpha$)가 적응형 마진 $\varepsilon = c\frac{k_c}{k}(1-R_h)$ 안에서 통계적으로 열등하지 않은지(non-inferiority)를 검정한다.

## 왜 이 글을 골랐나

LLM 심사위원은 평가 하니스와 데이터 라벨링에서 사실상 기본 도구가 되었다. 그런데 "이 태스크에서 LLM을 믿어도 되는가"는 대개 감이나 다수결 라벨과의 단순 일치율(Accuracy, $F_1$)로 정한다. 문제는 주관적 태스크에서는 사람끼리도 다수결과 불일치하므로, 달성 가능한 상한(ceiling)을 모른 채 일치율 숫자만 봐서는 대체 가능 여부를 판단할 수 없다는 점이다. 대규모 크라우드소싱이나 선호도 수집처럼 항목마다 다른 사람들이 라벨링하거나 annotator ID 자체가 없는 현실 데이터에서도 약 100개 항목으로 쓸 수 있는 검정이 있다는 점이 실무적으로 의미 있다. 위키의 [LLM Eval Harness 프로젝트 커리큘럼](/2026/11/17/llm-eval-harness-project-curriculum.html)과 맞닿아 있다.

### 한눈에 보기

```mermaid
flowchart LR
    A["문제<br/>공유 annotator 가정 불성립<br/>(20개 데이터셋 중 11개)"] --> B["쌍대 부트스트랩 (B회)<br/>N개 항목 복원추출 +<br/>항목당 사람 라벨 k=3개 비복원추출"]
    B --> C["라벨 1개를<br/>LLM 라벨로 무작위 교체"]
    C --> D["IAA(Krippendorff's α) 비교<br/>Δ = R_m - R_h + 적응형 마진 ε"]
    D --> E{"하위 α-분위수<br/>q*_α > 0 인가?"}
    E -->|"예 (non-inferior)"| F["대체 가능 (귀무가설 기각)"]
    E -->|"아니오"| G["대체 근거 부족"]
```

## 핵심 내용

### 문제 설정: 왜 다수결 일치율과 기존 검정으로는 부족한가

정답(ground truth)이 없는 응답 품질·선호도·안전성 평가에서는 사람 판단이 곧 기준이며, 데이터 품질은 annotator 간 합의도(IAA)로 잰다. LLM을 judge·annotator로 쓸 때 흔히 다수결 라벨과의 정확도나 $F_1$을 보지만, 내재적 불일치가 있는 태스크에서는 사람 개인도 다수결과 100% 일치하지 않으므로 어떤 점수가 "충분히 좋은지" 통계적 기준을 세울 수 없다.

이를 통계 검정으로 정식화한 기존 연구가 두 가지 있다.
- **Alt-Test**(Calderon et al., 2025b): 각 annotator를 한 명씩 빼고(leave-one-annotator-out), LLM이 나머지 사람들과 맺는 합의가 제외된 사람보다 마진 $\varepsilon$ 안에서 열등하지 않은지 paired $t$-test로 본다(절반 이상에게 이기면 통과, $\omega \ge 0.5$).
- **Statistical Turing Test (STT)**(He et al., 2025a): 사람 패널에서 한 명의 전체 라벨을 LLM으로 바꾼 뒤 TOST(Two One-Sided Tests)로 동등성(equivalence)을 검정한다.

두 방법 모두 **동일한 annotator 집합이 평가셋의 모든 항목을 라벨링했다**는 조밀한(dense) 구조를 요구한다(STT는 같은 항목을 라벨링한 두 개의 분리된 인간 그룹과 항목당 최소 4개 라벨까지 요구). 그러나 크라우드소싱에서 작업자가 몇 개만 하고 떠나거나, 긴 문서 사실성 검증처럼 한 사람이 소수만 처리하거나, 데이터셋이 아예 annotator ID를 공개하지 않는 경우 이 가정은 깨진다. 실제로 논문이 수집한 **20개 실세계 데이터셋 중 11개**에서 기존 검정을 그대로 적용할 수 없었다(4개만 전원 동일 annotator, 9개는 항목마다 annotator 변동, 7개는 annotator ID 자체가 없음).

### 방법: AltRA-Test의 수식과 알고리즘

항목 $x_i$($i=1,\dots,N$)마다 $M_i \ge k$($k \ge 3$)개의 사람 라벨 집합 $H_i$와 단일 LLM 라벨 $f(x_i)$가 주어졌을 때, AltRA-Test(Alternative Annotator Test with Resampled Annotations)는 annotator 신원을 전혀 쓰지 않고 다음 쌍대 백분위수 부트스트랩(paired percentile bootstrap)을 $b=1,\dots,B$회 반복한다.

1. **항목 및 라벨 표집**: $N$개 항목을 복원추출($\tilde{x}_1^{(b)}, \dots, \tilde{x}_N^{(b)}$)하고, 각 항목의 사람 라벨 풀에서 $k$개를 비복원추출해 전원 사람 패널 $\mathbf{y}_{j,h}^{(b)}$를 만든다.
2. **한 자리 교체**: $\mathbf{y}_{j,h}^{(b)}$에서 무작위로 고른 라벨 하나를 $f(\tilde{x}_j^{(b)})$로 바꿔 혼합 패널 $\mathbf{y}_{j,m}^{(b)}$를 만든다. 이를 $N \times k$ 행렬 $\mathbf{Y}_h^{(b)}, \mathbf{Y}_m^{(b)}$로 쌓아 합의도(기본값은 명목형·서열형과 결측을 모두 지원하는 **Krippendorff's $\alpha$**)를 계산한다:

$$R_h^{(b)} = R(\mathbf{Y}_h^{(b)}), \qquad R_m^{(b)} = R(\mathbf{Y}_m^{(b)}), \qquad \widehat{\Delta}^{(b)} = R_m^{(b)} - R_h^{(b)}$$

3. **적응형 비열등성 마진(adaptive margin)**: LLM은 비용이 훨씬 싸므로 약간의 합의도 손실은 감수할 수 있다. 고정 마진 대신, 객관적 태스크(사람 합의 높음)에서는 엄격하고 주관적 태스크(사람 불일치 높음)에서는 여유를 두도록 **관측된 사람 불일치율 $1 - R_h^{(b)}$에 비례**해 마진을 정한다. 또한 패널 크기 $k$가 커질수록 한 명을 바꾼 효과 $\Delta_k$가 $O(1/k)$로 줄어들기 때문에(부록 Proposition 1에서 $\Delta_k = \frac{2(D_{o,h}G_{HF} - D_{FH}D_{e,h})}{D_{e,h}^2}\frac{1}{k} + O(k^{-2})$로 증명), 보정 패널 크기 $k_c$를 기준으로 스케일링한다:

$$\varepsilon^{(b)} = c \frac{k_c}{k} \bigl(1 - R_h^{(b)}\bigr), \qquad \widehat{\Delta}_{\mathrm{adj}}^{(b)} = \widehat{\Delta}^{(b)} + \varepsilon^{(b)}$$

기본 보정값 $c = 0.1$($k = k_c = 3$)은 **"사람 간 불일치가 최대 10% 늘어나는 것까지 허용한다"**는 직관적 의미를 갖는다.
4. **기각 규칙과 심사위원 비교 지표**: 귀무가설 $H_0: R_m + \varepsilon \le R_h$($\Delta_{\mathrm{adj}} \le 0$)에 대해, $\{\widehat{\Delta}_{\mathrm{adj}}^{(b)}\}_{b=1}^B$의 경험적 하위 $\alpha$-분위수($\alpha = 0.05$)를 $q_\alpha^*$라 할 때 **$q_\alpha^* > 0$이면 귀무가설을 기각**하고 대체를 지지한다. 이진 통과 여부 외에 여러 LLM 심사위원의 순위를 매길 때는 평균 혼합 패널 합의도 $\overline{R}_m = \frac{1}{B}\sum_{b=1}^B R_m^{(b)}$를 사람 합의도 $\overline{R}_h$와 나란히 보고한다.
5. **이론적 보장(Theorem 1)**: 다변량 델타 방법과 영향 함수(influence function) 전개를 통해, 항목 수 $N \to \infty$, $B_N \to \infty$일 때 $q_\alpha^* \xrightarrow{p} \Delta_{\mathrm{adj}}$로 수렴하며, 부트스트랩 분산 $\tau^2$이 표집 분산 $\sigma^2$ 이상($\tau^2 = \sigma^2 + \mathbb{E}[\operatorname{Var}[\ell(Z,U)\mid Z]] \ge \sigma^2$)이므로 귀무가설 아래 오통과 확률이 점근적으로 $\alpha$ 이하로 통제되고($\limsup_{N\to\infty}\Pr(q_\alpha^* > 0) \le \alpha$), 대립가설($\Delta_{\mathrm{adj}} > 0$) 아래 통과 확률이 1로 수렴하는 **일치 검정(consistent test)**임을 증명한다.
6. **관점 보존을 위한 두 변형(Section 3.2)**: 다수가 공유하는 신호가 아니라 인구통계 그룹별 시각이나 분산을 보존해야 할 때를 위해, 그룹 내부에서만 패널을 뽑아 각각 검정하는 **Group-wise testing**과, 합의도를 너무 높이는(분산을 지우는) LLM도 탈락시키는 양측 동등성 검정 **Eq-AltRA-Test**($H_0: |\Delta| \ge \varepsilon$, $q_\alpha^* > 0$ 및 상위 분위수 $\tilde{q}_{1-\alpha}^* < 0$, 보정 상수 $c=0.125$)를 함께 제안한다.

<figure class="post-figure">
  <svg role="img" aria-label="전원 사람 패널과 한 자리를 LLM으로 바꾼 혼합 패널의 IAA를 비교해 열등하지 않으면 대체를 지지한다는 구조" viewBox="0 0 640 220" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
    <g font-family="Pretendard, sans-serif" font-size="14" fill="currentColor" stroke="none" text-anchor="middle">
      <text x="140" y="28">전원 사람 패널</text>
      <text x="500" y="28">혼합 패널 (한 자리 교체)</text>
      <text x="140" y="170">IAA (사람)</text>
      <text x="500" y="170">IAA (사람 + LLM)</text>
      <text x="320" y="124" font-size="20">≥ ?</text>
      <text x="320" y="204">열등하지 않으면 대체 지지</text>
    </g>
    <g>
      <circle cx="70" cy="70" r="16"/><circle cx="125" cy="70" r="16"/><circle cx="180" cy="70" r="16"/><circle cx="235" cy="70" r="16"/>
    </g>
    <g>
      <circle cx="430" cy="70" r="16"/><circle cx="485" cy="70" r="16"/><circle cx="540" cy="70" r="16"/>
      <rect x="578" y="54" width="32" height="32" rx="5" stroke="var(--accent-color)" fill="var(--bg-panel)"/>
    </g>
    <path d="M150 96 v36"/><path d="M510 96 v36"/>
    <path d="M250 150 h40"/><path d="M390 150 h-40"/>
    <path d="M295 150 l-8 -6 m8 6 l-8 6"/>
    <rect x="90" y="132" width="100" height="14" rx="3" fill="var(--bg-panel)"/>
    <rect x="450" y="132" width="90" height="14" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
  </svg>
  <figcaption>같은 항목에서 사람 라벨 하나를 LLM으로 바꿔 두 패널의 합의도를 짝지어 비교한다</figcaption>
</figure>

### 실험과 결과: 시뮬레이션과 20개 실세계 데이터셋

#### 1. 잠재 정답을 아는 시뮬레이션 (Section 4)

라벨 수 $L=4$, 항목당 사람 $m=6$명, 패널 크기 $k=k_c=3$, 항목 수 $N=200$, 부트스트랩 $B=500$으로 두고 사람 노이즈 $\eta_h$와 LLM 노이즈 $\eta_f$를 $\{0.1, 0.2, 0.3, 0.4, 0.5\}$ 격자(25개 조건, 인간 합의도 $0.14 \sim 0.87$)에서 변화시켰다.
- **기존 검정 대비 파레토 우위**: 모든 annotator가 전 항목을 라벨링한 조밀한 설정에서, 나쁜 모델($\eta_f > \eta_h$) 통과율을 $\alpha = 0.05$ 이하로 묶는 유효 영역 안에서 AltRA-Test는 모든 오통과율 수준에서 Alt-Test와 STT-Alt보다 좋은 모델($\eta_f < \eta_h$) 통과율이 높다(annotator별로 통계를 쪼개지 않고 풀링하기 때문이며, $N=50, 100$처럼 표본이 작을수록 격차가 더 벌어짐).
- **$c=0.1$ 보정과 필요 항목 수**: $c=0.1$($N=200$)에서 **좋은 모델 통과율 0.98, 나쁜 모델 통과율 약 0.01**(0.05 미만)로 곡선의 무릎(knee)에 위치한다. 항목 수 $N$을 늘리면 좋은 모델 통과율이 **$N=100$에서 0.88, $N=150$에서 0.94, $N=200$에서 0.98**로 오른다.
- **희소(sparse) 어노테이션과 강건성**: 한 사람이 라벨링하는 항목 수 $t$를 200개(전수)에서 **1개(항목 간 공유 annotator 전혀 없음)**까지 줄여도 좋은 모델 통과율 $\ge 0.98$, 나쁜 모델 통과율 $\le 0.02$가 그대로 유지된다. 개인별 라벨 편향이나 인간·LLM 공유 편향 아래서도 나쁜 모델 통과율은 $0.02$로 통제된다(반면 인간에게만 편향이 있을 때 Alt-Test의 나쁜 모델 통과율은 $0.18$로 튄다). 다만 이진 분류($L=2$)는 우연 합의가 높아 $N=200$에서 좋은 모델 통과율이 $0.82$($L \ge 4$는 $\ge 0.98$)로 낮아지므로 더 많은 항목이 필요하다.
- **낮은 인간 합의도 경고**: 인간 IAA가 $0.1$ 초과일 때는 무작위(random) LLM이 한 번도 통과하지 못하지만, $0.05 \sim 0.1$에서는 $6\% \sim 12\%$, $0.05$ 미만에서는 $62\% \sim 92\%$ 통과한다. 따라서 저자들은 **인간 합의도가 최소 $\overline{R}_h \ge 0.2$일 때만 검정을 적용**하라고 권고한다.

#### 2. 실세계 실험: 20개 데이터셋 × 18개 LLM × 5가지 프롬프트 (Section 5)

텍스트 12개(DICES-350, EPIC, MultiPref, ChaosNLI, Persuasion, 10k-Prompts, Scruples, Measuring-Hate-Speech, SummEval, ConvAbuse, CEBaB, Loneliness), 이미지 5개(T2I-DPO, Vibe-Arena, FER+, Flickr8k-Expert, CIFAR-10H), 오디오 2개(TTS-Preference, SOMOS), 비디오 1개(T2V-Preference) 등 **20개 데이터셋**(데이터셋당 $N=300$개 항목, $k=3, B=300, c=0.1$, 인간 합의도 $\overline{R}_h = 0.01 \sim 0.90$)에서 **18개 LLM**(오픈웨이트 11개: Qwen3-8B/14B, Llama-3.2-3B/3.1-8B/3.2-11B-Vision, Gemma-3-4B/12B, Qwen2.5-VL-3B/7B, Qwen2.5-Omni-3B, Qwen2-Audio-7B · 프로프라이어터리 7개: Gemini-3.1 Pro, Gemini-3.7 Flash, Gemini-3.5 Flash-Lite, GPT-5.6 Terra/Luna, GPT-Audio-1.5/Mini)과 **5가지 프롬프트**(Zero-shot, 5-shot, CoT, 세 기법 다수결 Ensemble, 오픈 모델 한정 GEPA 프롬프트 최적화)를 평가했다(모달리티별 지원 모델을 배정해 총 **201개 judge–dataset 쌍**).

| 평가 설정 / 항목 | 주요 수치 및 결과 |
|---|---|
| **전체 통과율 (201개 쌍)** | 기본 CoT 설정에서 **71 / 201 (35.3%)** 통과 · 각 모델의 최적 프롬프트 선택 시 **95 / 201 (47.3%)** 통과 |
| **프롬프트 기법별 통과율** | **Ensemble 41.3% (83/201)** > Zero-shot 37.3% > Few-shot 35.3% = CoT 35.3% (오픈 모델에서 GEPA는 18.8%로 CoT 19.8%보다 낮음) |
| **모델별 통과율 (최적 프롬프트)** | **Gemini-3.1-Pro 16/20 (80%)**, Gemini-3.7-Flash · 3.5-Flash-Lite 각 **14/20 (70%)**, GPT-5.6-Luna **9/17 (52.9%)**, GPT-5.6-Terra **8/17 (47.1%)**, 오픈 모델 최고 **Gemma-3-12B 8/17 (47.1%)** |
| **태스크 의존성** | 식당 별점 **CEBaB**($\overline{R}_h=0.72$)는 전 모델 통과 · 반면 **Persuasion**($0.31$), **Measuring-Hate-Speech**($0.53$), **Flickr8k-Expert**($0.87$), **Loneliness**($0.90$)는 통과 모델 **0개** |
| **통과 시 합의도 변화 (CoT 71건)** | **49건**은 $\overline{R}_m > \overline{R}_h$(오히려 인간 패널보다 합의도 상승), **59건**은 $\overline{R}_m \ge \overline{R}_h$, **12건**은 $\overline{R}_m < \overline{R}_h$이나 마진 내 통과 (반대로 $\overline{R}_m \ge \overline{R}_h$인데도 불확실성 때문에 탈락한 경우가 4건) |
| **실제 정답 검증 (CIFAR-10H)** | 인간 평균 정확도 **0.94** 기준, 인간 이상 정확도를 낸 9개 모델·프롬프트 조합 중 **8개 통과**, 인간보다 부정확한 36개 조합은 **0개 통과** (45개 중 44개 판정 일치) |
| **최소 필요 항목 수 (min $N$)** | $N=300$에서 통과한 설정들이 처음 통과하는 최소 항목 수는 모델별 **중앙값 111개, 평균 115개**(Qwen2.5-VL-3B의 225개를 제외하면 모두 **70~150개** 사이) |
| **인구통계 그룹별 검정 (DICES-350)** | 전체 풀에서는 Gemma-3-12B, Gemini-3.1-Pro, GPT-5.6-Terra, GPT-5.6-Luna 4개가 통과하나, 성별·연령·인종·학력 **13개 그룹 모두 통과**를 요구하면 **Gemma-3-12B 1개만 통과**(나머지 셋은 Latinx 그룹 등에서 탈락) |

## 분석과 인사이트

(아래는 필자의 해석이다.)

- **"대체 가능"은 모델의 고정 등급이 아니라 태스크와의 궁합이다.** 최적 프롬프트를 써도 절반 남짓(47.3%)만 통과하고, 인간 합의도가 0.90으로 매우 높은 Loneliness나 0.87인 Flickr8k-Expert에서 프론티어 모델이 전멸한 반면 0.72인 CEBaB에서는 소형 오픈 모델까지 전원 통과했다. 범용 리더보드 점수나 단일 judge 일치율만 믿고 평가 파이프라인에 투입하면 위험하다는 뜻이다.
- **non-inferiority + 적응형 마진 프레이밍이 실무 의사결정과 정확히 맞물린다.** 동등성 검정(STT)은 LLM이 사람보다 일관성이 높아 합의도를 올려도($\overline{R}_m > \overline{R}_h$) "사람과 다르다"며 기각해 버린다(실제로 CoT 통과 사례 71건 중 49건이 합의도를 높였다). 또한 $\overline{R}_m \ge \overline{R}_h$인데도 분산이 커서 기각된 4건과, $\overline{R}_m < \overline{R}_h$이지만 10% 불일치 증가 마진 안에서 통과한 12건은 왜 단순 평균 비교 대신 부트스트랩 분위수 검정이 필요한지를 잘 보여 준다.
- **프롬프트 엔지니어링보다 단순 앙상블이 낫다.** 비싼 프롬프트 최적화(GEPA)나 긴 추론(CoT)보다 Zero-shot·Few-shot·CoT 세 프롬프트의 다수결(Ensemble, 41.3%)이 가장 안정적으로 통과율을 높였다.
- **한계와 주의점 세 가지.** 첫째, 인간 합의도가 너무 낮으면($\overline{R}_h < 0.2$) 마진이 넓어져 노이즈에 가까운 모델도 통과할 수 있으므로(오디오·비디오 선호도 데이터셋들의 $\overline{R}_h = 0.01 \sim 0.05$가 그 예), 검정 통과가 곧 "라벨이 유용하다"는 뜻은 아니다. 둘째, 사람과 LLM이 공유하는 체계적 편향은 합의도만으로 걸러내지 못한다. 셋째, DICES-350 실험이 보여 주듯 전체 풀 통과가 소수자 그룹(Latinx 등)의 시각 보존을 보장하지 않으므로, 안전성·공정성 태스크에서는 반드시 Group-wise 변형을 함께 돌려야 한다.

## 적용 포인트

- **사전 게이트($\overline{R}_h \ge 0.2$) 먼저 확인**: LLM judge를 검증하기 전에 사람 라벨들의 Krippendorff's $\alpha$가 최소 0.2 이상인지 확인한다. 0.2 미만이면 LLM 대체가 아니라 어노테이션 가이드라인부터 고쳐야 한다.
- **약 100~150개 항목 × 항목당 3개 이상 사람 라벨로 파일럿 검정**: 공유 annotator나 작업자 ID가 없어도 되므로, 기존 크라우드소싱 로그에서 항목당 라벨 3개 이상인 샘플 100~150개(이진 분류라면 200개 이상 권장)를 뽑아 $k=3, c=0.1, B=300$으로 AltRA-Test를 돌린다.
- **단일 프롬프트 대신 3-프롬프트 다수결(Ensemble) 우선 시도**: Zero-shot, 5-shot, CoT 세 가지 출력의 다수결로 LLM 라벨을 만들면 통과 가능성이 가장 높다.
- **모델 선택에는 $\overline{R}_m$을, 채택 결정에는 $q_\alpha^* > 0$을 사용**: 여러 후보 judge 중 무엇이 나은지는 평균 혼합 합의도 $\overline{R}_m$으로 비교하되, 실제 사람 대체 여부는 하위 5% 분위수 $q_{0.05}^* > 0$ 통과로 결정한다.
- **민감 도메인에서는 Group-wise 검정 병행**: 안전성·혐오 발언·선호도처럼 집단별 시각차가 중요한 태스크에서는 인구통계 그룹별로 $q_\alpha^* > 0$을 따로 확인한다.

## 마무리

AltRA-Test는 "LLM이 사람을 대체해도 되는가"라는 질문을 공유 annotator 가정 없이, 항목 내 라벨 재표집 부트스트랩과 적응형 비열등성 검정으로 풀어낸 실용적인 통계 도구다. 20개 데이터셋과 18개 모델에 걸친 대규모 실험이 남기는 메시지는 명확하다 — LLM 심사위원은 절반쯤의 설정에서만 사람을 대체할 수 있고 그 성패는 태스크가 좌우하므로, 가정하지 말고 태스크마다 약 100개 항목으로 직접 검정하라는 것이다.

### 더 읽어보기

- [원문 — AltRA-Test (arXiv)](https://arxiv.org/abs/2611.26073)
- [LLM Eval Harness 프로젝트 커리큘럼](/2026/11/17/llm-eval-harness-project-curriculum.html) — 평가 하니스 설계 맥락
- [FrontierHarness Eval v1.1](/2026/11/19/frontierharness-eval-v1-1-best-harness-per-model.html) — 평가 설정에 따라 결과가 달라지는 사례
