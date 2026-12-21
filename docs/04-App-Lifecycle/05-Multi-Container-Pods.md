# Multi-Container Pods

## 1. Multi-Container Pod란 무엇인가?
* 하나의 Pod 안에 **서로 밀접하게 협력해야 하는 2개 이상의 컨테이너**를 함께 배치하는 구조입니다.
* 일반적으로 하나의 Pod에는 하나의 메인 애플리케이션 컨테이너를 두는 것이 원칙이지만, 메인 앱을 보조하거나 데이터를 변환·중계하는 컨테이너가 반드시 같은 생명주기로 함께 움직여야 할 때 Multi-Container Pod로 구성합니다.

### 같은 Pod 내 컨테이너들이 공유하는 자원
1. **네트워크**: 모든 컨테이너가 동일한 Pod IP와 포트 공간을 공유하므로, 컨테이너끼리 `localhost:<포트>`로 직접 통신할 수 있습니다.
2. **스토리지**: Pod 수준에 정의된 `volumes`를 각 컨테이너가 함께 마운트하여 동일한 파일에 접근할 수 있습니다.
3. **생명주기**: 같은 노드에 함께 스케줄링되며, Pod가 생성·종료될 때 함께 관리됩니다.

---

## 2. Multi-Container Pod 3가지 패턴

| 패턴 | 역할 | 예시 |
| :--- | :--- | :--- |
| **Sidecar** | 메인 컨테이너의 기능을 확장하거나 보조합니다. | 메인 앱이 생성한 로그 파일을 수집해 외부로 전송하는 `Filebeat`, `Fluentd` |
| **Adapter** | 메인 컨테이너의 출력 형식이나 메트릭을 외부 시스템 규격에 맞게 변환합니다. | 앱의 비정형 로그나 상태를 `Prometheus` 메트릭 포맷으로 변환하는 컨테이너 |
| **Ambassador** | 메인 컨테이너가 외부 서비스에 접속할 때 프록시 역할을 대신 수행합니다. | 앱이 `localhost`로 요청을 보내면 실제 DB나 외부 클러스터로 라우팅해 주는 프록시 |

---

## 3. 볼륨 공유 원리 (`volumes`와 `volumeMounts`)
서로 다른 컨테이너가 같은 파일을 읽고 쓰려면 **Pod의 `volumes`에 저장소를 선언**하고, **각 컨테이너의 `volumeMounts`에 연결**해야 합니다.

### 볼륨 연결 구조
```text
[컨테이너 A: app]                         [컨테이너 B: sidecar]
  mountPath: /log                           mountPath: /var/log/event-simulator
  name: log-volume                          name: log-volume
         │                                         │
         └──────────────▶ [volumes] ◀──────────────┘
                          name: log-volume
                          hostPath: /var/log/webapp
```

* **`volumes`**: Pod가 사용할 실제 저장 공간을 정의하고 고유한 이름(`log-volume`)을 부여합니다.
* **`volumeMounts`**: 각 컨테이너가 해당 볼륨을 자신의 파일 시스템 어느 경로(`mountPath`)에 연결할지 지정합니다.
* 두 컨테이너의 `mountPath`가 서로 달라도 동일한 `name`을 참조하면 같은 디렉터리를 공유합니다.

### 자주 쓰는 공유 볼륨 타입 비교
| 볼륨 타입 | 특징 | 용도 |
| :--- | :--- | :--- |
| **`emptyDir`** | Pod가 생성될 때 빈 디렉터리로 만들어지고, Pod가 삭제되면 데이터도 함께 사라집니다. | 노드 디스크 경로를 신경 쓰지 않고 컨테이너끼리 임시 파일을 공유할 때 사용합니다. |
| **`hostPath`** | 실제 노드 호스트의 특정 디렉터리를 Pod에 직접 마운트합니다. | 노드 디스크의 특정 경로에 로그를 남기거나 노드 파일을 직접 읽어야 할 때 사용합니다. |

---

## 4. 네이티브 Sidecar 구성 (`initContainers` + `restartPolicy: Always`)
쿠버네티스에서는 `initContainers` 아래에 `restartPolicy: Always`를 지정해 네이티브 Sidecar를 구성할 수 있습니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  namespace: elastic-stack
spec:
  initContainers:
  - name: sidecar
    image: kodekloud/filebeat-configured
    restartPolicy: Always                  # 일반 Init Container와 달리 백그라운드에서 계속 실행
    volumeMounts:
    - mountPath: /var/log/event-simulator  # sidecar가 로그를 읽는 경로
      name: log-volume
  containers:
  - name: app
    image: kodekloud/event-simulator
    volumeMounts:
    - mountPath: /log                      # app이 로그를 기록하는 경로
      name: log-volume
  volumes:
  - name: log-volume
    hostPath:
      path: /var/log/webapp
      type: DirectoryOrCreate
```

### 일반 `containers`에 넣는 방식과의 차이
* 일반 `initContainers`는 작업이 끝나야 다음 컨테이너가 시작되지만, `restartPolicy: Always`를 붙이면 **메인 컨테이너(`app`)보다 먼저 시작된 뒤 종료되지 않고 백그라운드에서 계속 실행**됩니다.
* 메인 컨테이너가 로그를 남기기 시작하는 시점에 로그 수집기가 이미 준비되어 있도록 순서를 보장하며, Pod가 종료될 때도 사이드카가 자연스럽게 함께 정리됩니다.

---

## 5. EFK 로그 수집 파이프라인 흐름
```text
[app 컨테이너] ──(파일 기록)──▶ [공유 볼륨] ──(파일 감시)──▶ [Filebeat Sidecar] ──(전송)──▶ [Elasticsearch] ◀──(시각화)── [Kibana]
```

* **Filebeat**: 지정된 로그 파일 경로를 감시해 새로 추가되는 로그 라인을 수집·전송하는 경량 수집기입니다.
* **Elasticsearch**: 수집된 로그를 저장하고 인덱싱해 대량 로그를 빠르게 검색할 수 있는 저장소입니다.
* **Kibana**: Elasticsearch에 저장된 데이터를 웹 화면에서 조회하고, 인덱스 패턴(`filebeat-*`) 기반으로 검색·시각화하는 대시보드 도구입니다.

---

## 6. Multi-Container Pod 조회, 로그 및 접속 명령어

### 1) 상태 확인
* `kubectl get pods` 출력의 `READY` 컬럼에 **`2/2`**처럼 전체 컨테이너 수와 준비된 컨테이너 수가 함께 표시됩니다.

### 2) 로그 조회 (`-c` 옵션)
컨테이너가 2개 이상인 Pod에서는 `-c <컨테이너명>`으로 대상을 지정해야 합니다.

```bash
# 특정 컨테이너 로그 조회
kubectl logs -n elastic-stack app -c sidecar

# Pod 내 모든 컨테이너 로그를 한꺼번에 조회
kubectl logs -n elastic-stack app --all-containers=true

# 최근 N줄만 조회 및 키워드 필터링
kubectl logs -n elastic-stack app -c sidecar --tail=20
kubectl logs -n elastic-stack app -c sidecar | grep -i -E "error|warn|harvester"

# 실시간 스트리밍
kubectl logs -n elastic-stack app -c sidecar -f --tail=10
```

### 3) 컨테이너 내부 접속 (`kubectl exec`)
`--` 기호 뒤에는 반드시 한 칸 띄우고 실행할 명령어를 입력합니다. `-c`를 생략하면 Pod 정의의 첫 번째 컨테이너에 접속합니다.

```bash
# 첫 번째 컨테이너 접속
kubectl exec -it -n elastic-stack app -- bash
kubectl exec -it -n elastic-stack app -- sh

# 특정 컨테이너(-c) 지정 접속
kubectl exec -it -n elastic-stack app -c sidecar -- sh
```

> 공식 문서: [Kubernetes Docs - Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
