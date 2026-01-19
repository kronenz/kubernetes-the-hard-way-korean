# 스모크 테스트 (Smoke Test)

이 단계에서는 Kubernetes 클러스터가 정상적으로 작동하는지 확인하기 위한 기본 테스트를 수행합니다.

## 목표

- 간단한 Pod 배포 및 실행 확인
- 서비스 생성 및 접근 확인
- DNS 동작 확인
- 로그 수집 확인

## 1. 클러스터 상태 확인

### 노드 상태

```bash
# 모든 노드가 Ready 상태인지 확인
kubectl get nodes

# 노드 상세 정보
kubectl get nodes -o wide
```

모든 노드가 `Ready` 상태여야 합니다.

### 클러스터 구성 요소 상태

```bash
# 구성 요소 상태 확인
kubectl get componentstatuses

# 또는
kubectl get cs
```

## 2. 간단한 Pod 배포 테스트

### nginx Pod 배포

```bash
# nginx Pod 생성
kubectl run nginx --image=nginx --port=80

# Pod 상태 확인
kubectl get pods

# Pod 상세 정보
kubectl describe pod nginx
```

### Pod 로그 확인

```bash
# Pod 로그 확인
kubectl logs nginx

# 실시간 로그 확인
kubectl logs -f nginx
```

## 3. 서비스 생성 및 접근 테스트

### ClusterIP 서비스 생성

```bash
# nginx 서비스 생성
kubectl expose pod nginx --port=80 --type=ClusterIP --name=nginx-service

# 서비스 확인
kubectl get svc

# 서비스 상세 정보
kubectl describe svc nginx-service
```

### 서비스 접근 테스트

```bash
# 임시 Pod에서 서비스 접근 테스트
kubectl run test-pod --image=busybox --rm -it --restart=Never -- wget -qO- http://nginx-service
```

## 4. NodePort 서비스 테스트

### NodePort 서비스 생성

```bash
# NodePort 서비스 생성
kubectl expose pod nginx --port=80 --type=NodePort --name=nginx-nodeport

# 서비스 확인
kubectl get svc nginx-nodeport

# NodePort 확인
kubectl get svc nginx-nodeport -o jsonpath='{.spec.ports[0].nodePort}'
```

### 외부에서 접근 테스트

```bash
# 워커 노드 IP와 NodePort를 사용하여 접근
curl http://${WORKER_0_IP}:<NODE_PORT>
```

## 5. Deployment 테스트

### Deployment 생성

```bash
# nginx Deployment 생성
kubectl create deployment nginx-deployment --image=nginx --replicas=3

# Deployment 상태 확인
kubectl get deployment nginx-deployment

# Pod 확인
kubectl get pods -l app=nginx-deployment
```

### 스케일링 테스트

```bash
# Replica 수 증가
kubectl scale deployment nginx-deployment --replicas=5

# Replica 수 확인
kubectl get deployment nginx-deployment
kubectl get pods -l app=nginx-deployment
```

## 6. DNS 테스트

### DNS Pod 생성

```bash
# DNS 테스트용 Pod 생성
kubectl run dns-test --image=busybox --rm -it --restart=Never -- nslookup kubernetes.default
```

예상 출력:
```
Server:    10.32.0.10
Address 1: 10.32.0.10

Name:      kubernetes.default
Address 1: 10.32.0.10
```

### 서비스 DNS 확인

```bash
# 서비스 DNS 확인
kubectl run dns-test --image=busybox --rm -it --restart=Never -- nslookup nginx-service.default.svc.cluster.local
```

## 7. ConfigMap 및 Secret 테스트

### ConfigMap 생성 및 사용

```bash
# ConfigMap 생성
kubectl create configmap test-config --from-literal=key1=value1 --from-literal=key2=value2

# ConfigMap 확인
kubectl get configmap test-config
kubectl describe configmap test-config

# ConfigMap을 사용하는 Pod 생성
kubectl run test-pod --image=busybox --rm -it --restart=Never --env="CONFIG_VALUE=\$(cat /etc/config/key1)" -- sh
```

### Secret 생성 및 사용

```bash
# Secret 생성
kubectl create secret generic test-secret --from-literal=username=admin --from-literal=password=secret123

# Secret 확인
kubectl get secret test-secret
kubectl describe secret test-secret
```

## 8. 리소스 정리

테스트가 완료되면 생성한 리소스를 정리합니다:

```bash
# Pod 삭제
kubectl delete pod nginx

# 서비스 삭제
kubectl delete svc nginx-service nginx-nodeport

# Deployment 삭제
kubectl delete deployment nginx-deployment

# ConfigMap 및 Secret 삭제
kubectl delete configmap test-config
kubectl delete secret test-secret
```

## 9. 종합 테스트 스크립트

다음 스크립트로 여러 테스트를 한 번에 실행할 수 있습니다:

```bash
#!/bin/bash

echo "=== 클러스터 상태 확인 ==="
kubectl get nodes
kubectl get componentstatuses

echo "=== Pod 배포 테스트 ==="
kubectl run test-pod --image=nginx --port=80
sleep 10
kubectl get pods test-pod
kubectl delete pod test-pod

echo "=== Deployment 테스트 ==="
kubectl create deployment test-deployment --image=nginx --replicas=2
sleep 10
kubectl get deployment test-deployment
kubectl delete deployment test-deployment

echo "=== 서비스 테스트 ==="
kubectl run nginx --image=nginx --port=80
sleep 5
kubectl expose pod nginx --port=80 --type=ClusterIP --name=nginx-svc
kubectl get svc nginx-svc
kubectl delete pod nginx
kubectl delete svc nginx-svc

echo "=== 모든 테스트 완료 ==="
```

## 10. 성능 테스트 (선택사항)

### 부하 테스트

```bash
# 여러 Pod 동시 생성
for i in {1..10}; do
  kubectl run test-pod-$i --image=nginx --port=80
done

# Pod 상태 확인
kubectl get pods

# 정리
kubectl delete pod test-pod-{1..10}
```

## 문제 해결

### Pod가 Pending 상태인 경우

```bash
# Pod 상세 정보 확인
kubectl describe pod <pod-name>

# 이벤트 확인
kubectl get events --sort-by='.lastTimestamp'
```

### Pod가 CrashLoopBackOff 상태인 경우

```bash
# Pod 로그 확인
kubectl logs <pod-name>

# 이전 컨테이너 로그 확인
kubectl logs <pod-name> --previous
```

### 서비스에 접근할 수 없는 경우

```bash
# 서비스 엔드포인트 확인
kubectl get endpoints <service-name>

# Pod 레이블 확인
kubectl get pods --show-labels
```

## 다음 단계

스모크 테스트가 완료되었습니다! 클러스터가 정상적으로 작동하는 것을 확인했습니다.

👉 [정리](13-cleaning-up.md) (선택사항)

