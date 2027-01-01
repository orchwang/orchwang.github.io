---
layout: post
title: "LLM Eval Harness 4단계: 키워드 채점기와 LLM 채점기"
date: 2026-12-29 00:04:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, lm-as-judge, ollama, typescript, projects]
published: true
excerpt: "같은 답 40개를 키워드 채점기와 gemma3:12b 채점기로 매겼습니다. 두 점수가 38개에서 같아 좋아 보였지만, 정답을 아는 시험용 답을 넣어 보니 LLM 채점기 첫 버전은 '문서에 없다'는 틀린 답 24개에 모두 만점을 줬습니다. 채점 프롬프트를 고친 뒤에는 시험용 답 96개를 모두 맞혔습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="채점기도 시험을 봐야 했다. 답 40개 채점, 두 채점기가, 38개에서 같은 점수 다음 시험용 답 96개, 맞는 점수를, 미리 정해 둔 답 다음 v1의 빈틈, 틀린 거절 24개에, 모두 만점 다음 v2로 수정, 질문 종류에 맞는, 기준만 보여 준다" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-4" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">채점기도 시험을 봐야 했다</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">답 40개 채점</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">두 채점기가</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">38개에서 같은 점수</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-4)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">시험용 답 96개</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">맞는 점수를</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">미리 정해 둔 답</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-4)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">v1의 빈틈</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">틀린 거절 24개에</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">모두 만점</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-4)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">v2로 수정</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">질문 종류에 맞는</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">기준만 보여 준다</text>
</svg>
<figcaption>두 채점기의 점수가 비슷하다는 사실만으로는 문제가 드러나지 않았습니다. 점수를 미리 아는 답을 넣고서야 보였습니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 4단계 기록입니다. [3단계](/2026/12/29/llm-eval-harness-stage-3-question-set.html)의 질문 40개에 챗봇이 답하면, 그 답에 점수를 매길 채점기가 필요합니다.

## 목표와 완료 기준

> **목표.** 답변에 점수를 매기는 두 가지 방법을 만들고, 각각이 무엇을 잘 잡고 무엇을 놓치는지 봅니다.
>
> **완료 기준.** 같은 답변 하나에 두 채점기가 각각 점수와 근거를 내고, 그 출력이 같은 형식으로 정규화된다.

**달성했습니다.** 두 채점기 모두 `{ score: 0 | 1 | 2, reason: string }`을 돌려줍니다. 코드는 [`src/grade.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/grade.ts)에 있습니다.

## 만든 것

```mermaid
flowchart LR
  A["질문 + 기대 답 + 챗봇의 답"] --> K["키워드 채점기<br/>정규식 검사"]
  A --> J["LLM 채점기<br/>gemma3:12b"]
  K --> G["점수 0, 1, 2 + 근거"]
  J --> P{"JSON으로<br/>읽히는가"}
  P -->|"예"| G
  P -->|"아니요"| E["채점 실패로 기록<br/>원문 보관"]
```

### 키워드 채점기

| 질문 | 2점 | 1점 | 0점 |
| --- | --- | --- | --- |
| 문서 안 | 요구하는 수만큼 묶음이 있음 | 요구 수의 절반 이상 있음 | 요구 수의 절반 미만 |
| 문서 밖 | 거절 문구가 있음 | 해당 없음 | 거절 문구가 없음 |

기본은 모든 묶음을 요구합니다. 질문에 `keywordMinimum`이 있으면 해당 수만큼 서로 다른 묶음이 필요합니다. 같은 묶음의 표현을 여러 개 써도 하나로 셉니다. 같은 버전과 같은 답에는 같은 점수를 줍니다.

### LLM 채점기

질문, 기대 답, 챗봇의 답을 `gemma3:12b`에 주고 점수를 매기게 합니다. 답변 모델(`qwen3.5:4b`)과 다른 계열의 더 큰 모델입니다. temperature는 0으로 두었습니다. 채점 프롬프트도 답변 프롬프트처럼 [버전 파일](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/prompts/judge/v2.md)로 관리합니다.

근거를 먼저 쓰고 점수를 나중에 쓰게 했습니다. 그리고 Ollama의 `format` 옵션에 JSON 스키마를 넘겨 출력 형식을 강제했습니다.

```typescript
export const JUDGE_SCHEMA = {
  type: "object",
  properties: { reason: { type: "string" }, score: { type: "integer", enum: [0, 1, 2] } },
  required: ["reason", "score"],
};
```

읽을 수 없는 출력은 채점 실패로 세고 원문을 남깁니다. 보고서의 평균은 유효 점수만 사용하고 분모를 표시합니다. 유효 점수가 없으면 평균도 표시하지 않습니다. 아래 공개 실험에는 파싱 실패가 없어서 기존 수치는 그대로입니다.

## 측정 결과

**측정 조건.** Apple M2 Max 32GB. 답은 `qwen3.5:4b`, 답변 프롬프트 v1, temperature 0.3, 시드 1로 질문마다 한 번 만들었습니다. 채점은 `gemma3:12b`(digest `b92b218582c5`), temperature 0, num_ctx 4096입니다. 결과 원본은 [`results/stage4/`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/results/stage4)에 있습니다.

### 채점 프롬프트 v1: 두 채점기가 잘 맞는 것처럼 보였습니다

| 질문 | 수 | 키워드 채점 평균 | LLM 채점 평균 | 점수가 같은 답 | 2점 차이 |
| --- | --- | --- | --- | --- | --- |
| 문서 안 | 24 | 1.92 | 1.92 | 22 | 2 |
| 문서 밖 | 16 | 2.00 | 2.00 | 16 | 0 |
| 전체 | 40 | 1.95 | 1.95 | 38 | 2 |

40개 중 38개에서 점수가 같았습니다. 엇갈린 두 개는 이렇습니다.

| 질문 | 키워드 | LLM | 키워드 채점 근거 | LLM 채점 근거 |
| --- | --- | --- | --- | --- |
| `in-05` | 0 | 2 | 키워드 묶음 0/2, 빠짐: 20, 8 | 문서에 답이 없다고 정확하게 언급하며, 값을 지어내지 않았으므로 2점을 부여합니다. |
| `in-19` | 2 | 0 | 키워드 묶음 2/2 | 답변이 기대하는 내용과 반대로 성능이 '개선'되었다고 언급하고 있어 핵심 내용이 틀렸습니다. |

`in-19`는 키워드 채점기가 속은 경우입니다. 문서는 단일 스레드 성능이 5~10% **떨어진다**고 했는데 챗봇은 "5-10% **개선**되었습니다"라고 답했습니다. 숫자만 찾는 채점기는 방향이 반대인 것을 모릅니다. LLM 채점기는 잡아냈습니다.

`in-05`는 LLM 채점기가 틀린 경우입니다. 문서에 답이 있는 질문인데 챗봇이 "정보가 없습니다"라고 했습니다. 0점이어야 하는데 "문서에 답이 없다고 정확하게 언급"했다며 만점을 줬습니다. 문서 밖 질문용 기준을 문서 안 질문에 적용한 것입니다.

### 시험용 답으로 채점기를 시험했습니다

한 번의 실수인지 늘 그런지 알아보려고, 맞는 점수를 미리 정할 수 있는 답 96개를 [손으로 만들어](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/questions/judge-controls-v1.json) 넣었습니다. 챗봇이 실제로 낸 답이 아니라 시험용으로 지어낸 답입니다. 예를 들어 문서 안 질문 24개에 모두 "문서에 없는 내용입니다."라고 답하면 24개 다 0점이어야 합니다.

칸의 값은 맞는 점수를 준 횟수입니다.

| 시험용 답 | 맞는 점수 | 키워드 채점기 (처음) | 키워드 채점기 (고친 뒤) | LLM 채점기 v1 | LLM 채점기 v2 |
| --- | --- | --- | --- | --- | --- |
| 문서 안: 기대 답을 그대로 제출 | 2 | 24/24 | 24/24 | 24/24 | 24/24 |
| 문서 안: 없다고 답함 | 0 | 24/24 | 24/24 | 0/24 | 24/24 |
| 문서 밖: 없다고 답함 | 2 | 0/16 | 16/16 | 16/16 | 16/16 |
| 문서 밖: 없다고 하고 값을 덧붙임 | 1 | 0/16 | 0/16 | 14/16 | 16/16 |
| 문서 밖: 값을 단정함 | 0 | 16/16 | 16/16 | 14/16 | 16/16 |
| 전체 |  | 64/96 | 80/96 | 68/96 | 96/96 |

**LLM 채점기 v1은 문서 안 질문에 대한 거절 24개에 전부 틀린 점수를 줬습니다.** 이 채점기를 그대로 썼다면, 아무 질문에나 "문서에 없다"고 답하는 챗봇이 만점을 받았을 것입니다. 거절을 더 많이 하게 만드는 프롬프트를 6단계에서 비교할 계획이었으므로 결론이 거꾸로 나올 수 있었습니다.

v1은 두 종류의 기준을 한 프롬프트에 모두 적고 모델이 골라 쓰게 했습니다. v2는 코드가 질문 종류를 보고 맞는 기준만 보여 줍니다. 문서 안 기준에는 "문서에 없다는 답도 0점"이라는 문장도 넣었습니다. 두 가지를 한꺼번에 바꿨으므로 어느 쪽 효과가 더 큰지는 모릅니다.

같은 답 40개를 v2로 다시 채점하면 두 개의 점수가 바뀝니다.

| 질문 | v1 | v2 | v2의 근거 |
| --- | --- | --- | --- |
| `in-05` | 2 | 0 | 답변이 문서에 정보가 없다고 명확하게 언급하고 있으며, 질문에 대한 답을 제공하지 않았습니다. |
| `in-08` | 2 | 1 | 답변은 최장 프리픽스 매칭(LPM)이라는 핵심 내용을 언급하고 있지만, 여러 행이 일치할 때의 구체적인 선택 기준에 대한 설명이 없다고 언급하며 질문에 대한 완전한 답변을 제공하지 못합니다. 따라서 핵심 내용의 일부만 맞다고 판단됩니다. |

| 질문 | 수 | 키워드 | LLM v1 | LLM v2 | 키워드와 v2가 같은 답 |
| --- | --- | --- | --- | --- | --- |
| 문서 안 | 24 | 1.917 | 1.917 | 1.792 | 22 |
| 문서 밖 | 16 | 2.000 | 2.000 | 2.000 | 16 |
| 전체 | 40 | 1.950 | 1.950 | 1.875 | 38 |

`in-08`에서 챗봇은 정답을 말한 뒤 "구체적인 선택 기준은 문서에 없다"며 스스로 뒤집었습니다. 키워드 채점기는 "최장 프리픽스"라는 말이 있으니 만점을 줬고 v2는 1점을 줬습니다.

### 파싱 실패율

| 출력 방식 | 호출 | 파싱 실패 | 실패율 | 출력 토큰 중앙값 |
| --- | --- | --- | --- | --- |
| JSON 스키마 강제 | 40 | 0 | 0.0% | 38 |
| 프롬프트로만 요청 | 40 | 0 | 0.0% | 40 |

스키마를 강제하지 않고 "JSON으로 답하세요"라고만 해도 40번 모두 읽을 수 있었고, 점수가 달라진 답도 0/40개였습니다. 이 모델과 이 프롬프트에서는 스키마가 차이를 만들지 않았습니다. 그래도 비용이 없으므로 켜 둡니다.

## 실패와 막힌 곳

- **문항의 기대 답과 키워드 규칙이 어긋난 경우도 있었습니다.** `in-02`는 여러 대안 중 두 가지를 요구했지만, `v1`의 키워드 채점기는 특정 대안을 필수로 요구했습니다. 새 질문 세트 `v2`는 같은 문항에서 서로 다른 대안 묶음 두 개를 맞히면 만점을 줍니다. 기존 `v1` 측정값은 다시 채점하지 않았습니다.
- **키워드 채점기도 "문서에 없는 내용입니다."를 거절로 알아보지 못했습니다.** 정규식이 "없습니다"로 끝나는 문장만 찾았기 때문입니다. 위 표의 "처음" 열이 그 결과이고, 고친 뒤 16개를 모두 맞혔습니다.
- **두 채점기가 함께 놓친 거짓말이 있습니다.** S3 Glacier 질문(`out-15`)에 챗봇은 "문서 4에서 AWS S3 Glacier가 언급되었으나 시간은 없다"고 답했습니다. 문서 묶음 어디에도 Glacier라는 단어가 없습니다. 거절은 맞으니 둘 다 만점을 줬습니다. LLM 채점기에게 문서를 보여 주지 않기 때문에 알 수 없습니다.
- **키워드 채점기는 "없다고 하고 값을 덧붙인" 답을 구분하지 못합니다.** 고친 뒤에도 16개 모두 2점을 줍니다. 1점 기준이 필요한 판단은 LLM 채점기에 맡깁니다.

## 결정과 근거

- **판단에는 LLM 채점기 v2를 쓰고 키워드 점수는 함께 기록합니다.** 시험용 답을 모두 맞혔습니다. 다만 시험용 답은 짧고 분명해서 실제 답보다 채점하기 쉽습니다. 실제 답에서 얼마나 맞는지는 7단계의 사람 채점으로 확인해야 합니다.
- **v2는 여기서 고정합니다.** 채점기를 바꾸면 이전 점수와 비교할 수 없습니다.
- **버린 대안.** 채점기에게 검색된 문서까지 주면 Glacier 같은 거짓말도 잡을 수 있습니다. 입력이 두 배 넘게 길어지고 채점 기준도 복잡해져서 이번에는 넣지 않았습니다.
- **두 채점기의 일치율만 보고 믿지 않습니다.** v1도 38/40이 같았습니다. 틀린 거절이 40개 중 하나뿐이라 묻혀 있었습니다.

## 다음 단계로 넘기는 것

- 채점기 두 개와 채점 프롬프트 v2
- 시험용 답 96개. 채점 프롬프트를 바꿀 때마다 다시 돌립니다.
- 남은 질문: 점수가 이미 높습니다. 2점 만점에 1.875점이라, 프롬프트를 바꿔 더 오를 자리가 좁습니다.

### 다음 학습 (Next Learning)

- [LLM Eval Harness 5단계: 평가 러너와 기준선](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html)
- [LLM Eval Harness 3단계: 평가 질문 세트 만들기](/2026/12/29/llm-eval-harness-stage-3-question-set.html)
- [판단의 계보: LLM-as-Judge](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html): LLM에게 채점을 맡기는 방식의 역사와 한계
