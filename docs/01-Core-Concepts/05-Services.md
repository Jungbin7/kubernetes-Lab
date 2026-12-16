# Service

## 1. Service란 무엇인가?
* **Pod**는 생성과 삭제가 반복되며, 재생성될 때마다 Pod IP가 바뀝니다.
* **Service**는 유동적인 Pod 그룹 앞에 **고정된 가상 IP와 DNS 이름**을 제공하고, 트래픽을 여러 Pod에 분산해 주는 네트워크 오브젝트입니다.
* `spec.selector`에 지정한 라벨과 일치하는 Pod를 찾아, 해당 Pod들의 IP와 포트를 `Endpoints` 목록으로 자동 관리합니다.

---

## 2. Service 타입별 비교

| 타입 | 접근 범위 | 특징 및 사용 목적 |
| :--- | :--- | :--- |
| **`ClusterIP`** | **클러스터 내부 전용** | 기본값입니다. 클러스터 내부 IP만 할당되며, DB나 내부 백엔드 API처럼 다른 Pod에서만 접근할 때 사용합니다. |
| **`NodePort`** | **클러스터 외부 + 내부** | `ClusterIP`에 더해 모든 노드의 `30000~32767` 포트를 개방해 `<NodeIP>:<nodePort>`로 외부 접근을 허용합니다. |
| **`LoadBalancer`** | **클러스터 외부 공인 IP** | 클라우드 환경에서 외부 로드밸런서를 생성하고 `EXTERNAL-IP`를 할당합니다. |

---

## 3. 3가지 포트 구분

트래픽이 외부에서 컨테이너까지 도달할 때 거치는 3단계 관문입니다.

```text
[외부 클라이언트] ──(nodePort)──▶ [Node] ──(port)──▶ [Service] ──(targetPort)──▶ [Pod 컨테이너]
```

| 포트 | 위치 / 대상 | 설명 |
| :--- | :--- | :--- |
| **`nodePort`** | **Node** (`30000~32767`) | 클러스터 외부에서 `<NodeIP>:<nodePort>`로 접근할 때 사용하는 노드 포트입니다. `NodePort`와 `LoadBalancer` 타입에만 존재합니다. |
| **`port`** | **Service** | 클러스터 내부에서 다른 Pod가 이 Service를 호출할 때 사용하는 포트입니다. |
| **`targetPort`** | **Pod 컨테이너** | Service가 받은 트래픽을 최종적으로 전달할 컨테이너 내부 리스닝 포트입니다. 생략 시 `port`와 동일하게 설정됩니다. |

### 포트를 분리해 두는 이유
* 호출하는 쪽의 포트(`port`)와 실제 컨테이너가 열어둔 포트(`targetPort`)가 달라도 유연하게 매핑할 수 있습니다.
* 예를 들어 기본 `kubernetes` Service는 내부 호출 포트(`port`)로 `443`을 사용하지만, 실제 `kube-apiserver` 컨테이너가 대기하는 포트(`targetPort`)는 `6443`입니다.

### 조회 시 주의사항
* `kubectl get svc`의 `PORT(S)` 열에는 `port` 또는 `port:nodePort`만 표시되며 **`targetPort`는 표시되지 않습니다.**
* `targetPort`와 연결된 Pod IP 목록을 확인하려면 **`kubectl describe svc <서비스명>`** 또는 `-o yaml`을 사용해야 합니다.

---

## 4. Service YAML 구조

### 1) `ClusterIP` 예시
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  type: ClusterIP         # 생략 시 기본값
  selector:
    app: backend          # 연결할 Pod의 라벨
  ports:
  - port: 80              # Service가 받는 포트
    targetPort: 8080      # Pod 컨테이너로 전달할 포트
```

### 2) `NodePort` 예시
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80              # Service 포트
    targetPort: 80        # Pod 컨테이너 포트
    nodePort: 30080       # 외부 노출용 노드 포트 (30000~32767, 생략 시 자동 할당)
```

---

## 5. Service 기본 `kubectl` 명령어

```bash
# 1. Service 목록 조회
kubectl get svc

# 2. Service 상세 정보 확인 (Port, TargetPort, NodePort, Endpoints 확인)
kubectl describe svc <서비스명>

# 3. 명령형으로 Pod 또는 Deployment를 Service로 노출
kubectl expose deployment httpd-frontend --port=80 --target-port=80 --type=NodePort

# 4. 특정 포트 매핑으로 ClusterIP Service 생성
kubectl create service clusterip redis-svc --tcp=6379:6379
```

> 공식 문서: [Kubernetes Docs - Service](https://kubernetes.io/docs/concepts/services-networking/service/)
