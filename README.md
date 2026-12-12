<div align="center">

# AXIOM

### Engineering reliable data systems from first principles.

**A distributed data engine and systems research laboratory guided by the principles of _Designing Data-Intensive Applications_.**

[Architecture](#architecture) · [Learning-to-implementation map](#learning-to-implementation-map) · [Roadmap](#engineering-roadmap) · [Experiments](#experimental-method) · [Status](#project-status)

</div>

---

## Why Axiom?

Data-intensive applications are not defined by how much data they store. They are defined by the trade-offs they must make when data, concurrency, failures, and infrastructure interact.

**Axiom is an engineering project to study those trade-offs by implementing the underlying mechanisms.** Rather than assembling an application around an existing database, the aim is to construct a small but increasingly capable data engine: persist records, recover from crashes, distribute data across nodes, coordinate updates, and measure what breaks under load or failure.

The project is guided by Martin Kleppmann's _Designing Data-Intensive Applications_ (DDIA). The book provides the conceptual foundation; implementation choices, tests, experiments, and engineering notes provide the evidence of understanding.

> Read the principle. Compare the alternatives. Implement the mechanism. Inject a failure. Measure the result. Record the trade-off.

**Current status:** Architecture and implementation plan established. The engine, APIs, experiments, and benchmarks below are **planned**, not implemented or validated yet.

## Research direction

**Working question:** Can a distributed data engine adapt storage and resource-management policies to changing workload characteristics while maintaining explicitly defined correctness guarantees?

Axiom will start with deterministic, measurable baseline policies. Adaptive policies are a later experimental layer—not an excuse to add machine learning before the underlying system works.

Potential optimization targets include compaction scheduling, cache allocation, hotspot mitigation, and workload-aware request scheduling. All proposed improvements must be compared with reproducible fixed-policy baselines.

## Architecture

```mermaid
flowchart TB
    C[Client / CLI / Dashboard] --> R[Request router and query API]
    R --> P[Partition routing]
    P --> D1[Node 1]
    P --> D2[Node 2]
    P --> D3[Node 3]
    D1 <--> X[Replication and consensus]
    D2 <--> X
    D3 <--> X

    subgraph Engine [Per-node storage engine]
        W[Write-ahead log] --> M[Memtable]
        M --> S[Immutable SSTables]
        S --> K[Compaction and indexes]
    end

    D1 --> Engine
    D1 --> O[Metrics and fault-injection hooks]
    D2 --> O
    D3 --> O
    O --> A[Experimental adaptive controller]
    A -. Safe, measured policy updates .-> P
    A -. Local resource policies .-> Engine
```

This diagram is a **target architecture**, not a diagram of running infrastructure. Consensus will be integrated incrementally with replication; routing and policy changes must not violate committed-data safety.

## Engineering principles

| Principle | Concrete engineering obligation |
| --- | --- |
| **Reliability** | Model crash recovery, data durability, partial failures, and explicitly documented guarantees. |
| **Scalability** | Measure throughput, latency distributions, hotspots, and behavior as load and data volume change. |
| **Maintainability** | Keep subsystem boundaries, tests, decision records, and reproducible development tooling. |
| **Correctness over appearance** | Never call a replication, transaction, or consensus feature complete without adversarial testing. |
| **Trade-offs over slogans** | Compare alternatives such as LSM trees vs. B-trees and synchronous vs. asynchronous replication. |
| **Evidence before optimization** | Publish baselines, methodology, limitations, and raw benchmark artifacts before performance claims. |

## Learning-to-implementation map

The learning map follows the **12-chapter structure of the first edition of DDIA**. Chapter themes inspire implementation work; the book is not represented as providing Axiom's code or uniquely prescribing its architecture.

| DDIA chapter | Concepts applied | Planned engineering deliverable |
| --- | --- | --- |
| 01 — Reliable, Scalable, and Maintainable Applications | Load, latency, reliability | Instrumented single-node service and workload runner |
| 02 — Data Models and Query Languages | Key-value and document models | Structured record operations and basic querying |
| 03 — Storage and Retrieval | WAL, SSTables, LSM trees, indexes | Durable storage engine with recovery and compaction |
| 04 — Encoding and Evolution | Binary encoding, compatibility | Versioned data formats and inter-node serialization |
| 05 — Replication | Replication lag, leader/follower trade-offs | Replica log shipping, recovery and read guarantees |
| 06 — Partitioning | Key distribution, rebalancing, hotspots | Partition routing and migration |
| 07 — Transactions | Isolation, atomicity, anomalies | Atomic batches, MVCC and conflict detection |
| 08 — The Trouble with Distributed Systems | Partial failures, clocks, retries | Deterministic network and process fault injection |
| 09 — Consistency and Consensus | Ordering, linearizability, consensus | Tested Raft-based replicated state machine |
| 10 — Batch Processing | Dataflow, parallel jobs | Parallel scans and aggregation experiments |
| 11 — Stream Processing | Logs, replay, checkpoints | Event-log consumption and recovery experiments |
| 12 — The Future of Data Systems | Derived data, integration, correctness | Workload-aware optimization research layer |

Every chapter-aligned development milestone should produce:

1. **Concept note** — the principle in our own words.
2. **Decision record** — alternatives, assumptions, chosen trade-offs.
3. **Implementation** — linked source files and integration points.
4. **Tests** — normal, edge, crash, or concurrency behavior as applicable.
5. **Experiment** — an explicit hypothesis and repeatable procedure.
6. **Result** — measured observations and limitations, not invented numbers.

## Engineering roadmap

Progress is determined by verified acceptance criteria, not the number of commits.

| Phase | Scope | Required exit evidence | Status |
| --- | --- | --- | --- |
| 01 — Foundations | Rust workspace, CLI, request handling, metrics | Clean CI, reproducible benchmark baseline | Not started |
| 02 — Data models | Key-value and document API | Correct CRUD and query tests | Not started |
| 03 — Storage | WAL, memtable, SSTables, compaction | Repeated crash/recovery validation | Not started |
| 04 — Encoding | Versioned formats and RPC | Compatibility tests | Not started |
| 05 — Replication | Leader/follower synchronization | Failure, lag and catch-up tests | Not started |
| 06 — Partitioning | Routing, rebalancing and hotspot handling | No loss of acknowledged writes during migration | Not started |
| 07 — Transactions | Atomic batches, MVCC, isolation | Anomaly and concurrency test suite | Not started |
| 08 — Failures | Deterministic fault-injection harness | Reproducible fault histories | Not started |
| 09 — Consensus | Raft and replicated state machine | Safety tests under partitions and leader failure | Not started |
| 10 — Batch | Parallel scans and transformations | Reference-result comparisons | Not started |
| 11 — Streaming | Durable events, replay, checkpoints | Recovery and delivery-semantics tests | Not started |
| 12 — Adaptivity | Policy controllers and experiments | Correctness gates and statistically evaluated baselines | Not started |

**First release target:** a tested single-node key-value database with a write-ahead log, recovery, basic observability and clear durability semantics. Distributed behavior comes after that baseline works.

## Planned technology stack

| Area | Technology | Rationale |
| --- | --- | --- |
| Core engine | Rust | Memory safety and explicit control over systems behavior |
| Async server | Tokio | Concurrent network and I/O operations |
| RPC | Tonic / gRPC, Protocol Buffers | Typed service interfaces and versionable wire formats |
| Consensus | Raft | Explicit leader, log and commitment semantics |
| Testing | Rust tests, Proptest, Loom where applicable | Properties, edge cases, and concurrency models |
| Benchmarks | Criterion and YCSB-style workloads | Microbenchmarks plus realistic workload mixes |
| Telemetry | Prometheus, Grafana | Measured latency, throughput and system health |
| Research analysis | Python, NumPy, SciPy | Reproducible comparisons and statistical analysis |
| Dashboard | React, TypeScript, D3 | Visualize live internals, not simulated production metrics |
| Infrastructure | Docker Compose initially | Repeatable local multi-node testing |

Existing databases and event systems may be used as **comparison baselines**, but not as replacements for mechanisms the project intends to implement.

## Proposed repository layout

```text
Axiom/
├── crates/
│   ├── axiom-core/
│   ├── axiom-storage/
│   ├── axiom-index/
│   ├── axiom-query/
│   ├── axiom-network/
│   ├── axiom-replication/
│   ├── axiom-partition/
│   ├── axiom-transaction/
│   ├── axiom-consensus/
│   ├── axiom-adaptive/
│   ├── axiom-server/
│   └── axiom-cli/
├── dashboard/
├── benchmarks/
├── experiments/
├── fault-injection/
├── tests/
├── docs/
│   ├── ddia/
│   ├── architecture/
│   ├── decisions/
│   └── correctness/
├── research/
└── .github/workflows/
```

This is a **proposed layout**. Directories will be introduced as their implementations begin; empty scaffolding will not be confused with completed modules.

## Experimental method

Axiom's performance work will use explicit hypotheses and repeatable workloads.

**Workload dimensions:** read/write ratio, uniform vs. skewed key distributions, concurrency, dataset size, record size, network delay and injected failures.

**Metrics:** throughput (ops/s), p50/p95/p99 latency, write amplification, read amplification, storage footprint, CPU/memory utilization, replication lag and recovery time.

**Research protocol:**

1. Freeze the tested code version, hardware environment, dataset, and workload specification.
2. Measure a strong fixed-policy baseline across repeated trials.
3. Change one policy dimension at a time where practical.
4. Verify durability and consistency acceptance gates before comparing performance.
5. Report variability, regressions, and workloads for which the adaptive policy loses.
6. Preserve configuration, raw measurements, processing scripts, and result provenance.

The central standard is **measured improvement without silently weakening correctness**.

## Definition of done

A feature is only *implemented* when it is integrated. It is only *verified* when its documented acceptance tests pass. It is only *released* when the relevant user-facing or developer-facing workflow is validated.

Each major contribution should include an explanation of the DDIA principle applied, an architectural rationale, tests, and any relevant benchmark evidence.

**No fabricated benchmark results, simulated CI success, or unsupported claims of production readiness.**

## References and intellectual foundation

- Martin Kleppmann, **_Designing Data-Intensive Applications_**, O'Reilly Media (first edition, 2017).
- Diego Ongaro and John Ousterhout, **In Search of an Understandable Consensus Algorithm**, USENIX ATC (2014).
- Patrick O'Neil et al., **The Log-Structured Merge-Tree (LSM-Tree)**, Acta Informatica (1996).
- Brian F. Cooper et al., **Benchmarking Cloud Serving Systems with YCSB**, SoCC (2010).

Axiom is an independent educational and experimental implementation. It is not affiliated with or endorsed by the book's author or publisher. Explanations are original engineering notes, not reproductions of book chapters.

---

<div align="center">

**AXIOM** · Read → Reason → Build → Break → Measure → Improve

Designed and developed by **Prisha Srivastava**

</div>
