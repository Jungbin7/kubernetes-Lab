# Deployment

## 1. Deployment란 무엇인가?
* **Deployment**는 `Pod`와 `ReplicaSet`을 한 단계 위에서 관리하는 상위 워크로드 오브젝트입니다.
* 관리 계층 구조는 다음과 같습니다.
  ```text
  Deployment    ─ 배포 전략, 롤링 업데이트, 롤백 관리
      └── ReplicaSet    ─ 지정된 Pod 개수 유지
              └── Pod   ─ 실제 컨테이너 실행
  ```
* `ReplicaSet`은 템플릿이 바뀌어도 기존 Pod를 자동으로 교체하지 않지만, **Deployment는 새 ReplicaSet을 만들어 기존 Pod를 순차적으로 교체하고 문제 시 이전 버전으로 롤백**할 수 있습니다.

---

## 2. Deployment YAML 구조 및 3가지 라벨 구분

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-frontend
  labels:                 # ① Deployment 리소스 자체의 라벨
    app: frontend
spec:
  replicas: 3
  selector:               # ② 관리할 Pod를 찾는 조건
    matchLabels:
      app: frontend
  template:               # ③ 새로 생성할 Pod의 설계도
    metadata:
      labels:             # 생성되는 Pod에 실제로 붙는 라벨 (②와 일치 필수)
        app: frontend
    spec:
      containers:
      - name: httpd
        image: httpd:2.4-alpine
        ports:
        - containerPort: 80
```

### 3곳의 `labels` 역할 비교
| 위치 | 대상 | 역할 |
| :--- | :--- | :--- |
| `metadata.labels` | **Deployment 자체** | `kubectl get deploy -l ...` 등으로 Deployment를 조회할 때 사용하며 생략 가능합니다. |
| `spec.selector.matchLabels` | **관리 대상 Pod 검색 조건** | 이 Deployment와 하위 ReplicaSet이 어떤 라벨을 가진 Pod를 관리할지 지정합니다. |
| `spec.template.metadata.labels` | **생성될 Pod** | 새로 생성되는 Pod에 실제로 부여되는 라벨입니다. `matchLabels`와 반드시 일치해야 합니다. |

### `selector`와 `template`의 관계
마트 진열대에 비유하면 두 필드의 역할이 명확히 구분됩니다.
* **`selector`는 확인 기준입니다**: 진열대에 `app: frontend` 라벨을 단 Pod가 현재 몇 개 있는지 세는 기준입니다.
* **`template`은 생산 설계도입니다**: 목표 개수인 `replicas`보다 부족할 때, 새로 생성해 채워 넣을 Pod의 사양서입니다.
* 새로 태어나는 Pod는 바로 `template.metadata.labels`에 적힌 라벨을 그대로 달고 생성됩니다. 따라서 `selector.matchLabels`와 `template.metadata.labels`가 일치해야만 Deployment가 자신이 만든 Pod를 정상적으로 인식하고 개수를 유지할 수 있습니다.

---

## 3. `kubectl get deploy` 상태 컬럼 해석

```text
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
frontend-deployment   0/4     4            0           3s
```

| 컬럼 | 의미 |
| :--- | :--- |
| `READY` | 목표 개수 중 현재 `Ready` 상태가 되어 요청을 받을 수 있는 Pod 수입니다. |
| `UP-TO-DATE` | 현재 Deployment의 최신 템플릿으로 생성된 Pod 수입니다. `Ready` 전이라도 최신 버전으로 생성되면 카운트됩니다. |
| `AVAILABLE` | `Ready` 상태 이후 서비스에 실제 투입 가능한 Pod 수입니다. |

---

## 4. Deployment 기본 `kubectl` 명령어

```bash
# 1. 명령형으로 Deployment 생성
kubectl create deployment httpd-frontend --image=httpd:2.4-alpine --replicas=3

# 2. YAML 파일만 미리 추출
kubectl create deployment webapp --image=nginx --dry-run=client -o yaml > deploy.yaml

# 3. 스케일링
kubectl scale deployment httpd-frontend --replicas=5

# 4. 이미지 업데이트 (자동 Rolling Update 수행)
kubectl set image deployment httpd-frontend httpd=httpd:2.4.59

# 5. 배포 진행 상태 / 이력 / 롤백
kubectl rollout status deployment httpd-frontend
kubectl rollout history deployment httpd-frontend
kubectl rollout undo deployment httpd-frontend
```

> 공식 문서: [Kubernetes Docs - Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
