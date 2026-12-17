# AWS to GCP Migration Playbook
> Production migration guide: Multi-service AWS ECS Fargate platform → GKE Autopilot workloads with full GitOps via ArgoCD, followed by DNS (Cloud DNS) and messaging (GCP MSAK) consolidation.

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white) ![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)

A comprehensive guide to migrating a production multi-service B2B SaaS platform from **AWS ECS Fargate** to **Google Kubernetes Engine (GKE)** with full GitOps via ArgoCD, including follow-on Cloud DNS and GCP Managed Service for Apache Kafka (MSAK) consolidation.

---

## What We Migrated

| Layer | Before (AWS) | After (GCP) |
|-------|-------------|-------------|
| Compute | ECS Fargate + Fargate Spot | GKE Autopilot + Spot Pods |
| Container Registry | ECR (per-service lifecycle) | Artifact Registry |
| Networking | ALB + CloudFront + Route 53 | GKE Gateway API (L7 Global LB) + Cloud Armor |
| DNS | Route 53 (multiple hosted zones) | Cloud DNS (via Phase 1 Route 53 bridge; GoDaddy registrar unchanged) |
| GitOps | ECS task JSON + manual `apply.sh` | ArgoCD ApplicationSet (fully automated) |
| Secrets | AWS SSM Parameter Store | SOPS + Age (encrypted in Git) |
| IAM | ecsTaskExecutionRole (managed policies) | Workload Identity (SA per namespace) |
| Service Mesh | Cloud Map (AWS service discovery) | GKE native DNS + Gateway HTTPRoutes |
| Observability | CloudWatch Container Insights | Cloud Monitoring (GMP) / Datadog (OSS LGTM blueprint in `gke-observability-stack`) |
| Kafka | Confluent Cloud on AWS | GCP MSAK (via Phase 1 Confluent bridge; ~88% cost cut) |
| Databases & Storage | RDS MySQL, ElastiCache, S3, Neo4j (EC2) | Cloud SQL, Memorystore, GCS, Neo4j (GCE) |
| OLAP | ClickHouse (self-managed) | ClickHouse StatefulSet on GKE (`pd-ssd`) |

**Scale:** Multi-service ECS Fargate estate consolidated onto GKE Autopilot across 3 environments (stg/uat/prd).

---

## Why We Migrated

See [docs/01-why-we-migrated.md](docs/01-why-we-migrated.md) for the full decision log.

**Short version:**
- ECS task JSON sprawl: managing per-service task definition JSONs + `apply.sh` across 3 environments was error-prone
- No GitOps: deployments required SSH + manual script runs; no automated drift detection
- Cost: GKE Autopilot's bin-packing + preemptible nodes cut compute cost further vs Fargate Spot
- Developer experience: `kubectl` + ArgoCD UI is faster feedback vs ECS console

---

## Architecture

### Before (AWS)

```mermaid
flowchart TD
    subgraph edge [Edge Layer]
        WAF[AWS WAF]
        CF[CloudFront]
        ALB[Application LB]
    end

    subgraph compute [ECS Fargate Clusters]
        B2B[app-b2b cluster\ncore services]
        Platform[platform cluster\nsupporting services]
        Discovery[discovery cluster\nenrichment services]
    end

    subgraph data [Data Layer]
        RDS[(RDS MySQL)]
        Redis[(ElastiCache Redis)]
        Neo4j[(Neo4j EC2 ASG)]
        CH[(ClickHouse EC2)]
        S3[(S3 Buckets)]
    end

    subgraph messaging [Async]
        Confluent[Confluent Cloud Kafka]
    end

    WAF --> CF --> ALB --> compute
    compute --> data
    compute --> Confluent
    compute --> S3
```

### After (GCP)

```mermaid
flowchart TD
    CloudDNS[Cloud DNS\nmigrated from Route 53]

    subgraph edge [Edge Layer]
        CloudArmor[Cloud Armor WAF]
        GW[GKE Gateway API\nL7 Global LB]
    end

    subgraph gke [GKE Cluster]
        subgraph prd [prd-platform namespace]
            Apps[Consolidated Workloads\nDeployments + StatefulSets]
            CH[ClickHouse StatefulSet\npd-ssd PVC]
        end
        ArgoCD[ArgoCD\nGitOps Controller]
    end

    subgraph gitops [GitOps]
        Repo[GitHub\niac-gcp repo]
        KSOPS[KSOPS Plugin\nSOPS decrypt]
    end

    subgraph data [Consolidated GCP Data & Messaging]
        CloudSQL[(Cloud SQL\nMySQL)]
        Memorystore[(Memorystore\nValkey/Redis)]
        GCEGraph[(Neo4j\nself-hosted GCE)]
        MSAK[GCP MSAK\nManaged Kafka]
        GCS[(GCS Buckets)]
    end

    CloudDNS --> CloudArmor --> GW --> Apps
    ArgoCD -- watches --> Repo
    ArgoCD -- decrypts via --> KSOPS
    ArgoCD -- deploys to --> gke
    Apps --> CloudSQL
    Apps --> Memorystore
    Apps --> GCEGraph
    Apps --> MSAK
    Apps --> CH
    Apps --> GCS
```

> **Phased Cutover Note:** Phase 1 moved compute (`ECS → GKE`) and `ClickHouse` first while retaining Route 53, Confluent Cloud, RDS, ElastiCache, S3 and Neo4j temporarily as AWS bridges. Phase 2 consolidated DNS (`Cloud DNS`), messaging (`GCP MSAK`, ~88% savings) and data/storage (`Cloud SQL`, `Memorystore`, `GCS`, `Neo4j GCE`) onto GCP (see [Data Layer](docs/05-data-layer.md) and [Kafka](docs/06-kafka-confluent.md)).

---

## Docs

| # | Document | Contents |
|---|----------|----------|
| 01 | [Why We Migrated](docs/01-why-we-migrated.md) | Decision log, alternatives considered |
| 02 | [Architecture Before & After](docs/02-architecture-before-after.md) | Detailed diagrams, component mapping |
| 03 | [IAM Mapping](docs/03-iam-mapping.md) | ecsTaskExecutionRole → GCP Workload Identity |
| 04 | [Networking](docs/04-networking.md) | ALB + CloudFront → GKE Gateway API |
| 05 | [Data Layer](docs/05-data-layer.md) | Phase 1 AWS bridges → Phase 2 GCP consolidation |
| 06 | [Kafka: Confluent → MSAK](docs/06-kafka-confluent.md) | Phase 1 AWS retention & Phase 2 zero-message-loss MSAK cutover (~88% cost cut) |
| 07 | [GitOps with ArgoCD](docs/07-gitops-argocd.md) | ApplicationSet, KSOPS, sync waves |
| 08 | [Observability](docs/08-observability.md) | CloudWatch → Prometheus stack plan |
| 09 | [What Broke](docs/09-what-broke.md) | Real issues hit + how they were fixed |
| 10 | [Cost Impact](docs/10-cost-impact.md) | Before/after cost breakdown |

## Examples

Sanitized Terraform and Kubernetes manifests from the real migration:

- [`examples/aws-ecs-cluster.tf`](examples/aws-ecs-cluster.tf) — ECS cluster with Fargate Spot
- [`examples/aws-ecs-service.tf`](examples/aws-ecs-service.tf) — ECS service pattern
- [`examples/gcp-deployment.yaml`](examples/gcp-deployment.yaml) — GKE Deployment equivalent
- [`examples/gcp-applicationset.yaml`](examples/gcp-applicationset.yaml) — ArgoCD ApplicationSet
- [`examples/gcp-gateway.yaml`](examples/gcp-gateway.yaml) — GKE Gateway API
- [`examples/iam-comparison.md`](examples/iam-comparison.md) — AWS IAM vs GCP Workload Identity side-by-side

---

## Repository Structure

```
aws-to-gcp-migration-playbook/
├── README.md
├── docs/
│   ├── 01-why-we-migrated.md
│   ├── 02-architecture-before-after.md
│   ├── 03-iam-mapping.md
│   ├── 04-networking.md
│   ├── 05-data-layer.md
│   ├── 06-kafka-confluent.md
│   ├── 07-gitops-argocd.md
│   ├── 08-observability.md
│   ├── 09-what-broke.md
│   └── 10-cost-impact.md
├── diagrams/
│   ├── before-aws.md
│   ├── after-gcp.md
│   └── migration-timeline.md
└── examples/
    ├── aws-ecs-cluster.tf
    ├── aws-ecs-service.tf
    ├── gcp-deployment.yaml
    ├── gcp-applicationset.yaml
    ├── gcp-gateway.yaml
    └── iam-comparison.md
```

## Author

**Pranav Bansal** — AI Infrastructure & SRE Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/okpranavbansal)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/okpranavbansal)