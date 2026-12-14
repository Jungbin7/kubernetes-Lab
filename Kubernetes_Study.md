# Kubernetes Core Study Guide

쿠버네티스 핵심 개념, YAML 문법, CLI 도구, 스케줄링, 스케일링, 네트워킹, 보안, 클러스터 업그레이드 및 ETCD 백업/복구를 주제별로 정리한 가이드입니다.

## 목차 (Table of Contents)

- **Part 1. YAML 기초와 매니페스트 구조**
  - 1.1 Pod YAML 기본 구조 및 베이스 템플릿
  - 1.2 YAML 문법 규칙: 하이픈(`-`)과 들여쓰기
  - 1.3 리소스별 `apiVersion` 및 `kind` 레퍼런스
  - 1.4 다중 리소스 구분선(`---`) & 원격 URL / 폴더 일괄 배포
- **Part 2. `kubectl` 핵심 CLI, 문법 사전 & 리소스 수정**
  - 2.1 API 리소스 카탈로그 및 네임스페이스 격리 판별 (`api-resources`)
  - 2.2 네임스페이스 검색 트러블슈팅 (`-A`, `-n`)
  - 2.3 `kubectl explain` 문법 사전, 데이터 타입(`TYPE`) & `--recursive` 탐색
  - 2.4 CLI 필수 문법: `--command --`, `kubectl exec --` 및 리다이렉션(`>` vs `>>`)
  - 2.5 파드 불변성(Immutability) 규칙
  - 2.6 리소스 수정 3대 선택 규칙 & Rolling Update / Rollback
- **Part 3. 라벨, 환경변수, 설정(`ConfigMap`) 및 보안 값(`Secret`)**
  - 3.1 Selector, Template, Label의 관계와 일치 규칙
  - 3.2 라벨 명령형 생성 및 검색 (`-l`, `--show-labels`)
  - 3.3 Environment Variables(환경변수) vs Labels(라벨) 완벽 구분
  - 3.4 ConfigMap의 존재 이유 & `kubectl create` 명령형 치트시트
  - 3.5 Secret (보안 금고) 구조 및 생성
- **Part 4. 컨테이너 실행 제어 & 멀티 컨테이너 파드 패턴**
  - 4.1 컨테이너 실행 제어: `command` vs `args` 및 `/bin/sh -c` 사용 기준
  - 4.2 멀티 컨테이너 파드 & 사이드카(Sidecar) 로깅 원리
  - 4.3 Init Containers(초기화 컨테이너) 동작 원리 및 YAML 작성 주의점
- **Part 5. 스케줄링과 파드 배치 전략**
  - 5.1 컨트롤 플레인 장애 트러블슈팅: 파드 `Pending`과 `Events <none>` 판독법
  - 5.2 수동 스케줄링(Manual Scheduling): 스케줄러 없이 파드 배치하기
  - 5.3 Taints(테인트)와 Tolerations(톨러레이션)
  - 5.4 Node Affinity(노드 어피니티)
  - 5.5 DaemonSet(데몬셋)
  - 5.6 Static Pod(정적 파드)
  - 5.7 PriorityClass(우선순위 클래스)
  - 5.8 Multiple Schedulers (다중 스케줄러 & 커스텀 스케줄러)
- **Part 6. 모니터링, 로깅 및 스케일링 (Manual / HPA / VPA)**
  - 6.1 클러스터 모니터링 & 애플리케이션 로그 조회 (`top` / `logs`)
  - 6.2 수동 스케일링 (`kubectl scale`)
  - 6.3 HPA (`HorizontalPodAutoscaler`) 자동 스케일링
  - 6.4 VPA (`VerticalPodAutoscaler`) 구조 및 설치 원리
- **Part 7. 네트워킹, 커널 설정 & 보안/인증 (RBAC, Admission)**
  - 7.1 쿠버네티스 통신 계층 3단계
  - 7.2 서비스 3대 포트(`port`, `targetPort`, `nodePort`)와 트래픽 흐름
  - 7.3 리눅스 커널 네트워크 파라미터(`sysctl`) 설정 영구화
  - 7.4 ServiceAccount, ClusterRole, ClusterRoleBinding 및 파드 연동 (RBAC)
  - 7.5 Admission Controller & `ImagePolicyWebhook`
  - 7.6 PKI 인증서 구조, `openssl` 조회 & Static Pod 인증서 트러블슈팅
  - 7.7 CSR(`CertificateSigningRequest`), `kubeconfig` 원격 접속 & 노드 합류 구조
- **Part 8. 클러스터 운영, 유지보수, 업그레이드 & ETCD 백업/복구**
  - 8.1 쿠버네티스 생태계(CNCF) 핵심 플러그인 및 도구 분류 체계p
  - 8.2 클러스터 노드 유지보수 (`cordon`, `drain`, `uncordon`)
  - 8.3 쿠버네티스 클러스터 구조 & `kubeadm` 업그레이드 원리
  - 8.4 ETCD 백업 & 복구 (`snapshot save` / `snapshot restore`)
- **Part 9. 스토리지(Storage), CSI, LVM & Volume Expansion**
  - 9.1 스토리지 기초: 파드 vs 볼륨, CSI, `TopoLVM`과 LVM 3단계 (`PV`/`VG`/`LV`)
  - 9.2 CSI 드라이버 구조, `WaitForFirstConsumer` & 볼륨 확장(Expansion) 실전
  - 9.3 `hostPath` 볼륨 마운트 & 파드 YAML 수정 시 주의점
- **Part 10. 트러블슈팅(Troubleshooting) 실전 패턴**
  - 10.1 2계층 애플리케이션 장애 진단 & `Service` 포트 / `Endpoints` 원리
  - 10.2 Control Plane 장애 진단 & 로그/에러 3초 판독법
  - 10.3 Worker Node 장애 진단 & 노드별 데몬셋 / CLI 구분
  - 10.4 리눅스 경로 지도 & 쿠버네티스 파일 위치
  - 10.5 Network Troubleshooting (CNI 미설치 / kube-proxy 설정)
  - 10.6 시험용 현실적인 명령어
  - 10.7 JSONPath, 정렬(`--sort-by`), 커스텀 컬럼(`custom-columns`)
  - 10.8 RBAC (Role Based Access Controls) 실전 정리
  - 10.9 ClusterRole & ClusterRoleBinding 실전 정리
  - 10.10 ServiceAccount & 토큰 마운트 보안 (Service Accounts)
  - 10.11 Image Security (Private Registry & imagePullSecrets)
  - 10.12 Security Contexts (`runAsUser` & `capabilities`)
  - 10.13 Network Policies 기본 조회
  - 10.14 Custom Resource Definition (CRD) & Custom Resource (CR)
  - 10.15 Persistent Volumes & Claims (`hostPath`, PV, PVC 바인딩)
  - 10.16 StorageClass (동적/수동 프로비저닝, `WaitForFirstConsumer`)
  - 10.17 Networking Explore Environment (`ip a`, `ip r`, `ss`, `etcd` 포트)
  - 10.18 CNI & 파드 생성 전체 흐름 (`CRI`, `CNI` 경로 구분)
  - 10.19 Networking CNI (`Flannel` → `Calico` 교체 & `NetworkPolicy` 적용)
  - 10.20 Service Networking (3가지 IP 대역, `kube-proxy` 모드)
  - 10.21 CoreDNS & 서비스 DNS 규칙 (`Corefile`, `cluster.local`, `nslookup`)
  - 10.22 Ingress (`Ingress Controller` vs `Ingress` 리소스, `pathType`, `rewrite-target`)
  - 10.23 Ingress Networking 2 (`Host` 기반 라우팅, TLS Termination, SSL Redirect)
  - 10.24 Gateway API (`GatewayClass`, `Gateway`, `HTTPRoute`)
  - 10.25 Cluster Installation using Kubeadm (4단계 전체 조립 흐름)
  - 10.26 Installing Helm & 기본 명령어 (`--debug`, `$HELM_DEBUG`, `helm get`)
  - 10.27 Using Helm to Deploy a Chart (검색, 저장소, 배포, 삭제)
  - 10.28 Helm Upgrade & Rollback (`--version`, `helm history`, `REVISION`)
  - 10.29 Managing Directories (Kustomize 기초 & 계층형 디렉터리 구조)
  - 10.30 Kustomize Transformers (`labels`, `namePrefix`, `commonAnnotations`, `images`)

---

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

### 2.6 리소스 수정 3대 선택 규칙 & Rolling Update / Rollback

#### 1) 리소스 수정 방법 3단계 판단 기준

| 상황 조건 | 최우선 선택 방법 | 명령어 예시 | 주의사항 |
| :--- | :--- | :--- | :--- |
| **1. `Deployment`/`DaemonSet`의 '이미지'만 바꿀 때** | **`kubectl set image`** | `kubectl set image deploy/frontend simple-webapp=kodekloud/webapp-color:v2` | 편집기를 열 필요 없이 1줄로 즉시 무중단 업데이트 |
| **2. `Deployment`/`Service`의 기타 설정을 바꿀 때** | **`kubectl edit`** | `kubectl edit deploy frontend` | "do not delete and recreate" 요구 시 반드시 사용 (`replace --force` 금지) |
| **3. 단독 `Pod`의 수정 불가 필드를 바꿀 때** | **YAML 추출 후 `replace --force`** | `kubectl get pod p1 -o yaml > p1.yaml`<br>`kubectl replace --force -f p1.yaml` | `command`, `port`, `nodeName`, `priorityClassName` 등 불변 필드 변경 시 필수 |

---

#### 2) Rolling Update & Rollback 필수 명령어
```bash
# 1. 배포 진행 상태 실시간 확인 (완료 시까지 대기)
kubectl rollout status deployment/frontend

# 2. 배포 이력(리비전) 조회
kubectl rollout history deployment/frontend

# 3. 직전 버전으로 즉시 롤백 (Rollback)
kubectl rollout undo deployment/frontend

# 4. 특정 리비전 번호로 롤백
kubectl rollout undo deployment/frontend --to-revision=1

# 5. Deployment 파드 전체 재시작 트리거
kubectl rollout restart deployment/frontend
```

---

#### 3) `RollingUpdate` vs `Recreate` 배포 전략 및 계산법

| 배포 전략 (`strategy.type`) | 동작 방식 | 특징 |
| :--- | :--- | :--- |
| **`RollingUpdate`** (기본값) | 구버전 파드를 일정 비율씩 끄면서 신버전 파드를 순차 교체 | 무중단 배포 가능. `maxUnavailable`, `maxSurge` 옵션 사용 |
| **`Recreate`** | 기존 파드를 **전부 한꺼번에 종료**시킨 후 신버전 파드를 새로 생성 | 짧은 다운타임(서비스 중단) 발생. DB 마이그레이션이나 구버전/신버전 공존 불가 앱에 사용 |

##### (1) `maxUnavailable` & `maxSurge` 계산 예시 (`replicas: 4` 기준)
* `25% max unavailable`: 업그레이드 중 **동시에 꺼져 있어도(`down`) 되는 파드 수** = $4 \times 25\% = 1$개
* `25% max surge`: 업그레이드 중 **목표치(4개)를 초과해 추가로 띄울 수 있는 파드 수** = $4 \times 25\% = 1$개

##### (2) `RollingUpdate` ➔ `Recreate` 변경 시 필수 주의사항
* `type`을 `Recreate`로 바꿀 때는 기존에 있던 `rollingUpdate:` 하위 블록(`maxSurge`, `maxUnavailable`)을 **반드시 삭제**해야 합니다. 남겨두면 `Forbidden` 오류로 저장이 거부됩니다.
* `kubectl edit` 실행 시 오타나 문법 오류가 있으면 창이 닫히지 않고 파일 맨 위에 `# 에러 내용`이 표시되며 편집기가 다시 열립니다.

##### (3) `Recreate` 전략의 실제 다운타임(`Failed`) 발생 원리
`Recreate` 상태에서 재배포(`set image` 또는 `rollout restart`)를 실행하면 다음 순서로 트래픽 공백이 발생합니다:
1. 기존 파드 전부가 `Terminating` 상태로 전환됨 (새 파드는 아직 0개).
2. 종료 유예 시간(약 30초) 동안 기존 파드가 아직 살아있어 잠시 `OK` 응답이 유지됨.
3. 기존 파드가 완전히 삭제된 직후부터 새 파드가 준비(`Ready`)되기 전까지, **요청을 받아줄 파드가 0개가 되어 `Failed`(접속 실패)가 발생**함.
4. 새 파드들이 모두 뜬 후 다시 `OK` 응답으로 복구됨.

---

#### 4) `kubectl patch`는 꼭 외워야 하는가? (도구 선택 기준 정리)

솔루션에 자주 등장하는 `kubectl patch`는 편집기를 열지 않고 JSON 문자열로 특정 필드만 덮어쓰는 고급 명령어입니다:
```bash
kubectl patch deployment frontend -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
```
* **결론**: `patch`는 JSON 중괄호와 따옴표 오타가 나기 쉬우므로 **외우실 필요가 전혀 없습니다.**
* 실전과 시험에서는 아래 3가지만 사용해도 모든 문제를 100% 풀 수 있습니다:
  1. 이미지만 바꿀 때 ➔ `kubectl set image`
  2. Deployment/Service 설정을 바꿀 때 ➔ `kubectl edit`
  3. 단독 Pod의 수정 불가 필드를 바꿀 때 ➔ YAML 추출 후 `kubectl replace --force`

---

## Part 3. 라벨, 환경변수, 설정(`ConfigMap`) 및 보안 값(`Secret`)

### 3.1 Selector, Template, Label의 관계와 일치 규칙

Deployment 매니페스트 작성 시 라벨이 쓰이는 세 위치의 목적과 제약 조건입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deploy
  labels:
    app: my-deploy      # [A] Deployment 자체의 라벨

spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-server   # [B] 관리 대상 파드를 식별하는 라벨 조건

  template:             # 파드 템플릿
    metadata:
      labels:
        app: web-server # [C] 생성될 파드에 붙일 라벨
    spec:
      containers:
      - name: nginx
        image: nginx
```

#### 1) 가장 쉬운 마트 진열대 비유
* **`selector` (직원의 눈 / 확인 기준)**:
  * "진열대에 **`app: web-server`** 상표(라벨)를 단 파드가 지금 몇 개 있나 센다."
* **`template` (창고의 물건 틀 / 생산 설계도)**:
  * "세어봤더니 목표 개수(`replicas: 3`)보다 부족할 때, **실제로 새로 찍어내어 진열대에 채워 넣을 파드의 제품 사양서**."
* **핵심 원리**:
  * **새로 생성되는 파드의 실제 라벨은 바로 `template.metadata.labels`에 적힌 라벨을 그대로 달고 태어납니다.**
  * 파드가 태어날 때 가슴팍에 붙이고 나올 스티커가 바로 `template` 안의 라벨입니다.

---

#### 2) 매칭 제약 조건 (왜 둘이 같아야 하는가?)
* `[B] selector.matchLabels`와 `[C] template.metadata.labels`는 **100% 일치**해야 합니다.
* **불일치 시 발생하는 문제**:
  * 직원은 `app: web-server`를 찾고 있는데(`selector`), 창고 틀(`template`)에서는 실수로 `app: db-server` 라벨을 단 파드를 찍어냅니다.
  * 직원이 진열대를 다시 봐도 `app: web-server`는 여전히 0개이므로, 파드가 모자란다고 판단하여 파드를 무한정 계속 생산하다가 서버가 다운됩니다.
* 따라서 쿠버네티스는 `[B]`와 `[C]`가 한 글자라도 다르면 `selector does not match template labels` 에러를 내며 배포를 사전에 거부합니다.
* **Service와의 연동**:
  * Service의 `spec.selector` 역시 파드가 입고 태어난 `[C]` 라벨과 일치해야 트래픽이 정상적으로 전달됩니다.

---

### 3.2 라벨 명령형 생성 및 검색 (`-l`, `--show-labels`)

#### 1) 파드 생성 시 라벨 부여 문법
```bash
# 올바른 문법: 키=값 (등호 사용)
kubectl run redis --image=redis:alpine --labels="tier=db"

# 복수 라벨 부여
kubectl run redis --image=redis:alpine --labels="tier=db,env=prod"
```
주의: 콜론(`--labels=tier:db`)을 사용하면 문법 오류가 발생합니다.

#### 2) 라벨 기반 검색 (`-l`)
```bash
# tier=db 라벨이 달린 파드 검색
kubectl get pods -l tier=db

# 전체 네임스페이스에서 검색
kubectl get pods -A -l tier=db

# 라벨 목록 전체 표시
kubectl get pods --show-labels

# 특정 라벨을 컬럼으로 표시
kubectl get pods -L tier,env
```

---

### 3.3 Environment Variables(환경변수) vs Labels(라벨) 완벽 구분

둘 다 `키: 값` 형태로 작성되지만, **붙는 위치와 읽는 주체**가 완전히 다릅니다.

#### 1) `Labels` vs `Env` 비교표
| 구분 | 붙는 위치 | 읽는 주체 | 역할 (비유) |
| :--- | :--- | :--- | :--- |
| **`Labels` & `Selector`** | 파드 **바깥쪽** (`metadata.labels`) | **쿠버네티스** (`Service`, `Deployment`) | 파드를 그룹으로 묶고 **찾아갈 때** 쓰는 택배 송장 스티커 |
| **`Env` (환경변수)** | 컨테이너 **안쪽** (`spec.containers[*].env`) | **내부 앱 프로그램** (`python`, `java` 등) | 앱이 실행될 때 쓸 **내부 설정값** (DB 비밀번호, 배경색 등) |

* **핵심**: 쿠버네티스는 컨테이너 안의 `env`를 보지 않으므로 `env`로 파드를 찾아갈 수 없고, 반대로 앱 프로그램은 파드 바깥의 `labels`를 읽지 않습니다.

---

#### 2) 파드 YAML에서 환경변수(`env`) 주입 3가지 패턴

```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    # [방법 1] 직접 값 입력 (Plain Key-Value)
    env:
    - name: APP_COLOR
      value: "pink"

    # [방법 2] ConfigMap / Secret에서 특정 키 1개만 꺼내오기
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: host
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password

    # [방법 3] ConfigMap / Secret의 모든 키-값을 한꺼번에 전부 환경변수로 주입
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: db-secret
```

---

### 3.4 ConfigMap의 존재 이유 & `kubectl create` 명령형 치트시트

#### 1) ConfigMap을 쓰는 이유 ("공용 설정 사물함")
* 파드 100개에 각각 `DB_HOST=sql01`이나 `APP_COLOR=darkblue`를 직접 하드코딩해 두면, 설정이 바뀔 때마다 모든 파드 YAML을 찾아 고쳐야 합니다.
* **`ConfigMap`이라는 별도의 설정 보관함**에 값들을 따로 모아두고 파드가 이를 참조하게 하면, **파드 YAML을 건드리지 않고 ConfigMap만 갈아끼워 개발/운영 환경 설정을 손쉽게 분리·관리**할 수 있습니다.
* 참고: 일반 텍스트 설정은 `ConfigMap`, 비밀번호/토큰/인증서 등 암호화가 필요한 민감 정보는 `Secret`에 분리 보관합니다.

---

#### 2) 자주 쓰는 `kubectl create` 리소스별 명령어 치트시트

| 리소스 | 명령형 생성 문법 | 핵심 옵션 설명 |
| :--- | :--- | :--- |
| **Pod** | `kubectl run p1 --image=nginx` | 파드만 유일하게 `create` 대신 **`run`** 사용 |
| **Deployment** | `kubectl create deploy d1 --image=nginx --replicas=3` | 복제본 개수 `--replicas` 지정 |
| **ConfigMap** | `kubectl create cm c1 --from-literal=K=V` | 직접 값 입력 `--from-literal`, 파일 통째로 넣기 `--from-file` |
| **Secret** | `kubectl create secret generic s1 --from-literal=PW=1234` | `generic` 키워드 필수 (`tls`, `docker-registry` 등 구분용) |
| **Service** | `kubectl expose deploy d1 --port=80 --target-port=8080` | 기존 파드/디플로이먼트에 즉시 Service 연결 (`--type=NodePort` 가능) |
| **Namespace** | `kubectl create ns my-ns` | 네임스페이스 생성 |
| **ServiceAccount** | `kubectl create sa my-sa` | 파드용 신분증 생성 |
| **Job / CronJob** | `kubectl create job j1 --image=busybox -- sleep 5` | 배치 작업 생성 (`cronjob`은 `--schedule="*/5 * * * *"` 추가) |

* **시험장 치트키**: 옵션 이름이 기억나지 않을 때는 **`kubectl create <리소스명> -h`**를 치면 화면 맨 아래 `Examples:`에 실전 예시가 그대로 출력됩니다.

---

#### 3) `--from-literal` 명령어와 파드 연결(`valueFrom`) 실전 변환 비교

##### (1) `--from-literal`이 실제로 생성하는 YAML 모습
```bash
kubectl create configmap webapp-config-map --from-literal=APP_COLOR=darkblue --from-literal=APP_OTHER=disregard
```
위 명령어를 실행하면 아래 YAML이 자동 생성됩니다 (`--from-literal`은 파일이 아닌 직접 입력한 문자 그대로 `data:`에 넣는다는 뜻, 파일 통째로 넣을 때는 `--from-file=<경로>` 사용):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config-map
data:
  APP_COLOR: darkblue
  APP_OTHER: disregard
```

##### (2) 기존 파드(`value: pink`)를 `ConfigMap` 참조로 교체하기
실행 중인 파드의 `env`는 직접 수정이 불가능하므로 YAML 추출 후 `replace --force`로 교체합니다:
```yaml
# 수정 전 (직접 값 박기)
    env:
    - name: APP_COLOR
      value: pink

# 수정 후 (ConfigMap에서 특정 키 1개만 꺼내오기)
    env:
    - name: APP_COLOR
      valueFrom:
        configMapKeyRef:
          name: webapp-config-map
          key: APP_COLOR
```
```bash
kubectl get pod webapp-color -o yaml > webapp-color.yaml
# vi webapp-color.yaml 수정 후 강제 교체
kubectl replace --force -f webapp-color.yaml
```

---

### 3.5 Secret (보안 금고) 구조 및 생성

* **역할**: DB 비밀번호, API 토큰, SSL 인증서 등 민감 정보를 보관합니다.
* **`kubectl describe secret` 출력 특징**: 실제 값이 노출되지 않도록 용량(`570 bytes`)만 가려서 출력합니다.
* **ServiceAccount Token Secret 구성 요소** (`kubernetes.io/service-account-token`):
  * `ca.crt`: API 서버 신원 검증용 보안 인증서
  * `namespace`: 소속 네임스페이스 이름
  * `token`: API 서버 로그인용 암호화 토큰(JWT)
* **생성 및 파드 연결 (`envFrom`)**:
  ```bash
  # generic 타입으로 Secret 생성 (대소문자 정확히 일치)
  kubectl create secret generic db-secret \
    --from-literal=DB_Host=sql01 \
    --from-literal=DB_User=root \
    --from-literal=DB_Password=password123
  ```
  ```yaml
  # 파드에 Secret 전체 키 한꺼번에 주입
  spec:
    containers:
    - name: webapp
      image: kodekloud/simple-webapp-mysql
      envFrom:
      - secretRef:
          name: db-secret
  ```

---

## Part 4. 컨테이너 실행 제어 & 멀티 컨테이너 파드 패턴

### 4.1 컨테이너 실행 제어: `command` vs `args` 및 `/bin/sh -c` 사용 기준

#### 1) 도커(Docker)와 쿠버네티스 필드 1:1 대응
| 도커(Dockerfile) | 쿠버네티스(Pod YAML) | 역할 | 예시 |
| :--- | :--- | :--- | :--- |
| **`ENTRYPOINT`** | **`command`** | 실행할 **프로그램 본체** | `["sleep"]`, `["/bin/sh"]`, `["python"]` |
| **`CMD`** | **`args`** | 프로그램에 전달할 **인자(Arguments, 재료/옵션)** | `["5000"]`, `["-c", "echo hi"]` |

* **`Dockerfile` 내 명령어 실행 시점 구분**:
  * `FROM`, `RUN`, `COPY`: 도커 이미지를 **만들 때(빌드 시점)** 실행되는 준비 작업 (예: `RUN pip install flask`).
  * `ENTRYPOINT` + `CMD`: 만들어진 이미지로 컨테이너를 **실제 실행할 때(런타임)** 자동으로 돌아가는 **기본값(Default)** (예: `ENTRYPOINT ["python", "app.py"]` + `CMD ["--color", "red"]` ➔ 쿠버네티스 YAML에서 `command`나 `args`를 따로 적지 않으면 기본값인 `red`로 실행되고, YAML에 `args`를 적어주면 그 값으로 덮어씀).

* **`args`는 필수인가?**
  * **`args`는 선택 사항입니다.** `command: ["sleep", "5000"]`처럼 `command` 안에 프로그램과 인자를 한꺼번에 적어버리면 `args`는 생략해도 됩니다.
  * 반대로 이미지 자체에 `ENTRYPOINT`가 이미 박혀 있을 때, 프로그램은 그대로 두고 뒤에 붙는 숫자/옵션만 바꾸고 싶을 때는 `command` 없이 **`args`만** 작성합니다.
* **주의 (들여쓰기 및 문자열 따옴표 규칙)**:
  * `command`와 `args`는 `image:`와 같은 세로 열(컨테이너 내부 속성)에 맞춰 적어야 합니다.
  * 타입이 문자열 배열(`[]string`)이므로 **숫자(`"5000"`)도 반드시 큰따옴표(`"`)로 감싸고**, 띄어쓰기 단위로 쉼표로 분리해야 합니다.

---

#### 2) YAML 작성 가능한 모든 패턴 총정리 (`sleep 5000` 기준)

```yaml
# [방식 1] command 한 줄 대괄호 (가장 깔끔함)
command: ["sleep", "5000"]

# [방식 2] command 세로 하이픈 리스트 (k get pod -o yaml 출력 형태)
command:
  - "sleep"
  - "5000"

# [방식 3] command + args 분리 (대괄호)
command: ["sleep"]
args: ["5000"]

# [방식 4] command + args 분리 (하이픈)
command:
  - "sleep"
args:
  - "5000"

# [방식 5] args만 사용 (이미지에 ENTRYPOINT가 이미 정의되어 있을 때)
args: ["5000"]

# [방식 6] 플래그 옵션(--color=green)을 args로만 전달하는 2가지 동일 문법
# 6-1) 세로 하이픈 방식 (문자열 따옴표 생략 가능)
args:
  - --color=green

# 6-2) 한 줄 대괄호 방식
args: ["--color=green"]
```

* **YAML 배열(`[]string`) 작성 시 주의점 2가지**:
  1. **값이 1개여도 무조건 배열**: `command`와 `args`는 둘 다 `<[]string>` 타입이므로 `args: "5000"`(❌)처럼 단일 문자열로 적으면 에러가 납니다. 반드시 `args: ["5000"]` 또는 `- "5000"`으로 배열 표기해야 합니다. (`[]`와 `-` 하이픈은 모양만 다를 뿐 100% 동일한 배열 문법)
  2. **`kubectl describe` 화면과 실제 YAML 구별**: `kubectl describe pod`는 보기 좋게 `[]`, `-`, `"`를 전부 떼어내고 출력하는 요약 화면입니다. 실제 파일에 그대로 쓰면 문법 에러가 나며, 진짜 YAML 구조는 `kubectl get pod <파드명> -o yaml`로 확인해야 합니다.

---

#### 3) 언제 `/bin/sh -c`를 쓰고, 언제 `sleep 5000`처럼 바로 쓰는가?

##### 경우 A: 단일 명령어 1개만 실행할 때 (`sleep 5000` 등)
* 파이프(`|`), 리다이렉션(`>`), 세미콜론(`;`), 반복문(`while`) 같은 **쉘 문법이 필요 없을 때**는 굳이 쉘(`/bin/sh`)을 거치지 않고 프로그램을 `command`에 바로 적습니다.

##### 경우 B: 쉘 문법(`;`, `&&`, `>`, `|`, `while`)이 필요할 때 (`/bin/sh -c` 필수)
* `>` (파일 쓰기), `;` (연속 실행), `while` (반복문)은 리눅스의 단일 프로그램이 아니라 **쉘(Shell) 프로그램만 해석할 수 있는 문법**입니다.
* 따라서 쉘 프로그램(`/bin/sh`)을 `command`로 띄우고, `-c` 옵션과 실행할 스크립트 전체를 `args`로 넘겨야 합니다:
```yaml
command: ["/bin/sh", "-c"]
args: ["while true; do date >> /var/log/app.log; sleep 5; done"]
# 또는 한 줄: command: ["/bin/sh", "-c", "while true; do date >> /var/log/app.log; sleep 5; done"]
```

---

#### 4) `kubectl run`에서 `--command`를 쓰는 이유
* `kubectl run ... -- sleep 1000` (`--command` 생략): YAML의 **`args`**로 들어감. 이미지에 고정된 `ENTRYPOINT`(예: `python`)가 있다면 `python sleep 1000`처럼 붙어서 에러가 날 수 있음.
* `kubectl run ... --command -- sleep 1000` (`--command` 포함): YAML의 **`command`**로 들어가 이미지의 기본 실행 프로그램을 완전히 덮어쓰므로 확실하게 실행됨.

---

#### 5) 공식 문서 4대 조합 규칙 및 실무 표준 패턴

##### (1) 도커 이미지(`ENTRYPOINT` / `CMD`)와 쿠버네티스(`command` / `args`) 조합 규칙
| 도커 이미지 | 쿠버네티스 YAML 설정 | 실제 실행 결과 |
| :--- | :--- | :--- |
| `ENTRYPOINT` + `CMD` | 미지정 (생략) | 이미지 기본값(`ENTRYPOINT` + `CMD`) 그대로 실행 |
| `ENTRYPOINT` + `CMD` | **`args`만 지정** | **이미지 `ENTRYPOINT`는 유지**하고, 뒤의 인자만 내 `args`로 교체 |
| `ENTRYPOINT` + `CMD` | **`command`만 지정** | 이미지 기본값 전부 무시하고 내 `command`만 실행 |
| `ENTRYPOINT` + `CMD` | **`command` + `args` 둘 다 지정** | 이미지 기본값 전부 무시하고 내 `command` + `args` 실행 |

##### (2) 실무 오픈소스(Prometheus, ArgoCD, Ingress-Nginx) 표준 패턴
실무에서는 실행 바이너리를 `command`에 두거나 생략하고, `--config`, `--port` 같은 수많은 실행 플래그들을 **`args` 아래에 하이픈(`-`) 리스트로 나열**하여 한 줄씩 관리합니다:
```yaml
# ArgoCD 실무 배포 패턴 예시
containers:
  - name: argocd-server
    image: quay.io/argoproj/argocd:v2.9.3
    command: ["argocd-server"]
    args:
      - --staticassets=/shared/app
      - --redis=argocd-redis:6379
      - --insecure
```

---

### 4.2 멀티 컨테이너 파드 & 사이드카(Sidecar) 로깅 원리

#### (1) 멀티 컨테이너 YAML 작성 (`containers:` 아래 `-` 나열)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: yellow
spec:
  containers:
  - name: lemon
    image: busybox
    command: ["sleep", "1000"]    # busybox처럼 즉시 종료되는 이미지는 필수 유지 명령 필요
  - name: gold
    image: redis
```

#### (2) 기본 로그(`kubectl logs`) 저장 위치 vs 파일 기반 로깅
* **기본 로그(`kubectl logs`) 원리**:
  * 컨테이너 내부 앱이 **표준 출력(`stdout` / `stderr`)**으로 내보내는 내용을 노드(`containerd`/`kubelet`)가 자동으로 워커 노드의 **`/var/log/pods/<네임스페이스>_<파드명>_<UID>/<컨테이너명>/0.log`**에 저장하며, `kubectl logs`는 이 파일을 읽어 출력합니다.
* **앱이 자체 파일(`/log/app.log`)에 로그를 남길 때**:
  * 코드가 화면(`stdout`)이 아닌 자체 경로(`/log/app.log`)에 직접 기록하면 `kubectl logs`에는 아무것도 나오지 않습니다.
  * 이때 같은 파드 안에 **사이드카 컨테이너(`filebeat`, `fluentd` 등)**를 추가해 볼륨(`/log`)을 공유하면, 사이드카가 파일 로그를 읽어 외부 저장소(ElasticSearch/Kibana)로 전송하거나 `stdout`으로 출력해 줍니다.

#### (3) `hostPath` vs `mountPath` (볼륨 마운트 경로 매핑)
* **USB 드라이브 비유**: USB 안에 `app.log` 파일이 1개 들어있을 때, 노트북 A에 꽂으면 `E:\app.log`로 보이고 노트북 B에 꽂으면 `F:\app.log`로 보이지만 **실제 파일은 동일한 1개**입니다.
* 마찬가지로 노드(바깥)의 **`hostPath` (`/var/log/webapp`)**와 컨테이너(안쪽)의 **`mountPath` (`/log`)**를 마운트(`volumeMounts`)로 연결해 두면:
  * 노드 바깥에서 읽을 때: `/var/log/webapp/app.log`
  * 컨테이너 안(`kubectl exec`)에서 읽을 때: `/log/app.log`
  * 양쪽에서 이름은 달라도 완전히 같은 파일을 바라보게 됩니다.

#### (4) 네이티브 사이드카(Native Sidecar, v1.29+) 로깅 파이프라인
* **동작 원리**: `spec.initContainers` 안에 **`restartPolicy: Always`**를 지정하면, 일반 초기화 컨테이너와 달리 종료되지 않고 메인 컨테이너보다 먼저 켜진 뒤 파드가 살아있는 동안 계속 유지됩니다.
* **로그 전달 흐름**: `app` 컨테이너(`/log/app.log` 기록) ➔ 공유 볼륨 `log-volume` ➔ `sidecar` (`filebeat`, `/var/log/event-simulator` 마운트) ➔ `Elasticsearch:9200` ➔ `Kibana` UI 조회.
* **실전 YAML 추가 패턴**:
  ```yaml
  spec:
    initContainers:
    - name: sidecar
      image: kodekloud/filebeat-configured
      restartPolicy: Always           # 파드 전체가 아닌 initContainer 블록 내부에 지정
      volumeMounts:
      - name: log-volume
        mountPath: /var/log/event-simulator
    containers:
    - name: app
      ...
  ```
* **파드 즉시 교체 명령 (`--now`)**:
  ```bash
  # 30초 유예 대기 없이 즉시 삭제하여 AlreadyExists 에러 방지
  kubectl -n elastic-stack delete pod app --now
  kubectl apply -f /root/elastic-search/app.yaml
  ```

---

### 4.3 Init Containers(초기화 컨테이너) 동작 원리 및 YAML 작성 주의점

#### 1) Init Containers 동작 원리 및 순차 실행 규칙
* **순차 실행 (Sequential)**:
  * 일반 `containers:`는 모두 동시에 켜지지만, `initContainers:`는 **1번이 완전히 성공 종료된 뒤에야 2번이 시작**됩니다.
  * 예: `warm-up-1` (`sleep 600`) + `warm-up-2` (`sleep 1200`) ➔ 총 $600 + 1200 = 1800$초(**30분**) 뒤에 메인 컨테이너가 시작됨.
  * 대기 중인 뒷순위 Init Container는 `Waiting (Reason: PodInitializing)` 상태를 유지합니다.

---

#### 2) 기존 파드에 `initContainers` 추가 시 YAML 작성 및 추출 주의점
```yaml
spec:
  initContainers:
  - name: red-initcontainer
    image: busybox
    command: ["sleep", "20"]     # image, name과 같은 세로 열(들여쓰기 일치)
  containers:
  - ...
```
* **추출 주의**: 반드시 `kubectl get pod <파드명> -o yaml > pod.yaml`처럼 **단일 파드 이름을 명시**해서 추출해야 합니다. 이름을 빼고 `kubectl get pods -o yaml`로 추출하면 `items:` 전체 목록이 저장되어 엉뚱한 첫 번째 파드(`blue` 등)를 수정하게 됩니다.
* **반영 명령**: `kubectl replace --force -f red.yaml` 후 `initContainers`의 대기 시간(예: 20초)이 지나 `Running` 상태가 될 때까지 기다립니다 (`kubectl get pod red -w`).

---

## Part 5. 스케줄링과 파드 배치 전략

### 5.1 컨트롤 플레인 장애 트러블슈팅: 파드 `Pending`과 `Events <none>` 판독법

#### 1) 'inspect' 명령어에 대한 오해 해소
* **`kubectl inspect`라는 명령어는 쿠버네티스에 존재하지 않습니다.**
* 문제 지문의 `Inspect the environment...`는 명령어가 아니라 **"환경을 점검(조사)하라"는 일반 영어 동사**입니다.
* 쿠버네티스에서 상태를 조사(Inspect)할 때 실제로 사용하는 명령어는 다음과 같습니다:
  * 컴포넌트 실행 여부 확인: `kubectl get pods -n kube-system`
  * 상세 상태 및 이벤트 확인: `kubectl describe <리소스> <이름>`
  * 컨테이너 로그 확인: `kubectl logs <파드명> -n kube-system`
  * 원본 설정 확인: `kubectl get <리소스> <이름> -o yaml`

---

#### 2) 파드 `Pending` 상태 발생 시 이벤트(Events) 유무에 따른 원인 진단

파드가 실행되지 못하고 `Pending` 상태에 머물러 있을 때, `kubectl describe pod <파드명>` 맨 아래 `Events` 섹션을 확인하여 1초 만에 원인을 분류합니다.

| `Events` 출력 형태 | 실제 원인 | 세부 동작 원리 |
| :--- | :--- | :--- |
| **`Events: <none>` (완전 빈칸)** | **`No Scheduler Present` (스케줄러 미동작/부재)** | 스케줄러 프로세스가 꺼져 있어 파드를 심사한 주체 자체가 없음. 탈락 사유를 이벤트에 적어줄 컴포넌트가 없으므로 공백으로 남음. |
| `Warning FailedScheduling` (노드 부족) | `No nodes available` | 스케줄러가 정상 작동하며 노드를 검사했으나, CPU/메모리가 꽉 차서 스케줄러가 직접 `insufficient cpu/memory` 이벤트를 기록함. |
| `Warning FailedScheduling` (Taint 불일치) | `Taints & Tolerations` | 스케줄러가 정상 작동했으나, 노드의 Taint 조건을 파드가 만족하지 못해 스케줄러가 직접 `untolerated taint` 이벤트를 기록함. |

---

#### 3) 컨트롤 플레인 점검 실전 명령어 절차

파드가 `Pending`이고 `Events: <none>`일 때 수행하는 표준 점검 절차:

```bash
# 1. 컨트롤 플레인 핵심 컴포넌트 상태 확인
kubectl get pods -n kube-system

# 정상 클러스터 기준 반드시 떠 있어야 하는 4대 컴포넌트:
# - kube-apiserver-<노드명>
# - etcd-<노드명>
# - kube-controller-manager-<노드명>
# - kube-scheduler-<노드명>  <-- 이 파드가 없거나 CrashLoopBackOff면 스케줄링 전면 중단

# 2. 정적 파드(Static Pod) 매니페스트 디렉터리 확인 (스케줄러가 꺼진 원인 확인)
ls -l /etc/kubernetes/manifests/
# kube-scheduler.yaml 파일이 다른 곳으로 이동되었거나 파일 내부 설정 오류 여부 점검
```

---

### 5.2 수동 스케줄링(Manual Scheduling): 스케줄러 없이 파드 배치하기

스케줄러(`kube-scheduler`)가 고장 났거나 의도적으로 스케줄러를 거치지 않고 특정 노드에 파드를 직접 꽂아야 할 때 사용하는 기법입니다.

#### 1) 수동 스케줄링의 핵심 필드: `spec.nodeName`
* 일반적인 상황: YAML에 노드 이름을 적지 않으면 스케줄러가 노드를 골라 `nodeName` 필드를 사후에 채워 넣습니다.
* 수동 스케줄링: 사람이 YAML을 작성할 때 **`spec.nodeName: <노드명>`**을 처음부터 직접 명시합니다.
* 동작 원리: `spec.nodeName`이 이미 채워져 있는 파드는 스케줄러를 완전히 건너뛰며, 해당 노드의 `kubelet`이 즉시 파드를 감지하여 실행합니다.

---

#### 2) 파드 불변성 제약과 재배포 절차
이미 생성된 파드의 `spec.nodeName`은 실시간 수정(`kubectl edit`)이 불가능합니다. 따라서 **기존 파드를 삭제하고 재생성**해야 합니다.

##### YAML 수정 예시 (`nginx.yaml`)
`spec` 바로 아래에 `nodeName: node01`을 추가합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: node01       # 수동 스케줄링 지정 (containers와 동일한 들여쓰기)
  containers:
  - image: nginx
    name: nginx
```

##### 터미널 실행 명령어
```bash
# 방법 A: replace --force로 한 번에 강제 삭제 및 재생성
kubectl replace --force -f nginx.yaml

# 방법 B: 수동 삭제 후 재생성
kubectl delete pod nginx
kubectl apply -f nginx.yaml
```

---

#### 3) 정상 배치 검증 명령어
```bash
# -o wide 옵션으로 NODE 컬럼 확인
kubectl get pod nginx -o wide

# 기대 출력:
# NAME    READY   STATUS    RESTARTS   AGE   IP           NODE     NOMINATED NODE   READINESS GATES
# nginx   1/1     Running   0          5s    10.244.1.2   node01   <none>           <none>
```

---

#### 4) `nodeName` vs `nodeSelector` 비교 (시험 필수 함정)

| 구분 | `spec.nodeName` (수동 스케줄링) | `spec.nodeSelector` (라벨 기반 스케줄링) |
| :--- | :--- | :--- |
| **작동 원리** | 노드의 실제 호스트 이름(`node01`)을 직접 하드코딩 | 노드에 붙은 라벨(`disk=ssd`)을 기반으로 조건 매칭 |
| **스케줄러 필요 여부** | **불필요 (스케줄러 꺼져 있어도 작동)** | **필수 (스케줄러가 켜져 있어야 라벨을 검사함)** |
| **현재 문제 상황 적용** | 스케줄러가 없으므로 `nodeName`만 유일하게 동작 | 스케줄러가 죽어있으면 영원히 `Pending` 상태로 남음 |
| **YAML 작성 예시** | `spec:`<br>&nbsp;&nbsp;`nodeName: node01` | `spec:`<br>&nbsp;&nbsp;`nodeSelector:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`tier: backend` |

---

### 5.3 Taints(테인트)와 Tolerations(톨러레이션)

쿠버네티스에서 특정 노드에 아무 파드나 마구잡이로 올라가지 못하도록 **"접근을 밀어내고 통제하는 보안/격리 장치"**입니다.

#### 1) 모기약 스프레이와 방독면 비유
* **Taint (오염 / 모기약 스프레이)**:
  * **노드(Node)**에 뿌려둡니다.
  * "이 노드에는 모기약(`spray=mortein`)을 쳐뒀으니, 일반 파드들은 절대 들어오지 마라!"
* **Toleration (내성 / 방독면)**:
  * **파드(Pod)**에 장착합니다.
  * "나는 이 모기약(`spray=mortein`)에 대한 내성이 있어서 약 냄새를 견딜 수 있다."
  * 오직 방독면(Toleration)을 장착한 파드만 Taint가 묻어있는 노드에 들어갈 수 있습니다.
* **주의**: Toleration은 노드로 파드를 끌어당기는 자석이 아니라, **"거부당하지 않고 입장할 수 있는 출입증"**일 뿐입니다.

---

#### 2) 3대 Effect(효과)의 차이
모기약 스프레이를 칠 때 어떤 강도로 쫓아낼 것인가를 결정합니다.

| Effect 명칭 | 행동 방식 | 비유 |
| :--- | :--- | :--- |
| **`NoSchedule`** | 방독면이 없는 신규 파드는 **절대 배치하지 않음** | 이미 들어와서 살고 있는 파드는 쫓아내지 않고 둠 |
| **`PreferNoSchedule`** | 웬만하면 배치하지 않음 (소프트한 제한) | 다른 노드가 꽉 차서 갈 데가 정 없으면 배치 허용 |
| **`NoExecute`** | 신규 파드 거부 + **이미 살고 있던 파드까지 즉시 추방(Evict)** | 지금 당장 전부 밖으로 쫓아냄 |

---

#### 3) 실전 CLI 명령어 공식

##### 1. 테인트 부여 (이번 문제 정답)
문법 공식: `kubectl taint nodes <노드명> <키>=<값>:<이펙트>`
```bash
kubectl taint nodes node01 spray=mortein:NoSchedule
```
* `spray`: 키(Key)
* `mortein`: 값(Value)
* `NoSchedule`: 이펙트(Effect)
* **구분 기호**: 키와 값 사이는 `=`, 값과 이펙트 사이는 콜론(`:`)을 사용합니다.

##### 2. 테인트 확인
```bash
kubectl describe node node01 | grep -i taint
# 출력: Taints: spray=mortein:NoSchedule
```

##### 3. 테인트 삭제 (오타 났을 때 또는 마스터 노드 테인트 해제)
부여했던 명령어 맨 끝에 **빼기표(`-`)**만 붙이면 테인트가 즉시 제거됩니다:
```bash
# 일반 노드 테인트 삭제 예시
kubectl taint nodes node01 spray=mortein:NoSchedule-

# 마스터 노드(controlplane)의 기본 NoSchedule 테인트 해제 예시 (Question 10 정답)
kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-
# 또는 키 전체 삭제: kubectl taint nodes controlplane node-role.kubernetes.io/control-plane-
```
* **마스터 노드 테인트를 푸는 이유**: 노드가 1대뿐인 싱글 노드 클러스터나 테스트 환경에서는 마스터 노드에도 일반 업무용 파드가 올라갈 수 있도록 마스터의 기본 테인트를 해제해야 합니다.

---

#### 4) 파드에 방독면(Toleration)을 씌우는 YAML 작성법

노드에 뿌려진 테인트(`spray=mortein:NoSchedule`)를 뚫고 들어가려면 파드의 `spec` 블록에 `tolerations`를 작성합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mosquito-pod
spec:
  tolerations:
  - key: "spray"
    operator: "Equal"
    value: "mortein"
    effect: "NoSchedule"
  containers:
  - name: nginx
    image: nginx
```

* `operator: "Equal"`: 키와 값이 정확히 일치해야 입장 허용.
* `operator: "Exists"`: 값(value)과 상관없이 해당 키(`spray`)의 테인트가 걸려있기만 하면 무조건 입장 허용 (`value` 필드 생략 가능).
* `operator` 필드를 생략하면 기본값으로 `"Equal"`이 자동 적용됩니다.

##### Toleration의 4대 실전 변형 패턴
| 패턴 유형 | YAML 작성 형태 | 설명 |
| :--- | :--- | :--- |
| **1. 표준 완전 일치** | `key: "spray"`<br>`operator: "Equal"`<br>`value: "mortein"`<br>`effect: "NoSchedule"` | 키, 값, 이펙트가 노드의 테인트와 100% 일치할 때만 허용 |
| **2. 값 무시 (키 일치)** | `key: "spray"`<br>`operator: "Exists"`<br>`effect: "NoSchedule"` | 값이 무엇이든 `spray` 키의 NoSchedule 테인트는 무조건 통과 |
| **3. 이펙트 무시** | `key: "spray"`<br>`operator: "Exists"` | `effect`를 생략하면 NoSchedule, NoExecute 등 모든 효과를 통과 |
| **4. 전체 만능 통과 (Master)**| `operator: "Exists"` | `key`, `value`, `effect` 전부 생략. **클러스터 내 모든 테인트를 무시**하고 어디든 들어갈 수 있는 마스터키 (DaemonSet 필수 컴포넌트에서 사용) |
| **5. 추방 지연 타이머** | `effect: "NoExecute"`<br>`tolerationSeconds: 300` | 노드가 고장(`NotReady`)나도 즉시 쫓겨나지 않고 300초(5분) 동안 버티다가 나감 |

---

#### 5) 템플릿의 `resources: {}` 필드 삭제 기준 및 실제 문법

##### (1) 삭제 기준 (시험 실전 팁)
* **결론**: **삭제하지 않고 그대로 둬도 100% 정상 작동하며 에러가 나지 않습니다.**
* **이유**: `resources: {}`는 "빈 딕셔너리(설정값 없음)"를 의미하므로 쿠버네티스가 무시합니다.
* **실전 원칙**:
  * 공부할 때는 깔끔한 YAML 구조를 위해 지우는 것을 권장하지만, **시간이 촉박한 실기 시험(CKA)에서는 굳이 지우느라 시간을 낭비할 필요 없이 그대로 두고 요구 조건(`tolerations`)만 추가**하는 것이 훨씬 효율적입니다.

##### (2) `resources`에 실제 값을 넣어야 할 때의 문법
문제에서 CPU나 메모리 제한을 요구할 때는 빈 괄호(`{}`)를 지우고 다음과 같이 작성합니다:

```yaml
spec:
  containers:
  - name: my-app
    image: nginx
    resources:
      requests:          # 최소 보장 요구량 (스케줄링 기준)
        memory: "64Mi"   # 메가바이트 (MiB)
        cpu: "250m"      # 밀리코어 (0.25 코어)
      limits:            # 최대 사용 상한선 (초과 시 OOMKill/스로틀링)
        memory: "128Mi"
        cpu: "500m"      # 0.5 코어
```

* **단위 기준**:
  * `cpu`: `1000m` = 1 CPU 코어. 따라서 `250m`는 0.25 코어(25%).
  * `memory`: `Mi` (Mebibyte, $2^{20}$ 바이트), `Gi` (Gibibyte, $2^{30}$ 바이트) 단위를 표준으로 사용.

---

### 5.4 Node Affinity(노드 어피니티)

`Node Affinity`는 **`nodeSelector`의 상위 호환(고급 자석)** 기능입니다. 파드를 특정 라벨이 붙은 노드로 끌어당겨 배치할 때 사용합니다.

#### 1) `nodeSelector` vs `Node Affinity` 차이
* **`nodeSelector`**: 단순 일치(`color: blue`)만 가능.
* **`Node Affinity`**: `In`(목록 중 하나), `NotIn`(제외), `Exists`(키 존재 여부) 같은 조건식과 **필수(Hard) / 선호(Soft)** 강도를 조절할 수 있음.

---

#### 2) 긴 옵션 이름 해부하기 (외우지 않고 읽는 법)

| 옵션명 | 앞부분 (배치 시점) | 뒷부분 (실행 중) | 의미 |
| :--- | :--- | :--- | :--- |
| **`requiredDuringSchedulingIgnoredDuringExecution`** | `requiredDuringScheduling`<br>(배치할 때 **필수**) | `IgnoredDuringExecution`<br>(실행 중 라벨 변경은 **무시**) | **Hard 규칙**: 조건에 맞는 노드가 없으면 배치하지 않고 `Pending` 대기. 일단 뜬 파드는 나중에 노드 라벨이 지워져도 쫓아내지 않음. |
| **`preferredDuringSchedulingIgnoredDuringExecution`** | `preferredDuringScheduling`<br>(배치할 때 **선호**) | `IgnoredDuringExecution`<br>(실행 중 라벨 변경은 **무시**) | **Soft 규칙**: 조건에 맞는 노드로 최대한 보내보되, 없으면 다른 노드라도 배치함. |

---

#### 3) 실전 Deployment YAML 작성 위치 및 구조

`affinity`는 파드의 배치 규칙이므로, Deployment에서는 **`spec.template.spec`** 아래(`containers:`와 동일한 세로 라인)에 작성합니다:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: blue
  template:
    metadata:
      labels:
        app: blue
    spec:
      affinity:                                             # containers와 같은 들여쓰기
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: color
                operator: In
                values:
                - blue
      containers:
      - image: nginx
        name: nginx
```

* **노드 라벨 부여 CLI 치트키**: `kubectl label nodes node01 color=blue`
* **시험장 팁**: 6단계 들여쓰기를 외우지 말고, 공식 문서에서 `Node Affinity`를 검색해 `affinity:` 블록을 복사해서 붙여넣은 뒤 `key`, `operator`, `values`만 수정합니다.

---

#### 4) Taint/Toleration vs Node Affinity 결정적 차이 (VIP 룸 비유)

두 기능은 **힘의 방향이 정반대**입니다. 비싼 GPU가 달린 **VIP 전용 방(노드)**을 예로 들면 완벽히 구분됩니다.

* **상황**: 일반 방 2개, VIP 방 1개가 있고, 일반 손님(일반 파드)과 VIP 손님(AI 파드)이 존재함.

1. **Node Affinity(자석)만 썼을 때**:
   * VIP 손님에게 자석을 달아 VIP 방으로 **끌어당김**.
   * **한계**: 일반 손님이 VIP 방에 마구잡이로 들어오는 것은 막지 못함.
2. **Taint & Toleration(출입금지 + 출입증)만 썼을 때**:
   * VIP 방에 Taint를 걸어 일반 손님을 **밀어내고**, VIP 손님에게 Toleration(출입증)을 줌.
   * **한계**: VIP 손님이 VIP 방에 들어갈 자격은 얻었지만, 굳이 VIP 방에 안 가고 일반 방으로 가버리는 것은 막지 못함.
3. **실무 정석 (둘 다 조합)**:
   * **Taint/Toleration**으로 일반 파드의 VIP 방 출입을 막고 + **Node Affinity**로 VIP 파드를 VIP 방으로 끌어당기면, **오직 VIP 파드만 VIP 방을 단독 사용**하게 됨.

| 구분 | 힘의 방향 | 역할 | 설정 위치 | 한계점 |
| :--- | :---: | :--- | :--- | :--- |
| **Taint & Toleration** | **밀어내기 (방어)** | 자격 없는 파드가 노드에 **못 오게 막음** | 노드(Taint) + 파드(Toleration) | 자격 있는 파드가 다른 노드로 가는 건 못 막음 |
| **Node Affinity** | **끌어당기기 (유도)** | 파드가 특정 노드로 **꼭 가게 만듦** | 노드(Label) + 파드(Affinity) | 다른 일반 파드가 그 노드에 오는 건 못 막음 |

---

#### 5) 실전 기출 비교: `operator: In` vs `operator: Exists` (마스터 노드 배치)

마스터 노드(`controlplane`)에는 기본적으로 **`node-role.kubernetes.io/control-plane=""`** 처럼 **값(Value)이 비어있는 라벨**이 붙어 있습니다. 값이 없는 라벨을 대상으로 Node Affinity를 걸 때는 `In` 대신 **`operator: Exists`**를 사용하며 **`values:` 줄을 생략**해야 합니다.

* **요구사항 (Question 8)**:
  * Deployment 이름: `red`, 이미지: `nginx`, 복제본: `2`
  * `controlplane` 노드에만 배치 (`requiredDuringSchedulingIgnoredDuringExecution`)
  * 라벨 키: `node-role.kubernetes.io/control-plane`, 연산자: `Exists`

##### 생성 절차 및 완성 YAML (`red.yaml`)
```bash
# 1. 기본 템플릿 추출
kubectl create deployment red --image=nginx --replicas=2 --dry-run=client -o yaml > red.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: red
spec:
  replicas: 2
  selector:
    matchLabels:
      app: red
  template:
    metadata:
      labels:
        app: red
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: Exists     # Exists 사용 시 values 필드를 절대 적지 않음
      containers:
      - image: nginx
        name: nginx
```

```bash
# 2. 배포 및 배치 확인
kubectl apply -f red.yaml
kubectl get pods -l app=red -o wide
# 두 파드 모두 NODE가 controlplane으로 표시되면 성공
```

---

### 5.5 DaemonSet(데몬셋)

#### 1) 개념과 현실 비유: 건물 각 방마다 달리는 '화재 경보기'
* **Deployment / ReplicaSet**:
  * "클러스터 전체에 웹서버 파드 3개 띄워줘." (어느 노드에 몰리든 상관없이 총 개수 3개만 맞춤)
* **DaemonSet**:
  * **"클러스터에 있는 모든 노드(서버)마다 무조건 파드를 딱 1개씩만 띄워줘."**
  * **비유**: 아파트의 **모든 방(노드)마다 1개씩 필수로 설치하는 화재 경보기/CCTV**.
    * 새 노드(방)가 추가되면 사람이 명령하지 않아도 DaemonSet이 감지하여 새 노드에 자동으로 파드 1개를 생성합니다.
    * 노드가 클러스터에서 제거되면 해당 노드의 파드도 자동으로 사라집니다.

---

#### 2) 실무 용도 (모든 서버에 꼭 1개씩 필요한 에이전트)
| 용도 | 대표 도구 | 왜 DaemonSet이어야 하는가? |
| :--- | :--- | :--- |
| **네트워크 (CNI)** | `kube-proxy`, `flannel`, `calico`, `cilium` | 모든 서버마다 가상 네트워크 랜선을 깔아야 파드 통신이 가능하므로 |
| **로그 수집** | `fluentd`, `promtail` | 각 서버 로컬 디스크(`/var/log`)에 쌓인 로그 파일을 직접 긁어모아야 하므로 |
| **노드 모니터링** | `node-exporter` | 각 서버 하드웨어의 CPU, 메모리, 디스크 온도 지표를 수집해야 하므로 |

---

#### 3) Deployment vs DaemonSet 구조 비교

| 비교 항목 | Deployment | DaemonSet |
| :--- | :--- | :--- |
| `apiVersion` | `apps/v1` | `apps/v1` |
| `replicas` 필드 | **필수** (원하는 복제본 수 지정) | **존재하지 않음** (노드 수 = 파드 수) |
| `strategy` 필드 | `RollingUpdate` / `Recreate` | `updateStrategy` 필드 사용 (작성 시 `strategy` 제거) |
| 마스터 노드 실행 | Taint가 있으면 실행 안 됨 | 기본적으로 Taint 있으면 안 됨 (마스터에도 띄우려면 `tolerations` 필요) |

---

#### 4) YAML 생성 실전 치트키 (5초 완성법)

`kubectl create daemonset`이라는 명령어는 쿠버네티스에 존재하지 않습니다. 대신 Deployment 템플릿을 뽑아서 3줄만 고치면 됩니다.

```bash
# 1. Deployment 템플릿 추출
kubectl create deployment my-ds --image=nginx --dry-run=client -o yaml > ds.yaml
```

`vi ds.yaml`로 열어서 **딱 3곳만 수정/삭제**합니다:
```yaml
apiVersion: apps/v1
kind: DaemonSet            # [수정 1] Deployment -> DaemonSet 으로 변경
metadata:
  name: my-ds
  namespace: kube-system   # (문제에서 특정 네임스페이스 요구 시 추가)
spec:
  # replicas: 1            # [삭제 2] replicas 줄 삭제 (에러 방지 필수)
  selector:
    matchLabels:
      app: my-ds
  # strategy: {}           # [삭제 3] strategy 줄 삭제 (에러 방지 필수)
  template:
    metadata:
      labels:
        app: my-ds
    spec:
      containers:
      - image: nginx
        name: nginx
```

```bash
# 2. 배포 및 전체 노드 배치 확인
kubectl apply -f ds.yaml
kubectl get daemonset      # (단축어: kubectl get ds)
kubectl get pods -o wide   # 각 노드마다 1개씩 떴는지 NODE 컬럼 확인
```

---

#### 5) 클러스터 기본 컴포넌트별 컨트롤러 구분 (`kube-system` / `kube-flannel`)

`kubectl get ds -A`를 실행하면 클러스터 내부에서 어떤 컴포넌트가 DaemonSet으로 관리되는지 확인할 수 있습니다.

| 컴포넌트 | 관리 주체 (종류) | 이유 |
| :--- | :--- | :--- |
| **`kube-flannel-ds`**, **`kube-proxy`** | **DaemonSet** | 모든 노드(마스터+워커)마다 1개씩 떠서 네트워크와 IP 라우팅을 담당해야 하므로 |
| **`coredns`** | **Deployment** | 모든 노드에 있을 필요 없이 클러스터 전체에 2개(replicas) 정도만 분산되어 DNS 질의를 처리하면 되므로 |
| **`etcd`**, **`kube-apiserver`**, **`kube-scheduler`**, **`kube-controller-manager`** | **Static Pod** (정적 파드) | 마스터 노드(`/etc/kubernetes/manifests/`)에만 1개씩 고정으로 뜨는 컨트롤 플레인 엔진이므로 |

#### 6) DaemonSet 실전 생성 시 주의점
* `metadata.name`과 `spec.selector.matchLabels`는 달라도 상관없으나, **`spec.selector.matchLabels`와 `spec.template.metadata.labels`는 반드시 100% 일치**해야 함.
* 공식 문서에서 DaemonSet 예제를 복사할 때는 `tolerations`, `volumeMounts` 등의 부가 설정을 억지로 지우지 말고, 문제에서 요구하는 `name`, `namespace`, `image` 등 필수 항목만 수정해서 바로 배포하는 것이 안전함.

---

### 5.6 Static Pod(정적 파드)

#### 1) 오해 주의: "Static IP"가 아님!
* Static Pod는 IP를 고정하는 파드가 **아닙니다**.
* **Static(정적)의 의미**: API 서버나 스케줄러의 도움을 받지 않고, **특정 노드의 `kubelet`이 로컬 폴더에 고정된 YAML 파일을 직접 읽어서 혼자 실행·관리하는 파드**라는 뜻입니다.

#### 2) 왜 존재하는가? (닭과 달걀 문제 해결)
* 클러스터가 처음 부팅될 때는 `kube-apiserver`, `etcd`, `kube-scheduler`가 아직 안 떠 있습니다.
* API 서버가 없는데 어떻게 API 서버를 파드로 띄울 수 있을까요?
* 그래서 노드의 리눅스 서비스인 **`kubelet`**이 지정된 로컬 디렉터리(기본값: **`/etc/kubernetes/manifests/`**)를 감시하다가, 그 안에 있는 YAML 파일들을 API 서버 없이 직접 컨테이너로 띄워버립니다.

#### 3) Static Pod를 1초 만에 구별하는 3가지 방법
`kubectl get static pods` 같은 명령어는 존재하지 않으며, 일반 `kubectl get pods -A` 안에서 다음 3가지 단서로 찾습니다:

1. **이름 끝자리 패턴 (`-<노드명>`)**:
   * `kubelet`이 정적 파드를 띄울 때는 파드 이름 뒤에 자동으로 **`-<자기노드이름>`**을 붙여서 API 서버에 보고(Mirror Pod)합니다.
   * 예: `etcd-controlplane`, `kube-apiserver-controlplane`, `kube-controller-manager-controlplane`, `kube-scheduler-controlplane`
2. **`describe`의 `Controlled By` 확인**:
   * `kubectl describe pod <파드명> -n kube-system` 실행 시 `Controlled By: Node/controlplane`처럼 ReplicaSet이나 DaemonSet이 아닌 **Node**가 직접 관리하는 것으로 표시됩니다.
3. **실제 매니페스트 폴더 확인**:
   * 노드 터미널에서 `ls /etc/kubernetes/manifests/`를 실행하면 해당 노드에 띄워진 정적 파드 YAML 파일 목록이 그대로 보입니다.

#### 4) Static Pod 생성 및 삭제 규칙 (주의사항)
* **생성 (`apply` 불필요)**: `/etc/kubernetes/manifests/` 폴더 안에 YAML 파일을 저장하기만 하면 `kubelet`이 감시하다가 즉시 실행합니다.
  ```bash
  kubectl run static-busybox --image=busybox --dry-run=client -o yaml --command -- sleep 1000 > /etc/kubernetes/manifests/static-busybox.yaml
  ```
* **삭제 (`delete`로 안 지워짐)**: `kubectl delete pod`로 삭제해도 폴더에 파일이 남아있는 한 `kubelet`이 즉시 다시 살려냅니다. **폴더 내 원본 파일을 삭제(`rm`)**해야 파드도 함께 종료됩니다.
  ```bash
  rm /etc/kubernetes/manifests/static-busybox.yaml
  ```
* **수정 (`kubectl edit` 금지 & 30초 대기)**:
  * Static Pod는 `kubectl edit pod`으로 수정할 수 없으며, 반드시 `/etc/kubernetes/manifests/` 안의 원본 YAML 파일을 직접 편집해야 합니다.
  * `busybox`의 `sleep` 프로세스처럼 종료 신호(`SIGTERM`)를 무시하는 컨테이너는 강제 종료 유예 시간(30초)이 끝날 때까지 교체가 지연되므로, 수정 후 **`kubectl get pods -w`**로 새 파드가 뜰 때까지 30~40초간 기다린 뒤 확인해야 합니다.
* **백업 파일 보관 절대 금지 (`manifests/` 폴더 내 `.bak` 생성 금지)**:
  * `kubelet`은 `/etc/kubernetes/manifests/` 폴더 안의 확장자를 가리지 않고 **모든 파일을 파드로 읽어 들입니다**.
  * 이 폴더 안에 `static-busybox.yaml.bak` 같은 백업 파일을 두면 이전 이미지의 파드가 계속 실행되거나 충돌이 발생합니다. 백업 파일은 반드시 **`/root/` 등 외부 폴더**에 보관해야 합니다.

#### 5) 커스텀 Static Pod 경로 역추적 4단계 (다른 노드에 숨겨진 경우)
노드의 정적 파드 감시 폴더가 기본 경로(`/etc/kubernetes/manifests`)가 아닌 다른 폴더로 변경되어 있을 때 추적하는 표준 절차입니다.

```bash
# 1단계: 파드가 실행 중인 노드 이름 확인 (예: node01)
kubectl get pods -A -o wide | grep static-greenbox

# 2단계: 해당 노드로 SSH 원격 접속
ssh node01

# 3단계: 실행 중인 kubelet 프로세스의 설정 파일(--config=) 위치 확인
ps -ef | grep /usr/bin/kubelet
# 출력 중 "--config=/var/lib/kubelet/config.yaml" 경로 확인

# 4단계: 설정 파일 안에서 실제 staticPodPath 경로 검색 및 파일 삭제
grep -i staticpod /var/lib/kubelet/config.yaml
# 출력 예: staticPodPath: /etc/just-to-mess-with-you

rm -rf /etc/just-to-mess-with-you/greenbox.yaml
exit   # controlplane으로 복귀
```

* **역할 구분**:
  * `/var/lib/kubelet/config.yaml`: `kubelet` 프로그램의 **환경설정 파일 (매뉴얼)**
  * `/etc/kubernetes/manifests/` (또는 `staticPodPath` 경로): 실제 파드 YAML을 두는 **감시 폴더**

#### 6) 표준 클러스터(`kubeadm`) vs 경량 클러스터(`k3s`) 데몬 구조 차이
| 구분 | 표준 쿠버네티스 (`kubeadm`) | 경량 쿠버네티스 (`k3s`) |
| :--- | :--- | :--- |
| **서비스 구조** | `kubelet`이 독립 리눅스 서비스로 실행되며, 컨트롤 플레인 컴포넌트가 Static Pod로 분리됨 | `kubelet`, `apiserver`, `scheduler`, `etcd`가 단일 통합 바이너리(`k3s`) 안에서 실행됨 |
| **상태 확인 명령어** | `systemctl status kubelet` | `systemctl status k3s` |
| **Static Pod 사용** | 기본 컨트롤 플레인 구성에 사용됨 | 사용하지 않음 (단일 바이너리 내부 실행) |

---

### 5.7 PriorityClass(우선순위 클래스)

노드 자원이 부족할 때 어떤 파드를 먼저 띄우고 어떤 파드를 밀어낼지 결정하는 **"파드별 중요도 점수표"**입니다. (네임스페이스가 없는 클러스터 전역 리소스, 단축어: `pc`)

#### 1) 핵심 동작 원리 2가지
* **스케줄링 우선 배정**: `Pending` 상태로 대기 중인 파드 중 점수가 높은 파드를 먼저 노드에 배치합니다.
* **선점(Preemption)**: 노드가 꽉 찬 상태에서 높은 점수의 파드가 들어와야 할 때, 이미 실행 중인 점수 낮은 파드를 강제 종료(`Evict`)시키고 자리를 차지합니다.
* 일반 파드의 기본 점수는 `0`점이며, 숫자가 클수록 우선순위가 높습니다.

---

#### 2) 쿠버네티스 기본 내장 PriorityClass
클러스터 핵심 시스템 파드가 밀려나지 않도록 기본으로 2개가 생성되어 있습니다:
* **`system-node-critical`** (`2000001000`점): `kube-proxy`, `flannel` 등 노드 생존에 필수적인 파드용
* **`system-cluster-critical`** (`2000000000`점): `coredns` 등 클러스터 전체 필수 파드용

---

#### 3) 주요 옵션 기준 (`preemptionPolicy` & `globalDefault`)

| 옵션명 | 선택 값 | 의미 및 동작 |
| :--- | :--- | :--- |
| **`preemptionPolicy`** | `PreemptLowerPriority` (기본값) | 나보다 점수가 낮은 파드를 내쫓고(`Evict`) 자리를 차지함 |
| | `Never` | 대기열에서는 1순위로 기다리지만, 남의 자리를 빼앗지는 않고 빈자리가 날 때까지 대기함 |
| **`globalDefault`** | `false` (기본값) | YAML에 `priorityClassName`을 직접 지정한 파드에만 적용 |
| | `true` | `priorityClassName`을 생략한 모든 일반 파드에 자동 적용 (클러스터당 1개만 허용) |

---

#### 4) 실전 YAML 작성법 및 파드 연결

##### PriorityClass 생성 YAML (`high-priority.yaml`)
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "중요 서비스용 우선순위 클래스"
```

##### 파드(Pod)에 PriorityClass 적용하기
파드의 `spec` 바로 아래에 `priorityClassName`을 추가합니다:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high-prio-pod
spec:
  priorityClassName: high-priority    # 생성한 PriorityClass 이름 지정
  containers:
  - name: nginx
    image: nginx
```

##### 조회 및 검증 명령어
```bash
# PriorityClass 목록 조회
kubectl get priorityclasses
# 또는
kubectl get pc

# 파드별 적용된 PriorityClass 이름 한눈에 확인
kubectl get pods -o custom-columns="NAME:.metadata.name,PRIORITY:.spec.priorityClassName"
```

---

#### 5) 실전 트러블슈팅: `FailedScheduling` & `priority: 0` 충돌 함정

##### (1) `No preemption victims found` 이벤트 판독
`kubectl describe pod` 실행 시 아래와 같은 이벤트가 뜨는 경우:
```text
Warning  FailedScheduling  ...  0/1 nodes are available: 1 Insufficient memory. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```
* `Insufficient memory`: 노드에 남은 메모리가 부족함 (1차 원인).
* `No preemption victims found`: 메모리를 확보하기 위해 기존 파드를 내쫓으려(Preempt) 했으나, 현재 파드보다 점수가 낮은 희생양 파드가 하나도 없다는 뜻. (예: 내 파드 점수가 `0`점이고 기존 파드는 `low-priority`인 상태)

##### (2) 기존 파드를 추출해 PriorityClass를 변경할 때의 치명적 함정
이미 떠 있는 파드의 `priorityClassName`은 실시간 수정(`kubectl edit`)이 불가능하므로 YAML을 추출해서 재생성해야 합니다.
* **주의 1 (단일 파드 지정)**: `kubectl get pods -o yaml`처럼 파드 이름을 빼고 추출하면 `items:`로 시작하는 목록 파일이 됩니다. 반드시 `kubectl get pod <파드명> -o yaml > pod.yaml`로 단일 파드를 지정해 추출합니다.
* **주의 2 (`priority: 0` 삭제 필수)**: 추출한 파일의 `spec:` 아래에는 기존 기본값인 **`priority: 0`**이 자동으로 박혀 있습니다. `priorityClassName`은 원래 파드에 없던 항목이므로 **직접 타이핑해서 추가**해야 하며, 이때 **`priority: 0` 줄을 지우지 않으면** API 서버가 "클래스 점수(100000)와 `priority: 0`이 모순된다"며 생성을 거부합니다.
* **수정 전/후 비교 (`spec:` 내부)**:
  ```yaml
  # 수정 전
    preemptionPolicy: PreemptLowerPriority
    priority: 0
    restartPolicy: Always

  # 수정 후 (priority: 0 삭제 후 priorityClassName 직접 추가)
    preemptionPolicy: PreemptLowerPriority
    priorityClassName: high-priority
    restartPolicy: Always
  ```
* **강제 교체 실행**:
  ```bash
  kubectl replace --force -f critical-app.yaml
  kubectl get pods
  ```

---

### 5.8 Multiple Schedulers (다중 스케줄러 & 커스텀 스케줄러)

기본 스케줄러(`default-scheduler`) 외에, 특정 목적(배치 집중 배치, GPU 전용 규칙 등)에 맞춘 두 번째 스케줄러를 함께 운영하고 파드별로 원하는 스케줄러를 선택하는 방법입니다.

#### 1) 같은 `kube-scheduler` 이미지를 쓰면서도 2개를 띄우는 이유
* **엔진(도커 이미지)은 같아도 설정(`ConfigMap`)을 다르게 줄 수 있음**:
  * 기본 스케줄러(`default-scheduler`): 파드를 여러 노드에 골고루 분산 배치 (고가용성)
  * 커스텀 스케줄러(`my-scheduler`): `ConfigMap` 안의 스케줄링 정책을 수정해 빈 노드 하나에 꽉 몰아서 배치하거나(비용 절감), 커스텀 플러그인 가중치를 적용
* **이미지 버전 일치 필수**: 클러스터 API 서버 버전(예: `v1.37.0`)과 맞지 않는 구버전 `kube-scheduler` 이미지를 사용하면 호환성 오류로 실행이 실패합니다.

---

#### 2) `ConfigMap` 안의 파이프(`|`)와 `kind:` 2개 구조 이해
```yaml
apiVersion: v1
kind: ConfigMap                   # [1] 쿠버네티스에 실제로 생성되는 '설정 보관함'
metadata:
  name: my-scheduler-config
  namespace: kube-system
data:
  my-scheduler-config.yaml: |     # [2] 파이프('|'): 아래 내용은 단순 텍스트 파일 덩어리
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler
```
* 바깥쪽 `kind: ConfigMap`이 실제 쿠버네티스 리소스이며, `|` 아래에 적힌 내용은 스케줄러 파드에 볼륨으로 마운트하여 읽어들일 일반 설정 텍스트입니다.

---

#### 3) 커스텀 스케줄러가 작동하기 위한 3요소
1. **권한 (RBAC)**: `ServiceAccount` 및 `ClusterRoleBinding` (`kube-scheduler` 권한 연결)
2. **설정 (ConfigMap)**: `schedulerName: my-scheduler`가 명시된 설정 상자
3. **실행 파드 (Pod/Deployment)**: 공식 `kube-scheduler` 이미지를 실행하며 2번 `ConfigMap`을 볼륨으로 마운트

---

#### 4) 파드에서 커스텀 스케줄러 지정하기 (`schedulerName`)
파드의 `spec:` 바로 아래에 **`schedulerName`** 필드를 추가합니다 (`containers:`와 같은 세로 라인):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  schedulerName: my-scheduler     # 기본값(default-scheduler) 대신 커스텀 스케줄러 지정
  containers:
  - image: nginx
    name: nginx
```

* 필드명이 기억나지 않을 때 확인 치트키:
  ```bash
  kubectl explain pod.spec | grep -i scheduler
  ```
* 어떤 스케줄러가 배치했는지 사후 검증:
  ```bash
  kubectl describe pod nginx
  # 또는 한 줄만 필터링: kubectl describe pod nginx | grep -i sche

  # 기대 출력:
  # Normal  Scheduled  2m12s  my-scheduler  Successfully assigned default/nginx to controlplane
  ```
  * **`From: my-scheduler`**: `default-scheduler`가 아닌 커스텀 스케줄러가 직접 배정함
  * **`default/nginx`**: `default` **네임스페이스**의 `nginx` 파드 (`default`는 노드가 아님)
  * **`to controlplane`**: 실제로 배치된 **노드** 이름
  * YAML 설정 자체 확인: `kubectl get pod nginx -o yaml | grep -i schedulerName`

---

## Part 6. 모니터링, 로깅 및 스케일링 (Manual / HPA / VPA)

### 6.1 클러스터 모니터링 & 애플리케이션 로그 조회 (`top` / `logs`)

#### 1) 실시간 자원 모니터링 (`metrics-server` + `kubectl top`)
* **`metrics-server`**: 각 노드의 `kubelet`으로부터 현재 시점의 CPU/메모리 사용량만 수집하여 메모리에 보관하는 초경량 수집기 (`kubectl top` 및 `HPA` 자동 확장에 필수).
* **프로메테우스(Prometheus)와의 차이**: 과거 이력(장기 시계열)을 디스크에 저장하지 않고 실시간 수치만 제공합니다.
* **주요 조회 명령어**:
  ```bash
  # 노드별 CPU / 메모리 사용량 확인
  kubectl top nodes

  # 파드별 CPU / 메모리 사용량 확인 및 정렬
  kubectl top pods
  kubectl top pods --sort-by=cpu
  kubectl top pods --sort-by=memory
  ```

---

#### 2) 애플리케이션 로그 조회 (`kubectl logs`)
```bash
# 단일 컨테이너 파드 로그 조회
kubectl logs <파드명>

# 실시간 로그 추적 (tail -f)
kubectl logs -f <파드명>

# 크래시로 재시작된 컨테이너의 죽기 직전 로그 확인
kubectl logs --previous <파드명>

# 멀티 컨테이너 파드에서 특정 컨테이너 지정
kubectl logs <파드명> -c <컨테이너명>

# 파드 내 모든 컨테이너 로그 한꺼번에 조회
kubectl logs <파드명> --all-containers
```

---

#### 3) `kubectl.kubernetes.io/default-container` 어노테이션 동작 원리
* 일반 어노테이션은 단순 메타데이터(메모)이지만, **`kubernetes.io/` 등 공식 접두사가 붙은 약속된 키**는 `kubectl`이나 컨트롤러가 실제 기능 스위치로 읽고 동작합니다.
* 파드 `Annotations`에 `kubectl.kubernetes.io/default-container: db`가 설정되어 있으면, 멀티 컨테이너 파드에서 `-c`를 생략했을 때 첫 번째 컨테이너가 아닌 **`db` 컨테이너를 기본 대상으로 선택**합니다.
* 다른 컨테이너의 로그를 보려면 `kubectl describe pod <파드명>`으로 컨테이너 목록을 확인한 뒤 `-c <컨테이너명>`을 명시해야 합니다.

---

### 6.2 수동 스케일링 (`kubectl scale`)

자동 스케일러(`HPA`) 없이 관리자가 수동으로 Deployment/ReplicaSet의 파드 개수를 즉시 늘리거나 줄이는 명령어입니다:
```bash
# Deployment 파드 개수를 5개로 증설
kubectl scale deployment <디플로이먼트명> --replicas=5

# Deployment 파드 개수를 1개로 축소
kubectl scale deployment <디플로이먼트명> --replicas=1
```

---

### 6.3 HPA (`HorizontalPodAutoscaler`) 자동 스케일링

#### 1) HPA의 역할과 필수 전제 조건
* **역할**: `metrics-server`가 수집하는 파드 CPU/메모리 사용량을 감시하여, 부하가 늘면 Deployment의 `replicas`를 자동으로 늘리고 한가해지면 다시 줄여줍니다.
* **필수 전제 조건 2가지**:
  1. 클러스터에 **`metrics-server`**가 설치되어 있어야 합니다.
  2. 대상 파드 컨테이너에 **`resources.requests.cpu`**가 설정되어 있어야 `%` 사용률을 계산할 수 있습니다. (없으면 `<unknown>`으로 뜨며 작동 불가)

---

#### 2) HPA YAML 구조 해부 (`autoscaling/v2`)
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  creationTimestamp: null     # apply 전 템플릿 상태라 null (생성 후 자동 기록)
  name: nginx-deployment      # HPA 객체 이름
spec:
  maxReplicas: 3              # 최대 파드 수 (minReplicas 생략 시 기본값 1)
  metrics:
  - type: Resource            # 기본 자원(CPU/메모리) 기준
    resource:
      name: cpu               # CPU 감시
      target:
        type: Utilization     # % 비율 기준
        averageUtilization: 80  # 파드의 requests.cpu 대비 평균 80% 유지 목표
  scaleTargetRef:             # 조절할 대상 리소스 지정
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
status:                       # apply 전에는 0/null, 배포 후 현재 상태로 자동 채워짐
  currentMetrics: null
  desiredReplicas: 0
  currentReplicas: 0
```

---

#### 3) 생성 방법 2가지 (둘 중 하나만 선택 실행)
1. **명령형 (`kubectl autoscale`)**:
   ```bash
   kubectl autoscale deployment nginx-deployment --max=3 --cpu=80%
   ```
2. **선언형 (`kubectl apply -f`)**:
   ```bash
   kubectl apply -f /root/autoscale.yml
   ```
* 두 방법은 완전히 동일한 HPA 객체를 생성하므로, 실전에서는 **둘 중 편한 방법 1가지만 실행**하면 됩니다. (조회 단축어: `kubectl get hpa`)

---

#### 4) 실전 트러블슈팅: HPA `TARGETS`가 `<unknown>/80%`로 뜰 때
* **원인**: 대상 파드(Deployment)에 **`resources.requests.cpu`가 빠져 있음**.
* **이유**: HPA의 CPU %는 $\frac{\text{현재 실제 CPU 사용량}}{\texttt{requests.cpu}\text{ (분모)}}$로 계산하므로, 분모(`requests.cpu`)가 없으면 나눗셈이 불가능해 `<unknown>`으로 표시됩니다.
* **진단 명령어**:
  ```bash
  kubectl describe hpa nginx-deployment
  # Events에 "FailedGetResourceMetric" / "missing request for cpu in container ..." 에러 확인
  ```
* **해결**: Deployment의 컨테이너 스펙에 `resources.requests.cpu`를 추가하고 `apply`한 뒤 `kubectl get hpa --watch`로 숫자가 정상화되는지 확인합니다.

---

#### 5) HPA와 Deployment `replicas` 우선순위 및 실무 운영 규칙
* **HPA의 우선 제어**: Deployment YAML에 `replicas: 7`이 적혀 있어도, HPA(`maxReplicas: 3`)가 붙어 있으면 `apply` 직후 잠깐 7로 늘어나려다 HPA가 즉시 개입해 `3`으로 깎아내립니다. 이후 실제 CPU 사용률이 `0%/80%`로 낮으면 HPA가 최소치(`MINPODS: 1`)까지 자동으로 줄입니다.
* **실무 규칙**: HPA를 연결해 운영하는 Deployment YAML 파일에서는 배포할 때마다 파드 수가 튀는 현상을 막기 위해 **`spec.replicas` 필드를 아예 생략**하는 것이 정석입니다.

---

### 6.4 VPA (`VerticalPodAutoscaler`) 구조 및 설치 원리

#### 1) HPA vs VPA 핵심 비교
| 구분 | HPA (수평 확장) | VPA (수직 확장) |
| :--- | :--- | :--- |
| **조절 대상** | **파드 개수** (`replicas`: 1 ➔ 3) | 파드 1개의 **CPU/메모리 크기** (`requests`/`limits`: 100m ➔ 500m) |
| **파드 재시작** | 무중단으로 파드만 추가/제거 | 실행 중인 파드의 `requests`는 수정 불가하므로 **기존 파드를 종료(Evict) 후 새 크기로 재생성** |
| **기본 설치 여부** | 쿠버네티스 기본 내장 | **별도 설치 필요** (CRD + RBAC + 3개 컴포넌트 + TLS 인증서) |

---

#### 2) VPA 핵심 컴포넌트 3종
1. **Recommender (추천기)**: 파드의 실제 CPU/메모리 사용 패턴을 분석하여 적정 `requests` 값을 계산합니다.
2. **Updater (업데이터)**: 현재 파드 크기와 추천 값의 차이가 크면 기존 파드를 종료(`Evict`)시켜 재생성을 유도합니다.
3. **Admission Controller (입구 검색대)**: 파드가 새로 생성되어 API 서버를 통과할 때, Recommender가 계산한 새 `requests` 값을 파드 YAML에 자동 주입합니다.

---

#### 3) 왜 CRD/RBAC을 따로 설치하고, `./hack/vpa-up.sh` 스크립트를 쓰는가?
* **CRD (`vpa-crds.yml`)**: 쿠버네티스 기본 API 서버는 `VerticalPodAutoscaler`라는 리소스 종류를 모르기 때문에, 새 `kind:`를 API 사전에 등록하기 위해 먼저 설치합니다 (`unrecognized format "int32"` 경고는 무시 가능).
* **RBAC (`vpa-rbac.yml`)**: 외부 추가 프로그램인 VPA가 다른 파드의 자원량을 조회하고 종료시킬 수 있도록 클러스터 접근 권한(`ServiceAccount`, `ClusterRole` 등)을 부여합니다.
  * **권한이 여러 줄 생성되는 이유 (최소 권한 분리 원칙)**: 추천기(`metrics-reader`), 업데이터(`evictioner`), 체크포인트(`checkpoint-actor`) 등 3개 컴포넌트가 각자 수행하는 작업에 필요한 권한만 잘게 쪼개어 부여하기 때문입니다.
* **`./hack/vpa-up.sh` 스크립트 실행 이유**:
  * **`kube-apiserver` ↔ `vpa-admission-controller` 간 HTTPS 통신**: 파드가 새로 생성될 때 `kube-apiserver`가 입구 검색대(`vpa-admission-controller`)에게 HTTPS 암호화 통신으로 CPU/메모리 추천 값을 질의해야 하므로(`kubelet`과의 통신이 아님), 클러스터 환경에 맞춘 **TLS 인증서(`secret/vpa-tls-certs`)를 동적으로 생성**해야 합니다.
  * 정적인 YAML 파일 1개만 `apply` 해서는 인증서를 자동 생성할 수 없으므로, 공식 저장소(`--depth 1`로 최신 커밋만 빠르게 클론)를 받은 뒤 `./hack/vpa-up.sh`로 CRD + RBAC + TLS 인증서 + 3개 VPA 파드를 한 번에 설치합니다.

```bash
# 설치 후 kube-system에 3개 VPA 파드 실행 확인
kubectl -n kube-system get pods | grep vpa
```

---

#### 4) VPA GitHub 저장소 구조 및 2개 CRD가 설치되는 이유

##### (1) `kubernetes/autoscaler` 저장소 폴더 구성
* `pkg/`: Go 언어로 개발된 VPA 소스코드
* `deploy/`: VPA 배포용 YAML 모음 (`vpa-v1-crd-gen.yaml`, `vpa-rbac.yaml`, 3개 컴포넌트 Deployment YAML)
* `hack/vpa-up.sh`: 위 YAML 파일들을 순서대로 `apply`하고 TLS 인증서(`secret/vpa-tls-certs`)까지 생성해 주는 자동 설치 스크립트

##### (2) `kubectl get crd` 시 VPA CRD가 2개 생성되는 이유
| CRD 이름 | 역할 | 사용자 직접 작성 여부 |
| :--- | :--- | :---: |
| **`verticalpodautoscalers.autoscaling.k8s.io`** | 어떤 파드를 어떤 모드(`Off`/`Auto`)로 자동 조절할지 정의하는 **VPA 설정서** | **O (사용자가 작성)** |
| **`verticalpodautoscalercheckpoints.autoscaling.k8s.io`** | `vpa-recommender`가 수집·계산한 파드 자원 통계를 재시작 후에도 잃어버리지 않도록 `etcd`에 임시 저장하는 **내부 기억 저장소(체크포인트)** | X (시스템 자동 관리) |

---

#### 5) VPA 실전 트러블슈팅: `"Too few replicas"` 안전장치

* **증상 (`vpa-updater` 로그)**:
  ```bash
  kubectl -n kube-system logs deploy/vpa-updater | grep -i "too few replicas"
  # "Too few replicas" kind="ReplicaSet" object="default/flask-app-..." livePods=1 requiredPods=2 globalMinReplicas=2
  ```
* **원인**:
  * VPA는 파드 크기를 바꾸기 위해 기존 파드를 종료(Evict)하고 새로 띄워야 합니다.
  * 이때 서비스가 완전히 끊기는 것을 막기 위해 `vpa-updater`는 기본적으로 **`globalMinReplicas=2` (최소 2개 이상 살아있어야 1개씩 교체 가능)**라는 안전 규칙을 적용합니다.
  * 파드가 1개뿐이면 종료를 건너뛰고 위 경고 로그를 남깁니다.
* **해결 방법**:
  ```bash
  # 파드 개수를 최소 2개 이상으로 증설
  kubectl scale deployment flask-app --replicas=2
  kubectl describe vpa flask-app
  ```
  *(참고: `metrics-server`가 클러스터에 없으면 `vpa-recommender`가 추천 수치를 계산할 수 없어 Recommendation 영역이 비어있게 됩니다.)*

---

## Part 7. 네트워킹, 커널 설정 & 보안/인증 (RBAC, Admission)

### 7.1 쿠버네티스 통신 계층 3단계

| 계층 | 통신 주체 | 통신 경로 | IP 주소 | Service 필요 여부 |
| :--- | :--- | :--- | :--- | :---: |
| 1단계 | 파드 내부 컨테이너 간 | `localhost:<포트>` | 동일 IP 공유 | 불필요 |
| 2단계 | 파드와 파드 간 (직접 통신) | `상대 파드 IP` | 파드별 고유 IP | 불필요 |
| 3단계 | 서비스를 통한 파드 통신 | `서비스 도메인/IP` | 가상 IP(ClusterIP)를 통해 라우팅 | 필수 |

#### 1) 동일 파드 내부 통신
파드는 단일 네트워크 네임스페이스를 공유합니다. 컨테이너 개수와 관계없이 파드 1개에 IP 1개가 배정되므로, 내부 컨테이너 간 통신은 `localhost`로 처리됩니다.

#### 2) Service가 필요한 이유
파드는 재생성 시마다 IP가 변경됩니다. 고정된 DNS 이름과 가상 IP(ClusterIP)를 제공하여 백엔드 파드가 교체되어도 안정적인 통신을 유지하기 위해 Service를 사용합니다.

#### 3) 네임스페이스 내부 및 교차 DNS 규칙
* 동일 네임스페이스: `<서비스이름>` (예: `redis-db`)
* 다른 네임스페이스: `<서비스이름>.<네임스페이스>` (예: `redis-db.marketing`)
* FQDN 전체 경로: `<서비스이름>.<네임스페이스>.svc.cluster.local`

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

### 7.3 리눅스 커널 네트워크 파라미터(`sysctl`) 설정 영구화

쿠버네티스 노드가 파드 트래픽을 중계하려면 리눅스 커널 수준의 패킷 포워딩과 브리지 방화벽 연동이 활성화되어야 합니다.

#### 1) 설정 파라미터
* `net.ipv4.ip_forward = 1`: 리눅스 노드가 들어온 패킷을 다른 대상(파드)으로 전달하는 라우팅 기능 활성화.
* `net.bridge.bridge-nf-call-iptables = 1`: 가상 브리지(`cbr0` 등)를 통과하는 패킷이 iptables 방화벽 규칙을 통과하도록 강제.

#### 2) 영구 적용 작업 절차
```bash
# 1. 설정 파일 작성 (/etc/sysctl.d/ 디렉터리에 conf 파일 생성)
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

# 2. 재부팅 없이 즉시 커널 메모리에 반영
sudo sysctl --system

# 3. 적용 상태 확인
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables
```

---

### 7.4 ServiceAccount, ClusterRole, ClusterRoleBinding 및 파드 연동 (RBAC)

파드 내부 애플리케이션이 쿠버네티스 API 서버에 접근하기 위한 RBAC 설정 절차입니다.

#### 1) User(사용자) vs ServiceAccount(서비스 계정)
* `User`: 터미널에서 kubectl을 사용하는 사람 대상 (인증서, OIDC).
* `ServiceAccount`: 파드 내부 프로세스 대상 (토큰 자동 마운트).

#### 2) Role vs ClusterRole
* `Role`: 특정 네임스페이스 내 자원(Pod, Service 등)에 접근할 때 사용.
* `ClusterRole`: 네임스페이스에 속하지 않는 클러스터 전역 자원(PersistentVolume, Node 등)에 접근할 때 사용.

#### 3) 구성 명령어
```bash
# 1. ServiceAccount 생성
kubectl create serviceaccount pvviewer

# 2. ClusterRole 생성 (PV 목록 조회 권한)
kubectl create clusterrole pvviewer-role --resource=persistentvolumes --verb=list

# 3. ClusterRoleBinding 생성 (네임스페이스:SA이름 형식 준수)
kubectl create clusterrolebinding pvviewer-role-binding \
  --clusterrole=pvviewer-role \
  --serviceaccount=default:pvviewer

# 4. 파드 생성 및 SA 연결
kubectl run pvviewer --image=redis --serviceaccount=pvviewer
```

#### 4) 검증 명령어
```bash
# SA 및 바인딩 연결 검증
kubectl describe clusterrolebinding pvviewer-role-binding

# 파드 내부 ServiceAccount 적용 여부 jsonpath 추출
kubectl get pod pvviewer -o jsonpath='{.spec.serviceAccountName}'
```

---

### 7.5 Admission Controller & `ImagePolicyWebhook`

#### 1) Admission Controller란? (공항 출입국 보안 검색대)
`kubectl apply` 요청이 들어오면 API 서버가 인증(누구인가)과 권한 검사(RBAC)를 마친 뒤, **실제 데이터베이스(`etcd`)에 저장하기 직전에 마지막으로 통과하는 보안 검색대**입니다.
* 요청 내용을 자동으로 수정(**Mutating**, 예: 기본값 채워주기)하거나, 보안 정책에 어긋나면 입구에서 거부(**Validating**)합니다.

---

#### 2) `ImagePolicyWebhook`과 `defaultAllow` 동작 원리
파드가 생성되기 직전, 컨테이너 이미지가 안전한지 외부 보안 스캐너 서버(Webhook)에 질의하여 허가(Allow)될 때만 생성을 통과시키는 플러그인입니다.

| 설정 (`imagepolicy-conf.yaml`) | 동작 방식 | 설명 |
| :--- | :--- | :--- |
| **`defaultAllow: true`** | **fail-open** (장애 시 허용) | 외부 웹훅 서버가 죽거나 응답하지 못할 때, 모든 파드 생성을 **일단 허용**함 (보안 취약) |
| **`defaultAllow: false`** | **fail-closed** (장애 시 차단) | 외부 웹훅 서버가 응답하지 못할 때, 모든 파드 생성을 **무조건 거부**함 (보안 표준) |

---

#### 3) 설정 파일 3총사 구조 (`/etc/kubernetes/imgvalidation/`)
1. **`admission-configuration.yaml`**: API 서버가 읽는 최상위 Admission 설정 (`imagepolicy-conf.yaml` 경로 연결).
2. **`imagepolicy-conf.yaml`**: `ImagePolicyWebhook` 세부 설정 (`kubeconf.yaml` 연결 및 `defaultAllow: false` 설정).
3. **`kubeconf.yaml`**: 외부 웹훅 서버 엔드포인트 주소 및 인증서 연결 (`server: https://image-checker-webhook.default.svc:1323/image_policy`).

---

#### 4) `kube-apiserver`에 플러그인 활성화 및 폴더 마운트 절차

`kube-apiserver`는 Static Pod이므로 `/etc/kubernetes/manifests/kube-apiserver.yaml`을 직접 편집합니다. (백업은 반드시 `/root/` 등 외부 폴더에 저장)

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

##### (1) `spec.containers[0].command`에 플래그 2개 설정
```yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml
```

##### (2) `volumeMounts` 및 `volumes` 마운트 추가
`kube-apiserver` 컨테이너 내부에서 호스트의 `/etc/kubernetes/imgvalidation` 폴더를 읽을 수 있도록 볼륨을 연결합니다:
```yaml
# containers[0].volumeMounts 아래 추가
    - mountPath: /etc/kubernetes/imgvalidation
      name: imgvalidation
      readOnly: true

# spec.volumes 아래 추가
  - hostPath:
      path: /etc/kubernetes/imgvalidation
      type: DirectoryOrCreate
    name: imgvalidation
```

##### (3) 재시작 확인 (20~40초 대기)
```bash
kubectl get nodes
```
API 서버가 정상 응답하면 설정 반영이 완료된 것입니다.

---

### 7.6 PKI 인증서 구조, `openssl` 조회 & Static Pod 인증서 트러블슈팅

#### 0) 노베이스 핵심 개념 4가지 (외우지 않고 이해하기)
* **CA (Certificate Authority) = 구청/외교부 (신분증 발급 기관)**: 아무나 신분증을 위조하지 못하게 도장(`ca.crt`)을 찍어 신분증을 발급해 주는 대장 기관. 쿠버네티스에는 **기본 CA(`/etc/kubernetes/pki/ca.crt`)**와 **`etcd` 전용 CA(`/etc/kubernetes/pki/etcd/ca.crt`)** 2개가 있음.
* **CN (Common Name) = 신분증에 적힌 "이름"**:
  * `Issuer: CN = ...` ➔ 발급해 준 구청 이름 (`kubernetes`, `etcd-ca`)
  * `Subject: CN = ...` ➔ 신분증 실제 주인 이름 (`kube-apiserver`, `controlplane`)
* **`openssl` = 신분증 판독기(뷰어)**: 암호문(`MIID...`)으로 적힌 `.crt` 파일을 사람 글자로 번역해서 열어주는 도구 (`openssl x509 -in <경로> -text -noout`).
* **폴더 2개만 기억하면 됨**:
  1. `/etc/kubernetes/manifests/`: **부품 설계도 폴더** (`kube-apiserver.yaml`, `etcd.yaml` 등). "어느 인증서 파일을 쓰지?" 궁금하면 여기 `.yaml`을 열면 다 적혀 있음.
  2. `/etc/kubernetes/pki/`: **신분증 금고 폴더**. 실제 `.crt`, `.key` 파일들이 통신하는 짝(커플)마다 따로 들어있음.

#### 1) `/etc/kubernetes/pki/` 폴더와 파일 이름 읽는 법
* **PKI (Public Key Infrastructure)**: 클러스터 내부 부품(`apiserver`, `etcd`, `kubelet`)이 서로 HTTPS 신분증 검사를 할 때 쓰는 **인증서(`.crt`)와 비밀키(`.key`) 보관함**.
* **확장자 구분**: 문제에서 **Certificate(인증서)**를 물으면 **`.crt`**, **Key(비밀키)**를 물으면 **`.key`**.
* **이름 패턴 (`누가-상대방-client`)**:
  | 파일 경로 | 용도 | 확인 위치 (`manifests/*.yaml`) |
  | :--- | :--- | :--- |
  | `/etc/kubernetes/pki/apiserver.crt` | `apiserver` 본인의 서버 신분증 | `kube-apiserver.yaml` (`--tls-cert-file`) |
  | `/etc/kubernetes/pki/apiserver-etcd-client.crt` | `apiserver`가 `etcd`에 손님으로 들어갈 때 쓰는 출입증 | `kube-apiserver.yaml` (`--etcd-certfile`) |
  | `/etc/kubernetes/pki/apiserver-kubelet-client.key` | `apiserver`가 `kubelet`에 명령할 때 쓰는 비밀키 | `kube-apiserver.yaml` (`--kubelet-client-key`) |
  | `/etc/kubernetes/pki/ca.crt` | 쿠버네티스 기본 CA 루트 인증서 (보통 10년) | `kube-apiserver.yaml` (`--client-ca-file`) |
  | `/etc/kubernetes/pki/etcd/server.crt` | `etcd` 본인의 서버 신분증 | `etcd.yaml` (`--cert-file`) |
  | `/etc/kubernetes/pki/etcd/ca.crt` | **`etcd` 전용 CA 루트 인증서** (`apiserver`용과 별도!) | `etcd.yaml` (`--trusted-ca-file`) / `kube-apiserver.yaml` (`--etcd-cafile`) |
  | `/etc/kubernetes/pki/etcd/peer.crt` | 마스터가 여러 대일 때 **`etcd` 서버끼리만** 통신하는 뒷문(`2380`)용 | `etcd.yaml` (`--peer-cert-file`) |

#### 2) `openssl x509` 로 신분증 내용 까보기
```bash
# 전체 내용 보기 (-text: 사람 글자로 풀기, -noout: 밑의 긴 암호문 원문 생략)
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout

# 발급자(Issuer)와 주인(Subject)만 보기
openssl x509 -in /etc/kubernetes/pki/etcd/server.crt -text -noout | grep -E "Issuer:|Subject:"

# 발급일 / 만료일만 딱 보기
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -dates -noout
```
* **`Issuer`**: 이 신분증을 발급해 준 CA 기관 (예: `kubernetes`, `etcd-ca`).
* **`Subject` (`CN`)**: 이 신분증의 실제 주인 (예: `kube-apiserver`, `controlplane`).
* **`X509v3 Subject Alternative Name (SAN)`**: 이 서버를 부를 수 있는 모든 별명(DNS)과 IP 목록 (`controlplane`, `kubernetes`, `172.20.0.1` 등). 여기에 없는 별명으로 접속하면 인증서 에러가 발생함.
* **유효기간**: 일반 서버 인증서(`apiserver.crt` 등)는 **1년**, 루트 CA(`ca.crt`)는 **10년**.

#### 3) `kubectl` 먹통 시 `crictl` & 로그 파일로 장애 진단하기
`etcd`나 `kube-apiserver`가 죽으면 `kubectl` 자체를 쓸 수 없으므로, 노드에서 직접 컨테이너 런타임(`containerd`)을 조회해야 합니다:
```bash
# 1. 죽어있는 컨테이너 ID 확인 (맨 왼쪽 컬럼)
crictl ps -a | grep -E "etcd|apiserver"
crictl logs <컨테이너ID>

# 2. 컨테이너가 계속 교체되어 ID가 바뀔 때는 로그 파일 직접 열기
tail -n 20 /var/log/pods/kube-system_etcd-controlplane_*/etcd/*.log
tail -n 20 /var/log/pods/kube-system_kube-apiserver-controlplane_*/kube-apiserver/*.log
```
* **대표 에러 2가지**:
  1. `no such file or directory`: `manifests/*.yaml` 안에 인증서 파일명이 오타 난 경우 (예: `server-certificate.crt` ➔ `server.crt`).
  2. `x509: certificate signed by unknown authority`: 잘못된 CA 파일을 지정한 경우 (예: `kube-apiserver.yaml`의 `--etcd-cafile`이 `/etc/kubernetes/pki/ca.crt`로 되어 있으면 `/etc/kubernetes/pki/etcd/ca.crt`로 복구).
* **주의**: `/etc/kubernetes/manifests/` 폴더 안에는 절대 백업 파일(`.bak` 등)을 남기지 말 것 (`kubelet`이 전부 실행하려 함).

---

### 7.7 CSR(`CertificateSigningRequest`), `kubeconfig` 원격 접속 & 노드 합류 구조

#### 1) 왜 유저와 CSR을 따로 만드나요?
* 마스터(`controlplane`) 서버 안에는 이미 최고 관리자 마스터키(`/etc/kubernetes/admin.conf`)가 들어 있어 `ssh` 접속 시 바로 `kubectl`이 동작합니다.
* 하지만 실무에서는 보안을 위해 직원들에게 마스터 서버 `ssh` 비밀번호나 마스터키를 주지 않고, **각자 노트북에서 `kubectl`로 원격 접속**하게 합니다.
* 쿠버네티스에는 `useradd` 명령이 없으므로, **CA가 서명한 개인 인증서(`.crt`, `CN=<유저명>`) = 유저 신분증**입니다.

#### 2) CSR 생성 ➔ 승인 / 거절 / 삭제 명령어
* **시험장 정석 작성법**: `kubectl create csr` 명령이 없으므로 공식 문서(`CertificateSigningRequest`)에서 YAML 틀을 복사한 뒤 `request:`에 base64 한 줄 값을 채워 넣습니다.
  ```bash
  # 줄바꿈 없는 한 줄 base64 인코딩
  cat /root/akshay.csr | base64 | tr -d "\n"
  # 또는
  base64 -w 0 /root/akshay.csr
  ```
  ```yaml
  apiVersion: certificates.k8s.io/v1
  kind: CertificateSigningRequest
  metadata:
    name: akshay
  spec:
    request: <한 줄로 인코딩한 base64 문자열>
    signerName: kubernetes.io/kube-apiserver-client
    usages:
    - client auth
  ```
* **관리 명령어**:
  ```bash
  kubectl get csr                          # 목록 및 상태(Pending / Approved,Issued / Denied) 확인
  kubectl get csr <이름> -o yaml           # 요청자(spec.username) 및 권한 그룹(spec.groups) 확인
  kubectl certificate approve <이름>       # 정상 요청 승인 ➔ 인증서 발급(Issued)
  kubectl certificate deny <이름>          # 수상한 요청(예: system:masters 포함) 거절
  kubectl delete csr <이름>                # CSR 오브젝트 삭제
  ```

#### 3) 개인 노트북 원격 접속(`kubeconfig`) & 마스터가 워커를 아는 원리
* **`kubeconfig` (`~/.kube/config`)**: 개인 노트북에서 `ssh` 없이 `kubectl`을 쓸 때 필요한 설정 파일 1개. 안에는 딱 3가지가 들어있습니다:
  1. **`server: https://<마스터_IP>:6443`**: 찾아갈 **마스터 노드(`kube-apiserver`) 주소 1개**만 적음 (워커 노드 9대가 있어도 워커 IP는 적지 않음 / HA 클러스터면 로드밸런서 대표 IP 1개).
  2. **`certificate-authority-data`**: 클러스터 CA(`ca.crt`).
  3. **`client-certificate-data` / `client-key-data`**: CSR로 발급받은 개인 출입증과 비밀키.
* **마스터가 워커 노드 존재를 아는 이유**:
  * 클러스터 구축 시 각 워커 노드에서 `kubeadm join <마스터_IP>:6443 --token ...`을 실행해 마스터에 일꾼으로 등록합니다.
  * 이후 각 워커의 `kubelet`은 마스터에게 주기적으로 생존 보고(Heartbeat)를 보내며, `kubelet` 역시 마스터와 통신하기 위해 노드 전용 CSR(`system:node:<노드명>`)을 발급받아 사용합니다.

#### 4) `kubeconfig` 파일 4가지 구성 요소 & `kubectl config` 조회/전환
* **기본 경로**: `$HOME/.kube/config` (root 계정이면 `/root/.kube/config`).
* **`kubectl config view` 출력 해독** (`DATA+OMITTED`는 보안상 암호문을 가린 것 / `cat`과 달리 알파벳 순 정렬되어 `current-context`가 중간에 보임):
  1. **`clusters:` (목적지 서버 목록)**: `- cluster:` 개수가 곧 정의된 클러스터 개수 (각 서버 IP/도메인 + CA 도장).
  2. **`users:` (내 신분증 목록)**: `- name:` 개수가 곧 정의된 유저 개수 (`client-certificate` `.crt` = 공개 신분증, `client-key` `.key` = 비밀 열쇠).
  3. **`contexts:` (즐겨찾기 조합)**: `[cluster(서버) + user(유저) + namespace(선택)]`를 한 세트로 묶은 프로필 (예: `research`).
  4. **`current-context:` (현재 선택된 스위치)**: 여러 즐겨찾기 중 지금 `kubectl`을 쳤을 때 실제로 접속할 대상 1개.
* **별도 `kubeconfig` 파일 다룰 때 (기본 `~/.kube/config` 건드리지 않기)**:
  ```bash
  kubectl config view --kubeconfig=/root/my-kube-config                  # 파일 내용 요약 보기
  kubectl config get-contexts --kubeconfig=/root/my-kube-config          # 컨텍스트 목록만 표로 보기
  kubectl config use-context <이름> --kubeconfig=/root/my-kube-config    # 스위치 전환 (--kubeconfig 위치는 앞/뒤 무관)
  kubectl config current-context --kubeconfig=/root/my-kube-config       # 현재 선택된 컨텍스트만 확인
  ```
* **`KUBECONFIG` 환경변수로 기본 파일 영구 변경 (원본 `~/.kube/config` 보존)**:
  ```bash
  echo 'export KUBECONFIG=/root/my-kube-config' >> ~/.bashrc   # 반드시 >>(이어쓰기) 사용
  source ~/.bashrc                                             # 현재 세션 즉시 반영
  ```
* **트러블슈팅 (`kubectl get pods` 실패 시)**: `kubeconfig` 안의 `client-certificate` / `client-key` 경로가 실제 `/etc/kubernetes/pki/users/<유저명>/` 폴더의 파일명과 일치하는지 확인 (예: `developer-user.crt` 오타 ➔ `dev-user.crt`).

---

## Part 8. 클러스터 운영, 유지보수, 업그레이드 & ETCD 백업/복구

### 8.1 쿠버네티스 생태계(CNCF) 핵심 플러그인 및 도구 분류 체계

쿠버네티스 순정 상태는 빈 껍데기와 같습니다. 실제로 상용 환경을 구성하려면 각 기능 영역별로 플러그인(애드온)을 설치하여 조립해야 합니다.

#### 1) 기능 영역별 분류 총괄표

| 영역 | 공식 인터페이스 명칭 | 대표 도구 | 역할 요약 | 실무 필수도 |
| :--- | :--- | :--- | :--- | :---: |
| **네트워크** | **CNI** (Container Network Interface) | Calico, Flannel, Cilium, AWS VPC CNI | 파드에 가상 사설 IP를 부여하고 파드 간 통신 터널 개통 | **필수 (없으면 통신 불가)** |
| **스토리지** | **CSI** (Container Storage Interface) | Longhorn, AWS EBS CSI, NFS Provisioner | 외장 디스크를 동적으로 생성하여 파드에 연결 | **필수 (DB/상태 저장용)** |
| **외부 진입** | **Ingress Controller** | Ingress-Nginx, Traefik, Envoy | 단일 IP로 들어오는 도메인(L7)을 파드별로 분배 | **필수 (웹 서비스 노출용)** |
| **패키지 관리**| - | Helm, Kustomize | 수십 개의 YAML을 묶어서 원클릭 설치 및 버전 관리 | **필수 (배포 표준)** |
| **지속적 통합**| **CI** (Continuous Integration) | Jenkins, GitHub Actions, GitLab CI | 소스코드 빌드, 테스트, 도커 이미지 생성 및 저장소 푸시 | 환경별 선택 |
| **지속적 배포**| **CD / GitOps** | ArgoCD, FluxCD | Git의 YAML 변경 사항을 감지하여 클러스터에 자동 반영 | **실무 준필수** |
| **지표 모니터링**| - | Prometheus, Grafana | CPU/메모리/네트워크 지표 수집 및 시각화 대시보드 | **필수 (운영 감시용)** |
| **로그 수집** | - | Loki + Promtail, Fluent Bit, OpenTelemetry | 파드 콘솔 출력 로그 수집 및 검색 | **필수 (장애 추적용)** |
| **서비스 메시**| **Service Mesh** | Istio, Linkerd, Cilium Mesh | 파드 간 통신 암호화(mTLS), 트래픽 라우팅, 분산 추적 | 고급 (대규모 환경) |
| **보안/인증서**| - | Cert-Manager, Kyverno, Falco | 무료 HTTPS(Let's Encrypt) 자동 갱신 및 보안 규칙 강제 | 준필수 |
| **오토스케일러**| - | HPA, KEDA, Karpenter | 트래픽 부하에 따라 파드 및 노드 자동 증설 | 실무 준필수 |

---

#### 2) 세부 영역별 도구 상세 비교

##### (1) CNI (네트워크 플러그인)
쿠버네티스를 깔면 파드끼리 통신하는 랜선(가상 인터페이스)이 없습니다. CNI를 깔아야 파드에 `10.244.x.x` 같은 IP가 나옵니다.
* **Flannel**: 가장 단순함. 패킷만 전달하며 네트워크 보안 정책(NetworkPolicy) 기능 없음.
* **Calico**: 실무 표준. 강력한 방화벽 규칙(NetworkPolicy) 지원. iptables 기반.
* **Cilium**: 차세대 표준. eBPF 기반 초고속 패킷 처리, 저부하 서비스 메시 및 관측 기능 통합.

##### (2) Ingress Controller (외부 진입 라우터)
쿠버네티스의 `Ingress` 리소스는 단순한 규칙(껍데기)일 뿐이며, 실제로 트래픽을 처리하는 소프트웨어 엔진이 백그라운드에 떠 있어야 합니다.
* **Ingress-Nginx**: 가장 대중적이며 레퍼런스가 많음.
* **Traefik**: 마이크로서비스 동적 설정 변경에 특화.
* **AWS Load Balancer Controller**: 클라우드(AWS ALB/NLB)를 쿠버네티스 Ingress와 1:1로 직접 연동.

##### (3) CSI (영구 스토리지 플러그인)
파드가 죽어도 데이터가 보존되도록 클러스터 외부 디스크를 마운트해 주는 드라이버입니다.
* **NFS Subdir External Provisioner**: 사내 NAS(NFS 서버)를 PVC로 자동 발급.
* **Longhorn**: 클라우드가 없는 온프레미스/베어메탈 노드의 로컬 디스크들을 묶어 분산 외장하드로 만들어줌.
* **AWS EBS / GCP PD CSI**: 클라우드의 블록 스토리지를 파드에 자동 부착.

##### (4) CI / CD 및 GitOps (빌드/배포 자동화)
* **CI (Jenkins / GitHub Actions)**: "자바/파이썬 소스코드를 컴파일해서 `myapp:v1.0` 도커 이미지로 만들어 도커허브에 올린다."
* **CD (ArgoCD)**: "깃허브에 있는 `deployment.yaml` 파일의 이미지 버전을 v1.0으로 수정하면, 아르고가 이를 감지하여 실제 쿠버네티스에 `kubectl apply`를 자동으로 실행해 준다."

##### (5) Observability (모니터링 & 로깅)
* **Prometheus**: 시계열 메트릭(숫자 데이터)을 주기적으로 파드에서 당겨와(Pull) 저장.
* **Grafana**: 프로메테우스가 모은 숫자를 그래프와 차트로 보여주는 시각화 웹 UI.
* **Loki**: 로그를 텍스트 전체 인덱싱하지 않고 라벨 기반으로 가볍게 저장하여 그라파나와 연동.
* **Jaeger**: 마이크로서비스 간에 사용자 요청이 어느 서비스에서 몇 밀리초 지연되었는지 추적(분산 트레이싱).

##### (6) 보안 및 유틸리티
* **Cert-Manager**: `Let's Encrypt` 무료 SSL 인증서를 자동 발급받고 90일마다 만료 전에 자동 갱신.
* **Karpenter**: 노드가 부족할 때 AWS EC2 인스턴스를 수 초 만에 가장 저렴한 사양으로 자동 프로비저닝.

---

### 8.2 클러스터 노드 유지보수 (`cordon`, `drain`, `uncordon`)

서버 OS 업그레이드, 재부팅 또는 하드웨어 점검 시 파드 중단 없이 안전하게 노드를 비우고 복구하는 3대 명령어입니다.

#### 1) 3대 명령어 비교
| 명령어 | 노드 상태 (`kubectl get nodes`) | 신규 파드 진입 | 기존 파드 처리 | 용도 |
| :--- | :--- | :---: | :--- | :--- |
| **`kubectl cordon <노드>`** | `Ready,SchedulingDisabled` | 차단 | **유지 (안 쫓아냄)** | 새 파드만 못 들어오게 막을 때 |
| **`kubectl drain <노드> --ignore-daemonsets`** | `Ready,SchedulingDisabled` | 차단 | **종료 후 다른 노드로 대피 (`Evict`)** | 노드를 완전히 비우고 점검/재부팅할 때 |
| **`kubectl uncordon <노드>`** | `Ready` | 허용 | 유지 | 점검 완료 후 다시 파드를 받을 수 있게 열 때 |

---

#### 2) `drain` 동작 원리 및 주의 옵션
* **대피 원리**: 파드가 살아있는 채로 순간이동하는 것이 아니라, `drain`이 기존 파드를 안전하게 종료(`Evict`)시키면 부모(`Deployment`/`ReplicaSet`)가 이를 감지해 출입 금지(`SchedulingDisabled`)가 아닌 다른 정상 노드에 새 파드를 즉시 재생성합니다.
* **`--ignore-daemonsets` 필수 이유**: `kube-proxy`, `flannel` 같은 `DaemonSet` 파드는 모든 노드에 1개씩 꼭 존재해야 하므로 일반 대피가 불가능합니다. 이 옵션을 주지 않으면 `drain`이 오류를 내며 중단됩니다.
* **단독 파드(`Pod`) 주의**: `Deployment` 없이 단독으로 띄운 파드는 재생성해 줄 부모가 없으므로 `drain` 시 영구 삭제됩니다. (강제 삭제 허용 시 `--force` 옵션 필요)

```bash
# 1. 노드 위치 확인
kubectl get pods -o wide

# 2. 노드 비우기 및 진입 차단
kubectl drain node01 --ignore-daemonsets

# 3. 점검 완료 후 노드 다시 열기
kubectl uncordon node01
```

---

#### 3) 실전 트러블슈팅 및 상황별 선택 기준

* **마스터 노드(`controlplane`)에도 일반 파드가 배치되는 이유 확인**:
  ```bash
  kubectl describe node controlplane | grep -i taint
  # Taints: <none> 이면 마스터 테인트가 해제되어 있어 일반 파드도 배치됨
  ```
* **단독 파드(`hr-app`)가 있을 때 `drain` 실패 원인**:
  ```text
  error: unable to drain node "node01" due to error: cannot delete Pods that declare no controller (use --force to override): default/hr-app
  ```
  * 부모 컨트롤러(`Deployment`/`ReplicaSet`)가 없는 단독 파드는 `drain` 시 자동 복구되지 않고 영구 삭제(`will be lost forever`)되므로 쿠버네티스가 안전을 위해 중단시킵니다.
  * 정말 삭제해도 무방할 때만 `--force`를 추가합니다: `kubectl drain node01 --ignore-daemonsets --force`
* **기존 파드(`hr-app`)는 살려둔 채 신규 파드만 막고 싶을 때**:
  * `drain` 대신 `kubectl cordon node01`만 실행하여 기존 파드는 유지하고 추가 스케줄링만 차단합니다.

---

### 8.3 쿠버네티스 클러스터 구조 & `kubeadm` 업그레이드 원리

#### 1) 클러스터(Cluster)의 기본 구조
* **클러스터**: 여러 대의 리눅스 서버를 1개의 거대한 시스템처럼 묶어 운영하는 단위.
  * **컨트롤 플레인 (`controlplane`, 지휘본부)**: `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`가 실행되는 마스터 노드.
  * **워커 노드 (`node01`, `node02`, 작업장)**: 실제 애플리케이션 파드(`nginx`, `db` 등)가 실행되는 일꾼 노드.

---

#### 2) `kubectl` vs `kubeadm` 역할 구분
| 도구 | 역할 | 주요 작업 |
| :--- | :--- | :--- |
| **`kubectl`** | 클러스터 내부 **리소스 조종 리모컨** | 파드/서비스 생성, 로그 확인, 스케일링 |
| **`kubeadm`** | 클러스터 자체를 **설치·합류·업그레이드하는 건축 도구** | 클러스터 최초 생성(`init`), 워커 노드 합류(`join`), 버전 업그레이드(`upgrade`) |

* 빈 리눅스 서버에 `apt install kubelet kubeadm kubectl`만 설치해서는 클러스터가 동작하지 않습니다. 마스터에서 **`kubeadm init`**으로 인증서와 컨트롤 플레인을 생성하고, 워커 노드에서 **`kubeadm join`**을 실행해야 비로소 클러스터가 완성됩니다.

---

#### 3) `kubeadm upgrade plan` 출력 해독 기준
실제 버전을 변경하지 않고 업그레이드 가능 버전과 사전 상태를 점검하는 명령어입니다:
1. **`[upgrade/versions]`**: 현재 클러스터 버전(`Cluster version`)과 목표 가능 버전(`Target version: v1.36.7`) 확인.
2. **`Components that must be upgraded manually...`**: `kubeadm`이 자동으로 올려주지 못하는 항목(**`kubelet`**) 목록 ➔ 나중에 `apt`로 직접 수동 업그레이드 필요.
3. **`Upgrade to the latest version...`**: `kubeadm upgrade apply` 실행 시 자동으로 올라가는 컨트롤 플레인 부품(`apiserver`, `controller-manager`, `scheduler`, `kube-proxy`, `CoreDNS`, `etcd`) 목록.
4. **`MANUAL UPGRADE REQUIRED`**: `no`로 표시되면 설정 파일 포맷 수동 변경 없이 바로 진행 가능.

---

#### 4) 클러스터 업그레이드 전체 실전 절차 (`v1.36` ➔ `v1.37`)

##### (1) 1단계: Controlplane (마스터 노드) 업그레이드
```bash
# 1. 노드 비우기
kubectl drain controlplane --ignore-daemonsets

# 2. apt 저장소를 목표 마이너 버전(v1.37)으로 변경 후 패치 버전 확인
sed -i 's/v1.36/v1.37/g' /etc/apt/sources.list.d/kubernetes.list
apt-get update
apt-cache madison kubeadm | head -n 5    # 예: 1.37.3-1.1 확인

# 3. kubeadm 도구 먼저 업그레이드 (hold 해제 -> 설치 -> 다시 hold)
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.37.3-1.1
apt-mark hold kubeadm

# 4. 컨트롤 플레인 Static Pod 및 인증서 업그레이드 (패키지 뒤 -1.1 빼고 v 붙임)
kubeadm upgrade plan
kubeadm upgrade apply v1.37.3

# 5. kubelet & kubectl 업그레이드 후 재시작
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.37.3-1.1 kubectl=1.37.3-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet

# 6. 노드 스케줄링 복구
kubectl uncordon controlplane
```
* **트러블슈팅**: `kubelet` 재시작 후 `NotReady`이며 `journalctl -u kubelet`에 `unknown flag: --pod-infra-container-image`가 뜨면, `/var/lib/kubelet/kubeadm-flags.env`에서 해당 플래그를 지우고 `systemctl restart kubelet`을 다시 실행합니다.

##### (2) 2단계: Worker Node (`node01`) 업그레이드
* 마스터(`controlplane`)에서 `kubectl drain node01 --ignore-daemonsets`로 비운 뒤 `ssh node01` 접속.
* 저장소 변경(`v1.36` ➔ `v1.37`), `kubeadm` 설치까지는 동일하나, **업그레이드 명령어는 `apply`가 아니라 `kubeadm upgrade node`**를 실행합니다.
* 이후 `kubelet`, `kubectl` 업그레이드 및 `systemctl restart kubelet` 후 `exit`로 복귀하여 `kubectl uncordon node01`로 마무리합니다.

---

#### 5) 명령어 하나하나 상세 해부 (왜 치는가 / 무슨 뜻인가)

##### 0단계. 노드 비우기 (`drain`)
```bash
kubectl drain controlplane --ignore-daemonsets
```
* **역할**: 공사할 노드에 새 파드가 못 들어오게 막고(`cordon`), 기존 파드들을 다른 노드로 대피(`evict`)시킵니다.
* `--ignore-daemonsets`: `kube-proxy`, `kube-flannel`처럼 모든 노드에 반드시 1개씩 떠 있어야 하는 DaemonSet 파드는 쫓아낼 수 없으므로 에러 내지 말고 건너뛰라는 옵션입니다.

##### 1단계. 패키지 저장소 주소 변경 & 설치 가능 버전 조회
```bash
sed -i 's#/v1.36/#/v1.37/#' /etc/apt/sources.list.d/kubernetes.list
apt-get update
apt-cache madison kubeadm
```
* `sed -i 's#/v1.36/#/v1.37/#' ...`: 리눅스 `apt`가 패키지를 내려받는 주소 파일(`/etc/apt/sources.list.d/kubernetes.list`) 안의 `/v1.36/`을 `/v1.37/`로 직접 수정(`-i`, in-place)합니다. 쿠버네티스 공식 저장소는 마이너 버전별로 폴더가 나뉘어 있어서 주소를 안 바꾸면 `1.37` 패키지가 아예 검색되지 않습니다. (구분자로 `/` 대신 `#`를 쓴 이유는 경로 안에 `/`가 들어가기 때문입니다.)
* `apt-get update`: 방금 바꾼 `v1.37` 저장소 서버에 접속해 최신 패키지 목록(인덱스)을 로컬로 새로 받아옵니다.
* `apt-cache madison kubeadm`: 받아온 목록에서 `kubeadm`으로 설치 가능한 정확한 패키지 버전 문자열(예: `1.37.3-1.1`)을 확인합니다. 뒤의 `-1.1`은 쿠버네티스 버전이 아니라 우분투/데비안 패키지 빌드 리비전 번호입니다.

##### 2단계. `kubeadm` 먼저 업그레이드
```bash
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.37.3-1.1
apt-mark hold kubeadm
kubeadm version
```
* **왜 `kubeadm`부터 올리는가?**: 업그레이드 공사를 지휘하는 도구(`kubeadm`) 자체가 `v1.37`을 알아야 컨트롤 플레인을 `v1.37`로 올릴 수 있기 때문입니다.
* `apt-mark unhold kubeadm`: 평소 서버 업데이트(`apt upgrade`) 시 쿠버네티스 버전이 의도치 않게 올라가 클러스터가 깨지는 것을 막기 위해 패키지가 잠금(`hold`) 상태입니다. 먼저 잠금을 풀어야(`unhold`) 설치가 됩니다.
* `apt-get install -y kubeadm=1.37.3-1.1`: `kubeadm`만 정확히 `1.37.3-1.1` 버전으로 설치합니다(`-y`는 확인 질문 자동 승인).
* `apt-mark hold kubeadm`: 설치 직후 실수로 다시 버전이 바뀌지 않도록 재잠금(`hold`)합니다.
* `kubeadm version`: 실제로 `v1.37.3`으로 올라갔는지 확인합니다.

##### 3단계. 컨트롤 플레인 본체 업그레이드 (`kubeadm upgrade`)
```bash
kubeadm upgrade plan
kubeadm upgrade apply v1.37.3
```
* `kubeadm upgrade plan`: 실제로 변경하기 전에 사전 점검(preflight)을 수행하고, 어떤 컴포넌트가 몇 버전으로 올라갈지 미리보기 표를 띄웁니다.
* `kubeadm upgrade apply v1.37.3`: **주의 — `apt` 명령어가 아니므로 `-1.1`을 빼고 쿠버네티스 버전(`v1.37.3`)만 적습니다.**
  * 내부 동작 순서: `etcd` ➔ `kube-apiserver` ➔ `kube-controller-manager` ➔ `kube-scheduler` 순으로 새 이미지를 받아오고, 인증서를 갱신한 뒤, `/etc/kubernetes/manifests/*.yaml` 파일을 새 버전으로 덮어써 Static Pod를 하나씩 재시작합니다.
  * 마지막에 `CoreDNS`, `kube-proxy` 애드온과 `kubeadm-config`, `kubelet-config` ConfigMap까지 갱신하고 `[upgrade] SUCCESS!`를 출력합니다.

##### 4단계. `kubelet` & `kubectl` 업그레이드 및 서비스 재시작
```bash
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.37.3-1.1 kubectl=1.37.3-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet
```
* `unhold` ➔ `install` ➔ `hold`: `kubeadm`과 동일하게 잠금을 풀고 `1.37.3-1.1`을 설치한 뒤 다시 잠급니다.
* `systemctl daemon-reload`: `kubelet`은 파드가 아니라 **리눅스 OS의 일반 시스템 서비스(데몬)**로 실행됩니다. 새 패키지 설치로 바뀐 `.service` 설정 파일을 리눅스 `systemd`가 다시 읽도록 지시합니다.
* `systemctl restart kubelet`: 새 버전의 `kubelet` 프로세스를 재시작해 실제 적용합니다.

##### 5단계. 확인 및 스케줄링 복구 (`uncordon`)
```bash
kubectl get nodes
kubectl uncordon controlplane
```
* `kubectl get nodes`: `controlplane`의 `VERSION`이 `v1.37.3`으로 바뀌었는지 확인합니다. (API 서버가 재시작된 직후에는 1분 정도 연결 거부될 수 있으니 잠시 후 다시 실행)
* `kubectl uncordon controlplane`: 0단계 `drain`으로 걸렸던 `SchedulingDisabled`를 해제해 다시 파드가 배치될 수 있는 `Ready` 상태로 되돌립니다.

##### 6단계. 워커 노드(`node01`)에서 달라지는 점
* 마스터에서 `kubectl drain node01 --ignore-daemonsets`로 비운 뒤 `ssh node01`로 접속합니다.
* 저장소 변경, `kubeadm` 설치까지는 완전히 같지만, 워커 노드에는 컨트롤 플레인(`apiserver`, `etcd` 등)이 없으므로 `kubeadm upgrade apply` 대신 **`kubeadm upgrade node`**를 실행합니다(워커 노드의 로컬 `kubelet` 설정만 갱신).
* 이후 `kubelet`, `kubectl` 설치 및 `systemctl daemon-reload && systemctl restart kubelet`을 마치고 `exit`로 나와 마스터에서 `kubectl uncordon node01`을 실행합니다.

---

#### 6) 노베이스용 핵심 요약 (`apt` 3형제 & 전체 4줄 스토리)

##### (1) `apt-get` vs `apt-cache` vs `apt-mark` 차이
우분투/데비안 리눅스의 **앱스토어(`apt`) 도구 3형제**입니다:
| 명령어 | 역할 | 예시 |
| :--- | :--- | :--- |
| **`apt-get`** | 설치·삭제·목록 새로고침 담당 | `apt-get update` (목록 새로고침), `apt-get install` (설치) |
| **`apt-cache`** | 검색·조회 담당 | `apt-cache madison kubeadm` (설치 가능한 버전 조회) |
| **`apt-mark`** | 상태 표시(자물쇠/꼬리표) 담당 | `apt-mark hold` (자동 업데이트 금지), `apt-mark unhold` (잠금 해제) |

##### (2) 왜 `hold`(잠금)를 거나요?
* 서버 관리자가 일반 보안 패치로 `apt-get upgrade`를 돌릴 때, `kubelet`/`kubeadm`/`kubectl`이 **혼자 멋대로 최신 버전으로 올라가면 순서가 어긋나 클러스터가 깨집니다.**
* 그래서 평소엔 `hold`로 자물쇠를 채워두고, 직접 업그레이드할 때만 `unhold`로 잠깐 풀고 설치한 뒤 다시 `hold`로 잠급니다.

##### (3) 클러스터 업그레이드 4줄 요약 (식당 리모델링 비유)
1. **손님 대피 (`drain`)**: 공사 중 사고 나지 않게 새 파드 막고 기존 파드 내보내기.
2. **1.37 창고 연결 (`sed` + `apt-get update`)**: 앱스토어 주소를 `v1.36`에서 `v1.37`로 바꾸고 목록 새로고침.
3. **장비 교체 (`kubeadm` ➔ 본체 ➔ `kubelet`)**:
   * 공사 도구(`kubeadm`) 먼저 `1.37`로 설치
   * 도구로 본체 업그레이드 (마스터는 `apply v1.37.3`, 워커는 `node`)
   * 노드 일꾼(`kubelet`) `1.37`로 설치 후 재시작(`systemctl restart kubelet`)
4. **영업 재개 (`uncordon`)**: 공사 끝났으니 다시 파드 들어오게 문 열기.

---

### 8.4 ETCD 백업 & 복구 (`snapshot save` / `snapshot restore`)

#### 1) `etcd`란 무엇이고 왜 백업하나?
* **`etcd`**: 쿠버네티스 클러스터의 **유일한 기억장치(데이터베이스)**. 우리가 만든 Pod, Deployment, Service, Secret 등 모든 정보가 저장됩니다.
* 클러스터 장애나 실수로 리소스가 삭제되었을 때, **`etcd` 스냅샷 백업 파일** 하나로 사고 직전 상태로 클러스터 전체를 되돌릴 수 있습니다.

---

#### 2) `etcd` 정보 확인하는 법 (`describe` 출력 해독)
```bash
kubectl describe pod etcd-controlplane -n kube-system
```
* **버전 확인**: `Image:` 줄에서 확인 (`registry.k8s.io/etcd:3.7.0-0` ➔ **`3.7.0-0`**). (`kubectl exec -n kube-system etcd-controlplane -- etcd --version`으로도 확인 가능)
* **접속 주소 확인**: `--listen-client-urls=https://127.0.0.1:2379,...` ➔ 로컬(`controlplane`)에서 접속하는 정문 주소는 **`https://127.0.0.1:2379`**.

---

#### 3) `etcd` 인증서 3종 세트 (`ca.crt`, `server.crt`, `server.key`)
`etcd`는 클러스터의 모든 비밀 정보가 담긴 금고이므로 **양방향 HTTPS 인증(신분증 검사)**을 사용합니다:
| 파일 | 비유 | 역할 | `etcd` 옵션 |
| :--- | :--- | :--- | :--- |
| **`ca.crt`** | **정부 인감 / 보증 도장** | 신분증을 발급한 보증 기관(CA)의 도장. 상대방 신분증 위조 여부 검증용 | `--trusted-ca-file` |
| **`server.crt`** | **ETCD 서버 신분증** | 상대방(`apiserver`, `etcdctl`)에게 "나 진짜 `etcd` 맞음"을 보여주는 공개 신분증 | `--cert-file` |
| **`server.key`** | **ETCD 서버 비밀 열쇠** | 신분증이 내 것임을 증명하고 암호를 푸는 비밀키 (외부 비공개) | `--key-file` |

*(참고: `peer.crt`, `peer.key`는 `etcd` 서버가 여러 대일 때 `etcd`끼리 서로 신분을 확인하기 위해 쓰는 별도 신분증/비밀키입니다.)*

---

#### 4) `etcd` 파드 `Command:` 전체 옵션 해부

##### (1) 기본 정보 & 데이터 저장소
* `--name=controlplane`: 이 `etcd` 노드의 이름.
* `--data-dir=/var/lib/etcd`: **실제 `etcd` DB 파일이 호스트 서버 디스크에 저장되는 경로** (복구 시 핵심 경로).
* `--snapshot-count=10000`: 데이터가 10,000건 바뀔 때마다 내부적으로 디스크 스냅샷을 찍어 정리.
* `--feature-gates=InitialCorruptCheck=true`: 시작 시 데이터 손상 여부를 사전 검사.
* `--watch-progress-notify-interval=5s`: 데이터 변화를 감시(`watch`) 중인 클라이언트에게 5초마다 진행 상태 알림.

##### (2) 접속 주소와 포트 (문 3개: `2379` / `2380` / `2381`)
| 포트 | 대상 | 관련 옵션 |
| :--- | :--- | :--- |
| **`2379`** | **클라이언트 정문** (`apiserver`, `etcdctl` 접속용) | `--listen-client-urls` (실제 열어둔 주소)<br>`--advertise-client-urls` (외부에 안내하는 대표 주소) |
| **`2380`** | **ETCD끼리 쓰는 뒷문** (`peer` 간 데이터 복제용) | `--listen-peer-urls`, `--initial-advertise-peer-urls`, `--initial-cluster` |
| **`2381`** | **상태 체크 & 모니터링 전용 문** (`probe` / `metrics`) | `--listen-metrics-urls` |

##### (3) 보안 / 인증서 검사 스위치
* `--cert-file=/etc/kubernetes/pki/etcd/server.crt`: 서버 신분증.
* `--key-file=/etc/kubernetes/pki/etcd/server.key`: 서버 비밀키.
* `--trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt`: 클라이언트 신분증 검증용 CA 도장.
* `--client-cert-auth=true`: 클라이언트 접속 시 신분증 검사를 무조건 강제함.
* `--peer-cert-file`, `--peer-key-file`, `--peer-trusted-ca-file`, `--peer-client-cert-auth=true`: 대상이 클라이언트가 아니라 **다른 `etcd` 서버(`peer`)**일 때 쓰는 동일한 역할의 인증 설정.

---

#### 5) 백업(`snapshot save`) 실전 명령어 & 연결 원리
`describe`로 확인한 주소와 인증서 3개를 그대로 끼워 넣어 스냅샷 파일 1개를 만듭니다:
```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/snapshot-pre-boot.db
```
* **외우지 않는 이유**: CKA 시험 공식 문서(`Operating etcd clusters for Kubernetes`)에 명령어 틀이 그대로 적혀 있고, `--help`로도 조회 가능하며, 경로 4개는 `kubectl describe pod etcd-controlplane -n kube-system` 출력에서 보고 그대로 넣으면 됩니다.

---

#### 6) 복구(`snapshot restore`) 실전 절차 (`kubeadm` Static Pod 기준)
백업 파일(`/opt/snapshot-pre-boot.db`)로 클러스터를 되돌릴 때는 **① `etcd`를 끄고 ➔ ② 새 폴더에 백업을 풀고 ➔ ③ `etcd.yaml`의 폴더 경로를 바꾼 뒤 ➔ ④ 다시 켭니다.**

```bash
# 1. Static Pod인 etcd를 잠시 끄기 (manifests 폴더 밖으로 이동)
mv /etc/kubernetes/manifests/etcd.yaml /tmp/

# 2. 스냅샷 파일을 새 폴더(/var/lib/etcd-from-backup)에 풀기
#    (etcd 3.6/3.7+ 는 etcdutl, 구버전은 etcdctl 사용 / 로컬 작업이라 인증서 불필요)
etcdutl snapshot restore /opt/snapshot-pre-boot.db --data-dir=/var/lib/etcd-from-backup

# 3. etcd.yaml 안에서 기존 데이터 폴더(/var/lib/etcd)를 새 폴더(/var/lib/etcd-from-backup)로 변경
sed -i 's#/var/lib/etcd#/var/lib/etcd-from-backup#g' /tmp/etcd.yaml

# 4. etcd.yaml을 다시 manifests 폴더로 넣기 (kubelet이 감지해 자동 재시작)
mv /tmp/etcd.yaml /etc/kubernetes/manifests/
```
* 20~30초 뒤 `kubectl get all`을 실행하면 백업 시점의 Deployment, Pod, Service가 모두 복구됩니다.

---

#### 7) 복구 과정에서 헷갈리는 핵심 원리 3가지 (Q&A)

1. **앱 파드들이 다 사라졌는데 `etcd`는 살아있었나요?**
   * **네.** `default` 네임스페이스의 일반 앱 파드(`blue`, `red`)와 서비스만 증발한 것이고, `kube-system`의 `etcd`와 `kube-apiserver`는 **"내용물(DB)이 텅 빈 상태"**로 계속 살아있었습니다. (`kubectl get all` 시 `service/kubernetes`만 남아있던 이유)
2. **왜 `mv`만 했는데 `etcd` 파드가 꺼지고 켜지나요?**
   * `etcd` 설계도의 원래 위치는 **`/etc/kubernetes/manifests/etcd.yaml`**입니다.
   * `etcd`, `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`는 `kubelet`이 `/etc/kubernetes/manifests/` 폴더를 24시간 감시하며 직접 켜고 끄는 **Static Pod**입니다.
   * 따라서 파일을 바깥(`/tmp/`)으로 옮기면 `kubelet`이 "파일이 사라졌다"고 판단해 파드를 자동으로 끄고, 다시 넣으면 자동으로 켭니다. (`systemctl`로는 못 끕니다.)
3. **새 폴더 주소(`/var/lib/etcd-from-backup`)는 정확히 어디에 적었나요?**
   * `sed -i 's#/var/lib/etcd#/var/lib/etcd-from-backup#g' /tmp/etcd.yaml` 명령어로 **`etcd.yaml` 파일 내부 두 군데**를 바꾼 것입니다:
     1. `Command:` 안의 `--data-dir=/var/lib/etcd-from-backup` (`etcd`가 DB로 읽을 경로)
     2. `volumes:` 안의 `hostPath: path: /var/lib/etcd-from-backup` (호스트 서버의 실제 폴더를 파드에 연결)
   * 확인 명령어: `grep etcd-from-backup /etc/kubernetes/manifests/etcd.yaml`

---

## Part 9. 스토리지(Storage), CSI, LVM & Volume Expansion

### 9.1 스토리지 기초: 파드 vs 볼륨, CSI, `TopoLVM`과 LVM 3단계 (`PV`/`VG`/`LV`)

#### 1) 파드 삭제 시 데이터는 왜 날아가고, 볼륨은 왜 필요한가?
* **파드** = 언제든 버리고 새로 만드는 소모품(본체). 볼륨 없이 파드 내부에 저장한 데이터는 파드 삭제 시 증발합니다.
* **볼륨(`PV`)** = 파드 바깥에 따로 두고 USB처럼 꽂아(`mount`) 쓰는 **영구 외장하드**. 파드가 죽었다가 새 파드가 떠도 다시 연결하면 데이터가 그대로 살아있습니다.
* **로컬 디스크 vs 외부 스토리지**:
  * 실무(클라우드)에서는 파드가 다른 노드로 옮겨갈 수 있어 AWS EBS, NFS, Ceph 같은 외부 공유 스토리지를 주로 씁니다.
  * 쿠버네티스에서 말하는 "로컬 디스크"는 내 노트북이 아니라 **파드가 실행되는 워커 노드 리눅스 서버에 직접 꽂힌 하드디스크(`/dev/vdd` 등)**를 뜻합니다.

#### 2) CSI & `TopoLVM` vs `local-path-provisioner`
* **CSI (Container Storage Interface)**: 쿠버네티스가 다양한 스토리지(AWS EBS, LVM 등)를 연결할 때 쓰는 **표준 규격(USB 단자)**.
* **`local-path-provisioner`**: 노드 root 디스크 안에 그냥 일반 폴더 1개를 만들어 연결해 주는 연습용 드라이버. **생성 후 볼륨 크기 확장(`Expand`)이 불가능합니다.**
* **`TopoLVM`**: 리눅스 LVM 기술을 사용하는 **진짜 CSI 드라이버**. 여분 디스크(`/dev/vdd`)에서 요청 크기만큼 논리 볼륨을 잘라 연결해 주며, **파드가 사용 중인 상태에서도 볼륨 용량을 확장할 수 있습니다.**

#### 3) `PV` / `PVC` / `StorageClass` 3형제
1. **`PV` (`PersistentVolume`)**: 실제 저장 공간(디스크).
2. **`PVC` (`PersistentVolumeClaim`)**: 개발자/파드가 내는 **"용량 주문서"** (`200Mi` 주세요).
3. **`StorageClass`**: 주문서(`PVC`)가 들어올 때마다 CSI 드라이버가 자동으로 디스크를 잘라 `PV`를 즉석 생성해 주는 **자동 제작 메뉴판** (`allowVolumeExpansion: true` 설정 시 확장 가능).

#### 4) 리눅스 LVM 3단계 (`PV` ➔ `VG` ➔ `LV`)
* **PV (`Physical Volume`)**: 개별 물리 디스크(`/dev/vdd`, 2GB)를 LVM 재료로 초기화 (`pvcreate /dev/vdd`).
* **VG (`Volume Group`)**: PV들을 하나로 합쳐둔 큰 저장고 (`vgcreate topolvm-vg /dev/vdd`). 나중에 새 디스크를 사서 꽂아도 이 그룹에 합치면 저장고가 커짐.
* **LV (`Logical Volume`)**: VG에서 파드에게 필요한 크기만큼 잘라내어 주는 실제 볼륨 조각 (`TopoLVM`이 자동 생성).

---

### 9.2 CSI 드라이버 구조, `WaitForFirstConsumer` & 볼륨 확장(Expansion) 실전

#### 1) `TopoLVM` 설치 및 웹훅(Webhook) 예외 라벨
* **웹훅(`Mutating Webhook`) 원리**: 브라우저로 접속하는 웹이 아니라, 새 파드 생성 시 `apiserver`가 HTTP로 가로채서(Hook) 파드 YAML에 필요한 설정을 자동 추가해 주는 문지기.
* **`kube-system`, `cert-manager` 라벨 예외(`topolvm.io/webhook=ignore`) 이유**: 웹훅 파드 본인이 재시작하거나 인증서를 받을 때 자기 자신까지 가로막는 교착 상태(`deadlock`) 방지.
* **Helm 설치 절차**:
  ```bash
  kubectl label namespace kube-system topolvm.io/webhook=ignore
  kubectl label namespace cert-manager topolvm.io/webhook=ignore
  helm repo add topolvm https://topolvm.github.io/topolvm && helm repo update
  helm install topolvm topolvm/topolvm --version 17.2.0 -n topolvm-system --create-namespace -f /root/topolvm-values.yaml
  ```

#### 2) CSI 드라이버 내부 구조 & `ATTACHREQUIRED`
* **CSI 파드 구성**: 쿠버네티스 공식 사이드카(`csi-provisioner` 생성, `csi-resizer` 확장 감시, `csi-snapshotter` 백업) + 벤더 본체(`topolvm-controller`).
* **`ATTACHREQUIRED: false` 이유**: AWS EBS 같은 네트워크 디스크는 노드에 연결(`attach`/`detach`)하는 단계가 필요하지만, TopoLVM 볼륨은 이미 해당 노드 로컬 디스크에 생성되므로 연결 단계 자체가 없음.

#### 3) `WaitForFirstConsumer` (`Pending` ➔ `Bound`)
* 로컬 스토리지는 파드가 어느 노드에 뜰지 결정되기 전에 성급히 볼륨을 만들면, 다른 노드에 뜬 파드와 연결할 수 없습니다.
* 따라서 `StorageClass`에 `volumeBindingMode: WaitForFirstConsumer`를 두어, **파드가 실제로 생성되어 노드가 배정될 때까지 `PVC`를 `Pending`으로 대기**시켰다가 파드가 뜨는 순간 `PV`를 생성·바인딩합니다.

#### 4) 온라인 볼륨 확장 2단계 & 축소 금지 규칙
* **확장 방법**: 파드 재시작 없이 `PVC`의 `spec.resources.requests.storage`만 수정 (`kubectl edit pvc` 또는 `kubectl patch pvc`).
* **2단계 확장 과정**:
  1. **`Resizing` (컨트롤러 단계)**: `csi-resizer` + TopoLVM이 먼저 디스크(블록 디바이스) 크기를 `512Mi` ➔ `1Gi`로 키움 (이 시점엔 파일시스템은 아직 `512Mi` ➔ `FileSystemResizeRequired` 상태).
  2. **`FileSystemResizeSuccessful` (노드 단계)**: 노드의 `kubelet` + `topolvm-node`가 파일시스템(`ext4` 등)까지 `1Gi`로 마저 확장 완료.
* **축소(Shrink) 불가**: 볼륨 크기를 줄이는 요청은 데이터 손실 위험 때문에 모든 CSI 드라이버에서 **API 서버가 `Forbidden`으로 원천 거부**합니다.

---

### 9.3 `hostPath` 볼륨 마운트 & 파드 YAML 수정 시 주의점

#### 1) `hostPath` 볼륨 연결 구조 (`volumes` + `volumeMounts`)
노드 서버의 실제 폴더(`/var/log/webapp`)와 파드 내부 폴더(`/log`)를 1:1로 연결해 파드가 죽어도 데이터가 서버에 남게 합니다:
```yaml
spec:
  containers:
  - name: event-simulator
    image: kodekloud/event-simulator
    volumeMounts:
    - mountPath: /log              # 컨테이너 안쪽 경로
      name: log-volume             # 아래 volumes의 name과 일치
  volumes:
  - name: log-volume
    hostPath:
      path: /var/log/webapp        # 노드(호스트) 서버 바깥쪽 경로
      type: DirectoryOrCreate      # 폴더가 없으면 자동 생성
```

#### 2) 실행 중 파드 추출(`-o yaml`) 후 수정 시 흔한 실수 2가지
* **`kube-api-access-*` 볼륨 정체**: 쿠버네티스가 모든 파드에 자동 생성해 붙여주는 ServiceAccount 토큰용 `projected` 볼륨입니다. (삭제하고 재배포해도 쿠버네티스가 자동으로 다시 붙여줌)
* **`may not specify more than 1 volume type` 에러 주의**:
  * 기존 `- name: kube-api-access-*` 줄과 그 아래 `projected:` 블록 **사이에** 새 볼륨(`- name: log-volume` + `hostPath:`)을 끼워 넣으면, 하나의 볼륨 항목 안에 `hostPath`와 `projected` 2개 타입이 겹쳐 에러가 발생합니다.
  * 새 볼륨을 추가할 때는 반드시 `volumes:` 바로 아래(맨 위)나 `projected:` 블록이 완전히 끝난 뒤에 새 `- name:` 블록으로 추가해야 합니다.
* **교체 반영**: 볼륨 변경은 실행 중인 파드에서 수정 불가(Immutable)이므로 `kubectl replace --force -f <파일>.yaml`로 재배포합니다.

---

## Part 10. 트러블슈팅(Troubleshooting) 실전 패턴

### 10.1 2계층 애플리케이션 장애 진단 & `Service` 포트 / `Endpoints` 원리

#### 1) 2계층 앱(웹 + DB) 장애 진단 4단계 루틴
웹 페이지가 열리는데 DB 연결 실패(`FAILED`)가 뜬다면, **브라우저 ➔ `web-service` ➔ `webapp` 파드까지는 정상**이므로 DB 연결 구간만 순서대로 점검합니다:
```bash
kubectl get all -n <네임스페이스>               # 1. 파드 Running 여부, 서비스 이름·포트 확인
kubectl get endpoints -n <네임스페이스>         # 2. <none> 이면 Selector vs Label 불일치!
kubectl describe deploy webapp-mysql -n <네임스페이스>  # 3. DB_Host, DB_User, DB_Password 확인
kubectl describe pod mysql -n <네임스페이스>    # 4. Labels, Port(3306), MYSQL_ROOT_PASSWORD 대조
```
* **주의**: YAML 추출은 `describe`가 아니라 **`kubectl get ... -o yaml`** 사용 (`describe`에는 `-o yaml` 옵션이 없음).

#### 2) 자주 나오는 5가지 장애 유형 (`alpha` ~ `zeta` 실전 정리)
| 유형 | 증상 / 단서 | 원인 | 해결 |
| :--- | :--- | :--- | :--- |
| **서비스 이름 불일치** | `DB_Host=mysql-service`인데 `svc` 이름은 `mysql` | DNS 전화번호부에 해당 이름 없음 | `svc` 재생성(`expose pod mysql ...`) 또는 `DB_Host` 수정 |
| **`targetPort` 불일치** | `111 Connection refused` (`Endpoints: 10.x.x.x:8080`) | `mysql-service`가 `3306`이 아닌 `8080`으로 전달 | `kubectl edit svc`로 `targetPort: 3306` 수정 |
| **`Selector` 불일치** | `kubectl get endpoints` 결과가 **`<none>`** | `svc` Selector(`name=sql00001`) ≢ 파드 Label(`name=mysql`) | `svc` Selector 또는 파드 Label 일치시키기 |
| **계정 / 비밀번호 불일치** | `DB_User`가 `sql-user`이거나 비번 불일치 | 웹 앱 환경변수와 DB `MYSQL_ROOT_PASSWORD` 다름 | `kubectl edit deploy` 또는 `mysql` 파드 재배포로 일치시키기 |
| **`nodePort` 불일치 (`zeta`)** | 외부 접속 실패 (`8080:30088/TCP` 등 다른 포트) | `web-service`의 `nodePort`가 `30081`이 아님 | `kubectl edit svc web-service`로 `nodePort: 30081` 수정 |

#### 3) `Service` 포트·`Endpoints` 및 실전 CLI 팁
* **`targetPort`는 `Service`에만 있나요?**
  * **네, `targetPort`는 오직 `Service` (`spec.ports[].targetPort`)에만 있습니다.**
  * `Pod` (컨테이너) 쪽에는 `targetPort`가 아니라 **`containerPort`**만 있으며, `Service`의 `targetPort`가 `Pod`의 `containerPort` 번호를 정확히 가리켜야 연결됩니다.
* **`Service`는 `Deployment` 라벨을 보나요?**
  * **아니요.** `Service`의 `selector`는 `Deployment.metadata.labels`가 아니라 **실제 `Pod`의 라벨(`Deployment` 안에서는 `spec.template.metadata.labels`)**만 보고 연결합니다.
* **`Port: <unset> 3306/TCP`에서 `<unset>`은 뭔가요?**
  * `Service` 포트에 선택적으로 붙이는 포트 별명(`name: mysql` 등)을 지정하지 않았다는 뜻이며, 포트가 1개일 때는 안 쓰는 것이 정상이므로 기능과 무관합니다.
* **`Endpoints`에 IP가 여러 개 들어갈 수 있나요?**
  * **네.** `Deployment`가 `replicas: 3`이면 `Endpoints`에 파드 IP 3개가 동시에 등록되며, `Service`가 트래픽을 분산(로드밸런싱)합니다.
* **왜 `mysql-service`는 `webapp-mysql`의 `8080` 포트를 모르나요?**
  * `8080`은 `webapp-mysql`이 브라우저 손님을 받기 위해 열어둔 앞문이고, DB에 접속할 때는 `webapp-mysql`이 손님(발신자) 입장으로 `mysql-service:3306`에 전화를 거는 것이므로, `mysql-service`는 자기 뒤의 `mysql` 파드 포트(`3306`)만 알면 됩니다.
* **실수 방지 CLI 팁 4가지**:
  1. `kubectl expose` 시 옵션명은 `--targetport`가 아니라 **`--target-port=3306`** (`--port`와 같으면 생략 가능).
  2. `kubectl replace --force -f mysql.yaml` 실행 시 **`pod` 같은 리소스 타입을 같이 쓰지 말 것** (`-f` 파일 안에 이미 `kind: Pod`가 있음).
  3. `Service`의 `nodePort`/`targetPort` 수정은 `delete` 없이 **`kubectl edit svc`**로 바로 가능.
  4. YAML 추출 시 파드 이름을 빼고 `k get pod -n epsilon -o yaml`을 치면 `kind: List`로 전체 파드가 묶여 나오므로 반드시 **`k get pod <파드명> -o yaml`**처럼 이름을 명시할 것.
* **`kubectl replace --force -f` 적용 가능 범위와 주의점**:
  * **모든 리소스(`Pod`, `Deployment`, `Service`, `Job` 등)에 사용 가능** ("기존 리소스 삭제 후 재성성" 동작).
  * 단, `Pod`/`Job` 같은 불변 리소스에는 적극 사용하지만, **`Deployment`**에 쓰면 다운타임 발생 및 `rollout history` 이력이 초기화되고, **`Service`**에 쓰면 ClusterIP가 바뀔 수 있으므로 이들은 `edit`/`apply`를 사용해야 합니다.

---

### 10.2 Control Plane 장애 진단 & 로그/에러 3초 판독법

#### 1) 증상별 범인 찾기 (지휘본부 4대 대장)
* **`kubectl` 자체가 먹통**: `kube-apiserver` 또는 `etcd` 장애 (`/etc/kubernetes/manifests/` 또는 `crictl logs` / `/var/log/pods/` 확인).
* **`Deployment`로 파드를 만들었는데 계속 `Pending`**: `Deployment`는 `Pending` 파드 생성까지만 하고 노드 배치는 **`kube-scheduler`**가 담당하므로 `kube-scheduler-controlplane` 확인.
* **`Deployment` 스케일링(`replicas: 2` ➔ `3`)이 안 됨**: `Deployment`/`ReplicaSet` 개수를 맞춰주는 **`kube-controller-manager-controlplane`** 확인.

#### 2) `kubectl logs` vs `kubectl describe` 실전 선택 기준
* **`kubectl logs <파드명> -n kube-system`** (주의: `logs`는 파드 전용이므로 앞에 `pod`를 붙이지 말 것!):
  * 컨테이너 안 프로그램이 **일단 켜진 뒤** 설정 파일 등을 못 찾아 에러를 내뱉고 죽을 때 확인.
* **`kubectl describe pod <파드명> -n kube-system`**:
  * 이미지 오타, 스케줄링 실패, 실행 파일 오타 등 **컨테이너가 켜지기도 전에** 실패(`Failed` / `BackOff`)할 때 `Events:` 확인.
* **실무 루틴**: `logs` 먼저 보고 비어있으면 바로 `describe` 확인.

#### 3) 긴 에러·로그 3초 판독법
1. **`klog` 줄 (`I1208`, `E1208` ...)**:
   * 맨 앞 알파벳 **`I`**(Info: 무시 가능), **`W`**(Warning), **`E`**(Error: 핵심!), **`F`**(Fatal: 치명적).
   * 날짜/시간/`run.go:72]`는 무시하고 **`E`/`F` 줄의 `]` 뒤쪽**만 읽으면 됨.
2. **`containerd` / `runc` 긴 에러 (`Events: Failed`)**:
   * `Error: failed to create containerd task: ... OCI runtime create failed: ...` 앞부분 90%는 건너뛰고 **맨 끝 콜론(`:`) 뒤**만 읽음.
   * 자주 나오는 3가지:
     * `exec: "kube-schedulerrrr": executable file not found in $PATH` ➔ `manifests/*.yaml`의 `command` 오타.
     * `stat /etc/kubernetes/controller-manager-XXXX.conf: no such file or directory` ➔ 설정 파일명 오타.
     * `open /etc/kubernetes/pki/ca.crt: no such file or directory` (호스트엔 파일 있음) ➔ `manifests/*.yaml`의 `volumes.hostPath` 폴더 경로 오타 (예: `/etc/kubernetes/WRONG-PKI-DIRECTORY` ➔ `/etc/kubernetes/pki`).
* **CA/인증서 에러 2대 패턴**: `no such file`(파일명/볼륨 경로 오타) 아니면 `unknown authority`(`pki/ca.crt` vs `pki/etcd/ca.crt` 짝 불일치)가 대부분입니다.

---

### 10.3 Worker Node 장애 진단 & 노드별 데몬셋 / CLI 구분

#### 1) 워커 노드(`node01`) `NotReady` 진단 2단계
1. **`controlplane`에서 단서 확인**: `kubectl describe node node01` (`Conditions`, `Events` 확인).
2. **`ssh node01` 접속 후 OS 서비스 2개 확인**:
   ```bash
   systemctl status kubelet       # inactive (dead) / status=0/SUCCESS 면 꺼진 상태 ➔ systemctl start kubelet
   systemctl status containerd    # active (running) 여부 확인
   journalctl -u kubelet -n 30 --no-pager   # 실패 로그 확인
   ```
* **`NotReady`인데 `k get pods -A`에 파드가 `Running`으로 보이는 이유**: `kubelet`이 꺼지면 `node01`이 상태 보고를 못 해서 마스터가 마지막으로 기억하던 상태를 그대로 띄워두기 때문입니다.

#### 2) 클러스터 파드 3그룹 구분 (`k get pods -A`)
* **마스터(`controlplane`) 전용 4개**: `etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler` (워커 노드에는 없음).
* **모든 노드마다 1개씩 (`DaemonSet`)**: `kube-flannel` (노드 간 파드 네트워크 터널), `kube-proxy` (Service 트래픽 규칙 관리).
* **OS 서비스 2개 (`k get pods`에 안 보임)**: `kubelet`, `containerd` (각 노드에서 `systemctl status`로 확인).

#### 3) 워커 노드(`node01`)에서 `kubectl`이 안 되는 이유 & CLI 옵션 정리
* `kubectl`은 마스터 API 서버에 접속하는 리모컨이며, 워커 노드에는 `~/.kube/config` 열쇠 파일이 없어 `kubectl` 실행 시 에러가 발생합니다.
* **`node01` 파드 확인**: `exit`로 `controlplane` 복귀 후 `kubectl get pods -A -o wide` (`NODE` 열 확인), 또는 `node01` 내부에서 `crictl ps` 실행.
* **`-A` vs `get all`**:
  * `k get pods -A`: 모든 네임스페이스의 파드 조회 (`-a`, `-all`은 없는 옵션).
  * `k get all`: 현재 네임스페이스의 주요 리소스(`Pod`, `Service`, `Deployment`, `ReplicaSet`) 조회 (`k get all -A`로 조합 가능).

#### 4) `kube-apiserver` vs `kubelet` (헷갈리는 포인트)
| 구분 | 정체 | 위치 | 확인 |
| :--- | :--- | :--- | :--- |
| `kube-apiserver-controlplane` | 중앙 관제탑 (포트 `6443`) | `controlplane`의 Static Pod | `k get pods -n kube-system` |
| `kubelet` | 각 노드의 현장 반장 | 각 노드의 리눅스 서비스 (파드 아님) | `systemctl status kubelet` |

* 노드 `Ready` = 그 노드의 `kubelet`이 `kube-apiserver:6443`에 주기적으로 "살아있다" 보고를 성공하고 있다는 뜻.
* 그래서 마스터 파드는 다 정상인데 특정 노드만 `NotReady`면 → 그 노드의 `kubelet`부터 의심.

#### 5) `/etc/kubernetes/` 폴더 지도
```text
/etc/kubernetes/
├── manifests/              # Static Pod YAML (controlplane에만). kubelet이 이 폴더를 보고 파드를 직접 띄움
│   ├── kube-apiserver.yaml
│   ├── etcd.yaml ...
├── pki/                    # 인증서 보관함
│   ├── ca.crt              # 클러스터 "도장(신분증 발급기관)". 모든 노드가 같은 ca.crt를 가짐
│   └── ...                 # (controlplane에는 apiserver.crt, etcd/ 등 더 많음)
├── kubelet.conf            # kubelet의 kubeconfig: "apiserver 주소(server:)와 내 신분증"
└── admin.conf              # 관리자용 kubeconfig (= ~/.kube/config 원본)

/var/lib/kubelet/config.yaml  # kubelet 동작 설정 (staticPodPath, clientCAFile 등)
```
* `ca.crt` 비유: 회사 출입증을 발급하는 "인사팀 도장". 상대가 내민 인증서에 이 도장이 찍혀 있는지 확인할 때 씀. 파일이 없으면 확인 자체를 못 해서 `kubelet`이 시작도 못 함.
* `.conf`(kubeconfig) = "어디에(server 주소), 누구로(인증서) 접속할지" 적은 연결 정보 파일.

#### 6) Worker Node Failure 3문제 정리
| 문제 | 증상 | 로그 핵심 줄 | 잘못된 파일 | 조치 |
| :--- | :--- | :--- | :--- | :--- |
| Q1 | `kubelet` `inactive (dead)` | (정상 종료 로그) | 없음 (그냥 꺼짐) | `systemctl start kubelet` |
| Q2 | `kubelet` 시작 실패 반복 | `open /etc/kubernetes/pki/WRONG-CA-FILE.crt: no such file or directory` | `/var/lib/kubelet/config.yaml` (`clientCAFile`) | `ca.crt`로 수정 후 `systemctl restart kubelet` |
| Q3 | `kubelet` `active (running)`인데 `NotReady` | `dial tcp 10.244.135.213:6553: connect: connection refused` | `/etc/kubernetes/kubelet.conf` (`server:`) | `sed -i 's/6553/6443/' /etc/kubernetes/kubelet.conf` 후 restart |

* 핵심: `active (running)` = 프로세스가 살아있다는 뜻일 뿐, 일을 제대로 한다는 뜻이 아님. 반드시 로그까지 볼 것.
* 에러 유형으로 파일 찾기:
  * `no such file` + 인증서 경로 → `/var/lib/kubelet/config.yaml`
  * `connection refused` + 포트/주소 → `/etc/kubernetes/kubelet.conf`
* 올바른 apiserver 포트 확인 (controlplane): `kubectl cluster-info` 또는 `grep server ~/.kube/config`

#### 6-1) kubelet이 시작할 때 읽는 3개 파일 (비유)
| 파일 | 비유 | 틀리면 |
| :--- | :--- | :--- |
| `/var/lib/kubelet/config.yaml` | 업무 매뉴얼 ("도장은 어디 있나" 등) | Q2: `no such file` → kubelet 시작 실패 |
| `/etc/kubernetes/kubelet.conf` | 연락처 (`server: https://controlplane:6443`) | Q3: `connection refused` → 살아있지만 보고 못 함 |
| `/etc/kubernetes/pki/ca.crt` | 인사팀 도장 (인증서 진위 확인 기준) | 파일 없으면 시작 실패 |

#### 6-2) NotReady 트러블슈팅 순서 (암기용)
1. `k get nodes` → 어떤 노드인지 확인
2. `ssh node01` → `systemctl status kubelet` (죽어 있으면 `systemctl start kubelet`)
3. 살아 있어도 문제면 → `journalctl -u kubelet --no-pager | grep -iE "refused|dial|x509|no such file" | tail -n 10`
4. 에러 문구로 파일 선택: `no such file` → `config.yaml` / `refused` → `kubelet.conf`
5. 수정 → `systemctl restart kubelet` → `exit` → `k get nodes`

#### 7) 로그 읽기 팁
* `journalctl` = systemd 서비스 로그 (`kubelet`, `containerd`). `dmesg` = 리눅스 커널 메시지 (OOM, 디스크, 드라이버). 시험은 거의 `journalctl`.
* `I`=Info(무시), `E`=Error, `F`=Fatal. `E`/`F` 줄만 보면 됨.
* `Unable to register mirror pod ...` 같은 반복 줄은 결과(노이즈)이지 원인이 아님.
* 프롬프트 확인 필수: `controlplane ~`에서 치면 마스터 kubelet 로그가 나옴. 반드시 `ssh node01` 후 실행.
```bash
journalctl -u kubelet --no-pager | grep -iE "refused|dial|x509|no such file" | tail -n 10
journalctl -u kubelet --no-pager | grep -v "mirror pod" | tail -n 20
journalctl -u kubelet -p err -n 10 --no-pager
```

---

### 10.4 리눅스 경로 지도 & 쿠버네티스 파일 위치 (근본 정리)

#### 1) 리눅스 기본 폴더 (집 비유)
```text
/  (집 전체)
│
├── etc/            [설정 서랍]  사람이 고치는 설정 파일
│   ├── hosts
│   ├── cni/net.d/              ← CNI 설정 (비어 있으면 CNI 미설치)
│   └── kubernetes/             ← 쿠버 설정의 본거지
│       ├── manifests/          ← 마스터 파드 4개 YAML (Static Pod)
│       ├── pki/                ← 인증서 (ca.crt = 클러스터 도장)
│       ├── admin.conf          ← 관리자 접속 정보 (= ~/.kube/config 원본)
│       └── kubelet.conf        ← kubelet 접속 정보 (server: ...:6443)
│
├── var/            [창고]  실행하면서 계속 쌓이고 바뀌는 것
│   ├── lib/                    ← 프로그램별 보관함 (프로그램이 관리)
│   │   ├── kubelet/config.yaml ← kubelet 동작 설정
│   │   └── etcd/               ← etcd 데이터 (클러스터 기억 전부)
│   └── log/                    ← 일지 (로그)
│       ├── pods/
│       └── containers/
│
├── lib/  (= usr/lib/)  [부품 상자]  라이브러리 + 서비스 정의
│   └── systemd/system/kubelet.service   ← "kubelet 서비스를 이렇게 띄워라"
│
├── usr/bin/  usr/local/bin/   [공구함]  실행 파일(명령어)
│   └── kubelet, kubectl, kubeadm
│
├── opt/            [외부 업체 물건]  추가 설치 프로그램
│   └── cni/bin/                ← CNI 실행 파일 (flannel 등)
│
├── run/            [포스트잇]  재부팅하면 사라지는 실행 정보
│   └── containerd/containerd.sock
│
└── root/  (= ~ )   [내 방]  root 사용자 홈
    └── .kube/config            ← kubectl 열쇠
```

외울 것은 딱 하나: **`/etc` = 사람이 쓰는 설정, `/var/lib` = 프로그램이 쓰는 데이터**.

#### 2) 쿠버네티스 파일 위치 (시험에 나오는 것만)
| 경로 | 무엇 | 언제 보나 |
| :--- | :--- | :--- |
| `/etc/kubernetes/manifests/` | Static Pod YAML (apiserver, etcd, scheduler, controller-manager) | Control Plane 장애 |
| `/etc/kubernetes/pki/` | 인증서 (`ca.crt` = 클러스터 도장) | 인증서/`x509` 에러 |
| `/etc/kubernetes/*.conf` | kubeconfig들 (`admin.conf`, `kubelet.conf` ...). "어디로, 누구로 접속" | `connection refused`, 포트 오타 |
| `/var/lib/kubelet/config.yaml` | kubelet 동작 설정 | Worker Node 장애 |
| `/var/lib/etcd/` | etcd 데이터 | ETCD 백업/복구 |
| `/etc/cni/net.d/` | CNI 설정 파일 (비어 있으면 CNI 미설치) | 네트워크 장애 |
| `/opt/cni/bin/` | CNI 실행 파일 | 네트워크 장애 |
| `/lib/systemd/system/kubelet.service` + `/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf` | kubelet 서비스 정의 | kubelet 실행 옵션 확인 |
| `~/.kube/config` | `kubectl` 열쇠 | `kubectl` 접속 안 될 때 |

#### 3) 주의: "파드 안 경로" vs "노드(호스트) 경로"
* `/var/lib/kube-proxy/config.conf`는 **kube-proxy 파드 안**의 경로입니다. 노드에서 `ls` 해도 안 나옵니다.
* 파드 안 경로는 YAML의 `volumeMounts`(파드 안 위치) + `volumes`(실제 출처: `hostPath`/`configMap`)를 보고 판단합니다.

---

### 10.5 Network Troubleshooting (Troubleshoot Network Q1, Q2)

#### 0) 기초 개념
* **파드도 IP가 필요**하다. IP는 클러스터 생성 시 정한 범위(**Pod CIDR**, 이번 클러스터 `172.17.0.0/16`) 안에서 배정.
* 쿠버네티스는 IP를 직접 붙이지 않는다. **CNI(Flannel/Calico/Weave/Cilium)** 가 파드에 IP를 붙이고 노드 간 길을 연결.
* **kube-proxy**: 서비스 주소(`mysql:3306`, NodePort `30081`) → 실제 파드 IP로 전달하는 규칙을 각 노드에 만든다.

```text
브라우저 → NodePort 30081 → [kube-proxy 규칙] → Service → Endpoints(파드 IP) → 파드
                                                              ↑ 파드 IP는 CNI가 붙여줌
```
* CNI가 없으면 → 파드에 IP를 못 붙임 (Q1)
* kube-proxy가 죽으면 → 파드는 Running인데 서비스로 접속 불가 (Q2)

#### 1) Q1: CNI 미설치
**증상 연결 고리**
```text
CNI 없음 → 노드 NotReady → not-ready Taint 자동 부착 → 파드 Pending
→ Endpoints <none> → 502 Bad Gateway
```
**진단 (관찰한 값)**
| 명령 | 결과 |
| :--- | :--- |
| `k get pods -n triton` | `mysql`, `webapp-mysql` 모두 `Pending` |
| `k get ep -n triton` | `<none>` (파드가 Ready가 아니라서. **Endpoints는 손으로 추가하는 것 아님**) |
| `k describe pod ... -n triton` | `1 node(s) had untolerated taint(s)` |
| `k get nodes` | `controlplane NotReady` |
| `k describe node controlplane \| grep -A3 Taints` | `node.kubernetes.io/not-ready:NoSchedule` |
| `k get pods -n kube-system` | flannel 등 CNI 파드 없음 |
| `ls /etc/cni/net.d/` | 비어 있음 |

**해결**
```bash
curl -LO https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
vi kube-flannel.yml          # /Network 검색 → "10.244.0.0/16" 을 "172.17.0.0/16" 으로
kubectl apply -f kube-flannel.yml
k get nodes                  # Ready
k get pods -n triton         # Running
```
* **CIDR을 바꾸는 이유**: Flannel 기본값(10.244)은 Flannel이 정한 값일 뿐. 클러스터는 172.17로 만들어졌으므로 맞춰야 함. 안 맞으면 노드는 Ready가 되어도 파드 간 통신이 안 됨.
* 클러스터 Pod CIDR 확인: `grep cluster-cidr /etc/kubernetes/manifests/kube-controller-manager.yaml`
* not-ready Taint는 **직접 지우지 않는다** (노드가 Ready 되면 자동 제거).

#### 2) Q2: kube-proxy 설정 파일 이름 불일치
**ConfigMap이란 (쉬운 버전)**
* ConfigMap = **설정 내용을 담아 두는 쿠버네티스 메모장**. 파드 이미지 안에 설정을 박아 넣지 않고 따로 보관.
* 생김새: `이름: 내용` 쌍(key: value)의 묶음.
```yaml
data:
  config.conf: |        # key (= 나중에 파일 이름)
    mode: iptables      # value (= 파일 내용)
  kubeconfig.conf: |
    server: https://...
```
* 파드에 볼륨으로 붙이면 **key 이름 = 파일 이름, value = 파일 내용** 으로 폴더에 생긴다.

**택배 비유**
```text
[ConfigMap 상자]  안에 서류 2장: "config.conf", "kubeconfig.conf"
        │  (volumeMounts: 이 상자를 /var/lib/kube-proxy/ 책상에 펼쳐라)
        ▼
[kube-proxy 파드 안 책상 /var/lib/kube-proxy/]
        config.conf
        kubeconfig.conf

[DaemonSet 작업 지시서]  "configuration.conf 서류를 읽고 일해라"
        → 책상에 그런 서류 없음 → no such file → 파드 죽음 → 재시작 반복
```
* 고칠 곳: 지시서(DaemonSet)의 서류 이름을 `config.conf`로. (서류 이름을 바꿔도 되지만 지시서 한 줄이 더 쉬움)
* 이 책상은 **파드 안**이라 노드에서 `ls /var/lib/kube-proxy` 해도 의미 없음.

**ConfigMap을 볼륨으로 마운트하면**: ConfigMap의 **key 하나가 파일 하나**가 된다.
```text
ConfigMap kube-proxy (data)          파드 안 /var/lib/kube-proxy/
  ├ config.conf: |...        ──▶      ├ config.conf
  └ kubeconfig.conf: |...    ──▶      └ kubeconfig.conf

DaemonSet: --config=/var/lib/kube-proxy/configuration.conf   ← 없는 파일
```
**진단 (관찰한 값)**
| 명령 | 결과 |
| :--- | :--- |
| `k get pods -n kube-system` | `kube-proxy-s6gcj 0/1 Error 5` |
| `k logs -n kube-system kube-proxy-s6gcj` | `open /var/lib/kube-proxy/configuration.conf: no such file or directory` |
| `k describe ds kube-proxy -n kube-system` | `--config=/var/lib/kube-proxy/configuration.conf` |
| `k describe cm kube-proxy -n kube-system` | key: `config.conf`, `kubeconfig.conf` |

**해결**
```bash
k edit ds kube-proxy -n kube-system
# --config=/var/lib/kube-proxy/configuration.conf  →  --config=/var/lib/kube-proxy/config.conf
k get pods -n kube-system -w     # kube-proxy 1/1 Running, RESTARTS 증가 없음
```
* `config.conf` = kube-proxy 설정(`KubeProxyConfiguration`) → `--config`에 넣을 파일.
* `kubeconfig.conf` = API 서버 접속 정보(`kind: Config`). `--config`에 넣으면 에러.
* ConfigMap key 이름을 바꿔도 되지만 DaemonSet 한 줄 고치는 게 더 간단.

#### 3) 네트워크 트러블슈팅 순서 (암기용)
1. `k get pods -A` → 앱 파드 상태 + kube-system 파드 상태를 한 번에.
2. 앱 파드 `Pending` → `k describe pod` Events → `k get nodes` → NotReady면 **CNI 확인** (`ls /etc/cni/net.d/`).
3. 앱 파드 `Running`인데 접속 불가 → **kube-proxy** 상태 → `k logs` → `k describe ds`와 `k describe cm` 비교.
4. 그래도 안 되면 → `k get ep` (Selector/라벨, targetPort 확인. Application Failure 패턴).

---

### 10.6 시험용 현실적인 명령어 (복잡한 grep 외우지 않기)

시험에서는 복잡한 정규식 대신 **단어 하나로 grep** 하거나 그냥 **`describe`/`logs`를 전체로 보고 눈으로 찾는** 것이 현실적입니다.

| 목적 | 시험용 단순 버전 |
| :--- | :--- |
| 특정 파드만 보기 | `k get pods -A \| grep proxy` |
| CNI 있는지 | `k get pods -A` 를 그냥 눈으로 보기 (flannel/calico/weave 단어 찾기) |
| Taint 확인 | `k describe node controlplane \| grep Taint` |
| 파드 실패 원인 | `k describe pod <이름>` → **맨 아래 Events** |
| 컨테이너 에러 | `k logs <파드> -n <ns>` (직전 실행 로그: `--previous`) |
| kubelet 에러 | `journalctl -u kubelet \| tail -20` (마지막 20줄에 `E`로 시작하는 줄) |
| 특정 단어 로그 | `journalctl -u kubelet \| grep -i error \| tail` |
| 설정 파일 안 단어 찾기 | `grep server /etc/kubernetes/kubelet.conf` |
| 여러 파일에서 찾기 | `grep -r 6553 /etc/kubernetes/` |

**외울 grep 옵션 4개만**
* `-i` 대소문자 무시, `-r` 폴더 전체 검색, `-A3` 찾은 줄 아래 3줄 더, `-v` 해당 단어 빼기.
* `grep -E "a|b"` 는 "a 또는 b". 몰라도 단어 하나씩 두 번 치면 됨.
* `vi` 안에서는 `/단어` 로 검색, `n` 다음 결과.

---

### 10.7 JSONPath, 정렬(`--sort-by`), 커스텀 컬럼(`custom-columns`)

#### 1) 핵심 개념
* **`-o json`**: 구조(지도)를 보는 용도. 쿠버네티스 리소스는 항상 `metadata` / `spec` / `status` 3단 구조.
* **`-o jsonpath='...'`**: 지도에서 원하는 값만 꺼내는 용도. 경로가 틀리면 에러 대신 **빈 값**이 나오므로, 반드시 `> 파일` 전에 화면에서 먼저 확인.
* **여러 개 vs 한 개**:
  * `k get nodes` (목록 조회) → `kind: List` 상자 안에 `items` 배열로 담김 → **`{.items[*].경로}`**
  * `k get node node01` (단일 조회) → `items` 없음 → **`{.경로}`**
  * `kubectl config view` (kubeconfig 단일 파일) → `items` 없음 → **`{.users[*].name}`**

#### 2) 실습 문제 패턴 (JSON Path in Kubernetes Q1~Q8)
| 문제 | 목적 | 명령어 |
| :--- | :--- | :--- |
| Q1 | 노드 목록 JSON 저장 | `k get nodes -o json > /opt/outputs/nodes.json` |
| Q3 | 모든 노드 이름만 저장 | `k get nodes -o jsonpath='{.items[*].metadata.name}' > /opt/outputs/node_names.txt` |
| Q4 | 모든 노드 `osImage`만 저장 | `k get nodes -o jsonpath='{.items[*].status.nodeInfo.osImage}' > /opt/outputs/nodes_os.txt` |
| Q5 | 특정 kubeconfig의 user 이름들 | `kubectl config view --kubeconfig=/root/my-kube-config -o jsonpath='{.users[*].name}' > /opt/outputs/users.txt` |
| Q6 | PV 용량 오름차순 정렬 (표 유지) | `k get pv --sort-by=.spec.capacity.storage > /opt/outputs/storage-capacity-sorted.txt` |
| Q7 | Q6 정렬 + `NAME`, `CAPACITY` 컬럼만 | `k get pv --sort-by=.spec.capacity.storage -o custom-columns=NAME:.metadata.name,CAPACITY:.spec.capacity.storage > /opt/outputs/pv-and-capacity-sorted.txt` |
| Q8 | `aws-user`를 쓰는 context 이름만 | `kubectl config view --kubeconfig=/root/my-kube-config -o jsonpath='{.contexts[?(@.context.user=="aws-user")].name}' > /opt/outputs/aws-context-name` |

#### 3) `--sort-by` & `custom-columns` 문법 포인트
* **`--sort-by=<경로>`**: 기본이 **오름차순**(작은 것 → 큰 것, A → Z, 오래된 것 → 최신 것). `{}` 나 `.items[*]` 없이 개별 항목 경로만 적는다.
* **`-o custom-columns=<제목1>:<경로1>,<제목2>:<경로2>`**: 마찬가지로 `{}` 나 `.items[*]` 없이 적는다.
* **조건 필터 (`[?(...)]`)**: Q8처럼 배열 안에서 특정 조건에 맞는 것만 고를 때 사용 (`@`는 현재 항목).
  ```text
  .contexts[?(@.context.user=="aws-user")].name
  ```

---

### 10.8 RBAC (Role Based Access Controls) 실전 정리

#### 1) 인증 vs 인가 & 인가 모드 (`--authorization-mode`)
* **인증(Authentication)**: "너 누구야?" (인증서, 토큰 확인)
* **인가(Authorization)**: "너 이거 해도 돼?" (권한 검사)
* **`kube-apiserver`가 클러스터의 유일한 정문**이므로 인가 모드는 `kube-apiserver`에만 설정되어 있다.
  ```bash
  k describe pod kube-apiserver-controlplane -n kube-system | grep authorization-mode
  # --authorization-mode=Node,RBAC
  ```
  * **`Node`**: 각 워커 노드의 `kubelet`이 자기 노드에 필요한 리소스만 접근할 수 있게 검사
  * **`RBAC`**: 사용자/ServiceAccount가 `Role`, `RoleBinding` 기준으로 권한이 있는지 검사

#### 2) `Role` vs `RoleBinding`
* **`Role`**: 특정 네임스페이스 안에서 **무엇을 할 수 있는지** (`resources` + `verbs`, 선택적으로 `resourceNames`)
  * `resources` (필수): 오브젝트 종류 (`pods`, `deployments`, `configmaps` 등)
  * `resourceNames` (선택): 그중 **특정 이름 하나**로 제한 (`dark-blue-app`, `kube-proxy` 등)
  * `deployments`는 `"apps"` API 그룹에 속하므로 `apiGroups: ["apps"]` 필수 (`pods` 등은 `""`)
* **`RoleBinding`**: **누구에게**(`Subjects`: `User`, `Group`, `ServiceAccount`) 어떤 `Role`을 연결할지
  ```bash
  k describe rolebinding kube-proxy -n kube-system   # Subjects 확인
  ```

#### 3) 빠른 생성 & 권한 테스트 명령어 (시험용)
```bash
# Role 생성
k create role developer --verb=list,create,delete --resource=pods -n default

# RoleBinding 생성 (User 기준)
k create rolebinding dev-user-binding --role=developer --user=dev-user -n default

# 권한 테스트 (--as 로 다른 사용자인 척 실행)
k auth can-i list pods --as=dev-user
k auth can-i create deployments -n blue --as=dev-user
k get pod dark-blue-app -n blue --as=dev-user
```

#### 4) 조회/편집 실전 팁
* **개수 세기**: `k get roles -A --no-headers | wc -l` (`wc` = word count, `-l` = 줄 수. `--no-headers` 없으면 제목 1줄 포함됨)
* **`vi`에서 `[Command Line]` 창이 떴을 때**: `:wq` 대신 `q:`를 잘못 누른 것 → `Ctrl + C` 두 번으로 닫고 `Esc` → `:wq`
* **`kube-root-ca.crt` ConfigMap**: 모든 네임스페이스에 자동 생성됨. `ca.crt`는 비밀이 아닌 공개 도장이므로 파드들이 `apiserver`를 검증할 때 쓰라고 자동 배포됨.

---

### 10.9 ClusterRole & ClusterRoleBinding 실전 정리

#### 1) `Role` vs `ClusterRole` (방 열쇠 vs 마스터키)
| 구분 | 비유 | 범위 | 예시 |
| :--- | :--- | :--- | :--- |
| **`Role` / `RoleBinding`** | 방 열쇠 | 특정 네임스페이스 **방 하나** | `pods`, `deployments`, `configmaps` |
| **`ClusterRole` / `ClusterRoleBinding`** | 건물 마스터키 | **클러스터 전체** (모든 방 + 공용 자원) | `nodes`, `pv`, `sc`, `namespaces` |

* **네임스페이스 없는(Cluster-scoped) 대표 자원**: `nodes`, `persistentvolumes` (`pv`), `storageclasses` (`sc`), `namespaces`, `clusterroles`, `clusterrolebindings` (`k api-resources --namespaced=false` 로 전체 확인 가능).
* `-A` (`--all-namespaces`)는 네임스페이스 **안**에 있는 자원(`pods`, `roles`)을 전부 볼 때 쓰는 옵션. 네임스페이스 밖 자원은 `-A` 없이도 전체가 보임.

#### 2) 자주 쓰는 `verb` 3개 구분
* **`get`**: 특정 이름 **1개** 조회 (`k get pod my-pod`)
* **`list`**: **전체 목록** 조회 (`k get pods`)
* **`watch`**: **실시간 변화** 감지 (`k get pods -w`)

#### 3) 실전 명령어 (시험용)
```bash
# ClusterRole 생성 (서로 다른 API 그룹도 쉼표로 묶으면 자동 분리됨)
k create clusterrole node-admin --verb=get,list,watch,create,delete --resource=nodes
k create clusterrole storage-admin --verb=get,list,watch,create,delete --resource=persistentvolumes,storageclasses

# ClusterRoleBinding 생성
k create clusterrolebinding michelle-binding --clusterrole=node-admin --user=michelle

# 권한 확인
k auth can-i delete nodes --as=michelle
```
* **주의**: RBAC `resources`에는 `pv`, `sc` 같은 줄임말이나 대문자 단수형(`PersistentVolume`)이 안 되며, **소문자 복수형 전체 이름**(`persistentvolumes`, `storageclasses`)만 가능.
* **실무 관리 팁**: 개인(`--user`)마다 바인딩을 추가하지 않고, **그룹(`--group=dev-team`)**에 한 번만 바인딩해 둔 뒤 사내 계정 시스템에서 그룹 멤버만 추가/제거함.

---

### 10.10 ServiceAccount & 토큰 마운트 보안 (Service Accounts)

#### 1) `User` vs `ServiceAccount` (`sa`)
* **`User`**: **사람**이 `kubectl`로 접속할 때 쓰는 계정 (`dev-user`, `michelle`).
* **`ServiceAccount` (`sa`)**: **파드 안의 프로그램**(`fluentbit`, `prometheus`, 대시보드 등)이 `kube-apiserver`에 요청할 때 쓰는 계정.
* 모든 네임스페이스에는 `default` ServiceAccount가 1개 자동 생성됨.

#### 2) 왜 이번 랩처럼 `automountServiceAccountToken: false` + `projected` 볼륨을 쓰나? (보안 이유)
* 기본값(`true`)이면 **모든 파드에 무조건** API 서버 접속 토큰(`/var/run/secrets/kubernetes.io/serviceaccount/token`)이 자동으로 꽂힘.
* 만약 해커가 아무 파드(예: 웹서버) 하나를 뚫고 들어가면, 그 안에 꽂혀있는 토큰을 훔쳐 `kube-apiserver`를 공격할 수 있음.
* 그래서 실무 보안 모범 사례(Best Practice)는:
  1. `ServiceAccount`의 자동 마운트를 끄고 (`automountServiceAccountToken: false`)
  2. 정말 API 서버 통신이 필요한 파드(`web-dashboard`)에만 `projected` 볼륨(`serviceAccountToken`)으로 직접 꽂아줌.

#### 3) 실전 명령어 정리
```bash
# 1) ServiceAccount 생성
k create serviceaccount dashboard-sa

# 2) 일회성 토큰 발급 (수동 로그인 테스트용)
k create token dashboard-sa

# 3) Deployment에 ServiceAccount 지정 (한 줄 변경)
k set serviceaccount deployment web-dashboard dashboard-sa
# (참고: k set image / k set env 도 같은 방식)

# 4) 자동 마운트 끄기
k edit sa dashboard-sa   # automountServiceAccountToken: false 추가
```

---

### 10.11 Image Security (Private Registry & imagePullSecrets)

#### 1) 전체 흐름 (왜 이렇게 하나?)
1. 회사 내부의 비공개(Private) 저장소에서 이미지를 받으려면 로그인이 필요함.
2. **`docker-registry` 타입의 Secret**에 서버 주소, 아이디, 비밀번호를 저장해 둠.
3. 파드 스펙(`spec.template.spec`)에 **`imagePullSecrets`**를 연결해 주면, 쿠버네티스가 그 로그인 정보를 꺼내서 이미지를 받아옴.

#### 2) 이미지 주소 구조
```text
myprivateregistry.com:5000 / nginx : alpine
└────── 저장소 주소 ──────┘   └이름┘  └태그(버전)┘
```
* 앞의 저장소 주소가 없으면 기본값 `docker.io/library/`에서 공개 이미지를 받음.
* **실무 트러블슈팅**: 파드가 `ErrImagePull` / `ImagePullBackOff`로 멈추면, Private 저장소인데 `imagePullSecrets`가 빠졌거나 Secret 이름이 틀렸는지 확인.

#### 3) 실전 명령어 & YAML
```bash
# 1) docker-registry Secret 생성 (이름: private-reg-cred)
k create secret docker-registry private-reg-cred \
  --docker-server=myprivateregistry.com:5000 \
  --docker-username=dock_user \
  --docker-password=dock_password

# 2) 이미지 변경 (한 줄 또는 k edit deploy web)
k set image deployment web nginx=myprivateregistry.com:5000/nginx:alpine
```
```yaml
# Deployment의 spec.template.spec 아래에 추가
    spec:
      imagePullSecrets:
      - name: private-reg-cred
      containers:
      - name: nginx
        image: myprivateregistry.com:5000/nginx:alpine
```

---

### 10.12 Security Contexts (`runAsUser` & `capabilities`)

#### 1) 왜 쓰나? (출제 의도 & 실무)
* 컨테이너는 기본값이 `root`(UID `0`)로 실행됨 → 보안상 일반 유저(`runAsUser: 1010`)로 제한하거나, `privileged: true` 대신 꼭 필요한 권한(`SYS_TIME`, `NET_ADMIN`)만 쪼개서 부여(`capabilities`).

#### 2) 핵심 규칙 2가지
1. **우선순위 (Pod vs Container)**:
   * `spec.securityContext` (Pod 전체)와 `spec.containers[].securityContext` (특정 컨테이너) 둘 다 있으면 **Container 레벨이 Pod 레벨을 덮어씀 (Container > Pod)**.
   * 컨테이너에 따로 없으면 Pod 레벨 값을 물려받음.
2. **`capabilities` 위치 제한**:
   * `capabilities`는 **Pod 레벨에 적을 수 없고, 반드시 Container 레벨에만** 적어야 함.

#### 3) 실행 중인 파드 수정 & 검증 팁
* 실행 중인 파드의 `securityContext`는 `k edit`으로 바꿀 수 없으므로, 추출 후 강제 재생성:
  ```bash
  k get pod ubuntu-sleeper -o yaml > ubuntu-sleeper.yaml
  # 주의: 추출한 YAML 아래쪽에 기존 `securityContext: {}` 가 있으면 지워야 덮어쓰기 안 됨!
  k replace --force -f ubuntu-sleeper.yaml
  ```
* **검증**: 숫자 UID(`1010` 등)는 이름이 없어서 `whoami`가 실패(`No such id`)하므로 **`k exec <파드> -- id`**로 확인.
* `k exec -it <파드> -- bash`(들어가서 대화형 작업) vs `k exec <파드> -- id`(한 줄만 실행 후 바로 종료).
* `capabilities` YAML:
  ```yaml
    containers:
    - name: ubuntu
      securityContext:
        capabilities:
          add: ["SYS_TIME", "NET_ADMIN"]
  ```

---

### 10.13 Network Policies 기본 조회

* **`NetworkPolicy` (`netpol`) 조회**:
  ```bash
  kubectl get netpol -A          # 전체 네임스페이스 조회
  kubectl get netpol             # 현재(default) 네임스페이스 조회
  ```
* 기본 랩에서는 `payroll-policy` 1개가 사전에 배포되어 있으며, `k get netpol -A --no-headers | wc -l`로 헤더 제외 개수를 바로 셀 수 있음.

---

### 10.14 Custom Resource Definition (CRD) & Custom Resource (CR)

#### 1) 개념 3단 세트 (왜 쓰나?)
* **CRD (설계도 / 신청서 양식)**: 쿠버네티스 기본 리소스(`Pod`, `Deployment`) 외에 사용자가 원하는 새 리소스 종류를 API에 등록.
  * `spec.scope`: `Namespaced`(네임스페이스 안) 또는 `Cluster`(클러스터 전체) 둘 다 가능.
  * `metadata.name`: 반드시 `<plural>.<group>` 형식 (예: `internals.datasets.kodekloud.com`).
  * `openAPIV3Schema` (`Spec → Properties`): 이 리소스 YAML의 `spec:` 아래에 어떤 필드와 타입(`string`, `integer` 등)을 쓸 수 있는지 정의.
* **CR (주문서 / 신청서 제출)**: 등록된 CRD 양식에 맞춰 실제로 만든 리소스 (`k apply -f custom.yaml`).
* **Controller / Operator (요리사 파드)**: CR 주문서를 감시하다가 실제 작업(예: `cert-manager` 인증서 발급, `ArgoCD` 앱 배포)을 수행하는 파드. (`Deployment`/`Service`는 기본 내장 `kube-controller-manager`가 처리하고, CR은 외부 컨트롤러 파드가 처리.)

#### 2) 실전 조회 & 작성 팁
```bash
# 등록된 CRD 목록 및 스키마(Properties) 확인
k get crd
k describe crd collectors.monitoring.controller   # Spec → Properties에서 spec 필드 확인

# 커스텀 리소스 조회 (CRD에 정의된 shortNames 사용 가능)
k get int
```
```yaml
# 커스텀 리소스(CR) 작성 예시 (5번 문제)
apiVersion: traffic.controller/v1
kind: Global
metadata:
  name: datacenter
spec:
  dataField: 2
  access: true
```

---

### 10.15 Persistent Volumes & Claims (`hostPath`, PV, PVC 바인딩)

#### 1) 컨테이너 접속 팁 (`bash` vs `sh`)
* 가벼운 이미지(Alpine 등)는 `bash`가 없어서 `exec: "bash": executable file not found` 에러가 남 → **`k exec -it <파드> -- sh`** 사용.

#### 2) `hostPath` 볼륨 (`volumes` vs `volumeMounts`)
```text
[호스트(노드)]                       [파드 안]
/var/log/webapp   ◀── 연결 ──▶   /log
(volumes: hostPath)             (volumeMounts: mountPath)
```
* `volumes.name`과 `volumeMounts.name`은 우리가 마음대로 짓는 연결고리 이름(예: `log-volume`)이며, **두 곳의 이름만 똑같으면** 서로 연결됨.
* `hostPath` 폴더가 노드에 없더라도 파드를 띄우면 쿠버네티스가 자동으로 생성함.
* `k get pod -o yaml`에서 위쪽 **`spec:`**만 우리가 수정하는 영역이고, 아래쪽 **`status:`**는 현재 상태 보고서이므로 무시하면 됨.
* `hostPath` 문법 주의 (`hostPath:` 아래 한 줄 내려서 `path:`):
  ```yaml
    volumes:
    - name: log-volume
      hostPath:
        path: /var/log/webapp
  ```

#### 3) PV vs PVC 바인딩 원리 & 트러블슈팅
* **`create -f` vs `apply -f`**: 둘 다 YAML로 생성 가능(`pv`는 `k create pv` 명령어가 없어 YAML 작성 후 `apply -f` 사용).
* **PV와 PVC의 이름은 달라도 됨** (`pv-log` ⇄ `claim-log-1`). 대신 아래 조건이 맞아야 **`Bound`** 됨:
  1. **용량**: PVC 요청량 ≤ PV 용량 (`50Mi ≤ 100Mi` OK)
  2. **Access Modes**: 일치해야 함 (`ReadWriteMany` vs `ReadWriteOnce` → 불일치 시 `Pending`)
  3. **StorageClass**: 둘 다 같아야 함
* **상태값 3가지**: `Available`(빈 땅) / `Pending`(짝 찾는 중) / `Bound`(1:1 연결 완료).
* **`k describe pvc`에서 `Access Modes`가 빈칸으로 보일 때**: `Pending` 상태일 때는 빈칸으로 나오므로, 실제 요청한 `accessModes`를 보려면 **`k get pvc <이름> -o yaml`**로 확인.
* PVC의 `accessModes` 등은 생성 후 수정이 안 되므로 수정 후 **`k replace --force -f <파일>`**로 삭제 후 재생성.

---

### 10.16 StorageClass (동적/수동 프로비저닝, `WaitForFirstConsumer`)

#### 1) StorageClass (`sc`) 개념 (자판기 비유)
* **PV만 쓸 때 (수동)**: 관리자가 미리 PV를 손으로 만들어 둬야 함.
* **일반 StorageClass** (예: `rancher.io/local-path`): **자판기**. PVC만 요청하면 `PROVISIONER`가 PV를 자동으로 즉석 생성해서 연결.
* **`kubernetes.io/no-provisioner`** (예: `local-storage`): **기계 없는 빈 진열대**. 동적 생성 미지원 → 관리자가 수동 PV를 만들어 둬야 함.
  * 그래도 만드는 이유: ① `default` SC와 섞이지 않게 하는 이름표 역할 ② `WaitForFirstConsumer` 예약 규칙 적용.

#### 2) `Provisioner`와 `VolumeBindingMode`
* **`Provisioner`**: 실제로 어느 스토리지 엔진(Portworx, AWS EBS, 로컬 디스크 등)이 디스크를 만들어 주는지 나타내는 드라이버 이름 (`k get sc` / `k describe sc`).
* **`VolumeBindingMode`**:
  * `Immediate`: PVC 만들자마자 즉시 바인딩.
  * **`WaitForFirstConsumer`**: 이 PVC를 사용하는 **파드가 스케줄링될 때까지** 바인딩을 미룸 (파드 뜨기 전엔 `Pending`이 정상).

#### 3) StorageClass YAML 주의점 (`spec:` 없음!)
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: delayed-volume-sc
provisioner: kubernetes.io/no-provisioner      # top-level 필드
volumeBindingMode: WaitForFirstConsumer        # top-level 필드
```

---

### 10.17 Networking Explore Environment (`ip a`, `ip r`, `ss`, `etcd` 포트)

#### 1) 노드의 네트워크 인터페이스 구분 (`ip a`)
| 인터페이스 | 역할 |
| :--- | :--- |
| **`eth0`** | **실제 노드 간 통신용 랜카드** (`k get nodes -o wide`의 `INTERNAL-IP`가 붙어 있음) |
| **`lo`** | `127.0.0.1` (`localhost`) 자기 자신 통신용 |
| **`cni0`** | 이 노드 안의 파드들을 묶어주는 **가상 스위치(브리지)** |
| **`veth...`** | 파드 1개당 1개씩 생겨서 `cni0`에 꽂히는 **가상 랜선** |
| **`flannel.1`** | 다른 노드 파드와 통신할 때 쓰는 **VXLAN 터널** |

* MAC 주소 확인: `ip link show eth0` (`link/ether` 옆 값, 소문자로 출력됨).

#### 2) 라우팅 테이블 읽기 (`ip r`)
* **`default via 169.254.1.1 dev eth0`**: 모르는 외부 IP(구글 등)는 `eth0`를 통해 기본 게이트웨이(`169.254.1.1`)로 나감.
* **`172.17.0.0/24 dev cni0`**: 우리 노드 안의 파드 대역은 `cni0`로 직접 전달.
* **`172.17.1.0/24 via ... dev flannel.1`**: 다른 노드 파드 대역은 `flannel.1` 터널로 전달.

#### 3) `ss` 옵션 & `etcd` 포트 3개
* `ss` 옵션: `-t`(TCP), `-u`(UDP), `-n`(숫자 그대로), **`-l`(LISTEN만)**, **`-a`(LISTEN + ESTAB 둘 다)**, `-p`(프로그램 이름).
* 실시간 연결(`ESTAB`)을 볼 때는 `-l`을 빼고 **`ss -tnp | grep etcd`** 또는 **`ss -tanp | grep etcd`** 사용.
* `etcd` 포트 3개:
  * **`2379`**: **`kube-apiserver`가 접속하는 클라이언트 포트** (`ESTAB` 연결이 가장 많음)
  * **`2380`**: `controlplane`이 여러 대일 때 `etcd`끼리 동기화하는 peer 포트
  * **`2381`**: 상태 체크(`/livez`, `/readyz`) 및 메트릭 포트

---

### 10.18 CNI & 파드 생성 전체 흐름 (`CRI`, `CNI` 경로 구분)

#### 1) `CRI` vs `CNI`
* **CRI (Container Runtime Interface)**: `kubelet`이 컨테이너를 띄우기 위해 `containerd`에게 명령을 내리는 소켓 경로.
  * 확인: `grep -i endpoint /var/lib/kubelet/config.yaml` → `unix:///var/run/containerd/containerd.sock`
  * 경로를 못 외워도 **`ps aux | grep kubelet`** 쳐보면 `kubelet`이 쓰는 설정/인증서 경로가 전부 나옴.
* **CNI (Container Network Interface)**: 컨테이너가 뜬 뒤 IP와 가상 랜선(`veth`)을 붙여주는 플러그인.

#### 2) CNI 경로 2개 구분 (`bin` vs `net.d`)
| 경로 | 역할 | 내용 예시 |
| :--- | :--- | :--- |
| **`/opt/cni/bin/`** | CNI **실행 파일(binaries)** 보관 | `flannel`, `bridge`, `loopback`, `portmap` |
| **`/etc/cni/net.d/`** | CNI **설정 파일(config)** 보관 (`.d` = 설정 파일 모음 폴더) | `10-flannel.conflist` (`"type": "flannel"`) |

* `.d` 폴더 안의 파일은 앞 숫자(`10-`)가 작은 순서대로 읽힘.

#### 3) 파드 하나가 뜰 때의 전체 큰 그림
```text
[나] kubectl apply -f pod.yaml  (~/.kube/config)
  │
  ▼
[1. kube-apiserver :6443]  ── 인증/인가 검사 → [etcd :2379] 저장
  │
  ▼
[2. kube-scheduler]  ── 노드(node01) 배정
  │
  ▼
[3. node01 kubelet]  ── /var/lib/kubelet/config.yaml 읽음
  ├─▶ [CRI] /var/run/containerd/containerd.sock → 컨테이너 실행 + SA 토큰 마운트
  └─▶ [CNI] /etc/cni/net.d/10-flannel.conflist 읽고 /opt/cni/bin/flannel 실행
        └─ veth 가상 랜선을 cni0 브리지에 연결 + 파드 IP 부여 (노드 간엔 flannel.1)
```

---

### 10.19 Networking CNI (`Flannel` → `Calico` 교체 & `NetworkPolicy` 적용)

#### 1) 핵심 교훈
* **모든 CNI가 `NetworkPolicy`를 지원하는 것은 아님**: **`Flannel`**은 가볍고 단순하지만 `NetworkPolicy`를 지원하지 않아 차단 정책이 있어도 통신이 뚫림.
* `NetworkPolicy`를 실제로 적용하려면 **`Calico`**, `Cilium`, `Weave` 등 지원하는 CNI를 써야 함.

#### 2) Flannel 완전 삭제 순서 (파드만 지우면 DaemonSet이 다시 살림)
```bash
k get ds,cm -n kube-flannel
k delete ds -n kube-flannel kube-flannel-ds
k delete cm -n kube-flannel kube-flannel-cfg     # 설정 찌꺼기 제거
rm /etc/cni/net.d/10-flannel.conflist           # 노드에 남은 CNI 설정 파일 제거
```

#### 3) Calico (`v3.31.6`) 설치 (Operator + CRD + CR 실전)
* **CRD + Operator**: `kubectl create -f`로 설치 (`operator-crds.yaml`, `tigera-operator.yaml`). 문서 URL의 버전을 요구 버전(`v3.31.6`)으로 맞춰야 함.
* **CR (`custom-resources.yaml`)**: `cidr` 기본값 `192.168.0.0/16`을 클러스터 Pod CIDR(**`172.17.0.0/16`**)로 수정한 뒤 `kubectl create -f custom-resources.yaml`.
* CNI 교체 후 기존 파드를 재시작하면 `NetworkPolicy`가 정상 동작해 차단(`Connection timed out`)됨.

---

### 10.20 Service Networking (3가지 IP 대역, `kube-proxy` 모드)

#### 1) 클러스터의 3가지 IP 대역 구분 & 확인 위치
| 구분 | 예시 (이번 랩) | 정확한 확인 명령 |
| :--- | :--- | :--- |
| **노드 IP** (`eth0`) | `10.244.127.219/32` | `ip a show eth0` |
| **파드 IP 대역** (Pod CIDR) | `172.17.0.0/16` | `grep cluster-cidr /etc/kubernetes/manifests/kube-controller-manager.yaml` |
| **서비스 IP 대역** (Service CIDR) | `172.20.0.0/16` | `grep service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml` |

* `coredns`도 일반 파드이므로 파드 대역(`172.17.x.x`)에서 IP를 받고, `kube-apiserver` 등은 `hostNetwork`라 노드 IP(`10.244.x.x`)를 그대로 씀.

#### 2) `kube-proxy` 동작 원리 & 모드 3가지
* **배치 방식**: 모든 노드마다 방화벽 규칙을 써야 하므로 **`DaemonSet`**으로 배포 (`Controlled By: DaemonSet/kube-proxy`).
* **실제 통신 시 `kube-proxy`를 거치나?**: **`iptables` / `ipvs` 모드에서는 거치지 않음!**
  1. **평상시 준비**: `kube-proxy`가 `kube-apiserver`를 감시하다가 새 서비스/파드가 생기면 노드 커널에 **`iptables` 표지판**을 세워둠.
  2. **실제 통신**: 요청 → 커널 `iptables` 표지판 → 목적지 파드 직진 (`kube-proxy`나 `apiserver`를 안 거침).
* **모드 3가지** (고속도로 톨게이트 비유):
  * **`iptables`** (기본값): 커널에 표지판을 세워두고 위에서부터 순서대로 읽음.
  * **`ipvs`**: 순서대로 안 읽고 해시 테이블로 바로 찾아서 대규모 클러스터에서 빠름.
  * **`userspace`** (옛날 방식): 모든 트래픽이 `kube-proxy` 프로세스를 직접 거쳐서 느림.
* **실제 켜진 모드 확인**: `k logs -n kube-system <kube-proxy파드> | grep -i proxier` → `"Using iptables Proxier"` (`logs`는 장애뿐 아니라 시작 시 적용된 설정 확인에도 유용).

---

### 10.21 CoreDNS & 서비스 DNS 규칙 (`Corefile`, `cluster.local`, `nslookup`)

#### 1) CoreDNS 구조 (`kube-system` 네임스페이스)
* 파드 IP는 계속 바뀌므로, 앱은 **`Service` 이름**으로 통신하고 **`CoreDNS`**(클러스터 내부 전화번호부)가 서비스 이름을 ClusterIP로 변환해 줌.
* **배치 방식**: `DaemonSet`이 아니라 **`Deployment` (`replicas: 2`)**로 배포됨 (`DaemonSet`은 `kube-proxy` + CNI 2개뿐).
* **Service 주소**: `kube-system`의 **`kube-dns` Service** (`53/UDP,TCP`). 파드 `/etc/resolv.conf`의 `nameserver`에 자동 등록됨.
* **설정 파일 위치**: CoreDNS **파드 내부** `/etc/coredns/Corefile` (`coredns` ConfigMap이 마운트됨). 초경량 이미지라 `exec` 대신 `k describe deploy coredns -n kube-system` (`Args: -conf /etc/coredns/Corefile`, `Mounts:`) 또는 `k describe cm coredns -n kube-system`으로 확인.

#### 2) `cluster.local` & 서비스 DNS 이름 규칙
* **`cluster.local`**: 외부 인터넷(`google.com`, `forward . /etc/resolv.conf`)과 클러스터 내부 주소를 구분하는 **클러스터 기본 루트 도메인**.
* **서비스 풀네임 4칸**: `<서비스이름>.<네임스페이스>.svc.cluster.local`
  * 같은 네임스페이스 안: `web-service`, `web-service.default`, `web-service.default.svc` 모두 가능.
  * 다른 네임스페이스(`payroll`): **`mysql.payroll`**, `mysql.payroll.svc`, `mysql.payroll.svc.cluster.local` 가능.
  * **불가능 예시**: `web-service.default.pod` (서비스에 `.pod` 붙임), `web-service.payroll.svc.cluster` (`.local` 빠짐).
* **파드 `/etc/resolv.conf`의 `search` 자동 완성**: `내ns.svc.cluster.local`, `svc.cluster.local`, `cluster.local` 꼬리표를 자동으로 붙여서 조회.

#### 3) 트러블슈팅 & 실전 명령
* **다른 네임스페이스 DB 연결 오류**: `k get svc -A`로 DB 네임스페이스 확인 → 앱의 `DB_Host`를 `mysql`에서 **`mysql.<네임스페이스>`**로 수정 (`k edit deploy` 또는 `k set env deploy`).
* **DNS 조회 테스트 및 호스트 파일 저장**:
  ```bash
  k exec hr -- nslookup mysql.payroll > /root/CKA/nslookup.out
  ```
* `k edit`으로 YAML 직접 수정해도 완전히 동일하며, `set`은 `set image` / `set env` / `set serviceaccount`처럼 한 줄만 바꿀 때 쓰는 단축 명령.
* **`k exec` 공식 & `>` 저장 위치 구분**:
  * 공식: `k exec [옵션] <파드이름> -- <파드 안에서 실행할 명령>` (`pods/hr`과 `hr` 동일, 한 줄 실행 후 끝낼 땐 `-it` 생략).
  * `k exec hr -- nslookup mysql.payroll > /root/CKA/nslookup.out`: 따옴표 바깥의 `>`는 **`controlplane` 호스트의 bash**가 가로채서 실행하므로 `controlplane` 노드에 저장됨 (파드 안과 파일이 공유되는 게 아니라 출력 글자만 네트워크로 받아와서 저장).
  * 반대로 파드 내부에 저장하려면 `k exec hr -- sh -c "nslookup ... > /tmp/out"`처럼 따옴표 안에 `>`를 넣어야 함.

---

### 10.22 Ingress (`Ingress Controller` vs `Ingress` 리소스, `pathType`, `rewrite-target`)

#### 1) `Ingress Controller` vs `Ingress` 리소스
* **`Ingress` 리소스** (`k get ingress -A`): "이 주소(`/wear`, `/stream`, `/eat`)로 오면 저 서비스로 보내라"고 적힌 **안내 표지판(규칙)**. 앱들이 있는 네임스페이스(`app-space`, `critical-space`)에 생성. (`k get all`에는 포함 안 됨.)
* **`Ingress Controller`** (`traefik` 네임스페이스의 `traefik` 파드 + `NodePort` Service): 그 표지판을 읽고 **실제로 외부 요청을 받아 내부 서비스로 안내해 주는 문지기 파드**.
* **`nginx` 이름의 정체**: 어떤 Ingress Controller를 쓸지 고르는 이름표(`IngressClass`). 이 클러스터는 `Traefik`이 `nginx` 클래스 역할을 수행.

#### 2) 주요 설정 필드 4가지
* **`Host`**: 도메인 이름 (`www.google.com` 등). 지정 안 하면 **`*` (All Hosts)**.
* **`Default backend`**: 규칙에 없는 경로(예: `/`)로 들어왔을 때 넘겨주는 기본 404 서비스. Ingress에 없으면 컨트롤러 설정(`k describe deploy -n traefik` → `--providers.kubernetesingressnginx.defaultbackendservice=app-space/default-backend-service`)을 따름.
* **`pathType` (필수)**:
  * **`Prefix`**: 해당 경로로 **시작하는 모든 주소** 매칭 (`/eat`, `/eat/menu` 등, 실무 99%).
  * **`Exact`**: 정확히 일치하는 주소만 매칭.
* **`nginx.ingress.kubernetes.io/rewrite-target: /`**: 손님은 `/pay`로 들어오지만 백엔드 앱은 `/`에서 서비스할 때, `/pay`를 떼고 `/`로 바꿔서 전달하는 어노테이션.

#### 3) 실전 명령어 (`k edit` & `k create ingress`)
```bash
# 기존 Ingress 수정 (경로 변경 / 추가)
k edit ingress ingress-wear-watch -n app-space

# 새 Ingress 한 줄 생성 (--rule 뒤에 * 붙이면 Prefix, 어노테이션 포함)
k create ingress critical-ingress -n critical-space \
  --rule="/pay*=pay-service:8282" \
  --annotation="nginx.ingress.kubernetes.io/rewrite-target=/"
```
* **포트 주의**: Ingress 백엔드 포트는 파드의 컨테이너 포트(`8080`)가 아니라 **Service 포트(`8282`)**를 적어야 함.

---

### 10.23 Ingress Networking 2 (`Host` 기반 라우팅, TLS Termination, SSL Redirect)

#### 1) 전체 트래픽 워크플로우 (`app.kodekloud.local` 예시)
```text
손님 접속 → service/traefik (NodePort) → pod/traefik (문지기, nginx 담당)
  → web-app-ingress (규칙표 확인: host + tls + annotations)
  → service/web-app:80 → pod/web-app
```
* **`k get all` 주의**: `all`은 "모든 네임스페이스"가 아니라 **현재 네임스페이스 안의** 주요 리소스(`Pod`, `Service`, `Deployment`, `ReplicaSet`)만 뜻함. 전체 네임스페이스는 `k get all -A` (`Secret`, `Ingress`는 별도 조회).

#### 2) `k create ingress` 공식 (`--class`, `--rule`)
```bash
k create ingress web-app-ingress -n webapp \
  --class=nginx \
  --rule="app.kodekloud.local/*=web-app:80"
```
* **`--class=nginx`**: `spec.ingressClassName: nginx` 추가.
* **`--rule="도메인/경로*=서비스:포트"`**: `/*`처럼 `*`를 붙이면 `Prefix`, 안 붙이면 `Exact`. (까먹으면 `k create ingress -h`로 예시 확인.)

#### 3) TLS Termination (`spec.tls`) & SSL Redirect (`annotations`)
* **TLS Termination**: 앞단 Ingress Controller(`traefik`)가 HTTPS 암호화를 풀어주고, 뒤쪽 `Service`에는 일반 HTTP로 넘겨주는 방식.
  * 인증서(`tls.crt`, `tls.key`)는 같은 네임스페이스 안의 **`tls` Secret**(`app-tls`)에 보관 (`cert-manager` 또는 `openssl` + `k create secret tls`로 생성).
  ```yaml
  spec:
    ingressClassName: nginx
    tls:
    - hosts:
      - app.kodekloud.local
      secretName: app-tls
  ```
* **HTTP → HTTPS 자동 리다이렉트 (`annotations`)**:
  * 일반 리소스에서는 `annotations`가 단순 메모지만, Ingress에서는 문지기(`traefik`)가 추가 기능 스위치로 읽어감 (`"true"`처럼 반드시 문자열 따옴표 사용, 줄 내려서 들여쓰기).
  ```bash
  k annotate ingress web-app-ingress -n webapp nginx.ingress.kubernetes.io/ssl-redirect="true"
  ```
* **확인**: `k describe ingress -n webapp web-app-ingress` 및 `curl -Lk https://app.kodekloud.local` (`-L`: 리다이렉트 따라가기, `-k`: 사설 인증서 허용).

---

### 10.24 Gateway API (`GatewayClass`, `Gateway`, `HTTPRoute`)

#### 1) Ingress 대비 장점 (왜 나왔나?)
* 기존 `Ingress`는 HTTP/HTTPS만 지원하고, 고급 기능을 컨트롤러마다 다른 비표준 `annotations`로 처리해야 했음.
* **Gateway API**는 **고급 라우팅**과 **멀티 프로토콜(`HTTP`, `HTTPS`, `TCP`, `UDP`, `gRPC`)**을 쿠버네티스 공식 표준으로 지원 (`ICMP`는 미지원).

#### 2) 3단 구조 & 컨트롤러 동작 방식
| 리소스 | 역할 | 범위 |
| :--- | :--- | :--- |
| **`GatewayClass`** | **어떤 컨트롤러(`controllerName`)가 구현할지** 정의 (= `IngressClass`) | Cluster-scoped (네임스페이스 없음) |
| **`Gateway`** | **문 열기** (포트, 프로토콜, TLS, `allowedRoutes`) — 인프라 팀 담당 | Namespaced |
| **`HTTPRoute`** | **리버스 프록시 길 안내** (`/wear` → `wear-service:8080`) — 개발 팀 담당 | Namespaced |

* **`allowedRoutes` (`Gateway`)**: 어느 네임스페이스의 Route가 이 Gateway에 붙을 수 있는지 지정 (`from: All` / `Same` / `Selector`).
* **컨트롤러 동작**: `nginx-gateway` 컨트롤러 파드가 `Gateway` 생성을 감지해 실제 프록시/포트를 열고(`Programmed: True`), `HTTPRoute`를 읽어 리버스 프록시 라우팅 규칙을 자동 반영함.

#### 3) 실전 YAML (`Gateway` & `HTTPRoute`)
```yaml
# 1) Gateway (nginx-gateway 네임스페이스)
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nginx-gateway
  namespace: nginx-gateway
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: All
---
# 2) HTTPRoute (default 네임스페이스 → 다른 네임스페이스 Gateway에 연결)
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: frontend-route
  namespace: default
spec:
  parentRefs:
  - name: nginx-gateway
    namespace: nginx-gateway   # 다른 네임스페이스이므로 필수
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: frontend-svc
      port: 80
```
* **설치 순서 (NGINX Gateway Fabric v1.6.1)**: Gateway API 표준 CRD (`v1.2.1`) → NGINX CRD → 컨트롤러 Deploy → `nginx-gateway` Service NodePort `30080`/`30081` 패치.

---

### 10.25 Cluster Installation using Kubeadm (4단계 전체 조립 흐름)

빈 리눅스 서버 2대(`controlplane`, `node01`)를 연결해 하나의 쿠버네티스 클러스터로 조립하는 전 과정.

#### 1단계: 재료와 공구 준비 (양쪽 노드)
* **왜?**: 처음엔 둘 다 깡통 우분투 서버라서, 포크레인(`kubeadm`)·현장 반장(`kubelet`)·리모컨(`kubectl`)과 커널 네트워크 스위치를 먼저 켜야 함. (아직 조립 전이라 `k get nodes` 시 0개/에러.)
* **커널 파라미터 (`sysctl`, 양쪽)**: `net.ipv4.ip_forward=1` 적용 후 `sudo sysctl --system` (패킷 포워딩 허용).
* **저장소 등록 & 패키지 설치** (시험 시 공식 문서 `Installing kubeadm` 복사):
  * `pkgs.k8s.io` 저장소 키/리스트 추가 후 `kubelet=1.37.0-1.1`, `kubeadm=1.37.0-1.1` 설치 + `apt-mark hold` (버전 고정).
  * `kubectl`은 **`controlplane`에만** 설치 (`node01`은 제외).

#### 2단계: 마스터 노드(본관) 세우기 (`controlplane`)
* `kubeadm init`: 깡통 서버에 인증서(`/etc/kubernetes/pki/`)와 마스터 파드 4개(`/etc/kubernetes/manifests/`)를 최초 세팅.
  ```bash
  kubeadm init \
    --apiserver-advertise-address=<controlplane-eth0-IP> \
    --apiserver-cert-extra-sans=controlplane \
    --pod-network-cidr=172.17.0.0/16 \
    --service-cidr=172.20.0.0/16
  ```
* **`admin.conf` 복사 3줄** (`kubectl`이 기본으로 읽는 `~/.kube/config` 자리에 관리자 열쇠 복사):
  ```bash
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
  ```
* 출력된 `kubeadm join ...` 명령어(초대장) 확보 (나중에 재발급: `kubeadm token create --print-join-command`).

#### 3단계: 워커 노드(별관) 합류시키기 (`node01`)
* `ssh node01` 접속 후 아까 받은 `kubeadm join <master-ip>:6443 --token ... --discovery-token-ca-cert-hash ...` 실행 → `This node has joined the cluster` 확인 후 `exit`.
* 이 시점엔 CNI가 아직 없어 `k get nodes`에서 두 노드 모두 `NotReady`가 정상.

#### 4단계: 네트워크 도로(CNI) 깔아서 `Ready` 만들기
* `kube-flannel.yml` 다운로드 후 2곳 수정:
  1. `net-conf.json`의 `"Network"`를 `kubeadm init` 때 정한 **`172.17.0.0/16`**으로 변경.
  2. `args:` 아래에 **`- --iface=eth0`** 추가 (노드 간 통신 랜카드 고정).
* `kubectl apply -f kube-flannel.yml` → `kube-flannel-ds`와 `coredns`가 `Running`이 되면 두 노드 모두 **`Ready`** 전환.

---

### 10.26 Installing Helm & 기본 명령어 (`--debug`, `$HELM_DEBUG`, `helm get`)

#### 1) Helm 개념 & 필수 조건
* **Helm**: 쿠버네티스용 패키지 매니저(앱스토어). 복잡한 YAML 묶음(Chart)을 한 번에 설치/업그레이드/삭제.
* **필수 조건**: `kubectl`처럼 `~/.kube/config`를 읽어 API 서버와 통신하므로 **쿠버네티스 클러스터가 먼저 설치되어 있어야 함**.
* **설치 스크립트** (`controlplane`에만 설치):
  ```bash
  curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
  chmod 700 get_helm.sh
  ./get_helm.sh
  helm version
  ```

#### 2) 디버그 모드 & 도움말 팁
* **환경 변수**: **`$HELM_DEBUG`** (디버그 모드 실행 여부 확인/설정, `helm --help | grep -i debug`).
* **상세 출력(verbose output) 옵션**: **`--debug`** (`--verbose` 아님!). 에러 상세 원인과 실제 렌더링된 YAML 전체를 출력. (참고: `--dry-run`은 실제 설치 없이 모의 실행.)

#### 3) `helm get <하위명령> <릴리즈>` (`helm get --help`)
* **`values`**: 설치 시 넣은 설정값 (`replicas`, 포트 등)
* **`manifest`**: 실제 생성된 쿠버네티스 YAML 전체
* **`notes`**: 설치 직후 뜨는 사용 안내문
* **`hooks`**: 설치 전/후 자동 실행 Hook 리소스
* **`metadata`**: 릴리즈 기본/상태 정보
* **`all`**: 위 정보 전부 (`output`은 없는 하위 명령어!)

---

### 10.27 Using Helm to Deploy a Chart (검색, 저장소, 배포, 삭제)

#### 1) Chart vs Release 핵심 개념
* **Chart**: 클러스터에서 앱/도구/서비스를 실행하는 데 필요한 모든 리소스 정의가 담긴 **Helm 패키지(설계도)**.
* **Release**: 차트를 클러스터에 설치해 만든 **실행 인스턴스**. 같은 차트라도 릴리스 이름을 다르게 주면 **한 클러스터에 여러 번 중복 설치 가능**.
* 설치된 릴리스는 클러스터 리소스(Deployment, Service, Secret 등)를 점유하고 이름 중복 에러(`cannot re-use a name that is still in use`)를 유발하므로, 안 쓰는 릴리스는 반드시 `helm uninstall`로 정리.

#### 2) 검색 (`search hub` vs `search repo`)
* **`helm search hub <키워드>`**: 내 노드에 저장소 추가 여부와 상관없이 **Artifact Hub 전체**를 검색.
  * 결과 해석 시 `URL` 경로(`/packages/helm/<저장소>/...`)로 **공식 저장소**(예: `hashicorp`)와 제3자 복제 저장소(`warjiang`, `wenerme` 등)를 구분하고, `CHART VERSION`과 **`APP VERSION`** 열을 혼동하지 않도록 주의 (`helm search hub consul | head -n 5` 등).
* **`helm search repo <키워드>`**: 내 노드에 `helm repo add`로 **미리 등록한 저장소 안만** 검색.

#### 3) 저장소(Repository) & 릴리스(Release) 전체 흐름
* **저장소 관리**:
  ```bash
  helm repo add bitnami https://charts.bitnami.com/bitnami   # 저장소 등록
  helm repo list                                             # 등록된 저장소 목록
  helm repo update                                           # 저장소 차트 목록 최신화
  helm repo remove hashicorp                                 # 저장소 삭제
  ```
* **차트 설치 & 확인 & 삭제**:
  ```bash
  helm install amaze-surf bitnami/apache   # 릴리스 생성 (-n 없으면 default 네임스페이스)
  helm list -A                             # 전체 네임스페이스 릴리스/버전 확인 (-a 추가 시 모든 상태)
  helm status amaze-surf                   # 설치 시 뜬 STATUS, NOTES 다시 보기
  helm get all amaze-surf                  # 릴리스 이름 인자 필수 (YAML/values/notes 전부 출력)
  helm uninstall happy-browse              # 릴리스 삭제 (다른 네임스페이스면 -n <ns>)
  ```

---

### 10.28 Helm Upgrade & Rollback (`--version`, `helm history`, `REVISION`)

#### 1) 업그레이드 시 릴리스 개수 vs `REVISION`
* 기존 릴리스를 여러 번 `helm upgrade`해도 **릴리스 개수(1개)는 그대로 유지**되며, 같은 릴리스 안에서 **`REVISION` 번호만 증가** (`1 → 2 → 3 → 4 ...`).
* 특정 차트 버전으로 업그레이드할 때는 `--version`을 반드시 지정 (생략 시 최신 차트 버전이 적용됨).
  ```bash
  helm upgrade dazzling-web bitnami/nginx --version 18.3.6
  ```

#### 2) 롤백 (`helm rollback` & `helm history`)
* **이력 조회**: `helm history <릴리스명>`으로 각 리비전 상태와 차트 버전 확인.
* **롤백 실행**: 리비전 번호를 생략하면 **바로 직전 리비전**으로 되돌아감 (`helm rollback dazzling-web` = `helm rollback dazzling-web 3`).
  ```bash
  helm rollback dazzling-web
  ```
* **주의**: 롤백 시 `REVISION` 번호가 줄어드는 것이 아니라, **이전 상태를 복원한 새 리비전 번호(예: `4 → 5`)가 추가**됨.

---

### 10.29 Managing Directories (Kustomize 기초 & 계층형 디렉터리 구조)

#### 1) Kustomize가 필요한 이유 ("YAML 복사 지옥" 해결)
* 서비스가 커지면 `Deployment`, `Service`, `ConfigMap` 등 YAML이 수십 개로 늘어나고, `dev` · `staging` · `prod` 환경마다 조금씩 다른 값(`replicas`, 이미지 등)을 유지해야 함.
* **Helm**이 `{{ }}` 템플릿 문법을 쓰는 것과 달리, **Kustomize**는 **`kubectl`에 기본 내장**되어 있으며 **순수 YAML 그대로** 공통 원본(`base`) + 환경별 변경분(`overlay`)을 합쳐서 배포.

#### 2) 단일 `kustomization.yaml` → 계층형 구조로 개선
* **단일 방식 (루트에만 작성)**: `k8s/kustomization.yaml` 하나에 `db/db-depl.yaml` 등 모든 파일 경로를 나열. (`apiVersion`, `kind`는 생략 가능.)
* **계층형 방식 (실무 표준)**:
  1. 각 하위 폴더(`db/`, `message-broker/`, `nginx/`) 안에 자기 폴더 파일만 담은 `kustomization.yaml`을 생성.
  2. 루트(`k8s/kustomization.yaml`)에는 하위 폴더 이름만 나열:
     ```yaml
     resources:
     - db
     - message-broker
     - nginx
     ```
  * Kustomize는 `resources`에 디렉터리가 있으면 그 안의 `kustomization.yaml`을 자동으로 찾아 읽음.

#### 3) Kustomize 적용 명령어 (`-k` 주의!)
* 일반 YAML 적용은 `-f`, **Kustomize 디렉터리 적용은 `-k`**:
  ```bash
  kubectl apply -k /root/code/k8s
  ```

---

### 10.30 Kustomize Transformers (`labels`, `namePrefix`, `commonAnnotations`, `images`)

#### 1) 개념 & 결과 미리보기 (`kustomize build`)
* **Transformers**: 원본 Deployment/Service YAML을 직접 수정하지 않고, `kustomization.yaml`에 규칙만 추가해 리소스를 일괄 변환하는 기능.
* **미리보기**: 클러스터에 적용(`apply`)하기 전에 변환 결과를 확인하려면:
  ```bash
  kustomize build /root/code/k8s
  ```

#### 2) 주요 Transformer 문법 정리
* **공통 라벨 (`labels` / `commonLabels`)**:
  ```yaml
  labels:
  - pairs:
      sandbox: dev
    includeSelectors: true
  ```
* **이름 접두사/접미사 (`namePrefix` / `nameSuffix`)**: 특정 폴더(`k8s/db/kustomization.yaml`)에 적으면 해당 범위 리소스 이름 앞에만 붙음.
  ```yaml
  namePrefix: data-
  ```
* **네임스페이스 일괄 지정 (`namespace`)**:
  ```yaml
  namespace: logging
  ```
* **공통 어노테이션 (`commonAnnotations`)**: 선택자(`Selector`)가 아닌 사람/도구 참고용 메타정보를 일괄 추가. (특정 폴더만 적용하려면 루트가 아닌 해당 하위 폴더 `kustomization.yaml`에 각각 추가.)
  ```yaml
  commonAnnotations:
    owner: bob@gmail.com
  ```
* **이미지/태그 교체 (`images`)**:
  * 이미지 이름 변경 (`newName`):
    ```yaml
    images:
    - name: postgres
      newName: mysql
    ```
  * 태그만 변경 (`newTag`): 숫자처럼 보이는 태그는 YAML이 숫자로 해석해 실패하므로 **반드시 따옴표로 감싸 문자열로 작성**.
    ```yaml
    images:
    - name: nginx
      newTag: "1.23"
    ```






























