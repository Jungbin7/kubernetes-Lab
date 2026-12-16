# Kubernetes CKA Reference & Study Docs

Kubernetes 핵심 개념, 리소스 구조, 실전 YAML/CLI 레퍼런스를 **공식 문서(Official Docs) 스타일**로 체계화한 학습 저장소입니다.  
각 단원은 **상위 아키텍처 개념 → 핵심 오브젝트 및 YAML 명세 → `kubectl` 레퍼런스 → 공식 문서 링크** 순으로 정리됩니다.

## 커리큘럼별 레퍼런스

| # | 주제 (Module) | 레슨 수 | 문서 |
| :--- | :--- | :---: | :--- |
| 01 | Core Concepts (PODs, ReplicaSet, Deployment, Namespace, Service, Imperative) | 6 | [01-Core-Concepts/](./docs/01-Core-Concepts/) (`01-Pods`, `02-ReplicaSets`, `03-Deployments`, `04-Namespaces`, `05-Services`) |
| 02 | Scheduling (Manual, Labels, Taints/Tolerations, Affinity, DaemonSet, Static Pod, Priority, Admission) | 11 | [02-Scheduling.md](./docs/02-Scheduling.md) |
| 03 | Logging and Monitoring (Cluster Components, Application Logs) | 2 | [03-Logging-Monitoring.md](./docs/03-Logging-Monitoring.md) |
| 04 | Application Lifecycle Management (Rolling Update, Command/Args, Env/Secret, Multi-Container, Scaling/HPA/VPA) | 10 | [04-App-Lifecycle.md](./docs/04-App-Lifecycle.md) |
| 05 | Cluster Maintenance (OS/Cluster Upgrade, ETCD Backup & Restore) | 3 | [05-Cluster-Maintenance.md](./docs/05-Cluster-Maintenance.md) |
| 06 | Security (Certificates, KubeConfig, RBAC, ServiceAccount, ImagePullSecrets, SecurityContext, NetworkPolicy, CRD) | 10 | [06-Security.md](./docs/06-Security.md) |
| 07 | Storage (CSI Volume Expansion, PV/PVC, StorageClass) | 3 | [07-Storage.md](./docs/07-Storage.md) |
| 08 | Networking (Explore, CNI, Service Networking, CoreDNS, Ingress 1 & 2, Gateway API) | 8 | [08-Networking.md](./docs/08-Networking.md) |
| 09 | Install Kubernetes the kubeadm way | 1 | [09-Kubeadm-Install.md](./docs/09-Kubeadm-Install.md) |
| 10 | Helm & Kustomize Basics (Helm 3 + Kustomize 5) | 8 | [10-Helm-Kustomize.md](./docs/10-Helm-Kustomize.md) |
| 11 | Troubleshooting & Other Topics (App/ControlPlane/Worker/Network Failure, JSONPath) | 5 | [11-Troubleshooting-JSONPath.md](./docs/11-Troubleshooting-JSONPath.md) |

## 모의고사 및 아카이브
- [Mock Exam 1](./Kubernetes_Mock_1.md)
- [Mock Exam 2](./Kubernetes_Mock_2.md)
- [통합 원본 노트 아카이브 (Kubernetes_Study.md)](./Kubernetes_Study.md)

## 문서 작성 원칙
1. **상위 → 하위 개념 구조**: 개별 문제 풀이나 오답 나열이 아니라, 개념의 존재 이유와 상위·하위 리소스 관계를 공식 문서처럼 서술합니다.
2. **검증된 YAML & CLI**: 실전에서 바로 참고할 수 있는 표준 매니페스트와 `kubectl` 명령어, 핵심 주의사항을 함께 기록합니다.
3. **공식 문서 연결**: 각 주제마다 Kubernetes 공식 레퍼런스 링크를 포함합니다.
