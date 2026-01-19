# Linux 네트워킹 기초

Kubernetes 네트워킹의 근간이 되는 Linux 네트워크 기술을 깊이 있게 이해합니다.

## 이 문서를 읽어야 하는 시점

> **Step 1, 3, 11을 진행하기 전에 읽으세요.**
>
> - **Step 1**: 인프라 구성 시 네트워크 토폴로지 이해
> - **Step 3**: kubelet과 컨테이너 런타임 설정 시 CNI 이해
> - **Step 11**: Pod 네트워킹과 라우팅 테이블 설정

---

## 핵심 개념 (30초 요약)

| 개념 | 한 줄 설명 | Kubernetes 활용 |
|------|-----------|-----------------|
| **Network Namespace** | 프로세스별 독립된 네트워크 스택 | 각 Pod가 고유한 네트워크 환경을 가짐 |
| **veth pair** | 가상 이더넷 케이블 (양 끝이 연결됨) | Pod와 호스트 네트워크를 연결 |
| **Bridge** | 가상 L2 스위치 | 동일 노드의 Pod들을 연결 |
| **iptables** | 패킷 필터링 및 NAT | Service 구현, 네트워크 정책 |
| **Routing Table** | 패킷의 다음 목적지 결정 | 다른 노드의 Pod로 트래픽 전달 |

이 다섯 가지 개념이 조합되어 Kubernetes의 "모든 Pod가 서로 통신할 수 있다"는 네트워크 모델을 구현합니다.

---

## 개념 설명

### 1. 네트워크 네임스페이스 (Network Namespace)

#### 네임스페이스란?

Linux 네임스페이스(Namespace)는 커널 리소스를 격리하는 기술입니다. 네트워크 네임스페이스는 그 중 하나로, **네트워크 스택 전체를 격리**합니다.

각 네트워크 네임스페이스는 독립적으로 다음을 가집니다:
- 네트워크 인터페이스 (eth0, lo 등)
- 라우팅 테이블
- iptables 규칙
- 소켓
- `/proc/net` 디렉토리

#### 격리 원리

```
┌─────────────────────────────────────────────────────────────────┐
│                        Linux Kernel                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐│
│  │  Host Namespace  │  │   Namespace A    │  │   Namespace B    ││
│  │                  │  │                  │  │                  ││
│  │  eth0: 10.0.0.1  │  │  eth0: 10.1.0.2  │  │  eth0: 10.1.0.3  ││
│  │  lo: 127.0.0.1   │  │  lo: 127.0.0.1   │  │  lo: 127.0.0.1   ││
│  │                  │  │                  │  │                  ││
│  │  Routing Table   │  │  Routing Table   │  │  Routing Table   ││
│  │  iptables Rules  │  │  iptables Rules  │  │  iptables Rules  ││
│  └──────────────────┘  └──────────────────┘  └──────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

각 네임스페이스의 `lo` (루프백) 인터페이스가 모두 127.0.0.1이지만, 서로 다른 네임스페이스의 127.0.0.1은 **완전히 다른 주소**입니다. Namespace A에서 127.0.0.1로 패킷을 보내면 Namespace A 내부에서만 처리됩니다.

#### `ip netns` 명령어

네트워크 네임스페이스를 관리하는 핵심 도구입니다.

```bash
# 네임스페이스 생성
ip netns add red
ip netns add blue

# 네임스페이스 목록 확인
ip netns list
# 출력: red
#       blue

# 특정 네임스페이스에서 명령 실행
ip netns exec red ip link list
# 출력: 1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN mode DEFAULT
#       (새로 생성된 네임스페이스는 lo만 있고, DOWN 상태)

# 루프백 인터페이스 활성화
ip netns exec red ip link set lo up

# 네임스페이스 내부에서 셸 실행
ip netns exec red bash
# 이제 모든 명령이 red 네임스페이스 안에서 실행됨

# 네임스페이스 삭제
ip netns delete red
```

#### 프로세스와 네임스페이스

모든 프로세스는 특정 네임스페이스에 속합니다. `/proc/<PID>/ns/net`을 통해 확인할 수 있습니다.

```bash
# 현재 셸의 네트워크 네임스페이스 확인
ls -la /proc/$$/ns/net
# 출력: lrwxrwxrwx 1 root root 0 Jan 19 10:00 /proc/1234/ns/net -> net:[4026531840]

# red 네임스페이스에서 실행된 프로세스 확인
ip netns exec red ls -la /proc/$$/ns/net
# 출력: lrwxrwxrwx 1 root root 0 Jan 19 10:00 /proc/5678/ns/net -> net:[4026532456]
# 숫자(inode)가 다르면 다른 네임스페이스
```

#### Kubernetes에서의 활용

Kubernetes의 **Pod**는 네트워크 네임스페이스를 공유하는 컨테이너 그룹입니다.

```
┌─────────────────────────────────────────┐
│                  Pod                     │
│  ┌─────────────────────────────────────┐│
│  │     Network Namespace (shared)      ││
│  │                                     ││
│  │  eth0: 10.244.1.5                   ││
│  │  lo: 127.0.0.1                      ││
│  │                                     ││
│  │  ┌───────────┐  ┌───────────┐       ││
│  │  │Container A│  │Container B│       ││
│  │  │  :8080    │  │  :9090    │       ││
│  │  └───────────┘  └───────────┘       ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

같은 Pod 내의 컨테이너들은:
- **동일한 IP 주소**를 가집니다 (10.244.1.5)
- `localhost`로 서로 통신할 수 있습니다
- 같은 포트를 사용할 수 없습니다 (충돌)

이것이 Pod를 "논리적 호스트"라고 부르는 이유입니다.

---

### 2. 가상 이더넷 (veth pair)

#### veth pair란?

veth(Virtual Ethernet) pair는 **가상의 이더넷 케이블**입니다. 항상 쌍으로 생성되며, 한 쪽으로 들어간 패킷은 반드시 다른 쪽으로 나옵니다.

```mermaid
flowchart LR
    subgraph "Namespace: red"
        veth_red["veth-red<br/>10.0.0.1/24"]
    end
    
    subgraph "Namespace: blue"
        veth_blue["veth-blue<br/>10.0.0.2/24"]
    end
    
    veth_red <-->|"가상 케이블<br/>(veth pair)"| veth_blue
    
    style veth_red fill:#ffcccc
    style veth_blue fill:#ccccff
```

#### veth pair 생성 및 설정

```bash
# 1. 두 개의 네임스페이스 생성
ip netns add red
ip netns add blue

# 2. veth pair 생성 (호스트 네임스페이스에서)
ip link add veth-red type veth peer name veth-blue

# 3. 각 끝을 해당 네임스페이스로 이동
ip link set veth-red netns red
ip link set veth-blue netns blue

# 4. IP 주소 할당
ip netns exec red ip addr add 10.0.0.1/24 dev veth-red
ip netns exec blue ip addr add 10.0.0.2/24 dev veth-blue

# 5. 인터페이스 활성화
ip netns exec red ip link set veth-red up
ip netns exec blue ip link set veth-blue up

# 6. 연결 테스트
ip netns exec red ping 10.0.0.2
# PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.
# 64 bytes from 10.0.0.2: icmp_seq=1 ttl=64 time=0.050 ms
```

#### veth pair의 특성

1. **점대점 연결**: 두 개의 네임스페이스만 직접 연결
2. **양방향 통신**: 어느 쪽에서든 트래픽 송수신 가능
3. **MAC 주소**: 각 끝에 고유한 MAC 주소 할당
4. **MTU**: 양쪽이 동일한 MTU를 가져야 함

```bash
# veth pair 정보 확인
ip netns exec red ip link show veth-red
# 출력:
# 5: veth-red@if6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP
#     link/ether 8a:1b:2c:3d:4e:5f brd ff:ff:ff:ff:ff:ff link-netnsid 1
```

`@if6`은 peer 인터페이스의 인덱스를 나타냅니다.

#### Kubernetes에서의 활용

Pod가 생성되면 CNI 플러그인이 veth pair를 생성합니다:

```
┌─────────────────────────────────────────────────────────────┐
│                         Worker Node                          │
│                                                              │
│  ┌─────────────────────┐       ┌─────────────────────┐      │
│  │    Pod Namespace    │       │    Pod Namespace    │      │
│  │                     │       │                     │      │
│  │  eth0 (10.244.1.5)  │       │  eth0 (10.244.1.6)  │      │
│  │         │           │       │         │           │      │
│  └─────────│───────────┘       └─────────│───────────┘      │
│            │                             │                   │
│         veth-xxx                      veth-yyy               │
│            │                             │                   │
│            └──────────┬──────────────────┘                   │
│                       │                                      │
│              ┌────────┴────────┐                             │
│              │   cni0 Bridge   │                             │
│              │   10.244.1.1    │                             │
│              └────────┬────────┘                             │
│                       │                                      │
│                    eth0 (Node IP)                            │
└───────────────────────│──────────────────────────────────────┘
                        │
                   Physical Network
```

Pod 내부의 `eth0`은 사실 veth pair의 한 쪽 끝입니다. 다른 쪽은 호스트의 브리지에 연결됩니다.

---

### 3. Linux 브리지 (Bridge)

#### 브리지란?

Linux 브리지는 **소프트웨어로 구현된 L2 스위치**입니다. 물리적 스위치처럼 MAC 주소를 학습하고, 프레임을 적절한 포트로 전달합니다.

```mermaid
flowchart TB
    subgraph "Linux Bridge (cni0)"
        bridge["Bridge: cni0<br/>10.244.1.1/24"]
    end
    
    subgraph "Pod 1"
        eth0_1["eth0: 10.244.1.5"]
    end
    
    subgraph "Pod 2"
        eth0_2["eth0: 10.244.1.6"]
    end
    
    subgraph "Pod 3"
        eth0_3["eth0: 10.244.1.7"]
    end
    
    eth0_1 <-->|veth| bridge
    eth0_2 <-->|veth| bridge
    eth0_3 <-->|veth| bridge
    
    bridge <-->|routing| external["외부 네트워크"]
    
    style bridge fill:#90EE90
```

#### L2 스위칭 동작

브리지는 MAC 주소 테이블(FDB: Forwarding Database)을 유지합니다:

```bash
# 브리지의 MAC 주소 테이블 확인
bridge fdb show br cni0
# 출력:
# 8a:1b:2c:3d:4e:5f dev veth-xxx master cni0
# 9b:2c:3d:4e:5f:6a dev veth-yyy master cni0
```

동작 원리:
1. 프레임이 브리지 포트로 들어옴
2. 출발지 MAC 주소와 포트를 FDB에 기록 (학습)
3. 목적지 MAC 주소를 FDB에서 검색
   - 찾으면: 해당 포트로만 전달 (유니캐스트)
   - 못 찾으면: 모든 포트로 전달 (플러딩)

#### 브리지 생성 및 관리

**`ip` 명령어 사용 (권장):**

```bash
# 브리지 생성
ip link add name br0 type bridge

# 브리지에 IP 주소 할당 (게이트웨이 역할)
ip addr add 10.244.1.1/24 dev br0

# 브리지 활성화
ip link set br0 up

# 인터페이스를 브리지에 연결
ip link set veth-xxx master br0
ip link set veth-yyy master br0

# 브리지에 연결된 인터페이스 확인
bridge link show
# 출력:
# 5: veth-xxx: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0
# 6: veth-yyy: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0
```

**`brctl` 명령어 사용 (레거시):**

```bash
# bridge-utils 패키지 필요
apt install bridge-utils

# 브리지 생성
brctl addbr br0

# 인터페이스 연결
brctl addif br0 veth-xxx
brctl addif br0 veth-yyy

# 브리지 정보 확인
brctl show
# 출력:
# bridge name    bridge id           STP enabled    interfaces
# br0            8000.8a1b2c3d4e5f   no             veth-xxx
#                                                    veth-yyy
```

#### 브리지와 IP 주소

브리지 자체에 IP 주소를 할당하면 **게이트웨이** 역할을 합니다:

```bash
# 브리지에 IP 할당
ip addr add 10.244.1.1/24 dev br0

# Pod에서 외부로 나가는 트래픽의 게이트웨이로 사용
# Pod 내부 라우팅 테이블:
# default via 10.244.1.1 dev eth0
```

#### Kubernetes에서의 활용

Bridge CNI 플러그인은 `cni0` 브리지를 생성합니다:

```bash
# Worker 노드에서 확인
ip link show type bridge
# 출력: cni0

ip addr show cni0
# 출력:
# 4: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
#     inet 10.244.1.1/24 brd 10.244.1.255 scope global cni0

# 연결된 veth 인터페이스들
bridge link show
# 출력:
# 10: veth1234abcd@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master cni0
# 11: veth5678efgh@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master cni0
```

이 구조 덕분에 **같은 노드의 Pod들은 브리지를 통해 L2 레벨에서 직접 통신**합니다.

---

### 4. iptables와 netfilter

#### netfilter 프레임워크

netfilter는 Linux 커널 내부의 패킷 처리 프레임워크입니다. 패킷이 커널을 통과할 때 여러 **후크 포인트(hook point)**에서 처리할 수 있습니다.

```mermaid
flowchart TD
    packet_in["패킷 수신"]
    prerouting["PREROUTING<br/>(DNAT)"]
    routing_decision1{"라우팅<br/>결정"}
    input["INPUT<br/>(로컬 프로세스 전달)"]
    forward["FORWARD<br/>(다른 인터페이스로 전달)"]
    local_process["로컬 프로세스"]
    output["OUTPUT<br/>(로컬에서 생성된 패킷)"]
    routing_decision2{"라우팅<br/>결정"}
    postrouting["POSTROUTING<br/>(SNAT/MASQUERADE)"]
    packet_out["패킷 송신"]
    
    packet_in --> prerouting
    prerouting --> routing_decision1
    routing_decision1 -->|"목적지가 로컬"| input
    routing_decision1 -->|"목적지가 다른 곳"| forward
    input --> local_process
    local_process --> output
    forward --> postrouting
    output --> routing_decision2
    routing_decision2 --> postrouting
    postrouting --> packet_out
    
    style prerouting fill:#FFB6C1
    style input fill:#98FB98
    style forward fill:#87CEEB
    style output fill:#DDA0DD
    style postrouting fill:#F0E68C
```

#### 체인 구조 상세

| 체인 | 처리 시점 | 주요 용도 |
|------|----------|----------|
| **PREROUTING** | 패킷 수신 직후, 라우팅 전 | DNAT (목적지 변경) |
| **INPUT** | 로컬 프로세스로 전달되기 전 | 방화벽 (들어오는 트래픽) |
| **FORWARD** | 다른 인터페이스로 전달될 때 | 라우터/포워딩 규칙 |
| **OUTPUT** | 로컬에서 생성된 패킷 | 나가는 트래픽 제어 |
| **POSTROUTING** | 패킷 송신 직전 | SNAT/MASQUERADE |

#### iptables 테이블

iptables는 목적에 따라 여러 테이블로 구성됩니다:

```bash
# 테이블별 용도
- filter: 패킷 필터링 (기본)
- nat: 주소 변환
- mangle: 패킷 헤더 수정
- raw: 연결 추적 예외
```

```bash
# 각 테이블의 규칙 확인
iptables -t filter -L -n -v  # 또는 그냥 iptables -L -n -v
iptables -t nat -L -n -v
iptables -t mangle -L -n -v
```

#### NAT 구현

**DNAT (Destination NAT)**: 목적지 주소 변경

```bash
# 예: 호스트의 8080 포트로 들어오는 트래픽을 10.244.1.5:80으로 전달
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 10.244.1.5:80
```

**SNAT (Source NAT)**: 출발지 주소 변경

```bash
# 예: 10.244.0.0/16에서 나가는 트래픽의 출발지를 192.168.1.100으로 변경
iptables -t nat -A POSTROUTING -s 10.244.0.0/16 -j SNAT --to-source 192.168.1.100
```

**MASQUERADE**: 동적 SNAT (나가는 인터페이스의 IP 사용)

```bash
# Pod에서 외부로 나가는 트래픽에 노드 IP를 입힘
iptables -t nat -A POSTROUTING -s 10.244.0.0/16 ! -d 10.244.0.0/16 -j MASQUERADE
```

#### 실전 예제: 패킷 필터링

```bash
# 특정 포트 차단
iptables -A INPUT -p tcp --dport 22 -j DROP

# 특정 IP에서 오는 트래픽 허용
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT

# 상태 기반 필터링 (established 연결 허용)
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 규칙 목록 확인 (라인 번호 포함)
iptables -L -n -v --line-numbers

# 특정 규칙 삭제
iptables -D INPUT 3
```

#### Kubernetes에서의 활용

**kube-proxy**는 iptables 규칙을 생성하여 Service를 구현합니다:

```bash
# Kubernetes Service 관련 NAT 규칙 확인
iptables -t nat -L -n | grep -E "KUBE-"

# 예시 출력:
Chain KUBE-SERVICES (2 references)
target     prot opt source               destination
KUBE-SVC-xxx  tcp  --  0.0.0.0/0        10.96.0.10           tcp dpt:53
KUBE-SVC-yyy  tcp  --  0.0.0.0/0        10.96.0.1            tcp dpt:443

Chain KUBE-SVC-xxx (1 references)
target     prot opt source               destination
KUBE-SEP-aaa  all  --  0.0.0.0/0        0.0.0.0/0            statistic mode random probability 0.33333
KUBE-SEP-bbb  all  --  0.0.0.0/0        0.0.0.0/0            statistic mode random probability 0.50000
KUBE-SEP-ccc  all  --  0.0.0.0/0        0.0.0.0/0
```

이 규칙들이 하는 일:
1. Service IP (10.96.0.10)로 오는 트래픽 매칭
2. 확률적으로 백엔드 Pod 중 하나 선택 (로드 밸런싱)
3. 선택된 Pod IP로 DNAT

---

### 5. 라우팅

#### 라우팅 테이블이란?

라우팅 테이블은 "이 목적지로 가려면 어디로 보내야 하는가"를 정의합니다. 패킷의 목적지 IP를 기반으로 다음 홉(next hop)을 결정합니다.

```bash
# 라우팅 테이블 확인
ip route show
# 또는
route -n

# 예시 출력:
default via 192.168.1.1 dev eth0
10.244.0.0/24 dev cni0 proto kernel scope link src 10.244.0.1
10.244.1.0/24 via 192.168.1.11 dev eth0
10.244.2.0/24 via 192.168.1.12 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.10
```

#### 라우팅 테이블 해석

| 목적지 | 게이트웨이 | 인터페이스 | 의미 |
|--------|----------|-----------|------|
| `default` | 192.168.1.1 | eth0 | 모르는 목적지는 192.168.1.1로 |
| `10.244.0.0/24` | (직접 연결) | cni0 | 로컬 Pod 대역, 브리지로 직접 전달 |
| `10.244.1.0/24` | 192.168.1.11 | eth0 | Node 1의 Pod 대역, Node 1로 전달 |
| `10.244.2.0/24` | 192.168.1.12 | eth0 | Node 2의 Pod 대역, Node 2로 전달 |

#### `ip route` 명령어

```bash
# 라우트 추가
ip route add 10.244.1.0/24 via 192.168.1.11 dev eth0

# 라우트 삭제
ip route del 10.244.1.0/24

# 기본 게이트웨이 설정
ip route add default via 192.168.1.1

# 특정 목적지의 라우트 확인
ip route get 10.244.1.5
# 출력: 10.244.1.5 via 192.168.1.11 dev eth0 src 192.168.1.10

# 블랙홀 라우트 (패킷 버림)
ip route add blackhole 10.99.0.0/24
```

#### 라우팅 우선순위

가장 구체적인(longest prefix match) 규칙이 우선합니다:

```bash
# 다음 라우팅 테이블에서 10.244.1.5로 가는 패킷은?
10.244.0.0/16 via 192.168.1.100 dev eth0
10.244.1.0/24 via 192.168.1.11 dev eth0   # ← 이 규칙 적용 (/24가 /16보다 구체적)
default via 192.168.1.1 dev eth0
```

#### IP 포워딩 활성화

Linux가 라우터처럼 동작하려면 IP 포워딩을 활성화해야 합니다:

```bash
# 현재 설정 확인
cat /proc/sys/net/ipv4/ip_forward
# 0 = 비활성화, 1 = 활성화

# 임시 활성화
echo 1 > /proc/sys/net/ipv4/ip_forward

# 영구 활성화 (/etc/sysctl.conf)
net.ipv4.ip_forward = 1

# 적용
sysctl -p
```

#### Kubernetes에서의 활용

**Cross-node Pod 통신**을 위한 라우팅:

```
Node 1 (192.168.1.10)                    Node 2 (192.168.1.11)
┌─────────────────────────┐              ┌─────────────────────────┐
│  Pod A: 10.244.0.5      │              │  Pod B: 10.244.1.5      │
│         │               │              │         │               │
│       cni0              │              │       cni0              │
│    10.244.0.1           │              │    10.244.1.1           │
│         │               │              │         │               │
│       eth0              │              │       eth0              │
│    192.168.1.10         │              │    192.168.1.11         │
└─────────│───────────────┘              └─────────│───────────────┘
          │                                        │
          └──────────── Network ───────────────────┘
```

Node 1의 라우팅 테이블:
```bash
10.244.0.0/24 dev cni0 scope link           # 로컬 Pod
10.244.1.0/24 via 192.168.1.11 dev eth0     # Node 2의 Pod
```

Node 2의 라우팅 테이블:
```bash
10.244.1.0/24 dev cni0 scope link           # 로컬 Pod
10.244.0.0/24 via 192.168.1.10 dev eth0     # Node 1의 Pod
```

이렇게 **각 노드가 다른 노드의 Pod 대역을 알고 있어야** Pod 간 통신이 가능합니다.

---

## Kubernetes에서의 활용

### 전체 아키텍처

```mermaid
flowchart TB
    subgraph Node1["Worker Node 1 (192.168.1.10)"]
        subgraph PodNS1["Pod Network NS"]
            pod1_eth0["eth0<br/>10.244.0.5"]
        end
        veth1["veth-xxx"]
        cni0_1["cni0 Bridge<br/>10.244.0.1/24"]
        iptables1["iptables<br/>(NAT, Filter)"]
        eth0_1["eth0<br/>192.168.1.10"]
        route1["Routing Table<br/>10.244.1.0/24 via .11<br/>10.244.2.0/24 via .12"]
        
        pod1_eth0 <--> veth1
        veth1 <--> cni0_1
        cni0_1 <--> iptables1
        iptables1 <--> route1
        route1 <--> eth0_1
    end
    
    subgraph Node2["Worker Node 2 (192.168.1.11)"]
        subgraph PodNS2["Pod Network NS"]
            pod2_eth0["eth0<br/>10.244.1.5"]
        end
        veth2["veth-yyy"]
        cni0_2["cni0 Bridge<br/>10.244.1.1/24"]
        eth0_2["eth0<br/>192.168.1.11"]
        
        pod2_eth0 <--> veth2
        veth2 <--> cni0_2
        cni0_2 <--> eth0_2
    end
    
    eth0_1 <-->|"Physical Network"| eth0_2
    
    style cni0_1 fill:#90EE90
    style cni0_2 fill:#90EE90
    style PodNS1 fill:#FFE4E1
    style PodNS2 fill:#E6E6FA
```

### Pod가 생성될 때 일어나는 일

1. **kubelet**이 컨테이너 런타임에 Pod 생성 요청
2. 컨테이너 런타임이 **새로운 network namespace 생성**
3. **CNI 플러그인** 호출:
   - veth pair 생성
   - 한 쪽을 Pod namespace에 `eth0`으로 배치
   - 다른 쪽을 호스트의 `cni0` 브리지에 연결
   - Pod에 IP 주소 할당
   - Pod 내부에 기본 라우트 설정

```bash
# CNI 설정 예시 (/etc/cni/net.d/10-bridge.conf)
{
    "cniVersion": "0.4.0",
    "name": "bridge",
    "type": "bridge",
    "bridge": "cni0",
    "isGateway": true,
    "ipMasq": true,
    "ipam": {
        "type": "host-local",
        "ranges": [
            [{"subnet": "10.244.0.0/24"}]
        ],
        "routes": [
            {"dst": "0.0.0.0/0"}
        ]
    }
}
```

### Service가 생성될 때 일어나는 일

1. **kube-proxy**가 Service와 Endpoints 감시
2. Service IP에 대한 **iptables 규칙 생성**:
   - DNAT으로 Service IP → Pod IP 변환
   - 여러 Pod가 있으면 확률적 로드 밸런싱

```bash
# ClusterIP Service 예시
# Service: my-service (10.96.100.50:80)
# Endpoints: 10.244.0.5:8080, 10.244.1.6:8080

# iptables 규칙 (단순화)
-A KUBE-SERVICES -d 10.96.100.50/32 -p tcp --dport 80 -j KUBE-SVC-XXXX
-A KUBE-SVC-XXXX -m statistic --mode random --probability 0.5 -j KUBE-SEP-AAAA
-A KUBE-SVC-XXXX -j KUBE-SEP-BBBB
-A KUBE-SEP-AAAA -p tcp -j DNAT --to-destination 10.244.0.5:8080
-A KUBE-SEP-BBBB -p tcp -j DNAT --to-destination 10.244.1.6:8080
```

---

## 실습 예제

### 실습 1: 두 네임스페이스를 veth로 연결하기

```bash
#!/bin/bash
# 네임스페이스 연결 실습

# 정리 (이전 실습 잔여물 제거)
ip netns del red 2>/dev/null
ip netns del blue 2>/dev/null

# 1. 네임스페이스 생성
ip netns add red
ip netns add blue

echo "✓ 네임스페이스 생성 완료"

# 2. veth pair 생성
ip link add veth-red type veth peer name veth-blue

echo "✓ veth pair 생성 완료"

# 3. 각 끝을 네임스페이스로 이동
ip link set veth-red netns red
ip link set veth-blue netns blue

echo "✓ veth를 네임스페이스로 이동 완료"

# 4. IP 주소 할당
ip netns exec red ip addr add 10.0.0.1/24 dev veth-red
ip netns exec blue ip addr add 10.0.0.2/24 dev veth-blue

echo "✓ IP 주소 할당 완료"

# 5. 인터페이스 활성화
ip netns exec red ip link set lo up
ip netns exec red ip link set veth-red up
ip netns exec blue ip link set lo up
ip netns exec blue ip link set veth-blue up

echo "✓ 인터페이스 활성화 완료"

# 6. 연결 테스트
echo ""
echo "=== 연결 테스트 ==="
ip netns exec red ping -c 3 10.0.0.2

# 7. 각 네임스페이스의 네트워크 설정 확인
echo ""
echo "=== red 네임스페이스 ==="
ip netns exec red ip addr show
ip netns exec red ip route show

echo ""
echo "=== blue 네임스페이스 ==="
ip netns exec blue ip addr show
ip netns exec blue ip route show
```

### 실습 2: 브리지로 여러 네임스페이스 연결하기

```bash
#!/bin/bash
# 브리지 실습 - Kubernetes의 cni0와 유사한 구조

# 정리
ip netns del container1 2>/dev/null
ip netns del container2 2>/dev/null
ip netns del container3 2>/dev/null
ip link del br0 2>/dev/null

# 1. 브리지 생성
ip link add name br0 type bridge
ip link set br0 up
ip addr add 10.244.0.1/24 dev br0

echo "✓ 브리지 생성: br0 (10.244.0.1/24)"

# 2. 세 개의 "컨테이너" (네임스페이스) 생성
for i in 1 2 3; do
    # 네임스페이스 생성
    ip netns add container$i
    
    # veth pair 생성
    ip link add veth$i type veth peer name eth0 netns container$i
    
    # 호스트 측 veth를 브리지에 연결
    ip link set veth$i master br0
    ip link set veth$i up
    
    # 컨테이너 내부 설정
    ip netns exec container$i ip link set lo up
    ip netns exec container$i ip link set eth0 up
    ip netns exec container$i ip addr add 10.244.0.$((i+1))/24 dev eth0
    ip netns exec container$i ip route add default via 10.244.0.1
    
    echo "✓ container$i 생성: 10.244.0.$((i+1))"
done

# 3. 컨테이너 간 통신 테스트
echo ""
echo "=== container1 → container2 통신 테스트 ==="
ip netns exec container1 ping -c 2 10.244.0.3

echo ""
echo "=== container1 → container3 통신 테스트 ==="
ip netns exec container1 ping -c 2 10.244.0.4

# 4. 브리지 정보 확인
echo ""
echo "=== 브리지 상태 ==="
bridge link show br0

echo ""
echo "=== MAC 주소 테이블 ==="
bridge fdb show br br0 | grep -v permanent
```

### 실습 3: iptables MASQUERADE 설정

```bash
#!/bin/bash
# Pod에서 외부로 나가는 트래픽 NAT 설정

# 이전 실습의 브리지가 있다고 가정

# 1. IP 포워딩 활성화
echo 1 > /proc/sys/net/ipv4/ip_forward
echo "✓ IP 포워딩 활성화"

# 2. MASQUERADE 규칙 추가
# 10.244.0.0/24에서 나가는 트래픽 중, 같은 대역이 아닌 목적지로 가는 것
iptables -t nat -A POSTROUTING -s 10.244.0.0/24 ! -d 10.244.0.0/16 -j MASQUERADE

echo "✓ MASQUERADE 규칙 추가"

# 3. 규칙 확인
echo ""
echo "=== NAT 테이블 POSTROUTING 체인 ==="
iptables -t nat -L POSTROUTING -n -v

# 4. container1에서 외부 통신 테스트 (인터넷 연결 필요)
echo ""
echo "=== container1에서 외부 DNS 조회 테스트 ==="
ip netns exec container1 ping -c 2 8.8.8.8 || echo "(외부 연결 없음 - 정상)"
```

### 실습 4: 수동 라우팅 테이블 구성

```bash
#!/bin/bash
# 다른 "노드"의 Pod 대역에 대한 라우팅 설정
# (실제로는 다른 노드가 필요하지만, 개념 이해를 위한 예시)

# 가정:
# - 현재 노드: 192.168.1.10, Pod 대역 10.244.0.0/24
# - Node 2: 192.168.1.11, Pod 대역 10.244.1.0/24
# - Node 3: 192.168.1.12, Pod 대역 10.244.2.0/24

echo "=== 현재 라우팅 테이블 ==="
ip route show

echo ""
echo "=== Node 2, Node 3의 Pod 대역 라우트 추가 ==="

# 다른 노드의 Pod 대역에 대한 라우트 추가
# (실제 환경에서는 해당 노드가 존재해야 함)
ip route add 10.244.1.0/24 via 192.168.1.11 dev eth0 2>/dev/null || echo "Node 2 라우트: 이미 존재하거나 게이트웨이 없음"
ip route add 10.244.2.0/24 via 192.168.1.12 dev eth0 2>/dev/null || echo "Node 3 라우트: 이미 존재하거나 게이트웨이 없음"

echo ""
echo "=== 특정 목적지의 라우트 확인 ==="
echo "10.244.0.5 (로컬 Pod):"
ip route get 10.244.0.5 2>/dev/null || echo "  라우트 없음"

echo "10.244.1.5 (Node 2 Pod):"
ip route get 10.244.1.5 2>/dev/null || echo "  라우트 없음"

echo "10.244.2.5 (Node 3 Pod):"
ip route get 10.244.2.5 2>/dev/null || echo "  라우트 없음"
```

---

## 더 깊이 알아보기

### 관련 튜토리얼 단계

| 개념 | 관련 Step | 설명 |
|------|----------|------|
| Network Namespace | Step 3 | containerd가 Pod용 namespace 생성 |
| veth pair | Step 3 | CNI가 Pod-Bridge 연결 생성 |
| Bridge | Step 3, 11 | cni0 브리지 설정 |
| iptables | Step 11 | MASQUERADE, Service 규칙 |
| Routing | Step 11 | 노드 간 Pod 라우팅 |

### 추가 학습 리소스

**공식 문서:**
- [Linux Network Namespaces](https://man7.org/linux/man-pages/man7/network_namespaces.7.html)
- [ip-netns 매뉴얼](https://man7.org/linux/man-pages/man8/ip-netns.8.html)
- [bridge 명령어](https://man7.org/linux/man-pages/man8/bridge.8.html)
- [iptables 튜토리얼](https://www.netfilter.org/documentation/HOWTO/packet-filtering-HOWTO.html)

**심화 주제:**
- eBPF와 XDP: 차세대 패킷 처리
- IPVS: 고성능 로드 밸런싱 (kube-proxy ipvs 모드)
- Calico/Cilium: 고급 CNI 플러그인의 네트워킹 구현
- WireGuard: 암호화된 Pod 네트워크 (Cilium WireGuard)

### 디버깅 도구

```bash
# 네트워크 상태 확인
ip link show                  # 모든 인터페이스
ip addr show                  # IP 주소
ip route show                 # 라우팅 테이블
ip netns list                 # 네임스페이스 목록

# 브리지 확인
bridge link show              # 브리지에 연결된 인터페이스
bridge fdb show               # MAC 주소 테이블

# iptables 확인
iptables -t nat -L -n -v      # NAT 규칙
iptables -L -n -v             # 필터 규칙
iptables-save                 # 모든 규칙 덤프

# 패킷 추적
tcpdump -i any -n             # 모든 인터페이스
tcpdump -i cni0 -n            # 특정 인터페이스

# 네임스페이스 내부에서 디버깅
nsenter --net=/var/run/netns/<name> bash
crictl inspect <container-id> | jq '.info.runtimeSpec.linux.namespaces'
```

---

## 용어 정리

| 용어 (영문) | 한글 표기 | 설명 |
|------------|----------|------|
| **Network Namespace** | 네트워크 네임스페이스 | 프로세스별로 격리된 네트워크 환경. 각각 독립된 인터페이스, 라우팅 테이블, iptables 규칙을 가짐 |
| **veth pair** | 가상 이더넷 페어 | 양 끝이 연결된 가상 이더넷 케이블. 한 쪽으로 들어간 패킷이 다른 쪽으로 나옴 |
| **Bridge** | 브리지 | 소프트웨어로 구현된 L2 스위치. MAC 주소를 학습하고 프레임을 전달 |
| **netfilter** | 넷필터 | Linux 커널의 패킷 처리 프레임워크. iptables의 백엔드 |
| **iptables** | 아이피테이블즈 | netfilter를 제어하는 사용자 공간 도구. 패킷 필터링, NAT 규칙 설정 |
| **Chain** | 체인 | iptables에서 규칙들의 집합. PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING |
| **DNAT** | 목적지 NAT | 패킷의 목적지 주소를 변경. Service IP → Pod IP 변환에 사용 |
| **SNAT** | 출발지 NAT | 패킷의 출발지 주소를 변경 |
| **MASQUERADE** | 마스커레이드 | 동적 SNAT. 나가는 인터페이스의 IP로 출발지 변경 |
| **Routing Table** | 라우팅 테이블 | 목적지 IP에 따라 패킷을 어디로 보낼지 결정하는 테이블 |
| **Default Gateway** | 기본 게이트웨이 | 라우팅 테이블에 없는 목적지로 가는 패킷의 기본 경로 |
| **Longest Prefix Match** | 최장 프리픽스 매칭 | 라우팅에서 가장 구체적인(서브넷이 작은) 규칙을 우선 적용하는 원칙 |
| **IP Forwarding** | IP 포워딩 | Linux가 라우터처럼 다른 인터페이스로 패킷을 전달하는 기능 |
| **CNI** | Container Network Interface | 컨테이너의 네트워크 설정을 위한 표준 인터페이스 |
| **FDB** | Forwarding Database | 브리지의 MAC 주소 테이블. 어떤 MAC이 어떤 포트에 있는지 기록 |
| **MTU** | Maximum Transmission Unit | 한 번에 전송할 수 있는 최대 패킷 크기 (기본 1500 bytes) |
| **Hook Point** | 훅 포인트 | netfilter에서 패킷을 가로챌 수 있는 지점 |
| **L2 Switching** | L2 스위칭 | MAC 주소 기반의 프레임 전달 (데이터 링크 계층) |
| **L3 Routing** | L3 라우팅 | IP 주소 기반의 패킷 전달 (네트워크 계층) |

---

**다음 단계**: 이 개념들을 바탕으로 [Step 3: 컨테이너 런타임 설치](../steps/03-container-runtime.md)에서 실제 CNI 설정을 진행합니다.
