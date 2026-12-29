---
layout: post
title: "LLM Eval Harness 1단계: 로컬 모델 세 개를 비교하고 하나 고르기"
date: 2026-12-29 00:01:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, ollama, typescript, projects]
published: true
excerpt: "Ollama로 qwen3.5:4b, gemma3:4b, exaone3.5:2.4b를 같은 질문으로 30회씩 돌려 속도, 메모리, 한국어 품질을 비교하고, 미리 정한 규칙으로 답변 모델을 골랐습니다. 가장 빠른 모델은 뽑히지 않았고, num_ctx 설정이 모델에 따라 조용히 무시되거나 프롬프트를 잘라내는 것도 확인했습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="모델을 고르는 순서. 후보 3개, 서로 다른 계열, 2.4B~4B 다음 실행 관문, 오류 없이 끝나는가, 생각 출력이 없는가 다음 품질 관문, 30회 중 몇 번 통과, 1위와 3회 이내 다음 속도, 답변 하나의, 전체 시간" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">모델을 고르는 순서</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">후보 3개</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">서로 다른 계열</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">2.4B~4B</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-1)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">실행 관문</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">오류 없이 끝나는가</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">생각 출력이 없는가</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-1)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">품질 관문</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">30회 중 몇 번 통과</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">1위와 3회 이내</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-1)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">속도</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">답변 하나의</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">전체 시간</text>
</svg>
<figcaption>규칙을 먼저 적고 커밋한 뒤 측정했습니다. 품질 관문에서 두 모델이 탈락해 속도 비교까지 가지 않았습니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 1단계 기록입니다. 이 프로젝트는 로컬 모델로 작은 FAQ 챗봇을 만들고, 프롬프트를 바꿨을 때 좋아졌는지 나빠졌는지를 숫자로 판단하는 도구를 만듭니다. 이번 단계에서는 그 실험이 돌아갈 모델을 고릅니다.

## 목표와 완료 기준

> **목표.** 프로젝트의 모든 실험이 돌아갈 바닥을 깝니다. 가장 똑똑한 모델이 아니라, 반복 실험을 견딜 수 있는 모델을 고릅니다.
>
> **완료 기준.** 후보 모델을 같은 조건으로 돌려 보고, 하나를 고른 이유를 숫자와 함께 적을 수 있다.

**달성했습니다.** 후보 3개를 30회씩 돌렸고, 결과를 보기 전에 적어 둔 규칙에 따라 `qwen3.5:4b`를 골랐습니다.

## 만든 것

[Ollama](https://ollama.com)는 언어 모델을 내려받아 내 컴퓨터에서 실행하고 HTTP API로 쓰게 해 주는 프로그램입니다. 설치와 확인은 세 줄이면 됩니다.

```bash
brew install ollama
ollama serve                 # 127.0.0.1:11434에서 대기
ollama pull qwen3.5:4b
```

코드는 세 부분입니다.

- [`src/ollama.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/ollama.ts): `fetch`로 `/api/chat`을 부르는 작은 클라이언트입니다. 응답을 스트리밍으로 받아 첫 글자가 도착한 시각을 기록하고, Ollama가 돌려주는 토큰 수와 시간을 함께 남깁니다. 런타임 의존성은 없습니다.
- [`scripts/compare-models.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/scripts/compare-models.ts): 모델 3개에 같은 질문을 던지고 결과를 JSON으로 저장합니다.
- [`scripts/context-check.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/scripts/context-check.ts): 긴 프롬프트를 넣었을 때와 같은 시드로 반복했을 때의 동작을 확인합니다.

모델을 부르는 요청은 이렇게 생겼습니다.

```typescript
await request("/api/chat", {
  model,
  messages,
  options,          // temperature, seed, num_ctx, num_predict
  think: false,     // 답하기 전에 길게 생각하는 기능을 끈다
  stream: true,
  truncate: false,  // 프롬프트가 넘치면 자르지 말고 오류를 낸다
  shift: false,
});
```

용어를 짧게 정리합니다.

- **토큰**: 모델이 글을 읽고 쓰는 단위입니다. 한 토큰이 몇 글자인지는 모델마다 다릅니다.
- **temperature**: 다음 토큰을 고를 때의 무작위 정도입니다. 0이면 가장 그럴듯한 토큰만 고릅니다.
- **seed**: 무작위 선택의 출발점입니다. 같은 시드를 주면 같은 답이 나오기를 기대합니다.
- **num_ctx**: 모델이 한 번에 볼 수 있는 토큰 수의 한도입니다.

### 규칙을 먼저 적었습니다

숫자를 본 뒤에 기준을 정하면 마음에 드는 모델에 기준을 맞추게 됩니다. 그래서 [선택 규칙](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/results/stage1/selection-rule.md)을 측정보다 먼저 커밋했습니다.

1. 30회 호출이 모두 정상으로 끝나고 생각 출력이 없어야 합니다.
2. 30회 중 검사를 통과한 횟수가 1위보다 3회 넘게 적으면 탈락입니다.
3. 남은 모델 중 답변 하나의 전체 시간 중앙값이 가장 작은 모델을 고릅니다.
4. 차이가 10% 이내면 라이선스 제약이 적은 쪽을 고릅니다.

검사는 [질문 6개](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/questions/stage1-probes.json)로 합니다. 짧은 문서와 질문을 함께 주고, 꼭 있어야 할 단어가 답에 있는지, 문서에 답이 없을 때 없다고 말하는지, 한자나 가나가 섞이지 않는지를 정규식으로 봅니다.

## 측정 결과

**측정 조건.** Apple M2 Max, 메모리 32GB, Ollama 0.40.26, temperature 0.3, num_ctx 8192, num_predict 400. 질문 6개를 시드 5개로 돌려 모델마다 30회입니다. 라운드마다 모델 순서를 바꿨고, 한 번에 모델 하나만 메모리에 올렸습니다. 다른 앱이 함께 돌고 있었고, 실행 중 1분 평균 부하는 8.3 (5.9~10.1)이었습니다. 표의 값은 중앙값이고 괄호는 최솟값과 최댓값입니다.

| 모델 | digest 앞 12자리 | 양자화 |
| --- | --- | --- |
| `qwen3.5:4b` | `7f3251fa6878` | nvfp4 |
| `gemma3:4b` | `68ceab7e468a` | Q4_K_M |
| `exaone3.5:2.4b` | `13644fc3d28e` | Q4_K_M |

### 속도

| 모델 | 답변 하나의 전체 시간 | 첫 토큰까지 | 생성 속도 (tokens/s) | 생성 속도 (글자/s) | 답변 길이 (글자) |
| --- | --- | --- | --- | --- | --- |
| `qwen3.5:4b` | 0.67초 (0.26초~1.86초) | 0.20초 (0.14초~0.57초) | 59 (42~72) | 126 (101~269) | 52 (16~199) |
| `gemma3:4b` | 0.49초 (0.34초~1.32초) | 0.25초 (0.17초~0.47초) | 67 (52~81) | 106 (82~184) | 39 (9~166) |
| `exaone3.5:2.4b` | 0.74초 (0.31초~3.07초) | 0.11초 (0.08초~0.24초) | 90 (79~122) | 172 (149~368) | 151 (34~465) |

<figure class="post-figure">
<svg role="img" aria-label="답변 하나의 전체 시간. qwen3.5:4b 중앙값 0.67초, gemma3:4b 중앙값 0.49초, exaone3.5:2.4b 중앙값 0.74초" viewBox="0 0 640 208" xmlns="http://www.w3.org/2000/svg">
  <text x="320" y="22" text-anchor="middle" font-size="15" font-weight="700" fill="currentColor">답변 하나의 전체 시간</text>
  <line x1="190.0" y1="42" x2="190.0" y2="182" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="190.0" y="198" text-anchor="middle" font-size="12" fill="currentColor">0.00초</text>
  <line x1="370.0" y1="42" x2="370.0" y2="182" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="370.0" y="198" text-anchor="middle" font-size="12" fill="currentColor">1.54초</text>
  <line x1="550.0" y1="42" x2="550.0" y2="182" stroke="currentColor" stroke-opacity="0.18"/>
  <text x="550.0" y="198" text-anchor="middle" font-size="12" fill="currentColor">3.07초</text>
  <text x="178" y="72" text-anchor="end" font-size="13" fill="currentColor">qwen3.5:4b</text>
  <line x1="220.7" y1="68" x2="407.6" y2="68" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="268.4" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="251.6" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="306.1" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="355.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="258.1" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="249.3" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="267.9" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="243.1" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="296.4" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="407.6" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="249.3" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="220.7" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="259.6" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="276.9" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="305.2" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="359.6" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="227.9" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="228.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="258.6" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="221.2" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="299.3" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="404.4" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="230.9" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="271.9" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="288.4" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="280.0" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="306.1" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="394.7" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="248.9" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <circle cx="264.5" cy="68" r="4" fill="var(--accent-color)" fill-opacity="0.45"/>
  <line x1="268.1" y1="57" x2="268.1" y2="79" stroke="var(--accent-color)" stroke-width="4"/>
  <text x="632" y="72" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">0.67초</text>
  <text x="178" y="116" text-anchor="end" font-size="13" fill="currentColor">gemma3:4b</text>
  <line x1="230.0" y1="112" x2="344.6" y2="112" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="262.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="259.2" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="307.3" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="319.2" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="242.1" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="231.2" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="247.1" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="245.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="321.9" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="302.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="230.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="241.2" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="247.4" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="245.6" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="344.6" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="312.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="248.3" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="235.1" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="235.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="244.6" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="323.3" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="319.5" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="236.3" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="232.4" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="248.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="245.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="341.0" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="312.3" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="240.5" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="234.8" cy="112" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="247.3" y1="101" x2="247.3" y2="123" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="116" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">0.49초</text>
  <text x="178" y="160" text-anchor="end" font-size="13" fill="currentColor">exaone3.5:2.4b</text>
  <line x1="225.9" y1="156" x2="550.0" y2="156" stroke="var(--secondary-color)" stroke-width="2"/>
  <circle cx="228.2" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="256.9" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="338.1" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="454.6" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="259.2" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="324.1" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="230.6" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="246.9" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="313.6" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="550.0" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="256.2" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="312.4" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="228.9" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="258.5" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="361.4" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="474.9" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="247.1" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="293.7" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="227.3" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="253.5" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="322.3" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="544.1" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="260.2" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="483.4" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="225.9" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="256.1" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="353.2" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="541.4" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="255.9" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <circle cx="333.2" cy="156" r="4" fill="var(--secondary-color)" fill-opacity="0.45"/>
  <line x1="277.0" y1="145" x2="277.0" y2="167" stroke="var(--secondary-color)" stroke-width="4"/>
  <text x="632" y="160" text-anchor="end" font-size="13" font-weight="700" fill="currentColor">0.74초</text>
</svg>
<figcaption>점 하나가 호출 하나, 세로 막대가 중앙값이다. 모델마다 질문 6개를 시드 5개로 돌린 30회.</figcaption>
</figure>

초당 토큰 수는 `exaone3.5:2.4b`가 가장 높은데 답변 시간 중앙값은 가장 깁니다. 답을 길게 쓰기 때문입니다. 그래서 tokens/s로는 순위를 매기지 않았습니다. 토큰 하나의 길이도 모델마다 다르므로 글자 수 기준 속도를 함께 적었습니다.

### 메모리

| 모델 | `/api/ps`의 size | 프로세스 RSS | 프로세스 footprint | 모델을 올리는 시간 |
| --- | --- | --- | --- | --- |
| `qwen3.5:4b` | 4.8GB | 0.4GB | 5.0GB | 2.91초 (2.57초~3.21초) |
| `gemma3:4b` | 2.5GB | 4.2GB | 1.7GB | 2.33초 (1.81초~2.83초) |
| `exaone3.5:2.4b` | 1.7GB | 2.5GB | 0.8GB | 1.28초 (1.03초~1.54초) |

세 열이 서로 맞지 않습니다. `qwen3.5:4b`는 Ollama 안에서 MLX라는 실행 엔진으로 돌고, 나머지 둘은 llama.cpp로 돕니다. MLX는 메모리를 GPU용으로 잡아 RSS에 거의 나타나지 않고, llama.cpp는 모델 파일을 메모리에 연결해 쓰기 때문에 footprint에 다 나타나지 않습니다. 실제로 필요한 양은 두 값 중 큰 쪽에 가깝다고 보고, `qwen3.5:4b` 약 5.0GB, `gemma3:4b` 약 4.2GB, `exaone3.5:2.4b` 약 2.5GB로 정리했습니다. 이 해석은 추정입니다.

### 한국어 품질

| 질문 | 유형 | `qwen3.5:4b` | `gemma3:4b` | `exaone3.5:2.4b` |
| --- | --- | --- | --- | --- |
| `fact-port-range` | 사실 추출 | 5/5 | 5/5 | 5/5 |
| `fact-refused` | 사실 추출 | 3/5 | 5/5 | 1/5 |
| `explain-gil` | 설명 | 5/5 | 3/5 | 2/5 |
| `compare-flow-congestion` | 비교 | 4/5 | 0/5 | 5/5 |
| `refuse-near` | 거절(비슷한 주제) | 5/5 | 5/5 | 5/5 |
| `refuse-far` | 거절(다른 주제) | 5/5 | 5/5 | 2/5 |
| 합계 |  | **27/30** | **23/30** | **20/30** |

출력을 읽고 남긴 메모입니다. 이 메모는 작업을 도운 AI(Claude)가 읽고 적은 것이며 사람이 매긴 점수가 아닙니다.

- `qwen3.5:4b`: 내용은 대체로 맞지만 오타가 있습니다. "뮤텍스"를 "뮭스"로, "윈도"를 "윈드"로 썼습니다. 영어 단어 뒤 조사를 띄어 쓰는 버릇도 있습니다("GIL 은").
- `gemma3:4b`: 문장이 가장 짧고 자연스럽습니다. 대신 묻지 않은 세부 용어는 빼는 편입니다.
- `exaone3.5:2.4b`: 문장은 매끄럽지만 길고, 문서에 "방화벽이 막으면 timed out"이라고 적혀 있는데도 5번 중 4번 "Connection refused"라고 답했습니다.

### 라이선스

`ollama show --license`로 확인했습니다.

| 모델 | 라이선스 | 이 프로젝트에서 중요한 점 |
| --- | --- | --- |
| `qwen3.5:4b` | Apache 2.0 | 용도 제한이 없습니다 |
| `gemma3:4b` | Gemma Terms of Use | 구글의 이용 약관을 따라야 합니다 |
| `exaone3.5:2.4b` | EXAONE AI Model License 1.1-NC | 연구 목적만 허용하고 상업적 이용을 금지합니다 |

## 실패와 막힌 곳

### num_ctx를 줘도 지켜지지 않는 모델이 있습니다

문서를 프롬프트에 넣는 챗봇에서 가장 무서운 일은 문서가 조용히 잘리는 것입니다. 답이 틀렸을 때 모델 탓인지 잘린 탓인지 알 수 없기 때문입니다. 그래서 맨 앞에 비밀번호를 적은 긴 글을 num_ctx 2048로 보내 봤습니다.

| 모델 | 요청 방식 | HTTP 상태 | `prompt_eval_count` | 답변 또는 오류 |
| --- | --- | --- | --- | --- |
| `qwen3.5:4b` | `default` | 200 | 3634 | 7391 |
| `qwen3.5:4b` | `truncate:false` | 200 | 3634 | 7391 |
| `gemma3:4b` | `default` | 400 | 없음 | the prompt is longer than the context length currently avail |
| `gemma3:4b` | `truncate:false` | 400 | 없음 | request (4236 tokens) exceeds the available context size (20 |
| `exaone3.5:2.4b` | `default` | 200 | 1026 | 제가 제공한 텍스트에서 특정 비밀 번호를 직접적으로 언급하거나 명시하지 않았습니다. 텍스트의 내용만으로는 맨 |
| `exaone3.5:2.4b` | `truncate:false` | 400 | 없음 | the prompt is longer than the context length currently avail |

num_ctx 2048, temperature 0.

세 모델이 모두 다르게 움직였습니다.

- `qwen3.5:4b`는 한도 2048을 무시하고 3,634토큰을 다 읽었습니다. 답은 맞았지만 설정이 적용되지 않았다는 사실은 응답 어디에도 없습니다.
- `gemma3:4b`는 오류를 냈습니다.
- `exaone3.5:2.4b`는 기본 설정에서 앞부분을 잘라내고 1,026토큰만 읽은 뒤 정상 응답(200)을 돌려줬습니다. 비밀번호는 사라졌습니다.

그래서 두 가지를 정했습니다. 모든 요청에 `truncate: false`를 넣고, 응답의 `prompt_eval_count`(실제로 읽은 토큰 수)를 코드에서 다시 검사합니다. 서버가 한도를 지키지 않는 모델이 있으므로 두 번째 검사가 꼭 필요합니다.

### 시드를 고정해도 항상 같은 답이 나오지는 않았습니다

| 모델 | temperature | 시드 1을 3번 | 시드 1, 2, 3 |
| --- | --- | --- | --- |
| `qwen3.5:4b` | 0 | 서로 다른 답 2개 | 서로 다른 답 1개 |
| `qwen3.5:4b` | 0.3 | 서로 다른 답 1개 | 서로 다른 답 3개 |
| `gemma3:4b` | 0 | 서로 다른 답 1개 | 서로 다른 답 1개 |
| `gemma3:4b` | 0.3 | 서로 다른 답 1개 | 서로 다른 답 3개 |
| `exaone3.5:2.4b` | 0 | 서로 다른 답 1개 | 서로 다른 답 1개 |
| `exaone3.5:2.4b` | 0.3 | 서로 다른 답 1개 | 서로 다른 답 3개 |

`qwen3.5:4b`는 temperature 0에서도 첫 번째 답이 나머지와 달랐습니다. 모델을 처음 올린 직후의 호출이었습니다. 앞 요청에서 계산해 둔 값을 재사용하면 계산 순서가 달라져 결과가 조금 바뀔 수 있다고 짐작하지만 원인을 확인하지는 않았습니다. 이후 단계에서는 시드를 기록하되, 시드가 같으면 결과도 같다고 가정하지 않습니다.

### 검사 기준이 결과를 좌우했습니다

`gemma3:4b`가 잃은 7회 중 5회는 흐름 제어와 혼잡 제어를 비교하는 질문 하나에서 나왔습니다. 답은 틀리지 않았지만 제가 요구한 용어(rwnd, cwnd)를 쓰지 않았습니다. 이 요구를 빼고 세면 `gemma3:4b`와 `qwen3.5:4b`가 28회로 같아지고, 그러면 더 빠른 `gemma3:4b`가 뽑힙니다. 두 모델의 차이는 그만큼 작습니다.

`exaone3.5:2.4b`의 "거절하지 않음" 3회는 채점 쪽 실수입니다. "답변 드리기 어렵습니다"를 제 정규식이 거절로 알아보지 못했습니다. 맞게 세도 23회라서 탈락은 그대로입니다. 정규식은 4단계에서 고쳤고, 이 단계의 결과 파일은 처음 측정한 그대로 두었습니다.

### Homebrew가 python3도 바꿨습니다

`brew install ollama`는 의존성으로 Python 3.15를 함께 설치하면서 `/opt/homebrew/bin/python3`가 가리키는 버전을 3.14에서 3.15로 바꿨습니다. Python 버전에 기대는 작업이 있다면 설치 전에 확인하는 편이 좋습니다.

## 결정과 근거

- **답변 모델은 `qwen3.5:4b`입니다.** 30회 중 27회를 통과해 유일하게 품질 관문을 넘었습니다. 답변 시간 중앙값은 0.67초로 `gemma3:4b`의 0.49초보다 느리지만 규칙이 품질을 먼저 보게 되어 있습니다.
- **결과를 본 뒤 규칙을 바꾸지 않았습니다.** 비교 질문의 기준이 엄격했다는 사실은 위에 적었지만, 그 때문에 규칙을 고치면 규칙을 미리 정한 의미가 없습니다.
- **버린 후보.** `gemma3:4b`는 품질 관문에서 1회 차이로 탈락했습니다(4회 부족, 허용 3회). `exaone3.5:2.4b`는 문서에 있는 사실을 반복해서 틀렸고 라이선스도 가장 제한적입니다.
- **채점 모델은 `gemma3:12b`입니다.** 답변 모델과 계열이 다르고 더 큽니다. 같은 모델이 자기 답을 채점할 때 생기는 편향을 피하려는 것입니다.
- **모델을 바꾸지 않을 조건.** 태그와 digest를 결과 파일마다 기록하고, 둘 중 하나라도 달라지면 이전 실행과 비교하지 않습니다.

## 다음 단계로 넘기는 것

- 답변 모델 `qwen3.5:4b`(digest `7f3251fa6878`), temperature 0.3, num_ctx 8192
- Ollama 클라이언트 [`src/ollama.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/ollama.ts)
- 남은 질문: 짧은 문서 하나를 줬을 때의 품질만 봤습니다. 검색한 문서 여러 개를 함께 넣어도 이 정도로 답하는지는 아직 모릅니다.

### 다음 학습 (Next Learning)

- [LLM Eval Harness 2단계: 내 문서로만 답하는 FAQ 챗봇](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html)
- [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)
- [CS336 10강: 추론](/2026/06/26/cs336-lecture-10-inference.html): 토큰을 하나씩 생성할 때 시간이 어디에 쓰이는지
