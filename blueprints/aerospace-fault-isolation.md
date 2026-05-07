# Fault Isolation & Containment Zones

> A blueprint for physically separating system functions into independent failure domains so that a single fault cannot cascade into catastrophic loss — the foundational safety architecture of every crewed aircraft and spacecraft.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like an aerospace systems safety engineer designing for inevitable component failure.

Trigger phrases:

- `isolate the blast radius`
- `assume this component will fail — what dies with it?`
- `design for graceful degradation, not perfect reliability`
- `separate by failure domain, not by feature`
- `what is the common-mode failure?`

Recommended prompt seed:

```text
Use the aerospace fault isolation blueprint as a thinking lens. Assume that any single component in this system will eventually fail. Map the fault containment regions: what is physically separated, what shares a failure domain, and what cascade paths exist? Then redesign to eliminate the worst-case cascades while preserving the ability to continue operating in a degraded mode.
```

---

## 2. Problem Shape

Every complex system faces a fundamental tension:

1. **Integration vs. isolation** — Tightly integrated systems are efficient and simple to build, but a single fault can propagate through shared resources (power, memory, network, data) and take down unrelated functions.

2. **Redundancy vs. common-mode failure** — Duplicating a component provides backup capacity, but if both copies share the same design flaw, software bug, power bus, or environmental exposure, they fail simultaneously — exactly when redundancy is needed.

3. **Reliability vs. cost of independence** — True isolation (separate hardware, separate power, separate software teams) is expensive. The default answer is to share infrastructure and "handle errors in code." This works until the shared infrastructure itself is the failure.

The default answer in software engineering is retry logic, circuit breakers, and exception handling — all of which assume the execution environment itself is healthy. Aerospace fault isolation goes deeper: it assumes the execution environment will fail and designs physical boundaries that arrest fault propagation at the hardware, power, and partition level.

---

## 3. Source Domain

- **Industry/domain:** Aerospace systems engineering — commercial aviation (Airbus, Boeing), military aviation (F-22, F-35), spacecraft (NASA, ESA), engine control (FADEC).
- **Typical environment:** Systems where a single in-flight failure can kill hundreds of people, and where repair is impossible until landing. Design lifetime: 20–40 years. Certification cycle: 5–15 years.
- **Stakes:** Loss of life, loss of vehicle (aircraft valued at $100M–$400M, spacecraft at $1B+), regulatory grounding of entire fleets.
- **Why the domain developed this practice:** Early jet-age accidents demonstrated that hydraulic lines routed through the same fuselage channel could all be severed by a single event (e.g., United Airlines Flight 232, 1989 — complete hydraulic failure from uncontained engine failure). The industry responded by mandating physical separation of redundant systems, codified in standards like ARP4754A (development of civil aircraft systems) and ARP4761 (safety assessment).

---

## 4. Core Principles

1. **Fault Containment Regions (FCRs)** — Divide the system into regions with hard boundaries. A fault within one FCR must not propagate to any other FCR. The boundary can be physical (separate hardware, separate power supply), electrical (isolation transformers, optical couplers), or logical (ARINC 653 partitioning in avionics software, where a certified microkernel enforces time and memory isolation between partitions). The critical property: the boundary itself must be simpler and more reliable than anything it protects.

2. **Dissimilar Redundancy** — When redundancy is required, use implementations that do not share design ancestry. Airbus A320 flight control computers use three channels: two programmed in Ada by one team, one programmed in C by a different team, running on different processor architectures. If a software defect exists in the Ada implementation, the C implementation is unlikely to share it. Simple duplication (same code on two servers) provides hardware redundancy but zero protection against software common-mode failures.

3. **Failure Modes and Effects Analysis (FMEA)** — Before the system is built, enumerate every component, every failure mode of that component (open, short, stuck, erroneous output, no output), and the system-level effect of each failure. FMEA is not brainstorming — it is a systematic, row-by-row walkthrough of every part in the system. The output is a matrix that maps each component failure to a severity classification (Catastrophic, Hazardous, Major, Minor, No Safety Effect per ARP4761) and a required mitigation.

4. **Graceful Degradation Hierarchies** — Design the system with explicit operating modes of decreasing capability. Full capability (fail-operational) → reduced capability (fail-safe) → minimum safe state (fail-passive). Each transition is triggered by specific sensor inputs or fault detection, and each mode has pre-defined functionality that is shed. The pilot (or operator) is always informed of the current mode and what capabilities have been lost. The system never silently degrades.

5. **Common-Mode Failure Prevention** — Actively hunt for shared dependencies that would cause simultaneous failure of redundant systems. Categories: same software version, same hardware batch, same power bus, same physical routing path, same environmental exposure (lightning, bird strike, fire zone), same maintenance procedure (if a technician can make the same mistake on all three channels during one maintenance event, the redundancy is illusory). Mitigation: physical separation, design diversity, temporal diversity (staggered maintenance), and procedural barriers.

6. **Fail-Silent over Fail-Noisy** — A failed component that produces no output is far safer than one that produces plausible but incorrect output. Byzantine failures (a component that sometimes gives the right answer and sometimes gives a wrong answer) are the hardest to detect and the most dangerous to system integrity. Design components to either produce a correct, validated output or to produce nothing — and design downstream consumers to handle silence.

---

## 5. Operating Model

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SYSTEM DESIGN PHASE                               │
│                                                                      │
│  1. Functional Hazard Assessment (FHA)                               │
│     → Identify top-level functions                                   │
│     → Classify failure severity per function                         │
│        (Catastrophic / Hazardous / Major / Minor / NSE)              │
│                                                                      │
│  2. Preliminary System Safety Assessment (PSSA)                      │
│     → Fault Tree Analysis (top-down: what combinations cause hazard) │
│     → Allocate safety requirements to subsystems                     │
│     → Define required independence level between subsystems          │
│                                                                      │
│  3. Fault Containment Region Design                                  │
│     → Draw FCR boundaries on the architecture                       │
│     → Verify: does any single failure cross an FCR boundary?         │
│     → If yes: add isolation mechanism or redesign                    │
│                                                                      │
│  4. FMEA (bottom-up, per component)                                  │
│     → For each component: enumerate failure modes                    │
│     → For each failure mode: trace system-level effect               │
│     → For each effect: verify severity ≤ allocated requirement       │
│     → If not: add redundancy, monitoring, or containment             │
│                                                                      │
│  5. Common-Mode Analysis (CMA)                                       │
│     → Cross-check all redundant paths for shared dependencies        │
│     → Categories: design, manufacturing, installation, environment   │
│     → Eliminate or mitigate each identified common mode               │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    RUNTIME OPERATION                                  │
│                                                                      │
│  FCR A ◄──────► Voter/Monitor ◄──────► FCR B ◄──────► FCR C         │
│  (Channel 1)         │              (Channel 2)     (Channel 3)      │
│                      │                                                │
│                      ▼                                                │
│              ┌──────────────┐                                        │
│              │  Mode Logic   │                                        │
│              │              │                                         │
│              │  All agree → NORMAL (full authority)                   │
│              │  1 disagrees → DEGRADED (that channel voted out)       │
│              │  2 disagree  → DIRECT (minimum safe mode)             │
│              │  All fail    → REVERSION (mechanical/analog backup)    │
│              └──────┬───────┘                                        │
│                     │                                                 │
│                     ▼                                                 │
│              ┌──────────────┐                                        │
│              │  Annunciation │  ← Crew/operator always informed      │
│              │  & Logging    │  ← Fault recorded for maintenance     │
│              └──────────────┘                                        │
└─────────────────────────────────────────────────────────────────────┘
```

### Actors and Roles

| Role | Responsibility |
|------|---------------|
| Systems Safety Engineer | Conducts FHA, PSSA, FMEA, CMA. Owns the safety case. |
| Design Engineer | Implements FCR boundaries, redundancy architecture, and degradation modes. |
| Independent Assessor | Reviews FMEA completeness and FCR boundary adequacy. Not part of the design team. |
| Certification Authority | (FAA, EASA) Approves the safety case before the system can fly. |
| Flight Crew / Operator | Informed of degradation mode. Makes operational decisions within degraded capabilities. |
| Maintenance | Uses fault logs to identify and replace failed components between missions. |

### Metrics

| Metric | Definition | Target (typical) |
|--------|-----------|-------------------|
| Failure rate per flight hour | Probability of a specific failure mode per hour of operation | 10⁻⁹ for catastrophic, 10⁻⁷ for hazardous (per ARP4761) |
| FCR boundary coverage | % of system functions with defined containment boundaries | 100% for safety-critical functions |
| FMEA completeness | % of components with all failure modes enumerated | 100% for DAL A/B components |
| Common-mode residual | Number of unmitigated shared dependencies between redundant channels | 0 for catastrophic-severity functions |
| Mean time to detect fault | Time between fault occurrence and mode transition | < 1 computational cycle for flight-critical |

---

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| Fault Containment Region (separate hardware, power, wiring) | Draw hard boundaries around failure domains; a fault inside a region cannot escape | **Microservices:** Process isolation + separate databases per bounded context. **DeFi:** Protocol-isolated storage tables (a bug in Protocol A cannot corrupt Protocol B's state). **Organizations:** Team failure boundaries — one team's outage does not cascade to other teams' SLAs. |
| Dissimilar Redundancy (different teams, languages, processors) | Redundant implementations must not share design ancestry | **Software:** Run critical validation logic in two languages (e.g., Python prototype + Rust production) and compare outputs. **Smart Contracts:** Use two independent oracle providers; if both agree, proceed; if they diverge, halt. **ML:** Ensemble models from different architectures to reduce correlated failure. |
| FMEA (systematic failure enumeration per component) | Before building, enumerate every component's failure modes and trace to system-level effect | **API Design:** For each external dependency, list: timeout, bad data, rate limit, auth failure, schema change. Map each to user-visible impact. **Product Launch:** For each launch dependency (payment processor, CDN, auth provider), enumerate failure modes and define fallback. |
| Graceful Degradation (fail-operational → fail-safe → fail-passive) | Define explicit operating modes with pre-planned capability shedding | **Web Application:** Full mode → read-only mode (writes queue) → maintenance page. Each mode is a designed state, not an error. **Trading System:** Full trading → new orders blocked (existing positions managed) → emergency close-only mode. |
| Common-Mode Analysis (hunt for shared single points of failure) | Actively seek hidden shared dependencies between things you believe are independent | **Cloud Infrastructure:** Two "independent" services in the same AWS AZ share a power feed. **CI/CD:** Two "independent" test suites that both depend on the same mock server. **DeFi:** Two "independent" oracles that both source from the same upstream API. |
| Fail-Silent design (no output preferred over wrong output) | A component that produces nothing is safer than one that produces plausible garbage | **Data Pipelines:** If a processor cannot validate its output, emit nothing and alert — do not insert unvalidated rows. **AI Agents:** If confidence is below threshold, refuse to act rather than guess. **API:** Return 503 (unavailable) rather than 200 with stale/corrupt data. |
| Voter/Monitor (cross-check redundant channels) | Use independent comparison to detect when one channel has diverged | **Database:** Read from replica, compare against primary for critical queries. **Financial:** Dual-entry bookkeeping — every transaction must balance. **Smart Contracts:** Invariant checks (totalSupply == sum of all balances) executed on every state transition. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| FCR boundary violation — a fault escapes its containment region through an unanticipated shared resource (shared memory, shared network, shared clock) | Cascading failures that affect functions in different "independent" regions simultaneously | Formal boundary analysis during design. Runtime: monitor each FCR independently; if two FCRs fail within the same time window, investigate shared dependency. |
| Common-mode failure — redundant channels fail simultaneously because they share a design defect, environmental exposure, or maintenance error | All channels producing the same wrong answer (undetectable by voting) | Dissimilar redundancy (different code, different hardware). Staged maintenance (never service all channels in one maintenance event). Environmental testing across the full operating envelope. |
| Byzantine failure — a component produces intermittently correct output, passing voter checks unpredictably | Intermittent disagreements between channels that self-resolve, creating "nuisance faults" that operators learn to ignore | Byzantine Fault Tolerant (BFT) voting requires 3f+1 channels to tolerate f Byzantine faults. For 1 Byzantine fault, 4 channels are needed. Alternatively: fail-silent design with self-checking pairs. |
| Over-isolation — system is so partitioned that cross-cutting functions (logging, time synchronization, alerting) cannot operate | Monitoring gaps, divergent clocks between partitions, inability to correlate events across FCRs | Design a minimal, highly-assured "cross-domain service" for shared infrastructure needs. This service is itself an FCR with the highest assurance level. Keep it extremely simple. |
| Degradation mode confusion — operator does not understand what capabilities remain in the current mode | Operator attempts actions that are unavailable in the degraded mode; operator does not know the system is degraded | Unambiguous annunciation: current mode name, lost capabilities listed explicitly, remaining capabilities confirmed. Mode transitions are logged and alerted, never silent. |
| FMEA incompleteness — a failure mode was not anticipated | System-level failure from a component failure that has no entry in the FMEA matrix | FMEA review by an independent assessor. Systematic use of failure mode taxonomies (open, short, stuck, erratic, no output). Post-incident FMEA update as a mandatory step in every failure investigation. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The system is genuinely simple and has no redundancy requirements.** A single-user CLI tool does not need fault containment regions. Applying this pattern to trivial systems adds cost without safety benefit.
- **Speed of iteration matters more than failure containment.** Early-stage prototypes and hackathon projects should fail fast and loudly, not degrade gracefully. Isolation adds architectural rigidity.
- **The failure consequence is trivially recoverable.** If the worst case is "user refreshes the page," full FMEA is overkill. Reserve this for systems where failure has material, irreversible, or safety consequences.
- **You are using isolation to avoid fixing root causes.** If a component fails frequently, the answer is to fix it, not to build progressively more elaborate containment around it.

Common bad implementations:

- **Cargo-culting "microservices" as fault isolation** — Splitting a monolith into 50 services that all share the same database, the same Kubernetes cluster, and the same deployment pipeline does not create fault containment regions. It creates 50 components with one shared failure domain.
- **Redundancy without independence** — Running two copies of the same binary on two VMs in the same availability zone, deployed from the same CI pipeline, reading from the same database. This is duplication, not redundancy.
- **FMEA as a checkbox exercise** — Creating an FMEA spreadsheet once during design and never updating it. A living FMEA is updated after every incident and reviewed at every design change. A dead FMEA is a compliance artifact that prevents nothing.
- **Silent degradation** — The system enters a degraded mode but does not inform the operator. Users continue to believe they have full capability until they attempt an action that fails. Every mode transition must be annunciated.

---

## 9. Bold-Idea Prompts

```text
Map the fault containment regions in our current architecture. For each region, name exactly what fails if that region goes down, and what continues to operate. Where are the hidden shared dependencies between regions?
```

```text
Apply dissimilar redundancy to our most critical validation logic. What would it look like to implement the same check in a second language or framework, run both, and compare? What class of bugs would this catch that unit tests cannot?
```

```text
Conduct a software FMEA on our three most critical external dependencies. For each: enumerate the failure modes (timeout, bad data, rate limit, auth revocation, schema change), classify the severity of each, and define the mitigation we would need before launch.
```

```text
Design our system's graceful degradation hierarchy. What are the named operating modes (full → degraded → minimum safe → offline)? For each mode: what capabilities are shed, what is the trigger to transition, and how is the operator informed?
```

```text
Run a common-mode analysis on our "redundant" systems. If our primary and backup share the same cloud provider, the same DNS resolver, the same TLS certificate authority, or the same upstream data source — they are not redundant. List every shared dependency and decide which ones to eliminate.
```

---

## 10. Example Applications

1. **DeFi Protocol Data Pipeline** — An event indexer that tracks multiple lending protocols applies the FCR pattern by writing each protocol's data to a physically separate database table. If Protocol A's decoder has a bug that produces corrupt data, the operator truncates and reprocesses Protocol A's table without touching Protocol B's data. The canonical read layer (a SQL UNION view) provides unified access, but writes are physically impossible through the view — the isolation boundary is enforced by the storage engine, not by application logic.

2. **Multi-Cloud SaaS Platform** — A payment processing system applies dissimilar redundancy by running its fraud detection model in two independent implementations: a Python scikit-learn model on AWS and a Rust implementation on GCP. Both score every transaction; if they disagree beyond a threshold, the transaction is flagged for manual review. This catches both infrastructure failures (one cloud goes down) and model bugs (a software defect in one implementation).

3. **AI Agent Permission System** — An autonomous agent framework applies the graceful degradation hierarchy: Normal mode (agent can read, write, execute, and deploy), Restricted mode (agent can read and write but not deploy — triggered by anomaly detection), Read-Only mode (agent can query but not modify — triggered by budget threshold breach), Suspended mode (agent cannot act — triggered by safety violation). Each mode transition is logged, the operator is notified, and the agent's UI clearly displays the current mode and the reason for restriction.

4. **Organizational Incident Response** — A platform team applies FCR boundaries to on-call rotations: the database team, the API team, and the frontend team each have independent on-call schedules, independent runbooks, and independent escalation paths. A database incident does not page the frontend on-call. Common-mode analysis reveals that all three teams use the same PagerDuty account — a PagerDuty outage would silence all alerting. Mitigation: a secondary alerting channel (SMS gateway) that is independent of PagerDuty.

---

## 11. Summary

Aerospace fault isolation is built on one premise: components will fail, and the only question is what fails with them. The practice of dividing systems into fault containment regions with hard boundaries, using dissimilar redundancy to prevent common-mode failures, conducting systematic FMEA to anticipate every failure path, and designing explicit degradation hierarchies ensures that inevitable component failures produce manageable degradation rather than catastrophic collapse. The transferable insight is not "add redundancy" — it is "verify that your redundancy is actually independent, enumerate what each failure kills, and design named operating modes for every level of degradation."
