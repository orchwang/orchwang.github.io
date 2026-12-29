---
layout: post
title: "LLM Eval Harness Project Curriculum: 로컬 LLM FAQ 챗봇과 평가 시스템 만들기"
date: 2026-11-17
categories: [Technology, LLM]
series: LLM-Eval-Harness-Project
tags: [llm, evaluation, lm-as-judge, ollama, typescript, projects, curriculum]
published: true
banner: wartable
excerpt: "로컬 LLM(Ollama)으로 내 위키 문서에 답하는 작은 FAQ 챗봇을 TypeScript로 만들고, 그 위에 평가 하네스를 얹는 프로젝트의 8단계 실행 로드맵입니다. '프롬프트를 바꿨을 때 좋아졌는지 나빠졌는지 숫자로 판단할 수 있는가'라는 질문에 답하기 위해, 단계마다 목표·만들 것·완료 기준·기록할 결과를 정해 둡니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="평가 하네스의 흐름. 위에서부터 평가 질문 세트(문서 안 질문과 문서 밖 질문, 3단계)가 FAQ 챗봇(Ollama 로컬 모델, 내 문서만 근거로 답함, 1·2단계)에 들어가고, 챗봇의 답변은 키워드 채점기와 LLM 채점기(4단계) 두 곳으로 갈라진다. 두 채점기 사이에는 자동 채점을 사람 점수와 맞춰 보는 일치율 확인(7단계)이 있다. 두 채점 결과는 실행 기록(답변·점수·채점 근거·지연 시간·토큰 사용량, 5·8단계)으로 모이고, 두 번의 실행 기록을 실행 A 대 실행 B로 비교해 좋아진 질문과 나빠진 질문을 가려낸다(6단계). 맨 아래에는 만들기 1~2, 재기 3~5, 믿기 6~8로 나뉜 8단계 도장 줄이 있다." viewBox="0 0 320 584" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>평가 하네스 — 질문 세트에서 챗봇·채점기·실행 기록을 거쳐 실행 비교까지, 그리고 8단계 지도</title>
  <defs>
    <marker id="eh-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="eh-hdr-arrow-sec" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--secondary-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">평가 하네스 — 질문에서 비교까지</text>
  <!-- question set (3) -->
  <rect x="12" y="38" width="296" height="48" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="160" y="58" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">평가 질문 세트</text>
  <text x="160" y="76" text-anchor="middle" font-size="12" fill="currentColor">문서 안 질문 · 문서 밖 질문</text>
  <rect x="276" y="29" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="290" y="42" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">3</text>
  <line x1="160" y1="88" x2="160" y2="108" stroke="currentColor" stroke-width="2" marker-end="url(#eh-hdr-arrow)"/>
  <!-- FAQ chatbot (1-2) -->
  <rect x="12" y="110" width="296" height="48" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="160" y="130" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">FAQ 챗봇</text>
  <text x="160" y="148" text-anchor="middle" font-size="12" fill="currentColor">Ollama 로컬 모델 · 내 문서만 근거</text>
  <rect x="262" y="101" width="42" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="283" y="114" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">1·2</text>
  <!-- answer splits to two graders -->
  <g fill="none" stroke="currentColor" stroke-width="2">
    <polyline points="160,160 160,176 82,176 82,192" marker-end="url(#eh-hdr-arrow)"/>
    <polyline points="160,176 238,176 238,192" marker-end="url(#eh-hdr-arrow)"/>
  </g>
  <text x="168" y="170" font-size="12" fill="currentColor">답변</text>
  <!-- graders (4) -->
  <rect x="12" y="196" width="140" height="52" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="82" y="218" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">키워드 채점기</text>
  <text x="82" y="237" text-anchor="middle" font-size="12" fill="currentColor">키워드 · 거절 문구</text>
  <rect x="120" y="187" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="134" y="200" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">4</text>
  <rect x="168" y="196" width="140" height="52" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="238" y="218" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">LLM 채점기</text>
  <text x="238" y="237" text-anchor="middle" font-size="12" fill="currentColor">의미 · 채점 근거</text>
  <rect x="276" y="187" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="290" y="200" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">4</text>
  <!-- scores flow down to the run record -->
  <line x1="82" y1="250" x2="82" y2="302" stroke="var(--secondary-color)" stroke-width="2" marker-end="url(#eh-hdr-arrow-sec)"/>
  <line x1="238" y1="250" x2="238" y2="302" stroke="var(--secondary-color)" stroke-width="2" marker-end="url(#eh-hdr-arrow-sec)"/>
  <!-- human check (7) -->
  <g stroke="var(--accent-color)" stroke-width="1.6" stroke-dasharray="4 3">
    <line x1="84" y1="274" x2="98" y2="274"/>
    <line x1="222" y1="274" x2="236" y2="274"/>
  </g>
  <rect x="98" y="258" width="124" height="32" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="6 3"/>
  <text x="160" y="279" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">사람 점수와 일치율</text>
  <rect x="200" y="250" width="22" height="16" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="211" y="262" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">7</text>
  <!-- run record (5, 8) -->
  <rect x="12" y="306" width="296" height="70" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="160" y="328" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">실행 기록 · 질문 단위</text>
  <text x="160" y="347" text-anchor="middle" font-size="12" fill="currentColor">답변 · 점수 · 채점 근거</text>
  <text x="160" y="365" text-anchor="middle" font-size="12" fill="currentColor">지연 시간 · 토큰 사용량</text>
  <rect x="262" y="297" width="42" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="283" y="310" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">5·8</text>
  <line x1="160" y1="378" x2="160" y2="404" stroke="currentColor" stroke-width="2" marker-end="url(#eh-hdr-arrow)"/>
  <text x="170" y="396" font-size="12" fill="currentColor">두 번 실행</text>
  <!-- regression comparison (6) -->
  <rect x="12" y="408" width="296" height="66" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="160" y="430" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">실행 A vs 실행 B</text>
  <polygon points="46,458 53,447 60,458" fill="var(--secondary-color)"/>
  <text x="66" y="458" font-size="12" font-weight="700" fill="currentColor">좋아진 질문</text>
  <polygon points="176,447 190,447 183,458" fill="var(--accent-color)"/>
  <text x="196" y="458" font-size="12" font-weight="700" fill="currentColor">나빠진 질문</text>
  <rect x="276" y="399" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="290" y="412" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">6</text>
  <!-- 8-stage stamp row -->
  <g stroke-width="2" fill="var(--bg-light)">
    <rect x="33" y="496" width="24" height="22" rx="2" stroke="currentColor"/>
    <rect x="63" y="496" width="24" height="22" rx="2" stroke="currentColor"/>
    <rect x="103" y="496" width="24" height="22" rx="2" stroke="var(--secondary-color)"/>
    <rect x="133" y="496" width="24" height="22" rx="2" stroke="var(--secondary-color)"/>
    <rect x="163" y="496" width="24" height="22" rx="2" stroke="var(--secondary-color)"/>
    <rect x="203" y="496" width="24" height="22" rx="2" stroke="var(--accent-color)"/>
    <rect x="233" y="496" width="24" height="22" rx="2" stroke="var(--accent-color)"/>
    <rect x="263" y="496" width="24" height="22" rx="2" stroke="var(--accent-color)"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="45" y="512">1</text>
    <text x="75" y="512">2</text>
    <text x="115" y="512">3</text>
    <text x="145" y="512">4</text>
    <text x="175" y="512">5</text>
    <text x="215" y="512">6</text>
    <text x="245" y="512">7</text>
    <text x="275" y="512">8</text>
  </g>
  <g stroke-width="2" fill="none">
    <polyline points="33,526 33,530 87,530 87,526" stroke="currentColor"/>
    <polyline points="103,526 103,530 187,530 187,526" stroke="var(--secondary-color)"/>
    <polyline points="203,526 203,530 287,530 287,526" stroke="var(--accent-color)"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="60" y="547">만들기</text>
    <text x="145" y="547">재기</text>
    <text x="245" y="547">믿기</text>
  </g>
  <text x="160" y="572" text-anchor="middle" font-size="12" fill="var(--text-light)">탭 숫자 = 단계 · 도장 = 돌려 보고 기록함</text>
</svg>
<figcaption>같은 질문 세트를 챗봇에 돌리고, 두 채점기의 점수를 질문 단위로 기록한 뒤, 두 실행을 비교해 프롬프트 변경이 좋아진 것인지 나빠진 것인지 가린다. 탭 숫자가 그 고리를 다루는 단계다.</figcaption>
</figure>

## 소개

LLM 챗봇을 만드는 일은 생각보다 금방 끝납니다. 문서를 넣고, 프롬프트를 쓰고, 답이 그럴듯하게 나오면 "된 것 같다"는 느낌이 듭니다. 문제는 그다음입니다. 프롬프트 한 줄을 고쳤을 때 **정말 좋아졌는지**, 아니면 어떤 질문에서는 좋아지고 다른 질문에서는 조용히 나빠졌는지 — 눈으로 몇 개 찍어 보는 방식으로는 알 수 없습니다.

이 시리즈는 그 질문에 답하기 위한 **프로젝트 기록**입니다. 책이나 강의를 따라가는 `*-Essential` 시리즈와 달리, 여기서는 직접 만든 코드와 직접 잰 숫자가 주인공입니다. 만들 것은 두 가지입니다.

- **작은 FAQ 챗봇**: TypeScript로 작성하고, Ollama로 띄운 로컬 모델이 **내 문서(이 위키의 포스트들)**만을 근거로 답합니다.
- **평가 하네스**: 질문 세트를 돌리고, 키워드 채점기와 LLM 채점기로 점수를 매기고, 질문별 답변·점수·채점 근거·지연 시간·토큰 사용량을 저장해 **실행끼리 비교**합니다.

> **이 시리즈가 답하려는 질문:** 프롬프트를 바꿨을 때, 그것이 좋아진 변경인지 나빠진 변경인지 **숫자로** 판단할 수 있는가? 그리고 그 숫자는 얼마나 믿을 만한가?

각 단계를 끝낼 때마다 체크박스를 채우는 **도장깨기** 방식으로 진행합니다. 다만 이 시리즈의 도장은 "읽었다"가 아니라 **"돌려 봤고, 결과를 기록했다"**입니다.

## 출발점과 범위

이 프로젝트의 아이디어는 향로(@jojoldu)님의 X 포스트([원문](https://x.com/jojoldu/status/2109085047144018369))에서 왔습니다. LLM 실행 로그를 보고 평가를 돌리는 API를 만드는 백엔드 채용 공고를 계기로, "작은 LLM 챗봇 + 평가 시스템"을 사이드 프로젝트로 만들어 보라는 제안입니다. 정답률, 지어낸 답(환각) 탐지, 프롬프트 변경 후 회귀, 지연 시간과 토큰 사용량 측정 — 그리고 Ollama 로컬 모델을 쓰면 토큰당 API 비용이 들지 않는다는 점까지 짚고 있습니다.

원문은 Hong님의 강의 「실리콘밸리 개발자가 알려주는 LLM 평가 하네스 엔지니어링」을 소개하는 글이기도 합니다. 이 시리즈는 **그 강의에 의존하지 않습니다.** 단계 구성과 판단 기준은 이 프로젝트의 질문에서 출발해 직접 정했고, 강의는 막혔을 때 참고할 수 있는 **선택적 자료**로만 둡니다.

**범위 밖으로 두는 것:**

- 유료 API 모델과 클라우드 배포 — 모든 실행은 MacBook 위 로컬에서 합니다.
- 대규모 RAG 파이프라인(벡터 DB, 리랭커 튜닝) — 문서를 찾아 넣는 방식은 2단계에서 가장 단순한 것으로 고정하고, 평가 대상은 **프롬프트 변경**에 집중합니다.
- 공개 벤치마크(MMLU 등) — 평가 세트는 내 문서로 직접 만듭니다.

> **선수 지식:** TypeScript(Node.js) 기본, HTTP API 호출, JSON 다루기. 평가의 개념적 배경은 [CS336 12강 — 평가](/2026/06/26/cs336-lecture-12-evaluation.html)와 [판단의 계보 — LLM-as-Judge](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html)에서 가져옵니다.

## 프로젝트 흐름

8단계는 **만들기 → 재기 → 믿기** 세 구간으로 나뉩니다. 1~2단계는 평가할 대상(챗봇)을 만드는 구간, 3~5단계는 그것을 재는 도구(질문 세트·채점기·결과 저장)를 만드는 구간, 6~8단계는 그 숫자로 판단하고 숫자 자체를 의심해 보는 구간입니다.

```mermaid
flowchart TD
    Start([프로젝트 시작]) --> S1

    subgraph BUILD["만들기 · 평가할 대상"]
        S1["1단계<br/>Ollama · 로컬 모델 선택"]
        S2["2단계<br/>문서 기반 FAQ 챗봇"]
    end

    subgraph MEASURE["재기 · 평가 도구"]
        S3["3단계<br/>평가 질문 세트"]
        S4["4단계<br/>키워드 채점기 · LLM 채점기"]
        S5["5단계<br/>질문별 결과 저장"]
    end

    subgraph TRUST["믿기 · 숫자로 판단하기"]
        S6["6단계<br/>프롬프트 변경 전후 비교"]
        S7["7단계<br/>사람 점수 vs 자동 채점"]
        S8["8단계<br/>단계별 시간 · 토큰 분석"]
    end

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    S8 --> Done([질문에 답하기 → 회고])
```

## 단계 설계 한눈에

| 구간 | 단계 | 목표 | 완료 기준 | 기록할 결과 |
| --- | --- | --- | --- | --- |
| 만들기 | 1. Ollama · 모델 선택 | MacBook에서 쓸 만한 가벼운 로컬 모델을 고른다 | 후보 2~3개를 같은 질문으로 돌려 보고 하나를 고른 이유를 적었다 | 모델별 응답 속도(tokens/s)·메모리·한국어 품질 메모, 선택 근거 |
| 만들기 | 2. FAQ 챗봇 | 내 문서만 근거로 답하는 챗봇을 만든다 | CLI에서 질문하면 근거 문서와 함께 답이 나온다 | 문서를 찾는 방식, 컨텍스트 크기, 처음 본 실패 사례 |
| 재기 | 3. 평가 질문 세트 | 문서 안 질문과 문서 밖 질문으로 평가 세트를 만든다 | 기대 답이 붙은 문서 안 질문과 "모른다"가 정답인 문서 밖 질문이 파일로 고정됐다 | 질문 수·유형 분포, 기대 답 작성 규칙, 애매해서 뺀 질문 |
| 재기 | 4. 채점기 두 개 | 키워드 채점기와 LLM 채점기를 만든다 | 같은 답변에 두 채점기가 각각 점수와 근거를 낸다(채점 모델은 답변 모델과 분리) | 두 채점기의 점수 차이가 큰 사례, 채점 프롬프트 버전 |
| 재기 | 5. 결과 저장 | 한 번의 실행 결과를 질문 단위로 남긴다 | 실행마다 답변·점수·채점 근거·지연·토큰이 한 파일로 저장된다 | 저장 스키마, 실행 1회의 요약 지표, 반복 실행 변동 폭 |
| 믿기 | 6. 회귀 비교 | 프롬프트 변경 전후를 비교해 회귀를 잡는다 | 두 실행을 비교해 좋아진 질문·나빠진 질문 목록이 자동으로 나온다 | 변경 내용, 전체 점수 변화, 회귀 질문과 원인 추정 |
| 믿기 | 7. 채점기 신뢰도 | 자동 채점을 사람 점수와 맞춰 본다 | 같은 답변 묶음에 사람 점수를 매기고 자동 채점과 일치율을 계산했다 | 일치율·kappa, 어긋난 사례 유형, "어디까지 믿을 것인가" 결론 |
| 믿기 | 8. 시간 · 토큰 분석 | 시간과 토큰이 어디에 쓰이는지 찾는다 | 단계별 로그로 생성 vs 채점의 시간·토큰 비율을 표로 냈다 | 단계별 지연·토큰 분포, 병목, 줄이기 위해 시도한 것 |

## 진행 현황

> 단계 포스트를 발행할 때마다 체크박스를 채우고 링크를 겁니다. 이 시리즈에서 "완료"는 **실행 결과를 기록한 것**을 뜻합니다.

- 현재 완료한 항목: **21개**
- 전체 항목: **24개**
- 진행률: **87%**

## 1단계: Ollama 설치와 가벼운 로컬 모델 고르기

**목표.** 프로젝트의 모든 실험이 돌아갈 바닥을 깝니다. 평가는 같은 질문을 수십 번, 프롬프트를 바꿀 때마다 반복하므로 모델이 **충분히 빠르고 가벼워야** 합니다. 가장 똑똑한 모델이 아니라, 반복 실험을 견딜 수 있는 모델을 고르는 것이 이 단계의 판단입니다.

**만들 것.** Ollama 설치, 후보 모델 2~3개(서로 다른 크기·계열) 내려받기, 같은 질문 몇 개를 던지는 짧은 비교 스크립트.

**완료 기준.** 후보 모델을 같은 조건으로 돌려 보고, 하나를 고른 이유를 숫자와 함께 적을 수 있다.

**기록할 결과.** 모델별 생성 속도(tokens/s)와 첫 토큰까지의 시간, 메모리 사용량, 한국어 답변 품질에 대한 짧은 메모, 그리고 **버린 후보와 버린 이유**.

- [x] **Ollama 설치와 로컬 API 확인**: 설치, 모델 내려받기, HTTP API로 첫 응답 받기 ([1단계 포스트](/2026/12/29/llm-eval-harness-stage-1-local-models.html))
- [x] **후보 모델 비교**: 같은 질문 세트로 속도·메모리·한국어 품질 비교 ([1단계 포스트](/2026/12/29/llm-eval-harness-stage-1-local-models.html))
- [x] **모델 선택과 근거 기록**: 고른 모델, 버린 모델, 이후 단계에서 모델을 바꾸지 않을 조건 ([1단계 포스트](/2026/12/29/llm-eval-harness-stage-1-local-models.html))

## 2단계: 문서에 근거해 답하는 작은 FAQ 챗봇

**목표.** 평가할 대상을 만듭니다. 챗봇은 **내 문서에 있는 내용만** 근거로 답해야 하고, 문서에 없는 내용은 모른다고 해야 합니다. 이 두 번째 요구가 3단계 평가 세트의 절반을 결정합니다.

**만들 것.** TypeScript CLI 챗봇. 이 위키의 포스트 일부를 문서 묶음으로 쓰고, 질문과 관련된 문서를 찾아 프롬프트에 넣은 뒤 Ollama 모델에게 답을 받습니다. 문서를 찾는 방식은 키워드 매칭처럼 **가장 단순한 것**으로 시작해 고정합니다 — 이 프로젝트가 재려는 것은 검색 품질이 아니라 프롬프트 변경의 효과이기 때문입니다.

**완료 기준.** CLI에서 질문하면 답과 함께 **근거로 쓴 문서 목록**이 나온다. 시스템 프롬프트는 버전 번호가 붙은 파일로 분리되어 있다(6단계에서 비교할 대상).

**기록할 결과.** 문서를 고르는 방식과 그 한계, 프롬프트에 들어가는 컨텍스트 크기, 손으로 몇 개 물어보며 처음 발견한 실패 사례(엉뚱한 문서를 고름, 문서에 없는 내용을 지어냄 등).

- [x] **문서 묶음 준비**: 사용할 위키 포스트 선정, 텍스트 정제, 문서 단위 결정 ([2단계 포스트](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html))
- [x] **문서 찾기 + 답변 생성**: 질문 → 관련 문서 선택 → 프롬프트 구성 → 모델 호출 ([2단계 포스트](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html))
- [x] **프롬프트 버전 관리**: 시스템 프롬프트를 버전 파일로 분리, 실행 시 버전을 함께 기록 ([2단계 포스트](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html))

## 3단계: 평가 질문 세트 — 문서 안 질문과 문서 밖 질문

**목표.** "좋아졌다/나빠졌다"를 말하려면 매번 **같은 시험지**가 있어야 합니다. 이 단계에서 그 시험지를 만듭니다. 질문은 두 종류입니다. 문서 안에 답이 있는 질문은 **맞혀야** 하고, 문서 밖 질문은 **지어내지 않아야** 합니다.

**만들 것.** 질문 세트 파일(JSON 등). 문서 안 질문에는 기대 답과 채점용 핵심 키워드를, 문서 밖 질문에는 "모른다/문서에 없다"류의 기대 행동을 붙입니다. 질문마다 근거 문서와 난이도·유형 태그를 남겨 둡니다.

**완료 기준.** 질문 세트가 파일로 고정되어 버전이 붙었고, 문서 안·문서 밖 질문이 모두 들어 있다. 질문을 바꾸면 버전도 바뀐다.

**기록할 결과.** 질문 수와 유형 분포, 기대 답을 쓰는 규칙(얼마나 구체적으로 쓸 것인가), 기대 답이 애매해서 **뺀 질문과 그 이유**.

- [x] **문서 안 질문**: 기대 답·핵심 키워드·근거 문서가 붙은 질문 ([3단계 포스트](/2026/12/29/llm-eval-harness-stage-3-question-set.html))
- [x] **문서 밖 질문**: 답을 지어내지 않고 "문서에 없다"고 답해야 하는 질문 ([3단계 포스트](/2026/12/29/llm-eval-harness-stage-3-question-set.html))
- [x] **세트 버전 관리**: 질문 세트 버전 고정, 결과와 세트 버전을 함께 기록하는 규칙 ([3단계 포스트](/2026/12/29/llm-eval-harness-stage-3-question-set.html))

## 4단계: 키워드 채점기와 LLM 채점기

**목표.** 답변에 점수를 매기는 두 가지 방법을 만들고, 각각이 **무엇을 잘 잡고 무엇을 놓치는지** 봅니다. 키워드 채점기는 싸고 결정적이지만 표현이 다르면 틀리게 채점합니다. LLM 채점기는 의미를 보지만 느리고, 연산을 많이 쓰고, 그 자체가 틀릴 수 있습니다.

**만들 것.** (1) 기대 키워드 포함 여부와 문서 밖 질문의 거절 문구를 검사하는 키워드 채점기. (2) 질문·기대 답·실제 답을 받아 점수와 **채점 근거**를 구조화된 형태로 돌려주는 LLM 채점기. 채점 프롬프트도 버전 파일로 둡니다. 채점 모델은 가능하면 답변 모델과 **다른(되도록 더 큰) 모델**로 고르고 temperature 0으로 고정합니다 — 같은 모델이 자기 답을 채점하면 자기 선호 편향이 섞이기 때문입니다. 같은 모델을 쓸 수밖에 없다면 그 이유를 기록합니다.

**완료 기준.** 같은 답변 하나에 두 채점기가 각각 점수와 근거를 내고, 그 출력이 같은 형식으로 정규화된다.

**기록할 결과.** 두 채점기가 크게 엇갈린 사례(키워드는 0점인데 LLM은 만점 등)와 원인, LLM 채점기의 출력 파싱 실패율, 채점 프롬프트 버전.

- [x] **키워드 채점기**: 핵심 키워드 포함·거절 문구 검사, 점수 규칙 문서화 ([4단계 포스트](/2026/12/29/llm-eval-harness-stage-4-graders.html))
- [x] **LLM 채점기**: 채점 프롬프트, 점수 + 채점 근거 구조화 출력, 파싱 실패 처리 ([4단계 포스트](/2026/12/29/llm-eval-harness-stage-4-graders.html))
- [x] **채점기 비교**: 같은 답변에 대한 두 점수의 차이와 원인 분석 ([4단계 포스트](/2026/12/29/llm-eval-harness-stage-4-graders.html))

## 5단계: 질문별 결과 저장 — 답변 · 점수 · 근거 · 지연 · 토큰

**목표.** 한 번의 평가 실행을 **나중에 다시 볼 수 있는 기록**으로 남깁니다. 6~8단계의 모든 비교는 이 기록 위에서만 가능합니다. 점수만 남기면 "왜 떨어졌는가"를 답할 수 없으므로, 답변 원문과 채점 근거까지 저장합니다.

**만들 것.** 질문 세트 전체를 돌리는 평가 러너와 결과 파일 형식. 질문마다 답변, 두 채점기의 점수와 근거, 생성 지연 시간, 입력·출력 토큰 수를 저장하고, 실행 단위로 답변 모델과 채점 모델(각각 Ollama 태그·digest), 생성 옵션(temperature·seed·컨텍스트 길이), 프롬프트 버전·질문 세트 버전·채점 프롬프트 버전을 함께 남깁니다.

**완료 기준.** 명령 하나로 질문 세트 전체가 실행되고, 실행마다 결과 파일 하나와 요약 지표(평균 점수, 문서 밖 질문 거절률, 평균 지연, 총 토큰)가 생긴다.

**기록할 결과.** 결과 저장 스키마, 첫 기준선(baseline) 실행의 요약 지표, 실제 실험과 같은 temperature로 같은 설정을 3~5회 반복했을 때 평균 점수의 흔들림과 질문별로 판정이 뒤집히는 비율(실행 간 변동).

- [x] **평가 러너**: 질문 세트 전체 실행, 실패한 호출의 재시도·기록 ([5단계 포스트](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html))
- [x] **결과 스키마**: 질문 단위(답변·점수·근거·지연·토큰) + 실행 단위(각종 버전) 메타데이터 ([5단계 포스트](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html))
- [x] **기준선과 변동 폭**: baseline 실행, 같은 설정 3~5회 반복으로 평균 변동 폭·질문별 판정 뒤집힘 비율 측정 ([5단계 포스트](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html))

## 6단계: 프롬프트 변경 전후 비교 — 회귀 잡기

**목표.** 이 시리즈의 질문에 처음으로 직접 답하는 단계입니다. 프롬프트를 바꾸고, 같은 질문 세트로 다시 돌리고, **두 실행을 비교**합니다. 평균 점수만 보면 "몇 개 좋아지고 몇 개 나빠진" 변화가 상쇄되어 보이지 않으므로, 질문 단위로 비교합니다.

**만들 것.** 두 실행 결과를 받아 질문별 점수 차이를 계산하고 **좋아진 질문 / 나빠진 질문 / 그대로인 질문**을 나누는 비교 도구. 5단계에서 잰 실행 간 변동 폭보다 작은 변화는 "차이 없음"으로 취급합니다.

**완료 기준.** 실제 프롬프트 변경을 최소 2개 시도하고, 각각에 대해 비교 결과로 "채택/기각"을 결정했다.

**기록할 결과.** 변경 내용(diff), 전체 지표 변화, 회귀된 질문 목록과 원인 추정, 채택·기각 결정과 그 근거. 특히 **평균은 올랐는데 회귀가 있었던 경우**를 어떻게 판단했는지.

- [x] **실행 비교 도구**: 질문 단위 점수 차이, 개선·회귀·유지 분류, 변동 폭 반영 ([6단계 포스트](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html))
- [x] **프롬프트 변경 실험**: 변경 2개 이상, 각 변경의 전후 실행 비교 ([6단계 포스트](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html))
- [x] **채택 기준 정리**: 어떤 조건이면 변경을 받아들이는가(평균·회귀 수·문서 밖 질문 거절률) ([6단계 포스트](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html))

## 7단계: 사람 점수 vs 자동 채점 — 채점기를 얼마나 믿을 수 있는가

**목표.** 6단계의 판단은 채점기가 맞다는 가정 위에 서 있습니다. 이 단계에서 그 가정을 검증합니다. 같은 답변 묶음에 **직접 점수를 매기고**, 자동 채점과 얼마나 일치하는지 봅니다.

**만들 것.** 답변 묶음을 보여 주고 사람 점수를 입력받는 간단한 라벨링 절차(스프레드시트나 CLI로 충분합니다), 사람 점수와 두 채점기 점수의 일치율을 계산하는 스크립트. 문서 밖 질문처럼 정답이 한쪽으로 쏠린 라벨에서는 단순 일치율이 부풀려지므로, 우연 일치를 보정한 Cohen's kappa를 함께 계산하고, 점수가 단계형이면 완전 일치와 ±1 이내 일치를 나눠 봅니다.

**완료 기준.** 일정 수 이상의 답변에 사람 점수를 매겼고, 키워드 채점기와 LLM 채점기 각각의 일치율과 어긋난 사례 목록이 나왔다.

**기록할 결과.** 채점기별 일치율과 kappa, 자동 채점이 체계적으로 틀리는 유형(장황한 답에 후함, 표현이 다른 정답에 박함, 지어낸 답을 못 잡음 등), 그리고 **"이 채점기는 이런 판단에는 믿고 이런 판단에는 사람이 본다"**는 결론. 사람 채점도 흔들리므로, 같은 답변을 시간을 두고 다시 채점해 본 결과도 남깁니다.

> [7단계 포스트](/2026/12/29/llm-eval-harness-stage-7-human-agreement.html)에 Claude가 대신 채점한 참고 결과를 기록했습니다. 사람 점수가 아니므로 아래 항목은 체크하지 않습니다.

- [ ] **사람 채점**: 채점 기준표 작성, 답변 묶음에 사람 점수 부여
- [ ] **일치율 계산**: 사람 점수 vs 키워드·LLM 채점기 일치율·kappa, 어긋난 사례 분류
- [ ] **신뢰 범위 결론**: 자동 채점을 믿을 판단과 사람 검토가 필요한 판단 구분

## 8단계: 단계별 실행 로그로 시간과 토큰 추적

**목표.** 평가 하네스는 돌릴수록 비용이 듭니다. 로컬 모델이라 돈은 들지 않지만 **시간**이 듭니다. 한 번 실행에 걸리는 시간과 쓰이는 토큰이 **생성**과 **채점** 중 어디에 몰려 있는지 찾고, 반복 실험의 속도를 올릴 지점을 정합니다.

**만들 것.** 실행의 각 단계(문서 찾기, 답변 생성, 키워드 채점, LLM 채점)에 시작·종료 시각과 토큰 수를 남기는 단계별 실행 로그와, 그 로그를 집계하는 분석 스크립트.

**완료 기준.** 한 번의 평가 실행에 대해 단계별 시간·토큰 분포 표가 나오고, 가장 큰 병목 하나를 줄이는 시도를 해 봤다.

**기록할 결과.** 단계별 지연·토큰 비율(예: 생성 vs 채점), 질문 유형별 차이, 병목을 줄이려 시도한 것(채점 대상 축소, 채점 프롬프트 단축, 병렬 실행 등)과 그 효과, 그리고 **효과가 없었던 시도**.

- [x] **단계별 실행 로그**: 단계마다 시작·종료 시각, 입력·출력 토큰 기록 ([8단계 포스트](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html))
- [x] **시간 · 토큰 분석**: 생성 vs 채점 비율, 질문 유형별 분포 ([8단계 포스트](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html))
- [x] **병목 개선 시도**: 가장 큰 병목 하나를 줄이는 변경과 그 전후 측정 ([8단계 포스트](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html))

## 결과는 이렇게 기록합니다

앞으로 발행할 단계 포스트는 모두 같은 틀을 따릅니다. 목적은 나중에 다시 읽었을 때 **무엇을 만들었고, 무엇을 쟀고, 무엇을 결정했는지**가 바로 보이게 하는 것입니다.

| 섹션 | 담을 내용 |
| --- | --- |
| **목표와 완료 기준** | 이 커리큘럼에서 정한 그 단계의 목표와 완료 기준을 그대로 옮기고, 달성 여부를 먼저 밝힙니다 |
| **만든 것** | 구조와 핵심 코드 발췌(전체 코드는 저장소 링크), 실행 방법 |
| **측정 결과** | 표로 정리한 숫자 — 점수, 일치율, 지연, 토큰. 측정 조건(모델·프롬프트·질문 세트 버전, 실행 횟수)을 함께 적습니다 |
| **실패와 막힌 곳** | 동작하지 않은 것, 예상과 다른 결과, 원인 추정. 실패도 결과입니다 |
| **결정과 근거** | 이 단계에서 내린 선택(모델·스키마·채택 기준 등)과 버린 대안 |
| **다음 단계로 넘기는 것** | 이후 단계가 의존할 산출물(파일·버전)과 남은 질문 |

**규칙:**

- 숫자에는 항상 **측정 조건**을 붙입니다. 버전 없는 점수는 비교할 수 없습니다.
- 실행 결과 파일은 저장소에 남기고, 포스트에는 요약 표와 링크만 둡니다.
- 단계 포스트의 front matter는 `series: LLM-Eval-Harness-Project`, `categories: [Technology, LLM]`을 쓰고, `date`는 발행 당일 날짜에 시각을 단계 순서대로 올려(`00:01:00`, `00:02:00`, …) 시리즈 페이지에서 커리큘럼 → 1단계 → 2단계 순으로 보이게 합니다.
- 단계 포스트를 발행하면 이 커리큘럼의 체크박스·링크·진행률을 함께 갱신합니다.

## 핵심 포인트

- **평가 대상보다 평가 도구가 더 오래 남습니다.** 챗봇은 2단계에서 끝나지만, 질문 세트·채점기·결과 저장·비교 도구는 이후 어떤 LLM 기능을 만들든 재사용할 수 있는 자산입니다.
- **"좋아졌다"는 평균이 아니라 질문 단위로 말합니다.** 평균 점수가 올라도 특정 질문이 회귀했다면 그 변경을 그대로 받아들일지는 따로 판단해야 합니다.
- **채점기도 검증 대상입니다.** 자동 채점이 사람 판단과 어디서 어긋나는지 모르면, 6단계의 모든 결론은 근거가 약합니다.
- **변동 폭을 먼저 잽니다.** 같은 설정으로 다시 돌려도 점수는 흔들립니다. 그 폭보다 작은 차이는 개선도 회귀도 아닙니다.

## 참고 자료

1. **Ollama 문서**: 모델 실행, HTTP API, 응답에 포함되는 토큰 수·시간 필드.
2. **[CS336 12강 — 평가](/2026/06/26/cs336-lecture-12-evaluation.html)**: 평가가 "무엇을 알고 싶은가"에 따라 달라진다는 관점, LM-as-judge와 평가의 함정.
3. **[판단의 계보 — 분류기, LLM-as-Judge, 판단 특화 모델](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html)**: LLM 채점기의 장단점(파싱·비용·지연·편향)을 4·7단계 설계에 활용합니다.
4. **[Mini GPT From Scratch Curriculum](/2026/11/17/mini-gpt-from-scratch-curriculum.html)**: 같은 날 시작하는 짝 프로젝트. 이 시리즈가 LLM을 **바깥에서 재는** 프로젝트라면, 그쪽은 LLM을 **안에서 만들어 보는** 프로젝트입니다.
5. **(선택) Hong, 「실리콘밸리 개발자가 알려주는 LLM 평가 하네스 엔지니어링」**: 이 프로젝트의 아이디어 출처가 소개한 유료 강의. 시리즈 진행에 필요하지 않으며, 막혔을 때 비교해 볼 참고 자료로만 둡니다.

## 결론

프롬프트 엔지니어링이 감에 머무는 이유는 대개 **잴 도구가 없기 때문**입니다. 이 프로젝트는 작은 챗봇 하나를 핑계로 그 도구를 직접 만들어 봅니다. 8단계를 마쳤을 때 "이 프롬프트 변경은 좋아진 것인가?"에 숫자와 함께 답할 수 있고, 동시에 그 숫자를 어디까지 믿어야 하는지도 말할 수 있다면 이 시리즈의 질문에 답한 것입니다.

### 다음 학습 (Next Learning)

- [1단계 · 로컬 모델 세 개를 비교하고 하나 고르기](/2026/12/29/llm-eval-harness-stage-1-local-models.html)
- [2단계 · 내 문서로만 답하는 FAQ 챗봇](/2026/12/29/llm-eval-harness-stage-2-faq-chatbot.html)
- [3단계 · 평가 질문 세트 만들기](/2026/12/29/llm-eval-harness-stage-3-question-set.html)
- [4단계 · 키워드 채점기와 LLM 채점기](/2026/12/29/llm-eval-harness-stage-4-graders.html)
- [5단계 · 평가 러너와 기준선](/2026/12/29/llm-eval-harness-stage-5-runner-and-baseline.html)
- [6단계 · 프롬프트 변경의 회귀 잡기](/2026/12/29/llm-eval-harness-stage-6-prompt-regression.html)
- [7단계 · Claude로 다시 채점해 본 자동 채점기](/2026/12/29/llm-eval-harness-stage-7-human-agreement.html) (사람 채점은 남아 있음)
- [8단계 · 시간과 토큰이 쓰이는 곳](/2026/12/29/llm-eval-harness-stage-8-time-and-tokens.html)
- [Mini GPT From Scratch Curriculum](/2026/11/17/mini-gpt-from-scratch-curriculum.html) — LLM 내부를 직접 만들어 보는 짝 프로젝트
- [CS336 12강 — 평가](/2026/06/26/cs336-lecture-12-evaluation.html) — 평가 설계의 개념적 배경
- [판단의 계보 — LLM-as-Judge](/2026/09/21/jev-lineage-of-judgment-llm-as-judge.html) — LLM 채점기의 계보와 한계
