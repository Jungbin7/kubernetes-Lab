# OS Upgrades and Node Maintenance

## 1. 노드 유지보수 명령어 3가지 (`cordon`, `drain`, `uncordon`)
노드의 OS 패치나 하드웨어 점검, 쿠버네티스 버전 업그레이드를 진행하기 전에 해당 노드로 새 Pod가 들어오지 못하게 막고 기존 Pod를 안전하게 이동시켜야 합니다.

| 명령어 | 동작 방식 | 노드 상태 |
| :--- | :--- | :--- |
| **`kubectl cordon <노드명>`** | 새 Pod의 스케줄링만 차단합니다. 이미 실행 중인 Pod는 그대로 유지됩니다. | `Ready,SchedulingDisabled` |
| **`kubectl drain <노드명>`** | 새 Pod 스케줄링을 차단하고, 실행 중인 일반 Pod를 다른 노드로 안전하게 퇴출합니다. | `Ready,SchedulingDisabled` |
| **`kubectl uncordon <노드명>`** | 스케줄링 차단을 해제해 다시 새 Pod를 받을 수 있게 복구합니다. | `Ready` |

---

## 2. `kubectl drain` 시 자주 발생하는 오류와 옵션
기본 `kubectl drain <노드명>`만 실행하면 다음 두 가지 경우에서 오류가 발생하며 중단됩니다.

### 1) DaemonSet Pod가 있는 경우
```text
error: unable to drain node "controlplane" due to error: cannot delete DaemonSet-managed Pods (use --ignore-daemonsets to ignore)
```
* `kube-flannel`, `kube-proxy` 같은 DaemonSet Pod는 모든 노드에 1개씩 상주해야 하므로 `drain`이 임의로 삭제하지 않습니다.
* `--ignore-daemonsets` 옵션을 추가하면 DaemonSet Pod는 유지한 채 일반 Pod만 이동시킵니다.

### 2) `emptyDir` 로컬 데이터를 가진 Pod나 컨트롤러 없는 단독 Pod가 있는 경우
```bash
# DaemonSet 무시 + emptyDir 데이터 삭제 허용 + 단독 Pod 강제 퇴출
kubectl drain node01 --ignore-daemonsets --delete-emptydir-data --force
```

---

## 3. 노드 유지보수 표준 절차
```bash
# 1. 노드 비우기
kubectl drain node01 --ignore-daemonsets

# 2. 노드 상태 확인 (Ready,SchedulingDisabled)
kubectl get nodes

# 3. 노드 OS 점검 또는 업그레이드 작업 수행 후 스케줄링 재개
kubectl uncordon node01
```

> 공식 문서: [Kubernetes Docs - Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
