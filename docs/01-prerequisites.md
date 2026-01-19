# 전제 조건 (Prerequisites)

이 문서에서는 Kubernetes The Hard Way 튜토리얼을 시작하기 전에 필요한 전제 조건들을 설명합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 읽어보시면 도움이 됩니다:
> - [Linux 네트워킹 기초](../concepts/01-linux-networking-fundamentals.md) - 네트워크 요구사항 이해
> - [컨테이너 런타임 내부 구조](../concepts/04-container-runtime-internals.md) - containerd와 컨테이너 기본 개념

## 하드웨어 요구사항

### 필요한 머신

이 튜토리얼을 완료하려면 **4대의 ARM64 또는 AMD64 기반 가상 또는 물리 머신**이 필요합니다:

1. **Jumpbox (관제 호스트)** - 1대
   - 다른 모든 노드에 접근할 수 있는 중앙 관리 호스트
   - SSH 키 관리 및 터널링을 위한 호스트

2. **컨트롤 플레인 노드** - 1대
   - Kubernetes API 서버
   - etcd 클러스터
   - 컨트롤러 매니저
   - 스케줄러

3. **워커 노드** - 2대
   - kubelet
   - kube-proxy
   - 컨테이너 런타임 (containerd)

### 최소 사양

각 머신의 최소 사양:

- **CPU**: 2 코어 이상
- **메모리**: 2GB 이상 (컨트롤 플레인 노드는 4GB 이상 권장)
- **디스크**: 20GB 이상
- **네트워크**: 모든 머신이 같은 네트워크에 연결되어 있어야 함

## 소프트웨어 요구사항

### 운영 체제

- Ubuntu 20.04 LTS 이상 (권장)
- 또는 다른 최신 Linux 배포판 (CentOS, Debian 등)

### 필수 도구

각 머신에 다음 도구들이 설치되어 있어야 합니다:

- `curl` - 파일 다운로드용
- `wget` - 파일 다운로드용
- `openssl` - 인증서 생성용
- `tar` - 압축 파일 해제용
- `systemd` - 서비스 관리용

### 네트워크 요구사항

- 모든 노드가 서로 통신할 수 있어야 함
- 필요한 포트가 열려 있어야 함:
  - **컨트롤 플레인**: 6443 (Kubernetes API), 2379-2380 (etcd), 10250 (kubelet API)
  - **워커 노드**: 10250 (kubelet API), 30000-32767 (NodePort Services)

## 권한 요구사항

- 모든 머신에서 `sudo` 권한 또는 `root` 접근 권한 필요
- SSH 키 기반 인증 설정 권장

## 환경 변수 설정

튜토리얼을 진행하기 전에 다음 환경 변수들을 설정해야 합니다:

```bash
# 클러스터 이름
export CLUSTER_NAME="kubernetes"

# 컨트롤 플레인 노드 IP
export CONTROLLER_IP="10.240.0.10"

# 워커 노드 IP들
export WORKER_0_IP="10.240.0.20"
export WORKER_1_IP="10.240.0.21"

# Jumpbox IP
export JUMPBOX_IP="10.240.0.100"

# Kubernetes 버전
export KUBERNETES_VERSION="v1.32.0"

# containerd 버전
export CONTAINERD_VERSION="2.1.0"

# CNI 버전
export CNI_VERSION="v1.6.0"

# etcd 버전
export ETCD_VERSION="v3.6.0"
```

> **참고**: 위 IP 주소들은 예시입니다. 실제 환경에 맞게 수정하세요.

## 다음 단계

전제 조건을 모두 충족했다면, 다음 단계로 진행하세요:

👉 [Jumpbox 설정](02-setting-up-the-jumpbox.md)

