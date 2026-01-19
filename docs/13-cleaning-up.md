# 정리 (Cleaning Up)

이 문서에서는 학습 목적으로 생성한 Kubernetes 클러스터와 리소스를 정리하는 방법을 설명합니다.

## 목표

- 클러스터 리소스 정리
- 서비스 중지
- 인증서 및 설정 파일 정리
- 시스템 복원

## 1. 클러스터 리소스 정리

### 모든 리소스 삭제

```bash
# 모든 네임스페이스의 리소스 삭제 (시스템 네임스페이스 제외)
kubectl delete all --all --all-namespaces

# 사용자 생성 리소스 삭제
kubectl delete deployments --all
kubectl delete services --all
kubectl delete pods --all
kubectl delete configmaps --all
kubectl delete secrets --all
```

## 2. 워커 노드 서비스 중지

### 워커 노드 0

```bash
ssh worker-0 <<'EOF'
sudo systemctl stop kubelet
sudo systemctl stop kube-proxy
sudo systemctl disable kubelet
sudo systemctl disable kube-proxy
sudo rm -rf /var/lib/kubelet
sudo rm -rf /var/lib/kube-proxy
sudo rm -rf /etc/cni/net.d
sudo rm -rf /opt/cni/bin
sudo rm -f /etc/systemd/system/kubelet.service
sudo rm -f /etc/systemd/system/kube-proxy.service
sudo systemctl daemon-reload
EOF
```

### 워커 노드 1

```bash
ssh worker-1 <<'EOF'
sudo systemctl stop kubelet
sudo systemctl stop kube-proxy
sudo systemctl disable kubelet
sudo systemctl disable kube-proxy
sudo rm -rf /var/lib/kubelet
sudo rm -rf /var/lib/kube-proxy
sudo rm -rf /etc/cni/net.d
sudo rm -rf /opt/cni/bin
sudo rm -f /etc/systemd/system/kubelet.service
sudo rm -f /etc/systemd/system/kube-proxy.service
sudo systemctl daemon-reload
EOF
```

## 3. 컨트롤 플레인 서비스 중지

```bash
ssh controller <<'EOF'
# Kubernetes 서비스 중지
sudo systemctl stop kube-apiserver
sudo systemctl stop kube-controller-manager
sudo systemctl stop kube-scheduler
sudo systemctl stop etcd

# 서비스 비활성화
sudo systemctl disable kube-apiserver
sudo systemctl disable kube-controller-manager
sudo systemctl disable kube-scheduler
sudo systemctl disable etcd

# 서비스 파일 삭제
sudo rm -f /etc/systemd/system/kube-apiserver.service
sudo rm -f /etc/systemd/system/kube-controller-manager.service
sudo rm -f /etc/systemd/system/kube-scheduler.service
sudo rm -f /etc/systemd/system/etcd.service

# 설정 파일 삭제
sudo rm -rf /etc/kubernetes
sudo rm -rf /var/lib/kubernetes
sudo rm -rf /var/lib/etcd
sudo rm -rf /etc/etcd

# systemd 재로드
sudo systemctl daemon-reload
EOF
```

## 4. 바이너리 파일 삭제

### 컨트롤 플레인 노드

```bash
ssh controller <<'EOF'
sudo rm -f /usr/local/bin/kube-apiserver
sudo rm -f /usr/local/bin/kube-controller-manager
sudo rm -f /usr/local/bin/kube-scheduler
sudo rm -f /usr/local/bin/kubectl
sudo rm -f /usr/local/bin/etcd
sudo rm -f /usr/local/bin/etcdctl
EOF
```

### 워커 노드

```bash
for node in worker-0 worker-1; do
  ssh $node <<'EOF'
sudo rm -f /usr/local/bin/kubectl
sudo rm -f /usr/local/bin/kubelet
sudo rm -f /usr/local/bin/kube-proxy
EOF
done
```

## 5. containerd 정리 (선택사항)

모든 노드에서 containerd를 완전히 제거하려면:

```bash
for node in controller worker-0 worker-1; do
  ssh $node <<'EOF'
sudo systemctl stop containerd
sudo systemctl disable containerd
sudo apt-get purge -y containerd.io
sudo rm -rf /var/lib/containerd
sudo rm -rf /etc/containerd
EOF
done
```

## 6. 네트워크 설정 복원

### IP 포워딩 비활성화 (선택사항)

```bash
for node in controller worker-0 worker-1; do
  ssh $node "sudo rm -f /etc/sysctl.d/k8s.conf && sudo sysctl --system"
done
```

### 방화벽 규칙 제거 (선택사항)

```bash
# 컨트롤 플레인 노드
ssh controller "sudo ufw delete allow 6443/tcp && \
  sudo ufw delete allow 2379:2380/tcp && \
  sudo ufw delete allow 10250/tcp && \
  sudo ufw delete allow 10259/tcp && \
  sudo ufw delete allow 10257/tcp"

# 워커 노드
for node in worker-0 worker-1; do
  ssh $node "sudo ufw delete allow 10250/tcp && \
    sudo ufw delete allow 30000:32767/tcp"
done
```

## 7. Jumpbox 정리

Jumpbox에서 생성한 파일들을 정리합니다:

```bash
# 작업 디렉토리 삭제 (선택사항)
rm -rf ~/k8s-hard-way

# kubectl 제거 (선택사항)
sudo rm -f /usr/local/bin/kubectl

# cfssl 제거 (선택사항)
sudo rm -f /usr/local/bin/cfssl
sudo rm -f /usr/local/bin/cfssljson

# kubeconfig 제거 (선택사항)
rm -rf ~/.kube
```

## 8. 인증서 및 키 삭제

⚠️ **주의**: 인증서와 키를 삭제하기 전에 백업이 필요한지 확인하세요.

```bash
# Jumpbox에서 인증서 디렉토리 삭제
rm -rf ~/k8s-hard-way/certs
rm -rf ~/k8s-hard-way/configs
rm -rf ~/k8s-hard-way/encryption
```

## 9. 로그 파일 정리

```bash
# 모든 노드에서 로그 정리
for node in controller worker-0 worker-1; do
  ssh $node "sudo journalctl --vacuum-time=1d"
done
```

## 10. 완전한 정리 스크립트

다음 스크립트로 모든 것을 한 번에 정리할 수 있습니다:

```bash
#!/bin/bash

echo "=== 클러스터 리소스 정리 ==="
kubectl delete all --all --all-namespaces 2>/dev/null || true

echo "=== 워커 노드 정리 ==="
for node in worker-0 worker-1; do
  echo "정리 중: $node"
  ssh $node <<'EOF'
sudo systemctl stop kubelet kube-proxy 2>/dev/null || true
sudo systemctl disable kubelet kube-proxy 2>/dev/null || true
sudo rm -rf /var/lib/kubelet /var/lib/kube-proxy /etc/cni/net.d /opt/cni/bin
sudo rm -f /etc/systemd/system/kubelet.service /etc/systemd/system/kube-proxy.service
sudo systemctl daemon-reload
EOF
done

echo "=== 컨트롤 플레인 정리 ==="
ssh controller <<'EOF'
sudo systemctl stop kube-apiserver kube-controller-manager kube-scheduler etcd 2>/dev/null || true
sudo systemctl disable kube-apiserver kube-controller-manager kube-scheduler etcd 2>/dev/null || true
sudo rm -rf /etc/kubernetes /var/lib/kubernetes /var/lib/etcd /etc/etcd
sudo rm -f /etc/systemd/system/kube-*.service /etc/systemd/system/etcd.service
sudo systemctl daemon-reload
EOF

echo "=== 정리 완료 ==="
```

## 11. 가상 머신 삭제 (클라우드 환경)

클라우드 환경을 사용한 경우:

- AWS: EC2 인스턴스 종료
- GCP: Compute Engine 인스턴스 삭제
- Azure: Virtual Machines 삭제
- 로컬 가상화: VirtualBox/VMware 가상 머신 삭제

## 12. 백업 권장사항

정리하기 전에 다음 항목을 백업하는 것을 권장합니다:

- 인증서 파일 (`~/k8s-hard-way/certs/`)
- kubeconfig 파일 (`~/k8s-hard-way/configs/`)
- 암호화 키 (`~/k8s-hard-way/encryption/`)
- 설정 파일 및 스크립트

## 완료

정리가 완료되었습니다. 필요시 언제든지 다시 튜토리얼을 따라 클러스터를 구성할 수 있습니다.

---

## 튜토리얼 완료 축하합니다! 🎉

Kubernetes The Hard Way 튜토리얼을 완료하셨습니다. 이 과정을 통해 다음을 학습했습니다:

- Kubernetes 클러스터의 핵심 구성 요소
- TLS 인증서 관리
- etcd 클러스터 구성
- 컨트롤 플레인 구성 요소 설정
- 워커 노드 구성
- 네트워크 플러그인 설정
- 클러스터 운영 및 관리

이제 Kubernetes의 내부 동작 원리를 더 깊이 이해하실 수 있을 것입니다!

