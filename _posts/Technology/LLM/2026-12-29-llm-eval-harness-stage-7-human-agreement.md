---
layout: post
title: "LLM Eval Harness 7단계: 사람 점수와 자동 채점의 일치율"
date: 2026-12-29 00:07:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, lm-as-judge, typescript, projects]
published: false
excerpt: "자동 채점기를 믿어도 되는지 확인하려고 채점 기준표, 점수를 숨긴 채점 CLI, 일치율 계산 스크립트를 만들고 답안지 40개를 고정했습니다. 사람 점수는 아직 없습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="자동 채점기를 사람이 검사하는 순서. 답안지 40개, 순서를 섞음, 자동 점수를 숨김 다음 사람 채점, 아직 없음, 0, 1, 2점 다음 일치율, 완전 일치, ±1, Cohen&#x27;s kappa 다음 결론, 무엇을 믿고, 무엇을 직접 볼까" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-7" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">자동 채점기를 사람이 검사하는 순서</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">답안지 40개</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">순서를 섞음</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">자동 점수를 숨김</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-7)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">사람 채점</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">아직 없음</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">0, 1, 2점</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-7)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">일치율</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">완전 일치, ±1</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">Cohen&#x27;s kappa</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-7)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">결론</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">무엇을 믿고</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">무엇을 직접 볼까</text>
</svg>
<figcaption>답안지까지 준비했습니다. 사람 채점과 그 뒤의 두 칸은 아직 비어 있습니다.</figcaption>
</figure>

> **미완성 초안입니다.** 사람이 매긴 점수가 아직 없습니다. "미측정"이라고 적은 곳은 채점을 마친 뒤 채웁니다. 모델이 매긴 점수로 대신하지 않습니다.

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 7단계 기록입니다. [6단계](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)의 판단은 채점기가 맞다는 가정 위에 있습니다. 이 단계에서 그 가정을 검사합니다.

## 목표와 완료 기준

> **목표.** 같은 답변 묶음에 직접 점수를 매기고, 자동 채점과 얼마나 일치하는지 봅니다.
>
> **완료 기준.** 일정 수 이상의 답변에 사람 점수를 매겼고, 키워드 채점기와 LLM 채점기 각각의 일치율과 어긋난 사례 목록이 나왔다.

**아직 달성하지 못했습니다.** 도구와 답안지는 준비됐고 사람 채점이 남았습니다.

## 만든 것

- [`labels/rubric.md`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/labels/rubric.md): 0점, 1점, 2점의 기준표입니다. LLM 채점기와 같은 눈금을 씁니다.
- [`labels/sheet-v1.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/labels/sheet-v1.json): 채점할 답 40개입니다. 질문마다 저장된 실행 하나를 무작위로 골라 그 답을 넣고 순서를 섞었습니다.
- `labels/key-v1.json`: 답마다 어느 실행에서 왔는지와 자동 점수가 들어 있습니다. 채점을 마칠 때까지 열지 않습니다.
- [`src/label.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/label.ts): 답을 하나씩 보여 주고 점수를 받는 CLI입니다.
- [`src/agreement.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/agreement.ts): 일치율을 계산합니다.

```bash
npm run label                 # 1차 채점. q로 멈추고 다시 실행하면 이어서 합니다
npm run label -- --pass 2     # 하루 이상 지난 뒤 2차 채점
npm run agreement             # 일치율과 어긋난 사례
```

CLI는 자동 점수와 프롬프트 버전을 화면에 보여 주지 않습니다. 자동 점수를 먼저 보면 그 점수에 끌려가기 때문입니다. 점수는 시각과 함께 한 줄씩 파일 끝에 붙습니다.

### kappa가 필요한 이유

두 사람이 답 100개를 채점했는데 둘 다 95개에 만점을 줬다고 하겠습니다. 서로 답을 보지 않고 아무렇게나 5개를 골라 감점했어도 90개쯤은 점수가 같습니다. 점수가 한쪽으로 쏠리면 단순 일치율은 이렇게 높게 나옵니다.

Cohen's kappa는 우연히 일치할 비율을 빼고 계산합니다. 다음과 같이 계산합니다.

```text
kappa = (실제 일치율 - 우연 일치율) / (1 - 우연 일치율)
```

1이면 완전히 일치하고, 0이면 우연과 같은 수준입니다. 두 채점자가 모두 한 점수만 썼다면 분모가 0이라 계산할 수 없고, 스크립트는 "계산 불가"라고 적습니다. 이 계산은 [작은 합성 데이터](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/test/agreement.test.ts)로 검사했습니다.

## 측정 결과

| 비교 대상 | 답 수 | 완전 일치 | ±1 이내 | Cohen's kappa |
| --- | --- | --- | --- | --- |
| 키워드 채점기 | 미측정 | 미측정 | 미측정 | 미측정 |
| LLM 채점기 | 미측정 | 미측정 | 미측정 | 미측정 |
| 사람 1차와 2차 | 미측정 | 미측정 | 미측정 | 미측정 |

채점하기 전에도 아는 것이 하나 있습니다. 5단계 기준선의 자동 점수는 대부분 2점입니다. 사람 점수도 그렇게 쏠리면 kappa는 답 몇 개의 차이로 크게 흔들립니다.

## 실패와 막힌 곳

사람 채점을 마친 뒤 적습니다.

## 결정과 근거

- **답 40개, 질문마다 하나.** 같은 질문의 답을 여러 개 넣으면 비슷한 답을 거듭 채점하게 됩니다.
- **사람 점수를 모델로 대신하지 않습니다.** 이 단계의 질문이 "모델 채점을 믿어도 되는가"이므로 다른 모델의 점수로는 답할 수 없습니다.
- **신뢰 범위 결론.** 미측정입니다.

## 다음 단계로 넘기는 것

- 남은 일: 1차 채점, 하루 이상 뒤 2차 채점, 일치율 계산, 결론

### 다음 학습 (Next Learning)

- [LLM Eval Harness 8단계: 시간과 토큰이 쓰이는 곳](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html)
- [LLM Eval Harness 6단계: 프롬프트 변경의 회귀 잡기](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)
- [판단의 계보: LLM-as-Judge](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html)
