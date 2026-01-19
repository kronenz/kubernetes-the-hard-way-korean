# Kubernetes 컨트롤 플레인 부트스트랩 (Bootstrapping the Kubernetes Control Plane)

이 단계에서는 Kubernetes 컨트롤 플레인의 핵심 구성 요소들을 설정합니다: API 서버, 컨트롤러 매니저, 스케줄러.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 **반드시** 읽어보세요:
> - [Kubernetes 컨트롤 플레인 이해](../concepts/05-kubernetes-control-plane.md) - API 서버, 컨트롤러, 스케줄러 동작 원리 (필수!)

## 목표

- Kubernetes API 서버 설정 및 시작
- 컨트롤러 매니저 설정 및 시작
- 스케줄러 설정 및 시작
- 컨트롤 플레인 구성 요소 상태 확인

## 1. Kubernetes API 서버 설정

### API 서버 설정 파일 생성

```bash
ssh controller <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)

sudo tee /etc/kubernetes/config/kube-apiserver.yaml <<APISERVER
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd.sock
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.32.0
controlPlaneEndpoint: "${INTERNAL_IP}:6443"
networking:
  podSubnet: "10.200.0.0/16"
APISERVER
EOF
```

### API 서버 systemd 서비스 파일 생성

```bash
ssh controller <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)

sudo tee /etc/systemd/system/kube-apiserver.service <<APISERVICE
[Unit]
Description=Kubernetes API Server
Documentation=https://github.com/kubernetes/kubernetes

[Service]
ExecStart=/usr/local/bin/kube-apiserver \\
  --advertise-address=${INTERNAL_IP} \\
  --allow-privileged=true \\
  --apiserver-count=1 \\
  --audit-log-maxage=30 \\
  --audit-log-maxbackup=3 \\
  --audit-log-maxsize=100 \\
  --audit-log-path=/var/log/audit.log \\
  --authorization-mode=Node,RBAC \\
  --bind-address=0.0.0.0 \\
  --client-ca-file=/var/lib/kubernetes/ca.pem \\
  --enable-admission-plugins=NodeRestriction,ServiceAccount \\
  --enable-swagger-ui=true \\
  --etcd-cafile=/var/lib/kubernetes/ca.pem \\
  --etcd-certfile=/var/lib/kubernetes/etcd.pem \\
  --etcd-keyfile=/var/lib/kubernetes/etcd-key.pem \\
  --etcd-servers=https://127.0.0.1:2379 \\
  --event-ttl=1h \\
  --encryption-provider-config=/var/lib/kubernetes/encryption-config.yaml \\
  --kubelet-certificate-authority=/var/lib/kubernetes/ca.pem \\
  --kubelet-client-certificate=/var/lib/kubernetes/kubernetes.pem \\
  --kubelet-client-key=/var/lib/kubernetes/kubernetes-key.pem \\
  --kubelet-https=true \\
  --runtime-config=api/all \\
  --service-account-key-file=/var/lib/kubernetes/service-account.pem \\
  --service-account-signing-key-file=/var/lib/kubernetes/service-account-key.pem \\
  --service-account-issuer=https://${INTERNAL_IP}:6443 \\
  --service-cluster-ip-range=10.32.0.0/24 \\
  --service-node-port-range=30000-32767 \\
  --tls-cert-file=/var/lib/kubernetes/kubernetes.pem \\
  --tls-private-key-file=/var/lib/kubernetes/kubernetes-key.pem \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
APISERVICE
EOF
```

## 2. 컨트롤러 매니저 설정

```bash
ssh controller <<'EOF'
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)

sudo tee /etc/systemd/system/kube-controller-manager.service <<CONTROLLER
[Unit]
Description=Kubernetes Controller Manager
Documentation=https://github.com/kubernetes/kubernetes

[Service]
ExecStart=/usr/local/bin/kube-controller-manager \\
  --bind-address=0.0.0.0 \\
  --cluster-cidr=10.200.0.0/16 \\
  --cluster-name=kubernetes \\
  --cluster-signing-cert-file=/var/lib/kubernetes/ca.pem \\
  --cluster-signing-key-file=/var/lib/kubernetes/ca-key.pem \\
  --kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig \\
  --leader-elect=true \\
  --root-ca-file=/var/lib/kubernetes/ca.pem \\
  --service-account-private-key-file=/var/lib/kubernetes/service-account-key.pem \\
  --service-cluster-ip-range=10.32.0.0/24 \\
  --use-service-account-credentials=true \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
CONTROLLER
EOF
```

## 3. 스케줄러 설정

```bash
ssh controller <<'EOF'
sudo tee /etc/systemd/system/kube-scheduler.service <<SCHEDULER
[Unit]
Description=Kubernetes Scheduler
Documentation=https://github.com/kubernetes/kubernetes

[Service]
ExecStart=/usr/local/bin/kube-scheduler \\
  --kubeconfig=/var/lib/kubernetes/kube-scheduler.kubeconfig \\
  --leader-elect=true \\
  --v=2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
SCHEDULER
EOF
```

## 4. 컨트롤 플레인 서비스 시작

```bash
ssh controller <<'EOF'
sudo systemctl daemon-reload

# API 서버 시작
sudo systemctl enable kube-apiserver
sudo systemctl start kube-apiserver

# 컨트롤러 매니저 시작
sudo systemctl enable kube-controller-manager
sudo systemctl start kube-controller-manager

# 스케줄러 시작
sudo systemctl enable kube-scheduler
sudo systemctl start kube-scheduler
EOF
```

## 5. 서비스 상태 확인

```bash
# API 서버 상태 확인
ssh controller "sudo systemctl status kube-apiserver --no-pager"

# 컨트롤러 매니저 상태 확인
ssh controller "sudo systemctl status kube-controller-manager --no-pager"

# 스케줄러 상태 확인
ssh controller "sudo systemctl status kube-scheduler --no-pager"
```

## 6. API 서버 연결 테스트

```bash
# 로컬에서 API 서버 연결 테스트
ssh controller "curl --cacert /var/lib/kubernetes/ca.pem \
  https://127.0.0.1:6443/version"

# 또는 kubectl 사용 (인증서 필요)
ssh controller "kubectl --kubeconfig=/var/lib/kubernetes/admin.kubeconfig get componentstatuses"
```

## 7. RBAC 권한 부여

워커 노드가 API 서버에 접근할 수 있도록 RBAC 권한을 설정합니다:

```bash
ssh controller <<'EOF'
kubectl --kubeconfig=/var/lib/kubernetes/admin.kubeconfig apply -f - <<RBAC
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:kube-apiserver-to-kubelet
rules:
  - apiGroups:
      - ""
    resources:
      - nodes/proxy
      - nodes/stats
      - nodes/log
      - nodes/spec
      - nodes/metrics
    verbs:
      - "*"
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: system:kube-apiserver
  namespace: ""
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:kube-apiserver-to-kubelet
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: User
    name: kubernetes
RBAC
EOF
```

## 8. 로그 확인

문제가 발생한 경우 로그를 확인합니다:

```bash
# API 서버 로그
ssh controller "sudo journalctl -u kube-apiserver -n 50 --no-pager"

# 컨트롤러 매니저 로그
ssh controller "sudo journalctl -u kube-controller-manager -n 50 --no-pager"

# 스케줄러 로그
ssh controller "sudo journalctl -u kube-scheduler -n 50 --no-pager"
```

## 문제 해결

### API 서버가 시작되지 않는 경우

1. **인증서 확인**: 모든 인증서 파일이 올바른 위치에 있는지 확인
2. **etcd 연결 확인**: etcd가 실행 중이고 접근 가능한지 확인
3. **포트 확인**: 6443 포트가 열려 있는지 확인
4. **로그 확인**: 자세한 오류 메시지 확인

## 다음 단계

Kubernetes 컨트롤 플레인 부트스트랩이 완료되었습니다. 다음 단계로 진행하세요:

👉 [Kubernetes 워커 노드 부트스트랩](09-bootstrapping-kubernetes-worker-nodes.md)

