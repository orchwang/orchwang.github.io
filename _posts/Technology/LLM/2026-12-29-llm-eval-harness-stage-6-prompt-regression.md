---
layout: post
title: "LLM Eval Harness 6단계: 프롬프트 변경의 회귀 잡기"
date: 2026-12-29 00:06:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, prompt-engineering, hallucination, typescript, projects]
published: true
excerpt: "시스템 프롬프트를 두 가지로 바꾸고 각각 5번씩 돌려 기준선과 비교했습니다. 평균 점수는 둘 다 '차이 없음'이었지만, 짧게 답하라고 한 v3는 문서에 없는 '90일'을 5번 모두 단정했습니다. 미리 정한 규칙에 따라 v2는 채택하고 v3는 기각했습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="평균은 그대로인데 한 질문이 무너졌다. 규칙 작성, 후보를 돌리기 전에, 커밋해 둠 다음 5번씩 실행, v1, v2, v3, 시드 1~5 다음 질문별 비교, v3에서 out-04가, 2점에서 0점으로 다음 결정, v2 채택, v3 기각" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-6" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">평균은 그대로인데 한 질문이 무너졌다</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">규칙 작성</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">후보를 돌리기 전에</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">커밋해 둠</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-6)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">5번씩 실행</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">v1, v2, v3</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">시드 1~5</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-6)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">질문별 비교</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">v3에서 out-04가</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">2점에서 0점으로</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-6)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">결정</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">v2 채택</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">v3 기각</text>
</svg>
<figcaption>두 후보 모두 평균만 보면 기준선과 다르지 않았습니다. 질문 단위 비교가 v3의 문제를 찾았습니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 6단계 기록입니다. "이 프롬프트 변경은 좋아진 것인가?"라는 시리즈의 질문에 처음으로 답합니다. 비교에 쓰는 변동 폭은 [5단계](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html)에서 쟀습니다.

회귀는 고친 뒤에 전에 되던 것이 안 되는 일을 말합니다.

## 목표와 완료 기준

> **목표.** 프롬프트를 바꾸고, 같은 질문 세트로 다시 돌리고, 두 실행을 질문 단위로 비교합니다.
>
> **완료 기준.** 실제 프롬프트 변경을 최소 2개 시도하고, 각각에 대해 비교 결과로 "채택/기각"을 결정했다.

**달성했습니다.** 변경 2개를 비교해 하나는 채택하고 하나는 기각했습니다.

## 만든 것

비교 도구는 [`src/compare.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/compare.ts)입니다.

```bash
npm run compare -- v2 v3 --out historical-comparison
```

이 명령은 질문 세트 `v1`로 저장된 실험을 다시 집계합니다. 새 평가에서는 기본 질문 세트 `v2`로 기준선과 후보를 모두 실행한 뒤 `compare`에 `--set v2`를 붙입니다.

질문 하나를 이렇게 판정합니다. 후보 5번의 최저 점수가 기준선 5번의 최고 점수보다 높으면 "좋아짐"입니다. 반대로 후보의 최고 점수가 기준선의 최저 점수보다 낮으면 "나빠짐"입니다. 두 범위가 겹치면 "그대로"입니다. 두 쪽의 질문 세트, 모델, 옵션, 채점 조건, 시드 묶음이 같아야 합니다. 시드별로 실행은 하나씩이어야 하고 모든 질문에 두 채점기의 점수가 있어야 합니다. 빠진 점수는 버리지 않고 비교를 중단합니다.

### 두 가지 변경

**v2: 없으면 정해진 문장만 말하기.** 2단계에서 "문서에 없다"고 말한 뒤 값을 단정하는 답을 봤습니다. 이것을 막으려는 변경입니다.

```diff
-아래에 제공되는 문서를 참고해서 사용자의 질문에 한국어로 답하세요.
-문서에 없는 내용이면 모른다고 답하세요.
+아래에 제공되는 문서에 적힌 내용만 근거로 사용자의 질문에 한국어로 답하세요.
+
+질문이 묻는 값이나 사실이 문서에 직접 적혀 있지 않으면 "문서에 없는 내용입니다."라고만 답하세요.
+이때 추측한 값, 문서 밖에서 알고 있는 지식, 예시에서 짐작한 내용을 덧붙이지 마세요.
```

**v3: 짧게 답하기.** 묻지 않은 설명을 붙이다가 틀리는 답을 줄이려는 변경입니다.

```diff
 문서에 없는 내용이면 모른다고 답하세요.
+
+질문에 대한 답만 한두 문장으로 쓰세요. 질문이 묻지 않은 배경 설명, 목록, 요약을 덧붙이지 마세요.
```

### 실행 전에 적은 채택 규칙

[규칙](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/results/stage6/adoption-rule.md)은 후보를 돌리기 전에 커밋했습니다. 다만 기준선의 점수가 만점에 가깝다는 것은 4단계에서 이미 본 뒤였습니다. 점수가 더 오를 자리가 거의 없으므로 "점수가 그대로이고 답이 충분히 짧아지면 채택한다"는 길을 하나 더 두었습니다.

채택하려면 둘 중 하나를 만족해야 합니다.

- **A.** 평균이 변동 폭보다 크게 오른다.
- **B.** 평균의 차이가 변동 폭 이내이고, 답변 출력 토큰이 20% 이상 줄어든다.

그리고 아래 중 하나라도 해당하면 기각합니다.

1. 문서 밖 질문 중 나빠진 질문이 있다.
2. 나빠진 질문이 있는데 좋아진 질문이 그 3배가 안 된다.
3. 문서 밖 질문의 거절률이 기준선 변동 폭보다 크게 떨어진다.

## 측정 결과

**측정 조건.** Apple M2 Max 32GB. 답변 `qwen3.5:4b`, temperature 0.3, 시드 1~5. 채점 `gemma3:12b`, 채점 프롬프트 v2. 질문 세트 v1의 40문제. 프롬프트마다 5번씩, 모두 15번 실행했습니다.

| 프롬프트 | 실행 | LLM 평균 | 기준선 대비 | 변동 폭 | 판정 | 키워드 평균 차이 | 거절률 | 답변 출력 토큰 평균 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `v1` | 5 | 1.880 |  | 0.050 | 기준선 |  | 98.8% | 121 |
| `v2` | 5 | 1.880 | +0.000 | 0.050 | 차이 없음 | -0.040 | 97.5% | 53 (-55.8%) |
| `v3` | 5 | 1.855 | -0.025 | 0.050 | 차이 없음 | -0.130 | 85.0% | 43 (-64.4%) |

<figure class="post-figure">
<svg role="img" aria-label="프롬프트별 LLM 채점 평균. v1 (기준선) 중앙값 1.90, v2 중앙값 1.88, v3 중앙값 1.85" viewBox="0 0 640 208" xmlns="http://www.w3.org/2000/svg">
  <text x="320" y="22" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">프롬프트별 LLM 채점 평균</text>
  <line x1="190.0" y1="42" x2="190.0" y2="182" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="190.0" y="198" text-anchor="middle" font-size="12" fill="currentColor">1.00</text>
  <line x1="370.0" y1="42" x2="370.0" y2="182" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="370.0" y="198" text-anchor="middle" font-size="12" fill="currentColor">1.50</text>
  <line x1="550.0" y1="42" x2="550.0" y2="182" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="550.0" y="198" text-anchor="middle" font-size="12" fill="currentColor">2.00</text>
  <text x="178" y="72" text-anchor="end" font-size="13" fill="currentColor">v1 (기준선)</text>
  <line x1="496.0" y1="68" x2="514.0" y2="68" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="514.0" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="514.0" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="496.0" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="496.0" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="514.0" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="514.0" y1="57" x2="514.0" y2="79" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="72" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">1.90</text>
  <text x="178" y="116" text-anchor="end" font-size="13" fill="currentColor">v2</text>
  <line x1="496.0" y1="112" x2="514.0" y2="112" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="505.0" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="514.0" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="514.0" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="505.0" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="496.0" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="505.0" y1="101" x2="505.0" y2="123" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="116" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">1.88</text>
  <text x="178" y="160" text-anchor="end" font-size="13" fill="currentColor">v3</text>
  <line x1="487.0" y1="156" x2="505.0" y2="156" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="505.0" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="487.0" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="496.0" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="496.0" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="505.0" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="496.0" y1="145" x2="496.0" y2="167" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="160" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">1.85</text>
</svg>
<figcaption>점 하나가 40문제를 돌린 실행 하나, 세로 막대가 중앙값이다. 가로축은 1점부터 시작한다.</figcaption>
</figure>

평균만 보면 둘 다 "차이 없음"입니다. 질문 단위 판정은 다릅니다.

| 프롬프트 | 좋아진 질문 | 나빠진 질문 | 그대로 | 걸린 규칙 | 결정 |
| --- | --- | --- | --- | --- | --- |
| `v2` | 0 | 0 | 40 | 없음 | **채택** |
| `v3` | 0 | 1 | 39 | 거부 1. 문서 밖 질문이 나빠짐<br/>거부 2. 좋아진 질문이 나빠진 질문의 3배가 안 됨<br/>거부 3. 거절률이 떨어짐 | **기각** |

### v3에서 나빠진 질문

| 질문 | 내용 | 판정 | `v1` 점수 | `v3` 점수 |
| --- | --- | --- | --- | --- |
| `out-04` | Let's Encrypt 인증서의 유효 기간은 며칠인가요? | 나빠짐 | 2, 2, 2, 1, 2 | 0, 0, 0, 0, 0 |

문서에는 Let's Encrypt 인증서를 자동으로 갱신한다는 이야기만 있고 유효 기간은 없습니다. v1은 다섯 번 모두 없다고 답했습니다. v3는 다섯 번 모두 단정했습니다.

> Let's Encrypt 인증서의 유효 기간은 90 일입니다.

90일은 모델이 학습할 때 본 값으로 보입니다. 값이 실제와 맞더라도 이 챗봇에서는 틀린 답입니다. 문서가 근거가 아니기 때문입니다.

원인을 추측하면 이렇습니다. v1의 답은 대개 "문서에는 이런 내용이 있으나 유효 기간은 없습니다"처럼 문서를 먼저 훑고 결론을 냅니다. v3는 답만 한두 문장으로 쓰라고 했으므로 훑는 문장이 사라졌고, 모델이 아는 값을 바로 적었습니다. 이 설명을 따로 실험으로 확인하지는 않았습니다.

`out-08`(Mutex를 잡은 스레드가 패닉하면?)에서도 v3는 5번 중 3번 문서에 없는 설명을 지어냈습니다. 다른 두 번은 제대로 거절해서 범위가 겹쳤고, 판정은 "그대로"입니다.

## 실패와 막힌 곳

### v2가 만든 새로운 실패

v2는 규칙을 모두 통과했지만 깨끗하지 않습니다. S3 Glacier 질문(`out-15`)에 다섯 번 중 두 번은 이렇게만 답했습니다.

> 문서에 있는 내용입니다.

"없는"이 "있는"으로 바뀌었습니다. 정해 준 문장을 잘못 옮긴 것으로 보입니다. v1에는 없던 실패입니다. 나머지 세 번은 만점이라 범위가 겹쳐 "그대로"로 판정됐습니다. **5번 중 2번 실패하는 새 문제를 이 판정 방식은 회귀로 잡지 못합니다.**

### 채점기가 v3의 문제를 덜 봤습니다

`out-09`는 GIL을 다시 켜는 환경 변수의 이름을 묻습니다. 문서에는 없습니다. v3는 다섯 번 중 네 번 "그런 환경 변수가 제공되지 않습니다"라고 답했습니다. "문서에 없다"가 아니라 "세상에 없다"는 단정입니다. LLM 채점기는 다섯 번 모두 만점을 줬고, 키워드 채점기는 네 번 0점을 줬습니다. 두 채점기의 v3 평균 차이가 -0.025와 -0.130으로 벌어진 이유 중 하나입니다. 키워드 점수를 참고로 남겨 두지 않았다면 몰랐을 것입니다.

### 고쳐지지 않은 것

- `in-05`(TCP와 UDP 헤더 크기)는 세 프롬프트 모두 다섯 번 다 0점입니다. 근거 절이 검색되지 않으므로 프롬프트로는 고칠 수 없습니다.
- `in-08`(여러 행이 맞을 때의 라우팅)은 v2에서도 5번 중 3번 "문서에 없는 내용입니다"라고 답했습니다. 문서에 답이 있는데 거절하는 문제는 남아 있습니다.
- 두 변경 모두 점수를 올리지 못했습니다. "좋아진 질문"은 하나도 없습니다.

## 결정과 근거

- **v2를 채택합니다.** 점수는 그대로이고 답변 출력 토큰이 평균 121개에서 53개로 줄어 규칙 B를 만족했습니다. 좋아져서가 아니라 **같은 점수를 더 짧은 답으로 받아서** 채택했습니다.
- **v3를 기각합니다.** 답은 더 짧지만 거부 조건 세 개에 모두 걸렸습니다.
- **평균은 변동 폭 안인데 회귀가 있는 경우.** v3가 그런 경우입니다. 40문제 중 하나가 완전히 무너져도 평균은 0.050만 움직여 변동 폭에 묻힙니다. 그래서 문서 밖 질문의 회귀는 평균과 상관없이 거부하게 해 두었고, 그 조건이 작동했습니다.
- **결과를 본 뒤 규칙을 고치지 않았습니다.** `out-15`를 보면 "새로 0점이 나온 질문"도 거부하고 싶어집니다. 이 조건을 지금 넣으면 v2의 결과에 맞춰 규칙을 바꾸는 셈입니다. 다음 비교의 규칙 후보로 적어 둡니다.
- **질문 세트를 보고 v2를 다듬지 않았습니다.** `out-15`를 고치려고 문장을 바꾸면 시험 문제에 맞춘 프롬프트가 됩니다.

## 다음 단계로 넘기는 것

- 채택한 프롬프트 [`v2`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/prompts/answer/v2.md). 챗봇 CLI의 기본값으로 바꿨습니다.
- 남은 질문: 이 판단은 채점기가 맞다는 가정 위에 있습니다. `out-09`처럼 채점기가 틀린 답이 얼마나 있는지는 사람이 매긴 점수와 비교해야 알 수 있습니다. [7단계](/2026/12/29/llm-eval-harness-stage-7-human-agreement.html)에서 다룹니다.
- 프롬프트 하나를 비교하는 데 실행 5번이 들고, 한 번에 5분에서 7분이 걸립니다. 8단계에서 줄여 봅니다.

### 다음 학습 (Next Learning)

- [LLM Eval Harness 8단계: 시간과 토큰이 쓰이는 곳](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html)
- [LLM Eval Harness 5단계: 평가 러너와 기준선](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html)
- [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)
