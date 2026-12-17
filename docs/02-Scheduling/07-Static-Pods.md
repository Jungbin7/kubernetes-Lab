# Static Pod

## 1. Static Pod란 무엇인가?
* **Static Pod**는 `kube-apiserver`나 `kube-scheduler`의 개입 없이, **특정 노드의 `kubelet`이 직접 생성하고 관리하는 Pod**입니다.
* 노드의 지정된 매니페스트 디렉터리에 Pod YAML 파일을 넣어두면 `kubelet`이 이를 감지해 즉시 Pod를 실행합니다.
* 파일을 수정하면 `kubelet`이 Pod를 다시 생성하고, **파일을 삭제하면 Pod도 자동으로 삭제**됩니다.
* `kubectl delete pod`로 API 서버에서 지우려 해도 `kubelet`이 매니페스트 파일을 보고 즉시 다시 생성하므로, 반드시 노드 내부의 YAML 파일을 삭제해야 합니다.

---

## 2. Static Pod 식별 방법
쿠버네티스에는 `staticpod`라는 별도 리소스 타입이 없으므로 `kubectl get pods -A`로 조회합니다.
* **이름 규칙**: Static Pod는 이름 뒤에 **`-<노드이름>`**이 자동으로 붙습니다.
* **소유자 확인**: `kubectl describe pod <파드명> -n <네임스페이스>`에서 `Controlled By:`가 `Node/<노드이름>`으로 표시됩니다.

---

## 3. Control Plane의 Static Pod 4가지
`kubeadm`으로 클러스터를 구성하면 `/etc/kubernetes/manifests/` 경로에 다음 4개의 Control Plane 핵심 컴포넌트가 Static Pod로 배치됩니다.

| 파일명 | 역할 |
| :--- | :--- |
| `etcd.yaml` | 클러스터의 모든 상태 데이터를 저장하는 분산 키-값 저장소 |
| `kube-apiserver.yaml` | 모든 `kubectl` 요청과 컴포넌트 간 통신을 처리하는 API 관문 |
| `kube-controller-manager.yaml` | Deployment, ReplicaSet, Node 등의 상태를 감시하고 복구하는 컨트롤러 모음 |
| `kube-scheduler.yaml` | 새로 생성된 Pod를 어느 노드에 배치할지 결정하는 스케줄러 |

* 폴더 안의 `.kubelet-keep`은 실제 Pod YAML이 아니라 빈 디렉터리를 유지하기 위한 숨김 파일입니다.
* `coredns`, `kube-proxy`, `kube-flannel-ds`는 이름 뒤에 노드명 대신 해시값이 붙어 있으며 Deployment 또는 DaemonSet으로 관리되는 일반 Pod입니다.

### Static Pod 이미지 확인 방법
```bash
# 방법 1: 매니페스트 파일에서 직접 확인
grep image /etc/kubernetes/manifests/kube-apiserver.yaml

# 방법 2: API 서버에 반영된 미러 Pod 조회
kubectl describe pod kube-apiserver-controlplane -n kube-system | grep -i image
```

---

## 4. Static Pod 생성 및 `command` / `args` 작성법
특정 노드에 Static Pod를 배치하려면 `kubectl apply`를 실행하지 않고, **해당 노드의 `staticPodPath` 디렉터리에 YAML 파일을 저장**합니다.

```bash
kubectl run static-busybox --image=busybox --dry-run=client -o yaml --command -- sleep 1000 > /etc/kubernetes/manifests/static-busybox.yaml
```

### `command`와 `args` 작성 기준
* **대괄호 `[]`와 하이픈 `-`은 동일한 YAML 배열 문법입니다.**
  ```yaml
  # 아래 두 작성 방식은 완전히 동일합니다.
  command: ["sleep", "1000"]

  command:
  - sleep
  - "1000"
  ```
* `sleep 1000`처럼 단일 명령과 인자로 실행할 때는 `command: ["sleep", "1000"]`으로 한 번에 쓰거나 `command: ["sleep"]`과 `args: ["1000"]`으로 나누어 쓸 수 있습니다.
* **`/bin/sh -c`가 필요한 경우**: `&&`, `;`, `|`, `>`, 환경변수 `$VAR` 같은 셸 문법이 포함될 때만 `command: ["/bin/sh", "-c", "echo hello && sleep 3600"]` 형태로 감싸서 실행합니다.

---

## 5. `staticPodPath` 추적 및 Static Pod 삭제 절차
기본 경로는 `/etc/kubernetes/manifests`이지만, 노드 설정에 따라 다른 경로를 사용할 수 있습니다. 실행 중인 `kubelet` 프로세스부터 역추적해 정확한 디렉터리를 찾습니다.

### 1단계: `kubelet` 설정 파일 위치 확인
```bash
ps -ef | grep /usr/bin/kubelet
```
* 출력된 실행 인자 중 `--config=` 항목을 확인합니다.
* 예시: `--config=/var/lib/kubelet/config.yaml`

### 2단계: 설정 파일에서 `staticPodPath` 확인
```bash
grep -i staticpod /var/lib/kubelet/config.yaml
```
* `-i` 옵션으로 대소문자 구분 없이 검색합니다.
* 출력 예시: `staticPodPath: /etc/just-to-mess-with-you`

### 3단계: 해당 디렉터리에서 YAML 파일 삭제
```bash
cd /etc/just-to-mess-with-you
ls
rm -rf greenbox.yaml
```
* 파일을 삭제하면 `kubelet`이 변경을 감지해 해당 Static Pod를 자동으로 종료 및 삭제합니다.

> 공식 문서: [Kubernetes Docs - Create static Pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/)
