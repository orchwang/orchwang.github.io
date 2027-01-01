---
layout: post
title: "Mini GPT 4단계: 한국어 코퍼스로 BPE 토크나이저 만들기"
date: 2026-12-29 00:04:00
categories: [Technology, LLM]
series: Mini-GPT-From-Scratch
tags: [llm, tokenization, bpe, python, projects]
published: true
excerpt: "문자 단위 토크나이저와 바이트 BPE를 직접 만들고 이 위키의 글 434편으로 비교했습니다. 어휘 4,096개를 골랐고, 검증 문서의 토큰 95.5%가 온전한 글자로 이뤄졌습니다. 학습과 검증 데이터를 문서 단위로 나누고 겹치는 문장도 검사했습니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="문장 임베딩은 단어를 벡터로 바꿉니다는 18글자이고 UTF-8로 46바이트다. 자주 나온 바이트 쌍을 합치면 어휘 4,096개에서 토큰 10개가 된다." viewBox="0 0 640 300" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>문장이 바이트를 거쳐 토큰이 되는 과정</title>
  <defs>
    <marker id="mg4-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="mg4-b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
  </defs>
  <text x="320" y="24" text-anchor="middle" font-size="15" fill="currentColor" font-weight="700">글자 18개 → 바이트 46개 → 토큰 10개</text>
  <text x="20" y="70" text-anchor="start" font-size="13" fill="currentColor" font-weight="700">글자</text>
  <rect x="100" y="48" width="52" height="34" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="126" y="70" text-anchor="middle" font-size="15" fill="currentColor">임</text>
  <rect x="158" y="48" width="52" height="34" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="184" y="70" text-anchor="middle" font-size="15" fill="currentColor">베</text>
  <rect x="216" y="48" width="52" height="34" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="242" y="70" text-anchor="middle" font-size="15" fill="currentColor">딩</text>
  <rect x="274" y="48" width="52" height="34" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="300" y="70" text-anchor="middle" font-size="15" fill="currentColor">은</text>
  <text x="342" y="70" text-anchor="start" font-size="14" fill="currentColor">단어를 벡터로 바꿉니다.</text>
  <text x="20" y="140" text-anchor="start" font-size="13" fill="currentColor" font-weight="700">바이트</text>
  <rect x="100.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="112.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">ec</text>
  <rect x="129.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="141.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">9e</text>
  <rect x="158.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="170.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">84</text>
  <rect x="187.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="199.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">eb</text>
  <rect x="216.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="228.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">b2</text>
  <rect x="245.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="257.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">a0</text>
  <rect x="274.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="286.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">eb</text>
  <rect x="303.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="315.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">94</text>
  <rect x="332.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="344.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">a9</text>
  <rect x="361.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="373.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">ec</text>
  <rect x="390.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="402.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">9d</text>
  <rect x="419.0" y="122" width="25" height="30" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="431.5" y="142" text-anchor="middle" font-size="12" fill="currentColor">80</text>
  <text x="456" y="142" text-anchor="start" font-size="13" fill="currentColor">… 나머지 34바이트</text>
  <line x1="214" y1="88" x2="214" y2="116" stroke="currentColor" stroke-width="2" marker-end="url(#mg4-a)"/>
  <line x1="214" y1="158" x2="214" y2="188" stroke="currentColor" stroke-width="2" marker-end="url(#mg4-a)"/>
  <text x="226" y="106" text-anchor="start" font-size="12" fill="currentColor">UTF-8</text>
  <text x="226" y="178" text-anchor="start" font-size="12" fill="currentColor">자주 나온 쌍부터 합치기</text>
  <text x="20" y="216" text-anchor="start" font-size="13" fill="currentColor" font-weight="700">토큰</text>
  <rect x="100" y="194" width="34" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="117.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">임</text>
  <rect x="140" y="194" width="34" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="157.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">베</text>
  <rect x="180" y="194" width="34" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="197.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">딩</text>
  <rect x="220" y="194" width="34" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="237.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">은</text>
  <rect x="260" y="194" width="40" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="280.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">␣단</text>
  <rect x="306" y="194" width="44" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="328.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">어를</text>
  <rect x="356" y="194" width="54" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="383.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">␣벡터</text>
  <rect x="416" y="194" width="34" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="433.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">로</text>
  <rect x="456" y="194" width="88" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="500.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">␣바꿉니다</text>
  <rect x="550" y="194" width="24" height="34" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="562.0" y="216" text-anchor="middle" font-size="14" fill="currentColor">.</text>
  <text x="320" y="262" text-anchor="middle" font-size="13" fill="currentColor">␣는 앞에 붙은 공백이다. 자주 나온 말일수록 긴 토큰이 된다.</text>
</svg>
<figcaption>실제로 만든 어휘 4,096개짜리 토크나이저가 이 문장을 나눈 결과다.</figcaption>
</figure>

[Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)의 4단계입니다. GPT는 글자를 받지 않고 번호의 나열을 받습니다. 텍스트를 번호로 바꾸고 되돌리는 도구가 토크나이저입니다. 이 단계부터 언어를 Python으로 바꿉니다. 개념 배경은 [CS336 1강: 개요와 토크나이제이션](/2026/06/26/cs336-lecture-1-overview-and-tokenization.html)에 정리해 두었습니다.

## 목표와 완료 기준

> **목표.** GPT에 넣을 텍스트를 토큰 ID의 나열로 바꿉니다. 문자 단위로 시작해 BPE 같은 서브워드 방식까지 보고, 어휘 크기가 미치는 영향을 판단해 하나를 고릅니다.
>
> **완료 기준.** 인코딩 후 디코딩하면 원문이 그대로 복원되고, 사용할 토크나이저와 어휘 크기를 고른 근거를 적었다.

**달성했습니다.** 바이트 BPE는 검증 문서 43편을 모두 원문 그대로 복원했습니다. 문자 단위 토크나이저는 학습 문서에 없던 글자 때문에 복원에 실패했습니다. 최종 선택은 어휘 4,096개짜리 바이트 BPE입니다.

```mermaid
flowchart TD
    A["위키 글 434편<br/>본문만 추출"] --> B["문서 단위 분리<br/>학습 391편, 검증 43편"]
    B --> C["검증 쪽에서<br/>학습과 같은 줄 제거"]
    B --> D["학습 문서만으로<br/>BPE 병합 규칙 학습"]
    D --> E["어휘 4,096개"]
    E --> F["train.bin"]
    E --> G["validation.bin"]
    C --> G
```

## 만든 것

### 문자 단위 토크나이저

학습 문서에 나온 글자마다 번호를 하나씩 줍니다. 코드는 짧지만 처음 보는 글자에는 번호가 없습니다. 이런 글자는 `U+FFFD`(�)로 바꿉니다.

### 바이트 BPE 토크나이저

BPE는 자주 나란히 나오는 두 토큰을 한 토큰으로 합치는 일을 반복합니다. 시작 토큰은 바이트 256개입니다. 모든 텍스트는 UTF-8 바이트로 쓸 수 있으므로 처음 보는 글자도 표현할 수 있습니다.

```python
def merge_pair(ids: list[int], pair: Pair, new_id: int) -> list[int]:
    merged, i = [], 0
    while i < len(ids):
        if i + 1 < len(ids) and (ids[i], ids[i + 1]) == pair:
            merged.append(new_id)
            i += 2
        else:
            merged.append(ids[i])
            i += 1
    return merged
```

병합 규칙은 학습한 순서대로 순위를 갖습니다. 인코딩할 때는 텍스트를 공백과 문자 종류로 나눈 다음, 각 조각에서 순위가 가장 앞선 쌍부터 합칩니다.

```python
def _encode_chunk(self, chunk: str) -> list[int]:
    if chunk not in self._cache:
        ids = list(chunk.encode())
        while len(ids) > 1:
            pair = min(zip(ids, ids[1:]), key=lambda p: self.ranks.get(p, len(self.ranks)))
            if pair not in self.ranks:
                break
            ids = merge_pair(ids, pair, 256 + self.ranks[pair])
        self._cache[chunk] = ids
    return self._cache[chunk]
```

병합은 앞에서부터 차례로 배우므로, 어휘 8,192개로 한 번 학습한 뒤 규칙을 앞에서 잘라 쓰면 더 작은 어휘의 토크나이저가 됩니다. 이 성질을 테스트로 확인하고 비교 실험에 썼습니다.

전체 코드는 [`py/minigpt/tokenizer.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/minigpt/tokenizer.py), 데이터 분리는 [`py/minigpt/corpus.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/minigpt/corpus.py), 실험은 [`py/minigpt/stage4.py`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/py/minigpt/stage4.py)에 있습니다.

### 실행 방법

```bash
cd orc-mini-gpt/py
uv run pytest
uv run python -m minigpt.stage4
```

이 명령은 실제로 읽은 코퍼스와 그때 만든 학습·검증 토큰 파일, BPE 병합표의 해시를 `data/manifest.json`에 함께 기록합니다. 코퍼스만 교체하면 예전 토큰을 새 학습에 사용할 수 없습니다. 새 코퍼스로 학습하기 전에 이 명령을 다시 실행합니다.

## 측정 결과

코퍼스는 저장소에 들어 있는 이 위키의 글 434편입니다(위키 커밋 `90f50dd` 시점). 코드, 표, 그림, 링크 목록, 제목 줄을 빼고 본문만 남겼습니다. 분리 시드는 0입니다. 원본은 [`results/stage4/results.json`](https://github.com/hwangjongtaek/orc-mini-gpt/blob/main/results/stage4/results.json)입니다.

### 학습과 검증 데이터

| 세트 | 문서 | 글자 | 토큰 |
| --- | --- | --- | --- |
| 학습 | 391 | 2,554,573 | 1,344,810 |
| 검증 | 43 | 280,341 | 146,669 |

한 문서 안을 잘라 나누면 같은 글의 앞뒤가 학습과 검증에 함께 들어갑니다. 그러면 7단계의 검증 손실이 실제보다 좋아 보입니다. 그래서 문서를 통째로 한쪽에만 넣었습니다. 병합 규칙도 학습 문서만 보고 배웠습니다.

문서를 나눠도 여러 글에 똑같이 쓴 문장이 있으면 새어 나갑니다. "여기서부터는 원문 요약이 아니라 내 관점이다." 같은 문장입니다. 학습 문서에 그대로 있는 10글자 이상의 줄을 검증 쪽에서 45줄(1,529글자) 뺐습니다.

남은 겹침은 연속한 8단어 구절로 쟀습니다. 검증 문서의 구절 60,092개 중 156개(0.26%)가 학습 문서에도 있었습니다. 겹침이 가장 많은 문서는 다음과 같습니다.

| 검증 문서 | 8단어 구절 | 학습 문서와 겹침 | 비율 |
| --- | --- | --- | --- |
| `2026-06-19-architecture-essential-curriculum.md` | 897 | 21 | 2.3% |
| `2026-09-20-mini-vibe-check-typesafe-jev.md` | 923 | 21 | 2.3% |
| `2026-01-03-rust-lang-개요.md` | 270 | 6 | 2.2% |
| `2026-11-21-hoyo-style-m10-props-architecture.md` | 1,466 | 23 | 1.6% |
| `2026-06-25-data-engineering-essential-curriculum.md` | 1,086 | 17 | 1.6% |

가장 높은 비율이 2.3%라 거의 같은 문서가 양쪽에 있지는 않습니다. 다만 같은 시리즈의 글은 주제와 용어를 공유합니다. 검증 손실은 "처음 보는 글"의 손실이지 "처음 보는 주제"의 손실은 아닙니다.

### 방식과 어휘 크기 비교

| 방식 | 어휘 크기 | 검증 토큰 수 | 토큰당 글자 | 온전한 글자로 된 토큰 | 학습에서 1~49번 등장 | 왕복 복원 |
| --- | --- | --- | --- | --- | --- | --- |
| 문자 단위 | 1,675 | 280,341 | 1.00 | - | - | 안 됨 |
| 바이트 | 257 | 605,378 | 0.46 | 19.4% | 14 | 됨 |
| BPE 512 | 512 | 298,076 | 0.94 | 49.3% | 15 | 됨 |
| BPE 1024 | 1,024 | 221,437 | 1.27 | 75.8% | 19 | 됨 |
| BPE 2048 | 2,048 | 176,006 | 1.59 | 89.3% | 74 | 됨 |
| BPE 4096 | 4,096 | 146,626 | 1.91 | 95.5% | 338 | 됨 |
| BPE 8192 | 8,192 | 127,429 | 2.20 | 97.9% | 3,635 | 됨 |

토큰 수와 비율은 검증 문서 280,341글자에서 쟀습니다.

<figure class="post-figure">
<svg role="img" aria-label="어휘가 512에서 8192로 늘면 토큰당 글자 수가 0.94에서 2.20로 늘어나는 선 그래프. 어휘를 두 배로 늘릴 때마다 약 0.3글자씩 늘어난다." viewBox="0 0 640 360" width="640" xmlns="http://www.w3.org/2000/svg">
  <title>어휘 크기와 토큰 하나에 담기는 글자 수</title>
  <text x="320.0" y="20.0" font-size="13" fill="currentColor" text-anchor="middle" font-weight="700">어휘 크기와 토큰 하나에 담기는 글자 수</text>
  <line x1="58" y1="282.8" x2="622" y2="282.8" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="286.8" font-size="13" fill="currentColor" text-anchor="end">1</text>
  <line x1="58" y1="197.1" x2="622" y2="197.1" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="201.1" font-size="13" fill="currentColor" text-anchor="end">1.5</text>
  <line x1="58" y1="111.3" x2="622" y2="111.3" stroke="currentColor" stroke-width="1" opacity="0.15"/>
  <text x="50.0" y="115.3" font-size="13" fill="currentColor" text-anchor="end">2</text>
  <text x="58.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">512</text>
  <text x="199.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">1,024</text>
  <text x="340.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">2,048</text>
  <text x="481.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">4,096</text>
  <text x="622.0" y="326.0" font-size="13" fill="currentColor" text-anchor="middle">8,192</text>
  <line x1="58" y1="306" x2="622" y2="306" stroke="currentColor" stroke-width="1.5"/>
  <text x="340.0" y="350.0" font-size="13" fill="currentColor" text-anchor="middle">어휘 크기 (로그 눈금)</text>
  <text x="8.0" y="54.0" font-size="13" fill="currentColor" >글자/토큰</text>
  <line x1="148.0" y1="40" x2="174.0" y2="40" stroke="var(--accent-color)" stroke-width="2.2"/>
  <text x="180.0" y="44.0" font-size="13" fill="currentColor" >BPE (검증 문서)</text>
  <polyline points="58.0,293.0 199.0,237.2 340.0,181.1 481.0,126.4 622.0,77.0" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <circle cx="58.0" cy="293.0" r="4" fill="var(--accent-color)"/>
  <circle cx="199.0" cy="237.2" r="4" fill="var(--accent-color)"/>
  <circle cx="340.0" cy="181.1" r="4" fill="var(--accent-color)"/>
  <circle cx="481.0" cy="126.4" r="4" fill="var(--accent-color)"/>
  <circle cx="622.0" cy="77.0" r="4" fill="var(--accent-color)"/>
</svg>
<figcaption>어휘를 두 배로 늘릴 때마다 토큰 하나에 담기는 글자가 약 0.3개씩 늘어난다.</figcaption>
</figure>

어휘를 두 배로 늘릴 때 줄어드는 토큰 수는 점점 작아집니다. 512에서 1,024로 갈 때 25.7%, 1,024에서 2,048로 갈 때 20.5%, 2,048에서 4,096으로 갈 때 16.7%, 4,096에서 8,192로 갈 때 13.1% 줄었습니다.

토큰의 길이 분포도 달라집니다. "글자 조각"은 한글 한 글자를 이루는 3바이트 중 일부만 담은 토큰입니다.

| 방식 | 글자 조각 | 1글자 | 2글자 | 3글자 | 4글자 | 5글자 | 6+글자 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BPE 512 | 39.2% | 50.8% | 9.3% | 0.6% | 0.1% | 0.0% | 0.0% |
| BPE 1024 | 17.8% | 53.9% | 23.9% | 3.7% | 0.5% | 0.1% | 0.0% |
| BPE 2048 | 7.7% | 48.9% | 28.5% | 12.1% | 2.1% | 0.5% | 0.2% |
| BPE 4096 | 3.0% | 42.3% | 27.8% | 19.7% | 5.2% | 1.4% | 0.7% |
| BPE 8192 | 1.4% | 35.8% | 25.7% | 23.6% | 9.2% | 2.7% | 1.6% |

### 실제로 나뉜 모습

| 문장 | 어휘 | 토큰 수 | 토큰 |
| --- | --- | --- | --- |
| 임베딩은 단어를 벡터로 바꿉니다. | 512 | 22 | `<ec 9e>` `<84>` `<eb b2>` `<a0>` `<eb>` `<94>` `<a9>` `은` `␣단` `어` `를` `<20 eb b2>` `<a1>` `터` `로` `<20 eb b0>` `<94>` `<ea>` `<bf>` `<89>` `니다` `.` |
| 임베딩은 단어를 벡터로 바꿉니다. | 4096 | 10 | `임` `베` `딩` `은` `␣단` `어를` `␣벡터` `로` `␣바꿉니다` `.` |
| 임베딩은 단어를 벡터로 바꿉니다. | 8192 | 9 | `임` `베딩` `은` `␣단` `어를` `␣벡터` `로` `␣바꿉니다` `.` |
| 학습률을 낮추자 손실이 내려갔습니다. | 512 | 24 | `<ed 95>` `<99>` `습` `<eb a5>` `<a0>` `을` `<20 eb 82>` `<ae>` `<ec b6>` `<94>` `자` `<20 ec 86>` `<90>` `<ec 8b>` `<a4>` `이` `<20 eb 82>` `<b4>` `<eb a0>` `<a4>` `<ea b0>` `<94>` `습니다` `.` |
| 학습률을 낮추자 손실이 내려갔습니다. | 4096 | 13 | `학습` `률` `을` `␣낮` `추` `자` `␣손실` `이` `␣내려` `<ea b0>` `<94>` `습니다` `.` |
| 학습률을 낮추자 손실이 내려갔습니다. | 8192 | 10 | `학습` `률을` `␣낮` `추` `자` `␣손실이` `␣내려` `갔` `습니다` `.` |
| PostgreSQL의 MVCC | 512 | 14 | `P` `o` `st` `g` `re` `S` `Q` `L` `의` `␣` `M` `V` `C` `C` |
| PostgreSQL의 MVCC | 4096 | 7 | `P` `ostgreSQL` `의` `␣M` `V` `C` `C` |
| PostgreSQL의 MVCC | 8192 | 6 | `PostgreSQL` `의` `␣M` `V` `C` `C` |
| 뷁스러운 신조어 | 512 | 12 | `<eb>` `<b7>` `<81>` `스` `러` `<ec 9a>` `<b4>` `<20 ec 8b>` `<a0>` `<ec>` `<a1 b0>` `어` |
| 뷁스러운 신조어 | 4096 | 8 | `<eb>` `<b7>` `<81>` `스` `러운` `␣신` `조` `어` |
| 뷁스러운 신조어 | 8192 | 8 | `<eb>` `<b7>` `<81>` `스` `러운` `␣신` `조` `어` |

`␣`는 앞에 붙은 공백, `<ec 9e>`는 글자가 되지 못한 바이트입니다. 어휘 512에서는 "임베딩은"의 앞 세 글자가 토큰 7개로 쪼개집니다. 어휘 4,096에서는 글자마다 토큰 하나입니다.

병합 규칙 8,192개를 배우는 데 62초가 걸렸습니다. Apple M2 Max(32GB)에서 Python 코드로 한 번 잰 값이고, 다른 앱이 함께 실행 중이었습니다.

## 실패와 막힌 곳

**문자 단위 토크나이저는 왕복 복원에 실패했습니다.** 검증 문서에 학습 문서에 없던 글자가 29번 나왔습니다. `갛`, `꿸`, `뭇` 같은 한글과 한자, 첨자, 이모지입니다. 한글은 완성형 글자만 11,172개라 학습 문서가 모두 담지 못합니다. 어휘를 검증 문서까지 넣어 만들면 숫자는 좋아지지만, 새 글에서는 같은 일이 다시 생깁니다.

**한글은 바이트에서 시작하면 손해를 봅니다.** 한글 한 글자는 UTF-8로 3바이트입니다. 병합 없이 바이트만 쓰면 토큰 하나에 0.46글자가 담깁니다. 문자 단위보다 시퀀스가 두 배 넘게 깁니다. 처음 배운 병합 20개도 대부분 `ec 9d` 같은 글자 조각이었습니다. 어휘의 앞부분을 글자를 다시 조립하는 데 쓰는 셈입니다.

**조각난 토큰은 생성할 때 깨진 글자를 만들 수 있습니다.** 어휘 4,096에서도 토큰의 4.5%는 온전한 글자가 아닙니다. 모델이 앞 조각만 내고 다른 토큰을 이어 붙이면 `�`가 나옵니다. 디코더는 이런 바이트를 만나도 멈추지 않고 `�`로 표시합니다. 실제로 나오는지는 6단계와 8단계에서 확인합니다.

**작은 텍스트에서는 요청한 어휘 크기를 채우지 못했습니다.** 테스트용 문장으로 어휘 330개를 요청했더니 328개에서 멈췄습니다. 두 번 이상 나오는 쌍이 바닥났기 때문입니다. 오류가 아니라 맞는 동작이라 테스트의 요청 크기를 줄였습니다.

## 결정과 근거

**바이트 BPE, 어휘 4,096개**를 골랐습니다. 이 선택은 토큰화 결과와 모델 크기를 보고 한 판단입니다. 어휘 크기마다 GPT를 학습시켜 비교하지는 않았습니다.

- **시퀀스 길이.** 컨텍스트가 128토큰이면 어휘 4,096에서 약 245글자, 어휘 1,024에서 약 162글자를 봅니다. 같은 계산량으로 더 긴 문맥을 봅니다.
- **글자 조각.** 온전한 글자로 된 토큰이 89.3%(2,048)에서 95.5%(4,096)로 늘었습니다.
- **모델 크기.** 임베딩 표의 파라미터는 어휘 × 차원입니다. 192차원이면 4,096에서 786,432개이고, 8,192에서는 두 배가 됩니다. 토큰은 13.1%만 줄어듭니다.
- **드문 토큰.** 학습 본문에 1~49번 등장한 토큰은 어휘 4,096에서 338개, 8,192에서 3,635개입니다. 학습 본문에 한 번도 등장하지 않은 토큰은 각각 122개, 203개로 따로 셌습니다. 이 집계는 문서 끝 토큰을 붙이기 전의 본문을 기준으로 합니다.

| 버린 대안 | 이유 |
| --- | --- |
| 문자 단위 | 처음 보는 글자를 복원하지 못하고, 같은 글의 토큰이 1.9배 많음 |
| 자모 분해 | 처음 보는 한글 문제는 풀지만 시퀀스가 길어지고 한자와 이모지는 그대로 남음. 구현해 재지는 않음 |
| 기존 토크나이저 사용 | 이 단계의 목적이 직접 만드는 것 |

## 내 코드로 설명하기

**왜 어떤 텍스트든 복원되나요?** `encode`는 먼저 정규식 `CHUNK`로 텍스트를 나눕니다. 이 식은 한글, 영문, 숫자, 공백, 나머지를 모두 포함하므로 빠지는 글자가 없습니다. 각 조각을 바이트로 바꾸고 `merge_pair`로 이웃한 두 토큰을 합칩니다. 합친 토큰의 바이트는 `self.bytes[left] + self.bytes[right]`, 곧 두 토큰의 바이트를 이어 붙인 것입니다. 합치는 동안 바이트는 사라지지도 순서가 바뀌지도 않습니다. 그래서 `decode`가 바이트를 이어 붙이면 원문이 됩니다.

**어휘 크기는 무엇을 바꾸나요?** 어휘가 크면 같은 글이 짧은 시퀀스가 되지만 임베딩 표와 출력층이 커지고, 토큰 하나가 학습에 등장하는 횟수는 줄어듭니다. 다음 단계에서 만들 모델의 첫 층과 마지막 층의 크기가 여기서 정해졌습니다.

### 다음 학습 (Next Learning)

- [5단계: PyTorch로 미니 GPT 만들기](/2026/12/29/mini-gpt-stage-5-model.html)
- [3단계: TypeScript로 자동 미분 만들기](/2026/12/29/mini-gpt-stage-3-autodiff.html)
- [Mini GPT From Scratch 커리큘럼](/2026/11/17/mini-gpt-from-scratch-curriculum.html)
- [CS336 1강: 개요와 토크나이제이션](/2026/06/26/cs336-lecture-1-overview-and-tokenization.html)
- [CS336 14강: 데이터 필터링과 중복 제거](/2026/06/26/cs336-lecture-14-data-2-filtering-dedup.html)
