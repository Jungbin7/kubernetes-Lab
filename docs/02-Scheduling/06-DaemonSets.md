# DaemonSet

## 1. DaemonSet이란 무엇인가?
* **DaemonSet**은 클러스터의 **모든 노드(또는 조건에 맞는 특정 노드들)마다 동일한 Pod를 정확히 1개씩** 자동으로 실행해 주는 워크로드 오브젝트입니다.
* 새로운 노드가 클러스터에 추가되면 해당 노드에도 Pod가 자동으로 생성되고, 노드가 클러스터에서 제거되면 그 Pod도 함께 정리됩니다.
* `replicas` 개수를 직접 지정하지 않으며, 노드 수에 따라 Pod 개수가 자동으로 결정됩니다.

---

## 2. DaemonSet의 주요 사용 사례
모든 노드에 반드시 상주해야 하는 에이전트나 시스템 컴포넌트를 배포할 때 사용합니다.

* **네트워킹 (클러스터 필수 구성 요소)**:
  * `kube-proxy`: 각 노드에서 Service 트래픽 전달 규칙 관리
  * CNI 플러그인 (`kube-flannel-ds`, `calico-node` 등): 노드 간 Pod 네트워크 연결
* **모니터링 및 로그 수집**:
  * 로그 수집기: `Fluentd`, `Filebeat`, `Promtail`
  * 노드 메트릭 수집기: `node-exporter`

> 참고: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`는 모든 노드가 아니라 컨트롤 플레인 노드에만 실행되므로 DaemonSet이 아닌 Static Pod로 관리됩니다.

---

## 3. DaemonSet YAML 구조

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: elasticsearch
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: fluentd
        image: quay.io/fluentd_elasticsearch/fluentd:v5.0.1
```

---

## 4. DaemonSet 생성 및 조회 명령어
`kubectl create`에는 `daemonset` 전용 명령형 서브커맨드가 없습니다. 따라서 `Deployment` 템플릿을 먼저 추출한 뒤 `kind`와 `replicas`만 수정해 생성합니다.

```bash
# 1. Deployment로 기본 YAML 추출
kubectl create deployment elasticsearch -n kube-system \
  --image=quay.io/fluentd_elasticsearch/fluentd:v5.0.1 \
  --dry-run=client -o yaml > ds.yaml

# 2. ds.yaml 수정 사항
#    - kind: Deployment  ->  kind: DaemonSet
#    - spec.replicas 줄 삭제
#    - spec.strategy 줄이 있다면 삭제

# 3. 적용 및 확인
kubectl apply -f ds.yaml
kubectl get ds -A
kubectl describe ds -n kube-system elasticsearch
```

> 공식 문서: [Kubernetes Docs - DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
