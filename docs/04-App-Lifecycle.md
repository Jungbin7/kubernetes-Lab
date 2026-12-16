# 04. Application Lifecycle Management

## 랩 진행 체크리스트
- [ ] Practice Test: Rolling Updates and Rollbacks
- [ ] Practice Test: Commands and Arguments
- [ ] Practice Test: Env Variables
- [ ] Practice Test: Secrets
- [ ] Practice Test: Multi Container PODs
- [ ] Practice Test: Init Containers
- [ ] Lab: Manual Scaling
- [ ] Lab: HPA
- [ ] Lab: Install VPA
- [ ] Lab: Modifying CPU resources in VPA

---

## 핵심 개념 및 복습 노트

### 2.6 리소스 수정 3대 선택 규칙 & Rolling Update / Rollback

#### 1) 리소스 수정 방법 3단계 판단 기준

| 상황 조건 | 최우선 선택 방법 | 명령어 예시 | 주의사항 |
| :--- | :--- | :--- | :--- |
| **1. `Deployment`/`DaemonSet`의 '이미지'만 바꿀 때** | **`kubectl set image`** | `kubectl set image deploy/frontend simple-webapp=kodekloud/webapp-color:v2` | 편집기를 열 필요 없이 1줄로 즉시 무중단 업데이트 |
| **2. `Deployment`/`Service`의 기타 설정을 바꿀 때** | **`kubectl edit`** | `kubectl edit deploy frontend` | "do not delete and recreate" 요구 시 반드시 사용 (`replace --force` 금지) |
| **3. 단독 `Pod`의 수정 불가 필드를 바꿀 때** | **YAML 추출 후 `replace --force`** | `kubectl get pod p1 -o yaml > p1.yaml`<br>`kubectl replace --force -f p1.yaml` | `command`, `port`, `nodeName`, `priorityClassName` 등 불변 필드 변경 시 필수 |

---

#### 2) Rolling Update & Rollback 필수 명령어
```bash
# 1. 배포 진행 상태 실시간 확인 (완료 시까지 대기)
kubectl rollout status deployment/frontend

# 2. 배포 이력(리비전) 조회
kubectl rollout history deployment/frontend

# 3. 직전 버전으로 즉시 롤백 (Rollback)
kubectl rollout undo deployment/frontend

# 4. 특정 리비전 번호로 롤백
kubectl rollout undo deployment/frontend --to-revision=1

# 5. Deployment 파드 전체 재시작 트리거
kubectl rollout restart deployment/frontend
```

---

#### 3) `RollingUpdate` vs `Recreate` 배포 전략 및 계산법

| 배포 전략 (`strategy.type`) | 동작 방식 | 특징 |
| :--- | :--- | :--- |
| **`RollingUpdate`** (기본값) | 구버전 파드를 일정 비율씩 끄면서 신버전 파드를 순차 교체 | 무중단 배포 가능. `maxUnavailable`, `maxSurge` 옵션 사용 |
| **`Recreate`** | 기존 파드를 **전부 한꺼번에 종료**시킨 후 신버전 파드를 새로 생성 | 짧은 다운타임(서비스 중단) 발생. DB 마이그레이션이나 구버전/신버전 공존 불가 앱에 사용 |

##### (1) `maxUnavailable` & `maxSurge` 계산 예시 (`replicas: 4` 기준)
* `25% max unavailable`: 업그레이드 중 **동시에 꺼져 있어도(`down`) 되는 파드 수** = $4 \times 25\% = 1$개
* `25% max surge`: 업그레이드 중 **목표치(4개)를 초과해 추가로 띄울 수 있는 파드 수** = $4 \times 25\% = 1$개

##### (2) `RollingUpdate` ➔ `Recreate` 변경 시 필수 주의사항
* `type`을 `Recreate`로 바꿀 때는 기존에 있던 `rollingUpdate:` 하위 블록(`maxSurge`, `maxUnavailable`)을 **반드시 삭제**해야 합니다. 남겨두면 `Forbidden` 오류로 저장이 거부됩니다.
* `kubectl edit` 실행 시 오타나 문법 오류가 있으면 창이 닫히지 않고 파일 맨 위에 `# 에러 내용`이 표시되며 편집기가 다시 열립니다.

##### (3) `Recreate` 전략의 실제 다운타임(`Failed`) 발생 원리
`Recreate` 상태에서 재배포(`set image` 또는 `rollout restart`)를 실행하면 다음 순서로 트래픽 공백이 발생합니다:
1. 기존 파드 전부가 `Terminating` 상태로 전환됨 (새 파드는 아직 0개).
2. 종료 유예 시간(약 30초) 동안 기존 파드가 아직 살아있어 잠시 `OK` 응답이 유지됨.
3. 기존 파드가 완전히 삭제된 직후부터 새 파드가 준비(`Ready`)되기 전까지, **요청을 받아줄 파드가 0개가 되어 `Failed`(접속 실패)가 발생**함.
4. 새 파드들이 모두 뜬 후 다시 `OK` 응답으로 복구됨.

---

#### 4) `kubectl patch`는 꼭 외워야 하는가? (도구 선택 기준 정리)

솔루션에 자주 등장하는 `kubectl patch`는 편집기를 열지 않고 JSON 문자열로 특정 필드만 덮어쓰는 고급 명령어입니다:
```bash
kubectl patch deployment frontend -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
```
* **결론**: `patch`는 JSON 중괄호와 따옴표 오타가 나기 쉬우므로 **외우실 필요가 전혀 없습니다.**
* 실전과 시험에서는 아래 3가지만 사용해도 모든 문제를 100% 풀 수 있습니다:
  1. 이미지만 바꿀 때 ➔ `kubectl set image`
  2. Deployment/Service 설정을 바꿀 때 ➔ `kubectl edit`
  3. 단독 Pod의 수정 불가 필드를 바꿀 때 ➔ YAML 추출 후 `kubectl replace --force`

---

---

### 3.3 Environment Variables(환경변수) vs Labels(라벨) 완벽 구분

둘 다 `키: 값` 형태로 작성되지만, **붙는 위치와 읽는 주체**가 완전히 다릅니다.

#### 1) `Labels` vs `Env` 비교표
| 구분 | 붙는 위치 | 읽는 주체 | 역할 (비유) |
| :--- | :--- | :--- | :--- |
| **`Labels` & `Selector`** | 파드 **바깥쪽** (`metadata.labels`) | **쿠버네티스** (`Service`, `Deployment`) | 파드를 그룹으로 묶고 **찾아갈 때** 쓰는 택배 송장 스티커 |
| **`Env` (환경변수)** | 컨테이너 **안쪽** (`spec.containers[*].env`) | **내부 앱 프로그램** (`python`, `java` 등) | 앱이 실행될 때 쓸 **내부 설정값** (DB 비밀번호, 배경색 등) |

* **핵심**: 쿠버네티스는 컨테이너 안의 `env`를 보지 않으므로 `env`로 파드를 찾아갈 수 없고, 반대로 앱 프로그램은 파드 바깥의 `labels`를 읽지 않습니다.

---

#### 2) 파드 YAML에서 환경변수(`env`) 주입 3가지 패턴

```yaml
spec:
  containers:
  - name: webapp-color
    image: kodekloud/webapp-color
    # [방법 1] 직접 값 입력 (Plain Key-Value)
    env:
    - name: APP_COLOR
      value: "pink"

    # [방법 2] ConfigMap / Secret에서 특정 키 1개만 꺼내오기
    - name: DB_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: host
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password

    # [방법 3] ConfigMap / Secret의 모든 키-값을 한꺼번에 전부 환경변수로 주입
    envFrom:
    - configMapRef:
        name: app-config
    - secretRef:
        name: db-secret
```

---

### 3.4 ConfigMap의 존재 이유 & `kubectl create` 명령형 치트시트

#### 1) ConfigMap을 쓰는 이유 ("공용 설정 사물함")
* 파드 100개에 각각 `DB_HOST=sql01`이나 `APP_COLOR=darkblue`를 직접 하드코딩해 두면, 설정이 바뀔 때마다 모든 파드 YAML을 찾아 고쳐야 합니다.
* **`ConfigMap`이라는 별도의 설정 보관함**에 값들을 따로 모아두고 파드가 이를 참조하게 하면, **파드 YAML을 건드리지 않고 ConfigMap만 갈아끼워 개발/운영 환경 설정을 손쉽게 분리·관리**할 수 있습니다.
* 참고: 일반 텍스트 설정은 `ConfigMap`, 비밀번호/토큰/인증서 등 암호화가 필요한 민감 정보는 `Secret`에 분리 보관합니다.

---

#### 2) 자주 쓰는 `kubectl create` 리소스별 명령어 치트시트

| 리소스 | 명령형 생성 문법 | 핵심 옵션 설명 |
| :--- | :--- | :--- |
| **Pod** | `kubectl run p1 --image=nginx` | 파드만 유일하게 `create` 대신 **`run`** 사용 |
| **Deployment** | `kubectl create deploy d1 --image=nginx --replicas=3` | 복제본 개수 `--replicas` 지정 |
| **ConfigMap** | `kubectl create cm c1 --from-literal=K=V` | 직접 값 입력 `--from-literal`, 파일 통째로 넣기 `--from-file` |
| **Secret** | `kubectl create secret generic s1 --from-literal=PW=1234` | `generic` 키워드 필수 (`tls`, `docker-registry` 등 구분용) |
| **Service** | `kubectl expose deploy d1 --port=80 --target-port=8080` | 기존 파드/디플로이먼트에 즉시 Service 연결 (`--type=NodePort` 가능) |
| **Namespace** | `kubectl create ns my-ns` | 네임스페이스 생성 |
| **ServiceAccount** | `kubectl create sa my-sa` | 파드용 신분증 생성 |
| **Job / CronJob** | `kubectl create job j1 --image=busybox -- sleep 5` | 배치 작업 생성 (`cronjob`은 `--schedule="*/5 * * * *"` 추가) |

* **시험장 치트키**: 옵션 이름이 기억나지 않을 때는 **`kubectl create <리소스명> -h`**를 치면 화면 맨 아래 `Examples:`에 실전 예시가 그대로 출력됩니다.

---

#### 3) `--from-literal` 명령어와 파드 연결(`valueFrom`) 실전 변환 비교

##### (1) `--from-literal`이 실제로 생성하는 YAML 모습
```bash
kubectl create configmap webapp-config-map --from-literal=APP_COLOR=darkblue --from-literal=APP_OTHER=disregard
```
위 명령어를 실행하면 아래 YAML이 자동 생성됩니다 (`--from-literal`은 파일이 아닌 직접 입력한 문자 그대로 `data:`에 넣는다는 뜻, 파일 통째로 넣을 때는 `--from-file=<경로>` 사용):
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: webapp-config-map
data:
  APP_COLOR: darkblue
  APP_OTHER: disregard
```

##### (2) 기존 파드(`value: pink`)를 `ConfigMap` 참조로 교체하기
실행 중인 파드의 `env`는 직접 수정이 불가능하므로 YAML 추출 후 `replace --force`로 교체합니다:
```yaml
# 수정 전 (직접 값 박기)
    env:
    - name: APP_COLOR
      value: pink

# 수정 후 (ConfigMap에서 특정 키 1개만 꺼내오기)
    env:
    - name: APP_COLOR
      valueFrom:
        configMapKeyRef:
          name: webapp-config-map
          key: APP_COLOR
```
```bash
kubectl get pod webapp-color -o yaml > webapp-color.yaml
# vi webapp-color.yaml 수정 후 강제 교체
kubectl replace --force -f webapp-color.yaml
```

---

### 3.5 Secret (보안 금고) 구조 및 생성

* **역할**: DB 비밀번호, API 토큰, SSL 인증서 등 민감 정보를 보관합니다.
* **`kubectl describe secret` 출력 특징**: 실제 값이 노출되지 않도록 용량(`570 bytes`)만 가려서 출력합니다.
* **ServiceAccount Token Secret 구성 요소** (`kubernetes.io/service-account-token`):
  * `ca.crt`: API 서버 신원 검증용 보안 인증서
  * `namespace`: 소속 네임스페이스 이름
  * `token`: API 서버 로그인용 암호화 토큰(JWT)
* **생성 및 파드 연결 (`envFrom`)**:
  ```bash
  # generic 타입으로 Secret 생성 (대소문자 정확히 일치)
  kubectl create secret generic db-secret \
    --from-literal=DB_Host=sql01 \
    --from-literal=DB_User=root \
    --from-literal=DB_Password=password123
  ```
  ```yaml
  # 파드에 Secret 전체 키 한꺼번에 주입
  spec:
    containers:
    - name: webapp
      image: kodekloud/simple-webapp-mysql
      envFrom:
      - secretRef:
          name: db-secret
  ```

---

---

## Part 4. 컨테이너 실행 제어 & 멀티 컨테이너 파드 패턴

### 4.1 컨테이너 실행 제어: `command` vs `args` 및 `/bin/sh -c` 사용 기준

#### 1) 도커(Docker)와 쿠버네티스 필드 1:1 대응
| 도커(Dockerfile) | 쿠버네티스(Pod YAML) | 역할 | 예시 |
| :--- | :--- | :--- | :--- |
| **`ENTRYPOINT`** | **`command`** | 실행할 **프로그램 본체** | `["sleep"]`, `["/bin/sh"]`, `["python"]` |
| **`CMD`** | **`args`** | 프로그램에 전달할 **인자(Arguments, 재료/옵션)** | `["5000"]`, `["-c", "echo hi"]` |

* **`Dockerfile` 내 명령어 실행 시점 구분**:
  * `FROM`, `RUN`, `COPY`: 도커 이미지를 **만들 때(빌드 시점)** 실행되는 준비 작업 (예: `RUN pip install flask`).
  * `ENTRYPOINT` + `CMD`: 만들어진 이미지로 컨테이너를 **실제 실행할 때(런타임)** 자동으로 돌아가는 **기본값(Default)** (예: `ENTRYPOINT ["python", "app.py"]` + `CMD ["--color", "red"]` ➔ 쿠버네티스 YAML에서 `command`나 `args`를 따로 적지 않으면 기본값인 `red`로 실행되고, YAML에 `args`를 적어주면 그 값으로 덮어씀).

* **`args`는 필수인가?**
  * **`args`는 선택 사항입니다.** `command: ["sleep", "5000"]`처럼 `command` 안에 프로그램과 인자를 한꺼번에 적어버리면 `args`는 생략해도 됩니다.
  * 반대로 이미지 자체에 `ENTRYPOINT`가 이미 박혀 있을 때, 프로그램은 그대로 두고 뒤에 붙는 숫자/옵션만 바꾸고 싶을 때는 `command` 없이 **`args`만** 작성합니다.
* **주의 (들여쓰기 및 문자열 따옴표 규칙)**:
  * `command`와 `args`는 `image:`와 같은 세로 열(컨테이너 내부 속성)에 맞춰 적어야 합니다.
  * 타입이 문자열 배열(`[]string`)이므로 **숫자(`"5000"`)도 반드시 큰따옴표(`"`)로 감싸고**, 띄어쓰기 단위로 쉼표로 분리해야 합니다.

---

#### 2) YAML 작성 가능한 모든 패턴 총정리 (`sleep 5000` 기준)

```yaml
# [방식 1] command 한 줄 대괄호 (가장 깔끔함)
command: ["sleep", "5000"]

# [방식 2] command 세로 하이픈 리스트 (k get pod -o yaml 출력 형태)
command:
  - "sleep"
  - "5000"

# [방식 3] command + args 분리 (대괄호)
command: ["sleep"]
args: ["5000"]

# [방식 4] command + args 분리 (하이픈)
command:
  - "sleep"
args:
  - "5000"

# [방식 5] args만 사용 (이미지에 ENTRYPOINT가 이미 정의되어 있을 때)
args: ["5000"]

# [방식 6] 플래그 옵션(--color=green)을 args로만 전달하는 2가지 동일 문법
# 6-1) 세로 하이픈 방식 (문자열 따옴표 생략 가능)
args:
  - --color=green

# 6-2) 한 줄 대괄호 방식
args: ["--color=green"]
```

* **YAML 배열(`[]string`) 작성 시 주의점 2가지**:
  1. **값이 1개여도 무조건 배열**: `command`와 `args`는 둘 다 `<[]string>` 타입이므로 `args: "5000"`(❌)처럼 단일 문자열로 적으면 에러가 납니다. 반드시 `args: ["5000"]` 또는 `- "5000"`으로 배열 표기해야 합니다. (`[]`와 `-` 하이픈은 모양만 다를 뿐 100% 동일한 배열 문법)
  2. **`kubectl describe` 화면과 실제 YAML 구별**: `kubectl describe pod`는 보기 좋게 `[]`, `-`, `"`를 전부 떼어내고 출력하는 요약 화면입니다. 실제 파일에 그대로 쓰면 문법 에러가 나며, 진짜 YAML 구조는 `kubectl get pod <파드명> -o yaml`로 확인해야 합니다.

---

#### 3) 언제 `/bin/sh -c`를 쓰고, 언제 `sleep 5000`처럼 바로 쓰는가?

##### 경우 A: 단일 명령어 1개만 실행할 때 (`sleep 5000` 등)
* 파이프(`|`), 리다이렉션(`>`), 세미콜론(`;`), 반복문(`while`) 같은 **쉘 문법이 필요 없을 때**는 굳이 쉘(`/bin/sh`)을 거치지 않고 프로그램을 `command`에 바로 적습니다.

##### 경우 B: 쉘 문법(`;`, `&&`, `>`, `|`, `while`)이 필요할 때 (`/bin/sh -c` 필수)
* `>` (파일 쓰기), `;` (연속 실행), `while` (반복문)은 리눅스의 단일 프로그램이 아니라 **쉘(Shell) 프로그램만 해석할 수 있는 문법**입니다.
* 따라서 쉘 프로그램(`/bin/sh`)을 `command`로 띄우고, `-c` 옵션과 실행할 스크립트 전체를 `args`로 넘겨야 합니다:
```yaml
command: ["/bin/sh", "-c"]
args: ["while true; do date >> /var/log/app.log; sleep 5; done"]
# 또는 한 줄: command: ["/bin/sh", "-c", "while true; do date >> /var/log/app.log; sleep 5; done"]
```

---

#### 4) `kubectl run`에서 `--command`를 쓰는 이유
* `kubectl run ... -- sleep 1000` (`--command` 생략): YAML의 **`args`**로 들어감. 이미지에 고정된 `ENTRYPOINT`(예: `python`)가 있다면 `python sleep 1000`처럼 붙어서 에러가 날 수 있음.
* `kubectl run ... --command -- sleep 1000` (`--command` 포함): YAML의 **`command`**로 들어가 이미지의 기본 실행 프로그램을 완전히 덮어쓰므로 확실하게 실행됨.

---

#### 5) 공식 문서 4대 조합 규칙 및 실무 표준 패턴

##### (1) 도커 이미지(`ENTRYPOINT` / `CMD`)와 쿠버네티스(`command` / `args`) 조합 규칙
| 도커 이미지 | 쿠버네티스 YAML 설정 | 실제 실행 결과 |
| :--- | :--- | :--- |
| `ENTRYPOINT` + `CMD` | 미지정 (생략) | 이미지 기본값(`ENTRYPOINT` + `CMD`) 그대로 실행 |
| `ENTRYPOINT` + `CMD` | **`args`만 지정** | **이미지 `ENTRYPOINT`는 유지**하고, 뒤의 인자만 내 `args`로 교체 |
| `ENTRYPOINT` + `CMD` | **`command`만 지정** | 이미지 기본값 전부 무시하고 내 `command`만 실행 |
| `ENTRYPOINT` + `CMD` | **`command` + `args` 둘 다 지정** | 이미지 기본값 전부 무시하고 내 `command` + `args` 실행 |

##### (2) 실무 오픈소스(Prometheus, ArgoCD, Ingress-Nginx) 표준 패턴
실무에서는 실행 바이너리를 `command`에 두거나 생략하고, `--config`, `--port` 같은 수많은 실행 플래그들을 **`args` 아래에 하이픈(`-`) 리스트로 나열**하여 한 줄씩 관리합니다:
```yaml
# ArgoCD 실무 배포 패턴 예시
containers:
  - name: argocd-server
    image: quay.io/argoproj/argocd:v2.9.3
    command: ["argocd-server"]
    args:
      - --staticassets=/shared/app
      - --redis=argocd-redis:6379
      - --insecure
```

---

### 4.2 멀티 컨테이너 파드 & 사이드카(Sidecar) 로깅 원리

#### (1) 멀티 컨테이너 YAML 작성 (`containers:` 아래 `-` 나열)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: yellow
spec:
  containers:
  - name: lemon
    image: busybox
    command: ["sleep", "1000"]    # busybox처럼 즉시 종료되는 이미지는 필수 유지 명령 필요
  - name: gold
    image: redis
```

#### (2) 기본 로그(`kubectl logs`) 저장 위치 vs 파일 기반 로깅
* **기본 로그(`kubectl logs`) 원리**:
  * 컨테이너 내부 앱이 **표준 출력(`stdout` / `stderr`)**으로 내보내는 내용을 노드(`containerd`/`kubelet`)가 자동으로 워커 노드의 **`/var/log/pods/<네임스페이스>_<파드명>_<UID>/<컨테이너명>/0.log`**에 저장하며, `kubectl logs`는 이 파일을 읽어 출력합니다.
* **앱이 자체 파일(`/log/app.log`)에 로그를 남길 때**:
  * 코드가 화면(`stdout`)이 아닌 자체 경로(`/log/app.log`)에 직접 기록하면 `kubectl logs`에는 아무것도 나오지 않습니다.
  * 이때 같은 파드 안에 **사이드카 컨테이너(`filebeat`, `fluentd` 등)**를 추가해 볼륨(`/log`)을 공유하면, 사이드카가 파일 로그를 읽어 외부 저장소(ElasticSearch/Kibana)로 전송하거나 `stdout`으로 출력해 줍니다.

#### (3) `hostPath` vs `mountPath` (볼륨 마운트 경로 매핑)
* **USB 드라이브 비유**: USB 안에 `app.log` 파일이 1개 들어있을 때, 노트북 A에 꽂으면 `E:\app.log`로 보이고 노트북 B에 꽂으면 `F:\app.log`로 보이지만 **실제 파일은 동일한 1개**입니다.
* 마찬가지로 노드(바깥)의 **`hostPath` (`/var/log/webapp`)**와 컨테이너(안쪽)의 **`mountPath` (`/log`)**를 마운트(`volumeMounts`)로 연결해 두면:
  * 노드 바깥에서 읽을 때: `/var/log/webapp/app.log`
  * 컨테이너 안(`kubectl exec`)에서 읽을 때: `/log/app.log`
  * 양쪽에서 이름은 달라도 완전히 같은 파일을 바라보게 됩니다.

#### (4) 네이티브 사이드카(Native Sidecar, v1.29+) 로깅 파이프라인
* **동작 원리**: `spec.initContainers` 안에 **`restartPolicy: Always`**를 지정하면, 일반 초기화 컨테이너와 달리 종료되지 않고 메인 컨테이너보다 먼저 켜진 뒤 파드가 살아있는 동안 계속 유지됩니다.
* **로그 전달 흐름**: `app` 컨테이너(`/log/app.log` 기록) ➔ 공유 볼륨 `log-volume` ➔ `sidecar` (`filebeat`, `/var/log/event-simulator` 마운트) ➔ `Elasticsearch:9200` ➔ `Kibana` UI 조회.
* **실전 YAML 추가 패턴**:
  ```yaml
  spec:
    initContainers:
    - name: sidecar
      image: kodekloud/filebeat-configured
      restartPolicy: Always           # 파드 전체가 아닌 initContainer 블록 내부에 지정
      volumeMounts:
      - name: log-volume
        mountPath: /var/log/event-simulator
    containers:
    - name: app
      ...
  ```
* **파드 즉시 교체 명령 (`--now`)**:
  ```bash
  # 30초 유예 대기 없이 즉시 삭제하여 AlreadyExists 에러 방지
  kubectl -n elastic-stack delete pod app --now
  kubectl apply -f /root/elastic-search/app.yaml
  ```

---

### 4.3 Init Containers(초기화 컨테이너) 동작 원리 및 YAML 작성 주의점

#### 1) Init Containers 동작 원리 및 순차 실행 규칙
* **순차 실행 (Sequential)**:
  * 일반 `containers:`는 모두 동시에 켜지지만, `initContainers:`는 **1번이 완전히 성공 종료된 뒤에야 2번이 시작**됩니다.
  * 예: `warm-up-1` (`sleep 600`) + `warm-up-2` (`sleep 1200`) ➔ 총 $600 + 1200 = 1800$초(**30분**) 뒤에 메인 컨테이너가 시작됨.
  * 대기 중인 뒷순위 Init Container는 `Waiting (Reason: PodInitializing)` 상태를 유지합니다.

---

#### 2) 기존 파드에 `initContainers` 추가 시 YAML 작성 및 추출 주의점
```yaml
spec:
  initContainers:
  - name: red-initcontainer
    image: busybox
    command: ["sleep", "20"]     # image, name과 같은 세로 열(들여쓰기 일치)
  containers:
  - ...
```
* **추출 주의**: 반드시 `kubectl get pod <파드명> -o yaml > pod.yaml`처럼 **단일 파드 이름을 명시**해서 추출해야 합니다. 이름을 빼고 `kubectl get pods -o yaml`로 추출하면 `items:` 전체 목록이 저장되어 엉뚱한 첫 번째 파드(`blue` 등)를 수정하게 됩니다.
* **반영 명령**: `kubectl replace --force -f red.yaml` 후 `initContainers`의 대기 시간(예: 20초)이 지나 `Running` 상태가 될 때까지 기다립니다 (`kubectl get pod red -w`).

---

---

### 6.2 수동 스케일링 (`kubectl scale`)

자동 스케일러(`HPA`) 없이 관리자가 수동으로 Deployment/ReplicaSet의 파드 개수를 즉시 늘리거나 줄이는 명령어입니다:
```bash
# Deployment 파드 개수를 5개로 증설
kubectl scale deployment <디플로이먼트명> --replicas=5

# Deployment 파드 개수를 1개로 축소
kubectl scale deployment <디플로이먼트명> --replicas=1
```

---

### 6.3 HPA (`HorizontalPodAutoscaler`) 자동 스케일링

#### 1) HPA의 역할과 필수 전제 조건
* **역할**: `metrics-server`가 수집하는 파드 CPU/메모리 사용량을 감시하여, 부하가 늘면 Deployment의 `replicas`를 자동으로 늘리고 한가해지면 다시 줄여줍니다.
* **필수 전제 조건 2가지**:
  1. 클러스터에 **`metrics-server`**가 설치되어 있어야 합니다.
  2. 대상 파드 컨테이너에 **`resources.requests.cpu`**가 설정되어 있어야 `%` 사용률을 계산할 수 있습니다. (없으면 `<unknown>`으로 뜨며 작동 불가)

---

#### 2) HPA YAML 구조 해부 (`autoscaling/v2`)
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  creationTimestamp: null     # apply 전 템플릿 상태라 null (생성 후 자동 기록)
  name: nginx-deployment      # HPA 객체 이름
spec:
  maxReplicas: 3              # 최대 파드 수 (minReplicas 생략 시 기본값 1)
  metrics:
  - type: Resource            # 기본 자원(CPU/메모리) 기준
    resource:
      name: cpu               # CPU 감시
      target:
        type: Utilization     # % 비율 기준
        averageUtilization: 80  # 파드의 requests.cpu 대비 평균 80% 유지 목표
  scaleTargetRef:             # 조절할 대상 리소스 지정
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
status:                       # apply 전에는 0/null, 배포 후 현재 상태로 자동 채워짐
  currentMetrics: null
  desiredReplicas: 0
  currentReplicas: 0
```

---

#### 3) 생성 방법 2가지 (둘 중 하나만 선택 실행)
1. **명령형 (`kubectl autoscale`)**:
   ```bash
   kubectl autoscale deployment nginx-deployment --max=3 --cpu=80%
   ```
2. **선언형 (`kubectl apply -f`)**:
   ```bash
   kubectl apply -f /root/autoscale.yml
   ```
* 두 방법은 완전히 동일한 HPA 객체를 생성하므로, 실전에서는 **둘 중 편한 방법 1가지만 실행**하면 됩니다. (조회 단축어: `kubectl get hpa`)

---

#### 4) 실전 트러블슈팅: HPA `TARGETS`가 `<unknown>/80%`로 뜰 때
* **원인**: 대상 파드(Deployment)에 **`resources.requests.cpu`가 빠져 있음**.
* **이유**: HPA의 CPU %는 $\frac{\text{현재 실제 CPU 사용량}}{\texttt{requests.cpu}\text{ (분모)}}$로 계산하므로, 분모(`requests.cpu`)가 없으면 나눗셈이 불가능해 `<unknown>`으로 표시됩니다.
* **진단 명령어**:
  ```bash
  kubectl describe hpa nginx-deployment
  # Events에 "FailedGetResourceMetric" / "missing request for cpu in container ..." 에러 확인
  ```
* **해결**: Deployment의 컨테이너 스펙에 `resources.requests.cpu`를 추가하고 `apply`한 뒤 `kubectl get hpa --watch`로 숫자가 정상화되는지 확인합니다.

---

#### 5) HPA와 Deployment `replicas` 우선순위 및 실무 운영 규칙
* **HPA의 우선 제어**: Deployment YAML에 `replicas: 7`이 적혀 있어도, HPA(`maxReplicas: 3`)가 붙어 있으면 `apply` 직후 잠깐 7로 늘어나려다 HPA가 즉시 개입해 `3`으로 깎아내립니다. 이후 실제 CPU 사용률이 `0%/80%`로 낮으면 HPA가 최소치(`MINPODS: 1`)까지 자동으로 줄입니다.
* **실무 규칙**: HPA를 연결해 운영하는 Deployment YAML 파일에서는 배포할 때마다 파드 수가 튀는 현상을 막기 위해 **`spec.replicas` 필드를 아예 생략**하는 것이 정석입니다.

---

### 6.4 VPA (`VerticalPodAutoscaler`) 구조 및 설치 원리

#### 1) HPA vs VPA 핵심 비교
| 구분 | HPA (수평 확장) | VPA (수직 확장) |
| :--- | :--- | :--- |
| **조절 대상** | **파드 개수** (`replicas`: 1 ➔ 3) | 파드 1개의 **CPU/메모리 크기** (`requests`/`limits`: 100m ➔ 500m) |
| **파드 재시작** | 무중단으로 파드만 추가/제거 | 실행 중인 파드의 `requests`는 수정 불가하므로 **기존 파드를 종료(Evict) 후 새 크기로 재생성** |
| **기본 설치 여부** | 쿠버네티스 기본 내장 | **별도 설치 필요** (CRD + RBAC + 3개 컴포넌트 + TLS 인증서) |

---

#### 2) VPA 핵심 컴포넌트 3종
1. **Recommender (추천기)**: 파드의 실제 CPU/메모리 사용 패턴을 분석하여 적정 `requests` 값을 계산합니다.
2. **Updater (업데이터)**: 현재 파드 크기와 추천 값의 차이가 크면 기존 파드를 종료(`Evict`)시켜 재생성을 유도합니다.
3. **Admission Controller (입구 검색대)**: 파드가 새로 생성되어 API 서버를 통과할 때, Recommender가 계산한 새 `requests` 값을 파드 YAML에 자동 주입합니다.

---

#### 3) 왜 CRD/RBAC을 따로 설치하고, `./hack/vpa-up.sh` 스크립트를 쓰는가?
* **CRD (`vpa-crds.yml`)**: 쿠버네티스 기본 API 서버는 `VerticalPodAutoscaler`라는 리소스 종류를 모르기 때문에, 새 `kind:`를 API 사전에 등록하기 위해 먼저 설치합니다 (`unrecognized format "int32"` 경고는 무시 가능).
* **RBAC (`vpa-rbac.yml`)**: 외부 추가 프로그램인 VPA가 다른 파드의 자원량을 조회하고 종료시킬 수 있도록 클러스터 접근 권한(`ServiceAccount`, `ClusterRole` 등)을 부여합니다.
  * **권한이 여러 줄 생성되는 이유 (최소 권한 분리 원칙)**: 추천기(`metrics-reader`), 업데이터(`evictioner`), 체크포인트(`checkpoint-actor`) 등 3개 컴포넌트가 각자 수행하는 작업에 필요한 권한만 잘게 쪼개어 부여하기 때문입니다.
* **`./hack/vpa-up.sh` 스크립트 실행 이유**:
  * **`kube-apiserver` ↔ `vpa-admission-controller` 간 HTTPS 통신**: 파드가 새로 생성될 때 `kube-apiserver`가 입구 검색대(`vpa-admission-controller`)에게 HTTPS 암호화 통신으로 CPU/메모리 추천 값을 질의해야 하므로(`kubelet`과의 통신이 아님), 클러스터 환경에 맞춘 **TLS 인증서(`secret/vpa-tls-certs`)를 동적으로 생성**해야 합니다.
  * 정적인 YAML 파일 1개만 `apply` 해서는 인증서를 자동 생성할 수 없으므로, 공식 저장소(`--depth 1`로 최신 커밋만 빠르게 클론)를 받은 뒤 `./hack/vpa-up.sh`로 CRD + RBAC + TLS 인증서 + 3개 VPA 파드를 한 번에 설치합니다.

```bash
# 설치 후 kube-system에 3개 VPA 파드 실행 확인
kubectl -n kube-system get pods | grep vpa
```

---

#### 4) VPA GitHub 저장소 구조 및 2개 CRD가 설치되는 이유

##### (1) `kubernetes/autoscaler` 저장소 폴더 구성
* `pkg/`: Go 언어로 개발된 VPA 소스코드
* `deploy/`: VPA 배포용 YAML 모음 (`vpa-v1-crd-gen.yaml`, `vpa-rbac.yaml`, 3개 컴포넌트 Deployment YAML)
* `hack/vpa-up.sh`: 위 YAML 파일들을 순서대로 `apply`하고 TLS 인증서(`secret/vpa-tls-certs`)까지 생성해 주는 자동 설치 스크립트

##### (2) `kubectl get crd` 시 VPA CRD가 2개 생성되는 이유
| CRD 이름 | 역할 | 사용자 직접 작성 여부 |
| :--- | :--- | :---: |
| **`verticalpodautoscalers.autoscaling.k8s.io`** | 어떤 파드를 어떤 모드(`Off`/`Auto`)로 자동 조절할지 정의하는 **VPA 설정서** | **O (사용자가 작성)** |
| **`verticalpodautoscalercheckpoints.autoscaling.k8s.io`** | `vpa-recommender`가 수집·계산한 파드 자원 통계를 재시작 후에도 잃어버리지 않도록 `etcd`에 임시 저장하는 **내부 기억 저장소(체크포인트)** | X (시스템 자동 관리) |

---

#### 5) VPA 실전 트러블슈팅: `"Too few replicas"` 안전장치

* **증상 (`vpa-updater` 로그)**:
  ```bash
  kubectl -n kube-system logs deploy/vpa-updater | grep -i "too few replicas"
  # "Too few replicas" kind="ReplicaSet" object="default/flask-app-..." livePods=1 requiredPods=2 globalMinReplicas=2
  ```
* **원인**:
  * VPA는 파드 크기를 바꾸기 위해 기존 파드를 종료(Evict)하고 새로 띄워야 합니다.
  * 이때 서비스가 완전히 끊기는 것을 막기 위해 `vpa-updater`는 기본적으로 **`globalMinReplicas=2` (최소 2개 이상 살아있어야 1개씩 교체 가능)**라는 안전 규칙을 적용합니다.
  * 파드가 1개뿐이면 종료를 건너뛰고 위 경고 로그를 남깁니다.
* **해결 방법**:
  ```bash
  # 파드 개수를 최소 2개 이상으로 증설
  kubectl scale deployment flask-app --replicas=2
  kubectl describe vpa flask-app
  ```
  *(참고: `metrics-server`가 클러스터에 없으면 `vpa-recommender`가 추천 수치를 계산할 수 없어 Recommendation 영역이 비어있게 됩니다.)*

---
