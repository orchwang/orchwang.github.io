---
layout: post
title: "HoYo-Style 3D M6b: 2차 움직임, 액션 연출, 애니메이션 상태 머신"
date: 2026-11-23 00:07:30
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, animation, performance, state-machine]
published: true
excerpt: "머리카락과 망토를 spring bone으로 흔들고, 공격 하나를 예비-타격-여파의 세 박자로 손키하며, three.js에서 Idle·Move·Attack을 표로 정의한 상태 머신으로 전환합니다. 마지막으로 캐릭터 한 명의 비용을 재현 가능한 절차로 측정합니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="공격 하나를 옆에서 본 세 장의 실루엣과 그 아래의 시간 막대. 왼쪽은 예비 동작으로 오른팔을 뒤로 젖힌 모습, 가운데는 타격으로 팔을 앞으로 뻗고 몸이 앞으로 나간 모습, 오른쪽은 여파로 팔이 아래로 내려온 모습이다. 오른팔은 강조색이다. 시간 막대는 전체 27프레임을 네 구간으로 나눈다. 예비 5프레임, 타격 3프레임, 정지 2프레임, 여파와 복귀 17프레임이며, 타격 구간이 가장 짧고 여파 구간이 가장 길다." viewBox="0 0 320 300" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>공격의 세 박자 — 예비, 타격, 여파</title>
  <text x="12" y="26" font-size="14" font-weight="700" fill="currentColor">공격의 세 박자</text>
  <text x="12" y="45" font-size="11" fill="var(--text-light)">짧은 타격 앞뒤에 예비와 여파를 둔다</text>
  <line x1="12" y1="168" x2="308" y2="168" stroke="currentColor" stroke-opacity="0.45" stroke-width="1.2"/>
  <g stroke-linecap="round" stroke-linejoin="round" fill="none">
    <path d="M52,112 L48,140 L44,166 M52,112 L58,140 L64,166" stroke="currentColor" stroke-width="3"/>
    <line x1="52" y1="112" x2="50" y2="86" stroke="currentColor" stroke-width="4.8"/>
    <path d="M50,90 L36,78 L28,64" stroke="var(--accent-color)" stroke-width="3"/>
    <path d="M148,112 L134,140 L124,166 M148,112 L170,138 L184,166" stroke="currentColor" stroke-width="3"/>
    <line x1="148" y1="112" x2="156" y2="86" stroke="currentColor" stroke-width="4.8"/>
    <path d="M155,90 L180,88 L204,88" stroke="var(--accent-color)" stroke-width="3"/>
    <path d="M252,112 L246,140 L242,166 M252,112 L266,138 L272,166" stroke="currentColor" stroke-width="3"/>
    <line x1="252" y1="112" x2="256" y2="86" stroke="currentColor" stroke-width="4.8"/>
    <path d="M255,90 L266,104 L278,112" stroke="var(--accent-color)" stroke-width="3"/>
  </g>
  <circle cx="49" cy="77" r="7" fill="currentColor"/>
  <circle cx="159" cy="77" r="7" fill="currentColor"/>
  <circle cx="258" cy="77" r="7" fill="currentColor"/>
  <g font-size="11" text-anchor="middle">
    <text x="48" y="186" font-weight="700" fill="currentColor">6프레임</text>
    <text x="48" y="202" fill="var(--text-light)">예비</text>
    <text x="152" y="186" font-weight="700" fill="currentColor">9프레임</text>
    <text x="152" y="202" fill="var(--text-light)">타격</text>
    <text x="252" y="186" font-weight="700" fill="currentColor">20프레임</text>
    <text x="252" y="202" fill="var(--text-light)">여파</text>
  </g>
  <rect x="12" y="222" width="296" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-opacity="0.5" stroke-width="1.2"/>
  <rect x="12" y="222" width="55" height="22" rx="3" fill="currentColor" fill-opacity="0.25"/>
  <rect x="67" y="222" width="33" height="22" fill="var(--accent-color)"/>
  <rect x="100" y="222" width="22" height="22" fill="currentColor" fill-opacity="0.5"/>
  <line x1="67" y1="222" x2="67" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <line x1="100" y1="222" x2="100" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <line x1="122" y1="222" x2="122" y2="244" stroke="currentColor" stroke-width="1.2"/>
  <g font-size="11" fill="currentColor">
    <text x="12" y="264">예비 5f(0.21초) · 타격 3f(0.13초)</text>
    <text x="12" y="282">정지 2f(0.08초) · 여파와 복귀 17f(0.71초)</text>
  </g>
</svg>
<figcaption>한 번의 공격은 27프레임(1.125초)이다. 손이 가장 빠른 구간은 타격의 3프레임뿐이고, 앞의 예비와 뒤의 여파가 그 3프레임을 읽히게 만든다. 프레임 배치는 이 커리큘럼의 출발 가설이다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M6a 몸 동작, 키 포즈·타이밍·이동 루프](/2026/11/21/hoyo-style-m6-character-animation-performance.html) · 다음: [M7 월드·레벨 디자인, 레이아웃과 랜드마크](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)

## 이 모듈에서 할 일

[M6a](/2026/11/21/hoyo-style-m6-character-animation-performance.html)에서 캐릭터는 걷고 달리고 숨 쉽니다. 하지만 아직 **몸통만** 움직입니다. 머리카락은 머리에 붙은 막대이고, 할 수 있는 동작은 이동뿐입니다. 이 모듈은 세 가지를 더합니다. 몸을 따라 늦게 흔들리는 **2차 움직임**, 연출된 **공격 하나**, 입력에 따라 클립을 고르는 **상태 머신**입니다. 마지막에는 이 모든 것을 얹은 캐릭터 한 명의 **비용**을 잽니다.

M6b는 캐릭터 트랙(M1~M6b)의 마지막 모듈입니다. 여기서 정한 "캐릭터 한 명의 예산"은 M12에서 월드의 비용과 합쳐지고, M13 캡스톤의 측정 보고서로 이어집니다. 월드의 비용(지형, 식생, 스트리밍)은 여기서 다루지 않습니다.

## 학습 목표

1. 머리카락과 망토 뼈 사슬에 `@pixiv/three-vrm`의 spring bone을 붙이고, 믹서 → 월드 행렬 → spring bone 순서로 갱신해야 하는 이유를 설명한다.
2. 공격 하나를 **예비(anticipation) - 타격(impact) - 여파(follow-through)** 순서로 손키하고, 손의 속도로 타격 구간이 가장 빠른지 확인한다.
3. 이동이 연출의 일부인 액션을 `root` 뼈의 이동 키로 만들고, 그 이동이 클립 안에서 끝나게 설계한다.
4. `Idle`·`Move`·`Attack` 상태 머신을 **전이 표**로 정의하고, 취소 구간 같은 규칙을 표 안에 넣는다.
5. `renderer.info`와 프레임 간격·CPU 시간으로 성능 패널을 만들고, **같은 조건에서 반복할 수 있는 측정 절차**로 인원별(1·3·5명), LOD 전후, 외곽선 전후의 표를 채운다.
6. 측정한 숫자가 무엇에 막혀 있는지(주사율, CPU, GPU, 화면 밖 컬링) 설명한 뒤에만 그 숫자로 예산을 정한다.

## 개념: HoYo는 2차 움직임을 어떻게 다룬다고 말했나

호요버스는 머리카락과 꼬리의 구현을 기술 발표로 공개하지 않았습니다. 확인한 자료는 인터뷰와 보도입니다.

- ZZZ 제작진은 덩어리 지고 줄무늬가 있는 머리카락이 가장 어려운 기술 문제라고 말합니다. 스키닝에 Maya의 다이내믹스 계산을 쓰고, 때로는 프레임마다 머리 모양을 직접 조정한다고 합니다("髪の毛はまさに私たちの一生の敵", 머리카락은 평생의 적). 컷신용 리그는 게임 리그를 다시 만들어 보조 컨트롤러를 많이 더했다고도 합니다([공식·보도] [Game*Spark, ZZZ 디자인·애니메이션 팀 인터뷰](https://www.gamespark.jp/article/2024/12/11/147674.html)).
- 원신의 보스 아자다하 제작 비하인드를 정리한 기사는 꼬리가 게임 버전에서 큰 문제였고, 성능을 잃지 않으려고 Unity를 수정했다고 전합니다([공식·보도] [MMOBomb](https://mmobomb.com/news/see-went-making-genshin-impacts-geo-dragon-azhdaha-latest-behind-scenes-video)).

이 커리큘럼이 가져오는 원칙은 두 가지입니다. 2차 움직임은 시뮬레이션으로 시작하되 결과를 눈으로 보고 손으로 고칩니다. 그리고 그 시뮬레이션은 성능을 잃지 않는 범위에서만 씁니다. HoYo의 실제 리그 구조와 시뮬레이션 설정은 공개되지 않았으므로 아래 수치는 모두 이 커리큘럼의 출발 가설입니다.

## 개념: 공격의 세 박자

공격을 읽히게 만드는 것은 타격 자체보다 그 앞뒤입니다. 예비 동작(타격 전에 반대 방향으로 힘을 모으는 동작)과 여파(타격 뒤에 몸이 남아서 따라오는 동작)는 고전 애니메이션의 원칙으로 잘 알려져 있습니다(Frank Thomas · Ollie Johnston, *The Illusion of Life*, [비HoYo 공식]). 타격은 가장 짧고 가장 빠르게, 예비와 여파는 상대적으로 길고 느리게 둡니다.

| 구간 | 프레임(24fps) | 시간 | 하는 일 | 이 클립의 포즈 |
| --- | --- | --- | --- | --- |
| 예비 | 1~6 | 0.208초 | 오른팔을 뒤로 젖히고 몸을 살짝 낮춤 | `arm.R` -70도, 척추 -8도, 골반 -3cm |
| 타격 | 6~9 | 0.125초 | 팔을 앞으로 휘두르며 한 걸음 내딛음 | `arm.R` 100도, 척추 10도, `root` 앞으로 0.35m |
| 정지 | 9~11 | 0.083초 | 임팩트 직후 잠깐 멈춤(타격감) | `arm.R` 110도, `root` 0.38m |
| 여파와 복귀 | 11~28 | 0.708초 | 팔이 늘어지며 내려오고 제자리로 돌아옴 | `arm.R` 30도 → 0도, `root` 0.12m → 0m |

이 표의 프레임 배치와 각도는 이 커리큘럼의 출발 가설입니다. 정지 2프레임은 일부러 넣는 **멈춤**으로, 같은 속도로 휘두르고 바로 돌아오면 가벼워 보이기 때문입니다(일반적인 제작 관행).

**이동은 클립 안에서 끝나게 합니다.** 이 공격은 앞으로 0.38m 나가지만 마지막 프레임에서 `root`가 0으로 돌아옵니다. three.js에서 `root` 뼈의 이동은 스켈레톤 안의 움직임일 뿐 오브젝트(`character.root`)를 옮기지 않습니다. 클립이 끝나는 위치와 시작 위치가 같으면 끝에서 뚝 튀는 일이 없고, 게임 코드와 클립이 위치를 두고 다투지도 않습니다. 공격이 캐릭터를 실제로 앞으로 보내야 한다면 클립의 `root` 이동량을 읽어 오브젝트에 더하는 별도 설계가 필요합니다. 이 모듈은 거기까지 가지 않습니다.

## 개념: spring bone, 몸을 따라 늦게 오는 움직임

머리카락과 망토는 몸의 움직임에 **조금 늦게, 조금 더 크게** 따라옵니다. 이것을 키로 일일이 찍으면 공격마다 다시 찍어야 합니다. 대신 뼈 사슬에 스프링 시뮬레이션을 붙입니다. `VRMSpringBoneJoint(뼈, 자식 뼈, 설정)`을 사슬의 마디마다 만들고 `VRMSpringBoneManager`에 넣습니다. VRM 파일이 아니어도 뼈만 있으면 됩니다([비HoYo 공식] [@pixiv/three-vrm](https://github.com/pixiv/three-vrm), MIT).

| 설정 | 의미 | 머리카락 | 망토 |
| --- | --- | --- | --- |
| `stiffness` | 원래 자세로 돌아가려는 힘 | 1.2 | 0.6 |
| `dragForce` | 속도를 줄이는 저항 | 0.4 | 0.3 |
| `gravityPower` | 아래로 당기는 힘 | 0.2 | 0.6 |

망토는 머리카락보다 뻣뻣하지 않고(낮은 `stiffness`) 무겁습니다(높은 `gravityPower`). 이 값도 출발 가설이고, 결과를 눈으로 보고 고칩니다.

**갱신 순서.** 매 프레임 믹서를 먼저 갱신하고, 월드 행렬을 갱신한 뒤 spring bone을 갱신합니다. 순서가 바뀌면 사슬이 한 프레임 늦게 따라옵니다.

## 개념: 상태 머신은 표로 쓴다

`if (attacking) { ... } else if (moving) { ... }` 식의 불리언 묶음은 상태가 셋만 돼도 어떤 조합이 가능한지 한눈에 안 보입니다. 상태와 이벤트를 **표**로 쓰면 가능한 전이가 전부 보이고, 규칙(공격 중에는 이동 입력을 무시, 여파 구간부터는 이동으로 취소 가능)이 표 안에 들어갑니다.

| 현재 상태 | 이벤트 | 다음 상태 | 조건 |
| --- | --- | --- | --- |
| Idle | `move` | Move | 없음 |
| Idle | `attack` | Attack | 없음 |
| Move | `stop` | Idle | 없음 |
| Move | `move` | Move | 속도만 갱신 |
| Move | `attack` | Attack | 없음 |
| Attack | `done` | Idle | 클립이 끝났을 때(믹서의 `finished` 이벤트) |
| Attack | `move` | Move | 공격 시작 후 0.458초(11프레임) 이상 지났을 때만. 아니면 거절 |

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Move: move
    Move --> Idle: stop
    Idle --> Attack: attack
    Move --> Attack: attack
    Attack --> Idle: done (clip finished)
    Attack --> Move: move (after 0.458 s)
```

다른 이벤트는 **거절**됩니다. 공격 도중의 `attack` 입력은 이 표에 없으므로 무시됩니다. 입력을 잠깐 모아 뒀다가 다음 공격으로 잇는 버퍼는 이 모듈의 범위 밖입니다.

## 개념: 실시간에서 캐릭터는 무엇에 비용을 쓰나

three.js에서 스키닝은 정점 셰이더에서 계산됩니다. CPU 쪽 비용은 `AnimationMixer`가 키를 보간하는 일, 뼈 행렬을 갱신하는 일, spring bone 계산, 그리고 그리기 호출을 제출하는 일입니다. GPU 쪽 비용은 삼각형 수, 화면을 덮는 픽셀 수, 외곽선처럼 같은 메시를 한 번 더 그리는 패스입니다.

- `OutlineEffect`는 메시를 뒷면으로 한 번 더 그리므로 외곽선을 켠 캐릭터의 그리기 호출이 두 배가 됩니다([비HoYo 공식] [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)). 패스가 둘이면 `renderer.info`가 렌더 호출마다 초기화되므로, 문서대로 `autoReset`을 끄고 프레임마다 직접 `reset()`해야 두 패스가 모두 집계됩니다([비HoYo 공식] [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)).
- 원신 콘솔판 발표는 캐릭터에 **캡슐 AO**를 쓴다고 소개합니다. 캐릭터의 접지 그림자를 월드와 다른 저렴한 근사로 처리하는 예입니다([공식] [Unite Seoul 2020 슬라이드](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi)).
- 원신의 AI 발표 보도는 AI를 LOD 0~2단계로 나누고 멀티스레드로 나눠 AI의 CPU 프레임 비용을 약 0.5ms로 줄였다고 전합니다([공식·보도] [패미통 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html), 원 발표 [공식] [GDC Vault](https://gdcvault.com/play/1026968)). 캐릭터를 거리에 따라 다르게 대접하고, 비용을 **밀리초 예산**으로 말한다는 점을 배웁니다. 메시 LOD도 같은 생각입니다.

**웹에서 숫자를 읽을 때의 함정.** `requestAnimationFrame`의 간격은 화면 주사율보다 짧아지지 않습니다. 60Hz 화면에서 프레임 간격이 16.7ms에 붙어 있다면, 그것은 캐릭터의 비용이 아니라 **주사율을 잰 것**입니다. 또 `performance.now()`로 감싼 CPU 시간은 WebGL 명령을 제출하는 데 걸린 시간이고, GPU가 실제로 그리는 시간은 들어 있지 않습니다. 그래서 이 모듈은 두 숫자를 함께 기록하고, 프레임 간격이 바닥에 붙어 있으면 인원을 늘려 예산을 넘는 지점을 찾습니다.

이 모듈의 흐름을 한 장으로 보면 다음과 같습니다. 각 단계 아래 줄은 그 단계를 확인하는 방법입니다.

```mermaid
flowchart TB
    subgraph BL["Blender"]
        OP["M6a의 walk_rig.blend 열기<br/>검증: 클립 3개와 root 뼈"] --> CP["망토 뼈 + Cape 메시"]
        CP --> AT["Attack 손키: 예비 · 타격 · 정지 · 여파<br/>검증: 손 속도 정점이 타격 구간"]
        AT --> EX["glTF 내보내기 (클립 4개)<br/>검증: 클립 이름과 길이"]
    end
    subgraph TJ["three.js"]
        SB["spring bone 머리카락 · 망토<br/>믹서 → 월드 행렬 → spring bone"] --> SM["상태 머신 Idle · Move · Attack<br/>검증: 전이 로그, 거절"]
        SM --> PN["성능 패널<br/>그리기 호출 · 삼각형 · p50·p95 프레임 간격"]
    end
    EX --> SB
    PN --> MT["인원별 측정표<br/>1·3·5명, LOD 전후, 외곽선 전후<br/>검증: 측정 행"]
```

## 실습 1: Blender에서 공격 하나와 망토 만들기

[M6a](/2026/11/21/hoyo-style-m6-character-animation-performance.html)의 스크립트가 남긴 `walk_rig.blend`를 열어, 망토 뼈 사슬과 `Cape` 메시, `Attack` 액션을 더하고 GLB로 내보냅니다. 손으로 하는 순서는 M6a와 같습니다. 1프레임에 시작 포즈, 6프레임에 예비, 9프레임에 타격, 11프레임에 정지, 20프레임에 여파, 28프레임에 처음과 같은 포즈를 넣고, 예비는 천천히 들어가도록 보간을 베지어로 둡니다. 스크립트가 낸 숫자와 내 손키를 비교합니다.

1. 포즈 모드에서 `arm.R`, 척추, 골반, 두 허벅지, `root`를 선택하고 위 프레임에 `I`로 키를 넣습니다. `root`는 앞으로 나가는 이동(뼈 로컬 Z)만 키를 넣습니다.
2. 재생해서 타격 구간(6~9프레임)이 가장 빠르게 보이는지 봅니다. 안 보이면 예비를 늘리거나 타격을 줄입니다.
3. `Attack`을 Push Down으로 NLA에 쌓습니다. 기존 `Idle`·`Walk`·`Run` 트랙은 그대로 둡니다.
4. 망토는 `spine`에 붙은 뼈 3마디(`cape_1`~`cape_3`, 뒤쪽 +Y)와 각 뼈에 가중치를 준 얇은 상자 메시입니다. **몸 메시(`Body_LOD0/1`)에는 넣지 않았습니다.** 삼각형 수가 달라지고 M6a의 기록과 어긋나기 때문입니다.

스크립트는 손의 속도(`arm.R` 뼈 끝의 프레임 간 이동 거리 × 24)를 구간별로 계산해 출력합니다. Blender 5.3에서 백그라운드로 실행해 확인했습니다.

```bash
blender --factory-startup -b --python walk_rig.py -- /tmp/walk_rig.glb
blender --factory-startup -b --python attack_clip.py -- /tmp/walk_rig.blend /tmp/character.glb
```

```python
import sys, math
import bpy, bmesh
from mathutils import Vector

src, out = sys.argv[sys.argv.index("--") + 1:][:2]
bpy.ops.wm.open_mainfile(filepath=src)
scene = bpy.context.scene
rig = bpy.data.objects["Rig"]
FPS = scene.render.fps

CAPE = {  # name: (head, tail, parent); +Y is behind the character
    "cape_1": ((0, 0.13, 1.30), (0, 0.15, 1.05), "spine"),
    "cape_2": ((0, 0.15, 1.05), (0, 0.16, 0.80), "cape_1"),
    "cape_3": ((0, 0.16, 0.80), (0, 0.15, 0.55), "cape_2"),
}
bpy.context.view_layer.objects.active = rig
bpy.ops.object.mode_set(mode="EDIT")
for name, (h, t, parent) in CAPE.items():
    eb = rig.data.edit_bones.new(name)
    eb.head, eb.tail, eb.parent = h, t, rig.data.edit_bones[parent]
    eb.use_connect = parent.startswith("cape")
bpy.ops.object.mode_set(mode="OBJECT")

bm = bmesh.new()
groups = {}
for name, (h, t, _) in CAPE.items():
    made = bmesh.ops.create_cube(bm, size=1.0)
    verts = made["verts"]
    length = (Vector(t) - Vector(h)).length
    bmesh.ops.scale(bm, vec=(0.30, 0.02, length), verts=verts)
    bmesh.ops.translate(bm, vec=(Vector(h) + Vector(t)) / 2, verts=verts)
    bm.verts.index_update()
    groups[name] = [v.index for v in verts]
cape_mesh = bpy.data.meshes.new("Cape")
bm.to_mesh(cape_mesh)
bm.free()
cape = bpy.data.objects.new("Cape", cape_mesh)
scene.collection.objects.link(cape)
for name, ids in groups.items():
    cape.vertex_groups.new(name=name).add(ids, 1.0, "REPLACE")
cape.parent = rig
cape.modifiers.new("Armature", "ARMATURE").object = rig

# phase: (frame, pose). arm.R positive degrees swing forward; root z is the forward lunge in metres.
ATTACK = [
    (1,  {"arm.R": 0,   "spine": 0,  "hips_z": 0.0,   "thigh.L": 0,  "thigh.R": 0,   "root": 0.0}),
    (6,  {"arm.R": -70, "spine": -8, "hips_z": -0.03, "thigh.L": -5, "thigh.R": 5,   "root": -0.04}),  # anticipation
    (9,  {"arm.R": 100, "spine": 10, "hips_z": -0.06, "thigh.L": 30, "thigh.R": -20, "root": 0.35}),   # impact
    (11, {"arm.R": 110, "spine": 12, "hips_z": -0.06, "thigh.L": 30, "thigh.R": -20, "root": 0.38}),   # hold
    (20, {"arm.R": 30,  "spine": 3,  "hips_z": -0.02, "thigh.L": 10, "thigh.R": -8,  "root": 0.12}),   # follow-through
    (28, {"arm.R": 0,   "spine": 0,  "hips_z": 0.0,   "thigh.L": 0,  "thigh.R": 0,   "root": 0.0}),
]

def key_pose(frame, pose):
    for key, value in pose.items():
        if key == "hips_z":
            pb = rig.pose.bones["hips"]
            pb.location = (0, value, 0)
            pb.keyframe_insert("location", frame=frame)
        elif key == "root":
            pb = rig.pose.bones["root"]
            pb.location = (0, 0, value)  # bone-local +Z is world -Y, the forward axis
            pb.keyframe_insert("location", frame=frame)
        else:
            bone = rig.data.bones[key]
            sign = -1 if bone.tail_local.z < bone.head_local.z else 1
            pb = rig.pose.bones[key]
            pb.rotation_mode = "XYZ"
            pb.rotation_euler = (math.radians(sign * value), 0, 0)
            pb.keyframe_insert("rotation_euler", frame=frame)

action = bpy.data.actions.new("Attack")
rig.animation_data.action = action
for frame, pose in ATTACK:
    key_pose(frame, pose)
track = rig.animation_data.nla_tracks.new()
track.name = "Attack"
track.strips.new("Attack", 1, action)

def tip(frame):
    scene.frame_set(frame)
    return rig.matrix_world @ rig.pose.bones["arm.R"].tail

speeds = {f: (tip(f) - tip(f - 1)).length * FPS for f in range(2, 29)}
peak = max(speeds, key=speeds.get)
for name, (a, b) in {"anticipation": (1, 6), "strike": (6, 9), "hold": (9, 11), "recovery": (11, 28)}.items():
    avg = sum(speeds[f] for f in range(a + 1, b + 1)) / (b - a)
    print(f"{name:12s} frames {a:2d}-{b:2d} ({(b - a) / FPS:.3f} s) hand speed avg {avg:.2f} m/s")
print(f"peak hand speed {speeds[peak]:.2f} m/s at frame {peak}")

rig.animation_data.action = None
bpy.ops.export_scene.gltf(filepath=out, export_format="GLB", export_animations=True,
                          export_animation_mode="ACTIONS", export_anim_slide_to_zero=True)
print("exported", out)
```

```text
anticipation frames  1- 6 (0.208 s) hand speed avg 2.15 m/s
strike       frames  6- 9 (0.125 s) hand speed avg 10.61 m/s
hold         frames  9-11 (0.083 s) hand speed avg 0.73 m/s
recovery     frames 11-28 (0.708 s) hand speed avg 1.30 m/s
peak hand speed 15.34 m/s at frame 8
```

타격 구간의 평균 속도가 10.61m/s로 예비(2.15)의 약 5배이고, 정점은 8프레임으로 타격 구간 안에 있습니다. 정지 구간은 0.73m/s로 사실상 멈춥니다. GLB의 JSON을 읽으면 `Attack` 1.125초, `Idle` 2.500초, `Walk` 1.000초, `Run` 0.667초입니다. 숫자가 의도한 모양이 아니면 손키를 고칩니다. 예를 들어 정점이 예비 구간에 있으면 예비가 너무 빠른 것입니다.

## 실습 2: three.js에서 spring bone과 상태 머신

WebGLRenderer 기준이며, three.js r187과 `@pixiv/three-vrm` 3.5에서 확인했습니다. Vite 같은 번들러로 `three`와 `@pixiv/three-vrm`을 설치해 씁니다. M6a의 `locomotion.js`를 `character.js`로 확장합니다. 이동·크로스페이드 코드는 그대로이고, spring bone·LOD·`Attack` 설정이 더해집니다.

```js
import * as THREE from 'three';
import * as SkeletonUtils from 'three/addons/utils/SkeletonUtils.js';
import { VRMSpringBoneJoint, VRMSpringBoneManager } from '@pixiv/three-vrm';

export const GAIT = { Walk: 1.387, Run: 3.399 };
const WALK_TO_RUN = 2.4;
const IDLE_BELOW = 0.1;
const LOD_SWITCH_DISTANCE = 8;

const CHAINS = {
  hair: { names: ['hair_1', 'hair_2', 'hair_3'], stiffness: 1.2, dragForce: 0.4, gravityPower: 0.2 },
  cape: { names: ['cape_1', 'cape_2', 'cape_3'], stiffness: 0.6, dragForce: 0.3, gravityPower: 0.6 },
};

function addChain(springs, root, { names, ...settings }) {
  const bones = names.map((name) => root.getObjectByName(name));
  if (bones.some((bone) => !bone)) return;
  for (let i = 0; i < bones.length - 1; i++) {
    springs.addJoint(new VRMSpringBoneJoint(bones[i], bones[i + 1], {
      ...settings, gravityDir: new THREE.Vector3(0, -1, 0), hitRadius: 0.02,
    }));
  }
}

export function makeCharacter(gltf) {
  const root = SkeletonUtils.clone(gltf.scene);
  const mixer = new THREE.AnimationMixer(root);
  const actions = Object.fromEntries(gltf.animations.map((clip) => [clip.name, mixer.clipAction(clip)]));
  if (actions.Attack) {
    actions.Attack.setLoop(THREE.LoopOnce, 1);
    actions.Attack.clampWhenFinished = true;
  }

  root.updateMatrixWorld(true);
  const springs = new VRMSpringBoneManager();
  for (const chain of Object.values(CHAINS)) addChain(springs, root, chain);
  springs.setInitState();

  const character = {
    root, mixer, actions, springs, current: null, speed: 0,
    lod0: root.getObjectByName('Body_LOD0'),
    lod1: root.getObjectByName('Body_LOD1'),
  };
  play(character, 'Idle', 0);
  return character;
}

export function play(character, name, fade = 0.25) {
  const next = character.actions[name];
  if (character.current === next) return;
  next.reset().setEffectiveWeight(1).play();
  if (character.current) character.current.crossFadeTo(next, fade, false);
  character.current = next;
}

export function setSpeed(character, speed) {
  character.speed = speed;
  const name = speed < IDLE_BELOW ? 'Idle' : speed < WALK_TO_RUN ? 'Walk' : 'Run';
  play(character, name, 0.2);
  if (name !== 'Idle') character.actions[name].timeScale = speed / GAIT[name];
}

export function updateCharacter(character, dt, cameraPosition, useLod = false) {
  character.mixer.update(dt);
  character.root.translateZ(character.speed * dt);
  character.root.updateMatrixWorld(true);
  character.springs.update(dt);
  const near = !useLod || !cameraPosition || character.root.position.distanceTo(cameraPosition) < LOD_SWITCH_DISTANCE;
  character.lod0.visible = near;
  character.lod1.visible = !near;
}
```

`state-machine.js`는 위 전이 표를 그대로 코드로 옮긴 것입니다. 전이는 `TRANSITIONS` 표가, 상태에 들어갈 때 하는 일은 `ENTER` 표가 갖습니다. 조건은 `when` 함수로 표 안에 둡니다.

```js
import { play, setSpeed } from './character.js';

const CANCEL_AT = 11 / 24;

const TRANSITIONS = {
  Idle: { move: 'Move', attack: 'Attack' },
  Move: { stop: 'Idle', attack: 'Attack', move: 'Move' },
  Attack: { done: 'Idle', move: { to: 'Move', when: (m) => m.time >= CANCEL_AT } },
};

const ENTER = {
  Idle: (m) => setSpeed(m.character, 0),
  Move: (m, speed) => setSpeed(m.character, speed),
  Attack: (m) => {
    m.character.speed = 0;
    play(m.character, 'Attack', 0.08);
  },
};

export function makeStateMachine(character) {
  const m = { character, state: 'Idle', time: 0 };
  character.mixer.addEventListener('finished', (e) => {
    if (e.action === character.actions.Attack && m.state === 'Attack') send(m, 'done');
  });
  return m;
}

export function send(m, event, arg) {
  const rule = TRANSITIONS[m.state][event];
  const to = typeof rule === 'object' ? (rule.when(m) ? rule.to : null) : rule;
  if (!to) return false;
  if (to === m.state && to !== 'Move') return false;
  m.state = to;
  m.time = 0;
  ENTER[to](m, arg);
  return true;
}

export function tick(m, dt) {
  m.time += dt;
}
```

브라우저 없이 같은 코드를 Node에서 돌려 확인합니다. 상태 전이를 시나리오로 흘리고(걷기 시작, 이동 중 공격, 공격 4프레임 뒤 이동 입력, 공격 중 정지 입력 등), 같은 시나리오를 spring bone을 끈 캐릭터로도 돌려 머리카락과 망토 끝이 spring bone 때문에 얼마나 달라졌는지 잽니다.

```js
import fs from 'node:fs';
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { makeCharacter, updateCharacter } from './character.js';
import { makeStateMachine, send, tick } from './state-machine.js';

const FPS = 24;
const file = fs.readFileSync(process.argv[2]);
const gltf = await new GLTFLoader().parseAsync(file.buffer.slice(file.byteOffset, file.byteOffset + file.byteLength), '');

const SCRIPT = { 12: ['move', 1.387], 60: ['attack'], 64: ['move', 1.387], 72: ['move', 1.387], 110: ['attack'], 125: ['stop'] };

function run(withSprings) {
  const c = makeCharacter(gltf);
  const m = makeStateMachine(c);
  if (!withSprings) c.springs = { update() {} };
  const log = [];
  const tips = [];
  const tip = new THREE.Vector3();
  const hair = c.root.getObjectByName('hair_3');
  const cape = c.root.getObjectByName('cape_3');
  for (let f = 0; f < 160; f++) {
    const before = m.state;
    if (SCRIPT[f]) {
      const [event, speed] = SCRIPT[f];
      const ok = send(m, event, speed);
      log.push(`f${f} ${event}: ${ok ? 'accepted' : 'rejected'} (${before} -> ${m.state})`);
    }
    updateCharacter(c, 1 / FPS);
    tick(m, 1 / FPS);
    if (m.state !== before && !SCRIPT[f]) log.push(`f${f} auto: ${before} -> ${m.state}`);
    tips.push([hair.localToWorld(tip.set(0, 0.1, 0)).clone(), cape.localToWorld(tip.set(0, 0.1, 0)).clone()]);
  }
  return { log, tips };
}

const withSprings = run(true);
const without = run(false);
console.log(withSprings.log.join('\n'));
const lag = [0, 1].map((i) => Math.max(...withSprings.tips.map((t, f) => t[i].distanceTo(without.tips[f][i]))));
console.log(`max offset caused by spring bones: hair tip ${(1000 * lag[0]).toFixed(0)} mm, cape tip ${(1000 * lag[1]).toFixed(0)} mm`);
```

```bash
node check-attack.mjs character.glb
```

```text
f12 move: accepted (Idle -> Move)
f60 attack: accepted (Move -> Attack)
f64 move: rejected (Attack -> Attack)
f72 move: accepted (Attack -> Move)
f110 attack: accepted (Move -> Attack)
f125 stop: rejected (Attack -> Attack)
f137 auto: Attack -> Idle
max offset caused by spring bones: hair tip 304 mm, cape tip 382 mm
```

읽을 것은 세 가지입니다. 공격 4프레임 뒤(64)의 이동 입력은 취소 구간(0.458초) 전이라 거절되고, 12프레임 뒤(72)의 입력은 받아들여집니다. 공격 중의 `stop`은 표에 없어서 거절되고, 클립이 끝나면 믹서의 `finished` 이벤트가 `done`을 보내 137프레임(110 + 27)에 Idle로 돌아갑니다. 마지막으로 spring bone을 켜고 끈 차이는 머리카락 끝 304mm, 망토 끝 382mm까지 벌어졌으므로 시뮬레이션이 실제로 움직였음이 확인됩니다. 이 두 숫자는 이 시나리오에서만 의미가 있는 값이고, 예쁜지는 눈으로 판단합니다.

**겪으며 기록합니다.** 상태 머신의 `Attack` 상태에서 속도를 0으로 두는 것은 이동 코드가 `character.speed`를 읽기 때문입니다. 이 한 줄이 없으면 공격 중에도 캐릭터가 계속 걸어갑니다. 그리고 `Move`의 `move` 이벤트(속도 갱신)는 같은 상태로의 전이이지만 `ENTER`가 다시 불리도록 일부러 허용했습니다. `to === state`를 일괄적으로 막으면 속도를 바꿀 수 없습니다.

## 실습 3: 캐릭터 한 명의 비용 측정

이제 이 캐릭터를 몇 명까지 얼마나 부드럽게 보여 줄 수 있는지 잽니다. `main.js`는 장면, 키 입력, 성능 패널, 측정을 맡습니다. `1`·`3`·`5`는 인원, `x`는 인원 두 배, `l`은 LOD, `o`는 외곽선, `w`·`i`·`a`는 클립, `m`은 측정입니다. 측정은 모든 캐릭터가 `Walk` 루프를 도는 장면에서 하므로 상태 머신은 쓰지 않고 `play`로 클립을 직접 고릅니다.

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OutlineEffect } from 'three/addons/effects/OutlineEffect.js';
import { makeCharacter, play, updateCharacter } from './character.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(1);
renderer.setSize(1280, 720);
renderer.info.autoReset = false;
document.body.appendChild(renderer.domElement);
const outline = new OutlineEffect(renderer);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xbfd8e8);
scene.add(new THREE.HemisphereLight(0xffffff, 0x667788, 2));
const camera = new THREE.PerspectiveCamera(40, 1280 / 720, 0.1, 100);
camera.position.set(0, 1.6, 6);
camera.lookAt(0, 1, 0);

const gltf = await new GLTFLoader().loadAsync('walk_rig.glb');
const characters = [];
const settings = { count: 1, useLod: false, useOutline: false };

function setCount(n) {
  for (const c of characters.splice(0)) scene.remove(c.root);
  const cols = Math.ceil(Math.sqrt(n));
  for (let i = 0; i < n; i++) {
    const c = makeCharacter(gltf);
    c.root.position.set((i % cols - (cols - 1) / 2) * 1.2, 0, -Math.floor(i / cols) * 1.5);
    play(c, 'Walk', 0);
    scene.add(c.root);
    characters.push(c);
  }
  settings.count = n;
}
setCount(1);

const panel = Object.assign(document.createElement('pre'), { style: 'position:fixed;top:8px;left:8px;margin:0;padding:8px;background:#000a;color:#fff;font:12px monospace' });
document.body.appendChild(panel);

const N = 600;
const intervals = new Float32Array(N);
const cpuTimes = new Float32Array(N);
let frame = 0, last = performance.now(), measuring = null;

const pct = (arr, p) => Array.from(arr).sort((a, b) => a - b)[Math.floor((arr.length - 1) * p)];

function report() {
  const row = [settings.count, settings.useLod ? 'on' : 'off', settings.useOutline ? 'on' : 'off',
    pct(intervals, 0.5).toFixed(2), pct(intervals, 0.95).toFixed(2), pct(cpuTimes, 0.5).toFixed(2),
    renderer.info.render.calls, renderer.info.render.triangles];
  console.log(`| ${row.join(' | ')} |`);
}

addEventListener('keydown', (e) => {
  if ('135'.includes(e.key)) setCount(Number(e.key));
  if (e.key === 'x') setCount(settings.count * 2);
  if (e.key === 'l') settings.useLod = !settings.useLod;
  if (e.key === 'o') settings.useOutline = !settings.useOutline;
  if (e.key === 'w') characters.forEach((c) => play(c, 'Walk'));
  if (e.key === 'i') characters.forEach((c) => play(c, 'Idle'));
  if (e.key === 'a') characters.forEach((c) => play(c, 'Attack', 0.15));
  if (e.key === 'm') measuring = { warmup: 180, left: N };
});

renderer.setAnimationLoop((now) => {
  const interval = now - last;
  last = now;
  const t0 = performance.now();
  renderer.info.reset();
  for (const c of characters) updateCharacter(c, Math.min(interval / 1000, 0.1), camera.position, settings.useLod);
  (settings.useOutline ? outline : renderer).render(scene, camera);
  const cpu = performance.now() - t0;

  intervals[frame % N] = interval;
  cpuTimes[frame % N] = cpu;
  frame++;
  if (measuring && measuring.warmup-- <= 0 && --measuring.left === 0) {
    report();
    measuring = null;
  }
  if (frame % 30 === 0) {
    const { calls, triangles } = renderer.info.render;
    panel.textContent = [
      `characters ${settings.count}  lod ${settings.useLod}  outline ${settings.useOutline}`,
      `frame interval p50 ${pct(intervals, 0.5).toFixed(2)} ms  p95 ${pct(intervals, 0.95).toFixed(2)} ms`,
      `cpu (update+render call) p50 ${pct(cpuTimes, 0.5).toFixed(2)} ms`,
      `draw calls ${calls}  triangles ${triangles}`,
      measuring ? `measuring... ${measuring.warmup > 0 ? 'warmup' : measuring.left + ' frames left'}` : '[m] measure  [1/3/5] count  [x] double  [l] LOD  [o] outline  [w/i/a] clip',
    ].join('\n');
  }
});
```

### 측정 절차 (이 커리큘럼의 출발 가설)

1. **조건 고정.** 캔버스 1280×720, 픽셀 비율 1(코드에서 고정). 다른 탭과 앱을 닫고, 노트북은 전원을 연결합니다. 브라우저 이름과 버전, 기기, 화면 주사율을 표 위에 적습니다.
2. **장면 고정.** 카메라는 움직이지 않고, 모든 캐릭터는 `Walk` 루프를 돕니다.
3. **워밍업 후 기록.** `m`을 누르면 180프레임을 버리고(셰이더 컴파일과 첫 믹서 갱신을 빼기 위해) 600프레임을 기록한 뒤 콘솔에 표 한 줄을 출력합니다.
4. **같은 조건 3회.** 세 줄의 중앙값을 표에 옮깁니다.
5. **행을 믿기 전에 확인.** 그리기 호출이 인원 수(외곽선을 켜면 두 배)와 맞는지 봅니다. 맞지 않으면 캐릭터 일부가 화면 밖에서 컬링된 것이고, 그 행은 캐릭터가 아니라 카메라를 잰 것입니다.
6. **바닥 확인.** p50 간격이 주사율 바닥(60Hz면 16.7ms)에 붙어 있으면 `x`로 인원을 늘려 간격이 바닥에서 떨어지는 인원을 찾고, 그 인원을 함께 적습니다.
7. **모바일.** 같은 페이지를 실기기에서 열고 원격 디버깅(Android Chrome은 `chrome://inspect`, iOS Safari는 Mac의 Web Inspector)으로 콘솔의 표 줄을 읽습니다.

출력 열은 `| 인원 | LOD | 외곽선 | 간격 p50 | 간격 p95 | CPU p50 | 그리기 호출 | 삼각형 |`입니다. 아래는 M6 초판을 쓰며 데스크톱 headless Chrome(60Hz 기준)에서 위 코드로 잰 **한 번의 기록**입니다. 기기 예산이 아니라 숫자를 읽는 연습용입니다.


| 인원 | LOD | 외곽선 | 간격 p50 (ms) | 간격 p95 (ms) | CPU p50 (ms) | 그리기 호출 | 삼각형 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | off | off | 16.70 | 16.80 | 0.10 | 1 | 1,104 |
| 3 | off | off | 16.70 | 16.70 | 0.10 | 3 | 3,312 |
| 5 | off | off | 16.70 | 16.70 | 0.10 | 5 | 5,520 |
| 80 | off | off | 16.70 | 16.70 | 0.90 | 80 | 88,320 |
| 320 | off | off | 16.70 | 16.70 | 2.70 | 284 | 313,536 |
| 320 | on | off | 16.70 | 16.70 | 2.80 | 284 | 104,640 |
| 320 | on | on | 16.70 | 16.70 | 3.80 | 568 | 209,280 |

이 표에서 읽을 것은 세 가지입니다. 간격은 320명에서도 16.7ms 바닥에 붙어 있으므로, 이 기기에서는 프레임 간격이 캐릭터 비용을 재지 못했습니다. CPU 시간은 인원에 거의 비례해 늘었고(80명 0.9ms, 320명 2.7ms), 이것이 이 장면에서 실제로 움직인 숫자입니다. 320명 행의 그리기 호출이 284인 것은 화면 가장자리의 36명이 컬링되었기 때문이고, 외곽선을 켜면 그리기 호출과 삼각형이 정확히 두 배가 되어 `autoReset`을 끈 집계가 두 패스를 모두 셌음을 보여 줍니다. 처음 쓴 배치 코드는 캐릭터를 한 줄로 멀리 세워서 160명에서 그리기 호출이 3으로 떨어졌습니다. 5번 확인이 필요한 이유입니다.

**캐릭터 예산 정하기(출발 가설).** 모바일에서 30fps(33.3ms)를 목표로 하고, 캐릭터 전체가 그중 25%를 넘지 않게 잡습니다. 모바일에서 5명 행의 간격이 바닥에서 떨어진다면 LOD 거리와 외곽선 범위를 먼저 줄이고, 그래도 넘으면 M1의 삼각형 예산으로 돌아갑니다. 숫자는 반드시 내 기기에서 다시 잽니다.

**이 표에 대하여.** 이 표는 M6 초판에서 위와 같은 측정 코드와 같은 메시(`Body_LOD0/1`, 캐릭터 1명 = 그리기 호출 1)로 잰 한 번의 기록이고, M6a·M6b로 나누면서 **다시 재지 않았습니다**. 지금의 `walk_rig.glb`는 `root` 뼈와 `Run`·`Idle` 클립이 더해졌고, `character.glb`는 `Cape` 메시 때문에 캐릭터 1명이 그리기 호출을 하나 더 씁니다. 숫자는 읽는 연습용으로만 쓰고, 내 기기에서 `m`으로 다시 재서 표를 채웁니다.

## 산출물과 완료 기준

- Blender: 망토 뼈와 `Cape` 메시, 예비-타격-여파를 손키한 `Attack` 액션이 NLA에 쌓인 파일, 내보낸 `character.glb`(클립 4개).
- three.js: spring bone 머리카락과 망토, 전이 표로 정의한 `Idle`·`Move`·`Attack` 상태 머신, Node 전이 검사 결과, 성능 패널과 데스크톱·모바일 측정표(인원 1·3·5, LOD 전후, 외곽선 전후).

- [ ] **2차 움직임**: 머리카락·망토 spring bone
- [ ] **액션 연출**: 예비-타격-여파 공격 하나, 손 속도 확인
- [ ] **상태 머신**: Idle·Move·Attack 전이 표와 거절·취소 검사
- [ ] **캐릭터 예산**: 인원별 데스크톱·모바일 측정, LOD 적용 전후 비교

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰한 2026-11-21 기준으로, 확인한 `.blend` 어디에도 아마추어가 없었고 게임 속 주인공은 캡슐과 구체였습니다. 즉 spring bone도, 공격 클립도, 상태 머신도 붙일 대상이 아직 없었습니다. 이 모듈의 순서(리그 → 클립 → 상태 → 측정)는 그 프로젝트가 몸 하나를 움직이게 만든 다음에 밟을 길이기도 합니다. 또 그 프로젝트의 측정 기록에는 휴대폰 실측이 없었으므로, 이 모듈이 모바일 행을 요구하는 이유도 같습니다.

## 정리

- ZZZ 제작진은 머리카락을 시뮬레이션에 손 수정을 더해 다룬다고 말했습니다([공식·보도]). 이 모듈은 spring bone으로 시작하고 눈으로 고칩니다.
- 공격은 예비-타격-여파의 세 박자이고, 손 속도가 타격 구간에서 가장 높은지 숫자로 확인했습니다(평균 10.61m/s, 정점 8프레임).
- 상태 머신은 전이 표와 `ENTER` 표로 씁니다. 취소 구간 같은 규칙을 표 안에 넣으면 거절되는 입력이 한눈에 보이고, Node에서 시나리오로 검사할 수 있습니다.
- 믹서 → 월드 행렬 → spring bone 순서로 갱신합니다. 프레임 간격이 주사율 바닥에 붙어 있으면 비용을 잰 것이 아닙니다. CPU 시간, 그리기 호출, 삼각형을 함께 보고, 그리기 호출이 인원과 맞는지 확인한 뒤에 예산을 정합니다.

### 다음 학습 (Next Learning)

- 이전: [M6a 몸 동작, 키 포즈·타이밍·이동 루프](/2026/11/21/hoyo-style-m6-character-animation-performance.html)
- 다음: [M7 월드·레벨 디자인, 레이아웃과 랜드마크](/2026/11/21/hoyo-style-m7-level-design-layout-landmarks.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 제안: F6 **Stylized-Hair**(덩어리 머리와 spring bone), F7 **Character-Animation-for-Web**(클립 설계, 리타기팅, 표정 애니메이션)

## 참고 자료

**[공식] 호요버스·miHoYo 발표와 영상**

- Zhenzhong Yi, [「原神」におけるコンソールプラットフォーム開発](https://www.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), Unite Seoul 2020 (Unity Japan 일본어판). 캐릭터 캡슐 AO
- Shuo Xu, ['Genshin Impact': Building a Scalable AI System](https://gdcvault.com/play/1026968), GDC 2021

**[공식·보도] 인터뷰와 발표 기사**

- Game*Spark, [ZZZ 디자인·애니메이션 팀 인터뷰(Animedia 재수록)](https://www.gamespark.jp/article/2024/12/11/147674.html)
- 패미통, [원신 AI 발표 리포트](https://www.famitsu.com/news/202107/22228078.html)
- MMOBomb, [아자다하 제작 비하인드 정리](https://mmobomb.com/news/see-went-making-genshin-impacts-geo-dragon-azhdaha-latest-behind-scenes-video)

**[비HoYo 공식] 도구와 표준 문서**

- three.js, [AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html), [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html), [OutlineEffect.js](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/effects/OutlineEffect.js)
- pixiv, [@pixiv/three-vrm](https://github.com/pixiv/three-vrm) (MIT, spring bone 포함)
- Frank Thomas · Ollie Johnston, *The Illusion of Life: Disney Animation* (1981). 예비와 여파

**찾지 못한 것.** 원신·스타레일·ZZZ의 머리카락·꼬리 시뮬레이션 구현, 공격 모션의 프레임 배치, 상태 머신 구조, 캐릭터 LOD 단계, 모바일 캐릭터 예산을 다룬 공식 기술 자료는 찾지 못했습니다. ZZZ 머리카락 처리는 인터뷰의 한 문단이 전부이고 구현 세부는 공개되지 않았습니다. HoYo 캐릭터 애니메이션을 역분석한 커뮤니티 자료도 이 커리큘럼의 조사 범위에서는 찾지 못했습니다.
