# Managing Application Logs

## 1. 컨테이너 로그 동작 원리
* 쿠버네티스에서 컨테이너 내부 애플리케이션이 표준 출력 `stdout`과 표준 에러 `stderr`로 내보내는 로그는 노드의 컨테이너 런타임이 파일로 수집합니다.
* 노드 내부에서는 `/var/log/pods/` 및 `/var/log/containers/` 경로에 저장되며, API 서버를 통해 `kubectl logs` 명령어로 원격 조회할 수 있습니다.
* 애플리케이션이 `stdout` 대신 컨테이너 내부의 별도 파일 경로에만 로그를 쓰는 경우에는 `kubectl logs`에 표시되지 않으므로, 해당 파일 경로를 직접 조회하거나 Sidecar 컨테이너를 연결해 수집해야 합니다.

---

## 2. `kubectl describe` vs `kubectl logs` vs `kubectl get events`
장애 원인에 따라 확인해야 하는 명령어가 다릅니다.

| 명령어 | 확인 대상 | 대표 확인 상황 |
| :--- | :--- | :--- |
| **`kubectl describe pod <파드명>`** | 쿠버네티스 인프라 및 스케줄링 상태 | `Pending`, `ImagePullBackOff`, `CrashLoopBackOff` 상태에서 이미지 오류, 볼륨 마운트 실패, 종료 Reason 확인 |
| **`kubectl logs <파드명>`** | 컨테이너 내부 애플리케이션 출력 | Pod는 `Running`이지만 웹 서버 에러, 로그인 실패, DB 연결 오류 등 앱 내부 로직 문제 확인 |
| **`kubectl get events`** | 클러스터 이벤트 타임라인 | 최근 발생한 스케줄링·볼륨·네트워크 이벤트를 시간순으로 확인 |

---

## 3. `kubectl logs` 주요 옵션
`kubectl logs` 명령어는 항상 **Pod 이름**을 대상으로 지정합니다.

```bash
# 1. 단일 컨테이너 Pod의 전체 로그 조회
kubectl logs webapp-1

# 2. 최근 N줄만 조회
kubectl logs webapp-1 --tail=50

# 3. 특정 시간 범위 이후 로그만 조회
kubectl logs webapp-1 --since=10m

# 4. 각 로그 줄 앞에 타임스탬프 함께 출력
kubectl logs webapp-1 --timestamps

# 5. 실시간 로그 스트리밍
kubectl logs -f webapp-1

# 6. 크래시 후 재시작된 컨테이너의 직전 실행 로그 조회
kubectl logs -p webapp-1

# 7. 라벨 셀렉터로 여러 Pod 로그 한꺼번에 조회
kubectl logs -l app=webapp

# 8. 특정 키워드 필터링
kubectl logs webapp-1 | grep -i USER5
```

---

## 4. 멀티 컨테이너 Pod 로그 조회
하나의 Pod 안에 컨테이너가 2개 이상 포함되어 있으면, `-c <컨테이너명>` 옵션으로 로그를 확인할 컨테이너를 지정해야 합니다.

```bash
# 특정 컨테이너 로그 조회
kubectl logs webapp-2 -c simple-webapp

# Pod 내 모든 컨테이너 로그 함께 조회
kubectl logs webapp-2 --all-containers=true
```

* Pod의 `metadata.annotations`에 `kubectl.kubernetes.io/default-container: <컨테이너명>`이 설정되어 있으면 `-c`를 생략해도 해당 기본 컨테이너의 로그가 출력됩니다.

> 공식 문서: [Kubernetes Docs - Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
