# 08. Networking

## 랩 진행 체크리스트
- [ ] Practice Test: Explore Environment
- [ ] Practice Test: CNI
- [ ] Practice Test: Networking CNIs
- [ ] Practice Test: Service Networking
- [ ] Practice Test: CoreDNS in Kubernetes
- [ ] Practice Test: CKA - Ingress Networking - 1
- [ ] Practice Test: CKA - Ingress Networking - 2
- [ ] Lab: Gateway API

---

## 핵심 개념 및 복습 노트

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
