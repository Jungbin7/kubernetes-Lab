# Imperative Commands

## 1. 명령형 커맨드란?
* YAML 파일을 처음부터 직접 작성하지 않고, `kubectl` 명령어 한 줄로 리소스를 즉시 생성하거나 기본 YAML 템플릿을 추출하는 방식입니다.
* 실전에서는 **리소스를 바로 생성**하거나 **`--dry-run=client -o yaml`로 뼈대만 뽑아 수정**할 때 자주 사용합니다.

---

## 2. 자주 쓰는 명령형 생성 치트시트

### 1) Pod 생성 및 라벨 부여
```bash
# 기본 Pod 생성
kubectl run nginx-pod --image=nginx:alpine

# 생성과 동시에 라벨 부여 (--labels 또는 -l)
kubectl run redis --image=redis:alpine --labels="tier=db"

# 이미 생성된 Pod에 라벨 추가
kubectl label pods redis tier=db
```

### 2) Pod와 ClusterIP Service 동시 생성
```bash
# Pod 생성 + ClusterIP Service 자동 노출
kubectl run httpd --image=httpd:alpine --port=80 --expose
```
* `--port=80`은 Pod의 `containerPort: 80`을 설정하며, `kubectl describe pod`에서는 `Port: 80/TCP`로 표시됩니다.
* `--expose`는 해당 Pod의 기본 라벨인 `run=httpd`를 `Selector`로 연결한 `ClusterIP` Service를 함께 생성합니다.
* 두 단계로 나누어 실행할 때는 다음과 같습니다.
  ```bash
  kubectl run httpd --image=httpd:alpine --port=80
  kubectl expose pod httpd --port=80
  ```

### 3) Namespace 및 Deployment 생성
```bash
# Namespace 생성
kubectl create namespace dev-ns

# 특정 Namespace에 Deployment 생성
kubectl create deployment redis-deploy -n dev-ns --image=redis --replicas=2

# YAML 파일로만 추출
kubectl create deployment webapp --image=nginx --dry-run=client -o yaml > deploy.yaml
```

---

## 3. 리소스 탐색 명령어

### 1) `kubectl api-resources` vs `kubectl get all`
* **`kubectl api-resources`**: 클러스터에서 사용 가능한 **모든 API 리소스 종류 목록**과 각 리소스의 `APIVERSION`, `NAMESPACED` 여부를 조회합니다.
* **`kubectl get all`**: 현재 네임스페이스에 **실제로 배포되어 있는 주요 리소스**를 조회합니다. Pod, Service, Deployment, ReplicaSet, StatefulSet 등 일부 리소스만 출력되며 ConfigMap, Secret, Ingress 등은 포함되지 않습니다.

### 2) `kubectl explain`으로 필드 문서 조회
YAML 필드 이름, 위치, 데이터 타입이 기억나지 않을 때 클러스터 내장 API 스키마 문서를 바로 조회할 수 있습니다.

#### 단계별 탐색 방법
1. **최상위 1단계 필드만 확인**
   ```bash
   kubectl explain pod
   ```
   * `apiVersion`, `kind`, `metadata`, `spec`, `status`처럼 바로 한 단계 아래 필드만 보여줍니다.

2. **점 표기법으로 특정 하위 필드 파고들기**
   ```bash
   kubectl explain pod.spec
   kubectl explain deployment.spec
   kubectl explain service.spec.ports
   ```
   * 확인하고 싶은 경로를 `.`으로 이어 붙여 해당 위치의 필드 목록과 설명, `TYPE`을 확인합니다.

3. **`--recursive`로 모든 중첩 필드를 한 번에 펼치기**
   ```bash
   kubectl explain pod --recursive
   kubectl explain service.spec.ports --recursive
   ```
   * 기본 `kubectl explain`은 1단계 아래까지만 보여주지만, `--recursive` 플래그를 붙이면 **그 아래에 중첩된 모든 하위 필드까지 단일 출력으로 전부 펼쳐서** 보여줍니다.
   * 들여쓰기 계층으로 부모와 자식 필드 관계를 한눈에 파악할 수 있습니다.
   ```text
   FIELDS:
     appProtocol	<string>
     name	<string>
     nodePort	<integer>
     port	<integer> -required-
     protocol	<string>
     targetPort	<IntOrString>
   ```
   * 긴 리소스에서 특정 필드의 정확한 위치가 기억나지 않을 때는 `grep`과 함께 쓰면 빠르게 찾을 수 있습니다.
     ```bash
     kubectl explain pod.spec --recursive | grep -i -B 2 -A 3 hostNetwork
     ```

#### `TYPE` 표기 읽는 법
* `<string>`, `<integer>`, `<boolean>`: 단일 문자열, 정수, 불리언 값
* `<IntOrString>`: 숫자 포트 번호 또는 문자열 포트 이름 모두 허용
* `<Object>`: 중첩된 단일 객체
* `<[]Container>`, `<[]Object>`: 해당 객체 여러 개가 들어가는 배열 목록

---

> 공식 문서: [Kubernetes Docs - kubectl Conventions](https://kubernetes.io/docs/reference/kubectl/conventions/)
