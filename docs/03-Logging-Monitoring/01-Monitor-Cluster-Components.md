# Monitor Cluster Components

## 1. 클러스터 모니터링 아키텍처
쿠버네티스에서 CPU와 메모리 같은 자원 사용량을 조회하려면 **Metrics Server**가 필요합니다.

```text
[각 노드의 kubelet / cAdvisor] ──(메트릭 수집)──▶ [Metrics Server] ──▶ [Metrics API] ──▶ [kubectl top / HPA]
```

* **kubelet / cAdvisor**: 각 노드에 실행 중인 컨테이너와 노드 자체의 실시간 CPU·메모리 사용량을 측정합니다.
* **Metrics Server**: 각 노드의 `kubelet`에서 메트릭을 모아 메모리에 저장하고 쿠버네티스 Metrics API로 노출하는 애드온입니다.
* **주의**: Metrics Server는 **현재 시점의 실시간 메트릭**만 메모리에 보관합니다. 과거 시계열 이력이나 장기 보관이 필요할 때는 Prometheus 같은 별도 모니터링 도구를 사용합니다.

---

## 2. Metrics Server 배포 및 인증서 설정

```bash
# 1. 최신 Metrics Server 매니페스트 배포
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Deployment 및 Pod 정상 실행 확인
kubectl get deploy,pods -n kube-system | grep metrics-server

# 3. Metrics API 등록 상태 확인
kubectl get apiservice v1beta1.metrics.k8s.io
```

### 사설 인증서 환경에서 `Metrics Server`가 실패할 때
* `kubelet`이 자체 서명 인증서를 사용하는 환경에서는 Metrics Server가 TLS 검증에 실패해 Pod가 `Ready`가 되지 않을 수 있습니다.
* 이 경우 `kube-system` 네임스페이스의 `metrics-server` Deployment를 수정해 컨테이너 `args`에 다음 옵션을 추가합니다.
  ```yaml
  args:
  - --cert-dir=/tmp
  - --secure-port=10250
  - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
  - --kubelet-use-node-status-port
  - --metric-resolution=15s
  - --kubelet-insecure-tls    # kubelet TLS 인증서 검증 생략
  ```

---

## 3. Node 및 Pod 자원 사용량 조회
Metrics Server 배포 직후에는 데이터를 수집하는 데 15~30초 정도 걸립니다. 수집 전에는 `error: Metrics API not available` 메시지가 출력되며, 수집이 시작되면 실제 사용량이 표시됩니다.

```bash
# 1. 노드별 CPU 및 메모리 사용량 조회
kubectl top node
kubectl top node --sort-by=cpu
kubectl top node --sort-by=memory

# 2. Pod별 CPU 및 메모리 사용량 조회
kubectl top pod
kubectl top pod -A
kubectl top pod --sort-by=cpu
kubectl top pod --sort-by=memory

# 3. 멀티 컨테이너 Pod에서 컨테이너별 사용량 분리 조회
kubectl top pod --containers
```

### 출력 컬럼 의미
* **`CPU(cores)`**: 현재 사용 중인 CPU 양입니다. `1000m`이 1 vCPU 코어에 해당합니다.
* **`CPU(%)`**: 노드의 전체 할당 가능 CPU 대비 사용 비율입니다.
* **`MEMORY(bytes)`**: 현재 사용 중인 메모리 크기입니다.
* **`MEMORY(%)`**: 노드의 전체 할당 가능 메모리 대비 사용 비율입니다.

> 공식 문서: [Kubernetes Docs - Resource Metrics Pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
