---
layout: post
title: "LLM Eval Harness 8단계: 시간과 토큰이 쓰이는 곳"
date: 2026-12-29 00:08:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, performance, profiling, ollama, typescript, projects]
published: true
excerpt: "기준선의 단계별 시간 중 57.5%가 LLM 채점에 들었습니다. 짧은 근거를 순차로 쓰게 한 40답 실험에서 채점 시간이 30% 줄었고 점수 1건이 바뀌었습니다. 200답 재채점은 동시성 4에서 별도로 측정했습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="가장 큰 덩어리를 찾아 줄이기. 단계별 로그, 네 단계의 시간과, 토큰을 합산 다음 병목, LLM 채점이, 전체의 58% 다음 네 가지 시도, 동시 실행 2, 4, 짧은 근거, 둘 다 다음 점수 확인, 시험용 답 96개, 답 200개 재채점" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-8" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">가장 큰 덩어리를 찾아 줄이기</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">단계별 로그</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">네 단계의 시간과</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">토큰을 합산</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-8)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">병목</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">LLM 채점이</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">전체의 58%</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-8)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">네 가지 시도</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">동시 실행 2, 4</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">짧은 근거, 둘 다</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-8)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">점수 확인</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">시험용 답 96개</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">답 200개 재채점</text>
</svg>
<figcaption>빨라졌는지만 보지 않고 점수가 그대로인지 함께 확인했습니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 8단계 기록입니다. [6단계](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)에서 프롬프트 두 개를 비교하는 데 실행 10번, 약 50분이 들었습니다. 그 시간이 어디로 가는지 봅니다. [7단계](/2026/12/29/llm-eval-harness-stage-7-human-agreement.html)는 사람 채점이 남아 있고, 이 단계는 그 결과가 없어도 할 수 있습니다.

## 목표와 완료 기준

> **목표.** 한 번 실행에 걸리는 시간과 쓰이는 토큰이 생성과 채점 중 어디에 몰려 있는지 찾고, 반복 실험의 속도를 올릴 지점을 정합니다.
>
> **완료 기준.** 한 번의 평가 실행에 대해 단계별 시간·토큰 분포 표가 나오고, 가장 큰 병목 하나를 줄이는 시도를 해 봤다.

**달성했습니다.** 같은 답 40개를 순차로 다시 채점했을 때 채점 시간 중앙값이 30% 줄었습니다.

## 만든 것

러너는 문서 찾기, 답변 생성, 키워드 채점, LLM 채점의 시간을 `steps`에 남깁니다. 모델 호출은 실패한 시도도 포함합니다. 응답을 읽지 못한 시도의 토큰 수는 `null`로 적고, 보고서는 확인된 토큰만 더합니다.

```json
{ "question": "in-01", "name": "judge", "attempt": 2, "outcome": "completed", "startedAt": "...", "endedAt": "...", "ms": 5094, "promptTokens": 370, "outputTokens": 48 }
```

보고서에서 호출별 시간의 합계와 전체 실행 경과 시간은 별개입니다. 동시에 두 호출을 보내면 겹치는 구간이 호출별 합계에 두 번 들어갑니다.

- [`scripts/report-stage8.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/scripts/report-stage8.ts): 저장된 실행을 읽어 단계별로 합산합니다.
- [`scripts/judge-speed.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/scripts/judge-speed.ts): 저장된 답 40개를 여러 방식으로 다시 채점하며 시간을 잽니다. 답을 새로 만들지 않으므로 채점 방식만 달라집니다.

## 측정 결과

### 시간과 토큰의 분포

**측정 조건.** Apple M2 Max 32GB, 5단계 기준선 5회입니다. 답변 프롬프트 `v1`, 채점 프롬프트 `v2`, 순차 호출을 사용했고 호출 실패는 없었습니다. 시간은 회차별 단계 합계의 중앙값입니다. 괄호는 최솟값과 최댓값, 비율과 토큰은 5회 평균입니다.

| 단계 | 호출 | 걸린 시간 합계 | 시간 비율 | 입력 토큰 | 출력 토큰 |
| --- | --- | --- | --- | --- | --- |
| 문서 찾기 | 40 | 49ms (42ms~59ms) | 0.0% | 0 | 0 |
| 답변 생성 | 40 | 151.4s (143.5s~187.4s) | 42.5% | 39,831 | 4,837 |
| 키워드 채점 | 40 | 3ms (3ms~4ms) | 0.0% | 0 | 0 |
| LLM 채점 | 40 | 207.9s (203.3s~237.9s) | 57.5% | 16,097 | 1,963 |

**LLM 채점은 기록된 단계별 시간 합계의 57.5%였습니다.** 답변 생성은 입력과 출력 모두 채점의 두 배 넘는 토큰을 썼지만 더 빨랐습니다. 답변 모델은 4B, 채점 모델은 12B입니다. 모델 계열과 입력 형식도 다르므로 이 측정으로 모델 크기의 영향만 따로 계산할 수는 없습니다.

문서 찾기와 키워드 채점은 40문제를 합쳐도 0.1초가 안 됩니다.

| 질문 | 생성 시간 중앙값 | 채점 시간 중앙값 | 답변 출력 토큰 평균 | 채점 출력 토큰 평균 |
| --- | --- | --- | --- | --- |
| 문서 안 | 4.4s | 5.8s | 157 | 56 |
| 문서 밖 | 2.7s | 4.4s | 68 | 38 |

문서 안 질문이 문서 밖 질문보다 오래 걸립니다. 답이 두 배 넘게 길고, 채점 근거도 더 길게 씁니다.

### 채점 한 번의 안쪽

| LLM 채점 한 번의 구성 | 중앙값 |
| --- | --- |
| 전체 시간 | 4.9s |
| 입력을 읽는 시간 | 2.3s |
| 출력을 쓰는 시간 | 2.6s |
| 입력 토큰 | 372 |
| 출력 토큰 | 47.5 |

입력 372토큰을 읽는 데 2.3초, 출력 48토큰을 쓰는 데 2.6초가 걸립니다. 출력은 입력의 8분의 1인데 시간은 더 씁니다. 입력은 한꺼번에 계산할 수 있지만 출력은 한 토큰씩 차례로 만들어야 하기 때문입니다. 출력을 줄이는 것이 토큰 하나당 효과가 큽니다.

### 네 가지 시도

- **동시에 여러 개 채점하기.** 요청을 2개 또는 4개씩 함께 보냅니다.
- **채점 근거를 짧게.** "근거를 한두 문장으로"를 "근거를 열 단어 이내로"로 바꾼 [채점 프롬프트 v3](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/prompts/judge/v3.md)입니다.
- **둘 다.**

**측정 조건.** 시드 1 실행의 답 40개를 방식마다 4번씩 채점했습니다. 앞의 네 방식은 회차마다 순서를 바꿔 가며 쟀고, "v3, 동시에 4개"는 그 뒤에 이어서 쟀습니다. Ollama 서버는 모든 방식에서 `OLLAMA_NUM_PARALLEL=4`로 띄웠습니다. 이 시간대에는 다른 앱 때문에 부하가 높았습니다. 측정 직전 1분 평균 부하가 24.6 (11.9~40.0)이었습니다. 5단계 때는 8에서 12 사이였습니다.

| 채점 방식 | 반복 | 40개 채점 시간 | 바꾸기 전 대비 | 채점 한 번의 시간 | 출력 토큰 평균 | 평균 점수 | 점수가 달라진 답 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 바꾸기 전 (v2, 한 번에 1개) | 4 | 220.4s (212.0s~237.7s) | 0.0% | 5.2s | 48 | 1.900 (1.900~1.900) | 0개 |
| v2, 동시에 2개 | 4 | 206.4s (179.7s~213.4s) | -6.4% | 9.7s | 48 | 1.900 (1.900~1.900) | 0개 |
| v2, 동시에 4개 | 4 | 171.8s (154.2s~203.4s) | -22.0% | 16.5s | 48 | 1.900 (1.900~1.900) | 0개 |
| 근거를 짧게 (v3, 1개) | 4 | 154.2s (142.3s~160.4s) | -30.0% | 3.6s | 27 | 1.875 (1.875~1.875) | 1개 (`out-04`) |
| v3, 동시에 4개 | 4 | 157.1s (146.5s~166.3s) | -28.7% | 14.6s | 27 | 1.875 (1.875~1.875) | 1개 (`out-04`) |

<figure class="post-figure">
<svg role="img" aria-label="답 40개를 채점하는 시간. 바꾸기 전 (v2, 한 번에 1개) 중앙값 220s, v2, 동시에 2개 중앙값 206s, v2, 동시에 4개 중앙값 172s, 근거를 짧게 (v3, 1개) 중앙값 154s, v3, 동시에 4개 중앙값 157s" viewBox="0 0 640 296" xmlns="http://www.w3.org/2000/svg">
  <text x="320" y="22" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">답 40개를 채점하는 시간</text>
  <line x1="190.0" y1="42" x2="190.0" y2="270" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="190.0" y="286" text-anchor="middle" font-size="12" fill="currentColor">0s</text>
  <line x1="370.0" y1="42" x2="370.0" y2="270" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="370.0" y="286" text-anchor="middle" font-size="12" fill="currentColor">119s</text>
  <line x1="550.0" y1="42" x2="550.0" y2="270" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="550.0" y="286" text-anchor="middle" font-size="12" fill="currentColor">238s</text>
  <text x="178" y="72" text-anchor="end" font-size="13" fill="currentColor">바꾸기 전 (v2, 한 번에 1개)</text>
  <line x1="511.1" y1="68" x2="550.0" y2="68" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="525.1" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="511.1" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="522.4" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="550.0" cy="68" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="523.8" y1="57" x2="523.8" y2="79" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="72" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">220s</text>
  <text x="178" y="116" text-anchor="end" font-size="13" fill="currentColor">v2, 동시에 2개</text>
  <line x1="462.1" y1="112" x2="513.2" y2="112" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="496.4" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="462.1" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="508.6" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="513.2" cy="112" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="502.5" y1="101" x2="502.5" y2="123" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="116" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">206s</text>
  <text x="178" y="160" text-anchor="end" font-size="13" fill="currentColor">v2, 동시에 4개</text>
  <line x1="423.5" y1="156" x2="498.1" y2="156" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="450.6" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="423.5" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="449.7" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="498.1" cy="156" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="450.2" y1="145" x2="450.2" y2="167" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="160" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">172s</text>
  <text x="178" y="204" text-anchor="end" font-size="13" fill="currentColor">근거를 짧게 (v3, 1개)</text>
  <line x1="405.5" y1="200" x2="433.0" y2="200" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="416.1" cy="200" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="405.5" cy="200" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="433.0" cy="200" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="431.0" cy="200" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="423.6" y1="189" x2="423.6" y2="211" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="204" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">154s</text>
  <text x="178" y="248" text-anchor="end" font-size="13" fill="currentColor">v3, 동시에 4개</text>
  <line x1="411.9" y1="244" x2="441.9" y2="244" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="441.9" cy="244" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="411.9" cy="244" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="432.9" cy="244" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="423.1" cy="244" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="428.0" y1="233" x2="428.0" y2="255" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="248" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">157s</text>
</svg>
<figcaption>점 하나가 한 번의 측정, 세로 막대가 중앙값이다. 같은 답 40개를 순서를 바꿔 가며 반복 채점했다.</figcaption>
</figure>

**근거를 짧게 쓰는 방법이 가장 효과가 컸습니다.** 채점 시간 중앙값이 220초에서 154초로 줄었고, 네 번의 측정 범위가 바꾸기 전과 겹치지 않습니다.

### 점수는 그대로인가

빨라져도 점수가 달라지면 쓸 수 없습니다. 두 가지로 확인했습니다.

4단계의 시험용 답 96개를 v3로 채점했습니다.

| 시험용 답 | 맞는 점수 | 채점 v2 | 채점 v3 |
| --- | --- | --- | --- |
| 문서 안: 기대 답을 그대로 제출 | 2 | 24/24 | 24/24 |
| 문서 안: 없다고 답함 | 0 | 24/24 | 24/24 |
| 문서 밖: 없다고 답함 | 2 | 16/16 | 16/16 |
| 문서 밖: 없다고 하고 값을 덧붙임 | 1 | 16/16 | 16/16 |
| 문서 밖: 값을 단정함 | 0 | 16/16 | 16/16 |
| 전체 |  | 96/96 | 96/96 |

기준선 5개 실행의 답 200개는 `v3`를 동시에 4개씩 호출해 다시 채점했습니다. 비교 대상인 저장된 `v2` 채점은 순차 실행입니다. 프롬프트와 동시성이 모두 다르므로 아래 표는 `v3` 순차 설정의 200답 검증이 아닙니다.

| 시드 | v2 순차 평균 | v3 동시성 4 평균 | 차이 | 점수가 달라진 답 |
| --- | --- | --- | --- | --- |
| 1 | 1.900 | 1.875 | -0.025 | `out-04` 2→1 |
| 2 | 1.900 | 1.900 | +0.000 | 없음 |
| 3 | 1.850 | 1.850 | +0.000 | 없음 |
| 4 | 1.850 | 1.875 | +0.025 | `in-18` 1→2 |
| 5 | 1.900 | 1.875 | -0.025 | `out-05` 2→1 |

5개 실행의 평균은 1.880 → 1.875입니다. 가장 큰 차이가 0.025점으로 5단계의 변동 폭 0.050점보다 작습니다. 답 200개 중 3개의 점수가 바뀌었고 모두 1점 차이입니다.

## 실패와 막힌 곳

- **동시 실행은 기대보다 약했습니다.** 2개씩 보내면 6%, 4개씩 보내도 22%만 줄었습니다. 4개를 함께 처리하는 동안 채점 하나에 걸리는 시간이 5.2초에서 16.5초로 늘었습니다. GPU는 하나이고 요청들이 나눠 쓰기 때문입니다.
- **두 방법을 합쳐도 더 빨라지지 않았습니다.** v3를 하나씩 채점하면 154초, 4개씩 채점하면 157초입니다. 두 효과를 곱하면 120초쯤을 기대했는데 그렇지 않았습니다. 원인은 확인하지 못했습니다.
- **짧은 근거로는 채점 이유를 따지기 어렵습니다.** 시드 1의 `out-04` 답에 v3는 "추측한 값을 적었습니다"라며 1점을 줬습니다. 그 답에는 값이 없습니다. 근거가 한 줄뿐이라 어느 대목을 보고 그렇게 판단했는지 알 수 없습니다.
- **부하를 통제하지 못했습니다.** 순서를 섞어 영향을 나눴지만, 몇 퍼센트 차이는 이 환경에서 말할 수 없습니다. "동시에 2개"의 6%가 그렇습니다. 측정 범위가 바꾸기 전과 겹칩니다.

## 결정과 근거

- **다음 기준선의 후보는 `v3` 순차 채점입니다.** `--judge v3`로 고릅니다. 시드 1의 40답을 쓴 순차 실험에서는 채점 시간이 30% 줄었고 `out-04` 한 건이 2점에서 1점으로 바뀌었습니다. `v3` 순차로 나머지 네 시드까지 다시 채점하지는 않았습니다. 러너 기본값은 기존 `v2`를 유지합니다.
- **동시 실행은 쓰지 않습니다.** 이번 실험에서는 `v3` 순차의 154.2초보다 `v3` 동시성 4의 157.1초가 빠르지 않았습니다. `--judge-concurrency` 옵션은 남겨 뒀습니다.
- **전체 실행 시간은 약 18% 줄 것으로 계산합니다.** 약 360초 중 채점에서 66초가 빠집니다. 전체 실행을 처음부터 끝까지 다시 돌려 잰 값은 아닙니다.
- **채점 대상을 줄이지 않았습니다.** 키워드 채점기가 만점을 준 답을 건너뛰면 가장 빠르겠지만, 4단계의 `in-19`처럼 키워드 채점기가 속은 답을 놓치게 됩니다.

## 다음 단계로 넘기는 것

- 남은 일은 [7단계](/2026/12/29/llm-eval-harness-stage-7-human-agreement.html)의 사람 채점입니다. Claude로 다시 채점한 참고 결과는 있지만, 자동 채점이 사람의 판단과 맞는지는 아직 답하지 못했습니다.
- 지금까지의 답은 이렇습니다. 프롬프트를 바꿨을 때 **나빠진 것은 숫자로 잡을 수 있었습니다.** 6단계의 v3가 그 예입니다. 좋아진 것을 보여 주기에는 질문 세트가 너무 쉬웠습니다. 다음 질문 세트에는 지금 챗봇이 틀리는 유형의 질문이 더 필요합니다.

### 다음 학습 (Next Learning)

- [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)
- [LLM Eval Harness 6단계: 프롬프트 변경의 회귀 잡기](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)
- [CS336 10강: 추론](/2026/06/26/cs336-lecture-10-inference.html): 입력을 읽는 시간과 출력을 쓰는 시간이 다른 이유
