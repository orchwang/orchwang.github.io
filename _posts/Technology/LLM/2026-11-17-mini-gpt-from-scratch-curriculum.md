---
layout: post
title: "Mini GPT From Scratch Curriculum: 임베딩에서 MacBook CPU 위 미니 GPT까지"
date: 2026-11-17
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, gpt, transformer, attention, pytorch, typescript, projects, curriculum]
published: true
banner: wartable
excerpt: "벡터와 임베딩에서 출발해 TypeScript로 Word2Vec과 자동 미분을, PyTorch로 MacBook CPU에서 학습되는 미니 GPT를 직접 만드는 프로젝트의 8단계 실행 로드맵입니다. '어텐션과 학습이 어떻게 동작하는지 내 코드로 설명할 수 있는가'라는 질문에 답하기 위해, 단계마다 목표·만들 것·완료 기준·기록할 결과를 정해 둡니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="미니 GPT의 한 바퀴. 위에서부터 토크나이저(4단계)가 텍스트를 토큰 ID로 바꾸고, 임베딩(개념은 1·2단계, GPT 안의 구현은 5단계)이 토큰 ID를 위치 정보와 함께 벡터로 바꾼다. 인과 어텐션 블록(5단계)은 앞 토큰만 보며, 다음 토큰 로짓을 낸다. 로짓은 생성 쪽으로는 샘플링(8단계, temperature 비교)으로, 학습 쪽으로는 손실과 역전파(3·6단계, CPU 학습)로 간다. 역전파의 기울기는 어텐션 블록과 임베딩으로 거슬러 올라간다. 그 아래 7단계의 학습 손실과 검증 손실 곡선 스케치가 있고, 검증 손실이 다시 오르는 지점이 과적합이다. 맨 아래에는 기초 1~3(TypeScript), 모델 4~5(PyTorch), 실험 6~8(PyTorch)로 나뉜 8단계 도장 줄이 있다." viewBox="0 0 320 660" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>미니 GPT의 한 바퀴 — 텍스트에서 다음 토큰까지, 그리고 기울기가 거슬러 오르는 길과 8단계 지도</title>
  <defs>
    <marker id="mg-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="mg-hdr-arrow-acc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">미니 GPT — 텍스트에서 다음 토큰까지</text>
  <!-- tokenizer (4) -->
  <rect x="12" y="40" width="226" height="46" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="125" y="60" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">토크나이저</text>
  <text x="125" y="77" text-anchor="middle" font-size="12" fill="currentColor">텍스트 → 토큰 ID</text>
  <rect x="204" y="31" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="218" y="44" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">4</text>
  <line x1="125" y1="88" x2="125" y2="112" stroke="currentColor" stroke-width="2" marker-end="url(#mg-hdr-arrow)"/>
  <!-- embedding (1·2) -->
  <rect x="12" y="114" width="226" height="46" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="125" y="134" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">임베딩</text>
  <text x="125" y="151" text-anchor="middle" font-size="12" fill="currentColor">토큰 ID → 벡터 (+위치)</text>
  <rect x="196" y="105" width="36" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="214" y="118" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">1·2</text>
  <line x1="125" y1="162" x2="125" y2="186" stroke="currentColor" stroke-width="2" marker-end="url(#mg-hdr-arrow)"/>
  <!-- causal attention block (5) -->
  <rect x="12" y="188" width="226" height="70" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <g stroke="currentColor" stroke-width="1">
    <rect x="24" y="207" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="32" y="207" width="8" height="8" fill="none"/>
    <rect x="40" y="207" width="8" height="8" fill="none"/>
    <rect x="48" y="207" width="8" height="8" fill="none"/>
    <rect x="24" y="215" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="32" y="215" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="40" y="215" width="8" height="8" fill="none"/>
    <rect x="48" y="215" width="8" height="8" fill="none"/>
    <rect x="24" y="223" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="32" y="223" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="40" y="223" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="48" y="223" width="8" height="8" fill="none"/>
    <rect x="24" y="231" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="32" y="231" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="40" y="231" width="8" height="8" fill="var(--secondary-color)"/>
    <rect x="48" y="231" width="8" height="8" fill="var(--secondary-color)"/>
  </g>
  <text x="142" y="218" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">인과 어텐션 블록</text>
  <text x="142" y="240" text-anchor="middle" font-size="12" fill="currentColor">앞 토큰만 본다 · ×N층</text>
  <rect x="204" y="179" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="218" y="192" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">5</text>
  <line x1="125" y1="260" x2="125" y2="284" stroke="currentColor" stroke-width="2" marker-end="url(#mg-hdr-arrow)"/>
  <!-- next-token logits -->
  <rect x="12" y="286" width="226" height="46" rx="4" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="125" y="306" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">다음 토큰 로짓</text>
  <text x="125" y="323" text-anchor="middle" font-size="12" fill="currentColor">어휘 크기만큼의 점수</text>
  <!-- fork: generate (left) / train (right) -->
  <line x1="82" y1="334" x2="82" y2="358" stroke="currentColor" stroke-width="2" marker-end="url(#mg-hdr-arrow)"/>
  <line x1="226" y1="334" x2="226" y2="358" stroke="currentColor" stroke-width="2" marker-end="url(#mg-hdr-arrow)"/>
  <!-- sampling (8) -->
  <rect x="12" y="360" width="140" height="50" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="82" y="381" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">샘플링 → 생성</text>
  <text x="82" y="399" text-anchor="middle" font-size="12" fill="currentColor">temperature 비교</text>
  <rect x="118" y="348" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="132" y="361" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">8</text>
  <!-- loss / backprop (3·6) -->
  <rect x="164" y="360" width="144" height="50" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="236" y="381" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">손실 → 역전파</text>
  <text x="236" y="399" text-anchor="middle" font-size="12" fill="currentColor">CPU에서 학습</text>
  <rect x="170" y="348" width="36" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="188" y="361" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">3·6</text>
  <!-- gradient flows back up -->
  <g fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="6 4">
    <path d="M290,358 V137 H242" marker-end="url(#mg-hdr-arrow-acc)"/>
    <path d="M290,223 H242" marker-end="url(#mg-hdr-arrow-acc)"/>
  </g>
  <text x="304" y="280" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" transform="rotate(-90 304 280)">기울기 · 역전파</text>
  <!-- train vs val loss sketch (7) -->
  <rect x="12" y="430" width="28" height="18" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6"/>
  <text x="26" y="443" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">7</text>
  <text x="48" y="444" font-size="12" font-weight="700" fill="currentColor">학습 vs 검증 손실</text>
  <polyline points="40,456 40,524 300,524" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="34" y="470" text-anchor="end" font-size="12" fill="var(--text-light)">손실</text>
  <text x="300" y="540" text-anchor="end" font-size="12" fill="var(--text-light)">학습 스텝</text>
  <line x1="180" y1="456" x2="180" y2="524" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.6"/>
  <text x="184" y="468" font-size="12" fill="currentColor">과적합</text>
  <path d="M44,460 C100,500 180,510 250,512" fill="none" stroke="var(--accent-color)" stroke-width="2.5"/>
  <path d="M44,456 C100,492 150,500 180,498 C210,496 230,486 250,476" fill="none" stroke="var(--secondary-color)" stroke-width="2.5" stroke-dasharray="6 4"/>
  <text x="256" y="516" font-size="12" font-weight="700" fill="var(--accent-color)">학습</text>
  <text x="256" y="480" font-size="12" font-weight="700" fill="var(--secondary-color)">검증</text>
  <!-- 8-stage stamp row -->
  <g stroke-width="2" fill="var(--bg-light)">
    <rect x="23" y="556" width="26" height="26" rx="2" stroke="currentColor"/>
    <rect x="55" y="556" width="26" height="26" rx="2" stroke="currentColor"/>
    <rect x="87" y="556" width="26" height="26" rx="2" stroke="currentColor"/>
    <rect x="131" y="556" width="26" height="26" rx="2" stroke="var(--secondary-color)"/>
    <rect x="163" y="556" width="26" height="26" rx="2" stroke="var(--secondary-color)"/>
    <rect x="207" y="556" width="26" height="26" rx="2" stroke="var(--accent-color)"/>
    <rect x="239" y="556" width="26" height="26" rx="2" stroke="var(--accent-color)"/>
    <rect x="271" y="556" width="26" height="26" rx="2" stroke="var(--accent-color)"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="36" y="573">1</text>
    <text x="68" y="573">2</text>
    <text x="100" y="573">3</text>
    <text x="144" y="573">4</text>
    <text x="176" y="573">5</text>
    <text x="220" y="573">6</text>
    <text x="252" y="573">7</text>
    <text x="284" y="573">8</text>
  </g>
  <g stroke-width="2" fill="none">
    <polyline points="23,588 23,592 113,592 113,588" stroke="currentColor"/>
    <polyline points="131,588 131,592 189,592 189,588" stroke="var(--secondary-color)"/>
    <polyline points="207,588 207,592 297,592 297,588" stroke="var(--accent-color)"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="68" y="609">기초</text>
    <text x="160" y="609">모델</text>
    <text x="252" y="609">실험</text>
  </g>
  <g font-size="12" fill="var(--text-light)" text-anchor="middle">
    <text x="68" y="625">TypeScript</text>
    <text x="160" y="625">PyTorch</text>
    <text x="252" y="625">PyTorch</text>
  </g>
  <text x="160" y="650" text-anchor="middle" font-size="12" fill="var(--text-light)">탭 숫자 = 단계 · 점선 = 거슬러 오르는 기울기</text>
</svg>
<figcaption>텍스트는 토큰 → 임베딩 → 인과 어텐션을 거쳐 다음 토큰 로짓이 되고, 생성 쪽은 샘플링으로, 학습 쪽은 손실에서 기울기가 거슬러 올라간다. 각 고리의 탭 숫자가 그 고리를 직접 만드는 단계다.</figcaption>
</figure>

## 소개

트랜스포머 그림은 이제 익숙합니다. 임베딩, 어텐션, 피드포워드, 소프트맥스 — 박스 이름은 외울 수 있습니다. 그런데 "어텐션 가중치가 실제로 어떤 숫자이고, 학습이 그 숫자를 어떻게 바꾸는가"를 **내가 쓴 코드로** 설명해 보라고 하면 이야기가 달라집니다. 그림을 아는 것과 만들어 본 것 사이에는 큰 간격이 있습니다.

이 시리즈는 그 간격을 메우는 **프로젝트 기록**입니다. 대형 모델을 재현하는 것이 아니라, **MacBook CPU에서 학습이 끝날 만큼 작은 GPT**를 바닥부터 만들어 봅니다. 언어는 두 가지를 씁니다.

- **TypeScript**: 벡터·임베딩, Word2Vec, 자동 미분(autodiff). 라이브러리 없이 직접 짜서 "기울기가 어디서 오는가"를 손으로 확인하는 구간입니다.
- **Python + PyTorch**: 토크나이저 이후의 미니 GPT. 자동 미분을 한 번 직접 만들어 본 뒤에 PyTorch의 autograd를 쓰므로, 프레임워크가 대신해 주는 일이 무엇인지 알고 씁니다.

> **이 시리즈가 답하려는 질문:** 어텐션과 학습이 어떻게 동작하는지, **내 코드를 가리키며** 설명할 수 있는가?

각 단계를 끝낼 때마다 체크박스를 채우는 **도장깨기** 방식으로 진행합니다. 이 시리즈의 도장은 "이해했다"가 아니라 **"돌아가는 코드를 만들었고, 결과를 기록했다"**입니다.

## 출발점과 범위

이 프로젝트의 아이디어는 향로(@jojoldu)님의 X 포스트([원문](https://x.com/jojoldu/status/2109190233946526142))에서 왔습니다. 백엔드 개발자가 RDBMS·KV 저장소·메시지 큐의 작은 버전을 직접 만들어 보며 원리를 익히듯, LLM 챗봇과 평가 시스템을 다룰 개발자라면 **작은 GPT를 직접 만들고 학습시키고 텍스트를 생성해 보라**는 제안입니다. GPU 없이 CPU에서 돌아가도록 설계한다는 점이 이 시리즈의 조건과 같습니다.

원문은 Hong님의 강의 「실리콘밸리 개발자가 알려주는 임베딩과 Mini GPT」를 소개하는 글이기도 합니다. 이 시리즈는 **그 강의에 의존하지 않습니다.** 단계 구성과 완료 기준은 이 프로젝트의 질문에서 출발해 직접 정했고, 강의는 막혔을 때 참고할 수 있는 **선택적 자료**로만 둡니다. 이론적 배경은 이미 정리해 둔 [CS336: 밑바닥부터 만드는 언어 모델](/2026/06/26/cs336-llm-from-scratch-curriculum.html) 시리즈에서 가져옵니다.

**범위 밖으로 두는 것:**

- GPU 학습, 분산 학습, 혼합 정밀도 — 모든 학습은 MacBook CPU에서 끝나는 크기로 제한합니다.
- 사전학습된 가중치 불러오기, 파인튜닝, 정렬(SFT·RLHF) — 처음부터 학습한 모델만 다룹니다.
- 성능 경쟁 — 목표는 좋은 모델이 아니라 **설명할 수 있는 모델**입니다.

> **선수 지식:** TypeScript와 Python 기본, 기초 선형대수(벡터 내적·행렬 곱), 미분의 연쇄 법칙 개념. PyTorch는 텐서 생성과 연산 정도만 알면 충분합니다.

## 프로젝트 흐름

8단계는 **기초 → 모델 → 실험** 세 구간으로 나뉩니다. 1~3단계는 TypeScript로 "단어가 벡터가 되고, 기울기가 흐르는" 원리를 직접 짜는 구간, 4~5단계는 토크나이저와 미니 GPT를 만드는 구간, 6~8단계는 학습시키고 그 결과를 숫자와 생성 텍스트로 확인하는 구간입니다.

```mermaid
flowchart TD
    Start([프로젝트 시작]) --> S1

    subgraph BASE["기초 · TypeScript로 원리 짜기"]
        S1["1단계<br/>벡터 · 임베딩 기초"]
        S2["2단계<br/>Word2Vec"]
        S3["3단계<br/>자동 미분"]
    end

    subgraph MODEL["모델 · 텍스트를 숫자로, 숫자를 예측으로"]
        S4["4단계<br/>토크나이저"]
        S5["5단계<br/>PyTorch 미니 GPT"]
    end

    subgraph RUN["실험 · 학습시키고 확인하기"]
        S6["6단계<br/>CPU 학습 · 저장 · 생성"]
        S7["7단계<br/>학습 vs 검증 손실"]
        S8["8단계<br/>생성 설정 비교"]
    end

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    S8 --> Done([질문에 답하기 → 회고])
```

## 단계 설계 한눈에

| 구간 | 단계 | 목표 | 완료 기준 | 기록할 결과 |
| --- | --- | --- | --- | --- |
| 기초 | 1. 벡터 · 임베딩 | 단어를 벡터로 나타내고 거리·유사도를 계산한다 | 직접 만든 벡터 연산과 코사인 유사도로 "가까운 단어"를 찾는다 | 원-핫 vs 밀집 벡터 비교, 유사도 계산 결과 |
| 기초 | 2. Word2Vec | 문맥으로부터 임베딩을 학습한다 | TypeScript Word2Vec이 작은 코퍼스에서 학습되고 손실이 내려간다 | 손실 곡선, 이웃 단어 예시, 하이퍼파라미터별 차이 |
| 기초 | 3. 자동 미분 | 계산 그래프와 역전파를 직접 구현한다 | 작은 신경망을 직접 만든 autodiff로 학습시키고, 수치 미분과 기울기가 일치한다 | 기울기 검증 오차, 구현하며 막힌 지점 |
| 모델 | 4. 토크나이저 | 텍스트를 토큰 ID로 바꾸고 되돌린다 | 인코딩 → 디코딩이 원문을 복원하고, 어휘 크기를 정한 근거가 있다 | 어휘 크기, 토큰 길이 분포, 한국어 처리 문제 |
| 모델 | 5. 미니 GPT | 임베딩·어텐션·다음 토큰 예측을 PyTorch로 구현한다 | 무작위 가중치 모델이 올바른 모양의 로짓을 내고, 초기 손실이 이론값 근처다 | 모델 구성과 파라미터 수, 초기 손실, 어텐션 마스크 확인 |
| 실험 | 6. 학습 · 저장 · 생성 | CPU에서 학습하고 저장·재로딩 후 텍스트를 생성한다 | 학습한 모델을 다시 불러와 같은 결과로 텍스트를 생성한다 | 학습 시간, 손실 변화, 학습 전후 생성 샘플 |
| 실험 | 7. 학습 vs 검증 손실 | 과적합 여부를 손실 곡선으로 판단한다 | 검증 세트를 분리하고 두 손실 곡선을 함께 그렸다 | 두 곡선, 과적합 시점, 이를 바꾼 설정 |
| 실험 | 8. 생성 설정 비교 | temperature 등 생성 설정이 출력에 주는 영향을 본다 | 같은 프롬프트로 설정을 바꿔 가며 출력을 비교한 표가 있다 | 설정별 샘플, 반복·붕괴 현상, 선호 설정과 이유 |

## 진행 현황

> 단계 포스트를 발행할 때마다 체크박스를 채우고 링크를 겁니다. 이 시리즈에서 "완료"는 **코드가 돌아가고 결과를 기록한 것**을 뜻합니다.

- 현재 완료한 항목: **24개**
- 전체 항목: **24개**
- 진행률: **100%**

## 1단계: 벡터와 임베딩 기초

**목표.** 이후 모든 단계의 언어를 익힙니다. 단어를 숫자로 다루는 가장 단순한 방법(원-핫)에서 출발해, 왜 **밀집 벡터(임베딩)**가 필요한지와 벡터끼리 "가깝다"는 것이 무엇인지 코드로 확인합니다.

**만들 것.** TypeScript로 작성한 작은 벡터 유틸리티(내적, 노름, 코사인 유사도, 행렬-벡터 곱)와, 손으로 정한 작은 임베딩 표로 유사 단어를 찾는 스크립트.

**완료 기준.** 라이브러리 없이 만든 벡터 연산으로 단어 사이 유사도를 계산하고, 원-핫 표현에서는 왜 모든 단어가 같은 거리인지 설명할 수 있다.

**기록할 결과.** 원-핫 vs 밀집 벡터의 유사도 비교 결과, 임베딩 차원을 바꿨을 때 달라지는 점, 구현하며 헷갈렸던 개념.

- [x] **벡터 연산 직접 구현**: 내적·노름·코사인 유사도·행렬-벡터 곱 ([1단계 포스트](/2026/12/29/mini-gpt-stage-1-vectors-and-embeddings.html))
- [x] **원-핫 vs 임베딩**: 두 표현의 크기와 유사도 비교 ([1단계 포스트](/2026/12/29/mini-gpt-stage-1-vectors-and-embeddings.html))
- [x] **임베딩 조회**: 임베딩 표에서 단어 벡터를 꺼내 가장 가까운 단어 찾기 ([1단계 포스트](/2026/12/29/mini-gpt-stage-1-vectors-and-embeddings.html))

## 2단계: TypeScript로 Word2Vec 만들기

**목표.** 임베딩을 손으로 정하지 않고 **문맥으로부터 학습**합니다. "주변에 같은 단어가 자주 나타나는 단어는 비슷한 벡터를 갖는다"는 아이디어가 실제 학습 루프에서 어떻게 숫자로 바뀌는지 봅니다. 이 단계의 기울기는 직접 유도해 손으로 씁니다 — 3단계에서 자동 미분이 왜 필요한지 체감하기 위해서입니다.

**만들 것.** 작은 코퍼스(예: 이 위키 포스트 일부)에서 학습하는 TypeScript Word2Vec(skip-gram, negative sampling 정도의 단순한 구성). 학습 데이터 쌍 생성, 손실 계산, 직접 유도한 기울기로 가중치 갱신.

**완료 기준.** 학습이 진행되며 손실이 내려가고, 학습된 임베딩에서 몇몇 단어의 이웃이 학습 전보다 의미 있게 바뀐다.

**기록할 결과.** 손실 곡선, 학습 전후 이웃 단어 비교, 윈도 크기·임베딩 차원·학습률을 바꿨을 때의 차이, 한국어 단어 분리 방식(공백 분리 시 조사가 붙은 어형이 다른 단어로 갈라지는 문제와 그 처리)이 이웃 품질에 준 영향, 기울기를 손으로 유도하다 틀린 곳.

- [x] **학습 데이터 만들기**: 코퍼스 정제와 단어 분리 규칙(조사 처리 또는 영어 코퍼스 선택), (중심 단어, 문맥 단어) 쌍 생성, 네거티브 샘플링 ([2단계 포스트](/2026/12/29/mini-gpt-stage-2-word2vec.html))
- [x] **학습 루프**: 손실 계산, 손으로 유도한 기울기로 갱신 ([2단계 포스트](/2026/12/29/mini-gpt-stage-2-word2vec.html))
- [x] **결과 확인**: 손실 곡선, 이웃 단어, 하이퍼파라미터 비교 ([2단계 포스트](/2026/12/29/mini-gpt-stage-2-word2vec.html))

## 3단계: TypeScript로 자동 미분 만들기

**목표.** 2단계에서 기울기를 손으로 유도한 고생을 **계산 그래프**로 일반화합니다. 연산을 기록해 두었다가 연쇄 법칙으로 거꾸로 기울기를 전파하는 것 — PyTorch의 `backward()`가 하는 일을 작은 규모로 직접 만듭니다.

**만들 것.** 스칼라(또는 작은 텐서) 단위의 자동 미분 엔진. 덧셈·곱셈·거듭제곱·tanh/ReLU·exp/log 같은 연산의 순전파와 역전파, 위상 정렬로 역전파 순서 결정, 그리고 이 엔진으로 학습시키는 작은 다층 퍼셉트론.

**완료 기준.** 직접 만든 엔진의 기울기가 수치 미분(유한 차분) 결과와 오차 범위 안에서 일치하고, 작은 분류 문제에서 학습이 수렴한다.

**기록할 결과.** 연산별 기울기 검증 오차, 같은 노드를 여러 번 쓸 때 기울기를 누적하지 않아 생긴 버그 같은 **구현 실패 사례**, 2단계 Word2Vec을 이 엔진으로 옮겼을 때 달라진 점.

- [x] **계산 그래프와 역전파**: 연산 노드, 연쇄 법칙, 위상 정렬 ([3단계 포스트](/2026/12/29/mini-gpt-stage-3-autodiff.html))
- [x] **기울기 검증**: 수치 미분과 비교하는 테스트 ([3단계 포스트](/2026/12/29/mini-gpt-stage-3-autodiff.html))
- [x] **작은 신경망 학습**: 직접 만든 엔진으로 MLP 학습, 손실 수렴 확인 ([3단계 포스트](/2026/12/29/mini-gpt-stage-3-autodiff.html))

## 4단계: 토크나이저

**목표.** GPT에 넣을 텍스트를 **토큰 ID의 나열**로 바꿉니다. 문자 단위로 시작해 BPE 같은 서브워드 방식까지 보고, 어휘 크기가 모델 크기·시퀀스 길이·학습 시간에 어떤 영향을 주는지 판단해 하나를 고릅니다. 개념 배경은 [CS336 1강 — 토크나이제이션](/2026/06/26/cs336-lecture-1-overview-and-tokenization.html)을 참고합니다.

**만들 것.** Python 토크나이저(문자 단위 → 단순 BPE), 인코딩·디코딩 함수, 6단계 학습에 쓸 코퍼스를 토큰화해 저장하는 스크립트.

**완료 기준.** 인코딩 후 디코딩하면 원문이 그대로 복원되고, 사용할 토크나이저와 어휘 크기를 고른 근거를 적었다.

**기록할 결과.** 방식별 어휘 크기와 평균 토큰 길이, 한국어 텍스트에서 생긴 문제(바이트·자모 분해 등), 최종 선택과 버린 대안.

- [x] **문자 단위 토크나이저**: 어휘 구축, 인코딩·디코딩, 왕복 복원 테스트 ([4단계 포스트](/2026/12/29/mini-gpt-stage-4-tokenizer.html))
- [x] **서브워드(BPE) 토크나이저**: 병합 규칙 학습, 문자 단위와 길이·어휘 비교 ([4단계 포스트](/2026/12/29/mini-gpt-stage-4-tokenizer.html))
- [x] **코퍼스 토큰화**: 학습·검증 데이터 준비, 토크나이저 선택 근거 기록 ([4단계 포스트](/2026/12/29/mini-gpt-stage-4-tokenizer.html))

## 5단계: PyTorch로 미니 GPT 만들기 — 임베딩 · 어텐션 · 다음 토큰 예측

**목표.** 이 시리즈의 중심입니다. 토큰 임베딩과 위치 정보, 인과적(causal) 셀프 어텐션, 피드포워드, 다음 토큰 예측 헤드를 직접 조립합니다. 3단계에서 자동 미분을 만들어 봤기 때문에, 여기서 PyTorch autograd에 맡기는 부분이 무엇인지 분명히 알고 씁니다. 구조적 배경은 [CS336 3강 — 아키텍처와 하이퍼파라미터](/2026/06/26/cs336-lecture-3-architectures-hyperparameters.html)를, 위치 정보를 넣는 방식(학습형 절대 위치 임베딩, sinusoidal, RoPE, NoPE 등)은 Sebastian Raschka의 [Understanding Positional Embeddings in Modern LLMs](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings)를 참고해 하나를 고르고 근거를 남깁니다.

**만들 것.** 토큰·위치 임베딩, 마스크가 적용된 멀티헤드 셀프 어텐션, 피드포워드 블록, 잔차 연결과 정규화, 출력 로짓까지 이어지는 미니 GPT 모듈. 처음에는 단일 헤드 어텐션을 행렬 연산으로 풀어 써 본 뒤 멀티헤드로 넓힙니다.

**완료 기준.** 무작위 가중치 모델이 올바른 모양의 로짓을 내고, 초기 교차 엔트로피 손실이 균등 분포 이론값(ln 어휘 크기) 근처이며, 미래 토큰을 보지 못하도록 마스크가 동작함을 테스트로 확인했다.

**기록할 결과.** 모델 구성(층 수·헤드 수·임베딩 차원·컨텍스트 길이)과 파라미터 수, 초기 손실 vs 이론값, 고른 위치 임베딩 방식과 그 이유, 어텐션 가중치를 직접 찍어 본 결과.

- [x] **임베딩과 위치 정보**: 토큰 임베딩, 위치 임베딩 방식 선택과 근거 ([5단계 포스트](/2026/12/29/mini-gpt-stage-5-model.html))
- [x] **인과적 셀프 어텐션**: Q·K·V, 스케일드 닷프로덕트, 마스크, 단일 헤드 → 멀티헤드 ([5단계 포스트](/2026/12/29/mini-gpt-stage-5-model.html))
- [x] **블록 조립과 출력**: 피드포워드·잔차·정규화, 다음 토큰 로짓, 초기 손실 검증 ([5단계 포스트](/2026/12/29/mini-gpt-stage-5-model.html))

## 6단계: CPU 학습 · 저장과 재로딩 · 텍스트 생성

**목표.** 5단계의 모델을 MacBook CPU에서 **실제로 학습**시킵니다. 학습이 현실적인 시간 안에 끝나도록 모델과 데이터 크기를 조정하고, 학습된 모델을 저장했다가 다시 불러와 텍스트를 생성합니다. 연산량·메모리를 미리 어림하는 방법은 [CS336 2강 — PyTorch와 자원 회계](/2026/06/26/cs336-lecture-2-pytorch-resource-accounting.html)를 참고합니다.

**만들 것.** 배치 샘플링·옵티마이저·학습 루프, 주기적 손실 로깅, 체크포인트 저장·재로딩(모델 가중치와 설정·토크나이저를 함께), 자기회귀 생성 함수.

**완료 기준.** 학습 후 손실이 초기값보다 충분히 내려갔고, 저장한 모델을 새 프로세스에서 다시 불러와 생성했을 때 같은 시드에서 같은 결과가 나온다.

**기록할 결과.** 학습 설정과 총 학습 시간, 스텝당 시간, 손실 변화, 학습 전·중간·후 생성 샘플 비교, 재로딩에서 빠뜨려 실패한 것(설정·어휘 불일치 등).

- [x] **학습 루프**: 배치 샘플링, 옵티마이저, 손실 로깅, CPU 학습 시간 측정 ([6단계 포스트](/2026/12/29/mini-gpt-stage-6-training-and-generation.html))
- [x] **저장과 재로딩**: 가중치 + 설정 + 토크나이저 체크포인트, 재현성 확인 ([6단계 포스트](/2026/12/29/mini-gpt-stage-6-training-and-generation.html))
- [x] **텍스트 생성**: 자기회귀 생성, 학습 단계별 샘플 비교 ([6단계 포스트](/2026/12/29/mini-gpt-stage-6-training-and-generation.html))

## 7단계: 학습 손실과 검증 손실 비교

**목표.** 손실이 내려간다고 모델이 언어를 배운 것은 아닙니다. 학습 데이터를 외웠을 수도 있습니다. 학습에 쓰지 않은 **검증 세트**의 손실을 함께 보며, 언제부터 외우기 시작하는지(과적합)를 판단합니다.

**만들 것.** 학습·검증 분리, 주기적 검증 손실 측정, 두 손실 곡선을 함께 그리는 스크립트, 과적합을 바꿔 보는 실험(모델 크기·드롭아웃·데이터 양·학습 스텝).

**완료 기준.** 두 손실 곡선이 함께 그려졌고, 과적합이 시작되는 지점과 이를 늦추거나 앞당긴 설정 변경을 최소 하나 확인했다.

**기록할 결과.** 학습·검증 손실 곡선, 두 곡선이 벌어지기 시작한 스텝, 설정별 비교 표, 검증 손실이 가장 낮은 체크포인트와 그 생성 샘플.

- [x] **학습 · 검증 분리와 측정**: 데이터 분할, 주기적 검증 손실 계산 ([7단계 포스트](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html))
- [x] **손실 곡선 비교**: 두 곡선 시각화, 과적합 시점 판단 ([7단계 포스트](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html))
- [x] **과적합 실험**: 모델 크기·드롭아웃·데이터 양 중 하나 이상 바꿔 비교 ([7단계 포스트](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html))

## 8단계: 생성 설정에 따른 출력 비교

**목표.** 같은 모델이라도 **어떻게 뽑느냐**에 따라 출력이 크게 달라집니다. 로짓을 확률로 바꾸고 다음 토큰을 고르는 단계의 설정(temperature, top-k, top-p 등)을 바꿔 가며, 반복·붕괴·무의미한 출력이 어디서 오는지 확인합니다.

**만들 것.** greedy, temperature 샘플링, top-k, top-p를 지원하는 생성 함수와, 같은 프롬프트·같은 시드 묶음으로 설정별 출력을 모아 비교하는 스크립트.

**완료 기준.** 설정별 출력 샘플을 한 표로 비교했고, 이 모델에 맞는 생성 설정을 근거와 함께 골랐다.

**기록할 결과.** 설정별 샘플, temperature에 따른 다양성·반복의 변화, greedy에서 반복 루프가 생기는 사례, 최종 선택 설정과 그 이유, 그리고 **설정으로는 고칠 수 없고 학습을 바꿔야 하는 문제**의 목록.

- [x] **샘플링 전략 구현**: greedy, temperature, top-k, top-p ([8단계 포스트](/2026/12/29/mini-gpt-stage-8-sampling.html))
- [x] **설정별 출력 비교**: 같은 프롬프트·시드로 출력 표 작성 ([8단계 포스트](/2026/12/29/mini-gpt-stage-8-sampling.html))
- [x] **결론 정리**: 선택한 설정, 생성 설정의 한계와 학습으로 넘길 문제 ([8단계 포스트](/2026/12/29/mini-gpt-stage-8-sampling.html))

## 결과는 이렇게 기록합니다

단계 포스트는 모두 같은 틀을 따릅니다. 목적은 나중에 다시 읽었을 때 **무엇을 만들었고, 무엇을 쟀고, 무엇을 결정했는지**가 바로 보이게 하는 것입니다.

| 섹션 | 담을 내용 |
| --- | --- |
| **목표와 완료 기준** | 이 커리큘럼에서 정한 그 단계의 목표와 완료 기준을 그대로 옮기고, 달성 여부를 먼저 밝힙니다 |
| **만든 것** | 구조와 핵심 코드 발췌(전체 코드는 저장소 링크), 실행 방법 |
| **측정 결과** | 표나 그래프로 정리한 숫자 — 손실, 학습 시간, 파라미터 수, 기울기 검증 오차. 측정 조건(모델 구성, 데이터, 시드, 하드웨어)을 함께 적습니다 |
| **실패와 막힌 곳** | 동작하지 않은 것, 예상과 다른 결과, 원인 추정. 실패도 결과입니다 |
| **결정과 근거** | 이 단계에서 내린 선택(어휘 크기·위치 임베딩·모델 크기 등)과 버린 대안 |
| **내 코드로 설명하기** | 이 단계의 핵심 개념을 내 코드의 특정 함수·줄을 가리키며 설명하는 짧은 단락 — 이 시리즈의 질문에 대한 단계별 답 |

**규칙:**

- 손실·시간에는 항상 **측정 조건**을 붙입니다. 하드웨어와 시드가 없는 숫자는 재현할 수 없습니다.
- 코드는 저장소에 남기고, 포스트에는 설명에 필요한 발췌만 둡니다.
- 단계 포스트의 front matter는 `series: Mini-GPT-From-Scratch`, `categories: [Technology, LLM]`을 쓰고, `date`는 발행 당일 날짜에 시각을 단계 순서대로 올려(`00:01:00`, `00:02:00`, …) 시리즈 페이지에서 커리큘럼 → 1단계 → 2단계 순으로 보이게 합니다.
- 단계 포스트를 발행하면 이 커리큘럼의 체크박스·링크·진행률을 함께 갱신합니다.

## 핵심 포인트

- **한 번은 손으로, 그다음은 프레임워크로.** 기울기를 손으로 유도하고(2단계), 자동 미분을 직접 만든 뒤(3단계) PyTorch로 넘어갑니다. 프레임워크가 숨기는 것을 알아야 그것을 설명할 수 있습니다.
- **작게 만들어야 끝까지 돌릴 수 있습니다.** CPU에서 학습이 끝나는 크기라야 설정을 바꿔 가며 반복 실험할 수 있고, 반복 실험을 해야 "왜"에 답할 수 있습니다.
- **초기 손실은 첫 번째 테스트입니다.** 무작위 모델의 손실이 ln(어휘 크기) 근처가 아니라면, 학습을 시작하기 전에 버그부터 찾아야 합니다.
- **학습 손실만 보면 속습니다.** 검증 손실과 실제 생성 샘플을 함께 봐야 모델이 배운 것인지 외운 것인지 구분할 수 있습니다.

## 참고 자료

1. **[CS336: 밑바닥부터 만드는 언어 모델](/2026/06/26/cs336-llm-from-scratch-curriculum.html)**: 이 시리즈의 이론적 배경. 특히 [1강 — 토크나이제이션](/2026/06/26/cs336-lecture-1-overview-and-tokenization.html), [2강 — PyTorch와 자원 회계](/2026/06/26/cs336-lecture-2-pytorch-resource-accounting.html), [3강 — 아키텍처와 하이퍼파라미터](/2026/06/26/cs336-lecture-3-architectures-hyperparameters.html).
2. **Sebastian Raschka, [Understanding Positional Embeddings in Modern LLMs](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings)**: 학습형 절대 위치 임베딩, sinusoidal, RoPE, partial RoPE·NoPE를 비교한 글. 5단계의 위치 정보 설계에 씁니다.
3. **PyTorch 문서**: `nn.Module`, autograd, `torch.save`/`torch.load`, 시드 고정과 재현성.
4. **[LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html)**: 같은 날 시작하는 짝 프로젝트. 이 시리즈가 LLM을 **안에서 만들어 보는** 프로젝트라면, 그쪽은 LLM을 **바깥에서 재는** 프로젝트입니다.
5. **(선택) Hong, 「실리콘밸리 개발자가 알려주는 임베딩과 Mini GPT」**: 이 프로젝트의 아이디어 출처가 소개한 유료 강의. 시리즈 진행에 필요하지 않으며, 막혔을 때 비교해 볼 참고 자료로만 둡니다.

## 결론

어텐션을 "이해했다"고 말하기는 쉽지만, 그것을 증명하는 가장 확실한 방법은 **직접 만든 코드가 학습되고 말을 하는 것**을 보는 것입니다. 이 프로젝트는 벡터 한 줄에서 출발해 CPU 위에서 학습되는 작은 GPT까지 가는 여정입니다. 8단계를 마쳤을 때 어텐션 가중치와 손실 곡선, 생성 샘플을 내 코드의 특정 줄과 연결해 설명할 수 있다면 이 시리즈의 질문에 답한 것입니다.

### 다음 학습 (Next Learning)

- [1단계 · 벡터와 임베딩 기초](/2026/12/29/mini-gpt-stage-1-vectors-and-embeddings.html)
- [2단계 · TypeScript로 Word2Vec 만들기](/2026/12/29/mini-gpt-stage-2-word2vec.html)
- [3단계 · TypeScript로 자동 미분 만들기](/2026/12/29/mini-gpt-stage-3-autodiff.html)
- [4단계 · 토크나이저](/2026/12/29/mini-gpt-stage-4-tokenizer.html)
- [5단계 · PyTorch로 미니 GPT 만들기](/2026/12/29/mini-gpt-stage-5-model.html)
- [6단계 · CPU 학습, 저장, 생성](/2026/12/29/mini-gpt-stage-6-training-and-generation.html)
- [7단계 · 학습 손실과 검증 손실 비교](/2026/12/29/mini-gpt-stage-7-train-vs-validation-loss.html)
- [8단계 · 생성 설정에 따른 출력 비교](/2026/12/29/mini-gpt-stage-8-sampling.html)
- [LLM Eval Harness Project Curriculum](/2026/11/17/llm-eval-harness-project-curriculum.html) — LLM을 바깥에서 재는 짝 프로젝트
- [CS336: 밑바닥부터 만드는 언어 모델](/2026/06/26/cs336-llm-from-scratch-curriculum.html) — 이론적 배경이 되는 강의 정리 시리즈
- [Understanding Positional Embeddings in Modern LLMs](https://magazine.sebastianraschka.com/p/understanding-positional-embeddings) — 5단계 위치 정보 설계의 참고 글
