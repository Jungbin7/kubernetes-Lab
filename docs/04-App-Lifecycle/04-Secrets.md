# Secrets

## 1. Secret이란 무엇인가?
* **Secret**은 비밀번호, API 키, TLS 인증서, 토큰처럼 **민감한 데이터를 일반 Pod YAML이나 ConfigMap에서 분리해 보관**하는 오브젝트입니다.
* 사용 방식은 `ConfigMap`과 거의 동일하지만, `kubectl describe secret` 실행 시 값을 화면에 노출하지 않고 크기만 표시하는 등 보안 기능이 추가되어 있습니다.

---

## 2. Secret의 주요 `Type`
`Type`은 이 Secret이 어떤 용도로 쓰이는지 나타내는 분류 기준입니다.

| Type | 용도 |
| :--- | :--- |
| **`Opaque`** | 기본값입니다. DB 비밀번호나 API 키처럼 사용자가 원하는 `key: value` 쌍을 자유롭게 저장할 때 사용합니다. |
| **`kubernetes.io/service-account-token`** | ServiceAccount가 API 서버에 인증할 때 사용하는 토큰용 Secret입니다. `ca.crt`, `namespace`, `token` 3개 키가 들어갑니다. |
| **`kubernetes.io/tls`** | HTTPS 통신용 인증서 Secret입니다. `tls.crt`와 `tls.key` 키가 포함됩니다. |
| **`kubernetes.io/dockerconfigjson`** | 프라이빗 컨테이너 레지스트리 로그인 인증 정보를 저장할 때 사용합니다. |

---

## 3. Secret 생성 방법 (`data` vs `stringData` vs 명령형)

### 1) 명령형으로 생성 (`Opaque` 타입)
명령어를 사용하면 별도의 base64 인코딩 없이 평문을 그대로 넘겨도 쿠버네티스가 자동으로 인코딩해 저장합니다.

```bash
kubectl create secret generic db-secret \
  --from-literal=DB_Host=sql01 \
  --from-literal=DB_User=root \
  --from-literal=DB_Password=password123
```

### 2) YAML로 생성할 때 `data`와 `stringData` 차이
* **`data:`** 아래에는 반드시 **`base64`로 인코딩된 값**만 적어야 합니다. 평문을 그대로 적으면 오류가 발생합니다.
* **`stringData:`**를 사용하면 YAML에서도 **평문 그대로** 적을 수 있으며, 적용 시 쿠버네티스가 자동으로 base64로 변환해 저장합니다.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_Host: sql01
  DB_User: root
  DB_Password: password123
```

---

## 4. Secret 조회 및 값 디코딩 확인
`kubectl describe secret`은 보안을 위해 값을 가리고 바이트 크기만 보여줍니다. 실제 값을 확인하려면 `-o yaml`로 base64 문자열을 꺼낸 뒤 `base64 -d`로 디코딩합니다.

```bash
# 1. Secret 목록 및 data key 개수 확인
kubectl get secrets

# 2. 상세 구조 확인 (값 대신 바이트 크기 표시)
kubectl describe secret db-secret

# 3. 인코딩된 값 조회 및 평문 디코딩
kubectl get secret db-secret -o yaml
echo -n 'c3FsMDE=' | base64 -d
```

---

## 5. Pod에 Secret 연결하여 DB 접속 정보 주입하기

### 1) Secret의 모든 키를 환경변수로 일괄 주입 (`envFrom.secretRef`)
```yaml
spec:
  containers:
  - name: webapp
    image: kodekloud/simple-webapp-mysql
    envFrom:
    - secretRef:
        name: db-secret
```

### 2) 특정 키 하나만 환경변수로 주입 (`valueFrom.secretKeyRef`)
```yaml
spec:
  containers:
  - name: webapp
    image: kodekloud/simple-webapp-mysql
    env:
    - name: DB_Password
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: DB_Password
```

### 3) 볼륨으로 마운트해 파일로 읽기
```yaml
spec:
  containers:
  - name: webapp
    image: nginx
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secret-volume
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: db-secret
```

> 공식 문서: [Kubernetes Docs - Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
