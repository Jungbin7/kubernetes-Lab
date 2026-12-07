# CKA Mock Exam 1 핵심 풀이 & 오답 노트

한눈에 문제별 정답과 실수 포인트만 빠르게 복습할 수 있도록 `Q01` ~ `Q12` 순서대로 정리한 문서입니다.

## 한눈에 보는 문제 요약

| 번호 | 주제 | 핵심 리소스 / 도구 | 핵심 풀이 포인트 |
| :---: | :--- | :--- | :--- |
| **Q01** | 멀티 컨테이너 & 사이드카 로깅 | `Pod`, `emptyDir`, Downward API | `fieldRef.fieldPath: spec.nodeName`, `tail -f`, 공유 볼륨 |
| **Q02** | 노드 CRI 패키지 설치 | `ssh`, `dpkg -i`, `systemctl` | `node01` 접속 후 `dpkg -i` + `systemctl enable --now cri-docker` |
| **Q03** | VPA CRD 목록 추출 | `kubectl get crd`, `awk` | CRD는 클러스터 전역(`-A` 불필요), 이름만 추출해 파일 저장 |
| **Q04** | 파드 내부 노출 (ClusterIP) | `kubectl expose pod` | 명령형 1줄로 라벨 셀렉터 자동 연결 |
| **Q05** | Deployment 생성 | `kubectl create deploy` | `--image=... --replicas=2` 1줄 생성 |
| **Q06** | `orange` 파드 장애 복구 | `describe`, `logs -c`, `replace --force` | Init 컨테이너(`init-myservice`) `sleeeep` 오타 수정 |
| **Q07** | Deployment 외부 노출 (NodePort) | `kubectl expose` + `nodePort` | `--dry-run=client -o yaml` 추출 후 `nodePort: 30082` 추가 |
| **Q08** | PersistentVolume(PV) 생성 | `PersistentVolume` (`hostPath`) | 필드명은 카멜케이스(`hostPath`, `accessModes`), 네임스페이스 없음 |
| **Q09** | HPA 생성 & 축소 지연 설정 | `HorizontalPodAutoscaler` (`v2`) | `autoscale` 뼈대 추출 후 `behavior.scaleDown.stabilizationWindowSeconds: 300` 추가 |
| **Q10** | VPA 배포 (`Recreate` 모드) | `VerticalPodAutoscaler` | `autoscaling.k8s.io/v1`, `updatePolicy.updateMode: Recreate` |
| **Q11** | Gateway API 리소스 생성 | `Gateway` (`gateway.networking.k8s.io/v1`) | `gatewayClassName: nginx`, `listeners` (`http`, `80`, `HTTP`) |
| **Q12** | Helm 저장소 갱신 & 업그레이드 | `helm repo update`, `helm upgrade` | `kk-ns` 네임스페이스 `kk-mock1`을 `--version 6.11.2`로 업그레이드 |

---

## Q01. 멀티 컨테이너 파드 및 사이드카 패턴

### 문제 요약
* 네임스페이스 `mc-namespace`에 3개 컨테이너를 가진 파드 `mc-pod` 생성 (공유 임시 볼륨 `emptyDir` 사용)
  1. `mc-pod-1` (`nginx:1-alpine`): 환경변수 `NODE_NAME`에 현재 노드 이름 동적 주입
  2. `mc-pod-2` (`busybox:1`): 1초마다 `date` 출력을 `/var/log/shared/date.log`에 누적 기록
  3. `mc-pod-3` (`busybox:1`): `/var/log/shared/date.log` 내용을 `stdout`으로 실시간 출력

### 정답 매니페스트 (`mc-pod.yaml`)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mc-pod
  namespace: mc-namespace
spec:
  volumes:
    - name: shared-storage
      emptyDir: {}
  containers:
    - name: mc-pod-1
      image: nginx:1-alpine
      env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
    - name: mc-pod-2
      image: busybox:1
      command: ["/bin/sh", "-c"]
      args:
        - while true; do date >> /var/log/shared/date.log; sleep 1; done
      volumeMounts:
        - name: shared-storage
          mountPath: /var/log/shared
    - name: mc-pod-3
      image: busybox:1
      command: ["/bin/sh", "-c"]
      args:
        - tail -f /var/log/shared/date.log
      volumeMounts:
        - name: shared-storage
          mountPath: /var/log/shared
```

### 검증 명령어
```bash
kubectl exec mc-pod -n mc-namespace -c mc-pod-1 -- env | grep NODE_NAME
kubectl logs mc-pod -n mc-namespace -c mc-pod-3
```

### 핵심 포인트 & 자주 하는 실수
* **Downward API (`fieldRef`)**: 지문에 특정 노드명이 없고 "to the node name"처럼 동적 값을 요구하면 `valueFrom.fieldRef.fieldPath: spec.nodeName` 사용 (`fieldRdf` 오타 주의).
* **복수형(`s`) 엄격**: `volumes`, `volumeMounts`, `args` 모두 복수형. `args:` 아래는 반드시 `- ` 리스트로 작성.
* **절대경로 `/` 필수**: `var/log/shared/date.log`처럼 맨 앞 `/`를 빼면 마운트 경로와 다른 곳에 저장되어 사이드카가 못 읽음.
* **볼륨 이름 일치**: `spec.volumes[].name`과 `volumeMounts[].name` 철자가 100% 같아야 함.
* **뼈대 추출**: `delete`가 아니라 `kubectl run mc-pod --image=nginx:1-alpine -n mc-namespace --dry-run=client -o yaml > mc-pod.yaml`.

---

## Q02. 노드 준비 및 컨테이너 런타임(`cri-docker`) 설치

### 문제 요약
* `node01`에 `bob` / `caleston123`으로 SSH 접속
* `/root/cri-docker_0.3.16.3-0.debian.deb` 설치 후 `cri-docker` 서비스 시작 및 부팅 자동 실행 활성화

### 정답 명령어
```bash
ssh bob@node01          # 암호: caleston123
sudo -i
dpkg -i /root/cri-docker_0.3.16.3-0.debian.deb
systemctl enable --now cri-docker
```

### 검증 명령어
```bash
dpkg -s cri-docker | grep Status
systemctl status cri-docker   # Loaded: ... enabled / Active: active (running)
```

### 핵심 포인트
* 작업이 끝나면 반드시 `exit` 두 번(`sudo -i` 종료 + `ssh` 종료)해서 `controlplane`으로 복귀할 것.

---

## Q03. 커스텀 리소스 정의(CRD) 조회 및 파일 저장

### 문제 요약
* `controlplane` 노드에서 `VerticalPodAutoscaler` 관련 CRD 이름만 추출해 `/root/vpa-crds.txt`에 저장

### 정답 명령어
```bash
# 방법 1 (awk로 1번째 열 이름만 추출)
kubectl get crd | grep -i vertical | awk '{print $1}' > /root/vpa-crds.txt

# 방법 2 (custom-columns 사용)
kubectl get crd -o custom-columns=NAME:.metadata.name | grep -i verticalpodautoscaler > /root/vpa-crds.txt
```

### 검증 명령어
```bash
cat /root/vpa-crds.txt
# 출력 (헤더 NAME 없이 정확히 2줄):
# verticalpodautoscalercheckpoints.autoscaling.k8s.io
# verticalpodautoscalers.autoscaling.k8s.io
```

### 핵심 포인트 & 자주 하는 실수
* **CRD에 `-A` (`--all-namespaces`)를 안 쓰는 이유**: CRD는 네임스페이스에 속하지 않는 **클러스터 전역(Cluster-scoped) 리소스**이므로 `kubectl get crd`만으로 전체가 조회됨.
* **`awk` 문법 주의**: `awk '{print $1}'` (공백, 작은따옴표, `$1` 필수).

---

## Q04. 파드 내부 노출 (`ClusterIP` Service)

### 문제 요약
* `default` 네임스페이스의 `messaging` 파드를 클러스터 내부 포트 `6379`로 노출하는 `messaging-service` (`ClusterIP`)를 명령형 커맨드로 생성

### 정답 명령어
```bash
kubectl expose pod messaging --name=messaging-service --port=6379
```
*(기본 타입이 `ClusterIP`이므로 `--type=ClusterIP` 생략 가능)*

### 검증 명령어
```bash
kubectl get svc messaging-service
kubectl get endpoints messaging-service   # <none>이 아닌 파드 IP:6379 확인
```

### 핵심 포인트
* `kubectl create svc` 대신 **`kubectl expose pod <파드명>`**을 쓰면 대상 파드의 라벨을 자동으로 읽어 `selector`에 연결해 주므로 라벨 불일치 실수가 없음.

---

## Q05. 디플로이먼트(`Deployment`) 생성

### 문제 요약
* `default` 네임스페이스에 이미지 `kodekloud/webapp-color`, 레플리카 `2`개로 `hr-web-app` Deployment 생성

### 정답 명령어
```bash
kubectl create deployment hr-web-app --image=kodekloud/webapp-color --replicas=2
```

### 검증 명령어
```bash
kubectl get deploy hr-web-app   # READY 2/2 확인
```

---

## Q06. `orange` 파드 장애 분석 및 트러블슈팅

### 문제 요약
* 배포된 `orange` 파드의 장애 원인을 찾아 수정해 `Running` (`1/1`) 상태로 복구

### 장애 원인 & 해결 절차
1. **원인 확인**:
   ```bash
   kubectl describe pod orange
   kubectl logs orange -c init-myservice
   ```
   * Init 컨테이너 **`init-myservice`**의 실행 명령이 `sh -c sleeeep 2;`로 오타가 나 `Exit Code: 127` (Command not found) 발생 ➔ 메인 컨테이너(`orange-container`)가 `PodInitializing` 상태로 멈춤.
2. **수정 및 강제 교체**:
   ```bash
   kubectl get pod orange -o yaml > orange.yaml
   sed -i 's/sleeeep/sleep/' orange.yaml
   kubectl replace --force -f orange.yaml
   ```

### 검증 명령어
```bash
kubectl get pod orange   # READY 1/1, STATUS Running 확인
```

### 핵심 포인트 & 자주 하는 실수
* **Init 컨테이너 로그 조회법**: `kubectl logs <파드명> -c <실제 Init 컨테이너 이름>` (예: `-c init-myservice`). `initcontainer` 같은 일반 명칭이 아니라 에러 메시지나 `describe`에 표시된 **정확한 컨테이너 이름**을 넣어야 함.
* **`READY 0/1`의 의미**: 분모는 메인 컨테이너 수만 집계. Init 컨테이너가 성공(Exit 0)해야 메인 컨테이너가 시작됨.

---

## Q07. 디플로이먼트 외부 노출 (`NodePort` Service)

### 문제 요약
* Q05의 `hr-web-app` 디플로이먼트를 `hr-web-app-service` (`NodePort`, `port: 8080`, `nodePort: 30082`)로 노출

### 정답 절차
`kubectl expose`에는 `--node-port` 옵션이 없으므로 뼈대 추출 후 `nodePort`만 추가합니다:
```bash
kubectl expose deployment hr-web-app --name=hr-web-app-service --type=NodePort --port=8080 --dry-run=client -o yaml > hr-svc.yaml
```
`hr-svc.yaml`의 `ports:` 아래에 `nodePort: 30082` 추가 후 배포:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: hr-web-app-service
spec:
  type: NodePort
  ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30082
  selector:
    app: hr-web-app
```
```bash
kubectl apply -f hr-svc.yaml
```
*(또는 `expose`로 바로 만든 뒤 `kubectl edit svc hr-web-app-service`로 `nodePort` 번호만 `30082`로 수정해도 동일)*

### 검증 명령어
```bash
kubectl get svc hr-web-app-service        # 8080:30082/TCP 확인
kubectl get endpoints hr-web-app-service  # IP 2개 매핑 확인
```

---

## Q08. 영구 볼륨(`PersistentVolume`, PV) 생성

### 문제 요약
* 이름 `pv-analytics`, 용량 `100Mi`, 접근 모드 `ReadWriteMany`, 호스트 경로 `/pv/data-analytics`인 PV 생성

### 정답 매니페스트 (`pv.yaml`)
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-analytics
spec:
  capacity:
    storage: 100Mi
  accessModes:
    - ReadWriteMany
  hostPath:
    path: /pv/data-analytics
```
```bash
kubectl apply -f pv.yaml
```

### 검증 명령어
```bash
kubectl get pv pv-analytics
```

### 핵심 포인트 & 자주 하는 실수
* **필드명은 카멜케이스(공백 없음)**: 지문에 `Host path:`로 적혀 있어도 YAML에는 반드시 **`hostPath:`**로 작성.
* **필드 확인 치트키**: 기억이 안 나면 `kubectl explain pv.spec` / `kubectl explain pv.spec.hostPath`로 즉시 확인.
* **네임스페이스 없음**: PV는 클러스터 전역 리소스이므로 `metadata.namespace`를 넣지 않음.

---

## Q09. Horizontal Pod Autoscaler (HPA) 구성

### 문제 요약
* `default` 네임스페이스의 `Deployment/kkapp-deploy` 대상 HPA `webapp-hpa`를 `/root/webapp-hpa.yaml`로 생성
* 평균 CPU 사용률 `50%`, 축소 안정화 윈도우(`scaleDown.stabilizationWindowSeconds`) `300`초 설정

### 정답 절차
```bash
# 1. 기본 뼈대 추출
kubectl autoscale deployment kkapp-deploy --name=webapp-hpa --cpu-percent=50 --min=1 --max=10 --dry-run=client -o yaml > /root/webapp-hpa.yaml
```
`vi /root/webapp-hpa.yaml`로 열어 `autoscaling/v2` 형식과 `behavior` 블록 반영:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: kkapp-deploy
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```
```bash
kubectl apply -f /root/webapp-hpa.yaml
```

### 검증 명령어
```bash
kubectl get hpa webapp-hpa
kubectl get hpa webapp-hpa -o jsonpath='{.spec.behavior.scaleDown.stabilizationWindowSeconds}'
```

---

## Q10. Vertical Pod Autoscaler (VPA) 배포

### 문제 요약
* `default` 네임스페이스의 `Deployment/analytics-deployment`를 대상으로 하는 VPA `analytics-vpa` 생성 (`updateMode: Recreate`)

### 정답 매니페스트 (`vpa.yaml`)
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: analytics-vpa
  namespace: default
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: analytics-deployment
  updatePolicy:
    updateMode: Recreate
```
```bash
kubectl apply -f vpa.yaml
```

### 검증 명령어
```bash
kubectl get vpa analytics-vpa
kubectl get vpa analytics-vpa -o jsonpath='{.spec.updatePolicy.updateMode}'   # Recreate 확인
```

### 핵심 포인트
* **HPA vs VPA**: HPA는 파드 개수(수평) 조절, VPA는 파드 1개의 CPU/메모리 체급(수직) 조절.
* **`updateMode: Recreate`**: 리소스 추천값이 바뀌면 기존 파드를 삭제하고 새 스펙으로 재생성.

---

## Q11. Gateway API (`Gateway`) 리소스 생성

### 문제 요약
* 네임스페이스 `nginx-gateway`에 `Gateway` 이름 `web-gateway` 생성
* `gatewayClassName: nginx`, 리스너 `name: http` / `port: 80` / `protocol: HTTP`

### 정답 매니페스트 (`web-gateway.yaml`)
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gateway
  namespace: nginx-gateway
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    protocol: HTTP
    port: 80
```
```bash
kubectl apply -f web-gateway.yaml
```

### 검증 명령어
```bash
kubectl get gateway -n nginx-gateway
```

### 핵심 포인트
* 필드가 헷갈리면 터미널에서 `kubectl explain gateway.spec` / `kubectl explain gateway.spec.listeners`로 즉시 확인 가능.

---

## Q12. Helm 저장소 업데이트 및 차트 업그레이드

### 문제 요약
* `kk-ns` 네임스페이스에 배포된 `kk-mock1` (`podinfo` 차트)의 Helm 저장소를 최신화하고 버전 `6.11.2`로 업그레이드

### 정답 명령어
```bash
helm list -n kk-ns
helm repo list
helm repo update
helm upgrade kk-mock1 kk-mock1/podinfo -n kk-ns --version 6.11.2
```

### 검증 명령어
```bash
helm list -n kk-ns          # CHART: podinfo-6.11.2, STATUS: deployed 확인
kubectl get pods -n kk-ns   # Running 확인
```
