# CircuitMesh — Semantic Product Discovery & Knowledge-Graph Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Amazon+Web+Services+%28AWS%29&color=FF9900&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Principal+AI+Architect&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=7+Months+%28Mar+2024+-+Sep+2024%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=16+Members+%7C+3+Teams&color=475569&style=flat-square)
![SLO](https://img.shields.io/static/v1?label=Latency+SLO&message=%3C400+ms+Contextual+Search&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *CircuitMesh* is an anonymized codename for an industrial components and technical distribution discovery platform on AWS. Confirmed outcomes reflect verified programme latency (`<400 ms`) and incompatible-part prevention; illustrative Gremlin snippets contain zero proprietary client code or supplier catalogue data.

---

## Executive Overview

Architected a **MACH-aligned** (*Microservices, API-first, Cloud-native, Headless*) **AWS hybrid semantic-search and knowledge-graph discovery platform** preventing electrically, mechanically, and compliantly incompatible-part recommendations while holding contextual-search latency **`<400 ms`**.

- **Full Architecture Monograph (9-Page PDF):** [`docs/CircuitMesh_Principal_AI_Architect.pdf`](docs/CircuitMesh_Principal_AI_Architect.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes

| Metric | Confirmed Result | Architectural Driver |
|---|---|---|
| **Contextual-Search Latency** | **`<400 ms`** sustained | Compact Sentence-BERT encoding + depth-capped Neptune Gremlin traversal + isolated EKS serving |
| **Incompatible-Part Prevention** | **Prevented incompatible recommendations** | Exact-ID precedence + mandatory electrical/mechanical/RoHS filters + verified Neptune edges |
| **Catalogue-Update Resilience** | **Graceful degradation under bulk churn** | Decoupled Kafka/MSK versioned propagation + graph timeout circuit-breakers + S3 rebuild snapshots |
| **Headless MACH Agility** | **API-first multi-channel discovery** | Stateless Python discovery & score-fusion microservices on isolated Amazon EKS pools |

---

## High-Level Architecture (Compatibility-Subordinated Hybrid Search & Bounded Graph)

```mermaid
flowchart TB
    subgraph Channels["Headless E-Commerce & Engineering Channels"]
        Q["Part Queries (Exact MPN/SKU & Natural-Language Technical Intent)"]
    end

    subgraph Serving["Isolated Serving & Ranking Plane (Amazon EKS · <400 ms Budget)"]
        API["Headless Discovery API (Python)<br/>Exact-ID Precedence & Mandatory Compatibility Filter Parser"]
        SBERT["Sentence-BERT Query Encoder"]
        FUSE["Deterministic Score Fusion & Circuit-Breaker Fallback"]
    end

    subgraph Retrieval["Hybrid Search & Bounded Knowledge Graph"]
        OS["Amazon OpenSearch Service<br/>BM25 Lexical + Sentence-BERT k-NN (Filtered)"]
        NEP["Amazon Neptune (Gremlin)<br/>Bounded-Depth Verified Substitutes & Mating Parts (<=2 Hops)"]
    end

    subgraph Catalog["Decoupled Catalogue Ingestion & Recovery (IAM + KMS)"]
        MSK["Apache Kafka / Amazon MSK (Versioned Catalogue Propagation)"]
        S3["Amazon S3 Immutable Rebuild Snapshots (Blue/Green Alias Swap)"]
        CW["Amazon CloudWatch (Per-Stage <400 ms SLO & Fallback Telemetry)"]
    end

    Q --> API
    API --> SBERT --> OS
    API --> OS
    OS --> NEP
    OS --> FUSE
    NEP -. "Timeout Circuit-Breaker" .-> FUSE
    MSK --> OS
    MSK --> NEP
    S3 -. "Deterministic Rebuild" .-> OS
    S3 -. "Deterministic Rebuild" .-> NEP
    FUSE -.-> CW
```

---

## 3-Phase Delivery Timeline (Mar 2024 – Sep 2024)

1. **Phase 1 — Hybrid OpenSearch Foundation & Precedence Rules *(Mar – Apr 2024)*:** Amazon OpenSearch Service lexical + k-NN vector indexes, Sentence-BERT embeddings, normalized exact-identifier precedence, and mandatory electrical/mechanical/RoHS eligibility filters.
2. **Phase 2 — Amazon Neptune Part Graph & Hybrid Score Fusion *(May – Jul 2024)*:** Amazon Neptune part-relationship knowledge graph with bounded-depth Gremlin traversal templates and deterministic hybrid score fusion on EKS holding `<400 ms` latency.
3. **Phase 3 — Versioned MSK Propagation, S3 Snapshots & Production Hardening *(Aug – Sep 2024)*:** Apache Kafka / Amazon MSK versioned catalogue propagation decoupling ingestion from live EKS serving, Amazon S3 rebuild snapshots, AWS IAM/KMS security controls, and Amazon CloudWatch SLO telemetry.

---

## Key Architecture Decisions & Trade-Offs

- **Exact-ID Precedence & Mandatory Compatibility Filters Over Pure Vector Similarity:** Explicitly accepted lower recall on ambiguous queries rather than surfacing electrically or mechanically incompatible parts.
- **Depth-Capped Amazon Neptune Gremlin Traversal + Timeout Circuit-Breaker:** Capped traversal depth and fan-out to protect the `<400 ms` contextual-search SLO, degrading gracefully to compatibility-filtered OpenSearch results on graph spikes.
- **Decoupled EKS Serving from Kafka/MSK Versioned Propagation:** Isolated live buyer queries from bulk supplier price/spec updates, backed by immutable Amazon S3 rebuild snapshots for zero-downtime Sentence-BERT embedding upgrades.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **Hybrid Search & Embeddings** | Amazon OpenSearch Service (BM25 + k-NN), Sentence-BERT, Python |
| **Knowledge Graph** | Amazon Neptune (Gremlin) |
| **Catalogue Propagation & Recovery** | Apache Kafka / Amazon MSK, Amazon S3 (Rebuild Snapshots) |
| **Serving, Security & Telemetry** | Amazon EKS, AWS IAM, AWS KMS, Amazon CloudWatch |

---

## Programme Leadership & Team Topology (16 Members, 3 Teams)

- **Role:** Principal AI Architect (scoped technical domain ownership alongside CareOrchestra) owning C4 container architecture, ADRs, AWS Well-Architected latency/reliability alignment, and compatibility-first ranking policy across three cross-functional teams.
- **Teams:** *Search & Vector Retrieval · Knowledge Graph & Catalogue Ingestion · Serving Platform & SRE* (1 Principal AI Architect, 2 Tech Leads, 3 Search/ML Retrieval, 2 Knowledge-Graph, 3 Backend/Data, 2 Platform/SRE, 2 QA & Relevance, 1 Engineering Manager).

---

## Repository Structure

```text
circuitmesh-semantic-graph/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── CircuitMesh_Principal_AI_Architect.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Principal AI Architect
