# After: Target GCP Architecture (Post Phase 2 Consolidation)

```mermaid
flowchart TD
    subgraph users [Users]
        Browser[Web Browsers]
        MobileApp[Mobile Apps]
        API_Clients[API Clients]
    end

    subgraph dns [Edge DNS - GCP Cloud DNS]
        DNS[acme.io A → GKE IP\nacme-ai.co A → GKE IP\nGoDaddy registrar unchanged]
    end

    subgraph edge [Edge - GCP Global]
        CloudArmor[Cloud Armor\nWAF + DDoS]
        CertMap[GKE Certificate Map\nGoogle-managed TLS]
        GW[GKE Gateway\ngke-l7-global-external-managed\nprd-platform-ip static]
    end

    subgraph gke [GKE Cluster - asia-southeast1 - prj-acme-prd]
        subgraph argocd_ns [argocd namespace]
            ArgoCD[ArgoCD\nApplicationSet controller]
            KSOPS[KSOPS plugin\nSOPS decrypt]
        end

        subgraph prd [prd-platform namespace]
            subgraph api_layer [API Services]
                CoreAPI[core-api\nHTTP :8080]
                GatewayAPI[api-gateway\ngRPC :50051]
                IntegrationAPI[integration-service\nHTTP :8080]
            end

            subgraph processing [Processing Services]
                AIOrch[ai-orchestrator\ngRPC :50051]
                DataEnrich[data-enrichment\nHTTP :8080]
                Messaging[messaging-service\nHTTP :8080]
                Others[... consolidated workloads]
            end

            subgraph stateful [Stateful Workloads]
                ClickHouse[ClickHouse\nStatefulSet\npd-ssd 200GB]
            end
        end

        subgraph obs [Observability]
            GMP[Cloud Monitoring / GMP\n+ Datadog / Langfuse]
            OSS[Ref: Prometheus + Grafana\n+ Loki + Tempo]
        end
    end

    subgraph github [GitHub - GitOps Source of Truth]
        Repo[acme-org/iac-gcp\nmain branch\napps/ + infrastructure/]
    end

    subgraph artifact [GCP Artifact Registry]
        AR[asia-southeast1-docker.pkg.dev\nprj-acme-prd/platform/...]
    end

    subgraph gcp_data [GCP Data & Messaging Layer]
        CloudSQL[(Cloud SQL\nMySQL)]
        Memorystore[(Memorystore\nValkey/Redis)]
        GraphDB[(Neo4j\nself-hosted GCE)]
        MSAK[GCP MSAK\n3-broker Kafka 3.7.1]
        GCS[(GCS Buckets)]
    end

    Browser --> DNS --> CloudArmor --> GW
    GW --> CertMap
    GW --> api_layer
    api_layer --> processing
    processing --> ClickHouse
    ArgoCD -- watches --> Repo
    ArgoCD -- decrypts via --> KSOPS
    ArgoCD -- deploys --> prd
    AR --> prd
    prd --> CloudSQL
    prd --> Memorystore
    prd --> GraphDB
    prd --> MSAK
    prd --> GCS
    GMP -- monitors --> prd
```
