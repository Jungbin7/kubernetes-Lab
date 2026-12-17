# Taints and Tolerations

## 1. Taint와 Toleration의 개념
* **Taint**는 **노드**에 설정하는 거부 조건으로, 특정 조건을 허용하지 않는 Pod가 해당 노드에 배치되지 못하도록 막습니다.
* **Toleration**은 **Pod**에 설정하는 허용 조건으로, 노드의 Taint를 견디고 해당 노드에 스케줄링될 수 있게 합니다.
* 주의할 점: Toleration은 해당 노드에 배치되는 것을 **허용**할 뿐, 반드시 그 노드로 보내도록 **강제**하지는 않습니다.

---

## 2. Node `ROLES`와 `controlplane` 기본 Taint
`kubectl get nodes` 출력에서 보이는 `ROLES`는 노드의 `node-role.kubernetes.io/<역할>` 라벨을 표시한 것입니다.
* `controlplane` 노드는 클러스터 초기화 시 `node-role.kubernetes.io/control-plane` 라벨이 붙습니다.
* 워커 노드는 기본 role 라벨이 없어 `<none>`으로 표시되는 것이 정상입니다.

### `controlplane` 노드의 기본 Taint
* 클러스터 관리 컴포넌트를 보호하기 위해 `controlplane` 노드에는 기본적으로 다음 Taint가 설정되어 있어 일반 Pod가 배치되지 않습니다.
  ```text
  node-role.kubernetes.io/control-plane:NoSchedule
  ```
* `coredns`, `kube-proxy` 같은 시스템 파드는 이 Taint에 맞는 Toleration을 가지고 있어 `controlplane`에도 실행됩니다.

---

## 3. Taint Effect 3가지

| Effect | 동작 방식 |
| :--- | :--- |
| **`NoSchedule`** | Toleration이 없는 새 Pod의 스케줄링을 차단합니다. 이미 실행 중인 기존 Pod는 유지됩니다. |
| **`PreferNoSchedule`** | Toleration이 없는 Pod를 가급적 다른 노드에 배치하지만, 배치할 다른 노드가 없으면 허용합니다. |
| **`NoExecute`** | Toleration이 없는 새 Pod의 스케줄링을 차단하고, 이미 실행 중인 기존 Pod도 즉시 퇴출합니다. |

---

## 4. Taint 설정, 조회 및 삭제 명령어
Taint는 주로 `kubectl taint` 명령어로 관리하며, `kubectl edit node`의 `spec.taints`에서도 수정할 수 있습니다.

```bash
# 1. 노드에 Taint 추가 (key=value:effect)
kubectl taint nodes node01 spray=mortein:NoSchedule

# 2. 노드의 Taint 조회
kubectl describe node controlplane | grep -i -A 2 taints

# 3. 노드에서 Taint 삭제 (기존 Taint 문자열 끝에 - 붙이기)
kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-
```

---

## 5. Pod `tolerations` YAML 작성 및 `operator`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: bee
spec:
  containers:
  - name: bee
    image: nginx
  tolerations:
  - key: "spray"
    operator: "Equal"     # 생략 시 기본값은 Equal
    value: "mortein"
    effect: "NoSchedule"  # 철자 주의 (effect)
```

### `operator` 비교
* **`Equal`**: `key`와 `value`가 모두 일치해야 Taint를 허용합니다. 생략 시 기본값입니다.
* **`Exists`**: `value`를 적지 않으며, 해당 `key`가 존재하기만 하면 값과 무관하게 허용합니다. `key`까지 생략하고 `operator: Exists`만 쓰면 모든 Taint를 허용합니다.

> 공식 문서: [Kubernetes Docs - Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
