---
layout: post
title: "HoYo-Style 3D M7: 월드·레벨 디자인, 레이아웃과 랜드마크"
date: 2026-11-21 00:08:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, level-design, game-dev]
published: true
excerpt: "원신의 랜드마크 첫 목적지, 스타레일의 밀도 높은 도시, ZZZ 6번가 회고를 근거로 '지도 없이 길 찾기'를 설계합니다. 버블 다이어그램으로 동선도를 그리고, 캐릭터 키 기준 치수표로 Blender 그레이박스를 스크립트로 생성한 뒤, three.js 3인칭 걷기로 지점마다 다음 목적지가 화면에 보이는지 기록합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="회색 상자만으로 만든 작은 지역을 3인칭 카메라로 캐릭터 뒤에서 본 장면. 화면 아래 가운데에 강조색 캡슐 캐릭터가 길 위에 서 있다. 길은 앞쪽 갈림길에서 두 갈래로 나뉘고, 갈림길에는 표지 기둥이 서 있다. 왼쪽 갈래 길가에는 지붕 있는 쉼터가 있고, 멀리 언덕 위에 탑이 보인다. 화면 왼쪽 위에는 검사 표지 두 개가 떠 있다: 다음 목적지(갈림길) 보임, 랜드마크 화면 높이 29퍼센트. 탑 옆의 괄호가 탑이 화면 높이의 29퍼센트를 차지한다는 것을 보여 준다. 아래 줄: 3인칭 카메라는 캐릭터 4미터 뒤, 눈높이보다 1미터 위." viewBox="0 0 320 214" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>칠하기 전에 걷기 — 그레이박스 지역을 3인칭 카메라로 검사하는 장면</title>
  <defs>
    <clipPath id="m7-hdr-frame"><rect x="12" y="12" width="296" height="167" rx="3"/></clipPath>
  </defs>
  <rect x="12" y="12" width="296" height="167" rx="3" fill="var(--bg-light)"/>
  <g clip-path="url(#m7-hdr-frame)">
    <rect x="12" y="98" width="296" height="81" fill="currentColor" fill-opacity="0.07"/>
    <path d="M140,98 C175,88 195,72 228,72 C262,72 282,88 316,98 Z" fill="currentColor" fill-opacity="0.14"/>
    <g fill="currentColor" fill-opacity="0.12">
      <rect x="24" y="88" width="14" height="10"/><rect x="42" y="92" width="10" height="6"/>
      <rect x="286" y="102" width="16" height="12"/>
    </g>
    <g fill="currentColor" fill-opacity="0.22">
      <path d="M104,179 L216,179 L180,122 L164,122 Z"/>
      <path d="M164,122 L172,122 L126,104 L118,104 Z"/>
      <path d="M118,104 L126,104 C160,96 190,92 222,79 L216,79 C186,90 150,95 118,104 Z"/>
      <path d="M176,122 L182,122 C214,112 240,104 262,92 L257,91 C236,102 206,111 176,122 Z"/>
    </g>
    <path d="M160,179 L172,122" stroke="currentColor" stroke-opacity="0.3" stroke-width="1" stroke-dasharray="4 4"/>
    <g fill="currentColor">
      <rect x="74" y="112" width="40" height="4" fill-opacity="0.3"/>
      <rect x="78" y="96" width="2.5" height="16" fill-opacity="0.55"/><rect x="107" y="96" width="2.5" height="16" fill-opacity="0.55"/>
      <path d="M70,96 L118,96 L114,90 L74,90 Z" fill-opacity="0.6"/>
    </g>
    <g fill="currentColor">
      <rect x="216" y="70" width="22" height="4" fill-opacity="0.45"/>
      <rect x="221" y="38" width="12" height="33" fill-opacity="0.6"/>
      <rect x="225" y="62" width="4" height="8" fill="var(--bg-light)"/>
      <path d="M217,39 L227,26 L237,39 Z" fill-opacity="0.75"/>
    </g>
    <rect x="184" y="100" width="2.5" height="22" fill="currentColor" fill-opacity="0.7"/>
    <rect x="181" y="97" width="8.5" height="5" fill="currentColor" fill-opacity="0.8"/>
    <g fill="none" stroke="var(--accent-color)" stroke-width="1.6">
      <path d="M176,93 L176,89 L180,89 M190,89 L194,89 L194,93 M194,104 L194,108 L190,108 M180,108 L176,108 L176,104"/>
    </g>
    <ellipse cx="160" cy="172" rx="13" ry="3" fill="currentColor" fill-opacity="0.25"/>
    <rect x="151" y="128" width="18" height="44" rx="9" fill="var(--accent-color)"/>
    <g stroke="var(--accent-color)" stroke-width="1.6" fill="none">
      <path d="M246,26 L250,26 L250,74 L246,74"/>
    </g>
    <text x="255" y="54" font-size="12" font-weight="700" fill="var(--accent-color)">29%</text>
    <g font-size="11" fill="currentColor">
      <text x="94" y="85" text-anchor="middle">쉼터</text>
      <text x="198" y="118">갈림길 표지</text>
      <text x="145" y="150" text-anchor="end">캐릭터 (키 H)</text>
    </g>
    <rect x="18" y="18" width="134" height="19" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.2"/>
    <text x="24" y="31.5" font-size="11" font-weight="700" fill="currentColor">다음 목적지(갈림길) 보임</text>
    <rect x="18" y="41" width="134" height="19" rx="3" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.2"/>
    <text x="24" y="54.5" font-size="11" font-weight="700" fill="currentColor">랜드마크 화면 높이 29%</text>
  </g>
  <rect x="12" y="12" width="296" height="167" rx="3" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <text x="160" y="200" text-anchor="middle" font-size="11" fill="var(--text-light)">3인칭 카메라: 캐릭터 4m 뒤, 눈높이보다 1m 위</text>
</svg>
<figcaption>칠하기 전에 걷는다. 시작점에서 본 회색 상자 지역으로, 검사 표지의 값은 본문 검사표의 시작점 행(다음 목적지 보임, 랜드마크 29%)이다. 배치와 검사 방법은 이 커리큘럼의 설계다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M6b 2차 움직임, 액션 연출, 애니메이션 상태 머신](/2026/11/23/hoyo-style-m6b-secondary-motion-action-state-machine.html) · 다음: [M8 지형과 풍경](/2026/11/21/hoyo-style-m8-terrain-landscape.html)

## 이 모듈에서 할 일

원신이 사랑받는 이유의 절반은 걸어 보고 싶은 월드입니다. 그런데 그 월드를 만드는 첫 단계는 풀이나 하늘을 칠하는 일이 아닙니다. **칠하기 전에 걷는 일**입니다. 회색 상자만으로 길, 갈림길, 쉼터, 랜드마크를 놓고, 지도 없이 걸어도 다음에 갈 곳이 보이는지 확인합니다. 보이지 않으면 아무리 예쁘게 칠해도 플레이어는 길을 잃습니다.

M7은 월드 트랙(M7~M12)의 첫 모듈입니다. 캐릭터 트랙이 M1의 토폴로지에서 시작하듯, 월드 트랙은 이 모듈의 **동선도와 치수표**에서 시작합니다. 여기서 만든 그레이박스 위에 M8이 지형을, M9가 식생을, M10이 건축을 얹습니다. 그래서 이 모듈의 산출물은 캐릭터의 베이스 메시만큼 중요합니다.

## 학습 목표

1. 원신·스타레일·ZZZ가 월드와 공간에 대해 공개적으로 말한 것을 **공식·보도·커뮤니티로 나눠** 설명하고, 공식 레벨 디자인 규칙을 찾지 못했음을 밝힌다.
2. 장소와 기능을 버블 다이어그램으로 묶고, 그것을 시작점·갈림길·쉼터·랜드마크·돌아오는 길이 있는 **동선도**로 바꾼다.
3. 캐릭터 키를 기준으로 길 폭·계단·문·쉼터·랜드마크 높이의 **치수표**를 만들고, 그것이 출발 가설임을 표시한다.
4. 동선도와 치수표를 데이터로 적어 Blender Python으로 그레이박스(땅, 길 두 갈래, 쉼터, 언덕 위 탑)를 생성하고, 지점별 시야를 Blender 안에서 검사하고 렌더한다.
5. three.js에서 그레이박스를 3인칭으로 걷고, 지점마다 다음 목적지와 랜드마크를 NDC로 투영해 **화면 안에 있는가, 가려졌는가, 화면 높이의 몇 %인가**를 기록한다.
6. 검사에서 실패한 지점을 고치고, 수정 전후의 표를 남긴다.

## 개념: 탐험이 핵심이고, 랜드마크가 첫 목적지다

먼저 분명히 해 둡니다. **원신의 레벨 디자인 규칙을 정리한 공식 자료는 찾지 못했습니다.** 일곱 신상이나 순간이동 포인트를 시선의 기준점으로 쓴다는 원칙, 상호작용 오브젝트의 색 규칙도 공식 자료로 확인하지 못했습니다. 아래는 제작진이 인터뷰와 발표 초록에서 말한 의도이고, 이 모듈의 체크리스트는 그 의도에서 이 커리큘럼이 뽑아낸 것입니다.

- 원신 제작진은 게임플레이 경험의 핵심이 **오픈 월드 탐험**이라고 말했습니다([공식·보도] [Noisy Pixel 인터뷰](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)). 계림 협업 다큐멘터리는 "플레이어가 오래 머물며 탐험하고 싶은 오픈 월드"를 가장 큰 바람으로 적습니다([공식] [HoYoLAB, 계림 편](https://www.hoyolab.com/article/96306)).
- 폰타인을 열 때 제작진은 수메르와의 경계에 순간이동 포인트를 열어 **탐험의 문턱을 낮췄고**, 처음 가 볼 곳으로 다른 지역에서 보기 어려운 **대폭포의 경관**을 추천했습니다([공식·보도] [AUTOMATON 인터뷰](https://automaton-media.com/articles/interviewsjp/20230927-266033/)). 이 추천은 멀리 보이는 경관을 새 지역의 첫 목적지로 둔 것으로 읽을 수 있습니다(이 커리큘럼의 해석). 같은 인터뷰는 물속에서 거리감이 흐려져 카메라와 기울기를 조정했다고도 말합니다. 공간의 읽힘이 카메라와 묶여 있다는 뜻입니다.
- 원신 리드 레벨 디자이너 Terry Li의 GDC 2024 발표는 여름 이벤트 맵이 기한과 단계가 있다는 점에서 상설 오픈 월드와 다르다고 말합니다. 초록은 테마 퀘스트에 기한을 두는 법, **새 구역을 자연스럽게 드러내는 법**, 활동을 탐험 안에 녹이는 법을 다룬다고 적습니다([공식] [GDC Vault](https://gdcvault.com/play/1034374/-Genshin-Impact-Creating-Time)). 초록만 확인했고 발표 본문의 규칙은 확인하지 못했습니다.
- 플레이어 쪽에서 본 수메르의 길 안내 장치(네잎 표식, 스태미나 꽃, 원소 퍼즐)는 비평 기사가 정리했습니다([커뮤니티] [Kotaku](https://kotaku.com/genshin-impact-hoyoverse-sumeru-3-0-botw-1849469550)). 개발자 발언이 아니므로 "플레이어가 읽은 장치"의 체크리스트로만 씁니다.

## 개념: 넓이 대신 밀도, 진짜 대신 살아 있는

스타레일과 ZZZ는 넓은 오픈 월드 대신 **촘촘한 공간**으로 답합니다. 월드 트랙이 원신식 들판만 다루지 않는 이유입니다.

- 스타레일 리드 게임 디자이너 Chengnan An은 NPC나 사물과 재미있는 대화를 나눌 수 있는 **밀도 높은 도시 풍경**을 만든다고 말하고([공식·보도] [Anime News Network](https://animenewsnetwork.com/interview/2025-04-28/honkai-star-rail-lead-game-designer-chengnan-an-on-creating-an-immersive-world/.223853)), 행성 하나를 "캐릭터와 이야기의 무대"로 본다고 말합니다([공식·보도] [Gaming Age](https://gaming-age.com/2025/04/a-chat-with-honkai-star-rails-lead-game-designer-chengnan-an/amp)). 쓰레기통과 상호작용하는 농담 같은 작은 장치에 대한 플레이어 반응을 적극 반영한다고도 했습니다([공식·보도] [Yahoo Gaming SEA](https://malaysia.news.yahoo.com/honkai-star-rail-developers-reflect-on-games-successful-first-year-from-interacting-with-trash-cans-to-qingques-work-to-live-attitude-133037876.html)).
- ZZZ 프로듀서 Zhenyu Li는 뉴에리두를 "진짜 도시"가 아니라 "살아 있는 도시"라고 부릅니다. 6번가에는 진행에 필요한 가게를 촘촘히 두고, 루미나 스퀘어는 넓은 길과 다리 위 전망, 옥상으로 가는 계단으로 의도적으로 더 열어 두었습니다. 두 곳 모두 팀이 원하는 규모에는 아직 "충분하지 않다"고도 말했습니다([공식·보도] [PCGamesN](https://pcgamesn.com/zenless-zone-zero/preview)).
- ZZZ의 장면 디자인은 포스터 한 장까지 **정보 밀도**를 중시하고([공식·보도] [패미통](https://www.famitsu.com/article/202501/27956)), 거리의 디테일은 "이 주민은 오늘 무엇을 할까"라는 질문에서 출발합니다([공식·보도] [Game*Spark](https://www.gamespark.jp/article/2024/12/11/147674.html)). 오락실과 비디오 대여점 같은 가게는 프로듀서의 어린 시절 기억에서 왔다고 보도되었습니다([공식·보도] [Siliconera](https://www.siliconera.com/new-eridu-in-zenless-zone-zero-is-a-melting-pot-of-species/)).

정리하면 넓은 지역은 **멀리 보이는 목적지**로, 좁은 지역은 **가까이 읽히는 밀도**로 플레이어를 끕니다. 이 모듈의 그레이박스는 앞의 것을 연습하고, 밀도는 M10의 소품과 건축에서 채웁니다.

## 개념: 6번가 회고에서 배우는 동선도와 치수

가장 구체적인 자료는 ZZZ에서 일했던 레벨 디자이너가 쓴 6번가 회고입니다. 호요버스 공식 채널이 아니라 전직 개발자의 블로그이므로 **[커뮤니티]**로 표시하고, 회고자 개인의 관점으로 읽습니다([커뮤니티] [Game Developer, Level Design Postmortem: Sixth Street](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-)).

- 허브는 시작 메뉴 역할도 하므로 플레이어가 기능을 찾아 헤매지 않게 **지점 사이의 이동 시간을 통제**했습니다.
- 기능을 공간·시간·시야 요소로 **버블 다이어그램**에 그리고, 관련 기능을 한 구역으로 묶었습니다. 실제 거리의 업종 배치와 도시 계획 이론은 공부했지만 복사하지는 않았습니다.
- 핵심 가게를 **노드**로 두고, 비디오 가게 정면 주변을 굽은 길로 감싸 정면을 강조했습니다.
- 전투용 치수를 마을에 그대로 쓰자 공간이 너무 커져 **모퉁이 가게가 경기장만큼** 보였습니다.

마지막 실패가 이 모듈의 치수표가 "전투"가 아니라 "탐험과 마을"을 위한 것인 이유입니다. 전투 공간은 따로 재야 합니다.

### 버블 다이어그램에서 동선도로

1. **장소와 기능 적기.** 시작점(출발), 갈림길(선택), 쉼터(쉬기, 다음 목표 보기), 랜드마크(목표).
2. **관계 세 가지 긋기.** 인접(걸어서 이어짐), 시간(몇 초 걸려야 함), 시야(여기서 저기가 보여야 함)라는 세 요소는 6번가 회고([커뮤니티])에서 왔습니다. 이것을 선의 종류로 구분하는 방법과 배치, 시간 숫자는 이 커리큘럼의 출발 가설입니다.
3. **동선도로 바꾸기.** 인접 관계는 길, 시야 관계는 시야선이 됩니다. 랜드마크에서 갈림길로 내려오는 **돌아오는 길**을 하나 더해 같은 길을 되짚지 않게 합니다. 커리큘럼 포스트의 [M7 동선도](/2026/11/21/hoyo-style-3d-overview-curriculum.html#m7-월드레벨-디자인-레이아웃과-랜드마크)가 이 단계의 결과입니다.
4. **데이터로 적기.** 동선도를 아래와 같은 목록으로 적습니다. 이 목록 하나를 Blender 생성기가 읽어 그레이박스를 만들고, three.js 검사가 GLB의 노드 이름과 커스텀 속성으로 다시 읽습니다. 두 도구가 같은 데이터를 보므로 결과가 어긋나지 않습니다.

```text
stop            서 있는 곳     표지(멀리서 읽히는 것)         다음
WP_1_start      (0, -45)      없음                            WP_2_fork      약 30m, 4m/s로 약 8초
WP_2_fork       (5, -15)      기둥 꼭대기 바로 위             WP_3_rest      약 30m, 약 8초
WP_3_rest       (-4, 14)      길 옆 쉼터의 지붕               WP_4_landmark  약 24m, 약 6초
WP_4_landmark   (10, 33)      탑의 아래·중간·꼭대기           (돌아오는 길로 갈림길까지)
```

<figure class="post-figure">
<svg role="img" aria-label="버블 다이어그램이 동선도로 바뀌는 과정을 위아래 두 칸으로 그린 그림. 인접·시간·시야라는 세 요소는 ZZZ 6번가 회고(전직 레벨 디자이너의 블로그, 커뮤니티)에서 왔고, 그것을 선의 종류로 구분하는 방법과 배치, 초 단위 시간은 이 커리큘럼의 출발 가설이다. 위 칸 버블 다이어그램: 네 개의 버블 시작, 선택, 쉬기, 목표. 시작과 선택, 선택과 쉬기, 쉬기와 목표가 실선(인접, 걸어서 이어짐)으로 이어지고, 각 실선에는 약 8초, 약 8초, 약 6초라는 시간 숫자가 붙어 있다. 시작에서 목표로는 강조색 점선(시야, 여기서 저기가 보여야 함)이 그어져 있다. 가운데 화살표: 관계가 길과 시야선이 된다. 아래 칸 동선도: 같은 자리의 버블이 노드가 되어 1 시작점, 2 갈림길, 3 쉼터, 4 언덕 위 탑을 길이 잇는다. 쉼터는 길 위가 아니라 길 옆에 있다. 시작점에서 탑으로 시야선이 그어져 있고, 탑에서 갈림길로 내려오는 점선이 돌아오는 길이다." viewBox="0 0 320 680" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>버블 다이어그램에서 동선도로 — 관계가 길과 시야선이 된다</title>
  <defs>
    <marker id="m7-bub-sight" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/></marker>
    <marker id="m7-bub-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">버블 다이어그램에서 동선도로</text>
  <rect x="22" y="31" width="276" height="20" rx="3" fill="var(--bg-panel)" stroke="var(--text-light)" stroke-width="1.4" stroke-dasharray="4 3"/>
  <text x="160" y="45" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">방법: 6번가 회고 [커뮤니티] · 배치: 출발 가설</text>
  <rect x="12" y="60" width="296" height="232" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.2"/>
  <text x="22" y="80" font-size="12" font-weight="700" fill="currentColor">1. 버블: 기능과 관계</text>
  <line x1="93" y1="243.1" x2="147" y2="226.9" stroke="currentColor" stroke-width="2.2"/>
  <line x1="152.1" y1="204.1" x2="97.9" y2="155.9" stroke="currentColor" stroke-width="2.2"/>
  <line x1="103.8" y1="137" x2="216.2" y2="123" stroke="currentColor" stroke-width="2.2"/>
  <line x1="90.7" y1="234.2" x2="217.8" y2="137" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="2 3" marker-end="url(#m7-bub-sight)"/>
  <rect x="99" y="226" width="42" height="18" rx="9" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <text x="120" y="239" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">약 8초</text>
  <rect x="104" y="171" width="42" height="18" rx="9" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <text x="125" y="184" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">약 8초</text>
  <rect x="139" y="121" width="42" height="18" rx="9" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="134" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">약 6초</text>
  <circle cx="70" cy="250" r="24" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="70" y="254" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">시작</text>
  <circle cx="170" cy="220" r="24" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="170" y="224" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">선택</text>
  <circle cx="80" cy="140" r="24" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="80" y="144" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">쉬기</text>
  <circle cx="240" cy="120" r="24" fill="var(--bg-panel)" stroke="currentColor" stroke-width="2"/>
  <text x="240" y="124" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">목표</text>
  <line x1="112" y1="300" x2="112" y2="344" stroke="currentColor" stroke-width="2.4" marker-end="url(#m7-bub-arrow)"/>
  <text x="124" y="327" font-size="12" font-weight="700" fill="currentColor">관계 → 길과 시야선</text>
  <rect x="12" y="352" width="296" height="232" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.2"/>
  <text x="22" y="372" font-size="12" font-weight="700" fill="currentColor">2. 동선도: 노드와 길</text>
  <path d="M190,438 C210,420 270,420 290,438 Z" fill="currentColor" fill-opacity="0.14"/>
  <path d="M70,542 L170,512 L102,438 L234,430" fill="none" stroke="currentColor" stroke-opacity="0.22" stroke-width="10" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M70,542 L170,512 L102,438 L234,430" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round"/>
  <path d="M252,432 C310,472 240,532 182,514" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#m7-bub-arrow)"/>
  <text x="300" y="546" text-anchor="end" font-size="11" fill="currentColor">돌아오는 길</text>
  <line x1="78.1" y1="536.1" x2="227.1" y2="427.4" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="2 3" marker-end="url(#m7-bub-sight)"/>
  <g fill="currentColor">
    <rect x="66" y="424" width="28" height="5" fill-opacity="0.7"/>
    <rect x="69" y="429" width="2.5" height="12" fill-opacity="0.6"/><rect x="88.5" y="429" width="2.5" height="12" fill-opacity="0.6"/>
  </g>
  <g fill="currentColor">
    <rect x="234" y="404" width="12" height="26" fill-opacity="0.6"/>
    <path d="M230,405 L240,392 L250,405 Z" fill="var(--accent-color)"/>
  </g>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="2">
    <circle cx="70" cy="542" r="7"/>
    <circle cx="170" cy="512" r="7"/>
    <circle cx="102" cy="438" r="7"/>
  </g>
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="82" y="564">① 시작점</text>
    <text x="158" y="538">② 갈림길</text>
    <text x="22" y="414">③ 쉼터 (길 옆)</text>
    <text x="240" y="384" text-anchor="middle">④ 언덕 위 탑</text>
  </g>
  <line x1="18" y1="606" x2="44" y2="606" stroke="currentColor" stroke-width="2.2"/>
  <text x="52" y="610" font-size="11" fill="currentColor">인접: 걸어서 이어짐 → 길</text>
  <line x1="18" y1="626" x2="42" y2="626" stroke="var(--accent-color)" stroke-width="2" stroke-dasharray="2 3" marker-end="url(#m7-bub-sight)"/>
  <text x="52" y="630" font-size="11" fill="currentColor">시야: 여기서 저기가 보여야 함 → 시야선</text>
  <rect x="16" y="637" width="30" height="16" rx="8" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.2"/>
  <text x="31" y="649" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">초</text>
  <text x="52" y="650" font-size="11" fill="currentColor">시간: 몇 초 걸려야 함</text>
  <line x1="18" y1="666" x2="42" y2="666" stroke="currentColor" stroke-width="2" stroke-dasharray="7 4" marker-end="url(#m7-bub-arrow)"/>
  <text x="52" y="670" font-size="11" fill="currentColor">돌아오는 길: 같은 길을 되짚지 않게</text>
</svg>
<figcaption>인접·시간·시야라는 세 요소는 6번가 회고([커뮤니티])에서 왔고, 그것을 선의 종류로 나누는 방법과 배치, 초 단위 시간은 이 커리큘럼의 출발 가설이다. 인접은 길이, 시야는 시야선이 되고, 돌아오는 길을 하나 더한다.</figcaption>
</figure>

### 캐릭터 키 기준 치수표 (이 커리큘럼의 출발 가설)

호요버스의 치수 규칙은 공개되지 않았습니다. 아래 표는 캐릭터 키 H를 단위로 삼은 **이 커리큘럼의 출발 가설**이고, 걷기 검사로 고칩니다. H는 M1에서 정한 내 캐릭터의 키이며 예시는 1.6m입니다.

| 항목 | H 배수 | H = 1.6m | 의도 |
| --- | --- | --- | --- |
| 주 길 폭 | 2.0H | 3.2m | 둘이 나란히 걷고 3인칭 카메라가 길 가장자리까지 보는 폭 |
| 갈래 길·돌아오는 길 폭 | 1.2H | 1.9m | 주 길보다 좁아 "덜 중요한 길"로 읽힘 |
| 계단 한 단 높이 / 디딤 | 0.1H / 0.2H | 16cm / 32cm | 캐릭터 발이 디딤에 다 들어감 |
| 문 폭 / 높이 | 0.75H / 1.5H | 1.2m / 2.4m | 캐릭터보다 확실히 커서 "들어갈 수 있다"고 읽힘 |
| 쉼터 바닥 / 지붕 높이 | 4H / 1.6H | 6.4m / 2.6m | 서너 명이 머무는 크기 |
| 랜드마크 높이 | 12H | 19.2m | 시작점(약 85m 거리)에서 화면 높이의 4분의 1 이상 |
| 눈높이 / 3인칭 카메라 | 0.9H / 4m 뒤, 눈높이 + 1m | 1.44m | 검사 카메라와 게임 카메라를 같게 둠 |

길 폭과 문 높이는 캐릭터만이 아니라 **카메라**의 영향을 받습니다. 아래 실습에서 쉼터 지붕이 3인칭 카메라 위를 덮어 랜드마크를 가린 것이 그 예입니다.

동선도에서 검사 표까지, 이 모듈의 흐름을 한 장으로 보면 다음과 같습니다.

```mermaid
flowchart TB
    BB["버블 다이어그램<br/>장소 · 기능 · 관계"] --> RT["동선도와 STOPS 데이터"]
    RT --> DM["치수표<br/>캐릭터 키 H의 배수"]
    DM --> GEN["Blender 그레이박스 생성기"]
    GEN --> BV["Blender 시야 검사<br/>지점별 렌더"]
    BV --> GLB["GLB<br/>노드 이름 WP_ · SIGN_<br/>marker_prefix 속성"]
    GLB --> TV["three.js 3인칭 걷기<br/>NDC 검사"]
    TV --> CK{"지점마다 다음 목적지와<br/>랜드마크가 보이나?"}
    CK -->|"아니오"| FIX["실패 지점 수정<br/>예: 쉼터를 길 옆으로"]
    FIX --> RT
    CK -->|"예"| SAME["같은 표가 두 도구에서 일치"]
```

## 실습 1: Blender에서 그레이박스 생성하고 시야 검사하기

1. 동선도 목록을 스크립트의 `STOPS`에, 치수표를 `M`에 옮깁니다. 표지(sign)는 그 장소를 멀리서 알아보게 하는 지점입니다. 갈림길은 기둥 꼭대기 바로 위, 쉼터는 지붕, 랜드마크는 탑의 아래·중간·꼭대기 세 점입니다.
2. 스크립트를 실행하면 땅(코사인 언덕 하나), 주 길과 돌아오는 길(Catmull-Rom 곡선을 따라 만든 띠), 쉼터(바닥·벤치·기둥·지붕), 랜드마크(기단·탑신·문·지붕·계단 여섯 단), 갈림길 표지 기둥이 생깁니다. 지점마다 `WP_` 빈 오브젝트와 `SIGN_` 빈 오브젝트가 생기고, `marker_prefix` 커스텀 속성에 그 장소를 이루는 오브젝트 이름의 접두어를 적습니다.
3. 지점마다 검사 카메라를 3인칭 위치(다음 지점 반대쪽으로 4m 뒤, 눈높이보다 1m 위, 가로 시야각 60도)에 두고 다음 장소의 표지를 바라보게 합니다. 표지를 `world_to_camera_view`로 투영해 화면 안(0~1)에 있는지 보고, `scene.ray_cast`로 카메라와 표지 사이를 다른 물체가 막는지 봅니다([비HoYo 공식] [bpy_extras.object_utils](https://docs.blender.org/api/current/bpy_extras.object_utils.html)). 막은 물체가 그 장소 자신의 일부(접두어가 같음)라면 보인 것으로 칩니다.
4. 랜드마크는 모든 지점에서 따로 검사하고, 화면 안에 들어온 세 표지의 세로 범위로 **화면 높이의 몇 %**를 차지하는지 적습니다.
5. `--render`를 붙이면 지점마다 Workbench로 480×270 시야 렌더를 저장합니다.

```bash
blender --factory-startup -b --python greybox.py -- /tmp/greybox --render
```

이 스크립트는 위 명령처럼 백그라운드 실행용입니다. 장면을 비우는 `read_factory_settings` 줄을 `if bpy.app.background:`로 감싼 것은 열려 있는 Blender에서 실행하면 저장하지 않은 장면이 지워지기 때문입니다.

```python
import sys, math
import bpy, bmesh
from mathutils import Vector
from bpy_extras.object_utils import world_to_camera_view

args = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
out_dir = args[0] if args else bpy.path.abspath("//")
if bpy.app.background:
    bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene

H = 1.6  # character height in metres; every size below is a multiple of it
M = {
    "main_path_w": 2.0 * H, "side_path_w": 1.2 * H,
    "step_rise": 0.1 * H, "step_tread": 0.2 * H,
    "door_w": 0.75 * H, "door_h": 1.5 * H,
    "rest_size": 4.0 * H, "roof_h": 1.6 * H,
    "tower_h": 12.0 * H, "eye_h": 0.9 * H,
}
TOWER = (10, 40)
HILL = (Vector(TOWER), 30.0, 12.0)  # centre, radius, height
STOPS = [  # (waypoint name, where the player stands, prefix of the objects that mark it, sign points as (x, y, height above ground))
    ("WP_1_start", (0, -45), None, []),
    ("WP_2_fork", (5, -15), "Fork_", [(5, -15, 1.2 * H)]),
    ("WP_3_rest", (-4, 14), "Rest_", [(-10, 14, 0.2 + M["roof_h"] + 0.2)]),
    ("WP_4_landmark", (10, 33), "Tower_", [(*TOWER, 1.0), (*TOWER, M["tower_h"] / 2), (*TOWER, M["tower_h"] + 4)]),
]
RETURN_PATH = [(10, 33), (32, 22), (24, -6), (5, -15)]

def ground_z(x, y):
    centre, radius, height = HILL
    d = (Vector((x, y)) - centre).length / radius
    return height * 0.5 * (1 + math.cos(math.pi * d)) if d < 1 else 0.0

def sign_point(x, y, h):
    return Vector((x, y, ground_z(x, y) + h))

def add_object(name, bm, collection=scene.collection):
    me = bpy.data.meshes.new(name)
    bm.to_mesh(me)
    bm.free()
    ob = bpy.data.objects.new(name, me)
    collection.objects.link(ob)
    return ob

def box(name, centre, size):
    bm = bmesh.new()
    bmesh.ops.create_cube(bm, size=1.0)
    bmesh.ops.scale(bm, vec=size, verts=bm.verts)
    bmesh.ops.translate(bm, vec=centre, verts=bm.verts)
    return add_object(name, bm)

def ground():
    bm = bmesh.new()
    bmesh.ops.create_grid(bm, x_segments=80, y_segments=80, size=60)
    for v in bm.verts:
        v.co.z = ground_z(v.co.x, v.co.y)
    return add_object("Ground", bm)

def path_strip(name, points, width, samples=12):
    pts = [Vector(p) for p in points]
    line = []
    for i in range(len(pts) - 1):
        p0, p1, p2, p3 = pts[max(i - 1, 0)], pts[i], pts[i + 1], pts[min(i + 2, len(pts) - 1)]
        for s in range(samples):
            t = s / samples
            line.append(0.5 * ((2 * p1) + (-p0 + p2) * t + (2 * p0 - 5 * p1 + 4 * p2 - p3) * t * t + (-p0 + 3 * p1 - 3 * p2 + p3) * t ** 3))
    line.append(pts[-1])
    bm = bmesh.new()
    rows = []
    for i, p in enumerate(line):
        tangent = (line[min(i + 1, len(line) - 1)] - line[max(i - 1, 0)]).normalized()
        side = Vector((-tangent.y, tangent.x)) * width / 2
        rows.append([bm.verts.new((q.x, q.y, ground_z(q.x, q.y) + 0.05)) for q in (p - side, p + side)])
    for a, b in zip(rows, rows[1:]):
        bm.faces.new((a[0], b[0], b[1], a[1]))
    return add_object(name, bm)

def rest_stop(x, y):
    z, s = ground_z(x, y), M["rest_size"]
    box("Rest_platform", (x, y, z + 0.1), (s, s, 0.2))
    for dx in (-1, 1):
        box(f"Rest_bench_{dx:+d}", (x + dx * s * 0.3, y, z + 0.2 + 0.225), (0.4, s * 0.5, 0.45))
        for dy in (-1, 1):
            box(f"Rest_post_{dx:+d}{dy:+d}", (x + dx * s * 0.45, y + dy * s * 0.45, z + 0.2 + M["roof_h"] / 2), (0.15, 0.15, M["roof_h"]))
    box("Rest_roof", (x, y, z + 0.2 + M["roof_h"] + 0.1), (s * 1.1, s * 1.1, 0.2))

def landmark(x, y):
    z = ground_z(x, y)
    plinth_h = 6 * M["step_rise"]
    box("Tower_plinth", (x, y, z + plinth_h / 2), (8, 8, plinth_h))
    shaft_h = M["tower_h"] - plinth_h
    box("Tower_shaft", (x, y, z + plinth_h + shaft_h / 2), (4, 4, shaft_h))
    box("Tower_door", (x, y - 2.01, z + plinth_h + M["door_h"] / 2), (M["door_w"], 0.1, M["door_h"]))
    bm = bmesh.new()
    bmesh.ops.create_cone(bm, cap_ends=True, segments=4, radius1=3.6, radius2=0, depth=4)
    bmesh.ops.translate(bm, vec=(x, y, z + M["tower_h"] + 2), verts=bm.verts)
    add_object("Tower_roof", bm)
    for i in range(6):
        box(f"Tower_step_{i}", (x, y - 4 - (6 - i) * M["step_tread"] + M["step_tread"] / 2, z + (i + 0.5) * M["step_rise"]),
            (M["main_path_w"], M["step_tread"], M["step_rise"]))

ground()
path_strip("Path_main", [stop[1] for stop in STOPS], M["main_path_w"])
path_strip("Path_return", RETURN_PATH, M["side_path_w"])
rest_stop(-10, 14)
landmark(*TOWER)
box("Fork_post", (5, -15, M["eye_h"] * 0.6), (0.2, 0.2, M["eye_h"] * 1.2))

def empty(name, location):
    ob = bpy.data.objects.new(name, None)
    ob.location = location
    scene.collection.objects.link(ob)
    return ob

for name, (x, y), prefix, signs in STOPS:
    empty(name, (x, y, ground_z(x, y)))["marker_prefix"] = prefix or ""
    for k, (sx, sy, h) in enumerate(signs):
        empty(f"SIGN_{name}_{k}", sign_point(sx, sy, h))

cam = bpy.data.objects.new("CheckCam", bpy.data.cameras.new("CheckCam"))
cam.data.lens_unit = "FOV"
cam.data.angle = math.radians(60)
scene.collection.objects.link(cam)
scene.camera = cam
scene.render.resolution_x, scene.render.resolution_y = 480, 270
depsgraph = bpy.context.evaluated_depsgraph_get()

def sign_check(stop):
    _, _, prefix, signs = stop
    seen, blocked_by, ys = False, set(), []
    for sign in signs:
        point = sign_point(*sign)
        ndc = world_to_camera_view(scene, cam, point)
        if not (0 <= ndc.x <= 1 and ndc.z > 0):
            continue
        ys.append(ndc.y)
        if not 0 <= ndc.y <= 1:
            continue
        direction = point - cam.location
        hit, _, _, _, ob, _ = scene.ray_cast(depsgraph, cam.location, direction.normalized(), distance=direction.length - 0.3)
        if hit and not ob.name.startswith(prefix):
            blocked_by.add(ob.name)
        else:
            seen = True
    height = max(0.0, min(max(ys), 1) - max(min(ys), 0)) if ys else 0.0
    return seen, height, blocked_by

print("| waypoint | next | next visible | landmark visible | landmark screen height | blocked by |")
for here, nxt in zip(STOPS, STOPS[1:]):
    pos = bpy.data.objects[here[0]].location
    goal = bpy.data.objects[nxt[0]].location
    heading = (goal - pos).to_2d().normalized().to_3d()
    cam.location = pos - heading * 4 + Vector((0, 0, M["eye_h"] + 1.0))
    cam.rotation_euler = (sign_point(*nxt[3][0]) - cam.location).to_track_quat("-Z", "Y").to_euler()
    bpy.context.view_layer.update()
    n_seen, _, n_block = sign_check(nxt)
    l_seen, l_height, l_block = sign_check(STOPS[-1])
    print(f"| {here[0]} | {nxt[0]} | {n_seen} | {l_seen} | {l_height:.0%} | {', '.join(sorted(n_block | l_block)) or '-'} |")
    if "--render" in args:
        scene.render.engine = "BLENDER_WORKBENCH"
        scene.render.filepath = f"{out_dir}/view_{here[0]}.png"
        bpy.ops.render.render(write_still=True)

bpy.data.objects.remove(cam)
bpy.ops.export_scene.gltf(filepath=f"{out_dir}/greybox.glb", export_format="GLB", export_extras=True)
print("exported", f"{out_dir}/greybox.glb")
```

### 첫 실행에서 실패한 지점과 수정

처음에는 쉼터를 주 길 위 `(-20, 10)`에 두었습니다. 그때의 출력은 다음과 같습니다.

```text
| waypoint | next | next visible | landmark visible | landmark screen height | blocked by |
| WP_1_start | WP_2_fork | True | True | 29% | - |
| WP_2_fork | WP_3_rest | True | False | 0% | - |
| WP_3_rest | WP_4_landmark | False | False | 50% | Rest_roof |
```

두 가지가 실패했습니다. 갈림길에서 쉼터를 바라보면 랜드마크가 시야각 밖(오른쪽으로 약 50도)으로 빠졌습니다. 쉼터에서는 3인칭 카메라가 쉼터 지붕 아래에 들어가 지붕이 다음 목적지와 랜드마크를 모두 가렸습니다. 지붕을 높이는 것으로는 부족했습니다. 랜드마크를 올려다보는 시선이 결국 지붕을 통과하기 때문입니다. 그래서 쉼터를 **길 위가 아니라 길 옆** `(-10, 14)`으로 옮기고, 플레이어가 서는 지점을 `(-4, 14)`로 당겨 갈림길에서 쉼터와 탑이 한 화면에 들어오게 했습니다. 위 스크립트가 수정한 버전이고, 출력은 다음과 같습니다.

```text
| waypoint | next | next visible | landmark visible | landmark screen height | blocked by |
| WP_1_start | WP_2_fork | True | True | 29% | - |
| WP_2_fork | WP_3_rest | True | True | 20% | - |
| WP_3_rest | WP_4_landmark | True | True | 50% | - |
```

여기서 치수표에 한 줄이 생깁니다. **지붕 있는 쉼터는 길 옆에 둔다.** 캐릭터 키만 보고 정한 치수는 카메라가 들어간 순간 깨질 수 있습니다.

## 실습 2: three.js에서 그레이박스를 걷고 시야 기록하기

WebGLRenderer 기준이며 three.js r187에서 확인했습니다.

1. GLB를 불러오고 `WP_`로 시작하는 노드를 이름순으로 모아 지점 목록을 만듭니다. Blender의 커스텀 속성은 glTF extras로 나가서 `userData.marker_prefix`로 읽힙니다.
2. 캡슐 캐릭터(키 H)를 시작점에 두고, 아래로 쏜 `Raycaster`로 땅과 길의 높이를 찾아 세웁니다. M6b의 캐릭터 GLB가 있다면 캡슐 대신 그것을 씁니다.
3. 카메라는 Blender 검사 카메라와 같게 둡니다. 캐릭터 4m 뒤, 눈높이 1m 위입니다. three.js의 `fov`는 세로 시야각이므로, Blender의 가로 60도를 16:9에서 세로로 바꾼 35.98도를 씁니다.
4. `W`/`S`로 앞뒤, `A`/`D`로 방향을 바꿔 직접 걷고, `P`를 누르면 지점을 따라 자동으로 걷습니다. 지점에 도착할 때마다 카메라를 다음 장소의 표지 쪽으로 돌리고 1.5초 멈춘 뒤 검사 결과를 콘솔에 한 줄씩 남깁니다. 이 멈춘 화면이 지점별 스크린샷입니다.
5. 검사는 `Vector3.project(camera)`로 표지를 NDC(-1~1)로 바꿔 화면 안인지 보고([비HoYo 공식] [Vector3](https://threejs.org/docs/pages/Vector3.html)), `Raycaster`의 `far`를 표지까지의 거리로 줄여 사이에 무엇이 있는지 봅니다([비HoYo 공식] [Raycaster](https://threejs.org/docs/pages/Raycaster.html)).

`view-check.js`는 렌더러 없이도 돌아가는 검사 로직입니다.

```js
import * as THREE from 'three';

export function readStops(scene) {
  const stops = [];
  scene.traverse((o) => {
    if (!/^WP_\d+_/.test(o.name)) return;
    const signs = [];
    scene.traverse((s) => { if (s.name.startsWith(`SIGN_${o.name}_`)) signs.push(s.getWorldPosition(new THREE.Vector3())); });
    stops.push({ name: o.name, position: o.getWorldPosition(new THREE.Vector3()), prefix: o.userData.marker_prefix, signs });
  });
  return stops.sort((a, b) => a.name.localeCompare(b.name));
}

const raycaster = new THREE.Raycaster();

export function checkStop(camera, stop, occluders) {
  let seen = false;
  const blockedBy = new Set();
  const ys = [];
  for (const sign of stop.signs) {
    const ndc = sign.clone().project(camera);
    if (Math.abs(ndc.x) > 1 || ndc.z < -1 || ndc.z > 1) continue;
    ys.push(ndc.y);
    if (Math.abs(ndc.y) > 1) continue;
    const toSign = sign.clone().sub(camera.position);
    raycaster.set(camera.position, toSign.clone().normalize());
    raycaster.far = toSign.length() - 0.3;
    const hit = raycaster.intersectObjects(occluders, false)[0];
    if (hit && !hit.object.name.startsWith(stop.prefix)) blockedBy.add(hit.object.name);
    else seen = true;
  }
  const screenHeight = ys.length ? (Math.min(Math.max(...ys), 1) - Math.max(Math.min(...ys), -1)) / 2 : 0;
  return { seen, screenHeight: Math.max(0, screenHeight), blockedBy: [...blockedBy] };
}

export function checkRow(camera, here, next, landmark, occluders) {
  const n = checkStop(camera, next, occluders);
  const l = checkStop(camera, landmark, occluders);
  const blocked = [...new Set([...n.blockedBy, ...l.blockedBy])].sort().join(', ') || '-';
  return `| ${here.name} | ${next.name} | ${n.seen} | ${l.seen} | ${Math.round(l.screenHeight * 100)}% | ${blocked} |`;
}
```

`main.js`는 장면, 걷기, 자동 걷기, 카메라를 맡습니다.

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { readStops, checkRow } from './view-check.js';

const H = 1.6, EYE = 0.9 * H, SPEED = 4;
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(1280, 720);
document.body.appendChild(renderer.domElement);
const scene = new THREE.Scene();
scene.background = new THREE.Color(0xdfe8ee);
scene.add(new THREE.HemisphereLight(0xffffff, 0x8899aa, 1.5));
const sun = new THREE.DirectionalLight(0xffffff, 1.5);
sun.position.set(30, 60, 20);
scene.add(sun);
const camera = new THREE.PerspectiveCamera(35.98, 16 / 9, 0.1, 500);

const { scene: level } = await new GLTFLoader().loadAsync('greybox.glb');
level.traverse((o) => { if (o.isMesh) o.material = new THREE.MeshLambertMaterial({ color: 0xb8b8b8 }); });
scene.add(level);
level.updateMatrixWorld(true);
const occluders = [];
level.traverse((o) => { if (o.isMesh) occluders.push(o); });
const walkable = occluders.filter((o) => /^(Ground|Path_|Tower_step|Tower_plinth|Rest_platform)/.test(o.name));
const stops = readStops(level);
const landmark = stops.at(-1);

const player = new THREE.Mesh(new THREE.CapsuleGeometry(0.3, H - 0.6), new THREE.MeshLambertMaterial({ color: 0xd2553c }));
player.position.copy(stops[0].position);
scene.add(player);
let heading = new THREE.Vector3(0, 0, -1);

const down = new THREE.Raycaster();
function groundY(x, z) {
  down.set(new THREE.Vector3(x, 100, z), new THREE.Vector3(0, -1, 0));
  const hit = down.intersectObjects(walkable, false)[0];
  return hit ? hit.point.y : 0;
}

function placeCamera(lookTarget) {
  camera.position.copy(player.position).addScaledVector(heading, -4);
  camera.position.y = groundY(player.position.x, player.position.z) + EYE + 1;
  camera.lookAt(lookTarget);
  camera.updateMatrixWorld();
}

const keys = new Set();
addEventListener('keydown', (e) => keys.add(e.key));
addEventListener('keyup', (e) => keys.delete(e.key));

let auto = null;
function arriveAt(i) {
  if (i + 1 >= stops.length) { auto = null; return; }
  const here = stops[i], next = stops[i + 1];
  heading = next.position.clone().sub(here.position).setY(0).normalize();
  placeCamera(next.signs[0]);
  console.log(checkRow(camera, here, next, landmark, occluders));
  auto = { index: i + 1, pause: 1.5 };
}
addEventListener('keydown', (e) => {
  if (e.key !== 'p') return;
  console.log('| waypoint | next | next visible | landmark visible | landmark screen height | blocked by |');
  player.position.copy(stops[0].position);
  arriveAt(0);
});

let last = 0;
renderer.setAnimationLoop((now) => {
  const dt = Math.min((now - (last || now)) / 1000, 0.1);
  last = now;
  if (auto && (auto.pause -= dt) > 0) {
    renderer.render(scene, camera);
    return;
  }
  if (auto) {
    const toTarget = stops[auto.index].position.clone().sub(player.position).setY(0);
    heading = toTarget.clone().normalize();
    player.position.addScaledVector(heading, Math.min(SPEED * dt, toTarget.length()));
    if (toTarget.length() < 0.05) arriveAt(auto.index);
  } else {
    const turn = (keys.has('a') ? 1 : 0) - (keys.has('d') ? 1 : 0);
    heading.applyAxisAngle(THREE.Object3D.DEFAULT_UP, turn * 1.8 * dt);
    const move = (keys.has('w') ? 1 : 0) - (keys.has('s') ? 1 : 0);
    player.position.addScaledVector(heading, move * SPEED * dt);
  }
  player.position.y = groundY(player.position.x, player.position.z) + H / 2;
  if (!auto || auto.pause <= 0) placeCamera(player.position.clone().addScaledVector(heading, 10));
  renderer.render(scene, camera);
});
```

이 글을 쓰며 headless Chrome에서 `P`를 눌러 얻은 콘솔 출력은 Blender의 수정 후 표와 세 줄 모두 같았습니다(29%, 20%, 50%). 첫 실행 배치로 만든 GLB에서도 두 도구의 표가 일치했습니다.

자동 검사가 통과해도 끝이 아닙니다. 검사는 "보이는가"만 답하고 "가고 싶은가"는 답하지 못합니다. 처음 해 보는 사람 한 명에게 직접 걷게 하고, 멈추거나 되돌아간 지점을 표에 덧붙입니다.

## 산출물과 완료 기준

- Blender: 버블 다이어그램과 동선도 한 장, 캐릭터 키 기준 치수표, 그레이박스 생성 스크립트와 결과 파일(언덕 하나, 길 두 갈래, 쉼터, 랜드마크 하나), 지점별 시야 렌더.
- three.js: 그레이박스를 3인칭으로 걷는 페이지, 지점별 스크린샷, "다음 목적지가 화면에 있는가" 표(수정 전후), 플레이 테스트 메모.

- [ ] **동선도와 치수표**: 캐릭터 키 기준 길 폭·계단·문
- [ ] **그레이박스 지역**: 갈림길·쉼터·랜드마크·돌아오는 길
- [ ] **걷기 검사**: 지점별 시야 확인, 길을 잃은 지점과 수정 기록

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때, 승인된 콘셉트는 낮은 어깨너머 카메라에 아이가 화면 높이의 약 40%를 차지하고 부모가 함께 걷는 그림이었습니다. 실제 게임에서 아이는 화면 높이의 3~10%였고 부모는 없었으며, 길 안내는 글자 표지판에 기대고 있었습니다. 모든 레벨을 한 지형에 올리기로 한 결정은 문서에서는 뒤집혔지만 코드에는 남아 있었습니다. 이 모듈의 검사가 랜드마크의 화면 높이를 숫자로 남기는 것처럼, 캐릭터의 화면 높이와 카메라 위치도 콘셉트와 실제 화면에서 같은 방법으로 재 볼 수 있습니다.

## 정리

- 원신 레벨 디자인의 공식 규칙은 찾지 못했습니다. 확인한 것은 의도입니다. 탐험이 핵심이고([공식·보도]), 다른 지역에서 보기 드문 대폭포 경관을 첫 목적지로 권하며([공식·보도]), 이벤트 맵은 새 구역을 자연스럽게 드러냅니다([공식] 초록). 대폭포 추천은 멀리 보이는 목적지로 읽을 수 있습니다(이 커리큘럼의 해석).
- 스타레일과 ZZZ는 넓이 대신 밀도로 답합니다. 6번가 회고([커뮤니티])는 이동 시간 통제, 버블 다이어그램, 노드와 굽은 길, 그리고 전투 치수를 마을에 쓰면 공간이 커진다는 실패를 남겼습니다.
- 동선도와 치수표를 데이터로 적으면 Blender 생성기와 three.js 검사가 같은 지역을 보고, 두 도구의 검사 표가 일치합니다.
- 첫 실행에서 쉼터 지붕이 3인칭 카메라를 가렸습니다. 치수는 캐릭터 키만이 아니라 카메라로도 검사합니다.

### 다음 학습 (Next Learning)

- 이전: [M6b 2차 움직임, 액션 연출, 애니메이션 상태 머신](/2026/11/23/hoyo-style-m6b-secondary-motion-action-state-machine.html)
- 다음: [M8 지형과 풍경](/2026/11/21/hoyo-style-m8-terrain-landscape.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 제안: F8 **Level-Design-for-Exploration**(동선도, 랜드마크와 시야선, 허브 레이아웃, 플레이 테스트), F9 **Stylized-Terrain-and-Landscape**(그레이박스 위에 지형 얹기)

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 문서**

- Terry Li, ['Genshin Impact': Creating Time-Limited Open Worlds for Summer Events](https://gdcvault.com/play/1034374/-Genshin-Impact-Creating-Time), GDC 2024 (초록)
- 원신 공식, ["Travels Afar" 계림 편](https://www.hoyolab.com/article/96306), HoYoLAB

**[공식·보도] 인터뷰 기사**

- AUTOMATON, [원신 폰타인 개발진 이메일 인터뷰](https://automaton-media.com/articles/interviewsjp/20230927-266033/)
- Noisy Pixel, [원신 개발진 인터뷰](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)
- Anime News Network, [스타레일 Chengnan An 인터뷰](https://animenewsnetwork.com/interview/2025-04-28/honkai-star-rail-lead-game-designer-chengnan-an-on-creating-an-immersive-world/.223853), Gaming Age, [Chengnan An 인터뷰](https://gaming-age.com/2025/04/a-chat-with-honkai-star-rails-lead-game-designer-chengnan-an/amp)
- Yahoo Gaming SEA, [스타레일 1주년 개발진 인터뷰](https://malaysia.news.yahoo.com/honkai-star-rail-developers-reflect-on-games-successful-first-year-from-interacting-with-trash-cans-to-qingques-work-to-live-attitude-133037876.html)
- PCGamesN, [ZZZ 뉴에리두 프리뷰(Zhenyu Li)](https://pcgamesn.com/zenless-zone-zero/preview), Siliconera, [뉴에리두](https://www.siliconera.com/new-eridu-in-zenless-zone-zero-is-a-melting-pot-of-species/)
- 패미통, [ZZZ 개발팀 인터뷰](https://www.famitsu.com/article/202501/27956), Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰](https://www.gamespark.jp/article/2024/12/11/147674.html)

**[커뮤니티] 회고와 비평**

- [Level Design Postmortem: Sixth Street (Zenless Zone Zero)](https://gamedeveloper.com/design/level-design-postmortem-sixth-street-zenless-zone-zero-), Game Developer, 전직 ZZZ 레벨 디자이너의 블로그(2024-07-29)
- Kotaku, [수메르 탐험 설계 비평](https://kotaku.com/genshin-impact-hoyoverse-sumeru-3-0-botw-1849469550)

**[비HoYo 공식] 도구 문서**

- three.js, [Vector3](https://threejs.org/docs/pages/Vector3.html), [Raycaster](https://threejs.org/docs/pages/Raycaster.html), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
- Blender, [bpy_extras.object_utils](https://docs.blender.org/api/current/bpy_extras.object_utils.html), [glTF 2.0 애드온 문서(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

**찾지 못한 것.** 원신의 레벨 디자인 규칙 문서, 일곱 신상과 순간이동 포인트를 시선의 기준점으로 쓰는 원칙, 상호작용 오브젝트의 색 규칙, 길 폭·계단·문의 치수 기준, ZZZ 할로우 레이아웃 발표, 수메르·폰타인·침옥곡·나타의 레이아웃을 다룬 공식 개발자 글은 찾지 못했습니다. GDC 2024 Terry Li 발표는 초록만 확인했습니다.
