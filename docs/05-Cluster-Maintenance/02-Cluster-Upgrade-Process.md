# Cluster Upgrade Process

## 1. `kubeadm`이란 무엇인가?
* **kubeadm**은 쿠버네티스 클러스터를 초기화(`init`), 노드 합류(`join`), 버전 업그레이드(`upgrade`)할 때 사용하는 클러스터 관리 도구입니다.
* `kubectl`이 클러스터 내부 리소스를 다루는 클라이언트라면, `kubeadm`은 클러스터 자체의 버전을 올리고 Control Plane 컴포넌트를 재구성하는 도구입니다.

---

## 2. 업그레이드 기본 원칙과 순서
* **마이너 버전 업그레이드 규칙**: 한 번에 1개 마이너 버전씩만 업그레이드합니다. 예를 들어 `v1.36`에서 `v1.37`로 올립니다.
* **업그레이드 순서**:
  1. `controlplane` 노드 비우기 (`drain`)
  2. `kubeadm` 업그레이드
  3. `kubeadm upgrade apply v1.37.x`로 Control Plane 컴포넌트 업그레이드
  4. `kubelet` 및 `kubectl` 업그레이드
  5. `controlplane` 복구 (`uncordon`)
  6. 워커 노드(`node01`) 비우기 → `kubeadm` 업그레이드 → `kubeadm upgrade node` → `kubelet`·`kubectl` 업그레이드 → `uncordon`

---

## 3. 주요 설정 파일 경로와 역할

### 1) 패키지 저장소 파일: `/etc/apt/sources.list.d/kubernetes.list`
* Ubuntu의 `apt`가 쿠버네티스 패키지를 내려받을 저장소 버전을 지정합니다.
* 기존 `v1.36` 저장소만 등록된 상태에서는 `apt-get update`를 해도 `1.37` 패키지가 보이지 않으므로, 파일 안의 `v1.36`을 `v1.37`로 변경한 뒤 `apt-get update`를 실행해야 합니다.

### 2) `kubelet` 실행 플래그 파일: `/var/lib/kubelet/kubeadm-flags.env`
* `kubeadm`이 `kubelet` 서비스를 실행할 때 전달하는 추가 플래그가 저장된 파일입니다.
* 버전 업그레이드 후 더 이상 지원하지 않는 이전 플래그(예: `--pod-infra-container-image`)가 남아 있으면 `kubelet`이 `unknown flag` 오류로 시작에 실패할 수 있습니다.
* `systemctl status kubelet` 또는 `journalctl -xeu kubelet`에서 `unknown flag` 에러가 보이면 이 파일에서 해당 플래그를 제거한 뒤 `kubelet`을 재시작합니다.

---

## 4. `kubeadm upgrade plan` 해석
업그레이드를 적용하기 전에 현재 버전과 가능한 목표 버전을 조회하는 명령어입니다.

```bash
kubeadm upgrade plan
```

* `Cluster version` / `kubeadm version`: 현재 클러스터 및 `kubeadm` 버전
* `Target version`: 현재 `kubeadm`이 제안하는 최신 패치 버전
* 컴포넌트 표: `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy`, `CoreDNS`, `etcd`가 변경될 목표 버전을 보여줍니다.
* `kubelet`은 `kubeadm`이 자동으로 올리지 않으므로 `apt-get`으로 직접 업그레이드해야 합니다.

---

## 5. Control Plane 업그레이드 전체 절차 (`v1.36` → `v1.37`)

### 1) 저장소 버전 변경 및 `kubeadm` 업그레이드
```bash
# 패키지 저장소 v1.36 -> v1.37 수정 후 업데이트
sed -i 's/v1.36/v1.37/g' /etc/apt/sources.list.d/kubernetes.list
apt-get update

# 설치 가능한 정확한 패치 버전 확인 (예: 1.37.4-1.1)
apt-cache madison kubeadm

# hold 해제 -> kubeadm 설치 -> hold 재설정
apt-mark unhold kubeadm
apt-get install -y kubeadm=1.37.4-1.1
apt-mark hold kubeadm
```

### 2) Control Plane 컴포넌트 업그레이드
* `kubeadm upgrade apply`에는 패키지 버전(`1.37.4-1.1`)이 아니라 **`v`가 붙은 쿠버네티스 버전(`v1.37.4`)**을 입력합니다.
* 진행 확인 프롬프트 `[y/N]`가 나오면 `y`를 입력합니다.
* 적용 직후 API 서버가 재시작되면서 1분 정도 `kubectl` 응답이 지연될 수 있습니다.

```bash
kubeadm upgrade apply v1.37.4
```

### 3) `kubelet` 및 `kubectl` 업그레이드
```bash
apt-mark unhold kubelet kubectl
apt-get install -y kubelet=1.37.4-1.1 kubectl=1.37.4-1.1
apt-mark hold kubelet kubectl

systemctl daemon-reload
systemctl restart kubelet
```

---

## 6. 워커 노드(`node01`) 업그레이드 절차
1. **`controlplane`에서 노드 비우기**:
   ```bash
   kubectl drain node01 --ignore-daemonsets
   ```
2. **`node01` 접속 후 패키지 업그레이드 및 노드 설정 갱신**:
   ```bash
   ssh node01
   sed -i 's/v1.36/v1.37/g' /etc/apt/sources.list.d/kubernetes.list
   apt-get update
   apt-mark unhold kubeadm && apt-get install -y kubeadm=1.37.4-1.1 && apt-mark hold kubeadm

   # 워커 노드는 apply가 아니라 upgrade node 실행
   kubeadm upgrade node

   apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.4-1.1 kubectl=1.37.4-1.1 && apt-mark hold kubelet kubectl
   systemctl daemon-reload
   systemctl restart kubelet
   exit
   ```
3. **`controlplane`에서 스케줄링 재개 및 버전 확인**:
   ```bash
   kubectl uncordon node01
   kubectl get nodes
   ```

> 공식 문서: [Kubernetes Docs - Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
