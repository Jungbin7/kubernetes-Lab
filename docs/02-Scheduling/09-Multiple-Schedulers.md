# Multiple Schedulers

## 1. Multiple Schedulers란?
* 쿠버네티스 클러스터에는 기본적으로 `default-scheduler`가 `kube-system` 네임스페이스에서 `kube-scheduler-controlplane` 이름의 Static Pod로 실행 중입니다.
* 기본 스케줄러 외에 **자체 스케줄링 로직이나 설정을 가진 커스텀 스케줄러를 추가로 배포**해, 클러스터 안에서 여러 스케줄러가 동시에 동작하도록 구성할 수 있습니다.
* 각 Pod는 자신의 `spec.schedulerName` 필드를 통해 어떤 스케줄러가 자신을 배치할지 선택합니다.

---

## 2. 커스텀 스케줄러 구성 흐름

### 1단계: 기본 스케줄러 정보 및 권한 확인
```bash
# 기본 스케줄러 Pod 및 사용 이미지 확인
kubectl get pods -n kube-system
kubectl describe pod kube-scheduler-controlplane -n kube-system | grep -i image

# 스케줄러용 ServiceAccount 및 ClusterRoleBinding 확인
kubectl get serviceaccount -n kube-system
kubectl get clusterrolebinding | grep scheduler
```

### 2단계: 스케줄러 설정용 ConfigMap 생성
커스텀 스케줄러가 자신의 이름(`schedulerName`)과 리더 선출 설정 등을 읽을 수 있도록 설정 파일 내용을 `ConfigMap`으로 생성합니다.
```bash
kubectl apply -f my-scheduler-configmap.yaml
```
* 생성된 `ConfigMap`은 이후 커스텀 스케줄러 Pod에 **볼륨**으로 마운트하여 `--config` 옵션으로 전달합니다.

### 3단계: 커스텀 스케줄러 Pod 또는 Deployment 배포
* 기본 스케줄러와 충돌하지 않도록 고유한 `schedulerName`을 사용하는 `ConfigMap`을 마운트해 실행합니다.
* 여러 스케줄러가 동시에 동작할 때 리더 선출 충돌을 방지하려면 `leaderElect: false`로 두거나 고유한 `resourceName`을 사용합니다.

---

## 3. Pod에 커스텀 스케줄러 지정하기
Pod YAML의 `spec` 바로 아래에 `schedulerName` 필드를 추가합니다. 생략 시 기본값인 `default-scheduler`가 사용됩니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  schedulerName: my-scheduler
  containers:
  - name: nginx
    image: nginx
```

### 커스텀 스케줄러 배치 여부 확인
```bash
# Events의 From 항목에 my-scheduler가 기록되었는지 확인
kubectl describe pod nginx | grep -A 5 Events
kubectl get events -o wide
```

> 공식 문서: [Kubernetes Docs - Configure Multiple Schedulers](https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/)
