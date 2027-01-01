# gcp-multicloud-k8s-fleet

One control plane for three clouds: manage **GKE (GCP)**, **EKS (AWS)** and **AKS (Azure)** as a single fleet from GCP, and layer enterprise practices on top: GitOps, central secrets, and progressive delivery (canary + rollback).

> **Status: planning.** Nothing is built yet. Names marked `<placeholder>` will be confirmed before anything is created. This README is updated after every phase.

---

## 1. Goal

Show how one team can run Kubernetes on three clouds with **one** way to:

- see and reach every cluster (fleet + Connect gateway)
- deploy the same app and guardrails everywhere (GitOps + Policy Controller)
- handle secrets without putting them in Git (External Secrets + Secret Manager)
- release safely to all clusters (GitHub Actions + Cloud Deploy, canary and rollback)

Optional stretch: service mesh (Cloud Service Mesh, mTLS, cross-cluster calls) as a separate article.

## 2. Architecture (high level)

![Architecture: GCP Multi-Cloud Kubernetes Fleet](docs/architecture/architecture.png)

Editable source: [`docs/architecture/architecture.svg`](docs/architecture/architecture.svg). The diagram is a first draft and will be updated as names, regions and services are confirmed.

<details>
<summary>Text version</summary>

```
                         GitHub (bikram-singh)
              code + Terraform + GitOps manifests + Actions
                                  |
                 Workload Identity Federation (keyless)
                                  |
                                  v
   +-----------------------------------------------------------+
   |                  GCP  (control plane)                      |
   |  Fleet (GKE Enterprise)   Connect gateway                  |
   |  Config Sync + Policy Controller                           |
   |  Secret Manager           Cloud Deploy                     |
   |  Artifact Registry        Cloud Monitoring / Logging       |
   +--------+-------------------------+-------------------------+
            |                         |                         |
            v                         v                         v
   +----------------+       +------------------+      +------------------+
   |  GKE (GCP)     |       |  EKS (AWS)       |      |  AKS (Azure)     |
   |  member        |       |  attached        |      |  attached        |
   |  2 small nodes |       |  2 small nodes   |      |  2 small nodes   |
   +----------------+       +------------------+      +------------------+
```


</details>

## 3. Phases

| Phase | What | Effort | Difficulty |
|---|---|---|---|
| 0 | Terraform the three small clusters; attach EKS and AKS to the GCP fleet (Connect gateway) | 1 day | Medium |
| 1 | GitOps: Config Sync (Argo CD optional) pushes the same app and Policy Controller guardrails from one Git repo to all three | 1 day | Medium |
| 2 | Central secrets: External Secrets Operator syncs Secret Manager into EKS and AKS pods using Workload Identity Federation | 0.5 to 1 day | Medium |
| 3 | CI/CD: GitHub Actions builds once; Cloud Deploy releases to the three clusters with canary and rollback | 1 day | Medium to high |
| 4 (stretch) | Service mesh: Cloud Service Mesh, mTLS, cross-cluster calls | 1.5 to 2 days | High |
| Docs | README, architecture diagram, Medium article | spread across phases | - |

Target: phases 0 to 3 in 3 to 4 days. The mesh is optional and can become a second article.

## 4. Names (placeholders, to be confirmed)

| Item | Placeholder |
|---|---|
| GitHub repo | `gcp-multicloud-k8s-fleet` (created) |
| GCP project ID | `<mcf-k8s-fleet-xxxx>` (check it is free; add a suffix if not) |
| Region (GCP / AWS / Azure) | `<asia-south1>` / `<ap-south-1>` / `<centralindia>` (to confirm against quotas) |
| Fleet name | `<multicloud-fleet>` |
| Clusters | `gke-fleet-01`, `eks-fleet-01`, `aks-fleet-01` |
| Domain | `gcpcloudhub.in` (Cloud DNS) |

## 5. Ground rules

- **Keyless auth:** Workload Identity Federation for GitHub Actions. No long-lived keys.
- **Everything is destroyed when done** (`terraform destroy`), ideally every evening, and rebuilt from code.
- **No NAT gateway on AWS** for the lab (public subnets) to save cost.
- **Do not use the AWS management account** for the lab.
- **Existing projects are never touched** (including the AgentOps projects).
- Nothing expensive or irreversible is created before the plan is approved.

## 6. Cost safeguards (estimates, re-check with pricing calculators)

- EKS control plane is about $0.10 per hour and is paid from the new-account credits.
- AKS control plane is free on the Free tier.
- GKE Enterprise / fleet features on attached clusters are billed per vCPU per hour (verify the current price and any trial).
- Left running, roughly $8 to $12 per day in total. Destroying every evening brings it down to a few dollars per day.
- Budget alerts on all three clouds before the first resource is created.

## 7. Before we start (checklist)

- [ ] Names and regions confirmed
- [ ] GCP project slot available on the billing account
- [ ] AWS credit balance and expiry checked (Billing and Cost Management, Credits)
- [ ] Azure credit and expiry checked; vCPU quota fits 2 small AKS nodes
- [ ] Budget alerts created (GCP, AWS, Azure)
- [ ] Workload Identity Federation for GitHub Actions planned
- [ ] Decision: Config Sync only, or Config Sync + Argo CD
- [ ] Decision: service mesh in or out

## 8. Repository layout

```
.
|-- terraform/
|   |-- gcp/        GCP project services, fleet, GKE, WIF, Secret Manager
|   |-- aws/        VPC (public subnets), EKS
|   `-- azure/      Resource group, AKS
|-- gitops/
|   |-- base/       Shared app + Policy Controller constraints
|   `-- clusters/   Per-cluster overlays
|-- k8s/app/        Sample application
|-- scripts/        Helper and teardown scripts
|-- docs/
|   |-- architecture/   Diagrams
|   `-- snapshots/      Screenshots (aws, azure, gcp), original and unedited
`-- .github/workflows/  CI/CD pipelines
```

## 9. How we work

1. One step at a time. Every step is recorded in a private step-by-step guide kept locally (not in Git).
2. Console work is written as numbered clicks plus the click path.
3. Commands are given as one combined block, one command per line.
4. Screenshots are kept unedited under `docs/snapshots/<cloud>`.
5. This README is updated at the end of each phase.

## 10. Progress

| Phase | Status |
|---|---|
| Planning | In progress |
| 0 - Clusters and fleet | Not started |
| 1 - GitOps and policy | Not started |
| 2 - Central secrets | Not started |
| 3 - CI/CD and canary | Not started |
| 4 - Service mesh (optional) | Not decided |
| Medium article | Not started |

## 11. Teardown

A single teardown script (destroy order: workloads, fleet memberships, clusters, networks) will live in `scripts/` and is run at the end of every session.

---

Author: Bikram Singh ([bikram-singh](https://github.com/bikram-singh))
