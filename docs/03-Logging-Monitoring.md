# 03. Logging and Monitoring

## 랩 진행 체크리스트
- [ ] Practice Test: Monitor Cluster Components
- [ ] Practice Test: Managing Application Logs

---

## 핵심 개념 및 복습 노트

### 6.1 클러스터 모니터링 & 애플리케이션 로그 조회 (`top` / `logs`)

#### 1) 실시간 자원 모니터링 (`metrics-server` + `kubectl top`)
* **`metrics-server`**: 각 노드의 `kubelet`으로부터 현재 시점의 CPU/메모리 사용량만 수집하여 메모리에 보관하는 초경량 수집기 (`kubectl top` 및 `HPA` 자동 확장에 필수).
* **프로메테우스(Prometheus)와의 차이**: 과거 이력(장기 시계열)을 디스크에 저장하지 않고 실시간 수치만 제공합니다.
* **주요 조회 명령어**:
  ```bash
  # 노드별 CPU / 메모리 사용량 확인
  kubectl top nodes

  # 파드별 CPU / 메모리 사용량 확인 및 정렬
  kubectl top pods
  kubectl top pods --sort-by=cpu
  kubectl top pods --sort-by=memory
  ```

---

#### 2) 애플리케이션 로그 조회 (`kubectl logs`)
```bash
# 단일 컨테이너 파드 로그 조회
kubectl logs <파드명>

# 실시간 로그 추적 (tail -f)
kubectl logs -f <파드명>

# 크래시로 재시작된 컨테이너의 죽기 직전 로그 확인
kubectl logs --previous <파드명>

# 멀티 컨테이너 파드에서 특정 컨테이너 지정
kubectl logs <파드명> -c <컨테이너명>

# 파드 내 모든 컨테이너 로그 한꺼번에 조회
kubectl logs <파드명> --all-containers
```

---

#### 3) `kubectl.kubernetes.io/default-container` 어노테이션 동작 원리
* 일반 어노테이션은 단순 메타데이터(메모)이지만, **`kubernetes.io/` 등 공식 접두사가 붙은 약속된 키**는 `kubectl`이나 컨트롤러가 실제 기능 스위치로 읽고 동작합니다.
* 파드 `Annotations`에 `kubectl.kubernetes.io/default-container: db`가 설정되어 있으면, 멀티 컨테이너 파드에서 `-c`를 생략했을 때 첫 번째 컨테이너가 아닌 **`db` 컨테이너를 기본 대상으로 선택**합니다.
* 다른 컨테이너의 로그를 보려면 `kubectl describe pod <파드명>`으로 컨테이너 목록을 확인한 뒤 `-c <컨테이너명>`을 명시해야 합니다.

---
