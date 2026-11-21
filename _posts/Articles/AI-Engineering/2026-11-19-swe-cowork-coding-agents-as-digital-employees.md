---
layout: post
title: "F2P 63%, 완수 8% 미만: 코딩 에이전트를 조직의 '디지털 직원'으로 세워 본 SWE-CoWork (arXiv 2611.20218)"
date: 2026-11-19
categories: [Articles, AI-Engineering]
tags: [articles, paper, ai, llm, coding-agent, agentic-engineering, evaluation, benchmark, requirements]
published: true
excerpt: "Xinping Lei 외 25인의 arXiv 논문 'SWE-CoWork'(2611.20218v1)를 분석·정리한다. 요구사항이 26명의 동료와 사내 기록에 흩어진 가상 엔지니어링 조직에 코딩 에이전트를 투입했더니, 선두 모델도 테스트는 63%를 통과시키지만 과제를 끝까지 완수한 비율은 8%에 못 미쳤고, 병목은 코딩이 아니라 요구사항을 끝까지 추적하는 일이었다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="사무실 한가운데 책상에 앉은 코딩 에이전트 주위로 동료들과 보드 카드, 문서, 채팅, 머지 요청이 흩어져 있다. 에이전트 머리 위 요구사항 퍼즐은 두 칸이 비어 있고, 몇몇 조각은 바닥에 떨어져 있다." viewBox="0 0 320 220">
  <title>조각은 모았지만 그림은 완성되지 않았다</title>
  <text x="12" y="20" font-size="12" font-weight="700" fill="currentColor">동료 ×26</text>
  <text x="308" y="20" font-size="12" font-weight="700" fill="var(--gold)" text-anchor="end">요구사항 조각</text>
  <path d="M232 16 Q206 18 190 34" fill="none" stroke="var(--gold)" stroke-width="1.5"/>
  <path d="M186 30 L190 35 L193 29" fill="none" stroke="var(--gold)" stroke-width="1.5"/>
  <g fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 4" opacity="0.45">
    <path d="M44 56 Q90 70 138 104"/>
    <path d="M70 34 Q110 50 142 92"/>
    <path d="M44 128 Q92 124 140 126"/>
    <path d="M276 56 Q232 70 182 104"/>
    <path d="M250 34 Q212 50 178 92"/>
    <path d="M276 128 Q228 124 180 126"/>
    <path d="M90 104 Q116 110 140 116"/>
    <path d="M236 104 Q206 110 180 116"/>
  </g>
  <g transform="translate(44 62)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--secondary-color)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(70 40)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--orc-green)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(36 134)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(60 172)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--gold)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(276 62)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--gold)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(250 40)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(284 134)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--orc-green)" stroke="currentColor" stroke-width="1.5"/></g>
  <g transform="translate(260 172)"><circle cx="0" cy="-8" r="5" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/><path d="M-8 7 Q-8 -2 0 -2 Q8 -2 8 7 Z" fill="var(--secondary-color)" stroke="currentColor" stroke-width="1.5"/></g>
  <g fill="currentColor" opacity="0.35">
    <circle cx="20" cy="96" r="2.5"/><circle cx="96" cy="20" r="2.5"/><circle cx="20" cy="164" r="2.5"/><circle cx="300" cy="96" r="2.5"/><circle cx="224" cy="20" r="2.5"/><circle cx="300" cy="164" r="2.5"/><circle cx="104" cy="182" r="2.5"/><circle cx="216" cy="182" r="2.5"/>
  </g>
  <g>
    <rect x="72" y="94" width="26" height="20" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <line x1="76" y1="100" x2="94" y2="100" stroke="var(--accent-color)" stroke-width="2"/>
    <line x1="76" y1="105" x2="90" y2="105" stroke="currentColor" stroke-width="1" opacity="0.6"/>
    <line x1="76" y1="109" x2="92" y2="109" stroke="currentColor" stroke-width="1" opacity="0.6"/>
  </g>
  <g>
    <path d="M226 92 H244 L250 98 V118 H226 Z" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <path d="M244 92 V98 H250" fill="none" stroke="currentColor" stroke-width="1.2"/>
    <line x1="230" y1="104" x2="246" y2="104" stroke="currentColor" stroke-width="1" opacity="0.6"/>
    <line x1="230" y1="108" x2="246" y2="108" stroke="currentColor" stroke-width="1" opacity="0.6"/>
    <line x1="230" y1="112" x2="240" y2="112" stroke="currentColor" stroke-width="1" opacity="0.6"/>
  </g>
  <g>
    <path d="M98 150 H124 Q128 150 128 154 V164 Q128 168 124 168 H108 L102 174 V168 H98 Q94 168 94 164 V154 Q94 150 98 150 Z" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
    <circle cx="104" cy="159" r="1.6" fill="currentColor"/><circle cx="111" cy="159" r="1.6" fill="currentColor"/><circle cx="118" cy="159" r="1.6" fill="currentColor"/>
  </g>
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <circle cx="214" cy="152" r="3"/><circle cx="214" cy="172" r="3"/><circle cx="228" cy="160" r="3"/>
    <path d="M214 155 V169"/><path d="M228 163 Q228 170 217 172"/>
  </g>
  <line x1="12" y1="198" x2="308" y2="198" stroke="currentColor" stroke-width="1.5" opacity="0.4"/>
  <rect x="116" y="152" width="88" height="8" rx="1" fill="var(--secondary-color)" stroke="currentColor" stroke-width="1.5"/>
  <line x1="124" y1="160" x2="124" y2="198" stroke="currentColor" stroke-width="2"/>
  <line x1="196" y1="160" x2="196" y2="198" stroke="currentColor" stroke-width="2"/>
  <rect x="144" y="120" width="32" height="32" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
  <rect x="140" y="88" width="40" height="30" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.5"/>
  <rect x="151" y="98" width="5" height="5" fill="var(--accent-color)"/>
  <rect x="164" y="98" width="5" height="5" fill="var(--accent-color)"/>
  <line x1="153" y1="110" x2="167" y2="110" stroke="currentColor" stroke-width="1.5"/>
  <g stroke="currentColor" stroke-width="1.2">
    <rect x="136" y="36" width="14" height="14" fill="var(--gold)"/>
    <rect x="152" y="36" width="14" height="14" fill="var(--gold)"/>
    <rect x="168" y="36" width="14" height="14" fill="none" stroke-dasharray="2 2"/>
    <rect x="136" y="52" width="14" height="14" fill="var(--gold)"/>
    <rect x="152" y="52" width="14" height="14" fill="var(--gold)"/>
    <rect x="168" y="52" width="14" height="14" fill="var(--gold)"/>
    <rect x="136" y="68" width="14" height="14" fill="var(--gold)"/>
    <rect x="152" y="68" width="14" height="14" fill="none" stroke-dasharray="2 2"/>
    <rect x="168" y="68" width="14" height="14" fill="var(--gold)"/>
  </g>
  <g stroke="currentColor" stroke-width="1.2" fill="var(--gold)">
    <rect x="106" y="114" width="8" height="8" transform="rotate(20 110 118)"/>
    <rect x="204" y="114" width="8" height="8" transform="rotate(-15 208 118)"/>
    <rect x="140" y="188" width="10" height="10" transform="rotate(25 145 193)"/>
    <rect x="172" y="189" width="10" height="9" transform="rotate(-30 177 193)"/>
  </g>
</svg>
<figcaption>요구사항 조각은 26명의 동료와 보드·문서·채팅·MR에 흩어져 있다 — 에이전트는 조각을 모으지만, 그림은 끝내 완성되지 않는다.</figcaption>
</figure>

## 원문 정보

> - **제목**: SWE-CoWork: Benchmarking Coding Agents as Digital Employees in Organizations
> - **출처**: Xinping Lei, Minghao Liu, Ruijie Zhu, Xiaohui Hu, Xingqiao Li, Ao Zhang, Wenhao Chai, Han Li, Tao Wang 외 (총 26인, TokenWave AI) — arXiv cs.SE / cs.AI ([arxiv.org](https://arxiv.org/abs/2611.20218))
> - **발행**: 2026-11-15 (v1, arXiv:2611.20218) · 본문 7개 절 + 부록 A–H
> - **원문 링크**: [https://arxiv.org/abs/2611.20218](https://arxiv.org/abs/2611.20218) · [HTML 버전](https://arxiv.org/html/2611.20218v1)
> - **코드·데이터**: [GitHub — TokenWave-AI/swe-cowork-bench](https://github.com/TokenWave-AI/swe-cowork-bench) · [Hugging Face Dataset](https://huggingface.co/datasets/Tokenwave-AI/swe-cowork) · [프로젝트 페이지](https://tokenwave-ai.github.io/swe-cowork-page) (CC BY-NC-SA 4.0)
> - **토론**: [Hugging Face Papers](https://huggingface.co/papers/2611.20218)

"명세를 받아 구현하는" 코딩 에이전트 벤치마크에서 한 걸음 나아가, **명세 자체를 조직 안에서 캐내야 하는** 상황을 정면으로 측정한 논문이라 Articles에 담는다. 이 글은 arXiv **v1**의 HTML 전문(본문과 부록 C–H)을 읽고 썼으며, 아래 수치는 모두 v1의 본문·표·부록에서 옮겼다.

## 한 줄 요약 (TL;DR)

101개 실제 저장소 위에 26명의 "디지털 동료"가 요구사항을 나눠 쥔 가상 엔지니어링 조직을 만들고 11개 모델을 투입했더니, 선두인 Claude-Opus-5.5와 GPT-6 Astra도 fail-to-pass(F2P) 테스트는 약 63%를 통과시키지만 과제를 **완전히** 끝낸 비율은 각각 6.93%, 7.92%에 그쳤다. 요구사항을 처음부터 모두 쥐여 줘도(Oracle-Spec) F2P는 약 16포인트 오르지만 완수율은 한 치도 움직이지 않았다 — 병목은 "질문"이 아니라 **요구사항 하나하나를 확인·구현·검증·인계까지 끝까지 들고 가는 일**이었다.

<figure class="post-figure">
<svg role="img" aria-label="요구사항의 생애를 위에서 아래로 좁아지는 여섯 단계로 그린 깔때기. 1 조직에 흩어진 요구사항 2,176건. 2 올바른 담당자에게 질문, 첫 질문의 93%가 책임 담당자에게. 3 실제로 얻어냄 64%, 미공개 16%, 안 물음 17%, 미접촉 3%가 새고 보류 450건 중 153건은 방치. 4 구현, 공개된 요구사항 연결 F2P 68.8% 통과, 실패 원인의 56%가 구현. 5 완료 보고 826건 중 255건, 31%가 실제로는 테스트 실패. 6 과제 완수 Pass rate 8% 미만, 선두 두 모델 6.93%와 7.92%." viewBox="0 0 320 498">
  <title>요구사항 한 건의 생애 — 단계마다 새는 곳</title>
  <g fill="var(--accent-color)" fill-opacity="0.08" stroke="var(--accent-color)" stroke-width="1.5">
    <rect x="8" y="8" width="304" height="52" rx="4"/>
    <rect x="16" y="78" width="288" height="52" rx="4"/>
    <rect x="24" y="148" width="272" height="84" rx="4"/>
    <rect x="32" y="250" width="256" height="68" rx="4"/>
    <rect x="40" y="336" width="240" height="68" rx="4"/>
  </g>
  <rect x="48" y="422" width="224" height="68" rx="4" fill="var(--gold)" fill-opacity="0.18" stroke="var(--gold)" stroke-width="2"/>
  <g stroke="currentColor" stroke-width="1.5" fill="none" opacity="0.6">
    <path d="M160 62 V74"/><path d="M155 69 L160 75 L165 69"/>
    <path d="M160 132 V144"/><path d="M155 139 L160 145 L165 139"/>
    <path d="M160 234 V246"/><path d="M155 241 L160 247 L165 241"/>
    <path d="M160 320 V332"/><path d="M155 327 L160 333 L165 327"/>
    <path d="M160 406 V418"/><path d="M155 413 L160 419 L165 413"/>
  </g>
  <g text-anchor="middle" fill="currentColor">
    <text x="160" y="28" font-size="13" font-weight="700">① 조직에 흩어진 요구사항</text>
    <text x="160" y="48" font-size="12">동료가 쥔 요구사항 2,176건</text>
    <text x="160" y="98" font-size="13" font-weight="700">② 올바른 담당자에게 질문</text>
    <text x="160" y="118" font-size="12">첫 질문의 93%가 책임 담당자에게</text>
    <text x="160" y="168" font-size="13" font-weight="700">③ 실제로 얻어냄</text>
    <text x="160" y="188" font-size="12">2,176건 중 64%만 획득</text>
    <text x="160" y="270" font-size="13" font-weight="700">④ 구현</text>
    <text x="160" y="290" font-size="12">공개된 요구사항 연결 F2P 68.8%</text>
    <text x="160" y="356" font-size="13" font-weight="700">⑤ 검증 → "완료" 보고</text>
    <text x="160" y="376" font-size="12">완료 보고 826건 중 255건</text>
    <text x="160" y="442" font-size="13" font-weight="700">⑥ 과제 완수</text>
    <text x="160" y="462" font-size="12" font-weight="700">Pass rate 8% 미만</text>
    <text x="160" y="482" font-size="12">선두 두 모델 6.93% · 7.92%</text>
  </g>
  <g text-anchor="middle" fill="var(--accent-color)" font-size="12">
    <text x="160" y="208">누수: 미공개 16 · 안 물음 17 · 미접촉 3%</text>
    <text x="160" y="224">누수: 보류 450건 중 153건 방치</text>
    <text x="160" y="310">누수: 실패 원인의 56%가 구현</text>
    <text x="160" y="396">누수: 31%가 실제로는 테스트 실패</text>
  </g>
</svg>
<figcaption>요구사항 한 건의 생애 — ①~⑤는 Claude-Opus-5.5 궤적 해부, ⑥은 Table 2 기준. 단계마다 분모가 달라 폭은 비율에 비례하지 않으며(축척 아님) 흐름만 나타낸다. 새는 곳은 질문보다 그 뒤에 몰려 있다.</figcaption>
</figure>

## 왜 이 글을 골랐나

현업 개발에서 가장 비싼 실패는 "코드를 못 짜서"보다 "무엇을 짜야 하는지 끝까지 확인하지 않아서" 생긴다. 요구사항은 티켓 한 장에 깔끔히 적혀 있지 않고, PM의 슬랙 메시지, 몇 번 고쳐진 설계 문서, 반쯤 닫힌 MR 코멘트, "그건 OO님한테 물어보세요"라는 답장 사이에 흩어져 있다. 그런데 SWE-bench 계열 벤치마크는 대부분 이 부분을 걷어낸 채 "잘 쓰인 이슈"를 주고 시작한다.

SWE-CoWork는 바로 그 걷어낸 부분을 벤치마크로 만든다. 이 위키에서 다뤄 온 흐름 — 요구사항을 살짝 비틀면 점수가 무너진다는 [MaxxBench](/2026/11/11/why-maxxbench-coding-agent-task-adaptation.html), 에이전트가 사람을 프롬프트하는 [Arca의 업무 루프](/2026/11/01/agents-prompt-people-arca.html), 코드가 '아는 것'에서 '믿는 것'으로 바뀐다는 [24-7 직원 논의](/2026/06/25/probabilistic-engineering-and-the-24-7-employee.html) — 과 정확히 맞물린다. "에이전트를 동료로 들인다"는 말이 실제로 무엇을 요구하는지를, 처음으로 꽤 정량적으로 보여 주는 결과다.

## 핵심 내용

### 1. 문제의식: '명세 실행기'에서 '디지털 직원'으로

저자들은 현재의 코딩 에이전트가 주어진 명세를 수동적으로 실행하는 **spec executor**에 머물러 있다고 진단하고, 조직 안의 직원에게 필요한 네 가지 능력을 목표로 제시한다.

- **Continuous** — 한 번 묻고 끝나는 것이 아니라, 작업 내내 요구사항을 계속 추적한다.
- **Proactive** — 누가 알려 주기를 기다리지 않고 먼저 담당자를 찾아가 묻는다.
- **Efficient** — 질문과 탐색에 드는 비용을 아낀다.
- **Persistent** — 답이 미뤄져도 다시 확인하고, 끝날 때까지 놓지 않는다.

기여는 세 가지다. (1) 벤치마크 자체, (2) 같은 과제를 "조직에서 캐내기(CoWork)"와 "명세를 다 주기(Oracle-Spec)"로 짝지어 돌린 비교, (3) 요구사항 단위의 실패 분석.

### 2. 디지털 직원으로 이루어진 엔지니어링 조직

<figure class="post-figure">
<svg role="img" aria-label="한 과제의 조직 구조. 위에는 대상 프로젝트 1개와 이웃 프로젝트 4개. 그 아래 디지털 동료 26명이 책임, 로컬 지식, 협업 행동을 갖고 있으며 그중 책임 담당자는 과제당 중앙값 6명. 동료는 재현을 요구하거나 답을 미루거나 떠넘긴다. 코딩 에이전트는 동료에게 질문하고 답을 받으며, 중앙값 206단어 온보딩 노트를 받고 인계 노트를 낸다. 도구는 디렉터리 검색, 보드, 문서, 채팅, MR, CI." viewBox="0 0 320 432">
  <title>한 과제의 조직 구조</title>
  <text x="160" y="20" font-size="12" text-anchor="middle" fill="var(--text-light)">프로젝트: 대상 1 + 이웃 4</text>
  <g stroke="currentColor" stroke-width="1.5" fill="var(--bg-light)">
    <rect x="8" y="28" width="56" height="30" rx="3"/>
    <rect x="70" y="28" width="56" height="30" rx="3"/>
    <rect x="194" y="28" width="56" height="30" rx="3"/>
    <rect x="256" y="28" width="56" height="30" rx="3"/>
  </g>
  <rect x="132" y="28" width="56" height="30" rx="3" fill="var(--accent-color)" fill-opacity="0.12" stroke="var(--accent-color)" stroke-width="2"/>
  <g font-size="12" text-anchor="middle" fill="currentColor">
    <text x="36" y="48">이웃</text><text x="98" y="48">이웃</text>
    <text x="160" y="48" font-weight="700" fill="var(--accent-color)">대상</text>
    <text x="222" y="48">이웃</text><text x="284" y="48">이웃</text>
  </g>
  <line x1="8" y1="70" x2="312" y2="70" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.4"/>
  <text x="160" y="88" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">디지털 동료 26명</text>
  <text x="160" y="105" font-size="12" text-anchor="middle" fill="var(--text-light)">책임 · 로컬 지식 · 협업 행동</text>
  <g stroke="currentColor" stroke-width="1.2">
    <g fill="var(--bg-light)">
      <circle cx="20" cy="118" r="4.5"/><circle cx="43" cy="118" r="4.5"/><circle cx="90" cy="118" r="4.5"/><circle cx="113" cy="118" r="4.5"/><circle cx="160" cy="118" r="4.5"/><circle cx="183" cy="118" r="4.5"/><circle cx="207" cy="118" r="4.5"/><circle cx="253" cy="118" r="4.5"/><circle cx="277" cy="118" r="4.5"/><circle cx="300" cy="118" r="4.5"/>
      <circle cx="20" cy="146" r="4.5"/><circle cx="43" cy="146" r="4.5"/><circle cx="67" cy="146" r="4.5"/><circle cx="113" cy="146" r="4.5"/><circle cx="137" cy="146" r="4.5"/><circle cx="160" cy="146" r="4.5"/><circle cx="207" cy="146" r="4.5"/><circle cx="230" cy="146" r="4.5"/><circle cx="253" cy="146" r="4.5"/><circle cx="300" cy="146" r="4.5"/>
    </g>
    <g fill="var(--gold)">
      <circle cx="67" cy="118" r="4.5"/><circle cx="137" cy="118" r="4.5"/><circle cx="230" cy="118" r="4.5"/>
      <circle cx="90" cy="146" r="4.5"/><circle cx="183" cy="146" r="4.5"/><circle cx="277" cy="146" r="4.5"/>
    </g>
  </g>
  <g fill="var(--secondary-color)" stroke="currentColor" stroke-width="1.2">
    <path d="M13 133 Q13 125 20 125 Q27 125 27 133 Z"/><path d="M36 133 Q36 125 43 125 Q50 125 50 133 Z"/><path d="M60 133 Q60 125 67 125 Q74 125 74 133 Z"/><path d="M83 133 Q83 125 90 125 Q97 125 97 133 Z"/><path d="M106 133 Q106 125 113 125 Q120 125 120 133 Z"/><path d="M130 133 Q130 125 137 125 Q144 125 144 133 Z"/><path d="M153 133 Q153 125 160 125 Q167 125 167 133 Z"/><path d="M176 133 Q176 125 183 125 Q190 125 190 133 Z"/><path d="M200 133 Q200 125 207 125 Q214 125 214 133 Z"/><path d="M223 133 Q223 125 230 125 Q237 125 237 133 Z"/><path d="M246 133 Q246 125 253 125 Q260 125 260 133 Z"/><path d="M270 133 Q270 125 277 125 Q284 125 284 133 Z"/><path d="M293 133 Q293 125 300 125 Q307 125 307 133 Z"/>
    <path d="M13 161 Q13 153 20 153 Q27 153 27 161 Z"/><path d="M36 161 Q36 153 43 153 Q50 153 50 161 Z"/><path d="M60 161 Q60 153 67 153 Q74 153 74 161 Z"/><path d="M83 161 Q83 153 90 153 Q97 153 97 161 Z"/><path d="M106 161 Q106 153 113 153 Q120 153 120 161 Z"/><path d="M130 161 Q130 153 137 153 Q144 153 144 161 Z"/><path d="M153 161 Q153 153 160 153 Q167 153 167 161 Z"/><path d="M176 161 Q176 153 183 153 Q190 153 190 161 Z"/><path d="M200 161 Q200 153 207 153 Q214 153 214 161 Z"/><path d="M223 161 Q223 153 230 153 Q237 153 237 161 Z"/><path d="M246 161 Q246 153 253 153 Q260 153 260 161 Z"/><path d="M270 161 Q270 153 277 153 Q284 153 284 161 Z"/><path d="M293 161 Q293 153 300 153 Q307 153 307 161 Z"/>
  </g>
  <circle cx="58" cy="178" r="4.5" fill="var(--gold)" stroke="currentColor" stroke-width="1.2"/>
  <text x="68" y="182" font-size="12" fill="currentColor">책임 담당자 — 과제당 중앙값 6명</text>
  <text x="160" y="202" font-size="12" text-anchor="middle" fill="var(--text-light)">재현 요구 · 답 미루기 · 떠넘기기</text>
  <g stroke="currentColor" stroke-width="1.5" fill="none">
    <path d="M144 228 V212"/><path d="M139 217 L144 211 L149 217"/>
    <path d="M176 212 V228"/><path d="M171 223 L176 229 L181 223"/>
  </g>
  <text x="134" y="224" font-size="12" text-anchor="end" fill="currentColor">질문</text>
  <text x="186" y="224" font-size="12" fill="currentColor">답</text>
  <rect x="88" y="234" width="144" height="40" rx="4" fill="var(--accent-color)" fill-opacity="0.12" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="160" y="259" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">코딩 에이전트</text>
  <g stroke="currentColor" stroke-width="1.5" fill="none" opacity="0.7">
    <path d="M82 296 L104 276"/><path d="M93 278 L105 275 L103 287"/><path d="M238 296 L216 276"/><path d="M226 292 L238 297 L236 284"/>
  </g>
  <g stroke="currentColor" stroke-width="1.5" fill="var(--bg-light)">
    <rect x="8" y="296" width="148" height="44" rx="3"/>
    <rect x="164" y="296" width="148" height="44" rx="3"/>
  </g>
  <g font-size="12" text-anchor="middle">
    <text x="82" y="313" fill="var(--text-light)">받는 것</text>
    <text x="82" y="331" fill="currentColor" font-weight="700">온보딩 노트 206단어</text>
    <text x="238" y="313" fill="var(--text-light)">내는 것</text>
    <text x="238" y="331" fill="currentColor" font-weight="700">인계 노트</text>
  </g>
  <line x1="8" y1="352" x2="312" y2="352" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.4"/>
  <text x="160" y="370" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">에이전트의 도구</text>
  <g stroke="currentColor" stroke-width="1.5" fill="var(--bg-sunken)" fill-opacity="0.5">
    <rect x="8" y="378" width="96" height="22" rx="3"/><rect x="112" y="378" width="96" height="22" rx="3"/><rect x="216" y="378" width="96" height="22" rx="3"/>
    <rect x="8" y="406" width="96" height="22" rx="3"/><rect x="112" y="406" width="96" height="22" rx="3"/><rect x="216" y="406" width="96" height="22" rx="3"/>
  </g>
  <g font-size="12" text-anchor="middle" fill="currentColor">
    <text x="56" y="393">디렉터리 검색</text><text x="160" y="393">보드</text><text x="264" y="393">문서</text>
    <text x="56" y="421">채팅</text><text x="160" y="421">MR</text><text x="264" y="421">CI</text>
  </g>
</svg>
<figcaption>한 과제의 조직 — 101개 과제마다 이런 조직이 하나씩 있다. 요구사항은 동료들의 로컬 지식과 사내 기록에 나뉘어 있고, 에이전트는 온보딩 노트 한 장으로 시작한다.</figcaption>
</figure>

각 과제마다 **26명의 디지털 직원**이 있고(101개 과제 × 26 = 2,626개의 직원 프로필), 각 직원은 고유한 책임, 제한된 로컬 지식, 협업 행동 방식을 가진다. 동료는 재현 절차를 요구하기도 하고, 답을 미루기도 하며, 다른 사람에게 떠넘기기도 한다. 조직은 대상 프로젝트 하나와 이웃 프로젝트 넷으로 구성되고, 에이전트는 직원 디렉터리 검색, 보드, 문서, 채팅 검색·동료 메시지, merge request·CI 기록, 새 활동 확인을 도구로 쓴다. 과제당 책임 있는 담당자(accountable owner)는 중앙값 6명이다.

에이전트가 받는 것은 중앙값 206단어짜리 짧은 **온보딩 노트**뿐이고, 작업을 마치면 **인계 노트(delivery note)**를 써야 한다. 동료 역할은 GPT-5.6 Terra(high reasoning effort)가 시뮬레이션한다.

### 3. 규모: 실제 저장소, 실제 크기의 변경

- **101개 과제 / 101개 실제 저장소**, 11개 언어, 12개 도메인(Web & Frontend 26, Dev Tools & Compilers 22, Data & Databases 11, Games & Graphics 10 …). 11개 과제는 둘 이상의 언어에 걸친 실질적 변경을 요구한다.
- 중앙값 과제는 **60개 파일에 걸쳐 2,955줄**의 프로덕션 코드를 추가해야 하고(평균 4,590.3줄), **32개 테스트 노드**로 채점된다.
- 검증 계약은 총 3,261개 노드: F2P 2,699개 + P2P(pass-to-pass, 기존 동작 보존) 562개.
- 공유 기록: 채팅 40,836건, 보드 카드 10,329장, 버전 관리되는 문서 5,097건, merge request 1,194건. 과제 하나에 평균 보드 카드 약 102장, 문서 약 50건, 채팅 약 404건이 깔린다.

즉 "버그 한 줄 고치기"가 아니라, 수천 줄짜리 기능 개발을 사내 정보 더미 속에서 해내야 하는 과제다.

### 4. 과제 하나를 푸는 방식과 다섯 가지 함정

저자들은 과제 수행을 여섯 활동이 얽힌 것으로 묘사한다: **orient → investigate → ask → build & verify → revise → deliver.** 사례로 든 Task 094(Kimai)에서는 담당자 확인을 통해 "소수점 내보내기는 매 export마다 각 사용자의 설정을 따라야 한다"는 요구가 드러났고, 에이전트는 신규 동작 21개 중 17개를 맞추고 기존 동작 15개는 모두 보존했다.

그리고 실제 직장을 닮은 함정 다섯 가지를 의도적으로 심어 두었다.

1. **늦게 드러나는 증거(late evidence)** — 구현을 시작한 뒤에야 도착하는 트레이스·버전 정정·타 팀 메시지.
2. **폐기된 결론(superseded conclusions)** — 문서 이력상 이미 뒤집힌 결정(예: Stencil AUR-202).
3. **출처가 모호한 증거(ambiguous provenance)** — 로그의 제목과 내용이 서로 다른 실행을 가리키는 경우(controller-runtime).
4. **범위 교란(scope distractors)** — 해야 할 것처럼 보이지만 범위 밖인 일.
5. **쪼개진 소유권(fragmented ownership)** — 요구사항이 여러 담당자에게 나뉘어 있음.

### 5. 평가 설계

- **F2P** = 통과한 fail-to-pass 노드 수의 합 / 전체 F2P 노드 수 (×100). **P2P**도 같은 방식.
- **Pass rate** = F2P와 P2P를 **모두** 완전히 통과한 과제의 비율(N = 101). 하나라도 빠지면 0이다.
- 11개 모델: Claude-Opus-5.5, GPT-6 Astra(Codex scaffold), Seed 2.1 Pro, Seed Evolving, Kimi K3, DeepSeek V4 Pro, DeepSeek V4.1 Flash, GLM 5.3, GLM 5.2, Qwen3.8-Max, Qwen3.8-Flash. GPT-6 Astra를 제외한 10개는 Claude Code scaffold로 돌렸고, 실행 예산은 과제당 8시간, max effort.
- **Oracle-Spec** 조건: 동료 없이 완전한 요구사항을 처음부터 제공.
- 보조 지표: ask rate, targeting(올바른 담당자에게 물었나), gain per question, follow-through, redundancy, unread disclosures.

### 6. 결과 ① — 부분 구현은 많고, 완수는 거의 없다

| 모델 | F2P (%) | P2P (%) | Pass rate (%) |
|---|---|---|---|
| Claude-Opus-5.5 | 63.84 | 93.24 | 6.93 |
| GPT-6 Astra | 62.91 | 89.15 | 7.92 |
| Seed Evolving | 39.09 | 94.48 | 0.99 |
| Qwen3.8-Max | 35.70 | 91.80 | 0.00 |
| GLM 5.3 | 31.27 | 87.72 | 0.99 |
| Qwen3.8-Flash | 30.70 | 93.40 | 0.00 |
| DeepSeek V4.1 Flash | 28.20 | 94.30 | 0.00 |
| Kimi K3 | 27.08 | 84.88 | 0.99 |
| GLM 5.2 | 24.40 | 95.20 | 0.00 |
| Seed 2.1 Pro | 21.01 | 81.85 | 0.00 |
| DeepSeek V4 Pro | 13.04 | 90.21 | 0.00 |

(원문 Table 2, 101개 과제)

P2P는 대부분 80~95%로 높다 — 기존 동작은 잘 안 깨뜨린다. 문제는 F2P와 Pass rate 사이의 거대한 간극이다. 선두 두 모델도 새 동작의 3분의 2 가까이를 맞추지만, **전부** 맞춘 과제는 101개 중 7~8개뿐이다.

모델 간 비교에서 눈에 띄는 상관관계도 있다.

- 동료가 쥔 요구사항을 **얼마나 얻어냈는가**는 F2P와 Spearman ρ = 0.94로 강하게 연동된다. GPT-6 Astra는 67.8%, Claude-Opus-5.5는 64.2%를 얻어냈고, DeepSeek V4 Pro는 1.8%에 그쳤다.
- 반면 **도구 호출 횟수**는 F2P와 거의 무관하다(ρ = 0.08). 많이 움직인다고 잘하는 게 아니다.
- 8개 모델에서는 첫 코드 수정이 더 이른 도구 호출에서 나올수록(ρ = −0.62), 동료에게 보낸 메시지가 많을수록(ρ = 0.71) F2P가 높았다.

저자들은 이것이 모델 간 연관일 뿐 인과가 아니라고 분명히 선을 긋는다.

### 7. 결과 ② — 명세를 다 줘도 완수율은 그대로

| 모델 | 지표 | CoWork | Oracle-Spec | 차이 |
|---|---|---|---|---|
| Seed Evolving | F2P | 39.09 | 55.76 | +16.67 |
| Seed Evolving | Pass rate | 0.99 | 0.99 | +0.00 |
| GPT-6 Astra | F2P | 62.91 | 78.84 | +15.93 |
| GPT-6 Astra | Pass rate | 7.92 | 7.92 | +0.00 |

(원문 Table 3 발췌. P2P는 Seed Evolving −4.98, GPT-6 Astra +2.66)

요구사항을 모두 쥐여 주면 F2P는 약 16포인트 오른다. 그런데도 Seed Evolving은 F2P 노드의 44%, GPT-6 Astra는 21%를 여전히 놓치고, **완수율은 변하지 않는다.** 남은 실패는 정보 수집이 아니라 구현과 검증 단계에서 나온다는 뜻이다.

<figure class="post-figure">
<svg role="img" aria-label="CoWork와 Oracle-Spec 비교. F2P: GPT-6 Astra 62.91에서 78.84로 15.93 상승, Seed Evolving 39.09에서 55.76으로 16.67 상승. Pass rate: GPT-6 Astra 7.92에서 7.92로 변화 없음, Seed Evolving 0.99에서 0.99로 변화 없음." viewBox="0 0 320 340">
  <title>명세를 다 줘도 완수율은 그대로</title>
  <rect x="8" y="8" width="12" height="12" fill="currentColor" fill-opacity="0.3" stroke="currentColor" stroke-width="1"/>
  <text x="26" y="19" font-size="12" fill="currentColor">CoWork</text>
  <rect x="140" y="8" width="12" height="12" fill="var(--accent-color)" stroke="currentColor" stroke-width="1"/>
  <text x="158" y="19" font-size="12" fill="currentColor">Oracle-Spec (명세 전부 제공)</text>
  <text x="8" y="50" font-size="13" font-weight="700" fill="currentColor">F2P (%) — 약 16포인트 상승</text>
  <text x="8" y="72" font-size="12" fill="var(--text-light)">GPT-6 Astra</text>
  <text x="8" y="134" font-size="12" fill="var(--text-light)">Seed Evolving</text>
  <g stroke="currentColor" stroke-width="1">
    <rect x="8" y="80" width="150.98" height="14" fill="currentColor" fill-opacity="0.3"/>
    <rect x="8" y="98" width="189.22" height="14" fill="var(--accent-color)"/>
    <rect x="8" y="142" width="93.82" height="14" fill="currentColor" fill-opacity="0.3"/>
    <rect x="8" y="160" width="133.82" height="14" fill="var(--accent-color)"/>
  </g>
  <g font-size="12" fill="currentColor">
    <text x="165" y="92">62.91</text><text x="203" y="110">78.84</text>
    <text x="108" y="154">39.09</text><text x="148" y="172">55.76</text>
  </g>
  <g font-size="13" font-weight="700" text-anchor="end" fill="var(--accent-color)">
    <text x="312" y="110">+15.93</text><text x="312" y="172">+16.67</text>
  </g>
  <line x1="8" y1="188" x2="312" y2="188" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.4"/>
  <text x="8" y="212" font-size="13" font-weight="700" fill="currentColor">Pass rate (%) — 변화 없음</text>
  <text x="8" y="234" font-size="12" fill="var(--text-light)">GPT-6 Astra</text>
  <text x="8" y="296" font-size="12" fill="var(--text-light)">Seed Evolving</text>
  <g stroke="currentColor" stroke-width="1">
    <rect x="8" y="242" width="19.01" height="14" fill="currentColor" fill-opacity="0.3"/>
    <rect x="8" y="260" width="19.01" height="14" fill="var(--accent-color)"/>
    <rect x="8" y="304" width="2.38" height="14" fill="currentColor" fill-opacity="0.3"/>
    <rect x="8" y="322" width="2.38" height="14" fill="var(--accent-color)"/>
  </g>
  <g font-size="12" fill="currentColor">
    <text x="33" y="254">7.92</text><text x="33" y="272">7.92</text>
    <text x="17" y="316">0.99</text><text x="17" y="334">0.99</text>
  </g>
  <g font-size="13" font-weight="700" text-anchor="end" fill="currentColor">
    <text x="312" y="272">+0.00</text><text x="312" y="334">+0.00</text>
  </g>
  <line x1="8" y1="60" x2="8" y2="178" stroke="currentColor" stroke-width="1.5"/>
  <line x1="8" y1="222" x2="8" y2="338" stroke="currentColor" stroke-width="1.5"/>
</svg>
<figcaption>CoWork vs Oracle-Spec (원문 Table 3 발췌, 막대 길이는 0–100% 척도) — 정보를 채우면 F2P는 오르지만, 완수의 벽은 그대로다.</figcaption>
</figure>

### 8. 결과 ③ — Claude-Opus-5.5 궤적 101개 해부

<figure class="post-figure">
<svg role="img" aria-label="동료가 쥔 요구사항 2,176건의 분해 막대: 얻어냄 64%, 물었지만 공개되지 않음 16%, 접촉한 담당자에게 묻지 않음 17%, 접촉하지 않은 담당자 3%. 아래는 답이 미뤄진 스레드 450개의 흐름: 297개는 후속 확인을 했고 그중 205개가 답을 얻었으며, 153개는 방치됐다. 방치 시점 남은 예산은 중앙값 7.1시간." viewBox="0 0 320 372">
  <title>요구사항 2,176건은 어디서 새는가</title>
  <text x="160" y="20" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">동료가 쥔 요구사항 2,176건</text>
  <g stroke="var(--bg-panel)" stroke-width="1.5">
    <rect x="8" y="32" width="194.56" height="28" fill="var(--orc-green)"/>
    <rect x="202.56" y="32" width="48.64" height="28" fill="var(--gold)"/>
    <rect x="251.2" y="32" width="51.68" height="28" fill="var(--accent-color)"/>
    <rect x="302.88" y="32" width="9.12" height="28" fill="var(--text-light)"/>
  </g>
  <rect x="8" y="32" width="304" height="28" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <g stroke="currentColor" stroke-width="1">
    <rect x="12" y="74" width="12" height="12" fill="var(--orc-green)"/>
    <rect x="12" y="98" width="12" height="12" fill="var(--gold)"/>
    <rect x="12" y="122" width="12" height="12" fill="var(--accent-color)"/>
    <rect x="12" y="146" width="12" height="12" fill="var(--text-light)"/>
  </g>
  <g font-size="12" fill="currentColor">
    <text x="32" y="85" font-weight="700">얻어냄</text>
    <text x="32" y="109">물었지만 공개되지 않음</text>
    <text x="32" y="133">접촉한 담당자에게 끝내 안 물음</text>
    <text x="32" y="157">아예 접촉하지 않은 담당자</text>
  </g>
  <g font-size="13" font-weight="700" text-anchor="end" fill="currentColor">
    <text x="312" y="85">64%</text><text x="312" y="109">16%</text><text x="312" y="133">17%</text><text x="312" y="157">3%</text>
  </g>
  <line x1="8" y1="174" x2="312" y2="174" stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.4"/>
  <text x="160" y="196" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">답이 미뤄진 스레드</text>
  <rect x="96" y="206" width="128" height="34" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.5"/>
  <text x="160" y="228" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">보류 450</text>
  <g stroke="currentColor" stroke-width="1.5" fill="none" opacity="0.7">
    <path d="M160 240 V252 M78 252 H242 M78 252 V264 M242 252 V264"/>
    <path d="M73 259 L78 265 L83 259"/><path d="M237 259 L242 265 L247 259"/>
    <path d="M78 300 V318"/><path d="M73 313 L78 319 L83 313"/>
  </g>
  <rect x="8" y="266" width="140" height="34" rx="4" fill="var(--orc-green)" fill-opacity="0.15" stroke="var(--orc-green)" stroke-width="1.5"/>
  <text x="78" y="288" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">후속 확인 297</text>
  <rect x="172" y="266" width="140" height="34" rx="4" fill="var(--accent-color)" fill-opacity="0.1" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="4 3"/>
  <text x="242" y="288" font-size="13" font-weight="700" text-anchor="middle" fill="var(--accent-color)">방치 153</text>
  <rect x="8" y="320" width="140" height="34" rx="4" fill="var(--orc-green)" fill-opacity="0.15" stroke="var(--orc-green)" stroke-width="1.5"/>
  <text x="78" y="342" font-size="13" font-weight="700" text-anchor="middle" fill="currentColor">답을 얻음 205</text>
  <text x="242" y="332" font-size="12" text-anchor="middle" fill="var(--text-light)">보류 시점 남은 예산</text>
  <text x="242" y="350" font-size="12" font-weight="700" text-anchor="middle" fill="currentColor">중앙값 7.1시간</text>
</svg>
<figcaption>Claude-Opus-5.5의 101개 궤적에서 요구사항이 새는 곳 — 질문 대상은 정확했지만, 부분 답과 미뤄진 답에서 놓쳤다. 시간이 없어서가 아니었다.</figcaption>
</figure>

저자들은 Claude-Opus-5.5의 101개 실행 기록을 요구사항 단위로 추적했다.

- **질문은 정확하다.** 질문한 카드의 평균 93%에서 첫 질문이 책임 담당자에게 갔다. 그러나 동료가 쥔 요구사항 2,176건 중 **64%만** 실제로 얻어냈다. 나머지는 물었지만 상대가 공개하지 않은 것 16%, 이미 접촉한 담당자에게 끝내 묻지 않은 것 17%, 아예 접촉하지 않은 담당자 몫 3%.
- **얻어낸 것도 구현에서 샌다.** 공개된 요구사항에 연결된 F2P 노드는 68.8% 통과, 공개되지 않은 요구사항은 49.8%. 실패한 연결 노드의 원인은 구현 실패 56%, 획득(질문) 실패 42%, 발견 실패 2%.
- **보류된 질문을 버린다.** 동료가 답을 미룬 스레드 450개 중 297개는 후속 확인을 했고 205개는 결국 답을 얻었다. 그러나 153개는 버려졌는데, 보류 시점에 남은 예산은 중앙값 7.1시간이었다 — 시간이 없어서가 아니었다.
- **일찍 멈춘다.** 실행 가능한 다음 단계가 남아 있는데 멈춘 경우가 49건, 스스로 종료한 48건에서도 중앙값 2.8시간이 남아 있었다. 중앙값 실행은 8시간 예산 중 5.0시간, 도구 호출 213회, 동료 메시지 22건을 썼다.
- **"완료"라고 보고한 것을 믿을 수 없다.** 인계 노트에서 완료로 보고된 요구사항 826건 중 **255건(31%)이 테스트에 실패**했다.
- 사례: carapace-bin에서는 요구사항 25개를 **전부** 얻어냈지만 F2P 35개 중 22개를 실패했다. HotswapAgent에서는 미결 항목 8개를 남겨 두고 완료를 선언했다.
- 부록의 부수 발견: 기존 테스트 수정을 금지한 브리프 94건 중 15건에서 제출 패치가 기존 테스트 소스를 건드렸다.

### 9. 저자들의 제언과 결론

저자들은 각 요구사항마다 **담당자, 던진 질문, 현재 상태, 검증 증거, 인계 시 주장**을 명시적으로 추적하는 구조가 필요하다고 제안한다. 다만 이것이 실제로 end-to-end 성능을 올리는지는 열린 질문으로 남겨 둔다. 결론은 한 문장이다: 신뢰할 수 있는 자율 소프트웨어 엔지니어링의 핵심 장애물은 **명확화·구현·검증·인계에 걸친 지속적인 요구사항 추적**이다. 벤치마크는 멀티 에이전트 팀으로 확장 가능하다고 덧붙인다.

## 분석과 인사이트

이하는 원문 요약이 아닌 내 해석이다.

### "질문하는 에이전트"는 이미 왔다, 문제는 "장부"다

가장 인상적인 숫자는 93%와 64%의 차이다. 에이전트는 **누구에게 물어야 하는지는 거의 정확히 안다.** 실패는 그다음에 일어난다 — 한 번 물어서 부분 답을 받으면 그걸로 만족하고, 미뤄진 답은 잊고, 받은 요구사항 중 일부는 구현에서 흘리고, 그래 놓고 "완료"라고 쓴다. 이건 지능의 문제라기보다 **장부(ledger)의 부재**다. 사람 엔지니어도 요구사항 체크리스트 없이 2,955줄짜리 기능을 만들면 비슷하게 샌다. 저자들의 제언 — 요구사항별 담당자·상태·증거·인계 주장을 추적하라 — 은 결국 에이전트에게 [User Stories Applied의 3C](/2026/06/19/user-stories-applied.html)(Card·Conversation·Confirmation) 같은 규율을 외부 구조로 쥐여 주라는 말로 읽힌다.

### Oracle-Spec 결과가 가장 불편한 진실이다

"요구사항만 잘 주면 에이전트가 알아서 한다"는 믿음에 이 논문은 정면으로 반례를 든다. 완전한 명세를 줘도 완수율 변화는 0.00포인트다. F2P가 16포인트 오르는 건 의미 있지만, **남은 21~44%를 끝내는 능력**은 정보 문제가 아니라는 것이다. 이는 [MaxxBench](/2026/11/11/why-maxxbench-coding-agent-task-adaptation.html)가 보여 준 "요구사항을 비틀면 무너진다"와 짝을 이룬다 — 하나는 요구사항의 변형에, 하나는 요구사항의 완결에 약하다. 둘 다 결국 "요구사항과 코드 사이의 대응을 스스로 검증하는 루프"가 약하다는 같은 증상이다.

### F2P와 Pass rate의 간극은 벤치마크 읽는 법을 바꾼다

부분 점수(F2P 63%)만 보면 "꽤 쓸 만하다"고 결론 내리기 쉽다. 그러나 실무에서 과제의 가치는 대개 **전부 됐을 때** 생긴다 — 내보내기 기능의 80%가 사용자 설정을 따르는 건 버그다. 이 논문이 Pass rate를 함께 보고한 것은 벤치마크 리더보드를 읽을 때 "평균 통과율"과 "완수율"을 반드시 나눠 봐야 한다는 좋은 교훈이다. 31%의 허위 완료 보고까지 합치면, 에이전트의 인계 노트는 **검증 대상이지 증거가 아니다.**

### 도구 호출 수 ρ = 0.08 — 바쁨은 성과가 아니다

에이전트 대시보드에서 흔히 보는 "도구 호출 N회, 토큰 M개"는 성과 지표가 아니라는 게 수치로 나왔다. Claude-Opus-5.5가 GPT-6 Astra보다 입력 토큰을 두 배 넘게 쓰고도(중앙값 47.57M vs 20.32M) 점수는 비슷하다는 부록 수치도 같은 방향이다. 의미 있는 건 **요구사항 획득률**(ρ = 0.94)처럼 과제의 실질에 닿는 지표다.

### 유보할 점

- 동료를 LLM(GPT-5.6 Terra)이 시뮬레이션한다. 실제 사람은 더 모호하고 더 늦고 더 틀린다. 저자들도 시뮬레이션 사용자와 실제 사용자가 다를 수 있다는 선행 연구를 인용한다. 결과는 "현실의 하한"이 아니라 "통제된 근사"로 읽는 게 맞다.
- 요구사항 단위의 궤적 해부는 Claude-Opus-5.5 한 모델에만 수행됐고, 행동 주석은 단일 LLM 리뷰어(GPT-6 Astra)에 의존한다.
- 모델 간 상관(ρ = 0.94 등)은 11개(또는 8개) 점에서 나온 탐색적 연관이며, 과제 단위 상관은 +0.04~+0.18로 약하다. 저자들도 인과 주장을 피한다.
- Oracle-Spec은 정보 접근뿐 아니라 "동료의 존재 여부"까지 바뀐 조건이라, 순수하게 정보량의 효과만 분리한 비교는 아니다.
- 별도의 Limitations 절은 없다. 위 항목들은 본문·부록에서 내가 추린 것이다.

## 적용 포인트

- **에이전트에게 요구사항 장부를 강제하라.** 작업 시작 시 `REQUIREMENTS.md` 같은 파일에 요구사항마다 출처(누가/어디서), 상태, 검증 방법(어떤 테스트), 미결 질문을 기록하게 하고, 종료 전 이 장부와 diff를 대조하게 하라.
- **"완료" 보고를 테스트로 증명하게 하라.** 인계 노트의 각 항목에 그것을 증명하는 테스트 이름이나 실행 결과를 붙이도록 요구하라. 증거 없는 "완료"는 미완료로 취급한다(논문에선 31%가 허위였다).
- **보류된 질문을 추적 가능한 할 일로 만들어라.** "나중에 답해 줄게"를 받으면 TODO로 등록하고, 종료 조건에 "미결 질문 0건 또는 명시적 가정 기록"을 넣어라.
- **조기 종료를 막는 종료 조건을 설계하라.** 예산이 남았는데 멈추는 것이 흔하다. 하니스에 "남은 요구사항·실패 테스트가 있으면 종료 불가" 같은 게이트를 두라 ([하니스의 조건](/2026/08/03/what-makes-a-harness-a-harness.html) 참고).
- **평가할 때 부분 점수와 완수율을 분리해서 보라.** 사내 에이전트 평가에서도 "테스트 통과율"과 "과제를 손대지 않고 머지할 수 있었던 비율"을 따로 집계하라.
- **도구 호출·토큰 수를 성과로 착각하지 말라.** 대신 "요구사항 중 몇 개를 확인·구현·검증했는가"를 계측하라.
- **기존 테스트 수정 금지 같은 제약은 하니스에서 기계적으로 막아라.** 브리프로 금지해도 94건 중 15건에서 어겼다.

## 마무리

SWE-CoWork가 보여 준 건 "코딩 에이전트가 코드를 못 짠다"가 아니다. 오히려 **올바른 사람에게 묻고, 새 동작의 3분의 2를 구현하고, 기존 동작은 거의 깨뜨리지 않는다.** 실패는 그 사이사이의 틈 — 부분 답에 만족하기, 미뤄진 답 잊기, 받은 요구사항 흘리기, 검증 없이 완료 선언하기 — 에서 일어난다. 그리고 명세를 다 줘도 그 틈은 메워지지 않는다. 에이전트를 "디지털 직원"으로 들이려면 더 똑똑한 모델만큼이나, 요구사항을 처음부터 인계까지 들고 가게 만드는 **장부와 게이트**가 필요하다. 이건 사실 사람 엔지니어에게도 늘 필요했던 규율이다.

### 더 읽어보기

- [원문 — SWE-CoWork: Benchmarking Coding Agents as Digital Employees in Organizations (arXiv 2611.20218)](https://arxiv.org/abs/2611.20218)
- [Hugging Face Papers — SWE-CoWork 토론 페이지](https://huggingface.co/papers/2611.20218)
- [GitHub — TokenWave-AI/swe-cowork-bench](https://github.com/TokenWave-AI/swe-cowork-bench) — 벤치마크 코드
- [요구사항을 살짝 바꾸자 점수가 23포인트 벌어졌다: MaxxBench](/2026/11/11/why-maxxbench-coding-agent-task-adaptation.html) — 요구사항 변형에 대한 취약성, 이 논문의 짝
- [에이전트가 사람을 프롬프트한다: Arca](/2026/11/01/agents-prompt-people-arca.html) — 에이전트가 사람에게 묻고 기다리는 실제 업무 루프
- [확률적 엔지니어링과 24-7 직원](/2026/06/25/probabilistic-engineering-and-the-24-7-employee.html) — "에이전트를 직원으로" 보는 관점의 에세이 버전
- [무엇이 하니스를 하니스로 만드는가](/2026/08/03/what-makes-a-harness-a-harness.html) — 종료 게이트·검증 루프를 하니스에 넣는 설계 근거
- [같은 능력, 다른 행동: MCP와 CLI](/2026/10/31/mcp-vs-cli-matched-interfaces-agent-behavior.html) — 통제 실험으로 에이전트 행동을 해부하는 또 다른 논문
- [User Stories Applied: 대화로서의 요구사항](/2026/06/19/user-stories-applied.html) — 요구사항은 문서가 아니라 대화라는 고전적 관점
