---
layout: post
title: "Linux 커널의 숨겨진 TCP 스로틀링 파헤치기: CDN77의 nginx 디버깅과 Linux 6.19 패치 기여 (Daniel Sedlak)"
date: 2026-12-01
categories: [Articles, Systems-Programming]
tags: [articles, linux-kernel, tcp, nginx, cgroups, bpftrace, performance-engineering, debugging, networking]
published: true
excerpt: "CDN77의 퍼포먼스 엔지니어 Daniel Sedlak이 쓴 'Uncovering Hidden TCP Throttling in the Linux Kernel'을 분석한다. 수백 GB의 여유 RAM과 SNMP 메모리 압박 카운터 0인 서버에서 캐시 미스 시 nginx 다운로드만 느려지던 유령 장애를 bpftrace로 추적해, 비-루트 cgroup의 2MB(512페이지) 고정 윈도우 vmpressure와 memcg->socket_pressure가 rcv_ssthresh를 4*advmss로 조이던 커널 메커니즘을 밝혀내고 Linux 6.19에 sock_throttled 카운터를 추가한 과정을 정리한다."
---

<figure class="post-figure post-figure--header">
  <svg role="img" aria-label="수백 GB의 여유 RAM이 있는 CDN 엣지 서버에서 systemd가 만든 비-루트 cgroup 안의 nginx만 2MB(512페이지) 스캔 윈도우의 40% 미만 회수율 때문에 vmpressure가 발동되어 memcg->socket_pressure가 1초(jiffies+HZ)간 켜지고 모든 소켓의 rcv_ssthresh가 4*advmss로 줄어들어 스로틀링되는 반면, 루트 cgroup에서 실행한 curl은 정상 속도로 통과하는 커널 경로 도해" viewBox="0 0 640 280" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif">
    <title>비-루트 cgroup의 vmpressure가 nginx의 모든 TCP 소켓을 조이는 과정</title>
    <rect x="18" y="20" width="284" height="240" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)" stroke-width="3"/>
    <text x="160" y="44" text-anchor="middle" font-size="14" font-weight="700" fill="var(--accent-color)" stroke="none">비-루트 cgroup (systemd nginx 서비스)</text>
    <rect x="34" y="58" width="252" height="44" rx="4" fill="var(--bg-panel)"/>
    <text x="160" y="78" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">vmpressure_win = 512 pages (2MB 고정)</text>
    <text x="160" y="94" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">스캔 페이지 중 회수율 &lt; ~40% (여유 RAM 무관!)</text>
    <path d="M160 102 V118" stroke="var(--accent-color)"/>
    <rect x="34" y="118" width="252" height="44" rx="4" fill="var(--bg-panel)" stroke="var(--gold)"/>
    <text x="160" y="138" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">WRITE_ONCE(memcg-&gt;socket_pressure, jiffies+HZ)</text>
    <text x="160" y="154" text-anchor="middle" font-size="11" fill="var(--accent-color)" stroke="none">cgroup 내 모든 소켓 최소 1초간 압박 플래그 ON</text>
    <path d="M160 162 V178" stroke="var(--accent-color)"/>
    <rect x="34" y="178" width="252" height="66" rx="4" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="160" y="198" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-color)" stroke="none">tcp_under_memory_pressure(sk) == true</text>
    <text x="160" y="216" text-anchor="middle" font-size="12" fill="currentColor" stroke="none">→ tcp_adjust_rcv_ssthresh(sk)</text>
    <text x="160" y="234" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">rcv_ssthresh = 4 × advmss (처리량 붕괴!)</text>
    <rect x="322" y="20" width="300" height="240" rx="6" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="472" y="44" text-anchor="middle" font-size="14" font-weight="700" fill="var(--secondary-color)" stroke="none">왜 원인이 숨겨져 있었나 &amp; 해결</text>
    <rect x="340" y="60" width="264" height="52" rx="4" fill="var(--bg-panel)"/>
    <text x="472" y="82" text-anchor="middle" font-size="12" font-weight="700" fill="currentColor" stroke="none">1. 전역 SNMP 카운터는 0으로 표시</text>
    <text x="472" y="100" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">TcpExtTCPMemoryPressures = 0 (관측 카운터 부재)</text>
    <rect x="340" y="122" width="264" height="52" rx="4" fill="var(--bg-panel)"/>
    <text x="472" y="144" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">2. 루트 cgroup(curl)은 즉시 return</text>
    <text x="472" y="162" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">if (mem_cgroup_is_root(memcg)) return;</text>
    <rect x="340" y="184" width="264" height="60" rx="4" fill="var(--bg-panel)" stroke="var(--secondary-color)"/>
    <text x="472" y="206" text-anchor="middle" font-size="12" font-weight="700" fill="var(--secondary-color)" stroke="none">3. 조치 및 Linux 6.19 업스트림 기여</text>
    <text x="472" y="224" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• 임시 조치: nginx를 root cgroup으로 이동 (OOM 0건)</text>
    <text x="472" y="238" text-anchor="middle" font-size="11" fill="currentColor" stroke="none">• Linux 6.19: memory.events에 sock_throttled 추가</text>
  </svg>
  <figcaption>여유 RAM이 수백 GB이고 메모리 한도를 설정하지 않았어도, systemd가 기본 배치한 비-루트 cgroup과 2MB 고정 회수 윈도우가 만나 모든 nginx 소켓의 수신 윈도우를 4×MSS로 조이고 있었다.</figcaption>
</figure>

## 원문 정보

> - **제목**: Uncovering Hidden TCP Throttling in the Linux Kernel
> - **출처**: Daniel Sedlak (Performance Engineer, CDN77) — CDN77 기술 블로그 (`cdn77.com/blog`)
> - **발행**: 2026-11-25 · 10분 분량 · *"Disclaimer: No AI was used for writing this blog. Enjoy a humanly engineered piece."* · 원문 본문 및 커널 C 코드 스니펫 전문 확인
> - **원문 링크**: <https://www.cdn77.com/blog/debugging-nginx-linux-contribution>

사용자 공간(`read`, `epoll`)에서 시작해 `bpftrace` kprobe로 Linux 커널 TCP 스택(`struct tcp_sock`)과 cgroup 메모리 컨트롤러(`vmpressure`)까지 파고들어 숨겨진 스로틀링 버그를 잡고 **Linux 6.19** 커널에 관측 카운터(`sock_throttled`)를 기여한 정통 시스템 디버깅 사례여서 Systems-Programming에 담는다. 원문 전문을 직접 읽고 정리했다.

## 한 줄 요약 (TL;DR)

CDN77 엣지 서버에서 에러 코드도 없고 `nstat` 전역 TCP 메모리 압박 카운터도 `0`이며 같은 서버에서 돌린 `curl`은 멀쩡한데 오직 **캐시 미스 시 nginx 다운로드 속도만 수 시간씩 무너졌다 혼자 복구되던 현상**을 `bpftrace`로 추적한 결과, `systemd`가 만든 비-루트 cgroup에서 메모리 한도를 전혀 설정하지 않았음에도 **단 2MB(512페이지) 고정 윈도우의 페이지 회수 효율이 약 40% 밑으로 떨어질 때마다** `vmpressure()`가 cgroup 전체의 `memcg->socket_pressure`를 1초(`jiffies + HZ`)씩 켜서 nginx가 소유한 모든 소켓의 수신 윈도우 상한(`rcv_ssthresh`)을 **`4 × advmss`**로 깎아 버리고 있었음이 밝혀졌다.

## 왜 이 글을 골랐나

네트워크·시스템 엔지니어가 가장 두려워하는 장애는 "재현되지 않고, 에러 로그도 없고, 몇 시간 뒤 저절로 고쳐지는데, 옆 서버와 설정이 100% 똑같고, 심지어 장애가 진행 중일 때 같은 머신에서 `curl`을 치면 정상 속도가 나오는" 유령 장애다. 이 글은 추측과 정적 설정 리뷰가 막다른 길에 부딪혔을 때 **가설 설정 → 시스템 콜 계측으로 유저스페이스 혐의 배제 → `bpftrace`로 커널 구조체(`struct tcp_sock`) 필드 덤프 → 커널 소스 코드 역추적 → 임시 우회와 업스트림 패치 기여(Linux 6.19)**로 이어지는 정석적인 디버깅 과정을 군더더기 없이 보여 준다. 위키의 [메모리 지연 시간](/2026/11/01/its-the-memory-latency-stupid.html)이나 [비싼 메인 스레드](/2026/09/08/the-expensive-main-thread.html)처럼 실제 프로덕션에서 시스템 내부를 해부하는 글과 결을 같이한다.

### 한눈에 보기

```mermaid
flowchart TD
    A["괴이한 증상<br/>에러 없이 다운로드 속도 붕괴 (예: 03시~08시 5시간 지속 후 자가 복구)<br/>• 캐시 미스 연결만 발생 · 같은 서버의 curl은 정상 · nginx만 느림"] --> B["1단계: 유저스페이스 검증 (혐의 배제)<br/>read / epoll 시스템 콜 진입·종료 후킹<br/>→ 지연 없이 EAGAIN까지 즉시 읽음 (정상)"]
    B --> C["2단계: 커널 TCP 스택 계측 (bpftrace)<br/>tcp_rcv_established에 kprobe 연결해 struct tcp_sock 출력<br/>→ rcv_ssthresh == 4 * advmss 발견!"]
    C --> D["3단계: 커널 코드 역추적<br/>tcp_grow_window() → tcp_under_memory_pressure(sk) == true<br/>그런데 nstat TcpExtTCPMemoryPressures는 0!"]
    D --> E["4단계: 숨은 토끼 발견 (cgroup 메모리 컨트롤러)<br/>전역 압박 외에 mem_cgroup_under_socket_pressure(sk->sk_memcg) 검사<br/>vmpressure_win = 512페이지(2MB 고정) 스캔 중 회수율 < ~40%면<br/>여유 RAM이 수백 GB여도 memcg->socket_pressure = jiffies + HZ"]
    E --> F["해결 및 업스트림 기여<br/>• 임시 해결: vmpressure가 즉시 return하는 root cgroup으로 nginx 이동<br/>• Linux 6.19 기여: memory.events에 sock_throttled 카운터 추가"]
```

## 핵심 내용

### 1. 기괴한 증상 조합: `curl`은 빠른데 같은 서버의 `nginx`만 느리다

어느 날 고객으로부터 CDN77 엣지 서버 중 한 곳의 다운로드 속도가 느리다는 불만이 접수되었다.
- 에러 코드는 전혀 없었고 재현도 되지 않았으며 네트워크 인터페이스의 트래픽이 낮아진 것만 보였다.
- 모든 클라이언트가 겪는 것도 아니었고, 무작위로 발생했다가 아무도 손을 대지 않아도 스스로 복구되었다. 한 사례에서는 **새벽 3시 직전에 속도가 무너져 5시간 동안 바닥을 기다가 아침 8시경 스스로 정상으로 돌아왔다.**

CDN은 다계층(multi-layer) 구조로 동작한다. 클라이언트가 요청하면 가장 가까운 엣지(edge) 노드가 캐시에서 서빙하고, 캐시에 없으면 상위 계층을 거쳐 실드(shield) 노드가 고객의 오리진(origin)에서 콘텐츠를 가져온다. CDN77에서는 이 모든 계층이 대폭 수정된 **nginx**로 돌아간다.

처음에는 흔한 용의자들(ISP·피어링·트랜짓 문제, 커널 TCP 설정인 `tcp_rmem`/`tcp_wmem`/`tcp_mem`, nginx 프록시 버퍼링 설정, 디스크 I/O 병목, CPU/메모리 포화, 커널 로그, 특정 커널 버전)을 전부 뒤졌지만 모두 막다른 길이었다. 시간이 지나며 여러 리전에서 문제가 나타났고, 건강한 옆 서버와 `sysctl`·nginx 설정·버전이 모두 동일했다.

그러다 결정적인 단서 네 가지가 모였다.
1. 문제는 **동적(Dynamic)**으로 나타났다 사라지며 **자가 치유(Self-healing)**된다.
2. **HTTP 캐시 미스(cache-miss) 연결**에서만 나타난다(엣지 서버가 상위 계층에서 데이터를 내려받는 수신 연결).
3. 버그가 한창 발생해 스로틀링 중일 때 **그 서버에서 직접 `curl` 명령어로 다운로드 속도를 테스트해 보면 정상 속도가 나오고, 오직 `nginx` 프로세스만 느리게 다운로드**한다.
4. 서버를 재부팅하면 한동안 문제가 사라졌다가 나중에 다시 나타난다.

### 2. 유저스페이스 혐의 벗기기와 `bpftrace`로 잡아낸 `rcv_ssthresh = 4 * advmss`

오직 nginx만 영향을 받았으므로 처음에는 유저스페이스를 의심했다. nginx가 `read` 시스템 콜을 늦게 부르거나 한 번에 너무 적은 바이트만 읽는 것 아닐까? 심지어 `epoll` 자체가 깨진 것까지 의심해 `read`와 `epoll` 관련 시스템 콜의 진입·종료 지점을 후킹하여 인자, 반환 코드, 소요 시간을 캡처했다. 그러나 nginx는 지체 없이 가능한 한 가장 빠르게 `read`를 호출해 **`EAGAIN`을 만날 때까지 가용한 데이터를 전부 퍼 올리고 있었다.** 유저스페이스는 범인이 아니었다.

이제 커널을 볼 차례였다. 엔지니어들은 **`bpftrace`로 커널의 `tcp_rcv_established` 함수에 kprobe를 걸고**, 처리량 붕괴를 설명할 법한 `struct tcp_sock`의 필드들(`window_clamp`, `rcv_ssthresh`, `advmss`, `snd_cwnd`, `app_limited`, `rcv_wnd` 등 — 주 용의자는 수신 윈도우)을 출력하기 시작했다.

마침내 뚜렷한 패턴이 잡혔다. 현재 윈도우 상한(current window clamp)인 **`rcv_ssthresh` 값이 광고된 최대 세그먼트 크기(`advmss`)의 정확히 4배(`4 * advmss`)로 아주 작게 줄어들어 있었다.**

커널 코드에서 그 값을 쓰는 곳은 `tcp_adjust_rcv_ssthresh()`뿐이고, 이 상황에서 그 함수로 가는 유일한 경로는 `tcp_grow_window()` 내부의 `else` 분기 — 즉 **`tcp_under_memory_pressure(sk)`가 `true`를 반환할 때**뿐이었다.

```c
/* tcp_grow_window() 내부 Check #1 */
if (!tcp_under_memory_pressure(sk)) {
    unsigned int truesize = truesize_adjust(adjust, skb);
    int incr;
    /* ... 수신 윈도우(tp->rcv_ssthresh)를 정상적으로 키우는 경로 ... */
} else {
    /* 메모리 압박 상태: 예약된 메모리에 맞춰 rcv_ssthresh를 축소 조정 */
    tcp_adjust_rcv_ssthresh(sk);
}
```

그런데 이상한 점이 있었다. 디버깅 초기에 이미 SNMP 카운터(`nstat`)를 확인했을 때 메모리 압박은 **단 한 건도(0)** 없었기 때문이다.

```text
$ nstat -z | grep Pressure
TcpExtTCPMemoryPressures        0                  0.0
TcpExtTCPMemoryPressuresChrono  0                  0.0
```

전역 카운터는 0인데 `tcp_under_memory_pressure()`는 `true`를 반환하고 있었다.

### 3. 숨어 있던 토끼: 비-루트 cgroup의 `vmpressure`와 2MB 고정 윈도우

커널의 `tcp_under_memory_pressure()` 구현을 열어 보고서야 모든 퍼즐이 맞춰졌다.

```c
/* TCP 소켓을 위한 sk_under_memory_pressure()의 최적화 버전 */
static inline bool tcp_under_memory_pressure(const struct sock *sk)
{
    if (mem_cgroup_sockets_enabled && sk->sk_memcg &&
        mem_cgroup_under_socket_pressure(sk->sk_memcg))
        return true;

    return READ_ONCE(tcp_memory_pressure);
}
```

TCP 소켓의 메모리 압박 검사는 전역 `tcp_memory_pressure`(SNMP 카운터가 세는 값)만 보는 것이 아니라, **소켓이 속한 cgroup(`sk->sk_memcg`)이 소켓 메모리 압박 상태인지(`mem_cgroup_under_socket_pressure`)를 먼저 확인**하고 있었다!

- **왜 메모리 제한을 안 걸었는데도 켜졌나**: 이 추가 검사는 `memory.high`나 `memory.max` 같은 메모리 한도를 실제로 설정하지 않았더라도, **단지 cgroup 메모리 컨트롤러가 로드되어 있기만 하면(대부분의 배포판에서 기본값) 활성화되는 문서화되지 않은 동작**이었다.
- **왜 `nginx`만 걸리고 `curl`은 안 걸렸나**: CDN77은 nginx를 `systemd` 서비스로 띄우고 있었고, `systemd`는 각 서비스를 고유한 **비-루트(non-root) cgroup**에 넣고 기본 컨트롤러들을 켠다. 반면 압박 플래그를 세우는 `vmpressure()` 함수는 **루트 cgroup(`mem_cgroup_is_root(memcg)`)에 대해서는 아무 일도 하지 않고 즉시 `return`한다.**

```c
void vmpressure(gfp_t gfp, struct mem_cgroup *memcg, bool tree,
        unsigned long scanned, unsigned long reclaimed)
{
    ...
    if (!memcg || mem_cgroup_is_root(memcg))
        return;
    ...
    if (level > VMPRESSURE_LOW) {
        ...
        WRITE_ONCE(memcg->socket_pressure, jiffies + HZ);
    }
    ...
}
```

- **한 번의 회수 부족이 nginx의 모든 연결을 조인다**: `memcg->socket_pressure` 플래그는 소켓별이 아니라 **cgroup 단위로 설정**된다. `level > VMPRESSURE_LOW`가 되면 `jiffies + HZ`를 기록해 **그 cgroup 안의 모든 소켓을 최소 1초 동안 한꺼번에 스로틀링**하고 모든 소켓 버퍼를 움츠러들게 한다.
- **수백 GB의 여유 RAM이 있는데 왜 `vmpressure`가 올라갔나**: 메모리 회수(reclaim)는 cgroup별로 스캔한 페이지 수(`scanned`)와 실제로 해제에 성공한 페이지 수(`reclaimed`)를 보고한다. 대략 **2MB 분량의 페이지(4KB 페이지 기준 512페이지)**가 스캔되면 커널은 이를 비율로 환산해, **순회한 페이지 중 해제한 비율이 약 40% 미만이면 메모리 압박으로 판정**하고 1초간 cgroup 전체 소켓을 조인다.

```c
/*
 * TODO: vmstat 임계치에서 하듯 윈도우 크기가 머신 크기에 의존하게 만들 것.
 * 현재는 512페이지(4KB 페이지 기준 2MB)로 고정 설정함.
 */
static const unsigned long vmpressure_win = SWAP_CLUSTER_MAX * 16;
```

이 공식에 **머신에 여유 메모리가 얼마나 남아 있는지는 전혀 들어 있지 않다.** 오직 아주 작은 **2MB 고정 윈도우** 안에서의 페이지 회수 효율만 잰다. 따라서 캐시 비중이 높은(cache-heavy) CDN 서버에서 페이지 회수가 계속 페이지를 훑다가 512페이지 중 40%를 해제하지 못하면, **서버에 수백 기가바이트(hundreds of gigabytes)의 여유 RAM이 남아 있어도** 압박 플래그가 끊임없이 켜졌던 것이다(해당 2MB 상수 위에는 머신 크기에 비례하게 고치라는 커널 `TODO:` 주석이 그대로 남아 있었다).

<figure class="post-figure">
  <svg role="img" aria-label="전역 TCP 메모리 압박(tcp_memory_pressure)은 nstat 카운터에 잡히지만 0이었고, 비-루트 cgroup 전용 경로(memcg->socket_pressure)는 2MB 고정 윈도우 회수율 40% 미만일 때 켜지면서도 Linux 6.19 이전에는 시스템 어디에도 관측 카운터가 없었음을 대비한 진단 도표" viewBox="0 0 640 230" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" font-family="Pretendard, sans-serif" font-size="13">
    <title>tcp_under_memory_pressure()의 두 갈래 경로와 관측 사각지대</title>
    <rect x="20" y="18" width="285" height="194" rx="6" fill="var(--bg-panel)"/>
    <text x="162" y="44" text-anchor="middle" font-weight="700" font-size="14" fill="currentColor" stroke="none">경로 A: 전역 TCP 메모리 압박</text>
    <text x="40" y="78" fill="currentColor" stroke="none">• 조건: READ_ONCE(tcp_memory_pressure)</text>
    <text x="40" y="108" fill="currentColor" stroke="none">• 관측 도구: nstat -z | grep Pressure</text>
    <text x="40" y="138" fill="currentColor" stroke="none">• 카운터: TcpExtTCPMemoryPressures</text>
    <text x="40" y="172" font-weight="700" fill="var(--secondary-color)" stroke="none">→ 장애 당시 측정값: 0 (정상)</text>
    <rect x="335" y="18" width="285" height="194" rx="6" fill="var(--bg-panel)" stroke="var(--accent-color)"/>
    <text x="477" y="44" text-anchor="middle" font-weight="700" font-size="14" fill="var(--accent-color)" stroke="none">경로 B: cgroup 소켓 메모리 압박 (범인)</text>
    <text x="355" y="78" fill="currentColor" stroke="none">• 조건: mem_cgroup_under_socket_pressure</text>
    <text x="355" y="108" fill="currentColor" stroke="none">• 발동: 비-루트 cgroup + 2MB 스캔 회수율 &lt;40%</text>
    <text x="355" y="138" fill="var(--accent-color)" stroke="none">• Linux 6.19 이전: 관측 카운터 전무 (블라인드)</text>
    <text x="355" y="172" font-weight="700" fill="var(--secondary-color)" stroke="none">→ Linux 6.19+: memory.events의 sock_throttled</text>
  </svg>
  <figcaption>전역 SNMP 카운터만 믿으면 경로 B(cgroup 소켓 압박)에서 벌어지는 스로틀링은 완전히 투명 인간이 된다.</figcaption>
</figure>

### 4. 해결책과 Linux 6.19 업스트림 커널 패치 기여

1. **임시 우회 조치 (Root cgroup 이동)**: `vmpressure()`가 루트 cgroup에서는 즉시 반환한다는 점을 이용해 **nginx 프로세스들을 루트 cgroup으로 옮겼다.** 그 결과 몇 페이지의 회수 부족으로 인한 소켓 압박이 완전히 사라졌고, OOM(Out-Of-Memory) 킬도 단 한 건도 발생하지 않았다(즉 커널의 스로틀링 자체가 정당화되지 않는 과잉 반응이었다).
2. **Linux 6.19 업스트림 기여 (`sock_throttled` 카운터)**: 당시에는 이 메커니즘으로 인한 압박을 관측할 방법이 커널 어디에도 없었다. CDN77 팀은 이를 업스트림에 보고하고 Linux 메모리 서브시스템 메인테이너들의 도움을 받아 패치를 기여했다. 그 결과 **Linux 6.19**부터는 cgroup의 `memory.events` 파일에 이 메커니즘으로 스로틀링된 소켓 횟수를 기록하는 새로운 카운터 **`sock_throttled`**가 추가되었다.

```text
$ cat /sys/fs/cgroup/**/memory.events
...
sock_throttled 0
```

저자는 카운터 추가도 좋지만 근본적인 수정(proper fix)도 준비해 공유하겠다며 글을 맺는다.

## 분석과 인사이트

여기부터는 원문의 커널 코드와 디버깅 과정을 읽은 필자의 분석이다.

- **"설정하지 않은 기능도 로드되어 있으면 작동한다"는 Linux 커널과 `systemd`의 결합 부작용.** 많은 운영자가 `systemd` 유닛에 `MemoryHigh=`나 `MemoryMax=`를 명시하지 않으면 cgroup 메모리 컨트롤러가 성능에 개입하지 않을 것이라 믿는다. 그러나 커널의 `vmpressure()`는 cgroup의 메모리 한도 초과 여부가 아니라 **단순히 그 cgroup에 속한 페이지들의 회수 스캔 대비 해제 비율(2MB 윈도우 내 40% 기준)**만 보고 `memcg->socket_pressure`를 세운다. 게다가 root cgroup만 예외 처리되어 있어서, 관리자 셸(보통 root cgroup 또는 별도 세션 슬라이스)에서 친 `curl`은 빠르고 `system.slice` 하위 서비스 cgroup에서 도는 `nginx`만 느려지는 완벽한 함정이 만들어졌다.
- **`vmpressure_win = 512 pages (2MB)`라는 하드코딩 상수의 시대착오성.** 수백 GB의 RAM을 장착하고 페이지 캐시를 공격적으로 쓰는 현대 CDN·스토리지 서버에서 2MB(512페이지)는 찰나의 노이즈에 불과하다. 핫(active/dirty) 페이지가 몰려 있는 2MB 구간을 커널 회수기가 우연히 스캔해 40% 미만만 회수했다고 해서, 해당 cgroup이 소유한 수만 개의 동시 TCP 연결 전체의 `rcv_ssthresh`를 최소 1초(`HZ`) 동안 `4 * advmss`(보통 약 5.8KB)로 조여 대역폭지연곱(BDP)을 박살 내는 것은 설계 결함에 가깝다.
- **관측 가능성(Observability)의 빈틈이 디버깅 시간을 수십 배 늘린다.** 만약 처음부터 `nstat`이나 `memory.events`에 `sock_throttled` 카운터가 있었다면 5분 만에 끝났을 문제였다. 전역 카운터(`TcpExtTCPMemoryPressures = 0`)가 "메모리 압박으로 인한 TCP 윈도우 축소는 없다"고 거짓 안심을 주었기 때문에 엔지니어들이 `bpftrace`로 `struct tcp_sock`을 직접 뜯어보기 전까지는 원인을 찾을 수 없었던 것이다.

## 적용 포인트

- **고처리량 네트워크·캐시 서버(`nginx`, 프록시, DB)에서 영문 모를 수신 속도 저하가 발생할 때**:
  1. **Linux 6.19 이상**: 먼저 `/sys/fs/cgroup/**/memory.events`에서 **`sock_throttled`** 값이 증가하고 있는지 확인한다.
  2. **Linux 6.19 미만**: `nstat`의 `TcpExtTCPMemoryPressures`가 `0`이더라도 안심하지 말고, `bpftrace`로 `tcp_rcv_established`의 `((struct tcp_sock *)sk)->rcv_ssthresh`가 `4 * advmss`로 묶여 있는지 또는 `tcp_adjust_rcv_ssthresh`가 호출되는지 kprobe로 확인한다.
- **즉시 적용 가능한 완화책**: 해당 서비스에 cgroup 메모리 한도 격리가 꼭 필요한 것이 아니라면, 프로세스를 루트 cgroup으로 이동(`/sys/fs/cgroup/cgroup.procs`에 PID 기록 등)시켜 `vmpressure()`의 비-루트 cgroup 소켓 스로틀링 경로를 타지 않게 우회할 수 있다.
- **디버깅 방법론**: "특정 프로세스만 느리다"고 해서 유저스페이스 코드나 설정만 의심하지 말고, ① 시스템 콜 진입/종료 시간(`read`가 `EAGAIN`까지 다 읽는지)으로 유저스페이스 혐의를 먼저 지운 뒤 ② 프로세스가 속한 커널 네임스페이스·cgroup 컨텍스트 차이를 의심해야 한다.

## 마무리

Daniel Sedlak의 글은 "AI 없이 인간 엔지니어가 직접 빚어낸 글"이라는 서두의 선언답게, 현장에서만 나올 수 있는 집요한 시스템 디버깅의 정수를 보여 준다. 2MB짜리 커널 고정 상수 하나와 `systemd`의 기본 cgroup 배치가 만나 글로벌 CDN의 처리량을 무너뜨리는 과정, 그리고 이를 밝혀내 Linux 6.19 커널에 `sock_throttled` 카운터를 남긴 여정은 모든 시스템 엔지니어에게 일독을 권할 만하다.

### 다음 학습 (Next Learning)

- [원문 — Uncovering Hidden TCP Throttling in the Linux Kernel (CDN77)](https://www.cdn77.com/blog/debugging-nginx-linux-contribution)
- [도대체 무슨 일이 벌어지고 있는지 이해하는 것의 중요성 (Joshua Barretto)](/2026/12/01/the-importance-of-understanding-what-is-going-on.html) — 미스터리한 시스템 증상을 '신비주의'로 넘기지 않고 끝까지 추적하는 엔지니어의 태도
- [진심으로 신경 쓰는 똑똑한 사람들은 도구를 쓴다 (Ian K. Duncan)](/2026/12/01/smart-people-who-give-a-shit-use-tools.html) — 복잡한 인프라를 지탱하는 깊은 시스템 이해와 도구 활용
- [메모리 지연 시간이다, 바보야 (It's the Memory Latency, Stupid)](/2026/11/01/its-the-memory-latency-stupid.html) — 하드웨어·커널 수준의 성능 병목 분석
