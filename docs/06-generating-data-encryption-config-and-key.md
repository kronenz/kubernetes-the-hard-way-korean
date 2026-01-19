# 데이터 암호화 구성 및 키 생성 (Generating the Data Encryption Config and Key)

Kubernetes는 etcd에 저장되는 민감한 데이터를 암호화할 수 있습니다. 이 단계에서는 데이터 암호화를 위한 암호화 키와 구성 파일을 생성합니다.

> **배경 지식**: 이 단계를 시작하기 전에 다음 개념 문서를 읽어보시면 도움이 됩니다:
> - [암호학과 PKI 기초](../concepts/02-cryptography-and-pki.md) - 대칭 암호화 (AES-CBC) 원리

## 목표

- 데이터 암호화 키 생성
- 암호화 구성 파일 생성
- 컨트롤 플레인 노드에 배포

## 1. 암호화 키 생성

Jumpbox에서 암호화 키를 생성합니다:

```bash
cd ~/k8s-hard-way/encryption

# 32바이트 암호화 키 생성 (base64 인코딩)
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)

echo $ENCRYPTION_KEY
```

생성된 키를 안전한 곳에 저장해 두세요. 이 키는 etcd에 저장된 데이터를 암호화/복호화하는 데 사용됩니다.

## 2. 암호화 구성 파일 생성

생성한 암호화 키를 사용하여 암호화 구성 파일을 생성합니다:

```bash
cat > encryption-config.yaml <<EOF
apiVersion: v1
kind: EncryptionConfig
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: ${ENCRYPTION_KEY}
      - identity: {}
EOF
```

이 구성 파일은:
- `secrets` 리소스에 대해 암호화를 활성화합니다
- `aescbc` 프로바이더를 사용하여 암호화합니다
- `identity` 프로바이더는 암호화되지 않은 데이터를 그대로 유지합니다 (호환성을 위해)

## 3. 암호화 구성 파일 확인

생성된 파일이 올바른지 확인합니다:

```bash
cat encryption-config.yaml
```

출력 예시:
```yaml
apiVersion: v1
kind: EncryptionConfig
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-key>
      - identity: {}
```

## 4. 암호화 구성 파일 배포

암호화 구성 파일을 컨트롤 플레인 노드에 배포합니다:

```bash
scp encryption-config.yaml controller:/var/lib/kubernetes/
```

## 5. 파일 권한 설정

보안을 위해 암호화 구성 파일의 권한을 제한합니다:

```bash
ssh controller "sudo chmod 600 /var/lib/kubernetes/encryption-config.yaml"
```

## 6. 배포 확인

파일이 올바르게 배포되었는지 확인합니다:

```bash
ssh controller "sudo ls -la /var/lib/kubernetes/encryption-config.yaml"
```

## 중요 사항

⚠️ **주의사항**:

1. **암호화 키 보관**: 생성한 암호화 키(`ENCRYPTION_KEY`)를 안전한 곳에 백업해 두세요. 이 키를 잃어버리면 암호화된 데이터를 복호화할 수 없습니다.

2. **키 로테이션**: 프로덕션 환경에서는 정기적으로 암호화 키를 로테이션해야 합니다.

3. **보안**: 암호화 구성 파일에는 민감한 정보가 포함되어 있으므로 적절한 권한으로 보호해야 합니다.

## 다음 단계

데이터 암호화 구성 및 키 생성이 완료되었습니다. 다음 단계로 진행하세요:

👉 [etcd 클러스터 부트스트랩](07-bootstrapping-etcd-cluster.md)

