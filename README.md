# Kubernetes Study & Reference

쿠버네티스의 핵심 개념, 리소스 구조, YAML 명세 및 `kubectl` 명령어를 체계적으로 정리한 학습 기록 저장소입니다.  
각 단원은 **핵심 개념 → 오브젝트 및 YAML 명세 → `kubectl` 명령어** 순으로 정리되어 있습니다.

## 주제별 정리

| # | 주제 | 구성 | 문서 |
| :--- | :--- | :---: | :--- |
| 01 | Core Concepts (PODs, ReplicaSet, Deployment, Namespace, Service, Imperative) | 6 | [01-Core-Concepts/](./docs/01-Core-Concepts/) (`01-Pods` ~ `06-Imperative-Commands`) |
| 02 | Scheduling (Manual, Labels, Taints/Tolerations, Affinity, DaemonSet, Static Pod, Priority, Admission) | 11 | [02-Scheduling/](./docs/02-Scheduling/) (`01-Manual-Scheduling` ~ `10-Admission-Controllers`) |
| 03 | Logging and Monitoring (Cluster Components, Application Logs) | 2 | [03-Logging-Monitoring/](./docs/03-Logging-Monitoring/) (`01-Monitor-Cluster-Components`, `02-Managing-Application-Logs`) |
| 04 | Application Lifecycle Management (Rolling Update, Command/Args, Env/Secret, Multi-Container, Scaling/HPA/VPA) | 10 | [04-App-Lifecycle/](./docs/04-App-Lifecycle/) (`01-Rolling-Updates-and-Rollbacks` ~ `09-VPA`) |
| 05 | Cluster Maintenance (OS/Cluster Upgrade, ETCD Backup & Restore) | 3 | [05-Cluster-Maintenance.md](./docs/05-Cluster-Maintenance.md) |
| 06 | Security (Certificates, KubeConfig, RBAC, ServiceAccount, ImagePullSecrets, SecurityContext, NetworkPolicy, CRD) | 10 | [06-Security/](./docs/06-Security/) (`01-View-Certificate-Details` ~ `03-KubeConfig`) |
| 07 | Storage (CSI Volume Expansion, PV/PVC, StorageClass) | 3 | [07-Storage.md](./docs/07-Storage.md) |
| 08 | Networking (Explore, CNI, Service Networking, CoreDNS, Ingress 1 & 2, Gateway API) | 8 | [08-Networking.md](./docs/08-Networking.md) |
| 09 | Install Kubernetes the kubeadm way | 1 | [09-Kubeadm-Install.md](./docs/09-Kubeadm-Install.md) |
| 10 | Helm & Kustomize Basics (Helm 3 + Kustomize 5) | 8 | [10-Helm-Kustomize.md](./docs/10-Helm-Kustomize.md) |
| 11 | Troubleshooting & Other Topics (App/ControlPlane/Worker/Network Failure, JSONPath) | 5 | [11-Troubleshooting-JSONPath.md](./docs/11-Troubleshooting-JSONPath.md) |

## 종합 아카이브
- [시나리오 1](./Kubernetes_Mock_1.md)
- [시나리오 2](./Kubernetes_Mock_2.md)
- [통합 원본 노트 아카이브](./Kubernetes_Study.md)

## 정리 원칙
1. **상위 → 하위 개념 구조**: 각 리소스의 역할과 상위·하위 관계를 중심으로 서술합니다.
2. **YAML & CLI 명세**: 표준 매니페스트와 `kubectl` 명령어, 주요 주의사항을 함께 기록합니다.
3. **참고 링크**: 각 주제마다 관련 참고 문서 링크를 포함합니다.
