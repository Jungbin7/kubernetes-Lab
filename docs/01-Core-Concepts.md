# 01. Core Concepts

## 랩 진행 체크리스트
- [ ] Practice Test: PODs
- [ ] Practice Test: ReplicaSets
- [ ] Practice Tests: Deployments
- [ ] Practice Test: Namespaces
- [ ] Practice Test: Services
- [ ] Practice Test: Imperative Commands

---

## 핵심 개념 및 복습 노트

## Part 1. YAML 기초와 매니페스트 구조

### 1.1 Pod YAML 기본 구조 및 베이스 템플릿

`kubectl run <이름> --image=<이미지> --dry-run=client -o yaml` 명령으로 추출한 기본 YAML에서 불필요한 자동 완성 필드를 정리하여 배포용 템플릿을 구성합니다.

#### 1) 자동 생성 원본
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: mc-pod-1
  name: mc-pod-1
  namespace: mc-namespace
spec:
  containers:
  - image: nginx:1-alpine
    name: mc-pod-1
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```

#### 2) 필드별 역할 및 유지/삭제 기준
| 필드 | 역할 | 유지 여부 | 기준 |
| :--- | :--- | :--- | :--- |
| `apiVersion: v1` | 리소스 API 버전 | 유지 (필수) | Pod, Service 등 코어 리소스는 `v1`에 속합니다. |
| `kind: Pod` | 리소스 종류 | 유지 (필수) | 생성할 리소스 종류를 선언합니다. |
| `metadata.name` | 파드 고유 이름 | 유지 (필수) | 클러스터 내 식별자입니다. |
| `metadata.namespace` | 소속 네임스페이스 | 조건부 유지 | default 외 네임스페이스 지정 시 필요합니다. |
| `metadata.labels` | 라벨 목록 | 삭제 가능 | 요구조건에 별도 라벨 지정이 없으면 제거합니다. |
| `spec.containers` | 컨테이너 목록 | 유지 (필수) | 실행할 컨테이너 목록입니다. 하이픈(`-`)으로 나열합니다. |
| `spec.resources: {}` | 자원 할당/제한 | 삭제 가능 | 빈 맵(`{}`)이므로 요구조건이 없으면 제거합니다. |
| `spec.dnsPolicy` | DNS 조회 정책 | 삭제 가능 | 생략 시 `ClusterFirst`가 자동 적용됩니다. |
| `spec.restartPolicy` | 재시작 정책 | 삭제 가능 | 생략 시 `Always`가 기본 적용됩니다. |
| `status: {}` | 상태 보고 필드 | 삭제 (필수) | 쿠버네티스 엔진이 기록하는 런타임 상태 필드입니다. |

#### 3) 정리된 최소 베이스 매니페스트
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mc-pod
  namespace: mc-namespace
spec:
  containers:
  - image: nginx:1-alpine
    name: mc-pod-1
```

---

### 1.2 YAML 문법 규칙: 하이픈(`-`)과 들여쓰기

#### 1) 하이픈(-)을 붙이는 경우 (배열/List)
동일한 종류의 항목을 여러 개 나열할 수 있는 필드는 `-`로 시작합니다.
* `spec.containers`: 파드 안에 여러 컨테이너를 나열할 수 있으므로 각 컨테이너마다 `-` 사용
* `env`: 한 컨테이너에 여러 환경변수를 넣을 수 있으므로 각 항목마다 `-` 사용
* `volumeMounts`: 여러 마운트 경로를 지정할 수 있으므로 각 항목마다 `-` 사용
* `spec.volumes`: 여러 볼륨을 정의할 수 있으므로 각 항목마다 `-` 사용

#### 2) 하이픈(-)을 붙이지 않는 경우 (단일 속성/Map)
목록의 제목 역할을 하거나, 키-값 쌍인 필드는 `-` 없이 들여쓰기만 적용합니다.
* `spec:`, `containers:`, `env:`, `volumeMounts:`, `volumes:` (블록 선언 헤더)
* `valueFrom:`, `fieldRef:`, `fieldPath:` (환경변수 내부 세부 참조 경로)

#### 3) 컨테이너 내부 필드 세로 정렬
컨테이너 블록 내부 속성(`image`, `name`, `env`, `command`, `args`, `volumeMounts`)은 같은 열에 위치해야 합니다.
```yaml
spec:
  containers:
  - image: nginx:1-alpine
    name: mc-pod-1
    env:                       # image, name과 동일한 세로 라인
      - name: NODE_NAME        # 리스트 시작: 들여쓰기 후 하이픈
        valueFrom:             # name과 동일 세로 라인 (하이픈 없음)
          fieldRef:
            fieldPath: spec.nodeName
```

---

### 1.3 리소스별 `apiVersion` 및 `kind` 레퍼런스

| 기능 그룹 | apiVersion | kind | 설명 |
| :--- | :--- | :--- | :--- |
| **Workloads** | `apps/v1` | `ReplicaSet` | 파드 복제본 개수 보장 |
| | `apps/v1` | `Deployment` | 무중단 롤링 업데이트 제공 |
| | `apps/v1` | `DaemonSet` | 모든 노드에 파드 1개씩 배포 |
| | `apps/v1` | `StatefulSet` | 상태가 유지되는 앱 배포 |
| **Core** | `v1` | `Pod` | 컨테이너 실행 최소 단위 |
| | `v1` | `Service` | 파드 앞단의 고정 대표 IP/DNS |
| | `v1` | `Namespace` | 작업 공간 격리 |
| | `v1` | `ConfigMap` | 설정 데이터 주입 |
| | `v1` | `Secret` | 암호화 대상 민감 데이터 주입 |
| | `v1` | `PersistentVolume` | 영구 저장소 정의 |
| | `v1` | `PersistentVolumeClaim` | 저장소 할당 요청 |
| | `v1` | `ServiceAccount` | 파드 실행 프로세스 인증 계정 |
| **Batch** | `batch/v1` | `Job` | 1회성 작업 실행 후 정상 종료 |
| | `batch/v1` | `CronJob` | 주기적 반복 작업 실행 |
| **Networking** | `networking.k8s.io/v1` | `Ingress` | L7 라우팅 및 SSL 종단 |
| | `networking.k8s.io/v1` | `NetworkPolicy` | 파드 간 통신 방화벽 규칙 |
| **Storage** | `storage.k8s.io/v1` | `StorageClass` | 볼륨 동적 프로비저닝 템플릿 |
| **RBAC** | `rbac.authorization.k8s.io/v1` | `Role` | 네임스페이스 단위 권한 정의 |
| | `rbac.authorization.k8s.io/v1` | `RoleBinding` | Role과 대상(User/SA) 바인딩 |
| | `rbac.authorization.k8s.io/v1` | `ClusterRole` | 클러스터 전역 권한 정의 |
| | `rbac.authorization.k8s.io/v1` | `ClusterRoleBinding` | ClusterRole과 대상 바인딩 |

CLI 확인 명령어:
```bash
kubectl explain <리소스이름>
```

---

### 1.4 다중 리소스 구분선(`---`) & 원격 URL / 폴더 일괄 배포

#### 1) YAML 문서 구분선(`---`)의 의미
* `Deployment` 안에 `Service`가 들어가는 것이 아니라, **`---` (대시 3개)는 한 파일 안에 완전히 별개인 여러 YAML 문서를 위아래로 이어 붙일 때 쓰는 구분선**입니다.
```yaml
apiVersion: apps/v1
kind: Deployment
...
---                      # 위쪽(Deployment) 끝, 아래쪽(Service) 새 문서 시작
apiVersion: v1
kind: Service
...
```
* `kubectl apply -f 파일.yaml` 한 번으로 Deployment와 Service가 각각 독립된 리소스로 동시에 생성되며, 연결은 기존과 동일하게 라벨(`selector` ↔ `labels`)로 이루어집니다.

---

#### 2) 실무 파일 분리 원칙 vs `---` 사용 사례
* **실무 정석 (파일 분리)**: 가독성과 유지보수를 위해 리소스별로 파일을 나누어 관리하고, 적용 시 폴더 전체를 `apply` 합니다.
  ```bash
  # 폴더 내 모든 YAML 파일 일괄 적용
  kubectl apply -f my-app/
  ```
* **`---` 통합 파일 사용 사례**: `metrics-server`나 `ArgoCD`처럼 외부 오픈소스를 인터넷 URL 1줄로 설치하게 배포할 때, 사용자가 수십 개 URL을 일일이 실행하지 않도록 제작자가 모든 리소스(`ServiceAccount`, `ClusterRole`, `Service`, `Deployment`)를 `---`로 묶어 단일 파일(`components.yaml`)로 제공합니다.

---

#### 3) 원격 URL `apply` 주의사항
* `kubectl apply -f <URL>`은 일반 GitHub 웹페이지 주소(HTML)가 아니라, **순수 YAML 텍스트만 반환하는 직통 파일 URL(Raw URL / 릴리스 파일 URL)**이어야만 정상 동작합니다.
* 여러 파일로 나뉜 저장소라면 `git clone <저장소URL>` 후 `kubectl apply -f <폴더명>/`으로 실행합니다.

---

---

## Part 2. `kubectl` 핵심 CLI, 문법 사전 & 리소스 수정

### 2.1 API 리소스 카탈로그 및 네임스페이스 격리 판별 (`api-resources`)

#### 1) `kubectl api-resources`
클러스터가 지원하는 리소스 종류, API 버전, 약어(SHORTNAMES), 네임스페이스 격리 여부를 출력합니다.

```bash
# 전체 리소스 종류 출력
kubectl api-resources

# 특정 리소스 확인
kubectl api-resources | grep -E "services|nodes|deployments|pods"

# 네임스페이스가 없는 클러스터 전역 리소스만 필터링
kubectl api-resources --namespaced=false
```

#### 2) 네임스페이스 격리(`NAMESPACED`) 구분 기준
* `true` (네임스페이스 소속): `Pod`, `Service`, `Deployment`, `ReplicaSet`, `ConfigMap`, `Secret`, `PersistentVolumeClaim`
* `false` (클러스터 전역): `Node`, `PersistentVolume`, `StorageClass`, `Namespace`, `ClusterRole`, `ClusterRoleBinding`

---

### 2.2 네임스페이스 검색 트러블슈팅 (`-A`, `-n`)

특정 리소스가 어느 네임스페이스에 존재하는지 모를 때의 검색 명령어와 실패 패턴입니다.

#### 1) 오답 패턴
* `kubectl get pods | grep blue`: 네임스페이스를 지정하지 않으면 default 네임스페이스만 탐색합니다.
* `kubectl get pods -n all`: all이라는 이름의 네임스페이스를 탐색합니다.
* `kubectl get all`: 모든 리소스 종류를 default 네임스페이스 내에서만 탐색합니다.
* `kubectl get pods --all-ns`: 존재하지 않는 플래그입니다.

#### 2) 올바른 명령어
```bash
# 전체 네임스페이스 대상 파드 검색
kubectl get pods --all-namespaces | grep blue

# 단축 옵션 (-A)
kubectl get pods -A | grep blue
kubectl get svc -A
kubectl get deploy -A
```

---

### 2.3 `kubectl explain` 문법 사전, 데이터 타입(`TYPE`) & `--recursive` 탐색

#### (1) 문법 사전과 계층 경로
YAML 필드 정의와 요구 조건을 점(`.`) 표기법으로 탐색합니다.

```text
pod
└── spec
    └── containers
        └── ports
```

| 탐색 수준 | 명령어 | 출력 내용 |
| :--- | :--- | :--- |
| 리소스 전체 | `kubectl explain pod` | 최상위 필드 (`metadata`, `spec`, `status` 등) |
| 사양 계층 | `kubectl explain pod.spec` | `spec` 하위 필드 목록 |
| 컨테이너 | `kubectl explain pod.spec.containers` | 컨테이너 내부 속성 (`image`, `env` 등) |
| 포트 속성 | `kubectl explain pod.spec.containers.ports` | 포트 상세 필드 (`containerPort` 등) |

#### (2) 필드 데이터 타입(TYPE) 판독
쿠버네티스는 Go 언어로 작성되었으므로 `explain` 결과에는 Go 타입 표기법이 표시됩니다.

##### 1) 타입별 매핑 기준
| `explain` 출력 타입 | 의미 | YAML 매니페스트 작성 형태 |
| :--- | :--- | :--- |
| `<string>` | 문자열 | 단일 값 (예: `image: nginx`) |
| `<integer>` | 정수 | 숫자 입력 (예: `port: 80`, `replicas: 3`) |
| `<boolean>` | 불리언 | `true` 또는 `false` (예: `hostNetwork: false`) |
| `<map[string]string>` | 딕셔너리 (키-값) | 들여쓰기 후 `키: 값` (예: `labels:`) |
| `<Object>` | 단일 구조체 객체 | 들여쓰기 후 세부 필드 정의 (하이픈 없음) |
| `<[]string>` | 문자열 리스트 | 하이픈(`-`)으로 문자열 나열 |
| `<[]Container>` | 객체 리스트 | 하이픈(`-`)으로 객체 시작 |

##### 2) 기출 검증
* `pod.spec.containers`: 타입은 `Array`가 아니라 **`<[]Container>`**로 표시됩니다.
* `deployment.spec.replicas`: 내부 Go 타입(`*int32`) 대신 표준 추상화 명칭인 **`<integer>`**로 표시됩니다.

#### (3) `--recursive` 옵션 원리 및 트리 탐색
##### 1) 기능 정의
기본 `kubectl explain`은 1단계 하위 필드만 보여줍니다. `--recursive` 플래그를 추가하면 모든 하위/중첩(nested) 필드를 트리 구조로 전개하여 단일 출력으로 표시합니다.

##### 2) 실무 활용: Service 포트 필드 트리 확인
```bash
kubectl explain service.spec.ports --recursive
```

출력 결과:
```text
KIND:     Service
VERSION:  v1

RESOURCE: ports <[]ServicePort>

DESCRIPTION:
    The list of ports that are exposed by this service.

FIELDS:
   appProtocol	<string>
   name	<string>
   nodePort	<integer>
   port	<integer>
   protocol	<string>
   targetPort	<IntOrString>
```

##### 3) `service.spec.ports`와 `pod.spec.hostNetwork` 비교
* `service.spec.ports` 가용 필드: `appProtocol`, `name`, `nodePort`, `port`, `protocol`, `targetPort`
* `hostNetwork`: Service 필드가 아니며, `pod.spec.hostNetwork`에 속하는 Pod 레벨 필드입니다.

YAML 작성 비교 예시:
```yaml
# Pod 매니페스트: hostNetwork 사용 (노드 네트워크 카드 직접 바인딩)
apiVersion: v1
kind: Pod
metadata:
  name: hostnet-pod
spec:
  hostNetwork: true       # pod.spec 직속 필드
  containers:
  - name: nginx
    image: nginx

---
# Service 매니페스트: ports 사용
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - name: http
    port: 8080           # 서비스 포트
    targetPort: 80       # 파드 포트
    nodePort: 30080      # 노드 포트
```

##### 4) CLI 필드 탐색 팁: recursive와 grep 조합
필드 소속 여부를 빠르게 확인할 때 grep과 결합합니다:
```bash
# service.spec.ports 내에 hostNetwork가 있는지 확인 (결과 없음)
kubectl explain service.spec.ports --recursive | grep -i hostNetwork

# pod.spec 내에 hostNetwork가 있는지 확인 (존재 확인)
kubectl explain pod.spec --recursive | grep -i hostNetwork
```

---

### 2.4 CLI 필수 문법: `--command --`, `kubectl exec --` 및 리다이렉션(`>` vs `>>`)

#### 1) `kubectl run`에서 `--command --` 사용 규칙
* **`--command`**: 컨테이너의 기본 실행 명령(command)을 덮어쓰겠다는 플래그 (철자 `m` 2개 주의).
* **`--` (구분선)**: **"여기서부터는 `kubectl` 옵션이 아니라 컨테이너 안에서 실행할 명령어다"**라는 경계선.
* **순서 규칙**: `--dry-run=client -o yaml` 같은 `kubectl` 자체 옵션은 **반드시 `--` 앞**에 적어야 합니다.
* **`--command` 유무의 차이**:
  * `--command -- sleep 1000` ➔ YAML에 `command: ["sleep", "1000"]` 생성
  * `-- sleep 1000` (`--command` 생략) ➔ YAML에 `args: ["sleep", "1000"]` 생성

#### 2) 리눅스 리다이렉션 `>` vs `>>` 차이
| 기호 | 동작 방식 | 특징 및 주의사항 | 실전 용도 |
| :---: | :--- | :--- | :--- |
| **`>`** | **덮어쓰기 (Overwrite)** | 기존 파일 내용을 **싹 지우고** 새로 씀 (파일 없으면 생성) | YAML 파일 생성 (`> pod.yaml`) |
| **`>>`** | **이어쓰기 (Append)** | 기존 파일 내용 **맨 아래에 추가**함 | 로그 기록, 설정 파일 끝에 1줄 추가 |

#### 3) `kubectl exec`에서 `--` 구분선을 붙이는 이유
```bash
kubectl exec -n elastic-stack app -- cat /log/app.log
```
* **`--` (더블 대시)의 역할**: **"이 기호 왼쪽까지는 `kubectl`의 옵션이고, 오른쪽부터는 컨테이너 안으로 들어가서 실행할 리눅스 명령어다"**라는 경계선입니다.
* `--` 없이 `kubectl exec app ls -la`를 실행하면, `kubectl`이 `-la`를 자기 옵션으로 오해하여 `unknown shorthand flag` 에러를 발생시킵니다. 따라서 항상 `--` 뒤에 내부 명령어를 적는 것이 정석입니다.

---

### 2.5 파드 불변성(Immutability) 규칙

실행 중인 파드(`kind: Pod`)는 리소스 안정성을 위해 대부분의 필드가 수정 불가능(Immutable)하도록 제한되어 있습니다.

#### 1) 수정 불가능 항목
`kubectl edit pod`으로 수정 후 저장 시 거부되거나 임시 파일로 분리됩니다.
* `metadata.name`, `metadata.namespace`
* 컨테이너 추가 및 삭제
* `spec.containers[*].command`, `spec.containers[*].args`
* `ports`, `volumeMounts`

#### 2) 수정 가능 예외 항목 (3가지)
1. `spec.containers[*].image`: 컨테이너 이미지 태그 및 버전
2. `spec.initContainers[*].image`: Init 컨테이너 이미지
3. `spec.activeDeadlineSeconds`: 파드 최대 실행 제한 시간(초)

#### 3) 수정 불가능 필드 변경 시 작업 절차
```bash
# YAML 파일 추출 후 강제 교체
kubectl get pod <파드명> -o yaml > pod.yaml
vi pod.yaml
kubectl replace --force -f pod.yaml

# 또는 삭제 후 재배포
kubectl delete pod <파드명>
kubectl apply -f pod.yaml
```

---

---

### 7.2 서비스 3대 포트(`port`, `targetPort`, `nodePort`)와 트래픽 흐름

외부 요청이 파드 내부 프로세스까지 도달하는 단계입니다.

```text
[클라이언트]
    │
    ▼ [1] nodePort (30000~32767)
[워커 노드 물리/가상 IP:nodePort]
    │
    ▼ [2] port (예: 80, 8080)
[Service (ClusterIP:port)]
    │
    ▼ [3] targetPort (예: 8080, 6443)
[Pod (컨테이너 실제 애플리케이션 리스닝 포트)]
```

#### 포트 필드별 정의
* `nodePort`: 노드 외부 인터페이스에 오픈되는 포트 (30000-32767).
* `port`: 클러스터 내부에서 Service 가상 IP로 접속할 때 사용하는 포트.
* `targetPort`: 백엔드 파드 내부 애플리케이션이 수신 대기 중인 실제 포트.

CLI 확인 시:
```bash
# port와 nodePort 확인
kubectl get svc <서비스이름>

# targetPort 확인
kubectl describe svc <서비스이름>
```

---
