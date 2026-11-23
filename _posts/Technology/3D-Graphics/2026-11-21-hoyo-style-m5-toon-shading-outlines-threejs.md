---
layout: post
title: "HoYo-Style 3D M5: three.js 커스텀 셰이더로 툰 셰이딩과 외곽선"
date: 2026-11-21 00:06:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, toon-shading, shader, glsl]
published: true
excerpt: "M4의 Blender 룩을 three.js로 옮깁니다. MeshToonMaterial과 OutlineEffect에서 시작해 MToon을 거쳐, 램프·라이트맵·SDF 얼굴 그림자·머리카락 하이라이트를 직접 쓴 GLSL ES 3.0 ShaderMaterial과 두 가지 외곽선(평균 노멀 inverted hull, 깊이·노멀 후처리)까지 구현합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="브라우저 창 안에서 three.js WebGLRenderer가 일반적인 캐릭터 흉상을 툰 셰이딩으로 그리고 있다. 오른쪽 위에서 빛이 들어와 얼굴 왼쪽에 매끈한 경계의 그림자가 지고, 머리카락에는 하이라이트 띠가 있다. 외곽선은 실루엣을 따라 같은 두께로 이어지고, 왼쪽 라벨은 기준 거리 안에서 선 두께가 2.5px이라고 알린다. 창 아래에는 두 카드가 나란히 있다. 왼쪽 카드는 toonShaders.js의 GLSL 조각으로, TOON_FACE가 정의되면 t를 faceLit(L)로 구하는 분기다. 오른쪽 카드는 같은 흉상의 Blender 기준 렌더 m4_light_090.png다. 두 카드 사이에 같은 그림인지 묻는 등호와 물음표가 있다." viewBox="0 0 320 392" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>같은 그림인가 — three.js 렌더를 GLSL 코드, Blender 기준 렌더와 나란히 비교</title>
  <defs>
    <clipPath id="m5-hdr-face">
      <ellipse cx="160" cy="150" rx="30" ry="36"/>
    </clipPath>
    <g id="m5-hdr-char">
      <path d="M110,236 C114,212 134,206 160,206 C186,206 206,212 210,236 Z" fill="currentColor" fill-opacity="0.2"/>
      <rect x="150" y="184" width="20" height="24" fill="currentColor" fill-opacity="0.12"/>
      <rect x="150" y="185" width="20" height="8" fill="currentColor" fill-opacity="0.35"/>
      <ellipse cx="160" cy="150" rx="30" ry="36" fill="currentColor" fill-opacity="0.12"/>
      <path d="M152,104 Q142,150 152,196 L120,196 L120,104 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#m5-hdr-face)"/>
      <path d="M128,148 C125,112 142,100 160,100 C178,100 195,112 192,148 C183,131 172,126 160,127 C148,126 137,131 128,148 Z" fill="currentColor" fill-opacity="0.5"/>
      <path d="M137,117 Q160,106 183,117" fill="none" stroke="var(--accent-color)" stroke-width="2.4" stroke-linecap="round"/>
      <g stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="146" y1="154" x2="152" y2="154"/><line x1="168" y1="154" x2="174" y2="154"/></g>
      <g fill="none" stroke="currentColor" stroke-width="3" stroke-linejoin="round">
        <ellipse cx="160" cy="150" rx="30" ry="36"/>
        <path d="M128,148 C125,112 142,100 160,100 C178,100 195,112 192,148"/>
        <path d="M110,236 C114,212 134,206 160,206 C186,206 206,212 210,236"/>
        <path d="M150,185 L150,206 M170,185 L170,206"/>
      </g>
    </g>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">같은 그림인가?</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">브라우저 렌더를 M4 기준 렌더와 나란히</text>
  <!-- browser window -->
  <rect x="20" y="54" width="280" height="184" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.6"/>
  <path d="M20,76 L20,60 Q20,54 26,54 L294,54 Q300,54 300,60 L300,76 Z" fill="var(--bg-sunken)"/>
  <line x1="20" y1="76" x2="300" y2="76" stroke="currentColor" stroke-width="1.2"/>
  <g fill="currentColor" fill-opacity="0.45"><circle cx="33" cy="65" r="3.5"/><circle cx="45" cy="65" r="3.5"/><circle cx="57" cy="65" r="3.5"/></g>
  <text x="72" y="69" font-size="11" fill="var(--text-light)">three.js · WebGLRenderer</text>
  <use href="#m5-hdr-char"/>
  <circle cx="258" cy="102" r="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <line x1="248" y1="110" x2="226" y2="124" stroke="var(--accent-color)" stroke-width="1.6" stroke-dasharray="3 3"/>
  <text x="28" y="128" font-size="11" font-weight="700" fill="currentColor">선 두께 2.5px</text>
  <text x="28" y="143" font-size="11" fill="currentColor">(기준 거리 안)</text>
  <line x1="106" y1="134" x2="127" y2="146" stroke="currentColor" stroke-width="1.2" stroke-dasharray="2 2"/>
  <!-- GLSL card -->
  <rect x="12" y="256" width="138" height="122" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="20" y="274" font-size="11" font-weight="700" fill="currentColor">toonShaders.js</text>
  <g font-size="11" fill="currentColor" style="font-family: monospace">
    <text x="20" y="296">#ifdef TOON_FACE</text>
    <text x="33" y="312">float t =</text>
    <text x="46" y="328">faceLit(L);</text>
    <text x="20" y="344">#endif</text>
  </g>
  <!-- compare -->
  <text x="160" y="322" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)">=?</text>
  <!-- Blender reference card -->
  <rect x="170" y="256" width="138" height="122" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="178" y="274" font-size="11" font-weight="700" fill="currentColor">Blender 기준 렌더</text>
  <rect x="190" y="282" width="98" height="72" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
  <use href="#m5-hdr-char" transform="translate(239,318) scale(0.42) translate(-160,-160)"/>
  <text x="239" y="370" text-anchor="middle" font-size="11" fill="currentColor">m4_light_090.png</text>
</svg>
<figcaption>M5의 판정 기준은 M4 기준 렌더다. 같은 카메라와 빛 각도로 브라우저 렌더를 찍어, GLSL로 옮긴 룩이 Blender의 룩과 같은지 나란히 놓고 본다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M4 Blender에서 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m4-toon-shading-outlines-blender.html) · 다음: [M6a 몸 동작, 키 포즈·타이밍·이동 루프](/2026/11/21/hoyo-style-m6-character-animation-performance.html)

## 이 모듈에서 할 일

M4에서 만든 룩은 Blender 안에만 있습니다. 웹에서 돌리려면 같은 계산을 셰이더 코드로 다시 써야 합니다. 이 모듈은 캐릭터 트랙(M1~M6b)의 다섯 번째 단계로, 그 일을 세 단계로 나눠 합니다.

1. three.js가 기본 제공하는 `MeshToonMaterial`과 `OutlineEffect`로 시작합니다.
2. 공개 표준 MToon으로 넘어가 그림자 색·림 라이트·외곽선 폭을 표준 파라미터로 다룹니다.
3. 기본 재질로 안 되는 것(라이트맵, 램프 행, SDF 얼굴, 머리카락 띠)이 필요해지면 직접 쓴 `ShaderMaterial`로 갑니다.

외곽선도 두 가지를 만들어 비교합니다. M4에서 구운 평균 노멀을 쓰는 inverted hull과, 깊이·노멀 버퍼로 그리는 후처리 외곽선입니다. 판정 기준은 M4의 기준 렌더입니다. 같은 카메라와 빛 각도로 찍어 나란히 놓습니다.

모든 코드는 `WebGLRenderer` 기준입니다. WebGPU는 필요할 때만 언급합니다.

## 학습 목표

1. `MeshToonMaterial`의 `gradientMap`과 `OutlineEffect`로 최소한의 툰 룩을 띄우고, 이 둘로 할 수 없는 것을 말한다.
2. MToon(three-vrm)이 표준으로 정의하는 툰 파라미터를 알고, 언제 MToon으로 충분하고 언제 직접 써야 하는지 판단한다.
3. three.js `ShaderMaterial`에서 GLSL ES 3.0으로 셰이더를 쓰고, three.js가 앞에 붙여 주는 선언과 색 공간 처리를 설명한다.
4. 램프 조회, 라이트맵 G 보정, SDF 얼굴 그림자, 머리카락 하이라이트 띠를 한 셰이더에서 `#define`으로 나눠 구현한다.
5. 정점 색의 평균 노멀로 미는 inverted hull 외곽선을 화면 픽셀 두께로 그리고, 스키닝까지 따라가게 한다.
6. 깊이·노멀 후처리 외곽선을 구현해 inverted hull과 장단점을 비교한다.

## 개념: 기본 재질에서 직접 쓴 셰이더까지

**`MeshToonMaterial`.** `gradientMap`이 램프입니다. 문서는 이 텍스처의 `minFilter`와 `magFilter`를 `NearestFilter`로 두라고 요구하고, 이 텍스처는 색이 아닌 데이터이므로 `colorSpace`를 `NoColorSpace`로 두라고 적습니다([비HoYo 공식] [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)). 3~5텍셀짜리 1차원 텍스처 하나가 계단 수를 정합니다. 재질마다 다른 그림자 색, 부위별 그림자 성향, 얼굴 전용 그림자는 표현할 수 없습니다.

**`OutlineEffect`.** 렌더 시점에 각 메시를 뒷면(`BackSide`)으로 한 번 더 그려 inverted hull을 만듭니다. 두께와 색은 재질의 `userData.outlineParameters`로 정합니다. 소스 주석은 `WebGPURenderer`에서는 `ToonOutlinePassNode`를 쓰라고 안내합니다([비HoYo 공식] [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js), [예제](https://threejs.org/examples/webgl_materials_toon.html)). 메시의 노멀 방향으로 밀기 때문에 노멀이 쪼개진 모서리에서는 껍데기에 틈이 생길 수 있습니다. M4에서 평균 노멀을 구운 이유가 이것입니다.

**MToon.** 공개 표준 VRM MToon 1.0은 그림자 색(`shadeColorFactor`), 그림자 위치를 옮기는 텍스처(`shadingShiftTexture`), 툰 정도(`shadingToonyFactor`), 매트캡, 파라메트릭 림 라이트, 월드·화면 기준 외곽선 폭(`outlineWidthMode`)을 문서로 정의합니다([비HoYo 공식] [MToon 1.0 명세](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0)). three.js 구현은 MIT 라이선스의 [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)이고, spring bone 2차 움직임도 함께 다룹니다. 캐릭터를 VRM으로 내보낼 수 있다면 대부분의 툰 룩은 여기서 끝납니다. SDF 얼굴 그림자와 재질별 램프 행은 표준에 없습니다.

**직접 쓴 `ShaderMaterial`.** 위 셋으로 안 되는 HoYo풍 장치를 쓰려면 셰이더를 직접 씁니다. 원신·스타레일 캐릭터 셰이더(램프+라이트맵+SDF 얼굴)를 three.js로 옮긴 공개 구현은 찾지 못했습니다. 그래서 공식 발표의 원리, 커뮤니티 분석의 식, 다른 엔진의 공개 셰이더를 근거로 직접 조립합니다.

## 개념: three.js의 GLSL ES 3.0

이 글이 검증한 three.js r187(npm `three@0.187.0`)의 `src/renderers/webgl/WebGLProgram.js`를 읽어 확인한 동작입니다.

- `ShaderMaterial`이면 three.js는 항상 `#version 300 es`를 붙이고, `position`·`normal`·`uv` 속성과 `modelMatrix`·`viewMatrix`·`projectionMatrix`·`normalMatrix`·`cameraPosition`을 미리 선언합니다. 같은 이름을 다시 선언하면 컴파일 오류입니다.
- `glslVersion`을 비워 두면(기본) 프래그먼트 출력 `pc_fragColor`를 선언하고 `gl_FragColor`를 그 이름으로 바꿔 주며, `texture2D` 같은 옛 이름도 `texture`로 바꿉니다. 옛 문법으로 써도 GLSL ES 3.0으로 컴파일됩니다.
- `glslVersion: THREE.GLSL3`이면 출력 선언을 붙이지 않으므로 `out vec4 fragColor;`를 직접 씁니다. 이 글의 캐릭터 셰이더는 이 방식이고, 후처리 셰이더는 기본 방식입니다.
- `color` 속성은 재질의 `vertexColors`가 `true`일 때만 선언됩니다. 이 글은 이름이 겹치지 않도록 구운 평균 노멀을 `aOutline`이라는 이름으로 다시 붙여 직접 선언합니다.
- 색 공간 변환 함수 `linearToOutputTexel`과, 톤 매핑을 켰을 때 `toneMapping`이 정의되어 있습니다. 내장 재질처럼 출력하려면 마지막에 직접 부릅니다.
- 모프 타깃과 스키닝은 재질 종류와 무관하게 메시와 지오메트리를 보고 켜집니다. 다만 `ShaderMaterial`은 정점 셰이더가 `morphtarget_pars_vertex`, `morphtarget_vertex`, `skinning_vertex` 같은 조각을 직접 포함해야 그 값이 정점에 반영됩니다. 조각을 빼먹으면 오류 없이 표정만 사라집니다.

텍스처의 색 공간, 방향, 필터도 M3의 약속대로 맞춥니다. 베이스 컬러와 램프는 색이므로 `SRGBColorSpace`, 라이트맵과 SDF 맵은 데이터이므로 `NoColorSpace`입니다. glTF의 UV로 읽는 맵은 `flipY = false`로 둡니다. 램프는 UV가 아니라 계산한 좌표로 읽으므로 `flipY` 기본값(`true`)을 두어야 v = 0이 이미지 맨 아래 줄, 곧 행 0이 되어 Blender와 행 순서가 같아집니다. 라이트맵은 A가 재질 ID이므로 `NearestFilter`에 밉맵 없이 읽습니다. 램프와 SDF 맵은 `LinearFilter`를 쓰되 밉맵을 끕니다. 램프에 밉맵이 있으면 그림자 경계처럼 좌표가 빠르게 변하는 곳에서 여덟 행이 섞입니다. M4의 Blender 렌더에서 실제로 본 문제입니다.

## 개념: 셰이더가 하는 네 가지 계산

**1. 램프와 라이트맵.** 붕괴3rd 발표가 소개한 램프 셰이딩이 뼈대입니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)). 라이트맵 G를 그림자 가중치로, A를 램프 행으로 읽는 것은 커뮤니티의 추정입니다([커뮤니티] [원신 캐릭터 렌더링 셰이더 분석 재현, Juejin 재게시](https://juejin.cn/post/7207631397094948920)). M3·M4와 같은 식을 씁니다. `t = clamp(max(N·L, 0) × G × 2, 0, 1)`로 램프의 가로 좌표를 정합니다. 재질 ID는 `m = min(3, floor(A × 4))`이고, 낮 행 `m`과 밤 행 `m + 4`의 가운데 `v = (행 + 0.5) / 8`을 읽어 `uNight`로 섞습니다. `uNight`는 기본값이 0(낮)이고, M11의 시간대 표가 이 값을 움직입니다. 다른 분석은 경계를 `smoothstep(0, 0.1, N·L)`로 부드럽게 끊는다고 봅니다([커뮤니티] [Adrian Mendez 분석, Juejin 재게시](https://juejin.cn/post/7206577654933569596)). 이 글에서는 경계의 부드러움을 램프 텍스처의 전이 폭으로 정합니다.

**2. SDF 얼굴 그림자.** 원신 발표 보도는 얼굴에 전용 그림자 마스크와 동적 라이트맵을 쓴다고 전합니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 마스크의 형식은 공식 자료에 없습니다. 커뮤니티는 이것을 각도별 임계값 맵으로 보고, 머리 앞 방향과 빛 방향의 내적을 `(-F·L + 1) / 2`로 바꿔 맵 값과 비교하며, 빛이 반대편이면 맵을 좌우로 뒤집습니다([커뮤니티] [URPSimpleGenshinShaders](https://github.com/NoiRC256/URPSimpleGenshinShaders), 저장소에 게임 유래 얼굴 맵이 들어 있으므로 식만 참고). 엔진에 묶이지 않은 구현으로는 Godot 셰이더가 가장 옮기기 쉽습니다([커뮤니티] [Anime-style face shader](https://godotshaders.com/shader/anime-style-face-shader/), MIT). 이 글은 비교 구조는 그대로 두고 식만 M3의 맵에 맞춥니다. M3의 맵은 그늘지는 빛 각도를 180도로 나눈 값, 곧 **각도에 선형**인 값을 담습니다. 그래서 내적을 그대로 쓰지 않고 `lightAngle = acos(clamp(dot(Fh, Lh), -1, 1)) / π`로 각도를 구해 맵 값과 비교합니다. `lightAngle`이 맵 값보다 크면 그림자입니다. `dot(Rh, Lh) < 0`이면 빛이 캐릭터의 왼쪽에 있으므로 U를 `1 - U`로 뒤집습니다. Fh, Rh, Lh는 머리 앞 벡터, 오른쪽 벡터, 빛 방향을 수평면에 눕혀 정규화한 것입니다.

머리 방향은 M2가 머리 뼈에 붙인 두 엠프티에서 받습니다. glTF에서 `HeadForward`와 `HeadRight`는 `Head` 관절의 자식 노드입니다. 매 프레임 애니메이션을 갱신한 뒤 `F = normalize(HeadForward의 월드 위치 - Head의 월드 위치)`, `R = normalize(HeadRight의 월드 위치 - Head의 월드 위치)`를 계산해 `uHeadForward`, `uHeadRight` 유니폼으로 넘깁니다. 위치의 차이만 쓰므로 Blender와 glTF의 축 변환을 몰라도 됩니다. M2의 시험 리그에서 두 값은 (0, 0, 1)과 (-1, 0, 0)입니다. 캐릭터의 오른쪽이 -X라는 점에 주의합니다.

<figure class="post-figure">
<svg role="img" aria-label="머리를 위에서 내려다본 평면도와 세 칸 비교. 위 칸: 둥근 머리 중심에서 세 벡터가 뻗는다. 머리 앞 벡터 F는 +Z, 오른쪽 벡터 R은 캐릭터의 오른쪽인 -X, 빛 방향을 수평으로 눕힌 Lh는 앞과 오른쪽 사이의 태양을 향한다. 오른쪽 식: 빛 각도는 Fh와 Lh의 내적에 acos를 취해 π로 나눈 값이다. rl은 Rh와 Lh의 내적이고, rl이 0 이상이면 SDF 맵의 U를 그대로, 0보다 작으면 1 빼기 U로 좌우를 뒤집는다. 판정 규칙: SDF 값이 빛 각도보다 크면 밝은 면. 아래 세 칸: 정면 빛은 내적이 1, 빛 각도 0으로 얼굴 전체가 밝다. 캐릭터 오른쪽에서 오는 옆 빛은 내적이 0, 빛 각도 0.5로 빛 쪽 절반이 밝다. 뒤 빛은 내적이 -1, 빛 각도 1로 얼굴 전체가 그늘이다. 범례: 얼굴 전용 그림자 마스크가 있다는 것은 공식·보도, 각도 식과 U 뒤집기는 커뮤니티 추정." viewBox="0 0 320 488" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>SDF 얼굴 그림자 — 머리 방향과 빛 방향으로 빛 각도를 구하고 맵과 비교한다</title>
  <defs>
    <marker id="m5-sdf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m5-sdf-arrow-accent" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
    <clipPath id="m5-sdf-face">
      <ellipse cx="48" cy="362" rx="20" ry="24"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">위에서 본 머리와 얼굴 그림자</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">빛을 수평으로 눕혀 머리 방향과 비교한다</text>
  <!-- plan view -->
  <rect x="8" y="52" width="304" height="200" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="20" y="72" font-size="11" fill="var(--text-light)">위(+Y)에서 내려다봄</text>
  <ellipse cx="64" cy="140" rx="5" ry="9" fill="currentColor" fill-opacity="0.2" stroke="currentColor" stroke-width="1.2"/>
  <ellipse cx="136" cy="140" rx="5" ry="9" fill="currentColor" fill-opacity="0.2" stroke="currentColor" stroke-width="1.2"/>
  <path d="M93,173 L100,186 L107,173 Z" fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-width="1.2"/>
  <circle cx="100" cy="140" r="36" fill="currentColor" fill-opacity="0.22" stroke="currentColor" stroke-width="1.6"/>
  <g fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#m5-sdf-arrow)">
    <line x1="100" y1="140" x2="100" y2="222"/>
    <line x1="100" y1="140" x2="18" y2="140"/>
  </g>
  <line x1="100" y1="140" x2="44" y2="196" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#m5-sdf-arrow-accent)"/>
  <circle cx="30" cy="210" r="8" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="108" y="238" font-size="11" font-weight="700" fill="currentColor">F (+Z) 앞</text>
  <text x="16" y="130" font-size="11" font-weight="700" fill="currentColor">R (−X)</text>
  <text x="32" y="182" font-size="11" font-weight="700" fill="var(--accent-color)">Lh</text>
  <g font-size="11" fill="currentColor">
    <text x="204" y="86" font-size="12" font-weight="700">빛 각도 =</text>
    <text x="204" y="104">acos(Fh · Lh) / π</text>
    <text x="204" y="119">정면 0 · 뒤 1</text>
    <text x="204" y="150" font-size="12" font-weight="700">rl = Rh · Lh</text>
    <text x="204" y="168">rl ≥ 0: U 그대로</text>
    <text x="204" y="184">rl &lt; 0: U 뒤집기</text>
    <text x="204" y="199">(1 − U)</text>
  </g>
  <text x="160" y="272" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">SDF 값 &gt; 빛 각도 → 밝은 면</text>
  <!-- three cases -->
  <g transform="translate(8,0)">
    <rect x="0" y="284" width="96" height="150" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
    <text x="48" y="302" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">정면 빛</text>
    <text x="48" y="317" text-anchor="middle" font-size="11" fill="currentColor">Fh · Lh = 1</text>
    <ellipse cx="48" cy="362" rx="20" ry="24" fill="currentColor" fill-opacity="0.1"/>
    <path d="M28,358 C27,338 36,332 48,332 C60,332 69,338 68,358 C62,348 55,345 48,346 C41,345 34,348 28,358 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="40" y1="366" x2="44" y2="366"/><line x1="52" y1="366" x2="56" y2="366"/></g>
    <ellipse cx="48" cy="362" rx="20" ry="24" fill="none" stroke="currentColor" stroke-width="1.6"/>
    <text x="48" y="404" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">빛 각도 0</text>
    <text x="48" y="420" text-anchor="middle" font-size="11" fill="currentColor">모두 밝음</text>
  </g>
  <g transform="translate(112,0)">
    <rect x="0" y="284" width="96" height="150" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
    <text x="48" y="302" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">옆 빛</text>
    <text x="48" y="317" text-anchor="middle" font-size="11" fill="currentColor">Fh · Lh = 0</text>
    <ellipse cx="48" cy="362" rx="20" ry="24" fill="currentColor" fill-opacity="0.1"/>
    <path d="M45,336 Q53,362 45,388 L70,388 L70,336 Z" fill="currentColor" fill-opacity="0.4" clip-path="url(#m5-sdf-face)"/>
    <path d="M28,358 C27,338 36,332 48,332 C60,332 69,338 68,358 C62,348 55,345 48,346 C41,345 34,348 28,358 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="40" y1="366" x2="44" y2="366"/><line x1="52" y1="366" x2="56" y2="366"/></g>
    <ellipse cx="48" cy="362" rx="20" ry="24" fill="none" stroke="currentColor" stroke-width="1.6"/>
    <circle cx="14" cy="346" r="5" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.8"/>
    <text x="48" y="404" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">빛 각도 0.5</text>
    <text x="48" y="420" text-anchor="middle" font-size="11" fill="currentColor">절반만 밝음</text>
  </g>
  <g transform="translate(216,0)">
    <rect x="0" y="284" width="96" height="150" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
    <text x="48" y="302" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">뒤 빛</text>
    <text x="48" y="317" text-anchor="middle" font-size="11" fill="currentColor">Fh · Lh = −1</text>
    <ellipse cx="48" cy="362" rx="20" ry="24" fill="currentColor" fill-opacity="0.4"/>
    <path d="M28,358 C27,338 36,332 48,332 C60,332 69,338 68,358 C62,348 55,345 48,346 C41,345 34,348 28,358 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="40" y1="366" x2="44" y2="366"/><line x1="52" y1="366" x2="56" y2="366"/></g>
    <ellipse cx="48" cy="362" rx="20" ry="24" fill="none" stroke="currentColor" stroke-width="1.6"/>
    <text x="48" y="404" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">빛 각도 1</text>
    <text x="48" y="420" text-anchor="middle" font-size="11" fill="currentColor">모두 그늘</text>
  </g>
  <!-- legend -->
  <rect x="12" y="444" width="26" height="14" rx="2" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="44" y="455" font-size="11" fill="currentColor">얼굴 전용 그림자 마스크의 존재: 공식·보도</text>
  <rect x="12" y="466" width="26" height="14" rx="2" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="44" y="477" font-size="11" fill="currentColor">각도 식·U 뒤집기·맵 형식: 커뮤니티 추정</text>
</svg>
<figcaption>머리 앞 방향과 수평으로 눕힌 빛 사이의 각도가 빛 각도를 정하고, 오른쪽 벡터와의 내적 부호가 맵을 뒤집을지 정한다. 캐릭터의 오른쪽은 -X다. 식은 공식 사양이 아닌 커뮤니티 추정이다.</figcaption>
</figure>

**3. 머리카락 하이라이트 띠.** 붕괴3rd 발표는 머리카락에 **탄젠트 기반 이방성 조명**과 **지터 노이즈를 넣은 줄무늬 하이라이트**를 쓴다고 밝힙니다([공식] Unite Tokyo 2018, 위 링크). 이 글의 구현은 그 원리를 단순화한 것입니다. 머리카락이 아래로 흐른다고 보고, 아래 방향을 표면에 투영해 탄젠트 `T`로 씁니다. 하프 벡터 `H`와 `T`가 수직에 가까울수록 밝아지는 `sin(T, H)^64`를 계산하고, 좁은 구간만 남겨 띠로 만듭니다. UV의 가로를 64칸으로 나눠 칸마다 `T`를 노멀 쪽으로 조금씩 다르게 밀면, 띠의 가장자리가 가닥처럼 들쭉날쭉해집니다. 띠를 그릴 자리는 라이트맵 B로 가리고, 세기는 라이트맵 R을 곱합니다. M3의 채널 표 그대로입니다. R과 B를 반사광 세기와 마스크로 읽는 것은 커뮤니티 추정입니다([커뮤니티] Juejin 재게시 분석, 위 링크). 비교할 비HoYo 자료로 Unity Toon Shader의 Angel Ring이 있습니다. 이 링은 카메라에서 볼 때 항상 같은 자리에 나타나고 두 번째 UV가 필요합니다([비HoYo 공식] [UTS Angel Ring 문서](https://docs.unity3d.com/Packages/com.unity.toonshader@0.13/manual/AngelRing.html)). 이 글의 띠는 빛 방향에 따라 움직인다는 점이 다릅니다.

**4. 외곽선.** 붕괴3rd 발표의 외곽선은 기하 기반이고 두께를 정점 노멀과 정점 색으로 조절합니다([공식] Unite Tokyo 2018, 위 링크). 이 글의 셰이더는 M4에서 구운 평균 노멀(`aOutline.rgb`)을 클립 공간으로 투영해 **픽셀 단위**로 밀고, `aOutline.a`를 두께 배율로 씁니다. 길티기어 발표는 정점 색이 스키닝을 잘 따라가지 않아 외곽선 노멀을 탄젠트 슬롯에 담는다고 설명합니다([비HoYo 공식] [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)). three.js에서는 셰이더 조각 `skinnormal_vertex`가 `objectNormal`이라는 이름의 벡터를 스키닝하므로, 그 이름에 평균 노멀을 넣고 조각을 부르면 평균 노멀도 뼈를 따라 돕니다. 모프 조각도 같은 자리에 넣어, 눈을 감는 셰이프 키가 걸려도 껍데기가 메시와 같이 움직이게 합니다. 픽셀 두께는 멀리 있는 캐릭터에서 상대적으로 두꺼워지므로, 기준 거리보다 멀면 `기준 거리 / 깊이`로 줄입니다(하한 0.25).

<figure class="post-figure">
<svg role="img" aria-label="외곽선 정점 셰이더의 세 단계와 거리 비교. 1단계 클립 공간으로 투영: 정점과 평균 노멀 aOutline.rgb를 투영해 화면에서의 노멀 방향을 얻는다. 옆 그림은 실루엣 곡선 위 정점에서 바깥으로 뻗은 노멀. 2단계 픽셀 공간에서 정규화하고 이동: 화면 방향 dirPx를 길이 1로 만든 뒤 widthPx 곱하기 aOutline.a 곱하기 거리 배율만큼 민다. 옆 그림은 픽셀 격자 위에서 2.5칸을 가로지르는 화살표. 3단계 clip.w를 곱해 둔다: GPU가 w로 나눠도 이동량은 widthPx 픽셀 그대로 남는다. 옆 그림은 곱하기 w와 나누기 w가 상쇄되는 모습. 아래 칸: 가까운 캐릭터는 깊이 3 이하에서 선 두께 2.5px, 먼 캐릭터는 깊이 6에서 1.25px로 가늘어진다. 거리 배율은 기준 거리 3 나누기 깊이를 0.25에서 1 사이로 자른 값이다. 범례: 기하 기반 외곽선과 정점 색으로 두께를 조절하는 것은 공식 근거." viewBox="0 0 320 582" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>외곽선 정점 셰이더 — 투영, 픽셀 단위 이동, clip.w 보정, 그리고 거리 배율</title>
  <defs>
    <marker id="m5-oln-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m5-oln-arrow-accent" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">외곽선 정점 셰이더의 세 단계</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">평균 노멀 방향으로, 화면에서 픽셀만큼 민다</text>
  <!-- step boxes -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4">
    <rect x="8" y="52" width="304" height="78" rx="4"/>
    <rect x="8" y="144" width="304" height="96" rx="4"/>
    <rect x="8" y="254" width="304" height="80" rx="4"/>
  </g>
  <g fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#m5-oln-arrow)">
    <line x1="160" y1="130" x2="160" y2="143"/>
    <line x1="160" y1="240" x2="160" y2="253"/>
  </g>
  <g fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.4">
    <circle cx="26" cy="72" r="11"/>
    <circle cx="26" cy="164" r="11"/>
    <circle cx="26" cy="274" r="11"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="26" y="76">1</text>
    <text x="26" y="168">2</text>
    <text x="26" y="278">3</text>
  </g>
  <!-- step 1 -->
  <text x="44" y="76" font-size="12" font-weight="700" fill="currentColor">클립 공간으로 투영</text>
  <text x="44" y="98" font-size="11" fill="currentColor">정점과 평균 노멀(aOutline.rgb)</text>
  <text x="44" y="114" font-size="11" fill="currentColor">을 투영해 화면 방향을 얻는다</text>
  <path d="M236,122 Q260,66 300,72" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <circle cx="258" cy="87" r="3" fill="currentColor"/>
  <line x1="258" y1="87" x2="240" y2="70" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#m5-oln-arrow-accent)"/>
  <!-- step 2 -->
  <text x="44" y="168" font-size="12" font-weight="700" fill="currentColor">픽셀 공간에서 정규화·이동</text>
  <text x="44" y="190" font-size="11" fill="currentColor">화면 방향 dirPx를 길이 1로</text>
  <text x="44" y="206" font-size="11" fill="currentColor">만든 뒤 widthPx × aOutline.a</text>
  <text x="44" y="222" font-size="11" fill="currentColor">× 거리 배율만큼 민다</text>
  <g fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.5">
    <rect x="240" y="168" width="14" height="14"/><rect x="254" y="168" width="14" height="14"/><rect x="268" y="168" width="14" height="14"/><rect x="282" y="168" width="14" height="14"/>
    <rect x="240" y="182" width="14" height="14"/><rect x="254" y="182" width="14" height="14"/><rect x="268" y="182" width="14" height="14"/><rect x="282" y="182" width="14" height="14"/>
  </g>
  <circle cx="247" cy="189" r="3" fill="currentColor"/>
  <line x1="247" y1="189" x2="282" y2="189" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#m5-oln-arrow-accent)"/>
  <text x="268" y="214" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">2.5px</text>
  <!-- step 3 -->
  <text x="44" y="278" font-size="12" font-weight="700" fill="currentColor">clip.w를 곱해 둔다</text>
  <text x="44" y="300" font-size="11" fill="currentColor">GPU가 w로 나눠도 이동량은</text>
  <text x="44" y="316" font-size="11" fill="currentColor">widthPx 픽셀 그대로 남는다</text>
  <text x="268" y="282" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" style="font-family: monospace">× w</text>
  <line x1="268" y1="288" x2="268" y2="304" stroke="currentColor" stroke-width="1.6" marker-end="url(#m5-oln-arrow)"/>
  <text x="268" y="322" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" style="font-family: monospace">÷ w</text>
  <!-- near vs far -->
  <rect x="8" y="348" width="304" height="176" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="20" y="368" font-size="12" font-weight="700" fill="currentColor">가까운 캐릭터와 먼 캐릭터</text>
  <g fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-width="2.5">
    <circle cx="90" cy="406" r="18"/>
    <rect x="70" y="428" width="40" height="56" rx="18"/>
  </g>
  <g fill="currentColor" fill-opacity="0.15" stroke="currentColor" stroke-width="1.25">
    <circle cx="230" cy="448" r="9"/>
    <rect x="220" y="459" width="20" height="28" rx="9"/>
  </g>
  <text x="90" y="506" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">깊이 ≤ 3 → 2.5px</text>
  <text x="230" y="506" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">깊이 6 → 1.25px</text>
  <text x="160" y="544" text-anchor="middle" font-size="11" fill="currentColor">거리 배율 = clamp(기준 거리 3 / 깊이, 0.25, 1)</text>
  <!-- legend -->
  <rect x="12" y="556" width="26" height="14" rx="2" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="44" y="567" font-size="11" fill="currentColor">기하 기반 외곽선·정점 색 두께: 공식</text>
</svg>
<figcaption>평균 노멀의 화면 방향으로 정해진 픽셀 수만큼 밀고 clip.w를 곱해 두면 원근 나눗셈 뒤에도 두께가 픽셀 단위로 남는다. 기준 거리보다 멀면 거리 배율이 선을 가늘게 한다. 수치는 이 글 코드의 기본값이다.</figcaption>
</figure>

```mermaid
flowchart TB
    GLB["M2 리그 + M4 굽기를 거친 .glb<br/>COLOR_0 평균 노멀<br/>Head · HeadForward · HeadRight"] --> LD["GLTFLoader"]
    LD --> CL["메시·부모 이름으로 분류<br/>body · face · hair"]
    CL --> TM["createToonMaterial<br/>TOON_FACE · TOON_HAIR 정의로 분기"]
    MAPS["M3 맵 4장<br/>loadToonMaps"] --> TM
    CL --> HO["addOutline<br/>BackSide 껍데기"]
    TM --> UP["매 프레임 믹서 갱신 뒤 updateToonUniforms<br/>빛 방향 · 머리 축 · uNight"]
    HO --> UP
    UP --> RD["렌더"]
    RD --> CMP["M4 기준 렌더와<br/>나란히 비교"]
    LD -.->|"후처리 갈래 · 껍데기 숨김"| PN["노멀 · 깊이 타깃<br/>MeshNormalMaterial 패스"]
    PN --> ED["EdgeShader"]
    ED --> OP["OutputPass"]
    OP --> CMP
```

## 실습 1: Blender에서 웹용으로 내보내기

M4의 스크립트가 저장한 `m4_toon.blend`에는 툰 머티리얼, 외곽선, 평균 노멀이 들어간 캐릭터가 있습니다. M4는 같은 내용을 `m4_character.glb`로도 내보냈습니다. 여기서는 내 캐릭터 파일에서 다시 내보낼 때 빠뜨리기 쉬운 것을 검사하는 함수로 감쌉니다. 웹으로 넘길 것은 메시, 뼈대, 구운 색 속성, 그리고 머리 뼈에 붙인 `HeadForward`·`HeadRight` 엠프티입니다.

1. 캐릭터의 메시·아마추어·두 엠프티를 한 컬렉션(`Character`)에 모읍니다. M2의 스크립트로 만든 리그는 이미 이 컬렉션에 들어 있습니다.
2. 이름에 역할을 넣습니다. 얼굴은 `Face`, 머리카락은 `Hair`가 들어가게 하고, **오브젝트 이름과 메시 데이터 이름을 둘 다** 맞춥니다. three.js 쪽이 이름으로 셰이더 종류를 고르는데, 머티리얼이 둘 이상인 메시는 `GLTFLoader`가 그룹으로 풀면서 그룹에는 오브젝트 이름을, 그 안의 메시에는 메시 데이터 이름을 붙이기 때문입니다. `Head`라는 이름은 머리 뼈만 쓰게 합니다. 같은 이름이 둘이면 `GLTFLoader`가 나중에 읽은 쪽에 `_1`을 붙이므로, 이름으로 찾을 때 엉뚱한 노드가 잡힐 수 있습니다.
3. M3의 맵 `basecolor.png`, `lightmap.png`, `ramp.png`, `face_sdf.png`를 웹 폴더에 둡니다.
4. 아래 스크립트로 내보냅니다. 구운 색 속성이 없는 메시가 있거나 `Head` 뼈, `HeadForward`, `HeadRight` 중 하나라도 빠졌으면 내보내기 전에 멈춥니다. `export_apply=False`라서 Solidify 껍데기는 빠지고 아마추어 스키닝과 셰이프 키는 그대로 나갑니다. `export_morph_animation=False`는 M2에서 본 대로 드라이버가 만드는 모프 채널을 뺍니다.

```python
import sys

import bpy

HEAD_AXES = ("HeadForward", "HeadRight")


def export_character(collection_name, path):
    objs = list(bpy.data.collections[collection_name].all_objects)
    unbaked = [o.name for o in objs if o.type == "MESH" and o.data.color_attributes.active_color is None]
    if unbaked:
        raise RuntimeError(f"bake outline normals first: {unbaked}")
    names = {o.name for o in objs}
    missing = [name for name in HEAD_AXES if name not in names]
    if not any(o.type == "ARMATURE" and "Head" in o.data.bones for o in objs):
        missing.append("Head bone")
    if missing:
        raise RuntimeError(f"head axes missing from '{collection_name}': {missing}")
    bpy.ops.object.select_all(action="DESELECT")
    for obj in objs:
        obj.select_set(True)
    bpy.context.view_layer.objects.active = objs[0]
    bpy.ops.export_scene.gltf(filepath=path, export_format="GLB", use_selection=True,
                              export_apply=False, export_vertex_color="ACTIVE",
                              export_morph_animation=False)


if __name__ == "__main__":
    argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
    export_character(*(argv or ["Character", "character.glb"]))
```

```bash
blender --factory-startup -b m4_toon.blend --python export_character.py -- Character ./web/character.glb
```

Blender 5.3에서 M4의 `m4_toon.blend`에 이 명령을 실행해 `character.glb`를 얻었습니다. `Body`와 `Face` 두 메시에 `COLOR_0`이 실렸고, `Face`에는 모프 타깃 네 개가, 애니메이션에는 `Idle_Sway`(채널 15개)가 들어 있습니다. M4를 거치지 않은 M2의 `m2_rig_test.blend`에 실행하면 "bake outline normals first: ['Body', 'Face']"를 내고 멈춥니다.

## 실습 2: three.js 툰 셰이더와 외곽선

각 코드 블록은 첫 줄에 적힌 이름의 ES 모듈 파일입니다. `three`는 npm 패키지로 설치하고, 애드온은 `three/addons/...`로 불러옵니다.

1. **기본 재질 단계.** 3텍셀 램프로 `MeshToonMaterial`을 만들고, 렌더할 때 `renderer.render` 대신 `createOutlineEffect(renderer).render(scene, camera)`를 부릅니다. 이 단계의 밝기를 M4와 비교하려면 `DirectionalLight`의 `intensity`를 `Math.PI`로 둡니다. `MeshToonMaterial`은 확산광을 π로 나누기 때문입니다. 직접 쓴 셰이더 단계에서는 1로 둡니다.

```js
// toonBasic.js
import * as THREE from 'three';
import { OutlineEffect } from 'three/addons/effects/OutlineEffect.js';

export function makeGradientMap(levels = [80, 170, 255]) {
  const texture = new THREE.DataTexture(new Uint8Array(levels), levels.length, 1, THREE.RedFormat);
  texture.minFilter = THREE.NearestFilter;
  texture.magFilter = THREE.NearestFilter;
  texture.colorSpace = THREE.NoColorSpace;
  texture.generateMipmaps = false;
  texture.needsUpdate = true;
  return texture;
}

export function basicToon(color, gradientMap) {
  const material = new THREE.MeshToonMaterial({ color, gradientMap });
  material.userData.outlineParameters = { thickness: 0.004, color: [0.1, 0.06, 0.08], alpha: 1 };
  return material;
}

export function createOutlineEffect(renderer) {
  return new OutlineEffect(renderer, { defaultThickness: 0.003, defaultColor: [0, 0, 0] });
}
```

{: start="2"}
2. **MToon 단계.** VRM 파일이 없어도 three-vrm의 `MToonMaterial`을 glb의 메시에 직접 붙일 수 있습니다. 그림자 색(`shadeColorFactor`), 툰 정도(`shadingToonyFactor`), 경계 이동(`shadingShiftFactor`), 파라메트릭 림을 표준 파라미터로 줍니다. 매 프레임 `material.update(delta)`를 불러야 UV 애니메이션 같은 재질 애니메이션이 움직입니다. 델타 시간은 `THREE.Timer`에서 받습니다. `timer.update()`를 프레임마다 한 번 부르고 `timer.getDelta()`를 읽습니다. `MToonMaterial`도 확산광을 π로 나누므로 빛의 `intensity`는 `Math.PI`로 둡니다. MToon의 외곽선은 `VRMLoaderPlugin`이 VRM 파일을 읽을 때 메시에 외곽선용 재질을 하나 더 붙여 만듭니다. 재질을 직접 붙이는 이 방법에는 외곽선이 없으므로 아래 5번의 껍데기를 씁니다. 캐릭터를 VRM 파일로 내보냈다면 `GLTFLoader`에 `VRMLoaderPlugin`을 등록하는 것으로 재질, 외곽선, spring bone이 함께 붙습니다.

```js
// mtoon.js
import * as THREE from 'three';
import { MToonMaterial } from '@pixiv/three-vrm';

export function applyMToon(meshes, { map = null, shade = 0xc79eb3 } = {}) {
  const material = new MToonMaterial({
    map,
    shadeColorFactor: new THREE.Color(shade),
    shadingToonyFactor: 0.9,
    shadingShiftFactor: -0.05,
    parametricRimColorFactor: new THREE.Color(0.25, 0.25, 0.3),
    parametricRimFresnelPowerFactor: 5,
  });
  for (const mesh of meshes) mesh.material = material;
  return material;
}

export function startMToonLoop(renderer, scene, camera, material) {
  const timer = new THREE.Timer();
  renderer.setAnimationLoop(() => {
    timer.update();
    material.update(timer.getDelta());
    renderer.render(scene, camera);
  });
}
```

{: start="3"}
3. **셰이더 소스.** 캐릭터 셰이더 하나를 `TOON_FACE`, `TOON_HAIR` 정의로 세 갈래로 나눕니다. 정점 셰이더는 three.js의 모프 조각과 스키닝 조각을 그대로 써서, `SkinnedMesh`와 셰이프 키가 있는 메시에서도 동작합니다. `rampColor`는 M3의 규칙대로 낮 행과 밤 행을 읽어 `uNight`로 섞고, `faceLit`은 위에서 정리한 각도 식입니다. 수평으로 눕힌 빛의 길이가 0에 가까우면(빛이 바로 위나 아래) 정면 빛으로 취급하고, 탄젠트가 정의되지 않는 정수리에서는 임의의 수평 방향을 씁니다.

```js
// toonShaders.js
export const toonVertex = /* glsl */ `
#include <common>
#include <morphtarget_pars_vertex>
#include <skinning_pars_vertex>

out vec2 vUv;
out vec3 vNormalW;
out vec3 vPosW;

void main() {
  #include <morphinstance_vertex>
  #include <skinbase_vertex>
  #include <beginnormal_vertex>
  #include <morphnormal_vertex>
  #include <skinnormal_vertex>
  #include <begin_vertex>
  #include <morphtarget_vertex>
  #include <skinning_vertex>
  vUv = uv;
  vec4 worldPos = modelMatrix * vec4(transformed, 1.0);
  vPosW = worldPos.xyz;
  vNormalW = normalize(mat3(modelMatrix) * objectNormal);
  gl_Position = projectionMatrix * viewMatrix * worldPos;
}
`;

export const toonFragment = /* glsl */ `
#include <common>

uniform sampler2D uBaseMap;
uniform sampler2D uLightMap;
uniform sampler2D uRampMap;
uniform sampler2D uFaceSdf;
uniform float uNight;
uniform vec3 uLightDir;
uniform vec3 uLightColor;
uniform vec3 uHeadForward;
uniform vec3 uHeadRight;
uniform float uFaceSoftness;
uniform vec3 uHairColor;
uniform float uHairShift;
uniform float uHairWidth;

in vec2 vUv;
in vec3 vNormalW;
in vec3 vPosW;
out vec4 fragColor;

const float MATERIALS = 4.0;
const float RAMP_ROWS = 8.0;

vec3 rampColor(float t, float lightmapA) {
  float m = min(MATERIALS - 1.0, floor(lightmapA * MATERIALS));
  vec3 day = texture(uRampMap, vec2(t, (m + 0.5) / RAMP_ROWS)).rgb;
  vec3 night = texture(uRampMap, vec2(t, (m + MATERIALS + 0.5) / RAMP_ROWS)).rgb;
  return mix(day, night, uNight);
}

vec3 flatUnit(vec3 v, vec3 fallback) {
  v.y = 0.0;
  return dot(v, v) > 1e-6 ? normalize(v) : fallback;
}

float faceLit(vec3 L) {
  vec3 fh = flatUnit(uHeadForward, vec3(0.0, 0.0, 1.0));
  vec3 rh = flatUnit(uHeadRight, vec3(-1.0, 0.0, 0.0));
  vec3 lh = flatUnit(L, fh);
  float lightAngle = acos(clamp(dot(fh, lh), -1.0, 1.0)) / PI;
  vec2 uv = vec2(dot(rh, lh) < 0.0 ? 1.0 - vUv.x : vUv.x, vUv.y);
  float threshold = texture(uFaceSdf, uv).r;
  return smoothstep(lightAngle - uFaceSoftness, lightAngle + uFaceSoftness, threshold);
}

float hairBand(vec3 N, vec3 L, vec3 V, float mask) {
  vec3 down = vec3(0.0, -1.0, 0.0);
  vec3 t = down - N * dot(down, N);
  vec3 T = dot(t, t) > 1e-5 ? normalize(t) : vec3(0.0, 0.0, 1.0);
  float strand = floor(vUv.x * 64.0);
  float jitter = fract(sin(strand * 12.9898) * 43758.5453) - 0.5;
  vec3 Ts = normalize(T + N * (uHairShift + jitter * 0.3));
  vec3 H = normalize(L + V);
  float th = dot(Ts, H);
  float spec = pow(sqrt(max(1.0 - th * th, 0.0)), 64.0);
  return smoothstep(1.0 - uHairWidth, 1.0 - uHairWidth + 0.02, spec) * mask;
}

void main() {
  vec3 N = normalize(vNormalW);
  vec3 L = normalize(uLightDir);
  vec3 V = normalize(cameraPosition - vPosW);
  vec4 base = texture(uBaseMap, vUv);
  vec4 lm = texture(uLightMap, vUv);

#ifdef TOON_FACE
  float t = faceLit(L);
#else
  float t = clamp(max(dot(N, L), 0.0) * lm.g * 2.0, 0.0, 1.0);
#endif

  vec3 color = base.rgb * rampColor(t, lm.a) * uLightColor;

#ifdef TOON_HAIR
  color += uHairColor * lm.r * hairBand(N, L, V, lm.b) * step(0.45, t);
#endif

  fragColor = vec4(color, base.a);
#ifdef TONE_MAPPING
  fragColor.rgb = toneMapping(fragColor.rgb);
#endif
  fragColor = linearToOutputTexel(fragColor);
}
`;

export const outlineVertex = /* glsl */ `
#include <common>
#include <morphtarget_pars_vertex>
#include <skinning_pars_vertex>

in vec4 aOutline;
uniform float uOutlineWidthPx;
uniform vec2 uResolution;
uniform float uRefDistance;

void main() {
  #include <morphinstance_vertex>
  #include <skinbase_vertex>
  vec3 objectNormal = normalize(aOutline.xyz * 2.0 - 1.0);
  #include <morphnormal_vertex>
  #include <skinnormal_vertex>
  #include <begin_vertex>
  #include <morphtarget_vertex>
  #include <skinning_vertex>
  vec4 clipPos = projectionMatrix * modelViewMatrix * vec4(transformed, 1.0);
  vec3 viewNormal = normalize(normalMatrix * objectNormal);
  vec2 dirPx = (projectionMatrix * vec4(viewNormal, 0.0)).xy * uResolution;
  dirPx = dot(dirPx, dirPx) > 1e-8 ? normalize(dirPx) : vec2(0.0);
  float distanceScale = clamp(uRefDistance / clipPos.w, 0.25, 1.0);
  float widthPx = uOutlineWidthPx * aOutline.a * distanceScale;
  clipPos.xy += dirPx * widthPx * 2.0 / uResolution * clipPos.w;
  gl_Position = clipPos;
}
`;

export const outlineFragment = /* glsl */ `
uniform vec3 uOutlineColor;
out vec4 fragColor;

void main() {
  fragColor = linearToOutputTexel(vec4(uOutlineColor, 1.0));
}
`;
```

{: start="4"}
4. **재질, 맵, 유니폼 갱신.** 함수마다 맡은 약속이 하나씩 있습니다.

   - `loadToonMaps`는 맵 네 장을 M3의 약속대로 읽습니다. 색 공간, `flipY`, 필터, 밉맵 설정이 여기 한곳에 있습니다.
   - `kindOf`는 메시 이름과 부모 이름으로 셰이더 종류를 고릅니다.
   - `findHeadAxes`는 `Head`, `HeadForward`, `HeadRight` 노드를 찾고, 하나라도 없으면 멈춥니다.
   - `updateToonUniforms`는 세 노드의 월드 행렬을 `updateWorldMatrix(true, false)`로 갱신한 뒤 위치를 읽습니다. 믹서를 갱신한 바로 그 프레임의 포즈가 유니폼에 들어가므로 얼굴 그림자가 한 프레임 늦지 않습니다. 빛 방향은 `DirectionalLight`의 위치에서 타깃을 뺀 월드 방향입니다.
   - `aimSun`은 M4의 `aim_sun`과 같은 규칙으로 빛을 놓습니다. 0도가 정면이고, 각도가 커지면 빛이 캐릭터의 오른쪽(-X)으로 돕니다.

   M4와 맞추려면 빛의 `intensity`를 1로 둡니다. Blender에서 Sun 세기 π가 정면 값 1이었고, 이 셰이더는 `N·L`을 그대로 쓰기 때문입니다. 라이트맵은 알파에 데이터를 담은 PNG입니다. 이 글의 검증(Chrome)에서는 `TextureLoader`로 읽은 R·G·B·A가 원본 바이트와 모두 같았습니다. 다른 환경에서 알파가 작은 픽셀의 값이 달라져 보이면 `ImageBitmapLoader`에 `premultiplyAlpha: 'none'` 옵션을 주거나 재질 ID를 별도 텍스처로 뺍니다.

```js
// toonMaterial.js
import * as THREE from 'three';
import { toonVertex, toonFragment } from './toonShaders.js';

const KIND_DEFINES = { body: {}, face: { TOON_FACE: '' }, hair: { TOON_HAIR: '' } };

export function kindOf(mesh) {
  const names = `${mesh.name} ${mesh.parent?.name ?? ''}`;
  return /face/i.test(names) ? 'face' : /hair/i.test(names) ? 'hair' : 'body';
}

export function createToonMaterial({ kind = 'body', baseMap, lightMap, rampMap, faceSdf = null }) {
  return new THREE.ShaderMaterial({
    glslVersion: THREE.GLSL3,
    defines: { ...KIND_DEFINES[kind] },
    vertexShader: toonVertex,
    fragmentShader: toonFragment,
    uniforms: {
      uBaseMap: { value: baseMap },
      uLightMap: { value: lightMap },
      uRampMap: { value: rampMap },
      uFaceSdf: { value: faceSdf },
      uNight: { value: 0 },
      uLightDir: { value: new THREE.Vector3(0, 1, 1).normalize() },
      uLightColor: { value: new THREE.Color(1, 1, 1) },
      uHeadForward: { value: new THREE.Vector3(0, 0, 1) },
      uHeadRight: { value: new THREE.Vector3(-1, 0, 0) },
      uFaceSoftness: { value: 0.02 },
      uHairColor: { value: new THREE.Color(0.35, 0.3, 0.3) },
      uHairShift: { value: 0 },
      uHairWidth: { value: 0.04 },
    },
  });
}

export async function loadToonMaps(dir = '.') {
  const loader = new THREE.TextureLoader();
  async function load(name, { color = false, flipY = false, filter = null } = {}) {
    const texture = await loader.loadAsync(`${dir}/${name}`);
    texture.flipY = flipY;
    texture.colorSpace = color ? THREE.SRGBColorSpace : THREE.NoColorSpace;
    if (filter) {
      texture.minFilter = texture.magFilter = filter;
      texture.generateMipmaps = false;
    }
    return texture;
  }
  const [baseMap, lightMap, faceSdf, rampMap] = await Promise.all([
    load('basecolor.png', { color: true }),
    load('lightmap.png', { filter: THREE.NearestFilter }),
    load('face_sdf.png', { filter: THREE.LinearFilter }),
    load('ramp.png', { color: true, flipY: true, filter: THREE.LinearFilter }),
  ]);
  return { baseMap, lightMap, faceSdf, rampMap };
}

export function findHeadAxes(root) {
  const head = {
    origin: root.getObjectByName('Head'),
    forward: root.getObjectByName('HeadForward'),
    right: root.getObjectByName('HeadRight'),
  };
  const missing = Object.keys(head).filter((key) => !head[key]);
  if (missing.length) throw new Error(`head axes missing: ${missing} (M2 rig: Head, HeadForward, HeadRight)`);
  return head;
}

export function aimSun(light, yawDeg, elevationDeg = 35, distance = 5) {
  const yaw = THREE.MathUtils.degToRad(yawDeg);
  const elevation = THREE.MathUtils.degToRad(elevationDeg);
  light.position
    .set(-Math.sin(yaw) * Math.cos(elevation), Math.sin(elevation), Math.cos(yaw) * Math.cos(elevation))
    .multiplyScalar(distance)
    .add(light.target.position);
}

const origin = new THREE.Vector3();
const forward = new THREE.Vector3();
const right = new THREE.Vector3();
const lightPos = new THREE.Vector3();
const targetPos = new THREE.Vector3();

function worldPosition(node, out) {
  node.updateWorldMatrix(true, false);
  return out.setFromMatrixPosition(node.matrixWorld);
}

export function updateToonUniforms(materials, light, head, night) {
  worldPosition(head.origin, origin);
  worldPosition(head.forward, forward).sub(origin).normalize();
  worldPosition(head.right, right).sub(origin).normalize();
  worldPosition(light, lightPos);
  worldPosition(light.target, targetPos);
  for (const material of materials) {
    const u = material.uniforms;
    u.uLightDir.value.subVectors(lightPos, targetPos).normalize();
    u.uLightColor.value.copy(light.color).multiplyScalar(light.intensity);
    u.uHeadForward.value.copy(forward);
    u.uHeadRight.value.copy(right);
    if (night !== undefined) u.uNight.value = night; // 넘기지 않으면 M11이 넣은 값을 그대로 둔다
  }
}
```

{: start="5"}
5. **inverted hull 외곽선.** 원래 메시와 지오메트리를 공유하는 껍데기 메시를 자식으로 붙입니다. 스키닝된 메시면 같은 뼈대에 묶습니다. 모프 타깃이 있으면 껍데기가 원래 메시의 `morphTargetInfluences` 배열을 그대로 가리키게 합니다. 껍데기가 자기 배열을 따로 가지면 표정이 바뀔 때 선만 제자리에 남습니다. 픽셀 두께를 계산하려면 셰이더가 실제 그리기 버퍼 크기를 알아야 하므로, 크기가 바뀔 때마다 `updateOutlineResolution`을 부릅니다.

```js
// outline.js
import * as THREE from 'three';
import { outlineVertex, outlineFragment } from './toonShaders.js';

export function createOutlineMaterial({ widthPx = 2.5, color = 0x1a1016, refDistance = 3 } = {}) {
  return new THREE.ShaderMaterial({
    glslVersion: THREE.GLSL3,
    vertexShader: outlineVertex,
    fragmentShader: outlineFragment,
    side: THREE.BackSide,
    uniforms: {
      uOutlineWidthPx: { value: widthPx },
      uOutlineColor: { value: new THREE.Color(color) },
      uResolution: { value: new THREE.Vector2(1, 1) },
      uRefDistance: { value: refDistance },
    },
  });
}

export function addOutline(mesh, material) {
  const geometry = mesh.geometry;
  const baked = geometry.getAttribute('aOutline') ?? geometry.getAttribute('color');
  if (!baked) throw new Error(`${mesh.name}: no baked outline normal (COLOR_0) found`);
  geometry.setAttribute('aOutline', baked);
  const hull = mesh.isSkinnedMesh
    ? new THREE.SkinnedMesh(geometry, material)
    : new THREE.Mesh(geometry, material);
  if (mesh.isSkinnedMesh) hull.bind(mesh.skeleton, mesh.bindMatrix);
  if (mesh.morphTargetInfluences) {
    hull.morphTargetInfluences = mesh.morphTargetInfluences;
    hull.morphTargetDictionary = mesh.morphTargetDictionary;
  }
  hull.name = `${mesh.name}_outline`;
  mesh.add(hull);
  return hull;
}

export function updateOutlineResolution(renderer, material) {
  renderer.getDrawingBufferSize(material.uniforms.uResolution.value);
}
```

{: start="6"}
6. **후처리 외곽선.** 장면을 `MeshNormalMaterial`로 한 번 더 그려 노멀과 깊이를 텍스처에 받고, 화면 공간에서 이웃 네 픽셀과 비교해 깊이가 끊기거나 노멀이 꺾이는 곳에 선을 긋습니다. 깊이 차이는 중심 깊이로 나눠 거리에 덜 민감하게 합니다. 이 방식을 쓸 때는 inverted hull 껍데기를 숨깁니다. 노멀 패스의 `overrideMaterial`이 껍데기까지 그리기 때문입니다. 후처리 외곽선은 커뮤니티 구현에서도 inverted hull의 대안으로 쓰입니다([커뮤니티] [three-js-toon-shader](https://github.com/manbust/three-js-toon-shader), [three.js 포럼 글](https://discourse.threejs.org/t/custom-toon-shader-in-three-js/88273)). 원신의 흰 테두리 빛도 프레넬이 아니라 깊이 텍스처에 Sobel 필터를 건 후처리라는 분석이 있습니다([커뮤니티] Adrian Mendez 분석, 위 링크).

```js
// postOutline.js
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

const EdgeShader = {
  uniforms: {
    tDiffuse: { value: null },
    tNormal: { value: null },
    tDepth: { value: null },
    uTexel: { value: new THREE.Vector2() },
    cameraNear: { value: 0.1 },
    cameraFar: { value: 100 },
    uDepthThreshold: { value: 0.03 },
    uNormalThreshold: { value: 0.4 },
    uLineColor: { value: new THREE.Color(0x1a1016) },
  },
  vertexShader: /* glsl */ `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: /* glsl */ `
    #include <packing>
    uniform sampler2D tDiffuse;
    uniform sampler2D tNormal;
    uniform sampler2D tDepth;
    uniform vec2 uTexel;
    uniform float cameraNear;
    uniform float cameraFar;
    uniform float uDepthThreshold;
    uniform float uNormalThreshold;
    uniform vec3 uLineColor;
    varying vec2 vUv;

    float viewDepth(vec2 uv) {
      return -perspectiveDepthToViewZ(texture(tDepth, uv).x, cameraNear, cameraFar);
    }

    void main() {
      float d0 = viewDepth(vUv);
      vec3 n0 = texture(tNormal, vUv).xyz * 2.0 - 1.0;
      vec2 offsets[4] = vec2[](vec2(1.0, 0.0), vec2(-1.0, 0.0), vec2(0.0, 1.0), vec2(0.0, -1.0));
      float depthEdge = 0.0;
      float normalEdge = 0.0;
      for (int i = 0; i < 4; i++) {
        vec2 uv = vUv + offsets[i] * uTexel;
        depthEdge = max(depthEdge, abs(viewDepth(uv) - d0) / d0);
        normalEdge = max(normalEdge, 1.0 - dot(n0, texture(tNormal, uv).xyz * 2.0 - 1.0));
      }
      float edge = max(step(uDepthThreshold, depthEdge), step(uNormalThreshold, normalEdge));
      vec4 color = texture(tDiffuse, vUv);
      gl_FragColor = vec4(mix(color.rgb, uLineColor, edge), color.a);
    }
  `,
};

export function createPostOutline(renderer, scene, camera) {
  const size = renderer.getDrawingBufferSize(new THREE.Vector2());
  const normalTarget = new THREE.WebGLRenderTarget(size.x, size.y, {
    depthTexture: new THREE.DepthTexture(size.x, size.y),
  });
  const normalMaterial = new THREE.MeshNormalMaterial();
  const composer = new EffectComposer(renderer);
  const edgePass = new ShaderPass(EdgeShader);
  composer.addPass(new RenderPass(scene, camera));
  composer.addPass(edgePass);
  composer.addPass(new OutputPass());
  edgePass.uniforms.tNormal.value = normalTarget.texture;
  edgePass.uniforms.tDepth.value = normalTarget.depthTexture;

  function setSize(width, height) {
    composer.setSize(width, height);
    renderer.getDrawingBufferSize(size);
    normalTarget.setSize(size.x, size.y);
  }

  function render() {
    const u = edgePass.uniforms;
    u.cameraNear.value = camera.near;
    u.cameraFar.value = camera.far;
    u.uTexel.value.set(1 / normalTarget.width, 1 / normalTarget.height);
    scene.overrideMaterial = normalMaterial;
    renderer.setRenderTarget(normalTarget);
    renderer.render(scene, camera);
    renderer.setRenderTarget(null);
    scene.overrideMaterial = null;
    composer.render();
  }

  return { render, setSize };
}
```

{: start="7"}
7. **조립.** 메시를 먼저 모은 뒤 재질을 바꿉니다. 순회하면서 껍데기를 자식으로 붙이면 순회가 그 껍데기까지 방문하기 때문입니다. 카메라는 M4의 스크립트가 출력한 값(위치 (0, 0.835, 3.149), 화각 39.6도)으로 둡니다. 내 캐릭터에서는 M4가 출력한 값으로 바꿉니다. 패널에서 외곽선을 inverted hull, 후처리, 없음으로 바꾸고, 빛 각도와 `uNight`를 움직입니다. 후처리와 없음 구성에서는 껍데기를 숨깁니다. 렌더 루프의 순서는 믹서 갱신, 유니폼 갱신, 렌더입니다. 창 크기가 바뀌면 후처리 쪽 렌더 타깃도 `post.setSize`로 맞춥니다.

```js
// main.js
import * as THREE from 'three';
import GUI from 'three/addons/libs/lil-gui.module.min.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { aimSun, createToonMaterial, findHeadAxes, kindOf, loadToonMaps, updateToonUniforms } from './toonMaterial.js';
import { createOutlineMaterial, addOutline, updateOutlineResolution } from './outline.js';
import { createPostOutline } from './postOutline.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(39.6, window.innerWidth / window.innerHeight, 0.1, 100);
camera.position.set(0, 0.835, 3.149);
camera.lookAt(0, 0.835, 0);
const sun = new THREE.DirectionalLight(0xffffff, 1);
sun.target.position.set(0, 0.835, 0);
scene.add(sun, sun.target);

const maps = await loadToonMaps('.');

const gltf = await new GLTFLoader().loadAsync('character.glb');
scene.add(gltf.scene);
const head = findHeadAxes(gltf.scene);
const mixer = new THREE.AnimationMixer(gltf.scene);
if (gltf.animations[0]) mixer.clipAction(gltf.animations[0]).play();

const outlineMaterial = createOutlineMaterial({ widthPx: 2.5 });
const meshes = [];
gltf.scene.traverse((obj) => obj.isMesh && meshes.push(obj));
const toonMaterials = meshes.map((mesh) => (mesh.material = createToonMaterial({ kind: kindOf(mesh), ...maps })));
const hulls = meshes.map((mesh) => addOutline(mesh, outlineMaterial));
const post = createPostOutline(renderer, scene, camera);

const state = { outline: 'hull', yaw: 45, night: 0, play: true };
const gui = new GUI({ title: 'M5 toon' });
gui.add(state, 'outline', ['hull', 'post', 'none']).name('외곽선');
gui.add(state, 'yaw', -180, 180, 1).name('빛 각도');
gui.add(state, 'night', 0, 1, 0.01).name('uNight');
gui.add(state, 'play').name('클립 재생');

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
  post.setSize(window.innerWidth, window.innerHeight);
});

const timer = new THREE.Timer();
renderer.setAnimationLoop(() => {
  timer.update();
  mixer.update(state.play ? timer.getDelta() : 0);
  aimSun(sun, state.yaw);
  updateToonUniforms(toonMaterials, sun, head, state.night);
  updateOutlineResolution(renderer, outlineMaterial);
  for (const hull of hulls) hull.visible = state.outline === 'hull';
  if (state.outline === 'post') post.render();
  else renderer.render(scene, camera);
});
```

{: start="8"}
8. **M4와 비교.** 카메라와 빛의 규칙이 M4와 같으므로, 패널의 빛 각도를 0·45·90·135로 두고 찍은 스크린샷 네 장을 `m4_light_000.png`부터 `m4_light_135.png`까지의 기준 렌더 옆에 놓습니다. `uNight`를 1로 올린 화면은 `m4_night.png`와 비교합니다. 차이가 나면 먼저 색 공간과 `flipY`를, 다음으로 빛의 세기를 의심합니다. 다른 물체가 드리우는 그림자는 M4에만 있습니다. 이 셰이더는 그림자 맵을 읽지 않기 때문입니다.

## inverted hull과 후처리 외곽선 비교

| 기준 | inverted hull(평균 노멀) | 깊이·노멀 후처리 |
| --- | --- | --- |
| 비용 | 메시마다 그리기 한 번 추가 | 메시 수와 무관, 화면 해상도에 비례하는 전체 화면 패스 + 노멀 패스 |
| 두께·색 제어 | 정점 색 A로 부위별 두께, 재질별 색 | 화면 전체에 같은 규칙, 캐릭터별 제어가 어려움 |
| 안쪽 선 | 오목한 곳에서 우연히 생기거나 생기지 않음 | 깊이·노멀이 꺾이는 곳마다 생김 |
| 실패 모드 | 쪼개진 노멀에서 틈(평균 노멀로 해결), 얇은 부위 관통 | 촘촘한 메시·식생에서 노이즈, 문턱값 조정 필요 |
| 근거 | [공식] 붕괴3rd 기하 기반 외곽선 | [공식] 붕괴3rd 화면 공간 외곽선 |

붕괴3rd 발표가 두 방식을 함께 쓴다고 밝힌 것처럼, 실무에서는 캐릭터 실루엣을 inverted hull로, 장면 전체의 안쪽 선을 후처리로 나누는 조합도 가능합니다.

**검증 결과.** 이 글의 코드 블록을 그대로 뽑아 실행했습니다. 입력은 M2의 리그에 M4의 굽기를 거쳐 위 스크립트로 내보낸 `character.glb`와, M3 스크립트로 만든 합성 맵 네 장입니다. 환경은 헤드리스 Chrome(SwiftShader WebGL2), three.js r187, three-vrm 3.5.5입니다. 네 가지 구성(`MeshToonMaterial`+`OutlineEffect`, `MToonMaterial`, 직접 쓴 셰이더+inverted hull, 후처리 외곽선)을 렌더했고, 셰이더 컴파일·링크 오류와 콘솔 경고는 0건이었습니다.

- **M4와 비교.** M4와 같은 카메라로 320픽셀 정사각형에 렌더해 그림자 경계의 위치를 쟀습니다. 몸의 경계는 빛 0·45·90도에서 네 재질 행 모두 M4와 0.4도 안에서 같았습니다. 천 행의 경계 방위각은 M4가 57.3·13.6·-30.5도, 이 셰이더가 57.5·13.3·-30.9도입니다. 얼굴의 SDF 경계는 빛 45·90·135도에서 M4와 1.5도 안에서 같았고, 맵에서 그 빛 각도에 그늘지는 자리를 지났습니다. 밝은 면의 픽셀 값은 네 행 모두 M4와 같았고, `uNight = 1`의 밤 행도 같았습니다.
- **머리 축.** 빛을 45도에 두고 머리 뼈를 Y축으로 -90·-45·0·45·90도 돌렸습니다. 유니폼으로 계산한 빛 각도는 45(좌우 뒤집힘)·0·45·90·135도였고, 화면의 그림자 경계는 맵의 44.9도·경계 없음·44.9·89.6·134.4도 자리에 있었습니다. -90도에서는 밝은 쪽이 캐릭터의 왼쪽으로 넘어갔습니다. `Idle_Sway`를 고개 드는 키(20/24초)로 옮기고 같은 프레임에 유니폼을 갱신하자 `uHeadForward`가 8.00도 기울었습니다.
- **모프 타깃.** `Blink_L`과 `Blink_R`을 1로 올리자 얼굴 메시와 껍데기 양쪽에서 픽셀이 바뀌었습니다. 시험 맵은 띠마다 단색이라 정점이 움직여도 색이 변하지 않습니다. 그래서 이 검사에서만 체크무늬 베이스 맵과, 깊이를 색으로 내는 조각 셰이더를 썼습니다. 클립을 재생하는 중에 넣은 모프 값 0.7도 믹서 갱신 뒤에 그대로였습니다.
- **이름 분류.** `Face`에 머티리얼 슬롯을 하나 더 넣고 메시 데이터 이름을 `FaceMesh`로 바꿔 내보내자, `GLTFLoader`는 그룹 `Face` 아래에 `FaceMesh`와 `FaceMesh_1` 메시를 만들었습니다. `kindOf`는 부모 이름을 보고 둘 다 얼굴로 분류했습니다.
- **기본 재질과 MToon.** 빛의 `intensity`가 `Math.PI`일 때 `MeshToonMaterial`의 밝은 면은 재질 색 (230, 217, 204)와 같았고, `MToonMaterial`의 밝은 면은 베이스 컬러 (235, 225, 215)와 같았습니다. `intensity`가 1이면 각각 (137, 129, 121)과 (141, 134, 128)로 어두워집니다.
- **머리카락과 외곽선.** M2의 시험 리그에는 머리카락 메시가 없어서 머리 구에 머리카락 분기를 입혔고, 들쭉날쭉한 하이라이트 띠가 나타났습니다. inverted hull은 320픽셀 렌더에서 실루엣을 따라 2픽셀 폭의 선을 그렸습니다. 실루엣까지의 깊이가 약 3.15로 기준 거리 3보다 조금 멀어서, 계산상 2.5픽셀이 약 2.4픽셀로 줄어드는 자리입니다. `main.js` 페이지에서 패널로 후처리와 없음 구성으로 바꾸는 것도 확인했습니다.

## 산출물과 완료 기준

**산출물.** `toonShaders.js`를 포함한 위 모듈들, 내 캐릭터를 불러 세 구성으로 전환해 보는 페이지, M4 기준 렌더와 같은 카메라·빛으로 찍은 비교 스크린샷 세트(구성별로 빛 4각도). M4 기준 렌더가 320×320이므로 비교할 때는 `renderer.setSize(320, 320)`처럼 정사각형으로 찍어야 가로 구도가 맞습니다. 머리카락 하이라이트를 켜고 끄며 비교하려면 이름에 `Hair`가 든 메시가 있어야 하고, 같은 장면에서 `uHairColor`를 0으로 두면 하이라이트 층만 꺼집니다.

- [ ] **기본 재질 단계**: `MeshToonMaterial` + `OutlineEffect`, 이어서 three-vrm의 MToon
- [ ] **커스텀 셰이더**: 램프·라이트맵·SDF 얼굴·머리카락 하이라이트
- [ ] **외곽선 비교**: inverted hull vs 후처리, M4 기준 렌더와 나란히 비교

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 검토했을 때, 실행 중인 앱에는 툰 머티리얼도 외곽선도 없었습니다. 캐릭터는 캡슐과 구에 기본 재질을 입힌 모양이었습니다. Blender에서 다듬은 룩이 웹에 한 번도 도착하지 않은 것입니다. 이 모듈의 비교 스크린샷은 그 간극을 매번 눈으로 확인하게 만드는 장치입니다.

## 정리

- `MeshToonMaterial`과 `OutlineEffect`로 시작하고, MToon으로 충분하지 않을 때만 직접 쓴 셰이더로 간다.
- three.js `ShaderMaterial`은 GLSL ES 3.0으로 컴파일되며, `GLSL3`을 지정하면 출력 변수를 직접 선언하고 `linearToOutputTexel`로 색 공간을 맞춘다.
- 램프·기하 기반 외곽선·이방성 머리카락 하이라이트는 [공식] 원리이고, 라이트맵 채널 해석과 SDF 얼굴 식은 [커뮤니티] 추정이다.
- 외곽선은 평균 노멀을 `skinnormal_vertex`로 스키닝하고 픽셀 단위로 민다. 기준 거리 안에서는 두께가 화면에서 일정하다.
- 램프 행, 재질 ID, SDF의 각도 식, 머리 축은 M2·M3·M4와 같은 약속을 쓴다. 약속이 같아야 M4의 기준 렌더와 그림자 경계가 겹친다.
- inverted hull은 제어가 쉽고, 후처리는 안쪽 선을 잘 잡는다. 판정은 M4 기준 렌더와 나란히 놓고 한다.

### 다음 학습 (Next Learning)

- 이전: [M4 Blender에서 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m4-toon-shading-outlines-blender.html)
- 다음: [M6a 몸 동작, 키 포즈·타이밍·이동 루프](/2026/11/21/hoyo-style-m6-character-animation-performance.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보: Toon-Shader-Lab-threejs(MeshToonMaterial에서 MToon, GLSL·TSL까지), Outline-Techniques(외곽선 방식 비교)

## 참고 자료

**[공식] 호요버스·miHoYo 발표**

- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018. [녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)

**[공식·보도]**

- 패미통, [원신 GDC 2021 발표 리포트](https://www.famitsu.com/news/202107/23228135.html)

**[커뮤니티]** (추정이며 공식 사양이 아님)

- [원신 캐릭터 렌더링 셰이더 분석 재현, Juejin 재게시](https://juejin.cn/post/7207631397094948920)(글의 그림은 게임 텍스처이므로 분석만 참고)
- [Adrian Mendez 원신 셰이더 분석, Juejin 재게시](https://juejin.cn/post/7206577654933569596)
- [Anime-style face shader (Godot)](https://godotshaders.com/shader/anime-style-face-shader/)
- [three-js-toon-shader](https://github.com/manbust/three-js-toon-shader), [three.js 포럼, Custom toon shader](https://discourse.threejs.org/t/custom-toon-shader-in-three-js/88273)
- 게임 유래 텍스처 포함, 식만 참고: [URPSimpleGenshinShaders](https://github.com/NoiRC256/URPSimpleGenshinShaders)

**[비HoYo 공식]**

- three.js: [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js), [OutlineEffect 예제](https://threejs.org/examples/webgl_materials_toon.html)
- VRM: [MToon 1.0 명세](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0), [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)
- Unity: [UTS Angel Ring 문서](https://docs.unity3d.com/Packages/com.unity.toonshader@0.13/manual/AngelRing.html)
- Arc System Works: [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)

**찾지 못한 것.** 원신·스타레일 캐릭터 셰이더의 three.js 이식 구현, 호요버스의 머리카락 하이라이트 식과 외곽선 폭 값, 얼굴 그림자 마스크 형식에 대한 공식 사양, 스타레일·ZZZ 렌더링을 다룬 공식 기술 발표.
