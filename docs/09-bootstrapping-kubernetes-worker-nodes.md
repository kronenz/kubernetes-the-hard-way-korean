# Kubernetes 워커 노드 부트스트랩 (Bootstrapping the Kubernetes Worker Nodes)

이 단계에서는 Kubernetes 워커 노드를 설정합니다. 각 워커 노드에는 kubelet과 kube-proxy가 실행됩니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 읽어보시면 도움이 됩니다:
> - [Kubernetes 노드 아키텍처](../concepts/06-kubernetes-node-architecture.md) - kubelet, CRI, CNI, kube-proxy 이해
> - [컨테이너 런타임 내부 구조](../concepts/04-container-runtime-internals.md) - containerd와 kubelet의 상호작용

## 목표

- kubelet 설정 및 시작
- kube-proxy 설정 및 시작
- 워커 노드가 클러스터에 조인되도록 구성
- 노드 상태 확인

## 1. Pod CIDR 할당

각 워커 노드에 고유한 Pod CIDR을 할당합니다:

```bash
# 워커 노드 0: 10.200.1.0/24
# 워커 노드 1: 10.200.2.0/24
```

## 2. kubelet 설정 (워커 노드 0)

```bash
ssh worker-0 <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)
POD_CIDR="10.200.1.0/24"

sudo tee /var/lib/kubelet/kubelet-config.yaml <<KUBELETCONFIG
kind: KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
  x509:
    clientCAFile: "/var/lib/kubernetes/ca.pem"
authorization:
  mode: Webhook
clusterDomain: "cluster.local"
clusterDNS:
  - "10.32.0.10"
podCIDR: "${POD_CIDR}"
resolvConf: "/etc/resolv.conf"
runtimeRequestTimeout: "15m"
tlsCertFile: "/var/lib/kubernetes/worker-0.pem"
tlsPrivateKeyFile: "/var/lib/kubernetes/worker-0-key.pem"
KUBELETCONFIG

# kubelet systemd 서비스 파일 생성
sudo tee /etc/systemd/system/kubelet.service <<KUBELETSERVICE
[Unit]
Description=Kubernetes Kubelet
Documentation=https://github.com/kubernetes/kubernetes
After=containerd.service
Requires=containerd.service

[Service]
ExecStart=/usr/local/bin/kubelet \\
  --config=/var/lib/kubelet/kubelet-config.yaml \\
  --container-runtime-endpoint=unix:///var/run/containerd/containerd.sock \\
  --kubeconfig=/var/lib/kubernetes/worker-0.kubeconfig \\
  --register-node=true \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
KUBELETSERVICE
EOF
```

## 3. kubelet 설정 (워커 노드 1)

```bash
ssh worker-1 <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)
POD_CIDR="10.200.2.0/24"

sudo tee /var/lib/kubelet/kubelet-config.yaml <<KUBELETCONFIG
kind: KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
  x509:
    clientCAFile: "/var/lib/kubernetes/ca.pem"
authorization:
  mode: Webhook
clusterDomain: "cluster.local"
clusterDNS:
  - "10.32.0.10"
podCIDR: "${POD_CIDR}"
resolvConf: "/etc/resolv.conf"
runtimeRequestTimeout: "15m"
tlsCertFile: "/var/lib/kubernetes/worker-1.pem"
tlsPrivateKeyFile: "/var/lib/kubernetes/worker-1-key.pem"
KUBELETCONFIG

# kubelet systemd 서비스 파일 생성
sudo tee /etc/systemd/system/kubelet.service <<KUBELETSERVICE
[Unit]
Description=Kubernetes Kubelet
Documentation=https://github.com/kubernetes/kubernetes
After=containerd.service
Requires=containerd.service

[Service]
ExecStart=/usr/local/bin/kubelet \\
  --config=/var/lib/kubelet/kubelet-config.yaml \\
  --container-runtime-endpoint=unix:///var/run/containerd/containerd.sock \\
  --kubeconfig=/var/lib/kubernetes/worker-1.kubeconfig \\
  --register-node=true \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
KUBELETSERVICE
EOF
```

## 4. kube-proxy 설정

### 워커 노드 0

```bash
ssh worker-0 <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)

sudo tee /var/lib/kube-proxy/kube-proxy-config.yaml <<PROXYCONFIG
kind: KubeProxyConfiguration
apiVersion: kubeproxy.config.k8s.io/v1alpha1
clientConnection:
  kubeconfig: "/var/lib/kubernetes/kube-proxy.kubeconfig"
mode: "iptables"
clusterCIDR: "10.200.0.0/16"
PROXYCONFIG

# kube-proxy systemd 서비스 파일 생성
sudo tee /etc/systemd/system/kube-proxy.service <<PROXYSERVICE
[Unit]
Description=Kubernetes Kube Proxy
Documentation=https://github.com/kubernetes/kubernetes

[Service]
ExecStart=/usr/local/bin/kube-proxy \\
  --config=/var/lib/kube-proxy/kube-proxy-config.yaml \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
PROXYSERVICE
EOF
```

### 워커 노드 1

```bash
ssh worker-1 <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)

sudo tee /var/lib/kube-proxy/kube-proxy-config.yaml <<PROXYCONFIG
kind: KubeProxyConfiguration
apiVersion: kubeproxy.config.k8s.io/v1alpha1
clientConnection:
  kubeconfig: "/var/lib/kubernetes/kube-proxy.kubeconfig"
mode: "iptables"
clusterCIDR: "10.200.0.0/16"
PROXYCONFIG

# kube-proxy systemd 서비스 파일 생성
sudo tee /etc/systemd/system/kube-proxy.service <<PROXYSERVICE
[Unit]
Description=Kubernetes Kube Proxy
Documentation=https://github.com/kubernetes/kubernetes

[Service]
ExecStart=/usr/local/bin/kube-proxy \\
  --config=/var/lib/kube-proxy/kube-proxy-config.yaml \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
PROXYSERVICE
EOF
```

## 5. 워커 노드 서비스 시작

### 워커 노드 0

```bash
ssh worker-0 <<'EOF'
sudo systemctl daemon-reload

# kubelet 시작
sudo systemctl enable kubelet
sudo systemctl start kubelet

# kube-proxy 시작
sudo systemctl enable kube-proxy
sudo systemctl start kube-proxy
EOF
```

### 워커 노드 1

```bash
ssh worker-1 <<'EOF'
sudo systemctl daemon-reload

# kubelet 시작
sudo systemctl enable kubelet
sudo systemctl start kubelet

# kube-proxy 시작
sudo systemctl enable kube-proxy
sudo systemctl start kube-proxy
EOF
```

## 6. 워커 노드 상태 확인

컨트롤 플레인 노드에서 워커 노드가 등록되었는지 확인합니다:

```bash
# Jumpbox에서 확인
kubectl --kubeconfig=~/k8s-hard-way/configs/admin.kubeconfig get nodes

# 또는 컨트롤러 노드에서 확인
ssh controller "kubectl --kubeconfig=/var/lib/kubernetes/admin.kubeconfig get nodes"
```

예상 출력:
```
NAME       STATUS     ROLES    AGE   VERSION
worker-0   NotReady   <none>   10s   v1.32.0
worker-1   NotReady   <none>   8s    v1.32.0
```

> **참고**: 노드가 `NotReady` 상태인 것은 정상입니다. Pod 네트워크를 구성한 후 `Ready` 상태가 됩니다.

## 7. 서비스 상태 확인

각 워커 노드에서 서비스 상태를 확인합니다:

```bash
# 워커 노드 0
ssh worker-0 "sudo systemctl status kubelet --no-pager"
ssh worker-0 "sudo systemctl status kube-proxy --no-pager"

# 워커 노드 1
ssh worker-1 "sudo systemctl status kubelet --no-pager"
ssh worker-1 "sudo systemctl status kube-proxy --no-pager"
```

## 8. 로그 확인

문제가 발생한 경우 로그를 확인합니다:

```bash
# 워커 노드 0 로그
ssh worker-0 "sudo journalctl -u kubelet -n 50 --no-pager"
ssh worker-0 "sudo journalctl -u kube-proxy -n 50 --no-pager"

# 워커 노드 1 로그
ssh worker-1 "sudo journalctl -u kubelet -n 50 --no-pager"
ssh worker-1 "sudo journalctl -u kube-proxy -n 50 --no-pager"
```

## 문제 해결

### 노드가 등록되지 않는 경우

1. **인증서 확인**: kubelet 인증서가 올바른지 확인
2. **kubeconfig 확인**: kubeconfig 파일이 올바른지 확인
3. **네트워크 확인**: 워커 노드에서 컨트롤 플레인에 접근 가능한지 확인
4. **로그 확인**: kubelet 로그에서 오류 메시지 확인

## 다음 단계

Kubernetes 워커 노드 부트스트랩이 완료되었습니다. 다음 단계로 진행하세요:

👉 [kubectl 원격 접속 구성](10-configuring-kubectl-for-remote-access.md)

