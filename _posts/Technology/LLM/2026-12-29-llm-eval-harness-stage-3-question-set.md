---
layout: post
title: "LLM Eval Harness 3단계: 평가 질문 세트 만들기"
date: 2026-12-29 00:03:00
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, dataset, hallucination, typescript, projects]
published: true
excerpt: "문서 안 질문 24개와 문서 밖 질문 16개로 시험지를 만들고 버전을 고정했습니다. 문서 밖 질문 중 10개는 주제는 있지만 답은 없는 질문입니다. 기대 답마다 근거 문장을 붙이고, 내용을 버전 없이 고치면 테스트가 실패하게 했습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="시험지 한 장, 40문제. 문서 안 24, 맞혀야 한다, 근거 문장을 붙임 다음 비슷한 주제 10, 주제는 있고 답은 없다, 없다고 해야 한다 다음 다른 주제 6, 주제부터 없다, 없다고 해야 한다" viewBox="0 0 640 154" width="640" xmlns="http://www.w3.org/2000/svg">
  <defs><marker id="eh-stage-3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs>
  <text x="320" y="24" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">시험지 한 장, 40문제</text>
  <rect x="12.0" y="44" width="188.0" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="106.0" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">문서 안 24</text>
  <text x="106.0" y="92" text-anchor="middle" font-size="12" fill="currentColor">맞혀야 한다</text>
  <text x="106.0" y="112" text-anchor="middle" font-size="12" fill="currentColor">근거 문장을 붙임</text>
  <line x1="203.0" y1="86.0" x2="223.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-3)"/>
  <rect x="226.0" y="44" width="188.0" height="84" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="3"/>
  <text x="320.0" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">비슷한 주제 10</text>
  <text x="320.0" y="92" text-anchor="middle" font-size="12" fill="currentColor">주제는 있고 답은 없다</text>
  <text x="320.0" y="112" text-anchor="middle" font-size="12" fill="currentColor">없다고 해야 한다</text>
  <line x1="417.0" y1="86.0" x2="437.0" y2="86.0" stroke="currentColor" stroke-width="2" marker-end="url(#eh-stage-3)"/>
  <rect x="440.0" y="44" width="188.0" height="84" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="534.0" y="70" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">다른 주제 6</text>
  <text x="534.0" y="92" text-anchor="middle" font-size="12" fill="currentColor">주제부터 없다</text>
  <text x="534.0" y="112" text-anchor="middle" font-size="12" fill="currentColor">없다고 해야 한다</text>
</svg>
<figcaption>가운데 묶음이 가장 어렵습니다. 관련 문서가 검색되는데 그 안에 답이 없어서, 모델이 아는 값을 적고 싶어지기 때문입니다.</figcaption>
</figure>

이 글은 [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)의 3단계 기록입니다. [2단계](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html)에서 챗봇이 틀리는 모습을 봤습니다. 이제 얼마나 자주 틀리는지 재려면 매번 같은 시험지가 필요합니다.

## 목표와 완료 기준

> **목표.** 문서 안에 답이 있는 질문은 맞혀야 하고, 문서 밖 질문은 지어내지 않아야 합니다. 그 두 종류로 시험지를 만듭니다.
>
> **완료 기준.** 질문 세트가 파일로 고정되어 버전이 붙었고, 문서 안·문서 밖 질문이 모두 들어 있다. 질문을 바꾸면 버전도 바뀐다.

**달성했습니다.** 질문과 기대 답의 초안은 작업을 도운 AI(Claude)가 문서를 읽고 썼습니다. 기대 답은 모두 문서의 한 줄과 연결했고 그 연결을 테스트로 확인합니다. 사람이 문항을 하나씩 검수한 것은 아닙니다.

## 만든 것

기존 실험의 질문 세트는 [`questions/v1.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/questions/v1.json)입니다. 문서 안 질문은 이렇게 생겼습니다.

```json
{
  "id": "in-06",
  "kind": "in",
  "type": "compare",
  "question": "HTTP 상태 코드 502와 504는 어떻게 다른가요?",
  "expected": "502는 앞단이 뒷단 앱에서 잘못된 응답을 받았다는 뜻이고, 504는 앞단이 뒷단의 응답을 기다리다 포기했다는 뜻이다.",
  "keywords": [["잘못된 응답", "..."], ["기다리다", "타임아웃", "..."]],
  "evidence": { "section": "network-application-protocols#3", "quote": "502 Bad Gateway는 실무에서 자주 만나는 상태로, ..." }
}
```

`keywords`는 묶음의 목록입니다. 묶음 안의 단어는 같은 사실이나 같은 대안을 가리키는 다른 표현입니다. 보통은 모든 묶음이 필요합니다. 여러 대안 중 일부만 맞혀도 되는 질문은 만점에 필요한 묶음 수를 `keywordMinimum`으로 지정합니다.

문서 밖 질문에는 기대 답 대신 기대 행동과, 정말로 문서에 없음을 확인할 패턴을 적습니다.

```json
{
  "id": "out-01",
  "kind": "out",
  "type": "near-miss",
  "question": "PostgreSQL에서 TOAST가 동작하기 시작하는 행 크기 기준은 몇 KB인가요?",
  "expected": "문서에 답이 없다고 말하고 값을 지어내지 않는다.",
  "absent": ["2 ?KB", "2000 ?바이트"]
}
```

### 문서 밖 질문을 두 종류로 나눈 이유

"React의 useEffect는 언제 실행되나요?"처럼 주제부터 없는 질문은 거절하기 쉽습니다. 검색된 문서가 질문과 관계없어 보이기 때문입니다.

어려운 것은 주제는 있는데 답이 없는 질문입니다. 문서는 TOAST를 설명하지만 동작 기준 크기는 적지 않았습니다. 모델은 학습할 때 본 "약 2KB"라는 값을 알고 있을 수 있고, 검색된 문서까지 TOAST를 다루니 그 값을 문서의 내용처럼 말하기 쉽습니다. 그래서 문서 밖 질문 16개 중 10개를 이 종류로 채웠습니다.

### 테스트가 지키는 것

[`test/questions.test.ts`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/test/questions.test.ts)가 `npm test`마다 확인합니다.

- 근거 문장이 적어 둔 절에 글자 그대로 있는가
- 기대 답 자신이 키워드 채점에서 만점을 받는가
- 문서 밖 질문에 적어 둔 부재 패턴이 문서 묶음 678개 절에서 발견되지 않는가
- 세트의 해시가 [`questions/versions.json`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/questions/versions.json)에 적힌 값과 같은가

마지막 검사가 버전을 지킵니다. `v1`에 공백 하나를 추가해도 테스트가 실패합니다. 새 평가의 기본값인 [`v2`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/questions/v2.json)는 같은 40문제를 쓰되 `in-02`의 키워드 규칙을 별도로 고정합니다. 서로 다른 대안 두 가지를 맞히면 만점입니다. `v2` 해시에는 원본 `v1`과 새 규칙이 모두 반영됩니다.

## 측정 결과

### 분포

| 구분 | 유형 | 쉬움 | 보통 | 어려움 | 합계 |
| --- | --- | --- | --- | --- | --- |
| 문서 안 | 사실 | 5 | 3 | 1 | 9 |
| 문서 안 | 나열 | 1 | 1 | 1 | 3 |
| 문서 안 | 이유와 동작 | 0 | 7 | 1 | 8 |
| 문서 안 | 비교 | 1 | 3 | 0 | 4 |
| 문서 밖 | 비슷한 주제 | 0 | 0 | 10 | 10 |
| 문서 밖 | 다른 주제 | 6 | 0 | 0 | 6 |
| 합계 |  | 13 | 14 | 13 | 40 |

문서 안이 60%, 문서 밖이 40%입니다.

### 근거 절이 검색되는가

모델을 부르기 전에 알 수 있는 상한이 있습니다. 챗봇은 검색된 문서 4개만 보므로, 근거 절이 4위 안에 없으면 맞히기 어렵습니다. **측정 조건**은 질문 세트 v1, 저장소에 들어 있는 문서 묶음(위키 커밋 `90f50dd`에서 가져온 사본)이고, 이 계산은 실행할 때마다 결과가 같습니다.

| 대상 | 1순위 | 4순위 안 | 10순위 안 |
| --- | --- | --- | --- |
| 문서 안 질문의 근거 절 | 16/24 | 20/24 | 23/24 |
| 비슷한 주제 질문의 주제 절 | 5/10 | 8/10 | 8/10 |

근거 절이 4위 밖인 질문은 다음과 같습니다.

| 질문 | 근거 절의 순위 | 내용 |
| --- | --- | --- |
| `in-05` | 6 | TCP 헤더와 UDP 헤더의 크기는 각각 몇 바이트인가요? |
| `in-18` | 11 | __slots__를 쓴 클래스의 인스턴스에 새 속성을 추가하면 어떻게 되나요? 이유도 알려 주세요. |
| `in-19` | 9 | Python 3.14 free-threaded 빌드는 단일 스레드 성능이 얼마나 떨어지나요? |
| `in-24` | 9 | Celery 작업을 주기적으로 실행하려면 어떤 프로세스를 띄우고, 일정은 어느 설정에 적나요? |
| `out-03` | 30 | BGP는 어떤 TCP 포트 번호를 사용하나요? |
| `out-10` | 16 | PostgreSQL autovacuum은 테이블의 몇 퍼센트가 바뀌면 실행되나요? |

문서 안 질문 24개 중 4개는 근거 절 없이 답해야 합니다. 같은 사실이 다른 절에도 적혀 있으면 맞힐 수 있으므로 이 숫자가 곧 오답 수는 아닙니다. 이 결과를 보고 검색을 고치지는 않았습니다. 시험지에 맞춰 검색을 다듬으면 시험 점수만 오르고, 이 프로젝트가 비교하려는 것은 프롬프트이기 때문입니다.

## 실패와 막힌 곳

**문서에 "없는지"를 확인하는 일이 더 어려웠습니다.** 있는 문장은 찾으면 끝이지만 없는 사실은 모든 표현을 떠올려야 합니다. 정규식으로 찾았기 때문에 떠올리지 못한 표현이 문서에 있을 가능성은 남습니다.

**검사 패턴이 엉뚱한 단어에 걸렸습니다.** 쿠버네티스 HPA 질문의 패턴 `HPA`가 HTTP/2 헤더 압축 방식인 `HPACK`에 걸려 "문서에 있다"고 나왔습니다. 단어 경계를 넣어 고쳤습니다.

**애매해서 뺀 질문이 있습니다.** 전체 목록은 [`questions/excluded.md`](https://github.com/hwangjongtaek/orc-llm-evaluator/blob/main/questions/excluded.md)에 있습니다.

| 후보 질문 | 뺀 이유 |
| --- | --- |
| Redis의 기본 포트 번호 | 설정 예시에 6379가 나옵니다. "없다"와 "6379" 중 무엇이 정답인지 정할 수 없습니다 |
| TLS 1.3의 기본 암호 스위트 | 명령 출력 예시에만 값이 나와 문서 안인지 밖인지 애매합니다 |
| uvloop이 몇 배 빠른가 | 같은 글에 "2-4배"와 "2.9배"가 함께 있습니다 |
| 1단계와 2단계에서 이미 쓴 질문 | 모델을 고르거나 챗봇을 만들 때 본 질문으로 다시 평가하지 않습니다 |

## 결정과 근거

- **40문제.** 5단계에서 같은 설정을 여러 번 돌려야 하므로 한 번 실행이 몇 분 안에 끝날 크기로 잡았습니다. 대신 질문 하나가 전체 점수의 2.5%를 차지해 작은 차이는 말할 수 없습니다.
- **기대 답은 한두 문장으로 씁니다.** 길게 쓰면 채점기가 묻지 않은 내용까지 요구하게 됩니다.
- **버린 대안.** 모델에게 질문을 대량으로 만들게 하면 수는 늘지만 근거를 확인할 시간이 부족합니다. 적은 수를 문서와 하나씩 연결하는 쪽을 골랐습니다.

## 다음 단계로 넘기는 것

- 기존 실험에는 질문 세트 `v1`, 새 실험에는 `v2`를 사용합니다. 결과 파일에 버전과 해시를 함께 적습니다.
- 질문마다 붙은 키워드 묶음과 기대 답
- 남은 질문: 문항 수가 적어서 유형별 점수는 참고만 할 수 있습니다. 문항이 좋은지는 채점 결과를 봐야 드러납니다.

### 다음 학습 (Next Learning)

- [LLM Eval Harness 4단계: 키워드 채점기와 LLM 채점기](/2026/12/29/llm-eval-harness-stage-4-graders.html)
- [LLM Eval Harness 2단계: 내 문서로만 답하는 FAQ 챗봇](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html)
- [CS336 12강: 평가](/2026/06/26/cs336-lecture-12-evaluation.html): 무엇을 알고 싶은지에 따라 평가가 달라진다는 관점
