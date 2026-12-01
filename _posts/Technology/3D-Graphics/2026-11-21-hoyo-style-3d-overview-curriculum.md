---
layout: post
title: "HoYo-Style 3D Overview Curriculum: 호요버스의 노하우로 배우는 Blender + three.js 스타일라이즈드 3D"
date: 2026-11-21
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, toon-shading, shader, game-dev, level-design, performance, hoyoverse, curriculum]
published: true
banner: wartable
excerpt: "원신·붕괴: 스타레일·젠레스 존 제로를 만든 호요버스가 공개한 발표·인터뷰와 커뮤니티의 역분석을 교재 삼아, Blender로 스타일라이즈드 캐릭터와 월드를 만들고 three.js 커스텀 셰이더로 웹에서 돌리는 15개 모듈의 오버뷰 커리큘럼입니다. 캐릭터와 월드를 같은 비중의 두 트랙으로 다루고, 모든 출처에서 공식과 커뮤니티 추정을 구분합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="HoYo풍 3D 커리큘럼의 지도. 맨 위 M0은 아트 디렉션과 파이프라인을 이해하는 모듈로, 공식 자료와 커뮤니티 추정을 나눠 읽는다. M0에서 두 트랙이 갈라진다. 왼쪽 캐릭터 트랙은 M1 모델링과 토폴로지, M2 리깅과 표정, M3 텍스처와 툰 맵, M4 Blender 툰 셰이딩, M5 three.js 툰 셰이딩, M6a 몸 동작, M6b 2차 움직임과 액션·상태 머신 순서이고, 대표 그림은 빛을 받는 일반적인 캐릭터 얼굴이다. 램프는 공식 근거, SDF 얼굴 그림자는 커뮤니티 추정으로 표시했다. 오른쪽 월드 트랙은 M7 레벨 디자인, M8 지형과 풍경, M9 식생, M10 소품과 건축, M11 하늘과 시간대 조명, M12 스트리밍과 LOD 순서이고, 대표 그림은 언덕 위 탑으로 이어지는 길이다. 지형 색조 함수는 공식 보도, 구름 그림자 노이즈는 커뮤니티 추정으로 표시했다. 두 트랙은 M13 캡스톤에서 합류해 오리지널 캐릭터가 걷는 작은 지역을 three.js 웹 장면과 측정 보고서로 완성한다. 맨 아래에는 M0부터 M13까지 M6a·M6b를 나눠 센 15칸 도장 줄이 이해, 캐릭터, 월드, 합치기로 묶여 있고, 완료는 산출물과 기록이 있다는 뜻이다. 범례: 실선 칩은 공식 근거(보도 포함), 점선 칩은 커뮤니티 추정." viewBox="0 0 320 660" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>HoYo풍 3D — 캐릭터 트랙과 월드 트랙이 캡스톤 한 장면으로 모이는 15개 모듈 지도</title>
  <defs>
    <marker id="hoyo-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="hoyo-hdr-face">
      <ellipse cx="26" cy="31" rx="15" ry="17"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">HoYo풍 3D — 두 트랙이 한 장면으로</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">Blender로 만들고 three.js로 돌린다</text>
  <!-- M0 -->
  <rect x="60" y="50" width="200" height="44" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <text x="160" y="68" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">M0 · 아트 디렉션과 파이프라인</text>
  <text x="160" y="85" text-anchor="middle" font-size="11" fill="currentColor">공식과 커뮤니티를 나눠 읽기</text>
  <g fill="none" stroke="currentColor" stroke-width="1.8">
    <polyline points="160,94 160,104 82,104 82,115" marker-end="url(#hoyo-hdr-arrow)"/>
    <polyline points="160,104 238,104 238,115" marker-end="url(#hoyo-hdr-arrow)"/>
  </g>
  <!-- track pills -->
  <rect x="12" y="118" width="140" height="24" rx="12" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.6"/>
  <text x="82" y="134" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">캐릭터 트랙 · M1–M6b</text>
  <rect x="168" y="118" width="140" height="24" rx="12" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.6"/>
  <text x="238" y="134" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">월드 트랙 · M7–M12</text>
  <!-- character motif: a generic stylized bust lit from the right -->
  <rect x="12" y="150" width="140" height="96" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <path d="M54,218 C56,209 66,206 76,206 C86,206 96,209 98,218 Z" fill="currentColor" fill-opacity="0.2" stroke="currentColor" stroke-width="1.6"/>
  <g transform="translate(76,183) scale(1.15) translate(-26,-31)">
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M22,12 Q17,31 22,50 L8,50 L8,12 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#hoyo-hdr-face)"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
    <path d="M15,20 Q26,13 37,20" fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-linecap="round"/>
    <g fill="none" stroke="currentColor" stroke-width="1.8"><ellipse cx="26" cy="31" rx="15" ry="17"/><path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z"/></g>
  </g>
  <line x1="119" y1="170" x2="100" y2="180" stroke="var(--accent-color)" stroke-width="1.6" stroke-dasharray="3 3"/>
  <circle cx="127" cy="166" r="7" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <rect x="18" y="222" width="60" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="48" y="236" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">램프</text>
  <rect x="86" y="222" width="60" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="116" y="236" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">SDF 얼굴</text>
  <!-- world motif: a path winding up to a hilltop tower -->
  <rect x="168" y="150" width="140" height="96" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <circle cx="188" cy="166" r="7" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2"/>
  <g fill="currentColor" fill-opacity="0.18"><ellipse cx="270" cy="164" rx="14" ry="5"/><ellipse cx="282" cy="160" rx="9" ry="5"/></g>
  <path d="M170,212 L204,182 L226,196 L262,170 L306,204 L306,218 L170,218 Z" fill="currentColor" fill-opacity="0.12"/>
  <path d="M206,218 Q252,184 304,218 Z" fill="currentColor" fill-opacity="0.26" stroke="currentColor" stroke-width="1.4"/>
  <circle cx="226" cy="205" r="5" fill="currentColor" fill-opacity="0.45"/>
  <path d="M178,218 Q204,214 214,207 T248,197" fill="none" stroke="currentColor" stroke-width="1.8" stroke-dasharray="3 2"/>
  <rect x="249" y="182" width="9" height="16" fill="currentColor" fill-opacity="0.6"/>
  <path d="M246,183 L253.5,172 L261,183 Z" fill="var(--accent-color)"/>
  <rect x="172" y="222" width="62" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="203" y="236" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">지형 색조</text>
  <rect x="240" y="222" width="64" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="272" y="236" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">구름 그림자</text>
  <!-- rails behind module rows -->
  <g stroke="currentColor" stroke-width="2">
    <line x1="32" y1="246" x2="32" y2="454"/>
    <line x1="188" y1="246" x2="188" y2="454"/>
  </g>
  <!-- character rows -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2">
    <rect x="12" y="256" width="140" height="28" rx="3"/>
    <rect x="12" y="290" width="140" height="28" rx="3"/>
    <rect x="12" y="324" width="140" height="28" rx="3"/>
    <rect x="12" y="358" width="140" height="28" rx="3"/>
    <rect x="12" y="392" width="140" height="28" rx="3"/>
    <rect x="12" y="426" width="140" height="28" rx="3"/>
    <rect x="168" y="256" width="140" height="28" rx="3"/>
    <rect x="168" y="290" width="140" height="28" rx="3"/>
    <rect x="168" y="324" width="140" height="28" rx="3"/>
    <rect x="168" y="358" width="140" height="28" rx="3"/>
    <rect x="168" y="392" width="140" height="28" rx="3"/>
    <rect x="168" y="426" width="140" height="28" rx="3"/>
  </g>
  <g fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2">
    <rect x="17" y="260" width="30" height="20" rx="2"/>
    <rect x="17" y="294" width="30" height="20" rx="2"/>
    <rect x="17" y="328" width="30" height="20" rx="2"/>
    <rect x="17" y="362" width="30" height="20" rx="2"/>
    <rect x="17" y="396" width="30" height="20" rx="2"/>
    <rect x="17" y="430" width="30" height="20" rx="2"/>
    <rect x="173" y="260" width="30" height="20" rx="2"/>
    <rect x="173" y="294" width="30" height="20" rx="2"/>
    <rect x="173" y="328" width="30" height="20" rx="2"/>
    <rect x="173" y="362" width="30" height="20" rx="2"/>
    <rect x="173" y="396" width="30" height="20" rx="2"/>
    <rect x="173" y="430" width="30" height="20" rx="2"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="32" y="274">M1</text>
    <text x="32" y="308">M2</text>
    <text x="32" y="342">M3</text>
    <text x="32" y="376">M4</text>
    <text x="32" y="410">M5</text>
    <text x="32" y="444" font-size="9">M6a·b</text>
    <text x="188" y="274">M7</text>
    <text x="188" y="308">M8</text>
    <text x="188" y="342">M9</text>
    <text x="188" y="376">M10</text>
    <text x="188" y="410">M11</text>
    <text x="188" y="444">M12</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="54" y="274">모델링·토폴로지</text>
    <text x="54" y="308">리깅·표정</text>
    <text x="54" y="342">텍스처·툰 맵</text>
    <text x="54" y="376">셰이딩·Blender</text>
    <text x="54" y="410">셰이딩·three.js</text>
    <text x="54" y="444">몸 동작·2차·성능</text>
    <text x="210" y="274">레벨 디자인</text>
    <text x="210" y="308">지형과 풍경</text>
    <text x="210" y="342">식생</text>
    <text x="210" y="376">소품과 건축</text>
    <text x="210" y="410">하늘·시간대</text>
    <text x="210" y="444">스트리밍·LOD</text>
  </g>
  <!-- merge into the capstone -->
  <g fill="none" stroke="currentColor" stroke-width="1.8">
    <polyline points="82,454 82,470 238,470 238,454"/>
    <line x1="160" y1="470" x2="160" y2="486" marker-end="url(#hoyo-hdr-arrow)"/>
  </g>
  <rect x="36" y="488" width="248" height="62" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.2"/>
  <g fill="currentColor" fill-opacity="0.55">
    <circle cx="56" cy="507" r="5"/>
    <path d="M49,528 Q50,515 56,514 Q62,515 63,528 Z"/>
  </g>
  <path d="M254,528 Q264,512 276,528 Z" fill="currentColor" fill-opacity="0.3"/>
  <rect x="262" y="507" width="5" height="12" fill="currentColor" fill-opacity="0.6"/>
  <path d="M260,508 L264.5,501 L269,508 Z" fill="var(--accent-color)"/>
  <text x="160" y="508" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">M13 · 캡스톤</text>
  <text x="160" y="525" text-anchor="middle" font-size="11" fill="currentColor">오리지널 캐릭터가 걷는 작은 지역</text>
  <text x="160" y="541" text-anchor="middle" font-size="11" fill="var(--text-light)">three.js 웹 장면 + 측정 보고서</text>
  <!-- 15-stamp row -->
  <text x="12" y="576" font-size="11" font-weight="700" fill="currentColor">도장 15칸 · M0–M13</text>
  <text x="308" y="576" text-anchor="end" font-size="11" fill="var(--text-light)">완료 = 산출물 + 기록</text>
  <g stroke-width="1.8" fill="var(--bg-light)">
    <rect x="12" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="35" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="54" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="73" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="92" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="111" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="130" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="149" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="172" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="191" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="210" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="229" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="248" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="267" y="584" width="17" height="18" rx="2" stroke="currentColor"/>
    <rect x="291" y="584" width="17" height="18" rx="2" stroke="var(--accent-color)"/>
  </g>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="20.5" y="597">0</text>
    <text x="43.5" y="597">1</text>
    <text x="62.5" y="597">2</text>
    <text x="81.5" y="597">3</text>
    <text x="100.5" y="597">4</text>
    <text x="119.5" y="597">5</text>
    <text x="138.5" y="597">6a</text>
    <text x="157.5" y="597">6b</text>
    <text x="180.5" y="597">7</text>
    <text x="199.5" y="597">8</text>
    <text x="218.5" y="597">9</text>
    <text x="237.5" y="597">10</text>
    <text x="256.5" y="597">11</text>
    <text x="275.5" y="597">12</text>
    <text x="299.5" y="597">13</text>
  </g>
  <g fill="none" stroke-width="1.6">
    <polyline points="12,606 12,610 29,610 29,606" stroke="currentColor"/>
    <polyline points="35,606 35,610 166,610 166,606" stroke="currentColor"/>
    <polyline points="172,606 172,610 284,610 284,606" stroke="currentColor"/>
    <polyline points="291,606 291,610 308,610 308,606" stroke="var(--accent-color)"/>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="20.5" y="624">이해</text>
    <text x="100.5" y="624">캐릭터</text>
    <text x="228" y="624">월드</text>
    <text x="299.5" y="624">합치기</text>
  </g>
  <!-- legend: source labels -->
  <rect x="12" y="636" width="24" height="12" rx="2" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="42" y="646" font-size="11" fill="currentColor">공식 근거 (보도 포함)</text>
  <rect x="168" y="636" width="24" height="12" rx="2" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="198" y="646" font-size="11" fill="currentColor">커뮤니티 추정</text>
</svg>
<figcaption>M0에서 갈라진 캐릭터 트랙(M1~M6b)과 월드 트랙(M7~M12)이 M13 캡스톤 한 장면으로 모인다. 실선 칩은 공식 근거, 점선 칩은 커뮤니티 추정이다.</figcaption>
</figure>

## 소개

원신(Genshin Impact)을 처음 켰을 때 놀라운 점은 **애니메이션 같은 얼굴이 오픈 월드의 햇빛 아래서도 무너지지 않는다**는 것입니다. 해가 기울어도 코 밑에 지저분한 그림자가 생기지 않고, 외곽선은 일정한 두께를 지키며, 머리카락에는 그림으로 그린 듯한 하이라이트가 얹힙니다. 그 뒤로 붕괴: 스타레일(Honkai: Star Rail)과 젠레스 존 제로(Zenless Zone Zero, 이하 ZZZ)가 같은 계열의 룩을 각자 다른 방향으로 밀고 나갔습니다.

이 시리즈는 그 룩을 **교재**로 씁니다. 목표는 호요버스 게임을 복제하는 것이 아니라, 그들이 공개적으로 설명한 원리와 커뮤니티가 공개적으로 분석한 기법을 따라가며 **내 캐릭터와 내 월드**를 Blender로 만들고 three.js로 웹에서 돌리는 것입니다.

> **이 시리즈가 답하려는 질문:** 애니메이션풍 캐릭터와 그가 걷는 월드가 실시간 3D에서 "한 장의 그림처럼" 보이게 만드는 장치들(캐릭터의 램프·얼굴 그림자·외곽선·머리카락 하이라이트, 월드의 길과 랜드마크·지형·식생·건축·하늘과 시간대, 그리고 후처리)을 **내 Blender 파일과 내 셰이더 코드를 가리키며** 설명할 수 있는가?

원신이 사랑받는 이유의 절반은 캐릭터지만, 나머지 절반은 **걸어 보고 싶은 월드**입니다. 멀리 보이는 봉우리로 걷게 만드는 지형, 캐릭터와 같은 붓으로 칠한 풀과 나무, 시간에 따라 색이 바뀌는 하늘이 그 월드를 만듭니다. 그래서 이 커리큘럼은 **캐릭터 트랙(M1~M6b)과 월드 트랙(M7~M12)을 같은 비중으로** 나누고, 캡스톤(M13)에서 둘을 한 장면으로 합칩니다.

이 포스트는 **오버뷰 커리큘럼**입니다. 전체 지도를 15개 모듈로 그리고, 모듈마다 목표·학습 성과·실습 산출물·예상 소요를 정합니다. 깊이 파고들 주제는 맨 아래 [후속 세부 커리큘럼 제안](#후속-세부-커리큘럼-제안)에서 별도 시리즈로 나눕니다.

## 출처를 읽는 법: 공식과 커뮤니티

호요버스는 셰이더 소스나 제작 문서를 공개하지 않습니다. 이 커리큘럼이 기대는 자료는 성격이 다른 네 종류이고, 본문에서는 각 링크 앞에 라벨을 붙여 구분합니다.

| 라벨 | 뜻 | 예 |
| --- | --- | --- |
| **[공식]** | 호요버스·miHoYo가 직접 올렸거나, 그 직원의 발표를 학회·Unity가 공개한 자료 | GDC Vault 초록, Unite 발표 슬라이드, 공식 YouTube 채널 영상 |
| **[공식·보도]** | 공식 발표나 인터뷰를 언론이 정리한 기사. 1차 자료가 아니므로 세부 수치는 원문과 다를 수 있음 | 패미통의 GDC 2021 발표 리포트 |
| **[커뮤니티]** | 팬·개발자가 화면과 데이터를 보고 **추정**한 역분석. 맞을 수도, 틀릴 수도 있음 | Zhihu 계열 셰이더 분석 글, Blender용 팬 셰이더 |
| **[비HoYo 공식]** | 호요버스와 무관한 도구·표준의 공식 문서. 기법을 합법적으로 구현하는 근거 | three.js 문서, Blender Studio 블로그, VRM MToon 명세 |

공식 자료를 조사하며 확인한 사실 하나를 먼저 밝혀 둡니다. **공식 게임 채널의 개발 비하인드 영상은 캐릭터 콘셉트·지역 디자인·연출·음악을 다루고, 셰이더나 리깅 같은 기술은 다루지 않습니다.** 렌더링 기술을 직접 설명한 공식 자료는 사실상 세 개의 발표입니다.

1. [공식] Haoyu Cai, ['Genshin Impact': Crafting an Anime Style Open World](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an) (GDC 2021). [YouTube 녹화](https://www.youtube.com/watch?v=-JFyAdI_rO8), [공식·보도] [패미통 리포트](https://www.famitsu.com/news/202107/23228135.html)
2. [공식] Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi) (Unite Seoul 2020, Unity Japan 일본어 더빙판 슬라이드). [YouTube 녹화](https://www.youtube.com/watch?v=St1VqOctvnY)
3. [공식] Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd) (Unite Tokyo 2018, 붕괴3rd). [YouTube 녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)

**스타레일과 ZZZ의 렌더링을 다룬 공식 기술 발표는 찾지 못했습니다.** 두 게임에 대해서는 인터뷰 기사와 공식 영상을 룩 레퍼런스로만 쓰고, 셰이더 구조는 커뮤니티 분석에 기댑니다. 본문에서 "원신은 이렇게 한다"고 단정하는 문장이 공식 근거 없이 나오면, 그것은 이 커리큘럼의 실수입니다.

## 저작권과 라이선스: 하지 않을 것

이 시리즈는 게임 에셋을 **추출(rip)하거나 재배포하지 않고, 추출된 모델로 실습하지도 않습니다.** 근거는 호요버스가 공개한 문서입니다.

- [공식] [Honkai: Star Rail Fan Creations Guide v1.0](https://www.hoyolab.com/article/17883171)은 모델을 포함한 콘텐츠의 권리가 호요버스에 있다고 밝히고, 원화·모델·CG 같은 공식 소재를 **추출하거나 복사해 판매하는 행위**에 대응하겠다고 적습니다. 팬 창작물은 "독창적인(original) 팬 콘텐츠"여야 한다고도 요구합니다.
- [공식] [원신 법률 FAQ(常見法律問題)](https://www.hoyolab.com/article/143098)는 비상업적 개인 이용을 금지하지 않지만 그것이 라이선스는 아니라고 밝히고, 게임 콘텐츠를 단일 소재로 쪼개 수익을 내는 일과 유출 콘텐츠 이용을 금지합니다.
- [공식·보도] 호요버스가 배포한 공식 MMD 모델은 개조는 허용하지만 **재배포와 상업적 이용을 금지**한다고 보도되었습니다. 원신은 [Game*Spark](https://www.gamespark.jp/article/2020/10/08/102819.html), ZZZ는 [80.lv](https://80.lv/articles/grab-official-zenless-zone-zero-mmd-models-for-free)가 정리했고, ZZZ 쪽은 부품을 떼어 다른 모델에 쓰는 것도 금지합니다. 약관 원문은 1차 자료로 확인하지 못했으니, 내려받을 때 동봉된 약관을 직접 읽어야 합니다.

**커뮤니티 도구를 고를 때 주의할 점.** 유명한 Blender·Unity용 HoYo 셰이더 상당수는 README에서 스스로 **"추출한(datamined) 에셋용"**이라고 밝힙니다. [Festivity의 Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), [Blender-StellarToon](https://github.com/festivities/Blender-StellarToon), [HoyoToon-Blender](https://github.com/Hoyotoon/HoyoToon-Blender), [StarRailNPRShader](https://github.com/stalomeow/StarRailNPRShader), ZZZ 추출 FBX를 변환하는 [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader)가 그렇습니다. 이 커리큘럼은 이 저장소들을 **기법을 설명하는 문서로만** 인용하고, 시작 키트로 쓰지 않습니다. 게임 클라이언트에 ReShade를 주입하는 HoYoShade는 계정 정지 위험을 스스로 경고하므로 다루지 않습니다.

대신 합법적인 대안으로 실습합니다([비HoYo 공식]). three.js의 [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)과 [OutlineEffect](https://threejs.org/examples/webgl_materials_toon.html), 공개 표준인 [VRM MToon 1.0](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0)과 그 three.js 구현 [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)(MIT), 그리고 **내가 직접 그린 램프·라이트맵·얼굴 그림자 맵**입니다.

## 학습 목표

이 커리큘럼을 마치면 다음을 할 수 있어야 합니다.

1. 호요버스가 공개한 아트 디렉션과 렌더링 원리를 **공식 근거와 커뮤니티 추정으로 나눠** 설명한다.
2. Blender에서 애니메이션풍 캐릭터를 **변형에 견디는 토폴로지**로 모델링하고, 뼈대·스킨 웨이트·셰이프 키로 몸과 표정을 움직인다.
3. 램프 텍스처, 채널을 나눠 담은 라이트맵, SDF 얼굴 그림자 맵을 **직접 저작**한다.
4. 같은 툰 룩을 Blender(EEVEE)와 three.js(커스텀 셰이더)에서 각각 구현하고, 외곽선 방식을 골라 그 이유를 설명한다.
5. 플레이어가 지도 없이도 길을 찾는 작은 지역을 **레벨 디자인부터** 설계한다. 길·랜드마크·시야를 먼저 정하고, 그 위에 지형·식생·소품과 건축을 얹는다.
6. 지형·풀·나무·물·건물을 캐릭터와 **같은 그림**으로 칠하고, 하늘·대기·시간대 조명과 후처리로 장면의 분위기를 정한다.
7. 월드를 구간으로 나눠 불러오고 해제하며, LOD·인스턴싱·텍스처 압축으로 모바일 브라우저의 예산 안에 넣는다.
8. 작은 오리지널 캐릭터와 지역을 three.js에서 **측정한 성능 수치와 함께** 완성한다.

## 선수 지식과 도구

> **선수 지식:** Blender 기본 조작(오브젝트·편집 모드, 모디파이어 개념), JavaScript 또는 TypeScript, three.js 입문(장면·카메라·메시·조명), 벡터 내적이 "두 방향이 얼마나 같은 쪽을 보는가"라는 감각. GLSL은 M5에서 처음부터 다룹니다.

| 도구 | 용도 | 메모 |
| --- | --- | --- |
| Blender (최신 안정판) | 모델링·리깅·텍스처·EEVEE 툰 셰이딩·glTF 내보내기 | HoYo풍 팬 셰이더 다수는 Blender 포크인 [커뮤니티] [Goo Engine](https://github.com/dillongoostudios/goo-engine)을 요구합니다. 이 커리큘럼은 기본 Blender로 진행합니다 |
| three.js | 웹 런타임, 커스텀 셰이더 | `MToonNodeMaterial`로 WebGPU 경로를 쓰려면 three.js r167 이상이 필요합니다([비HoYo 공식] [three-vrm](https://github.com/pixiv/three-vrm)) |
| Vite + TypeScript | three.js 프로젝트 구성 | 어떤 번들러여도 무방합니다 |
| 이미지 편집기 | 램프·라이트맵·얼굴 마스크 그리기 | Krita, Photoshop 등 |
| Python | SDF 굽기 스크립트, Blender 자동화 | `scipy.ndimage.distance_transform_edt`로 SDF를 만들 수 있습니다([커뮤니티] [cronrpc](https://cronrpc.github.io/en/posts/signed-distance-field)) |

## 커리큘럼 흐름

15개 모듈은 **이해 → 캐릭터 트랙 → 월드 트랙 → 합치기** 순서로 나뉩니다. 두 트랙은 서로 기다리지 않으므로 병행할 수 있지만, 처음이라면 캐릭터 트랙을 먼저 끝내는 편이 좋습니다. 월드를 칠할 때 "캐릭터와 같은 그림인가"를 판단할 기준이 캐릭터이기 때문입니다. 원신도 캐릭터를 장면의 스타일 기준으로 삼는다고 보도되었습니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)).

```mermaid
flowchart TD
    Start([시작]) --> M0["M0<br/>HoYo 아트 디렉션과 파이프라인"]

    subgraph CHAR["캐릭터 트랙"]
        M1["M1<br/>모델링과 토폴로지"]
        M2["M2<br/>리깅과 표정"]
        M3["M3<br/>텍스처와 툰 머티리얼 맵"]
        M4["M4<br/>툰 셰이딩·외곽선 in Blender"]
        M5["M5<br/>툰 셰이딩·외곽선 in three.js"]
        M6a["M6a<br/>몸 동작: 키 포즈·타이밍·이동 루프"]
        M6b["M6b<br/>2차 움직임·액션·상태 머신"]
        M1 --> M2 --> M3 --> M4 --> M5 --> M6a --> M6b
    end

    subgraph WORLD["월드 트랙"]
        M7["M7<br/>레벨 디자인·레이아웃·랜드마크"]
        M8["M8<br/>지형과 풍경"]
        M9["M9<br/>식생"]
        M10["M10<br/>소품과 건축"]
        M11["M11<br/>하늘·대기·시간대 조명"]
        M12["M12<br/>스트리밍·LOD·웹 성능"]
        M7 --> M8 --> M9 --> M10 --> M11 --> M12
    end

    M0 --> M1
    M0 --> M7
    M6b --> M13["M13<br/>캡스톤: 캐릭터 + 지역"]
    M12 --> M13
    M13 --> Done([질문에 답하기 → 후속 커리큘럼])
```

## 모듈 한눈에

예상 소요는 선수 지식을 갖춘 사람이 실습까지 끝내는 데 드는 시간을 **어림한 값**입니다. 측정치가 아니므로 각 모듈을 마칠 때 실제 시간을 기록해 다음 계획에 씁니다.

| 트랙 | 모듈 | 핵심 질문 | Blender 산출물 | three.js 산출물 | 예상 소요 |
| --- | --- | --- | --- | --- | --- |
| 이해 | M0 아트 디렉션·파이프라인 | 무엇이 "HoYo 룩"을 만드는가 | 레퍼런스 보드와 룩 분해표 | 공식 툰 예제 실행 기록 | 6시간 |
| 캐릭터 | M1 모델링·토폴로지 | 어떤 메시가 툰 셰이딩과 변형에 견디는가 | 오리지널 캐릭터 베이스 메시 | glTF 로드와 와이어프레임 확인 | 30시간 |
| 캐릭터 | M2 리깅·표정 | 몸과 얼굴을 무엇으로 움직이는가 | 뼈대·웨이트·표정 셰이프 키·눈 깜빡임·표정 전환 클립 | 스킨·모프 타깃 재생 | 24시간 |
| 캐릭터 | M3 텍스처와 툰 머티리얼 맵 | 그림자 색과 위치를 어디에 담는가 | 베이스 컬러·라이트맵·램프·SDF 얼굴 맵 | 맵 로드와 채널 디버그 뷰 | 20시간 |
| 캐릭터 | M4 툰 셰이딩·외곽선 (Blender) | 노드로 룩을 어떻게 조립하는가 | EEVEE 툰 머티리얼·외곽선 | (없음, 비교 기준 렌더) | 16시간 |
| 캐릭터 | M5 툰 셰이딩·외곽선 (three.js) | 같은 룩을 셰이더 코드로 어떻게 쓰는가 | (없음) | 커스텀 `ShaderMaterial`·외곽선 | 24시간 |
| 캐릭터 | M6a 몸 동작: 키 포즈·타이밍·이동 루프 | 걷고 멈추는 몸을 어떻게 설득력 있게 움직이는가 | 손키 Idle·Walk·Run 클립 | 애니메이션 믹서 재생·발 미끄러짐 검사 | 10시간 |
| 캐릭터 | M6b 2차 움직임·액션·상태 머신 | 머리카락과 공격 동작을 얼마나 부드럽게, 몇 명까지 | 공격 클립·캐릭터 LOD | spring bone·상태 머신·캐릭터 비용 측정 | 10시간 |
| 월드 | M7 레벨 디자인·레이아웃·랜드마크 | 지도 없이 길을 찾게 하려면 | 그레이박스 지역·동선도 | 그레이박스 걷기·시야 검사 | 20시간 |
| 월드 | M8 지형과 풍경 | 땅의 형태와 색을 어떻게 나누는가 | 지형 메시·절벽·바위 모듈 | 지형 셰이더(레이어·색조)·툰 물 | 18시간 |
| 월드 | M9 식생 | 수천 포기 풀과 나무를 같은 그림으로 | 풀·나무·꽃 에셋 | 인스턴싱 식생·바람 | 18시간 |
| 월드 | M10 소품과 건축 | 건물과 소품이 세계관을 말하게 하려면 | 모듈식 건축 키트·소품 세트 | 키트 배치와 재질 공유 | 20시간 |
| 월드 | M11 하늘·대기·시간대 조명 | 같은 장소가 시간마다 다르게 보이려면 | 시간대 4종 라이팅 렌더 | 하늘·안개·시간대 시스템·후처리 | 18시간 |
| 월드 | M12 스트리밍·LOD·웹 성능 | 넓은 월드를 휴대폰에 어떻게 넣는가 | 월드 LOD·청크 분할 | 구간 로딩·해제, 성능 측정표 | 18시간 |
| 합치기 | M13 캡스톤 | 처음부터 끝까지 한 번에 | 완성 캐릭터와 지역 에셋 | 배포된 웹 장면과 측정 보고서 | 40시간 |

합계는 약 **292시간**(어림)입니다. 캐릭터 트랙(M1~M6b) 134시간, 월드 트랙(M7~M12) 112시간으로 잡았습니다. 월드 트랙이 짧은 것은 캐릭터 트랙에서 만든 셰이딩 원리를 다시 쓰기 때문입니다.

### 캐릭터 보강 연구: 일러스트에서 모델로

[일러스트의 인상을 지키며 캐릭터를 3D로 옮기는 법](/2026/12/01/hoyo-style-illustration-to-character-model.html)은 M0의 콘셉트와 M1의 메시 제작 사이를 보강합니다. 몸·의상·얼굴과 표정·모발의 디테일을 기하·텍스처·셰이딩에 배분하는 원칙을 연구하고, 사용자 제공 네 방향 인체 시트의 Blender 모델링 계획으로 마무리합니다. 모발이 없는 원본의 재현과 모발·표정의 추가 설계를 구분합니다.

이 글은 **보강 읽기와 실행 계획**이지 실습 완료 보고가 아닙니다. 필수 모듈 15개·체크 항목 45개·예상 소요 합계는 유지하며, 실제 모델·비교판·웹 검증 기록이 생기기 전에는 완료 체크를 하지 않습니다.


## 진행 현황

> 각 모듈에는 개념과 실습을 담은 강의 포스트가 있습니다(모듈 제목 아래 링크). 체크박스는 강의 포스트가 아니라 **내가 실습을 끝낸 기록**을 위한 것입니다. 모듈을 마칠 때마다 체크박스를 채우고, 내 실습 기록이나 후속 커리큘럼으로 링크를 겁니다. 여기서 "완료"는 **산출물 파일이 있고, 결과를 기록한 것**을 뜻합니다.

- 현재 완료한 항목: **0개**
- 전체 항목: **45개**
- 진행률: **0%**

## M0: HoYo 아트 디렉션과 파이프라인 개관

> **강의 포스트:** [M0 실습 포스트](/2026/11/21/hoyo-style-m0-art-direction-pipeline.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 따라 할 대상을 정확히 봅니다. "애니메이션 같다"는 인상을 구체적인 장치로 쪼개고, 그 장치마다 공식 근거가 있는지 커뮤니티 추정인지 표시합니다.

**공식에서 배울 것.**

- 원신은 사실적인 오픈 월드와 다른 "비사실적 애니메이션풍 오픈 월드"를 목표로 했고, 발표는 그 선택의 이유와 아트 원칙, 캐릭터·무대 디자인, 파이프라인을 다룹니다([공식] [GDC Vault 초록](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an)).
- 같은 발표의 리포트에 따르면 **캐릭터가 장면의 스타일 기준**이고 NPR 파이프라인으로 만들어지며, 캐릭터와 장면은 별도 패스로 렌더링됩니다. 캐릭터 제작은 세계관 확인 → 캐릭터가 사는 곳 결정 → 콘셉트 → 3D 모델 다듬기 → 모션·게임플레이 통합 순서로 소개되었습니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 캐릭터 하나는 여러 팀을 거치며 "한 사람이 만드는 캐릭터는 없다"는 발언도 보도되었습니다([공식·보도] [Siliconera](https://www.siliconera.com/genshin-impact-gdc-2021-character-designs/)).
- 콘솔판 발표는 원신이 PC·콘솔용과 모바일용 **두 개의 커스텀 파이프라인**을 쓰고, 전체 룩을 "PBR 기반 스타일라이즈드 렌더링"으로 설명합니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)). 슬라이드는 전체 룩을 이렇게 부를 뿐이고, 캐릭터는 셀 셰이딩·월드는 PBR에 가까운 셰이딩이라는 구분은 이 발표와 GDC 리포트를 함께 읽은 **이 커리큘럼의 해석**입니다.
- ZZZ 제작진은 캐릭터 제작 방법을 하나로 정하지 않는다고 말합니다. 하나로 정하면 흥미로운 디자인을 만들 여지가 줄어든다는 이유입니다([공식·보도] [AUTOMATON](https://automaton-media.com/en/news/zenless-zone-zeros-flashy-character-designs-are-a-result-of-the-dev-team-not-wanting-to-settle-on-just-one-character-creation-method-it-would-only-limit-our-ability-to-create-intere/)).
- 캐릭터 콘셉트가 어떻게 문화적 레퍼런스에서 출발하는지는 공식 비하인드 영상이 보여 줍니다. 경극에서 출발한 [운근(Yun Jin)](https://www.youtube.com/watch?v=thdCksamSog), 사자춤에서 출발한 [가명(Gaming)](https://www.youtube.com/watch?v=gu1Dc_9WyAg), 최근의 [Luna IV 캐릭터 제작 비하인드](https://www.youtube.com/watch?v=PdVijhI9bK0)가 있습니다(모두 [공식] 원신 채널). ZZZ는 [레미엘 디자인 ZTALK](https://www.youtube.com/watch?v=ZDF7WGT6VZs)가 캐릭터 한 명의 디자인 과정을 다룹니다([공식]).
- 월드 쪽 출발점은 지역 비하인드 영상입니다. [드래곤스파인](https://www.youtube.com/watch?v=u8kzvjRDGOM)은 이전 지역과 대비되는 지형과 기후가 환경 디자인의 새 과제였다고 설명하고, [노드크라이](https://www.youtube.com/watch?v=NbDXwuUWxhY)는 지역 디자인의 현실 원형을 다루며, 스타레일의 [페나코니](https://www.youtube.com/watch?v=5yw_ctOEnTE)와 [앰포리어스](https://www.youtube.com/watch?v=vIgW7F7R878)는 제작진이 세계를 만든 과정을 소개합니다(모두 [공식]). 영상 설명은 기법이 아니라 디자인 의도를 다루므로, 기법은 M7~M12에서 다른 자료로 보충합니다.

**커뮤니티가 정리한 생태계.** Blender용 HoYo풍 셰이더와 캐릭터 설정 도구의 지도는 [michael-gh1의 애드온 저장소](https://github.com/michael-gh1/Addons-And-Tools-For-Blender-miHoYo-Shaders)가 잘 보여 줍니다([커뮤니티]). 앞서 말했듯 이 생태계는 추출된 모델을 전제로 하므로 구조만 참고합니다.

**학습 성과.** HoYo 룩을 이루는 캐릭터 장치(램프 셰이딩, 얼굴 그림자, 외곽선, 머리카락 하이라이트, 림 라이트)와 월드 장치(랜드마크와 길 안내, 레이어와 색조로 칠한 지형, 덩어리 식생, 세계관에서 나온 건축, 시간대 하늘과 조명, 후처리)를 나열하고, 각 장치의 근거가 공식인지 커뮤니티 추정인지 표로 말할 수 있다.

**실습 산출물.**

- Blender: 공식 트레일러·캐릭터 데모(예: [공식] [라이덴 쇼군 캐릭터 실연](https://www.youtube.com/watch?v=mvrW4aKwAXw), [엘렌 캐릭터 실연](https://www.youtube.com/watch?v=iOW8XhUce38))의 스크린샷이 아니라 **내 메모로 만든** 룩 분해표와, 만들 오리지널 캐릭터 한 명과 그가 사는 작은 지역의 콘셉트 시트.
- three.js: [비HoYo 공식] three.js 예제 [Toon Material with OutlineEffect](https://threejs.org/examples/webgl_materials_toon.html)를 로컬에서 실행하고, 램프 단계 수와 외곽선 두께를 바꿔 본 기록.

**예상 소요.** 6시간.

- [ ] **공식 발표 세 개 정리**: GDC 2021, Unite Seoul 2020, Unite Tokyo 2018의 요점을 공식/보도로 구분해 메모
- [ ] **룩 분해표**: 장치별 근거 라벨(공식·보도·커뮤니티) 표 작성
- [ ] **오리지널 캐릭터와 지역 콘셉트**: 캐릭터의 실루엣·색 팔레트·의상 레이어, 그 캐릭터가 사는 지역의 한 줄 세계관과 랜드마크 스케치

## M1: Blender 스타일라이즈드 캐릭터 모델링과 토폴로지

> **강의 포스트:** [M1 실습 포스트](/2026/11/21/hoyo-style-m1-character-modeling-topology.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 툰 셰이딩은 메시의 노멀을 그대로 드러냅니다. 사실적인 렌더링이라면 묻힐 작은 굴곡이 셀 셰이딩에서는 얼룩진 그림자로 튀어나옵니다. 그래서 이 모듈은 **그림자가 깨끗하게 떨어지는 형태**와 **관절에서 무너지지 않는 엣지 흐름**을 함께 만듭니다.

**공식에서 배울 것.** 원신 발표는 캐릭터 파이프라인에서 3D 모델 다듬기 단계가 콘셉트 뒤에 오고, 모션·게임플레이와 통합된다고 소개합니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 토폴로지 규칙 자체를 설명한 공식 자료는 찾지 못했습니다.

**커뮤니티와 비HoYo 자료에서 배울 것.**

- 툰 셰이딩에서는 실제 기하 노멀 대신 **단순화한 노멀**로 셰이딩하는 방법이 있습니다. Blender Studio는 실루엣에서 만든 단순 노멀로 툰 셰이딩을 한 사례를 공개했습니다([비HoYo 공식] [Blender Studio, Cartoon Character Shading with Geometry Nodes](https://studio.blender.org/blog/cartoon-character-shading-with-geometry-nodes)). 얼굴에서는 이 생각이 M3의 SDF 얼굴 맵으로 이어집니다.
- 외곽선용 노멀을 따로 만들어 정점 색이나 탄젠트에 저장하는 기법은 메시를 만들 때부터 염두에 둬야 합니다. Arc System Works는 외곽선 전용 노멀을 탄젠트 슬롯에 저장하는데, 스키닝을 따라가기가 정점 색보다 낫다는 이유입니다([비HoYo 공식] [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)).

**학습 성과.** 얼굴·몸·손의 엣지 루프가 어디를 지나야 하는지 설명하고, 셰이딩이 얼룩지는 메시와 깨끗한 메시를 툰 머티리얼 하나로 비교해 보여 줄 수 있다. 실시간용으로 감당할 삼각형 수를 정하고 그 근거를 적는다.

**실습 산출물.**

- Blender: M0에서 정한 오리지널 캐릭터의 베이스 메시(머리·몸·손·기본 의상 분리). 쿼드 위주, 관절에 루프 3개 이상, 대칭. 얼굴은 눈·입 주변 루프를 표정 셰이프 키에 맞춰 배치.
- three.js: glTF로 내보낸 메시를 불러와 `MeshToonMaterial` 하나로 셰이딩하고, 와이어프레임과 노멀 디버그 뷰를 켜서 얼룩진 곳을 찾는 페이지.

**예상 소요.** 30시간.

- [ ] **머리와 얼굴 토폴로지**: 눈·입 루프, 코와 턱의 단순화된 면
- [ ] **몸과 손 토폴로지**: 관절 루프, 의상 레이어 분리
- [ ] **셰이딩 검사**: 단일 툰 머티리얼로 얼룩 찾기, 삼각형 수 기록

## M2: 리깅과 표정 기초

> **강의 포스트:** [M2 실습 포스트](/2026/11/21/hoyo-style-m2-rigging-facial-expression.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 캐릭터가 움직이게 만듭니다. 몸은 **뼈대와 스킨 웨이트**로, 얼굴은 **셰이프 키(블렌드 셰이프)**로 움직이는 것이 실시간 게임과 glTF가 공통으로 기대하는 방식입니다. three.js에서는 이것이 각각 `SkinnedMesh`와 모프 타깃이 됩니다.

**공식에서 배울 것.**

- 붕괴3rd 발표는 **표정을 블렌드 셰이프로** 만들고, 관절 각도에 따라 블렌드 셰이프를 보간하는 "Character Joint Fix"를 소개합니다. 얼굴의 확산 그림자를 줄이는 "Facial shading tweak"도 함께 다룹니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)).
- ZZZ 제작진 인터뷰에 따르면 시네마틱용 리그는 게임 내 리그를 바탕으로 다시 만들었고, 얼굴에만 수십 개의 보조 컨트롤러를 더했습니다([공식·보도] [Game*Spark, Animedia 인터뷰 재수록](https://www.gamespark.jp/article/2024/12/11/147674.html)). 게임용 리그와 연출용 리그를 나누는 판단이 여기서 보입니다.

**커뮤니티 자료에서 배울 것.** 팬 셰이더들은 얼굴 그림자 계산에 **머리의 방향**을 입력으로 씁니다. Festivity 셰이더는 머리 뼈에 붙인 "Head Origin" 엠프티로([커뮤니티] [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), 추출 에셋 전제, 기법만 참고), ZZZ용 팬 셰이더는 Head Direction 엠프티와 지오메트리 노드로 머리의 앞·오른쪽 방향을 넘깁니다([커뮤니티] [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader), 추출 에셋 전제, 기법만 참고). 리깅 단계에서 머리 뼈의 방향 축을 깔끔하게 정해 두지 않으면 M3~M5의 얼굴 그림자가 동작하지 않습니다.

**학습 성과.** 뼈대 구조, 자동·수동 웨이트, 표정 셰이프 키 세트(눈 깜빡임, 기본 입 모양, 감정 3~5종)를 만들고, 웨이트가 잘못된 관절을 찾아 고친 기록을 남긴다. 몸 변형을 지오메트리 노드나 드라이버로만 흉내 내면 glTF로 나가지 않는다는 점을 설명할 수 있다. 같은 셰이프 키를 시간에 따라 움직여 눈 깜빡임, 감정 전환, 입 모양 순서를 키프레임으로 만든다.

M1~M5의 산출물이 Blender에서 three.js로 건너가는 길을 정리하면 다음과 같습니다.

```mermaid
flowchart TB
    subgraph BL["Blender"]
        B1["메시"]
        B2["뼈대 + 스킨 웨이트"]
        B3["표정 셰이프 키"]
        B4["정점 색<br/>(구운 평균 노멀)"]
        B5["램프 · 라이트맵 · SDF 얼굴 맵"]
        BX["지오메트리 노드·드라이버로만<br/>흉내 낸 몸 변형"]
    end

    GL[".glb (glTF)"]

    subgraph TJ["three.js"]
        T1["SkinnedMesh<br/>+ AnimationMixer"]
        T2["모프 타깃<br/>(표정 슬라이더)"]
        T3["inverted hull 외곽선"]
        T4["램프(sRGB) ·<br/>데이터 텍스처(라이트맵·SDF,<br/>NoColorSpace)"]
    end

    B1 --> GL
    B2 --> GL
    B3 --> GL
    B4 --> GL
    GL --> T1
    GL --> T2
    GL --> T3
    B5 -->|"색이 아닌 데이터 · sRGB 변환 없음"| T4
    BX -.->|"glTF로 나가지 않음"| LOST["three.js에 도착하지 않음"]
```

**실습 산출물.**

- Blender: Rigify 또는 직접 만든 뼈대, 웨이트 페인팅, 표정 셰이프 키 세트, 표정을 조합하는 드라이버, 깜빡임·감정 전환·입 모양 키프레임 클립. 머리 뼈의 앞·오른쪽 축 정의.
- three.js: glTF를 불러와 `AnimationMixer`로 걷기 클립을 재생하고, 모프 타깃 슬라이더로 표정을 섞는 디버그 패널.

**예상 소요.** 24시간.

- [ ] **뼈대와 웨이트**: 어깨·팔꿈치·무릎·목 변형 검사
- [ ] **표정 셰이프 키**: 깜빡임·입 모양·감정 세트, 좌우 대칭 처리, 시간에 따른 표정 클립
- [ ] **glTF 왕복 검사**: three.js에서 스킨과 모프 타깃이 Blender와 같게 움직이는지 확인

## M3: 텍스처와 툰 머티리얼 맵

> **강의 포스트:** [M3 실습 포스트](/2026/11/21/hoyo-style-m3-texturing-toon-maps.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 툰 셰이딩의 "그림 같은" 부분은 대부분 텍스처에 들어 있습니다. 이 모듈은 셰이더가 읽을 **텍스처**를 직접 그립니다. 색을 담는 램프는 sRGB 색 텍스처이고, 라이트맵과 SDF 맵은 색 변환 없이 읽는 데이터 텍스처입니다. 베이스 컬러, 그림자 색을 정하는 램프, 부위별 그림자 성향을 담는 라이트맵, 얼굴 그림자를 정하는 SDF 맵입니다.

**공식에서 배울 것.** 붕괴3rd 발표는 확산광과 반사광용 램프를 따로 두는 "Multi-Channel 2D Ramp", 탄젠트 기반 이방성 머리카락 조명과 지터 노이즈를 넣은 줄무늬 하이라이트를 소개합니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)). 원신 발표 리포트는 얼굴에 **전용 그림자 마스크와 동적 라이트맵**을 써서 어느 방향의 빛에도 얼굴 음영이 유지된다고 전합니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 마스크의 구체적인 형식은 공식 자료에 없습니다.

**커뮤니티가 추정한 것.** 아래는 역분석이며 공식 사양이 아닙니다.

- 원신 캐릭터의 라이트맵(ILM) 채널을 R=반사광 세기, G=그림자 가중치, B=반사광 마스크, A=램프 행을 고르는 재질 ID로 읽고, 그림자 램프는 낮용 5행과 밤용 5행으로 본다는 분석이 있습니다([커뮤니티] [원신 캐릭터 렌더링 셰이더 분석 재현, Juejin 재게시](https://juejin.cn/post/7207631397094948920)). 글쓴이도 셰이더를 역분석한 것이 아니라 **시각 결과만 맞춘 것**이라고 밝힙니다. 글의 그림은 게임 텍스처이므로 분석 내용만 참고합니다.
- 다른 분석은 확산 그림자를 `smoothstep(0, 0.1, NdotL)`로 부드럽게 끊고, 얼굴 그림자 텍스처의 채널이 각도 범위를 담는다고 봅니다([커뮤니티] [Adrian Mendez 분석, Juejin 재게시](https://juejin.cn/post/7206577654933569596)).
- **SDF 얼굴 그림자 맵 만들기**: 0~180도를 9단계로 나눠 각 빛 방향에서 얼굴 한쪽에 생길 그림자 마스크를 그리고, 각 마스크를 SDF로 바꾼 뒤 이웃끼리 보간·평균해 한 장의 임계값 텍스처로 합칩니다([커뮤니티] [techartnomad, 만화 얼굴 그림자 매핑 생성 렌더링 원리](https://techartnomad.tistory.com/124), [Yian Chen, Stylized Facial Shadow Workflow](https://sydianandrewchen.github.io/projects/3-stylized-facial-shadow-workflow)). 같은 흐름이 Unity 도구 문서에도 정리되어 있습니다([커뮤니티] [Anime Shading Plus 문서](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html)). 메시 위에 직접 마스크를 칠하는 [QuickSDFTool](https://github.com/yeczrtu/QuickSDFTool)(MIT)도 있습니다.
- 이 맵은 색이 아니라 **데이터**이므로 sRGB 변환 없이 선형으로 다뤄야 합니다. three.js 문서도 램프(`gradientMap`)를 비색상 데이터로 다루라고 명시합니다([비HoYo 공식] [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)).

<figure class="post-figure">
<svg role="img" aria-label="SDF 얼굴 그림자 맵의 원리. 커뮤니티 기법이며 공식 사양이 아니다. 1단계: 빛 각도 0도, 45도, 90도, 135도, 180도에서 얼굴 한쪽에 생기는 그림자 마스크를 그린다. 각도가 커질수록 그림자가 오른쪽에서 왼쪽으로 넓어진다. 본문 실습은 9장이다. 마스크마다 SDF로 바꾼 뒤 이웃끼리 보간하고 평균해 한 장으로 합친다. 2단계: 한 장의 그레이스케일 임계값 맵. 45도, 90도, 135도 경계선이 맵 안에 등고선처럼 들어 있고, 값이 작은 쪽은 일찍 그늘지고 값이 큰 쪽은 늦게 그늘진다. 3단계: 런타임에 셰이더는 머리 앞 방향과 빛 방향 사이 각도를 0에서 1 사이 값으로 바꾸고, 그 값이 맵 값보다 크면 그림자, 아니면 밝은 면으로 칠한다. 경계는 step 또는 smoothstep으로 끊는다." viewBox="0 0 320 634" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>SDF 얼굴 그림자 맵의 원리 — 각도별 마스크, 한 장의 임계값 맵, 런타임 비교 (커뮤니티 기법)</title>
  <defs>
    <marker id="hoyo-sdf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="hoyo-sdf-cell">
      <ellipse cx="28" cy="35" rx="19" ry="26"/>
    </clipPath>
    <clipPath id="hoyo-sdf-map">
      <ellipse cx="160" cy="316" rx="52" ry="60"/>
    </clipPath>
    <linearGradient id="hoyo-sdf-grad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0" stop-color="currentColor" stop-opacity="0.06"/>
      <stop offset="1" stop-color="currentColor" stop-opacity="0.7"/>
    </linearGradient>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">SDF 얼굴 그림자 맵의 원리</text>
  <rect x="70" y="32" width="180" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="160" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티 기법 · 공식 사양 아님</text>
  <!-- (1) per-angle masks -->
  <text x="12" y="76" font-size="13" font-weight="700" fill="currentColor">① 빛 각도별 그림자 마스크</text>
  <text x="308" y="76" text-anchor="end" font-size="11" fill="var(--text-light)">본문 실습은 9장</text>
  <g transform="translate(12,86)">
    <rect width="56" height="70" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
    <ellipse cx="28" cy="35" rx="19" ry="26" fill="none" stroke="currentColor" stroke-width="1.6"/>
  </g>
  <g transform="translate(72,86)">
    <rect width="56" height="70" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
    <path d="M38,0 Q32,35 38,70 L56,70 L56,0 Z" fill="currentColor" fill-opacity="0.45" clip-path="url(#hoyo-sdf-cell)"/>
    <ellipse cx="28" cy="35" rx="19" ry="26" fill="none" stroke="currentColor" stroke-width="1.6"/>
  </g>
  <g transform="translate(132,86)">
    <rect width="56" height="70" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
    <path d="M28,0 Q22,35 28,70 L56,70 L56,0 Z" fill="currentColor" fill-opacity="0.45" clip-path="url(#hoyo-sdf-cell)"/>
    <ellipse cx="28" cy="35" rx="19" ry="26" fill="none" stroke="currentColor" stroke-width="1.6"/>
  </g>
  <g transform="translate(192,86)">
    <rect width="56" height="70" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
    <path d="M18,0 Q12,35 18,70 L56,70 L56,0 Z" fill="currentColor" fill-opacity="0.45" clip-path="url(#hoyo-sdf-cell)"/>
    <ellipse cx="28" cy="35" rx="19" ry="26" fill="none" stroke="currentColor" stroke-width="1.6"/>
  </g>
  <g transform="translate(252,86)">
    <rect width="56" height="70" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
    <rect width="56" height="70" fill="currentColor" fill-opacity="0.45" clip-path="url(#hoyo-sdf-cell)"/>
    <ellipse cx="28" cy="35" rx="19" ry="26" fill="none" stroke="currentColor" stroke-width="1.6"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="40" y="174">0°</text>
    <text x="100" y="174">45°</text>
    <text x="160" y="174">90°</text>
    <text x="220" y="174">135°</text>
    <text x="280" y="174">180°</text>
  </g>
  <line x1="36" y1="184" x2="36" y2="222" stroke="currentColor" stroke-width="2" marker-end="url(#hoyo-sdf-arrow)"/>
  <text x="50" y="199" font-size="11" fill="currentColor">마스크마다 SDF로 바꾼 뒤</text>
  <text x="50" y="215" font-size="11" fill="currentColor">이웃끼리 보간·평균해 한 장으로</text>
  <!-- (2) single threshold map -->
  <text x="12" y="244" font-size="13" font-weight="700" fill="currentColor">② 한 장의 임계값 맵 (그레이스케일)</text>
  <ellipse cx="160" cy="316" rx="52" ry="60" fill="url(#hoyo-sdf-grad)"/>
  <g fill="none" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 3" clip-path="url(#hoyo-sdf-map)">
    <path d="M187,256 Q171,316 187,376"/>
    <path d="M160,256 Q144,316 160,376"/>
    <path d="M133,256 Q117,316 133,376"/>
  </g>
  <ellipse cx="160" cy="316" rx="52" ry="60" fill="none" stroke="currentColor" stroke-width="1.8"/>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="187" y="392">45°</text>
    <text x="160" y="392">90°</text>
    <text x="131" y="392">135°</text>
  </g>
  <text x="12" y="412" font-size="11" fill="currentColor">← 값 큼: 늦게 그늘</text>
  <text x="308" y="412" text-anchor="end" font-size="11" fill="currentColor">값 작음: 일찍 그늘 →</text>
  <!-- (3) runtime -->
  <text x="12" y="442" font-size="13" font-weight="700" fill="currentColor">③ 런타임: 셰이더에서 비교</text>
  <circle cx="64" cy="504" r="24" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <line x1="64" y1="504" x2="64" y2="460" stroke="currentColor" stroke-width="2" marker-end="url(#hoyo-sdf-arrow)"/>
  <text x="74" y="464" font-size="11" font-weight="700" fill="currentColor">앞</text>
  <line x1="64" y1="504" x2="104" y2="478" stroke="var(--accent-color)" stroke-width="2"/>
  <circle cx="110" cy="474" r="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="110" y="496" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">빛</text>
  <path d="M64,488 A16,16 0 0 1 77.5,495.4" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="72" y="485" font-size="11" font-weight="700" fill="currentColor">θ</text>
  <text x="64" y="544" text-anchor="middle" font-size="11" fill="var(--text-light)">머리를 위에서 본 모습</text>
  <text x="140" y="472" font-size="12" fill="currentColor">θ = 머리 앞 방향과</text>
  <text x="140" y="489" font-size="12" fill="currentColor">빛 방향 사이 각도</text>
  <text x="140" y="514" font-size="12" font-weight="700" fill="currentColor">θ를 0~1 값으로 바꿔</text>
  <text x="140" y="531" font-size="12" font-weight="700" fill="currentColor">맵 값과 비교</text>
  <rect x="12" y="558" width="144" height="40" rx="4" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.5"/>
  <text x="84" y="583" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">값 &gt; 맵 → 그림자</text>
  <rect x="164" y="558" width="144" height="40" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.5"/>
  <text x="236" y="583" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">값 ≤ 맵 → 밝은 면</text>
  <text x="160" y="620" text-anchor="middle" font-size="11" fill="var(--text-light)">경계는 step 또는 smoothstep으로 끊는다</text>
</svg>
<figcaption>[커뮤니티] 역분석 기법이며 공식 사양이 아니다. 각도별 마스크를 SDF로 합친 맵 한 장을, 런타임에 머리와 빛의 각도와 비교해 얼굴 그림자를 정한다.</figcaption>
</figure>

**학습 성과.** 각 맵의 채널에 무엇을 담았는지 표로 설명하고, 직접 그린 마스크로 SDF 얼굴 맵을 굽는 Python 스크립트를 실행해 결과 맵을 만든다.

**실습 산출물.**

- Blender: UV 전개, 베이스 컬러 텍스처, 부위별 그림자 성향과 재질 ID를 담은 라이트맵, 낮·밤 램프, 9단계 얼굴 마스크와 SDF 굽기 결과.
- three.js: 각 맵을 채널별로 보여 주는 디버그 뷰(라이트맵의 R·G·B·A를 하나씩 화면에 출력).

**예상 소요.** 20시간.

- [ ] **UV와 베이스 컬러**: 의상 레이어별 UV, 평면적인 베이스 컬러
- [ ] **램프와 라이트맵**: 재질별 램프 행, 채널 설계표
- [ ] **SDF 얼굴 맵**: 마스크 9장 → Python으로 SDF 굽기 → 합친 맵

## M4: 툰 셰이딩과 외곽선 in Blender

> **강의 포스트:** [M4 실습 포스트](/2026/11/21/hoyo-style-m4-toon-shading-outlines-blender.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** M3의 맵을 EEVEE 노드로 조립해 **기준 렌더**를 만듭니다. M5에서 three.js로 옮길 때 "맞게 옮겼는가"를 판단할 비교 기준이 이 렌더입니다.

**공식에서 배울 것.** 붕괴3rd 발표는 외곽선을 **기하 기반**으로 그리고, 두께를 정점 노멀과 정점 색으로 조절하며, 노멀·깊이로 그리는 화면 공간 외곽선도 함께 쓴다고 소개합니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)). 원신 콘솔판 발표는 외곽선을 다루지 않습니다.

**커뮤니티와 비HoYo 자료에서 배울 것.**

- Blender의 가장 기본적인 외곽선은 **Solidify 모디파이어로 노멀을 뒤집은 껍데기(inverted hull)**에 뒷면만 보이는 단색 머티리얼을 입히는 방식입니다. 다만 Solidify 두께는 화면이 아니라 공간(오브젝트) 단위라서 카메라에 가까운 부분의 선이 두꺼워지고, 지오메트리 노드로 노멀을 카메라 평면에 투영해 화면 두께를 맞추는 해법이 있습니다([커뮤니티] [Artech's Whitespace, Geometry Node screen-space invert hull outlines](https://19829984.github.io/tech_art/2023/03/02/GeonodeOutline.html)).
- 외곽선이 오목한 곳에서 갈라지는 문제는 **평균 노멀을 정점 색에 구워** 껍데기를 그 방향으로 밀어 줄여야 합니다. Blender Python으로 평균 노멀을 굽는 예가 있습니다([커뮤니티] [keroxp, 정점 색으로 깨끗한 외곽선 그리기](https://scrapbox.io/keroxp/%E3%80%90Unity%E3%80%91%E9%A0%82%E7%82%B9%E3%82%AB%E3%83%A9%E3%83%BC%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E7%B6%BA%E9%BA%97%E3%81%AB%E3%82%A2%E3%82%A6%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%92%E6%8F%8F%E7%94%BB%E3%81%99%E3%82%8B)).
- EEVEE의 기본 툰 경로는 Diffuse BSDF → Shader to RGB → Color Ramp입니다([커뮤니티] [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender)). Blender 재단은 Goo Studios와 함께 NPR 전용 노드 트리를 시험했지만, 공식 포럼 글은 이 프로토타입이 더 이상 개발되지 않고 작업이 Goo Studios 쪽에서 이어진다고 밝힙니다([비HoYo 공식] [EEVEE NPR Prototype 피드백 글](https://forum.blender.org/t/eevee-npr-prototype-feedback/37098)). Blender의 NPR 기능은 아직 바뀌는 중입니다.
- 팬 셰이더는 툰 셰이더·외곽선·후처리를 **별도 파일 세 개**로 나눠 배포합니다([커뮤니티] [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders)). 룩이 머티리얼 하나가 아니라 세 겹이라는 뜻입니다.

<figure class="post-figure">
<svg role="img" aria-label="HoYo풍 캐릭터 룩의 레이어. 위에서부터 한 층씩 더한다. 1층 베이스 컬러: 평면적인 색. 2층 램프 셰이딩과 라이트맵 G 채널로 그림자 성향 보정: 램프는 공식 근거, G 채널 해석은 커뮤니티 추정. 3층 SDF 얼굴 그림자: 빛을 돌려도 무너지지 않는 얼굴 음영, 커뮤니티 추정. 4층 머리카락 하이라이트와 림 라이트: 머리카락 하이라이트는 공식 근거, 림 라이트 해석은 커뮤니티 추정. 5층 외곽선: inverted hull, 두께는 정점 노멀과 정점 색, 공식 근거. 6층 후처리: 블룸, 톤 매핑, LUT, 공식 근거. 왼쪽 얼굴 그림은 층이 더해질 때마다 달라지는 모습으로, 2층의 얼룩진 그림자가 3층에서 깨끗한 경계로 바뀐다." viewBox="0 0 320 548" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>HoYo풍 캐릭터 룩의 레이어 — 베이스 컬러부터 후처리까지, 층마다 근거 라벨</title>
  <defs>
    <clipPath id="hoyo-lay-face">
      <ellipse cx="26" cy="31" rx="15" ry="17"/>
    </clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">HoYo풍 캐릭터 룩의 레이어</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">위에서부터 한 층씩 더한다</text>
  <!-- layer 1 -->
  <rect x="8" y="54" width="304" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g transform="translate(12,59)">
    <rect width="52" height="52" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
  </g>
  <text x="76" y="76" font-size="13" font-weight="700" fill="currentColor">1. 베이스 컬러</text>
  <text x="76" y="94" font-size="11" fill="currentColor">평면적인 색만 칠한 상태</text>
  <text x="38" y="129" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">+</text>
  <!-- layer 2 -->
  <rect x="8" y="132" width="304" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g transform="translate(12,137)">
    <rect width="52" height="52" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M29,12 L33,20 L28,25 L34,31 L28,37 L33,42 L28,50 L44,50 L44,12 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#hoyo-lay-face)"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
  </g>
  <text x="76" y="154" font-size="13" font-weight="700" fill="currentColor">2. 램프 셰이딩</text>
  <text x="76" y="172" font-size="11" fill="currentColor">라이트맵 G로</text>
  <text x="76" y="186" font-size="11" fill="currentColor">그림자 성향 보정</text>
  <rect x="236" y="141" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="271" y="155" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">램프: 공식</text>
  <rect x="236" y="165" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="271" y="179" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">G: 커뮤니티</text>
  <text x="38" y="207" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">+</text>
  <!-- layer 3 -->
  <rect x="8" y="210" width="304" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g transform="translate(12,215)">
    <rect width="52" height="52" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M30,12 Q25,31 30,50 L44,50 L44,12 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#hoyo-lay-face)"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
  </g>
  <text x="76" y="232" font-size="13" font-weight="700" fill="currentColor">3. SDF 얼굴 그림자</text>
  <text x="76" y="250" font-size="11" fill="currentColor">빛을 돌려도</text>
  <text x="76" y="264" font-size="11" fill="currentColor">무너지지 않는 얼굴 음영</text>
  <rect x="236" y="231" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="271" y="245" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">커뮤니티</text>
  <text x="38" y="285" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">+</text>
  <!-- layer 4 -->
  <rect x="8" y="288" width="304" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g transform="translate(12,293)">
    <rect width="52" height="52" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M30,12 Q25,31 30,50 L44,50 L44,12 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#hoyo-lay-face)"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
    <g fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linecap="round"><path d="M15,20 Q26,13 37,20"/><path d="M38,23 Q42,31 38,41"/></g>
  </g>
  <text x="76" y="310" font-size="13" font-weight="700" fill="currentColor">4. 머리카락 하이라이트</text>
  <text x="76" y="328" font-size="11" fill="currentColor">+ 림 라이트</text>
  <rect x="236" y="297" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="271" y="311" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">머리: 공식</text>
  <rect x="236" y="321" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="271" y="335" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">림: 커뮤니티</text>
  <text x="38" y="363" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">+</text>
  <!-- layer 5 -->
  <rect x="8" y="366" width="304" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g transform="translate(12,371)">
    <rect width="52" height="52" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M30,12 Q25,31 30,50 L44,50 L44,12 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#hoyo-lay-face)"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
    <g fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linecap="round"><path d="M15,20 Q26,13 37,20"/><path d="M38,23 Q42,31 38,41"/></g>
    <g fill="none" stroke="currentColor" stroke-width="2.4"><ellipse cx="26" cy="31" rx="15" ry="17"/><path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z"/></g>
  </g>
  <text x="76" y="388" font-size="13" font-weight="700" fill="currentColor">5. 외곽선</text>
  <text x="76" y="406" font-size="11" fill="currentColor">inverted hull</text>
  <text x="76" y="420" font-size="11" fill="currentColor">두께는 정점 노멀·색</text>
  <rect x="236" y="387" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="271" y="401" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">공식</text>
  <text x="38" y="441" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">+</text>
  <!-- layer 6 -->
  <rect x="8" y="444" width="304" height="62" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g transform="translate(12,449)">
    <rect width="52" height="52" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
    <circle cx="26" cy="28" r="24" fill="var(--accent-color)" fill-opacity="0.16"/>
    <ellipse cx="26" cy="31" rx="15" ry="17" fill="currentColor" fill-opacity="0.12"/>
    <path d="M30,12 Q25,31 30,50 L44,50 L44,12 Z" fill="currentColor" fill-opacity="0.35" clip-path="url(#hoyo-lay-face)"/>
    <path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z" fill="currentColor" fill-opacity="0.5"/>
    <g stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="20" y1="33" x2="23" y2="33"/><line x1="29" y1="33" x2="32" y2="33"/></g>
    <g fill="none" stroke="var(--accent-color)" stroke-width="2.2" stroke-linecap="round"><path d="M15,20 Q26,13 37,20"/><path d="M38,23 Q42,31 38,41"/></g>
    <g fill="none" stroke="currentColor" stroke-width="2.4"><ellipse cx="26" cy="31" rx="15" ry="17"/><path d="M10,29 C9,13 17,7 26,7 C35,7 43,13 42,29 C37,21 32,19 26,20 C20,19 15,21 10,29 Z"/></g>
  </g>
  <text x="76" y="466" font-size="13" font-weight="700" fill="currentColor">6. 후처리</text>
  <text x="76" y="484" font-size="11" fill="currentColor">블룸 · 톤 매핑 · LUT</text>
  <rect x="236" y="465" width="70" height="20" rx="3" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="271" y="479" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">공식</text>
  <!-- legend -->
  <rect x="12" y="522" width="26" height="14" rx="2" fill="var(--bg-light)" stroke="var(--secondary-color)" stroke-width="1.8"/>
  <text x="44" y="533" font-size="12" fill="currentColor">공식 근거</text>
  <rect x="150" y="522" width="26" height="14" rx="2" fill="var(--bg-light)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="182" y="533" font-size="12" fill="currentColor">커뮤니티 추정</text>
</svg>
<figcaption>룩은 머티리얼 하나가 아니라 여러 층이다. 실선 칩은 공식 근거, 점선 칩은 커뮤니티 추정이다.</figcaption>
</figure>

**학습 성과.** 램프 셰이딩, 라이트맵 보정, SDF 얼굴 그림자, 머리카락 하이라이트, 외곽선을 하나씩 켜고 끈 비교 렌더로 각 층의 역할을 설명한다. 외곽선 두께를 화면 기준으로 맞춘다.

**실습 산출물.**

- Blender: 캐릭터 툰 머티리얼 노드 그룹, Solidify 또는 지오메트리 노드 외곽선, 정면·측면·45도에서 빛을 돌린 기준 렌더 세트(같은 카메라·같은 빛 각도로 고정).
- three.js: 이 모듈에서는 만들지 않습니다. 기준 렌더를 M5의 비교 대상으로 남깁니다.

**예상 소요.** 16시간.

- [ ] **툰 머티리얼 노드**: 램프·라이트맵·얼굴 SDF를 연결한 노드 그룹
- [ ] **외곽선**: inverted hull, 평균 노멀, 화면 두께 보정
- [ ] **기준 렌더 세트**: 층별 켜고 끈 비교와 빛 회전 렌더

## M5: 툰 셰이딩과 외곽선 in three.js

> **강의 포스트:** [M5 실습 포스트](/2026/11/21/hoyo-style-m5-toon-shading-outlines-threejs.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** M4의 룩을 three.js의 커스텀 셰이더로 다시 씁니다. 처음에는 기본 제공 재질로 시작하고, 필요한 기능이 생길 때마다 직접 쓴 셰이더로 넘어갑니다.

**비HoYo 공식 자료에서 배울 것.** 아래는 모두 three.js와 VRM의 공식 문서입니다.

- `MeshToonMaterial`의 `gradientMap`이 램프입니다. 문서는 이 텍스처의 `minFilter`와 `magFilter`를 `NearestFilter`로 두고, 색 공간을 `NoColorSpace`로 두라고 요구합니다([MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)).
- `OutlineEffect`는 렌더 시점에 각 메시를 뒷면(`BackSide`)으로 한 번 더 그려 inverted hull을 만들고, 재질별 `userData.outlineParameters`로 두께와 색을 정합니다. 소스 주석은 WebGPURenderer에서는 `ToonOutlinePassNode`를 쓰라고 안내합니다([OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)).
- 공개 표준 [VRM MToon 1.0](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0)은 그림자 색, 그림자 위치를 옮기는 텍스처, 툰 정도(`shadingToonyFactor`), 매트캡, 파라메트릭 림 라이트, 월드·화면 기준 외곽선 폭을 문서로 정의합니다. three.js 구현은 [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)이며 MIT 라이선스입니다. 머리카락·옷의 2차 움직임(spring bone)도 함께 다룹니다.

**커뮤니티 자료에서 배울 것.**

- 원신·스타레일 캐릭터 셰이더(램프+라이트맵+SDF 얼굴)를 three.js로 옮긴 공개 구현은 **찾지 못했습니다.** 엔진에 묶이지 않은 얼굴 셰이더 로직으로는 Godot용 [Anime-style face shader](https://godotshaders.com/shader/anime-style-face-shader/)(MIT)가 가장 옮기기 쉽습니다. 머리의 앞·오른쪽 방향과 빛 방향을 평면에 투영해 각도를 구하고, 얼굴 맵 값과 비교해 `step`/`smoothstep`으로 그림자를 정합니다([커뮤니티]).
- 외곽선을 후처리로 그리는 방법도 있습니다. 깊이와 노멀이 끊기는 곳을 찾아 선을 긋고, 거리에 따라 선을 얇게 합니다([커뮤니티] [three-js-toon-shader](https://github.com/manbust/three-js-toon-shader), [three.js 포럼 글](https://discourse.threejs.org/t/custom-toon-shader-in-three-js/88273)). 원신의 흰 테두리 빛이 프레넬이 아니라 **깊이 텍스처에 Sobel 필터를 건 후처리**라는 분석도 있습니다([커뮤니티] [Adrian Mendez 분석](https://juejin.cn/post/7206577654933569596)).
- 화면 거리와 시야각에 따라 외곽선 폭을 보정하는 식(`distance * tan(FOV/2)`)은 Arc System Works 발표에 정리되어 있습니다([비HoYo 공식] [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng)).

**학습 성과.** `MeshToonMaterial` → MToon → 직접 쓴 `ShaderMaterial` 순서로 같은 캐릭터를 칠하고, 각 단계에서 무엇이 가능해졌는지 설명한다. inverted hull과 후처리 외곽선을 둘 다 구현하고 장단점을 비교한다.

**실습 산출물.**

- Blender: 이 모듈에서는 새로 만들지 않습니다. M3의 맵과 M4의 기준 렌더를 씁니다.
- three.js: 램프·라이트맵·SDF 얼굴 그림자·머리카락 하이라이트를 구현한 `ShaderMaterial`, inverted hull 외곽선(정점 색의 평균 노멀 사용), 깊이·노멀 후처리 외곽선, M4 기준 렌더와 같은 카메라·빛으로 찍은 비교 스크린샷.

**예상 소요.** 24시간.

- [ ] **기본 재질 단계**: `MeshToonMaterial` + `OutlineEffect`, 이어서 three-vrm의 MToon
- [ ] **커스텀 셰이더**: 램프·라이트맵·SDF 얼굴·머리카락 하이라이트
- [ ] **외곽선 비교**: inverted hull vs 후처리, M4 기준 렌더와 나란히 비교

## M6a: 몸 동작, 키 포즈·타이밍·이동 루프

> **강의 포스트:** [M6a 실습 포스트](/2026/11/21/hoyo-style-m6-character-animation-performance.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 캐릭터의 몸을 손으로 움직이는 감각을 익힙니다. 키 포즈를 먼저 잡고 타이밍으로 무게를 만든 뒤, 걷기·달리기 루프를 만들고 제자리 재생(in-place)과 루트 모션을 구분해 발이 미끄러지지 않는지 확인합니다. 머리카락·옷의 2차 움직임과 공격 동작, 성능 측정은 M6b에서 다룹니다.

**공식에서 배울 것.**

- ZZZ 제작진은 모션 캡처를 일부 대기 동작과 NPC에만 쓰고, **전투 모션 대부분을 손으로** 만든다고 말합니다([공식·보도] [Game*Spark](https://www.gamespark.jp/article/2024/12/11/147674.html)). 키 포즈부터 손으로 잡는 이 모듈의 방식과 같은 방향입니다.
- ZZZ 연출 팀은 컷신과 모션 코믹을 프레임 단위로 연출하는 과정을 공개했습니다([공식] [ZTALK, 스토리 연출 비하인드](https://www.youtube.com/watch?v=RC4XoA7dhf0)).

**학습 성과.** 걷기·대기·달리기 클립을 손키로 만들고(키 포즈 먼저, 타이밍은 나중), 루트 모션과 제자리 재생의 차이를 설명하며, 발 미끄러짐을 측정해 고친다.

**실습 산출물.**

- Blender: Idle·Walk·Run 클립(손키, 키 포즈 먼저), 루프 이음새 확인.
- three.js: `AnimationMixer`로 세 클립 재생과 전환, 발 미끄러짐 검사.

**예상 소요.** 10시간.

- [ ] **키 포즈와 타이밍**: 포즈 먼저, 간격으로 무게 표현
- [ ] **이동 루프**: Idle·Walk·Run, 루트 모션 vs 제자리 재생
- [ ] **발 미끄러짐 검사**: 이동 속도와 발 속도 맞추기

## M6b: 2차 움직임, 액션 연출, 애니메이션 상태 머신

> **강의 포스트:** [M6b 실습 포스트](/2026/11/23/hoyo-style-m6b-secondary-motion-action-state-machine.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** M6a의 몸 동작 위에 머리카락과 옷의 2차 움직임을 얹고, 예비 동작·타격·후속 동작을 갖춘 공격 하나를 만들며, three.js에서 Idle·이동·공격을 상태 머신으로 묶습니다. 마지막으로 모바일 브라우저에서 캐릭터 몇 명을 감당할 수 있는지를 **측정해서** 정합니다. 월드의 비용은 M12에서 따로 다룹니다.

**공식에서 배울 것.**

- ZZZ 제작진은 블록 형태로 줄무늬가 있는 머리카락이 가장 어려운 기술 문제라서, 스키닝에 Maya의 다이내믹스를 쓰고 때로는 프레임마다 머리 모양을 직접 조정한다고 말합니다([공식·보도] [Game*Spark](https://www.gamespark.jp/article/2024/12/11/147674.html)).
- 원신 콘솔판 발표는 캐릭터에 캡슐 AO를 쓴다고 소개합니다. 캐릭터 그림자와 접지감을 월드와 다른 저렴한 방법으로 처리하는 예입니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)).

**비HoYo 자료에서 배울 것.** three.js의 `OutlineEffect`는 메시를 한 번 더 그리므로 외곽선을 쓰는 캐릭터의 그리기 호출(draw call)이 두 배가 됩니다([비HoYo 공식] [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)). 머리카락과 옷의 2차 움직임은 three-vrm의 spring bone으로 시작할 수 있습니다([비HoYo 공식] [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)).

**학습 성과.** spring bone으로 머리카락·옷을 움직이고, 예비-타격-후속 구조의 공격 클립을 만들고, 상태 머신으로 Idle·이동·공격 전환을 구현한다. three.js에서 렌더러 통계(그리기 호출, 삼각형 수)와 프레임 시간을 측정해 **캐릭터 한 명의 예산**을 숫자로 정한다. 이 숫자는 HoYo의 수치가 아니라 내 기기에서 잰 값입니다.

**실습 산출물.**

- Blender: 공격 클립 1개(예비·타격·후속), 캐릭터 LOD 2단계.
- three.js: spring bone 머리카락, Idle·이동·공격 상태 머신, `renderer.info` 기반 성능 패널, 캐릭터 1명·3명·5명일 때의 데스크톱·모바일 측정표.

**예상 소요.** 10시간.

- [ ] **2차 움직임과 공격 연출**: spring bone 머리카락·옷, 예비-타격-후속 공격 클립
- [ ] **상태 머신**: Idle·이동·공격 전환과 블렌딩
- [ ] **캐릭터 예산**: 인원별 데스크톱·모바일 측정, LOD 적용 전후 비교

## M7: 월드·레벨 디자인, 레이아웃과 랜드마크

> **강의 포스트:** [M7 실습 포스트](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 월드 트랙은 **칠하기 전에 걷는 것**에서 시작합니다. 회색 상자만으로 길, 갈림길, 쉼터, 랜드마크, 시야를 먼저 배치하고, 지도 없이도 다음 목적지가 보이는지 직접 걸어서 확인합니다.

**공식에서 배울 것.**

- 원신 제작진은 게임플레이 경험의 핵심이 **오픈 월드 탐험**이라고 말합니다([공식·보도] [Noisy Pixel 인터뷰](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)). 계림 협업 다큐멘터리는 "플레이어가 오래 머물며 탐험하고 싶은 오픈 월드"를 가장 큰 바람으로 적습니다([공식] [HoYoLAB, 계림 편](https://www.hoyolab.com/article/96306)).
- 폰타인을 열 때 수메르와의 경계에 순간이동 포인트를 열어 진입 문턱을 낮췄고, 처음 볼 곳으로 다른 지역에서 보기 어려운 **대폭포의 경관**을 추천했습니다. 랜드마크를 첫 목적지로 삼는 설계입니다([공식·보도] [AUTOMATON 인터뷰](https://automaton-media.com/articles/interviewsjp/20230927-266033/)).
- 원신 여름 이벤트 맵은 기한과 단계가 있다는 점에서 상설 오픈 월드와 다르게 설계됩니다. 테마 퀘스트에 기한을 두고, 새 구역을 자연스럽게 드러내고, 활동을 탐험 안에 녹이는 방법을 다룹니다([공식] [GDC 2024, Terry Li](https://gdcvault.com/play/1034374/-Genshin-Impact-Creating-Time)).
- 스타레일은 넓은 오픈 월드 대신 **NPC·사물과 대화할 수 있는 밀도 높은 도시 풍경**으로 답하고, 행성 하나를 "캐릭터와 이야기의 무대"로 봅니다([공식·보도] [Anime News Network](https://animenewsnetwork.com/interview/2025-04-28/honkai-star-rail-lead-game-designer-chengnan-an-on-creating-an-immersive-world/.223853), [Gaming Age](https://gaming-age.com/2025/04/a-chat-with-honkai-star-rails-lead-game-designer-chengnan-an/amp)). 쓰레기통과 상호작용하는 농담 같은 작은 장치도 의도적으로 넣습니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/honkai-star-rail-developers-reflect-on-games-successful-first-year-from-interacting-with-trash-cans-to-qingques-work-to-live-attitude-133037876.html)).
- ZZZ의 뉴에리두는 "진짜 도시"가 아니라 "살아 있는 도시"를 목표로 하고, 6번가는 진행에 필요한 가게를 촘촘히, 루미나 스퀘어는 넓은 길과 전망으로 의도적으로 다르게 만들었습니다([공식·보도] [PCGamesN](https://pcgamesn.com/zenless-zone-zero/preview)). 장면 디자인은 **정보 밀도**를 중시합니다([공식·보도] [패미통](https://www.famitsu.com/article/202501/27956)).

**커뮤니티 자료에서 배울 것.** ZZZ에서 일했던 레벨 디자이너가 쓴 6번가 회고는 가장 구체적인 자료입니다. 허브가 시작 메뉴 역할도 하므로 기능을 찾아 헤매지 않게 이동 시간을 통제했고, 기능을 버블 다이어그램으로 묶어 구역으로 나눴으며, 핵심 가게를 노드로 두고 굽은 길로 가게 정면을 강조했습니다. 전투 기준 치수를 마을에 그대로 쓰면 공간이 커져 "모퉁이 가게가 경기장만큼" 보인다는 실패도 적었습니다([커뮤니티] 전직 개발자 블로그, [Game Developer](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-)). 플레이어 쪽에서 본 수메르의 길 안내 장치(네잎 표식, 스태미나 꽃, 원소 퍼즐)는 [Kotaku 비평](https://kotaku.com/genshin-impact-hoyoverse-sumeru-3-0-botw-1849469550)이 정리했습니다([커뮤니티]).

**공식 근거를 찾지 못한 것.** 원신의 레벨 디자인 규칙, 일곱 신상과 순간이동 포인트를 시선의 기준점으로 쓰는 원칙, 상호작용 오브젝트의 색 규칙은 공식 자료로 확인하지 못했습니다. 이 모듈의 체크리스트는 위 자료에서 이 커리큘럼이 뽑아낸 것입니다.

<figure class="post-figure">
<svg role="img" aria-label="작은 지역을 위에서 본 동선도. 이 커리큘럼의 정리이며 공식 레벨 디자인 규칙이 아니다. 아래쪽 1번 시작점에서 길이 2번 갈림길로 가고, 갈림길에서 길이 두 갈래로 나뉜다. 왼쪽 갈래는 3번 쉼터를 거쳐 등고선으로 그린 언덕 꼭대기의 4번 랜드마크인 탑까지 오른다. 오른쪽 갈래는 랜드마크에서 갈림길로 내려오는 되돌아오는 길이다. 시작점에서 갈림길, 갈림길에서 쉼터, 쉼터에서 랜드마크로 점선 화살표 시야선이 그어져 있어, 각 지점에서 다음 목적지가 보인다는 뜻이다. 아래 범례는 걷는 길, 시야선, 되돌아오는 길, 그리고 시작점, 갈림길, 쉼터, 랜드마크 순서를 설명한다. 맨 아래 상자: 지점마다 다음 갈 곳이 화면에 보이는지 기록한다." viewBox="0 0 320 616" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>지도 없이 길 찾기 — 시작점·갈림길·쉼터·랜드마크와 시야선을 그린 동선도 (이 커리큘럼의 정리)</title>
  <defs>
    <marker id="hoyo-map-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="hoyo-map-sight" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">지도 없이 길 찾기 — 동선도</text>
  <rect x="50" y="32" width="220" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="160" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">이 커리큘럼의 정리 · 공식 규칙 아님</text>
  <!-- map -->
  <rect x="12" y="62" width="296" height="392" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <!-- hill contours -->
  <g fill="none" stroke="currentColor" stroke-width="1" stroke-opacity="0.3">
    <ellipse cx="176" cy="132" rx="92" ry="64"/>
    <ellipse cx="176" cy="132" rx="64" ry="44"/>
    <ellipse cx="176" cy="132" rx="36" ry="24"/>
  </g>
  <!-- trees -->
  <g fill="currentColor" fill-opacity="0.16">
    <circle cx="40" cy="382" r="8"/><circle cx="54" cy="400" r="6"/><circle cx="34" cy="410" r="6"/>
    <circle cx="252" cy="392" r="8"/><circle cx="270" cy="410" r="7"/><circle cx="286" cy="388" r="6"/>
    <circle cx="36" cy="168" r="7"/><circle cx="48" cy="150" r="6"/>
    <circle cx="288" cy="318" r="7"/><circle cx="282" cy="86" r="6"/>
  </g>
  <!-- walking path (road band + centre line) -->
  <g fill="none" stroke-linecap="round">
    <g stroke="currentColor" stroke-opacity="0.22" stroke-width="9">
      <path d="M160,430 C120,405 130,365 168,345"/>
      <path d="M168,345 C120,350 70,300 84,255"/>
      <path d="M84,255 C60,200 120,150 176,128"/>
    </g>
    <g stroke="currentColor" stroke-width="1.6">
      <path d="M160,430 C120,405 130,365 168,345"/>
      <path d="M168,345 C120,350 70,300 84,255"/>
      <path d="M84,255 C60,200 120,150 176,128"/>
    </g>
    <!-- return path -->
    <path d="M182,132 C268,150 272,270 176,340" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#hoyo-map-arrow)"/>
  </g>
  <text x="236" y="234" text-anchor="end" font-size="11" fill="currentColor">되돌아오는 길</text>
  <!-- sightlines -->
  <g fill="none" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="2 3" marker-end="url(#hoyo-map-sight)">
    <line x1="161" y1="418" x2="167" y2="359"/>
    <line x1="160" y1="336" x2="94" y2="265"/>
    <line x1="91" y1="245" x2="168" y2="139"/>
  </g>
  <!-- landmark tower -->
  <rect x="170" y="108" width="12" height="20" fill="currentColor" fill-opacity="0.6"/>
  <path d="M165,110 L176,95 L187,110 Z" fill="var(--accent-color)"/>
  <!-- nodes -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="2">
    <circle cx="160" cy="430" r="7"/>
    <circle cx="168" cy="345" r="7"/>
    <circle cx="84" cy="255" r="7"/>
    <circle cx="176" cy="130" r="5"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="174" y="435">① 시작점</text>
    <text x="182" y="370">② 갈림길</text>
    <text x="72" y="260" text-anchor="end">③ 쉼터</text>
    <text x="176" y="84" text-anchor="middle">④ 랜드마크 (언덕 위 탑)</text>
  </g>
  <text x="300" y="446" text-anchor="end" font-size="11" fill="var(--text-light)">위에서 본 모습</text>
  <!-- legend -->
  <line x1="20" y1="476" x2="48" y2="476" stroke="currentColor" stroke-opacity="0.22" stroke-width="9" stroke-linecap="round"/>
  <line x1="20" y1="476" x2="48" y2="476" stroke="currentColor" stroke-width="1.6"/>
  <text x="58" y="480" font-size="11" fill="currentColor">걷는 길</text>
  <line x1="20" y1="498" x2="46" y2="498" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="2 3" marker-end="url(#hoyo-map-sight)"/>
  <text x="58" y="502" font-size="11" fill="currentColor">시야선: 그 지점에서 다음 목적지가 보인다</text>
  <line x1="20" y1="520" x2="46" y2="520" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#hoyo-map-arrow)"/>
  <text x="58" y="524" font-size="11" fill="currentColor">되돌아오는 길 (두 번째 갈래)</text>
  <text x="20" y="546" font-size="11" fill="currentColor">① 시작점 → ② 갈림길 → ③ 쉼터 → ④ 랜드마크</text>
  <rect x="12" y="562" width="296" height="40" rx="4" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.5"/>
  <text x="160" y="587" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">지점마다 기록: 다음 갈 곳이 보이는가</text>
</svg>
<figcaption>이 커리큘럼의 정리이며 공식 레벨 디자인 규칙이 아니다. 칠하기 전에 길·갈림길·쉼터·랜드마크를 배치하고, 지점마다 다음 목적지가 보이는지 걸어서 확인한다.</figcaption>
</figure>

**학습 성과.** 한 장의 동선도로 시작점·갈림길·쉼터·랜드마크·돌아오는 길을 설계하고, 그레이박스에서 걸으며 "다음에 갈 곳이 보이는가"를 지점마다 기록한다. 캐릭터 키를 기준으로 길 폭·계단·문의 치수를 정한다.

**실습 산출물.**

- Blender: 캐릭터 키 기준 치수표, 그레이박스 지역(언덕 하나, 길 두 갈래, 쉼터, 랜드마크 하나), 지점별 시야 렌더.
- three.js: 그레이박스를 불러와 3인칭 카메라로 걷는 페이지, 지점별 스크린샷과 "다음 목적지가 화면에 있는가" 체크 표.

**예상 소요.** 20시간.

- [ ] **동선도와 치수표**: 캐릭터 키 기준 길 폭·계단·문
- [ ] **그레이박스 지역**: 갈림길·쉼터·랜드마크·돌아오는 길
- [ ] **걷기 검사**: 지점별 시야 확인, 길을 잃은 지점과 수정 기록

## M8: 지형과 풍경

> **강의 포스트:** [M8 실습 포스트](/2026/11/21/hoyo-style-m8-terrain-landscape.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 땅의 형태가 월드의 모든 내용을 받칩니다. 이 모듈은 레퍼런스를 해체해 지형 형태를 만들고, 절벽·바위·능선을 모듈로 나눈 뒤, 레이어를 늘리지 않고도 색이 다채로운 지형 셰이더를 씁니다.

**공식에서 배울 것.**

- 원신 공식 장가계 협업 영상의 설명은 "오픈 월드 아트에서 **지형은 이 세계의 모든 내용을 받치는 기반**"이라고 쓰고, 장가계의 봉우리 숲에서 리월의 절운간과 천형산 입구를 만들었다고 밝힙니다([공식] [Bilibili 원신 공식, 장가계 편](https://www.bilibili.com/video/BV1B54y117Wn)). 계림의 풍경은 적화주(Dihua Marsh)에 영감을 주었습니다([공식] [HoYoLAB, 계림 편](https://www.hoyolab.com/article/96306)).
- 원신 제작진은 현실의 레퍼런스를 그대로 조정해 쓰지 않고 **"해체하고 다시 만든다"**고 말합니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)).
- 지형은 최대 8개 레이어에 색조 함수를 더해 레이어 없이 색 변화를 주고, 절벽과 바위는 텍스처 세 장을 섞으며 거리에 따라 달라집니다([공식·보도] [패미통 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html)).
- 폰타인 수중 지역은 유럽의 산과 자연에서 영감을 얻었고, 아트 전시는 환경 콘셉트 스케치 60점 이상과 콘셉트 일러스트 30점 이상을 공개했습니다. 콘셉트가 지형보다 먼저 온다는 근거입니다([공식] [HoYoverse 보도자료](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta)).

**커뮤니티와 비HoYo 자료에서 배울 것.**

- 원신과 지브리를 참고한 스타일라이즈드 바위 제작기는 실루엣 먼저, 전체에서 세부로 조각하고, 그라디언트를 약하게 둬서 회전·크기 변형으로 재사용하라고 권합니다([커뮤니티] [Blue Green Rock](https://gamesartist.co.uk/blue-green-rock)).
- 데이터 텍스처 한 장의 R 채널로 높이, G 채널로 풀 영역을 정하는 웹 지형 구성과, 변위만 주면 노멀이 갱신되지 않아 그림자가 깨진다는 주의가 있습니다([커뮤니티] [Three.js Journey, Stylized Nature Scene](https://threejs-journey.com/lessons/webgpu-tsl/stylized-nature-scene)). 가장 단순한 출발점은 three.js 공식 [지형 예제](https://threejs.org/examples/webgl_geometry_terrain.html)입니다([비HoYo 공식]).
- 연못·개울 같은 물가는 깊이 텍스처의 차이로 안개 색과 물가 거품을 그리는 툰 물로 풍경에 넣습니다([커뮤니티] [three.js 포럼, Toon water shader](https://discourse.threejs.org/t/toon-water-shader-with-depth-based-fog-and-intersection-foam/35978), [Alexander Ameyé, Stylized Water Shader](https://ameye.dev/notes/stylized-water-shader)).

**학습 성과.** 레퍼런스 사진을 해체한 형태 메모로 지형을 만들고, 절벽·바위를 3~5개 모듈로 재사용하며, 지형 셰이더 하나로 높이·경사·영역에 따른 색을 바꾸고, 연못 하나를 깊이 기반 툰 물로 풍경에 넣는다.

**실습 산출물.**

- Blender: M7 그레이박스를 대체하는 지형 메시, 절벽·바위 모듈 3~5개, 레퍼런스 해체 메모.
- three.js: 높이·경사·풀 영역 마스크로 색을 정하는 지형 셰이더, 색조 함수로 같은 텍스처의 색을 바꾸는 비교, 깊이 기반 툰 물 연못 하나.

**예상 소요.** 18시간.

- [ ] **레퍼런스 해체**: 실제 지형 사진에서 형태 원칙만 추출한 메모
- [ ] **지형과 바위 모듈**: 지형 메시, 재사용 가능한 절벽·바위
- [ ] **지형 셰이더와 물가**: 레이어를 늘리지 않고 색조 함수로 색 변화, 깊이 기반 툰 물

## M9: 식생

> **강의 포스트:** [M9 실습 포스트](/2026/11/21/hoyo-style-m9-foliage.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 풀과 나무는 수가 많아서 **비용과 룩이 동시에** 걸리는 곳입니다. 이 모듈은 덩어리로 셰이딩되는 덤불·나무를 만들고, 수천 포기의 풀을 인스턴싱으로 깔며, M5 기본 단계와 같은 3단 gradientMap으로 칠합니다.

**공식에서 배울 것.** 원신 풀은 데이터에 색 하나만 담고 아티스트가 색을 입히며 밀도를 무작위로 바꾼다고 보도되었습니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)). 나무가 너무 어둡게 보이지 않도록 최소 조도를 둔다는 내용도 같은 리포트에 있습니다. 원신 식생 셰이더 자체를 설명한 공식 자료나 역분석은 찾지 못했습니다.

**커뮤니티와 비HoYo 자료에서 배울 것.**

- 덤불은 카메라를 향하는 잎 카드를 흩뿌리고, Data Transfer 모디파이어로 원래 형태의 부드러운 노멀을 옮겨 **한 덩어리처럼** 셰이딩합니다. 셰이딩은 Diffuse BSDF → Shader to RGB → Color Ramp에 붓 터치 알파 텍스처입니다([커뮤니티] [Anime Foliage Pipeline](https://trungduyng.substack.com/p/tutorial-blender-anime-foliage-pipeline), [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender)). 애드온 없이 구형 노멀을 만드는 방법은 Normal Edit 모디파이어의 Radial 모드입니다([비HoYo 공식] [Blender 문서](https://docs.blender.org/manual/en/latest/modeling/modifiers/normals/normal_edit.html)).
- three.js에서는 정점 셰이더에서 잎 사각형마다 빌보드를 만들고 알파 테스트로 잎 모양을 내는 "fluffy tree" 기법이 있고([커뮤니티] [Michael Dougall](https://douges.dev/blog/threejs-trees-1)), 지브리풍 나무를 옮긴 [커뮤니티] [ghibli-style-shader](https://github.com/craftzdog/ghibli-style-shader)(MIT)가 있습니다.
- 풀은 `InstancedMesh`로 그리기 호출을 줄이고 `setColorAt`으로 포기마다 색조를 바꿉니다([비HoYo 공식] [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html), [scatter 예제](https://threejs.org/examples/webgl_instancing_scatter.html)). Blender 쪽 흩뿌리기는 Distribute Points on Faces의 Poisson Disk 모드가 고른 분포를 줍니다([비HoYo 공식] [Blender 문서](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/point/distribute_points_on_faces.html)).

**학습 성과.** 덤불·나무·풀·꽃을 각각 한 종 이상 만들고, 같은 3단 그림자 단계로 캐릭터 옆에 세웠을 때 따로 놀지 않는지 비교한다. 풀 1만·5만 포기에서 프레임 시간을 잰다.

**실습 산출물.**

- Blender: 노멀을 옮긴 덤불, 구형 노멀 나무, 풀·꽃 카드, Poisson Disk 흩뿌리기.
- three.js: 타일로 나눈 `InstancedMesh` 풀(정점 셰이더 바람, 포기별 색조), fluffy tree, 포기 수별 측정표.

**예상 소요.** 18시간.

- [ ] **덤불과 나무**: 노멀 전송, 구형 노멀, 덩어리 셰이딩
- [ ] **풀과 꽃 흩뿌리기**: Poisson Disk, 포기별 색조
- [ ] **웹 식생**: 인스턴싱·바람·타일 분할, 포기 수별 측정

## M10: 스타일라이즈드 소품과 건축

> **강의 포스트:** [M10 실습 포스트](/2026/11/21/hoyo-style-m10-props-architecture.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 건물과 소품은 그 땅에 **누가, 어떻게 사는지**를 말합니다. 이 모듈은 세계관 질문에서 건축 언어를 정하고, 모듈식 키트로 집 몇 채를 조립하며, 재질을 공유해 비용을 줄입니다.

**공식에서 배울 것.**

- 스타레일의 선주 나부는 휘주(徽州) 건축의 요소로 배의 구역을 디자인했고, "장수하는 생명체가 이끄는 사회는 어떻게 자신을 표현할까"라는 질문에서 출발했습니다([공식·보도] [Siliconera](https://www.siliconera.com/honkai-star-rail-xianzhou-luofu-inspired-by-pre-qin-dynasty-myth-golden-era-sci-fi/), [ONE Esports](https://www.oneesports.gg/honkai-star-rail/xianzhou-luofu-honkai-star-rail/)). 원본 공지는 [공식] [HoYoLAB](https://www.hoyolab.com/article/18334540)에 있으나 본문이 이미지라 텍스트로 확인하지 못했습니다.
- 원신의 침옥곡 건물은 실제 휘주 건축을 본떴고, 큰 폭포의 수력 승강기는 이동 수단을 겸합니다([공식·보도] [MoguLive](https://www.moguravr.com/?p=244414)). 폰타인 건물은 바로크 양식에 물·톱니바퀴·태엽을 섞었습니다([공식] [HoYoverse 보도자료](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta)). 폰타인은 초기 산업 시대 프랑스를 일부 참고하고 일상 속 태엽 장치를 시각적 표식으로 삼았습니다([공식·보도] [패미통 3주년 인터뷰](https://www.famitsu.com/news/202309/28318660.html)).
- ZZZ의 비디오 가게·오락실·CD 가게는 프로듀서의 어린 시절 기억에서 왔고 도시 생활 이야기를 받칩니다([공식·보도] [Siliconera](https://www.siliconera.com/new-eridu-in-zenless-zone-zero-is-a-melting-pot-of-species/)). 도시의 디테일은 "주민이 오늘 무엇을 할까"에서 나옵니다([공식·보도] [Game*Spark](https://www.gamespark.jp/article/2024/12/11/147674.html)).
- 공통 원칙은 M8과 같습니다. 현실 레퍼런스는 해체하고 다시 만듭니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)).

**공식 근거를 찾지 못한 것.** 호요버스가 모듈식 건축 키트를 쓴다는 공식 진술은 찾지 못했습니다. 이 모듈의 키트 방식은 일반적인 실시간 환경 제작 기법으로 소개합니다.

**비HoYo 자료에서 배울 것.** 같은 재질에 형태만 다른 소품이 많다면 `BatchedMesh`가 객체별 절두체 컬링과 함께 그리기 호출을 줄입니다([비HoYo 공식] [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html)).

**학습 성과.** 세계관 질문 세 개(누가 사는가, 무엇으로 짓는가, 무엇이 망가졌는가)에서 건축 언어를 정하고, 벽·지붕·창·문 모듈로 서로 다른 집 세 채를 조립한다. 소품 세트가 텍스처 아틀라스 하나와 재질 1~2개를 공유한다.

**실습 산출물.**

- Blender: 건축 언어 메모, 모듈식 건축 키트(격자 단위 통일), 소품 세트, 공유 텍스처 아틀라스.
- three.js: 키트로 조립한 마을 한 구역, `BatchedMesh`와 개별 메시의 그리기 호출 비교.

**예상 소요.** 20시간.

- [ ] **건축 언어**: 세계관 질문과 레퍼런스 해체 메모
- [ ] **모듈식 키트**: 격자 단위 벽·지붕·창·문, 집 세 채 조립
- [ ] **소품과 재질 공유**: 아틀라스, `BatchedMesh` 비교

## M11: 하늘·대기·시간대 조명과 후처리

> **강의 포스트:** [M11 실습 포스트](/2026/11/21/hoyo-style-m11-sky-atmosphere-time-of-day.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 같은 장소도 시간과 날씨에 따라 다르게 보여야 다시 걷고 싶어집니다. 이 모듈은 하늘·구름·안개·시간대 조명을 **시간 값 하나**로 묶고, 룩의 마지막 층인 후처리를 얹습니다.

**공식에서 배울 것.**

- 원신은 고정 광원 없이 24시간 주기를 따르며, 구름은 아티스트가 그린 실루엣과 키프레임 성장으로 만들어 그라디언트 맵과 림 하이라이트 맵으로 바꿉니다([공식·보도] [패미통](https://www.famitsu.com/news/202107/23228135.html)).
- 원신 콘솔판은 최대 8단 캐스케이드 그림자, 볼류메트릭 안개, 아티스트 조절을 위해 따로 레이마칭한 갓 레이, 반사 프로브와 3밴드 SH 프로브를 쓰고, 색 보정은 ACES 대신 **LUT**로 하며 톤 매핑의 색조 이동은 셰이더 트릭으로 흉내 냅니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)).
- 붕괴3rd는 다층 블룸, 육각 보케 DOF, 애니메이션풍 AO, 날씨와 8종 템플릿 구름 셰이딩을 소개합니다([공식] [Unite Tokyo 2018 슬라이드](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd)).

**커뮤니티와 비HoYo 자료에서 배울 것.**

- 원신 땅 위를 지나는 구름 그림자는 하늘의 구름이 아니라 지도 위를 흐르는 **어두운 노이즈 텍스처**라는 관찰이 있습니다. 게임 화면 관찰에서 나온 추정입니다([커뮤니티] [Stylized Station 스레드](https://threadreaderapp.com/thread/1659208008491208704.html)).
- 원신 로그인 화면 재현은 UV 높이에 따른 세 색 그라디언트 하늘, `THREE.Fog`와 높이에 따른 노이즈 안개, 블룸과 ACES Filmic 톤 매핑을 씁니다([커뮤니티] [Juejin 원문](https://juejin.cn/post/7290157103674032182)). 이 글이 재현한 저장소에는 게임 리소스로 보이는 모델·텍스처가 들어 있으므로 링크하지 않고, 글의 설명만 참고합니다. 스타레일 재현 프로젝트도 커스텀 블룸·톤 매핑을 룩의 일부로 다룹니다([커뮤니티] [StarRailNPRShader 문서](https://srshader.stalomeow.com/latest/)).
- three.js의 [Sky](https://threejs.org/docs/pages/Sky.html)는 물리 기반(Preetham) 하늘이고, Blender의 [Sky Texture](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/sky.html)도 Preetham 모델을 제공하므로 두 도구의 하늘을 맞춰 볼 수 있습니다. 툰 하늘은 보통 이것을 그라디언트 셰이더로 바꿉니다. 안개는 [Fog](https://threejs.org/docs/pages/Fog.html)(선형)와 [FogExp2](https://threejs.org/docs/pages/FogExp2.html)(지수), 넓은 지형의 그림자는 [CSM](https://threejs.org/docs/pages/CSM.html)으로 시작합니다(모두 [비HoYo 공식]).

<figure class="post-figure">
<svg role="img" aria-label="시간 값 하나가 바꾸는 것. 이 커리큘럼의 설계이며 공식 규칙이 아니다. 맨 위 시간 슬라이더에는 아침, 낮, 저녁, 밤 눈금이 있다. 슬라이더에서 내려온 한 줄기가 다섯 항목으로 갈라진다. 1 태양 방향과 색: 그림자 방향과 빛의 색. 2 하늘 그라디언트 3색: 위, 중간, 지평선. 3 안개 색과 거리: 먼 곳을 덮는 색과 시작 거리. 4 환경광: 그림자 쪽의 밝기와 색. 5 캐릭터 램프 행: 낮용 행과 밤용 행을 바꾸며, 행 구성은 커뮤니티 추정이다. 각 항목 오른쪽에는 아침과 저녁 두 열의 작은 색 칩이 있어 같은 항목이 시간에 따라 다른 값을 갖는다는 것을 보여 준다. 같은 줄기가 맨 아래 후처리 층에도 닿는다. 후처리는 블룸, 톤 매핑, LUT이고 장면 전체 위에 얹는 마지막 층이다." viewBox="0 0 320 500" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>시간 값 하나가 바꾸는 것 — 태양·하늘·안개·환경광·램프 행, 그리고 후처리 (이 커리큘럼의 설계)</title>
  <defs>
    <marker id="hoyo-tod-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">시간 값 하나가 바꾸는 것</text>
  <rect x="50" y="32" width="220" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="160" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">이 커리큘럼의 설계 · 공식 규칙 아님</text>
  <!-- time slider -->
  <rect x="12" y="60" width="296" height="58" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.6"/>
  <text x="22" y="78" font-size="12" font-weight="700" fill="currentColor">시간 슬라이더 t</text>
  <line x1="40" y1="92" x2="280" y2="92" stroke="currentColor" stroke-width="3" stroke-linecap="round"/>
  <g stroke="currentColor" stroke-width="1.6">
    <line x1="60" y1="87" x2="60" y2="97"/>
    <line x1="126" y1="87" x2="126" y2="97"/>
    <line x1="194" y1="87" x2="194" y2="97"/>
    <line x1="260" y1="87" x2="260" y2="97"/>
  </g>
  <circle cx="194" cy="92" r="7" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.4"/>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="60" y="112" font-weight="700">아침</text>
    <text x="126" y="112">낮</text>
    <text x="194" y="112" font-weight="700">저녁</text>
    <text x="260" y="112">밤</text>
  </g>
  <!-- trunk: one value fans out to every row -->
  <line x1="24" y1="118" x2="24" y2="453" stroke="currentColor" stroke-width="2.4"/>
  <g stroke="currentColor" stroke-width="1.8" marker-end="url(#hoyo-tod-arrow)">
    <line x1="24" y1="170" x2="35" y2="170"/>
    <line x1="24" y1="220" x2="35" y2="220"/>
    <line x1="24" y1="270" x2="35" y2="270"/>
    <line x1="24" y1="320" x2="35" y2="320"/>
    <line x1="24" y1="377" x2="35" y2="377"/>
    <line x1="24" y1="453" x2="35" y2="453"/>
  </g>
  <!-- column heads -->
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="228" y="140">아침</text>
    <text x="280" y="140">저녁</text>
  </g>
  <!-- rows -->
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2">
    <rect x="36" y="148" width="272" height="44" rx="4"/>
    <rect x="36" y="198" width="272" height="44" rx="4"/>
    <rect x="36" y="248" width="272" height="44" rx="4"/>
    <rect x="36" y="298" width="272" height="44" rx="4"/>
    <rect x="36" y="348" width="272" height="58" rx="4"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="46" y="167">태양 방향 · 색</text>
    <text x="46" y="217">하늘 그라디언트 3색</text>
    <text x="46" y="267">안개 색 · 거리</text>
    <text x="46" y="317">환경광</text>
    <text x="46" y="367">캐릭터 램프 행</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="46" y="184">그림자 방향과 빛의 색</text>
    <text x="46" y="234">위 · 중간 · 지평선</text>
    <text x="46" y="284">먼 곳을 덮는 색과 시작 거리</text>
    <text x="46" y="334">그림자 쪽의 밝기와 색</text>
    <text x="46" y="384">낮용 행 ↔ 밤용 행</text>
  </g>
  <text x="46" y="399" font-size="11" fill="var(--text-light)">행 구성은 커뮤니티 추정</text>
  <!-- chip frames -->
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1" stroke-opacity="0.6">
    <rect x="208" y="156" width="40" height="28" rx="2"/><rect x="260" y="156" width="40" height="28" rx="2"/>
    <rect x="208" y="206" width="40" height="28" rx="2"/><rect x="260" y="206" width="40" height="28" rx="2"/>
    <rect x="208" y="256" width="40" height="28" rx="2"/><rect x="260" y="256" width="40" height="28" rx="2"/>
    <rect x="208" y="306" width="40" height="28" rx="2"/><rect x="260" y="306" width="40" height="28" rx="2"/>
    <rect x="208" y="363" width="40" height="28" rx="2"/><rect x="260" y="363" width="40" height="28" rx="2"/>
  </g>
  <!-- 1 sun: low in the east (morning) vs low in the west (evening) -->
  <line x1="210" y1="178" x2="246" y2="178" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
  <circle cx="217" cy="170" r="5" fill="var(--gold)"/>
  <line x1="221" y1="172" x2="236" y2="178" stroke="var(--gold)" stroke-width="1.6"/>
  <line x1="262" y1="178" x2="298" y2="178" stroke="currentColor" stroke-width="1" stroke-opacity="0.6"/>
  <circle cx="291" cy="172" r="5" fill="var(--accent-color)"/>
  <line x1="287" y1="174" x2="272" y2="178" stroke="var(--accent-color)" stroke-width="1.6"/>
  <!-- 2 sky: three stacked bands -->
  <rect x="209" y="207" width="38" height="9" fill="var(--bg-panel)"/>
  <rect x="209" y="216" width="38" height="8" fill="var(--gold)" fill-opacity="0.35"/>
  <rect x="209" y="224" width="38" height="9" fill="var(--gold)" fill-opacity="0.75"/>
  <rect x="261" y="207" width="38" height="9" fill="currentColor" fill-opacity="0.35"/>
  <rect x="261" y="216" width="38" height="8" fill="var(--accent-color)" fill-opacity="0.45"/>
  <rect x="261" y="224" width="38" height="9" fill="var(--gold)" fill-opacity="0.8"/>
  <!-- 3 fog: far hill veiled by a tinted layer -->
  <path d="M209,283 L222,266 L234,276 L247,262 L247,283 Z" fill="currentColor" fill-opacity="0.45"/>
  <rect x="209" y="257" width="38" height="26" fill="var(--bg-panel)" fill-opacity="0.55"/>
  <path d="M261,283 L274,266 L286,276 L299,262 L299,283 Z" fill="currentColor" fill-opacity="0.45"/>
  <rect x="261" y="257" width="38" height="26" fill="var(--accent-color)" fill-opacity="0.3"/>
  <!-- 4 ambient: ball whose shadow side takes the ambient tint -->
  <circle cx="228" cy="320" r="10" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <path d="M228,310 A10,10 0 0 0 228,330 Z" fill="var(--gold)" fill-opacity="0.55"/>
  <circle cx="280" cy="320" r="10" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <path d="M280,310 A10,10 0 0 1 280,330 Z" fill="currentColor" fill-opacity="0.35"/>
  <!-- 5 ramp row: a stepped strip -->
  <rect x="211" y="370" width="11" height="14" fill="var(--gold)" fill-opacity="0.85"/>
  <rect x="222" y="370" width="11" height="14" fill="var(--gold)" fill-opacity="0.5"/>
  <rect x="233" y="370" width="12" height="14" fill="var(--bg-panel)"/>
  <rect x="263" y="370" width="11" height="14" fill="currentColor" fill-opacity="0.55"/>
  <rect x="274" y="370" width="11" height="14" fill="var(--accent-color)" fill-opacity="0.45"/>
  <rect x="285" y="370" width="12" height="14" fill="var(--bg-panel)"/>
  <!-- post layer -->
  <text x="40" y="424" font-size="11" fill="var(--text-light)">그 위에 얹는 마지막 층</text>
  <rect x="36" y="430" width="272" height="46" rx="4" fill="var(--bg-sunken)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="46" y="449" font-size="12" font-weight="700" fill="currentColor">후처리 층</text>
  <text x="46" y="466" font-size="11" fill="currentColor">블룸 · 톤 매핑 · LUT</text>
  <text x="298" y="466" text-anchor="end" font-size="11" fill="var(--text-light)">장면 전체에 적용</text>
</svg>
<figcaption>이 커리큘럼의 설계이며 공식 규칙이 아니다. 시간 슬라이더 값 하나가 태양·하늘·안개·환경광·캐릭터 램프 행과 후처리를 함께 바꾼다. 아침·저녁 칩은 색 대비만 보여 주는 예시다.</figcaption>
</figure>

**학습 성과.** 아침·낮·저녁·밤 네 시간대에서 태양·하늘·안개·환경광·캐릭터 램프 행을 시간 값 하나로 함께 바꾸고, 블룸·톤 매핑·LUT·안개를 켜고 끈 비교로 각 효과의 역할을 설명한다.

**실습 산출물.**

- Blender: 같은 장면·같은 카메라의 시간대 4종 렌더(Sky Texture와 그라디언트 하늘 비교).
- three.js: 그라디언트 하늘 셰이더, 높이 안개, 흐르는 노이즈 구름 그림자, 시간 슬라이더 시스템, `EffectComposer` 블룸·톤 매핑·LUT.

**예상 소요.** 18시간.

- [ ] **하늘과 구름**: 그라디언트 하늘, 구름 그림자 노이즈
- [ ] **시간대 시스템**: 시간 값 하나로 묶은 태양·안개·환경광·램프 행
- [ ] **후처리**: 블룸·톤 매핑·LUT, 효과별 켜고 끈 비교와 프레임 시간

## M12: 월드 스트리밍·LOD와 웹 성능

> **강의 포스트:** [M12 실습 포스트](/2026/11/21/hoyo-style-m12-world-streaming-lod-performance.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 넓은 월드를 휴대폰 브라우저에 넣는 일은 **무엇을 언제 불러오고 버릴지** 정하는 일입니다. 이 모듈은 월드를 구간으로 나누고, 거리별 LOD와 인스턴싱·배칭, 지오메트리·텍스처 압축을 적용한 뒤, 같은 경로를 걸으며 전후를 측정합니다.

**공식에서 배울 것.** 원신은 PS5의 SSD를 쓰도록 **파일 로딩 시스템을 직접 만들고** 그래픽 라이브러리를 새로 썼으며([공식·보도] [Wccftech](https://wccftech.com/genshin-impact-native-4k-ps5-gameplay-footage-qingyun-peak-remade/)), PS5용으로 더 높은 해상도의 텍스처와 다시 만든 지역을 넣었습니다([공식·보도] [ASCII](https://weekly.ascii.jp/elem/000/004/052/4052594/)). 플랫폼마다 에셋 등급을 나누는 생각은 웹의 품질 단계와 같습니다. 3주년 인터뷰는 동적 리소스 로딩으로 같은 성능에서 더 풍부한 화면을 낸다고 말하고([공식·보도] [패미통](https://www.famitsu.com/news/202309/28318660.html)), AI 발표는 월드가 커져도 NavMesh 저장 공간과 메모리를 줄이는 경로 탐색 서비스를 다룹니다([공식] [GDC Vault](https://gdcvault.com/play/1026968)). 모바일 오픈 월드의 스트리밍·LOD 방식을 설명한 공식 자료는 찾지 못했습니다.

**비HoYo 공식 자료에서 배울 것.** 아래는 모두 three.js·Blender·도구의 공식 문서입니다.

- 거리별 메시 교체는 [LOD](https://threejs.org/docs/pages/LOD.html)의 `addLevel`로, 같은 재질의 다른 형태는 [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html)로, 같은 형태의 대량 배치는 [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html)로 합니다. 큰 `InstancedMesh` 하나는 경계 구(bounding sphere) 하나로 컬링되므로 풀은 타일로 나눠야 화면 밖 타일이 빠집니다([Object3D.frustumCulled](https://threejs.org/docs/pages/Object3D.html)).
- [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)는 Draco·meshopt 지오메트리 압축과 KTX2(Basis Universal) 텍스처, GPU 인스턴싱 확장을 읽고, [KTX2Loader](https://threejs.org/docs/pages/KTX2Loader.html)는 텍스처를 GPU 압축 형식으로 바꿔 올립니다.
- 압축과 LOD 생성은 [glTF-Transform](https://gltf-transform.dev/cli)(`optimize`, `simplify`, `instance`, `etc1s`·`uastc`)이나 [gltfpack](https://meshoptimizer.org/gltf/)(`-si` 단순화, `-tc` KTX2)로 자동화합니다([비HoYo 공식]). Blender glTF 내보내기의 GPU Instances 옵션은 흩뿌린 식생을 `EXT_mesh_gpu_instancing`으로 내보냅니다([Blender 4.2 문서](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)).

**학습 성과.** 지역을 3~5개 구간으로 나눠 경계에 다가갈 때 다음 구간을 불러오고 떠난 구간을 해제하며, LOD·인스턴싱·배칭·압축을 하나씩 적용한 전후의 그리기 호출·삼각형 수·GPU 메모리·로딩 시간·프레임 시간을 같은 경로에서 측정한다.

**실습 산출물.**

- Blender: 구간별 컬렉션, 나무·바위 LOD 2~3단계, GPU 인스턴싱 내보내기 설정.
- three.js: 구간 로더(불러오기·해제·실패 시 되돌리기), glTF-Transform 또는 gltfpack 압축 스크립트, 모바일 실기기 측정표와 품질 단계(낮음·보통·높음).

**예상 소요.** 18시간.

- [ ] **구간 분할과 로딩**: 경계 기준 불러오기·해제
- [ ] **LOD·인스턴싱·배칭**: 거리별 교체, 타일 풀, 소품 배칭
- [ ] **압축과 실기기 측정**: Draco·meshopt·KTX2, 같은 경로의 전후 측정표

## M13: 캡스톤: 오리지널 캐릭터가 걷는 작은 지역

> **강의 포스트:** [M13 실습 포스트](/2026/11/21/hoyo-style-m13-capstone.html)에서 이 모듈의 개념 설명, Blender·three.js 실습 코드, 산출물 체크리스트를 이어서 다룹니다.

**목표.** 두 트랙을 한 장면으로 합칩니다. **오리지널 캐릭터 한 명이 직접 설계한 작은 지역을 걸어 랜드마크까지 가는 웹 장면**을 완성합니다. 게임 에셋이나 추출 모델은 쓰지 않습니다.

**완료 기준.**

- 캐릭터는 직접 모델링·리깅했고, glTF 하나로 three.js에서 스킨과 모프 타깃이 동작한다. 빛을 한 바퀴 돌려도 얼굴 그림자가 무너지지 않는다.
- 지역은 M7의 동선도를 따르고, 시작점에서 랜드마크까지 지도 없이 걸어갈 수 있다. 처음 해 보는 사람 한 명에게 걷게 하고 헤맨 지점을 기록했다.
- 지형·식생·건물·하늘이 캐릭터와 같은 3단 그림자 단계(월드는 M5 기본 단계의 gradientMap, 캐릭터는 M3 램프)와 외곽선 규칙으로 칠해져 한 그림으로 보인다.
- 시간대 슬라이더로 조명·하늘·안개·후처리가 함께 바뀐다.
- 구간 로딩과 LOD가 동작하고, 데스크톱과 모바일 실기기에서 같은 경로를 걸은 측정표(프레임 시간, 그리기 호출, 삼각형 수, 로딩 시간)를 남겼다.
- 모든 외부 자료의 출처와 라이선스를 README에 적었다.

**실습 산출물.**

- Blender: 완성 캐릭터, 지형·식생·건축 키트, 구간별 컬렉션, 내보내기 스크립트.
- three.js: 배포한 웹 장면(정적 호스팅), 조작은 이동·카메라·시간대 슬라이더, 측정 보고서와 회고.

**예상 소요.** 40시간.

- [ ] **에셋 완성**: 캐릭터와 지역 에셋, 내보내기·압축 스크립트
- [ ] **장면 조립**: 셰이더·조명·후처리·애니메이션·구간 로딩 통합
- [ ] **배포와 측정 보고서**: 플레이 테스트 기록, 두 기기 측정표, 출처·라이선스, 회고

## 후속 세부 커리큘럼 제안

이 오버뷰의 각 구간을 깊게 파는 별도 시리즈 후보입니다. 캐릭터와 월드를 같은 비중으로 나눴고, 각 트랙 안의 순서는 의존 관계를 따랐습니다.

**캐릭터 트랙**

- F1 **Stylized-Character-Modeling**: 애니메이션풍 얼굴·몸·손의 토폴로지, 실루엣 중심 모델링, 의상 레이어 분리를 Blender에서 캐릭터 두 명으로 반복합니다.
- F2 **Rigging-and-Facial-Expression**: Rigify와 커스텀 뼈대, 웨이트 페인팅, 표정 셰이프 키 세트와 관절 보정 셰이프 키, glTF 왕복 검증을 다룹니다.
- F3 **Toon-Shader-Lab-threejs**: `MeshToonMaterial`에서 MToon, 직접 쓴 GLSL·TSL 셰이더까지 램프·라이트맵·림·매트캡을 단계별로 구현합니다.
- F4 **SDF-Face-Shadow-Pipeline**: 마스크 그리기, Python SDF 굽기, Blender·three.js 셰이더 적용까지 얼굴 그림자 하나만 끝까지 팝니다.
- F5 **Outline-Techniques**: inverted hull, 평균 노멀 굽기, 화면 두께 보정, 깊이·노멀 후처리 외곽선, 안쪽 선을 비교합니다.
- F6 **Stylized-Hair**: 덩어리 머리 모델링, 엔젤 링 하이라이트, 이방성 반사, spring bone 2차 움직임을 다룹니다.
- F7 **Character-Animation-for-Web**: 손키 애니메이션 원리, 클립 설계, 리타기팅, 표정 애니메이션, 웹 재생을 다룹니다.

**월드 트랙**

- F8 **Level-Design-for-Exploration**: 동선도, 그레이박스, 랜드마크와 시야선, 허브 레이아웃, 플레이 테스트로 "지도 없이 길 찾기"를 검증합니다.
- F9 **Stylized-Terrain-and-Landscape**: 레퍼런스 해체, 지형 메시와 절벽·바위 모듈, 물가·툰 물, 레이어와 색조 함수를 쓰는 지형 셰이더를 다룹니다.
- F10 **Stylized-Foliage**: 덤불·나무의 노멀 전송, 잎 카드와 빌보드, 인스턴싱한 풀과 바람, 식생 LOD를 다룹니다.
- F11 **Stylized-Architecture-and-Props**: 세계관 질문에서 건축 언어 정하기, 격자 단위 모듈 키트, 소품 아틀라스와 재질 공유, 배칭을 다룹니다.
- F12 **Sky-Atmosphere-and-Time-of-Day**: 그라디언트 하늘, 구름과 구름 그림자, 높이 안개, 시간대 조명 시스템, 블룸·톤 매핑·LUT, 날씨를 다룹니다.
- F13 **Web-World-Streaming-and-Performance**: 구간 로딩과 해제, LOD·인스턴싱·배칭, Draco·meshopt·KTX2 압축, 모바일 실기기 측정과 품질 단계를 다룹니다.

**공통**

- F14 **Blender-Python-Asset-Pipeline**: Blender Python으로 모델 검사(삼각형 수, UV, 웨이트, 셰이프 키), 버전 명명, glTF 내보내기와 압축, 비교 렌더 자동화를 만듭니다.

## 핵심 포인트

- **공식과 추정을 나눠 읽습니다.** 호요버스가 공개한 렌더링 기술 자료는 세 개의 발표가 거의 전부이고, 라이트맵 채널이나 램프 행 같은 세부는 커뮤니티의 시각적 추정입니다.
- **캐릭터와 월드는 다르게 칠합니다.** 원신은 캐릭터를 장면의 스타일 기준으로 삼고 별도 패스로 렌더링한다고 보도되었습니다([공식·보도] M0). 월드가 PBR 기반 스타일라이즈드 렌더링에 가깝다는 구분은 이 커리큘럼의 해석입니다.
- **그림은 텍스처에 있습니다.** 이 커리큘럼에서는 그림자 색을 램프에, 그림자 성향을 라이트맵에, 얼굴 그림자를 SDF 맵에 직접 그려 넣습니다. 램프는 [공식] 발표에 나오고, 라이트맵 채널 해석과 SDF 얼굴 맵은 [커뮤니티] 추정입니다(M3).
- **월드는 걷기부터 설계합니다.** 원신은 탐험을 게임플레이의 핵심으로 두고 랜드마크를 첫 목적지로 제안하며([공식·보도] M7), 지형을 "모든 내용을 받치는 기반"이라고 부릅니다([공식] M8). 칠하기 전에 그레이박스에서 길·랜드마크·시야를 확인합니다.
- **레퍼런스는 해체하고 다시 만듭니다.** 장가계·계림·휘주 건축처럼 현실 레퍼런스는 공식 자료와 보도로 확인되지만, 제작진은 그것을 그대로 옮기지 않고 해체해 다시 만든다고 말합니다([공식·보도] M8, M10).
- **월드의 비용은 수에서 나옵니다.** 풀·나무·소품은 인스턴싱·배칭·LOD·압축으로 줄이고, 구간 단위로 불러오고 버리며, 실기기에서 같은 경로를 걸어 측정합니다.
- **움직임은 glTF가 아는 방식으로 만듭니다.** 뼈대·웨이트·셰이프 키로 만든 움직임만 three.js로 그대로 넘어갑니다.
- **에셋은 직접 만듭니다.** 추출 모델을 전제로 한 팬 셰이더는 기법 문서로만 읽고, 실습은 오리지널 캐릭터와 공개 표준으로 합니다.

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 문서**

1. Haoyu Cai, ['Genshin Impact': Crafting an Anime Style Open World](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an), GDC 2021. [녹화](https://www.youtube.com/watch?v=-JFyAdI_rO8), [GDC 소개 글](https://gdconf.com/news/learn-about-making-genshin-impacts-open-world-gdc-2021)
2. Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020(Unity Japan 일본어판). [녹화](https://www.youtube.com/watch?v=St1VqOctvnY)
3. Jack He, [『崩壊3rd』開発者が語るアニメ風レンダリングの極意](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), Unite Tokyo 2018. [녹화](https://www.youtube.com/watch?v=ZpWsinhPFLM)
4. Shuo Xu, ['Genshin Impact': Building a Scalable AI System](https://gdcvault.com/play/1026968), GDC 2021
5. Terry Li, ['Genshin Impact': Creating Time-Limited Open Worlds for Summer Events](https://gdcvault.com/play/1034374/-Genshin-Impact-Creating-Time), GDC 2024
6. Chengnan An, ['Honkai: Star Rail': Reimagining RPGs for Mass Audiences and Broad Appeal](https://gdcvault.com/play/1035480/-Honkai-Star-Rail-Reimagining), GDC 2025(게임 디자인 발표, 아트 내용 없음)
7. [Honkai: Star Rail Fan Creations Guide v1.0](https://www.hoyolab.com/article/17883171), [원신 법률 FAQ](https://www.hoyolab.com/article/143098), HoYoLAB

**[공식] 공식 YouTube 채널과 영상**

- 채널: [Genshin Impact](https://www.youtube.com/@GenshinImpact), [Honkai: Star Rail](https://www.youtube.com/@HonkaiStarRail), [Zenless Zone Zero](https://www.youtube.com/@ZZZ_Official), [HoYoverse](https://www.youtube.com/@HoYoverse), [HOYO-MiX](https://www.youtube.com/@HOYOMiX)
- 캐릭터 제작: [Luna IV 캐릭터 제작 비하인드](https://www.youtube.com/watch?v=PdVijhI9bK0), [운근 제작 비하인드](https://www.youtube.com/watch?v=thdCksamSog), [가명 제작 비하인드](https://www.youtube.com/watch?v=gu1Dc_9WyAg), [아즈다하 제작 비하인드](https://www.youtube.com/watch?v=fwOlW3ndDa8), [레미엘 디자인 ZTALK](https://www.youtube.com/watch?v=ZDF7WGT6VZs)
- 지역 제작: [드래곤스파인](https://www.youtube.com/watch?v=u8kzvjRDGOM), [노드크라이](https://www.youtube.com/watch?v=NbDXwuUWxhY), [스네즈나야](https://www.youtube.com/watch?v=2iu7xGqiNzM), [페나코니](https://www.youtube.com/watch?v=5yw_ctOEnTE), [앰포리어스](https://www.youtube.com/watch?v=vIgW7F7R878)
- 연출·애니메이션: [ZZZ 스토리 연출 ZTALK](https://www.youtube.com/watch?v=RC4XoA7dhf0)
- 플랫폼 이식: [원신 PS4 비하인드](https://www.youtube.com/watch?v=77CyEUZrgSU), [원신 PS5](https://www.youtube.com/watch?v=56kD6AC6SlE), [스타레일 PS5 개발자 인터뷰](https://www.youtube.com/watch?v=cL0sWy8aRB8)
- 음악 제작(룩과 무관, 파이프라인 맥락): [원신 OST 비하인드](https://www.youtube.com/watch?v=NWttfnCIX5E), [리월 음악 제작](https://www.youtube.com/watch?v=pFrKZxStL_U), [스타레일 Song of Distant Planet Vol.1](https://www.youtube.com/watch?v=t5-cpIPT58I), [ZZZ Sān-Z 음악 제작](https://www.youtube.com/watch?v=4_9WPTMSRqs)

**[공식·보도] 발표·인터뷰 기사**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html), [원신 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html), [원신 3주년 인터뷰](https://www.famitsu.com/news/202309/28318660.html), [ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956)
- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰(Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html), [원신 공식 MMD 모델 약관 보도](https://www.gamespark.jp/article/2020/10/08/102819.html)
- Siliconera, [GDC 2021 캐릭터 디자인 보도](https://www.siliconera.com/genshin-impact-gdc-2021-character-designs/)
- 80.lv, [ZZZ 공식 MMD 모델 약관 보도](https://80.lv/articles/grab-official-zenless-zone-zero-mmd-models-for-free)
- AUTOMATON, [ZZZ 캐릭터 제작 방식 인터뷰](https://automaton-media.com/en/news/zenless-zone-zeros-flashy-character-designs-are-a-result-of-the-dev-team-not-wanting-to-settle-on-just-one-character-creation-method-it-would-only-limit-our-ability-to-create-intere/)

**[공식]·[공식·보도] 월드와 레벨 디자인** (공식: Bilibili 원신 공식, HoYoLAB 공식, HoYoverse 보도자료. 나머지는 공식·보도)

- 지형과 레퍼런스: [원신 장가계 편(Bilibili 공식)](https://www.bilibili.com/video/BV1B54y117Wn), [계림 편(HoYoLAB 공식)](https://www.hoyolab.com/article/96306), [폰타인 아트 전시 보도자료](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta), [Yahoo Gaming SEA, 레퍼런스의 해체와 재창조](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)
- 길 안내와 랜드마크: [AUTOMATON 폰타인 인터뷰](https://automaton-media.com/articles/interviewsjp/20230927-266033/), [Noisy Pixel 원신 인터뷰](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)
- 도시와 공간: [PCGamesN, ZZZ 뉴에리두](https://pcgamesn.com/zenless-zone-zero/preview), [Siliconera, 뉴에리두](https://www.siliconera.com/new-eridu-in-zenless-zone-zero-is-a-melting-pot-of-species/), [Inven Global, ZZZ 시즌 3](https://www.invenglobal.com/articles/21122/is-the-season-3-setting-an-airborne-classified-district-zenless-zone-zero-developer-interview-released), [Anime News Network, 스타레일 Chengnan An](https://animenewsnetwork.com/interview/2025-04-28/honkai-star-rail-lead-game-designer-chengnan-an-on-creating-an-immersive-world/.223853), [Gaming Age](https://gaming-age.com/2025/04/a-chat-with-honkai-star-rails-lead-game-designer-chengnan-an/amp), [Yahoo Gaming SEA, 스타레일 1주년](https://malaysia.news.yahoo.com/honkai-star-rail-developers-reflect-on-games-successful-first-year-from-interacting-with-trash-cans-to-qingques-work-to-live-attitude-133037876.html)
- 건축: [Siliconera, 선주 나부](https://www.siliconera.com/honkai-star-rail-xianzhou-luofu-inspired-by-pre-qin-dynasty-myth-golden-era-sci-fi/), [ONE Esports, 선주 나부](https://www.oneesports.gg/honkai-star-rail/xianzhou-luofu-honkai-star-rail/), [MoguLive, 침옥곡](https://www.moguravr.com/?p=244414)
- 플랫폼과 로딩: [Wccftech, 원신 PS5](https://wccftech.com/genshin-impact-native-4k-ps5-gameplay-footage-qingyun-peak-remade/), [ASCII, 원신 PS5 인터뷰](https://weekly.ascii.jp/elem/000/004/052/4052594/)

**[커뮤니티] 역분석과 도구** (추출 에셋 전제 여부를 함께 표시)

- 분석 글: [원신 캐릭터 셰이더 분석 재현(Juejin 재게시)](https://juejin.cn/post/7207631397094948920), [Adrian Mendez 원신 셰이더 분석(Juejin 재게시)](https://juejin.cn/post/7206577654933569596), [techartnomad, 만화 얼굴 그림자 매핑 원리](https://techartnomad.tistory.com/124), [Yian Chen, Stylized Facial Shadow Workflow](https://sydianandrewchen.github.io/projects/3-stylized-facial-shadow-workflow), [cronrpc, Signed Distance Field](https://cronrpc.github.io/en/posts/signed-distance-field), [inpro, Unity URP 캐릭터 툰 셰이더 표현 기법](https://zenn.dev/inpro/articles/84a72e5ebe3c33), [lilToon SDF 얼굴 그림자 메모](https://scrapbox.io/onigiri-tiken/%E3%80%90Unity%E3%80%91%E3%82%B7%E3%82%A7%E3%83%BC%E3%83%80%E3%83%BC%EF%BC%9AlilToon%E3%81%A7SDF%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E9%A1%94%E5%BD%B1), [80.lv, UE5 원신풍 셰이더 브레이크다운(맵 직접 저작)](https://80.lv/articles/breakdown-setting-up-a-genshin-impact-style-shader-in-unreal-engine-5)
- Blender: [Artech's Whitespace, 지오메트리 노드 외곽선](https://19829984.github.io/tech_art/2023/03/02/GeonodeOutline.html), [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender), [Goo Engine](https://github.com/dillongoostudios/goo-engine)(추출 에셋 불필요)
- Blender, 추출 에셋 전제(기법 문서로만): [Blender-miHoYo-Shaders](https://github.com/festivize/Blender-miHoYo-Shaders), [Blender-StellarToon](https://github.com/festivities/Blender-StellarToon), [HoyoToon-Blender](https://github.com/Hoyotoon/HoyoToon-Blender), [Kythera's ZZZ Shader](https://github.com/Jideeh1/Kytheras-ZZZ-Shader), [StarRailNPRShader](https://github.com/stalomeow/StarRailNPRShader), [michael-gh1 애드온·설정 도구](https://github.com/michael-gh1/Addons-And-Tools-For-Blender-miHoYo-Shaders)
- three.js: [three-js-toon-shader](https://github.com/manbust/three-js-toon-shader), [ghibli-style-shader](https://github.com/craftzdog/ghibli-style-shader), [Toon water shader 포럼 글](https://discourse.threejs.org/t/toon-water-shader-with-depth-based-fog-and-intersection-foam/35978)
- 월드: [Level Design Postmortem: Sixth Street(전직 ZZZ 레벨 디자이너)](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-), [Kotaku, 수메르 탐험 설계 비평](https://kotaku.com/genshin-impact-hoyoverse-sumeru-3-0-botw-1849469550), [Blue Green Rock](https://gamesartist.co.uk/blue-green-rock), [Three.js Journey, Stylized Nature Scene](https://threejs-journey.com/lessons/webgpu-tsl/stylized-nature-scene), [Anime Foliage Pipeline](https://trungduyng.substack.com/p/tutorial-blender-anime-foliage-pipeline), [Creating fluffy trees with Three.js](https://douges.dev/blog/threejs-trees-1), [Stylized Station, 원신 구름 그림자 관찰](https://threadreaderapp.com/thread/1659208008491208704.html), [Juejin, three.js 원신 로그인 화면 재현(설명만 참고, 원본 저장소는 게임 리소스 포함)](https://juejin.cn/post/7290157103674032182)
- 기타 엔진: [Anime-style face shader(Godot)](https://godotshaders.com/shader/anime-style-face-shader/), [QuickSDFTool](https://github.com/yeczrtu/QuickSDFTool), [Anime Shading Plus 얼굴 그림자 맵 문서](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html), [Stylized Water Shader](https://ameye.dev/notes/stylized-water-shader)

**[비HoYo 공식] 도구와 표준 문서**

- three.js: [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [OutlineEffect 예제](https://threejs.org/examples/webgl_materials_toon.html), [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)
- VRM: [MToon 1.0 명세](https://github.com/vrm-c/vrm-specification/tree/master/specification/VRMC_materials_mtoon-1.0), [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)
- Blender: [Blender Studio, Cartoon Character Shading with Geometry Nodes](https://studio.blender.org/blog/cartoon-character-shading-with-geometry-nodes), [EEVEE NPR Prototype 피드백 글](https://forum.blender.org/t/eevee-npr-prototype-feedback/37098)
- three.js 월드: [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html), [scatter 예제](https://threejs.org/examples/webgl_instancing_scatter.html), [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html), [LOD](https://threejs.org/docs/pages/LOD.html), [Object3D.frustumCulled](https://threejs.org/docs/pages/Object3D.html), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [KTX2Loader](https://threejs.org/docs/pages/KTX2Loader.html), [Sky](https://threejs.org/docs/pages/Sky.html), [Fog](https://threejs.org/docs/pages/Fog.html), [FogExp2](https://threejs.org/docs/pages/FogExp2.html), [CSM](https://threejs.org/docs/pages/CSM.html), [지형 예제](https://threejs.org/examples/webgl_geometry_terrain.html)
- 압축 도구: [glTF-Transform CLI](https://gltf-transform.dev/cli), [gltfpack](https://meshoptimizer.org/gltf/)
- Blender 월드: [Normal Edit 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/normals/normal_edit.html), [Distribute Points on Faces](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/point/distribute_points_on_faces.html), [Sky Texture](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/sky.html), [glTF 내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)
- Unity: [Unity Toon Shader](https://github.com/Unity-Technologies/com.unity.toonshader), [UTS 엔젤 링(머리카락 하이라이트) 문서](https://docs.unity3d.com/Packages/com.unity.toonshader@0.13/manual/AngelRing.html)
- Arc System Works: [Guilty Gear Toon Line Control Techniques](https://www.docswell.com/s/ASW_Academy/5LVY67-GG-Toonline-Eng), [GDC 2015 GuiltyGearXrd's Art Style](https://gdcvault.com/play/1022031/GuiltyGearXrd-s-Art-Style-The)

**찾지 못한 것.** 원신의 레벨 디자인 규칙과 일곱 신상·순간이동 포인트를 시선 기준점으로 쓰는 원칙, 상호작용 오브젝트의 색 규칙, 모듈식 건축 키트에 대한 공식 진술, 원신 식생·하늘 셰이더의 역분석, 모바일 오픈 월드 스트리밍·LOD에 대한 공식 설명, 리월 잔도 설계를 다룬 원신 공식 개발자 공지 본문(페이지가 비어 있음), 스타레일·ZZZ의 렌더링을 다룬 공식 기술 발표, CEDEC의 호요버스 세션, 공개된 호요버스 기술 블로그, 공식 MMD 모델 약관의 1차 원문, 원신 캐릭터 셰이더의 three.js 이식 구현, ZZZ 캐릭터 렌더링 전용 커뮤니티 분석, 원신 블룸·톤 매핑 곡선의 역분석.

## 결론

공식 발표가 보여 주는 HoYo 룩의 원칙은 **그림으로 정한 것을 데이터로 담고 셰이더가 그것을 읽게 만드는 것**입니다. 램프와 정점 색으로 정하는 외곽선 두께는 [공식] 발표에 나오고, 라이트맵 채널과 SDF 얼굴 맵은 [커뮤니티] 역분석의 추정입니다. 이 커리큘럼은 그 원칙을 따라 그림자 색은 램프에, 얼굴 그림자는 SDF 맵에, 외곽선 두께는 정점 색에 그려 넣습니다. 월드도 같은 방식입니다. 길과 랜드마크를 먼저 걸어 보고, 지형은 레이어를 늘리지 않고 색조 함수로 색을 바꾸며([공식·보도] M8), 시간대는 시간 값 하나에 담습니다. 이 커리큘럼은 공식과 추정을 구분해 읽으며, 오리지널 캐릭터 한 명과 그가 걷는 작은 지역 하나를 Blender에서 만들고 three.js로 돌려 봅니다. M13을 마쳤을 때 빛을 한 바퀴 돌려도 무너지지 않는 얼굴과 지도 없이 찾아가는 랜드마크를 **내 파일과 내 셰이더의 특정 줄을 가리키며** 설명할 수 있다면, 이 시리즈의 질문에 답한 것입니다.

### 다음 학습 (Next Learning)

- [M0 · HoYo 아트 디렉션과 파이프라인](/2026/11/21/hoyo-style-m0-art-direction-pipeline.html): 시리즈의 첫 실습 포스트. 이후 M1~M13 포스트가 순서대로 이어집니다
- [후속 세부 커리큘럼 제안](#후속-세부-커리큘럼-제안)의 Toon-Shader-Lab-threejs, SDF-Face-Shadow-Pipeline (시리즈 예정)
- [Mini GPT From Scratch Curriculum](/2026/11/17/mini-gpt-from-scratch-curriculum.html): 같은 "직접 만들어 보며 설명할 수 있게 되기" 방식으로 설계한 프로젝트형 커리큘럼
