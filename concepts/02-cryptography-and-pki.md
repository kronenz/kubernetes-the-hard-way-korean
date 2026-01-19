# 암호학과 PKI 기초 (Cryptography and PKI Fundamentals)

Kubernetes 클러스터의 보안은 **암호학(Cryptography)**과 **공개 키 기반 구조(Public Key Infrastructure, PKI)**를 기반으로 합니다. 이 문서는 Kubernetes The Hard Way 튜토리얼에서 인증서를 생성하고 관리하는 과정을 이해하기 위한 필수 개념을 설명합니다.

---

## 이 문서를 읽어야 하는 시점

> **Step 4, 5, 6을 진행하기 전에 읽으세요.**
> 
> - **Step 4**: CA 및 TLS 인증서 생성
> - **Step 5**: Kubernetes 인증 구성 파일 생성 (kubeconfig)
> - **Step 6**: 데이터 암호화 구성 및 키 생성
>
> 이 단계들에서 10개 이상의 인증서를 생성하게 됩니다. 왜 이렇게 많은 인증서가 필요한지, 각 인증서가 어떤 역할을 하는지 이해하지 않으면 튜토리얼을 따라가기 어렵습니다.

---

## 핵심 개념 (30초 요약)

| 개념 | 한 줄 설명 |
|------|-----------|
| **대칭 암호화** | 하나의 키로 암호화/복호화 (빠름, 키 공유 문제) |
| **비대칭 암호화** | 공개키로 암호화, 개인키로 복호화 (느림, 키 공유 문제 해결) |
| **X.509 인증서** | "이 공개키는 이 사람의 것입니다"라는 디지털 증명서 |
| **CA (인증 기관)** | 인증서를 발급하고 서명하는 신뢰받는 기관 |
| **TLS 핸드셰이크** | 두 컴퓨터가 안전한 통신 채널을 수립하는 과정 |
| **인증서 체인** | Root CA → Intermediate CA → 최종 인증서의 신뢰 연결고리 |

**Kubernetes에서의 핵심 포인트:**
- 모든 컴포넌트 간 통신은 **상호 TLS(mTLS)**로 암호화됩니다
- 각 컴포넌트는 자신만의 인증서를 가지며, 이를 통해 **신원을 증명**합니다
- **CA 인증서**는 모든 인증서의 신뢰 기반입니다

---

## 개념 설명

### 1. 대칭 vs 비대칭 암호화

암호화는 데이터를 읽을 수 없는 형태로 변환하는 과정입니다. 암호화된 데이터는 올바른 키가 있어야만 복호화할 수 있습니다.

#### 대칭 암호화 (Symmetric Encryption)

대칭 암호화는 **동일한 키**를 사용하여 암호화와 복호화를 수행합니다.

```
원본 데이터 ──[비밀 키]──▶ 암호화된 데이터 ──[같은 비밀 키]──▶ 원본 데이터
```

**대표 알고리즘:**
- **AES (Advanced Encryption Standard)**: 현재 가장 널리 사용되는 대칭 암호화 알고리즘
  - AES-128, AES-256: 숫자는 키 길이(비트)를 의미
- **ChaCha20**: 모바일 환경에서 AES보다 빠른 대안

**장점:**
- 매우 빠름 (비대칭 대비 100~1000배)
- 대용량 데이터 암호화에 적합

**단점:**
- **키 공유 문제(Key Distribution Problem)**: 안전하게 키를 공유하기 어려움
- 통신 당사자마다 별도의 키 필요 (N명이 통신하려면 N(N-1)/2개의 키 필요)

**Kubernetes에서의 사용:**
- etcd에 저장되는 Secret 데이터 암호화 (AES-CBC 또는 AES-GCM)
- TLS 연결 수립 후 실제 데이터 전송

```bash
# Step 6에서 생성하는 암호화 키
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
# 32바이트 = 256비트 AES 키
```

#### 비대칭 암호화 (Asymmetric Encryption)

비대칭 암호화는 **두 개의 수학적으로 연결된 키**를 사용합니다:
- **공개 키(Public Key)**: 누구에게나 공개 가능
- **개인 키(Private Key)**: 반드시 비밀로 유지

```
원본 데이터 ──[공개 키]──▶ 암호화된 데이터 ──[개인 키]──▶ 원본 데이터
                                              (소유자만 복호화 가능)
```

**대표 알고리즘:**
- **RSA**: 큰 소수의 곱셈을 기반으로 함 (2048비트 이상 권장)
- **ECDSA (Elliptic Curve Digital Signature Algorithm)**: 타원 곡선 기반, RSA보다 짧은 키로 동등한 보안
- **Ed25519**: 최신 타원 곡선 알고리즘, 빠르고 안전

**장점:**
- 키 공유 문제 해결 (공개 키는 안전하게 배포 가능)
- 디지털 서명 가능 (개인 키로 서명, 공개 키로 검증)

**단점:**
- 느림 (대칭 암호화 대비 100~1000배)
- 대용량 데이터 직접 암호화에 부적합

**Kubernetes에서의 사용:**
- 인증서의 공개 키/개인 키 쌍
- TLS 핸드셰이크 중 키 교환
- 서비스 어카운트 토큰 서명

```bash
# cfssl로 RSA 2048비트 키 쌍 생성
# CSR의 key 섹션에서 정의
{
  "key": {
    "algo": "rsa",
    "size": 2048
  }
}
```

#### 하이브리드 암호화: 두 방식의 결합

실제 TLS 통신에서는 **두 방식을 결합**합니다:

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Server as 서버
    
    Note over Client,Server: 1. 비대칭 암호화로 세션 키 교환
    Client->>Server: 서버의 공개 키로 암호화된 세션 키
    Server->>Server: 개인 키로 세션 키 복호화
    
    Note over Client,Server: 2. 대칭 암호화로 실제 데이터 전송
    Client->>Server: 세션 키로 암호화된 데이터
    Server->>Client: 세션 키로 암호화된 응답
```

1. **핸드셰이크 단계**: 비대칭 암호화로 **세션 키(Session Key)** 안전하게 교환
2. **데이터 전송 단계**: 세션 키를 사용한 대칭 암호화로 빠른 통신

---

### 2. X.509 인증서

X.509는 **공개 키 인증서의 국제 표준 형식**입니다. 인증서는 "이 공개 키가 특정 주체(Subject)의 것임을 인증 기관이 보증한다"는 디지털 문서입니다.

#### 인증서의 필요성

공개 키만으로는 **신원을 증명할 수 없습니다**:
- 누군가 "나는 API 서버입니다"라고 주장하며 공개 키를 보내도, 진짜인지 알 수 없음
- 중간자 공격(Man-in-the-Middle Attack)에 취약

인증서는 **신뢰할 수 있는 제3자(CA)**가 "이 공개 키는 정말 API 서버의 것입니다"라고 서명해주는 것입니다.

#### X.509 인증서 구조

```
┌─────────────────────────────────────────────────────────────┐
│                    X.509 인증서                              │
├─────────────────────────────────────────────────────────────┤
│ Version: 3                                                  │
│ Serial Number: 고유 식별 번호                                │
├─────────────────────────────────────────────────────────────┤
│ Signature Algorithm: sha256WithRSAEncryption                │
├─────────────────────────────────────────────────────────────┤
│ Issuer (발급자):                                            │
│   C=KR, ST=Seoul, L=Seoul, O=Kubernetes, OU=CA              │
│   CN=Kubernetes                                             │
├─────────────────────────────────────────────────────────────┤
│ Validity (유효 기간):                                        │
│   Not Before: Jan 1 00:00:00 2024 UTC                      │
│   Not After:  Jan 1 00:00:00 2025 UTC                      │
├─────────────────────────────────────────────────────────────┤
│ Subject (주체):                                             │
│   C=KR, ST=Seoul, L=Seoul, O=system:masters                 │
│   OU=Kubernetes The Hard Way, CN=admin                      │
├─────────────────────────────────────────────────────────────┤
│ Subject Public Key Info:                                    │
│   Algorithm: rsaEncryption                                  │
│   Public Key: (2048 bit)                                    │
├─────────────────────────────────────────────────────────────┤
│ X509v3 Extensions:                                          │
│   Key Usage: Digital Signature, Key Encipherment            │
│   Extended Key Usage: TLS Web Server Auth, TLS Web Client   │
│   Subject Alternative Name:                                 │
│     DNS:kubernetes, DNS:kubernetes.default                  │
│     IP:10.32.0.1, IP:192.168.1.10                          │
├─────────────────────────────────────────────────────────────┤
│ Signature:                                                  │
│   발급자(CA)의 개인 키로 서명된 값                            │
└─────────────────────────────────────────────────────────────┘
```

#### 주요 필드 상세 설명

| 필드 | 설명 | Kubernetes에서의 의미 |
|------|------|---------------------|
| **Subject (주체)** | 인증서 소유자 정보 | 컴포넌트의 신원 |
| **Issuer (발급자)** | 인증서를 발급한 CA 정보 | 신뢰의 근원 |
| **Validity (유효 기간)** | 인증서 유효 시작/종료 시간 | 보안을 위해 제한됨 |
| **Public Key** | 주체의 공개 키 | 암호화/검증에 사용 |
| **Extensions** | 추가 속성 (SAN, Key Usage 등) | 용도 제한 및 대체 이름 |
| **Signature** | CA의 디지털 서명 | 인증서 무결성 보증 |

#### Subject 필드의 구성 요소

```bash
# CSR에서 Subject 정의
{
  "CN": "admin",                        # Common Name: 주체의 이름
  "names": [
    {
      "C": "KR",                        # Country: 국가
      "ST": "Seoul",                    # State: 시/도
      "L": "Seoul",                     # Locality: 도시
      "O": "system:masters",            # Organization: 조직 (Kubernetes 그룹)
      "OU": "Kubernetes The Hard Way"   # Organizational Unit: 부서
    }
  ]
}
```

**Kubernetes에서 Subject 필드의 특별한 의미:**

| 필드 | Kubernetes 인증에서의 의미 |
|------|--------------------------|
| **CN (Common Name)** | **사용자 이름** 또는 **컴포넌트 이름** |
| **O (Organization)** | **그룹 멤버십** (RBAC에서 중요) |

예시:
- `CN=admin, O=system:masters` → `admin` 사용자, `system:masters` 그룹
- `CN=system:node:worker-0, O=system:nodes` → `worker-0` 노드, `system:nodes` 그룹

#### Extensions (확장 필드)

X.509v3에서 추가된 확장 필드들입니다:

**1. Key Usage (키 용도)**
```
Digital Signature    - 디지털 서명 생성
Key Encipherment     - 키 암호화 (키 교환에 사용)
Certificate Sign     - 인증서 서명 (CA만 해당)
```

**2. Extended Key Usage (확장된 키 용도)**
```
TLS Web Server Authentication  - 서버 인증서로 사용 가능
TLS Web Client Authentication  - 클라이언트 인증서로 사용 가능
```

**3. Subject Alternative Name (SAN, 주체 대체 이름)**

하나의 인증서로 여러 이름/주소를 인증할 때 사용합니다:

```bash
# API 서버 인증서의 SAN (cfssl -hostname 옵션)
-hostname=10.32.0.1,${CONTROLLER_IP},127.0.0.1,kubernetes,kubernetes.default,...
```

이를 통해 API 서버는 다음 모든 이름으로 접근해도 유효한 인증서를 제공할 수 있습니다:
- `https://10.32.0.1:6443`
- `https://192.168.1.10:6443`
- `https://kubernetes.default.svc:6443`

---

### 3. 인증 기관과 인증서 체인

#### 인증 기관 (Certificate Authority, CA)

**CA**는 인증서를 발급하고 서명하는 신뢰받는 기관입니다.

```mermaid
flowchart TD
    subgraph CA["인증 기관 (CA)"]
        CAPrivate["CA 개인 키<br/>(ca-key.pem)"]
        CAPublic["CA 인증서<br/>(ca.pem)"]
    end
    
    subgraph Request["인증서 요청"]
        CSR["CSR<br/>(Certificate Signing Request)"]
    end
    
    subgraph Result["발급된 인증서"]
        Cert["서명된 인증서<br/>(xxx.pem)"]
    end
    
    CSR --> |"서명 요청"| CA
    CAPrivate --> |"서명"| Cert
    CAPublic --> |"검증에 사용"| Verifier["검증자"]
    Cert --> |"검증"| Verifier
```

**CA의 역할:**
1. 인증서 발급 요청(CSR) 수신
2. 요청자의 신원 확인
3. CA 개인 키로 인증서에 서명
4. 서명된 인증서 반환

#### 인증서 체인 (Certificate Chain)

실제 PKI 환경에서는 계층적 신뢰 구조를 사용합니다:

```mermaid
flowchart TD
    subgraph RootCA["Root CA (최상위)"]
        Root["Root CA 인증서<br/>자체 서명 (Self-signed)<br/>오프라인 보관"]
    end
    
    subgraph IntermediateCA["Intermediate CA (중간)"]
        Inter["Intermediate CA 인증서<br/>Root CA가 서명<br/>일상적인 발급 업무"]
    end
    
    subgraph EndEntity["End Entity (최종)"]
        Server["서버 인증서"]
        Client["클라이언트 인증서"]
    end
    
    Root --> |"서명"| Inter
    Inter --> |"서명"| Server
    Inter --> |"서명"| Client
    
    style Root fill:#ff6b6b,stroke:#333,stroke-width:2px
    style Inter fill:#ffd93d,stroke:#333,stroke-width:2px
    style Server fill:#6bcb77,stroke:#333,stroke-width:2px
    style Client fill:#6bcb77,stroke:#333,stroke-width:2px
```

**계층 구조의 이점:**
1. **보안**: Root CA 키는 오프라인 보관, 노출 위험 최소화
2. **유연성**: Intermediate CA 침해 시 해당 CA만 폐기하면 됨
3. **확장성**: 여러 Intermediate CA로 역할 분리 가능

#### Kubernetes Hard Way의 인증서 체인

이 튜토리얼에서는 **단순화된 2-레벨 구조**를 사용합니다:

```mermaid
flowchart TD
    subgraph KubernetesCA["Kubernetes CA"]
        CA["CA 인증서<br/>(ca.pem)<br/>자체 서명"]
        CAKey["CA 개인 키<br/>(ca-key.pem)"]
    end
    
    subgraph ControlPlane["컨트롤 플레인 인증서"]
        APIServer["API Server<br/>(kubernetes.pem)"]
        ControllerManager["Controller Manager<br/>(kube-controller-manager.pem)"]
        Scheduler["Scheduler<br/>(kube-scheduler.pem)"]
        ServiceAccount["Service Account<br/>(service-account.pem)"]
    end
    
    subgraph DataStore["데이터 저장소"]
        Etcd["etcd<br/>(etcd.pem)"]
    end
    
    subgraph Workers["워커 노드 인증서"]
        Kubelet0["kubelet worker-0<br/>(worker-0.pem)"]
        Kubelet1["kubelet worker-1<br/>(worker-1.pem)"]
        KubeProxy["kube-proxy<br/>(kube-proxy.pem)"]
    end
    
    subgraph Admin["관리자"]
        AdminCert["admin<br/>(admin.pem)"]
    end
    
    CA --> |"서명"| APIServer
    CA --> |"서명"| ControllerManager
    CA --> |"서명"| Scheduler
    CA --> |"서명"| ServiceAccount
    CA --> |"서명"| Etcd
    CA --> |"서명"| Kubelet0
    CA --> |"서명"| Kubelet1
    CA --> |"서명"| KubeProxy
    CA --> |"서명"| AdminCert
    
    style CA fill:#ff6b6b,stroke:#333,stroke-width:2px
```

#### 인증서 검증 과정

클라이언트가 서버의 인증서를 검증하는 과정:

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Server as 서버
    participant CA as 신뢰된 CA 목록
    
    Client->>Server: 1. 연결 요청
    Server->>Client: 2. 서버 인증서 전송
    
    Note over Client: 3. 인증서 검증 시작
    Client->>Client: 3a. 인증서 만료 확인
    Client->>Client: 3b. 인증서 용도 확인 (Server Auth)
    Client->>CA: 3c. 발급자(Issuer) 확인
    CA->>Client: 3d. CA 인증서로 서명 검증
    Client->>Client: 3e. 호스트명/IP 확인 (SAN)
    
    alt 검증 성공
        Client->>Server: 4. 통신 계속
    else 검증 실패
        Client->>Client: 4. 연결 거부
    end
```

---

### 4. TLS 핸드셰이크

TLS(Transport Layer Security)는 네트워크 통신을 암호화하는 프로토콜입니다. TLS 핸드셰이크는 안전한 통신 채널을 수립하는 과정입니다.

#### TLS 1.2 핸드셰이크 (상세)

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버
    
    Note over C,S: === 1. Hello 교환 ===
    C->>S: ClientHello<br/>- 지원 TLS 버전<br/>- 지원 암호 스위트<br/>- 클라이언트 랜덤
    S->>C: ServerHello<br/>- 선택된 TLS 버전<br/>- 선택된 암호 스위트<br/>- 서버 랜덤
    
    Note over C,S: === 2. 인증서 교환 ===
    S->>C: Certificate<br/>- 서버 인증서 체인
    S->>C: ServerKeyExchange<br/>- 키 교환 파라미터
    S->>C: CertificateRequest (선택적)<br/>- 클라이언트 인증서 요청
    S->>C: ServerHelloDone
    
    Note over C,S: === 3. 클라이언트 응답 ===
    C->>C: 서버 인증서 검증
    C->>S: Certificate (선택적)<br/>- 클라이언트 인증서
    C->>S: ClientKeyExchange<br/>- Pre-master Secret (공개키로 암호화)
    C->>S: CertificateVerify (선택적)<br/>- 클라이언트 개인키로 서명
    C->>S: ChangeCipherSpec<br/>- "이제부터 암호화"
    C->>S: Finished (암호화됨)
    
    Note over C,S: === 4. 서버 완료 ===
    S->>C: ChangeCipherSpec
    S->>C: Finished (암호화됨)
    
    Note over C,S: === 5. 암호화된 통신 시작 ===
    C->>S: 암호화된 애플리케이션 데이터
    S->>C: 암호화된 애플리케이션 응답
```

#### 핸드셰이크 단계별 설명

**1단계: Hello 교환**
- 클라이언트가 지원하는 암호화 방식 목록 전송
- 서버가 사용할 암호화 방식 선택
- 양측 모두 랜덤 값 생성 (키 생성에 사용)

**2단계: 인증서 교환**
- 서버가 자신의 인증서 전송
- mTLS의 경우, 서버가 클라이언트 인증서도 요청
- 키 교환에 필요한 파라미터 전송

**3단계: 클라이언트 응답**
- 서버 인증서의 유효성 검증
- Pre-master Secret 생성 및 전송
- mTLS의 경우, 클라이언트 인증서 및 서명 전송

**4단계: 세션 키 생성**
- 양측 모두 동일한 세션 키 계산:
  - Master Secret = PRF(Pre-master Secret, Client Random, Server Random)
  - Session Keys = PRF(Master Secret, Client Random, Server Random)

**5단계: 암호화 통신**
- 세션 키로 대칭 암호화된 통신 시작

#### 상호 TLS (Mutual TLS, mTLS)

Kubernetes에서는 **mTLS**를 사용하여 **양방향 인증**을 수행합니다:

```
일반 TLS:    클라이언트 → 서버 인증서 검증 (서버만 신원 증명)
mTLS:        클라이언트 ↔ 서버 인증서 검증 (양측 모두 신원 증명)
```

**mTLS의 장점:**
- 서버도 클라이언트가 누구인지 확인 가능
- API 서버가 kubelet, controller-manager 등의 신원을 검증
- 미인가 클라이언트의 접근 차단

---

## Kubernetes에서의 인증서

Kubernetes는 다양한 컴포넌트가 상호 통신하며, 각 통신에 인증서가 사용됩니다.

### 컴포넌트별 인증서 관계도

```mermaid
flowchart TB
    subgraph External["외부"]
        Admin["관리자<br/>(kubectl)"]
    end
    
    subgraph ControlPlane["컨트롤 플레인 노드"]
        subgraph APIServerBox["API Server"]
            APIServer["kube-apiserver"]
        end
        
        subgraph Controllers["컨트롤러"]
            CM["kube-controller-manager"]
            Sched["kube-scheduler"]
        end
        
        subgraph EtcdBox["etcd"]
            Etcd["etcd"]
        end
    end
    
    subgraph WorkerNodes["워커 노드"]
        subgraph Worker0["worker-0"]
            Kubelet0["kubelet"]
            Proxy0["kube-proxy"]
        end
        
        subgraph Worker1["worker-1"]
            Kubelet1["kubelet"]
            Proxy1["kube-proxy"]
        end
    end
    
    Admin -->|"admin.pem<br/>클라이언트 인증"| APIServer
    
    CM -->|"kube-controller-manager.pem<br/>클라이언트 인증"| APIServer
    Sched -->|"kube-scheduler.pem<br/>클라이언트 인증"| APIServer
    
    APIServer -->|"kubernetes.pem<br/>서버 인증"| Admin
    APIServer -->|"etcd.pem<br/>클라이언트 인증"| Etcd
    
    Etcd -->|"etcd.pem<br/>서버 인증"| APIServer
    
    Kubelet0 -->|"worker-0.pem<br/>클라이언트 인증"| APIServer
    Kubelet1 -->|"worker-1.pem<br/>클라이언트 인증"| APIServer
    
    Proxy0 -->|"kube-proxy.pem<br/>클라이언트 인증"| APIServer
    Proxy1 -->|"kube-proxy.pem<br/>클라이언트 인증"| APIServer
    
    APIServer -->|"kubernetes.pem<br/>서버 인증"| Kubelet0
    APIServer -->|"kubernetes.pem<br/>서버 인증"| Kubelet1
```

### API 서버 인증서

**파일**: `kubernetes.pem`, `kubernetes-key.pem`

API 서버는 클러스터의 중심입니다. **서버 인증서**로 자신의 신원을 증명합니다.

```bash
# CSR 생성 (Step 4)
{
  "CN": "kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "Kubernetes",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}

# 중요: SAN (Subject Alternative Name) 설정
cfssl gencert \
  -hostname=10.32.0.1,${CONTROLLER_IP},127.0.0.1,kubernetes,kubernetes.default,... \
  ...
```

**SAN에 포함되는 값들:**
| 값 | 용도 |
|----|------|
| `10.32.0.1` | 클러스터 내부 Service IP (첫 번째 IP) |
| `${CONTROLLER_IP}` | 컨트롤 플레인 노드의 실제 IP |
| `127.0.0.1` | localhost 접근 |
| `kubernetes` | 짧은 DNS 이름 |
| `kubernetes.default` | default 네임스페이스 DNS |
| `kubernetes.default.svc` | Service DNS |
| `kubernetes.default.svc.cluster.local` | 전체 FQDN |

### kubelet 인증서

**파일**: `worker-0.pem`, `worker-0-key.pem` (노드별 생성)

각 워커 노드의 kubelet은 **클라이언트 인증서**로 API 서버에 인증합니다.

```bash
# CSR 생성 (Step 4)
{
  "CN": "system:node:worker-0",          # 중요: system:node: 접두사
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:nodes",                # 중요: system:nodes 그룹
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}

# 노드별 hostname 설정
cfssl gencert \
  -hostname=worker-0,${WORKER_0_IP} \
  ...
```

**핵심 포인트:**
- **CN**: `system:node:<노드명>` 형식 필수 (Node Authorizer 인식)
- **O**: `system:nodes` 그룹 필수
- **hostname**: 노드 이름과 IP 포함

### etcd 인증서

**파일**: `etcd.pem`, `etcd-key.pem`

etcd는 클러스터의 모든 상태를 저장하는 분산 저장소입니다.

```bash
# CSR 생성 (Step 4)
{
  "CN": "etcd",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "etcd",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}

cfssl gencert \
  -hostname=${CONTROLLER_IP},127.0.0.1 \
  ...
```

**etcd 인증서 사용 위치:**
- etcd 서버 → 피어(다른 etcd 노드) 통신
- etcd 서버 → 클라이언트(API 서버) 통신
- API 서버 → etcd 연결 시 클라이언트 인증

### 서비스 어카운트 키

**파일**: `service-account.pem`, `service-account-key.pem`

Service Account 토큰 서명에 사용되는 특별한 키 쌍입니다.

```bash
# CSR 생성 (Step 4)
{
  "CN": "service-accounts",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  ...
}
```

**용도:**
- **Controller Manager**: 개인 키로 Service Account 토큰 서명
- **API Server**: 공개 키로 토큰 검증

```bash
# Controller Manager 설정
--service-account-private-key-file=/var/lib/kubernetes/service-account-key.pem

# API Server 설정
--service-account-key-file=/var/lib/kubernetes/service-account.pem
```

### 컨트롤러 매니저, 스케줄러 인증서

**파일**: `kube-controller-manager.pem`, `kube-scheduler.pem`

컨트롤 플레인 컴포넌트들의 **클라이언트 인증서**입니다.

```bash
# Controller Manager CSR
{
  "CN": "system:kube-controller-manager",    # 컴포넌트 이름
  "names": [
    {
      "O": "system:kube-controller-manager"  # 동일 그룹
    }
  ]
}

# Scheduler CSR
{
  "CN": "system:kube-scheduler",
  "names": [
    {
      "O": "system:kube-scheduler"
    }
  ]
}
```

### 관리자 인증서

**파일**: `admin.pem`, `admin-key.pem`

클러스터 관리자용 **클라이언트 인증서**입니다.

```bash
{
  "CN": "admin",
  "names": [
    {
      "O": "system:masters"    # 슈퍼유저 그룹
    }
  ]
}
```

**`system:masters` 그룹의 특별함:**
- Kubernetes의 built-in 슈퍼유저 그룹
- 모든 리소스에 대한 전체 권한
- RBAC을 우회하는 유일한 그룹

### kube-proxy 인증서

**파일**: `kube-proxy.pem`, `kube-proxy-key.pem`

각 노드의 kube-proxy가 API 서버에 인증할 때 사용합니다.

```bash
{
  "CN": "system:kube-proxy",
  "names": [
    {
      "O": "system:node-proxier"
    }
  ]
}
```

---

## 인증서 도구 사용법

### cfssl

**cfssl**은 CloudFlare가 개발한 PKI/TLS 도구입니다. JSON 기반 설정으로 인증서를 쉽게 생성할 수 있습니다.

#### 설치

```bash
# Linux (AMD64)
wget https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssl_1.6.4_linux_amd64
wget https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssljson_1.6.4_linux_amd64

mv cfssl_1.6.4_linux_amd64 /usr/local/bin/cfssl
mv cfssljson_1.6.4_linux_amd64 /usr/local/bin/cfssljson
chmod +x /usr/local/bin/cfssl /usr/local/bin/cfssljson
```

#### CA 생성

```bash
# 1. CA 설정 파일 생성
cat > ca-config.json <<EOF
{
  "signing": {
    "default": {
      "expiry": "8760h"           # 기본 만료: 1년
    },
    "profiles": {
      "kubernetes": {             # 프로파일 이름
        "usages": [
          "signing",              # CA 서명 용도
          "key encipherment",     # 키 암호화
          "server auth",          # 서버 인증
          "client auth"           # 클라이언트 인증
        ],
        "expiry": "8760h"
      }
    }
  }
}
EOF

# 2. CA CSR 파일 생성
cat > ca-csr.json <<EOF
{
  "CN": "Kubernetes",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "Kubernetes",
      "OU": "CA",
      "ST": "Seoul"
    }
  ]
}
EOF

# 3. CA 인증서 생성 (자체 서명)
cfssl gencert -initca ca-csr.json | cfssljson -bare ca
```

**생성되는 파일:**
- `ca.pem`: CA 인증서 (공개)
- `ca-key.pem`: CA 개인 키 (비밀)
- `ca.csr`: 인증서 서명 요청 (참조용)

#### 인증서 생성

```bash
# 1. CSR 파일 생성
cat > admin-csr.json <<EOF
{
  "CN": "admin",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:masters",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}
EOF

# 2. 인증서 생성 (CA로 서명)
cfssl gencert \
  -ca=ca.pem \                    # CA 인증서
  -ca-key=ca-key.pem \            # CA 개인 키
  -config=ca-config.json \        # CA 설정
  -profile=kubernetes \           # 사용할 프로파일
  admin-csr.json | cfssljson -bare admin
```

#### SAN을 포함한 인증서 생성

```bash
# -hostname 옵션으로 SAN 지정
cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -hostname=10.32.0.1,192.168.1.10,127.0.0.1,kubernetes,kubernetes.default \
  -profile=kubernetes \
  kubernetes-csr.json | cfssljson -bare kubernetes
```

### openssl

**openssl**은 범용 암호화 도구입니다. 인증서 검사, 디버깅에 유용합니다.

#### 인증서 내용 확인

```bash
# 인증서 전체 정보 확인
openssl x509 -in kubernetes.pem -text -noout
```

**출력 예시:**
```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            12:34:56:78:90:ab:cd:ef:...
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C = KR, ST = Seoul, L = Seoul, O = Kubernetes, OU = CA, CN = Kubernetes
        Validity
            Not Before: Jan  1 00:00:00 2024 GMT
            Not After : Jan  1 00:00:00 2025 GMT
        Subject: C = KR, ST = Seoul, L = Seoul, O = Kubernetes, OU = Kubernetes The Hard Way, CN = kubernetes
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                RSA Public-Key: (2048 bit)
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature, Key Encipherment
            X509v3 Extended Key Usage: 
                TLS Web Server Authentication, TLS Web Client Authentication
            X509v3 Subject Alternative Name: 
                DNS:kubernetes, DNS:kubernetes.default, IP Address:10.32.0.1, IP Address:192.168.1.10
```

#### 인증서 특정 필드만 확인

```bash
# Subject 확인
openssl x509 -in admin.pem -subject -noout
# 출력: subject=C = KR, ST = Seoul, L = Seoul, O = system:masters, OU = Kubernetes The Hard Way, CN = admin

# Issuer 확인
openssl x509 -in admin.pem -issuer -noout
# 출력: issuer=C = KR, ST = Seoul, L = Seoul, O = Kubernetes, OU = CA, CN = Kubernetes

# 유효 기간 확인
openssl x509 -in admin.pem -dates -noout
# 출력:
# notBefore=Jan  1 00:00:00 2024 GMT
# notAfter=Jan  1 00:00:00 2025 GMT

# SAN 확인
openssl x509 -in kubernetes.pem -noout -ext subjectAltName
# 출력: X509v3 Subject Alternative Name: 
#         DNS:kubernetes, DNS:kubernetes.default, IP Address:10.32.0.1
```

#### 인증서 검증

```bash
# CA로 인증서 검증
openssl verify -CAfile ca.pem admin.pem
# 출력: admin.pem: OK

# 인증서 체인 검증
openssl verify -CAfile ca.pem -untrusted intermediate.pem server.pem
```

#### 개인 키 확인

```bash
# 개인 키 정보 확인
openssl rsa -in admin-key.pem -text -noout

# 공개 키와 개인 키 매칭 확인
openssl x509 -in admin.pem -noout -modulus | openssl md5
openssl rsa -in admin-key.pem -noout -modulus | openssl md5
# 두 해시값이 같으면 매칭됨
```

#### TLS 연결 테스트

```bash
# 서버 인증서 확인
openssl s_client -connect 192.168.1.10:6443 -CAfile ca.pem

# 상세 정보 출력
openssl s_client -connect 192.168.1.10:6443 -CAfile ca.pem -showcerts

# mTLS 테스트 (클라이언트 인증서 포함)
openssl s_client -connect 192.168.1.10:6443 \
  -CAfile ca.pem \
  -cert admin.pem \
  -key admin-key.pem
```

---

## 더 깊이 알아보기

### 권장 학습 자료

**PKI 기초:**
- [Let's Encrypt: How It Works](https://letsencrypt.org/how-it-works/) - PKI의 실제 동작 이해
- [RFC 5280](https://tools.ietf.org/html/rfc5280) - X.509 인증서 표준 (고급)

**TLS:**
- [TLS 1.3 Explained](https://tls13.xargs.org/) - TLS 1.3 핸드셰이크 상세 시각화
- [High Performance Browser Networking - TLS](https://hpbn.co/transport-layer-security-tls/)

**Kubernetes 보안:**
- [Kubernetes PKI Certificates and Requirements](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Kubernetes Authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)

### 실습 아이디어

1. **인증서 만료 테스트**: 유효 기간이 1분인 인증서를 생성하고 만료 후 동작 확인
2. **잘못된 SAN 테스트**: API 서버 IP가 SAN에 없을 때 어떤 오류가 발생하는지 확인
3. **RBAC 테스트**: 다른 Organization(O)으로 인증서를 생성하고 권한 차이 확인

---

## 용어 정리

| 용어 | 영문 | 설명 |
|------|------|------|
| 대칭 암호화 | Symmetric Encryption | 동일한 키로 암호화/복호화하는 방식 |
| 비대칭 암호화 | Asymmetric Encryption | 공개 키/개인 키 쌍을 사용하는 방식 |
| 공개 키 | Public Key | 누구에게나 공개 가능한 키 |
| 개인 키 | Private Key | 반드시 비밀로 유지해야 하는 키 |
| 인증 기관 (CA) | Certificate Authority | 인증서를 발급하고 서명하는 신뢰 기관 |
| 인증서 | Certificate | 공개 키와 신원 정보를 결합한 디지털 문서 |
| CSR | Certificate Signing Request | 인증서 발급 요청 문서 |
| 인증서 체인 | Certificate Chain | Root CA → Intermediate → End-entity 연결 |
| TLS | Transport Layer Security | 네트워크 통신 암호화 프로토콜 |
| 핸드셰이크 | Handshake | 안전한 통신 채널 수립 과정 |
| mTLS | Mutual TLS | 양방향 인증을 사용하는 TLS |
| SAN | Subject Alternative Name | 인증서의 대체 식별자 목록 |
| CN | Common Name | 인증서 주체의 일반 이름 |
| O | Organization | 조직명 (Kubernetes에서 그룹으로 사용) |
| 세션 키 | Session Key | TLS 연결에서 사용하는 임시 대칭 키 |

---

## 다음 단계

이제 암호학과 PKI의 기초를 이해했습니다. 다음 문서를 계속 읽거나, 튜토리얼 Step 4로 진행하세요:

- **Step 4**: [CA 및 TLS 인증서 생성](../docs/04-provisioning-ca-and-tls-certificates.md)
- **Step 5**: [Kubernetes 인증 구성 파일 생성](../docs/05-generating-kubernetes-configuration-files.md)
- **Step 6**: [데이터 암호화 구성 및 키 생성](../docs/06-generating-data-encryption-config-and-key.md)
