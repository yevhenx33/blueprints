# Blueprints

This repository stores **best-practice blueprints**: reusable, opinionated patterns that can be injected into future AI-assisted design sessions to escape the "average safe answer" and reach more original solutions.

The goal is not to collect generic advice. Each blueprint should preserve a proven approach from a domain, industry, craft, or operating model so it can be deliberately used as a **context path** when solving unrelated problems.

## Why this exists

Large language models are excellent at producing reliable, familiar solutions. That makes them useful, but it can also pull strategy, architecture, product, and research work toward mean-reversion: the most common pattern wins.

This repo counteracts that by keeping a library of high-signal patterns such as:

- aerospace fault isolation
- financial risk controls
- hospital triage and escalation
- manufacturing poka-yoke mistake-proofing
- military after-action reviews
- marketplace liquidity playbooks
- scientific peer review and replication
- software architecture reference designs
- urban planning resilience principles

When a future task needs bolder thinking, pull one or more blueprints into the prompt and ask the model to reason through the problem using those lenses.

## What counts as a blueprint

A blueprint is a structured pattern that captures:

1. **The problem shape** it solves.
2. **The underlying principles** that make it work.
3. **The operating model**: roles, flow, decision points, controls, and feedback loops.
4. **Failure modes** and mitigations.
5. **Transfer rules**: where it can be applied outside its original domain.
6. **Anti-patterns**: where the pattern becomes harmful or over-engineered.
7. **Prompt triggers**: compact phrases that can activate the context path in future AI work.

## Repository layout

```text
blueprints/
  *.md                    Deep-dive best-practice blueprints
patterns/
  *.md                    Smaller reusable cross-industry patterns
adr/
  *.md                    Architecture/organizational decisions about this repo
templates/
  blueprint-template.md   Canonical format for new blueprints
```

## How to use a blueprint with an LLM

1. Pick one to three blueprints that are intentionally different from the target problem.
2. Paste the relevant sections into the model context.
3. Ask the model to map principles first, not copy surface details.
4. Force contrast: ask what the blueprint would recommend that the default industry answer would avoid.
5. Ask for risks, failure modes, and a safe-to-try first experiment.

Example prompt:

```text
Use the attached aerospace fault-isolation and hospital triage blueprints as thinking lenses.
Do not copy their surface implementation details. Extract the control principles and apply them to our SaaS onboarding problem.
Give me three bold designs, explain what is non-obvious about each, and list the failure modes.
```

If your Codex setup includes the `blueprint-methods` skill, it can help find
relevant blueprints and draft updates. Apply changes to the library only when
the task authorizes edits. During a read-only review, report proposed updates
in your findings.

## Blueprint quality bar

A good blueprint is:

- **Specific**: includes concrete mechanisms, not inspirational slogans.
- **Portable**: explains how the principle transfers across domains.
- **Operational**: describes how to run it, measure it, and recover from failure.
- **Opinionated**: names trade-offs and when not to use it.
- **Promptable**: contains concise trigger phrases that can be reused later.

## Current blueprints

- [Finding the Limiting Constraint](blueprints/finding-the-limiting-constraint.md) — distinguish competing causes of delay, estimate recoverable time, and test the complete outcome. The OpenKernel serving winners provide the worked example.
- [Rust Collaboration and Security Gates](blueprints/engineering/22-rust-collaboration-and-security-gates.md) — coordinate owned Rust changes through current approvals, combined-candidate CI, independent checks, isolated privileges, and separately authorized releases.
- [Committed Writer Eligibility](blueprints/engineering/21-committed-writer-eligibility.md) — separate write, election, recovery and read witnesses; persist changes to eligible writers with direction-specific ordering and explicit failure assumptions.
- [Requested Fields With Stable Meaning](blueprints/engineering/20-requested-fields-stable-meaning.md) — delete unnecessary structured generation while independently verifying field compliance, semantic invariance, accuracy, coverage and delivery cost.
- [Directional Connection Lifecycle](blueprints/engineering/19-directional-connection-lifecycle.md) — separate receive EOF, write state, protocol completion, pool reuse and cleanup while preserving ambiguous effects.
- [Server-Owned Presentation Contract](blueprints/engineering/18-server-owned-presentation-contract.md) — share presentation decisions across clients through bounded templates while preserving source identity, compatibility, authorization and unavailable states.
- [Progress-Aware Autoscaling](blueprints/engineering/16-progress-aware-autoscaling.md) — distinguish useful output from retry-driven load and bound scaling against worker readiness, downstream capacity and recovery coverage.
- [Key-Scoped Data Lifecycle](blueprints/engineering/17-key-scoped-data-lifecycle.md) — control distributed encrypted data through scoped keys while verifying cached access, revocation and restored state.
- [Trajectory-Informed Retrieval](blueprints/engineering/15-trajectory-informed-retrieval.md) — learn evidence rankings from completed task traces while preserving exact lookup, source identity and independent task-level evaluation.
- [Intent, Attempts and Observed Effects](blueprints/engineering/14-intent-attempt-and-effect-reconciliation.md) — preserve business intent across retries, reconcile uncertain effects at their owner and verify the required consumer outcome.
- [Virtual Time Driven by Events](blueprints/engineering/13-event-driven-virtual-time.md) — advance isolated test clocks through state-derived events while preserving ordering, bounded work, effect settlement and recovery.
- [Fenced Online Data Migration](blueprints/engineering/12-fenced-online-data-migration.md) — separate snapshot parity, mutation replay, storage-enforced write authority, routing and recovery before retiring a live partition.
- [Composition Coverage Before Optimization](blueprints/composition-coverage-before-optimization.md) — distinguish missing constructions, parameter recovery, candidate retention, and final verification through bounded composition audits and controlled parameter revelation.
- [Atomic Inversion Brutalism](blueprints/cross-industry-atomic-inversion-brutalism.md) — cross-industry method for atomic mapping, mechanism inversion, direct structural implementation, and frozen-oracle verification.
- [Repeated-Region Efficiency](blueprints/openai-repeated-region-efficiency.md) — OpenAI GPT-5.6 pattern for optimizing multiplied costs across inference and agent loops through reuse, deferral, workload-aware tuning, speculation with verification, and system-level measurement.
- [Asynchronous Event-Driven Data Indexing Architecture](blueprints/indexer-processor-collector.md) — collector/processor/pre-aggregation architecture for scalable event indexing.
- [Cross-Industry Context Path Design](blueprints/cross-industry-context-path-design.md) — a method for using practices from distant industries to generate non-obvious AI-assisted ideas.
- [Fault Isolation & Containment Zones](blueprints/aerospace-fault-isolation.md) — aerospace pattern for physically separating system functions into independent failure domains with dissimilar redundancy, FMEA, and graceful degradation hierarchies.
- [Mission Assurance Review Lifecycle](blueprints/aerospace-mission-assurance.md) — aerospace pattern for sequential review gates with structurally independent verification, lien tracking, and heritage-novel classification.
- [Flight Envelope Protection](blueprints/aerospace-envelope-protection.md) — aerospace pattern for embedding hard and soft operational limits into the control layer with control law degradation and sensor voting.
- [Deletion-First Engineering](blueprints/aerospace-deletion-first.md) — SpaceX 5-step process: question requirements, delete components, simplify, accelerate, automate last.
- [Design Freeze & Incremental Evolution](blueprints/aerospace-design-freeze.md) — Soviet Soyuz pattern for extreme reliability through frozen core architecture and margin-only evolution over decades.
- [Massively Parallel Engine-Out Architecture](blueprints/aerospace-engine-out.md) — N1-to-Superheavy lineage: reliability through surplus identical units with designed-in failure tolerance.
- [Reusability-First Architecture](blueprints/aerospace-reusability-first.md) — SpaceX amortization economics: design for 30+ reuse cycles, accept performance tax, build recovery infrastructure as competitive moat.
- [Rapid Iterative Hardware Development](blueprints/aerospace-rapid-iteration.md) — SpaceX epistemology: build-test-fail-learn in weeks, not design-review-certify in years.
- [Vertical Integration as Strategic Architecture](blueprints/aerospace-vertical-integration.md) — SpaceX 85% in-house manufacturing: own the stack to control iteration speed and eliminate vendor boundaries.
- [The Factory Is The Product](blueprints/aerospace-factory-is-product.md) — engineer the production system with product-grade rigor: bottleneck theory, Giga-casting, design-manufacturing collocation.
- [Demand-Side Vertical Integration](blueprints/aerospace-demand-flywheel.md) — the Starlink flywheel: build your own biggest customer to guarantee utilization and fund R&D from recurring revenue.
- [Constraint Reframing](blueprints/aerospace-constraint-reframing.md) — lossless convexification and the hoverslam: solve impossible problems by reformulating the constraint, not fighting it.
- [Platform Moat Through Developer Ecosystem](blueprints/nvidia-platform-moat.md) — NVIDIA CUDA: the software lock-in that made hardware switching an engineering project, not a procurement decision.
- [Hardware-Software Co-Design](blueprints/nvidia-hw-sw-codesign.md) — NVIDIA full-stack: small per-layer advantages compound multiplicatively across co-designed layers (1.3^7 ≈ 6x).
- [Paradigm Bet](blueprints/nvidia-paradigm-bet.md) — NVIDIA CUDA origin: recognizing a domain-constrained technology is actually general-purpose, and investing before the market validates.
- [The Memory Wall](blueprints/nvidia-memory-wall.md) — the real bottleneck is data movement, not computation: roofline model, FlashAttention locality, and memory hierarchy design.
- [Latency-Throughput Inversion](blueprints/nvidia-latency-throughput.md) — 16,000 simple cores > 16 complex cores: trade individual operation speed for collective throughput through batching and parallelism.
- [Information Topology](blueprints/nvidia-information-topology.md) — Jensen's 60 direct reports, no 1:1s, T5T emails: org design as GPU shared-memory broadcast architecture.
- [The Hidden Tax of Heterogeneity](blueprints/nvidia-heterogeneity-tax.md) — warp divergence: in parallel systems, variation destroys efficiency because both branches execute and the straggler determines batch speed.
- [Burning Generality for Speed](blueprints/nvidia-burn-generality.md) — Tensor Core thesis: when one operation is 90% of the workload, dedicate fixed-function resources exclusively to it (Amdahl's Law).
- [Conditional Scaling and Resource Planning](blueprints/nvidia-scaling-law-demand.md) — keep quality, independent cases, approximation error and delivered cost explicit when testing the next resource allocation.
- [Experience-Backward Product Design](blueprints/apple-experience-backward-product-design.md) — define the intended human experience first, then derive the smallest coherent product, technology, and operating model that can deliver it end to end.
- [The Walled Garden as Quality Guarantee](blueprints/apple-walled-garden.md) — Apple's closed ecosystem: control every touchpoint to eliminate fragmentation, malware, and seam-level quality degradation.
- [The Discipline of Omission](blueprints/apple-discipline-of-omission.md) — Jobs killed 70% of Apple's product line: focus is achieved by saying no, not by saying yes.
- [Superlinear Switching Costs Through Device Graph Integration](blueprints/apple-device-graph.md) — Handoff, AirDrop, Continuity: each Apple device makes every other more valuable, O(n²) switching costs.
- [Constraint as Forcing Function](blueprints/apple-constraint-forcing.md) — Apple privacy: on-device processing forced Neural Engine, Core ML, Secure Enclave — architecturally superior to the unconstrained cloud path.
- [The Taste Layer](blueprints/apple-taste-layer.md) — the 1000 micro-decisions (animation curves, haptic response, corner radii) that cannot be spec-sheeted or reverse-engineered; emerges from culture, not specifications.
- [Manufacturing Process as Design Language](blueprints/apple-process-as-design.md) — CNC unibody: the machining process IS the design, not just how you make it. Process mastery creates an exclusive design vocabulary.

## Adding a new blueprint

1. Copy `templates/blueprint-template.md`.
2. Name the file with a short kebab-case title under `blueprints/`.
3. Fill every required section, especially transfer rules and anti-patterns.
4. Add the blueprint to the index in this README.
