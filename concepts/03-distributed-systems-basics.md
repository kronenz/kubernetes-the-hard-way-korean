# 분산 시스템 기초 (Distributed Systems Basics)

## 이 문서를 읽어야 하는 시점

> **Step 7 (etcd 클러스터 부트스트랩)을 진행하기 전에 읽으세요.**
>
> etcd는 Kubernetes의 모든 클러스터 상태를 저장하는 핵심 구성 요소입니다. etcd가 어떻게 데이터 일관성을 보장하고, 장애 상황에서도 안정적으로 동작하는지 이해하면 클러스터 운영과 문제 해결에 큰 도움이 됩니다.

---

## 핵심 개념 (30초 요약)

| 개념 | 한 줄 설명 |
|------|-----------|
| **CAP 정리** | 분산 시스템은 일관성(C), 가용성(A), 분할 내성(P) 중 최대 2가지만 보장 가능 |
| **Raft** | 리더 기반 합의 알고리즘으로, 과반수 노드가 동의하면 데이터가 커밋됨 |
| **etcd** | Raft를 사용하는 분산 키-값 저장소, Kubernetes의 "뇌" 역할 |
| **쿼럼 (Quorum)** | 과반수 노드 (N/2 + 1), 홀수 개 노드를 권장하는 이유 |

---

## 개념 설명

### 1. CAP 정리 (CAP Theorem)

2000년 에릭 브루어(Eric Brewer)가 제안한 CAP 정리는 분산 시스템의 근본적인 한계를 설명합니다.

#### 세 가지 속성

```
┌─────────────────────────────────────────────────────────────────┐
│                        CAP 정리                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│         Consistency (일관성)                                     │
│              /\                                                  │
│             /  \                                                 │
│            /    \                                                │
│           / CA   \  CP                                           │
│          /  영역  \  영역                                        │
│         /          \                                             │
│        /____________\                                            │
│  Availability        Partition Tolerance                         │
│   (가용성)      AP 영역    (분할 내성)                            │
│                                                                  │
│  ※ 네트워크 분할은 피할 수 없으므로, 실제로는 CP 또는 AP 선택    │
└─────────────────────────────────────────────────────────────────┘
```

**1. 일관성 (Consistency)**
- 모든 노드가 동일한 시점에 같은 데이터를 반환
- 읽기 요청은 항상 가장 최근의 쓰기 결과를 반환
- 예: 계좌 잔액 조회 시 모든 ATM에서 같은 금액 표시

**2. 가용성 (Availability)**
- 모든 요청은 (성공이든 실패든) 응답을 받음
- 시스템의 일부가 실패해도 나머지는 계속 동작
- 예: 일부 서버가 다운되어도 서비스는 계속 응답

**3. 분할 내성 (Partition Tolerance)**
- 네트워크 분할(노드 간 통신 단절)이 발생해도 시스템이 동작
- 분산 시스템에서는 네트워크 문제가 불가피하므로 P는 선택이 아닌 필수
- 예: 데이터센터 간 네트워크 장애 시에도 시스템 운영

#### 왜 3가지를 모두 만족할 수 없는가?

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Node1 as 노드 1
    participant Node2 as 노드 2
    
    Note over Node1, Node2: 네트워크 분할 발생!
    
    Client->>Node1: 쓰기: X = 100
    Node1--xNode2: 복제 실패 (네트워크 단절)
    Node1-->>Client: 쓰기 성공
    
    Client->>Node2: 읽기: X = ?
    
    alt CP 선택 (일관성 우선)
        Node2-->>Client: 에러: 동기화 불가
        Note over Client: 가용성 포기
    else AP 선택 (가용성 우선)
        Node2-->>Client: X = (이전 값)
        Note over Client: 일관성 포기
    end
```

네트워크 분할 상황에서:
- **CP 선택**: 일관성을 위해 동기화가 안 된 노드는 응답 거부 (가용성 희생)
- **AP 선택**: 가용성을 위해 오래된 데이터라도 응답 (일관성 희생)

#### 실제 시스템 예시

| 시스템 | 선택 | 설명 |
|--------|------|------|
| **etcd** | CP | 일관성이 중요한 구성 데이터 저장, 네트워크 분할 시 쓰기 거부 |
| **Cassandra** | AP | 가용성 우선, 결과적 일관성(Eventual Consistency) 제공 |
| **MongoDB** | CP (기본) | 복제 셋의 Primary만 쓰기 허용 |
| **Redis Cluster** | AP | 가용성 우선, 비동기 복제로 데이터 손실 가능 |
| **Zookeeper** | CP | etcd와 유사, 합의 기반 일관성 |

> **Kubernetes가 CP를 선택한 이유**: 클러스터 상태(Pod 스케줄링, 서비스 엔드포인트 등)는 모든 컴포넌트가 동일하게 인식해야 합니다. 잘못된 상태로 인한 중복 스케줄링이나 데이터 불일치보다는, 잠시 쓰기가 실패하는 것이 낫습니다.

---

### 2. Raft 합의 알고리즘 (Raft Consensus Algorithm)

Raft는 2013년 Diego Ongaro와 John Ousterhout가 발표한 합의 알고리즘입니다. 기존의 Paxos보다 이해하기 쉽게 설계되었으며, etcd, Consul, CockroachDB 등에서 사용됩니다.

#### Raft의 핵심 아이디어

1. **리더 선출 (Leader Election)**: 단일 리더가 모든 결정을 내림
2. **로그 복제 (Log Replication)**: 리더가 팔로워에게 로그 엔트리 복제
3. **안전성 (Safety)**: 커밋된 로그는 절대 손실되지 않음

#### 노드의 세 가지 상태

```mermaid
stateDiagram-v2
    [*] --> Follower: 시작
    Follower --> Candidate: 타임아웃<br/>(리더 응답 없음)
    Candidate --> Leader: 과반수 투표 획득
    Candidate --> Follower: 새 리더 발견<br/>또는 투표 실패
    Leader --> Follower: 더 높은 Term 발견
    
    note right of Follower: - 리더의 요청에 응답<br/>- 선거 시 투표
    note right of Candidate: - 선거 시작<br/>- 투표 요청
    note right of Leader: - 클라이언트 요청 처리<br/>- 로그 복제<br/>- 하트비트 전송
```

| 상태 | 역할 |
|------|------|
| **Follower** | 수동적, 리더의 지시에 따름, 선거 시 투표 |
| **Candidate** | 리더가 되고자 선거 시작, 투표 요청 |
| **Leader** | 클라이언트 요청 처리, 로그 복제 관리 |

---

#### 2.1 리더 선출 (Leader Election)

리더 선출은 Raft의 핵심 메커니즘으로, 클러스터에 항상 하나의 리더만 존재하도록 보장합니다.

##### Term (임기)

Term은 Raft의 논리적 시간 단위입니다. 각 Term은 선거로 시작하며, 성공적인 리더가 선출되면 그 리더가 해당 Term 동안 클러스터를 관리합니다.

```
시간 흐름 →

Term 1          Term 2          Term 3          Term 4
┌──────────────┬───────────────┬──────────────┬──────────────→
│   선거       │    선거       │   선거       │    선거
│     ↓        │      ↓        │     ↓        │      ↓
│   리더 A     │   리더 B      │  (실패)      │   리더 C
│   운영 중    │   운영 중     │   재선거     │   운영 중
└──────────────┴───────────────┴──────────────┴──────────────→

- 각 Term은 고유한 숫자로 식별
- Term이 높은 노드가 우선권을 가짐
- 선거 실패 시 새 Term으로 즉시 재선거
```

##### 선거 과정

```mermaid
sequenceDiagram
    participant F1 as 팔로워 1
    participant C as 후보자<br/>(이전 팔로워 2)
    participant F3 as 팔로워 3
    
    Note over F1, F3: 리더 하트비트 타임아웃 발생
    
    C->>C: 1. Term 증가 (Term: 1 → 2)
    C->>C: 2. 자신에게 투표
    
    par 병렬 투표 요청
        C->>F1: RequestVote RPC<br/>(Term=2, 후보자ID, 마지막로그정보)
        C->>F3: RequestVote RPC<br/>(Term=2, 후보자ID, 마지막로그정보)
    end
    
    F1->>F1: 투표 조건 확인
    F3->>F3: 투표 조건 확인
    
    F1-->>C: 투표 승인 (Term=2)
    F3-->>C: 투표 승인 (Term=2)
    
    Note over C: 3표 획득 (과반수 달성!)
    C->>C: 리더로 전환
    
    par 리더십 선언
        C->>F1: AppendEntries (하트비트)
        C->>F3: AppendEntries (하트비트)
    end
    
    Note over F1, F3: 새 리더 인식
```

##### 투표 규칙

노드가 투표를 승인하려면 다음 조건을 **모두** 만족해야 합니다:

1. **Term 확인**: 후보자의 Term이 자신의 Term보다 크거나 같아야 함
2. **중복 투표 방지**: 해당 Term에서 아직 투표하지 않았어야 함 (또는 같은 후보자에게만)
3. **로그 최신성**: 후보자의 로그가 자신의 로그보다 최신이거나 같아야 함

```
로그 최신성 비교 규칙:
1. 마지막 로그 엔트리의 Term이 더 높은 쪽이 최신
2. Term이 같으면, 로그 길이가 더 긴 쪽이 최신

예시:
  후보자 로그: [T1, T1, T2, T3]     ← 마지막 Term: 3
  팔로워 로그: [T1, T1, T2, T2, T2] ← 마지막 Term: 2
  
  → 후보자가 더 최신 (Term 3 > Term 2), 투표 승인
```

##### 선거 타임아웃과 분할 투표 방지

```
선거 타임아웃 (Election Timeout)
├── 범위: 150ms ~ 300ms (무작위)
├── 목적: 동시 선거 방지 (Split Vote)
└── 동작: 타임아웃 발생 시 선거 시작

예시 시나리오 (3노드 클러스터):
  노드 A: 타임아웃 = 180ms → 가장 먼저 선거 시작
  노드 B: 타임아웃 = 250ms → A의 투표 요청 수신
  노드 C: 타임아웃 = 220ms → A의 투표 요청 수신
  
  결과: A가 B, C의 투표를 받아 리더로 선출
```

무작위 타임아웃은 여러 노드가 동시에 선거를 시작하는 **분할 투표(Split Vote)** 문제를 방지합니다.

---

#### 2.2 로그 복제 (Log Replication)

리더가 선출되면, 모든 클라이언트 요청은 리더를 통해 처리됩니다. 리더는 요청을 로그 엔트리로 변환하고 팔로워들에게 복제합니다.

##### 로그 구조

```
로그 (Log) = 순서가 보장된 명령어 시퀀스

┌─────────────────────────────────────────────────────────────────┐
│ 인덱스:   1        2        3        4        5        6       │
├─────────────────────────────────────────────────────────────────┤
│ Term:    [1]      [1]      [1]      [2]      [2]      [2]      │
│ 명령:   x=1      y=2      z=3      x=5      y=7      z=9      │
└─────────────────────────────────────────────────────────────────┘
           │                          │
           └── 커밋됨 (Committed) ────┘
               인덱스 1-4까지 과반수 복제 완료
               
커밋 인덱스 (Commit Index) = 4
└── 이 지점까지의 로그는 안전하게 저장됨
└── 상태 머신에 적용 가능
```

##### 복제 과정 (AppendEntries RPC)

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant L as 리더
    participant F1 as 팔로워 1
    participant F2 as 팔로워 2
    
    C->>L: PUT x=100
    
    L->>L: 1. 로그에 추가<br/>[Term=2, x=100]
    
    par 병렬 복제
        L->>F1: AppendEntries<br/>(prevLogIndex, prevLogTerm,<br/>entries: [x=100])
        L->>F2: AppendEntries<br/>(prevLogIndex, prevLogTerm,<br/>entries: [x=100])
    end
    
    F1->>F1: 2. 일관성 확인<br/>3. 로그에 추가
    F2->>F2: 2. 일관성 확인<br/>3. 로그에 추가
    
    F1-->>L: 성공
    F2-->>L: 성공
    
    Note over L: 과반수(2/3) 복제 완료!
    L->>L: 4. 커밋 인덱스 증가
    L->>L: 5. 상태 머신에 적용
    
    L-->>C: 성공 응답
    
    par 커밋 정보 전파
        L->>F1: AppendEntries<br/>(leaderCommit 업데이트)
        L->>F2: AppendEntries<br/>(leaderCommit 업데이트)
    end
    
    F1->>F1: 6. 상태 머신에 적용
    F2->>F2: 6. 상태 머신에 적용
```

##### AppendEntries RPC 상세

```
AppendEntries 요청 구조:
{
  term:         리더의 현재 Term
  leaderId:     리더 식별자
  prevLogIndex: 새 엔트리 직전 로그의 인덱스
  prevLogTerm:  새 엔트리 직전 로그의 Term
  entries[]:    복제할 로그 엔트리들 (빈 배열이면 하트비트)
  leaderCommit: 리더의 커밋 인덱스
}

일관성 확인 (Log Matching):
팔로워는 자신의 로그에서 prevLogIndex 위치에
prevLogTerm과 일치하는 엔트리가 있는지 확인

일치 → 새 엔트리 추가, 성공 응답
불일치 → 실패 응답, 리더가 prevLogIndex를 감소시켜 재시도
```

##### 로그 불일치 해결

```
상황: 팔로워의 로그가 리더와 다른 경우

리더 로그:    [T1][T1][T2][T3][T3][T3]
               1   2   3   4   5   6

팔로워 로그:  [T1][T1][T2][T2]
               1   2   3   4

해결 과정:
1. 리더가 AppendEntries(prevLogIndex=6) 전송 → 실패
2. 리더가 AppendEntries(prevLogIndex=5) 전송 → 실패  
3. 리더가 AppendEntries(prevLogIndex=4) 전송 → 실패 (Term 불일치)
4. 리더가 AppendEntries(prevLogIndex=3) 전송 → 성공!

팔로워는 인덱스 4부터의 로그를 리더의 것으로 교체:
팔로워 로그:  [T1][T1][T2][T3][T3][T3]
               1   2   3   4   5   6
```

---

#### 2.3 안전성 보장 (Safety Guarantees)

Raft는 다음 속성을 보장하여 데이터 일관성을 유지합니다.

##### 커밋 조건

로그 엔트리가 **커밋**되려면:
1. 리더가 해당 엔트리를 **과반수** 노드에 복제
2. 해당 엔트리의 Term이 **리더의 현재 Term**과 일치

```
왜 "현재 Term" 조건이 필요한가?

시나리오 (안전하지 않은 경우):

시점 1: 리더 S1 (Term 2), 인덱스 3에 [T2] 엔트리 추가
        S1: [T1][T1][T2]  ← 리더
        S2: [T1][T1][T2]  ← 복제됨
        S3: [T1][T1]      ← 아직 복제 안됨
        
시점 2: S1 장애, S3가 Term 3으로 리더 선출
        S3: [T1][T1][T3]  ← 새 리더, 다른 엔트리 추가
        
시점 3: S1 복구, S1이 Term 4로 다시 리더가 됨
        만약 [T2] 엔트리를 "과거 Term이지만 과반수"로 커밋한다면?
        → S3의 [T3] 엔트리와 충돌 발생!

해결책: 리더는 자신의 현재 Term 엔트리가 커밋될 때만 
       이전 Term의 엔트리들도 함께 커밋됨 (간접 커밋)
```

##### 리더 완전성 (Leader Completeness)

> 어떤 Term에서 커밋된 로그 엔트리는 그 이후의 모든 Term의 리더 로그에 반드시 존재한다.

이 속성은 투표 시 **로그 최신성 검사**로 보장됩니다:
- 후보자는 과반수의 투표를 받아야 리더가 됨
- 커밋된 엔트리는 과반수 노드에 존재
- 따라서 후보자는 반드시 커밋된 엔트리를 가진 노드의 투표가 필요
- 로그 최신성 검사로 오래된 로그를 가진 후보자는 투표 획득 불가

##### 상태 머신 안전성 (State Machine Safety)

> 어떤 서버가 주어진 인덱스의 로그 엔트리를 상태 머신에 적용했다면, 다른 서버는 같은 인덱스에 다른 명령을 적용하지 않는다.

```
상태 머신 (State Machine):
로그 엔트리들이 순서대로 적용되는 결정론적 시스템

     로그              상태 머신           상태
┌───────────┐        ┌──────────┐       ┌──────┐
│ x=1       │───────▶│          │──────▶│ x=1  │
│ y=2       │───────▶│  Apply   │──────▶│ y=2  │
│ x=5       │───────▶│          │──────▶│ x=5  │
└───────────┘        └──────────┘       └──────┘

같은 로그 → 같은 순서로 적용 → 같은 최종 상태
```

---

### 3. etcd 아키텍처

etcd는 Raft 합의 알고리즘을 구현한 분산 키-값 저장소입니다. Kubernetes에서 클러스터의 모든 상태를 저장하는 "단일 진실 공급원(Single Source of Truth)"입니다.

#### etcd 클러스터 구조

```mermaid
graph TB
    subgraph "etcd 클러스터"
        subgraph "노드 1 (리더)"
            E1[etcd 서버]
            R1[Raft 모듈]
            S1[저장소<br/>BoltDB]
            W1[WAL]
            E1 --- R1
            R1 --- S1
            R1 --- W1
        end
        
        subgraph "노드 2 (팔로워)"
            E2[etcd 서버]
            R2[Raft 모듈]
            S2[저장소<br/>BoltDB]
            W2[WAL]
            E2 --- R2
            R2 --- S2
            R2 --- W2
        end
        
        subgraph "노드 3 (팔로워)"
            E3[etcd 서버]
            R3[Raft 모듈]
            S3[저장소<br/>BoltDB]
            W3[WAL]
            E3 --- R3
            R3 --- S3
            R3 --- W3
        end
        
        R1 <-->|Raft RPC| R2
        R1 <-->|Raft RPC| R3
        R2 <-->|Raft RPC| R3
    end
    
    Client[클라이언트<br/>kube-apiserver] -->|gRPC| E1
    Client -.->|읽기 가능| E2
    Client -.->|읽기 가능| E3
```

#### 키-값 저장소 구조

etcd는 계층적 키 구조를 사용하며, Kubernetes는 이를 활용하여 리소스를 체계적으로 저장합니다.

```
etcd 키 구조 (Kubernetes):

/registry/
├── pods/
│   ├── default/
│   │   ├── nginx-deployment-abc123
│   │   └── nginx-deployment-def456
│   └── kube-system/
│       ├── coredns-xyz789
│       └── etcd-master
├── services/
│   ├── default/
│   │   └── kubernetes
│   └── kube-system/
│       └── kube-dns
├── deployments/
│   └── default/
│       └── nginx-deployment
├── secrets/
│   └── default/
│       └── my-secret
├── configmaps/
│   └── default/
│       └── my-config
└── ...

키 형식: /registry/<리소스종류>/<네임스페이스>/<이름>
값 형식: Protocol Buffers로 직렬화된 Kubernetes 객체
```

##### MVCC (Multi-Version Concurrency Control)

etcd는 모든 키의 변경 이력을 보존합니다:

```
키: /registry/pods/default/nginx

버전 (Revision):
  Rev 100: { status: "Pending", ... }
  Rev 105: { status: "Running", ... }
  Rev 110: { status: "Running", containers: [...] }
  Rev 120: { status: "Terminating", ... }
  Rev 125: (삭제됨)

현재 Revision: 125
Compact Revision: 100 (이 이전 버전은 정리됨)

장점:
- 특정 시점의 상태 조회 가능
- 낙관적 동시성 제어 (Optimistic Concurrency)
- Watch에서 놓친 이벤트 복구 가능
```

#### Watch 메커니즘

etcd의 Watch는 키의 변경을 실시간으로 감지하는 메커니즘으로, Kubernetes 컨트롤러 패턴의 핵심입니다.

```mermaid
sequenceDiagram
    participant KC as kube-controller-manager
    participant API as kube-apiserver
    participant ETCD as etcd
    
    KC->>API: Watch /pods?resourceVersion=100
    API->>ETCD: Watch /registry/pods<br/>revision > 100
    
    Note over ETCD: Watch 스트림 설정
    
    loop 실시간 이벤트 스트림
        Note over ETCD: Pod 생성 (Rev 101)
        ETCD-->>API: WatchEvent: ADDED<br/>nginx-pod (Rev 101)
        API-->>KC: Pod ADDED 이벤트
        
        Note over ETCD: Pod 수정 (Rev 105)
        ETCD-->>API: WatchEvent: MODIFIED<br/>nginx-pod (Rev 105)
        API-->>KC: Pod MODIFIED 이벤트
        
        Note over ETCD: Pod 삭제 (Rev 110)
        ETCD-->>API: WatchEvent: DELETED<br/>nginx-pod (Rev 110)
        API-->>KC: Pod DELETED 이벤트
    end
    
    KC->>KC: 각 이벤트에 대해<br/>Reconcile 수행
```

##### Watch 특성

```
Watch의 핵심 특성:

1. 효율성
   - Polling 대신 Push 방식
   - 변경이 있을 때만 네트워크 사용
   - 수천 개의 Watch도 효율적으로 처리

2. 순서 보장
   - 이벤트는 Revision 순서로 전달
   - 같은 키의 이벤트는 절대 순서가 뒤바뀌지 않음

3. 신뢰성
   - 연결 끊김 시 resourceVersion으로 이어서 Watch
   - 히스토리가 압축되었으면 처음부터 다시 List

4. 범위 지정
   - 단일 키: /registry/pods/default/nginx
   - 프리픽스: /registry/pods/default/ (모든 default 네임스페이스 Pod)
   - 전체: /registry/pods/ (모든 Pod)
```

#### 트랜잭션 지원

etcd는 원자적 트랜잭션을 지원하여 복잡한 조건부 업데이트가 가능합니다.

```
트랜잭션 문법 (Txn):

IF (조건들)
  THEN (조건이 참일 때 실행할 작업들)
  ELSE (조건이 거짓일 때 실행할 작업들)

예시: Pod 업데이트 (낙관적 동시성 제어)

IF
  mod_revision("/registry/pods/default/nginx") == 105
THEN
  PUT("/registry/pods/default/nginx", newPodSpec)
ELSE
  // 실패 - 다른 클라이언트가 먼저 수정함
  
사용 사례:
- 리소스 버전 충돌 감지 (Kubernetes의 resourceVersion)
- 리더 선출 (kube-scheduler, kube-controller-manager)
- 분산 락
```

```
etcdctl 트랜잭션 예시:

$ etcdctl txn --interactive
compares:
mod("/registry/pods/default/nginx") = "105"

success requests (get, put, delete):
put /registry/pods/default/nginx "updated-value"

failure requests (get, put, delete):
get /registry/pods/default/nginx

# 결과: 조건 만족 시 업데이트, 아니면 현재 값 반환
```

---

## Kubernetes와 etcd

### 왜 etcd인가?

Kubernetes가 etcd를 선택한 이유는 다음과 같습니다:

| 요구사항 | etcd의 제공 기능 |
|----------|-----------------|
| **강한 일관성** | Raft 합의로 모든 노드가 동일한 데이터 보유 |
| **고가용성** | 클러스터링으로 노드 장애 허용 |
| **Watch 지원** | 실시간 변경 감지로 컨트롤러 패턴 구현 |
| **트랜잭션** | 원자적 업데이트로 동시성 문제 해결 |
| **간단한 API** | Key-Value 모델로 쉬운 데이터 모델링 |
| **보안** | TLS 클라이언트 인증, RBAC 지원 |

#### 다른 대안들과의 비교

```
┌──────────────┬────────────┬────────────┬────────────┐
│              │   etcd     │ Zookeeper  │  Consul    │
├──────────────┼────────────┼────────────┼────────────┤
│ 합의 알고리즘 │   Raft     │    ZAB     │   Raft     │
│ 언어         │    Go      │   Java     │    Go      │
│ 데이터 모델  │ Key-Value  │ Hierarchical│ Key-Value │
│ Watch        │    Yes     │    Yes     │    Yes     │
│ 트랜잭션     │    Yes     │   Limited  │    Yes     │
│ 성능         │   높음     │   중간     │   높음     │
│ 운영 복잡도  │   낮음     │   높음     │   중간     │
└──────────────┴────────────┴────────────┴────────────┘

Kubernetes가 etcd를 선택한 추가 이유:
- Go로 작성되어 Kubernetes와 동일 언어
- CNCF 프로젝트로 생태계 통합
- 심플한 HTTP/gRPC API
- 적은 메모리 사용량
```

### 저장되는 데이터

etcd에는 Kubernetes 클러스터의 **모든 상태**가 저장됩니다:

```
저장되는 데이터 종류:

1. 클러스터 구성
   - 노드 정보 (/registry/minions/)
   - 네임스페이스 (/registry/namespaces/)
   - 리소스 쿼터, 리밋 레인지

2. 워크로드 정의
   - Deployments, StatefulSets, DaemonSets
   - ReplicaSets, Pods
   - Jobs, CronJobs

3. 서비스 디스커버리
   - Services, Endpoints
   - Ingresses

4. 설정과 시크릿
   - ConfigMaps
   - Secrets (암호화 저장 권장)

5. 접근 제어
   - ServiceAccounts
   - Roles, ClusterRoles
   - RoleBindings, ClusterRoleBindings

6. 스토리지
   - PersistentVolumes
   - PersistentVolumeClaims
   - StorageClasses

7. 사용자 정의 리소스
   - CustomResourceDefinitions (CRD)
   - CR 인스턴스들
```

#### 데이터 흐름

```mermaid
flowchart LR
    subgraph 클라이언트
        kubectl
        controller[컨트롤러]
        scheduler[스케줄러]
    end
    
    subgraph "컨트롤 플레인"
        api[kube-apiserver]
    end
    
    subgraph "데이터 저장소"
        etcd[(etcd 클러스터)]
    end
    
    kubectl -->|1. kubectl create| api
    api -->|2. 유효성 검사| api
    api -->|3. 저장| etcd
    etcd -->|4. Watch 이벤트| api
    api -->|5. 이벤트 전달| controller
    api -->|5. 이벤트 전달| scheduler
    controller -->|6. 상태 업데이트| api
    scheduler -->|6. 스케줄링 결정| api
    api -->|7. 저장| etcd
```

> **중요**: kube-apiserver만 etcd와 직접 통신합니다. 다른 모든 컴포넌트는 API 서버를 통해 간접적으로 etcd 데이터에 접근합니다.

---

## 운영 고려사항

### 클러스터 크기

#### 쿼럼 (Quorum)과 홀수 노드

**쿼럼**은 합의에 필요한 최소 노드 수로, `N/2 + 1`입니다.

```
왜 홀수 개의 노드를 사용하는가?

┌─────────┬────────┬──────────┬──────────────────────────────┐
│ 노드 수 │ 쿼럼   │ 허용 장애│ 비고                         │
├─────────┼────────┼──────────┼──────────────────────────────┤
│    1    │   1    │    0     │ 장애 허용 불가               │
│    2    │   2    │    0     │ 장애 허용 불가 (쿼럼=전체)   │
│    3    │   2    │    1     │ ✓ 최소 권장 (1대 장애 허용)  │
│    4    │   3    │    1     │ 3대와 동일한 장애 허용       │
│    5    │   3    │    2     │ ✓ 프로덕션 권장              │
│    6    │   4    │    2     │ 5대와 동일한 장애 허용       │
│    7    │   4    │    3     │ ✓ 대규모 클러스터            │
└─────────┴────────┴──────────┴──────────────────────────────┘

핵심 인사이트:
- 4대는 3대보다 나을 게 없음 (장애 허용 동일)
- 6대는 5대보다 나을 게 없음 (장애 허용 동일)
- 짝수 노드는 리소스 낭비 + Split Brain 위험

Split Brain 시나리오 (4노드):
  [A, B] ←네트워크 분할→ [C, D]
  양쪽 모두 2대, 쿼럼(3) 미달로 둘 다 동작 불가
  
  3노드였다면:
  [A, B] ←네트워크 분할→ [C]
  [A, B]가 쿼럼(2) 충족, 계속 동작 가능
```

#### 권장 클러스터 크기

```
환경별 권장 구성:

개발/테스트:
  - 1노드: 학습, 로컬 테스트용
  - 영속성 없음, 장애 허용 없음

스테이징:
  - 3노드: 최소 HA 구성
  - 1노드 장애 허용
  - 대부분의 테스트에 충분

프로덕션:
  - 5노드: 일반적인 프로덕션 환경
  - 2노드 장애 허용
  - 롤링 업그레이드 안전

대규모:
  - 7노드: 지역 분산 배포
  - 3노드 장애 허용
  - 그 이상은 성능 저하 (합의 오버헤드)
```

### 백업과 복구

etcd 데이터는 Kubernetes 클러스터의 전부입니다. 정기적인 백업은 필수입니다.

#### 스냅샷 백업

```bash
# 스냅샷 생성
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# 스냅샷 상태 확인
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot.db --write-out=table

# 출력 예시:
# +----------+----------+------------+------------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
# +----------+----------+------------+------------+
# | 3e8a1... |   123456 |       2845 |     5.2 MB |
# +----------+----------+------------+------------+
```

#### 복구 절차

```bash
# 1. 모든 etcd 노드에서 etcd 서비스 중지
sudo systemctl stop etcd

# 2. 기존 데이터 디렉토리 백업
sudo mv /var/lib/etcd /var/lib/etcd.bak

# 3. 스냅샷에서 복구
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --name=etcd-node1 \
  --initial-cluster=etcd-node1=https://10.0.0.1:2380 \
  --initial-advertise-peer-urls=https://10.0.0.1:2380 \
  --data-dir=/var/lib/etcd

# 4. etcd 서비스 재시작
sudo systemctl start etcd

# 5. 클러스터 상태 확인
ETCDCTL_API=3 etcdctl endpoint health
```

#### 백업 전략

```
권장 백업 전략:

1. 자동화된 정기 백업
   - 빈도: 매 시간 또는 매 30분
   - 보존: 최근 24시간은 시간별, 이후 일별
   - 위치: 별도의 스토리지 (S3, GCS 등)

2. 변경 전 백업
   - 클러스터 업그레이드 전
   - 대규모 배포 변경 전
   - etcd 버전 업그레이드 전

3. 복구 테스트
   - 최소 월 1회 복구 테스트
   - 별도 환경에서 스냅샷 복구 검증
   - RTO/RPO 측정 및 기록
```

---

## 더 깊이 알아보기

### 공식 문서 및 논문

- [etcd 공식 문서](https://etcd.io/docs/) - etcd 운영 가이드
- [Raft 논문 (한글 번역)](https://github.com/OneCricketeer/raft-extended-paper-translated-korean) - 합의 알고리즘 상세
- [Raft 시각화](https://raft.github.io/) - 인터랙티브 시뮬레이션
- [Kubernetes etcd 운영 가이드](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) - 프로덕션 운영

### 실습 자료

- [Play with Raft](http://play.raft.io/) - 브라우저에서 Raft 실험
- [etcd Labs](https://play.etcd.io/) - etcd 클러스터 실습

### 관련 튜토리얼 단계

- **Step 7**: [etcd 클러스터 부트스트랩](../docs/07-bootstrapping-etcd-cluster.md) - 이 문서의 개념이 적용됩니다
- **Step 8**: [컨트롤 플레인 부트스트랩](../docs/08-bootstrapping-kubernetes-control-plane.md) - etcd를 사용하는 API 서버 설정

---

## 용어 정리

| 용어 | 영문 | 설명 |
|------|------|------|
| 합의 | Consensus | 분산 시스템에서 노드들이 동일한 결정에 동의하는 과정 |
| 쿼럼 | Quorum | 합의에 필요한 최소 노드 수 (과반수) |
| 임기 | Term | Raft에서 논리적 시간 단위, 각 리더 선출마다 증가 |
| 리더 | Leader | 클라이언트 요청을 처리하고 로그를 복제하는 노드 |
| 팔로워 | Follower | 리더의 지시를 따르는 수동적 노드 |
| 후보자 | Candidate | 리더가 되기 위해 선거에 참여 중인 노드 |
| 로그 엔트리 | Log Entry | 복제되는 명령어의 단위 |
| 커밋 | Commit | 과반수에 복제되어 영구적으로 확정된 상태 |
| 하트비트 | Heartbeat | 리더가 팔로워에게 주기적으로 보내는 생존 신호 |
| 스냅샷 | Snapshot | 특정 시점의 전체 상태를 저장한 파일 |
| WAL | Write-Ahead Log | 변경 사항을 먼저 기록하는 로그 (장애 복구용) |
| 분할 내성 | Partition Tolerance | 네트워크 분할 상황에서도 시스템이 동작하는 능력 |
| 결과적 일관성 | Eventual Consistency | 시간이 지나면 모든 노드가 동일한 값을 가지게 되는 모델 |
| 강한 일관성 | Strong Consistency | 모든 읽기가 가장 최근 쓰기를 반환하는 모델 |

---

## 다음 단계

이제 분산 시스템의 기초 개념을 이해했습니다. 

👉 **Step 7에서 이 개념이 적용됩니다**: [etcd 클러스터 부트스트랩](../docs/07-bootstrapping-etcd-cluster.md)

이 튜토리얼에서는 단일 노드 etcd를 설정하지만, 프로덕션 환경에서는 3개 또는 5개 노드로 클러스터를 구성합니다. 단일 노드로도 Raft의 로그 복제와 상태 저장 메커니즘은 동일하게 동작하므로, 학습 목적으로는 충분합니다.
