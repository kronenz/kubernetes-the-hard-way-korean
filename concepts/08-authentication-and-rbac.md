# 인증과 RBAC

## 이 문서를 읽어야 하는 시점

> **Step 5 (kubeconfig 생성)와 Step 10 (RBAC 설정)을 진행하기 전에 읽으세요.**
>
> 이 문서를 읽으면 다음 질문에 답할 수 있습니다:
> - 왜 admin 인증서의 O(Organization)를 `system:masters`로 설정하는가?
> - kubelet 인증서의 CN이 왜 `system:node:<nodename>` 형식인가?
> - kubeconfig 파일의 각 섹션은 무슨 역할을 하는가?
> - Role과 ClusterRole의 차이는 무엇인가?

---

## 핵심 개념 (30초 요약)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Kubernetes API 접근 과정                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. 인증 (Authentication)     "너는 누구인가?"                        │
│     └─ X.509 인증서, Bearer Token, ServiceAccount 토큰              │
│                                                                     │
│  2. 인가 (Authorization)      "너는 무엇을 할 수 있는가?"              │
│     └─ RBAC: Role + RoleBinding으로 권한 부여                        │
│                                                                     │
│  3. 승인 (Admission)          "이 요청은 정책에 맞는가?"               │
│     └─ Admission Controller가 요청 검증/수정                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**기억할 것**: 인증서의 **CN(Common Name)은 사용자명**, **O(Organization)는 그룹**이 됩니다.

---

## 인증 (Authentication)

Kubernetes API 서버는 여러 인증 방식을 지원합니다. 튜토리얼에서는 주로 **X.509 클라이언트 인증서**를 사용합니다.

```mermaid
flowchart LR
    subgraph 클라이언트
        A[kubectl / kubelet / 컨트롤러]
    end
    
    subgraph "인증 정보"
        B[X.509 인증서]
        C[Bearer Token]
        D[ServiceAccount Token]
    end
    
    subgraph "API Server"
        E[인증 모듈]
        F[인가 모듈]
        G[API 처리]
    end
    
    A -->|"1. 요청 + 인증정보"| E
    B -.->|방식 1| E
    C -.->|방식 2| E
    D -.->|방식 3| E
    E -->|"2. 사용자 정보 추출"| F
    F -->|"3. 권한 확인"| G
    G -->|"4. 응답"| A
```

### X.509 클라이언트 인증서

가장 일반적인 인증 방식입니다. TLS 핸드셰이크 과정에서 클라이언트 인증서를 검증합니다.

#### 인증서에서 사용자 정보 추출

```
┌────────────────────────────────────────────────────────────┐
│                    X.509 인증서                             │
├────────────────────────────────────────────────────────────┤
│  Subject:                                                  │
│    CN = admin              ──────────▶  사용자명: admin     │
│    O  = system:masters     ──────────▶  그룹: system:masters│
│                                                            │
│  (O 필드는 여러 개 가능 → 여러 그룹에 소속)                    │
└────────────────────────────────────────────────────────────┘
```

#### 튜토리얼에서 생성하는 인증서들

| 인증서 | CN (사용자명) | O (그룹) | 용도 |
|--------|---------------|----------|------|
| admin | `admin` | `system:masters` | 클러스터 관리자 |
| kube-controller-manager | `system:kube-controller-manager` | - | 컨트롤러 매니저 |
| kube-scheduler | `system:kube-scheduler` | - | 스케줄러 |
| kube-proxy | `system:kube-proxy` | - | kube-proxy |
| kubelet (worker1) | `system:node:worker1` | `system:nodes` | worker1의 kubelet |
| kubelet (worker2) | `system:node:worker2` | `system:nodes` | worker2의 kubelet |

**왜 이런 이름을 사용하는가?**

Kubernetes는 특정 CN과 그룹에 대해 **미리 정의된 ClusterRoleBinding**을 가지고 있습니다:

```yaml
# Kubernetes가 기본 제공하는 ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin        # 모든 권한을 가진 역할
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:masters       # 이 그룹의 모든 사용자에게 적용
```

따라서 **O=system:masters인 인증서를 가진 사용자는 자동으로 클러스터 관리자 권한**을 얻습니다.

### Bearer Token

HTTP Authorization 헤더에 토큰을 포함하여 인증합니다.

```bash
# Bearer Token 사용 예시
curl -X GET https://api-server:6443/api/v1/namespaces \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiIs..."
```

Bearer Token의 종류:
- **Static Token**: 파일에 저장된 고정 토큰 (보안상 권장하지 않음)
- **Bootstrap Token**: 클러스터 조인용 임시 토큰
- **ServiceAccount Token**: Pod가 API 서버에 접근할 때 사용

### ServiceAccount 토큰

Pod 내부에서 API 서버에 접근할 때 사용하는 토큰입니다.

```yaml
# Pod는 자동으로 ServiceAccount 토큰을 마운트받습니다
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: my-service-account  # 지정하지 않으면 'default' 사용
  containers:
  - name: app
    image: my-app
    # 토큰은 자동으로 아래 경로에 마운트됨
    # /var/run/secrets/kubernetes.io/serviceaccount/token
```

---

## kubeconfig 파일

kubeconfig는 kubectl이 API 서버에 연결하기 위한 설정 파일입니다. 클러스터 정보, 사용자 인증 정보, 그리고 이들의 조합인 컨텍스트를 정의합니다.

### 구조

```mermaid
flowchart TB
    subgraph kubeconfig["kubeconfig 파일"]
        subgraph clusters["clusters (클러스터 목록)"]
            C1["kubernetes-the-hard-way<br/>server: https://192.168.1.10:6443<br/>certificate-authority-data: ..."]
        end
        
        subgraph users["users (사용자 목록)"]
            U1["admin<br/>client-certificate-data: ...<br/>client-key-data: ..."]
            U2["developer<br/>token: eyJhb..."]
        end
        
        subgraph contexts["contexts (컨텍스트 목록)"]
            CTX1["admin@kubernetes<br/>cluster: kubernetes-the-hard-way<br/>user: admin"]
            CTX2["dev@kubernetes<br/>cluster: kubernetes-the-hard-way<br/>user: developer<br/>namespace: development"]
        end
        
        CC["current-context: admin@kubernetes"]
    end
    
    C1 -.-> CTX1
    C1 -.-> CTX2
    U1 -.-> CTX1
    U2 -.-> CTX2
    
    style CC fill:#e1f5fe
```

### kubeconfig 파일 예시

```yaml
apiVersion: v1
kind: Config

# 현재 사용 중인 컨텍스트
current-context: admin@kubernetes-the-hard-way

# 클러스터 목록
clusters:
- name: kubernetes-the-hard-way
  cluster:
    # API 서버 주소
    server: https://192.168.1.10:6443
    # API 서버의 CA 인증서 (base64 인코딩)
    certificate-authority-data: LS0tLS1CRUdJTi...
    
# 사용자 목록 (인증 정보)
users:
- name: admin
  user:
    # 클라이언트 인증서 (base64 인코딩)
    client-certificate-data: LS0tLS1CRUdJTi...
    # 클라이언트 개인키 (base64 인코딩)
    client-key-data: LS0tLS1CRUdJTi...

# 컨텍스트 목록 (클러스터 + 사용자 조합)
contexts:
- name: admin@kubernetes-the-hard-way
  context:
    cluster: kubernetes-the-hard-way
    user: admin
    namespace: default  # 선택사항: 기본 네임스페이스
```

### 각 섹션의 역할

| 섹션 | 역할 | 포함 정보 |
|------|------|----------|
| `clusters` | API 서버 연결 정보 | server URL, CA 인증서 |
| `users` | 인증 정보 | 인증서/키, 토큰, 또는 인증 플러그인 설정 |
| `contexts` | 클러스터 + 사용자 조합 | 어떤 클러스터에 어떤 사용자로 접속할지 |
| `current-context` | 현재 활성 컨텍스트 | kubectl 명령 시 기본 사용되는 컨텍스트 |

### 튜토리얼에서 생성하는 kubeconfig 파일들

```
┌─────────────────────────────────────────────────────────────┐
│                    kubeconfig 파일들                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  컨트롤 플레인용:                                             │
│  ├── kube-controller-manager.kubeconfig                     │
│  ├── kube-scheduler.kubeconfig                              │
│  └── admin.kubeconfig                                       │
│                                                             │
│  워커 노드용:                                                 │
│  ├── worker1.kubeconfig  (kubelet용)                        │
│  ├── worker2.kubeconfig  (kubelet용)                        │
│  └── kube-proxy.kubeconfig                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### kubectl 컨텍스트 관리

```bash
# 현재 컨텍스트 확인
kubectl config current-context

# 모든 컨텍스트 목록
kubectl config get-contexts

# 컨텍스트 전환
kubectl config use-context admin@kubernetes-the-hard-way

# 특정 컨텍스트로 명령 실행 (일회성)
kubectl --context=dev@kubernetes get pods
```

---

## RBAC (Role-Based Access Control)

RBAC는 "누가(Subject) 무엇을(Resource) 어떻게(Verb) 할 수 있는가"를 정의하는 권한 부여 시스템입니다.

### RBAC 구성 요소

```mermaid
flowchart TB
    subgraph subjects["주체 (Subjects)"]
        USER["User<br/>(사용자)"]
        GROUP["Group<br/>(그룹)"]
        SA["ServiceAccount<br/>(서비스 어카운트)"]
    end
    
    subgraph bindings["바인딩"]
        RB["RoleBinding<br/>(네임스페이스 범위)"]
        CRB["ClusterRoleBinding<br/>(클러스터 범위)"]
    end
    
    subgraph roles["역할"]
        R["Role<br/>(네임스페이스 범위)"]
        CR["ClusterRole<br/>(클러스터 범위)"]
    end
    
    subgraph resources["리소스"]
        NS_RES["네임스페이스 리소스<br/>pods, services,<br/>deployments..."]
        CLUSTER_RES["클러스터 리소스<br/>nodes, namespaces,<br/>persistentvolumes..."]
    end
    
    USER --> RB
    USER --> CRB
    GROUP --> RB
    GROUP --> CRB
    SA --> RB
    SA --> CRB
    
    RB --> R
    RB -.->|"참조 가능"| CR
    CRB --> CR
    
    R --> NS_RES
    CR --> NS_RES
    CR --> CLUSTER_RES
    
    style RB fill:#c8e6c9
    style CRB fill:#ffcdd2
    style R fill:#c8e6c9
    style CR fill:#ffcdd2
```

### Role과 ClusterRole

| 구분 | Role | ClusterRole |
|------|------|-------------|
| **범위** | 특정 네임스페이스 내 | 클러스터 전체 |
| **대상 리소스** | 네임스페이스 리소스만 | 모든 리소스 (노드, PV 등 포함) |
| **사용 예시** | 개발팀이 dev 네임스페이스의 Pod 관리 | 클러스터 관리자가 모든 노드 관리 |

#### Role 예시 (네임스페이스 범위)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: development    # 이 네임스페이스에서만 유효
  name: pod-reader
rules:
- apiGroups: [""]           # "" = core API group
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
- apiGroups: [""]
  resources: ["pods/log"]   # 하위 리소스
  verbs: ["get"]
```

#### ClusterRole 예시 (클러스터 범위)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader         # namespace 필드 없음
rules:
- apiGroups: [""]
  resources: ["nodes"]      # 노드는 클러스터 리소스
  verbs: ["get", "watch", "list"]
- apiGroups: [""]
  resources: ["persistentvolumes"]  # PV도 클러스터 리소스
  verbs: ["get", "list"]
```

### RoleBinding과 ClusterRoleBinding

바인딩은 **주체(Subject)와 역할(Role)을 연결**합니다.

#### RoleBinding (네임스페이스 범위)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: development    # 이 네임스페이스에서만 유효
subjects:
- kind: User
  name: jane               # 사용자 jane에게
  apiGroup: rbac.authorization.k8s.io
- kind: Group
  name: developers         # developers 그룹에게
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: ci-bot             # ci-bot 서비스 어카운트에게
  namespace: development
roleRef:
  kind: Role               # Role 또는 ClusterRole 참조 가능
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

#### ClusterRoleBinding (클러스터 범위)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-binding   # namespace 필드 없음
subjects:
- kind: Group
  name: system:masters          # system:masters 그룹의 모든 사용자
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-admin           # 모든 권한을 가진 기본 ClusterRole
  apiGroup: rbac.authorization.k8s.io
```

### 규칙 (Rules) 작성법

규칙은 세 가지 요소로 구성됩니다:

```yaml
rules:
- apiGroups: [""]              # API 그룹
  resources: ["pods"]          # 리소스 종류
  verbs: ["get", "list"]       # 허용할 동작
```

#### API Groups

| API 그룹 | 포함 리소스 | 예시 |
|----------|------------|------|
| `""` (core) | pods, services, configmaps, secrets, nodes | `apiGroups: [""]` |
| `apps` | deployments, statefulsets, daemonsets | `apiGroups: ["apps"]` |
| `batch` | jobs, cronjobs | `apiGroups: ["batch"]` |
| `rbac.authorization.k8s.io` | roles, rolebindings | `apiGroups: ["rbac.authorization.k8s.io"]` |

#### Verbs (동작)

| Verb | 설명 | HTTP 메서드 |
|------|------|------------|
| `get` | 단일 리소스 조회 | GET |
| `list` | 리소스 목록 조회 | GET |
| `watch` | 변경 감시 | GET (watch=true) |
| `create` | 리소스 생성 | POST |
| `update` | 리소스 전체 수정 | PUT |
| `patch` | 리소스 부분 수정 | PATCH |
| `delete` | 단일 리소스 삭제 | DELETE |
| `deletecollection` | 여러 리소스 삭제 | DELETE |

#### 특수 규칙 패턴

```yaml
rules:
# 모든 리소스에 대한 모든 권한 (위험!)
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["*"]

# 특정 리소스 이름만 허용
- apiGroups: [""]
  resources: ["configmaps"]
  resourceNames: ["my-config", "other-config"]  # 이 이름의 리소스만
  verbs: ["get", "update"]

# 하위 리소스 접근
- apiGroups: [""]
  resources: ["pods/log", "pods/exec"]  # Pod의 로그, exec
  verbs: ["get", "create"]
```

---

## 시스템 역할

Kubernetes는 부트스트랩 시 여러 **기본 ClusterRole과 ClusterRoleBinding**을 생성합니다.

### system:masters 그룹

**클러스터 슈퍼유저 그룹**입니다. 이 그룹에 속한 사용자는 모든 리소스에 대한 모든 권한을 가집니다.

```yaml
# Kubernetes가 자동 생성하는 바인딩
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin    # 모든 권한
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: Group
  name: system:masters   # 이 그룹 = 슈퍼유저
```

**튜토리얼에서의 사용**:
```bash
# admin 인증서 생성 시
# CN=admin (사용자명), O=system:masters (그룹)
openssl req -new -key admin-key.pem \
  -subj "/CN=admin/O=system:masters" \
  -out admin.csr
```

이렇게 하면 admin 사용자는 **별도의 RBAC 설정 없이도** 클러스터 관리자 권한을 자동으로 얻습니다.

### system:nodes 그룹

**kubelet을 위한 그룹**입니다. 노드가 API 서버와 통신할 때 필요한 권한을 부여합니다.

```yaml
# Node Authorizer가 이 그룹을 특별 처리
# kubelet은 자신의 노드 객체만 수정 가능
# kubelet은 자신의 노드에 스케줄된 Pod만 조회 가능
```

**튜토리얼에서의 사용**:
```bash
# worker1 kubelet 인증서 생성 시
# CN=system:node:worker1 (사용자명), O=system:nodes (그룹)
openssl req -new -key worker1-key.pem \
  -subj "/CN=system:node:worker1/O=system:nodes" \
  -out worker1.csr
```

### 컨트롤러와 스케줄러

각 컴포넌트는 고유한 ClusterRole을 가집니다.

```
┌───────────────────────────────────────────────────────────────────┐
│                    시스템 컴포넌트 권한                             │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  kube-controller-manager                                          │
│  ├── 사용자명: system:kube-controller-manager                      │
│  ├── ClusterRole: system:kube-controller-manager                  │
│  └── 권한: 대부분의 리소스 관리 (Pod, Service, Endpoint 등)          │
│                                                                   │
│  kube-scheduler                                                   │
│  ├── 사용자명: system:kube-scheduler                               │
│  ├── ClusterRole: system:kube-scheduler                           │
│  └── 권한: Pod 조회, Node 조회, Pod binding 생성                    │
│                                                                   │
│  kube-proxy                                                       │
│  ├── 사용자명: system:kube-proxy                                   │
│  ├── ClusterRole: system:node-proxier                             │
│  └── 권한: Service, Endpoint 조회                                  │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

---

## ServiceAccount

ServiceAccount는 **Pod가 API 서버에 접근할 때 사용하는 신원**입니다.

### 동작 원리

```mermaid
sequenceDiagram
    participant Admin as 관리자
    participant API as API Server
    participant Pod as Pod
    participant TC as Token Controller
    
    Admin->>API: 1. ServiceAccount 생성
    TC->>API: 2. Secret 자동 생성 (v1.23 이전)
    Note over TC,API: v1.24+는 시크릿 자동 생성 안함
    
    Admin->>API: 3. Pod 생성 (serviceAccountName 지정)
    API->>Pod: 4. 토큰을 Pod에 마운트
    
    Pod->>API: 5. 토큰으로 API 호출
    API->>API: 6. 토큰 검증 & RBAC 확인
    API->>Pod: 7. 응답
```

### ServiceAccount 생성 및 사용

```yaml
# 1. ServiceAccount 생성
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: default
---
# 2. ServiceAccount에 권한 부여
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: configmap-reader
  namespace: default
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: my-app-configmap-reader
  namespace: default
subjects:
- kind: ServiceAccount
  name: my-app-sa
  namespace: default
roleRef:
  kind: Role
  name: configmap-reader
  apiGroup: rbac.authorization.k8s.io
---
# 3. Pod에서 ServiceAccount 사용
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  serviceAccountName: my-app-sa   # ServiceAccount 지정
  containers:
  - name: app
    image: my-app:latest
```

### 토큰 종류

#### 레거시 토큰 (v1.23 이전)

```yaml
# ServiceAccount 생성 시 자동으로 Secret 생성
apiVersion: v1
kind: Secret
metadata:
  name: my-app-sa-token-xxxxx
  annotations:
    kubernetes.io/service-account.name: my-app-sa
type: kubernetes.io/service-account-token
data:
  token: ZXlKaGJHY2lP...    # JWT 토큰 (만료 없음!)
  ca.crt: LS0tLS1CRUdJ...   # CA 인증서
  namespace: ZGVmYXVsdA==   # 네임스페이스
```

**문제점**: 토큰이 만료되지 않아 보안 위험

#### 바운드 서비스 어카운트 토큰 (v1.24+)

```yaml
# Pod에 자동 마운트되는 프로젝티드 볼륨
spec:
  containers:
  - name: app
    volumeMounts:
    - name: kube-api-access
      mountPath: /var/run/secrets/kubernetes.io/serviceaccount
  volumes:
  - name: kube-api-access
    projected:
      sources:
      - serviceAccountToken:
          path: token
          expirationSeconds: 3600   # 1시간 후 만료
          audience: api             # 토큰 사용 대상
      - configMap:
          name: kube-root-ca.crt
          items:
          - key: ca.crt
            path: ca.crt
      - downwardAPI:
          items:
          - path: namespace
            fieldRef:
              fieldPath: metadata.namespace
```

**개선점**:
- 토큰이 시간 제한을 가짐 (기본 1시간)
- kubelet이 자동으로 갱신
- audience 필드로 사용 범위 제한

### Pod에서 토큰 사용

```bash
# Pod 내부에서 토큰 확인
cat /var/run/secrets/kubernetes.io/serviceaccount/token

# Pod 내부에서 API 호출
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
NAMESPACE=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace)

curl --cacert $CACERT \
  -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/$NAMESPACE/configmaps
```

---

## 튜토리얼 연결

### Step 4: 인증서 생성

튜토리얼에서 생성하는 인증서의 CN/O 값이 중요한 이유:

```
┌─────────────────────────────────────────────────────────────────┐
│  인증서              CN                    O                     │
├─────────────────────────────────────────────────────────────────┤
│  admin.pem          admin                 system:masters        │
│                     └── 사용자명           └── 클러스터 관리자 그룹│
│                                                                 │
│  worker1.pem        system:node:worker1   system:nodes          │
│                     └── Node Authorizer가  └── kubelet 그룹      │
│                        인식하는 형식                              │
│                                                                 │
│  kube-scheduler.pem system:kube-scheduler  (없음)               │
│                     └── 기본 ClusterRoleBinding과 매칭           │
└─────────────────────────────────────────────────────────────────┘
```

### Step 5: kubeconfig 생성

각 컴포넌트별 kubeconfig 파일의 역할:

| 파일 | 사용 주체 | 연결 대상 |
|------|----------|----------|
| `admin.kubeconfig` | kubectl (관리자) | API Server |
| `kube-controller-manager.kubeconfig` | Controller Manager | API Server (localhost) |
| `kube-scheduler.kubeconfig` | Scheduler | API Server (localhost) |
| `worker1.kubeconfig` | worker1의 kubelet | API Server (LB) |
| `kube-proxy.kubeconfig` | kube-proxy | API Server (LB) |

### Step 10: RBAC 설정

kubelet이 API 서버에 접근하려면 추가 RBAC 설정이 필요합니다:

```yaml
# kubelet이 API 서버에서 필요한 정보를 조회할 수 있도록 허용
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: system:kube-apiserver-to-kubelet
rules:
- apiGroups: [""]
  resources:
  - nodes/proxy
  - nodes/stats
  - nodes/log
  - nodes/spec
  - nodes/metrics
  verbs: ["*"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: system:kube-apiserver
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:kube-apiserver-to-kubelet
subjects:
- apiGroup: rbac.authorization.k8s.io
  kind: User
  name: kubernetes   # API 서버의 CN
```

---

## 더 깊이 알아보기

### 인증 디버깅

```bash
# 현재 사용자 정보 확인
kubectl auth whoami

# 특정 작업 권한 확인
kubectl auth can-i create pods
kubectl auth can-i create pods --namespace=kube-system
kubectl auth can-i create pods --as=jane  # 다른 사용자로 확인

# 모든 권한 나열
kubectl auth can-i --list

# 인증서에서 사용자 정보 확인
openssl x509 -in admin.pem -noout -subject
# Subject: CN = admin, O = system:masters
```

### RBAC 트러블슈팅

```bash
# 특정 사용자의 권한 확인
kubectl auth can-i --list --as=jane

# 특정 ServiceAccount의 권한 확인
kubectl auth can-i --list \
  --as=system:serviceaccount:default:my-app-sa

# Role/RoleBinding 조회
kubectl get roles,rolebindings -n development
kubectl describe rolebinding read-pods -n development

# ClusterRole/ClusterRoleBinding 조회
kubectl get clusterroles,clusterrolebindings
kubectl describe clusterrolebinding cluster-admin
```

### 보안 모범 사례

1. **최소 권한 원칙**: 필요한 권한만 부여
   ```yaml
   # 나쁜 예: 모든 권한
   verbs: ["*"]
   
   # 좋은 예: 필요한 권한만
   verbs: ["get", "list"]
   ```

2. **ResourceNames 활용**: 특정 리소스만 접근 허용
   ```yaml
   rules:
   - apiGroups: [""]
     resources: ["secrets"]
     resourceNames: ["my-app-secret"]  # 이 시크릿만
     verbs: ["get"]
   ```

3. **네임스페이스 격리**: ClusterRole 대신 Role 사용
   ```yaml
   # ClusterRole 대신 Role 사용 권장
   kind: Role  # ClusterRole (X)
   metadata:
     namespace: my-app  # 범위 제한
   ```

4. **ServiceAccount 분리**: Pod별로 다른 ServiceAccount 사용
   ```yaml
   # 각 애플리케이션마다 별도 ServiceAccount
   serviceAccountName: my-specific-app-sa
   ```

---

## 용어 정리

| 용어 | 설명 |
|------|------|
| **인증 (Authentication)** | 클라이언트의 신원을 확인하는 과정. "너는 누구인가?" |
| **인가 (Authorization)** | 인증된 사용자의 권한을 확인하는 과정. "너는 무엇을 할 수 있는가?" |
| **CN (Common Name)** | X.509 인증서의 주체 이름. Kubernetes에서 사용자명으로 사용 |
| **O (Organization)** | X.509 인증서의 조직. Kubernetes에서 그룹으로 사용 |
| **Subject** | RBAC에서 권한을 부여받는 대상. User, Group, 또는 ServiceAccount |
| **Role** | 네임스페이스 범위의 권한 집합 |
| **ClusterRole** | 클러스터 범위의 권한 집합 |
| **RoleBinding** | Subject와 Role을 연결. 네임스페이스 범위 |
| **ClusterRoleBinding** | Subject와 ClusterRole을 연결. 클러스터 범위 |
| **ServiceAccount** | Pod가 API 서버에 접근할 때 사용하는 신원 |
| **kubeconfig** | kubectl이 API 서버에 연결하기 위한 설정 파일 |
| **Context** | kubeconfig에서 클러스터와 사용자의 조합 |
| **Bearer Token** | HTTP Authorization 헤더에 포함하여 전송하는 인증 토큰 |
| **Bound Token** | 시간 제한과 audience가 있는 ServiceAccount 토큰 (v1.24+) |

---

## 다음 단계

이 문서에서 배운 개념은 다음 단계에서 활용됩니다:

- **Step 5 (kubeconfig 생성)**: clusters, users, contexts 구조를 사용하여 각 컴포넌트의 kubeconfig 파일 생성
- **Step 10 (RBAC 설정)**: kubelet이 API 서버에 접근할 수 있도록 ClusterRole과 ClusterRoleBinding 생성

인증과 RBAC를 이해하면 Kubernetes 보안 모델의 핵심을 파악한 것입니다. 이제 튜토리얼의 인증서와 kubeconfig 설정이 왜 그런 방식으로 구성되는지 명확하게 이해할 수 있습니다.
