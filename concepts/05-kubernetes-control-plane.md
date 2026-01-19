# Kubernetes 컨트롤 플레인 이해

## 이 문서를 읽어야 하는 시점

> **Step 8을 진행하기 전에 읽으세요.**
> 
> 이 문서는 컨트롤 플레인 컴포넌트의 내부 동작 원리를 설명합니다. Step 8에서 kube-apiserver, kube-controller-manager, kube-scheduler를 직접 설정하게 되는데, 각 플래그가 왜 필요한지 이해하지 못하면 단순한 복사-붙여넣기에 그치게 됩니다.

---

## 핵심 개념 (30초 요약)

| 컴포넌트 | 역할 | 핵심 키워드 |
|---------|------|------------|
| **API 서버** | 모든 요청의 관문, 클러스터의 유일한 진입점 | RESTful API, 인증/인가, 어드미션 |
| **컨트롤러 매니저** | 선언된 상태와 현재 상태를 일치시키는 조정자 | Reconciliation Loop, Watch |
| **스케줄러** | 파드를 최적의 노드에 배치하는 의사결정자 | 필터링, 스코어링 |

**기억해야 할 것**: 컨트롤 플레인 컴포넌트들은 서로 직접 통신하지 않습니다. 모든 통신은 API 서버를 통해 이루어집니다.

```mermaid
graph TB
    subgraph "컨트롤 플레인 (Control Plane)"
        API[API 서버<br/>kube-apiserver]
        CM[컨트롤러 매니저<br/>kube-controller-manager]
        SCHED[스케줄러<br/>kube-scheduler]
        ETCD[(etcd)]
    end
    
    subgraph "클라이언트"
        KUBECTL[kubectl]
        KUBELET[kubelet]
        OTHER[기타 컨트롤러]
    end
    
    KUBECTL -->|HTTPS| API
    KUBELET -->|HTTPS| API
    OTHER -->|HTTPS| API
    
    CM -->|Watch/Update| API
    SCHED -->|Watch/Update| API
    API -->|Read/Write| ETCD
    
    style API fill:#e1f5fe
    style ETCD fill:#fff3e0
```

---

## API 서버 (kube-apiserver)

API 서버는 쿠버네티스 클러스터의 **유일한 진입점**입니다. kubectl 명령어, kubelet의 상태 보고, 컨트롤러의 리소스 감시 등 모든 작업이 API 서버를 통해 이루어집니다.

### RESTful API 설계

쿠버네티스 API는 REST 원칙을 따릅니다. 모든 리소스는 URL로 표현되고, HTTP 메서드로 조작합니다.

```
# 리소스 URL 구조
/apis/{API_GROUP}/{VERSION}/namespaces/{NAMESPACE}/{RESOURCE}/{NAME}

# 예시
/apis/apps/v1/namespaces/default/deployments/nginx
/api/v1/namespaces/kube-system/pods/coredns-xxx
```

| HTTP 메서드 | 동작 | kubectl 명령어 |
|------------|------|---------------|
| `GET` | 리소스 조회 | `kubectl get` |
| `POST` | 리소스 생성 | `kubectl create` |
| `PUT` | 리소스 전체 업데이트 | `kubectl replace` |
| `PATCH` | 리소스 부분 업데이트 | `kubectl patch` |
| `DELETE` | 리소스 삭제 | `kubectl delete` |
| `WATCH` | 리소스 변경 감시 | `kubectl get -w` |

**API 그룹 (API Groups)**: 쿠버네티스는 API를 논리적으로 그룹화합니다.

- **Core API** (`/api/v1`): Pod, Service, ConfigMap, Secret 등 핵심 리소스
- **Named Groups** (`/apis/{group}/{version}`): apps, batch, networking.k8s.io 등
- **Extension Points** (`/apis/apiextensions.k8s.io`): CRD 등 확장 메커니즘

```bash
# API 그룹 확인
kubectl api-resources

# 특정 리소스의 API 버전 확인
kubectl api-versions | grep apps
```

### 요청 처리 흐름

API 서버에 요청이 도착하면 다음 단계를 **순차적으로** 거칩니다. 어느 단계에서든 실패하면 요청은 거부됩니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트<br/>(kubectl)
    participant API as API 서버
    participant AUTH as 인증<br/>(Authentication)
    participant AUTHZ as 인가<br/>(Authorization)
    participant ADM as 어드미션<br/>(Admission)
    participant VAL as 검증<br/>(Validation)
    participant ETCD as etcd

    C->>API: HTTPS 요청
    API->>AUTH: 1. 누구인가?
    
    alt 인증 실패
        AUTH-->>C: 401 Unauthorized
    end
    
    AUTH->>AUTHZ: 2. 권한이 있는가?
    
    alt 인가 실패
        AUTHZ-->>C: 403 Forbidden
    end
    
    AUTHZ->>ADM: 3. 정책에 맞는가?
    
    Note over ADM: Mutating → Validating<br/>순서로 실행
    
    alt 어드미션 거부
        ADM-->>C: 403 Forbidden
    end
    
    ADM->>VAL: 4. 스키마가 유효한가?
    
    alt 검증 실패
        VAL-->>C: 400 Bad Request
    end
    
    VAL->>ETCD: 5. 영속화
    ETCD-->>C: 200 OK + 리소스
```

각 단계의 역할을 자세히 살펴보겠습니다:

1. **인증 (Authentication)**: "당신은 누구입니까?"
2. **인가 (Authorization)**: "이 작업을 할 권한이 있습니까?"
3. **어드미션 (Admission)**: "이 요청이 클러스터 정책에 맞습니까?"
4. **검증 (Validation)**: "요청 데이터가 스키마에 맞습니까?"
5. **영속화 (Persistence)**: "etcd에 저장합니다"

---

## 인증 (Authentication)

인증은 요청자의 **신원을 확인**하는 과정입니다. 쿠버네티스는 다양한 인증 방식을 지원하며, 여러 인증 모듈을 동시에 활성화할 수 있습니다.

### X.509 클라이언트 인증서

가장 일반적이고 안전한 인증 방식입니다. TLS 핸드셰이크 과정에서 클라이언트 인증서를 검증합니다.

```
인증서 구조:
├── Subject (주체)
│   ├── CN (Common Name) → 사용자 이름
│   └── O (Organization) → 그룹 이름
└── 서명 (CA에 의해 서명됨)
```

**인증서에서 사용자 정보 추출**:

```bash
# 인증서의 Subject 확인
openssl x509 -in admin.crt -noout -subject
# 출력: subject= /CN=admin/O=system:masters

# CN=admin → 사용자 이름: admin
# O=system:masters → 그룹: system:masters
```

**Step 8에서 생성하는 인증서들**:

| 인증서 | CN (사용자) | O (그룹) | 용도 |
|-------|-----------|---------|------|
| admin.crt | admin | system:masters | 클러스터 관리자 |
| kube-controller-manager.crt | system:kube-controller-manager | - | 컨트롤러 매니저 |
| kube-scheduler.crt | system:kube-scheduler | - | 스케줄러 |
| kube-proxy.crt | system:kube-proxy | - | kube-proxy |

**system:masters 그룹**: 이 그룹은 cluster-admin ClusterRole에 바인딩되어 있어 모든 권한을 갖습니다. 프로덕션 환경에서는 신중하게 사용해야 합니다.

### Bearer Token

HTTP Authorization 헤더에 토큰을 포함하여 인증합니다.

```bash
# Bearer Token 사용 예시
curl -k https://kube-apiserver:6443/api/v1/namespaces \
  -H "Authorization: Bearer <token>"
```

**토큰 종류**:

1. **Static Token File**: 파일에 저장된 정적 토큰 (보안상 권장하지 않음)
2. **Bootstrap Token**: 클러스터 부트스트랩용 임시 토큰
3. **ServiceAccount Token**: 파드 내 애플리케이션용 자동 토큰

### ServiceAccount

ServiceAccount는 **파드 내에서 실행되는 프로세스**를 위한 신원입니다. 사람이 아닌 워크로드가 API 서버와 통신할 때 사용합니다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  namespace: default
---
apiVersion: v1
kind: Pod
metadata:
  name: my-app-pod
spec:
  serviceAccountName: my-app  # 이 ServiceAccount 사용
  containers:
  - name: app
    image: my-app:latest
```

**ServiceAccount 토큰 자동 마운트**:

```
파드 내부:
/var/run/secrets/kubernetes.io/serviceaccount/
├── token      # JWT 형식의 인증 토큰
├── ca.crt     # API 서버 CA 인증서
└── namespace  # 현재 네임스페이스 이름
```

```bash
# 파드 내에서 API 서버 호출
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
curl -k https://kubernetes.default.svc/api/v1/namespaces \
  -H "Authorization: Bearer $TOKEN"
```

**API 서버 플래그**:

```bash
# Step 8의 kube-apiserver.service에서
--client-ca-file=/var/lib/kubernetes/ca.crt \        # X.509 인증 활성화
--service-account-key-file=/var/lib/kubernetes/service-account.crt \  # SA 토큰 검증 키
--service-account-signing-key-file=/var/lib/kubernetes/service-account.key \  # SA 토큰 서명 키
--service-account-issuer=https://kubernetes.default.svc.cluster.local \  # SA 토큰 발급자
```

---

## 인가 (Authorization)

인증된 사용자가 **특정 작업을 수행할 권한이 있는지** 확인합니다. 쿠버네티스는 여러 인가 모드를 지원합니다.

### RBAC 모드 (Role-Based Access Control)

가장 널리 사용되는 인가 방식입니다. **역할(Role)**을 정의하고, 사용자나 그룹에 **바인딩(Binding)**합니다.

```mermaid
graph LR
    subgraph "주체 (Subjects)"
        USER[사용자<br/>User]
        GROUP[그룹<br/>Group]
        SA[서비스어카운트<br/>ServiceAccount]
    end
    
    subgraph "바인딩 (Bindings)"
        RB[RoleBinding<br/>네임스페이스 범위]
        CRB[ClusterRoleBinding<br/>클러스터 범위]
    end
    
    subgraph "역할 (Roles)"
        R[Role<br/>네임스페이스 범위]
        CR[ClusterRole<br/>클러스터 범위]
    end
    
    USER --> RB
    USER --> CRB
    GROUP --> RB
    GROUP --> CRB
    SA --> RB
    SA --> CRB
    
    RB --> R
    RB -.-> CR
    CRB --> CR
    
    style R fill:#c8e6c9
    style CR fill:#bbdefb
```

**Role vs ClusterRole**:

| 구분 | Role | ClusterRole |
|-----|------|-------------|
| 범위 | 네임스페이스 | 클러스터 전체 |
| 예시 | default 네임스페이스의 Pod 조회 | 모든 네임스페이스의 Pod 조회, Node 관리 |

**Role 정의 예시**:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]          # Core API 그룹 (빈 문자열)
  resources: ["pods"]      # 대상 리소스
  verbs: ["get", "list", "watch"]  # 허용 동작
```

**ClusterRole 정의 예시**:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-manager
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch", "update", "patch"]
- apiGroups: [""]
  resources: ["nodes/status"]
  verbs: ["update", "patch"]
```

**RoleBinding 예시**:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane              # 사용자 jane에게
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader        # pod-reader 역할 부여
  apiGroup: rbac.authorization.k8s.io
```

**주요 기본 ClusterRole**:

| ClusterRole | 설명 |
|-------------|------|
| cluster-admin | 모든 리소스에 대한 모든 권한 |
| admin | 네임스페이스 내 대부분의 리소스 관리 |
| edit | 읽기/쓰기 (RBAC 제외) |
| view | 읽기 전용 |

### Node 인가

kubelet이 자신이 실행하는 파드와 관련된 리소스만 접근할 수 있도록 제한합니다. **최소 권한 원칙**을 구현합니다.

**Node 인가가 허용하는 것**:

- 자신에게 스케줄된 파드 조회
- 해당 파드가 참조하는 Secret, ConfigMap 조회
- 자신의 Node 상태 업데이트
- 자신의 파드 상태 업데이트

**Node 인가가 거부하는 것**:

- 다른 노드에 스케줄된 파드의 Secret 조회
- 다른 노드의 상태 수정
- 클러스터 범위 리소스 수정

```bash
# Step 8의 kube-apiserver.service에서
--authorization-mode=Node,RBAC \  # Node 인가를 먼저, 그 다음 RBAC
```

**인가 모드 순서**: 요청은 나열된 순서대로 인가 모듈을 통과합니다. 한 모듈이 승인하면 통과, 거부하면 다음 모듈로 넘어갑니다. 모든 모듈이 결정을 내리지 못하면 요청은 거부됩니다.

---

## 어드미션 컨트롤러 (Admission Controller)

어드미션 컨트롤러는 인증/인가를 통과한 요청을 **추가 검증하거나 수정**합니다. 클러스터 정책을 강제하는 마지막 관문입니다.

### Mutating vs Validating

```mermaid
graph LR
    REQ[인가된 요청] --> MUT
    
    subgraph "Mutating Admission"
        MUT[Mutating<br/>Controllers]
    end
    
    subgraph "Object Schema Validation"
        SCHEMA[스키마 검증]
    end
    
    subgraph "Validating Admission"
        VAL[Validating<br/>Controllers]
    end
    
    MUT -->|수정된 요청| SCHEMA
    SCHEMA --> VAL
    VAL -->|통과| ETCD[(etcd)]
    
    MUT -.->|거부| REJECT[요청 거부]
    SCHEMA -.->|거부| REJECT
    VAL -.->|거부| REJECT
    
    style MUT fill:#fff9c4
    style VAL fill:#c8e6c9
```

| 유형 | 역할 | 예시 |
|-----|------|------|
| **Mutating** | 요청 객체를 수정 | 기본값 주입, 사이드카 추가 |
| **Validating** | 요청 객체를 검증만 (수정 불가) | 정책 위반 검사, 리소스 제한 확인 |

**실행 순서**:
1. 모든 Mutating 컨트롤러 실행 (객체 수정 가능)
2. 객체 스키마 검증
3. 모든 Validating 컨트롤러 실행 (검증만)

### 주요 빌트인 컨트롤러

**NodeRestriction**:

kubelet이 자신의 Node와 자신에게 스케줄된 Pod만 수정할 수 있도록 제한합니다.

```bash
# 활성화
--enable-admission-plugins=NodeRestriction

# NodeRestriction이 막는 것:
# - node-a의 kubelet이 node-b의 레이블 수정
# - kubelet이 다른 노드의 파드 상태 수정
```

**ServiceAccount**:

파드에 ServiceAccount를 자동으로 설정합니다.

```yaml
# 사용자가 정의한 파드
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: app
    image: nginx

# ServiceAccount 어드미션 컨트롤러가 수정한 후
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: default    # 자동 추가
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: kube-api-access-xxxxx    # 토큰 마운트 자동 추가
      mountPath: /var/run/secrets/kubernetes.io/serviceaccount
  volumes:
  - name: kube-api-access-xxxxx      # 볼륨 자동 추가
    projected:
      sources:
      - serviceAccountToken: ...
      - configMap: ...
      - downwardAPI: ...
```

**기타 중요한 어드미션 컨트롤러**:

| 컨트롤러 | 유형 | 역할 |
|---------|-----|------|
| NamespaceLifecycle | Validating | 삭제 중인 네임스페이스에 리소스 생성 방지 |
| LimitRanger | Mutating + Validating | 리소스 기본값 설정 및 제한 검증 |
| ResourceQuota | Validating | 네임스페이스 리소스 쿼터 검증 |
| PodSecurity | Validating | Pod Security Standards 적용 |
| DefaultStorageClass | Mutating | PVC에 기본 StorageClass 설정 |

```bash
# Step 8의 kube-apiserver.service에서
--enable-admission-plugins=NodeRestriction,ServiceAccount \
```

---

## 컨트롤러 매니저 (kube-controller-manager)

컨트롤러 매니저는 여러 **컨트롤러를 하나의 프로세스로 실행**합니다. 각 컨트롤러는 독립적으로 동작하며, 클러스터의 **현재 상태를 원하는 상태로 조정**합니다.

### 컨트롤러 패턴 (Reconciliation Loop)

모든 쿠버네티스 컨트롤러는 동일한 패턴을 따릅니다: **Watch → Compare → Act**

```mermaid
graph TB
    subgraph "Reconciliation Loop"
        WATCH[1. Watch<br/>API 서버 감시]
        COMPARE[2. Compare<br/>현재 vs 원하는 상태]
        ACT[3. Act<br/>차이 해소]
    end
    
    API[(API 서버)]
    
    API -->|이벤트 스트림| WATCH
    WATCH --> COMPARE
    COMPARE -->|차이 있음| ACT
    ACT -->|상태 업데이트| API
    
    COMPARE -->|차이 없음| WATCH
    
    style WATCH fill:#e3f2fd
    style COMPARE fill:#fff9c4
    style ACT fill:#c8e6c9
```

**Level-triggered vs Edge-triggered**:

쿠버네티스 컨트롤러는 **Level-triggered** 방식을 사용합니다.

| 방식 | 동작 | 장점 |
|-----|------|------|
| Edge-triggered | "변경이 발생했다" 이벤트에 반응 | 효율적 |
| Level-triggered | "현재 상태가 X이다"를 지속적으로 확인 | 이벤트 유실에 강함 |

```go
// 컨트롤러 의사코드
func (c *Controller) Reconcile(key string) error {
    // 1. 현재 상태 조회
    current, err := c.client.Get(key)
    if err != nil {
        return err
    }
    
    // 2. 원하는 상태와 비교
    desired := c.calculateDesired(current)
    
    // 3. 차이가 있으면 조정
    if !reflect.DeepEqual(current.Status, desired) {
        return c.client.UpdateStatus(desired)
    }
    
    return nil
}
```

### 주요 컨트롤러

**Deployment 컨트롤러**:

Deployment 리소스를 감시하고, ReplicaSet을 생성/관리합니다.

```mermaid
graph TB
    DEP[Deployment<br/>replicas: 3<br/>image: nginx:1.20]
    
    subgraph "Deployment Controller 관리"
        RS1[ReplicaSet v1<br/>replicas: 0<br/>image: nginx:1.19]
        RS2[ReplicaSet v2<br/>replicas: 3<br/>image: nginx:1.20]
    end
    
    DEP --> RS1
    DEP --> RS2
    
    RS2 --> POD1[Pod]
    RS2 --> POD2[Pod]
    RS2 --> POD3[Pod]
    
    style DEP fill:#e1f5fe
    style RS2 fill:#c8e6c9
    style RS1 fill:#ffcdd2
```

**ReplicaSet 컨트롤러**:

ReplicaSet의 replica 수에 맞게 Pod를 생성/삭제합니다.

```yaml
# ReplicaSet spec
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx

# 컨트롤러 동작:
# 현재 Pod: 2개 → 원하는 상태: 3개 → 1개 생성
# 현재 Pod: 4개 → 원하는 상태: 3개 → 1개 삭제
```

**Node 컨트롤러**:

노드의 상태를 모니터링하고, 응답하지 않는 노드를 처리합니다.

```
노드 상태 관리:
1. 노드가 등록되면 CIDR 블록 할당
2. 주기적으로 노드 상태 확인 (--node-monitor-period=5s)
3. 노드가 응답하지 않으면:
   - 40초 후 Ready 조건을 Unknown으로 변경
   - 5분 후 해당 노드의 Pod에 eviction 시작
```

**ServiceAccount 컨트롤러**:

네임스페이스에 기본 ServiceAccount를 자동 생성합니다.

```bash
# 새 네임스페이스 생성
kubectl create namespace test

# 자동으로 생성되는 리소스
kubectl get serviceaccount -n test
# NAME      SECRETS   AGE
# default   0         5s
```

**컨트롤러 매니저 주요 플래그**:

```bash
# Step 8의 kube-controller-manager.service에서

# 클러스터 서명에 사용할 CA 인증서/키
--cluster-signing-cert-file=/var/lib/kubernetes/ca.crt \
--cluster-signing-key-file=/var/lib/kubernetes/ca.key \

# ServiceAccount 토큰 서명용 키
--service-account-private-key-file=/var/lib/kubernetes/service-account.key \

# 각 컨트롤러의 동작 설정
--use-service-account-credentials=true \  # 각 컨트롤러가 개별 SA 사용

# API 서버 연결
--kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig \
```

---

## 스케줄러 (kube-scheduler)

스케줄러는 **노드가 지정되지 않은 파드**를 감시하고, 최적의 노드를 선택하여 배치합니다.

### 스케줄링 프레임워크

스케줄링은 여러 단계의 플러그인으로 구성됩니다:

```mermaid
graph TB
    subgraph "스케줄링 사이클"
        QUEUE[스케줄링 큐<br/>대기 중인 Pod]
        
        subgraph "필터링 (Filtering)"
            F1[NodeResourcesFit<br/>리소스 충분?]
            F2[NodeAffinity<br/>어피니티 매칭?]
            F3[Taints/Tolerations<br/>톨러레이션 매칭?]
        end
        
        subgraph "스코어링 (Scoring)"
            S1[NodeResourcesBalanced<br/>균형 점수]
            S2[ImageLocality<br/>이미지 캐시 점수]
            S3[InterPodAffinity<br/>어피니티 점수]
        end
        
        BIND[바인딩<br/>Pod → Node]
    end
    
    QUEUE --> F1
    F1 --> F2
    F2 --> F3
    F3 -->|후보 노드들| S1
    S1 --> S2
    S2 --> S3
    S3 -->|최고 점수 노드| BIND
    
    F1 -.->|실패| QUEUE
    F2 -.->|실패| QUEUE
    F3 -.->|실패| QUEUE
    
    style QUEUE fill:#e3f2fd
    style BIND fill:#c8e6c9
```

### 스케줄링 과정

**1단계: 필터링 (Filtering)**

실행 불가능한 노드를 제외합니다. 남은 노드가 "후보 노드(feasible nodes)"입니다.

| 필터 플러그인 | 검사 내용 |
|-------------|----------|
| NodeResourcesFit | CPU/메모리가 충분한가? |
| NodeName | spec.nodeName과 일치하는가? |
| NodeAffinity | nodeAffinity 조건을 만족하는가? |
| TaintToleration | 노드의 Taint를 Pod가 용인하는가? |
| NodePorts | 요청한 포트가 사용 가능한가? |
| PodTopologySpread | 토폴로지 분산 제약을 만족하는가? |

```yaml
# 필터링 예시: 노드 어피니티
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/os
            operator: In
            values:
            - linux
```

**2단계: 스코어링 (Scoring)**

후보 노드들에 점수를 매기고, 가장 높은 점수의 노드를 선택합니다.

| 스코어 플러그인 | 점수 기준 |
|---------------|----------|
| NodeResourcesBalancedAllocation | CPU/메모리 사용률 균형 |
| ImageLocality | 필요한 이미지가 이미 있으면 높은 점수 |
| InterPodAffinity | podAffinity/podAntiAffinity 만족도 |
| NodeAffinity | preferredDuringScheduling 만족도 |

```yaml
# 스코어링에 영향: 선호 노드 어피니티
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values:
            - zone-a
```

**3단계: 바인딩 (Binding)**

선택된 노드에 파드를 바인딩합니다.

```yaml
# 스케줄러가 생성하는 Binding 객체
apiVersion: v1
kind: Binding
metadata:
  name: my-pod
target:
  apiVersion: v1
  kind: Node
  name: node-1
```

**스케줄링 실패 시**:

```bash
# Pod 이벤트 확인
kubectl describe pod my-pod

# Events:
# Warning  FailedScheduling  0/3 nodes are available:
#   1 node(s) had taints that the pod didn't tolerate,
#   2 node(s) didn't have enough memory.
```

**스케줄러 주요 플래그**:

```bash
# Step 8의 kube-scheduler.service에서

# API 서버 연결
--kubeconfig=/var/lib/kubernetes/kube-scheduler.kubeconfig \

# 리더 선출 (다중 스케줄러 구성 시)
--leader-elect=true \
```

---

## 튜토리얼 연결

### Step 8에서 적용되는 개념

Step 8에서는 이 문서에서 설명한 세 가지 컨트롤 플레인 컴포넌트를 설정합니다.

**kube-apiserver.service 주요 플래그 해설**:

```bash
# 인증 관련
--client-ca-file=/var/lib/kubernetes/ca.crt \
# → X.509 클라이언트 인증서 인증 활성화
# → 이 CA로 서명된 인증서를 가진 클라이언트만 인증됨

--service-account-key-file=/var/lib/kubernetes/service-account.crt \
--service-account-signing-key-file=/var/lib/kubernetes/service-account.key \
--service-account-issuer=https://kubernetes.default.svc.cluster.local \
# → ServiceAccount 토큰 검증 및 서명 설정
# → 파드 내 프로세스가 API 서버에 인증할 때 사용

# 인가 관련
--authorization-mode=Node,RBAC \
# → Node 인가: kubelet이 자신의 리소스만 접근
# → RBAC: 역할 기반 접근 제어
# → 순서 중요: Node 먼저, 그 다음 RBAC

# 어드미션 관련
--enable-admission-plugins=NodeRestriction,ServiceAccount \
# → NodeRestriction: kubelet의 권한 제한
# → ServiceAccount: 파드에 SA 자동 설정

# etcd 연결
--etcd-servers=https://127.0.0.1:2379 \
--etcd-cafile=/var/lib/kubernetes/ca.crt \
--etcd-certfile=/var/lib/kubernetes/kubernetes.crt \
--etcd-keyfile=/var/lib/kubernetes/kubernetes.key \
# → etcd에 TLS로 안전하게 연결
# → 모든 클러스터 상태가 여기에 저장됨

# API 서버 서빙 인증서
--tls-cert-file=/var/lib/kubernetes/kubernetes.crt \
--tls-private-key-file=/var/lib/kubernetes/kubernetes.key \
# → 클라이언트가 API 서버를 신뢰할 수 있도록 하는 서버 인증서
```

**kube-controller-manager.service 주요 플래그 해설**:

```bash
--cluster-signing-cert-file=/var/lib/kubernetes/ca.crt \
--cluster-signing-key-file=/var/lib/kubernetes/ca.key \
# → CSR(Certificate Signing Request) 승인 시 사용할 CA
# → kubelet 클라이언트 인증서 자동 발급에 필요

--service-account-private-key-file=/var/lib/kubernetes/service-account.key \
# → ServiceAccount 토큰 서명용 키
# → API 서버의 service-account-key-file과 쌍을 이룸

--root-ca-file=/var/lib/kubernetes/ca.crt \
# → ServiceAccount에 주입되는 CA 인증서
# → 파드가 API 서버를 신뢰할 수 있게 함

--use-service-account-credentials=true \
# → 각 컨트롤러가 개별 ServiceAccount 사용
# → 보안 강화: 최소 권한 원칙 적용
```

**kube-scheduler.service 주요 플래그 해설**:

```bash
--kubeconfig=/var/lib/kubernetes/kube-scheduler.kubeconfig \
# → API 서버 연결 설정
# → system:kube-scheduler 사용자로 인증

--leader-elect=true \
# → 고가용성 구성 시 리더 선출 활성화
# → 단일 노드에서도 기본적으로 활성화
```

### 컴포넌트 통신 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant API as API 서버
    participant ETCD as etcd
    participant SCHED as 스케줄러
    participant CM as 컨트롤러 매니저
    participant KL as kubelet
    
    U->>API: kubectl create deployment nginx
    API->>API: 인증 → 인가 → 어드미션
    API->>ETCD: Deployment 저장
    
    CM->>API: Watch: Deployment 변경 감지
    CM->>API: ReplicaSet 생성
    API->>ETCD: ReplicaSet 저장
    
    CM->>API: Watch: ReplicaSet 변경 감지
    CM->>API: Pod 생성 (nodeName 없음)
    API->>ETCD: Pod 저장
    
    SCHED->>API: Watch: 미스케줄 Pod 감지
    SCHED->>SCHED: 필터링 → 스코어링
    SCHED->>API: Pod에 nodeName 바인딩
    API->>ETCD: Pod 업데이트
    
    KL->>API: Watch: 자신의 노드에 할당된 Pod 감지
    KL->>KL: 컨테이너 실행
    KL->>API: Pod 상태 업데이트
```

---

## 더 깊이 알아보기

### 공식 문서

- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [API Server](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/)
- [Controller Manager](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)
- [Scheduler](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/)
- [RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)

### 심화 학습

1. **Custom Controllers**: [Kubernetes Controller Runtime](https://github.com/kubernetes-sigs/controller-runtime)을 사용한 커스텀 컨트롤러 개발
2. **Scheduler Extender**: 스케줄러 확장을 통한 커스텀 스케줄링 로직 구현
3. **Admission Webhooks**: Mutating/Validating Webhook을 통한 동적 어드미션 제어
4. **API Aggregation**: 커스텀 API 서버를 통한 API 확장

### 실습 과제

1. **RBAC 정책 설계**: 개발팀에게 특정 네임스페이스의 Pod만 조회할 수 있는 권한 부여하기
2. **스케줄링 관찰**: `kubectl get events --watch`로 스케줄링 과정 실시간 관찰하기
3. **컨트롤러 동작 이해**: Deployment replica를 변경하고 ReplicaSet/Pod 변화 관찰하기

---

## 용어 정리

| 용어 | 영문 | 설명 |
|-----|------|------|
| 컨트롤 플레인 | Control Plane | 클러스터의 두뇌. 의사결정과 상태 관리를 담당 |
| 인증 | Authentication | 요청자의 신원 확인 ("당신은 누구?") |
| 인가 | Authorization | 요청자의 권한 확인 ("이 작업을 할 수 있어?") |
| 어드미션 | Admission | 요청의 정책 준수 확인 및 수정 |
| 조정 루프 | Reconciliation Loop | 현재 상태를 원하는 상태로 맞추는 반복 과정 |
| 바인딩 | Binding | 파드를 특정 노드에 할당하는 것 |
| 필터링 | Filtering | 스케줄링에서 실행 불가능한 노드를 제외하는 단계 |
| 스코어링 | Scoring | 스케줄링에서 후보 노드에 점수를 매기는 단계 |
| RBAC | Role-Based Access Control | 역할 기반 접근 제어 |
| 서비스어카운트 | ServiceAccount | 파드 내 프로세스를 위한 신원 |
| 테인트 | Taint | 노드가 특정 파드를 거부하게 하는 속성 |
| 톨러레이션 | Toleration | 파드가 특정 테인트를 용인하는 설정 |

---

> **다음 단계**: 이 문서의 개념을 이해했다면, [Step 8: 컨트롤 플레인 부트스트랩](../steps/08-bootstrapping-kubernetes-control-plane.md)에서 실제로 컴포넌트를 설정해 보세요.
