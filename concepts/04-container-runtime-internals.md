# 컨테이너 런타임 내부 구조

## 이 문서를 읽어야 하는 시점

> **Step 3 (컴퓨팅 리소스 프로비저닝), Step 9 (컨테이너 런타임 설치)를 진행하기 전에 읽으세요.**

이 문서는 "컨테이너가 실제로 어떻게 동작하는가?"라는 근본적인 질문에 답합니다. Docker나 Kubernetes를 사용해 봤지만, 내부에서 무슨 일이 일어나는지 궁금했다면 이 문서가 그 답을 제공합니다.

---

## 핵심 개념 (30초 요약)

```
컨테이너 = Linux 네임스페이스 + cgroups + 루트 파일시스템

┌─────────────────────────────────────────────────────────────┐
│  컨테이너는 가상 머신이 아닙니다.                              │
│  커널은 호스트와 공유하면서, 격리된 환경을 제공하는 프로세스입니다. │
└─────────────────────────────────────────────────────────────┘
```

- **네임스페이스(Namespace)**: 프로세스가 볼 수 있는 시스템 리소스를 격리
- **cgroups(Control Groups)**: 프로세스가 사용할 수 있는 리소스 양을 제한
- **OCI(Open Container Initiative)**: 컨테이너 표준 규격
- **containerd**: 컨테이너 생명주기를 관리하는 데몬
- **runc**: OCI 스펙에 따라 실제로 컨테이너를 생성하는 저수준 런타임

---

## 컨테이너란 무엇인가?

### 가상 머신과의 비교

많은 사람들이 컨테이너를 "가벼운 가상 머신"이라고 설명합니다. 이 비유는 시작점으로는 괜찮지만, 정확하지 않습니다.

```mermaid
graph TB
    subgraph VM["가상 머신 (Virtual Machine)"]
        direction TB
        VA[애플리케이션 A]
        VGA[Guest OS A<br/>전체 커널]
        VA --> VGA
        
        VB[애플리케이션 B]
        VGB[Guest OS B<br/>전체 커널]
        VB --> VGB
        
        VGA --> VH[하이퍼바이저]
        VGB --> VH
        VH --> VHW[호스트 하드웨어]
    end
    
    subgraph Container["컨테이너 (Container)"]
        direction TB
        CA[애플리케이션 A]
        CB[애플리케이션 B]
        
        CA --> CR[컨테이너 런타임]
        CB --> CR
        CR --> CK[공유 Linux 커널]
        CK --> CHW[호스트 하드웨어]
    end
```

| 특성 | 가상 머신 | 컨테이너 |
|------|----------|---------|
| 격리 수준 | 하드웨어 수준 | 프로세스 수준 |
| 커널 | 각자 독립적인 커널 | 호스트 커널 공유 |
| 부팅 시간 | 수십 초 ~ 수 분 | 밀리초 ~ 수 초 |
| 메모리 오버헤드 | GB 단위 | MB 단위 |
| 보안 경계 | 강력함 | 상대적으로 약함 |

### 컨테이너의 본질

컨테이너는 특별한 종류의 프로세스입니다. Linux 커널의 여러 기능을 조합하여:

1. **격리(Isolation)**: 다른 프로세스와 분리된 환경에서 실행
2. **제한(Limitation)**: 사용할 수 있는 리소스 양을 통제
3. **이식성(Portability)**: 동일한 이미지로 어디서든 동일하게 실행

```bash
# 컨테이너 내부에서 본 프로세스 목록
$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.0   4532   812 ?        Ss   10:00   0:00 /bin/sh
root        10  0.0  0.0   6700  3000 ?        R+   10:01   0:00 ps aux

# 호스트에서 본 동일한 프로세스
$ ps aux | grep container-process
root     12345  0.0  0.0   4532   812 ?        Ss   10:00   0:00 /bin/sh
```

컨테이너 내부에서는 PID 1으로 보이는 프로세스가, 호스트에서는 PID 12345로 보입니다. 이것이 네임스페이스의 마법입니다.

---

## Linux 네임스페이스

네임스페이스(Namespace)는 프로세스가 시스템 리소스를 바라보는 "관점(view)"을 격리합니다. 각 네임스페이스 유형은 특정 종류의 시스템 리소스를 격리합니다.

```mermaid
graph TB
    subgraph Host["호스트 시스템"]
        K[Linux 커널]
        
        subgraph NS1["컨테이너 A 네임스페이스"]
            PID1[PID NS<br/>PID 1, 2, 3...]
            NET1[NET NS<br/>eth0: 10.0.0.2]
            MNT1[MNT NS<br/>/app, /data]
            UTS1[UTS NS<br/>hostname: container-a]
            IPC1[IPC NS<br/>격리된 IPC]
            USER1[USER NS<br/>root → uid 1000]
        end
        
        subgraph NS2["컨테이너 B 네임스페이스"]
            PID2[PID NS<br/>PID 1, 2, 3...]
            NET2[NET NS<br/>eth0: 10.0.0.3]
            MNT2[MNT NS<br/>/app, /data]
            UTS2[UTS NS<br/>hostname: container-b]
            IPC2[IPC NS<br/>격리된 IPC]
            USER2[USER NS<br/>root → uid 2000]
        end
        
        NS1 --> K
        NS2 --> K
    end
```

### PID 네임스페이스

PID 네임스페이스(PID Namespace)는 프로세스 ID를 격리합니다. 각 컨테이너는 자신만의 프로세스 트리를 가지며, PID 1부터 시작합니다.

#### 왜 중요한가?

- **PID 1의 특별한 의미**: Unix/Linux에서 PID 1은 init 프로세스입니다. 고아 프로세스(orphan process)는 PID 1에게 입양됩니다.
- **프로세스 목록 격리**: 컨테이너는 자신의 프로세스만 볼 수 있습니다.
- **시그널 격리**: 다른 컨테이너의 프로세스에 시그널을 보낼 수 없습니다.

```bash
# PID 네임스페이스 생성 및 진입
$ sudo unshare --pid --fork --mount-proc /bin/bash

# 새 네임스페이스에서 프로세스 확인
$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1  10644  5072 pts/0    S    10:00   0:00 /bin/bash
root         8  0.0  0.0  10072  3288 pts/0    R+   10:00   0:00 ps aux
```

#### Kubernetes에서의 활용

```yaml
# Pod spec에서 PID 네임스페이스 공유 설정
apiVersion: v1
kind: Pod
spec:
  shareProcessNamespace: true  # 컨테이너 간 PID 네임스페이스 공유
  containers:
  - name: app
    image: myapp:v1
  - name: sidecar
    image: debug-tools:v1
```

`shareProcessNamespace: true`를 설정하면 Pod 내 모든 컨테이너가 서로의 프로세스를 볼 수 있습니다. 디버깅 사이드카 패턴에서 유용합니다.

### NET 네임스페이스

NET 네임스페이스(Network Namespace)는 네트워크 스택 전체를 격리합니다:

- 네트워크 인터페이스 (eth0, lo 등)
- IP 주소
- 라우팅 테이블
- iptables 규칙
- 소켓

#### 네트워크 격리 구조

```mermaid
graph TB
    subgraph Host["호스트"]
        HI[eth0: 192.168.1.100]
        BR[docker0/cni0 브릿지<br/>172.17.0.1]
        
        subgraph C1["컨테이너 A의 NET NS"]
            C1E[eth0: 172.17.0.2]
            C1L[lo: 127.0.0.1]
        end
        
        subgraph C2["컨테이너 B의 NET NS"]
            C2E[eth0: 172.17.0.3]
            C2L[lo: 127.0.0.1]
        end
        
        VETH1[veth pair]
        VETH2[veth pair]
        
        C1E -.-> VETH1
        VETH1 --> BR
        C2E -.-> VETH2
        VETH2 --> BR
        BR --> HI
    end
    
    Internet[인터넷] --> HI
```

#### veth pair란?

veth(Virtual Ethernet)는 가상 이더넷 케이블 같은 것입니다. 한 쪽 끝에서 보낸 패킷이 다른 쪽 끝에서 나옵니다.

```bash
# veth pair 생성 (호스트에서)
$ sudo ip link add veth0 type veth peer name veth1

# veth1을 새로운 네트워크 네임스페이스로 이동
$ sudo ip link set veth1 netns container-ns

# 컨테이너 네임스페이스 내에서 IP 설정
$ sudo ip netns exec container-ns ip addr add 172.17.0.2/16 dev veth1
$ sudo ip netns exec container-ns ip link set veth1 up
```

#### Kubernetes 네트워킹과의 연결

Kubernetes CNI(Container Network Interface)는 이 NET 네임스페이스를 조작하여 Pod 네트워킹을 구현합니다:

1. **Pod 생성 시**: kubelet이 containerd에게 Pod 네트워크 네임스페이스 생성 요청
2. **CNI 플러그인 호출**: containerd가 CNI 플러그인을 호출하여 네트워크 설정
3. **veth pair 생성**: Pod 네임스페이스와 호스트/브릿지 연결
4. **IP 할당**: IPAM 플러그인이 IP 주소 할당

### MNT 네임스페이스

MNT 네임스페이스(Mount Namespace)는 파일시스템 마운트 포인트를 격리합니다. 각 컨테이너는 자신만의 파일시스템 뷰를 가집니다.

#### 루트 파일시스템 변경

```bash
# 새 마운트 네임스페이스에서 루트 변경
$ sudo unshare --mount /bin/bash

# 새로운 루트 파일시스템 마운트
$ mount --bind /path/to/container/rootfs /mnt/container
$ cd /mnt/container
$ pivot_root . old_root
$ umount -l /old_root

# 이제 컨테이너 파일시스템이 /로 보임
$ ls /
bin  etc  home  lib  proc  sys  usr  var
```

#### 컨테이너 이미지와의 관계

컨테이너 이미지는 여러 레이어로 구성됩니다. MNT 네임스페이스와 OverlayFS를 사용하여 이 레이어들을 하나의 파일시스템으로 합칩니다:

```
┌─────────────────────────────────────────────┐
│         컨테이너가 보는 파일시스템              │
│              (merged view)                  │
├─────────────────────────────────────────────┤
│  upperdir (컨테이너 쓰기 레이어, R/W)         │
├─────────────────────────────────────────────┤
│  lowerdir 3 (이미지 레이어, R/O)             │
├─────────────────────────────────────────────┤
│  lowerdir 2 (이미지 레이어, R/O)             │
├─────────────────────────────────────────────┤
│  lowerdir 1 (베이스 이미지 레이어, R/O)       │
└─────────────────────────────────────────────┘
```

```bash
# OverlayFS 마운트 예시
$ mount -t overlay overlay \
    -o lowerdir=/layer1:/layer2:/layer3,upperdir=/upper,workdir=/work \
    /merged
```

### 기타 네임스페이스

#### UTS 네임스페이스

UTS 네임스페이스(UTS Namespace)는 호스트명과 도메인명을 격리합니다. UTS는 "Unix Time-Sharing"의 약자입니다.

```bash
# 새 UTS 네임스페이스에서 호스트명 변경
$ sudo unshare --uts /bin/bash
$ hostname container-host
$ hostname
container-host

# 호스트에서 확인하면 원래 호스트명 유지
$ hostname  # (다른 터미널에서)
original-host
```

#### IPC 네임스페이스

IPC 네임스페이스(IPC Namespace)는 System V IPC와 POSIX 메시지 큐를 격리합니다:

- 공유 메모리 세그먼트
- 세마포어
- 메시지 큐

```bash
# IPC 리소스 확인
$ ipcs
------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch
------ Semaphore Arrays --------
------ Message Queues --------

# 새 IPC 네임스페이스에서는 빈 목록
$ sudo unshare --ipc ipcs
------ Shared Memory Segments --------
------ Semaphore Arrays --------
------ Message Queues --------
```

#### USER 네임스페이스

USER 네임스페이스(User Namespace)는 UID/GID를 격리합니다. 컨테이너 내부의 root(UID 0)를 호스트의 일반 사용자에게 매핑할 수 있습니다.

```bash
# UID 매핑 설정
$ cat /proc/self/uid_map
         0       1000          1
# 컨테이너의 UID 0 → 호스트의 UID 1000

# 이를 통해 rootless 컨테이너 실행 가능
$ podman run --userns=keep-id nginx
```

**보안 의미**: USER 네임스페이스를 사용하면 컨테이너 탈출(container escape) 시에도 호스트에서는 일반 사용자 권한만 가집니다.

#### Time 네임스페이스 (Linux 5.6+)

최신 커널에서 추가된 Time 네임스페이스는 시스템 시간을 격리합니다:

```bash
# Time 네임스페이스에서 다른 시간 보기 (커널 5.6+)
$ sudo unshare --time /bin/bash
$ date  # 다른 시간 설정 가능
```

---

## cgroups (Control Groups)

cgroups는 프로세스 그룹의 리소스 사용량을 **제한(limit)**, **계량(account)**, **격리(isolate)**합니다.

네임스페이스가 "무엇을 볼 수 있는가"를 제어한다면, cgroups는 "얼마나 사용할 수 있는가"를 제어합니다.

```mermaid
graph TB
    subgraph cgroups["cgroups 계층 구조"]
        ROOT["/sys/fs/cgroup (루트)"]
        
        ROOT --> CPU["cpu 컨트롤러"]
        ROOT --> MEM["memory 컨트롤러"]
        ROOT --> IO["io 컨트롤러"]
        ROOT --> PIDS["pids 컨트롤러"]
        
        CPU --> C1CPU["container-1<br/>cpu.max: 100000 100000<br/>(1 CPU)"]
        CPU --> C2CPU["container-2<br/>cpu.max: 50000 100000<br/>(0.5 CPU)"]
        
        MEM --> C1MEM["container-1<br/>memory.max: 512M"]
        MEM --> C2MEM["container-2<br/>memory.max: 1G"]
        
        PIDS --> C1PIDS["container-1<br/>pids.max: 100"]
        PIDS --> C2PIDS["container-2<br/>pids.max: 200"]
    end
```

### CPU 제한

#### CPU 할당 방식

cgroups는 CPU를 두 가지 방식으로 제어합니다:

1. **cpu.shares (상대적 가중치)**: 경쟁 상황에서의 CPU 비율
2. **cpu.max (절대적 제한)**: 최대 사용 가능 CPU 시간

```bash
# cgroups v2에서 CPU 제한 설정
# cpu.max 형식: "$MAX $PERIOD" (마이크로초)

# 1 CPU 코어 제한 (100ms 주기 중 100ms 사용 가능)
$ echo "100000 100000" > /sys/fs/cgroup/mycontainer/cpu.max

# 0.5 CPU 코어 제한 (100ms 주기 중 50ms 사용 가능)
$ echo "50000 100000" > /sys/fs/cgroup/mycontainer/cpu.max

# 2 CPU 코어 제한 (100ms 주기 중 200ms 사용 가능)
$ echo "200000 100000" > /sys/fs/cgroup/mycontainer/cpu.max
```

#### Kubernetes에서의 CPU 요청/제한

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    image: myapp:v1
    resources:
      requests:
        cpu: "500m"      # 0.5 CPU (스케줄링에 사용)
      limits:
        cpu: "1000m"     # 1 CPU (cgroups cpu.max로 변환)
```

kubelet이 이를 cgroups 설정으로 변환:
- `requests.cpu: 500m` → cpu.shares = 512 (기본값 1024의 절반)
- `limits.cpu: 1000m` → cpu.max = "100000 100000"

### 메모리 제한

#### 메모리 제어 파일

```bash
# 메모리 제한 설정 (512MB)
$ echo "536870912" > /sys/fs/cgroup/mycontainer/memory.max

# 메모리 soft limit (회수 압력 시작점)
$ echo "402653184" > /sys/fs/cgroup/mycontainer/memory.high

# 현재 메모리 사용량 확인
$ cat /sys/fs/cgroup/mycontainer/memory.current
268435456

# 메모리 통계 확인
$ cat /sys/fs/cgroup/mycontainer/memory.stat
anon 134217728
file 67108864
kernel 33554432
...
```

#### OOM (Out of Memory) 처리

메모리 제한을 초과하면 OOM Killer가 동작합니다:

```bash
# OOM 이벤트 모니터링
$ cat /sys/fs/cgroup/mycontainer/memory.events
low 0
high 12
max 3
oom 1
oom_kill 1
```

```yaml
# Kubernetes Pod에서 OOM 확인
$ kubectl describe pod myapp
...
State:          Terminated
Reason:         OOMKilled
Exit Code:      137
...
```

### cgroups v1 vs v2

Linux 커널은 두 가지 cgroups 버전을 지원합니다. 현재 v2가 표준이며, Kubernetes 1.25+에서 권장됩니다.

| 특성 | cgroups v1 | cgroups v2 |
|------|-----------|-----------|
| 계층 구조 | 컨트롤러별 독립 계층 | 단일 통합 계층 |
| 마운트 위치 | /sys/fs/cgroup/{controller}/ | /sys/fs/cgroup/ |
| 메모리 제한 | memory.limit_in_bytes | memory.max |
| CPU 제한 | cpu.cfs_quota_us + cpu.cfs_period_us | cpu.max |
| PSI 지원 | 없음 | 있음 (Pressure Stall Information) |
| eBPF 통합 | 제한적 | 완전 지원 |

#### cgroups 버전 확인

```bash
# 현재 시스템의 cgroups 버전 확인
$ mount | grep cgroup
cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime)
# → cgroup2면 v2, cgroup이면 v1

# 또는
$ cat /sys/fs/cgroup/cgroup.controllers
cpuset cpu io memory hugetlb pids rdma misc
# 이 파일이 있으면 v2
```

#### 이 튜토리얼에서의 설정

```toml
# /etc/containerd/config.toml
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true  # systemd cgroup 드라이버 사용
```

`SystemdCgroup = true`는 containerd가 cgroups 관리를 systemd에게 위임함을 의미합니다. 이는 다음 이점을 제공합니다:

- systemd와 컨테이너 런타임 간 일관된 cgroup 관리
- cgroups v2 통합 계층과의 호환성
- 더 나은 리소스 추적 및 정리

---

## OCI 표준 (Open Container Initiative)

OCI는 컨테이너 형식과 런타임의 개방형 표준을 정의합니다. Docker, containerd, Podman 등 모든 주요 컨테이너 도구가 이 표준을 따릅니다.

```mermaid
graph LR
    subgraph OCI["OCI 표준"]
        IS[이미지 스펙<br/>Image Spec]
        RS[런타임 스펙<br/>Runtime Spec]
        DS[배포 스펙<br/>Distribution Spec]
    end
    
    subgraph Tools["도구들"]
        Docker
        containerd
        Podman
        CRI-O
        runc
        Buildah
    end
    
    IS --> Docker
    IS --> containerd
    IS --> Podman
    IS --> Buildah
    
    RS --> runc
    RS --> crun
    RS --> containerd
    
    DS --> Registry["컨테이너 레지스트리<br/>Docker Hub, GCR, etc."]
```

### 런타임 스펙 (Runtime Specification)

런타임 스펙은 컨테이너를 어떻게 실행할지 정의합니다. 핵심은 `config.json` 파일입니다.

#### OCI 번들 구조

```
container-bundle/
├── config.json        # 컨테이너 설정
└── rootfs/            # 루트 파일시스템
    ├── bin/
    ├── etc/
    ├── lib/
    ├── usr/
    └── ...
```

#### config.json 예시

```json
{
    "ociVersion": "1.0.2",
    "process": {
        "terminal": false,
        "user": {
            "uid": 0,
            "gid": 0
        },
        "args": [
            "/bin/nginx",
            "-g",
            "daemon off;"
        ],
        "env": [
            "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin",
            "NGINX_VERSION=1.25.0"
        ],
        "cwd": "/",
        "capabilities": {
            "bounding": ["CAP_NET_BIND_SERVICE", "CAP_CHOWN"],
            "effective": ["CAP_NET_BIND_SERVICE", "CAP_CHOWN"],
            "inheritable": [],
            "permitted": ["CAP_NET_BIND_SERVICE", "CAP_CHOWN"]
        },
        "rlimits": [
            {
                "type": "RLIMIT_NOFILE",
                "hard": 1024,
                "soft": 1024
            }
        ]
    },
    "root": {
        "path": "rootfs",
        "readonly": false
    },
    "hostname": "my-container",
    "mounts": [
        {
            "destination": "/proc",
            "type": "proc",
            "source": "proc"
        },
        {
            "destination": "/dev",
            "type": "tmpfs",
            "source": "tmpfs",
            "options": ["nosuid", "strictatime", "mode=755", "size=65536k"]
        }
    ],
    "linux": {
        "namespaces": [
            {"type": "pid"},
            {"type": "network"},
            {"type": "ipc"},
            {"type": "uts"},
            {"type": "mount"}
        ],
        "resources": {
            "memory": {
                "limit": 536870912
            },
            "cpu": {
                "quota": 100000,
                "period": 100000
            }
        },
        "cgroupsPath": "/mycontainer"
    }
}
```

#### 주요 설정 요소

| 섹션 | 설명 |
|------|------|
| `process` | 실행할 프로세스 정보 (명령어, 환경변수, 사용자) |
| `root` | 루트 파일시스템 경로와 읽기 전용 여부 |
| `mounts` | 마운트할 파일시스템 목록 |
| `linux.namespaces` | 사용할 네임스페이스 유형 |
| `linux.resources` | cgroups 리소스 제한 |
| `linux.seccomp` | 시스템 콜 필터링 규칙 |

### 이미지 스펙 (Image Specification)

이미지 스펙은 컨테이너 이미지의 형식을 정의합니다.

#### 이미지 구성 요소

```
이미지 = Manifest + Config + Layers

┌─────────────────────────────────────────┐
│            Image Manifest               │
│  - 이미지 전체 구조 설명                 │
│  - 레이어 다이제스트 목록                │
│  - 설정 파일 참조                        │
└─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌───────────────┐      ┌─────────────────┐
│ Image Config  │      │    Layers       │
│ - 환경변수    │      │ ┌─────────────┐ │
│ - 실행 명령어 │      │ │ Layer 1     │ │
│ - 작업 디렉터리│     │ │ (base OS)   │ │
│ - 노출 포트   │      │ ├─────────────┤ │
│ - 레이블      │      │ │ Layer 2     │ │
└───────────────┘      │ │ (deps)      │ │
                       │ ├─────────────┤ │
                       │ │ Layer 3     │ │
                       │ │ (app)       │ │
                       │ └─────────────┘ │
                       └─────────────────┘
```

#### 이미지 분석 예시

```bash
# 이미지 manifest 확인
$ crane manifest nginx:latest | jq .
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
  "config": {
    "mediaType": "application/vnd.docker.container.image.v1+json",
    "size": 7023,
    "digest": "sha256:abc123..."
  },
  "layers": [
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "size": 31366614,
      "digest": "sha256:layer1..."
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "size": 25349,
      "digest": "sha256:layer2..."
    }
  ]
}

# 이미지 config 확인
$ crane config nginx:latest | jq .
{
  "architecture": "amd64",
  "config": {
    "Env": ["PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin"],
    "Cmd": ["nginx", "-g", "daemon off;"],
    "ExposedPorts": {"80/tcp": {}}
  },
  "rootfs": {
    "type": "layers",
    "diff_ids": ["sha256:...", "sha256:..."]
  }
}
```

#### Content-Addressable Storage

OCI 이미지는 **Content-Addressable Storage**를 사용합니다. 모든 것이 SHA256 해시로 참조됩니다:

```
sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
       └──────────────────────────────────────────────────────────────────┘
                        콘텐츠의 SHA256 해시
```

이 방식의 장점:
- **무결성 보장**: 내용이 변경되면 해시가 달라짐
- **중복 제거**: 동일한 레이어는 한 번만 저장
- **캐싱**: 해시로 레이어 캐시 여부 판단

---

## containerd

containerd는 컨테이너 생명주기를 관리하는 산업 표준 런타임입니다. Docker에서 분리되어 CNCF 졸업 프로젝트가 되었습니다.

### 아키텍처

```mermaid
graph TB
    subgraph Clients["클라이언트"]
        K8S[kubelet]
        CTR[ctr CLI]
        NERD[nerdctl]
        DOCKER[Docker Engine]
    end
    
    subgraph Containerd["containerd 데몬"]
        GRPC[gRPC API]
        
        subgraph Services["서비스"]
            CONT[Containers<br/>Service]
            TASK[Tasks<br/>Service]
            IMG[Images<br/>Service]
            SNAP[Snapshots<br/>Service]
            DIFF[Diff<br/>Service]
            NS[Namespaces<br/>Service]
        end
        
        subgraph Plugins["플러그인"]
            CRI[CRI Plugin]
            SNAP_PLUGIN[Snapshotter<br/>overlayfs, native]
            RUNTIME[Runtime<br/>runc, kata]
            CNI_PLUGIN[CNI Plugin]
        end
        
        GRPC --> Services
        Services --> Plugins
    end
    
    subgraph LowLevel["저수준 런타임"]
        RUNC[runc]
        KATA[kata-runtime]
    end
    
    K8S -->|CRI gRPC| CRI
    CTR --> GRPC
    NERD --> GRPC
    DOCKER --> GRPC
    
    RUNTIME --> RUNC
    RUNTIME --> KATA
    
    RUNC --> KERNEL[Linux Kernel<br/>namespaces, cgroups]
```

### containerd의 핵심 개념

#### 1. Namespace (containerd 네임스페이스)

Linux 네임스페이스와는 다릅니다! containerd 네임스페이스는 리소스를 논리적으로 분리합니다:

```bash
# 네임스페이스 목록
$ ctr namespace ls
NAME    LABELS
default
k8s.io
moby

# k8s.io는 Kubernetes가 사용
# moby는 Docker가 사용
# default는 기본값
```

#### 2. Content Store

이미지 레이어와 설정을 저장하는 content-addressable 저장소:

```bash
# 저장된 콘텐츠 확인
$ ctr content ls
DIGEST                                                                  SIZE    AGE
sha256:a3ed95caeb02ffe68cdd9fd84406680ae93d633cb16422d00e8a7c22955b46d4 32B     2 hours
sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 0B      2 hours
```

#### 3. Snapshotter

파일시스템 스냅샷을 관리합니다. OverlayFS가 기본값:

```bash
# 스냅샷 목록
$ ctr snapshot ls
KEY                                                                     PARENT                                                                  KIND
sha256:layer1...                                                                                                                               Committed
sha256:layer2...                                                        sha256:layer1...                                                        Committed
```

### CRI (Container Runtime Interface)

Kubernetes가 컨테이너 런타임과 통신하는 표준 인터페이스입니다.

```mermaid
sequenceDiagram
    participant K as kubelet
    participant C as containerd
    participant R as runc
    participant P as Pod
    
    K->>C: RunPodSandbox()
    C->>C: 네트워크 네임스페이스 생성
    C->>C: CNI 플러그인 호출
    C-->>K: PodSandboxID
    
    K->>C: CreateContainer()
    C->>C: 이미지 레이어 준비
    C->>C: OCI 번들 생성
    C-->>K: ContainerID
    
    K->>C: StartContainer()
    C->>R: runc create
    R->>P: 컨테이너 프로세스 시작
    C-->>K: Started
    
    Note over K,P: 컨테이너 실행 중...
    
    K->>C: StopContainer()
    C->>R: runc kill
    R->>P: SIGTERM
    C-->>K: Stopped
    
    K->>C: RemoveContainer()
    C->>R: runc delete
    C-->>K: Removed
```

### 설정 파일

튜토리얼에서 사용하는 containerd 설정:

```toml
# /etc/containerd/config.toml

# containerd 버전
version = 2

# 루트 디렉터리 (이미지, 컨테이너 데이터)
root = "/var/lib/containerd"

# 상태 디렉터리 (런타임 상태)
state = "/run/containerd"

# gRPC 소켓
[grpc]
  address = "/run/containerd/containerd.sock"

# CRI 플러그인 설정
[plugins."io.containerd.grpc.v1.cri"]
  # 샌드박스(pause) 이미지
  sandbox_image = "registry.k8s.io/pause:3.9"
  
  [plugins."io.containerd.grpc.v1.cri".containerd]
    # 기본 런타임
    default_runtime_name = "runc"
    
    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
      runtime_type = "io.containerd.runc.v2"
      
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
        # systemd cgroup 드라이버 사용 (kubelet과 일치해야 함)
        SystemdCgroup = true

  # CNI 설정
  [plugins."io.containerd.grpc.v1.cri".cni]
    bin_dir = "/opt/cni/bin"
    conf_dir = "/etc/cni/net.d"
```

#### 핵심 설정 설명

| 설정 | 설명 | 중요도 |
|------|------|--------|
| `SystemdCgroup = true` | systemd가 cgroup 관리 | **필수** (kubelet과 일치) |
| `sandbox_image` | pause 컨테이너 이미지 | 변경 가능 |
| `default_runtime_name` | 기본 OCI 런타임 | runc가 표준 |
| `cni.bin_dir` | CNI 플러그인 바이너리 위치 | CNI 설치 위치와 일치 |

---

## runc

runc는 OCI 런타임 스펙의 참조 구현체입니다. containerd, CRI-O, Docker가 모두 runc를 사용합니다.

### 컨테이너 생명주기

```mermaid
stateDiagram-v2
    [*] --> creating: runc create
    creating --> created: 초기화 완료
    created --> running: runc start
    running --> running: runc exec (추가 프로세스)
    running --> stopped: 프로세스 종료 / runc kill
    stopped --> [*]: runc delete
    
    creating --> stopped: 초기화 실패
    created --> stopped: 시작 실패
```

### runc 명령어

#### 1. create - 컨테이너 생성

컨테이너 환경을 준비하지만 프로세스를 시작하지 않습니다:

```bash
# OCI 번들에서 컨테이너 생성
$ runc create --bundle /path/to/bundle mycontainer

# 상태 확인
$ runc state mycontainer
{
  "ociVersion": "1.0.2",
  "id": "mycontainer",
  "status": "created",
  "pid": 12345,
  "bundle": "/path/to/bundle",
  "created": "2024-01-15T10:00:00.000000000Z"
}
```

이 단계에서 수행되는 작업:
1. 네임스페이스 생성
2. cgroup 설정
3. 루트 파일시스템 준비
4. 마운트 수행
5. 네트워크 설정 (hooks 통해)

#### 2. start - 컨테이너 시작

created 상태의 컨테이너를 running으로 전환:

```bash
$ runc start mycontainer

$ runc state mycontainer
{
  "status": "running",
  "pid": 12345,
  ...
}
```

#### 3. exec - 추가 프로세스 실행

실행 중인 컨테이너에서 새 프로세스 시작:

```bash
# 셸 실행
$ runc exec -t mycontainer /bin/sh

# 명령어 실행
$ runc exec mycontainer cat /etc/hostname
```

#### 4. kill - 시그널 전송

컨테이너 프로세스에 시그널 전송:

```bash
# SIGTERM (기본값, graceful shutdown)
$ runc kill mycontainer

# SIGKILL (강제 종료)
$ runc kill mycontainer KILL

# 모든 프로세스에 시그널 전송
$ runc kill --all mycontainer
```

#### 5. delete - 컨테이너 삭제

stopped 상태의 컨테이너 리소스 정리:

```bash
$ runc delete mycontainer

# 강제 삭제 (running 상태도 삭제)
$ runc delete --force mycontainer
```

### runc 직접 사용해보기

컨테이너가 어떻게 동작하는지 이해하기 위해 runc를 직접 사용해볼 수 있습니다:

```bash
# 1. 루트 파일시스템 준비 (Alpine Linux 사용)
$ mkdir -p mycontainer/rootfs
$ cd mycontainer
$ docker export $(docker create alpine:latest) | tar -C rootfs -xf -

# 2. OCI 스펙 생성
$ runc spec

# 3. config.json 수정 (터미널 활성화)
$ cat config.json | jq '.process.terminal = true' > config.json.tmp
$ mv config.json.tmp config.json

# 4. 컨테이너 실행
$ sudo runc run mycontainer

# 이제 컨테이너 셸에 있습니다!
/ # ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    7 root      0:00 ps aux
/ # hostname
runc
/ # exit

# 5. 정리
$ sudo runc delete mycontainer
```

---

## Kubernetes와의 연결

지금까지 배운 개념들이 Kubernetes에서 어떻게 통합되는지 살펴봅시다.

### Pod 생성 과정 상세

```mermaid
sequenceDiagram
    participant API as API Server
    participant SCHED as Scheduler
    participant KL as kubelet
    participant CD as containerd
    participant RUNC as runc
    
    API->>SCHED: Pod 생성 요청
    SCHED->>API: Node 할당
    
    Note over KL: Pod 변경 감지 (watch)
    
    KL->>CD: RunPodSandbox (CRI)
    
    Note over CD: 1. pause 컨테이너 생성<br/>2. 네트워크 NS 생성<br/>3. CNI 호출
    
    CD->>RUNC: runc create (pause)
    RUNC-->>CD: 컨테이너 생성됨
    CD->>RUNC: runc start (pause)
    CD-->>KL: SandboxID 반환
    
    loop 각 컨테이너
        KL->>CD: PullImage (필요시)
        CD-->>KL: 이미지 준비됨
        
        KL->>CD: CreateContainer (CRI)
        
        Note over CD: 1. 이미지 레이어 마운트<br/>2. OCI 번들 생성<br/>3. cgroup 설정
        
        CD->>RUNC: runc create
        RUNC-->>CD: created 상태
        CD-->>KL: ContainerID 반환
        
        KL->>CD: StartContainer (CRI)
        CD->>RUNC: runc start
        RUNC-->>CD: running 상태
        CD-->>KL: Started
    end
    
    KL->>API: Pod 상태 업데이트 (Running)
```

### pause 컨테이너의 역할

모든 Pod에는 숨겨진 `pause` 컨테이너가 있습니다:

```bash
# 노드에서 pause 컨테이너 확인
$ crictl ps -a | grep pause
abc123    Running   pause   ...   k8s_POD_nginx_default_...
def456    Running   pause   ...   k8s_POD_redis_default_...
```

pause 컨테이너의 역할:
1. **네임스페이스 보유자**: Pod의 네트워크/IPC/PID 네임스페이스를 유지
2. **좀비 프로세스 회수**: PID 1로서 고아 프로세스 정리
3. **안정적인 앵커**: 앱 컨테이너가 재시작해도 네임스페이스 유지

### 리소스 제한이 적용되는 방식

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

이 설정이 cgroups로 변환되는 과정:

```bash
# Pod cgroup 경로 확인
$ cat /proc/$(pidof nginx)/cgroup
0::/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod<UID>.slice/cri-containerd-<ContainerID>.scope

# 메모리 제한 확인
$ cat /sys/fs/cgroup/kubepods.slice/.../memory.max
134217728  # 128Mi in bytes

# CPU 제한 확인
$ cat /sys/fs/cgroup/kubepods.slice/.../cpu.max
50000 100000  # 500m = 50% of a CPU
```

### 네트워크 설정 과정

```mermaid
graph TB
    subgraph Node["워커 노드"]
        subgraph Pod["Pod (NET Namespace)"]
            APP[앱 컨테이너<br/>eth0: 10.244.1.5]
            PAUSE[pause 컨테이너<br/>네임스페이스 보유]
            APP -.->|공유| PAUSE
        end
        
        VETH[veth pair]
        BRIDGE[cni0 브릿지<br/>10.244.1.1]
        HOST_ETH[eth0<br/>192.168.1.10]
        
        APP --> VETH
        VETH --> BRIDGE
        BRIDGE --> HOST_ETH
    end
    
    OTHER[다른 노드의 Pod<br/>10.244.2.x]
    HOST_ETH <-->|overlay/routing| OTHER
```

---

## 더 깊이 알아보기

### 실습 과제

1. **네임스페이스 탐험**
   ```bash
   # 현재 네임스페이스 확인
   $ ls -la /proc/self/ns/
   
   # 특정 컨테이너의 네임스페이스로 진입
   $ nsenter -t <PID> -n -p -m /bin/sh
   ```

2. **cgroups 모니터링**
   ```bash
   # 실시간 리소스 사용량 확인
   $ systemd-cgtop
   
   # 특정 컨테이너 리소스 확인
   $ cat /sys/fs/cgroup/kubepods.slice/.../memory.current
   ```

3. **OCI 번들 분석**
   ```bash
   # containerd가 생성한 번들 확인
   $ ls /run/containerd/io.containerd.runtime.v2.task/k8s.io/<container-id>/
   ```

### 추천 자료

- **OCI 스펙 공식 문서**: https://github.com/opencontainers/runtime-spec
- **containerd 문서**: https://containerd.io/docs/
- **runc 소스 코드**: https://github.com/opencontainers/runc
- **Kubernetes CRI 스펙**: https://github.com/kubernetes/cri-api

### 관련 튜토리얼 단계

| 단계 | 관련 내용 |
|------|----------|
| Step 3 | VM 프로비저닝 - 컨테이너를 실행할 Linux 환경 준비 |
| Step 9 | containerd 설치 - 이 문서에서 배운 런타임 실제 설치 |
| Step 10 | kubelet 설정 - CRI를 통한 containerd 연동 |

---

## 용어 정리

| 용어 | 영문 | 설명 |
|------|------|------|
| 네임스페이스 | Namespace | 프로세스가 볼 수 있는 시스템 리소스를 격리하는 Linux 커널 기능 |
| 컨트롤 그룹 | cgroups | 프로세스 그룹의 리소스 사용을 제한하는 Linux 커널 기능 |
| 오픈 컨테이너 이니셔티브 | OCI | 컨테이너 형식과 런타임의 개방형 표준 |
| 컨테이너 런타임 인터페이스 | CRI | Kubernetes와 컨테이너 런타임 간의 표준 인터페이스 |
| 런타임 스펙 | Runtime Spec | 컨테이너 실행 방법을 정의하는 OCI 표준 |
| 이미지 스펙 | Image Spec | 컨테이너 이미지 형식을 정의하는 OCI 표준 |
| 오버레이 파일시스템 | OverlayFS | 여러 파일시스템을 하나로 합치는 union 파일시스템 |
| 가상 이더넷 | veth | 가상 네트워크 인터페이스 쌍 |
| 컨테이너 네트워크 인터페이스 | CNI | 컨테이너 네트워크 설정을 위한 표준 플러그인 인터페이스 |
| 샌드박스 | Sandbox | Pod의 격리 환경 (pause 컨테이너가 관리) |
| 스냅샷터 | Snapshotter | containerd의 파일시스템 스냅샷 관리 플러그인 |
| 콘텐츠 주소화 저장소 | Content-Addressable Storage | 해시로 콘텐츠를 참조하는 저장 방식 |

---

## 요약

컨테이너는 마법이 아닙니다. Linux 커널의 기존 기능들을 영리하게 조합한 것입니다:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        컨테이너 기술 스택                            │
├─────────────────────────────────────────────────────────────────────┤
│  Kubernetes (kubelet)                                               │
│      ↓ CRI (gRPC)                                                   │
│  containerd (데몬)                                                   │
│      ↓ OCI Runtime                                                  │
│  runc (저수준 런타임)                                                │
│      ↓ Linux syscalls                                               │
│  Linux Kernel                                                        │
│    • Namespaces (격리)                                              │
│    • cgroups (제한)                                                 │
│    • OverlayFS (레이어)                                             │
│    • seccomp/AppArmor (보안)                                        │
└─────────────────────────────────────────────────────────────────────┘
```

이제 Step 9에서 containerd를 설치할 때, 단순히 "컨테이너 런타임을 설치한다"가 아니라 "프로세스 격리와 리소스 제한을 관리할 데몬을 설치한다"는 것을 이해하게 되었습니다.

**다음 문서**: [05-network-fundamentals.md](./05-network-fundamentals.md) - Kubernetes 네트워킹의 기초
