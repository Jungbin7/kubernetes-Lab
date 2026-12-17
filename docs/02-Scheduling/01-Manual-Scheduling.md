# Manual Scheduling

## 1. Manual Scheduling이란?
* 쿠버네티스에서는 기본적으로 `kube-scheduler`가 노드의 자원 상태와 조건을 계산해 Pod를 자동으로 배치합니다.
* 만약 클러스터에 `kube-scheduler`가 없거나 특정 노드에 직접 Pod를 고정 배치해야 할 때, Pod 정의의 `spec.nodeName` 필드에 노드 이름을 직접 지정해 스케줄링할 수 있습니다.

---

## 2. `Pending` 상태와 `Events: <none>` 판독법
Pod가 `Pending` 상태일 때 `kubectl describe pod <파드명>`의 하단 `Events:`를 보면 원인을 구분할 수 있습니다.

| `Events:` 출력 | 원인 |
| :--- | :--- |
| `FailedScheduling` 메시지 출력 | `kube-scheduler`는 정상 동작 중이지만, 자원 부족·Taint·Affinity 등의 조건 때문에 배치할 노드를 찾지 못한 상태입니다. |
| **`<none>`** | **스케줄러가 아예 존재하지 않거나 동작하지 않아** Pod를 배치할 주체가 없는 상태입니다. |

* `kubectl get pods -n kube-system`으로 `kube-scheduler` 파드가 실행 중인지 확인합니다.

---

## 3. `spec.nodeName` 지정 방법
`spec` 바로 아래에 `nodeName` 필드를 추가합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: node01        # 배치할 노드 이름 직접 지정
  containers:
  - name: nginx
    image: nginx
```

* 필드 위치나 철자가 기억나지 않을 때는 `kubectl explain`으로 바로 찾을 수 있습니다.
  ```bash
  kubectl explain pod.spec | grep -i node
  ```

---

## 4. Pod 재배치 및 특정 노드의 Pod만 조회하기

### 1) 이미 실행 중인 Pod를 다른 노드로 옮기기
`spec.nodeName`은 실행 중인 Pod에서 수정할 수 없는 불변 필드이므로 삭제 후 다시 생성해야 합니다.
```bash
# YAML 수정 후 강제 재생성 (파일 앞에 -f 필수, 리소스 종류 중복 기재 금지)
kubectl replace --force -f nginx.yaml
```

### 2) 특정 노드에 배치된 Pod만 조회하기
```bash
# 1. NODE 열을 포함해 전체 조회
kubectl get pods -o wide
kubectl get pods -A -o wide

# 2. 특정 노드(node01)에 실행 중인 Pod만 필터링 조회
kubectl get pods --field-selector spec.nodeName=node01
kubectl get pods -A --field-selector spec.nodeName=node01
```

> 공식 문서: [Kubernetes Docs - Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
