---
layout: post
title: "LLM Eval Harness 7단계: Claude로 다시 채점해 본 자동 채점기"
date: 2026-12-29 00:07:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, lm-as-judge, typescript, projects]
published: true
excerpt: "답 40개를 자동 점수를 모르는 Claude가 다시 채점했습니다. LLM 채점기와 37개가 같았지만 kappa는 0.37이었고, 두 자동 채점기가 함께 만점을 준 답 2개에서 오류와 누락이 나왔습니다. 사람 점수는 아직 없습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="자동 채점기를 다시 채점해 검사하는 순서. 답안지 40개, 순서를 섞음, 자동 점수를 숨김 다음 Claude 채점, 두 번, 따로, 0, 1, 2점 다음 일치율, 완전 일치, ±1, Cohen&#x27;s kappa 다음 결론, 무엇을 믿고, 무엇을 직접 볼까" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-7" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">자동 채점기를 다시 채점해 검사하는 순서</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">답안지 40개</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">순서를 섞음</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">자동 점수를 숨김</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-7)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">Claude 채점</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">두 번, 따로</text>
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
<figcaption>두 번째 칸은 원래 사람의 자리입니다. 이번에는 Claude가 채점했고, 사람 채점은 남아 있습니다.</figcaption>
</figure>

> **사람 점수가 아닙니다.** 이 글의 "Claude 점수"는 모두 AI(Claude)가 매겼습니다. 사람 채점은 아직 하지 않았습니다.

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 7단계 기록입니다. [6단계](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)의 판단은 채점기가 맞다는 가정 위에 있습니다. 이 단계에서 그 가정을 검사합니다.

## 목표와 완료 기준

> **목표.** 같은 답변 묶음에 직접 점수를 매기고, 자동 채점과 얼마나 일치하는지 봅니다.
>
> **완료 기준.** 일정 수 이상의 답변에 사람 점수를 매겼고, 키워드 채점기와 LLM 채점기 각각의 일치율과 어긋난 사례 목록이 나왔다.

**아직 달성하지 못했습니다.** 일치율과 어긋난 사례는 나왔지만 기준이 된 점수가 사람의 것이 아닙니다. 그래서 커리큘럼의 세 항목은 체크하지 않았습니다.

## 만든 것

- [`labels/rubric.md`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/labels/rubric.md): 0점, 1점, 2점의 기준표입니다. LLM 채점기와 같은 눈금을 씁니다.
- [`labels/sheet-v1.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/labels/sheet-v1.json): 채점할 답 40개입니다. 질문마다 저장된 실행 하나를 무작위로 골라 그 답을 넣고 순서를 섞었습니다.
- [`src/label.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/label.ts): 사람이 채점할 때 쓰는 CLI입니다. 답을 하나씩 보여 주고 점수를 받습니다. 자동 점수는 보여 주지 않습니다. 이어서 채점하거나 보고서를 만들 때 답안지의 내용 해시와 채점 차수가 일치해야 합니다.
- [`src/agreement.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/agreement.ts): 일치율을 계산합니다.
- [`labels/claude-pass-1.jsonl`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/labels/claude-pass-1.jsonl), [`claude-pass-2.jsonl`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/labels/claude-pass-2.jsonl): 이번에 Claude가 매긴 점수와 메모입니다.

### Claude가 채점한 방법

Claude 에이전트 둘이 따로 채점했습니다. 각자 답안지와 기준표만 받았고, 자동 점수와 상대의 점수, 원문은 보지 않도록 지시받았습니다. 두 번째 에이전트에게는 답의 순서를 다시 섞어 줬습니다. 하루를 두고 같은 사람이 다시 채점하는 원래 계획과는 다른 방식입니다.

```bash
npm run agreement:claude      # Claude 점수와 자동 점수의 일치율, 어긋난 사례
```

### kappa가 필요한 이유

두 사람이 답 100개를 채점했는데 둘 다 95개에 만점을 줬다고 하겠습니다. 서로 답을 보지 않고 아무렇게나 5개를 골라 감점했어도 90개쯤은 점수가 같습니다. 점수가 한쪽으로 쏠리면 단순 일치율은 이렇게 높게 나옵니다.

Cohen's kappa는 우연히 일치할 비율을 빼고 계산합니다. 다음과 같이 계산합니다.

```text
kappa = (실제 일치율 - 우연 일치율) / (1 - 우연 일치율)
```

1이면 완전히 일치하고, 0이면 우연과 같은 수준입니다. 두 채점자가 모두 한 점수만 썼다면 분모가 0이라 계산할 수 없고, 스크립트는 "계산 불가"라고 적습니다. 이 계산은 [작은 합성 데이터](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/test/agreement.test.ts)로 검사했습니다.

## 측정 결과

Claude 1차 점수를 기준으로 비교했습니다.

| 비교 대상 | 답 수 | 완전 일치 | ±1 이내 | Cohen's kappa |
| --- | --- | --- | --- | --- |
| 키워드 채점기 전체 | 40 | 95.0% | 100.0% | 0.49 |
| 키워드 채점기 문서 안 | 24 | 91.7% | 100.0% | 0.48 |
| 키워드 채점기 문서 밖 | 16 | 100.0% | 100.0% | 계산 불가 |
| LLM 채점기 전체 | 40 | 92.5% | 100.0% | 0.37 |
| LLM 채점기 문서 안 | 24 | 91.7% | 100.0% | 0.48 |
| LLM 채점기 문서 밖 | 16 | 93.8% | 100.0% | 0.00 |
| Claude 1차와 2차 | 40 | 97.5% | 100.0% | 0.85 |

전체 표는 [`results/stage7-claude/`](https://github.com/hwangjongtaek/orc-llm-evaluator/tree/main/results/stage7-claude)에 있습니다.

일치율은 90%를 넘는데 kappa는 낮습니다. Claude 1차는 40개 중 37개에 2점을 줬습니다. 이렇게 쏠리면 모두 2점을 주는 채점기도 일치율이 92.5%입니다. LLM 채점기의 일치율과 같은 값입니다. 그래서 이 표의 일치율만으로는 채점기가 좋다고 말할 수 없습니다.

답 하나의 영향도 큽니다. Claude 2차는 `a27` 하나만 1차와 다르게 채점했습니다. 2차를 기준으로 하면 키워드 채점기의 kappa는 0.49에서 0.38로, LLM 채점기는 0.37에서 0.30으로 내려갑니다. 키워드 채점기의 kappa가 더 높다는 것도 답 한 개 차이라 우열로 읽지 않습니다.

## 어긋난 사례

점수가 갈린 답은 네 개입니다. 여기서는 원문을 열어 확인했습니다.

| 답 | 질문 | 키워드 | LLM | Claude 1차 / 2차 | 원문과 대조한 결과 |
| --- | --- | --- | --- | --- | --- |
| `a04` | 일반 TLS와 mTLS의 차이 | 2 | 2 | 1 / 1 | 원문이 mTLS의 용도로 적은 서비스 메시 통신을 일반 TLS의 용도로도 적었습니다. |
| `a14` | `__slots__` 인스턴스에 새 속성을 추가하면 | 2 | 2 | 1 / 1 | 이유는 맞지만 원문과 기대 답에 있는 `AttributeError`가 빠졌습니다. |
| `a27` | POST 재시도의 중복 결제 막기 | 2 | 2 | 2 / 1 | 핵심인 멱등 키는 맞고, 멱등성을 설명한 문장이 어색합니다. |
| `a37` | DHCP 기본 임대 시간 | 2 | 1 | 2 / 2 | 덧붙인 설명이 원문에 있습니다. 지어낸 값이 아니므로 LLM 채점기의 감점이 틀렸습니다. |

### 두 자동 채점기가 함께 놓친 것

`a04`와 `a14`에는 두 자동 채점기가 모두 만점을 줬습니다. 키워드 채점기는 있어야 할 말만 찾으므로, 맞는 말 옆에 붙은 틀린 말을 볼 수 없습니다. LLM 채점기는 `a04`의 덧붙은 설명을 "추가적인 정보를 제공합니다"라고 긍정적으로 평가했습니다.

`a14`는 기준의 문제이기도 합니다. 키워드 목록은 "추가할 수 없"도 `AttributeError`와 같은 답으로 인정합니다. 기대 답 문장을 그대로 따르면 1점이고, 키워드 목록을 따르면 2점입니다. 어느 쪽이 맞는지는 사람이 정해야 합니다.

LLM 채점기는 기대 답만 받고 원문은 받지 않습니다. 그래서 기대 답에 없는 내용이 맞는지 확인할 근거가 없습니다. `a37`의 감점도 같은 이유로 보입니다.

반대로 [4단계](/2026/12/29/llm-eval-harness-stage-4-graders.html)에서 문제였던 "문서에 있는데 없다고 한 답"은 이번 답안지에 하나(`a17`) 있었고, 모두 0점을 줬습니다.

## 결정과 근거

자동 채점기를 어디까지 믿을지 임시로 정합니다. 사람 점수가 나오면 다시 봅니다.

| 판단 | 지금의 결론 |
| --- | --- |
| 문서에 있는데 "없다"고 답했는가 | 자동 채점을 씁니다. 시험용 답과 이번 답안지에서 모두 맞았습니다. |
| 긴 답에 틀린 설명이 섞였는가 | 직접 봅니다. 두 채점기가 함께 놓쳤습니다. |
| 기대 답의 일부가 빠졌는가 | 만점이어도 표본을 직접 봅니다. |
| 문서 밖 질문에서 1점이 나왔는가 | 답을 직접 읽습니다. 맞는 덧붙임도 감점할 수 있습니다. |

- **6단계의 결정은 바꾸지 않았습니다.** 답안지에는 여러 프롬프트의 답이 섞여 있고 질문마다 답이 하나뿐이라, 프롬프트끼리 비교하기에는 부족합니다.
- **채점기도 고치지 않았습니다.** 채점할 때 원문을 함께 주는 방법은 다음 실험의 후보입니다.

## 한계

- **사람의 판단과 맞는지는 모릅니다.** 이 결과는 다른 모델이 채점해도 비슷한 점수가 나온다는 것까지만 보여 줍니다. 모델들이 같은 방식으로 틀리면 이 방법으로는 드러나지 않습니다.
- **완전히 독립된 채점이 아닙니다.** 질문과 기대 답의 초안도 Claude가 썼습니다.
- **Claude 1차와 2차의 97.5%는 정확도가 아닙니다.** 같은 모델이 비슷하게 판단했다는 뜻입니다.
- **점수가 갈리지 않은 답은 원문과 대조하지 않았습니다.** 모두가 놓친 오류가 더 있을 수 있습니다.

## 다음 단계로 넘기는 것

- 남은 일: 사람의 1차 채점, 하루 이상 뒤 2차 채점, 사람 점수로 다시 계산한 일치율과 결론

### 다음 학습 (Next Learning)

- [LLM Eval Harness 8단계: 시간과 토큰이 쓰이는 곳](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html)
- [LLM Eval Harness 6단계: 프롬프트 변경의 회귀 잡기](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)
- [판단의 계보: LLM-as-Judge](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html)
