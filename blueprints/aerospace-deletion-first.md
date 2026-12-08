# Deletion-First Engineering

> A blueprint for achieving superior system performance by ruthlessly eliminating requirements, components, and processes before optimizing what remains — the engineering methodology behind SpaceX's cost and cycle-time dominance in launch vehicles.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like a SpaceX principal engineer who assumes every requirement is guilty until proven innocent and every component is a candidate for removal.

Trigger phrases:

- `the best part is no part — what can we delete?`
- `question the requirement before optimizing the implementation`
- `if you're not occasionally adding things back, you haven't deleted enough`
- `are we digging the grave faster, or should we stop digging?`
- `simplify before you accelerate, accelerate before you automate`

Recommended prompt seed:

```text
Use the deletion-first engineering blueprint as a thinking lens. Before optimizing any component of this system, run the 5-step process: (1) challenge every requirement — who asked for it, and does physics require it? (2) delete components and processes — what can be removed entirely? (3) simplify what remains. (4) accelerate the cycle time. (5) automate last. Show what the system looks like after each step, and identify which "essential" requirements are actually cargo-culted conventions.
```

---

## 2. Problem Shape

Every engineering organization faces a compounding problem:

1. **Requirements accumulate, never shrink** — Each stakeholder adds requirements. Nobody removes them. Over time, the system carries the fossilized preferences of people who left the company years ago. The default answer is to treat all requirements as given and optimize the implementation. But optimizing the implementation of a requirement that should not exist is the most expensive form of waste — you invest engineering effort in building something perfectly that should never have been built.

2. **Components accrete, never simplify** — Each problem is solved by adding a new component: a new service, a new library, a new config flag, a new middleware layer. The default answer is to manage complexity through abstraction. But abstraction does not remove complexity — it hides it. The hidden complexity still contributes failure modes, maintenance burden, and cognitive load.

3. **Process expands, never contracts** — Each incident spawns a new process step. Each compliance requirement adds a new gate. Each new tool adds a new workflow. The default answer is to automate the process. But automating an inefficient process hardwires the inefficiency — you build infrastructure to do the wrong thing faster.

The SpaceX 5-step engineering process, formalized across the Falcon 9 and Starship programs, inverts this default by mandating that deletion precedes optimization, simplification precedes acceleration, and acceleration precedes automation. The most dramatic application: Starship's material switch from carbon fiber composite ($135/kg effective cost after 35% scrap rate, specialized autoclaves, limited workforce) to 304L stainless steel (~$3/kg, standard welding, abundant workforce, superior cryogenic and high-temperature properties). The "obvious" aerospace answer — carbon fiber for weight savings — was the wrong requirement. The right question was: what material minimizes total system cost including manufacturing, iteration speed, thermal protection, and reusability?

---

## 3. Source Domain

- **Industry/domain:** SpaceX launch vehicle and spacecraft engineering (Falcon 1, Falcon 9, Dragon, Starship), with intellectual lineage from lean manufacturing (Toyota Production System) and first-principles physics reasoning.
- **Typical environment:** A vertically integrated aerospace company (~80–85% in-house manufacturing) operating under extreme cost pressure (10x cost reduction vs. incumbents), extreme iteration speed (multiple Starship prototypes built and tested per quarter), and existential program risk (company survival depended on Falcon 1 Flight 4 succeeding after three consecutive failures).
- **Stakes:** Company survival ($100M+ per development cycle), human spaceflight safety (Crew Dragon), national launch capability (DoD contracts), and the economic viability of multi-planetary civilization (Starship's entire thesis depends on cost-per-kg to orbit dropping by 100x).
- **Why the domain developed this practice:** Traditional aerospace (cost-plus contracting, requirements-driven design, multi-year review cycles) produces extraordinarily reliable but extraordinarily expensive systems. The Space Shuttle cost ~$1.5B per launch. SpaceX needed to achieve ~$60M per launch (Falcon 9) and is targeting ~$2M per launch (Starship). This 100–1000x cost reduction is impossible through incremental optimization of the traditional approach — it requires eliminating entire categories of cost, which means eliminating the requirements and components that generate those costs.

---

## 4. Core Principles

1. **Make Requirements Less Dumb** — Every requirement must be attached to a named person, not a department. "The legal team requires X" is not valid — which specific person on the legal team, and can they explain why physics or regulation demands it? Many requirements originate from reasonable-sounding but obsolete assumptions, or from one person's preference that became institutional doctrine. The test: if the named person cannot defend the requirement against first-principles challenge, it is a candidate for deletion. This does not mean all requirements are wrong — it means all requirements must earn their survival through justification, not through incumbency.

2. **Delete the Part or Process** — After challenging requirements, actively delete components and process steps. The heuristic: if you are not occasionally adding back something you deleted because you went too far, you are not deleting enough. This is uncomfortable because deletion feels risky — what if we need it? The counterargument: every component you keep contributes weight (literal or metaphorical), failure modes, maintenance cost, and cognitive load. The cost of keeping an unnecessary component forever exceeds the cost of occasionally re-adding a deleted one. SpaceX deleted the entire interstage fairing separation system on Starship by using hot-staging (lighting the upper stage engines before stage separation), eliminating a complex mechanical system and its associated failure modes.

3. **Simplify or Optimize (Only After Deletion)** — Only after the requirement has been validated and the unnecessary parts deleted should you optimize what remains. Optimizing before deleting is the cardinal sin: you spend engineering effort making a component 30% more efficient that should have been removed entirely. The Starship material decision exemplifies this — rather than optimizing the carbon fiber layup process (which would have been the "obvious" improvement), SpaceX questioned whether carbon fiber was the right material at all, and found that stainless steel was superior across the full trade space (cost, thermal properties, cryogenic strength, manufacturing speed, workforce availability, inspectability).

4. **Accelerate Cycle Time (Only After Simplification)** — Once the design is lean and simple, speed up the build-test-learn cycle. This is where SpaceX's iterative hardware development diverges most sharply from traditional aerospace: instead of spending years in design review before building hardware, SpaceX builds hardware early, tests it (often destructively), and incorporates learnings into the next iteration. Starship prototypes SN1 through SN15 were built and tested (many explosively) at a pace that would be inconceivable under traditional aerospace program management. The principle: a fast cycle of build-break-learn produces more knowledge per dollar than a slow cycle of design-review-certify, provided the system is simple enough that each iteration is cheap.

5. **Automate Last** — Automation is the final step, not the first. Automating a process that has not been questioned, pruned, and simplified locks in all its waste. Every automated step becomes infrastructure that resists change — it has monitoring, alerting, runbooks, and ownership. If the step should not exist, all that infrastructure is pure overhead. SpaceX automates manufacturing processes only after the process has been manually optimized, simplified, and proven at rate. The same principle applies to software: do not build a CI/CD pipeline for a workflow that should not exist, a test suite for a feature that should be deleted, or a monitoring dashboard for a service that should be merged into its neighbor.

6. **Vertical Integration as Deletion Enabler** — SpaceX manufactures ~80–85% of its components in-house. This is not merely a cost strategy — it is a deletion strategy. When you control the entire supply chain, you can delete the interfaces between components, merge subsystems that were separate only because they came from separate vendors, and redesign holistically rather than optimizing within vendor-imposed boundaries. The engine turbopump, combustion chamber, and nozzle can be co-designed as one system rather than three procurement contracts. In software: owning the full stack (frontend, backend, infrastructure) enables deletions (removing an API layer, merging two services, eliminating a message queue) that are impossible when each layer is owned by a different team or vendor.

---

## 5. Operating Model

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     THE 5-STEP PROCESS                                    │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  STEP 1: QUESTION REQUIREMENTS                                      │  │
│  │                                                                      │  │
│  │  For every requirement:                                              │  │
│  │    → Who is the named person who created this? (not a department)   │  │
│  │    → Does physics or regulation require it?                         │  │
│  │    → What happens if we remove it?                                  │  │
│  │    → Is this a real constraint or a cargo-culted convention?        │  │
│  │                                                                      │  │
│  │  Output: Requirements classified as KEEP / CHALLENGE / DELETE        │  │
│  └───────────────────────────┬─────────────────────────────────────────┘  │
│                              ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  STEP 2: DELETE                                                      │  │
│  │                                                                      │  │
│  │  For every component and process step:                               │  │
│  │    → What breaks if this is removed? (test empirically, not          │  │
│  │       theoretically — many "essential" components are not)           │  │
│  │    → If removal is irreversible, can we disable first?              │  │
│  │    → Heuristic: if you haven't added something back recently         │  │
│  │       because you deleted too aggressively, you're not deleting     │  │
│  │       enough                                                         │  │
│  │                                                                      │  │
│  │  Output: Reduced component count, reduced process steps              │  │
│  └───────────────────────────┬─────────────────────────────────────────┘  │
│                              ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  STEP 3: SIMPLIFY                                                    │  │
│  │                                                                      │  │
│  │  For everything that survived deletion:                              │  │
│  │    → Can two components merge into one?                              │  │
│  │    → Can a complex mechanism be replaced by a simpler one?          │  │
│  │    → Can a "better" material/tool/framework be replaced by a        │  │
│  │       "worse" one that is cheaper, more available, or easier         │  │
│  │       to work with? (stainless steel over carbon fiber)             │  │
│  │                                                                      │  │
│  │  Output: Fewer, simpler components with lower total system cost     │  │
│  └───────────────────────────┬─────────────────────────────────────────┘  │
│                              ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  STEP 4: ACCELERATE                                                  │  │
│  │                                                                      │  │
│  │  Now that the system is lean:                                        │  │
│  │    → Shorten the build-test-learn cycle                              │  │
│  │    → Build hardware/software early and test with real loads          │  │
│  │    → Prefer fast destructive tests over slow theoretical analysis   │  │
│  │    → "If you're digging your grave, don't dig faster" — only        │  │
│  │       accelerate a process that should exist                         │  │
│  │                                                                      │  │
│  │  Output: Faster iteration with cheaper per-cycle cost               │  │
│  └───────────────────────────┬─────────────────────────────────────────┘  │
│                              ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │  STEP 5: AUTOMATE                                                    │  │
│  │                                                                      │  │
│  │  Only after the process is proven lean and fast:                     │  │
│  │    → Automate repetitive manual steps                                │  │
│  │    → Build monitoring for the automated process                     │  │
│  │    → Do NOT automate steps that should have been deleted            │  │
│  │    → Automation is infrastructure — it resists future deletion      │  │
│  │                                                                      │  │
│  │  Output: Automated lean process                                     │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  CRITICAL RULE: The steps must be executed IN ORDER.                      │
│  Optimizing before deleting is waste.                                     │
│  Accelerating before simplifying is dangerous.                           │
│  Automating before all of the above locks in waste permanently.          │
└──────────────────────────────────────────────────────────────────────────┘
```

### Actors and Roles

| Role | Responsibility |
|------|---------------|
| Requirement Owner (named individual) | Defend why their requirement should exist against first-principles challenge. If they cannot, the requirement is deleted. |
| Design Engineer | Execute steps 2–3: propose deletions and simplifications. Must have authority to challenge requirements from any department. |
| Test Engineer | Execute step 4: design fast, cheap tests that validate deletion decisions empirically. |
| Process Owner | Resist premature automation (step 5). Ensure the process is lean before any automation infrastructure is built. |
| Technical Leadership | Enforce step ordering. Prevent teams from skipping to optimization or automation. |

### Metrics

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Part count delta | Components in current version vs. previous version | Should trend downward in early design phases. Increasing part count is a red flag. |
| Requirement deletion rate | % of inherited requirements removed per design cycle | A healthy rate is 10–30%. Zero deletion means nobody is challenging requirements. |
| Add-back rate | % of deleted items that were re-added because deletion went too far | Target ~5–10%. Zero add-backs means you're not deleting aggressively enough. |
| Cycle time | Calendar days from design change to tested hardware/software | Should decrease after steps 1–3 reduce system complexity. |
| Automation ROI | Hours saved by automation / hours spent building automation infrastructure | If ratio < 3:1 over 6 months, the automation was premature. |
| Total system cost | Full lifecycle cost including manufacturing, maintenance, operation, and iteration | The ultimate metric — deletion should reduce this even if individual component cost increases. |

---


### Software evidence: removing a pass-through service

LinkedIn's [2020 identity-service merger](https://www.linkedin.com/blog/engineering/optimization/reducing-latency-and-cost-for-identity-services)
provides a concrete software case. The complete captured article text and six
technical figures were read; its directly cited technical material remains
pending. The identity data service mostly passed reads and writes through to
Espresso, performed limited validation and served only the midtier. The team
found that the datastore owned most scaling challenges. A separate fleet,
network hop and evolving internal API therefore imposed costs without the
assumed independent value. This is a bounded finding about that service;
it does not establish that microservices generally should be merged.

The team first embedded the existing REST service code as a local library,
keeping the midtier's public API unchanged. That preserved a cheaper path to
validate the design before cleaning the abstraction. They ramped within one
datacenter at a time, retained a fast routing rollback, retired the old hosts,
then removed the REST exposure classes. The temporary adapter was a migration
step with a removal condition, not a second permanent system.

Their source experiment compared copied read-only traffic using Dark Canary.
Reported improvements were 14% at p50, 6.9% at p90 and 9.6% at p99; p90 values
were 26.67 ms and 24.84 ms. They reported lower allocation and decommissioned
capacity exceeding 12,000 cores and 13,000 GB of memory. Those are historical
source results, not a locally reproduced experiment or a savings forecast.
The canary diagram shares the Espresso datastore between paths. Copying reads
can still consume shared capacity; do not transfer the article's no-impact
claim without bounding destination load. Cropped graph axes and redacted
series labels do not support invented finer measurements.

A proposed transfer has five explicit checks:

1. Map every caller and obligation at the proposed deletion boundary. Retain
   validation, authorization, ordering, errors, resource isolation and recovery
   even if their former deployment boundary disappears. An unchanged API
   signature alone does not prove equivalent behavior.
2. Keep the current implementation available while testing an in-process
   path. Freeze inputs, versions, resource ceilings and an independent expected
   result. Include rejected, missing and invalid requests, dependency failure
   and concurrent updates, rather than comparing only successful latency.
3. Replay bounded read traffic where permitted. Verify that reads have no
   hidden side effects and budget shared datastore load. Do not duplicate
   production writes for parity without an isolated effect boundary and
   explicit authority. Source behavior must not imply permission locally.
4. Ramp only after correctness and required consumers pass. Retain the old
   route, artifact and required state until the agreed rollback boundary.
   Moving validation into a neighbor can enlarge its failure domain and
   change deployment coupling; measure those costs as well as the removed hop.
5. Retire the old fleet only when its caller census, rollback requirement and
   retained recovery coverage permit it. Remove the temporary wrapper and
   obsolete configuration after cutover. A flag at zero does not prove that
   the old hosts, credentials or duplicate processing costs are gone.

Requirement questioning proposes a change; it does not waive an accepted
outcome. A missing owner, low usage or a cheaper implementation grants no
permission to discard required freshness, delivery, safety or recovery. Any
such revision needs explicit agreement before the dependent deletion. This
qualification also applies to the illustrative applications below.

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| Questioning every requirement ("who asked for this?") — attach a named person, not a department | Requirements must be individually justified; institutional inertia is not justification | **Software features:** Every feature request must have a named customer or named internal stakeholder. "Users want X" is not valid — which specific users, measured how? **Smart contracts:** Every parameter (fee, threshold, delay) must have a justification traceable to a named design decision, not "it was in the template." **Process:** Every meeting, report, and approval step must have a named beneficiary. If the beneficiary cannot articulate why they need it, delete the step. |
| "The best part is no part" — delete components before optimizing them | The most reliable, cheapest, fastest component is the one that does not exist | **Microservices:** Before optimizing a slow service, ask: should this service exist? Can its function be absorbed into an adjacent service? **API:** Before versioning an endpoint, ask: does anyone call it? Can we delete it? **Database:** Before indexing a slow query, ask: does the query need to exist? Is the data it returns actually used? **Smart contracts:** Before optimizing gas on a function, ask: can the function be removed? Can two functions merge? |
| Stainless steel over carbon fiber — choose the "worse" material that simplifies the total system | Optimizing one dimension (weight, performance) at the expense of total system cost is a trap | **Technology choices:** Choose the "boring" technology (PostgreSQL over CockroachDB, Go over Rust, monolith over microservices) if it simplifies hiring, debugging, deployment, and iteration — even if it is "worse" on a single benchmark. **Infrastructure:** Use a managed service (higher per-unit cost) over self-hosted (lower per-unit cost but higher total ownership cost including operations, maintenance, and on-call). |
| Hot-staging (deleting the interstage separation mechanism by changing the staging sequence) | Rethink the interface between subsystems; the separator itself may be unnecessary if the handoff protocol changes | **Software:** Can the message queue between Service A and Service B be eliminated if A calls B directly? Can the API gateway be eliminated if the frontend calls backend services directly? Can the ORM be eliminated if the application writes raw SQL? The intermediary exists because of an assumed interface — question the interface. |
| Vertical integration (build in-house to enable cross-boundary deletion) | Owning the full stack allows you to delete interfaces, merge subsystems, and optimize globally instead of locally | **Platform teams:** If you own both the API and the frontend, you can delete the BFF (Backend for Frontend) layer. If you own both the database and the query engine, you can delete the caching layer by designing the database to serve queries directly. **DeFi:** If you control both the oracle and the consumer, you can eliminate the aggregation middleware. |
| Iterative hardware testing (build-break-learn at flight rate) | Fast empirical testing produces more knowledge per dollar than slow theoretical analysis, provided each iteration is cheap | **Software deployment:** Deploy to production early with feature flags rather than spending months in staging. Ship an imperfect v1, measure, and iterate. **Research:** Run small experiments before large experiments. A cheap experiment that disproves a hypothesis saves the cost of the expensive experiment. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Deleting something load-bearing — a requirement or component that looked unnecessary turns out to be critical | System failure shortly after a deletion; frantic re-addition under time pressure | Before deleting, test empirically: disable the component (feature flag, shadow mode) and observe. If the system is healthy for a defined period, delete permanently. Always maintain the ability to re-add quickly. |
| Deletion theater — the team performs step 2 (deletion) as a ritual without genuine challenge; obvious deletions are made, but politically protected requirements survive | Deletion rate is high for trivial items but zero for complex, cross-team requirements. The difficult deletions are never proposed. | Technical leadership must personally challenge the hardest requirements — the ones owned by senior stakeholders or embedded in compliance frameworks. If leadership only deletes easy things, the team will too. |
| Premature acceleration — the team skips to step 4 (go faster) before completing steps 1–3 (question, delete, simplify) | Cycle time decreases but defect rate increases; the team is "digging the grave faster" | Enforce step ordering as a gate: present evidence of deletion and simplification before approving acceleration investments. |
| Premature automation — the team builds infrastructure to automate a process that should not exist | The automated system is expensive to build, expensive to maintain, and resists future changes; the team cannot delete the process because "we just built the automation" | Require a manual operating period (e.g., 3 months) for any new process before approving automation investment. If the manual process survives and stabilizes, then automate. |
| Deletion as excuse for under-engineering — the team uses "the best part is no part" to justify skipping necessary safety mechanisms, tests, or validations | Safety-critical components are deleted alongside genuinely unnecessary ones; "we deleted the tests because the best test is no test" | Deletion applies to requirements and components, not to validation. The test: does physics or safety require this? If yes, it survives deletion. Deletion is for cargo-culted conventions, not for fundamental constraints. |
| Local optimization trap — optimizing one component's cost/performance while increasing total system cost | One team proudly reduces their component cost by 40%, but the change requires three other teams to add complexity, interfaces, or workarounds | Measure total system cost, not component cost. The "worse" material (stainless steel) was a better system-level choice despite being "worse" on weight. Every deletion or simplification must be evaluated at the system level. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The requirements are genuinely load-bearing and well-justified.** Deletion-first is a methodology for challenging unexamined assumptions, not for ignoring physics. If a safety requirement has been derived through formal analysis (FMEA, fault tree), deleting it requires a corresponding update to the safety case — not just an engineer's intuition that it's unnecessary.
- **The system is in a regulated environment where requirement traceability is legally mandated.** In DO-178C (airborne software), FDA 21 CFR Part 820 (medical devices), or SOX compliance, requirements cannot be unilaterally deleted — they must be formally decommissioned through the change control process. Deletion-first can still be applied, but within the regulatory framework, not around it.
- **The team does not have the authority or context to challenge requirements.** If requirements come from an external customer contract with penalty clauses, or from a regulatory body, the team cannot delete them — they can only negotiate. Deletion-first requires organizational authority commensurate with the scope of what is being deleted.
- **You are in the exploitation phase, not the exploration phase.** Once a system has been proven, simplified, and scaled, stability becomes more valuable than further deletion. Over-deleting in a mature production system can introduce regressions that cost more than the complexity savings.

Common bad implementations:

- **"We deleted the tests"** — Deletion applies to requirements and components, not to validation of the remaining requirements. If a component survives deletion, its tests survive too.
- **"We deleted the documentation"** — Documentation of design decisions (especially deletion decisions and their rationale) is itself a requirement that passes the first-principles test: future engineers need to understand why something was removed.
- **"We chose the simplest technology"** — Simplicity is step 3, not step 1. If you jump to "use the simplest tool" without first questioning whether the task should exist (step 1) and whether the component should exist (step 2), you optimize the wrong thing simply.
- **"We deleted it and moved on"** — Deletion without measurement is not engineering. Track what happens after deletion. If nothing breaks for a defined observation period, the deletion is validated. If something breaks, re-add and learn.
- **"The best process is no process"** — This is true for unnecessary processes, but some processes exist because of hard-won operational lessons. Before deleting a process step, understand why it was added. If it was added in response to an incident, ensure the incident's root cause is mitigated by other means before deleting the process.

---

## 9. Bold-Idea Prompts

```text
List every requirement in this system and attach a named person to each one. For any requirement where the named person has left the company or cannot defend it against first-principles challenge, classify it as a deletion candidate. What percentage of our requirements survive this test?
```

```text
Apply "the best part is no part" to our service architecture. For each service: what breaks if we delete it? Can its function be absorbed into an adjacent service? What is the minimum number of services this system needs? Challenge the assumption that each bounded context needs its own service.
```

```text
Find our "carbon fiber" — the technology or component we chose because it is the industry-standard "best" option, but which increases total system cost through manufacturing complexity, hiring difficulty, or operational overhead. What is our "stainless steel" — the "worse" option that simplifies the total system?
```

```text
Identify the automated processes in our pipeline that should not exist. For each: if we deleted the automation and the underlying process, what would actually break? Is the automation serving a genuine need, or has it become infrastructure that resists deletion of the process it automates?
```

```text
Run the 5-step process on our deployment pipeline. Step 1: which deployment requirements are cargo-culted? Step 2: which pipeline stages can be deleted? Step 3: can two stages merge? Step 4: how fast could we deploy if the pipeline were lean? Step 5: what should be automated (last, not first)?
```

---

## 10. Example Applications

1. **SaaS Feature Rationalization** — A B2B SaaS product applies requirement questioning to its feature set: every feature is traced to a named customer request. Features where the requesting customer has churned, or where usage analytics show < 1% adoption, are classified as deletion candidates. The team discovers that 30% of their maintenance burden comes from features used by < 5% of customers. Deleting these features reduces the codebase by 20%, test suite runtime by 25%, and on-call incidents by 15%.

2. **Smart Contract Architecture** — A DeFi protocol applies "the best part is no part" to its contract architecture: the original design has a Router, a Factory, an Adapter, a Registry, and a Proxy for each vault type. The team asks: can the Adapter be eliminated if the Router calls the vault directly? Can the Registry be eliminated if vault addresses are deterministically computed (CREATE2)? Can the Proxy be eliminated if the contract is designed to be stateless? After deletion, 3 of 5 contract types are removed, reducing the audit surface by 40% and gas costs by 25%.

3. **Data Pipeline Simplification** — A data engineering team applies the 5-step process to their ingestion pipeline: Step 1 reveals that the "real-time" requirement was set by a PM who wanted dashboards to update every second — but stakeholders actually check dashboards once per hour. The team relaxes the requirement from real-time streaming to hourly batch. Step 2 deletes Kafka (no longer needed without real-time), the stream processor (Flink), and the exactly-once delivery infrastructure. Step 3 replaces the pipeline with a cron job that runs a SQL query. Step 4 reduces the data freshness from 1 hour to 15 minutes by running the cron more frequently. Total infrastructure cost drops by 80%, operational complexity drops from 5 services to 1 script.

4. **Organizational Process Audit** — A platform team applies deletion-first to their operational processes: every recurring meeting, report, and approval step is traced to a named person. The team discovers that 3 of their 7 weekly meetings were created by managers who have since left. Two of the meetings have no documented purpose. One report is generated weekly and emailed to a distribution list where 0 of 12 recipients open it. Deleting these frees 8 hours/week of engineering time without any observable impact on operations.

---

## 11. Summary

Deletion-first engineering inverts the default engineering instinct to add, optimize, and automate. By mandating a strict sequence — question the requirement, delete the component, simplify what remains, accelerate the cycle, automate last — it forces teams to confront the most expensive form of waste: building perfectly optimized solutions to problems that should not exist. The transferable insight is not minimalism for its own sake — it is the recognition that every component carries a lifetime cost (maintenance, failure modes, cognitive load, opportunity cost), and that the discipline of deletion, applied before optimization, produces systems that are simultaneously cheaper, faster, simpler, and more reliable. The cardinal sin is optimizing something that should have been deleted, and the cardinal virtue is the courage to delete something that everyone assumes is essential.
