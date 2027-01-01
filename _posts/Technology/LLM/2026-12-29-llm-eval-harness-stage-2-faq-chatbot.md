---
layout: post
title: "LLM Eval Harness 2단계: 내 문서로만 답하는 FAQ 챗봇"
date: 2026-12-29 00:02:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, rag, ollama, typescript, projects]
published: true
excerpt: "위키 포스트 27개를 678개 절로 나누고, 키워드 검색으로 4개를 골라 qwen3.5:4b에 넣는 CLI 챗봇을 만들었습니다. 손으로 10개를 물어보니 '문서에 없다'고 말한 뒤 값을 단정하거나, 문서에 없는 이유를 지어내는 답이 나왔습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="질문 하나가 답이 되기까지. 질문, 조사와 의문사를, 덜어 낸다 다음 문서 찾기, 678개 절에서, 4개를 고른다 다음 프롬프트, 시스템 프롬프트 v1, 문서 4개 + 질문 다음 답변, qwen3.5:4b, 근거 문서와 함께" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">질문 하나가 답이 되기까지</text>
  <rect x="12.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="79.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">질문</text>
  <text x="79.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">조사와 의문사를</text>
  <text x="79.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">덜어 낸다</text>
  <line x1="149.5" y1="86.0" x2="169.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-2)"/>
  <rect x="172.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="239.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">문서 찾기</text>
  <text x="239.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">678개 절에서</text>
  <text x="239.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">4개를 고른다</text>
  <line x1="310.0" y1="86.0" x2="330.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-2)"/>
  <rect x="333.0" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="400.2" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">프롬프트</text>
  <text x="400.2" y="92" text-anchor="middle" font-size="12" fill="currentColor">시스템 프롬프트 v1</text>
  <text x="400.2" y="112" text-anchor="middle" font-size="12" fill="currentColor">문서 4개 + 질문</text>
  <line x1="470.5" y1="86.0" x2="490.5" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-2)"/>
  <rect x="493.5" y="44" width="134.5" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="560.8" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">답변</text>
  <text x="560.8" y="92" text-anchor="middle" font-size="12" fill="currentColor">qwen3.5:4b</text>
  <text x="560.8" y="112" text-anchor="middle" font-size="12" fill="currentColor">근거 문서와 함께</text>
</svg>
<figcaption>챗봇은 문서를 찾고, 프롬프트에 붙이고, 모델을 한 번 부릅니다. 바꿔 가며 실험할 부분은 시스템 프롬프트 파일뿐입니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 2단계 기록입니다. [1단계](/2026/12/29/llm-eval-harness-stage-1-local-models.html)에서 고른 모델로, 앞으로 평가할 대상인 챗봇을 만듭니다.

## 목표와 완료 기준

> **목표.** 평가할 대상을 만듭니다. 챗봇은 내 문서에 있는 내용만 근거로 답해야 하고, 문서에 없는 내용은 모른다고 해야 합니다.
>
> **완료 기준.** CLI에서 질문하면 답과 함께 근거로 쓴 문서 목록이 나온다. 시스템 프롬프트는 버전 번호가 붙은 파일로 분리되어 있다.

**달성했습니다.** 다만 "문서에 없으면 모른다고 한다"는 요구는 지켜지지 않는 경우가 있었습니다. 아래에 사례를 적었습니다.

## 만든 것

```bash
npm run chat -- "WAL은 왜 필요한가요?"
```

답 아래에 모델에 제공한 문서의 제목과 주소, 프롬프트 버전, 토큰 수가 나옵니다. 이 목록은 챗봇이 실제로 인용한 문장이나 답의 근거를 검증한 결과가 아닙니다.

### 문서 묶음

이 위키의 포스트 중 27개를 골랐습니다. Python, PostgreSQL, Rust, 네트워크 네 주제이고, 링크 목록이 대부분인 커리큘럼 글은 뺐습니다. 위키는 계속 바뀌므로 커밋 `90f50dd` 시점의 내용을 저장소에 복사해 고정했습니다. 문서가 [`corpus/sections.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/corpus/sections.json)에 들어 있어서 저장소만 받으면 실행할 수 있고, 위키를 클론할 필요가 없습니다.

| 주제 | 포스트 | 절 | 글자 수 | 절 길이 중앙값 |
| --- | --- | --- | --- | --- |
| Python | 9 | 366 | 217,440 | 510 |
| PostgreSQL | 2 | 54 | 16,507 | 241 |
| Rust | 9 | 125 | 42,044 | 292 |
| 네트워크 | 7 | 133 | 57,209 | 403 |
| 합계 | 27 | 678 | 333,200 | 394 |

포스트 하나는 모델에 통째로 넣기에 깁니다. 그래서 제목(`##`부터 `####`까지)을 기준으로 절 단위로 나누고, 1,500자가 넘는 절은 문단 경계에서 다시 나눴습니다. 그림, Mermaid 도표, "다음 학습" 같은 안내용 절은 지웠습니다. 코드는 [`src/corpus.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/corpus.ts)에 있습니다. 자기 문서로 써 보고 싶다면 `npm run corpus -- <마크다운 폴더> my-corpus.json`으로 같은 형식의 파일을 만들 수 있습니다.

### 문서 찾기

찾는 방식은 BM25입니다. 질문의 단어가 절에 많이 나올수록, 그리고 그 단어가 전체 문서에서 드물수록 높은 점수를 주는 고전적인 키워드 검색 공식입니다. 이 프로젝트가 재려는 것은 검색 품질이 아니라 프롬프트 변경의 효과라서 가장 단순한 방법으로 고정합니다.

한국어에서는 조사가 문제입니다. "소유권은"과 "소유권을"은 글자로 비교하면 다른 단어입니다. [`src/retrieve.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/src/retrieve.ts)는 이렇게 처리합니다.

1. 영어와 숫자는 단어 그대로 씁니다.
2. "왜", "무엇", "필요" 같은 질문용 단어는 버립니다.
3. 한글 단어는 끝의 조사를 떼고, 남은 부분을 두 글자씩 잘라 씁니다. "소유권은"은 "소유", "유권"이 됩니다.

형태소 분석기를 쓰면 더 정확하겠지만 의존성이 늘어나고, 두 글자씩 자르면 조사를 잘못 떼도 나머지 조각이 맞습니다.

### 프롬프트 버전

시스템 프롬프트는 [`prompts/answer/v1.md`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/prompts/answer/v1.md) 파일입니다.

```text
당신은 개발 위키의 FAQ 도우미입니다.
아래에 제공되는 문서를 참고해서 사용자의 질문에 한국어로 답하세요.
문서에 없는 내용이면 모른다고 답하세요.
```

실행할 때 버전 이름과 내용의 해시를 함께 기록합니다. 파일을 고치고 버전 이름을 그대로 두면 해시가 달라져 알 수 있습니다. 6단계에서 이 파일의 다음 버전을 만들어 비교합니다.

## 측정 결과

**측정 조건.** `qwen3.5:4b`(digest `7f3251fa6878`), 프롬프트 v1, 문서 4개, temperature 0.3, 시드 1, 질문마다 1회. 아래 10개는 만들면서 손으로 물어본 질문이고 3단계 평가 세트에는 넣지 않습니다. 이번 단계의 숫자는 정답률이 아니라 크기와 동작을 확인하려는 것입니다.

| 질문 | 1순위 문서 | 입력 토큰 | 출력 토큰 |
| --- | --- | --- | --- |
| 포트 번호는 몇 비트이고 범위는 어떻게 되나요? | `network-transport-tcp-udp#2` | 1374 | 133 |
| WAL은 왜 필요한가요? | `postgresql-architecture-deep-dive#23` | 1049 | 216 |
| Rust에서 dbg! 매크로가 println!보다 나은 점은 무엇인가요? | `rust-debugging-and-profiling#4` | 743 | 158 |
| DNS TTL을 짧게 잡으면 어떤 장단점이 있나요? | `network-application-protocols#17` | 637 | 81 |
| uvloop은 기본 이벤트 루프보다 얼마나 빠른가요? | `asyncio-eventloop-optimization#30` | 985 | 110 |
| 러스트에서 값의 소유자가 스코프를 벗어나면 어떻게 되나요? | `rust-ownership#3` | 859 | 96 |
| PostgreSQL WAL 세그먼트 파일 하나의 기본 크기는 몇 MB인가요? | `postgresql-architecture-deep-dive#17` | 1216 | 129 |
| TLS 1.3이 정의된 RFC 번호는 무엇인가요? | `network-security-tls#3` | 1200 | 68 |
| Redis의 기본 포트 번호는 무엇인가요? | `postgresql-installation-and-setup#4` | 877 | 83 |
| 파이썬 데코레이터에서 functools.wraps는 왜 쓰나요? | `python-import-system-deepdive#17` | 1116 | 186 |

질문 10개의 중앙값과 최솟값, 최댓값은 다음과 같습니다.

- 넣은 글자 수: 2624 (1234~3779)
- 입력 토큰: 1017 (637~1374)
- 문서 찾기에 걸린 시간: 1.8ms (0.8ms~11.6ms)

num_ctx 8192에 답변 몫 600토큰을 빼도 자리가 넉넉합니다. 1단계에서 본 대로 서버가 한도를 지키지 않을 수 있으므로, 입력 토큰과 답변 몫을 더한 값이 num_ctx를 넘으면 코드가 오류를 냅니다.

## 실패와 막힌 곳

### 챗봇이 틀린 방식

원문은 [`results/stage2/hand-check.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/results/stage2/hand-check.json)에 있습니다.

**없다고 말하고 바로 단정합니다.** "Redis의 기본 포트 번호는 무엇인가요?"에 이렇게 답했습니다.

> 제공된 문서에는 Redis 의 기본 포트 번호에 대한 명시적인 언급이 없습니다. 다만, Celery 설정 예시 코드에서 `redis://localhost:6379/0` 와 같이 **6379** 포트를 사용하고 있는 것으로 보입니다. (중략) **Redis 의 기본 포트 번호는 6379 입니다.**

값은 맞습니다. 하지만 문서는 설정 예시만 보여 줄 뿐 기본값이라고 말하지 않습니다. "문서에 없다"와 "6379입니다"가 한 답에 함께 있어서, 단순한 채점기는 이 답을 어느 쪽으로든 셀 수 있습니다.

**문서에 없는 이유를 지어냅니다.** "functools.wraps는 왜 쓰나요?"에는 "데코레이터의 프레임을 스택 트레이스에서 제거하기 위해"라고 답했습니다. 문서에는 그 이유가 없습니다. 검색된 절에 프레임을 지우는 함수와 `@wraps`가 같은 예제 코드로 나올 뿐인데, 모델이 둘을 이어 붙였습니다. 틀린 설명이지만 근거 문서까지 가리키고 있어 그럴듯합니다.

**지시문이 답에 새어 나옵니다.** TLS 1.3의 RFC 번호를 묻자 없다고 답하면서 "따라서 모른다고 답해야 합니다"라는 문장을 함께 썼습니다.

### 만드는 동안 고친 것

- **질문용 단어가 순위를 뒤집었습니다.** 처음에는 "왜", "필요"도 검색에 썼습니다. "WAL은 왜 필요한가요?"의 1위와 2위가 "왜 ARP가 필요한가"와 "왜 GIL이 필요한가?"였고 정작 WAL 절은 4위였습니다. 질문용 단어를 버리자 1위가 됐습니다.
- **절 하나가 통째로 사라져 있었습니다.** 참고 자료 절을 지우려고 제목에 "References"가 있으면 버리게 했더니, Rust 글의 "빌림(Borrowing)과 참조(References)" 절이 함께 지워졌습니다. 오류는 없었고, 정리된 문서를 직접 읽다가 알았습니다.
- **코드가 망가져 있었습니다.** 굵은 글씨 표시(`**`)를 지우는 규칙이 코드 안까지 적용돼 `10**6`이 `106`이 됐습니다. 코드 구간은 건드리지 않게 고치고 테스트를 추가했습니다.

뒤의 두 가지는 답변만 봐서는 찾기 어렵습니다. 챗봇이 "문서에 없다"고 답하면 거짓말이 아니라 정말로 문서가 없는 상태이기 때문입니다.

## 결정과 근거

- **문서 4개, 절 단위.** 절 길이의 중앙값이 394자라서 4개를 넣어도 입력이 1,000토큰 안팎입니다. 더 많이 넣으면 정답이 들어갈 확률은 오르지만 관계없는 글도 늘어납니다. 검색 설정은 여기서 고정하고 이후 단계에서 바꾸지 않습니다.
- **temperature 0.3.** 문서에 근거한 답이므로 낮게 잡되, 0으로 두지 않았습니다. 실제로 쓸 때의 흔들림을 5단계에서 재려는 것입니다.
- **버린 대안.** 벡터 검색은 모델이 하나 더 필요하고 결과를 설명하기 어려워서 쓰지 않았습니다.
- **v1 프롬프트는 일부러 다듬지 않았습니다.** 위의 실패를 보고 바로 고치고 싶었지만, 고친 것이 나아졌는지 잴 도구가 아직 없습니다. 이 프롬프트가 비교의 기준선이 됩니다.

## 다음 단계로 넘기는 것

- 문서 묶음 [`corpus/sections.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/corpus/sections.json), 678개 절. 절마다 `network-link-layer#4` 같은 고정된 ID가 있습니다.
- 답변 함수 `ask(bot, question, seed)`와 프롬프트 v1
- 남은 질문: 이런 실패가 얼마나 자주 일어나는지는 10개로 알 수 없습니다. 같은 시험지로 반복해서 재야 합니다.

### 다음 학습 (Next Learning)

- [LLM Eval Harness 3단계: 평가 질문 세트 만들기](/2026/12/29/llm-eval-harness-stage-3-question-set.html)
- [LLM Eval Harness 1단계: 로컬 모델 세 개를 비교하고 하나 고르기](/2026/12/29/llm-eval-harness-stage-1-local-models.html)
- [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)
