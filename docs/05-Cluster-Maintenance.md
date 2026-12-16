# 05. Cluster Maintenance

## 랩 진행 체크리스트
- [ ] Practice Test: OS Upgrades
- [ ] Practice Test: Cluster Upgrade Process
- [ ] Practice Test: Backup and Restore Methods

---

## 핵심 개념 및 복습 노트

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
