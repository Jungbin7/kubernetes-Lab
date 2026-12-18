# Admission Controllers

## 1. Admission Controller란 무엇인가?
* **Admission Controller**는 `kubectl` 요청이 인증(Authentication)과 권한 검사(Authorization)를 통과한 뒤, **객체가 `etcd`에 저장되기 직전에 요청을 가로채 검증하거나 수정하는 플러그인**입니다.
* 요청을 수정하는 **Mutating** 단계와 요청의 허용·거부를 최종 결정하는 **Validating** 단계로 동작합니다.

---

## 2. `ImagePolicyWebhook` 전체 연결 구조
`ImagePolicyWebhook`은 Pod 생성 요청 시 컨테이너 이미지가 정책에 맞는지 외부 Webhook 서버에 질의해 허용 또는 거부하는 Admission Controller입니다.

```text
kube-apiserver.yaml
  └─ --admission-control-config-file ──▶ admission-configuration.yaml
                                              └─ imagepolicy-conf.yaml
                                                    └─ kubconf.yaml
                                                          ├─ server (외부 Webhook URL)
                                                          ├─ webhook.crt (서버 검증 CA)
                                                          └─ client-certificate / key (API 서버 신분증)
```

---

## 3. `/etc/kubernetes/imgvalidation/` 구성 파일별 역할

### 1) `admission-configuration.yaml`
`kube-apiserver`가 가장 먼저 읽는 Admission 진입 설정 파일입니다. `ImagePolicyWebhook` 플러그인이 참조할 세부 설정 파일 경로를 지정합니다.

### 2) `imagepolicy-conf.yaml`
`ImagePolicyWebhook` 플러그인의 정책 파일입니다.
* `kubeConfigFile`: 외부 Webhook 서버 접속에 사용할 kubeconfig 파일 경로를 지정합니다.
* **`defaultAllow`**: 외부 Webhook 서버와 통신이 불가능할 때의 기본 동작을 결정합니다.
  * `true`: Webhook 서버가 응답하지 않으면 이미지를 허용합니다.
  * `false`: Webhook 서버가 응답하지 않으면 이미지를 거부합니다. 보안을 위해 `false`로 설정합니다.

### 3) `kubconf.yaml`
`kube-apiserver`가 외부 Webhook 서버에 HTTPS로 요청을 보낼 때 사용하는 접속 설정 파일입니다.

```yaml
apiVersion: v1
kind: Config
clusters:
- cluster:
    certificate-authority: /etc/kubernetes/imgvalidation/webhook.crt   # Webhook 서버 신원을 검증할 CA 인증서
    server: https://image-checker-webhook.default.svc:1323/image_policy  # 외부 Webhook 서버 주소
  name: checker_webhook
contexts:
- context:
    cluster: checker_webhook
    user: api-server
  name: checker_validator
current-context: checker_validator
users:
- name: api-server
  user:
    client-certificate: /etc/kubernetes/pki/front-proxy-client.crt   # API 서버가 자신을 증명할 인증서
    client-key: /etc/kubernetes/pki/front-proxy-client.key           # API 서버 개인키
```

* **`clusters`**: 접속 대상인 외부 Webhook 서버의 URL과 서버 검증용 CA 인증서를 설정합니다.
* **`users`**: 요청을 보내는 클라이언트인 `kube-apiserver` 자신의 인증서와 개인키를 설정합니다.
* **`contexts`**: `clusters`와 `users`를 하나로 묶어 `current-context`로 활성화합니다.

---

## 4. `kube-apiserver` 설정 및 볼륨 마운트
`/etc/kubernetes/manifests/kube-apiserver.yaml`에 다음 3가지를 반영합니다.

1. **플러그인 활성화**: 기존 `NodeRestriction`을 유지한 채 `ImagePolicyWebhook`을 추가합니다.
   ```yaml
   - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
   ```
2. **Admission 설정 파일 경로 지정**:
   ```yaml
   - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml
   ```
3. **`hostPath` 볼륨 마운트**: `kube-apiserver`는 컨테이너 내부에서 실행되므로 호스트의 `/etc/kubernetes/imgvalidation` 디렉터리를 컨테이너 내부 동일 경로로 마운트해야 설정 파일을 읽을 수 있습니다.
   ```yaml
   volumeMounts:
   - mountPath: /etc/kubernetes/imgvalidation
     name: imgvalidation
     readOnly: true
   ...
   volumes:
   - hostPath:
       path: /etc/kubernetes/imgvalidation
       type: DirectoryOrCreate
     name: imgvalidation
   ```

---

## 5. 수정 전 백업 및 장애 디버깅 방법
* **백업 위치 주의**: `/etc/kubernetes/manifests/` 안의 모든 파일은 `kubelet`이 Static Pod로 실행하므로, 백업 파일은 반드시 `/opt/kube-apiserver.yaml.bak`처럼 **외부 디렉터리에 저장**해야 합니다.
* **`kubectl` 먹통 시 디버깅**: API 서버 설정 오류로 재시작에 실패하면 `kubectl`이 `connection refused`를 반환합니다. 이때는 컨테이너 런타임 도구와 `kubelet` 로그로 원인을 확인합니다.
  ```bash
  # 1. API 서버 컨테이너가 종료된 경우 로그 확인
  crictl ps -a | grep kube-apiserver
  crictl logs <컨테이너ID>

  # 2. YAML 문법/들여쓰기 오류로 컨테이너 자체가 생성되지 않은 경우
  journalctl -u kubelet | grep kube-apiserver.yaml | tail -3
  ```

> 공식 문서: [Kubernetes Docs - Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
