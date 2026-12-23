# View Certificate Details

## 1. 자체 루트 인증서(CA)와 쿠버네티스 PKI 구조
* 쿠버네티스 클러스터 내부 컴포넌트인 `kube-apiserver`, `etcd`, `kubelet` 등은 외부에 공개되지 않은 내부망에서 TLS 암호화 통신을 수행합니다.
* 공인 외부 기관 대신 클러스터를 구성할 때 자체 **루트 인증서 발급 기관(CA)**을 두고 각 컴포넌트에 인증서를 직접 발급합니다.
* **`ca.crt` (루트 CA 인증서)**: 모든 신뢰의 기준이 되는 도장 감별기입니다. 각 서버와 클라이언트는 자신이 신뢰하는 CA의 서명이 찍힌 인증서만 허용합니다.

### 쿠버네티스가 CA를 분리해 운영하는 이유
* **일반 클러스터용 CA**: `/etc/kubernetes/pki/ca.crt` — `kube-apiserver`, `kubelet`, `scheduler`, `controller-manager` 등의 인증서를 발급하고 검증합니다.
* **ETCD 전용 CA**: `/etc/kubernetes/pki/etcd/ca.crt` — 클러스터의 모든 상태와 `Secret`이 저장되는 핵심 DB인 ETCD를 별도로 보호하기 위해 독립된 CA를 사용합니다.
* **프록시용 CA**: `/etc/kubernetes/pki/front-proxy-ca.crt` — 확장 API 서버와 통신할 때 사용하는 프록시 전용 CA입니다.

---

## 2. `/etc/kubernetes/pki/` 인증서 파일 분류
`kubeadm`으로 설치한 클러스터의 모든 인증서와 키는 `/etc/kubernetes/pki/` 디렉터리 아래에 저장됩니다. 파일 이름 규칙으로 역할을 바로 구분할 수 있습니다.

### 1) CA 도장 및 개인키 — `ca` 포함
| 파일 경로 | 역할 |
| :--- | :--- |
| `/etc/kubernetes/pki/ca.crt`, `ca.key` | 쿠버네티스 기본 컴포넌트용 루트 CA |
| `/etc/kubernetes/pki/etcd/ca.crt`, `etcd/ca.key` | ETCD 전용 루트 CA |
| `/etc/kubernetes/pki/front-proxy-ca.crt`, `front-proxy-ca.key` | 확장 API 프록시 전용 루트 CA |

### 2) 서버용 인증서 — "내가 서버다"
| 파일 경로 | 역할 |
| :--- | :--- |
| `/etc/kubernetes/pki/apiserver.crt`, `apiserver.key` | `kube-apiserver` 서버 인증서 |
| `/etc/kubernetes/pki/etcd/server.crt`, `etcd/server.key` | `etcd` 서버 인증서 |

### 3) 클라이언트용 인증서 — `client` 포함, "권한 있는 클라이언트다"
| 파일 경로 | 역할 |
| :--- | :--- |
| `/etc/kubernetes/pki/apiserver-kubelet-client.crt`, `.key` | `kube-apiserver`가 `kubelet`에 접속할 때 사용 |
| `/etc/kubernetes/pki/apiserver-etcd-client.crt`, `.key` | `kube-apiserver`가 `etcd`에 접속할 때 사용 |
| `/etc/kubernetes/pki/front-proxy-client.crt`, `.key` | `kube-apiserver`가 확장 API 프록시에 접속할 때 사용 |

### 4) ServiceAccount 토큰 서명 키
* `/etc/kubernetes/pki/sa.key`, `sa.pub`: Pod의 ServiceAccount 토큰을 서명하고 검증하는 키 쌍이며 TLS 인증서가 아닙니다.

---

## 3. 매니페스트에서 실제 사용 인증서 확인하기
특정 컴포넌트가 어떤 인증서 파일을 참조하는지 정확히 확인하려면 `/etc/kubernetes/manifests/` 안의 Static Pod 설정 파일을 확인합니다.

```bash
# kube-apiserver가 사용하는 서버/클라이언트 인증서 플래그 확인
grep -E "tls-cert|etcd-cert|kubelet-client" /etc/kubernetes/manifests/kube-apiserver.yaml

# etcd가 사용하는 서버/CA 인증서 플래그 확인
grep -E "cert-file|ca-file" /etc/kubernetes/manifests/etcd.yaml
```

* `--tls-cert-file`: `kube-apiserver` 자신의 서버 인증서
* `--etcd-certfile`: `kube-apiserver`가 ETCD에 접속할 때 내미는 클라이언트 인증서
* `--kubelet-client-certificate` / `--kubelet-client-key`: `kube-apiserver`가 kubelet에 접속할 때 쓰는 인증서와 키
* `--trusted-ca-file`: ETCD 서버가 검증에 사용하는 자체 CA 인증서

---

## 4. `openssl x509`로 인증서 상세 내용 조회하기
`.crt` 파일은 PEM 형식으로 인코딩되어 있어 `cat`이나 `openssl x509 -in <파일>`만 입력하면 `-----BEGIN CERTIFICATE-----`로 시작하는 암호화 문자열만 출력됩니다. 반드시 **`-text -noout`** 옵션을 함께 붙여 사람이 읽을 수 있는 텍스트로 변환합니다.

### 명령어 및 옵션 설명
| 옵션 | 역할 |
| :--- | :--- |
| **`x509`** | X.509 표준 형식의 디지털 인증서를 읽고 처리하는 `openssl` 하위 명령어입니다. |
| **`-in <파일경로>`** | 내용을 조회할 인증서 파일의 경로를 지정합니다. |
| **`-text`** | 인코딩된 인증서 내부 정보를 사람이 읽을 수 있는 텍스트 형식으로 풀어서 출력합니다. |
| **`-noout`** | 출력 맨 아래에 함께 붙어 나오는 `-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----` 원본 인코딩 블록을 생략합니다. `-text`만 쓰고 `-noout`을 빼면 번역된 텍스트 아래에 원본 문자열까지 길게 출력됩니다. |

```bash
# 1. 인증서 전체 내용 출력
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout

# 2. 주인(Subject CN)과 발급자(Issuer CN) 확인
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout | grep -E "Subject:|Issuer:"

# 3. 대체 이름(SAN) 확인
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout | grep -A 1 "Subject Alternative Name"

# 4. 유효기간(Validity) 확인
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout | grep -A 2 "Validity"

# 참고: grep 없이 전용 옵션으로 특정 항목만 바로 출력하기
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -subject -issuer -dates
```

### 주요 항목 해석
| 항목 | 의미 | 예시 |
| :--- | :--- | :--- |
| **`Subject`** | 이 인증서의 주인 이름입니다. `CN` 값이 인증된 사용자·컴포넌트 이름이 됩니다. | `CN = kube-apiserver` |
| **`Issuer`** | 이 인증서에 서명해 발급한 CA의 이름입니다. | `CN = kubernetes` |
| **`Validity`** | 인증서의 유효 시작일(`Not Before`)과 만료일(`Not After`)입니다. | CA는 보통 10년, 서버 인증서는 1년 |
| **`Subject Alternative Name`** | `CN` 외에 이 서버로 접속할 때 허용되는 추가 DNS 이름과 IP 목록입니다. | `DNS:controlplane`, `DNS:kubernetes`, `IP Address:172.20.0.1` |

### `Subject Alternative Name` (대체 이름)이 필요한 이유
* 예를 들어 `kube-apiserver` 인증서의 `Subject CN`은 `kube-apiserver` 하나뿐이지만, 클러스터 내부에서는 `controlplane`, `kubernetes`, `kubernetes.default.svc`, 클러스터 IP 등 다양한 주소로 API 서버에 접속합니다.
* 접속한 주소가 인증서의 `SAN` 목록에 없으면 TLS 검증이 실패하므로, 허용할 모든 호스트명과 IP를 `Subject Alternative Name`에 등록해야 합니다.

---

## 5. 인증서 설정 오류로 Control Plane 장애 시 복구 절차
`/etc/kubernetes/manifests/etcd.yaml` 또는 `kube-apiserver.yaml`에서 인증서 경로가 잘못되면 해당 컴포넌트가 종료되고 `kubectl` 명령어가 응답하지 않습니다. 이때는 컨테이너 런타임 도구인 `crictl` 또는 호스트 로그 파일로 원인을 찾습니다.

### 1) `crictl ps -a` 컬럼 순서 구분
```text
CONTAINER      IMAGE          CREATED         STATE    NAME   ATTEMPT   POD ID         POD
94cb0a75f4d98  270fbeb697171  2 seconds ago   Exited   etcd   0         79770d78449b3  etcd-controlplane
```
* **1번째 열 (`94cb0a75f4d98`)**: **`CONTAINER ID`** — `crictl logs`에 전달해야 하는 ID입니다.
* **7번째 열 (`79770d78449b3`)**: `POD ID` — 로그 조회 시 사용하지 않습니다.

### 2) 로그 확인 및 매니페스트 수정
```bash
# 1. 종료된 컨테이너 ID 확인 (첫 번째 컬럼 사용)
crictl ps -a | grep etcd
crictl ps -a | grep kube-apiserver

# 2. 해당 컨테이너 로그에서 잘못된 인증서 경로 에러 확인
crictl logs <CONTAINER_ID>

# 3. 컨테이너가 빠르게 교체되어 not found가 뜨는 경우 호스트 로그 파일 직접 조회
cat /var/log/pods/kube-system_etcd-controlplane_*/etcd/*.log
cat /var/log/pods/kube-system_kube-apiserver-controlplane_*/kube-apiserver/*.log
```

* 로그에서 `no such file or directory` 등 잘못된 인증서 경로가 확인되면 `/etc/kubernetes/manifests/` 아래 해당 YAML 파일을 수정합니다.
* 백업 파일은 `/etc/kubernetes/manifests/` 밖에 두어야 `kubelet`이 중복 실행하지 않습니다.

> 공식 문서: [Kubernetes Docs - PKI certificates and requirements](https://kubernetes.io/docs/setup/best-practices/certificates/)
