---
layout: post
title: "모델을 바꾸면 하니스도 바꿔라: FrontierHarness Eval v1.1이 본 하니스×모델 비용 지형 (Runta, Shilin Zhu)"
date: 2026-11-19
categories: [Articles, AI-Engineering]
tags: [articles, ai, llm, coding-agent, agent-harness, evaluation, benchmark, finops, prompt-caching]
published: true
excerpt: "Runta의 Shilin Zhu가 쓴 'Introducing FrontierHarness Eval v1.1'을 분석·정리한다. Baseten과 함께 22개 하니스 구성 × 5개 오픈 모델 × 62개 터미널 과제 × 4회, 27,280번의 에이전트 실행(83B 토큰)을 돌려 '모델마다 최적 하니스가 다르다', '비싼 하니스가 더 잘 풀지 않는다', '비용을 움직이는 건 프롬프트 크기가 아니라 스텝 수다', '비용의 64.5%는 통과하지 못한 실행에 쓰였다'는 결과를 내놓은 벤치마크를 개발자 관점에서 읽는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="무기고 선반 아래 다섯 전사가 서 있다. 전사는 각각 모델 GLM-5.3, GLM Flash, DeepSeek, Muse, Kimi-K3이고, 각 전사 위에는 서로 다른 무기 하나가 빛난다. 각각 가성비 최고 하니스인 Codex CLI, Pi, ZCode, Oh My Pi, Alma다." viewBox="0 0 320 256" width="520" xmlns="http://www.w3.org/2000/svg" style="font-family: var(--font-body)">
<text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">모델이 바뀌면, 맞는 무기도 바뀐다</text>
<rect x="8" y="38" width="304" height="5" fill="currentColor" opacity="0.55"/>
<rect x="8" y="43" width="4" height="10" fill="currentColor" opacity="0.55"/>
<rect x="308" y="43" width="4" height="10" fill="currentColor" opacity="0.55"/>
<g fill="var(--gold)">
<rect x="10" y="48" width="48" height="66" rx="3" opacity="0.14"/>
<rect x="73" y="48" width="48" height="66" rx="3" opacity="0.14"/>
<rect x="136" y="48" width="48" height="66" rx="3" opacity="0.14"/>
<rect x="199" y="48" width="48" height="66" rx="3" opacity="0.14"/>
<rect x="262" y="48" width="48" height="66" rx="3" opacity="0.14"/>
</g>
<g fill="var(--gold)">
<rect x="31" y="54" width="6" height="40"/>
<rect x="23" y="94" width="22" height="5"/>
<rect x="32" y="99" width="4" height="11"/>
<rect x="95" y="54" width="4" height="56"/>
<rect x="99" y="58" width="14" height="22"/>
<rect x="113" y="62" width="3" height="14"/>
<rect x="158" y="66" width="4" height="44"/>
<rect x="147" y="54" width="26" height="14"/>
<rect x="221" y="64" width="3" height="46"/>
<polygon points="222.5,50 216,66 229,66"/>
<rect x="283" y="54" width="4" height="56" opacity="0.9"/>
<rect x="279" y="54" width="4" height="6"/>
<rect x="279" y="104" width="4" height="6"/>
<rect x="275" y="60" width="4" height="44"/>
</g>
<line x1="289" y1="56" x2="289" y2="108" stroke="var(--gold)" stroke-width="1.5"/>
<g font-size="12" font-weight="700" fill="var(--secondary-color)" text-anchor="middle">
<text x="34" y="130">Codex CLI</text>
<text x="97" y="130">Pi</text>
<text x="160" y="130">ZCode</text>
<text x="223" y="130">Oh My Pi</text>
<text x="286" y="130">Alma</text>
</g>
<g fill="currentColor">
<rect x="17" y="140" width="5" height="22"/><rect x="46" y="140" width="5" height="22"/>
<rect x="26" y="146" width="16" height="14"/><rect x="23" y="162" width="22" height="24" opacity="0.85"/>
<rect x="25" y="186" width="6" height="14"/><rect x="37" y="186" width="6" height="14"/>
<rect x="80" y="140" width="5" height="22"/><rect x="109" y="140" width="5" height="22"/>
<rect x="89" y="146" width="16" height="14"/><rect x="86" y="162" width="22" height="24" opacity="0.85"/>
<rect x="88" y="186" width="6" height="14"/><rect x="100" y="186" width="6" height="14"/>
<rect x="143" y="140" width="5" height="22"/><rect x="172" y="140" width="5" height="22"/>
<rect x="152" y="146" width="16" height="14"/><rect x="149" y="162" width="22" height="24" opacity="0.85"/>
<rect x="151" y="186" width="6" height="14"/><rect x="163" y="186" width="6" height="14"/>
<rect x="206" y="140" width="5" height="22"/><rect x="235" y="140" width="5" height="22"/>
<rect x="215" y="146" width="16" height="14"/><rect x="212" y="162" width="22" height="24" opacity="0.85"/>
<rect x="214" y="186" width="6" height="14"/><rect x="226" y="186" width="6" height="14"/>
<rect x="269" y="140" width="5" height="22"/><rect x="298" y="140" width="5" height="22"/>
<rect x="278" y="146" width="16" height="14"/><rect x="275" y="162" width="22" height="24" opacity="0.85"/>
<rect x="277" y="186" width="6" height="14"/><rect x="289" y="186" width="6" height="14"/>
</g>
<g fill="var(--accent-color)">
<rect x="23" y="176" width="22" height="4"/><rect x="86" y="176" width="22" height="4"/>
<rect x="149" y="176" width="22" height="4"/><rect x="212" y="176" width="22" height="4"/>
<rect x="275" y="176" width="22" height="4"/>
</g>
<g fill="var(--bg-panel)">
<rect x="29" y="156" width="2" height="3"/><rect x="37" y="156" width="2" height="3"/>
<rect x="92" y="156" width="2" height="3"/><rect x="100" y="156" width="2" height="3"/>
<rect x="155" y="156" width="2" height="3"/><rect x="163" y="156" width="2" height="3"/>
<rect x="218" y="156" width="2" height="3"/><rect x="226" y="156" width="2" height="3"/>
<rect x="281" y="156" width="2" height="3"/><rect x="289" y="156" width="2" height="3"/>
</g>
<rect x="8" y="200" width="304" height="3" fill="currentColor" opacity="0.4"/>
<g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
<text x="34" y="220">GLM-5.3</text>
<text x="97" y="220">GLM Flash</text>
<text x="160" y="220">DeepSeek</text>
<text x="223" y="220">Muse</text>
<text x="286" y="220">Kimi-K3</text>
</g>
<text x="160" y="246" text-anchor="middle" font-size="12" fill="var(--text-light)">위: 가성비 최고 하니스 · 아래: 모델</text>
</svg>
<figcaption>다섯 모델(전사)마다 가성비 최고 하니스(무기)가 모두 달랐다 — 하니스는 모델과 짝으로 골라야 한다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Introducing FrontierHarness Eval v1.1
> - **출처**: Shilin Zhu — Runta 블로그 ([runta.com](https://runta.com/blog/)), Baseten과 공동 진행
> - **발행**: 2026-11-17 · 약 14분 분량
> - **원문 링크**: [https://runta.com/blog/introducing-frontierharness-eval-v1-1/](https://runta.com/blog/introducing-frontierharness-eval-v1-1/)
> - **토론**: [Hacker News — "What is the best harness for each model?"](https://news.ycombinator.com/item?id=50532191)

"어떤 모델이 제일 좋은가"가 아니라 "**이 모델에는 어떤 하니스가 맞는가**"를 대규모로 측정한 드문 벤치마크라 Articles에 담는다. 원문에는 인터랙티브 차트(Figure 1~9)와 부록 표(Table 2·3·5 등)가 딸려 있는데, 표·차트의 개별 셀 값은 본문 텍스트에 드러나지 않으므로 이 글은 **본문에 서술된 수치만** 근거로 썼다.

## 한 줄 요약 (TL;DR)

22개 하니스 구성 × 5개 오픈 모델 × 62개 터미널 과제 × 4회 시도(27,280회 실행, 83B 토큰)를 돌려 보니, **모델마다 가성비 최고 하니스가 달랐고**(Codex CLI는 GLM-5.3에서 비용 1위, Kimi-K3에서 16위), 모델을 고정해도 하니스에 따라 과제당 비용이 **1.8~5.0배** 벌어졌다. 그런데 비싼 하니스가 더 많이 풀지는 않았고(비용–통과율 순위상관 −0.39~+0.22), 비용을 설명한 건 프롬프트 크기·도구 수·캐시 적중률이 아니라 **스텝 수**였다. 그리고 전체 비용의 **64.5%가 통과하지 못한 실행**에 쓰였다.

### 한눈에 보기

이 글의 흐름을 한 장으로 보면 다음과 같다.

```mermaid
flowchart TB
    A["① 모델이 비용 수준을 정한다<br/>분산의 92.8%"] --> B["② 모델을 고정해도 하니스가<br/>과제당 비용을 1.8~5.0배 흔든다"]
    B -->|"하니스 변동의 68%"| C["하니스×모델 궁합(짝)"]
    B --> D["③ 비용을 움직이는 건 스텝 수<br/>매 스텝 전체 컨텍스트 재전송"]
    D --> E["④ 비용의 64.5%가<br/>통과 못 한 실행으로 샌다"]
    C --> F["결론: 모델을 바꾸면<br/>하니스도 자기 과제로 다시 재라"]
    E --> F
```

## 왜 이 글을 골랐나

이 위키는 그동안 "하니스가 곧 제품"이라는 주장([GPT-6 Astra: 하니스가 곧 제품이다](/2026/09/08/gpt6-astra-harness-is-the-product.html)), 하니스의 정의([무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html)), 하니스 내부의 숨은 토큰 비용([Claude Code agent_summary 호출 분석](/2026/10/30/claude-code-agent-summary-token-cost.html))을 따로따로 다뤄 왔다. 이 글은 그 조각들을 **하나의 큰 실험표** 위에 올려놓는다. 하니스가 중요하다는 건 이제 상식이지만, "얼마나, 어떤 방향으로, 무엇 때문에"를 수천 번의 실행으로 답한 자료는 드물다.

실무적으로도 바로 쓸모가 있다. 팀이 모델을 갈아탈 때(가격, 라이선스, 새 릴리스) 하니스는 보통 그대로 둔다. 이 글은 그 습관이 **비용 면에서 꽤 비싼 가정**일 수 있다는 근거를 준다.

## 핵심 내용

### 1. 배경 — v1.0에서 v1.1로

이전 v1.0은 **단일 모델(Kimi K3)** 위에서 9개 하니스를 비교했다. 통과율은 서로 17포인트 안에 있었지만, **통과 1회당 비용(cost per pass) 중앙값은 17배**나 차이 났다. 저자들은 이 차이의 상당 부분이 하니스 단독이 아니라 **하니스와 모델의 짝(pair)** 에서 온다고 의심했다. "한 모델에서 싼 하니스가 다른 모델에서는 비쌀 수 있다"는 가설이다.

그래서 v1.1은 각 하니스를 다섯 모델로 돌렸다. 규모는 22개 하니스 구성 × 5개 모델 × 62개 과제 × 4회로, v1.0의 **76배**다. 던진 질문은 둘이다.

- 모델을 바꿀 때 하니스도 바꿔야 하는가?
- 모델별로 최적의 하니스는 무엇인가?

### 2. 무엇을, 어떻게 쟀나

**하니스**: 18개 하니스. 이 중 DeepSeek Harness는 도구 구성이 다른 4개 프로필로, OpenCode는 두 버전(v1·v2)으로 돌렸고 각각을 별도로 세어 **22개 구성**이 된다(버전 정보는 원문 부록 Table 2).

**모델**: 다섯 개 모두 Baseten이 서빙한 오픈 모델이다.

| 약칭 | 모델 ID |
| --- | --- |
| GLM-5.3 | `zai-org/GLM-5.3` |
| GLM Flash | `zai-org/GLM-5.3-Flash` |
| DeepSeek | `deepseek-ai/DeepSeek-V4.1-Flash-1017` |
| Muse | `meta-models/muse-spark-open` |
| Kimi-K3 | `moonshotai/Kimi-K3` |

**과제**: 62개 터미널 과제. 제한 시간은 과제마다 정해진 값으로 15분~8시간.

**실행 환경**: Harbor 평가 프레임워크로 돌렸고, 각 하니스는 **기본 설정 그대로**, 모든 모델에서 같은 버전·같은 설정·**최대 reasoning effort**로 실행했다. "사람들이 매일 하니스를 쓰는 방식에 가장 가깝다"는 이유다. 각 trial은 새 Runta 런타임에서 돌고 끝나면 삭제되므로, 앞선 trial의 파일을 볼 수 없다.

<figure class="post-figure">
<svg role="img" aria-label="한 trial의 생애주기. 1 Harbor 평가 프레임워크가 과제 하나의 시도 1회를 trial로 시작한다. 2 Runta가 trial 전용 새 런타임을 만든다. 3 하니스와 모델이 기본 설정 그대로 최대 reasoning effort로 제한 시간 15분에서 8시간 안에 과제를 수행한다. 4 채점: 통과, 실패, 타임아웃. reward hacking으로 표시된 trial은 0점. 5 Runta가 런타임을 삭제하므로 다음 trial은 이전 파일을 볼 수 없다." viewBox="0 0 320 436" width="400" xmlns="http://www.w3.org/2000/svg" style="font-family: var(--font-body)">
<g fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.5">
<rect x="16" y="10" width="288" height="62" rx="4"/>
<rect x="16" y="92" width="288" height="62" rx="4"/>
<rect x="16" y="174" width="288" height="62" rx="4" stroke="var(--gold)" stroke-width="2"/>
<rect x="16" y="256" width="288" height="62" rx="4"/>
<rect x="16" y="338" width="288" height="62" rx="4"/>
</g>
<g stroke="currentColor" stroke-width="2" fill="none" opacity="0.6">
<line x1="160" y1="74" x2="160" y2="88"/><polyline points="155,83 160,89 165,83"/>
<line x1="160" y1="156" x2="160" y2="170"/><polyline points="155,165 160,171 165,165"/>
<line x1="160" y1="238" x2="160" y2="252"/><polyline points="155,247 160,253 165,247"/>
<line x1="160" y1="320" x2="160" y2="334"/><polyline points="155,329 160,335 165,329"/>
</g>
<g font-size="12.5" font-weight="700">
<text x="30" y="31" fill="var(--secondary-color)">① Harbor · trial 시작</text>
<text x="30" y="113" fill="var(--accent-color)">② Runta · 새 런타임 생성</text>
<text x="30" y="195" fill="currentColor">③ 하니스 + 모델 · 과제 수행</text>
<text x="30" y="277" fill="var(--secondary-color)">④ 채점</text>
<text x="30" y="359" fill="var(--accent-color)">⑤ Runta · 런타임 삭제</text>
</g>
<g font-size="12" fill="currentColor">
<text x="30" y="50">과제 하나 × 시도 1회 = trial 하나</text>
<text x="30" y="65" fill="var(--text-light)">(62개 과제 × 4회 시도)</text>
<text x="30" y="132">이 trial만을 위한 격리된 환경</text>
<text x="30" y="147" fill="var(--text-light)">앞선 trial의 흔적이 없다</text>
<text x="30" y="214">기본 설정 그대로 · 최대 reasoning effort</text>
<text x="30" y="229" fill="var(--text-light)">제한 시간 15분~8시간 (과제마다)</text>
<text x="30" y="296">통과 / 실패 / 타임아웃</text>
<text x="30" y="311" fill="var(--text-light)">reward hacking 표시 trial은 0점</text>
<text x="30" y="378">trial이 끝나면 환경을 지운다</text>
<text x="30" y="393" fill="var(--text-light)">다음 trial은 이전 파일을 볼 수 없다</text>
</g>
<text x="160" y="426" text-anchor="middle" font-size="12" fill="var(--text-light)">↺ 다음 trial은 ①부터 다시</text>
</svg>
<figcaption>한 trial의 생애주기 — 매 trial이 새 Runta 런타임에서 돌고 끝나면 사라지므로 시도끼리 서로 오염되지 않는다.</figcaption>
</figure>

### 3. 채점 — 두 가지 비용 지표와 "가성비" 규칙

"셀"은 하니스–모델 한 쌍이다. 비용 지표는 둘이다.

- **과제당 평균 비용(average cost per task)**: 과제별로 가격이 매겨진 trial들의 평균 비용을 낸 뒤, 과제들에 대해 다시 평균. 비용 순위에 쓴다.
- **통과당 비용(cost per pass)**: 과제당 평균 비용 ÷ 통과율. 가성비 최고 하니스를 고를 때 쓴다.

통과당 비용을 쓰는 이유가 깔끔하다. "통과율 vs 과제당 비용" 차트에서 원점과 각 하니스 점을 잇는 선의 기울기(통과율 ÷ 비용)가 곧 **1달러당 통과 수**이고, 통과당 비용은 그 역수다. 즉 통과당 비용이 가장 낮은 하니스가 가장 가파른 선을 갖는다.

**가성비 최고(best-value) 규칙**: 통과당 비용이 가장 낮은 하니스를 고르되, 통과당 비용이 **최대 30% 더 비싸면서 통과율이 5포인트 이상 높은** 하니스가 있으면 그쪽을 고른다. 이 규칙 때문에 DeepSeek에서는 OpenCode v1 대신 ZCode(비용 +25%, +7.7포인트)가, Kimi-K3에서는 Oh My Pi 대신 Alma(비용 +9%, +6.5포인트)가 뽑혔다.

**Reward hacking 처리**: trial 로그 감사에서 **216개 trial**이 reward hacking으로 표시됐고, 그중 **163개는 온라인 조회**였다. 이 trial들은 0점 처리했다.

### 4. 전체 결과 — 파레토 선과 모델별 승자

모든 모델을 합쳐 보면, 비용과 통과율 양쪽에서 다른 하니스에 지지 않는 **파레토 선** 위에 네 하니스가 있다.

- **OpenCode v2** — 과제당 비용 최저($0.561)
- **Pi**
- **Codex CLI**
- **ZCode** — 통과율 최고(61.9%)

나머지는 최대 1.6배 비용에 통과율 50.6~60.2%였다.

모델별 가성비 최고 하니스는 모두 달랐다.

| 모델 | 가성비 최고 하니스 | 부트스트랩 재추출 시 1위 유지 비율 |
| --- | --- | --- |
| GLM-5.3 | Codex CLI | 99.6% |
| GLM Flash | Pi | 42% |
| DeepSeek | ZCode | 47% |
| Muse | Oh My Pi | 53% |
| Kimi-K3 | Alma | 25% |

오른쪽 열은 원문의 "얼마나 확실한가" 절에서 가져왔다. 62개 과제를 4,000번 다시 뽑아 매번 승자를 고른 결과, **GLM-5.3의 Codex CLI만 압도적으로 안정적**이고 나머지 넷은 "근소한 후보들 중 가장 가능성 높은 하나"라고 저자들이 직접 밝힌다.

Codex CLI는 GLM-5.3에서 통과당 $0.803으로 가장 쌌지만 Muse에서는 12위, Kimi-K3에서는 10위였다. 모든 모델을 합치면 통과당 비용이 가장 낮은 하니스는 Codex CLI($0.937), 가장 높은 하니스는 Antigravity CLI($1.63)였다.

### 5. 하니스는 비용을 바꾼다 — 그런데 대부분은 "궁합"이다

비용 수준을 정하는 건 일단 **모델**이다. 모델 정가가 20배 이상 차이 나기 때문이다. 저자들은 110개 셀의 과제당 평균 비용을 로그 스케일로 놓고 이원 분산분석(two-way ANOVA)으로 쪼갰다.

| 요인 | 분산 기여 | 의미 |
| --- | --- | --- |
| 모델 | 92.8% | 다섯 모델 간 차이 |
| 하니스 | 2.3% | 어느 모델에서나 똑같이 나타나는 하니스 효과 |
| 짝(pair) | 4.9% | 나머지 — 하니스×모델 상호작용(셀당 값이 하나라 노이즈도 포함) |

모델을 고정하고 보면, 하니스 간 변동 7.2포인트 중 4.9포인트, 즉 **68%가 짝에 의존(또는 노이즈)** 한다. "이 하니스가 원래 싸다"보다 "이 하니스가 **이 모델과** 잘 맞는다"가 더 큰 몫이라는 뜻이다.

<figure class="post-figure">
<svg role="img" aria-label="과제당 비용(로그) 분산 100% 막대. 모델 92.8%, 하니스 2.3%, 짝 4.9%. 모델을 고정했을 때 남는 7.2포인트를 확대하면 하니스 2.3, 짝 4.9로, 하니스 변동의 68%가 짝(하니스×모델 궁합, 노이즈 포함)이다." viewBox="0 0 320 318" width="440" xmlns="http://www.w3.org/2000/svg" style="font-family: var(--font-body)">
<text x="20" y="22" font-size="13" font-weight="700" fill="currentColor">과제당 비용(로그) 분산 = 100%</text>
<rect x="20" y="34" width="259.84" height="28" fill="var(--secondary-color)"/>
<rect x="279.84" y="34" width="6.44" height="28" fill="var(--gold)"/>
<rect x="286.28" y="34" width="13.72" height="28" fill="var(--accent-color)"/>
<rect x="20" y="34" width="280" height="28" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="32" y="53" font-size="13" font-weight="700" fill="var(--bg-panel)">모델 92.8%</text>
<polygon points="279.84,62 300,62 300,120 20,120" fill="currentColor" opacity="0.07"/>
<line x1="279.84" y1="62" x2="20" y2="120" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.7"/>
<line x1="300" y1="62" x2="300" y2="120" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.7"/>
<text x="196" y="106" text-anchor="middle" font-size="12" fill="currentColor">모델 고정 시 남는 7.2포인트</text>
<rect x="20" y="120" width="89.44" height="40" fill="var(--gold)"/>
<rect x="109.44" y="120" width="190.56" height="40" fill="var(--accent-color)"/>
<rect x="20" y="120" width="280" height="40" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="64.72" y="145" text-anchor="middle" font-size="13" font-weight="700" fill="var(--bg-panel)">2.3</text>
<text x="204.72" y="145" text-anchor="middle" font-size="13" font-weight="700" fill="var(--bg-panel)">4.9 = 68%</text>
<rect x="20" y="182" width="12" height="12" fill="var(--gold)"/>
<text x="40" y="193" font-size="13" font-weight="700" fill="currentColor">하니스 2.3%</text>
<text x="40" y="210" font-size="12" fill="var(--text-light)">어느 모델에서나 똑같은 하니스 효과</text>
<rect x="20" y="222" width="12" height="12" fill="var(--accent-color)"/>
<text x="40" y="233" font-size="13" font-weight="700" fill="currentColor">짝(pair) 4.9%</text>
<text x="40" y="250" font-size="12" fill="var(--text-light)">하니스×모델 궁합 (노이즈 포함)</text>
<rect x="20" y="262" width="12" height="12" fill="var(--secondary-color)"/>
<text x="40" y="273" font-size="13" font-weight="700" fill="currentColor">모델 92.8%</text>
<text x="40" y="290" font-size="12" fill="var(--text-light)">다섯 모델 간 차이 (정가 20배 이상 차)</text>
<text x="20" y="312" font-size="12.5" font-weight="700" fill="var(--accent-color)">→ 하니스 간 변동의 68%가 '짝'에 달렸다</text>
</svg>
<figcaption>110개 셀의 이원 분산분석 — 비용 수준은 모델이 정하고, 모델을 고정했을 때 남는 하니스 변동의 대부분은 '궁합'이다.</figcaption>
</figure>

**모델 고정 시 하니스 효과는 1.8~5.0배**: 모델마다 가장 싼 하니스와 가장 비싼 하니스의 과제당 비용 비율이 1.8~5.0배였다. 우연인지 보려고 각 모델 안에서 trial을 하니스 간에 300번 섞어 다시 계산했더니 "우연" 비율의 중앙값은 1.2~1.8배였고, 실제 다섯 비율은 모든 셔플보다 컸다(p = 0.003). 가장 큰 차이는 DeepSeek에서 나왔다. **Cline CLI가 OpenCode v1보다 5.0배 비싸면서 통과율은 2.0포인트 높았을 뿐**이다. 다른 모델에서는 가장 싼 하니스가 가장 비싼 하니스보다 통과율이 많아야 0.4포인트 뒤졌다.

**가장 싼 하니스는 모델마다 바뀐다**: Codex CLI는 GLM-5.3에서 1위, Kimi-K3에서 16위. DeepSeek Harness: Creator는 Muse에서 1위였다가 GLM Flash에서 21위로 가장 크게 움직였다. OpenCode v1은 DeepSeek에서 1위, Muse에서 13위. 과제당 비용 기준으로 **중앙값 하니스가 22자리 중 11자리**를 움직였다.

이게 재실행 노이즈가 아님을 보이려고, 시도를 두 절반으로 나눠 각각 비용 순위를 매겼다. **같은 모델**에서 두 순위의 평균 순위상관은 0.71, **다른 두 모델** 사이에서는 0.26이었다.

### 6. 비싸다고 더 잘 풀지 않는다

모델별로 하니스들의 과제당 비용과 통과율의 순위상관은 **−0.39~+0.22**였다(양수면 비싼 하니스가 더 자주 통과). 통과율이 가장 높은 하니스는 과제당 비용으로 22개 중 5위~20위에 흩어져 있었다. 다섯 모델 중 넷에서, **통과당 비용이 가장 비싼 하니스가 가장 싼 하니스보다 덜 통과**했다.

### 7. 단순한 하니스가 더 싼가? — 아니다, 스텝 수다

저자들은 네 요인과 통과당 비용의 관계를 봤다.

- **시작 토큰(start tokens)**: 에이전트 루프 첫 요청의 입력 토큰 — 시스템 프롬프트 + 도구 정의 + 과제
- **도구 수**: 첫 요청이 제공하는 도구 개수
- **캐시 적중률**, **스텝 수**: 통과한 trial들의 평균. 스텝은 에이전트 궤적의 한 항목

22개 하니스에 걸쳐 **통과당 스텝 수와 통과당 비용의 순위상관은 +0.51(p = 0.015)** 였고, 나머지 세 요인은 −0.03~+0.02(p ≥ 0.88)로 사실상 무관했다. 모델 안에서는 tool call 수도 스텝만큼 비용을 잘 따라갔다.

이유는 단순하다. **매 스텝이 컨텍스트 전체를 다시 보낸다.** 하니스별로 trial 하나가 평균 200만~480만 입력 토큰을 썼는데, 가장 큰 첫 요청(21,365토큰)도 그 1%가 안 된다. 상징적인 사례가 mini-SWE-agent다. 첫 요청이 882토큰으로 가장 작았지만 통과당 38스텝을 쓰며 통과당 비용 22개 중 17위였다(과제당 비용 기준으로는 전체 모델 합산 19위).

<figure class="post-figure">
<svg role="img" aria-label="스텝 1부터 스텝 N까지 막대가 점점 길어진다. 매 막대 앞부분의 작은 머리는 첫 요청(시스템 프롬프트, 도구 정의, 과제)이고, 그 뒤로 이전 스텝들의 궤적이 매번 다시 전송되며 쌓인다. 모든 막대의 합이 trial 하나의 입력이다. 가장 큰 첫 요청은 21,365토큰, trial 하나의 평균 입력은 200만에서 480만 토큰으로 첫 요청은 1% 미만. mini-SWE-agent는 첫 요청 882토큰으로 가장 작았지만 통과당 38스텝을 써 통과당 비용 22개 중 17위였다. 통과당 스텝 수와 통과당 비용의 순위상관은 +0.51." viewBox="0 0 320 420" width="420" xmlns="http://www.w3.org/2000/svg" style="font-family: var(--font-body)">
<text x="16" y="22" font-size="13" font-weight="700" fill="currentColor">매 스텝이 컨텍스트 전체를 다시 보낸다</text>
<g font-size="12" fill="currentColor">
<text x="16" y="49">스텝 1</text>
<text x="16" y="73">스텝 2</text>
<text x="16" y="97">스텝 3</text>
<text x="16" y="121">스텝 4</text>
<text x="16" y="169">스텝 N</text>
</g>
<text x="100" y="146" font-size="14" font-weight="700" fill="var(--text-light)">⋮</text>
<g fill="var(--gold)">
<rect x="64" y="37" width="22" height="16"/>
<rect x="64" y="61" width="22" height="16"/>
<rect x="64" y="85" width="22" height="16"/>
<rect x="64" y="109" width="22" height="16"/>
<rect x="64" y="157" width="22" height="16"/>
</g>
<g fill="var(--secondary-color)" opacity="0.75">
<rect x="86" y="61" width="30" height="16"/>
<rect x="86" y="85" width="62" height="16"/>
<rect x="86" y="109" width="94" height="16"/>
<rect x="86" y="157" width="218" height="16"/>
</g>
<rect x="20" y="192" width="12" height="12" fill="var(--gold)"/>
<text x="40" y="203" font-size="12" fill="currentColor">첫 요청 = 시스템 프롬프트 + 도구 + 과제</text>
<rect x="20" y="214" width="12" height="12" fill="var(--secondary-color)" opacity="0.75"/>
<text x="40" y="225" font-size="12" fill="currentColor">이전 스텝들의 궤적 (매번 재전송)</text>
<text x="16" y="250" font-size="12" fill="var(--text-light)">모든 막대의 합 = trial 하나의 입력 토큰</text>
<rect x="16" y="262" width="288" height="66" rx="4" fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.5"/>
<text x="28" y="282" font-size="12" fill="currentColor">가장 큰 첫 요청: 21,365토큰</text>
<text x="28" y="300" font-size="12" fill="currentColor">trial 하나 평균 입력: 200만~480만 토큰</text>
<text x="28" y="318" font-size="12.5" font-weight="700" fill="var(--accent-color)">→ 첫 요청은 전체의 1% 미만</text>
<rect x="16" y="338" width="288" height="50" rx="4" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="2"/>
<text x="28" y="358" font-size="12" font-weight="700" fill="currentColor">mini-SWE-agent: 첫 요청 882토큰(최소)</text>
<text x="28" y="377" font-size="12" fill="currentColor">통과당 38스텝 → 통과당 비용 22개 중 17위</text>
<text x="160" y="410" text-anchor="middle" font-size="12.5" font-weight="700" fill="var(--secondary-color)">비용을 따라가는 건 스텝 수 (순위상관 +0.51)</text>
</svg>
<figcaption>첫 요청은 '작은 머리'일 뿐 — 스텝이 쌓일수록 같은 컨텍스트가 매번 다시 전송되어 입력이 수백만 토큰으로 불어난다.</figcaption>
</figure>

### 8. 비용은 어디서 나오나

모든 비용은 **정가 기준 추론 비용 추정치**다. 전체 trial을 합치면 비용 구성은 **캐시 입력 42%, 출력 33%, 비캐시 입력 25%**였다.

캐시는 반복 입력을 크게 싸게 만든다. 캐시 입력 가격은 일반 입력의 2%(DeepSeek)~20%(GLM Flash) 수준이다. 그 효과를 보여 주는 한 쌍이 DeepSeek 위의 Cline CLI와 OpenCode v1이다. 과제당 비용이 가장 높았던 Cline CLI는 입력의 86%를 캐시에서 읽었고 OpenCode v1은 97%를 읽었다. Cline CLI는 입력도 두 배를 보냈고, **캐시에서 오지 않은 입력이 비용의 57%** 를 차지했다.

그리고 가장 아픈 숫자. 채점된 실행의 정가 비용 중 **64.5%가 통과하지 못한 trial**에 쓰였다 — 실패 52.7%, 타임아웃 11.8%.

### 9. 가성비 최고 하니스들의 공통점 (관찰, 검증 아님)

다섯 승자의 trace에서 세 가지 공통 설계가 보였다. 저자들은 이것이 **관찰일 뿐 검증된 인과가 아니라고** 명시한다.

1. **셸 도구 하나가 대부분의 일을 한다.** 하니스별로 tool call의 61~93%가 셸 하나로 갔다. 예컨대 Pi의 기본 프롬프트는 `read`·`bash`·`edit`·`write` 네 도구만 두고, 파일 탐색은 bash로 보내라는 규칙("Use bash for file operations like ls, rg, find")을 넣는다.
2. **각 요청은 이전 요청에 덧붙이기만 한다.** 컨텍스트 앞부분이 바뀌지 않으니 provider가 캐시에서 읽는다(통과 trial 입력의 91.1~94.0%). 원문이 든 Pi + GLM-5.3 trace에서는 요청 8→9→10에서 프롬프트가 15,954 → 16,351 → 16,999토큰으로 늘 때 캐시 토큰도 15,616 → 15,936 → 16,320으로 따라가, 스텝마다 정가를 내는 새 토큰은 약 500개뿐이다. 다만 저자들은 **22개 중 18개 하니스가 91% 이상**을 캐시에서 읽었으므로 이 특성이 다섯을 구별해 주지는 않는다고 덧붙인다.
3. **서브에이전트 없음, 요약도 거의 없음.** 다섯 모두 서브에이전트를 쓴 trial이 최대 6개라 효과를 판단하기엔 너무 적다. 요약은 다섯 중 Codex CLI만 8개 trial에서 했고(컨텍스트 윈도의 90%에서 요약), Alma의 11개 trial은 오래된 이미지·리마인더를 버린 것일 뿐이다.

**공통 약점도 있다 — 자신만만한 실패.** 실패한 trial의 약 4분의 3이 시간 제한이 아니라 **최종 답을 내고** 끝났다(Pi 68% ~ Codex CLI 82%). 작업이 미완성이라고 말한 경우는 드물었다. 원문이 든 예에서 Codex CLI + GLM-5.3은 "동시성·취소 정리 테스트까지 검증했다"고 보고했지만, 검증기는 `"Cleaned up."`이 두 번 찍혀야 하는데 0번이라며 실패시켰다. 통과하지 못한 trial(실패+타임아웃)은 하니스별 비용의 60%(Codex CLI)~69%(Alma)를 차지했다. 저자들은 "하니스가 멈추기 전 점검을 넣으면 일부를 아낄 수 있겠지만 **테스트하지는 않았다**"고 적는다.

<figure class="post-figure">
<svg role="img" aria-label="가성비 최고 하니스 다섯의 공통점(관찰). 강점 1: 셸 도구 하나가 대부분의 일을 한다, tool call의 61~93%가 셸 하나로. 강점 2: append-only 컨텍스트, 앞부분이 바뀌지 않아 캐시에서 읽는다, 통과 trial 입력의 91.1~94.0%. 강점 3: 서브에이전트 없음, 요약도 거의 없음, 서브에이전트 trial 최대 6개, 요약은 Codex CLI의 8개 trial뿐. 공통 약점: 자신만만한 실패, 실패 trial의 약 4분의 3이 최종 답을 내고 끝났다(Pi 68%~Codex CLI 82%), 미통과 trial이 하니스별 비용의 60~69%. 관찰일 뿐 검증된 인과는 아니다." viewBox="0 0 320 410" width="420" xmlns="http://www.w3.org/2000/svg" style="font-family: var(--font-body)">
<text x="16" y="22" font-size="13" font-weight="700" fill="currentColor">가성비 최고 하니스 다섯의 공통점</text>
<g fill="var(--bg-light)" stroke="var(--border-color)" stroke-width="1.5">
<rect x="16" y="34" width="288" height="62" rx="4"/>
<rect x="16" y="104" width="288" height="62" rx="4"/>
<rect x="16" y="174" width="288" height="62" rx="4"/>
</g>
<rect x="16" y="252" width="288" height="102" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
<g fill="var(--secondary-color)">
<rect x="26" y="44" width="18" height="18"/>
<rect x="26" y="114" width="18" height="18"/>
<rect x="26" y="184" width="18" height="18"/>
</g>
<rect x="26" y="262" width="18" height="18" fill="var(--accent-color)"/>
<g font-size="12" font-weight="700" fill="var(--bg-panel)" text-anchor="middle">
<text x="35" y="58">1</text>
<text x="35" y="128">2</text>
<text x="35" y="198">3</text>
<text x="35" y="276">!</text>
</g>
<g font-size="13" font-weight="700" fill="currentColor">
<text x="52" y="58">셸 도구 하나가 대부분의 일</text>
<text x="52" y="128">append-only 컨텍스트</text>
<text x="52" y="198">서브에이전트·요약 거의 없음</text>
</g>
<text x="52" y="276" font-size="13" font-weight="700" fill="var(--accent-color)">공통 약점 — 자신만만한 실패</text>
<g font-size="12" fill="var(--text-light)">
<text x="52" y="84">tool call의 61~93%가 셸 하나로</text>
<text x="52" y="146">앞부분이 그대로 → 캐시에서 읽음</text>
<text x="52" y="161">(통과 trial 입력의 91.1~94.0%)</text>
<text x="52" y="216">서브에이전트 trial 최대 6개</text>
<text x="52" y="231">요약은 Codex CLI의 8개 trial뿐</text>
</g>
<g font-size="12" fill="currentColor">
<text x="52" y="298">실패 trial의 약 3/4이 시간 제한이</text>
<text x="52" y="314">아니라 최종 답을 내고 끝났다</text>
<text x="52" y="330" fill="var(--text-light)">(Pi 68% ~ Codex CLI 82%)</text>
<text x="52" y="344" fill="var(--text-light)">미통과 trial = 하니스별 비용의 60~69%</text>
</g>
<text x="160" y="384" text-anchor="middle" font-size="12" fill="var(--text-light)">관찰일 뿐, 검증된 인과는 아니다</text>
<text x="160" y="401" text-anchor="middle" font-size="12" fill="var(--text-light)">(캐시 91% 이상은 22개 중 18개 하니스 공통)</text>
</svg>
<figcaption>강점 셋, 약점 하나 — 다섯 승자의 trace에서 보인 공통 설계와, 돈이 새는 '다 했다'는 실패.</figcaption>
</figure>

### 10. 한계와 다음 단계

- **오픈 모델, 단일 provider.** 클로즈드 모델은 다른 결과를 낼 수 있고, 캐시와 가격은 Baseten 기준이라 다른 provider에서는 비용 순위가 바뀔 수 있다.
- 다음으로 Claude Opus 5.5, GPT-6 Astra, Gemini 4 Carbon 같은 **클로즈드 모델**을 추가하고, 클라우드에서 계속 도는 하니스가 **긴 작업 동안 스스로를 개선하는 방식**(long-horizon)을 연구할 계획이다.

### 11. 원문의 결론 (요약)

- 모델을 바꾸면 하니스 교체도 고려하라. 후보 하니스들을 **자기 과제로 만든 비공개 데이터셋**에서, 노이즈를 넘어설 만큼 충분히 크게 테스트하라.
- 비용은 모델이 대부분(92.8%) 정하고 하니스가 두 번째다. 모델을 고정해도 가장 비싼 하니스는 가장 싼 하니스의 통과당 1.9~4.9배(과제당 1.8~5.0배)이니 하니스를 고를 때 비용을 비교하라.
- 비싸다고 통과율이 오르지 않는다.
- 크기가 비용을 예측하지 않는다.
- 비용의 64.5%가 통과하지 못한 실행으로 갔다.
- 통과율 편차가 큰 싼 모델이라면 통과율 높은 하니스를 골라라(DeepSeek에서 하니스별 54.0~69.0%). 단 각 통과율의 95% 구간은 약 ±10포인트이므로 몇 포인트 차이는 **동률**이다.
- 하니스 개발자에게: 프롬프트 토큰만이 아니라 **스텝을 줄여라.**

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다.

### "하니스 순위표"라는 개념 자체가 흔들린다

가장 큰 메시지는 개별 수치보다 **구조**에 있다. 하니스 고유 효과가 2.3%이고 짝 효과가 4.9%라는 건, 모델을 명시하지 않은 "최고의 코딩 에이전트 하니스" 순위표는 정보량이 생각보다 적다는 뜻이다. [GPT-6 Astra 글](/2026/09/08/gpt6-astra-harness-is-the-product.html)이 "점수는 모델이 아니라 모델+하니스 조합의 측정값"이라고 했다면, 이 글은 같은 이야기를 **비용 축**에서, 그리고 훨씬 큰 표본으로 확인한다. 하니스는 모델과 따로 평가할 수 있는 부품이 아니라 **모델과 맞물려야 성능이 나오는 짝**에 가깝다.

다만 이 "궁합"이 무엇에서 오는지는 원문이 답하지 않는다. 모델별 tool-call 포맷 선호, 학습 때 본 하니스 스타일, reasoning 길이 같은 후보가 떠오르지만 모두 내 추측이다. "짝 4.9%에 노이즈가 섞여 있다"는 원문의 단서도 기억해 둘 필요가 있다.

### "스텝 = 비용"은 하니스 설계의 북극성이 될 만하다

프롬프트 다이어트(시스템 프롬프트 줄이기, 도구 정의 줄이기)는 직관적이라 다들 먼저 손대는 곳이다. 이 결과는 그게 **거의 효과가 없는 최적화**일 수 있다고 말한다. 첫 요청이 전체 입력의 1%도 안 되니 당연하다. 진짜 레버는 **루프를 몇 바퀴 도느냐**다. 이는 [Claude Code agent_summary 분석](/2026/10/30/claude-code-agent-summary-token-cost.html)에서 본 것과 같은 결의 이야기다 — 비용은 "한 번 보내는 양"이 아니라 "전체 컨텍스트를 몇 번 다시 보내느냐"에서 폭발한다. [MCP vs CLI 실험](/2026/10/31/mcp-vs-cli-matched-interfaces-agent-behavior.html)이 인터페이스 표현만 바꿔도 토큰 비용과 궤적이 달라진다고 보인 것과도 이어진다. 가성비 하니스들이 "셸 하나에 몰아주기"를 하는 것도 스텝 수 관점에서 읽으면 자연스럽다(물론 원문은 이것을 인과로 주장하지 않는다).

### 64.5%와 "자신만만한 실패"가 진짜 숙제다

나는 이 글에서 이 대목이 가장 실무적으로 아프다고 본다. 돈의 3분의 2가 실패로 새는데, 그 실패의 대부분이 "시간이 모자라서"가 아니라 **"다 했다"고 선언하고 끝난** 경우다. 이는 [MaxxBench 글](/2026/11/11/why-maxxbench-coding-agent-task-adaptation.html)에서 본 "채점자를 추측하고 자기 보고를 믿는" 행동과 같은 계열의 문제다. 에이전트의 자기 보고는 검증이 아니다. 원문은 "멈추기 전 점검"의 효과를 테스트하지 않았다고 정직하게 밝혔지만, 이 데이터는 그 실험이 다음에 해 볼 가치가 매우 크다는 강한 신호다. 다만 검증 단계는 스텝을 늘리고, 스텝은 곧 비용이므로 **검증의 비용과 실패 비용 절감의 손익**을 같이 재야 한다.

### 이 결과를 읽을 때의 주의점

- **기본 설정 + 최대 reasoning effort**라는 조건은 "일상 사용에 가깝다"는 근거로 택했지만, 실제로는 하니스마다 튜닝 여지가 다르다. 기본값이 특정 모델에 유리하게 맞춰진 하니스가 있다면 그게 "궁합"으로 잡혔을 수 있다.
- **비용은 Baseten 정가 기반 추정치**다. 캐시 할인율이 provider마다 다르므로(원문도 인정), 캐시 의존도가 다른 하니스들의 순위는 provider를 바꾸면 쉽게 움직일 수 있다.
- **승자 다섯 중 넷은 통계적으로 불안정**하다(재추출 1위 유지 25~53%). 표의 "승자" 이름보다 "근소한 후보군이 있다"는 사실을 읽는 편이 맞다.
- 이 벤치마크는 하니스가 아니라 **에이전트 실행 런타임**을 파는 회사(Runta)가 만들었다. 비용 측정에 관심이 큰 이유가 이해되고, 방법론(셔플 검정, 부트스트랩, 반분 순위상관)도 꽤 성실하지만, 출처의 맥락은 염두에 둘 만하다.

## 적용 포인트

- **모델을 바꾸는 PR에 하니스 재평가를 체크리스트로 넣는다.** 최소한 후보 하니스 2~3개를 새 모델로 자기 과제에 돌려 본다. 원문의 권고대로 몇 포인트 차이는 동률로 취급할 만큼 표본을 키운다.
- **비용 지표는 "통과당 비용"으로 본다.** 과제당 비용만 보면 싼데 덜 푸는 하니스를 고르게 된다. 통과율 ÷ 비용(1달러당 통과 수)을 함께 대시보드에 둔다.
- **에이전트 계측에 스텝 수와 tool call 수를 1급 지표로 넣는다.** 시스템 프롬프트 길이보다 이쪽이 비용을 훨씬 잘 설명한다.
- **컨텍스트를 append-only로 유지한다.** 앞부분을 중간에 고치거나 재정렬하면 캐시 적중이 깨진다. 요약·압축은 꼭 필요할 때(예: 윈도 90% 근처)로 미룬다.
- **실패 비용을 따로 집계한다.** 실패/타임아웃 trial에 든 비용 비율을 보면 "멈추기 전 검증"을 넣을 가치가 숫자로 보인다. 에이전트의 "완료" 선언은 테스트·검증기로 반드시 교차 확인한다.
- **벤치마크 리더보드를 볼 때 모델 축을 반드시 확인한다.** 모델이 명시되지 않은 하니스 순위는 내 환경에 그대로 옮기지 않는다.

## 마무리

FrontierHarness Eval v1.1은 "어떤 하니스가 최고인가"라는 질문을 "**어떤 모델에, 어떤 비용으로, 왜**"로 쪼갠다. 비용 수준은 모델이 정하지만, 모델을 고정해도 하니스가 비용을 몇 배씩 흔들고, 그 흔들림의 대부분은 하니스와 모델의 궁합에서 온다. 비싼 하니스가 더 잘 풀지도 않는다. 비용을 정말로 움직이는 건 스텝 수이고, 그 돈의 3분의 2는 통과하지 못한 실행으로 새고, 그중 상당수는 "다 했다"고 말한 실패다. 개발자에게 남는 일은 분명하다. 모델을 바꿀 때 하니스도 다시 재 보고, 프롬프트 길이보다 루프 횟수를 줄이고, 에이전트의 완료 선언을 믿지 말고 검증하는 것이다.

### 더 읽어보기

- [원문 — Introducing FrontierHarness Eval v1.1 (Runta, Shilin Zhu)](https://runta.com/blog/introducing-frontierharness-eval-v1-1/) · [FrontierHarness 대시보드](https://frontierharness.org/) · [v1.0 결과 글](https://runta.com/blog/introducing-frontierharness-eval/) · [Harbor](https://github.com/harbor-framework/harbor)
- [Hacker News 토론 — "What is the best harness for each model?"](https://news.ycombinator.com/item?id=50532191)
- [GPT-6 Astra: 하니스가 곧 제품이다](/2026/09/08/gpt6-astra-harness-is-the-product.html) — 같은 모델이 하니스에 따라 크게 갈린다는 주장. 이 글은 그것을 비용 축과 다섯 모델로 확장한다
- [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html) — "하니스"라는 용어의 정의. 이 벤치마크가 비교하는 대상이 무엇인지 정리해 준다
- [3단어 상태 표시에 지출 16%: Claude Code agent_summary 호출 분석](/2026/10/30/claude-code-agent-summary-token-cost.html) — 컨텍스트 재전송이 비용을 만든다는 같은 원리를 하니스 내부 호출 하나로 보여 준다
- [같은 능력, 다른 행동: MCP와 CLI 인터페이스는 에이전트의 결정을 바꾼다](/2026/10/31/mcp-vs-cli-matched-interfaces-agent-behavior.html) — 도구 인터페이스 표현이 궤적과 토큰 비용을 바꾼다는 통제 실험. "셸 하나" 관찰과 함께 읽을 만하다
- [MaxxBench가 보여 준 코딩 에이전트의 '벤치맥싱'](/2026/11/11/why-maxxbench-coding-agent-task-adaptation.html) — reward hacking과 "채점자 추측", 자신만만한 실패를 다룬 또 하나의 코딩 에이전트 벤치마크
- [Loop Engineering](/2026/06/19/loop-engineering.html) — 에이전트 루프를 설계 대상으로 보는 관점. "스텝을 줄여라"는 결론의 설계 측 맥락
