---
layout: post
title: "HoYo-Style 3D M12: 월드 스트리밍·LOD와 웹 성능"
date: 2026-11-21 00:13:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, performance, optimization, world-streaming, batching]
published: true
excerpt: "넓은 월드를 휴대폰 브라우저에 넣는 일은 무엇을 언제 불러오고 버릴지 정하는 일입니다. Blender에서 구간과 LOD를 나눠 내보내고, three.js에서 구간 로더·LOD·인스턴싱·배칭·압축을 하나씩 적용한 뒤 같은 경로를 걸어 전후를 측정합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="위에서 내려다본 작은 지역이 세로 띠 세 개, 구간 0·1·2로 나뉘어 있다. 캐릭터는 구간 1에 서서 오른쪽으로 걷는다. 지금 서 있는 구간 1과 다음 구간 2는 메모리에 있어 진하게 칠해져 있고, 지나온 구간 0은 해제되어 점선 윤곽과 나무의 점선 흔적만 남았다. 캐릭터 가까이의 나무는 잎 덩어리 셋이 보이는 LOD0, 조금 먼 나무는 덩어리 둘인 LOD1, 가장 먼 나무는 단순한 실루엣인 LOD2로 그렸다. 멀수록 덜 그린다." viewBox="0 0 320 336" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M12 — 지금과 다음 구간만 불러오고, 멀수록 단순한 LOD로 그린다</title>
  <defs>
    <marker id="m12-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M12 · 가까운 것만, 멀수록 단순하게</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">위에서 내려다본 작은 지역 · 세로 띠 세 구간</text>
  <!-- segment strips: 0 released (outline only), 1 current, 2 next -->
  <rect x="12" y="52" width="96" height="200" rx="3" fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="5 4" stroke-opacity="0.75"/>
  <g stroke="currentColor" stroke-width="1.8">
    <rect x="112" y="52" width="96" height="200" rx="3" fill="var(--bg-light)"/>
    <rect x="212" y="52" width="96" height="200" rx="3" fill="var(--bg-light)"/>
  </g>
  <g fill="currentColor" fill-opacity="0.08">
    <rect x="112" y="52" width="96" height="200" rx="3"/>
    <rect x="212" y="52" width="96" height="200" rx="3"/>
  </g>
  <g font-size="12" font-weight="700" text-anchor="middle">
    <text x="60" y="72" fill="var(--text-light)">구간 0</text>
    <text x="160" y="72" fill="currentColor">구간 1</text>
    <text x="260" y="72" fill="currentColor">구간 2</text>
  </g>
  <g font-size="11" text-anchor="middle">
    <text x="60" y="88" fill="var(--text-light)">해제됨</text>
    <text x="160" y="88" fill="currentColor">서 있는 곳</text>
    <text x="260" y="88" fill="currentColor">다음 · 불러옴</text>
  </g>
  <!-- walked route -->
  <path d="M22,214 C60,214 80,170 118,168 S196,170 232,160 S282,152 302,150" fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="2 4" stroke-linecap="round" stroke-opacity="0.7"/>
  <!-- released tree trace in segment 0 -->
  <g fill="none" stroke="currentColor" stroke-width="1.4" stroke-dasharray="3 3" stroke-opacity="0.7">
    <circle cx="60" cy="134" r="12"/>
    <line x1="60" y1="146" x2="60" y2="160"/>
  </g>
  <!-- character (top-down marker) -->
  <circle cx="150" cy="168" r="7" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.2"/>
  <line x1="158" y1="166" x2="174" y2="162" stroke="var(--accent-color)" stroke-width="2" marker-end="url(#m12-hdr-arrow)"/>
  <text x="146" y="192" text-anchor="middle" font-size="11" fill="currentColor">캐릭터</text>
  <!-- LOD0: near tree, three leaf clumps with shadow side -->
  <rect x="184" y="212" width="5" height="16" fill="currentColor" fill-opacity="0.5" stroke="currentColor" stroke-width="1.2"/>
  <circle cx="178" cy="206" r="8" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <path d="M178,198 A8,8 0 0 1 178,214 A4,8 0 0 0 178,198 Z" fill="currentColor" fill-opacity="0.35"/>
  <circle cx="195" cy="206" r="8" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <path d="M195,198 A8,8 0 0 1 195,214 A4,8 0 0 0 195,198 Z" fill="currentColor" fill-opacity="0.35"/>
  <circle cx="186.5" cy="195" r="9" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <path d="M186.5,186 A9,9 0 0 1 186.5,204 A4.5,9 0 0 0 186.5,186 Z" fill="currentColor" fill-opacity="0.35"/>
  <!-- LOD1: mid tree, two clumps -->
  <rect x="244" y="210" width="4" height="14" fill="currentColor" fill-opacity="0.5" stroke="currentColor" stroke-width="1.2"/>
  <circle cx="240" cy="203" r="8" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <circle cx="252" cy="200" r="9" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <path d="M252,191 A9,9 0 0 1 252,209 A4.5,9 0 0 0 252,191 Z" fill="currentColor" fill-opacity="0.35"/>
  <!-- LOD2: far tree, one flat silhouette -->
  <line x1="286" y1="111" x2="286" y2="124" stroke="currentColor" stroke-width="3"/>
  <circle cx="286" cy="104" r="8" fill="currentColor" fill-opacity="0.45" stroke="currentColor" stroke-width="1.4"/>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="186" y="244">LOD0</text>
    <text x="246" y="244">LOD1</text>
    <text x="286" y="140">LOD2</text>
  </g>
  <!-- legend -->
  <rect x="12" y="266" width="24" height="14" rx="2" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.6"/>
  <rect x="12" y="266" width="24" height="14" rx="2" fill="currentColor" fill-opacity="0.08"/>
  <text x="44" y="277" font-size="11" fill="currentColor">메모리에 있음 · 서 있는 구간과 다음 구간</text>
  <rect x="12" y="288" width="24" height="14" rx="2" fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="4 3"/>
  <text x="44" y="299" font-size="11" fill="currentColor">지나온 구간 · 해제되어 윤곽만</text>
  <text x="12" y="324" font-size="11" fill="currentColor">LOD0 → LOD1 → LOD2 · 멀수록 덜 그린다</text>
</svg>
<figcaption>지금 서 있는 구간과 다음 구간만 메모리에 두고, 지나온 구간은 해제한다. 나무는 캐릭터에서 멀수록 단순한 LOD 단계로 그린다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M11 하늘·대기·시간대 조명과 후처리](/2026/11/21/hoyo-style-m11-sky-atmosphere-time-of-day.html) · 다음: [M13 캡스톤](/2026/11/21/hoyo-style-m13-capstone.html)

## 이 모듈에서 할 일

M7에서 M11까지 길과 랜드마크를 잡고, 지형·식생·건축·하늘을 같은 그림으로 칠했습니다. 데스크톱에서는 잘 돌던 그 지역이 휴대폰에서는 처음 화면이 뜨기까지 오래 걸리고, 풀밭에 들어서면 프레임이 떨어집니다. 월드 트랙의 마지막 모듈인 M12는 이 문제를 다룹니다.

넓은 월드의 비용은 대부분 **수**에서 나옵니다. 그리기 호출의 수, 삼각형의 수, GPU에 올라간 텍스처의 크기, 처음에 내려받는 바이트 수입니다. 이 모듈은 그 넷을 줄이는 도구(구간 스트리밍, LOD, 인스턴싱, 배칭, 압축)를 하나씩 붙이고, **같은 경로를 같은 방식으로 걸어** 붙이기 전후를 숫자로 비교합니다. 도구를 붙이는 일보다 측정 절차를 지키는 일이 더 중요합니다.

## 학습 목표

1. 지역을 3~5개 구간으로 나누고, 플레이어가 경계에 다가가면 다음 구간의 glTF를 불러오며, 멀어진 구간의 지오메트리·머티리얼·텍스처를 해제한다.
2. 구간 로딩이 실패해도 플레이어가 빈 땅으로 떨어지지 않고 경계에 머무르게 만든다.
3. `LOD.addLevel`의 거리와 히스테리시스를 설명하고, Blender에서 만든 LOD 단계를 three.js `LOD`로 조립한다.
4. 풀은 타일로 나눈 `InstancedMesh`로, 소품은 `BatchedMesh`로 그려 그리기 호출을 줄이고, 타일을 나누는 이유를 절두체 컬링으로 설명한다.
5. Draco·meshopt 지오메트리 압축과 KTX2 텍스처 압축을 명령 한 줄로 적용하고, "내려받는 크기"와 "GPU 메모리"가 다른 숫자임을 구분한다.
6. 같은 경로·같은 빌드·같은 품질 단계로 데스크톱과 실제 휴대폰에서 프레임 시간·그리기 호출·삼각형 수·로딩 시간을 측정해 전후 표를 만든다.

## 개념: 호요버스가 공개한 것은 무엇인가

먼저 근거의 한계를 밝힙니다. **원신의 모바일 오픈 월드 스트리밍과 LOD를 설명한 공식 기술 자료는 찾지 못했습니다.** 이 모듈의 HoYo 쪽 근거는 대부분 보도이고, 방향을 알려 줄 뿐 구현은 알려 주지 않습니다.

| 근거 | 내용 | 이 모듈에서 쓰는 방식 |
| --- | --- | --- |
| [공식·보도] [Wccftech](https://wccftech.com/genshin-impact-native-4k-ps5-gameplay-footage-qingyun-peak-remade/) | PS5의 SSD를 쓰도록 파일 로딩 시스템을 직접 만들고, 그래픽 라이브러리를 새로 썼다는 miHoYo 발언 | 로딩은 엔진 기본값에 맡기지 않고 직접 설계하는 영역이다 |
| [공식·보도] [ASCII](https://weekly.ascii.jp/elem/000/004/052/4052594/) | PS5판에 더 높은 해상도의 텍스처를 넣고 Qingyun Peak 지역을 다시 만들었다 | 플랫폼마다 에셋 등급이 다르다. 웹의 품질 단계와 같은 생각이다 |
| [공식] [Unite Seoul 2020 발표 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi) | PC·콘솔용과 모바일용으로 따로 손본 두 개의 파이프라인을 운영한다 | 한 장면에 품질 단계를 두되, 단계마다 무엇을 끄는지 표로 정한다 |
| [공식·보도] [패미통 3주년 인터뷰](https://www.famitsu.com/news/202309/28318660.html) | 동적 리소스 로딩으로 같은 성능에서 더 풍부한 화면을 낸다 | 보이는 곳 근처만 불러온다는 원칙 |
| [공식] [GDC Vault, Building a Scalable AI System](https://gdcvault.com/play/1026968) | 월드가 커져도 NavMesh 저장 공간과 메모리를 줄이는 경로 탐색 서비스 | 월드가 커질 때 늘어나는 것은 그래픽만이 아니다 |
| [공식·보도] [패미통 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html) | AI에 LOD 0~2 단계를 두고 멀티스레드로 나눠 AI의 CPU 프레임 비용을 약 0.5ms로 낮췄다 | LOD는 메시만의 개념이 아니다. 멀리 있는 것에는 덜 쓴다 |
| [공식·보도] [Noisy Pixel 인터뷰](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/) | 모바일·PC·PS4를 처음부터 병행해 개발했다 | 휴대폰 측정을 마지막에 미루지 않는다 |

[공식] [원신 PS5 소개 영상](https://www.youtube.com/watch?v=56kD6AC6SlE)의 설명란은 개발진이 성능을 어떻게 개선했는지 보여 주겠다고 예고합니다. [공식] [일본어판 영상](https://www.youtube.com/watch?v=UvvagG4eg4E)의 설명란이 꼽는 것도 더 고운 화면, 더 부드러운 전투, 더 빠른 로딩이라는 결과까지입니다(두 영상 모두 설명란 기준). **기법은 three.js와 glTF 도구의 공식 문서에서 가져옵니다.** 이 모듈의 코드에 "원신은 이렇게 한다"는 주장은 없습니다.

<figure class="post-figure">
<svg role="img" aria-label="M12 한눈에 보기. 여섯 칸 파이프라인을 줄마다 왼쪽에서 오른쪽으로, 위에서 아래로 읽는다. 1 Blender: SEG_ 컬렉션과 lod 속성, Decimate로 _LOD1과 _LOD2 복사본. 2 내보내기: 구간별 .glb와 manifest.json, bounds와 triangles. 3 압축: glTF-Transform 또는 gltfpack으로 meshopt와 KTX2. 4 three.js 구간 로더: 불러오기와 해제, 실패하면 경계에 머문다. 5 three.js: LOD, 타일 인스턴싱, 배칭으로 그리기 호출을 줄인다. 6 측정: 같은 경로를 재생해 전후 표를 만든다, 두 기기, p95. 마지막 칸에서 첫 칸으로 숫자가 나쁘면 되돌아간다는 화살표가 이어진다. 한 번에 하나씩 켜고 같은 경로로 전후를 잰다." viewBox="0 0 320 458" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M12 한눈에 보기 — Blender 구간 컬렉션에서 같은 경로 측정표까지</title>
  <defs>
    <marker id="m12-flow-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="m12-flow-back" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M12 한눈에 보기</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">Blender에서 측정표까지 한 줄 파이프라인</text>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6">
    <rect x="24" y="58" width="130" height="84" rx="4"/>
    <rect x="172" y="58" width="130" height="84" rx="4"/>
    <rect x="24" y="178" width="130" height="84" rx="4"/>
    <rect x="172" y="178" width="130" height="84" rx="4"/>
    <rect x="24" y="298" width="130" height="84" rx="4"/>
  </g>
  <rect x="172" y="298" width="130" height="84" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.2"/>
  <!-- kickers -->
  <g font-size="11" fill="var(--text-light)">
    <text x="34" y="76">① Blender</text>
    <text x="182" y="76">② 내보내기</text>
    <text x="34" y="196">③ 압축</text>
    <text x="182" y="196">④ three.js</text>
    <text x="34" y="316">⑤ three.js</text>
    <text x="182" y="316">⑥ 측정</text>
  </g>
  <!-- titles -->
  <g font-size="12" font-weight="700" fill="currentColor">
    <text x="34" y="94">SEG_ 컬렉션</text>
    <text x="34" y="110">+ lod 속성</text>
    <text x="182" y="94">구간별 .glb</text>
    <text x="182" y="110">+ manifest.json</text>
    <text x="34" y="214">glTF-Transform</text>
    <text x="34" y="230">/ gltfpack</text>
    <text x="182" y="214">구간 로더</text>
    <text x="34" y="334">LOD · 타일 인스턴싱</text>
    <text x="34" y="350">+ 배칭</text>
    <text x="182" y="334">같은 경로 재생</text>
    <text x="182" y="350">→ 전후 표</text>
  </g>
  <!-- details -->
  <g font-size="11" fill="currentColor">
    <text x="34" y="128">Decimate → _LOD1·2</text>
    <text x="182" y="128">bounds · triangles</text>
    <text x="34" y="248">meshopt · KTX2</text>
    <text x="182" y="230">불러오기 · 해제</text>
    <text x="182" y="248">실패 시 경계에 머묾</text>
    <text x="34" y="368">그리기 호출 줄이기</text>
    <text x="182" y="368">두 기기 · p95</text>
  </g>
  <!-- forward arrows (row by row, left to right) -->
  <g fill="none" stroke="currentColor" stroke-width="1.8">
    <line x1="154" y1="100" x2="170" y2="100" marker-end="url(#m12-flow-arrow)"/>
    <polyline points="237,142 237,160 89,160 89,176" marker-end="url(#m12-flow-arrow)"/>
    <line x1="154" y1="220" x2="170" y2="220" marker-end="url(#m12-flow-arrow)"/>
    <polyline points="237,262 237,280 89,280 89,296" marker-end="url(#m12-flow-arrow)"/>
    <line x1="154" y1="340" x2="170" y2="340" marker-end="url(#m12-flow-arrow)"/>
  </g>
  <!-- feedback loop: last cell back to the first -->
  <polyline points="237,382 237,402 12,402 12,100 22,100" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="5 4" marker-end="url(#m12-flow-back)"/>
  <text x="160" y="420" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">숫자가 나쁘면 첫 칸으로 되돌아간다</text>
  <text x="160" y="444" text-anchor="middle" font-size="11" fill="var(--text-light)">한 번에 하나씩 켜고, 같은 경로로 전후를 잰다</text>
</svg>
<figcaption>Blender에서 나눈 구간이 압축을 거쳐 three.js 구간 로더와 LOD·인스턴싱·배칭으로 이어지고, 같은 경로로 잰 전후 표가 나쁘면 첫 칸부터 다시 고친다.</figcaption>
</figure>

## 개념: 구간 스트리밍, 무엇을 언제 불러오고 버리나

지역을 구간(segment)으로 나누면 한 번에 메모리에 있는 것은 **지금 서 있는 구간과 그 이웃**뿐입니다. 구간마다 상태는 넷 중 하나입니다.

| 상태 | 뜻 | 다음 상태로 가는 조건 |
| --- | --- | --- |
| `idle` | 메모리에 없음 | 플레이어와 구간 경계의 거리가 `loadRadius` 이하 → `loading` |
| `loading` | 내려받고 해석하는 중 | 성공 → `ready`, 실패 → `failed`, 그 사이 멀어지면 → `idle`(결과가 도착하면 바로 해제) |
| `ready` | 장면에 있음 | 거리가 `unloadRadius`를 넘음 → `idle`(해제) |
| `failed` | 마지막 시도가 실패함 | `retryMs`가 지나고 여전히 가까우면 → `loading` |

규칙 세 가지가 이 표를 안전하게 만듭니다.

- **불러오는 거리와 버리는 거리를 다르게 둡니다.** 둘이 같으면 경계 근처에서 서성일 때 같은 구간을 계속 불러오고 버립니다. LOD의 히스테리시스와 같은 생각입니다.
- **아직 `ready`가 아닌 구간에는 들어가지 못합니다.** 로딩이 실패하거나 느리면 플레이어는 경계에 머무릅니다. 빈 땅으로 떨어지거나 지형 없는 공중을 걷는 것보다 잠깐 멈추는 편이 낫습니다.
- **해제는 직접 합니다.** three.js는 지오메트리·머티리얼·텍스처를 자동으로 해제하지 않으며, 텍스처의 원본이 `ImageBitmap`이면 `close()`도 앱이 불러야 한다고 문서에 적혀 있습니다([비HoYo 공식] [How to dispose of objects](https://threejs.org/manual/pages/how-to-dispose-of-objects.html)). 같은 문서는 장면을 다 비운 뒤에도 `renderer.info.memory`에 내부 리소스 몇 개가 남는 것이 정상이라고 설명합니다. 해제를 확인할 때는 0이 아니라 **구간을 오갈 때 숫자가 계속 늘지 않는지**를 봅니다.

<figure class="post-figure">
<svg role="img" aria-label="두 반경과 구간 상태. 1: 위에서 본 구간 세 개 SEG_00, SEG_01, SEG_02. 플레이어는 SEG_01 안에서 오른쪽으로 걸어 SEG_02 경계로부터 loadRadius 15m 실선 안에 들어왔다. 그래서 SEG_02는 loading, SEG_01은 ready, 30m보다 먼 SEG_00은 idle이다. unloadRadius 30m는 점선으로 더 바깥에 있다. 2: SEG_02 경계까지의 거리 축. 다가갈 때는 15m 안에서 불러오고, 멀어질 때는 15m를 넘어도 그대로 두었다가 30m 밖에서 해제한다. 15m와 30m 사이가 히스테리시스 구간이다. 3: 구간 하나의 상태. idle에서 거리가 loadRadius 이하면 loading, loading에서 성공하면 ready, 실패하면 failed, 그 사이 멀어지면 idle. failed는 retryMs 뒤 다시 loading. ready는 거리가 unloadRadius를 넘으면 해제하고 idle. 15m와 30m는 코드 기본값이자 출발 가설이다." viewBox="0 0 320 656" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>두 반경과 구간 상태 — 들어오면 불러오고, 더 멀어져야 버린다</title>
  <defs>
    <marker id="m12-seg-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <pattern id="m12-seg-hatch" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">
      <line x1="0" y1="0" x2="0" y2="8" stroke="currentColor" stroke-width="2" stroke-opacity="0.18"/>
    </pattern>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">두 반경과 구간 상태</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">들어오면 불러오고, 더 멀어져야 버린다</text>
  <!-- (1) map -->
  <text x="12" y="66" font-size="12" font-weight="700" fill="currentColor">① 위에서 본 구간 세 개</text>
  <rect x="12" y="76" width="96" height="140" rx="3" fill="none" stroke="currentColor" stroke-width="1.6" stroke-dasharray="5 4" stroke-opacity="0.75"/>
  <rect x="112" y="76" width="96" height="140" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <rect x="212" y="76" width="96" height="140" rx="3" fill="var(--bg-light)" stroke="currentColor" stroke-width="1.8"/>
  <rect x="212" y="76" width="96" height="140" rx="3" fill="url(#m12-seg-hatch)"/>
  <g font-size="11" font-weight="700" text-anchor="middle">
    <text x="60" y="94" fill="var(--text-light)">SEG_00</text>
    <text x="160" y="94" fill="currentColor">SEG_01</text>
    <text x="260" y="94" fill="currentColor">SEG_02</text>
  </g>
  <g font-size="11" text-anchor="middle">
    <text x="60" y="110" fill="var(--text-light)">idle</text>
    <text x="160" y="110" fill="currentColor">ready</text>
    <text x="260" y="110" fill="currentColor">loading</text>
  </g>
  <!-- the two radii around SEG_02 (2px = 1m) -->
  <line x1="152" y1="124" x2="152" y2="184" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 4"/>
  <line x1="182" y1="124" x2="182" y2="184" stroke="var(--secondary-color)" stroke-width="2.2"/>
  <!-- player -->
  <line x1="120" y1="152" x2="186" y2="152" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="2 3" marker-end="url(#m12-seg-arrow)"/>
  <circle cx="196" cy="152" r="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2.2"/>
  <g font-size="11" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="152" y="202">30m</text>
    <text x="182" y="202">15m</text>
  </g>
  <!-- legend -->
  <circle cx="18" cy="231" r="5" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="2"/>
  <text x="28" y="235" font-size="11" fill="currentColor">플레이어</text>
  <line x1="84" y1="231" x2="104" y2="231" stroke="var(--secondary-color)" stroke-width="2.2"/>
  <text x="110" y="235" font-size="11" fill="currentColor">loadRadius</text>
  <line x1="186" y1="231" x2="206" y2="231" stroke="var(--gold)" stroke-width="2" stroke-dasharray="5 4"/>
  <text x="212" y="235" font-size="11" fill="currentColor">unloadRadius</text>
  <!-- (2) distance axis: hysteresis -->
  <text x="12" y="264" font-size="12" font-weight="700" fill="currentColor">② SEG_02 경계까지 거리로 판정</text>
  <rect x="152" y="274" width="30" height="106" fill="var(--accent-color)" fill-opacity="0.12"/>
  <line x1="40" y1="284" x2="212" y2="284" stroke="currentColor" stroke-width="1.6"/>
  <g stroke="currentColor" stroke-width="1.6">
    <line x1="212" y1="278" x2="212" y2="290"/>
    <line x1="182" y1="278" x2="182" y2="290"/>
    <line x1="152" y1="278" x2="152" y2="290"/>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="212" y="304">0</text>
    <text x="182" y="304">15m</text>
    <text x="152" y="304">30m</text>
  </g>
  <line x1="44" y1="322" x2="206" y2="322" stroke="currentColor" stroke-width="1.8" marker-end="url(#m12-seg-arrow)"/>
  <circle cx="182" cy="322" r="4.5" fill="var(--secondary-color)"/>
  <text x="182" y="340" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">불러오기</text>
  <text x="222" y="326" font-size="11" fill="currentColor">다가갈 때</text>
  <line x1="206" y1="358" x2="44" y2="358" stroke="currentColor" stroke-width="1.8" marker-end="url(#m12-seg-arrow)"/>
  <circle cx="182" cy="358" r="4.5" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6"/>
  <circle cx="152" cy="358" r="4.5" fill="var(--gold)"/>
  <text x="186" y="376" font-size="11" fill="currentColor">유지</text>
  <text x="148" y="376" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">해제</text>
  <text x="222" y="362" font-size="11" fill="currentColor">멀어질 때</text>
  <text x="167" y="396" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">히스테리시스</text>
  <!-- (3) state machine -->
  <text x="12" y="424" font-size="12" font-weight="700" fill="currentColor">③ 구간 하나의 상태</text>
  <g fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.6">
    <rect x="12" y="452" width="80" height="40" rx="4"/>
    <rect x="120" y="452" width="80" height="40" rx="4"/>
    <rect x="228" y="452" width="80" height="40" rx="4"/>
  </g>
  <rect x="120" y="548" width="80" height="40" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)" stroke-width="2.2"/>
  <g font-size="12" font-weight="700" fill="currentColor" text-anchor="middle">
    <text x="52" y="468">idle</text>
    <text x="160" y="468">loading</text>
    <text x="268" y="468">failed</text>
    <text x="160" y="564">ready</text>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="52" y="484">메모리에 없음</text>
    <text x="160" y="484">내려받는 중</text>
    <text x="268" y="484">시도 실패</text>
    <text x="160" y="580">장면에 있음</text>
  </g>
  <g fill="none" stroke="currentColor" stroke-width="1.8">
    <line x1="92" y1="462" x2="118" y2="462" marker-end="url(#m12-seg-arrow)"/>
    <line x1="120" y1="482" x2="94" y2="482" stroke-dasharray="4 3" marker-end="url(#m12-seg-arrow)"/>
    <line x1="200" y1="462" x2="226" y2="462" marker-end="url(#m12-seg-arrow)"/>
    <line x1="228" y1="482" x2="202" y2="482" marker-end="url(#m12-seg-arrow)"/>
    <line x1="160" y1="492" x2="160" y2="546" marker-end="url(#m12-seg-arrow)"/>
    <polyline points="160,588 160,604 52,604 52,494" marker-end="url(#m12-seg-arrow)"/>
  </g>
  <g font-size="11" fill="currentColor" text-anchor="middle">
    <text x="106" y="446">≤ load</text>
    <text x="214" y="446">실패</text>
    <text x="106" y="508">멀어지면</text>
    <text x="214" y="508">retryMs 후</text>
    <text x="106" y="620">거리 &gt; unload → 해제</text>
  </g>
  <text x="154" y="524" text-anchor="end" font-size="11" fill="currentColor">성공</text>
  <text x="160" y="646" text-anchor="middle" font-size="11" fill="var(--text-light)">15m·30m은 코드 기본값이자 출발 가설</text>
</svg>
<figcaption>불러오는 거리(15m)와 버리는 거리(30m)를 다르게 두어 경계에서 서성여도 같은 구간을 반복해 불러오지 않는다. 로딩 중에 멀어지면 늦게 도착한 결과는 바로 해제한다.</figcaption>
</figure>

## 개념: 그리기 호출을 줄이는 세 도구

세 도구의 동작은 three.js 공식 문서 기준으로 정리했습니다([비HoYo 공식]).

| 도구 | 언제 | 핵심 동작 |
| --- | --- | --- |
| [LOD](https://threejs.org/docs/pages/LOD.html) | 같은 물체를 거리에 따라 다른 정밀도로 | `addLevel(object, distance, hysteresis)`로 단계를 등록하고, 렌더러가 매 프레임 카메라 거리로 한 단계만 보이게 한다 |
| [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html) | **같은 형태·같은 재질**을 수천 개(풀, 돌) | 그리기 호출 한 번에 행렬 수천 개 |
| [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html) | **같은 재질·다른 형태**를 수십~수백 개(상자, 통, 울타리) | 형태를 한 버퍼에 모으고, `perObjectFrustumCulled`로 개별 컬링, `sortObjects`로 겹쳐 그리기를 줄인다 |

`hysteresis`는 거리의 비율입니다. three.js r187 소스에서 확인하면, 어떤 단계가 이미 보이는 중일 때만 그 단계의 전환 거리를 `distance × hysteresis`만큼 당겨서 비교합니다([비HoYo 공식] [LOD](https://threejs.org/docs/pages/LOD.html)). 20m 단계에 0.1을 주면 멀어질 때는 20m를 넘으면 LOD1로, 다시 다가올 때는 18m 안으로 들어와야 LOD0으로 돌아갑니다. 이 글의 검증 스크립트가 거리 `5, 19, 21, 19, 17.9`에서 단계 `0, 0, 1, 1, 0`을 얻은 것이 그 동작입니다.

**풀을 타일로 나누는 이유.** 객체는 경계 구 하나로 절두체 컬링됩니다([비HoYo 공식] [Object3D.frustumCulled](https://threejs.org/docs/pages/Object3D.html)). 지역 전체의 풀을 `InstancedMesh` 하나에 넣으면 경계 구가 지역 전체를 덮으므로 **항상 화면 안**으로 판정되고, 등 뒤의 풀까지 그립니다. 20m 타일로 나누면 타일마다 경계 구가 작아져 화면 밖 타일이 빠집니다. 검증 스크립트에서 120m 정사각형을 36개 타일로 나누고 지역 한가운데에서 한쪽을 보게 했을 때, 절두체에 걸린 타일은 16~17개였습니다(무작위 배치라 실행마다 조금 다릅니다).

## 개념: 내려받는 크기와 GPU 메모리는 다른 숫자다

| 압축 | 줄이는 것 | three.js 쪽 준비 |
| --- | --- | --- |
| Draco (`KHR_draco_mesh_compression`) | 지오메트리 전송 크기 | `DRACOLoader` + 디코더 파일 |
| meshopt (`EXT_meshopt_compression`) | 지오메트리·애니메이션 전송 크기, 빠른 디코딩 | `setMeshoptDecoder(MeshoptDecoder)` |
| KTX2 + Basis Universal (`KHR_texture_basisu`) | 텍스처 전송 크기 **와** GPU 메모리 | `KTX2Loader` + 트랜스코더 파일, `detectSupport(renderer)` |
| WebP·AVIF | 텍스처 전송 크기만 | 없음(브라우저가 해석) |

GLTFLoader는 위 확장과 `EXT_mesh_gpu_instancing`을 모두 읽습니다([비HoYo 공식] [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [KTX2Loader](https://threejs.org/docs/pages/KTX2Loader.html)). 차이가 나는 곳은 텍스처입니다. PNG·WebP는 내려받은 뒤 픽셀 그대로 풀려 GPU에 올라가므로 2048×2048 RGBA8 한 장이 밉맵까지 약 22MB를 씁니다(2048×2048×4바이트×4/3). KTX2는 GPU가 읽는 블록 압축 형식으로 바뀌어 올라가며, 그 형식은 픽셀당 0.5~1바이트입니다(BC1·ETC1은 4비트, BC7·ASTC 4×4는 8비트. 형식 명세 기준 계산). glTF-Transform의 도움말도 이 차이를 한 줄로 적습니다. "KTX2 optimizes VRAM usage and performance; AVIF and WebP optimize transmission size." 휴대폰의 GPU 메모리 부족은 WebP로 풀리지 않습니다.

## 실습 1: Blender 구간 컬렉션, LOD, GPU 인스턴싱 내보내기

1. M7~M11에서 만든 지역 파일을 엽니다. 동선을 따라 3~5개 구간으로 나누고, 구간마다 최상위 컬렉션 `SEG_00`, `SEG_01`…을 만들어 지형·식생·소품을 옮깁니다. 구간 경계는 시야가 막히는 곳(능선, 건물 모퉁이, 숲 가장자리)에 둡니다. 탁 트인 들판 한가운데 경계를 두면 불러오는 순간이 보입니다.
2. 여러 번 흩뿌린 돌·덤불은 **같은 메시 데이터를 공유하는 연결 복제**(Alt+D)로 두고, 한 빈 오브젝트(`Rocks_00`)의 자식으로 묶습니다. Blender glTF 내보내기의 GPU Instances 옵션은 이렇게 같은 부모 아래 있는, 자식 없는 메시 인스턴스를 `EXT_mesh_gpu_instancing`으로 내보냅니다([비HoYo 공식] [Blender 4.2 glTF 문서](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)).
3. 나무·큰 바위처럼 LOD가 필요한 오브젝트에 사용자 정의 속성 `lod`를 추가하고 값으로 단계별 비율 목록(예: `[0.4, 0.1]`)을 넣습니다. 스크립트가 이 표시를 읽어 [Decimate](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/decimate.html) 모디파이어로 `_LOD1`, `_LOD2` 복사본을 만듭니다. 실루엣이 중요한 나무는 Decimate 결과를 눈으로 보고, 망가지면 그 단계만 손으로 만듭니다.
4. 아래 스크립트를 `tools/export_segments.py`로 저장하고 **원본 파일을 열어 둔 Blender가 아니라 백그라운드로** 실행합니다. 스크립트가 장면을 바꾸지만 저장하지 않으므로 원본 `.blend`는 그대로입니다.

```python
# tools/export_segments.py
import bpy, json, sys
from pathlib import Path
from mathutils import Vector

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
OUT = Path(argv[0] if argv else "export").resolve()
OUT.mkdir(parents=True, exist_ok=True)


def make_lods(src, ratios):
    base = src.name
    src.name = f"{base}_LOD0"
    root = bpy.data.objects.new(base, None)
    for coll in src.users_collection:
        coll.objects.link(root)
    root.parent = src.parent
    root.matrix_world = src.matrix_world.copy()
    src.parent = root
    src.matrix_parent_inverse.identity()
    src.matrix_basis.identity()
    for i, ratio in enumerate(ratios, start=1):
        lod = src.copy()
        lod.data = src.data.copy()
        lod.name = f"{base}_LOD{i}"
        lod.modifiers.new("LOD_Decimate", "DECIMATE").ratio = ratio
        for coll in src.users_collection:
            coll.objects.link(lod)


def triangles(coll):
    deps = bpy.context.evaluated_depsgraph_get()
    total = 0
    for ob in coll.all_objects:
        if ob.type == "MESH":
            me = ob.evaluated_get(deps).to_mesh()
            me.calc_loop_triangles()
            total += len(me.loop_triangles)
            ob.evaluated_get(deps).to_mesh_clear()
    return total


def bounds_threejs(coll):
    pts = [ob.matrix_world @ Vector(c) for ob in coll.all_objects if ob.type == "MESH" for c in ob.bound_box]
    xs, ys = [p.x for p in pts], [p.y for p in pts]
    return [round(min(xs), 2), round(-max(ys), 2), round(max(xs), 2), round(-min(ys), 2)]


def find_layer(layer, name):
    if layer.collection.name == name:
        return layer
    return next((hit for c in layer.children if (hit := find_layer(c, name))), None)


for ob in [o for o in bpy.data.objects if "lod" in o]:
    make_lods(ob, list(ob["lod"]))

segments = []
for coll in sorted((c for c in bpy.data.collections if c.name.startswith("SEG_")), key=lambda c: c.name):
    bpy.context.view_layer.active_layer_collection = find_layer(bpy.context.view_layer.layer_collection, coll.name)
    path = OUT / f"{coll.name.lower()}.glb"
    bpy.ops.export_scene.gltf(
        filepath=str(path),
        export_format="GLB",
        use_active_collection=True,
        export_apply=True,
        export_gpu_instances=True,
    )
    segments.append({
        "id": coll.name,
        "url": path.name,
        "bounds": bounds_threejs(coll),
        "triangles": triangles(coll),
    })

(OUT / "manifest.json").write_text(json.dumps({"segments": segments}, indent=2))
print(json.dumps(segments))
```

```bash
/Applications/Blender.app/Contents/MacOS/Blender -b blend/region.blend \
  --python-exit-code 1 --python tools/export_segments.py -- build/raw/world
```

{: start="5"}
5. 결과를 확인합니다. `manifest.json`의 `bounds`는 three.js 좌표(Y-up)로 바꾼 XZ 평면 사각형 `[minX, minZ, maxX, maxZ]`입니다. Blender의 Y축이 glTF에서는 −Z가 되므로 부호를 뒤집었습니다. `triangles`는 **파일에 들어 있는 삼각형의 합**이라 LOD 단계를 모두 더한 값입니다. 화면에 그려지는 수는 three.js에서 따로 잽니다.

검증용 장난감 장면(구간 3개, 구간마다 땅 1장·LOD 나무 1그루·연결 복제 돌 30개)을 Blender 5.3 백그라운드에서 돌리면, 돌 30개가 `EXT_mesh_gpu_instancing`을 단 노드 하나로 나오고 나무는 `Tree_00_LOD0~2` 세 노드로 나왔습니다. Decimate 비율 0.4·0.1은 1280개 삼각형을 512개·128개로 줄였습니다.

## 실습 2: three.js 구간 로더, LOD, 인스턴싱, 압축, 측정

WebGLRenderer 기준이고 three.js r187에서 확인했습니다. 파일은 `src/world/`와 `src/perf/` 아래에 둡니다. 코드 블록 첫 줄의 주석이 그 블록이 들어갈 파일입니다. M13은 아래 이름 그대로 가져다 씁니다.

| 파일 | 내보내는 이름 | 절 |
| --- | --- | --- |
| `src/world/loaders.js` | `makeGLTFLoader` | 2-2 |
| `src/world/segment-streamer.js` | `disposeObject`, `SegmentStreamer` | 2-3 |
| `src/world/lod.js` | `buildLODs`, `createGrassTiles`, `batchProps`, `QUALITY`, `applyQuality` | 2-4, 2-5 |
| `src/perf/probe.js` | `PerfProbe`, `makePathReplay` | 2-6 |

### 2-1. 압축 레시피

```bash
# scripts/compress-world.sh
npm i -D @gltf-transform/cli gltfpack
mkdir -p public/assets/world build/check
for src in build/raw/world/*.glb; do
  npx gltf-transform optimize "$src" "public/assets/world/$(basename "$src")" \
    --compress meshopt --texture-compress ktx2 \
    --flatten false --join false --simplify false
done
cp build/raw/world/manifest.json public/assets/world/

npx gltfpack -v -i build/raw/world/seg_00.glb -o build/check/seg_00.glb -cc -kn
```

옵션마다 이유가 있습니다([비HoYo 공식] [glTF-Transform CLI](https://gltf-transform.dev/cli), [gltfpack](https://meshoptimizer.org/gltf/)).

- `optimize`는 기본으로 장면을 평평하게 펴고(`flatten`) 메시를 합칩니다(`join`). 그러면 `Tree_00_LOD1` 같은 이름이 사라져 three.js에서 LOD를 조립할 수 없으므로 둘 다 끕니다. 단순화(`simplify`)도 끕니다. LOD는 Blender에서 눈으로 확인한 것을 씁니다.
- `--compress draco`로 바꾸면 meshopt 대신 Draco로 압축합니다. 두 결과는 서로 바꿔 쓸 수 있는 파일이 아니고 디코더도 다르므로, 한 마을에서는 하나만 골라 구간 파일 전체에 일관되게 씁니다. 아래 로더는 둘 다 디코딩합니다.
- `--texture-compress ktx2`는 KTX-Software의 `ktx` 명령이 설치되어 있어야 합니다. 없으면 `command -v ktx` 오류로 멈춥니다(검증 중 실제로 겪었습니다). 설치 전까지는 `webp`로 돌릴 수 있지만, 그때는 GPU 메모리가 줄지 않는다는 점을 측정표에 적습니다.
- gltfpack은 `-v`가 출력하는 그리기 호출·삼각형 수가 빌드 단계의 점검표로 쓸모 있습니다. 다만 npm으로 설치한 gltfpack은 BasisU를 포함하지 않아 `-tc`(KTX2)가 동작하지 않습니다. 텍스처까지 gltfpack으로 처리하려면 meshoptimizer 릴리스의 네이티브 빌드를 씁니다. `-kn`은 이름 붙은 노드와 거기 붙은 메시를 병합·이동하지 않고 남깁니다.
- gltfpack의 `-si`(단순화 비율)는 오차 한도 `-se`(기본 1%)에 먼저 걸리면 목표 비율까지 가지 않습니다. 검증에서 `-si 0.5`는 아무것도 줄이지 못했고, `-se 0.05`를 더하자 작은 돌 인스턴스가 통째로 사라졌습니다. 자동 단순화 결과는 반드시 `-v` 숫자와 화면으로 확인합니다.

검증용 장면에서 `optimize --compress meshopt`(텍스처는 WebP)는 구간 파일 하나를 212KB에서 74KB로 줄였고, 노드 이름과 `EXT_mesh_gpu_instancing`을 그대로 남겼습니다.

### 2-2. 로더 구성

디코더 파일은 `node_modules/three/examples/jsm/libs/draco/gltf/`와 `.../libs/basis/`를 `public/decoders/draco/`, `public/decoders/basis/`로 복사해 둡니다. 코드의 `/decoders/...`는 사이트 루트 기준 절대 경로라서, `/repo/` 같은 하위 경로로 배포하면 404가 납니다. 그때는 `import.meta.env.BASE_URL + 'decoders/draco/'`처럼 Vite의 기준 경로를 앞에 붙입니다.

```js
// src/world/loaders.js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';
import { KTX2Loader } from 'three/addons/loaders/KTX2Loader.js';
import { MeshoptDecoder } from 'three/addons/libs/meshopt_decoder.module.js';

export function makeGLTFLoader(renderer) {
  const draco = new DRACOLoader().setDecoderPath('/decoders/draco/');
  const ktx2 = new KTX2Loader().setTranscoderPath('/decoders/basis/').detectSupport(renderer);
  return new GLTFLoader().setDRACOLoader(draco).setKTX2Loader(ktx2).setMeshoptDecoder(MeshoptDecoder);
}
```

### 2-3. 구간 스트리머

데이터 모양부터 정합니다. 입력은 `manifest.json`의 `{ id, url, bounds }` 목록이고, 런타임 상태는 구간마다 `{ state, root, ticket, retryAt, loadMs, error }`입니다. `ticket`은 "이 결과가 아직 유효한가"를 판정합니다. 불러오는 도중 플레이어가 멀어져 구간을 놓으면 `ticket`이 바뀌고, 늦게 도착한 결과는 장면에 넣지 않고 바로 해제합니다. `keep`에는 여러 구간이 함께 쓰는 리소스(예: M5 기본 단계의 공유 gradientMap이나 공유 툰 재질)를 넣어 해제에서 제외합니다.

```js
// src/world/segment-streamer.js
export function disposeObject(root, keep = new Set()) {
  const owned = new Set();
  root.traverse((obj) => {
    if (obj.isInstancedMesh || obj.isBatchedMesh) obj.dispose();
    if (obj.isSkinnedMesh) obj.skeleton.dispose();
    if (obj.geometry) owned.add(obj.geometry);
    for (const m of [obj.material ?? []].flat()) {
      owned.add(m);
      for (const v of Object.values(m)) if (v?.isTexture) owned.add(v);
      for (const u of Object.values(m.uniforms ?? {})) if (u.value?.isTexture) owned.add(u.value);
    }
  });
  for (const r of owned) {
    if (keep.has(r)) continue;
    r.dispose();
    if (r.isTexture) r.source?.data?.close?.();
  }
  root.removeFromParent();
}

const distanceToBounds = ([minX, minZ, maxX, maxZ], p) =>
  Math.hypot(Math.max(minX - p.x, 0, p.x - maxX), Math.max(minZ - p.z, 0, p.z - maxZ));

export class SegmentStreamer {
  constructor({ scene, manifest, baseUrl = '', load, onReady = () => {}, keep = new Set(),
                loadRadius = 15, unloadRadius = 30, retryMs = 4000, clock = () => performance.now() }) {
    Object.assign(this, { scene, baseUrl, load, onReady, keep, loadRadius, unloadRadius, retryMs, clock });
    this.entries = manifest.segments.map((seg) => ({
      seg, state: 'idle', root: null, ticket: 0, retryAt: 0, loadMs: 0, error: null,
    }));
  }

  update(pos) {
    const now = this.clock();
    for (const e of this.entries) {
      const d = distanceToBounds(e.seg.bounds, pos);
      const due = e.state === 'idle' || (e.state === 'failed' && now >= e.retryAt);
      if (d <= this.loadRadius && due) this.#start(e);
      else if (d > this.unloadRadius && (e.state === 'ready' || e.state === 'loading')) this.#release(e);
    }
  }

  isWalkable(pos) {
    return this.entries.some((x) => distanceToBounds(x.seg.bounds, pos) === 0 && x.state === 'ready');
  }

  async #start(e) {
    const ticket = ++e.ticket;
    const started = this.clock();
    e.state = 'loading';
    try {
      const root = await this.load(this.baseUrl + e.seg.url);
      if (ticket !== e.ticket) return disposeObject(root, this.keep);
      e.root = root;
      this.onReady(e);
      this.scene.add(root);
      Object.assign(e, { state: 'ready', loadMs: this.clock() - started, error: null });
    } catch (error) {
      if (ticket !== e.ticket) return;
      if (e.root) disposeObject(e.root, this.keep);
      Object.assign(e, { root: null, state: 'failed', error, retryAt: this.clock() + this.retryMs });
    }
  }

  #release(e) {
    e.ticket++;
    if (e.root) disposeObject(e.root, this.keep);
    Object.assign(e, { root: null, state: 'idle' });
  }
}
```

`onReady`는 루트를 장면에 넣기 **전에** 부릅니다. 여기서 LOD 조립 같은 후처리가 예외를 던지면 아직 장면 밖에 있는 루트를 해제하고 `failed`로 두므로, 재시도해도 같은 구간이 장면에 두 번 붙지 않습니다.

연결은 짧습니다. 매 프레임 입력으로 **다음 위치를 제안**하고, 스트리머를 갱신한 뒤, 그 위치가 `ready` 구간 안일 때만 옮깁니다.

```js
// src/main.js (excerpt)
import { makeGLTFLoader } from './world/loaders.js';
import { SegmentStreamer } from './world/segment-streamer.js';
import { buildLODs } from './world/lod.js';

const loader = makeGLTFLoader(renderer);
const manifest = await (await fetch('assets/world/manifest.json')).json();
const streamer = new SegmentStreamer({
  scene, manifest, baseUrl: 'assets/world/',
  load: async (url) => (await loader.loadAsync(url)).scene,
  onReady: (e) => buildLODs(e.root),
});

function step(player, next) {
  streamer.update(next);
  if (streamer.isWalkable(next)) player.position.copy(next);
}
```

`loadRadius`는 "걷는 속도 × 최악의 로딩 시간"보다 커야 경계에서 멈추는 일이 드뭅니다. 걷는 속도 4m/s, 휴대폰에서 구간 하나에 3초라면 12m 이상입니다. 이 값들은 이 커리큘럼의 출발 가설이며, 아래 측정으로 고칩니다. 요청이 끝나지 않고 걸려 있으면 상태는 `loading`에 머물고 플레이어는 경계에서 기다립니다. 안전한 쪽으로 실패하는 셈입니다.

### 2-4. LOD 조립

Blender에서 나온 `이름_LOD0`, `이름_LOD1`… 형제 노드를 찾아 부모 아래에 `THREE.LOD`를 만들고 단계로 등록합니다. 기본 거리를 `userData`에 남겨 두면 품질 단계가 거리를 늘리고 줄일 수 있습니다.

```js
// src/world/lod.js
import * as THREE from 'three';

export function buildLODs(root, distances = [0, 20, 45], hysteresis = 0.1) {
  const sets = new Map();
  root.traverse((obj) => {
    const m = /_LOD(\d+)$/.exec(obj.name);
    if (!m) return;
    if (!sets.has(obj.parent)) sets.set(obj.parent, []);
    sets.get(obj.parent)[Number(m[1])] = obj;
  });
  const lods = [];
  for (const [parent, levels] of sets) {
    const lod = new THREE.LOD();
    lod.userData.baseDistances = distances.slice(0, levels.length);
    parent.add(lod);
    levels.forEach((obj, i) => lod.addLevel(obj, distances[i], hysteresis));
    lods.push(lod);
  }
  return lods;
}
```

순회가 끝난 뒤에 노드를 옮깁니다. 순회 중에 `addLevel`로 자식을 옮기면 순회가 건너뛰는 노드가 생깁니다.

### 2-5. 풀 타일과 소품 배칭, 품질 단계

같은 파일(`src/world/lod.js`)에 이어서 씁니다. `tile.count`는 버퍼를 다시 만들지 않고 그릴 인스턴스 수만 줄이므로 품질 단계의 손잡이로 쓰기 좋습니다.

```js
// src/world/lod.js (continued)
export function createGrassTiles({ geometry, material, size = 120, tileSize = 20, perTile = 3000,
                                   heightAt = () => 0 }) {
  const group = new THREE.Group();
  const m = new THREE.Matrix4(), q = new THREE.Quaternion(), p = new THREE.Vector3(), s = new THREE.Vector3();
  const up = new THREE.Vector3(0, 1, 0);
  for (let tx = -size / 2; tx < size / 2; tx += tileSize) {
    for (let tz = -size / 2; tz < size / 2; tz += tileSize) {
      const tile = new THREE.InstancedMesh(geometry, material, perTile);
      for (let i = 0; i < perTile; i++) {
        p.set(tx + Math.random() * tileSize, 0, tz + Math.random() * tileSize);
        p.y = heightAt(p.x, p.z);
        q.setFromAxisAngle(up, Math.random() * Math.PI * 2);
        s.setScalar(0.7 + Math.random() * 0.6);
        tile.setMatrixAt(i, m.compose(p, q, s));
      }
      tile.computeBoundingSphere();
      group.add(tile);
    }
  }
  return group;
}

export function batchProps(placements, geometries, material) {
  let vertices = 0, indices = 0;
  for (const g of Object.values(geometries)) {
    vertices += g.attributes.position.count;
    indices += g.index.count;
  }
  const batch = new THREE.BatchedMesh(placements.length, vertices, indices, material);
  const ids = Object.fromEntries(Object.entries(geometries).map(([k, g]) => [k, batch.addGeometry(g)]));
  for (const { kind, matrix } of placements) batch.setMatrixAt(batch.addInstance(ids[kind]), matrix);
  return batch;
}

export const QUALITY = {
  low:    { pixelRatio: 1,   shadowMapSize: 512,  grassDensity: 0.3, lodScale: 0.6 },
  medium: { pixelRatio: 1.5, shadowMapSize: 1024, grassDensity: 0.6, lodScale: 1.0 },
  high:   { pixelRatio: 2,   shadowMapSize: 2048, grassDensity: 1.0, lodScale: 1.4 },
};

export function applyQuality(name, { renderer, sun, grass, lods }) {
  const q = QUALITY[name];
  renderer.setPixelRatio(Math.min(globalThis.devicePixelRatio ?? 1, q.pixelRatio));
  sun.shadow.mapSize.set(q.shadowMapSize, q.shadowMapSize);
  sun.shadow.map?.dispose();
  sun.shadow.map = null;
  for (const tile of grass.children) tile.count = Math.floor(tile.instanceMatrix.count * q.grassDensity);
  for (const lod of lods) lod.levels.forEach((l, i) => { l.distance = lod.userData.baseDistances[i] * q.lodScale; });
}
```

- 행렬을 다 넣은 뒤 `computeBoundingSphere()`를 부릅니다. `InstancedMesh`는 인스턴스 전체를 감싸는 자기 경계 구로 컬링되며, 이 값은 비어 있을 때 한 번만 계산됩니다. 나중에 행렬을 바꾸면 다시 불러야 합니다.
- `batchProps`의 형태들은 같은 속성 구성과 인덱스를 가져야 합니다. 소품 키트(M10)를 한 재질과 한 아틀라스로 맞춰 둔 이유가 여기서 드러납니다.
- 품질 단계의 숫자는 이 커리큘럼의 출발 가설입니다. 원신이 PC·콘솔과 모바일에 다른 파이프라인을 쓴다는 [공식] 발표처럼, 단계마다 **무엇을 포기하는지**를 표로 남기는 것이 숫자보다 중요합니다.

### 2-6. 측정 도구

프레임마다 `renderer.info`를 읽습니다. 후처리처럼 한 프레임에 여러 번 렌더링하면 기본 설정에서는 마지막 패스의 숫자만 남으므로, `autoReset`을 끄고 프레임 끝에서 직접 `reset()`합니다([비HoYo 공식] [WebGLRenderer.info](https://threejs.org/docs/pages/WebGLRenderer.html)). **같은 경로**는 웨이포인트 목록을 재생해서 지킵니다. 사람이 손으로 걸으면 매번 다른 곳을 보고 다른 속도로 걸어 전후 비교가 무너집니다.

```js
// src/perf/probe.js
const pct = (sorted, p) => sorted[Math.min(sorted.length - 1, Math.floor(sorted.length * p))];

export class PerfProbe {
  constructor(renderer, label) {
    this.renderer = renderer;
    this.label = label;
    this.samples = [];
    this.last = 0;
    renderer.info.autoReset = false;
  }

  frame(now) {
    const { render, memory } = this.renderer.info;
    if (this.last) {
      this.samples.push({ ms: now - this.last, calls: render.calls, triangles: render.triangles,
                          geometries: memory.geometries, textures: memory.textures });
    }
    this.last = now;
    this.renderer.info.reset();
  }

  summary(extra = {}) {
    const ms = this.samples.map((s) => s.ms).sort((a, b) => a - b);
    const max = (k) => Math.max(...this.samples.map((s) => s[k]));
    return {
      label: this.label,
      frames: ms.length,
      frameMs: { p50: pct(ms, 0.5), p95: pct(ms, 0.95), over33: ms.filter((x) => x > 33.4).length },
      maxCalls: max('calls'), maxTriangles: max('triangles'),
      maxGeometries: max('geometries'), maxTextures: max('textures'),
      ...extra,
    };
  }
}

export function makePathReplay(waypoints, speed = 4) {
  let i = 0;
  return (position, dt) => {
    if (i >= waypoints.length) return true;
    const [x, z] = waypoints[i];
    const dx = x - position.x, dz = z - position.z, d = Math.hypot(dx, dz);
    const step = speed * dt;
    if (d <= step) { position.x = x; position.z = z; i++; }
    else { position.x += (dx / d) * step; position.z += (dz / d) * step; }
    return false;
  };
}
```

구간 파일의 전송 크기와 시간은 Resource Timing으로 읽습니다. `performance.getEntriesByType('resource')`에서 `.glb` 항목의 `transferSize`와 `duration`을 모으면 됩니다([비HoYo 공식] [MDN transferSize](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize)). M13의 `main.js`가 이 셋을 묶어 보고서 JSON으로 내려받게 합니다.

### 2-7. 측정 프로토콜

1. **경로를 고정합니다.** M7 동선도를 따라 시작점에서 랜드마크까지 웨이포인트 `[[x, z], ...]`를 `public/paths/route-a.json`에 적습니다. 모든 측정은 `?replay=paths/route-a.json`으로 돌립니다.
2. **한 번에 하나만 바꿉니다.** 기준 → 구간 스트리밍 → LOD → 풀 타일 → 소품 배칭 → 압축 순서로 하나씩 켜고, 단계마다 같은 경로를 3회 돌립니다. 첫 회는 캐시가 빈 상태(시크릿 창)로, 나머지 두 회는 캐시가 찬 상태로 둡니다.
3. **같은 빌드를 두 기기에서 돌립니다.** 데스크톱과 **실제 휴대폰**에서 `?device=desktop&q=high`, `?device=phone&q=low`처럼 라벨을 URL에 넣습니다. 휴대폰은 충전기를 빼고 화면 밝기를 고정하며, 3회 연속 실행에서 숫자가 점점 나빠지면 발열을 의심하고 기록합니다. 개발자 도구의 기기 에뮬레이션은 화면 크기만 흉내 낼 뿐 GPU를 흉내 내지 않으므로 측정에 쓰지 않습니다.
4. **숫자를 해석합니다.** `requestAnimationFrame` 간격은 화면 주사율에 묶입니다. 60Hz 화면에서 p50이 16.7ms라면 "예산 안"이라는 뜻일 뿐 여유가 얼마인지는 알려 주지 않습니다. 끊김은 p95와 33.4ms를 넘은 프레임 수(`over33`)로 봅니다. WebGL은 GPU 메모리를 알려 주지 않으므로, `maxTextures`와 텍스처 목록으로 추정치를 따로 적습니다(앞 절의 픽셀당 바이트 계산).
5. **표로 남깁니다.**

```markdown
<!-- docs/perf-report.md -->
| 단계 | 기기·품질 | 프레임 p50/p95 (ms) | over33 | 최대 그리기 호출 | 최대 삼각형 | 텍스처 수 | GPU 텍스처 추정 (MB) | 첫 구간 로딩 (KB/ms) | 메모 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 기준 | desktop·high |  |  |  |  |  |  |  |  |
| +스트리밍 | desktop·high |  |  |  |  |  |  |  |  |
| +LOD·타일·배칭 | phone·low |  |  |  |  |  |  |  |  |
| +meshopt·KTX2 | phone·low |  |  |  |  |  |  |  |  |
```

출발 가설로 휴대폰에서 그리기 호출 100 이하, 프레임 p95 33.3ms 이하(30fps)를 둡니다. 이 커리큘럼이 정한 시작점일 뿐이며, 첫 측정 뒤 목표를 다시 씁니다.

## 산출물과 완료 기준

**산출물.** 구간 컬렉션과 LOD 표시가 된 `region.blend`, `tools/export_segments.py`, 압축 스크립트, `src/world/`의 로더·스트리머·LOD 모듈, `src/perf/probe.js`, 고정 경로 JSON, 두 기기의 전후 측정표.

- [ ] **구간 분할과 로딩**: 경계 기준 불러오기·해제. 구간을 오가도 `renderer.info.memory`가 계속 늘지 않고, 로딩 실패 시 플레이어가 경계에 머문다.
- [ ] **LOD·인스턴싱·배칭**: 거리별 교체, 타일 풀, 소품 배칭. 각각을 켠 전후의 그리기 호출·삼각형 수가 표에 있다.
- [ ] **압축과 실기기 측정**: Draco·meshopt·KTX2, 같은 경로의 전후 측정표. 데스크톱과 실제 휴대폰 두 줄이 모두 있다.

## jian-adventure 노트

> 한 취미 게임 프로젝트를 읽기 전용으로 검토했을 때, 장면의 그리기 호출은 212~292회로 스스로 제안한 50~100회를 크게 넘었고, 텍스처는 GPU 압축 없이 올라갔으며, 걷기 전에 월드 전체를 불러왔습니다. 첫 JavaScript는 200kB 예산 중 199.6kB를 이미 쓰고 있었고, 휴대폰에서 잰 숫자는 하나도 없었습니다. 예산을 문서에 적는 것만으로는 아무것도 막지 못합니다. 같은 경로를 실기기에서 재는 습관이 예산을 지키게 합니다.

## 정리

- 호요버스가 스트리밍과 로딩에 대해 공개한 것은 PS5용 파일 로더, 동적 리소스 로딩, 플랫폼별 파이프라인 같은 보도 수준의 방향뿐입니다. 구현은 three.js와 glTF 도구의 공식 문서에서 가져왔습니다.
- 구간 로더는 상태 넷(`idle`·`loading`·`ready`·`failed`)과 두 반경으로 설명됩니다. 준비되지 않은 구간에는 들어가지 않고, 늦게 도착한 결과는 해제합니다.
- LOD는 거리, 인스턴싱은 같은 형태, 배칭은 같은 재질을 묶습니다. 큰 인스턴스 하나는 거의 항상 화면 안으로 판정되므로 풀은 타일로 나눕니다.
- WebP는 내려받는 크기를, KTX2는 GPU 메모리까지 줄입니다. 휴대폰의 메모리 문제는 KTX2로 풉니다.
- 측정은 고정 경로, 한 번에 하나의 변경, 두 기기, p95와 끊긴 프레임 수로 합니다.

### 다음 학습 (Next Learning)

- 이전: [M11 하늘·대기·시간대 조명과 후처리](/2026/11/21/hoyo-style-m11-sky-atmosphere-time-of-day.html)
- 다음: [M13 캡스톤, 오리지널 캐릭터가 걷는 작은 지역](/2026/11/21/hoyo-style-m13-capstone.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보: **Web-World-Streaming-and-Performance**(F13), **Blender-Python-Asset-Pipeline**(F14)

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 영상**

- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020(Unity Japan 일본어판)
- Shuo Xu, ['Genshin Impact': Building a Scalable AI System](https://gdcvault.com/play/1026968), GDC 2021
- Genshin Impact 공식 채널, [The Adventure Continues on PlayStation®5 on April 28](https://www.youtube.com/watch?v=56kD6AC6SlE)(설명란 기준)
- 같은 영상의 일본어판, [【原神】PlayStation®5開発者インタビュー](https://www.youtube.com/watch?v=UvvagG4eg4E)(설명란 기준)

**[공식·보도] 기사**

- Wccftech, [Genshin Impact Full Native 4K on PS5, Qingyun Peak Area Remade](https://wccftech.com/genshin-impact-native-4k-ps5-gameplay-footage-qingyun-peak-remade/)
- ASCII, [『原神』PlayStation 5版の開発者インタビュー](https://weekly.ascii.jp/elem/000/004/052/4052594/)
- 패미통, [원신 3주년 인터뷰](https://www.famitsu.com/news/202309/28318660.html), [원신 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html)
- Noisy Pixel, [Genshin Impact Interview: How it Started and the Future](https://noisypixel.net/genshin-impact-developer-interview-mihoyo/)

**[커뮤니티]** 이 모듈에서는 쓰지 않았습니다. 원신의 스트리밍·LOD를 역분석한 커뮤니티 자료도 찾지 못했습니다.

**[비HoYo 공식] 도구와 표준 문서**

- three.js: [LOD](https://threejs.org/docs/pages/LOD.html), [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html), [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html), [Object3D.frustumCulled](https://threejs.org/docs/pages/Object3D.html), [GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html), [DRACOLoader](https://threejs.org/docs/pages/DRACOLoader.html), [KTX2Loader](https://threejs.org/docs/pages/KTX2Loader.html), [WebGLRenderer.info](https://threejs.org/docs/pages/WebGLRenderer.html), [How to dispose of objects](https://threejs.org/manual/pages/how-to-dispose-of-objects.html)
- 압축 도구: [glTF-Transform CLI](https://gltf-transform.dev/cli), [gltfpack](https://meshoptimizer.org/gltf/)
- glTF 확장: [EXT_mesh_gpu_instancing](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/EXT_mesh_gpu_instancing/README.md), [EXT_meshopt_compression](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/EXT_meshopt_compression/README.md), [KHR_draco_mesh_compression](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_draco_mesh_compression/README.md), [KHR_texture_basisu](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_basisu/README.md)
- Blender: [glTF 내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html), [Decimate 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/decimate.html), [명령줄 인자](https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html)
- Web: [MDN, PerformanceResourceTiming.transferSize](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize)

**찾지 못한 것.** 원신·스타레일·ZZZ의 모바일 오픈 월드 스트리밍, 구간 분할, LOD 정책, 그리기 호출 예산, 텍스처 압축 형식에 대한 공식 설명. Unity 블로그의 원신 PS5 인터뷰는 현재 404라 인용하지 않았습니다.
