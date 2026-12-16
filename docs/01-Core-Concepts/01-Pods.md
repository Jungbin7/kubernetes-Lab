# Pod (파드)

## 1. Pod란 무엇인가?
* **Pod**는 쿠버네티스에서 생성하고 관리할 수 있는 **배포 가능한 가장 작은 컴퓨팅 단위**입니다.
* 도커 컨테이너를 직접 하나씩 실행하는 대신, 쿠버네티스는 하나 이상의 컨테이너를 감싸는 **Pod**라는 단위로 실행합니다.
* 하나의 Pod 안에 있는 컨테이너들은 다음 자원을 공유합니다:
  * **네트워크**: 고유한 Pod IP 1개를 공유하며, 같은 Pod 안의 컨테이너끼리는 `localhost`로 통신합니다.
  * **스토리지**: Pod에 연결된 볼륨(Volume)을 컨테이너들이 함께 마운트해 공유할 수 있습니다.
* 일반적으로 **1 Pod = 1 메인 애플리케이션 컨테이너**로 구성하며, 로그 수집기 같은 보조 컨테이너가 필요할 때만 사이드카(Sidecar) 형태로 함께 묶습니다.

---

## 2. Pod YAML 기본 구조 (`apiVersion`, `kind`, `metadata`, `spec`)
쿠버네티스의 모든 리소스 매니페스트는 최상위 4개 필드로 구성됩니다.

```yaml
apiVersion: v1            # Pod는 Core API 그룹에 속하므로 v1 사용
kind: Pod                 # 생성할 리소스 종류
metadata:                 # 리소스 식별 정보 (이름, 라벨, 네임스페이스)
  name: nginx-pod
  labels:
    app: nginx
    env: dev
spec:                     # Pod가 실제로 가져야 할 상태(컨테이너 정의)
  containers:
  - name: nginx-container # 컨테이너 이름
    image: nginx:1.25     # 사용할 컨테이너 이미지
    ports:
    - containerPort: 80   # 컨테이너 내부 리스닝 포트(정보성 선언)
```

### 핵심 필드 설명
| 필드 | 설명 |
| :--- | :--- |
| `apiVersion` | 리소스가 속한 API 버전 (`Pod`는 `v1`) |
| `kind` | 리소스 유형 (`Pod`) |
| `metadata.name` | 같은 네임스페이스 안에서 Pod를 구분하는 고유 이름 |
| `metadata.labels` | 리소스를 분류하고 선택(`Selector`)하기 위한 `key: value` 쌍 |
| `spec.containers` | Pod 내부에서 실행할 컨테이너 목록 (`-` 리스트 형태) |
| `spec.containers[].image` | 컨테이너 이미지 이름 및 태그 (태그 생략 시 `:latest`) |

> 팁: `kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml` 명령으로 기본 템플릿을 빠르게 생성할 수 있습니다.

---

## 3. Pod 생명주기 및 주요 상태 (`STATUS`)
`kubectl get pods` 조회 시 확인하는 대표 상태입니다.

| 상태 | 의미 |
| :--- | :--- |
| `Pending` | Pod가 생성 요청은 되었으나 노드에 아직 배치되지 않았거나, 이미지를 내려받는 중 |
| `ContainerCreating` | 노드에 배치되어 컨테이너 이미지를 Pull하고 볼륨을 마운트하는 중 |
| `Running` | Pod가 노드에 바인딩되었고, 내부 컨테이너 중 하나 이상이 정상 실행 중 |
| `Succeeded` / `Completed` | Pod 내 컨테이너가 작업을 마치고 정상 종료(Exit Code 0)됨 (Phase는 `Succeeded`, `get pods` 출력에서는 `Completed`로 표시) |
| `Failed` | Pod 내 컨테이너가 비정상 종료(Exit Code != 0)됨 |
| `ErrImagePull` / `ImagePullBackOff` | 이미지 이름/태그 오타, 레지스트리 인증 실패 등으로 이미지를 받지 못함 |
| `CrashLoopBackOff` | 컨테이너가 실행 직후 계속 죽어서 쿠버네티스가 재시작 간격을 늘리며 반복 시도 중 |

---

## 4. Pod 기본 `kubectl` 명령어

```bash
# 1. 명령형으로 Pod 바로 생성
kubectl run nginx --image=nginx

# 2. 생성하지 않고 YAML 파일만 추출 (--dry-run=client -o yaml)
kubectl run redis --image=redis --dry-run=client -o yaml > redis.yaml

# 3. YAML 파일로 Pod 생성/적용
kubectl apply -f redis.yaml

# 4. Pod 목록 조회 (-o wide: 노드 위치 및 Pod IP 함께 표시)
kubectl get pods
kubectl get pods -o wide

# 5. Pod 상세 정보 및 실패 원인(Events) 확인
kubectl describe pod <파드명>

# 6. Pod 내부 컨테이너 로그 조회
kubectl logs <파드명>

# 7. 실행 중인 Pod 삭제
kubectl delete pod <파드명>
```

---

## 5. Pod 불변성(Immutability) 규칙 및 수정 방법
실행 중인 `Pod`는 안정성을 위해 대부분의 `spec` 필드가 수정 불가능(Immutable)하도록 제한되어 있습니다.

### 1) 수정 불가능 항목 vs 수정 가능 예외 항목
* **수정 불가능 항목** (`kubectl edit` / `kubectl apply` 시 `Forbidden: pod updates may not change fields other than ...` 에러 발생):
  * `metadata.name`, `metadata.namespace`
  * 컨테이너 추가 및 삭제, `spec.containers[*].name`
  * `spec.containers[*].command`, `spec.containers[*].args`
  * `ports`, `env`, `volumeMounts` 등
* **수정 가능 예외 항목** (실행 중에도 변경 가능):
  1. `spec.containers[*].image`: 컨테이너 이미지 및 태그
  2. `spec.initContainers[*].image`: Init 컨테이너 이미지
  3. `spec.activeDeadlineSeconds`: 파드 최대 실행 제한 시간(초)
  4. `spec.tolerations`, `metadata.labels`, `metadata.annotations`

### 2) 이미지만 변경하는 3가지 방법 (예외 허용 필드)
1. **`kubectl set image` (명령형)**:
   ```bash
   kubectl set image <리소스종류> <리소스이름> <컨테이너이름>=<새이미지>
   # 예시: 파드 이름이 redis, 컨테이너 이름이 redis, 새 이미지가 redis인 경우
   kubectl set image pod redis redis=redis
   ```
2. **`kubectl edit` (실시간 편집)**:
   ```bash
   kubectl edit pod <파드명>
   ```
3. **`kubectl apply -f` (YAML 수정 후 재적용)**:
   * 기존 YAML에서 `image:` 필드만 바꾼 경우 `kubectl apply -f <파일.yaml>`로 바로 반영됩니다.

### 3) 불변 필드 변경 또는 강제 재생성 절차
포트, 환경변수, 컨테이너 이름 등 **수정 불가능한 필드를 바꾸거나 Pod를 새로 띄워야 할 때**는 삭제 후 재생성합니다.

```bash
# 방법 A: 삭제 후 재생성을 한 번에 수행 (--force)
# 주의: -f <파일> 지정 시 리소스 종류(pods 등)를 함께 적지 않음
kubectl replace --force -f pod.yaml

# 방법 B: 수동 삭제 후 재적용
kubectl delete pod <파드명>
kubectl apply -f pod.yaml
```

> 공식 문서: [Kubernetes Docs - Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
