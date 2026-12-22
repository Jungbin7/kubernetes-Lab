# Manual Scaling

## 1. 수동 스케일링이란?
* 트래픽 변화에 따라 `Deployment`나 `ReplicaSet`이 유지하는 Pod 개수인 `replicas`를 사용자가 직접 늘리거나 줄이는 작업입니다.
* 목표 개수를 바꾸면 컨트롤러가 즉시 Pod를 추가 생성하거나 여유 Pod를 종료해 상태를 맞춥니다.

---

## 2. `kubectl scale` 명령어

```bash
# 1. Deployment의 Pod 개수 변경
kubectl scale deployment flask-web-app --replicas=3

# 2. ReplicaSet의 Pod 개수 변경
kubectl scale replicaset myapp-rs --replicas=5

# 3. 현재 개수가 일치할 때만 안전하게 변경 (--current-replicas 조건)
kubectl scale deployment flask-web-app --current-replicas=3 --replicas=5
```

* 명령어를 실행하지 않고 `kubectl edit deployment <이름>`으로 `spec.replicas` 값을 직접 수정해도 동일하게 동작합니다.

---

## 3. 클러스터 자원이 부족할 때 스케일링 동작
`kubectl scale`로 `replicas`를 늘렸지만 클러스터 노드의 CPU·메모리가 부족해 모든 새 Pod를 수용할 수 없을 때 쿠버네티스는 다음과 같이 동작합니다.

* **목표 개수를 자동으로 줄이지 않습니다.**
* 요청한 `replicas` 수만큼 **새 Pod 오브젝트는 모두 생성**됩니다.
* 노드에 배치 가능한 Pod만 `Running` 상태가 되고, **자원이 부족해 어느 노드에도 들어갈 수 없는 나머지 Pod들은 자원이 확보될 때까지 `Pending` 상태로 대기**합니다.

> 공식 문서: [Kubernetes Docs - Scaling a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#scaling-a-deployment)
