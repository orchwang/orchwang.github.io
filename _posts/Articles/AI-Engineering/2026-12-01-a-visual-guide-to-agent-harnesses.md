---
layout: post
title: "에이전트 하니스 시각 가이드: TinyAgent부터 Pi·OpenCode·Hermes·OpenClaw까지 (Maarten Grootendorst)"
date: 2026-12-01
categories: [Articles, AI-Engineering]
tags: [articles, agent-harness, coding-agent, react, codeact, memory, compaction, subagents, opencode, openclaw, hermes, pi]
published: true
excerpt: "Maarten Grootendorst의 'A Visual Guide to Agent Harnesses'를 분석한다. 똑같은 LLM을 넣어도 완전히 다른 에이전트를 만드는 하니스의 구조를 600줄 교육용 TinyAgent부터 Pi, OpenCode, Hermes, OpenClaw까지 단계별로 해부하고, 컴팩션·서브에이전트·스킬 학습·하트비트·수면 공고화를 비교 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="중앙의 동일한 무상태 추론 LLM을 감싸는 다섯 단계 에이전트 하니스(600줄 TinyAgent, 터미널 미니멀 Pi, HTTP+SQLite 공유 서버 OpenCode, 자가 스킬 학습 비서 Hermes, 30개 이상 채널과 30분 하트비트 및 야간 드리밍을 갖춘 상시 가동 OpenClaw)가 왼쪽에서 오른쪽으로 확장되는 아키텍처 스펙트럼 도해" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>동일한 LLM을 서로 다른 에이전트로 바꾸는 5단계 하니스 스펙트럼</title>
    <rect x="14" y="96" width="108" height="148" rx="6" fill="var(--bg-panel)"/>
    <text x="68" y="120" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor" stroke="none">TinyAgent</text>
    <text x="68" y="138" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">v0.1.1 (~600줄)</text>
    <text x="68" y="164" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 20줄 ReAct 루프</text>
    <text x="68" y="184" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• RAM 메시지 리스트</text>
    <text x="68" y="204" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 교육용 베이스라인</text>
    <rect x="134" y="76" width="112" height="168" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="190" y="100" text-anchor="middle" font-size="13" font-weight="700" fill="var(--secondary-color)" stroke="none">Pi</text>
    <text x="190" y="118" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">v1.2.0 (>100K줄)</text>
    <text x="190" y="144" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 4개 기본 도구</text>
    <text x="190" y="164" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 184k 컴팩션(20k 유지)</text>
    <text x="190" y="184" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• JSONL 브랜칭 트리</text>
    <text x="190" y="204" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 로그 2,000줄 절삭</text>
    <text x="190" y="224" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 실시간 Steering</text>
    <rect x="258" y="58" width="116" height="186" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="316" y="82" text-anchor="middle" font-size="13" font-weight="700" fill="var(--secondary-color)" stroke="none">OpenCode</text>
    <text x="316" y="100" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">v2.0.29 (~Pi 규모)</text>
    <text x="316" y="126" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• HTTP 서버 + SQLite</text>
    <text x="316" y="146" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• CLI/Web 세션 공유</text>
    <text x="316" y="166" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• Code Mode (CodeAct)</text>
    <text x="316" y="186" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• Plan.md 권한 스위치</text>
    <text x="316" y="206" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 읽기 전용 Subagent</text>
    <rect x="386" y="40" width="116" height="204" rx="6" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="444" y="64" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor" stroke="none">Hermes</text>
    <text x="444" y="82" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">0e427d7 (+개인 비서)</text>
    <text x="444" y="108" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• >50 도구 · >50 스킬</text>
    <text x="444" y="128" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• MEMORY.md / USER.md</text>
    <text x="444" y="148" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• skill_view 지연 로딩</text>
    <text x="444" y="168" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• >10회 호출 후 스킬 생성</text>
    <text x="444" y="188" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 병렬 Subagent 요약</text>
    <rect x="514" y="22" width="112" height="222" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="3"/>
    <text x="570" y="46" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)" stroke="none">OpenClaw</text>
    <text x="570" y="64" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">v2026.10.3 (상시 가동)</text>
    <text x="570" y="90" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• >30 채팅 채널 게이트웨이</text>
    <text x="570" y="110" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• Main/Group 세션 격리</text>
    <text x="570" y="130" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 30분 Heartbeat 트리거</text>
    <text x="570" y="150" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 컴팩션 전 Memory Flush</text>
    <text x="570" y="170" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• BM25+벡터+30일 감쇠+MMR</text>
    <text x="570" y="190" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 3단계 야간 Dreaming</text>
    <text x="190" y="38" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor" stroke="none">동일한 무상태 추론 LLM + 서로 다른 하니스 = 완전히 다른 에이전트</text>
  </svg>
  <figcaption>같은 LLM 가중치를 넣어도 주변을 감싸는 하니스가 무엇이냐에 따라 터미널 코더부터 상시 가동 개인 비서까지 전혀 다른 에이전트가 된다.</figcaption>
</figure>

## 원문 정보

> - **제목**: A Visual Guide to Agent Harnesses: Exploring Pi, OpenCode, Hermes, and OpenClaw
> - **출처**: Maarten Grootendorst — *Exploring Language Models* 뉴스레터 (`newsletter.maartengrootendorst.com`, *Hands-On Large Language Models* 및 Jay Alammar와의 공저 *An Illustrated Guide to AI Agents* 저자)
> - **발행**: 2026-11-30 · 원문 본문 전체, 코드 스니펫, 30여 개 시각 자료의 설명 메타데이터 및 댓글 확인
> - **원문 링크**: <https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses>

오픈소스 에이전트 하니스 5종의 실제 소스 코드 스냅샷을 뜯어보며 ReAct 루프, 컨텍스트 컴팩션, 도구 설계, 서브에이전트, 메모리 및 상시 가동 아키텍처를 비교하는 글이어서 AI-Engineering에 담는다. 원문 전체 본문과 코드, 다이어그램 설명을 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

무상태(stateless) 텍스트 입출력 기계인 LLM을 환경과 상호작용하는 에이전트로 바꾸는 소프트웨어 계층이 **에이전트 하니스(Agent Harness)**이며, 저자는 600줄짜리 교육용 **`TinyAgent`**부터 프로덕션 오픈소스 하니스 4종(**`Pi`**, **`OpenCode`**, **`Hermes`**, **`OpenClaw`**)의 고정 스냅샷 소스 코드를 해부해 동일한 LLM이 하니스 설계에 따라 어떻게 네 가지 완전히 다른 에이전트로 작동하는지 보여 준다.

## 왜 이 글을 골랐나

"에이전트의 성능 절반은 모델 가중치가 아니라 하니스에서 나온다"는 말은 이제 상식이 되었지만, 정작 주요 오픈소스 하니스들이 내부에서 컨텍스트 한도, 세션 영속화, 도구 오케스트레이션, 장기 기억을 **구체적으로 어떤 코드와 자료구조로 구현했는지** 나란히 비교한 자료는 드물다. *Hands-On LLMs*로 유명한 Maarten Grootendorst는 새 책 *An Illustrated Guide to AI Agents*의 베이스라인인 `TinyAgent`에서 출발해 코딩 전용 하니스(`Pi`, `OpenCode`)와 코딩 코어 위에 개인 비서(Personal Assistant) 계층을 얹은 하니스(`Hermes`, `OpenClaw`)까지 복잡도를 한 단계씩 높여 가며 설명한다. 위키의 [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html), [에이전트 메모리의 구성 요소](/2026/11/11/components-of-agent-memory.html), [스킬 적응과 하니스 자기 진화](/2026/10/28/skill-adaptation-harness-self-evolution.html), [SLEEP 프레임워크와 LLM 지속 학습](/2026/10/31/sleep-framework-llm-continual-learning.html)의 개념들이 실제 오픈소스 프로덕션 코드에 어떻게 녹아 있는지 한눈에 확인할 수 있는 종합 지도다.

### 한눈에 보기

```mermaid
flowchart TD
    LLM["중심: 무상태 추론 LLM (Model Weights)<br/>토큰 입력 → 토큰 출력"] --> H["에이전트 하니스 (Agent Harness)<br/>프롬프트 조립 · 도구 실행 · 세션 저장 · 가드레일"]
    H --> T["1. TinyAgent (v0.1.1)<br/>Python ~600줄 (로컬 Gemma 4)<br/>20줄 미만 ReAct 루프"]
    T --> P["2. Pi (v1.2.0, >100K줄)<br/>미니멀 터미널 코딩 하니스<br/>4개 도구 · 184k 컴팩션(최근 20k 보존)<br/>JSONL id/parent 트리 · 로그 2,000줄 절삭 · Steering"]
    P --> OC["3. OpenCode (v2.0.29)<br/>클라이언트-서버 분리 (HTTP + opencode.db SQLite)<br/>Code Mode(CodeAct 스크립트) · plan.md 권한 스위치<br/>읽기 전용 Subagent로 컨텍스트 오염 방지"]
    OC --> HM["4. Hermes (0e427d7)<br/>코딩 코어 + 개인 비서 계층 (>50 도구, >50 스킬)<br/>MEMORY.md + USER.md · skill_view 지연 로딩<br/>>10회 도구 호출 후 Review Agent가 새 스킬 생성 · 병렬 Subagent"]
    HM --> CL["5. OpenClaw (v2026.10.3)<br/>상시 가동(Always-on) + >30 채팅 채널 게이트웨이<br/>Main/Group 세션 프라이버시 분리 · 30분 Heartbeat<br/>Memory Flush + 하이브리드 RAG(BM25+벡터+30일 감쇠+MMR)<br/>야간 3단계 Scheduled Dreaming (Light → Deep → REM)"]
```

## 핵심 내용

### 1. 에이전트 하니스란 무엇이며 왜 스냅샷을 고정했나

LLM 자체는 토큰을 읽고 토큰을 생성하는 **무상태(stateless)** 기계다. 과거에 무슨 일이 있었는지 기억하거나 스스로 변하지 않는다. 이를 에이전트로 만들려면สอง 조각이 필요하다.
- **모델 가중치(Model Weights)**: 추론을 수행하는 LLM 그 자체.
- **에이전트 하니스(Agent Harness)**: LLM 주변을 감싸며 프롬프트를 만들고, 도구를 실행하고, 세션을 저장하고, 가드레일을 강제해 **LLM의 토큰을 외부 세계의 행동(actions)으로 변환**하는 모든 소프트웨어.

저자는 이 프레임워크들이 매우 빠르게 업데이트되기 때문에 향후 비교와 재현을 위해 다음 5개 저장소의 구체적인 버전 스냅샷을 고정(pin)해 분석했다.
- **`TinyAgent` `v0.1.1`** (커밋 `2fbd07e593`) — 교육용 파이썬 베이스라인 (~600줄)
- **`pi` `v1.2.0`** (커밋 `381a2d8eb6...`) — 미니멀 터미널 코딩 하니스 (>100K줄)
- **`OpenCode` `v2.0.29`** (커밋 `34d8ded0c5...`) — 공유 서버 기반 코딩 하니스 (~Pi와 유사 규모)
- **`Hermes` `0e427d7`** (`NousResearch/hermes-agent`) — 코딩 코어 + 개인 비서 계층
- **`OpenClaw` `v2026.10.3`** (커밋 `a05ccb5b27...`) — 가장 거대한 상시 가동 개인 비서 및 코딩 하니스

네 프로덕션 하니스(`Pi`, `OpenCode`, `Hermes`, `OpenClaw`)는 모두 코드를 읽고 편집하고 실행하는 **"Coding" 코어**를 공유하지만, `Hermes`와 `OpenClaw`는 그 위에 Slack·WhatsApp 같은 채팅 커넥터, 개인화된 메모리, 예약된 깨우기(scheduled wake-ups)를 다루는 **"Personal Assistant" 계층**을 추가로 얹고 있어 코드베이스가 훨씬 크다.

### 2. `TinyAgent` (`v0.1.1`): 600줄로 보는 20줄짜리 ReAct 핵심 루프

책 *An Illustrated Guide to AI Agents*를 위해 로컬 **Gemma 4** 모델을 에이전트로 바꾸도록 처음부터 작성한 약 600줄짜리 순수 교육용 파이썬 하니스다. 6개 챕터에 대응하는 작은 모듈(`LLM()`, `Memory()`, `Tools()` 등)로 구성되며 서버나 채팅 커넥터는 없다.

내부의 핵심 루프는 2022년 논문이지만 오늘날 이 가이드의 모든 프레임워크가 여전히 사용하고 있는 **ReAct(Reason and Act)**다. 매 스텝마다 ① 다음에 무엇을 할지 추론(Reason)하고, ② 도구 호출을 출력해 하니스가 실행(Call a tool)하게 한 뒤, ③ 도구 출력을 메모리에 추가해 관찰(Observe)한다. `TinyAgent`(`agent.py#L46-L80`)에서 이 루프는 20줄 미만의 파이썬 코드로 끝난다.

```python
def _step(self) -> str | None:
    response = self.llm.generate(
        self.memory.get_messages(), tools=self.tools.schemas
    )
    self.memory.add(
        "assistant", response.content, tool_call=response.tool_call
    )
    if self.tools.is_done(response):
        return response.content

    result = self.tools.execute(response)
    role, observation = self.tools.observation(result)
    self.memory.add(role, observation)
    return None
```

### 3. `Pi` (`v1.2.0`): 프로덕션 미니멀리즘의 4대 기본기

*"Pi는 당신의 것으로 만들 수 있는 미니멀하고 확장 가능한 에이전트 하니스다."* 코어 코드가 10만 줄을 조금 넘는 첫 프로덕션 하니스로, 서버 없이 터미널에서 돌며 기본 도구는 단 4개(**`read`, `write`, `edit`, `bash`**)뿐이다. `TinyAgent` 대비 모든 프로덕션 하니스의 표준이 되는 4가지 메커니즘을 도입한다.

1. **컨텍스트 컴팩션(Compaction) — 184k 트리거와 최근 20k 보존**: 대규모 코드베이스를 탐색하다 컨텍스트 창이 **184k 토큰**까지 차오르면, 오래된 턴들을 버리는 대신 LLM을 통해 요약(summarize)한다. 이때 **가장 최근 20k 토큰은 원문 그대로(verbatim) 유지**해 모델이 방금 무엇을 하고 있었는지 정확히 파악하게 한다.
2. **`id`와 `parent` 포인터로 연결된 JSONL 세션 트리**: `TinyAgent`는 메모리를 RAM의 파이썬 리스트에만 두어 터미널을 닫으면 날아가지만, `Pi`는 매 턴을 `id`와 `parent` 포인터가 연결된 append-only JSONL 파일로 기록한다. 덕분에 **마치 `git`처럼 이전 대화 턴으로 되돌아가(revert) 새로운 브랜치를 딸 수 있다.**
3. **외과적 `edit` 도구와 로그 끝 2,000줄 절삭(Truncation)**: 한 줄만 고치려고 600줄짜리 파일 전체를 다시 써야 하는 `TinyAgent`와 달리 특정 줄만 고치는 `edit` 도구를 제공한다. 또한 `pytest` 실행으로 거대한 로그(예: 15,000줄짜리 `pytest.log`)가 나오면 전체는 로컬 디스크에 저장하고 **모델에게는 마지막 2,000줄과 파일 경로만** 돌려준다(에러는 대개 트레이스 끝에 있으므로 즉시 볼 수 있고, 더 필요하면 에이전틱 RAG로 `pytest.log`를 검색).
4. **실행 중 조향(Steering)과 후속(Follow-up) 메시지 분리**: 에이전트가 독립적인 도구들을 병렬로 실행하는 도중 사용자가 개입할 수 있다. `agent-loop.ts#L294-L308`을 보면 내부 `while (hasMoreToolCalls || pendingMessages.length > 0)` 루프 안에서 매 턴 직후 `config.getSteeringMessages?.()`를 호출해 다음 LLM 호출 직전에 사용자 쿼리를 즉시 주입(**steer**)하고, 에이전트가 완전히 멈추려 할 때만 바깥에서 `config.getFollowUpMessages?.()`를 확인해 이어서 실행(**follow-up**)한다.

### 4. `OpenCode` (`v2.0.29`): 서버 분리, CodeAct, 권한 스위치, 서브에이전트

코드베이스 크기는 `Pi`와 비슷하지만 에이전트 앞에 **HTTP 서버**를 두어 터미널(CLI), 데스크톱, 웹 앱 등 여러 클라이언트가 하나의 **SQLite 세션(`opencode.db`)**을 공유하게 만든다.

1. **무상태 스텝과 SQLite 세션 영속화**: 매 스텝마다 서버가 `opencode.db`에서 세션 이력을 읽고, 모델 패스를 한 번 돌린 뒤 새 이벤트를 DB에 저장한다. 터미널을 닫아도 웹 앱에서 중단 없이 이어할 수 있다.
2. **Code Mode (CodeAct 패턴)**: 복잡한 작업에서 한 턴에 도구를 하나씩 부르고 출력을 기다리는 JSON 핑퐁 대신, LLM이 **여러 도구 호출을 체이닝하는 짧은 실행 스크립트 하나**를 작성해 한 번에 실행하고 모두 끝난 뒤에만 출력을 본다(Wang et al. 2024의 **CodeAct** 방법론). 이를 통해 여러 도구를 오케스트레이션할 뿐 아니라 즉석에서 새 도구를 만들어 쓸 수도 있다.
3. **단 하나의 권한 규칙으로 구현한 Plan Mode vs Build Mode**: 별도의 복잡한 플래닝 아키텍처를 두는 대신 동일한 ReAct 루프를 그대로 유지하되, **Plan Mode로 전환하면 하니스가 `plan.md`를 제외한 모든 파일에 대해 `edit` 도구를 차단**한다. 모델은 다른 파일을 고칠 수 없으므로 자연스럽게 계획 수립에만 집중하고, Build Mode로 바꾸면 다시 선택한 파일들을 편집할 수 있다.
4. **컴팩션보다 효율적인 압축 — 읽기 전용 서브에이전트(Subagents)**: 새 저장소에서 특정 함수를 찾느라 수만 토큰(예: 25개 파일에 걸쳐 40k 토큰)을 쓴 뒤 나중에 컴팩션하는 것은 비효율적이다. `OpenCode`는 `read`, `grep`, `glob` 같은 읽기성 작업을 **격리된 서브에이전트**에게 위임한다. 서브에이전트는 자기 컨텍스트 창을 가득 채워 탐색한 뒤 **메인 에이전트에게는 짧은 요약(약 200토큰)만 반환**하고 자기 컨텍스트 창은 통째로 버려 메인 컨텍스트에 노이즈가 유입되는 것을 원천 차단한다.

<figure class="post-figure">
  <svg role="img" aria-label="왼쪽은 OpenCode에서 메인 에이전트가 read/grep/glob 탐색을 서브에이전트에 위임해 40k 토큰의 탐색 노이즈는 버리고 200토큰 요약만 받는 구조이고, 오른쪽은 OpenClaw가 컴팩션 직전 Memory Flush로 일일 로그를 디스크에 쓴 뒤 하이브리드 RAG(0.7 벡터 + 0.3 BM25 + 30일 감쇠 + MMR)와 야간 3단계 Dreaming(Light, Deep, REM)으로 MEMORY.md에 통합하는 메모리 아키텍처 도해" viewBox="0 0 640 250" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>OpenCode의 서브에이전트 컨텍스트 격리와 OpenClaw의 다층 메모리 수명주기</title>
    <rect x="18" y="16" width="292" height="218" rx="6" fill="var(--bg-panel)"/>
    <text x="164" y="40" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">OpenCode: 서브에이전트 컨텍스트 방화벽</text>
    <rect x="38" y="58" width="252" height="40" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="164" y="83" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">메인 에이전트 (깨끗한 컨텍스트 유지)</text>
    <path d="M110 98 V126 m-5 -6 l5 6 l5 -6" stroke="currentColor"/>
    <text x="72" y="116" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">read/grep 위임</text>
    <path d="M218 126 V98 m-5 6 l5 -6 l5 6" stroke="var(--secondary-color)"/>
    <text x="256" y="116" text-anchor="middle" font-size="11" fill="var(--secondary-color)" stroke="none">~200tok 요약만</text>
    <rect x="38" y="128" width="252" height="54" rx="4" fill="var(--bg-panel)" stroke-dasharray="5 4"/>
    <text x="164" y="150" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">격리된 Subagent (25개 파일 탐색)</text>
    <text x="164" y="170" text-anchor="middle" font-size="11" fill="var(--accent-color)" stroke="none">40k 토큰 컨텍스트는 종료 즉시 폐기(Throw away)</text>
    <text x="164" y="212" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">Plan Mode: plan.md 외 모든 edit 차단으로 단순 전환</text>
    <rect x="330" y="16" width="292" height="218" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="476" y="40" text-anchor="middle" font-weight="700" font-size="14" fill="var(--accent-color)" stroke="none">OpenClaw: 상시 가동 메모리 &amp; Dreaming</text>
    <rect x="348" y="56" width="256" height="36" rx="4" fill="var(--bg-panel)"/>
    <text x="476" y="79" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">1. 컴팩션 직전 Memory Flush → 일일 로그 저장</text>
    <path d="M476 92 V108" stroke="currentColor"/>
    <rect x="348" y="108" width="256" height="44" rx="4" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="476" y="128" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">2. 하이브리드 Agentic RAG 조회</text>
    <text x="476" y="144" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">BM25 + 임베딩 + 30일 최신성 감쇠 + MMR 중복제거</text>
    <path d="M476 152 V168" stroke="var(--accent-color)"/>
    <rect x="348" y="168" width="256" height="50" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="476" y="188" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">3. 야간 Scheduled Dreaming (3단계 수면)</text>
    <text x="476" y="206" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">Light(점수화) → Deep(핵심 추출) → REM(MEMORY.md)</text>
  </svg>
  <figcaption>단기 탐색 노이즈는 서브에이전트 격리로 버리고(OpenCode), 수주간 이어지는 상시 세션의 기억은 디스크 플러시와 야간 수면 패스로 정제한다(OpenClaw).</figcaption>
</figure>

### 5. `Hermes` (`0e427d7`): 자기 편집 메모리와 스스로 스킬을 학습하는 비서

코딩을 넘어 Slack·WhatsApp 등과 연동되는 **Personal Assistant 계층**을 본격 도입해 50개 이상의 도구와 50개 이상의 번들 스킬(다이어그램 기준 58개 스킬, 7개 플러그형 샌드박스 백엔드, 승인 심사 LLM 포함)을 갖춘 프레임워크다.

1. **이원화된 자기 편집 마크다운 메모리 (`MEMORY.md` vs `USER.md`)**: 사람이 직접 작성하는 `AGENTS.md`만으로는 개인 비서가 될 수 없다. `Hermes`는 에이전트가 직접 읽고 쓰는 두 개의 마크다운 파일로 메모리를 모듈화한다.
   - **`MEMORY.md`**: 환경 사실, 프로젝트 구조, 툴링 특이점, 에이전트가 발견한 기술적 교훈.
   - **`USER.md`**: 사용자의 역할, 소통 스타일, 워크플로 습관, 선호도(예: "항상 pytest를 사용함").
2. **스킬 헤더 지연 로딩(`skill_view`)**: 생산성(`obsidian`, `notion`, `google-workspace`), 소프트웨어(`github-pr-workflow`, `test-driven-development`, `docker-management`), 보안(`1password`, `oss-forensics`), 외부 에이전트(`claude-code`, `codex`) 등 50개 이상의 스킬이 내장되어 있다. 첫 턴에는 스킬의 이름과 설명이 담긴 작은 **YAML 헤더**(약 30토큰 규모)만 로드하고, 실제 본문(약 1,200토큰 규모)이 필요할 때만 `skill_view("...")` 도구로 선택적 로드한다.
3. **Voyager + Reflexion 결합 — 자가 스킬 학습(Skill Learning)**: 학습한 모든 작업 패턴을 `MEMORY.md`에 쏟아부으면 파일이 지저분해진다. 대신 `Hermes`는 **한 세션에서 도구를 10회 초과(>10 tools)해 호출하면 세션 종료 시 리뷰 에이전트(Review Agent)를 트리거**한다. 리뷰 에이전트는 전체 트레이스를 복기해 *"10번 넘게 도구를 부르는 대신 3번의 도구 호출로 압축할 수 있었던 패턴"*을 추출하여 **새로운 스킬(`SKILL.md`)을 생성하거나 기존 스킬을 업데이트**한다. 성장하는 스킬 라이브러리(**Voyager**, Wang et al. 2023)와 자기 행동 성찰(**Reflexion**, Shinn et al. 2023)을 결합한 설계다.
4. **병렬 서브에이전트**: `OpenCode`와 달리 여러 서브에이전트를 **병렬로(in parallel)** 띄워 파일이나 폴더 하나씩(`auth.py`, `jwt.py`, `tests/` 등)을 각각 맡기고, 이들이 반환한 요약들을 모아서 메인 에이전트에게 전달한다.

### 6. `OpenClaw` (`v2026.10.3`): 상시 가동(Always-on)을 위한 하트비트와 야간 드리밍

30개 이상의 채팅 채널과 수많은 도구·백엔드를 갖춘 가장 거대한 프레임워크로, **상시 가동(always-on)**을 전제로 설계되었다.

1. **프라이버시 경계를 가진 멀티채널 게이트웨이 (`Main Session` vs `Group Session`)**: 여러 채팅 앱을 라우팅할 때 개인 DM들을 모두 모으는 **Main Session**(`MEMORY.md` 공유)과 그룹 채팅방들을 다루는 **Group Session**을 엄격히 분리해, 개인적인 정보가 그룹 채팅방으로 유출되지 않도록 프라이버시 경계를 세운다.
2. **30분 주기의 하트비트(Heartbeat)와 `HEARTBEAT.md`**: 매일 아침 08:00에 새 이메일 요약을 보내는 고정 크론잡(cron-job)과 별개로, **30분마다 에이전트를 깨워 새 메시지나 시작할 작업이 있는지 스스로 확인하게 하는 트리거**다. 확인할 규칙은 `HEARTBEAT.md`에 정의된다. 예를 들어 08:30과 09:00 하트비트에서는 조치가 필요 없다고 판단해 조용히 침묵(`NO_REPLY`)하고, 09:30 하트비트에서 중요한 이메일을 발견하면 채팅 채널로 사용자에게 알림을 보낸다.
3. **컴팩션 직전 메모리 플러시(Memory Flush)와 하이브리드 Agentic RAG**: 세션이 며칠, 몇 주씩 돌아가면 컴팩션이 중요한 정보를 지워 버린다. `OpenClaw`는 **컴팩션을 실행하기 직전에 메모리 플러시(memory flush) 턴을 넣어 기억을 디스크의 일일 마크다운 로그에 먼저 기록**한다. 나중에 이 정보를 찾을 때는 다음 4단계를 거치는 하이브리드 Agentic RAG를 쓴다:
   - 고전적 키워드 검색(**BM25**, 가중치 0.3) + 현대적 벡터 검색(**임베딩**, 가중치 0.7) 결합
   - 오래된 파일의 관련성을 낮추는 **30일 최신성 감쇠(30-day recency decay)** 적용
   - 중복을 제거하고 재순위화하는 **MMR(Maximal Marginal Relevance)** 적용 후 LLM에 주입
4. **야간 예약 드리밍(Scheduled Dreaming — Light, Deep, REM 3단계 수면)**: 일일 로그 역시 몇 주가 지나면 노이즈가 쌓인다. 이를 막기 위해 사용자가 잠든 매일 밤 에이전트가 세 단계의 '수면'을 거친다.
   - **Light (얕은 수면)**: 앞서 본 방식으로 일일 로그들의 점수를 매긴다.
   - **Deep (깊은 수면)**: 중요한 사실(facts)을 탐색하고 추출한다.
   - **REM (렘수면)**: 추출한 핵심 지식을 장기 기억 파일인 **`MEMORY.md`로 승격·저장**한다.

### 7. 다섯 하니스 횡단 비교: 첫 턴 토큰, 컴팩션, 메모리, 완전한 해부도

1. **첫 턴(Turn 1) 시작 컨텍스트 토큰 구성**: 사용자가 단 한 글자도 치기 전에 시스템 프롬프트, 워크스페이스 파일, 도구 스키마가 이미 컨텍스트 창을 차지한다. 특히 **`Hermes`와 `OpenClaw`는 거의 비슷한 양의 시작 토큰을 쓰지만 그 내역이 정반대**다.
   - **`Hermes`**: 기본 노출 도구가 **21개**여서 토큰의 상당 부분을 **도구 스키마(tool schemas)**에 쓴다.
   - **`OpenClaw`**: 기본 노출 코어 도구는 **7개**뿐인 대신, 워크스페이스 파일(**`SOUL.md`, `MEMORY.md`, 규칙 파일들**)에 대부분의 시작 토큰을 쓴다.
2. **컴팩션 임계치와 세션 저장소 진화**: `Hermes`는 다른 하니스들에 비해 상대적으로 일찍 컴팩션을 수행하는 반면 `OpenClaw`는 컨텍스트 상당 부분을 추적용 일일 로그에 저장한다. 세션 저장소 역시 `TinyAgent`(RAM 리스트) → `Pi`(append-only JSONL 트리) → `OpenCode`(SQLite DB) → `Hermes`/`OpenClaw`(자기 편집 마크다운 + 일일 파일 + 하이브리드 검색)로 진화한다.
3. **완전한 해부도(Complete Anatomy)**: 글 마지막에는 책의 챕터 구조인 인터페이스(Ch 10), 멀티에이전트(Ch 8), 메모리(Ch 4), 도구(Ch 5), 플래닝(Ch 6)을 하니스 중심의 단일 아키텍처로 통합하며 *"말에서 행동으로, LLM에서 에이전트로(From words to actions and from LLMs to agents)"*라는 문장으로 여정을 마무리한다.

| 하니스 (고정 스냅샷) | 핵심 아키텍처 및 포지션 | 세션·메모리 저장 방식 | 주요 도구·컨텍스트·오케스트레이션 특징 |
|---|---|---|---|
| **`TinyAgent` `v0.1.1`** | 약 600줄 Python 교육용 베이스라인 (로컬 Gemma 4) | RAM 내 Python 메시지 리스트 (영속성 없음) | 20줄 미만 ReAct 루프, 전체 파일 덮어쓰기 |
| **`Pi` `v1.2.0`** | >100K줄 미니멀 터미널 코딩 하니스 (무서버) | `id`/`parent` 포인터 연결 `session.jsonl` 트리 | 기본 도구 4개(`read`,`write`,`edit`,`bash`), 184k 컴팩션(최근 20k 보존), 로그 끝 2,000줄 절삭, 실시간 `steer`/`followUp` |
| **`OpenCode` `v2.0.29`** | HTTP 공유 서버 + 멀티 클라이언트 코딩 하니스 | SQLite DB (`opencode.db`) 기반 무상태 스텝 재개 | Code Mode(CodeAct 스크립트 체이닝), `plan.md` 외 `edit` 차단으로 Plan/Build 전환, 읽기 전용 Subagent로 탐색 노이즈 격리 |
| **`Hermes` `0e427d7`** | 코딩 코어 + 개인 비서 계층 (채팅 게이트웨이, 7개 백엔드) | 에이전트가 직접 갱신하는 `MEMORY.md`(환경) + `USER.md`(사용자) | 기본 21개 도구 스키마(전체 >50 도구, >50 스킬), `skill_view` 지연 로딩, >10회 도구 호출 후 Review Agent가 새 스킬 생성, 병렬 Subagent |
| **`OpenClaw` `v2026.10.3`** | >30 채널 상시 가동(Always-on) 개인 비서 및 코딩 하니스 | 일일 마크다운 로그 + `MEMORY.md` + `SOUL.md` + `HEARTBEAT.md` | 기본 7개 코어 도구, Main/Group 세션 격리, 30분 Heartbeat, 컴팩션 전 Memory Flush, 하이브리드 RAG(BM25+임베딩+30일 감쇠+MMR), 야간 3단계 Dreaming |

## 분석과 인사이트

여기부터는 다섯 하니스의 코드 구조를 비교한 필자의 인사이트다.

- **모델이 똑똑해질수록 하니스의 제어는 '복잡한 그래프'에서 '단순한 제약과 격리'로 수렴한다.** 저자가 `OpenCode`의 Plan Mode를 보고 감탄했듯, 계획 수립을 위해 별도의 플래너 에이전트나 복잡한 상태 머신을 짜는 대신 **동일한 ReAct 루프에서 `plan.md` 외의 파일에 대한 `edit` 권한만 막는 것**으로 플래닝 모드를 구현했다. 서브에이전트 역시 거창한 역할극이 아니라 **"40k 토큰짜리 탐색 쓰레기가 메인 컨텍스트에 들어오지 못하게 막는 일회용 컨텍스트 방화벽"**으로 쓸 때 가장 큰 실무 가치를 낸다.
- **첫 턴 컨텍스트 예산 배분의 두 철학: 도구 중심(`Hermes`) vs 페르소나·기억 중심(`OpenClaw`).** 첫 턴 시작 토큰 총량은 비슷해도 `Hermes`는 21개 기본 도구 스키마를 즉시 노출해 즉각적인 행동 반경을 넓히고 스킬 본문만 `skill_view`로 지연 로딩하는 반면, `OpenClaw`는 기본 도구를 7개로 줄이고 남은 예산을 `SOUL.md`, `MEMORY.md` 같은 정체성·기억 파일에 쏟는다. 코딩·작업 실행 위주 에이전트인지, 수주간 맥락을 이어 가는 상시 가동 개인 비서인지에 따라 시스템 프롬프트 예산 배분이 달라져야 함을 보여 준다.
- **"컴팩션(Compaction)은 손실 압축이다"라는 현실과 이를 보완하는 3중 안전망.** 대화가 길어질 때 옛 턴을 요약하는 컴팩션만 믿으면 장기 세션에서 핵심 사실이 증발한다. 이 글에 등장한 하니스들은 컴팩션의 손실을 세 가지 방식으로 방어한다: ① `OpenCode`처럼 탐색 자체를 서브에이전트에서 처리해 컴팩션이 일어날 시점을 늦추고, ② `Hermes`처럼 10회 이상 도구를 쓴 복잡한 시행착오는 세션 끝에 재사용 가능한 스킬(`SKILL.md`)로 증류하며, ③ `OpenClaw`처럼 컴팩션 직전 디스크에 일일 노트를 플러시(Memory Flush)한 뒤 밤마다 3단계 수면(Light→Deep→REM)으로 `MEMORY.md`에 장기 기억을 공고화한다. 위키에서 다룬 [SLEEP 프레임워크 논문](/2026/10/31/sleep-framework-llm-continual-learning.html)의 아이디어를 파일 기반 하니스 수준에서 그대로 구현한 셈이다.

## 적용 포인트

- **자체 에이전트 하니스를 설계할 때 즉시 가져올 수 있는 5가지 경량 패턴**:
  1. **로그 끝 절삭 + 원본 파일 경로 반환 (`Pi`)**: 테스트나 빌드 출력이 길 때 컨텍스트에 다 넣지 말고 디스크에 전체 로그를 저장한 뒤 마지막 2,000줄과 파일 경로만 프롬프트에 넣는다.
  2. **JSONL `id`/`parent` 트리 로깅 (`Pi`)**: 세션 히스토리를 단순 배열이 아니라 부모 포인터가 있는 JSONL 행으로 저장하면 대화 되감기(revert)와 분기(branching)가 공짜로 생긴다.
  3. **도구 권한 마스킹을 통한 모드 전환 (`OpenCode`)**: 루프를 두 개 만들지 말고, 모드에 따라 쓰기 도구(`edit`, `write`)의 허용 경로만(`plan.md` 한정 등) 필터링한다.
  4. **읽기 전용 서브에이전트를 통한 컨텍스트 방화벽 (`OpenCode` / `Hermes`)**: `grep`/`read`가 많이 발생하는 코드베이스 조사 단계는 서브에이전트에게 맡기고 200토큰 안팎의 요약만 메인 루프로 돌려받는다.
  5. **환경 기억과 사용자 기억의 파일 분리 (`Hermes`)**: 코드베이스·툴링 사실(`MEMORY.md`)과 사용자의 개인 선호(`USER.md`)를 하나의 파일에 섞지 않고 분리해 에이전트가 독립적으로 갱신하게 한다.
- **멀티채널·그룹 채팅 연동 시 세션 격리 필수 (`OpenClaw`)**: 에이전트를 Slack이나 사내 메신저에 붙일 때는 개인 DM 세션(개인 `MEMORY.md` 접근 가능)과 팀 그룹 채널 세션을 반드시 분리해 프라이버시 유출(cross-session leak)을 막아야 한다.

## 마무리

Maarten Grootendorst의 가이드는 "똑같은 LLM이라도 어떤 하니스에 넣느냐에 따라 전혀 다른 에이전트가 된다"는 명제를 600줄짜리 `TinyAgent`부터 30개 채널의 `OpenClaw`까지 실제 코드와 시각 자료로 증명한다. 거대한 프레임워크를 통째로 도입하지 않더라도, 각 하니스가 컨텍스트 한계와 장기 기억을 다루기 위해 고안한 작은 엔지니어링 트릭들(184k/20k 컴팩션, 2,000줄 로그 절삭, `plan.md` 권한 스위치, 서브에이전트 요약, 컴팩션 전 메모리 플러시와 야간 드리밍)은 어떤 에이전트 시스템에나 곧바로 이식할 수 있는 보석 같은 레퍼런스다.

### 다음 학습 (Next Learning)

- [원문 — A Visual Guide to Agent Harnesses (Maarten Grootendorst)](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)
- [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html) — 에이전트 하니스의 개념적 정의와 역할
- [에이전트 메모리의 구성 요소 (Components of Agent Memory)](/2026/11/11/components-of-agent-memory.html) — 단기·장기·절차적 메모리의 설계 원칙
- [스킬 적응과 하니스 자기 진화](/2026/10/28/skill-adaptation-harness-self-evolution.html) — Hermes의 스킬 학습과 맞닿아 있는 하니스 자가 진화 연구
- [SLEEP 프레임워크와 LLM 지속 학습](/2026/10/31/sleep-framework-llm-continual-learning.html) — OpenClaw의 야간 Scheduled Dreaming과 연결되는 수면 기반 기억 공고화
