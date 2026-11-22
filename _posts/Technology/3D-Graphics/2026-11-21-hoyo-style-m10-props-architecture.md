---
layout: post
title: "HoYo-Style 3D M10: 스타일라이즈드 소품과 건축"
date: 2026-11-21 00:11:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, props, modular-kit, batching]
published: true
excerpt: "세계관 질문 세 개(누가 사는가, 무엇으로 짓는가, 무엇이 망가졌는가)로 건축 언어를 정하고, 2 m 격자 모듈 키트를 Blender Python으로 생성해 집 세 채를 조립한 뒤, three.js에서 개별 메시와 BatchedMesh의 그리기 호출을 비교합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="언덕 아래 작은 바닷가 마을. 2 m 격자가 그어진 땅 위에 같은 벽, 창, 문, 지붕 조각을 다르게 조합한 집 세 채가 서 있다. 왼쪽은 가로 세 칸 단층인 어부 집으로 가운데 칸에 문, 양옆 칸에 창이 있다. 가운데는 가로 두 칸 단층인 대장간으로 지붕 한 칸이 무너져 서까래가 드러나고 기와 조각이 땅에 떨어져 있다. 오른쪽은 가로 네 칸 2층인 촌장 집이다. 집 앞에는 상자와 통이 놓여 있다. 오른쪽 위에는 4x4 아틀라스 한 장이 떠 있고, 아래 줄에 벽, 창 벽, 문, 지붕 타일, 그 위 줄에 박공, 상자, 통 타일이 칠해져 있다. 촌장 집의 지붕과 창, 그리고 상자에서 각자의 타일로 가는 가는 점선이 이어진다." viewBox="0 0 320 232" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>같은 조각, 다른 조합: 2 m 격자 위의 집 세 채와 아틀라스 한 장</title>
  <!-- hill behind the village -->
  <path d="M0,176 L0,128 Q60,64 150,112 Q210,142 320,96 L320,176 Z" fill="var(--orc-green)" fill-opacity="0.22"/>
  <!-- 2 m ground grid -->
  <rect x="0" y="176" width="320" height="24" fill="var(--bg-sunken)" fill-opacity="0.55"/>
  <g stroke="currentColor" stroke-opacity="0.28" stroke-width="1">
    <line x1="0" y1="188" x2="320" y2="188"/>
    <line x1="0" y1="200" x2="320" y2="200"/>
    <line x1="10" y1="176" x2="10" y2="200"/><line x1="30" y1="176" x2="30" y2="200"/><line x1="50" y1="176" x2="50" y2="200"/>
    <line x1="70" y1="176" x2="70" y2="200"/><line x1="90" y1="176" x2="90" y2="200"/><line x1="110" y1="176" x2="110" y2="200"/>
    <line x1="130" y1="176" x2="130" y2="200"/><line x1="150" y1="176" x2="150" y2="200"/><line x1="170" y1="176" x2="170" y2="200"/>
    <line x1="190" y1="176" x2="190" y2="200"/><line x1="210" y1="176" x2="210" y2="200"/><line x1="230" y1="176" x2="230" y2="200"/>
    <line x1="250" y1="176" x2="250" y2="200"/><line x1="270" y1="176" x2="270" y2="200"/><line x1="290" y1="176" x2="290" y2="200"/>
    <line x1="310" y1="176" x2="310" y2="200"/>
  </g>
  <line x1="0" y1="176" x2="320" y2="176" stroke="currentColor" stroke-width="1.4"/>
  <!-- fisher house: 3 cells, 1 floor, door in the middle cell -->
  <rect x="30" y="146" width="60" height="30" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <g stroke="currentColor" stroke-opacity="0.35" stroke-width="1"><line x1="50" y1="146" x2="50" y2="176"/><line x1="70" y1="146" x2="70" y2="176"/></g>
  <polygon points="26,146 36,132 84,132 94,146" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1"/>
  <g stroke="currentColor" stroke-opacity="0.5" stroke-width="1"><line x1="50" y1="132" x2="50" y2="146"/><line x1="70" y1="132" x2="70" y2="146"/></g>
  <rect x="36" y="154" width="8" height="12" fill="var(--steel)" fill-opacity="0.35" stroke="currentColor" stroke-width="1"/>
  <rect x="76" y="154" width="8" height="12" fill="var(--steel)" fill-opacity="0.35" stroke="currentColor" stroke-width="1"/>
  <rect x="55" y="154" width="10" height="22" fill="var(--primary-color)" fill-opacity="0.55" stroke="currentColor" stroke-width="1"/>
  <!-- smithy: 2 cells, 1 floor, one roof cell collapsed -->
  <rect x="130" y="146" width="40" height="30" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <line x1="150" y1="146" x2="150" y2="176" stroke="currentColor" stroke-opacity="0.35" stroke-width="1"/>
  <polygon points="126,146 136,132 150,132 150,146" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1"/>
  <polygon points="150,146 150,132 155,132 158,138 154,141 157,146" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1"/>
  <line x1="150" y1="132" x2="164" y2="132" stroke="currentColor" stroke-width="1.4"/>
  <line x1="157" y1="132" x2="165" y2="146" stroke="currentColor" stroke-width="1.2"/>
  <line x1="164" y1="132" x2="174" y2="146" stroke="currentColor" stroke-width="1.2"/>
  <g fill="var(--steel)" fill-opacity="0.75" stroke="currentColor" stroke-width="0.8">
    <polygon points="156,176 161,171 166,173 162,176"/>
    <polygon points="164,176 167,172 171,174 169,176"/>
  </g>
  <!-- elder house: 4 cells, 2 floors, door in cell 2 -->
  <rect x="190" y="116" width="80" height="60" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <line x1="190" y1="146" x2="270" y2="146" stroke="currentColor" stroke-opacity="0.5" stroke-width="1"/>
  <g stroke="currentColor" stroke-opacity="0.3" stroke-width="1"><line x1="210" y1="116" x2="210" y2="176"/><line x1="230" y1="116" x2="230" y2="176"/><line x1="250" y1="116" x2="250" y2="176"/></g>
  <polygon points="186,116 196,102 264,102 274,116" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1"/>
  <g stroke="currentColor" stroke-opacity="0.5" stroke-width="1"><line x1="210" y1="102" x2="210" y2="116"/><line x1="230" y1="102" x2="230" y2="116"/><line x1="250" y1="102" x2="250" y2="116"/></g>
  <g fill="var(--steel)" fill-opacity="0.35" stroke="currentColor" stroke-width="1">
    <rect x="196" y="124" width="8" height="12"/><rect x="216" y="124" width="8" height="12"/>
    <rect x="236" y="124" width="8" height="12"/><rect x="256" y="124" width="8" height="12"/>
    <rect x="196" y="154" width="8" height="12"/>
  </g>
  <rect x="235" y="154" width="10" height="22" fill="var(--primary-color)" fill-opacity="0.55" stroke="currentColor" stroke-width="1"/>
  <!-- props: crates and barrels -->
  <g fill="var(--primary-color)" fill-opacity="0.3" stroke="currentColor" stroke-width="1">
    <rect x="94" y="166" width="10" height="10"/><rect x="104" y="168" width="8" height="8"/><rect x="276" y="166" width="10" height="10"/>
  </g>
  <g stroke="currentColor" stroke-width="0.8"><line x1="94" y1="166" x2="104" y2="176"/><line x1="276" y1="166" x2="286" y2="176"/></g>
  <g fill="var(--primary-color)" fill-opacity="0.22" stroke="currentColor" stroke-width="1">
    <rect x="173" y="166" width="8" height="10" rx="2"/><rect x="181" y="166" width="8" height="10" rx="2"/>
  </g>
  <!-- 4x4 atlas, row 0 at the bottom (UV origin) -->
  <rect x="246" y="14" width="60" height="60" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <rect x="246" y="59" width="15" height="15" fill="var(--gold)" fill-opacity="0.22"/>
  <rect x="261" y="59" width="15" height="15" fill="var(--gold)" fill-opacity="0.4"/>
  <rect x="276" y="59" width="15" height="15" fill="var(--primary-color)" fill-opacity="0.55"/>
  <rect x="291" y="59" width="15" height="15" fill="var(--steel)" fill-opacity="0.65"/>
  <rect x="246" y="44" width="15" height="15" fill="var(--gold)" fill-opacity="0.3"/>
  <rect x="261" y="44" width="15" height="15" fill="var(--primary-color)" fill-opacity="0.35"/>
  <rect x="276" y="44" width="15" height="15" fill="var(--primary-color)" fill-opacity="0.22"/>
  <g stroke="currentColor" stroke-opacity="0.6" stroke-width="1">
    <line x1="261" y1="14" x2="261" y2="74"/><line x1="276" y1="14" x2="276" y2="74"/><line x1="291" y1="14" x2="291" y2="74"/>
    <line x1="246" y1="29" x2="306" y2="29"/><line x1="246" y1="44" x2="306" y2="44"/><line x1="246" y1="59" x2="306" y2="59"/>
  </g>
  <!-- thin lines: piece to its own tile -->
  <g stroke="currentColor" stroke-opacity="0.55" stroke-width="0.9" stroke-dasharray="3 2" fill="none">
    <line x1="258" y1="108" x2="298.5" y2="66.5"/>
    <line x1="260" y1="124" x2="268.5" y2="66.5"/>
    <line x1="281" y1="166" x2="268.5" y2="51.5"/>
  </g>
  <g fill="var(--accent-color)">
    <circle cx="258" cy="108" r="2"/><circle cx="260" cy="124" r="2"/><circle cx="281" cy="166" r="2"/>
    <circle cx="298.5" cy="66.5" r="2"/><circle cx="268.5" cy="66.5" r="2"/><circle cx="268.5" cy="51.5" r="2"/>
  </g>
  <text x="240" y="48" text-anchor="end" font-size="11" fill="currentColor">아틀라스 4×4</text>
  <!-- scale + labels -->
  <g stroke="currentColor" stroke-width="1"><line x1="10" y1="206" x2="30" y2="206"/><line x1="10" y1="202" x2="10" y2="210"/><line x1="30" y1="202" x2="30" y2="210"/></g>
  <text x="20" y="221" text-anchor="middle" font-size="11" fill="currentColor">2 m</text>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="60" y="221">어부 집</text>
    <text x="150" y="221">대장간</text>
    <text x="230" y="221">촌장 집</text>
  </g>
</svg>
<figcaption>같은 키트 조각을 설계도만 바꿔 조합한 집 세 채. 모든 조각은 아틀라스 한 장의 자기 타일을 가리킵니다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M9 스타일라이즈드 식생](/2026/11/21/hoyo-style-m9-foliage.html) · 다음: [M11 하늘·대기·시간대 조명과 후처리](/2026/11/21/hoyo-style-m11-sky-atmosphere-time-of-day.html)

## 이 모듈에서 할 일

지형과 식생이 땅을 만들었다면, 건물과 소품은 그 땅에 **누가 어떻게 사는지**를 말합니다. 월드 트랙(M7~M12)의 네 번째 모듈입니다. M7에서 그레이박스로 세운 상자 건물을 이 모듈에서 진짜 건축으로 바꿉니다.

이 모듈은 세 단계로 갑니다. 먼저 세계관 질문 세 개로 건축 언어를 정합니다. 다음으로 그 언어를 격자 단위 모듈 키트로 옮겨 Blender Python으로 생성하고, 조각을 다르게 조합해 집 세 채를 짓습니다. 마지막으로 키트 전체가 아틀라스 한 장과 재질 하나를 공유하게 만들고, three.js에서 개별 메시와 `BatchedMesh`의 그리기 호출을 직접 세어 봅니다.

```mermaid
flowchart TB
    Q["세계관 질문 3개<br/>누가 사는가 · 무엇으로 짓는가 · 무엇이 망가졌는가"]
    L["건축 언어 메모<br/>재료 · 형태 · 망가짐<br/>산출물: 메모 한 쪽"]
    K["격자 키트 조각 + 아틀라스 타일<br/>2 m 격자 · 4x4 아틀라스<br/>산출물: m10_kit.py의 KIT 표"]
    H["설계도로 집 조립<br/>칸 수 · 층 · 문 · 창 · 망가진 칸<br/>산출물: HOUSES 설계도"]
    G["glTF 한 파일<br/>산출물: village.glb"]
    A["three.js 개별 메시<br/>그리기 호출 88 (측정)"]
    B["three.js BatchedMesh<br/>그리기 호출 1 (측정)"]
    R["그리기 호출 비교표<br/>WEBGL_multi_draw 지원 여부 함께"]
    Q --> L --> K --> H --> G
    G --> A
    G -->|재질 1개 공유| B
    A --> R
    B --> R
```

## 학습 목표

1. "누가 사는가, 무엇으로 짓는가, 무엇이 망가졌는가" 세 질문으로 한 지역의 건축 언어를 한 쪽 메모로 정한다.
2. 호요버스 공식 자료와 보도가 말하는 건축 원칙(질문에서 출발, 레퍼런스의 해체와 재창조, 주민의 하루에서 나온 디테일)과, 근거가 없는 부분(모듈식 키트)을 구분해 말한다.
3. 2 m 격자와 3 m 층 높이에 맞춘 벽·창 벽·문·지붕·박공 조각과 소품을 Blender Python으로 생성하고, 조각마다 아틀라스의 자기 타일에 UV를 넣는다.
4. 설계도 데이터만 바꿔 서로 다른 집 세 채를 조립하고, 메시 데이터를 공유한 채 glTF로 내보낸다.
5. three.js에서 같은 마을을 개별 메시와 `BatchedMesh`로 그리고, `renderer.info.render.calls`로 그리기 호출 수를 비교한다.

## 개념: 세계관 질문 세 개로 건축 언어 정하기

건물은 "예쁜 집"으로 시작하면 지역마다 비슷해집니다. 호요버스 제작진이 공개적으로 말한 출발점은 형태가 아니라 **질문**입니다.

- 스타레일의 선주 나부는 "장수하는 생명체가 이끄는 사회는 어떻게 자신을 표현할까"라는 질문에서 출발했고, 휘주(徽州) 건축의 요소로 배의 구역을 디자인했습니다([공식·보도] [Siliconera](https://www.siliconera.com/honkai-star-rail-xianzhou-luofu-inspired-by-pre-qin-dynasty-myth-golden-era-sci-fi/)). 같은 기획은 "사람들은 왜 이 함선에 사는가" 같은 질문에서 디자인을 시작했다고 소개됩니다([공식·보도] [ONE Esports](https://www.oneesports.gg/honkai-star-rail/xianzhou-luofu-honkai-star-rail/)). 원본 공지는 [공식] [HoYoLAB](https://www.hoyolab.com/article/18334540)에 있지만 본문이 이미지라 텍스트로 확인하지 못했습니다.
- 원신의 침옥곡 건물은 실제 휘주 건축을 본떴고, 물을 중심으로 마을이 짜였으며, 큰 폭포의 수력 승강기는 이동 수단을 겸합니다([공식·보도] [MoguLive](https://www.moguravr.com/?p=244414)). 재료와 동력(물)이 건축과 동선을 함께 정한 예입니다.
- 폰타인 건물은 바로크 양식에 물·톱니바퀴·태엽을 섞었습니다([공식] [HoYoverse 보도자료](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta)). 3주년 인터뷰는 초기 산업 시대 프랑스를 일부 참고했고 일상 속 태엽 장치를 시각적 표식으로 삼았다고 말합니다([공식·보도] [패미통](https://www.famitsu.com/news/202309/28318660.html)).
- ZZZ의 비디오 가게·오락실·CD 가게는 프로듀서의 어린 시절 기억에서 왔고 도시 생활 이야기를 받칩니다([공식·보도] [Siliconera](https://www.siliconera.com/new-eridu-in-zenless-zone-zero-is-a-melting-pot-of-species/)). 도시의 디테일은 "주민이 오늘 무엇을 할까"에서 나오고, 할로우 내부도 사실적인 폐허처럼 보이지 않게 해서 그림체를 지킵니다([공식·보도] [Game*Spark](https://www.gamespark.jp/article/2024/12/11/147674.html)). 장면 디자인은 포스터 한 장까지 **정보 밀도**를 중시한다고도 했습니다([공식·보도] [패미통](https://www.famitsu.com/article/202501/27956)).
- 원칙 하나가 이 모두를 묶습니다. 현실의 레퍼런스와 영감은 조금 고쳐 쓰는 것이 아니라 **해체하고 다시 만든다**는 것입니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html)).

이 자료들에서 이 커리큘럼은 질문 세 개를 뽑았습니다. 질문 세 개라는 틀은 **이 커리큘럼의 정리**이고, 호요버스가 쓰는 체크리스트가 아닙니다.

| 질문 | 건축에서 정하는 것 | 근거가 된 사례 | 이 모듈의 예(바닷가 마을) |
| --- | --- | --- | --- |
| 누가 사는가 | 규모, 층수, 공용 공간, 소품의 종류 | 선주 나부의 장수 종족 질문, ZZZ의 "주민의 하루" | 어부·대장장이·촌장. 촌장 집만 2층 |
| 무엇으로 짓는가 | 재료, 지붕 각도, 반복 단위, 색 | 침옥곡의 물과 휘주 건축, 폰타인의 태엽 | 회반죽 벽, 나무 문, 청회색 기와. 35° 지붕 |
| 무엇이 망가졌는가 | 비대칭, 수리 흔적, 이야기 | 할로우 내부를 그림체 안에서 표현 | 대장간 지붕 한 칸이 무너짐 |

세 번째 질문이 특히 중요합니다. 모든 집이 새것이면 마을에 시간이 없습니다. 무너진 지붕 한 칸, 덧댄 판자, 쌓인 통이 "여기서 무슨 일이 있었나"를 말합니다. ZZZ가 할로우 내부를 사실적인 폐허로 그리지 않는다는 말은, 망가짐도 **같은 붓으로** 칠해야 한다는 뜻으로 읽을 수 있습니다(이 커리큘럼의 해석). 스타레일 제작진이 플레이어가 좋아한 "쓰레기통과 상호작용" 같은 요소를 적극적으로 반영한다고 말했습니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/honkai-star-rail-developers-reflect-on-games-successful-first-year-from-interacting-with-trash-cans-to-qingques-work-to-live-attitude-133037876.html)). 이 말은 소품이 농담과 이야기를 싣는 그릇이라는 뜻으로 읽을 수 있습니다(이 커리큘럼의 해석).

<figure class="post-figure">
<svg role="img" aria-label="질문 세 개가 정하는 것. 세로 세 칸으로, 위에서 아래로 같은 집이 한 단계씩 바뀐다. 1 누가 사는가: 규모, 층수, 공용 공간, 소품의 종류를 정한다. 예는 어부, 대장장이, 촌장이고 촌장 집만 2층이다. 그림은 키 1.6 m 사람 옆의 지붕 없는 상자 집이다. 2 무엇으로 짓는가: 재료, 지붕 각도, 반복 단위, 색을 정한다. 예는 회반죽 벽, 나무 문, 청회색 기와, 35도 지붕이다. 그림은 같은 상자에 35도 박공지붕, 나무 문, 창, 회반죽 점무늬가 더해진 모습이다. 3 무엇이 망가졌는가: 비대칭, 수리 흔적, 이야기를 정한다. 예는 대장간 지붕 한 칸이 무너진 것이다. 그림은 지붕 오른쪽 한 칸이 무너져 구멍이 나고, 벽에 덧댄 판자, 앞에 상자와 통, 땅에 떨어진 기와 조각이 있는 모습이다. 맨 아래 점선 칩: 이 커리큘럼의 정리이며 공식 체크리스트가 아니다. 사례 근거는 선주 나부, 침옥곡, 폰타인, ZZZ에 대한 공식 및 공식 보도 자료다." viewBox="0 0 320 462" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>질문 세 개가 정하는 것: 상자 → 지붕과 재질 → 망가진 한 칸 (이 커리큘럼의 정리)</title>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">질문 세 개가 정하는 것</text>
  <!-- row frames -->
  <g fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2">
    <rect x="12" y="34" width="296" height="110" rx="4"/>
    <rect x="12" y="152" width="296" height="110" rx="4"/>
    <rect x="12" y="270" width="296" height="110" rx="4"/>
  </g>
  <g fill="var(--accent-color)"><polygon points="250,145 258,145 254,151"/><polygon points="250,263 258,263 254,269"/></g>
  <!-- badges -->
  <g fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2">
    <circle cx="30" cy="54" r="10"/><circle cx="30" cy="172" r="10"/><circle cx="30" cy="290" r="10"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="30" y="58">1</text><text x="30" y="176">2</text><text x="30" y="294">3</text>
  </g>
  <g font-size="13" font-weight="700" fill="currentColor">
    <text x="46" y="59">누가 사는가</text>
    <text x="46" y="177">무엇으로 짓는가</text>
    <text x="46" y="295">무엇이 망가졌는가</text>
  </g>
  <g font-size="12" fill="currentColor">
    <text x="22" y="82">규모 · 층수 · 공용 공간</text>
    <text x="22" y="98">소품의 종류</text>
    <text x="22" y="200">재료 · 지붕 각도</text>
    <text x="22" y="216">반복 단위 · 색</text>
    <text x="22" y="318">비대칭 · 수리 흔적</text>
    <text x="22" y="334">이야기</text>
  </g>
  <g font-size="11" fill="var(--text-light)">
    <text x="22" y="120">예: 어부 · 대장장이 · 촌장</text>
    <text x="22" y="135">촌장 집만 2층</text>
    <text x="22" y="238">예: 회반죽 벽 · 나무 문</text>
    <text x="22" y="253">청회색 기와 · 35° 지붕</text>
    <text x="22" y="356">예: 대장간 지붕</text>
    <text x="22" y="371">한 칸이 무너짐</text>
  </g>
  <!-- ground lines -->
  <g stroke="currentColor" stroke-width="1.2">
    <line x1="206" y1="130" x2="300" y2="130"/><line x1="206" y1="248" x2="300" y2="248"/><line x1="206" y1="366" x2="300" y2="366"/>
  </g>
  <!-- step 1: plain box beside a 1.6 m figure -->
  <rect x="226" y="94" width="56" height="36" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g stroke="currentColor" stroke-width="1.4" fill="none">
    <circle cx="214" cy="109" r="3"/>
    <line x1="214" y1="112" x2="214" y2="122"/><line x1="214" y1="122" x2="211" y2="130"/><line x1="214" y1="122" x2="217" y2="130"/>
    <line x1="210" y1="116" x2="218" y2="116"/>
  </g>
  <!-- step 2: 35° gable roof, door, window, stucco -->
  <rect x="226" y="212" width="56" height="36" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <polygon points="220,212 254,188 288,212" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1.2"/>
  <polygon points="228,212 254,194 280,212" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <path d="M232,212 A12,12 0 0,0 229.8,205.1" fill="none" stroke="var(--accent-color)" stroke-width="1.6"/>
  <text x="216" y="210" text-anchor="end" font-size="11" font-weight="700" fill="var(--accent-color)">35°</text>
  <rect x="248" y="226" width="12" height="22" fill="var(--primary-color)" fill-opacity="0.5" stroke="currentColor" stroke-width="1"/>
  <rect x="232" y="222" width="10" height="10" fill="var(--steel)" fill-opacity="0.35" stroke="currentColor" stroke-width="1"/>
  <g fill="var(--text-light)"><circle cx="268" cy="224" r="1.1"/><circle cx="274" cy="236" r="1.1"/><circle cx="266" cy="242" r="1.1"/><circle cx="236" cy="240" r="1.1"/></g>
  <!-- step 3: one roof cell collapsed, patched wall, crate + barrel, fallen tiles -->
  <rect x="226" y="330" width="56" height="36" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <polygon points="228,330 254,312 280,330" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <polygon points="220,330 254,306 254,312 228,330" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1.2"/>
  <polygon points="254,306 266,314.5 262,316 265,319 259,316 254,312" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1"/>
  <polygon points="266,314.5 288,330 280,330 260,316.2" fill="var(--border-strong)" fill-opacity="0.45"/>
  <line x1="266" y1="314.5" x2="288" y2="330" stroke="currentColor" stroke-width="1.2"/>
  <rect x="248" y="344" width="12" height="22" fill="var(--primary-color)" fill-opacity="0.5" stroke="currentColor" stroke-width="1"/>
  <rect x="232" y="340" width="10" height="10" fill="var(--steel)" fill-opacity="0.35" stroke="currentColor" stroke-width="1"/>
  <polygon points="262,352 278,348 279,351 263,355" fill="var(--primary-color)" fill-opacity="0.45" stroke="currentColor" stroke-width="0.8"/>
  <g fill="var(--steel)" fill-opacity="0.75" stroke="currentColor" stroke-width="0.8">
    <polygon points="284,366 289,361 294,363 290,366"/><polygon points="292,366 295,362 299,364 297,366"/>
  </g>
  <rect x="206" y="356" width="10" height="10" fill="var(--primary-color)" fill-opacity="0.3" stroke="currentColor" stroke-width="1"/>
  <rect x="216" y="354" width="8" height="12" rx="2" fill="var(--primary-color)" fill-opacity="0.22" stroke="currentColor" stroke-width="1"/>
  <!-- source label -->
  <rect x="40" y="392" width="240" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="160" y="407" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">이 커리큘럼의 정리 · 공식 체크리스트 아님</text>
  <g font-size="11" fill="var(--text-light)" text-anchor="middle">
    <text x="160" y="434">사례 근거: 선주 나부 · 침옥곡 · 폰타인 · ZZZ</text>
    <text x="160" y="450">[공식] · [공식·보도] 자료</text>
  </g>
</svg>
<figcaption>세 질문은 호요버스 사례에서 이 커리큘럼이 뽑은 틀입니다. 세 번째 질문이 마을에 시간을 줍니다.</figcaption>
</figure>

## 개념: 격자 단위 모듈 키트

**호요버스가 모듈식 건축 키트를 쓴다는 공식 진술은 찾지 못했습니다.** 모듈식 키트가 원신 환경의 기반이라고 주장하는 글이 검색되지만 개발사 자료가 아닌 판매사 블로그라 인용하지 않습니다. 그래서 이 절의 키트 방식은 실시간 환경 제작에서 널리 쓰는 일반 기법으로 소개하고, 호요버스의 방식이라고 말하지 않습니다.

모듈식 키트는 건물을 **같은 격자에 맞춘 조각**으로 쪼갭니다. 조각이 격자에 맞으면 어떤 조합도 틈 없이 붙고, 조각 수가 적어도 집의 종류가 많아집니다. 이 모듈은 다음 규칙을 씁니다. 수치는 **이 커리큘럼의 출발 가설**입니다.

| 규칙 | 값 | 이유 |
| --- | --- | --- |
| 격자 한 칸 | 2 m | 벽 한 장에 창이나 문 하나가 들어간다 |
| 층 높이 | 3 m | 키 1.6 m 안팎의 캐릭터가 문을 지날 때 머리 위가 비어 보인다 |
| 원점 | 칸 가장자리의 가운데, 바닥 | 90도 회전만으로 네 변에 같은 조각을 쓴다 |
| 지붕 | 35° 경사판 한 칸(정확히 2 m), 줄 양 끝의 0.3 m 처마 조각, 박공 반쪽 삼각형 | 깊이 2칸 집의 양쪽 지붕을 같은 조각으로 덮는다. 경사판이 칸보다 넓으면 옆 칸과 같은 평면에서 겹쳐 깜박인다 |
| UV | 조각마다 4x4 아틀라스의 타일 한 칸 | 키트 전체가 텍스처 한 장과 재질 하나를 공유한다 |

격자는 캐릭터에 맞춰 정합니다. ZZZ 레벨 디자이너였다고 밝힌 작성자의 회고는 전투용 수치를 마을 허브에 그대로 썼더니 공간이 너무 커져서 모퉁이 가게가 "경기장만큼" 커 보였다고 적습니다([커뮤니티] [Level Design Postmortem: Sixth Street](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-)). 개인 블로그 재게시이므로 공식 자료는 아닙니다. 그래도 교훈은 분명합니다. 키트 격자는 M1에서 정한 캐릭터 키와 M7의 그레이박스 수치에서 출발해야 합니다.

**아틀라스는 배칭의 전제입니다.** 벽마다 다른 텍스처와 재질을 쓰면 three.js는 재질이 다른 메시를 한 번에 그릴 수 없습니다. 반대로 키트 전체가 텍스처 한 장과 재질 하나를 쓰면 M12까지 이어지는 모든 배칭이 가능해집니다. 조각이 "무엇인지"는 재질이 아니라 **UV가 가리키는 타일**이 정합니다.

<figure class="post-figure">
<svg role="img" aria-label="격자 키트 조각과 아틀라스 한 장. 그림은 자기 타일을 가진 일곱 조각을 보이고, 지붕 줄 양 끝에 붙는 0.3 m 처마 조각은 지붕 타일을 함께 쓴다. 실시간 환경 제작의 일반 기법이며 호요버스 공식 근거는 없다. 가운데에 4x4 아틀라스 격자가 있고, 행 0이 아래, 행 3이 위다. 위쪽에는 아틀라스 행 1로 가는 조각 셋이 있다. 박공 반쪽은 직각삼각형, 상자는 0.8 m 정육면체, 통은 원기둥이다. 각 조각에서 아래로 화살표가 내려가 행 1의 타일 (0,1) 박공, (1,1) 상자, (2,1) 통에 닿는다. 아래쪽에는 아틀라스 행 0으로 가는 조각 넷이 있다. 너비 2 m, 높이 3 m의 벽, 가운데 창이 뚫린 창 벽, 가운데 문이 뚫린 문, 35도로 기운 지붕 경사판이다. 각 조각에서 위로 화살표가 올라가 행 0의 타일 (0,0) 벽, (1,0) 창 벽, (2,0) 문, (3,0) 지붕에 닿는다. 모든 조각의 원점은 칸 가장자리 가운데 바닥에 점으로 표시되어 있다. 맨 아래: 재질 1개, 텍스처 1장." viewBox="0 0 320 588" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>격자 키트 조각 → 4x4 아틀라스의 타일 7칸 (재질 1개 · 텍스처 1장)</title>
  <defs>
    <marker id="m10-kit-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">격자 키트 조각과 아틀라스 한 장</text>
  <rect x="50" y="32" width="220" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="160" y="46" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">일반 기법 · 호요버스 공식 근거 없음</text>
  <!-- top layer: pieces whose tiles sit in atlas row 1 -->
  <line x1="44" y1="118" x2="216" y2="118" stroke="currentColor" stroke-opacity="0.5" stroke-width="1" stroke-dasharray="3 3"/>
  <polygon points="52,118 100,118 100,84" fill="var(--gold)" fill-opacity="0.3" stroke="currentColor" stroke-width="1.4"/>
  <rect x="122.5" y="99" width="19" height="19" fill="var(--primary-color)" fill-opacity="0.35" stroke="currentColor" stroke-width="1.4"/>
  <line x1="122.5" y1="99" x2="141.5" y2="118" stroke="currentColor" stroke-width="0.9"/>
  <rect x="179.5" y="96" width="17" height="22" rx="4" fill="var(--primary-color)" fill-opacity="0.22" stroke="currentColor" stroke-width="1.4"/>
  <g stroke="currentColor" stroke-width="0.9"><line x1="179.5" y1="102" x2="196.5" y2="102"/><line x1="179.5" y1="112" x2="196.5" y2="112"/></g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="76" y="134">박공 반쪽</text><text x="132" y="134">상자</text><text x="188" y="134">통</text>
  </g>
  <!-- 4x4 atlas, row 0 at the bottom (UV origin) -->
  <rect x="48" y="154" width="224" height="224" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <rect x="50" y="268" width="52" height="52" fill="var(--gold)" fill-opacity="0.3"/>
  <rect x="106" y="268" width="52" height="52" fill="var(--primary-color)" fill-opacity="0.35"/>
  <rect x="162" y="268" width="52" height="52" fill="var(--primary-color)" fill-opacity="0.22"/>
  <rect x="50" y="324" width="52" height="52" fill="var(--gold)" fill-opacity="0.22"/>
  <rect x="106" y="324" width="52" height="52" fill="var(--gold)" fill-opacity="0.4"/>
  <rect x="162" y="324" width="52" height="52" fill="var(--primary-color)" fill-opacity="0.55"/>
  <rect x="218" y="324" width="52" height="52" fill="var(--steel)" fill-opacity="0.65"/>
  <g stroke="currentColor" stroke-opacity="0.55" stroke-width="1">
    <line x1="104" y1="154" x2="104" y2="378"/><line x1="160" y1="154" x2="160" y2="378"/><line x1="216" y1="154" x2="216" y2="378"/>
    <line x1="48" y1="210" x2="272" y2="210"/><line x1="48" y1="266" x2="272" y2="266"/><line x1="48" y1="322" x2="272" y2="322"/>
  </g>
  <g stroke="currentColor" stroke-opacity="0.75" stroke-width="1.3" stroke-dasharray="4 3" marker-end="url(#m10-kit-arrow)">
    <line x1="76" y1="140" x2="76" y2="270"/><line x1="132" y1="140" x2="132" y2="270"/><line x1="188" y1="140" x2="188" y2="270"/>
  </g>
  <g font-size="11" fill="var(--text-light)" text-anchor="end">
    <text x="42" y="186">행 3</text><text x="42" y="242">행 2</text><text x="42" y="298">행 1</text><text x="42" y="354">행 0</text>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="76" y="292">박공</text><text x="132" y="292">상자</text><text x="188" y="292">통</text>
    <text x="76" y="348">벽</text><text x="132" y="348">창 벽</text><text x="188" y="348">문</text><text x="244" y="348">지붕</text>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="76" y="308">(0,1)</text><text x="132" y="308">(1,1)</text><text x="188" y="308">(2,1)</text>
    <text x="76" y="364">(0,0)</text><text x="132" y="364">(1,0)</text><text x="188" y="364">(2,0)</text><text x="244" y="364">(3,0)</text>
  </g>
  <!-- bottom layer: pieces whose tiles sit in atlas row 0 -->
  <g stroke="currentColor" stroke-opacity="0.75" stroke-width="1.3" stroke-dasharray="4 3" marker-end="url(#m10-kit-arrow)">
    <line x1="76" y1="402" x2="76" y2="384"/><line x1="132" y1="402" x2="132" y2="384"/><line x1="188" y1="402" x2="188" y2="384"/>
    <line x1="244" y1="440" x2="244" y2="384"/>
  </g>
  <line x1="44" y1="480" x2="216" y2="480" stroke="currentColor" stroke-opacity="0.5" stroke-width="1" stroke-dasharray="3 3"/>
  <rect x="52" y="408" width="48" height="72" fill="var(--gold)" fill-opacity="0.22" stroke="currentColor" stroke-width="1.4"/>
  <rect x="108" y="408" width="48" height="72" fill="var(--gold)" fill-opacity="0.4" stroke="currentColor" stroke-width="1.4"/>
  <rect x="122.4" y="427.2" width="19.2" height="28.8" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1"/>
  <rect x="164" y="408" width="48" height="72" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.4"/>
  <rect x="176" y="427.2" width="24" height="52.8" fill="var(--primary-color)" fill-opacity="0.55" stroke="currentColor" stroke-width="1"/>
  <polygon points="218,469 276,428 276,424 218,465" fill="var(--steel)" fill-opacity="0.65" stroke="currentColor" stroke-width="1.2"/>
  <line x1="240" y1="462" x2="264" y2="462" stroke="currentColor" stroke-opacity="0.5" stroke-width="1" stroke-dasharray="3 3"/>
  <g fill="var(--accent-color)">
    <circle cx="76" cy="118" r="3"/><circle cx="132" cy="118" r="3"/><circle cx="188" cy="118" r="3"/>
    <circle cx="76" cy="480" r="3"/><circle cx="132" cy="480" r="3"/><circle cx="188" cy="480" r="3"/><circle cx="252" cy="462" r="3"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="76" y="496">벽</text><text x="132" y="496">창 벽</text><text x="188" y="496">문</text><text x="247" y="496">지붕 35°</text>
  </g>
  <!-- dimensions: 2 m cell, 3 m story -->
  <g stroke="currentColor" stroke-width="1">
    <line x1="46" y1="408" x2="46" y2="480"/><line x1="42" y1="408" x2="50" y2="408"/><line x1="42" y1="480" x2="50" y2="480"/>
    <line x1="52" y1="506" x2="100" y2="506"/><line x1="52" y1="502" x2="52" y2="510"/><line x1="100" y1="502" x2="100" y2="510"/>
  </g>
  <text x="40" y="448" text-anchor="end" font-size="11" fill="currentColor">3 m</text>
  <text x="76" y="521" text-anchor="middle" font-size="11" fill="currentColor">2 m</text>
  <!-- footer -->
  <rect x="12" y="532" width="296" height="48" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="551" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">재질 1개 · 텍스처 1장</text>
  <circle cx="40" cy="566" r="3" fill="var(--accent-color)"/>
  <text x="48" y="570" font-size="11" fill="currentColor">원점: 칸 가장자리 가운데 바닥 · 행 0이 아래(UV)</text>
</svg>
<figcaption>조각이 "무엇인지"는 재질이 아니라 UV가 가리키는 타일이 정합니다. 그림에 없는 처마 조각은 지붕 타일을 함께 씁니다. 수치는 이 커리큘럼의 출발 가설입니다.</figcaption>
</figure>

## 개념: 그리기 호출과 BatchedMesh

그리기 호출(draw call)은 CPU가 GPU에게 "이 메시를 이 재질로 그려라"라고 내리는 명령입니다. 이 모듈의 마을은 메시가 88개이고, 개별 메시로 그리면 그리기 호출도 88번입니다(측정, 실습 2). 휴대폰 브라우저에서는 이 명령의 수가 먼저 예산을 넘습니다. three.js가 주는 도구는 두 가지입니다.

| 도구 | 조건 | 키트에 쓰는 곳 |
| --- | --- | --- |
| [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html) | 같은 지오메트리, 같은 재질, 다른 변환 | 같은 벽을 수백 장 깔 때, M9의 풀 |
| [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html) | 같은 재질, **다른** 지오메트리 | 벽·창·문·지붕·소품이 섞인 마을 한 구역 |

[비HoYo 공식] [`BatchedMesh` 문서](https://threejs.org/docs/pages/BatchedMesh.html)는 이 클래스를 "멀티 드로 배치 렌더링을 지원하는 특별한 메시"라고 소개하고, `perObjectFrustumCulled`(기본 `true`)로 안의 객체를 하나씩 절두체 컬링하며 `sortObjects`(기본 `true`)로 정렬해 겹쳐 그리기를 줄인다고 적습니다. 사용법은 `addGeometry`로 지오메트리를 한 번 등록하고, `addInstance`로 그 지오메트리의 인스턴스를 만든 뒤, `setMatrixAt`으로 위치를 넣는 것입니다. 공식 예제는 [webgl_mesh_batch](https://threejs.org/examples/webgl_mesh_batch.html)입니다.

그리기 호출 수는 `renderer.info.render.calls`로 셉니다. 문서는 이 값이 "프레임당 그리기 호출 수"이고 기본적으로 `render()`마다 0부터 다시 센다고 설명합니다([비HoYo 공식] [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)). 한 가지 주의할 점이 있습니다. three.js r187 소스를 읽어 보면, 브라우저가 `WEBGL_multi_draw` 확장을 지원할 때 `BatchedMesh` 하나는 호출 **1번**으로 집계되고, 지원하지 않으면 안의 객체마다 한 번씩 그려서 개별 메시와 같은 수로 집계됩니다. 그러니 비교 결과에는 확장 지원 여부를 함께 적습니다.

## 실습 1: Blender 모듈식 키트와 집 세 채

1. 건축 언어 메모를 한 쪽으로 씁니다. 위 표의 세 질문에 답하고, 레퍼런스 사진을 붙인다면 "무엇을 해체해서 가져왔는가"를 한 줄씩 적습니다. 형태 원칙만 가져오고 사진을 따라 그리지 않습니다.
2. 아래 스크립트를 `m10_kit.py`로 저장합니다. 조각은 `KIT` 표에, 집은 `HOUSES` 설계도에, 소품은 `PROPS` 목록에 있습니다. 새 집을 지을 때는 코드를 고치지 않고 설계도 한 줄을 더합니다.
3. 백그라운드로 실행합니다. `blender --factory-startup -b --python m10_kit.py -- ./out` 결과로 `out/village.glb`가 생기고, 콘솔에 조각 수·객체 수·고유 메시 수가 찍힙니다.
4. 같은 스크립트를 Blender의 Scripting 탭에서 실행하면 장면에서 바로 볼 수 있습니다. 반드시 새 파일(File > New > General)에서 실행하고, 기본 큐브·카메라·조명은 먼저 지웁니다(A, X). 스크립트는 GUI에서 장면의 객체를 지우지 않습니다. 저장하지 않은 파일이면 `out/`이 아니라 시스템 임시 폴더의 `m10_out/`에 GLB가 생깁니다. 집마다 컬렉션이 하나씩 생기고, 같은 이름의 조각은 **메시 데이터를 공유**합니다(Object Data 패널의 사용자 수로 확인).
5. 망가진 칸을 바꿔 봅니다. `smithy`의 `broken` 목록에 `(0, "N")`을 더하면 북쪽 지붕 한 칸이 더 빠집니다. 세 번째 질문이 데이터 한 줄이 됩니다.

```python
# m10_kit.py: 격자 단위 모듈 키트 + 집 세 채 + 소품 + GLB 내보내기
# 실행: blender --factory-startup -b --python m10_kit.py -- <출력 폴더>
import bpy, bmesh, math, os, sys, tempfile

GRID, STORY, THICK = 2.0, 3.0, 0.2      # 한 칸 2 m, 층 높이 3 m, 벽 두께 0.2 m (출발 가설)
PITCH = math.radians(35)
RISE = GRID * math.tan(PITCH)           # 지붕 한 칸이 올라가는 높이
ATLAS = 4                               # 4x4 타일 아틀라스

def box(bm, x0, x1, y0, y1, z0, z1):
    r = bmesh.ops.create_cube(bm, size=1.0)
    for v in r["verts"]:
        v.co.x = x0 if v.co.x < 0 else x1
        v.co.y = y0 if v.co.y < 0 else y1
        v.co.z = z0 if v.co.z < 0 else z1

def prism(bm, pts, y0, y1):
    """xz 평면의 다각형 pts를 y 방향으로 두께를 줘서 기둥으로 만든다."""
    front = [bm.verts.new((x, y0, z)) for x, z in pts]
    back = [bm.verts.new((x, y1, z)) for x, z in pts]
    bm.faces.new(list(reversed(front)))
    bm.faces.new(back)
    for i in range(len(pts)):
        j = (i + 1) % len(pts)
        bm.faces.new((front[i], front[j], back[j], back[i]))

h, t = GRID / 2, THICK / 2              # 원점은 칸 가장자리의 가운데 바닥

def wall(bm):
    box(bm, -h, h, -t, t, 0, STORY)

def wall_window(bm):
    box(bm, -h, -0.4, -t, t, 0, STORY)
    box(bm, 0.4, h, -t, t, 0, STORY)
    box(bm, -0.4, 0.4, -t, t, 0, 1.0)
    box(bm, -0.4, 0.4, -t, t, 2.2, STORY)

def door(bm):
    box(bm, -h, -0.5, -t, t, 0, STORY)
    box(bm, 0.5, h, -t, t, 0, STORY)
    box(bm, -0.5, 0.5, -t, t, 2.2, STORY)
    box(bm, -0.5, 0.5, -0.05, 0.05, 0, 2.2)          # 문짝

def roof_slab(bm, x0, x1):
    # 처마(y = -h - 0.4)에서 용마루(y = +h)로 오르는 경사판
    prism(bm, [(x0, 0.0), (x1, 0.0), (x1, 0.18), (x0, 0.18)], 0, 1)
    for v in bm.verts:
        y = -h - 0.4 + v.co.y * (GRID + 0.4)
        v.co.z += (y + h) * math.tan(PITCH)
        v.co.y = y

def roof(bm):
    roof_slab(bm, -h, h)                # 정확히 한 칸 너비: 옆 칸과 같은 평면에서 겹치지 않는다

def roof_cap(bm):
    roof_slab(bm, -0.15, 0.15)          # 줄 양 끝 바깥에만 붙는 0.3 m 처마

def gable(bm):
    prism(bm, [(-h, 0), (h, 0), (h, RISE)], -t, t)   # 박공 반쪽 삼각형

def crate(bm):
    box(bm, -0.4, 0.4, -0.4, 0.4, 0, 0.8)

def barrel(bm):
    r = bmesh.ops.create_cone(bm, cap_ends=True, segments=10, radius1=0.35, radius2=0.35, depth=0.9)
    for v in r["verts"]:
        v.co.z += 0.45

# 조각 이름 -> (만드는 함수, 아틀라스 타일 (열, 행))
KIT = {
    "wall": (wall, (0, 0)), "wall_window": (wall_window, (1, 0)), "door": (door, (2, 0)),
    "roof": (roof, (3, 0)), "roof_cap": (roof_cap, (3, 0)), "gable": (gable, (0, 1)),
    "crate": (crate, (1, 1)), "barrel": (barrel, (2, 1)),
}
TILE_COLORS = {(0, 0): (0.85, 0.78, 0.62), (1, 0): (0.80, 0.72, 0.55), (2, 0): (0.45, 0.28, 0.16),
               (3, 0): (0.32, 0.38, 0.55), (0, 1): (0.82, 0.74, 0.58), (1, 1): (0.60, 0.42, 0.24),
               (2, 1): (0.50, 0.33, 0.20)}

def fit_uv(bm, tile, pad=0.03):
    """조각 전체를 자기 타일 안에 투영한다. 면마다 법선의 지배 축을 버린다."""
    uv = bm.loops.layers.uv.verify()
    lo = [min(v.co[i] for v in bm.verts) for i in range(3)]
    hi = [max(v.co[i] for v in bm.verts) for i in range(3)]
    bm.normal_update()
    for f in bm.faces:
        a = max(range(3), key=lambda i: abs(f.normal[i]))
        u_ax, v_ax = [i for i in range(3) if i != a]
        for loop in f.loops:
            s = (loop.vert.co[u_ax] - lo[u_ax]) / max(hi[u_ax] - lo[u_ax], 1e-6)
            r = (loop.vert.co[v_ax] - lo[v_ax]) / max(hi[v_ax] - lo[v_ax], 1e-6)
            loop[uv].uv = ((tile[0] + pad + s * (1 - 2 * pad)) / ATLAS,
                           (tile[1] + pad + r * (1 - 2 * pad)) / ATLAS)

def atlas_material():
    size = 256
    img = bpy.data.images.new("kit_atlas", size, size)
    px = []
    for y in range(size):
        for x in range(size):
            px += [*TILE_COLORS.get((x * ATLAS // size, y * ATLAS // size), (0.5, 0.5, 0.5)), 1.0]
    img.pixels.foreach_set(px)
    mat = bpy.data.materials.new("kit_atlas")
    mat.use_nodes = True                    # 4.x에서 필요. 5.x에서는 경고만 나온다
    nt = mat.node_tree
    bsdf = next(n for n in nt.nodes if n.type == "BSDF_PRINCIPLED")
    tex = nt.nodes.new("ShaderNodeTexImage")
    tex.image = img
    tex.interpolation = "Closest"
    nt.links.new(tex.outputs["Color"], bsdf.inputs["Base Color"])
    return mat

def build_kit(mat):
    meshes = {}
    for name, (fn, tile) in KIT.items():
        bm = bmesh.new()
        fn(bm)
        bmesh.ops.recalc_face_normals(bm, faces=bm.faces)
        fit_uv(bm, tile)
        me = bpy.data.meshes.new("kit_" + name)
        bm.to_mesh(me)
        bm.free()
        me.materials.append(mat)
        meshes[name] = me
    return meshes

# 설계도: 위치, 가로 칸 수, 층 수, 문 (변, 칸), 창 규칙, 망가진 지붕 (칸, 변)
HOUSES = [
    dict(name="fisher", at=(0, 0),  w=3, floors=1, door=("S", 1), window=lambda s, i, f: i != 1, broken=[]),
    dict(name="smithy", at=(10, 0), w=2, floors=1, door=("E", 0), window=lambda s, i, f: s == "N", broken=[(1, "S")]),
    dict(name="elder",  at=(0, 10), w=4, floors=2, door=("S", 2), window=lambda s, i, f: f == 1 or i % 2 == 0, broken=[]),
]
PROPS = [("crate", (1.0, -1.2), 0.3), ("crate", (1.9, -1.0), 0.0), ("barrel", (4.8, -0.9), 0.0),
         ("barrel", (15.0, 0.4), 0.0), ("barrel", (15.1, 3.3), 0.0), ("crate", (5.5, 9.0), 0.6)]
DEPTH = 2                               # 깊이는 2칸 고정: 지붕이 양쪽에 한 줄씩
SIDES = {"S": 0.0, "N": math.pi, "W": -math.pi / 2, "E": math.pi / 2}

def place(coll, me, loc, rot_z):
    ob = bpy.data.objects.new(me.name.replace("kit_", ""), me)   # 메시 데이터 공유
    ob.location = loc
    ob.rotation_euler[2] = rot_z
    coll.objects.link(ob)

def build_house(meshes, spec):
    coll = bpy.data.collections.new(spec["name"])
    bpy.context.scene.collection.children.link(coll)
    x0, y0 = spec["at"]
    w, d, top = spec["w"], DEPTH, spec["floors"] * STORY
    edges = {"S": [(x0 + (i + .5) * GRID, y0) for i in range(w)],
             "N": [(x0 + (i + .5) * GRID, y0 + d * GRID) for i in range(w)],
             "W": [(x0, y0 + (i + .5) * GRID) for i in range(d)],
             "E": [(x0 + w * GRID, y0 + (i + .5) * GRID) for i in range(d)]}
    for side, cells in edges.items():
        for i, (x, y) in enumerate(cells):
            for f in range(spec["floors"]):
                if f == 0 and spec["door"] == (side, i):
                    piece = "door"
                elif spec["window"](side, i, f):
                    piece = "wall_window"
                else:
                    piece = "wall"
                place(coll, meshes[piece], (x, y, f * STORY), SIDES[side])
    for side, y, rot in (("S", y0 + GRID / 2, 0.0), ("N", y0 + 1.5 * GRID, math.pi)):
        for i in range(w):
            if (i, side) not in spec["broken"]:
                place(coll, meshes["roof"], (x0 + (i + .5) * GRID, y, top), rot)
        for i, x in ((0, x0 - 0.15), (w - 1, x0 + w * GRID + 0.15)):
            if (i, side) not in spec["broken"]:
                place(coll, meshes["roof_cap"], (x, y, top), rot)
    for x in (x0, x0 + w * GRID):
        # 박공 반쪽 두 장: 남쪽 칸은 +y로 오르고, 북쪽 칸은 반대로 돌려 -y로 오른다
        place(coll, meshes["gable"], (x, y0 + GRID / 2, top), math.pi / 2)
        place(coll, meshes["gable"], (x, y0 + 1.5 * GRID, top), -math.pi / 2)

def main():
    if "--" in sys.argv:
        out = sys.argv[sys.argv.index("--") + 1]
    else:
        out = bpy.path.abspath("//") or os.path.join(tempfile.gettempdir(), "m10_out")
    if bpy.app.background:
        for ob in list(bpy.data.objects):
            bpy.data.objects.remove(ob)
    meshes = build_kit(atlas_material())
    for spec in HOUSES:
        build_house(meshes, spec)
    props = bpy.data.collections.new("props")
    bpy.context.scene.collection.children.link(props)
    for name, (x, y), rot in PROPS:
        place(props, meshes[name], (x, y, 0), rot)
    os.makedirs(out, exist_ok=True)
    path = os.path.join(out, "village.glb")
    bpy.ops.export_scene.gltf(filepath=path, export_format="GLB")
    objs = [o for o in bpy.data.objects if o.type == "MESH"]
    print("KIT pieces:", len(meshes), "objects:", len(objs),
          "unique meshes:", len({o.data.name for o in objs}), "->", path)

main()
```

스크립트의 뼈대는 표 세 개입니다. `KIT`는 조각 이름에서 만드는 함수와 아틀라스 타일로, `HOUSES`는 집 한 채를 데이터 한 줄로, `PROPS`는 소품 배치를 담습니다. 집 종류가 늘어도 `if` 분기는 늘지 않고 설계도 줄만 늘어납니다. `fit_uv`는 조각마다 경계 상자를 구해 면의 지배 축으로 투영한 뒤 자기 타일 안에 넣습니다. 타일 가장자리에 `pad`를 두는 이유는 밉맵에서 옆 타일 색이 번지는 것을 막기 위해서입니다. 지붕 경사판은 정확히 한 칸 너비로 만들고 0.3 m 처마는 줄 양 끝의 `roof_cap`으로만 붙입니다. 경사판마다 처마를 붙이면 이웃 판과 같은 평면에서 0.6 m씩 겹치고, 아틀라스를 칠하는 순간 겹친 곳이 깜박입니다(z-fighting). 망가진 칸이 줄 끝이면 그 처마도 빠집니다. 소품은 상자와 통 두 종뿐인 **최소 소품 세트**입니다. 한 종을 더하려면 만드는 함수 하나, `KIT` 한 줄, 아틀라스의 빈 타일 한 칸(예: (3, 1))을 더하고 `PROPS`에 배치를 적습니다.

Blender 5.3에서 이 스크립트를 백그라운드로 실행한 결과는 조각 8종(타일 7칸), 객체 88개, 고유 메시 8개였습니다(측정). 지붕 줄마다 조각의 x 구간을 검사해 같은 평면에서 겹치는 곳이 0곳임도 확인했습니다(측정). 경사판마다 처마를 붙이면 같은 검사에서 11곳이 겹칩니다(측정). 지금 타일 색은 단색 자리표시자입니다. 실제 키트에서는 `kit_atlas` 이미지를 내보내 Krita 등에서 타일마다 붓 터치를 칠하고 다시 불러옵니다. 아틀라스 한 칸의 해상도는 모든 조각이 나눠 쓰므로, 벽처럼 화면을 많이 차지하는 조각에 더 큰 타일을 주는 식으로 배분을 조절합니다.

## 실습 2: three.js 키트 배치와 그리기 호출 비교

1. Vite 프로젝트에 `three`를 설치하고, 실습 1의 `village.glb`를 `public/`에 둡니다.
2. 아래 `batch.js`는 glTF 장면의 메시를 모아 `BatchedMesh` 하나로 바꿉니다. glTF에서 같은 mesh를 가리키는 노드는 three.js에서 같은 `geometry` 객체를 공유하므로, 고유 지오메트리만 `addGeometry`로 등록하고 노드마다 `addInstance`를 부릅니다.
3. `main.js`는 키트 전체에 툰 재질 하나를 입히고, 개별 메시 장면과 `BatchedMesh`를 함께 올린 뒤 `b` 키로 번갈아 보여 줍니다. 왼쪽 위에 그리기 호출과 삼각형 수가 찍힙니다.
4. 두 값을 표로 기록합니다. 같은 카메라에서 개별 메시와 `BatchedMesh`의 그리기 호출, 삼각형 수, 그리고 `WEBGL_multi_draw` 지원 여부를 적습니다.
5. 카메라를 돌려 집 한 채만 화면에 남겨 봅니다. 개별 메시는 화면 밖 메시가 컬링되어 호출이 줄고, `BatchedMesh`는 `perObjectFrustumCulled` 덕분에 안의 객체가 따로 컬링되어 삼각형 수가 줄어드는 것을 확인합니다.

```js
// batch.js: 같은 재질을 쓰는 키트 조각들을 BatchedMesh 하나로 합친다
import * as THREE from 'three';

export function toBatched(root) {
  root.updateMatrixWorld(true);
  const meshes = [];
  root.traverse((o) => { if (o.isMesh) meshes.push(o); });

  // glTF에서 같은 mesh를 가리키는 노드는 geometry 객체를 공유한다
  const geometries = [...new Set(meshes.map((m) => m.geometry))];
  let vertexCount = 0;
  let indexCount = 0;
  for (const g of geometries) {
    vertexCount += g.attributes.position.count;
    indexCount += g.index ? g.index.count : 0;
  }

  const batched = new THREE.BatchedMesh(meshes.length, vertexCount, indexCount, meshes[0].material);
  const geometryId = new Map(geometries.map((g) => [g, batched.addGeometry(g)]));
  for (const m of meshes) {
    const id = batched.addInstance(geometryId.get(m.geometry));
    batched.setMatrixAt(id, m.matrixWorld);
  }
  return { batched, meshCount: meshes.length, geometryCount: geometries.length };
}
```

```js
// main.js: 키트 마을을 개별 메시와 BatchedMesh로 번갈아 그리며 그리기 호출을 비교한다
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { toBatched } from './batch.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color('#bcd4e6');
const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 500);
camera.position.set(-10, 14, 16);
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(7, 0, -6);
controls.update();

const sun = new THREE.DirectionalLight('#fff2dd', 2.5);
sun.position.set(10, 20, 8);
scene.add(sun, new THREE.HemisphereLight('#dfe8ff', '#6b5a48', 1.2));

const gltf = await new GLTFLoader().loadAsync('village.glb');
const village = gltf.scene;

// 키트 전체가 아틀라스 한 장과 툰 재질 하나를 공유한다. 단계는 M5 기본 단계와 같은 3단 gradientMap([80, 170, 255])이다
let atlas = null;
village.traverse((o) => { if (o.isMesh) atlas ??= o.material.map; });
if (atlas) atlas.magFilter = THREE.NearestFilter;
const ramp = new THREE.DataTexture(new Uint8Array([80, 170, 255]), 3, 1, THREE.RedFormat);
ramp.colorSpace = THREE.NoColorSpace;
ramp.minFilter = ramp.magFilter = THREE.NearestFilter;
ramp.generateMipmaps = false;
ramp.needsUpdate = true;
const kitMaterial = new THREE.MeshToonMaterial({ map: atlas, gradientMap: ramp });
village.traverse((o) => { if (o.isMesh) o.material = kitMaterial; });

const { batched, meshCount, geometryCount } = toBatched(village);
scene.add(village, batched);

const hud = document.createElement('pre');
hud.style.cssText = 'position:fixed;left:12px;top:12px;margin:0;font:13px monospace';
document.body.appendChild(hud);

let useBatch = false;
const show = () => { village.visible = !useBatch; batched.visible = useBatch; };
show();
addEventListener('keydown', (e) => {
  if (e.key === 'b') { useBatch = !useBatch; show(); }
});

renderer.setAnimationLoop(() => {
  controls.update();
  renderer.render(scene, camera);
  const { calls, triangles } = renderer.info.render;     // autoReset: render()마다 0부터 센다
  hud.textContent = `${useBatch ? 'BatchedMesh' : '개별 메시'} [b로 전환]\n` +
    `meshes ${meshCount} / geometries ${geometryCount}\n` +
    `draw calls ${calls}  triangles ${triangles}`;
});
```

이 코드를 three.js r187과 macOS의 헤드리스 Chrome(SwiftShader 소프트웨어 렌더러, `WEBGL_multi_draw` 지원)에서 실행한 결과는 다음과 같습니다(측정). 삼각형 수는 같고 그리기 호출만 줄어듭니다. 프레임 시간은 소프트웨어 렌더러라 의미가 없어 재지 않았고, 휴대폰 측정은 M12에서 합니다.

| 그리기 방식 | 메시 / 지오메트리 | 그리기 호출 | 삼각형 |
| --- | --- | --- | --- |
| 개별 메시 | 88 / 8 | 88 | 2,088 |
| `BatchedMesh` | 88 / 8 | 1 | 2,088 |

`BatchedMesh`가 늘 이기는 것은 아닙니다. 안의 객체 하나를 옮기면 `setMatrixAt`을 다시 불러야 하고, 재질이 다른 조각(유리창, 물)은 따로 묶어야 합니다. 그래서 움직이지 않는 건축은 구간마다 `BatchedMesh` 하나로, 같은 소품을 대량으로 깔 때는 `InstancedMesh`로, 상호작용하는 문이나 상자는 개별 메시로 두는 식으로 나눕니다. 구간 단위로 묶는 방법은 M12에서 다룹니다.

## 산출물과 완료 기준

산출물은 건축 언어 메모 한 쪽, `m10_kit.py`와 그 결과인 `village.glb`, 그리고 그리기 호출 비교표입니다.

- [ ] **건축 언어**: 세계관 질문 세 개에 대한 답과, 레퍼런스에서 무엇을 해체해 가져왔는지 적은 메모
- [ ] **모듈식 키트**: 격자 단위 벽·창 벽·문·지붕·박공 조각으로 설계도만 다른 집 세 채를 조립했다
- [ ] **소품과 재질 공유**: 키트와 소품이 아틀라스 한 장과 재질 하나를 공유하고, 개별 메시와 `BatchedMesh`의 그리기 호출을 같은 카메라에서 비교한 표가 있다

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 건물은 상자 프리미티브였고 계획한 소품 150개는 2D 시트로만 존재했습니다. 재질은 정점 색 채널의 값을 ID로 읽어 골랐는데, 이 방식은 누군가 정점 색을 다시 칠하는 순간 깨집니다. 이 모듈이 재질을 하나로 두고 조각의 정체를 UV가 가리키는 아틀라스 타일로 정하는 이유가 여기에 있습니다. 소품은 시트에서 키트 조각 하나로 옮겨야 비로소 장면에 놓을 수 있습니다.

## 정리

- 건축은 형태가 아니라 질문에서 시작합니다. 호요버스 자료에서도 선주 나부의 질문, 침옥곡의 물과 휘주 건축, ZZZ의 "주민의 하루"가 건물을 정했습니다([공식]·[공식·보도]).
- 세 번째 질문 "무엇이 망가졌는가"가 마을에 시간을 줍니다. 망가짐도 같은 그림체로 칠합니다.
- 모듈식 키트에 대한 호요버스의 공식 진술은 없습니다. 격자 키트는 일반 기법이고, 격자는 캐릭터 키에서 출발합니다.
- 키트 전체가 아틀라스 한 장과 재질 하나를 쓰면 `BatchedMesh` 하나로 묶을 수 있고, 측정한 마을에서 그리기 호출이 88에서 1로 줄었습니다.
- 집의 차이는 코드가 아니라 설계도 데이터에 둡니다. 새 집은 한 줄입니다.

### 다음 학습 (Next Learning)

- 이전: [M9 스타일라이즈드 식생](/2026/11/21/hoyo-style-m9-foliage.html)
- 다음: [M11 하늘·대기·시간대 조명과 후처리](/2026/11/21/hoyo-style-m11-sky-atmosphere-time-of-day.html)
- [HoYo-Style 3D 오버뷰 커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보: F11 **Stylized-Architecture-and-Props**(건축 언어, 격자 키트, 아틀라스, 배칭), F14 **Blender-Python-Asset-Pipeline**(키트 생성과 검사, glTF 내보내기 자동화)

## 참고 자료

**[공식] 호요버스 자료**

- [Honkai: Star Rail 선주 나부 공지(HoYoLAB)](https://www.hoyolab.com/article/18334540). 본문이 이미지라 텍스트로 확인하지 못함
- [Genshin Impact Game Art Exhibition 보도자료(폰타인)](https://www.gamespress.com/Genshin-Impact-Game-Art-Exhibition-Reveals-the-Making-of-Its-New-Fanta), HoYoverse via Games Press, 2023-08-04

**[공식·보도] 인터뷰와 보도**

- Siliconera, [선주 나부와 휘주 건축](https://www.siliconera.com/honkai-star-rail-xianzhou-luofu-inspired-by-pre-qin-dynasty-myth-golden-era-sci-fi/), 2023-05-08
- ONE Esports, [선주 나부 디자인](https://www.oneesports.gg/honkai-star-rail/xianzhou-luofu-honkai-star-rail/), 2024-02-05
- MoguLive, [침옥곡 정보](https://www.moguravr.com/?p=244414), 2024-01-22
- 패미통, [원신 3주년 인터뷰(폰타인)](https://www.famitsu.com/news/202309/28318660.html), 2023-09-28
- 패미통, [ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956), 2025-01-02
- Siliconera, [뉴에리두](https://www.siliconera.com/new-eridu-in-zenless-zone-zero-is-a-melting-pot-of-species/), 2023-12-29
- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰(Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html), 2024-12-11
- Yahoo Gaming SEA, [레퍼런스의 해체와 재창조](https://malaysia.news.yahoo.com/genshin-impact-completely-fictional-fantasy-world-not-realistic-154715370.html), 2022-10-05
- Yahoo Gaming SEA, [스타레일 1주년 회고](https://malaysia.news.yahoo.com/honkai-star-rail-developers-reflect-on-games-successful-first-year-from-interacting-with-trash-cans-to-qingques-work-to-live-attitude-133037876.html), 2024-04-15

**[커뮤니티]**

- [Level Design Postmortem: Sixth Street (Zenless Zone Zero)](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-), Game Developer 블로그 재게시, 2024-07-29. 작성자가 전직 ZZZ 레벨 디자이너라고 밝힌 개인 회고

**[비HoYo 공식] 도구 문서**

- three.js: [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html), [webgl_mesh_batch 예제](https://threejs.org/examples/webgl_mesh_batch.html), [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html), [WebGLRenderer(info)](https://threejs.org/docs/pages/WebGLRenderer.html), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html)
- Blender: [glTF 2.0 내보내기(4.2 문서)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

**찾지 못한 것.** 호요버스가 모듈식 건축 키트를 쓴다는 공식 진술, 원신·스타레일·ZZZ 건물의 격자 단위나 텍스처 아틀라스 구성을 설명한 공식 자료나 역분석, 앰포리어스·페나코니 건축을 텍스트로 설명한 공식 글.
