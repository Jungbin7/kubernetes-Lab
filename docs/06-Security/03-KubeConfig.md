# KubeConfig

## 1. Kubeconfig란 무엇인가?
* **Kubeconfig**는 `kubectl`이 쿠버네티스 API 서버에 접속할 때 사용하는 **클러스터 주소록과 사용자 인증 정보 설정 파일**입니다.
* 관리자가 매번 서버에 SSH로 접속하지 않고도, 자신의 작업 PC에서 여러 클러스터에 HTTPS 6443 포트로 원격 요청을 보낼 수 있게 해줍니다.
* `kubectl` 명령을 실행할 때 `-s`, `--certificate-authority`, `--client-certificate` 같은 옵션을 일일이 입력하는 대신, 이 파일에서 기본 접속 정보를 자동으로 읽어옵니다.

---

## 2. 기본 Kubeconfig 파일 경로 규칙
`kubectl`은 별도 옵션을 주지 않으면 현재 로그인한 사용자의 홈 디렉터리 아래 **`.kube/config`** 파일을 기본으로 찾습니다.

```text
기본 경로: $HOME/.kube/config
```

* **`root` 사용자인 경우**: `$HOME`이 `/root`이므로 기본 경로는 **`/root/.kube/config`**입니다.
* **일반 사용자인 경우**: 예를 들어 `packer` 계정이라면 `$HOME`이 `/home/packer`이므로 기본 경로는 `/home/packer/.kube/config`입니다.

```bash
# 현재 계정의 홈 디렉터리 확인
echo $HOME

# 기본 kubeconfig 대신 다른 설정 파일을 지정해 명령 실행
kubectl get pods --kubeconfig=/root/my-kube-config

# 환경변수로 기본 kubeconfig 파일 경로 변경
export KUBECONFIG=/root/my-kube-config
```

---

## 3. Kubeconfig 파일 3대 구성 요소
Kubeconfig 파일은 크게 `clusters`, `users`, `contexts` 3개의 섹션과 현재 활성화된 `current-context`로 이루어집니다.

```yaml
apiVersion: v1
kind: Config
clusters:
- name: kubernetes
  cluster:
    certificate-authority-data: LS0tLS1CRUdJTi...  # API 서버를 검증할 CA 인증서
    server: https://controlplane:6443              # API 서버 접속 주소
contexts:
- name: kubernetes-admin@kubernetes
  context:
    cluster: kubernetes                            # clusters 목록의 이름
    user: kubernetes-admin                         # users 목록의 이름
    namespace: default                             # 생략 시 기본 네임스페이스
current-context: kubernetes-admin@kubernetes       # 현재 활성화된 Context
users:
- name: kubernetes-admin
  user:
    client-certificate-data: LS0tLS1CRUdJTi...     # 사용자 인증서
    client-key-data: LS0tLS1CRUdJTi...             # 사용자 개인키
```

### 각 섹션의 역할
| 섹션 | 역할 | 비유 |
| :--- | :--- | :--- |
| **`clusters`** | 접속 대상 쿠버네티스 API 서버의 URL과 서버 검증용 CA 인증서 정보 | 목적지 주소록 |
| **`users`** | 접속하는 클라이언트의 신분증인 인증서·개인키 또는 토큰 정보 | 출입증 지갑 |
| **`contexts`** | 어떤 `cluster`에 어떤 `user` 자격으로 접속할지 짝지어 놓은 연결 프로필 | 주소 + 출입증 조합 |
| **`current-context`** | 여러 `contexts` 중 현재 `kubectl`이 기본으로 사용하는 활성 프로필 | 현재 선택된 프로필 |

### `-data` 접미사의 의미
* `certificate-authority`, `client-certificate`, `client-key`: 인증서 **파일 경로**를 적을 때 사용합니다.
* `certificate-authority-data`, `client-certificate-data`, `client-key-data`: 파일 경로 대신 인증서 파일 내용을 **`base64`로 인코딩한 한 줄 문자열**을 파일 안에 직접 포함할 때 사용합니다.

---

## 4. 주요 `kubectl config` 명령어

```bash
# 1. 현재 적용 중인 kubeconfig 내용 확인
kubectl config view

# 2. 특정 kubeconfig 파일의 내용 확인
kubectl config view --kubeconfig=/root/my-kube-config

# 3. 등록된 Context 목록 및 현재 활성 Context(*) 확인
kubectl config get-contexts
kubectl config current-context

# 4. 다른 클러스터 또는 사용자로 Context 전환
kubectl config use-context research

# 5. 특정 kubeconfig 파일에서 Context 전환
kubectl config use-context research --kubeconfig=/root/my-kube-config

# 6. 현재 Context의 기본 네임스페이스 변경
kubectl config set-context --current --namespace=dev
```

> 공식 문서: [Kubernetes Docs - Organizing Cluster Access Using kubeconfig Files](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
