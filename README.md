# Engineering Blueprints

> Generalized, product-agnostic architecture patterns extracted from production systems. Each blueprint is self-contained and portable — no project-specific references.

## Contents

| # | Blueprint | Domain | Core Problem Solved |
|---|-----------|--------|-------------------|
| 1 | [Runtime Manifest Control Plane](./01-runtime-manifest-control-plane.md) | Frontend/Infra | Deploy-time config normalization into a single runtime gate |
| 2 | [Page-Model GraphQL](./02-page-model-graphql.md) | API/Frontend | Backend-shaped payloads that eliminate client-side joins |
| 3 | [Collector-Processor-PreAggregation Pipeline](./03-collector-processor-preaggregation.md) | Data Infra | Scalable event indexing with write isolation and read unification |
| 4 | [Two-Pass Event Router](./04-two-pass-event-router.md) | Indexing | Hybrid topic/address filtering for heterogeneous event streams |
| 5 | [Precomputed Snapshot Materialization](./05-precomputed-snapshot-materialization.md) | Data Serving | O(1) reads via write-path aggregation |
| 6 | [Phase-Based Orchestration](./06-phase-based-orchestration.md) | DevOps/Infra | Independently re-runnable deployment phases with crash recovery |
| 7 | [Deployment-Driven Bootstrap](./07-deployment-driven-bootstrap.md) | Infra | Deployer → indexer handshake with oracle anchoring |
| 8 | [Accounting-Custody Separation](./08-accounting-custody-separation.md) | Smart Contracts | Protocol debt accounting decoupled from user asset custody |
| 9 | [Hub-Spoke Execution Engine](./09-hub-spoke-execution-engine.md) | Smart Contracts | Router owns custody; engines own deterministic accounting |
| 10 | [Deny-By-Default API Edge](./10-deny-by-default-api-edge.md) | Security | Explicit allowlist routing with internal/public surface separation |
| 11 | [Readiness and Observability Contract](./11-readiness-observability-contract.md) | Operations | Canonical status rows driving health, readiness, and dashboards |
