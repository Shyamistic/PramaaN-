# PramaaN (प्रमाण)

> **AI-Powered Multi-Layer Document Forensics & Cross-Document Intelligence Platform for Banking Underwriting**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-green.svg)](https://fastapi.tiangolo.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.4+-red.svg)](https://pytorch.org/)

---

## 🎯 What is PramaaN?

PramaaN is India's first enterprise-grade document fraud detection platform that goes beyond single-document verification. While existing tools answer *"Is this document tampered?"*, PramaaN answers the harder question:

> **"Do these 5-10 documents from different sources tell a CONSISTENT story?"**

Built for the Indian banking ecosystem, PramaaN combines **five independent forensic layers** with **Sarvam AI's sovereign language models** (22 Indian languages) and **India Stack integration** (DigiLocker, CERSAI, Account Aggregator) to detect coordinated fraud that individual document checks miss.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PramaaN Platform                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────────┐    │
│  │  React/Next │  │  FastAPI GW   │  │  Celery Orchestrator    │    │
│  │  Dashboard  │──│  OAuth + RBAC │──│  Parallel Processing    │    │
│  └─────────────┘  └──────────────┘  └──────────┬──────────────┘    │
│                                                  │                    │
│  ┌───────────────────────────────────────────────▼──────────────┐   │
│  │              FORENSIC ANALYSIS PIPELINE                        │   │
│  ├──────────┬──────────┬──────────┬──────────┬──────────────────┤   │
│  │  Pixel   │Structural│  Cross-  │Statistical│   Agentic       │   │
│  │Forensics │   PDF    │ Document │  Anomaly  │  Reasoning      │   │
│  │          │ Analysis │  Entity  │ Detection │    Agent        │   │
│  │ • ELA    │ • Incr.  │  Graph   │ • Benford │ • ForenAgent   │   │
│  │ • Noise  │   Save   │ • Neo4j  │ • Arith.  │ • Evidence     │   │
│  │ • CMFD   │ • Meta   │ • Fuzzy  │ • Pattern │   Chain        │   │
│  │ • AI Det │ • Font   │   Match  │ • Ratio   │ • XAI Report   │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────────────┘   │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    INTEGRATIONS                                │   │
│  ├──────────┬──────────┬──────────┬──────────┬──────────────────┤   │
│  │ Sarvam   │DigiLocker│  CERSAI  │ Account  │  State Land     │   │
│  │ AI (22   │  API     │  API     │Aggregator│  Registries     │   │
│  │ langs)   │          │          │          │  (5 states)     │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────────────┘   │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    DATA LAYER                                  │   │
│  ├──────────┬──────────┬──────────┬──────────┬──────────────────┤   │
│  │PostgreSQL│  Neo4j   │  Redis   │  Object  │  Audit Trail    │   │
│  │  (RLS)   │  Graph   │  Cache   │ Storage  │ (Merkle Tree)   │   │
│  └──────────┴──────────┴──────────┴──────────┴──────────────────┘   │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🔬 The Five Forensic Layers

### Layer 1: Pixel-Level Forensics
- **Error Level Analysis (ELA)** — Detects JPEG re-compression artifacts from splicing
- **Noiseprint++** — Sensor noise fingerprinting reveals foreign pixel regions
- **Copy-Move Detection** — ORB + RANSAC identifies cloned stamps/seals/text
- **AI Inpainting Detection** — Identifies diffusion/GAN-generated content
- **Output**: Pixel-level tampering heatmap with confidence scores

### Layer 2: Structural PDF Forensics
- **Incremental Save Analysis** — Detects post-signature edits
- **Metadata Timeline** — Flags creation/modification date inconsistencies
- **Font Substitution** — Identifies text replaced with different fonts
- **Content Stream Analysis** — Detects TouchUp edits in PDF object structure
- **Digital Signature Verification** — CCA/PKI chain validation (IT Act 2000)

### Layer 3: Cross-Document Entity Verification ⭐ (Novel)
- **Entity Extraction** — Names, amounts, dates, areas, registration numbers from all documents
- **Knowledge Graph** — Neo4j graph linking entities across documents
- **Consistency Verification** — Property area in sale deed vs EC vs tax receipt
- **Fuzzy Name Matching** — Levenshtein + phonetic matching for spelling variations
- **Temporal Logic** — Date sequence validation (sale deed → EC → loan application)

### Layer 4: Statistical Anomaly Detection
- **Benford's Law** — Chi-squared test on transaction amount leading digits
- **Arithmetic Consistency** — Balance continuity, total verification
- **Artificial Pattern Detection** — Identical salary amounts on same dates
- **Financial Ratio Analysis** — DTI/ETI with occupation-adjusted thresholds
- **ITR-Bank Reconciliation** — Declared income vs actual bank credits

### Layer 5: Agentic Forensic Reasoning (ForenAgent-inspired)
- **Multi-round interactive analysis** — LLM autonomously invokes forensic tools
- **Evidence chain construction** — Links findings across all layers
- **Fraud pattern classification** — Coordinated vs independent anomalies
- **Natural language explanation** — Non-technical summary for underwriters
- **XAI compliance** — Global, local, and counterfactual explanations

---

## 🇮🇳 India-Specific Features

| Feature | Description |
|---------|-------------|
| **22 Languages** | Sarvam AI Akshar processes documents in all scheduled Indian languages |
| **State Land Registries** | Karnataka Bhoomi/Kaveri, Maharashtra IGR, Tamil Nadu TNREGINET, AP IGRS, Telangana DHARANI |
| **Indian Document Formats** | EC, Sale Deed, Khata, Mutation, ITR-1 to ITR-7, Form 16, Form 26AS |
| **Property Units** | Automatic conversion: sq ft ↔ sq m ↔ guntas ↔ acres ↔ cents |
| **Indian Identifiers** | PAN validation (type code check), Aadhaar (Verhoeff checksum), registration numbers |
| **India Stack** | DigiLocker, CERSAI, Account Aggregator native integration |
| **Digital Signatures** | CCA root certificate chain validation for eSign/eSamped documents |
| **RBI Compliance** | Digital Lending Directions 2025, DPDP Act 2023 |

---

## 📊 Performance Targets

| Metric | Target |
|--------|--------|
| Full package analysis (10 docs) | < 30 seconds |
| Single page pixel forensics | < 5 seconds (GPU) |
| Cross-document verification | < 15 seconds |
| Language detection | < 1 second |
| False positive rate | < 5% at 0.7 threshold |
| AI-forgery detection AUC | ≥ 0.85 |
| Concurrent packages | 50+ simultaneous |

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Backend | Python 3.11+, FastAPI, Celery |
| ML/AI | PyTorch 2.4+, Sarvam AI APIs |
| Graph DB | Neo4j (entity relationships) |
| Relational DB | PostgreSQL (RLS for multi-tenancy) |
| Cache/Queue | Redis |
| Frontend | React, Next.js, TypeScript |
| Deployment | Docker, Kubernetes |
| Object Storage | MinIO / S3-compatible |
| Audit | SHA-256 hash chains, Merkle trees |

---

## 📁 Project Structure

```
pramaan/
├── api/                    # FastAPI application
│   ├── routes/             # API endpoints
│   ├── middleware/         # Auth, rate limiting, tenant context
│   └── schemas/            # Pydantic request/response models
├── core/                   # Core business logic
│   ├── ingestion/          # Document ingestion & classification
│   ├── forensics/          # Forensic analysis engines
│   │   ├── pixel/          # ELA, Noiseprint, CMFD, AI detection
│   │   ├── structural/     # PDF metadata, incremental saves, fonts
│   │   └── models/         # Trained PyTorch models
│   ├── cross_document/     # Entity extraction & graph verification
│   ├── anomaly/            # Statistical anomaly detection
│   ├── reasoning/          # Agentic LLM reasoning
│   └── orchestrator/       # Pipeline coordination
├── integrations/           # External service integrations
│   ├── sarvam/             # Sarvam AI (Akshar, Vision, Translate)
│   ├── india_stack/        # DigiLocker, CERSAI, AA
│   ├── registries/         # State land registry adapters
│   └── los/                # LOS webhook/API adapters
├── platform/               # Platform infrastructure
│   ├── tenant/             # Multi-tenant management
│   ├── rbac/               # Role-based access control
│   ├── audit/              # Tamper-proof audit trail
│   ├── intelligence/       # Fraud intelligence network
│   └── analytics/          # Reporting & BI
├── ml/                     # ML training & evaluation
│   ├── datasets/           # Training data generation
│   ├── training/           # Model training pipelines
│   ├── evaluation/         # Benchmarking & metrics
│   └── adversarial/        # Adversarial robustness testing
├── frontend/               # React/Next.js dashboard
├── tests/                  # Test suite
│   ├── property_based/     # Hypothesis PBT tests
│   ├── unit/               # Unit tests
│   ├── integration/        # Integration tests
│   └── performance/        # Benchmark tests
├── docs/                   # Documentation
│   ├── architecture/       # System design documents
│   ├── api/                # API documentation
│   └── research/           # Research papers & references
├── deploy/                 # Deployment configurations
│   ├── docker/             # Dockerfiles
│   ├── k8s/                # Kubernetes manifests
│   └── terraform/          # Infrastructure as code
└── scripts/                # Utility scripts
```

---

## 📚 Research References

1. **AIForge-Doc Benchmark** (Feb 2025) — "TruFor achieves AUC=0.751 (zero-shot) vs AUC=0.96 on NIST16; DocTamper achieves AUC=0.563" — [arxiv.org/abs/2602.20569](https://arxiv.org/abs/2602.20569)
2. **DOCFORGE-BENCH** (March 2025) — "No evaluated method works reliably out-of-the-box on diverse document types" — [arxiv.org/abs/2603.01433](https://arxiv.org/abs/2603.01433)
3. **ForenAgent** (Dec 2024) — Agentic tool use for image forgery detection — [arxiv.org/abs/2512.16300](https://arxiv.org/abs/2512.16300)
4. **ADCD-Net** (July 2025) — Robust document forgery localization via adaptive DCT features, outperforms SOTA by 20.79% — [arxiv.org/html/2507.16397](https://arxiv.org/html/2507.16397)
5. **IDNet Dataset** (2024) — 837,060 synthetic identity document images — [arxiv.org/html/2408.01690v1](https://arxiv.org/html/2408.01690v1)
6. **Human-in-the-Loop Fraud Detection** (2024) — Feedback mechanisms enhance ML models — [arxiv.org/html/2411.05859v1](https://arxiv.org/html/2411.05859v1)
7. **Blockchain-Anchored Audit Trails** (2025) — Tamper-proof fraud detection — [arxiv.org/html/2604.22096v1](https://arxiv.org/html/2604.22096v1)

---

## 🏆 Hackathon Context

**SuRaksha Cyber Hackathon 2.0** — Hosted by Canara Bank
- Theme: Real-time Anomaly Detection
- Phase: Idea Submission (Apr 29 – May 24, 2026)

---

## 📄 License

MIT License — See [LICENSE](LICENSE) for details.

---

<p align="center">
  <b>PramaaN</b> — Establishing truth through evidence.<br>
  <i>Built for Indian banking. Powered by sovereign AI.</i>
</p>
