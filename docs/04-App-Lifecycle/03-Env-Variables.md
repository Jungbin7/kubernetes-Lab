# Environment Variables and ConfigMap

## 1. 환경변수와 `ConfigMap`의 역할
* 컨테이너 이미지나 애플리케이션 코드를 수정하지 않고 외부에서 설정값을 주입하기 위해 환경변수를 사용합니다.
* **`ConfigMap`**: 비밀번호나 토큰이 아닌 일반 설정 정보(DB 호스트 주소, 포트 번호, 앱 색상, 설정 파일 등)를 `key: value` 형태로 분리해 보관하는 오브젝트입니다.
* 민감한 비밀번호·인증서·API 키는 `ConfigMap`이 아닌 `Secret`에 보관합니다.

---

## 2. `ConfigMap` 생성 및 조회 명령어

### 1) 명령형 생성 방법 3가지
```bash
# 1. 리터럴 값으로 직접 생성
kubectl create configmap webapp-config-map \
  --from-literal=APP_COLOR=darkblue \
  --from-literal=APP_OTHER=disregard

# 2. .env 또는 일반 파일 내용으로부터 생성
kubectl create configmap app-env-cm --from-env-file=app.env
kubectl create configmap app-file-cm --from-file=config.properties

# 3. YAML 파일로 생성
kubectl apply -f configmap.yaml
```

### 2) YAML 정의 예시
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config-map
data:
  APP_COLOR: darkblue
  APP_OTHER: disregard
```

### 3) 조회 명령어
```bash
kubectl get cm
kubectl describe cm db-config
kubectl get cm db-config -o yaml
```

---

## 3. Pod에 환경변수 및 ConfigMap을 연결하는 4가지 방법

### 1) Pod YAML에 직접 값 지정
```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    env:
    - name: APP_COLOR
      value: pink
```

### 2) `ConfigMap`에서 특정 키 1개만 환경변수로 연결 (`valueFrom.configMapKeyRef`)
ConfigMap 안에 여러 키가 있어도 필요한 키 하나만 골라 주입할 때 사용합니다.

```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    env:
    - name: APP_COLOR
      valueFrom:
        configMapKeyRef:
          name: webapp-config-map
          key: APP_COLOR
```

### 3) `ConfigMap`의 모든 키를 한꺼번에 환경변수로 연결 (`envFrom.configMapRef`)
```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    envFrom:
    - configMapRef:
        name: webapp-config-map
```

### 4) `ConfigMap`을 볼륨으로 마운트해 파일로 읽기
`volumes`와 `volumeMounts`를 연결하면 ConfigMap의 각 키가 파일 이름으로, 값이 파일 내용으로 컨테이너 내부 경로에 생성됩니다.

```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    volumeMounts:
    - name: config-vol
      mountPath: /etc/config
  volumes:
  - name: config-vol
    configMap:
      name: webapp-config-map
```

---

## 4. ConfigMap 수정 시 반영 여부 및 확인 방법
* **환경변수로 주입한 경우**: ConfigMap을 수정해도 이미 실행 중인 Pod의 환경변수는 자동으로 바뀌지 않으므로, Pod를 재시작해야 새 값이 반영됩니다.
* **볼륨으로 마운트한 경우**: Pod를 재시작하지 않아도 일정 동기화 주기 이후 마운트된 파일 내용이 자동으로 갱신됩니다.

```bash
# 실행 중인 Pod 내부에 주입된 환경변수 확인
kubectl exec webapp-color -- env
```

> 공식 문서: [Kubernetes Docs - ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
