# CircuitMesh — Companion Architecture Diagrams
## Principal AI Architecture Case Study
### Detailed Diagram Explanations

These diagrams accompany the CircuitMesh monograph and follow the dense, color-coded, icon-rich enterprise architecture standard. Each includes a bottom LEGEND row. All mechanisms and confirmed outcomes are drawn from the monograph (Mar 2024 – Sep 2024, 16-member programme). Raw SKU volume, peak QPS, and monthly AWS spend are marked Not established.

---

## 01. Enterprise System Context & 5-Tier MACH Headless Topology (C4 Level 1–2)
**Maps to Chapters 2 & 5**

Establishes the system boundary and internal platform shape of CircuitMesh as a MACH-aligned, headless AWS hybrid semantic-search and knowledge-graph discovery platform.

**5 Tiers**:
- T1 Headless API & Orchestration: Python/FastAPI discovery services on isolated Amazon EKS serving pools
- T2 Query Understanding & Embedding: Exact-ID detector, compatibility filter parser, Sentence-BERT embedding service
- T3 Hybrid Search Engine: Amazon OpenSearch Service (lexical BM25 + k-NN dense vector indexes)
- T4 Knowledge Graph Engine: Amazon Neptune (Gremlin) part-relationship & compatibility graph
- T5 Versioned Ingestion & Snapshots: Apache Kafka / Amazon MSK catalogue propagation + Amazon S3 rebuild snapshots

**Cross-cutting Planes**: Security/Governance and Observability/Relevance.

**Legend** distinguishes primary query flow, catalogue propagation, and governance attestation. Confirmed outcome: contextual-search latency held <400 ms.

---

## 02. AWS Serving Isolation, Security & Storage Topology
**Maps to Chapters 5.2 & 10**

Details the isolated serving and encrypted storage perimeter.

**Components**:
- Isolated Amazon EKS serving clusters (never contend with ingestion)
- Amazon OpenSearch Service (lexical + k-NN)
- Amazon Neptune (Gremlin)
- Apache Kafka / Amazon MSK
- Amazon S3 rebuild snapshots
- Least-privilege AWS IAM roles separating read-only serving from ingestion writers
- AWS KMS encryption across all stores
- Amazon CloudWatch

**Legend** maps serving isolation, encryption, and IAM boundaries.

---

## 03. <400 ms Contextual Component Query Sequence
**Maps to Chapters 6 & 9**

Traces a live engineering search query through the hybrid discovery fabric.

**Sequence**:
1. Query parsing, exact-ID detection, and structured technical filter extraction
2. Sentence-BERT encoding
3. Parallel hybrid retrieval on Amazon OpenSearch (exact-ID precedence + BM25 + k-NN) strictly inside mandatory compatibility/eligibility filters
4. Depth-capped Amazon Neptune Gremlin traversal (≤2 hops, bounded fan-out)
5. Deterministic score fusion
6. Timeout circuit-breaker falls back to compatibility-filtered OpenSearch results if Neptune exceeds latency budget

**Legend** distinguishes each stage and the graceful-degradation path that preserves the <400 ms SLO.

---

## 04. Compatibility-Subordinated Ranking & Precedence Funnel
**Maps to Chapters 1.2, 3 & 8**

Illustrates the deterministic ranking hierarchy that prevents incompatible-part recommendations.

**Tiers**:
- Tier 1: Exact MPN/SKU Identifier (always ranked first, overrides semantic similarity)
- Tier 2: Verified Compatible Graph Substitutes (Amazon Neptune edges with verified=true)
- Tier 3: Compatibility-Filtered Hybrid Lexical/Semantic
- Incompatible parts are excluded before any semantic score blending

**Legend** maps precedence tiers and the mandatory filter gates that subordinate vector similarity.

---

## 05. Amazon Neptune Part-Relationship Property Graph Schema & Bounded Traversal
**Maps to Chapters 5.2 & 7**

Visualizes the verified part-relationship graph and the constraints that protect the latency SLO.

**Elements**:
- Component nodes
- Verified edges: DROP_IN_SUBSTITUTE, MATING_CONNECTOR, ACCESSORY_FOR, BELONGS_TO_SERIES
- Hard hop caps (≤2)
- Lifecycle status and RoHS compliance filters
- Fan-out limits and timeout circuit-breaker

**Legend** identifies node types, edge labels, and traversal constraints.

---

## 06. Decoupled MSK Versioned Catalogue Propagation & Dual-Store Sync
**Maps to Chapters 4.1, 6.1 & 11**

Shows how catalogue churn is isolated from live serving.

**Flow**:
- Asynchronous Apache Kafka / Amazon MSK versioned catalogue updates
- Separate OpenSearch indexing and Neptune graph-sync consumers
- Isolated EKS serving nodes never contend with ingestion workers
- Immutable Amazon S3 snapshots checkpointed for recovery

**Legend** distinguishes MSK propagation, dual consumers, and serving isolation.

---

## 07. Amazon S3 Rebuild Snapshots & Blue/Green Embedding Upgrade Pipeline
**Maps to Chapters 4.1, 8 & 11**

Depicts zero-downtime model and index upgrades.

**Pipeline**:
- Offline Sentence-BERT re-indexing and Neptune graph reload from immutable Amazon S3 snapshots
- Shadow indexes validated by offline relevance and <400 ms latency regression gates
- Atomic alias swap after gates pass
- Zero downtime for live serving

**Legend** maps snapshot source, shadow index, validation gates, and alias-swap cutover.

---

## 08. Per-Stage <400 ms Latency Budget & CloudWatch Graceful-Degradation Map
**Maps to Chapters 9 & 11**

Breaks down the contextual-search latency budget and degradation signals.

**Stages**:
- Sentence-BERT encoding
- OpenSearch filtered lexical + k-NN retrieval
- Depth-capped Neptune Gremlin traversal
- Score fusion
- CloudWatch alarms for MSK consumer lag and graph circuit-breaker fallback rates

**Legend** maps per-stage millisecond budgets and the graceful-degradation path that preserves the <400 ms SLO.

---

*All diagrams are grounded exclusively in confirmed outcomes and architectural decisions from the CircuitMesh monograph.*
