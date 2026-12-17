# 06 — Kafka & Confluent: Phase 1 Bridge → Phase 2 GCP MSAK Cutover

## Summary

During the initial compute migration (Phase 1), Confluent Cloud Kafka stayed temporarily on AWS so every microservice moving from ECS to GKE kept talking to the same Kafka cluster without risking simultaneous compute and broker changes. In Phase 2, once GKE stabilized, we migrated messaging to **GCP Managed Service for Apache Kafka (MSAK)** via a zero-message-loss drain-and-repoint cutover — reducing monthly messaging spend by **~88%**.

---

## Our Kafka Setup (Phase 1)

```hcl
# Phase 1 Confluent Cloud Standard cluster on AWS ap-southeast-1
resource "confluent_kafka_cluster" "standard" {
  display_name = "${var.environment}-platform"
  cloud        = "AWS"
  availability = var.availability   # MULTI_ZONE in prd
  region       = "ap-southeast-1"

  standard {}

  environment {
    id = confluent_environment.environment.id
  }

  lifecycle {
    prevent_destroy = true   # topics + data are precious
  }
}
```

Topics use 7-day retention, 2 min ISR, delete cleanup policy. Partition counts are sized for prd throughput (typically 6-12 per topic).

---

## Why We Staged Confluent in Phase 1 Before Cutting Over in Phase 2

### 1. Avoid Coupling Compute Cutover and Broker Cutover Risk
Moving containers from ECS Fargate (Graviton/ARM) to GKE (x86) already changed runtime architecture, IAM identity models, Ingress/Gateway routing and deployment pipelines. Keeping Confluent Cloud on AWS during Phase 1 meant every migrated microservice talked to the exact same Kafka bootstrap endpoints (`SASL_SSL`), preserving clean rollback boundaries.

### 2. Regional Cross-Cloud Latency Stayed Within SLO
GKE (`asia-southeast1`) → Confluent (`AWS ap-southeast-1`) sat in the same Singapore metro region. Measured produce/consume P99 latency remained `< 15ms`, safely within SLO budgets during the GKE stabilization window.

### 3. Why Simple Dual-Write Replication Wasn't Used Later
Running MirrorMaker2 across 20+ topics introduces consumer offset translation edge cases. Instead, once GCP Managed Service for Apache Kafka (`MSAK`) was available and GKE workloads were stable, we executed a clean scheduled drain-and-repoint cutover in Phase 2 rather than maintaining dual-write sync.

---

## How GKE Services Connect to Confluent

Confluent credentials (bootstrap server URL, API key, API secret) are stored as SOPS-encrypted secrets in Git, decrypted by KSOPS at sync time, and mounted as environment variables:

```yaml
# apps/messaging-service/overlays/prd/config.env (SOPS encrypted)
KAFKA_BOOTSTRAP_SERVERS=pkc-PLACEHOLDER.ap-southeast-1.aws.confluent.cloud:9092
KAFKA_API_KEY=PLACEHOLDER_KEY
KAFKA_API_SECRET=PLACEHOLDER_SECRET
KAFKA_SECURITY_PROTOCOL=SASL_SSL
KAFKA_SASL_MECHANISM=PLAIN
```

The same connection pattern that ECS tasks used — only the runtime (Fargate task vs GKE pod) changed.

---

## Phase 2 Execution: Confluent Cloud → GCP MSAK

Once GKE workloads were stable, we consolidated messaging onto GCP Managed Service for Apache Kafka (MSAK):

1. Provisioned dedicated 3-broker staging and production MSAK clusters on Kafka 3.7.1 over private VPC access.
2. Scanned all service codebases for Kafka dependencies and bootstrap config strings; no application code rewrites were needed.
3. Scheduled a planned 4-hour maintenance window using a strict **producer-drain and repoint** strategy (avoiding dual-write MirrorMaker2 complexity):
   - Paused producers cleanly.
   - Drained in-flight consumer lag to zero.
   - Updated SOPS-encrypted bootstrap configs in Git and synced via ArgoCD/KSOPS.
4. Verified consumer group offsets and end-to-end event processing with zero message loss, reducing monthly messaging cost by **~88%**.
