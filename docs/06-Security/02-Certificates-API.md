# Certificates API

## 1. 이전 주제와의 연결 및 전체 흐름
* `View Certificate Details`가 클러스터에 이미 존재하는 인증서 파일을 조회하고 장애를 복구하는 과정이었다면, **Certificates API**는 **새로운 사용자나 컴포넌트에게 인증서를 발급하고 관리하는 전체 절차**를 다룹니다.
* 관리자가 직접 CA 개인키 파일(`ca.key`)을 다루지 않고도, 쿠버네티스 API 오브젝트인 `CertificateSigningRequest`를 통해 안전하게 인증서를 승인하거나 거부할 수 있습니다.

### 인증서 발급 4단계 흐름
```text
1. CSR 생성 (사용자) ──▶ 2. CSR 제출 (kubectl apply) ──▶ 3. 검토 및 승인/거부 (관리자) ──▶ 4. 발급된 인증서 추출
   .key / .csr 파일       Condition: Pending            approve / deny              status.certificate 디코딩
```

---

## 2. CSR 제출 절차

### 1단계: `.csr` 파일을 한 줄로 `base64` 인코딩
`CertificateSigningRequest` 매니페스트의 `spec.request` 필드에는 줄바꿈 없는 한 줄짜리 `base64` 문자열을 넣어야 합니다.

```bash
cat /root/akshay.csr | base64 | tr -d "\n"
```

### 2단계: `CertificateSigningRequest` YAML 작성 및 적용
```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: akshay
spec:
  request: <한_줄로_인코딩한_base64_문자열>
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
```

* **`signerName`**: 어떤 서명자가 이 인증서를 발급할지 지정합니다. 사용자 클라이언트 인증서는 `kubernetes.io/kube-apiserver-client`를 사용합니다.
* **`usages`**: 인증서의 용도를 지정합니다. 일반 사용자 인증에는 `client auth`를 넣습니다.

```bash
kubectl apply -f akshay-csr.yaml
kubectl get csr
```
* 생성 직후 `CONDITION` 컬럼은 `Pending`으로 표시됩니다.

---

## 3. CSR 검토, 승인 및 거부

### 1) 요청자 신원 및 권한 그룹 확인
API 서버는 CSR을 제출한 주체의 신원을 `spec.username`과 `spec.groups` 필드에 자동으로 기록합니다. `kubectl describe csr`에는 `spec.groups`가 표시되지 않으므로 **`-o yaml`**로 확인해야 합니다.

```bash
kubectl get csr agent-smith -o yaml
```

### 2) 승인, 거부 및 삭제 명령어
```bash
# 1. CSR 승인 -> CONDITION이 Approved,Issued로 변경됨
kubectl certificate approve akshay

# 2. 의심스러운 요청 거부 -> CONDITION이 Denied로 변경됨
kubectl certificate deny agent-smith

# 3. CSR 오브젝트 삭제
kubectl delete csr agent-smith
```

---

## 4. 발급된 인증서 추출
승인이 완료되면 컨트롤러가 인증서를 서명해 `status.certificate` 필드에 `base64` 인코딩 상태로 저장합니다. 이를 디코딩해 `.crt` 파일로 꺼냅니다.

```bash
kubectl get csr akshay -o jsonpath='{.status.certificate}' | base64 -d > akshay.crt
```

> 공식 문서: [Kubernetes Docs - Manage TLS Certificates in a Cluster](https://kubernetes.io/docs/tasks/tls/managing-tls-in-a-cluster/)
