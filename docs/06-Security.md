# 06. Security

## 랩 진행 체크리스트
- [ ] Practice Test: View Certificate Details
- [ ] Practice Test: Certificates API
- [ ] Practice Test: KubeConfig
- [ ] Practice Test: Role Based Access Controls
- [ ] Practice Test: Cluster Roles
- [ ] Practice Test: Service Accounts
- [ ] Practice Test: Image Security
- [ ] Practice Test: Security Contexts
- [ ] Practice Test: Network Policies
- [ ] Practice Test: Custom Resource Definition

---

## 핵심 개념 및 복습 노트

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
