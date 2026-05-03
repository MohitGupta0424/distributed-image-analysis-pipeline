# Distributed Image Analysis Platform for Content Safety

> A cloud-native, distributed system for processing large image volumes through a multi-stage ML inference pipeline — designed for responsible use in sensitive, legally regulated domains.

---

## 🧩 Overview

This system automates the analysis of large image datasets that were previously processed manually — a process that was slow, costly, and placed significant burden on human reviewers. The platform ingests bulk image archives, routes them through a multi-stage ML analysis pipeline, and surfaces structured results through a role-based case management interface. The architecture is designed for horizontal scalability, fault tolerance, and strict data security.

---

## 🚩 Problem Statement

- **Scale**: Manual review of large image datasets was infeasible — taking weeks to months per batch
- **Throughput requirement**: The system needed to sustain high-volume, continuous image processing reliably
- **Human cost**: Continuous exposure to harmful content during manual review posed serious wellbeing risks to reviewers
- **Fragmented workflow**: No unified system existed for case management, image triage, entity correlation, and report generation
- **Legal constraints**: Strict data handling restrictions governed which third-party services could receive which data, requiring careful architectural choices

---

## 🏗️ Architecture & Design

### High-Level Data Flow

```
User Upload (ZIP)
  → S3 (trusted bucket)
    → EventBridge (ObjectCreated trigger)
      → AWS Glue (ETL: unzip → re-upload individual images)
        → S3 (image-per-object)
          → SQS (analysis queue)
            → Lambda (batch processor)
              ├─ SageMaker: Content categorization model
              ├─ [Flagged images] SageMaker: Scene analysis model
              ├─ [Flagged images] SageMaker: Feature extraction model
              └─ Managed vision service: Entity similarity grouping
                → DynamoDB (results, audit logs, entity metadata)
```

### Key Components

| Component | Technology | Responsibility |
|---|---|---|
| Ingestion & ETL | S3 + EventBridge + AWS Glue | Archive extraction, per-image event emission |
| Queue-based fan-out | Amazon SQS (+ DLQ per queue) | Decoupled, buffered processing |
| Content categorization | SageMaker (async endpoint) | Multi-class content analysis |
| Scene analysis | SageMaker (async endpoint) | Structured descriptions for flagged images |
| Feature extraction | SageMaker (async endpoint) | Contextual signal extraction |
| Entity grouping | Managed vision service | Cross-image similarity grouping |
| Case management | NestJS API + ReactJS frontend | Role-based access, case creation, audit trail |
| Auth | Amazon Cognito + CASL | JWT issuance, role-based authorization |
| Data store | DynamoDB | Cases, images, analysis results, audit logs, entity metadata |
| Secret management | AWS Secrets Manager + KMS | External API keys, audit log HMAC keys |

---

## ⚖️ Key Decisions & Trade-offs

### 1. S3 → SQS → Lambda vs. S3 → SQS → EventBridge → Step Functions

**Chosen**: S3 → SQS → Lambda

**Why**: Lambda provides native concurrency controls (configurable max concurrency) and a sufficient execution timeout for async SageMaker calls. Step Functions Express state machines (required with EventBridge Pipes) have a shorter timeout ceiling and add concurrency management complexity with little upside for this workload.

**Trade-off**: Lambda cold starts under burst load; mitigated via provisioned concurrency on critical paths.

---

### 2. Image Deduplication: Perceptual Hashing vs. Vector Similarity Search

**Chosen**: Perceptual hashing with DynamoDB TTL cache (composite `hash + caseId` key)

**Why**: Fast, cheap, and sufficient for exact/near-exact duplicate elimination within a case. Runs entirely inside Lambda with no additional infrastructure.

**Alternative considered**: Embedding images into vectors stored in OpenSearch for kNN similarity queries — supports configurable similarity thresholds but adds cost, latency, and operational complexity.

**Trade-off**: Hash-based deduplication is binary — no tunable similarity threshold. Accepted for this use case where near-exact duplicates (not fuzzy matches) were the primary target.

---

### 3. Content Categorization Model Selection

**Chosen**: Fine-tuned transformer-based vision model

**Why**: Outperformed CNN-based alternatives across accuracy and loss metrics on the proxy dataset. The fine-tuning ecosystem made notebook-based handoff to the client straightforward.

**Alternative considered**: A managed content moderation API — rejected due to legal restrictions preventing submission of sensitive content to the service.

**Trade-off**: Self-hosted SageMaker endpoint adds cost and operational overhead vs. a managed API, but was required by compliance constraints.

---

### 4. Entity Similarity Grouping: Managed Service vs. Self-Hosted Embedding + Search

**Chosen**: Managed vision service with built-in similarity collections

**Why**: Built-in entity vectorization, multi-sample aggregation per entity, and similarity search — all without managing a separate embedding model or search cluster.

**Key constraint**: Full images could not be submitted to the managed service directly due to legal restrictions. A dedicated detection model was used to crop regions of interest first, with only cropped regions submitted for indexing. This model was selected over classical cascade-based methods due to substantially higher recall on dense and partially occluded inputs.

**Trade-off**: Managed service carries per-call cost at volume; a self-hosted OpenSearch approach would be cheaper at scale but requires significant infrastructure management and custom aggregation logic.

---

### 5. Audit Logging: DynamoDB + HMAC vs. CloudWatch / QLDB

**Chosen**: DynamoDB with HMAC-SHA3-256 checksum per log entry (KMS-backed secret)

**Why**: Supports efficient case-scoped queries (partition by `caseId`), tamper detection via recomputed hash validation on read, and tight IAM lockdown (explicit deny to all principals except the API handler). Simpler to implement than QLDB within prototype scope.

**Alternatives considered**:
- CloudWatch + Athena: Better cost at scale via partitioned scans, but higher query latency — acceptable given audit logs are infrequently accessed
- QLDB: Cryptographically verifiable immutability with a verifiable journal, but limited query support (no pagination/ordering) and higher implementation complexity for a prototype

---

## 💻 Implementation Highlights

### Pipeline Structure

```
Ingestion
  ├── Archive upload via pre-signed S3 URL (avoids large API payloads)
  ├── EventBridge trigger → Glue ETL job (extract + per-image re-upload to S3)
  └── Per-image S3 event → SQS analysis queue

Processing (Lambda batch consumer)
  ├── Filter: deduplicate (hash cache), validate format, reject corrupt files
  ├── Categorize: SageMaker async inference → category label → persist to DynamoDB
  ├── [Flagged] Analyze scene: async visual model → structured description → persist
  ├── [Flagged] Extract features: async deep learning model → signals + coordinates → persist
  └── All images: region crop → managed vision service → similarity grouping → persist

Output
  ├── Case status updated to "ready for review" on pipeline completion
  ├── Authorized user reviews flagged images and confirms entity labels via bounding box UI
  └── Downstream system integration triggered post-confirmation for enriched entity data
```

### Fault Tolerance

- **Dead-letter queues** on every SQS queue — failed messages captured for inspection without blocking the pipeline
- **SageMaker async endpoints** decouple invocation from result polling — Lambda does not block on model inference
- **DynamoDB TTL** on deduplication cache — automatic expiry prevents unbounded storage growth per case
- **Service quota management** — per-entity limits in the managed vision service are handled by tracking overflow in DynamoDB and associating additional samples via a secondary lookup

### Security Architecture

- All compute resources deployed inside a **private VPC subnet**; API Gateway uses a private endpoint behind AWS WAF (default-deny)
- **Cognito** issues JWTs; CASL enforces role-based authorization at the API layer across a tiered role hierarchy
- All data encrypted at rest with **KMS** (AWS-managed and customer-managed keys, scoped per data store sensitivity)
- External API credentials stored in **AWS Secrets Manager** — never in environment variables or source code
- Audit logs protected by **explicit IAM deny** to all principals except the designated API handler Lambda
- **S3 bucket versioning + deny policy** on case image buckets — prevents accidental or malicious deletion of evidentiary data

---

## 📊 Impact

- Reduced image review time from weeks/months per batch to days — a significant throughput improvement over the prior manual process
- Eliminated continuous direct exposure to harmful content for reviewers during triage; human review is now scoped only to pre-filtered, high-confidence flagged images
- Enabled cross-case entity grouping at scale — a capability entirely absent from the prior workflow
- Delivered a self-contained, auditable case management system aligned with compliance and audit requirements

---

## 📚 Learnings

- **Legal constraints shape architecture more than performance** — model selection, data routing, and service choices were dictated by what data could go where, not just by accuracy benchmarks
- **Async inference is the right default for ML pipelines at scale** — synchronous SageMaker calls would create timeout risk and waste concurrency; async decouples throughput from per-item latency
- **Deduplication belongs early in the pipeline** — filtering before inference saves substantial compute cost; even simple hashing eliminates a meaningful fraction of redundant work in real-world datasets
- **Detection preprocessing and similarity matching are separate concerns** — using a dedicated detection model as a preprocessing step before the managed matching service was necessary both for compliance and for accuracy on challenging inputs
- **If rebuilding**: QLDB for audit logs would be worth the query complexity tradeoff in production, given compliance requirements; the HMAC-over-DynamoDB approach is a sound prototype shortcut but requires custom verification logic that a cryptographic journal provides natively

---

## 🔒 Confidentiality Note

This document has been sanitized for public sharing. All organization names, internal project identifiers, detection thresholds, model performance metrics, scale parameters, and deployment-specific details have been removed or generalized. Architecture patterns and engineering decisions are described at a level appropriate for portfolio use without exposing sensitive system internals or operational logic.

---

## 🛠️ Tech Stack

`AWS (S3, SQS, Lambda, Glue, SageMaker, DynamoDB, Cognito, KMS, Secrets Manager, EventBridge, CloudWatch, WAF, VPC)` · `NestJS` · `ReactJS` · `Python` · `Transformer-based vision models` · `Managed vision service (entity similarity)`
