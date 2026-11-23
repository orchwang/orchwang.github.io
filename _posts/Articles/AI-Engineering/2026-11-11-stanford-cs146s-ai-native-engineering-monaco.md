---
layout: post
title: "강의실의 10주, 현장의 생존자 — Stanford CS146S와 Monaco 엔지니어링 팀이 말하는 AI 네이티브 엔지니어링 (Latent Space, Mihail Eric)"
date: 2026-11-11
categories: [Articles, AI-Engineering]
tags: [articles, ai, coding-agent, agentic-engineering, agent-harness, code-review, cs-education, open-source, platform-engineering]
published: true
excerpt: "Latent Space 인터뷰 'How Stanford Teaches AI-Native Engineering — Mihail Eric, Monaco'(swyx, 2026-11-08)를 분석·정리한다. Stanford CS146S 'The Modern Software Developer'의 10주 커리큘럼 가운데 무엇이 Monaco의 실제 엔지니어링 팀에서 살아남았는지(Devin 코드 리뷰, 자체 에이전트 워크스페이스 Monocoder, Slack 봇 Hal, 조직 지식으로서의 skills, 스펙 역할을 하는 PR 설명)를 짚고, AI 네이티브 엔지니어링 관행을 설계하는 리드에게 주는 교훈을 정리한다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="위쪽은 CS146S 10주 커리큘럼이 1부터 10까지 칸으로 적힌 강의실 칠판이고, 아래쪽은 Monaco 엔지니어링 팀의 현장이다. 6주차 코드 리뷰 칸에서 화살표가 내려가 산 도구인 Devin 코드 리뷰가 되고, 8주차 백그라운드 에이전트 칸에서 두 화살표가 내려가 직접 지은 에이전트 워크스페이스 Monocoder와 Slack 봇 Hal이 된다. 나머지 칸은 칠판에 흐리게 남아 있다(살아남은 다른 주차는 본문 표 참고)." viewBox="0 0 320 340" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>강의실의 10주에서 현장으로 무엇이 살아남았나</title>
  <defs>
    <marker id="cs146-hd-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="16" y="22" font-size="13" font-weight="700" fill="currentColor">강의실 — CS146S 10주</text>
  <rect x="16" y="30" width="288" height="118" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <g font-size="14" font-weight="700" text-anchor="middle">
    <rect x="23" y="42" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="48" y="69" fill="var(--text-light)">1</text>
    <rect x="79" y="42" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="104" y="69" fill="var(--text-light)">2</text>
    <rect x="135" y="42" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="160" y="69" fill="var(--text-light)">3</text>
    <rect x="191" y="42" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="216" y="69" fill="var(--text-light)">4</text>
    <rect x="247" y="42" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="272" y="69" fill="var(--text-light)">5</text>
    <rect x="23" y="94" width="50" height="44" rx="3" fill="var(--gold-soft)" stroke="var(--accent-color)" stroke-width="2"/>
    <text x="48" y="121" fill="currentColor">6</text>
    <rect x="79" y="94" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="104" y="121" fill="var(--text-light)">7</text>
    <rect x="135" y="94" width="50" height="44" rx="3" fill="var(--gold-soft)" stroke="var(--accent-color)" stroke-width="2"/>
    <text x="160" y="121" fill="currentColor">8</text>
    <rect x="191" y="94" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="216" y="121" fill="var(--text-light)">9</text>
    <rect x="247" y="94" width="50" height="44" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.4"/>
    <text x="272" y="121" fill="var(--text-light)">10</text>
  </g>
  <line x1="52" y1="140" x2="64" y2="204" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#cs146-hd-arrow)"/>
  <line x1="160" y1="140" x2="160" y2="204" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#cs146-hd-arrow)"/>
  <line x1="170" y1="140" x2="248" y2="204" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#cs146-hd-arrow)"/>
  <text x="16" y="180" font-size="13" font-weight="700" fill="currentColor">현장 — Monaco</text>
  <rect x="16" y="188" width="288" height="106" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <g font-size="12" text-anchor="middle">
    <rect x="23" y="208" width="86" height="76" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.5"/>
    <text x="66" y="228" fill="currentColor" font-weight="700">코드 리뷰</text>
    <text x="66" y="248" fill="currentColor">Devin</text>
    <text x="66" y="270" fill="var(--accent-color)" font-weight="700">삼</text>
    <rect x="117" y="208" width="86" height="76" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.5"/>
    <text x="160" y="228" fill="currentColor" font-weight="700">워크스페이스</text>
    <text x="160" y="248" fill="currentColor">Monocoder</text>
    <text x="160" y="270" fill="var(--accent-color)" font-weight="700">지음</text>
    <rect x="211" y="208" width="86" height="76" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.5"/>
    <text x="254" y="228" fill="currentColor" font-weight="700">Slack 봇</text>
    <text x="254" y="248" fill="currentColor">Hal</text>
    <text x="254" y="270" fill="var(--accent-color)" font-weight="700">지음</text>
  </g>
  <text x="160" y="322" font-size="13" text-anchor="middle" fill="var(--text-light)">강의에서 현장으로 무엇이 살아남았나</text>
</svg>
<figcaption>CS146S의 10주 중 대표 사례로 꼽은 6주차(코드 리뷰)와 8주차(백그라운드 에이전트)가 Monaco 현장의 실제 도구로 이어진 모습. 칸과 도구의 연결은 내 매핑이다.</figcaption>
</figure>

## 원문 정보

> - **제목**: How Stanford Teaches AI-Native Engineering — Mihail Eric, Monaco
> - **부제**: What happens when students can one-shot last year's homework? Inside CS146S and the engineering team at Monaco.
> - **출처**: Latent Space, swyx 진행 · 게스트 Mihail Eric (Stanford 겸임교수, Monaco Head of AI) ([latent.space](https://latent.space/))
> - **발행**: 2026-11-08 · 페이지 표기 약 115분 분량 (약 2시간 분량 영상 인터뷰 + 자동 생성 트랜스크립트)
> - **원문 링크**: <https://latent.space/p/cs146s/>
> - **강의 사이트**: [Stanford CS146S — The Modern Software Developer](https://themodernsoftware.dev/)

AI Engineer 유튜브 채널의 구독자 100만 명 돌파 기념 특집이자 AIE CODE 서밋 사전 학습용으로 기획된 인터뷰다. swyx가 쓴 짧은 본문(서문, "Last year's homework takes one prompt", "What Monaco buys, and what it builds", Show notes, Timestamps)과 약 2시간 분량 트랜스크립트로 이루어져 있다. 이 포스트는 본문과 트랜스크립트 전체를 읽고 정리했다. 트랜스크립트는 자동 생성본이라 고유명사 오기가 있다("Devon"은 Devin, "Monarcha"·"monocle"은 Monaco). 아래에서는 바로잡은 표기를 쓴다.

## 한 줄 요약 (TL;DR)

Stanford CS146S 2회차는 "작년 숙제를 프롬프트 한 번에 끝내는" 학생들 때문에 과제를 오픈소스 기여와 메인테이너 리뷰로 바꿨다. 10주 커리큘럼(하니스 내부 → 컨텍스트 → skills → 설정 → agent-ready 코드베이스 → 코드 리뷰 → 보안 → 백그라운드 에이전트 → 팀 인프라 → 소프트웨어 팩토리) 가운데 Monaco 현장에서 살아남은 것은 **검증 가능한 코드베이스, 사서 쓰는 코드 리뷰(Devin), 직접 지은 에이전트 워크스페이스(Monocoder), 두 부류의 사용자를 모두 섬기는 사내 에이전트(Hal), 조직 지식으로서의 skills**다. 원칙은 "**You buy to learn, and you build to keep.**"

## 왜 이 글을 골랐나

AI 네이티브 개발 관행을 다룬 글은 대부분 개인 생산성 이야기이거나 벤더 홍보다. 이 인터뷰는 드물게 **한 사람이 두 자리에서 같은 질문에 답한다.** Mihail Eric은 강의실에서는 "무엇을 가르쳐야 하나"를, Monaco에서는 "무엇을 실제로 굴려야 하나"를 책임진다. swyx의 질문도 그 지점을 겨눈다. 그는 강의 계획서를 훑게 한 다음 "이 중 무엇이 당신 팀과 부딪히고도 살아남았나(which parts survived contact with his own engineering team)"를 묻는다.

팀에 AI 네이티브 관행을 들이려는 리드에게는 이 대조가 바로 쓸모 있다. 10주 커리큘럼은 체크리스트처럼 보이지만, 현장에서는 어떤 항목은 사서 쓰고, 어떤 항목은 직접 짓고, 어떤 항목은 아직 열린 문제로 남는다. 위키의 [AI 네이티브 SDLC 플레이북](/2026/10/14/ai-native-sdlc-playbook.html)이 "무엇을 해야 하나"의 지도라면, 이 글은 "한 팀이 실제로 무엇을 골랐나"의 사례다.

아래 흐름은 10주 커리큘럼과, 각 주차가 Monaco 현장에서 어떤 판정을 받았는지(분석 1절의 표 "내 판정" 열)를 한 장에 겹친 것이다.

```mermaid
flowchart TB
  W1["1주차 · 코딩 에이전트·하니스 내부<br/>내 판정: 살아남음 (제품 쪽)"]
  W2["2주차 · 컨텍스트 엔지니어링, 도구 설계·MCP<br/>내 판정: 근거 없음"]
  W3["3·4주차 · Skills / AGENTS.md·hooks·subagents<br/>내 판정: 재해석되어 살아남음 (절차 → 조직 지식)"]
  W5["5주차 · Agent-ready 코드베이스 — 토대<br/>내 판정: 살아남음 (토대)"]
  W6["6주차 · 에이전트 코드 리뷰<br/>내 판정: 살아남음 (산 것 + 관행)"]
  W7["7주차 · 보안<br/>내 판정: 근거 없음"]
  W8["8주차 · 백그라운드 에이전트<br/>내 판정: 살아남음 (지은 것)"]
  W9["9주차 · AI 네이티브 팀 (LLM 게이트웨이·MCP 포털)<br/>내 판정: 근거 없음"]
  W10["10주차 · 소프트웨어 팩토리<br/>내 판정: 열린 문제"]
  G1["사람이 남는 관문 ①<br/>의도 (무엇을 만들지, 스펙 정의)"]
  G2["사람이 남는 관문 ②<br/>리뷰 (시스템 검증)"]
  W1 --> W2 --> W3 --> W5
  W5 -->|"선행 조건"| W6 --> W7 --> W8 --> W9 --> W10
  W10 --> G1
  W10 --> G2
```

## 핵심 내용

### 1. 작년 숙제는 프롬프트 한 번이면 끝난다

CS146S("The Modern Software Developer")는 2025년 가을에 처음 열렸고 이번이 두 번째다. Mihail에 따르면 수업의 시작은 2024년 11월이었다. 당시 코딩 에이전트 방법론은 "흩어진 블로그 글"뿐이었고, 그는 이를 정식 커리큘럼으로 엮고 싶었다. *Designing Machine Learning Systems* 수업을 가르친 Chip Huyen의 경험을 참고해 9~10개월 동안 준비했고, 학과 위원회에 제안서를 내 개설했다.

1회차는 과제 9개와 자유 주제 캡스톤으로 구성됐다. 과제는 "이 저장소에 AI 코드 리뷰 도구를 돌려 보고 리뷰가 왜 좋고 왜 나쁜지 평가하라" 같은 교육용 연습이었다. Mihail 스스로 "솔직히 꽤 쉬웠다"고 인정한다. 2회차를 앞두고 Stanford 2~3학년 수강생을 조사해 보니 **손으로 직접 코드를 치는 사람이 사실상 없었고 모두 코딩 에이전트를 쓰고 있었다.** 그런 과제는 이제 한 번에 끝나 버린다.

그래서 이번에는 과제의 일부를 **오픈소스 기여**로 바꿨다. 그는 여름 대부분을 들여 AI 네이티브 저장소(코딩 에이전트 자체이거나 에이전트용 도구를 만드는 프로젝트)의 메인테이너들을 파트너로 모았고, 학생 패치는 그 메인테이너가 리뷰한다. swyx는 본문에서 이 설계의 핵심을 이렇게 짚는다. 에이전트에게 기능 구현을 시키면 오후 한나절이면 끝난다. 하지만 **메인테이너가 그 기능을 원하는지, 코드가 왜 그렇게 동작하는지, 패치가 무엇을 깨뜨릴 수 있는지**는 여전히 스스로 알아내야 한다. 그리고 그 대화가 주니어가 시니어에게 배우는 통로다.

Mihail이 이 설계를 정당화하는 논리도 같다. 코딩 에이전트 이전부터 업계에 있던 시니어는 에이전트를 받아들이면 더 강해지지만, 주니어는 "이제 뭘 하지?" 하는 상태로 남아 격차가 벌어질 수 있다. 메인테이너 리뷰는 "좋은 소프트웨어 설계의 바통을 넘겨주는" 멘토링 장치라는 것이다. 개념 확인용 과제(skill이란 무엇인가, AGENTS.md 같은 설정 파일 등)는 일부 남겼지만, 실제 학습은 OSS 기여와 열린 결말의 최종 프로젝트에서 일어난다고 본다. 학생들은 Factory, Cognition, OpenAI 등에서 추가 크레딧도 받는다.

1주차 첫 강의의 메시지도 같은 방향이다. "모든 회사가 여러분을 필요로 한다. 하지만 **바닥이 훨씬 높아졌다.**" 첫 직장인데도 Google 기준 L3 수준으로는 부족하고 "거의 시니어 수준"에 가까워야 한다는 것이다. 그래서 수업은 초보자용이 아니다. 알고리즘 같은 전통적인 CS 과목이 선수 과목이고, 그 위에서 "실무 환경에 원칙을 적용하는" 실무자 과정을 표방한다.

### 2. 1회차는 "노출", 2회차는 "원칙"

Mihail은 두 회차의 차이를 이렇게 요약한다. 작년에는 SDLC의 단계마다(코드 리뷰, 스펙 설계, SRE 등) 전용 코딩 에이전트 스타트업이 있던 시기라 수업도 "어디에 코딩 에이전트를 쓸 수 있는지" 훑어보는 **노출 위주**였다. 올해는 **굳어지는 원칙**이 있다. 세심한 컨텍스트 엔지니어링, 그리고 복잡한 과제를 다루는 수단으로서의 설계와 아키텍처다. 그는 커리큘럼이 바뀐 큰 이유로 장시간 자율 실행 에이전트를 둘러싼 경쟁과 모델의 도약을 든다.

그래도 그는 "정답을 다 안다"고 주장하지 않는다. 게스트 강연자(코딩 에이전트를 직접 만드는 사람들)를 부르는 이유이고, swyx도 "모든 것이 확정된 과학은 아니다. 열린 문제가 무엇인지는 알지만 답은 모를 수 있다"고 거든다. Mihail이 원칙으로 덧붙이는 것은 **실험**이다. 무엇을 따라가야 할지 막막하다면 "하루 10분, 해 본 적 없는 방식으로 같은 문제를 풀어 보라"는 것이다.

### 3. 10주 커리큘럼 한눈에 보기

인터뷰 초반에 Mihail이 훑은 주차별 구성은 다음과 같다(9주차는 일정 사정으로 Mihail이 강의하지 않고, 일부 주제는 10주차로 넘어간다고 말한다).

| 주차 | 주제 | 핵심 |
| --- | --- | --- |
| 1 | 코딩 에이전트·하니스 내부 | 코딩 에이전트를 밑바닥부터 만들기 |
| 2 | 대규모 컨텍스트 엔지니어링, 도구 설계·MCP | "그냥 프롬프트"를 넘어서기. MCP는 계속 남을 표준 |
| 3 | Skills | 단일 목적 도구에서 반복 절차(procedure)로 |
| 4 | 에이전트 커스터마이징 | AGENTS.md·CLAUDE.md 같은 설정 파일, hooks, subagents |
| 5 | Agent-ready 코드베이스 | 서비스 경계 설계, 문서, 검증 가능성 |
| 6 | 에이전트 코드 리뷰 | 새 병목이 된 리뷰를 어떻게 풀 것인가 |
| 7 | 보안 | 자율 시스템의 새 공격 벡터, 의존성·공급망 |
| 8 | 백그라운드 에이전트 | IDE 밖에서 트리거·CI/CD·이벤트로 도는 에이전트, SRE 봇 |
| 9 | AI 네이티브 팀 | LLM 게이트웨이, MCP 포털, 바뀌는 역할 |
| 10 | 소프트웨어 팩토리 | 사람이 의도적으로 남는 관문: 의도(intent)와 검증 |

#### 1주차: 하니스를 벗겨 보기

Mihail은 블로그 글에서 보였듯 코딩 에이전트의 핵심은 입문 알고리즘 수준(Stanford의 106B)으로 이해할 수 있는 **에이전트 루프**이고, 대화하며 파일을 고치는 에이전트는 200줄이면 된다고 가르친다. 다음 시간에는 MITM 프록시로 실제 Claude Code의 요청과 응답을 가로채 시스템 프롬프트, plan 프롬프트, compaction 프롬프트를 학생들과 함께 읽는다. "200줄짜리 기준선 → 실제 최신 하니스"의 세 단계를 거쳐, 소비자로만 머물던 학생들이 양파 껍질을 벗겨 보게 하는 구성이다.

여기서 흥미로운 관찰이 하나 나온다. 예전 Claude Code 시스템 프롬프트에 있던 Git 사용법이나 작업 설정 같은 지침이 지금은 빠졌고, 그 지식이 **모델 가중치 쪽으로 옮겨 간** 것으로 보인다는 것이다. Mihail은 이것이 "모델 대 하니스" 사이의 투자 균형이라는 질문을 던진다고 본다. swyx는 약한 모델에는 예시를 더 넣고, 모델이 좋아지면 과잉 제약을 걷어 내는 것이 자연스러운 시소라고 덧붙인다. (위키의 [Codex agent loop](/2026/06/25/codex-agent-loop.html), [하니스가 곧 제품이다](/2026/09/08/gpt6-astra-harness-is-the-product.html)와 같은 주제다.)

#### 2주차: 대규모 코드베이스를 위한 컨텍스트 엔지니어링

Mihail은 면접을 보다 보면 업계에서도 "그냥 해 줘" 수준의 프롬프팅을 넘어선 사람이 매우 적다고 말한다. 그가 가르치는 프레임워크는 Dex의 RPI와 기능적으로 비슷하다. **리서치 → 몇 가지 대안을 담은 제안(proposal) → 계획(스펙) → 구현 → 테스트**의 순서인데, 눈여겨볼 부분은 제안 단계에서 **사람이 대안 중 하나를 고르는 의사결정자**로 들어간다는 점이다. 그는 이 방식이 수백만 줄 규모의 코드베이스까지 확장된다고 주장한다.

swyx는 열린 문제를 덧붙인다. 일을 여러 subagent로 나눌 때 부모 컨텍스트를 물려줄지 말지, subagent의 결과를 어떻게 압축해 되돌릴지가 여전히 "해키하다"는 것이다. 맥락을 덜 주면 실수하고, 더 주면 예전에 지나가며 한 말을 법처럼 받아들여 엉뚱한 실수를 한다. 그는 이것을 "컨텍스트를 위한 멀티 에이전트 관리"라고 부른다.

#### 3·4주차: Skills, 그리고 이해를 강제하는 skill

<figure class="post-figure">
<svg role="img" aria-label="explain-diff 흐름을 위에서 아래로 그린 그림. 에이전트가 쓴 diff가 시각적 변경 요약으로 바뀌고, 이어 이 변경을 정말 이해했는지 묻는 퀴즈가 나온다. 마지막 칸은 답하려고 코드를 다시 열어야 했던 질문으로, 이것이 이해의 빈칸이다. 아래 점선 상자는 대비로, 확인 없이 내보내면 내가 무엇을 내보내는지 덜 알게 된다는 경로를 보여 준다." viewBox="0 0 320 392" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>explain-diff — 이해를 강제하는 skill의 흐름</title>
  <defs>
    <marker id="cs146-ed-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="24" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">explain-diff 흐름</text>
  <g font-size="12" text-anchor="middle">
    <rect x="40" y="40" width="240" height="46" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <text x="160" y="68" fill="currentColor" font-weight="700">① 에이전트가 쓴 diff</text>
    <line x1="160" y1="86" x2="160" y2="98" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#cs146-ed-arrow)"/>
    <rect x="40" y="100" width="240" height="46" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <text x="160" y="128" fill="currentColor" font-weight="700">② 시각적 변경 요약</text>
    <line x1="160" y1="146" x2="160" y2="158" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#cs146-ed-arrow)"/>
    <rect x="40" y="160" width="240" height="54" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <text x="160" y="182" fill="currentColor" font-weight="700">③ 퀴즈</text>
    <text x="160" y="202" fill="var(--text-light)">이 변경을 정말 이해했나?</text>
    <line x1="160" y1="214" x2="160" y2="226" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#cs146-ed-arrow)"/>
    <rect x="40" y="228" width="240" height="54" rx="3" fill="var(--gold-soft)" stroke="var(--accent-color)" stroke-width="2"/>
    <text x="160" y="250" fill="currentColor" font-weight="700">④ 코드를 다시 열어야 했던 질문</text>
    <text x="160" y="270" fill="var(--accent-color)" font-weight="700">= 이해의 빈칸</text>
    <rect x="40" y="306" width="240" height="74" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.5" stroke-dasharray="5 4"/>
    <text x="160" y="328" fill="var(--text-light)" font-weight="700">대비: 확인 없이 내보내면</text>
    <text x="160" y="348" fill="currentColor">내가 무엇을 내보내는지</text>
    <text x="160" y="366" fill="currentColor">덜 알게 된다</text>
  </g>
</svg>
<figcaption>explain-diff는 변경을 설명한 뒤 퀴즈로 이해를 확인한다. 답하려고 코드를 다시 열어야 했던 질문이 곧 이해의 빈칸이다.</figcaption>
</figure>

Skills 주간은 MCP 같은 단일 함수 호출에서 **반복되는 절차를 SKILL.md 같은 형태로 공식화하는 것**으로 넘어가는 단계다. Mihail은 Matt Pocock의 "grill me"와 함께, 교육 관점에서 특히 Geoffrey Litt의 **explain-diff**를 꼽는다. 변경 사항을 시각적인 설명으로 바꿔 준 뒤 마지막에 **퀴즈**를 내서 내가 그 변경을 정말 이해했는지 확인하게 한다. swyx는 본문에서 이것을 바로 쓸 수 있는 연습으로 권한다. "에이전트가 방금 쓴 패치에 돌려 보라. 어떤 질문에 답하려고 코드를 다시 열어야 했는가?"

swyx는 반대 방향의 경고도 남긴다. skill은 쓰기보다 **잘 쓰기**가 어렵다. 순진하게 만든 skill은 대체로 나쁘다. 엉뚱한 상황에서 트리거되는 문제도 크고, 쓰지 않는 skill은 주기적으로 가지치기해야 하는 "정원 가꾸기 문제"가 생긴다. 그래서 그는 기본 skill 생성 도구로 만든 skill을 다듬는 "skill cutter" skill을 따로 둔다.

이 대목에서 Mihail이 Monaco의 관행을 꺼낸다. Monaco는 Devin에서 skills를 **조직의 모범 사례를 표현하는 수단**으로 쓴다. API를 정의하는 방식, 서비스 경계를 긋는 방식을 skill로 코드화해 에이전트와 코드 리뷰 시스템에 노출한다. 그는 "프롬프트를 매번 쓰기 싫어서 만드는 임의의 절차"보다 **"조직 수준 지식의 표현"이라는 용도가 더 오래 살아남을 것**이라고 본다.

#### 5주차: Agent-ready 코드베이스는 "다음 모든 것"의 토대

Mihail이 가장 좋아한다는 주제다. 그는 Factory의 readiness report를 높이 평가하며, agent readiness를 이후 모든 것(멀티 에이전트, 백그라운드 에이전트, 소프트웨어 팩토리)의 **선행 조건이자 빌딩 블록**으로 놓는다. 수십 개의 에이전트를 병렬로 돌리려면 먼저 토대가 필요하고, 그 토대는 **코드베이스가 얼마나 검증 가능한지, 얼마나 잘 구조화됐는지, 에이전트가 얼마나 이해할 수 있는지**라는 것이다. Monaco도 "자체 버전의 agent readiness"를 쓴다고 말한다.

대기업 이야기에서는 더 현실적인 관찰이 나온다. 일정 규모 이상의 회사를 막는 것은 에이전트 부족이 아니라 **머지 큐 적체, 앱 하나 띄우는 데 오래 걸리는 환경 같은 저수준 DevOps·CI/CD 문제**인 경우가 많다. 이때 SRE 봇을 하나 더 넣는 것은 답이 아니다.

#### 6주차: 코드 리뷰가 병목이다

Mihail은 작년과 올해 사이에 가장 크게 달라진 점으로 **코드 리뷰가 병목이라는 사실이 분명해진 것**을 꼽는다. 생성 속도가 올라가 이론상 하루 30개 이상의 PR을 올릴 수 있게 되면, 사람이 모든 것을 전통적인 방식으로 검토하는 순간 그 사람이 속도의 병목이 된다. 그가 다루려는 것은 그 중간 지대다. agent readiness와 검증 가능성을 잘 설계해 두면 **일정 비율로는 자동 승인해도 안심할 수 있는 문제 부류**가 생긴다. 그렇다면 자동 승인을 하려면 설계와 아키텍처 차원에서 무엇이 참이어야 하는가? 언제 사람이 직접 들어가야 하는가? 들어간다면 여전히 한 줄 한 줄 읽을 것인가?

Show notes는 이 맥락에서 Faros 연구를 인용한다. AI 도입률이 높은 팀은 **PR을 98% 더 많이 머지했지만 PR 리뷰 시간은 91% 더 길었다.** (수치는 원문 Show notes의 요약을 그대로 옮긴 것이다.)

```mermaid
flowchart TB
  F["Faros: AI 도입률이 높은 팀<br/>PR 머지 +98% · PR 리뷰 시간 +91%"]
  P["들어오는 PR<br/>(이론상 하루 30개 이상)"]
  Q{"agent readiness·검증 가능성으로<br/>보장된 문제 부류인가?"}
  A["자동 승인"]
  H["사람 리뷰"]
  L["한 줄 한 줄 읽기?"]
  S["PR 설명 = 스펙 (Monaco)<br/>구현 요약 · 파일 단위 포인터 · 서비스 경계"]
  C["코드베이스 전체의 스펙은 누가 지키나?<br/>(swyx의 반론 · 열린 문제)"]
  F -.-> P
  P --> Q
  Q -->|"예"| A
  Q -->|"아니오"| H
  H --> L
  H --> S
  S -.-> C
```

Monaco의 관행은 **PR 설명을 사실상 스펙으로 쓰는 것**이다. 한 문단짜리 설명이 아니라 구현 전체를 압축해 서술하고, 바뀐 파일 단위의 포인터와 건드린 서비스 경계까지 적는다. 그것이 그 시점 코드베이스의 최신 표현이라면 충분하다는 입장이다. swyx는 여기에 반론을 건다. PR 단위 스펙은 내부적으로 일관될 수 있지만, 문제는 **코드베이스 전체의 스펙**이다. "5주 전에 내가 이렇게 했는데 지금 그걸 뒤집고 있다"를 기억하는 존재는 여전히 사람이라는 것이다. Mihail은 Basis가 Git으로 버전 관리하는 "의도(intent)" 산출물과 "코드의 정본(canonical) 상태"를 나눈 사례(Authority Map)를 언급한다. swyx는 아예 Git을 대체해 트레이스·스펙·skills·암묵적 의도를 담는 "프로그램 데이터베이스"를 구상 중이라고 밝힌다(출시하지 않을 수도 있다는 단서를 붙인다).

#### 7주차: 보안 — 의존성, 그리고 "언어를 알아야 프롬프트도 한다"

Mihail이 강조하는 것은 **의존성 추적과 공급망 관리**다. 버전을 적절히 고정하고, 아무 생각 없이 `npm install`을 하지 말라는 것이다. "코드가 싸졌으니 의존성을 다 직접 만들자"로 흐르자 swyx가 브레이크를 건다. 자체 구현은 내 실수를 나 혼자 발견해야 한다는 뜻이고, 사용자가 많은 오픈소스는 누군가 먼저 문제를 찾아 준다. 두 사람은 어느 쪽으로도 절대론자가 되지 말자는 데서 멈춘다.

swyx가 "코드베이스의 모든 부분이 같지는 않다. 데이터 저장, 결제, 인증은 바이브 코딩하지 말고 나머지는 마음대로 해도 된다"고 하자 Mihail도 동의한다. swyx는 AuthN과 AuthZ의 차이, AWS IAM 같은 기본 개념을 알아야 한다며 "**언어가 있으면 프롬프트할 수 있다. 언어가 없으면 끝이다**"라고 말한다. 둘이 짚는 위험은 모델이 버그를 만든다는 것 자체보다 **내가 무엇을 내보내는지 덜 알게 된다는 것**이다.

#### 8~10주차: 백그라운드 에이전트, 팀 인프라, 소프트웨어 팩토리

8주차는 IDE 밖에서 트리거와 이벤트로 도는 에이전트를 다룬다. Stripe Minions, Ramp Inspect, Spotify의 사례가 교재다. swyx가 SRE 쪽 루프 닫기(빌드 로그와 프로덕션 분석을 에이전트가 읽게 하는 것)가 커리큘럼에 빠졌다고 지적하자, Mihail은 8주차와 10주차에 녹이겠다고 답한다. 그는 AI SRE가 가장 큰 가치를 내는 곳은 서비스 의존성이 거대하게 얽힌 엔터프라이즈이고, 작은 규모에서는 직접 만들어 써도 감당할 수 있다고 본다. (AI SRE에 관해서는 위키의 [AI SRE는 정말 온콜을 서고 있나](/2026/10/28/ai-sre-on-call.html) 참고.)

9주차의 MCP 포털을 두고는 의견이 갈린다. Mihail은 거버넌스·보안·감사·비용 최적화를 위한 단일 진입점으로 MCP 포털을 본다. swyx는 그것이 LLM 게이트웨이, 권한, 과금과 결국 같은 레이어(그의 표현으로 "god box")로 수렴한다고 반박한다. Mihail은 아키텍처로는 동의하면서도, 엔터프라이즈에서는 스택의 각 부분을 다른 팀이 소유하기 때문에 통합이 **소프트웨어 설계보다 정치와 사람의 문제**라고 답한다. 두 사람은 Conway의 법칙("조직도를 출시한다")에서 만난다. swyx는 미래에 점점 중요해질 역할로 **플랫폼 엔지니어**를 꼽는다. 클라우드, DevEx, 보안처럼 회사를 살리거나 죽일 수 있는 것을 소유하는 자리라는 이유다.

10주차의 소프트웨어 팩토리에서 Mihail은 완전 자동화 시스템에도 사람이 남는 **두 개의 관문(choke point)**으로 **의도(무엇을 만들지, 스펙 정의)**와 **리뷰(시스템 검증)**를 꼽는다. 그리고 리뷰 쪽 병목이 의도보다 먼저 풀릴 것으로 본다. OSS 파트너인 Warp는 자사 오픈소스 터미널을 팩토리로 운영하고 있고, 학생들이 그 팩토리에 기여하며 돌리게 할 예정이다. Mihail은 **대부분의 OSS 저장소가 결국 에이전트가 운영하는 소프트웨어 팩토리가 될 것**이라고 예측한다. swyx는 본문에서 바로 이 지점을 학생을 지금 메인테이너에게 보낼 이유로 읽는다. 어떤 변경이 프로젝트에 속하는지는 여전히 누군가 결정해야 하기 때문이다.

### 4. Monaco가 사는 것과 짓는 것

<figure class="post-figure">
<svg role="img" aria-label="Monaco의 사기와 짓기 지도. 가로축은 성숙한 외부 제품이 있는가(왼쪽 없음, 오른쪽 있음), 세로축은 우리 인프라와 클라우드 구성에 얼마나 종속되는가(아래 낮음, 위 높음)이다. 위 왼쪽에는 직접 지은 Monocoder(Coder 기반)와 Slack의 Hal이 놓인다. 기성 SRE 도구와 백그라운드 에이전트 플랫폼은 시도했지만 성숙도가 부족해 사내 구축으로 돌아섰다는 메모가 위 오른쪽에 있고, 아래 오른쪽에는 산 것인 Devin 코드 리뷰가 놓인다. 아래 왼쪽은 비어 있다. 맨 아래에 You buy to learn, and you build to keep 문구가 있다." viewBox="0 0 320 400" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>Monaco의 build vs buy 지도</title>
  <text x="176" y="24" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">Monaco가 사는 것과 짓는 것</text>
  <rect x="44" y="40" width="264" height="276" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
  <line x1="176" y1="40" x2="176" y2="316" stroke="currentColor" stroke-opacity="0.4" stroke-dasharray="4 4"/>
  <line x1="44" y1="178" x2="308" y2="178" stroke="currentColor" stroke-opacity="0.4" stroke-dasharray="4 4"/>
  <text transform="translate(22 178) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-weight="700">우리 인프라 종속도 (내 해석)</text>
  <text x="38" y="54" font-size="12" text-anchor="end" fill="var(--text-light)">높음</text>
  <text x="38" y="314" font-size="12" text-anchor="end" fill="var(--text-light)">낮음</text>
  <g font-size="12" text-anchor="middle">
    <rect x="50" y="52" width="120" height="114" rx="3" fill="var(--gold-soft)" stroke="var(--accent-color)" stroke-width="2"/>
    <text x="110" y="74" fill="var(--accent-color)" font-weight="700">지음</text>
    <text x="110" y="98" fill="currentColor" font-weight="700">Monocoder</text>
    <text x="110" y="116" fill="var(--text-light)">(Coder 기반)</text>
    <text x="110" y="140" fill="currentColor" font-weight="700">Hal</text>
    <text x="110" y="158" fill="var(--text-light)">(Slack 봇)</text>
    <rect x="182" y="52" width="120" height="114" rx="3" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="1.5"/>
    <text x="242" y="96" fill="var(--text-light)">기성 SRE·에이전트</text>
    <text x="242" y="116" fill="var(--text-light)">플랫폼: 성숙도 부족</text>
    <text x="242" y="136" fill="var(--text-light)">← 사내 구축으로</text>
    <rect x="182" y="190" width="120" height="90" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <text x="242" y="212" fill="var(--accent-color)" font-weight="700">삼</text>
    <text x="242" y="238" fill="currentColor" font-weight="700">코드 리뷰</text>
    <text x="242" y="258" fill="currentColor">Devin</text>
    <text x="110" y="252" fill="var(--text-light)">—</text>
  </g>
  <text x="50" y="334" font-size="12" fill="var(--text-light)">없음</text>
  <text x="302" y="334" font-size="12" text-anchor="end" fill="var(--text-light)">있음</text>
  <text x="176" y="334" font-size="12" text-anchor="middle" fill="currentColor" font-weight="700">성숙한 외부 제품</text>
  <text x="176" y="376" font-size="12" text-anchor="middle" fill="currentColor" font-style="italic">"You buy to learn, and you build to keep."</text>
</svg>
<figcaption>Monaco의 사기·짓기 판단을 두 기준으로 펼쳐 본 지도. 가로축(성숙한 외부 제품이 있는가)은 원문의 기준이고, 세로축(우리 인프라 종속도)과 그 위의 배치는 내 해석이다. 성숙한 제품이 없다고 느낀 것은 직접 지었고, 코드 리뷰는 Devin을 샀다.</figcaption>
</figure>

Monaco는 Series B 단계의 AI 네이티브 올인원 세일즈 플랫폼이다. GTM 용도로 자체 에이전트 하니스를 만들어 제품 대부분을 돌린다. 인터뷰에서 Mihail은 제품 쪽 이야기(시장 진입 전략, 데이터 보강, monaco.com 도메인 소송과 비행기 배너 광고 등)도 길게 하지만, 이 포스트의 초점인 **엔지니어링 팀의 관행**은 다음과 같다.

- **코딩 에이전트 투자는 사실상 첫날부터.** 그만큼 "흉터와 교훈"이 쌓였다고 한다.
- **Monocoder (지음).** Ramp Inspect에 해당하는 자체 백그라운드 에이전트 플랫폼이다. Coder(coder.com) 위에 자기 용도에 맞게 개조해 지었다. 개발 환경을 격리하고, 멀티 에이전트로 확장하고, 장시간 코딩 에이전트 작업을 돌리는 곳이며, 에이전트 개발의 상당 부분이 여기서 일어난다. swyx가 본문에서 말한 '직접 지은 워크스페이스'가 이 맥락으로 읽히며, 그 설명이 이유를 짚는다. 백그라운드 에이전트에게는 제품을 실행하고, 실패를 재현하고, 패치를 테스트할 곳이 필요하다. 그 세부가 Monaco의 클라우드 구성에 달려 있으니 워크스페이스는 직접 지었다.
- **코드 리뷰는 Devin (삼).** 1년도 더 전에 CodeRabbit, Graphite, Ellipsis 등을 평가했을 때는 "즉시 쓸모 있는 수준"을 넘은 도구가 없었다. 그때 Mihail은 자사 PR을 분석해 **장황함과 게시 빈도 대비 효용**을 따졌고, 감이 아니라 통계에 가까운 평가였다고 말한다. 두 번째에는 위에서 밀어붙이지 않았는데, 엔지니어들이 자발적으로 Devin을 써 보고 "나도 추가해 달라"고 요청하면서 퍼졌다.
- **SRE 도구와 기성 백그라운드 에이전트 플랫폼은 시도 후 사내 구축.** 자사 인프라와 클라우드 구성을 감안하면 직접 만드는 편이 맞았다. 다만 독단적이지 않고, 나은 것이 나오면 재검토할 수 있다고 말한다.
- **Hal (지음).** Slack에 사는 사내 에이전트로, AI SRE·고객 성공·QA 엔지니어 역할을 조금씩 겸한다("part AI SRE, part customer success, part QA engineer"). 엔지니어는 고장 난 것을 조사시키고 PR을 올리게 하고, 영업 담당자는 제품이 어떻게 동작하는지 묻는다. 그래서 상대가 개발자인지 영업 담당자인지에 따라 **Hal의 "성격"을 어떻게 달리할지**가 실제로 풀어야 했던 문제였다. swyx는 본문에서 이렇게 정리한다. 한쪽에 쓸모 있는 답은 리뷰할 수 있는 변경이고, 다른 쪽에는 고객에게 전할 수 있는 설명이다. 둘 모두에게 디버깅 출력을 잔뜩 던지면 한쪽만 섬긴 것이다.
- **원칙: "You buy to learn, and you build to keep."** 아직 감을 잡는 초기에는 사서 배우고, 계속 가져갈 것은 짓는다. 사내 구축은 대체로 **성숙한 제품이 없다고 느낄 때** 택했다.
- **PR 설명 = 스펙**(6주차 참고), **조직 지식으로서의 skills**(3·4주차 참고), **자체 버전의 agent readiness**(5주차 참고). 인터뷰 말미에는 Anthropic이 "dynamic workflows"라 부르는 패턴(작업에 맞는 하니스를 즉석에서 코드로 써서 subagent로 실행)도 GTM 용도로 비슷하게 만들었다고 말한다.

### 5. 개발자에게 남는 일, 그리고 팀 단위 도입

마지막 대목은 역할 이야기다. Mihail은 추상화 수준이 계속 올라가도 CEO가 회사 각 부분을 판단할 만큼 이해해야 하듯, 기술 쪽에도 **제품 요구사항과 기술 제약을 오가며 판정(adjudicate)하는 사람**이 남는다고 본다. 엔지니어가 PM과 엔지니어의 하이브리드인 "제품 엔지니어"로 옮겨 갈 수 있다는 것이다. 그래서 학생들에게는 자기가 맡은 한 조각이 아니라 **시스템 전체**를 생각하라고 권하고, 캡스톤 아이디어의 씨앗으로 YC의 Request for Startups를 준다.

swyx는 학생들에게 두 가지를 덧붙인다. 첫째, **야망을 가져라.** 사진 한 장을 앱으로 바꾸는 데모는 이제 야심 찬 일이 아니다. 둘째, 그가 "11주차 보너스"라 부른 조언으로, **벤치마크와 평가(eval)를 만들고 엄밀한 엔지니어링 블로그 글을 써라.** 프론티어 랩과 에이전트 랩의 문을 여는 방법이라는 것이다. 그는 "AI 정신병(psychosis)"을 한 번 겪고 나와 무엇이 잘못됐는지 아는 사람을 뽑고 싶다는 말도 한다.

리드에게 가장 직접적인 자료는 swyx가 화면에 띄운 **Boris Cherny의 "Steps of AI Adoption"**이다. 개인이 아니라 **팀 단위** 도입을 0번부터 시작하는 다섯 단계로 나눈 것으로, 트랜스크립트에는 gated, assisted, parallel, supervised autonomy, AI native 같은 단계명이 등장한다(자동 트랜스크립트라 정확한 명칭과 순서는 원 게시물에서 확인하길 권한다). swyx의 설명에 따르면 Boris는 Anthropic이 아직 3단계이고 4단계로 가려 애쓰고 있다고 썼다. swyx가 "이걸 가르쳐야 한다"고 하자 Mihail은 "아직 못 봤다니 믿기지 않는다"고 답한다.

## 분석과 인사이트

아래는 원문에 대한 내 해석이다. 원문이 말한 것과 구분해서 읽어 주기 바란다.

### 1. 현장에서 살아남은 것: 주차별로 대조해 보면

swyx의 질문 "무엇이 살아남았나"에 대해 인터뷰가 주는 근거를 주차별로 모으면 대략 다음과 같다. 근거가 없는 칸은 비워 두었다. 인터뷰가 모든 주차의 Monaco 관행을 다루지는 않기 때문이다.

| CS146S 주차 | Monaco에서의 모습 | 내 판정 |
| --- | --- | --- |
| 1 하니스 내부 | GTM 제품용 자체 하니스를 Codex·Claude 류에서 영감을 얻어 구축 | 살아남음 (제품 쪽) |
| 2 컨텍스트 엔지니어링 | Monaco 내부 관행에 대한 구체적 언급은 없음 | 근거 없음 |
| 3·4 skills·설정 | Devin에서 API 정의·서비스 경계 관행을 skill로 코드화 | **재해석되어 살아남음**: 절차 → 조직 지식 |
| 5 agent readiness | "자체 버전의 agent readiness" 사용 | 살아남음 (토대) |
| 6 코드 리뷰 | Devin 채택(산 것), PR 설명을 스펙으로 운영 | 살아남음 (산 것 + 관행) |
| 7 보안 | Monaco 고유 관행 언급은 없음 | 근거 없음 |
| 8 백그라운드 에이전트 | Monocoder(지은 것), Hal(지은 것) | 살아남음 (지은 것) |
| 9 팀 인프라 | 인터뷰에서는 원론적 논쟁 수준 | 근거 없음 |
| 10 소프트웨어 팩토리 | Monaco가 팩토리를 운영한다는 언급은 없음 | 열린 문제 |

이 대조에서 눈에 띄는 패턴이 두 가지 있다.

첫째, **현장에서 실제로 "지은" 것은 전부 실행 환경과 맞닿아 있다.** Monocoder와 Hal은 둘 다 Monaco의 클라우드 구성, 사내 Slack, 사내 사용자에 깊이 묶여 있다. 반대로 "산" 코드 리뷰는 저장소와 PR이라는 표준 인터페이스 위에서 돈다. "You buy to learn, and you build to keep"을 내 식으로 풀면 이렇다. **표준 인터페이스 위의 기능은 사고, 우리 환경에 종속된 기능은 짓는다.** 다만 이것은 내 일반화이고, 원문의 기준은 "성숙한 제품이 있느냐"와 "우리 인프라에 맞느냐" 두 가지다.

둘째, **강의실에서는 사라진 과제가 현장에서는 진지한 업무로 남아 있다.** 1회차의 "AI 코드 리뷰 도구를 돌려 보고 좋고 나쁨을 평가하라"는 학생들이 한 번에 끝내 버려 교체됐다. 그런데 Monaco에서 Mihail이 한 일이 정확히 그것이다. 다만 **자사 PR 데이터로, 장황함과 빈도 대비 효용이라는 기준을 세워서** 했다. 과제가 쉬워진 이유는 평가라는 행위가 쉬워서가 아니라 교육용 저장소에는 판단할 이해관계가 없었기 때문이다. 우리 팀의 PR, 우리 팀의 리뷰 피로라는 맥락이 붙으면 같은 평가가 리드의 핵심 업무가 된다.

### 2. 학생에게 메인테이너를 붙인 이유와 팀에 시니어 리뷰어를 두는 이유는 같다

CS146S의 가장 큰 변경(OSS 기여 + 메인테이너 리뷰)과 Monaco의 코드 리뷰 관행은 같은 문제의 양면으로 보인다. 에이전트가 구현을 싸게 만들자 희소해진 것은 **"이 변경이 이 프로젝트에 속하는가"를 판단할 수 있는 맥락**이다. swyx가 던진 질문, 즉 "6개월 전에 팀이 왜 이 변경을 거절했는지 에이전트는 어디서 알 수 있나"가 정확히 그 맥락을 묻는다.

리드 관점에서 이것은 리뷰를 다시 정의하라는 신호다. 리뷰는 "버그 잡기"에서 **"의도와 이력의 수호"**로 무게가 옮겨 간다. 버그는 모델과 테스트가 점점 더 많이 잡지만, 의도는 아직 사람과 문서에 있다. Monaco의 "PR 설명 = 스펙"은 그 의도를 PR 단위로 남기는 장치이고, swyx의 반론(코드베이스 단위 스펙은 누가 지키나)은 그 장치의 한계를 정확히 찌른다. 인터뷰에서 이 질문은 풀리지 않는다. Basis의 Authority Map, swyx의 프로그램 데이터베이스 구상, Linear가 승자가 될 수 있다는 swyx의 추측까지 나오지만 모두 진행 중인 실험이다. 위키의 [아직도 코드를 읽으세요?](/2026/09/18/do-you-still-read-the-code.html)가 말하는 "의도 부채"와 정확히 같은 지점이다.

### 3. Skills의 수명: 개인 매크로보다 조직 지식

swyx가 skills의 "정원 가꾸기 문제"(오작동하는 트리거, 쌓여 가는 마크다운)를 비판할 때 Mihail이 내놓은 답이 흥미롭다. 그는 skills를 옹호하면서 **용도를 바꿔 말한다.** "매번 프롬프트 쓰기 귀찮아서 만든 절차"는 모델이 좋아지면 사라질 수 있다. 하지만 "우리는 API를 이렇게 정의한다", "서비스 경계는 여기에 긋는다" 같은 **조직의 규범**은 모델 가중치가 알 수 없는 정보다.

1주차의 관찰(Git 사용법 같은 일반 지식은 시스템 프롬프트에서 모델 가중치로 옮겨 갔다)과 나란히 놓으면 선이 하나 보인다. **일반 지식은 모델로 흡수되고, 조직 고유의 지식만 하니스 쪽에 남는다.** 그렇다면 팀이 skills·AGENTS.md에 투자할 때의 기준은 "모델이 언젠가 스스로 알게 될 것인가?"다. 그렇다면 쓰지 말고, 아니라면 공들여 쓴다. 이것은 내 추론이지만, 두 사람의 서로 다른 발언이 같은 방향을 가리킨다는 점에서 꽤 믿을 만하다고 본다.

### 4. "에이전트를 더 넣는 것"이 답이 아닌 경우

인터뷰에서 가장 과소평가되기 쉬운 문장은 5주차 대목의 이 관찰이다. 대기업을 막는 것은 머지 큐 적체와 느린 환경 구성 같은 저수준 DevOps 문제이고, 봇을 하나 더 넣는 것은 답이 아니다. Faros 수치(머지 +98%, 리뷰 시간 +91%)와 같이 놓으면 그림이 분명해진다. 생성 쪽을 가속하면 **그다음 단계의 기존 병목이 더 크게 드러날 뿐**이다. 이것은 제약 이론의 오래된 교훈이고, 위키의 [AI 네이티브 SDLC 플레이북](/2026/10/14/ai-native-sdlc-playbook.html)이 "코드 바깥의 병목"이라고 부른 것과 같은 현상이다.

그래서 Mihail이 agent readiness를 "다음 모든 것의 토대"라 부르는 것은 과장이 아니다. 검증 가능성(테스트, 재현 가능한 환경, 빠른 CI)은 자동 승인의 전제 조건이고, 자동 승인 없이는 코드 리뷰 병목이 풀리지 않으며, 그 병목이 풀리지 않으면 백그라운드 에이전트와 팩토리는 PR 더미만 늘린다. Monaco가 Monocoder를 지으며 내세운 이유도 결국 "에이전트가 제품을 실행하고, 실패를 재현하고, 패치를 테스트할 곳"이다. 검증할 수 있는 환경이 먼저라는 뜻이다.

### 5. 아쉬운 점과 유의할 점

- **Monaco 사례에는 수치가 없다.** 코드 리뷰 도구 평가의 결과, Monocoder나 Hal의 사용량과 효과는 인터뷰에서 정량적으로 제시되지 않는다. "살아남았다"는 판단은 "지금도 쓰고 있다"는 진술에 근거한다.
- **이해관계가 섞여 있다.** swyx는 Cognition(Devin) 자문이라고 스스로 밝혔고, Factory·Cognition·OpenAI 등은 강의에 크레딧을 대거나 강연한다. Mihail은 특정 도구를 홍보하지 않는다고 거듭 말하고 swyx도 이해관계를 공개하지만, 도구 언급은 그 맥락에서 읽는 편이 안전하다.
- **커리큘럼은 진행 중이다.** 녹화 시점이 강의 1주차 말이라 OSS 기여와 Warp 팩토리 과제가 어떤 결과를 낼지는 아직 모른다. "작년 숙제가 프롬프트 한 번이면 끝났다"는 교훈은 올해 과제에도 그대로 적용될 수 있다.

## 적용 포인트

AI 네이티브 엔지니어링 관행을 설계하는 리드 관점에서 정리했다. 원문의 관행을 근거로 삼되, 팀에 맞게 옮긴 것은 내 제안이다.

- **"사서 배우고, 지어서 지킨다"를 도입 기준으로 명문화한다.** 새 에이전트 도구를 볼 때 두 가지를 묻는다. 성숙한 외부 제품이 있는가? 그 기능이 우리 실행 환경(클라우드 구성, 사내 메신저, 권한 체계)에 얼마나 종속되는가? 제품이 있고 종속이 낮으면 사서 배우고, 종속이 높으면 짓는 것을 검토한다. 그리고 "나은 게 나오면 재검토"를 주기적인 의식으로 만든다.
- **도구 평가는 우리 PR로 한다.** AI 코드 리뷰 도구를 고를 때 데모 저장소가 아니라 최근 우리 PR 표본에 돌려, 코멘트의 장황함과 빈도 대비 실제로 반영된 지적의 비율을 본다. Monaco처럼 평가 기록을 남겨 두면 1년 뒤 재평가할 때 기준선이 된다.
- **위에서 밀지 말고 퍼지는지 본다.** Monaco의 Devin 채택은 두 번째 시도에서 엔지니어들이 자발적으로 "추가해 달라"고 요청하며 퍼졌다. 강제 도입보다 신청 기반 도입이 실제 효용에 대한 더 정직한 신호다.
- **agent readiness부터 점검한다.** 멀티 에이전트나 백그라운드 에이전트를 들이기 전에 검증 가능성(테스트 신뢰도, 재현 가능한 환경, CI 속도, 머지 큐 상태)을 먼저 측정한다. 병목이 저수준 DevOps에 있다면 에이전트를 더 넣는 것은 답이 아니다.
- **자동 승인 가능한 변경 부류를 명시적으로 정의한다.** "어떤 조건이 참이면 이 부류는 자동 승인해도 된다"를 적어 두고, 결제·인증·데이터 저장처럼 사람이 반드시 보는 영역을 따로 지정한다.
- **PR 설명을 스펙으로 쓰게 한다.** 구현 요약, 파일 단위 포인터, 건드린 서비스 경계를 PR 템플릿에 넣는다. 다만 코드베이스 단위 의도("왜 예전에 이걸 거절했나")를 어디에 둘지는 따로 정한다. ADR, 결정 로그, Basis식 의도 산출물 같은 선택지가 있다.
- **skills·AGENTS.md는 조직 지식 위주로 쓴다.** "모델이 언젠가 스스로 알게 될 지식인가?"를 거름망으로 삼아 API 규약, 서비스 경계, 사내 관행처럼 조직 고유의 것만 남기고, 쓰지 않는 skill은 주기적으로 지운다.
- **이해를 확인하는 장치를 리뷰에 넣는다.** explain-diff처럼 에이전트가 쓴 diff를 설명하게 하고 질문에 답하게 하는 단계를 주니어 온보딩과 고위험 PR 리뷰에 넣는다. "답하려고 코드를 다시 열어야 했던 질문"이 곧 이해의 빈칸이다.
- **사내 에이전트는 청중별로 설계한다.** Hal처럼 엔지니어와 비엔지니어가 함께 쓰는 에이전트라면, 같은 조사 결과를 "리뷰할 수 있는 변경"과 "고객에게 전할 수 있는 설명"이라는 두 가지 산출물로 내도록 처음부터 나눈다.
- **팀의 도입 단계를 스스로 진단한다.** Boris Cherny의 팀 단위 AI 도입 단계를 놓고 지금 우리 팀이 어디에 있는지, 다음 단계로 가는 데 막힌 것이 사람인지 인프라인지 정리한다. 원문 기준으로 Anthropic도 아직 3단계(마지막 단계 직전)라고 했다.

## 마무리

이 인터뷰는 학생들이 작년 숙제를 프롬프트 한 번에 끝내 버린다는 "강의의 위기"로 시작해 "현장의 우선순위"로 끝난다. CS146S의 10주는 코딩 에이전트 시대에 알아야 할 것의 좋은 지도다. 하지만 Monaco에서 실제로 살아남은 것은 지도 전체가 아니라, **검증 가능한 토대 위에서 사람의 판단을 아끼는 장치들**이다. 우리 PR로 평가해서 산 코드 리뷰, 우리 인프라에 맞춰 지은 에이전트 워크스페이스, 조직의 규범을 담은 skills, 스펙 역할을 하는 PR 설명이 그것이다. 학생에게 메인테이너를 붙인 이유와 팀에 의도를 지키는 리뷰어를 두는 이유는 같다. 구현이 싸진 세계에서 비싸진 것은 "이 변경이 여기에 속하는가"를 아는 맥락이고, 리드가 설계해야 할 관행은 결국 그 맥락이 사라지지 않게 하는 구조다.

### 더 읽어보기

- [원문 — How Stanford Teaches AI-Native Engineering — Mihail Eric, Monaco (Latent Space)](https://latent.space/p/cs146s/)
- [Stanford CS146S — The Modern Software Developer](https://themodernsoftware.dev/) — 10주 강의 계획서, 과제, OSS 파트너. 작년 강의와 비교해 볼 수 있다.
- [Monaco — Agent-developer workspaces](https://www.monaco.com/blog/agent-developer-workspaces) — 에이전트가 앱을 실행하고 테스트할 곳을 직접 지은 이유(원문 Show notes 링크)
- [Geoffrey Litt — Understanding is the new bottleneck](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck.html) — explain-diff의 배경이 된 글
- [Faros — AI software engineering 연구](https://www.faros.ai/blog/ai-software-engineering) — PR 머지 +98%, 리뷰 시간 +91% 수치의 출처
- [AI 네이티브 SDLC 플레이북: 코드 바깥의 병목을 다시 설계하라](/2026/10/14/ai-native-sdlc-playbook.html) — 코드 생성 이후의 병목(계획·검증·배포)을 다시 잇는 운영 모델. 이 글의 "에이전트를 더 넣는 것이 답이 아닌 경우"와 짝을 이룬다.
- [아직도 코드를 읽으세요? — Accelerator와 Vibecoder, 두 갈래 길](/2026/09/18/do-you-still-read-the-code.html) — 리뷰가 지켜야 할 "의도"와 인지 부채 논의
- [바이브 코딩과 에이전틱 엔지니어링이 내가 바라던 것보다 가까워지고 있다](/2026/06/25/vibe-coding-and-agentic-engineering.html) — 모든 줄을 리뷰하지 않게 될 때 신뢰의 근거는 어디로 가나
- [Codex의 agent loop를 펼쳐 보기](/2026/06/25/codex-agent-loop.html) — CS146S 1주차 "하니스 내부"를 코드 수준으로 보는 짝 글
- [AI SRE는 정말 온콜을 서고 있나](/2026/10/28/ai-sre-on-call.html) — Hal의 AI SRE 측면과 Resolve 등 조사 에이전트의 현장
- [AI 시대의 개발자를 꿈꾸는 학생 개발자에게 (NAVER D2)](/2026/10/28/ai-era-student-developers-naver-d2.html) — "바닥이 높아졌다"는 CS146S의 메시지를 국내 시각에서
- [Claude로 Claude를 출시하는 법 (Latent Space)](/2026/10/28/anthropic-ships-claude-with-claude.html) — 같은 Latent Space 계열 인터뷰. 에이전트 런타임과 팀 운영의 다른 사례
