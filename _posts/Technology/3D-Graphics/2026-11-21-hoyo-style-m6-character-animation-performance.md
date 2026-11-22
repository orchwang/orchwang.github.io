---
layout: post
title: "HoYo-Style 3D M6: 캐릭터 애니메이션과 실시간 성능"
date: 2026-11-21 00:07:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, animation, performance]
published: true
excerpt: "ZZZ 제작진이 말한 '전투 모션 대부분은 손으로'를 출발점 삼아, Blender에서 키 포즈 먼저 걷기·대기·감정 클립을 만들고 three.js의 AnimationMixer 크로스페이드와 three-vrm spring bone으로 움직입니다. 마지막으로 renderer.info와 프레임 시간으로 캐릭터 한 명의 비용을 재는 재현 가능한 측정 절차를 세웁니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="오리지널 캐릭터의 걷기 한 주기를 옆에서 본 다섯 장의 실루엣. 왼쪽부터 1프레임 접지, 7프레임 통과, 13프레임 반대 접지, 19프레임 반대 통과, 25프레임 다시 접지다. 왼쪽 팔다리는 강조색으로 칠해, 1프레임에는 왼발이 앞에 있고 13프레임에는 뒤에 있는 것이 보인다. 오른쪽 위의 작은 성능 패널에는 캐릭터 한 명일 때의 그리기 호출 1과 삼각형 1,104가 적혀 있다. 아래 그래프에는 16.7밀리초 점선(60Hz 화면의 한 프레임)이 있고, CPU 시간 곡선이 그 선보다 훨씬 아래에서 흐른다." viewBox="0 0 320 344" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>걷기 한 주기와 그 비용 — 손으로 잡은 키 포즈, 숫자로 잰 프레임 시간</title>
  <text x="12" y="26" font-size="14" font-weight="700" fill="currentColor">걷기 한 주기와 그 비용</text>
  <text x="12" y="45" font-size="11" fill="var(--text-light)">손으로 잡은 포즈, 숫자로 잰 비용</text>
  <rect x="200" y="8" width="108" height="50" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2"/>
  <text x="208" y="28" font-size="11" fill="currentColor">그리기 호출 <tspan font-weight="700">1</tspan></text>
  <text x="208" y="47" font-size="11" fill="currentColor">삼각형 <tspan font-weight="700">1,104</tspan></text>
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
  <rect x="12" y="222" width="296" height="110" rx="4" fill="var(--bg-sunken)" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.2"/>
  <line x1="20" y1="256" x2="300" y2="256" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="6 4"/>
  <text x="300" y="248" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">16.7ms · 60Hz 화면의 한 프레임</text>
  <polyline points="20,305.7 30,309.1 40,307.5 50,303.1 60,301.7 70,304.3 80,305.9 90,303.2 100,299.4 110,299.8 120,304.2 130,306.9 140,305 150,302.5 160,304 170,307.9 180,308.5 190,304.5 200,300.8 210,301.7 220,304.8 230,304.7 240,301.1 250,299.4 260,302.7 270,307.2 280,307.4 290,304.2 300,302.9" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/>
  <text x="20" y="290" font-size="11" fill="currentColor">CPU 시간 (갱신 + 그리기 제출)</text>
  <text x="300" y="325" text-anchor="end" font-size="11" fill="var(--text-light)">프레임 →</text>
</svg>
<figcaption>걷기는 접지와 통과 키 포즈로 읽히고, 그 움직임의 비용은 그리기 호출·삼각형·프레임 시간으로 잰다. 패널 숫자는 본문 측정표의 캐릭터 1명 행이다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M5 three.js 커스텀 셰이더로 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html) · 다음: [M7 월드·레벨 디자인, 레이아웃과 랜드마크](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)

## 이 모듈에서 할 일

M5까지 만든 캐릭터는 아직 멈춰 있습니다. 툰 셰이딩이 아무리 좋아도 걸음이 어색하면 캐릭터는 인형처럼 보입니다. 반대로 움직임이 좋아도 휴대폰에서 프레임이 끊기면 그 움직임은 전달되지 않습니다. 이 모듈은 두 문제를 한 번에 다룹니다. **손으로 만든 움직임**과 **측정한 비용**입니다.

M6는 캐릭터 트랙(M1~M6)의 마지막 모듈입니다. 여기서 정한 "캐릭터 한 명의 예산"은 M12에서 월드의 비용과 합쳐지고, M13 캡스톤의 측정 보고서로 이어집니다. 월드의 비용(지형, 식생, 스트리밍)은 이 모듈에서 다루지 않습니다.

## 학습 목표

1. 걷기 주기를 **키 포즈 먼저**(접지와 통과) 잡고, 그 위에 중간 포즈(내려앉음과 올라섬)를 얹는 순서를 설명하고 Blender에서 직접 해 본다.
2. 여러 액션을 NLA에 쌓아(Push Down) glTF 하나에 걷기·대기·감정 클립으로 내보낸다.
3. three.js `AnimationMixer`로 클립을 재생하고 `crossFadeTo`로 끊김 없이 전환하며, 한 번만 도는 감정 클립이 끝나면 대기로 돌아가게 만든다.
4. 머리카락 뼈 사슬에 `@pixiv/three-vrm`의 spring bone을 붙여 2차 움직임을 만든다.
5. `renderer.info`와 프레임 간격·CPU 시간으로 성능 패널을 만들고, **같은 조건에서 반복할 수 있는 측정 절차**로 인원별(1·3·5명), LOD 전후, 외곽선 전후의 표를 채운다.
6. 측정한 숫자가 무엇에 막혀 있는지(주사율, CPU, GPU, 화면 밖 컬링) 설명한 뒤에만 그 숫자로 예산을 정한다.

## 개념: HoYo는 움직임을 어떻게 만든다고 말했나

호요버스는 애니메이션 파이프라인을 기술 발표로 공개하지 않았습니다. 확인한 자료는 인터뷰와 공식 영상 설명입니다.

- ZZZ 디자인·애니메이션 팀은 모션 캡처를 일부 대기 동작과 NPC에만 쓰고, **전투 모션 대부분은 직접 만든다**고 말했습니다. 애니메이터가 직접 포즈를 연기해 참고 자료로 씁니다([공식·보도] [Game*Spark, ZZZ 디자인·애니메이션 팀 인터뷰](https://www.gamespark.jp/article/2024/12/11/147674.html)).
- 같은 인터뷰에서 덩어리 지고 줄무늬가 있는 머리카락이 가장 어려운 기술 문제라고 말합니다. 스키닝에 Maya의 다이내믹스 계산을 쓰고, 때로는 프레임마다 머리 모양을 직접 조정한다고 합니다("髪の毛はまさに私たちの一生の敵", 머리카락은 평생의 적). 컷신용 리그는 게임 리그를 다시 만들어 보조 컨트롤러를 많이 더했다고도 합니다([공식·보도] [Game*Spark](https://www.gamespark.jp/article/2024/12/11/147674.html)).
- ZZZ는 애니메이션의 목표를 영화 CG 수준으로 두고, 연출·스토리보드·애니메이션·조명·VFX 경력자가 맡는다고 말했습니다([공식·보도] [패미통, ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956)). 공식 채널 영상([공식] [ZTALK 스토리 연출 비하인드](https://www.youtube.com/watch?v=RC4XoA7dhf0))은 컷신과 모션 코믹을 프레임 단위로 연출하는 과정을 다룹니다.
- 원신의 보스 아자다하 제작 비하인드를 정리한 기사는 꼬리가 게임 버전에서 큰 문제였고, 성능을 잃지 않으려고 Unity를 수정했다고 전합니다([공식·보도] [MMOBomb](https://mmobomb.com/news/see-went-making-genshin-impacts-geo-dragon-azhdaha-latest-behind-scenes-video)).

이 커리큘럼이 여기서 가져오는 원칙은 두 가지입니다. 첫째, 플레이어가 가장 오래 보는 움직임(걷기, 대기)은 손으로 잡을 가치가 있습니다. 둘째, 머리카락 같은 2차 움직임은 시뮬레이션으로 시작하되 결과를 눈으로 보고 손으로 고칩니다. HoYo의 실제 리그 구조, 뼈 개수, 클립 길이는 공개되지 않았으므로 아래 수치는 모두 이 커리큘럼의 출발 가설입니다.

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

## 개념: 실시간에서 캐릭터는 무엇에 비용을 쓰나

three.js에서 스키닝은 정점 셰이더에서 계산됩니다. CPU 쪽 비용은 `AnimationMixer`가 키를 보간하는 일, 뼈 행렬을 갱신하는 일, spring bone 계산, 그리고 그리기 호출을 제출하는 일입니다. GPU 쪽 비용은 삼각형 수, 화면을 덮는 픽셀 수, 외곽선처럼 같은 메시를 한 번 더 그리는 패스입니다.

- `OutlineEffect`는 메시를 뒷면으로 한 번 더 그리므로 외곽선을 켠 캐릭터의 그리기 호출이 두 배가 됩니다([비HoYo 공식] [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)). 패스가 둘이면 `renderer.info`가 렌더 호출마다 초기화되므로, 문서대로 `autoReset`을 끄고 프레임마다 직접 `reset()`해야 두 패스가 모두 집계됩니다([비HoYo 공식] [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)).
- 원신 콘솔판 발표는 캐릭터에 **캡슐 AO**를 쓴다고 소개합니다. 캐릭터의 접지 그림자를 월드와 다른 저렴한 근사로 처리하는 예입니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)).
- 원신의 AI 발표 보도는 AI를 LOD 0~2단계로 나누고 멀티스레드로 나눠 AI의 CPU 프레임 비용을 약 0.5ms로 줄였다고 전합니다([공식·보도] [패미통 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html), 원 발표 [공식] [GDC Vault](https://gdcvault.com/play/1026968)). 캐릭터를 거리에 따라 다르게 대접하고, 비용을 **밀리초 예산**으로 말한다는 점을 배웁니다. 메시 LOD도 같은 생각입니다.

**웹에서 숫자를 읽을 때의 함정.** `requestAnimationFrame`의 간격은 화면 주사율보다 짧아지지 않습니다. 60Hz 화면에서 프레임 간격이 16.7ms에 붙어 있다면, 그것은 캐릭터의 비용이 아니라 **주사율을 잰 것**입니다. 또 `performance.now()`로 감싼 CPU 시간은 WebGL 명령을 제출하는 데 걸린 시간이고, GPU가 실제로 그리는 시간은 들어 있지 않습니다. 그래서 이 모듈은 두 숫자를 함께 기록하고, 프레임 간격이 바닥에 붙어 있으면 인원을 늘려 예산을 넘는 지점을 찾습니다.

이 모듈의 흐름을 한 장으로 보면 다음과 같습니다. 각 단계 아래 줄은 그 단계를 확인하는 방법입니다.

```mermaid
flowchart TB
    subgraph BL["Blender"]
        KP["키 포즈 (계단식)<br/>검증: 1·13프레임 왼발 위치 출력"] --> BD["중간 포즈 (베지어)<br/>내려앉음 · 올라섬"]
        BD --> NLA["NLA에 액션 쌓기<br/>Walk · Idle · Cheer"]
        NLA --> EX["glTF 내보내기 (클립 3개)<br/>검증: 클립 이름"]
    end
    subgraph TJ["three.js"]
        MX["AnimationMixer 크로스페이드<br/>검증: 가중치 변화"] --> SB["spring bone 머리카락<br/>믹서 → 월드 행렬 → spring bone"]
        SB --> PN["성능 패널<br/>그리기 호출 · 삼각형 · p50·p95 프레임 간격"]
    end
    EX --> MX
    PN --> MT["인원별 측정표<br/>1·3·5명, LOD 전후, 외곽선 전후<br/>검증: 측정 행"]
```

## 실습 1: Blender에서 손키 걷기·대기·감정 클립 만들기

손으로 키를 넣는 감각을 먼저 익히고, 같은 과정을 스크립트로 재현합니다. 스크립트는 정답이 아니라 **비교 기준**입니다. 내 캐릭터의 리그에 같은 순서로 직접 키를 넣고, 스크립트 결과와 나란히 재생해 봅니다.

1. 포즈 모드에서 골반·허벅지·정강이·팔 뼈만 보이게 하고, 타임라인을 24fps, 1~25프레임으로 둡니다. 키 생성 보간을 Preferences > Animation > F-Curves에서 **Constant**로 바꿉니다.
2. 1프레임에 접지 포즈를 잡고 `I`로 회전 키를 넣습니다. 7프레임에 통과, 13·19프레임에 좌우를 바꾼 포즈(포즈 복사 후 `Shift+Ctrl+V`로 반전 붙여넣기), 25프레임에 1프레임과 같은 포즈를 넣습니다.
3. 재생해서 포즈만으로 걸음이 읽히는지 봅니다. 읽히지 않으면 중간 프레임을 넣지 말고 키 포즈를 고칩니다.
4. Graph Editor나 Dope Sheet에서 기존 키를 모두 선택(`A`)하고 `T` > **Bezier**로 보간을 바꿉니다. Preferences의 기본값만 되돌리면 이미 넣은 Constant 키는 계속 계단식으로 움직입니다. 그다음 Preferences의 키 생성 보간도 Bezier로 되돌리고 4·16프레임에 골반을 낮춘 내려앉음, 10·22프레임에 골반을 올린 올라섬을 넣습니다.
5. 액션 에디터에서 액션 이름을 `Walk`로 바꾸고 **Push Down**으로 NLA에 쌓습니다. `Idle`, `Cheer`도 같은 방법으로 만듭니다. Blender 매뉴얼은 액션이 오브젝트의 활성 액션이거나 NLA 트랙에 쌓여 있어야 내보내지고, 여러 액션을 내보내려면 반드시 쌓아 두라고 말합니다([비HoYo 공식] [glTF 2.0 애드온 문서(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)).
6. 몸 메시를 복제해 면 수를 줄인 `Body_LOD1`을 만들고, 두 메시 모두 같은 아마추어에 묶습니다. 같은 뼈대를 공유하므로 three.js에서 둘 중 하나만 보이게 바꾸면 LOD가 됩니다.

아래 스크립트는 테스트용 아마추어(골반, 척추, 머리, 머리카락 3마디, 다리, 팔)와 두 단계 LOD 메시를 만들고, 위 순서대로 키를 넣어 GLB로 내보냅니다. `--blocking`을 붙이면 중간 포즈 없이 계단식 키 포즈만 넣습니다. Blender 5.3에서 백그라운드로 실행해 확인했습니다. 이 스크립트는 위 명령처럼 백그라운드 실행용이며, 장면을 비우는 `read_factory_settings` 줄을 `if bpy.app.background:`로 감싼 것은 열려 있는 Blender에서 실행하면 저장하지 않은 장면이 지워지기 때문입니다.

```bash
blender --factory-startup -b --python walk_rig.py -- /tmp/walk_rig.glb
blender --factory-startup -b --python walk_rig.py -- /tmp/walk_blocking.glb --blocking
```

```python
import sys, math
import bpy, bmesh
from mathutils import Vector

args = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else ["//walk_rig.glb"]
out, blocking = args[0], "--blocking" in args
if bpy.app.background:
    bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene
scene.render.fps = 24

BONES = {  # name: (head, tail, parent)
    "hips": ((0, 0, 0.90), (0, 0, 1.05), None),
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

CONTACT = {"hips_z": -0.02, "thigh.L": 25, "shin.L": 0, "thigh.R": -20, "shin.R": -10, "arm.L": -20, "arm.R": 20}
PASSING = {"hips_z": 0.02, "thigh.L": -5, "shin.L": -5, "thigh.R": 15, "shin.R": -45, "arm.L": 0, "arm.R": 0}
DOWN = {"hips_z": -0.05}
UP = {"hips_z": 0.04}

WALK_KEYS = [(1, CONTACT), (7, PASSING), (13, mirrored(CONTACT)), (19, mirrored(PASSING)), (25, CONTACT)]
WALK_BREAKDOWNS = [(4, DOWN), (10, UP), (16, DOWN), (22, UP)]
CLIPS = {
    "Walk": WALK_KEYS + ([] if blocking else WALK_BREAKDOWNS),
    "Idle": [(1, {"hips_z": 0.0, "spine": 0}), (31, {"hips_z": -0.01, "spine": 3}), (61, {"hips_z": 0.0, "spine": 0})],
    "Cheer": [(1, {"arm.L": 0, "arm.R": 0, "spine": 0}), (8, {"arm.L": 160, "arm.R": 160, "spine": -8}),
              (16, {"arm.L": 140, "arm.R": 140, "spine": -4}), (24, {"arm.L": 0, "arm.R": 0, "spine": 0})],
}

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

rig.animation_data_create()
if blocking:
    bpy.context.preferences.edit.keyframe_new_interpolation_type = "CONSTANT"
for clip, keys in CLIPS.items():
    action = bpy.data.actions.new(clip)
    rig.animation_data.action = action
    for frame, pose in sorted(keys, key=lambda k: k[0]):
        key_pose(frame, pose)
    track = rig.animation_data.nla_tracks.new()
    track.name = clip
    track.strips.new(clip, 1, action)
    rig.animation_data.action = None

for frame in (1, 13):
    rig.animation_data.action = bpy.data.actions["Walk"]
    scene.frame_set(frame)
    foot_l = rig.matrix_world @ rig.pose.bones["shin.L"].tail
    print(f"Walk frame {frame}: left foot y={foot_l.y:+.3f} (negative = forward)")
rig.animation_data.action = None

bpy.ops.export_scene.gltf(filepath=out, export_format="GLB", export_animations=True,
                          export_animation_mode="ACTIONS", export_anim_slide_to_zero=True)
print("exported", out)
```

실행하면 두 LOD의 삼각형 수와, 1프레임과 13프레임에서 왼발의 앞뒤 위치를 출력합니다. 키 포즈가 맞다면 1프레임에서 왼발이 앞(음수 y), 13프레임에서 뒤(양수 y)입니다.

```text
Body_LOD0: 1104 triangles
Body_LOD1: 336 triangles
Walk frame 1: left foot y=-0.347 (negative = forward)
Walk frame 13: left foot y=+0.347 (negative = forward)
```

내보낸 GLB에는 `Cheer`, `Idle`, `Walk` 세 애니메이션과 스킨 하나를 공유하는 메시 두 개가 들어갑니다. `export_anim_slide_to_zero`를 켜지 않으면 1프레임에서 시작한 클립이 0.042초(1/24초) 늦게 시작해 걷기 루프의 이음매가 한 프레임 멈칫합니다. 켜고 나면 `Walk`는 정확히 1.000초입니다. 내보내기는 키를 프레임마다 다시 샘플링하므로, 계단식 보간은 Blender 안에서 포즈를 검토하는 단계로만 씁니다.

## 실습 2: three.js에서 크로스페이드, spring bone, 성능 패널

WebGLRenderer 기준이며, three.js r187과 `@pixiv/three-vrm` 3.5에서 확인했습니다. Vite 같은 번들러로 `three`와 `@pixiv/three-vrm`을 설치해 씁니다.

1. **클립 전환.** `AnimationMixer`는 오브젝트 하나의 애니메이션 플레이어이고, `clipAction`은 같은 클립에 대해 항상 같은 액션을 돌려줍니다([비HoYo 공식] [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html)). `crossFadeTo`는 현재 액션을 줄이고 다음 액션을 키우는 전환입니다([비HoYo 공식] [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html)). 공식 예제 [skinning blending](https://threejs.org/examples/webgl_animation_skinning_blending.html)도 대기·걷기·달리기 가중치를 섞습니다.
2. **한 번만 도는 감정 클립.** `Cheer`는 `LoopOnce`와 `clampWhenFinished`로 마지막 포즈에서 멈추고, 믹서의 `finished` 이벤트에서 `Idle`로 돌아갑니다.
3. **spring bone.** `VRMSpringBoneJoint(뼈, 자식 뼈, 설정)`을 머리카락 사슬의 마디마다 만들고 `VRMSpringBoneManager`에 넣습니다. VRM 파일이 아니어도 뼈만 있으면 됩니다([비HoYo 공식] [@pixiv/three-vrm](https://github.com/pixiv/three-vrm), MIT). 매 프레임 믹서를 먼저 갱신하고, 월드 행렬을 갱신한 뒤 spring bone을 갱신합니다. 순서가 바뀌면 머리카락이 한 프레임 늦게 따라옵니다.
4. **LOD.** 같은 뼈대를 공유하는 두 메시 중 카메라 거리 8m(출발 가설) 안에서는 `Body_LOD0`, 밖에서는 `Body_LOD1`만 보이게 합니다.

`character.js`는 캐릭터 한 명을 만들고 갱신합니다.

```js
import * as THREE from 'three';
import * as SkeletonUtils from 'three/addons/utils/SkeletonUtils.js';
import { VRMSpringBoneJoint, VRMSpringBoneManager } from '@pixiv/three-vrm';

const HAIR_CHAIN = ['hair_1', 'hair_2', 'hair_3'];
const LOD_SWITCH_DISTANCE = 8;

export function makeCharacter(gltf) {
  const root = SkeletonUtils.clone(gltf.scene);
  const mixer = new THREE.AnimationMixer(root);
  const actions = Object.fromEntries(gltf.animations.map((clip) => [clip.name, mixer.clipAction(clip)]));
  actions.Cheer.setLoop(THREE.LoopOnce, 1);
  actions.Cheer.clampWhenFinished = true;

  root.updateMatrixWorld(true);
  const springs = new VRMSpringBoneManager();
  const chain = HAIR_CHAIN.map((name) => root.getObjectByName(name));
  for (let i = 0; i < chain.length - 1; i++) {
    springs.addJoint(new VRMSpringBoneJoint(chain[i], chain[i + 1], {
      stiffness: 1.2, dragForce: 0.4, gravityPower: 0.2,
      gravityDir: new THREE.Vector3(0, -1, 0), hitRadius: 0.02,
    }));
  }
  springs.setInitState();

  const character = {
    root, mixer, actions, springs, current: null,
    lod0: root.getObjectByName('Body_LOD0'),
    lod1: root.getObjectByName('Body_LOD1'),
  };
  mixer.addEventListener('finished', (e) => {
    if (e.action === actions.Cheer && character.current === actions.Cheer) play(character, 'Idle', 0.3);
  });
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

export function updateCharacter(character, dt, cameraPosition, useLod) {
  character.mixer.update(dt);
  character.root.updateMatrixWorld(true);
  character.springs.update(dt);
  const near = !useLod || character.root.position.distanceTo(cameraPosition) < LOD_SWITCH_DISTANCE;
  character.lod0.visible = near;
  character.lod1.visible = !near;
}
```

`main.js`는 장면, 키 입력, 성능 패널, 측정을 맡습니다. `1`·`3`·`5`는 인원, `x`는 인원 두 배, `l`은 LOD, `o`는 외곽선, `w`·`i`·`c`는 클립, `m`은 측정입니다.

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OutlineEffect } from 'three/addons/effects/OutlineEffect.js';
import { makeCharacter, play, updateCharacter } from './character.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(1);
renderer.setSize(1280, 720);
renderer.info.autoReset = false;
document.body.appendChild(renderer.domElement);
const outline = new OutlineEffect(renderer);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xbfd8e8);
scene.add(new THREE.HemisphereLight(0xffffff, 0x667788, 2));
const camera = new THREE.PerspectiveCamera(40, 1280 / 720, 0.1, 100);
camera.position.set(0, 1.6, 6);
camera.lookAt(0, 1, 0);

const gltf = await new GLTFLoader().loadAsync('walk_rig.glb');
const characters = [];
const settings = { count: 1, useLod: false, useOutline: false };

function setCount(n) {
  for (const c of characters.splice(0)) scene.remove(c.root);
  const cols = Math.ceil(Math.sqrt(n));
  for (let i = 0; i < n; i++) {
    const c = makeCharacter(gltf);
    c.root.position.set((i % cols - (cols - 1) / 2) * 1.2, 0, -Math.floor(i / cols) * 1.5);
    play(c, 'Walk', 0);
    scene.add(c.root);
    characters.push(c);
  }
  settings.count = n;
}
setCount(1);

const panel = Object.assign(document.createElement('pre'), { style: 'position:fixed;top:8px;left:8px;margin:0;padding:8px;background:#000a;color:#fff;font:12px monospace' });
document.body.appendChild(panel);

const N = 600;
const intervals = new Float32Array(N);
const cpuTimes = new Float32Array(N);
let frame = 0, last = performance.now(), measuring = null;

const pct = (arr, p) => Array.from(arr).sort((a, b) => a - b)[Math.floor((arr.length - 1) * p)];

function report() {
  const row = [settings.count, settings.useLod ? 'on' : 'off', settings.useOutline ? 'on' : 'off',
    pct(intervals, 0.5).toFixed(2), pct(intervals, 0.95).toFixed(2), pct(cpuTimes, 0.5).toFixed(2),
    renderer.info.render.calls, renderer.info.render.triangles];
  console.log(`| ${row.join(' | ')} |`);
}

addEventListener('keydown', (e) => {
  if ('135'.includes(e.key)) setCount(Number(e.key));
  if (e.key === 'x') setCount(settings.count * 2);
  if (e.key === 'l') settings.useLod = !settings.useLod;
  if (e.key === 'o') settings.useOutline = !settings.useOutline;
  if (e.key === 'w') characters.forEach((c) => play(c, 'Walk'));
  if (e.key === 'i') characters.forEach((c) => play(c, 'Idle'));
  if (e.key === 'c') characters.forEach((c) => play(c, 'Cheer', 0.15));
  if (e.key === 'm') measuring = { warmup: 180, left: N };
});

renderer.setAnimationLoop((now) => {
  const interval = now - last;
  last = now;
  const t0 = performance.now();
  renderer.info.reset();
  for (const c of characters) updateCharacter(c, Math.min(interval / 1000, 0.1), camera.position, settings.useLod);
  (settings.useOutline ? outline : renderer).render(scene, camera);
  const cpu = performance.now() - t0;

  intervals[frame % N] = interval;
  cpuTimes[frame % N] = cpu;
  frame++;
  if (measuring && measuring.warmup-- <= 0 && --measuring.left === 0) {
    report();
    measuring = null;
  }
  if (frame % 30 === 0) {
    const { calls, triangles } = renderer.info.render;
    panel.textContent = [
      `characters ${settings.count}  lod ${settings.useLod}  outline ${settings.useOutline}`,
      `frame interval p50 ${pct(intervals, 0.5).toFixed(2)} ms  p95 ${pct(intervals, 0.95).toFixed(2)} ms`,
      `cpu (update+render call) p50 ${pct(cpuTimes, 0.5).toFixed(2)} ms`,
      `draw calls ${calls}  triangles ${triangles}`,
      measuring ? `measuring... ${measuring.warmup > 0 ? 'warmup' : measuring.left + ' frames left'}` : '[m] measure  [1/3/5] count  [x] double  [l] LOD  [o] outline  [w/i/c] clip',
    ].join('\n');
  }
});
```

### 측정 절차 (이 커리큘럼의 출발 가설)

1. **조건 고정.** 캔버스 1280×720, 픽셀 비율 1(코드에서 고정). 다른 탭과 앱을 닫고, 노트북은 전원을 연결합니다. 브라우저 이름과 버전, 기기, 화면 주사율을 표 위에 적습니다.
2. **장면 고정.** 카메라는 움직이지 않고, 모든 캐릭터는 `Walk` 루프를 돕니다.
3. **워밍업 후 기록.** `m`을 누르면 180프레임을 버리고(셰이더 컴파일과 첫 믹서 갱신을 빼기 위해) 600프레임을 기록한 뒤 콘솔에 표 한 줄을 출력합니다.
4. **같은 조건 3회.** 세 줄의 중앙값을 표에 옮깁니다.
5. **행을 믿기 전에 확인.** 그리기 호출이 인원 수(외곽선을 켜면 두 배)와 맞는지 봅니다. 맞지 않으면 캐릭터 일부가 화면 밖에서 컬링된 것이고, 그 행은 캐릭터가 아니라 카메라를 잰 것입니다.
6. **바닥 확인.** p50 간격이 주사율 바닥(60Hz면 16.7ms)에 붙어 있으면 `x`로 인원을 늘려 간격이 바닥에서 떨어지는 인원을 찾고, 그 인원을 함께 적습니다.
7. **모바일.** 같은 페이지를 실기기에서 열고 원격 디버깅(Android Chrome은 `chrome://inspect`, iOS Safari는 Mac의 Web Inspector)으로 콘솔의 표 줄을 읽습니다.

출력 열은 `| 인원 | LOD | 외곽선 | 간격 p50 | 간격 p95 | CPU p50 | 그리기 호출 | 삼각형 |`입니다. 아래는 이 글을 쓰며 데스크톱 headless Chrome(60Hz 기준)에서 위 코드로 잰 **한 번의 기록**입니다. 기기 예산이 아니라 숫자를 읽는 연습용입니다.

| 인원 | LOD | 외곽선 | 간격 p50 (ms) | 간격 p95 (ms) | CPU p50 (ms) | 그리기 호출 | 삼각형 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | off | off | 16.70 | 16.80 | 0.10 | 1 | 1,104 |
| 3 | off | off | 16.70 | 16.70 | 0.10 | 3 | 3,312 |
| 5 | off | off | 16.70 | 16.70 | 0.10 | 5 | 5,520 |
| 80 | off | off | 16.70 | 16.70 | 0.90 | 80 | 88,320 |
| 320 | off | off | 16.70 | 16.70 | 2.70 | 284 | 313,536 |
| 320 | on | off | 16.70 | 16.70 | 2.80 | 284 | 104,640 |
| 320 | on | on | 16.70 | 16.70 | 3.80 | 568 | 209,280 |

이 표에서 읽을 것은 세 가지입니다. 간격은 320명에서도 16.7ms 바닥에 붙어 있으므로, 이 기기에서는 프레임 간격이 캐릭터 비용을 재지 못했습니다. CPU 시간은 인원에 거의 비례해 늘었고(80명 0.9ms, 320명 2.7ms), 이것이 이 장면에서 실제로 움직인 숫자입니다. 320명 행의 그리기 호출이 284인 것은 화면 가장자리의 36명이 컬링되었기 때문이고, 외곽선을 켜면 그리기 호출과 삼각형이 정확히 두 배가 되어 `autoReset`을 끈 집계가 두 패스를 모두 셌음을 보여 줍니다. 처음 쓴 배치 코드는 캐릭터를 한 줄로 멀리 세워서 160명에서 그리기 호출이 3으로 떨어졌습니다. 5번 확인이 필요한 이유입니다.

**캐릭터 예산 정하기(출발 가설).** 모바일에서 30fps(33.3ms)를 목표로 하고, 캐릭터 전체가 그중 25%를 넘지 않게 잡습니다. 모바일에서 5명 행의 간격이 바닥에서 떨어진다면 LOD 거리와 외곽선 범위를 먼저 줄이고, 그래도 넘으면 M1의 삼각형 예산으로 돌아갑니다. 숫자는 반드시 내 기기에서 다시 잽니다.

## 산출물과 완료 기준

- Blender: 키 포즈 먼저 만든 `Walk`·`Idle`·`Cheer` 액션이 NLA에 쌓인 파일, 같은 뼈대를 공유하는 `Body_LOD0`·`Body_LOD1`, 내보낸 GLB.
- three.js: 크로스페이드와 한 번만 도는 감정 클립, spring bone 머리카락, 성능 패널, 데스크톱과 모바일 측정표(인원 1·3·5, LOD 전후, 외곽선 전후).

- [ ] **손키 애니메이션**: 걷기·대기·감정, 키 포즈 먼저
- [ ] **2차 움직임**: 머리카락·옷 spring bone
- [ ] **캐릭터 예산**: 인원별 데스크톱·모바일 측정, LOD 적용 전후 비교

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 얼굴은 Blender 렌더에서 여러 차례 다듬어졌지만 게임 카메라와 화면 크기에서 입은 1~3픽셀에 불과했습니다. 휴대폰 화면에서 표정을 전달한 것은 입이 아니라 눈과 실루엣이었습니다. 애니메이션과 표정은 Blender 렌더가 아니라 **실제 게임 카메라와 실제 기기**에서 판단해야 합니다. 이 모듈의 측정 절차가 모바일 행을 요구하는 이유도 같습니다.

## 정리

- ZZZ 제작진은 모션 캡처를 일부에만 쓰고 전투 모션 대부분을 손으로 만든다고 말했습니다. 머리카락은 시뮬레이션에 손 수정을 더합니다([공식·보도]).
- 걷기는 접지·통과 키 포즈를 계단식으로 먼저 잡고, 내려앉음·올라섬을 나중에 넣습니다. 여러 액션은 NLA에 쌓아야 glTF로 함께 나갑니다.
- three.js에서는 `AnimationMixer`와 `crossFadeTo`로 전환하고, 믹서 → 월드 행렬 → spring bone 순서로 갱신합니다.
- 프레임 간격이 주사율 바닥에 붙어 있으면 비용을 잰 것이 아닙니다. CPU 시간, 그리기 호출, 삼각형을 함께 보고, 그리기 호출이 인원과 맞는지 확인한 뒤에 예산을 정합니다.

### 다음 학습 (Next Learning)

- 이전: [M5 three.js 커스텀 셰이더로 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html)
- 다음: [M7 월드·레벨 디자인, 레이아웃과 랜드마크](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 제안: F7 **Character-Animation-for-Web**(클립 설계, 리타기팅, 표정 애니메이션), F6 **Stylized-Hair**(덩어리 머리와 spring bone)

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 영상**

- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020 (Unity Japan 일본어판). 캐릭터 캡슐 AO
- Shuo Xu, ['Genshin Impact': Building a Scalable AI System](https://gdcvault.com/play/1026968), GDC 2021
- ZZZ 공식 채널, [ZTALK, 스토리 연출 비하인드](https://www.youtube.com/watch?v=RC4XoA7dhf0)

**[공식·보도] 인터뷰와 발표 기사**

- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰(Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html)
- 패미통, [ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956), [원신 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html)
- MMOBomb, [아자다하 제작 비하인드 정리](https://mmobomb.com/news/see-went-making-genshin-impacts-geo-dragon-azhdaha-latest-behind-scenes-video)

**[비HoYo 공식] 도구와 표준 문서**

- three.js, [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html), [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html), [skinning blending 예제](https://threejs.org/examples/webgl_animation_skinning_blending.html), [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)
- pixiv, [@pixiv/three-vrm](https://github.com/pixiv/three-vrm) (MIT, spring bone 포함)
- Blender, [glTF 2.0 애드온 문서(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

**찾지 못한 것.** 원신·스타레일·ZZZ의 애니메이션 파이프라인, 리그 구조, 뼈 개수, 클립 길이, 캐릭터 LOD 단계, 모바일 캐릭터 예산을 다룬 공식 기술 자료는 찾지 못했습니다. ZZZ 머리카락 처리는 인터뷰의 한 문단이 전부이고 구현 세부는 공개되지 않았습니다. HoYo 캐릭터 애니메이션을 역분석한 커뮤니티 자료도 이 커리큘럼의 조사 범위에서는 찾지 못했습니다.
