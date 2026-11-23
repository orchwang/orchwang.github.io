---
layout: post
title: "HoYo-Style 3D M2: 리깅과 표정, 뼈대·웨이트·셰이프 키"
date: 2026-11-21 00:03:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, rigging, animation, gltf]
published: true
excerpt: "몸은 뼈대와 스킨 웨이트로, 얼굴은 셰이프 키로 움직이고, 머리 뼈에는 얼굴 그림자가 읽을 앞·오른쪽 축을 심습니다. Blender Python으로 최소 리그와 깜빡임·시선 키를 만들어 glTF로 내보내고, three.js에서 AnimationMixer와 모프 타깃 슬라이더로 같은 움직임을 확인합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="M2 리깅과 표정. 정면을 보고 선 일반적인 캐릭터의 반투명 실루엣 안에 Hips, Spine, Chest, Neck, Head 순서로 엉덩이에서 머리까지 이어진 뼈대 사슬이 보인다. 머리 뼈 원점에서 두 화살표가 뻗는다. 하나는 화면 밖을 향하는 앞 방향(HeadForward), 다른 하나는 캐릭터의 오른쪽, 곧 화면의 왼쪽을 향하는 오른쪽 방향(HeadRight)이다. 얼굴 옆에는 셰이프 키 슬라이더 세 개가 떠 있다. Blink_L은 0.6이라 캐릭터의 왼쪽 눈이 반쯤 감겼고, Gaze_Left는 0.0, Gaze_Right는 0.3이다. 두 축은 M3와 M5의 얼굴 그림자로 넘어간다." viewBox="0 0 320 340" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M2 — 뼈대 사슬, 머리 방향 축, 표정 셰이프 키 슬라이더</title>
  <defs>
    <marker id="m2-hdr-arrow-fwd" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--lore-arcane)"/>
    </marker>
    <marker id="m2-hdr-arrow-right" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M2 · 리깅과 표정</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">몸은 뼈대, 얼굴은 셰이프 키</text>
  <!-- translucent generic silhouette, facing the viewer -->
  <g fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.4">
    <rect x="80" y="250" width="24" height="72" rx="8"/>
    <rect x="116" y="250" width="24" height="72" rx="8"/>
    <path d="M62,168 L48,238 Q54,244 60,240 L74,184 Z"/>
    <path d="M158,168 L172,238 Q166,244 160,240 L146,184 Z"/>
    <path d="M62,168 Q66,150 110,148 Q154,150 158,168 L146,250 Q110,260 74,250 Z"/>
    <rect x="101" y="130" width="18" height="22" rx="4"/>
    <ellipse cx="110" cy="102" rx="30" ry="34"/>
  </g>
  <path d="M80,98 C78,72 94,66 110,66 C126,66 142,72 140,98 C132,86 122,82 110,84 C98,82 88,86 80,98 Z" fill="currentColor" fill-opacity="0.22"/>
  <ellipse cx="99" cy="108" rx="3" ry="4" fill="currentColor" fill-opacity="0.75"/>
  <path d="M117,107 Q121,111 125,107" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
  <!-- bone chain Hips -> Head -->
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round">
    <path d="M110,262 L115.4,257.5 L110,232 L104.6,257.5 Z"/>
    <path d="M110,232 L116.5,226.6 L110,196 L103.5,226.6 Z"/>
    <path d="M110,196 L116.5,190.6 L110,160 L103.5,190.6 Z"/>
    <path d="M110,160 L114.3,156.4 L110,136 L105.7,156.4 Z"/>
    <path d="M110,136 L117,126.1 L110,70 L103,126.1 Z"/>
  </g>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4">
    <circle cx="110" cy="262" r="3.2"/>
    <circle cx="110" cy="232" r="3.2"/>
    <circle cx="110" cy="196" r="3.2"/>
    <circle cx="110" cy="160" r="3.2"/>
    <circle cx="110" cy="70" r="2.6"/>
  </g>
  <!-- head axes from the head-bone origin -->
  <line x1="110" y1="136" x2="46" y2="136" stroke="var(--accent-color)" stroke-width="2.4" marker-end="url(#m2-hdr-arrow-right)"/>
  <line x1="110" y1="136" x2="134" y2="160" stroke="var(--lore-arcane)" stroke-width="2.4" marker-end="url(#m2-hdr-arrow-fwd)"/>
  <circle cx="110" cy="136" r="4" fill="currentColor"/>
  <text x="44" y="128" font-size="11" font-weight="700" fill="currentColor">오른쪽</text>
  <text x="139" y="160" font-size="11" font-weight="700" fill="currentColor">앞</text>
  <!-- shape-key sliders -->
  <line x1="186" y1="100" x2="128" y2="106" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 3" stroke-opacity="0.7"/>
  <rect x="186" y="58" width="122" height="118" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="196" y="76" font-size="12" font-weight="700" fill="currentColor">셰이프 키</text>
  <g font-size="11" fill="currentColor">
    <text x="196" y="96">Blink_L</text>
    <text x="196" y="124">Gaze_Left</text>
    <text x="196" y="152">Gaze_Right</text>
  </g>
  <g font-size="11" fill="var(--text-light)" text-anchor="end">
    <text x="298" y="96">0.6</text>
    <text x="298" y="124">0.0</text>
    <text x="298" y="152">0.3</text>
  </g>
  <g stroke="currentColor" stroke-opacity="0.3" stroke-width="3" stroke-linecap="round">
    <line x1="198" y1="105" x2="296" y2="105"/>
    <line x1="198" y1="133" x2="296" y2="133"/>
    <line x1="198" y1="161" x2="296" y2="161"/>
  </g>
  <g stroke="var(--secondary-color)" stroke-width="3" stroke-linecap="round">
    <line x1="198" y1="105" x2="257" y2="105"/>
    <line x1="198" y1="161" x2="227" y2="161"/>
  </g>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6">
    <circle cx="257" cy="105" r="5"/>
    <circle cx="198" cy="133" r="5"/>
    <circle cx="227" cy="161" r="5"/>
  </g>
  <!-- legend -->
  <line x1="182" y1="214" x2="118" y2="214" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 3" stroke-opacity="0.7"/>
  <text x="186" y="206" font-size="12" font-weight="700" fill="currentColor">뼈대 사슬</text>
  <text x="186" y="223" font-size="11" fill="currentColor">Hips → Spine →</text>
  <text x="186" y="239" font-size="11" fill="currentColor">Chest → Neck → Head</text>
  <line x1="186" y1="258" x2="202" y2="258" stroke="var(--lore-arcane)" stroke-width="2.4"/>
  <text x="208" y="262" font-size="11" fill="currentColor">앞 · HeadForward</text>
  <line x1="186" y1="280" x2="202" y2="280" stroke="var(--accent-color)" stroke-width="2.4"/>
  <text x="208" y="284" font-size="11" fill="currentColor">오른쪽 · HeadRight</text>
  <text x="186" y="306" font-size="11" fill="var(--text-light)">→ M3 · M5 얼굴 그림자로</text>
</svg>
<figcaption>몸은 뼈대 사슬과 웨이트로, 얼굴은 셰이프 키로 움직인다. 머리 뼈에는 얼굴 그림자가 읽을 앞·오른쪽 축을 엠프티로 심는다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M1 모델링과 토폴로지](/2026/11/21/hoyo-style-m1-character-modeling-topology.html) · 다음: [M3 텍스처와 툰 맵](/2026/11/21/hoyo-style-m3-texturing-toon-maps.html)

## 이 모듈에서 할 일

M1에서 만든 메시는 아직 조각상입니다. 이 모듈에서 그 조각상을 움직이게 만듭니다. 몸은 **뼈대(armature)와 스킨 웨이트**로, 얼굴은 **셰이프 키(블렌드 셰이프)**로 움직입니다. 실시간 게임과 glTF가 공통으로 기대하는 방식이고, three.js에서는 각각 `SkinnedMesh`와 모프 타깃이 됩니다.

캐릭터 트랙(M1~M6b)에서 M2는 룩보다 **배관**에 가깝습니다. 그래도 여기서 정한 머리 뼈의 방향 축이 M3의 SDF 얼굴 맵과 M5의 얼굴 그림자 셰이더로 그대로 넘어갑니다. 축이 틀리면 나중에 얼굴 그림자가 엉뚱한 쪽으로 떨어집니다. 커리큘럼의 어림 소요는 24시간입니다.

```mermaid
flowchart TB
    A["뼈대<br/>Hips → Spine → Chest → Neck → Head"] --> B["스킨 웨이트<br/>자동 웨이트 + 관절 검사"]
    B --> C["셰이프 키<br/>깜빡임 · 시선 · 입 모양 · 감정"]
    C --> D["머리 방향 엠프티<br/>HeadForward · HeadRight"]
    D --> E[".glb (glTF)"]
    E --> F["three.js<br/>SkinnedMesh · AnimationMixer<br/>모프 슬라이더 · 머리 축 화살표"]
    X["드라이버 · 지오메트리 노드로만<br/>만든 몸 움직임"] -.->|"glTF에 담을 자리 없음"| CUT["glTF 앞에서 끊김"]
```

## 학습 목표

1. 엉덩이에서 머리까지 이어지는 뼈대 사슬을 만들고, 뼈의 roll을 정리해 회전 축이 읽기 쉬운 리그를 만든다.
2. 자동 웨이트로 시작해 어깨·팔꿈치·무릎·목을 직접 굽혀 보고, 잘못된 웨이트를 찾아 고친 기록을 남긴다.
3. 깜빡임·기본 입 모양·감정 3~5종의 표정 셰이프 키를 만들고, 좌우 대칭 키를 코드로 짝지어 만든 뒤, 두 깜빡임 키를 속성 하나로 묶는 드라이버를 건다.
4. 머리 뼈의 앞·오른쪽 방향을 엠프티로 내보내, three.js에서 월드 공간 벡터로 읽는다.
5. 지오메트리 노드나 드라이버로만 흉내 낸 몸 변형이 glTF로 나가지 않는 이유를 설명하고, glTF 왕복 검사로 확인한다.
6. 같은 셰이프 키를 시간에 따라 움직여, 눈 깜빡임·감정 전환(교차 페이드)·입 모양 순서를 키프레임 클립으로 만든다.

## 개념: 몸은 뼈대, 얼굴은 셰이프 키

뼈대 방식은 정점마다 "어느 뼈를 얼마나 따라갈지"를 웨이트로 적어 둡니다. 셰이프 키 방식은 같은 메시의 정점 위치를 통째로 하나 더 저장해 두고 그 사이를 섞습니다. 팔꿈치처럼 회전으로 설명되는 움직임은 뼈대가, 눈꺼풀이 감기거나 입꼬리가 올라가는 모양 변화는 셰이프 키가 잘합니다.

호요버스 쪽 근거는 붕괴3rd 발표가 가장 직접적입니다. 이 발표는 **표정을 블렌드 셰이프로** 만들고, 관절 각도에 따라 블렌드 셰이프를 보간하는 "Character Joint Fix"를 소개합니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)). 관절이 굽을 때 생기는 찌그러짐을 웨이트만으로 해결하지 않고, 굽힘 각도에 맞춰 보정 셰이프를 섞는다는 뜻입니다. 슬라이드는 제목과 짧은 항목 위주라서 보정 키를 몇 개 두는지 같은 세부는 나오지 않습니다.

ZZZ 제작진 인터뷰는 리그를 용도별로 나누는 판단을 보여 줍니다. 시네마틱용 리그는 게임 내 리그를 바탕으로 다시 만들었고, 보조 컨트롤러를 많이 더했으며 얼굴에만 수십 개가 들어갔다고 합니다([공식·보도] [Game*Spark, Animedia 인터뷰 재수록](https://www.gamespark.jp/article/2024/12/11/147674.html)). 게임 런타임이 감당할 리그와 연출이 요구하는 리그는 다릅니다. 이 커리큘럼은 웹 런타임이 목표이므로 **게임용 리그**를 만듭니다.

**glTF가 실어 나르는 것.** Blender glTF 내보내기 문서는 셰이프 키를 모프 타깃으로 내보내고, 스킨 영향 수는 4나 8이 아니면 많은 뷰어에서 모델이 잘못 보일 수 있다고 적습니다([비HoYo 공식] [Blender 매뉴얼, glTF 2.0](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)). 같은 문서는 모디파이어를 계산한 결과 메시를 내보낼 수 있다고 하지만, 그것은 한 프레임의 모양입니다. 지오메트리 노드나 드라이버가 매 프레임 만들어 내는 **움직임 자체**는 glTF에 담을 자리가 없습니다. 예외로 뼈의 변환이 드라이버로 셰이프 키를 움직이는 경우는 메시가 그 아마추어의 직계 자식일 때만 애니메이션으로 샘플링된다고 문서는 밝힙니다. 그래서 움직임은 처음부터 뼈대·웨이트·셰이프 키로 만들어야 합니다.

## 개념: 웨이트와 관절 검사

Blender의 자동 웨이트(Armature Deform with Automatic Weights)는 뼈에서 표면으로 퍼지는 bone heat 방식으로 웨이트를 채웁니다. 출발점으로는 충분하지만 관절에서 자주 틀립니다. 어깨는 가슴 쪽 정점이 팔을 따라가 찢어지고, 팔꿈치는 안쪽이 얇게 꺼지며, 목은 턱 아래 정점이 머리 뼈를 따라가 버립니다.

검사는 단순하게 합니다. 포즈 모드에서 관절을 하나씩 30도, 60도, 90도로 굽혀 보고, 무너지는 곳을 Weight Paint 모드에서 고칩니다. 각도별 스크린숏과 고친 내용을 한 줄씩 적어 두면 그것이 이 모듈의 "웨이트 수정 기록"이 됩니다. 웨이트로 끝까지 해결되지 않는 팔꿈치 안쪽은 보정 셰이프 키로 넘깁니다. 위에서 본 Character Joint Fix와 같은 발상입니다.

## 개념: 머리의 앞과 오른쪽

M3~M5의 얼굴 그림자는 "빛이 머리 앞 방향과 몇 도를 이루는가"를 입력으로 씁니다. 그래서 셰이더는 머리의 **앞(forward)**과 **오른쪽(right)** 벡터를 월드 공간에서 알아야 합니다.

팬 셰이더들이 이 값을 넘기는 방식은 비슷합니다. Festivity 셰이더는 머리 뼈에 Child Of로 묶은 "Head Origin" 엠프티를 쓰고([커뮤니티] [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), 추출 에셋 전제, 기법만 참고), ZZZ용 팬 셰이더는 Head Direction 엠프티와 지오메트리 노드 모디파이어로 머리의 앞·오른쪽 방향을 넘깁니다([커뮤니티] [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader), 추출 에셋 전제, 기법만 참고). Unity용 얼굴 그림자 도구 문서도 얼굴 방향이 애니메이션을 따라가도록 머리 뼈를 지정하라고 안내합니다([커뮤니티] [Anime Shading Plus 문서](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html)). 원신 본편이 이 값을 어떻게 넘기는지는 공식 자료에 없습니다.

이 모듈은 두 가지를 함께 합니다.

- **뼈의 roll 정리.** Blender 뼈의 로컬 Y축은 뼈를 따라 머리(head)에서 꼬리(tail)로 향합니다. 수직으로 선 머리 뼈에 `align_roll`로 로컬 Z축을 캐릭터의 앞(Blender 월드 -Y)에 맞추면, 로컬 X축은 캐릭터의 왼쪽(+X)이 됩니다. 이 규칙이면 고개 끄덕임은 X축 회전, 갸웃은 Z축 회전으로 읽힙니다.
- **방향 엠프티 두 개.** 머리 뼈의 자식으로 `HeadForward`와 `HeadRight` 엠프티를 머리 앞과 오른쪽 30cm 지점에 둡니다. glTF로 나가면 이것은 머리 관절 노드의 자식 노드가 됩니다. three.js는 축 변환 규칙을 몰라도 "엠프티 위치에서 머리 위치를 뺀 방향"만 계산하면 됩니다.

<figure class="post-figure">
<svg role="img" aria-label="위에서 본 머리 단면 두 장. 두 장 모두 같은 머리와 같은 두 화살표다. 머리 뼈 원점에서 HeadForward 엠프티는 코가 있는 앞쪽으로, HeadRight 엠프티는 캐릭터의 오른쪽으로 놓인다. 위 칸은 Blender 좌표로, 앞은 -Y, 오른쪽은 -X, 위는 +Z이며 화면 밖을 향한다. Blender 5.3 실행에서 머리 뼈의 로컬 +Z는 (0, -1, 0)으로 앞, 로컬 +X는 (1, 0, 0)으로 왼쪽이었다. 가운데 메모: 엠프티 위치에서 머리 위치를 빼면 축이 되고, 이것은 좌표계와 무관하므로 변환 규칙을 몰라도 된다. glTF로 내보낸 아래 칸은 glTF와 three.js 좌표로, 앞은 +Z, 오른쪽은 -X, 위는 +Y다. three.js r187에서 앞 벡터는 (0, 0, 1), 오른쪽 벡터는 (-1, 0, 0)으로 측정되었다. 맨 아래 출처: 엠프티로 머리 축을 넘기는 발상은 커뮤니티 셰이더에서 왔고, 이름과 30cm 배치는 이 모듈의 리그 규칙이며, 원신 본편의 방식은 공식 자료에 없다." viewBox="0 0 320 562" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>머리 방향 축 — 같은 두 화살표, Blender와 glTF의 축 이름</title>
  <defs>
    <marker id="m2-ax-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m2-ax-arrow-fwd" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--lore-arcane)"/>
    </marker>
    <marker id="m2-ax-arrow-right" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">머리 방향 축, 위에서 본 단면</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">같은 두 화살표, 축 이름만 다르다</text>
  <!-- panel 1: Blender -->
  <rect x="12" y="56" width="296" height="166" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="22" y="76" font-size="12" font-weight="700" fill="currentColor">Blender · Z 위</text>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4">
    <ellipse cx="77" cy="138" rx="3" ry="7"/>
    <ellipse cx="143" cy="138" rx="3" ry="7"/>
    <circle cx="110" cy="138" r="32"/>
    <path d="M104,169 L110,178 L116,169"/>
  </g>
  <path d="M78,138 A32,32 0 0 1 142,138 Q110,128 78,138 Z" fill="currentColor" fill-opacity="0.25"/>
  <line x1="110" y1="138" x2="110" y2="194" stroke="var(--lore-arcane)" stroke-width="2.2" marker-end="url(#m2-ax-arrow-fwd)"/>
  <line x1="110" y1="138" x2="52" y2="138" stroke="var(--accent-color)" stroke-width="2.2" marker-end="url(#m2-ax-arrow-right)"/>
  <circle cx="110" cy="138" r="3.5" fill="currentColor"/>
  <g fill="none" stroke-width="1.6">
    <g stroke="var(--lore-arcane)"><line x1="104" y1="204" x2="116" y2="204"/><line x1="110" y1="198" x2="110" y2="210"/><circle cx="110" cy="204" r="2.4"/></g>
    <g stroke="var(--accent-color)"><line x1="36" y1="138" x2="48" y2="138"/><line x1="42" y1="132" x2="42" y2="144"/><circle cx="42" cy="138" r="2.4"/></g>
  </g>
  <text x="100" y="208" text-anchor="end" font-size="11" fill="currentColor">HeadForward</text>
  <text x="16" y="124" font-size="11" fill="currentColor">HeadRight</text>
  <line x1="168" y1="96" x2="178" y2="96" stroke="var(--lore-arcane)" stroke-width="2.4"/>
  <line x1="168" y1="114" x2="178" y2="114" stroke="var(--accent-color)" stroke-width="2.4"/>
  <g font-size="11" fill="currentColor">
    <text x="182" y="100" font-weight="700">앞 = −Y</text>
    <text x="182" y="118" font-weight="700">오른쪽 = −X</text>
    <text x="182" y="136">위 = +Z (화면 밖)</text>
    <text x="182" y="162" fill="var(--text-light)">머리 뼈 로컬 축</text>
    <text x="182" y="180">+Z → (0, −1, 0) 앞</text>
    <text x="182" y="198">+X → (1, 0, 0) 왼쪽</text>
  </g>
  <!-- memo between panels -->
  <line x1="160" y1="222" x2="160" y2="234" stroke="currentColor" stroke-width="1.6"/>
  <rect x="30" y="234" width="260" height="52" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="160" y="256" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">엠프티 위치 − 머리 위치 = 축</text>
  <text x="160" y="276" text-anchor="middle" font-size="11" fill="currentColor">좌표계와 무관 · 변환 규칙을 몰라도 된다</text>
  <line x1="160" y1="286" x2="160" y2="306" stroke="currentColor" stroke-width="1.6" marker-end="url(#m2-ax-arrow)"/>
  <text x="168" y="301" font-size="11" fill="var(--text-light)">glTF 내보내기</text>
  <!-- panel 2: glTF / three.js -->
  <rect x="12" y="310" width="296" height="166" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="22" y="330" font-size="12" font-weight="700" fill="currentColor">glTF · three.js · Y 위</text>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4">
    <ellipse cx="77" cy="392" rx="3" ry="7"/>
    <ellipse cx="143" cy="392" rx="3" ry="7"/>
    <circle cx="110" cy="392" r="32"/>
    <path d="M104,423 L110,432 L116,423"/>
  </g>
  <path d="M78,392 A32,32 0 0 1 142,392 Q110,382 78,392 Z" fill="currentColor" fill-opacity="0.25"/>
  <line x1="110" y1="392" x2="110" y2="448" stroke="var(--lore-arcane)" stroke-width="2.2" marker-end="url(#m2-ax-arrow-fwd)"/>
  <line x1="110" y1="392" x2="52" y2="392" stroke="var(--accent-color)" stroke-width="2.2" marker-end="url(#m2-ax-arrow-right)"/>
  <circle cx="110" cy="392" r="3.5" fill="currentColor"/>
  <g fill="none" stroke-width="1.6">
    <g stroke="var(--lore-arcane)"><line x1="104" y1="458" x2="116" y2="458"/><line x1="110" y1="452" x2="110" y2="464"/><circle cx="110" cy="458" r="2.4"/></g>
    <g stroke="var(--accent-color)"><line x1="36" y1="392" x2="48" y2="392"/><line x1="42" y1="386" x2="42" y2="398"/><circle cx="42" cy="392" r="2.4"/></g>
  </g>
  <text x="100" y="462" text-anchor="end" font-size="11" fill="currentColor">HeadForward</text>
  <text x="16" y="378" font-size="11" fill="currentColor">HeadRight</text>
  <line x1="168" y1="350" x2="178" y2="350" stroke="var(--lore-arcane)" stroke-width="2.4"/>
  <line x1="168" y1="368" x2="178" y2="368" stroke="var(--accent-color)" stroke-width="2.4"/>
  <g font-size="11" fill="currentColor">
    <text x="182" y="354" font-weight="700">앞 = +Z</text>
    <text x="182" y="372" font-weight="700">오른쪽 = −X</text>
    <text x="182" y="390">위 = +Y (화면 밖)</text>
    <text x="182" y="416" fill="var(--text-light)">three.js 측정 (r187)</text>
    <text x="182" y="434">앞 → (0, 0, 1)</text>
    <text x="182" y="452">오른쪽 → (−1, 0, 0)</text>
  </g>
  <!-- source labels -->
  <rect x="12" y="490" width="64" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="44" y="504" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티</text>
  <text x="84" y="504" font-size="11" fill="currentColor">엠프티로 머리 축을 넘기는 발상</text>
  <text x="12" y="528" font-size="11" fill="currentColor">이름과 배치(30cm)는 이 모듈의 리그 규칙</text>
  <text x="12" y="548" font-size="11" fill="var(--text-light)">원신 본편의 방식은 공식 자료에 없다</text>
</svg>
<figcaption>위에서 본 같은 머리, 같은 두 화살표. 축 이름만 Blender(Z 위)와 glTF(Y 위)에서 다르고, 엠프티 위치에서 머리 위치를 빼면 좌표계와 상관없이 앞·오른쪽 벡터가 나온다.</figcaption>
</figure>

## 실습 1: Blender로 최소 리그와 표정 키 만들기

아래 스크립트는 **시험용 메시** 두 개에 최소 리그를 붙입니다. 목적은 파이프라인을 처음부터 끝까지 한 번 통과시키는 것입니다. 예쁜 표정은 다음 단계에서 손으로 조각합니다. 이 스크립트가 만든 `m2_rig_test.blend`는 M3의 맵 연결, M4의 툰 머티리얼, M5의 웹 내보내기까지 그대로 이어서 씁니다.

1. 시험용 메시를 만듭니다. 원뿔대 몸은 `Body`, 구 머리는 `Face`입니다. 오브젝트 이름과 메시 데이터 이름을 같게 둡니다. M4와 M5가 이 이름으로 얼굴 셰이더를 고릅니다. 셰이딩은 부드럽게(smooth) 두고 60도보다 꺾인 모서리만 날카롭게 남깁니다. 면마다 노멀이 끊기면 M4의 그림자 경계가 면 단위로 튀기 때문입니다. UV는 둘 다 정면에서 본 모양 그대로 폅니다. 그러면 이미지의 왼쪽이 캐릭터의 오른쪽입니다. 구 머리는 뒤통수가 같은 UV에 겹치지만, 실제 캐릭터에서 그 자리는 머리카락 메시입니다. 만든 것은 모두 `Character` 컬렉션에 넣습니다.
2. 뼈대 사슬을 만듭니다. Hips → Spine → Chest → Neck → Head를 연결(connect)하고, 모든 뼈의 roll을 앞 방향에 맞춥니다.
3. 자동 웨이트로 묶고, 웨이트가 하나도 없는 정점 수를 셉니다. 0이 아니면 그 정점은 내보낸 뒤 원점에 붙어 버립니다.
4. `Face`에 셰이프 키를 만듭니다. `Basis` 위에 `Blink_L`, `Gaze_Left`, `Gaze_Right`를 만들고, `Blink_R`은 KD-tree로 X 대칭 정점을 찾아 `Blink_L`의 변위를 뒤집어 만듭니다. `shape_key_add()`로 만든 키는 값이 1.0으로 시작하므로 0으로 내려 둡니다. 그대로 내보내면 glTF 메시의 기본 `weights`가 1이 되어, three.js에서 눈을 감은 얼굴로 불러와집니다.
5. 표정을 조합하는 드라이버를 겁니다. 아마추어에 커스텀 속성 `blink`를 만들고, 이 값 하나가 `Blink_L`과 `Blink_R`을 함께 움직이게 합니다. 드라이버 종류는 파이썬 식을 쓰지 않는 `AVERAGE`라서 "Auto Run Python Scripts"가 꺼진 파일에서도 계산됩니다.
6. 머리 방향 엠프티 두 개를 머리 뼈에 붙입니다.
7. 목을 30도 굽혀 머리 꼭대기 정점은 움직이고 발 정점은 그대로인지 확인합니다.
8. 몸을 좌우로 흔들고 고개를 드는 `Idle_Sway` 액션을 키프레임으로 만들고, `.blend`와 `.glb`로 저장합니다.

```python
import sys
from math import radians
from pathlib import Path

import bmesh
import bpy
from mathutils import Matrix, Vector, kdtree

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
OUT = Path(argv[0] if argv else "m2_out")
OUT.mkdir(parents=True, exist_ok=True)
if bpy.app.background:
    bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene
character = bpy.data.collections.new("Character")
scene.collection.children.link(character)
FORWARD = Vector((0, -1, 0))
HEAD_CENTER, HEAD_RADIUS = Vector((0, 0, 1.45)), 0.22

def new_mesh(name, bm, uv_of):
    uv = bm.loops.layers.uv.new("UVMap")
    for face in bm.faces:
        for loop in face.loops:
            loop[uv].uv = uv_of(loop.vert.co)
    me = bpy.data.meshes.new(name)
    bm.to_mesh(me)
    bm.free()
    me.shade_smooth()
    me.set_sharp_from_angle(angle=radians(60))
    obj = bpy.data.objects.new(name, me)
    character.objects.link(obj)
    return obj

def build_test_meshes():
    bm = bmesh.new()
    bmesh.ops.create_cone(bm, cap_ends=True, segments=16, radius1=0.25,
                          radius2=0.2, depth=1.2, matrix=Matrix.Translation((0, 0, 0.6)))
    sides = [e for e in bm.edges if abs(e.verts[0].co.z - e.verts[1].co.z) > 1e-4]
    bmesh.ops.subdivide_edges(bm, edges=sides, cuts=10)
    body = new_mesh("Body", bm, lambda co: (0.5 + co.x / 0.5, co.z / 1.2))
    bm = bmesh.new()
    bmesh.ops.create_uvsphere(bm, u_segments=48, v_segments=24, radius=HEAD_RADIUS,
                              matrix=Matrix.Translation(HEAD_CENTER))
    d = 2 * HEAD_RADIUS
    face = new_mesh("Face", bm, lambda co: (0.5 + co.x / d, 0.5 + (co.z - HEAD_CENTER.z) / d))
    return body, face

def build_armature():
    arm = bpy.data.objects.new("Rig", bpy.data.armatures.new("Rig"))
    character.objects.link(arm)
    bpy.context.view_layer.objects.active = arm
    bpy.ops.object.mode_set(mode="EDIT")
    chain = [("Hips", 0.1, 0.5), ("Spine", 0.5, 0.9), ("Chest", 0.9, 1.15),
             ("Neck", 1.15, 1.3), ("Head", 1.3, 1.7)]
    parent = None
    for name, z0, z1 in chain:
        eb = arm.data.edit_bones.new(name)
        eb.head, eb.tail = (0, 0, z0), (0, 0, z1)
        eb.align_roll(FORWARD)
        eb.parent, eb.use_connect = parent, parent is not None
        parent = eb
    bpy.ops.object.mode_set(mode="OBJECT")
    return arm

def bind_auto_weights(meshes, arm):
    bpy.ops.object.select_all(action="DESELECT")
    for mesh in meshes:
        mesh.select_set(True)
    arm.select_set(True)
    bpy.context.view_layer.objects.active = arm
    bpy.ops.object.parent_set(type="ARMATURE_AUTO")
    for mesh in meshes:
        unweighted = [v.index for v in mesh.data.vertices
                      if sum(g.weight for g in v.groups) < 1e-3]
        print(f"[weights] {mesh.name} vertices={len(mesh.data.vertices)} unweighted={len(unweighted)}")

def add_face_keys(mesh):
    mesh.shape_key_add(name="Basis")
    eye = Vector((0.08, -0.2, 1.48))

    def falloff(co, both, radius=0.06):
        center = Vector((abs(eye.x) if co.x >= 0 else -eye.x, eye.y, eye.z)) if both else eye
        return max(0.0, 1.0 - (co - center).length / radius)

    def blink(co, w):
        return Vector((0, 0, (eye.z - co.z) * 0.85 * w)) if co.z > eye.z - 0.01 else Vector()

    def gaze(co, w, side):
        return Vector((0.02 * side * w, 0, 0))

    def make_key(name, offset_fn, both=False):
        key = mesh.shape_key_add(name=name, from_mix=False)
        key.value = 0.0
        for v, kp in zip(mesh.data.vertices, key.data):
            w = falloff(v.co, both)
            kp.co = v.co + offset_fn(v.co, w) if w > 0 else v.co
        return key

    blink_l = make_key("Blink_L", blink)
    make_key("Gaze_Left", lambda co, w: gaze(co, w, +1), both=True)
    make_key("Gaze_Right", lambda co, w: gaze(co, w, -1), both=True)
    mirror_key(mesh, blink_l, "Blink_R")

def mirror_key(mesh, src, name):
    verts = mesh.data.vertices
    tree = kdtree.KDTree(len(verts))
    for v in verts:
        tree.insert(v.co, v.index)
    tree.balance()
    dst = mesh.shape_key_add(name=name, from_mix=False)
    dst.value = 0.0
    for v in verts:
        mirror_co = Vector((-v.co.x, v.co.y, v.co.z))
        _, j, dist = tree.find(mirror_co)
        delta = src.data[j].co - verts[j].co
        dst.data[v.index].co = v.co + Vector((-delta.x, delta.y, delta.z)) if dist < 1e-4 else v.co

def add_blink_driver(mesh, arm):
    arm["blink"] = 0.0
    arm.id_properties_ui("blink").update(min=0.0, max=1.0)
    keys = mesh.data.shape_keys.key_blocks
    for name in ("Blink_L", "Blink_R"):
        drv = keys[name].driver_add("value").driver
        drv.type = "AVERAGE"
        var = drv.variables.new()
        var.type = "SINGLE_PROP"
        var.targets[0].id = arm
        var.targets[0].data_path = '["blink"]'

def driver_check(mesh, arm):
    arm["blink"] = 0.5
    arm.update_tag()
    dg = bpy.context.evaluated_depsgraph_get()
    keys = mesh.evaluated_get(dg).data.shape_keys.key_blocks
    print(f"[driver] blink=0.5 -> Blink_L={keys['Blink_L'].value:.2f} Blink_R={keys['Blink_R'].value:.2f}")
    arm["blink"] = 0.0
    arm.update_tag()

def add_head_direction(arm):
    head = arm.data.bones["Head"]
    origin = arm.matrix_world @ head.head_local
    fwd = (arm.matrix_world.to_3x3() @ head.matrix_local.to_3x3().col[2]).normalized()
    left = (arm.matrix_world.to_3x3() @ head.matrix_local.to_3x3().col[0]).normalized()
    print(f"[head] forward(+Z)={tuple(round(c, 3) for c in fwd)} "
          f"left(+X)={tuple(round(c, 3) for c in left)}")
    bpy.context.view_layer.update()
    for name, axis in (("HeadForward", fwd), ("HeadRight", -left)):
        empty = bpy.data.objects.new(name, None)
        character.objects.link(empty)
        empty.parent, empty.parent_type, empty.parent_bone = arm, "BONE", "Head"
        bpy.context.view_layer.update()
        empty.matrix_world = Matrix.Translation(origin + axis * 0.3)

def add_idle_clip(arm):
    arm.animation_data_create()
    arm.animation_data.action = bpy.data.actions.new("Idle_Sway")
    for name, axis, deg in (("Spine", 2, 6), ("Head", 0, -8)):
        pb = arm.pose.bones[name]
        pb.rotation_mode = "XYZ"
        for frame, sign in ((1, 0), (20, 1), (40, 0)):
            pb.rotation_euler = (0, 0, 0)
            pb.rotation_euler[axis] = radians(deg * sign)
            pb.keyframe_insert("rotation_euler", frame=frame)
    scene.frame_start, scene.frame_end = 1, 40

def deform_check(body, face, arm):
    def evaluated_co(mesh, index):
        dg = bpy.context.evaluated_depsgraph_get()
        return mesh.evaluated_get(dg).data.vertices[index].co.copy()

    head_v = max(range(len(face.data.vertices)), key=lambda i: face.data.vertices[i].co.z)
    foot_v = min(range(len(body.data.vertices)), key=lambda i: body.data.vertices[i].co.z)
    before = evaluated_co(face, head_v), evaluated_co(body, foot_v)
    arm.pose.bones["Neck"].rotation_mode = "XYZ"
    arm.pose.bones["Neck"].rotation_euler.x = radians(30)
    bpy.context.view_layer.update()
    after = evaluated_co(face, head_v), evaluated_co(body, foot_v)
    print(f"[deform] head moved {(after[0] - before[0]).length:.3f} m, "
          f"foot moved {(after[1] - before[1]).length:.3f} m")
    arm.pose.bones["Neck"].rotation_euler.x = 0

body, face = build_test_meshes()
arm = build_armature()
bind_auto_weights((body, face), arm)
add_face_keys(face)
add_blink_driver(face, arm)
driver_check(face, arm)
add_head_direction(arm)
deform_check(body, face, arm)
add_idle_clip(arm)
print("[keys]", [k.name for k in face.data.shape_keys.key_blocks])
bpy.ops.wm.save_as_mainfile(filepath=str(OUT / "m2_rig_test.blend"), copy=True)
bpy.ops.export_scene.gltf(filepath=str(OUT / "m2_rig_test.glb"), export_format="GLB",
                          export_morph_animation=False)
print("[export]", (OUT / "m2_rig_test.glb").stat().st_size, "bytes")
```

실행은 백그라운드 Blender로 합니다. 스크립트는 백그라운드(`-b`)일 때만 장면을 공장 초기 상태로 비우므로, 작업 중인 파일을 열어 둔 Blender의 Text Editor에서 실수로 실행해도 그 파일을 지우지 않습니다.

```bash
blender --factory-startup -b --python m2_rig_test.py -- ./out
```

Blender 5.3에서 실행한 결과입니다. `Body` 192개와 `Face` 1,106개 정점 중 웨이트 없는 정점은 0개였습니다. `blink`를 0.5로 두자 `Blink_L`과 `Blink_R`이 함께 0.50이 되었습니다. 머리 뼈의 로컬 +Z는 (0, -1, 0)으로 캐릭터의 앞, 로컬 +X는 (1, 0, 0)으로 캐릭터의 왼쪽이 나왔습니다. 그래서 `HeadRight`는 로컬 -X 쪽에 놓입니다. 목을 30도 굽히자 머리 꼭대기 정점은 0.269m 움직였고 발 정점은 0.000m였습니다. 내보낸 `.glb`를 열어 보면 `HeadForward`와 `HeadRight`가 `Head` 관절 노드의 자식이고, `Face` 메시의 `extras.targetNames`에 네 개의 키 이름이, 애니메이션에 `Idle_Sway`(채널 15개)가 들어 있습니다. Blender 4.2에서는 실행해 보지 않았습니다.

**드라이버는 glTF로 건너가지 않습니다.** glTF에는 "속성 하나가 키 두 개를 움직인다"는 관계를 담을 자리가 없습니다. 남는 것은 샘플링된 값뿐입니다. 앞에서 본 매뉴얼의 조건은 뼈의 변환이 드라이버를 움직이는 경우였는데, `Face`가 `Rig`의 직계 자식인 이 파일은 커스텀 속성 드라이버만으로도 같은 일이 생겼습니다. 기본 설정으로 내보내면 `Idle_Sway`에 `Face`의 `weights` 채널이 하나 더 실려 채널이 15개에서 16개가 됩니다. `blink`를 키프레임하지 않았으므로 그 값은 계속 0입니다. 이 커리큘럼은 표정을 three.js 코드로 움직이므로, 믹서와 코드가 같은 모프 값을 두고 다투지 않도록 `export_morph_animation=False`로 이 채널을 뺍니다. Blender에서 키프레임한 표정 애니메이션을 그대로 내보내려면 이 옵션을 다시 켭니다.

**내 캐릭터로 옮기기.** `build_test_meshes()` 대신 M1의 메시를 쓰고, 뼈는 팔·다리까지 늘립니다. 직접 뼈를 놓기 부담스럽다면 Rigify의 메타리그로 시작해도 됩니다. 그다음 손으로 할 일은 다음과 같습니다.

- 깜빡임은 위 눈꺼풀이 아래로 내려오는 모양을 조각합니다. 위 스크립트의 깜빡임은 구를 눌러 놓은 근사일 뿐입니다.
- 입 모양은 `Mouth_A`, `Mouth_I`, `Mouth_U`, `Mouth_E`, `Mouth_O` 다섯 개로 시작합니다. 감정은 `Joy`, `Angry`, `Sad`처럼 3~5개를 눈썹·눈·입 조합으로 만듭니다.
- 대칭 키는 한쪽만 조각하고 `mirror_key()` 같은 코드로 짝을 만듭니다. 메시가 대칭이 아니면 KD-tree가 짝을 못 찾으니, 대칭 정점 수를 먼저 확인합니다.
- 시선은 눈 뼈를 돌리는 방법과 눈동자 영역을 옮기는 셰이프 키 방법이 있습니다. 눈을 평면 텍스처로 그리는 애니메이션풍 얼굴이라면 이 커리큘럼은 셰이프 키나 UV 이동을 권합니다. 이것은 이 커리큘럼의 선택이고 HoYo의 방식으로 확인된 것은 아닙니다.

## 실습 2: three.js에서 스킨과 모프 타깃 재생하기

three.js 쪽은 두 파일로 나눕니다. `character-rig.js`는 DOM이 없는 순수 로직이라 Node에서도 검사할 수 있고, `main.js`는 화면과 디버그 패널을 맡습니다. WebGLRenderer를 쓰고, three.js r187에서 확인했습니다. 델타 시간은 `THREE.Timer`에서 받습니다(core `THREE.Timer`는 r179부터 있고, 그 이전 버전은 `three/addons/misc/Timer.js`를 씁니다). r187의 `THREE.Clock`은 소스에 r183부터 지원 중단이라고 적혀 있고 경고를 냅니다.

1. `GLTFLoader`로 `.glb`를 불러옵니다.
2. `AnimationMixer`를 만들고 `Idle_Sway` 클립을 재생합니다. 문서대로 렌더 루프에서 초 단위 델타 시간을 `update()`에 넘깁니다([비HoYo 공식] [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html)).
3. `morphTargetDictionary`에서 키 이름을 읽어 슬라이더를 만들고, 슬라이더 값을 `morphTargetInfluences`에 씁니다.
4. `HeadForward`·`HeadRight`의 월드 위치에서 머리 위치를 빼 앞·오른쪽 벡터를 만들고, 화살표로 그립니다. M5의 얼굴 그림자 셰이더가 같은 계산으로 만든 두 벡터를 유니폼 `uHeadForward`, `uHeadRight`로 받습니다. M4의 Blender 노드도 같은 두 엠프티를 읽습니다.

```js
// character-rig.js
import * as THREE from 'three';

export function rigCharacter(gltf, clipName = 'Idle_Sway') {
  const root = gltf.scene;
  const mixer = new THREE.AnimationMixer(root);
  const clip = THREE.AnimationClip.findByName(gltf.animations, clipName);
  if (clip) mixer.clipAction(clip).play();

  const faces = [];
  root.traverse((o) => {
    if (o.isMesh && o.morphTargetDictionary) faces.push(o);
  });
  const names = faces.length ? Object.keys(faces[0].morphTargetDictionary) : [];

  function setExpression(name, value) {
    for (const mesh of faces) {
      const i = mesh.morphTargetDictionary[name];
      if (i !== undefined) mesh.morphTargetInfluences[i] = value;
    }
  }

  const head = root.getObjectByName('Head');
  const fwdNode = root.getObjectByName('HeadForward');
  const rightNode = root.getObjectByName('HeadRight');
  const origin = new THREE.Vector3();
  const forward = new THREE.Vector3();
  const right = new THREE.Vector3();

  function headAxes() {
    head.getWorldPosition(origin);
    fwdNode.getWorldPosition(forward).sub(origin).normalize();
    rightNode.getWorldPosition(right).sub(origin).normalize();
    return { origin, forward, right };
  }

  function update(dt) {
    mixer.update(dt);
    root.updateMatrixWorld(true);
  }

  return { mixer, names, setExpression, headAxes, update };
}

export function blinkValue(seconds, period = 4, duration = 0.15) {
  const t = seconds % period;
  return t < duration ? Math.sin((t / duration) * Math.PI) : 0;
}
```

```js
// main.js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import GUI from 'three/addons/libs/lil-gui.module.min.js';
import { rigCharacter, blinkValue } from './character-rig.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x2b2f36);
scene.add(new THREE.HemisphereLight(0xffffff, 0x404040, 1.5));
const sun = new THREE.DirectionalLight(0xffffff, 2);
sun.position.set(2, 3, 2);
scene.add(sun);
const camera = new THREE.PerspectiveCamera(35, innerWidth / innerHeight, 0.1, 50);
camera.position.set(0, 1.4, 3);
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1.1, 0);

const gltf = await new GLTFLoader().loadAsync('./m2_rig_test.glb');
gltf.scene.traverse((o) => {
  if (o.isSkinnedMesh) o.material = new THREE.MeshToonMaterial({ color: 0xd8d4cc });
});
scene.add(gltf.scene, new THREE.SkeletonHelper(gltf.scene));
const rig = rigCharacter(gltf);

const fwdArrow = new THREE.ArrowHelper(new THREE.Vector3(0, 0, 1), new THREE.Vector3(), 0.5, 0x4da3ff);
const rightArrow = new THREE.ArrowHelper(new THREE.Vector3(1, 0, 0), new THREE.Vector3(), 0.5, 0xff5a5a);
scene.add(fwdArrow, rightArrow);

const params = { play: true, autoBlink: false };
const weights = Object.fromEntries(rig.names.map((n) => [n, 0]));
const gui = new GUI({ title: 'M2 rig debug' });
gui.add(params, 'play').name('Idle_Sway 재생');
gui.add(params, 'autoBlink').name('자동 깜빡임');
for (const name of rig.names) {
  gui.add(weights, name, 0, 1, 0.01).onChange((v) => rig.setExpression(name, v));
}

const timer = new THREE.Timer();
renderer.setAnimationLoop(() => {
  timer.update();
  rig.update(params.play ? timer.getDelta() : 0);
  if (params.autoBlink) {
    const v = blinkValue(timer.getElapsed());
    rig.setExpression('Blink_L', v);
    rig.setExpression('Blink_R', v);
  }
  const { origin, forward, right } = rig.headAxes();
  fwdArrow.position.copy(origin);
  fwdArrow.setDirection(forward);
  rightArrow.position.copy(origin);
  rightArrow.setDirection(right);
  controls.update();
  renderer.render(scene, camera);
});

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
```

시험 메시에는 머티리얼이 없어서 `GLTFLoader`의 기본 머티리얼(`metalness: 1`)로 들어오고, 환경 맵이 없으면 검게 보입니다. 그래서 `MeshToonMaterial`로 바꿔 끼웠습니다.

three.js r187에서 확인한 값입니다. Node에서 `GLTFLoader.parseAsync()`로 위 `.glb`를 읽어 `rigCharacter()`를 호출하자 클립은 `Idle_Sway` 하나(1.67초, 트랙 15개), 모프 이름은 `Blink_L`, `Gaze_Left`, `Gaze_Right`, `Blink_R`이었습니다. 0초에서 앞 벡터는 (0, 0, 1), 오른쪽 벡터는 (-1, 0, 0)이었습니다. Blender의 앞(-Y)이 glTF의 +Z로 바뀐 것입니다. 고개를 8도 드는 키(프레임 20)가 놓인 20/24초에서는 앞 벡터가 처음보다 8.00도 기울어, 키가 three.js까지 도착했음을 확인했습니다. 클립을 재생하는 중에 `setExpression('Blink_L', 0.7)`로 넣은 값도 믹서 갱신 뒤에 0.7로 남았습니다. 같은 페이지를 헤드리스 Chrome(SwiftShader WebGL)에서 열어 콘솔 오류 없이 그려지는 것도 봤습니다.

시험 리그의 클립은 제자리에서 흔들리는 `Idle_Sway`뿐입니다. 팔다리가 있는 내 캐릭터에서는 걷기 클립을 만들어 같은 페이지에서 재생하는 것이 이 모듈의 목표입니다.

**드라이버와 보정 셰이프를 three.js로 옮길 때.** glTF에는 "속성 하나로 두 키를 움직인다"나 "관절 각도로 셰이프 키를 섞는다"는 관계가 없습니다. Blender에서 드라이버로 만든 조합은 샘플링된 애니메이션 값으로만 남고, 이 모듈은 그 채널도 뺐습니다. 그래서 같은 관계를 코드로 다시 씁니다. 위 `main.js`의 자동 깜빡임이 `Blink_L`과 `Blink_R`에 같은 값을 넣는 두 줄이 `blink` 드라이버의 웹 버전입니다. 보정 키도 같습니다. 렌더 루프에서 뼈의 회전 각도를 읽어 `setExpression()`으로 보정 키 값을 직접 넣습니다. 이것이 Character Joint Fix를 웹에서 흉내 내는 가장 짧은 길입니다.

## 시간에 따른 표정: 깜빡임, 감정 전환, 입 모양

셰이프 키는 만들어 두기만 하면 정지 표정입니다. 얼굴이 살아 보이려면 **같은 키 값을 시간에 따라 움직이는 클립**이 필요합니다. 새 키를 만들 필요는 없습니다. 위에서 만든 `Blink_L`, `Blink_R`과 앞 절에서 손으로 만들기로 한 `Joy`, `Sad`, `Mouth_A`~`Mouth_O`의 `value`에 키프레임을 찍습니다. 판단 기준은 세 가지입니다.

1. **깜빡임은 닫는 쪽이 빠르고 여는 쪽이 느립니다.** 24fps에서 3프레임에 닫고, 1프레임 머무르고, 5프레임에 엽니다. 간격은 3~5초 사이에서 흔들고, 가끔 한 번 더 깜빡이게 합니다. 일정한 주기로 깜빡이면 기계처럼 보입니다.
2. **감정 전환은 교차 페이드입니다.** 앞 감정을 1에서 0으로, 뒤 감정을 0에서 1로 같은 구간에 내리고 올립니다. 합이 1로 유지되면 중간에 표정이 풀리거나 겹쳐 터지지 않습니다. 12프레임(0.5초) 안팎이 읽기 쉽습니다.
3. **입 모양은 겹쳐 이어 붙입니다.** 모음 하나를 4프레임쯤 유지하고, 다음 모음이 시작될 때 앞 모음이 아직 조금 남도록 합니다. 칸칸이 끊어 켜고 끄면 입이 깜박거립니다.

아래 스크립트는 위의 `m2_rig_test.py`가 저장한 `m2_rig_test.blend`를 열어 이 세 가지를 키프레임으로 만듭니다. 시험 리그에는 `Joy`, `Sad`, `Mouth_*` 키가 아직 없으므로, 없는 이름만 변위가 0인 자리표시 키로 만들어 타이밍부터 확인합니다. 내 캐릭터에서는 같은 이름으로 손으로 조각한 키가 이미 있으니 이 단계는 건너뜁니다. `Blink_L`과 `Blink_R`은 `blink` 드라이버가 값을 쥐고 있어 키프레임을 직접 찍지 못하므로, 아마추어의 `blink` 속성에 키를 찍습니다. 얼굴 클립은 몸 클립(`Idle_Sway`)과 따로 `Face_Blink`, `Face_Expression` 액션으로 둡니다. 그래야 몸과 얼굴을 섞어 쓸 수 있습니다.

```python
import random
import sys
from pathlib import Path

import bpy
from bpy_extras import anim_utils

argv = sys.argv[sys.argv.index("--") + 1:]
SRC, OUT = Path(argv[0]), Path(argv[1])
bpy.ops.wm.open_mainfile(filepath=str(SRC))
scene = bpy.context.scene
scene.render.fps = 24
scene.frame_start, scene.frame_end = 1, 300
rig, face = bpy.data.objects["Rig"], bpy.data.objects["Face"]
blocks = face.data.shape_keys.key_blocks

PLACEHOLDERS = ("Joy", "Sad", "Mouth_A", "Mouth_I", "Mouth_U", "Mouth_E", "Mouth_O")
for name in PLACEHOLDERS:
    if name not in blocks:
        face.shape_key_add(name=name, from_mix=False).value = 0.0

idle = rig.animation_data.action
idle.use_fake_user = True

def ramp(owner, data_path, points, setter):
    for frame, value in points:
        setter(value)
        owner.keyframe_insert(data_path, frame=frame)

def key_blink(frame, value):
    ramp(rig, '["blink"]', [(frame, value)], lambda v: rig.__setitem__("blink", v))

def key_shape(name, points):
    kb = blocks[name]
    ramp(kb, "value", points, lambda v: setattr(kb, "value", v))

rig.animation_data.action = bpy.data.actions.new("Face_Blink")
rig.animation_data.action.use_fake_user = True
rng = random.Random(7)
frame = 1
key_blink(frame, 0.0)
while True:
    frame += rng.randint(72, 120)
    if frame > 285:
        break
    starts = [frame]
    if rng.random() < 0.2:
        starts.append(frame + 14)
    for s in starts:
        key_blink(s, 0.0)
        key_blink(s + 3, 1.0)
        key_blink(s + 4, 1.0)
        key_blink(s + 9, 0.0)

key_shape("Joy", [(1, 0.0), (25, 0.0), (37, 1.0), (97, 1.0), (109, 0.0)])
key_shape("Sad", [(1, 0.0), (97, 0.0), (109, 1.0), (169, 1.0), (181, 0.0)])

for i, vowel in enumerate("AIUEO"):
    s = 30 + i * 6
    key_shape(f"Mouth_{vowel}", [(s - 2, 0.0), (s, 1.0), (s + 3, 1.0), (s + 5, 0.0)])

face.data.shape_keys.animation_data.action.name = "Face_Expression"
face.data.shape_keys.animation_data.action.use_fake_user = True

def channels(action, owner):
    slot = owner.animation_data.action_slot
    bag = anim_utils.action_get_channelbag_for_slot(action, slot)
    return {fc.data_path: len(fc.keyframe_points) for fc in bag.fcurves}

for action, owner in ((rig.animation_data.action, rig), (face.data.shape_keys.animation_data.action, face.data.shape_keys)):
    print(f"[clip] {action.name} frames={tuple(int(x) for x in action.frame_range)} keys={channels(action, owner)}")

def sample(frame):
    scene.frame_set(frame)
    ev = face.evaluated_get(bpy.context.evaluated_depsgraph_get()).data.shape_keys.key_blocks
    return {n: round(ev[n].value, 2) for n in ("Blink_L", "Blink_R", "Joy", "Sad", "Mouth_A", "Mouth_I")}

blinks = [f for f in range(1, 291) if sample(f)["Blink_L"] > 0.99]
print("[blink] closed frames:", blinks)
for f in (30, 36, 37, 100, 103, 109, 175):
    print(f"[sample] frame {f}: {sample(f)}")
assert all(sample(f)["Blink_L"] == sample(f)["Blink_R"] for f in range(1, 300, 7))

OUT.mkdir(parents=True, exist_ok=True)
bpy.ops.export_scene.gltf(filepath=str(OUT / "face_anim.glb"), export_format="GLB",
                          export_morph_animation=True)
print("[export]", (OUT / "face_anim.glb").stat().st_size, "bytes")
```

실행은 M2 스크립트 뒤에 이어서 합니다.

```bash
blender --factory-startup -b --python m2_face_anim.py -- ./out/m2_rig_test.blend ./out_face
```

Blender 5.3에서 실행한 결과입니다. `Face_Blink`에는 `blink` 키가 13개, `Face_Expression`에는 `Joy`·`Sad` 5개씩과 `Mouth_*` 4개씩이 들어갔습니다. 깜빡임으로 완전히 닫힌 프레임은 96·97, 193·194, 269·270이었고, 아래 표는 프레임을 옮겨 가며 평가된 값을 읽은 것입니다.

| 프레임 | `Blink_L` / `Blink_R` | `Joy` | `Sad` | 비고 |
| --- | --- | --- | --- | --- |
| 36 | 0.00 / 0.00 | 0.98 | 0.00 | `Mouth_I`가 1.0 |
| 100 | 0.35 / 0.35 | 0.84 | 0.16 | 깜빡임 도중, 교차 페이드 시작 직후 |
| 103 | 0.00 / 0.00 | 0.50 | 0.50 | 교차 페이드 한가운데 |
| 109 | 0.00 / 0.00 | 0.00 | 1.00 | 전환 끝 |

`Joy`와 `Sad`의 합이 전환 구간에서 1로 유지되었고, `Blink_R`은 드라이버를 거쳐 샘플한 모든 프레임에서 `Blink_L`과 같은 값이었습니다. 키 사이는 Blender 기본 보간(베지어)이라 프레임 30의 `Joy`는 0.38처럼 선형이 아닌 값이 나옵니다. 이 타이밍은 눈으로 보며 고칠 시작점일 뿐입니다.

**glTF로 내보낼 때.** M2의 내보내기는 `export_morph_animation=False`였습니다. 얼굴 클립을 `.glb`에 싣는 이 절은 이 옵션을 켭니다. 위 스크립트가 켜고 내보낸 `.glb`에서 `Face_Expression`은 `Face`의 `weights` 채널 하나로 실렸고, `targetNames`는 `Blink_L`, `Gaze_Left`, `Gaze_Right`, `Blink_R`, `Joy`, `Sad`, `Mouth_A`~`Mouth_O` 열한 개였습니다. `Face_Blink`는 드라이버가 샘플링된 `weights` 채널을 실었고, `Idle_Sway`에도 `weights` 채널이 함께 실렸습니다. 이 `.glb`를 three.js에서 재생해 보지는 않았습니다.

three.js에서는 **한 키의 주인을 하나만** 정합니다. 클립으로 재생하면 믹서가 값을 쓰고, 코드로 움직이면 `setExpression()`이 값을 씁니다. 둘이 같은 키를 쓰면 다툽니다. 코드로 움직이기로 했다면 위 `blinkValue()`의 대칭 사인 곡선 대신, 닫기와 열기의 속도를 따로 두는 곡선과 감정 교차 페이드를 쓸 수 있습니다.

```js
export function blinkCurve(t, close = 0.125, hold = 0.04, open = 0.21) {
  if (t < 0 || t > close + hold + open) return 0;
  if (t < close) return t / close;
  if (t < close + hold) return 1;
  return 1 - (t - close - hold) / open;
}

export function crossfade(t, duration = 0.5) {
  const x = Math.min(Math.max(t / duration, 0), 1);
  const e = x * x * (3 - 2 * x);
  return [1 - e, e];
}
```

`blinkCurve(0.0625)`는 0.5(닫는 중간), `blinkCurve(0.15)`는 1(닫힌 채 유지), `crossfade(0.25)`는 `[0.5, 0.5]`를 돌려 주는 것을 Node에서 확인했습니다. 렌더 루프에서는 깜빡임 시작 시각을 기준으로 `t`를 계산해 `Blink_L`·`Blink_R`에 같은 값을 넣고, 감정은 `crossfade()`의 두 값을 이전·다음 감정 키에 넣습니다.

## 산출물과 완료 기준

**산출물.** 내 캐릭터의 `.blend`(뼈대, 웨이트, 표정 셰이프 키와 이를 조합하는 드라이버, 깜빡임·감정 전환·입 모양 키프레임 클립, 머리 방향 엠프티), 내보낸 `.glb`, 그리고 걷기 또는 대기 클립을 재생하며 표정 슬라이더와 머리 축 화살표를 보여 주는 three.js 디버그 페이지입니다. 관절별 웨이트 수정 기록을 함께 남깁니다.

- [ ] **뼈대와 웨이트**: 어깨·팔꿈치·무릎·목 변형 검사
- [ ] **표정 셰이프 키**: 깜빡임·입 모양·감정 세트, 좌우 대칭 처리
- [ ] **표정 클립**: 깜빡임 타이밍, 감정 교차 페이드, 입 모양 순서를 키프레임으로 확인
- [ ] **glTF 왕복 검사**: three.js에서 스킨과 모프 타깃이 Blender와 같게 움직이는지 확인

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰하며 본 장면입니다. 몸의 움직임을 아마추어 대신 지오메트리 노드와 드라이버로 만들어서, Blender 안에서는 움직였지만 glTF 스키닝으로는 내보낼 수 없었습니다. 눈도 움직이지 않는 그림 평면이었습니다. 뼈대와 깜빡임·시선 셰이프 키는 모델링 직후에 넣어야 나중에 되돌아가는 비용이 작습니다.

## 정리

- 몸은 뼈대와 스킨 웨이트, 얼굴은 셰이프 키로 만듭니다. 그래야 glTF를 거쳐 three.js의 `SkinnedMesh`와 모프 타깃으로 그대로 넘어갑니다.
- 붕괴3rd 발표는 표정을 블렌드 셰이프로 만들고 관절 각도로 보정 셰이프를 섞습니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)). 드라이버는 glTF로 건너가지 않으므로 웹에서는 그 관계를 코드로 다시 씁니다.
- 표정은 만들고 끝이 아니라 시간에 따라 움직여야 살아 보입니다. 깜빡임은 닫기를 빠르게, 감정 전환은 합이 1인 교차 페이드로, 입 모양은 겹쳐 이어 붙입니다.
- 자동 웨이트는 출발점입니다. 관절을 각도별로 굽혀 보고 고친 기록이 이 모듈의 핵심 산출물입니다.
- 머리 뼈의 roll을 정리하고 앞·오른쪽 엠프티를 심어 두면, 얼굴 그림자 셰이더가 좌표계 변환을 몰라도 머리 방향을 읽습니다.

### 다음 학습 (Next Learning)

- 이전: [M1 스타일라이즈드 캐릭터 모델링과 토폴로지](/2026/11/21/hoyo-style-m1-character-modeling-topology.html)
- 다음: [M3 텍스처와 툰 맵, 램프·라이트맵·SDF 얼굴 그림자](/2026/11/21/hoyo-style-m3-texturing-toon-maps.html)
- [HoYo-Style 3D Overview 커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 커리큘럼 제안의 F2 Rigging-and-Facial-Expression(보정 셰이프 키와 glTF 왕복 검증)과 F7 Character-Animation-for-Web (시리즈 예정)

## 참고 자료

**[공식]**

- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018 슬라이드. 블렌드 셰이프 표정, Character Joint Fix

**[공식·보도]**

- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰(Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html), 2024-12-11. 시네마틱 리그와 얼굴 보조 컨트롤러

**[커뮤니티]**

- festivities, [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders). 머리 뼈에 묶은 Head Origin 엠프티(추출 에셋 전제, 기법만 참고)
- Jideeh1, [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader). Head Direction 엠프티와 face vectors 지오메트리 노드(추출 에셋 전제, 기법만 참고)
- [Anime Shading Plus, Face Shadow Map Creation and Baking Workflow](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html). 얼굴 방향용 머리 뼈 지정

**[비HoYo 공식]**

- [Blender 매뉴얼, glTF 2.0 가져오기·내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html). 셰이프 키, 스킨 영향 수, 드라이버 샘플링 조건
- three.js [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
