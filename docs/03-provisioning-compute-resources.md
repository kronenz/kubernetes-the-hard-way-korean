# 컴퓨트 리소스 프로비저닝 (Provisioning Compute Resources)

이 단계에서는 Kubernetes 클러스터를 구성하기 위해 각 노드에 필요한 기본 설정과 소프트웨어를 설치합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 읽어보시면 도움이 됩니다:
> - [Linux 네트워킹 기초](../concepts/01-linux-networking-fundamentals.md) - IP 포워딩, iptables 설정 이해
> - [컨테이너 런타임 내부 구조](../concepts/04-container-runtime-internals.md) - containerd 설치 및 cgroups 설정 이해

## 목표

- 각 노드에 필요한 시스템 패키지 설치
- 네트워크 설정 구성
- 컨테이너 런타임 준비
- 필요한 디렉토리 생성

## 1. 모든 노드 공통 설정

### 시스템 업데이트

모든 노드에서 시스템을 업데이트합니다:

```bash
# 컨트롤 플레인 노드
ssh controller "sudo apt-get update && sudo apt-get upgrade -y"

# 워커 노드 0
ssh worker-0 "sudo apt-get update && sudo apt-get upgrade -y"

# 워커 노드 1
ssh worker-1 "sudo apt-get update && sudo apt-get upgrade -y"
```

### 필수 패키지 설치

```bash
# 모든 노드에 공통으로 설치
for node in controller worker-0 worker-1; do
  ssh $node "sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release \
    net-tools \
    socat \
    conntrack \
    ipset"
done
```

## 2. 네트워크 설정

### IP 포워딩 활성화

모든 노드에서 IP 포워딩을 활성화합니다:

```bash
for node in controller worker-0 worker-1; do
  ssh $node "cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system"
done
```

### 방화벽 설정 (필요한 경우)

```bash
# 컨트롤 플레인 노드 포트 열기
ssh controller "sudo ufw allow 6443/tcp && \
  sudo ufw allow 2379:2380/tcp && \
  sudo ufw allow 10250/tcp && \
  sudo ufw allow 10259/tcp && \
  sudo ufw allow 10257/tcp"

# 워커 노드 포트 열기
for node in worker-0 worker-1; do
  ssh $node "sudo ufw allow 10250/tcp && \
    sudo ufw allow 30000:32767/tcp"
done
```

## 3. containerd 설치

모든 노드에 containerd를 설치합니다:

```bash
for node in controller worker-0 worker-1; do
  ssh $node <<'EOF'
# containerd 저장소 추가
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# containerd 설치
sudo apt-get update
sudo apt-get install -y containerd.io

# containerd 설정
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# systemd cgroup 드라이버 사용하도록 설정
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# containerd 재시작
sudo systemctl restart containerd
sudo systemctl enable containerd
EOF
done
```

## 4. Kubernetes 바이너리 다운로드

각 노드에 필요한 Kubernetes 바이너리를 다운로드합니다:

```bash
# Kubernetes 버전 설정
K8S_VERSION="v1.32.0"

# 컨트롤 플레인 노드에 바이너리 다운로드
ssh controller <<EOF
wget -q --show-progress --https-only --timestamping \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kube-apiserver \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kube-controller-manager \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kube-scheduler \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kubectl

chmod +x kube-apiserver kube-controller-manager kube-scheduler kubectl
sudo mv kube-apiserver kube-controller-manager kube-scheduler kubectl /usr/local/bin/
EOF

# 워커 노드에 바이너리 다운로드
for node in worker-0 worker-1; do
  ssh $node <<EOF
wget -q --show-progress --https-only --timestamping \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kubectl \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kube-proxy \
  https://storage.googleapis.com/kubernetes-release/release/${K8S_VERSION}/bin/linux/amd64/kubelet

chmod +x kubectl kube-proxy kubelet
sudo mv kubectl kube-proxy kubelet /usr/local/bin/
EOF
done
```

## 5. etcd 바이너리 다운로드

컨트롤 플레인 노드에 etcd를 다운로드합니다:

```bash
ETCD_VERSION="v3.6.0"

ssh controller <<EOF
wget -q --show-progress --https-only --timestamping \
  "https://github.com/etcd-io/etcd/releases/download/${ETCD_VERSION}/etcd-${ETCD_VERSION}-linux-amd64.tar.gz"

tar -xzf etcd-${ETCD_VERSION}-linux-amd64.tar.gz
sudo mv etcd-${ETCD_VERSION}-linux-amd64/etcd* /usr/local/bin/
rm -rf etcd-${ETCD_VERSION}-linux-amd64.tar.gz etcd-${ETCD_VERSION}-linux-amd64
EOF
```

## 6. CNI 플러그인 다운로드

워커 노드에 CNI 플러그인을 다운로드합니다:

```bash
CNI_VERSION="v1.6.0"

for node in worker-0 worker-1; do
  ssh $node <<EOF
sudo mkdir -p /opt/cni/bin
wget -q --show-progress --https-only --timestamping \
  "https://github.com/containernetworking/plugins/releases/download/${CNI_VERSION}/cni-plugins-linux-amd64-${CNI_VERSION}.tgz"

sudo tar -xzf cni-plugins-linux-amd64-${CNI_VERSION}.tgz -C /opt/cni/bin/
rm cni-plugins-linux-amd64-${CNI_VERSION}.tgz
EOF
done
```

## 7. 작업 디렉토리 생성

각 노드에 필요한 디렉토리를 생성합니다:

```bash
# 컨트롤 플레인 노드
ssh controller "sudo mkdir -p /etc/kubernetes/config /var/lib/kubernetes /var/lib/etcd"

# 워커 노드
for node in worker-0 worker-1; do
  ssh $node "sudo mkdir -p /var/lib/kubelet /var/lib/kube-proxy /etc/cni/net.d /opt/cni/bin /var/lib/kubernetes"
done
```

## 8. 설치 확인

설치가 제대로 되었는지 확인합니다:

```bash
# 컨트롤 플레인 노드 확인
ssh controller "kubectl version --client && \
  kube-apiserver --version && \
  etcd --version && \
  containerd --version"

# 워커 노드 확인
for node in worker-0 worker-1; do
  echo "=== $node ==="
  ssh $node "kubectl version --client && \
    kubelet --version && \
    containerd --version"
done
```

## 다음 단계

컴퓨트 리소스 프로비저닝이 완료되었습니다. 다음 단계로 진행하세요:

👉 [CA 및 TLS 인증서 생성](04-provisioning-ca-and-tls-certificates.md)

