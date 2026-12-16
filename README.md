# Kubernetes CKA Study & Lab Notes

KodeKloud CKA(Certified Kubernetes Administrator) 실습 랩과 핵심 개념을 **상위 구조 → 하위 YAML/CLI → 오답 포인트** 순으로 정리한 학습 저장소입니다.

## 커리큘럼별 정리 문서

| # | 주제 (KodeKloud Module) | 레슨 수 | 문서 |
| :--- | :--- | :---: | :--- |
| 01 | Core Concepts (PODs, ReplicaSet, Deployment, Namespace, Service, Imperative) | 6 | [01-Core-Concepts.md](./docs/01-Core-Concepts.md) |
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

## 오답 노트 & 모의고사
- [오답 및 취약 개념 로그 (Wrong_Answers_Log.md)](./Wrong_Answers_Log.md)
- [Mock Exam 1](./Kubernetes_Mock_1.md)
- [Mock Exam 2](./Kubernetes_Mock_2.md)
- [통합 원본 노트 아카이브 (Kubernetes_Study.md)](./Kubernetes_Study.md)

## 복습 기록 규칙
1. **다 맞춘 랩**: 해당 `docs/0X-*.md` 상단 체크리스트에 `[x]` 표시 후, 상위 개념 요약 + 핵심 CLI/YAML + 공식 문서 링크를 간결하게 보강합니다.
2. **틀리거나 헷갈린 문제**: `Wrong_Answers_Log.md`에 원인/해결 포인트를 남기고, 해당 `docs/0X-*.md`의 관련 개념을 보강합니다.
