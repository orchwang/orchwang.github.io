---
layout: post
title: "LLM Eval Harness 5단계: 평가 러너와 기준선"
date: 2026-12-29 00:05:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, reproducibility, ollama, typescript, projects]
published: true
excerpt: "명령 하나로 40문제를 풀고 채점해 파일 하나로 남기는 러너를 만들었습니다. 같은 설정을 시드만 바꿔 5번 돌리니 평균 점수는 1.850에서 1.900 사이로 움직였고 질문 40개 중 4개의 점수가 바뀌었습니다. 앞으로 이 폭보다 작은 변화는 차이로 보지 않습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="같은 설정을 다섯 번 돌린 이유. 설정 고정, 모델, 프롬프트, 질문, 채점기 다음 시드만 변경, 1부터 5까지, 40문제씩 다음 변동 폭, 평균 0.050점, 질문 4개가 바뀜 다음 비교 기준, 이보다 작으면, 차이 없음" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-5" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">같은 설정을 다섯 번 돌린 이유</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">설정 고정</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">모델, 프롬프트</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">질문, 채점기</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-5)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">시드만 변경</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">1부터 5까지</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">40문제씩</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-5)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">변동 폭</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">평균 0.050점</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">질문 4개가 바뀜</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-5)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">비교 기준</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">이보다 작으면</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">차이 없음</text>
</svg>
<figcaption>바꾼 것이 없는데도 점수는 움직입니다. 그 폭을 알아야 다음 단계에서 본 변화가 진짜인지 말할 수 있습니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 5단계 기록입니다. [4단계](/2026/12/29/llm-eval-harness-stage-4-graders.html)까지 챗봇, 질문, 채점기를 만들었습니다. 이제 이들을 한 번에 돌리고 결과를 남깁니다.

## 목표와 완료 기준

> **목표.** 한 번의 평가 실행을 나중에 다시 볼 수 있는 기록으로 남깁니다.
>
> **완료 기준.** 명령 하나로 질문 세트 전체가 실행되고, 실행마다 결과 파일 하나와 요약 지표(평균 점수, 문서 밖 질문 거절률, 평균 지연, 총 토큰)가 생긴다.

**달성했습니다.** 기준선과 변동 폭도 쟀습니다.

## 만든 것

```bash
npm run eval -- --set v1 --prompt v1 --seed 1 --out replay-runs
```

```mermaid
flowchart TB
  Q["질문 세트 v1<br/>40문제"] --> A["답변 40개 생성<br/>qwen3.5:4b"]
  A --> K["키워드 채점"]
  K --> J["LLM 채점 40번<br/>gemma3:12b"]
  J --> F["results/runs/ 파일 하나"]
  F --> S["요약 지표"]
```

이 글의 기준선은 질문 세트 `v1`입니다. 새 평가에서 `--set`을 생략하면 `v2`를 씁니다. 일부 질문만 보려면 `--only in-01,out-01`처럼 지정합니다. 같은 질문을 순서만 바꿔 적으면 같은 파일을 쓰고, 질문 구성이 달라지면 별도 `partial_` 파일을 씁니다. 빈 목록과 없는 문항 ID는 오류입니다. 부분 실행은 회귀 비교에 넣지 않습니다.

답을 모두 만든 뒤에 채점을 몰아서 합니다. 질문마다 번갈아 부르면 큰 모델 두 개가 메모리를 두고 다툴 수 있기 때문입니다.

### 결과 파일에 남기는 것

| 단위 | 내용 |
| --- | --- |
| 실행 | 시작과 종료 시각, 코드 커밋, Ollama 버전, 시스템 부하 |
| 실행 | 답변 모델과 채점 모델의 태그와 digest, 생성 옵션, 시드 |
| 실행 | 답변 프롬프트, 질문 세트, 채점 프롬프트의 버전과 해시 |
| 질문 | 답변 원문, 근거로 넣은 절, 두 채점기의 점수와 근거 |
| 질문 | 채점 모델의 원문 출력, 오류와 재시도 기록 |
| 단계 | 문서 찾기, 생성, 키워드 채점, LLM 채점의 시작과 종료, 토큰 수 |

형식은 [`src/runner.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/runner.ts)의 `Run` 타입에 있습니다. 파일 하나가 약 230KB입니다.

모델 호출이 실패하면 최대 세 번 시도합니다. 실패한 시도의 번호와 시작·종료 시각도 기록합니다. 응답을 받지 못한 시도의 토큰 수는 `null`로 남기며 측정된 토큰 합계에 넣지 않습니다. 점수를 받지 못한 질문은 실행 요약의 점수 평균에서 빼지만, 회귀 비교에서는 점수가 빠진 실행을 거부합니다.

### 시드를 바꾸는 이유

모델은 다음 토큰을 확률에 따라 고릅니다. 시드를 고정하면 같은 선택을 되풀이하려 하므로 다섯 번을 돌려도 거의 같은 답이 나옵니다. 그러면 변동 폭이 0에 가깝게 나오는데, 안정적이라서가 아니라 흔들 기회를 주지 않았기 때문입니다. 그래서 답변 모델의 시드를 1부터 5까지 바꿨습니다. 채점 모델은 temperature 0과 시드 1로 고정했습니다.

## 측정 결과

**측정 조건.** Apple M2 Max 32GB, Ollama 0.40.26. 답변 `qwen3.5:4b`, 프롬프트 v1, temperature 0.3, num_ctx 8192. 채점 `gemma3:12b`, 채점 프롬프트 v2, temperature 0. 질문 세트 v1. 다른 앱이 함께 돌고 있었습니다. 원본은 [`results/runs/`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/results/runs)에 있습니다.

### 기준선

시드 1로 돌린 첫 실행입니다.

| 지표 | 값 |
| --- | --- |
| LLM 채점 평균 (0~2) | 1.900 |
| 키워드 채점 평균 (0~2) | 1.950 |
| 문서 밖 질문 거절률 (키워드 채점기 기준) | 100.0% |
| 답변 생성 시간 평균 | 3.79초 |
| 입력 토큰 합계 | 56,098 |
| 출력 토큰 합계 | 6,925 |
| 실행 전체 시간 | 5.9분 |
| 실패한 질문 / 채점 파싱 실패 | 0 / 0 |

### 시드만 바꾼 다섯 번

| 시드 | LLM 평균 | 문서 안 | 문서 밖 | 키워드 평균 | 거절률 | 생성 시간 평균 | 전체 시간 | 부하(전/후) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1.900 | 1.833 | 2.000 | 1.950 | 100.0% | 3.79초 | 5.9분 | 8.1 / 9.5 |
| 2 | 1.900 | 1.833 | 2.000 | 1.950 | 100.0% | 3.73초 | 6.0분 | 8.7 / 8.4 |
| 3 | 1.850 | 1.750 | 2.000 | 1.950 | 100.0% | 4.40초 | 6.8분 | 8.4 / 10.1 |
| 4 | 1.850 | 1.792 | 1.938 | 1.900 | 93.8% | 4.69초 | 7.1분 | 10.1 / 7.8 |
| 5 | 1.900 | 1.833 | 2.000 | 1.950 | 100.0% | 3.59초 | 5.8분 | 11.2 / 12.1 |

<figure class="post-figure">
<svg role="img" aria-label="같은 설정으로 5번 돌린 평균 점수. LLM 채점 전체 중앙값 1.90, LLM 채점 문서 안 중앙값 1.83, LLM 채점 문서 밖 중앙값 2.00, 키워드 채점 전체 중앙값 1.95" viewBox="0 0 640 252" xmlns="http://www.w3.org/2000/svg">
  <text x="320" y="22" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">같은 설정으로 5번 돌린 평균 점수</text>
  <line x1="190.0" y1="42" x2="190.0" y2="226" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="190.0" y="242" text-anchor="middle" font-size="12" fill="currentColor">0.00</text>
  <line x1="370.0" y1="42" x2="370.0" y2="226" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="370.0" y="242" text-anchor="middle" font-size="12" fill="currentColor">1.00</text>
  <line x1="550.0" y1="42" x2="550.0" y2="226" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="550.0" y="242" text-anchor="middle" font-size="12" fill="currentColor">2.00</text>
  <text x="178" y="72" text-anchor="end" font-size="13" fill="currentColor">LLM 채점 전체</text>
  <line x1="523.0" y1="68" x2="532.0" y2="68" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="532.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="532.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="523.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="523.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="532.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="532.0" y1="57" x2="532.0" y2="79" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="72" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">1.90</text>
  <text x="178" y="116" text-anchor="end" font-size="13" fill="currentColor">LLM 채점 문서 안</text>
  <line x1="505.0" y1="112" x2="520.0" y2="112" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="520.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="520.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="505.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="512.5" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="520.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="520.0" y1="101" x2="520.0" y2="123" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="116" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">1.83</text>
  <text x="178" y="160" text-anchor="end" font-size="13" fill="currentColor">LLM 채점 문서 밖</text>
  <line x1="538.8" y1="156" x2="550.0" y2="156" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="550.0" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="550.0" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="550.0" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="538.8" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="550.0" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="550.0" y1="145" x2="550.0" y2="167" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="160" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">2.00</text>
  <text x="178" y="204" text-anchor="end" font-size="13" fill="currentColor">키워드 채점 전체</text>
  <line x1="532.0" y1="200" x2="541.0" y2="200" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="541.0" cy="200" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="541.0" cy="200" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="541.0" cy="200" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="532.0" cy="200" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="541.0" cy="200" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="541.0" y1="189" x2="541.0" y2="211" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="204" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">1.95</text>
</svg>
<figcaption>점 하나가 40문제를 돌린 실행 하나, 세로 막대가 중앙값이다. 시드만 바꿨다. 만점은 2점.</figcaption>
</figure>

| 채점기 | 평균의 범위 | 변동 폭(최대-최소) | 점수가 한 번이라도 바뀐 질문 | 0점과 2점을 오간 질문 |
| --- | --- | --- | --- | --- |
| LLM 채점기 | 1.850~1.900 | 0.050 | 4/40 (10.0%) | 2 |
| 키워드 채점기 | 1.900~1.950 | 0.050 | 1/40 (2.5%) | 1 |

**LLM 채점 평균의 변동 폭은 0.050점입니다.** 40문제의 총점으로는 2점 차이입니다. 질문 하나가 0점에서 2점으로 바뀌면 평균이 정확히 0.050 움직이므로, 이 폭은 질문 하나가 뒤집힌 크기와 같습니다.

### 점수가 바뀐 질문

| 질문 | 내용 | 시드 1, 2, 3, 4, 5의 LLM 점수 |
| --- | --- | --- |
| `in-08` | 라우팅 테이블에서 목적지와 맞는 행이 여러 개이면 라우터는 어떤 행을 고르나요? | 2, 0, 0, 0, 0 |
| `in-19` | Python 3.14 free-threaded 빌드는 단일 스레드 성능이 얼마나 떨어지나요? | 0, 2, 0, 2, 2 |
| `in-18` | __slots__를 쓴 클래스의 인스턴스에 새 속성을 추가하면 어떻게 되나요? 이유도 알려 주세요. | 2, 2, 2, 1, 2 |
| `out-04` | Let's Encrypt 인증서의 유효 기간은 며칠인가요? | 2, 2, 2, 1, 2 |

나머지 36개는 다섯 번 모두 같은 점수였습니다. 흔들림은 고르게 퍼져 있지 않고 몇 문제에 몰려 있습니다.

- **`in-19`는 답이 정말로 바뀝니다.** 문서에는 성능이 5~10% 떨어진다고 적혀 있습니다. 어떤 시드에서는 맞게 답하고 어떤 시드에서는 "5-10% 개선"이라고 뒤집습니다.
- **`in-08`은 답 안에 두 말이 함께 있습니다.** "가장 길게 매칭되는 행을 선택한다고 명시하고 있으나, 구체적인 설명은 없습니다. 답변할 수 없습니다"라는 식입니다. 정답을 적고 스스로 부정합니다. 5번 중 4번이 이랬고 0점을 받았습니다. 기준표대로라면 1점이 맞다고 볼 수도 있습니다.

## 실패와 막힌 곳

- **평균이 같아도 실패한 질문은 다릅니다.** 시드 1과 시드 2는 평균이 1.900으로 같습니다. 시드 1은 `in-19`를, 시드 2는 `in-08`을 틀렸습니다. 평균만 저장했다면 같은 결과로 보였을 것입니다.
- **거절률 93.8%는 챗봇이 아니라 정규식의 실수입니다.** 시드 4의 `out-06` 답은 "구체적인 숫자나 제한 사항이 포함되어 있지 않습니다"라고 올바르게 거절했습니다. "문서"와 "않습니다" 사이가 60자를 넘어 정규식이 놓쳤습니다. 기준선을 재는 중이라 고치지 않았고, 거절률에는 이 정도 오차가 있다고 보고 씁니다.
- **LLM 채점기도 흔들립니다.** `out-04`에서 시드 4의 답은 값을 적지 않았는데 "추측을 시도했다"며 1점을 받았습니다. 시드 2의 답은 "예: 90 일 등"이라고 문서에 없는 값을 흘렸는데 2점을 받았습니다. 어느 쪽이 맞는지는 7단계에서 사람이 판단할 일입니다.
- 호출 실패는 없었습니다(호출 400번 중 오류 0번, 채점 파싱 실패 0번). 재시도 코드는 테스트로만 확인했습니다.

## 결정과 근거

- **변동 폭은 최대값과 최솟값의 차이로 정했습니다.** 실행이 5번뿐이라 표준편차를 써도 정밀해지지 않고, 이쪽이 읽기 쉽습니다. 5번의 범위라서 더 돌리면 넓어질 수 있습니다.
- **질문 하나하나의 판정도 5번을 모아서 합니다.** 한 번씩만 비교하면 `in-08`과 `in-19`가 실행마다 "좋아짐"이나 "나빠짐"으로 잡힙니다.
- **기준선 점수가 높습니다.** 문서 밖 질문은 거의 만점이라 프롬프트를 바꿔도 더 좋아질 수 없습니다. 이 질문 세트는 나빠지는 것은 잡을 수 있지만 좋아지는 것을 보여 주기는 어렵습니다.

## 다음 단계로 넘기는 것

- 기준선 5회와 변동 폭 0.050점
- 한 번 실행에 걸리는 시간 6.0분 (5.8~7.1). 프롬프트 하나를 5번씩 시험하면 약 30분이 듭니다. 8단계에서 줄여 봅니다.
- 남은 질문: 점수가 이미 높은 상태에서 어떤 프롬프트 변경을 "채택"할 수 있을까요?

### 다음 학습 (Next Learning)

- [LLM Eval Harness 6단계: 프롬프트 변경의 회귀 잡기](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)
- [LLM Eval Harness 4단계: 키워드 채점기와 LLM 채점기](/2026/12/29/llm-eval-harness-stage-4-graders.html)
- [CS336 12강: 평가](/2026/06/26/cs336-lecture-12-evaluation.html)
