# Labels and Selectors

## 1. Label과 Selector의 관계
* **Label**: Pod, Service, Deployment 등 쿠버네티스 오브젝트에 붙이는 `key: value` 형태의 **식별 꼬리표**입니다.
* **Selector**: 특정 Label을 가진 오브젝트만 **골라내는 검색 조건**입니다.
* 쿠버네티스에서는 리소스 이름으로 연결하지 않고, 항상 **Label과 Selector의 매칭**으로 리소스 간 관계를 맺습니다.
  * `Service`는 `spec.selector`로 트래픽을 보낼 Pod를 찾습니다.
  * `ReplicaSet`과 `Deployment`는 `spec.selector.matchLabels`로 자신이 관리할 Pod를 찾습니다.

---

## 2. CLI에서 Selector로 조회하기
`kubectl get` 명령어에서 `-l`과 `--selector`는 완전히 동일한 옵션입니다.

```bash
# 1. 단일 조건 조회
kubectl get pods -l env=dev
kubectl get pods --selector env=dev

# 2. 복수 조건(AND) 조회: 쉼표로 연결
kubectl get pods -l env=prod,bu=finance,tier=frontend

# 3. 모든 리소스 종류에서 특정 라벨 조회
kubectl get all -l env=prod

# 4. 각 리소스에 붙은 라벨 목록 함께 출력
kubectl get pods --show-labels
```

---

## 3. `selector`와 `template.metadata.labels` 일치 규칙
`ReplicaSet`이나 `Deployment`를 생성할 때 `spec.selector.matchLabels`에 적은 라벨은 반드시 `spec.template.metadata.labels`에 포함되어 있어야 합니다.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-1
spec:
  replicas: 2
  selector:
    matchLabels:
      tier: frontend      # 관리할 Pod 검색 조건
  template:
    metadata:
      labels:
        tier: frontend    # 생성될 Pod에 붙는 라벨 (selector와 일치 필수)
    spec:
      containers:
      - name: nginx
        image: nginx
```

* 두 값이 다르면 `selector does not match template labels` 에러가 발생하며 생성이 거부됩니다.
* `selector`와 `template.metadata.labels`의 값이 서로 일치하기만 하면 쿠버네티스는 생성을 허용합니다. 단, 기존 `Service` 등 다른 리소스와 연결해야 하는 경우에는 해당 리소스의 라벨 기준에 맞춰 통일해야 합니다.
* `template.metadata.labels`에는 `selector`에 없는 추가 라벨을 더 붙이는 것은 허용되지만, `selector`에 적힌 라벨이 `template`에서 빠지는 것은 허용되지 않습니다.

> 공식 문서: [Kubernetes Docs - Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
