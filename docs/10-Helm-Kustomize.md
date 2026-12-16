# 10. Helm & Kustomize Basics

## 랩 진행 체크리스트
- [ ] Lab: Installing Helm
- [ ] Lab: using Helm to deploy a chart
- [ ] Lab: upgrading a helm chart
- [ ] Lab: Managing Directories(Kustomize)
- [ ] Lab: Transformers
- [ ] Lab: Patches
- [ ] Lab: Overlay
- [ ] Lab: Components

---

## 핵심 개념 및 복습 노트

### 10.26 Installing Helm & 기본 명령어 (`--debug`, `$HELM_DEBUG`, `helm get`)

#### 1) Helm 개념 & 필수 조건
* **Helm**: 쿠버네티스용 패키지 매니저(앱스토어). 복잡한 YAML 묶음(Chart)을 한 번에 설치/업그레이드/삭제.
* **필수 조건**: `kubectl`처럼 `~/.kube/config`를 읽어 API 서버와 통신하므로 **쿠버네티스 클러스터가 먼저 설치되어 있어야 함**.
* **설치 스크립트** (`controlplane`에만 설치):
  ```bash
  curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
  chmod 700 get_helm.sh
  ./get_helm.sh
  helm version
  ```

#### 2) 디버그 모드 & 도움말 팁
* **환경 변수**: **`$HELM_DEBUG`** (디버그 모드 실행 여부 확인/설정, `helm --help | grep -i debug`).
* **상세 출력(verbose output) 옵션**: **`--debug`** (`--verbose` 아님!). 에러 상세 원인과 실제 렌더링된 YAML 전체를 출력. (참고: `--dry-run`은 실제 설치 없이 모의 실행.)

#### 3) `helm get <하위명령> <릴리즈>` (`helm get --help`)
* **`values`**: 설치 시 넣은 설정값 (`replicas`, 포트 등)
* **`manifest`**: 실제 생성된 쿠버네티스 YAML 전체
* **`notes`**: 설치 직후 뜨는 사용 안내문
* **`hooks`**: 설치 전/후 자동 실행 Hook 리소스
* **`metadata`**: 릴리즈 기본/상태 정보
* **`all`**: 위 정보 전부 (`output`은 없는 하위 명령어!)

---

### 10.27 Using Helm to Deploy a Chart (검색, 저장소, 배포, 삭제)

#### 1) Chart vs Release 핵심 개념
* **Chart**: 클러스터에서 앱/도구/서비스를 실행하는 데 필요한 모든 리소스 정의가 담긴 **Helm 패키지(설계도)**.
* **Release**: 차트를 클러스터에 설치해 만든 **실행 인스턴스**. 같은 차트라도 릴리스 이름을 다르게 주면 **한 클러스터에 여러 번 중복 설치 가능**.
* 설치된 릴리스는 클러스터 리소스(Deployment, Service, Secret 등)를 점유하고 이름 중복 에러(`cannot re-use a name that is still in use`)를 유발하므로, 안 쓰는 릴리스는 반드시 `helm uninstall`로 정리.

#### 2) 검색 (`search hub` vs `search repo`)
* **`helm search hub <키워드>`**: 내 노드에 저장소 추가 여부와 상관없이 **Artifact Hub 전체**를 검색.
  * 결과 해석 시 `URL` 경로(`/packages/helm/<저장소>/...`)로 **공식 저장소**(예: `hashicorp`)와 제3자 복제 저장소(`warjiang`, `wenerme` 등)를 구분하고, `CHART VERSION`과 **`APP VERSION`** 열을 혼동하지 않도록 주의 (`helm search hub consul | head -n 5` 등).
* **`helm search repo <키워드>`**: 내 노드에 `helm repo add`로 **미리 등록한 저장소 안만** 검색.

#### 3) 저장소(Repository) & 릴리스(Release) 전체 흐름
* **저장소 관리**:
  ```bash
  helm repo add bitnami https://charts.bitnami.com/bitnami   # 저장소 등록
  helm repo list                                             # 등록된 저장소 목록
  helm repo update                                           # 저장소 차트 목록 최신화
  helm repo remove hashicorp                                 # 저장소 삭제
  ```
* **차트 설치 & 확인 & 삭제**:
  ```bash
  helm install amaze-surf bitnami/apache   # 릴리스 생성 (-n 없으면 default 네임스페이스)
  helm list -A                             # 전체 네임스페이스 릴리스/버전 확인 (-a 추가 시 모든 상태)
  helm status amaze-surf                   # 설치 시 뜬 STATUS, NOTES 다시 보기
  helm get all amaze-surf                  # 릴리스 이름 인자 필수 (YAML/values/notes 전부 출력)
  helm uninstall happy-browse              # 릴리스 삭제 (다른 네임스페이스면 -n <ns>)
  ```

---

### 10.28 Helm Upgrade & Rollback (`--version`, `helm history`, `REVISION`)

#### 1) 업그레이드 시 릴리스 개수 vs `REVISION`
* 기존 릴리스를 여러 번 `helm upgrade`해도 **릴리스 개수(1개)는 그대로 유지**되며, 같은 릴리스 안에서 **`REVISION` 번호만 증가** (`1 → 2 → 3 → 4 ...`).
* 특정 차트 버전으로 업그레이드할 때는 `--version`을 반드시 지정 (생략 시 최신 차트 버전이 적용됨).
  ```bash
  helm upgrade dazzling-web bitnami/nginx --version 18.3.6
  ```

#### 2) 롤백 (`helm rollback` & `helm history`)
* **이력 조회**: `helm history <릴리스명>`으로 각 리비전 상태와 차트 버전 확인.
* **롤백 실행**: 리비전 번호를 생략하면 **바로 직전 리비전**으로 되돌아감 (`helm rollback dazzling-web` = `helm rollback dazzling-web 3`).
  ```bash
  helm rollback dazzling-web
  ```
* **주의**: 롤백 시 `REVISION` 번호가 줄어드는 것이 아니라, **이전 상태를 복원한 새 리비전 번호(예: `4 → 5`)가 추가**됨.

---

### 10.29 Managing Directories (Kustomize 기초 & 계층형 디렉터리 구조)

#### 1) Kustomize가 필요한 이유 ("YAML 복사 지옥" 해결)
* 서비스가 커지면 `Deployment`, `Service`, `ConfigMap` 등 YAML이 수십 개로 늘어나고, `dev` · `staging` · `prod` 환경마다 조금씩 다른 값(`replicas`, 이미지 등)을 유지해야 함.
* **Helm**이 `{{ }}` 템플릿 문법을 쓰는 것과 달리, **Kustomize**는 **`kubectl`에 기본 내장**되어 있으며 **순수 YAML 그대로** 공통 원본(`base`) + 환경별 변경분(`overlay`)을 합쳐서 배포.

#### 2) 단일 `kustomization.yaml` → 계층형 구조로 개선
* **단일 방식 (루트에만 작성)**: `k8s/kustomization.yaml` 하나에 `db/db-depl.yaml` 등 모든 파일 경로를 나열. (`apiVersion`, `kind`는 생략 가능.)
* **계층형 방식 (실무 표준)**:
  1. 각 하위 폴더(`db/`, `message-broker/`, `nginx/`) 안에 자기 폴더 파일만 담은 `kustomization.yaml`을 생성.
  2. 루트(`k8s/kustomization.yaml`)에는 하위 폴더 이름만 나열:
     ```yaml
     resources:
     - db
     - message-broker
     - nginx
     ```
  * Kustomize는 `resources`에 디렉터리가 있으면 그 안의 `kustomization.yaml`을 자동으로 찾아 읽음.

#### 3) Kustomize 적용 명령어 (`-k` 주의!)
* 일반 YAML 적용은 `-f`, **Kustomize 디렉터리 적용은 `-k`**:
  ```bash
  kubectl apply -k /root/code/k8s
  ```

---

### 10.30 Kustomize Transformers (`labels`, `namePrefix`, `commonAnnotations`, `images`)

#### 1) 개념 & 결과 미리보기 (`kustomize build`)
* **Transformers**: 원본 Deployment/Service YAML을 직접 수정하지 않고, `kustomization.yaml`에 규칙만 추가해 리소스를 일괄 변환하는 기능.
* **미리보기**: 클러스터에 적용(`apply`)하기 전에 변환 결과를 확인하려면:
  ```bash
  kustomize build /root/code/k8s
  ```

#### 2) 주요 Transformer 문법 정리
* **공통 라벨 (`labels` / `commonLabels`)**:
  ```yaml
  labels:
  - pairs:
      sandbox: dev
    includeSelectors: true
  ```
* **이름 접두사/접미사 (`namePrefix` / `nameSuffix`)**: 특정 폴더(`k8s/db/kustomization.yaml`)에 적으면 해당 범위 리소스 이름 앞에만 붙음.
  ```yaml
  namePrefix: data-
  ```
* **네임스페이스 일괄 지정 (`namespace`)**:
  ```yaml
  namespace: logging
  ```
* **공통 어노테이션 (`commonAnnotations`)**: 선택자(`Selector`)가 아닌 사람/도구 참고용 메타정보를 일괄 추가. (특정 폴더만 적용하려면 루트가 아닌 해당 하위 폴더 `kustomization.yaml`에 각각 추가.)
  ```yaml
  commonAnnotations:
    owner: bob@gmail.com
  ```
* **이미지/태그 교체 (`images`)**:
  * 이미지 이름 변경 (`newName`):
    ```yaml
    images:
    - name: postgres
      newName: mysql
    ```
  * 태그만 변경 (`newTag`): 숫자처럼 보이는 태그는 YAML이 숫자로 해석해 실패하므로 **반드시 따옴표로 감싸 문자열로 작성**.
    ```yaml
    images:
    - name: nginx
      newTag: "1.23"
    ```
