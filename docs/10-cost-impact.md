# 10 — Cost Impact

## Summary

| Metric | AWS (ECS) | GCP (GKE) | Change |
|--------|-----------|-----------|--------|
| Monthly compute | ~$8,400 | ~$3,200 | -62% |
| Load balancer | ~$320 (3 ALBs) | ~$180 (1 Gateway) | -44% |
| Container registry storage | ~$140 (per-service ECR repos) | ~$60 (Artifact Registry) | -57% |
| Logging (CloudWatch vs Cloud Logging) | ~$380 | ~$210 | -45% |
| Total infra | ~$9,240/mo | ~$3,650/mo | **-60%** |

> Numbers are sanitized approximations representing the category of savings achieved. Actual figures depend on region, instance family, and traffic patterns.

---

## Compute Savings Breakdown

### AWS: ECS Fargate Spot (50/50)

- Fargate Spot pricing: ~$0.01264/vCPU-hr, ~$0.00139/GB-hr
- Multi-service fleet totaling ~18 vCPU, ~36 GB running continuously
- With 50% Spot: effective rate ~75% of On-Demand
- Monthly: ~$8,400

### GCP: GKE Autopilot + Spot Pods

- GKE Autopilot Spot pricing: ~$0.00839/vCPU-hr, ~$0.00112/GB-hr
- Same workload: ~18 vCPU, ~36 GB
- Bin-packing efficiency: ~85% utilization (vs ~60% on Fargate where each task is isolated)
- Monthly: ~$3,200

**Key driver:** Autopilot Spot + bin-packing vs Fargate's per-task isolation is the primary cost lever. Kubernetes packs multiple containers per node; Fargate charges per-task regardless of bin-packing.

---

## Additional Savings Tactics

### 1. Single ClickHouse for STG + UAT

Instead of two ClickHouse instances (one per env), UAT routes to STG ClickHouse via `ReferenceGrant`. This saved ~$180/mo (pd-ssd PVC + compute).

### 2. ECR → Artifact Registry consolidation

Per-service ECR repos became a single Artifact Registry repository with path-based image separation. Lifecycle policies (delete untagged after 7 days) reduced storage costs.

### 3. Log retention tuning

- ECS: CloudWatch log groups had no retention set → logs accumulate indefinitely
- After: retention set to 1 day for debug logs, 7 days for access logs, 30 days for audit
- Monthly CW savings: ~$180

### 4. ALB consolidation

3 ALBs (prd, stg, uat) → 1 GKE Gateway (each ALB has a fixed hourly cost + LCU charges). Gateway API with a single external IP serves all environments via host-based routing.

---

## What Did Not Save Money

- **Kafka, DNS & Data Layer (Phase 1 → Phase 2):** Kept Confluent Cloud, Route 53, RDS, ElastiCache, Neo4j and S3 as temporary AWS bridges during Phase 1 compute cutover to minimize blast radius, then consolidated messaging (`GCP MSAK`, ~88% savings), DNS (`Cloud DNS`) and data/storage (`Cloud SQL`, `Memorystore`, `GCS`, `Neo4j GCE`) onto GCP in Phase 2.

---

## ROI Timeline

- **Migration effort:** ~3 months of 2 SREs
- **Monthly savings:** ~$5,590
- **Break-even:** < 2 months after migration completed
