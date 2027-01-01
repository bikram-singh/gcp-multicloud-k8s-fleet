<div align="center">

# ☸️ gcp-multicloud-k8s-fleet

### One Kubernetes Fleet Across GKE, EKS and AKS

### GKE fleet · Attached clusters · Config Sync · Cloud Deploy · External Secrets · Cloud Service Mesh

[![Terraform](https://img.shields.io/badge/Terraform--IaC-844FBA?logo=terraform&logoColor=white)](https://www.terraform.io)
[![Google Cloud](https://img.shields.io/badge/Google%20Cloud--GCP-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com)
[![AWS](https://img.shields.io/badge/AWS--Amazon-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com)
[![Azure](https://img.shields.io/badge/Azure--Microsoft-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Status](https://img.shields.io/badge/Status--Planned,%20not%20built%20yet-F59E0B)](#-status)

![One Kubernetes Fleet Across GKE, EKS and AKS](docs/images/architecture.png)

</div>

---

## 🚧 Status

**Planned, not built yet.** The design and plan are ready. The diagram will be updated as each phase is built.

---

## 🎯 What this project shows

Three clusters in three clouds are managed from one place. GCP holds the fleet, the Git-driven config, the release pipeline and the secrets, and every cluster is treated the same way.

- **One fleet.** GKE is native, EKS and AKS are attached through the Connect agent.
- **GitOps.** Config Sync pulls one Git repo and applies it to every cluster.
- **One release path.** Cloud Deploy rolls the same app out to all three.
- **One place for secrets.** Secret Manager is read by External Secrets in each cluster.
- **One mesh.** Cloud Service Mesh gives the clusters a shared trust domain.

---

## 🧭 Architecture

The diagram above is the planned design. The flow, step by step:

1. A change is pushed to the GitHub repo and GitHub Actions builds the image into Artifact Registry.
2. Config Sync in each cluster pulls the manifests from Git and applies them.
3. Cloud Deploy creates a release and rolls it out to each cluster through the Connect gateway.
4. External Secrets reads secrets from Secret Manager, so no secret is stored in Git.
5. Cloud Service Mesh connects the sample app across the clusters with mutual TLS.

> The diagram is a first version. It will be updated as each phase is built and tested.

---

## 🗺️ Build plan

| # | Phase | Effort | Done |
|---|---|---|---|
| 0 | Project, billing, Terraform, GitHub Actions with OIDC | 0.5 day | ⬜ |
| 1 | GKE cluster and fleet | 0.5 day | ⬜ |
| 2 | EKS and AKS clusters, attach to the fleet | 1 day | ⬜ |
| 3 | Config Sync with a shared Git repo | 0.5 day | ⬜ |
| 4 | Cloud Deploy to all three | 1 day | ⬜ |
| 5 | External Secrets with Secret Manager | 0.5 day | ⬜ |
| 6 | Service mesh and docs | 1 day | ⬜ |

Total: about 5 days of build plus documentation. Each phase ends with a check and screenshots.

---

## 📁 Repository structure

Planned layout. Folders appear as each phase is built.

```text
gcp-multicloud-k8s-fleet/
├── README.md
├── HANDOFF.md
├── .github/
│   └── workflows/        Terraform plan and apply, one per cloud
├── terraform/
│   ├── gcp/          project, GKE, fleet, Secret Manager, Cloud Deploy
│   ├── aws/          VPC and EKS
│   └── azure/        VNet and AKS
├── fleet-config/         manifests and Helm charts that Config Sync applies
├── scripts/              checks and tests
└── docs/
    ├── images/           architecture.svg, architecture.png
    ├── runbooks/         one short runbook per phase
    └── snapshots/
        ├── aws/
        ├── azure/
        └── gcp/
```

---

## 💰 Cost and cleanup

Three managed clusters cost money while they run, so this is the most expensive of the labs (roughly tens of dollars per day with all three up, an estimate to check). Build it in one or two days and destroy it each evening with `terraform destroy`. The Azure trial credit usually ends 30 days after sign-up, so start early. Costs below are estimates to check with the pricing calculators.

---

## 📚 More

- [HANDOFF.md](HANDOFF.md): the agreed plan, constraints and open decisions for this project
- Medium article: to be written after the build
- Screenshots are kept in `docs/snapshots/` in one folder per cloud
