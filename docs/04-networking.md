# 04 — Networking: ALB + CloudFront → GKE Gateway API

## Before: The AWS Networking Stack

```
Internet
  └── AWS WAF
      └── CloudFront (5 distributions: prd-web, stg-web, static-assets, ai-edge, marketing)
          └── ALB (prd-alb, stg-alb, uat-alb)
              └── ECS Services (target groups per service)
                  └── AWS Cloud Map (service discovery within VPC)
```

**Route 53** managed our product, marketing and internal hosted zones.

Each service had:
- A dedicated ALB target group (HTTP or gRPC)
- An ALB listener rule matching on host header (`llm-gateway.acme-corp.com`)
- A CloudWatch health check
- A Cloud Map service record (`llm-gateway.prd.internal`)

Managing the full fleet meant **dozens of listener rules** per ALB, with priority ordering that was easy to misconfigure.

---

## After: GKE Gateway API

```
Internet
  └── Cloud Armor WAF
      └── GKE Gateway (gke-l7-global-external-managed)
          └── HTTPRoutes (one per service, host-matched)
              └── GKE Services (ClusterIP)
                  └── Kubernetes DNS (service.namespace.svc.cluster.local)
```

### Gateway Resource

```yaml
# infrastructure/overlays/prd/networking/gateway.yaml
apiVersion: gateway.networking.k8s.io/v1beta1
kind: Gateway
metadata:
  name: prd-platform-gateway
  namespace: prd-platform
  annotations:
    networking.gke.io/certmap: "prd-acme-corp-map"   # managed cert map
spec:
  gatewayClassName: gke-l7-global-external-managed
  addresses:
    - type: NamedAddress
      value: prd-platform-ip                            # static external IP
  listeners:
    - name: http
      protocol: HTTP
      port: 80
    - name: https
      protocol: HTTPS
      port: 443
```

### HTTPRoute per Service

```yaml
apiVersion: gateway.networking.k8s.io/v1beta1
kind: HTTPRoute
metadata:
  name: billing-service
  namespace: prd-platform
spec:
  parentRefs:
    - name: prd-platform-gateway
  hostnames:
    - billing.acme-corp.com
  rules:
    - backendRefs:
        - name: billing-service
          port: 8080
```

---

## Key Differences

| Concern | AWS ALB | GKE Gateway API |
|---------|---------|-----------------|
| TLS termination | ALB + ACM certificate | GKE Certificate Map (Google-managed) |
| WAF | AWS WAF (separate resource) | Cloud Armor (annotation on GCPBackendPolicy) |
| gRPC services | ALB gRPC target group (manual health path) | HTTPRoute with h2c backend |
| Cross-namespace routing | Not native | ReferenceGrant (e.g. UAT routes to STG ClickHouse) |
| Health checks | ALB target group health check | GKE HealthCheckPolicy per backend |
| Drift detection | None (console changes invisible) | ArgoCD detects and alerts |

---

## What Broke: NEG Annotation Drift

GKE automatically adds `cloud.google.com/neg` and `cloud.google.com/neg-status` annotations to Services when Network Endpoint Groups are created. ArgoCD would flag these as drift on every sync.

**Fix:** Add `ignoreDifferences` in the ApplicationSet:

```yaml
ignoreDifferences:
  - group: ""
    kind: Service
    jsonPointers:
      - /metadata/annotations/cloud.google.com~1neg
      - /metadata/annotations/cloud.google.com~1neg-status
```

---

## DNS: Phase 1 Route 53 Bridge → Phase 2 Cloud DNS Cutover

During the initial compute cutover (Phase 1), Route 53 hosted zones stayed on AWS temporarily: the GKE Gateway's static IP was referenced as an `A` record in Route 53, replacing the old ALB alias records, while CloudFront static-asset distributions pointed at GCS/S3 origins. In Phase 2, after staging load tests, DNS hosting was migrated from **Route 53 to Google Cloud DNS** with zero downtime (GoDaddy remained the registrar).
