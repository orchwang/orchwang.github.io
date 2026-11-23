---
layout: post
title: "HoYo-Style 3D M6a: 몸 동작, 키 포즈·타이밍·이동 루프"
date: 2026-11-21 00:07:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, animation, locomotion]
published: true
excerpt: "걷기·달리기·대기를 키 포즈 먼저 손으로 잡고, 제자리(in-place) 클립과 루트 모션을 구분하며, 발 미끄러짐을 숫자로 재서 고칩니다. Blender 스크립트와 three.js 이동 루프까지, 캐릭터 한 명의 몸 동작을 끝까지 만드는 모듈입니다. 2차 움직임과 액션은 M6b에서 이어집니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="오리지널 캐릭터의 걷기 한 주기를 옆에서 본 다섯 장의 실루엣. 왼쪽부터 1프레임 접지, 7프레임 통과, 13프레임 반대 접지, 19프레임 반대 통과, 25프레임 다시 접지다. 왼쪽 팔다리는 강조색으로 칠해, 1프레임에는 왼발이 앞에 있고 13프레임에는 뒤에 있는 것이 보인다. 아래 범례는 강조색이 왼쪽 팔다리라는 것을 알려 준다." viewBox="0 0 320 216" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>걷기 한 주기 — 손으로 잡은 접지와 통과 키 포즈</title>
  <text x="12" y="26" font-size="14" font-weight="700" fill="currentColor">걷기 한 주기</text>
  <text x="12" y="45" font-size="11" fill="var(--text-light)">손으로 잡은 접지와 통과 포즈</text>
  <line x1="12" y1="150" x2="308" y2="150" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.2"/>
  <g>
    <path d="M38,88 L44,100 L49,108" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M36,112 L29,131 L22,146 L27,150" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="36" y1="112" x2="38" y2="88" stroke="currentColor" stroke-width="4.8" stroke-linecap="round"/>
    <circle cx="39" cy="79" r="7" fill="currentColor"/>
    <path d="M36,112 L45,130 L52,148 L58,145" fill="none" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M38,88 L32,100 L27,109" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <g>
    <path d="M100,85 L98,98 L96,106" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M98,109 L105,126 L95,139 L99,142" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="98" y1="109" x2="100" y2="85" stroke="currentColor" stroke-width="4.8" stroke-linecap="round"/>
    <circle cx="101" cy="76" r="7" fill="currentColor"/>
    <path d="M98,109 L99,129 L98,148 L104,150" fill="none" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M100,85 L101,98 L102,106" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <g>
    <path d="M162,88 L156,100 L151,109" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M160,112 L169,130 L176,148 L182,145" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="160" y1="112" x2="162" y2="88" stroke="currentColor" stroke-width="4.8" stroke-linecap="round"/>
    <circle cx="163" cy="79" r="7" fill="currentColor"/>
    <path d="M160,112 L153,131 L146,146 L151,150" fill="none" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M162,88 L168,100 L173,108" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <g>
    <path d="M224,85 L225,98 L226,106" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M222,109 L223,129 L222,148 L228,150" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="222" y1="109" x2="224" y2="85" stroke="currentColor" stroke-width="4.8" stroke-linecap="round"/>
    <circle cx="225" cy="76" r="7" fill="currentColor"/>
    <path d="M222,109 L229,126 L219,139 L223,142" fill="none" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M224,85 L222,98 L220,106" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <g>
    <path d="M286,88 L292,100 L297,108" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M284,112 L277,131 L270,146 L275,150" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="284" y1="112" x2="286" y2="88" stroke="currentColor" stroke-width="4.8" stroke-linecap="round"/>
    <circle cx="287" cy="79" r="7" fill="currentColor"/>
    <path d="M284,112 L293,130 L300,148 L306,145" fill="none" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M286,88 L280,100 L275,109" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <g font-size="11" text-anchor="middle">
    <text x="36" y="168" fill="var(--text-light)">1프레임</text>
    <text x="36" y="184" font-weight="700" fill="currentColor">접지</text>
    <text x="98" y="168" fill="var(--text-light)">7프레임</text>
    <text x="98" y="184" font-weight="700" fill="currentColor">통과</text>
    <text x="160" y="168" fill="var(--text-light)">13프레임</text>
    <text x="160" y="184" font-weight="700" fill="currentColor">반대 접지</text>
    <text x="222" y="168" fill="var(--text-light)">19프레임</text>
    <text x="222" y="184" font-weight="700" fill="currentColor">반대 통과</text>
    <text x="284" y="168" fill="var(--text-light)">25프레임</text>
    <text x="284" y="184" font-weight="700" fill="currentColor">접지</text>
  </g>
  <line x1="14" y1="203" x2="32" y2="203" stroke="var(--accent-color)" stroke-width="3" stroke-linecap="round"/>
  <text x="38" y="207" font-size="11" fill="currentColor">강조색 = 왼쪽 팔다리 (1프레임에 왼발이 앞)</text>
</svg>
<figcaption>걷기는 접지와 통과 키 포즈로 읽힌다. 강조색 팔다리가 왼쪽이고, 1프레임과 13프레임에서 왼발의 앞뒤가 바뀐다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M5 three.js 커스텀 셰이더로 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html) · 다음: [M6b 2차 움직임, 액션 연출, 애니메이션 상태 머신](/2026/11/23/hoyo-style-m6b-secondary-motion-action-state-machine.html)

## 이 모듈에서 할 일

M5까지 만든 캐릭터는 아직 멈춰 있습니다. 툰 셰이딩이 아무리 좋아도 걸음이 어색하면 캐릭터는 인형처럼 보입니다. 이 모듈은 **몸 동작**을 끝까지 만듭니다. 걷기·달리기·대기를 손으로 키를 잡아 만들고, 그 클립이 땅 위에서 미끄러지지 않고 이동으로 이어지게 합니다.

캐릭터 트랙은 이제 M1~M6b입니다. 원래 한 모듈이던 M6을 둘로 나눴습니다. **M6a(이 글)** 는 몸 동작을, [M6b](/2026/11/23/hoyo-style-m6b-secondary-motion-action-state-machine.html)는 머리카락·옷의 2차 움직임, 공격 액션 하나, 애니메이션 상태 머신, 그리고 캐릭터 한 명의 성능 측정을 다룹니다. 여기서 만든 리그와 `Walk`·`Run`·`Idle` 클립이 M6b의 입력입니다. 월드의 비용(지형, 식생, 스트리밍)은 이 두 모듈에서 다루지 않습니다.

## 학습 목표

1. 걷기 주기를 **키 포즈 먼저**(접지와 통과) 잡고, 그 위에 중간 포즈(내려앉음과 올라섬)를 얹는 순서를 설명하고 Blender에서 직접 해 본다.
2. 같은 포즈라도 **프레임 수(타이밍)** 가 걷기·달리기·대기의 성격을 바꾼다는 것을 클립 길이로 설명한다.
3. **제자리(in-place) 클립**과 **루트 모션 클립**의 차이를 설명하고, 이동 속도에 맞춰 제자리 클립의 재생 속도를 조절한다.
4. **발 미끄러짐**을 숫자로 재고(Blender와 three.js 양쪽), 포즈를 고쳐 숫자가 변하는 것을 확인한다.
5. 여러 액션을 NLA에 쌓아(Push Down) glTF 하나에 `Idle`·`Walk`·`Run`으로 내보내고, three.js `AnimationMixer`의 크로스페이드로 속도에 따라 전환한다.

## 개념: HoYo는 움직임을 어떻게 만든다고 말했나

호요버스는 애니메이션 파이프라인을 기술 발표로 공개하지 않았습니다. 확인한 자료는 인터뷰와 공식 영상 설명입니다.

- ZZZ 디자인·애니메이션 팀은 모션 캡처를 일부 대기 동작과 NPC에만 쓰고, **전투 모션 대부분은 직접 만든다**고 말했습니다. 애니메이터가 직접 포즈를 연기해 참고 자료로 씁니다([공식·보도] [Game*Spark, ZZZ 디자인·애니메이션 팀 인터뷰](https://www.gamespark.jp/article/2024/12/11/147674.html)).
- ZZZ는 애니메이션의 목표를 영화 CG 수준으로 두고, 연출·스토리보드·애니메이션·조명·VFX 경력자가 맡는다고 말했습니다([공식·보도] [패미통, ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956)). 공식 채널 영상([공식] [ZTALK 스토리 연출 비하인드](https://www.youtube.com/watch?v=RC4XoA7dhf0))은 컷신과 모션 코믹을 프레임 단위로 연출하는 과정을 다룹니다.

이 커리큘럼이 여기서 가져오는 원칙은 하나입니다. 플레이어가 가장 오래 보는 움직임(걷기, 달리기, 대기)은 손으로 잡을 가치가 있습니다. 머리카락과 꼬리 같은 2차 움직임에 대한 공식 발언은 M6b에서 다룹니다. HoYo의 실제 리그 구조, 뼈 개수, 클립 길이는 공개되지 않았으므로 아래 수치는 모두 이 커리큘럼의 출발 가설입니다.

## 개념: 키 포즈 먼저, 중간은 나중에

걷기 한 주기는 네 장의 키 포즈로 읽힙니다. **접지**(앞발 뒤꿈치가 땅에 닿음), **통과**(뒷다리가 몸 아래를 지나감), 그리고 좌우를 바꾼 같은 두 장입니다. 그 사이에 **내려앉음**(체중을 받으며 골반이 가장 낮음)과 **올라섬**(밀어 올리며 골반이 가장 높음)을 중간 포즈로 넣습니다. 이 순서로 작업하면 처음부터 프레임을 채우는 것보다 타이밍을 고치기 쉽습니다. 키 포즈만 있을 때는 보간을 끄고(계단식) 포즈 자체가 읽히는지 먼저 봅니다.

<figure class="post-figure">
<svg role="img" aria-label="24프레임 걷기 한 주기를 위에서 아래로 흐르는 세로 타임라인으로 그린 그림. 프레임 배치는 이 커리큘럼의 출발 가설이다. 키 포즈는 1프레임 접지, 7프레임 통과, 13프레임 반대 접지, 19프레임 반대 통과, 25프레임 다시 접지이고 각각 작은 실루엣으로 그렸다. 중간 포즈는 4프레임과 16프레임의 내려앉음, 10프레임과 22프레임의 올라섬으로 작은 마름모로 표시했다. 오른쪽 열의 골반 높이 곡선은 접지 직후 4프레임에서 가장 낮아지고, 통과를 지나 10프레임에서 가장 높아진 뒤 다시 접지로 내려오는 모양을 두 번 반복한다. 맨 아래 상자: 키 포즈를 계단식으로 먼저 잡아 걸음이 읽히는지 보고, 그다음 중간 포즈를 베지어로 얹는다." viewBox="0 0 320 624" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>24프레임 걷기 한 주기 — 키 포즈, 중간 포즈, 골반 높이</title>
  <text x="160" y="24" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">24프레임 걷기 한 주기 (24fps, 1초)</text>
  <rect x="50" y="34" width="220" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.4" stroke-dasharray="4 3"/>
  <text x="160" y="48" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">프레임 배치는 이 커리큘럼의 출발 가설</text>
  <g font-size="11" font-weight="700" fill="var(--text-light)">
    <text x="36" y="84" text-anchor="middle">프레임</text>
    <text x="104" y="84">포즈</text>
    <text x="258" y="84" text-anchor="middle">골반 높이</text>
  </g>
  <text x="210" y="101" font-size="11" fill="var(--text-light)">← 낮게</text>
  <text x="306" y="101" text-anchor="end" font-size="11" fill="var(--text-light)">높게 →</text>
  <rect x="200" y="108" width="112" height="432" rx="4" fill="var(--bg-sunken)" stroke="currentColor" stroke-opacity="0.35"/>
  <line x1="258" y1="112" x2="258" y2="536" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="3 3"/>
  <line x1="46" y1="112" x2="46" y2="536" stroke="currentColor" stroke-width="1.6"/>
  <rect x="42" y="116" width="8" height="8" fill="currentColor"/>
  <text x="34" y="124" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">1</text>
  <g>
    <path d="M81.2,101.6 L85,109 L88.1,114" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M80,116.4 L75.7,128.2 L71.3,137.5 L74.4,140" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="80" y1="116.4" x2="81.2" y2="101.6" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
    <circle cx="81.9" cy="96" r="4.3" fill="currentColor"/>
    <path d="M80,116.4 L85.6,127.6 L89.9,138.8 L93.6,136.9" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M81.2,101.6 L77.5,109 L74.4,114.6" fill="none" stroke="var(--accent-color)" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <text x="104" y="124" font-size="11" font-weight="700" fill="currentColor">접지</text>
  <rect x="42" y="218" width="8" height="8" fill="currentColor"/>
  <text x="34" y="226" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">7</text>
  <g>
    <path d="M81.2,201.7 L80,209.8 L78.8,214.7" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M80,216.6 L84.3,227.1 L78.1,235.2 L80.6,237" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="80" y1="216.6" x2="81.2" y2="201.7" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
    <circle cx="81.9" cy="196.1" r="4.3" fill="currentColor"/>
    <path d="M80,216.6 L80.6,229 L80,240.8 L83.7,242" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M81.2,201.7 L81.9,209.8 L82.5,214.7" fill="none" stroke="var(--accent-color)" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <text x="104" y="226" font-size="11" font-weight="700" fill="currentColor">통과</text>
  <rect x="42" y="320" width="8" height="8" fill="currentColor"/>
  <text x="34" y="328" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">13</text>
  <g>
    <path d="M81.2,305.6 L77.5,313 L74.4,318.6" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M80,320.4 L85.6,331.6 L89.9,342.8 L93.6,340.9" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="80" y1="320.4" x2="81.2" y2="305.6" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
    <circle cx="81.9" cy="300" r="4.3" fill="currentColor"/>
    <path d="M80,320.4 L75.7,332.2 L71.3,341.5 L74.4,344" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M81.2,305.6 L85,313 L88.1,318" fill="none" stroke="var(--accent-color)" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <text x="104" y="328" font-size="11" font-weight="700" fill="currentColor">반대 접지</text>
  <rect x="42" y="422" width="8" height="8" fill="currentColor"/>
  <text x="34" y="430" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">19</text>
  <g>
    <path d="M81.2,405.7 L81.9,413.8 L82.5,418.7" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M80,420.6 L80.6,433 L80,444.8 L83.7,446" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="80" y1="420.6" x2="81.2" y2="405.7" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
    <circle cx="81.9" cy="400.1" r="4.3" fill="currentColor"/>
    <path d="M80,420.6 L84.3,431.1 L78.1,439.2 L80.6,441" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M81.2,405.7 L80,413.8 L78.8,418.7" fill="none" stroke="var(--accent-color)" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <text x="104" y="430" font-size="11" font-weight="700" fill="currentColor">반대 통과</text>
  <rect x="42" y="524" width="8" height="8" fill="currentColor"/>
  <text x="34" y="532" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">25</text>
  <g>
    <path d="M81.2,509.6 L85,517 L88.1,522" fill="none" stroke="currentColor" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M80,524.4 L75.7,536.2 L71.3,545.5 L74.4,548" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <line x1="80" y1="524.4" x2="81.2" y2="509.6" stroke="currentColor" stroke-width="3.8" stroke-linecap="round"/>
    <circle cx="81.9" cy="504" r="4.3" fill="currentColor"/>
    <path d="M80,524.4 L85.6,535.6 L89.9,546.8 L93.6,544.9" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
    <path d="M81.2,509.6 L77.5,517 L74.4,522.6" fill="none" stroke="var(--accent-color)" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round"/>
  </g>
  <text x="104" y="532" font-size="11" font-weight="700" fill="currentColor">접지 (1과 같음)</text>
  <path d="M46,166 L51,171 L46,176 L41,171 Z" fill="var(--accent-color)"/>
  <text x="34" y="175" text-anchor="end" font-size="11" fill="var(--text-light)">4</text>
  <text x="104" y="175" font-size="11" fill="var(--text-light)">내려앉음 (중간)</text>
  <path d="M46,268 L51,273 L46,278 L41,273 Z" fill="var(--accent-color)"/>
  <text x="34" y="277" text-anchor="end" font-size="11" fill="var(--text-light)">10</text>
  <text x="104" y="277" font-size="11" fill="var(--text-light)">올라섬 (중간)</text>
  <path d="M46,370 L51,375 L46,380 L41,375 Z" fill="var(--accent-color)"/>
  <text x="34" y="379" text-anchor="end" font-size="11" fill="var(--text-light)">16</text>
  <text x="104" y="379" font-size="11" fill="var(--text-light)">내려앉음 (중간)</text>
  <path d="M46,472 L51,477 L46,482 L41,477 Z" fill="var(--accent-color)"/>
  <text x="34" y="481" text-anchor="end" font-size="11" fill="var(--text-light)">22</text>
  <text x="104" y="481" font-size="11" fill="var(--text-light)">올라섬 (중간)</text>
  <path d="M238,120 C233,128.5 201.3,154 208,171 C214.7,188 263,205 278,222 C293,239 304.7,256 298,273 C291.3,290 253,307 238,324 C223,341 201.3,358 208,375 C214.7,392 263,409 278,426 C293,443 304.7,460 298,477 C291.3,494 248,519.5 238,528" fill="none" stroke="var(--accent-color)" stroke-width="2.2"/>
  <rect x="234.5" y="116.5" width="7" height="7" fill="currentColor"/>
  <path d="M208,167 L212,171 L208,175 L204,171 Z" fill="var(--accent-color)"/>
  <rect x="274.5" y="218.5" width="7" height="7" fill="currentColor"/>
  <path d="M298,269 L302,273 L298,277 L294,273 Z" fill="var(--accent-color)"/>
  <rect x="234.5" y="320.5" width="7" height="7" fill="currentColor"/>
  <path d="M208,371 L212,375 L208,379 L204,375 Z" fill="var(--accent-color)"/>
  <rect x="274.5" y="422.5" width="7" height="7" fill="currentColor"/>
  <path d="M298,473 L302,477 L298,481 L294,477 Z" fill="var(--accent-color)"/>
  <rect x="234.5" y="524.5" width="7" height="7" fill="currentColor"/>
  <rect x="12" y="564" width="296" height="48" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <rect x="22" y="576" width="8" height="8" fill="currentColor"/>
  <text x="38" y="584" font-size="11" fill="currentColor">키 포즈를 계단식으로 먼저: 걸음이 읽히나?</text>
  <path d="M26,593 L31,598 L26,603 L21,598 Z" fill="var(--accent-color)"/>
  <text x="38" y="602" font-size="11" fill="currentColor">읽힌 뒤에 중간 포즈를 베지어로 얹는다</text>
</svg>
<figcaption>이 커리큘럼의 출발 가설인 프레임 배치. 키 포즈(네모)를 먼저 잡고 중간 포즈(마름모)를 나중에 얹으면, 골반은 접지 뒤에 내려앉고 통과 뒤에 올라선다.</figcaption>
</figure>

| 단계 | 프레임(24fps, 1초 주기) | 하는 일 | 보간 |
| --- | --- | --- | --- |
| 1. 키 포즈 | 1, 7, 13, 19, 25 | 접지·통과·반대 접지·반대 통과·처음과 같은 접지 | 계단식(Constant) |
| 2. 중간 포즈 | 4, 16 / 10, 22 | 내려앉음(골반 낮게), 올라섬(골반 높게) | 베지어 |
| 3. 다듬기 | 전체 | 팔 흔들림의 지연, 발이 미끄러지지 않는지 | 그래프 에디터 |

이 표의 프레임 배치는 이 커리큘럼의 출발 가설입니다. 캐릭터의 성격에 따라 주기를 늘리거나 줄입니다.

## 개념: 같은 포즈, 다른 타이밍

접지와 통과 포즈가 같아도 프레임 사이의 거리가 달라지면 다른 동작이 됩니다. 걷기는 24프레임(1초)에 두 걸음이고, 달리기는 16프레임(0.667초)에 두 걸음입니다. 달리기는 포즈 자체도 다릅니다. 팔을 크게 흔들고, 몸이 앞으로 기울고, 두 발이 모두 땅에서 떨어지는 **공중 구간**이 생깁니다. 이 모듈의 테스트 리그는 다리·팔·골반만 움직이므로 몸 기울임은 넣지 않았습니다. 척추 키를 더해 보는 것은 연습으로 남깁니다. 대기는 반대로 느립니다. 60프레임(2.5초) 동안 가슴이 한 번 오르내릴 뿐이고, 키 포즈 사이의 변화가 작아서 몇 도의 차이가 생명감을 만듭니다.

| 클립 | 길이 | 키 포즈 간격 | 포즈의 특징 | 용도 |
| --- | --- | --- | --- | --- |
| `Idle` | 60프레임(2.5초) | 30프레임 | 골반 1cm, 척추 3도의 호흡 | 가장 오래 보이는 클립. 변화가 작을수록 오래 봐도 거슬리지 않는다 |
| `Walk` | 24프레임(1초) | 6프레임 | 접지·통과, 팔 20도 흔들림 | 기본 이동 |
| `Run` | 16프레임(0.667초) | 4프레임 | 다리를 40도까지 벌림, 팔 45도, 통과 포즈에서 골반이 가장 높음(공중 구간에 해당) | 빠른 이동 |

이 표의 프레임과 각도는 이 커리큘럼의 출발 가설입니다. 캐릭터의 키와 성격에 따라 길이를 바꾸되 **주기의 처음과 끝 포즈가 같아야** 루프가 이음매 없이 이어집니다. 걷기를 25프레임까지 키를 넣고 24프레임을 한 주기로 쓰는 것이 그 이유입니다.

## 개념: 제자리 클립과 루트 모션

걷기 클립이 캐릭터를 실제로 앞으로 옮기는지에 따라 두 가지 방식이 있습니다.

| 방식 | 클립 안의 이동 | 이동은 누가 하나 | 잘 맞는 곳 | 약점 |
| --- | --- | --- | --- | --- |
| 제자리(in-place) | 없음. 발만 앞뒤로 휘두름 | 게임 코드가 루트를 속도 × 시간만큼 옮김 | 플레이어 입력으로 속도가 계속 변하는 이동 | 속도와 발놀림이 안 맞으면 발이 미끄러짐 |
| 루트 모션 | `root` 뼈가 앞으로 이동 | 클립 자체 | 점프 공격, 구르기처럼 이동 거리까지 연출된 동작 | 속도를 마음대로 못 바꿈. 물리 충돌과 따로 놂 |

이 커리큘럼은 이동 클립(`Walk`·`Run`)은 제자리로, 이동이 연출의 일부인 공격 액션은 M6b에서 루트 모션으로 만듭니다. 이 모듈의 Blender 스크립트는 두 방식을 모두 내보낼 수 있습니다. 기본은 제자리이고 `--root-motion`을 붙이면 `root` 뼈에 선형 이동 키가 들어갑니다.

**발 미끄러짐(foot slide)** 은 발이 땅에 닿아 있는 동안 땅 위에서 움직이는 현상입니다. 제자리 클립에서 닿은 발은 몸 기준으로 뒤로 쓸려 갑니다. 그 쓸림 속도가 루트의 이동 속도와 같으면 발은 땅에 고정되어 보입니다. 그래서 이 모듈은 두 가지를 잽니다.

1. **지면 속도.** 접지 프레임에서 반대 접지 프레임까지 닿은 발이 몸 기준으로 움직인 거리를 시간으로 나눈 값입니다. 제자리 클립을 이 속도로 옮길 때 발이 안 미끄러집니다.
2. **남은 미끄러짐.** 그 속도로 루트를 옮겼을 때 닿은 발의 월드 위치가 접지 구간에서 얼마나 흔들리는지(최대와 최소의 차)입니다. 다리가 회전만으로 움직이면 발 궤적이 호를 그리기 때문에 0이 되지 않습니다.

이 모듈의 흐름은 다음과 같습니다. 각 단계 아래 줄은 그 단계를 확인하는 방법입니다.

```mermaid
flowchart TB
    subgraph BL["Blender"]
        KP["키 포즈 (계단식)<br/>검증: 1·13프레임 왼발 위치"] --> BD["중간 포즈 (베지어)"]
        BD --> CK["지면 속도 · 발 미끄러짐 계산<br/>검증: 걷기·달리기 mm 출력"]
        CK --> NLA["NLA에 액션 쌓기<br/>Idle · Walk · Run"]
        NLA --> EX["glTF 내보내기<br/>검증: 클립 이름과 길이"]
    end
    subgraph TJ["three.js"]
        MX["AnimationMixer 크로스페이드<br/>검증: 속도 → 클립 선택"] --> TS["timeScale = 속도 ÷ 지면 속도<br/>루트를 속도 × dt만큼 이동"]
        TS --> SL["Node에서 발 미끄러짐 재측정<br/>검증: Blender 숫자와 일치"]
    end
    EX --> MX
```

## 실습 1: Blender에서 손키 걷기·달리기·대기 클립 만들기

손으로 키를 넣는 감각을 먼저 익히고, 같은 과정을 스크립트로 재현합니다. 스크립트는 정답이 아니라 **비교 기준**입니다. 내 캐릭터의 리그에 같은 순서로 직접 키를 넣고, 스크립트 결과와 나란히 재생해 봅니다.

1. 포즈 모드에서 골반·허벅지·정강이·팔 뼈만 보이게 하고, 타임라인을 24fps, 1~25프레임으로 둡니다. 키 생성 보간을 Preferences > Animation > F-Curves에서 **Constant**로 바꿉니다.
2. 1프레임에 접지 포즈를 잡고 `I`로 회전 키를 넣습니다. 7프레임에 통과, 13·19프레임에 좌우를 바꾼 포즈(포즈 복사 후 `Shift+Ctrl+V`로 반전 붙여넣기), 25프레임에 1프레임과 같은 포즈를 넣습니다.
3. 재생해서 포즈만으로 걸음이 읽히는지 봅니다. 읽히지 않으면 중간 프레임을 넣지 말고 키 포즈를 고칩니다.
4. Graph Editor나 Dope Sheet에서 기존 키를 모두 선택(`A`)하고 `T` > **Bezier**로 보간을 바꿉니다. Preferences의 기본값만 되돌리면 이미 넣은 Constant 키는 계속 계단식으로 움직입니다. 그다음 Preferences의 키 생성 보간도 Bezier로 되돌리고 4·16프레임에 골반을 낮춘 내려앉음, 10·22프레임에 골반을 올린 올라섬을 넣습니다.
5. 달리기는 같은 순서로 1·5·9·13·17프레임에 접지·통과·반대 접지·반대 통과·처음과 같은 접지를 넣습니다. 걷기보다 다리를 더 벌리고 팔을 더 흔듭니다.
6. 액션 에디터에서 액션 이름을 `Walk`로 바꾸고 **Push Down**으로 NLA에 쌓습니다. `Run`, `Idle`도 같은 방법으로 만듭니다. Blender 매뉴얼은 액션이 오브젝트의 활성 액션이거나 NLA 트랙에 쌓여 있어야 내보내지고, 여러 액션을 내보내려면 반드시 쌓아 두라고 말합니다([비HoYo 공식] [glTF 2.0 애드온 문서(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)).
7. 몸 메시를 복제해 면 수를 줄인 `Body_LOD1`을 만들고, 두 메시 모두 같은 아마추어에 묶습니다. 이 LOD는 M6b의 성능 측정에서 씁니다.

아래 스크립트는 테스트용 아마추어(`root`, 골반, 척추, 머리, 머리카락 3마디, 다리, 팔)와 두 단계 LOD 메시를 만들고, 위 순서대로 키를 넣어 GLB와 `.blend`로 내보냅니다. 내보내기 전에 걷기와 달리기의 **지면 속도와 발 미끄러짐**을 계산해 출력합니다. `--blocking`은 계단식 키 포즈만 넣고(중간 포즈 없음, 이때 미끄러짐 숫자는 의미가 없습니다), `--root-motion`은 `root` 뼈에 전진 이동 키를 더합니다. Blender 5.3에서 백그라운드로 실행해 확인했습니다. 장면을 비우는 `read_factory_settings` 줄을 `if bpy.app.background:`로 감싼 것은 열려 있는 Blender에서 실행하면 저장하지 않은 장면이 지워지기 때문입니다.

```bash
blender --factory-startup -b --python walk_rig.py -- /tmp/walk_rig.glb
blender --factory-startup -b --python walk_rig.py -- /tmp/walk_rootmotion.glb --root-motion
blender --factory-startup -b --python walk_rig.py -- /tmp/walk_blocking.glb --blocking
```

```python
import sys, math
import bpy, bmesh
from mathutils import Vector

args = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else ["//walk_rig.glb"]
out, blocking, root_motion = args[0], "--blocking" in args, "--root-motion" in args
if bpy.app.background:
    bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene
scene.render.fps = 24

BONES = {  # name: (head, tail, parent)
    "root": ((0, 0, 0.0), (0, 0, 0.2), None),
    "hips": ((0, 0, 0.90), (0, 0, 1.05), "root"),
    "spine": ((0, 0, 1.05), (0, 0, 1.35), "hips"),
    "head": ((0, 0, 1.35), (0, 0, 1.60), "spine"),
    "hair_1": ((0, 0.09, 1.55), (0, 0.13, 1.42), "head"),
    "hair_2": ((0, 0.13, 1.42), (0, 0.15, 1.30), "hair_1"),
    "hair_3": ((0, 0.15, 1.30), (0, 0.16, 1.18), "hair_2"),
}
for s, x in (("L", 0.1), ("R", -0.1)):
    BONES[f"thigh.{s}"] = ((x, 0, 0.90), (x, 0, 0.50), "hips")
    BONES[f"shin.{s}"] = ((x, 0, 0.50), (x, 0, 0.08), f"thigh.{s}")
    BONES[f"arm.{s}"] = ((x * 1.8, 0, 1.32), (x * 1.8, 0, 0.95), "spine")

arm_data = bpy.data.armatures.new("Rig")
rig = bpy.data.objects.new("Rig", arm_data)
scene.collection.objects.link(rig)
bpy.context.view_layer.objects.active = rig
bpy.ops.object.mode_set(mode="EDIT")
for name, (h, t, parent) in BONES.items():
    eb = arm_data.edit_bones.new(name)
    eb.head, eb.tail = h, t
    if parent:
        eb.parent = arm_data.edit_bones[parent]
        eb.use_connect = Vector(h) == arm_data.edit_bones[parent].tail
bpy.ops.object.mode_set(mode="OBJECT")

def body_mesh(name, segments):
    bm = bmesh.new()
    me = bpy.data.meshes.new(name)
    ob = bpy.data.objects.new(name, me)
    scene.collection.objects.link(ob)
    index = {}
    for bone, (h, t, _) in BONES.items():
        if bone == "root":
            continue
        h, t = Vector(h), Vector(t)
        r = 0.035 if bone.startswith("hair") else (0.12 if bone in ("hips", "spine", "head") else 0.05)
        made = bmesh.ops.create_cone(bm, cap_ends=True, segments=segments, radius1=r, radius2=r * 0.85, depth=(t - h).length)
        rot = (t - h).to_track_quat("Z", "Y").to_matrix().to_4x4()
        bmesh.ops.transform(bm, matrix=rot, verts=made["verts"])
        bmesh.ops.translate(bm, vec=(h + t) / 2, verts=made["verts"])
        bm.verts.index_update()
        index[bone] = [v.index for v in made["verts"]]
    bm.to_mesh(me)
    bm.free()
    for bone, ids in index.items():
        ob.vertex_groups.new(name=bone).add(ids, 1.0, "REPLACE")
    ob.parent = rig
    ob.modifiers.new("Armature", "ARMATURE").object = rig
    return ob

lod0 = body_mesh("Body_LOD0", 24)
lod1 = body_mesh("Body_LOD1", 8)
for ob in (lod0, lod1):
    print(f"{ob.name}: {sum(len(p.vertices) - 2 for p in ob.data.polygons)} triangles")

def mirrored(pose):
    swap = {".L": ".R", ".R": ".L"}
    return {(k[:-2] + swap[k[-2:]] if k[-2:] in swap else k): v for k, v in pose.items()}

WALK_CONTACT = {"hips_z": -0.02, "thigh.L": 25, "shin.L": 0, "thigh.R": -20, "shin.R": -10, "arm.L": -20, "arm.R": 20}
WALK_PASSING = {"hips_z": 0.02, "thigh.L": -5, "shin.L": -5, "thigh.R": 15, "shin.R": -45, "arm.L": 0, "arm.R": 0}
RUN_CONTACT = {"hips_z": -0.03, "thigh.L": 40, "shin.L": -5, "thigh.R": -35, "shin.R": -70, "arm.L": -45, "arm.R": 45}
RUN_PASSING = {"hips_z": 0.06, "thigh.L": -10, "shin.L": -10, "thigh.R": 20, "shin.R": -90, "arm.L": 0, "arm.R": 0}

CLIPS = {
    "Walk": [(1, WALK_CONTACT), (7, WALK_PASSING), (13, mirrored(WALK_CONTACT)), (19, mirrored(WALK_PASSING)), (25, WALK_CONTACT)]
            + ([] if blocking else [(4, {"hips_z": -0.05}), (10, {"hips_z": 0.04}), (16, {"hips_z": -0.05}), (22, {"hips_z": 0.04})]),
    "Run": [(1, RUN_CONTACT), (5, RUN_PASSING), (9, mirrored(RUN_CONTACT)), (13, mirrored(RUN_PASSING)), (17, RUN_CONTACT)],
    "Idle": [(1, {"hips_z": 0.0, "spine": 0}), (31, {"hips_z": -0.01, "spine": 3}), (61, {"hips_z": 0.0, "spine": 0})],
}
STANCE = {"Walk": (1, 13), "Run": (1, 9)}  # left foot on the ground from contact to the opposite contact

def key_pose(frame, pose):
    for key, value in pose.items():
        if key == "hips_z":
            pb = rig.pose.bones["hips"]
            pb.location = (0, value, 0)
            pb.keyframe_insert("location", frame=frame)
            continue
        pb = rig.pose.bones[key]
        pb.rotation_mode = "XYZ"
        sign = -1 if BONES[key][1][2] < BONES[key][0][2] else 1  # positive degrees always swing toward the front (-Y)
        pb.rotation_euler = (math.radians(sign * value), 0, 0)
        pb.keyframe_insert("rotation_euler", frame=frame)

def foot_y(action, frame):
    rig.animation_data.action = action
    scene.frame_set(frame)
    return (rig.matrix_world @ rig.pose.bones["shin.L"].tail).y

def set_interpolation(action, interpolation, bone=None):
    for strip in action.layers[0].strips:
        for bag in strip.channelbags:
            for fc in bag.fcurves:
                if bone is None or fc.data_path.startswith(f'pose.bones["{bone}"]'):
                    for kp in fc.keyframe_points:
                        kp.interpolation = interpolation

rig.animation_data_create()
actions = {}
for clip, keys in CLIPS.items():
    action = bpy.data.actions.new(clip)
    rig.animation_data.action = action
    for frame, pose in sorted(keys, key=lambda k: k[0]):
        key_pose(frame, pose)
    if blocking:
        set_interpolation(action, "CONSTANT")
    actions[clip] = action

# Foot-slide check: while the left foot is planted, the in-place foot sweeps backward.
# A root that travels at that sweep speed cancels it; what is left over is the slide.
speeds = {}
for clip, (f0, f1) in STANCE.items():
    action = actions[clip]
    speed = (foot_y(action, f1) - foot_y(action, f0)) / ((f1 - f0) / scene.render.fps)
    speeds[clip] = speed
    world = [foot_y(action, f) - speed * (f - f0) / scene.render.fps for f in range(f0, f1 + 1)]
    print(f"{clip}: ground speed {speed:.3f} m/s, stance foot slide {1000 * (max(world) - min(world)):.0f} mm")

if root_motion:
    for clip, action in actions.items():
        if clip not in speeds:
            continue
        keys = CLIPS[clip]
        end = max(f for f, _ in keys)
        rig.animation_data.action = action
        pb = rig.pose.bones["root"]
        pb.location = (0, 0, 0)
        pb.keyframe_insert("location", frame=1)
        pb.location = (0, 0, speeds[clip] * (end - 1) / scene.render.fps)  # bone-local +Z is world -Y, the forward axis
        pb.keyframe_insert("location", frame=end)
        set_interpolation(action, "LINEAR", bone="root")
        f0, f1 = STANCE[clip]
        world = [foot_y(action, f) for f in range(f0, f1 + 1)]
        print(f"{clip} with root motion: planted foot world y spread {1000 * (max(world) - min(world)):.0f} mm")

for clip, action in actions.items():
    track = rig.animation_data.nla_tracks.new()
    track.name = clip
    track.strips.new(clip, 1, action)
rig.animation_data.action = None

bpy.ops.export_scene.gltf(filepath=out, export_format="GLB", export_animations=True,
                          export_animation_mode="ACTIONS", export_anim_slide_to_zero=True)
print("exported", out)
if bpy.app.background:
    bpy.ops.wm.save_as_mainfile(filepath=out.rsplit(".", 1)[0] + ".blend")
```

실행하면 두 LOD의 삼각형 수와 걷기·달리기의 지면 속도, 닿은 발의 남은 미끄러짐이 나옵니다(`--root-motion`에는 루트를 실제로 움직인 뒤 월드에서 다시 잰 줄이 더해집니다).

```text
Body_LOD0: 1104 triangles
Body_LOD1: 336 triangles
Walk: ground speed 1.387 m/s, stance foot slide 162 mm
Run: ground speed 3.399 m/s, stance foot slide 304 mm
```

```text
Walk with root motion: planted foot world y spread 162 mm
Run with root motion: planted foot world y spread 304 mm
```

두 번째 블록이 첫 블록과 같다는 점이 중요합니다. 손으로 낸 지면 속도를 루트에 그대로 먹이면 월드에서 잰 미끄러짐도 같습니다. 제자리 클립을 코드로 옮기는 방식을 믿어도 된다는 뜻입니다.

GLB의 JSON을 읽어 확인하면 `Idle` 2.500초, `Walk` 1.000초, `Run` 0.667초이고, `--root-motion`에서는 `Walk`의 `root` 이동이 1.387, `Run`이 2.266(속도 × 주기)으로 들어 있습니다. `export_anim_slide_to_zero`를 켜지 않으면 1프레임에서 시작한 클립이 0.042초(1/24초) 늦게 시작해 걷기 루프의 이음매가 한 프레임 멈칫합니다. 내보내기는 키를 프레임마다 다시 샘플링하므로, 계단식 보간은 Blender 안에서 포즈를 검토하는 단계로만 씁니다.

**이 글의 초판 스크립트를 고친 곳.** 초판은 계단식 키 포즈를 Preferences의 키 생성 보간 값에 기대어 만들었습니다. Blender 5.3 백그라운드 실행에서는 `keyframe_insert`가 그 값을 따르지 않아 `--blocking` 클립의 키가 모두 BEZIER였습니다(키 보간을 읽어서 확인). 지금 스크립트는 키를 넣은 뒤 액션의 f-커브 보간을 직접 바꿉니다. 5.x의 레이어드 액션 구조(`action.layers[0].strips[*].channelbags`)를 쓰므로 4.x에서는 `action.fcurves`로 바꿔야 합니다.

### 발 미끄러짐을 고쳐 보기

162mm는 걷기 한 걸음에서 닿은 발이 땅 위에서 흔들리는 폭입니다. 숫자가 크다는 것만 알아서는 부족하고, 포즈를 바꾸면 숫자가 어떻게 변하는지 봐야 합니다. `WALK_PASSING`의 `thigh.L`만 바꿔 같은 스크립트를 돌린 결과입니다(한 번의 기록).

| 통과 포즈의 `thigh.L`(도) | -5(기본) | 5 | 15 | 25 |
| --- | --- | --- | --- | --- |
| 걷기 남은 미끄러짐(mm) | 162 | 124 | 203 | 324 |

통과 포즈에서 닿은 다리의 각도를 약간 앞으로 두면 미끄러짐이 줄고, 더 앞으로 가면 다시 커집니다. 닿은 발은 몸 아래를 지나는 구간에서 거의 직선으로 움직여야 하는데, 허벅지·정강이를 회전만으로 움직이는 이 리그에서는 발 궤적이 호를 그리므로 0은 만들기 어렵습니다(추정). 124mm 아래로 가려면 접지~통과 사이에 키를 더 넣거나, 발을 땅에 고정하는 IK를 쓰는 것이 일반적인 해법입니다. 이 커리큘럼의 리그는 FK만 다루므로 여기서는 **측정하고, 좋은 쪽으로 한 번 고치고, 숫자가 줄었는지 확인하는 것**까지를 요구합니다.

## 실습 2: three.js에서 속도에 맞춰 이동 루프 돌리기

WebGLRenderer 기준이며, three.js r187에서 확인했습니다. Vite 같은 번들러로 `three`를 설치해 씁니다. Blender에서 내보낸 `walk_rig.glb`(제자리 클립)를 읽어 다음을 합니다.

1. **클립 전환.** `AnimationMixer`는 오브젝트 하나의 애니메이션 플레이어이고, `clipAction`은 같은 클립에 대해 항상 같은 액션을 돌려줍니다([비HoYo 공식] [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html)). `crossFadeTo`는 현재 액션을 줄이고 다음 액션을 키우는 전환입니다([비HoYo 공식] [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html)). 공식 예제 [skinning blending](https://threejs.org/examples/webgl_animation_skinning_blending.html)도 대기·걷기·달리기 가중치를 섞습니다.
2. **속도에서 클립으로.** 속도가 0.1m/s 미만이면 `Idle`, 2.4m/s 미만이면 `Walk`, 그 이상이면 `Run`입니다(경계값은 출발 가설). 선택한 클립의 `timeScale`을 `속도 ÷ 지면 속도`로 두면 발놀림이 이동 속도를 따라갑니다. 속도가 경계 근처에서 흔들리면 클립이 매 프레임 바뀌므로, 실제 게임에서는 경계에 여유(히스테리시스)를 둡니다.
3. **이동.** 클립은 제자리이므로 루트를 `속도 × dt`만큼 직접 옮깁니다. Blender의 앞(-Y)은 glTF에서 +Z입니다.

`locomotion.js`입니다. M6b에서 이 파일에 2차 움직임과 액션을 더합니다.

```js
import * as THREE from 'three';
import * as SkeletonUtils from 'three/addons/utils/SkeletonUtils.js';

export const GAIT = { Walk: 1.387, Run: 3.399 };
const WALK_TO_RUN = 2.4;
const IDLE_BELOW = 0.1;

export function makeCharacter(gltf) {
  const root = SkeletonUtils.clone(gltf.scene);
  const mixer = new THREE.AnimationMixer(root);
  const actions = Object.fromEntries(gltf.animations.map((clip) => [clip.name, mixer.clipAction(clip)]));
  const character = { root, mixer, actions, current: null, speed: 0 };
  play(character, 'Idle', 0);
  return character;
}

export function play(character, name, fade = 0.25) {
  const next = character.actions[name];
  if (character.current === next) return;
  next.reset().setEffectiveWeight(1).play();
  if (character.current) character.current.crossFadeTo(next, fade, false);
  character.current = next;
}

export function setSpeed(character, speed) {
  character.speed = speed;
  const name = speed < IDLE_BELOW ? 'Idle' : speed < WALK_TO_RUN ? 'Walk' : 'Run';
  play(character, name, 0.2);
  if (name !== 'Idle') character.actions[name].timeScale = speed / GAIT[name];
}

export function updateCharacter(character, dt) {
  character.mixer.update(dt);
  character.root.translateZ(character.speed * dt);
}
```

`main.js`는 키 `0`·`1`·`2`로 속도를 정하고 `+`·`-`로 0.25씩 조절하는 최소 장면입니다. 이 코드는 `node --check`로 문법만 확인했고 브라우저 렌더링은 확인하지 않았습니다.

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { GAIT, makeCharacter, setSpeed, updateCharacter } from './locomotion.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(1280, 720);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xbfd8e8);
scene.add(new THREE.HemisphereLight(0xffffff, 0x667788, 2));
scene.add(new THREE.GridHelper(200, 200));
const camera = new THREE.PerspectiveCamera(40, 1280 / 720, 0.1, 100);

const gltf = await new GLTFLoader().loadAsync('walk_rig.glb');
const hero = makeCharacter(gltf);
scene.add(hero.root);

let target = 0;
const KEYS = { 0: 0, 1: GAIT.Walk, 2: GAIT.Run };
addEventListener('keydown', (e) => {
  if (e.key in KEYS) target = KEYS[e.key];
  if (e.key === '+') target += 0.25;
  if (e.key === '-') target = Math.max(0, target - 0.25);
  setSpeed(hero, target);
});

let last = performance.now();
renderer.setAnimationLoop((now) => {
  const dt = Math.min((now - last) / 1000, 0.1);
  last = now;
  updateCharacter(hero, dt);
  camera.position.set(4, 1.6, hero.root.position.z - 1);
  camera.lookAt(0, 1, hero.root.position.z + 1);
  renderer.render(scene, camera);
});
```

### Node에서 발 미끄러짐 다시 재기

Blender 안에서 잰 숫자가 three.js에서도 같은지 확인합니다. three.js는 GLB를 Node에서 파싱할 수 있으므로(텍스처가 없는 GLB 기준) 브라우저 없이 같은 코드(`locomotion.js`)를 돌려 닿은 발의 월드 위치를 읽습니다. 정강이 뼈 끝(꼬리)은 뼈 로컬 +Y 방향으로 0.42m 떨어진 점으로 잡았습니다.

```js
import fs from 'node:fs';
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { makeCharacter, play, setSpeed, updateCharacter, GAIT } from './locomotion.js';

const FPS = 24;
const STANCE = { Walk: 13, Run: 9 };
const file = fs.readFileSync(process.argv[2]);
const buffer = file.buffer.slice(file.byteOffset, file.byteOffset + file.byteLength);
const gltf = await new GLTFLoader().parseAsync(buffer, '');

const foot = new THREE.Vector3();
for (const clip of ['Walk', 'Run']) {
  const c = makeCharacter(gltf);
  c.actions.Idle.stop();
  c.current = null;
  play(c, clip, 0);
  setSpeed(c, GAIT[clip]);
  c.mixer.update(0);
  const shin = c.root.getObjectByName('shinL');
  const zs = [];
  for (let k = 0; k < STANCE[clip]; k++) {
    c.root.updateMatrixWorld(true);
    zs.push(shin.localToWorld(foot.set(0, 0.42, 0)).z);
    updateCharacter(c, 1 / FPS);
  }
  console.log(`${clip}: speed ${GAIT[clip]} m/s, planted foot z spread ${(1000 * (Math.max(...zs) - Math.min(...zs))).toFixed(0)} mm, clip ${c.actions[clip].getClip().duration.toFixed(3)} s`);
}
```

```bash
node check-slide.mjs walk_rig.glb
```

```text
Walk: speed 1.387 m/s, planted foot z spread 162 mm, clip 1.000 s
Run: speed 3.399 m/s, planted foot z spread 305 mm, clip 0.667 s
```

Blender의 162mm·304mm와 three.js의 162mm·305mm가 일치합니다. 1mm 차이는 반올림이라고 추정합니다. 이 일치가 이 글에서 확인한 가장 중요한 사실입니다. **측정을 한 번 하고, 다른 환경에서 다시 잰 숫자가 같을 때 비로소 그 숫자를 믿습니다.**

세 가지를 겪으며 기록해 둡니다.

- three.js의 GLTFLoader는 노드 이름에서 `.`을 지웁니다. Blender의 `shin.L`은 three.js에서 `shinL`입니다. 이름으로 뼈를 찾는 코드(M6b의 spring bone, M13의 검사 스크립트)는 이 규칙을 따라야 합니다.
- `makeCharacter`가 `Idle`을 먼저 재생하므로, 검사 코드에서 `Walk`로 바로 시작하려면 `Idle`을 멈추고 `current`를 비워야 합니다. 안 그러면 첫 0.2초가 크로스페이드라 첫 샘플이 걷기 포즈가 아닙니다. 처음에는 이것을 몰라 숫자가 틀렸습니다.
- 제자리 클립을 `translateZ`로 옮기는 방식은 월드 위치를 직접 정하므로 물리나 충돌과 합치기 쉽습니다. 대신 클립의 이동량과 이동 속도가 맞는지 이 검사로 계속 확인해야 합니다.

## 산출물과 완료 기준

- Blender: 키 포즈 먼저 만든 `Walk`·`Run`·`Idle` 액션이 NLA에 쌓인 파일, `root` 뼈가 있는 아마추어, 같은 뼈대를 공유하는 `Body_LOD0`·`Body_LOD1`, 내보낸 GLB와 `.blend`.
- 측정: 걷기와 달리기의 지면 속도와 발 미끄러짐(mm), 포즈를 한 번 고친 뒤의 숫자.
- three.js: 속도에 따라 `Idle`·`Walk`·`Run`을 전환하고 `timeScale`로 발놀림을 맞추는 이동 루프, Node 검사 결과.

- [ ] **손키 애니메이션**: 걷기·달리기·대기, 키 포즈 먼저
- [ ] **이동 루프**: 제자리 클립 + 지면 속도, 발 미끄러짐 측정과 개선

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 얼굴은 Blender 렌더에서 여러 차례 다듬어졌지만 게임 카메라와 화면 크기에서 입은 1~3픽셀에 불과했습니다. 휴대폰 화면에서 표정을 전달한 것은 입이 아니라 눈과 실루엣이었습니다. 몸 동작도 같은 원칙이 적용됩니다. 같은 리뷰(2026-11-21 기준)에서 확인한 `.blend` 어디에도 아마추어가 없었고 게임 속 주인공은 캡슐과 구체였으므로, 걷기 루프를 판단할 대상 자체가 아직 없었습니다. 동작은 Blender 렌더가 아니라 **실제 게임 카메라와 실제 기기**에서 판단해야 하고, 그러려면 이 모듈의 `Walk`처럼 작은 클립 하나라도 리그에 먼저 올려야 합니다.

## 정리

- ZZZ 제작진은 모션 캡처를 일부에만 쓰고 전투 모션 대부분을 손으로 만든다고 말했습니다([공식·보도]).
- 걷기는 접지·통과 키 포즈를 계단식으로 먼저 잡고, 내려앉음·올라섬을 나중에 넣습니다. 같은 포즈라도 프레임 수가 걷기·달리기·대기를 가릅니다.
- 이동 클립은 제자리로 만들고 루트는 코드가 옮깁니다. 지면 속도(접지~반대 접지의 발 이동 ÷ 시간)로 `timeScale`을 정하면 발놀림이 속도를 따라갑니다.
- 발 미끄러짐은 숫자로 잽니다. 이 리그에서는 걷기 162mm, 달리기 304mm였고, 통과 포즈를 한 번 고쳐 124mm까지 줄였습니다. Blender와 three.js에서 같은 숫자가 나왔습니다.
- 여러 액션은 NLA에 쌓아야 glTF로 함께 나갑니다. 노드 이름의 `.`은 three.js에서 사라집니다.

### 다음 학습 (Next Learning)

- 이전: [M5 three.js 커스텀 셰이더로 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html)
- 다음: [M6b 2차 움직임, 액션 연출, 애니메이션 상태 머신](/2026/11/23/hoyo-style-m6b-secondary-motion-action-state-machine.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 제안: F7 **Character-Animation-for-Web**(클립 설계, 리타기팅, 표정 애니메이션)

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 영상**

- ZZZ 공식 채널, [ZTALK, 스토리 연출 비하인드](https://www.youtube.com/watch?v=RC4XoA7dhf0)

**[공식·보도] 인터뷰와 발표 기사**

- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰(Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html)
- 패미통, [ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956)

**[비HoYo 공식] 도구와 표준 문서**

- three.js, [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html), [skinning blending 예제](https://threejs.org/examples/webgl_animation_skinning_blending.html)
- Blender, [glTF 2.0 애드온 문서(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

**찾지 못한 것.** 원신·스타레일·ZZZ의 애니메이션 파이프라인, 리그 구조, 뼈 개수, 클립 길이를 다룬 공식 기술 자료는 찾지 못했습니다. 루트 모션과 제자리 클립의 선택, 발 미끄러짐의 허용 수치에 대한 HoYo 쪽 발언도 찾지 못했으므로 이 글의 해당 설명은 일반적인 제작 관행에 기대어 이 커리큘럼이 정리한 것입니다.
