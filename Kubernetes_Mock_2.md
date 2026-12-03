# CKA Mock Exam 2 실전 실습 및 분석 노트

이 문서는 CKA Mock Exam 2의 전 문항을 단계별로 분석하고, 명령어나 YAML 작성법, 개념적 배경, 실수하기 쉬운 포인트를 정리한 실습 가이드입니다.

---

## 1. Question 01: 스토리지클래스(StorageClass) 생성 및 기본 클래스 설정

### 문제 원문
```text
Create a StorageClass named local-sc with the following specifications and set it as the default storage class:

- The provisioner should be kubernetes.io/no-provisioner
- The volume binding mode should be WaitForFirstConsumer
- Volume expansion should be enabled

Evaluation Criteria:
- Is the StorageClass local-sc created?
- Is Provisioner kubernetes.io/no-provisioner used?
- Is the volume binding set to WaitForFirstConsumer?
- Is local-sc set to the default storage class?
```

### 요구 조건 분석

| 번호 | 요구 조건 | YAML 매핑 경로 | 값 |
| :--- | :--- | :--- | :--- |
| 1 | 리소스 종류 | `kind` | `StorageClass` |
| 2 | API 버전 | `apiVersion` | `storage.k8s.io/v1` |
| 3 | 스토리지클래스 이름 | `metadata.name` | `local-sc` |
| 4 | 프로비저너 | `provisioner` | `kubernetes.io/no-provisioner` |
| 5 | 볼륨 바인딩 모드 | `volumeBindingMode` | `WaitForFirstConsumer` |
| 6 | 볼륨 확장 허용 여부 | `allowVolumeExpansion` | `true` |
| 7 | 기본(Default) 스토리지클래스 설정 | `metadata.annotations` | `storageclass.kubernetes.io/is-default-class: "true"` |

### 핵심 개념 정리

#### 1) StorageClass (SC)란 무엇인가
* **역할**: 사용자가 PVC를 요청했을 때, 스토리지를 자동으로 동적 프로비저닝(Dynamic Provisioning)하거나 바인딩 방식을 정의해두는 스토리지 설계도.
* **클러스터 스코프(Cluster-wide)**: PV와 마찬가지로 특정 네임스페이스에 종속되지 않습니다.

#### 2) `kubernetes.io/no-provisioner`
* AWS EBS나 GCP PD처럼 외부 클라우드 스토리지를 자동으로 생성해주는 프로비저너가 없을 때 지정합니다.
* 주로 로컬 디스크나 사전에 수동 생성해둔 PV(Static Provisioning)를 바인딩할 때 사용합니다.

#### 3) `volumeBindingMode: WaitForFirstConsumer`
* **기본값 (`Immediate`)**: PVC가 만들어지는 즉시 조건이 맞는 PV와 바로 바인딩합니다.
* **`WaitForFirstConsumer`**: PVC가 생성되어도 즉시 바인딩하지 않고, **그 PVC를 실제로 사용하는 첫 번째 파드가 생성되어 특정 노드에 스케줄링될 때까지 바인딩을 지연**시킵니다.
* **필요한 이유**: 로컬 디스크의 경우 파드가 A 노드에 떠야 하는데 스토리지 볼륨이 B 노드에 바인딩되어 버리는 스케줄링 불일치를 방지하기 위함입니다.

#### 4) 기본 스토리지클래스(Default StorageClass) 지정 어노테이션
* PVC 생성 시 `storageClassName`을 명시하지 않으면 자동으로 연결되는 기본 SC를 의미합니다.
* `metadata.annotations`에 다음 키-값 쌍을 정확히 기재해야 합니다:
  ```yaml
  metadata:
    annotations:
      storageclass.kubernetes.io/is-default-class: "true"
  ```

---

### 정답 매니페스트 (`sc.yaml`)
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-sc
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

### 배포 및 검증 절차
```bash
# 1. StorageClass 배포
kubectl apply -f sc.yaml

# 2. 전체 StorageClass 목록 및 (default) 표기 확인
kubectl get sc
```

### 채점 기준(Evaluation Criteria) 매핑 및 검증

| 채점 기준 항목 | 채점기가 검사하는 속성 | 확인 명령 | 정상 확인 지표 |
| :--- | :--- | :--- | :--- |
| **Is the StorageClass local-sc created?** | 리소스 생성 및 이름 일치 | `kubectl get sc local-sc` | `local-sc` 정상 조회 |
| **Is Provisioner kubernetes.io/no-provisioner used?** | 프로비저너 설정 | `kubectl get sc local-sc` | `PROVISIONER` 컬럼에 `kubernetes.io/no-provisioner` 표시 |
| **Is the volume binding set to WaitForFirstConsumer?** | 볼륨 바인딩 모드 | `kubectl get sc local-sc` | `VOLUMEBINDINGMODE` 컬럼에 `WaitForFirstConsumer` 표시 |
| **Is local-sc set to the default storage class?** | 기본 스토리지클래스 지정 | `kubectl get sc` | 이름 옆에 **`(default)`** 표시 확인 |

```bash
# 한 줄로 전체 채점 기준 4가지를 한 번에 검증하는 명령
kubectl get sc
```
* 출력 결과 예시:
  ```text
  NAME                 PROVISIONER                    RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
  local-sc (default)   kubernetes.io/no-provisioner   Delete          WaitForFirstConsumer   true                   15s
  ```


#### 출력 결과 컬럼별 상세 해석표
`kubectl get sc` 실행 시 출력되는 6개 열의 의미:

| 컬럼명 | 출력 값 | 실무 및 쿠버네티스 동작 의미 |
| :--- | :--- | :--- |
| **`NAME`** | `local-sc (default)` | 스토리지클래스 이름. 뒤에 붙은 **`(default)`**는 개발자가 PVC를 만들 때 `storageClassName`을 생략해도 자동으로 이 클래스를 적용한다는 뜻. |
| **`PROVISIONER`** | `kubernetes.io/no-provisioner` | 클라우드 자동 생성기 없음. 외부 클라우드에서 새 디스크를 결제 생성하지 않고, 관리자가 로컬 서버에 이미 꽂아둔 디스크 PV를 연결함. |
| **`RECLAIMPOLICY`** | `Delete` | 기본 회수 정책. PVC(대여 신청서)가 삭제되면 연결되었던 PV 자원도 함께 삭제 처리함 (지정하지 않아 기본값으로 자동 부여됨). |
| **`VOLUMEBINDINGMODE`** | `WaitForFirstConsumer` | 지연 바인딩 모드. PVC가 생성되자마자 아무 노드 디스크나 묶지 않고, **이 볼륨을 실제로 사용할 첫 번째 파드가 어느 노드에 뜨는지 확인한 뒤** 그 노드의 디스크와 바인딩함. |
| **`ALLOWVOLUMEEXPANSION`** | `true` | 볼륨 용량 확장 허용. 디스크를 쓰다가 용량이 부족해지면 나중에 PVC 스펙의 `storage: 10Gi`를 `20Gi`로 늘릴 수 있음. |
| **`AGE`** | `15s` | 이 StorageClass 객체가 생성된 후 경과된 시간. |

### 라벨(Label) vs 어노테이션(Annotation) 실무 개념 비교
* **Label**: 사람과 검색을 위한 표식. `selector`를 통해 원하는 파드나 서비스를 골라낼 때 사용.
* **Annotation**: 쿠버네티스 내부 시스템 컨트롤러를 위한 설정 메모. 검색 대상이 아니며, `storageclass.kubernetes.io/is-default-class: "true"`처럼 "이 녀석을 기본값으로 취급해라" 같은 특수 플래그를 넘길 때 사용.

### 공식 문서 검색 훈련 가이드 (StorageClass 편)
1. **기본 뼈대 검색**:
   * 공식 문서 검색창에 `storage class` 입력 ➔ Concepts의 `Storage Classes` 문서로 진입.
   * 페이지 내 `Ctrl + F`로 `kind: StorageClass` 검색하여 기본 YAML 블록 확인.
2. **볼륨 확장 옵션 검색 (`allowVolumeExpansion`)**:
   * 외우지 않고 페이지 내 `Ctrl + F`로 `expansion` 검색 ➔ `allowVolumeExpansion: true` 코드 블록 즉시 확인.
   * 또는 터미널에서 `kubectl explain sc | grep -i expansion` 실행.
3. **기본 클래스 어노테이션 검색 (`is-default-class`)**:
   * 공식 문서 검색창에 `change default storage class` 검색 ➔ 첫 번째 문서 시작 부분의 어노테이션 복사.


---

## 2. Question 02: 멀티 컨테이너 디플로이먼트(Sidecar Pattern) 구성

### 문제 원문
```text
Create a deployment named logging-deployment in the namespace logging-ns with 1 replica, with the following specifications:

1) The main container must be named app-container, use the image busybox, and start by creating a log directory /var/log/app and run the below command to simulate generating logs:

while true; do
  echo "Log entry" >> /var/log/app/app.log
  sleep 5
done

2) Add a co-located container named log-agent that also uses the busybox image and runs these commands:

touch /var/log/app/app.log
tail -f /var/log/app/app.log

3) Both containers must share the same emptyDir volume mounted at /var/log/app.

4) Use any consistent label for the Deployment selector and the Pod template labels (the exact key/value is up to you, as long as they match).

log-agent logs should display the entries logged by the main app-container.
```

### 요구 조건 분석

| 번호 | 요구 조건 | YAML 매핑 경로 | 설정 값 |
| :--- | :--- | :--- | :--- |
| 1 | 리소스 종류 | `kind` | `Deployment` |
| 2 | 디플로이먼트 이름 | `metadata.name` | `logging-deployment` |
| 3 | 대상 네임스페이스 | `metadata.namespace` | `logging-ns` |
| 4 | 파드 복제본 수 | `spec.replicas` | `1` |
| 5 | 라벨 및 셀렉터 | `spec.selector.matchLabels`, `spec.template.metadata.labels` | 일치하는 임의의 라벨 (예: `app: logging`) |
| 6 | 공용 볼륨 | `spec.template.spec.volumes` | `emptyDir: {}` (이름: `shared-log`) |
| 7 | 메인 컨테이너 | `spec.template.spec.containers[0]` | 이름: `app-container`, 이미지: `busybox` |
| 8 | 사이드카 컨테이너 | `spec.template.spec.containers[1]` | 이름: `log-agent`, 이미지: `busybox` |
| 9 | 볼륨 마운트 경로 | 둘 다 `volumeMounts` | `/var/log/app` |


#### 출력 결과 컬럼별 상세 해석표
`kubectl get sc` 실행 시 출력되는 6개 열의 의미:

| 컬럼명 | 출력 값 | 실무 및 쿠버네티스 동작 의미 |
| :--- | :--- | :--- |
| **`NAME`** | `local-sc (default)` | 스토리지클래스 이름. 뒤에 붙은 **`(default)`**는 개발자가 PVC를 만들 때 `storageClassName`을 생략해도 자동으로 이 클래스를 적용한다는 뜻. |
| **`PROVISIONER`** | `kubernetes.io/no-provisioner` | 클라우드 자동 생성기 없음. 외부 클라우드에서 새 디스크를 결제 생성하지 않고, 관리자가 로컬 서버에 이미 꽂아둔 디스크 PV를 연결함. |
| **`RECLAIMPOLICY`** | `Delete` | 기본 회수 정책. PVC(대여 신청서)가 삭제되면 연결되었던 PV 자원도 함께 삭제 처리함 (지정하지 않아 기본값으로 자동 부여됨). |
| **`VOLUMEBINDINGMODE`** | `WaitForFirstConsumer` | 지연 바인딩 모드. PVC가 생성되자마자 아무 노드 디스크나 묶지 않고, **이 볼륨을 실제로 사용할 첫 번째 파드가 어느 노드에 뜨는지 확인한 뒤** 그 노드의 디스크와 바인딩함. |
| **`ALLOWVOLUMEEXPANSION`** | `true` | 볼륨 용량 확장 허용. 디스크를 쓰다가 용량이 부족해지면 나중에 PVC 스펙의 `storage: 10Gi`를 `20Gi`로 늘릴 수 있음. |
| **`AGE`** | `15s` | 이 StorageClass 객체가 생성된 후 경과된 시간. |

### 라벨(Label) vs 어노테이션(Annotation) 실무 개념 비교
* **Label**: 사람과 검색을 위한 표식. `selector`를 통해 원하는 파드나 서비스를 골라낼 때 사용.
* **Annotation**: 쿠버네티스 내부 시스템 컨트롤러를 위한 설정 메모. 검색 대상이 아니며, `storageclass.kubernetes.io/is-default-class: "true"`처럼 "이 녀석을 기본값으로 취급해라" 같은 특수 플래그를 넘길 때 사용.

### 공식 문서 검색 훈련 가이드 (StorageClass 편)
1. **기본 뼈대 검색**:
   * 공식 문서 검색창에 `storage class` 입력 ➔ Concepts의 `Storage Classes` 문서로 진입.
   * 페이지 내 `Ctrl + F`로 `kind: StorageClass` 검색하여 기본 YAML 블록 확인.
2. **볼륨 확장 옵션 검색 (`allowVolumeExpansion`)**:
   * 외우지 않고 페이지 내 `Ctrl + F`로 `expansion` 검색 ➔ `allowVolumeExpansion: true` 코드 블록 즉시 확인.
   * 또는 터미널에서 `kubectl explain sc | grep -i expansion` 실행.
3. **기본 클래스 어노테이션 검색 (`is-default-class`)**:
   * 공식 문서 검색창에 `change default storage class` 검색 ➔ 첫 번째 문서 시작 부분의 어노테이션 복사.


---

## 2. Question 02: 멀티 컨테이너 디플로이먼트(Sidecar Pattern) 구성

### 문제 원문
```text
Create a deployment named logging-deployment in the namespace logging-ns with 1 replica, with the following specifications:

1) The main container must be named app-container, use the image busybox, and start by creating a log directory /var/log/app and run the below command to simulate generating logs:

while true; do
  echo "Log entry" >> /var/log/app/app.log
  sleep 5
done

2) Add a co-located container named log-agent that also uses the busybox image and runs these commands:

touch /var/log/app/app.log
tail -f /var/log/app/app.log

3) Both containers must share the same emptyDir volume mounted at /var/log/app.

4) Use any consistent label for the Deployment selector and the Pod template labels (the exact key/value is up to you, as long as they match).

log-agent logs should display the entries logged by the main app-container.
```

### 요구 조건 분석

| 번호 | 요구 조건 | YAML 매핑 경로 | 설정 값 |
| :--- | :--- | :--- | :--- |
| 1 | 리소스 종류 | `kind` | `Deployment` |
| 2 | 디플로이먼트 이름 | `metadata.name` | `logging-deployment` |
| 3 | 대상 네임스페이스 | `metadata.namespace` | `logging-ns` |
| 4 | 파드 복제본 수 | `spec.replicas` | `1` |
| 5 | 라벨 및 셀렉터 | `spec.selector.matchLabels`, `spec.template.metadata.labels` | 일치하는 임의의 라벨 (예: `app: logging`) |
| 6 | 공용 볼륨 | `spec.template.spec.volumes` | `emptyDir: {}` (이름: `shared-log`) |
| 7 | 메인 컨테이너 | `spec.template.spec.containers[0]` | 이름: `app-container`, 이미지: `busybox` |
| 8 | 사이드카 컨테이너 | `spec.template.spec.containers[1]` | 이름: `log-agent`, 이미지: `busybox` |
| 9 | 볼륨 마운트 경로 | 둘 다 `volumeMounts` | `/var/log/app` |


---

## 3. Question 03: 인그레스(Ingress) 라우팅 규칙 구성

### 문제 원문
```text
A Deployment named webapp-deploy is running in the ingress-ns namespace and is exposed via a Service named webapp-svc.

Create an Ingress resource called webapp-ingress in the same namespace that will route traffic to the service. The Ingress must:

- Use the nginx IngressClass (ingressClassName: nginx)
- Use pathType: Prefix
- Route requests sent to path / to the backend service
- Forward traffic to port 80 of the service
- Be configured for the host kodekloud-ingress.app

Note: The ingress controller in this cluster is Traefik, running its Kubernetes Ingress NGINX provider. It serves the nginx IngressClass. No controller-specific annotations are required.

Test app availability using the following command:
curl -s http://kodekloud-ingress.app/

Evaluation Criteria:
- Ingress webapp-ingress routes kodekloud-ingress.app / (Prefix) to webapp-svc:80
- App is reachable via http://kodekloud-ingress.app/
```

### 요구 조건 분석

| 번호 | 요구 조건 | 설정 값 / 매핑 경로 |
| :--- | :--- | :--- |
| 1 | 리소스 종류 | `kind: Ingress` |
| 2 | 인그레스 이름 | `metadata.name: webapp-ingress` |
| 3 | 네임스페이스 | `metadata.namespace: ingress-ns` |
| 4 | 인그레스 클래스 | `spec.ingressClassName: nginx` |
| 5 | 도메인 호스트 | `spec.rules[].host: kodekloud-ingress.app` |
| 6 | 경로 및 경로 타입 | `path: /`, `pathType: Prefix` |
| 7 | 백엔드 서비스 및 포트 | `service.name: webapp-svc`, `service.port.number: 80` |

### 핵심 개념: 인그레스(Ingress)란 무엇인가?

* **역할**: 클러스터 외부의 HTTP/HTTPS 요청을 도메인 이름(`host`)과 URL 경로(`path`)에 따라 알맞은 내부 서비스(`Service`)로 교통정리해 주는 **쿠버네티스 대표 L7 라우터/문지기**.
* **`kubectl create ingress` 명령형 명령어 지원**:
  * 인그레스는 `kubectl create ingress` 명령어로 1초 만에 완벽한 뼈대와 규칙을 생성할 수 있습니다.


### 정답 매니페스트 (`ingress.yaml`)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  namespace: ingress-ns
spec:
  ingressClassName: nginx
  rules:
  - host: kodekloud-ingress.app
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp-svc
            port:
              number: 80
```

### 배포 및 검증 절차
```bash
# 1. Ingress 생성
kubectl apply -f ingress.yaml

# 2. Ingress 상태 확인
kubectl get ingress webapp-ingress -n ingress-ns
```

### 채점 기준(Evaluation Criteria) 매핑 및 검증

| 채점 기준 항목 | 채점기가 검사하는 속성 | 확인 명령 | 정상 확인 지표 |
| :--- | :--- | :--- | :--- |
| **Ingress webapp-ingress routes kodekloud-ingress.app / (Prefix) to webapp-svc:80** | 인그레스 라우팅 규칙 및 클래스 일치 여부 | `kubectl describe ingress webapp-ingress -n ingress-ns` | `Rules:` 아래 Host, Path, Backends가 `webapp-svc:80`으로 매핑 |
| **App is reachable via http://kodekloud-ingress.app/** | 인그레스 실제 HTTP 통신 성공 여부 | `curl -s http://kodekloud-ingress.app/` | 백엔드 웹 애플리케이션의 HTML 응답 출력 |

```bash
# 실시간 통신 테스트 (채점 기준 2번 직접 검증)
curl -s http://kodekloud-ingress.app/
```


---

## 4. Question 04: 디플로이먼트 롤링 업데이트(Rolling Update) 및 히스토리 관리

### 문제 원문
```text
Create a new deployment called nginx-deploy, with image nginx:1.16 and 1 replica. Next, upgrade the deployment to version 1.17 using rolling update.

Note: Use the kubectl apply command to create or update the deployment.

Evaluation Criteria:
- Deployment nginx-deploy exists in default namespace with 1 replica
- Rollout history contains a revision with nginx:1.16
- Deployment upgraded to nginx:1.17 and rollout complete
```

### 요구 조건 분석

| 번호 | 요구 조건 | 명령어/설정 | 상세 내용 |
| :--- | :--- | :--- | :--- |
| 1 | 리소스 종류 | `Deployment` | 디플로이먼트 |
| 2 | 이름 | `nginx-deploy` | `metadata.name: nginx-deploy` |
| 3 | 네임스페이스 | `default` | 기본 네임스페이스 |
| 4 | 초기 이미지 | `nginx:1.16` | 버전 1.16으로 먼저 배포 |
| 5 | 레플리카 | `replicas: 1` | 1개 복제본 |
| 6 | 롤링 업데이트 업그레이드 | `nginx:1.17` | 버전 1.17로 이미지 업그레이드 |
| 7 | 작성 및 갱신 방식 | `kubectl apply` | **반드시 YAML 파일을 작성하여 `kubectl apply`로 생성 및 업데이트할 것** |

### 핵심 개념: 롤아웃 히스토리(Rollout History)와 롤링 업데이트

* **롤링 업데이트 (Rolling Update)**:
  * 구버전 파드를 한 번에 다 끄지 않고, 새 버전 파드를 먼저 하나 띄워 정상이 확인되면 구버전을 하나씩 교체하는 **무중단 배포 방식** (디플로이먼트의 기본 업데이트 방식).
* **롤아웃 히스토리 (Rollout History)**:
  * 배포할 때마다 변경 이력이 **리비전(Revision 1, Revision 2...)**으로 기록됨.
  * 채점 기준 2번: `Rollout history contains a revision with nginx:1.16`
  * 즉, 처음부터 1.17로 바로 만들면 오답이며, **반드시 1.16으로 먼저 배포되어 Revision 1이 찍힌 뒤, 1.17로 업그레이드되어 Revision 2가 찍혀야 함.**


---

## 5. Question 05: 인증서 서명 요청(CSR) 승인 및 RBAC(Role, RoleBinding) 권한 부여

### 문제 원문
```text
Create a new user called john. Grant him access to the cluster using a CSR named john-developer. The private key exists at /root/CKA/john.key and the CSR at /root/CKA/john.csr (common name john). Approve the CSR after you create it.

Create a role developer which should grant John the permission to create, list, get, update and delete pods in the development namespace, and bind this role to the user john with a RoleBinding (any name).

Note: The certificates.k8s.io/v1 CertificateSigningRequest object requires a signerName. Use kubernetes.io/kube-apiserver-client for user client certificates.

Refer to the Kubernetes documentation (link at the top right of the terminal) for an example CertificateSigningRequest manifest.

Evaluation Criteria:
- CSR john-developer (CN=john, kube-apiserver-client) is approved and issued
- Role developer in development allows create/list/get/update/delete on pods
- User john can create/list/get/update/delete pods in development
```

### 요구 조건 분석

이 문제는 **[1단계: 사용자 인증(CSR)]**과 **[2단계: 인가/권한 부여(RBAC)]**의 2단계 복합 문제입니다.

#### 1단계: CSR 생성 및 승인
1. **리소스 종류**: `CertificateSigningRequest` (줄여서 `csr`)
2. **CSR 이름**: `john-developer`
3. **서명 대상 내용**: `/root/CKA/john.csr` 파일 내용을 **base64로 인코딩한 문자열** (`spec.request`)
4. **서명자(signerName)**: `kubernetes.io/kube-apiserver-client`
5. **사용 용도(usages)**: `client auth`
6. **승인 작업**: `kubectl certificate approve john-developer`

#### 2단계: Role 및 RoleBinding 생성 (명령형 가능)
1. **Role 이름**: `developer`
2. **대상 네임스페이스**: `development`
3. **허용 리소스**: `pods`
4. **허용 동사(Verbs)**: `create,list,get,update,delete`
5. **RoleBinding**: 임의의 이름으로 `Role: developer`와 `User: john`을 `development` 네임스페이스에 바인딩


---

## 6. Question 06: CoreDNS 조회 및 임시 파드(busybox) 활용

### 문제 원문
```text
Create an nginx pod named nginx-resolver using the nginx image in the default namespace and expose it internally using a ClusterIP service called nginx-resolver-service on port 80.

From within the cluster, use a temporary pod with the busybox:1.28 image to perform nslookup DNS lookups of:

1. The service name nginx-resolver-service. Save the nslookup output to /root/CKA/nginx.svc.
2. The pod, using its IP address. Either the IP itself or its pod DNS name (for example 172-17-1-14.default.pod) is fine. Save the nslookup output to /root/CKA/nginx.pod.

The saved outputs must show the resolved service ClusterIP and pod IP respectively.

Evaluation Criteria:
- Pod nginx-resolver (nginx) is running
- ClusterIP service nginx-resolver-service exposes nginx-resolver on port 80
- Service DNS lookup recorded in /root/CKA/nginx.svc
- Pod DNS lookup recorded in /root/CKA/nginx.pod
```

### 핵심 개념 및 명령어 요약
1. **파드 및 서비스 생성**:
   ```bash
   kubectl run nginx-resolver --image=nginx
   kubectl expose pod nginx-resolver --name=nginx-resolver-service --port=80
   ```
2. **임시 busybox:1.28 파드로 DNS 조회 수행**:
   ```bash
   # 서비스 DNS 조회
   kubectl run test-dns --image=busybox:1.28 --restart=Never --rm -i -- nslookup nginx-resolver-service > /root/CKA/nginx.svc
   
   # 파드 IP 확인 후 파드 DNS 조회
   POD_IP=$(kubectl get pod nginx-resolver -o jsonpath='{.status.podIP}')
   kubectl run test-dns --image=busybox:1.28 --restart=Never --rm -i -- nslookup $POD_IP > /root/CKA/nginx.pod
   ```

---

## 7. Question 07: 정적 파드(Static Pod) 생성

### 문제 원문
```text
Create a static pod on node01 called nginx-critical with the image nginx in the default namespace. Make sure that it is recreated/restarted automatically in case of a failure.

Note: The kubelet on a node names the mirror pod of a static pod <pod-name>-<node-name>, so this pod will show up as nginx-critical-node01 in kubectl get pods.

For example, use /etc/kubernetes/manifests as the static Pod path.

Evaluation Criteria:
- nginx-critical-node01 is a static pod on node01 using nginx
- nginx-critical-node01 is Running with restartPolicy Always
```

### 핵심 개념 및 명령어 요약
1. **정적 파드(Static Pod)**: API 서버 없이 워커 노드의 `kubelet`이 지정된 로컬 디렉터리(`/etc/kubernetes/manifests`)에 있는 YAML 파일을 감시하며 직접 띄우는 특수 파드.
2. **작업 순서**:
   ```bash
   # 1. 뼈대 YAML 생성
   kubectl run nginx-critical --image=nginx --restart=Always --dry-run=client -o yaml > nginx-critical.yaml
   
   # 2. node01로 복사 또는 이동 후 디렉터리에 배치
   scp nginx-critical.yaml node01:/etc/kubernetes/manifests/
   # 또는 ssh node01 접속 후 /etc/kubernetes/manifests/nginx-critical.yaml 생성
   ```

---

## 8. Question 08: HPA (메모리 사용률 기준)

### 문제 원문
```text
Create a Horizontal Pod Autoscaler with name backend-hpa for the deployment named backend-deployment in the backend namespace with the webapp-hpa.yaml file located under the root folder (/root/webapp-hpa.yaml). The file is an incomplete template: update it as needed.
Ensure that the HPA scales the deployment based on memory utilization, maintaining an average memory usage of 65% across all pods.
Configure the HPA with a minimum of 3 replicas and a maximum of 15.

Note: metrics-server is not installed in this cluster, so the HPA will show <unknown> for current memory usage. This is expected; only the HPA configuration is graded.

Evaluation Criteria:
- HPA backend-hpa exists in backend namespace
- HPA targets deployment backend-deployment with min 3 / max 15 replicas
- HPA scales on memory utilization averaging 65%
```

### 핵심 개념 및 YAML 구조
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: backend
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend-deployment
  minReplicas: 3
  maxReplicas: 15
  metrics:
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 65
```

---

## 9. Question 09: Gateway API HTTPS 리스너 및 TLS 시크릿 연동

### 문제 원문
```text
Modify the existing web-gateway in the cka5673 namespace to handle HTTPS traffic on port 443 for kodekloud.com, using a TLS certificate stored in a secret named kodekloud-tls.

The listener name is up to you. You may replace the existing HTTP listener or keep it alongside the new HTTPS listener.

Evaluation Criteria:
- web-gateway has an HTTPS listener on port 443 for kodekloud.com
- HTTPS listener terminates TLS with secret kodekloud-tls
```

### 핵심 매니페스트 구조
```yaml
spec:
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    hostname: kodekloud.com
    tls:
      mode: Terminate
      certificateRefs:
      - name: kodekloud-tls
```

---

## 10. Question 10: 취약한 이미지를 사용하는 헬름 릴리스 추적 및 삭제

### 문제 원문
```text
On the cluster, the team has installed multiple helm charts on a different namespace. By mistake, those deployed resources include one of the vulnerable images called kodekloud/webapp-color:v1. Find out the release name and uninstall it.

Evaluation Criteria:
- Helm release atlanta-page-apd is uninstalled
- No workload uses kodekloud/webapp-color:v1
- Other Helm releases were not removed
```

### 핵심 명령어 절차
```bash
# 1. 취약한 이미지를 사용하는 파드/디플로이먼트 탐색
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}' | grep "webapp-color:v1"

# 2. 해당 네임스페이스의 헬름 릴리스 목록 확인
helm list -A

# 3. 발견된 릴리스(atlanta-page-apd) 삭제
helm uninstall atlanta-page-apd -n <네임스페이스>
```

---

## 11. Question 11: 네트워크 정책(NetworkPolicy) 최적 선택 및 적용

### 문제 원문
```text
You are requested to create a NetworkPolicy to allow traffic from frontend apps located in the frontend namespace, to backend apps located in the backend namespace, but not from the databases in the databases namespace. There are three policies available in the /root folder. Apply the most restrictive policy from the provided YAML files to achieve the desired result. Do not delete any existing policies.

Evaluation Criteria:
- Correct NetworkPolicy applied
- Incorrect NetworkPolicy is not applied
- Second incorrect NetworkPolicy is not applied
```

### 핵심 개념 및 해결 전략
* `/root` 폴더에 있는 3개의 YAML 파일을 비교 분석하여, **"frontend는 허용하고 databases는 차단"**하는 가장 엄격한(가장 안전한) 정책을 하나 골라 `kubectl apply -f`로 배포하는 문제.
