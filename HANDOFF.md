# Handoff: Multi-Cloud Kubernetes Fleet (GKE + EKS + AKS) — start of new chat

Paste or attach this file at the start of a new chat. Nothing has been built yet; this is the agreed direction and the open decisions.

## 1. Who and context

- Bikram, GCP Infrastructure and DevOps Lead at Wipro, Gurgaon. Builds hands-on GCP projects, each with a GitHub repo, a Word guide and a Medium article.
- Local repos live under `D:\DevOps\1_Bikram\GitHub-Repos-Final\<repo>`. Zips are kept in the repo root; PowerShell commands must assume the zip is there.
- GitHub user: `bikram-singh`. Domain: `gcpcloudhub.in` (DNS in Cloud DNS).
- Has free-tier AWS and Azure accounts (created around 25 Dec 2026) plus a GCP organization.
- Finished: AWS to GCP migration, multi-cloud DNS hub, HA VPN to Azure with BGP, NCC lab, Anthos fleet lab on GCP only (`gcp-anthos-fleet`, project deleted, so that project ID cannot be reused).
- In progress in parallel: Azure to GCP migration, and the multi-cloud FinOps dashboard.

## 2. Hard constraints

- Do not touch the AgentOps projects (`gcp-agentops-platform-1`, `gcp-agentops-sandbox-1`, platform SVC 1). Never delete them or unlink billing. The AgentOps URLs must stay live.
- Billing account allows only a limited number of linked GCP projects. All slots are in use. See section 5 for how to get one.
- Do not use the AWS management account. Keep the AWS account itself after the project.
- Everything built must be destroyed when done (Terraform destroy), ideally every evening.
- Keyless auth: Workload Identity Federation for GitHub Actions, no long-lived keys.
- Ask before anything expensive or irreversible. Create nothing until the plan is agreed.

## 3. How Bikram wants to be helped

- Step by step, one step at a time, with terms explained (he is newer to AWS and Azure).
- Console work: numbered steps with exactly where to click, plus the arrow click path (for example Subscriptions → Settings → Properties).
- Commands: one single combined block, one command per line, labelled with which terminal it is for. Interactive prompts in their own block. No `gcloud auth login` every time.
- If a block depends on a file or zip, send the file first and tell him to save it in the repo root.
- Keep a running Word guide (local, git-ignored, never in the repo or zips), updated at every step without being reminded: plain SOP style, short why, numbered clicks, a check.
- Screenshots go under `docs/snapshots/<aws|azure|gcp>`, originals, unedited. Drop wrong or irrelevant ones.
- Show a preview before any visual or design change to a dashboard.
- Medium article: both `.md` and `.html`, emoji, architecture diagram, ASCII diagram, real service logos. Icon folders: `GCP-svg-icons`, `AWS-svg-icons`, `Azure-svg-icons` under `D:\DevOps\1_Bikram\`.
- Wants each project finished in 3 to 4 days maximum.

## 4. Project: Multi-Cloud Kubernetes Fleet

Goal: manage three clusters (GKE, EKS, AKS) as one fleet from GCP, and show enterprise practices on top: GitOps, central secrets, service mesh and progressive delivery.

Suggested names (confirm with Bikram):

- Repo: `gcp-multicloud-k8s-fleet`
- GCP project: `multicloud-k8s-fleet` (check the ID is free; add a suffix if not)
- Medium title: "One Control Plane for Three Clouds: GitOps, Secrets, Service Mesh and Canary Releases Across GKE, EKS and AKS"

### Phases, effort and difficulty

| Phase | What | Effort | Difficulty |
|---|---|---|---|
| 0 | Terraform the 3 small clusters, attach EKS and AKS to the GCP fleet (GKE attached clusters, Connect gateway) | 1 day | Medium |
| 1 | GitOps: Config Sync (or Argo CD) pushes the same app and Policy Controller guardrails from one Git repo to all three | 1 day | Medium |
| 2 | Central secrets: External Secrets Operator syncs Secret Manager into EKS and AKS pods using Workload Identity Federation, no secrets in Git | 0.5 to 1 day | Medium |
| 3 | CI/CD: GitHub Actions builds once, Cloud Deploy releases to the three clusters as GKE attached-cluster targets with canary and rollback | 1 day | Medium to high |
| 4 (stretch) | Service mesh: Cloud Service Mesh (in-cluster control plane on attached clusters), mTLS, cross-cluster calls | 1.5 to 2 days | High |
| Docs | Word guide kept live, README, architecture diagram, Medium article | about 1 day, spread across phases | — |

Total: about 5 to 6 working days with the mesh, about 4 days without it. To fit his 3 to 4 day limit, build phases 0 to 3 first and treat the mesh as an optional second article.

### Rough cost (estimate, recheck with the pricing calculators)

- EKS control plane about $0.10 per hour, not covered by the always-free tier. It is paid from the new-account credits.
- AKS control plane is free on the Free tier. AKS nodes, EKS nodes and GKE nodes: two small nodes each.
- GKE Enterprise / fleet features on attached clusters are billed per vCPU per hour (roughly $0.008; verify the current price and any free trial).
- Left running: roughly $8 to $12 per day in total. Destroying every evening and rebuilding with Terraform brings it down to a few dollars per day.
- Avoid a NAT gateway on AWS (use public subnets for the lab) to save about $1 per day.

### Things to verify at the start

- Azure Free Trial subscriptions usually have a low vCPU quota per region. Check that two small AKS nodes fit.
- Azure trial credit normally lasts 30 days from sign-up. If the account was created on 25 Dec 2026, it runs out around 24 Jan 2027, so Azure-heavy work should happen before that.
- AWS: check Billing and Cost Management → Credits for the remaining balance and expiry.
- Confirm Cloud Service Mesh support level on attached EKS and AKS before starting phase 4.

## 5. The GCP project slot problem

The billing account is at its project limit. Options, best first:

1. Finish the Azure to GCP migration, then delete `azure-to-gcp-mig` and unlink its billing (as was done with `aws-to-gcp-mig`). That frees one slot. This also keeps the fleet project after the migration, in sequence.
2. Submit another billing project-quota increase request (Google approved the previous one the same day).
3. Last resort: a new GCP account with a free trial credit.

Do not use the AgentOps projects for this lab.

## 6. Other options considered (for the same free AWS and Azure credits)

### B. GCP as a transit hub between AWS and Azure (recommended as the next project)

- Idea: GCP acts as the central junction. AWS and Azure each connect to GCP with HA VPN and BGP. A Network Connectivity Center hub with the two VPN tunnels as spokes and site-to-site data transfer enabled lets AWS and Azure reach each other through Google's network, so there is no direct AWS to Azure VPN.
- Effort: 2 to 3 days. Builds on the existing HA VPN to Azure and NCC labs. Cost: VPN gateways and tunnels only while the lab is up (Azure VpnGw1 about $0.19 per hour, AWS VPN about $0.05 per hour per connection), plus tiny test VMs.
- Suggested names: repo `gcp-multicloud-transit-hub`, project `gcp-transit-hub`, article "GCP as the Transit Hub: Connecting AWS and Azure Through Network Connectivity Center".
- Proof: a VM in AWS pings and curls a VM in Azure over private IPs, with the route path shown through GCP. Failover test by dropping one tunnel.

### C. Private Service Connect across clouds

- Publish a GCP service privately and reach it from AWS and Azure over the VPN. Nice, but narrower and small as a standalone project. Better as a chapter added to project B.

### D. Backup and DR to GCP

- Back up AWS and Azure VMs and databases into GCP with Backup and DR Service. Relevant enterprise topic, but the service is paid per protected data and there is less of a "build" to show. Lowest priority for a credit-limited lab.

## 7. Recommended order

1. Finish Azure to GCP migration (in progress).
2. Multi-cloud FinOps dashboard (in progress).
3. Transit hub (2 to 3 days) and the Kubernetes fleet phases 0 to 3 (about 4 days). Both use the Azure credit, so start them before it expires.

## 8. Open decisions for the new chat

- Confirm the repo, project and article names above.
- Confirm Config Sync or Argo CD for GitOps (Config Sync is the GCP-native choice; Argo CD is the one interviewers know best; could show both).
- Decide whether the service mesh phase is in or out.
- Confirm which GCP project slot will be used (section 5).
- Then write the full plan (architecture, IP plan, order of steps, cost safeguards) and wait for his approval before creating anything.

## Pipeline (how we proceed)

| # | Project (repo) | Status | Azure-credit heavy? |
|---|---|---|---|
| 1 | Azure to GCP migration (`azure-to-gcp-migration`) | In progress | Yes |
| 2 | Multi-cloud FinOps dashboard (`gcp-multicloud-finops`) | In progress | No |
| 3 | GCP as a transit hub (`gcp-multicloud-transit-hub`) | Queued | Yes (Azure VPN gateway) |
| 4 | Multi-cloud Kubernetes fleet (`gcp-multicloud-k8s-fleet`) | Queued | Yes (AKS) |
| 5 | Multi-cloud DR and failover (`gcp-multicloud-dr-failover`) | Queued | Yes |
| 6 | Messaging bridge (`gcp-multicloud-messaging-bridge`) | Queued | Yes (Service Bus) |
| 7 | Single identity (`gcp-multicloud-identity-federation`) | Queued | Light |
| 8 | Security log lake (`gcp-multicloud-security-lake`) | Queued | Light |
| 9 | Observability (`gcp-multicloud-observability`) | Queued | Light |
| 10 | Gemini gateway (`gcp-multicloud-gemini-gateway`) | Queued | No |
| 11 | Database CDC to BigQuery (`gcp-multicloud-cdc-bigquery`) | Queued | No (AWS RDS) |
| 12 | Policy-as-code (`multicloud-policy-as-code`) | Queued | No |

Order rule: Azure-credit-heavy projects first (the Azure trial credit usually ends 30 days after sign-up; if the account was created on 25 Dec 2026, that is about 24 Jan 2027). AWS and GCP-only projects come after. Realistically 4 to 6 of these will fit in the time; do them one at a time.
