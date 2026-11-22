---
layout: post
title: "HoYo-Style 3D M11: 하늘·대기·시간대 조명과 후처리"
date: 2026-11-21 00:12:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, lighting, post-processing, shader]
published: true
excerpt: "시간 값 하나가 태양 방향과 색, 환경광, 하늘 그라디언트, 안개 색, 캐릭터 램프의 낮·밤 행을 함께 바꾸는 시간대 시스템을 만들고, 흐르는 구름 그림자와 높이 안개, 블룸·톤 매핑·LUT 후처리를 얹습니다. Blender Sky Texture(Preetham)와 그라디언트 하늘도 같은 표로 비교합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="같은 언덕과 집 한 채를 네 칸으로 나눈 띠. 각 칸의 하늘은 천정, 중간, 지평선 세 띠로 칠해져 있다. 첫째 칸 아침 6.5시: 언덕 뒤로 낮게 뜬 해, 따뜻한 분홍과 주황 지평선, 집 그림자는 오른쪽으로 비스듬하다. 둘째 칸 낮 12시: 높이 뜬 해, 짙은 천정에서 옅은 지평선으로 가는 하늘, 집 그림자는 짧다. 셋째 칸 저녁 17.5시: 오른쪽에 낮게 걸린 붉은 해, 진한 주황 지평선, 집 그림자는 왼쪽으로 길다. 넷째 칸 밤 0시: 짙은 남보라 하늘, 초승달과 별, 차가운 색 그림자. 아침, 낮, 저녁 칸의 땅 위에는 구름 그림자 얼룩이 칸마다 조금씩 오른쪽으로 옮겨 가며 흐르고, 저녁에는 옅어지며 밤에는 없다. 네 칸 아래에는 0시에서 24시까지의 시간 슬라이더 한 줄이 가로지르고, 각 칸에서 슬라이더의 6.5, 12, 17.5, 24시 눈금으로 선이 이어진다. 손잡이는 17.5시에 있다." viewBox="0 0 320 192" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>시간 값 하나, 같은 장소의 네 시간대 (색은 테마 토큰으로 본뜬 근사)</title>
  <!-- morning -->
  <rect x="8" y="12" width="72" height="32" fill="var(--lore-arcane)" fill-opacity="0.35"/>
  <rect x="8" y="44" width="72" height="26" fill="var(--accent-color)" fill-opacity="0.22"/>
  <rect x="8" y="70" width="72" height="30" fill="var(--gold)" fill-opacity="0.45"/>
  <circle cx="20" cy="90" r="5" fill="var(--gold)"/>
  <path d="M8,124 L8,98 Q26,76 46,100 L80,100 L80,124 Z" fill="var(--orc-green)" fill-opacity="0.45"/>
  <polygon points="58,100 70,100 80,103 70,103" fill="var(--border-strong)" fill-opacity="0.45"/>
  <ellipse cx="24" cy="112" rx="12" ry="3.5" fill="var(--border-strong)" fill-opacity="0.45"/>
  <rect x="54" y="88" width="16" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <polygon points="51,88 62,79 73,88" fill="var(--steel)" fill-opacity="0.7" stroke="currentColor" stroke-width="0.8"/>
  <rect x="8" y="12" width="72" height="112" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <!-- noon -->
  <rect x="84" y="12" width="72" height="32" fill="var(--lore-arcane)" fill-opacity="0.55"/>
  <rect x="84" y="44" width="72" height="26" fill="var(--lore-arcane)" fill-opacity="0.3"/>
  <rect x="84" y="70" width="72" height="30" fill="var(--lore-arcane)" fill-opacity="0.12"/>
  <circle cx="120" cy="26" r="6" fill="var(--gold)"/>
  <path d="M84,124 L84,98 Q102,76 122,100 L156,100 L156,124 Z" fill="var(--orc-green)" fill-opacity="0.45"/>
  <polygon points="130,100 146,100 148,102.5 132,102.5" fill="var(--border-strong)" fill-opacity="0.45"/>
  <ellipse cx="114" cy="112" rx="12" ry="3.5" fill="var(--border-strong)" fill-opacity="0.45"/>
  <rect x="130" y="88" width="16" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <polygon points="127,88 138,79 149,88" fill="var(--steel)" fill-opacity="0.7" stroke="currentColor" stroke-width="0.8"/>
  <rect x="84" y="12" width="72" height="112" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <!-- evening -->
  <rect x="160" y="12" width="72" height="32" fill="var(--lore-arcane)" fill-opacity="0.5"/>
  <rect x="160" y="44" width="72" height="26" fill="var(--accent-color)" fill-opacity="0.4"/>
  <rect x="160" y="70" width="72" height="30" fill="var(--gold)" fill-opacity="0.7"/>
  <circle cx="226" cy="80" r="4.5" fill="var(--accent-color)"/>
  <path d="M160,124 L160,98 Q178,76 198,100 L232,100 L232,124 Z" fill="var(--orc-green)" fill-opacity="0.45"/>
  <polygon points="206,100 222,100 208,104 182,104" fill="var(--border-strong)" fill-opacity="0.45"/>
  <ellipse cx="204" cy="112" rx="12" ry="3.5" fill="var(--border-strong)" fill-opacity="0.3"/>
  <rect x="206" y="88" width="16" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <polygon points="203,88 214,79 225,88" fill="var(--steel)" fill-opacity="0.7" stroke="currentColor" stroke-width="0.8"/>
  <rect x="160" y="12" width="72" height="112" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <!-- night -->
  <rect x="236" y="12" width="72" height="32" fill="var(--lore-arcane)" fill-opacity="0.9"/>
  <rect x="236" y="44" width="72" height="26" fill="var(--lore-arcane)" fill-opacity="0.72"/>
  <rect x="236" y="70" width="72" height="30" fill="var(--lore-arcane)" fill-opacity="0.55"/>
  <rect x="236" y="12" width="72" height="88" fill="var(--border-strong)" fill-opacity="0.35"/>
  <path d="M258,22 A6,6 0 0,0 258,34 A8,8 0 0,1 258,22 Z" fill="var(--gold)"/>
  <g fill="var(--gold)"><circle cx="280" cy="20" r="1.2"/><circle cx="294" cy="32" r="1.2"/><circle cx="272" cy="42" r="1.2"/><circle cx="300" cy="18" r="1.2"/></g>
  <path d="M236,124 L236,98 Q254,76 274,100 L308,100 L308,124 Z" fill="var(--orc-green)" fill-opacity="0.45"/>
  <path d="M236,124 L236,98 Q254,76 274,100 L308,100 L308,124 Z" fill="var(--lore-arcane)" fill-opacity="0.4"/>
  <path d="M236,124 L236,98 Q254,76 274,100 L308,100 L308,124 Z" fill="var(--border-strong)" fill-opacity="0.3"/>
  <polygon points="282,100 298,100 302,102.5 286,102.5" fill="var(--lore-arcane)" fill-opacity="0.75"/>
  <rect x="282" y="88" width="16" height="12" fill="var(--bg-light)" stroke="currentColor" stroke-width="1"/>
  <polygon points="279,88 290,79 301,88" fill="var(--steel)" fill-opacity="0.7" stroke="currentColor" stroke-width="0.8"/>
  <rect x="236" y="12" width="72" height="112" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <!-- panel labels -->
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="44" y="140">아침 6.5시</text>
    <text x="120" y="140">낮 12시</text>
    <text x="196" y="140">저녁 17.5시</text>
    <text x="272" y="140">밤 0시</text>
  </g>
  <!-- each panel to its position on the 0..24 h slider -->
  <g stroke="currentColor" stroke-opacity="0.45" stroke-width="1" stroke-dasharray="3 2">
    <line x1="44" y1="146" x2="95.8" y2="161"/>
    <line x1="120" y1="146" x2="160" y2="161"/>
    <line x1="196" y1="146" x2="224.2" y2="161"/>
    <line x1="272" y1="146" x2="300" y2="161"/>
  </g>
  <line x1="20" y1="166" x2="300" y2="166" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
  <g stroke="currentColor" stroke-width="1.6">
    <line x1="20" y1="161" x2="20" y2="171"/><line x1="95.8" y1="161" x2="95.8" y2="171"/><line x1="160" y1="161" x2="160" y2="171"/>
    <line x1="224.2" y1="161" x2="224.2" y2="171"/><line x1="300" y1="161" x2="300" y2="171"/>
  </g>
  <circle cx="224.2" cy="166" r="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.4"/>
  <g font-size="11" fill="currentColor">
    <text x="20" y="186">0시</text>
    <text x="160" y="186" text-anchor="middle" font-weight="700">시간 값 t</text>
    <text x="300" y="186" text-anchor="end">24시 = 0시</text>
  </g>
</svg>
<figcaption>슬라이더 하나가 하늘 세 색, 해의 자리, 그림자, 구름 그림자 세기를 함께 바꿉니다. 색은 테마 색으로 본뜬 근사입니다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M10 스타일라이즈드 소품과 건축](/2026/11/21/hoyo-style-m10-props-architecture.html) · 다음: [M12 월드 스트리밍·LOD와 웹 성능](/2026/11/21/hoyo-style-m12-world-streaming-lod-performance.html)

## 이 모듈에서 할 일

같은 마을도 아침과 저녁에 다르게 보여야 다시 걷고 싶어집니다. 월드 트랙(M7~M12)의 다섯 번째 모듈인 M11은 M8의 지형, M9의 식생, M10의 집 위에 **하늘·대기·빛**을 얹고, 룩의 마지막 층인 후처리를 더합니다.

핵심은 **시간 값 하나**입니다. 슬라이더 하나가 태양의 방향과 색, 환경광, 하늘 그라디언트, 안개 색, 캐릭터 램프의 낮·밤 행을 함께 바꿉니다. 값을 따로따로 맞추면 시간대마다 하늘과 캐릭터가 따로 놀기 때문입니다. Blender에서는 같은 키 표로 시간대 4종을 렌더하고, three.js에서는 그 표를 셰이더 유니폼으로 흘려보낸 뒤 `EffectComposer`로 블룸·톤 매핑·LUT를 겁니다.

<figure class="post-figure">
<svg role="img" aria-label="시간 값 하나에서 화면까지. 맨 위 시간 슬라이더 t가 0시에서 24시를 고르고, 손잡이는 17.5시에 있다. 슬라이더 아래 키 표 KEYS가 유일한 원천이다. 키는 0시, 6시, 12시, 18시이고 24시는 0시와 같다. 사이 시각은 앞뒤 키를 선형 보간하며, 값은 이 커리큘럼의 출발 가설이다. 키 표에서 한 줄기가 여섯 갈래로 나뉜다. 태양 방향과 색: sun.position, color, intensity는 power. 반구광: hemi.color는 top, groundColor는 amb. 하늘 셰이더 3색: uTop, uMid, uHor와 해 원반용 uSunDir. 지형 셰이더: 태양, 환경광, 안개 색, 구름 그림자 세기는 1 빼기 night에 비례. THREE.Fog 색: fog.color는 hor여서 먼 땅이 지평선 색으로 녹는다. 캐릭터 램프 행: uNight로 낮 행과 밤 행을 섞고, 원형은 커뮤니티 추정이다. 여섯 갈래가 그린 장면은 맨 아래 후처리 띠로 들어간다. EffectComposer 순서는 RenderPass가 HDR로 장면을 그려 1을 넘는 값을 유지하고, UnrealBloomPass가 밝은 곳만 번지게 하고, OutputPass가 톤 매핑과 sRGB 변환을 하고, LUTPass가 3D LUT로 색을 보정한다." viewBox="0 0 320 596" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>시간 값 하나 → 키 표 → 여섯 수신처 → 후처리 체인</title>
  <defs>
    <marker id="m11-tl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">시간 값 하나에서 화면까지</text>
  <!-- 1. slider -->
  <rect x="12" y="32" width="296" height="50" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <text x="22" y="50" font-size="12" font-weight="700" fill="currentColor">시간 슬라이더 t</text>
  <text x="298" y="50" text-anchor="end" font-size="11" fill="var(--text-light)">main.js · 0~24시</text>
  <line x1="30" y1="66" x2="290" y2="66" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
  <g stroke="currentColor" stroke-width="1.6">
    <line x1="30" y1="61" x2="30" y2="71"/><line x1="95" y1="61" x2="95" y2="71"/><line x1="160" y1="61" x2="160" y2="71"/>
    <line x1="225" y1="61" x2="225" y2="71"/><line x1="290" y1="61" x2="290" y2="71"/>
  </g>
  <circle cx="219.6" cy="66" r="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.4"/>
  <line x1="160" y1="82" x2="160" y2="93" stroke="currentColor" stroke-width="2" marker-end="url(#m11-tl-arrow)"/>
  <!-- 2. key table -->
  <rect x="12" y="94" width="296" height="88" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <text x="22" y="112" font-size="12" font-weight="700" fill="currentColor">키 표 KEYS · 유일한 원천</text>
  <text x="298" y="112" text-anchor="end" font-size="11" fill="var(--text-light)">tod.js</text>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2">
    <rect x="22" y="120" width="48" height="22" rx="2"/><rect x="79" y="120" width="48" height="22" rx="2"/>
    <rect x="136" y="120" width="48" height="22" rx="2"/><rect x="193" y="120" width="48" height="22" rx="2"/>
    <rect x="250" y="120" width="48" height="22" rx="2" stroke-dasharray="3 2"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="46" y="135">0시</text><text x="103" y="135">6시</text><text x="160" y="135">12시</text>
    <text x="217" y="135">18시</text><text x="274" y="135">24=0시</text>
  </g>
  <text x="22" y="158" font-size="11" fill="currentColor">사이 시각은 앞뒤 키를 선형 보간</text>
  <text x="22" y="174" font-size="11" fill="var(--text-light)">값은 이 커리큘럼의 출발 가설</text>
  <!-- spine + six receivers -->
  <line x1="160" y1="182" x2="160" y2="345" stroke="currentColor" stroke-width="2"/>
  <g fill="currentColor"><circle cx="160" cy="221" r="3"/><circle cx="160" cy="283" r="3"/><circle cx="160" cy="345" r="3"/></g>
  <g stroke="currentColor" stroke-width="1.6">
    <line x1="160" y1="221" x2="151" y2="221"/><line x1="160" y1="221" x2="169" y2="221"/>
    <line x1="160" y1="283" x2="151" y2="283"/><line x1="160" y1="283" x2="169" y2="283"/>
    <line x1="160" y1="345" x2="151" y2="345"/><line x1="160" y1="345" x2="169" y2="345"/>
  </g>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2">
    <rect x="12" y="194" width="138" height="54" rx="4"/><rect x="170" y="194" width="138" height="54" rx="4"/>
    <rect x="12" y="256" width="138" height="54" rx="4"/><rect x="170" y="256" width="138" height="54" rx="4"/>
    <rect x="12" y="318" width="138" height="54" rx="4"/><rect x="170" y="318" width="138" height="54" rx="4"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="22" y="212">태양 방향 · 색</text><text x="180" y="212">반구광</text>
    <text x="22" y="274">하늘 셰이더 3색</text><text x="180" y="274">지형 셰이더</text>
    <text x="22" y="336">THREE.Fog 색</text><text x="180" y="336">캐릭터 램프 행</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="22" y="228">sun.position · color</text><text x="180" y="228">hemi.color = top</text>
    <text x="22" y="290">uTop · uMid · uHor</text><text x="180" y="290">태양 · 환경광 · 안개 색</text>
    <text x="22" y="352">fog.color = hor</text><text x="180" y="352">uNight: 낮 행 ↔ 밤 행</text>
  </g>
  <g font-size="11" fill="var(--text-light)">
    <text x="22" y="242">intensity = power</text><text x="180" y="242">groundColor = amb</text>
    <text x="22" y="304">+ uSunDir 해 원반</text><text x="180" y="304">구름 세기 ∝ 1 − night</text>
    <text x="22" y="366">먼 땅이 지평선 색으로</text><text x="180" y="366">원형은 커뮤니티 추정</text>
  </g>
  <!-- converge into post -->
  <g stroke="currentColor" stroke-width="1.6" fill="none">
    <line x1="81" y1="372" x2="81" y2="382"/><line x1="239" y1="372" x2="239" y2="382"/><line x1="81" y1="382" x2="239" y2="382"/>
  </g>
  <line x1="160" y1="382" x2="160" y2="395" stroke="currentColor" stroke-width="2" marker-end="url(#m11-tl-arrow)"/>
  <!-- 3. post-processing chain -->
  <rect x="12" y="396" width="296" height="190" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <text x="22" y="414" font-size="12" font-weight="700" fill="currentColor">후처리 · EffectComposer</text>
  <text x="298" y="414" text-anchor="end" font-size="11" fill="var(--text-light)">post.js</text>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2">
    <rect x="24" y="424" width="272" height="28" rx="3"/><rect x="24" y="464" width="272" height="28" rx="3"/>
    <rect x="24" y="504" width="272" height="28" rx="3"/><rect x="24" y="544" width="272" height="28" rx="3"/>
  </g>
  <g stroke="currentColor" stroke-width="1.6" marker-end="url(#m11-tl-arrow)">
    <line x1="160" y1="452" x2="160" y2="463"/><line x1="160" y1="492" x2="160" y2="503"/><line x1="160" y1="532" x2="160" y2="543"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="34" y="443">RenderPass</text><text x="34" y="483">UnrealBloomPass</text>
    <text x="34" y="523">OutputPass</text><text x="34" y="563">LUTPass</text>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="end">
    <text x="286" y="443">HDR 장면 · 1 넘는 값 유지</text><text x="286" y="483">밝은 곳만 번짐</text>
    <text x="286" y="523">톤 매핑 + sRGB</text><text x="286" y="563">3D LUT 색 보정</text>
  </g>
</svg>
<figcaption>값은 키 표 한 곳에서만 나오고, 여섯 수신처는 받기만 합니다. 그렇게 그린 장면 위에 후처리 네 패스가 차례로 얹힙니다.</figcaption>
</figure>

## 학습 목표

1. 원신 발표가 공개한 하늘·대기·후처리 기술(24시간 주기, 그린 구름, 캐스케이드 그림자, 볼류메트릭 안개, 갓 레이, ACES 대신 LUT)을 공식 근거와 함께 말하고, 웹에서 무엇으로 대신할지 정한다.
2. 큰 구에 그라디언트 하늘 `ShaderMaterial`을 입히고, Blender Sky Texture(Preetham)·three.js `Sky`와 비교해 툰 하늘이 왜 그라디언트를 쓰는지 설명한다.
3. 지형 셰이더에 월드 좌표로 흐르는 노이즈 구름 그림자와 높이 안개를 넣는다. 구름 그림자 방식은 커뮤니티 추정임을 밝힌다.
4. 시간 값 하나가 태양 방향·색, 반구광, 안개 색, 하늘 3색, 캐릭터 램프의 낮·밤 행을 함께 바꾸는 시간대 시스템을 만든다.
5. `EffectComposer`에 `UnrealBloomPass`, `OutputPass`(톤 매핑), `LUTPass`를 걸고, 효과마다 켜고 끈 비교로 역할을 설명한다.

## 개념: 호요버스가 공개한 하늘·대기·후처리

이 모듈의 근거는 원신 콘솔판 발표의 공식 슬라이드 하나, GDC 2021 발표를 전한 보도 하나, 붕괴3rd 발표의 공식 슬라이드 하나입니다.

- GDC 2021 발표 리포트에 따르면 원신에는 **고정 광원이 없고 조명이 24시간 주기를 따릅니다.** 구름은 아티스트가 그린 실루엣과 키프레임으로 만든 성장 과정에서 출발해 그라디언트 맵과 림 하이라이트 맵으로 바꿉니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)).
- 콘솔판 발표는 전체 룩을 실시간 시간대와 동적 날씨를 갖춘 "PBR 기반 스타일라이즈드 렌더링"으로 소개합니다. 그림자는 최대 8단 캐스케이드 그림자 맵과 Poisson 디스크 소프트 섀도이고, 반그림자 픽셀에만 소프트 섀도 연산을 하는 마스크로 약 2~2.6 ms를 1.3~1.7 ms로 줄였습니다. 볼류메트릭 안개는 1 ms 미만이고, 갓 레이는 **아티스트가 조절할 수 있도록** 절반 해상도 레이마칭으로 따로 만들었습니다. 반사 프로브와 3밴드 SH 환경광 프로브를 쓰고, 색 보정은 **ACES 파이프라인 대신 LUT**로 하며 톤 매핑의 색조 이동은 셰이더 트릭으로 흉내 냅니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)).
- 붕괴3rd 발표는 다층 블룸, 육각 보케 DOF, 애니메이션풍 AO, 날씨, 8종 템플릿의 층 구름 셰이딩, 3D 노이즈 안개를 쓴 볼륨 라이트를 소개합니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)).

위 수치와 기술은 콘솔·PC용 파이프라인의 것입니다. 휴대폰 브라우저에 그대로 옮길 수는 없으므로, 이 모듈은 같은 **의도**를 싼 방법으로 대신합니다. 아래 대응은 이 커리큘럼의 선택이고, 원신이 웹에서 이렇게 한다는 뜻이 아닙니다.

| 공식 자료의 기술 | 의도 | 이 모듈의 웹 대응 |
| --- | --- | --- |
| 24시간 주기, 고정 광원 없음 | 같은 장소가 시간마다 달라 보이게 | 키 표 하나를 보간하는 시간 슬라이더 |
| 그린 실루엣에서 만든 구름 | 하늘도 그림으로 | 그라디언트 하늘(구름 카드는 과제로) |
| 볼류메트릭 안개, 갓 레이 | 깊이감과 분위기, 아티스트 조절 | 지형 셰이더의 높이 안개, 블룸 |
| 8단 캐스케이드 그림자 | 넓은 지형의 그림자 | 방향광 그림자 1장, 필요하면 [CSM](https://threejs.org/docs/pages/CSM.html) |
| ACES 대신 LUT | 색의 최종 결정권을 아티스트에게 | 중립 톤 매핑 + `LUTPass` |

**공식 자료로 찾지 못한 것.** 원신의 하늘 셰이더나 볼류메트릭 구름 셰이딩을 설명한 공식 자료나 역분석, 원신 블룸·톤 매핑 곡선의 역분석은 찾지 못했습니다.

## 개념: 그라디언트 하늘과 흐르는 구름 그림자

물리 기반 하늘은 출발점으로 좋습니다. three.js의 [Sky](https://threejs.org/docs/pages/Sky.html)는 Preetham 모델 하늘이고(WebGPU용은 `SkyMesh`), Blender의 [Sky Texture](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/sky.html)도 Preetham 모델을 제공하므로 두 도구의 하늘을 같은 모델로 맞춰 볼 수 있습니다(모두 [비HoYo 공식]). 하지만 물리 하늘은 태양 고도에서 색이 **계산되어** 나옵니다. 저녁 하늘을 분홍으로 밀고 싶어도 손댈 곳이 대기 탁도 정도뿐입니다.

툰 하늘은 보통 이것을 **그라디언트**로 바꿉니다. 원신 로그인 화면을 three.js로 재현한 글은 하늘을 UV 높이에 따른 세 색 `smoothstep` 그라디언트로 만들고, 먼 기둥은 `THREE.Fog`, 바닥 근처는 높이에 따른 노이즈 안개로 덮고, 블룸과 ACES Filmic 톤 매핑을 씁니다([커뮤니티] [Juejin 원문](https://juejin.cn/post/7290157103674032182)). 이 글이 재현한 원본 저장소에는 게임 리소스로 보이는 파일이 있어 링크하지 않고, 글의 설명만 참고합니다. 이 모듈의 하늘도 지평선·중간·천정 세 색이고, 시간 값이 세 색을 고릅니다.

땅 위를 지나는 구름 그림자는 다른 장치입니다. Stylized Station은 원신의 구름 그림자가 하늘의 구름이 드리운 그림자가 아니라 **지도 위를 흐르는 큰 어두운 노이즈 텍스처**라고 관찰했습니다. 근거는 해 주변 하늘이 맑은데도 그림자가 지나가는 게임 화면입니다([커뮤니티] [Stylized Station 스레드](https://threadreaderapp.com/thread/1659208008491208704.html)). 개발사 진술이 아닌 **화면 관찰에서 나온 추정**이지만, 웹에서는 아주 싼 기법입니다. 지형 셰이더가 월드 좌표 `xz`에 `uWind × uTime`을 더한 자리에서 노이즈를 읽고, 그 값만큼 빛을 깎으면 됩니다. `uWind`는 샘플 좌표를 미는 방향이어서 얼룩은 그 반대쪽으로 흐릅니다. 하늘의 구름과 위치가 맞지 않아도 플레이어는 거의 알아채지 못한다는 것이 이 관찰의 요점입니다.

<figure class="post-figure">
<svg role="img" aria-label="땅 위의 구름 그림자. 커뮤니티 추정으로, 게임 화면 관찰에서 나온 것이며 개발사 진술이 아니다. 위 칸은 옆에서 본 단면이다. 하늘에 구름 카드가 떠 있고, 구름 바로 아래 땅에는 구름이 드리울 자리가 점선으로만 표시되어 있다. 실제 어두운 노이즈 얼룩은 그 자리와 상관없이 왼쪽과 오른쪽 땅 위에 있고, 화살표 방향으로 미끄러진다. 구름 위치와 맞지 않아도 된다. 얼룩은 지형 셰이더가 빛을 깎아 만든 것이다. 아래 칸은 위에서 본 월드 xz 지도다. 격자 위에 점선 테두리의 얼룩 셋이 시각 t0의 위치이고, 채운 얼룩 셋이 시간이 흐른 뒤 t1의 위치다. 바람 벡터 uWind는 (3.0, 1.2)로 x와 z가 커지는 쪽을 가리키고, 코드가 샘플 좌표에 uWind 곱하기 uTime을 더하므로 얼룩은 그 반대인 마이너스 uWind 쪽으로 흐른다. 샘플 좌표 식은 cloudUv = (xz + uWind·uTime)·uCloudScale이다." viewBox="0 0 320 540" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>구름 그림자: 하늘의 구름과 따로, 월드 좌표 위를 흐르는 노이즈 (커뮤니티 추정)</title>
  <defs>
    <marker id="m11-cl-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
    <marker id="m11-cl-arrow-ink" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">땅 위의 구름 그림자</text>
  <rect x="40" y="32" width="240" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="160" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티 추정: 화면 관찰 · 개발사 진술 아님</text>
  <!-- A. side section -->
  <rect x="12" y="62" width="296" height="172" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="22" y="80" font-size="12" font-weight="700" fill="currentColor">옆에서 본 단면</text>
  <path d="M12,190 Q60,176 110,186 T210,184 T308,180 L308,234 L12,234 Z" fill="var(--orc-green)" fill-opacity="0.3"/>
  <path d="M118,112 C114,100 128,94 138,98 C142,88 160,88 166,96 C176,92 188,100 184,110 C188,118 178,122 170,120 L126,120 C118,120 114,116 118,112 Z" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="196" y="108" font-size="11" fill="currentColor">하늘의 구름 카드</text>
  <g stroke="currentColor" stroke-opacity="0.5" stroke-width="1" stroke-dasharray="3 3" fill="none">
    <line x1="128" y1="122" x2="128" y2="188"/><line x1="178" y1="122" x2="178" y2="188"/>
    <ellipse cx="153" cy="190" rx="25" ry="4"/>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="196" y="146">구름 위치와</text>
    <text x="196" y="160">맞지 않아도 됨</text>
  </g>
  <g fill="var(--border-strong)" fill-opacity="0.45">
    <ellipse cx="60" cy="182" rx="26" ry="4"/><ellipse cx="258" cy="177" rx="28" ry="4"/>
  </g>
  <g stroke="var(--accent-color)" stroke-width="1.8" marker-end="url(#m11-cl-arrow)">
    <line x1="40" y1="170" x2="84" y2="170"/><line x1="236" y1="168" x2="282" y2="168"/>
  </g>
  <text x="22" y="222" font-size="11" fill="currentColor">노이즈 얼룩 층: 지형 셰이더가 빛을 깎는다</text>
  <!-- B. top-down world xz map -->
  <rect x="12" y="244" width="296" height="288" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="22" y="262" font-size="12" font-weight="700" fill="currentColor">위에서 본 지도 · 월드 xz</text>
  <rect x="32" y="272" width="264" height="144" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <g stroke="currentColor" stroke-opacity="0.18" stroke-width="1">
    <line x1="65" y1="272" x2="65" y2="416"/><line x1="98" y1="272" x2="98" y2="416"/><line x1="131" y1="272" x2="131" y2="416"/>
    <line x1="164" y1="272" x2="164" y2="416"/><line x1="197" y1="272" x2="197" y2="416"/><line x1="230" y1="272" x2="230" y2="416"/>
    <line x1="263" y1="272" x2="263" y2="416"/>
    <line x1="32" y1="308" x2="296" y2="308"/><line x1="32" y1="344" x2="296" y2="344"/><line x1="32" y1="380" x2="296" y2="380"/>
  </g>
  <!-- t1: filled (after dt), shifted by -uWind -->
  <g fill="var(--border-strong)" fill-opacity="0.4">
    <path transform="translate(164,352)" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
    <path transform="translate(216,298) scale(0.8)" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
    <path transform="translate(64,374) scale(0.7)" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
  </g>
  <!-- t0: dashed outline -->
  <g fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 2">
    <path transform="translate(210,370)" vector-effect="non-scaling-stroke" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
    <path transform="translate(262,316) scale(0.8)" vector-effect="non-scaling-stroke" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
    <path transform="translate(110,392) scale(0.7)" vector-effect="non-scaling-stroke" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
  </g>
  <g stroke="var(--accent-color)" stroke-width="1.8" marker-end="url(#m11-cl-arrow)">
    <line x1="206" y1="368" x2="170" y2="354"/><line x1="256" y1="314" x2="222" y2="300"/><line x1="104" y1="390" x2="70" y2="377"/>
  </g>
  <line x1="44" y1="288" x2="90" y2="306" stroke="currentColor" stroke-width="1.6" stroke-dasharray="4 2" marker-end="url(#m11-cl-arrow-ink)"/>
  <text x="94" y="312" font-size="11" font-weight="700" fill="currentColor">uWind</text>
  <!-- legend -->
  <g stroke="currentColor" stroke-width="1.4" marker-end="url(#m11-cl-arrow-ink)">
    <line x1="32" y1="432" x2="56" y2="432"/><line x1="32" y1="432" x2="32" y2="456"/>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="60" y="436">x</text><text x="37" y="460">z</text>
  </g>
  <path transform="translate(92,436) scale(0.3)" vector-effect="non-scaling-stroke" fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 2" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
  <text x="104" y="440" font-size="11" fill="currentColor">t0</text>
  <path transform="translate(138,436) scale(0.3)" fill="var(--border-strong)" fill-opacity="0.4" d="M-26,-4 C-24,-18 -6,-20 4,-14 C14,-22 30,-14 28,-2 C34,8 22,20 8,16 C-2,24 -20,20 -22,10 C-32,8 -32,0 -26,-4 Z"/>
  <text x="150" y="440" font-size="11" fill="currentColor">t1 = t0 + Δt</text>
  <line x1="84" y1="456" x2="106" y2="456" stroke="var(--accent-color)" stroke-width="1.8" marker-end="url(#m11-cl-arrow)"/>
  <text x="112" y="460" font-size="11" fill="currentColor">얼룩이 흐르는 방향 = −uWind</text>
  <line x1="84" y1="474" x2="106" y2="474" stroke="currentColor" stroke-width="1.6" stroke-dasharray="4 2" marker-end="url(#m11-cl-arrow-ink)"/>
  <text x="112" y="478" font-size="11" fill="currentColor">uWind = (3.0, 1.2) · x, z 성분</text>
  <text x="22" y="500" font-size="11" fill="currentColor" style="font-family: var(--font-mono)">cloudUv = (xz + uWind·uTime)·uCloudScale</text>
  <text x="22" y="520" font-size="11" fill="var(--text-light)">샘플을 +uWind로 밀면 얼룩은 반대로 흐른다</text>
</svg>
<figcaption>구름 그림자는 하늘의 구름이 드리운 것이 아니라 월드 좌표 위를 흐르는 노이즈라는 커뮤니티 관찰을, 이 모듈의 지형 셰이더 식으로 옮긴 그림입니다.</figcaption>
</figure>

## 개념: 시간 값 하나와 높이 안개

시간대 시스템의 데이터 모양은 **키 표**입니다. 0·6·12·18시에 태양 고도·방위·색·세기, 하늘 3색, 환경광 색, 밤 정도(`night`)를 적고, 그 사이는 보간합니다. 24시는 0시와 같은 키여서 하루가 한 바퀴 돕니다. 이 표가 유일한 원천이고, 태양·반구광·하늘·지형·안개·캐릭터는 모두 이 표에서 값을 받기만 합니다. 표의 숫자는 **이 커리큘럼의 출발 가설**이고, 아트 디렉션에 맞춰 고칠 값입니다.

| 표에서 읽는 값 | 받는 곳 |
| --- | --- |
| `elev`, `azim` | 방향광 위치, 하늘의 해 원반, 지형과 캐릭터의 빛 방향 |
| `sun`, `power` | 방향광 색과 세기, 지형의 직사광 |
| `top`, `mid`, `hor` | 하늘 3색. `hor`는 안개 색도 겸한다 |
| `amb` | 반구광의 땅 쪽 색, 지형의 환경광 |
| `night` | 캐릭터 램프의 낮·밤 행 섞기, 구름 그림자 세기 |

**안개 색은 지평선 색과 같게 둡니다.** 그래야 먼 산이 하늘로 녹아들고, 시간대가 바뀔 때 안개만 튀지 않습니다. 높이 안개는 거리 안개에 높이 감쇠를 곱한 것입니다. 거리 항은 three.js [Fog](https://threejs.org/docs/pages/Fog.html)처럼 near와 far 사이에서 0에서 1로 오르고, 높이 항 `exp(-max(y, 0) * falloff)`는 골짜기에서 짙고 능선에서 옅습니다. three.js 기본 안개는 거리만 보므로([비HoYo 공식] [FogExp2](https://threejs.org/docs/pages/FogExp2.html)도 마찬가지), 높이 항은 지형 셰이더에 직접 씁니다. 집 같은 표준 재질에는 같은 색과 거리의 `THREE.Fog`를 겁니다.

**캐릭터 램프의 낮·밤 행.** 커뮤니티 분석은 원신 캐릭터의 그림자 램프가 10행이고, 앞 5행은 따뜻한 낮용, 뒤 5행은 차가운 밤용이라고 읽습니다([커뮤니티] [원신 캐릭터 셰이더 분석 재현](https://juejin.cn/post/7207631397094948920)). 작성자 스스로 셰이더를 역분석하지 않고 시각 효과로만 맞췄다고 밝히고, 그림에는 추출 에셋이 쓰였으므로 **추정이고, 기법만 참고**합니다. 이 10행 구성은 낮 행과 밤 행을 나눈다는 생각의 출처일 뿐입니다. 이 커리큘럼의 램프는 M3에서 만든 256×8 `ramp.png`입니다. 아래에서부터 0~3행이 재질 넷(피부·옷·머리카락·금속)의 낮 행이고 4~7행이 같은 재질의 밤 행이어서, 재질 `m`의 낮 행은 `m`, 밤 행은 `m + 4`입니다. 이 모듈은 키 표의 `night` 값을 M5 셰이더가 이미 갖고 있는 `uNight` 유니폼에 넣어 두 행을 섞습니다. 캐릭터와 장면을 별도 패스로 렌더링한다는 보도([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html))와 같은 방향으로, 캐릭터의 그림자 색을 장면 조명이 아니라 **램프 텍스처가** 정하게 하는 것입니다.

<figure class="post-figure">
<svg role="img" aria-label="키 표를 시간축으로 펼친 그래프. 가로축은 0시, 6시, 12시, 18시, 24시이고 24시는 0시와 같다. 첫째 줄은 태양 고도 elev 꺾은선이다. 0시 40도는 태양 자리에 둔 달이고, 6시 8도, 12시 65도, 18시 6도, 24시 다시 40도이며 키 사이는 직선으로 보간한다. 둘째 줄은 하늘 3색 띠로, 천정, 중간, 지평선 색이 시간에 따라 바뀐다. 0시와 24시는 남색 밤, 6시는 분홍과 주황 지평선, 12시는 옅은 낮 하늘, 18시는 붉은 중간과 진한 주황 지평선이다. 띠의 색은 테마 색으로 본뜬 근사이고 실제 값은 코드의 hex다. 셋째 줄은 밤 정도 night 꺾은선으로 0시 1, 6시와 12시 0, 18시 0.3, 24시 1이다. 17.5시에 세로 점선 커서가 세 줄을 가로지른다. 17.5시는 12시에서 18시로 가는 구간의 92퍼센트 지점이어서, 보간값은 태양 고도 약 11도, night 약 0.28이고, 하늘 3색은 18시 키의 색에 가깝다. 맨 아래 점선 칩: 값은 이 커리큘럼의 출발 가설이다." viewBox="0 0 320 462" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>키 표를 시간축으로: 태양 고도 · 하늘 3색 · night, 17.5시 커서에서 보간값 읽기</title>
  <defs>
    <linearGradient id="m11-kg-top" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" style="stop-color: var(--lore-arcane); stop-opacity: 0.95"/>
      <stop offset="0.25" style="stop-color: var(--lore-arcane); stop-opacity: 0.5"/>
      <stop offset="0.5" style="stop-color: var(--lore-arcane); stop-opacity: 0.65"/>
      <stop offset="0.75" style="stop-color: var(--lore-arcane); stop-opacity: 0.8"/>
      <stop offset="1" style="stop-color: var(--lore-arcane); stop-opacity: 0.95"/>
    </linearGradient>
    <linearGradient id="m11-kg-mid" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" style="stop-color: var(--lore-arcane); stop-opacity: 0.8"/>
      <stop offset="0.25" style="stop-color: var(--accent-color); stop-opacity: 0.3"/>
      <stop offset="0.5" style="stop-color: var(--lore-arcane); stop-opacity: 0.4"/>
      <stop offset="0.75" style="stop-color: var(--accent-color); stop-opacity: 0.6"/>
      <stop offset="1" style="stop-color: var(--lore-arcane); stop-opacity: 0.8"/>
    </linearGradient>
    <linearGradient id="m11-kg-hor" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" style="stop-color: var(--lore-arcane); stop-opacity: 0.65"/>
      <stop offset="0.25" style="stop-color: var(--gold); stop-opacity: 0.6"/>
      <stop offset="0.5" style="stop-color: var(--lore-arcane); stop-opacity: 0.2"/>
      <stop offset="0.75" style="stop-color: var(--gold); stop-opacity: 0.85"/>
      <stop offset="1" style="stop-color: var(--lore-arcane); stop-opacity: 0.65"/>
    </linearGradient>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">키 표를 시간축으로 펼치면</text>
  <!-- key-hour grid -->
  <g stroke="currentColor" stroke-opacity="0.15" stroke-width="1">
    <line x1="48" y1="56" x2="48" y2="330"/><line x1="110" y1="56" x2="110" y2="330"/><line x1="172" y1="56" x2="172" y2="330"/>
    <line x1="234" y1="56" x2="234" y2="330"/><line x1="296" y1="56" x2="296" y2="330"/>
  </g>
  <!-- row A: sun elevation -->
  <text x="12" y="46" font-size="12" font-weight="700" fill="currentColor">태양 고도 elev</text>
  <line x1="48" y1="140" x2="296" y2="140" stroke="currentColor" stroke-opacity="0.5" stroke-width="1"/>
  <polyline points="48,94.3 110,130.9 172,65.7 234,133.1 296,94.3" fill="none" stroke="var(--gold)" stroke-width="2.4" stroke-linejoin="round"/>
  <g fill="var(--gold)">
    <circle cx="48" cy="94.3" r="3"/><circle cx="110" cy="130.9" r="3"/><circle cx="172" cy="65.7" r="3"/>
    <circle cx="234" cy="133.1" r="3"/><circle cx="296" cy="94.3" r="3"/>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="54" y="88">40° 달</text>
    <text x="180" y="66">65°</text>
    <text x="110" y="153" text-anchor="middle">8°</text>
    <text x="238" y="153">6°</text>
  </g>
  <!-- row B: sky three colours (token approximations) -->
  <text x="12" y="168" font-size="12" font-weight="700" fill="currentColor">하늘 3색 · top · mid · hor</text>
  <rect x="48" y="176" width="248" height="16" fill="url(#m11-kg-top)" stroke="currentColor" stroke-opacity="0.4" stroke-width="1"/>
  <rect x="48" y="194" width="248" height="16" fill="url(#m11-kg-mid)" stroke="currentColor" stroke-opacity="0.4" stroke-width="1"/>
  <rect x="48" y="212" width="248" height="16" fill="url(#m11-kg-hor)" stroke="currentColor" stroke-opacity="0.4" stroke-width="1"/>
  <g font-size="11" fill="currentColor" text-anchor="end">
    <text x="44" y="188">천정</text><text x="44" y="206">중간</text><text x="44" y="224">지평선</text>
  </g>
  <text x="12" y="244" font-size="11" fill="var(--text-light)">색은 테마 색으로 본뜬 근사</text>
  <!-- row C: night -->
  <text x="12" y="266" font-size="12" font-weight="700" fill="currentColor">밤 정도 night</text>
  <line x1="48" y1="282" x2="296" y2="282" stroke="currentColor" stroke-opacity="0.3" stroke-width="1" stroke-dasharray="3 3"/>
  <line x1="48" y1="330" x2="296" y2="330" stroke="currentColor" stroke-opacity="0.5" stroke-width="1"/>
  <polyline points="48,282 110,330 172,330 234,315.6 296,282" fill="none" stroke="var(--lore-arcane)" stroke-width="2.4" stroke-linejoin="round"/>
  <g fill="var(--lore-arcane)">
    <circle cx="48" cy="282" r="3"/><circle cx="110" cy="330" r="3"/><circle cx="172" cy="330" r="3"/>
    <circle cx="234" cy="315.6" r="3"/><circle cx="296" cy="282" r="3"/>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="44" y="286" text-anchor="end">1</text>
    <text x="44" y="334" text-anchor="end">0</text>
    <text x="238" y="328">0.3</text>
  </g>
  <!-- time axis -->
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="48" y="348">0시</text><text x="110" y="348">6</text><text x="172" y="348">12</text><text x="234" y="348">18</text>
    <text x="296" y="348" text-anchor="end">24=0</text>
  </g>
  <!-- cursor at 17.5 h -->
  <line x1="228.8" y1="54" x2="228.8" y2="336" stroke="var(--accent-color)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="228.8" y="50" text-anchor="middle" font-size="11" font-weight="700" fill="var(--accent-color)">17.5시</text>
  <g fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2">
    <circle cx="228.8" cy="127.4" r="4"/><circle cx="228.8" cy="316.8" r="4"/>
  </g>
  <g stroke="var(--accent-color)" stroke-width="2.4">
    <line x1="228.8" y1="176" x2="228.8" y2="192"/><line x1="228.8" y1="194" x2="228.8" y2="210"/><line x1="228.8" y1="212" x2="228.8" y2="228"/>
  </g>
  <g font-size="11" font-weight="700" fill="var(--accent-color)">
    <text x="236" y="112">≈11°</text>
    <text x="224" y="308" text-anchor="end">≈0.28</text>
  </g>
  <!-- readout -->
  <rect x="12" y="358" width="296" height="62" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="22" y="377" font-size="12" font-weight="700" fill="currentColor">17.5시 = 12시 → 18시 구간의 92%</text>
  <text x="22" y="395" font-size="11" fill="currentColor">elev ≈ 11° · night ≈ 0.28</text>
  <text x="22" y="411" font-size="11" fill="currentColor">하늘 3색은 18시 키의 색에 가깝다</text>
  <rect x="60" y="432" width="200" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="160" y="446" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">값은 이 커리큘럼의 출발 가설</text>
</svg>
<figcaption>슬라이더가 어느 시각을 가리키든 모든 값은 같은 키 표에서 보간됩니다. 색 띠는 테마 색으로 본뜬 근사이고 실제 값은 코드의 hex입니다.</figcaption>
</figure>

## 개념: 후처리 순서와 ACES 대신 LUT

three.js의 [EffectComposer](https://threejs.org/docs/pages/EffectComposer.html)는 후처리 패스를 순서대로 실행하는 체인이고 `WebGLRenderer`에서만 동작합니다([비HoYo 공식]). 이 모듈의 순서는 다음과 같습니다.

1. `RenderPass`가 장면을 HDR 렌더 타깃에 그립니다. 하늘의 해 원반처럼 1을 넘는 값이 이 단계에서 살아 있습니다.
2. [UnrealBloomPass](https://threejs.org/docs/pages/UnrealBloomPass.html)가 밝기 임계값을 넘는 부분만 번지게 합니다. 문서는 이 패스를 쓸 때 렌더러의 톤 매핑을 켜야 한다고 적습니다.
3. [OutputPass](https://threejs.org/docs/pages/OutputPass.html)가 렌더러 설정에서 톤 매핑과 색 공간을 읽어 적용합니다. 문서는 이 패스를 보통 체인의 끝에 두라고 합니다.
4. [LUTPass](https://threejs.org/docs/pages/LUTPass.html)가 3D 텍스처로 색을 보정합니다. three.js 공식 [3D LUT 예제](https://threejs.org/examples/webgl_postprocessing_3dlut.html)도 `RenderPass` → `OutputPass` → `LUTPass` 순서를 씁니다. 이 모듈도 예제를 따라 LUT를 톤 매핑 뒤, 화면에 표시될 값에 겁니다.

원신 콘솔판이 ACES 대신 LUT를 쓴 이유를 슬라이드는 자세히 설명하지 않습니다. 이 커리큘럼은 이것을 "톤 매핑 곡선이 색을 바꾸지 않게 하고, 색의 최종 결정은 아티스트가 만든 LUT에 맡긴다"는 뜻으로 **해석**합니다. 그래서 three.js에서는 색조를 덜 건드리는 `THREE.NeutralToneMapping`을 기본으로 두고, 비교용으로 `THREE.ACESFilmicToneMapping`을 키 하나로 바꿔 봅니다. 두 곡선이 내 장면의 툰 색을 어떻게 바꾸는지는 직접 켜고 꺼서 확인합니다. 스타레일 재현 프로젝트도 커스텀 블룸과 톤 매핑을 룩의 일부로 다룹니다([커뮤니티] [StarRailNPRShader 문서](https://srshader.stalomeow.com/latest/), 추출 에셋 전제, 기법만 참고).

## 실습 1: Blender 시간대 4종과 하늘 두 가지

1. 아래 스크립트를 `m11_tod.py`로 저장합니다. 땅·상자 집·캐릭터 자리 구를 놓고, 키 표 `KEYS`에서 태양과 하늘 값을 보간합니다.
2. 월드 노드에는 하늘 두 가지를 만듭니다. 하나는 `PREETHAM` 모드의 Sky Texture이고, 하나는 시선 방향의 Z를 Color Ramp에 넣은 그라디언트입니다. 램프 위치 0·0.15·0.6은 three.js 하늘 셰이더의 `smoothstep` 구간과 같고, 보간을 `EASE`로 두어 구간 안의 곡선도 `smoothstep`과 맞춥니다.
3. 백그라운드로 실행합니다. `blender --factory-startup -b --python m11_tod.py -- ./out` 결과로 시간대 4종 × 하늘 2종, 8장이 생깁니다.
4. 8장을 2열로 붙여 비교합니다. 왼쪽 그라디언트 열은 표의 색이 그대로 나오고, 오른쪽 Preetham 열은 태양 고도가 색을 정합니다.
5. 밤 칸을 봅니다. 이 표는 밤에 고도 40°의 "달"을 태양 자리에 둡니다. Preetham 하늘은 달과 해를 구분하지 못하므로 **밤인데 낮 하늘**이 나옵니다. 물리 하늘로 밤을 만들려면 태양을 지평선 아래로 내리고 달빛은 별도 광원으로 두어야 합니다. 그라디언트 하늘은 표의 남색을 그대로 칠합니다. 툰 하늘이 그라디언트를 쓰는 이유가 여기서 보입니다.

```python
# m11_tod.py: 시간 값 하나로 태양과 하늘을 바꾸고 4시간대 x 2하늘(그라디언트, Preetham)을 렌더한다
# 실행: blender --factory-startup -b --python m11_tod.py -- <출력 폴더>
import bpy, math, os, sys

# 시간대 키 표 (이 커리큘럼의 출발 가설 값). three.js의 tod.js도 같은 표에 열 두 개를 더해 쓴다.
KEYS = [
    (0,  dict(elev=40, azim=200, sun="#8ca6ff", power=0.4, top="#050818", mid="#0d1633", hor="#1c2a4d")),
    (6,  dict(elev=8,  azim=90,  sun="#ffc08c", power=2.0, top="#5b8fd9", mid="#e0c2b3", hor="#ffb373")),
    (12, dict(elev=65, azim=180, sun="#fff8e6", power=3.0, top="#3373e6", mid="#73b3f2", hor="#cce6ff")),
    (18, dict(elev=6,  azim=270, sun="#ff804d", power=1.8, top="#40408c", mid="#d97373", hor="#ff8c40")),
]
KEYS.append((24, KEYS[0][1]))                    # 24시 = 0시 (한 바퀴)

def srgb_to_linear(hex_):
    c = [int(hex_[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    return [x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in c]

def sample(hours):
    """시각(0~24)을 받아 앞뒤 키를 선형 보간한 상태를 돌려준다. 색은 선형 공간에서 섞는다."""
    hours %= 24
    for (h0, a), (h1, b) in zip(KEYS, KEYS[1:]):
        if h0 <= hours <= h1:
            t = (hours - h0) / (h1 - h0)
            out = {}
            for k in a:
                if isinstance(a[k], str):
                    out[k] = [x + (y - x) * t for x, y in zip(srgb_to_linear(a[k]), srgb_to_linear(b[k]))]
                else:
                    out[k] = a[k] + (b[k] - a[k]) * t
            return out

def sun_dir(s):
    e, a = math.radians(s["elev"]), math.radians(s["azim"])
    return (math.cos(e) * math.sin(a), -math.cos(e) * math.cos(a), math.sin(e))

def build_scene():
    for ob in list(bpy.data.objects):
        bpy.data.objects.remove(ob)
    sc = bpy.context.scene
    engines = [i.identifier for i in bpy.types.RenderSettings.bl_rna.properties["engine"].enum_items]
    sc.render.engine = next(e for e in engines if "EEVEE" in e)
    views = [i.identifier for i in sc.view_settings.bl_rna.properties["view_transform"].enum_items]
    if "Standard" in views:
        sc.view_settings.view_transform = "Standard"   # 기본 AgX 곡선 대신 표의 색을 그대로 본다
    sc.render.resolution_x, sc.render.resolution_y = 480, 270

    bpy.ops.mesh.primitive_plane_add(size=60)
    bpy.ops.mesh.primitive_cube_add(size=3, location=(4, 3, 1.5))
    bpy.ops.mesh.primitive_uv_sphere_add(radius=1, location=(0, 0, 1))   # 캐릭터 자리
    sun = bpy.data.objects.new("sun", bpy.data.lights.new("sun", "SUN"))
    sc.collection.objects.link(sun)
    cam = bpy.data.objects.new("cam", bpy.data.cameras.new("cam"))
    sc.collection.objects.link(cam)
    sc.camera = cam
    cam.location = (-9, -9, 2.5)
    cam.rotation_euler = (math.radians(88), 0, math.radians(-45))

    world = bpy.data.worlds.new("tod")
    sc.world = world
    world.use_nodes = True                        # 4.x에서 필요. 5.x에서는 경고만 나온다
    wt = world.node_tree
    bg = next(n for n in wt.nodes if n.type == "BACKGROUND")
    sky = wt.nodes.new("ShaderNodeTexSky")
    sky.sky_type = "PREETHAM"                     # three.js Sky와 같은 모델
    coord = wt.nodes.new("ShaderNodeTexCoord")
    sep = wt.nodes.new("ShaderNodeSeparateXYZ")
    grad = wt.nodes.new("ShaderNodeValToRGB")
    wt.links.new(coord.outputs["Generated"], sep.inputs[0])
    wt.links.new(sep.outputs["Z"], grad.inputs["Fac"])
    grad.color_ramp.elements.new(0.5)
    grad.color_ramp.interpolation = "EASE"       # three.js 하늘 셰이더의 smoothstep과 같은 곡선
    return dict(sun=sun, sky=sky, grad=grad, bg=bg, wt=wt)

def apply_time(rig, hours, sky_mode):
    s = sample(hours)
    d = sun_dir(s)
    sun = rig["sun"]
    sun.rotation_euler = (math.radians(90 - s["elev"]), 0, math.radians(s["azim"]))   # 빛의 -Z가 -d를 향한다
    sun.data.color = s["sun"]
    sun.data.energy = s["power"]
    rig["sky"].sun_direction = d
    els = rig["grad"].color_ramp.elements                # 시선 방향 Z: 0=지평선, 1=천정
    els[0].position, els[0].color = 0.0, (*s["hor"], 1)
    els[1].position, els[1].color = 0.15, (*s["mid"], 1)
    els[2].position, els[2].color = 0.6, (*s["top"], 1)
    src = rig["sky"].outputs["Color"] if sky_mode == "preetham" else rig["grad"].outputs["Color"]
    rig["wt"].links.new(src, rig["bg"].inputs["Color"])

def main():
    argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
    out = argv[0] if argv else "m11_out"          # 인자가 없으면 현재 폴더 아래 m11_out
    os.makedirs(out, exist_ok=True)
    rig = build_scene()
    for name, hours in (("morning", 6.5), ("noon", 12), ("evening", 17.5), ("night", 0)):
        for mode in ("gradient", "preetham"):
            apply_time(rig, hours, mode)
            bpy.context.scene.render.filepath = os.path.join(out, f"tod_{name}_{mode}.png")
            bpy.ops.render.render(write_still=True)
            print("RENDERED", name, mode)

main()
```

Blender 5.3에서 이 스크립트로 8장을 렌더해 비교했습니다(측정). 그라디언트 열은 아침 분홍, 낮 파랑, 저녁 주황, 밤 남색이 표대로 나왔고, Preetham 열은 Standard 뷰에서 전반적으로 옅었으며 밤 칸은 위 5단계에서 말한 대로 낮 하늘이었습니다. 캐릭터 자리의 구에는 M4의 툰 재질을 입혀 같은 비교를 해 봅니다. Sky Texture는 Blender 버전에 따라 모델 목록이 다르지만 `PREETHAM`은 4.2와 5.3에 모두 있습니다.

## 실습 2: three.js 하늘·구름 그림자·높이 안개·시간대·후처리

1. 키 표와 적용 함수를 `tod.js`에 둡니다. Blender 표에 `amb`(환경광)와 `night`(램프 행) 열을 더했습니다. 방위 규약은 Blender와 같아서, glTF 축 변환(Blender `(x, y, z)` → three.js `(x, z, -y)`)을 거치면 두 도구의 태양 방향이 일치합니다. 이 일치는 여러 시각에서 수치로 확인했습니다. `applyTime`은 `terrain`과 `character`를 넘겼을 때만 그 재질에 쓰고, `character`에는 재질 하나나 재질 배열을 받습니다. M13은 지형이 `MeshToonMaterial`이라 `terrain`을 빼고, `character`에 M5 재질 배열(몸·얼굴·머리카락)을 넘깁니다.
2. `materials.js`에 재질 세 개를 둡니다. 하늘은 반지름 400의 구 안쪽 면에 그라디언트를 그리고 카메라를 따라다닙니다. 지형은 툰 한 단 조명에 흐르는 구름 그림자와 높이 안개를 더합니다. 캐릭터 자리의 구는 M3 램프와 행 배치가 같은 대역 텍스처에서 낮 행 `m`과 밤 행 `m + 4`를 읽어 `uNight`로 섞습니다. 유니폼 이름(`uRampMap`, `uLightDir`, `uNight`)과 가로 좌표 `t`는 M5의 캐릭터 셰이더와 같습니다. 구에는 라이트맵이 없으므로 재질 번호는 `uMaterialId` 유니폼으로 주고 그림자 가중치 G는 중립값 0.5로 둔 것만 다릅니다. M5의 캐릭터 셰이더는 `uNight`(기본값 0)를 이미 갖고 있어서, 구 대신 M5 재질을 `character`로 넘기면 `applyTime`이 키 표의 `night` 열로 그 유니폼을 채웁니다. M5의 `updateToonUniforms`는 `night` 인자를 생략하면 이 값을 그대로 둡니다.
3. `post.js`는 3D LUT를 코드로 만들고 컴포저를 조립합니다. LUT는 채도를 15% 올리고, 밝은 곳을 조금 따뜻하게, 어두운 곳을 조금 푸르게 미는 예시입니다. 외부 `.cube` 파일을 쓰려면 `LUTCubeLoader`가 돌려주는 `texture3D`를 같은 자리에 넣습니다.
4. `main.js`가 장면을 조립합니다. 슬라이더로 시간을 바꾸고, `1` 블룸, `2` LUT, `3` 톤 매핑(Neutral → ACES → None), `4` 안개를 켜고 끕니다. None은 비교용입니다. 톤 매핑을 끄면 블룸이 더한 1 이상의 값이 그대로 잘려 하얗게 뜨므로 결과물에는 쓰지 않습니다.
5. 시간대 넷(6.5·12·17.5·0시)마다 효과를 하나씩 끈 스크린숏을 찍고, 휴대폰에서 각 상태의 프레임 간격을 기록합니다. 화면의 ms 값은 `requestAnimationFrame` 간격이라 화면 주사율에 묶이고 GPU 시간이 아닙니다. 차이가 안 보이면 `setPixelRatio`를 올려 부하를 키우거나, 브라우저 성능 패널로 GPU 시간을 봅니다.

```js
// tod.js: 시간 값 하나 -> 태양·하늘·환경광·안개·램프 행
import * as THREE from 'three';

// Blender 스크립트와 같은 키 표에 amb, night 열을 더했다. 값은 이 커리큘럼의 출발 가설이다.
const KEYS = [
  { h: 0,  elev: 40, azim: 200, power: 0.4, night: 1,   sun: '#8ca6ff', top: '#050818', mid: '#0d1633', hor: '#1c2a4d', amb: '#1f2747' },
  { h: 6,  elev: 8,  azim: 90,  power: 2.0, night: 0,   sun: '#ffc08c', top: '#5b8fd9', mid: '#e0c2b3', hor: '#ffb373', amb: '#8c8090' },
  { h: 12, elev: 65, azim: 180, power: 3.0, night: 0,   sun: '#fff8e6', top: '#3373e6', mid: '#73b3f2', hor: '#cce6ff', amb: '#99a6bf' },
  { h: 18, elev: 6,  azim: 270, power: 1.8, night: 0.3, sun: '#ff804d', top: '#40408c', mid: '#d97373', hor: '#ff8c40', amb: '#806680' },
];
const COLORS = ['sun', 'top', 'mid', 'hor', 'amb'];
const NUMBERS = ['elev', 'azim', 'power', 'night'];
const PARSED = KEYS.map((k) => ({ ...k, ...Object.fromEntries(COLORS.map((c) => [c, new THREE.Color(k[c])])) }));
PARSED.push({ ...PARSED[0], h: 24 });

export function sampleTime(hours) {
  const h = ((hours % 24) + 24) % 24;
  const i = PARSED.findIndex((k) => k.h > h);
  const a = PARSED[i - 1];
  const b = PARSED[i];
  const t = (h - a.h) / (b.h - a.h);
  const s = { hours: h };
  for (const n of NUMBERS) s[n] = THREE.MathUtils.lerp(a[n], b[n], t);
  for (const c of COLORS) s[c] = new THREE.Color().lerpColors(a[c], b[c], t);
  s.sunDir = new THREE.Vector3().setFromSphericalCoords(
    1, THREE.MathUtils.degToRad(90 - s.elev), THREE.MathUtils.degToRad(s.azim));
  return s;
}

export function applyTime(s, { scene, sun, hemi, sky, terrain, character }) {
  sun.position.copy(s.sunDir).multiplyScalar(100);
  sun.color.copy(s.sun);
  sun.intensity = s.power;
  hemi.color.copy(s.top);
  hemi.groundColor.copy(s.amb);
  scene.fog.color.copy(s.hor);                      // 먼 땅이 지평선 색으로 녹는다

  sky.uniforms.uTop.value.copy(s.top);
  sky.uniforms.uMid.value.copy(s.mid);
  sky.uniforms.uHor.value.copy(s.hor);
  sky.uniforms.uSunDir.value.copy(s.sunDir);
  sky.uniforms.uSunColor.value.copy(s.sun);

  if (terrain) {                                    // 이 모듈의 구름 그림자·높이 안개 지형
    terrain.uniforms.uSunDir.value.copy(s.sunDir);
    terrain.uniforms.uSunColor.value.copy(s.sun).multiplyScalar(s.power / 3);
    terrain.uniforms.uAmbient.value.copy(s.amb);
    terrain.uniforms.uFogColor.value.copy(s.hor);
    terrain.uniforms.uCloudStrength.value = 0.35 * (1 - s.night);
  }
  for (const material of [character ?? []].flat()) {   // 이 모듈의 구, 또는 유니폼 이름이 같은 M5 재질(여럿이면 배열)
    material.uniforms.uLightDir.value.copy(s.sunDir);
    material.uniforms.uNight.value = s.night;       // 0이면 낮 행 m, 1이면 밤 행 m + 4
  }
}
```

```js
// materials.js: 그라디언트 하늘, 구름 그림자·높이 안개 지형, 낮/밤 램프 행 캐릭터
import * as THREE from 'three';

export function makeSky() {
  const material = new THREE.ShaderMaterial({
    uniforms: {
      uTop: { value: new THREE.Color() },
      uMid: { value: new THREE.Color() },
      uHor: { value: new THREE.Color() },
      uSunDir: { value: new THREE.Vector3(0, 1, 0) },
      uSunColor: { value: new THREE.Color() },
    },
    vertexShader: /* glsl */ `
      varying vec3 vDir;
      void main() {
        vDir = position;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }`,
    fragmentShader: /* glsl */ `
      uniform vec3 uTop, uMid, uHor, uSunDir, uSunColor;
      varying vec3 vDir;
      void main() {
        vec3 d = normalize(vDir);
        vec3 col = mix(uHor, uMid, smoothstep(0.0, 0.15, d.y));   // Blender 램프의 0, 0.15
        col = mix(col, uTop, smoothstep(0.15, 0.6, d.y));          // 0.15, 0.6
        float disc = smoothstep(0.9975, 0.999, dot(d, normalize(uSunDir)));
        gl_FragColor = vec4(col + uSunColor * disc * 2.0, 1.0);    // 1을 넘겨 블룸에 걸리게
      }`,
    side: THREE.BackSide,
    depthWrite: false,
  });
  const sky = new THREE.Mesh(new THREE.SphereGeometry(400, 32, 16), material);
  sky.frustumCulled = false;
  sky.renderOrder = -1;
  return sky;
}

export function makeTerrainMaterial() {
  return new THREE.ShaderMaterial({
    uniforms: {
      uTime: { value: 0 },
      uBase: { value: new THREE.Color('#7fae5a') },
      uSunDir: { value: new THREE.Vector3(0, 1, 0) },
      uSunColor: { value: new THREE.Color() },
      uAmbient: { value: new THREE.Color() },
      uFogColor: { value: new THREE.Color() },
      uFogNear: { value: 20 },
      uFogFar: { value: 180 },
      uFogFalloff: { value: 0.12 },
      uFogAmount: { value: 1 },
      uCloudScale: { value: 0.015 },
      uCloudStrength: { value: 0.35 },
      uWind: { value: new THREE.Vector2(3.0, 1.2) },   // 샘플 좌표를 미는 방향. 얼룩은 반대로 흐른다
    },
    vertexShader: /* glsl */ `
      varying vec3 vWorld;
      varying vec3 vNormal;
      void main() {
        vec4 w = modelMatrix * vec4(position, 1.0);
        vWorld = w.xyz;
        vNormal = normalize(mat3(modelMatrix) * normal);
        gl_Position = projectionMatrix * viewMatrix * w;
      }`,
    fragmentShader: /* glsl */ `
      uniform float uTime, uFogNear, uFogFar, uFogFalloff, uFogAmount, uCloudScale, uCloudStrength;
      uniform vec2 uWind;
      uniform vec3 uBase, uSunDir, uSunColor, uAmbient, uFogColor;
      varying vec3 vWorld;
      varying vec3 vNormal;

      float hash(vec2 p) { return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453); }
      float noise(vec2 p) {
        vec2 i = floor(p);
        vec2 f = fract(p);
        vec2 u = f * f * (3.0 - 2.0 * f);
        return mix(mix(hash(i), hash(i + vec2(1.0, 0.0)), u.x),
                   mix(hash(i + vec2(0.0, 1.0)), hash(i + vec2(1.0, 1.0)), u.x), u.y);
      }
      float fbm(vec2 p) { return 0.6 * noise(p) + 0.3 * noise(p * 2.1) + 0.1 * noise(p * 4.3); }

      void main() {
        float lit = smoothstep(0.0, 0.08, dot(normalize(vNormal), normalize(uSunDir)));

        vec2 cloudUv = (vWorld.xz + uWind * uTime) * uCloudScale;   // 지도 위를 흐르는 노이즈 (얼룩은 -uWind로 간다)
        float cloud = smoothstep(0.45, 0.65, fbm(cloudUv));
        lit *= 1.0 - cloud * uCloudStrength;

        vec3 col = uBase * (uAmbient + uSunColor * lit);

        float fogDist = smoothstep(uFogNear, uFogFar, distance(cameraPosition, vWorld));
        float fogHeight = exp(-max(vWorld.y, 0.0) * uFogFalloff);  // 낮은 곳일수록 짙다
        col = mix(col, uFogColor, fogDist * fogHeight * uFogAmount);
        gl_FragColor = vec4(col, 1.0);
      }`,
  });
}

// M3의 ramp.png(256x8)를 대신하는 3x8 텍스처. 행 배치는 같다.
// 아래에서부터 0~3행이 낮(피부, 옷, 머리카락, 금속), 4~7행이 같은 재질의 밤. 열은 어두움 -> 밝음 3단.
function makeStandInRamp() {
  const day = [['#d99a8f', '#ecc2b7', '#ffe9df'], ['#6c6f9e', '#a9a9c8', '#e6e3f2'],
               ['#4a3b52', '#776381', '#a48bb0'], ['#5b5346', '#9a8f76', '#d8cba6']];
  const NIGHT_TINT = [0.55, 0.62, 0.85];              // M3 make_ramp.py와 같은 밤 색조
  const data = new Uint8Array(3 * 8 * 4);
  day.flat().forEach((hex, i) => {
    const rgb = [1, 3, 5].map((k) => parseInt(hex.slice(k, k + 2), 16));
    data.set([...rgb, 255], i * 4);                   // 낮: 0~3행. DataTexture는 첫 줄이 v = 0이다
    data.set([...rgb.map((v, c) => Math.round(v * NIGHT_TINT[c])), 255], (i + 12) * 4);   // 밤: 4~7행
  });
  const tex = new THREE.DataTexture(data, 3, 8);
  tex.colorSpace = THREE.SRGBColorSpace;
  tex.minFilter = tex.magFilter = THREE.NearestFilter;
  tex.needsUpdate = true;
  return tex;
}

// rampMap에 M5의 loadToonMaps가 읽은 M3 ramp.png를 넘겨도 같은 행을 읽는다.
export function makeCharacterMaterial(rampMap = makeStandInRamp()) {
  return new THREE.ShaderMaterial({
    uniforms: {
      uRampMap: { value: rampMap },
      uLightDir: { value: new THREE.Vector3(0, 1, 0) },
      uNight: { value: 0 },
      uMaterialId: { value: 0 },                      // 0 = 피부. 실제 캐릭터는 M5처럼 라이트맵 A에서 m을 읽는다
    },
    vertexShader: /* glsl */ `
      varying vec3 vNormal;
      void main() {
        vNormal = normalize(mat3(modelMatrix) * normal);
        gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
      }`,
    fragmentShader: /* glsl */ `
      uniform sampler2D uRampMap;
      uniform vec3 uLightDir;
      uniform float uNight, uMaterialId;
      varying vec3 vNormal;
      void main() {
        // M5의 t = clamp(max(N·L, 0) * G * 2, 0, 1)에서 라이트맵 G를 중립값 0.5로 둔 것
        float t = clamp(max(dot(normalize(vNormal), normalize(uLightDir)), 0.0) * 0.5 * 2.0, 0.0, 1.0);
        vec3 day = texture2D(uRampMap, vec2(t, (uMaterialId + 0.5) / 8.0)).rgb;     // 낮 행 m의 가운데
        vec3 night = texture2D(uRampMap, vec2(t, (uMaterialId + 4.5) / 8.0)).rgb;   // 밤 행 m + 4의 가운데
        gl_FragColor = vec4(mix(day, night, uNight), 1.0);
      }`,
  });
}
```

```js
// post.js: 블룸 -> 톤 매핑(OutputPass) -> LUT
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';
import { LUTPass } from 'three/addons/postprocessing/LUTPass.js';

export function makeGradeLUT(size = 16) {
  const data = new Uint8Array(size ** 3 * 4);
  let i = 0;
  for (let b = 0; b < size; b++) {
    for (let g = 0; g < size; g++) {
      for (let r = 0; r < size; r++) {                    // .cube 파일과 같은 순서: r이 가장 빨리 돈다
        let c = [r, g, b].map((v) => v / (size - 1));
        const luma = 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2];
        c = c.map((v) => luma + (v - luma) * 1.15);       // 채도 15% 올림
        c = [c[0] + 0.03 * luma, c[1], c[2] + 0.04 * (1 - luma)];  // 밝은 곳은 따뜻하게, 어두운 곳은 푸르게
        for (const v of c) data[i++] = Math.round(THREE.MathUtils.clamp(v, 0, 1) * 255);
        data[i++] = 255;
      }
    }
  }
  const lut = new THREE.Data3DTexture(data, size, size, size);
  lut.minFilter = lut.magFilter = THREE.LinearFilter;
  lut.wrapS = lut.wrapT = lut.wrapR = THREE.ClampToEdgeWrapping;
  lut.unpackAlignment = 1;
  lut.needsUpdate = true;
  return lut;
}

export function makeComposer(renderer, scene, camera) {
  renderer.toneMapping = THREE.NeutralToneMapping;      // 비교: THREE.ACESFilmicToneMapping
  const composer = new EffectComposer(renderer);
  const passes = {
    render: new RenderPass(scene, camera),
    bloom: new UnrealBloomPass(new THREE.Vector2(innerWidth, innerHeight), 0.5, 0.4, 0.9),
    output: new OutputPass(),                            // 톤 매핑 + sRGB 변환
    lut: new LUTPass({ lut: makeGradeLUT(), intensity: 1 }),
  };
  for (const pass of Object.values(passes)) composer.addPass(pass);
  return { composer, passes };
}
```

```js
// main.js: 시간 슬라이더 하나로 장면 전체를 움직인다 (WebGLRenderer)
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { sampleTime, applyTime } from './tod.js';
import { makeSky, makeTerrainMaterial, makeCharacterMaterial } from './materials.js';
import { makeComposer } from './post.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
const fog = new THREE.Fog(0xffffff, 20, 180);           // 표준 재질(집)용. 지형은 자기 높이 안개를 쓴다
scene.fog = fog;
const camera = new THREE.PerspectiveCamera(55, innerWidth / innerHeight, 0.1, 1000);
camera.position.set(-16, 12, -16);
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 2, 0);

const sun = new THREE.DirectionalLight();
const hemi = new THREE.HemisphereLight();
const sky = makeSky();
scene.add(sun, hemi, sky);

const height = (x, z) => Math.sin(x * 0.05) * Math.cos(z * 0.04) * 4;
const ground = new THREE.PlaneGeometry(400, 400, 160, 160).rotateX(-Math.PI / 2);
const pos = ground.attributes.position;
for (let i = 0; i < pos.count; i++) pos.setY(i, height(pos.getX(i), pos.getZ(i)));
ground.computeVertexNormals();
const terrain = new THREE.Mesh(ground, makeTerrainMaterial());
const character = new THREE.Mesh(new THREE.SphereGeometry(1, 48, 24), makeCharacterMaterial());
character.position.set(0, height(0, 0) + 1, 0);
const house = new THREE.Mesh(new THREE.BoxGeometry(4, 3, 4), new THREE.MeshToonMaterial({ color: '#d9c7a0' }));
house.position.set(5, height(5, 4) + 1.5, 4);
scene.add(terrain, character, house);

const { composer, passes } = makeComposer(renderer, scene, camera);

const slider = Object.assign(document.createElement('input'), { type: 'range', min: 0, max: 24, step: 0.1, value: 17.5 });
const hud = document.createElement('pre');
for (const el of [slider, hud]) {
  el.style.cssText = 'position:fixed;left:12px;color:#fff;font:12px monospace;margin:0';
  document.body.appendChild(el);
}
slider.style.top = '12px';
hud.style.top = '40px';

// None은 비교용이다. 톤 매핑 없이는 블룸이 더한 1 이상의 값이 잘린다
const TONE = [['Neutral', THREE.NeutralToneMapping], ['ACES', THREE.ACESFilmicToneMapping], ['None', THREE.NoToneMapping]];
let tone = 0;
addEventListener('keydown', (e) => {
  if (e.key === '1') passes.bloom.enabled = !passes.bloom.enabled;
  if (e.key === '2') passes.lut.enabled = !passes.lut.enabled;
  if (e.key === '3') {
    tone = (tone + 1) % TONE.length;
    renderer.toneMapping = TONE[tone][1];
  }
  if (e.key === '4') {
    const on = terrain.material.uniforms.uFogAmount.value === 0;
    terrain.material.uniforms.uFogAmount.value = on ? 1 : 0;
    fog.far = on ? 180 : 1e6;
  }
});
addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  composer.setSize(innerWidth, innerHeight);
});

const timer = new THREE.Timer();
let acc = 0;
let frames = 0;
let msPerFrame = 0;
renderer.setAnimationLoop((now) => {
  timer.update(now);
  const dt = timer.getDelta();
  const state = sampleTime(Number(slider.value));
  applyTime(state, { scene, sun, hemi, sky: sky.material, terrain: terrain.material, character: character.material });
  terrain.material.uniforms.uTime.value += dt;
  sky.position.copy(camera.position);                    // 하늘은 카메라를 따라다닌다
  controls.update();
  composer.render(dt);

  acc += dt;
  frames += 1;
  if (acc >= 1) {
    msPerFrame = (acc / frames) * 1000;
    acc = 0;
    frames = 0;
  }
  hud.textContent = [
    `time ${state.hours.toFixed(1)}h  night ${state.night.toFixed(2)}`,
    `frame ${msPerFrame.toFixed(2)} ms (rAF 간격, GPU 시간 아님)`,
    `[1] bloom ${passes.bloom.enabled}  [2] LUT ${passes.lut.enabled}  [3] tone ${TONE[tone][0]}  [4] fog ${terrain.material.uniforms.uFogAmount.value}`,
  ].join('\n');
});
```

이 코드를 three.js r187과 헤드리스 Chrome(SwiftShader 소프트웨어 렌더러)에서 실행해 셰이더 세 개와 후처리 체인이 오류 없이 컴파일되고, 17.5시 저녁과 12시 낮 화면이 표의 색대로 나오는 것을 스크린숏으로 확인했습니다(측정). 소프트웨어 렌더러의 프레임 간격은 GPU 비용을 대표하지 않으므로 효과별 프레임 시간은 실기기에서 직접 재야 합니다.

몇 가지 조절 지점이 있습니다. 구름 그림자가 너무 규칙적이면 `uCloudScale`을 낮추고 `smoothstep` 구간을 좁혀 얼룩을 크고 또렷하게 만듭니다. 블룸이 하늘 전체를 번지게 하면 임계값(`UnrealBloomPass(resolution, strength, radius, threshold)`의 네 번째 인자 0.9)을 올리거나 하늘 색을 1 아래로 유지합니다. 캐릭터가 밤에 너무 어두우면 램프 밤 행의 밝은 칸을 올립니다. 원신이 나무에 최소 조도를 둔다는 보도([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html))처럼, 밤에도 읽혀야 하는 것에는 바닥을 둡니다.

## 산출물과 완료 기준

산출물은 Blender 시간대 4종 × 하늘 2종 렌더, three.js 시간대 장면, 그리고 효과별 켜고 끈 비교표(스크린숏과 실기기 프레임 간격)입니다.

- [ ] **하늘과 구름**: 그라디언트 하늘과 Preetham 하늘을 같은 표로 비교했고, 지형 위로 흐르는 노이즈 구름 그림자가 있다
- [ ] **시간대 시스템**: 시간 값 하나가 태양·하늘·안개·환경광·캐릭터 램프 행을 함께 바꾼다
- [ ] **후처리**: 블룸·톤 매핑·LUT를 하나씩 켜고 끈 비교 스크린숏과 실기기 프레임 간격을 기록했다

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 모든 레벨이 고정된 맑은 오후였고 시간대 시스템이 없었습니다. 환경광은 한 직사각형 영역에 구워져 있었고, 캐릭터는 실시간 조명을 받았으며 그림자 데칼은 한 구역에서만 나타났습니다. 그래서 캐릭터가 그 영역을 벗어나면 장면과 다른 빛 아래 서 있는 것처럼 보였습니다. 빛의 값이 한 곳(시간 키 표)에서 나와 장면과 캐릭터에 함께 흘러야 둘이 같은 그림이 됩니다.

## 정리

- 원신은 고정 광원 없이 24시간 주기를 따르고, 콘솔판은 ACES 대신 LUT로 색을 정합니다([공식·보도], [공식]). 웹에서는 같은 의도를 키 표와 `LUTPass`로 싸게 구현합니다.
- 툰 하늘은 물리 하늘보다 그라디언트가 다루기 쉽습니다. Preetham은 태양 고도가 색을 정하고, 달을 태양 자리에 두면 밤에 낮 하늘이 나옵니다(측정).
- 땅 위의 구름 그림자는 지도 위를 흐르는 노이즈라는 관찰이 있습니다([커뮤니티] 추정). 월드 좌표 노이즈 몇 줄로 충분합니다.
- 안개 색은 지평선 색과 같게 두고, 높이 항으로 골짜기를 짙게 합니다.
- 후처리 순서는 `RenderPass` → 블룸 → `OutputPass`(톤 매핑) → `LUTPass`이고, 효과마다 켜고 끈 비교로 역할과 비용을 확인합니다.

### 다음 학습 (Next Learning)

- 이전: [M10 스타일라이즈드 소품과 건축](/2026/11/21/hoyo-style-m10-props-architecture.html)
- 다음: [M12 월드 스트리밍·LOD와 웹 성능](/2026/11/21/hoyo-style-m12-world-streaming-lod-performance.html)
- [HoYo-Style 3D 오버뷰 커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보: F12 **Sky-Atmosphere-and-Time-of-Day**(구름 카드, 날씨, 시간대 조명, 후처리), F3 **Toon-Shader-Lab-threejs**(캐릭터 램프 셰이더를 시간대 시스템에 연결)

## 참고 자료

**[공식] 호요버스·miHoYo 발표**

- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020(Unity Japan 일본어판 슬라이드)
- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018

**[공식·보도]**

- 패미통, [원신 GDC 2021 발표 리포트](https://www.famitsu.com/news/202107/23228135.html), 2021-07-23

**[커뮤니티]** (추정, 기법만 참고)

- Stylized Station, [원신 구름 그림자 관찰 스레드](https://threadreaderapp.com/thread/1659208008491208704.html). 게임 화면 관찰에서 나온 추정
- [three.js로 원신 로그인 화면 재현(Juejin)](https://juejin.cn/post/7290157103674032182), 2023-10-16. 설명만 참고하고, 원본 저장소는 게임 리소스를 포함해 링크하지 않음
- [원신 캐릭터 셰이더 분석 재현(Juejin 재게시)](https://juejin.cn/post/7207631397094948920). 작성자가 시각적 재현이라고 밝힘, 그림에 추출 에셋 사용
- [StarRailNPRShader 문서](https://srshader.stalomeow.com/latest/). 추출 에셋 전제, 기법만 참고

**[비HoYo 공식] 도구 문서**

- three.js 후처리: [EffectComposer](https://threejs.org/docs/pages/EffectComposer.html), [UnrealBloomPass](https://threejs.org/docs/pages/UnrealBloomPass.html), [OutputPass](https://threejs.org/docs/pages/OutputPass.html), [LUTPass](https://threejs.org/docs/pages/LUTPass.html), [3D LUT 예제](https://threejs.org/examples/webgl_postprocessing_3dlut.html)
- three.js 하늘·빛·안개: [Sky](https://threejs.org/docs/pages/Sky.html), [HemisphereLight](https://threejs.org/docs/pages/HemisphereLight.html), [Fog](https://threejs.org/docs/pages/Fog.html), [FogExp2](https://threejs.org/docs/pages/FogExp2.html), [CSM](https://threejs.org/docs/pages/CSM.html), [WebGLRenderer(toneMapping)](https://threejs.org/docs/pages/WebGLRenderer.html)
- Blender: [Sky Texture](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/sky.html)

**찾지 못한 것.** 원신의 하늘 셰이더와 볼류메트릭 구름 셰이딩에 대한 공식 설명이나 역분석, 원신 블룸·톤 매핑 곡선의 역분석, 원신이 ACES 대신 LUT를 고른 이유에 대한 자세한 설명, 스타레일·ZZZ의 하늘·대기 렌더링을 다룬 공식 기술 발표.
