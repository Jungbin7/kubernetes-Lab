# 11. Troubleshooting & Other Topics

## 랩 진행 체크리스트
- [ ] Practice Test: Application Failure
- [ ] Practice Test: Control Plane Failure
- [ ] Practice Test: Worker Node Failure
- [ ] Practice Test: Troubleshoot Network
- [ ] Practice Test: JSON Path in Kubernetes

---

## 핵심 개념 및 복습 노트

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
