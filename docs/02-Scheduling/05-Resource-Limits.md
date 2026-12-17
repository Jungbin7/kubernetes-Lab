# Resource Limits

## 1. Requests와 Limits의 차이
컨테이너가 사용할 CPU와 메모리 자원을 제어하기 위해 `spec.containers[].resources` 아래에 두 가지 기준을 설정합니다.

| 항목 | 역할 |
| :--- | :--- |
| **`requests`** | 스케줄러가 Pod를 배치할 노드를 고를 때 확인하는 **최소 보장 자원**입니다. 노드에 이만큼의 여유 자원이 있어야 스케줄링됩니다. |
| **`limits`** | 컨테이너가 사용할 수 있는 **최대 허용 자원 상한선**입니다. |

---

## 2. 초과 시 동작 차이
* **CPU 초과 시**: 컨테이너를 죽이지 않고 사용 속도를 제한합니다. 이를 CPU Throttling이라고 합니다.
* **Memory 초과 시**: 리눅스 커널이 해당 프로세스를 강제 종료합니다. 컨테이너 상태에 `OOMKilled`가 기록되며 Exit Code는 `137`입니다.

---

## 3. 자원 단위 표기
* **CPU**: `1`은 1 vCPU 코어를 의미하며, `1000m`과 같습니다. 따라서 `500m`은 `0.5` 코어입니다.
* **Memory**: `Mi`는 Mebibyte, `Gi`는 Gibibyte 단위를 사용합니다.

---

## 4. Pod YAML 작성 예시

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rabbit
spec:
  containers:
  - name: cpu-stress
    image: ubuntu
    resources:
      requests:
        cpu: "500m"
        memory: "128Mi"
      limits:
        cpu: "1"
        memory: "256Mi"
```

---

## 5. `OOMKilled` 및 `Last State` 확인 명령어
컨테이너가 메모리 초과 등으로 반복 종료되면 `State`에는 `CrashLoopBackOff`가 표시되고, 실제 종료 원인은 `Containers` 섹션 안의 `Last State`에 기록됩니다.

```bash
# Last State 및 종료 Reason 확인
kubectl describe pod elephant | grep -A 5 -i "Last State"
```

```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
```

> 공식 문서: [Kubernetes Docs - Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

---

## 6. QoS Class
쿠버네티스는 Pod의 `requests`와 `limits` 설정 여부에 따라 **QoS Class**를 자동 부여하며, 노드 메모리가 부족할 때 어떤 Pod를 먼저 종료할지 결정하는 기준으로 사용합니다.

| QoS Class | 부여 조건 | 우선순위 |
| :--- | :--- | :--- |
| **`Guaranteed`** | 모든 컨테이너의 CPU·메모리 `requests`와 `limits`가 모두 설정되고 서로 동일한 경우 | 가장 나중에 종료됩니다. |
| **`Burstable`** | 최소 1개 이상의 컨테이너에 `requests` 또는 `limits`가 설정되었지만 `Guaranteed` 조건은 아닌 경우 | `BestEffort` 다음으로 종료됩니다. |
| **`BestEffort`** | 모든 컨테이너에 `requests`와 `limits`가 전혀 설정되지 않은 경우 | 노드 자원 부족 시 가장 먼저 종료됩니다. |

---

## 7. LimitRange와 ResourceQuota
네임스페이스 단위로 자원을 통제할 때 사용하는 두 가지 오브젝트입니다.

* **`LimitRange`**: 네임스페이스 내 개별 Pod나 컨테이너가 별도 값을 적지 않았을 때 적용할 **기본 `requests`·`limits`**와 **최소·최대 허용 범위**를 지정합니다.
* **`ResourceQuota`**: 특정 네임스페이스 전체가 사용할 수 있는 **총 CPU·메모리 합계 및 최대 오브젝트 개수**를 제한합니다.

> 참고 문서: [Kubernetes Docs - Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/) / [Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
