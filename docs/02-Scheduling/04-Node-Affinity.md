# Node Affinity

## 1. Node Affinity란?
* **Node Affinity**는 Pod가 특정 라벨을 가진 노드에만 배치되도록 스케줄링 조건을 거는 기능입니다.
* 단순한 `nodeSelector`보다 정교한 조건식을 사용할 수 있습니다.
* 참고: Taint는 노드가 Pod를 밀어내는 설정이고, Node Affinity는 Pod가 원하는 노드를 끌어당기는 설정입니다.

---

## 2. 스케줄링 강도 2가지

| 타입 | 동작 방식 |
| :--- | :--- |
| **`requiredDuringSchedulingIgnoredDuringExecution`** | 필수 조건입니다. 조건에 맞는 노드가 없으면 Pod는 `Pending` 상태로 대기합니다. |
| **`preferredDuringSchedulingIgnoredDuringExecution`** | 선호 조건입니다. 조건에 맞는 노드를 우선 선택하되, 없으면 다른 노드에도 배치합니다. `weight` 값으로 우선순위를 부여합니다. |

* 두 타입 모두 뒷부분이 `IgnoredDuringExecution`이므로, 이미 실행 중인 Pod는 이후에 노드 라벨이 변경되더라도 퇴출되지 않습니다.

---

## 3. `matchExpressions`의 `operator` 종류

| Operator | `values` 필요 여부 | 의미 |
| :--- | :---: | :--- |
| **`In`** | 필요 | 노드 라벨 값이 `values` 목록 중 하나와 일치해야 합니다. |
| **`NotIn`** | 필요 | 노드 라벨 값이 `values` 목록에 포함되지 않아야 합니다. |
| **`Exists`** | 불필요 | 해당 `key` 라벨이 존재하기만 하면 값과 무관하게 일치합니다. |
| **`DoesNotExist`** | 불필요 | 해당 `key` 라벨이 없는 노드만 선택합니다. |
| **`Gt`** / **`Lt`** | 필요 | 노드 라벨 값이 지정한 숫자보다 크거나 작은 노드를 선택합니다. |

* `controlplane` 노드의 기본 라벨인 `node-role.kubernetes.io/control-plane`처럼 키만 있고 값이 비어 있는 라벨을 대상으로 할 때는 `Exists`를 사용합니다.

---

## 4. Deployment YAML 작성 및 자주 틀리는 포인트

### 1) `In` 연산자 사용 예시
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: blue
  template:
    metadata:
      labels:
        app: blue
    spec:
      affinity:                 # 반드시 spec.template.spec 아래에 위치
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: color
                operator: In    # 필수 필드
                values:         # 복수형이므로 반드시 배열(-) 형태
                - blue
      containers:
      - name: nginx
        image: nginx
```

### 2) `Exists` 연산자 사용 예시
```yaml
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: Exists
```

### 작성 및 디버깅 팁
1. **Deployment 내 위치**: Deployment에는 `spec`이 두 번 나옵니다. `affinity`는 바깥 `spec`이 아니라 `spec.template.spec` 아래에, 즉 `containers`와 같은 들여쓰기 수준에 넣어야 합니다.
2. **`operator` 누락 주의**: `matchExpressions`에서 `operator`는 필수 항목입니다.
3. **`values`는 배열**: 필드 이름이 복수형인 `values`이므로 문자열이 아니라 `- blue`처럼 하이픈 리스트로 작성해야 합니다.
4. **뼈대 생성 후 붙여넣기**: 처음부터 YAML을 다 치지 말고 `kubectl create deployment red --image=nginx --replicas=2 --dry-run=client -o yaml > red.yaml`로 기본 파일을 뽑은 뒤 `affinity` 블록만 추가하는 것이 가장 빠르고 정확합니다.

---

## 5. 노드 라벨 확인 및 부여 명령어

```bash
# 노드에 붙은 라벨 목록 확인
kubectl get nodes --show-labels

# 노드에 라벨 추가
kubectl label nodes node01 color=blue
```

> 공식 문서: [Kubernetes Docs - Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
