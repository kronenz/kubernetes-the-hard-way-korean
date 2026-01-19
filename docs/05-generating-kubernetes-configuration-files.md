# Kubernetes 인증 구성 파일 생성 (Generating Kubernetes Configuration Files for Authentication)

이 단계에서는 Kubernetes 클러스터에 접근하기 위한 kubeconfig 파일들을 생성합니다. kubeconfig 파일은 클러스터, 사용자, 네임스페이스, 인증 정보를 포함합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 읽어보시면 도움이 됩니다:
> - [암호학과 PKI 기초](../concepts/02-cryptography-and-pki.md) - 인증서 기반 인증 원리
> - [인증과 RBAC](../concepts/08-authentication-and-rbac.md) - kubeconfig 파일 구조 상세 설명

## 목표

- 관리자용 kubeconfig 파일 생성
- kubelet용 kubeconfig 파일 생성
- kube-proxy용 kubeconfig 파일 생성
- 컨트롤러 매니저 및 스케줄러용 kubeconfig 파일 생성

## 1. 환경 변수 설정

```bash
cd ~/k8s-hard-way/configs

# Kubernetes API 서버 주소
KUBERNETES_API_SERVER="https://${CONTROLLER_IP}:6443"
```

## 2. 관리자 kubeconfig 파일 생성

```bash
kubectl config set-cluster ${CLUSTER_NAME} \
  --certificate-authority=../certs/ca.pem \
  --embed-certs=true \
  --server=${KUBERNETES_API_SERVER} \
  --kubeconfig=admin.kubeconfig

kubectl config set-credentials admin \
  --client-certificate=../certs/admin.pem \
  --client-key=../certs/admin-key.pem \
  --embed-certs=true \
  --kubeconfig=admin.kubeconfig

kubectl config set-context default \
  --cluster=${CLUSTER_NAME} \
  --user=admin \
  --kubeconfig=admin.kubeconfig

kubectl config use-context default --kubeconfig=admin.kubeconfig
```

## 3. kubelet kubeconfig 파일 생성

각 워커 노드에 대한 kubelet kubeconfig 파일을 생성합니다:

```bash
# 워커 노드 0
kubectl config set-cluster ${CLUSTER_NAME} \
  --certificate-authority=../certs/ca.pem \
  --embed-certs=true \
  --server=${KUBERNETES_API_SERVER} \
  --kubeconfig=worker-0.kubeconfig

kubectl config set-credentials system:node:worker-0 \
  --client-certificate=../certs/worker-0.pem \
  --client-key=../certs/worker-0-key.pem \
  --embed-certs=true \
  --kubeconfig=worker-0.kubeconfig

kubectl config set-context default \
  --cluster=${CLUSTER_NAME} \
  --user=system:node:worker-0 \
  --kubeconfig=worker-0.kubeconfig

kubectl config use-context default --kubeconfig=worker-0.kubeconfig

# 워커 노드 1
kubectl config set-cluster ${CLUSTER_NAME} \
  --certificate-authority=../certs/ca.pem \
  --embed-certs=true \
  --server=${KUBERNETES_API_SERVER} \
  --kubeconfig=worker-1.kubeconfig

kubectl config set-credentials system:node:worker-1 \
  --client-certificate=../certs/worker-1.pem \
  --client-key=../certs/worker-1-key.pem \
  --embed-certs=true \
  --kubeconfig=worker-1.kubeconfig

kubectl config set-context default \
  --cluster=${CLUSTER_NAME} \
  --user=system:node:worker-1 \
  --kubeconfig=worker-1.kubeconfig

kubectl config use-context default --kubeconfig=worker-1.kubeconfig
```

## 4. kube-proxy kubeconfig 파일 생성

```bash
kubectl config set-cluster ${CLUSTER_NAME} \
  --certificate-authority=../certs/ca.pem \
  --embed-certs=true \
  --server=${KUBERNETES_API_SERVER} \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config set-credentials system:kube-proxy \
  --client-certificate=../certs/kube-proxy.pem \
  --client-key=../certs/kube-proxy-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config set-context default \
  --cluster=${CLUSTER_NAME} \
  --user=system:kube-proxy \
  --kubeconfig=kube-proxy.kubeconfig

kubectl config use-context default --kubeconfig=kube-proxy.kubeconfig
```

## 5. 컨트롤러 매니저 kubeconfig 파일 생성

```bash
kubectl config set-cluster ${CLUSTER_NAME} \
  --certificate-authority=../certs/ca.pem \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=kube-controller-manager.kubeconfig

kubectl config set-credentials system:kube-controller-manager \
  --client-certificate=../certs/kube-controller-manager.pem \
  --client-key=../certs/kube-controller-manager-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-controller-manager.kubeconfig

kubectl config set-context default \
  --cluster=${CLUSTER_NAME} \
  --user=system:kube-controller-manager \
  --kubeconfig=kube-controller-manager.kubeconfig

kubectl config use-context default --kubeconfig=kube-controller-manager.kubeconfig
```

## 6. 스케줄러 kubeconfig 파일 생성

```bash
kubectl config set-cluster ${CLUSTER_NAME} \
  --certificate-authority=../certs/ca.pem \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config set-credentials system:kube-scheduler \
  --client-certificate=../certs/kube-scheduler.pem \
  --client-key=../certs/kube-scheduler-key.pem \
  --embed-certs=true \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config set-context default \
  --cluster=${CLUSTER_NAME} \
  --user=system:kube-scheduler \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config use-context default --kubeconfig=kube-scheduler.kubeconfig
```

## 7. kubeconfig 파일 배포

생성한 kubeconfig 파일을 적절한 노드에 배포합니다:

```bash
# 컨트롤 플레인 노드에 배포
scp admin.kubeconfig kube-controller-manager.kubeconfig kube-scheduler.kubeconfig \
    controller:/var/lib/kubernetes/

# 워커 노드 0에 배포
scp worker-0.kubeconfig kube-proxy.kubeconfig \
    worker-0:/var/lib/kubernetes/

# 워커 노드 1에 배포
scp worker-1.kubeconfig kube-proxy.kubeconfig \
    worker-1:/var/lib/kubernetes/
```

## 8. kubeconfig 파일 확인

생성된 kubeconfig 파일이 올바른지 확인합니다:

```bash
# 관리자 kubeconfig 확인
kubectl config view --kubeconfig=admin.kubeconfig

# kubelet kubeconfig 확인
kubectl config view --kubeconfig=worker-0.kubeconfig
```

## 다음 단계

Kubernetes 인증 구성 파일 생성이 완료되었습니다. 다음 단계로 진행하세요:

👉 [데이터 암호화 구성 및 키 생성](06-generating-data-encryption-config-and-key.md)

