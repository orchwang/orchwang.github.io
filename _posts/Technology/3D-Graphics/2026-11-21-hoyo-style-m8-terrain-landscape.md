---
layout: post
title: "HoYo-Style 3D M8: 지형과 풍경"
date: 2026-11-21 00:09:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, terrain, level-design, shader]
published: true
excerpt: "원신 제작진이 공개한 지형 원칙(레퍼런스는 해체하고 다시 만든다, 레이어를 늘리지 않고 색조 함수로 색을 바꾼다)을 따라 M7 그레이박스를 지형 메시와 바위 모듈로 바꿉니다. three.js에서는 높이·경사·풀 마스크로 색을 고르는 툰 지형 셰이더와 깊이 텍스처로 칠하는 툰 물 연못을 만듭니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="M8 지형과 풍경의 대표 그림. 오른쪽 언덕은 왼쪽 면이 가파른 절벽이고 위가 평평한 고원이며, 고원 위에 랜드마크 탑이 서 있다. 흙길이 풀밭에서 언덕의 완만한 오른쪽 비탈을 따라 고원까지 올라간다. 왼쪽 앞에는 가장자리에 거품 띠가 있고 안쪽으로 갈수록 짙어지는 작은 툰 연못이 있다. 아래에는 같은 풍경을 가로로 자른 단면의 세 층이 그림과 같은 가로 위치에 맞춰 놓여 있다. 높이 층은 연못이 가장 낮고 고원이 가장 높으며, 경사 층은 절벽에서만 진하고 오른쪽 비탈에서 중간이고, 풀 마스크 층은 연못과 절벽을 비운 채 풀밭과 고원 일부만 칠해져 있다." viewBox="0 0 320 322" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M8 지형과 풍경 — 절벽 고원 위 랜드마크, 흙길, 툰 연못, 높이·경사·풀 마스크 단면</title>
  <defs>
    <pattern id="m8-hdr-grass" width="8" height="7" patternUnits="userSpaceOnUse">
      <path d="M1.5,7 L2.5,2.5 M4,7 L4,1.5 M6.5,7 L5.5,2.5" fill="none" stroke="currentColor" stroke-width="0.9" stroke-opacity="0.55"/>
    </pattern>
    <clipPath id="m8-hdr-scene">
      <rect x="12" y="52" width="296" height="170" rx="4"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M8 · 지형과 풍경</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">레퍼런스를 해체해 땅·바위·물을 다시 세운다</text>
  <rect x="12" y="52" width="296" height="170" rx="4" fill="var(--bg-light)"/>
  <g clip-path="url(#m8-hdr-scene)">
    <path d="M12,132 L46,106 L78,122 L118,92 L156,118 L196,94 L236,112 L272,86 L308,104 L308,222 L12,222 Z" fill="currentColor" fill-opacity="0.08"/>
    <circle cx="290" cy="70" r="8" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2"/>
    <path d="M12,170 Q56,160 100,166 T194,160 L200,160 L200,222 L12,222 Z" fill="currentColor" fill-opacity="0.12"/>
    <path d="M198,160 L204,100 L268,98 Q290,100 308,126 L308,222 L198,222 Z" fill="currentColor" fill-opacity="0.24"/>
    <path d="M12,170 Q56,160 100,166 T194,160 L200,160 L200,222 L12,222 Z" fill="url(#m8-hdr-grass)"/>
    <path d="M226,99 L262,98 L262,110 L226,111 Z" fill="url(#m8-hdr-grass)"/>
    <path d="M198,160 L204,100 L220,100 L226,118 L218,136 L224,160 Z" fill="currentColor" fill-opacity="0.45" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round"/>
    <path d="M205,118 L216,118 M203,138 L214,138" fill="none" stroke="currentColor" stroke-width="1.2"/>
    <g fill="currentColor" fill-opacity="0.35" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round">
      <path d="M176,164 L180,153 L189,150 L195,157 L194,164 Z"/>
      <path d="M160,168 L163,161 L170,160 L172,168 Z"/>
    </g>
    <path d="M150,222 Q164,198 186,190 Q236,174 280,140 Q296,120 272,104 L254,98" fill="none" stroke="currentColor" stroke-width="3" stroke-dasharray="5 3" stroke-linecap="round"/>
    <rect x="246" y="66" width="12" height="32" fill="currentColor" fill-opacity="0.6"/>
    <path d="M243,67 L252,53 L261,67 Z" fill="var(--accent-color)"/>
    <ellipse cx="96" cy="198" rx="46" ry="13" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
    <ellipse cx="96" cy="198" rx="40" ry="10" fill="currentColor" fill-opacity="0.22"/>
    <ellipse cx="96" cy="198" rx="25" ry="6" fill="currentColor" fill-opacity="0.45"/>
  </g>
  <rect x="12" y="52" width="296" height="170" rx="4" fill="none" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <text x="238" y="80" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">랜드마크</text>
  <rect x="160" y="110" width="34" height="18" rx="3" fill="var(--bg-panel)"/>
  <text x="177" y="123" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">절벽</text>
  <rect x="62" y="140" width="68" height="18" rx="3" fill="var(--bg-panel)"/>
  <text x="96" y="153" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">툰 연못</text>
  <!-- cross-section strip, aligned with the scene's x positions -->
  <g stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" stroke-opacity="0.6">
    <line x1="212" y1="222" x2="212" y2="312"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor">
    <text x="12" y="250">높이 y</text>
    <text x="12" y="274">경사</text>
    <text x="12" y="298">풀 마스크</text>
  </g>
  <g stroke="none">
    <rect x="76" y="239" width="68" height="14" fill="currentColor" fill-opacity="0.05"/>
    <rect x="144" y="239" width="56" height="14" fill="currentColor" fill-opacity="0.18"/>
    <rect x="200" y="239" width="70" height="14" fill="currentColor" fill-opacity="0.62"/>
    <rect x="270" y="239" width="38" height="14" fill="currentColor" fill-opacity="0.38"/>
    <rect x="76" y="263" width="124" height="14" fill="currentColor" fill-opacity="0.06"/>
    <rect x="198" y="263" width="28" height="14" fill="var(--accent-color)"/>
    <rect x="226" y="263" width="44" height="14" fill="currentColor" fill-opacity="0.06"/>
    <rect x="270" y="263" width="38" height="14" fill="currentColor" fill-opacity="0.35"/>
    <rect x="144" y="287" width="54" height="14" fill="url(#m8-hdr-grass)"/>
    <rect x="226" y="287" width="36" height="14" fill="url(#m8-hdr-grass)"/>
  </g>
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <rect x="76" y="239" width="232" height="14" rx="2"/>
    <rect x="76" y="263" width="232" height="14" rx="2"/>
    <rect x="76" y="287" width="232" height="14" rx="2"/>
  </g>
</svg>
<figcaption>절벽 고원 위 랜드마크와 흙길, 앞쪽의 툰 연못. 아래 세 띠는 같은 풍경을 가로로 자른 단면으로, 지형 셰이더가 읽는 높이·경사·풀 마스크를 보여 준다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M7 월드·레벨 디자인, 레이아웃과 랜드마크](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html) · 다음: [M9 스타일라이즈드 식생](/2026/11/21/hoyo-style-m9-foliage.html)

## 이 모듈에서 할 일

M7에서 회색 상자로 길과 랜드마크를 걸어 봤습니다. 이제 그 상자를 땅으로 바꿉니다. 지형은 월드 트랙(M7~M12)의 두 번째 모듈이고, 이후 식생(M9)과 건축(M10)이 모두 이 땅 위에 놓입니다. 원신 제작진도 지형을 월드의 모든 내용을 받치는 기반이라고 부릅니다([공식] Bilibili 장가계 편, 아래 개념 절).

이 모듈의 일은 세 가지입니다. 실제 풍경 사진을 **해체해** 형태 원칙만 뽑습니다. 그 원칙으로 Blender에서 지형 메시와 재사용할 바위·절벽 모듈을 만듭니다. three.js에서 지형 셰이더 하나로 높이·경사·풀 영역에 따라 색을 고르고, 레이어를 늘리는 대신 **색조 함수**로 색을 흔듭니다. 마지막으로 물가 하나를 깊이 기반 툰 물로 칠합니다.

## 학습 목표

1. 실제 지형 사진 한 장을 실루엣·덩어리 비율·경사·물길·색 구역으로 나눈 **레퍼런스 해체 메모**를 쓰고, 무엇을 남기고 무엇을 버렸는지 적는다.
2. Blender Python으로 M7의 길과 랜드마크를 따르는 지형 메시를 만들고, 길은 평평하게, 랜드마크는 절벽 위 고원으로 다듬는다.
3. 회전·크기만 바꿔 재사용할 수 있는 바위·절벽 모듈 3~5개를 만든다.
4. three.js 지형 셰이더에서 높이·경사·풀 마스크로 색을 고르고, 색조 함수를 켜고 끈 비교를 남긴다.
5. 정점을 옮긴 뒤 노멀을 다시 계산해야 하는 이유를 설명한다.
6. 깊이 텍스처의 차이로 얕은 물·깊은 물·물가 거품을 칠하는 툰 물 연못을 만든다.

## 개념: 지형은 레퍼런스를 해체해서 만든다

원신의 지형에는 현실 레퍼런스가 있다고 공식 자료가 밝힙니다.

- [공식] 원신 공식 Bilibili 계정의 [장가계 협업 영상](https://www.bilibili.com/video/BV1B54y117Wn) 설명은 오픈 월드 아트에서 지형이 "이 세계의 모든 내용을 받치는 기반"이라고 쓰고, 장가계의 봉우리 숲에서 리월의 절운간과 천형산 입구를 만들었다고 밝힙니다.
- [공식] HoYoLAB의 [계림 편](https://www.hoyolab.com/article/96306)은 계림의 풍경과 문화 요소가 적화주(Dihua Marsh)에 큰 영감을 주었다고 적습니다.
- [공식] 폰타인 [아트 전시 보도자료](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta)는 수중 지역이 유럽의 산과 자연에서 영감을 얻었다고 하고, 환경 콘셉트 스케치 60점 이상과 콘셉트 일러스트 30점 이상을 전시했다고 밝힙니다. 콘셉트가 지형보다 먼저 온다는 근거로 읽을 수 있습니다.

레퍼런스를 어떻게 쓰는지에 대한 답도 있습니다. [공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)가 전한 호요버스의 서면 답변은 "All real-world references and inspirations are deconstructed and recreated instead of simply being adjusted and adapted"입니다. 현실 레퍼런스를 조금 고쳐 쓰지 않고, 해체한 뒤 다시 만든다는 뜻입니다.

이 커리큘럼은 그 말을 작업 순서로 바꿉니다. 사진을 따라 조각하지 않고, 사진에서 **형태 원칙**만 뽑아 내 지역의 동선도(M7) 위에 다시 세웁니다. 아래 표가 그 메모 양식입니다. 항목은 이 커리큘럼의 정리이고, 호요버스가 쓰는 양식이 아닙니다.

| 관찰 항목 | 사진에서 본 것 | 남길 형태 원칙 | 버릴 것 | 내 지역에 적용 |
| --- | --- | --- | --- | --- |
| 스카이라인 실루엣 | 봉우리 셋이 높이를 달리하며 겹친다 (작성 예) | | | |
| 덩어리 비율 (큰:중간:작은) | | | | |
| 경사와 절벽의 위치 | | | | |
| 물이 흐르고 고이는 곳 | | | | |
| 길이 지형을 따르는 방식 | | | | |
| 색 구역 (풀·흙·바위·물가) | | | | |

"버릴 것" 칸이 핵심입니다. 실제 지형은 걷기 불편한 경사, 길을 가리는 능선, 읽히지 않는 잔주름이 많습니다. M7에서 정한 시야선과 길을 해치는 형태는 아무리 아름다워도 버립니다.

<figure class="post-figure">
<svg role="img" aria-label="레퍼런스 해체의 세 단계. 맨 위 출처 표시: 해체하고 다시 만든다는 원칙은 공식·보도, 메모 양식은 이 커리큘럼의 정리. 1단계는 실제 풍경 사진 자리로, 높이가 서로 다른 봉우리 숲 기둥들이 늘어선 단순한 실루엣이다. 원칙만 남긴다는 화살표를 지나 2단계에서는 같은 실루엣을 흐리게 깔고 그 위에 형태 원칙을 메모한다. 봉우리 꼭대기를 잇는 스카이라인 선, 큰·중간·작은 덩어리를 표시한 원 세 개, 기둥 사이를 흐르는 물길 화살표, 그리고 잔주름에는 버림을 뜻하는 X 표시가 있다. 내 동선 위에 다시 세운다는 화살표를 지나 3단계에서는 M7 동선도 격자 위에 새로 세운 내 지형이 있다. 큰 덩어리는 랜드마크 탑이 선 절벽 고원, 중간 덩어리는 언덕, 작은 덩어리는 바위이고, 왼쪽에 연못이 있으며 시작점에서 고원까지 길이 이어진다." viewBox="0 0 320 572" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>레퍼런스 해체 세 단계 — 사진 자리, 형태 원칙 메모, 내 동선 위에 다시 세운 지형</title>
  <defs>
    <marker id="m8-ref-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m8-ref-water" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">레퍼런스 해체 세 단계</text>
  <rect x="12" y="34" width="296" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="160" y="49" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">[공식·보도] 레퍼런스는 해체하고 다시 만든다</text>
  <rect x="12" y="62" width="296" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="77" text-anchor="middle" font-size="11" fill="currentColor">세 단계와 메모 양식은 이 커리큘럼의 정리</text>
  <!-- (1) photo slot -->
  <text x="12" y="102" font-size="13" font-weight="700" fill="currentColor">① 사진 자리 · 봉우리 숲 실루엣</text>
  <rect x="12" y="108" width="296" height="90" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <path d="M22,192 V157 Q22,150 29,150 H31 Q38,150 38,157 V192 Z M42,192 V131 Q42,124 49,124 H57 Q64,124 64,131 V192 Z M68,192 V167 Q68,160 75,160 H75 Q82,160 82,167 V192 Z M86,192 V125 Q86,118 93,118 H105 Q112,118 112,125 V192 Z M118,192 V153 Q118,146 125,146 H129 Q136,146 136,153 V192 Z M140,192 V137 Q140,130 147,130 H163 Q170,130 170,137 V192 Z M176,192 V169 Q176,162 183,162 H185 Q192,162 192,169 V192 Z M196,192 V119 Q196,112 203,112 H213 Q220,112 220,119 V192 Z M226,192 V157 Q226,150 233,150 H237 Q244,150 244,157 V192 Z M248,192 V133 Q248,126 255,126 H269 Q276,126 276,133 V192 Z M282,192 V155 Q282,148 289,148 H291 Q298,148 298,155 V192 Z" fill="currentColor" fill-opacity="0.32"/>
  <g fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.7">
    <path d="M96,136 l5,3 l-5,3 l5,3 l-5,3"/>
    <path d="M150,148 l5,3 l-5,3 l5,3"/>
    <path d="M256,140 l5,3 l-5,3 l5,3 l-5,3"/>
    <path d="M202,130 l5,3 l-5,3 l5,3"/>
  </g>
  <rect x="12" y="186" width="296" height="12" fill="currentColor" fill-opacity="0.16"/>
  <line x1="40" y1="204" x2="40" y2="234" stroke="currentColor" stroke-width="2" marker-end="url(#m8-ref-arrow)"/>
  <text x="54" y="224" font-size="12" font-weight="700" fill="var(--accent-color)">원칙만 남긴다</text>
  <!-- (2) principle memo over the faded silhouette -->
  <text x="12" y="258" font-size="13" font-weight="700" fill="currentColor">② 형태 원칙 메모</text>
  <rect x="12" y="264" width="296" height="90" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <g transform="translate(0,156)">
    <path d="M22,192 V157 Q22,150 29,150 H31 Q38,150 38,157 V192 Z M42,192 V131 Q42,124 49,124 H57 Q64,124 64,131 V192 Z M68,192 V167 Q68,160 75,160 H75 Q82,160 82,167 V192 Z M86,192 V125 Q86,118 93,118 H105 Q112,118 112,125 V192 Z M118,192 V153 Q118,146 125,146 H129 Q136,146 136,153 V192 Z M140,192 V137 Q140,130 147,130 H163 Q170,130 170,137 V192 Z M176,192 V169 Q176,162 183,162 H185 Q192,162 192,169 V192 Z M196,192 V119 Q196,112 203,112 H213 Q220,112 220,119 V192 Z M226,192 V157 Q226,150 233,150 H237 Q244,150 244,157 V192 Z M248,192 V133 Q248,126 255,126 H269 Q276,126 276,133 V192 Z M282,192 V155 Q282,148 289,148 H291 Q298,148 298,155 V192 Z" fill="currentColor" fill-opacity="0.12"/>
    <rect x="12" y="186" width="296" height="12" fill="currentColor" fill-opacity="0.08"/>
  </g>
  <polyline points="14,320 30,306 53,280 75,316 99,274 127,302 155,286 184,318 208,268 235,306 262,282 290,304 306,318" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linejoin="round"/>
  <g fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="4 3">
    <circle cx="208" cy="300" r="28"/>
    <circle cx="99" cy="298" r="20"/>
    <circle cx="75" cy="332" r="10"/>
  </g>
  <path d="M118,344 Q150,334 176,342 Q198,348 226,340" fill="none" stroke="currentColor" stroke-width="2.2" stroke-dasharray="5 3" marker-end="url(#m8-ref-water)"/>
  <path d="M256,290 l5,3 l-5,3 l5,3 l-5,3" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <g stroke="var(--accent-color)" stroke-width="2.2" stroke-linecap="round">
    <line x1="266" y1="292" x2="276" y2="302"/>
    <line x1="276" y1="292" x2="266" y2="302"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" paint-order="stroke" stroke="var(--bg-light)" stroke-width="3" stroke-linejoin="round">
    <text x="126" y="276">스카이라인</text>
    <text x="208" y="305" text-anchor="middle">큰</text>
    <text x="99" y="302" text-anchor="middle">중</text>
    <text x="75" y="336" text-anchor="middle">작</text>
    <text x="232" y="346">물길</text>
    <text x="304" y="334" text-anchor="end">버림</text>
  </g>
  <line x1="40" y1="360" x2="40" y2="390" stroke="currentColor" stroke-width="2" marker-end="url(#m8-ref-arrow)"/>
  <text x="54" y="380" font-size="12" font-weight="700" fill="var(--accent-color)">내 동선 위에 다시 세운다</text>
  <!-- (3) my terrain rebuilt on the M7 route map -->
  <text x="12" y="414" font-size="13" font-weight="700" fill="currentColor">③ M7 동선도 위에 다시 세운 내 지형</text>
  <rect x="12" y="420" width="296" height="124" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <g stroke="currentColor" stroke-width="0.8" stroke-opacity="0.18">
    <line x1="32" y1="420" x2="32" y2="544"/><line x1="72" y1="420" x2="72" y2="544"/><line x1="112" y1="420" x2="112" y2="544"/><line x1="152" y1="420" x2="152" y2="544"/><line x1="192" y1="420" x2="192" y2="544"/><line x1="232" y1="420" x2="232" y2="544"/><line x1="272" y1="420" x2="272" y2="544"/>
    <line x1="12" y1="444" x2="308" y2="444"/><line x1="12" y1="484" x2="308" y2="484"/><line x1="12" y1="524" x2="308" y2="524"/>
  </g>
  <path d="M194,538 L202,474 Q204,466 212,466 L262,466 Q272,468 284,486 L306,538 Z" fill="currentColor" fill-opacity="0.3"/>
  <path d="M194,538 L202,474 Q204,466 212,466" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <rect x="230" y="442" width="10" height="24" fill="currentColor" fill-opacity="0.6"/>
  <path d="M227,443 L235,430 L243,443 Z" fill="var(--accent-color)"/>
  <path d="M100,538 Q126,494 150,494 Q172,496 192,538 Z" fill="currentColor" fill-opacity="0.2"/>
  <g fill="currentColor" fill-opacity="0.35" stroke="currentColor" stroke-width="1.1" stroke-linejoin="round">
    <path d="M58,538 L61,528 L69,526 L74,532 L74,538 Z"/>
    <path d="M78,538 L80,532 L86,531 L88,538 Z"/>
  </g>
  <ellipse cx="36" cy="534" rx="20" ry="6" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <ellipse cx="36" cy="534" rx="12" ry="3.5" fill="currentColor" fill-opacity="0.4"/>
  <path d="M92,534 Q150,530 196,526 Q252,522 290,516 Q300,498 282,482 L262,468" fill="none" stroke="currentColor" stroke-width="2.4" stroke-dasharray="5 3" stroke-linecap="round"/>
  <circle cx="92" cy="534" r="4" fill="var(--accent-color)"/>
  <g font-size="11" font-weight="700" fill="currentColor" paint-order="stroke" stroke="var(--bg-light)" stroke-width="3" stroke-linejoin="round">
    <text x="18" y="436" font-weight="400" fill="var(--text-light)">M7 동선도 격자</text>
    <text x="222" y="456" text-anchor="end">랜드마크</text>
    <text x="36" y="520" text-anchor="middle">연못</text>
    <text x="96" y="518" text-anchor="middle">시작</text>
  </g>
  <text x="160" y="562" text-anchor="middle" font-size="11" fill="var(--text-light)">스카이라인 · 큰:중:작 비율 · 물길만 옮겨 왔다</text>
</svg>
<figcaption>사진을 따라 조각하지 않고, 형태 원칙만 메모로 남긴 뒤 M7 동선도 위에 다시 세운다. 원칙은 공식·보도에서, 세 단계와 메모 양식은 이 커리큘럼의 정리다.</figcaption>
</figure>

## 개념: 레이어를 늘리지 않고 색을 바꾼다

원신 지형 셰이더에 대한 공식 정보는 GDC 2021 발표의 보도 하나에 모여 있습니다. [공식] Haoyu Cai의 [발표 초록](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an)은 범위만 말하고, 세부는 [공식·보도] [패미통 리포트](https://www.famitsu.com/news/202107/23228135.html)에서 옵니다.

- 지형 레이어는 최대 8개였고, 이것이 제작상의 제한이 되었다. 그래서 커스텀 색조 기능을 만들어 레이어를 추가하지 않고도 색 변화를 얻었다.
- 절벽과 바위는 월드에서 큰 비율을 차지하고, 모든 절벽과 언덕은 캐릭터가 기어오를 수 있다.
- 바위를 양식화하려고 텍스처 세 장을 섞어, 가까이·중간·멀리에서 볼 때 효과가 달라지게 했다.

보도이므로 표현은 발표 원문과 다를 수 있습니다. 색조 함수의 수식, 8개 레이어의 종류, 블렌딩 방식은 **공개되지 않았습니다.** 아래 셰이더는 "레이어 수를 늘리지 않고 색 변화를 얻는다"는 원칙만 따른 이 커리큘럼의 구현입니다.

[공식] Unite Seoul 2020의 [콘솔 렌더링 발표](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)는 원신 전체 룩을 "PBR based stylized rendering"이라고 부릅니다. 그래서 월드가 캐릭터처럼 딱딱 끊기는 셀 셰이딩만으로 칠해진다고 단정할 수 없습니다. 이 커리큘럼은 M5 기본 단계와 같은 3단 gradientMap을 지형에도 쓰지만, 단계를 부드럽게 푸는 선택도 열어 둡니다.

### 세 가지 입력과 하나의 색조

이 모듈의 지형 셰이더는 정점마다 세 가지를 읽습니다.

- **높이.** 월드 y 좌표입니다. 높은 곳은 햇볕에 바랜 마른 풀색으로 바꿉니다.
- **경사.** `1 - normal.y`입니다. 가파른 곳은 바위색입니다. 경사는 노멀에서 나오므로 정점을 옮긴 뒤 노멀을 다시 계산하지 않으면 틀린 값을 읽습니다.
- **풀 마스크.** 칠한 영역입니다. Blender에서 색 속성으로 칠하거나 절차적으로 만들고, 셰이더에는 정점 속성 하나로 들어갑니다.

이 셋으로 기본색을 고른 뒤, 아주 낮은 주파수의 노이즈 하나로 색조 함수를 돌립니다. 색조 함수는 색을 회색 축 둘레로 조금 돌리고(색상 이동) 밝기를 조금 바꿉니다. 텍스처를 한 장도 늘리지 않고, 같은 풀색이 언덕마다 조금씩 다른 풀색이 됩니다.

[커뮤니티] [Three.js Journey의 Stylized Nature Scene](https://threejs-journey.com/lessons/webgpu-tsl/stylized-nature-scene)은 데이터 텍스처 한 장의 R 채널로 높이, G 채널로 풀 영역을 정하는 구성을 쓰고, 변위만 주면 노멀이 갱신되지 않아 그림자가 깨진다고 경고합니다. 이 모듈의 구성도 같은 생각입니다. [커뮤니티] Runtime Virtual Texture로 바위와 지형을 섞는 [UE5 원신풍 환경 튜토리얼](https://80.lv/articles/learn-how-to-set-up-genshin-impact-style-rvt-environment-in-ue5)은 엔진이 다르지만 "바위가 땅 색을 이어받아 땅에 박혀 보이게" 하는 같은 목표를 보여 줍니다. 둘 다 원신의 실제 구현이 아니라 원신풍을 노린 제3자의 작업입니다.

<figure class="post-figure">
<svg role="img" aria-label="지형 색 결정 흐름의 세로 순서도. 출처 표시: 지형 레이어가 최대 8개라 레이어를 늘리지 않고 색조 기능으로 색을 바꿨다는 것은 공식·보도이고, 색조 함수의 수식은 공개되지 않아 아래 tintFn은 이 커리큘럼의 구현이다. 맨 위 정점마다 읽는 입력 세 칸은 높이(월드 y), 경사(1 빼기 normal.y), 풀 마스크(aGrass)다. 세 입력이 1단계 기본색 선택으로 모여 흙, 풀, 바위, 높은 곳 순서로 섞인다. 마스크는 흙과 풀을, 경사는 바위를, 높이는 높은 곳의 색을 정한다. 2단계 색조 함수 tintFn은 왼쪽에서 들어오는 낮은 주파수 노이즈 n으로 색상을 조금 돌리고 밝기를 조금 바꾼다. 옆 주석은 텍스처 장수는 그대로라는 뜻이다. 3단계는 그림자에서 밝은 면까지 80, 170, 255 세 단계로 끊는 램프다. 맨 아래 작은 그림에서는 같은 기본 풀색 칩 하나가 tintFn을 지나 노란 쪽, 차가운 쪽, 밝게, 어둡게 네 가지 풀색 칩으로 갈라진다." viewBox="0 0 320 612" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>지형 색 결정 흐름 — 높이·경사·풀 마스크 → 기본색 → 색조 함수 → 3단 램프</title>
  <defs>
    <marker id="m8-tint-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">지형 색 결정 흐름</text>
  <rect x="12" y="34" width="296" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="160" y="49" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">[공식·보도] 레이어 최대 8개 → 색조로 색 변화</text>
  <rect x="12" y="62" width="296" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="77" text-anchor="middle" font-size="11" fill="currentColor">수식은 비공개 · 아래 tintFn은 이 커리큘럼의 구현</text>
  <text x="12" y="104" font-size="11" fill="var(--text-light)">셰이더 입력 (정점마다)</text>
  <!-- inputs -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5">
    <rect x="12" y="112" width="92" height="44" rx="4"/>
    <rect x="114" y="112" width="92" height="44" rx="4"/>
    <rect x="216" y="112" width="92" height="44" rx="4"/>
  </g>
  <g text-anchor="middle" fill="currentColor">
    <text x="58" y="130" font-size="12" font-weight="700">높이</text>
    <text x="58" y="147" font-size="11">월드 y</text>
    <text x="160" y="130" font-size="12" font-weight="700">경사</text>
    <text x="160" y="147" font-size="11">1 − normal.y</text>
    <text x="262" y="130" font-size="12" font-weight="700">풀 마스크</text>
    <text x="262" y="147" font-size="11">aGrass</text>
  </g>
  <g stroke="currentColor" stroke-width="1.8">
    <line x1="58" y1="156" x2="58" y2="178" marker-end="url(#m8-tint-arrow)"/>
    <line x1="160" y1="156" x2="160" y2="178" marker-end="url(#m8-tint-arrow)"/>
    <line x1="262" y1="156" x2="262" y2="178" marker-end="url(#m8-tint-arrow)"/>
  </g>
  <!-- (1) base color -->
  <rect x="12" y="180" width="296" height="72" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.6"/>
  <text x="24" y="198" font-size="12" font-weight="700" fill="currentColor">① 기본색 선택</text>
  <g stroke="currentColor" stroke-width="1.3">
    <rect x="23" y="208" width="58" height="22" rx="3" fill="currentColor" fill-opacity="0.16"/>
    <rect x="95" y="208" width="58" height="22" rx="3" fill="var(--orc-green)" fill-opacity="0.4"/>
    <rect x="167" y="208" width="58" height="22" rx="3" fill="currentColor" fill-opacity="0.36"/>
    <rect x="239" y="208" width="58" height="22" rx="3" fill="var(--gold)" fill-opacity="0.25"/>
  </g>
  <g stroke="currentColor" stroke-width="1.4">
    <line x1="82" y1="219" x2="93" y2="219" marker-end="url(#m8-tint-arrow)"/>
    <line x1="154" y1="219" x2="165" y2="219" marker-end="url(#m8-tint-arrow)"/>
    <line x1="226" y1="219" x2="237" y2="219" marker-end="url(#m8-tint-arrow)"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="52" y="223">흙</text>
    <text x="124" y="223">풀</text>
    <text x="196" y="223">바위</text>
    <text x="268" y="223">높은 곳</text>
  </g>
  <text x="160" y="246" text-anchor="middle" font-size="11" fill="var(--text-light)">마스크 → 풀 · 경사 → 바위 · 높이 → 높은 곳</text>
  <!-- noise + note -->
  <rect x="12" y="262" width="104" height="36" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="64" y="277" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">노이즈 n</text>
  <text x="64" y="292" text-anchor="middle" font-size="11" fill="var(--text-light)">낮은 주파수</text>
  <rect x="128" y="262" width="110" height="36" rx="4" fill="none" stroke="var(--accent-color)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="183" y="277" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">텍스처 장수는</text>
  <text x="183" y="292" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">그대로</text>
  <g stroke="currentColor" stroke-width="1.8">
    <line x1="64" y1="298" x2="64" y2="314" marker-end="url(#m8-tint-arrow)"/>
    <line x1="272" y1="252" x2="272" y2="314" marker-end="url(#m8-tint-arrow)"/>
  </g>
  <!-- (2) tint -->
  <rect x="12" y="316" width="296" height="50" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="24" y="336" font-size="12" font-weight="700" fill="currentColor">② 색조 함수 tintFn(c, n)</text>
  <text x="24" y="355" font-size="11" fill="currentColor">색상 회전 ± · 밝기 ±</text>
  <line x1="160" y1="366" x2="160" y2="386" stroke="currentColor" stroke-width="1.8" marker-end="url(#m8-tint-arrow)"/>
  <!-- (3) ramp -->
  <rect x="12" y="388" width="296" height="58" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.6"/>
  <text x="24" y="407" font-size="12" font-weight="700" fill="currentColor">③ 3단 램프</text>
  <text x="24" y="424" font-size="11" fill="var(--text-light)">gradientMap</text>
  <text x="24" y="439" font-size="11" fill="var(--text-light)">그림자 → 밝은 면</text>
  <g fill="currentColor" fill-opacity="0.22" stroke="currentColor" stroke-width="1.2">
    <rect x="140" y="425" width="50" height="13"/>
    <rect x="194" y="411" width="50" height="27"/>
    <rect x="248" y="398" width="50" height="40"/>
  </g>
  <g font-size="11" font-weight="700" text-anchor="middle" fill="currentColor">
    <text x="165" y="435">80</text>
    <text x="219" y="435">170</text>
    <text x="273" y="435">255</text>
  </g>
  <!-- chip split -->
  <text x="12" y="474" font-size="12" font-weight="700" fill="currentColor">같은 풀색 하나가 언덕마다 다르게</text>
  <rect x="12" y="520" width="60" height="26" rx="3" fill="var(--orc-green)" stroke="currentColor" stroke-width="1.3"/>
  <text x="42" y="564" text-anchor="middle" font-size="11" fill="currentColor">기본 풀색</text>
  <line x1="74" y1="533" x2="118" y2="533" stroke="currentColor" stroke-width="1.8"/>
  <text x="96" y="525" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">tint</text>
  <g fill="none" stroke="currentColor" stroke-width="1.4">
    <polyline points="118,533 132,498 148,498" marker-end="url(#m8-tint-arrow)"/>
    <polyline points="118,533 132,528 148,528" marker-end="url(#m8-tint-arrow)"/>
    <polyline points="118,533 132,558 148,558" marker-end="url(#m8-tint-arrow)"/>
    <polyline points="118,533 132,588 148,588" marker-end="url(#m8-tint-arrow)"/>
  </g>
  <g stroke="currentColor" stroke-width="1.3">
    <rect x="150" y="486" width="56" height="24" rx="3" fill="var(--orc-green)"/>
    <rect x="150" y="516" width="56" height="24" rx="3" fill="var(--orc-green)"/>
    <rect x="150" y="546" width="56" height="24" rx="3" fill="var(--orc-green)"/>
    <rect x="150" y="576" width="56" height="24" rx="3" fill="var(--orc-green)"/>
  </g>
  <rect x="150" y="486" width="56" height="24" rx="3" fill="var(--gold-bright)" fill-opacity="0.5"/>
  <rect x="150" y="516" width="56" height="24" rx="3" fill="var(--lore-arcane)" fill-opacity="0.35"/>
  <rect x="150" y="546" width="56" height="24" rx="3" fill="var(--hero-ink)" fill-opacity="0.45"/>
  <rect x="150" y="576" width="56" height="24" rx="3" fill="var(--chrome-bg)" fill-opacity="0.4"/>
  <g font-size="11" fill="currentColor">
    <text x="216" y="502">노란 쪽 (색상 −)</text>
    <text x="216" y="532">차가운 쪽 (색상 +)</text>
    <text x="216" y="562">밝게 (밝기 +)</text>
    <text x="216" y="592">어둡게 (밝기 −)</text>
  </g>
</svg>
<figcaption>높이·경사·풀 마스크로 기본색을 고르고, 낮은 주파수 노이즈 하나로 색조를 흔든 뒤 3단 램프로 끊는다. 레이어 대신 색조라는 원칙은 공식·보도, tintFn 수식은 이 커리큘럼의 구현이다.</figcaption>
</figure>

## 개념: 바위는 실루엣 먼저, 물가는 깊이로

바위와 절벽은 지형만큼 많이 깔립니다. 공식 자료는 텍스처 세 장을 거리별로 섞는다는 것 말고 제작 방식을 말하지 않습니다. 그래서 형태는 커뮤니티 제작기를 따릅니다. [커뮤니티] 원신과 지브리를 참고한 [Blue Green Rock](https://gamesartist.co.uk/blue-green-rock) 제작기는 실루엣을 먼저 잡고, 전체에서 세부로 조각하고, 평행한 구조를 깨라고 권합니다. 텍스처의 그라디언트를 약하게 둬야 회전과 크기만 바꿔 재사용할 수 있다는 조언도 있습니다. 아래 Blender 스크립트는 이 조언을 절차적으로 흉내 냅니다. 노이즈로 덩어리를 흔든 뒤, 임의의 평면 몇 장으로 깎아 큰 면을 만듭니다.

물가는 지형의 색을 끝내는 곳입니다. 원신의 물 셰이더를 설명한 공식 자료는 찾지 못했습니다. 웹에서 쓸 수 있는 커뮤니티 방식은 **깊이 차이**입니다. [커뮤니티] three.js 포럼의 [Toon water shader](https://discourse.threejs.org/t/toon-water-shader-with-depth-based-fog-and-intersection-foam/35978)는 깊이 텍스처의 차이로 물 안개 색과 교차 거품을 그리고, [커뮤니티] Alexander Ameyé의 [Stylized Water Shader](https://ameye.dev/notes/stylized-water-shader)는 같은 차이로 색·불투명도·굴절·거품을 정하고 얕은 물에서 깊은 물로 색을 섞습니다.

원리는 단순합니다. 물을 빼고 장면을 한 번 그려 깊이를 텍스처에 담습니다. 물을 그릴 때 같은 화면 위치의 장면 깊이와 물 표면의 깊이를 뺍니다. 차이가 0에 가까우면 물가이므로 거품을 칠하고, 차이가 크면 깊은 색을 칠합니다. 툰 룩을 위해 이 차이를 세 단계로 끊습니다. 여기서 차이는 수직 깊이가 아니라 **카메라 방향(뷰 z)의 거리 차이**라서, 보는 각도와 물가 경사에 따라 거품 폭이 달라집니다(카메라 쪽 물가는 좁고 건너편 물가는 넓어집니다). 진짜 수직 깊이가 필요하면 깊이 값으로 장면의 월드 위치를 복원해 물 표면 높이와 비교합니다.

<figure class="post-figure">
<svg role="img" aria-label="툰 물의 물가 단면도. 커뮤니티 기법이며 원신 물 셰이더의 공식 자료는 찾지 못했다. 왼쪽 위 카메라에서 광선 두 개가 물 표면을 지나 바닥 지형에 닿는다. A는 물가 쪽 광선으로, 표면과 바닥 사이가 짧아 차이가 작고 거품이 된다. B는 가운데 광선으로, 표면과 바닥 사이가 길어 차이가 크고 깊은 색이 된다. 차이는 수직 깊이가 아니라 카메라 방향(뷰 z)의 거리 차이다. 아래 막대는 차이 값을 0부터 uDepthMax까지 놓고 얕음, 중간, 깊음 세 구간으로 나누며, 맨 앞 uFoamWidth 안쪽은 거품 띠로 덮는다. 주석: 깊이는 물을 숨기고 먼저 그린 장면에서 읽는다. 패스 1은 물을 숨기고 깊이 텍스처에 그리고, 패스 2에서 물을 그린다." viewBox="0 0 320 498" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>툰 물 — 깊이 차이로 거품·얕음·중간·깊음을 정하는 물가 단면</title>
  <defs>
    <clipPath id="m8-water-panel">
      <rect x="12" y="64" width="296" height="196" rx="4"/>
    </clipPath>
    <pattern id="m8-water-foam" width="6" height="6" patternUnits="userSpaceOnUse">
      <path d="M0,6 L6,0" stroke="currentColor" stroke-width="1" stroke-opacity="0.7"/>
    </pattern>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">물가 단면 · 깊이 차이로 칠하기</text>
  <rect x="12" y="34" width="296" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="160" y="49" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">[커뮤니티] 깊이 차이 기법 · 원신 물 공식 자료 없음</text>
  <rect x="12" y="64" width="296" height="196" rx="4" fill="var(--bg-light)"/>
  <g clip-path="url(#m8-water-panel)">
    <path d="M84,166 L308,166 L290,196 L250,234 L200,238 L150,222 L110,188 Z" fill="currentColor" fill-opacity="0.12"/>
    <path d="M12,148 L60,158 L84,166 L110,188 L150,222 L200,238 L250,234 L290,196 L308,166 L308,260 L12,260 Z" fill="currentColor" fill-opacity="0.3" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
    <line x1="84" y1="166" x2="308" y2="166" stroke="currentColor" stroke-width="2"/>
    <rect x="84" y="162" width="18" height="8" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
    <rect x="84" y="162" width="18" height="8" fill="url(#m8-water-foam)"/>
    <!-- rays: dashed above water, thick inside water (the measured difference) -->
    <g stroke="currentColor" stroke-width="1.4" stroke-dasharray="4 3">
      <line x1="36" y1="90" x2="92" y2="166"/>
      <line x1="36" y1="90" x2="170" y2="166"/>
    </g>
    <g stroke="var(--accent-color)" stroke-width="3.2" stroke-linecap="round">
      <line x1="92" y1="166" x2="105" y2="184"/>
      <line x1="170" y1="166" x2="265" y2="220"/>
    </g>
    <g fill="currentColor"><circle cx="105" cy="184" r="2.6"/><circle cx="265" cy="220" r="2.6"/></g>
  </g>
  <rect x="12" y="64" width="296" height="196" rx="4" fill="none" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <rect x="16" y="76" width="22" height="15" rx="2" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
  <circle cx="27" cy="83.5" r="4" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <path d="M38,80 L44,77 L44,90 L38,87 Z" fill="currentColor"/>
  <g font-size="11" font-weight="700" fill="currentColor">
    <text x="52" y="86">카메라</text>
    <text x="304" y="160" text-anchor="end">물 표면</text>
    <text x="304" y="252" text-anchor="end">바닥 (지형)</text>
  </g>
  <g font-size="11" font-weight="700" text-anchor="middle" fill="currentColor">
    <circle cx="86" cy="198" r="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.8"/>
    <text x="86" y="202">A</text>
    <circle cx="224" cy="214" r="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.8"/>
    <text x="224" y="218">B</text>
  </g>
  <!-- legend rows -->
  <g font-size="11" font-weight="700" text-anchor="middle" fill="currentColor">
    <circle cx="22" cy="284" r="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.8"/>
    <text x="22" y="288">A</text>
    <circle cx="22" cy="308" r="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.8"/>
    <text x="22" y="312">B</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="36" y="288">물가 쪽 광선 · 차이 작음 → <tspan font-weight="700">거품</tspan></text>
    <text x="36" y="312">가운데 광선 · 차이 큼 → <tspan font-weight="700">깊은 색</tspan></text>
    <text x="36" y="332" fill="var(--text-light)">수직 깊이가 아니라 카메라 방향(뷰 z)의 거리 차이</text>
  </g>
  <!-- difference bar -->
  <text x="12" y="362" font-size="12" font-weight="700" fill="currentColor">차이 값 → 색 구간</text>
  <g stroke="none">
    <rect x="12" y="372" width="99" height="26" fill="currentColor" fill-opacity="0.12"/>
    <rect x="111" y="372" width="98" height="26" fill="currentColor" fill-opacity="0.32"/>
    <rect x="209" y="372" width="99" height="26" fill="currentColor" fill-opacity="0.56"/>
    <rect x="12" y="372" width="30" height="26" fill="var(--bg-panel)"/>
    <rect x="12" y="372" width="30" height="26" fill="url(#m8-water-foam)"/>
  </g>
  <rect x="12" y="372" width="296" height="26" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <line x1="42" y1="398" x2="42" y2="404"/><line x1="111" y1="398" x2="111" y2="404"/><line x1="209" y1="398" x2="209" y2="404"/>
  </g>
  <g font-size="11" font-weight="700" text-anchor="middle" fill="currentColor">
    <text x="27" y="414">거품</text>
    <text x="76" y="414">얕음</text>
    <text x="160" y="414">중간</text>
    <text x="258" y="414">깊음</text>
  </g>
  <g font-size="11" fill="var(--text-light)">
    <text x="12" y="432">0 · 거품 = uFoamWidth 안쪽</text>
    <text x="308" y="432" text-anchor="end">uDepthMax →</text>
  </g>
  <rect x="12" y="444" width="296" height="44" rx="4" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4 3"/>
  <text x="160" y="462" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">깊이는 물을 숨기고 먼저 그린 장면에서 읽는다</text>
  <text x="160" y="479" text-anchor="middle" font-size="11" fill="currentColor">패스 1: 물 숨김 → 깊이 텍스처 · 패스 2: 물 그리기</text>
</svg>
<figcaption>[커뮤니티] 기법을 따른 이 커리큘럼의 구현이다. 물가에서는 표면과 바닥 사이 거리가 짧아 거품이, 가운데서는 길어 깊은 색이 칠해지고, 그 차이를 세 구간으로 끊는다.</figcaption>
</figure>

```mermaid
flowchart TD
    m8A["레퍼런스 사진"] --> m8B["해체 메모<br/>남길 원칙 · 버릴 것"]
    m8B --> m8C["Blender 지형 메시<br/>M7 길 평탄화 · 고원 랜드마크"]
    m8B --> m8D["바위·절벽 모듈"]
    m8C --> m8E["glTF terrain.glb<br/>COLOR_0 R = 풀 마스크"]
    m8D --> m8E
    m8E --> m8F["three.js 지형 셰이더<br/>높이·경사·마스크 → 기본색"]
    m8F --> m8G["색조 함수 tintFn<br/>→ 3단 램프"]
    m8G --> m8H["깊이 프리패스 + 툰 물"]
    m8H --> m8I["M9 식생<br/>같은 방식의 밀도 속성으로 풀 흩뿌리기"]
```

## 실습 1: Blender로 지형 메시와 바위 모듈

1. M7의 동선도에서 길의 꺾이는 점과 랜드마크 위치를 미터 단위로 옮겨 적습니다. 아래 스크립트는 120m 정사각형 지역에 시작점(-50, -50)부터 랜드마크(30, 25)까지 길을 둡니다. 크기는 이 커리큘럼의 출발 가설이고, 캐릭터 키를 기준으로 M7에서 정한 치수표에 맞게 바꿉니다.
2. 아래 스크립트를 `m8_terrain.py`로 저장하고 배경 모드로 실행합니다. 열린 파일을 지우고 새로 만들므로 빈 파일에서 돌립니다.

```bash
blender --factory-startup -b --python m8_terrain.py -- ./out
```

{: start="3"}
3. 스크립트의 앞부분은 지형입니다. 128×128 격자에 프랙털 노이즈와 언덕을 더하고, 길 위에서는 노이즈를 빼서 평평하게, 랜드마크 주변은 고원으로 만듭니다. 그다음 정점 노멀의 z 성분으로 경사를 구해 `TerrainMask` 색 속성에 담습니다. R은 풀 마스크, G는 길, B는 경사입니다.

```python
import bpy
import json
import math
import os
import random
import sys
from mathutils import Vector, noise

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
OUT_DIR = argv[0] if argv else bpy.path.abspath("//")

SIZE = 120.0
RES = 128
HILL_HEIGHT = 14.0
LANDMARK = Vector((30.0, 25.0))
PATH = [Vector((-50.0, -50.0)), Vector((-10.0, -20.0)), Vector((-25.0, 10.0)), LANDMARK]
PATH_HALF_WIDTH = 2.5


def smoothstep(e0, e1, x):
    t = max(0.0, min(1.0, (x - e0) / (e1 - e0)))
    return t * t * (3.0 - 2.0 * t)


def dist_to_path(p):
    best = 1e9
    for a, b in zip(PATH, PATH[1:]):
        ab = b - a
        t = max(0.0, min(1.0, (p - a).dot(ab) / ab.length_squared))
        best = min(best, (p - (a + ab * t)).length)
    return best


def base_height(p):
    hill = HILL_HEIGHT * math.exp(-((p - LANDMARK).length_squared) / (2.0 * 22.0 ** 2))
    ridge = 6.0 * smoothstep(35.0, 60.0, p.x + 0.4 * p.y)
    return hill + ridge


def height(p):
    detail = noise.fractal(Vector((p.x * 0.03, p.y * 0.03, 0.0)), 1.0, 2.0, 5)
    h_full = base_height(p) + 2.2 * detail
    on_path = 1.0 - smoothstep(PATH_HALF_WIDTH, PATH_HALF_WIDTH * 2.5, dist_to_path(p))
    plateau = 1.0 - smoothstep(4.0, 8.0, (p - LANDMARK).length)
    h = h_full * (1.0 - on_path) + base_height(p) * on_path
    return h * (1.0 - plateau) + base_height(LANDMARK) * plateau, on_path


def build_terrain():
    verts, faces, path_mask = [], [], []
    step = SIZE / RES
    for j in range(RES + 1):
        for i in range(RES + 1):
            p = Vector((-SIZE / 2 + i * step, -SIZE / 2 + j * step))
            h, on_path = height(p)
            verts.append((p.x, p.y, h))
            path_mask.append(on_path)
    for j in range(RES):
        for i in range(RES):
            a = j * (RES + 1) + i
            faces.append((a, a + 1, a + RES + 2, a + RES + 1))
    mesh = bpy.data.meshes.new("Terrain")
    mesh.from_pydata(verts, [], faces)
    mesh.update()
    mesh.shade_smooth()

    attr = mesh.color_attributes.new("TerrainMask", "FLOAT_COLOR", "POINT")
    for v, on_path in zip(mesh.vertices, path_mask):
        slope = 1.0 - v.normal.z
        grass = (1.0 - smoothstep(0.12, 0.30, slope)) * (1.0 - on_path)
        attr.data[v.index].color = (grass, on_path, slope, 1.0)
    mesh.color_attributes.active_color = attr

    obj = bpy.data.objects.new("Terrain", mesh)
    bpy.context.scene.collection.objects.link(obj)
    return obj
```

{: start="4"}
4. 뒷부분은 바위 키트입니다. 같은 함수에 씨앗과 비율만 달리해 둥근 바위, 납작 바위, 첨탑 바위, 절벽 판 네 개를 `RockKit` 컬렉션에 만듭니다. 바닥은 평면으로 잘라 지형에 놓기 쉽게 하고, 원점은 바닥 중앙에 둡니다.

```python
def facet_rock(name, seed, scale, n_planes):
    rng = random.Random(seed)
    bpy.ops.mesh.primitive_ico_sphere_add(subdivisions=3, radius=1.0)
    obj = bpy.context.active_object
    obj.name = name
    mesh = obj.data
    mesh.name = name
    offset = Vector((rng.random() * 10, rng.random() * 10, rng.random() * 10))
    for v in mesh.vertices:
        v.co *= 1.0 + 0.25 * noise.noise(v.co * 1.3 + offset)
    planes = []
    for _ in range(n_planes):
        n = Vector((rng.uniform(-1, 1), rng.uniform(-1, 1), rng.uniform(-0.3, 1))).normalized()
        planes.append((n, rng.uniform(0.55, 0.85)))
    planes.append((Vector((0, 0, -1)), 0.35))
    for v in mesh.vertices:
        for n, d in planes:
            over = v.co.dot(n) - d
            if over > 0.0:
                v.co -= n * over
    for v in mesh.vertices:
        v.co = Vector((v.co.x * scale[0], v.co.y * scale[1], (v.co.z + 0.35) * scale[2]))
    mesh.update()
    for poly in mesh.polygons:
        poly.use_smooth = False
    return obj


def build_rock_kit():
    kit = bpy.data.collections.new("RockKit")
    bpy.context.scene.collection.children.link(kit)
    specs = [
        ("Rock_Boulder", 1, (1.2, 1.0, 0.9), 6),
        ("Rock_Flat", 2, (1.6, 1.3, 0.45), 5),
        ("Rock_Spire", 3, (0.8, 0.7, 2.4), 7),
        ("Cliff_Slab", 4, (3.0, 1.0, 3.2), 8),
    ]
    rocks = []
    for k, (name, seed, scale, n_planes) in enumerate(specs):
        obj = facet_rock(name, seed, scale, n_planes)
        for c in obj.users_collection:
            c.objects.unlink(obj)
        kit.objects.link(obj)
        obj.location = (-SIZE / 2 - 10.0, k * 8.0, 0.0)
        rocks.append(obj)
    return rocks
```

{: start="5"}
5. 마지막 부분은 저장과 glTF 내보내기입니다. `export_vertex_color="ACTIVE"`를 줘야 활성 색 속성이 `COLOR_0`로 나갑니다. 이 옵션 이름은 Blender 5.3에서 확인했습니다.

```python
def tri_count(obj):
    return sum(len(p.vertices) - 2 for p in obj.data.polygons)


def main():
    for o in list(bpy.data.objects):
        bpy.data.objects.remove(o, do_unlink=True)
    terrain = build_terrain()
    rocks = build_rock_kit()

    zs = [v.co.z for v in terrain.data.vertices]
    os.makedirs(OUT_DIR, exist_ok=True)
    bpy.ops.wm.save_as_mainfile(filepath=os.path.join(OUT_DIR, "m8_terrain.blend"))
    bpy.ops.export_scene.gltf(filepath=os.path.join(OUT_DIR, "terrain.glb"), export_format="GLB",
                              export_vertex_color="ACTIVE")
    print("M8_STATS", json.dumps({
        "terrain_tris": tri_count(terrain),
        "height_range": [round(min(zs), 2), round(max(zs), 2)],
        "rocks": {r.name: tri_count(r) for r in rocks},
    }))


main()
```

{: start="6"}
6. 출력의 `M8_STATS` 줄을 확인합니다. 이 커리큘럼의 검증 실행(Blender 5.3, 배경 모드)에서는 지형 32,768 삼각형, 높이 -1.6~15.9m, 바위 모듈마다 320 삼각형이 나왔고, glb의 `Terrain`에 `COLOR_0`가 들어 있었습니다.
7. 파일을 열어 해체 메모와 나란히 놓고 고칩니다. 스카이라인이 메모의 원칙을 따르는지, 길에서 랜드마크가 보이는지(M7의 시야선) 확인합니다. 절벽 판은 회전·크기·반전을 바꿔 세 번 이상 배치하고, 반복이 눈에 띄면 모듈을 늘리기 전에 회전부터 바꿉니다.

스크립트는 노이즈와 평면 깎기로 출발점만 만듭니다. 실루엣 다듬기는 손으로 합니다. Sculpt 모드에서 큰 덩어리를 먼저 옮기고, 잔주름은 마지막에 넣습니다([커뮤니티] Blue Green Rock의 순서). 노이즈 지형을 모디파이어로 만들고 싶다면 Displace 모디파이어에 Clouds 텍스처를 거는 방법도 있습니다([비HoYo 공식] [Displace 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/deform/displace.html)). 스크립트는 같은 일을 [`mathutils.noise`](https://docs.blender.org/api/current/mathutils.noise.html)로 직접 합니다.

## 실습 2: three.js 지형 셰이더와 툰 물

WebGLRenderer, three.js r160 이상 기준입니다. 이 커리큘럼은 r187에서 다시 실행해 호환을 확인했습니다. 출발점으로 three.js 공식 [지형 예제](https://threejs.org/examples/webgl_geometry_terrain.html)를 먼저 돌려 보면 좋습니다([비HoYo 공식]). 예제는 `ImprovedNoise`로 높이를 만들고 텍스처를 구워 입힙니다. 아래 코드는 텍스처 대신 셰이더에서 색을 고릅니다.

1. 장면과 지형 기하를 만듭니다. `PlaneGeometry`의 정점 높이를 바꾼 뒤 `computeVertexNormals()`를 부릅니다([비HoYo 공식] [BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html)). 이 한 줄이 없으면 노멀은 평면의 위 방향 그대로라서, 조명과 경사 판정이 모두 평지처럼 나옵니다. 풀 마스크는 경사·노이즈 패치·물가 높이로 만들어 `aGrass` 속성에 넣습니다. 좌표는 Blender 스크립트와 맞췄습니다. Blender의 (x, y)는 glTF로 넘어오면 three.js의 (x, -z)가 되므로 랜드마크 (30, 25)는 (30, -25)입니다.

```js
import * as THREE from 'three';
import { ImprovedNoise } from 'three/addons/math/ImprovedNoise.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xbfdcf0);
scene.fog = new THREE.Fog(0xbfdcf0, 80, 240);
const camera = new THREE.PerspectiveCamera(55, innerWidth / innerHeight, 0.5, 400);
camera.position.set(-70, 35, 60);
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 4, 0);
controls.update();

const sun = new THREE.DirectionalLight(0xfff1dc, 2.4);
sun.position.set(40, 60, 20);
scene.add(sun, new THREE.HemisphereLight(0xcfe6ff, 0x5a6b3a, 1.0));

function makeGradientMap(levels) {
  const tex = new THREE.DataTexture(new Uint8Array(levels), levels.length, 1, THREE.RedFormat);
  tex.minFilter = tex.magFilter = THREE.NearestFilter;
  tex.colorSpace = THREE.NoColorSpace;
  tex.generateMipmaps = false;
  tex.needsUpdate = true;
  return tex;
}

const SIZE = 120, RES = 128;
const LANDMARK = new THREE.Vector2(30, -25);
const POND = new THREE.Vector2(-22, 18);
const WATER_Y = 0.6;
const perlin = new ImprovedNoise();

function heightAt(x, z) {
  const dl = Math.hypot(x - LANDMARK.x, z - LANDMARK.y);
  const dp = Math.hypot(x - POND.x, z - POND.y);
  const hill = 10 * Math.exp(-(dl * dl) / (2 * 22 * 22));
  const cliff = 6 * THREE.MathUtils.smoothstep(-dl, -17, -13);
  const bowl = -4 * Math.exp(-(dp * dp) / (2 * 7 * 7));
  const detail = 2.2 * perlin.noise(x * 0.03, 0.5, z * 0.03) + 0.6 * perlin.noise(x * 0.12, 1.5, z * 0.12);
  return 1.5 + hill + cliff + bowl + detail;
}

const geo = new THREE.PlaneGeometry(SIZE, SIZE, RES, RES);
geo.rotateX(-Math.PI / 2);
const pos = geo.attributes.position;
for (let i = 0; i < pos.count; i++) pos.setY(i, heightAt(pos.getX(i), pos.getZ(i)));
geo.computeVertexNormals();

const nrm = geo.attributes.normal;
const grass = new Float32Array(pos.count);
for (let i = 0; i < pos.count; i++) {
  const x = pos.getX(i), y = pos.getY(i), z = pos.getZ(i);
  const slope = 1 - nrm.getY(i);
  const patch = perlin.noise(x * 0.05, 7.3, z * 0.05) * 0.5 + 0.5;
  grass[i] = (1 - THREE.MathUtils.smoothstep(slope, 0.12, 0.3))
    * THREE.MathUtils.smoothstep(patch, 0.3, 0.5)
    * THREE.MathUtils.smoothstep(y, WATER_Y + 0.2, WATER_Y + 1.0);
}
geo.setAttribute('aGrass', new THREE.BufferAttribute(grass, 1));
```

{: start="2"}
2. 지형 재질은 `MeshToonMaterial`에 `onBeforeCompile`로 코드를 끼워 넣습니다([비HoYo 공식] [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)). M5 기본 단계와 같은 3단 gradientMap([80, 170, 255])을 쓰므로 M5의 기본 툰 재질과 땅이 같은 단계로 끊깁니다. `makeGradientMap`는 M5의 `makeGradientMap`과 같은 내용입니다. 정점 셰이더는 월드 위치와 월드 노멀을 넘기고, 조각 셰이더는 `color_fragment` 뒤에서 흙→풀→바위→높은 곳 순서로 기본색을 섞은 뒤 `tintFn`을 적용합니다. `t` 키로 색조 함수를 켜고 끕니다.

```js
const terrainUniforms = {
  uTintOn: { value: 1 },
  uHueRange: { value: 0.35 },
  uValRange: { value: 0.18 },
  uTopLine: { value: 12.0 },
};

const terrainMat = new THREE.MeshToonMaterial({ gradientMap: makeGradientMap([80, 170, 255]) });
terrainMat.onBeforeCompile = (shader) => {
  Object.assign(shader.uniforms, terrainUniforms);
  shader.vertexShader = shader.vertexShader
    .replace('#include <common>', `#include <common>
attribute float aGrass;
varying float vGrass;
varying vec3 vWPos;
varying vec3 vWNormal;`)
    .replace('#include <begin_vertex>', `#include <begin_vertex>
vGrass = aGrass;
vWPos = (modelMatrix * vec4(transformed, 1.0)).xyz;
vWNormal = normalize(mat3(modelMatrix) * objectNormal);`);
  shader.fragmentShader = shader.fragmentShader
    .replace('#include <common>', `#include <common>
uniform float uTintOn, uHueRange, uValRange, uTopLine;
varying float vGrass;
varying vec3 vWPos;
varying vec3 vWNormal;
float hash12(vec2 p) {
  vec3 p3 = fract(vec3(p.xyx) * 0.1031);
  p3 += dot(p3, p3.yzx + 33.33);
  return fract((p3.x + p3.y) * p3.z);
}
float vnoise(vec2 p) {
  vec2 i = floor(p), f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f);
  return mix(mix(hash12(i), hash12(i + vec2(1.0, 0.0)), u.x),
             mix(hash12(i + vec2(0.0, 1.0)), hash12(i + vec2(1.0, 1.0)), u.x), u.y);
}
vec3 hueRotate(vec3 c, float a) {
  const vec3 k = vec3(0.57735);
  float ca = cos(a);
  return c * ca + cross(k, c) * sin(a) + k * dot(k, c) * (1.0 - ca);
}
vec3 tintFn(vec3 c, float n) {
  return hueRotate(c, (n - 0.5) * uHueRange) * (1.0 + (n - 0.5) * 2.0 * uValRange);
}`)
    .replace('#include <color_fragment>', `#include <color_fragment>
float slope = 1.0 - clamp(normalize(vWNormal).y, 0.0, 1.0);
float detail = vnoise(vWPos.xz * 0.35);
vec3 grassC = vec3(0.36, 0.62, 0.24);
vec3 dirtC  = vec3(0.66, 0.54, 0.36);
vec3 rockC  = vec3(0.52, 0.52, 0.56);
vec3 topC   = vec3(0.78, 0.76, 0.52);
vec3 col = mix(dirtC, grassC, smoothstep(0.35, 0.65, vGrass + (detail - 0.5) * 0.3));
col = mix(col, rockC, smoothstep(0.28, 0.42, slope));
col = mix(col, topC, smoothstep(uTopLine, uTopLine + 1.5, vWPos.y + detail * 1.5) * (1.0 - smoothstep(0.3, 0.5, slope)));
col = mix(col, tintFn(col, vnoise(vWPos.xz * 0.02)), uTintOn);
diffuseColor.rgb *= col;`);
};

const terrain = new THREE.Mesh(geo, terrainMat);
scene.add(terrain);

addEventListener('keydown', (e) => {
  if (e.key === 't') terrainUniforms.uTintOn.value = 1 - terrainUniforms.uTintOn.value;
});
```

{: start="3"}
3. 물은 두 번 그리기로 만듭니다. 먼저 물을 숨기고 `DepthTexture`를 붙인 렌더 타깃에 장면을 그립니다([비HoYo 공식] [DepthTexture](https://threejs.org/docs/pages/DepthTexture.html), [WebGLRenderTarget](https://threejs.org/docs/pages/WebGLRenderTarget.html), [depth texture 예제](https://threejs.org/examples/webgl_depth_texture.html)). 이 패스는 깊이만 필요하므로 `scene.overrideMaterial`에 색을 쓰지 않는 재질을 걸어 조각 셰이더 비용을 줄입니다. 그다음 물을 보이게 하고 화면에 그립니다. 물 셰이더는 `perspectiveDepthToViewZ`로 깊이 텍스처 값을 뷰 공간 z로 바꾼 뒤 물 표면의 z와 뺍니다. `ShaderMaterial`은 색 공간 변환을 직접 넣어야 하므로 끝에 `colorspace_fragment`를 포함합니다. 이 줄이 없으면 물이 실제보다 어둡게 나옵니다. 안개도 저절로 붙지 않으므로 `fog: true`와 안개 유니폼, `fog_*` 조각을 넣어 지형과 같은 `scene.fog`를 받게 합니다.

```js
const size = renderer.getDrawingBufferSize(new THREE.Vector2());
const depthTarget = new THREE.WebGLRenderTarget(size.x, size.y);
depthTarget.depthTexture = new THREE.DepthTexture(size.x, size.y);
const depthOnly = new THREE.MeshBasicMaterial({ colorWrite: false });

const waterMat = new THREE.ShaderMaterial({
  transparent: true,
  fog: true,
  uniforms: {
    ...THREE.UniformsUtils.clone(THREE.UniformsLib.fog),
    tDepth: { value: depthTarget.depthTexture },
    uResolution: { value: size.clone() },
    cameraNear: { value: camera.near },
    cameraFar: { value: camera.far },
    uShallow: { value: new THREE.Color(0x7fd6d0) }, uDeep: { value: new THREE.Color(0x2b6f9a) },
    uFoam: { value: new THREE.Color(0xffffff) },
    uDepthMax: { value: 3.0 }, uFoamWidth: { value: 0.35 }, uTime: { value: 0 },
  },
  vertexShader: `
#include <fog_pars_vertex>
varying float vViewZ;
varying vec2 vWorldXZ;
void main() {
  vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
  vViewZ = mvPosition.z;
  vWorldXZ = (modelMatrix * vec4(position, 1.0)).xz;
  gl_Position = projectionMatrix * mvPosition;
  #include <fog_vertex>
}`,
  fragmentShader: `
#include <packing>
#include <fog_pars_fragment>
uniform sampler2D tDepth;
uniform vec2 uResolution;
uniform float cameraNear, cameraFar, uDepthMax, uFoamWidth, uTime;
uniform vec3 uShallow, uDeep, uFoam;
varying float vViewZ;
varying vec2 vWorldXZ;
void main() {
  vec2 uv = gl_FragCoord.xy / uResolution;
  float sceneZ = perspectiveDepthToViewZ(texture2D(tDepth, uv).x, cameraNear, cameraFar);
  float depth = vViewZ - sceneZ;
  float t = floor(clamp(depth / uDepthMax, 0.0, 0.999) * 3.0) / 2.0;
  vec3 col = mix(uShallow, uDeep, t);
  float wobble = 0.75 + 0.25 * sin(uTime * 2.0 + vWorldXZ.x * 0.8 + vWorldXZ.y * 0.6);
  float foam = 1.0 - step(uFoamWidth * wobble, depth);
  col = mix(col, uFoam, foam);
  gl_FragColor = vec4(col, max(mix(0.6, 0.9, t), foam));
  #include <colorspace_fragment>
  #include <fog_fragment>
}`,
});

const water = new THREE.Mesh(new THREE.CircleGeometry(12, 48), waterMat);
water.rotation.x = -Math.PI / 2;
water.position.set(POND.x, WATER_Y, POND.y);
scene.add(water);

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  renderer.getDrawingBufferSize(size);
  depthTarget.setSize(size.x, size.y);
  waterMat.uniforms.uResolution.value.copy(size);
});

renderer.setAnimationLoop((ms) => {
  water.visible = false;
  scene.overrideMaterial = depthOnly;
  renderer.setRenderTarget(depthTarget);
  renderer.render(scene, camera);
  scene.overrideMaterial = null;
  renderer.setRenderTarget(null);
  water.visible = true;
  waterMat.uniforms.uTime.value = ms / 1000;
  renderer.render(scene, camera);
});
```

{: start="4"}
4. 색조 함수 비교를 남깁니다. 같은 카메라에서 `t`를 눌러 켠 화면과 끈 화면을 캡처합니다. 끈 화면은 풀색이 한 장의 천처럼 고르고, 켠 화면은 언덕마다 노란 쪽과 차가운 쪽으로 기운 풀이 섞입니다. 텍스처와 레이어 수는 두 화면에서 같습니다.
5. 노멀 재계산 비교도 남깁니다. `geo.computeVertexNormals();` 줄을 주석 처리하면 언덕이 납작하게 칠해지고 절벽의 바위색이 사라집니다. 경사가 노멀에서 나오기 때문입니다.
6. Blender에서 만든 지형으로 바꾸려면 glb를 불러와 `COLOR_0`의 R 채널을 `aGrass`로 옮깁니다. glTF에는 이미 노멀이 들어 있으므로 재계산은 필요 없습니다. 아래 앞부분은 이 커리큘럼의 검증에서 실행해 `Terrain`의 16,641개 정점에서 마스크를 읽은 코드이고, 마지막 두 줄은 위의 `terrainMat`과 `scene`에 연결하는 부분입니다.

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('terrain.glb');
const terrainFromBlender = gltf.scene.getObjectByName('Terrain');
const color = terrainFromBlender.geometry.getAttribute('color');
const mask = new Float32Array(color.count);
for (let i = 0; i < color.count; i++) mask[i] = color.getX(i);
terrainFromBlender.geometry.setAttribute('aGrass', new THREE.BufferAttribute(mask, 1));
terrainFromBlender.material = terrainMat;
scene.add(gltf.scene);
```

물 프리패스는 장면을 한 번 더 그리는 비용입니다. 휴대폰에서 얼마인지는 M12에서 같은 경로를 걸으며 잽니다. 연못이 화면에 없을 때 프리패스를 건너뛰는 최적화도 그때 측정과 함께 넣습니다. M13처럼 장면에 M9의 바람 풀이나 빌보드 나무가 함께 있으면, `overrideMaterial`은 `onBeforeCompile`로 넣은 정점 변형을 버리므로 깊이가 실제 모양과 어긋납니다. 그때는 `overrideMaterial` 대신 물체마다 같은 변형을 넣은 깊이 재질로 바꿔 그리거나, 레이어 마스크로 그 물체를 깊이 패스에서 뺍니다.

## 산출물과 완료 기준

- Blender: M7 그레이박스를 대체하는 지형 메시(`m8_terrain.blend`), 바위·절벽 모듈 3~5개, 레퍼런스 해체 메모 한 장.
- three.js: 높이·경사·풀 마스크로 색을 고르는 지형 셰이더, 색조 함수 켬/끔 비교 캡처 두 장, 깊이 기반 툰 물 연못 하나.

- [ ] **레퍼런스 해체**: 실제 지형 사진에서 형태 원칙만 추출한 메모
- [ ] **지형과 바위 모듈**: 지형 메시, 재사용 가능한 절벽·바위
- [ ] **지형 셰이더와 물가**: 레이어를 늘리지 않고 색조 함수로 색 변화, 깊이 기반 툰 물

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 지형 색은 셰이더 안에 하드코딩한 월드 좌표 사각형으로 나뉘어 있었고 레벨마다 다른 축척을 쓰고 있었습니다. 그래서 레벨을 하나의 지형으로 합칠 수 없었습니다. 영역 구분은 좌표 상수가 아니라 칠할 수 있는 데이터(색 속성이나 마스크 텍스처)에 담고, 미터 단위 축척은 첫 지형을 만들기 전에 정해 두면 이 문제를 피할 수 있습니다.

## 정리

- 원신 공식 자료는 지형을 월드의 기반으로 보고, 현실 레퍼런스를 고쳐 쓰지 않고 해체해서 다시 만든다고 말합니다. 해체 메모의 "버릴 것" 칸이 그 원칙을 작업으로 바꿉니다.
- 지형 셰이더의 공식 근거는 보도 하나입니다. 레이어는 최대 8개였고, 색조 함수로 레이어 없이 색 변화를 얻었습니다. 수식은 공개되지 않았으므로 이 모듈의 `tintFn`은 원칙을 따른 구현입니다.
- 높이·경사·마스크 세 입력으로 기본색을 고르고, 낮은 주파수 노이즈 하나로 색조를 흔들면 텍스처 장수를 늘리지 않고 언덕마다 다른 색이 나옵니다.
- 정점을 옮기면 노멀을 다시 계산합니다. 경사 판정과 조명이 모두 노멀에서 나옵니다.
- 툰 물은 물을 숨긴 깊이 프리패스와 깊이 차이 세 단계로 만듭니다. 원신의 물 셰이더에 대한 공식 자료는 찾지 못했습니다.

### 다음 학습 (Next Learning)

- 이전: [M7 월드·레벨 디자인, 레이아웃과 랜드마크](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)
- 다음: [M9 스타일라이즈드 식생](/2026/11/21/hoyo-style-m9-foliage.html). 이 모듈의 풀 마스크와 같은 방식의 밀도 속성으로 풀을 흩뿌립니다.
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보는 [Stylized-Terrain-and-Landscape](/2026/11/21/hoyo-style-3d-overview-curriculum.html#후속-세부-커리큘럼-제안)(F9)와 [Blender-Python-Asset-Pipeline](/2026/11/21/hoyo-style-3d-overview-curriculum.html#후속-세부-커리큘럼-제안)(F14)입니다.

## 참고 자료

**[공식] 호요버스·miHoYo 자료**

- 원신 공식 Bilibili, [「从驻足到远行」张家界篇](https://www.bilibili.com/video/BV1B54y117Wn) (2020-09-30, 영상 설명문 기준)
- HoYoLAB 원신 공식, ["Travels Afar" Guilin Chapter](https://www.hoyolab.com/article/96306)
- HoYoverse 보도자료(Games Press), [Genshin Impact Game Art Exhibition](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta) (2023-08-04)
- Haoyu Cai, ['Genshin Impact': Crafting an Anime Style Open World](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an), GDC 2021
- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020 (Unity Japan 일본어판)

**[공식·보도]**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html) (2021-07-23). 지형 레이어와 색조 기능, 절벽·바위 텍스처 세 장
- Yahoo Gaming SEA, [Genshin Impact a 'completely fictional fantasy world'](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html) (2022-10-05)

**[커뮤니티]** (원신의 실제 구현이 아니라 원신풍을 노린 제3자 작업)

- Wu Jie, [Blue Green Rock](https://gamesartist.co.uk/blue-green-rock) (2023-07-06)
- Three.js Journey, [Stylized Nature Scene](https://threejs-journey.com/lessons/webgpu-tsl/stylized-nature-scene) (유료 강의, 무료 소개 부분 기준)
- 80.lv, [Learn How To Set Up Genshin Impact-style RVT Environment In UE5](https://80.lv/articles/learn-how-to-set-up-genshin-impact-style-rvt-environment-in-ue5) (2024-05-28)
- three.js 포럼, [Toon water shader with depth based fog and intersection foam](https://discourse.threejs.org/t/toon-water-shader-with-depth-based-fog-and-intersection-foam/35978) (2022-03-15)
- Alexander Ameyé, [Stylized Water Shader](https://ameye.dev/notes/stylized-water-shader) (2023-03)

**[비HoYo 공식] 도구 문서**

- three.js: [지형 예제](https://threejs.org/examples/webgl_geometry_terrain.html), [ImprovedNoise](https://threejs.org/docs/pages/ImprovedNoise.html), [BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html), [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [DepthTexture](https://threejs.org/docs/pages/DepthTexture.html), [WebGLRenderTarget](https://threejs.org/docs/pages/WebGLRenderTarget.html), [depth texture 예제](https://threejs.org/examples/webgl_depth_texture.html), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
- Blender: [Displace 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/deform/displace.html), [mathutils.noise](https://docs.blender.org/api/current/mathutils.noise.html), [glTF 내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

**찾지 못한 것.** 원신 지형 색조 함수의 수식과 8개 레이어의 구성, 절벽·지형 제작 과정을 다룬 공식 자료, 원신 물 셰이더의 공식 설명이나 역분석, 리월 잔도 설계를 다룬 공식 개발자 공지 본문(페이지가 비어 있어 읽지 못함).
