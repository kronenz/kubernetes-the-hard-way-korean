# kubectl 원격 접속 구성 (Configuring kubectl for Remote Access)

이 단계에서는 Jumpbox 또는 로컬 머신에서 kubectl을 사용하여 Kubernetes 클러스터에 원격으로 접근할 수 있도록 구성합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 읽어보시면 도움이 됩니다:
> - [인증과 RBAC](../concepts/08-authentication-and-rbac.md) - kubeconfig 파일 구조, 인증 방식 이해

## 목표

- Jumpbox에 kubectl 설정
- 클러스터 연결 테스트
- 기본 kubectl 명령어 확인

## 1. kubeconfig 파일 복사

Jumpbox의 작업 디렉토리에서 관리자 kubeconfig 파일을 사용합니다:

```bash
# 이미 생성된 admin.kubeconfig 파일 사용
cd ~/k8s-hard-way/configs

# kubeconfig 파일 확인
ls -la admin.kubeconfig
```

## 2. kubectl 기본 설정

Jumpbox에서 kubectl이 관리자 kubeconfig를 사용하도록 설정합니다:

```bash
# 방법 1: KUBECONFIG 환경 변수 사용
export KUBECONFIG=~/k8s-hard-way/configs/admin.kubeconfig

# 방법 2: 기본 위치에 복사 (선택사항)
mkdir -p ~/.kube
cp ~/k8s-hard-way/configs/admin.kubeconfig ~/.kube/config
chmod 600 ~/.kube/config
```

## 3. 클러스터 연결 테스트

```bash
# 클러스터 정보 확인
kubectl cluster-info

# Kubernetes 버전 확인
kubectl version --output=yaml

# 클러스터 구성 요소 상태 확인
kubectl get componentstatuses
```

예상 출력:
```
NAME                 STATUS    MESSAGE             ERROR
scheduler            Healthy   ok
controller-manager   Healthy   ok
etcd-0               Healthy   {"health":"true"}
```

## 4. 노드 상태 확인

```bash
# 노드 목록 확인
kubectl get nodes

# 노드 상세 정보 확인
kubectl get nodes -o wide

# 특정 노드 상세 정보
kubectl describe node worker-0
```

## 5. 네임스페이스 확인

```bash
# 기본 네임스페이스 목록
kubectl get namespaces

# 모든 리소스 확인 (모든 네임스페이스)
kubectl get all --all-namespaces
```

## 6. 컨텍스트 확인

```bash
# 현재 컨텍스트 확인
kubectl config current-context

# 사용 가능한 컨텍스트 목록
kubectl config get-contexts

# kubeconfig 파일 내용 확인
kubectl config view
```

## 7. 인증 테스트

클러스터에 대한 인증이 올바르게 작동하는지 확인합니다:

```bash
# 현재 사용자 확인
kubectl config view --minify | grep user

# 권한 확인
kubectl auth can-i '*' '*' --all-namespaces
```

## 8. 영구 설정 (선택사항)

매번 환경 변수를 설정하지 않으려면 셸 설정 파일에 추가합니다:

```bash
# ~/.bashrc 또는 ~/.zshrc에 추가
echo 'export KUBECONFIG=~/k8s-hard-way/configs/admin.kubeconfig' >> ~/.bashrc
source ~/.bashrc
```

또는 기본 위치에 복사:

```bash
mkdir -p ~/.kube
cp ~/k8s-hard-way/configs/admin.kubeconfig ~/.kube/config
chmod 600 ~/.kube/config
```

## 9. 로컬 머신에서 접속 (선택사항)

로컬 머신에서도 접속하려면:

1. **인증서 및 kubeconfig 파일 복사**:
   ```bash
   # Jumpbox에서 로컬로 복사
   scp ~/k8s-hard-way/configs/admin.kubeconfig user@local-machine:~/.kube/config
   ```

2. **로컬에서 kubectl 설치** (아직 설치하지 않은 경우):
   ```bash
   # Linux
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   chmod +x kubectl
   sudo mv kubectl /usr/local/bin/
   ```

3. **연결 테스트**:
   ```bash
   kubectl cluster-info
   kubectl get nodes
   ```

## 10. 보안 고려사항

⚠️ **중요**: 

- kubeconfig 파일에는 민감한 인증 정보가 포함되어 있습니다
- 파일 권한을 600으로 설정하여 보호하세요
- kubeconfig 파일을 공유하거나 공개 저장소에 커밋하지 마세요
- 프로덕션 환경에서는 정기적으로 인증서를 로테이션하세요

## 다음 단계

kubectl 원격 접속 구성이 완료되었습니다. 다음 단계로 진행하세요:

👉 [Pod 네트워크 라우트 프로비저닝](11-provisioning-pod-network-routes.md)

