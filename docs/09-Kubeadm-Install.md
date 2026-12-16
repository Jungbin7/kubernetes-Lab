# 09. Install Kubernetes the kubeadm way

## 랩 진행 체크리스트
- [ ] Practice Test: Cluster Installation using Kubeadm

---

## 핵심 개념 및 복습 노트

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
