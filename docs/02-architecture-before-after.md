# 02 — Architecture: Before (AWS) and After (GCP)

## Before: AWS ECS Fargate

```mermaid
flowchart TD
    subgraph internet [Internet]
        Users[Users / Browsers]
    end

    subgraph edge [Edge Layer - AWS]
        WAF[AWS WAF]
        CF1[CloudFront\nprd-web]
        CF2[CloudFront\nai-edge prd]
        CF3[CloudFront\nimages prd]
    end

    subgraph alb [Load Balancers]
        ALB_PRD[prd-alb\nap-southeast-1]
        ALB_STG[stg-alb\nus-east-1]
        ALB_UAT[uat-alb\nus-east-1]
    end

    subgraph ecs [ECS Fargate Clusters - ap-southeast-1]
        subgraph b2b [app-b2b cluster\ncore services]
            LLMGW[llm-gateway\ngRPC LLM gateway]
            APIGW[api-gateway\nHTTP API gateway]
            AIOrch[ai-orchestrator\nAI orchestrator]
            Others1[... core services]
        end
        subgraph platform [platform cluster\nsupporting services]
            NotifSvc[notification-service\nemail/messaging]
            IntegSvc[integrations-service\nintegrations]
            Others2[... supporting services]
        end
        subgraph discovery [discovery cluster\ndata services]
            EnrichSvc[enrichment-service\ndata enrichment]
            Others3[... enrichment workers]
        end
    end

    subgraph data [Data Layer]
        RDS[(RDS MySQL\nmulti-AZ)]
        Redis[(ElastiCache Redis)]
        Neo4j[(Neo4j\nEC2 ASG)]
        CH_EC2[(ClickHouse\nEC2)]
        S3[(S3 Buckets\n12 buckets)]
    end

    subgraph kafka [Async Layer]
        Confluent[Confluent Cloud\nKafka - AWS hosted]
    end

    subgraph dns [DNS]
        R53[Route 53\nmultiple hosted zones]
    end

    Users --> R53 --> WAF
    WAF --> CF1 --> ALB_PRD
    WAF --> CF2 --> ALB_PRD
    WAF --> CF3 --> S3
    ALB_PRD --> b2b
    ALB_PRD --> platform
    ALB_PRD --> discovery
    ecs --> RDS
    ecs --> Redis
    ecs --> Neo4j
    ecs --> CH_EC2
    ecs --> Confluent
    ecs --> S3
```

---

## After: GCP GKE

```mermaid
flowchart TD
    subgraph internet [Internet]
        Users[Users / Browsers]
    end

    subgraph edge [Edge Layer - GCP]
        CloudArmor[Cloud Armor WAF]
        GW_PRD[GKE Gateway\nprd-platform-ip\ngke-l7-global-external-managed]
    end

    subgraph gke_prd [GKE Cluster - prj-acme-prd - asia-southeast1]
        subgraph ns_prd [prd-platform namespace]
            BillingSvc[billing-service]
            AuthSvc[auth-service]
            MessagingSvc[messaging-service]
            IntegrationSvc[integration-service]
            AnalyticsSvc[analytics-service]
            CH_GKE[clickhouse\nStatefulSet\npd-ssd 200GB]
            Others[... consolidated workloads]
        end
    end

    subgraph gitops [GitOps Layer]
        ArgoCD[ArgoCD\nargocd namespace]
        Repo[GitHub\niac-gcp repo\nmain branch]
        KSOPS[KSOPS Plugin\nSOPS decrypt]
    end

    subgraph data_gcp [Target GCP Data & Messaging Layer (Post Phase 2 Consolidation)]
        CloudSQL[(Cloud SQL\nMySQL)]
        Memorystore[(Memorystore\nValkey/Redis)]
        GCEGraph[(Neo4j\nself-hosted GCE)]
        MSAK[GCP MSAK\nManaged Kafka]
        GCS[(GCS Buckets)]
    end

    subgraph dns [DNS: GCP Cloud DNS]
        CDNS[Cloud DNS\nmigrated from Route 53]
    end

    Users --> CDNS --> CloudArmor --> GW_PRD
    GW_PRD --> ns_prd
    ArgoCD -- polls --> Repo
    ArgoCD -- decrypts via --> KSOPS
    ArgoCD -- applies --> gke_prd
    ns_prd --> CloudSQL
    ns_prd --> Memorystore
    ns_prd --> GCEGraph
    ns_prd --> MSAK
    ns_prd --> CH_GKE
    ns_prd --> GCS
```

---

## Component Mapping Table

| AWS Component                 | GCP Equivalent                           | Notes                                 |
| ----------------------------- | ---------------------------------------- | ------------------------------------- |
| ECS Fargate cluster           | GKE Autopilot namespace                  | No node management on Autopilot       |
| ECS service + task definition | Kubernetes Deployment                    | `deployment.yaml` per service         |
| ECS task JSON sprawl          | Kustomize base + overlays                | Single base, env-specific overlays    |
| ALB listener rules            | HTTPRoute per service                    | Gateway API host-based routing        |
| CloudFront                    | GKE Gateway + Cloud Armor                | L7 Global LB with cert map            |
| ACM certificate               | GKE Certificate Map                      | Google-managed certs                  |
| Route 53 DNS                  | Cloud DNS (Phase 2 cutover)              | GoDaddy stayed the registrar          |
| AWS Cloud Map                 | Kubernetes DNS                           | `svc.namespace.svc.cluster.local`     |
| SSM Parameter Store           | SOPS + Age (in Git)                      | Secrets encrypted, version-controlled |
| ecsTaskExecutionRole          | Workload Identity (KSA → GSA)            | Namespace-scoped, auto-rotating       |
| ECS Exec                      | `kubectl exec`                           | Same capability                       |
| CloudWatch Container Insights | Cloud Monitoring (GMP) / Datadog | OSS Prometheus/Grafana pattern in `gke-observability-stack` |
| Confluent Cloud (AWS)         | GCP MSAK (Phase 2 cutover)               | ~88% savings via 4h drain-and-repoint |
| ECR                           | Artifact Registry                        | Single repo, path-based               |
| Jenkins (with cluster access) | Jenkins CI + Cloud Build + ArgoCD GitOps | Jenkins scoped to CI builds only      |
| ClickHouse on EC2             | ClickHouse StatefulSet on GKE            | pd-ssd PVC, `reclaimPolicy: Retain`   |
| RDS / ElastiCache / S3 / Neo4j | Cloud SQL / Memorystore / GCS / GCE     | Migrated cleanly after Phase 1 bridges |
