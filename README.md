# Kubernetes The Hard Way - 한글 튜토리얼

이 튜토리얼은 Kubernetes 클러스터를 수동으로 구성하는 과정을 통해 Kubernetes의 핵심 구성 요소와 동작 원리를 깊이 이해하고자 하는 분들을 위한 가이드입니다. 자동화된 설치 도구를 사용하지 않고, 하나하나 직접 구성 요소를 설치하고 설정함으로써 Kubernetes의 내부 구조와 부트스트랩 과정을 학습합니다.

> ⚠️ **주의**: 이 튜토리얼의 결과물은 프로덕션 환경에서 사용할 수 있도록 최적화되지 않았으며, 커뮤니티의 제한적인 지원만 받을 수 있습니다. 하지만 학습 목적으로는 매우 유용합니다!

## 저작권

이 튜토리얼은 원본 [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)를 기반으로 한글화한 것입니다.

**원본 저장소**: https://github.com/kelseyhightower/kubernetes-the-hard-way

원본 저작권: Creative Commons License  
이 작품은 Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License에 따라 라이선스됩니다.

## 대상 독자

이 튜토리얼의 대상 독자는 다음과 같습니다:
- Kubernetes의 기본 원리를 이해하고자 하는 분
- Kubernetes의 핵심 구성 요소가 어떻게 함께 작동하는지 알고 싶은 분
- 자동화된 도구 없이 수동으로 클러스터를 구성하는 과정을 경험하고 싶은 분

## 클러스터 구성

Kubernetes The Hard Way는 다음 구성으로 기본 Kubernetes 클러스터를 부트스트랩하는 과정을 안내합니다:
- **컨트롤 플레인**: 단일 노드에서 모든 컨트롤 플레인 구성 요소 실행
- **워커 노드**: 2개의 워커 노드
- 이 구성으로 핵심 개념을 학습하기에 충분합니다

### 구성 요소 버전

- Kubernetes v1.32.x
- containerd v2.1.x
- CNI v1.6.x
- etcd v3.6.x

## 실습 환경 요구사항

이 튜토리얼을 완료하려면 다음이 필요합니다:
- **4대의 ARM64 또는 AMD64 기반 가상 또는 물리 머신** (같은 네트워크에 연결)
  - Jumpbox 1대 (관제 호스트)
  - 컨트롤 플레인 노드 1대
  - 워커 노드 2대

## 실습 단계

이 튜토리얼은 다음 단계로 구성됩니다:

1. **[전제 조건](docs/01-prerequisites.md)** - 실습 환경 준비
2. **[Jumpbox 설정](docs/02-setting-up-the-jumpbox.md)** - 관제 호스트 구성
3. **[컴퓨트 리소스 프로비저닝](docs/03-provisioning-compute-resources.md)** - 노드 준비
4. **[CA 및 TLS 인증서 생성](docs/04-provisioning-ca-and-tls-certificates.md)** - 인증 기관 및 인증서 설정
5. **[Kubernetes 인증 구성 파일 생성](docs/05-generating-kubernetes-configuration-files.md)** - kubeconfig 파일 생성
6. **[데이터 암호화 구성 및 키 생성](docs/06-generating-data-encryption-config-and-key.md)** - etcd 암호화 설정
7. **[etcd 클러스터 부트스트랩](docs/07-bootstrapping-etcd-cluster.md)** - 분산 저장소 구성
8. **[Kubernetes 컨트롤 플레인 부트스트랩](docs/08-bootstrapping-kubernetes-control-plane.md)** - API 서버, 컨트롤러 매니저, 스케줄러 설정
9. **[Kubernetes 워커 노드 부트스트랩](docs/09-bootstrapping-kubernetes-worker-nodes.md)** - kubelet, kube-proxy 설정
10. **[kubectl 원격 접속 구성](docs/10-configuring-kubectl-for-remote-access.md)** - 클러스터 접속 설정
11. **[Pod 네트워크 라우트 프로비저닝](docs/11-provisioning-pod-network-routes.md)** - 네트워크 플러그인 설정
12. **[스모크 테스트](docs/12-smoke-test.md)** - 클러스터 동작 확인
13. **[정리](docs/13-cleaning-up.md)** - 리소스 정리

## 개념 문서

튜토리얼을 진행하면서 필요한 네트워킹 및 컴퓨팅 공학 개념을 설명하는 보충 문서들입니다.

| 문서 | 주요 내용 | 관련 단계 |
|------|----------|----------|
| [Linux 네트워킹 기초](concepts/01-linux-networking-fundamentals.md) | 네임스페이스, veth, bridge, iptables, 라우팅 | Step 1, 3, 11 |
| [암호학과 PKI 기초](concepts/02-cryptography-and-pki.md) | 대칭/비대칭 암호화, X.509, TLS, 인증서 체인 | Step 4, 5, 6 |
| [분산 시스템 기초](concepts/03-distributed-systems-basics.md) | CAP 정리, Raft 합의, etcd 아키텍처 | Step 7 |
| [컨테이너 런타임 내부 구조](concepts/04-container-runtime-internals.md) | namespaces, cgroups, OCI, containerd, runc | Step 3, 9 |
| [Kubernetes 컨트롤 플레인 이해](concepts/05-kubernetes-control-plane.md) | API 서버, 어드미션, 컨트롤러 패턴, 스케줄러 | Step 8 |
| [Kubernetes 노드 아키텍처](concepts/06-kubernetes-node-architecture.md) | kubelet, CRI, CNI, kube-proxy | Step 9 |
| [Kubernetes 네트워킹 모델](concepts/07-kubernetes-networking-model.md) | Pod/Service 네트워킹, CNI 플러그인 비교 | Step 11 |
| [인증과 RBAC](concepts/08-authentication-and-rbac.md) | 인증 방식, kubeconfig, RBAC, ServiceAccount | Step 5, 10 |

> 각 튜토리얼 단계 시작 부분에 관련 개념 문서 링크가 포함되어 있습니다.

## 프로젝트 구조

```
k8s-hard-way/
├── concepts/                       # 네트워킹/컴퓨팅 개념 설명 문서
│   ├── README.md                   # 개념 문서 인덱스 및 용어 사전
│   ├── 01-linux-networking-fundamentals.md
│   ├── 02-cryptography-and-pki.md
│   ├── 03-distributed-systems-basics.md
│   ├── 04-container-runtime-internals.md
│   ├── 05-kubernetes-control-plane.md
│   ├── 06-kubernetes-node-architecture.md
│   ├── 07-kubernetes-networking-model.md
│   └── 08-authentication-and-rbac.md
├── docs/                          # 실습 단계별 한글 문서
│   ├── 01-prerequisites.md
│   ├── 02-setting-up-the-jumpbox.md
│   ├── 03-provisioning-compute-resources.md
│   ├── 04-provisioning-ca-and-tls-certificates.md
│   ├── 05-generating-kubernetes-configuration-files.md
│   ├── 06-generating-data-encryption-config-and-key.md
│   ├── 07-bootstrapping-etcd-cluster.md
│   ├── 08-bootstrapping-kubernetes-control-plane.md
│   ├── 09-bootstrapping-kubernetes-worker-nodes.md
│   ├── 10-configuring-kubectl-for-remote-access.md
│   ├── 11-provisioning-pod-network-routes.md
│   ├── 12-smoke-test.md
│   └── 13-cleaning-up.md
├── configs/                        # 설정 파일 템플릿 (참고용)
│   └── README.md
├── units/                          # systemd 유닛 파일 템플릿 (참고용)
│   ├── etcd.service.example
│   ├── kube-apiserver.service.example
│   ├── kube-controller-manager.service.example
│   ├── kube-scheduler.service.example
│   ├── kubelet.service.example
│   └── kube-proxy.service.example
├── .gitignore                      # Git 무시 파일 목록
├── LICENSE                         # Apache 2.0 라이선스
├── CONTRIBUTING.md                 # 기여 가이드라인
├── COPYRIGHT.md                    # 저작권 정보
├── ca.conf                         # CA 설정 파일 템플릿
├── downloads-amd64.txt            # AMD64 아키텍처용 다운로드 URL 목록
├── downloads-arm64.txt            # ARM64 아키텍처용 다운로드 URL 목록
└── README.md                       # 프로젝트 개요 및 시작 가이드
```

## 시작하기

[전제 조건](docs/01-prerequisites.md) 문서부터 시작하세요.

## 참고 사항

- 이 튜토리얼은 **학습 목적**으로 설계되었습니다
- 프로덕션 환경에서는 자동화된 도구(kubeadm, kops 등)를 사용하는 것을 권장합니다
- 각 단계를 순서대로 진행하세요
- 명령어 실행 전에 환경 변수가 올바르게 설정되었는지 확인하세요

## 문제 해결

튜토리얼 진행 중 문제가 발생하면:
1. 각 문서의 "문제 해결" 섹션을 참고하세요
2. 서비스 로그를 확인하세요 (`journalctl -u <service-name>`)
3. 원본 저장소의 [Issues](https://github.com/kelseyhightower/kubernetes-the-hard-way/issues)를 확인하세요

## 기여

이 한글화 튜토리얼에 대한 개선 사항이나 오류 수정은 언제든 환영합니다!

## 라이선스

Apache-2.0 License

