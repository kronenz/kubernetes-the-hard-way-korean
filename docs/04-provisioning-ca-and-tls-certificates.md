# CA 및 TLS 인증서 생성 (Provisioning the CA and Generating TLS Certificates)

Kubernetes는 모든 컴포넌트 간 통신에 TLS 암호화를 사용합니다. 이 단계에서는 인증 기관(CA)을 생성하고 필요한 모든 TLS 인증서를 생성합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 **반드시** 읽어보세요:
> - [암호학과 PKI 기초](../concepts/02-cryptography-and-pki.md) - X.509 인증서, CA, TLS 핸드셰이크 이해 (필수!)
> - [인증과 RBAC](../concepts/08-authentication-and-rbac.md) - CN/O 필드가 Kubernetes 인증에 미치는 영향

## 목표

- CA (Certificate Authority) 생성
- 각 Kubernetes 컴포넌트를 위한 TLS 인증서 생성
- 인증서를 적절한 노드에 배포

## 1. CA 설정 파일 생성

Jumpbox에서 CA 설정 파일을 생성합니다:

```bash
cd ~/k8s-hard-way/certs

cat > ca-config.json <<EOF
{
  "signing": {
    "default": {
      "expiry": "8760h"
    },
    "profiles": {
      "kubernetes": {
        "usages": ["signing", "key encipherment", "server auth", "client auth"],
        "expiry": "8760h"
      }
    }
  }
}
EOF
```

## 2. CA 인증서 서명 요청(CSR) 생성

```bash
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
```

## 3. CA 인증서 및 키 생성

```bash
cfssl gencert -initca ca-csr.json | cfssljson -bare ca
```

생성된 파일:
- `ca.pem` - CA 인증서
- `ca-key.pem` - CA 개인 키
- `ca.csr` - 인증서 서명 요청

## 4. 관리자 클라이언트 인증서 생성

```bash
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

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=kubernetes \
  admin-csr.json | cfssljson -bare admin
```

## 5. kubelet 클라이언트 인증서 생성

각 워커 노드에 대한 kubelet 클라이언트 인증서를 생성합니다:

```bash
# 워커 노드 0
cat > worker-0-csr.json <<EOF
{
  "CN": "system:node:worker-0",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:nodes",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -hostname=worker-0,${WORKER_0_IP} \
  -profile=kubernetes \
  worker-0-csr.json | cfssljson -bare worker-0

# 워커 노드 1
cat > worker-1-csr.json <<EOF
{
  "CN": "system:node:worker-1",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:nodes",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -hostname=worker-1,${WORKER_1_IP} \
  -profile=kubernetes \
  worker-1-csr.json | cfssljson -bare worker-1
```

## 6. 컨트롤러 매니저 클라이언트 인증서 생성

```bash
cat > kube-controller-manager-csr.json <<EOF
{
  "CN": "system:kube-controller-manager",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:kube-controller-manager",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=kubernetes \
  kube-controller-manager-csr.json | cfssljson -bare kube-controller-manager
```

## 7. kube-proxy 클라이언트 인증서 생성

```bash
cat > kube-proxy-csr.json <<EOF
{
  "CN": "system:kube-proxy",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:node-proxier",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=kubernetes \
  kube-proxy-csr.json | cfssljson -bare kube-proxy
```

## 8. 스케줄러 클라이언트 인증서 생성

```bash
cat > kube-scheduler-csr.json <<EOF
{
  "CN": "system:kube-scheduler",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "KR",
      "L": "Seoul",
      "O": "system:kube-scheduler",
      "OU": "Kubernetes The Hard Way",
      "ST": "Seoul"
    }
  ]
}
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=kubernetes \
  kube-scheduler-csr.json | cfssljson -bare kube-scheduler
```

## 9. Kubernetes API 서버 인증서 생성

```bash
KUBERNETES_HOSTNAMES=kubernetes,kubernetes.default,kubernetes.default.svc,kubernetes.default.svc.cluster,kubernetes.svc.cluster.local

cat > kubernetes-csr.json <<EOF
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
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -hostname=10.32.0.1,${CONTROLLER_IP},127.0.0.1,${KUBERNETES_HOSTNAMES} \
  -profile=kubernetes \
  kubernetes-csr.json | cfssljson -bare kubernetes
```

## 10. 서비스 어카운트 키 쌍 생성

```bash
cat > service-account-csr.json <<EOF
{
  "CN": "service-accounts",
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
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -profile=kubernetes \
  service-account-csr.json | cfssljson -bare service-account
```

## 11. etcd 인증서 생성

```bash
cat > etcd-csr.json <<EOF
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
EOF

cfssl gencert \
  -ca=ca.pem \
  -ca-key=ca-key.pem \
  -config=ca-config.json \
  -hostname=${CONTROLLER_IP},127.0.0.1 \
  -profile=kubernetes \
  etcd-csr.json | cfssljson -bare etcd
```

## 12. 인증서 배포

생성한 인증서를 적절한 노드에 배포합니다:

```bash
# 컨트롤 플레인 노드에 인증서 배포
scp ca.pem ca-key.pem kubernetes-key.pem kubernetes.pem \
    service-account-key.pem service-account.pem \
    etcd-key.pem etcd.pem \
    kube-controller-manager-key.pem kube-controller-manager.pem \
    kube-scheduler-key.pem kube-scheduler.pem \
    controller:/var/lib/kubernetes/

# 워커 노드 0에 인증서 배포
scp ca.pem worker-0-key.pem worker-0.pem \
    kube-proxy-key.pem kube-proxy.pem \
    worker-0:/var/lib/kubernetes/

# 워커 노드 1에 인증서 배포
scp ca.pem worker-1-key.pem worker-1.pem \
    kube-proxy-key.pem kube-proxy.pem \
    worker-1:/var/lib/kubernetes/
```

## 13. 인증서 확인

인증서가 올바르게 생성되었는지 확인합니다:

```bash
# CA 인증서 확인
openssl x509 -in ca.pem -text -noout

# Kubernetes API 서버 인증서 확인
openssl x509 -in kubernetes.pem -text -noout
```

## 다음 단계

CA 및 TLS 인증서 생성이 완료되었습니다. 다음 단계로 진행하세요:

👉 [Kubernetes 인증 구성 파일 생성](05-generating-kubernetes-configuration-files.md)

