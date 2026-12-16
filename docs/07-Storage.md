# 07. Storage

## 랩 진행 체크리스트
- [ ] Practice Test: CSI Volume Expansion
- [ ] Practice Test: Persistent Volume Claims
- [ ] Practice Test: Storage Class

---

## 핵심 개념 및 복습 노트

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
