# CKA Mock Exam 2 핵심 풀이 & 오답 노트

Mock Exam 2 문제별 정답, 검증 명령어, 실전 실수 포인트를 정리한 문서입니다.

## 한눈에 보는 문제 요약

| 번호 | 주제 | 핵심 리소스 / 도구 | 핵심 풀이 포인트 |
| :---: | :--- | :--- | :--- |
| **Q01** | 로컬용 StorageClass 생성 | `StorageClass` (`local-sc`) | `kubernetes.io/no-provisioner`, `Retain`, `WaitForFirstConsumer`, `allowVolumeExpansion: true` |
| **Q02** | 네이티브 사이드카 로깅 | `Deployment`, `initContainers`, `emptyDir` | `initContainers` + `restartPolicy: Always`, `&&` 1줄 합치기, `volumes` vs `volumeMounts` 위치 구분 |
| **Q03** | Ingress 라우팅 설정 | `Ingress` (`webapp-ingress`) | `kubectl create ingress ... --class=nginx --rule="호스트/=서비스:포트"` |
| **Q04** | Deployment 롤링 업데이트 | `Deployment`, `apply`, `rollout` | `delete` 금지, `apply -f`로 `1.16` ➔ `1.17` 업데이트해야 Revision 1 이력 보존 |

---

## Q01. StorageClass (`local-sc`) 생성

### 확인된 설정 (`kubectl get sc`)
* **이름**: `local-sc`
* **Provisioner**: `kubernetes.io/no-provisioner`
* **ReclaimPolicy**: `Retain`
* **VolumeBindingMode**: `WaitForFirstConsumer`
* **AllowVolumeExpansion**: `true`

### 정답 매니페스트 (`local-sc.yaml`)
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-sc
provisioner: kubernetes.io/no-provisioner
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### 검증 명령어
```bash
kubectl get sc local-sc
```

---

## Q02. 네이티브 사이드카 로깅 Deployment (`logging-deployment`)

### 문제 요약
* `logging-ns` 네임스페이스에 `replicas: 1`인 Deployment `logging-deployment` 생성
* 메인 컨테이너 `app-container` (`busybox`): `/var/log/app` 생성 후 5초마다 `/var/log/app/app.log`에 `"Log entry"` 기록
* 네이티브 사이드카 `log-agent` (`busybox`): `app-container`보다 먼저 시작되어 파드 전체 수명 동안 `touch` 후 `tail -f /var/log/app/app.log` 실행
* 두 컨테이너 모두 `/var/log/app`에 동일한 `emptyDir` 볼륨 마운트

### 정답 매니페스트 (`logging-deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: logging-deployment
  name: logging-deployment
  namespace: logging-ns
spec:
  replicas: 1
  selector:
    matchLabels:
      app: logging-deployment
  template:
    metadata:
      labels:
        app: logging-deployment
    spec:
      volumes:
        - name: shared-log
          emptyDir: {}
      initContainers:
        - name: log-agent
          image: busybox
          restartPolicy: Always
          command: ["/bin/sh", "-c"]
          args:
            - touch /var/log/app/app.log && tail -f /var/log/app/app.log
          volumeMounts:
            - name: shared-log
              mountPath: /var/log/app
      containers:
        - name: app-container
          image: busybox
          command: ["/bin/sh", "-c"]
          args:
            - mkdir -p /var/log/app && while true; do echo "Log entry" >> /var/log/app/app.log; sleep 5; done
          volumeMounts:
            - name: shared-log
              mountPath: /var/log/app
```

### 검증 명령어
```bash
kubectl get pods -n logging-ns
kubectl logs -n logging-ns deploy/logging-deployment -c log-agent
```

### 핵심 포인트 & 자주 하는 실수
* **`volumes:` vs `volumeMounts:` 위치 구분**:
  * `volumes:` (볼륨 만들기) ➔ Deployment `spec:`이 아니라 **`template.spec:`** 아래에 1번만 작성.
  * `volumeMounts:` (볼륨 꽂기) ➔ 각 컨테이너(`initContainers`, `containers`) 내부에 각각 작성.
* **네이티브 사이드카**: `containers:`를 두 번 쓰지 말고 **`initContainers:`** 안에 넣고 **`restartPolicy: Always`**를 지정해야 메인 컨테이너보다 먼저 뜨면서 계속 유지됨.
* **`sh -c` 인자 규칙**: `args:`를 여러 줄(`- touch ...`, `- tail ...`)로 나누면 첫 번째 줄만 실행됨. 반드시 **`&&`**로 이어 한 줄로 작성.

---

## Q03. Ingress 라우팅 설정 (`webapp-ingress`)

### 문제 요약
* `ingress-ns` 네임스페이스의 `webapp-svc:80`으로 트래픽을 보내는 `webapp-ingress` 생성
* `ingressClassName: nginx`, 호스트 `kodekloud-ingress.app`, 경로 `/` (`pathType: Prefix`)

### 정답 명령어 (치트키)
```bash
kubectl create ingress webapp-ingress -n ingress-ns \
  --class=nginx \
  --rule="kodekloud-ingress.app/=webapp-svc:80" \
  --dry-run=client -o yaml > ingress.yaml

kubectl apply -f ingress.yaml
```

### 검증 명령어
```bash
kubectl get ingress -n ingress-ns
curl -s http://kodekloud-ingress.app/
```

### 핵심 포인트 & 자주 하는 실수
* 전체 네임스페이스 조회 옵션은 `-all`이 아니라 **`-A`** (`--all-namespaces`).
* `Ingress`도 `kubectl create ingress`로 1초 만에 YAML을 뽑을 수 있음 (`--rule="호스트/경로=서비스:포트"`).

---

## Q04. Deployment 생성 및 롤링 업데이트 (`nginx-deploy`)

### 문제 요약
* `default` 네임스페이스에 이미지 `nginx:1.16`, `replicas: 1`인 `nginx-deploy` 생성
* 이후 롤링 업데이트로 이미지를 `nginx:1.17`로 업그레이드 (`kubectl apply` 사용, `nginx:1.16` 이력 보존)

### 정답 절차
```bash
# 1. 초기 Deployment 생성 (Revision 1: nginx:1.16)
kubectl create deploy nginx-deploy --image=nginx:1.16 --replicas=1

# 2. YAML 추출 후 이미지 수정 및 apply (Revision 2: nginx:1.17)
kubectl get deploy nginx-deploy -o yaml > nginx-deploy.yaml
sed -i 's/nginx:1.16/nginx:1.17/' nginx-deploy.yaml
kubectl apply -f nginx-deploy.yaml
```

### 검증 명령어
```bash
kubectl rollout status deploy/nginx-deploy
kubectl rollout history deploy/nginx-deploy --revision=1   # nginx:1.16 확인
kubectl rollout history deploy/nginx-deploy --revision=2   # nginx:1.17 확인
```

### 핵심 포인트 & 개념
* **`Pod` vs `Deployment` 수정 차이**: 단독 `Pod`는 불변이라 삭제 후 재배포(`replace --force`)하지만, `Deployment`는 파드를 무중단 교체(Rolling Update)해 주므로 `apply -f`로 바로 업데이트함.
* **`delete` 금지 이유**: 지우고 새로 만들면 Revision 1 (`nginx:1.16`) 이력이 사라짐.
* **`Rollout` & `Revision`**:
  * `rollout status`: 새 버전 교체 완료 여부 확인
  * `rollout history`: 버전 이력 확인 (기본 최근 10개 보관: `revisionHistoryLimit: 10`)
  * `rollout undo`: 직전 버전으로 즉시 롤백 (번호 모를 때도 직전 버전 복귀)
  * `kubectl get rs -o wide`: 여러 이력 중 어느 버전에 무슨 이미지가 있었는지 한 표에 빠르게 확인
