---
layout: post
title: "HoYo-Style 3D M4: Blender에서 툰 셰이딩과 외곽선"
date: 2026-11-21 00:05:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, toon-shading, shader]
published: true
excerpt: "M2의 리그와 M3에서 그린 램프·라이트맵·SDF 얼굴 맵을 EEVEE 노드 그룹으로 조립하고, Solidify inverted hull 외곽선과 평균 노멀 굽기까지 Blender Python 스크립트 하나로 만듭니다. 빛을 돌린 기준 렌더 세트는 M5에서 three.js로 옮길 때의 정답지가 됩니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="일반적인 캐릭터 얼굴 하나를 비스듬히 누운 세 장의 층으로 분해한 그림. 맨 아래 1층은 베이스 컬러로, 평면 색만 칠해져 있다. 가운데 2층은 셰이딩으로, 목과 어깨에는 램프로 딱 끊은 그림자가, 얼굴에는 매끈한 곡선 경계의 SDF 얼굴 그림자가 있다. 램프는 공식 근거, SDF 형식은 커뮤니티 추정으로 표시했다. 맨 위 3층은 노멀을 뒤집은 inverted hull 외곽선 껍데기로, 다른 층보다 조금 더 떨어져 떠 있고 기하 기반 외곽선은 공식 근거로 표시했다. 아래에는 Shader 입력을 Color 출력으로 바꾸는 EEVEE 전용 Shader to RGB 노드 아이콘이 있고, 화살표가 2층 셰이딩으로 이어진다." viewBox="0 0 320 412" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>얼굴 하나를 베이스 컬러, 셰이딩, 외곽선 껍데기 세 층으로 나눈 분해도</title>
  <defs>
    <marker id="m4-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="m4-hdr-face">
      <ellipse cx="55" cy="52" rx="24" ry="28"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">얼굴 하나를 층으로 나누면</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">베이스 위에 셰이딩, 맨 위에 외곽선 껍데기</text>
  <!-- exploded-view guides (drawn first, planes cover them) -->
  <g stroke="currentColor" stroke-width="1" stroke-opacity="0.5" stroke-dasharray="3 3">
    <line x1="20.5" y1="131" x2="20.5" y2="333"/>
    <line x1="180" y1="54" x2="180" y2="256"/>
    <line x1="70" y1="54" x2="70" y2="256"/>
    <line x1="130.5" y1="131" x2="130.5" y2="333"/>
  </g>
  <!-- layer 1: base color -->
  <g transform="matrix(1 0 -0.45 0.7 70 256)">
    <rect width="110" height="110" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
    <path d="M28,104 C30,94 42,92 55,92 C68,92 80,94 82,104 Z" fill="currentColor" fill-opacity="0.2"/>
    <rect x="48" y="78" width="14" height="16" fill="currentColor" fill-opacity="0.12"/>
    <ellipse cx="55" cy="52" rx="24" ry="28" fill="currentColor" fill-opacity="0.12"/>
    <path d="M30,50 C28,24 41,16 55,16 C69,16 82,24 80,50 C73,38 65,34 55,35 C45,34 37,38 30,50 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="45" y1="56" x2="50" y2="56"/><line x1="60" y1="56" x2="65" y2="56"/></g>
  </g>
  <!-- layer 2: shading (ramp-cut shadow + SDF face shadow) -->
  <g transform="matrix(1 0 -0.45 0.7 70 164)">
    <rect width="110" height="110" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
    <g fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.45" stroke-dasharray="2 3">
      <ellipse cx="55" cy="52" rx="24" ry="28"/>
      <path d="M28,104 C30,94 42,92 55,92 C68,92 80,94 82,104"/>
      <path d="M48,80 L48,93 M62,80 L62,93"/>
    </g>
    <path d="M62,18 Q51,52 62,86 L84,86 L84,18 Z" fill="currentColor" fill-opacity="0.38" clip-path="url(#m4-hdr-face)"/>
    <path d="M62,24 Q51,52 62,80" fill="none" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="3 2" clip-path="url(#m4-hdr-face)"/>
    <rect x="48" y="79" width="14" height="8" fill="currentColor" fill-opacity="0.38"/>
    <path d="M62,92 C70,92 80,94 82,104 L62,104 Z" fill="currentColor" fill-opacity="0.38"/>
    <g stroke="var(--secondary-color)" stroke-width="1.8"><line x1="48" y1="87" x2="62" y2="87"/><line x1="62" y1="92" x2="62" y2="104"/></g>
  </g>
  <!-- layer 3: inverted hull outline shell, floating a little higher -->
  <g transform="matrix(1 0 -0.45 0.7 70 54)">
    <rect width="110" height="110" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4" stroke-dasharray="4 3"/>
    <g fill="none" stroke="currentColor" stroke-width="3" stroke-linejoin="round" stroke-linecap="round">
      <ellipse cx="55" cy="52" rx="26" ry="30"/>
      <path d="M28,50 C26,22 40,13 55,13 C70,13 84,22 82,50" />
      <path d="M26,105 C28,92 41,90 55,90 C69,90 82,92 84,105"/>
      <path d="M47,81 L47,91 M63,81 L63,91"/>
    </g>
  </g>
  <!-- labels -->
  <text x="192" y="78" font-size="12" font-weight="700" fill="currentColor">3 · 외곽선 껍데기</text>
  <text x="192" y="94" font-size="11" fill="currentColor">inverted hull</text>
  <text x="192" y="108" font-size="11" fill="currentColor">노멀 뒤집은 한 겹</text>
  <rect x="192" y="116" width="96" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="240" y="130" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">기하 기반: 공식</text>
  <text x="192" y="182" font-size="12" font-weight="700" fill="currentColor">2 · 셰이딩</text>
  <rect x="192" y="192" width="96" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="240" y="206" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">램프: 공식</text>
  <rect x="192" y="216" width="96" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="240" y="230" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">SDF: 커뮤니티</text>
  <text x="192" y="282" font-size="12" font-weight="700" fill="currentColor">1 · 베이스 컬러</text>
  <text x="192" y="298" font-size="11" fill="currentColor">평면 색만 칠한 층</text>
  <!-- Shader to RGB node icon -->
  <text x="38" y="378" text-anchor="middle" font-size="11" fill="var(--text-light)">EEVEE</text>
  <text x="38" y="392" text-anchor="middle" font-size="11" fill="var(--text-light)">전용</text>
  <rect x="70" y="350" width="180" height="50" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <path d="M70,368 L70,354 Q70,350 74,350 L246,350 Q250,350 250,354 L250,368 Z" fill="var(--bg-sunken)"/>
  <line x1="70" y1="368" x2="250" y2="368" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="363" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">Shader to RGB</text>
  <circle cx="70" cy="386" r="4.5" fill="var(--secondary-color)" stroke="currentColor" stroke-width="1"/>
  <text x="81" y="390" font-size="11" fill="currentColor">Shader</text>
  <circle cx="250" cy="386" r="4.5" fill="var(--gold)" stroke="currentColor" stroke-width="1"/>
  <text x="239" y="390" text-anchor="end" font-size="11" fill="currentColor">Color</text>
  <polyline points="255,386 306,386 306,177 260,177" fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#m4-hdr-arrow)"/>
</svg>
<figcaption>얼굴 하나를 층으로 나눈 분해도. Shader to RGB가 받은 빛의 양이 셰이딩 층을 만들고, 그 위에 노멀을 뒤집은 외곽선 껍데기가 한 겹 더 얹힌다. 실선 칩은 공식 근거, 점선 칩은 커뮤니티 추정이다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M3 텍스처와 툰 맵](/2026/11/21/hoyo-style-m3-texturing-toon-maps.html) · 다음: [M5 three.js 커스텀 셰이더로 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html)

## 이 모듈에서 할 일

M3에서 그린 맵은 아직 그림일 뿐입니다. 셰이더가 읽어야 룩이 됩니다. 이 모듈은 캐릭터 트랙(M1~M6b)의 네 번째 단계로, 그 맵들을 Blender EEVEE의 노드로 조립해 M2의 리그에 입히고 외곽선을 붙입니다.

결과물의 쓰임새는 하나입니다. **기준 렌더**입니다. 같은 카메라와 같은 빛 각도로 찍은 렌더 세트를 남겨 두면, M5에서 같은 룩을 three.js 셰이더로 다시 쓸 때 "맞게 옮겼는가"를 눈으로 비교할 수 있습니다. 그래서 이 모듈의 셰이딩 식은 M5에서 GLSL로 그대로 옮길 수 있는 것만 씁니다.

모든 노드는 손으로 끌어 놓지 않고 Blender Python 스크립트로 만듭니다. 스크립트는 다시 실행할 수 있고, 무엇을 연결했는지 글로 남습니다.

## 학습 목표

1. EEVEE의 Shader to RGB로 빛의 양을 숫자로 받아, 램프와 라이트맵으로 그림자 색과 위치를 정하는 노드 그룹을 만든다.
2. 라이트맵 G 채널로 부위별 그림자 성향을, A 채널로 램프 행을 고르는 식을 설명하고, 이 해석이 공식이 아니라 커뮤니티 추정임을 구분한다.
3. M2의 `HeadForward`·`HeadRight` 엠프티에서 얻은 머리 방향 벡터와 빛 방향을 비교해 SDF 얼굴 맵을 읽는 노드 그룹을 만들고, 빛을 돌려도 얼굴 그림자가 깨끗하게 움직이는지 확인한다.
4. Solidify 모디파이어로 inverted hull 외곽선을 만들고, 카메라 거리로 두께를 보정한다.
5. 평균 노멀을 색 속성(color attribute)에 구워 glTF로 내보내고, M5의 실시간 외곽선이 쓸 수 있게 한다.
6. 층을 하나씩 켜고 끈 렌더와 빛을 돌린 렌더로 기준 렌더 세트를 만든다.

## 개념: 룩은 세 겹이다

HoYo풍 캐릭터 룩은 머티리얼 하나가 아닙니다. 셰이딩, 외곽선, 후처리가 겹친 결과입니다.

**공식 자료가 말하는 것.** 붕괴3rd 발표는 확산광과 반사광 램프를 따로 두는 "Multi-Channel 2D Ramp"를 소개하고, 외곽선을 **기하 기반**으로 그리며 두께를 **정점 노멀과 정점 색**으로 조절한다고 밝힙니다. 노멀과 깊이로 그리는 화면 공간 외곽선도 함께 씁니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), [녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)). 원신 GDC 2021 발표 보도는 얼굴에 전용 그림자 마스크와 동적 라이트맵을 써서 어느 방향의 빛에도 얼굴 음영이 유지되고, 캐릭터와 장면을 별도 패스로 렌더링한다고 전합니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 원신 콘솔판 발표는 외곽선을 다루지 않습니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)).

**공식 자료에 없는 것.** 라이트맵 채널의 의미, 램프 행 수, 얼굴 마스크의 형식은 공식 자료에 없습니다. 아래 표의 "커뮤니티" 칸은 모두 화면과 데이터를 보고 맞춘 **추정**입니다.

| 층 | 이 모듈의 구현 | 근거 |
| --- | --- | --- |
| 램프 셰이딩 | 빛의 양으로 램프 텍스처의 가로 좌표를 고른다 | [공식] 붕괴3rd 2D 램프 |
| 라이트맵 G | 빛의 양에 G×2를 곱해 그림자 성향을 민다 | [커뮤니티] 추정 |
| 라이트맵 A | 재질 ID로 램프의 낮 행과 밤 행을 고른다 | [커뮤니티] 추정 |
| SDF 얼굴 그림자 | 머리 앞·오른쪽 벡터와 빛 방향 사이의 각도를 임계값 맵과 비교한다 | [공식·보도] 전용 마스크 존재 / [커뮤니티] SDF 형식 추정 |
| 외곽선 | Solidify inverted hull, 두께는 정점 그룹과 카메라 거리 | [공식] 기하 기반, 정점 노멀·정점 색 |

라이트맵 해석의 출처는 이렇습니다. 원신 캐릭터 셰이더를 재현한 분석은 G를 그림자 가중치, A를 램프 행을 고르는 재질 ID로 읽습니다. 글쓴이 스스로 셰이더를 역분석하지 않고 **시각 결과만 맞췄다**고 밝힙니다([커뮤니티] [원신 캐릭터 렌더링 셰이더 분석 재현, Juejin 재게시](https://juejin.cn/post/7207631397094948920)). 팬 셰이더가 툰 셰이더·외곽선·후처리를 별도 파일 세 개로 나눠 배포하는 것도 룩이 세 겹이라는 방증입니다([커뮤니티] [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), 추출 에셋 전제, 기법만 참고).

이 모듈은 셰이딩과 외곽선 두 겹을 만듭니다. 후처리는 M11에서 다룹니다.

## 개념: Shader to RGB로 빛의 양을 숫자로 받기

EEVEE에서 툰 셰이딩의 출발점은 Diffuse BSDF → Shader to RGB → Color Ramp입니다([커뮤니티] [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender)). Shader to RGB는 BSDF가 받은 빛을 색으로 바꿔 주므로, 그 값을 Color Ramp로 계단처럼 끊으면 셀 셰이딩이 됩니다.

이 노드에는 세 가지 제약이 있습니다([비HoYo 공식] [Blender 4.2 매뉴얼, Shader To RGB](https://docs.blender.org/manual/en/4.2/render/shader_nodes/converter/shader_to_rgb.html)).

- **EEVEE 전용**입니다. Cycles로 렌더하면 이 경로는 동작하지 않습니다. 그래서 스크립트는 엔진을 EEVEE로 바꿉니다.
- 매뉴얼은 이 변환이 PBR 파이프라인을 깨므로 앰비언트 오클루전, 소프트 섀도 같은 효과와 섞이면 결과를 예측하기 어렵다고 경고합니다.
- 렌더 패스에서는 기대한 결과가 나오지 않습니다.

Blender 재단은 Goo Studios와 함께 NPR 전용 노드 트리를 시험했지만, 공식 포럼 글은 이 프로토타입이 더 이상 개발되지 않고 작업이 Goo Studios 쪽에서 이어진다고 밝힙니다([비HoYo 공식] [EEVEE NPR Prototype 피드백 글](https://forum.blender.org/t/eevee-npr-prototype-feedback/37098)). 기본 Blender에서 쓸 수 있는 툰 경로는 아직 Shader to RGB입니다.

EEVEE의 엔진 식별자는 Blender 버전에 따라 바뀌어 왔습니다. 그래서 스크립트는 이름을 박아 두지 않습니다. 없는 이름을 일부러 넣어 `TypeError` 메시지에서 유효한 엔진 목록을 읽고, 그중 `EEVEE`가 들어간 식별자를 고릅니다. 이 글을 검증한 Blender 5.3에서 메시지가 돌려준 목록은 `('BLENDER_EEVEE', 'BLENDER_WORKBENCH', 'CYCLES')`였습니다.

**빛의 양을 1로 맞추기.** Shader to RGB의 값은 빛의 세기와 Diffuse BSDF의 색에 비례합니다. 아래 `HT_Toon` 그룹에서 빛의 양 `t`를 꺼내 Blender 5.3에서 측정했습니다. 태양광 정면에 둔 평면에서 Sun 세기 1.0이면 0.319, 세기 π(3.1416)이면 1.000이었습니다. 빛을 30도 기울이면 0.869(cos 30° = 0.866), 60도 기울이면 0.502(cos 60° = 0.5)로, `N·L`보다 0.4% 안쪽으로 큽니다. Diffuse BSDF의 Color를 기본값인 0.8 회색으로 두면 정면 값이 0.803에 머뭅니다. 그래서 스크립트는 Sun 세기를 π로 두고 Diffuse 색을 흰색으로 명시합니다. 정면으로 받은 면의 값이 1이어야 램프 좌표 0~1과 맞고, M5의 `max(N·L, 0)`과 같은 자리에 그림자 경계가 생깁니다.

**Lambert를 쓰는 이유.** 커뮤니티 분석은 램프를 half-Lambert(`N·L × 0.5 + 0.5`)로 읽습니다([커뮤니티] Juejin 재게시 분석, 위 링크). 그런데 Shader to RGB는 빛이 닿지 않는 면을 0으로 잘라서 돌려주므로 음수 쪽 정보가 없습니다. 이 커리큘럼은 M5와 같은 식을 쓰려고 Lambert(`max(N·L, 0)`)를 씁니다. Color Ramp 노드의 경계는 0.45에 두고, 램프 텍스처의 경계는 M3가 재질마다 정한 값(0.45~0.55)을 그대로 씁니다. 대신 Shader to RGB는 EEVEE의 그림자 맵을 포함하므로, 다른 물체가 드리우는 그림자가 공짜로 들어옵니다. M5의 셰이더에는 이 그림자가 없다는 차이를 기억해 둡니다.

<figure class="post-figure">
<svg role="img" aria-label="HT_Toon 노드 그룹의 데이터 흐름도. 위에서 아래로 Diffuse BSDF, EEVEE 전용인 Shader to RGB, 빛의 양을 꺼내는 RGB to BW를 지난다. Diffuse BSDF의 색은 흰색이다. 그다음 라이트맵 G를 두 배 해 곱하고 0에서 1로 자른다. 라이트맵 G가 들어오는 화살표는 점선이고 커뮤니티 추정 라벨이 붙어 있다. 이어서 Mix 갈림길이 몸이면 위 값을, 얼굴이면 HT_FaceSDF에서 오는 Face Factor를 골라 t를 만든다. t는 두 갈래로 나뉜다. 왼쪽은 상수 보간, 경계 0.45의 Color Ramp이고, 오른쪽은 가로 좌표가 t, 세로 좌표가 행의 가운데인 램프 텍스처다. 라이트맵 A에서 읽은 재질 m의 낮 행 m과 밤 행 m + 4를 Night 값으로 섞는다. 라이트맵 A가 들어오는 화살표도 점선이고 커뮤니티 추정 라벨이 있다. 두 갈래는 Use Ramp Texture로 하나가 골라지고, 베이스 컬러와 곱해져 Color 출력을 거쳐 Emission으로 나간다. 범례: 실선 테두리의 램프 셰이딩은 공식 근거, 점선의 라이트맵 G와 A 의미는 커뮤니티 추정." viewBox="0 0 320 584" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>HT_Toon 노드 그룹 — 빛의 양 t를 만들고 그림자 색을 고르는 흐름</title>
  <defs>
    <marker id="m4-flow-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m4-flow-arrow-gold" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--gold)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">HT_Toon 노드 그룹의 흐름</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">빛의 양 t를 만들고, 그림자 색을 고른다</text>
  <!-- main column -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4">
    <rect x="24" y="54" width="164" height="22" rx="3"/>
    <rect x="24" y="92" width="164" height="22" rx="3"/>
    <rect x="24" y="130" width="164" height="22" rx="3"/>
    <rect x="24" y="168" width="164" height="22" rx="3"/>
    <rect x="24" y="222" width="164" height="50" rx="3"/>
  </g>
  <text x="106" y="69" text-anchor="middle" font-size="11" fill="currentColor">Diffuse BSDF (흰색)</text>
  <text x="106" y="107" text-anchor="middle" font-size="11" fill="currentColor">Shader to RGB</text>
  <text x="222" y="107" font-size="11" fill="var(--text-light)">EEVEE 전용</text>
  <text x="106" y="145" text-anchor="middle" font-size="11" fill="currentColor">RGB to BW · 빛의 양</text>
  <text x="106" y="183" text-anchor="middle" font-size="11" fill="currentColor">× (G × 2), 0~1로 자르기</text>
  <text x="106" y="242" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">갈림길 (Mix)</text>
  <text x="106" y="258" text-anchor="middle" font-size="11" fill="currentColor">몸: 위 값</text>
  <g fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#m4-flow-arrow)">
    <line x1="106" y1="76" x2="106" y2="91"/>
    <line x1="106" y1="114" x2="106" y2="129"/>
    <line x1="106" y1="152" x2="106" y2="167"/>
    <line x1="106" y1="190" x2="106" y2="221"/>
  </g>
  <!-- lightmap G input (community) -->
  <rect x="222" y="168" width="90" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <text x="267" y="183" text-anchor="middle" font-size="11" fill="currentColor">라이트맵 G</text>
  <line x1="222" y1="179" x2="190" y2="179" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3" marker-end="url(#m4-flow-arrow-gold)"/>
  <rect x="222" y="196" width="90" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="267" y="210" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티 추정</text>
  <!-- face branch -->
  <rect x="222" y="222" width="90" height="50" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <text x="267" y="238" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">Face Factor</text>
  <text x="267" y="252" text-anchor="middle" font-size="11" fill="currentColor">(HT_FaceSDF)</text>
  <text x="267" y="266" text-anchor="middle" font-size="11" fill="currentColor">얼굴일 때만</text>
  <line x1="222" y1="247" x2="190" y2="247" stroke="currentColor" stroke-width="1.6" marker-end="url(#m4-flow-arrow)"/>
  <!-- t split -->
  <line x1="106" y1="272" x2="106" y2="292" stroke="currentColor" stroke-width="1.6"/>
  <text x="114" y="288" font-size="13" font-weight="700" fill="var(--accent-color)">t</text>
  <polyline points="81,292 200,292" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <g fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#m4-flow-arrow)">
    <line x1="81" y1="292" x2="81" y2="349"/>
    <line x1="200" y1="292" x2="200" y2="349"/>
  </g>
  <!-- lightmap A input (community) -->
  <rect x="226" y="284" width="84" height="22" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <text x="268" y="299" text-anchor="middle" font-size="11" fill="currentColor">라이트맵 A</text>
  <line x1="268" y1="306" x2="268" y2="349" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3" marker-end="url(#m4-flow-arrow-gold)"/>
  <rect x="226" y="316" width="84" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="268" y="330" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티 추정</text>
  <!-- two ramp paths (ramp shading: official) -->
  <rect x="12" y="350" width="138" height="52" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="81" y="368" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">Color Ramp</text>
  <text x="81" y="383" text-anchor="middle" font-size="11" fill="currentColor">상수 보간</text>
  <text x="81" y="397" text-anchor="middle" font-size="11" fill="currentColor">경계 0.45</text>
  <rect x="160" y="350" width="148" height="52" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="234" y="368" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">램프 텍스처</text>
  <text x="234" y="383" text-anchor="middle" font-size="11" fill="currentColor">가로 t · 세로 행 가운데</text>
  <text x="234" y="397" text-anchor="middle" font-size="11" fill="currentColor">낮 m ↔ 밤 m + 4 (Night)</text>
  <g fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#m4-flow-arrow)">
    <line x1="81" y1="402" x2="81" y2="425"/>
    <line x1="234" y1="402" x2="234" y2="425"/>
    <line x1="160" y1="448" x2="160" y2="465"/>
    <line x1="160" y1="488" x2="160" y2="505"/>
  </g>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4">
    <rect x="24" y="426" width="272" height="22" rx="3"/>
    <rect x="24" y="466" width="272" height="22" rx="3"/>
    <rect x="24" y="506" width="272" height="22" rx="3"/>
  </g>
  <text x="160" y="441" text-anchor="middle" font-size="11" fill="currentColor">Use Ramp Texture로 하나 고르기</text>
  <text x="160" y="481" text-anchor="middle" font-size="11" fill="currentColor">베이스 컬러와 곱하기</text>
  <text x="160" y="521" text-anchor="middle" font-size="11" fill="currentColor">Color 출력 → Emission</text>
  <!-- legend -->
  <rect x="12" y="540" width="26" height="14" rx="2" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="44" y="551" font-size="11" fill="currentColor">램프 셰이딩: 공식 (붕괴3rd 2D 램프)</text>
  <rect x="12" y="562" width="26" height="14" rx="2" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="44" y="573" font-size="11" fill="currentColor">라이트맵 G·A의 의미: 커뮤니티 추정</text>
</svg>
<figcaption>HT_Toon은 빛의 양 t 하나로 그림자 색을 고른다. 얼굴이면 t 자리에 SDF 결과가 들어온다. 램프 텍스처는 A에서 읽은 재질의 낮 행과 밤 행을 Night로 섞는다. 점선 화살표의 G·A 해석은 공식이 아닌 커뮤니티 추정이다.</figcaption>
</figure>

## 개념: inverted hull 외곽선과 평균 노멀

Blender에서 가장 기본적인 실시간형 외곽선은 **노멀을 뒤집은 껍데기**입니다. Solidify 모디파이어로 메시를 바깥으로 한 겹 부풀리고 노멀을 뒤집은 뒤, 뒷면만 보이는 단색 머티리얼을 입힙니다([커뮤니티] [Artech's Whitespace, Geometry Node screen-space invert hull outlines](https://19829984.github.io/tech_art/2023/03/02/GeonodeOutline.html)). 카메라 쪽 껍데기는 뒷면이라 지워지고, 뒤쪽 껍데기는 몸에 가려지므로, 실루엣 가장자리에만 띠가 남습니다.

Solidify 매뉴얼에서 이 구성에 필요한 설정은 다섯 개입니다([비HoYo 공식] [Blender 매뉴얼, Solidify](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/solidify.html)).

- **Offset**은 결과를 원래 메시의 안쪽(-1)이나 바깥쪽(1)에 둡니다. 외곽선은 1입니다.
- **Flip Normals**는 안쪽과 바깥쪽 면의 노멀을 모두 뒤집습니다.
- **Material Offset**은 새 지오메트리에 다른 머티리얼 슬롯을 씁니다. 외곽선 머티리얼을 마지막 슬롯에 넣고 그 번호를 줍니다.
- **Vertex Group**의 가중치는 두께에 곱해지고, **Factor**가 0이면 가중치 0인 정점은 두께가 0입니다. 붕괴3rd 발표가 말한 "정점 색으로 두께 조절"을 Blender에서 하는 방법이 이것입니다.
- 두께는 **로컬 좌표**로 계산되므로, 스케일이 균일하지 않으면 면마다 두께가 달라집니다. 먼저 스케일을 적용합니다.

**두께가 화면 단위가 아닌 문제.** Solidify 두께는 화면이 아니라 공간(오브젝트) 단위라서 카메라에 가까운 부분의 선이 두꺼워집니다([커뮤니티] Artech's Whitespace, 위 링크). 그 글은 지오메트리 노드로 노멀을 카메라 평면에 투영해 정점마다 화면 두께를 맞춥니다. 이 모듈은 더 싼 근사를 씁니다. 길티기어 발표가 정리한 `거리 × tan(FOV/2)` 보정을 오브젝트 단위로 적용합니다([비HoYo 공식] [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)). 드라이버가 카메라와 오브젝트 사이 거리 `d`를 읽어 `두께 = 픽셀 수 × 2 × tan(FOV/2) / 해상도 × d`로 둡니다. 한 오브젝트 안의 원근 차이는 남지만, 캐릭터가 카메라에서 멀어져도 선 두께가 화면에서 거의 일정합니다.

**평균 노멀을 굽는 이유.** Blender 안에서 Solidify는 정점을 공유하므로 각진 모서리에서도 껍데기가 갈라지지 않습니다. 문제는 게임 엔진과 three.js입니다. 내보낼 때 UV 이음새와 각진 모서리에서 정점이 둘로 쪼개지고, 쪼개진 정점이 각자 다른 노멀 방향으로 밀리면 껍데기에 틈이 생깁니다. 그래서 같은 위치의 정점끼리 노멀을 평균 내어 **정점 색에 구워** 두고, 외곽선 셰이더가 그 방향으로 밉니다([커뮤니티] [keroxp, 정점 색으로 깨끗한 외곽선 그리기](https://scrapbox.io/keroxp/%E3%80%90Unity%E3%80%91%E9%A0%82%E7%82%B9%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E7%B6%BA%E9%BA%97%E3%81%AB%E3%82%A2%E3%82%A6%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%92%E6%8F%8F%E7%94%BB%E3%81%99%E3%82%8B)). 그 글은 오목한 형태에서는 여전히 실패하고, FBX로 내보낼 때 축 변환 때문에 부호를 고쳐야 한다고 적습니다. glTF도 같습니다. glTF 내보내기는 위치와 노멀은 Z-up에서 Y-up으로 바꾸지만 색 속성의 값은 건드리지 않으므로, 구울 때 `(x, z, -y)`로 미리 바꿔 둡니다. 평균 노멀을 정점 색 대신 UV2에 담는 구현도 있습니다([커뮤니티] [Delt06 urp-toon-shader, Outline](https://github.com/Delt06/urp-toon-shader/wiki/Outline)).

색 속성은 `FLOAT_COLOR`로 만듭니다. 바이트 색은 sRGB 곡선으로 저장되어 작은 값의 정밀도를 잃기 때문입니다. RGB에 노멀을, A에 두께 배율을 담습니다. A는 붕괴3rd 발표의 "정점 색으로 두께 조절"과 길티기어 발표의 "정점 색 A = 선 두께"를 따른 이 커리큘럼의 배치입니다.

<figure class="post-figure">
<svg role="img" aria-label="각진 모서리를 옆에서 본 단면으로 비교한 두 칸. 위 칸: 내보낸 뒤 모서리의 같은 자리에 정점이 둘로 쪼개져, 하나는 윗면 노멀 방향인 위로, 다른 하나는 옆면 노멀 방향인 오른쪽으로 밀린다. 그래서 외곽선 껍데기가 윗면 띠와 옆면 띠로 끊기고 모서리에 V자로 파인 틈이 생긴다. 아래 칸: 두 정점이 정점 색에 구운 같은 평균 노멀, 즉 대각선 방향으로 밀려 껍데기가 모서리를 돌아 틈 없이 이어진다. 옆 메모: 정점 색에 굽기, RGB는 평균 노멀 곱하기 0.5 더하기 0.5, A는 두께 배율." viewBox="0 0 320 456" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>쪼개진 노멀은 껍데기에 틈을 내고, 구운 평균 노멀은 틈을 막는다</title>
  <defs>
    <marker id="m4-nrm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">쪼개진 노멀과 평균 노멀</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">각진 모서리를 옆에서 본 단면</text>
  <!-- panel 1: split normals -->
  <rect x="8" y="52" width="304" height="184" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="20" y="72" font-size="12" font-weight="700" fill="currentColor">쪼개진 정점: 껍데기에 틈</text>
  <rect x="24" y="124" width="126" height="102" fill="currentColor" fill-opacity="0.15"/>
  <rect x="24" y="104" width="126" height="20" fill="var(--accent-color)" fill-opacity="0.3"/>
  <rect x="150" y="124" width="20" height="102" fill="var(--accent-color)" fill-opacity="0.3"/>
  <g fill="none" stroke="var(--accent-color)" stroke-width="2">
    <polyline points="24,104 150,104 150,124"/>
    <polyline points="150,124 170,124 170,226"/>
  </g>
  <polyline points="24,124 150,124 150,226" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <circle cx="160" cy="114" r="15" fill="none" stroke="var(--accent-color)" stroke-width="1.4" stroke-dasharray="3 2"/>
  <text x="180" y="100" font-size="12" font-weight="700" fill="var(--accent-color)">V자 틈</text>
  <g fill="none" stroke="currentColor" stroke-width="1.8" marker-end="url(#m4-nrm-arrow)">
    <line x1="150" y1="124" x2="150" y2="84"/>
    <line x1="150" y1="124" x2="196" y2="124"/>
  </g>
  <text x="144" y="92" text-anchor="end" font-size="11" fill="currentColor">윗면 노멀</text>
  <text x="200" y="136" font-size="11" fill="currentColor">옆면 노멀</text>
  <circle cx="148" cy="126" r="2.6" fill="currentColor"/>
  <circle cx="152" cy="122" r="2.6" fill="currentColor"/>
  <g font-size="11" fill="currentColor">
    <text x="206" y="166">이음새·각진 모서리</text>
    <text x="206" y="182">에서 정점이 둘로</text>
    <text x="206" y="198">쪼개지고, 각자</text>
    <text x="206" y="214">면 노멀로 밀린다</text>
  </g>
  <!-- panel 2: averaged normal baked into vertex color -->
  <rect x="8" y="248" width="304" height="196" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="20" y="268" font-size="12" font-weight="700" fill="currentColor">같은 평균 노멀: 틈 없이 이어짐</text>
  <rect x="24" y="320" width="126" height="102" fill="currentColor" fill-opacity="0.15"/>
  <path d="M24,300 L110,300 L164,306 L170,366 L170,422 L150,422 L150,320 L24,320 Z" fill="var(--accent-color)" fill-opacity="0.3"/>
  <polyline points="24,300 110,300 164,306 170,366 170,422" fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-linejoin="round"/>
  <polyline points="24,320 150,320 150,422" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <line x1="150" y1="320" x2="178" y2="292" stroke="currentColor" stroke-width="1.8" marker-end="url(#m4-nrm-arrow)"/>
  <text x="184" y="294" font-size="11" fill="currentColor">평균 노멀</text>
  <circle cx="148" cy="322" r="2.6" fill="currentColor"/>
  <circle cx="152" cy="318" r="2.6" fill="currentColor"/>
  <rect x="200" y="322" width="104" height="104" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="252" y="341" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">정점 색에 굽기</text>
  <g font-size="11" fill="currentColor">
    <text x="210" y="362">RGB =</text>
    <text x="210" y="377">평균 노멀</text>
    <text x="210" y="392">× 0.5 + 0.5</text>
    <text x="210" y="414">A = 두께 배율</text>
  </g>
</svg>
<figcaption>내보낼 때 쪼개진 정점이 각자의 면 노멀로 밀리면 껍데기 모서리가 벌어진다. 같은 자리 정점끼리 평균 낸 노멀을 정점 색에 구워 두면 외곽선 셰이더가 같은 방향으로 밀어 틈이 닫힌다.</figcaption>
</figure>

```mermaid
flowchart TB
    M2["M2 리그<br/>m2_rig_test.blend<br/>Head · HeadForward · HeadRight"] --> NG["HT_Toon / HT_FaceSDF 노드 그룹<br/>hoyo_toon_m4.py"]
    M3["M3 맵<br/>basecolor · lightmap · ramp · face_sdf"] --> NG
    NG --> OL["Solidify 외곽선 + 거리 드라이버<br/>HT_Outline 모디파이어 · 머티리얼"]
    OL --> BK["평균 노멀 굽기<br/>OutlineNormal 색 속성 → COLOR_0"]
    BK --> RR["기준 렌더 세트 9장<br/>m4_light_000~135.png 빛 4각도<br/>m4_night 밤 1장 · 층 토글 4장"]
    RR --> GL["저장과 glTF 내보내기<br/>m4_toon.blend · m4_character.glb"]
    GL --> M5["M5 three.js<br/>같은 카메라 · 빛 각도로 비교"]
```

## 실습 1: Blender 툰 머티리얼과 외곽선 스크립트

아래 코드 블록 여덟 개를 순서대로 이어 붙이면 `hoyo_toon_m4.py` 하나가 됩니다. 스크립트는 **열려 있는 파일의 캐릭터**에 작업합니다. M2의 `m2_rig_test.blend`처럼 `Head` 뼈가 있는 아마추어, 그 뼈에 붙인 `HeadForward`·`HeadRight` 엠프티, 아마추어에 묶인 메시가 있으면 됩니다. M3 맵이 없어도 돌아가도록, 경로를 주지 않으면 작은 대체 맵을 만들어 씁니다. Blender 4.2 이상을 대상으로 썼고, Blender 5.3에서 실행해 확인했습니다. 노드는 이름이 아니라 타입과 소켓 식별자로 찾습니다. 노드 이름은 UI 언어에 따라 번역되기 때문입니다.

1. **엔진과 공용 도우미.** 실행 인자를 읽고 EEVEE를 고릅니다. 뷰 변환은 `Standard`로 둡니다. 기본 뷰 변환은 밝은 색을 눌러서 램프 색이 그대로 나오지 않습니다. `MATERIALS`와 `RAMP_ROWS`는 M3의 램프 규칙입니다. 재질 네 종에 낮 행과 밤 행이 하나씩 있어 모두 여덟 행입니다.

```python
import argparse
import math
import os
import re
import sys
from collections import defaultdict

import bpy
from mathutils import Vector

MATERIALS = 4
RAMP_ROWS = 2 * MATERIALS
NIGHT_TINT = (0.55, 0.62, 0.85)


def parse_args():
    argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
    p = argparse.ArgumentParser()
    p.add_argument("--out", required=True)
    p.add_argument("--base", help="M3 base color PNG")
    p.add_argument("--lightmap", help="M3 lightmap PNG (G = shadow tendency, A = material id)")
    p.add_argument("--ramp", help="M3 ramp PNG, 8 rows counted from the bottom: day 0-3, night 4-7")
    p.add_argument("--sdf", help="M3 face SDF threshold PNG")
    return p.parse_args(argv)


def use_eevee(scene):
    try:
        scene.render.engine = "__probe__"
    except TypeError as err:
        valid = re.findall(r"'([A-Z_]+)'", str(err))
    scene.render.engine = next(e for e in valid if "EEVEE" in e)
    try:
        scene.view_settings.view_transform = "Standard"
    except TypeError:
        pass
    return scene.render.engine


def add(nodes, kind, **props):
    node = nodes.new(kind)
    for key, value in props.items():
        setattr(node, key, value)
    return node


def math_node(nodes, op, *defaults, clamp=False):
    node = add(nodes, "ShaderNodeMath", operation=op, use_clamp=clamp)
    for i, value in enumerate(defaults):
        if value is not None:
            node.inputs[i].default_value = value
    return node


def sock(sockets, identifier):
    return next(s for s in sockets if s.identifier == identifier)


def group_io(ng, inputs, outputs):
    for name, kind, default in inputs:
        s = ng.interface.new_socket(name, in_out="INPUT", socket_type=kind)
        if default is not None:
            s.default_value = default
    for name, kind in outputs:
        ng.interface.new_socket(name, in_out="OUTPUT", socket_type=kind)
    return add(ng.nodes, "NodeGroupInput"), add(ng.nodes, "NodeGroupOutput")


def node_tree_of(mat):
    if mat.node_tree is None:
        mat.use_nodes = True
    return mat.node_tree
```

{: start="2"}
2. **맵 불러오기.** 색 공간을 맵의 성격에 맞춥니다. 베이스 컬러와 램프는 **색**이므로 `sRGB`, 라이트맵과 SDF 맵은 **데이터**이므로 `Non-Color`입니다. 알파에 재질 ID가 들어 있으므로 `CHANNEL_PACKED`로 알파를 색과 따로 읽습니다. 대체 맵도 M3와 같은 규칙으로 만듭니다. 램프는 아래 네 행이 낮이고 위 네 행이 밤입니다. 라이트맵의 A는 재질 0의 칸 가운데 값인 0.125입니다. SDF 맵은 이미지 왼쪽, 곧 캐릭터의 오른쪽이 가장 늦게 그늘집니다.

```python
def load_or_make(path, name, size, fill, colorspace):
    if path:
        img = bpy.data.images.load(path, check_existing=True)
    else:
        w, h = size
        img = bpy.data.images.new(name, w, h, alpha=True)
        px = []
        for y in range(h):
            for x in range(w):
                px.extend(fill((x + 0.5) / w, (y + 0.5) / h))
        img.pixels.foreach_set(px)
        img.pack()
    img.colorspace_settings.name = colorspace
    img.alpha_mode = "CHANNEL_PACKED"
    return img


def placeholder_base(u, v):
    return [0.9, 0.85, 0.8, 1.0]


def placeholder_ramp(u, v):
    row = int(v * RAMP_ROWS)
    shadow = [(0.78, 0.62, 0.70), (0.70, 0.66, 0.80), (0.60, 0.60, 0.68), (0.82, 0.70, 0.62)][row % MATERIALS]
    tint = NIGHT_TINT if row >= MATERIALS else (1.0, 1.0, 1.0)
    k = min(max((u - 0.42) / 0.06, 0.0), 1.0)
    return [(s + (1.0 - s) * k) * c for s, c in zip(shadow, tint)] + [1.0]


def placeholder_lightmap(u, v):
    return [0.0, 0.1 if u < 0.15 else 0.5, 0.0, 0.125]


def placeholder_sdf(u, v):
    t = min(max((1.0 - u) ** 0.8 + 0.06 * math.sin(math.pi * v), 0.0), 1.0)
    return [t, t, t, 1.0]
```

{: start="3"}
3. **`HT_Toon` 노드 그룹.** 빛의 양 `t`를 만들고, 상수 보간 Color Ramp와 램프 텍스처 두 경로 중 하나로 그림자 색을 고릅니다. Color Ramp는 손으로 바로 고쳐 보기 좋고, 램프 텍스처는 재질마다 행을 나눌 수 있습니다. 계산은 다음 순서입니다.

   - Diffuse BSDF의 Color를 흰색으로 명시합니다. 기본값은 0.8 회색이라, 그대로 두면 `t`의 최댓값이 0.8에 머뭅니다.
   - `Use Lightmap`이 1이면 라이트맵 G를, 0이면 중립값 0.5를 씁니다. 라이트맵 보정을 끈 비교 렌더가 이 스위치를 씁니다.
   - 재질 ID는 M3와 똑같이 `m = min(3, floor(A × 4))`로 읽습니다. 낮 행은 `m`, 밤 행은 `m + 4`이고, 행의 **가운데** `v = (행 + 0.5) / 8`을 읽어 이웃 행과 섞이지 않게 합니다.
   - 낮 행과 밤 행의 색을 `Night` 값으로 섞습니다. 0이 낮, 1이 밤입니다. `Night`는 그룹 안의 Value 노드 하나라서, 이 그룹을 쓰는 모든 머티리얼이 함께 바뀝니다. M5의 `uNight` 유니폼과 같은 역할이고, M11의 시간대 표가 이 값을 움직입니다.

   램프 텍스처의 보간은 `Closest`입니다. Blender의 `Linear`는 밉맵을 함께 쓰는데, `t`가 몇 픽셀 사이에 크게 변하는 곳에서는 작은 밉 단계가 골라져 여덟 행이 한 색으로 섞입니다. 이 스크립트를 `Linear`로 돌린 렌더에서는 그림자 경계마다 어느 행에도 없는 밝은 띠가 생겼습니다. 빛 90도 렌더에서 몸 픽셀의 35%가 램프의 어느 낮 행 색과도 달랐습니다. `Closest`로 바꾸자 띠가 사라졌고, 그 비율은 경계의 안티앨리어싱 픽셀만 남은 4%로 줄었습니다. 램프 이미지는 그룹 안의 노드에 둡니다. 그룹의 출력을 다시 그룹 입력으로 넣으면 노드 순환이 생기기 때문입니다.

```python
def build_toon_group(ramp_img):
    ng = bpy.data.node_groups.new("HT_Toon", "ShaderNodeTree")
    gin, gout = group_io(ng, [
        ("Base Color", "NodeSocketColor", (0.9, 0.85, 0.8, 1)),
        ("Lightmap G", "NodeSocketFloat", 0.5),
        ("Lightmap A", "NodeSocketFloat", 0.125),
        ("Use Lightmap", "NodeSocketFloat", 1.0),
        ("Use Ramp Texture", "NodeSocketFloat", 1.0),
        ("Face Factor", "NodeSocketFloat", 1.0),
        ("Face Weight", "NodeSocketFloat", 0.0),
    ], [("Color", "NodeSocketColor")])
    n, link = ng.nodes, ng.links.new

    diffuse = add(n, "ShaderNodeBsdfDiffuse")
    diffuse.inputs["Color"].default_value = (1, 1, 1, 1)
    to_rgb = add(n, "ShaderNodeShaderToRGB")
    link(diffuse.outputs["BSDF"], to_rgb.inputs["Shader"])
    lambert = add(n, "ShaderNodeRGBToBW")
    link(to_rgb.outputs["Color"], lambert.inputs["Color"])
    g = add(n, "ShaderNodeMix", data_type="FLOAT")
    sock(g.inputs, "A_Float").default_value = 0.5
    link(gin.outputs["Use Lightmap"], sock(g.inputs, "Factor_Float"))
    link(gin.outputs["Lightmap G"], sock(g.inputs, "B_Float"))
    g2 = math_node(n, "MULTIPLY", None, 2.0)
    link(sock(g.outputs, "Result_Float"), g2.inputs[0])
    body_t = math_node(n, "MULTIPLY", clamp=True)
    link(lambert.outputs["Val"], body_t.inputs[0])
    link(g2.outputs[0], body_t.inputs[1])

    t = add(n, "ShaderNodeMix", data_type="FLOAT")
    link(gin.outputs["Face Weight"], sock(t.inputs, "Factor_Float"))
    link(body_t.outputs[0], sock(t.inputs, "A_Float"))
    link(gin.outputs["Face Factor"], sock(t.inputs, "B_Float"))
    t_out = sock(t.outputs, "Result_Float")

    ramp = add(n, "ShaderNodeValToRGB")
    ramp.color_ramp.interpolation = "CONSTANT"
    ramp.color_ramp.elements[0].color = (0.78, 0.62, 0.70, 1)
    ramp.color_ramp.elements[1].position = 0.45
    link(t_out, ramp.inputs["Fac"])

    scaled = math_node(n, "MULTIPLY", None, MATERIALS)
    link(gin.outputs["Lightmap A"], scaled.inputs[0])
    floored = math_node(n, "FLOOR")
    link(scaled.outputs[0], floored.inputs[0])
    material_id = math_node(n, "MINIMUM", None, MATERIALS - 1)
    link(floored.outputs[0], material_id.inputs[0])

    def ramp_row(first_row):
        v = math_node(n, "MULTIPLY_ADD", None, 1 / RAMP_ROWS, (first_row + 0.5) / RAMP_ROWS)
        link(material_id.outputs[0], v.inputs[0])
        uv = add(n, "ShaderNodeCombineXYZ")
        link(t_out, uv.inputs["X"])
        link(v.outputs[0], uv.inputs["Y"])
        tex = add(n, "ShaderNodeTexImage", image=ramp_img, interpolation="Closest", extension="EXTEND")
        link(uv.outputs["Vector"], tex.inputs["Vector"])
        return tex.outputs["Color"]

    night = add(n, "ShaderNodeValue", label="Night")
    night.outputs[0].default_value = 0.0
    day_night = add(n, "ShaderNodeMix", data_type="RGBA")
    link(night.outputs[0], sock(day_night.inputs, "Factor_Float"))
    link(ramp_row(0), sock(day_night.inputs, "A_Color"))
    link(ramp_row(MATERIALS), sock(day_night.inputs, "B_Color"))

    pick = add(n, "ShaderNodeMix", data_type="RGBA")
    link(gin.outputs["Use Ramp Texture"], sock(pick.inputs, "Factor_Float"))
    link(ramp.outputs["Color"], sock(pick.inputs, "A_Color"))
    link(sock(day_night.outputs, "Result_Color"), sock(pick.inputs, "B_Color"))
    shade = add(n, "ShaderNodeMix", data_type="RGBA", blend_type="MULTIPLY")
    sock(shade.inputs, "Factor_Float").default_value = 1.0
    link(gin.outputs["Base Color"], sock(shade.inputs, "A_Color"))
    link(sock(pick.outputs, "Result_Color"), sock(shade.inputs, "B_Color"))
    link(sock(shade.outputs, "Result_Color"), gout.inputs["Color"])
    return ng


def set_night(toon_group, value):
    node = next(n for n in toon_group.nodes if n.type == "VALUE" and n.label == "Night")
    node.outputs[0].default_value = value
```

{: start="4"}
4. **`HT_FaceSDF` 노드 그룹과 방향 드라이버.** 얼굴은 노멀 대신 머리 방향으로 그림자를 정합니다. 머리 앞 벡터 F, 오른쪽 벡터 R, 빛 방향 L을 수평면에 눕혀 정규화하고(Fh, Rh, Lh), M3가 정한 식 그대로 `lightAngle = acos(clamp(dot(Fh, Lh), -1, 1)) / π`를 구합니다. 빛이 정면이면 0, 옆이면 0.5, 뒤면 1입니다. 맵 값이 `lightAngle`보다 크면 밝은 면입니다. `dot(Rh, Lh) < 0`이면 빛이 캐릭터의 왼쪽에 있으므로 U를 뒤집어 같은 맵을 거울처럼 씁니다. 머리 방향과 빛 방향을 비교해 맵을 읽는 구조는 엔진에 묶이지 않은 Godot 얼굴 셰이더와 같습니다([커뮤니티] [Anime-style face shader](https://godotshaders.com/shader/anime-style-face-shader/), MIT). 내적을 그대로 쓰지 않고 `acos`로 각도를 구하는 것은 M3의 맵이 각도에 선형이기 때문입니다. 요(yaw)만 반영하므로 고개를 숙이거나 젖히는 회전에는 반응하지 않습니다([커뮤니티] [lilToon SDF 얼굴 그림자 메모](https://scrapbox.io/onigiri-tiken/%E3%80%90Unity%E3%80%91%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%80%E3%83%BC%EF%BC%9AlilToon%E3%81%A7SDF%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E9%A1%94%E5%BD%B1)). SDF 맵은 경계를 부드럽게 보간하려고 `Linear`로 읽는데, Blender의 `Linear`는 밉맵까지 쓰므로 밉맵을 끈 M5와 얼굴 그림자 경계가 최대 1.5도쯤 어긋날 수 있습니다(검증에서 1.44도).

   방향은 M2가 머리 뼈에 붙인 두 엠프티에서 읽습니다. 드라이버가 `HeadForward`의 월드 위치에서 `Head` 뼈의 월드 위치를 빼 F를 만들고, `HeadRight`에서 같은 방법으로 R을 만들어 Combine XYZ 노드에 넣습니다. M5가 three.js에서 하는 계산과 같습니다. M2에서 잰 대로 머리 뼈의 로컬 +X는 캐릭터의 **왼쪽**입니다. 그래서 뼈의 축을 직접 읽지 않고, 캐릭터의 오른쪽에 놓아 둔 엠프티를 읽습니다. 빛 방향은 태양의 월드 회전을 Vector Rotate 노드에 넣어 만듭니다. 팬 셰이더도 머리에 붙인 엠프티로 얼굴 방향을 넘깁니다([커뮤니티] [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader), 둘 다 추출 에셋 전제, 기법만 참고).

```python
def flat_unit(n, link, vector):
    xyz = add(n, "ShaderNodeSeparateXYZ")
    link(vector, xyz.inputs["Vector"])
    flat = add(n, "ShaderNodeCombineXYZ")
    link(xyz.outputs["X"], flat.inputs["X"])
    link(xyz.outputs["Y"], flat.inputs["Y"])
    unit = add(n, "ShaderNodeVectorMath", operation="NORMALIZE")
    link(flat.outputs["Vector"], unit.inputs[0])
    return unit.outputs["Vector"]


def build_face_group(sdf_img):
    ng = bpy.data.node_groups.new("HT_FaceSDF", "ShaderNodeTree")
    gin, gout = group_io(ng, [
        ("Face UV", "NodeSocketVector", None),
        ("Light Dir", "NodeSocketVector", None),
        ("Head Forward", "NodeSocketVector", None),
        ("Head Right", "NodeSocketVector", None),
        ("Softness", "NodeSocketFloat", 0.02),
    ], [("Factor", "NodeSocketFloat")])
    n, link = ng.nodes, ng.links.new

    lh = flat_unit(n, link, gin.outputs["Light Dir"])
    fl = add(n, "ShaderNodeVectorMath", operation="DOT_PRODUCT")
    rl = add(n, "ShaderNodeVectorMath", operation="DOT_PRODUCT")
    link(flat_unit(n, link, gin.outputs["Head Forward"]), fl.inputs[0])
    link(flat_unit(n, link, gin.outputs["Head Right"]), rl.inputs[0])
    link(lh, fl.inputs[1])
    link(lh, rl.inputs[1])
    clamped = add(n, "ShaderNodeClamp")
    clamped.inputs["Min"].default_value, clamped.inputs["Max"].default_value = -1.0, 1.0
    link(fl.outputs["Value"], clamped.inputs["Value"])
    angle = math_node(n, "ARCCOSINE")
    link(clamped.outputs["Result"], angle.inputs[0])
    light_angle = math_node(n, "DIVIDE", None, math.pi)
    link(angle.outputs[0], light_angle.inputs[0])

    uv = add(n, "ShaderNodeSeparateXYZ")
    link(gin.outputs["Face UV"], uv.inputs["Vector"])
    flipped = math_node(n, "SUBTRACT", 1.0)
    link(uv.outputs["X"], flipped.inputs[1])
    from_left = math_node(n, "LESS_THAN", None, 0.0)
    link(rl.outputs["Value"], from_left.inputs[0])
    u = add(n, "ShaderNodeMix", data_type="FLOAT")
    link(from_left.outputs[0], sock(u.inputs, "Factor_Float"))
    link(uv.outputs["X"], sock(u.inputs, "A_Float"))
    link(flipped.outputs[0], sock(u.inputs, "B_Float"))
    sdf_uv = add(n, "ShaderNodeCombineXYZ")
    link(sock(u.outputs, "Result_Float"), sdf_uv.inputs["X"])
    link(uv.outputs["Y"], sdf_uv.inputs["Y"])
    sdf = add(n, "ShaderNodeTexImage", image=sdf_img, interpolation="Linear", extension="EXTEND")
    link(sdf_uv.outputs["Vector"], sdf.inputs["Vector"])

    lo, hi = math_node(n, "SUBTRACT"), math_node(n, "ADD")
    for edge in (lo, hi):
        link(light_angle.outputs[0], edge.inputs[0])
        link(gin.outputs["Softness"], edge.inputs[1])
    lit = add(n, "ShaderNodeMapRange", interpolation_type="SMOOTHSTEP")
    link(sdf.outputs["Color"], lit.inputs["Value"])
    link(lo.outputs[0], lit.inputs["From Min"])
    link(hi.outputs[0], lit.inputs["From Max"])
    link(lit.outputs["Result"], gout.inputs["Factor"])
    return ng


def sun_direction(nodes, sun):
    rot = add(nodes, "ShaderNodeVectorRotate", rotation_type="EULER_XYZ")
    rot.inputs["Vector"].default_value = (0, 0, 1)
    for i, axis in enumerate("XYZ"):
        drv = rot.inputs["Rotation"].driver_add("default_value", i).driver
        drv.type = "AVERAGE"
        var = drv.variables.new()
        var.type = "TRANSFORMS"
        var.targets[0].id = sun
        var.targets[0].transform_type = "ROT_" + axis
        var.targets[0].transform_space = "WORLD_SPACE"
    return rot.outputs["Vector"]


def head_axis(nodes, tip, rig, bone="Head"):
    axis = add(nodes, "ShaderNodeCombineXYZ")
    for i, name in enumerate("XYZ"):
        drv = axis.inputs[i].driver_add("default_value").driver
        drv.type = "SCRIPTED"
        drv.expression = "tip - origin"
        for var_name, obj, bone_name in (("tip", tip, ""), ("origin", rig, bone)):
            var = drv.variables.new()
            var.name, var.type = var_name, "TRANSFORMS"
            target = var.targets[0]
            target.id, target.bone_target = obj, bone_name
            target.transform_type, target.transform_space = "LOC_" + name, "WORLD_SPACE"
    return axis.outputs["Vector"]
```

태양 쪽 드라이버의 종류는 `AVERAGE`이고, 머리 축 드라이버의 식 `tip - origin`은 Blender가 파이썬 없이 계산하는 단순 식입니다. 그래서 "Auto Run Python Scripts"가 꺼진 파일에서도 계산됩니다. 저장한 파일을 자동 실행이 꺼진 상태로 다시 열어, 두 축이 (0, -0.3, 0)과 (-0.3, 0, 0)으로 계산되는 것을 확인했습니다. Blender 좌표로 앞(-Y)과 캐릭터의 오른쪽(-X)입니다.

{: start="5"}
5. **머티리얼 조립.** 베이스 컬러와 라이트맵의 G·A를 그룹에 넣고, 얼굴이면 `HT_FaceSDF`의 결과를 `Face Factor`로 넣습니다. 라이트맵은 `Closest`로 읽습니다. A가 섞이면 안 되는 ID이기 때문입니다. 출력은 Emission으로 내보내 다른 조명이 색을 다시 바꾸지 않게 합니다.

```python
def toon_material(name, toon_group, maps, face=None):
    mat = bpy.data.materials.new(name)
    nt = node_tree_of(mat)
    n, link = nt.nodes, nt.links.new
    out = next(x for x in n if x.type == "OUTPUT_MATERIAL")
    for x in [x for x in n if x != out]:
        n.remove(x)

    toon = add(n, "ShaderNodeGroup", node_tree=toon_group)
    base = add(n, "ShaderNodeTexImage", image=maps["base"])
    link(base.outputs["Color"], toon.inputs["Base Color"])
    lm = add(n, "ShaderNodeTexImage", image=maps["lightmap"], interpolation="Closest")
    split = add(n, "ShaderNodeSeparateColor")
    link(lm.outputs["Color"], split.inputs["Color"])
    link(split.outputs["Green"], toon.inputs["Lightmap G"])
    link(lm.outputs["Alpha"], toon.inputs["Lightmap A"])

    if face:
        sdf = add(n, "ShaderNodeGroup", node_tree=face["group"])
        coords = add(n, "ShaderNodeTexCoord")
        link(coords.outputs["UV"], sdf.inputs["Face UV"])
        link(sun_direction(n, face["sun"]), sdf.inputs["Light Dir"])
        link(head_axis(n, face["forward"], face["rig"]), sdf.inputs["Head Forward"])
        link(head_axis(n, face["right"], face["rig"]), sdf.inputs["Head Right"])
        link(sdf.outputs["Factor"], toon.inputs["Face Factor"])
        toon.inputs["Face Weight"].default_value = 1.0

    emit = add(n, "ShaderNodeEmission")
    link(toon.outputs["Color"], emit.inputs["Color"])
    link(emit.outputs["Emission"], out.inputs["Surface"])
    return mat
```

{: start="6"}
6. **외곽선.** 외곽선 머티리얼은 Backface Culling을 켜는 것이 핵심입니다. 그림자 쪽 컬링도 켜서 껍데기가 몸에 그림자를 드리우지 않게 합니다. `drive_screen_width`가 앞에서 말한 거리 보정입니다. 카메라의 Sensor Fit이 Auto라고 가정하고, 긴 변 기준 화각으로 계산합니다.

```python
def outline_material(color=(0.08, 0.05, 0.07)):
    mat = bpy.data.materials.new("HT_Outline")
    nt = node_tree_of(mat)
    out = next(x for x in nt.nodes if x.type == "OUTPUT_MATERIAL")
    emit = add(nt.nodes, "ShaderNodeEmission")
    emit.inputs["Color"].default_value = (*color, 1)
    nt.links.new(emit.outputs["Emission"], out.inputs["Surface"])
    mat.use_backface_culling = True
    if hasattr(mat, "use_backface_culling_shadow"):
        mat.use_backface_culling_shadow = True
    return mat


def add_outline(obj, mat, thickness=0.01, width_group=None):
    obj.data.materials.append(mat)
    mod = obj.modifiers.new("HT_Outline", "SOLIDIFY")
    mod.thickness = thickness
    mod.offset = 1.0
    mod.use_flip_normals = True
    mod.use_rim = False
    mod.material_offset = len(obj.data.materials) - 1
    if width_group:
        mod.vertex_group = width_group
        mod.thickness_vertex_group = 0.0
    return mod


def drive_screen_width(mod, obj, cam, scene, px=3.0):
    longest = max(scene.render.resolution_x, scene.render.resolution_y)
    k = px * 2.0 * math.tan(cam.data.angle / 2.0) / longest
    drv = mod.driver_add("thickness").driver
    drv.type = "SCRIPTED"
    drv.expression = f"{k:.6f} * d"
    var = drv.variables.new()
    var.name, var.type = "d", "LOC_DIFF"
    var.targets[0].id = obj
    var.targets[1].id = cam
```

`k * d` 같은 사칙연산 식도 단순 식이므로 이 드라이버 역시 자동 실행 설정과 무관합니다.

{: start="7"}
7. **평균 노멀 굽기.** 위치가 같은 정점을 한 묶음으로 보고, 닿은 면의 노멀을 면적으로 가중 평균합니다. glTF 축으로 바꾼 뒤 0~1로 옮겨 RGB에, 두께 배율을 A에 씁니다. 활성 색 속성으로 지정해야 내보내기가 이 속성을 고릅니다.

```python
def bake_smooth_normals(obj, name="OutlineNormal", width_group=None, gltf_axes=True):
    mesh = obj.data
    buckets = defaultdict(lambda: Vector((0.0, 0.0, 0.0)))
    key = lambda co: (round(co.x, 5), round(co.y, 5), round(co.z, 5))
    for poly in mesh.polygons:
        for vi in poly.vertices:
            buckets[key(mesh.vertices[vi].co)] += poly.normal * poly.area
    group = obj.vertex_groups.get(width_group) if width_group else None
    attr = mesh.color_attributes.get(name) or mesh.color_attributes.new(name, "FLOAT_COLOR", "POINT")
    for v in mesh.vertices:
        nrm = buckets[key(v.co)].normalized()
        if gltf_axes:
            nrm = Vector((nrm.x, nrm.z, -nrm.y))
        width = 1.0
        if group:
            width = next((g.weight for g in v.groups if g.group == group.index), 0.0)
        attr.data[v.index].color = (nrm.x * 0.5 + 0.5, nrm.y * 0.5 + 0.5, nrm.z * 0.5 + 0.5, width)
    mesh.color_attributes.active_color = attr
    return attr
```

{: start="8"}
8. **캐릭터 찾기, 기준 렌더, 내보내기.** `find_character`가 열려 있는 파일에서 `Head` 뼈가 있는 아마추어, 두 엠프티, 그 아마추어에 묶인 메시를 찾습니다. 오브젝트 이름이나 메시 데이터 이름에 `face`가 들어간 메시가 얼굴 머티리얼을 받습니다. 기존 머티리얼 슬롯은 비우고 새로 채웁니다. M3에서 붙인 `M3_Maps`도 이때 빠집니다. 카메라는 캐릭터의 경계 상자에 맞춰 정면에 놓고, M5에서 같은 구도를 잡을 수 있게 위치와 화각을 glTF 축으로 출력합니다. `aim_sun`의 각도는 M3의 마스크와 같은 규칙입니다. 0도가 정면이고, 각도가 커지면 빛이 캐릭터의 오른쪽으로 돕니다. 렌더는 빛을 0·45·90·135도로 돌린 네 장, 45도에서 `Night`를 1로 올린 한 장, 90도에서 층을 하나씩 끈 네 장입니다. 내보낼 때는 `export_apply=False`로 Solidify 껍데기를 빼고, `export_vertex_color="ACTIVE"`로 구운 색 속성을 `COLOR_0`에 싣습니다. `export_morph_animation=False`는 M2에서 본 대로 드라이버가 만드는 모프 채널을 뺍니다.

```python
def find_character():
    objs = bpy.data.objects
    rig = next((o for o in objs if o.type == "ARMATURE" and "Head" in o.data.bones), None)
    missing = [name for name in ("HeadForward", "HeadRight") if name not in objs]
    if rig is None or missing:
        raise SystemExit("open the M2 rig first: it needs an armature with a Head bone and the "
                         f"HeadForward / HeadRight empties (missing: {missing or 'Head bone'})")
    meshes = [o for o in objs if o.type == "MESH" and o.find_armature() == rig]
    return {"rig": rig, "forward": objs["HeadForward"], "right": objs["HeadRight"], "meshes": meshes}


def is_face(obj):
    return re.search("face", f"{obj.name} {obj.data.name}", re.IGNORECASE) is not None


def frame_camera(scene, meshes, margin=1.25):
    corners = [o.matrix_world @ Vector(c) for o in meshes for c in o.bound_box]
    lo = Vector([min(c[i] for c in corners) for i in range(3)])
    hi = Vector([max(c[i] for c in corners) for i in range(3)])
    cam = bpy.data.objects.new("HT_Cam", bpy.data.cameras.new("HT_Cam"))
    dist = max(hi.x - lo.x, hi.z - lo.z) * margin / (2.0 * math.tan(cam.data.angle / 2.0))
    cam.location = ((lo.x + hi.x) / 2.0, lo.y - dist, (lo.z + hi.z) / 2.0)
    cam.rotation_euler = (math.radians(90), 0, 0)
    scene.collection.objects.link(cam)
    scene.camera = cam
    print(f"[camera] three.js position ({cam.location.x:.3f}, {cam.location.z:.3f}, {-cam.location.y:.3f}) "
          f"fov {math.degrees(cam.data.angle):.1f}")
    return cam


def add_key_sun(scene):
    sun = bpy.data.objects.new("HT_Key", bpy.data.lights.new("HT_Key", "SUN"))
    sun.data.energy = math.pi
    scene.collection.objects.link(sun)
    return sun


def setup_scene(args):
    scene = bpy.context.scene
    use_eevee(scene)
    scene.render.resolution_x = scene.render.resolution_y = 320
    char = find_character()
    maps = {
        "base": load_or_make(args.base, "HT_Base", (4, 4), placeholder_base, "sRGB"),
        "lightmap": load_or_make(args.lightmap, "HT_Lightmap", (64, 64), placeholder_lightmap, "Non-Color"),
        "ramp": load_or_make(args.ramp, "HT_Ramp", (64, RAMP_ROWS), placeholder_ramp, "sRGB"),
        "sdf": load_or_make(args.sdf, "HT_FaceSDF", (128, 128), placeholder_sdf, "Non-Color"),
    }
    sun = add_key_sun(scene)
    cam = frame_camera(scene, char["meshes"])

    toon = build_toon_group(maps["ramp"])
    face = {**char, "group": build_face_group(maps["sdf"]), "sun": sun}
    ink = outline_material()
    for obj in char["meshes"]:
        obj.data.materials.clear()
        obj.data.materials.append(toon_material(f"HT_{obj.name}", toon, maps, face if is_face(obj) else None))
        drive_screen_width(add_outline(obj, ink), obj, cam, scene)
        bake_smooth_normals(obj)
    return scene, sun, char, toon


def aim_sun(sun, yaw_deg, elevation_deg=35):
    sun.rotation_euler = (math.radians(90 - elevation_deg), 0, math.radians(-yaw_deg))


def render_still(scene, out_dir, name):
    scene.render.filepath = os.path.join(out_dir, f"m4_{name}.png")
    bpy.ops.render.render(write_still=True)


def render_layer_toggles(scene, meshes, toon_group, out_dir):
    toons = [n for o in meshes for m in o.data.materials for n in m.node_tree.nodes
             if n.type == "GROUP" and n.node_tree == toon_group]
    faces = [n for n in toons if n.inputs["Face Factor"].is_linked]
    mods = [o.modifiers["HT_Outline"] for o in meshes]
    for m in mods:
        m.show_render = False
    render_still(scene, out_dir, "no_outline")
    for m in mods:
        m.show_render = True
    for name, socket, nodes in (("color_ramp_node", "Use Ramp Texture", toons),
                                ("no_lightmap", "Use Lightmap", toons),
                                ("no_face_sdf", "Face Weight", faces)):
        for n in nodes:
            n.inputs[socket].default_value = 0.0
        render_still(scene, out_dir, name)
        for n in nodes:
            n.inputs[socket].default_value = 1.0


def export_for_web(char, path):
    bpy.ops.object.select_all(action="DESELECT")
    for obj in (char["rig"], char["forward"], char["right"], *char["meshes"]):
        obj.select_set(True)
    bpy.context.view_layer.objects.active = char["rig"]
    bpy.ops.export_scene.gltf(filepath=path, export_format="GLB", use_selection=True,
                              export_apply=False, export_vertex_color="ACTIVE",
                              export_morph_animation=False)


def main():
    args = parse_args()
    os.makedirs(args.out, exist_ok=True)
    scene, sun, char, toon = setup_scene(args)
    for yaw in (0, 45, 90, 135):
        aim_sun(sun, yaw)
        render_still(scene, args.out, f"light_{yaw:03d}")
    aim_sun(sun, 45)
    set_night(toon, 1.0)
    render_still(scene, args.out, "night")
    set_night(toon, 0.0)
    aim_sun(sun, 90)
    render_layer_toggles(scene, char["meshes"], toon, args.out)
    bpy.ops.wm.save_as_mainfile(filepath=os.path.join(args.out, "m4_toon.blend"), copy=True)
    export_for_web(char, os.path.join(args.out, "m4_character.glb"))
    outline = char["meshes"][0].modifiers["HT_Outline"].thickness
    print("M4 done:", scene.render.engine, "outline:", round(outline, 4))


if __name__ == "__main__":
    main()
```

{: start="9"}
9. **실행.** M2의 리그 파일을 열면서 백그라운드로 돌립니다. M3 맵이 있으면 `--base`, `--lightmap`, `--ramp`, `--sdf`로 경로를 넘깁니다. 스크립트는 장면을 비우지 않습니다. 열린 파일에 태양·카메라·머티리얼을 더하고, 결과를 `m4_toon.blend`라는 사본으로 저장하므로 원본 `m2_rig_test.blend`는 그대로 남습니다. 월드 조명이 있는 파일에서는 그 빛이 `t`에 더해지므로, 기준 렌더를 찍을 때는 월드의 세기를 0으로 둡니다. M2의 파일에는 월드가 없습니다.

```bash
blender --factory-startup -b m2_rig_test.blend --python hoyo_toon_m4.py -- --out ./m4_out \
  --base ./maps/basecolor.png --lightmap ./maps/lightmap.png --ramp ./maps/ramp.png --sdf ./maps/face_sdf.png
```

검증한 환경(Blender 5.3, macOS)에서 M2의 `m2_rig_test.blend`와 M3 스크립트로 만든 합성 맵 네 장으로 실행했습니다. 한 번 실행에서 Blender 시작부터 렌더 아홉 장과 `.blend`, `.glb` 저장까지 약 4초가 걸렸고, 거리 드라이버가 계산한 외곽선 두께는 0.022였습니다. 렌더에서 확인한 것은 네 가지입니다.

- **램프 행.** 합성 라이트맵은 재질 ID를 높이에 따라 네 띠로 나눴습니다. 몸의 네 띠가 아래부터 피부·천·머리카락·금속 행으로 칠해졌고, 밝은 면의 픽셀 값은 베이스 컬러와 램프의 밝은 색을 선형 공간에서 곱한 값과 네 행 모두 같았습니다. `Night`를 1로 올린 렌더는 같은 자리가 밤 행의 색이었습니다.
- **얼굴 그림자.** 빛을 45·90·135도로 돌리자 얼굴의 그림자 경계가 맵에서 44.4·89.3·134.4도에 그늘지는 자리를 지났습니다. 합성 마스크의 코 돌출도 경계에 그대로 보입니다.
- **라이트맵 G.** 합성 라이트맵은 피부 띠의 캐릭터 오른쪽 가장자리에 G = 0.1을 넣었습니다. 90도 렌더에서 그 자리는 빛을 받아도 피부 행의 그림자 색이고, `m4_no_lightmap.png`에서는 밝은 색으로 돌아옵니다. 라이트맵 G가 하는 일이 이것입니다.
- **외곽선.** 320픽셀 렌더에서 실루엣을 따라 약 3픽셀 폭의 선이 생겼습니다. 머리와 몸이 만나는 목에서는 두 메시의 껍데기가 겹쳐 선이 굵어집니다. 이 선을 디자인으로 쓸지, 정점 그룹으로 지울지 정합니다.

{: start="10"}
10. **내 캐릭터에 적용.** 내 캐릭터 파일이 M2의 이름 규칙(`Head` 뼈, `HeadForward`·`HeadRight` 엠프티, 이름에 `Face`가 들어간 얼굴 메시)을 따르면 같은 명령이 그대로 돕니다. 외곽선을 얇게 할 곳(눈꺼풀, 손가락 끝)은 정점 그룹을 칠해 `add_outline`과 `bake_smooth_normals`의 `width_group`으로 넘기면 Solidify 두께와 구운 A 채널에 같은 값이 들어갑니다. 머리카락 하이라이트 층은 이 모듈에서 만들지 않습니다. 탄젠트 기반 하이라이트는 M5의 셰이더에서 구현하고, 켜고 끈 비교도 거기서 합니다.

## 실습 2: three.js에서 구운 노멀 확인

M4에는 three.js 산출물이 없습니다. 다만 M5로 넘어가기 전에 **내보낸 파일이 외곽선 셰이더가 쓸 수 있는 상태인지** 확인합니다. GLTFLoader는 `COLOR_0`을 `color` 속성으로 읽습니다. 구운 평균 노멀을 풀어 지오메트리의 노멀과 내적을 내면, 축 변환이 맞았는지 숫자로 보입니다.

1. 프로젝트에 three.js를 설치하고 `m4_character.glb`를 정적 파일로 둡니다.
2. 아래 모듈을 불러 결과를 콘솔에 찍습니다.

```js
// checkBakedNormals.js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

export async function checkBakedNormals(url) {
  const gltf = await new GLTFLoader().loadAsync(url);
  const mesh = gltf.scene.getObjectByProperty('isMesh', true);
  const baked = mesh.geometry.getAttribute('color');
  const normal = mesh.geometry.getAttribute('normal');
  if (!baked) throw new Error('COLOR_0 missing: export with export_vertex_color="ACTIVE"');
  const a = new THREE.Vector3();
  const b = new THREE.Vector3();
  let sum = 0;
  for (let i = 0; i < normal.count; i++) {
    a.set(baked.getX(i), baked.getY(i), baked.getZ(i)).multiplyScalar(2).subScalar(1).normalize();
    sum += a.dot(b.fromBufferAttribute(normal, i));
  }
  return { itemSize: baked.itemSize, meanDot: sum / normal.count };
}
```

{: start="3"}
3. 판정합니다. 평균 내적이 1에 가까우면 축이 맞습니다. 이 함수는 파일의 첫 메시를 검사합니다. 검증 실행(three.js r187)에서 첫 메시인 `Body`는 `itemSize` 4(RGBA), 평균 내적 0.873이 나왔습니다. 1이 아닌 이유는 원뿔대의 위아래 테두리처럼 날카로운 모서리에서 평균 노멀과 내보낸 노멀이 원래 다르기 때문입니다. 축 변환을 빠뜨리면 Y와 Z가 뒤섞여 이 값이 크게 떨어집니다.

## 산출물과 완료 기준

**산출물.** `hoyo_toon_m4.py`, 캐릭터에 적용한 `.blend`, 기준 렌더 세트(빛 0·45·90·135도 네 장, 밤 한 장, 외곽선·램프 텍스처·라이트맵 보정·얼굴 SDF를 하나씩 끈 네 장), 평균 노멀을 실은 `.glb`. 렌더는 모두 같은 카메라와 해상도로 찍고, 파일 이름에 빛 각도를 남깁니다.

- [ ] **툰 머티리얼 노드**: 램프·라이트맵·얼굴 SDF를 연결한 노드 그룹
- [ ] **외곽선**: inverted hull, 평균 노멀, 화면 두께 보정
- [ ] **기준 렌더 세트**: 층별 켜고 끈 비교와 빛 회전 렌더

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 검토했을 때, 외곽선은 Freestyle로만 존재했습니다. Freestyle은 오프라인 렌더 기능이라 실시간 엔진이 그대로 재현할 수 없습니다. 툰 룩도 빠른 반복 열한 번을 거치며 선명한 셀 셰이딩에서 점토처럼 부드러운 음영으로 흘러갔습니다. 처음의 선명한 기준 렌더를 고정해 두고, 외곽선은 실시간 엔진이 다시 만들 수 있는 방식으로 만드는 것이 이 모듈의 교훈입니다.

## 정리

- 룩은 셰이딩·외곽선·후처리의 세 겹이고, 이 모듈은 앞의 두 겹을 EEVEE에서 만든다.
- Shader to RGB는 EEVEE 전용이다. Sun 세기 π와 흰색 Diffuse로 정면 값을 1에 맞춰야 램프 좌표와 맞고 M5와 같은 자리에 경계가 생긴다.
- 램프는 재질 ID `min(3, floor(A × 4))`로 낮 행과 밤 행을 골라 `Night`로 섞고, 얼굴은 M2의 두 엠프티에서 얻은 머리 축과 빛 사이의 각도를 M3의 맵과 비교한다. M3·M5와 같은 식이다.
- 램프와 기하 기반 외곽선은 [공식] 근거가 있고, 라이트맵 G·A 해석과 SDF 얼굴 맵 형식은 [커뮤니티] 추정이다.
- Solidify 외곽선은 거리 드라이버로 화면 두께를 맞추고, 평균 노멀을 `FLOAT_COLOR` 속성에 glTF 축으로 구워 M5에 넘긴다.
- 기준 렌더 세트가 M5의 정답지다. 카메라와 빛 각도를 고정해서 찍는다.

### 다음 학습 (Next Learning)

- 이전: [M3 텍스처와 툰 맵, 램프·라이트맵·SDF 얼굴 그림자](/2026/11/21/hoyo-style-m3-texturing-toon-maps.html)
- 다음: [M5 three.js 커스텀 셰이더로 툰 셰이딩과 외곽선](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보: Outline-Techniques(inverted hull, 평균 노멀, 화면 두께 보정, 후처리 외곽선 비교), SDF-Face-Shadow-Pipeline(마스크부터 셰이더 적용까지)

## 참고 자료

**[공식] 호요버스·miHoYo 발표**

- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018. [녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)
- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020(외곽선은 다루지 않음)

**[공식·보도]**

- 패미통, [원신 GDC 2021 발표 리포트](https://www.famitsu.com/news/202107/23228135.html)

**[커뮤니티]** (추정이며 공식 사양이 아님)

- [원신 캐릭터 렌더링 셰이더 분석 재현, Juejin 재게시](https://juejin.cn/post/7207631397094948920)(글의 그림은 게임 텍스처이므로 분석만 참고)
- [Artech's Whitespace, Geometry Node screen-space invert hull outlines](https://19829984.github.io/tech_art/2023/03/02/GeonodeOutline.html)
- [keroxp, 정점 색으로 깨끗한 외곽선 그리기](https://scrapbox.io/keroxp/%E3%80%90Unity%E3%80%91%E9%A0%82%E7%82%B9%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E7%B6%BA%E9%BA%97%E3%81%AB%E3%82%A2%E3%82%A6%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%92%E6%8F%8F%E7%94%BB%E3%81%99%E3%82%8B)
- [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender)
- [Anime-style face shader (Godot)](https://godotshaders.com/shader/anime-style-face-shader/)
- [lilToon SDF 얼굴 그림자 메모](https://scrapbox.io/onigiri-tiken/%E3%80%90Unity%E3%80%91%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%80%E3%83%BC%EF%BC%9AlilToon%E3%81%A7SDF%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E9%A1%94%E5%BD%B1)
- [Delt06 urp-toon-shader, Outline](https://github.com/Delt06/urp-toon-shader/wiki/Outline)
- 추출 에셋 전제, 기법만 참고: [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader)

**[비HoYo 공식]**

- Blender 매뉴얼, [Shader To RGB(4.2)](https://docs.blender.org/manual/en/4.2/render/shader_nodes/converter/shader_to_rgb.html), [Solidify Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/solidify.html)
- Blender 포럼, [EEVEE NPR Prototype 피드백 글](https://forum.blender.org/t/eevee-npr-prototype-feedback/37098)(NPR 노드 트리 프로토타입, 개발 중단 후 Goo Studios 쪽에서 계속)
- Arc System Works, [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)

**찾지 못한 것.** 호요버스가 Blender를 쓴다는 공식 진술, 원신·스타레일·ZZZ의 외곽선 두께 값이나 화면 두께 보정 방식에 대한 공식 설명, 라이트맵 채널 배치의 공식 사양.
