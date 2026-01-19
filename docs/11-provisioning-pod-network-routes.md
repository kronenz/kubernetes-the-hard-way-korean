# Pod 네트워크 라우트 프로비저닝 (Provisioning Pod Network Routes)

Kubernetes 클러스터에서 Pod들이 서로 통신할 수 있도록 네트워크 플러그인을 설치하고 구성해야 합니다. 이 단계에서는 CNI (Container Network Interface) 플러그인을 사용하여 Pod 네트워크를 설정합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 **반드시** 읽어보세요:
> - [Kubernetes 네트워킹 모델](../concepts/07-kubernetes-networking-model.md) - Pod 네트워킹, CNI 플러그인 이해 (필수!)
> - [Linux 네트워킹 기초](../concepts/01-linux-networking-fundamentals.md) - 브리지, veth, 라우팅 기본 개념

## 목표

- CNI 네트워크 플러그인 설치
- Pod 네트워크 라우팅 구성
- 노드 간 네트워크 통신 확인

## 1. CNI 네트워크 플러그인 선택

이 튜토리얼에서는 **bridge** CNI 플러그인을 사용합니다. 다른 옵션으로는:
- Calico
- Flannel
- Weave Net
- Cilium

등이 있습니다.

## 2. Bridge CNI 플러그인 설정

각 워커 노드에 CNI 설정 파일을 생성합니다:

### 워커 노드 0

```bash
ssh worker-0 <<'EOF'
sudo tee /etc/cni/net.d/10-bridge.conf <<BRIDGECONF
{
    "cniVersion": "0.4.0",
    "name": "bridge",
    "type": "bridge",
    "bridge": "cnio0",
    "isGateway": true,
    "ipMasq": true,
    "ipam": {
        "type": "host-local",
        "ranges": [
          [{"subnet": "10.200.1.0/24"}]
        ],
        "routes": [{"dst": "0.0.0.0/0"}]
    }
}
BRIDGECONF
EOF
```

### 워커 노드 1

```bash
ssh worker-1 <<'EOF'
sudo tee /etc/cni/net.d/10-bridge.conf <<BRIDGECONF
{
    "cniVersion": "0.4.0",
    "name": "bridge",
    "type": "bridge",
    "bridge": "cnio0",
    "isGateway": true,
    "ipMasq": true,
    "ipam": {
        "type": "host-local",
        "ranges": [
          [{"subnet": "10.200.2.0/24"}]
        ],
        "routes": [{"dst": "0.0.0.0/0"}]
    }
}
BRIDGECONF
EOF
```

## 3. CNI 플러그인 바이너리 확인

CNI 플러그인 바이너리가 이미 설치되어 있는지 확인합니다 (이전 단계에서 설치했어야 함):

```bash
# 워커 노드 0
ssh worker-0 "ls -la /opt/cni/bin/"

# 워커 노드 1
ssh worker-1 "ls -la /opt/cni/bin/"
```

필요한 플러그인:
- `bridge`
- `host-local`
- `loopback`
- `portmap`
- `tuning`

## 4. kubelet 재시작

CNI 설정을 적용하기 위해 kubelet을 재시작합니다:

```bash
# 워커 노드 0
ssh worker-0 "sudo systemctl restart kubelet"

# 워커 노드 1
ssh worker-1 "sudo systemctl restart kubelet"
```

## 5. 노드 상태 확인

노드가 Ready 상태가 되었는지 확인합니다:

```bash
kubectl get nodes

# 또는 상세 정보
kubectl get nodes -o wide
```

예상 출력:
```
NAME       STATUS   ROLES    AGE   VERSION
worker-0   Ready    <none>   5m    v1.32.0
worker-1   Ready    <none>   5m    v1.32.0
```

## 6. CoreDNS 배포 (선택사항)

DNS 기능을 사용하려면 CoreDNS를 배포해야 합니다. Kubernetes 1.11+ 버전에서는 CoreDNS가 기본입니다.

CoreDNS가 자동으로 배포되는지 확인:

```bash
kubectl get pods -n kube-system
```

CoreDNS가 없다면 수동으로 배포할 수 있습니다.

## 7. 네트워크 통신 테스트

### Pod 간 통신 테스트

```bash
# 테스트 Pod 1 생성
kubectl run test-pod-1 --image=busybox --rm -it --restart=Never -- sh

# Pod 내에서 다른 Pod와 통신 테스트
# (다른 터미널에서 test-pod-2를 생성하고 IP를 확인한 후)
ping <test-pod-2-ip>
```

### 노드 간 통신 확인

```bash
# 각 노드의 Pod CIDR 확인
kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'

# 노드 간 라우팅 확인
ssh worker-0 "ip route show"
ssh worker-1 "ip route show"
```

## 8. 네트워크 플러그인 대안

### Calico 설치 (예시)

더 고급 기능이 필요하다면 Calico를 사용할 수 있습니다:

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```

### Flannel 설치 (예시)

```bash
kubectl apply -f https://github.com/coreos/flannel/raw/master/Documentation/kube-flannel.yml
```

## 9. 문제 해결

### 노드가 Ready 상태가 되지 않는 경우

1. **CNI 설정 확인**:
   ```bash
   ssh worker-0 "cat /etc/cni/net.d/10-bridge.conf"
   ```

2. **CNI 바이너리 확인**:
   ```bash
   ssh worker-0 "ls -la /opt/cni/bin/"
   ```

3. **kubelet 로그 확인**:
   ```bash
   ssh worker-0 "sudo journalctl -u kubelet -n 100 --no-pager"
   ```

4. **네트워크 인터페이스 확인**:
   ```bash
   ssh worker-0 "ip addr show"
   ssh worker-0 "ip link show"
   ```

### Pod가 시작되지 않는 경우

1. **CNI 설정 파일 확인**: JSON 형식이 올바른지 확인
2. **CNI 바이너리 권한 확인**: 실행 가능한지 확인
3. **네트워크 네임스페이스 확인**: kubelet이 올바르게 네트워크 네임스페이스를 생성하는지 확인

## 10. 네트워크 정책 (선택사항)

보안을 강화하려면 네트워크 정책을 설정할 수 있습니다. 대부분의 CNI 플러그인은 네트워크 정책을 지원합니다.

## 다음 단계

Pod 네트워크 라우트 프로비저닝이 완료되었습니다. 다음 단계로 진행하세요:

👉 [스모크 테스트](12-smoke-test.md)

