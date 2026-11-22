---
layout: post
title: "HoYo-Style 3D M9: 스타일라이즈드 식생"
date: 2026-11-21 00:10:00
categories: [Technology, 3D-Graphics]
series: HoYo-Style-3D-Overview
tags: [3d-graphics, blender, threejs, hoyoverse, foliage, instancing, shader, performance]
published: true
excerpt: "원신 풀은 데이터에 색 하나만 담고 아티스트가 색조를 입히며, 나무에는 최소 조도를 둔다는 보도를 출발점으로 삼습니다. Blender에서 노멀을 옮겨 한 덩어리로 셰이딩되는 덤불과 나무, Poisson Disk 흩뿌리기를 만들고, three.js에서 타일로 나눈 InstancedMesh 풀과 빌보드 카드 나무를 띄운 뒤 1만·5만 포기에서 프레임 시간을 잽니다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="M9 스타일라이즈드 식생의 대표 그림. 바람에 한쪽으로 눕는 풀밭 한가운데 둥근 덤불 하나와 뭉게뭉게한 나무 두 그루가 서 있다. 오른쪽 위의 해를 받아 덤불과 나무는 공처럼 위쪽 밝은 면과 아래쪽 그림자 면으로 깔끔하게 나뉘고, 그림자 면도 검지 않은 어두운 초록이다. 풀은 포기마다 초록, 짙은 초록, 누른 초록으로 색조가 조금씩 다르다. 오른쪽 풀밭 위에는 풀밭을 격자 타일로 나눈 윤곽선이 옅게 겹쳐 있다." viewBox="0 0 320 244" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>M9 스타일라이즈드 식생 — 덩어리로 칠한 덤불과 나무, 바람에 눕는 풀밭, 타일 격자</title>
  <defs>
    <clipPath id="m9-hdr-t1"><circle cx="70" cy="104" r="24"/><circle cx="50" cy="118" r="17"/><circle cx="92" cy="116" r="18"/><circle cx="72" cy="84" r="17"/></clipPath>
    <clipPath id="m9-hdr-t2"><circle cx="252" cy="100" r="26"/><circle cx="230" cy="114" r="18"/><circle cx="274" cy="114" r="19"/><circle cx="254" cy="78" r="18"/></clipPath>
    <clipPath id="m9-hdr-bush"><circle cx="160" cy="154" r="19"/><circle cx="143" cy="164" r="13"/><circle cx="177" cy="164" r="13"/></clipPath>
    <clipPath id="m9-hdr-scene"><rect x="12" y="52" width="296" height="180" rx="4"/></clipPath>
    <marker id="m9-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--text-light)"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">M9 · 스타일라이즈드 식생</text>
  <text x="160" y="40" text-anchor="middle" font-size="11" fill="var(--text-light)">덩어리로 칠한 덤불·나무, 타일로 나눈 풀밭</text>
  <rect x="12" y="52" width="296" height="180" rx="4" fill="var(--bg-light)"/>
  <g clip-path="url(#m9-hdr-scene)">
    <circle cx="296" cy="68" r="8" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="2"/>
    <g fill="none" stroke="var(--text-light)" stroke-width="1.4" stroke-linecap="round">
      <path d="M120,80 Q134,74 148,80 T176,80" marker-end="url(#m9-hdr-arrow)"/>
      <path d="M136,100 Q150,94 164,100 T192,100" marker-end="url(#m9-hdr-arrow)"/>
    </g>
    <rect x="12" y="168" width="296" height="64" fill="currentColor" fill-opacity="0.1"/>
    <line x1="12" y1="168" x2="308" y2="168" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.5"/>
    <path d="M12,176 Q13,171 17,168 M16,176 Q17,171 22,168 M60,176 Q61,169 64,165 M64,176 Q65,169 70,165 M203,179 Q204,172 207,169 M207,179 Q208,172 213,169 M253,179 Q254,172 257,169 M257,179 Q258,172 263,169 M272,176 Q273,170 277,168 M276,176 Q277,170 282,168 M288,178 Q288,172 292,170 M292,178 Q292,172 297,170 M300,178 Q301,171 304,168 M304,178 Q305,171 310,168 M68,189 Q68,183 72,181 M72,189 Q72,183 78,181 M84,192 Q85,186 88,184 M88,192 Q89,186 94,184 M131,188 Q132,182 135,180 M135,188 Q136,182 141,180 M150,189 Q151,182 154,179 M154,189 Q155,182 160,179 M163,192 Q164,185 168,182 M167,192 Q168,185 173,182 M195,190 Q196,183 200,181 M199,190 Q200,183 205,181 M226,189 Q227,183 230,181 M230,189 Q231,183 236,181 M243,191 Q244,186 248,184 M247,191 Q248,186 253,184 M293,188 Q293,181 297,177 M297,188 Q297,181 303,177 M16,204 Q17,197 21,194 M20,204 Q21,197 26,194 M47,203 Q47,195 51,192 M51,203 Q51,195 57,192 M97,203 Q97,197 101,195 M101,203 Q101,197 107,195 M190,202 Q190,197 194,195 M194,202 Q194,197 200,195 M23,213 Q24,205 27,202 M27,213 Q28,205 33,202 M37,215 Q37,208 41,204 M41,215 Q41,208 46,204 M101,212 Q101,205 105,202 M105,212 Q105,205 111,202 M134,214 Q135,207 138,203 M138,214 Q139,207 144,203 M149,216 Q149,208 153,205 M153,216 Q153,208 159,205 M167,214 Q167,209 171,206 M171,214 Q171,209 177,206 M230,212 Q230,205 234,201 M234,212 Q234,205 240,201 M243,215 Q244,208 247,206 M247,215 Q248,208 253,206 M16,228 Q16,221 20,218 M20,228 Q20,221 25,218 M45,228 Q45,221 49,218 M49,228 Q49,221 55,218 M64,227 Q65,221 69,218 M68,227 Q69,221 74,218 M109,224 Q110,217 114,214 M113,224 Q114,217 119,214 M127,226 Q128,219 131,215 M131,226 Q132,219 137,215 M143,225 Q143,217 147,213 M147,225 Q147,217 153,213 M172,225 Q172,217 176,214 M176,225 Q176,217 181,214 M192,227 Q193,221 197,219 M196,227 Q197,221 202,219 M205,228 Q205,220 209,217 M209,228 Q209,220 215,217 M238,225 Q239,219 242,217 M242,225 Q243,219 248,217 M253,224 Q253,217 257,213 M257,224 Q257,217 263,213" fill="none" stroke="var(--orc-green)" stroke-width="1.4" stroke-linecap="round"/>
    <path d="M48,177 Q48,171 52,168 M52,177 Q52,171 57,168 M80,179 Q80,173 84,171 M84,179 Q84,173 90,171 M93,179 Q93,171 97,168 M97,179 Q97,171 103,168 M112,176 Q113,169 116,166 M116,176 Q117,169 122,166 M126,177 Q127,171 130,169 M130,177 Q131,171 136,169 M145,179 Q145,173 149,171 M149,179 Q149,173 154,171 M174,178 Q175,171 178,169 M178,178 Q179,171 184,169 M188,177 Q188,172 192,170 M192,177 Q192,172 198,170 M237,177 Q238,171 242,168 M241,177 Q242,171 247,168 M23,192 Q24,184 28,181 M27,192 Q28,184 33,181 M52,192 Q53,184 57,181 M56,192 Q57,184 62,181 M98,189 Q99,182 102,180 M102,189 Q103,182 108,180 M279,191 Q280,183 284,180 M283,191 Q284,183 289,180 M32,203 Q32,196 36,193 M36,203 Q36,196 42,193 M111,202 Q111,195 115,191 M115,202 Q115,195 121,191 M144,200 Q145,193 148,190 M148,200 Q149,193 154,190 M220,201 Q220,195 224,192 M224,201 Q224,195 230,192 M254,202 Q255,195 258,193 M258,202 Q259,195 264,193 M302,203 Q302,198 306,196 M306,203 Q306,198 311,196 M51,213 Q52,206 55,204 M55,213 Q56,206 61,204 M69,216 Q70,210 73,208 M73,216 Q74,210 79,208 M84,214 Q84,207 88,204 M88,214 Q88,207 94,204 M183,213 Q183,208 187,206 M187,213 Q187,208 192,206 M194,213 Q195,207 199,204 M198,213 Q199,207 204,204 M215,213 Q216,207 220,205 M219,213 Q220,207 225,205 M294,214 Q294,206 298,203 M298,214 Q298,206 303,203 M31,227 Q32,220 35,216 M35,227 Q36,220 41,216 M93,226 Q94,220 98,217 M97,226 Q98,220 103,217 M161,228 Q161,222 165,219 M165,228 Q165,222 171,219 M269,228 Q269,220 273,217 M273,228 Q273,220 279,217 M302,227 Q303,220 307,217 M306,227 Q307,220 312,217" fill="none" stroke="var(--orc-green-deep)" stroke-width="1.4" stroke-linecap="round"/>
    <path d="M27,178 Q28,170 32,167 M31,178 Q32,170 37,167 M160,178 Q161,171 165,167 M164,178 Q165,171 170,167 M222,177 Q222,172 226,169 M226,177 Q226,172 232,169 M34,189 Q35,182 38,179 M38,189 Q39,182 44,179 M116,188 Q116,182 120,179 M120,188 Q120,182 126,179 M183,190 Q183,183 187,180 M187,190 Q187,183 192,180 M211,192 Q212,185 216,182 M215,192 Q216,185 221,182 M264,190 Q264,184 268,181 M268,190 Q268,184 273,181 M65,200 Q65,193 69,189 M69,200 Q69,193 75,189 M79,200 Q80,194 83,192 M83,200 Q84,194 89,192 M124,200 Q125,195 129,193 M128,200 Q129,195 134,193 M160,202 Q161,196 164,194 M164,202 Q165,196 170,194 M175,201 Q176,194 179,191 M179,201 Q180,194 185,191 M207,202 Q207,195 211,192 M211,202 Q211,195 216,192 M235,203 Q236,198 239,196 M239,203 Q240,198 245,196 M268,202 Q269,196 273,194 M272,202 Q273,196 278,194 M284,202 Q284,196 288,193 M288,202 Q288,196 293,193 M116,215 Q117,208 120,205 M120,215 Q121,208 126,205 M258,212 Q259,205 262,201 M262,212 Q263,205 268,201 M279,215 Q279,209 283,207 M283,215 Q283,209 289,207 M77,227 Q77,219 81,216 M81,227 Q81,219 87,216 M223,226 Q224,220 227,218 M227,226 Q228,220 233,218 M287,228 Q287,221 291,218 M291,228 Q291,221 297,218" fill="none" stroke="var(--gold)" stroke-width="1.4" stroke-linecap="round" stroke-opacity="0.85"/>
    <rect x="65" y="118" width="10" height="54" fill="currentColor" fill-opacity="0.55" stroke="currentColor" stroke-width="1.2"/>
    <g fill="none" stroke="currentColor" stroke-width="3"><circle cx="70" cy="104" r="24"/><circle cx="50" cy="118" r="17"/><circle cx="92" cy="116" r="18"/><circle cx="72" cy="84" r="17"/></g>
    <g fill="var(--orc-green)"><circle cx="70" cy="104" r="24"/><circle cx="50" cy="118" r="17"/><circle cx="92" cy="116" r="18"/><circle cx="72" cy="84" r="17"/></g>
    <g fill="var(--chrome-bg)" opacity="0.42"><circle cx="70" cy="104" r="24"/><circle cx="50" cy="118" r="17"/><circle cx="92" cy="116" r="18"/><circle cx="72" cy="84" r="17"/></g>
    <circle cx="84" cy="88" r="34" fill="var(--orc-green)" clip-path="url(#m9-hdr-t1)"/>
    <rect x="247" y="118" width="10" height="54" fill="currentColor" fill-opacity="0.55" stroke="currentColor" stroke-width="1.2"/>
    <g fill="none" stroke="currentColor" stroke-width="3"><circle cx="252" cy="100" r="26"/><circle cx="230" cy="114" r="18"/><circle cx="274" cy="114" r="19"/><circle cx="254" cy="78" r="18"/></g>
    <g fill="var(--orc-green)"><circle cx="252" cy="100" r="26"/><circle cx="230" cy="114" r="18"/><circle cx="274" cy="114" r="19"/><circle cx="254" cy="78" r="18"/></g>
    <g fill="var(--chrome-bg)" opacity="0.42"><circle cx="252" cy="100" r="26"/><circle cx="230" cy="114" r="18"/><circle cx="274" cy="114" r="19"/><circle cx="254" cy="78" r="18"/></g>
    <circle cx="266" cy="84" r="36" fill="var(--orc-green)" clip-path="url(#m9-hdr-t2)"/>
    <g fill="none" stroke="currentColor" stroke-width="3"><circle cx="160" cy="154" r="19"/><circle cx="143" cy="164" r="13"/><circle cx="177" cy="164" r="13"/></g>
    <g fill="var(--orc-green)"><circle cx="160" cy="154" r="19"/><circle cx="143" cy="164" r="13"/><circle cx="177" cy="164" r="13"/></g>
    <g fill="var(--chrome-bg)" opacity="0.42"><circle cx="160" cy="154" r="19"/><circle cx="143" cy="164" r="13"/><circle cx="177" cy="164" r="13"/></g>
    <circle cx="170" cy="145" r="24" fill="var(--orc-green)" clip-path="url(#m9-hdr-bush)"/>
    <g fill="none" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.55" stroke-dasharray="3 3">
      <rect x="188" y="174" width="120" height="58"/>
      <line x1="218" y1="174" x2="218" y2="232"/><line x1="248" y1="174" x2="248" y2="232"/><line x1="278" y1="174" x2="278" y2="232"/>
      <line x1="188" y1="193" x2="308" y2="193"/><line x1="188" y1="212" x2="308" y2="212"/>
    </g>
  </g>
  <rect x="12" y="52" width="296" height="180" rx="4" fill="none" stroke="currentColor" stroke-width="1.2" stroke-opacity="0.6"/>
  <text x="302" y="164" text-anchor="end" font-size="11" font-weight="700" fill="currentColor">타일</text>
</svg>
<figcaption>바람에 눕는 풀밭 위의 덤불과 나무. 덩어리마다 밝은 면과 그림자 면이 공처럼 나뉘고, 풀은 포기마다 색조가 다르며, 오른쪽에는 풀밭을 나눈 타일 윤곽이 겹쳐 있다.</figcaption>
</figure>

> **HoYo-Style-3D-Overview** · [커리큘럼](/2026/11/21/hoyo-style-3d-overview-curriculum.html) · 이전: [M8 지형과 풍경](/2026/11/21/hoyo-style-m8-terrain-landscape.html) · 다음: [M10 스타일라이즈드 소품과 건축](/2026/11/21/hoyo-style-m10-props-architecture.html)

## 이 모듈에서 할 일

풀과 나무는 월드에서 가장 수가 많은 물건입니다. 그래서 **룩과 비용이 같은 곳에서** 걸립니다. 잎 하나하나를 사실적으로 칠하면 화면이 지저분해지고, 풀 한 포기마다 그리기 호출을 쓰면 휴대폰이 멈춥니다.

M9는 월드 트랙(M7~M12)의 세 번째 모듈입니다. M8에서 만든 땅 위에 덤불·나무·풀·꽃을 올립니다. 기준은 캐릭터입니다. M5 기본 단계와 같은 3단 gradientMap([80, 170, 255])으로 식생을 칠하고, 캐릭터 옆에 세웠을 때 따로 놀지 않는지 봅니다. 비용 쪽은 인스턴싱과 타일 분할로 시작하고, 풀 수를 바꿔 가며 프레임 시간을 기록합니다. 식생 LOD와 압축은 M12에서 이어서 다룹니다.

## 학습 목표

1. 원신 식생에 대해 공식적으로 알려진 것(풀의 단일 색과 색조, 무작위 밀도, 나무의 최소 조도)과 알려지지 않은 것을 구분해 말한다.
2. 잎 카드로 만든 덤불에 Data Transfer 모디파이어로 구 형태의 노멀을 옮기고, 나무 수관에는 Normal Edit 모디파이어의 Radial 모드를 써서 **한 덩어리로** 셰이딩되게 한다.
3. Diffuse BSDF → Shader to RGB → Color Ramp로 식생 툰 재질을 만들고, 그림자 단계의 밝기를 최소 조도로 쓴다.
4. Geometry Nodes의 Poisson Disk 흩뿌리기를 Blender Python으로 만들고, 칠한 밀도 속성으로 풀과 꽃이 날 곳을 정한다.
5. 식생을 캐릭터 옆에 세워 램프 그림자 단계를 맞춘다.
6. three.js에서 풀을 타일로 나눈 `InstancedMesh`로 그리고, 정점 셰이더 바람과 `setColorAt` 포기별 색조를 넣는다.
7. 정점 셰이더에서 카드를 카메라 쪽으로 펴는 빌보드 나무를 만든다.
8. 풀 1만·5만 포기에서 그리기 호출·삼각형 수·프레임 시간을 같은 양식으로 기록한다.

## 개념: 공식 자료는 보도 하나뿐이다

원신 식생에 대한 공식 정보는 얇습니다. GDC 2021 발표([공식] [초록](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an))를 전한 [공식·보도] [패미통 리포트](https://www.famitsu.com/news/202107/23228135.html)에 두 덩어리가 있습니다.

- **풀.** 풀 모델은 밀도가 무작위이고, 여러 풀 모델 세트를 그룹으로 나눠 씁니다. 각 풀 모델은 데이터상 색이 하나뿐이고, 가벼운 모델이지만 아티스트가 색조를 자유롭게 조정할 수 있습니다.
- **나무.** 나무에는 사실적인 나무와 다른 셰이딩 트릭을 많이 써서 주변 환경에 녹아들게 합니다. 정반사(specular)를 조정해 잎 사이 그늘을 애니메이션풍에 가깝게 만들고, 나무 음영에 대한 빛의 세기에 **최솟값**을 둡니다. 그래서 나무가 지나치게 검고 어두워지지 않습니다.

이것이 전부입니다. 원신 풀이나 나무 셰이더의 구조를 설명한 공식 자료는 찾지 못했고, 커뮤니티 역분석도 찾지 못했습니다. 찾은 커뮤니티 자료는 모두 "원신풍"을 노린 제3자의 기법입니다. 그래서 이 모듈은 위 두 덩어리를 원칙으로 삼고, 구현은 커뮤니티와 도구 문서에서 가져옵니다. 이 커리큘럼이 내린 번역은 이렇습니다.

| 공식·보도의 원칙 | 이 모듈의 구현 (이 커리큘럼의 해석) |
| --- | --- |
| 풀은 색 하나, 아티스트가 색조를 입힌다 | 풀 재질은 흰색 하나, 포기마다 `setColorAt`으로 기본색 하나를 조금씩 흔든 색조를 넣는다 |
| 밀도는 무작위, 여러 모델 세트를 그룹으로 쓴다 | Poisson Disk 흩뿌리기에 칠한 밀도 속성을 곱하고, 풀 덩어리와 꽃 카드를 다른 세트로 둔다 |
| 나무 음영에 빛의 최솟값을 둔다 | 램프의 그림자 단계를 검정이 아닌 밝기로 두고, three.js에서는 `max(빛, 기본색 × uMinLight)`로 바닥을 깐다 |

## 개념: 덤불과 나무는 한 덩어리로 셰이딩한다

잎 카드를 흩뿌려 덤불을 만들면 카드마다 노멀 방향이 제멋대로입니다. 툰 램프는 노멀과 빛의 각도로 밝은 면과 그림자 면을 끊기 때문에, 카드마다 밝고 어두운 조각이 섞여 잡음처럼 보입니다. 애니메이션 배경의 덤불은 공 하나처럼 위는 밝고 아래는 어둡게 칠합니다. 그 그림을 만들려면 카드의 노멀을 **덩어리 전체의 노멀**로 바꿔야 합니다.

- [커뮤니티] [Anime Foliage Pipeline](https://trungduyng.substack.com/p/tutorial-blender-anime-foliage-pipeline)은 카메라를 향하는 잎 카드를 덤불 모양으로 흩뿌리고, Data Transfer 모디파이어로 원래 형태의 부드러운 노멀을 옮겨 덤불이 한 부피로 셰이딩되게 합니다. 셰이딩은 Diffuse BSDF → Shader to RGB → Color Ramp에 붓 터치 알파 텍스처입니다.
- [커뮤니티] 같은 저자의 [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender)은 풀 덩어리에도 매끄러운 대리 형태의 노멀을 Face Corner Data의 Custom Normals로 옮깁니다.
- [비HoYo 공식] [Data Transfer 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html) 문서는 Face Corner Data에서 Custom Normals를 옮길 수 있다고 설명합니다. 대리 형태가 없을 때는 [Normal Edit 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/normals/normal_edit.html)의 Radial 모드가 노멀을 (원점, 정점 좌표) 방향에 맞춥니다. 애드온 없이 구형 노멀을 얻는 방법입니다.

three.js 쪽의 같은 생각은 [커뮤니티] Michael Dougall의 [Creating fluffy trees with Three.js](https://douges.dev/blog/threejs-trees-1)에 있습니다. 잎 사각형마다 UV를 [-1, 1]로 바꿔 뷰 공간 오프셋으로 쓰고, 정점 셰이더에서 사각형을 카메라 쪽으로 폅니다. 잎 모양은 알파 테스트로 냅니다. [커뮤니티] 지브리풍 나무를 React Three Fiber로 옮긴 [ghibli-style-shader](https://github.com/craftzdog/ghibli-style-shader)(MIT)는 Lightning Boy Studio의 [Blender 튜토리얼](https://www.youtube.com/watch?v=IGK6eceWyU4)을 바탕으로 합니다.

<figure class="post-figure">
<svg role="img" aria-label="같은 덤불의 노멀 비교 세 단. 출처 표시: 노멀을 옮겨 덩어리로 셰이딩하는 방법은 커뮤니티 기법이고, Data Transfer와 Normal Edit 모디파이어는 Blender 공식 문서다. 1단은 잎 카드 노멀이 제각각인 상태로, 작은 화살표가 사방을 가리키고 카드마다 밝은 조각과 어두운 조각이 얼룩처럼 섞인다. 검증 실행의 내적 평균은 마이너스 0.05다. 2단은 Data Transfer로 구 대리 형태의 노멀을 옮긴 상태로, 화살표가 모두 바깥을 향하고 덤불이 공처럼 위는 밝고 아래는 그림자로 나뉜다. 내적 평균은 1.0이 된다. 3단은 나무 수관에 Normal Edit의 Radial 모드를 건 상태로, 피벗 Empty에서 노멀이 퍼져 나간다. 피벗을 수관 중심보다 아래에 두면 아랫면 노멀도 아래만 보지 않는다. 내적 평균은 0.03에서 1.0이 된다." viewBox="0 0 320 478" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>덤불 노멀 비교 — 제각각인 카드 노멀, 구 대리 형태 전송, 수관 Radial</title>
  <defs>
    <marker id="m9-nrm-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="4" markerHeight="4" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <clipPath id="m9-nrm-cards2"><rect x="62" y="281" width="14" height="9" rx="1.5" transform="rotate(166 69 286)"/><rect x="45" y="278" width="14" height="9" rx="1.5" transform="rotate(113 52 283)"/><rect x="39" y="266" width="14" height="9" rx="1.5" transform="rotate(16 46 270)"/><rect x="75" y="284" width="14" height="9" rx="1.5" transform="rotate(28 82 289)"/><rect x="67" y="251" width="14" height="9" rx="1.5" transform="rotate(34 74 256)"/><rect x="61" y="298" width="14" height="9" rx="1.5" transform="rotate(93 68 303)"/><rect x="62" y="264" width="14" height="9" rx="1.5" transform="rotate(180 69 269)"/><rect x="87" y="290" width="14" height="9" rx="1.5" transform="rotate(57 94 294)"/><rect x="51" y="252" width="14" height="9" rx="1.5" transform="rotate(138 58 256)"/><rect x="87" y="271" width="14" height="9" rx="1.5" transform="rotate(172 94 275)"/><rect x="84" y="258" width="14" height="9" rx="1.5" transform="rotate(101 91 263)"/><rect x="45" y="291" width="14" height="9" rx="1.5" transform="rotate(24 52 296)"/><rect x="80" y="302" width="14" height="9" rx="1.5" transform="rotate(133 87 306)"/></clipPath>
    <clipPath id="m9-nrm-canopy"><circle cx="72" cy="402" r="20"/><circle cx="50" cy="412" r="15"/><circle cx="94" cy="412" r="15"/><circle cx="60" cy="388" r="14"/><circle cx="84" cy="388" r="14"/></clipPath>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">같은 덤불, 노멀 세 가지</text>
  <rect x="12" y="34" width="296" height="22" rx="3" fill="var(--bg-panel)" stroke="var(--gold)" stroke-width="1.8" stroke-dasharray="4 3"/>
  <text x="160" y="49" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">[커뮤니티] 노멀을 옮겨 한 덩어리로 셰이딩</text>
  <rect x="12" y="62" width="296" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="77" text-anchor="middle" font-size="11" fill="currentColor">[비HoYo 공식] Data Transfer · Normal Edit 문서</text>
  <!-- tier 1 -->
  <text x="12" y="106" font-size="12" font-weight="700" fill="currentColor">① 잎 카드 노멀이 제각각</text>
  <g fill="var(--orc-green)" stroke="currentColor" stroke-width="0.8"><rect x="62" y="149" width="14" height="9" rx="1.5" transform="rotate(166 69 154)"/><rect x="75" y="152" width="14" height="9" rx="1.5" transform="rotate(28 82 157)"/><rect x="67" y="119" width="14" height="9" rx="1.5" transform="rotate(34 74 124)"/><rect x="87" y="158" width="14" height="9" rx="1.5" transform="rotate(57 94 162)"/><rect x="51" y="120" width="14" height="9" rx="1.5" transform="rotate(138 58 124)"/><rect x="84" y="126" width="14" height="9" rx="1.5" transform="rotate(101 91 131)"/><rect x="45" y="146" width="14" height="9" rx="1.5" transform="rotate(113 52 151)"/><rect x="39" y="134" width="14" height="9" rx="1.5" transform="rotate(16 46 138)"/><rect x="61" y="166" width="14" height="9" rx="1.5" transform="rotate(93 68 171)"/><rect x="62" y="132" width="14" height="9" rx="1.5" transform="rotate(180 69 137)"/><rect x="87" y="139" width="14" height="9" rx="1.5" transform="rotate(172 94 143)"/><rect x="45" y="159" width="14" height="9" rx="1.5" transform="rotate(24 52 164)"/><rect x="80" y="170" width="14" height="9" rx="1.5" transform="rotate(133 87 174)"/></g>
  <g fill="var(--chrome-bg)" opacity="0.45"><rect x="45" y="146" width="14" height="9" rx="1.5" transform="rotate(113 52 151)"/><rect x="39" y="134" width="14" height="9" rx="1.5" transform="rotate(16 46 138)"/><rect x="61" y="166" width="14" height="9" rx="1.5" transform="rotate(93 68 171)"/><rect x="62" y="132" width="14" height="9" rx="1.5" transform="rotate(180 69 137)"/><rect x="87" y="139" width="14" height="9" rx="1.5" transform="rotate(172 94 143)"/><rect x="45" y="159" width="14" height="9" rx="1.5" transform="rotate(24 52 164)"/><rect x="80" y="170" width="14" height="9" rx="1.5" transform="rotate(133 87 174)"/></g>
  <g stroke="currentColor" stroke-width="1.3" marker-end="url(#m9-nrm-arrow)"><line x1="69" y1="154" x2="72" y2="141"/><line x1="52" y1="151" x2="63" y2="144"/><line x1="46" y1="138" x2="38" y2="149"/><line x1="82" y1="157" x2="77" y2="145"/><line x1="74" y1="124" x2="84" y2="116"/><line x1="68" y1="171" x2="77" y2="161"/><line x1="69" y1="137" x2="58" y2="143"/><line x1="94" y1="162" x2="97" y2="150"/><line x1="58" y1="124" x2="67" y2="114"/><line x1="94" y1="143" x2="83" y2="137"/><line x1="91" y1="131" x2="82" y2="121"/><line x1="52" y1="164" x2="43" y2="173"/><line x1="87" y1="174" x2="76" y2="168"/></g>
  <g font-size="11" fill="currentColor">
    <text x="136" y="136">카드마다 노멀이 제각각</text>
    <text x="136" y="154">밝음·어둠 조각이 얼룩</text>
    <text x="136" y="176" fill="var(--text-light)">내적 평균 −0.05</text>
  </g>
  <line x1="12" y1="204" x2="308" y2="204" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
  <!-- tier 2 -->
  <text x="12" y="228" font-size="12" font-weight="700" fill="currentColor">② Data Transfer · 구 대리 형태</text>
  <circle cx="72" cy="282" r="38" fill="none" stroke="var(--text-light)" stroke-width="1.2" stroke-dasharray="3 3"/>
  <g fill="var(--orc-green)" stroke="currentColor" stroke-width="0.8"><rect x="62" y="281" width="14" height="9" rx="1.5" transform="rotate(166 69 286)"/><rect x="45" y="278" width="14" height="9" rx="1.5" transform="rotate(113 52 283)"/><rect x="39" y="266" width="14" height="9" rx="1.5" transform="rotate(16 46 270)"/><rect x="75" y="284" width="14" height="9" rx="1.5" transform="rotate(28 82 289)"/><rect x="67" y="251" width="14" height="9" rx="1.5" transform="rotate(34 74 256)"/><rect x="61" y="298" width="14" height="9" rx="1.5" transform="rotate(93 68 303)"/><rect x="62" y="264" width="14" height="9" rx="1.5" transform="rotate(180 69 269)"/><rect x="87" y="290" width="14" height="9" rx="1.5" transform="rotate(57 94 294)"/><rect x="51" y="252" width="14" height="9" rx="1.5" transform="rotate(138 58 256)"/><rect x="87" y="271" width="14" height="9" rx="1.5" transform="rotate(172 94 275)"/><rect x="84" y="258" width="14" height="9" rx="1.5" transform="rotate(101 91 263)"/><rect x="45" y="291" width="14" height="9" rx="1.5" transform="rotate(24 52 296)"/><rect x="80" y="302" width="14" height="9" rx="1.5" transform="rotate(133 87 306)"/></g>
  <g fill="var(--chrome-bg)" opacity="0.45"><rect x="62" y="281" width="14" height="9" rx="1.5" transform="rotate(166 69 286)"/><rect x="45" y="278" width="14" height="9" rx="1.5" transform="rotate(113 52 283)"/><rect x="39" y="266" width="14" height="9" rx="1.5" transform="rotate(16 46 270)"/><rect x="75" y="284" width="14" height="9" rx="1.5" transform="rotate(28 82 289)"/><rect x="67" y="251" width="14" height="9" rx="1.5" transform="rotate(34 74 256)"/><rect x="61" y="298" width="14" height="9" rx="1.5" transform="rotate(93 68 303)"/><rect x="62" y="264" width="14" height="9" rx="1.5" transform="rotate(180 69 269)"/><rect x="87" y="290" width="14" height="9" rx="1.5" transform="rotate(57 94 294)"/><rect x="51" y="252" width="14" height="9" rx="1.5" transform="rotate(138 58 256)"/><rect x="87" y="271" width="14" height="9" rx="1.5" transform="rotate(172 94 275)"/><rect x="84" y="258" width="14" height="9" rx="1.5" transform="rotate(101 91 263)"/><rect x="45" y="291" width="14" height="9" rx="1.5" transform="rotate(24 52 296)"/><rect x="80" y="302" width="14" height="9" rx="1.5" transform="rotate(133 87 306)"/></g>
  <circle cx="86" cy="268" r="34" fill="var(--orc-green)" clip-path="url(#m9-nrm-cards2)"/>
  <g stroke="currentColor" stroke-width="1.3" marker-end="url(#m9-nrm-arrow)"><line x1="69" y1="286" x2="61" y2="295"/><line x1="52" y1="283" x2="39" y2="283"/><line x1="46" y1="270" x2="34" y2="265"/><line x1="82" y1="289" x2="92" y2="296"/><line x1="74" y1="256" x2="75" y2="243"/><line x1="68" y1="303" x2="66" y2="315"/><line x1="69" y1="269" x2="67" y2="256"/><line x1="94" y1="294" x2="105" y2="301"/><line x1="58" y1="256" x2="52" y2="245"/><line x1="94" y1="275" x2="107" y2="271"/><line x1="91" y1="263" x2="100" y2="253"/><line x1="52" y1="296" x2="42" y2="303"/><line x1="87" y1="306" x2="94" y2="317"/></g>
  <g font-size="11" fill="currentColor">
    <text x="136" y="262">구 대리 형태의 노멀을 옮김</text>
    <text x="136" y="280">화살표가 모두 바깥으로</text>
    <text x="136" y="298">위는 밝고 아래는 그림자</text>
    <text x="136" y="318" fill="var(--text-light)">내적 평균 → 1.0</text>
  </g>
  <line x1="12" y1="336" x2="308" y2="336" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
  <!-- tier 3 -->
  <text x="12" y="358" font-size="12" font-weight="700" fill="currentColor">③ 나무 수관 · Normal Edit Radial</text>
  <rect x="67" y="424" width="10" height="22" fill="currentColor" fill-opacity="0.55" stroke="currentColor" stroke-width="1"/>
  <g fill="none" stroke="currentColor" stroke-width="3"><circle cx="72" cy="402" r="20"/><circle cx="50" cy="412" r="15"/><circle cx="94" cy="412" r="15"/><circle cx="60" cy="388" r="14"/><circle cx="84" cy="388" r="14"/></g>
  <g fill="var(--orc-green)"><circle cx="72" cy="402" r="20"/><circle cx="50" cy="412" r="15"/><circle cx="94" cy="412" r="15"/><circle cx="60" cy="388" r="14"/><circle cx="84" cy="388" r="14"/></g>
  <g fill="var(--chrome-bg)" opacity="0.45"><circle cx="72" cy="402" r="20"/><circle cx="50" cy="412" r="15"/><circle cx="94" cy="412" r="15"/><circle cx="60" cy="388" r="14"/><circle cx="84" cy="388" r="14"/></g>
  <circle cx="84" cy="386" r="30" fill="var(--orc-green)" clip-path="url(#m9-nrm-canopy)"/>
  <g stroke="currentColor" stroke-width="0.9" stroke-dasharray="2 2" stroke-opacity="0.8"><line x1="72" y1="418" x2="72" y2="380"/><line x1="72" y1="418" x2="95" y2="379"/><line x1="72" y1="418" x2="103" y2="400"/><line x1="72" y1="418" x2="108" y2="418"/><line x1="72" y1="418" x2="78" y2="421"/><line x1="72" y1="418" x2="74" y2="422"/><line x1="72" y1="418" x2="72" y2="422"/><line x1="72" y1="418" x2="70" y2="422"/><line x1="72" y1="418" x2="66" y2="421"/><line x1="72" y1="418" x2="36" y2="418"/><line x1="72" y1="418" x2="41" y2="400"/><line x1="72" y1="418" x2="49" y2="379"/></g>
  <g stroke="currentColor" stroke-width="1.3" marker-end="url(#m9-nrm-arrow)"><line x1="72" y1="380" x2="72" y2="370"/><line x1="95" y1="379" x2="100" y2="369"/><line x1="103" y1="400" x2="113" y2="394"/><line x1="108" y1="418" x2="119" y2="418"/><line x1="78" y1="421" x2="87" y2="427"/><line x1="74" y1="422" x2="80" y2="431"/><line x1="72" y1="422" x2="72" y2="434"/><line x1="70" y1="422" x2="64" y2="431"/><line x1="66" y1="421" x2="57" y2="427"/><line x1="36" y1="418" x2="25" y2="418"/><line x1="41" y1="400" x2="31" y2="394"/><line x1="49" y1="379" x2="44" y2="369"/></g>
  <circle cx="72" cy="400" r="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g stroke="var(--accent-color)" stroke-width="2"><line x1="66" y1="418" x2="78" y2="418"/><line x1="72" y1="412" x2="72" y2="424"/></g>
  <g font-size="11" fill="currentColor">
    <text x="136" y="384">피벗 Empty에서 퍼지는 노멀</text>
    <text x="136" y="402">피벗을 수관 중심보다 아래에</text>
    <text x="136" y="420">→ 아랫면도 아래만 보지 않음</text>
    <text x="136" y="440" fill="var(--text-light)">내적 평균 0.03 → 1.0</text>
  </g>
  <circle cx="18" cy="464" r="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="26" y="468" font-size="11" fill="currentColor">수관 중심</text>
  <g stroke="var(--accent-color)" stroke-width="2"><line x1="86" y1="464" x2="98" y2="464"/><line x1="92" y1="458" x2="92" y2="470"/></g>
  <text x="104" y="468" font-size="11" fill="currentColor">피벗 Empty</text>
  <text x="308" y="468" text-anchor="end" font-size="11" fill="var(--text-light)">내적 평균: 검증 실행 값</text>
</svg>
<figcaption>[커뮤니티] 잎 카드 노멀을 덩어리 형태로 바꾸면 툰 램프가 공처럼 끊긴다. 내적 평균은 노멀이 덩어리 바깥을 향하는 정도로, 이 커리큘럼의 검증 실행 값이다.</figcaption>
</figure>

## 개념: 수만 포기는 인스턴싱과 타일로 그린다

풀 한 포기를 메시 하나로 그리면 포기마다 그리기 호출이 하나씩 생깁니다. [비HoYo 공식] [`InstancedMesh`](https://threejs.org/docs/pages/InstancedMesh.html)는 같은 기하와 재질을 쓰는 많은 물체를 변환만 바꿔 한 번에 그리므로 그리기 호출을 줄입니다. `setColorAt`은 인스턴스마다 색을 줍니다. 원신 풀의 "색 하나, 아티스트 색조"를 웹으로 옮기기에 맞는 도구입니다. [비HoYo 공식] [scatter 예제](https://threejs.org/examples/webgl_instancing_scatter.html)는 표면 위에 인스턴스를 흩뿌리는 기본형입니다.

함정이 하나 있습니다. [비HoYo 공식] [`Object3D.frustumCulled`](https://threejs.org/docs/pages/Object3D.html)에 따라 물체는 경계 볼륨 단위로 화면 밖에서 빠집니다. 풀밭 전체를 `InstancedMesh` 하나로 만들면 경계 구 하나가 풀밭 전체를 덮어서, 풀 한 포기만 보여도 전부를 그립니다. 그래서 풀밭을 **타일**로 나눕니다. 타일 하나가 `InstancedMesh` 하나이고, 화면 밖 타일은 통째로 빠집니다. 타일 수는 그리기 호출과 컬링 효율의 균형입니다. 이 모듈은 8×8 타일로 시작하고, 측정으로 조정합니다.

바람은 정점 셰이더에서 겁니다. 풀잎의 높이 비율을 제곱해 뿌리는 고정하고 끝만 흔들고, 월드 위치에서 위상을 뽑아 이웃 포기가 조금씩 다르게 움직이게 합니다. CPU는 시간 값 하나만 넘깁니다. 이 구성은 웹 풀 렌더링에서 널리 쓰는 방식을 이 커리큘럼이 정리한 것이고, 원신의 바람 구현에 대한 자료는 없습니다.

Blender 쪽 흩뿌리기는 Geometry Nodes입니다. [비HoYo 공식] [Distribute Points on Faces](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/point/distribute_points_on_faces.html)의 Poisson Disk 모드는 점 사이 최소 거리(Distance Min)를 지켜 고르게 흩뿌리고, [Instance on Points](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/instances/instance_on_points.html)가 그 점에 풀 덩어리를 얹습니다. [비HoYo 공식] [glTF 내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)의 GPU Instances 옵션은 인스턴스를 `EXT_mesh_gpu_instancing`으로 내보내고, Geometry Nodes 인스턴스 내보내기는 문서에 실험 기능으로 적혀 있습니다.

<figure class="post-figure">
<svg role="img" aria-label="풀밭을 위에서 본 컬링 비교와 풀잎 바람. 출처 표시: 경계 볼륨 단위로 화면 밖 물체를 빼는 것은 three.js 공식 문서이고, 8×8 타일과 바람 식은 이 커리큘럼의 정리이며 원신의 바람 구현 자료는 없다. A는 풀밭 전체가 InstancedMesh 하나인 경우다. 풀밭 전체를 덮는 큰 경계 구 하나가 오른쪽 카메라 시야 삼각형과 가장자리에서 조금만 겹쳐도 풀밭 전체를 그린다. 그리기 1회, 컬링 불가. B는 같은 풀밭을 8×8 타일로 나눈 경우다. 타일마다 InstancedMesh 하나이고, 시야 삼각형에 걸친 타일만 칠해지며 나머지 타일은 회색으로 빠진다. 그리기 횟수는 보이는 타일 수와 같다. C는 풀잎 하나의 측면도다. 뿌리는 고정되고, 바람 오프셋이 높이 비율의 제곱에 비례해 끝만 휜다. 높이 절반에서는 끝의 4분의 1만 움직인다. 위상은 월드 위치에서 뽑아 이웃 포기마다 조금씩 다르게 움직이고, CPU는 시간 값 하나만 넘긴다." viewBox="0 0 320 652" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>풀밭 컬링 — InstancedMesh 하나 대 8×8 타일, 그리고 높이 비율 제곱으로 휘는 풀잎</title>
  <defs>
    <marker id="m9-tile-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="22" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">풀밭을 위에서 본 컬링</text>
  <rect x="12" y="34" width="296" height="22" rx="3" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <text x="160" y="49" text-anchor="middle" font-size="11" font-weight="700" fill="currentColor">[비HoYo 공식] three.js는 경계 볼륨 단위로 컬링</text>
  <rect x="12" y="62" width="296" height="22" rx="3" fill="var(--bg-sunken)" stroke="currentColor" stroke-width="1.2"/>
  <text x="160" y="77" text-anchor="middle" font-size="11" fill="currentColor">8×8 타일 · 바람 식은 이 커리큘럼의 정리</text>
  <!-- A: one InstancedMesh -->
  <text x="12" y="106" font-size="12" font-weight="700" fill="currentColor">A. 풀밭 전체 = InstancedMesh 하나</text>
  <path d="M300,270 L168,176 L206,112 Z" fill="var(--gold)" fill-opacity="0.18" stroke="var(--gold)" stroke-width="1.6"/>
  <rect x="44" y="140" width="112" height="112" fill="var(--orc-green)" fill-opacity="0.6" stroke="currentColor" stroke-width="1.5"/>
  <circle cx="100" cy="196" r="80" fill="none" stroke="var(--accent-color)" stroke-width="1.8" stroke-dasharray="5 4"/>
  <rect x="292" y="264" width="14" height="11" rx="2" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g font-size="11" font-weight="700" fill="currentColor">
    <text x="304" y="128" text-anchor="end">카메라 시야</text>
    <text x="166" y="262">경계 구</text>
  </g>
  <text x="12" y="298" font-size="12" font-weight="700" fill="var(--accent-color)">그리기 1회 · 컬링 불가 → 전부 그림</text>
  <!-- B: 8x8 tiles -->
  <text x="12" y="326" font-size="12" font-weight="700" fill="currentColor">B. 8×8 타일 = 타일마다 InstancedMesh</text>
  <g fill="currentColor" fill-opacity="0.1" stroke="currentColor" stroke-width="0.8" stroke-opacity="0.5"><rect x="44" y="336" width="14" height="14"/><rect x="58" y="336" width="14" height="14"/><rect x="72" y="336" width="14" height="14"/><rect x="86" y="336" width="14" height="14"/><rect x="100" y="336" width="14" height="14"/><rect x="114" y="336" width="14" height="14"/><rect x="128" y="336" width="14" height="14"/><rect x="142" y="336" width="14" height="14"/><rect x="44" y="350" width="14" height="14"/><rect x="58" y="350" width="14" height="14"/><rect x="72" y="350" width="14" height="14"/><rect x="86" y="350" width="14" height="14"/><rect x="100" y="350" width="14" height="14"/><rect x="114" y="350" width="14" height="14"/><rect x="128" y="350" width="14" height="14"/><rect x="44" y="364" width="14" height="14"/><rect x="58" y="364" width="14" height="14"/><rect x="72" y="364" width="14" height="14"/><rect x="86" y="364" width="14" height="14"/><rect x="100" y="364" width="14" height="14"/><rect x="114" y="364" width="14" height="14"/><rect x="44" y="378" width="14" height="14"/><rect x="58" y="378" width="14" height="14"/><rect x="72" y="378" width="14" height="14"/><rect x="86" y="378" width="14" height="14"/><rect x="100" y="378" width="14" height="14"/><rect x="44" y="392" width="14" height="14"/><rect x="58" y="392" width="14" height="14"/><rect x="72" y="392" width="14" height="14"/><rect x="86" y="392" width="14" height="14"/><rect x="44" y="406" width="14" height="14"/><rect x="58" y="406" width="14" height="14"/><rect x="72" y="406" width="14" height="14"/><rect x="86" y="406" width="14" height="14"/><rect x="44" y="420" width="14" height="14"/><rect x="58" y="420" width="14" height="14"/><rect x="72" y="420" width="14" height="14"/><rect x="44" y="434" width="14" height="14"/><rect x="58" y="434" width="14" height="14"/><rect x="72" y="434" width="14" height="14"/></g>
  <g fill="var(--orc-green)" fill-opacity="0.6" stroke="currentColor" stroke-width="0.8"><rect x="142" y="350" width="14" height="14"/><rect x="128" y="364" width="14" height="14"/><rect x="142" y="364" width="14" height="14"/><rect x="114" y="378" width="14" height="14"/><rect x="128" y="378" width="14" height="14"/><rect x="142" y="378" width="14" height="14"/><rect x="100" y="392" width="14" height="14"/><rect x="114" y="392" width="14" height="14"/><rect x="128" y="392" width="14" height="14"/><rect x="142" y="392" width="14" height="14"/><rect x="100" y="406" width="14" height="14"/><rect x="114" y="406" width="14" height="14"/><rect x="128" y="406" width="14" height="14"/><rect x="142" y="406" width="14" height="14"/><rect x="86" y="420" width="14" height="14"/><rect x="100" y="420" width="14" height="14"/><rect x="114" y="420" width="14" height="14"/><rect x="128" y="420" width="14" height="14"/><rect x="142" y="420" width="14" height="14"/><rect x="86" y="434" width="14" height="14"/><rect x="100" y="434" width="14" height="14"/><rect x="114" y="434" width="14" height="14"/><rect x="128" y="434" width="14" height="14"/><rect x="142" y="434" width="14" height="14"/></g>
  <rect x="44" y="336" width="112" height="112" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <path d="M300,462 L90,434 L150,358 Z" fill="var(--gold)" fill-opacity="0.18" stroke="var(--gold)" stroke-width="1.6"/>
  <rect x="292" y="456" width="14" height="11" rx="2" fill="var(--bg-panel)" stroke="currentColor" stroke-width="1.4"/>
  <g font-size="11" fill="currentColor">
    <rect x="172" y="346" width="12" height="12" fill="var(--orc-green)" fill-opacity="0.6" stroke="currentColor" stroke-width="0.8"/>
    <text x="190" y="356">시야에 걸림 → 그림</text>
    <rect x="172" y="366" width="12" height="12" fill="currentColor" fill-opacity="0.1" stroke="currentColor" stroke-width="0.8"/>
    <text x="190" y="376">밖 → 통째로 빠짐</text>
  </g>
  <text x="12" y="486" font-size="12" font-weight="700" fill="var(--accent-color)">그리기 = 보이는 타일 수</text>
  <line x1="12" y1="498" x2="308" y2="498" stroke="currentColor" stroke-width="1" stroke-opacity="0.4" stroke-dasharray="3 3"/>
  <!-- C: blade side view -->
  <text x="12" y="518" font-size="12" font-weight="700" fill="currentColor">C. 풀잎 하나의 바람 (측면)</text>
  <line x1="16" y1="622" x2="140" y2="622" stroke="currentColor" stroke-width="1.6"/>
  <line x1="50" y1="622" x2="50" y2="542" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3 3" stroke-opacity="0.7"/>
  <polyline points="50.0,622 50.4,614 51.6,606 53.6,598 56.4,590 60.0,582 64.4,574 69.6,566 75.6,558 82.4,550 90.0,542" fill="none" stroke="var(--orc-green)" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
  <path d="M44,628 L50,620 L56,628 Z" fill="currentColor"/>
  <g stroke="currentColor" stroke-width="1" stroke-dasharray="2 2">
    <line x1="50" y1="582" x2="60" y2="582"/>
    <line x1="50" y1="542" x2="90" y2="542"/>
  </g>
  <line x1="104" y1="570" x2="136" y2="570" stroke="currentColor" stroke-width="1.6" marker-end="url(#m9-tile-arrow)"/>
  <g font-size="11" fill="currentColor">
    <text x="68" y="586">¼</text>
    <text x="96" y="546" font-weight="700">끝만 휨</text>
    <text x="104" y="564">바람</text>
    <text x="50" y="642" text-anchor="middle" font-weight="700">뿌리 고정</text>
  </g>
  <g font-size="11" fill="currentColor">
    <text x="154" y="558" font-weight="700">오프셋 ∝ (높이 비율)²</text>
    <text x="154" y="578">뿌리 0 → 고정, 끝 1 → 최대</text>
    <text x="154" y="600">위상 = 월드 위치에서</text>
    <text x="154" y="618">→ 이웃마다 조금씩 다르게</text>
    <text x="154" y="640" fill="var(--text-light)">CPU는 시간 값 하나만</text>
  </g>
</svg>
<figcaption>풀밭 전체를 InstancedMesh 하나로 그리면 경계 구 하나가 시야에 조금만 걸려도 전부 그린다. 타일로 나누면 화면 밖 타일이 통째로 빠진다. 풀잎은 높이 비율의 제곱만큼 휘어 뿌리는 고정되고 끝만 흔들린다.</figcaption>
</figure>

```mermaid
flowchart TD
    subgraph m9BL1["Blender · 덤불과 나무"]
        m9A1["잎 카드"] --> m9A2["노멀 전송 · Radial"]
        m9A2 --> m9A3["툰 램프<br/>그림자 단계 = 최소 조도"]
    end
    subgraph m9BL2["Blender · 풀"]
        m9B1["풀 덩어리"] --> m9B2["밀도 속성 × Poisson Disk"]
        m9B2 --> m9B3["GPU 인스턴스 glTF"]
    end
    subgraph m9TJ["three.js"]
        m9C1["타일 InstancedMesh<br/>정점 바람 + setColorAt 색조"]
        m9C2["빌보드 카드 나무<br/>+ uMinLight"]
    end
    m9A3 -.->|같은 원칙| m9C2
    m9B3 -.->|같은 원칙| m9C1
    m9C1 --> m9D["1만·5만 포기 측정표"]
    m9C2 --> m9D
    m9D --> m9E["M12 LOD·압축"]
```

## 실습 1: Blender로 덤불·나무·풀 흩뿌리기

1. 아래 스크립트를 `m9_foliage.py`로 저장하고 빈 파일에서 배경 모드로 실행합니다(`blender --factory-startup -b --python m9_foliage.py -- ./out`). Blender 4.2 이상이 대상입니다. 이 커리큘럼은 Blender 5.3에서 검증했습니다.
2. 첫 부분은 잎 알파 텍스처와 식생 툰 재질입니다. 알파는 원 몇 개로 만든 자리 표시용이므로, 실제 작업에서는 직접 그린 붓 터치 잎 텍스처로 바꿉니다. 재질은 Diffuse BSDF의 결과를 Shader to RGB로 색으로 바꾸고, 2단 Constant Color Ramp로 끊은 뒤 Emission으로 내보냅니다. 램프의 첫 색(그림자 단계)을 검정이 아닌 어두운 초록으로 두는 것이 Blender에서의 **최소 조도**입니다. Shader to RGB는 EEVEE에서만 동작합니다.

```python
import bpy
import json
import math
import os
import random
import sys
from mathutils import Euler, Vector

argv = sys.argv[sys.argv.index("--") + 1:] if "--" in sys.argv else []
OUT_DIR = argv[0] if argv else bpy.path.abspath("//")
rng = random.Random(7)


def leaf_alpha_image(size=64):
    img = bpy.data.images.new("LeafAlpha", size, size, alpha=True)
    blobs = [(0.5, 0.45, 0.30), (0.32, 0.58, 0.20), (0.68, 0.60, 0.20), (0.5, 0.72, 0.18)]
    px = []
    for y in range(size):
        for x in range(size):
            u, v = (x + 0.5) / size, (y + 0.5) / size
            px += [1.0, 1.0, 1.0, float(any((u - cx) ** 2 + (v - cy) ** 2 < r * r for cx, cy, r in blobs))]
    img.pixels.foreach_set(px)
    img.pack()
    return img


def toon_foliage_material(name, shadow_rgb, lit_rgb, alpha_img):
    mat = bpy.data.materials.new(name)
    if mat.node_tree is None:
        mat.use_nodes = True
    if hasattr(mat, "surface_render_method"):
        mat.surface_render_method = "DITHERED"
    nt = mat.node_tree
    nt.nodes.clear()
    new = nt.nodes.new
    diffuse, to_rgb, ramp = new("ShaderNodeBsdfDiffuse"), new("ShaderNodeShaderToRGB"), new("ShaderNodeValToRGB")
    emission, tex = new("ShaderNodeEmission"), new("ShaderNodeTexImage")
    transparent, mix, out = new("ShaderNodeBsdfTransparent"), new("ShaderNodeMixShader"), new("ShaderNodeOutputMaterial")
    ramp.color_ramp.interpolation = "CONSTANT"
    ramp.color_ramp.elements[0].color = (*shadow_rgb, 1.0)
    ramp.color_ramp.elements[1].position = 0.35
    ramp.color_ramp.elements[1].color = (*lit_rgb, 1.0)
    tex.image = alpha_img
    links = nt.links
    links.new(diffuse.outputs[0], to_rgb.inputs[0])
    links.new(to_rgb.outputs["Color"], ramp.inputs["Fac"])
    links.new(ramp.outputs["Color"], emission.inputs["Color"])
    links.new(tex.outputs["Alpha"], mix.inputs[0])
    links.new(transparent.outputs[0], mix.inputs[1])
    links.new(emission.outputs[0], mix.inputs[2])
    links.new(mix.outputs[0], out.inputs["Surface"])
    return mat
```

{: start="3"}
3. 둘째 부분은 잎 카드, 덤불, 나무입니다. `card_object`는 점마다 무작위로 돌린 사각형 하나를 만들고, 카드마다 UV 전체(0~1)를 줍니다. 덤불은 구 대리 형태(`Bush_NormalProxy`, 렌더에서 숨김)의 노멀을 Data Transfer로 옮기고, 나무 수관은 피벗 Empty를 향한 Normal Edit Radial을 씁니다. `mean_radial_dot`은 모든 면 모서리 노멀과 "중심에서 정점으로 가는 방향"의 내적 평균입니다. 1에 가까우면 노멀이 덩어리 바깥을 향한다는 뜻입니다.

```python
def sphere_points(n, radius, center, jitter):
    pts = []
    for i in range(n):
        z = 1 - 2 * (i + 0.5) / n
        a = i * math.pi * (3 - math.sqrt(5))
        d = Vector((math.sqrt(1 - z * z) * math.cos(a), math.sqrt(1 - z * z) * math.sin(a), z))
        pts.append(center + d * radius * rng.uniform(1 - jitter, 1.0))
    return pts


def card_object(name, centers, size, mat):
    verts, faces = [], []
    for c in centers:
        rot = Euler([rng.uniform(0, math.tau) for _ in range(3)])
        for dx, dy in ((-1, -1), (1, -1), (1, 1), (-1, 1)):
            off = Vector((dx * size, dy * size, 0.0))
            off.rotate(rot)
            verts.append(c + off)
        faces.append(tuple(range(len(verts) - 4, len(verts))))
    mesh = bpy.data.meshes.new(name)
    mesh.from_pydata(verts, [], faces)
    uv = mesh.uv_layers.new(name="UVMap")
    for i, loop_uv in enumerate(uv.data):
        loop_uv.uv = ((0, 0), (1, 0), (1, 1), (0, 1))[i % 4]
    mesh.shade_smooth()
    mesh.materials.append(mat)
    obj = bpy.data.objects.new(name, mesh)
    bpy.context.scene.collection.objects.link(obj)
    return obj


def mean_radial_dot(obj, center):
    ev = obj.evaluated_get(bpy.context.evaluated_depsgraph_get())
    mesh = ev.to_mesh()
    dots = [n.vector.dot((mesh.vertices[l.vertex_index].co - center).normalized())
            for l, n in zip(mesh.loops, mesh.corner_normals)]
    ev.to_mesh_clear()
    return round(sum(dots) / len(dots), 3)


def build_bush(mat):
    center = Vector((0.0, 0.0, 0.6))
    bpy.ops.mesh.primitive_ico_sphere_add(subdivisions=3, radius=0.7, location=center)
    proxy = bpy.context.active_object
    proxy.name, proxy.hide_render, proxy.display_type = "Bush_NormalProxy", True, "WIRE"
    bpy.ops.object.shade_smooth()
    bush = card_object("Bush", sphere_points(120, 0.62, center, 0.25), 0.2, mat)
    before = mean_radial_dot(bush, center)
    mod = bush.modifiers.new("NormalsFromProxy", "DATA_TRANSFER")
    mod.object = proxy
    mod.use_loop_data = True
    mod.data_types_loops = {"CUSTOM_NORMAL"}
    mod.loop_mapping = "POLYINTERP_NEAREST"
    return bush, before, mean_radial_dot(bush, center)


def build_tree(mat):
    bpy.ops.mesh.primitive_cone_add(vertices=8, radius1=0.18, radius2=0.08, depth=2.2, location=(3.0, 0.0, 1.1))
    bpy.context.active_object.name = "Tree_Trunk"
    clusters = [(3.0, 0.0, 2.6), (2.6, 0.3, 2.2), (3.4, -0.2, 2.3), (3.0, 0.2, 3.0)]
    pts = [p for c in clusters for p in sphere_points(70, 0.55, Vector(c), 0.3)]
    canopy = card_object("Tree_Canopy", pts, 0.25, mat)
    pivot = bpy.data.objects.new("Tree_NormalPivot", None)
    pivot.location = (3.0, 0.0, 2.2)
    bpy.context.scene.collection.objects.link(pivot)
    before = mean_radial_dot(canopy, pivot.location)
    mod = canopy.modifiers.new("RadialNormals", "NORMAL_EDIT")
    mod.mode = "RADIAL"
    mod.target = pivot
    return canopy, before, mean_radial_dot(canopy, pivot.location)
```

{: start="4"}
4. 셋째 부분은 풀 덩어리와 Poisson Disk 흩뿌리기입니다. 노드 그룹을 코드로 만들고, 노드 소켓은 이름과 종류로 찾습니다. Random Value 노드는 자료형에 따라 같은 이름의 소켓을 여러 개 가지므로 이름만으로 찾으면 엉뚱한 소켓을 잡습니다. 바닥의 `grass_density` 속성이 Density Factor로 들어가 풀이 날 곳을 정합니다. M8 지형의 풀 마스크와 같은 역할입니다. 손으로 칠하려면 스크립트가 만든 속성 대신 같은 이름의 vertex group을 만들어 Weight Paint로 칠합니다. Named Attribute 노드는 vertex group도 이름으로 읽습니다.

```python
def build_grass_clump(mat):
    verts, faces = [], []
    for k in range(5):
        a = k * math.pi / 5 + rng.uniform(-0.2, 0.2)
        d, h = Vector((math.cos(a), math.sin(a), 0.0)), rng.uniform(0.35, 0.55)
        verts += [-d * 0.05, d * 0.05, d * 0.02 + Vector((0, 0, h * 0.6)), Vector((0, 0, h))]
        faces.append(tuple(range(len(verts) - 4, len(verts))))
    mesh = bpy.data.meshes.new("GrassClump")
    mesh.from_pydata([tuple(v) for v in verts], [], faces)
    mesh.materials.append(mat)
    clump = bpy.data.objects.new("GrassClump", mesh)
    bpy.context.scene.collection.objects.link(clump)
    clump.location = (-3.0, 0.0, 0.0)
    return clump


def socket(sockets, name, kind):
    return next(s for s in sockets if s.name == name and s.type == kind)


def build_scatter_group(instance_obj):
    ng = bpy.data.node_groups.new("PoissonScatter", "GeometryNodeTree")
    ng.interface.new_socket("Geometry", in_out="INPUT", socket_type="NodeSocketGeometry")
    ng.interface.new_socket("Geometry", in_out="OUTPUT", socket_type="NodeSocketGeometry")
    new, link = ng.nodes.new, ng.links.new
    gin, gout = new("NodeGroupInput"), new("NodeGroupOutput")
    dist = new("GeometryNodeDistributePointsOnFaces")
    dist.distribute_method = "POISSON"
    dist.inputs["Distance Min"].default_value = 0.3
    dist.inputs["Density Max"].default_value = 12.0
    density = new("GeometryNodeInputNamedAttribute")
    density.data_type = "FLOAT"
    density.inputs["Name"].default_value = "grass_density"
    info = new("GeometryNodeObjectInfo")
    info.inputs["Object"].default_value = instance_obj
    inst = new("GeometryNodeInstanceOnPoints")
    yaw = new("FunctionNodeRandomValue")
    yaw.data_type = "FLOAT_VECTOR"
    socket(yaw.inputs, "Max", "VECTOR").default_value = (0.0, 0.0, math.tau)
    scale = new("FunctionNodeRandomValue")
    socket(scale.inputs, "Min", "VALUE").default_value = 0.7
    socket(scale.inputs, "Max", "VALUE").default_value = 1.3
    join = new("GeometryNodeJoinGeometry")
    link(gin.outputs[0], dist.inputs["Mesh"])
    link(density.outputs["Attribute"], dist.inputs["Density Factor"])
    link(dist.outputs["Points"], inst.inputs["Points"])
    link(info.outputs["Geometry"], inst.inputs["Instance"])
    link(socket(yaw.outputs, "Value", "VECTOR"), inst.inputs["Rotation"])
    link(socket(scale.outputs, "Value", "VALUE"), inst.inputs["Scale"])
    link(gin.outputs[0], join.inputs[0])
    link(inst.outputs["Instances"], join.inputs[0])
    link(join.outputs[0], gout.inputs[0])
    return ng


def build_meadow(clump):
    bpy.ops.mesh.primitive_grid_add(x_subdivisions=40, y_subdivisions=40, size=12.0, location=(0.0, -8.0, 0.0))
    ground = bpy.context.active_object
    ground.name = "Meadow"
    attr = ground.data.attributes.new("grass_density", "FLOAT", "POINT")
    for v in ground.data.vertices:
        attr.data[v.index].value = max(0.0, min(1.0, (6.0 - Vector((v.co.x, v.co.y)).length) / 3.0))
    ground.modifiers.new("Scatter", "NODES").node_group = build_scatter_group(clump)
    dg = bpy.context.evaluated_depsgraph_get()
    return ground, sum(1 for d in dg.object_instances if d.is_instance and d.parent and d.parent.original == ground)
```

{: start="5"}
5. 마지막 부분은 저장, GPU 인스턴싱 glTF 내보내기, 검증 값 출력입니다.

```python
def main():
    for o in list(bpy.data.objects):
        bpy.data.objects.remove(o, do_unlink=True)
    alpha = leaf_alpha_image()
    leaf = toon_foliage_material("M_Leaf", (0.16, 0.30, 0.14), (0.42, 0.66, 0.28), alpha)
    grass = toon_foliage_material("M_Grass", (0.20, 0.36, 0.16), (0.46, 0.70, 0.30), alpha)
    _, bush_before, bush_after = build_bush(leaf)
    _, tree_before, tree_after = build_tree(leaf)
    meadow, n_instances = build_meadow(build_grass_clump(grass))

    os.makedirs(OUT_DIR, exist_ok=True)
    bpy.ops.wm.save_as_mainfile(filepath=os.path.join(OUT_DIR, "m9_foliage.blend"))
    for o in bpy.data.objects:
        o.select_set(o == meadow)
    glb = os.path.join(OUT_DIR, "meadow.glb")
    bpy.ops.export_scene.gltf(filepath=glb, export_format="GLB", use_selection=True,
                              export_gpu_instances=True, export_gn_mesh=True)
    with open(glb, "rb") as f:
        gpu_instancing = b"EXT_mesh_gpu_instancing" in f.read()
    print("M9_STATS", json.dumps({
        "bush_radial_dot": [bush_before, bush_after],
        "canopy_radial_dot": [tree_before, tree_after],
        "meadow_instances": n_instances,
        "glb_gpu_instancing": gpu_instancing,
    }))


main()
```

{: start="6"}
6. 출력의 `M9_STATS`를 확인합니다. 이 커리큘럼의 검증 실행에서는 덤불의 노멀 내적 평균이 전송 전 -0.05에서 전송 후 1.0으로, 나무 수관은 0.03에서 1.0으로 바뀌었습니다. 풀밭에는 인스턴스 338개가 생겼고, glb에 `EXT_mesh_gpu_instancing`이 들어 있었습니다. 같은 파일을 EEVEE로 렌더했을 때 전송 전 덤불은 밝고 어두운 카드가 얼룩처럼 섞였고, 전송 후에는 큰 그림자 면 하나와 밝은 면 하나로 나뉘었습니다.
7. 꽃을 추가합니다. `card_object`로 꽃잎 알파를 쓴 카드 몇 장을 만들고, 노드 그룹에 Distribute Points on Faces와 Instance on Points를 한 벌 더 두어 Distance Min을 크게(드문드문) 잡습니다. 풀 세트와 꽃 세트를 나누는 것이 "여러 모델 세트를 그룹으로 쓴다"는 보도를 이 커리큘럼이 옮긴 방식입니다.
8. 캐릭터 옆에 세워 봅니다. M4에서 만든 캐릭터 파일을 Append하고, 같은 태양 방향에서 덤불·나무·풀과 캐릭터를 한 화면에 렌더합니다. 그림자 단계의 밝기가 캐릭터 램프의 그림자 색과 너무 다르면 식생 쪽 램프를 맞춥니다.

## 실습 2: three.js 인스턴싱 풀과 빌보드 나무

WebGLRenderer, three.js r160 이상 기준이고, r187에서 다시 실행해 호환을 확인했습니다.

1. 장면과 공유 램프를 만듭니다. 바닥·풀·나무가 모두 M5 기본 단계와 같은 3단 gradientMap([80, 170, 255])을 씁니다. `makeGradientMap`는 M5의 `makeGradientMap`과 같은 내용입니다.

```js
import * as THREE from 'three';
import { ImprovedNoise } from 'three/addons/math/ImprovedNoise.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xbfdcf0);
const camera = new THREE.PerspectiveCamera(55, innerWidth / innerHeight, 0.1, 200);
camera.position.set(0, 7, 26);
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1, 0);
controls.update();

const sun = new THREE.DirectionalLight(0xfff1dc, 2.4);
sun.position.set(30, 40, 10);
scene.add(sun, new THREE.HemisphereLight(0xcfe6ff, 0x4a5a2a, 1.0));

function makeGradientMap(levels) {
  const tex = new THREE.DataTexture(new Uint8Array(levels), levels.length, 1, THREE.RedFormat);
  tex.minFilter = tex.magFilter = THREE.NearestFilter;
  tex.colorSpace = THREE.NoColorSpace;
  tex.generateMipmaps = false;
  tex.needsUpdate = true;
  return tex;
}
const ramp = makeGradientMap([80, 170, 255]);

const FIELD = 64;
const ground = new THREE.Mesh(
  new THREE.PlaneGeometry(FIELD, FIELD).rotateX(-Math.PI / 2),
  new THREE.MeshToonMaterial({ color: 0x5d7f3a, gradientMap: ramp }),
);
scene.add(ground);
```

{: start="2"}
2. 풀잎 기하는 위로 갈수록 좁아지는 4칸짜리 띠(삼각형 8개)입니다. 노멀은 모두 위(0, 1, 0)로 둡니다. 얇은 잎을 잎 방향 노멀로 칠하면 각도에 따라 번쩍이므로, 땅과 같은 노멀로 칠해 풀밭이 한 면처럼 읽히게 하는 선택입니다(이 커리큘럼의 선택). 재질은 양면(`DoubleSide`)인데, three.js는 양면 재질의 뒷면에서 노멀을 뒤집어 아래를 보게 하므로 그대로 두면 뒷면이 보이는 잎이 가장 어두운 단계로 칠해집니다. 그래서 조각 셰이더에서 `normal_fragment_begin` 뒤에 `normal = normalize(vNormal);`로 뒤집기를 되돌려 앞뒷면이 모두 위 노멀을 쓰게 합니다. 검증 렌더에서 뒷면 풀잎의 평균 밝기는 이 한 줄로 72에서 136으로 올라 앞면(136)과 같아졌습니다. `project_vertex`를 바꿔 월드 위치에서 바람을 더하고, 조각 셰이더는 뿌리 쪽을 어둡게 합니다. `buildGrass`는 8×8 타일마다 `InstancedMesh`를 하나씩 만들고, 포기마다 `setMatrixAt`으로 위치·회전·크기를, `setColorAt`으로 기본색 하나를 노이즈와 난수로 흔든 색조를 넣습니다. 인스턴스를 다 넣은 뒤 `computeBoundingSphere()`를 불러 타일마다 경계 구를 다시 잡고, 바람이 잎끝을 옮기는 거리만큼 반지름을 늘려야 타일 컬링이 맞게 동작합니다.

```js
const BLADE_H = 0.6;
function makeBladeGeometry(segments = 4, width = 0.06) {
  const pos = [], nrm = [], idx = [];
  for (let i = 0; i <= segments; i++) {
    const t = i / segments, w = width * (1 - t);
    pos.push(-w, t * BLADE_H, 0, w, t * BLADE_H, 0);
    nrm.push(0, 1, 0, 0, 1, 0);
  }
  for (let i = 0; i < segments; i++) {
    const a = i * 2;
    idx.push(a, a + 1, a + 3, a, a + 3, a + 2);
  }
  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  geo.setAttribute('normal', new THREE.Float32BufferAttribute(nrm, 3));
  geo.setIndex(idx);
  return geo;
}

const windUniforms = {
  uTime: { value: 0 },
  uWindDir: { value: new THREE.Vector2(1, 0.3).normalize() },
  uWindStrength: { value: 0.25 },
};
const grassMat = new THREE.MeshToonMaterial({ gradientMap: ramp, side: THREE.DoubleSide });
grassMat.onBeforeCompile = (shader) => {
  Object.assign(shader.uniforms, windUniforms);
  shader.vertexShader = shader.vertexShader
    .replace('#include <common>', `#include <common>
uniform float uTime, uWindStrength;
uniform vec2 uWindDir;
varying float vHeight;`)
    .replace('#include <project_vertex>', `vHeight = position.y / ${BLADE_H.toFixed(2)};
vec4 wPos = modelMatrix * instanceMatrix * vec4(transformed, 1.0);
float phase = dot(wPos.xz, vec2(0.35, 0.2));
float sway = sin(uTime * 1.7 + phase) * 0.6 + sin(uTime * 3.1 + phase * 2.3) * 0.25;
wPos.xz += uWindDir * uWindStrength * vHeight * vHeight * sway;
vec4 mvPosition = viewMatrix * wPos;
gl_Position = projectionMatrix * mvPosition;`);
  shader.fragmentShader = shader.fragmentShader
    .replace('#include <common>', `#include <common>
varying float vHeight;`)
    .replace('#include <color_fragment>', `#include <color_fragment>
diffuseColor.rgb *= mix(0.55, 1.0, vHeight);`)
    .replace('#include <normal_fragment_begin>', `#include <normal_fragment_begin>
normal = normalize(vNormal);`);
};

const TILES = 8, TILE = FIELD / TILES;
const BASE = new THREE.Color(0x7dbb52);
const bladeGeo = makeBladeGeometry();
const grass = new THREE.Group();
scene.add(grass);
const perlin = new ImprovedNoise();

function buildGrass(total) {
  grass.children.forEach((m) => m.dispose());
  grass.clear();
  const perTile = Math.round(total / (TILES * TILES));
  const dummy = new THREE.Object3D();
  const color = new THREE.Color();
  for (let tz = 0; tz < TILES; tz++) {
    for (let tx = 0; tx < TILES; tx++) {
      const mesh = new THREE.InstancedMesh(bladeGeo, grassMat, perTile);
      const x0 = -FIELD / 2 + tx * TILE, z0 = -FIELD / 2 + tz * TILE;
      for (let i = 0; i < perTile; i++) {
        dummy.position.set(x0 + Math.random() * TILE, 0, z0 + Math.random() * TILE);
        dummy.rotation.y = Math.random() * Math.PI * 2;
        dummy.scale.setScalar(0.7 + Math.random() * 0.6);
        dummy.updateMatrix();
        mesh.setMatrixAt(i, dummy.matrix);
        const patch = perlin.noise(dummy.position.x * 0.08, 3.7, dummy.position.z * 0.08);
        color.copy(BASE).offsetHSL((Math.random() - 0.5) * 0.04 + patch * 0.05, 0, (Math.random() - 0.5) * 0.1 + patch * 0.12);
        mesh.setColorAt(i, color);
      }
      mesh.computeBoundingSphere();
      mesh.boundingSphere.radius += windUniforms.uWindStrength.value; // 바람을 더 세게 바꾸면 buildGrass를 다시 부르거나 최대 세기로 패딩
      grass.add(mesh);
    }
  }
}
```

{: start="3"}
3. 빌보드 나무입니다. 카드 하나의 정점 네 개는 같은 위치(잎 덩어리의 한 점)를 갖고, `aCorner`만 (-1, -1)~(1, 1)로 다릅니다. 정점 셰이더가 뷰 공간에서 `aCorner × uCardSize`만큼 펴므로 카드는 항상 카메라를 봅니다. 노멀은 수관 중심에서 바깥으로 둔 구형 노멀이라 Blender의 Radial과 같은 덩어리 셰이딩이 나옵니다. 조각 셰이더 끝에서 `outgoingLight = max(outgoingLight, diffuseColor.rgb * uMinLight)`로 나무의 최소 조도를 겁니다. 카드는 정점 위치 밖으로 펴지므로 수관의 경계 구를 카드 크기만큼 늘려 컬링에서 잘리지 않게 합니다. 같은 나무가 반복돼 보이지 않도록 수관 변형 두 개를 만들고, 그루마다 회전과 크기를 바꿉니다.

```js
function makeLeafTexture() {
  const c = document.createElement('canvas');
  c.width = c.height = 64;
  const g = c.getContext('2d');
  g.fillStyle = '#fff';
  for (const [x, y, r] of [[32, 35, 19], [20, 27, 13], [44, 26, 13], [32, 18, 12]]) {
    g.beginPath();
    g.arc(x, y, r, 0, Math.PI * 2);
    g.fill();
  }
  const tex = new THREE.CanvasTexture(c);
  tex.colorSpace = THREE.SRGBColorSpace;
  return tex;
}

function makeCanopyGeometry(clusters, cardsPerCluster, radius, seed) {
  let s = seed;
  const rand = () => ((s = (s * 16807) % 2147483647) / 2147483647);
  const pos = [], nrm = [], uv = [], corner = [], idx = [];
  const center = new THREE.Vector3();
  clusters.forEach((c) => center.add(c));
  center.divideScalar(clusters.length);
  const p = new THREE.Vector3(), n = new THREE.Vector3();
  for (const c of clusters) {
    for (let k = 0; k < cardsPerCluster; k++) {
      p.set(rand() * 2 - 1, rand() * 2 - 1, rand() * 2 - 1).normalize().multiplyScalar(radius * (0.6 + 0.4 * rand())).add(c);
      n.subVectors(p, center).normalize();
      const base = pos.length / 3;
      for (const [cx, cy] of [[-1, -1], [1, -1], [1, 1], [-1, 1]]) {
        pos.push(p.x, p.y, p.z);
        nrm.push(n.x, n.y, n.z);
        uv.push((cx + 1) / 2, (cy + 1) / 2);
        corner.push(cx, cy);
      }
      idx.push(base, base + 1, base + 2, base, base + 2, base + 3);
    }
  }
  const geo = new THREE.BufferGeometry();
  geo.setAttribute('position', new THREE.Float32BufferAttribute(pos, 3));
  geo.setAttribute('normal', new THREE.Float32BufferAttribute(nrm, 3));
  geo.setAttribute('uv', new THREE.Float32BufferAttribute(uv, 2));
  geo.setAttribute('aCorner', new THREE.Float32BufferAttribute(corner, 2));
  geo.setIndex(idx);
  return geo;
}

const leafMat = new THREE.MeshToonMaterial({
  color: 0x6aa84f, map: makeLeafTexture(), alphaTest: 0.5, gradientMap: ramp,
});
const leafUniforms = { uCardSize: { value: 0.45 }, uMinLight: { value: 0.45 } };
leafMat.onBeforeCompile = (shader) => {
  Object.assign(shader.uniforms, leafUniforms);
  shader.vertexShader = shader.vertexShader
    .replace('#include <common>', `#include <common>
attribute vec2 aCorner;
uniform float uCardSize;`)
    .replace('#include <project_vertex>', `vec4 mvPosition = modelViewMatrix * vec4(transformed, 1.0);
mvPosition.xy += aCorner * uCardSize;
gl_Position = projectionMatrix * mvPosition;`);
  shader.fragmentShader = shader.fragmentShader
    .replace('#include <common>', `#include <common>
uniform float uMinLight;`)
    .replace('#include <opaque_fragment>', `outgoingLight = max(outgoingLight, diffuseColor.rgb * uMinLight);
#include <opaque_fragment>`);
};

const trunkGeo = new THREE.CylinderGeometry(0.12, 0.22, 2.4, 7).translate(0, 1.2, 0);
const trunkMat = new THREE.MeshToonMaterial({ color: 0x6b4a32, gradientMap: ramp });
const canopies = [1, 2].map((seed) => makeCanopyGeometry(
  [new THREE.Vector3(0, 2.8, 0), new THREE.Vector3(-0.6, 2.4, 0.3), new THREE.Vector3(0.6, 2.5, -0.2), new THREE.Vector3(0, 3.4, 0)],
  40, 0.8, seed * 7919,
));
for (const geo of canopies) {
  geo.computeBoundingSphere();
  geo.boundingSphere.radius += leafUniforms.uCardSize.value * 2;
}

for (let i = 0; i < 6; i++) {
  const tree = new THREE.Group();
  tree.add(new THREE.Mesh(trunkGeo, trunkMat), new THREE.Mesh(canopies[i % 2], leafMat));
  tree.position.set(-20 + i * 8, 0, -8 + (i % 3) * 5);
  tree.rotation.y = Math.random() * Math.PI * 2;
  tree.scale.setScalar(0.85 + Math.random() * 0.35);
  scene.add(tree);
}
```

{: start="4"}
4. 측정 코드입니다. URL의 `?blades=10000`, `?blades=50000`으로 포기 수를 바꾸고, 600프레임 뒤 처음 60프레임을 버린 평균과 95번째 백분위 프레임 간격, 마지막 프레임의 그리기 호출과 삼각형 수를 `console.table`로 찍습니다([비HoYo 공식] [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)의 `info`).

```js
const params = new URLSearchParams(location.search);
const blades = Number(params.get('blades') ?? 10000);
buildGrass(blades);

const samples = [];
let last = performance.now();
renderer.setAnimationLoop((now) => {
  windUniforms.uTime.value = now / 1000;
  renderer.render(scene, camera);
  samples.push(now - last);
  last = now;
  if (samples.length === 600) {
    const s = samples.slice(60).sort((a, b) => a - b);
    console.table({
      blades,
      tiles: TILES * TILES,
      drawCalls: renderer.info.render.calls,
      triangles: renderer.info.render.triangles,
      avgMs: +(s.reduce((a, b) => a + b, 0) / s.length).toFixed(2),
      p95Ms: +s[Math.floor(s.length * 0.95)].toFixed(2),
    });
  }
});

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
```

{: start="5"}
5. 측정을 읽기 전에 알아 둘 것이 있습니다. `requestAnimationFrame` 간격은 화면 주사율에 묶이므로, 60Hz 화면에서 두 설정이 모두 16.7ms 근처라면 "둘 다 예산 안"이라는 뜻일 뿐 어느 쪽이 더 싼지는 말해 주지 않습니다. 이때는 포기 수를 프레임이 떨어질 때까지 올려 한계를 찾거나, 브라우저 성능 도구의 GPU 시간을 함께 봅니다. 그리기 호출 수는 카메라를 돌릴 때 바뀌어야 정상입니다. 바뀌지 않으면 타일 컬링이 동작하지 않는 것입니다. 이 커리큘럼의 검증 실행은 GPU가 없는 소프트웨어 렌더러에서 코드가 오류 없이 도는지만 확인했으므로 프레임 시간을 싣지 않습니다.

측정표 양식은 아래와 같습니다. 같은 카메라 위치, 같은 창 크기에서 잽니다. 목표 예산(휴대폰 33ms 이하)은 이 커리큘럼의 출발 가설입니다.

| 기기 / 브라우저 | 해상도 × pixelRatio | 포기 수 | 타일 | 그리기 호출 | 삼각형 | 평균 ms | p95 ms | 메모 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 데스크톱 / | | 10,000 | 64 | | | | | |
| 데스크톱 / | | 50,000 | 64 | | | | | |
| 휴대폰 / | | 10,000 | 64 | | | | | |
| 휴대폰 / | | 50,000 | 64 | | | | | |

표를 채운 뒤 한 줄 결론을 씁니다. 5만 포기가 휴대폰 예산을 넘는다면 무엇이 한계인지(정점 수인지, 겹쳐 그리기인지) 타일 수와 풀잎 칸 수를 하나씩 바꿔 확인하고, 그 결과를 M12의 식생 LOD 설계에 넘깁니다.

## 산출물과 완료 기준

- Blender: 노멀을 옮긴 덤불, 구형 노멀 나무, 풀·꽃 카드, Poisson Disk 흩뿌리기(`m9_foliage.blend`, `meadow.glb`), 캐릭터 옆 비교 렌더.
- three.js: 타일로 나눈 `InstancedMesh` 풀(정점 셰이더 바람, 포기별 색조), 빌보드 카드 나무(최소 조도), 1만·5만 포기 측정표.

- [ ] **덤불과 나무**: 노멀 전송, 구형 노멀, 덩어리 셰이딩
- [ ] **풀과 꽃 흩뿌리기**: Poisson Disk, 포기별 색조
- [ ] **웹 식생**: 인스턴싱·바람·타일 분할, 포기 수별 측정

## jian-adventure 노트

> 실제 취미 게임 프로젝트를 리뷰했을 때 식생은 잘된 점이 많았습니다. 직접 그린 알파 잎 카드, 인스턴싱한 나뭇가지, 카드가 옆으로 누워 보일 때 투명하게 사라지게 하는 처리가 있었습니다. 반면 코드 전체에 LOD가 하나뿐이었고, 다른 레벨에서는 똑같은 나무가 반복되는 것이 눈에 띄었습니다. 식생은 처음부터 변형 몇 개와 거리별 단계를 함께 설계해야 나중에 갈아엎지 않습니다.

## 정리

- 원신 식생에 대한 공식 근거는 보도 하나뿐입니다. 풀은 데이터상 색이 하나이고 아티스트가 색조를 입히며 밀도가 무작위이고, 나무에는 빛의 최솟값을 둡니다. 식생 셰이더의 구조는 공식으로도 역분석으로도 찾지 못했습니다.
- 잎 카드 덤불은 노멀을 덩어리 형태로 바꿔야 툰 램프가 공처럼 끊깁니다. Blender에서는 Data Transfer나 Normal Edit Radial, three.js에서는 구형 노멀을 직접 넣습니다.
- 풀은 `InstancedMesh`로 그리기 호출을 줄이되, 타일로 나눠야 화면 밖 풀이 빠집니다. 색조는 `setColorAt`, 바람은 정점 셰이더가 맡습니다.
- 측정은 같은 카메라와 같은 양식으로, 주사율 상한을 알고 읽습니다.

### 다음 학습 (Next Learning)

- 이전: [M8 지형과 풍경](/2026/11/21/hoyo-style-m8-terrain-landscape.html)
- 다음: [M10 스타일라이즈드 소품과 건축](/2026/11/21/hoyo-style-m10-props-architecture.html)
- [커리큘럼으로 돌아가기](/2026/11/21/hoyo-style-3d-overview-curriculum.html)
- 후속 세부 커리큘럼 후보는 [Stylized-Foliage](/2026/11/21/hoyo-style-3d-overview-curriculum.html#후속-세부-커리큘럼-제안)(F10)와 [Web-World-Streaming-and-Performance](/2026/11/21/hoyo-style-3d-overview-curriculum.html#후속-세부-커리큘럼-제안)(F13)입니다.

## 참고 자료

**[공식]**

- Haoyu Cai, ['Genshin Impact': Crafting an Anime Style Open World](https://gdcvault.com/play/1027538/-Genshin-Impact-Crafting-an), GDC 2021 (초록)

**[공식·보도]**

- 패미통, [원신 GDC 2021 리포트](https://www.famitsu.com/news/202107/23228135.html) (2021-07-23). 풀의 단일 색과 색조, 무작위 밀도, 나무의 최소 조도

**[커뮤니티]** (원신의 실제 구현이 아니라 원신풍·지브리풍을 노린 제3자 작업)

- Trung Duy Nguyen, [Tutorial - Blender - Anime Foliage Pipeline](https://trungduyng.substack.com/p/tutorial-blender-anime-foliage-pipeline) (2024-07-29)
- Trung Duy Nguyen, [Anime Grass Tutorial](https://trungduyng.substack.com/p/anime-grass-tutorial-blender) (2024-11-12)
- Michael Dougall, [Creating fluffy trees with Three.js (part 1)](https://douges.dev/blog/threejs-trees-1) (2022-11-11)
- craftzdog, [ghibli-style-shader](https://github.com/craftzdog/ghibli-style-shader) (MIT), Lightning Boy Studio, [How to Create Ghibli Trees in 3D](https://www.youtube.com/watch?v=IGK6eceWyU4)

**[비HoYo 공식] 도구 문서**

- three.js: [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html), [scatter 예제](https://threejs.org/examples/webgl_instancing_scatter.html), [Object3D.frustumCulled](https://threejs.org/docs/pages/Object3D.html), [MeshToonMaterial](https://threejs.org/docs/pages/MeshToonMaterial.html), [WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html), [ImprovedNoise](https://threejs.org/docs/pages/ImprovedNoise.html)
- Blender: [Data Transfer 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html), [Normal Edit 모디파이어](https://docs.blender.org/manual/en/latest/modeling/modifiers/normals/normal_edit.html), [Distribute Points on Faces](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/point/distribute_points_on_faces.html), [Instance on Points](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/instances/instance_on_points.html), [glTF 내보내기(4.2)](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

**찾지 못한 것.** 원신 풀·나무 셰이더의 구조를 설명한 공식 자료와 커뮤니티 역분석, 원신의 바람 구현, 식생 LOD와 밀도 조절 방식에 대한 공식 설명, 스타레일·ZZZ 식생에 대한 공식 기술 자료.
