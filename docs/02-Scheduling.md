# 02. Scheduling

## 랩 진행 체크리스트
- [ ] Practice Test: Manual Scheduling
- [ ] Practice Test: Labels and Selectors
- [ ] Practice Test: Taints and Tolerations
- [ ] Practice Test: Node Affinity
- [ ] Practice Test: Resource Limits
- [ ] Practice Test: DaemonSets
- [ ] Practice Test: Static PODs
- [ ] Practice Test: Priority Classes
- [ ] Practice Test: Multiple Schedulers
- [ ] Lab: Admission Controllers
- [ ] Lab: Validating and Mutating Admission Controllers

---

## 핵심 개념 및 복습 노트

### 3.1 Selector, Template, Label의 관계와 일치 규칙

Deployment 매니페스트 작성 시 라벨이 쓰이는 세 위치의 목적과 제약 조건입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deploy
  labels:
    app: my-deploy      # [A] Deployment 자체의 라벨

spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-server   # [B] 관리 대상 파드를 식별하는 라벨 조건

  template:             # 파드 템플릿
    metadata:
      labels:
        app: web-server # [C] 생성될 파드에 붙일 라벨
    spec:
      containers:
      - name: nginx
        image: nginx
```

#### 1) 가장 쉬운 마트 진열대 비유
* **`selector` (직원의 눈 / 확인 기준)**:
  * "진열대에 **`app: web-server`** 상표(라벨)를 단 파드가 지금 몇 개 있나 센다."
* **`template` (창고의 물건 틀 / 생산 설계도)**:
  * "세어봤더니 목표 개수(`replicas: 3`)보다 부족할 때, **실제로 새로 찍어내어 진열대에 채워 넣을 파드의 제품 사양서**."
* **핵심 원리**:
  * **새로 생성되는 파드의 실제 라벨은 바로 `template.metadata.labels`에 적힌 라벨을 그대로 달고 태어납니다.**
  * 파드가 태어날 때 가슴팍에 붙이고 나올 스티커가 바로 `template` 안의 라벨입니다.

---

#### 2) 매칭 제약 조건 (왜 둘이 같아야 하는가?)
* `[B] selector.matchLabels`와 `[C] template.metadata.labels`는 **100% 일치**해야 합니다.
* **불일치 시 발생하는 문제**:
  * 직원은 `app: web-server`를 찾고 있는데(`selector`), 창고 틀(`template`)에서는 실수로 `app: db-server` 라벨을 단 파드를 찍어냅니다.
  * 직원이 진열대를 다시 봐도 `app: web-server`는 여전히 0개이므로, 파드가 모자란다고 판단하여 파드를 무한정 계속 생산하다가 서버가 다운됩니다.
* 따라서 쿠버네티스는 `[B]`와 `[C]`가 한 글자라도 다르면 `selector does not match template labels` 에러를 내며 배포를 사전에 거부합니다.
* **Service와의 연동**:
  * Service의 `spec.selector` 역시 파드가 입고 태어난 `[C]` 라벨과 일치해야 트래픽이 정상적으로 전달됩니다.

---

### 3.2 라벨 명령형 생성 및 검색 (`-l`, `--show-labels`)

#### 1) 파드 생성 시 라벨 부여 문법
```bash
# 올바른 문법: 키=값 (등호 사용)
kubectl run redis --image=redis:alpine --labels="tier=db"

# 복수 라벨 부여
kubectl run redis --image=redis:alpine --labels="tier=db,env=prod"
```
주의: 콜론(`--labels=tier:db`)을 사용하면 문법 오류가 발생합니다.

#### 2) 라벨 기반 검색 (`-l`)
```bash
# tier=db 라벨이 달린 파드 검색
kubectl get pods -l tier=db

# 전체 네임스페이스에서 검색
kubectl get pods -A -l tier=db

# 라벨 목록 전체 표시
kubectl get pods --show-labels

# 특정 라벨을 컬럼으로 표시
kubectl get pods -L tier,env
```

---

---

## Part 5. 스케줄링과 파드 배치 전략

### 5.1 컨트롤 플레인 장애 트러블슈팅: 파드 `Pending`과 `Events <none>` 판독법

#### 1) 'inspect' 명령어에 대한 오해 해소
* **`kubectl inspect`라는 명령어는 쿠버네티스에 존재하지 않습니다.**
* 문제 지문의 `Inspect the environment...`는 명령어가 아니라 **"환경을 점검(조사)하라"는 일반 영어 동사**입니다.
* 쿠버네티스에서 상태를 조사(Inspect)할 때 실제로 사용하는 명령어는 다음과 같습니다:
  * 컴포넌트 실행 여부 확인: `kubectl get pods -n kube-system`
  * 상세 상태 및 이벤트 확인: `kubectl describe <리소스> <이름>`
  * 컨테이너 로그 확인: `kubectl logs <파드명> -n kube-system`
  * 원본 설정 확인: `kubectl get <리소스> <이름> -o yaml`

---

#### 2) 파드 `Pending` 상태 발생 시 이벤트(Events) 유무에 따른 원인 진단

파드가 실행되지 못하고 `Pending` 상태에 머물러 있을 때, `kubectl describe pod <파드명>` 맨 아래 `Events` 섹션을 확인하여 1초 만에 원인을 분류합니다.

| `Events` 출력 형태 | 실제 원인 | 세부 동작 원리 |
| :--- | :--- | :--- |
| **`Events: <none>` (완전 빈칸)** | **`No Scheduler Present` (스케줄러 미동작/부재)** | 스케줄러 프로세스가 꺼져 있어 파드를 심사한 주체 자체가 없음. 탈락 사유를 이벤트에 적어줄 컴포넌트가 없으므로 공백으로 남음. |
| `Warning FailedScheduling` (노드 부족) | `No nodes available` | 스케줄러가 정상 작동하며 노드를 검사했으나, CPU/메모리가 꽉 차서 스케줄러가 직접 `insufficient cpu/memory` 이벤트를 기록함. |
| `Warning FailedScheduling` (Taint 불일치) | `Taints & Tolerations` | 스케줄러가 정상 작동했으나, 노드의 Taint 조건을 파드가 만족하지 못해 스케줄러가 직접 `untolerated taint` 이벤트를 기록함. |

---

#### 3) 컨트롤 플레인 점검 실전 명령어 절차

파드가 `Pending`이고 `Events: <none>`일 때 수행하는 표준 점검 절차:

```bash
# 1. 컨트롤 플레인 핵심 컴포넌트 상태 확인
kubectl get pods -n kube-system

# 정상 클러스터 기준 반드시 떠 있어야 하는 4대 컴포넌트:
# - kube-apiserver-<노드명>
# - etcd-<노드명>
# - kube-controller-manager-<노드명>
# - kube-scheduler-<노드명>  <-- 이 파드가 없거나 CrashLoopBackOff면 스케줄링 전면 중단

# 2. 정적 파드(Static Pod) 매니페스트 디렉터리 확인 (스케줄러가 꺼진 원인 확인)
ls -l /etc/kubernetes/manifests/
# kube-scheduler.yaml 파일이 다른 곳으로 이동되었거나 파일 내부 설정 오류 여부 점검
```

---

### 5.2 수동 스케줄링(Manual Scheduling): 스케줄러 없이 파드 배치하기

스케줄러(`kube-scheduler`)가 고장 났거나 의도적으로 스케줄러를 거치지 않고 특정 노드에 파드를 직접 꽂아야 할 때 사용하는 기법입니다.

#### 1) 수동 스케줄링의 핵심 필드: `spec.nodeName`
* 일반적인 상황: YAML에 노드 이름을 적지 않으면 스케줄러가 노드를 골라 `nodeName` 필드를 사후에 채워 넣습니다.
* 수동 스케줄링: 사람이 YAML을 작성할 때 **`spec.nodeName: <노드명>`**을 처음부터 직접 명시합니다.
* 동작 원리: `spec.nodeName`이 이미 채워져 있는 파드는 스케줄러를 완전히 건너뛰며, 해당 노드의 `kubelet`이 즉시 파드를 감지하여 실행합니다.

---

#### 2) 파드 불변성 제약과 재배포 절차
이미 생성된 파드의 `spec.nodeName`은 실시간 수정(`kubectl edit`)이 불가능합니다. 따라서 **기존 파드를 삭제하고 재생성**해야 합니다.

##### YAML 수정 예시 (`nginx.yaml`)
`spec` 바로 아래에 `nodeName: node01`을 추가합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: node01       # 수동 스케줄링 지정 (containers와 동일한 들여쓰기)
  containers:
  - image: nginx
    name: nginx
```

##### 터미널 실행 명령어
```bash
# 방법 A: replace --force로 한 번에 강제 삭제 및 재생성
kubectl replace --force -f nginx.yaml

# 방법 B: 수동 삭제 후 재생성
kubectl delete pod nginx
kubectl apply -f nginx.yaml
```

---

#### 3) 정상 배치 검증 명령어
```bash
# -o wide 옵션으로 NODE 컬럼 확인
kubectl get pod nginx -o wide

# 기대 출력:
# NAME    READY   STATUS    RESTARTS   AGE   IP           NODE     NOMINATED NODE   READINESS GATES
# nginx   1/1     Running   0          5s    10.244.1.2   node01   <none>           <none>
```

---

#### 4) `nodeName` vs `nodeSelector` 비교 (시험 필수 함정)

| 구분 | `spec.nodeName` (수동 스케줄링) | `spec.nodeSelector` (라벨 기반 스케줄링) |
| :--- | :--- | :--- |
| **작동 원리** | 노드의 실제 호스트 이름(`node01`)을 직접 하드코딩 | 노드에 붙은 라벨(`disk=ssd`)을 기반으로 조건 매칭 |
| **스케줄러 필요 여부** | **불필요 (스케줄러 꺼져 있어도 작동)** | **필수 (스케줄러가 켜져 있어야 라벨을 검사함)** |
| **현재 문제 상황 적용** | 스케줄러가 없으므로 `nodeName`만 유일하게 동작 | 스케줄러가 죽어있으면 영원히 `Pending` 상태로 남음 |
| **YAML 작성 예시** | `spec:`<br>&nbsp;&nbsp;`nodeName: node01` | `spec:`<br>&nbsp;&nbsp;`nodeSelector:`<br>&nbsp;&nbsp;&nbsp;&nbsp;`tier: backend` |

---

### 5.3 Taints(테인트)와 Tolerations(톨러레이션)

쿠버네티스에서 특정 노드에 아무 파드나 마구잡이로 올라가지 못하도록 **"접근을 밀어내고 통제하는 보안/격리 장치"**입니다.

#### 1) 모기약 스프레이와 방독면 비유
* **Taint (오염 / 모기약 스프레이)**:
  * **노드(Node)**에 뿌려둡니다.
  * "이 노드에는 모기약(`spray=mortein`)을 쳐뒀으니, 일반 파드들은 절대 들어오지 마라!"
* **Toleration (내성 / 방독면)**:
  * **파드(Pod)**에 장착합니다.
  * "나는 이 모기약(`spray=mortein`)에 대한 내성이 있어서 약 냄새를 견딜 수 있다."
  * 오직 방독면(Toleration)을 장착한 파드만 Taint가 묻어있는 노드에 들어갈 수 있습니다.
* **주의**: Toleration은 노드로 파드를 끌어당기는 자석이 아니라, **"거부당하지 않고 입장할 수 있는 출입증"**일 뿐입니다.

---

#### 2) 3대 Effect(효과)의 차이
모기약 스프레이를 칠 때 어떤 강도로 쫓아낼 것인가를 결정합니다.

| Effect 명칭 | 행동 방식 | 비유 |
| :--- | :--- | :--- |
| **`NoSchedule`** | 방독면이 없는 신규 파드는 **절대 배치하지 않음** | 이미 들어와서 살고 있는 파드는 쫓아내지 않고 둠 |
| **`PreferNoSchedule`** | 웬만하면 배치하지 않음 (소프트한 제한) | 다른 노드가 꽉 차서 갈 데가 정 없으면 배치 허용 |
| **`NoExecute`** | 신규 파드 거부 + **이미 살고 있던 파드까지 즉시 추방(Evict)** | 지금 당장 전부 밖으로 쫓아냄 |

---

#### 3) 실전 CLI 명령어 공식

##### 1. 테인트 부여 (이번 문제 정답)
문법 공식: `kubectl taint nodes <노드명> <키>=<값>:<이펙트>`
```bash
kubectl taint nodes node01 spray=mortein:NoSchedule
```
* `spray`: 키(Key)
* `mortein`: 값(Value)
* `NoSchedule`: 이펙트(Effect)
* **구분 기호**: 키와 값 사이는 `=`, 값과 이펙트 사이는 콜론(`:`)을 사용합니다.

##### 2. 테인트 확인
```bash
kubectl describe node node01 | grep -i taint
# 출력: Taints: spray=mortein:NoSchedule
```

##### 3. 테인트 삭제 (오타 났을 때 또는 마스터 노드 테인트 해제)
부여했던 명령어 맨 끝에 **빼기표(`-`)**만 붙이면 테인트가 즉시 제거됩니다:
```bash
# 일반 노드 테인트 삭제 예시
kubectl taint nodes node01 spray=mortein:NoSchedule-

# 마스터 노드(controlplane)의 기본 NoSchedule 테인트 해제 예시 (Question 10 정답)
kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-
# 또는 키 전체 삭제: kubectl taint nodes controlplane node-role.kubernetes.io/control-plane-
```
* **마스터 노드 테인트를 푸는 이유**: 노드가 1대뿐인 싱글 노드 클러스터나 테스트 환경에서는 마스터 노드에도 일반 업무용 파드가 올라갈 수 있도록 마스터의 기본 테인트를 해제해야 합니다.

---

#### 4) 파드에 방독면(Toleration)을 씌우는 YAML 작성법

노드에 뿌려진 테인트(`spray=mortein:NoSchedule`)를 뚫고 들어가려면 파드의 `spec` 블록에 `tolerations`를 작성합니다:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mosquito-pod
spec:
  tolerations:
  - key: "spray"
    operator: "Equal"
    value: "mortein"
    effect: "NoSchedule"
  containers:
  - name: nginx
    image: nginx
```

* `operator: "Equal"`: 키와 값이 정확히 일치해야 입장 허용.
* `operator: "Exists"`: 값(value)과 상관없이 해당 키(`spray`)의 테인트가 걸려있기만 하면 무조건 입장 허용 (`value` 필드 생략 가능).
* `operator` 필드를 생략하면 기본값으로 `"Equal"`이 자동 적용됩니다.

##### Toleration의 4대 실전 변형 패턴
| 패턴 유형 | YAML 작성 형태 | 설명 |
| :--- | :--- | :--- |
| **1. 표준 완전 일치** | `key: "spray"`<br>`operator: "Equal"`<br>`value: "mortein"`<br>`effect: "NoSchedule"` | 키, 값, 이펙트가 노드의 테인트와 100% 일치할 때만 허용 |
| **2. 값 무시 (키 일치)** | `key: "spray"`<br>`operator: "Exists"`<br>`effect: "NoSchedule"` | 값이 무엇이든 `spray` 키의 NoSchedule 테인트는 무조건 통과 |
| **3. 이펙트 무시** | `key: "spray"`<br>`operator: "Exists"` | `effect`를 생략하면 NoSchedule, NoExecute 등 모든 효과를 통과 |
| **4. 전체 만능 통과 (Master)**| `operator: "Exists"` | `key`, `value`, `effect` 전부 생략. **클러스터 내 모든 테인트를 무시**하고 어디든 들어갈 수 있는 마스터키 (DaemonSet 필수 컴포넌트에서 사용) |
| **5. 추방 지연 타이머** | `effect: "NoExecute"`<br>`tolerationSeconds: 300` | 노드가 고장(`NotReady`)나도 즉시 쫓겨나지 않고 300초(5분) 동안 버티다가 나감 |

---

#### 5) 템플릿의 `resources: {}` 필드 삭제 기준 및 실제 문법

##### (1) 삭제 기준 (시험 실전 팁)
* **결론**: **삭제하지 않고 그대로 둬도 100% 정상 작동하며 에러가 나지 않습니다.**
* **이유**: `resources: {}`는 "빈 딕셔너리(설정값 없음)"를 의미하므로 쿠버네티스가 무시합니다.
* **실전 원칙**:
  * 공부할 때는 깔끔한 YAML 구조를 위해 지우는 것을 권장하지만, **시간이 촉박한 실기 시험(CKA)에서는 굳이 지우느라 시간을 낭비할 필요 없이 그대로 두고 요구 조건(`tolerations`)만 추가**하는 것이 훨씬 효율적입니다.

##### (2) `resources`에 실제 값을 넣어야 할 때의 문법
문제에서 CPU나 메모리 제한을 요구할 때는 빈 괄호(`{}`)를 지우고 다음과 같이 작성합니다:

```yaml
spec:
  containers:
  - name: my-app
    image: nginx
    resources:
      requests:          # 최소 보장 요구량 (스케줄링 기준)
        memory: "64Mi"   # 메가바이트 (MiB)
        cpu: "250m"      # 밀리코어 (0.25 코어)
      limits:            # 최대 사용 상한선 (초과 시 OOMKill/스로틀링)
        memory: "128Mi"
        cpu: "500m"      # 0.5 코어
```

* **단위 기준**:
  * `cpu`: `1000m` = 1 CPU 코어. 따라서 `250m`는 0.25 코어(25%).
  * `memory`: `Mi` (Mebibyte, $2^{20}$ 바이트), `Gi` (Gibibyte, $2^{30}$ 바이트) 단위를 표준으로 사용.

---

### 5.4 Node Affinity(노드 어피니티)

`Node Affinity`는 **`nodeSelector`의 상위 호환(고급 자석)** 기능입니다. 파드를 특정 라벨이 붙은 노드로 끌어당겨 배치할 때 사용합니다.

#### 1) `nodeSelector` vs `Node Affinity` 차이
* **`nodeSelector`**: 단순 일치(`color: blue`)만 가능.
* **`Node Affinity`**: `In`(목록 중 하나), `NotIn`(제외), `Exists`(키 존재 여부) 같은 조건식과 **필수(Hard) / 선호(Soft)** 강도를 조절할 수 있음.

---

#### 2) 긴 옵션 이름 해부하기 (외우지 않고 읽는 법)

| 옵션명 | 앞부분 (배치 시점) | 뒷부분 (실행 중) | 의미 |
| :--- | :--- | :--- | :--- |
| **`requiredDuringSchedulingIgnoredDuringExecution`** | `requiredDuringScheduling`<br>(배치할 때 **필수**) | `IgnoredDuringExecution`<br>(실행 중 라벨 변경은 **무시**) | **Hard 규칙**: 조건에 맞는 노드가 없으면 배치하지 않고 `Pending` 대기. 일단 뜬 파드는 나중에 노드 라벨이 지워져도 쫓아내지 않음. |
| **`preferredDuringSchedulingIgnoredDuringExecution`** | `preferredDuringScheduling`<br>(배치할 때 **선호**) | `IgnoredDuringExecution`<br>(실행 중 라벨 변경은 **무시**) | **Soft 규칙**: 조건에 맞는 노드로 최대한 보내보되, 없으면 다른 노드라도 배치함. |

---

#### 3) 실전 Deployment YAML 작성 위치 및 구조

`affinity`는 파드의 배치 규칙이므로, Deployment에서는 **`spec.template.spec`** 아래(`containers:`와 동일한 세로 라인)에 작성합니다:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: blue
  template:
    metadata:
      labels:
        app: blue
    spec:
      affinity:                                             # containers와 같은 들여쓰기
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: color
                operator: In
                values:
                - blue
      containers:
      - image: nginx
        name: nginx
```

* **노드 라벨 부여 CLI 치트키**: `kubectl label nodes node01 color=blue`
* **시험장 팁**: 6단계 들여쓰기를 외우지 말고, 공식 문서에서 `Node Affinity`를 검색해 `affinity:` 블록을 복사해서 붙여넣은 뒤 `key`, `operator`, `values`만 수정합니다.

---

#### 4) Taint/Toleration vs Node Affinity 결정적 차이 (VIP 룸 비유)

두 기능은 **힘의 방향이 정반대**입니다. 비싼 GPU가 달린 **VIP 전용 방(노드)**을 예로 들면 완벽히 구분됩니다.

* **상황**: 일반 방 2개, VIP 방 1개가 있고, 일반 손님(일반 파드)과 VIP 손님(AI 파드)이 존재함.

1. **Node Affinity(자석)만 썼을 때**:
   * VIP 손님에게 자석을 달아 VIP 방으로 **끌어당김**.
   * **한계**: 일반 손님이 VIP 방에 마구잡이로 들어오는 것은 막지 못함.
2. **Taint & Toleration(출입금지 + 출입증)만 썼을 때**:
   * VIP 방에 Taint를 걸어 일반 손님을 **밀어내고**, VIP 손님에게 Toleration(출입증)을 줌.
   * **한계**: VIP 손님이 VIP 방에 들어갈 자격은 얻었지만, 굳이 VIP 방에 안 가고 일반 방으로 가버리는 것은 막지 못함.
3. **실무 정석 (둘 다 조합)**:
   * **Taint/Toleration**으로 일반 파드의 VIP 방 출입을 막고 + **Node Affinity**로 VIP 파드를 VIP 방으로 끌어당기면, **오직 VIP 파드만 VIP 방을 단독 사용**하게 됨.

| 구분 | 힘의 방향 | 역할 | 설정 위치 | 한계점 |
| :--- | :---: | :--- | :--- | :--- |
| **Taint & Toleration** | **밀어내기 (방어)** | 자격 없는 파드가 노드에 **못 오게 막음** | 노드(Taint) + 파드(Toleration) | 자격 있는 파드가 다른 노드로 가는 건 못 막음 |
| **Node Affinity** | **끌어당기기 (유도)** | 파드가 특정 노드로 **꼭 가게 만듦** | 노드(Label) + 파드(Affinity) | 다른 일반 파드가 그 노드에 오는 건 못 막음 |

---

#### 5) 실전 기출 비교: `operator: In` vs `operator: Exists` (마스터 노드 배치)

마스터 노드(`controlplane`)에는 기본적으로 **`node-role.kubernetes.io/control-plane=""`** 처럼 **값(Value)이 비어있는 라벨**이 붙어 있습니다. 값이 없는 라벨을 대상으로 Node Affinity를 걸 때는 `In` 대신 **`operator: Exists`**를 사용하며 **`values:` 줄을 생략**해야 합니다.

* **요구사항 (Question 8)**:
  * Deployment 이름: `red`, 이미지: `nginx`, 복제본: `2`
  * `controlplane` 노드에만 배치 (`requiredDuringSchedulingIgnoredDuringExecution`)
  * 라벨 키: `node-role.kubernetes.io/control-plane`, 연산자: `Exists`

##### 생성 절차 및 완성 YAML (`red.yaml`)
```bash
# 1. 기본 템플릿 추출
kubectl create deployment red --image=nginx --replicas=2 --dry-run=client -o yaml > red.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: red
spec:
  replicas: 2
  selector:
    matchLabels:
      app: red
  template:
    metadata:
      labels:
        app: red
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: Exists     # Exists 사용 시 values 필드를 절대 적지 않음
      containers:
      - image: nginx
        name: nginx
```

```bash
# 2. 배포 및 배치 확인
kubectl apply -f red.yaml
kubectl get pods -l app=red -o wide
# 두 파드 모두 NODE가 controlplane으로 표시되면 성공
```

---

### 5.5 DaemonSet(데몬셋)

#### 1) 개념과 현실 비유: 건물 각 방마다 달리는 '화재 경보기'
* **Deployment / ReplicaSet**:
  * "클러스터 전체에 웹서버 파드 3개 띄워줘." (어느 노드에 몰리든 상관없이 총 개수 3개만 맞춤)
* **DaemonSet**:
  * **"클러스터에 있는 모든 노드(서버)마다 무조건 파드를 딱 1개씩만 띄워줘."**
  * **비유**: 아파트의 **모든 방(노드)마다 1개씩 필수로 설치하는 화재 경보기/CCTV**.
    * 새 노드(방)가 추가되면 사람이 명령하지 않아도 DaemonSet이 감지하여 새 노드에 자동으로 파드 1개를 생성합니다.
    * 노드가 클러스터에서 제거되면 해당 노드의 파드도 자동으로 사라집니다.

---

#### 2) 실무 용도 (모든 서버에 꼭 1개씩 필요한 에이전트)
| 용도 | 대표 도구 | 왜 DaemonSet이어야 하는가? |
| :--- | :--- | :--- |
| **네트워크 (CNI)** | `kube-proxy`, `flannel`, `calico`, `cilium` | 모든 서버마다 가상 네트워크 랜선을 깔아야 파드 통신이 가능하므로 |
| **로그 수집** | `fluentd`, `promtail` | 각 서버 로컬 디스크(`/var/log`)에 쌓인 로그 파일을 직접 긁어모아야 하므로 |
| **노드 모니터링** | `node-exporter` | 각 서버 하드웨어의 CPU, 메모리, 디스크 온도 지표를 수집해야 하므로 |

---

#### 3) Deployment vs DaemonSet 구조 비교

| 비교 항목 | Deployment | DaemonSet |
| :--- | :--- | :--- |
| `apiVersion` | `apps/v1` | `apps/v1` |
| `replicas` 필드 | **필수** (원하는 복제본 수 지정) | **존재하지 않음** (노드 수 = 파드 수) |
| `strategy` 필드 | `RollingUpdate` / `Recreate` | `updateStrategy` 필드 사용 (작성 시 `strategy` 제거) |
| 마스터 노드 실행 | Taint가 있으면 실행 안 됨 | 기본적으로 Taint 있으면 안 됨 (마스터에도 띄우려면 `tolerations` 필요) |

---

#### 4) YAML 생성 실전 치트키 (5초 완성법)

`kubectl create daemonset`이라는 명령어는 쿠버네티스에 존재하지 않습니다. 대신 Deployment 템플릿을 뽑아서 3줄만 고치면 됩니다.

```bash
# 1. Deployment 템플릿 추출
kubectl create deployment my-ds --image=nginx --dry-run=client -o yaml > ds.yaml
```

`vi ds.yaml`로 열어서 **딱 3곳만 수정/삭제**합니다:
```yaml
apiVersion: apps/v1
kind: DaemonSet            # [수정 1] Deployment -> DaemonSet 으로 변경
metadata:
  name: my-ds
  namespace: kube-system   # (문제에서 특정 네임스페이스 요구 시 추가)
spec:
  # replicas: 1            # [삭제 2] replicas 줄 삭제 (에러 방지 필수)
  selector:
    matchLabels:
      app: my-ds
  # strategy: {}           # [삭제 3] strategy 줄 삭제 (에러 방지 필수)
  template:
    metadata:
      labels:
        app: my-ds
    spec:
      containers:
      - image: nginx
        name: nginx
```

```bash
# 2. 배포 및 전체 노드 배치 확인
kubectl apply -f ds.yaml
kubectl get daemonset      # (단축어: kubectl get ds)
kubectl get pods -o wide   # 각 노드마다 1개씩 떴는지 NODE 컬럼 확인
```

---

#### 5) 클러스터 기본 컴포넌트별 컨트롤러 구분 (`kube-system` / `kube-flannel`)

`kubectl get ds -A`를 실행하면 클러스터 내부에서 어떤 컴포넌트가 DaemonSet으로 관리되는지 확인할 수 있습니다.

| 컴포넌트 | 관리 주체 (종류) | 이유 |
| :--- | :--- | :--- |
| **`kube-flannel-ds`**, **`kube-proxy`** | **DaemonSet** | 모든 노드(마스터+워커)마다 1개씩 떠서 네트워크와 IP 라우팅을 담당해야 하므로 |
| **`coredns`** | **Deployment** | 모든 노드에 있을 필요 없이 클러스터 전체에 2개(replicas) 정도만 분산되어 DNS 질의를 처리하면 되므로 |
| **`etcd`**, **`kube-apiserver`**, **`kube-scheduler`**, **`kube-controller-manager`** | **Static Pod** (정적 파드) | 마스터 노드(`/etc/kubernetes/manifests/`)에만 1개씩 고정으로 뜨는 컨트롤 플레인 엔진이므로 |

#### 6) DaemonSet 실전 생성 시 주의점
* `metadata.name`과 `spec.selector.matchLabels`는 달라도 상관없으나, **`spec.selector.matchLabels`와 `spec.template.metadata.labels`는 반드시 100% 일치**해야 함.
* 공식 문서에서 DaemonSet 예제를 복사할 때는 `tolerations`, `volumeMounts` 등의 부가 설정을 억지로 지우지 말고, 문제에서 요구하는 `name`, `namespace`, `image` 등 필수 항목만 수정해서 바로 배포하는 것이 안전함.

---

### 5.6 Static Pod(정적 파드)

#### 1) 오해 주의: "Static IP"가 아님!
* Static Pod는 IP를 고정하는 파드가 **아닙니다**.
* **Static(정적)의 의미**: API 서버나 스케줄러의 도움을 받지 않고, **특정 노드의 `kubelet`이 로컬 폴더에 고정된 YAML 파일을 직접 읽어서 혼자 실행·관리하는 파드**라는 뜻입니다.

#### 2) 왜 존재하는가? (닭과 달걀 문제 해결)
* 클러스터가 처음 부팅될 때는 `kube-apiserver`, `etcd`, `kube-scheduler`가 아직 안 떠 있습니다.
* API 서버가 없는데 어떻게 API 서버를 파드로 띄울 수 있을까요?
* 그래서 노드의 리눅스 서비스인 **`kubelet`**이 지정된 로컬 디렉터리(기본값: **`/etc/kubernetes/manifests/`**)를 감시하다가, 그 안에 있는 YAML 파일들을 API 서버 없이 직접 컨테이너로 띄워버립니다.

#### 3) Static Pod를 1초 만에 구별하는 3가지 방법
`kubectl get static pods` 같은 명령어는 존재하지 않으며, 일반 `kubectl get pods -A` 안에서 다음 3가지 단서로 찾습니다:

1. **이름 끝자리 패턴 (`-<노드명>`)**:
   * `kubelet`이 정적 파드를 띄울 때는 파드 이름 뒤에 자동으로 **`-<자기노드이름>`**을 붙여서 API 서버에 보고(Mirror Pod)합니다.
   * 예: `etcd-controlplane`, `kube-apiserver-controlplane`, `kube-controller-manager-controlplane`, `kube-scheduler-controlplane`
2. **`describe`의 `Controlled By` 확인**:
   * `kubectl describe pod <파드명> -n kube-system` 실행 시 `Controlled By: Node/controlplane`처럼 ReplicaSet이나 DaemonSet이 아닌 **Node**가 직접 관리하는 것으로 표시됩니다.
3. **실제 매니페스트 폴더 확인**:
   * 노드 터미널에서 `ls /etc/kubernetes/manifests/`를 실행하면 해당 노드에 띄워진 정적 파드 YAML 파일 목록이 그대로 보입니다.

#### 4) Static Pod 생성 및 삭제 규칙 (주의사항)
* **생성 (`apply` 불필요)**: `/etc/kubernetes/manifests/` 폴더 안에 YAML 파일을 저장하기만 하면 `kubelet`이 감시하다가 즉시 실행합니다.
  ```bash
  kubectl run static-busybox --image=busybox --dry-run=client -o yaml --command -- sleep 1000 > /etc/kubernetes/manifests/static-busybox.yaml
  ```
* **삭제 (`delete`로 안 지워짐)**: `kubectl delete pod`로 삭제해도 폴더에 파일이 남아있는 한 `kubelet`이 즉시 다시 살려냅니다. **폴더 내 원본 파일을 삭제(`rm`)**해야 파드도 함께 종료됩니다.
  ```bash
  rm /etc/kubernetes/manifests/static-busybox.yaml
  ```
* **수정 (`kubectl edit` 금지 & 30초 대기)**:
  * Static Pod는 `kubectl edit pod`으로 수정할 수 없으며, 반드시 `/etc/kubernetes/manifests/` 안의 원본 YAML 파일을 직접 편집해야 합니다.
  * `busybox`의 `sleep` 프로세스처럼 종료 신호(`SIGTERM`)를 무시하는 컨테이너는 강제 종료 유예 시간(30초)이 끝날 때까지 교체가 지연되므로, 수정 후 **`kubectl get pods -w`**로 새 파드가 뜰 때까지 30~40초간 기다린 뒤 확인해야 합니다.
* **백업 파일 보관 절대 금지 (`manifests/` 폴더 내 `.bak` 생성 금지)**:
  * `kubelet`은 `/etc/kubernetes/manifests/` 폴더 안의 확장자를 가리지 않고 **모든 파일을 파드로 읽어 들입니다**.
  * 이 폴더 안에 `static-busybox.yaml.bak` 같은 백업 파일을 두면 이전 이미지의 파드가 계속 실행되거나 충돌이 발생합니다. 백업 파일은 반드시 **`/root/` 등 외부 폴더**에 보관해야 합니다.

#### 5) 커스텀 Static Pod 경로 역추적 4단계 (다른 노드에 숨겨진 경우)
노드의 정적 파드 감시 폴더가 기본 경로(`/etc/kubernetes/manifests`)가 아닌 다른 폴더로 변경되어 있을 때 추적하는 표준 절차입니다.

```bash
# 1단계: 파드가 실행 중인 노드 이름 확인 (예: node01)
kubectl get pods -A -o wide | grep static-greenbox

# 2단계: 해당 노드로 SSH 원격 접속
ssh node01

# 3단계: 실행 중인 kubelet 프로세스의 설정 파일(--config=) 위치 확인
ps -ef | grep /usr/bin/kubelet
# 출력 중 "--config=/var/lib/kubelet/config.yaml" 경로 확인

# 4단계: 설정 파일 안에서 실제 staticPodPath 경로 검색 및 파일 삭제
grep -i staticpod /var/lib/kubelet/config.yaml
# 출력 예: staticPodPath: /etc/just-to-mess-with-you

rm -rf /etc/just-to-mess-with-you/greenbox.yaml
exit   # controlplane으로 복귀
```

* **역할 구분**:
  * `/var/lib/kubelet/config.yaml`: `kubelet` 프로그램의 **환경설정 파일 (매뉴얼)**
  * `/etc/kubernetes/manifests/` (또는 `staticPodPath` 경로): 실제 파드 YAML을 두는 **감시 폴더**

#### 6) 표준 클러스터(`kubeadm`) vs 경량 클러스터(`k3s`) 데몬 구조 차이
| 구분 | 표준 쿠버네티스 (`kubeadm`) | 경량 쿠버네티스 (`k3s`) |
| :--- | :--- | :--- |
| **서비스 구조** | `kubelet`이 독립 리눅스 서비스로 실행되며, 컨트롤 플레인 컴포넌트가 Static Pod로 분리됨 | `kubelet`, `apiserver`, `scheduler`, `etcd`가 단일 통합 바이너리(`k3s`) 안에서 실행됨 |
| **상태 확인 명령어** | `systemctl status kubelet` | `systemctl status k3s` |
| **Static Pod 사용** | 기본 컨트롤 플레인 구성에 사용됨 | 사용하지 않음 (단일 바이너리 내부 실행) |

---

### 5.7 PriorityClass(우선순위 클래스)

노드 자원이 부족할 때 어떤 파드를 먼저 띄우고 어떤 파드를 밀어낼지 결정하는 **"파드별 중요도 점수표"**입니다. (네임스페이스가 없는 클러스터 전역 리소스, 단축어: `pc`)

#### 1) 핵심 동작 원리 2가지
* **스케줄링 우선 배정**: `Pending` 상태로 대기 중인 파드 중 점수가 높은 파드를 먼저 노드에 배치합니다.
* **선점(Preemption)**: 노드가 꽉 찬 상태에서 높은 점수의 파드가 들어와야 할 때, 이미 실행 중인 점수 낮은 파드를 강제 종료(`Evict`)시키고 자리를 차지합니다.
* 일반 파드의 기본 점수는 `0`점이며, 숫자가 클수록 우선순위가 높습니다.

---

#### 2) 쿠버네티스 기본 내장 PriorityClass
클러스터 핵심 시스템 파드가 밀려나지 않도록 기본으로 2개가 생성되어 있습니다:
* **`system-node-critical`** (`2000001000`점): `kube-proxy`, `flannel` 등 노드 생존에 필수적인 파드용
* **`system-cluster-critical`** (`2000000000`점): `coredns` 등 클러스터 전체 필수 파드용

---

#### 3) 주요 옵션 기준 (`preemptionPolicy` & `globalDefault`)

| 옵션명 | 선택 값 | 의미 및 동작 |
| :--- | :--- | :--- |
| **`preemptionPolicy`** | `PreemptLowerPriority` (기본값) | 나보다 점수가 낮은 파드를 내쫓고(`Evict`) 자리를 차지함 |
| | `Never` | 대기열에서는 1순위로 기다리지만, 남의 자리를 빼앗지는 않고 빈자리가 날 때까지 대기함 |
| **`globalDefault`** | `false` (기본값) | YAML에 `priorityClassName`을 직접 지정한 파드에만 적용 |
| | `true` | `priorityClassName`을 생략한 모든 일반 파드에 자동 적용 (클러스터당 1개만 허용) |

---

#### 4) 실전 YAML 작성법 및 파드 연결

##### PriorityClass 생성 YAML (`high-priority.yaml`)
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "중요 서비스용 우선순위 클래스"
```

##### 파드(Pod)에 PriorityClass 적용하기
파드의 `spec` 바로 아래에 `priorityClassName`을 추가합니다:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high-prio-pod
spec:
  priorityClassName: high-priority    # 생성한 PriorityClass 이름 지정
  containers:
  - name: nginx
    image: nginx
```

##### 조회 및 검증 명령어
```bash
# PriorityClass 목록 조회
kubectl get priorityclasses
# 또는
kubectl get pc

# 파드별 적용된 PriorityClass 이름 한눈에 확인
kubectl get pods -o custom-columns="NAME:.metadata.name,PRIORITY:.spec.priorityClassName"
```

---

#### 5) 실전 트러블슈팅: `FailedScheduling` & `priority: 0` 충돌 함정

##### (1) `No preemption victims found` 이벤트 판독
`kubectl describe pod` 실행 시 아래와 같은 이벤트가 뜨는 경우:
```text
Warning  FailedScheduling  ...  0/1 nodes are available: 1 Insufficient memory. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```
* `Insufficient memory`: 노드에 남은 메모리가 부족함 (1차 원인).
* `No preemption victims found`: 메모리를 확보하기 위해 기존 파드를 내쫓으려(Preempt) 했으나, 현재 파드보다 점수가 낮은 희생양 파드가 하나도 없다는 뜻. (예: 내 파드 점수가 `0`점이고 기존 파드는 `low-priority`인 상태)

##### (2) 기존 파드를 추출해 PriorityClass를 변경할 때의 치명적 함정
이미 떠 있는 파드의 `priorityClassName`은 실시간 수정(`kubectl edit`)이 불가능하므로 YAML을 추출해서 재생성해야 합니다.
* **주의 1 (단일 파드 지정)**: `kubectl get pods -o yaml`처럼 파드 이름을 빼고 추출하면 `items:`로 시작하는 목록 파일이 됩니다. 반드시 `kubectl get pod <파드명> -o yaml > pod.yaml`로 단일 파드를 지정해 추출합니다.
* **주의 2 (`priority: 0` 삭제 필수)**: 추출한 파일의 `spec:` 아래에는 기존 기본값인 **`priority: 0`**이 자동으로 박혀 있습니다. `priorityClassName`은 원래 파드에 없던 항목이므로 **직접 타이핑해서 추가**해야 하며, 이때 **`priority: 0` 줄을 지우지 않으면** API 서버가 "클래스 점수(100000)와 `priority: 0`이 모순된다"며 생성을 거부합니다.
* **수정 전/후 비교 (`spec:` 내부)**:
  ```yaml
  # 수정 전
    preemptionPolicy: PreemptLowerPriority
    priority: 0
    restartPolicy: Always

  # 수정 후 (priority: 0 삭제 후 priorityClassName 직접 추가)
    preemptionPolicy: PreemptLowerPriority
    priorityClassName: high-priority
    restartPolicy: Always
  ```
* **강제 교체 실행**:
  ```bash
  kubectl replace --force -f critical-app.yaml
  kubectl get pods
  ```

---

### 5.8 Multiple Schedulers (다중 스케줄러 & 커스텀 스케줄러)

기본 스케줄러(`default-scheduler`) 외에, 특정 목적(배치 집중 배치, GPU 전용 규칙 등)에 맞춘 두 번째 스케줄러를 함께 운영하고 파드별로 원하는 스케줄러를 선택하는 방법입니다.

#### 1) 같은 `kube-scheduler` 이미지를 쓰면서도 2개를 띄우는 이유
* **엔진(도커 이미지)은 같아도 설정(`ConfigMap`)을 다르게 줄 수 있음**:
  * 기본 스케줄러(`default-scheduler`): 파드를 여러 노드에 골고루 분산 배치 (고가용성)
  * 커스텀 스케줄러(`my-scheduler`): `ConfigMap` 안의 스케줄링 정책을 수정해 빈 노드 하나에 꽉 몰아서 배치하거나(비용 절감), 커스텀 플러그인 가중치를 적용
* **이미지 버전 일치 필수**: 클러스터 API 서버 버전(예: `v1.37.0`)과 맞지 않는 구버전 `kube-scheduler` 이미지를 사용하면 호환성 오류로 실행이 실패합니다.

---

#### 2) `ConfigMap` 안의 파이프(`|`)와 `kind:` 2개 구조 이해
```yaml
apiVersion: v1
kind: ConfigMap                   # [1] 쿠버네티스에 실제로 생성되는 '설정 보관함'
metadata:
  name: my-scheduler-config
  namespace: kube-system
data:
  my-scheduler-config.yaml: |     # [2] 파이프('|'): 아래 내용은 단순 텍스트 파일 덩어리
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler
```
* 바깥쪽 `kind: ConfigMap`이 실제 쿠버네티스 리소스이며, `|` 아래에 적힌 내용은 스케줄러 파드에 볼륨으로 마운트하여 읽어들일 일반 설정 텍스트입니다.

---

#### 3) 커스텀 스케줄러가 작동하기 위한 3요소
1. **권한 (RBAC)**: `ServiceAccount` 및 `ClusterRoleBinding` (`kube-scheduler` 권한 연결)
2. **설정 (ConfigMap)**: `schedulerName: my-scheduler`가 명시된 설정 상자
3. **실행 파드 (Pod/Deployment)**: 공식 `kube-scheduler` 이미지를 실행하며 2번 `ConfigMap`을 볼륨으로 마운트

---

#### 4) 파드에서 커스텀 스케줄러 지정하기 (`schedulerName`)
파드의 `spec:` 바로 아래에 **`schedulerName`** 필드를 추가합니다 (`containers:`와 같은 세로 라인):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  schedulerName: my-scheduler     # 기본값(default-scheduler) 대신 커스텀 스케줄러 지정
  containers:
  - image: nginx
    name: nginx
```

* 필드명이 기억나지 않을 때 확인 치트키:
  ```bash
  kubectl explain pod.spec | grep -i scheduler
  ```
* 어떤 스케줄러가 배치했는지 사후 검증:
  ```bash
  kubectl describe pod nginx
  # 또는 한 줄만 필터링: kubectl describe pod nginx | grep -i sche

  # 기대 출력:
  # Normal  Scheduled  2m12s  my-scheduler  Successfully assigned default/nginx to controlplane
  ```
  * **`From: my-scheduler`**: `default-scheduler`가 아닌 커스텀 스케줄러가 직접 배정함
  * **`default/nginx`**: `default` **네임스페이스**의 `nginx` 파드 (`default`는 노드가 아님)
  * **`to controlplane`**: 실제로 배치된 **노드** 이름
  * YAML 설정 자체 확인: `kubectl get pod nginx -o yaml | grep -i schedulerName`

---

---

### 7.5 Admission Controller & `ImagePolicyWebhook`

#### 1) Admission Controller란? (공항 출입국 보안 검색대)
`kubectl apply` 요청이 들어오면 API 서버가 인증(누구인가)과 권한 검사(RBAC)를 마친 뒤, **실제 데이터베이스(`etcd`)에 저장하기 직전에 마지막으로 통과하는 보안 검색대**입니다.
* 요청 내용을 자동으로 수정(**Mutating**, 예: 기본값 채워주기)하거나, 보안 정책에 어긋나면 입구에서 거부(**Validating**)합니다.

---

#### 2) `ImagePolicyWebhook`과 `defaultAllow` 동작 원리
파드가 생성되기 직전, 컨테이너 이미지가 안전한지 외부 보안 스캐너 서버(Webhook)에 질의하여 허가(Allow)될 때만 생성을 통과시키는 플러그인입니다.

| 설정 (`imagepolicy-conf.yaml`) | 동작 방식 | 설명 |
| :--- | :--- | :--- |
| **`defaultAllow: true`** | **fail-open** (장애 시 허용) | 외부 웹훅 서버가 죽거나 응답하지 못할 때, 모든 파드 생성을 **일단 허용**함 (보안 취약) |
| **`defaultAllow: false`** | **fail-closed** (장애 시 차단) | 외부 웹훅 서버가 응답하지 못할 때, 모든 파드 생성을 **무조건 거부**함 (보안 표준) |

---

#### 3) 설정 파일 3총사 구조 (`/etc/kubernetes/imgvalidation/`)
1. **`admission-configuration.yaml`**: API 서버가 읽는 최상위 Admission 설정 (`imagepolicy-conf.yaml` 경로 연결).
2. **`imagepolicy-conf.yaml`**: `ImagePolicyWebhook` 세부 설정 (`kubeconf.yaml` 연결 및 `defaultAllow: false` 설정).
3. **`kubeconf.yaml`**: 외부 웹훅 서버 엔드포인트 주소 및 인증서 연결 (`server: https://image-checker-webhook.default.svc:1323/image_policy`).

---

#### 4) `kube-apiserver`에 플러그인 활성화 및 폴더 마운트 절차

`kube-apiserver`는 Static Pod이므로 `/etc/kubernetes/manifests/kube-apiserver.yaml`을 직접 편집합니다. (백업은 반드시 `/root/` 등 외부 폴더에 저장)

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

##### (1) `spec.containers[0].command`에 플래그 2개 설정
```yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml
```

##### (2) `volumeMounts` 및 `volumes` 마운트 추가
`kube-apiserver` 컨테이너 내부에서 호스트의 `/etc/kubernetes/imgvalidation` 폴더를 읽을 수 있도록 볼륨을 연결합니다:
```yaml
# containers[0].volumeMounts 아래 추가
    - mountPath: /etc/kubernetes/imgvalidation
      name: imgvalidation
      readOnly: true

# spec.volumes 아래 추가
  - hostPath:
      path: /etc/kubernetes/imgvalidation
      type: DirectoryOrCreate
    name: imgvalidation
```

##### (3) 재시작 확인 (20~40초 대기)
```bash
kubectl get nodes
```
API 서버가 정상 응답하면 설정 반영이 완료된 것입니다.

---
