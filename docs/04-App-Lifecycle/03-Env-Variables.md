# Environment Variables and ConfigMap

## 1. 환경변수와 `ConfigMap`의 역할
* 컨테이너 내부 애플리케이션이 동작할 때 필요한 설정값을 코드나 이미지에 고정하지 않고 외부에서 주입하기 위해 환경변수를 사용합니다.
* **`ConfigMap`**: 비밀번호나 토큰이 아닌 일반 설정 정보(DB 호스트 주소, 포트 번호, 앱 색상, 로그 레벨 등)를 `key: value` 형태로 분리해 보관하는 오브젝트입니다.
* 민감한 비밀번호·인증서·API 키는 `ConfigMap`이 아닌 `Secret`에 보관합니다.

---

## 2. `ConfigMap` 생성 및 조회 명령어

```bash
# 1. 리터럴 값으로 ConfigMap 바로 생성
kubectl create configmap webapp-config-map \
  --from-literal=APP_COLOR=darkblue \
  --from-literal=APP_OTHER=disregard

# 2. ConfigMap 목록 및 내용 확인 (줄임 이름: cm)
kubectl get cm
kubectl describe cm db-config
kubectl get cm db-config -o yaml
```

---

## 3. Pod에 환경변수 주입하는 3가지 방법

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

### 2) `ConfigMap`에서 특정 키 1개만 연결 (`valueFrom.configMapKeyRef`)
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

### 3) `ConfigMap`의 모든 키를 한꺼번에 연결 (`envFrom.configMapRef`)
```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    envFrom:
    - configMapRef:
        name: webapp-config-map
```

> 공식 문서: [Kubernetes Docs - ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
