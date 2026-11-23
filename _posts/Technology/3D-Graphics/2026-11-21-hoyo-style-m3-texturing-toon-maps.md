---
layout: post
title: "HoYo-Style 3D M3: 텍스처와 툰 맵, 램프·라이트맵·SDF 얼굴 그림자"
date: 2026-11-21 00:04:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, texture, toon-shading, sdf]
published: true
excerpt: "툰 셰이딩의 그림 같은 부분은 셰이더가 읽는 데이터 텍스처에 있습니다. 라이트맵 채널 설계표를 정하고, 재질별 낮·밤 램프를 만들고, 직접 그린 9장의 마스크를 Python으로 SDF 얼굴 그림자 맵 한 장에 구운 뒤, three.js 채널 디버그 뷰로 저장된 값을 그대로 확인합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="M3 텍스처와 툰 맵. 펼쳐 놓은 텍스처 카드 네 장이 아래의 일반적인 캐릭터 얼굴 하나로 모인다. 첫째 카드는 음영 없이 평면 색으로 칠한 베이스 컬러로, 색이며 sRGB다. 둘째 카드는 R, G, B, A 네 줄로 쪼갠 라이트맵으로, 데이터이며 RGBA다. 셋째 카드는 가로 줄무늬의 램프로, 아래 네 줄이 낮 행이고 위 네 줄이 밤 행인 색 텍스처다. 넷째 카드는 코 옆을 지나는 등고선이 보이는 회색조 SDF 얼굴 맵이며, 점선 테두리와 커뮤니티 기법 표식이 붙어 있다. 얼굴은 왼쪽에서 빛을 받아 오른쪽에 깨끗한 그림자 경계가 있다. 맨 아래: M4 Blender와 M5 three.js가 이 네 장을 읽는다." viewBox="0 0 320 350" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M3 — 베이스 컬러·라이트맵·램프·SDF 얼굴 맵이 한 얼굴로</title>
  <defs>
    <marker id="m3-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <linearGradient id="m3-hdr-gh" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.04"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.75"/>
    </linearGradient>
    <linearGradient id="m3-hdr-ramp" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.72"/>
      <stop offset="0.45" stop-color="currentColor" stop-opacity="0.72"/>
      <stop offset="0.6" stop-color="currentColor" stop-opacity="0.1"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.04"/>
    </linearGradient>
    <linearGradient id="m3-hdr-sdf" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.05"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.7"/>
    </linearGradient>
    <clipPath id="m3-hdr-sdfclip">
      <ellipse cx="33" cy="42" rx="22" ry="30"/>
    </clipPath>
    <clipPath id="m3-hdr-faceclip">
      <ellipse cx="160" cy="266" rx="28" ry="34"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M3 · 텍스처와 툰 맵</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">셰이더는 텍스처에 그려 둔 결정을 읽는다</text>
  <!-- card 1: flat base color -->
  <g transform="translate(12,62) rotate(-4 33 42)">
    <rect width="66" height="84" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
    <ellipse cx="22" cy="26" rx="13" ry="16" fill="currentColor" fill-opacity="0.14" stroke="currentColor" stroke-opacity="0.5"/>
    <rect x="40" y="10" width="18" height="32" rx="4" fill="currentColor" fill-opacity="0.5"/>
    <rect x="8" y="50" width="24" height="26" rx="3" fill="var(--accent-color)" fill-opacity="0.55"/>
    <rect x="36" y="50" width="22" height="26" rx="3" fill="var(--secondary-color)" fill-opacity="0.55"/>
  </g>
  <!-- card 2: lightmap split into R G B A -->
  <g transform="translate(89,58) rotate(-1.5 33 42)">
    <rect width="66" height="84" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
    <g stroke="currentColor" stroke-opacity="0.35"><line x1="0" y1="21" x2="66" y2="21"/><line x1="0" y1="42" x2="66" y2="42"/><line x1="0" y1="63" x2="66" y2="63"/></g>
    <rect x="18" y="4" width="44" height="13" fill="url(#m3-hdr-gh)"/>
    <rect x="18" y="25" width="44" height="13" fill="currentColor" fill-opacity="0.3"/>
    <ellipse cx="32" cy="31.5" rx="8" ry="5" fill="currentColor" fill-opacity="0.7"/>
    <ellipse cx="52" cy="31.5" rx="6" ry="4" fill="var(--bg-panel)"/>
    <rect x="18" y="46" width="44" height="13" fill="currentColor" fill-opacity="0.7"/>
    <g fill="var(--bg-panel)"><rect x="24" y="49" width="6" height="7"/><rect x="40" y="50" width="10" height="5"/><rect x="54" y="48" width="5" height="9"/></g>
    <rect x="18" y="67" width="11" height="13" fill="currentColor" fill-opacity="0.125"/>
    <rect x="29" y="67" width="11" height="13" fill="currentColor" fill-opacity="0.375"/>
    <rect x="40" y="67" width="11" height="13" fill="currentColor" fill-opacity="0.625"/>
    <rect x="51" y="67" width="11" height="13" fill="currentColor" fill-opacity="0.875"/>
    <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
      <text x="9" y="15">R</text><text x="9" y="36">G</text><text x="9" y="57">B</text><text x="9" y="78">A</text>
    </g>
  </g>
  <!-- card 3: day / night ramp stripes -->
  <g transform="translate(166,58) rotate(1.5 33 42)">
    <rect width="66" height="84" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
    <g fill="url(#m3-hdr-ramp)">
      <rect x="6" y="6" width="54" height="8"/><rect x="6" y="15.5" width="54" height="8"/><rect x="6" y="25" width="54" height="8"/><rect x="6" y="34.5" width="54" height="8"/>
      <rect x="6" y="46" width="54" height="8"/><rect x="6" y="55.5" width="54" height="8"/><rect x="6" y="65" width="54" height="8"/><rect x="6" y="74.5" width="54" height="8"/>
    </g>
    <rect x="6" y="6" width="54" height="36.5" fill="currentColor" fill-opacity="0.2"/>
    <line x1="2" y1="44.3" x2="64" y2="44.3" stroke="currentColor" stroke-width="1.2"/>
  </g>
  <!-- card 4: SDF face map (community technique) -->
  <g transform="translate(243,62) rotate(4 33 42)">
    <rect width="66" height="84" rx="3" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
    <ellipse cx="33" cy="42" rx="22" ry="30" fill="url(#m3-hdr-sdf)"/>
    <g fill="none" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3 2" clip-path="url(#m3-hdr-sdfclip)">
      <path d="M44,10 Q38,30 42,42 Q37,52 44,74"/>
      <path d="M33,10 Q27,30 31,42 Q26,52 33,74"/>
      <path d="M22,10 Q16,30 20,42 Q15,52 22,74"/>
    </g>
    <ellipse cx="33" cy="42" rx="22" ry="30" fill="none" stroke="currentColor" stroke-width="1.4"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="45" y="164">베이스 컬러</text>
    <text x="122" y="164">라이트맵</text>
    <text x="199" y="164">램프</text>
    <text x="276" y="164">SDF 얼굴 맵</text>
  </g>
  <g font-size="11" fill="var(--text-light)" text-anchor="middle">
    <text x="45" y="179">색 · sRGB</text>
    <text x="122" y="179">데이터 · RGBA</text>
    <text x="199" y="179">색 · 낮·밤</text>
  </g>
  <rect x="239" y="169" width="74" height="17" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="276" y="181" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티 기법</text>
  <!-- converge into one face -->
  <g fill="none" stroke="currentColor" stroke-width="1.6">
    <path d="M45,188 Q70,236 124,250" marker-end="url(#m3-hdr-arrow)"/>
    <path d="M122,188 Q128,214 144,230" marker-end="url(#m3-hdr-arrow)"/>
    <path d="M199,188 Q192,214 176,230" marker-end="url(#m3-hdr-arrow)"/>
    <path d="M276,192 Q252,236 196,250" marker-end="url(#m3-hdr-arrow)"/>
  </g>
  <path d="M118,322 C120,308 138,302 160,302 C182,302 200,308 202,322 Z" fill="currentColor" fill-opacity="0.18" stroke="currentColor" stroke-width="1.6"/>
  <ellipse cx="160" cy="266" rx="28" ry="34" fill="var(--bg-panel)"/>
  <path d="M166,226 Q158,254 162,266 Q155,274 166,306 L196,306 L196,226 Z" fill="currentColor" fill-opacity="0.3" clip-path="url(#m3-hdr-faceclip)"/>
  <path d="M131,262 C129,240 142,230 160,230 C178,230 191,240 189,262 C182,250 172,246 160,247 C148,246 138,250 131,262 Z" fill="currentColor" fill-opacity="0.5" stroke="currentColor" stroke-width="1.6"/>
  <g stroke="currentColor" stroke-width="1.8" stroke-linecap="round"><line x1="148" y1="272" x2="153" y2="272"/><line x1="167" y1="272" x2="172" y2="272"/></g>
  <ellipse cx="160" cy="266" rx="28" ry="34" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <text x="160" y="342" text-anchor="middle" font-size="11" fill="var(--text-light)">M4 Blender · M5 three.js가 이 네 장을 읽는다</text>
</svg>
<figcaption>베이스 컬러·라이트맵·램프·SDF 얼굴 맵 네 장이 한 얼굴의 룩을 만든다. 점선 표식이 붙은 SDF 얼굴 맵은 커뮤니티 기법이다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M2 리깅과 표정](/2026/11/21/hoyo-style-m2-rigging-facial-expression.html) · 다음: [M4 Blender 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m4-toon-shading-outlines-blender.html)

## 이 모듈에서 할 일

툰 셰이딩에서 "그림 같다"는 인상은 대부분 셰이더 수식이 아니라 **텍스처에 그려 넣은 결정**에서 나옵니다. 그림자가 무슨 색인지, 어느 부위가 쉽게 그늘지는지, 얼굴 그림자 경계가 코 옆을 어떻게 지나는지를 사람이 정하고, 셰이더는 그것을 읽기만 합니다.

캐릭터 트랙(M1~M6b)에서 M3는 M4(Blender)와 M5(three.js)가 함께 읽을 **데이터**를 만드는 모듈입니다. 베이스 컬러, 라이트맵, 램프, SDF 얼굴 그림자 맵 네 장을 만들고, 각 채널에 무엇이 들었는지 표로 고정합니다. 커리큘럼의 어림 소요는 20시간입니다.

```mermaid
flowchart TB
    UV["의상 레이어별 UV<br/>Export UV Layout"]
    UV --> BC["베이스 컬러<br/>평면 색 · sRGB"]
    UV --> CH["채널별 회색조 그림 4장<br/>spec · shadow · specmask · matid"]
    UV --> MK["얼굴 마스크 9장<br/>0°~180° · 22.5° 간격"]
    CH --> PL[["pack_lightmap.py"]]
    PL --> LM["라이트맵 RGBA<br/>Non-Color · 최근접 필터"]
    MR[["make_ramp.py"]] --> RP["램프 256×8<br/>재질 4 × 낮·밤"]
    MK --> BS[["bake_face_sdf.py"]]
    BS --> SD["SDF 임계값 맵<br/>Non-Color"]
    BC --> OUT["Blender 색공간 설정<br/>+ three.js 채널 디버그 뷰"]
    RP --> OUT
    LM -->|"sRGB 변환 없음"| OUT
    SD -->|"sRGB 변환 없음"| OUT
```

## 학습 목표

1. 의상 레이어별로 UV를 펴고, 음영을 그려 넣지 않은 **평면적인 베이스 컬러**를 칠한다.
2. 라이트맵 네 채널의 뜻을 표로 정하고, 채널별 회색조 그림을 한 장의 RGBA로 묶는다.
3. 재질별 낮·밤 램프 행을 만들고, 재질 ID가 램프 행을 고르는 규칙을 설명한다.
4. 0~180도 9장의 얼굴 마스크를 Python으로 SDF 임계값 맵 한 장에 굽고, 결과를 수치로 검사한다.
5. 색 텍스처와 데이터 텍스처의 색공간·필터 설정 차이를 설명하고, three.js 디버그 뷰로 확인한다.

## 개념: 그림자 색은 램프에, 그림자 성향은 라이트맵에

공식 근거부터 봅니다. 붕괴3rd 발표는 확산광과 반사광용 램프를 따로 두는 **"Multi-Channel 2D Ramp"**를 소개합니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)). 원신 GDC 발표 리포트는 얼굴에 **전용 그림자 마스크와 동적 라이트맵**을 써서 어느 방향의 빛에도 얼굴 음영이 유지된다고 전합니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 두 자료 모두 텍스처의 구체적인 채널 형식은 밝히지 않습니다.

채널 형식은 커뮤니티 역분석의 몫입니다. 아래는 **추정**이며 공식 사양이 아닙니다.

- 원신 캐릭터 라이트맵(ILM)을 R = 반사광 세기, G = 그림자 가중치(정점 색 R과 곱함), B = 반사광 마스크, A = 램프 행을 고르는 재질 ID로 읽고, 그림자 램프를 낮용 5행과 밤용 5행으로 보는 분석이 있습니다([커뮤니티] [원신 캐릭터 렌더링 셰이더 분석 재현, Juejin 재게시](https://juejin.cn/post/7207631397094948920)). 글쓴이는 셰이더를 역분석한 것이 아니라 **시각 결과만 맞췄다**고 밝히고, B 채널은 완전히 해석하지 못했다고 적습니다. 글의 그림은 게임 텍스처이므로 분석 내용만 참고합니다.
- 다른 분석은 확산 그림자를 `smoothstep(0, 0.1, NdotL)`로 부드럽게 끊는다고 봅니다([커뮤니티] [Adrian Mendez 분석, Juejin 재게시](https://juejin.cn/post/7206577654933569596)).

같은 생각은 공개 도구에도 있습니다. Unity-Chan Toon Shader 2의 Shading Grade Map은 빛에 따라 그림자 세기를 바꾸는 맵이고([비HoYo 공식] [UTS2 README](https://github.com/unity3d-jp/UnityChanToonShaderVer2_Project/blob/master/README.md)), VRM MToon은 R 채널의 `shadingShiftTexture`로 그림자 경계를 밉니다([비HoYo 공식] [MToon 1.0 명세](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0)). 라이트맵 G 채널이 하는 일과 같은 종류입니다. 게임 텍스처를 뜯지 않고 이 맵들을 Substance 3D Designer로 직접 저작한 UE5 사례도 있습니다([커뮤니티] [80.lv, UE5 원신풍 셰이더 브레이크다운](https://80.lv/articles/breakdown-setting-up-a-genshin-impact-style-shader-in-unreal-engine-5)).

이 커리큘럼은 커뮤니티 추정의 배치를 출발점으로 삼되, 뜻은 **우리가 정합니다**. 아래 표가 이 시리즈의 라이트맵 계약입니다. M4와 M5의 셰이더는 이 표만 보고 씁니다.

| 채널 | 이 커리큘럼의 뜻 | 값의 규칙 | 커뮤니티가 원신에서 추정한 뜻 |
| --- | --- | --- | --- |
| R | 반사광 세기 | 0 = 반사 없음, 1 = 가장 강함 | 반사광 세기 |
| G | 그림자 성향(램프 좌표를 미는 양) | 0.5 = 중립, 0 = 늘 그늘, 1 = 늘 밝음 | 그림자 가중치 |
| B | 반사광 마스크 | 0 = 하이라이트 금지, 1 = 허용 | 반사광 마스크(해석 불완전) |
| A | 재질 ID → 램프 행 | ID `i`를 `(i + 0.5) / 4`로 저장. 8비트로 32, 96, 159, 223 | 램프 행을 고르는 재질 ID |

재질 ID를 0과 1이 아닌 칸 가운데 값으로 저장하는 이유는 두 가지입니다. 첫째, 셰이더가 `m = min(3, floor(a * 4))`로 읽을 때 반올림 오차가 칸 경계를 넘지 않습니다. M4와 M5도 정확히 이 식으로 읽습니다. 둘째, 알파가 0인 픽셀의 RGB는 이미지 편집기나 내보내기 설정에 따라 지워질 수 있습니다. 그리고 ID는 섞이면 안 되는 값이므로 라이트맵은 **최근접(Nearest/Closest) 필터**로 읽습니다. 선형 필터나 밉맵은 경계에서 ID 사이 값을 만들어 엉뚱한 램프 행을 고릅니다. R·G가 확대 시 계단처럼 보이는 것이 싫다면 ID만 별도 텍스처로 빼는 선택지도 있습니다. 머리카락 하이라이트의 데이터도 이 라이트맵에 둡니다. 하이라이트를 그려도 되는 자리는 B, 그 세기는 R입니다. M5의 머리카락 셰이더가 이 두 채널을 읽고, M4의 Blender 노드는 하이라이트를 다루지 않습니다.

**색과 데이터.** 베이스 컬러와 색이 든 램프는 사람이 sRGB로 고른 **색**입니다. 라이트맵과 SDF 맵은 셰이더가 비교하고 곱하는 **데이터**라 sRGB 변환 없이 선형으로 읽어야 합니다. Blender 매뉴얼은 메탈릭·러프니스·노멀 같은 데이터 텍스처의 Color Space를 Non-Color로 두라고 적고([비HoYo 공식] [Blender 매뉴얼, glTF 2.0](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)), three.js 문서는 `MeshToonMaterial`의 회색조 램프(`gradientMap`)를 비색상 데이터로 보고 `NoColorSpace`와 `NearestFilter`를 요구합니다([비HoYo 공식] [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)).

<figure class="post-figure">
<svg role="img" aria-label="라이트맵 한 장을 회색조 판 네 장으로 분해한 그림. 위쪽 표식: 채널의 뜻은 이 커리큘럼의 계약이고, 채널 배치는 원신에 대한 커뮤니티 추정에서 출발했다. lightmap.png는 RGBA, Non-Color, 최근접 필터로 읽는다. R 판은 반사광 세기로 0은 반사 없음, 1은 가장 강함. G 판은 그림자 성향으로 0.5는 중립, 0은 늘 그늘, 1은 늘 밝음. B 판은 반사광 마스크로 0은 하이라이트 금지, 1은 허용. A 판은 재질 ID로 램프 행을 고르며, ID i를 (i + 0.5) / 4로 저장해 8비트 값은 32, 96, 159, 223이다. A 판은 ID 0부터 3까지 네 띠이고 점선 경고 테두리가 둘러싼다. 경고: 선형 필터면 ID가 섞이므로 최근접 필터로 밉맵 없이 읽는다. A 판의 ID 1 띠에서 화살표가 아래 램프 텍스처로 내려가, 낮이면 행 1(천), 밤이면 점선으로 행 5(천)를 가리킨다. 램프는 256×8이고 행 번호는 이미지 맨 아래부터 센다. 아래쪽 행 0부터 3은 낮의 피부, 천, 머리카락, 금속, 그 위 행 4부터 7은 같은 순서의 밤 행이다. 가로축 0은 가장 깊은 그늘, 1은 밝음. 재질 i는 낮 행 i, 밤 행 i + 4를 고르고, 행의 세로 좌표는 (행 + 0.5) / 8이다." viewBox="0 0 320 640" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>라이트맵 RGBA 분해와 재질 ID가 고르는 램프 행</title>
  <defs>
    <marker id="m3-lm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m3-lm-arrow-acc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
    <linearGradient id="m3-lm-gh" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.04"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.75"/>
    </linearGradient>
    <linearGradient id="m3-lm-ramp" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.72"/>
      <stop offset="0.42" stop-color="currentColor" stop-opacity="0.72"/>
      <stop offset="0.58" stop-color="currentColor" stop-opacity="0.1"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.04"/>
    </linearGradient>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">라이트맵 한 장 = 회색조 판 네 장</text>
  <rect x="12" y="32" width="146" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="85" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">뜻: 이 커리큘럼의 계약</text>
  <rect x="164" y="32" width="144" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="236" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">배치: 커뮤니티 추정</text>
  <!-- the packed lightmap -->
  <rect x="12" y="64" width="56" height="56" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <rect x="16" y="68" width="24" height="24" fill="url(#m3-lm-gh)"/>
  <rect x="40" y="68" width="24" height="24" fill="currentColor" fill-opacity="0.35"/>
  <rect x="16" y="92" width="24" height="24" fill="currentColor" fill-opacity="0.7"/>
  <rect x="40" y="92" width="24" height="24" fill="currentColor" fill-opacity="0.55"/>
  <text x="78" y="86" font-size="12" font-weight="700" fill="currentColor">lightmap.png</text>
  <text x="78" y="104" font-size="11" fill="var(--text-light)">RGBA · Non-Color · 최근접 필터</text>
  <!-- spine and branches -->
  <line x1="30" y1="120" x2="30" y2="345" stroke="currentColor" stroke-width="1.6"/>
  <g stroke="currentColor" stroke-width="1.6" marker-end="url(#m3-lm-arrow)">
    <line x1="30" y1="159" x2="48" y2="159"/>
    <line x1="30" y1="221" x2="48" y2="221"/>
    <line x1="30" y1="283" x2="48" y2="283"/>
    <line x1="30" y1="345" x2="48" y2="345"/>
  </g>
  <!-- R plate -->
  <rect x="52" y="134" width="60" height="50" fill="var(--bg-panel)"/>
  <rect x="52" y="134" width="60" height="50" fill="url(#m3-lm-gh)" stroke="currentColor" stroke-width="1.4"/>
  <!-- G plate -->
  <rect x="52" y="196" width="60" height="50" fill="var(--bg-panel)"/>
  <rect x="52" y="196" width="60" height="50" fill="currentColor" fill-opacity="0.3"/>
  <ellipse cx="72" cy="214" rx="14" ry="10" fill="currentColor" fill-opacity="0.65"/>
  <ellipse cx="96" cy="230" rx="11" ry="8" fill="var(--bg-panel)" fill-opacity="0.85"/>
  <rect x="52" y="196" width="60" height="50" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <!-- B plate -->
  <rect x="52" y="258" width="60" height="50" fill="var(--bg-panel)"/>
  <rect x="52" y="258" width="60" height="50" fill="currentColor" fill-opacity="0.7"/>
  <g fill="var(--bg-panel)"><rect x="60" y="266" width="10" height="10"/><rect x="78" y="282" width="16" height="8"/><rect x="98" y="264" width="8" height="18"/></g>
  <rect x="52" y="258" width="60" height="50" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <!-- A plate: four material-ID bands -->
  <rect x="52" y="320" width="60" height="50" fill="var(--bg-panel)"/>
  <rect x="52" y="320" width="15" height="50" fill="currentColor" fill-opacity="0.125"/>
  <rect x="67" y="320" width="15" height="50" fill="currentColor" fill-opacity="0.375"/>
  <rect x="82" y="320" width="15" height="50" fill="currentColor" fill-opacity="0.625"/>
  <rect x="97" y="320" width="15" height="50" fill="currentColor" fill-opacity="0.875"/>
  <rect x="52" y="320" width="60" height="50" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <rect x="67" y="320" width="15" height="50" fill="none" stroke="var(--accent-color)" stroke-width="2"/>
  <rect x="47" y="315" width="70" height="60" rx="3" fill="none" stroke="var(--accent-color)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="59.5" y="388">0</text><text x="74.5" y="388" font-weight="700">1</text><text x="89.5" y="388">2</text><text x="104.5" y="388">3</text>
  </g>
  <!-- meanings (this curriculum's contract) -->
  <g fill="currentColor">
    <text x="124" y="154" font-size="12" font-weight="700">R · 반사광 세기</text>
    <text x="124" y="172" font-size="11">0 = 반사 없음 · 1 = 가장 강함</text>
    <text x="124" y="216" font-size="12" font-weight="700">G · 그림자 성향</text>
    <text x="124" y="234" font-size="11">0.5 중립 · 0 늘 그늘 · 1 늘 밝음</text>
    <text x="124" y="278" font-size="12" font-weight="700">B · 반사광 마스크</text>
    <text x="124" y="296" font-size="11">0 = 하이라이트 금지 · 1 = 허용</text>
    <text x="124" y="340" font-size="12" font-weight="700">A · 재질 ID → 램프 행</text>
    <text x="124" y="358" font-size="11">ID i를 (i + 0.5) / 4로 저장</text>
    <text x="124" y="376" font-size="11">8비트: 32 · 96 · 159 · 223</text>
  </g>
  <!-- filter warning -->
  <path d="M130,389 L139,405 L121,405 Z" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.6" stroke-linejoin="round"/>
  <line x1="130" y1="394" x2="130" y2="399" stroke="var(--accent-color)" stroke-width="1.6" stroke-linecap="round"/>
  <circle cx="130" cy="402.2" r="0.9" fill="var(--accent-color)"/>
  <text x="144" y="400" font-size="11" font-weight="700" fill="currentColor">선형 필터면 ID가 섞인다</text>
  <text x="144" y="418" font-size="11" fill="currentColor">→ 최근접 필터 · 밉맵 없이 읽기</text>
  <!-- ID 1 picks a ramp row -->
  <path d="M74.5,394 V565 H108" fill="none" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#m3-lm-arrow-acc)"/>
  <path d="M74.5,505 H108" fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#m3-lm-arrow-acc)"/>
  <text x="82" y="559" font-size="11" font-weight="700" fill="currentColor">낮</text>
  <text x="82" y="499" font-size="11" font-weight="700" fill="currentColor">밤</text>
  <!-- ramp texture 256x8, row 0 at the bottom -->
  <text x="112" y="458" font-size="12" font-weight="700" fill="currentColor">램프 256×8 · 행 0이 맨 아래</text>
  <g fill="url(#m3-lm-ramp)">
    <rect x="112" y="470" width="120" height="14"/><rect x="112" y="484" width="120" height="14"/><rect x="112" y="498" width="120" height="14"/><rect x="112" y="512" width="120" height="14"/>
    <rect x="112" y="530" width="120" height="14"/><rect x="112" y="544" width="120" height="14"/><rect x="112" y="558" width="120" height="14"/><rect x="112" y="572" width="120" height="14"/>
  </g>
  <rect x="112" y="470" width="120" height="56" fill="currentColor" fill-opacity="0.2"/>
  <g fill="none" stroke="currentColor" stroke-width="1.2">
    <rect x="112" y="470" width="120" height="56"/>
    <rect x="112" y="530" width="120" height="56"/>
  </g>
  <g fill="none" stroke="var(--accent-color)" stroke-width="2">
    <rect x="112" y="498" width="120" height="14"/>
    <rect x="112" y="558" width="120" height="14"/>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="240" y="481">7 금속</text><text x="240" y="495">6 머리카락</text><text x="240" y="509" font-weight="700">5 천</text><text x="240" y="523">4 피부</text>
    <text x="240" y="541">3 금속</text><text x="240" y="555">2 머리카락</text><text x="240" y="569" font-weight="700">1 천</text><text x="240" y="583">0 피부</text>
  </g>
  <text x="112" y="604" font-size="11" fill="var(--text-light)">0 = 깊은 그늘 → 1 = 밝음</text>
  <text x="12" y="626" font-size="11" fill="var(--text-light)">재질 i → 낮 행 i, 밤 행 i + 4 · v = (행 + 0.5) / 8</text>
</svg>
<figcaption>채널의 뜻은 이 커리큘럼의 계약이고, 배치는 원신에 대한 커뮤니티 추정에서 출발했다. A의 재질 ID가 램프의 낮·밤 행을 고르므로 라이트맵은 최근접 필터로 읽는다. 램프의 행 0은 이미지 맨 아래 줄이다.</figcaption>
</figure>

## 개념: SDF 얼굴 그림자 맵

얼굴은 노멀로 셰이딩하면 코와 볼의 작은 굴곡 때문에 그림자가 지저분하게 갈라집니다. 커뮤니티가 널리 쓰는 해법이 SDF 얼굴 그림자 맵입니다. 이것 역시 **커뮤니티 기법**이고, 원신이 이 형식을 쓴다는 공식 진술은 없습니다. 공식 자료가 말하는 것은 위의 "전용 그림자 마스크" 한 줄뿐입니다.

흐름은 이렇습니다([커뮤니티] [techartnomad, 만화 얼굴 그림자 매핑 생성 렌더링 원리](https://techartnomad.tistory.com/124), [Yian Chen, Stylized Facial Shadow Workflow](https://sydianandrewchen.github.io/projects/3-stylized-facial-shadow-workflow), [Anime Shading Plus 문서](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html)).

1. 빛이 얼굴 정면(0도)에서 **캐릭터의 오른쪽**을 돌아 뒤(180도)로 가는 동안 9개 각도(22.5도 간격)에서 얼굴이 밝은 곳을 흰색으로 그립니다. 정면에서 본 얼굴 UV에서는 이미지 왼쪽이 캐릭터의 오른쪽입니다. 첫 장은 전부 흰색이고, 마지막 장에도 흰 픽셀이 하나는 있어야 합니다.
2. 마스크마다 SDF(경계까지의 부호 있는 거리)로 바꿉니다.
3. 이웃한 두 SDF 사이를 보간해 픽셀마다 "몇 도에서 그늘이 되는가"를 구하고, 여덟 쌍의 결과를 평균해 한 장의 임계값 맵으로 합칩니다.
4. 런타임에 셰이더는 머리 앞 벡터 F, 오른쪽 벡터 R, 빛 방향 L을 수평면에 눕혀 정규화합니다(Fh, Rh, Lh). 빛 각도는 `lightAngle = acos(clamp(dot(Fh, Lh), -1, 1)) / π`입니다. 정면이 0, 옆이 0.5, 뒤가 1이고 **각도에 선형**입니다. `lightAngle`이 맵 값보다 크면 그 픽셀은 그림자입니다. `dot(Rh, Lh) < 0`이면 빛이 캐릭터의 왼쪽에 있으므로 U를 `1 - U`로 뒤집어 같은 맵을 읽습니다.

맵에 저장하는 값은 그 픽셀이 그늘로 바뀌는 빛 각도를 180도로 나눈 값입니다(`threshold = θ / 180°`). 그래서 런타임의 빛 각도도 각도에 선형이어야 합니다. 커뮤니티 구현 중에는 내적을 `0.5 - 0.5 × dot(Fh, Lh)`로 바꿔 비교하는 것도 있습니다. 이 값은 각도의 코사인에 선형이라, 빛이 45도일 때 0.25가 아니라 0.146이 됩니다. 22.5도 간격으로 그린 마스크와 어긋나므로, 이 시리즈의 M4와 M5는 위의 `acos` 식을 씁니다. F와 R은 M2에서 머리 뼈에 붙인 `HeadForward`·`HeadRight` 엠프티에서 옵니다.

좌우가 다른 얼굴은 뒤집은 쪽을 따로 구워 R과 G에 나눠 담는 방법이 있습니다([커뮤니티] [lilToon SDF 얼굴 그림자 메모](https://scrapbox.io/onigiri-tiken/%E3%80%90Unity%E3%80%91%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%80%E3%83%BC%EF%BC%9AlilToon%E3%81%A7SDF%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E9%A1%94%E5%BD%B1)). 같은 메모는 이 방식이 좌우 회전(yaw)에만 반응하고 머리와 목의 이음매가 완전히 섞이지 않는다는 한계도 적습니다. 메시 위에 직접 마스크를 칠하는 UE5 도구도 대칭 맵과 비대칭 맵을 구분합니다([커뮤니티] [QuickSDFTool](https://github.com/yeczrtu/QuickSDFTool), MIT).

<figure class="post-figure">
<svg role="img" aria-label="한 줄의 픽셀로 본 SDF 굽기. 커뮤니티 기법이며 공식 사양이 아니다. 1단계: 0도부터 180도까지 22.5도 간격의 마스크 9장에서 같은 한 줄의 픽셀만 잘라 위아래로 쌓았다. 빛은 캐릭터의 오른쪽, 곧 이미지 왼쪽에서 들어오고, 0도 줄은 전부 밝으며, 각도가 커질수록 밝음과 그늘의 경계가 차례로 왼쪽으로 이동해 180도 줄에는 왼쪽 끝에만 밝은 픽셀이 남는다. 세로 점선은 추적할 픽셀 p로, 22.5도에서는 밝고 45도에서는 그늘이다. 2단계: 같은 줄에서 22.5도 마스크와 45도 마스크의 SDF 값 그래프 두 개. 밝은 쪽은 양수, 그늘 쪽은 음수이고 각 그래프가 0을 지나는 곳이 그 각도의 경계다. 두 영점 사이를 선형 보간하면 p는 정확히 가운데라 t = d0 / (d0 - d1) = 0.5다. 3단계: 여덟 쌍의 점수를 평균한 임계값 그래프. 이미지 왼쪽에서 1, 오른쪽에서 0으로 계단 없이 내려가는 곡선이고, 보간 없이 밝은 쌍만 세면 계단이 된다. p의 값은 약 0.19. 맨 아래 계산: p의 점수는 1 + 0.5 + 0 × 6 = 1.5, 1.5 / 8은 약 0.19이므로 빛 각도가 33.75도를 넘으면 p는 그림자다. 영점 보간식은 이 커리큘럼의 bake_face_sdf.py 방식이다." viewBox="0 0 320 672" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>한 줄의 픽셀로 본 SDF 굽기 — 마스크 경계, 영점 보간, 임계값 (커뮤니티 기법)</title>
  <defs>
    <pattern id="m3-sdf-px" width="12" height="12" patternUnits="userSpaceOnUse">
      <path d="M12,0 V12" fill="none" stroke="currentColor" stroke-opacity="0.2"/>
    </pattern>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">한 줄의 픽셀로 본 SDF 굽기</text>
  <rect x="62" y="32" width="196" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="160" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티 기법 · 공식 사양 아님</text>
  <!-- (1) nine masks, one pixel row each -->
  <text x="12" y="76" font-size="13" font-weight="700" fill="currentColor">① 9장의 마스크, 같은 한 줄</text>
  <g fill="var(--bg-panel)">
    <rect x="60" y="88" width="240" height="12"/>
    <rect x="60" y="106" width="222" height="12"/>
    <rect x="60" y="124" width="162" height="12"/>
    <rect x="60" y="142" width="136" height="12"/>
    <rect x="60" y="160" width="110" height="12"/>
    <rect x="60" y="178" width="84" height="12"/>
    <rect x="60" y="196" width="58" height="12"/>
    <rect x="60" y="214" width="32" height="12"/>
    <rect x="60" y="232" width="6" height="12"/>
  </g>
  <g fill="currentColor" fill-opacity="0.45">
    <rect x="282" y="106" width="18" height="12"/>
    <rect x="222" y="124" width="78" height="12"/>
    <rect x="196" y="142" width="104" height="12"/>
    <rect x="170" y="160" width="130" height="12"/>
    <rect x="144" y="178" width="156" height="12"/>
    <rect x="118" y="196" width="182" height="12"/>
    <rect x="92" y="214" width="208" height="12"/>
    <rect x="66" y="232" width="234" height="12"/>
  </g>
  <g fill="url(#m3-sdf-px)" stroke="currentColor" stroke-width="1">
    <rect x="60" y="88" width="240" height="12"/>
    <rect x="60" y="106" width="240" height="12"/>
    <rect x="60" y="124" width="240" height="12"/>
    <rect x="60" y="142" width="240" height="12"/>
    <rect x="60" y="160" width="240" height="12"/>
    <rect x="60" y="178" width="240" height="12"/>
    <rect x="60" y="196" width="240" height="12"/>
    <rect x="60" y="214" width="240" height="12"/>
    <rect x="60" y="232" width="240" height="12"/>
  </g>
  <g fill="none" stroke="var(--secondary-color)" stroke-width="1.4">
    <rect x="57" y="103" width="246" height="18" rx="2"/>
    <rect x="57" y="121" width="246" height="18" rx="2"/>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="end">
    <text x="52" y="98">0°</text>
    <text x="52" y="116" font-weight="700">22.5°</text>
    <text x="52" y="134" font-weight="700">45°</text>
    <text x="52" y="152">67.5°</text>
    <text x="52" y="170">90°</text>
    <text x="52" y="188">112.5°</text>
    <text x="52" y="206">135°</text>
    <text x="52" y="224">157.5°</text>
    <text x="52" y="242">180°</text>
  </g>
  <polyline points="282,112 222,130 196,148 170,166 144,184 118,202 92,220 66,238" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="3 2"/>
  <line x1="252" y1="84" x2="252" y2="250" stroke="var(--secondary-color)" stroke-width="1.6" stroke-dasharray="2 3"/>
  <text x="60" y="262" font-size="11" fill="var(--text-light)">← 빛: 이미지 왼쪽 = 캐릭터 오른쪽</text>
  <text x="256" y="262" font-size="11" font-weight="700" fill="currentColor">픽셀 p</text>
  <!-- (2) two neighbouring SDFs and their zero crossings -->
  <text x="12" y="290" font-size="13" font-weight="700" fill="currentColor">② 22.5°와 45°의 SDF, 영점 보간</text>
  <g stroke="currentColor" fill="none">
    <line x1="60" y1="300" x2="60" y2="426" stroke-opacity="0.6" stroke-width="1.2"/>
    <line x1="60" y1="360" x2="300" y2="360" stroke-width="1.2"/>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="end">
    <text x="54" y="306">밝음 +</text>
    <text x="54" y="364">0</text>
    <text x="54" y="424">그늘 −</text>
  </g>
  <line x1="252" y1="296" x2="252" y2="426" stroke="var(--secondary-color)" stroke-width="1.6" stroke-dasharray="2 3"/>
  <line x1="162" y1="300" x2="300" y2="369" stroke="currentColor" stroke-width="2"/>
  <line x1="102" y1="300" x2="300" y2="399" stroke="currentColor" stroke-width="2" stroke-dasharray="6 3"/>
  <line x1="262" y1="308" x2="276" y2="308" stroke="currentColor" stroke-width="2"/>
  <line x1="262" y1="326" x2="276" y2="326" stroke="currentColor" stroke-width="2" stroke-dasharray="6 3"/>
  <g font-size="11" fill="currentColor">
    <text x="281" y="312">22.5°</text>
    <text x="281" y="330">45°</text>
  </g>
  <line x1="222" y1="360" x2="282" y2="360" stroke="var(--accent-color)" stroke-width="3"/>
  <g fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2">
    <circle cx="222" cy="360" r="4"/>
    <circle cx="282" cy="360" r="4"/>
  </g>
  <g fill="currentColor">
    <circle cx="252" cy="345" r="3.5"/>
    <circle cx="252" cy="375" r="3.5"/>
  </g>
  <circle cx="252" cy="360" r="4" fill="var(--accent-color)"/>
  <circle cx="66" cy="382" r="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="76" y="386" font-size="11" fill="currentColor">SDF가 0인 곳 = 그 각도의 경계</text>
  <text x="64" y="404" font-size="11" fill="currentColor">p는 두 영점 사이, t = 0.5 지점</text>
  <text x="64" y="422" font-size="11" font-weight="700" fill="currentColor">t = d0 / (d0 − d1)</text>
  <!-- (3) averaged threshold along the row -->
  <text x="12" y="456" font-size="13" font-weight="700" fill="currentColor">③ 여덟 쌍 평균 = 임계값</text>
  <g stroke="currentColor" fill="none" stroke-width="1.2">
    <line x1="60" y1="468" x2="60" y2="572"/>
    <line x1="60" y1="572" x2="300" y2="572"/>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="end">
    <text x="54" y="476">1</text>
    <text x="54" y="526">임계값</text>
    <text x="54" y="576">0</text>
  </g>
  <path d="M60,472 H66 V484.5 H92 V497 H118 V509.5 H144 V522 H170 V534.5 H196 V547 H222 V559.5 H282 V572 H300" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.4" stroke-dasharray="3 3"/>
  <polyline points="60,472 66,472 92,484.5 118,497 144,509.5 170,522 196,534.5 222,547 282,559.5 300,572" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linejoin="round"/>
  <line x1="252" y1="532" x2="252" y2="572" stroke="var(--secondary-color)" stroke-width="1.6" stroke-dasharray="2 3"/>
  <circle cx="252" cy="553.25" r="4" fill="var(--accent-color)"/>
  <text x="258" y="540" font-size="11" font-weight="700" fill="currentColor">p ≈ 0.19</text>
  <text x="150" y="488" font-size="11" font-weight="700" fill="currentColor">보간: 계단 없는 곡선</text>
  <text x="66" y="566" font-size="11" fill="var(--text-light)">보간 없이 세면 계단</text>
  <text x="180" y="592" text-anchor="middle" font-size="11" fill="var(--text-light)">이미지 왼쪽(빛 쪽) → 오른쪽</text>
  <!-- worked example for p -->
  <rect x="12" y="604" width="296" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="622" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">p 점수: 1 + 0.5 + 0 × 6 = 1.5 → 1.5 / 8 ≈ 0.19</text>
  <text x="160" y="640" text-anchor="middle" font-size="11" fill="currentColor">빛 각도가 33.75°를 넘으면 p는 그림자</text>
  <text x="160" y="657" text-anchor="middle" font-size="11" fill="var(--text-light)">영점 보간식은 이 커리큘럼의 bake_face_sdf.py 방식</text>
</svg>
<figcaption>[커뮤니티] 기법이며 공식 사양이 아니다. 픽셀마다 이웃한 두 마스크의 SDF가 0을 지나는 비율로 점수를 받고, 여덟 쌍을 평균하면 계단 없는 임계값이 된다.</figcaption>
</figure>

## 실습 1: Blender와 Python으로 맵 만들기

1. **UV.** 머리·얼굴·몸·의상 레이어마다 심을 넣고 UV를 펼칩니다. 얼굴은 좌우 대칭으로, 정면에서 본 모양 그대로 펴야 마스크를 그리기 쉽습니다. UV > Export UV Layout으로 얼굴 배치를 PNG로 뽑아 둡니다.
2. **베이스 컬러.** 그림자와 하이라이트를 그려 넣지 않은 평면 색으로 칠합니다. 음영은 램프와 라이트맵이 맡습니다.
3. **라이트맵 채널.** 채널마다 회색조 그림 한 장(`spec.png`, `shadow.png`, `specmask.png`, `matid.png`)을 Blender 텍스처 페인트나 Krita로 그린 뒤, 아래 스크립트로 묶습니다. 재질 ID 그림에서 칸 사이 값이 나온 픽셀은 가장 가까운 칸으로 붙이고 개수를 알려 줍니다.

```python
import sys
from pathlib import Path

import numpy as np
from PIL import Image

MATERIAL_COUNT = 4
CHANNELS = ("spec", "shadow", "specmask", "matid")


def read(folder, name):
    return np.asarray(Image.open(folder / f"{name}.png").convert("L"), np.float32) / 255


def main(folder, out):
    r, g, b, a = (read(Path(folder), name) for name in CHANNELS)
    if len({c.shape for c in (r, g, b, a)}) != 1:
        raise SystemExit("channel images differ in size")
    ids = np.clip(np.floor(a * MATERIAL_COUNT), 0, MATERIAL_COUNT - 1)
    snapped = (ids + 0.5) / MATERIAL_COUNT
    moved = np.count_nonzero(np.abs(snapped - a) > 1.5 / 255)
    print(f"matid: {moved} px sat between levels and were snapped")
    rgba = np.stack([r, g, b, snapped], axis=-1)
    Image.fromarray(np.round(rgba * 255).astype(np.uint8), "RGBA").save(out)


if __name__ == "__main__":
    main(sys.argv[1], sys.argv[2])
```

{: start="4"}
4. **램프.** 재질 네 종(피부, 천, 머리카락, 금속)의 낮 행 네 줄과, 같은 행에 차가운 색을 곱한 밤 행 네 줄로 256×8 램프를 만듭니다. 행 번호는 이미지 **맨 아래**부터 셉니다. 재질 `m`의 낮 행은 `m`, 밤 행은 `m + 4`이고, 행 `r`의 가운데는 `v = (r + 0.5) / 8`입니다. PNG는 위에서부터 저장되므로 스크립트가 `[::-1]`로 뒤집어 씁니다. Blender의 이미지 좌표와 three.js `TextureLoader`의 기본값(`flipY = true`)은 둘 다 v = 0을 이미지 맨 아래로 읽으므로, M4와 M5가 같은 식으로 같은 행을 고릅니다. 가로축 0은 가장 깊은 그늘, 1은 완전히 밝은 쪽입니다. 경계 위치와 부드러움은 재질마다 다르게 둡니다. 색값과 밤 색조는 이 커리큘럼의 시작값이니 내 캐릭터에 맞게 바꿉니다.

```python
import sys

import numpy as np
from PIL import Image

WIDTH = 256
ROWS = {
    "skin": ("#d99a8f", "#ffe9df", 0.50, 0.02),
    "cloth": ("#6c6f9e", "#e6e3f2", 0.45, 0.01),
    "hair": ("#4a3b52", "#a48bb0", 0.50, 0.03),
    "metal": ("#5b5346", "#d8cba6", 0.55, 0.005),
}
NIGHT_TINT = np.array([0.55, 0.62, 0.85])


def hex_rgb(code):
    return np.array([int(code[i:i + 2], 16) for i in (1, 3, 5)]) / 255


def ramp_row(shadow, lit, edge, soft):
    x = (np.arange(WIDTH) + 0.5) / WIDTH
    t = np.clip((x - (edge - soft)) / (2 * soft), 0, 1)
    t = t * t * (3 - 2 * t)
    return hex_rgb(shadow) * (1 - t[:, None]) + hex_rgb(lit) * t[:, None]


day = [ramp_row(*spec) for spec in ROWS.values()]
night = [row * NIGHT_TINT for row in day]
rows = day + night
image = np.stack(rows)[::-1]
Image.fromarray(np.round(image * 255).astype(np.uint8), "RGB").save(sys.argv[1])
print(f"ramp {WIDTH}x{len(rows)}: row 0 is the bottom line, day 0-3, night 4-7, order {list(ROWS)}")
```

{: start="5"}
5. **얼굴 마스크 9장.** Export UV Layout 위에 레이어를 얹고 `00.png`(0도, 전부 흰색)부터 `08.png`(180도)까지 그립니다. 빛은 캐릭터의 오른쪽에서 들어온다고 정합니다. 정면에서 본 UV에서는 이미지 왼쪽입니다. 각도가 커질수록 흰 영역이 줄어들게 합니다. 0도·45도·90도에서 렌더한 참고 이미지를 옆에 두면 경계 모양을 잡기 쉽습니다.
6. **SDF 굽기.** 아래 스크립트가 마스크를 읽어 한 장의 임계값 맵을 만듭니다. 각 마스크의 SDF는 `distance_transform_edt`로 구합니다([커뮤니티] [cronrpc, Signed Distance Field](https://cronrpc.github.io/en/posts/signed-distance-field)). 커뮤니티 글은 쌍마다 256단계 임계값을 돌며 섞지만, 이 스크립트는 같은 생각을 **영점 위치를 직접 계산하는 식**으로 바꿨습니다. 픽셀이 22.5도 마스크에서 밝고 45도 마스크에서 어두우면, 두 SDF 값이 0을 지나는 비율만큼 그 쌍의 점수를 받습니다. 두 장 모두 밝으면 1점, 모두 어두우면 0점이고, 여덟 쌍의 점수를 평균하면 0~1 임계값이 됩니다. 첫 장처럼 전부 흰 마스크는 경계가 없어 거리를 잴 수 없으므로, 그 쌍만 다음 쌍의 간격으로 외삽합니다. 외삽에는 그늘이 있는 마스크가 두 장 필요합니다. 마지막 장만 그늘이 있으면 스크립트는 값을 지어내지 않고 멈춥니다.

```python
import argparse
from pathlib import Path

import numpy as np
from PIL import Image
from scipy.ndimage import distance_transform_edt


def load_masks(folder):
    files = sorted(Path(folder).glob("*.png"))
    masks = [np.asarray(Image.open(f).convert("L")) >= 128 for f in files]
    if len(masks) < 2 or len({m.shape for m in masks}) != 1:
        raise SystemExit("need 2+ masks of the same size")
    return files, masks


def signed_distance(lit):
    if lit.all():
        return np.full(lit.shape, np.inf)
    inside = distance_transform_edt(lit) - 0.5
    outside = distance_transform_edt(~lit) - 0.5
    return np.where(lit, inside, -outside)


def check_masks(files, masks):
    for f, m in zip(files, masks):
        if not m.any():
            raise SystemExit(f"{f.name} is all black; keep at least one lit pixel")
    for a, b, fa, fb in zip(masks, masks[1:], files, files[1:]):
        grew = np.count_nonzero(b & ~a)
        if grew:
            print(f"warning: {fb.name} lights {grew} px that {fa.name} shades")
    if len(masks) > 1 and masks[-2].all() and not masks[-1].all():
        raise SystemExit(f"{files[-2].name} is all white and only {files[-1].name} has a shadow; "
                         "add a mask between them so the first edge can be placed")


def bake(masks):
    sdfs = [signed_distance(m) for m in masks]
    total = np.zeros(masks[0].shape)
    for k in range(len(masks) - 1):
        d0, d1 = sdfs[k], sdfs[k + 1]
        total += (d0 > 0) & (d1 > 0)
        cross = (d0 > 0) & (d1 <= 0)
        if np.isinf(d0).all() and k + 2 < len(masks):
            d2 = sdfs[k + 2][cross]
            t = 1 + d1[cross] / np.maximum(d1[cross] - d2, 1e-6)
        else:
            t = d0[cross] / (d0[cross] - d1[cross])
        total[cross] += np.clip(t, 0, 1)
    return total / (len(masks) - 1)


def main():
    ap = argparse.ArgumentParser(description="Bake light-angle masks into one face shadow threshold map")
    ap.add_argument("masks", help="folder of masks: 00.png (0 deg, all white) ... 08.png (180 deg)")
    ap.add_argument("out", help="output png path")
    args = ap.parse_args()
    files, masks = load_masks(args.masks)
    check_masks(files, masks)
    threshold = bake(masks)
    Image.fromarray(np.round(threshold * 255).astype(np.uint8), "L").save(args.out)
    Image.fromarray(np.round(threshold * 65535).astype(np.uint16)).save(
        Path(args.out).with_name(Path(args.out).stem + "_16.png"))
    print(f"{len(masks)} masks -> {args.out}, min {threshold.min():.3f} max {threshold.max():.3f}")


if __name__ == "__main__":
    main()
```

```bash
pip install numpy scipy pillow
python pack_lightmap.py ./channels lightmap.png
python make_ramp.py ramp.png
python bake_face_sdf.py ./masks face_sdf.png
```

출력은 감마를 붙이지 않은 회색조 PNG입니다. 8비트 판은 웹용이고 한 단계가 180/255 ≈ 0.7도입니다. `_16.png`는 16비트를 읽는 도구용입니다.

**스크립트 검사 결과.** 경계 위치를 수식으로 아는 256×256 합성 마스크 9장(코 높이에 작은 돌출이 있는 곡선 경계)을 만들어 구웠습니다. 수식으로 계산한 정답과 비교한 16비트 결과의 평균 절대 오차는 0.118도, 99백분위 0.459도, 최대 0.677도였고, 모든 행에서 값이 한쪽으로만 줄었습니다. 4번 마스크에 3번에서 그늘이던 10×10 영역을 밝게 칠하자 경고가 떴고, 마지막 마스크를 전부 검게 바꾸자 실행이 멈췄습니다. 전부 흰 마스크 바로 뒤에 그늘 있는 마스크가 한 장뿐인 입력도 안내문을 내고 멈췄습니다. 램프는 저장한 PNG의 픽셀을 다시 읽어, 맨 아래 줄이 행 0(피부 낮)이고 여덟 행의 양 끝 색이 표의 값과 1 이내로 같은 것을 확인했습니다. 라이트맵 묶기는 칸 사이 값(64)을 일부러 넣은 2열 256픽셀을 찾아 붙였고, 결과 A 채널에는 32·96·159·223 네 값만 남았습니다. 손으로 그린 실제 얼굴 마스크로는 실행해 보지 않았습니다.

{: start="7"}
7. **Blender 색공간 설정.** 네 장을 `M3_Maps` 머티리얼에 연결하고 색공간과 보간을 맞춘 뒤, 캐릭터 메시에 그 머티리얼을 붙이고 파일을 저장합니다. 노드는 이름이 아니라 타입으로 찾습니다. 캐릭터 파일을 연 채로 백그라운드에서 실행합니다. `--` 뒤의 첫 인자는 맵 폴더이고, 그 뒤에 오브젝트 이름을 적으면 그 메시에만 붙입니다. 이름을 생략하면 파일의 모든 메시에 붙입니다. Text Editor에서 실행하면 `--`가 없으므로 `.blend` 옆의 `maps` 폴더를 읽고, 저장은 하지 않습니다.

```python
import sys
from pathlib import Path

import bpy

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
folder = Path(argv[0] if argv else bpy.path.abspath("//maps"))
targets = [bpy.data.objects[n] for n in argv[1:]] or [o for o in bpy.data.objects if o.type == "MESH"]
MAPS = {
    "basecolor.png": ("sRGB", "Linear"),
    "lightmap.png": ("Non-Color", "Closest"),
    "ramp.png": ("sRGB", "Closest"),
    "face_sdf.png": ("Non-Color", "Linear"),
}

mat = bpy.data.materials.get("M3_Maps") or bpy.data.materials.new("M3_Maps")
if bpy.app.version < (5, 0, 0):
    mat.use_nodes = True
nodes, links = mat.node_tree.nodes, mat.node_tree.links
bsdf = next(n for n in nodes if n.type == "BSDF_PRINCIPLED")
for i, (name, (space, interp)) in enumerate(MAPS.items()):
    path = folder / name
    if not path.exists():
        print(f"missing {name}")
        continue
    img = bpy.data.images.load(str(path), check_existing=True)
    img.colorspace_settings.name = space
    node = next((n for n in nodes if n.type == "TEX_IMAGE" and n.label == name), None)
    node = node or nodes.new("ShaderNodeTexImage")
    node.image, node.interpolation, node.label = img, interp, name
    node.location = (-700, 300 - 280 * i)
    if name == "basecolor.png":
        links.new(node.outputs[0], bsdf.inputs["Base Color"])
    print(f"{name}: {img.size[0]}x{img.size[1]} {img.colorspace_settings.name} {node.interpolation}")
for obj in targets:
    if mat.name not in obj.data.materials:
        obj.data.materials.append(mat)
    print(f"{obj.name}: slots {[m.name for m in obj.data.materials]}")
if bpy.app.background and bpy.data.filepath:
    bpy.ops.wm.save_mainfile()
    print("saved", bpy.data.filepath)
```

```bash
blender --factory-startup -b m2_rig_test.blend --python set_maps.py -- ./maps
```

Blender 5.3에서 M2의 `m2_rig_test.blend`에 위 명령을 실행해, 네 장 모두 지정한 색공간(sRGB, Non-Color)과 보간(Linear, Closest)으로 들어가고 `Body`와 `Face`의 슬롯에 `M3_Maps`가 붙은 뒤 파일이 저장된 것을 출력으로 확인했습니다. 이미 머티리얼이 있는 메시에서는 새 슬롯으로 추가되므로, Edit Mode에서 면에 Assign 해야 보입니다. `use_nodes`는 5.x에서 지원 중단 경고가 나서 4.x에서만 켭니다. 노드 연결로 룩을 조립하는 일은 M4에서 합니다. 채널 하나만 보고 싶다면 Image Editor의 Display Channels 메뉴로 R·G·B·A를 하나씩 띄웁니다.

## 실습 2: three.js 채널 디버그 뷰

셰이더를 짜기 전에, **저장된 값이 화면에 그대로 나오는가**부터 확인합니다. 디버그 뷰는 모든 텍스처를 `NoColorSpace`로 읽고, `ShaderMaterial`이 출력 색 변환 없이 값을 그대로 씁니다. 그래서 화면의 픽셀 값이 곧 텍스처에 저장된 바이트입니다. 색이 든 램프도 여기서는 일부러 데이터처럼 읽습니다. 실제 셰이딩(M5)에서는 색이 든 램프를 `SRGBColorSpace`로 읽습니다.

1. 맵 세 장을 `./maps/`에 둡니다. `flipY = false`는 glTF 텍스처와 같은 규칙입니다.
2. 라이트맵과 램프는 `NearestFilter`로, 밉맵 없이 읽습니다. SDF 맵은 부드러운 경계를 위해 선형 필터를 둡니다.
3. 주소 끝에 `?synthetic`을 붙이면 라이트맵 대신 코드로 만든 `DataTexture`를 씁니다. R은 가로 그라디언트, G는 세로 그라디언트, B는 체커, A는 세로 띠 네 개입니다. 화면이 이와 다르면 문제는 내 텍스처가 아니라 뷰어에 있습니다. `DataTexture`는 기본이 최근접 필터, 밉맵 없음, `flipY = false`입니다([비HoYo 공식] [DataTexture](https://threejs.org/docs/pages/DataTexture.html)).
4. 숫자 키 1~7이나 패널로 모드를 바꿉니다. 7번(SDF)에서는 빛 각도 슬라이더를 움직여 그림자 경계가 코 옆을 매끄럽게 지나가는지 봅니다.
5. 창 크기가 바뀌어도 맵이 찌그러지지 않게 합니다. `fit()`이 직교 카메라의 범위를 화면 비율에 맞춰 평면을 정사각형으로 유지하고, `resize` 이벤트마다 다시 부릅니다.

```js
import * as THREE from 'three';
import GUI from 'three/addons/libs/lil-gui.module.min.js';

const MATERIALS = 4;
const MODES = { 'RGB': 0, 'R 반사광 세기': 1, 'G 그림자 성향': 2, 'B 반사광 마스크': 3, 'A 재질 ID': 4, '램프 텍스처': 5, 'SDF 얼굴 그림자': 6 };

function dataTexture(url, nearest) {
  const tex = new THREE.TextureLoader().load(url);
  tex.colorSpace = THREE.NoColorSpace;
  tex.flipY = false;
  tex.minFilter = tex.magFilter = nearest ? THREE.NearestFilter : THREE.LinearFilter;
  tex.generateMipmaps = false;
  return tex;
}

function syntheticLightmap(size = 64) {
  const data = new Uint8Array(size * size * 4);
  for (let y = 0; y < size; y++) {
    for (let x = 0; x < size; x++) {
      const i = (y * size + x) * 4;
      data[i] = Math.round((x / (size - 1)) * 255);
      data[i + 1] = Math.round((y / (size - 1)) * 255);
      data[i + 2] = ((x >> 3) + (y >> 3)) % 2 ? 255 : 0;
      data[i + 3] = Math.round(((Math.floor((x * MATERIALS) / size) + 0.5) / MATERIALS) * 255);
    }
  }
  const tex = new THREE.DataTexture(data, size, size, THREE.RGBAFormat);
  tex.colorSpace = THREE.NoColorSpace;
  tex.needsUpdate = true;
  return tex;
}

const synthetic = new URLSearchParams(location.search).has('synthetic');
const uniforms = {
  uLightmap: { value: synthetic ? syntheticLightmap() : dataTexture('./maps/lightmap.png', true) },
  uRamp: { value: dataTexture('./maps/ramp.png', true) },
  uSdf: { value: dataTexture('./maps/face_sdf.png', false) },
  uMode: { value: 0 },
  uLight: { value: 0.5 },
};

const material = new THREE.ShaderMaterial({
  uniforms,
  vertexShader: /* glsl */ `
    varying vec2 vUv;
    void main() {
      vUv = vec2(uv.x, 1.0 - uv.y); // flipY=false (glTF convention), so show the image upright
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }`,
  fragmentShader: /* glsl */ `
    uniform sampler2D uLightmap, uRamp, uSdf;
    uniform int uMode;
    uniform float uLight;
    varying vec2 vUv;
    const float MATERIALS = ${MATERIALS.toFixed(1)};

    vec3 idColor(float id) {
      return 0.5 + 0.5 * cos(6.2831 * (id / MATERIALS + vec3(0.0, 0.33, 0.67)));
    }

    void main() {
      vec4 ilm = texture2D(uLightmap, vUv);
      float id = clamp(floor(ilm.a * MATERIALS), 0.0, MATERIALS - 1.0);
      vec3 c;
      if (uMode == 0) c = ilm.rgb;
      else if (uMode == 1) c = vec3(ilm.r);
      else if (uMode == 2) c = vec3(ilm.g);
      else if (uMode == 3) c = vec3(ilm.b);
      else if (uMode == 4) c = idColor(id);
      else if (uMode == 5) c = texture2D(uRamp, vUv).rgb;
      else c = vec3(step(uLight, texture2D(uSdf, vUv).r));
      gl_FragColor = vec4(c, 1.0);
    }`,
});

const renderer = new THREE.WebGLRenderer();
document.body.appendChild(renderer.domElement);
const scene = new THREE.Scene();
const camera = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1);
scene.add(new THREE.Mesh(new THREE.PlaneGeometry(2, 2), material));

function fit() {
  const aspect = innerWidth / innerHeight;
  camera.right = Math.max(aspect, 1);
  camera.top = Math.max(1 / aspect, 1);
  camera.left = -camera.right;
  camera.bottom = -camera.top;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
}
fit();
addEventListener('resize', fit);

const params = { mode: 0, lightDeg: 90 };
const gui = new GUI({ title: 'M3 map debug' });
gui.add(params, 'mode', MODES).onChange((v) => (uniforms.uMode.value = v));
gui.add(params, 'lightDeg', 0, 180, 1).name('빛 각도').onChange((v) => (uniforms.uLight.value = v / 180));
uniforms.uLight.value = params.lightDeg / 180;
addEventListener('keydown', (e) => {
  const n = Number(e.key) - 1;
  if (n >= 0 && n < 7) uniforms.uMode.value = params.mode = n;
  gui.controllersRecursive().forEach((c) => c.updateDisplay());
});
renderer.setAnimationLoop(() => renderer.render(scene, camera));
```

SDF 모드의 `step(uLight, map)`은 맵 값이 빛 각도 이상이면 1(밝음), 아니면 0(그림자)입니다. 개념 절의 "`lightAngle`이 맵 값보다 크면 그림자"와 같은 규칙이고, 슬라이더의 `uLight = 각도 / 180`이 그 `lightAngle`입니다. M4와 M5는 이 자리에 `acos(clamp(dot(Fh, Lh), -1, 1)) / π`를 넣습니다. Fh는 M2의 `HeadForward` 엠프티에서 얻은 머리 앞 벡터이고, `HeadRight`에서 얻은 Rh는 U를 뒤집을지 정합니다. 램프 모드는 이미지를 선 채로 보여 주므로 화면 맨 아래 줄이 행 0입니다.

WebGLRenderer, three.js r187에서 위 페이지를 헤드리스 Chrome(SwiftShader WebGL)으로 열어 RGB, 재질 ID, 램프, SDF(90도), `?synthetic` 모드를 렌더했습니다. 셰이더 컴파일 오류는 없었고, 램프 여덟 행은 최근접 필터 덕분에 서로 섞이지 않았으며, 90도의 SDF 경계는 합성 마스크의 코 돌출을 따라갔습니다. 램프 모드의 화면 맨 아래 줄은 행 0(피부 낮)의 색이었고, 800×513과 600×713 창 모두에서 맵이 정사각형으로 그려졌습니다.

## 산출물과 완료 기준

**산출물.** 의상 레이어별 UV와 평면 베이스 컬러, 위 표를 따르는 라이트맵, 재질별 낮·밤 램프, 9장의 얼굴 마스크와 구운 SDF 맵, 색공간을 맞춘 Blender 머티리얼, 그리고 채널 디버그 뷰 스크린숏 일곱 장입니다. 라이트맵 채널 설계표는 내 캐릭터에 맞게 고친 판을 산출물 폴더에 함께 둡니다.

- [ ] **UV와 베이스 컬러**: 의상 레이어별 UV, 평면적인 베이스 컬러
- [ ] **램프와 라이트맵**: 재질별 램프 행, 채널 설계표
- [ ] **SDF 얼굴 맵**: 마스크 9장 → Python으로 SDF 굽기 → 합친 맵

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰하며 본 장면입니다. 머리카락에는 UV도 하이라이트 텍스처도 없었고, 눈의 하이라이트는 그림 평면에 구워져 있었습니다. 룩의 대부분이 정점 색 붓질에 들어 있어서 셰이더가 다시 쓸 수 있는 데이터가 거의 없었습니다. 룩을 텍스처 채널로 옮겨 두어야 Blender와 웹이 같은 그림을 그립니다.

## 정리

- 공식 자료는 램프(붕괴3rd)와 얼굴 전용 그림자 마스크·동적 라이트맵(원신 보도)까지 말합니다. 라이트맵 채널 해석과 SDF 얼굴 맵은 커뮤니티 추정입니다.
- 라이트맵 채널의 뜻은 표로 고정하고, M4·M5 셰이더는 그 표만 보고 씁니다.
- 재질 ID는 칸 가운데 값으로 저장하고 최근접 필터로 읽어야 램프 행이 섞이지 않습니다.
- SDF 맵은 마스크 SDF의 영점을 이웃끼리 보간해 평균한 임계값입니다. 합성 마스크로 오차를 재고 나서 내 얼굴에 씁니다.
- 색은 sRGB, 데이터는 Non-Color(`NoColorSpace`)입니다. 디버그 뷰는 모두 데이터로 읽어 저장된 값을 그대로 봅니다.

### 다음 학습 (Next Learning)

- 이전: [M2 리깅과 표정, 뼈대·웨이트·셰이프 키](/2026/11/21/hoyo-style-m2-rigging-facial-expression.html)
- 다음: [M4 Blender에서 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m4-toon-shading-outlines-blender.html)
- [HoYo-Style 3D Overview 커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 커리큘럼 제안의 F4 SDF-Face-Shadow-Pipeline과 F3 Toon-Shader-Lab-threejs (시리즈 예정)

## 참고 자료

**[공식]**

- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018 슬라이드. Multi-Channel 2D Ramp

**[공식·보도]**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html), 2021-07-23. 얼굴 전용 그림자 마스크와 동적 라이트맵

**[커뮤니티]** (역분석과 기법. 공식 사양 아님)

- [원신 캐릭터 렌더링 셰이더 분석 재현(Juejin 재게시)](https://juejin.cn/post/7207631397094948920). 라이트맵 채널과 램프 행 추정, 그림은 게임 텍스처라 분석만 참고
- [Adrian Mendez 원신 셰이더 분석(Juejin 재게시)](https://juejin.cn/post/7206577654933569596)
- jplee, [techartnomad, 만화 얼굴 그림자 매핑 생성 렌더링 원리](https://techartnomad.tistory.com/124)
- Yian Chen, [Stylized Facial Shadow Workflow](https://sydianandrewchen.github.io/projects/3-stylized-facial-shadow-workflow)
- cronrpc, [Signed Distance Field](https://cronrpc.github.io/en/posts/signed-distance-field)
- [lilToon SDF 얼굴 그림자 메모](https://scrapbox.io/onigiri-tiken/%E3%80%90Unity%E3%80%91%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%80%E3%83%BC%EF%BC%9AlilToon%E3%81%A7SDF%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E9%A1%94%E5%BD%B1)
- [QuickSDFTool](https://github.com/yeczrtu/QuickSDFTool) (MIT)
- [Anime Shading Plus, Face Shadow Map Creation and Baking Workflow](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html)
- HyeungKun Park, [80.lv, UE5 원신풍 셰이더 브레이크다운](https://80.lv/articles/breakdown-setting-up-a-genshin-impact-style-shader-in-unreal-engine-5). 맵을 직접 저작한 사례

**[비HoYo 공식]**

- three.js [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [DataTexture](https://threejs.org/docs/pages/DataTexture.html)
- [Blender 매뉴얼, glTF 2.0(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html). 데이터 텍스처의 Non-Color 설정
- VRM Consortium, [MToon 1.0 명세](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0)
- Unity Technologies Japan, [Unity-Chan Toon Shader 2.0 README](https://github.com/unity3d-jp/UnityChanToonShaderVer2_Project/blob/master/README.md)
