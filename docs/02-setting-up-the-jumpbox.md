# Jumpbox 설정 (Setting up the Jumpbox)

Jumpbox는 다른 모든 노드에 접근하고 제어할 수 있는 중앙 관리 호스트입니다. 이 단계에서는 Jumpbox를 설정하여 나머지 노드들에 쉽게 접근할 수 있도록 구성합니다.

## 목표

- SSH 키 기반 인증 설정
- 모든 노드에 대한 SSH 접근 구성
- 필요한 도구 설치 (kubectl, cfssl 등)

## 1. SSH 키 생성

Jumpbox에서 SSH 키 쌍을 생성합니다:

```bash
# SSH 키 디렉토리 생성
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# SSH 키 쌍 생성 (이미 있다면 건너뛰기)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""

# 공개 키 확인
cat ~/.ssh/id_rsa.pub
```

## 2. 공개 키를 모든 노드에 배포

생성한 공개 키를 컨트롤 플레인 노드와 워커 노드에 복사합니다:

```bash
# 컨트롤 플레인 노드에 공개 키 복사
ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@${CONTROLLER_IP}

# 워커 노드 0에 공개 키 복사
ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@${WORKER_0_IP}

# 워커 노드 1에 공개 키 복사
ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@${WORKER_1_IP}
```

> **참고**: 비밀번호를 입력하라는 메시지가 나타나면 각 노드의 사용자 비밀번호를 입력하세요.

## 3. SSH 설정 파일 구성

SSH 접속을 더 쉽게 하기 위해 `~/.ssh/config` 파일을 구성합니다:

```bash
cat > ~/.ssh/config <<EOF
Host controller
    HostName ${CONTROLLER_IP}
    User ubuntu
    IdentityFile ~/.ssh/id_rsa
    StrictHostKeyChecking no

Host worker-0
    HostName ${WORKER_0_IP}
    User ubuntu
    IdentityFile ~/.ssh/id_rsa
    StrictHostKeyChecking no

Host worker-1
    HostName ${WORKER_1_IP}
    User ubuntu
    IdentityFile ~/.ssh/id_rsa
    StrictHostKeyChecking no
EOF

chmod 600 ~/.ssh/config
```

이제 다음과 같이 간단하게 접속할 수 있습니다:

```bash
ssh controller
ssh worker-0
ssh worker-1
```

## 4. 필수 도구 설치

### kubectl 설치

```bash
# kubectl 다운로드
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# 실행 권한 부여
chmod +x kubectl

# 시스템 경로로 이동
sudo mv kubectl /usr/local/bin/

# 버전 확인
kubectl version --client
```

### cfssl 설치 (인증서 생성 도구)

```bash
# cfssl 다운로드
wget -q --show-progress --https-only --timestamping \
  https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssl_1.6.4_linux_amd64 \
  https://github.com/cloudflare/cfssl/releases/download/v1.6.4/cfssljson_1.6.4_linux_amd64

# 실행 권한 부여
chmod +x cfssl_1.6.4_linux_amd64 cfssljson_1.6.4_linux_amd64

# 시스템 경로로 이동
sudo mv cfssl_1.6.4_linux_amd64 /usr/local/bin/cfssl
sudo mv cfssljson_1.6.4_linux_amd64 /usr/local/bin/cfssljson

# 버전 확인
cfssl version
```

## 5. 작업 디렉토리 생성

인증서와 설정 파일을 저장할 디렉토리를 생성합니다:

```bash
mkdir -p ~/k8s-hard-way/{certs,configs,encryption}
cd ~/k8s-hard-way
```

## 6. 연결 테스트

모든 노드에 비밀번호 없이 접속할 수 있는지 확인합니다:

```bash
# 컨트롤 플레인 노드 접속 테스트
ssh controller "hostname"

# 워커 노드 0 접속 테스트
ssh worker-0 "hostname"

# 워커 노드 1 접속 테스트
ssh worker-1 "hostname"
```

모든 명령이 성공적으로 실행되면 Jumpbox 설정이 완료된 것입니다.

## 다음 단계

Jumpbox 설정이 완료되었습니다. 다음 단계로 진행하세요:

👉 [컴퓨트 리소스 프로비저닝](03-provisioning-compute-resources.md)

