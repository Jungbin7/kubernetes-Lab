# Init Containers

## 1. Init Container란 무엇인가?
* **Init Container**는 Pod의 메인 애플리케이션 컨테이너가 실행되기 **전에** 먼저 실행되어 초기화 작업을 수행하는 특수 컨테이너입니다.
* 초기화 작업이 완료되면 종료되며, 메인 컨테이너와 달리 **Pod가 실행되는 동안 계속 떠 있지 않습니다.**
* 메인 컨테이너 이미지 안에 불필요한 유틸리티(`git`, `curl`, `nslookup`, `chown` 등)를 넣지 않고 보안과 이미지 크기를 깔끔하게 유지할 수 있다는 장점이 있습니다.

---

## 2. 동작 순서 및 특징
1. Pod가 스케줄링되면 `spec.initContainers`에 나열된 컨테이너들이 **정의된 순서대로 한 번에 하나씩** 실행됩니다.
2. 앞선 Init Container가 **정상 종료(Exit Code 0)**되어야 다음 Init Container가 시작됩니다.
3. 모든 Init Container가 성공적으로 종료된 후에야 `spec.containers`의 메인 컨테이너들이 동시에 시작됩니다.
4. Init Container가 실패하면 `restartPolicy`가 `Never`가 아닌 이상 성공할 때까지 재시작되며, 그동안 Pod 상태는 `Init:0/1`, `Init:CrashLoopBackOff`, `PodInitializing` 등으로 표시됩니다.

---

## 3. 많이 사용하는 Init Container 패턴 5가지

### 1) 선행 서비스 및 DB 준비 대기
메인 앱이 DB나 다른 API 서비스보다 먼저 켜져서 연결 실패로 죽는 것을 방지합니다.
```yaml
initContainers:
- name: wait-for-db
  image: busybox:1.28
  command: ['sh', '-c', 'until nslookup mydb.default.svc.cluster.local; do echo waiting for mydb; sleep 2; done']
```

### 2) 공유 볼륨에 파일·소스 코드·설정 사전 다운로드
메인 컨테이너가 실행되기 전에 `emptyDir` 볼륨에 정적 파일이나 설정 파일을 내려받아 두고, 메인 컨테이너는 이를 읽기만 합니다.
```yaml
initContainers:
- name: fetch-html
  image: busybox:1.28
  command: ['sh', '-c', 'wget -O /work-dir/index.html http://example.com']
  volumeMounts:
  - name: workdir
    mountPath: /work-dir
containers:
- name: nginx
  image: nginx
  volumeMounts:
  - name: workdir
    mountPath: /usr/share/nginx/html
volumes:
- name: workdir
  emptyDir: {}
```

### 3) 볼륨 디렉터리 권한 및 소유권 사전 설정
메인 컨테이너가 보안상 루트가 아닌 일반 유저(`runAsUser: 1000`)로 실행되어야 할 때, Init Container가 먼저 마운트된 볼륨의 소유권을 변경해 둡니다.
```yaml
initContainers:
- name: fix-permissions
  image: busybox:1.28
  command: ['sh', '-c', 'chown -R 1000:1000 /data']
  volumeMounts:
  - name: app-data
    mountPath: /data
```

### 4) DB 스키마 마이그레이션 및 초기 데이터 시딩
애플리케이션 서버가 트래픽을 받기 전에 테이블 생성이나 마이그레이션 스크립트를 1회 먼저 실행합니다.

### 5) 동적 설정 파일 생성
환경변수나 Secret 값을 조합해 메인 앱이 읽을 최종 설정 파일(`/etc/config/app.conf`)을 미리 렌더링해 둡니다.

---

## 4. 일반 `containers` vs Init Container vs 네이티브 Sidecar 비교

| 구분 | `containers` | 일반 `initContainers` | 네이티브 Sidecar (`initContainers` + `restartPolicy: Always`) |
| :--- | :--- | :--- | :--- |
| **실행 시점** | Init 완료 후 동시 시작 | 메인 컨테이너 시작 전 순차 실행 | 메인 컨테이너 시작 전 먼저 시작 |
| **종료 방식** | Pod 종료 시까지 계속 실행 | 작업 완료 후 정상 종료 | 종료되지 않고 백그라운드 상시 실행 |
| **Readiness/Liveness Probe** | 지원 | 미지원 | 지원 |

---

## 5. YAML 작성 및 문법 주의사항
`spec.initContainers`와 `spec.containers`는 모두 `spec:` 바로 아래에 **나란히** 위치해야 합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: red
spec:
  initContainers:
  - name: red-initcontainer
    image: busybox
    command: ['sh', '-c', 'sleep 20']
  containers:
  - name: red-container
    image: busybox:1.28
    command: ['sh', '-c', 'echo The app is running! && sleep 3600']
```

* `containers:` 헤더 줄을 지우고 `initContainers:`로 바꾸면 기존 메인 컨테이너까지 초기화 컨테이너로 들어가 버립니다. 반드시 두 블록을 각각 유지해야 합니다.
* `command: ['sh', '-c', 'sleep 20']`처럼 인라인 배열을 쓸 때는 여는 대괄호 `[`와 닫는 대괄호 `]`가 모두 있어야 합니다.

---

## 6. Init Container 장애 디버깅 절차
Pod가 `Init:CrashLoopBackOff` 또는 `PodInitializing` 상태에서 넘어가지 않을 때는 아래 순서로 원인을 찾습니다.

```bash
# 1단계: 실패 중인 Init Container 이름 확인
kubectl describe pod orange

# 2단계: 해당 Init Container의 로그 확인
kubectl logs orange -c init-myservice

# 3단계: 매니페스트 추출, 수정 및 강제 재생성
kubectl get pod orange -o yaml > orange.yaml
vi orange.yaml
kubectl replace --force -f orange.yaml
```

> 공식 문서: [Kubernetes Docs - Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
