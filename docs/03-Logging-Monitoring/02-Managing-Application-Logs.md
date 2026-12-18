# Managing Application Logs

## 1. `kubectl describe` vs `kubectl logs`
문제 원인을 찾을 때 두 명령어의 역할이 명확히 다릅니다.

| 명령어 | 확인 대상 | 대표 확인 상황 |
| :--- | :--- | :--- |
| **`kubectl describe pod <파드명>`** | 쿠버네티스 인프라 및 이벤트 상태 | Pod가 `Pending`, `ImagePullBackOff`, `CrashLoopBackOff`일 때 스케줄링·이미지·종료 사유 확인 |
| **`kubectl logs <파드명>`** | 컨테이너 내부 애플리케이션 표준 출력 | Pod가 `Running` 상태이지만 웹 서버 오류, 로그인 실패, DB 연결 실패 등 앱 내부 에러를 확인할 때 |

---

## 2. `kubectl logs` 기본 사용법
`kubectl logs` 명령어는 항상 **Pod 이름**을 대상으로 지정합니다.

```bash
# 1. 단일 컨테이너 Pod의 로그 조회
kubectl logs webapp-1

# 2. 특정 키워드로 로그 필터링
kubectl logs webapp-1 | grep -i USER5

# 3. 실시간 로그 스트리밍 (-f)
kubectl logs -f webapp-1

# 4. 직전에 종료·재시작된 컨테이너의 이전 로그 조회 (-p)
kubectl logs -p webapp-1
```

---

## 3. 멀티 컨테이너 Pod에서 특정 컨테이너 로그 조회
하나의 Pod 안에 컨테이너가 2개 이상 포함되어 있으면, `-c <컨테이너명>` 옵션으로 로그를 확인할 컨테이너를 지정합니다.

```bash
# webapp-2 Pod 내 simple-webapp 컨테이너 로그 조회
kubectl logs webapp-2 -c simple-webapp
```

* Pod에 `kubectl.kubernetes.io/default-container` 어노테이션이 설정되어 있으면 `-c`를 생략했을 때 해당 기본 컨테이너의 로그가 출력됩니다.

> 공식 문서: [Kubernetes Docs - Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
