# Namespace (네임스페이스)

## 1. Namespace란 무엇인가?
* **Namespace**는 하나의 쿠버네티스 클러스터 안에서 리소스들을 **논리적으로 격리·분류하는 가상 공간**입니다.
* 환경별(`dev`, `staging`, `prod`) 또는 팀/서비스별로 리소스 이름 충돌을 방지하고, 리소스 할당량(ResourceQuota)이나 접근 권한(RBAC)을 분리할 때 사용합니다.
* **네임스페이스에 속하는 리소스 vs 클러스터 전체(Cluster-scoped) 리소스**:
  * **네임스페이스 소속**: `Pod`, `ReplicaSet`, `Deployment`, `Service`, `ConfigMap`, `Secret` 등
  * **클러스터 전역**: `Node`, `PersistentVolume`, `Namespace`, `ClusterRole`, `StorageClass` 등 (`kubectl api-resources --namespaced=false`로 확인 가능)

---

## 2. 기본 제공 Namespace
클러스터 생성 시 기본적으로 4개의 네임스페이스가 존재합니다.

| 이름 | 용도 |
| :--- | :--- |
| `default` | `-n` 옵션을 지정하지 않았을 때 기본으로 사용되는 공간 |
| `kube-system` | 쿠버네티스 핵심 시스템 컴포넌트(`apiserver`, `etcd`, `coredns`, `kube-proxy` 등)가 위치 |
| `kube-public` | 인증 여부와 무관하게 클러스터 내 모든 사용자가 읽을 수 있는 공개 정보용 공간 |
| `kube-node-lease` | 각 노드의 상태(Heartbeat)를 가볍게 확인하기 위한 `Lease` 오브젝트가 위치 |

---

## 3. Namespace 기반 Service DNS 및 FQDN 규칙
쿠버네티스 내부 DNS(CoreDNS)는 모든 `Service`에 자동으로 도메인 이름을 부여합니다.

### FQDN(전체 도메인 이름) 형식
```text
<서비스이름>.<네임스페이스>.svc.cluster.local
```
* 예시: `dev` 네임스페이스에 있는 `redis-db-service`의 FQDN
  * **`redis-db-service.dev.svc.cluster.local`**
  * (`pod`가 아니라 Service이므로 중간에 `svc`가 들어갑니다.)

### 호출 위치에 따른 주소 사용 범위
| 호출하는 Pod 위치 | 사용할 수 있는 주소 |
| :--- | :--- |
| **같은 네임스페이스** (`dev` → `dev`) | `redis-db-service` (짧은 이름만 사용 가능) |
| **다른 네임스페이스** (예: `default` → `dev`) | `redis-db-service.dev` 또는 전체 FQDN `redis-db-service.dev.svc.cluster.local` |

---

## 4. Namespace 기본 `kubectl` 명령어

```bash
# 1. 네임스페이스 목록 조회
kubectl get namespaces   # 줄임: kubectl get ns

# 2. 네임스페이스 생성
kubectl create namespace dev

# 3. 특정 네임스페이스 리소스 조회 (-n) / 전체 네임스페이스 조회 (-A)
kubectl get pods -n dev
kubectl get pods -A      # --all-namespaces와 동일

# 4. 현재 컨텍스트의 기본 네임스페이스 변경 (매번 -n 생략 가능)
kubectl config set-context --current --namespace=dev

# 5. 특정 네임스페이스에 리소스 생성
kubectl run nginx --image=nginx -n dev
```

> 공식 문서: [Kubernetes Docs - Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
> 참고 문서: [Kubernetes Docs - DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
