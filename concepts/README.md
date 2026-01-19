# 개념 문서 (Concept Documents)

이 디렉토리에는 Kubernetes The Hard Way 튜토리얼을 진행하면서 필요한 네트워킹 및 컴퓨팅 공학 개념을 설명하는 보충 문서들이 포함되어 있습니다.

## 문서 구성

각 튜토리얼 단계를 진행하기 전에 관련 개념 문서를 읽으면 더 깊은 이해를 얻을 수 있습니다.

### 튜토리얼 단계별 추천 문서

| 튜토리얼 단계 | 추천 개념 문서 |
|--------------|---------------|
| Step 1-3: 전제 조건 ~ 컴퓨트 리소스 | [01-linux-networking-fundamentals.md](01-linux-networking-fundamentals.md), [04-container-runtime-internals.md](04-container-runtime-internals.md) |
| Step 4: CA 및 TLS 인증서 | [02-cryptography-and-pki.md](02-cryptography-and-pki.md) |
| Step 5: Kubernetes 인증 구성 파일 | [02-cryptography-and-pki.md](02-cryptography-and-pki.md), [08-authentication-and-rbac.md](08-authentication-and-rbac.md) |
| Step 6: 데이터 암호화 구성 | [02-cryptography-and-pki.md](02-cryptography-and-pki.md) |
| Step 7: etcd 클러스터 부트스트랩 | [03-distributed-systems-basics.md](03-distributed-systems-basics.md) |
| Step 8: 컨트롤 플레인 부트스트랩 | [05-kubernetes-control-plane.md](05-kubernetes-control-plane.md) |
| Step 9: 워커 노드 부트스트랩 | [04-container-runtime-internals.md](04-container-runtime-internals.md), [06-kubernetes-node-architecture.md](06-kubernetes-node-architecture.md) |
| Step 10: kubectl 원격 접속 | [08-authentication-and-rbac.md](08-authentication-and-rbac.md) |
| Step 11: Pod 네트워크 라우트 | [01-linux-networking-fundamentals.md](01-linux-networking-fundamentals.md), [07-kubernetes-networking-model.md](07-kubernetes-networking-model.md) |

---

## 문서 목록

### 1. [Linux 네트워킹 기초](01-linux-networking-fundamentals.md)
**관련 단계**: Step 1, 3, 11

Linux 커널의 네트워킹 기능과 Kubernetes가 이를 활용하는 방식을 설명합니다.
- 네트워크 네임스페이스 (Network Namespace)
- 가상 이더넷 (veth pair)
- Linux 브리지 (Bridge)
- iptables와 netfilter
- 라우팅 테이블

### 2. [암호학과 PKI 기초](02-cryptography-and-pki.md)
**관련 단계**: Step 4, 5, 6

Kubernetes의 보안 통신을 위한 암호학 기초를 설명합니다.
- 대칭 vs 비대칭 암호화
- X.509 인증서 구조
- 인증 기관 (CA)과 인증서 체인
- TLS 핸드셰이크
- Kubernetes에서의 인증서 사용

### 3. [분산 시스템 기초](03-distributed-systems-basics.md)
**관련 단계**: Step 7

etcd와 같은 분산 저장소의 기반 이론을 설명합니다.
- CAP 정리
- Raft 합의 알고리즘
- etcd 아키텍처
- 리더 선출 (Leader Election)
- 로그 복제 (Log Replication)

### 4. [컨테이너 런타임 내부 구조](04-container-runtime-internals.md)
**관련 단계**: Step 3, 9

컨테이너가 실제로 어떻게 동작하는지 설명합니다.
- Linux 네임스페이스 (PID, NET, MNT, UTS, IPC, USER)
- cgroups (Control Groups)
- OCI (Open Container Initiative) 스펙
- containerd 아키텍처
- runc 생명주기

### 5. [Kubernetes 컨트롤 플레인 이해](05-kubernetes-control-plane.md)
**관련 단계**: Step 8

Kubernetes 컨트롤 플레인의 구성 요소와 동작 방식을 설명합니다.
- API 서버 요청 흐름
- 인증 (Authentication)
- 인가 (Authorization)
- 어드미션 컨트롤러
- 컨트롤러 패턴 (Reconciliation Loop)
- 스케줄러 알고리즘

### 6. [Kubernetes 노드 아키텍처](06-kubernetes-node-architecture.md)
**관련 단계**: Step 9

워커 노드에서 실행되는 구성 요소를 설명합니다.
- kubelet의 역할
- CRI (Container Runtime Interface)
- CNI (Container Network Interface)
- kube-proxy 동작 모드 (iptables vs IPVS)

### 7. [Kubernetes 네트워킹 모델](07-kubernetes-networking-model.md)
**관련 단계**: Step 11

Kubernetes의 네트워킹 모델과 구현 방식을 설명합니다.
- Kubernetes 네트워킹 요구사항
- Pod-to-Pod 통신
- Pod-to-Service 통신
- 외부 트래픽 처리
- CNI 플러그인 비교 (Bridge, Calico, Flannel, Cilium)
- CIDR 할당

### 8. [인증과 RBAC](08-authentication-and-rbac.md)
**관련 단계**: Step 5, 10

Kubernetes의 인증 및 권한 관리 시스템을 설명합니다.
- 인증 방식 (X.509, Bearer Token, ServiceAccount)
- kubeconfig 파일 구조
- RBAC 모델 (Role, ClusterRole, RoleBinding)
- ServiceAccount 토큰

---

## 용어 사전

| 한국어 | English | 설명 |
|--------|---------|------|
| 네임스페이스 | Namespace | 리소스를 격리하는 Linux 커널 기능 또는 Kubernetes 논리적 그룹 |
| 인증 기관 | Certificate Authority (CA) | 디지털 인증서를 발급하는 신뢰할 수 있는 기관 |
| 인증서 | Certificate | 공개 키와 신원 정보를 결합한 디지털 문서 |
| 합의 | Consensus | 분산 시스템에서 노드들이 동일한 상태에 동의하는 과정 |
| 파드 | Pod | Kubernetes에서 배포 가능한 가장 작은 단위 |
| 서비스 | Service | Pod 집합에 대한 안정적인 네트워크 엔드포인트 |
| 컨트롤 플레인 | Control Plane | 클러스터 상태를 관리하는 구성 요소들 |
| 워커 노드 | Worker Node | 실제 워크로드(Pod)가 실행되는 노드 |
| kubelet | kubelet | 노드에서 Pod를 관리하는 에이전트 |
| etcd | etcd | Kubernetes의 분산 키-값 저장소 |
| 어드미션 컨트롤러 | Admission Controller | API 요청을 가로채어 검증/변경하는 플러그인 |
| RBAC | Role-Based Access Control | 역할 기반 접근 제어 |
| CNI | Container Network Interface | 컨테이너 네트워킹 표준 인터페이스 |
| CRI | Container Runtime Interface | 컨테이너 런타임 표준 인터페이스 |
| veth | Virtual Ethernet | 가상 이더넷 디바이스 쌍 |
| iptables | iptables | Linux 방화벽 및 NAT 도구 |
| IPVS | IP Virtual Server | Linux 커널의 L4 로드밸런서 |

---

## 읽는 방법

1. **순차적 학습**: 튜토리얼을 진행하면서 해당 단계의 추천 문서를 먼저 읽습니다.
2. **개념 중심 학습**: 특정 주제에 대해 깊이 알고 싶다면 관련 문서를 선택적으로 읽습니다.
3. **참조용**: 튜토리얼 진행 중 이해가 안 되는 부분이 있을 때 해당 개념 문서를 참조합니다.

---

## 기여하기

문서의 오류나 개선 사항이 있다면 이슈를 등록하거나 PR을 보내주세요.
