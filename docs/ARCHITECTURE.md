# PramaaN — System Architecture Document

## Executive Summary

PramaaN is a multi-layer document forensics and cross-document intelligence platform designed for Indian banking underwriting. This document describes the system architecture, component interactions, data flows, and deployment topology.

## System Context

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          EXTERNAL ACTORS                                  │
├─────────────┬──────────────┬──────────────┬──────────────┬──────────────┤
│ Underwriter │  Bank Admin  │  LOS System  │  RBI Auditor │  Risk Mgr   │
└──────┬──────┴──────┬───────┴──────┬───────┴──────┬───────┴──────┬───────┘
       │             │              │              │              │
       ▼             ▼              ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         PramaaN PLATFORM                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    PRESENTATION LAYER                             │    │
│  │  React/Next.js Dashboard │ REST API │ WebSocket (streaming)      │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    APPLICATION LAYER                              │    │
│  │  FastAPI Gateway │ OAuth 2.0 │ RBAC │ Rate Limiter │ Webhooks   │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    ORCHESTRATION LAYER                            │    │
│  │  Celery Workers │ Priority Queues │ Progress Tracking │ Retry    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    ANALYSIS LAYER                                 │    │
│  │  Pixel Forensics │ PDF Structural │ Cross-Doc │ Stats │ Reason  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    INTELLIGENCE LAYER                             │    │
│  │  Fraud Network │ Document Fingerprints │ Pattern Library │ ML    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    DATA LAYER                                     │    │
│  │  PostgreSQL (RLS) │ Neo4j │ Redis │ Object Store │ Audit Store  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
       │             │              │              │              │
       ▼             ▼              ▼              ▼              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                       EXTERNAL SERVICES                                    │
├──────────────┬─────────────┬────────────┬────────────┬──────────────────┤
│  Sarvam AI   │  DigiLocker  │   CERSAI   │  Account   │  State Land     │
│  (22 langs)  │  (Gov docs)  │  (Liens)   │ Aggregator │  Registries     │
└──────────────┴─────────────┴────────────┴────────────┴──────────────────┘
```

## Data Flow: Document Analysis Pipeline

### Phase 1: Ingestion (0-3 seconds)

```
Document Upload → Format Validation → Sarvam AI Language Detection
                                     → OCR / Text Extraction
                                     → Document Classification
                                     → SHA-256 Hash (Chain of Custody)
                                     → Store in Object Storage
```

### Phase 2: Parallel Forensic Analysis (3-20 seconds)

```
                    ┌─→ Pixel Forensics (ELA, Noiseprint, CMFD, AI Det)
                    │
Orchestrator ───────┼─→ Structural PDF Analysis (metadata, fonts, saves)
                    │
                    └─→ Statistical Anomaly Detection (Benford, arithmetic)
```

All three run in parallel on separate Celery workers. Results stream back as they complete.

### Phase 3: Cross-Document Verification (15-25 seconds)

```
All documents processed → Entity Extraction (per document)
                        → Neo4j Graph Construction
                        → Consistency Verification
                        → Temporal Logic Validation
                        → Registry Cross-Check (DigiLocker, CERSAI)
```

### Phase 4: Agentic Reasoning (25-30 seconds)

```
All layer results → Reasoning Agent (ForenAgent-style)
                  → Multi-round tool invocation
                  → Evidence Chain Construction
                  → MAP Score Computation
                  → Natural Language Explanation
                  → APPROVE / REVIEW / REJECT
```

## Multi-Tenant Data Isolation

### PostgreSQL Row-Level Security

Every table includes `tenant_id`. RLS policies ensure queries only return rows matching the current tenant context (set via `SET app.current_tenant`).

### Neo4j Isolation

Each tenant gets a separate labeled subgraph. Queries are scoped with `WHERE n.tenant_id = $tenant_id`.

### Object Storage

Tenant-prefixed paths: `s3://pramaan-docs/{tenant_id}/{loan_package_id}/{document_id}`

### Redis Namespacing

All keys prefixed: `tenant:{tenant_id}:cache:*`, `tenant:{tenant_id}:rate:*`

## Security Architecture

### Authentication Flow

```
Client → API Gateway → JWT Validation (RS256)
                     → Extract tenant_id from claims
                     → Set PostgreSQL session variable
                     → RBAC permission check
                     → Route to handler
```

### Audit Trail Integrity

```
Event → SHA-256(previous_hash + event_data) → Append to chain
                                             → Update Merkle tree (every 60s)
                                             → Verify on read
```

### Webhook Security

```
Payload → HMAC-SHA256(tenant_secret, payload) → Include in X-Signature header
Receiver → Recompute HMAC → Compare → Accept/Reject
```

## Deployment Topology

### Cloud (SaaS)

```
Load Balancer (NGINX)
├── API Pods (FastAPI, 3+ replicas, auto-scale)
├── Worker Pods (Celery, GPU-enabled for forensics)
├── Dashboard Pods (Next.js, 2+ replicas)
├── PostgreSQL (Managed, Multi-AZ)
├── Neo4j (Dedicated instance)
├── Redis (Managed cluster)
└── Object Storage (S3-compatible)
```

### On-Premise

Same architecture via Kubernetes (K3s or full K8s), with:
- Local GPU nodes for forensic inference
- Local PostgreSQL + Neo4j
- MinIO for object storage
- No external API calls (Sarvam AI models deployed locally)

## Scalability Considerations

| Component | Scaling Strategy |
|-----------|-----------------|
| API Gateway | Horizontal (stateless pods) |
| Celery Workers | Horizontal (GPU workers for forensics, CPU for others) |
| PostgreSQL | Vertical + read replicas |
| Neo4j | Vertical (graph queries are memory-bound) |
| Redis | Cluster mode (sharding) |
| Object Storage | Infinite (S3/MinIO) |

## Monitoring & Observability

- **Metrics**: Prometheus + Grafana (latency, throughput, error rates)
- **Logging**: Structured JSON logs → ELK/Loki
- **Tracing**: OpenTelemetry distributed tracing
- **Alerting**: PagerDuty/Slack for SLA breaches, drift detection, integrity violations
