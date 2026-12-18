# Monitor Cluster Components

## 1. Metrics Server란 무엇인가?
* **Metrics Server**는 각 노드의 `kubelet`으로부터 **Node와 Pod의 실시간 CPU·메모리 사용량**을 수집해 쿠버네티스 Metrics API로 제공하는 클러스터 애드온입니다.
* 기본 쿠버네티스 설치만으로는 `Metrics Server`가 포함되어 있지 않으므로, 별도로 배포해야 `kubectl top` 명령어와 `HPA` 자동 스케일링이 동작합니다.

---

## 2. Metrics Server 배포 및 확인
```bash
# 1. Metrics Server 배포
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Metrics Server Pod 실행 확인
kubectl get pods -n kube-system | grep metrics-server
```

* 사설 인증서를 사용하는 환경에서 `Metrics Server`가 `kubelet` 메트릭을 읽지 못할 때는 `metrics-server` Deployment의 컨테이너 `args`에 `--kubelet-insecure-tls` 옵션을 추가합니다.

---

## 3. Node 및 Pod 자원 사용량 조회 (`kubectl top`)
배포 직후에는 데이터를 수집하는 데 15~30초 정도 걸리며, 수집 전에는 `Metrics API not available` 에러가 출력됩니다. 정상적으로 수집이 시작되면 실제 사용량이 표로 출력됩니다.

```bash
# 1. 노드별 CPU 및 메모리 사용량 조회
kubectl top node
kubectl top node --sort-by=cpu
kubectl top node --sort-by=memory

# 2. Pod별 CPU 및 메모리 사용량 조회
kubectl top pod
kubectl top pod -A
kubectl top pod --sort-by=memory
```

> 공식 문서: [Kubernetes Docs - Resource Metrics Pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
