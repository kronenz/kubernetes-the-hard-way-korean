# Kubernetes 노드 아키텍처

## 이 문서를 읽어야 하는 시점

> **Step 9를 진행하기 전에 읽으세요.**
> 
> 이 문서는 Kubernetes 워커 노드의 핵심 구성 요소인 kubelet, 컨테이너 런타임(containerd), kube-proxy가 어떻게 협력하여 Pod를 실행하고 네트워크를 구성하는지 설명합니다. Step 9에서 실제로 이 컴포넌트들을 설정할 때 각 옵션의 의미를 이해하는 데 필수적인 배경 지식입니다.

---

## 핵심 개념 (30초 요약)

| 컴포넌트 | 역할 | 비유 |
|---------|------|------|
| **kubelet** | Pod 생명주기 관리자 | 현장 감독 - API 서버의 지시를 받아 컨테이너 실행 |
| **CRI** | 컨테이너 런타임 표준 인터페이스 | 통역사 - kubelet과 containerd 사이의 공용어 |
| **CNI** | 컨테이너 네트워크 표준 인터페이스 | 네트워크 기사 - Pod에 IP 할당하고 라우팅 설정 |
| **kube-proxy** | Service 트래픽 라우팅 | 교통 경찰 - Service IP로 오는 요청을 실제 Pod로 전달 |

```mermaid
flowchart TB
    subgraph ControlPlane["컨트롤 플레인"]
        API[API Server]
    end
    
    subgraph WorkerNode["워커 노드"]
        kubelet["kubelet<br/>(Pod 관리자)"]
        kube-proxy["kube-proxy<br/>(Service 라우팅)"]
        
        subgraph ContainerStack["컨테이너 스택"]
            CRI["CRI 인터페이스"]
            containerd["containerd<br/>(컨테이너 런타임)"]
            runc["runc<br/>(OCI 런타임)"]
        end
        
        subgraph NetworkStack["네트워크 스택"]
            CNI["CNI 인터페이스"]
            CNIPlugin["CNI 플러그인<br/>(bridge, host-local)"]
            iptables["iptables/IPVS"]
        end
        
        subgraph Pods["실행 중인 Pod들"]
            Pod1["Pod A<br/>10.200.1.10"]
            Pod2["Pod B<br/>10.200.1.11"]
        end
    end
    
    API <-->|"Watch/Status"| kubelet
    API <-->|"Watch Services<br/>& Endpoints"| kube-proxy
    
    kubelet -->|"gRPC"| CRI
    CRI --> containerd
    containerd --> runc
    runc --> Pod1
    runc --> Pod2
    
    kubelet -->|"실행 파일 호출"| CNI
    CNI --> CNIPlugin
    CNIPlugin --> Pod1
    CNIPlugin --> Pod2
    
    kube-proxy --> iptables
    iptables -.->|"NAT 규칙"| Pod1
    iptables -.->|"NAT 규칙"| Pod2
    
    style kubelet fill:#4a9eff,color:#fff
    style kube-proxy fill:#ff9f4a,color:#fff
    style containerd fill:#575757,color:#fff
    style CNIPlugin fill:#50c878,color:#fff
```

---

## kubelet

### 역할과 책임

kubelet은 **모든 워커 노드에서 실행되는 에이전트**로, Kubernetes 클러스터에서 가장 중요한 노드 컴포넌트입니다. 컨트롤 플레인과 워커 노드 사이의 **브릿지** 역할을 하며, 실제로 컨테이너를 실행하고 관리하는 모든 작업을 담당합니다.

#### 핵심 책임

```
┌─────────────────────────────────────────────────────────────────┐
│                        kubelet의 책임                            │
├─────────────────────────────────────────────────────────────────┤
│  1. Pod 생명주기 관리                                            │
│     - PodSpec에 따라 컨테이너 생성/시작/중지/삭제                  │
│     - 컨테이너 상태 모니터링 및 재시작                             │
│                                                                 │
│  2. 노드 상태 보고                                               │
│     - 노드의 리소스 상태(CPU, 메모리, 디스크) 보고                 │
│     - 노드 조건(Ready, MemoryPressure 등) 업데이트                │
│                                                                 │
│  3. 리소스 관리                                                  │
│     - cgroups를 통한 컨테이너 리소스 제한                         │
│     - 가비지 컬렉션(미사용 이미지/컨테이너 정리)                    │
│                                                                 │
│  4. 볼륨 마운트                                                  │
│     - Pod에 필요한 볼륨 마운트/언마운트                            │
│     - CSI(Container Storage Interface) 드라이버와 통신           │
│                                                                 │
│  5. 헬스 체크                                                    │
│     - livenessProbe, readinessProbe, startupProbe 실행          │
│     - 프로브 결과에 따른 컨테이너 재시작 또는 트래픽 차단           │
└─────────────────────────────────────────────────────────────────┘
```

#### kubelet의 입력 소스

kubelet은 여러 소스에서 PodSpec을 받아 처리할 수 있습니다:

| 소스 | 설명 | 사용 사례 |
|------|------|----------|
| **API Server** | 가장 일반적인 소스. Watch 메커니즘으로 변경 감지 | 일반 클러스터 운영 |
| **Static Pod 디렉토리** | 로컬 파일 시스템의 YAML 파일 | 컨트롤 플레인 컴포넌트 실행 |
| **HTTP 엔드포인트** | 원격 URL에서 PodSpec 가져오기 | 특수 프로비저닝 시나리오 |

```yaml
# Static Pod 예시: /etc/kubernetes/manifests/etcd.yaml
# kubelet이 이 디렉토리를 감시하여 자동으로 Pod 생성
apiVersion: v1
kind: Pod
metadata:
  name: etcd
  namespace: kube-system
spec:
  containers:
  - name: etcd
    image: registry.k8s.io/etcd:3.5.9-0
    # ...
```

### Pod 생명주기 관리

kubelet은 PodSpec을 받으면 복잡한 동기화(Sync) 루프를 통해 실제 상태를 원하는 상태로 맞춥니다.

```mermaid
sequenceDiagram
    participant API as API Server
    participant K as kubelet
    participant CRI as CRI (containerd)
    participant CNI as CNI Plugin
    
    Note over API,CNI: Pod 생성 흐름
    
    API->>K: Pod 스펙 전달 (Watch)
    K->>K: Admission 체크<br/>(리소스, 노드 셀렉터 등)
    
    rect rgb(240, 248, 255)
        Note over K,CNI: Pod Sandbox 생성
        K->>CRI: RunPodSandbox()
        CRI->>CRI: pause 컨테이너 생성
        CRI->>CNI: CNI ADD 호출
        CNI->>CNI: 네트워크 네임스페이스 설정<br/>IP 할당, 라우팅 규칙 추가
        CNI-->>CRI: IP 주소 반환
        CRI-->>K: Sandbox ID 반환
    end
    
    rect rgb(255, 248, 240)
        Note over K,CRI: Init 컨테이너 실행 (순차적)
        K->>CRI: PullImage() - init 컨테이너 이미지
        CRI-->>K: 이미지 다운로드 완료
        K->>CRI: CreateContainer() + StartContainer()
        CRI-->>K: 컨테이너 완료 대기
        K->>K: Init 컨테이너 종료 확인
    end
    
    rect rgb(240, 255, 240)
        Note over K,CRI: 메인 컨테이너 실행 (병렬)
        K->>CRI: PullImage() - 앱 컨테이너 이미지
        K->>CRI: CreateContainer() + StartContainer()
        CRI-->>K: 컨테이너 시작됨
    end
    
    K->>K: Probe 시작<br/>(liveness, readiness, startup)
    K->>API: Pod 상태 업데이트 (Running)
```

#### Pod 상태 전이

```
Pending ──────────────────────────────────────────────────────► Running
   │                                                                │
   │ 스케줄링됨, 이미지 풀링 중,                                      │
   │ Init 컨테이너 실행 중                                           │
   │                                                                │
   │                                                                ▼
   │                                                           Succeeded
   │                                                           (정상 종료)
   │                                                                │
   │                                                                ▼
   └──────────────────────────────────────────────────────────► Failed
                                                               (비정상 종료)
```

#### Probe 종류와 동작

```yaml
# 프로브 설정 예시
containers:
- name: app
  image: myapp:v1
  
  # 컨테이너가 시작되었는지 확인 (다른 프로브보다 먼저 실행)
  startupProbe:
    httpGet:
      path: /healthz
      port: 8080
    failureThreshold: 30    # 30번 실패까지 허용
    periodSeconds: 10       # 10초마다 체크
    # 최대 300초(5분) 동안 시작 대기
    
  # 컨테이너가 살아있는지 확인 (실패 시 재시작)
  livenessProbe:
    httpGet:
      path: /healthz
      port: 8080
    initialDelaySeconds: 0  # startupProbe 성공 후 바로 시작
    periodSeconds: 10
    failureThreshold: 3     # 3번 연속 실패 시 재시작
    
  # 트래픽 받을 준비가 되었는지 확인 (실패 시 Service에서 제외)
  readinessProbe:
    httpGet:
      path: /ready
      port: 8080
    periodSeconds: 5
    failureThreshold: 3
```

### Node 상태 보고

kubelet은 주기적으로 노드의 상태를 API Server에 보고합니다. 이 정보는 스케줄러가 Pod 배치를 결정하는 데 사용됩니다.

#### Node Conditions

| Condition | True일 때 의미 | kubelet 동작 |
|-----------|---------------|-------------|
| **Ready** | 노드가 Pod를 실행할 준비가 됨 | 정상 운영 |
| **MemoryPressure** | 메모리 부족 | Pod Eviction 시작 |
| **DiskPressure** | 디스크 부족 | 이미지 GC, Pod Eviction |
| **PIDPressure** | PID 부족 | 새 Pod 생성 거부 |
| **NetworkUnavailable** | 네트워크 설정 안됨 | CNI 플러그인 문제 |

```bash
# 노드 상태 확인
kubectl describe node worker-0

# 출력 예시
Conditions:
  Type             Status  Reason                       Message
  ----             ------  ------                       -------
  MemoryPressure   False   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure     False   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure      False   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready            True    KubeletReady                 kubelet is posting ready status
```

#### Heartbeat 메커니즘

kubelet은 두 가지 방식으로 "살아있음"을 알립니다:

1. **Node Status 업데이트**: 기본 10초마다 (변경 시) 또는 5분마다 (강제)
2. **Lease 객체 업데이트**: 기본 10초마다 갱신 (kube-node-lease 네임스페이스)

```yaml
# Lease 객체 예시
apiVersion: coordination.k8s.io/v1
kind: Lease
metadata:
  name: worker-0
  namespace: kube-node-lease
spec:
  holderIdentity: worker-0
  leaseDurationSeconds: 40
  renewTime: "2024-01-15T10:30:00Z"
```

Lease가 갱신되지 않으면 Node Controller가 노드를 **NotReady** 상태로 변경하고, 일정 시간 후 Pod를 다른 노드로 재스케줄링합니다.

### 설정 옵션 (KubeletConfiguration)

kubelet은 명령줄 플래그 대신 **KubeletConfiguration** 파일로 설정하는 것이 권장됩니다.

```yaml
# /var/lib/kubelet/kubelet-config.yaml (튜토리얼 Step 9에서 사용)
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

# === 클러스터 연결 설정 ===
clusterDomain: "cluster.local"          # DNS 도메인
clusterDNS:
  - "10.32.0.10"                         # CoreDNS Service IP

# === 인증/인가 설정 ===
authentication:
  anonymous:
    enabled: false                       # 익명 접근 비활성화
  webhook:
    enabled: true                        # API Server를 통한 인증
  x509:
    clientCAFile: "/var/lib/kubelet/ca.pem"  # 클라이언트 인증서 CA

authorization:
  mode: Webhook                          # API Server를 통한 인가

# === TLS 설정 ===
tlsCertFile: "/var/lib/kubelet/kubelet.pem"
tlsPrivateKeyFile: "/var/lib/kubelet/kubelet-key.pem"

# === Pod 관련 설정 ===
podCIDR: "10.200.1.0/24"                 # 이 노드에 할당된 Pod CIDR
                                         # worker-0: 10.200.1.0/24
                                         # worker-1: 10.200.2.0/24

# === 런타임 설정 ===
containerRuntimeEndpoint: "unix:///var/run/containerd/containerd.sock"
                                         # containerd 소켓 경로

# === 리소스 관리 ===
cgroupDriver: systemd                    # systemd와 cgroup 드라이버 일치
resolvConf: "/run/systemd/resolve/resolv.conf"
                                         # systemd-resolved 사용 시

# === 보안 설정 ===
serverTLSBootstrap: true                 # TLS 인증서 자동 갱신
rotateCertificates: true                 # 인증서 자동 로테이션

# === 상태 보고 ===
nodeStatusUpdateFrequency: 10s           # 노드 상태 업데이트 주기
nodeStatusReportFrequency: 5m            # 변경 없어도 강제 보고 주기
```

#### 주요 설정 항목 설명

```
┌────────────────────────────────────────────────────────────────────────┐
│                    kubelet 설정 카테고리별 설명                          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  [클러스터 연결]                                                        │
│  ├─ clusterDNS: Pod가 사용할 DNS 서버 (CoreDNS Service IP)              │
│  └─ clusterDomain: 클러스터 내부 DNS 도메인 (예: svc.cluster.local)      │
│                                                                        │
│  [인증/인가]                                                            │
│  ├─ authentication.webhook: API Server에 인증 위임                      │
│  ├─ authorization.mode: Webhook = API Server에 인가 위임                │
│  └─ x509.clientCAFile: 클라이언트 인증서 검증용 CA                       │
│                                                                        │
│  [컨테이너 런타임]                                                       │
│  ├─ containerRuntimeEndpoint: CRI 소켓 경로                             │
│  │   - containerd: unix:///var/run/containerd/containerd.sock          │
│  │   - CRI-O: unix:///var/run/crio/crio.sock                           │
│  └─ cgroupDriver: 반드시 컨테이너 런타임과 일치해야 함                    │
│                                                                        │
│  [네트워킹]                                                             │
│  ├─ podCIDR: 이 노드에서 Pod에 할당할 IP 대역                            │
│  └─ resolvConf: Pod의 /etc/resolv.conf 기반 파일                        │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

---

## CRI (Container Runtime Interface)

### CRI가 필요한 이유

Kubernetes 초기에는 Docker가 유일한 컨테이너 런타임이었고, kubelet에 Docker 코드가 직접 내장되어 있었습니다. 하지만 다양한 런타임(rkt, containerd, CRI-O)이 등장하면서, kubelet을 **런타임 독립적**으로 만들 필요가 생겼습니다.

```
                         과거 (Docker 직접 통합)
┌─────────────┐          ┌─────────────┐
│   kubelet   │ ──────── │   Docker    │
│ (Docker     │          │             │
│  코드 내장) │          └─────────────┘
└─────────────┘

                         현재 (CRI 인터페이스)
┌─────────────┐          ┌─────────────┐
│   kubelet   │          │ containerd  │
│             │ ───CRI──▶│             │
│             │          ├─────────────┤
│             │          │   CRI-O     │
│             │          └─────────────┘
└─────────────┘
  런타임 코드 없음          어떤 CRI 호환 런타임이든 사용 가능
```

### 인터페이스 구조

CRI는 **gRPC** 프로토콜을 사용하며, 두 개의 주요 서비스로 구성됩니다:

```mermaid
flowchart LR
    subgraph kubelet["kubelet"]
        PLEG["PLEG<br/>(Pod Lifecycle<br/>Event Generator)"]
        SyncLoop["Sync Loop"]
    end
    
    subgraph CRI["CRI gRPC 인터페이스"]
        RS["RuntimeService<br/>(컨테이너/Pod 관리)"]
        IS["ImageService<br/>(이미지 관리)"]
    end
    
    subgraph Runtime["컨테이너 런타임 (containerd)"]
        CRIPlugin["CRI Plugin"]
        Snapshotter["Snapshotter<br/>(이미지 레이어)"]
        TaskService["Task Service<br/>(컨테이너 실행)"]
    end
    
    SyncLoop --> RS
    SyncLoop --> IS
    PLEG --> RS
    
    RS --> CRIPlugin
    IS --> CRIPlugin
    CRIPlugin --> Snapshotter
    CRIPlugin --> TaskService
    
    style RS fill:#4a9eff,color:#fff
    style IS fill:#50c878,color:#fff
```

#### RuntimeService 주요 메서드

```protobuf
// runtime.proto (간략화)
service RuntimeService {
    // === Pod Sandbox 관리 ===
    // Sandbox = Pod의 네트워크/IPC 네임스페이스 (pause 컨테이너)
    rpc RunPodSandbox(RunPodSandboxRequest) returns (RunPodSandboxResponse);
    rpc StopPodSandbox(StopPodSandboxRequest) returns (StopPodSandboxResponse);
    rpc RemovePodSandbox(RemovePodSandboxRequest) returns (RemovePodSandboxResponse);
    rpc PodSandboxStatus(PodSandboxStatusRequest) returns (PodSandboxStatusResponse);
    rpc ListPodSandbox(ListPodSandboxRequest) returns (ListPodSandboxResponse);
    
    // === 컨테이너 관리 ===
    rpc CreateContainer(CreateContainerRequest) returns (CreateContainerResponse);
    rpc StartContainer(StartContainerRequest) returns (StartContainerResponse);
    rpc StopContainer(StopContainerRequest) returns (StopContainerResponse);
    rpc RemoveContainer(RemoveContainerRequest) returns (RemoveContainerResponse);
    rpc ListContainers(ListContainersRequest) returns (ListContainersResponse);
    rpc ContainerStatus(ContainerStatusRequest) returns (ContainerStatusResponse);
    
    // === 컨테이너 상호작용 ===
    rpc ExecSync(ExecSyncRequest) returns (ExecSyncResponse);
    rpc Exec(ExecRequest) returns (ExecResponse);              // kubectl exec
    rpc Attach(AttachRequest) returns (AttachResponse);        // kubectl attach
    rpc PortForward(PortForwardRequest) returns (PortForwardResponse);  // kubectl port-forward
}
```

#### ImageService 주요 메서드

```protobuf
service ImageService {
    rpc ListImages(ListImagesRequest) returns (ListImagesResponse);
    rpc ImageStatus(ImageStatusRequest) returns (ImageStatusResponse);
    rpc PullImage(PullImageRequest) returns (PullImageResponse);
    rpc RemoveImage(RemoveImageRequest) returns (RemoveImageResponse);
    rpc ImageFsInfo(ImageFsInfoRequest) returns (ImageFsInfoResponse);
}
```

### Pod Sandbox 개념

CRI에서 가장 중요한 개념 중 하나가 **Pod Sandbox**입니다. 이것은 Pod 내 모든 컨테이너가 공유하는 격리 환경입니다.

```
┌─────────────────────────────────────────────────────────────┐
│                      Pod Sandbox                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              공유 네임스페이스                          │  │
│  │  - Network Namespace (IP 주소, 포트 공유)              │  │
│  │  - IPC Namespace (프로세스 간 통신)                    │  │
│  │  - (선택적) PID Namespace                             │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   pause    │  │    app     │  │  sidecar   │            │
│  │ 컨테이너   │  │  컨테이너   │  │  컨테이너   │            │
│  │            │  │            │  │            │            │
│  │ (네임스페이스│  │ 실제 애플   │  │ 로깅/프록시 │            │
│  │  홀더 역할) │  │ 리케이션    │  │   등       │            │
│  └────────────┘  └────────────┘  └────────────┘            │
│                                                             │
│  Pod IP: 10.200.1.10                                       │
│  모든 컨테이너가 localhost로 서로 통신 가능                   │
└─────────────────────────────────────────────────────────────┘
```

**pause 컨테이너의 역할:**
1. 네트워크 네임스페이스를 생성하고 유지
2. 앱 컨테이너가 재시작되어도 네임스페이스 유지
3. 좀비 프로세스 수거 (PID 1 역할)
4. 리소스 사용량 최소 (~1MB 메모리)

### containerd의 CRI 구현

containerd는 CRI 플러그인을 내장하고 있어 별도 설치 없이 Kubernetes와 통합됩니다.

```toml
# /etc/containerd/config.toml (튜토리얼에서 사용)
version = 2

[plugins]
  [plugins."io.containerd.grpc.v1.cri"]
    # Sandbox (pause) 이미지 설정
    sandbox_image = "registry.k8s.io/pause:3.9"
    
    [plugins."io.containerd.grpc.v1.cri".cni]
      # CNI 설정 경로
      bin_dir = "/opt/cni/bin"
      conf_dir = "/etc/cni/net.d"
    
    [plugins."io.containerd.grpc.v1.cri".containerd]
      # 기본 런타임 설정
      default_runtime_name = "runc"
      
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]
        [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
          runtime_type = "io.containerd.runc.v2"
          
          [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
            # systemd cgroup 드라이버 사용
            SystemdCgroup = true
```

#### CRI 호출 흐름 상세

```mermaid
sequenceDiagram
    participant K as kubelet
    participant CRI as containerd<br/>(CRI Plugin)
    participant CNI as CNI Plugin
    participant R as runc
    participant C as Container
    
    Note over K,C: 1. Pod Sandbox 생성
    K->>CRI: RunPodSandbox(PodSandboxConfig)
    CRI->>CRI: pause 이미지 확인/풀
    CRI->>R: runc create (pause 컨테이너)
    R->>C: 네임스페이스 생성
    CRI->>CNI: CNI ADD (네트워크 설정)
    CNI-->>CRI: IP: 10.200.1.10
    CRI-->>K: SandboxID: abc123
    
    Note over K,C: 2. 이미지 풀
    K->>CRI: PullImage(nginx:latest)
    CRI->>CRI: 레지스트리에서 다운로드
    CRI->>CRI: 레이어 언팩
    CRI-->>K: ImageRef: sha256:...
    
    Note over K,C: 3. 컨테이너 생성 및 시작
    K->>CRI: CreateContainer(SandboxID, ContainerConfig)
    CRI->>CRI: 컨테이너 번들 준비
    CRI-->>K: ContainerID: xyz789
    
    K->>CRI: StartContainer(ContainerID)
    CRI->>R: runc start
    R->>C: 프로세스 실행
    CRI-->>K: 성공
```

#### crictl 도구 사용

**crictl**은 CRI 호환 런타임을 디버깅하기 위한 CLI 도구입니다:

```bash
# Pod Sandbox 목록
sudo crictl pods
# POD ID              CREATED             STATE    NAME                    NAMESPACE
# abc123def456        2 hours ago         Ready    nginx-6799fc88d8-xyz    default

# 컨테이너 목록
sudo crictl ps
# CONTAINER ID        IMAGE               CREATED             STATE     NAME      POD ID
# xyz789abc123        nginx:latest        2 hours ago         Running   nginx     abc123def456

# 이미지 목록
sudo crictl images
# IMAGE                     TAG                 IMAGE ID            SIZE
# nginx                     latest              sha256:abc123...    142MB
# registry.k8s.io/pause     3.9                 sha256:def456...    744kB

# 컨테이너 로그
sudo crictl logs xyz789abc123

# Pod 상태 상세
sudo crictl inspectp abc123def456
```

---

## CNI (Container Network Interface)

### CNI가 필요한 이유

컨테이너는 기본적으로 호스트와 격리된 네트워크 네임스페이스에서 실행됩니다. CNI는 이 컨테이너에 **네트워크 연결성을 부여**하는 표준 방법을 정의합니다.

```
CNI 없이:                              CNI 있으면:
┌──────────────┐                      ┌──────────────┐
│  Container   │                      │  Container   │
│              │                      │ IP: 10.200.1.10 │
│ (네트워크    │                      │              │
│  격리됨)     │                      │   ┌─────┐   │
│              │                      │   │ eth0│───┼──► 다른 Pod, Service,
└──────────────┘                      │   └─────┘   │     외부 네트워크
  외부 통신 불가                       └──────────────┘
```

### CNI 스펙 개요

CNI 스펙은 매우 단순합니다:

1. **실행 파일**: 네트워크 설정을 수행하는 바이너리
2. **설정 파일**: JSON 형식의 네트워크 구성
3. **환경 변수**: 실행 시 전달되는 컨텍스트 정보

#### CNI 명령어

| 명령어 | 설명 |
|--------|------|
| `ADD` | 컨테이너를 네트워크에 추가 (IP 할당, 라우팅 설정) |
| `DEL` | 컨테이너를 네트워크에서 제거 (정리) |
| `CHECK` | 네트워크 설정이 올바른지 확인 |
| `VERSION` | 플러그인 버전 정보 반환 |

#### CNI 환경 변수

```bash
# CNI 플러그인 호출 시 설정되는 환경 변수
CNI_COMMAND=ADD                           # 명령어
CNI_CONTAINERID=abc123def456              # 컨테이너 ID
CNI_NETNS=/var/run/netns/cni-xyz789       # 네트워크 네임스페이스 경로
CNI_IFNAME=eth0                           # 생성할 인터페이스 이름
CNI_PATH=/opt/cni/bin                     # CNI 플러그인 바이너리 경로
```

### 플러그인 체인

CNI의 강력한 기능 중 하나는 **플러그인 체이닝**입니다. 여러 플러그인을 순차적으로 실행하여 복잡한 네트워크 설정을 구성할 수 있습니다.

```json
// /etc/cni/net.d/10-bridge.conflist (튜토리얼에서 사용)
{
  "cniVersion": "1.0.0",
  "name": "bridge",
  "plugins": [
    {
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
    },
    {
      "type": "portmap",
      "capabilities": {"portMappings": true}
    },
    {
      "type": "bandwidth",
      "capabilities": {"bandwidth": true}
    }
  ]
}
```

```mermaid
flowchart LR
    subgraph PluginChain["플러그인 체인 실행 순서"]
        direction LR
        P1["1. bridge<br/>───────<br/>veth 생성<br/>브릿지 연결"]
        P2["2. host-local<br/>(IPAM)<br/>───────<br/>IP 할당"]
        P3["3. portmap<br/>───────<br/>포트 매핑"]
        P4["4. bandwidth<br/>───────<br/>대역폭 제한"]
    end
    
    P1 --> P2 --> P3 --> P4
    
    style P1 fill:#4a9eff,color:#fff
    style P2 fill:#50c878,color:#fff
    style P3 fill:#ff9f4a,color:#fff
    style P4 fill:#9f4aff,color:#fff
```

#### 주요 CNI 플러그인 설명

| 플러그인 | 종류 | 설명 |
|----------|------|------|
| **bridge** | Main | Linux 브릿지 생성, veth pair로 컨테이너 연결 |
| **host-local** | IPAM | 로컬 파일 기반 IP 주소 관리 |
| **portmap** | Meta | hostPort를 위한 iptables DNAT 규칙 생성 |
| **bandwidth** | Meta | tc(traffic control)로 대역폭 제한 |
| **loopback** | Main | lo 인터페이스 설정 |
| **ptp** | Main | Point-to-Point 연결 (브릿지 없이) |

### kubelet과 CNI의 상호작용

```mermaid
sequenceDiagram
    participant K as kubelet
    participant CRI as containerd<br/>(CRI Plugin)
    participant CNI as CNI Plugin<br/>(bridge)
    participant IPAM as IPAM Plugin<br/>(host-local)
    participant NS as Network<br/>Namespace
    
    Note over K,NS: Pod Sandbox 생성 시 CNI 호출
    
    K->>CRI: RunPodSandbox()
    CRI->>CRI: 네트워크 네임스페이스 생성
    CRI->>CRI: /etc/cni/net.d/ 에서 설정 로드
    
    rect rgb(240, 248, 255)
        Note over CRI,NS: CNI ADD 실행
        CRI->>CNI: bridge ADD<br/>(stdin: config, env: CNI_*)
        CNI->>NS: veth pair 생성<br/>(host: vethXXX, pod: eth0)
        CNI->>NS: eth0을 네임스페이스로 이동
        CNI->>CNI: vethXXX를 cni0 브릿지에 연결
        CNI->>IPAM: host-local IPAM 호출
        IPAM->>IPAM: /var/lib/cni/networks/bridge/<br/>에서 다음 IP 할당
        IPAM-->>CNI: IP: 10.200.1.10/24, GW: 10.200.1.1
        CNI->>NS: eth0에 IP 설정
        CNI->>NS: 기본 라우트 설정 (via 10.200.1.1)
        CNI-->>CRI: 성공, IP 정보 반환
    end
    
    CRI-->>K: SandboxID, IP: 10.200.1.10
```

#### bridge 플러그인이 생성하는 네트워크 구조

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           워커 노드 (worker-0)                           │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                        cni0 (Linux Bridge)                        │  │
│  │                         10.200.1.1/24                             │  │
│  │     ┌────────┐  ┌────────┐  ┌────────┐                           │  │
│  │     │veth001 │  │veth002 │  │veth003 │                           │  │
│  │     └────┬───┘  └────┬───┘  └────┬───┘                           │  │
│  └──────────┼───────────┼───────────┼───────────────────────────────┘  │
│             │           │           │                                   │
│  ┌──────────┴───┐ ┌─────┴──────┐ ┌──┴───────────┐                      │
│  │   Pod A      │ │   Pod B    │ │    Pod C     │                      │
│  │  ┌───────┐   │ │  ┌──────┐  │ │  ┌───────┐   │                      │
│  │  │ eth0  │   │ │  │ eth0 │  │ │  │ eth0  │   │                      │
│  │  │.1.10  │   │ │  │.1.11 │  │ │  │.1.12  │   │                      │
│  │  └───────┘   │ │  └──────┘  │ │  └───────┘   │                      │
│  └──────────────┘ └────────────┘ └──────────────┘                      │
│                                                                         │
│  eth0 (호스트 인터페이스) ───────────────────────► 외부 네트워크         │
│  192.168.1.10                                                          │
│                                                                         │
│  라우팅 테이블:                                                         │
│  10.200.1.0/24 → cni0                                                  │
│  10.200.2.0/24 → 192.168.1.11 (worker-1)  # 다른 노드의 Pod CIDR       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### IP 할당 추적 (host-local IPAM)

```bash
# host-local IPAM이 IP 할당 정보를 저장하는 위치
/var/lib/cni/networks/bridge/
├── 10.200.1.10    # 내용: 컨테이너 ID
├── 10.200.1.11
├── 10.200.1.12
├── last_reserved_ip.0    # 마지막으로 할당된 IP
└── lock                  # 동시성 제어용 락 파일
```

---

## kube-proxy

### 역할과 개념

kube-proxy는 **Kubernetes Service의 네트워크 규칙**을 각 노드에 구현하는 컴포넌트입니다. Service의 ClusterIP(가상 IP)로 오는 트래픽을 실제 Pod IP로 라우팅합니다.

```
                        Service 추상화
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│    Client Pod                    Service                     │
│    ──────────            ────────────────────                │
│                          Name: my-service                    │
│    요청:                 ClusterIP: 10.32.0.100              │
│    10.32.0.100:80        Port: 80                            │
│                          TargetPort: 8080                    │
│         │                                                    │
│         │                                                    │
│         │            kube-proxy가 구현                        │
│         ▼            ────────────────────                    │
│    ┌────────────────────────────────────┐                    │
│    │        NAT (iptables/IPVS)         │                    │
│    │                                    │                    │
│    │  10.32.0.100:80 ──┬──► 10.200.1.10:8080  (Pod A)       │
│    │                   ├──► 10.200.1.11:8080  (Pod B)       │
│    │                   └──► 10.200.2.20:8080  (Pod C)       │
│    │                                    │                    │
│    │        로드 밸런싱 (랜덤)           │                    │
│    └────────────────────────────────────┘                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### kube-proxy 동작 모드

| 모드 | 구현 방식 | 특징 |
|------|----------|------|
| **iptables** | iptables NAT 규칙 | 안정적, 대부분의 환경에서 기본값 |
| **IPVS** | Linux IPVS (커널 L4 로드밸런서) | 대규모 클러스터에 적합, 다양한 LB 알고리즘 |
| **nftables** | nftables 규칙 (v1.31+) | iptables의 현대적 대체제 |
| userspace | (레거시, 비권장) | 성능 낮음 |

### iptables 모드

#### iptables 기본 개념

iptables는 Linux 커널의 **netfilter** 프레임워크를 제어하는 도구입니다. 패킷이 네트워크 스택을 통과할 때 여러 "체인"을 거치며, 각 체인에서 규칙에 따라 패킷이 처리됩니다.

```
                         iptables 테이블과 체인
                         
┌─────────────────────────────────────────────────────────────────────────┐
│                              nat 테이블                                  │
│                                                                         │
│  PREROUTING ────► 라우팅 결정 ────► FORWARD ────► POSTROUTING ────►     │
│      │                │                               │                 │
│      │                │                               │                 │
│      │           로컬 프로세스                          │                 │
│      │                │                               │                 │
│      │                ▼                               │                 │
│      │            INPUT                            OUTPUT               │
│      │                                                │                 │
│      └─────── DNAT (목적지 변경) ──────────────────────┘                 │
│                                      SNAT (출발지 변경)                   │
└─────────────────────────────────────────────────────────────────────────┘
```

#### kube-proxy iptables 규칙 구조

```mermaid
flowchart TB
    subgraph Input["패킷 진입"]
        PKT["패킷<br/>dst: 10.32.0.100:80"]
    end
    
    subgraph PREROUTING["PREROUTING 체인"]
        PR1["KUBE-SERVICES"]
    end
    
    subgraph Services["KUBE-SERVICES 체인"]
        SVC1["match: 10.32.0.100/TCP/80<br/>→ KUBE-SVC-XXXX"]
        SVC2["match: 10.32.0.200/TCP/443<br/>→ KUBE-SVC-YYYY"]
        SVC3["...기타 서비스..."]
    end
    
    subgraph SVC["KUBE-SVC-XXXX 체인<br/>(my-service)"]
        LB1["probability 0.33<br/>→ KUBE-SEP-AAAA"]
        LB2["probability 0.50<br/>→ KUBE-SEP-BBBB"]
        LB3["→ KUBE-SEP-CCCC"]
    end
    
    subgraph SEP["KUBE-SEP (Service Endpoint) 체인"]
        EP1["KUBE-SEP-AAAA<br/>DNAT → 10.200.1.10:8080"]
        EP2["KUBE-SEP-BBBB<br/>DNAT → 10.200.1.11:8080"]
        EP3["KUBE-SEP-CCCC<br/>DNAT → 10.200.2.20:8080"]
    end
    
    subgraph Output["패킷 출력"]
        OUT["패킷<br/>dst: 10.200.1.10:8080"]
    end
    
    PKT --> PR1
    PR1 --> SVC1
    SVC1 --> LB1
    SVC1 --> LB2
    SVC1 --> LB3
    LB1 --> EP1
    LB2 --> EP2
    LB3 --> EP3
    EP1 --> OUT
    
    style PKT fill:#ffcccc
    style OUT fill:#ccffcc
    style LB1 fill:#ffffcc
    style LB2 fill:#ffffcc
    style LB3 fill:#ffffcc
```

#### 실제 iptables 규칙 예시

```bash
# Service: my-service (ClusterIP: 10.32.0.100, Port: 80)
# Endpoints: 10.200.1.10:8080, 10.200.1.11:8080

# 1. KUBE-SERVICES 체인 (서비스 매칭)
-A KUBE-SERVICES -d 10.32.0.100/32 -p tcp --dport 80 \
    -j KUBE-SVC-ABCDEF1234567890

# 2. KUBE-SVC-* 체인 (로드 밸런싱 - 확률 기반)
-A KUBE-SVC-ABCDEF1234567890 -m statistic --mode random \
    --probability 0.5 -j KUBE-SEP-ENDPOINT1
-A KUBE-SVC-ABCDEF1234567890 -j KUBE-SEP-ENDPOINT2

# 3. KUBE-SEP-* 체인 (실제 DNAT)
-A KUBE-SEP-ENDPOINT1 -p tcp -j DNAT --to-destination 10.200.1.10:8080
-A KUBE-SEP-ENDPOINT2 -p tcp -j DNAT --to-destination 10.200.1.11:8080

# 4. Masquerade (SNAT) - Pod가 외부 통신할 때
-A KUBE-POSTROUTING -m mark --mark 0x4000/0x4000 -j MASQUERADE
```

#### NodePort 서비스의 iptables 규칙

```bash
# NodePort Service: my-nodeport-service 
# NodePort: 30080, ClusterIP: 10.32.0.150, Port: 80

# KUBE-NODEPORTS 체인에서 NodePort 매칭
-A KUBE-NODEPORTS -p tcp --dport 30080 \
    -j KUBE-SVC-NODEPORT1234567

# 이후는 ClusterIP와 동일한 로드밸런싱 로직
```

#### iptables 모드의 장단점

| 장점 | 단점 |
|------|------|
| 안정적이고 검증됨 | 서비스/엔드포인트 증가 시 규칙 수 폭증 |
| 대부분의 Linux에서 사용 가능 | 규칙 업데이트 시 전체 재작성 (O(n)) |
| 설정이 단순함 | 로드밸런싱 알고리즘이 랜덤만 지원 |
| 커널 공간에서 동작 (빠름) | 규칙이 많으면 패킷 처리 지연 |

### IPVS 모드

IPVS(IP Virtual Server)는 Linux 커널에 내장된 **L4 로드 밸런서**입니다. 대규모 클러스터에서 iptables보다 효율적입니다.

#### IPVS 동작 원리

```
┌────────────────────────────────────────────────────────────────────────┐
│                          IPVS (IP Virtual Server)                       │
│                                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐  │
│   │                    Virtual Service (VIP)                         │  │
│   │                    10.32.0.100:80                                │  │
│   │                                                                  │  │
│   │    ┌─────────────────────────────────────────────────────────┐  │  │
│   │    │              해시 테이블 (O(1) 조회)                      │  │  │
│   │    │                                                         │  │  │
│   │    │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │  │  │
│   │    │  │ Real Server │ │ Real Server │ │ Real Server │       │  │  │
│   │    │  │10.200.1.10  │ │10.200.1.11  │ │10.200.2.20  │       │  │  │
│   │    │  │ weight: 1   │ │ weight: 1   │ │ weight: 1   │       │  │  │
│   │    │  └─────────────┘ └─────────────┘ └─────────────┘       │  │  │
│   │    │                                                         │  │  │
│   │    │  로드밸런싱 알고리즘: rr, wrr, lc, wlc, sh, dh, ...     │  │  │
│   │    └─────────────────────────────────────────────────────────┘  │  │
│   └─────────────────────────────────────────────────────────────────┘  │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

#### IPVS 로드밸런싱 알고리즘

| 알고리즘 | 설명 | 사용 사례 |
|----------|------|----------|
| **rr** (Round Robin) | 순차적으로 분배 | 균등한 요청 분배 |
| **wrr** (Weighted RR) | 가중치 기반 순차 분배 | 서버 성능이 다를 때 |
| **lc** (Least Connection) | 연결 수가 가장 적은 서버로 | 연결 유지 시간이 다양할 때 |
| **wlc** (Weighted LC) | 가중치 고려한 최소 연결 | 기본값, 대부분의 경우 적합 |
| **sh** (Source Hashing) | 소스 IP 기반 해시 | 세션 어피니티 필요 시 |
| **dh** (Destination Hashing) | 목적지 IP 기반 해시 | 캐시 서버 |
| **sed** (Shortest Expected Delay) | 예상 지연 최소화 | 지연에 민감한 서비스 |
| **nq** (Never Queue) | 유휴 서버 우선 | 빠른 응답 필요 시 |

#### ipvsadm 명령어 사용

```bash
# Virtual Service 목록 보기
sudo ipvsadm -Ln

# 출력 예시:
# IP Virtual Server version 1.2.1 (size=4096)
# Prot LocalAddress:Port Scheduler Flags
#   -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
# TCP  10.32.0.100:80 rr
#   -> 10.200.1.10:8080             Masq    1      5          12
#   -> 10.200.1.11:8080             Masq    1      3          15
#   -> 10.200.2.20:8080             Masq    1      4          8

# 상세 통계 보기
sudo ipvsadm -Ln --stats

# 연결 상태 보기
sudo ipvsadm -Lnc
```

#### IPVS와 iptables의 역할 분담

IPVS 모드에서도 일부 기능은 iptables를 사용합니다:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          IPVS 모드 트래픽 흐름                           │
│                                                                         │
│  1. 패킷 진입                                                           │
│     │                                                                   │
│     ▼                                                                   │
│  2. iptables PREROUTING ─── KUBE-SERVICES (마킹만)                      │
│     │                                                                   │
│     ▼                                                                   │
│  3. IPVS ─────────────────── 실제 로드밸런싱 및 DNAT                     │
│     │                        (해시 테이블 조회, O(1))                    │
│     ▼                                                                   │
│  4. iptables POSTROUTING ─── MASQUERADE (필요 시)                       │
│     │                                                                   │
│     ▼                                                                   │
│  5. 패킷 전송                                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

  iptables 역할 (IPVS 모드에서):
  - NodePort/LoadBalancer 트래픽 마킹
  - MASQUERADE (SNAT)
  - 특정 트래픽 필터링
```

#### IPVS 모드의 장단점

| 장점 | 단점 |
|------|------|
| O(1) 시간 복잡도 (해시 테이블) | 커널 모듈 필요 (ip_vs, nf_conntrack) |
| 다양한 로드밸런싱 알고리즘 | 설정이 iptables보다 복잡 |
| 대규모 클러스터에 적합 | ipset 관리 오버헤드 |
| 규칙 업데이트가 증분적 | 일부 엣지 케이스에서 iptables 필요 |
| 상세한 통계 제공 | |

### nftables 모드 (Kubernetes v1.31+)

nftables는 iptables의 **현대적 대체제**로, 더 나은 성능과 간결한 문법을 제공합니다. Kubernetes v1.31부터 알파로 도입되었습니다.

```bash
# nftables 규칙 예시
table ip kube-proxy {
    chain services {
        type nat hook prerouting priority dstnat;
        ip daddr 10.32.0.100 tcp dport 80 jump service-ABCDEF
    }
    
    chain service-ABCDEF {
        numgen random mod 2 vmap {
            0 : goto endpoint-001,
            1 : goto endpoint-002
        }
    }
    
    chain endpoint-001 {
        dnat to 10.200.1.10:8080
    }
    
    chain endpoint-002 {
        dnat to 10.200.1.11:8080
    }
}
```

#### nftables vs iptables

| 측면 | iptables | nftables |
|------|----------|----------|
| 문법 | 복잡, 중복 많음 | 간결, 일관적 |
| 성능 | 선형 규칙 탐색 | 최적화된 규칙 처리 |
| 원자적 업데이트 | 지원 안 함 | 지원 (트랜잭션) |
| 규칙 업데이트 | 전체 재작성 | 증분 업데이트 |
| IPv4/IPv6 | 별도 명령어 | 통합 처리 |

### 모드 비교 요약

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         kube-proxy 모드 비교                                │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  서비스 수 vs 성능                                                          │
│                                                                            │
│  지연│                                                                     │
│  시간│    iptables                                                         │
│     │        /                                                             │
│     │       /                                                              │
│     │      /                                                               │
│     │     /                                                                │
│     │    /______ IPVS/nftables                                             │
│     │   /                                                                  │
│     │  /                                                                   │
│     │ /                                                                    │
│     └─────────────────────────────────────────────► 서비스 수               │
│                1K      5K      10K                                         │
│                                                                            │
│  권장 사항:                                                                 │
│  - 소규모 클러스터 (< 1000 서비스): iptables 충분                            │
│  - 대규모 클러스터 (> 1000 서비스): IPVS 권장                                │
│  - 새 클러스터 (v1.31+): nftables 고려                                      │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

### kube-proxy 설정 (KubeProxyConfiguration)

```yaml
# /var/lib/kube-proxy/kube-proxy-config.yaml (튜토리얼 Step 9에서 사용)
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration

# === 클러스터 설정 ===
clusterCIDR: "10.200.0.0/16"          # Pod CIDR 전체 범위

# === 모드 설정 ===
mode: "iptables"                       # iptables, ipvs, nftables 중 선택

# === iptables 설정 ===
iptables:
  masqueradeAll: false                 # 모든 트래픽 SNAT 여부
  masqueradeBit: 14                    # MASQUERADE 마크 비트
  minSyncPeriod: 1s                    # 최소 동기화 주기
  syncPeriod: 30s                      # 정기 동기화 주기

# === IPVS 설정 (mode: ipvs 일 때) ===
# ipvs:
#   scheduler: "rr"                    # 로드밸런싱 알고리즘
#   minSyncPeriod: 1s
#   syncPeriod: 30s
#   strictARP: true                    # ARP 응답 제한 (필수)

# === 커넥션 트래킹 ===
conntrack:
  maxPerCore: 32768                    # 코어당 최대 연결 수
  min: 131072                          # 최소 연결 추적 항목
  tcpCloseWaitTimeout: 1h              # TCP CLOSE_WAIT 타임아웃
  tcpEstablishedTimeout: 24h           # TCP ESTABLISHED 타임아웃

# === 클라이언트 연결 설정 ===
clientConnection:
  kubeconfig: "/var/lib/kube-proxy/kubeconfig"
                                       # API Server 연결 설정
```

#### 설정 항목 상세 설명

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    kube-proxy 설정 항목 설명                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [clusterCIDR]                                                          │
│  Pod IP 대역. SNAT(MASQUERADE) 적용 여부 결정에 사용.                     │
│  이 범위 내의 출발지는 SNAT 생략.                                         │
│                                                                         │
│  [mode]                                                                 │
│  - iptables: 기본값, 안정적                                              │
│  - ipvs: 대규모 클러스터용, 추가 커널 모듈 필요                           │
│  - nftables: v1.31+ 알파, iptables 대체                                 │
│                                                                         │
│  [syncPeriod / minSyncPeriod]                                           │
│  - syncPeriod: 주기적 규칙 동기화 간격 (기본 30초)                        │
│  - minSyncPeriod: 변경 감지 시 최소 대기 시간                             │
│                                                                         │
│  [conntrack]                                                            │
│  - 연결 추적 테이블 설정. 고트래픽 환경에서 중요                           │
│  - maxPerCore 부족 시 "conntrack table full" 에러 발생                   │
│                                                                         │
│  [iptables.masqueradeAll]                                               │
│  - true: 모든 Service 트래픽에 SNAT 적용                                 │
│  - false: 필요한 경우만 SNAT (예: 외부 통신)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 튜토리얼 연결

### Step 9에서 이 개념이 적용됩니다

이 문서에서 설명한 모든 개념은 **Step 9: 쿠버네티스 워커 노드 부트스트래핑**에서 직접 실습합니다.

#### 구성 요소별 적용

| 컴포넌트 | 설치 파일 | 핵심 설정 |
|----------|----------|----------|
| **containerd** | `/etc/containerd/config.toml` | SystemdCgroup, CNI 경로 |
| **kubelet** | `/var/lib/kubelet/kubelet-config.yaml` | clusterDNS, podCIDR, CRI 소켓 |
| **CNI** | `/etc/cni/net.d/10-bridge.conflist` | bridge, host-local IPAM |
| **kube-proxy** | `/var/lib/kube-proxy/kube-proxy-config.yaml` | mode, clusterCIDR |

#### 튜토리얼 환경 매핑

```yaml
# 튜토리얼 환경
클러스터 DNS: 10.32.0.10        # CoreDNS Service IP
서비스 CIDR: 10.32.0.0/24       # Service ClusterIP 대역
Pod CIDR: 10.200.0.0/16         # 전체 Pod IP 대역
  - worker-0: 10.200.1.0/24     # worker-0의 Pod들
  - worker-1: 10.200.2.0/24     # worker-1의 Pod들

컨테이너 런타임: containerd     # CRI 구현체
kube-proxy 모드: iptables       # Service 라우팅 방식
CNI 플러그인: bridge + host-local
```

#### 실습 후 확인 사항

```bash
# 1. kubelet 상태 확인
sudo systemctl status kubelet
kubectl get nodes

# 2. containerd 상태 확인
sudo systemctl status containerd
sudo crictl info

# 3. CNI 네트워크 확인
ip addr show cni0
cat /etc/cni/net.d/10-bridge.conflist

# 4. kube-proxy 규칙 확인
sudo iptables -t nat -L KUBE-SERVICES -n
```

---

## 더 깊이 알아보기

### 공식 문서

| 주제 | 링크 |
|------|------|
| kubelet | https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/ |
| KubeletConfiguration | https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/ |
| CRI 스펙 | https://github.com/kubernetes/cri-api |
| containerd | https://containerd.io/docs/ |
| CNI 스펙 | https://github.com/containernetworking/cni/blob/main/SPEC.md |
| kube-proxy | https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/ |
| IPVS 모드 | https://kubernetes.io/blog/2018/07/09/ipvs-based-in-cluster-load-balancing-deep-dive/ |

### 추천 학습 자료

1. **"Kubernetes in Action" (2nd Ed)** - Chapter 11: Node components
2. **"Kubernetes Networking" (O'Reilly)** - CNI와 kube-proxy 심층 분석
3. **containerd GitHub** - 실제 CRI 구현 코드 분석
4. **Kelsey Hightower's Kubernetes The Hard Way** - 원본 튜토리얼

### 심화 주제

- **Pod Networking 내부 동작**: veth pair, network namespace 상세
- **eBPF 기반 네트워킹**: Cilium, Calico eBPF 모드
- **Service Mesh**: Istio, Linkerd와 kube-proxy 대체
- **멀티 클러스터 네트워킹**: Submariner, Skupper

---

## 용어 정리

| 용어 | 영문 | 설명 |
|------|------|------|
| 워커 노드 | Worker Node | Pod를 실행하는 클러스터 노드 |
| 컨트롤 플레인 | Control Plane | 클러스터 관리 컴포넌트들 (API Server, Scheduler 등) |
| Pod Sandbox | Pod Sandbox | Pod의 네트워크/IPC 네임스페이스 환경 |
| pause 컨테이너 | Pause Container | Pod Sandbox를 유지하는 최소 컨테이너 |
| CRI | Container Runtime Interface | kubelet과 컨테이너 런타임 간 표준 인터페이스 |
| CNI | Container Network Interface | 컨테이너 네트워크 설정 표준 인터페이스 |
| IPAM | IP Address Management | IP 주소 할당 및 관리 |
| DNAT | Destination NAT | 목적지 주소 변환 |
| SNAT | Source NAT | 출발지 주소 변환 |
| MASQUERADE | Masquerade | 동적 SNAT (인터페이스 IP 사용) |
| ClusterIP | ClusterIP | Service의 클러스터 내부 가상 IP |
| NodePort | NodePort | 노드의 포트를 통한 Service 외부 노출 |
| IPVS | IP Virtual Server | Linux 커널 L4 로드 밸런서 |
| nftables | nftables | iptables의 현대적 대체제 |
| Probe | Probe | 컨테이너 상태 확인 메커니즘 |
| Lease | Lease | 노드 heartbeat를 위한 경량 객체 |
| cgroup | Control Group | Linux 리소스 제한 메커니즘 |
| veth | Virtual Ethernet | 가상 이더넷 인터페이스 쌍 |

---

> **다음 단계**: [Step 9: 쿠버네티스 워커 노드 부트스트래핑](../steps/09-bootstrapping-kubernetes-workers.md)에서 이 문서의 개념들을 직접 실습합니다.
