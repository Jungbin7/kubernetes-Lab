# PriorityClass

## 1. PriorityClass란 무엇인가?
* **PriorityClass**는 클러스터의 자원이 부족할 때 **Pod 간의 스케줄링 우선순위와 선점 여부를 결정하는 숫자 점수**를 정의하는 오브젝트입니다.
* 노드의 CPU나 메모리가 부족해 모든 Pod를 실행할 수 없을 때 다음 두 가지 기준으로 동작합니다.
  1. **스케줄링 우선순위**: 대기 중인 Pod가 여러 개일 때 `value`가 높은 Pod를 먼저 노드에 배치합니다.
  2. **선점**: 우선순위가 높은 Pod를 배치할 공간이 없으면, 우선순위가 낮은 기존 Pod를 노드에서 종료시킨 뒤 그 자리에 높은 우선순위 Pod를 배치합니다.

---

## 2. 핵심 특성 및 기본 내장 클래스
* **클러스터 전역 리소스**: `PriorityClass`는 특정 네임스페이스에 속하지 않습니다. 클러스터 전체 노드의 자원을 모든 네임스페이스가 공유하므로 전역으로 관리됩니다.
* **기본 내장 PriorityClass 2가지**: 모든 쿠버네티스 클러스터에는 시스템 파드 보호를 위해 다음 2개의 클래스가 기본 생성되어 있습니다.
  * `system-cluster-critical`: `value`는 `2000000000`
  * `system-node-critical`: `value`는 `2000001000`

---

## 3. `preemptionPolicy`와 `globalDefault`

### 1) `preemptionPolicy` 종류
| 정책 값 | 동작 방식 |
| :--- | :--- |
| **`PreemptLowerPriority`** | 기본값입니다. 자리가 부족할 때 자신보다 `value`가 낮은 기존 Pod를 종료시키고 그 자리를 차지합니다. |
| **`Never`** | 자신보다 낮은 우선순위 Pod가 실행 중이어도 쫓아내지 않고, 빈 자리가 생길 때까지 `Pending` 상태로 대기합니다. |

### 2) `globalDefault`
`priorityClassName`을 따로 적지 않고 Pod를 생성했을 때 어떤 기본 우선순위를 줄지 결정하는 옵션입니다.

* **`globalDefault: true`인 클래스가 없는 경우**: `priorityClassName`을 생략하고 만든 모든 새 Pod의 기본 `priority` 값은 `0`이 됩니다.
* **`globalDefault: true`인 클래스가 있는 경우**: 예를 들어 `value: 1000`, `globalDefault: true`인 클래스를 만들어 두면, 앞으로 `priorityClassName`을 적지 않고 새로 생성하는 모든 Pod에 이 클래스와 `priority: 1000`이 자동으로 적용됩니다.
* **신규 Pod에만 적용**: 이미 클러스터에서 실행 중인 기존 Pod에는 소급 적용되지 않으며, 설정 이후 새로 생성되는 Pod부터 적용됩니다.
* **클러스터당 최대 1개 제한**: 기본값이 두 개 이상 존재하면 어떤 클래스를 기본 적용할지 모호해지므로, 클러스터 전체에서 1개만 `true`로 지정할 수 있습니다.
* **`high-priority` 같은 특수 클래스는 `false` 유지**: 높은 우선순위 클래스를 `true`로 두면 별도 지정 없이 만든 일반 Pod까지 전부 높은 우선순위를 받아 기존 Pod를 퇴출시킬 수 있으므로, 필요한 Pod에만 직접 지정하도록 `false`로 둡니다.

---

## 4. PriorityClass YAML 구조 및 생성 명령어
`PriorityClass`는 `apiVersion: scheduling.k8s.io/v1`을 사용하며, `spec` 블록 없이 최상위에 `value`, `globalDefault`, `preemptionPolicy`를 바로 작성합니다.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "중요 애플리케이션용 높은 우선순위 클래스"
```

```bash
# 명령형으로 PriorityClass 생성
kubectl create priorityclass high-priority \
  --value=100000 \
  --preemption-policy=PreemptLowerPriority \
  --global-default=false

# PriorityClass 목록 및 상세 조회 (줄임 이름: pc)
kubectl get priorityclasses
kubectl get pc
kubectl describe pc system-node-critical
```

---

## 5. Pod에 PriorityClass 적용 및 수정 절차
PriorityClass는 별도의 `PriorityClass` 리소스를 먼저 클러스터에 등록해 둔 뒤, **Pod YAML의 `spec.priorityClassName`에 그 이름(`metadata.name`)을 지정해 연결**합니다.

* **점수 숫자를 직접 적지 않는 이유**: Pod YAML에 `priority: 100000`처럼 숫자를 직접 작성하면 API 서버가 생성을 거부합니다. 대신 `priorityClassName`으로 클래스 이름만 지정하면, API 서버가 해당 `PriorityClass`를 조회해 `priority` 숫자와 `preemptionPolicy`를 자동으로 채워 넣습니다.
* **`priorityClassName`을 생략한 경우**: `globalDefault: true`로 지정된 클래스가 있으면 그 클래스가 적용되고, 없으면 기본 우선순위 값인 `0`이 부여됩니다. `globalDefault: false`로 만든 `high-priority` 같은 클래스는 Pod에서 이름으로 호출할 때만 적용됩니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high-prio-pod
spec:
  priorityClassName: high-priority
  containers:
  - name: nginx
    image: nginx
```

### Pod별 적용된 PriorityClass 확인
```bash
kubectl get pods -o custom-columns="NAME:.metadata.name,PRIORITY:.spec.priorityClassName"
```

### 기존 실행 중/대기 중 Pod의 PriorityClass 변경 절차
`spec.priorityClassName`과 `spec.priority`는 실행 중인 Pod에서 직접 수정할 수 없는 불변 필드입니다. 따라서 기존 Pod를 추출해 수정한 뒤 삭제 후 재생성해야 합니다.

```bash
# 1. 기존 Pod YAML 추출
kubectl get pod critical-app -o yaml > critical-app.yaml
```

```yaml
# 2. critical-app.yaml 수정
spec:
  priorityClassName: high-priority   # 사용할 PriorityClass 이름 추가
  # priority: 0                      # 기존에 자동 기입된 priority 줄은 반드시 삭제
```
* 기존 YAML에 남아 있는 `priority: 0` 줄을 지우지 않으면, API 서버가 `high-priority`의 `value`인 `100000`과 충돌한다고 판단해 생성을 거부합니다. 해당 줄을 지우면 API 서버가 `priorityClassName`을 읽어 새로운 `priority` 숫자를 자동으로 채워 넣습니다.

```bash
# 3. 기존 Pod 삭제 후 새 YAML 적용
kubectl delete pod critical-app
kubectl apply -f critical-app.yaml
```

> 공식 문서: [Kubernetes Docs - Pod Priority and Preemption](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)

---

## 6. 선점 및 퇴출 이후 기존 Pod의 동작
우선순위가 높은 Pod가 노드 자원을 차지하면서 밀려난 기존 Pod는 생성 방식에 따라 이후 동작이 달라집니다.

* **단독 Pod인 경우**: 상위 컨트롤러가 없으므로 한 번 종료되면 다시 생성되지 않습니다.
* **Deployment 또는 ReplicaSet이 관리하는 Pod인 경우**: 기존 Pod가 종료되는 즉시 컨트롤러가 목표 개수를 맞추기 위해 새 Pod를 생성합니다. 다른 노드에 여유 자원이 있으면 그 노드에 배치되고, 클러스터 전체 자원이 부족하면 `Pending` 상태로 대기합니다.
* **`OutOfmemory` 상태가 표시되는 이유**: 높은 우선순위 Pod가 노드의 메모리를 한계치까지 사용하면서 배치되면, 노드 메모리 압박을 감지한 `kubelet`이 우선순위가 낮은 Pod를 메모리 부족 사유로 퇴출하며 `OutOfmemory` 상태가 기록됩니다.
* **기존 Pod를 쫓아내지 않아야 하는 경우**: 중요한 Pod를 띄우되 실행 중인 다른 Pod를 중단시키면 안 된다면 `preemptionPolicy: Never`를 설정해 빈 자리가 생길 때까지 대기하도록 구성합니다.
