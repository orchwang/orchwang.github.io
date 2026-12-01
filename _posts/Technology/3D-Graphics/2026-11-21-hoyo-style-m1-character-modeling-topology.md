---
layout: post
title: "HoYo-Style 3D M1: 스타일라이즈드 캐릭터 모델링과 토폴로지"
date: 2026-11-21 00:02:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, modeling, topology, gltf]
published: true
excerpt: "툰 셰이딩은 메시의 노멀을 숨기지 않고 드러내므로, 그림자가 깨끗하게 떨어지는 형태와 관절에서 무너지지 않는 엣지 흐름을 함께 만들어야 합니다. Blender에서 오리지널 캐릭터의 베이스 메시를 만들고 bpy 검사 스크립트로 삼각형 수·ngon·스케일·모디파이어를 점검한 뒤, three.js glTF 디버그 뷰어로 와이어프레임과 노멀을 확인합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="같은 애니메이션풍 얼굴 두 개가 나란히 있고, 두 얼굴 모두 왼쪽 위에서 같은 방향의 빛을 받아 2단 툰 그림자가 오른쪽에 진다. 왼쪽 얼굴은 울퉁불퉁한 불규칙 메시라 그림자 경계가 톱니처럼 찢어지고 볼과 코 밑에 그림자 섬이 생긴다. 오른쪽 얼굴은 눈과 입을 감싸는 동심원 루프, 코 옆에서 입가로 내려오는 루프, 작은 쐐기 모양 코를 가진 정리된 메시라 그림자 경계가 한 줄로 깨끗하다. 아래 주석: 엣지 흐름은 일반 원칙이며 HoYo 공식 규칙이 아니다." viewBox="0 0 320 300" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>같은 빛, 다른 메시 — 툰 그림자 경계는 메시를 드러낸다</title>
  <defs>
    <marker id="m1-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="m1-hdr-face">
      <path d="M-40,-18 C-40,-50 40,-50 40,-18 C40,12 20,40 0,48 C-20,40 -40,12 -40,-18 Z"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">같은 빛, 다른 메시</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">툰 그림자 경계는 메시를 그대로 드러낸다</text>
  <circle cx="22" cy="62" r="7" fill="var(--gold)"/>
  <text x="34" y="66" font-size="11" fill="var(--text-light)">같은 방향의 빛</text>
  <g stroke="currentColor" stroke-width="1.8">
    <line x1="40" y1="76" x2="62" y2="98" marker-end="url(#m1-hdr-arrow)"/>
    <line x1="196" y1="76" x2="218" y2="98" marker-end="url(#m1-hdr-arrow)"/>
  </g>
  <line x1="160" y1="80" x2="160" y2="268" stroke="currentColor" stroke-width="1" stroke-opacity="0.3" stroke-dasharray="3 3"/>
  <g transform="translate(82,176)">
    <path d="M-40,-18 C-40,-50 40,-50 40,-18 C40,12 20,40 0,48 C-20,40 -40,12 -40,-18 Z" fill="currentColor" fill-opacity="0.1"/>
    <g fill="currentColor" fill-opacity="0.35" clip-path="url(#m1-hdr-face)">
      <path d="M10,-50 L15,-42 L8,-34 L17,-26 L9,-18 L19,-10 L11,-2 L20,6 L12,14 L22,22 L14,30 L21,40 L16,50 L50,50 L50,-50 Z"/>
      <ellipse cx="-4" cy="22" rx="5" ry="3"/>
      <ellipse cx="-24" cy="18" rx="4" ry="3"/>
      <ellipse cx="-2" cy="-8" rx="3" ry="4"/>
    </g>
    <g fill="none" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.4" clip-path="url(#m1-hdr-face)">
      <path d="M-40,-12 L-20,-6 L-4,-14 L12,-4 L32,-12"/>
      <path d="M-38,8 L-16,14 L-2,4 L14,18 L34,6"/>
      <path d="M-28,28 L-10,34 L6,26 L22,36"/>
      <path d="M-20,-6 L-16,14 L-10,34"/>
      <path d="M-4,-14 L-2,4 L6,26"/>
      <path d="M12,-4 L14,18 L22,36"/>
      <path d="M-20,-6 L-2,4"/>
      <path d="M12,-4 L34,6"/>
      <path d="M-16,14 L6,26"/>
    </g>
    <g fill="currentColor" fill-opacity="0.7"><ellipse cx="-16" cy="2" rx="5" ry="7"/><ellipse cx="16" cy="2" rx="5" ry="7"/></g>
    <path d="M-5,30 Q0,32 5,30" fill="none" stroke="currentColor" stroke-width="1.4"/>
    <path d="M-43,-10 C-47,-50 -20,-62 0,-62 C20,-62 47,-50 43,-10 C36,-28 18,-34 0,-32 C-18,-34 -36,-28 -43,-10 Z" fill="currentColor" fill-opacity="0.5" stroke="currentColor" stroke-width="1.8"/>
    <path d="M-40,-18 C-40,-50 40,-50 40,-18 C40,12 20,40 0,48 C-20,40 -40,12 -40,-18 Z" fill="none" stroke="currentColor" stroke-width="1.8"/>
  </g>
  <g transform="translate(238,176)">
    <path d="M-40,-18 C-40,-50 40,-50 40,-18 C40,12 20,40 0,48 C-20,40 -40,12 -40,-18 Z" fill="currentColor" fill-opacity="0.1"/>
    <path d="M12,-50 C6,-20 4,10 12,50 L50,50 L50,-50 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#m1-hdr-face)"/>
    <g fill="none" stroke="var(--secondary-color)" stroke-width="1.2">
      <ellipse cx="-16" cy="2" rx="9" ry="11"/>
      <ellipse cx="-16" cy="2" rx="13" ry="15"/>
      <ellipse cx="16" cy="2" rx="9" ry="11"/>
      <ellipse cx="16" cy="2" rx="13" ry="15"/>
      <ellipse cx="0" cy="30" rx="9" ry="4"/>
      <ellipse cx="0" cy="30" rx="13" ry="7"/>
      <path d="M-6,12 Q-13,20 -13,30"/>
      <path d="M6,12 Q13,20 13,30"/>
    </g>
    <path d="M0,10 L4,19 L-1,20" fill="none" stroke="currentColor" stroke-width="1.4" stroke-linejoin="round"/>
    <g fill="currentColor" fill-opacity="0.7"><ellipse cx="-16" cy="2" rx="5" ry="7"/><ellipse cx="16" cy="2" rx="5" ry="7"/></g>
    <path d="M-5,30 Q0,32 5,30" fill="none" stroke="currentColor" stroke-width="1.4"/>
    <path d="M-43,-10 C-47,-50 -20,-62 0,-62 C20,-62 47,-50 43,-10 C36,-28 18,-34 0,-32 C-18,-34 -36,-28 -43,-10 Z" fill="currentColor" fill-opacity="0.5" stroke="currentColor" stroke-width="1.8"/>
    <path d="M-40,-18 C-40,-50 40,-50 40,-18 C40,12 20,40 0,48 C-20,40 -40,12 -40,-18 Z" fill="none" stroke="currentColor" stroke-width="1.8"/>
  </g>
  <g text-anchor="middle" fill="currentColor">
    <text x="82" y="246" font-size="12" font-weight="700">울퉁불퉁한 메시</text>
    <text x="82" y="262" font-size="11" fill="var(--text-light)">경계가 찢어지고 그림자 섬</text>
    <text x="238" y="246" font-size="12" font-weight="700">루프를 정리한 메시</text>
    <text x="238" y="262" font-size="11" fill="var(--text-light)">경계가 한 줄로 깨끗하다</text>
  </g>
  <text x="160" y="288" text-anchor="middle" font-size="11" fill="var(--text-light)">엣지 흐름은 일반 원칙 · HoYo 공식 규칙 아님</text>
</svg>
<figcaption>같은 빛, 같은 2단 툰 머티리얼. 울퉁불퉁한 메시(왼쪽)는 그림자 경계가 찢어지고 섬이 생기며, 눈·입을 감싼 루프와 단순한 코·턱(오른쪽)은 경계가 한 줄로 떨어진다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M0 아트 디렉션과 파이프라인](/2026/11/21/hoyo-style-m0-art-direction-pipeline.html) · 다음: [M2 리깅과 표정](/2026/11/21/hoyo-style-m2-rigging-facial-expression.html)

## 이 모듈에서 할 일

캐릭터 트랙(M1~M6b)의 첫 모듈입니다. M0의 콘셉트 시트에 적은 캐릭터를 **실시간 툰 셰이딩에 견디는 메시**로 만듭니다.

사실적인 렌더링에서는 부드러운 음영 그라디언트가 메시의 작은 굴곡을 덮어 줍니다. 툰 셰이딩은 반대입니다. 그림자를 두세 단계로 끊는 순간, 그 경계는 노멀이 특정 값을 지나는 선이 됩니다. 노멀이 조금만 울퉁불퉁해도 경계선이 찢어지고 얼룩이 생깁니다. 그래서 이 모듈은 두 가지를 함께 만듭니다. **그림자가 깨끗하게 떨어지는 형태**와 **관절과 표정에서 무너지지 않는 엣지 흐름**입니다.

여기서 정하는 것이 하나 더 있습니다. 삼각형 예산과 스케일입니다. 이 두 숫자는 디테일을 다듬기 **전에** 정해야 합니다. 나중에 줄이거나 바꾸면 리깅(M2), 텍스처(M3), 셰이딩(M4·M5)을 다시 해야 하기 때문입니다.

> **무엇을 닮게 만들지부터 정하려면:** [일러스트→3D 보강 연구](/2026/12/01/hoyo-style-illustration-to-character-model.html)를 함께 읽습니다. 몸·반바지·얼굴의 큰 형태를 기준 카메라로 승인한 뒤 토폴로지와 표면 디테일로 넘어가는 순서, 모발·표정처럼 원본에 없는 요소를 추가 설계로 분리하는 방법을 다룹니다. 마지막에는 사용자 제공 인체 시트 전용 실행 계획이 있습니다.

## 학습 목표

1. 툰 셰이딩의 그림자 경계가 왜 노멀의 작은 굴곡을 확대해 보여 주는지 설명하고, 얼룩진 메시와 깨끗한 메시를 같은 툰 머티리얼로 비교해 보여 준다.
2. 얼굴(눈·입 둘레 루프, 단순화한 코와 턱), 몸(관절마다 루프 3개 이상), 손의 엣지 흐름이 어디를 지나야 하는지 말한다.
3. 의상과 머리카락을 레이어별 객체로 나누는 이유를 리깅·텍스처·외곽선의 관점에서 설명한다.
4. 실시간용 삼각형 예산과 스케일(미터, glTF의 +Y 위)을 정하고, bpy 스크립트로 예산·ngon·적용 안 된 스케일·남은 모디파이어를 검사한다.
5. glTF로 내보낸 메시를 three.js에서 툰·노멀·와이어프레임 뷰로 확인하고, 삼각형 수가 Blender 검사 결과와 같은지 대조한다.

## 개념: 툰 셰이딩은 노멀을 그대로 보여 준다

가장 단순한 툰 셰이딩은 빛 방향과 노멀의 내적 `N·L`을 구하고, 그 값이 임계값보다 크면 밝은 색, 작으면 그림자 색을 칠합니다. M0에서 돌린 `MeshToonMaterial`의 2단 램프가 정확히 이 동작입니다. 그림자 경계는 화면 위에서 `N·L`이 임계값과 같아지는 등고선입니다.

등고선은 지형의 작은 굴곡에 민감합니다. 볼 위에 작은 움푹함 하나가 있으면 사실적인 셰이딩에서는 살짝 어두운 얼룩으로 끝나지만, 2단 셰이딩에서는 그림자 섬이 하나 생깁니다. 코, 입가, 광대처럼 굴곡이 많은 얼굴에서 이 문제가 가장 크게 드러납니다.

<figure class="post-figure">
<svg role="img" aria-label="위아래 두 패널. 위 패널: 빛이 왼쪽 위에서 오는 같은 구 두 개에 같은 자리의 작은 움푹함이 있다. 왼쪽의 부드러운 음영에서는 움푹함이 살짝 어두운 얼룩으로 끝나고, 오른쪽의 2단 툰 음영에서는 밝은 쪽 한가운데 그림자 섬이 하나 생긴다. 두 구를 움푹함 높이에서 가로지르는 점선이 아래 그래프의 한 줄이다. 아래 패널: 그 한 줄을 따라 잰 N·L 그래프. 빛 쪽에서 1에 가깝고 그늘 쪽으로 0까지 내려가는데, 움푹함 자리에서 값이 잠깐 움푹 떨어진다. 임계값(예 0.5) 점선과 곡선이 만나는 세 점에서 세로 점선이 내려와, 부드러운 음영 띠에서는 옅은 얼룩만 보이고 2단 툰 띠에서는 그림자 섬 하나와 본 그림자 경계가 생긴다." viewBox="0 0 320 562" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>툰 셰이딩은 노멀의 굴곡을 키운다 — N·L 등고선이 그림자 경계가 된다</title>
  <defs>
    <radialGradient id="m1-nl-smooth" cx="0.35" cy="0.35" r="0.75">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.03"/>
      <stop offset="0.55" stop-color="currentColor" stop-opacity="0.22"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.6"/>
    </radialGradient>
    <linearGradient id="m1-nl-line" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.03"/>
      <stop offset="0.3" stop-color="currentColor" stop-opacity="0.12"/>
      <stop offset="0.361" stop-color="currentColor" stop-opacity="0.3"/>
      <stop offset="0.405" stop-color="currentColor" stop-opacity="0.4"/>
      <stop offset="0.452" stop-color="currentColor" stop-opacity="0.3"/>
      <stop offset="0.508" stop-color="currentColor" stop-opacity="0.18"/>
      <stop offset="0.679" stop-color="currentColor" stop-opacity="0.3"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.57"/>
    </linearGradient>
    <clipPath id="m1-nl-ball">
      <circle cx="232" cy="146" r="46"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">툰 셰이딩은 노멀의 굴곡을 키운다</text>
  <rect x="8" y="34" width="304" height="216" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <text x="18" y="54" font-size="12" font-weight="700" fill="currentColor">① 같은 구, 작은 움푹함 하나</text>
  <circle cx="24" cy="74" r="6" fill="var(--gold)"/>
  <text x="36" y="78" font-size="11" fill="var(--text-light)">빛: 왼쪽 위</text>
  <circle cx="88" cy="146" r="46" fill="url(#m1-nl-smooth)"/>
  <ellipse cx="76" cy="150" rx="7" ry="5" fill="currentColor" fill-opacity="0.14"/>
  <circle cx="88" cy="146" r="46" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="232" cy="146" r="46" fill="currentColor" fill-opacity="0.08"/>
  <path d="M246,98 Q226,146 246,194 L282,194 L282,98 Z" fill="currentColor" fill-opacity="0.45" clip-path="url(#m1-nl-ball)"/>
  <ellipse cx="220" cy="150" rx="7" ry="5" fill="currentColor" fill-opacity="0.45"/>
  <circle cx="232" cy="146" r="46" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <g fill="none" stroke="var(--accent-color)" stroke-width="1.4" stroke-dasharray="3 2">
    <circle cx="76" cy="150" r="12"/>
    <circle cx="220" cy="150" r="12"/>
  </g>
  <g stroke="currentColor" stroke-width="1" stroke-opacity="0.5" stroke-dasharray="2 3">
    <line x1="38" y1="150" x2="138" y2="150"/>
    <line x1="182" y1="150" x2="282" y2="150"/>
  </g>
  <g text-anchor="middle" fill="currentColor">
    <text x="88" y="214" font-size="12" font-weight="700">부드러운 음영</text>
    <text x="88" y="232" font-size="11" fill="var(--text-light)">살짝 어두운 얼룩으로 끝남</text>
    <text x="232" y="214" font-size="12" font-weight="700">2단 툰 음영</text>
    <text x="232" y="232" font-size="11" fill="var(--text-light)">그림자 섬이 하나 생김</text>
  </g>
  <rect x="8" y="262" width="304" height="290" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <text x="18" y="282" font-size="12" font-weight="700" fill="currentColor">② 점선 한 줄을 따라 잰 N·L</text>
  <g stroke="currentColor" stroke-width="1.4" fill="none">
    <polyline points="44,300 44,430 296,430"/>
  </g>
  <text x="50" y="302" font-size="11" font-weight="700" fill="currentColor">N·L</text>
  <g font-size="11" fill="var(--text-light)" text-anchor="end">
    <text x="38" y="314">1</text>
    <text x="38" y="374">0.5</text>
    <text x="38" y="434">0</text>
  </g>
  <line x1="44" y1="370" x2="296" y2="370" stroke="var(--accent-color)" stroke-width="1.4" stroke-dasharray="5 3"/>
  <text x="50" y="364" font-size="11" fill="var(--text-light)">임계값</text>
  <path d="M44,316 C70,318 100,326 120,334 C132,340 134,390 146,390 C158,390 160,344 172,346 C190,350 205,362 215,370 C235,386 265,410 296,424" fill="none" stroke="currentColor" stroke-width="2"/>
  <g stroke="currentColor" stroke-width="1" stroke-opacity="0.45" stroke-dasharray="2 2">
    <line x1="135" y1="370" x2="135" y2="522"/>
    <line x1="158" y1="370" x2="158" y2="522"/>
    <line x1="215" y1="370" x2="215" y2="522"/>
  </g>
  <g fill="var(--accent-color)">
    <circle cx="135" cy="370" r="3"/>
    <circle cx="158" cy="370" r="3"/>
    <circle cx="215" cy="370" r="3"/>
  </g>
  <text x="44" y="446" font-size="11" fill="var(--text-light)">빛 쪽</text>
  <text x="296" y="446" text-anchor="end" font-size="11" fill="var(--text-light)">그늘 쪽</text>
  <text x="44" y="464" font-size="11" fill="currentColor">부드러운 음영</text>
  <rect x="44" y="470" width="252" height="14" fill="url(#m1-nl-line)" stroke="currentColor" stroke-width="1"/>
  <text x="44" y="502" font-size="11" fill="currentColor">2단 툰 음영</text>
  <rect x="44" y="508" width="252" height="14" fill="currentColor" fill-opacity="0.06" stroke="currentColor" stroke-width="1"/>
  <g fill="currentColor" fill-opacity="0.45">
    <rect x="135" y="508" width="23" height="14"/>
    <rect x="215" y="508" width="81" height="14"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="146" y="540">그림자 섬</text>
    <text x="226" y="540">그림자 경계</text>
  </g>
</svg>
<figcaption>툰 그림자 경계는 N·L이 임계값과 같아지는 등고선이다. 부드러운 음영에서 옅은 얼룩으로 끝나는 움푹함이 2단 툰에서는 그림자 섬이 된다. 임계값 0.5는 예시 값이다.</figcaption>
</figure>

호요버스 계열 공식 자료도 이 문제를 메시 형태만으로 풀지 않습니다. [공식] [Unite Tokyo 2018 붕괴3rd 발표](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)는 "Facial shading tweak"를 소개합니다. 정점 색 마스크로 얼굴의 확산 그림자를 줄이는 장치입니다. 원신에 대해서는 얼굴에 전용 그림자 마스크와 동적 라이트맵을 써서 어느 방향의 빛에서도 셰이딩을 유지한다는 [공식·보도] [패미통 리포트](https://www.famitsu.com/news/202107/23228135.html)가 있습니다. 같은 문제를 Blender Studio는 실루엣에서 만든 **단순화한 노멀**로 셰이딩하는 방법으로 풀었습니다([비HoYo 공식] [Cartoon Character Shading with Geometry Nodes](https://studio.blender.org/blog/cartoon-character-shading-with-geometry-nodes)).

이 모듈의 결론은 두 가지입니다. 첫째, 메시 단계에서 굴곡을 줄입니다. 코는 작은 쐐기, 턱은 넓은 면 몇 장, 볼은 큰 곡면 하나로 둡니다. 둘째, 얼굴 그림자를 메시만으로 완벽하게 만들려 하지 않습니다. 그 일은 M3의 얼굴 그림자 맵이 맡습니다.

**토폴로지 규칙 자체를 설명한 호요버스 공식 자료는 찾지 못했습니다.** 아래의 엣지 흐름 규칙은 실시간 캐릭터 모델링의 일반 원칙과 이 커리큘럼의 기준입니다. HoYo의 규칙이라고 읽으면 안 됩니다.

## 개념: 변형과 표정을 위한 엣지 흐름

메시는 두 번 움직입니다. M2에서 뼈대가 관절을 굽히고, 셰이프 키가 얼굴을 바꿉니다. 엣지 흐름은 이 움직임이 지나갈 길입니다.

<figure class="post-figure">
<svg role="img" aria-label="엣지 흐름 그림. 맨 위 표식: 일반 원칙이자 이 커리큘럼의 기준이며 HoYo 공식 규칙이 아니다. 위 패널은 얼굴 정면의 엣지 흐름도다. 1 눈 둘레를 동심원 루프 2~3겹이 감싼다. 2 입 둘레도 동심원 루프 2~3겹이 감싼다. 3 코 옆에서 입가로 내려오는 루프가 두 영역을 잇는다. 4 코는 옆에서 보이는 작은 쐐기다. 5 턱은 넓은 면 몇 장이다. 아래 패널은 팔꿈치 옆모습 세 개다. 굽히기 전에는 관절에 루프 3개가 있다. 루프 3개로 굽히면 바깥쪽이 둥글게 남아 부피를 지킨다. 루프 1개로 굽히면 접힌 빨대처럼 꺾이고 꺾인 자리에 날카로운 그림자 띠가 생긴다. 맨 아래: 대상은 어깨, 팔꿈치, 손목, 고관절, 무릎, 손가락 마디." viewBox="0 0 320 572" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>변형이 지나갈 길 — 얼굴 루프와 관절 루프</title>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">변형이 지나갈 길, 엣지 흐름</text>
  <rect x="12" y="32" width="158" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2"/>
  <text x="91" y="47" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">일반 원칙 · 이 커리큘럼 기준</text>
  <text x="178" y="47" font-size="11" fill="var(--text-light)">HoYo 공식 규칙 아님</text>
  <rect x="8" y="62" width="304" height="310" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <text x="18" y="82" font-size="12" font-weight="700" fill="currentColor">① 얼굴 정면</text>
  <g transform="translate(0,-30)">
    <path d="M100,175 C100,120 220,120 220,175 C220,225 190,268 160,280 C130,268 100,225 100,175 Z" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.8"/>
    <g fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.45">
      <path d="M104,200 L124,256 L160,280"/>
      <path d="M216,200 L196,256 L160,280"/>
    </g>
    <g fill="none" stroke="var(--secondary-color)" stroke-width="1.4">
      <ellipse cx="136" cy="196" rx="13" ry="10"/>
      <ellipse cx="136" cy="196" rx="18" ry="14"/>
      <ellipse cx="184" cy="196" rx="13" ry="10"/>
      <ellipse cx="184" cy="196" rx="18" ry="14"/>
      <ellipse cx="160" cy="252" rx="15" ry="6"/>
      <ellipse cx="160" cy="252" rx="21" ry="10"/>
      <path d="M150,214 Q139,232 139,252"/>
      <path d="M170,214 Q181,232 181,252"/>
    </g>
    <g fill="currentColor" fill-opacity="0.6">
      <ellipse cx="136" cy="196" rx="8" ry="5"/>
      <ellipse cx="184" cy="196" rx="8" ry="5"/>
    </g>
    <path d="M150,252 Q160,255 170,252" fill="none" stroke="currentColor" stroke-width="1.6"/>
    <path d="M160,214 L166,232 L159,234" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
    <g stroke="currentColor" stroke-width="1">
      <line x1="88" y1="196" x2="117" y2="196"/>
      <line x1="88" y1="252" x2="138" y2="252"/>
      <line x1="236" y1="240" x2="182" y2="240"/>
      <line x1="236" y1="212" x2="168" y2="229"/>
      <line x1="236" y1="272" x2="180" y2="267"/>
    </g>
    <g fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.6">
      <circle cx="80" cy="196" r="8"/>
      <circle cx="80" cy="252" r="8"/>
      <circle cx="244" cy="240" r="8"/>
      <circle cx="244" cy="212" r="8"/>
      <circle cx="244" cy="272" r="8"/>
    </g>
    <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
      <text x="80" y="200">1</text>
      <text x="80" y="256">2</text>
      <text x="244" y="244">3</text>
      <text x="244" y="216">4</text>
      <text x="244" y="276">5</text>
    </g>
  </g>
  <g fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.6">
    <circle cx="26" cy="284" r="8"/>
    <circle cx="26" cy="302" r="8"/>
    <circle cx="26" cy="320" r="8"/>
    <circle cx="26" cy="338" r="8"/>
    <circle cx="26" cy="356" r="8"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="26" y="288">1</text>
    <text x="26" y="306">2</text>
    <text x="26" y="324">3</text>
    <text x="26" y="342">4</text>
    <text x="26" y="360">5</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="40" y="288">눈 둘레: 동심원 루프 2~3겹</text>
    <text x="40" y="306">입 둘레: 동심원 루프 2~3겹</text>
    <text x="40" y="324">코 옆에서 입가로 내려오는 루프</text>
    <text x="40" y="342">코: 옆에서 보이는 작은 쐐기</text>
    <text x="40" y="360">턱: 넓은 면 몇 장</text>
  </g>
  <rect x="8" y="382" width="304" height="180" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <text x="18" y="402" font-size="12" font-weight="700" fill="currentColor">② 팔꿈치 옆모습 · 관절 루프</text>
  <rect x="16" y="446" width="88" height="22" rx="10" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-width="1.6"/>
  <g fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.4">
    <ellipse cx="28" cy="457" rx="3" ry="11"/>
    <ellipse cx="92" cy="457" rx="3" ry="11"/>
  </g>
  <g fill="none" stroke="var(--secondary-color)" stroke-width="1.4">
    <ellipse cx="50" cy="457" rx="3" ry="11"/>
    <ellipse cx="60" cy="457" rx="3" ry="11"/>
    <ellipse cx="70" cy="457" rx="3" ry="11"/>
  </g>
  <path d="M116,446 L149,446 L149,416 L171,416 L171,454 Q171,468 157,468 L116,468 Z" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
  <g fill="none" stroke="var(--secondary-color)" stroke-width="1.4">
    <line x1="138" y1="446" x2="138" y2="468"/>
    <line x1="149" y1="446" x2="166" y2="463"/>
    <line x1="149" y1="437" x2="171" y2="437"/>
  </g>
  <path d="M216,446 L249,446 L249,416 L271,416 L271,436 L258,456 L238,468 L216,468 Z" fill="currentColor" fill-opacity="0.12" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/>
  <path d="M249,446 L258,456 L250,462 L242,452 Z" fill="currentColor" fill-opacity="0.55"/>
  <line x1="249" y1="446" x2="258" y2="456" stroke="var(--secondary-color)" stroke-width="1.4"/>
  <g text-anchor="middle" fill="currentColor">
    <text x="60" y="490" font-size="11" font-weight="700">굽히기 전</text>
    <text x="160" y="490" font-size="11" font-weight="700">굽힌 뒤 · 루프 3개</text>
    <text x="260" y="490" font-size="11" font-weight="700">굽힌 뒤 · 루프 1개</text>
    <text x="60" y="506" font-size="11" fill="var(--text-light)">루프 3개 이상</text>
    <text x="160" y="506" font-size="11" fill="var(--text-light)">부피를 지킨다</text>
    <text x="260" y="506" font-size="11" fill="var(--text-light)">접힌 빨대처럼 꺾임</text>
    <text x="260" y="522" font-size="11" fill="var(--text-light)">날카로운 그림자 띠</text>
  </g>
  <text x="160" y="548" text-anchor="middle" font-size="11" fill="var(--text-light)">대상: 어깨·팔꿈치·손목·고관절·무릎·손가락 마디</text>
</svg>
<figcaption>일반 원칙이자 이 커리큘럼의 기준이며 HoYo 공식 토폴로지 규칙이 아니다. 눈·입은 동심원 루프로 감싸고, 관절에는 루프 3개 이상을 두어 굽혀도 부피를 지킨다.</figcaption>
</figure>

- **관절에는 루프 3개 이상.** 가운데 루프가 접히고, 양쪽 루프가 부피를 지킵니다. 루프가 하나면 관절이 접힌 빨대처럼 꺾이고, 툰 셰이딩에서는 그 꺾인 자리에 날카로운 그림자 띠가 생깁니다. 어깨, 팔꿈치, 손목, 고관절, 무릎, 손가락 마디가 대상입니다.
- **눈과 입은 동심원 루프로 감쌉니다.** 눈 깜빡임과 입 모양 셰이프 키는 루프를 따라 정점을 움직입니다. [공식] [Unite Tokyo 2018 발표](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)는 붕괴3rd의 표정을 블렌드 셰이프로 만들고, 관절 각도에 따라 블렌드 셰이프를 보간하는 "Character Joint Fix"를 쓴다고 소개합니다. 블렌드 셰이프 중심의 표정이라면 루프가 표정 방향을 따라야 합니다.
- **코와 턱은 단순한 면으로.** 위의 셰이딩 이유 그대로입니다. 애니메이션풍 얼굴의 코는 옆에서 보이는 작은 쐐기면 충분합니다.
- **머리카락은 덩어리별 객체로.** ZZZ 제작진은 덩어리지고 줄무늬가 있는 스타일라이즈드 머리카락을 가장 어려운 기술 문제로 꼽고, "머리카락은 우리의 평생의 적"이라고까지 말합니다([공식·보도] [Game*Spark, Animedia 인터뷰 재수록](https://www.gamespark.jp/article/2024/12/11/147674.html)). 앞머리, 옆머리, 뒷머리를 따로 만들면 M3의 하이라이트 UV와 M6의 2차 움직임을 덩어리 단위로 다룰 수 있습니다.
- **의상은 레이어별 객체로.** 셔츠, 조끼, 망토, 모자를 분리합니다. 웨이트(M2), 재질과 램프 행(M3), 외곽선 두께(M4)를 레이어마다 다르게 줄 수 있습니다. 공식 비하인드 영상은 운근의 디자이너가 실제 경극 의상을 영감으로 삼았다고 소개합니다([공식·보도] [Siliconera](https://www.siliconera.com/mihoyo-discusses-how-it-created-yun-jin-in-genshin-impact/)). 의상의 층 구조를 이해하고 나누면 모델링 단위도 자연스럽게 정해집니다.

## 개념: 외곽선은 노멀이 끊기는 곳에서 찢어진다

M0에서 본 `OutlineEffect`는 메시를 뒷면으로 한 번 더 그리면서 **정점 노멀** 방향으로 밀어냅니다([비HoYo 공식] [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)). 같은 자리에 노멀이 다른 정점 두 개가 있으면 두 정점은 서로 다른 방향으로 밀려 나가고, 그 사이에 틈이 생깁니다.

glTF는 정점마다 속성(노멀, 각 UV 세트)의 값을 하나씩만 가집니다. 그래서 내보내기 과정에서 노멀이 다른 곳(하드 에지, 플랫 셰이딩)과 UV가 다른 곳(심)마다 정점이 복제됩니다. 이 커리큘럼의 테스트 메시(구와 원기둥, 판 하나)로 재 보니, 모든 면을 플랫 셰이딩으로 둔 파일은 위치 626개가 정점 2,540개로 늘어 **분할 비율 4.06**이었고, 스무스 셰이딩으로 바꾼 파일은 정점 807개로 **1.29**였습니다(아래 three.js 뷰어로 측정). 남은 0.29는 UV 심 몫입니다.

호요버스 계열의 공식 자료는 외곽선 두께를 메시 데이터에 담습니다. [공식] [Unite Tokyo 2018 발표](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)는 붕괴3rd의 기하 외곽선 두께를 정점 노멀과 **정점 색**으로 정한다고 소개합니다. 비HoYo 사례로 Arc System Works는 외곽선 전용 노멀을 탄젠트 슬롯에 담는데, 탄젠트가 정점 색보다 스키닝을 잘 따라가기 때문이라고 설명합니다([비HoYo 공식] [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)). 평균 노멀을 정점 색에 구워 외곽선에만 쓰는 Blender Python 방법도 공개되어 있습니다([커뮤니티] [keroxp](https://scrapbox.io/keroxp/%E3%80%90Unity%E3%80%91%E9%A0%82%E7%82%B9%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E7%B6%BA%E9%BA%97%E3%81%AB%E3%82%A2%E3%82%A6%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%92%E6%8F%8F%E7%94%BB%E3%81%99%E3%82%8B)).

M1에서 할 일은 굽기가 아니라 **자리를 비워 두는 것**입니다. 하드 에지는 꼭 필요한 곳(모자 챙 끝, 장대의 각진 부분)에만 두고, 정점 색 채널을 외곽선 두께와 평균 노멀에 쓸 수 있게 다른 용도로 채우지 않습니다. 굽기는 M4에서 합니다.

## 개념: 예산과 스케일을 먼저 정한다

**호요버스 캐릭터의 삼각형 수를 밝힌 공식 자료는 찾지 못했습니다.** 그러니 예산은 내 목표 기기에서 정합니다. 이 커리큘럼의 출발 가설은 웹에서 주인공 캐릭터 한 명에 **8,000~15,000 삼각형**입니다. 관절과 표정 루프를 넣을 여유가 있고, 휴대폰 화면에서 월드 트랙의 지형·식생과 예산을 나눌 수 있는 범위라고 보는 가설입니다. 실제 값은 M6b에서 기기별로 측정해 고칩니다.

스케일은 glTF가 정합니다. [비HoYo 공식] [glTF 2.0 명세](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)는 모든 선형 거리의 단위를 미터로 두고, +Y를 위, +Z를 앞으로 정의합니다. Blender는 Z가 위이므로 내보내기 옵션의 +Y Up이 축을 바꿔 줍니다. M0에서 미터 단위로 세운 키 막대에 맞춰 모델링하면 three.js에서 따로 크기를 고칠 일이 없습니다.

예산과 스케일을 깨는 흔한 원인은 세 가지입니다.

| 원인 | 결과 | 처리 |
| --- | --- | --- |
| 적용하지 않은 스케일·회전 | 모디파이어 두께, 웨이트, 외곽선 두께가 축마다 다르게 작동 | `Ctrl+A` → All Transforms |
| 음수 스케일 | 노멀이 뒤집혀 셰이딩과 외곽선이 반전 | 스케일 적용 후 노멀 재계산 |
| 살아 있는 Boolean 모디파이어 | 내보내기 때 적용되면서 ngon과 가는 삼각형이 생기고 삼각형 수가 예상과 다름 | 적용 후 정리하거나 리토폴로지 |

## 실습 1: Blender 베이스 메시와 검사 스크립트

M0의 `concept.blend`에서 시작합니다. Blender 4.2 이상(5.x 포함)을 기준으로 합니다.

1. **블록아웃을 정리합니다.** M0에서 쌓은 원기둥과 구를 `CHAR` 컬렉션에 두고, 키 막대와 머리 눈금에 맞는지 다시 봅니다. 몸통과 머리는 중심선(X=0)에서 반으로 자르고 Mirror 모디파이어(Clipping 켬)를 겁니다.
2. **Subdivision Surface를 뷰포트 1단계로만 겁니다.** 형태를 보는 용도입니다. 예산 안에서 최종 메시를 정할 때 적용할지, 직접 루프를 넣을지 결정합니다.
3. **머리를 만듭니다.** 눈 둘레에 동심원 루프 2~3겹, 입 둘레에 2~3겹을 둡니다. 코 옆에서 입가로 내려오는 루프 하나가 두 영역을 잇습니다. 코는 쐐기, 턱은 넓은 면 몇 장으로 둡니다. 눈알은 별도 객체로 만듭니다.
4. **몸과 손을 만듭니다.** 어깨, 팔꿈치, 손목, 고관절, 무릎에 루프 3개씩, 손가락 마디마다 2~3개씩 넣습니다. 손가락은 처음에 네 개를 붙여 만들고 엄지만 따로 빼도 됩니다. 실루엣이 작으면 손가락 수는 디자인 결정입니다.
5. **머리카락과 의상을 객체로 나눕니다.** `Hair_Front`, `Hair_Side`, `Hair_Back`, `Cloth_Shirt`, `Cloth_Vest`, `Cloth_Cape`, `Hat`처럼 이름을 붙입니다. 몸에 가려지는 면은 지워 예산을 아낍니다.
6. **셰이딩을 스무스로 둡니다.** 모든 객체에 Shade Smooth를 걸고, 각진 부분만 Mark Sharp로 표시합니다. Blender 4.1부터 메시의 Auto Smooth 옵션이 없어졌으니, 각도 기준 처리가 필요하면 Shade Auto Smooth(Smooth by Angle 모디파이어)를 씁니다. Mirror와 Smooth by Angle은 내보낼 때 적용되므로, 적용하기 전에는 아래 검사 스크립트가 `live MIRROR modifier`, `live NODES modifier` 경고를 내는 것이 정상입니다.
7. **툰 검사 머티리얼로 얼룩을 찾습니다.** 아래 스크립트는 2단 툰 머티리얼을 만들어 **뷰 레이어 머티리얼 오버라이드**로 덮고, 프레임에 따라 한 바퀴 도는 태양광을 만들고, 다른 조명은 렌더와 뷰포트에서 잠시 숨깁니다. 오버라이드라서 원래 머티리얼은 건드리지 않습니다. Scripting 탭에서 실행한 뒤 뷰포트를 Rendered(EEVEE)로 바꾸고 재생합니다. Shader to RGB 노드는 EEVEE에서만 동작하므로 스크립트가 렌더 엔진도 EEVEE로 바꿉니다.

   ```python
   import math

   import bpy

   SHADOW = (0.30, 0.26, 0.42, 1.0)
   LIT = (0.92, 0.86, 0.80, 1.0)
   THRESHOLD = 0.35
   SWEEP_FRAMES = 120
   CHECK_ON = True
   HIDDEN_KEY = "toon_check_hidden"


   def toon_check_material(name="TOON_CHECK"):
       mat = bpy.data.materials.get(name) or bpy.data.materials.new(name)
       mat.use_nodes = True  # Blender 4.2 needs this; 5.x warns that it is deprecated
       nodes, links = mat.node_tree.nodes, mat.node_tree.links
       nodes.clear()
       out = nodes.new("ShaderNodeOutputMaterial")
       diffuse = nodes.new("ShaderNodeBsdfDiffuse")
       to_rgb = nodes.new("ShaderNodeShaderToRGB")
       ramp = nodes.new("ShaderNodeValToRGB")
       emit = nodes.new("ShaderNodeEmission")

       ramp.color_ramp.interpolation = "CONSTANT"
       dark, light = ramp.color_ramp.elements
       dark.position, dark.color = 0.0, SHADOW
       light.position, light.color = THRESHOLD, LIT

       links.new(diffuse.outputs[0], to_rgb.inputs[0])
       links.new(to_rgb.outputs[0], ramp.inputs[0])
       links.new(ramp.outputs[0], emit.inputs[0])
       links.new(emit.outputs[0], out.inputs[0])
       for i, node in enumerate((diffuse, to_rgb, ramp, emit, out)):
           node.location = (i * 220, 0)
       return mat


   def sweep_sun(name="TOON_CHECK_SUN"):
       sun = bpy.data.objects.get(name)
       if sun is None:
           sun = bpy.data.objects.new(name, bpy.data.lights.new(name, "SUN"))
           bpy.context.scene.collection.objects.link(sun)
       sun.rotation_euler = (math.radians(50), 0.0, 0.0)
       sun.driver_remove("rotation_euler", 2)
       driver = sun.driver_add("rotation_euler", 2).driver
       driver.type = "SCRIPTED"
       driver.expression = f"(frame - 1) / {SWEEP_FRAMES} * 2 * pi"
       return sun


   def hide_other_lights(sun):
       for obj in bpy.context.scene.objects:
           if obj.type == "LIGHT" and obj != sun and HIDDEN_KEY not in obj:
               obj[HIDDEN_KEY] = [int(obj.hide_render), int(obj.hide_viewport)]
               obj.hide_render = obj.hide_viewport = True


   def restore_lights():
       for obj in bpy.context.scene.objects:
           if HIDDEN_KEY in obj:
               obj.hide_render, obj.hide_viewport = (bool(v) for v in obj[HIDDEN_KEY])
               del obj[HIDDEN_KEY]


   scene = bpy.context.scene
   if CHECK_ON:
       for engine in ("BLENDER_EEVEE", "BLENDER_EEVEE_NEXT"):
           try:
               scene.render.engine = engine
               break
           except TypeError:
               continue
       scene.frame_start, scene.frame_end = 1, SWEEP_FRAMES
       bpy.context.view_layer.material_override = toon_check_material()
       hide_other_lights(sweep_sun())
       print("toon check on:", scene.render.engine)
   else:
       bpy.context.view_layer.material_override = None
       restore_lights()
       sun = bpy.data.objects.get("TOON_CHECK_SUN")
       if sun is not None:
           bpy.data.objects.remove(sun, do_unlink=True)
       print("toon check off")
   ```

   노드는 이름이 아니라 타입으로 만들고, 소켓은 순서로 연결합니다. UI 언어가 달라도 동작하게 하려는 것입니다. 태양 회전은 키프레임 대신 `frame`만 쓰는 드라이버 식이라 Blender 4.2와 5.x에서 똑같이 돕니다. 월드 조명이 밝은 HDRI라면 밝은 면이 `THRESHOLD`를 넘을 수 있으니, 검사하는 동안 월드 Strength를 0으로 두거나 `THRESHOLD`를 올립니다. 검사를 끄려면 `CHECK_ON`을 `False`로 바꿔 다시 실행합니다. 오버라이드를 비우고, 숨겼던 조명을 원래 상태로 되돌리고, 검사용 태양을 지웁니다. 그림자 경계가 너무 한쪽으로 몰리면 `THRESHOLD`를 0.2~0.5 사이에서 조절합니다.

{: start="8"}
8. **얼룩을 기록하고 고칩니다.** 재생하면서 그림자 섬이 생기는 자리를 찾습니다. 대부분 정점이 몰린 곳, 삼각형과 ngon이 있는 곳, 루프가 갑자기 꺾이는 곳입니다. 아래 표에 적고, 정점을 고르게 펴거나(Smooth Vertices) 루프를 옮겨 고칩니다.

   ```text
   | 부위 | 빛 각도 (프레임) | 증상 | 원인 추정 | 조치 | 다시 확인 |
   | --- | --- | --- | --- | --- | --- |
   | 왼쪽 볼 | 30~45 | 그림자 섬 1개 | 광대 쪽 정점 몰림 | Smooth Vertices 3회 | 해결 |
   | 오른쪽 팔꿈치 | 60 | 날카로운 그림자 띠 | 관절 루프 1개 | 루프 2개 추가 | |
   ```

{: start="9"}
9. **검사 스크립트를 돌립니다.** 아래 스크립트는 `CHAR` 컬렉션의 메시마다 모디파이어를 적용한 상태의 삼각형 수, 쿼드 비율, ngon, 적용하지 않은 스케일·회전, 남은 모디파이어, 세 면 이상이 공유하는 엣지, 떠 있는 정점, UV 유무를 검사합니다. 전체 삼각형 수가 예산을 넘거나 키가 범위를 벗어나거나 살아 있는 Boolean이 있으면 종료 코드 1로 끝나므로, 내보내기 전에 거는 관문으로 씁니다. 종료 코드를 쓰므로 **터미널에서 백그라운드로만** 실행합니다.

   ```python
   import argparse
   import json
   import sys

   import bmesh
   import bpy

   LIVE_OK = {"ARMATURE"}
   LIVE_ERROR = {"BOOLEAN"}


   def parse_args():
       argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
       p = argparse.ArgumentParser(prog="mesh_audit")
       p.add_argument("--collection", default="CHAR")
       p.add_argument("--budget", type=int, default=12000)
       p.add_argument("--height", type=float, nargs=2, default=(1.2, 1.9))
       p.add_argument("--out", default=None)
       return p.parse_args(argv)


   def audit_object(obj, depsgraph):
       me = obj.data
       sides = [p.loop_total for p in me.polygons]

       evaluated = obj.evaluated_get(depsgraph)
       em = evaluated.to_mesh()
       em.calc_loop_triangles()
       tris_eval = len(em.loop_triangles)
       zs = [(obj.matrix_world @ v.co).z for v in em.vertices]
       evaluated.to_mesh_clear()

       bm = bmesh.new()
       bm.from_mesh(me)
       over_shared = sum(1 for e in bm.edges if len(e.link_faces) > 2)
       wire = sum(1 for e in bm.edges if not e.link_faces)
       loose = sum(1 for v in bm.verts if not v.link_edges)
       bm.free()

       issues = []
       if any(abs(s) < 1e-6 or s < 0 for s in obj.scale):
           issues.append(("error", "negative or zero scale flips or collapses normals"))
       elif any(abs(s - 1.0) > 1e-4 for s in obj.scale):
           issues.append(("warn", f"unapplied scale {tuple(round(s, 3) for s in obj.scale)}"))
       if any(abs(r) > 1e-4 for r in obj.rotation_euler):
           issues.append(("warn", "unapplied rotation"))
       for mod in obj.modifiers:
           if mod.type in LIVE_ERROR:
               issues.append(("error", f"live {mod.type} modifier '{mod.name}'"))
           elif mod.type not in LIVE_OK:
               issues.append(("warn", f"live {mod.type} modifier '{mod.name}' (applied on export)"))
       ngons = sum(1 for s in sides if s > 4)
       if ngons:
           issues.append(("warn", f"{ngons} ngons"))
       if over_shared or wire or loose:
           issues.append(("warn", f"edges>2 faces {over_shared}, wire edges {wire}, loose verts {loose}"))
       if not me.uv_layers:
           issues.append(("warn", "no UV map"))

       return {
           "name": obj.name,
           "faces": len(sides),
           "quads": sum(1 for s in sides if s == 4),
           "tris": sum(1 for s in sides if s == 3),
           "ngons": ngons,
           "triangles_evaluated": tris_eval,
           "z_range": (min(zs), max(zs)) if zs else (0.0, 0.0),
           "issues": issues,
       }


   def main():
       args = parse_args()
       col = bpy.data.collections.get(args.collection)
       if col is None:
           sys.exit(f"collection '{args.collection}' not found")
       meshes = [o for o in col.all_objects if o.type == "MESH"]
       depsgraph = bpy.context.evaluated_depsgraph_get()
       rows = [audit_object(o, depsgraph) for o in meshes]

       total = sum(r["triangles_evaluated"] for r in rows)
       height = max((r["z_range"][1] for r in rows), default=0.0) - min((r["z_range"][0] for r in rows), default=0.0)
       lo, hi = args.height
       summary = []
       if total > args.budget:
           summary.append(("error", f"triangles {total} > budget {args.budget}"))
       if not lo <= height <= hi:
           summary.append(("error", f"height {height:.3f} m outside {lo}-{hi} m"))

       for r in rows:
           quad_pct = 100 * r["quads"] / max(r["faces"], 1)
           print(f"{r['name']:<24} tris(eval) {r['triangles_evaluated']:>7}  quads {quad_pct:5.1f}%  ngons {r['ngons']}")
           for level, msg in r["issues"]:
               print(f"    [{level}] {msg}")
       print(f"TOTAL triangles {total} / budget {args.budget}, height {height:.3f} m")
       for level, msg in summary:
           print(f"[{level}] {msg}")

       report = {"total_triangles": total, "budget": args.budget, "height_m": round(height, 4),
                 "summary": summary, "objects": rows}
       if args.out:
           with open(args.out, "w", encoding="utf-8") as f:
               json.dump(report, f, ensure_ascii=False, indent=2)

       errors = [m for lv, m in summary if lv == "error"] + [m for r in rows for lv, m in r["issues"] if lv == "error"]
       sys.exit(1 if errors else 0)


   main()
   ```

   ```bash
   # macOS에서 blender가 PATH에 없으면 /Applications/Blender.app/Contents/MacOS/Blender
   blender -b blend/character.blend --python mesh_audit.py -- --budget 12000 --height 1.3 1.6 --out notes/m1-audit.json
   echo "exit=$?"
   ```

   이 스크립트를 일부러 문제를 넣은 테스트 파일(스케일 1.05가 남은 원기둥, 살아 있는 Boolean과 Subdivision Surface, 16각형 뚜껑 두 개)에 `--budget 3000`으로 돌리면 다음과 같이 나오고 종료 코드는 1입니다. 모디파이어와 스케일을 적용한 뒤 다시 돌리면 경고가 사라지고 종료 코드 0이 나옵니다.

   ```text
   Head                     tris(eval)     960  quads  87.5%  ngons 0
   Body                     tris(eval)     276  quads  88.9%  ngons 2
       [warn] unapplied scale (1.0, 1.0, 1.05)
       [error] live BOOLEAN modifier 'Cut'
       [warn] live SUBSURF modifier 'Smooth' (applied on export)
       [warn] 2 ngons
   Cape                     tris(eval)       2  quads 100.0%  ngons 0
   TOTAL triangles 1238 / budget 3000, height 1.408 m
   ```

   구의 극점은 삼각형 부채꼴이라 Head의 쿼드 비율이 100%가 아닙니다. 쿼드 비율은 목표가 아니라 단서입니다. 삼각형이 관절이나 얼굴처럼 변형되는 곳에 몰려 있으면 고치고, 움직이지 않는 곳이면 둡니다.

{: start="10"}
10. **glTF로 내보냅니다.** File → Export → glTF 2.0에서 형식은 glTF Binary(`.glb`), Include의 Selected Objects, Transform의 +Y Up, Data → Mesh의 Apply Modifiers를 켭니다. 같은 설정을 스크립트로 쓰면 다음과 같습니다.

    ```python
    import sys

    import bpy

    out = sys.argv[sys.argv.index("--") + 1]
    col = bpy.data.collections["CHAR"]
    bpy.ops.object.select_all(action="DESELECT")
    for obj in col.all_objects:
        if obj.type == "MESH":
            obj.select_set(True)
    bpy.context.view_layer.material_override = None
    bpy.ops.export_scene.gltf(
        filepath=out,
        export_format="GLB",
        use_selection=True,
        export_apply=True,
        export_yup=True,
        export_normals=True,
        export_texcoords=True,
        export_animations=False,
    )
    print("exported", out)
    ```

    ```bash
    blender -b blend/character.blend --python export_char.py -- "$PWD/web/public/char_base.glb"
    ```

## 실습 2: three.js glTF 디버그 뷰어

내보낸 `.glb`를 브라우저에서 열어 Blender에서 본 것과 같은지 확인합니다. 뷰어는 세 가지를 합니다. 툰·노멀·원본 머티리얼 전환, 와이어프레임과 정점 노멀 겹쳐 보기, 그리고 삼각형 수·분할 비율·크기를 예산과 함께 보여 주는 HUD입니다. WebGLRenderer를 씁니다.

1. **프로젝트를 준비합니다.** M0의 `toon-lab` 프로젝트를 그대로 쓰거나 새로 만듭니다. M0의 `ramp.js`를 `src/`에 복사하고, 내보낸 `char_base.glb`를 `public/`에 둡니다.

   ```bash
   npm create vite@latest glb-check -- --template vanilla
   cd glb-check
   npm install three
   # src/에 ramp.js(M0), stats.js, main.js를 두고 index.html을 아래처럼 바꾼다
   ```

{: start="2"}
2. **통계 모듈을 씁니다.** `meshStats`는 장면을 돌며 메시, 삼각형, 정점 수와 함께 **고유 위치 수**를 셉니다. 정점 수를 고유 위치 수로 나눈 값이 앞에서 말한 분할 비율입니다. 렌더링과 무관한 순수 함수라 Node에서도 돌릴 수 있습니다.

   ```js
   // src/stats.js
   import * as THREE from 'three';

   export function meshStats(root) {
     const stats = { meshes: 0, triangles: 0, vertices: 0, positions: 0, skinned: 0, morphTargets: 0, missingNormals: [] };
     const materials = new Set();
     const box = new THREE.Box3();
     root.updateMatrixWorld(true);

     root.traverse((obj) => {
       if (!obj.isMesh) return;
       const geo = obj.geometry;
       const pos = geo.attributes.position;
       stats.meshes += 1;
       stats.vertices += pos.count;
       stats.triangles += (geo.index ? geo.index.count : pos.count) / 3;
       stats.positions += uniquePositions(pos);
       if (!geo.attributes.normal) stats.missingNormals.push(obj.name);
       if (obj.isSkinnedMesh) stats.skinned += 1;
       stats.morphTargets += geo.morphAttributes.position?.length ?? 0;
       for (const m of [obj.material].flat()) materials.add(m.uuid);
       box.expandByObject(obj);
     });

     const size = box.getSize(new THREE.Vector3());
     return {
       ...stats,
       materials: materials.size,
       splitRatio: stats.positions ? stats.vertices / stats.positions : 0,
       size: size.toArray().map((v) => +v.toFixed(3)),
     };
   }

   function uniquePositions(pos) {
     const seen = new Set();
     for (let i = 0; i < pos.count; i++) {
       seen.add(`${pos.getX(i).toFixed(5)},${pos.getY(i).toFixed(5)},${pos.getZ(i).toFixed(5)}`);
     }
     return seen.size;
   }
   ```

{: start="3"}
3. **뷰어를 씁니다.** 모델은 `?model=` 주소 인자로 열거나 창에 끌어다 놓습니다. 와이어프레임은 같은 지오메트리를 공유하는 복제 메시를 겹쳐 그립니다. 통계는 복제본을 만들기 **전에** 계산해야 숫자가 두 배가 되지 않습니다.

   ```js
   // src/main.js
   import * as THREE from 'three';
   import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
   import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
   import { VertexNormalsHelper } from 'three/addons/helpers/VertexNormalsHelper.js';
   import GUI from 'three/addons/libs/lil-gui.module.min.js';
   import { makeRamp } from './ramp.js';
   import { meshStats } from './stats.js';

   const query = new URLSearchParams(location.search);
   const BUDGET = Number(query.get('budget') ?? 12000);

   const renderer = new THREE.WebGLRenderer({ antialias: true });
   renderer.setPixelRatio(window.devicePixelRatio);
   renderer.setSize(window.innerWidth, window.innerHeight);
   document.body.appendChild(renderer.domElement);

   const scene = new THREE.Scene();
   scene.background = new THREE.Color(0xd8dde6);
   const camera = new THREE.PerspectiveCamera(30, window.innerWidth / window.innerHeight, 0.01, 100);
   const controls = new OrbitControls(camera, renderer.domElement);
   const ambient = new THREE.AmbientLight(0xffffff, 0.5);
   const sun = new THREE.DirectionalLight(0xffffff, 2.5);
   scene.add(ambient, sun);

   const toon = new THREE.MeshToonMaterial({ color: 0xf0e2d6, gradientMap: makeRamp(2) });
   const normalView = new THREE.MeshNormalMaterial();
   const wire = new THREE.MeshBasicMaterial({ color: 0x1a1a2e, wireframe: true, transparent: true, opacity: 0.35 });

   const params = { view: 'toon', steps: 2, wireframe: true, normals: false, normalSize: 0.02, orbitLight: true };
   const state = { model: null, originals: new Map(), overlays: [], helpers: [], stats: null };
   const hud = document.getElementById('hud');

   function clearModel() {
     if (!state.model) return;
     for (const h of state.helpers) { h.removeFromParent(); h.dispose(); }
     for (const o of state.overlays) o.removeFromParent();
     state.model.removeFromParent();
     Object.assign(state, { model: null, originals: new Map(), overlays: [], helpers: [] });
   }

   function setModel(root) {
     clearModel();
     state.model = root;
     state.stats = meshStats(root);
     const meshes = [];
     root.traverse((o) => { if (o.isMesh) meshes.push(o); });
     for (const mesh of meshes) {
       state.originals.set(mesh, mesh.material);
       const overlay = mesh.clone(false);
       overlay.material = wire;
       mesh.parent.add(overlay);
       state.overlays.push(overlay);
     }
     scene.add(root);
     root.updateMatrixWorld(true);
     for (const mesh of meshes) {
       if (!mesh.geometry.attributes.normal) continue;
       const helper = new VertexNormalsHelper(mesh, params.normalSize, 0xd0306a);
       scene.add(helper);
       state.helpers.push(helper);
     }
     frame(root);
     applyView();
   }

   function frame(root) {
     const box = new THREE.Box3().setFromObject(root);
     const center = box.getCenter(new THREE.Vector3());
     const height = box.getSize(new THREE.Vector3()).y || 1;
     controls.target.copy(center);
     camera.position.copy(center).add(new THREE.Vector3(0, height * 0.1, height * 2.6));
     controls.update();
   }

   function applyView() {
     for (const [mesh, original] of state.originals) {
       mesh.material = { toon, normal: normalView, original }[params.view];
     }
     for (const o of state.overlays) o.visible = params.wireframe;
     for (const h of state.helpers) h.visible = params.normals;
   }

   function setSteps() {
     toon.gradientMap.dispose();
     toon.gradientMap = makeRamp(params.steps);
     toon.needsUpdate = true;
   }

   function drawHud() {
     const s = state.stats;
     if (!s) { hud.textContent = 'glb 파일을 끌어다 놓거나 ?model=경로 로 여세요'; return; }
     const over = s.triangles > BUDGET;
     hud.innerHTML = [
       `<b style="color:${over ? '#c0392b' : '#1e7a46'}">triangles ${s.triangles} / budget ${BUDGET}</b>`,
       `meshes ${s.meshes} · materials ${s.materials} · skinned ${s.skinned} · morph targets ${s.morphTargets}`,
       `vertices ${s.vertices} · positions ${s.positions} · split ratio ${s.splitRatio.toFixed(2)}`,
       `size (m) ${s.size.join(' × ')}`,
       s.missingNormals.length ? `no normals: ${s.missingNormals.join(', ')}` : '',
       `draw calls ${renderer.info.render.calls} · rendered triangles ${renderer.info.render.triangles}`,
     ].join('<br>');
   }

   const loader = new GLTFLoader();
   const onError = (err) => { hud.textContent = `load failed: ${err.message ?? err}`; };

   if (query.get('model')) loader.load(query.get('model'), (gltf) => setModel(gltf.scene), undefined, onError);

   window.addEventListener('dragover', (e) => e.preventDefault());
   window.addEventListener('drop', async (e) => {
     e.preventDefault();
     const file = e.dataTransfer.files[0];
     if (!file) return;
     loader.parse(await file.arrayBuffer(), '', (gltf) => setModel(gltf.scene), onError);
   });

   const gui = new GUI();
   gui.add(params, 'view', ['toon', 'normal', 'original']).onChange(applyView);
   gui.add(params, 'steps', 2, 5, 1).name('ramp steps').onChange(setSteps);
   gui.add(params, 'wireframe').onChange(applyView);
   gui.add(params, 'normals').name('vertex normals').onChange(applyView);
   gui.add(params, 'orbitLight').name('orbit light');

   window.addEventListener('resize', () => {
     camera.aspect = window.innerWidth / window.innerHeight;
     camera.updateProjectionMatrix();
     renderer.setSize(window.innerWidth, window.innerHeight);
   });

   renderer.setAnimationLoop((time) => {
     if (params.orbitLight) {
       const t = time * 0.001 * 0.6;
       sun.position.set(Math.sin(t) * 5, 3, Math.cos(t) * 5);
     }
     for (const h of state.helpers) h.update();
     renderer.render(scene, camera);
     drawHud();
   });
   ```

   ```html
   <!doctype html>
   <html lang="ko">
     <head>
       <meta charset="utf-8" />
       <title>glTF topology check</title>
       <style>
         body { margin: 0; overflow: hidden; font: 13px/1.5 system-ui, sans-serif; }
         #hud { position: fixed; left: 12px; top: 12px; padding: 8px 10px; background: rgba(255, 255, 255, 0.85); border-radius: 6px; }
       </style>
     </head>
     <body>
       <div id="hud"></div>
       <script type="module" src="/src/main.js"></script>
     </body>
   </html>
   ```

{: start="4"}
4. **실행합니다.** `npm run dev`로 띄우고 `http://localhost:5173/?model=/char_base.glb&budget=12000`을 엽니다. [비HoYo 공식] [GLTFLoader 문서](https://threejs.org/docs/pages/GLTFLoader.html)의 기본 사용법 그대로이고, 툰 머티리얼은 [비HoYo 공식] [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)입니다.
5. **숫자를 대조합니다.** HUD의 `triangles`가 실습 1 검사 스크립트의 `TOTAL triangles`와 같아야 합니다. 테스트 파일에서는 Blender 1,238개, three.js 1,238개로 일치했고 크기의 Y값도 1.408 m로 같았습니다. 다르면 내보내기 때 모디파이어가 적용되지 않았거나, 검사하지 않은 객체가 선택에 섞인 것입니다.
6. **분할 비율을 읽습니다.** 스무스 셰이딩한 캐릭터라면 1에 가까워야 합니다. UV 심이 있으니 1보다 조금 큰 것이 정상이고, 2를 넘으면 플랫 셰이딩이나 불필요한 하드 에지가 섞였다는 신호입니다. 그런 자리에서는 M4의 외곽선이 찢어집니다.
7. **뷰를 바꿔 가며 봅니다.** `normal` 뷰에서 색이 갑자기 바뀌는 선은 노멀이 끊긴 곳입니다. `vertex normals`를 켜면 같은 자리에서 여러 방향으로 뻗은 선이 보입니다. `toon` 뷰에서 `ramp steps`를 2로 두고 `orbit light`를 켜면 Blender에서 찾은 얼룩이 웹에서도 같은 자리에 나오는지 확인할 수 있습니다.
8. **그리기 호출은 와이어프레임을 끄고 읽습니다.** 와이어프레임 복제본도 그리기 호출을 하나씩 쓰므로, 켜 둔 상태의 `draw calls`는 실제의 두 배입니다. 성능 측정은 M6b에서 제대로 합니다.

## 산출물과 완료 기준

산출물은 오리지널 캐릭터의 베이스 메시(`character.blend`), 검사 결과(`m1-audit.json`), 내보낸 `char_base.glb`, 얼룩 기록표, 얼룩 수정 전/후 같은 각도 렌더 한 쌍, 예산과 근거 한 줄(`notes/`), 그리고 three.js 뷰어의 HUD 스크린숏입니다. 메시는 머리·몸·손·기본 의상이 분리되어 있고, 쿼드 위주이며, 관절에 루프가 3개 이상이고, 좌우 대칭입니다.

- [ ] **머리와 얼굴 토폴로지**: 눈·입 루프, 코와 턱의 단순화된 면
- [ ] **몸과 손 토폴로지**: 관절 루프, 의상 레이어 분리
- [ ] **셰이딩 검사**: 단일 툰 머티리얼로 얼룩 찾기, 삼각형 수 기록

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 캐릭터 파일은 약 66만 삼각형까지 불어나 있었습니다. 프로젝트가 스스로 정한 예산은 6천~1만 삼각형이었습니다. 살아 있는 Boolean 모디파이어가 그대로 남아 있었고, 캐릭터는 게임과 다른 스케일로 만들어져 있었습니다. 디테일을 다듬기 전에 예산과 스케일을 먼저 정하고, 검사 스크립트를 내보내기 관문으로 걸어 두었다면 수십 배의 차이가 쌓이기 전에 멈출 수 있었습니다.

## 정리

- 툰 셰이딩의 그림자 경계는 `N·L`의 등고선이라 노멀의 작은 굴곡을 그림자 섬으로 키웁니다. 코와 턱은 단순한 면으로 두고, 얼굴 그림자의 마무리는 M3의 얼굴 그림자 맵에 맡깁니다.
- 관절에는 루프 3개 이상, 눈과 입에는 동심원 루프를 둡니다. 토폴로지 규칙을 밝힌 호요버스 공식 자료는 없으므로 이것은 일반 원칙이자 이 커리큘럼의 기준입니다.
- glTF는 노멀이나 UV가 다른 곳마다 정점을 복제합니다. 하드 에지는 필요한 곳에만 두고, 정점 색 채널은 M4의 외곽선 데이터 자리로 비워 둡니다.
- 삼각형 예산(이 커리큘럼의 출발 가설은 8,000~15,000)과 미터 단위 스케일을 먼저 정하고, bpy 검사 스크립트를 내보내기 관문으로 씁니다.
- three.js 뷰어의 삼각형 수가 Blender 검사 결과와 같은지 대조하고, 분할 비율과 노멀 뷰로 외곽선이 찢어질 자리를 미리 찾습니다.

### 다음 학습 (Next Learning)

- 다음: [M2 리깅과 표정](/2026/11/21/hoyo-style-m2-rigging-facial-expression.html). 이 메시에 뼈대와 스킨 웨이트, 눈 깜빡임과 입 모양 셰이프 키를 붙입니다.
- 이전: [M0 아트 디렉션과 파이프라인](/2026/11/21/hoyo-style-m0-art-direction-pipeline.html)
- 전체 지도: [HoYo-Style 3D Overview 커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 깊이 파고들 후속 시리즈(예정): [후속 세부 커리큘럼 제안](/2026/11/21/hoyo-style-3d-overview-curriculum.html#후속-세부-커리큘럼-제안)의 Stylized-Character-Modeling, Blender-Python-Asset-Pipeline

## 참고 자료

**[공식] 호요버스·miHoYo 발표**

- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018. [녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)

**[공식·보도] 발표·인터뷰 기사**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html)
- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰 (Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html)
- Siliconera, [운근 제작 비하인드 정리](https://www.siliconera.com/mihoyo-discusses-how-it-created-yun-jin-in-genshin-impact/)

**[커뮤니티] 기법 자료**

- keroxp, [정점 색으로 외곽선을 깔끔하게 그리기](https://scrapbox.io/keroxp/%E3%80%90Unity%E3%80%91%E9%A0%82%E7%82%B9%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E7%B6%BA%E9%BA%97%E3%81%AB%E3%82%A2%E3%82%A6%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%92%E6%8F%8F%E7%94%BB%E3%81%99%E3%82%8B) (Scrapbox, 일본어)

**[비HoYo 공식] 도구와 표준 문서**

- Khronos, [glTF 2.0 명세](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) (3.4 좌표계와 단위)
- Blender Studio, [Cartoon Character Shading with Geometry Nodes](https://studio.blender.org/blog/cartoon-character-shading-with-geometry-nodes)
- Arc System Works, [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)
- three.js, [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)
- Blender, [glTF 2.0 내보내기 (4.2 매뉴얼)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)
