---
layout: post
title: "HoYo-Style 3D M13: 캡스톤, 오리지널 캐릭터가 걷는 작은 지역"
date: 2026-11-21 00:14:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, capstone, game-dev]
published: true
excerpt: "캐릭터 트랙과 월드 트랙을 한 장면으로 합칩니다. 직접 만든 캐릭터가 직접 설계한 작은 지역을 걸어 랜드마크까지 가는 웹 장면을, 수직 슬라이스부터 시작해 빌드 스크립트·플레이 테스트·두 기기 측정 보고서·출처와 라이선스 README까지 갖춰 배포합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="오리지널 캐릭터 한 명이 굽이쳐 올라가는 언덕길 위에서 등을 보이고 서 있고, 길 끝 언덕 꼭대기에 탑 하나가 랜드마크로 서 있다. 해는 왼쪽 위에 있어 캐릭터, 바위, 풀, 탑이 모두 오른쪽 면에 같은 두 단계 그림자를 받고 같은 굵기의 외곽선을 가진다. 장면 위쪽 칩은 같은 3단계 그림자와 외곽선 규칙을 뜻한다. 화면 아래 가장자리에는 HUD처럼 시간대 슬라이더(0시에서 24시, applyTime으로 조명·하늘·안개를 함께 바꾼다)와 측정 패널(프레임 p95와 그리기 호출 막대, 눈금은 출발 가설 예산)이 붙어 있다." viewBox="0 0 320 362" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M13 — 오리지널 캐릭터가 랜드마크를 향해 걷는 한 장면과 시간대·측정 HUD</title>
  <defs>
    <clipPath id="m13-hdr-scene">
      <rect x="12" y="50" width="296" height="200"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M13 · 한 장면, 같은 그림</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">캐릭터와 월드를 합치고, 숫자로 확인한다</text>
  <!-- screen frame -->
  <rect x="12" y="50" width="296" height="300" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.8"/>
  <g clip-path="url(#m13-hdr-scene)">
    <rect x="12" y="50" width="296" height="200" fill="var(--bg-light)"/>
    <!-- sun, upper left -->
    <circle cx="40" cy="78" r="10" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2"/>
    <g stroke="var(--gold)" stroke-width="1.6" stroke-linecap="round">
      <line x1="40" y1="62" x2="40" y2="58"/>
      <line x1="40" y1="94" x2="40" y2="98"/>
      <line x1="24" y1="78" x2="20" y2="78"/>
      <line x1="56" y1="78" x2="58" y2="78"/>
      <line x1="29" y1="67" x2="26" y2="64"/>
      <line x1="51" y1="89" x2="54" y2="92"/>
    </g>
    <!-- far ridge and the landmark hill -->
    <path d="M12,176 Q70,150 130,160 T308,150 L308,250 L12,250 Z" fill="currentColor" fill-opacity="0.08"/>
    <path d="M92,250 Q118,196 140,172 Q232,82 330,150 L330,250 Z" fill="currentColor" fill-opacity="0.12"/>
    <path d="M233.5,121.5 Q281,116 330,150 L330,250 L250,250 Z" fill="currentColor" fill-opacity="0.12"/>
    <path d="M92,250 Q118,196 140,172 Q232,82 330,150" fill="none" stroke="currentColor" stroke-width="1.8"/>
    <!-- winding path up to the tower -->
    <path d="M112,250 Q146,214 178,190 Q212,160 229,124 L236,124 Q222,162 198,192 Q174,222 204,250 Z" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
    <!-- tower (landmark): lit left, shadow right, same outline -->
    <rect x="225" y="84" width="14" height="38" fill="var(--bg-panel)"/>
    <rect x="232" y="84" width="7" height="38" fill="currentColor" fill-opacity="0.35"/>
    <rect x="225" y="84" width="14" height="38" fill="none" stroke="currentColor" stroke-width="1.8"/>
    <rect x="228" y="94" width="4" height="8" fill="currentColor" fill-opacity="0.6"/>
    <path d="M222,85 L232,66 L242,85 Z" fill="var(--accent-color)"/>
    <path d="M232,66 L242,85 L232,85 Z" fill="currentColor" fill-opacity="0.3"/>
    <path d="M222,85 L232,66 L242,85 Z" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
    <!-- rocks -->
    <path d="M54,236 L60,214 L78,206 L94,216 L98,236 Z" fill="var(--bg-panel)"/>
    <path d="M78,206 L94,216 L98,236 L82,236 Z" fill="currentColor" fill-opacity="0.35"/>
    <path d="M54,236 L60,214 L78,206 L94,216 L98,236 Z" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
    <path d="M252,232 L258,220 L270,218 L278,232 Z" fill="var(--bg-panel)"/>
    <path d="M270,218 L278,232 L268,232 Z" fill="currentColor" fill-opacity="0.35"/>
    <path d="M252,232 L258,220 L270,218 L278,232 Z" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
    <!-- grass tufts: each blade lit left, shadow right -->
    <g fill="var(--bg-panel)">
      <path d="M98,240 L104,226 L102,240 Z"/><path d="M104,240 L110,220 L108,240 Z"/><path d="M110,240 L116,228 L114,240 Z"/>
      <path d="M216,246 L222,234 L220,246 Z"/><path d="M222,246 L228,228 L226,246 Z"/><path d="M228,246 L234,232 L232,246 Z"/>
      <path d="M284,240 L290,226 L288,240 Z"/><path d="M290,240 L296,222 L294,240 Z"/>
    </g>
    <g fill="currentColor" fill-opacity="0.35">
      <path d="M102,240 L104,226 L106,240 Z"/><path d="M108,240 L110,220 L112,240 Z"/><path d="M114,240 L116,228 L118,240 Z"/>
      <path d="M220,246 L222,234 L224,246 Z"/><path d="M226,246 L228,228 L230,246 Z"/><path d="M232,246 L234,232 L236,246 Z"/>
      <path d="M288,240 L290,226 L292,240 Z"/><path d="M294,240 L296,222 L298,240 Z"/>
    </g>
    <g fill="none" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round">
      <path d="M98,240 L104,226 L106,240"/><path d="M104,240 L110,220 L112,240"/><path d="M110,240 L116,228 L118,240"/>
      <path d="M216,246 L222,234 L224,246"/><path d="M222,246 L228,228 L230,246"/><path d="M228,246 L234,232 L236,246"/>
      <path d="M284,240 L290,226 L292,240"/><path d="M290,240 L296,222 L298,240"/>
    </g>
    <!-- original character, seen from behind: same ramp, same outline -->
    <g stroke="currentColor" stroke-width="1.8" stroke-linejoin="round">
      <rect x="156" y="214" width="5" height="18" fill="var(--bg-panel)"/>
      <rect x="163" y="214" width="5" height="18" fill="var(--bg-panel)"/>
    </g>
    <rect x="163" y="214" width="5" height="18" fill="currentColor" fill-opacity="0.35"/>
    <path d="M152,190 L146,210 L150,212 L155,194 Z" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
    <path d="M172,190 L178,210 L174,212 L169,194 Z" fill="var(--bg-panel)"/>
    <path d="M172,190 L178,210 L174,212 L169,194 Z" fill="currentColor" fill-opacity="0.35" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
    <path d="M152,188 L172,188 L176,216 L148,216 Z" fill="var(--bg-panel)"/>
    <path d="M162,188 L172,188 L176,216 L162,216 Z" fill="currentColor" fill-opacity="0.35"/>
    <path d="M152,188 L172,188 L176,216 L148,216 Z" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
    <path d="M153,188 L171,188 L170.5,192 L153.5,192 Z" fill="var(--accent-color)"/>
    <circle cx="162" cy="178" r="9" fill="currentColor" fill-opacity="0.5"/>
    <path d="M162,169 A9,9 0 0 1 162,187 Z" fill="currentColor" fill-opacity="0.3"/>
    <path d="M160,186 Q162,196 158,202 Q166,198 165,186 Z" fill="currentColor" fill-opacity="0.5" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
    <circle cx="162" cy="178" r="9" fill="none" stroke="currentColor" stroke-width="1.8"/>
  </g>
  <!-- shared-look chip -->
  <rect x="60" y="58" width="128" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.6"/>
  <rect x="66" y="63" width="10" height="12" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <rect x="76" y="63" width="10" height="12" fill="currentColor" fill-opacity="0.35" stroke="currentColor" stroke-width="1"/>
  <text x="92" y="73" font-size="11" font-weight="700" fill="currentColor">같은 3단계·외곽선</text>
  <!-- HUD strip -->
  <line x1="12" y1="250" x2="308" y2="250" stroke="currentColor" stroke-width="1.4"/>
  <rect x="20" y="258" width="136" height="84" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="30" y="276" font-size="11" font-weight="700" fill="currentColor">시간대</text>
  <text x="148" y="276" text-anchor="end" font-size="11" fill="var(--text-light)">applyTime</text>
  <line x1="32" y1="294" x2="144" y2="294" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-opacity="0.35"/>
  <line x1="32" y1="294" x2="116" y2="294" stroke="var(--gold)" stroke-width="3" stroke-linecap="round"/>
  <circle cx="116" cy="294" r="6" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="32" y="312">0</text>
    <text x="88" y="312">12</text>
    <text x="144" y="312">24</text>
    <text x="88" y="332">조명·하늘·안개·밤</text>
  </g>
  <rect x="164" y="258" width="136" height="84" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="174" y="276" font-size="11" font-weight="700" fill="currentColor">측정</text>
  <text x="292" y="276" text-anchor="end" font-size="11" fill="var(--text-light)">phone-low</text>
  <g font-size="11" fill="currentColor">
    <text x="174" y="298">프레임 p95</text>
    <text x="174" y="318">그리기 호출</text>
  </g>
  <g stroke="currentColor" stroke-width="1">
    <rect x="238" y="290" width="54" height="9" fill="var(--bg-sunken)"/>
    <rect x="238" y="310" width="54" height="9" fill="var(--bg-sunken)"/>
  </g>
  <rect x="238" y="290" width="36" height="9" fill="currentColor" fill-opacity="0.55"/>
  <rect x="238" y="310" width="30" height="9" fill="currentColor" fill-opacity="0.55"/>
  <g stroke="var(--accent-color)" stroke-width="2">
    <line x1="284" y1="286" x2="284" y2="303"/>
    <line x1="284" y1="306" x2="284" y2="323"/>
  </g>
  <text x="232" y="336" text-anchor="middle" font-size="11" fill="var(--text-light)">눈금 = 예산 (출발 가설)</text>
</svg>
<figcaption>직접 만든 캐릭터가 직접 설계한 지역을 걸어 탑까지 가는 한 장면. 캐릭터와 풀·바위·탑이 같은 두 단계 그림자와 외곽선을 쓰고, 아래 HUD에서 시간대와 측정 숫자를 함께 본다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M12 월드 스트리밍·LOD와 웹 성능](/2026/11/21/hoyo-style-m12-world-streaming-lod-performance.html) · 다음: [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)

## 이 모듈에서 할 일

캐릭터 트랙(M1~M6b)과 월드 트랙(M7~M12)이 여기서 만납니다. 목표는 하나입니다. **직접 모델링하고 리깅한 캐릭터 한 명이, 직접 설계한 작은 지역을 지도 없이 걸어 랜드마크까지 가는 웹 장면**을 정적 호스팅에 올리고, 그 장면이 어떤 숫자로 돌아가는지 보고서로 남깁니다. 게임 에셋이나 추출 모델은 쓰지 않습니다.

새 기법은 거의 없습니다. 이 모듈이 가르치는 것은 **합치는 순서**와 **끝났다고 말할 증거**입니다. 각 모듈의 결과물은 따로 보면 다 동작하지만, 한 장면에 넣으면 스케일이 안 맞고, 셰이더가 서로 다른 빛을 가정하고, 휴대폰에서는 처음 화면도 뜨지 않는 일이 흔합니다. 그래서 순서를 정해 두고, 각 단계가 끝날 때마다 스크립트로 확인합니다.

## 학습 목표

1. 캐릭터와 지역 에셋을 **스크립트 한 번**으로 검사·내보내기·압축하고, 검사에 실패하면 빌드를 멈춘다.
2. 셰이더·조명·후처리·애니메이션·구간 로딩을 정해진 순서로 한 장면에 조립하고, 그 순서의 이유를 설명한다.
3. 처음 해 보는 사람 한 명에게 지역을 걷게 하고, 헤맨 위치와 이유를 기록해 레벨을 고친다.
4. 데스크톱과 실제 휴대폰에서 같은 경로를 재생해 측정 보고서를 쓴다.
5. 쓴 모든 외부 자료의 출처와 라이선스를 README에 적는다.
6. 커리큘럼의 질문, 즉 "빛을 돌려도 무너지지 않는 얼굴과 지도 없이 찾아가는 랜드마크를 내 파일과 셰이더의 특정 줄을 가리키며 설명할 수 있는가"에 답한다.

## 개념: 수직 슬라이스부터

수직 슬라이스(vertical slice)는 완성품의 모든 층을 **좁은 한 조각**에 대해 먼저 끝까지 만드는 방식입니다. 이 캡스톤에서 한 조각은 "예산 안의 리깅된 캐릭터가, 실제 게임 카메라로, 구간 하나를 걸으며, 실제 휴대폰에서 툰 셰이딩으로 보이는 것"입니다. 지역 전체를 다듬기 전에 이것부터 만듭니다.

호요버스의 공개 자료가 이 순서를 직접 지시하지는 않습니다. 다만 세 가지가 같은 방향을 가리킵니다.

- [공식·보도] 패미통의 [GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html)는 원신의 캐릭터 제작을 "세계관 확인 → 캐릭터가 사는 곳 결정 → 콘셉트 → 3D 모델 다듬기 → 모션과 게임플레이 통합" 순서로 전하고, **캐릭터를 장면의 스타일 기준**으로 삼는다고 보도합니다. 캡스톤에서도 캐릭터가 먼저 장면에 들어가고, 월드는 그 옆에서 "같은 그림인가"를 판정받습니다.
- [공식·보도] [Siliconera](https://www.siliconera.com/genshin-impact-gdc-2021-character-designs/)는 같은 발표에서 "a character is never made by a single person"이라는 발언을 전합니다. 혼자 하는 캡스톤은 그만큼 범위를 줄여야 합니다. 캐릭터 한 명, 지역 하나, 클립 세 개(`Idle`, `Walk`, `Attack`)로 시작합니다.
- [공식·보도] [Noisy Pixel 인터뷰](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)는 원신이 모바일·PC·PS4를 처음부터 병행했다고 전하고, [공식] [Unite Seoul 2020 발표](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)는 PC·콘솔과 모바일에 따로 손본 파이프라인을 둔다고 말합니다. 휴대폰 측정은 슬라이스 단계에서 이미 합니다.

40시간 배분은 이 커리큘럼의 출발 가설입니다. **슬라이스 10시간**(캐릭터·카메라·구간 하나·휴대폰 확인), **넓히기 14시간**(나머지 구간, 식생·소품, 시간대), **측정과 수정 8시간**, **플레이 테스트·배포·회고 8시간**. 슬라이스가 휴대폰에서 예산을 넘으면 넓히기로 가지 않고 그 자리에서 고칩니다.

<figure class="post-figure">
<svg role="img" aria-label="M13 한눈에 보기. 네 단계를 위에서 아래로 읽는다. 1 수직 슬라이스, 10시간: 캐릭터와 구간 하나를 실기기에서 확인한다. 증거는 character_report.json. 2 넓히기, 14시간: 나머지 구간, 식생과 소품, 시간대. 증거는 시간대 스크린숏 4장. 3 측정과 수정, 8시간: 같은 경로, 두 기기. 증거는 perf-desktop-high.json과 perf-phone-low.json. 4 플레이 테스트·배포·회고, 8시간: 첫 방문자 한 명, 정적 호스팅. 증거는 playtest-*.json과 README.md. 1과 3 옆에는 예산 초과면 멈추고 고친다는 되돌아가는 화살표가 있다. 시간 배분은 이 커리큘럼의 출발 가설이다." viewBox="0 0 320 508" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M13 한눈에 보기 — 수직 슬라이스에서 배포까지 네 단계와 각 단계의 증거 파일</title>
  <defs>
    <marker id="m13-flow-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m13-flow-back" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M13 한눈에 보기 · 네 단계와 증거</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">시간 배분은 이 커리큘럼의 출발 가설</text>
  <!-- stage boxes -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6">
    <rect x="12" y="56" width="206" height="76" rx="4"/>
    <rect x="12" y="156" width="206" height="76" rx="4"/>
    <rect x="12" y="256" width="206" height="92" rx="4"/>
    <rect x="12" y="372" width="206" height="92" rx="4"/>
  </g>
  <g stroke="currentColor" stroke-width="1" stroke-opacity="0.4">
    <line x1="22" y1="104" x2="208" y2="104"/>
    <line x1="22" y1="204" x2="208" y2="204"/>
    <line x1="22" y1="304" x2="208" y2="304"/>
    <line x1="22" y1="420" x2="208" y2="420"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="22" y="76">① 수직 슬라이스</text>
    <text x="22" y="176">② 넓히기</text>
    <text x="22" y="276">③ 측정과 수정</text>
    <text x="22" y="392">④ 플레이 테스트·배포·회고</text>
  </g>
  <g font-size="11" fill="var(--text-light)" text-anchor="end">
    <text x="208" y="76">10시간</text>
    <text x="208" y="176">14시간</text>
    <text x="208" y="276">8시간</text>
    <text x="208" y="392">8시간</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="22" y="94">캐릭터 + 구간 하나 + 실기기</text>
    <text x="22" y="194">구간 추가 · 식생·소품 · 시간대</text>
    <text x="22" y="294">같은 경로 · 두 기기</text>
    <text x="22" y="410">첫 방문자 한 명 · 정적 호스팅</text>
  </g>
  <!-- evidence files -->
  <g font-size="11" font-weight="700" fill="var(--secondary-color)">
    <text x="22" y="122">증거</text>
    <text x="22" y="222">증거</text>
    <text x="22" y="322">증거</text>
    <text x="22" y="438">증거</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="50" y="122">character_report.json</text>
    <text x="50" y="222">시간대 스크린숏 4장</text>
    <text x="50" y="322">perf-desktop-high.json</text>
    <text x="50" y="338">perf-phone-low.json</text>
    <text x="50" y="438">playtest-*.json</text>
    <text x="50" y="454">README.md</text>
  </g>
  <!-- forward arrows -->
  <g stroke="currentColor" stroke-width="1.8">
    <line x1="115" y1="132" x2="115" y2="154" marker-end="url(#m13-flow-arrow)"/>
    <line x1="115" y1="232" x2="115" y2="254" marker-end="url(#m13-flow-arrow)"/>
    <line x1="115" y1="348" x2="115" y2="370" marker-end="url(#m13-flow-arrow)"/>
  </g>
  <!-- stop-and-fix loops at stages 1 and 3 -->
  <g fill="none" stroke="var(--accent-color)" stroke-width="1.8">
    <path d="M218,72 L226,72 Q234,72 234,80 L234,108 Q234,116 226,116 L220,116" marker-end="url(#m13-flow-back)"/>
    <path d="M218,272 L226,272 Q234,272 234,280 L234,320 Q234,328 226,328 L220,328" marker-end="url(#m13-flow-back)"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor">
    <text x="240" y="92">예산 초과면</text>
    <text x="240" y="108">멈추고 고친다</text>
    <text x="240" y="298">예산 초과면</text>
    <text x="240" y="314">멈추고 고친다</text>
  </g>
  <text x="115" y="490" text-anchor="middle" font-size="11" fill="var(--text-light)">각 칸은 증거 파일이 남아야 끝난다</text>
</svg>
<figcaption>수직 슬라이스에서 배포까지 네 단계. 슬라이스와 측정 단계에서 예산을 넘으면 다음으로 가지 않고 그 자리에서 고치며, 각 단계는 증거 파일로 끝을 확인한다.</figcaption>
</figure>

## 개념: 완료 기준을 증거로 바꾸기

커리큘럼의 완료 기준 여섯 개를 **누가 다시 돌려도 같은 결론이 나는 증거**로 바꿉니다. "잘 된 것 같다"는 증거가 아닙니다.

| 완료 기준 | 증거 | 만드는 도구 |
| --- | --- | --- |
| 직접 모델링·리깅한 캐릭터가 glTF 하나로 three.js에서 스킨과 모프 타깃이 동작하고, 걷기 루프와 공격 액션 하나가 재생되며, 빛을 한 바퀴 돌려도 얼굴 그림자가 무너지지 않는다 | `character_report.json`(Blender 검사), 압축 전 glb에 대한 `check-character.mjs` 종료 코드 0(클립 `Idle`·`Walk`·`Attack` 존재 포함), M6b의 전이 검사 로그(공격이 끝나면 Idle로 돌아옴), 해를 45°씩 돌린 얼굴 스크린숏 8장 | 실습 1, 실습 2 |
| 지역은 M7 동선도를 따르고 지도 없이 랜드마크까지 갈 수 있다. 처음 해 보는 사람 한 명이 걸었고 헤맨 지점을 기록했다 | `playtest-*.json`(정지·메모·도착 이벤트와 궤적), 동선도 위에 겹친 궤적 그림, 고친 내용 목록 | 플레이 테스트 프로토콜 |
| 지형·식생·건물·하늘이 캐릭터와 같은 램프·외곽선 규칙으로 칠해져 한 그림으로 보인다 | 같은 3단계 그림자 규칙: 캐릭터는 M3의 `ramp.png`를 M5 셰이더로, 월드는 M5 기본 단계와 같은 3단계 `gradientMap`(`[80, 170, 255]`)을 `MeshToonMaterial`로 쓰는 코드(`dress.js`). 같은 외곽선 규칙: 선 색과 굵기를 맞춘 설정. 같은 화면의 캐릭터·바위·풀 비교 스크린숏 | `dress.js`, `main.js` |
| 시간대 슬라이더로 조명·하늘·안개·후처리가 함께 바뀐다 | 6시·12시·18시·22시 스크린숏 4장. 슬라이더 하나가 M11의 `applyTime`으로 해·반구광·하늘·안개와 캐릭터의 `uNight`를 바꾸고, 그 결과가 M11의 composer(블룸·톤 매핑·LUT)를 거쳐 그려진다 | M11 모듈 |
| 구간 로딩과 LOD가 동작하고, 두 기기에서 같은 경로를 걸은 측정표를 남겼다 | `perf-desktop-high.json`, `perf-phone-low.json`, 보고서의 표 | M12 모듈, 측정 보고서 |
| 모든 외부 자료의 출처와 라이선스를 README에 적었다 | README의 출처·라이선스 표 | README 템플릿 |

"같은 그림"은 같은 텍스처 객체가 아니라 **같은 규칙**입니다. 캐릭터와 월드는 서로 다른 그림자 텍스처를 쓰지만, 둘 다 빛을 세 단계로 끊고 같은 색·굵기의 선을 두릅니다.

## 실습 1: Blender 에셋 완성과 내보내기

1. **캐릭터 파일을 정리합니다.** `character.blend`의 컬렉션 `Character`에 메시 `Body_LOD0`·`Body_LOD1`(M2의 `Body`를 M6a에서 두 단계로 나눈 것)과 `Face`, 아마추어 하나(`Head`, `hair_1`~`hair_3` 뼈), 머리 축 엠프티 `HeadForward`·`HeadRight`를 함께 둡니다. 엠프티가 컬렉션 밖에 있으면 내보낸 파일에서 빠지고, M5의 `findHeadAxes`가 실패합니다. 셰이프 키 `Blink_L`, `Blink_R`, `Gaze_Left`, `Gaze_Right`(M2)는 0에서 쉬고, 액션은 `Idle`, `Walk`, `Attack`(M6a·M6b)입니다. `Run`과 망토는 선택이라 검사 목록에 넣지 않았습니다. 외곽선 방향을 구운 색 속성(M5)이 각 메시의 활성 색 속성이어야 합니다.
2. **지역 파일을 정리합니다.** `region.blend`는 M12 그대로 `SEG_00`… 컬렉션과 `lod` 속성을 갖습니다. 캐릭터와 지역이 같은 단위(미터)인지 확인합니다. 캐릭터 키가 1.6m라면 문 높이는 2m 남짓이어야 합니다.
3. **캐릭터 검사·내보내기 스크립트**를 `tools/export_character.py`로 저장합니다. 검사를 하나라도 통과하지 못하면 예외를 던지고 아무것도 내보내지 않습니다. 삼각형 예산 기본값 20000은 이 커리큘럼의 출발 가설이니 M1에서 정한 예산으로 바꿉니다.

```python
import bpy, json, sys
from pathlib import Path

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
if not argv:
    raise SystemExit("usage: blender -b character.blend --python export_character.py -- OUT_DIR [--budget N]")
OUT = Path(argv[0]).resolve()
BUDGET = int(dict(zip(argv[1::2], argv[2::2])).get("--budget", 20000))
NAMES = {"Blink_L", "Blink_R", "Gaze_Left", "Gaze_Right",          # M2 셰이프 키
         "Idle", "Walk", "Attack",                                 # M6a·M6b 클립
         "Body_LOD0", "Body_LOD1", "Face", "HeadForward", "HeadRight",
         "Head", "hair_1", "hair_2", "hair_3"}                     # 뼈

coll = bpy.data.collections["Character"]
objs = list(coll.all_objects)
meshes = [o for o in objs if o.type == "MESH"]
rigs = [o for o in objs if o.type == "ARMATURE"]
deps = bpy.context.evaluated_depsgraph_get()


def tris(ob):
    me = ob.evaluated_get(deps).to_mesh()
    me.calc_loop_triangles()
    n = len(me.loop_triangles)
    ob.evaluated_get(deps).to_mesh_clear()
    return n


have = ({o.name for o in objs} | {a.name for a in bpy.data.actions}
        | {b.name for r in rigs for b in r.data.bones}
        | {k.name for o in meshes if o.data.shape_keys for k in o.data.shape_keys.key_blocks})
unskinned = [o.name for o in meshes if not any(m.type == "ARMATURE" and m.object in rigs for m in o.modifiers)]
no_color = [o.name for o in meshes if o.data.color_attributes.active_color is None]
n_tris = sum(tris(o) for o in meshes if not o.name.endswith("_LOD1"))

checks = [
    ("one armature", len(rigs) == 1, len(rigs)),
    ("every mesh skinned", not unskinned, unskinned),
    ("outline color attribute", not no_color, no_color),
    ("triangle budget (LOD0)", n_tris <= BUDGET, f"{n_tris}/{BUDGET}"),
    ("scale applied", all(max(abs(s - 1) for s in o.scale) < 1e-4 for o in meshes + rigs), ""),
    ("M2/M6 names", NAMES <= have, sorted(NAMES - have)),
]

OUT.mkdir(parents=True, exist_ok=True)
report = [{"check": n, "ok": bool(ok), "detail": d} for n, ok, d in checks]
(OUT / "character_report.json").write_text(json.dumps(report, indent=2, default=str))
for r in report:
    print("PASS" if r["ok"] else "FAIL", r["check"], r["detail"])
if not all(r["ok"] for r in report):
    raise RuntimeError("character checks failed, nothing exported")

bpy.context.view_layer.active_layer_collection = next(
    l for l in bpy.context.view_layer.layer_collection.children if l.collection == coll)
bpy.ops.export_scene.gltf(
    filepath=str(OUT / "character.glb"), export_format="GLB", use_active_collection=True,
    export_skins=True, export_morph=True, export_morph_animation=False,
    export_animations=True, export_animation_mode="ACTIONS", export_anim_slide_to_zero=True,
    export_vertex_color="ACTIVE",
)
print("exported", OUT / "character.glb")
```

{: start="4"}
4. Blender를 `--python-exit-code 1`로 실행하면 스크립트의 예외가 프로세스 종료 코드 1이 되어 빌드 스크립트가 멈춥니다([비HoYo 공식] [Blender 명령줄 인자](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html)).

## 실습 2: three.js 장면 조립과 배포

WebGLRenderer, three.js r187, Vite 기준입니다.

### 2-1. 프로젝트 골격

```text
capstone/
├── blend/                character.blend, region.blend (SEG_ 컬렉션, lod 속성)
├── tools/
│   ├── export_character.py   실습 1
│   ├── export_segments.py    M12 실습 1
│   ├── build-assets.sh       검사 → 내보내기 → 압축
│   └── check-character.mjs   압축 전 glb의 이름·스킨·색 속성 확인
├── src/
│   ├── main.js               장면 조립 (M13)
│   ├── look/                 M5: toonShaders, toonMaterial, outline, toonBasic
│   │                         M11: tod, materials, post · M13: dress.js
│   ├── character/character.js    M6b
│   ├── world/loaders.js, segment-streamer.js, lod.js  M12
│   └── perf/probe.js (M12), playtest-log.js (M13)
├── public/
│   ├── assets/           빌드 산출물 (커밋하지 않음)
│   ├── textures/character/  M3 맵: basecolor, lightmap, face_sdf, ramp (PNG 그대로)
│   ├── decoders/         draco/, basis/ (three/examples/jsm/libs에서 복사)
│   └── paths/route-a.json  측정용 고정 경로
├── reports/              perf-*.json, playtest-*.json, report.md
├── index.html            canvas, 시간대 슬라이더 <input id="time" type="range" min="0" max="24" step="0.1">
└── README.md
```

앞 모듈의 파일은 고치지 않고 그대로 복사합니다. 이 글에서 새로 쓰는 코드는 `dress.js`, `main.js`, `playtest-log.js` 셋뿐입니다.

| 파일 | `main.js`가 쓰는 이름 | 모듈 |
| --- | --- | --- |
| `look/toonMaterial.js`, `outline.js`, `toonBasic.js` | `loadToonMaps`, `createToonMaterial`, `kindOf`, `findHeadAxes`, `updateToonUniforms`, `createOutlineMaterial`, `addOutline`, `updateOutlineResolution`, `makeGradientMap` | M5 |
| `character/character.js` | `makeCharacter`, `play`, `updateCharacter` | M6b |
| `look/tod.js`, `materials.js`, `post.js` | `sampleTime`, `applyTime`, `makeSky`, `makeComposer` | M11 |
| `world/*.js`, `perf/probe.js` | `makeGLTFLoader`, `SegmentStreamer`, `buildLODs`, `createGrassTiles`, `applyQuality`, `QUALITY`, `PerfProbe`, `makePathReplay` | M12 |

### 2-2. 에셋 빌드 스크립트

```bash
#!/usr/bin/env bash
set -euo pipefail
BLENDER=${BLENDER:-/Applications/Blender.app/Contents/MacOS/Blender}
TEX=${TEX:-ktx2}
RAW=build/raw
OUT=public/assets
rm -rf "$RAW" && mkdir -p "$RAW/world" "$OUT/world"

"$BLENDER" -b blend/character.blend --python-exit-code 1 --python tools/export_character.py -- "$RAW" --budget 20000
"$BLENDER" -b blend/region.blend --python-exit-code 1 --python tools/export_segments.py -- "$RAW/world"
node tools/check-character.mjs "$RAW/character.glb"

# 캐릭터: 노드(머리 축 엠프티)·UV·재질을 지키고, 툰 맵은 glb 밖 PNG로 둔다
npx gltf-transform optimize "$RAW/character.glb" "$OUT/character.glb" --compress meshopt \
  --flatten false --join false --simplify false --prune false --prune-attributes false --palette false --texture-compress webp
for src in "$RAW"/world/*.glb; do
  npx gltf-transform optimize "$src" "$OUT/world/$(basename "$src")" --compress meshopt \
    --flatten false --join false --simplify false --texture-compress "$TEX"
done
cp "$RAW/world/manifest.json" "$OUT/world/"
cp "$RAW/character_report.json" "$OUT/"
```

`set -euo pipefail` 덕분에 캐릭터 검사가 실패하거나 KTX 도구가 없으면 그 자리에서 멈춥니다. KTX-Software의 `ktx`를 설치하기 전에는 `TEX=webp bash tools/build-assets.sh`로 돌릴 수 있고, 그 사실을 측정 보고서에 적습니다(M12 참고). 캐릭터의 라이트맵·SDF·램프는 `public/textures/character/`의 PNG를 M5의 `loadToonMaps`가 직접 읽으므로 손실 압축을 거치지 않습니다. `optimize`는 기본으로 빈 말단 노드를 지우므로 `--prune false`가 없으면 `HeadForward`·`HeadRight` 엠프티가 사라지고 `findHeadAxes`가 시작하자마자 실패합니다. 사이트를 하위 경로에 배포한다면 M12가 말한 대로 디코더 경로 앞에 `import.meta.env.BASE_URL`을 붙이고, 아니면 도메인 루트에 배포합니다.

검사는 **압축 전** glb에 합니다. Node에는 KTX2 트랜스코더 워커가 없어 압축본을 `GLTFLoader`로 읽기 어렵고, 이름과 속성은 압축 전후가 같습니다. glTF-Transform의 `NodeIO`는 파일 구조만 읽으므로 브라우저 API가 필요 없습니다([비HoYo 공식] [glTF-Transform](https://gltf-transform.dev/)).

```js
// tools/check-character.mjs
import { NodeIO } from '@gltf-transform/core';

const root = (await new NodeIO().read(process.argv[2] ?? 'build/raw/character.glb')).getRoot();
const want = {
  morphs: ['Blink_L', 'Blink_R', 'Gaze_Left', 'Gaze_Right'],
  clips: ['Idle', 'Walk', 'Attack'],
  nodes: ['Head', 'HeadForward', 'HeadRight', 'hair_1', 'hair_2', 'hair_3', 'Body_LOD0', 'Body_LOD1', 'Face'],
};
const have = {
  morphs: root.listMeshes().flatMap((m) => m.getExtras().targetNames ?? []),
  clips: root.listAnimations().map((a) => a.getName()),
  nodes: root.listNodes().map((n) => n.getName()),
};
const missing = Object.fromEntries(Object.entries(want).map(([k, names]) => [k, names.filter((n) => !have[k].includes(n))]));
const noOutline = root.listMeshes().filter((m) => m.listPrimitives().some((p) => !p.getAttribute('COLOR_0'))).map((m) => m.getName());
const skins = root.listSkins().length;
console.log(JSON.stringify({ skins, missing, noOutline }));
process.exit(skins > 0 && !noOutline.length && Object.values(missing).every((l) => !l.length) ? 0 : 1);
```

`package.json`의 스크립트로 묶어 두면 "에셋을 고쳤다 → `npm run assets`"가 한 동작이 됩니다. `vite build`와 `vite preview`는 Vite 문서의 정적 배포 절차 그대로입니다([비HoYo 공식] [Deploying a Static Site](https://vite.dev/guide/static-deploy)).

```json
{
  "scripts": {
    "assets": "bash tools/build-assets.sh",
    "dev": "vite",
    "build": "vite build --base ./",
    "preview": "vite preview"
  }
}
```

### 2-3. 장면 조립 순서

`main.js`는 아래 순서로 조립합니다. 순서마다 이유가 있습니다.

1. **렌더러·장면·카메라.** 품질 단계(`?q=low|medium|high`)는 URL에서 읽어 렌더러를 만들기 전에 정합니다. 안티에일리어싱은 만든 뒤에 바꿀 수 없습니다. 카메라의 먼 평면(1000)은 M11 하늘 구의 반지름(400)보다 멀어야 하늘이 잘리지 않습니다.
2. **빛·하늘·후처리(M11).** three.js는 장면의 조명 수에 따라 셰이더를 컴파일하므로, 머티리얼이 처음 그려지기 전에 조명을 다 넣어 두면 다시 컴파일되는 일을 피합니다. 화면은 끝까지 M11의 composer로 그립니다.
3. **공유 리소스.** 월드의 3단계 `gradientMap` 하나를 만들고, 구간을 해제할 때 지워지지 않도록 스트리머의 `keep`에 넣습니다. 캐릭터의 `ramp.png`와는 다른 객체입니다.
4. **캐릭터(M6b + M5).** M6b의 `makeCharacter`로 믹서와 spring bone을 만들고, `dressCharacter`로 M5 재질과 껍데기 외곽선을 입힙니다. 장면의 스타일 기준이므로 월드보다 먼저 넣습니다.
5. **구간 스트리머와 LOD(M12).** 구간이 준비되면 `dressWorld`로 재질을 `MeshToonMaterial`로 바꾸고 LOD를 조립합니다.
6. **풀과 품질 단계.** 타일 풀을 만든 뒤 품질 단계를 적용합니다.
7. **입력·측정·플레이 테스트 기록.** `?replay=`가 있으면 고정 경로를 재생하고, 끝나면 측정 보고서 JSON을 내려받게 합니다.

`dress.js`는 M5의 함수를 캐릭터와 월드에 입히는 얇은 감싸기입니다. 월드 메시(풀 인스턴스, 배칭 소품 포함)는 M5의 캐릭터 `ShaderMaterial`을 쓰지 않습니다. `MeshToonMaterial`이 인스턴싱과 배칭을 스스로 처리하기 때문입니다.

```js
// src/look/dress.js
import * as THREE from 'three';
import { createToonMaterial, kindOf } from './toonMaterial.js';
import { createOutlineMaterial, addOutline, updateOutlineResolution } from './outline.js';

export function dressCharacter(root, maps, renderer) {
  const meshes = [];
  root.traverse((o) => { if (o.isMesh) meshes.push(o); });   // 껍데기를 붙이기 전에 모은다 (M5 7번)
  const outline = createOutlineMaterial({ widthPx: 2.5 });
  updateOutlineResolution(renderer, outline);   // 창 크기나 픽셀 비율이 바뀌면 다시 부른다
  const materials = meshes.map((mesh) => {
    mesh.material.dispose();
    mesh.material = createToonMaterial({ kind: kindOf(mesh), ...maps });
    addOutline(mesh, outline);
    return mesh.material;
  });
  return materials;
}

export function dressWorld(root, gradientMap) {
  root.traverse((o) => {
    if (!o.isMesh) return;
    const old = o.material;
    o.material = new THREE.MeshToonMaterial({ color: old.color, map: old.map, gradientMap });
    old.dispose();   // 텍스처는 새 재질이 계속 쓰고, 구간 해제 때 함께 지워진다
  });
}
```

월드에도 선을 두르려면 M5의 후처리 외곽선(깊이·노멀 경계)을 쓰고 선 색과 굵기를 캐릭터 껍데기에 맞춥니다. 그 경계 패스를 M11의 composer에 끼우는 코드는 이 글에서 생략합니다.

```js
// src/main.js
import * as THREE from 'three';
import { loadToonMaps, findHeadAxes, updateToonUniforms } from './look/toonMaterial.js';
import { makeGradientMap } from './look/toonBasic.js';
import { sampleTime, applyTime } from './look/tod.js';
import { makeSky } from './look/materials.js';
import { makeComposer } from './look/post.js';
import { dressCharacter, dressWorld } from './look/dress.js';
import { makeCharacter, play, updateCharacter } from './character/character.js';
import { makeGLTFLoader } from './world/loaders.js';
import { SegmentStreamer } from './world/segment-streamer.js';
import { buildLODs, createGrassTiles, applyQuality, QUALITY } from './world/lod.js';
import { PerfProbe, makePathReplay } from './perf/probe.js';
import { createPlaytestLog } from './perf/playtest-log.js';

// 1. 렌더러·장면·카메라
const params = new URLSearchParams(location.search);
const tier = QUALITY[params.get('q')] ? params.get('q') : 'medium';
const renderer = new THREE.WebGLRenderer({ antialias: tier !== 'low' });
renderer.setPixelRatio(Math.min(devicePixelRatio, QUALITY[tier].pixelRatio));   // applyQuality와 같은 값을 먼저 둔다
renderer.setSize(innerWidth, innerHeight);
document.body.append(renderer.domElement);
const scene = new THREE.Scene();
scene.fog = new THREE.Fog(0xffffff, 30, 250);
const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 1000);
// 2. 빛·하늘·후처리 (M11)
const [sun, hemi, sky] = [new THREE.DirectionalLight(), new THREE.HemisphereLight(), makeSky()];
scene.add(sun, sun.target, hemi, sky);
const { composer } = makeComposer(renderer, scene, camera);
// 3. 월드 공유 리소스 (M5 기본 단계와 같은 3단계)
const gradientMap = makeGradientMap([80, 170, 255]);
const loader = makeGLTFLoader(renderer);
// 4. 캐릭터 (M6b + M5)
const character = makeCharacter(await loader.loadAsync('assets/character.glb'));
const materials = dressCharacter(character.root, await loadToonMaps('textures/character'), renderer);
const head = findHeadAxes(character.root);
scene.add(character.root);
const setTime = (h) => applyTime(sampleTime(h), { scene, sun, hemi, sky: sky.material, character: materials });
document.querySelector('#time').addEventListener('input', (e) => setTime(Number(e.target.value)));
setTime(12);
// 5. 구간과 LOD (M12)
const lodDistances = [0, 20, 45].map((d) => d * QUALITY[tier].lodScale);
const manifest = await (await fetch('assets/world/manifest.json')).json();
const streamer = new SegmentStreamer({
  scene, manifest, baseUrl: 'assets/world/', keep: new Set([gradientMap]),
  load: async (url) => (await loader.loadAsync(url)).scene,
  onReady: (e) => { dressWorld(e.root, gradientMap); buildLODs(e.root, lodDistances); },
});
// 6. 풀과 품질 단계
const heightAt = () => 0;   // M8 실습의 heightAt(x, z)를 옮겨 온다
const grass = createGrassTiles({
  geometry: new THREE.PlaneGeometry(0.08, 0.5).translate(0, 0.25, 0),
  material: new THREE.MeshToonMaterial({ color: 0x7fae5a, gradientMap, side: THREE.DoubleSide }),
  heightAt,
});
scene.add(grass);
applyQuality(tier, { renderer, sun, grass, lods: [] });
// 7. 입력·측정·플레이 테스트
const replay = params.has('replay') ? makePathReplay(await (await fetch(params.get('replay'))).json()) : null;
const probe = new PerfProbe(renderer, `${params.get('device') ?? 'unknown'}-${tier}`);
const playtest = createPlaytestLog({ landmark: { x: 80, z: 0, radius: 6 } });
const keys = new Set();
addEventListener('keyup', (e) => keys.delete(e.code));
addEventListener('keydown', (e) => {
  keys.add(e.code);
  if (e.code === 'KeyN') playtest.note(performance.now(), character.root.position, 'observer');
});
const axis = (plus, minus) => (keys.has(plus) ? 1 : 0) - (keys.has(minus) ? 1 : 0);

const timer = new THREE.Timer();
renderer.setAnimationLoop((now) => {
  timer.update(now);
  const dt = Math.min(timer.getDelta(), 0.1);
  const pos = character.root.position;
  const next = pos.clone();
  const done = replay ? replay(next, dt) : false;
  if (!replay) next.add(new THREE.Vector3(axis('KeyD', 'KeyA'), 0, axis('KeyS', 'KeyW')).normalize().multiplyScalar(4 * dt));
  next.y = heightAt(next.x, next.z);
  streamer.update(next);
  const moving = pos.distanceTo(next) > 1e-4 && streamer.isWalkable(next);
  if (moving) {
    character.root.rotation.y = Math.atan2(next.x - pos.x, next.z - pos.z);
    pos.copy(next);
  }
  play(character, moving ? 'Walk' : 'Idle');
  camera.position.set(pos.x - 6, pos.y + 3.5, pos.z + 6);
  camera.lookAt(pos.x, pos.y + 1.2, pos.z);
  updateCharacter(character, dt, camera.position, true);   // 애니메이션, 월드 행렬, spring bone, LOD
  updateToonUniforms(materials, sun, head);                 // 머리 축과 해 방향. night를 넘기지 않으므로 applyTime의 uNight가 남는다
  composer.render(dt);
  probe.frame(now);
  playtest.sample(now, pos);
  if (replay && done) finish();
});

function finish() {
  renderer.setAnimationLoop(null);
  const loads = performance.getEntriesByType('resource').filter((r) => r.name.endsWith('.glb'))
    .map((r) => ({ file: r.name.split('/').pop(), kb: Math.round(r.transferSize / 1024), ms: Math.round(r.duration) }));
  const report = probe.summary({ loads, segments: streamer.entries.map((e) => [e.seg.id, e.loadMs]), playtest: playtest.events });
  const blob = new Blob([JSON.stringify(report, null, 2)], { type: 'application/json' });
  Object.assign(document.createElement('a'), { href: URL.createObjectURL(blob), download: `perf-${probe.label}.json` }).click();
}
```

프레임마다 순서는 **이동 → 애니메이션(`updateCharacter`) → 머리 축과 해 방향(`updateToonUniforms`) → composer**입니다. `uNight`는 슬라이더를 움직일 때 `applyTime`이 쓰고, 프레임 루프는 건드리지 않습니다. 랜드마크 좌표 `{ x: 80, z: 0 }`와 카메라 오프셋은 M7에서 정한 내 지역의 값으로 바꿉니다. 측정과 플레이 테스트를 **실제 게임 카메라**로 해야 결과가 의미 있습니다.

### 2-4. 플레이 테스트 기록기

헤맨 곳을 사람이 기억에 의존해 적으면 나중에 위치를 다시 찾기 어렵습니다. 기록기는 1초마다 위치를 궤적으로 남기고, 1.5m 안에서 8초 넘게 머물면 `stall`, 관찰자가 N 키를 누르면 `note`, 랜드마크 반경에 들어오면 `arrived`를 시각과 좌표와 함께 적습니다. 두 임계값은 출발 가설입니다.

```js
export function createPlaytestLog({ landmark, stallSeconds = 8, stallMeters = 1.5 }) {
  const events = [];
  const trail = [];
  let start = null, anchor = null, arrived = false, lastTrail = -Infinity;
  const at = (t, pos, type, extra = {}) =>
    events.push({ type, s: +((t - start) / 1000).toFixed(1), x: +pos.x.toFixed(1), z: +pos.z.toFixed(1), ...extra });

  return {
    events,
    trail,
    sample(t, pos) {
      start ??= t;
      if (t - lastTrail >= 1000) { trail.push([+pos.x.toFixed(1), +pos.z.toFixed(1)]); lastTrail = t; }
      if (!anchor || Math.hypot(pos.x - anchor.x, pos.z - anchor.z) > stallMeters) {
        anchor = { t, x: pos.x, z: pos.z, logged: false };
      } else if (!anchor.logged && t - anchor.t >= stallSeconds * 1000) {
        anchor.logged = true;
        at(t, pos, 'stall');
      }
      if (!arrived && Math.hypot(pos.x - landmark.x, pos.z - landmark.z) <= landmark.radius) {
        arrived = true;
        at(t, pos, 'arrived');
      }
    },
    note(t, pos, text) { at(t, pos, 'note', { text }); },
  };
}
```

플레이 테스트를 마치면 `finish()`와 같은 방식으로 `JSON.stringify({ events: playtest.events, trail: playtest.trail })`를 내려받는 버튼을 하나 달아 `reports/playtest-<날짜>.json`으로 저장합니다. 재생 모드가 아닐 때는 `finish()`가 불리지 않기 때문입니다. 방향을 잃고 계속 걷기만 하는 경우는 `stall`로 잡히지 않으므로 관찰자의 N 키가 필요합니다.

## 플레이 테스트 프로토콜

원신은 탐험을 게임플레이의 핵심으로 두고([공식·보도] [Noisy Pixel](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)), 폰타인에서는 지역 경계의 워프 포인트로 탐험의 문턱을 낮추고 폭포를 첫 목적지로 권했다고 밝혔습니다([공식·보도] [AUTOMATON](https://automaton-media.com/articles/interviewsjp/20230927-266033/)). 지도 없이 길을 찾는지는 만든 사람이 판정할 수 없습니다. 만든 사람은 길을 이미 압니다. 전직 ZZZ 레벨 디자이너의 회고는 전투 기준 치수로 만든 마을 공간이 너무 커 보여 "구멍가게가 경기장만큼" 보였다고 적습니다([커뮤니티] [Level Design Postmortem: Sixth Street](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-)). 공간의 크기도 직접 걸어 봐야 드러납니다.

1. **사람.** 이 지역을 한 번도 본 적 없는 사람 한 명. 개발 과정을 설명하지 않습니다.
2. **기기.** 목표 기기(휴대폰)와 실제 게임 카메라. 품질 단계는 그 기기의 기본값.
3. **지시는 한 문장.** "저 멀리 보이는 탑까지 가 보세요." 방향, 지도, 조작 외의 도움말은 주지 않습니다. 조작법은 미리 한 번 알려 줍니다.
4. **관찰자는 말하지 않습니다.** 멈칫하거나, 되돌아가거나, 엉뚱한 곳을 오래 보거나, 질문하면 N 키를 누르고 종이에 시각과 한 줄 메모를 적습니다. 질문에는 "보이는 대로 해 보세요"라고만 답합니다.
5. **제한 시간.** 출발 가설로 10분. 넘으면 중단하고 그 위치를 기록합니다. 그것도 결과입니다.
6. **끝난 뒤 세 가지만 묻습니다.** 처음에 어디를 봤는지, 어디서 망설였는지, 왜 그 길을 골랐는지.
7. **분석.** `trail`을 M7 동선도 위에 겹쳐 그리고, `stall`·`note` 지점마다 원인 가설(랜드마크가 가려짐, 길과 풀의 명도 차가 작음, 시간대 때문에 실루엣이 사라짐, 갈림길에 단서 없음)과 수정안을 한 줄씩 적습니다. 원인 하나에 수정 하나를 고릅니다.
8. **고친 뒤.** 가능하면 다른 첫 방문자 한 명으로 다시 돌려 같은 지점에서 또 멈추는지 봅니다. 완료 기준이 요구하는 것은 한 명이지만, 두 번째 사람이 수정의 효과를 보여 줍니다.

<figure class="post-figure">
<svg role="img" aria-label="플레이 테스트 궤적 읽기. M7 동선도를 단순화한 평면도 위에 trail 궤적을 점선으로 겹쳤다. 시작점에서 길을 따라 올라가 갈림길에 이른다. 오른쪽 길은 다리로 강을 건너 언덕 위 랜드마크 탑으로 가고, 왼쪽 길은 강가에서 막힌다. 궤적은 갈림길에서 왼쪽 막다른 물가로 갔다가 돌아오고, 갈림길에 stall 표시 원과 note 말풍선 '다리가 길인지 몰랐다'가 있다. 그 뒤 궤적은 다리를 건너 랜드마크에 arrived로 도착한다. 아래 표는 원인 가설과 수정의 예시다. 원인 가설: 갈림길에 단서 없음, 다리를 길로 못 읽음. 수정: 다리 쪽 갈림길에 단서 하나 더하기. 원인 하나에 수정 하나를 고르고, 고친 뒤 다른 첫 방문자로 다시 걷게 한다." viewBox="0 0 320 572" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>플레이 테스트 궤적 읽기 — 동선도 위의 trail, stall, note와 원인 가설 → 수정</title>
  <defs>
    <marker id="m13-play-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="m13-play-map">
      <rect x="12" y="52" width="296" height="300" rx="3"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">플레이 테스트 궤적 읽기</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">M7 동선도 위에 trail을 겹친다</text>
  <rect x="12" y="52" width="296" height="300" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <g clip-path="url(#m13-play-map)">
    <!-- landmark hill -->
    <path d="M186,134 Q240,64 300,134 Z" fill="currentColor" fill-opacity="0.12"/>
    <path d="M186,134 Q240,64 300,134" fill="none" stroke="currentColor" stroke-width="1.4"/>
    <!-- river -->
    <path d="M12,184 Q86,172 160,186 T308,182 L308,204 Q234,214 160,206 T12,206 Z" fill="currentColor" fill-opacity="0.14"/>
    <!-- level paths (M7 route + side branch) -->
    <g fill="none" stroke-linecap="round" stroke-linejoin="round">
      <polyline points="160,336 160,262 236,226 236,140 240,108" stroke="currentColor" stroke-opacity="0.55" stroke-width="16"/>
      <polyline points="160,262 82,226 72,216" stroke="currentColor" stroke-opacity="0.55" stroke-width="16"/>
      <polyline points="160,336 160,262 236,226 236,140 240,108" stroke="var(--bg-panel)" stroke-width="12"/>
      <polyline points="160,262 82,226 72,216" stroke="var(--bg-panel)" stroke-width="12"/>
    </g>
    <!-- bridge -->
    <rect x="226" y="178" width="20" height="42" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
    <g stroke="currentColor" stroke-width="1" stroke-opacity="0.5">
      <line x1="226" y1="188" x2="246" y2="188"/>
      <line x1="226" y1="196" x2="246" y2="196"/>
      <line x1="226" y1="204" x2="246" y2="204"/>
      <line x1="226" y1="212" x2="246" y2="212"/>
    </g>
    <!-- landmark tower -->
    <rect x="234" y="80" width="12" height="28" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
    <path d="M231,81 L240,64 L249,81 Z" fill="var(--accent-color)" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
    <!-- playtest trail -->
    <polyline points="152,336 152,270 80,232 70,220 82,238 166,272 230,234 230,180 234,140 238,114" fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="4 3" stroke-linejoin="round"/>
    <!-- stall at the fork -->
    <circle cx="162" cy="266" r="13" fill="none" stroke="currentColor" stroke-width="2"/>
    <!-- start and arrival -->
    <circle cx="160" cy="336" r="6" fill="currentColor"/>
    <circle cx="238" cy="114" r="4" fill="var(--accent-color)"/>
  </g>
  <!-- note bubble -->
  <path d="M184,282 L174,270 L198,282 L300,282 Q306,282 306,288 L306,318 Q306,324 300,324 L184,324 Q178,324 178,318 L178,288 Q178,282 184,282 Z" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
  <text x="186" y="299" font-size="11" fill="var(--text-light)">note · N 키</text>
  <text x="186" y="316" font-size="11" fill="currentColor">다리가 길인지 몰랐다</text>
  <!-- map labels -->
  <g font-size="11" fill="currentColor">
    <text x="226" y="92" text-anchor="end">랜드마크</text>
    <text x="250" y="122">arrived</text>
    <text x="252" y="202">다리</text>
    <text x="24" y="200" fill="var(--text-light)">강</text>
    <text x="20" y="250">막다른 물가</text>
    <text x="142" y="300" text-anchor="end">stall · 8초+</text>
    <text x="172" y="344">시작</text>
  </g>
  <!-- legend -->
  <line x1="14" y1="372" x2="38" y2="372" stroke="currentColor" stroke-opacity="0.55" stroke-width="10"/>
  <line x1="14" y1="372" x2="38" y2="372" stroke="var(--bg-panel)" stroke-width="7"/>
  <text x="44" y="376" font-size="11" fill="currentColor">M7 동선</text>
  <line x1="150" y1="372" x2="174" y2="372" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="4 3"/>
  <text x="180" y="376" font-size="11" fill="currentColor">trail · 1초마다</text>
  <circle cx="26" cy="394" r="7" fill="none" stroke="currentColor" stroke-width="2"/>
  <text x="44" y="398" font-size="11" fill="currentColor">stall · 멈춤</text>
  <rect x="150" y="387" width="24" height="14" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="180" y="398" font-size="11" fill="currentColor">note · 관찰자 N 키</text>
  <!-- cause -> fix table -->
  <text x="12" y="432" font-size="12" font-weight="700" fill="currentColor">원인 가설 → 수정</text>
  <text x="308" y="432" text-anchor="end" font-size="11" fill="var(--text-light)">예시</text>
  <rect x="12" y="442" width="136" height="76" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <rect x="172" y="442" width="136" height="76" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <g stroke="currentColor" stroke-width="1" stroke-opacity="0.4">
    <line x1="22" y1="466" x2="138" y2="466"/>
    <line x1="182" y1="466" x2="298" y2="466"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor">
    <text x="22" y="459">원인 가설</text>
    <text x="182" y="459">수정</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="22" y="486">갈림길에 단서 없음</text>
    <text x="22" y="504">다리를 길로 못 읽음</text>
    <text x="182" y="486">다리 쪽 갈림길에</text>
    <text x="182" y="504">단서 하나 더하기</text>
  </g>
  <line x1="150" y1="482" x2="170" y2="482" stroke="currentColor" stroke-width="1.8" marker-end="url(#m13-play-arrow)"/>
  <text x="12" y="542" font-size="11" fill="currentColor">원인 하나에 수정 하나를 고른다</text>
  <text x="12" y="560" font-size="11" fill="var(--text-light)">고친 뒤 다른 첫 방문자로 다시 걷게 한다</text>
</svg>
<figcaption>첫 방문자의 trail을 동선도 위에 겹치면 헤맨 자리가 보인다. 갈림길의 stall과 note에서 원인 가설 하나를 세우고 수정 하나를 고른다(표의 수정은 예시).</figcaption>
</figure>

## 측정 보고서 템플릿

M12의 측정 프로토콜(고정 경로, 한 번에 하나의 변경, 3회 실행)을 따르고, 결과를 `reports/report.md`로 씁니다. 초기 JavaScript 크기는 `npm run build`가 출력하는 gzip 크기를 적습니다.

```markdown
# 측정 보고서: <지역 이름> v<버전>

- 빌드: <커밋 해시>, <날짜>, three.js r<버전>, 텍스처 압축 <ktx2|webp>
- 경로: paths/route-a.json (<길이> m, 재생 속도 4 m/s)
- 초기 JS: <KB> (gzip), 첫 화면까지: <s>

## 기기
| 라벨 | 기기 | OS·브라우저 | 화면 주사율 | 품질 단계 |
| --- | --- | --- | --- | --- |
| desktop | <모델> | <OS / 브라우저 버전> | <Hz> | high |
| phone | <모델> | <OS / 브라우저 버전> | <Hz> | low |

## 결과 (3회 중 중앙값)
| 라벨 | 프레임 p50/p95 (ms) | over33 | 최대 그리기 호출 | 최대 삼각형 | 텍스처 수 | GPU 텍스처 추정 (MB) | 구간 로딩 KB/ms (SEG_00, 01, 02) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| desktop-high |  |  |  |  |  |  |  |
| phone-low |  |  |  |  |  |  |  |

## 예산 대비
| 항목 | 예산(출발 가설) | 측정 | 판정 |
| --- | --- | --- | --- |
| 휴대폰 프레임 p95 | ≤ 33.3 ms |  |  |
| 휴대폰 그리기 호출 | ≤ 100 |  |  |
| 캐릭터 삼각형 | ≤ <M1 예산> |  |  |

## 플레이 테스트 요약
- 참가자: 1명, 첫 방문, <기기>
- 도착: <예/아니오>, <분:초>
- 멈춘 곳: <좌표와 원인 가설> → <수정>

## 해석과 다음 행동
- 가장 비싼 것: <무엇, 어떤 숫자로 알았나>
- 숫자가 측정한 것이 맞는지: <주사율 상한, 발열, 캐시 상태 확인 결과>
- 다음에 바꿀 하나: <변경>, 기대 효과 <숫자>
```

## README 출처·라이선스 템플릿

호요버스의 팬 창작 가이드는 모델을 포함한 콘텐츠의 권리가 호요버스에 있고, 공식 소재를 추출하거나 복사해 파는 행위에 대응하며, 팬 창작물은 독창적이어야 한다고 적습니다([공식] [Honkai: Star Rail Fan Creations Guide v1.0](https://www.hoyolab.com/article/17883171)). [공식] [법률 FAQ](https://www.hoyolab.com/article/143098)는 비상업적 개인 이용을 금지하지 않지만 라이선스를 주는 것은 아니라고 밝힙니다. 이 캡스톤은 팬 창작물이 아니라 **오리지널 작품**이고, 호요버스 자료는 **기법을 배운 참고 문헌**입니다. README는 그 구분을 표로 보여 줍니다.

```markdown
## 출처와 라이선스

이 프로젝트의 캐릭터, 지형, 식생, 건축, 텍스처는 모두 직접 만들었습니다.
게임 클라이언트에서 추출한 모델·텍스처·셰이더와 그 파생물은 쓰지 않았습니다.

### 직접 만든 것
| 항목 | 파일 | 도구 |
| --- | --- | --- |
| 캐릭터 | blend/character.blend | Blender <버전> |
| 램프 텍스처 | public/textures/character/ramp.png | <이미지 편집기> |

### 코드와 도구 (라이선스는 각 저장소의 LICENSE 파일로 확인)
| 이름 | 용도 | 라이선스 | 링크 |
| --- | --- | --- | --- |
| three.js | 렌더링 | MIT | https://github.com/mrdoob/three.js |
| Draco 디코더 | 지오메트리 디코딩 | Apache-2.0 | https://github.com/google/draco |
| Basis Universal 트랜스코더 | KTX2 텍스처 | Apache-2.0 | https://github.com/BinomialLLC/basis_universal |
| meshoptimizer 디코더 | meshopt 디코딩 | MIT | https://github.com/zeux/meshoptimizer |
| <외부 폰트·사운드 등> | <용도> | <라이선스> | <링크> |

### 참고만 한 자료 (에셋을 가져오지 않음)
| 자료 | 종류 | 무엇을 배웠나 |
| --- | --- | --- |
| Haoyu Cai, 'Genshin Impact': Crafting an Anime Style Open World, GDC 2021 | 공식 발표 | 캐릭터를 장면의 스타일 기준으로 삼는 방식 |
| <커뮤니티 분석 글> | 커뮤니티 추정 | <기법>, 추출 에셋 전제 여부: <예/아니오> |
```

라이선스 칸의 값은 three.js의 `package.json`, three.js 저장소에 함께 들어 있는 Draco·Basis 디코더 README, meshopt 디코더 파일 머리말에서 확인한 것입니다. 쓰는 버전이 바뀌면 다시 확인합니다.

## 산출물과 완료 기준

**산출물.**

- Blender: 완성 캐릭터, 지형·식생·건축 키트, 구간별 컬렉션, `export_character.py`·`export_segments.py`.
- three.js: 정적 호스팅에 배포한 웹 장면(이동·카메라·시간대 슬라이더), `build-assets.sh`, `check-character.mjs`, `reports/`의 측정 JSON·플레이 테스트 JSON·`report.md`, 출처·라이선스가 적힌 README, 회고.

**완료 기준.** 앞의 "완료 기준을 증거로 바꾸기" 표의 여섯 줄에 모두 증거 파일이 있습니다.

- [ ] **에셋 완성**: 걷기 루프와 공격 액션 하나를 가진 캐릭터, 지역 에셋, 내보내기·압축 스크립트. `npm run assets`가 종료 코드 0으로 끝난다.
- [ ] **장면 조립**: 셰이더·조명·후처리·애니메이션·구간 로딩 통합. 캐릭터와 월드가 같은 3단계 그림자·외곽선 규칙을 따르고, 시간대 슬라이더 하나가 조명·하늘·안개와 캐릭터의 밤 색을 바꾸며, 화면은 M11의 composer로 그린다.
- [ ] **배포와 측정 보고서**: 플레이 테스트 기록, 두 기기 측정표, 출처·라이선스, 회고.

회고에는 커리큘럼의 질문에 대한 답을 적습니다. 얼굴 그림자가 빛을 돌려도 버티는 이유를 M3·M5의 어느 파일 어느 줄이 만드는지, 첫 방문자가 랜드마크를 찾은 이유를 M7의 어느 결정이 만드는지 가리킵니다.

## jian-adventure 노트

> 한 취미 게임 프로젝트를 읽기 전용으로 검토한 뒤 가장 먼저 권한 것은 수직 슬라이스였습니다. 예산 안에 들어오고 리깅된 캐릭터 하나를 실제 게임 카메라에 넣어 실제 기기에서 판정하기 전에는 더 다듬지 말자는 권고였습니다. 검토 시점에 Blender에서 여러 차례 다듬은 캐릭터는 실행 중인 게임에 들어가 있지 않았고, 게임 속 캐릭터는 기본 재질의 캡슐과 구였습니다. 캡스톤의 순서가 캐릭터와 구간 하나에서 시작하는 이유입니다.

## 정리

- 캡스톤은 새 기법보다 합치는 순서와 끝났다는 증거를 배우는 모듈입니다. 수직 슬라이스(캐릭터·카메라·구간 하나·휴대폰)부터 만듭니다.
- 에셋은 Blender 검사 스크립트를 통과해야만 내보내고, 압축 전 glb를 glTF-Transform으로 읽어 M2·M6a·M6b의 이름과 외곽선 색 속성을 다시 확인합니다.
- 장면은 렌더러 → 빛·하늘·composer → 월드 gradientMap → 캐릭터 → 구간과 LOD → 풀과 품질 단계 → 측정 순서로 조립하고, 앞 모듈의 함수를 원래 이름 그대로 가져옵니다. "같은 그림"은 같은 텍스처가 아니라 같은 3단계 그림자와 외곽선 규칙입니다.
- 길 찾기는 만든 사람이 판정할 수 없습니다. 첫 방문자 한 명의 궤적과 멈춘 지점이 레벨을 고칠 근거입니다.
- 출처와 라이선스는 README의 표로 남기고, 호요버스 자료는 에셋이 아닌 참고 문헌으로 구분합니다.

### 다음 학습 (Next Learning)

- 이전: [M12 월드 스트리밍·LOD와 웹 성능](/2026/11/21/hoyo-style-m12-world-streaming-lod-performance.html)
- 다음: [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html). 진행 현황의 체크박스를 채우고, 막혔던 모듈을 후속 커리큘럼으로 이어 갑니다.
- 후속 세부 커리큘럼 후보: **Level-Design-for-Exploration**(F8)으로 플레이 테스트에서 나온 길 찾기 문제를, **Blender-Python-Asset-Pipeline**(F14)으로 이 모듈의 빌드 스크립트를 넓힙니다.

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 문서**

- Haoyu Cai, ['Genshin Impact': Crafting an Anime Style Open World](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an), GDC 2021
- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020(Unity Japan 일본어판)
- [Honkai: Star Rail Fan Creations Guide v1.0](https://www.hoyolab.com/article/17883171), [원신 법률 FAQ](https://www.hoyolab.com/article/143098), HoYoLAB

**[공식·보도] 기사**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html)
- Siliconera, [Genshin Impact GDC 2021 Talk Discusses Commercialization in Character Designs](https://www.siliconera.com/genshin-impact-gdc-2021-character-designs/)
- Noisy Pixel, [Genshin Impact Interview: How it Started and the Future](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)
- AUTOMATON, [원신 폰타인 개발팀 이메일 인터뷰](https://automaton-media.com/articles/interviewsjp/20230927-266033/)

**[커뮤니티]**

- [Level Design Postmortem: Sixth Street (Zenless Zone Zero)](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-), Game Developer 블로그(전직 ZZZ 레벨 디자이너의 회고, 호요버스 공식 채널 아님)

**[비HoYo 공식] 도구 문서**

- three.js: [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [WebGLRenderer.info](https://threejs.org/docs/pages/WebGLRenderer.html), [How to dispose of objects](https://threejs.org/manual/pages/how-to-dispose-of-objects.html)
- Blender: [glTF 내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html), [명령줄 인자](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html)
- 빌드와 배포: [glTF-Transform CLI](https://gltf-transform.dev/cli), [Vite, Deploying a Static Site](https://vite.dev/guide/static-deploy)

**찾지 못한 것.** 호요버스가 수직 슬라이스, 플레이 테스트 절차, 성능 보고서 양식을 설명한 공식 자료. 이 글의 순서와 템플릿은 이 커리큘럼의 제안입니다.
