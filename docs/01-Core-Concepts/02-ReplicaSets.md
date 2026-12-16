# ReplicaSet (레플리카셋)

## 1. ReplicaSet이란 무엇인가?
* **ReplicaSet**의 목적은 **지정한 개수(`replicas`)의 동일한 Pod가 항상 실행 상태를 유지하도록 보장**하는 것입니다.
* Pod가 장애로 종료되거나 삭제되면 ReplicaSet 컨트롤러가 즉시 새 Pod를 생성해 목표 개수를 복구합니다.
* `Selector`를 통해 자신이 관리할 Pod를 식별하므로, **`spec.selector.matchLabels`와 `spec.template.metadata.labels`가 반드시 일치**해야 합니다.

---

## 2. ReplicaSet YAML 구조 및 `apiVersion` 확인법

```yaml
apiVersion: apps/v1       # ReplicaSet, Deployment, DaemonSet, StatefulSet은 apps/v1 사용
kind: ReplicaSet
metadata:
  name: myapp-replicaset
  labels:
    app: myapp
spec:
  replicas: 3             # 유지할 Pod 개수
  selector:               # 관리 대상 Pod를 찾는 기준
    matchLabels:
      type: front-end
  template:               # 새로 생성할 Pod의 설계도
    metadata:
      labels:
        type: front-end   # selector.matchLabels와 반드시 일치해야 함
    spec:
      containers:
      - name: nginx-container
        image: nginx
```

### `apiVersion` 구분 기준 및 즉시 조회 방법
* **Core 그룹 (`v1`)**: `Pod`, `Service`, `Namespace`, `ConfigMap`, `Secret`, `PersistentVolume`, `PersistentVolumeClaim`
* **Apps 그룹 (`apps/v1`)**: `ReplicaSet`, `Deployment`, `DaemonSet`, `StatefulSet`
* 헷갈릴 때는 클러스터에 직접 조회하면 즉시 확인할 수 있습니다:
  ```bash
  # APIVERSION 열에서 apps/v1 여부 확인
  kubectl api-resources | grep -i replicaset

  # 리소스 설명 상단의 GROUP / VERSION 확인
  kubectl explain replicaset
  ```

---

## 3. `kubectl logs` vs `kubectl describe` 구분
* **`kubectl logs <파드명>`**: 실행 중인 **Pod 내부 컨테이너의 애플리케이션 출력(stdout)**을 확인합니다.
  * ReplicaSet 이름으로 `kubectl logs <rs이름>`을 실행하면 Pod를 찾지 못해 `NotFound` 에러가 발생합니다.
  * 이미지 Pull 실패(`ErrImagePull`, `ImagePullBackOff`)나 스케줄링 실패 단계에서는 컨테이너가 시작되지 않았으므로 로그가 출력되지 않습니다.
* **`kubectl describe pod <파드명>`**: 파드가 뜨지 않는 이유(이미지 오류, 노드 자원 부족 등)를 확인할 때 사용하며, 하단 **`Events:`** 섹션에 정확한 실패 원인이 기록됩니다.

---

## 4. ReplicaSet 템플릿 수정 시 동작과 Pod 일괄 삭제
* **ReplicaSet은 실행 중인 기존 Pod를 자동으로 교체하지 않습니다.**
  * `kubectl edit rs <이름>` 등으로 `spec.template.spec.containers[].image`를 수정하더라도, 이미 `replicas` 개수의 Pod가 존재하면 기존 Pod는 이전 이미지 상태로 유지됩니다.
  * 변경된 템플릿을 반영하려면 **기존 Pod를 삭제해 ReplicaSet이 새 Pod를 다시 생성하도록** 해야 합니다. (자동 롤링 업데이트는 상위 리소스인 `Deployment`가 담당합니다.)

### Pod 여러 개를 한 번에 삭제하는 명령어
```bash
# 1. 라벨 셀렉터(-l)로 특정 ReplicaSet의 Pod만 일괄 삭제
kubectl delete pod -l name=busybox-pod

# 2. 현재 네임스페이스의 모든 Pod 일괄 삭제
kubectl delete pod --all

# 3. YAML 파일 수정 후 ReplicaSet 자체를 강제 재생성 (하위 Pod도 함께 교체됨)
kubectl replace --force -f new-replica-set.yaml
```

> 공식 문서: [Kubernetes Docs - ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
