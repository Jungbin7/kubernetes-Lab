# Commands and Arguments

## 1. Docker의 `ENTRYPOINT` / `CMD`와 Kubernetes의 `command` / `args`
컨테이너 이미지 내부에는 실행할 기본 명령어와 인자가 정의되어 있으며, 쿠버네티스 Pod YAML에서 이를 그대로 사용하거나 덮어쓸 수 있습니다.

| Dockerfile | Kubernetes Pod YAML | 역할 |
| :--- | :--- | :--- |
| **`ENTRYPOINT`** | **`command`** | 컨테이너 시작 시 실행되는 본체 프로그램 |
| **`CMD`** | **`args`** | 본체 프로그램 뒤에 전달되는 인자 및 옵션 |

---

## 2. Pod 실행 시 조합 규칙 4가지
이미지 내부의 `ENTRYPOINT`와 `CMD`가 Pod YAML의 `command`와 `args`를 만났을 때 최종 실행되는 명령어는 다음과 같이 결정됩니다.

1. **Pod YAML에 `command`와 `args`를 모두 적지 않은 경우**
   * 이미지의 `ENTRYPOINT` + `CMD`가 그대로 실행됩니다.
2. **Pod YAML에 `args`만 적은 경우**
   * 이미지의 `ENTRYPOINT`는 유지되고, **`CMD`만 Pod YAML의 `args`로 교체**되어 실행됩니다.
   * 예: 이미지에 `ENTRYPOINT ["python", "app.py"]`, `CMD ["--color", "red"]`가 있고 Pod YAML에 `args: ["--color", "green"]`을 적으면 최종적으로 `python app.py --color green`이 실행됩니다.
3. **Pod YAML에 `command`만 적은 경우**
   * 이미지의 `ENTRYPOINT`와 `CMD`가 모두 무시되고, Pod YAML의 `command`만 실행됩니다.
4. **Pod YAML에 `command`와 `args`를 모두 적은 경우**
   * 이미지 설정은 모두 무시되고, Pod YAML의 `command` + `args`가 실행됩니다.

---

## 3. YAML 작성 및 문법 정리

### 1) `args`만 전달하는 예시
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-green
spec:
  containers:
  - name: simple-webapp
    image: kodekloud/webapp-color
    args: ["--color=green"]
```

### 2) 셸 문법을 함께 실행해야 하는 경우
`&&`, `;`, `|`, `>`, 환경변수 치환 같은 셸 기능이 필요하면 `/bin/sh -c`로 감싸서 실행합니다.

```yaml
spec:
  containers:
  - name: busybox
    image: busybox
    command: ["/bin/sh", "-c"]
    args: ["echo hello && sleep 3600"]
```

### 3) 명령형으로 `command` / `args` 생성
```bash
# --command -- 뒤의 값은 spec.containers[].command로 들어감
kubectl run busybox --image=busybox --dry-run=client -o yaml --command -- sleep 1000

# --command 없이 -- 뒤에 적으면 spec.containers[].args로 들어감
kubectl run webapp-green --image=kodekloud/webapp-color --dry-run=client -o yaml -- --color=green
```

> 공식 문서: [Kubernetes Docs - Define a Command and Arguments for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)

---

## 4. `command` / `args` YAML 문법 기준

### 1) `[]` vs `-` 차이
`[]`와 `-`는 기능 차이가 없으며, 둘 다 **문자열 배열**을 작성하는 동일한 YAML 문법입니다.

```yaml
# 한 줄 배열 표기
args: ["--color", "green"]

# 여러 줄 하이픈 표기 (위와 100% 동일)
args:
- --color
- green
```

### 2) `""` 큰따옴표는 언제 쓰나요?
`command`와 `args`는 모든 항목이 **문자열**이어야 하므로, YAML이 다른 타입으로 오해할 수 있는 값에는 반드시 `""`를 붙입니다.

* **숫자처럼 보이는 값**: `"1000"`, `"3600"`처럼 따옴표로 감싸야 합니다. 따옴표 없이 `1000`만 쓰면 정수로 해석되어 에러가 납니다.
* **공백이나 특수기호가 포함된 명령**: `"echo hello && sleep 3600"`처럼 공백, `&&`, `;`, `|` 등이 들어갈 때 사용합니다.
* **`[]` 배열 내부**: `["python", "app.py"]`처럼 대괄호 안에 나열할 때는 각 항목에 `""`를 붙이는 것이 안전합니다.
* 반대로 여러 줄 하이픈 `-` 아래에 적는 단순 영단어(`- sleep`, `- --color`)는 `""`를 생략해도 문자열로 인식됩니다.

### 3) 띄어쓰기 분리 기준
셸에서 띄어쓰기로 구분되는 단어는 배열 요소도 각각 쪼개서 적어야 합니다. 단, `/bin/sh -c` 뒤의 전체 스크립트 문자열은 한 덩어리로 묶어 전달합니다.

```yaml
# 올바른 분리: --color 와 green 이 두 개의 인자일 때
args: ["--color", "green"]

# 잘못된 표기: 공백 포함 하나의 인자로 전달되어 오류 발생 가능
args: ["--color green"]

# = 로 붙어 있는 단일 인자인 경우
args: ["--color=green"]
```
