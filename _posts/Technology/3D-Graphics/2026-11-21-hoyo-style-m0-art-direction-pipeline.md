---
layout: post
title: "HoYo-Style 3D M0: 아트 디렉션과 파이프라인, 무엇이 그림 같은 3D를 만드는가"
date: 2026-11-21 00:01:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, art-direction, art-pipeline, toon-shading]
published: true
excerpt: "호요버스가 공개한 세 개의 발표와 인터뷰를 공식·보도·커뮤니티로 나눠 읽고, HoYo 룩을 캐릭터와 월드의 장치로 쪼갠 룩 분해표를 만듭니다. 내 오리지널 캐릭터와 지역의 콘셉트 시트를 Blender에 세우고, three.js 공식 툰 예제를 돌려 램프 단계와 외곽선 두께를 직접 바꿔 봅니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="한 장의 애니메이션풍 장면을 투명한 층으로 분해한 그림. 위쪽 캐릭터 층은 네 장이다. 램프 그림자는 공식 근거, 얼굴 그림자는 공식 보도이고 그 SDF 해석은 커뮤니티 추정, 외곽선은 공식 근거, 머리 하이라이트는 공식 근거다. 아래쪽 월드 층도 네 장이다. 랜드마크와 길, 지형 색조, 풀과 절벽, 하늘과 시간대는 공식 보도이고, 구름 그림자는 커뮤니티 추정이다. 여덟 층을 겹치면 맨 아래 한 장의 그림이 된다. 앞에는 오리지널 캐릭터 흉상이 서 있고, 뒤로 길이 언덕 위 탑까지 이어진다. 범례: 실선 칩은 공식 근거(보도 포함), 점선 칩은 커뮤니티 추정." viewBox="0 0 320 568" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>HoYo 룩 분해 — 캐릭터 층과 월드 층이 겹쳐 한 장의 그림이 된다</title>
  <defs>
    <marker id="m0-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="m0-hdr-head">
      <circle cx="0" cy="-3" r="9"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">한 장의 그림 = 장치의 겹</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">캐릭터 층과 월드 층으로 나눈 HoYo 룩</text>
  <g stroke="currentColor" stroke-width="1" stroke-opacity="0.35" stroke-dasharray="2 3">
    <line x1="22" y1="70" x2="22" y2="422"/>
    <line x1="150" y1="70" x2="150" y2="422"/>
  </g>
  <rect x="12" y="50" width="76" height="20" rx="10" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.4"/>
  <text x="50" y="64" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">캐릭터 층</text>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2">
    <polygon points="28,76 156,76 144,108 16,108"/>
    <polygon points="28,116 156,116 144,148 16,148"/>
    <polygon points="28,156 156,156 144,188 16,188"/>
    <polygon points="28,196 156,196 144,228 16,228"/>
  </g>
  <g stroke="currentColor" stroke-width="1">
    <rect x="40" y="86" width="12" height="12" fill="currentColor" fill-opacity="0.6"/>
    <rect x="52" y="86" width="12" height="12" fill="currentColor" fill-opacity="0.3"/>
    <rect x="64" y="86" width="12" height="12" fill="currentColor" fill-opacity="0.06"/>
  </g>
  <g transform="translate(108,92)">
    <path d="M-14,14 C-13,7 -7,5 0,5 C7,5 13,7 14,14 Z" fill="currentColor" fill-opacity="0.18"/>
    <path d="M3,5 C8,6 13,8 14,14 L3,14 Z" fill="currentColor" fill-opacity="0.4"/>
    <circle cx="0" cy="-3" r="9" fill="currentColor" fill-opacity="0.12"/>
    <rect x="2" y="-12" width="10" height="20" fill="currentColor" fill-opacity="0.4" clip-path="url(#m0-hdr-head)"/>
  </g>
  <circle cx="50" cy="124" r="5" fill="var(--gold)"/>
  <line x1="58" y1="127" x2="92" y2="131" stroke="currentColor" stroke-width="1.4" marker-end="url(#m0-hdr-arrow)"/>
  <g transform="translate(108,132)">
    <path d="M-14,14 C-13,7 -7,5 0,5 C7,5 13,7 14,14 Z" fill="currentColor" fill-opacity="0.12"/>
    <circle cx="0" cy="-3" r="9" fill="currentColor" fill-opacity="0.12"/>
    <path d="M2,-12 Q-2,-3 2,6 L10,6 L10,-12 Z" fill="currentColor" fill-opacity="0.4" clip-path="url(#m0-hdr-head)"/>
  </g>
  <g stroke="currentColor" stroke-linecap="round">
    <line x1="40" y1="166" x2="68" y2="166" stroke-width="0.8"/>
    <line x1="40" y1="172" x2="68" y2="172" stroke-width="1.6"/>
    <line x1="40" y1="178" x2="68" y2="178" stroke-width="2.6"/>
  </g>
  <g transform="translate(108,172)" fill="none" stroke="currentColor" stroke-width="1.8">
    <path d="M-14,14 C-13,7 -7,5 0,5 C7,5 13,7 14,14 Z"/>
    <circle cx="0" cy="-3" r="9"/>
  </g>
  <g transform="translate(108,212)">
    <circle cx="0" cy="-3" r="9" fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.4"/>
    <path d="M-10,-3 C-10,-12 -5,-14 0,-14 C5,-14 10,-12 10,-3 C7,-7 3,-8 0,-8 C-3,-8 -7,-7 -10,-3 Z" fill="currentColor" fill-opacity="0.5"/>
    <path d="M-7,-10 Q0,-13.5 7,-10" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-linecap="round"/>
  </g>
  <g fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8">
    <rect x="166" y="81" width="80" height="22" rx="3"/>
    <rect x="166" y="121" width="72" height="22" rx="3"/>
    <rect x="166" y="161" width="64" height="22" rx="3"/>
    <rect x="166" y="201" width="100" height="22" rx="3"/>
  </g>
  <rect x="244" y="121" width="64" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="206" y="96">램프 그림자</text>
    <text x="202" y="136">얼굴 그림자</text>
    <text x="276" y="136">SDF 해석</text>
    <text x="198" y="176">외곽선</text>
    <text x="216" y="216">머리 하이라이트</text>
  </g>
  <rect x="12" y="240" width="64" height="20" rx="10" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.4"/>
  <text x="44" y="254" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">월드 층</text>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2">
    <polygon points="28,268 156,268 144,300 16,300"/>
    <polygon points="28,308 156,308 144,340 16,340"/>
    <polygon points="28,348 156,348 144,380 16,380"/>
    <polygon points="28,388 156,388 144,420 16,420"/>
  </g>
  <g transform="translate(86,284)">
    <path d="M8,14 Q33,-2 56,14 Z" fill="currentColor" fill-opacity="0.22"/>
    <path d="M-48,13 Q-20,10 -5,5 T27,1" fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="3 2"/>
    <rect x="29" y="-8" width="7" height="11" fill="currentColor" fill-opacity="0.6"/>
    <path d="M27,-7 L32.5,-14 L38,-7 Z" fill="var(--accent-color)"/>
  </g>
  <g transform="translate(86,324)" stroke="currentColor" stroke-width="1">
    <path d="M-50,12 Q-35,-8 -20,12 Z" fill="currentColor" fill-opacity="0.12"/>
    <path d="M-15,12 Q0,-8 15,12 Z" fill="currentColor" fill-opacity="0.3"/>
    <path d="M20,12 Q35,-8 50,12 Z" fill="currentColor" fill-opacity="0.5"/>
  </g>
  <g transform="translate(86,364)">
    <g fill="currentColor" fill-opacity="0.35">
      <ellipse cx="-42" cy="8" rx="8" ry="6"/>
      <ellipse cx="-28" cy="9" rx="7" ry="5"/>
      <ellipse cx="-15" cy="8" rx="8" ry="6"/>
    </g>
    <path d="M12,14 L17,-9 L36,-12 L46,14 Z" fill="currentColor" fill-opacity="0.22" stroke="currentColor" stroke-width="1"/>
    <g stroke="currentColor" stroke-width="0.8" stroke-opacity="0.6">
      <line x1="16" y1="-2" x2="39" y2="-4"/>
      <line x1="14" y1="6" x2="43" y2="5"/>
    </g>
  </g>
  <g transform="translate(86,404)">
    <path d="M-56,10 Q-40,-22 -24,10" fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.5" stroke-dasharray="2 2"/>
    <circle cx="-40" cy="-4" r="6" fill="var(--gold)"/>
    <g fill="currentColor" fill-opacity="0.2">
      <ellipse cx="10" cy="-8" rx="12" ry="4"/>
      <ellipse cx="18" cy="-10" rx="7" ry="4"/>
    </g>
    <line x1="-56" y1="12" x2="54" y2="12" stroke="currentColor" stroke-width="1"/>
    <ellipse cx="14" cy="10" rx="14" ry="3" fill="currentColor" fill-opacity="0.35" stroke="var(--gold)" stroke-width="1.2" stroke-dasharray="3 2"/>
  </g>
  <g fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8">
    <rect x="166" y="273" width="84" height="22" rx="3"/>
    <rect x="166" y="313" width="64" height="22" rx="3"/>
    <rect x="166" y="353" width="64" height="22" rx="3"/>
    <rect x="166" y="393" width="72" height="22" rx="3"/>
  </g>
  <rect x="244" y="393" width="64" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="208" y="288">랜드마크와 길</text>
    <text x="198" y="328">지형 색조</text>
    <text x="198" y="368">풀과 절벽</text>
    <text x="202" y="408">하늘·시간대</text>
    <text x="276" y="408">구름 그림자</text>
  </g>
  <line x1="86" y1="424" x2="86" y2="444" stroke="currentColor" stroke-width="1.8" marker-end="url(#m0-hdr-arrow)"/>
  <text x="96" y="438" font-size="11" fill="var(--text-light)">겹치면</text>
  <rect x="12" y="448" width="296" height="88" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="36" cy="468" r="7" fill="var(--gold)"/>
  <g fill="currentColor" fill-opacity="0.18">
    <ellipse cx="120" cy="466" rx="16" ry="5"/>
    <ellipse cx="132" cy="462" rx="9" ry="5"/>
  </g>
  <path d="M12,520 Q70,488 140,512 Q210,480 308,506 L308,536 L12,536 Z" fill="currentColor" fill-opacity="0.12"/>
  <path d="M196,536 Q246,494 300,536 Z" fill="currentColor" fill-opacity="0.26" stroke="currentColor" stroke-width="1.2"/>
  <ellipse cx="140" cy="527" rx="20" ry="4" fill="currentColor" fill-opacity="0.22"/>
  <path d="M118,536 Q150,528 176,520 T240,508" fill="none" stroke="currentColor" stroke-width="1.8" stroke-dasharray="3 2"/>
  <g fill="currentColor" fill-opacity="0.35">
    <ellipse cx="176" cy="530" rx="7" ry="4"/>
    <ellipse cx="189" cy="532" rx="6" ry="3.5"/>
  </g>
  <rect x="243" y="492" width="10" height="18" fill="currentColor" fill-opacity="0.6"/>
  <path d="M240,493 L248,482 L256,493 Z" fill="var(--accent-color)"/>
  <g transform="translate(70,514) scale(1.3)">
    <path d="M-14,14 C-13,7 -7,5 0,5 C7,5 13,7 14,14 Z" fill="currentColor" fill-opacity="0.18"/>
    <path d="M3,5 C8,6 13,8 14,14 L3,14 Z" fill="currentColor" fill-opacity="0.4"/>
    <circle cx="0" cy="-3" r="9" fill="currentColor" fill-opacity="0.12"/>
    <path d="M2,-12 Q-2,-3 2,6 L10,6 L10,-12 Z" fill="currentColor" fill-opacity="0.4" clip-path="url(#m0-hdr-head)"/>
    <path d="M-10,-3 C-10,-12 -5,-14 0,-14 C5,-14 10,-12 10,-3 C7,-7 3,-8 0,-8 C-3,-8 -7,-7 -10,-3 Z" fill="currentColor" fill-opacity="0.5"/>
    <path d="M-7,-10 Q0,-13.5 7,-10" fill="none" stroke="var(--accent-color)" stroke-width="1.4" stroke-linecap="round"/>
    <g fill="none" stroke="currentColor" stroke-width="1.4">
      <path d="M-14,14 C-13,7 -7,5 0,5 C7,5 13,7 14,14"/>
      <circle cx="0" cy="-3" r="9"/>
    </g>
  </g>
  <text x="300" y="468" text-anchor="end" font-size="12" font-weight="700" fill="currentColor">합치면 한 장의 그림</text>
  <rect x="12" y="548" width="24" height="12" rx="2" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="42" y="558" font-size="11" fill="currentColor">공식 근거 (보도 포함)</text>
  <rect x="176" y="548" width="24" height="12" rx="2" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="206" y="558" font-size="11" fill="currentColor">커뮤니티 추정</text>
</svg>
<figcaption>한 장의 그림을 캐릭터 층(램프·얼굴 그림자·외곽선·머리 하이라이트)과 월드 층(길·지형 색조·풀과 절벽·하늘)으로 나눈 룩 분해. 실선 칩은 공식 근거(보도 포함), 점선 칩은 커뮤니티 추정이다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [커리큘럼 개요](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 다음: [M1 스타일라이즈드 캐릭터 모델링과 토폴로지](/2026/11/21/hoyo-style-m1-character-modeling-topology.html)

## 이 모듈에서 할 일

원신 화면을 보고 "애니메이션 같다"고 말하는 것은 쉽습니다. 그 인상을 Blender 파일과 셰이더 코드로 옮기려면 인상을 **장치** 단위로 쪼개야 합니다. 그림자는 몇 단계로 끊기는가, 얼굴 그림자는 왜 코 밑에 지저분하게 생기지 않는가, 멀리 보이는 탑은 왜 걸어가고 싶게 만드는가. 이 질문 하나하나가 이후 모듈의 실습 과제가 됩니다.

M0는 커리큘럼의 출발점입니다. 여기서 만든 **룩 분해표**와 **콘셉트 시트**가 두 트랙으로 갈라집니다. 캐릭터 트랙(M1~M6b)은 콘셉트 시트의 캐릭터를, 월드 트랙(M7~M12)은 그 캐릭터가 사는 지역을 만듭니다. 두 트랙이 같은 그림을 그리려면 기준이 하나여야 하고, 그 기준을 정하는 곳이 이 모듈입니다.

이 모듈에는 출처를 읽는 훈련도 들어 있습니다. 호요버스는 셰이더 소스나 제작 문서를 공개하지 않습니다. 그래서 공식 발표, 언론 보도, 커뮤니티 역분석을 **구분해서** 읽는 습관이 없으면 추정을 사실로 배우게 됩니다.

> **콘셉트에서 모델로 넘어가기 전에:** [일러스트→3D 보강 연구](/2026/12/01/hoyo-style-illustration-to-character-model.html)에서 보존할 실루엣·비례·인상을 작업 조건으로 정리합니다. 네 방향 인체 시트를 예로, 관찰 가능한 형태와 새로 설계해야 하는 부분을 나누고 실제 모델링 계획을 세웁니다.

## 학습 목표

1. 렌더링과 아트 디렉션을 다룬 호요버스 공식 발표 세 개(GDC 2021, Unite Seoul 2020, Unite Tokyo 2018)의 요점을 말하고, 각 요점이 발표 자료에서 왔는지 보도에서 왔는지 구분한다.
2. HoYo 룩의 캐릭터 장치(램프, 얼굴 그림자, 외곽선, 머리카락 하이라이트, 림 라이트)와 월드 장치(랜드마크와 길, 지형 색조, 식생, 건축, 하늘과 시간대, 후처리)를 나열한다.
3. 각 장치의 근거를 [공식], [공식·보도], [커뮤니티], [비HoYo 공식] 라벨로 표시한 룩 분해표를 만든다.
4. 원신이 캐릭터를 장면의 스타일 기준으로 삼는다는 보도를 근거로, 내 캐릭터와 지역의 콘셉트를 **캐릭터 먼저** 정한다.
5. three.js의 `MeshToonMaterial`과 `OutlineEffect`로 램프 단계 수와 외곽선 두께가 룩을 어떻게 바꾸는지 직접 관찰하고 기록한다.

## 개념: 공식 자료는 세 개의 발표가 거의 전부다

호요버스의 렌더링 기술을 직접 설명한 공식 자료는 사실상 세 개의 발표입니다. 공식 게임 채널의 개발 비하인드 영상은 캐릭터 콘셉트, 지역 디자인, 연출, 음악을 다루고 셰이더나 리깅은 다루지 않습니다. 스타레일과 ZZZ의 렌더링을 다룬 공식 기술 발표는 이 커리큘럼을 준비하며 찾지 못했습니다.

### GDC 2021: 원신의 아트 디렉션

[공식] Haoyu Cai의 [GDC 2021 발표 초록](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an)은 원신을 사실적인 오픈 월드와 구별되는 "비사실적 애니메이션풍 오픈 월드"로 소개합니다. 발표는 애니메이션 스타일을 고른 이유, 아트의 핵심 원칙, 캐릭터와 무대 디자인, 그리고 애니메이션풍 오픈 월드를 만드는 파이프라인을 다룹니다. [공식] GDC의 [발표 소개 글](https://gdconf.com/news/learn-about-making-genshin-impacts-open-world-gdc-2021)과 [공식] [녹화 영상](https://www.youtube.com/watch?v=-JFyAdI_rO8)도 있습니다.

초록은 범위만 말합니다. 세부 내용은 [공식·보도] [패미통 리포트](https://www.famitsu.com/news/202107/23228135.html)에서 옵니다. 리포트에 따르면 캐릭터가 장면의 스타일 기준이고 NPR 파이프라인으로 만들어지며, 캐릭터와 장면은 별도 패스로 렌더링됩니다. 얼굴은 전용 그림자 마스크와 동적 라이트맵으로 어느 방향의 빛에서도 셰이딩을 유지합니다. 지형은 최대 8개 레이어에 커스텀 색조(tint) 함수를 더해 레이어를 늘리지 않고 색을 바꾸고, 조명은 고정 광원 없이 24시간 주기를 따릅니다. 보도이므로 수치와 표현은 발표 원문과 다를 수 있습니다.

### Unite Seoul 2020: 원신의 렌더링 파이프라인

[공식] Zhenzhong Yi의 [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)(Unity Japan 일본어 더빙판, [녹화](https://www.youtube.com/watch?v=St1VqOctvnY))는 원신이 PC·콘솔용과 모바일용 **두 개의 커스텀 파이프라인**을 쓴다고 설명합니다. 전체 룩은 실시간 시간대와 동적 날씨를 갖춘 "PBR 기반 스타일라이즈드 렌더링"입니다. 색 보정은 ACES 파이프라인 대신 LUT를 쓰고, 톤 매핑의 색상 변화는 셰이더 트릭으로 흉내 냅니다. 외곽선은 이 슬라이드에 나오지 않습니다.

여기서 해석 하나를 분명히 해 둡니다. "캐릭터는 셀 셰이딩, 월드는 PBR에 가까운 셰이딩"이라는 구분은 슬라이드가 직접 한 말이 아닙니다. 이 발표와 GDC 리포트의 "별도 패스"를 함께 읽은 **이 커리큘럼의 해석**입니다.

### Unite Tokyo 2018: 붕괴3rd의 애니메이션풍 렌더링

[공식] Jack He의 [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)([녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM))는 원신 이전 작품인 붕괴3rd의 렌더링을 다룹니다. 세 발표 중 가장 기술적이고, 슬라이드는 대부분 제목과 글머리표입니다.

- **"Multi-Channel 2D Ramp".** 확산과 반사에 각각 램프를 씁니다.
- **외곽선.** 기하 기반이고, 두께는 정점 노멀과 정점 색으로 정합니다. 노멀과 깊이에서 뽑는 화면 공간 외곽선도 함께 소개합니다.
- **얼굴.** "Facial shading tweak"가 정점 색 마스크로 얼굴의 확산 그림자를 줄입니다. 표정은 블렌드 셰이프이고, "Character Joint Fix"가 관절 각도에 따라 블렌드 셰이프를 보간합니다.
- **머리카락.** 탄젠트 기반 이방성 조명과 여러 층의 반사, 지터 노이즈를 넣은 띠 모양 하이라이트를 씁니다.
- **후처리.** 여러 층의 블룸과 "Anime style AO"가 나옵니다.

이 발표는 원신이 아니라 붕괴3rd 발표입니다. 원신이 같은 기법을 쓴다는 공식 진술은 없으므로, 이 커리큘럼은 이 발표를 "같은 회사가 앞서 공개한 원리"로 읽습니다.

### 공식 영상은 기법이 아니라 의도를 말한다

공식 채널의 비하인드 영상은 기법 자료가 아니지만 콘셉트를 배우기에 좋습니다. 캐릭터 쪽 [공식] 영상은 경극 의상에서 출발한 [운근 제작 비하인드](https://www.youtube.com/watch?v=thdCksamSog), 사자춤에서 출발한 [가명 제작 비하인드](https://www.youtube.com/watch?v=gu1Dc_9WyAg), 최근의 [Luna IV 캐릭터 제작 비하인드](https://www.youtube.com/watch?v=PdVijhI9bK0), ZZZ의 [레미엘 디자인 ZTALK](https://www.youtube.com/watch?v=ZDF7WGT6VZs)입니다. 지역 쪽 [공식] 영상은 이전 지역과 대비되는 지형과 기후가 새 과제였다고 말하는 [드래곤스파인](https://www.youtube.com/watch?v=u8kzvjRDGOM), 지역의 현실 원형을 다루는 [노드크라이](https://www.youtube.com/watch?v=NbDXwuUWxhY), 스타레일의 [페나코니](https://www.youtube.com/watch?v=5yw_ctOEnTE)입니다. 운근 영상에 대해서는 캐릭터 디자이너가 실제 경극 의상을 영감으로 삼았다는 [공식·보도] [Siliconera 정리](https://www.siliconera.com/mihoyo-discusses-how-it-created-yun-jin-in-genshin-impact/)가 있습니다.

영상을 볼 때는 "무엇을 왜 골랐나"를 메모합니다. "어떻게 렌더링했나"는 영상에서 답을 얻을 수 없는 질문입니다.

## 개념: 캐릭터가 장면의 스타일 기준이다

<figure class="post-figure">
<svg role="img" aria-label="세로 흐름도. 위 칸은 공식 보도인 패미통 GDC 2021 리포트가 전하는 원신의 캐릭터 제작 순서다. 1 세계관 확인, 2 캐릭터가 사는 곳 결정(장소에서 출발), 3 콘셉트 그리기, 4 3D 모델 다듬기, 5 모션과 게임플레이 통합. 위 칸에서 아래 칸으로 '캐릭터가 장면의 스타일 기준'이라는 화살표가 내려간다. 아래 칸은 이 커리큘럼의 순서다. M0 콘셉트 시트에 '스타일 기준은 캐릭터'라는 한 줄을 적고, 거기서 캐릭터 트랙 M1부터 M6b(콘셉트의 캐릭터)과 월드 트랙 M7부터 M12(캐릭터가 사는 지역)로 갈라진다. 캐릭터 트랙에서 월드 트랙으로 '기준' 화살표가 간다. 두 트랙은 M13 캡스톤에서 합쳐진다. 맨 아래: 월드를 칠할 때마다 묻는 질문, 이 캐릭터 옆에 세워도 같은 그림인가." viewBox="0 0 320 584" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>캐릭터 먼저 — 원신의 제작 순서에서 이 커리큘럼의 순서로</title>
  <defs>
    <marker id="m0-line-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">캐릭터 먼저, 월드는 캐릭터를 기준으로</text>
  <rect x="8" y="34" width="304" height="228" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <rect x="18" y="44" width="68" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="52" y="59" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">공식·보도</text>
  <text x="94" y="59" font-size="12" font-weight="700" fill="currentColor">원신의 캐릭터 제작 순서</text>
  <text x="18" y="82" font-size="11" fill="var(--text-light)">출처: 패미통 GDC 2021 리포트</text>
  <line x1="30" y1="105" x2="30" y2="241" stroke="currentColor" stroke-width="1.6"/>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2">
    <rect x="44" y="92" width="256" height="26" rx="3"/>
    <rect x="44" y="126" width="256" height="26" rx="3"/>
    <rect x="44" y="160" width="256" height="26" rx="3"/>
    <rect x="44" y="194" width="256" height="26" rx="3"/>
    <rect x="44" y="228" width="256" height="26" rx="3"/>
  </g>
  <g fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.4">
    <circle cx="30" cy="105" r="10"/>
    <circle cx="30" cy="139" r="10"/>
    <circle cx="30" cy="173" r="10"/>
    <circle cx="30" cy="207" r="10"/>
    <circle cx="30" cy="241" r="10"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="30" y="109">1</text>
    <text x="30" y="143">2</text>
    <text x="30" y="177">3</text>
    <text x="30" y="211">4</text>
    <text x="30" y="245">5</text>
  </g>
  <g font-size="12" fill="currentColor">
    <text x="54" y="110">세계관 확인</text>
    <text x="54" y="144">캐릭터가 사는 곳 결정</text>
    <text x="54" y="178">콘셉트 그리기</text>
    <text x="54" y="212">3D 모델 다듬기</text>
    <text x="54" y="246">모션·게임플레이 통합</text>
  </g>
  <text x="292" y="144" text-anchor="end" font-size="11" fill="var(--text-light)">장소에서 출발</text>
  <line x1="160" y1="262" x2="160" y2="318" stroke="currentColor" stroke-width="1.8" marker-end="url(#m0-line-arrow)"/>
  <rect x="58" y="276" width="204" height="26" rx="13" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="2"/>
  <text x="160" y="293" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">캐릭터가 장면의 스타일 기준</text>
  <rect x="8" y="320" width="304" height="256" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <rect x="18" y="330" width="78" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.4"/>
  <text x="57" y="345" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">이 커리큘럼</text>
  <text x="104" y="345" font-size="12" font-weight="700" fill="currentColor">이 커리큘럼의 순서</text>
  <rect x="50" y="362" width="220" height="40" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <text x="160" y="378" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">M0 · 콘셉트 시트</text>
  <text x="160" y="395" text-anchor="middle" font-size="11" fill="currentColor">“스타일 기준은 캐릭터” 한 줄</text>
  <g fill="none" stroke="currentColor" stroke-width="1.8">
    <polyline points="160,402 160,410 76,410 76,420" marker-end="url(#m0-line-arrow)"/>
    <polyline points="160,410 244,410 244,420" marker-end="url(#m0-line-arrow)"/>
  </g>
  <rect x="16" y="422" width="120" height="60" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <rect x="184" y="422" width="120" height="60" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <g text-anchor="middle" fill="currentColor">
    <text x="76" y="440" font-size="12" font-weight="700">캐릭터 트랙</text>
    <text x="76" y="456" font-size="11">M1–M6b</text>
    <text x="76" y="472" font-size="11" fill="var(--text-light)">콘셉트의 캐릭터</text>
    <text x="244" y="440" font-size="12" font-weight="700">월드 트랙</text>
    <text x="244" y="456" font-size="11">M7–M12</text>
    <text x="244" y="472" font-size="11" fill="var(--text-light)">캐릭터가 사는 지역</text>
  </g>
  <line x1="137" y1="446" x2="182" y2="446" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#m0-line-arrow)"/>
  <text x="160" y="439" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">기준</text>
  <g fill="none" stroke="currentColor" stroke-width="1.8">
    <polyline points="76,482 76,492 244,492 244,482"/>
    <line x1="160" y1="492" x2="160" y2="506" marker-end="url(#m0-line-arrow)"/>
  </g>
  <rect x="100" y="508" width="120" height="26" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="160" y="525" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">M13 · 캡스톤</text>
  <text x="160" y="552" text-anchor="middle" font-size="11" fill="var(--text-light)">월드를 칠할 때마다 묻기</text>
  <text x="160" y="568" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">이 캐릭터 옆에 세워도 같은 그림인가?</text>
</svg>
<figcaption>위: 패미통 리포트가 전하는 원신의 캐릭터 제작 순서([공식·보도]). 아래: 그 원칙을 옮긴 이 커리큘럼의 순서. 두 트랙은 M0에서 갈라지고, 월드는 캐릭터를 스타일 기준으로 삼는다.</figcaption>
</figure>

[공식·보도] [패미통 리포트](https://www.famitsu.com/news/202107/23228135.html)가 전하는 원신의 캐릭터 제작 순서는 이렇습니다. 세계관을 확인하고, 캐릭터가 어디에 사는지 정하고, 콘셉트를 그리고, 3D 모델을 다듬고, 모션과 게임플레이를 통합합니다. 캐릭터는 장소에서 출발하고, 장면은 캐릭터를 기준으로 칠해집니다. [공식·보도] [Siliconera 보도](https://www.siliconera.com/genshin-impact-gdc-2021-character-designs/)는 캐릭터 하나가 여러 팀을 거치며 "한 사람이 만드는 캐릭터는 없다"는 발언을 전합니다.

다른 작품의 제작진도 비슷한 말을 합니다. 스타레일의 Chengnan An은 캐릭터나 레벨을 팀들이 초기부터 함께 구상한다고 말하고([공식·보도] [Anime News Network](https://animenewsnetwork.com/interview/2025-04-28/honkai-star-rail-lead-game-designer-chengnan-an-on-creating-an-immersive-world/.223853)), 각 행성을 "캐릭터와 이야기의 무대"로 생각한다고 말합니다([공식·보도] [Gaming Age](https://gaming-age.com/2025/04/a-chat-with-honkai-star-rails-lead-game-designer-chengnan-an/amp)). 반대 방향의 말도 있습니다. ZZZ 제작진은 캐릭터 제작 방법을 하나로 정하지 않는다고 말합니다. 하나로 정하면 흥미로운 디자인의 여지가 줄어든다는 이유입니다([공식·보도] [AUTOMATON](https://automaton-media.com/en/news/zenless-zone-zeros-flashy-character-designs-are-a-result-of-the-dev-team-not-wanting-to-settle-on-just-one-character-creation-method-it-would-only-limit-our-ability-to-create-intere/)).

두 말은 충돌하지 않습니다. **룩의 기준은 하나로 묶고, 디자인 방법은 열어 둡니다.** 이 커리큘럼이 콘셉트 시트에서 캐릭터를 먼저 정하고, 월드를 칠할 때마다 "이 캐릭터 옆에 세워도 같은 그림인가"를 묻는 이유가 여기 있습니다.

## 개념: 룩을 장치로 쪼개기

룩 분해는 화면에서 보이는 효과 하나를 **장치 하나**로 부르고, 그 장치마다 근거의 종류를 적는 일입니다. 아래 두 표는 이 커리큘럼이 수집한 근거로 채운 예시입니다. 여러분의 표는 직접 본 장면과 직접 읽은 자료로 다시 채웁니다.

<figure class="post-figure">
<svg role="img" aria-label="오리지널 캐릭터 흉상 하나에 장치를 한 겹씩 더한 세로 그림. 1 베이스 색: 평평한 색, 아직 음영 없음, 근거 라벨 없는 출발점. 2 램프로 끊긴 그림자: 그림자가 2~3단계로 끊기고 코 밑에 얼룩이 생긴다. 램프는 공식 근거, 재질별 램프 행은 커뮤니티 추정. 3 얼굴 그림자 마스크: 빛이 돌아도 코 밑 얼룩이 없다. 전용 마스크는 공식 보도, SDF 맵은 커뮤니티 추정. 4 외곽선: 부위마다 두께가 다른 선, 기하 외곽선은 공식 근거. 5 머리 하이라이트와 림 라이트: 머리를 가로지르는 띠와 가장자리의 얇은 선. 띠 하이라이트는 공식 근거, 림 라이트 해석은 커뮤니티 추정. 범례: 실선 칩은 공식 근거(보도 포함), 점선 칩은 커뮤니티 추정." viewBox="0 0 320 488" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>캐릭터 흉상을 다섯 겹으로 — 겹마다 근거 라벨</title>
  <defs>
    <clipPath id="m0-layers-head">
      <ellipse cx="40" cy="32" rx="16" ry="19"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">캐릭터 흉상을 다섯 겹으로</text>
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.5">
    <rect x="12" y="36" width="80" height="76" rx="3"/>
    <rect x="12" y="120" width="80" height="76" rx="3"/>
    <rect x="12" y="204" width="80" height="76" rx="3"/>
    <rect x="12" y="288" width="80" height="76" rx="3"/>
    <rect x="12" y="372" width="80" height="76" rx="3"/>
  </g>
  <g transform="translate(12,38)">
    <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72 Z" fill="currentColor" fill-opacity="0.22"/>
    <rect x="35" y="46" width="10" height="10" fill="currentColor" fill-opacity="0.12"/>
    <ellipse cx="40" cy="32" rx="16" ry="19" fill="currentColor" fill-opacity="0.12"/>
    <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z" fill="currentColor" fill-opacity="0.45"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="33" y1="34" x2="36" y2="34"/><line x1="44" y1="34" x2="47" y2="34"/></g>
  </g>
  <g transform="translate(12,122)">
    <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72 Z" fill="currentColor" fill-opacity="0.22"/>
    <path d="M44,55 C54,55 64,58 66,72 L46,72 Z" fill="currentColor" fill-opacity="0.3"/>
    <rect x="35" y="46" width="10" height="10" fill="currentColor" fill-opacity="0.35"/>
    <ellipse cx="40" cy="32" rx="16" ry="19" fill="currentColor" fill-opacity="0.12"/>
    <path d="M44,10 Q36,32 44,54 L60,54 L60,10 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#m0-layers-head)"/>
    <ellipse cx="38" cy="41" rx="3.5" ry="2.5" fill="currentColor" fill-opacity="0.4"/>
    <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z" fill="currentColor" fill-opacity="0.45"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="33" y1="34" x2="36" y2="34"/><line x1="44" y1="34" x2="47" y2="34"/></g>
  </g>
  <g transform="translate(12,206)">
    <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72 Z" fill="currentColor" fill-opacity="0.22"/>
    <path d="M44,55 C54,55 64,58 66,72 L46,72 Z" fill="currentColor" fill-opacity="0.3"/>
    <rect x="35" y="46" width="10" height="10" fill="currentColor" fill-opacity="0.35"/>
    <ellipse cx="40" cy="32" rx="16" ry="19" fill="currentColor" fill-opacity="0.12"/>
    <path d="M46,10 Q40,32 46,54 L60,54 L60,10 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#m0-layers-head)"/>
    <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z" fill="currentColor" fill-opacity="0.45"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="33" y1="34" x2="36" y2="34"/><line x1="44" y1="34" x2="47" y2="34"/></g>
  </g>
  <g transform="translate(12,290)">
    <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72 Z" fill="currentColor" fill-opacity="0.22"/>
    <path d="M44,55 C54,55 64,58 66,72 L46,72 Z" fill="currentColor" fill-opacity="0.3"/>
    <rect x="35" y="46" width="10" height="10" fill="currentColor" fill-opacity="0.35"/>
    <ellipse cx="40" cy="32" rx="16" ry="19" fill="currentColor" fill-opacity="0.12"/>
    <path d="M46,10 Q40,32 46,54 L60,54 L60,10 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#m0-layers-head)"/>
    <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z" fill="currentColor" fill-opacity="0.45"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="33" y1="34" x2="36" y2="34"/><line x1="44" y1="34" x2="47" y2="34"/></g>
    <g fill="none" stroke="currentColor" stroke-width="1.8">
      <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72"/>
      <ellipse cx="40" cy="32" rx="16" ry="19"/>
      <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z"/>
    </g>
  </g>
  <g transform="translate(12,374)">
    <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72 Z" fill="currentColor" fill-opacity="0.22"/>
    <path d="M44,55 C54,55 64,58 66,72 L46,72 Z" fill="currentColor" fill-opacity="0.3"/>
    <rect x="35" y="46" width="10" height="10" fill="currentColor" fill-opacity="0.35"/>
    <ellipse cx="40" cy="32" rx="16" ry="19" fill="currentColor" fill-opacity="0.12"/>
    <path d="M46,10 Q40,32 46,54 L60,54 L60,10 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#m0-layers-head)"/>
    <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z" fill="currentColor" fill-opacity="0.45"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="33" y1="34" x2="36" y2="34"/><line x1="44" y1="34" x2="47" y2="34"/></g>
    <g fill="none" stroke="currentColor" stroke-width="1.8">
      <path d="M14,72 C16,58 28,54 40,54 C52,54 64,58 66,72"/>
      <ellipse cx="40" cy="32" rx="16" ry="19"/>
      <path d="M23,30 C22,12 31,7 40,7 C49,7 58,12 57,30 C52,21 46,19 40,20 C34,19 28,21 23,30 Z"/>
    </g>
    <path d="M29,15 Q40,10 51,15" fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linecap="round"/>
    <g fill="none" stroke="var(--gold)" stroke-width="1.6" stroke-linecap="round">
      <path d="M54,24 Q57,32 53,44"/>
      <path d="M58,59 Q64,63 65,70"/>
    </g>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="100" y="54">1 베이스 색</text>
    <text x="100" y="138">2 램프로 끊긴 그림자</text>
    <text x="100" y="222">3 얼굴 그림자 마스크</text>
    <text x="100" y="306">4 외곽선</text>
    <text x="100" y="390">5 머리 하이라이트 · 림 라이트</text>
  </g>
  <g font-size="11" fill="var(--text-light)">
    <text x="100" y="72">평평한 색, 아직 음영 없음</text>
    <text x="100" y="97">근거 라벨 없음 (출발점)</text>
    <text x="100" y="156">그림자가 2~3단계로 끊긴다</text>
    <text x="100" y="240">빛이 돌아도 코 밑 얼룩이 없다</text>
    <text x="100" y="324">부위마다 두께가 다른 선</text>
    <text x="100" y="408">머리를 가로지르는 띠, 가장자리 선</text>
  </g>
  <g fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8">
    <rect x="100" y="166" width="72" height="22" rx="3"/>
    <rect x="100" y="250" width="104" height="22" rx="3"/>
    <rect x="100" y="334" width="110" height="22" rx="3"/>
    <rect x="100" y="418" width="104" height="22" rx="3"/>
  </g>
  <g fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3">
    <rect x="178" y="166" width="118" height="22" rx="3"/>
    <rect x="210" y="250" width="98" height="22" rx="3"/>
    <rect x="210" y="418" width="98" height="22" rx="3"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="136" y="181">램프 [공식]</text>
    <text x="237" y="181">재질별 행 [커뮤니티]</text>
    <text x="152" y="265">마스크 [공식·보도]</text>
    <text x="259" y="265">SDF 맵 [커뮤니티]</text>
    <text x="155" y="349">기하 외곽선 [공식]</text>
    <text x="152" y="433">띠 하이라이트 [공식]</text>
    <text x="259" y="433">림 라이트 [커뮤니티]</text>
  </g>
  <rect x="12" y="462" width="24" height="12" rx="2" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="42" y="472" font-size="11" fill="currentColor">공식 근거 (보도 포함)</text>
  <rect x="176" y="462" width="24" height="12" rx="2" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="206" y="472" font-size="11" fill="currentColor">커뮤니티 추정</text>
</svg>
<figcaption>캐릭터 장치를 한 겹씩 더한 흉상. 2겹의 코 밑 얼룩이 3겹의 얼굴 그림자 마스크에서 사라진다. 실선 칩은 공식 근거(보도 포함), 점선 칩은 커뮤니티 추정이며 표의 라벨과 같다.</figcaption>
</figure>

**캐릭터 장치**

| 장치 | 화면에서 보이는 것 | 근거 | 라벨 | 다룰 모듈 |
| --- | --- | --- | --- | --- |
| 램프 그림자 | 그림자가 2~3단계로 끊기고 그림자 색이 따로 있음 | 붕괴3rd의 Multi-Channel 2D Ramp ([Unite Tokyo 2018](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)) | [공식] | M3, M4, M5 |
| 재질별 램프 행 | 피부·금속·천의 그림자 색이 다름 | 라이트맵 A 채널을 재질 ID로, 램프를 낮 5행·밤 5행으로 읽는 분석(이 커리큘럼은 M3에서 낮 4행·밤 4행으로 단순화) ([원신 캐릭터 셰이더 분석 재현](https://juejin.cn/post/7207631397094948920)) | [커뮤니티] | M3 |
| 얼굴 그림자 | 빛이 돌아도 코 밑에 얼룩이 없고 그림자 경계가 그림처럼 움직임 | 얼굴 전용 그림자 마스크와 동적 라이트맵 ([패미통](https://www.famitsu.com/news/202107/23228135.html)) | [공식·보도] | M3, M4, M5 |
| SDF 얼굴 맵 | 위와 같음 | 빛 각도별 마스크를 SDF로 합친 임계값 맵이라는 해석 ([techartnomad](https://techartnomad.tistory.com/124)) | [커뮤니티] | M3 |
| 외곽선 | 일정한 두께의 선, 부위마다 두께가 다름 | 정점 노멀과 정점 색으로 두께를 정하는 기하 외곽선 ([Unite Tokyo 2018](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)) | [공식] | M1, M4, M5 |
| 머리카락 하이라이트 | 머리를 가로지르는 띠 모양 반사 | 지터 노이즈를 넣은 띠 하이라이트 ([Unite Tokyo 2018](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)) | [공식] | M3, M4 |
| 림 라이트 | 실루엣 가장자리의 얇은 흰 선 | 프레넬이 아니라 깊이 텍스처의 Sobel 에지라는 분석 ([Adrian Mendez, Juejin 재게시](https://juejin.cn/post/7206577654933569596)) | [커뮤니티] | M4, M5 |

**월드 장치**

| 장치 | 화면에서 보이는 것 | 근거 | 라벨 | 다룰 모듈 |
| --- | --- | --- | --- | --- |
| 랜드마크와 길 | 멀리 보이는 큰 것이 첫 목적지가 됨 | 폰타인에서 거대한 폭포를 첫 방문지로 추천, 경계에 워프 포인트를 열어 진입 문턱을 낮춤 ([AUTOMATON](https://automaton-media.com/articles/interviewsjp/20230927-266033/)) | [공식·보도] | M7 |
| 지형 색조 | 같은 풀밭이 지역마다 다른 색 | 최대 8레이어와 색조 함수 ([패미통](https://www.famitsu.com/news/202107/23228135.html)) | [공식·보도] | M8 |
| 지형이 기반 | 산세가 지역의 성격을 정함 | "지형은 이 세계의 모든 내용을 받치는 기반" ([장가계 편](https://www.bilibili.com/video/BV1B54y117Wn)) | [공식] | M8 |
| 풀과 절벽 | 풀은 한 색에서 출발해 칠해지고, 절벽은 거리에 따라 달라짐 | 풀은 데이터에 한 색, 아티스트가 색조를 입힘. 절벽·바위는 텍스처 3장을 섞고 거리에 따라 변함 ([패미통](https://www.famitsu.com/news/202107/23228135.html)) | [공식·보도] | M8, M9 |
| 건축 | 현실 양식이 보이지만 그대로는 아님 | 현실 레퍼런스는 해체하고 다시 만든다 ([Yahoo Gaming SEA](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)) | [공식·보도] | M10 |
| 하늘과 시간대 | 시간에 따라 하늘과 그림자 색이 바뀜 | 고정 광원 없이 24시간 주기, 나무는 최소 밝기 보장 ([패미통](https://www.famitsu.com/news/202107/23228135.html)) | [공식·보도] | M11 |
| 구름 그림자 | 땅 위를 흘러가는 큰 그림자 | 하늘의 구름이 아니라 지면에 흘린 노이즈 텍스처라는 관찰 ([Stylized Station](https://threadreaderapp.com/thread/1659208008491208704.html)) | [커뮤니티] | M11 |
| 후처리 | 밝은 부분의 번짐과 색감 | ACES 대신 LUT ([Unite Seoul 2020](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)), 붕괴3rd의 다층 블룸 ([Unite Tokyo 2018](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)) | [공식] | M11 |

표를 채우며 세 가지 규칙을 지킵니다.

1. **같은 장치에 두 줄을 허용합니다.** 얼굴 그림자처럼 공식 보도("전용 마스크")와 커뮤니티 해석("SDF 맵")이 다른 깊이로 같은 것을 말하면 두 줄로 나눠 적습니다.
2. **커뮤니티 줄은 추정입니다.** [커뮤니티] [원신 캐릭터 셰이더 분석 재현](https://juejin.cn/post/7207631397094948920)의 저자는 원신의 셰이더를 역공학하지 않았고 시각 효과만 보고 재현했다고 스스로 밝힙니다. 이 글의 그림에는 게임 텍스처가 쓰였으니 분석만 참고합니다.
3. **근거가 없으면 비워 둡니다.** 예를 들어 일곱 신상이나 순간이동 포인트를 시선 기준점으로 쓴다는 규칙은 이 커리큘럼이 공식 근거를 찾지 못했습니다. 빈칸은 "아직 모른다"는 정보입니다.

## 개념: 레퍼런스는 해체하고 다시 만든다

호요버스 제작진은 원신의 현실 레퍼런스를 단순히 고쳐 쓰지 않고 **해체한 뒤 다시 만든다**고 말합니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)). 공식 원신 계정의 계림 편은 계림의 풍경과 문화 요소가 리월의 한 지역에 영감을 주었다고 소개하며, 플레이어가 머물며 탐험하고 싶은 오픈 월드를 만드는 것이 가장 큰 바람이라고 적습니다([공식] [HoYoLAB 계림 편](https://www.hoyolab.com/article/96306)).

이 원칙은 저작권 규칙과도 맞닿아 있습니다. [공식] [Honkai: Star Rail Fan Creations Guide](https://www.hoyolab.com/article/17883171)는 팬 창작물이 "독창적인(original) 팬 콘텐츠"여야 한다고 요구하고, 모델을 포함한 공식 소재를 추출하거나 복사해 판매하는 행위에 대응하겠다고 밝힙니다. 그래서 이 시리즈의 콘셉트 시트는 HoYo 캐릭터의 스크린샷을 오려 붙이지 않습니다. 레퍼런스에서 **원리**를 뽑아 메모하고, 캐릭터와 지역은 내 레퍼런스(내가 찍은 사진, 내가 아는 문화, 공공 도메인 자료)로 새로 만듭니다. 커뮤니티 셰이더 대부분이 추출 에셋을 전제로 한다는 점도 [커리큘럼의 저작권 절](/2026/11/21/hoyo-style-3d-overview-curriculum.html#저작권과-라이선스-하지-않을-것)에 정리해 두었습니다.

## 실습 1: Blender로 콘셉트 시트의 뼈대 세우기

M0의 Blender 산출물은 모델이 아니라 **기준**입니다. 캐릭터의 키와 머리 비율, 색 팔레트, 지역의 랜드마크 크기를 한 파일에 세워 두면, M1의 모델링과 M7의 그레이박스가 같은 자를 씁니다.

1. **작업 폴더를 만듭니다.** `hoyo-style/` 아래에 `ref/`(내 사진과 메모), `blend/`, `web/`, `notes/`를 둡니다. 룩 분해표와 콘셉트 시트는 `notes/`에 마크다운으로 저장합니다.
2. **룩 분해표 템플릿을 복사합니다.** 위의 두 표를 그대로 쓰지 말고 아래 템플릿에 직접 채웁니다. "관찰" 칸에는 영상의 시각(타임스탬프)과 내 말로 쓴 설명을 적습니다. 영상 프레임 캡처는 저장하지 않습니다.

   ```text
   # 룩 분해표 (내 메모)

   | 장치 | 관찰 (영상, 시각, 내 설명) | 근거 자료 | 라벨 | 확신도 | 내 구현 계획 (모듈) |
   | --- | --- | --- | --- | --- | --- |
   | 램프 그림자 | 예) 캐릭터 실연 mm:ss, 팔 그림자가 2단으로 끊김 | Unite Tokyo 2018 슬라이드 | 공식 | 높음 | M3 램프 3단, M4·M5에서 구현 |
   | 얼굴 그림자 | 예) 같은 영상 mm:ss, 고개를 돌려도 코 그림자 없음 | 패미통 GDC 2021 리포트 | 공식·보도 | 중간 | M3 SDF 얼굴 맵 |
   | 얼굴 그림자 (구현 해석) | 위와 같음 | techartnomad SDF 글 | 커뮤니티 | 추정 | M3 |
   | 랜드마크 | 예) 지역 영상 mm:ss, 언덕 위 탑이 길 끝에 보임 | AUTOMATON 폰타인 인터뷰 | 공식·보도 | 중간 | M7 그레이박스 |
   | (빈 줄) | | | | | |
   ```

{: start="3"}
3. **콘셉트 시트를 씁니다.** 캐릭터 한 명과 그가 사는 지역 하나만 정합니다. 원신의 순서를 따라 장소를 먼저 쓰고 캐릭터를 씁니다.

   ```text
   # 콘셉트 시트

   ## 지역 (캐릭터가 사는 곳)
   - 한 줄 세계관: 바람이 늘 같은 방향으로 부는 고원의 염전 마을
   - 랜드마크: 마을 어디서나 보이는 풍향탑 (높이 약 18 m)
   - 지형 성격: 완만한 고원 + 소금 웅덩이 + 한쪽 끝의 절벽
   - 현실 레퍼런스 (해체할 원리만): 내가 찍은 염전 사진의 수평선, 풍차의 실루엣

   ## 캐릭터
   - 역할: 풍향탑을 지키는 견습 관측사
   - 키와 비율: 1.45 m, 6.5등신 (예시 값)
   - 실루엣 한 줄: 큰 모자 챙 + 짧은 망토 + 긴 장대
   - 팔레트: 피부, 머리, 겉옷, 강조색, 그림자색 (아래 스크립트의 PALETTE)
   - 의상 레이어: 속옷/셔츠 → 조끼 → 망토 → 모자 (M1에서 객체 분리 단위)
   - 지역과의 연결: 망토 색이 소금 웅덩이에 비친 하늘색과 같은 계열
   ```

{: start="4"}
4. **Blender에 기준 장면을 세웁니다.** 아래 스크립트는 단위를 미터로 맞추고, `REF`·`CHAR`·`WORLD` 컬렉션을 만들고, 캐릭터 키 막대와 머리 단위 눈금, 팔레트 견본, 랜드마크 자리 상자를 만듭니다. Blender의 Scripting 탭에서 Object Mode 상태로 실행하거나, 터미널에서 백그라운드로 실행해 파일을 저장합니다. 스크립트는 시작할 때 기본 장면의 Cube, Camera, Light가 있으면 지웁니다. 그래서 **새 파일에서 한 번만** 실행합니다. 블록아웃을 시작한 뒤 다시 실행하면 이름이 `Cube`인 블록아웃 조각까지 지워지고 `REF` 오브젝트가 `.001`로 중복됩니다. `HEIGHT_M`, `HEADS`, `PALETTE`는 콘셉트 시트의 값으로 바꿉니다.

   ```python
   import sys
   import bpy

   HEIGHT_M = 1.45
   HEADS = 6.5
   PALETTE = {
       "skin": "#F2D2C0",
       "hair": "#3A3048",
       "coat": "#2E6E8E",
       "accent": "#E2A23A",
       "shadow": "#6B5B8E",
   }


   def srgb_to_linear(c):
       return c / 12.92 if c <= 0.04045 else ((c + 0.055) / 1.055) ** 2.4


   def hex_to_rgba(hex_code):
       h = hex_code.lstrip("#")
       rgb = [srgb_to_linear(int(h[i:i + 2], 16) / 255) for i in (0, 2, 4)]
       return (*rgb, 1.0)


   def collection(name):
       col = bpy.data.collections.get(name) or bpy.data.collections.new(name)
       if col.name not in bpy.context.scene.collection.children:
           bpy.context.scene.collection.children.link(col)
       return col


   def add_box(name, size, location, col):
       bpy.ops.mesh.primitive_cube_add(size=1, location=location)
       obj = bpy.context.active_object
       obj.name = name
       obj.scale = size
       bpy.ops.object.transform_apply(scale=True)
       for c in obj.users_collection:
           c.objects.unlink(obj)
       col.objects.link(obj)
       return obj


   def swatch_material(name, hex_code):
       mat = bpy.data.materials.get(name) or bpy.data.materials.new(name)
       mat.use_nodes = True  # Blender 4.2 needs this; 5.x warns that it is deprecated
       bsdf = next(n for n in mat.node_tree.nodes if n.type == "BSDF_PRINCIPLED")
       rgba = hex_to_rgba(hex_code)
       bsdf.inputs[0].default_value = rgba
       mat.diffuse_color = rgba
       return mat


   for default_name in ("Cube", "Camera", "Light"):
       default_obj = bpy.data.objects.get(default_name)
       if default_obj is not None:
           bpy.data.objects.remove(default_obj, do_unlink=True)

   scene = bpy.context.scene
   scene.unit_settings.system = "METRIC"
   scene.unit_settings.scale_length = 1.0

   ref, world_col = collection("REF"), collection("WORLD")
   collection("CHAR")

   add_box("REF_height_ruler", (0.04, 0.04, HEIGHT_M), (-0.6, 0, HEIGHT_M / 2), ref)
   head = HEIGHT_M / HEADS
   for i in range(int(HEADS) + 1):
       add_box(f"REF_head_{i}", (0.3, 0.01, 0.005), (-0.6, 0, i * head), ref)

   for i, (key, hex_code) in enumerate(PALETTE.items()):
       sw = add_box(f"REF_swatch_{key}", (0.2, 0.02, 0.2), (0.6 + i * 0.25, 0, HEIGHT_M + 0.3), ref)
       sw.data.materials.append(swatch_material(f"PAL_{key}", hex_code))

   add_box("WORLD_landmark_placeholder", (4, 4, 18), (0, 60, 9), world_col)

   if "--" in sys.argv:
       out = sys.argv[sys.argv.index("--") + 1]
       bpy.ops.wm.save_as_mainfile(filepath=out)
       print("saved", out, "head_unit_m", round(head, 3))
   ```

   ```bash
   # macOS에서 blender가 PATH에 없으면 /Applications/Blender.app/Contents/MacOS/Blender
   blender --factory-startup -b --python concept_scaffold.py -- "$PWD/blend/concept.blend"
   ```

{: start="5"}
5. **실루엣을 블록아웃합니다.** `CHAR` 컬렉션에 원기둥, 구, 큐브만으로 캐릭터의 큰 덩어리(머리, 모자 챙, 몸통, 망토, 장대)를 쌓습니다. 키 막대와 머리 눈금에 맞춥니다. 디테일은 M1의 일입니다.
6. **실루엣과 색을 시험합니다.** 뷰포트 셰이딩을 Solid로 두고 Lighting을 Flat, Color를 Single(검정)로 바꾸면 실루엣만 남습니다. 이 상태에서 캐릭터가 누구인지 알아볼 수 있어야 합니다. 다음으로 Color를 Material로 바꿔 팔레트 견본의 색이 서로 구별되는지 봅니다.
7. **거리감을 확인합니다.** Add → Camera로 카메라를 하나 추가해 캐릭터 뒤 어깨 높이에 두고 랜드마크 상자(60 m 앞, 18 m 높이)를 봅니다. 상자가 화면에서 너무 작거나 크면 콘셉트 시트의 높이와 거리를 고칩니다. 이 숫자는 M7 레벨 디자인의 첫 가설이 됩니다.

## 실습 2: three.js 공식 툰 예제 돌리고 바꿔 보기

M0의 three.js 산출물은 [비HoYo 공식] [Toon Material with OutlineEffect](https://threejs.org/examples/webgl_materials_toon.html) 예제를 돌리고, 램프 단계 수와 외곽선 두께를 바꾼 기록입니다. WebGLRenderer를 씁니다.

1. **예제를 실행합니다.** 브라우저에서 위 링크를 열면 바로 돌아갑니다. 소스를 고쳐 보려면 저장소를 얕게 받아 정적 서버로 엽니다.

   ```bash
   git clone --depth 1 https://github.com/mrdoob/three.js.git
   cd three.js
   npx serve .
   # 브라우저에서 http://localhost:3000/examples/webgl_materials_toon.html
   ```

{: start="2"}
2. **예제가 하는 일을 읽습니다.** 예제는 열마다 단계 수가 다른 그라디언트 맵을 `DataTexture`로 만들어 `MeshToonMaterial`의 `gradientMap`에 넣고, 마지막에 `OutlineEffect`로 장면 전체를 그립니다. [비HoYo 공식] [MeshToonMaterial 문서](https://threejs.org/docs/pages/MeshToonMaterial.html)는 그라디언트 맵의 `minFilter`와 `magFilter`를 `NearestFilter`로 두고, 색이 아닌 데이터이므로 `NoColorSpace`로 다루라고 적습니다. `gradientMap`이 바로 이 커리큘럼이 말하는 램프의 가장 단순한 형태입니다.
3. **외곽선을 바꿔 봅니다.** 예제의 `new OutlineEffect( renderer )`를 `new OutlineEffect( renderer, { defaultThickness: 0.008 } )`로 바꾸고 새로 고칩니다. 기본값은 0.003입니다([비HoYo 공식] [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)). 이 클래스는 메시를 뒷면으로 한 번 더 그리면서 노멀 방향으로 밀어내는 inverted hull 방식이고, 밀어내는 양에 클립 공간의 `w`를 곱하므로 카메라에서 멀어져도 화면상의 두께가 거의 일정합니다. WebGPURenderer에서는 같은 파일이 `ToonOutlinePassNode`를 쓰라고 안내합니다.
4. **내 실험대를 만듭니다.** 예제를 고치는 대신 작은 Vite 프로젝트를 만들면 이후 모듈에서 그대로 이어 쓸 수 있습니다. 램프를 만드는 `ramp.js`는 M1의 뷰어에서 다시 씁니다.

   ```bash
   npm create vite@latest toon-lab -- --template vanilla
   cd toon-lab
   npm install three
   # src/main.js의 내용을 아래 main.js로 바꾸고, 같은 폴더에 ramp.js를 만든다
   npm run dev
   ```

   ```js
   // ramp.js
   import * as THREE from 'three';

   export function makeRamp(steps) {
     const data = new Uint8Array(steps);
     for (let i = 0; i < steps; i++) {
       data[i] = Math.round(((i + 1) / steps) * 255);
     }
     const ramp = new THREE.DataTexture(data, steps, 1, THREE.RedFormat);
     ramp.minFilter = THREE.NearestFilter;
     ramp.magFilter = THREE.NearestFilter;
     ramp.colorSpace = THREE.NoColorSpace;
     ramp.needsUpdate = true;
     return ramp;
   }
   ```

   ```js
   // main.js
   import * as THREE from 'three';
   import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
   import { OutlineEffect } from 'three/addons/effects/OutlineEffect.js';
   import GUI from 'three/addons/libs/lil-gui.module.min.js';
   import { makeRamp } from './ramp.js';

   const renderer = new THREE.WebGLRenderer({ antialias: true });
   renderer.setPixelRatio(window.devicePixelRatio);
   renderer.setSize(window.innerWidth, window.innerHeight);
   document.body.appendChild(renderer.domElement);

   const scene = new THREE.Scene();
   scene.background = new THREE.Color(0xd8dde6);
   const camera = new THREE.PerspectiveCamera(35, window.innerWidth / window.innerHeight, 0.1, 100);
   camera.position.set(0, 1.2, 4.5);
   const controls = new OrbitControls(camera, renderer.domElement);
   controls.target.set(0, 0.9, 0);
   controls.update();

   const ambient = new THREE.AmbientLight(0xffffff, 0.6);
   const sun = new THREE.DirectionalLight(0xffffff, 2.5);
   scene.add(ambient, sun);

   const params = { steps: 3, thickness: 0.004, outline: true, lightAngle: 40, ambient: 0.6 };
   const materials = [0xf2d2c0, 0x2e6e8e, 0xe2a23a].map(
     (color) => new THREE.MeshToonMaterial({ color, gradientMap: makeRamp(params.steps) })
   );
   const [skin, coat, accent] = materials;

   const head = new THREE.Mesh(new THREE.SphereGeometry(0.28, 48, 24), skin);
   head.position.set(0, 1.55, 0);
   const body = new THREE.Mesh(new THREE.CapsuleGeometry(0.3, 0.7, 8, 32), coat);
   body.position.set(0, 0.85, 0);
   const knot = new THREE.Mesh(new THREE.TorusKnotGeometry(0.3, 0.1, 160, 24), accent);
   knot.position.set(1.2, 1.0, 0);
   scene.add(head, body, knot);

   const effect = new OutlineEffect(renderer, { defaultThickness: params.thickness });

   function applyParams() {
     for (const m of materials) {
       m.gradientMap.dispose();
       m.gradientMap = makeRamp(params.steps);
       m.userData.outlineParameters = { thickness: params.thickness, visible: params.outline };
       m.needsUpdate = true;
     }
     const a = THREE.MathUtils.degToRad(params.lightAngle);
     sun.position.set(Math.sin(a) * 5, 4, Math.cos(a) * 5);
     ambient.intensity = params.ambient;
   }

   const gui = new GUI();
   gui.add(params, 'steps', 2, 6, 1).name('ramp steps').onChange(applyParams);
   gui.add(params, 'thickness', 0, 0.02, 0.001).name('outline thickness').onChange(applyParams);
   gui.add(params, 'outline').onChange(applyParams);
   gui.add(params, 'lightAngle', -180, 180, 1).name('light angle').onChange(applyParams);
   gui.add(params, 'ambient', 0, 2, 0.05).onChange(applyParams);
   applyParams();

   window.addEventListener('resize', () => {
     camera.aspect = window.innerWidth / window.innerHeight;
     camera.updateProjectionMatrix();
     renderer.setSize(window.innerWidth, window.innerHeight);
   });

   renderer.setAnimationLoop(() => {
     knot.rotation.y += 0.005;
     effect.render(scene, camera);
   });
   ```

{: start="5"}
5. **같은 순서로 실험하고 기록합니다.** 한 번에 값 하나만 바꿉니다. 아래 표를 `notes/m0-toon-lab.md`에 두고 채웁니다. 값마다 같은 카메라 각도에서 스크린숏을 하나씩 남기면 M4·M5에서 비교 기준으로 씁니다.

   ```text
   | 실험 | 바꾼 값 | 관찰 | HoYo 룩에 가까운가 (이유) |
   | --- | --- | --- | --- |
   | 램프 단계 | 2 / 3 / 5 / 6 | | |
   | 외곽선 두께 | 0.002 / 0.004 / 0.008 / 0.015 | | |
   | 외곽선 끔 | outline off | | |
   | 빛 각도 | -120 / 0 / 40 / 120 | | |
   | 주변광 | 0.2 / 0.6 / 1.2 | | |
   ```

{: start="6"}
6. **관찰 포인트를 확인합니다.** 단계가 2일 때 그림자 경계는 가장 선명하지만, 공 모양 머리에서도 경계가 기하 노멀을 그대로 따라 움직입니다. 얼굴에 전용 그림자 맵이 필요한 이유가 여기서 보입니다. 주변광을 올리면 그림자 단계 전체가 들려 그림자 색이 흐려집니다. 그림자 색을 따로 정하는 램프 색(M3)이 필요한 이유입니다. 토러스 매듭이 자기 몸에 가려지는 곳에서 외곽선이 끊기거나 겹치는지도 봅니다. 이 현상은 M1의 노멀 문제와 M4의 외곽선 노멀로 이어집니다.

## 산출물과 완료 기준

산출물은 네 가지입니다. 공식 발표 정리 메모, 룩 분해표, `ref/` 레퍼런스 보드(내 사진·메모), 콘셉트 시트와 기준 장면(`concept.blend`)입니다. three.js 실험 기록은 콘셉트 시트 옆에 둡니다.

- [ ] **공식 발표 세 개 정리**: GDC 2021, Unite Seoul 2020, Unite Tokyo 2018의 요점을 공식/보도로 구분해 메모
- [ ] **룩 분해표**: 장치별 근거 라벨(공식·보도·커뮤니티) 표 작성
- [ ] **오리지널 캐릭터와 지역 콘셉트**: 캐릭터의 실루엣·색 팔레트·의상 레이어, 그 캐릭터가 사는 지역의 한 줄 세계관과 랜드마크 스케치

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 그 프로젝트는 여러 아트 디렉션을 한꺼번에 승인한 상태였습니다. 캐릭터는 셀 셰이딩 계열의 툰, 한 구간은 구아슈풍 회화, 다른 레벨은 평면 로우폴리였고, 실제로 돌아가는 게임 화면에는 세 가지 룩이 섞여 보였습니다. 원신이 캐릭터를 장면의 스타일 기준으로 삼는다는 보도처럼, 기준을 하나 정하고 나머지를 그 기준에 맞춰 판단했다면 막을 수 있던 문제입니다. M0의 콘셉트 시트에 "스타일 기준은 캐릭터"라는 한 줄을 적어 두는 이유입니다.

## 정리

- 호요버스의 렌더링 기술을 직접 설명한 공식 자료는 GDC 2021, Unite Seoul 2020, Unite Tokyo 2018 세 발표가 거의 전부이고, 세부는 보도와 커뮤니티 추정에 기댑니다.
- 패미통 보도에 따르면 원신은 캐릭터를 장면의 스타일 기준으로 삼고, 캐릭터와 장면을 별도 패스로 렌더링합니다.
- 룩 분해표는 장치마다 근거 라벨을 붙이고, 공식과 추정이 다른 깊이로 같은 것을 말하면 두 줄로 나눕니다.
- 레퍼런스는 원리만 뽑아 해체하고, 캐릭터와 지역은 내 레퍼런스로 새로 만듭니다.
- three.js의 `gradientMap`은 램프의 가장 단순한 형태이고, `OutlineEffect`는 화면상 두께가 거의 일정한 inverted hull 외곽선입니다.

### 다음 학습 (Next Learning)

- 다음: [M1 스타일라이즈드 캐릭터 모델링과 토폴로지](/2026/11/21/hoyo-style-m1-character-modeling-topology.html). 콘셉트 시트의 캐릭터를 툰 셰이딩에 견디는 메시로 만듭니다.
- 월드 트랙으로 바로 가려면 [M7 월드·레벨 디자인](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)에서 콘셉트 시트의 지역과 랜드마크를 그레이박스로 세웁니다.
- 이전·전체 지도: [HoYo-Style 3D Overview 커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 깊이 파고들 후속 시리즈(예정): [후속 세부 커리큘럼 제안](/2026/11/21/hoyo-style-3d-overview-curriculum.html#후속-세부-커리큘럼-제안)의 Toon-Shader-Lab-threejs, Level-Design-for-Exploration

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 문서**

- Haoyu Cai, ['Genshin Impact': Crafting an Anime Style Open World](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an), GDC 2021. [녹화](https://www.youtube.com/watch?v=-JFyAdI_rO8), [GDC 소개 글](https://gdconf.com/news/learn-about-making-genshin-impacts-open-world-gdc-2021)
- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020 (Unity Japan 일본어판). [녹화](https://www.youtube.com/watch?v=St1VqOctvnY)
- Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018. [녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)
- [Honkai: Star Rail Fan Creations Guide v1.0](https://www.hoyolab.com/article/17883171), HoYoLAB
- 원신 공식, [장가계 편](https://www.bilibili.com/video/BV1B54y117Wn)(Bilibili), [계림 편](https://www.hoyolab.com/article/96306)(HoYoLAB)
- 공식 YouTube: [운근 제작 비하인드](https://www.youtube.com/watch?v=thdCksamSog), [가명 제작 비하인드](https://www.youtube.com/watch?v=gu1Dc_9WyAg), [Luna IV 캐릭터 제작 비하인드](https://www.youtube.com/watch?v=PdVijhI9bK0), [레미엘 디자인 ZTALK](https://www.youtube.com/watch?v=ZDF7WGT6VZs), [드래곤스파인](https://www.youtube.com/watch?v=u8kzvjRDGOM), [노드크라이](https://www.youtube.com/watch?v=NbDXwuUWxhY), [페나코니](https://www.youtube.com/watch?v=5yw_ctOEnTE)

**[공식·보도] 발표·인터뷰 기사**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html)
- Siliconera, [GDC 2021 캐릭터 디자인 보도](https://www.siliconera.com/genshin-impact-gdc-2021-character-designs/), [운근 제작 비하인드 정리](https://www.siliconera.com/mihoyo-discusses-how-it-created-yun-jin-in-genshin-impact/)
- AUTOMATON, [ZZZ 캐릭터 제작 방식](https://automaton-media.com/en/news/zenless-zone-zeros-flashy-character-designs-are-a-result-of-the-dev-team-not-wanting-to-settle-on-just-one-character-creation-method-it-would-only-limit-our-ability-to-create-intere/), [원신 폰타인 개발진 인터뷰](https://automaton-media.com/articles/interviewsjp/20230927-266033/)
- Anime News Network, [스타레일 Chengnan An 인터뷰](https://animenewsnetwork.com/interview/2025-04-28/honkai-star-rail-lead-game-designer-chengnan-an-on-creating-an-immersive-world/.223853), Gaming Age, [Chengnan An 인터뷰](https://gaming-age.com/2025/04/a-chat-with-honkai-star-rails-lead-game-designer-chengnan-an/amp)
- Yahoo Gaming SEA, [레퍼런스의 해체와 재창조](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)

**[커뮤니티] 역분석 (추정)**

- [원신 캐릭터 셰이더 분석 재현](https://juejin.cn/post/7207631397094948920) (Juejin 재게시, 그림에 게임 텍스처 사용, 분석만 참고)
- Adrian Mendez, [원신 캐릭터 셰이더 분석](https://juejin.cn/post/7206577654933569596) (Juejin 재게시)
- techartnomad, [만화 얼굴 그림자 매핑 생성 렌더링 원리](https://techartnomad.tistory.com/124)
- Stylized Station, [원신 구름 그림자 관찰](https://threadreaderapp.com/thread/1659208008491208704.html)

**[비HoYo 공식] 도구 문서**

- three.js, [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [Toon Material with OutlineEffect 예제](https://threejs.org/examples/webgl_materials_toon.html), [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)
