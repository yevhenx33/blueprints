# Mission Assurance Review Lifecycle

> A blueprint for preventing defects from propagating to later, more expensive project phases by using sequential review gates with structurally independent verification teams — the adversarial quality system behind every crewed spaceflight and certified avionics system.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like a NASA mission assurance engineer who assumes every deliverable contains latent defects until independently proven otherwise.

Trigger phrases:

- `what would an independent reviewer try to break?`
- `gate the transition — what must be true before we proceed?`
- `who bears the residual risk, by name?`
- `is this heritage or novel — and does the review rigor match?`
- `track the lien, don't wave it through`

Recommended prompt seed:

```text
Use the aerospace mission assurance blueprint as a thinking lens. Map the review gates in our current process: where are defects cheapest to find, where are they most expensive, and where is verification structurally independent from the team that produced the work? Redesign the gates so that no work product advances until its defects have been surfaced by someone with no incentive to approve it.
```

---

## 2. Problem Shape

Every project that proceeds through phases faces three tensions:

1. **Speed vs. defect discovery** — Teams want to progress quickly. Reviews feel like friction. The default answer is to make reviews advisory ("we'll fix it later") or to staff reviewers from the same team. This creates a process that is structurally incapable of finding the defects it exists to catch — the reviewer shares the developer's assumptions, schedule pressure, and blind spots.

2. **Formality vs. overhead** — Formal review gates with documented entry/exit criteria, lien tracking, and sign-off authority add process cost. The default answer is to skip gates for "low-risk" work. But risk classification itself is a judgment call made by the team that wants to ship — the very team least likely to classify their own work as high-risk.

3. **Heritage confidence vs. novel risk** — Reusing a proven component feels safe and triggers lighter review. But "heritage" components placed in new contexts, with new interfaces, or under new operating conditions can fail in ways their original validation never tested. The default answer is to treat reuse as inherently low-risk. Aerospace learned otherwise from missions like Mars Climate Orbiter (1999), where a heritage component's unit convention was incompatible with its new integration context.

The default answer in software engineering is code review by a teammate and automated tests. Neither is structurally independent (the reviewer reports to the same manager, the tests were written by the same team), and neither has formal authority to halt progression. Aerospace mission assurance adds structural independence, formal gate authority, and a lien system that makes unresolved defects visible and individually dispositioned.

---

## 3. Source Domain

- **Industry/domain:** Space mission assurance (NASA, ESA, JAXA), certified avionics software (DO-178C / RTCA), military systems acquisition (MIL-STD-882), civil aircraft development (ARP4754A / SAE).
- **Typical environment:** Programs with 3–15 year development cycles, $100M–$10B budgets, where a defect discovered after launch is irrecoverable and a defect discovered after deployment to a fleet of 5,000 aircraft costs orders of magnitude more to fix than one found during design review.
- **Stakes:** Loss of mission ($500M+ spacecraft), loss of life (crewed vehicles, commercial aviation), regulatory grounding of entire aircraft fleets, national prestige and public trust.
- **Why the domain developed this practice:** The Apollo 1 fire (1967), Challenger (1986), and Columbia (2003) each demonstrated that schedule pressure and organizational culture can override technical judgment. The response was to create review structures where the authority to halt progression is held by people outside the development chain of command — Independent Verification & Validation (IV&V) as mandated by NASA NPR 7120.5 and codified in the NASA IV&V facility at Fairmont, WV.

---

## 4. Core Principles

1. **Phase-Gate Progression** — Work advances through defined phases (Preliminary Design → Critical Design → Test → Operations), and each transition requires a formal review with documented entry criteria, exit criteria, and sign-off authority. The gate is not advisory. If exit criteria are not met, the work does not advance. This is the fundamental difference from a "status update meeting." A gate has the authority to say no.

2. **Structural Independence of Verification** — The verification team (IV&V) must not report to the development team's management chain. This is not a cultural preference — it is an organizational design requirement. NASA NPR 7120.5 mandates that IV&V for Category 1 (human-rated) missions is performed by a facility that reports to a different directorate than the project. The principle: the reviewer's career advancement must not depend on the project shipping on time.

3. **Lien Tracking with Forced Disposition** — Every deficiency found during review is recorded as a formal "lien" (or "Review Item Discrepancy" — RID). Each lien must be individually dispositioned into exactly one of: **Accepted** (defect acknowledged, risk accepted by a named authority), **Corrected** (defect fixed and fix verified), **Deferred** (fix scheduled for a named future milestone with rationale), or **Waived** (requirement relaxed, with rationale and risk acceptance). A lien cannot be silently dropped. The lien database is a project artifact that auditors, certification authorities, and future teams can inspect.

4. **Risk Acceptance Authority** — When a defect is accepted or waived rather than corrected, a named individual at the appropriate organizational level must sign the risk acceptance. The level required scales with severity: a minor cosmetic issue can be accepted by the project manager; a hazardous-level defect requires acceptance by the program director or chief engineer. This principle prevents diffusion of responsibility — someone's name is on the decision.

5. **Heritage vs. Novel Classification** — Every component, algorithm, and interface is classified as heritage (proven in a previous mission with equivalent context), heritage-in-new-context (proven component, new integration), or novel (no prior flight history). Review rigor scales accordingly. Heritage-in-new-context is the most dangerous category because it inherits false confidence: the Mars Climate Orbiter's navigation software was heritage — but its unit convention had never been validated against the new integration partner. The classification must evaluate not just the component, but the component-in-context.

6. **Incrementally Committed Baseline** — Each gate freezes a baseline of the work product. Changes after the gate require formal change control (a Change Request board). This prevents "design churn" — the phenomenon where a system is perpetually 90% done because the design keeps changing between reviews. The baseline is not a suggestion; it is a configuration-controlled artifact with version tracking.

---

## 5. Operating Model

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          MISSION LIFECYCLE                                │
│                                                                           │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌────────┐│
│   │  MCR /  │    │  PDR    │    │  CDR    │    │  TRR    │    │  FRR   ││
│   │  MDR    │───►│         │───►│         │───►│         │───►│        ││
│   │         │    │         │    │         │    │         │    │        ││
│   └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘    └───┬────┘│
│        │              │              │              │             │      │
│   Concept         Preliminary    Detailed       Test          Ops       │
│   Formulation     Design         Design         Campaign     Readiness │
│                                                                          │
│   MCR = Mission Concept Review        TRR = Test Readiness Review       │
│   MDR = Mission Definition Review     FRR = Flight Readiness Review     │
│   PDR = Preliminary Design Review                                        │
│   CDR = Critical Design Review                                           │
└──────────────────────────────────────────────────────────────────────────┘

Each gate follows this protocol:

┌─────────────────────────────────────────────────────────────┐
│                    GATE PROTOCOL                             │
│                                                              │
│  1. Entry Criteria Check                                     │
│     → Are all required artifacts delivered?                  │
│     → Are predecessor liens dispositioned?                   │
│     → Is the review board assembled (including IV&V)?        │
│                                                              │
│  2. Developer Presentation                                   │
│     → Design rationale, trade studies, test results          │
│     → Heritage/novel classification per component            │
│     → Known risks and proposed mitigations                   │
│                                                              │
│  3. Independent Review                                       │
│     → IV&V team presents independent analysis                │
│     → Adversarial questions from review board                │
│     → Focus: what could go wrong that the team hasn't seen?  │
│                                                              │
│  4. Lien Generation                                          │
│     → Each deficiency recorded as a formal lien              │
│     → Severity classified (Critical / Major / Minor)         │
│     → Owner assigned for each lien                           │
│                                                              │
│  5. Gate Decision                                            │
│     → PASS: proceed to next phase                            │
│     → PASS WITH LIENS: proceed, but liens tracked to closure │
│     → HOLD: re-review required before proceeding             │
│     → FAIL: return to previous phase for rework              │
│                                                              │
│  6. Baseline Freeze                                          │
│     → Approved artifacts placed under configuration control  │
│     → Future changes require Change Request board approval   │
└─────────────────────────────────────────────────────────────┘

Lien lifecycle:

  OPEN ──► UNDER REVIEW ──► DISPOSITIONED
                                │
                    ┌───────────┼───────────┐───────────┐
                    ▼           ▼           ▼           ▼
               CORRECTED    ACCEPTED    DEFERRED     WAIVED
              (fix verified) (risk signed) (scheduled) (req relaxed)
                    │           │           │           │
                    └───────────┼───────────┘───────────┘
                                ▼
                             CLOSED
                    (tracked in lien database)
```

### Review Board Composition

| Role | Independence | Authority |
|------|-------------|-----------|
| Review Board Chair | Senior technical authority outside the project | Final gate decision (pass/hold/fail) |
| IV&V Lead | Reports to different directorate than the project | Present independent findings; issue critical liens |
| Domain Experts | Subject matter experts invited per topic | Issue liens in their specialty area |
| Project Lead | Part of the project — presents, does not vote on gate | Present design, respond to liens |
| Quality Assurance | Independent of the project | Verify process compliance, artifact completeness |
| Risk Manager | May be project-internal | Present risk register, assess residual risk |
| Certification Authority Rep | External (FAA/EASA for aviation, range safety for launch) | May impose additional liens or constraints |

### Metrics

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Lien density | Liens generated per review / pages of material reviewed | High density at PDR is healthy (finding defects early). High density at FRR is alarming. |
| Lien aging | Days from lien OPEN to DISPOSITIONED | Growing aging indicates the team cannot keep pace with defect resolution. |
| Lien escape rate | Defects found post-gate that should have been caught at the gate | Measures gate effectiveness. Target: < 5% of post-gate defects are gate-escapees. |
| Heritage-novel ratio | % of components classified as novel or heritage-in-new-context | Higher ratio demands more IV&V allocation and longer review cycles. |
| Risk acceptance elevation | % of liens requiring director-level (or above) risk acceptance | Rising elevation rate indicates accumulating residual risk. |
| Gate cycle time | Calendar time from gate entry criteria met to gate decision | Measures process throughput. Long cycle times indicate review bottlenecks. |

---

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| Phase-Gate (PDR → CDR → TRR → FRR) with formal entry/exit criteria | Work products must meet defined maturity criteria before advancing to the next phase; the gate has authority to block | **Software release:** Feature freeze → code complete → staging validation → production deploy, each with defined exit criteria and a named approver. **Smart contract audit:** Development → internal review → external audit → testnet deployment → mainnet, where the audit firm's sign-off is a hard gate. **Research:** Hypothesis → experiment design review → data collection → analysis → peer review, where the design review can reject the methodology before data is collected. |
| Independent Verification & Validation (IV&V) — structurally independent review team | The entity that checks the work must not report to the entity that produced the work | **Code review:** Critical components reviewed by a team outside the authoring team's reporting line. **Financial audit:** External auditor (separate firm) vs. internal audit (same company). **Smart contracts:** Independent audit firm with no equity stake in the protocol. **AI safety:** Red team that reports to the board, not to the engineering VP. |
| Lien Tracking with forced disposition (Corrected / Accepted / Deferred / Waived) | Every identified deficiency must be individually addressed with a recorded decision; silent dropping is impossible | **Bug tracking:** Every P0/P1 bug requires explicit disposition: fixed, accepted-with-rationale, deferred-to-milestone, or requirement-changed. The bug cannot be closed without a disposition type. **Audit findings:** Every smart contract audit finding must be individually responded to: fixed, acknowledged, or disputed-with-rationale. The response is published alongside the audit. **Incident postmortem:** Every action item from a postmortem gets a named owner, a deadline, and a tracked status. Items that are intentionally not addressed require explicit "accepted risk" documentation. |
| Risk Acceptance Authority escalation (severity → required sign-off level) | The person who accepts residual risk must have authority proportional to the consequence | **Product decisions:** A UX regression can be accepted by the product manager. A data-loss risk requires VP-level acceptance. A security vulnerability requires CISO sign-off. **DeFi governance:** A minor parameter change can be executed by the multisig. A change to the liquidation mechanism requires governance vote with quorum. **Organizational:** A team-level process exception is approved by the team lead. A company-wide policy exception requires executive approval. |
| Heritage vs. Novel Classification with rigor scaling | Proven components in new contexts get medium (not low) review rigor; only proven components in proven contexts get light review | **Software reuse:** A library that worked in Service A is "heritage-in-new-context" when used in Service B. It gets integration testing even if the library itself is unchanged. **ML models:** A model trained on Dataset A is "heritage" for Dataset A predictions but "novel" when applied to Dataset B. Revalidation is required. **Infrastructure:** A Terraform module proven in us-east-1 is heritage-in-new-context when deployed to eu-west-1. Region-specific behaviors (service availability, latency) must be re-validated. |
| Incrementally Committed Baseline with change control | After a gate, the approved design is frozen; changes require formal approval from a change board | **API contracts:** After the API design review, the contract is frozen. Breaking changes require a formal RFC with migration plan, reviewed by a change board. **Database schema:** After schema review, migrations require change approval. No ad-hoc ALTER TABLE in production. **Product spec:** After the spec is approved at the design review, scope changes require a formal change request with impact analysis. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Gate becomes a rubber stamp — review board approves everything because of schedule pressure or social dynamics | Zero or near-zero liens generated at a review; gate decisions are always PASS; review meetings are short relative to material volume | Require IV&V to present independent findings first (before the development team presents). Track lien density as a quality metric — a review that finds nothing is either reviewing trivial material or not reviewing at all. Chair must be senior enough to withstand schedule pressure. |
| IV&V is nominally independent but practically captured — reviewers depend on the project for future work, access, or career advancement | IV&V findings are consistently mild; IV&V team attends project social events and planning meetings; IV&V and development share a budget line | Enforce organizational independence: separate reporting line, separate budget, separate physical location if possible. IV&V team's performance is evaluated on defect discovery rate, not on project success. |
| Lien fatigue — so many liens are generated that the team cannot address them, and liens accumulate without disposition | Lien aging increases monotonically; "deferred" becomes the default disposition; lien database grows but lien closure rate is flat | Triage liens by severity. Critical liens block the gate; minor liens can be deferred with rationale. Set a maximum lien aging threshold (e.g., 30 days) and escalate automatically if exceeded. Reduce lien volume by improving entry criteria — catch obvious issues before the formal review. |
| Heritage misclassification — a component is classified as heritage to avoid rigorous review, but its operating context has changed | Post-gate failures in components classified as heritage; discrepancies between the heritage component's validated envelope and its actual operating conditions | Require heritage classification to specify the original validation context and explicitly compare it to the current context. Any interface change, input range change, or environmental change triggers reclassification to "heritage-in-new-context." |
| Process without authority — reviews happen, liens are generated, but the project proceeds regardless because the gate has no real blocking power | Gate decisions are always PASS regardless of open critical liens; the project schedule is never modified by a gate outcome | The gate chair must have explicit, documented authority to issue HOLD or FAIL decisions. This authority must be endorsed by program management before the first gate. If a gate is overridden, the override is documented with risk acceptance at the appropriate authority level. |
| Change control theater — baselines exist on paper but changes are made without going through the change board | Discrepancies between the baselined artifact and the actual implementation; change board meets infrequently or has no backlog | Automated drift detection: compare the current implementation against the baselined version. Any delta that doesn't have a corresponding approved Change Request is a violation. CI/CD pipelines can enforce this for code; document baselines require periodic audits. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The project is exploratory and the design is not yet stable enough to baseline.** Phase-gates assume that work products mature through defined stages. If the team is still searching for product-market fit or running rapid experiments, gating transitions will ossify a design that should remain fluid.
- **The team is small enough that everyone has full context.** In a 3-person team, "independent verification" means hiring a fourth person whose only job is to check the other three. The overhead is disproportionate to the risk. Use this pattern when team size and organizational complexity make it possible for one group to not know what another group is doing.
- **Failure consequences are low and reversible.** If the worst outcome of a defect is a 5-minute rollback, formal phase-gates with lien tracking are overkill. Reserve this rigor for systems where defects are expensive, dangerous, or irreversible.
- **You are in a regulated environment that already mandates a specific review structure.** Layering aerospace-style gates on top of existing SOX, HIPAA, or FDA review processes creates duplicate bureaucracy. Adapt the principles to the existing regulatory framework rather than adding a parallel process.

Common bad implementations:

- **Reviews without independence** — The "reviewer" is the developer's teammate who shares the same assumptions, schedule pressure, and manager. This is peer collaboration (valuable) but not independent verification (different function). Calling it IV&V does not make it IV&V.
- **Liens without disposition authority** — Defects are logged in a tracking system, but no one has the authority or incentive to resolve them. The lien database becomes a graveyard of known-but-ignored issues. Every lien must have a named owner and a forced disposition.
- **Gates without teeth** — The review meeting happens, but the project proceeds regardless of the outcome. If a gate cannot issue HOLD or FAIL, it is a status meeting, not a quality gate.
- **Heritage classification as a shortcut** — Labeling a component "heritage" to reduce review scope without validating that the heritage context matches the current context. This is the single most common misuse of heritage classification.
- **One-size-fits-all rigor** — Applying the same review depth to every component regardless of novelty, criticality, or complexity. The result is that reviews are either too shallow for critical components or too burdensome for trivial ones. Rigor must scale with the classification.

---

## 9. Bold-Idea Prompts

```text
Map our release pipeline as a phase-gate lifecycle. Where are the formal gates? Who has the authority to block a release? If no one has blocking authority, what happens when a critical defect is found the day before launch?
```

```text
Apply structural independence to our most critical review process. What would it look like if the code reviewer for our smart contract / security-critical module reported to a different VP than the development team? What defects would this catch that our current same-team review misses?
```

```text
Implement lien tracking for our audit findings. Every audit finding gets a forced disposition: corrected (fix verified), accepted (risk signed by a named authority), deferred (scheduled for a specific milestone), or waived (requirement changed with rationale). No finding can be silently dropped. What changes about our audit response process?
```

```text
Classify every component in our system as heritage, heritage-in-new-context, or novel. For each heritage-in-new-context item, name specifically what changed about its operating context. What validation do we need to re-run?
```

```text
For our highest-severity accepted risks, name the specific person who signed the risk acceptance. If no one's name is on it, the risk has been implicitly accepted by the entire organization — which means no one is accountable. Who should sign?
```

---

## 10. Example Applications

1. **Smart Contract Audit Pipeline** — A DeFi protocol applies the phase-gate model to its deployment lifecycle: Internal Review (PDR equivalent — architecture and math verification by the development team) → External Audit (CDR equivalent — independent audit firm with no equity stake reviews the code and issues findings) → Testnet Campaign (TRR equivalent — integration tests on public testnet with bug bounty) → Mainnet Deployment (FRR equivalent — all audit findings dispositioned, governance vote passed). Each gate has documented exit criteria. The audit firm's findings are tracked as liens: each finding is CORRECTED (code changed and re-reviewed), ACKNOWLEDGED (risk accepted by the multisig with on-chain rationale), or DISPUTED (protocol team explains why the finding is not applicable, auditor confirms). The published audit report includes the disposition of every finding, not just the findings themselves.

2. **Machine Learning Model Deployment** — A financial institution applies heritage-novel classification to ML model updates: a model retrained on new data but with the same architecture and feature set is "heritage-in-new-context." It requires validation that the new data distribution is compatible with the model's validated operating envelope (no covariate shift beyond threshold). A model with a new architecture is "novel" and requires full validation: accuracy, fairness, robustness, and adversarial testing. The model risk management team (IV&V equivalent) reports to the Chief Risk Officer, not to the data science team's VP. Their sign-off is a hard gate before production deployment.

3. **SaaS Product Launch** — A B2B SaaS company applies the gate protocol to major feature launches: Design Review (PDR — product spec, API contract, data model reviewed by architecture board) → Implementation Review (CDR — code reviewed by a team outside the authoring squad) → Staging Validation (TRR — QA team runs regression suite, performance tests, and chaos scenarios on staging) → GA Release (FRR — launch readiness checklist signed by engineering lead, product lead, and on-call lead). Liens from staging (bugs, performance regressions, missing monitoring) are tracked to disposition. The GA gate can issue HOLD — and has done so, preventing a launch that passed all automated tests but had an unresolved P1 lien from the architecture review.

4. **Regulatory Compliance Program** — An organization subject to SOC 2 / ISO 27001 applies lien tracking to audit observations. Each observation from the external auditor is logged with severity, assigned an owner, and given a forced disposition deadline. "Accepted risk" observations require sign-off from the CISO (for security findings) or CFO (for financial controls), with written rationale that becomes part of the compliance record. The lien database is reviewed quarterly by the audit committee. Observations that remain OPEN beyond their disposition deadline trigger automatic escalation to the board.

---

## 11. Summary

Aerospace mission assurance treats every work product as containing latent defects until an independent party has tried to find them. The practice of gating phase transitions with structurally independent review, tracking every deficiency as a formal lien with forced disposition, scaling review rigor to the heritage-novel classification of each component, and requiring named risk acceptance authority for residual defects ensures that problems are found when they are cheapest to fix — not after they are embedded in a system that is expensive to change. The transferable insight is not "add more reviews" — it is "make the reviewer structurally independent, give the gate real blocking authority, and make every accepted risk individually signed and traceable."
