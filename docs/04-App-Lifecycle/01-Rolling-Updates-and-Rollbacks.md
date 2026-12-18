# Rolling Updates and Rollbacks

## 1. Deployment 배포 전략 2가지
Deployment는 새로운 버전으로 Pod를 교체할 때 `spec.strategy.type`에 따라 두 가지 방식 중 하나를 사용합니다.

| 전략 | 동작 방식 | 특징 |
| :--- | :--- | :--- |
| **`RollingUpdate`** | 기존 Pod를 조금씩 종료하면서 새 버전 Pod를 순차적으로 생성합니다. | 기본값이며 서비스 중단 없이 배포할 수 있습니다. |
| **`Recreate`** | 기존 Pod를 모두 종료한 뒤 새 버전 Pod를 한꺼번에 생성합니다. | 잠깐의 서비스 중단이 발생하지만, 구버전과 신버전이 동시에 실행되면 안 될 때 사용합니다. |

---

## 2. `RollingUpdate` 세부 옵션 계산
`kubectl describe deploy <이름> | grep -i strategy`로 현재 전략과 수치를 확인할 수 있습니다.

```text
StrategyType:           RollingUpdate
RollingUpdateStrategy:  25% max unavailable, 25% max surge
```

* **`maxUnavailable`**: 업그레이드 중 **동시에 중단될 수 있는 최대 Pod 수 또는 비율**입니다.
  * 예: 현재 Pod가 4개이고 `maxUnavailable`이 `25%`이면, 동시에 내려갈 수 있는 Pod는 `4 × 25% = 1개`입니다.
* **`maxSurge`**: 목표 개수 외에 **추가로 일시 생성할 수 있는 최대 Pod 수 또는 비율**입니다.
  * 예: 현재 Pod가 4개이고 `maxSurge`가 `25%`이면, 배포 중 최대 `4 + 1 = 5개`까지 Pod가 일시적으로 늘어날 수 있습니다.

---

## 3. `RollingUpdate`에서 `Recreate`로 변경 시 주의사항
`strategy.type`을 `Recreate`로 바꿀 때는 기존 `rollingUpdate` 하위 블록을 반드시 함께 삭제해야 합니다.

```yaml
# 잘못된 설정: type이 Recreate인데 rollingUpdate 블록이 남아 있어 거부됨
strategy:
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
  type: Recreate

# 올바른 설정
strategy:
  type: Recreate
```

* `rollingUpdate` 필드는 `RollingUpdate` 전략 전용 옵션이므로, `Recreate`와 함께 남아 있으면 `Forbidden: may not be specified when strategy type is 'Recreate'` 에러가 발생합니다.

---

## 4. `kubectl rollout` 주요 명령어
이미지 변경 등으로 새 Revision이 생성될 때 배포 상태를 추적하고 되돌리는 명령어입니다.

```bash
# 1. 배포 진행 상태 확인
kubectl rollout status deployment frontend

# 2. 배포 이력 조회
kubectl rollout history deployment frontend
kubectl rollout history deployment frontend --revision=2

# 3. 직전 버전으로 롤백
kubectl rollout undo deployment frontend

# 4. 특정 Revision으로 롤백
kubectl rollout undo deployment frontend --to-revision=1

# 5. 배포 일시 정지 및 재개
kubectl rollout pause deployment frontend
kubectl rollout resume deployment frontend
```

> 공식 문서: [Kubernetes Docs - Updating a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
