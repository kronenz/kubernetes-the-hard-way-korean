# etcd 클러스터 부트스트랩 (Bootstrapping the etcd Cluster)

etcd는 Kubernetes의 모든 클러스터 데이터를 저장하는 분산 키-값 저장소입니다. 이 단계에서는 etcd 클러스터를 부트스트랩합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 **반드시** 읽어보세요:
> - [분산 시스템 기초](../concepts/03-distributed-systems-basics.md) - Raft 합의 알고리즘, etcd 아키텍처 이해 (필수!)

## 목표

- etcd 서비스 구성
- etcd 클러스터 시작
- 클러스터 상태 확인

## 1. etcd 설정 파일 생성

컨트롤 플레인 노드에서 etcd 설정 파일을 생성합니다:

```bash
ssh controller <<'EOF'
# etcd 설정 변수
ETCD_NAME=$(hostname)
INTERNAL_IP=$(ip addr show eth0 | grep "inet " | awk '{print $2}' | cut -d / -f 1)

# etcd 설정 파일 생성
sudo tee /etc/etcd/etcd.conf <<ETCDEOF
# [member]
ETCD_NAME="${ETCD_NAME}"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_LISTEN_PEER_URLS="https://${INTERNAL_IP}:2380"
ETCD_LISTEN_CLIENT_URLS="https://${INTERNAL_IP}:2379,https://127.0.0.1:2379"

# [cluster]
ETCD_INITIAL_ADVERTISE_PEER_URLS="https://${INTERNAL_IP}:2380"
ETCD_ADVERTISE_CLIENT_URLS="https://${INTERNAL_IP}:2379"
ETCD_INITIAL_CLUSTER="${ETCD_NAME}=https://${INTERNAL_IP}:2380"

# [security]
ETCD_CERT_FILE="/var/lib/kubernetes/etcd.pem"
ETCD_KEY_FILE="/var/lib/kubernetes/etcd-key.pem"
ETCD_PEER_CERT_FILE="/var/lib/kubernetes/etcd.pem"
ETCD_PEER_KEY_FILE="/var/lib/kubernetes/etcd-key.pem"
ETCD_TRUSTED_CA_FILE="/var/lib/kubernetes/ca.pem"
ETCD_PEER_TRUSTED_CA_FILE="/var/lib/kubernetes/ca.pem"
ETCD_CLIENT_CERT_AUTH="true"
ETCD_PEER_CLIENT_CERT_AUTH="true"
ETCDEOF
EOF
```

## 2. etcd 데이터 디렉토리 생성

```bash
ssh controller "sudo mkdir -p /var/lib/etcd && sudo chmod 700 /var/lib/etcd"
```

## 3. etcd systemd 서비스 파일 생성

```bash
ssh controller <<'EOF'
sudo tee /etc/systemd/system/etcd.service <<ETCDSERVICE
[Unit]
Description=etcd
Documentation=https://github.com/coreos

[Service]
Type=notify
ExecStart=/usr/local/bin/etcd \\
  --config-file=/etc/etcd/etcd.conf
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
ETCDSERVICE
EOF
```

## 4. etcd 서비스 시작

```bash
ssh controller <<'EOF'
sudo systemctl daemon-reload
sudo systemctl enable etcd
sudo systemctl start etcd
EOF
```

## 5. etcd 상태 확인

etcd가 정상적으로 시작되었는지 확인합니다:

```bash
# 서비스 상태 확인
ssh controller "sudo systemctl status etcd"

# etcd 클러스터 멤버 확인
ssh controller "sudo ETCDCTL_API=3 etcdctl member list \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/kubernetes/ca.pem \
  --cert=/var/lib/kubernetes/etcd.pem \
  --key=/var/lib/kubernetes/etcd-key.pem"

# etcd 클러스터 상태 확인
ssh controller "sudo ETCDCTL_API=3 etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/kubernetes/ca.pem \
  --cert=/var/lib/kubernetes/etcd.pem \
  --key=/var/lib/kubernetes/etcd-key.pem"
```

## 6. etcd 로그 확인

문제가 발생한 경우 로그를 확인합니다:

```bash
ssh controller "sudo journalctl -u etcd --no-pager"
```

## 7. etcd 테스트

etcd에 간단한 키-값을 저장하고 읽어서 동작을 확인합니다:

```bash
ssh controller <<'EOF'
# 키-값 저장
sudo ETCDCTL_API=3 etcdctl put test-key test-value \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/kubernetes/ca.pem \
  --cert=/var/lib/kubernetes/etcd.pem \
  --key=/var/lib/kubernetes/etcd-key.pem

# 키-값 읽기
sudo ETCDCTL_API=3 etcdctl get test-key \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/kubernetes/ca.pem \
  --cert=/var/lib/kubernetes/etcd.pem \
  --key=/var/lib/kubernetes/etcd-key.pem

# 테스트 키 삭제
sudo ETCDCTL_API=3 etcdctl del test-key \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/kubernetes/ca.pem \
  --cert=/var/lib/kubernetes/etcd.pem \
  --key=/var/lib/kubernetes/etcd-key.pem
EOF
```

## 문제 해결

### etcd가 시작되지 않는 경우

1. **인증서 확인**: 인증서 파일이 올바른 위치에 있는지 확인
   ```bash
   ssh controller "sudo ls -la /var/lib/kubernetes/etcd*.pem"
   ```

2. **설정 파일 확인**: 설정 파일이 올바른지 확인
   ```bash
   ssh controller "sudo cat /etc/etcd/etcd.conf"
   ```

3. **로그 확인**: 자세한 오류 메시지 확인
   ```bash
   ssh controller "sudo journalctl -u etcd -n 50 --no-pager"
   ```

4. **포트 확인**: 필요한 포트가 열려 있는지 확인
   ```bash
   ssh controller "sudo netstat -tlnp | grep -E '2379|2380'"
   ```

## 다음 단계

etcd 클러스터 부트스트랩이 완료되었습니다. 다음 단계로 진행하세요:

👉 [Kubernetes 컨트롤 플레인 부트스트랩](08-bootstrapping-kubernetes-control-plane.md)

