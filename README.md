# Obelisk infrastructure milestones

Each milestone documents its goal, the files that implement it, how to operate it, and how to verify completion. See [oblk-infra](https://github.com/cojuny/oblk-infra) for provisioning and [oblk-gitops](https://github.com/cojuny/oblk-gitops) for Kubernetes desired state.

| Milestone | Scope | Status |
| --- | --- | --- |
| [01 — Aorus KVM and Kubernetes](milestones/01-kvm-and-kubernetes.md) | Verify the KVM host, provision three VMs, and bootstrap Kubernetes | Complete |
| [02 — Database VM Foundation](milestones/02-database-vm-foundation.md) | Provision and verify the dedicated MariaDB guest on Aorus | In progress |
| [03 — Power lifecycle and host reliability](milestones/03-power-lifecycle-and-host-reliability.md) | Graceful shutdown, automatic cold start, and initial etcd backups | Complete |
| 04 — Kubernetes platform foundation | Storage, MetalLB, ingress, and private TLS | Planned |
| 05 — AWS foundation | IAM, S3, ECR, KMS, and budget alerts | Planned |
| 06 — Database, secrets, and GitOps | MariaDB service and backups, Vault, and Argo CD | Planned |
| 07 — Desktop delivery platform | Desktop CI, image builds, scanning, publishing, and GitOps promotion | Planned |
| 08 — Application MVP and access | Authentication, trade journal, screenshot storage, and application ingress | Planned |
| 09 — Observability and recovery validation | Monitoring, rollbacks, restore drills, and independent cold starts | Planned |

## Appendices

| Document | Scope |
| --- | --- |
| [A — KVM snapshots, full VM backups, and project recovery backups](appendices/backup-and-restore-lab.md) | Learning procedures for three backup levels, verification, isolated recovery, and evidence recording |
