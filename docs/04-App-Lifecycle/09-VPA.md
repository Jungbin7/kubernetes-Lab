# VPA (Vertical Pod Autoscaler)

## 1. VPA란 무엇인가?
* **HPA**가 Pod의 **개수(`replicas`)**를 늘리거나 줄이는 수평 확장이라면, **VPA**는 Pod 개수는 유지한 채 **각 Pod 컨테이너가 할당받는 CPU·메모리 크기(`requests`)**를 자동으로 조절하는 수직 확장 도구입니다.
* VPA는 쿠버네티스 기본 내장 기능이 아니므로 별도의 CRD, RBAC, 컨트롤러를 클러스터에 설치해야 사용할 수 있습니다.

---

## 2. VPA 3대 컴포넌트 및 동작 흐름
VPA를 설치하면 `kube-system` 네임스페이스에 아래 **3개의 Deployment**가 배포되어 함께 동작합니다.

| 컴포넌트 | 역할 |
| :--- | :--- |
| **`vpa-recommender`** | Pod의 현재 및 과거 CPU·메모리 사용량을 분석해 최적의 `requests` 추천값을 계산합니다. |
| **`vpa-updater`** | 실행 중인 Pod의 `requests`가 추천값과 다르면, 새 설정을 적용하기 위해 기존 Pod를 종료(Evict)시켜 재생성을 유도합니다. |
| **`vpa-admission-controller`** | Pod가 새로 생성되거나 `updater`에 의해 재생성될 때, 생성 요청을 가로채 `recommender`가 계산한 추천 `requests` 값을 자동으로 주입합니다. |

### 동작 순서 요약
1. `vpa-recommender`가 사용량을 측정해 적정 `requests` 값을 계산합니다.
2. 실행 중인 Pod는 `requests`를 바로 수정할 수 없으므로 `vpa-updater`가 기존 Pod를 종료합니다.
3. Deployment 또는 ReplicaSet이 새 Pod를 생성할 때 `vpa-admission-controller`가 새 `requests` 값을 끼워 넣어 실행합니다.

---

## 3. VPA 설치 구성 요소 및 확인 명령어
VPA 설치 과정은 크게 **API 정의 등록 → 권한 부여 → 컨트롤러 배포** 3단계로 이루어집니다.

1. **CRD 설치 (`vpa-crds.yml`)**: 쿠버네티스가 `VerticalPodAutoscaler` 리소스를 인식하도록 API 정의를 등록합니다.
   * 등록되는 CRD 2개: `verticalpodautoscalers.autoscaling.k8s.io`, `verticalpodautoscalercheckpoints.autoscaling.k8s.io`
2. **RBAC 설치 (`vpa-rbac.yml`)**: VPA가 Pod를 조회·종료·수정할 수 있도록 ServiceAccount와 ClusterRole 권한을 부여합니다.
3. **컨트롤러 배포 (`./hack/vpa-up.sh`)**: CRD·RBAC 적용과 Admission Controller용 TLS 인증서 생성을 포함해 3개 VPA Deployment를 `kube-system`에 배포합니다.

```bash
# VPA CRD 확인
kubectl get crds | grep vertical

# VPA Deployment 및 Pod 3개 실행 확인
kubectl get deploy,pods -n kube-system | grep vpa

# VPA 상세 상태 및 추천값 확인
kubectl describe vpa flask-app
```

---

## 4. `vpa-updater`의 `"Too few replicas"` 안전장치
`vpa-updater` 로그(`kubectl logs -n kube-system <vpa-updater-pod>`)에서 다음과 같은 메시지가 나타날 수 있습니다.

```text
"Too few replicas" kind="ReplicaSet" object="default/flask-app-..." livePods=1 requiredPods=2 globalMinReplicas=2
```

* **발생 원인**: `vpa-updater`는 `requests`를 반영하기 위해 기존 Pod를 종료해야 합니다. 하지만 Pod가 1개뿐인 워크로드에서 그 Pod를 종료하면 서비스가 완전히 중단되므로, VPA는 기본적으로 **실행 중인 Pod가 최소 2개(`--min-replicas=2`) 이상일 때만** Pod를 퇴출하도록 보호 장치를 둡니다.
* **해결 방법**: 대상 Deployment의 `replicas`를 2 이상으로 늘리면 1개가 트래픽을 처리하는 동안 다른 1개를 순차적으로 교체할 수 있습니다.
  ```bash
  kubectl scale deployment flask-app --replicas=2
  ```
* `kubectl describe vpa`의 추천값 항목이 비어 있다면 클러스터에 `metrics-server`가 설치되어 있는지 함께 확인합니다.

> 공식 문서: [Kubernetes Autoscaler - Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler)

---

## 5. VPA `updatePolicy.updateMode` 4가지 모드
VPA가 계산한 추천값을 Pod에 **어떻게 반영할지** 결정하는 옵션입니다.

| `updateMode` | 동작 방식 |
| :--- | :--- |
| **`Off`** | Pod를 종료하거나 `requests`를 자동으로 바꾸지 않고, **추천값만 계산해 `Status`에 기록**합니다. 안전하게 적정 용량을 먼저 관찰할 때 사용합니다. |
| **`Initial`** | 실행 중인 기존 Pod는 건드리지 않고, **새로 생성되는 Pod에만** 추천값을 적용합니다. |
| **`Recreate`** | 실행 중인 Pod의 `requests`가 추천값과 다르면 기존 Pod를 종료(Evict)해 새 추천값으로 다시 생성합니다. |
| **`Auto`** | `Recreate`와 동일하게 Pod를 교체해 적용하며, 향후 무중단 리소스 조정 기능이 추가되면 이를 자동으로 사용합니다. |

---

## 6. VPA 리소스 정책 YAML 구조 (`containerPolicies`)
특정 리소스만 관리하거나 추천값의 최소·최대 범위를 제한할 수 있습니다.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: flask-app
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: flask-app-4
  updatePolicy:
    updateMode: "Off"
  resourcePolicy:
    containerPolicies:
    - containerName: "*"          # Pod 내 모든 컨테이너에 적용
      controlledResources: ["cpu"] # 메모리는 제외하고 CPU만 관찰 및 계산
      minAllowed:
        cpu: 100m                 # 추천값 최소 하한선
      maxAllowed:
        cpu: 1000m                # 추천값 최대 상한선
```

---

## 7. `kubectl describe vpa` 출력 결과 해석
`kubectl describe vpa <이름>` 결과는 **내가 설정한 규칙인 `Spec`**과 **VPA가 계산해 돌려준 결과인 `Status`** 두 부분으로 나누어 읽습니다.

### 1) `Spec` (설정한 규칙)
* **`Target Ref`**: 이 VPA가 감시할 대상 워크로드입니다.
* **`Update Policy → Update Mode`**: `Off`, `Auto` 등 추천값 반영 방식입니다.
* **`Resource Policy → Container Policies`**:
  * `Container Name: *`: 모든 컨테이너에 적용합니다.
  * `Controlled Resources: cpu`: CPU만 관리하고 메모리는 제외합니다.
  * `Min Allowed` / `Max Allowed`: 계산 결과가 이 범위를 벗어나더라도 지정한 최소·최대 사이로만 `Target`을 제한합니다.

### 2) `Status` (VPA가 계산한 추천 결과)
* **`Conditions → Type: RecommendationProvided / Status: True`**: `metrics-server`로부터 메트릭을 정상 수집해 추천값 계산을 완료했다는 의미입니다.
* **`Recommendation → Container Recommendations` 4가지 지표**:
  | 지표 | 의미 |
  | :--- | :--- |
  | **`Lower Bound`** | 최소 이 정도는 할당해야 안정적이라는 하한선입니다. |
  | **`Target`** | VPA가 판단한 **가장 이상적인 `requests` 추천값**입니다. `minAllowed`와 `maxAllowed` 범위 안으로 보정된 값입니다. |
  | **`Uncapped Target`** | `minAllowed`와 `maxAllowed` 제한을 적용하기 전, 순수 사용량만으로 계산한 원래 추천값입니다. 계산값이 허용 범위 안에 있으면 `Target`과 동일하게 표시됩니다. |
  | **`Upper Bound`** | 여유 있게 준다면 최대 이 정도까지 고려할 수 있다는 상한선입니다. |

---

## 8. 부하에 따른 VPA 추천값 변화 관찰 절차
1. **기본 사용량 확인**: `kubectl top pod`로 부하가 없을 때의 현재 CPU·메모리 사용량을 확인합니다.
2. **부하 발생 유지**: `./load.sh` 같은 부하 스크립트를 실행한 상태에서 스크립트를 종료하지 않고 그대로 유지합니다. 포그라운드로 실행 중이라면 새 터미널 탭을 열어 다음 작업을 진행합니다.
3. **추천값 변화 확인**: 30초~1분 정도 지난 뒤 새 터미널에서 `kubectl describe vpa <이름>`을 실행해 `Target` CPU 값이 부하에 맞춰 올라간 것을 확인합니다.
4. **파일 기록 예시**: 확인한 `Target` 값을 특정 파일에 저장해야 할 때, 기존에 같은 이름의 디렉터리가 있다면 먼저 삭제한 뒤 기록합니다.
   ```bash
   sudo rm -rf /root/target
   echo "350m" > /root/target
   cat /root/target
   ```
