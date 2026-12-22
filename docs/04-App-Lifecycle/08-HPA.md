# HPA (HorizontalPodAutoscaler)

## 1. HPA란 무엇인가?
* **HorizontalPodAutoscaler**는 CPU 사용률이나 메모리 사용량 같은 메트릭을 모니터링하여, `Deployment` 또는 `ReplicaSet`의 **Pod 개수(`replicas`)를 자동으로 늘리거나 줄이는** 오브젝트입니다.
* `Metrics Server`로부터 주기적으로 Pod 메트릭을 받아 목표치와 비교한 뒤, `minReplicas`와 `maxReplicas` 범위 안에서 `replicas`를 자동 조정합니다.

```text
[Pod] ──(CPU/메모리 사용)──▶ [Metrics Server] ──(메트릭 제공)──▶ [HPA 컨트롤러] ──(replicas 조절)──▶ [Deployment]
```

---

## 2. HPA 동작 필수 조건 2가지
1. **Metrics Server 설치**: 클러스터에 `metrics-server`가 실행 중이어야 HPA가 메트릭을 읽을 수 있습니다.
2. **Pod의 `resources.requests` 설정**: HPA는 `현재 CPU 사용량 ÷ requests.cpu` 비율로 백분율을 계산합니다. Deployment의 컨테이너에 `requests.cpu`가 정의되어 있지 않으면 분모가 없어 **`TARGETS`에 `<unknown>/80%`가 표시**되고, `FailedGetResourceMetric` 이벤트가 발생하며 오토스케일링이 동작하지 않습니다.

---

## 3. `autoscale` 생성 vs `hpa` 관리 명령어
생성할 때만 `autoscale` 동사를 사용하고, 조회·상세 확인·삭제할 때는 리소스 이름인 `hpa`를 사용합니다.

```bash
# 1. 명령형으로 HPA 생성 (--min 생략 시 기본값 1)
kubectl autoscale deployment nginx-deployment --min=1 --max=3 --cpu=80%

# 2. HPA 목록 및 실시간 변화 감시
kubectl get hpa
kubectl get hpa --watch

# 3. HPA 상세 정보 및 이벤트 확인
kubectl describe hpa nginx-deployment
kubectl events hpa nginx-deployment

# 4. 연결된 Deployment의 스케일링 이벤트 확인
kubectl events --for deployment/nginx-deployment
kubectl describe deployment nginx-deployment

# 5. HPA 삭제
kubectl delete hpa nginx-deployment
```

---

## 4. HPA YAML 구조 (`autoscaling/v2`)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-deployment
spec:
  scaleTargetRef:               # 스케일링 대상 워크로드 지정
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 1                # 최소 Pod 수
  maxReplicas: 3                # 최대 Pod 수
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80  # 목표 평균 CPU 사용률 80%
```

---

## 5. `TARGETS` 상태 해석 및 트러블슈팅

```text
NAME               REFERENCE                     TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
nginx-deployment   Deployment/nginx-deployment   cpu: 0%/80%     1         3         3          3m46s
```

* **`TARGETS` 앞 숫자**: 현재 Pod들의 평균 CPU 사용률입니다.
* **`TARGETS` 뒤 숫자**: 설정한 목표 CPU 사용률(`80%`)입니다.
* **`<unknown>/80%`가 뜨는 대표 원인**:
  1. 대상 Deployment의 컨테이너에 `resources.requests.cpu`가 설정되지 않음 (`kubectl events hpa <이름>`에서 `missing request for cpu` 확인)
  2. `metrics-server`가 설치되지 않았거나 메트릭을 아직 수집하지 못함
  3. Pod가 방금 생성되어 초기 메트릭 수집을 기다리는 중

---

## 6. HPA 적용 상태에서 Deployment `replicas`를 직접 수정하면?
* HPA가 연결된 상태에서 Deployment YAML의 `replicas`를 `7`로 수정해 `apply`하면 일시적으로 Pod가 7개로 늘어날 수 있습니다.
* 그러나 HPA 컨트롤러가 동기화 주기마다 이를 감지해 자신이 설정한 `minReplicas ~ maxReplicas` 범위로 **Deployment의 `replicas`를 다시 덮어씁니다.**
* 따라서 HPA를 사용하는 Deployment 매니페스트에서는 배포 시 Pod 개수가 불필요하게 출렁이지 않도록 **`spec.replicas` 필드를 생략**하는 것이 좋습니다.

> 공식 문서: [Kubernetes Docs - Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
