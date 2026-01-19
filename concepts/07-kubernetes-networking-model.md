# Kubernetes 네트워킹 모델

## 이 문서를 읽어야 하는 시점

> **Step 11: Pod 네트워킹 라우팅 설정**을 진행하기 전에 읽으세요.
> 
> 이 문서는 Kubernetes 네트워킹의 핵심 개념을 다룹니다. PKI 다음으로 가장 혼란스러운 주제이지만, 이해하고 나면 클러스터의 모든 통신 문제를 디버깅할 수 있게 됩니다.

---

## 핵심 개념 (30초 요약)

```
┌─────────────────────────────────────────────────────────────────────┐
│  Kubernetes 네트워킹 = "모든 Pod는 하나의 거대한 평면 네트워크"       │
│                                                                     │
│  • Pod A → Pod B: NAT 없이 직접 통신 (IP 주소 그대로)                │
│  • Node → Pod: NAT 없이 직접 접근 가능                               │
│  • Pod 자신의 IP = 외부에서 보는 IP (일관성)                         │
│                                                                     │
│  이것을 가능하게 하는 것: CNI 플러그인 + kube-proxy                   │
└─────────────────────────────────────────────────────────────────────┘
```

**튜토리얼에서 사용하는 네트워크 대역:**
- **Cluster CIDR**: `10.200.0.0/16` (모든 Pod가 사용할 전체 범위)
- **Service CIDR**: `10.32.0.0/24` (ClusterIP 서비스용)
- **worker-0 Pod CIDR**: `10.200.1.0/24` (256개 Pod 수용)
- **worker-1 Pod CIDR**: `10.200.2.0/24` (256개 Pod 수용)

---

## Kubernetes 네트워킹 요구사항

Kubernetes는 컨테이너 네트워킹에 대해 세 가지 근본적인 요구사항을 정의합니다. 이 요구사항은 어떤 CNI 플러그인을 사용하든 반드시 충족되어야 합니다.

### 1. 모든 Pod는 NAT 없이 서로 통신 가능

```
전통적인 Docker 네트워킹 (NAT 사용):
┌────────────────────────────────────────────────────────────────┐
│  Container A (172.17.0.2) → NAT → Host IP → NAT → Container B  │
│                                                                │
│  문제점:                                                        │
│  • Container A가 보는 자신의 IP: 172.17.0.2                     │
│  • Container B가 보는 A의 IP: Host IP (예: 192.168.1.10)        │
│  • 포트 충돌 발생 가능                                          │
│  • 서비스 디스커버리 복잡                                        │
└────────────────────────────────────────────────────────────────┘

Kubernetes 네트워킹 (NAT 없음):
┌────────────────────────────────────────────────────────────────┐
│  Pod A (10.200.1.5) ────────────────────────→ Pod B (10.200.2.8)│
│                                                                │
│  장점:                                                          │
│  • Pod A가 보는 자신의 IP: 10.200.1.5                           │
│  • Pod B가 보는 A의 IP: 10.200.1.5 (동일!)                      │
│  • 포트 충돌 없음 (각 Pod는 독립적인 네트워크 네임스페이스)        │
│  • 서비스 디스커버리 단순화                                      │
└────────────────────────────────────────────────────────────────┘
```

**왜 NAT가 문제인가?**

NAT(Network Address Translation)는 내부 IP를 외부 IP로 변환합니다. 이는 여러 문제를 야기합니다:

1. **IP 불일치**: 애플리케이션이 자신의 IP를 다른 Pod에 알려줄 때, NAT된 IP가 아닌 내부 IP를 알려줌
2. **포트 매핑 복잡성**: 같은 포트를 사용하는 여러 컨테이너가 있으면 포트 충돌 발생
3. **디버깅 어려움**: 패킷 추적 시 IP가 중간에 변경되어 추적이 복잡

### 2. 모든 노드는 NAT 없이 모든 Pod와 통신 가능

```
┌─────────────────────────────────────────────────────────────────┐
│                        Control Plane Node                       │
│                        (192.168.1.10)                           │
│                              │                                  │
│                              │ NAT 없이 직접 통신               │
│                              ▼                                  │
│     ┌───────────────────────────────────────────────┐          │
│     │                                               │          │
│     ▼                                               ▼          │
│  Worker-0                                       Worker-1       │
│  (192.168.1.20)                                (192.168.1.21)  │
│  ┌─────────────┐                              ┌─────────────┐  │
│  │ Pod A       │                              │ Pod C       │  │
│  │ 10.200.1.5  │ ◄──────────────────────────► │ 10.200.2.8  │  │
│  └─────────────┘      노드 간에도 NAT 없음     └─────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

이 요구사항이 충족되면:
- kubelet이 Pod의 상태를 직접 확인 가능
- 로그 수집기가 모든 Pod에서 로그 수집 가능
- 모니터링 시스템이 모든 Pod 메트릭 수집 가능

### 3. Pod가 보는 자신의 IP = 다른 Pod가 보는 그 Pod의 IP

이것을 **IP 일관성(IP Consistency)** 또는 **IP 투명성(IP Transparency)**이라고 합니다.

```go
// Pod 내부에서 실행되는 애플리케이션 코드
func main() {
    // 자신의 IP 확인
    myIP := getOutboundIP() // 10.200.1.5
    
    // 이 IP를 다른 서비스에 등록
    registerWithDiscovery(myIP) // "나는 10.200.1.5에서 실행 중"
    
    // 다른 Pod가 이 IP로 접근하면 정확히 이 Pod에 도달해야 함
}
```

**왜 이것이 중요한가?**

1. **서비스 등록**: Pod가 서비스 레지스트리(etcd, Consul 등)에 자신을 등록할 때 정확한 IP 사용
2. **피어 디스커버리**: 분산 시스템(Kafka, Cassandra, Elasticsearch)에서 노드들이 서로를 찾을 때
3. **콜백 URL**: 웹훅이나 콜백을 등록할 때 정확한 주소 제공

```
예시: Kafka 클러스터 in Kubernetes
┌────────────────────────────────────────────────────────────────┐
│  Kafka Broker 0 (10.200.1.10)                                  │
│  • 자신의 advertised.listeners: 10.200.1.10:9092              │
│  • 클라이언트에게 이 주소 알려줌                                │
│                                                                │
│  만약 NAT가 있다면:                                            │
│  • Broker가 보는 자신의 IP: 172.17.0.5                         │
│  • 클라이언트가 172.17.0.5로 접속 시도 → 실패!                 │
└────────────────────────────────────────────────────────────────┘
```

---

## Pod-to-Pod 통신

Pod 간 통신은 두 가지 시나리오로 나뉩니다: 같은 노드 내 통신과 다른 노드 간 통신.

### 같은 노드 내 통신

같은 노드에 있는 Pod들은 Linux Bridge를 통해 L2(Layer 2, 데이터 링크 계층)에서 통신합니다.

```mermaid
flowchart TB
    subgraph worker0["Worker Node 0 (192.168.1.20)"]
        subgraph pod1["Pod A (10.200.1.5)"]
            eth0_1["eth0<br/>10.200.1.5"]
        end
        
        subgraph pod2["Pod B (10.200.1.6)"]
            eth0_2["eth0<br/>10.200.1.6"]
        end
        
        veth1["veth-pod-a"]
        veth2["veth-pod-b"]
        
        bridge["cni0 Bridge<br/>10.200.1.1/24"]
        
        eth0_1 --- veth1
        eth0_2 --- veth2
        veth1 --- bridge
        veth2 --- bridge
    end
    
    style bridge fill:#e1f5fe
    style pod1 fill:#fff3e0
    style pod2 fill:#fff3e0
```

#### 상세 동작 과정

**1단계: Pod 생성 시 네트워크 설정**

```bash
# CNI 플러그인이 Pod 생성 시 수행하는 작업 (개념적 설명)

# 1. 네트워크 네임스페이스 생성
ip netns add pod-a-netns

# 2. veth 페어 생성 (파이프처럼 연결된 가상 이더넷 인터페이스 쌍)
ip link add eth0 type veth peer name veth-pod-a

# 3. eth0을 Pod 네임스페이스로 이동
ip link set eth0 netns pod-a-netns

# 4. veth-pod-a를 브릿지에 연결
ip link set veth-pod-a master cni0

# 5. Pod 내부에서 IP 설정
ip netns exec pod-a-netns ip addr add 10.200.1.5/24 dev eth0
ip netns exec pod-a-netns ip link set eth0 up

# 6. 기본 게이트웨이 설정 (브릿지 IP)
ip netns exec pod-a-netns ip route add default via 10.200.1.1
```

**2단계: Pod A → Pod B 패킷 흐름**

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. Pod A가 Pod B (10.200.1.6)로 패킷 전송                          │
│     src: 10.200.1.5, dst: 10.200.1.6                               │
│                                                                     │
│  2. 같은 서브넷이므로 ARP로 MAC 주소 조회                           │
│     "10.200.1.6의 MAC 주소는?"                                     │
│                                                                     │
│  3. ARP 요청이 브릿지를 통해 모든 연결된 veth로 전파                 │
│                                                                     │
│  4. Pod B가 자신의 MAC 주소로 응답                                  │
│     "10.200.1.6 = aa:bb:cc:dd:ee:ff"                              │
│                                                                     │
│  5. Pod A가 Pod B의 MAC 주소로 프레임 전송                          │
│     eth0 → veth-pod-a → cni0(브릿지) → veth-pod-b → eth0           │
│                                                                     │
│  6. 브릿지가 MAC 주소 테이블로 목적지 포트 결정 (L2 스위칭)          │
└─────────────────────────────────────────────────────────────────────┘
```

**veth(Virtual Ethernet) 페어 이해하기:**

```
veth 페어는 양쪽이 연결된 파이프와 같습니다.
한쪽으로 들어간 패킷은 반드시 다른 쪽으로 나옵니다.

┌──────────────────────────────────────────────────────────────┐
│                                                              │
│   Pod Namespace              │         Host Namespace       │
│                              │                              │
│   ┌──────────┐              │         ┌──────────┐         │
│   │   eth0   │ ═════════════╪═════════│ veth-xxx │         │
│   └──────────┘   veth pair  │         └──────────┘         │
│                              │              │               │
│                              │              │               │
│                              │         ┌────▼────┐         │
│                              │         │  cni0   │         │
│                              │         │ (bridge)│         │
│                              │         └─────────┘         │
└──────────────────────────────────────────────────────────────┘
```

### 다른 노드 간 통신

다른 노드에 있는 Pod 간 통신은 L3(Layer 3, 네트워크 계층) 라우팅이 필요합니다. 이를 구현하는 방법은 여러 가지가 있습니다.

```mermaid
flowchart TB
    subgraph worker0["Worker-0 (192.168.1.20)"]
        pod_a["Pod A<br/>10.200.1.5"]
        bridge0["cni0 Bridge<br/>10.200.1.1/24"]
        eth0_w0["eth0<br/>192.168.1.20"]
        
        pod_a --> bridge0
        bridge0 --> eth0_w0
    end
    
    subgraph worker1["Worker-1 (192.168.1.21)"]
        pod_c["Pod C<br/>10.200.2.8"]
        bridge1["cni0 Bridge<br/>10.200.2.1/24"]
        eth0_w1["eth0<br/>192.168.1.21"]
        
        eth0_w1 --> bridge1
        bridge1 --> pod_c
    end
    
    subgraph network["물리 네트워크 / 라우터"]
        router["라우팅 테이블<br/>10.200.1.0/24 → 192.168.1.20<br/>10.200.2.0/24 → 192.168.1.21"]
    end
    
    eth0_w0 <--> router
    router <--> eth0_w1
    
    style router fill:#ffecb3
    style pod_a fill:#c8e6c9
    style pod_c fill:#c8e6c9
```

#### 튜토리얼의 라우팅 방식 (Static Routes)

Kubernetes the Hard Way 튜토리얼에서는 가장 단순한 방식인 **정적 라우팅(Static Routing)**을 사용합니다.

```bash
# Worker-0 (192.168.1.20)에서의 라우팅 테이블
$ ip route
default via 192.168.1.1 dev eth0
10.200.1.0/24 dev cni0 proto kernel scope link src 10.200.1.1  # 자신의 Pod 네트워크
10.200.2.0/24 via 192.168.1.21 dev eth0  # Worker-1의 Pod로 가려면 Worker-1로

# Worker-1 (192.168.1.21)에서의 라우팅 테이블
$ ip route
default via 192.168.1.1 dev eth0
10.200.1.0/24 via 192.168.1.20 dev eth0  # Worker-0의 Pod로 가려면 Worker-0으로
10.200.2.0/24 dev cni0 proto kernel scope link src 10.200.2.1  # 자신의 Pod 네트워크
```

**Step 11에서 이러한 라우트를 직접 설정합니다.**

#### 패킷 흐름 상세 (Pod A → Pod C)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Pod A (10.200.1.5) → Pod C (10.200.2.8) 패킷 전송                      │
│                                                                         │
│  1. Pod A 내부:                                                         │
│     • 목적지 10.200.2.8은 같은 서브넷(10.200.1.0/24)이 아님             │
│     • 기본 게이트웨이(10.200.1.1)로 전송                                │
│                                                                         │
│  2. cni0 브릿지 (10.200.1.1):                                          │
│     • 패킷 수신, 라우팅 테이블 조회                                     │
│     • 10.200.2.0/24 → 192.168.1.21 (Worker-1)                          │
│     • eth0으로 포워딩                                                   │
│                                                                         │
│  3. Worker-0 eth0:                                                      │
│     • ARP로 192.168.1.21의 MAC 주소 조회                               │
│     • 이더넷 프레임 전송                                                │
│     • src IP: 10.200.1.5 (NAT 없음!)                                   │
│     • dst IP: 10.200.2.8                                               │
│                                                                         │
│  4. Worker-1 eth0 (192.168.1.21):                                      │
│     • 패킷 수신 (목적지 IP가 자신이 아니므로 포워딩)                    │
│     • IP 포워딩이 활성화되어 있어야 함 (net.ipv4.ip_forward=1)          │
│     • 라우팅 테이블 조회: 10.200.2.0/24 → cni0                         │
│                                                                         │
│  5. Worker-1 cni0 브릿지:                                              │
│     • 10.200.2.8의 MAC 주소로 프레임 전송                              │
│     • veth를 통해 Pod C에 도달                                         │
│                                                                         │
│  6. Pod C:                                                              │
│     • src: 10.200.1.5, dst: 10.200.2.8 패킷 수신                       │
│     • 송신자가 10.200.1.5임을 정확히 알 수 있음 (NAT 없음의 장점)       │
└─────────────────────────────────────────────────────────────────────────┘
```

#### IP 포워딩 활성화

노드가 라우터 역할을 하려면 IP 포워딩이 활성화되어야 합니다:

```bash
# 현재 상태 확인
cat /proc/sys/net/ipv4/ip_forward
# 0 = 비활성화, 1 = 활성화

# 활성화 (일시적)
echo 1 > /proc/sys/net/ipv4/ip_forward

# 활성화 (영구적)
cat >> /etc/sysctl.conf << EOF
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl -p
```

---

## Pod-to-Service 통신

Pod IP는 Pod가 재시작되면 변경됩니다. 이 문제를 해결하기 위해 Kubernetes는 **Service** 추상화를 제공합니다.

### ClusterIP 동작 원리

ClusterIP는 가상 IP(Virtual IP, VIP)로, 실제로 어떤 네트워크 인터페이스에도 할당되지 않습니다. 대신 **iptables 규칙**이나 **IPVS**를 통해 구현됩니다.

```mermaid
flowchart TB
    subgraph client["클라이언트 Pod"]
        app["App Container"]
    end
    
    subgraph iptables["iptables/IPVS (각 노드)"]
        vip["ClusterIP<br/>10.32.0.10:80"]
        rules["DNAT 규칙"]
        
        vip --> rules
    end
    
    subgraph endpoints["실제 Pod Endpoints"]
        pod1["Pod 1<br/>10.200.1.5:8080"]
        pod2["Pod 2<br/>10.200.1.6:8080"]
        pod3["Pod 3<br/>10.200.2.7:8080"]
    end
    
    app -->|"요청: 10.32.0.10:80"| vip
    rules -->|"33% 확률"| pod1
    rules -->|"33% 확률"| pod2
    rules -->|"33% 확률"| pod3
    
    style vip fill:#e8eaf6
    style rules fill:#fff3e0
```

#### Service 예시

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app          # 이 레이블을 가진 Pod들을 찾음
  ports:
  - port: 80             # Service 포트
    targetPort: 8080     # Pod의 실제 포트
---
# 이 Service는 자동으로 ClusterIP를 할당받음 (예: 10.32.0.10)
# app=my-app 레이블을 가진 모든 Pod가 엔드포인트가 됨
```

#### kube-proxy의 역할

kube-proxy는 모든 노드에서 실행되며, Service의 ClusterIP로 들어오는 트래픽을 실제 Pod로 전달하는 규칙을 관리합니다.

```
┌─────────────────────────────────────────────────────────────────────┐
│  kube-proxy 동작 모드                                               │
│                                                                     │
│  1. iptables 모드 (기본값):                                         │
│     • iptables 규칙으로 DNAT 수행                                   │
│     • 확률 기반 로드밸런싱                                          │
│     • 장점: 안정적, 널리 사용됨                                     │
│     • 단점: 대규모 클러스터에서 성능 저하                            │
│                                                                     │
│  2. IPVS 모드:                                                      │
│     • Linux IPVS(IP Virtual Server) 사용                           │
│     • 해시 기반 로드밸런싱 (더 효율적)                              │
│     • 장점: 대규모 클러스터에서 뛰어난 성능                         │
│     • 단점: IPVS 커널 모듈 필요                                     │
│                                                                     │
│  3. nftables 모드 (Kubernetes 1.29+):                              │
│     • iptables의 후속 기술                                         │
│     • 더 나은 성능과 API                                           │
│                                                                     │
│  4. userspace 모드 (레거시):                                        │
│     • 사용자 공간에서 프록시 동작                                   │
│     • 성능 매우 낮음, 거의 사용되지 않음                            │
└─────────────────────────────────────────────────────────────────────┘
```

#### iptables 규칙 예시

```bash
# 실제 iptables 규칙 (간소화)
$ iptables -t nat -L KUBE-SERVICES -n

Chain KUBE-SERVICES
# my-service (10.32.0.10:80)로 가는 패킷을 KUBE-SVC-XXXX 체인으로
-A KUBE-SERVICES -d 10.32.0.10/32 -p tcp --dport 80 -j KUBE-SVC-XXXX

$ iptables -t nat -L KUBE-SVC-XXXX -n

Chain KUBE-SVC-XXXX
# 33% 확률로 첫 번째 Pod로 (statistic mode random)
-A KUBE-SVC-XXXX -m statistic --mode random --probability 0.33333 -j KUBE-SEP-AAA
# 50% 확률로 두 번째 Pod로 (남은 것 중 50% = 전체 33%)
-A KUBE-SVC-XXXX -m statistic --mode random --probability 0.50000 -j KUBE-SEP-BBB
# 나머지는 세 번째 Pod로
-A KUBE-SVC-XXXX -j KUBE-SEP-CCC

$ iptables -t nat -L KUBE-SEP-AAA -n

Chain KUBE-SEP-AAA
# DNAT: 목적지를 실제 Pod IP:포트로 변경
-A KUBE-SEP-AAA -p tcp -j DNAT --to-destination 10.200.1.5:8080
```

### Endpoint와 EndpointSlice

Service가 생성되면 Kubernetes는 해당 Service의 selector와 일치하는 모든 Pod의 IP:포트를 추적합니다.

#### Endpoint (레거시)

```yaml
# kubectl get endpoints my-service -o yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: my-service  # Service와 같은 이름
subsets:
- addresses:
  - ip: 10.200.1.5
    nodeName: worker-0
    targetRef:
      kind: Pod
      name: my-app-pod-1
  - ip: 10.200.1.6
    nodeName: worker-0
    targetRef:
      kind: Pod
      name: my-app-pod-2
  - ip: 10.200.2.7
    nodeName: worker-1
    targetRef:
      kind: Pod
      name: my-app-pod-3
  ports:
  - port: 8080
    protocol: TCP
```

#### EndpointSlice (권장, Kubernetes 1.21+)

대규모 클러스터에서 Endpoint 객체가 너무 커지는 문제를 해결합니다.

```yaml
# kubectl get endpointslices -l kubernetes.io/service-name=my-service
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: my-service-abc12
  labels:
    kubernetes.io/service-name: my-service
addressType: IPv4
endpoints:
- addresses:
  - 10.200.1.5
  conditions:
    ready: true
    serving: true
    terminating: false
  nodeName: worker-0
- addresses:
  - 10.200.1.6
  conditions:
    ready: true
  nodeName: worker-0
ports:
- port: 8080
  protocol: TCP
```

**EndpointSlice의 장점:**
- 하나의 EndpointSlice는 최대 100개의 엔드포인트만 포함 (조각화)
- 변경 시 전체가 아닌 해당 slice만 업데이트
- 토폴로지 인식 라우팅 지원

```mermaid
flowchart TB
    subgraph service["Service: my-service"]
        svc["ClusterIP: 10.32.0.10"]
    end
    
    subgraph slices["EndpointSlices"]
        slice1["EndpointSlice 1<br/>Pod 1-100"]
        slice2["EndpointSlice 2<br/>Pod 101-200"]
        slice3["EndpointSlice 3<br/>Pod 201-250"]
    end
    
    subgraph pods["Pods (app=my-app)"]
        p1["Pod 1"]
        p2["Pod 2"]
        p3["..."]
        p250["Pod 250"]
    end
    
    service --> slices
    slice1 --> p1
    slice1 --> p2
    slice3 --> p250
    
    style service fill:#e3f2fd
    style slices fill:#fff8e1
```

---

## 외부 트래픽

클러스터 외부에서 내부 Service로 접근하는 방법입니다.

### NodePort

모든 노드의 특정 포트로 들어오는 트래픽을 Service로 전달합니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-nodeport-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
  - port: 80           # ClusterIP에서의 포트
    targetPort: 8080   # Pod의 포트
    nodePort: 30080    # 모든 노드에서 열리는 포트 (30000-32767)
```

```mermaid
flowchart TB
    subgraph external["외부 클라이언트"]
        client["사용자<br/>브라우저"]
    end
    
    subgraph cluster["Kubernetes Cluster"]
        subgraph worker0["Worker-0<br/>192.168.1.20"]
            np0["NodePort<br/>:30080"]
            pod1["Pod 1<br/>10.200.1.5:8080"]
        end
        
        subgraph worker1["Worker-1<br/>192.168.1.21"]
            np1["NodePort<br/>:30080"]
            pod2["Pod 2<br/>10.200.2.7:8080"]
        end
    end
    
    client -->|"192.168.1.20:30080"| np0
    client -.->|"또는 192.168.1.21:30080"| np1
    
    np0 -->|"iptables DNAT"| pod1
    np0 -.->|"또는"| pod2
    np1 -->|"iptables DNAT"| pod1
    np1 -.->|"또는"| pod2
    
    style np0 fill:#ffccbc
    style np1 fill:#ffccbc
    style client fill:#c8e6c9
```

**NodePort 트래픽 흐름:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  외부 요청: 192.168.1.20:30080                                      │
│                                                                     │
│  1. Worker-0의 eth0으로 패킷 도착                                   │
│     dst: 192.168.1.20:30080                                        │
│                                                                     │
│  2. iptables PREROUTING 체인에서 KUBE-NODEPORTS로 점프              │
│                                                                     │
│  3. DNAT 수행: 목적지를 Pod IP:포트로 변경                          │
│     예: 10.200.2.7:8080 (Worker-1의 Pod가 선택될 수도 있음!)        │
│                                                                     │
│  4. 만약 다른 노드의 Pod가 선택되면:                                │
│     Worker-0 → Worker-1로 패킷 전달                                │
│                                                                     │
│  5. SNAT도 수행 (externalTrafficPolicy: Cluster일 때)               │
│     src IP가 노드 IP로 변경됨                                       │
│     이유: 응답이 같은 경로로 돌아가도록                             │
└─────────────────────────────────────────────────────────────────────┘
```

**externalTrafficPolicy 옵션:**

```yaml
spec:
  type: NodePort
  externalTrafficPolicy: Cluster  # 기본값
  # 또는
  externalTrafficPolicy: Local
```

| 정책 | 동작 | 장점 | 단점 |
|------|------|------|------|
| `Cluster` | 모든 노드의 모든 Pod로 분산 | 균등한 로드밸런싱 | 클라이언트 IP 손실 (SNAT), 추가 홉 |
| `Local` | 해당 노드의 Pod로만 전달 | 클라이언트 IP 보존, 홉 감소 | 불균등한 로드밸런싱, Pod 없는 노드는 거부 |

### LoadBalancer

클라우드 환경에서 외부 로드밸런서를 자동으로 프로비저닝합니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-loadbalancer-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

```mermaid
flowchart TB
    subgraph external["인터넷"]
        client["클라이언트"]
    end
    
    subgraph cloud["클라우드 프로바이더"]
        lb["External Load Balancer<br/>203.0.113.50:80<br/>(자동 프로비저닝)"]
    end
    
    subgraph cluster["Kubernetes Cluster"]
        subgraph worker0["Worker-0"]
            np0["NodePort :30080"]
            pod1["Pod 1"]
        end
        
        subgraph worker1["Worker-1"]
            np1["NodePort :30080"]
            pod2["Pod 2"]
        end
    end
    
    client -->|"203.0.113.50:80"| lb
    lb -->|"192.168.1.20:30080"| np0
    lb -->|"192.168.1.21:30080"| np1
    np0 --> pod1
    np0 -.-> pod2
    np1 --> pod1
    np1 -.-> pod2
    
    style lb fill:#bbdefb
    style client fill:#c8e6c9
```

**LoadBalancer Service 상태:**

```bash
$ kubectl get svc my-loadbalancer-service
NAME                      TYPE           CLUSTER-IP    EXTERNAL-IP     PORT(S)        AGE
my-loadbalancer-service   LoadBalancer   10.32.0.15    203.0.113.50    80:30080/TCP   5m

# EXTERNAL-IP가 <pending>이면 클라우드 로드밸런서 프로비저닝 중
# 온프레미스에서는 MetalLB 같은 솔루션 필요
```

### Ingress (개념)

Ingress는 L7(Layer 7, 애플리케이션 계층) 라우팅을 제공합니다. HTTP/HTTPS 트래픽을 호스트명이나 경로 기반으로 다른 Service로 라우팅합니다.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Ingress는 Service가 아닌 별도의 리소스입니다.                       │
│  Ingress Controller (nginx, traefik, istio 등)가 실제 동작 수행    │
│                                                                     │
│  요청 흐름:                                                         │
│  클라이언트 → LoadBalancer → Ingress Controller Pod                │
│            → (라우팅 규칙에 따라) → 적절한 Service → Pod            │
│                                                                     │
│  예시:                                                              │
│  • api.example.com → api-service                                   │
│  • www.example.com/shop → shop-service                             │
│  • www.example.com/blog → blog-service                             │
└─────────────────────────────────────────────────────────────────────┘
```

```yaml
# Ingress 예시 (참고용)
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
  - host: www.example.com
    http:
      paths:
      - path: /shop
        pathType: Prefix
        backend:
          service:
            name: shop-service
            port:
              number: 80
```

> **참고**: 이 튜토리얼에서는 Ingress를 다루지 않습니다. Ingress는 별도의 Ingress Controller 설치가 필요하며, 기본 네트워킹 이해 후 학습하는 것을 권장합니다.

---

## CNI 플러그인

CNI(Container Network Interface)는 컨테이너 네트워킹을 위한 표준 인터페이스입니다. 다양한 CNI 플러그인이 있으며, 각각 다른 방식으로 Kubernetes 네트워킹 요구사항을 충족합니다.

### Bridge (튜토리얼 사용)

가장 단순한 CNI 플러그인으로, Linux Bridge를 사용해 같은 노드의 Pod들을 연결합니다.

```mermaid
flowchart TB
    subgraph worker["Worker Node"]
        subgraph pods["Pods"]
            pod1["Pod 1<br/>10.200.1.5"]
            pod2["Pod 2<br/>10.200.1.6"]
            pod3["Pod 3<br/>10.200.1.7"]
        end
        
        bridge["cni0 (Linux Bridge)<br/>10.200.1.1/24"]
        
        eth0["eth0 (Physical)<br/>192.168.1.20"]
        
        pod1 ---|veth| bridge
        pod2 ---|veth| bridge
        pod3 ---|veth| bridge
        bridge --- eth0
    end
    
    external["다른 노드/외부"]
    eth0 --- external
    
    style bridge fill:#e1f5fe
    style pods fill:#fff3e0
```

**튜토리얼의 Bridge CNI 설정:**

```json
{
  "cniVersion": "1.0.0",
  "name": "bridge",
  "type": "bridge",
  "bridge": "cni0",
  "isGateway": true,
  "ipMasq": true,
  "ipam": {
    "type": "host-local",
    "ranges": [
      [{"subnet": "10.200.1.0/24"}]
    ],
    "routes": [
      {"dst": "0.0.0.0/0"}
    ]
  }
}
```

**각 옵션 설명:**

| 옵션 | 값 | 설명 |
|------|-----|------|
| `type` | `bridge` | Bridge CNI 플러그인 사용 |
| `bridge` | `cni0` | 생성할 브릿지 이름 |
| `isGateway` | `true` | 브릿지에 IP 할당하여 게이트웨이 역할 |
| `ipMasq` | `true` | 외부로 나가는 트래픽에 MASQUERADE(SNAT) |
| `ipam.type` | `host-local` | 로컬 파일로 IP 할당 관리 |
| `ipam.ranges` | `10.200.1.0/24` | 이 노드에서 사용할 Pod CIDR |

**Bridge CNI의 특징:**

```
장점:
• 매우 단순하고 이해하기 쉬움
• 추가 컴포넌트 불필요
• 디버깅 용이 (표준 Linux 도구 사용)
• 학습 목적에 최적

단점:
• 노드 간 통신을 위한 추가 설정 필요 (라우팅)
• 대규모 클러스터에서 라우팅 테이블 관리 어려움
• 네트워크 정책(Network Policy) 미지원
• 클라우드 환경에서 자동 라우팅 설정 불가
```

### Flannel (VXLAN 오버레이)

Flannel은 오버레이 네트워크를 구성하여 노드 간 Pod 통신을 가능하게 합니다. 가장 널리 사용되는 방식은 VXLAN입니다.

```mermaid
flowchart TB
    subgraph worker0["Worker-0"]
        pod_a["Pod A<br/>10.200.1.5"]
        bridge0["cni0"]
        flannel0["flannel.1<br/>(VTEP)"]
        eth0_0["eth0"]
        
        pod_a --> bridge0
        bridge0 --> flannel0
        flannel0 --> eth0_0
    end
    
    subgraph worker1["Worker-1"]
        pod_b["Pod B<br/>10.200.2.8"]
        bridge1["cni0"]
        flannel1["flannel.1<br/>(VTEP)"]
        eth0_1["eth0"]
        
        eth0_1 --> flannel1
        flannel1 --> bridge1
        bridge1 --> pod_b
    end
    
    subgraph underlay["물리 네트워크 (Underlay)"]
        network["UDP 포트 8472로<br/>VXLAN 캡슐화된 패킷 전송"]
    end
    
    eth0_0 <-->|"VXLAN 터널"| network
    network <-->|"VXLAN 터널"| eth0_1
    
    style flannel0 fill:#dcedc8
    style flannel1 fill:#dcedc8
    style network fill:#fff9c4
```

**VXLAN(Virtual Extensible LAN) 동작:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  VXLAN은 L2 프레임을 UDP 패킷 안에 캡슐화합니다.                     │
│                                                                     │
│  원본 패킷:                                                         │
│  ┌─────────────────────────────────────────────────────┐           │
│  │ Ethernet │ IP (10.200.1.5→10.200.2.8) │ TCP │ Data │           │
│  └─────────────────────────────────────────────────────┘           │
│                                                                     │
│  VXLAN 캡슐화 후:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐│
│  │ Outer    │ Outer IP           │ UDP   │ VXLAN │ 원본 패킷     ││
│  │ Ethernet │ (노드1→노드2)       │ :8472 │ Header│              ││
│  └────────────────────────────────────────────────────────────────┘│
│                                                                     │
│  VTEP (VXLAN Tunnel EndPoint):                                     │
│  • flannel.1 인터페이스가 VTEP 역할                                │
│  • 캡슐화/역캡슐화 수행                                            │
└─────────────────────────────────────────────────────────────────────┘
```

**Flannel의 특징:**

```
장점:
• 설정이 매우 간단 (DaemonSet으로 배포)
• 물리 네트워크 변경 불필요
• 대부분의 환경에서 동작
• VXLAN, host-gw, WireGuard 등 다양한 백엔드 지원

단점:
• VXLAN 오버헤드로 인한 성능 저하 (~10%)
• MTU 감소 (VXLAN 헤더 50바이트)
• 네트워크 정책 미지원 (Canal로 해결 가능)
• 암호화 미지원 (기본값)
```

### Calico (BGP 라우팅)

Calico는 BGP(Border Gateway Protocol)를 사용해 노드 간 라우팅 정보를 교환합니다. 오버레이 없이 네이티브 라우팅을 사용할 수 있습니다.

```mermaid
flowchart TB
    subgraph worker0["Worker-0"]
        pod_a["Pod A<br/>10.200.1.5"]
        cali0["cali-xxx<br/>(veth)"]
        bird0["BIRD<br/>(BGP daemon)"]
        eth0_0["eth0"]
        
        pod_a --> cali0
        cali0 --> eth0_0
        bird0 -.->|"라우트 관리"| eth0_0
    end
    
    subgraph worker1["Worker-1"]
        pod_b["Pod B<br/>10.200.2.8"]
        cali1["cali-xxx<br/>(veth)"]
        bird1["BIRD<br/>(BGP daemon)"]
        eth0_1["eth0"]
        
        eth0_1 --> cali1
        cali1 --> pod_b
        bird1 -.->|"라우트 관리"| eth0_1
    end
    
    subgraph bgp["BGP Peering"]
        exchange["라우트 정보 교환<br/>10.200.1.0/24 via Worker-0<br/>10.200.2.0/24 via Worker-1"]
    end
    
    bird0 <-->|"BGP"| exchange
    exchange <-->|"BGP"| bird1
    
    eth0_0 <-->|"네이티브 라우팅"| eth0_1
    
    style bird0 fill:#ffccbc
    style bird1 fill:#ffccbc
    style exchange fill:#d1c4e9
```

**Calico의 네트워크 모드:**

| 모드 | 설명 | 사용 환경 |
|------|------|-----------|
| BGP (Full Mesh) | 모든 노드가 서로 BGP 피어링 | 소규모 클러스터 |
| BGP (Route Reflector) | 일부 노드가 라우트 리플렉터 역할 | 대규모 클러스터 |
| VXLAN | 오버레이 네트워크 | BGP 불가능한 환경 |
| IP-in-IP | IP 패킷 캡슐화 | 서브넷 간 통신 필요 시 |

**Calico의 특징:**

```
장점:
• 뛰어난 성능 (오버레이 없는 네이티브 라우팅)
• 강력한 네트워크 정책 지원
• 다양한 배포 옵션 (BGP, VXLAN, IP-in-IP)
• WireGuard 암호화 지원
• 대규모 클러스터 지원

단점:
• BGP 사용 시 네트워크 지식 필요
• 설정 복잡도 상대적으로 높음
• 일부 클라우드 환경에서 BGP 제한
```

### Cilium (eBPF)

Cilium은 eBPF(extended Berkeley Packet Filter)를 사용해 커널 수준에서 네트워킹을 처리합니다. 가장 현대적인 접근 방식입니다.

```mermaid
flowchart TB
    subgraph kernel["Linux Kernel"]
        ebpf["eBPF Programs"]
        
        subgraph hooks["eBPF Hooks"]
            tc["TC (Traffic Control)"]
            xdp["XDP (eXpress Data Path)"]
            sock["Socket Operations"]
        end
        
        ebpf --> hooks
    end
    
    subgraph userspace["User Space"]
        cilium["Cilium Agent"]
        hubble["Hubble<br/>(관찰성)"]
        
        cilium -->|"eBPF 로드"| ebpf
        ebpf -->|"이벤트"| hubble
    end
    
    subgraph pods["Pods"]
        pod1["Pod 1"]
        pod2["Pod 2"]
    end
    
    pods <-->|"eBPF 처리"| hooks
    
    style ebpf fill:#e1bee7
    style hooks fill:#f3e5f5
    style hubble fill:#b2dfdb
```

**eBPF의 장점:**

```
┌─────────────────────────────────────────────────────────────────────┐
│  전통적인 네트워킹 (iptables):                                      │
│  패킷 → netfilter → 수많은 규칙 순차 검사 → 느림                   │
│                                                                     │
│  eBPF 네트워킹:                                                     │
│  패킷 → eBPF 프로그램 (JIT 컴파일됨) → 빠름                        │
│                                                                     │
│  추가 기능:                                                         │
│  • kube-proxy 대체 (eBPF로 Service 처리)                           │
│  • L7 정책 (HTTP, gRPC, Kafka 등)                                  │
│  • 관찰성 (Hubble)                                                  │
│  • 서비스 메시 (sidecar 없는 mTLS)                                 │
└─────────────────────────────────────────────────────────────────────┘
```

**Cilium의 특징:**

```
장점:
• 뛰어난 성능 (eBPF 기반)
• kube-proxy 대체 가능
• L7 네트워크 정책
• 내장된 관찰성 (Hubble)
• 서비스 메시 기능 내장

단점:
• 최신 커널 필요 (5.4+ 권장)
• 학습 곡선이 가파름
• 리소스 사용량 상대적으로 높음
```

### CNI 플러그인 비교 요약

| 기능 | Bridge | Flannel | Calico | Cilium |
|------|--------|---------|--------|--------|
| **네트워킹 방식** | L2 Bridge | VXLAN/host-gw | BGP/VXLAN | eBPF |
| **네트워크 정책** | ❌ | ❌ (Canal로 가능) | ✅ L3/L4 | ✅ L3/L4/L7 |
| **성능** | 높음 | 중간 | 높음 | 매우 높음 |
| **설정 복잡도** | 낮음 | 낮음 | 중간 | 중간~높음 |
| **관찰성** | 기본 | 기본 | 기본 | 뛰어남 (Hubble) |
| **학습 목적** | ✅ 최적 | ✅ 좋음 | ✅ 좋음 | 고급 |
| **프로덕션** | ❌ | ✅ | ✅ | ✅ |

---

## CIDR 계획

CIDR(Classless Inter-Domain Routing) 계획은 클러스터 설계에서 매우 중요합니다. 잘못된 계획은 나중에 IP 고갈이나 라우팅 충돌을 야기합니다.

### 세 가지 CIDR 영역

```mermaid
flowchart TB
    subgraph cluster_cidr["Cluster CIDR: 10.200.0.0/16"]
        subgraph node0["Worker-0 Pod CIDR: 10.200.1.0/24"]
            pod1["Pod: 10.200.1.5"]
            pod2["Pod: 10.200.1.6"]
        end
        
        subgraph node1["Worker-1 Pod CIDR: 10.200.2.0/24"]
            pod3["Pod: 10.200.2.8"]
            pod4["Pod: 10.200.2.9"]
        end
        
        subgraph nodeN["Worker-N Pod CIDR: 10.200.N.0/24"]
            podN["Pod: 10.200.N.x"]
        end
    end
    
    subgraph service_cidr["Service CIDR: 10.32.0.0/24"]
        svc1["ClusterIP: 10.32.0.1<br/>(kubernetes)"]
        svc2["ClusterIP: 10.32.0.10<br/>(my-service)"]
        svc3["ClusterIP: 10.32.0.x"]
    end
    
    style cluster_cidr fill:#e3f2fd
    style service_cidr fill:#fff3e0
```

### 1. Cluster CIDR (Pod Network)

**튜토리얼 설정: `10.200.0.0/16`**

모든 Pod IP가 이 범위에서 할당됩니다.

```
10.200.0.0/16 분석:
• 전체 IP 범위: 10.200.0.0 ~ 10.200.255.255
• 총 IP 수: 65,536개 (2^16)
• /24 서브넷 수: 256개 (각 노드에 하나씩 할당 가능)
• 노드당 Pod 수: 254개 (브로드캐스트, 네트워크, 게이트웨이 제외)
```

**controller-manager 설정:**

```bash
# kube-controller-manager 옵션
--cluster-cidr=10.200.0.0/16       # 전체 Pod CIDR
--node-cidr-mask-size=24           # 각 노드에 /24 할당
```

### 2. Service CIDR

**튜토리얼 설정: `10.32.0.0/24`**

ClusterIP Service에 할당되는 가상 IP 범위입니다.

```
10.32.0.0/24 분석:
• 전체 IP 범위: 10.32.0.0 ~ 10.32.0.255
• 총 IP 수: 256개
• 예약된 IP:
  - 10.32.0.1: kubernetes API Service (항상 첫 번째)
  - 10.32.0.10: kube-dns/CoreDNS Service (일반적으로)
• 사용 가능한 Service 수: ~253개
```

**kube-apiserver 설정:**

```bash
# kube-apiserver 옵션
--service-cluster-ip-range=10.32.0.0/24
```

### 3. Node Pod CIDR

각 노드에 할당되는 Pod CIDR입니다.

**튜토리얼 설정:**
- worker-0: `10.200.1.0/24`
- worker-1: `10.200.2.0/24`

```bash
# kubelet 옵션
--pod-cidr=10.200.1.0/24  # worker-0
--pod-cidr=10.200.2.0/24  # worker-1
```

### CIDR 계획 시 주의사항

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. 기존 네트워크와 충돌 방지                                        │
│     • 회사 내부망: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16       │
│     • 클라우드 VPC: 해당 리전의 기본 CIDR 확인                      │
│                                                                     │
│  2. 충분한 여유 확보                                                │
│     • Pod CIDR: 예상 최대 Pod 수의 2배 이상                         │
│     • Service CIDR: 예상 Service 수의 2배 이상                      │
│     • Node당 CIDR: 노드당 최대 Pod 수 고려                          │
│                                                                     │
│  3. 라우팅 가능성 확인                                              │
│     • Pod CIDR이 물리 네트워크에서 라우팅 가능한지                  │
│     • BGP 사용 시 AS 번호 충돌 확인                                │
│                                                                     │
│  4. RFC 1918 사설 IP 사용 권장                                      │
│     • 10.0.0.0/8                                                    │
│     • 172.16.0.0/12                                                 │
│     • 192.168.0.0/16                                                │
└─────────────────────────────────────────────────────────────────────┘
```

### 확장 시 고려사항

```
현재 튜토리얼 구성:
• Cluster CIDR: 10.200.0.0/16 (256개 노드 가능)
• 각 노드: /24 (254개 Pod)

확장 예시:
• 노드 100개 클러스터 → 25,400개 Pod 가능
• 노드 256개 클러스터 → 65,024개 Pod 가능

대규모 클러스터:
• Cluster CIDR: 10.0.0.0/8 (16M개 IP)
• Node mask: /23 (510개 Pod/노드) 또는 /22 (1022개 Pod/노드)
```

---

## 전체 Kubernetes 네트워크 아키텍처

지금까지 배운 모든 개념을 종합한 전체 아키텍처입니다.

```mermaid
flowchart TB
    subgraph external["외부 네트워크"]
        client["클라이언트"]
        lb["Load Balancer<br/>(선택)"]
    end
    
    subgraph cluster["Kubernetes Cluster"]
        subgraph control["Control Plane (192.168.1.10)"]
            api["kube-apiserver"]
            cm["controller-manager"]
            sched["scheduler"]
            etcd["etcd"]
        end
        
        subgraph worker0["Worker-0 (192.168.1.20)"]
            subgraph pods0["Pods (10.200.1.0/24)"]
                poda["Pod A<br/>10.200.1.5"]
                podb["Pod B<br/>10.200.1.6"]
            end
            kubelet0["kubelet"]
            proxy0["kube-proxy"]
            cni0["CNI (cni0 bridge)"]
        end
        
        subgraph worker1["Worker-1 (192.168.1.21)"]
            subgraph pods1["Pods (10.200.2.0/24)"]
                podc["Pod C<br/>10.200.2.8"]
            end
            kubelet1["kubelet"]
            proxy1["kube-proxy"]
            cni1["CNI (cni0 bridge)"]
        end
        
        subgraph services["Services (10.32.0.0/24)"]
            svc_k8s["kubernetes<br/>10.32.0.1"]
            svc_dns["kube-dns<br/>10.32.0.10"]
            svc_app["my-service<br/>10.32.0.50"]
        end
    end
    
    client --> lb
    lb --> worker0
    lb --> worker1
    
    poda <-->|"L2 Bridge"| podb
    poda <-->|"L3 Routing"| podc
    
    proxy0 -.->|"iptables"| svc_app
    proxy1 -.->|"iptables"| svc_app
    svc_app -.->|"Endpoints"| poda
    svc_app -.->|"Endpoints"| podc
    
    kubelet0 --> api
    kubelet1 --> api
    
    style services fill:#fff3e0
    style pods0 fill:#e8f5e9
    style pods1 fill:#e8f5e9
    style control fill:#e3f2fd
```

---

## 튜토리얼 연결

### Step 11에서 설정하는 내용

Step 11: Pod 네트워킹 라우팅에서 이 문서의 개념이 직접 적용됩니다.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Step 11에서 수행하는 작업:                                         │
│                                                                     │
│  1. CNI 설정 파일 생성                                              │
│     • /etc/cni/net.d/10-bridge.conf                                │
│     • Bridge CNI 플러그인 설정                                      │
│     • 각 노드별 Pod CIDR 지정                                       │
│                                                                     │
│  2. 노드 간 라우팅 설정                                             │
│     • 각 노드에서 다른 노드의 Pod CIDR로 가는 라우트 추가           │
│     • ip route add 10.200.X.0/24 via 192.168.1.X                   │
│                                                                     │
│  3. IP 포워딩 활성화                                                │
│     • net.ipv4.ip_forward = 1                                      │
│     • 노드가 라우터 역할을 할 수 있도록                             │
└─────────────────────────────────────────────────────────────────────┘
```

### Bridge CNI 설정 이해하기

Step 11에서 생성하는 CNI 설정 파일입니다:

```json
// worker-0의 /etc/cni/net.d/10-bridge.conf
{
  "cniVersion": "1.0.0",
  "name": "bridge",
  "type": "bridge",           // ← Bridge CNI 플러그인 사용
  "bridge": "cni0",           // ← 브릿지 인터페이스 이름
  "isGateway": true,          // ← 브릿지가 게이트웨이 역할
  "ipMasq": true,             // ← 외부 통신 시 SNAT
  "ipam": {
    "type": "host-local",     // ← 로컬에서 IP 관리
    "ranges": [
      [{"subnet": "10.200.1.0/24"}]  // ← 이 노드의 Pod CIDR
    ],
    "routes": [
      {"dst": "0.0.0.0/0"}    // ← 기본 라우트
    ]
  }
}
```

**각 설정의 의미:**

| 설정 | 이 문서 섹션 | 역할 |
|------|-------------|------|
| `type: bridge` | Pod-to-Pod 통신 (같은 노드) | L2 스위칭 제공 |
| `isGateway: true` | Pod-to-Pod 통신 (다른 노드) | L3 라우팅 가능 |
| `ipMasq: true` | 외부 트래픽 | Pod → 외부 통신 |
| `ipam.ranges` | CIDR 계획 | 노드별 IP 범위 |

### 검증 방법

Step 11 완료 후 다음 명령으로 네트워킹을 검증할 수 있습니다:

```bash
# 1. 브릿지 확인
ip link show cni0
brctl show cni0  # 또는 bridge link show

# 2. Pod IP 확인
kubectl get pods -o wide

# 3. 라우팅 테이블 확인
ip route | grep 10.200

# 4. Pod 간 통신 테스트
kubectl exec -it pod-a -- ping 10.200.2.8

# 5. Service 통신 테스트
kubectl exec -it pod-a -- curl 10.32.0.50:80
```

---

## 더 깊이 알아보기

### 공식 문서
- [Kubernetes Networking Model](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [Services, Load Balancing, and Networking](https://kubernetes.io/docs/concepts/services-networking/)
- [CNI Specification](https://www.cni.dev/docs/spec/)

### 심화 주제
- **Network Policy**: Pod 간 트래픽 제어 (방화벽 규칙)
- **Service Mesh**: Istio, Linkerd (L7 트래픽 관리)
- **IPv6**: 듀얼스택 네트워킹
- **Multus CNI**: 다중 네트워크 인터페이스

### 디버깅 도구
- `tcpdump`: 패킷 캡처
- `wireshark`: 패킷 분석
- `netstat` / `ss`: 연결 상태 확인
- `iptables-save`: iptables 규칙 덤프
- `conntrack`: 연결 추적 확인

---

## 용어 정리

| 용어 | 영문 | 설명 |
|------|------|------|
| 가상 이더넷 | veth (Virtual Ethernet) | 쌍으로 생성되는 가상 네트워크 인터페이스. 한쪽으로 들어간 패킷이 다른 쪽으로 나옴 |
| 브릿지 | Bridge | L2 스위치 역할을 하는 가상 네트워크 장치. 같은 브릿지에 연결된 인터페이스 간 통신 가능 |
| 네트워크 네임스페이스 | Network Namespace | 격리된 네트워크 스택. 각 Pod는 자신만의 네임스페이스를 가짐 |
| CIDR | Classless Inter-Domain Routing | IP 주소 범위를 표현하는 방식. 예: 10.0.0.0/8 |
| NAT | Network Address Translation | IP 주소를 다른 주소로 변환. SNAT(Source), DNAT(Destination) |
| VXLAN | Virtual Extensible LAN | UDP로 L2 프레임을 캡슐화하는 오버레이 기술 |
| BGP | Border Gateway Protocol | 자율 시스템 간 라우팅 정보를 교환하는 프로토콜 |
| eBPF | extended Berkeley Packet Filter | 커널 내에서 샌드박스된 프로그램을 실행하는 기술 |
| CNI | Container Network Interface | 컨테이너 네트워킹을 위한 표준 인터페이스 |
| IPAM | IP Address Management | IP 주소 할당 및 관리 |
| VTEP | VXLAN Tunnel EndPoint | VXLAN 캡슐화/역캡슐화를 수행하는 종단점 |
| ClusterIP | - | Kubernetes Service의 기본 타입. 클러스터 내부에서만 접근 가능한 가상 IP |
| NodePort | - | 모든 노드의 특정 포트로 Service를 노출 |
| Endpoint | - | Service가 트래픽을 전달할 실제 Pod IP:포트 목록 |
| EndpointSlice | - | 대규모 Endpoint를 여러 조각으로 나눈 것 |
| kube-proxy | - | Service의 가상 IP를 실제 Pod로 전달하는 규칙을 관리하는 컴포넌트 |
| L2/L3/L7 | Layer 2/3/7 | OSI 모델의 계층. L2(데이터링크), L3(네트워크), L7(애플리케이션) |
| MTU | Maximum Transmission Unit | 네트워크에서 전송 가능한 최대 패킷 크기 |
| 오버레이 네트워크 | Overlay Network | 물리 네트워크 위에 구축된 가상 네트워크 |

---

## 요약

```
┌─────────────────────────────────────────────────────────────────────┐
│  Kubernetes 네트워킹의 핵심                                         │
│                                                                     │
│  1. 세 가지 요구사항                                                │
│     • Pod ↔ Pod: NAT 없이 통신                                     │
│     • Node ↔ Pod: NAT 없이 통신                                    │
│     • IP 일관성: Pod 내부/외부에서 보는 IP 동일                     │
│                                                                     │
│  2. 통신 계층                                                       │
│     • 같은 노드: L2 Bridge로 직접 연결                             │
│     • 다른 노드: L3 라우팅 (정적/BGP/오버레이)                      │
│     • Service: kube-proxy + iptables/IPVS                          │
│                                                                     │
│  3. CNI 플러그인 선택                                               │
│     • 학습: Bridge (이 튜토리얼)                                    │
│     • 간단한 프로덕션: Flannel                                      │
│     • 네트워크 정책 필요: Calico                                    │
│     • 최고 성능/관찰성: Cilium                                      │
│                                                                     │
│  4. CIDR 계획                                                       │
│     • Cluster CIDR: 모든 Pod (10.200.0.0/16)                       │
│     • Service CIDR: 모든 Service (10.32.0.0/24)                    │
│     • Node Pod CIDR: 노드별 Pod (10.200.X.0/24)                    │
│                                                                     │
│  Step 11에서 Bridge CNI와 정적 라우팅을 직접 설정합니다.            │
└─────────────────────────────────────────────────────────────────────┘
```

---

*이 문서는 Kubernetes the Hard Way 튜토리얼의 일부입니다.*
*다음: [08-etcd-클러스터.md](./08-etcd-cluster.md)*
