---
layout: post
title: "OpenAI는 비용 통제 모드에 들어갔는가: Astra 6.2와 Sol 6.2의 토큰 축소 분석 (Michael Mayer)"
date: 2026-12-01
categories: [Articles, AI-Industry]
tags: [articles, openai, astra, sol, cost-control, reasoning-tokens, output-tokens, agent-duel, benchmark]
published: true
excerpt: "Michael Mayer(micjm)의 블로그 글 'OpenAI may be in cost control mode'를 분석한다. OpenCode 기반 실무 대결 시스템 Agent Duel의 데이터와 SVG 차트를 바탕으로, 혹평받은 Astra 6.2와 Sol 6.2가 전작 대비 태스크당 추론 토큰과 출력 토큰을 통계적으로 유의미하게 줄여 '과소 사고 이상치(underthinking outliers)'가 되었음을 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="왼쪽에는 Sol 6.1에서 Sol 6.2로 가며 비용 비율(0.81배에서 0.50배)과 Elo 점수(980에서 895)가 함께 급락하는 그래프가, 오른쪽에는 Astra 6에서 Astra 6.2로 가며 비용 비율(5.76배에서 3.65배)이 크게 줄어드는 그래프가 나란히 그려진 도표" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>Sol 6.1→6.2 및 Astra 6→6.2의 상대 비용과 Agent Duel Elo 변화</title>
    <rect x="20" y="20" width="290" height="240" rx="6" fill="var(--bg-panel)"/>
    <text x="165" y="44" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor" stroke="none">Sol 6.1 → Sol 6.2 (비용 축소 + Elo 급락)</text>
    <line x1="64" y1="60" x2="64" y2="210" stroke="currentColor" stroke-width="1.5"/>
    <line x1="64" y1="210" x2="286" y2="210" stroke="currentColor" stroke-width="1.5"/>
    <text x="56" y="76" text-anchor="end" font-size="11" fill="currentColor" stroke="none">1000</text>
    <text x="56" y="136" text-anchor="end" font-size="11" fill="currentColor" stroke="none">950</text>
    <text x="56" y="196" text-anchor="end" font-size="11" fill="currentColor" stroke="none">900</text>
    <text x="64" y="228" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">0×</text>
    <text x="175" y="228" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">0.5×</text>
    <text x="286" y="228" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">1.0×</text>
    <circle cx="244" cy="96" r="7" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.5"/>
    <text x="244" y="82" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">Sol 6.1</text>
    <circle cx="174" cy="198" r="7" fill="var(--accent-color)"/>
    <text x="136" y="194" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">Sol 6.2</text>
    <path d="M236 104 L182 188 m0 -10 l0 10 l9 -3" stroke="var(--accent-color)" stroke-width="2.5"/>
    <text x="165" y="248" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">상대 대비 태스크당 중앙값 비용 비율</text>
    <rect x="330" y="20" width="290" height="240" rx="6" fill="var(--bg-panel)"/>
    <text x="475" y="44" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor" stroke="none">Astra 6 → Astra 6.2 (비용 대폭 축소)</text>
    <line x1="374" y1="60" x2="374" y2="210" stroke="currentColor" stroke-width="1.5"/>
    <line x1="374" y1="210" x2="596" y2="210" stroke="currentColor" stroke-width="1.5"/>
    <text x="366" y="76" text-anchor="end" font-size="11" fill="currentColor" stroke="none">1000</text>
    <text x="366" y="136" text-anchor="end" font-size="11" fill="currentColor" stroke="none">950</text>
    <text x="366" y="196" text-anchor="end" font-size="11" fill="currentColor" stroke="none">900</text>
    <text x="374" y="228" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">0×</text>
    <text x="485" y="228" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">4×</text>
    <text x="596" y="228" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">8×</text>
    <circle cx="534" cy="94" r="7" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="2.5"/>
    <text x="534" y="80" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">Astra 6</text>
    <circle cx="475" cy="90" r="7" fill="var(--secondary-color)"/>
    <text x="465" y="76" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">Astra 6.2</text>
    <path d="M524 94 L486 91 m8 -5 l-8 5 l7 6" stroke="var(--secondary-color)" stroke-width="2.5"/>
    <text x="475" y="248" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">상대 대비 태스크당 중앙값 비용 비율</text>
  </svg>
  <figcaption>GPT-6 계열(Astra 6, Sol 6.1)에서 6.2(Astra 6.2, Sol 6.2)로 넘어가면서 두 모델 모두 상대 모델 대비 태스크당 지출 비율(X축)이 왼쪽으로 크게 이동했다.</figcaption>
</figure>

## 원문 정보

> - **제목**: OpenAI may be in cost control mode
> - **출처**: Michael Mayer (`micjm.com`, Bottomless 공동창업자 · Agent Duel 개발자)
> - **발행**: 2026-11-26 · 본문 텍스트 전체 및 본문에 삽입된 4개 원본 SVG 차트(`cost.svg`, `cost-intervals.svg`, `reasoning-tokens-vs-opponents.svg`, `output-tokens-vs-opponents.svg`)의 좌표·수치까지 모두 확인
> - **원문 링크**: <https://micjm.com/blog/openai-is-in-cost-control-mode/>

프론티어 모델 제공사(OpenAI)가 신규 포인트 릴리스(6.2)에서 왜 사용자 체감 품질 논란을 겪었는지를 실무 에이전트 대결 데이터의 비용·토큰 지표로 분석한 글이어서 AI-Industry에 담는다. 짧은 본문과 4개의 Matplotlib 생성 SVG 차트 파일을 직접 파싱해 정확한 수치까지 확인했다.

## 한 줄 요약 (TL;DR)

OpenAI가 최근 출시해 혹평(widely panned)을 받은 **Astra 6.2**와 **Sol 6.2**를 OpenCode 기반 실무 배틀 시스템인 **Agent Duel** 데이터로 분석한 결과, 전작(Astra 6, Sol 6.1) 대비 **태스크당 추론 토큰(reasoning tokens)**과 **출력 토큰(output tokens)**이 통계적으로 유의미하게($p = 0.00013 \sim 0.022$) 줄어들어 다른 모델들과 동떨어진 **'과소 사고 이상치(underthinking outliers)'**로 튜닝되었음이 드러났다.

## 왜 이 글을 골랐나

모델 버전 숫자가 올라갔는데도 현장 엔지니어들이 "모델이 게을러졌다"거나 "성능이 퇴보했다"고 느끼는 현상은 AI 업계의 반복되는 논쟁거리다. 이 글은 막연한 인상이 아니라 실제 코딩 작업을 두고 두 에이전트가 맞붙는 **Agent Duel(`bottomless/agent-duel`, OpenCode 위에서 동작하는 배틀 시스템)**의 매치업 데이터를 통해, 동일한 태스크에서 맞붙은 상대 모델 대비 지출 비율·추론 토큰·출력 토큰을 짝지어 비교한다. 모델 가격표(단가)를 내리지 않고도 **태스크당 생성하는 추론·출력 토큰 수 자체를 줄이도록 사후 튜닝(cost tuning)**하는 프론티어 랩의 비용 통제 전략을 실증적으로 포착했다는 점에서 가치가 크다. 위키의 [GPT-6 Astra에서는 하니스가 곧 제품이다](/2026/09/08/gpt6-astra-harness-is-the-product.html) 및 [FrontierHarness Eval v1.1](/2026/11/19/frontierharness-eval-v1-1-best-harness-per-model.html)과 함께 읽으면 좋다.

### 한눈에 보기

```mermaid
flowchart LR
    A["출시 반응<br/>OpenAI Astra 6.2 · Sol 6.2<br/>광범위한 혹평(widely panned)"] --> B["Agent Duel 실무 매치업 분석<br/>동일 배틀의 상대(opponent) 대비<br/>비용 · 추론 토큰 · 출력 토큰 비교"]
    B --> C["태스크당 추론 토큰 급감<br/>Sol: p = 0.00013<br/>Astra: p = 0.0064"]
    B --> D["태스크당 출력 토큰 감소<br/>Sol: p = 0.0055<br/>Astra: p = 0.022"]
    C --> E["결론: 비용 절감 튜닝(Cost Tuning)<br/>전작은 정상 범위였으나 6.2는<br/>'과소 사고 이상치(underthinking outliers)'로 이탈"]
    D --> E
```

## 핵심 내용

### 1. 문제 제기와 측정 방법: Agent Duel의 상대 대비 비용·Elo 차트

OpenAI가 최근 출시한 **Astra 6.2**와 **Sol 6.2**는 출시 직후 광범위한 혹평을 받았다. 저자는 자사가 OpenCode 위에 구축한 실무 작업용 배틀 시스템 **Agent Duel**([`github.com/bottomless/agent-duel`](https://github.com/bottomless/agent-duel))과 그 리더보드([`agentduel.com/leaderboard`](https://agentduel.com/leaderboard)) 데이터를 통해 무엇이 바뀌었는지 확인했다.

첫 번째와 두 번째 차트(`cost.svg`, `cost-intervals.svg`)는 GPT-6 세대(Astra 6, Sol 6.1)에서 6.2 세대(Astra 6.2, Sol 6.2)로의 고수준 변화를 보여 준다.
- **X축**: 실제 작업 배틀에서 맞붙은 상대 모델들 대비 해당 GPT 모델의 **태스크당 지출 비율 중앙값(Median cost per task compared to opponents)**
- **Y축**: Agent Duel 리더보드의 **Elo 점수**

원본 SVG 차트의 좌표 데이터를 정밀 복원한 두 모델의 이동과 신뢰구간(confidence intervals)은 다음과 같다.

| 모델 전환 | 상대 대비 태스크당 중앙값 비용 비율 (95% 신뢰구간) | Agent Duel Elo (95% 신뢰구간) | 변화 양상 |
|---|---|---|---|
| **Sol 6.1 → Sol 6.2** | **약 0.81×** (`0.71× ~ 1.04×`) → **약 0.50×** (`0.37× ~ 0.73×`) | **약 980** (`936 ~ 1049`) → **약 895** (`842 ~ 944`) | 상대 대비 비용 비율이 약 39% 줄면서 **Elo도 약 85점 동반 하락** |
| **Astra 6 → Astra 6.2** | **약 5.76×** (`4.51× ~ 7.89×`) → **약 3.65×** (`2.82× ~ 4.45×`) | **약 982** (`950 ~ 1037`) → **약 986** (`924 ~ 1045`) | 리더보드 Elo는 유지된 채 상대 대비 비용 비율만 **5.76배에서 3.65배로 급감** |

### 2. 무엇이 바뀌었나: 추론 토큰과 출력 토큰의 급감

왜 태스크당 비용이 이토록 크게 줄었는가? 원문은 비용 절감을 위해 모델이 **태스크당 추론 토큰(reasoning tokens)**과 **태스크당 출력 토큰(output tokens)**을 덜 쓰도록 튜닝되었다고 진단한다.

세 번째 차트(`reasoning-tokens-vs-opponents.svg`)와 네 번째 차트(`output-tokens-vs-opponents.svg`)는 동일한 배틀에서 맞붙은 **상대 모델의 태스크당 토큰 중앙값(X축)**과 **해당 모델의 태스크당 토큰 중앙값(Y축)**을 대각선(`Equal token counts`, $y = x$)을 기준으로 비교한다. 대각선 위쪽은 상대보다 더 많이 추론·출력하는 모델이고, 아래쪽은 덜 추론·출력하는 모델이다.

원본 SVG에 찍힌 네 모델의 중앙값 좌표와 본문이 보고한 통계적 유의성($p$-value)을 정리하면 다음과 같다.

| 지표 | 모델 버전 | 맞붙은 상대 중앙값 (X축) | 모델 자체 중앙값 (Y축) | 상대 대비 비율 ($Y/X$) | 감소의 통계적 유의성 ($p$-value) |
|---|---|---|---|---|---|
| **추론 토큰 / 태스크**<br/>(Reasoning tokens) | **Astra 6** → **Astra 6.2** | 약 2,853 → 약 5,748 | 약 1,451 → 약 1,460 | **약 50.9% → 약 25.4%** | **$p = 0.0064$** |
| **추론 토큰 / 태스크**<br/>(Reasoning tokens) | **Sol 6.1** → **Sol 6.2** | 약 3,052 → 약 5,853 | 약 1,264 → **약 321** | **약 41.4% → 약 5.5%** | **$p = 0.00013$** |
| **출력 토큰 / 태스크**<br/>(Output tokens) | **Astra 6** → **Astra 6.2** | 약 7,356 → 약 13,190 | 약 5,457 → 약 6,732 | **약 74.2% → 약 51.0%** | **$p = 0.022$** |
| **출력 토큰 / 태스크**<br/>(Output tokens) | **Sol 6.1** → **Sol 6.2** | 약 7,472 → 약 15,435 | 약 4,433 → **약 3,320** | **약 59.3% → 약 21.5%** | **$p = 0.0055$** |

*(주: 표의 $p$-value 4개는 원문 본문에 직접 명시된 값이며, 토큰 수와 Elo·비용 비율은 원문에 삽입된 4개 Matplotlib SVG 차트의 벡터 좌표를 축 눈금 기준으로 환산한 값이다.)*

<figure class="post-figure">
  <svg role="img" aria-label="동일 배틀의 상대 모델 토큰 수(X축) 대비 모델 자신의 토큰 수(Y축)를 비교한 산점도로, 대각선(동일 토큰 선) 근처에 있던 다른 모델들 및 전작(Astra 6, Sol 6.1)과 달리 Astra 6.2와 Sol 6.2는 오른쪽 아래 과소 사고 영역으로 크게 벗어난 모습을 보여 주는 차트" viewBox="0 0 640 260" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>상대 모델 대비 추론·출력 토큰 비율의 이상치 이탈</title>
    <rect x="20" y="16" width="290" height="228" rx="6" fill="var(--bg-panel)"/>
    <text x="165" y="40" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">태스크당 추론 토큰 (vs 상대)</text>
    <line x1="60" y1="56" x2="60" y2="200" stroke="currentColor" stroke-width="1.5"/>
    <line x1="60" y1="200" x2="280" y2="200" stroke="currentColor" stroke-width="1.5"/>
    <line x1="60" y1="200" x2="260" y2="60" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 5" opacity="0.6"/>
    <text x="215" y="78" font-size="11" fill="currentColor" stroke="none" opacity="0.75">동일 토큰 선 (y=x)</text>
    <circle cx="110" cy="155" r="4" fill="currentColor" opacity="0.35"/>
    <circle cx="135" cy="130" r="4" fill="currentColor" opacity="0.35"/>
    <circle cx="155" cy="110" r="4" fill="currentColor" opacity="0.35"/>
    <circle cx="116" cy="172" r="5" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <circle cx="120" cy="176" r="5" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <circle cx="174" cy="172" r="6" fill="var(--secondary-color)"/>
    <circle cx="176" cy="194" r="6" fill="var(--accent-color)"/>
    <path d="M122 172 H166" stroke="var(--secondary-color)" stroke-width="2"/>
    <path d="M126 177 L168 192" stroke="var(--accent-color)" stroke-width="2"/>
    <text x="216" y="175" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">Astra 6.2</text>
    <text x="216" y="197" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">Sol 6.2 (321 tok)</text>
    <text x="165" y="226" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">Sol p=0.00013 · Astra p=0.0064</text>
    <rect x="330" y="16" width="290" height="228" rx="6" fill="var(--bg-panel)"/>
    <text x="475" y="40" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">태스크당 출력 토큰 (vs 상대)</text>
    <line x1="370" y1="56" x2="370" y2="200" stroke="currentColor" stroke-width="1.5"/>
    <line x1="370" y1="200" x2="590" y2="200" stroke="currentColor" stroke-width="1.5"/>
    <line x1="370" y1="200" x2="570" y2="60" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 5" opacity="0.6"/>
    <circle cx="425" cy="150" r="4" fill="currentColor" opacity="0.35"/>
    <circle cx="450" cy="128" r="4" fill="currentColor" opacity="0.35"/>
    <circle cx="426" cy="162" r="5" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <circle cx="428" cy="170" r="5" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <circle cx="478" cy="154" r="6" fill="var(--secondary-color)"/>
    <circle cx="496" cy="178" r="6" fill="var(--accent-color)"/>
    <path d="M432 161 L470 155" stroke="var(--secondary-color)" stroke-width="2"/>
    <path d="M434 171 L488 177" stroke="var(--accent-color)" stroke-width="2"/>
    <text x="526" y="157" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">Astra 6.2</text>
    <text x="536" y="182" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">Sol 6.2</text>
    <text x="475" y="226" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">Sol p=0.0055 · Astra p=0.022</text>
  </svg>
  <figcaption>전작인 Astra 6와 Sol 6.1은 일반 모델 군집과 크게 다르지 않았으나, 6.2에서는 상대가 어려운 태스크에서 토큰을 많이 쓸 때도 혼자 토큰을 아끼는 오른쪽 아래 이상치(underthinking outlier)가 되었다.</figcaption>
</figure>

### 3. 저자의 결론: '과소 사고 이상치(Underthinking Outliers)'

차트가 보여 주는 핵심 패턴은 명확하다.
- 전작인 **Astra 6**와 **Sol 6.1**은 다른 모델들의 군집 안에 섞여 있는 꽤 평범한(pretty normal) 모델이었다.
- 그러나 **Astra 6.2**와 **Sol 6.2**는 상대 모델들이 더 많은 추론·출력 토큰을 투입하는 매치업에서도 토큰 사용량이 바닥에 머무는 **이상치(outliers)**가 되었다(특히 Sol 6.2의 태스크당 추론 토큰 중앙값은 상대가 약 5,853토큰을 쓸 때 약 321토큰에 불과하다).
- 결론적으로 Astra 6.2와 Sol 6.2는 전작 대비 **비용 절감 방향으로 튜닝(cost tuned)**된 것으로 보이며, 그 정도가 너무 심해 **"과소 사고 이상치(underthinking outliers)"**가 되었다는 것이 저자의 진단이다.

## 분석과 인사이트

여기부터는 원문과 차트 데이터를 읽은 필자의 해석이다.

- **"토큰 단가 인하"가 아니라 "토큰 생성량 억제"라는 보이지 않는 비용 통제.** API 단가는 그대로이거나 정액 구독제(월 $20/$200 등)인 상황에서 모델 제공사가 서빙 마진을 개선하거나 추론 클러스터 부하를 줄이는 가장 직접적인 방법은 모델이 한 태스크에 쏟아붓는 내부 추론 토큰(reasoning tokens)과 출력 길이를 짧게 조이는(early stopping / brevity reward) 것이다. 사용자는 같은 모델 패밀리의 마이너 업데이트(`6` → `6.2`)라고 생각하지만, 실제로는 추론 시간 연산량(test-time compute) 예산 자체가 깎인 다른 운영점의 모델을 쓰게 된다.
- **Astra 6.2와 Sol 6.2가 보여 준 서로 다른 탄력성.** 흥미롭게도 상위 모델로 보이는 **Astra 6 → 6.2**는 상대 대비 비용 비율이 `5.76×`에서 `3.65×`로 크게 줄었는데도 Agent Duel 전체 Elo 중앙값은 `982`에서 `986`으로 거의 흔들리지 않았다(원래 상대보다 5.7배나 비싸게 쓰던 과잉 추론 거품을 걷어낸 측면이 있다). 반면 경량·저비용 라인인 **Sol 6.1 → 6.2**는 원래도 상대의 `0.81×`만 쓰던 모델에서 추론 토큰을 `321`토큰 수준까지 극단적으로 조이자 비용 비율이 `0.50×`로 줄어든 대가로 Elo가 `980`에서 `895`로 급락했다. 다만 Astra 6.2 역시 평균 Elo는 유지했을지언정 깊고 긴 추론이 필요한 고난도 태스크에서는 조기 종료로 인해 사용자의 혹평을 불렀을 가능성이 크다.
- **차트 해석 시 유의할 점.** 세 번째·네 번째 차트에서 6.2 버전들의 X축 위치(맞붙은 상대의 중앙값 토큰 수)가 6.0/6.1보다 오른쪽(예: 추론 토큰 기준 약 2.9k~3.1k → 약 5.7k~5.9k)에 놓여 있다. 이는 6.2가 배정된 매치업의 태스크 난이도나 상대 모델 구성이 더 무거웠음을 시사한다. 즉 **태스크가 더 무거워져 상대 모델들은 두 배 가까이 더 길게 추론하고 있는데, 6.2 모델들은 오히려 전작과 같거나(Astra 6.2) 4분의 1 수준(Sol 6.2)으로만 추론했다**는 뜻이어서 상대적 과소 사고(underthinking)가 더욱 두드러진다.

## 적용 포인트

- **모델 마이너 버전 업그레이드(`x.1` → `x.2`) 시 '태스크당 추론·출력 토큰 수' 모니터링**: 모델 교체나 핀 업데이트를 할 때 정답률(Elo, pass@1)만 보지 말고, 동일 평가셋에서 **태스크당 평균/중앙값 추론 토큰 및 출력 토큰 수가 급감하지 않았는지** 함께 계측해야 한다.
- **경량 모델(Sol 급)에서의 과소 사고 방어**: 이미 토큰 예산이 빡빡한 경량 추론 모델에서 벤더의 비용 절감 튜닝이 들어가면 추론 토큰이 수백 토큰 수준으로 말라붙어 성능이 급락할 수 있다. API가 `reasoning_effort` 같은 추론 예산 파라미터를 지원한다면 명시적으로 고정하고, 그렇지 않다면 하니스에서 검증 루프를 더 강하게 걸어야 한다.
- **절대 토큰 수 대신 '동일 태스크 내 상대 비율'로 벤치마킹하기**: 태스크마다 난이도와 길이가 천차만별이므로, Agent Duel처럼 같은 태스크를 푼 기준 모델 대비 토큰·비용 비율($\text{Cost}_{\text{model}} / \text{Cost}_{\text{opponent}}$)을 추적하면 벤더의 조용한 동작 변경을 빠르게 잡아낼 수 있다.

## 마무리

Michael Mayer의 짧은 분석은 "Astra 6.2와 Sol 6.2가 왜 나빠졌는가"라는 커뮤니티의 불만에 깔끔한 정량적 답을 내놓는다. 두 모델은 지능 자체가 갑자기 증발한 것이 아니라, 상대 모델보다 훨씬 적게 생각하고 적게 말하도록 조여진 '과소 사고 이상치'가 된 것이다. 추론 모델 시대에 모델의 성능은 가중치 능력치와 추론 시 토큰 예산의 곱으로 결정되므로, 엔지니어는 벤더가 그 예산 다이얼을 언제든 비용 통제 쪽으로 돌릴 수 있음을 전제로 파이프라인을 운영해야 한다.

### 다음 학습 (Next Learning)

- [원문 — OpenAI may be in cost control mode (micjm)](https://micjm.com/blog/openai-is-in-cost-control-mode/)
- [GPT-6 Astra에서는 하니스가 곧 제품이다](/2026/09/08/gpt6-astra-harness-is-the-product.html) — Astra 계열 모델과 에이전트 하니스의 결합 맥락
- [FrontierHarness Eval v1.1: 모델마다 최적의 하니스가 다르다](/2026/11/19/frontierharness-eval-v1-1-best-harness-per-model.html) — OpenCode를 포함한 오픈소스 하니스들과 모델 간 궁합 평가
- [Claude Code 에이전트 요약의 토큰 비용 분석](/2026/10/30/claude-code-agent-summary-token-cost.html) — 에이전트 운영에서의 토큰 소비 구조 분석
