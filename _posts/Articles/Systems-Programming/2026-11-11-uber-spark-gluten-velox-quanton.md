---
layout: post
title: "모든 코어를 아껴 쓴다 — Uber가 Spark를 Gluten·Velox 네이티브 엔진으로 옮겨 얻은 약 3.5배, 그리고 Quanton 벤치마크"
date: 2026-11-11
categories: [Articles, Systems-Programming]
tags: [articles, spark, data-engineering, performance, benchmark, query-engine, columnar, vectorization, hudi, lakehouse]
published: true
excerpt: "Uber Engineering 블로그의 'Making Every Core Count: In Pursuit Of Faster Apache Spark Jobs at Uber'를 분석한다. 수집에만 20만 코어 넘게 쓰는 Spark 플릿에서 SQL 실행을 JVM에서 Gluten/Velox 네이티브 벡터화 엔진으로 옮겨 사용자 코드 변경 없이 약 3.5배 빨라진 과정, 셔플 전략이 성능을 좌우한 이유, Onehouse Quanton의 Hudi 쓰기 경로 벤치마크를 정리하고, 벡터화·컬럼 실행, JVM 대 네이티브, 폴백, 벤치마크 방법론이라는 데이터 엔지니어링 기초 관점에서 읽는다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="Spark 플릿의 코어 격자. 위쪽 JVM 행 단위 실행에서는 서른여섯 개 코어가 모두 붉게 켜져 일하고 있다. 가운데에서 Gluten이 실행 경로를 Velox 네이티브 엔진으로 갈아 끼운다. 아래쪽 Velox 컬럼 배치 실행에서는 같은 일을 각 줄의 앞쪽 몇 개 코어만으로 끝내고 나머지 코어는 비어 있다. 원문 도입부가 말하는 약 3.5배 빠른 쿼리를 그린 그림이다." viewBox="0 0 320 384" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>모든 코어를 아껴 쓴다 — JVM 실행에서 Velox 네이티브 실행으로</title>
  <defs>
    <marker id="ugv-hdr-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <text x="160" y="30" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">모든 코어를 아껴 쓴다</text>
  <rect x="16" y="48" width="288" height="110" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="31" y="72" font-size="13" font-weight="700" fill="currentColor">이전 · JVM 행 단위 실행</text>
  <rect x="31" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="53" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="75" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="97" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="119" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="141" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="163" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="185" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="207" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="229" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="251" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="273" y="84" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="31" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="53" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="75" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="97" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="119" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="141" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="163" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="185" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="207" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="229" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="251" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="273" y="106" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="31" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="53" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="75" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="97" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="119" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="141" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="163" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="185" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="207" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="229" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="251" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="273" y="128" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <line x1="160" y1="162" x2="160" y2="180" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-hdr-arrow)"/>
  <rect x="88" y="184" width="144" height="36" rx="6" fill="var(--gold-soft)" stroke="currentColor" stroke-opacity="0.5"/>
  <text x="160" y="207" text-anchor="middle" font-size="13" font-weight="700" fill="currentColor">Gluten → Velox (C++)</text>
  <line x1="160" y1="220" x2="160" y2="227" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-hdr-arrow)"/>
  <rect x="16" y="228" width="288" height="110" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="31" y="252" font-size="13" font-weight="700" fill="currentColor">이후 · Velox 컬럼 배치 실행</text>
    <rect x="31" y="264" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="53" y="264" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="75" y="264" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="97" y="264" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="119" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="141" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="163" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="185" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="207" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="229" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="251" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="273" y="264" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="31" y="286" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="53" y="286" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="75" y="286" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="97" y="286" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="119" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="141" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="163" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="185" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="207" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="229" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="251" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="273" y="286" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="31" y="308" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="53" y="308" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="75" y="308" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="97" y="308" width="16" height="16" rx="2" fill="var(--accent-color)"/>
  <rect x="119" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="141" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="163" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="185" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="207" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="229" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="251" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <rect x="273" y="308" width="16" height="16" rx="2" fill="none" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="160" y="366" text-anchor="middle" font-size="13" fill="currentColor">같은 일, 더 적은 코어 · 쿼리 약 3.5배 빠르게</text>
</svg>
<figcaption>같은 Spark 작업을 JVM 대신 Gluten/Velox 네이티브 엔진으로 돌리면 훨씬 적은 코어로 끝난다 (코어 수는 개념도)</figcaption>
</figure>

## 원문 정보

> - **제목**: Making Every Core Count: In Pursuit Of Faster Apache Spark Jobs at Uber
> - **출처**: Uber Engineering Blog — Xinli Shang, Sivabalan Narayanan, Dharshan Tharumia ([uber.com/blog](https://www.uber.com/us/en/blog/))
> - **발행**: 2026-11-05 · 약 15분 분량(추정, 원문에 표시 없음)
> - **원문 링크**: <https://www.uber.com/us/en/blog/uber-benchmarking-quanton/>
> - **작성 방식**: 원문 페이지를 직접 받아올 수 없어 여러 차례의 요약 조회로 내용을 재구성했다. 수치는 교차 확인했지만, 본문의 표현은 원문 문장의 직접 인용이 아니라 의역이다.

업계에서 손꼽히는 규모의 Spark 플릿을 운영하는 팀이 **실행 엔진을 JVM에서 네이티브 C++로 바꾼 결과**를 숫자로 공개한 글이다. 성능 엔지니어링과 네이티브 쿼리 엔진의 실전 사례라서 `Systems-Programming`에 담는다.

## 한 줄 요약 (TL;DR)

Uber는 Spark SQL 실행을 JVM에서 **Gluten/Velox 네이티브 벡터화 엔진**으로 옮겨, 마이그레이션한 프로덕션 워크로드에서 **사용자 코드 변경 없이 약 3.5배 빠른 쿼리와 3.4배 낮은 CPU 비용**을 얻었다고 보고한다. 다만 결과를 좌우한 것은 엔진만이 아니었다. **셔플 전략**(네이티브 셔플 대 Celeborn 컬럼 셔플)도 성능을 크게 바꿨다. 이어서 Hudi 쓰기 경로까지 최적화하는 Onehouse **Quanton**을 합성 데이터로 평가했는데, 쓰기 라운드가 4.7~5.5배 빨라졌지만 이득은 데이터 테이블 쓰기에 몰려 있었다.

## 왜 이 글을 골랐나

"JVM 위의 Spark를 네이티브 엔진으로 바꾸면 빨라진다"는 말은 이제 흔하다. Databricks Photon, Apache Gluten, Apache DataFusion Comet이 모두 같은 방향을 가리킨다. 그런데 **수십만 코어 규모에서 실제로 얼마나 빨라졌는지, 어디서 느려졌는지, 프로덕션에 올리려고 무엇을 고쳐야 했는지**를 한 글에서 보여 주는 자료는 드물다. 이 글은 그 세 가지를 모두 담고 있다.

데이터 엔지니어링 기초 관점에서도 좋은 교재다. 위키의 [Spark Catalyst · Tungsten · AQE](/2026/07/16/spark-catalyst-tungsten-aqe.html)에서 다룬 "JVM 안에서 최대한 빠르게"(whole-stage codegen, off-heap 바이너리 포맷)의 다음 단계가 바로 "JVM 밖으로 나가기"이고, [Spark 셔플 · 파티셔닝 · 성능 튜닝](/2026/07/16/spark-shuffle-partitioning-tuning.html)에서 다룬 "셔플은 가장 비싼 연산"이라는 명제가 엔진을 바꿔도 그대로 남는다는 사실을 이 글이 숫자로 확인해 준다. [DuckDB는 왜 빠른가](/2026/06/24/duckdb-internals-why-fast.html)에서 본 벡터화·컬럼 실행을 분산 엔진에 이식했을 때의 이야기로 읽어도 된다.

글 전체의 흐름을 한 장으로 정리하면 다음과 같다.

```mermaid
flowchart TB
    A["① 규모<br/>수집에만 20만+ 코어<br/>몇 %의 효율도 큰 의미"] --> B["② Gluten/Velox<br/>SQL 실행을 네이티브로 오프로드<br/>TPC-DS 평균 약 3.4배"]
    B --> C["③ 셔플이 병목으로 드러남<br/>네이티브 셔플의 행↔컬럼 변환"]
    C --> D["④ Celeborn 컬럼 셔플<br/>평균 약 3.65배"]
    D --> E["⑤ 프로덕션 5개 워크로드<br/>비용 63~98% 절감<br/>30여 개 업스트림 패치"]
    E -->|"SQL 밖에 남은 비용"| F["⑥ Hudi 쓰기 경로"]
    F --> G["⑦ Quanton 평가<br/>쓰기 라운드 4.7~5.5배<br/>인덱싱·유지보수는 그대로"]
    G --> H["⑧ 다음 단계<br/>프로덕션 통합 · 대규모 부하 테스트"]
```

## 핵심 내용

### 왜 찾아 나섰나: 규모가 만든 문제

원문은 규모에서 출발한다. Uber의 데이터 레이크 **수집(ingestion)에만 20만 개 이상의 CPU 코어**가 쓰이고, 그 위에 올라가는 ETL은 그보다 더 쓴다. 원문 서두에서는 플릿 전체 맥락도 덧붙인다. 하루에 **100 PB 이상을 읽고 쓰고, 80 PB 이상을 셔플하며, 50만 개 이상의 애플리케이션**이 돌고, 코어는 **100만 개를 넘는다**.

이 규모에서는 몇 퍼센트의 효율 개선도 큰 의미를 가진다. 그래서 저자들은 Spark 비용 효율을 일회성 프로젝트가 아니라 **계속 이어지는 프로그램**으로 다룬다고 말한다. 플랫폼 측면의 전제도 있다. Spark 애플리케이션의 제출·설정·롤아웃은 Uber의 Spark-as-a-Service 플랫폼 **Drogon**이 통제한다. 덕분에 엔진을 플릿 단위로 바꾸는 일이 현실적으로 가능했다. 테이블 쪽에서는 약 **17,200개 테이블이 Apache Hudi로 관리**되고, Hudi 워크로드가 수집 컴퓨트의 상당 부분을 차지한다. 이 사실이 글 후반 Quanton 평가의 동기가 된다.

### 1부 — Gluten/Velox: SQL 실행을 JVM 밖으로

**Gluten/Velox란.** 원문은 Gluten을 **JVM 기반 Spark SQL 실행을 네이티브 엔진(Velox)으로 넘기는 중간 계층**으로 설명한다. 속도가 나는 이유로는 네이티브 실행이 **SIMD**를 쓸 수 있다는 점을 든다. 원문은 폴백을 프로덕션 패치 항목으로만 언급하고, 플랜 변환이나 C2R/R2C 같은 폴백의 동작 원리는 설명하지 않는다(배경은 아래 "분석과 인사이트"에서 보충한다).

**TPC-DS 벤치마크.** 1 TB TPC-DS 스위트를 세 번 반복 실행했고, **AQE와 dynamic executor allocation은 끈 상태**였다(원문은 끈 이유를 밝히지 않는다). 결과는 다음과 같다.

| 조건 | Spark 대비 개선 |
| --- | --- |
| 최선 (executor 64개) | 약 4배 |
| 최악 (executor 32개) | 약 2.7배 |
| 전체 평균 | 약 3.4배 |

전체 평균 약 3.4배는 셔플 방식과 executor 수를 가리지 않고 **모든 시나리오를 합친 값**이고, 아래의 3.2배·3.65배는 셔플 방식별 **쿼리 평균**이다. 3.4배가 두 값 사이에 놓이는 것도 이 때문으로 보인다.

**쿼리별 비교 — 네이티브 셔플.** 쿼리 평균은 약 3.2배, 최고 쿼리는 약 6배 빨라졌다. 그런데 **짧고 셔플이 많은 쿼리 일부는 오히려 느려졌다.** 원문 예시로는 Spark에서 10초 걸리던 쿼리가 Gluten에서는 1분이 걸렸다. 저자들은 원인으로 **셔플 과정의 행↔컬럼 변환(row-to-columnar) 오버헤드**를 들고, 네이티브 셔플이 디스크로 자주 스필한다는 점도 지적한다.

**쿼리별 비교 — Celeborn 컬럼 셔플.** 원격 셔플 서비스 Apache Celeborn의 **컬럼형 sort shuffle**을 쓰자 셔플 중의 행 변환이 사라졌다. 평균 개선은 **약 3.65배**, 최고 쿼리는 **7.25배**로 올라갔고, 네이티브 셔플에서 고전하던 셔플 많은 쿼리도 빨라졌다. 다만 **10초 미만의 아주 짧은 쿼리 몇 개는 여전히 느려졌다.**

<figure class="post-figure">
<svg role="img" aria-label="두 셔플 경로 비교. 위쪽 네이티브 셔플에서는 Velox의 컬럼 배치가 셔플 경계에서 행으로 변환되고 디스크로 스필된 뒤 다시 컬럼으로 복원된다. TPC-DS 쿼리 평균 약 3.2배, 최고 약 6배 빨라졌지만 짧고 셔플이 많은 쿼리는 10초에서 1분으로 오히려 느려졌다. 아래쪽 Celeborn 컬럼 sort shuffle에서는 컬럼 배치가 행 변환 없이 원격 셔플 서비스를 거쳐 그대로 흐른다. 평균 약 3.65배, 최고 7.25배 빨라졌고, 10초 미만의 아주 짧은 쿼리 몇 개만 여전히 느렸다." viewBox="0 0 320 408" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>네이티브 셔플 대 Celeborn 컬럼 셔플</title>
  <defs>
    <marker id="ugv-shf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
  </defs>
  <rect x="12" y="12" width="296" height="196" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="24" y="36" font-size="14" font-weight="700" fill="currentColor">네이티브 셔플</text>
  <rect x="24" y="52" width="72" height="40" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="60" y="77" text-anchor="middle" font-size="12" fill="currentColor">컬럼 배치</text>
  <line x1="98" y1="72" x2="122" y2="72" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-shf-arrow)"/>
  <rect x="124" y="52" width="72" height="40" rx="4" fill="var(--gold-soft)" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="4 3"/>
  <text x="160" y="77" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">행 변환</text>
  <line x1="198" y1="72" x2="222" y2="72" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-shf-arrow)"/>
  <rect x="224" y="52" width="72" height="40" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="260" y="77" text-anchor="middle" font-size="12" fill="currentColor">컬럼 복원</text>
  <line x1="160" y1="94" x2="160" y2="106" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="3 2" marker-end="url(#ugv-shf-arrow)"/>
  <path d="M142,112 v18 a18,5 0 0 0 36,0 v-18" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.7"/>
  <ellipse cx="160" cy="112" rx="18" ry="5" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.7"/>
  <text x="186" y="127" font-size="12" fill="currentColor">디스크 스필</text>
  <text x="24" y="166" font-size="13" fill="currentColor">평균 약 3.2배 · 최고 약 6배</text>
  <text x="24" y="190" font-size="13" font-weight="700" fill="var(--accent-color)">짧은 셔플 쿼리 10초 → 1분</text>
  <rect x="12" y="222" width="296" height="174" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="24" y="246" font-size="14" font-weight="700" fill="currentColor">Celeborn 컬럼 sort shuffle</text>
  <rect x="24" y="262" width="72" height="40" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="60" y="287" text-anchor="middle" font-size="12" fill="currentColor">컬럼 배치</text>
  <line x1="98" y1="282" x2="112" y2="282" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-shf-arrow)"/>
  <rect x="114" y="262" width="92" height="40" rx="4" fill="var(--gold-soft)" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="160" y="279" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">Celeborn</text>
  <text x="160" y="295" text-anchor="middle" font-size="12" fill="currentColor">원격 셔플</text>
  <line x1="208" y1="282" x2="222" y2="282" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-shf-arrow)"/>
  <rect x="224" y="262" width="72" height="40" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="260" y="287" text-anchor="middle" font-size="12" fill="currentColor">컬럼 배치</text>
  <text x="160" y="324" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)">행 변환 없음</text>
  <text x="24" y="352" font-size="13" fill="currentColor">평균 약 3.65배 · 최고 7.25배</text>
  <text x="24" y="376" font-size="12" fill="var(--text-light)">10초 미만 쿼리 몇 개는 여전히 느림</text>
</svg>
<figcaption>같은 TPC-DS 쿼리 집합, 두 셔플 경로. 네이티브 셔플은 경계마다 행↔컬럼 변환과 스필을 치르고, Celeborn 컬럼 셔플은 그 변환을 없앴다</figcaption>
</figure>

**프로덕션 결과.** Gluten/Velox는 **선별된(select)** 프로덕션 워크로드에 켜졌다. 원문 표의 다섯 워크로드는 다음과 같다.

| 워크로드 | 비용 절감 | 기존 런타임 | Gluten 런타임 |
| --- | --- | --- | --- |
| Workload 1 | 98% | 1시간 7분 | 16분 |
| Workload 2 | 80% | 1시간 15분 | 29분 |
| Workload 3 | 65% | 1시간 20분 | 36분 |
| Workload 4 | 63% | 2시간 58분 | 1시간 15분 |
| Workload 5 | 63% | 2시간 3분 | 1시간 32분 |

원문은 이와 함께 선별한 프로덕션 워크로드에서 최대 79%의 평균 런타임 개선, 핵심 파이프라인에서 최대 98%의 비용 절감(의역)을 요약 수치로 제시한다.

**프로덕션 준비(Production Readiness).** Uber는 이 과정에서 **30개가 넘는 패치(50개 이상의 커밋)를 업스트림에 기여**했고, 팀의 엔지니어 한 명은 Apache Gluten 커미터로 초대받았다. 원문이 꼽는 작업 영역은 다음과 같다.

- **폴백**: 행↔컬럼 변환 비용을 줄이는 폴백 구현
- **메모리**: 메모리 설정 튜닝 — off-heap 메모리를 Velox용과 그 밖의 on-heap 연산용으로 나눠 구성
- **보안**: 네이티브 Parquet reader/writer의 암호화 지원
- **기능 격차**: 빠진 연산자와 함수 추가

### 2부 — Quanton: SQL 밖의 비용, 스토리지 쓰기 경로

**왜 Gluten 너머를 봤나.** Gluten/Velox는 SQL 연산자를 빠르게 했지만, 수집은 SQL만으로 이루어지지 않는다. 기존 데이터를 읽고, 업데이트를 적용하고, 파일을 쓰고, 테이블 메타데이터를 유지해야 한다. Uber 테이블 대부분은 일반 Parquet이지만 약 17,200개의 Hudi 테이블이 수집 컴퓨트에서 큰 몫을 차지하므로, **Hudi 읽기·쓰기 경로**가 다음 최적화 대상이 됐다.

**Quanton이란.** Onehouse의 상용 Spark 엔진이다. Gluten/Velox처럼 네이티브 벡터화 실행을 쓰고, 여기에 쿼리 플래닝과 **Hudi·Iceberg 테이블의 읽기·쓰기·유지보수** 최적화를 더했다. 원문은 이를 세 단계로 설명한다.

- **Extract**: Hudi merge-on-read 로그, Iceberg delete 같은 테이블 포맷 기능을 네이티브 reader가 처리하고, I/O를 파이프라이닝한다.
- **Transform**: 네이티브 벡터화 연산자에 더해, 중복 스캔 같은 작업을 줄이는 플래너 변경을 넣었다.
- **Load**: write/merge, 파일 생성, 인덱싱, 테이블 유지보수를 최적화한다.

기존 Scala·PySpark·SQL 애플리케이션을 코드 변경 없이 돌리도록 설계됐다고 한다. **Uber의 평가는 쓰기 경로만 다뤘고, SQL·읽기 쪽 가속은 벤치마크하지 않았다.**

**실험 설계.** 이 부분은 벤치마크 방법론의 좋은 예라서 자세히 옮긴다.

- **데이터**: 프로덕션 테이블의 규모·스키마 형태·워크로드 패턴에 맞춘 **합성 데이터**, 통제된 테스트 환경
- **테이블 두 종류**
  - **Fact 테이블**: 약 600억 레코드, 90% 이상 insert, 1,080 vCPU
  - **Dimension 테이블**: 약 100억 레코드(그림 캡션 기준 101.6억), 90% 이상 update, 3,300 vCPU
- **공정성 통제**: 양쪽 모두 **Spark 3.5.9 + Hudi 1.1.1**, 동일한 테이블 속성, 동일한 executor 할당, 퍼블릭 클라우드 네트워크 변동을 피하려고 **전용·격리된 HDFS와 온프렘 Kubernetes** 사용
- **측정**: 라운드 지연을 "한 쓰기 잡의 시작부터 다음 잡의 시작까지"로 정의했다. Hudi commit instant로 재구성하고 Spark History Server와 교차 검증했다. Fact 테이블 정상 상태(steady-state) 수치는 12개 커밋에서 뽑았다.
- **compaction 라운드 제외**: 두 시스템 모두 6~7 커밋마다 메타데이터 테이블 compaction을 돌린다. 엔진 성능과 테이블 유지보수를 분리하려고 이 라운드는 정상 상태 수치에서 뺐다. 참고로 fact 테이블에서 compaction이 끼인 라운드는 OSS Spark 60.42분, Quanton 21.27분(2.8배)이었다.

**결과.**

- Fact 테이블(insert 위주): 쓰기 라운드 **중앙값 5.5배** 빠름
- Dimension 테이블(update 위주): **4.7배** 빠름. Quanton의 가장 느린 정상 상태 라운드(105.3분)도 OSS Spark의 가장 빠른 라운드(308.3분)보다 빨랐다.

**스케일링 측정.** Fact 테이블 워크로드를 141 / 564 / 1,128 vCPU(47코어·300 GB executor 3 / 12 / 24개)에서 다시 돌렸다. 구성당 커밋은 두 개이고, 564 vCPU의 OSS Spark 수치는 외삽값이다. Quanton은 1,128 vCPU에서 **5.4배**, 141 vCPU에서 **8.5배** 빨랐다. 특히 **Quanton이 141 vCPU에서 라운드를 69.8분에 끝낸 반면, OSS Spark는 1,128 vCPU로 78.9분**이 걸렸다. 저자들은 자원이 적을수록 격차가 커지는 이유로 task skew를 의심하지만, 스케줄링의 기여는 stage 단위 분석이 필요하다며 결론을 유보한다.

**어디서 실제로 빨라졌나(단계별 분해, fact 테이블).**

| 단계 | OSS Spark | Quanton | 결과 |
| --- | --- | --- | --- |
| 데이터 테이블 쓰기 | 475.15분 | 60.77분 | 7.8배 빠름 |
| Dedup·인덱싱 | 25.00분 | 27.22분 | 약 9% 느림 |
| 메타데이터 테이블 compaction | 25.92분 | 25.07분 | 거의 같음 |
| 메타데이터 테이블 쓰기 | 5.57분 | 1.97분 | 2.8배 빠름 |
| 작은 파일 파티셔닝 | 1.57분 | 1.58분 | 거의 같음 |

저자들은 이를 두고 데이터 테이블 쓰기를 가속해도 **인덱싱, 파티셔닝, 테이블 유지보수 비용은 사라지지 않는다**고 정리한다. 인덱싱이 느려진 구체적 원인은 원문에 없다.

<figure class="post-figure">
<svg role="img" aria-label="Quanton fact 테이블 단계별 시간 막대그래프. 데이터 테이블 쓰기는 OSS Spark 475.15분에서 Quanton 60.77분으로 7.8배 빨라진다. Dedup·인덱싱은 25.00분에서 27.22분으로 약 9% 느려진다. 메타데이터 테이블 compaction은 25.92분 대 25.07분으로 거의 같다. 메타데이터 테이블 쓰기는 5.57분에서 1.97분으로 2.8배 빨라진다. 작은 파일 파티셔닝은 1.57분 대 1.58분으로 거의 같다. 데이터 테이블 쓰기 한 줄만 크게 줄고 나머지는 고정비로 남는다." viewBox="0 0 320 388" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>Quanton 단계별 분해 — 가속된 쓰기와 남은 고정비</title>
  <text x="16" y="26" font-size="14" font-weight="700" fill="currentColor">Fact 테이블 단계별 시간 (분)</text>
  <rect x="16" y="38" width="12" height="12" fill="currentColor" fill-opacity="0.45"/>
  <text x="34" y="49" font-size="12" fill="currentColor">OSS Spark</text>
  <rect x="120" y="38" width="12" height="12" fill="var(--accent-color)"/>
  <text x="138" y="49" font-size="12" fill="currentColor">Quanton</text>
    <text x="16" y="76" font-size="12" font-weight="700" fill="currentColor">데이터 테이블 쓰기 — 7.8배 빠름</text>
  <text x="16" y="94" font-size="12" fill="var(--text-light)">OSS</text>
  <rect x="80" y="84" width="160.0" height="12" fill="currentColor" fill-opacity="0.45"/>
  <text x="246.0" y="94" font-size="12" fill="currentColor">475.15분</text>
  <text x="16" y="110" font-size="12" fill="var(--text-light)">Quanton</text>
  <rect x="80" y="100" width="20.46" height="12" fill="var(--accent-color)"/>
  <text x="106.46" y="110" font-size="12" fill="currentColor">60.77분</text>
  <text x="16" y="134" font-size="12" font-weight="700" fill="currentColor">Dedup·인덱싱 — 약 9% 느림</text>
  <text x="16" y="152" font-size="12" fill="var(--text-light)">OSS</text>
  <rect x="80" y="142" width="8.42" height="12" fill="currentColor" fill-opacity="0.45"/>
  <text x="94.42" y="152" font-size="12" fill="currentColor">25.00분</text>
  <text x="16" y="168" font-size="12" fill="var(--text-light)">Quanton</text>
  <rect x="80" y="158" width="9.17" height="12" fill="var(--accent-color)"/>
  <text x="95.17" y="168" font-size="12" fill="currentColor">27.22분</text>
  <text x="16" y="192" font-size="12" font-weight="700" fill="currentColor">메타데이터 테이블 compaction — 거의 같음</text>
  <text x="16" y="210" font-size="12" fill="var(--text-light)">OSS</text>
  <rect x="80" y="200" width="8.73" height="12" fill="currentColor" fill-opacity="0.45"/>
  <text x="94.73" y="210" font-size="12" fill="currentColor">25.92분</text>
  <text x="16" y="226" font-size="12" fill="var(--text-light)">Quanton</text>
  <rect x="80" y="216" width="8.44" height="12" fill="var(--accent-color)"/>
  <text x="94.44" y="226" font-size="12" fill="currentColor">25.07분</text>
  <text x="16" y="250" font-size="12" font-weight="700" fill="currentColor">메타데이터 테이블 쓰기 — 2.8배 빠름</text>
  <text x="16" y="268" font-size="12" fill="var(--text-light)">OSS</text>
  <rect x="80" y="258" width="1.88" height="12" fill="currentColor" fill-opacity="0.45"/>
  <text x="87.88" y="268" font-size="12" fill="currentColor">5.57분</text>
  <text x="16" y="284" font-size="12" fill="var(--text-light)">Quanton</text>
  <rect x="80" y="274" width="1.5" height="12" fill="var(--accent-color)"/>
  <text x="87.5" y="284" font-size="12" fill="currentColor">1.97분</text>
  <text x="16" y="308" font-size="12" font-weight="700" fill="currentColor">작은 파일 파티셔닝 — 거의 같음</text>
  <text x="16" y="326" font-size="12" fill="var(--text-light)">OSS</text>
  <rect x="80" y="316" width="1.5" height="12" fill="currentColor" fill-opacity="0.45"/>
  <text x="87.5" y="326" font-size="12" fill="currentColor">1.57분</text>
  <text x="16" y="342" font-size="12" fill="var(--text-light)">Quanton</text>
  <rect x="80" y="332" width="1.5" height="12" fill="var(--accent-color)"/>
  <text x="87.5" y="342" font-size="12" fill="currentColor">1.58분</text>
  <line x1="80" y1="60" x2="80" y2="350" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="160" y="374" text-anchor="middle" font-size="13" font-weight="700" fill="var(--accent-color)">가속된 쓰기 vs 남은 고정비</text>
</svg>
<figcaption>Quanton 단계별 분해(fact 테이블). 데이터 테이블 쓰기만 크게 줄고 인덱싱·compaction·파티셔닝은 거의 그대로 남는다 (막대는 같은 축척, 2분 미만은 최소 굵기로 표시)</figcaption>
</figure>

### 요약과 다음 방향

- Gluten/Velox로 **선별된** 프로덕션 워크로드의 Spark 성능을 높였다.
- **셔플 전략**(네이티브 대 Celeborn)이 쿼리 성능을 크게 좌우했다.
- Quanton 평가는 쓰기 위주 Hudi 수집에 집중했고, 가장 큰 이득은 데이터 테이블 쓰기에서 나왔다. Onehouse는 Quanton이 SQL 변환을 포함한 ETL 전반을 가속한다고 설명하지만, Uber는 아직 그 부분을 테스트하지 않았다.
- 다음 단계는 더 많은 수집·ETL 파이프라인으로 테스트를 넓히는 것이다. 프로덕션 통합과 대규모 부하 테스트를 통해 정확성, 호환성, 안정성, 지속 성능(테이블 유지보수·장애 복구 포함)을 검증할 계획이다.

## 분석과 인사이트

여기부터는 원문 요약이 아니라 내 해석이다. 원문에 없는 일반적인 배경 지식은 그렇다고 밝혀 둔다.

### 1. 왜 네이티브 벡터화가 빠른가 — Tungsten 다음 단계로 읽기

원문은 "SIMD" 한 단어로 설명을 끝내지만, 데이터 엔지니어가 챙겨야 할 그림은 더 넓다. Spark의 기본 실행은 Tungsten의 **whole-stage codegen**이다. 연산자 체인을 하나의 JVM 함수로 합쳐 **한 번에 한 행씩** 흘려보낸다([Catalyst · Tungsten · AQE](/2026/07/16/spark-catalyst-tungsten-aqe.html) 참고). 이 방식은 가상 함수 호출을 줄이는 데는 탁월하지만, 데이터가 행 단위로 흐르기 때문에 CPU의 SIMD 레인을 채우기 어렵고 JIT가 내놓는 코드의 품질에 성능이 묶인다.

Velox 같은 네이티브 엔진은 **컬럼 배치(vector) 단위**로 연산한다. 같은 타입의 값이 메모리에 연속으로 놓이니 SIMD를 쓰기 쉽고, 캐시 지역성이 좋으며, 연산자 호출 오버헤드가 배치 크기만큼 나뉜다. [DuckDB](/2026/06/24/duckdb-internals-why-fast.html)나 [radix partitioning 글](/2026/11/01/its-the-memory-latency-stupid.html)에서 본 "메모리 계층을 존중하는 실행"이 분산 엔진의 executor 안에서도 그대로 통한다는 뜻이다. 여기에 GC 압박이 없어지고 메모리 레이아웃을 직접 통제할 수 있다는 점이 더해진다. 그래서 "JVM 대 C++"는 언어 싸움이 아니라 **행 단위 실행 대 컬럼 배치 실행**의 차이로 이해하는 편이 정확하다.

<figure class="post-figure">
<svg role="img" aria-label="같은 Spark 물리 플랜의 두 실행 경로. 위쪽 JVM whole-stage codegen 경로에서는 Scan, Filter, Agg 연산자 체인을 행이 한 번에 하나씩 통과하고, GC 힙과 JIT 코드 품질에 묶인다. 아래쪽 Gluten이 넘겨받은 Velox 경로에서는 같은 연산자들이 컬럼 배치, 즉 벡터 단위로 SIMD 처리하며 off-heap 메모리를 쓴다. Velox가 처리하지 못하는 연산자를 만나면 점선 경로를 따라 컬럼에서 행으로 바꾸는 C2R 변환을 거쳐 JVM 폴백 연산자로 갔다가, 행에서 컬럼으로 바꾸는 R2C 변환을 거쳐 다시 Velox로 돌아온다. 폴백의 동작 원리는 원문이 아닌 Gluten 일반 배경 설명이다." viewBox="0 0 320 456" width="360" xmlns="http://www.w3.org/2000/svg">
  <title>JVM 행 단위 실행 대 Velox 컬럼 배치 실행, 그리고 폴백 다리</title>
  <defs>
    <marker id="ugv-jvx-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor"/>
    </marker>
    <marker id="ugv-jvx-arrow-acc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--accent-color)"/>
    </marker>
  </defs>
  <text x="160" y="28" text-anchor="middle" font-size="14" font-weight="700" fill="currentColor">같은 Spark 물리 플랜, 두 실행 경로</text>
  <rect x="12" y="44" width="296" height="150" rx="6" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.35"/>
  <text x="24" y="66" font-size="13" font-weight="700" fill="currentColor">JVM · whole-stage codegen</text>
  <rect x="24" y="80" width="76" height="34" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="62" y="102" text-anchor="middle" font-size="12" fill="currentColor">Scan</text>
  <line x1="102" y1="97" x2="116" y2="97" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-jvx-arrow)"/>
  <rect x="118" y="80" width="76" height="34" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="156" y="102" text-anchor="middle" font-size="12" fill="currentColor">Filter</text>
  <line x1="196" y1="97" x2="210" y2="97" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-jvx-arrow)"/>
  <rect x="212" y="80" width="84" height="34" rx="4" fill="var(--bg-panel)" stroke="currentColor" stroke-opacity="0.6"/>
  <text x="254" y="102" text-anchor="middle" font-size="12" fill="currentColor">Agg</text>
  <rect x="24" y="132" width="14" height="10" rx="2" fill="currentColor" fill-opacity="0.55"/>
  <rect x="44" y="132" width="14" height="10" rx="2" fill="currentColor" fill-opacity="0.55"/>
  <rect x="64" y="132" width="14" height="10" rx="2" fill="currentColor" fill-opacity="0.55"/>
  <rect x="84" y="132" width="14" height="10" rx="2" fill="currentColor" fill-opacity="0.55"/>
  <rect x="104" y="132" width="14" height="10" rx="2" fill="currentColor" fill-opacity="0.55"/>
  <line x1="124" y1="137" x2="150" y2="137" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-jvx-arrow)"/>
  <text x="158" y="142" font-size="12" fill="currentColor">한 번에 한 행</text>
  <text x="24" y="176" font-size="12" fill="var(--text-light)">GC 힙 · JIT 코드 품질에 묶임</text>
  <rect x="12" y="208" width="296" height="170" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="1.5"/>
  <text x="24" y="230" font-size="13" font-weight="700" fill="currentColor">Gluten → Velox · 컬럼 배치</text>
  <rect x="24" y="244" width="76" height="34" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)"/>
  <text x="62" y="266" text-anchor="middle" font-size="12" fill="currentColor">Scan</text>
  <line x1="102" y1="261" x2="116" y2="261" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-jvx-arrow)"/>
  <rect x="118" y="244" width="76" height="34" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)"/>
  <text x="156" y="266" text-anchor="middle" font-size="12" fill="currentColor">Filter</text>
  <line x1="196" y1="261" x2="210" y2="261" stroke="currentColor" stroke-width="1.5" marker-end="url(#ugv-jvx-arrow)"/>
  <rect x="212" y="244" width="84" height="34" rx="4" fill="var(--bg-light)" stroke="var(--accent-color)" stroke-dasharray="4 3"/>
  <text x="254" y="266" text-anchor="middle" font-size="12" fill="currentColor">미지원?</text>
  <rect x="24" y="296" width="8" height="32" fill="var(--accent-color)" fill-opacity="0.85"/>
  <rect x="34" y="296" width="8" height="32" fill="var(--accent-color)" fill-opacity="0.85"/>
  <rect x="44" y="296" width="8" height="32" fill="var(--accent-color)" fill-opacity="0.85"/>
  <rect x="54" y="296" width="8" height="32" fill="var(--accent-color)" fill-opacity="0.85"/>
  <rect x="64" y="296" width="8" height="32" fill="var(--accent-color)" fill-opacity="0.85"/>
  <rect x="74" y="296" width="8" height="32" fill="var(--accent-color)" fill-opacity="0.85"/>
  <text x="92" y="309" font-size="12" fill="currentColor">벡터 단위</text>
  <text x="92" y="326" font-size="12" font-weight="700" fill="currentColor">SIMD</text>
  <text x="24" y="360" font-size="12" fill="var(--text-light)">off-heap · GC 압박 없음</text>
  <line x1="236" y1="280" x2="236" y2="398" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#ugv-jvx-arrow-acc)"/>
  <line x1="276" y1="400" x2="276" y2="282" stroke="var(--accent-color)" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#ugv-jvx-arrow-acc)"/>
  <text x="230" y="336" text-anchor="end" font-size="12" font-weight="700" fill="var(--accent-color)">C2R</text>
  <text x="282" y="336" font-size="12" font-weight="700" fill="var(--accent-color)">R2C</text>
  <rect x="176" y="400" width="132" height="44" rx="4" fill="var(--bg-light)" stroke="currentColor" stroke-opacity="0.6" stroke-dasharray="4 3"/>
  <text x="242" y="418" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor">JVM 폴백</text>
  <text x="242" y="435" text-anchor="middle" font-size="12" fill="currentColor">미지원 연산자</text>
</svg>
<figcaption>위는 행 하나씩 흐르는 JVM 실행, 아래는 컬럼 배치로 도는 Velox 실행. 점선은 미지원 연산자를 만났을 때 C2R/R2C 변환을 건너 JVM으로 다녀오는 폴백 경로다 (폴백의 C2R/R2C 동작 원리는 원문이 아닌 Gluten 일반 배경)</figcaption>
</figure>

### 2. 진짜 비용은 "경계"에 있다 — 폴백과 셔플

글에서 가장 교훈적인 장면은 **10초짜리 쿼리가 1분이 된 사례**다. 일반적으로 Gluten은 Spark 물리 플랜을 네이티브 엔진에 넘기고, 처리하지 못하는 연산자는 원래 Spark로 **폴백**한다. 이때 네이티브 구간과 JVM 구간 사이에는 컬럼↔행 변환(columnar-to-row / row-to-columnar)이 끼어든다(원문은 이 동작을 자세히 설명하지 않으므로 이는 Gluten에 대한 일반적인 배경이다). 셔플 경계도 같은 구조다. 데이터 포맷이 바뀌는 곳마다 변환·직렬화·스필 비용이 쌓이고, 연산 자체가 짧을수록 이 고정비가 전체를 지배한다.

그래서 Uber가 해법으로 **엔진 튜닝이 아니라 셔플 계층 교체(Celeborn 컬럼 sort shuffle)**를 택한 것이 의미 있다. 프로덕션 준비 항목에 행↔컬럼 변환 비용을 줄이는 폴백 구현(Fallback Implementation)이 들어 있는 것도 같은 맥락이다. 교훈은 이렇다. **네이티브 엔진의 성능은 "얼마나 많은 연산자가 네이티브로 도는가"보다 "포맷 경계를 몇 번 건너는가"에 달려 있다.** 플랜 중간에 미지원 함수(예: 일반 UDF) 하나가 끼면 경계가 두 번 생긴다. 실무에서 폴백 지점을 관측하고 줄이는 일이 마이그레이션의 본체가 되는 이유다.

### 3. 3.5배라는 숫자를 읽는 법 — 원문의 수치는 서로 정확히 맞물리지 않는다

수치를 꼼꼼히 맞춰 보면 몇 군데가 엇갈린다. 비판이라기보다 읽는 사람이 알아 둘 주의점이다.

- 도입부의 **약 3.5배 빠른 쿼리, 3.4배 낮은 CPU 비용**(이관된 워크로드 기준)이 어떤 측정에서 나왔는지는 내가 확인한 범위에서 찾지 못했다. 본문에서 확인되는 3.4배는 **TPC-DS 평균 런타임** 수치다.
- 최대 79% 평균 런타임 개선은 원문이 계산 방식을 밝히지 않아, 내가 확인한 범위에서는 5개 워크로드 표로 재현하지 못했다. 표에서 가장 크게 줄어든 Workload 1은 67분에서 16분으로 약 76% 감소다.
- **비용 절감과 런타임 단축은 서로 다른 지표다.** Workload 5는 런타임이 약 25% 줄었을 뿐인데 비용은 63% 줄었다. 더 적은 자원으로 비슷한 시간에 끝냈다는 뜻으로 보이지만, 원문은 비용 산정 방식을 밝히지 않는다.
- 프로덕션 결과는 **"선별된" 워크로드**의 것이다. 어떤 기준으로 골랐는지, 마이그레이션하지 않은 워크로드는 왜 빠졌는지는 나오지 않는다. 생존자 편향이 끼어 있을 가능성을 염두에 두고 읽어야 한다.

### 4. Quanton 벤치마크는 방법론이 좋지만, 문맥을 함께 봐야 한다

Quanton 실험 설계는 교과서적이다. 버전 고정, 같은 자원 할당, 격리된 인프라, 정상 상태와 유지보수 라운드의 분리, 커밋 기록과 History Server의 교차 검증, 그리고 무엇보다 **전체 숫자를 단계별로 분해해서 "어디가 빨라지지 않았는지"까지 공개**했다. 벤더 제품 평가에서 보기 드문 정직함이다.

다만 세 가지 문맥을 함께 봐야 한다.

- **합성 데이터와 테스트 환경**의 결과이고, 스케일링 실험은 구성당 커밋이 두 개뿐이며 한 지점은 외삽값이다. 저자들도 이를 한계로 명시한다.
- 원문 페이지의 저자 소개에 따르면 공저자 중 한 명(Sivabalan Narayanan)은 **Onehouse 창립 엔지니어**이자 Apache Hudi PMC 멤버다(이전 Uber 재직). 평가 대상 벤더의 사람이 저자에 포함된 셈이다. 그래서 결과를 깎아내릴 이유는 없지만, 독립 재현이 나오기 전까지는 "유망한 초기 결과"로 읽는 편이 맞다.
- 단계별 분해는 오히려 **암달의 법칙**을 보여 준다. 데이터 테이블 쓰기가 7.8배 빨라져도 인덱싱·compaction·파티셔닝은 그대로이므로, 쓰기 비중이 낮은 워크로드라면 전체 이득이 훨씬 작아진다. 쓰기 라운드 5.5배는 "이 테이블에서 쓰기가 압도적이었기 때문"이라는 점을 잊지 말아야 한다.

### 5. 플랫폼이 엔진 교체를 가능하게 했다

조용하지만 중요한 문장은 Drogon에 관한 것이다. 제출·설정·롤아웃을 플랫폼이 통제하기 때문에 **사용자 코드 변경 없이** 엔진을 바꿀 수 있었다. 수천 개 팀의 Spark 잡을 손으로 옮겨야 했다면 3.5배라는 숫자는 의미가 없었을 것이다. 성능 개선의 레버리지는 엔진 자체만큼이나 **엔진을 갈아 끼울 수 있는 관문 하나**를 갖고 있는지에서 나온다. 또 하나, Uber는 포크를 유지하지 않고 30여 개 패치를 **업스트림에** 넣었다. 프로덕션 요구(암호화, 메모리 분리, 누락 연산자)를 공유 자산으로 만들어 장기 유지 비용을 커뮤니티와 나눈 선택이다.

## 적용 포인트

- **엔진을 바꾸기 전에 대표 쿼리 집합으로 측정하라.** TPC-DS 같은 공개 벤치마크로 상한선을 보고, 자기 워크로드에서 **쿼리별 분포**(특히 느려진 쿼리)를 확인하라. 평균만 보면 10초→1분 같은 역전이 묻힌다. [증설 전에 측정하라](/2026/07/18/measure-before-you-scale.html)와 같은 원칙이다.
- **폴백 지점을 관측 대상으로 삼아라.** Gluten이나 Comet을 도입한다면 실행 플랜에서 네이티브 구간과 JVM 구간의 경계(행↔컬럼 변환 노드)가 몇 개인지 세어 보라. 미지원 UDF·함수를 내장 함수로 바꾸는 것만으로 경계가 사라질 수 있다.
- **셔플을 엔진과 별개의 설계 변수로 다뤄라.** 셔플이 많은 잡이라면 엔진 교체와 함께 셔플 서비스(Celeborn 등)와 셔플 포맷을 같이 평가하라. [셔플 · 파티셔닝 튜닝](/2026/07/16/spark-shuffle-partitioning-tuning.html)의 스큐·스필 진단은 네이티브 엔진에서도 유효하다.
- **짧은 쿼리는 네이티브 오프로드의 이득이 작거나 마이너스일 수 있다.** 변환·초기화 고정비가 연산 시간보다 큰 쿼리는 대상에서 빼거나 따로 라우팅하라.
- **벤치마크 설계 체크리스트로 Quanton 실험을 그대로 빌려 써라.** 버전 고정, 동일 자원, 격리 인프라, 정상 상태와 유지보수 라운드 분리, 독립된 두 출처로 지표 교차 검증, 단계별 분해, 한계 명시.
- **"비용"과 "시간"을 따로 보고하라.** 런타임 단축과 코어·시간 절감은 다른 숫자다. 경영진에게는 비용, 데이터 소비자에게는 SLA를 보여 줘야 한다.
- **레이크하우스 테이블은 쓰기 이외의 고정비를 따로 계산하라.** 인덱싱, compaction, 작은 파일 처리는 엔진이 빨라져도 남는다([Iceberg compaction · 유지보수](/2026/07/15/lakehouse-iceberg-compaction-maintenance.html), [오픈 테이블 포맷 비교](/2026/07/15/lakehouse-table-format-comparison.html) 참고).

## 마무리

이 글이 주는 가장 큰 교훈은 "네이티브 엔진이 빠르다"가 아니라 **"빨라지는 곳과 빨라지지 않는 곳을 정직하게 나눠 보라"**는 것이다. Gluten/Velox는 행 단위 JVM 실행을 컬럼 배치 네이티브 실행으로 바꿔 큰 이득을 냈지만, 셔플과 폴백이라는 포맷 경계에서 비용을 다시 치렀다. Quanton은 쓰기 경로를 크게 줄였지만 인덱싱과 유지보수는 그대로 남겼다. 20만 코어 규모에서 몇 퍼센트를 다투는 팀이 이 경계를 쿼리별·단계별로 공개했다는 점이 이 글의 진짜 가치다. 엔진 선택을 앞둔 데이터 엔지니어라면 결과 표보다 실험 설계와 "느려진 쿼리" 대목을 먼저 읽기를 권한다.

### 더 읽어보기

- [원문 — Making Every Core Count: In Pursuit Of Faster Apache Spark Jobs at Uber (Uber Engineering Blog, 2026-11-05)](https://www.uber.com/us/en/blog/uber-benchmarking-quanton/)
- [Apache Gluten](https://gluten.apache.org/) — Spark SQL을 네이티브 엔진으로 오프로드하는 중간 계층
- [Velox](https://velox-lib.io/) — Meta가 시작한 오픈소스 C++ 벡터화 실행 엔진
- [Apache Celeborn](https://celeborn.apache.org/) — 원격 셔플 서비스
- [Spark Catalyst · Tungsten · AQE](/2026/07/16/spark-catalyst-tungsten-aqe.html) — JVM 안에서의 최적화(whole-stage codegen), 네이티브 오프로드의 출발점
- [Spark 셔플 · 파티셔닝 · 성능 튜닝](/2026/07/16/spark-shuffle-partitioning-tuning.html) — 이 글에서 병목으로 드러난 셔플의 기초
- [Spark Essential Curriculum](/2026/07/12/spark-essential-curriculum.html) — 위키의 Spark 학습 트랙 전체
- [Iceberg vs Delta vs Hudi vs Paimon: 오픈 테이블 포맷 비교](/2026/07/15/lakehouse-table-format-comparison.html) — Quanton이 최적화하는 Hudi·Iceberg의 위치
- [DuckDB는 왜 빠른가 (1부)](/2026/06/24/duckdb-internals-why-fast.html) — 단일 노드에서 본 벡터화·컬럼 실행
- [문제는 메모리 레이턴시야](/2026/11/01/its-the-memory-latency-stupid.html) — 쿼리 엔진 성능을 메모리 계층으로 설명하는 사례
- [증설 전에 측정하라](/2026/07/18/measure-before-you-scale.html) — 측정이 먼저라는 성능 엔지니어링 원칙
