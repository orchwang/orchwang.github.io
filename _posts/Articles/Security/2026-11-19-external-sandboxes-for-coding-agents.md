---
layout: post
title: "에이전트는 밖에, 명령은 상자 안에: 코딩 에이전트를 위한 External Sandbox 패턴 (Prime Radiant, Simon Willison)"
date: 2026-11-19
categories: [Articles, Security]
tags: [articles, security, ai, agentic-engineering, coding-agent, agent-harness, claude-code, codex, sandbox, prompt-injection]
published: true
excerpt: "Prime Radiant 블로그에 Simon Willison이 쓴 'External sandboxes for coding agents'(2026-11-16)를 분석·정리한다. 에이전트 자체는 호스트에 두고 에이전트가 실행하는 명령만 별도 Linux 샌드박스로 보내는 'external sandbox' 패턴, 공통 프로토콜을 구현한 세 가지 프로토타입(v86·Apple Containers·Quicksand), Claude Code·Codex·Pi 연결 방식, 기본 차단 네트워크와 credential replacement 프록시, 그리고 남는 한계를 보안 관점에서 짚는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="호스트(Mac) 안에서 오크 지휘관 모습의 에이전트가 울타리 밖에 선 채 '명령' 두루마리만 오른쪽의 울타리 친 샌드박스로 건넨다. 샌드박스 안에는 uname -a 결과로 Darwin이 아닌 Linux(Alpine)가 찍힌 터미널과 마운트한 폴더만 있다. 샌드박스 아래 문은 허용 프록시로 이어지고, 프록시는 허용 호스트만 통과시키고 그 외는 차단한다. 실제 키는 호스트 쪽 프록시만 쥐고 있다." viewBox="0 0 320 250" width="440">
  <title>에이전트는 밖에, 명령은 상자 안에</title>
  <!-- 호스트 경계 -->
  <rect x="6" y="6" width="308" height="238" fill="none" stroke="var(--border-color)" stroke-width="2" stroke-dasharray="6 4"/>
  <text x="16" y="24" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--text-light)">호스트 (Mac)</text>
  <!-- 에이전트: 오크 지휘관 -->
  <rect x="55" y="38" width="10" height="10" fill="currentColor"/>
  <rect x="42" y="48" width="36" height="32" fill="var(--secondary-color)" stroke="currentColor" stroke-width="2"/>
  <rect x="46" y="56" width="28" height="6" fill="var(--accent-color)"/>
  <rect x="50" y="57" width="5" height="4" fill="var(--bg-panel)"/>
  <rect x="65" y="57" width="5" height="4" fill="var(--bg-panel)"/>
  <rect x="49" y="70" width="4" height="7" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <rect x="67" y="70" width="4" height="7" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <rect x="36" y="80" width="48" height="44" fill="var(--gold)" stroke="currentColor" stroke-width="2"/>
  <rect x="44" y="88" width="32" height="6" fill="var(--accent-color)"/>
  <rect x="84" y="92" width="24" height="8" fill="var(--secondary-color)" stroke="currentColor" stroke-width="1.5"/>
  <rect x="40" y="124" width="14" height="12" fill="currentColor"/>
  <rect x="66" y="124" width="14" height="12" fill="currentColor"/>
  <text x="60" y="156" text-anchor="middle" font-family="var(--font-body)" font-size="13" font-weight="700" fill="currentColor">에이전트</text>
  <text x="60" y="172" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">밖에서 지휘</text>
  <!-- 명령 두루마리 -->
  <rect x="112" y="84" width="40" height="24" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <rect x="108" y="81" width="6" height="30" fill="var(--gold)" stroke="currentColor" stroke-width="1.5"/>
  <rect x="150" y="81" width="6" height="30" fill="var(--gold)" stroke="currentColor" stroke-width="1.5"/>
  <text x="132" y="100" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="currentColor">명령</text>
  <path d="M156 96 H164" stroke="currentColor" stroke-width="2.5"/>
  <polygon points="172,96 163,90 163,102" fill="currentColor"/>
  <!-- 샌드박스: 울타리 친 훈련장 -->
  <path d="M172 50 L178 38 L184 50 L190 38 L196 50 L202 38 L208 50 L214 38 L220 50 L226 38 L232 50 L238 38 L244 50 L250 38 L256 50 L262 38 L268 50 L274 38 L280 50 L286 38 L292 50 L298 38 L304 50 Z" fill="var(--border-color)" stroke="currentColor" stroke-width="1.5"/>
  <rect x="172" y="50" width="132" height="126" fill="var(--bg-light)" stroke="currentColor" stroke-width="3"/>
  <text x="238" y="70" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">샌드박스 (Linux)</text>
  <rect x="182" y="80" width="112" height="44" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.5"/>
  <text x="189" y="97" font-family="var(--font-mono)" font-size="11.5" font-weight="700" fill="var(--secondary-color)">$ uname -a</text>
  <text x="189" y="115" font-family="var(--font-mono)" font-size="11.5" fill="currentColor">Linux … Alpine</text>
  <path d="M184 136 H194 L198 140 H210 V156 H184 Z" fill="var(--gold)" stroke="currentColor" stroke-width="1.5"/>
  <text x="217" y="152" font-family="var(--font-body)" font-size="11.5" fill="currentColor">마운트 폴더</text>
  <!-- 문 → 프록시 -->
  <rect x="226" y="164" width="24" height="12" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <path d="M238 176 V190" stroke="currentColor" stroke-width="2"/>
  <rect x="188" y="190" width="100" height="24" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2.5"/>
  <text x="238" y="206" text-anchor="middle" font-family="var(--font-body)" font-size="12" font-weight="700" fill="currentColor">허용 프록시</text>
  <path d="M212 214 V226 M266 214 V226" stroke="currentColor" stroke-width="2"/>
  <text x="212" y="239" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--secondary-color)">✓ 허용</text>
  <text x="268" y="239" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--accent-color)">✕ 차단</text>
  <!-- 실제 키는 프록시만 -->
  <circle cx="134" cy="202" r="7" fill="none" stroke="var(--gold)" stroke-width="3"/>
  <path d="M141 202 H176 M168 202 V209 M174 202 V209" stroke="var(--gold)" stroke-width="3"/>
  <path d="M178 202 H186" stroke="currentColor" stroke-width="1.5" stroke-dasharray="3 2"/>
  <text x="96" y="232" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">실제 키는 프록시만</text>
</svg>
<figcaption>에이전트는 호스트에 그대로 두고, 명령만 울타리 친 샌드박스로 보낸다. 바깥과의 통로는 허용 프록시 하나뿐이다.</figcaption>
</figure>

## 원문 정보

> - **제목**: External sandboxes for coding agents
> - **출처**: Prime Radiant 블로그 · 작성자 Simon Willison ([blog.primeradiant.com](https://blog.primeradiant.com))
> - **발행**: 2026-11-16 · 약 12분 분량
> - **원문 링크**: <https://blog.primeradiant.com/external-sandboxes-for-coding-agents/>
> - **함께 보기**: [Simon Willison의 링크 블로그 소개 글](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/) · [Hacker News 스레드](https://news.ycombinator.com/item?id=50545038) (링크 블로그 글 제출 · 댓글 1개)

코딩 에이전트에게 "무엇을 하지 말라고 *부탁*하는가"가 아니라 "무엇을 *할 수 없게* 만드는가"를 다룬 글이다. 에이전트의 실행 경계를 설계하는 실전 보안 패턴이라 Articles/Security에 담는다. 저자는 링크 블로그 소개 글에서 이 작업을 Superpowers 등을 만든 AI 연구소 Prime Radiant와 함께 진행했다고 밝힌다.

## 한 줄 요약 (TL;DR)

에이전트는 평소처럼 Mac에서 돌리되, 에이전트가 실행하는 **명령만** 별도의 Linux 샌드박스로 보내라. 샌드박스는 마운트한 폴더만 보고, 기본적으로 네트워크가 막혀 있으며, 허용한 호스트만 프록시로 통과시키고 API 키는 에이전트에게 보이지 않게 프록시가 끼워 넣는다. 이 "external sandbox" 패턴을 공통 프로토콜과 세 가지 구현으로 공개했다.

## 왜 이 글을 골랐나

이 위키는 그동안 에이전트 하니스의 *내부*를 여러 번 들여다봤다. [Codex의 agent loop](/2026/06/25/codex-agent-loop.html)는 하니스가 도구 호출을 어떻게 조립하는지를, [짧은 목줄(Short Leash)](/2026/07/06/short-leash-ai-coding.html)은 사람이 매 단계 승인하는 규율을, [권한 이탈(Authorization Drift)](/2026/11/11/authorization-drift-llm-agents.html)은 공격자가 없어도 에이전트가 스스로 선을 넘는다는 측정 결과를 다뤘다.

이 글은 그 질문들에 **구조적인 답**을 내놓는다. 모델의 판단(자동 승인 분류기)이나 사람의 판단(수동 승인)에 기대지 않고, *실행 환경의 경계* 자체로 피해 범위를 제한하자는 것이다. 특히 저자는 더 싸거나 로컬에서 도는 "덜 유능한" 모델을 써 보고 싶을 때야말로 이런 경계가 필요하다고 강조한다. 로컬 모델 실험이 늘어나는 지금 시점에 실무적으로 바로 써먹을 수 있는 이야기다.

글 전체의 흐름을 한 장으로 그리면 다음과 같다.

```mermaid
flowchart TB
    P["문제<br/>에이전트의 실수 · 프롬프트 인젝션"]
    P --> M["수동 승인<br/>느림 · 결정 피로"]
    P --> A["모델 기반 자동 승인<br/>모델 판단에 의존"]
    M -->|"판단 대신 경계로"| S
    A -->|"판단 대신 경계로"| S
    S["External Sandbox<br/>에이전트는 밖, 명령만 상자 안"]
    S --> B1["파일 경계<br/>마운트한 폴더만"]
    S --> B2["네트워크 경계<br/>기본 차단 + 허용 프록시"]
    S --> B3["비밀 경계<br/>credential replacement"]
    B1 --> L
    B2 --> L
    B3 --> L
    L["남는 한계<br/>쓰기 마운트 손상 · Claude Code Read/Edit 우회<br/>미감사 프로토타입"]
```

## 핵심 내용

### 두 개의 명령으로 맛보기

원문은 가장 간단한 데모부터 보여 준다. 프로젝트 디렉터리에서 첫 터미널로 샌드박스를 띄운다. 이 명령은 Alpine Linux를 내려받아 **v86**(WebAssembly로 컴파일된 x86 에뮬레이터) 위에서 Node.js로 실행한다. Node.js 22.19 이상만 있으면 된다.

```bash
# 터미널 1: 현재 디렉터리를 쓰기 가능으로 마운트한 v86 샌드박스 실행
npx --yes external-sandbox-v86 \
  --preserve-paths --mount-rw "project=$PWD"
```

두 번째 터미널에서 Pi 코딩 에이전트를 샌드박스 확장과 함께, **내장 도구를 끈 채로** 띄운다.

```bash
# 터미널 2: Pi의 내장 도구를 끄고 샌드박스용 도구만 사용
npx --yes @earendil-works/pi-coding-agent \
  -e npm:external-sandbox-pi --no-builtin-tools \
  --sandbox-url http://127.0.0.1:8686
```

Pi 안에서 `!uname -a`를 실행하면 Darwin이 아니라 Alpine Linux 커널 정보가 나온다. 이제 Pi는 프로젝트 폴더 안에서는 명령 실행과 파일 읽기·쓰기를 할 수 있지만, 그 밖의 머신 자원에는 접근하지 못한다.

### 이 패턴이 주는 것

원문이 정리한 이점은 여섯 가지다.

- **에이전트는 Mac에 그대로** — Pi, Claude Code, Codex는 평소처럼 호스트에서 돌고, 실행하는 명령만 샌드박스로 간다.
- **마운트한 폴더만 보인다** — 어떤 폴더를 읽기 전용/읽기·쓰기로 노출할지 사용자가 정한다.
- **허락하지 않으면 네트워크 없음** — 기본적으로 외부 통신 불가. `--proxy`로 허용한 호스트만 HTTP/HTTPS 프록시를 통해 열 수 있다.
- **에이전트가 볼 수 없는 API 키** — 프록시가 특정 호스트로 가는 요청에만 키를 끼워 넣는 credential replacement를 제공한다.
- **규칙을 바꾸는 웹 UI** — 브라우저 터미널, 프록시 설정 편집, 네트워크 요청 로그.
- **아무 에이전트 × 아무 샌드박스** — 세 샌드박스가 같은 프로토콜을 구현하므로 자유롭게 조합할 수 있다.

### 왜 external sandbox인가

원문의 문제의식은 단순하다. 코딩 에이전트는 틀릴 수 있고, 틀렸을 때 그 에이전트가 읽거나 고칠 수 있는 모든 것이 손상·유출될 수 있다. 그런데 현실에서는 많은 사람이 에이전트에게 컴퓨터와 외부 세계 전체에 대한 접근을 주고 "잘 되기를 빈다".

대안으로 **모든 동작을 수동 승인**하는 방법이 있지만, 원문은 이를 "끔찍한 작업 방식"이라고 부른다. 느리고, 금세 **결정 피로(decision fatigue)**로 이어져 질문을 제대로 이해하지 않고 반사적으로 승인하게 된다는 것이다.

Anthropic과 OpenAI도 이 문제에 공을 들였다. Claude Code의 auto mode와 Codex의 auto-review는 추가적인 AI 검사로 계속 진행해도 안전한지 판단하며, 원문은 이들이 잘 작동하는 것으로 보인다고 평가한다. 다만 그것은 **특정 제품의 기능**이고, 여전히 **모델이 각 동작을 올바르게 판단하는 것**에 의존한다. 반면 샌드박스는 어떤 모델의 판단에도 의존하지 않는 보호 장치다. 더 저렴하거나 로컬에서 도는 모델은 실수가 잦고 의도적인 프롬프트 인젝션에도 더 쉽게 넘어가므로, 그런 모델을 탐색하려면 안전 문제가 최우선이 돼야 한다고 원문은 말한다.

### 에이전트를 안에 넣을까, 밖에 둘까

원문은 두 가지 방식을 검토했다.

1. **에이전트를 샌드박스 안에서 실행** — Fly의 Sprites 같은 시스템이 쓰는 방식.
2. **에이전트는 샌드박스 밖에서 실행하고, 별도로 존재하는 샌드박스에 명령을 보냄.**

Prime Radiant는 두 번째를 택했다. 에이전트가 자기 자신이나 자신의 직접 환경을 수정하는 이상한 동작을 피할 수 있고, 샌드박스 경계가 명확해 감사(audit)하기 쉽다는 이유다. 이름의 "external"은 **에이전트 기준으로** 외부라는 뜻이지 컴퓨터 외부라는 뜻이 아니다. 샌드박스와 에이전트는 같은 머신에서 함께 돌 수 있다.

<figure class="post-figure">
<svg role="img" aria-label="두 배치를 위아래로 비교한 그림. (A) 에이전트를 샌드박스 안에서 실행하는 방식(예: Fly Sprites)에서는 에이전트와 명령 실행이 같은 상자 안에 있어, 명령이 에이전트 자신의 환경을 수정할 수 있다. (B) External Sandbox 방식에서는 같은 호스트 위의 에이전트가 localhost API로 명령만 샌드박스에 보내고, 샌드박스는 마운트한 폴더와 허용 프록시로만 바깥과 이어진다. 경계가 좁은 API 하나라 감사가 쉽다." viewBox="0 0 320 490" width="380">
  <title>에이전트를 안에 넣을까, 밖에 둘까</title>
  <!-- (A) 안에 넣기 -->
  <text x="16" y="26" font-family="var(--font-body)" font-size="13" font-weight="700" fill="currentColor">(A) 에이전트를 샌드박스 안에</text>
  <text x="16" y="44" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">예: Fly의 Sprites</text>
  <rect x="16" y="56" width="288" height="122" fill="var(--bg-light)" stroke="currentColor" stroke-width="2.5"/>
  <text x="28" y="76" font-family="var(--font-body)" font-size="12" font-weight="700" fill="currentColor">샌드박스</text>
  <rect x="34" y="88" width="110" height="36" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="89" y="111" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">에이전트</text>
  <rect x="178" y="88" width="108" height="36" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="232" y="111" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">명령 실행</text>
  <path d="M144 106 H168" stroke="currentColor" stroke-width="2"/>
  <polygon points="177,106 168,100 168,112" fill="currentColor"/>
  <path d="M232 124 V138 Q232 146 224 146 H97 Q89 146 89 138 V134" fill="none" stroke="var(--accent-color)" stroke-width="2.5" stroke-dasharray="5 3"/>
  <polygon points="89,125 83,135 95,135" fill="var(--accent-color)"/>
  <text x="160" y="166" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--accent-color)">자기 자신·환경을 건드릴 수 있음</text>
  <!-- 구분선 -->
  <path d="M16 202 H304" stroke="var(--border-color)" stroke-width="1.5" stroke-dasharray="2 4"/>
  <!-- (B) 밖에 두기 -->
  <text x="16" y="230" font-family="var(--font-body)" font-size="13" font-weight="700" fill="currentColor">(B) 에이전트는 밖, 명령만 안</text>
  <text x="16" y="248" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">External Sandbox — 원문의 선택</text>
  <rect x="10" y="258" width="300" height="200" fill="none" stroke="var(--border-color)" stroke-width="2" stroke-dasharray="6 4"/>
  <text x="20" y="276" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--text-light)">같은 호스트</text>
  <rect x="105" y="284" width="110" height="34" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="160" y="306" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">에이전트</text>
  <path d="M160 318 V334" stroke="currentColor" stroke-width="2.5"/>
  <polygon points="160,343 154,333 166,333" fill="currentColor"/>
  <text x="152" y="336" text-anchor="end" font-family="var(--font-body)" font-size="11.5" fill="currentColor">localhost API로 명령만</text>
  <rect x="60" y="344" width="200" height="44" fill="var(--bg-light)" stroke="currentColor" stroke-width="3"/>
  <text x="160" y="371" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">샌드박스 (명령 실행)</text>
  <path d="M110 388 L86 410 M210 388 L234 410" stroke="currentColor" stroke-width="2"/>
  <rect x="24" y="410" width="124" height="34" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2.5"/>
  <text x="86" y="432" text-anchor="middle" font-family="var(--font-body)" font-size="12" font-weight="700" fill="currentColor">마운트 폴더만</text>
  <rect x="172" y="410" width="124" height="34" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2.5"/>
  <text x="234" y="432" text-anchor="middle" font-family="var(--font-body)" font-size="12" font-weight="700" fill="currentColor">허용 프록시만</text>
  <text x="160" y="480" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--secondary-color)">경계 = 좁은 API 하나 → 감사가 쉽다</text>
</svg>
<figcaption>에이전트를 상자 안에 넣으면 명령이 에이전트 자신까지 건드릴 수 있다. 밖에 두면 경계가 API 하나로 좁아진다.</figcaption>
</figure>

### 세 가지 프로토타입과 세 에이전트의 연결 방식

같은 localhost 웹 API를 제공하는 세 구현이 있다.

| 구현 | 런타임 | 방식 | 기본 포트 | 배포 |
| --- | --- | --- | --- | --- |
| `external-sandbox-v86` | Node.js | v86(WebAssembly) 위의 Alpine Linux, npm 패키지에 리눅스 배포판 전체 번들 | 8686 | npm(`npx`) |
| `external-sandbox-container` | Python | Apple Containers로 Linux 컨테이너 실행·명령 전달·종료 시 정리 | 8687 | PyPI(`uvx`) |
| `external-sandbox-quicksand` | Python | Microsoft Quicksand로 완전한 QEMU VM 실행, QEMU와 Alpine 이미지가 Python wheel로 제공 | 8688 | PyPI(`uvx`) |

포트가 달라 셋을 나란히 띄울 수도 있다. 각 서버는 현재 디렉터리를 `/mnt/project`에 쓰기 가능으로 마운트하고, `--preserve-paths` 덕분에 원래 호스트 경로에도 마운트해 호스트 경로를 언급하는 명령이 그대로 동작한다. 읽기 전용 폴더는 `--mount-ro name=/some/path`로 추가한다. 또 이 API의 **명세(specification)와 적합성 테스트 도구(conformance testing tool)**를 함께 공개해, 다른 기술로도 호환 서버를 만들 수 있게 했다.

에이전트마다 샌드박스로 보내는 범위가 다르다는 점이 중요하다.

| 에이전트 | 연결 메커니즘 | 샌드박스로 가는 것 | 호스트에 남는 것 |
| --- | --- | --- | --- |
| Claude Code | `CLAUDE_CODE_SHELL_PREFIX` 환경 변수 | Bash 도구 명령만 | **네이티브 Read·Edit 도구** |
| Codex | `codex exec-server`(JSON-RPC) 재구현, `environments.toml`로 `/codex` WebSocket 지정 | 프로세스·파일시스템 작업, 네이티브 `apply_patch` 포함 | — |
| Pi | 확장(`external-sandbox-pi`)으로 기본 도구 교체 | bash, read, write, edit, grep, find, ls와 `!`/`!!` 단축 명령 | — (`--no-builtin-tools` 시) |

<figure class="post-figure">
<svg role="img" aria-label="세 에이전트가 샌드박스에 연결되는 경로. Claude Code는 CLAUDE_CODE_SHELL_PREFIX로 Bash 명령만 샌드박스로 보내고, 네이티브 Read와 Edit 도구는 점선 화살표처럼 경계를 우회해 호스트 파일에 직접 닿는다. Codex는 exec-server(JSON-RPC over WebSocket)로 apply_patch를 포함한 프로세스와 파일시스템 작업 전부를 보낸다. Pi는 external-sandbox-pi 확장이 bash, read, write, edit 등 전 도구를 대신하며, 연결에 실패하면 호스트에서 실행하지 않고 오류를 낸다. 세 경로는 오른쪽 세로선으로 모여 공통 localhost 샌드박스 API에 닿는다." viewBox="0 0 320 450" width="380">
  <title>세 에이전트의 연결 경로</title>
  <!-- Claude Code -->
  <rect x="24" y="10" width="250" height="100" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="36" y="32" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="currentColor">Claude Code</text>
  <text x="36" y="52" font-family="var(--font-mono)" font-size="11.5" fill="var(--text-light)">CLAUDE_CODE_SHELL_PREFIX</text>
  <text x="36" y="74" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--secondary-color)">→ Bash 명령만 샌드박스로</text>
  <text x="36" y="96" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--accent-color)">⚠ Read·Edit는 호스트에서 직접</text>
  <!-- Codex -->
  <rect x="24" y="122" width="250" height="100" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="36" y="144" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="currentColor">Codex</text>
  <text x="36" y="164" font-family="var(--font-mono)" font-size="11.5" fill="var(--text-light)">exec-server (JSON-RPC/WS)</text>
  <text x="36" y="186" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--secondary-color)">→ 프로세스·파일시스템 작업</text>
  <text x="36" y="208" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">네이티브 apply_patch 포함</text>
  <!-- Pi -->
  <rect x="24" y="234" width="250" height="100" fill="var(--bg-light)" stroke="currentColor" stroke-width="2"/>
  <text x="36" y="256" font-family="var(--font-body)" font-size="13.5" font-weight="700" fill="currentColor">Pi</text>
  <text x="36" y="276" font-family="var(--font-mono)" font-size="11.5" fill="var(--text-light)">external-sandbox-pi 확장</text>
  <text x="36" y="298" font-family="var(--font-body)" font-size="12" font-weight="700" fill="var(--secondary-color)">→ bash·read·write·edit 등 전 도구</text>
  <text x="36" y="320" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">연결 실패 → 오류 (호스트 실행 없음)</text>
  <!-- 공통 버스 → 샌드박스 API -->
  <path d="M274 60 H296 M274 172 H296 M274 284 H296 M296 60 V370" fill="none" stroke="currentColor" stroke-width="2.5"/>
  <polygon points="296,380 290,369 302,369" fill="currentColor"/>
  <rect x="150" y="380" width="160" height="58" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="3"/>
  <text x="230" y="403" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">샌드박스 API</text>
  <text x="230" y="424" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">localhost · 공통 프로토콜</text>
  <!-- Claude Code Read/Edit 우회 -->
  <path d="M24 92 H12 V360 H70 V370" fill="none" stroke="var(--accent-color)" stroke-width="2.5" stroke-dasharray="5 3"/>
  <polygon points="70,380 64,369 76,369" fill="var(--accent-color)"/>
  <text x="80" y="364" font-family="var(--font-body)" font-size="11.5" font-weight="700" fill="var(--accent-color)">경계 우회</text>
  <rect x="10" y="380" width="120" height="58" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.5"/>
  <text x="70" y="403" text-anchor="middle" font-family="var(--font-body)" font-size="12.5" font-weight="700" fill="currentColor">호스트 파일</text>
  <text x="70" y="424" text-anchor="middle" font-family="var(--font-body)" font-size="11.5" fill="var(--text-light)">Mac에 직접 접근</text>
</svg>
<figcaption>세 에이전트 모두 같은 샌드박스 API에 닿지만, Claude Code만은 Read·Edit가 호스트 파일로 곧장 간다.</figcaption>
</figure>

몇 가지 세부 사항이 보안상 의미가 있다.

- **Claude Code**: `CLAUDE_CODE_SHELL_PREFIX`가 설정되면 Bash 도구가 모든 명령 앞에 그 프리픽스를 붙여 실행한다. 저장소의 `claude-shell-prefix.sh`가 이 명령 문자열을 받아 샌드박스에서 실행한다. 원문은 **마운트 규칙이 Bash 명령은 제한하지만 Claude는 여전히 Mac의 파일을 직접 읽고 고칠 수 있다**고 명시한다. 또 Claude Code가 자체 기록용으로 쓰는 `CLAUDE_CODE_TMPDIR`(`.external-sandbox-claude-tmp`)는 쓰기 가능 마운트 안에 있어야 한다.
- **Codex**: Codex는 오픈 소스라 exec-server 프로토콜의 세부를 뽑아내 별도 구현을 만들 수 있었다. `--sandbox danger-full-access`는 Codex 자체 샌드박스를 이 샌드박스 안에 겹치지 않게 하려는 설정이다. 자동화 테스트는 Codex CLI 0.164.0에서 통과했지만 exec-server 프로토콜이 실험적이라 다른 버전은 확인이 필요하다고 한다.
- **Pi**: `--no-builtin-tools` 덕분에 확장이 로드에 실패해도 **호스트에서 실행되는 도구가 아예 없다.** 샌드박스에 연결할 수 없으면 도구는 기본 도구로 되돌아가지 않고 오류를 반환한다. 원문은 이 점을 직접 강조한다. Pi 1.5 이상이 필요하다.

### 네트워크 통제: 기본 차단, 허용 목록 프록시

세 구현 모두 기본적으로 외부 네트워크 접근이 없다. 원문은 이것이 버그나 프롬프트 인젝션으로 사적인 데이터가 외부로 유출되는 것, 즉 저자가 이전에 정리한 **lethal trifecta** 시나리오에 대한 기본 방어라고 설명한다.

프록시를 켜면 허용할 **호스트와 HTTP 메서드**를 지정할 수 있어, 특정 호스트에 읽기 전용 또는 전체 접근을 줄 수 있다. 샌드박스 안에는 `HTTP_PROXY`/`HTTPS_PROXY`가 설정되고, 프록시의 CA 인증서를 `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `NODE_EXTRA_CA_CERTS` 등으로 가리켜 HTTPS 트래픽도 프록시가 검사·필터링할 수 있다. 이 설정을 무시하고 직접 연결하려는 코드는 그대로 차단된다.

`--proxy-config`에는 다음과 같은 정책 파일을 넘긴다(원문 예시).

```json
{
  "allow": [
    { "origin": "https://pypi.org", "methods": ["GET", "HEAD"] },
    { "origin": "https://files.pythonhosted.org", "methods": ["GET"] },
    {
      "origin": "https://api.github.com",
      "methods": ["GET"],
      "credential": {
        "header": "authorization",
        "placeholder": "Bearer placeholder-github-token",
        "secretEnv": "GITHUB_TOKEN",
        "prefix": "Bearer "
      }
    }
  ],
  "guestEnv": { "GITHUB_TOKEN": "placeholder-github-token" }
}
```

웹 UI의 `/proxy` 페이지에서는 세션 도중에 정책을 고치고, 최근 허용·거부된 요청 로그를 볼 수 있다(`--proxy` 또는 `--proxy-config`로 시작했을 때만).

### Credential replacement: 키를 보여 주지 않고 쓰게 하기

위 예시에서 샌드박스 안의 코드는 `GITHUB_TOKEN`이라는 변수에 **플레이스홀더 값**만 받는다(`guestEnv`). 샌드박스 안 코드가 `Authorization: Bearer placeholder-github-token` 헤더로 `api.github.com`에 요청하면, 프록시가 이 헤더를 **호스트 쪽 샌드박스 서버 프로세스 환경의 진짜 `GITHUB_TOKEN`** 값으로 바꿔 끼운다. 실행은 이렇게 한다.

```bash
# 진짜 토큰은 호스트의 샌드박스 서버(프록시)에만 전달된다
GITHUB_TOKEN="$(gh auth token)" npx --yes external-sandbox-v86 \
  --proxy-config proxy.json \
  --preserve-paths --mount-rw "project=$PWD"
```

이로써 에이전트는 인증된 API 호출을 하면서도 키 자체를 볼 수 없다. 원문은 단서를 단다. **허용된 호스트가 응답에 자격 증명을 되돌려 보낼 수도 있으므로**, credential 규칙은 신뢰하는 서비스에만 쓰고 메서드와 경로를 좁게 유지하라는 것이다.

```mermaid
sequenceDiagram
    participant G as 샌드박스 안 코드<br/>GITHUB_TOKEN = placeholder
    participant P as 프록시<br/>호스트 · 실제 키 보유
    participant H as api.github.com
    G->>P: GET + Bearer placeholder-github-token
    P->>P: 허용 목록 · 메서드 검사
    P->>P: placeholder를 호스트 env의 실제 GITHUB_TOKEN으로 교체
    P->>H: GET + 실제 토큰
    H-->>P: 응답
    P-->>G: 응답 전달
    Note over G,P: 에이전트와 샌드박스에는 실제 키가 없다
    G-xP: 허용 목록 밖 호스트로 요청
    P--xG: 거부
    Note over G: 프록시를 무시한 직접 연결도 차단
```

### 남는 한계

원문은 스스로 이 결과물을 **실험적 프로토타입**이라고 못 박는다. 패턴을 효과적으로 보여 주는 데모이지만 민감한 작업을 맡길 수준으로 감사(audit)되지는 않았다. 덧붙여 두 가지 제약을 든다.

- **쓰기 가능 마운트는 여전히 손상될 수 있다** — 그 폴더 안의 것은 에이전트가 망가뜨릴 수 있으니 버전 관리 하에 두고, 가능한 곳은 읽기 전용 마운트를 쓰라.
- **샌드박스는 Linux다** — macOS용으로 빌드된 의존성(프로젝트의 `node_modules`, `.venv` 등)은 샌드박스 안에서 다시 설치해야 할 수 있다.

결론적으로 세 샌드박스 × 세 에이전트 조합은 이 프로토콜로 모델·에이전트·샌드박스 플랫폼을 섞어 쓸 수 있음을 보여 주며, 다른 기술 위에 샌드박스를 만들고 싶다면 명세와 적합성 도구가 출발점이라고 맺는다. 개선 제안이나 설계 결함은 `external-sandbox` 저장소 이슈로 받는다.

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다.

### 1. "판단"에서 "능력"으로 보안의 축을 옮긴다

이 글의 가장 중요한 한 문장은 "샌드박스는 어떤 모델의 판단에도 의존하지 않는 보호 장치"라는 대목이라고 본다. 수동 승인은 *사람의 판단*에, auto mode·auto-review는 *모델의 판단*에 기댄다. 둘 다 "이 동작이 안전한가?"라는 질문에 매번 정답을 내야 한다. 반면 샌드박스는 질문 자체를 없앤다. 마운트하지 않은 폴더는 아무리 교묘한 프롬프트 인젝션이 와도 읽을 수 없다. 보안 공학의 오랜 원칙인 **최소 권한(least privilege)**과 **capability 기반 설계**를 에이전트 실행 환경에 그대로 옮긴 셈이다.

[Authorization Drift 논문](/2026/11/11/authorization-drift-llm-agents.html)이 "능력이 높은 모델일수록 더 자주 선을 넘는다"고 보고한 것과 나란히 놓으면 메시지가 더 선명해진다. 모델이 좋아진다고 경계가 저절로 지켜지지 않는다. 경계는 모델 바깥에서 강제해야 한다.

### 2. "external"의 진짜 가치는 감사 가능성

에이전트를 샌드박스 안에 넣는 방식(Sprites 류)도 격리는 된다. 그런데 원문이 밖에 두는 쪽을 고른 이유, 즉 *에이전트가 자기 자신을 수정하지 못하게* 하고 *경계를 감사하기 쉽게* 한다는 점은 과소평가하기 쉽다. 에이전트와 실행 환경 사이에 **좁고 명세된 API 하나**만 있으면, 보안 검토는 "에이전트 전체"가 아니라 "그 API를 통과하는 것"만 보면 된다. 명세와 conformance 도구를 함께 낸 것도 이 경계를 1급 시민으로 다루겠다는 의도로 읽힌다. 하니스 관점에서 보면 [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html)에서 다룬 "도구 실행 계층"을 **교체 가능한 플러그인**으로 떼어 낸 것이다.

### 3. 경계는 가장 약한 도구만큼만 강하다: Claude Code의 구멍

세 에이전트 비교표에서 가장 눈에 띄는 것은 Claude Code의 Read·Edit가 호스트에서 직접 돈다는 점이다. 원문이 이를 숨기지 않고 명시한 것은 정직하지만, 실무적으로는 크게 봐야 한다. Bash로는 `~/.ssh`를 못 읽어도 Read 도구로는 읽을 수 있다면, 파일 기밀성 측면의 격리는 사실상 Claude Code의 권한 설정(허용·거부 규칙)에 다시 기대게 된다. 즉 Claude Code + external sandbox 조합은 "명령 실행과 네트워크는 샌드박스, 파일 접근은 여전히 하니스 정책"이라는 **혼합 모델**로 이해해야 한다. 반대로 Pi의 `--no-builtin-tools` + 연결 실패 시 기본 도구로 되돌아가지 않음(fail-closed) 설계는 이 패턴이 지향해야 할 기준선을 보여 준다. 보안 기능이 조용히 꺼지는 대신 실패하도록 만드는 것, 이것이 이 글에서 배울 가장 일반화 가능한 설계 원칙이다.

### 4. Credential replacement는 "비밀은 에이전트 컨텍스트에 들어가지 않는다"를 구현한다

LLM 에이전트에게 비밀이 위험한 이유는 컨텍스트에 들어간 순간 출력·로그·도구 인자를 통해 어디로든 새어 나갈 수 있기 때문이다. 플레이스홀더 → 프록시 치환은 이 문제를 깔끔하게 비켜 간다. 다만 원문이 단 단서("허용된 호스트가 자격 증명을 응답에 되돌려 줄 수 있다")는 생각보다 넓게 적용된다고 본다. 예컨대 GitHub API에 `GET`만 허용해도, 토큰 정보를 돌려주는 엔드포인트가 있는지까지 따져야 한다. 원문이 말하는 "메서드와 *경로*를 좁게"가 핵심이다. 그리고 쓰기 메서드(`POST` 등)를 열면, 키는 안 보여도 에이전트가 그 키의 *권한*으로 행동할 수 있다는 점도 잊지 말아야 한다. 키 노출 방지와 권한 남용 방지는 별개의 문제다.

### 5. 로컬·저가 모델 시대의 전제 조건

원문의 출발점이 "작고 덜 유능한 모델"이라는 점이 의미심장하다. 프런티어 모델 공급자의 안전 기능(auto mode 등)은 그 제품 안에서만 작동한다. 로컬 모델이나 오픈 하니스(Pi 같은)로 넘어가는 순간 그 안전망은 사라진다. 에이전트 생태계가 "모델 × 하니스 × 실행 환경"으로 분해될수록 안전은 특정 벤더의 기능이 아니라 **공통 프로토콜 계층**에서 확보해야 하고, 이 글은 그 계층의 초안을 제시한다. [Fowler가 정리한 셀프 호스팅 모델·에이전트 자율성 논의](/2026/07/18/fowler-fragments-agent-autonomy.html)와 이어서 읽으면 좋다.

### 동의하기 어렵거나 조심할 지점

- 수동 승인을 "끔찍하다"고 일축하는 것은 수긍하지만, [짧은 목줄](/2026/07/06/short-leash-ai-coding.html)처럼 *품질* 목적의 검토까지 대체하는 것은 아니다. 샌드박스는 피해 범위를 줄일 뿐, 쓰기 가능 마운트 안에서 만든 결과물이 옳은지는 여전히 사람이 봐야 한다.
- 샌드박스 바깥의 공급망은 여전히 신뢰 대상이다. `npx --yes`와 `-e npm:`은 실행 시점에 패키지를 받아 온다. [Claude Code 확장 백도어 사고](/2026/10/31/claude-code-extension-cursor-marketplace-backdoor.html)나 [npm debug·chalk 침해](/2026/07/07/npm-debug-chalk-supply-chain-compromise.html)를 떠올리면, 샌드박스 서버 자체와 확장은 버전을 고정해 쓰는 편이 안전하다(이는 원문이 아닌 내 의견이다).

## 적용 포인트

- **로컬·저가 모델을 실험할 때는 샌드박스를 기본값으로**: 위 두 명령(v86 + Pi `--no-builtin-tools`)이면 Node.js만으로 바로 시작할 수 있다.
- **마운트를 최소화하라**: 작업 폴더만 `--mount-rw`, 참고용 폴더는 `--mount-ro`. 쓰기 가능 폴더는 반드시 git 관리 하에 두고 커밋을 자주 남긴다.
- **네트워크는 기본 차단에서 시작**: 패키지 레지스트리처럼 필요한 호스트만 `GET`/`HEAD`로 허용하고, `/proxy` 로그로 에이전트가 실제로 어디에 접근하려 하는지 관찰한 뒤 넓혀라.
- **비밀은 플레이스홀더로**: API 키를 에이전트 환경 변수에 넣지 말고 credential replacement를 쓰되, 신뢰하는 서비스에 한해 메서드·경로를 좁게 잡는다.
- **Claude Code에서는 혼합 모델임을 기억하라**: Bash만 샌드박스로 가므로, 호스트 파일 접근은 Claude Code의 권한 규칙(민감 경로 Read 거부 등)으로 따로 막아야 한다.
- **fail-closed를 확인하라**: 어떤 에이전트를 붙이든 샌드박스 연결이 끊겼을 때 호스트 실행으로 되돌아가지 않는지 먼저 테스트한다(Pi에서는 `!uname -a`가 Linux를 출력하는지 확인).
- **실험적 프로토타입임을 존중하라**: 원문 스스로 감사되지 않았다고 밝혔으니, 민감한 워크로드나 프로덕션 자격 증명에는 아직 쓰지 않는다.

## 마무리

이 글은 "에이전트에게 더 잘 판단하라고 요구하기"에서 "에이전트가 판단을 틀려도 괜찮은 환경 만들기"로 관점을 옮긴다. 에이전트는 밖에, 명령은 상자 안에 두고, 그 사이를 좁고 명세된 API 하나로 잇는다. 파일은 마운트로, 네트워크는 허용 목록 프록시로, 비밀은 플레이스홀더 치환으로 각각 통제한다. Claude Code의 Read/Edit 우회, 쓰기 마운트의 손상 가능성, 미감사 상태라는 한계가 분명하지만, 모델·하니스·실행 환경이 분리되어 가는 흐름에서 **안전을 벤더 기능이 아닌 공통 계층으로 끌어내린다**는 방향 자체가 이 글의 가장 큰 기여다.

### 더 읽어보기

- [원문 — External sandboxes for coding agents (Prime Radiant, Simon Willison)](https://blog.primeradiant.com/external-sandboxes-for-coding-agents/)
- [Simon Willison 링크 블로그 — External sandboxes for coding agents](https://simonwillison.net/2026/Nov/17/external-sandboxes-for-coding-agents/) — 저자 본인의 짧은 소개
- [Hacker News 스레드](https://news.ycombinator.com/item?id=50545038) — credential replacement 내부 동작에 대한 질문
- [공격자 없이도 선을 넘는다: LLM 에이전트의 권한 이탈](/2026/11/11/authorization-drift-llm-agents.html) — 경계를 모델 밖에서 강제해야 하는 이유
- [Codex의 agent loop를 펼쳐 보기](/2026/06/25/codex-agent-loop.html) — 이 글이 끼어드는 도구 실행 계층의 내부
- [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html) — 하니스 구성 요소 관점에서 본 실행 계층
- [짧은 목줄(Short Leash) 방법](/2026/07/06/short-leash-ai-coding.html) — 수동 승인·검토 규율과의 대비
- [에이전트에게 얼마나 맡길 것인가 — Martin Fowler의 Fragments](/2026/07/18/fowler-fragments-agent-autonomy.html) — 셀프 호스팅 모델과 에이전트 자율성
- [공식 Claude Code 확장이 SSH 백도어가 되다](/2026/10/31/claude-code-extension-cursor-marketplace-backdoor.html) — 샌드박스 바깥 공급망 위험
