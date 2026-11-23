---
layout: post
title: "SQLite 위에 세운 분산 Blob 스토리지: Zerodha의 Blobasaur"
date: 2026-11-22
categories: [Articles, Systems-Programming]
tags: [articles, sqlite, rust, blob-storage, sharding, consistent-hashing, redis-protocol, performance-engineering]
published: true
excerpt: "Zerodha Tech 블로그의 'Distributed, high-performance blob storage on SQLite'를 분석한다. SSDB를 대체하기 위해 Rust와 SQLite로 만든 샤딩 blob 서버 Blobasaur의 설계, 벤치마크, 운영 교훈을 정리한다."
---

<figure class="post-figure post-figure--header">
<svg role="img" aria-label="한 대의 서버 안에서 네 개의 SQLite 샤드 파일이 각자 전담 writer를 두고 병렬로 쓰기를 처리하는 모습" viewBox="0 0 640 260" fill="none" stroke="currentColor" stroke-width="2">
<rect x="20" y="20" width="600" height="220" rx="6" fill="var(--bg-panel)"/>
<text x="36" y="46" font-size="14" fill="currentColor" stroke="none" font-family="Pretendard, sans-serif">한 대의 서버</text>
<rect x="40" y="100" width="90" height="36" fill="var(--bg-panel)"/>
<text x="85" y="123" font-size="13" text-anchor="middle" fill="currentColor" stroke="none" font-family="Pretendard, sans-serif">쓰기 요청</text>
<path d="M130 118 H175 M175 60 V176 M175 60 H215 M175 100 H215 M175 140 H215 M175 176 H215" stroke="var(--accent-color)"/>
<g font-family="Pretendard, sans-serif" font-size="12" text-anchor="middle" stroke="none" fill="currentColor">
<g stroke="currentColor">
<rect x="215" y="44" width="80" height="32" fill="var(--bg-panel)"/><rect x="215" y="84" width="80" height="32" fill="var(--bg-panel)"/><rect x="215" y="124" width="80" height="32" fill="var(--bg-panel)"/><rect x="215" y="160" width="80" height="32" fill="var(--bg-panel)"/>
<path d="M295 60 H340 M295 100 H340 M295 140 H340 M295 176 H340" stroke="var(--secondary-color)"/>
<rect x="340" y="44" width="90" height="32" fill="var(--bg-panel)" stroke="var(--gold)"/><rect x="340" y="84" width="90" height="32" fill="var(--bg-panel)" stroke="var(--gold)"/><rect x="340" y="124" width="90" height="32" fill="var(--bg-panel)" stroke="var(--gold)"/><rect x="340" y="160" width="90" height="32" fill="var(--bg-panel)" stroke="var(--gold)"/>
<path d="M430 60 H475 M430 100 H475 M430 140 H475 M430 176 H475" stroke="var(--secondary-color)"/>
<ellipse cx="520" cy="60" rx="40" ry="14" fill="var(--bg-panel)"/><ellipse cx="520" cy="100" rx="40" ry="14" fill="var(--bg-panel)"/><ellipse cx="520" cy="140" rx="40" ry="14" fill="var(--bg-panel)"/><ellipse cx="520" cy="176" rx="40" ry="14" fill="var(--bg-panel)"/>
</g>
<text x="255" y="64">bounded queue</text><text x="255" y="104">bounded queue</text><text x="255" y="144">bounded queue</text><text x="255" y="180">bounded queue</text>
<text x="385" y="64">writer</text><text x="385" y="104">writer</text><text x="385" y="144">writer</text><text x="385" y="180">writer</text>
<text x="520" y="64">샤드 0</text><text x="520" y="104">샤드 1</text><text x="520" y="144">샤드 2</text><text x="520" y="180">샤드 N</text>
<text x="320" y="224" font-size="13">샤드마다 writer 하나 + group commit, 파일이 여럿이라 쓰기가 병렬</text>
</g>
</svg>
<figcaption>샤드마다 전담 writer를 둔 SQLite 파일들이 한 서버 안에서 쓰기를 병렬 처리한다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Distributed, high-performance blob storage on SQLite
> - **출처**: Zerodha Tech, Sarat Chandra (zerodha.tech)
> - **발행**: 2026-11-19 · 읽는 시간은 원문에 명시되지 않음
> - **원문 링크**: <https://zerodha.tech/blog/high-performance-distributed-blob-storage/>

인도 증권사 Zerodha가 자사 트레이딩 플랫폼 Kite의 UI·워크스페이스 JSON blob 저장소를 직접 만든 과정을 다룬 엔지니어링 글을 Systems-Programming 관점에서 분석한다.

## 한 줄 요약 (TL;DR)

SQLite는 "쓰기 한 명" 제약이 있지만, 파일을 여러 개로 쪼개고 샤드마다 전담 writer와 group commit을 두면 write 처리량을 3배 이상 끌어올릴 수 있다. Zerodha는 이 접근에 Redis 프로토콜과 Redis Cluster 라우팅을 얹은 Blobasaur로 SSDB를 대체해 운영 중이다.

## 왜 이 글을 골랐나

"분산 스토리지가 필요하다"는 요구 앞에서 Ceph나 S3 같은 무거운 선택지 대신 SQLite와 Rust로 문제의 크기에 맞는 해법을 만든 사례이기 때문이다. 동시성(단일 writer), 배치 커밋, 일관된 해싱, 압축, 디스크 공간 회수 같은 저수준 이슈가 한 글에 모두 나온다. 위키에 이미 있는 [malloc 내부 동작](/2026/11/11/what-is-malloc-doing-anyway.html)이나 [메모리 지연 시간](/2026/11/01/its-the-memory-latency-stupid.html) 글과 같은 결의 "성능은 하드웨어와 자료구조의 현실에서 나온다"는 이야기이기도 하다.

```mermaid
flowchart LR
    C["클라이언트 요청"] --> S1["CRC16(key) % 16384<br/>슬롯으로 노드 선택"]
    S1 --> S2["consistent hashing<br/>으로 샤드 선택"]
    S2 --> W["샤드별 bounded queue<br/>전담 writer (group commit)"]
    S2 --> R["샤드별 읽기 전용<br/>커넥션 풀"]
    W --> F["SQLite WAL 파일"]
    R --> F
```

## 핵심 내용

### 배경: 2,000만 고객의 Kite와 CouchDB → SSDB → Blobasaur

약 **2,000만 명의 고객**이 쓰는 트레이딩 플랫폼 Kite에서는 사용자가 멀티 차트 레이아웃, 보조지표 템플릿, 벡터 드로잉, 드래그 앤 드롭 위젯으로 꾸미는 **Terminal 모드** 워크스페이스 등 각종 UI 설정을 수 KB에서 수 MB 크기의 불투명(opaque) JSON blob으로 저장한다. 주식 시장 변동성 때문에 초당 수천~수만 건의 예측 불가능한 버스트 트래픽이 몰리며, **쓰기가 전체 트래픽의 약 50%**를 차지한다.

처음에는 CouchDB에 저장했다가 처리량 한계로 Redis 프로토콜을 쓰는 C++ 디스크 기반 저장소 **SSDB**로 옮겨 수년간 안정적으로 운영했다. 그러나 ① SSDB의 유지보수가 중단되었고 팀 주력 스택(Go/Python)이 아닌 C++이라 포크·유지보수가 불가능한 점, ② 단일 노드 시스템이라 수평 확장이 안 되고 큰 페이로드에서 지연이 나빠져 한때 **blob 크기를 1MB로 제한**해야 했던 점 때문에 교체에 나섰다. 요구사항은 기존 Go·Python 클라이언트를 그대로 쓰기 위한 **Redis 프로토콜 호환(`GET`, `SET`, `HGET`, `HSET`, `DEL`, `EXPIRE`)**, **2KB 설정부터 5MB 차트 레이아웃까지 한 자릿수 밀리초 지연**, 내장 압축, 키별 TTL, 다중 노드 파티셔닝, 그리고 **완화된 내구성**(차트 레이아웃 수정이 날아가도 짜증날 뿐 실제 매매에는 영향이 없음)이었다.

### 검토한 대안들과 탈락 이유

원문은 오픈소스 후보들을 실제 워크로드 기준과 대조해 구체적인 탈락 이유를 밝힌다.
- **ScyllaDB**: 이미 사내 고처리량 워크로드에 쓰고 있었지만 수 MB 큰 blob에서는 처리량이 크게 떨어지고 자원 소모가 높았으며, 잦은 덮어쓰기와 TTL 만료가 만드는 tombstone 튜닝이 까다로웠다.
- **PostgreSQL**: 사내에서 하루 수백만 개의 테이블을 만드는 쿼리 캐시 시스템으로 극한까지 써 본 경험이 있었으나, `BYTEA` 컬럼에 큰 blob을 넣는 실험에서는 성능과 디스크 공간 효율 모두 크게 떨어졌다.
- **YugabyteDB / RocksDB / Ceph**: YugabyteDB는 기능이 너무 많고 blob 최적화가 아니며, RocksDB는 기본기는 맞지만 수 MB 고처리량 쓰기 구조가 아니고, Ceph는 운영 복잡도와 자원 요구량이 과도해 시험조차 하지 않았다.
- **SeaweedFS**: 가장 근접한 후보였으나, 같은 키를 계속 덮어쓰는 워크로드에서 컴팩션 전까지 계속 append만 해 디스크가 통제 불능으로 불어났고, 자체 blob ID를 사용자 키와 매핑할 별도 DB 계층이 필요했으며, blob별 TTL을 지원하지 않았다.
- **S3 / MinIO**: 작은 blob에서 요청당 지연이 높고, 쓰기가 50%인 하루 수천만 건 워크로드에서 요청 비용이 막대하며, 정확한 키 만료 대신 거친 라이프사이클 TTL만 제공한다.
- **날 파일시스템(blob당 파일 1개)**: 원자적 쓰기·배치, 디렉터리 순회나 별도 메타데이터 인덱스가 필요한 TTL 정리, 파일 디스크립터(fd) 한도와 inode 문제, AWS 스토리지 볼륨 오케스트레이션을 모두 직접 구현해야 했다.

### 왜 SQLite와 Rust인가

SQLite는 ACID 트랜잭션, 크래시 복구, `sqlite3` CLI와 일반 SQL 분석이라는 검증된 도구를 기본 제공한다. 특히 SQLite 공식 벤치마크의 **"파일시스템보다 35% 빠르다"**는 분석처럼 작은 blob에서는 raw 파일 I/O보다 최대 35% 빠르다. 약 100KiB가 넘어가면 raw 파일이 우세해지지만, 반복적인 JSON을 먼저 압축하면 **압축된 값의 99%가 100KiB보다 훨씬 아래**에 놓인다.

사내 백엔드 대부분이 Go임에도 **Rust(`sqlx`, `rusqlite`, `tokio`)**를 택한 이유는 Go의 표준 SQLite 드라이버가 **CGo**를 요구하기 때문이다. CGo는 정적 빌드를 복잡하게 만들고, 높은 동시성에서 C 호출 동안 OS 스레드를 고정(pin)하며, 수 MB 버퍼를 할당·압축할 때 GC 압력을 키운다. Rust로는 SQLite C API를 예측 가능한 메모리로 직접 호출하고 단일 정적 바이너리로 배포할 수 있었다.

### 아키텍처

- **샤딩과 Group Commit**: WAL 모드는 동시 읽기는 허용하지만 writer는 한 번에 하나뿐이다. 쓰기가 50%인 트래픽을 한 머신에서 병렬 처리하기 위해 데이터를 여러 SQLite 파일(샤드)로 쪼갠다. 키는 가상 노드가 필요 없는 **multi-probe consistent hashing**으로 샤드에 매핑된다. 샤드마다 bounded queue를 가진 전담 writer 태스크가 대기 중인 쓰기 배치를 한꺼번에 꺼내 단일 `BEGIN IMMEDIATE ... COMMIT` 트랜잭션으로 묶어 처리(**group commit**)하고, 읽기는 샤드별 읽기 전용 커넥션 풀로 writer와 동시에 수행한다.
- **스키마**: 일반 키(`SET`/`GET`)는 `blobs` 테이블(`key TEXT PRIMARY KEY, data BLOB, created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL, expires_at INTEGER, version INTEGER NOT NULL DEFAULT 0`), 해시(`HSET`/`HGET`)는 네임스페이스별 `blobs_<namespace>` 테이블(예: `HSET prefs user42 ...` → `blobs_prefs`)에 저장한다. `expires_at`에 **partial index(`WHERE expires_at IS NOT NULL`)**를 걸어 TTL 없는 행은 만료 인덱스 공간을 전혀 쓰지 않는다. 읽기 쿼리가 만료 행을 즉시 걸러내고(`expires_at IS NULL OR expires_at > ?`), 백그라운드 워커가 비동기로 물리 삭제한다.
- **압축**: zstd, lz4, gzip, brotli를 지원하며 운영에서는 **zstd**를 쓴다.
- **내구성**: WAL 모드 + `PRAGMA synchronous = NORMAL`(커밋마다 fsync하지 않아 OS 크래시·전원 차단 시 최근 커밋이 유실될 수 있으나 DB 일관성은 유지). 더 낮은 쓰기 지연을 원하면 메모리 큐 진입 즉시 `OK`를 반환하는 선택적 `async_write` 모드를 켤 수 있다.
- **2단계 클러스터 라우팅과 한계**: 표준 Redis Cluster 프로토콜(16,384개 `CRC16` 해시 슬롯, gossip 노드 탐색, 다른 노드로 요청 시 `MOVED` 리다이렉트)을 구현해 1단계로 `CRC16(key) % 16384`가 머신을 고르고, 2단계로 multi-probe consistent hashing이 머신 내 SQLite 샤드를 고른다. 단, 현재 슬롯 배정은 설정 파일에 정적으로 고정되어 있으며 **무중단 슬롯 리밸런싱과 자동 failover는 아직 없다**. 샤드 수 변경은 서버를 멈추고 `blobasaur shard migrate 4 5 --verify`를 돌린 뒤 `config.toml`의 `num_shards`를 고치는 오프라인 작업이다(consistent hashing 덕분에 샤드 4→5개 증설 시 `hash % num_shards`의 약 80% 대신 새 샤드 몫인 **약 20%의 키만 이동**).

### 벤치마크

조건은 64 동시 연결, 64KiB JSON(zstd 약 9배 압축, **샤드당 총계가 아닌 두 설정 모두에 총 1,600MB SQLite 페이지 캐시와 총 64개 읽기 커넥션을 동일 배분**), 키 10만 개, 동기 쓰기, `batch_size = 50`, 디스크 편차를 배제하기 위한 `tmpfs`, 그리고 서버와 부하 생성기가 16코어 노트북 한 대의 CPU를 공유하는 환경이다.

| 워크로드 | 1 샤드 | 16 샤드 |
|---|---|---|
| HSET only | 7,740 ops/s, p99 10.7ms | **25,324 ops/s**, p99 8.3ms (약 **1.66 GB/s** 비압축 JSON 처리) |
| 50% HSET / 50% HGET | 14,227 ops/s, p99 10.5ms | **29,538 ops/s**, p99 8.5ms |
| HGET only | 67,128 ops/s, p99 2.1ms | **70,884 ops/s**, p99 2.3ms |

쓰기 처리량은 16샤드에서 **3.3배**, 중앙값 쓰기 지연은 **8.2ms에서 2.1ms**로 줄었고, WAL 모드에서 원래 경합 없이 동시 실행되던 읽기는 거의 그대로였다. 실제 운영 `HSET` 트래픽 1시간 동안 평균 페이로드는 **63.6KiB → 5.5KiB(약 11배)**, p99는 **935KiB → 59.3KiB(약 16배)**로 줄었다. SQLite 기본 4KiB 페이지 기준 63.6KiB가 차지하던 약 16페이지가 약 2페이지로 줄어 페이지 캐시 압력과 WAL 쓰기량이 함께 감소한다.

<figure class="post-figure">
<svg role="img" aria-label="쓰기 처리량은 1샤드 7,740 ops/s에서 16샤드 25,324 ops/s로 약 3.3배 늘고, 읽기는 67,128에서 70,884 ops/s로 거의 그대로다" viewBox="0 0 640 280" stroke="currentColor" stroke-width="2" font-family="Pretendard, sans-serif" font-size="13">
<rect x="10" y="10" width="620" height="260" rx="6" fill="var(--bg-panel)"/>
<g fill="currentColor" stroke="none">
<text x="30" y="40" font-size="14">쓰기 (HSET only), ops/s</text>
<text x="30" y="72">1 샤드</text><text x="30" y="108">16 샤드</text>
<text x="30" y="160" font-size="14">읽기 (HGET only), ops/s</text>
<text x="30" y="192">1 샤드</text><text x="30" y="228">16 샤드</text>
<text x="400" y="72">7,740</text><text x="400" y="108">25,324 (약 3.3배)</text>
<text x="400" y="192">67,128</text><text x="400" y="228">70,884 (거의 동일)</text>
</g>
<rect x="100" y="56" width="73" height="22" fill="var(--secondary-color)"/>
<rect x="100" y="92" width="240" height="22" fill="var(--accent-color)"/>
<rect x="100" y="176" width="227" height="22" fill="var(--secondary-color)"/>
<rect x="100" y="212" width="240" height="22" fill="var(--accent-color)"/>
<text x="30" y="258" font-size="11" fill="currentColor" stroke="none">막대 길이는 각 그룹 안에서 16샤드를 기준으로 한 상대 값이며, 두 그룹의 절대 척도는 다르다.</text>
</svg>
<figcaption>샤드를 늘리면 병목이던 writer가 병렬화되어 쓰기만 3.3배 늘고, 원래 병목이 아니던 읽기는 그대로다.</figcaption>
</figure>

### SSDB 마이그레이션

신규 워크로드(**Kite Terminal 모드**)는 처음부터 Blobasaur로 직행했고, 기존 워크로드(차트 설정)는 SSDB·Blobasaur 이중 쓰기에 과거 키 백그라운드 backfill을 더했으며 읽기는 Blobasaur 우선, miss나 오류 시 SSDB로 폴백했다. 클라이언트 코드 변경은 단일 노드 Redis 클라이언트를 3개 Blobasaur 노드 IP를 가진 Redis Cluster 클라이언트로 바꾼 것뿐이었고, 한 달간 불일치 0건을 확인한 뒤 SSDB를 껐다.

### 운영에서 배운 것

- **행을 지워도 SQLite 파일은 줄어들지 않는다**: SQLite는 삭제·만료로 해제된 페이지를 OS에 돌려주지 않고 내부 freelist에 쌓아 둔다. 전 샤드에 `PRAGMA auto_vacuum = INCREMENTAL`을 켜고, 할당량(기본 **128MB**) 단위로 빈 페이지를 회수하는 `blobasaur shard vacuum` 서브커맨드를 추가한 뒤, WAL 모드에서 실제 DB 파일 크기를 줄이기 위해 직후에 `PRAGMA wal_checkpoint(TRUNCATE)`를 실행하도록 고쳤다.
- **async write도 모든 읽기 경로에 즉시 보여야 한다**: `async_write` 모드에서 read-your-writes 일관성을 지키려고 인메모리 pending 맵을 두었는데, 초기 테스트에서 일부 읽기·존재 확인 경로가 이를 우회하거나 삭제를 반영하지 못했다(예: `DEL` 직후 `GET`이 아직 커밋되지 않은 큐를 지나쳐 SQLite의 옛 값을 반환). pending 맵에 **명시적 tombstone**을 저장하고 모든 읽기 명령(`GET`, `HGET`, `EXISTS`, `TTL`)이 반드시 pending 맵을 먼저 거치게 해 해결했다.
- **TTL 만료 정리는 전담 writer를 공유해야 한다**: 운영 중 평소 5ms 미만이던 쓰기 p99가 간헐적으로 **30~50ms**로 튀었는데, 원인은 백그라운드 TTL 정리 워커가 별도 쓰기 커넥션을 열어 만료 행 전체에 거대한 단일 `DELETE`를 날리며 메인 writer와 SQLite 단일 쓰기 락을 두고 경합한 것이었다. 정리 배치를 샤드의 기존 writer 커넥션으로 라우팅해 일반 쓰기와 순서를 맞추고, 한 번에 지우는 양을 `cleanup_chunk_size`(기본 **1,000행**)로 제한해 스파이크를 없앴다.

### 운영 결과와 오픈소스 공개

노드당 4 vCPU·8GB RAM의 3노드 클러스터에서 장중(09:00~15:30) 전 노드 전 명령 p99가 약 2ms, p50은 250~550µs다. 명령별 p99는 `HSET` 약 2ms, `HGET` 약 1.4ms, `HDEL` 대부분 1ms 미만이다. Blobasaur는 **AGPLv3 라이선스**로 GitHub([`iamd3vil/blobasaur`](https://github.com/iamd3vil/blobasaur))에 공개되어 있다.

## 분석과 인사이트

**단일 writer 제약을 "샤딩"으로 푼 발상이 핵심이다.** SQLite의 약점을 그대로 두지 않고 writer를 샤드 수만큼 복제해 병렬성을 얻었다. 읽기가 거의 그대로인 이유는 읽기가 원래 동시 실행 가능했고 병목이 아니었기 때문이며, 벤치마크 표가 이를 깔끔하게 보여 준다. 다만 서버와 부하 생성기가 같은 노트북에서 `tmpfs`로 돌았으므로 절대 수치는 낙관적이며, 실디스크의 fsync 비용은 별개로 봐야 한다(이는 내 해석이다).

**압축이 설계를 성립시키는 전제다.** "99%가 100KiB 미만"이라는 조건이 SQLite의 작은 blob 우위를 유효하게 만든다. 즉 이 결론은 워크로드(압축 잘 되는 JSON, 완화된 내구성)에 강하게 의존한다. 결제 원장처럼 내구성이 중요한 데이터에는 `synchronous = NORMAL`과 `async_write`를 그대로 가져올 수 없다.

**운영 교훈이 가장 값지다.** 삭제 후 공간 회수, 비동기 쓰기의 읽기 일관성(tombstone), 정리 작업이 writer 큐를 우회하면 꼬리 지연이 튄다는 점은 "저수준 기능을 직접 조합할 때 반드시 밟는 지뢰"다. 특히 모든 쓰기 경로를 단일 writer에 직렬화하라는 원칙은 다른 시스템에도 일반화된다.

**이견과 한계.** 자동 failover와 라이브 리밸런싱이 없는 상태를 "분산 스토리지"라고 부르기에는 아직 이르다. 3노드 정적 슬롯이라는 조건에서의 단순함이 장점이지, 규모가 커졌을 때의 해법은 아니다. 원문도 이를 한계로 명시한다.

## 적용 포인트

- 단일 writer 저장소(SQLite 등)의 쓰기 병목은 파일 샤딩 + 샤드별 전담 writer + group commit으로 먼저 풀어 본다.
- 샤드 수 변경 가능성이 있으면 `hash % N` 대신 consistent hashing으로 이동 키 비율(약 20% 대 80%)을 줄인다.
- 큰 값을 저장한다면 압축(zstd)으로 페이지 수를 줄이는 것이 처리량과 캐시 효율에 직접 효과가 있는지 측정한다.
- 삭제·TTL 정리는 쓰기 경로와 같은 큐로 청크 단위로 처리해 p99 스파이크를 막는다.
- 이중 쓰기 + backfill + 읽기 폴백 + 불일치 모니터링 패턴으로 저장소를 무중단 교체한다.
- 도입 전에 내구성 요구 수준(`synchronous`, 비동기 응답)이 워크로드에 맞는지 먼저 정의한다.

<figure class="post-figure">
<svg role="img" aria-label="마이그레이션 타임라인: 신규 워크로드는 Blobasaur로 직행, 기존 워크로드는 이중 쓰기와 backfill과 읽기 폴백을 거쳐 한 달간 불일치 0건을 확인한 뒤 SSDB를 종료한다" viewBox="0 0 640 250" stroke="currentColor" stroke-width="2" font-family="Pretendard, sans-serif" font-size="13">
<rect x="10" y="10" width="620" height="230" rx="6" fill="var(--bg-panel)"/>
<g fill="currentColor" stroke="none">
<text x="30" y="62">신규 워크로드</text>
<text x="30" y="132">기존 워크로드</text>
<text x="30" y="150" font-size="11">(차트 설정)</text>
<text x="215" y="62">Blobasaur 직행</text>
<text x="215" y="124">dual-write + backfill</text>
<text x="215" y="142">읽기: Blobasaur 우선, miss/오류 시 SSDB 폴백</text>
<text x="460" y="116">한 달간 불일치 0건</text>
</g>
<rect x="140" y="42" width="470" height="28" fill="var(--secondary-color)" fill-opacity="0.35"/>
<rect x="140" y="104" width="300" height="50" fill="var(--accent-color)" fill-opacity="0.35"/>
<rect x="440" y="104" width="100" height="50" fill="var(--gold)" fill-opacity="0.35"/>
<path d="M540 104 V190" stroke="var(--gold)"/>
<rect x="488" y="190" width="104" height="28" fill="var(--bg-panel)" stroke="var(--gold)"/>
<text x="540" y="209" text-anchor="middle" fill="currentColor" stroke="none">SSDB 종료</text>
</svg>
<figcaption>이중 쓰기와 읽기 폴백으로 무중단 전환하고, 한 달간 불일치가 없음을 확인한 뒤 SSDB를 껐다.</figcaption>
</figure>

## 마무리

Blobasaur는 "무거운 분산 시스템이 정답은 아니다"를 구체적인 숫자로 보여 준 사례다. SQLite의 제약을 이해하고 샤딩·배치 커밋·압축으로 우회했으며, 운영에서 겪은 문제를 솔직하게 기록한 덕에 재사용 가능한 교훈이 많다. 다만 완화된 내구성과 정적 클러스터 구성이라는 전제를 함께 읽어야 한다.

### 더 읽어보기

- [원문 — Distributed, high-performance blob storage on SQLite](https://zerodha.tech/blog/high-performance-distributed-blob-storage/)
- [What is malloc doing anyway](/2026/11/11/what-is-malloc-doing-anyway.html) — 저수준 메모리 관리와 성능의 현실
- [It's the memory latency, stupid](/2026/11/01/its-the-memory-latency-stupid.html) — 하드웨어 지연 시간 관점의 성능 엔지니어링
- [How Rust changed me](/2026/11/17/how-rust-changed-me.html) — Rust로 시스템을 만드는 관점
