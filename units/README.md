# Systemd 유닛 파일 (Systemd Unit Files)

이 디렉토리에는 Kubernetes 구성 요소를 systemd 서비스로 실행하기 위한 유닛 파일 템플릿들이 포함되어 있습니다.

## 파일 설명

### 컨트롤 플레인 서비스

- `etcd.service` - etcd 클러스터 서비스
- `kube-apiserver.service` - Kubernetes API 서버
- `kube-controller-manager.service` - 컨트롤러 매니저
- `kube-scheduler.service` - 스케줄러

### 워커 노드 서비스

- `kubelet.service` - kubelet 서비스
- `kube-proxy.service` - kube-proxy 서비스

## 사용 방법

이 파일들은 튜토리얼의 각 단계에서 생성됩니다. 실제 유닛 파일은 각 노드의 `/etc/systemd/system/` 디렉토리에 생성됩니다.

## 참고

- 각 유닛 파일은 환경에 맞게 수정해야 합니다 (IP 주소, 경로 등)
- 튜토리얼 문서에서 각 서비스의 유닛 파일 내용을 확인할 수 있습니다
- 서비스 시작 전에 `systemctl daemon-reload`를 실행해야 합니다

