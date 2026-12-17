# 05 — Data Layer: Phase 1 Bridges & Phase 2 Consolidation

## Decision Framework

Migrating compute and stateful stores simultaneously multiplies blast radius. We split data migration into two deliberate phases:

1. **Phase 1 (Compute Cutover):** Keep transactional stores (`RDS`, `ElastiCache`, `S3`, `Neo4j`) and Confluent Cloud temporarily on AWS so ECS → GKE workload migration stayed reversible, while migrating ClickHouse immediately to a GKE StatefulSet (`pd-ssd` + `reclaimPolicy: Retain`).
2. **Phase 2 (Full GCP Consolidation):** Once GKE workloads stabilized, retire AWS dependencies by migrating DNS (`Route 53 → Cloud DNS`), messaging (`Confluent Cloud → GCP MSAK`), databases (`RDS → Cloud SQL`, `ElastiCache → Memorystore`, `Neo4j → GCE`) and object storage (`S3 → GCS`).

---

## RDS MySQL → Cloud SQL (Phase 1 Bridge → Phase 2 Cutover)

- **Phase 1:** GKE workloads connected to existing Multi-AZ RDS over TLS (`sslmode=require`, `<5 ms` regional latency between `asia-southeast1` and `ap-southeast-1`) using SOPS-encrypted secrets, avoiding double-hop sidecar proxies.
- **Phase 2:** Consolidated database tier into **GCP Cloud SQL**, retiring the legacy AWS RDS footprint completely.

---

## ElastiCache Redis → Memorystore (Valkey)

- **Phase 1:** Ephemeral session/cache stores remained on ElastiCache during ECS → GKE traffic switching so user sessions did not drop mid-cutover.
- **Phase 2:** Cut over cache endpoints to **GCP Memorystore (Valkey)** inside the same private GCP VPC.

---

## Neo4j (EC2 ASG → GCE)

```hcl
# Phase 1 legacy EC2 backing pattern (delete_on_termination=false)
block_device_mappings = [
  {
    device_name = "/dev/sdf"
    ebs = { volume_size = 100, volume_type = "gp3", delete_on_termination = false }
  }
]
```

- **Phase 1:** Kept the EC2 ASG running (`min=0, max=1, desired=1`) with dedicated gp3 storage during compute cutover.
- **Phase 2:** Re-hosted on GCP Compute Engine (`GCE`) inside the GCP VPC to eliminate cross-cloud hops.

---

## ClickHouse — Migrated to GKE StatefulSet (Phase 1)

**Decision: Migrate immediately to GKE**

ClickHouse was self-managed on EC2. Moving to GKE StatefulSet gave:
- No EC2 reservation overhead
- Kubernetes-native health checks and restarts
- `pd-ssd` persistent disk with `reclaimPolicy: Retain` (safe against accidental deletion)

```yaml
# apps/clickhouse/base/storage-class.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: retain-ssd
provisioner: pd.csi.storage.gke.io
parameters:
  type: pd-ssd
reclaimPolicy: Retain               # PVC deletion does NOT delete the disk
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

**STG + UAT share one ClickHouse instance** to save cost (a `ReferenceGrant` allows UAT `HTTPRoute` to reference the STG ClickHouse `Service`).

**Migration steps:**
1. Backup ClickHouse data to S3 using `clickhouse-backup`
2. Create StatefulSet on GKE with same schema
3. Restore from backup
4. Point application config to new GKE service endpoint
5. Run read queries on both to verify data parity
6. Decommission EC2 instance

---

## Kafka: Phase 1 AWS Bridge → Phase 2 GCP MSAK Cutover

**Phase 1 Decision (Compute Cutover):** Keep Confluent Cloud on AWS temporarily to avoid coupling compute and messaging cutover risk simultaneously. GKE services connected over regional TLS/SASL endpoints without code changes.

**Phase 2 Decision (Consolidation):** Once GKE workloads stabilized, migrated event streaming off Confluent Cloud (AWS) to **GCP Managed Service for Apache Kafka (MSAK)** via a zero-message-loss **producer-drain and repoint** GitOps cutover inside a planned 4-hour window, cutting monthly messaging spend by **~88%** with zero application code rewrites.

---

## S3 — Phase 1 Bridge

Static assets, knowledge documents, migration data, and backups used S3 during transition before consolidating onto GCS where appropriate. During the bridge phase, GKE services accessed S3 via IAM credentials before migrating to Workload Identity / GCS.

---

## Data Migration Summary

| Store | Decision | Effort | Risk |
|-------|----------|--------|------|
| RDS MySQL | Phase 1 bridge on AWS → target Cloud SQL | Low | Low |
| ElastiCache Redis | Migrated / consolidated | Low | Low |
| Neo4j (EC2) | Phase 1 bridge → GCE/GKE self-managed | Medium | Low |
| ClickHouse | Migrated to GKE StatefulSet | Medium | Low (backup/restore) |
| Kafka (Confluent → MSAK) | Phase 1 on AWS → Phase 2 cutover to GCP MSAK | Medium | Low (4h drain window) |
| S3 | Phase 1 bridge → GCS | Low | Low |
