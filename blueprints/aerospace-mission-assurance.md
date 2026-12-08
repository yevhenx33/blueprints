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

### Software transfer: independent execution evidence

[Shopify's Winch compiler account](https://shopify.engineering/contributing-support-for-a-wasm-instruction-to-winch)
and its [Wasmtime PR 6557](https://github.com/bytecodealliance/wasmtime/pull/6557)
provide a concrete software transfer. The article separates filetests, which
inspect generated machine code without running it, from differential fuzzing,
which runs the same generated WebAssembly program and inputs in two engines
and compares results. A matching disassembly checks representation; matching
executions check the observed semantics for those inputs.

The reviewed PR snapshot adds `clz`/`ctz` to the supported-instruction fuzz
filter and supplies feature-on/off filetests for 32/64-bit operands from
constants, locals and parameters. Its AArch64 methods remain `todo!()` in
that snapshot. A shared trait, an x64 test or cross-compilation therefore
cannot establish working execution on every architecture. The two approved
review bodies corroborate review occurrence; they do not reproduce execution.

For a proposed transfer, declare the semantic result, target architecture,
feature flags and supported input domain before changing the implementation.
Use a separately implemented reference where available. Compare the same
inputs and observable outcomes, including defined traps, under an explicit
comparison rule; two engines can share a bug, so retain specification-derived
boundary cases as well. Inspect generated artifacts separately for code size,
register width and instruction selection. Neither check replaces the other.

Bound the experiment by generated cases, elapsed time, concurrency and retained
failures. Record the seed, source revision, input, target flags and tool versions
for each discrepancy; minimize the failing case before changing the oracle.
Keep a regression fixture after correction. Unsupported cases remain explicitly
excluded until support exists; excluding a failing required case changes the
commitment and requires a decision. A timeout or zero executed cases is
inconclusive, even when artifact generation succeeds.

The fully reviewed [Cacao interpreter paper](https://www.complang.tuwien.ac.at/andi/papers/dotnet_06.pdf)
(direct paper 203641 for Cloudflare article 200358) adds a first-use boundary. Fusing
instruction bodies can reduce dispatch, but it must preserve required symbolic
resolution, class initialization and exceptions. Preparing fused code does not
mean another thread can safely execute it. In its more complex scheme, ordinary
instructions perform initialization before the optimized entry is published.
A control-flow join can invalidate a claim that reaching the last initialization
instruction proves all earlier prerequisites have run.

**Proposed transfer:** separate prepared state from state usable by consumers.
For every allowed entry path, verify required preparation before publishing the
optimized entry, preserving original exceptional and first-use behavior. Check
skipped preparation, concurrent first use, alternate entries and repeated use.
A skipped prerequisite falsifies the activation rule even if the hot-path test
passes. Prefer ending optimization at the unresolved boundary when that simpler
choice meets the measured workload. Do not add a second execution path merely
because the source describes one.

All 8 pages and 10 figures were read. The paper's historical comparisons used
runtime-selected variants within the same executable to reduce compiler and
register-allocation confounds. Its more elaborate quickening and replication
provided little consistent additional gain in that workload. These findings
support comparing equivalent semantics and configurations; they do not establish
modern-CPU gains or this library's execution correctness. No interpreter was run.

GitHub's fully read [2015 Subresource Integrity article](https://github.blog/security/subresource-integrity/)
(direct article 203999 for announcement 200463) adds a reference-trust condition.
Checking delivered bytes against an expected digest only provides the intended
independence when that reference remains trustworthy under the failure being
considered. A compromised source supplying both bytes and their expected hash
cannot establish that independence. Under an admitted digest and trusted
reference, a match checks identity; it does not establish behavioral safety.
For a proposed transfer, test mismatch refusal and recovery from legitimate
version changes at the consumer separately. Historical browser-support claims
and the captured incomplete helper-output example were not treated as current
implementation evidence. No browser or security configuration was changed.

[Notion's Postgres migration](https://www.notion.com/blog/sharding-postgres-at-notion)
provides a second software example: different people wrote migration and
verification logic to reduce correlated mistakes. Randomly sampled UUID ranges
and dark reads are partial behavioral evidence; they cannot establish equality
of every record or transaction. State the coverage of an oracle as carefully as
its organizational or algorithmic independence. This account and both
substantive diagrams were read; its migration was not reproduced.

This transfer does not require adding a review team or a new process to a
small software change. Organizational independence and diversity of executable
oracles address different failure modes. The historical PR's 32 aggregate
patches, five embedded code gists, article prose, architecture diagram and
available review discussion were read in the 2026-10-18 research tranche.
Historical intermediate commits and private CI artifacts were not inspected;
no source code or fuzzing was executed, and current compiler behavior is
unverified. This software evidence does not verify the aerospace regulatory
claims or numerical targets elsewhere in this document.

### Software transfer: generation, filtering and evaluation have separate jobs

Airbnb's [CASTLE paper](https://arxiv.org/abs/2605.21812v2), directly cited by its
[search article](https://airbnb.tech/ai-ml/castle-training-natural-language-search-before-the-first-real-query/),
was read in full with its figures, tables and appendices. It contrasts
model-generated relevance labels with human annotation and reports a separate
synthetic pairwise model test. Its discussion identifies distribution shift,
underserved query types and bias from booking-derived example selection.
These are source-reported results; the experiments were not reproduced here.

The reusable boundary is that **selecting internally consistent examples does
not independently establish their correctness or representativeness**. A prompt
asking a generated query to favor one listing does not enforce the semantic
relation. A model agreeing with examples from its own generation pipeline is
another observation, not a substitute for the user's success criterion.
Different model names alone do not establish independence when data, labels,
prompts or selection procedures share the same failure.

Make each gate accountable to its own question:

- **Generation:** Does the example satisfy the declared task and permissions?
- **Filtering:** What was removed, retained or made invisible, and at what cost?
- **Evaluation:** Does an independently labeled, held-out workload show the
  required quality, including errors, unclear cases and omitted populations?
- **Use:** Does that quality survive actual candidate sets, freshness, costs
  and consumer behavior, rather than only a two-candidate synthetic test?

For a proposed transfer, freeze the target task and evaluation population before
varying generation or filters. Split related entities, sessions and templates
where their reuse could leak the answer. Keep a checkable sample outside both
training and filter selection; report label provenance and uncertainty by
stratum. Compare generation-only, filtering changes and independent evaluation
on the same required workload. Retain rejected cases to measure lost coverage.
A selected sample's agreement rate cannot stand in for unmeasured user outcomes,
and an unknown label must remain unknown. Stop promotion if the evaluation
cannot distinguish a true gain from the pipeline rewarding its own assumptions.
This is a proposed verification method, not a claimed production result.

Spotify's directly cited [query-generation paper](https://arxiv.org/abs/2009.10270v1)
(200730) and [BART paper](https://arxiv.org/abs/1910.13461v1) (200732) reinforce
this separation. Both were read in full, including every figure, table and
bibliography. The query generator uses real labeled source-domain examples
before producing synthetic training pairs. Its target-domain zero-shot result
does not mean the entire pipeline used no human supervision. A paired passage
and a likely generated query do not establish that the query is answerable.
Its results also change by domain and retrieval cutoff; top-ranked recall
cannot certify complete required-source coverage.

BART's known-original denoising target supports controlled reconstruction
experiments. That target differs from treating generated prose as its own
verification. The paper explicitly identifies a fluent summary that adds a
journal attribution unsupported by the source, despite strong summary metrics.
For a proposed transfer, retain the original evidence and independently check
propositions, conditions, quantities, roles, dates and uncertainty. A held-out
post-training article reduces one memorization route; it does not prove every
claim or exclude every contamination route. Treat ranking, fluency, overlap
scores and evidence support as distinct observations. Required source coverage
remains a separate obligation. No models or retrieval benchmarks were run here.

The fully reviewed [Revisiting Unreasonable Effectiveness of Data in Deep
Learning Era](https://arxiv.org/abs/1707.02968v2), retained 4 August 2017 version,
adds a scale boundary. Its 300-million-image corpus has noisy, non-exhaustive
labels; the authors cannot estimate label recall. Their training convention
treats unlisted categories as negatives after a hierarchy-based fill. That is
a declared learning approximation, not evidence that every unlisted category
is absent. More data and better downstream averages do not prove complete labels
or coverage of rare cases. Keep observed, inferred and unobserved facts distinct.

Its appendix also qualifies the main text's broad de-duplication statement:
near-duplicate removal is checked on named accessible evaluation sets, while
COCO test-dev detection and pose results are excluded because their labels are
unavailable. Rechecking a smaller cleaned evaluation population is useful but
does not establish complete independence or the full population's result.
For a proposed transfer, retain the exclusion rule, removed counts, remaining
strata and untestable sets alongside the score. Compare cost and quality at a
declared training budget: the paper's fixed-epoch data-size experiment gives
larger datasets more training work. Its observed log-scale trend is not a
universal scaling law or evidence that collecting more data is always best.
All 13 pages, six figures, fourteen tables and appendices were read; the private
dataset and reported training results were not independently reproduced.

### Verify rehearsal mode at every effect boundary

The pinned [Spydra repository](https://github.com/spotify/spydra/tree/3be506ce0be6a3e72b5de5c3161b724ea5af560a)
(direct material for Spotify200299) provides a static counterexample to trusting
a rehearsal flag. The captured CLI sets dry-run mode, and the dynamic submission
path forwards it. However, cluster creation calls the process helper directly,
while submission and deletion use a different helper that checks the mode.
This readable call path can reach a creation command under dry-run while
suppressing deletion. It was traced in source without running cloud commands;
actual provider behavior and credentials were not tested.

**Proposed gate:** place the no-write oracle at the actual effect owner. Cover
creation, updates, submission, cleanup and failure recovery, including alternate
configuration paths. An upstream flag, a printed command or a mocked successful
submission cannot prove that no remote write occurred. Verify the denied effects
with independently controlled capabilities or an isolated effect recorder before
using a rehearsal result to authorize a live operation. Keep the requested live
behavior unchanged; a rehearsal that silently omits necessary validation also
cannot establish release readiness.

All 87 plaintext files in the 89-file pinned snapshot were read, including CLI,
executors, defaults and tests. Two encrypted CI artifacts remain unreadable;
this is not a whole-history or dependency audit. No source tests, cloud commands,
credential loading or release steps were executed, and no external code was fixed.

### Software evidence: verify the delivered configuration and its transitions

Anthropic's [Claude Code quality report](https://www.anthropic.com/engineering/april-23-postmortem)
describes three different changes whose overlapping effects appeared as broad
quality degradation: an effort default, a session-cleanup bug and a prompt change.
Its retained article and all three figures were read. Fixes, evaluations and
internal results remain source-reported; this research did not reproduce them.

Passing a representative benchmark does not prove the delivered configuration
behaves correctly across its state transitions. The reported cleanup bug occurred
after an idle threshold and repeatedly affected later turns. Internal experiments
masked the behavior even when staff tested an external binary. A proposed review
therefore freezes the client artifact, server flags, model, prompt, context state
and material timing conditions. Binary identity alone is insufficient when
server-side configuration changes the path under test.

Separate a resource optimization from its required behavior: lower token use,
latency or output length cannot count as a win if the agreed task quality or
continuity is lost. Exercise initial operation, the triggering idle transition,
subsequent turns and an interruption during tool use. Check the resulting task
outcome and resource cost, including whether an attempted cache optimization
creates later misses. Use independent expected outcomes rather than the new
implementation's own interpretation of the transition.

Aggregate scores also need cohort and configuration identity. A three-percent
change in one evaluation does not establish every user's regression, and a
review model finding an already-known bug in a retrospective test does not prove
prospective review coverage. Preserve model-specific eligibility, full dependency
context, staged observation and an exact scoped recovery path. These are proposed
transfer checks, not authority to change a model, prompt, policy or live service.

The commissioned August 2021 [ESG BeyondCorp Enterprise report](https://services.google.com/fh/files/misc/esg_tech_val_report_bce.pdf)
adds a concrete authorization example. Its demonstration policy named “From
Belgium” actually permits Belgium and France. The report also describes a MacOS
condition before showing a failed ChromeOS condition in the policy troubleshooter;
the intervening configuration identity is unresolved. A name, login badge or
successful earlier request cannot establish the effective rule for a later one.
Freeze the policy version, actual predicates, identity/device evidence and exact
protected resource/action before comparing allow-to-deny transitions. A source
claim that changes propagate in seconds is not a complete bound on revocation,
already-open sessions, cached decisions or failure recovery.

Keep distinct outcomes distinct: the shown Resource Owner role permits policy
management without granting application access; viewing a document can succeed
while downloading it is blocked. DLP warnings, audit records, alerts and blocked
operations are separately configured and observed. Verify the required effect at
its enforcement owner instead of inferring it from a dashboard incident. An
“Unavailable” risk metric is missing evidence, and zero incidents in a short
window does not prove no threats. One blocked download or malicious redirect
does not establish protection across every client or exfiltration path.

All 15 pages and 14 figures were reviewed. MuPDF reported rendering warnings;
the report was also rendered with PDFium and the visible configuration and
result figures checked there. The source describes demonstration sessions,
commissioned by Google, with historical connector and endpoint dependencies;
it does not supply a comprehensive independent security test or measured
effectiveness across all deployments. No account, policy, connector, source UI
action or production configuration was changed for this research.

### Compare mechanisms with both a fixed configuration and a bounded tuned recipe

The fully reviewed [Vision Transformer paper](https://arxiv.org/abs/2010.11929v2)
provides a useful failure of attribution. Its initial global-average-pooling
classifier performed poorly relative to the class-token head. Appendix D.3
reports that changing its learning rate from 8e-4 to 3e-4 explained the gap;
Figure 9 shows similar eventual performance. The initial comparison established
a result for one configuration, not an inherent failure of pooling.

**Proposed transfer:** distinguish two questions before choosing a winner:
whether one mechanism works better under the same frozen configuration, and
whether its valid recipe works better under the same total tuning allowance.
Report both when they matter. A shared setting can disadvantage a changed
mechanism; independently tuning each variant changes the experimental claim.
Name the searched settings, selection data, failed trials and total cost, then
check the chosen recipes on independent required outcomes. Retuning cannot
relax the original behavior, consume an unapproved allowance or reuse the final
evaluation as a development oracle. Preserve the previous recipe for recovery.

Keep the cost and result denominators equally explicit. The paper's Figure 12
selects peak throughput across different batch sizes on TPUv3; it does not
measure fixed-batch latency or a production queue. Its axial variant adds an
extra MLP, while an AxialResNet implementation runs poorly on that hardware
despite favorable operation counts. Count the complete changed path and measure
its actual consumer. Lower work in one operator does not establish lower total
work, and a slow implementation does not disprove every implementation of an
architecture. The reported aggregate gains also have task-level exceptions.

All 22 pages, fourteen figures, nine tables, appendices and bibliography of the
retained June 2021 version were read. Training and fine-tuning settings,
resolution, data, uncertainty and cross-table differences remain attached to
their results. No model, private corpus, source program or TPU benchmark was
executed here; this is a proposed comparison method, not production evidence.

### Software transfer: preserve the meaning of a passing gate

Stripe's [Flow-to-TypeScript migration](https://stripe.dev/blog/migrating-to-typescript)
describes a single conversion PR after about a year of preparation, with a
compatibility library, application checks and consumer-specific fixes. Passing
the new compiler did not establish equal checked behavior: the account reports
roughly 97,000 initial TypeScript suppressions, later reduced to 37,000, compared
with about 5,000 Flow suppressions. These counts are different populations, not
a calibrated defect comparison. They show why compiler success must be paired
with an explicit inventory of the code and semantics the compiler checks.

A transfer freezes the required behavior before changing the representation or
checker. Keep exceptions visible by affected boundary and owner; a suppressed
error remains outside that check's assurance. Check transformed syntax, runtime
values and downstream parsers separately. Stripe's account includes JSX-like
generic-arrow ambiguity, a loader depending on an exact filename, and snapshot
extensions: changing the source language can affect consumers beyond the type
checker. A shared translation helper can also reproduce the same error in both
the conversion and a test generated from it. Retain independently specified
boundary cases and the previous source/artifact needed for scoped recovery.

Slack's [CI/CD account](https://slack.engineering/balancing-safety-and-velocity-in-ci-cd-at-slack/)
separates a merge decision, checks before deployment, and later batched regression
testing. Moving a check changes when a defect can escape and who can stop the
next transition. It does not establish that the check became unnecessary.
Name the artifact and environment each gate covers, the latest transition it
may block, and the behavior left unchecked until later. A broken test service
is unavailable evidence; it must not become a successful application test.

Retry policy also changes the meaning of a result. Requiring two failures can
reduce independent flakes while hiding an intermittent product defect or a
correlated infrastructure failure. Preserve the first failure, retry inputs,
environment and final disposition. Under an explicitly independent one-percent
flake assumption for each of sixty tests, all sixty pass with probability
0.99^60, about 54.7%; at least one flakes with probability about 45.3%. Slack's
prose assigns roughly 55% to the latter. Keep that source arithmetic discrepancy
visible rather than copying it into an operating threshold. Correlated tests
and shared retries require a different calculation.

Anthropic's [agent-evaluation article](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
adds the evaluation counterpart: the model, harness, environment, grader and
task population jointly determine the result. Its example of a large score
increase after harness and grader changes cannot be attributed to a better
model. Freeze those identities for a comparison or report their changes as
separate interventions. Keep a completed external task distinct from a model's
completion message; partial credit does not satisfy a required final outcome.
Tests of when to act and when to refrain are separate coverage obligations.

For a proposed application, select a bounded representative workload plus known
failure cases. Run the existing gate and proposed gate against the same required
outcomes. Deliberately include a suppressed type error affecting runtime output,
a downstream filename-dependent consumer, an intermittent defect, an unavailable
test worker, and an evaluator that accepts a false completion message. Report
missed defects, false failures, execution cost and the exact unchecked region.
Stop promotion if the apparent gain depends on weakening required coverage or
if the available evidence cannot distinguish a checker change from a behavior
change. Preserve the existing admission owner and scoped recovery artifact;
these examples do not authorize skipping a repository's required checks.

All three retained article bodies were read, including their captured inline
code, tables and appendix text. Their linked repositories, papers, recordings
and other separately tracked materials have unfinished review obligations.
No migration, CI change, agent run or experiment above was executed here.
The transfer and failure checks are proposals; source-reported improvements
have not been reproduced or established in RLD production.

### Verify the complete decision, including improvement requirements and vetoes

Spotify's [multi-metric A/B decision paper](https://arxiv.org/abs/2402.11609v1),
retained February 2024 version, separates success, non-inferiority guardrails,
deterioration checks and experiment-quality checks. One metric can have several
roles. Its proposed decision requires at least one demonstrated improvement,
every required non-inferiority result and no deterioration or quality veto.
Failing to detect a regression does not demonstrate acceptable non-inferiority;
the latter needs a declared margin and sufficient evidence.

**Proposed transfer:** write the complete Boolean decision before sizing or
evaluating an experiment. Include every condition actually used by the decision
maker, including invalid-test handling and early stopping. A useful improvement
can fail the joint decision even when each required check has reasonable power:
ten independent checks with 80% power each jointly pass only about 10.74%.
Conversely, several opportunities to declare success can inflate false positives.
Error control must match whether the rule requires any, all or none of its
constituent results. Do not copy one correction across these different roles.

Keep dependence and monitoring in the oracle. The retained paper's Proposition
4.1 bounds veto probabilities after conditioning on earlier success using their
marginal levels. That conditional bound needs additional justification. An
independent constructed example with one success test and six dependent quality
tests satisfies their marginal levels yet yields about 79.925% joint power
against the formula's 80% target. This checks the general dependence claim, not
Spotify's actual experiments. Its simulations keep additional quality metrics
independent. The paper also reports a sequential guardrail decision below the
final test's power, and a Nyholt-adjusted null shipping rate above its target.
Do not promote these formulas to a universal production guarantee.

All 22 pages, two figures, twelve tables, proofs, appendices and bibliography
were read. Proposed transfer is the explicit decision and its verification,
with declared margins, dependence and stopping assumptions. No publisher code,
experiment, statistical service or production release was executed here.

### Count decision-ready learning without changing the question

Spotify's [Experiments with Learning account](https://engineering.atspotify.com/2025/9/spotifys-experiments-with-learning-framework)
counts a valid experiment as informative when it finds a win, a regression or
sufficiently precise neutral evidence. Its five figures were read. The observed
64% learning rate includes 42% regression detections, 12% shipping results and
10% informative neutral results; it is not a 64% product-improvement rate.
The remaining 36% comprises unpowered, aborted and invalid experiments. These
publisher aggregates do not independently measure business benefit or causality.

The denominator is R&D product-development runs, excluding individual advertising
campaign evaluations and counting restarted runs separately. Counting ideas
instead would hide some setup failures and answer a different question. Preserve
both identities if both questions matter; never compare rates across silently
changed inclusion rules. An invalid run can expose a tooling problem without
providing trustworthy evidence about the product hypothesis.

**Proposed transfer:** declare these fields before collecting or scoring results:

| Field | What must remain checkable |
|---|---|
| Hypothesis and effect | Required behavior, target population and meaningful effect size. |
| Validity | Assignment, exposure, instrumentation and required quality checks. |
| Decision | Complete improvement, non-inferiority and veto conditions. |
| Precision | Evidence needed for every required metric and the stopping rule. |
| Denominator | Eligible runs, restarts, exclusions and unresolved outcomes. |
| Cost and acceptance | Total resource use, authorized path and final consumer outcome. |

Keep improved, harmful, informative neutral, invalid, underpowered and interrupted
outcomes distinct. A required bug fix is still unfinished when an experiment
learns why it failed. Neutral evidence can support an infrastructure decision
only if that decision's correctness, precision and risk conditions also pass;
statistical non-detection alone does not prove equivalence or release readiness.

Protect the metric against self-improvement by definition. Raising the minimum
detectable effect can make more runs appear powered while losing sensitivity.
Dropping difficult guardrails, excluding restarts or running fewer easy tests can
also improve a displayed rate without improving the required outcome. Freeze
sensitivity and inclusion rules; report completed volume, quality, harm and cost
beside learning rate. Do not adopt another organization's percentage as a target.

The fully read [multi-metric article](https://engineering.atspotify.com/2024/03/risk-aware-product-decisions-in-a-b-tests-with-multiple-metrics)
and all fifteen distinct equation/chart images support matching analysis to the
actual decision. They do not remove the earlier paper's dependence limitation
recorded above. The article also prints `T` where its prose defines `D`, and a
caption calls a falling-power plot a false-negative rate; those conflicts remain
unresolved. Do not copy a formula or empirical shortcut into a production gate
without resolving its notation, assumptions and required validity class.

The [bandwidth article](https://confidence.spotify.com/blog/ab-testing-bandwidth)
adds implementation quality, interference planning and shared-surface coordination
as source-reported capacity concerns. Its text was read, but the embedded video
and the separately cited podcast conversation remain unread; episode metadata
is not the conversation. No claim here depends on their missing content. These
are proposed review fields at the existing experiment owner, not a new service,
mandated review board or authority to change production. No experiment, source
program or operational release was executed; the complete source group remains
unfinished.

### Bind continuous evidence to the complete stopping and selection rule

**Source evidence:** [Always Valid Inference](https://arxiv.org/abs/1512.04922v3),
retained July 2019 version, constructs evidence that controls false rejection at
permitted data-dependent stopping times. Validity at a predetermined sample size
does not provide that guarantee. Its mixture likelihood test uses a threshold
of `1/alpha`; a capped run that never crosses the threshold is non-detection,
not proof of equivalence, acceptable regression or successful completion.

**Proposed transfer:** preserve the estimand, observation model, information
available to the stopping rule, error allowance, monitored family and selection
rule beside a streaming result. A p-value is not a probability that a hypothesis
is true. Permission to stop at any time does not establish validity after changing
the model, choosing a test from the same data or repeatedly resetting the result.
Sample efficiency, practical benefit and statistical validity are separate checks.

Check the joint decision after composition. Independent experiment streams can
become dependent at a shared stopping time. An exact independent example with
three constant uniform null p-values and a changing non-null gives ordinary BH
false discovery rate `0.05578125` at a `0.05` target after a shared stop. Each null
stream remains individually valid. The dependence-adjusted procedure meets its
own bound in that example; this is a finite constructed check, not a reproduction
of the publisher's platform. Error control must match whether the consumer fears
any false rejection, the expected fraction among discoveries or selected interval
noncoverage. These objectives do not certify each individual release decision.

Keep exact theory separate from deployment approximations. The paper's normal
two-stream result assumes independent observations and known common variance;
its binary implementation uses a normal approximation and plug-in estimates,
and explicitly can fail to control false positives at moderate thresholds.
Seasonality, heavy tails, adaptive allocation and selection need their own
justification. The printed efficiency proof also uses a limit not implied by
its declared regime: with `M = 2 log(1/alpha)`, its supposedly vanishing cutoff
stays at one. Do not transfer the advertised universal runtime-ratio guarantee.

All 52 pages, five figures, proofs, appendices and bibliography were read.
The source has additional notation and example inconsistencies; its corrected
interval proof relies on independence beyond the printed theorem statement.
Those limits remain in the research record. Only independent exact finite
fixtures and a scalar regime check ran here. The implementation companion
remains unread; no statistical service, source experiment or production change
was executed, and no local operational benefit is established.

### Preserve the estimand and validity class during statistical reduction

**Source evidence:** [Anytime-Valid Inference in Linear Models](https://arxiv.org/abs/2210.08589v5),
retained v5, distinguishes an exact Gaussian-model construction from empirical
design defaults and robust asymptotic approximations. A compact formula using
standard regression output can reduce computation, but it inherits the model,
information, rank and moment conditions of its derivation. Its optimality target
is expected logarithmic evidence growth, not every operational stopping cost.

**Proposed transfer:** bind each shortcut to the original estimand and hypothesis.
Check the transformation with nuisance effects present, correlated regressors
and differently scaled coordinates. In the paper's contrast derivation,
orthogonal coefficient directions are assumed to remain orthogonal after the
design map. An independent full-rank example refutes that step: dropping the
nuisance regressor changes the tested coefficient from zero to one-half. The
printed nonzero-contrast shift also fails under a simple change of scale.
Withhold those general shortcuts; a successful special case cannot prove them.

Separate eventual approximation from the finite prefix that drives a decision.
Two evidence processes can agree exactly after their first observation while
one always crosses a rejection threshold at that first observation. Their
asymptotic log ratio therefore cannot by itself certify all-time error control.
An initially unbounded confidence set must remain visibly unbounded. It cannot
be reported as zero effect, equivalence or a passed gate. The paper's wider
early bands improve its studied examples; that is not an exact guarantee for
every distribution or observation window.

Preserve the consumer's target through outcome transformations and projections.
The PlayDelay comparison changes the alternative outcome to log delay; that
changes the mean effect being tested. A zero linear interaction also does not
exclude nonlinear treatment heterogeneity. Record which effect and population
the result covers. Likewise, an observed dataset maximum is not a future support
bound, and bounded observations alone do not bound a transformed estimate when
its regression predictions are unrestricted. Verify the transformed boundary.

All 66 pages, eight figures, proofs, appendices and bibliography were read.
The source's cover and margin date labels disagree, and the captured revision
postdates the citing article; version identity remains explicit. Its heavy-tail
stress simulation violates a stated theorem moment condition, so retain its
empirical scope. The work leaves dependent outcomes for future study. Only
independent algebraic and scalar checks ran here; no source simulation, dataset,
regression program, statistical service or production experiment was executed.

### Preserve outcomes when changing what users see

The fully reviewed [suggestion-display paper](https://arxiv.org/abs/2306.04930v3)
(direct paper 202448 and expanded 203996 for Microsoft article 200423) distinguishes
when to display a suggestion from which suggestion to generate. Its two-stage
filter can reject some opportunities before expensive generation and suppress
others after generation. The second operation has already paid generation cost.
An early decision to display still requires generating the displayed suggestion;
a count of early decisions alone is not a count of avoided generations.

Acceptance is an observed action, while the intended benefit is completed work
after verification, editing and interruptions. Hiding suggestions changes both
the acceptance-rate denominator and the later history used as model features.
A higher rate among remaining suggestions can coexist with fewer useful
accepted suggestions. Rejected suggestions may also teach the user. The paper's
simplified utility threshold assumes they confer no such benefit, and that
editing an accepted suggestion takes less time than writing after rejection.
Those assumptions require evidence before transferring the threshold.

**Proposed gate:** retain counts of all eligible opportunities, early rejections,
generated suggestions, later suppressions and accepted suggestions. State the
conditional probability being bounded: rejection among hidden suggestions is
different from hiding among rejected suggestions. Keep a separate task oracle
for correct completion, verification/editing cost and useful material lost.
Freeze feature availability and separate unseen-user, returning-user and future
session checks. Historical labels cannot by themselves prove outcomes under a
changed display policy; preserve an explicit retrieval path for the user where
appropriate, within the existing product and authority boundary.

The 9-page conference PDF and 25-page expanded v3, including its proof, 13 numbered
figures and table, were read. The expanded revision postdates the parent blog.
The paper's retrospective acceptance calculation fails count conservation under
its stated conditional definition; an independent count fixture records the
mismatch. Its displayed total-event ratio also differs from the stated rate,
with the underlying denominator unresolved. These figures are not a verified
productivity result. No model, private telemetry or prospective user study was
run here, and no production display policy was changed.

### Preserve the user's definition of a relevant result

The full [Using Summaries in Document Retrieval paper](https://aclanthology.org/W02-0405/)
(direct material203153 for Google200330) evaluates the same queries under two
different relevance contracts: a few documents substantially about a topic, and
every document containing a qualifying reference. Searching leading text helped
the first task's precision but substantially reduced the second task's recall.
This is a change in which results count, beyond choosing a different balance
between two metrics. Its historical Boolean news-search findings do not measure
modern language-model summaries or establish universal full-text completeness.

**Proposed transfer:** freeze the qualifying-result definition and corpus
boundary before optimizing retrieval. For an exhaustive task, summaries may
route work but must not silently exclude required source material. Check a
qualifying reference found only in an appendix, a passing mention, a misleading
headline and a version-specific contradiction. Retain each required result or
record its unresolved disposition. Faster delivery of fewer required results
does not pass the unchanged oracle. A task explicitly seeking highlights can
have a different contract; the operator cannot choose that contract for the user.

All8 pages,4 tables and bibliography were reviewed. The paper uses30 selected
topics, restricted dates and additional queries to look for missed documents;
it does not establish a known complete web denominator. Its averaged F-measures
are averages of per-query scores, not F-measures calculated from the displayed
average recall and precision. No search system was run here.

### Check the affected distribution and the target population

The fully read [Fairness Through Experimentation paper](https://arxiv.org/abs/2002.05819v1)
(direct material203969 for LinkedIn200363) adds an inequality measure to the
usual average-effect test. It also distinguishes an experiment's targeted cohort
from the full population: a cohort can become more equal while moving farther
from people outside it. Its population projection combines cohort and remaining
population counts and power sums before computing the nonlinear index. Averaging
cohort inequality indices is not the same calculation. This complements named
group checks; one anonymous scalar cannot prove that every group or person is
unharmed, and equal proportional harm can leave a scale-invariant index unchanged.

An independently constructed arithmetic fixture illustrates the distinction.
With epsilon0.5, start with eight people at value1 and a targeted pair at4 and5.
Raise that pair to5 and5. Inequality within the pair falls to zero, while the
full-population index increases. This verifies the counterexample's arithmetic,
not the paper's production results, causal model or statistical implementation.

**Proposed gate:** freeze the metric, population membership, observation window,
assignment unit and inequality preference before comparing interventions. Check
the average, the declared distribution measure, relevant groups and their
uncertainty separately. Preserve missing observations rather than treating them
as zeros. Repeated daily observations of one randomized person need a compatible
dependence model; a larger row count does not create more independent people.
Population extrapolation also needs supported assignment, coverage and spillover
assumptions. An aggregate alarm prompts investigation by the existing decision
owner; it does not grant release or rollback authority.

All21 pages,7 figures, the table, proofs, bibliography and appendix code were
reviewed. The displayed normal-test statistic divides by a quantity defined as
variance, rather than its square root; do not copy that expression into a gate.
The appendix code already divides its variance estimate by sample size, unlike
the intermediate asymptotic expression, so a consumer must not divide twice.
Empty/all-zero populations, negative values, epsilon1 and singular network-degree
cases need explicit contracts before implementation. Figure7 obfuscates effect
sizes for confidentiality and prints rounded p-values; these are not recoverable
raw estimates or literal zero probabilities. The full multi-experiment code is
offered separately on request and was not obtained. No source code, experiment,
notification policy or production gate was executed or changed here.

### Validate the oracle and the assistance boundary

The full [GAIA paper at arXivv1](https://arxiv.org/abs/2311.12983v1)
(direct material203967 for Anthropic200355) constructs multistep tasks with short
checkable answers. A creator and two new annotators independently derive answers;
disagreement leads to repair or removal. This makes oracle construction part of
the work. The reported92% human baseline is measured on validated questions using
those validation annotations; it is not an independent prospective estimate for
all people and tasks. The paper estimates about two annotator-hours per question,
including design, validation and repair. Cheap scoring does not imply a cheap
trusted test set.

Its historical GPT4-with-plugins result uses tools selected by humans, a setup the
authors call an oracle estimate and cannot reproduce exactly as plugins change.
That evaluates a human-assisted configuration, not autonomous tool selection.
The final-answer scorer does not grade the path taken. Tool labels describe
annotators' paths; a model can sometimes answer from memory. The benchmark also
excludes website actions such as posting, uploading or booking. Passing its
answer test cannot establish authorization, tool proficiency, effect recovery or
production reliability. A perfect finite benchmark would still not establish
zero failure on an open production distribution.

**Proposed transfer:** first specify and independently validate the oracle;
retain source versions, ambiguous cases and repairs. Freeze model, tools,
human assistance, normalization, task set and budget for comparisons. Check the
final answer and each required operational constraint separately. Include a
correct answer reached through an unauthorized action, an unavailable source,
changed source contents and a memorized answer that skips a required operation.
Report these as distinct outcomes, preserving the required constraint. Keep
annotation and assistance costs separate from execution cost, and revalidate the
oracle when its source changes. Retain the prior admitted configuration for
scoped recovery; a score change alone does not authorize promotion.

All24 paper pages,11 figures,4 tables, embedded nutrition-label image, appendices
and bibliography were reviewed; dataset/code and outside citations were not
recursively ingested. The source's Figure5 labels fractional ticks as percent,
and its human-baseline selection and changing tool setup limit interpretation.
No benchmark was run here, no source prompt was followed and no current-model
or production capability claim is made.

The fully reviewed [WebArena paper](https://arxiv.org/abs/2307.13854v4), retained
April 2024 version, checks resulting website state instead of requiring one
reference action sequence. Its evaluators locate a result through a database,
API or page element, then compare selected properties. This permits alternative
valid paths, but the locator and predicates define what the check can establish.
The illustrated post check uses URL and body substrings; those alone cannot
establish every constraint of a correctly placed, authorized, durable post.

**Proposed transfer:** bind the expected result to the request's entity, actor,
destination and relevant version. Check every required property and material
unintended effect at its owner, then verify what the user can actually consume.
Include a wrong destination containing the expected URL fragment, correct words
inside a negated statement, a saved draft and a partial multi-item result.
These are independent countercases for narrow predicates, not reproduced bugs
in the benchmark's complete evaluator. Trace equality can reject valid routes;
a matching fragment can accept the wrong outcome. Neither defines success alone.

Preserve infeasible and feasible tasks separately when changing stop behavior.
Removing WebArena's unachievable-task hint improves its reported overall score
while reducing success on unachievable tasks from 77.78% to 44.44%. A stronger
aggregate therefore cannot waive correct refusal or evidence of a real blocker.
Likewise, its 39-of-40 judge agreement and perfect synthetic date-format checks
do not certify every free-form answer or consequential state change.

All 22 pages, eleven figures, six numbered tables and appendices were read.
The human baseline samples one task from 170 templates, whereas the benchmark
reports 812 tasks from 241 templates; the cohorts are not interchangeable.
No source prompt, credential page, browser task, container reset or code was
executed. These are proposed oracle checks, not evidence of live-system adoption.

The fully reviewed [Position Interpolation paper](https://arxiv.org/abs/2306.15595v2),
retained 28 June 2023 version, distinguishes another pair of boundaries: accepting
a longer input and using its contents reliably. Its passkey experiment samples
32 distances with ten trials each. The reported effective-window rule requires
only 20% observed success at each sampled distance; two successful trials can
therefore satisfy it. This is evidence for that synthetic probe and threshold,
not every position, every required fact or reliable arbitrary long-context work.
Keeping every token addressable does not prove the output uses every token.

**Proposed gate:** declare nominal capacity, input completeness, required success
rate and task quality separately. Check relevant positions, multiple interacting
facts and the actual downstream result, alongside required short-input behavior.
The paper changes positional geometry even inside the original window; some old
benchmark scores regress. Its summarization experiment also truncates documents
and outputs and adds task-specific training. A larger window or an improved
overlap score cannot establish exhaustive factual coverage. Count the additional
attention, retained state and full training/evaluation cost despite unchanged
parameter shapes. Preserve the earlier admitted configuration for scoped recovery.

The mathematical rationale needs a separate check. Appendix A reverses an
exponential inequality and underestimates a derivative bound. An independently
constructed, globally bounded trigonometric score at the paper's head dimension
128 violates its printed interpolation bound. That bound and the resulting
roughly 600-fold comparison are not verified guarantees; this does not refute
the separately reported empirical gains. All 18 pages, five figures, six tables,
proofs, bibliography and appendix code were read. Only independent finite
arithmetic was run; no source code, prompt, model, training or benchmark was
executed, and no runtime configuration changed.

### Keep proxy labels separate from the outcome being protected

Slack's [invite-spam account](https://slack.engineering/blocking-slack-invite-spam-with-machine-learning)
(bulk primary200415, full retained article and both figures reviewed) uses
acceptance within four days as a label for a model intended to reduce spam.
That makes historical labels available sooner, but acceptance is not spam truth.
Nonacceptance also occurs for legitimate invitations; later acceptance is
censored by the label window. The source's3% versus70% accepted among the two
filters' would-block populations is not a common-denominator measure of spam
recall, precision or false-positive rate. Counts, uncertainty and a randomized
comparison protocol are absent. The low-harm claim remains a source judgment.

The article recommends recording features at scoring time to avoid reconstructing
them with future information. Preserve that boundary and the label's maturity
window. Blocking also prevents some outcomes from being observed: a blocked
invite's nonacceptance cannot validate the decision to block it. Any holdout,
shadow or appeal route requires its own authority; the blueprint does not
authorize sending suspected spam to measure a model.

**Proposed gate:** freeze the population, feature timestamp, label window,
decision threshold and independently adjudicated outcome sample. Report proxy
agreement separately from legitimate-user harm and missed abuse. Include late
responses, unavailable labels, language cohorts, drift and policy-induced missing
outcomes. Hold promotion if the protected outcome cannot be assessed. Retain the
previous admitted decision policy and model/feature identity for scoped recovery;
do not add a serving service when the existing owner can satisfy the contract.
The illustrated feature weights explain an additive score, not causal harm.
The article calls its probability transformation a logit; the required direction
for a linear score is sigmoid/inverse-logit. Its private data and implementation
were not read, and neither model result nor production benefit was reproduced.

### Admit new work while clearing an inherited baseline

Shopify's [code-style rollout](https://shopify.engineering/code-style-consistency-for-shopify-s-decade-old-codebase)
(bulk primary200297, full retained body reviewed) first checked changed PR lines,
then replaced noisy per-line comments with a status and drill-down details.
For inherited violations, it enabled each rule across the full CI baseline only
after that rule was cleared. This separates preventing new debt from claiming
that old debt is gone. A green changed-lines check cannot prove whole-codebase
compliance. The opt-in uptake and positive survey are source reports without
enough denominators to establish a causal productivity improvement.

**Proposed transfer:** declare the checked region and unresolved baseline for
each rule, verify mechanical fixes against independently specified behavior,
and enforce the cleared rule at the existing admission owner. Include a newly
introduced violation, an inherited violation, a file move and a behavior-changing
automatic fix. Preserve attribution and a scoped reversal of mechanical edits;
bot authorship alone does not establish semantic safety. Retire a temporary
wrapper only when the existing CI owner covers its required checks. The named
Policial and Ruby style-guide materials remain unresolved reading obligations;
this is body-level evidence, not full-source-group completion or a lint rollout
performed here.

### Preserve assistance and environmental limits when reporting generalization

**Source evidence:** [Collective Robot Reinforcement Learning with Distributed
Asynchronous Guided Policy Search](https://arxiv.org/pdf/1610.00673), retained
v1 dated 3 October 2016, section V-B and figures 7–9. The four similar robot arms
start from human demonstrations and use pose-supervised visual pretraining;
convolutional weights remain frozen during policy learning. On one unseen door,
50 trials per robot yield 90% mean success. The aggregate grid includes a cell
with 12.5% success; two shifted camera positions on one robot yield 52% and 54%.
The mean does not establish uniform performance throughout the tested region.
The single-robot comparison also changes experience diversity, so the benefit
cannot be attributed solely to asynchronous scheduling.

**Proposed transfer:** state assistance, preprocessing, training diversity and
fixed components alongside the result. Define which environmental changes must
be tolerated and keep test instances distinct from tuning instances. Compare
scheduling separately from added data diversity before assigning causal credit.
Report failures by required condition as well as an overall mean, with trial
counts and uncertainty where available. A new camera, schema, source mix or
execution environment requires evidence for that change; an earlier average
cannot clear the new boundary. This is a proposed validation rule, not robot
replication, a safety claim or evidence of production adoption here.

### Define feedback and supplied structure when comparing repeated attempts

**Source evidence:** [SPoC: Search-based Pseudocode to Code](https://proceedings.neurips.cc/paper/2019/file/7298332f04ac004a0ca44cc69ecf6f6b-Paper.pdf)
searches translations of supplied human pseudocode with supplied line alignment
and indentation. Public tests guide adaptive search; hidden tests judge the
returned program. Its budget counts compiler calls, including diagnostic prefix
probes. This differs from independent fresh attempts or a requirement that
every delivered attempt succeeds. High individual-line accuracy also coexists
with much lower whole-program success, and a fixed candidate list can omit a
needed translation regardless of later search budget.

**Proposed transfer:** specify the supplied structure, candidate space, feedback
available during each attempt and tests withheld for the final result. Count all
search and diagnostic work. Verify composition and the final consumer behavior
instead of multiplying local scores or treating more retries as missing
capability. State the tested input envelope: passing finite public and hidden
cases does not prove all-input correctness or authorized side effects. The
paper's abstract and split-specific result counts remain unreconciled in the
research evidence; no new aggregate success rate or coding benchmark is claimed.

The fully reviewed [tau-bench paper](https://arxiv.org/abs/2406.12045v1), retained
17 June 2024 version, makes the reliability distinction explicit: pass@k asks
whether at least one of k trials succeeds; pass^k asks whether all k succeed
on the same task, then averages across tasks. A best-of-many search gain cannot
stand for consistent delivery. Freeze task, simulator, policy, tool/model version,
reset state and sampling when comparing repeated trials. Report per-task results,
trial counts, uncertainty and aggregation weights; a power of an aggregate success
rate does not generally equal the average of per-task reliability powers.

Its reward compares final database state and required response substrings. The
paper explicitly notes that this can pass without required prior confirmation.
**Proposed transfer:** verify required temporal conditions at the mutation owner
as well as the resulting state. Two histories can reach the same state while
only one has the necessary authority before its write. Use the task's actual
standing authority and corrections; the benchmark's synthetic permission policy
does not override local authority or require repeatedly asking for approval.

Before a state transition consumes a one-use opportunity, collect the full
relevant request and validate its intended batch. The paper's first retail
trajectory exchanges one item and thereby blocks the second; its recovery handoff
then incorrectly repeats the old order status. Another trajectory reads both
orders but repairs only one. Preserve each outstanding condition and the actual
effects already made. A successful subset, user stop message or handoff cannot
prove the compound outcome or restore an opportunity already consumed.

A bounded proposed check includes equal final states reached with different
authority orderings, an omitted item, an intervening legitimate correction,
misleading information accepted by a simulator, and a failed partial transition.
Require the complete scoped outcome and permitted path; preserve failed attempts
and actual costs. If recovery is unavailable, retain the unfinished obligation
and current state rather than retrying as though the original state still exists.

All 50 pages, seven figures, four tables, six listings, embedded code/policies,
example conversations, appendices and bibliography were read. Only invented
event-order and finite-combinatorial checks plus printed arithmetic were run.
The simulator, source code and benchmark were not executed. Historical scores,
curated tasks and known grader gaps do not establish live RLD reliability.

### Check which evaluated predicates actually gate acceptance

The directly cited [tau2-bench repository at the retained pin](https://github.com/sierra-research/tau2-bench/tree/96a3ef92329baf908ffe9dfe188cea34e8701d2a)
contains a later tau3 release, not a frozen implementation of the 2025 paper.
Its evaluation guide distinguishes one reference trajectory, diagnostic action
matches and the task's actual reward basis. In the inspected combiner, an
evaluated diagnostic contributes to the reward only when the selected basis
includes it. A displayed failed check can therefore coexist with full reward.
An end-state hash and response-substring match do not certify the entire history.

The inspected action matcher independently searches all predicted calls for each
reference action; it does not explicitly enforce sequence order or consume a
distinct event for each match. The communication matcher searches lowercased
substrings after removing commas from the output, without checking negation or
truth. These predicates are narrower than exact authorized trajectory equality
or correct communication. Task comparison, schemas and simulator dependencies
remain incompletely read; these are static observations, not executed failures.

There is also a composition boundary in the inspected `ALL_IGNORE_BASIS` path:
the outer combiner multiplies the environment evaluator's reward, but that inner
evaluator still includes DB/assertion rewards only when the task basis selects
them. The outer mode does not itself force those omitted environment predicates
to gate acceptance. Golden-action exceptions are logged and replay continues;
an incomplete reference replay must not silently become a trusted target.
No deployed failure rate or accepted faulty task is established by this reading.

The release notes report score changes after regrading recorded trajectories,
including corrected read logging, numeric normalization and task gold values.
They explicitly reject comparing banking scores across the grading update, and
note fixes reached `main` before the version bump. A version label alone cannot
identify the grader, data or metric denominator. The reported pass^4 dips despite
no pass-to-fail flips also involve a changed infrastructure-error convention.

**Proposed transfer:** bind acceptance to named predicates at their actual owner,
including nested gates, reference-construction success and the event history
needed by the requirement. Preserve diagnostic results separately. Freeze code,
tasks, recorded outcomes, grading rules and denominators; regrade both compared
systems under the same rule before attributing a gain to behavior. Include a
diagnostic-only failure, an omitted inner gate, a failed reference replay, a
negated required phrase and repeated/reordered calls in bounded transfer checks.
Do not require one reference path when several authorized paths satisfy the task.
Only independent invented logical/arithmetic examples were checked locally.
Ten pinned files and the root page/figure were read; the complete repository,
large retained-result artifacts, dependencies and historical revisions remain
unfinished. No source program, model, benchmark or production workflow ran.

### Derive required comparison fields from the contract

Further reading of the same pinned tau2-bench repository resolves part of the
previous comparison gap. `Action.compare_with_tool_call` defaults to checking
keys supplied by the predicted call, despite its description saying all
arguments. With matching names, empty predicted arguments return true; a
matching subset can also omit an expected argument. The method does not compare
the action's requestor, although `ToolCall` stores it and environment execution
routes calls according to that role. An explicit `compare_args` projection is
another deliberately narrower check; two missing selected fields compare equal.

These are static matcher properties, not proof of successful tool execution.
The action evaluator searches calls without requiring a successful tool result;
other gates can still reject the resulting state. The inspected schema allows
an ACTION-only basis, so an omitted DB gate cannot be assumed to compensate.
No actual model, task, evaluator or domain operation was executed here.

**Proposed transfer:** derive the required field set from the admitted contract,
then check presence, values and actor/effect identity in the candidate. Do not
let the candidate choose which required facts the checker inspects. If a partial
projection is intentional, name the omitted obligations and their actual owner.
Keep a proposed call, a matched call, a successful effect and an authorized
history distinct. Include empty/subset arguments, a missing selected field,
a different caller role and a failed matching call in bounded transfer checks.
Apply only the obligations required by the real task; this does not impose the
benchmark's synthetic permission rules or a single preferred solution path.

The replay reader also pairs call/result IDs and skips tools marked non-mutating;
that flag is separate from the displayed READ/WRITE category. A replay hash thus
needs validated mutation classification and coverage of the required state.
Sorted JSON keys alone do not make integer/float representations identical;
the advertised banking fix depends on normalization at its caller, still unread.
Thirteen further pinned files were read in full. Only independent invented
comparison, hash and denominator examples were checked; whole-repository,
historical-version, benchmark and production verification remain incomplete.

### Treat a generated search probe as a hypothesis

**Source evidence:** [Precise Zero-Shot Dense Retrieval without Relevance
Labels](https://arxiv.org/pdf/2212.10496), retained v1 dated 20 December 2022,
uses a generated hypothetical document to find similar real documents. The
hypothesis may contain false details. The paper expects embedding compression
to discard those details, but its retrieval evaluations do not establish a
reliable factual filter. Retrieving an existing document establishes its source
identity; support for a particular claim still needs checking. The method also
assumes an unambiguous query when averaging hypothetical-document vectors and
leaves ambiguous queries to future work.

**Proposed transfer:** keep generated probes, retrieved sources and verified
claims distinct. Check numbers, conditions, dates and uncertainty against the
actual source before promoting a hypothesis to a fact. Test conflicting senses
and a plausible fabricated detail that attracts an irrelevant source. Measure
coverage at the required cutoff as well as rank quality: in the paper's COVID
retrieval task, the small ranking-score gap coexists with a larger recall gap.
Include per-query generation and sampling costs. A search probe may help locate
required material; it cannot clear an obligation to read every required source.
No prompts, retrieval benchmark or production system were executed here.

### Check a richer pipeline at the actual cutoff and required condition

**Source evidence:** [Contextual Retrieval Appendix II](https://assets.anthropic.com/m/1632cded0a125333/original/Contextual-Retrieval-Appendix-2.pdf)
reports separate domains, embedding providers and retrieval cutoffs. Adding
reranking to contextual embeddings plus lexical retrieval improves many results
and the reported average, yet the Voyage-2 vague-code-query failure rate rises
from 5.7% to 6.6% at ten results and from 11.3% to 12.9% at five. A better average
or ranking score does not guarantee a better result in each required condition.
The appendix's example contexts help identify a source but do not always retain
the exact number needed to answer its example question.

**Proposed transfer:** evaluate each added stage at the consumer's actual cutoff,
with the original source content and required conditions preserved. Check both
missed material and final answer support. Keep domain weighting explicit and
include the added generation, indexing and ranking costs. A relative reduction
in retrieval failures is not the same percentage-point increase in answer
accuracy. Retain a known regressing condition in the comparison; do not let an
average silently waive it. These source results were read, not reproduced.

The fully read March 2024 [RAG survey](https://arxiv.org/abs/2312.10997v5)
separates context relevance, answer faithfulness and answer relevance, alongside
noise handling, abstention, integration and counterfactual tests. Use that
taxonomy to locate failures rather than collapse them into one quality score.
An answer can faithfully repeat a false source or ignore a required part of the
question. A high similarity or text-overlap score does not settle either case;
an automated model judge still needs a checked rubric and independent examples.

**Proposed transfer:** retain a case with no supporting document, a plausible
but false retrieved claim, two documents needed together and a correct passage
whose qualifier is lost during compression. Check retrieval, retained evidence
and the final answer separately. Bind each passage to its version and original
location; a timestamp preference alone cannot prove freshness or validity.
For adaptive retrieval, record the reason for stopping and the unresolved
obligation beside the iteration limit and total cost. A confidence threshold or
filled result count cannot establish exhaustive coverage. A loop may stop at its
budget while the task remains unfinished.

All 21 pages, six figures, four tables and 182 bibliography entries were read.
This is the survey authors' historical taxonomy, not a controlled comparison or
independent reading of every listed study. Its metric table explicitly disclaims
a mature standard; several bibliography entries repeat a work, and the printed
LLMLingua citation points to a differently titled Lingua paper. These identity
limits remain visible. No listed tool, model, benchmark or retrieved program was
executed, and no new retrieval architecture is admitted by this documentation.

### Separate observed exposure, inaction and completed outcomes

**Source evidence:** [Modeling Impression Discounting in Large-scale Recommender
Systems](https://www.mitultiwari.net/docs/papers/impression_discounting_kdd2014.pdf)
uses a user's prior exposure to an item to adjust its recommendation score.
The manuscript distinguishes viewing, clicking and converting, and acknowledges
that inaction may reflect distraction or another purpose. Its association
between repeated unconverted exposure and lower conversion does not identify
each user's reason for inaction. Changing what is shown also changes which
future outcomes can be observed. The reported online gains remain source
claims; the manuscript's table and prose disagree about the best decay function.

**Proposed transfer:** establish whether an item was actually exposed before
interpreting its outcome. Keep not shown, exposure unknown, shown without action,
explicitly rejected and completed distinct. Build history from events preceding
the decision, with a declared observation window and policy version. Allow for
delayed outcomes and preserve the denominator: invitations, accepted connections,
clicks and user satisfaction are different targets. Test unseen items, repeated
exposure, sparse groups and a changed display policy separately.

Verify any score transform on its full declared input domain before using it.
The paper's printed normalization does not guarantee its claimed range for all
allowed log-transformed predictions; its printed support-squared error also
differs from ordinary per-record mean error. Independent small arithmetic
counterexamples check those formula limits, not LinkedIn's implementation.
A higher acceptance rate cannot by itself authorize suppressing a required
notification or omitting required research material. No recommender was run here.

### Distinguish finding an answer from checking a supplied answer

**Source evidence:** [BrowseComp](https://arxiv.org/pdf/2504.12516), in its
16 April 2025 version, measures difficult short-answer retrieval rather than
complete research coverage. Its follow-up gives the model a reference answer
and asks for supporting evidence; that assisted task differs from discovering
the answer unaided. Its grader checks agreement with the supplied reference,
which cannot by itself resolve an incorrect or non-unique reference. The paper
also acknowledges ambiguous labels removed after inspecting failures.

**Proposed transfer:** record whether a check received the expected answer and
what it actually establishes. Keep discovery, supporting evidence, reference
agreement and completeness separate. Retain disputed labels and the original
population when correcting an evaluation; identify the changed version and
report the effect of exclusions. Repeating an answer or selecting the most
confident sample does not replace independent source support or a coverage map.

Preserve missing confidence as missing. The paper's printed grader substitutes
100% when confidence is absent; such an imputed value must stay distinguishable
from a reported estimate before assessing calibration. Keep the grader version,
numerical tolerance and review of plausible alternative answers explicit. These
are proposed checks informed by the full paper, not a reproduced benchmark or
proof that a research corpus is complete.

### Recheck what feedback refers to before acting on it

**Source evidence:** [Deep Visual Foresight for Planning Robot Motion](https://arxiv.org/pdf/1610.00696),
retained 13 March 2017 version, replans actions from new camera observations.
Its documented failure shows why feedback alone is insufficient: when the arm
hides the target, pixel tracking can switch to the arm. The controller then
pursues the wrong object. The same optical-flow solver supplies feedback and
measures endpoint pixel error, so those measurements do not independently
establish that the intended physical object reached its required state.

**Proposed transfer:** bind each observation to the intended target and version.
Keep hidden, lost, ambiguous and observed states distinct; do not treat a newly
available signal as proof of identity. Test occlusion, replacement, delayed
feedback and a changing target. Define when to withhold further action and how
to reacquire trustworthy evidence while preserving the original goal and
constraints. Verify completion at the actual consumer boundary using evidence
that can expose a shared tracking error. More frequent retries or replanning
cannot repair a wrong target binding by themselves. The source demonstrates
short-horizon pushing, not general physical reliability or production recovery.

### Validate a shared representation for each actual consumer

**Source evidence:** [Conditional Masked Language Modeling](https://arxiv.org/pdf/2012.14388),
retained 10 September 2021 version, reports that an additional inference-training
stage improves multilingual classification while translation-retrieval accuracy
falls from 94.7% to 88.8%. Its language-component removal also improves the
reported average while worsening five of eleven individual language pairs.
A better representation for one head or average is not better for every use.

**Proposed transfer:** name the actual scoring rule, task, language and cutoff
before accepting an encoder or transformation update. Preserve required old
conditions alongside the new target, and measure their regressions separately.
Keep projection-fit data distinct from independent evaluation data; fitting a
transformation on evaluation texts does not establish its performance on unseen
cohorts. More uniform output groups do not prove correct semantic matches or
preservation of all required information. Retain source formulas and stage-label
discrepancies as unresolved when the actual implementation is unavailable.
No model or retrieval benchmark was reproduced for this transfer.

The fully reviewed [PaLI-3 paper](https://arxiv.org/abs/2310.09199v2), retained
17 October 2023 version, strengthens the consumer distinction. An image encoder
that scores worse on classification probes can perform better inside the complete
vision-language system. The comparison changes the pretraining corpus as well
as its objective, so it does not isolate the objective alone. Preserve the actual
consumer, training stage, task specialization, resolution and supplied OCR input
when comparing results. No video pretraining still permits task-specific video
fine-tuning; it does not mean the reported video result is zero-shot.

Check each required task and language beside the mean. The printed retrieval
table has a small Quechua text-to-image regression despite its “all languages”
caption, and very low absolute Māori recall despite improvement. An average of
CIDEr, accuracy and other numeric scales is not one calibrated success rate.
Likewise, fewer parameters do not establish proportional service speed: higher
resolution increases token work, and external OCR adds another system boundary.

Retain the actual evaluation cohort and missing slices. Its video appendix prints
8,096 available SMIT validation items out of 14,604 alongside “100% remaining”;
the counts imply about 55.44%. Missing videos can change difficulty in either
direction. Captioning-gap averages also differ between prose and printed rows.
These conflicts remain unresolved rather than silently repaired. A separate
caption check drops tiny groups and thresholds an external classifier; rounded
zero rates there do not prove every group is covered or every harm absent.
All 16 pages, four figures, eleven tables, appendices and bibliography were read.
No model, private corpus, OCR/API service or benchmark was executed here.

### Enforce eligibility separately from learned relevance

**Source evidence:** [Que2Search](https://doi.org/10.1145/3447548.3467127),
KDD 2021, combines semantic and token retrieval, then applies explicit location,
social and category constraints. A model being location-aware does not enforce
a user's distance limit. The paper also reports that looser retrieval can harm
the later ranker, and replacing a ranker with a better relevance score can
reduce engagement. Component quality and the required outcome can diverge.

**Proposed transfer:** retain mandatory predicates at the component that owns
eligibility. Test each predicate independently from preference or similarity,
including a highly ranked but ineligible item. When changing an upstream
threshold, check the resulting candidate distribution at downstream consumers.
Preserve the actual target: a reply, click, relevance rating and completed
transaction are different outcomes. A permissive upstream stage needs evidence
that later stages preserve the contract; adding more candidates is insufficient.
These are transfer checks informed by the full paper, not reproduced Facebook
measurements or an audit of its current services.

### Preserve constraints when generating alternative requests

**Source evidence:** [MiniELM: A Lightweight and Adaptive Query Rewriting
Framework for E-Commerce Search Optimization](https://arxiv.org/abs/2501.18056v2),
retained 10 June 2025 version, uses model-generated profiles and predicted
interaction counts to train and evaluate query rewrites. Its rising simulated
click and purchase scores do not measure real customer behavior. The same
reward machinery participates in training and evaluation, so an independent
consumer check remains necessary before claiming the intended outcome.

The paper calls added query terms generic and intent-preserving. Its examples
include changing "maternity shorts" to "women shorts" and adding "affordable"
or "for women" to a necklace query. Such changes can remove a qualification or
introduce a preference. The examples do not establish exact intent preservation;
whether they alter the retrieved products remains untested in this review.

**Proposed transfer:** retain the original request and its mandatory predicates
separately from generated alternatives. Check entities, negation, amounts, time
and other required qualifiers at the result owner. Treat expansions as candidate
discovery aids until results pass those original predicates. Include an appealing
but over-budget result, an omitted qualification and an invented preference in
the independent consumer checks. A higher learned reward cannot waive a failed
predicate. Compare retrieval coverage, semantic fidelity and actual completed
outcomes separately, including the work needed to score every alternative.

The study simulates deployment on a fixed English dataset; adaptation to actual
catalog changes and real users is not demonstrated here. Its baseline coverage
figures are imported from another study, and its compact-model claim lacks a
measured end-to-end latency or cost comparison. All 13 pages, four figures, seven
tables, equations, appendix prompts and bibliography were read as inert source
material. No profiles, rewrites, model updates or search programs were executed.

### Check that an observation can identify the required state

**Source evidence:** [Deep Image Matting](https://arxiv.org/pdf/1703.03872),
retained v3 dated 11 April 2017, states that each RGB pixel supplies three
observations for seven unknown foreground, background and opacity values.
Its model receives an image and a trimap; training combines a direct opacity
loss with a recomposed-image loss. This is a supervised, assisted task. A
plausible reconstructed image alone does not establish the correct hidden
components. The reported 49,300 training composites also contain only 493
distinct foreground objects; derived examples do not create that many
independent object identities.

**Proposed transfer:** test whether materially different required states can
produce the same checked observation. For example, if foreground and background
colors are equal, the paper's composition equation produces the same pixel for
every opacity. This is an inference from the equation, not a reported experiment.
Likewise, matching an aggregate total cannot certify its individual records.
Keep component evidence or a check that distinguishes the alternatives; report
an unresolved state when the available observation cannot do so. Preserve the
assistance and independent-identity counts in the evaluation contract. No model,
dataset, user study or production system was executed here.

### Separate a feasible construction from a method that reaches it

The full [residual-network paper](https://arxiv.org/pdf/1512.03385), retained
10 December 2015 version, describes copying a shallower solution into a deeper
model with added identity mappings. That constructs a feasible candidate under
the architecture's conditions; it does not show that the actual training method
will find it within the available budget. Its plain deeper models have higher
training error. Its 1,202-layer residual model later achieves very low training
error but worse test error than the 110-layer model. Feasibility, optimization
and generalization are separate observations.

**Proposed transfer:** retain a checkable known-good construction, then measure
whether the proposed method reaches an acceptable result on the frozen workload
within its total search budget. Record assistance, restarts and changed settings.
Test held-out conditions separately; reaching a training objective cannot clear
that gate. If the method falls short, preserve the failed required cases rather
than citing the existence of a solution as success. All twelve pages, figures,
tables and appendices were read; no model or optimizer was executed here.

### Test whether previous state helps or perpetuates an error

Google's [mobile video segmentation article](https://research.google/blog/mobile-real-time-video-segmentation/)
uses the previous predicted mask alongside the current image. Its training
includes empty masks, slightly and heavily displaced masks, and transformed
images to represent both continuity and sudden change. That is a prediction
prior, not authoritative evidence that the old object is still present.
The retained article, four diagrams and all 308 frames of its three linked
original animations were reviewed. The examples do not establish a bound on
error propagation or reproduce the reported device performance.

**Proposed transfer:** test initialization, missing prior state, a plausible wrong
prior, a large discontinuity and recovery under the same required outcome.
Check the current result independently of the state that produced the prior;
otherwise apparent consistency can preserve an old error. Preserve input order,
identity and revision when reusing prior results. Apply discard-and-recompute
only to derived predictions whose contract permits it; an authoritative record,
permission or recovery checkpoint requires its own correctness and recovery rule.
No model, application or production recovery was executed here.

### Validate an audit's labels as well as the system it audits

The full [SWE-Bench+ paper](https://arxiv.org/pdf/2410.06992), retained
10 October 2024 preprint, manually compares generated patches with reference
patches after examining test logs. It also accepts many correct patches that
differ from the reference. A different file or implementation is therefore a
signal for investigation, not a behavioral failure oracle by itself.
Its Figure 6 includes a running-loop check that its prose calls missing, and
a partial diff does not establish that omitted unchanged code is absent.
The paper's conflicting totals, rates and cost labels remain unresolved in the
research record; no corrected headline benchmark result is claimed here.

**Proposed transfer:** require a requirement-derived failing case before labeling
an alternative solution incorrect. Review the relevant complete behavior and
preserve uncertainty when the available evidence is only a diff. Audit the
auditor's accepted/rejected counts, assistance, workload and denominator too.
Keep log-confirmed execution, test passage and independently adjudicated outcomes
separate. Replacing the issue population, supplied hints or acceptance rule
changes the comparison; it cannot alone identify a gain or loss in capability.
All fourteen pages and their figures and tables were read. Only printed-number
arithmetic was checked locally; no patches, agents or benchmark were executed.

### Preserve a measurement's scenario when compressing evidence

NVIDIA's [Windows Virtual Desktop article](https://developer.nvidia.com/blog/enabling-scalable-user-experiences-with-modern-workloads-on-windows-virtual-desktop/)
contains a later generated summary that combines sixteen WebGL sessions with
7% CPU utilization. Its author text and original charts put 7% at one session;
the sixteen-session chart reports 92%, 27 FPS and 148 ms average user latency.
These are different scenarios. The nine distinct retained images were reviewed;
the knowledge-worker, video and conferencing plots also use different workloads.
The compared VM configurations are not established as equal resource or cost
budgets. Historical SKU labels and the generated summary remain source limitations.

**Proposed transfer:** retain a result together with its workload, configuration,
concurrency, statistic, unit and observation window. When summarizing several
plots, check that every combined claim belongs to the same scenario. A true
number copied from another row can make the resulting sentence false. Preserve
the conflict instead of selecting the more attractive figure, and compare cost
or capacity only after establishing the relevant resource and quality boundary.
This is a checked inconsistency in a source representation, not a reproduced
benchmark or evidence of a local infrastructure improvement.

### Preserve the evaluation unit and inspect the actual expanded input

Google's [BC-Z account](https://research.google/blog/can-robots-follow-instructions-for-new-tasks/)
reports some success on 24 of 28 held-out tasks after training across 100 tasks.
That counts tasks with some success, not successful trials or arbitrary commands.
Novel object combinations also differ from entirely unseen objects or scenes.
Corrective human interventions reportedly doubled performance over demonstrations
alone; assistance must remain part of the evaluated method and its cost.

Cursor's [prompt-design essay](https://cursor.com/blog/prompt-design) describes
previewing the exact expanded prompt with the same serialized inputs as a failing
request. Inspecting the delivered artifact can expose boundary and formatting
errors hidden in a template. It does not by itself establish model quality,
authorization correctness or safe handling of logged inputs. Its 2023 predictions
about model formatting, context windows and API control are dated hypotheses.

**Proposed transfer:** freeze independent cases, assistance, model and exact
expanded inputs before comparing methods. Report per-case and per-trial results
separately; test unseen compositions independently of seen-task variants. Check
the requested outcome at its consumer with an oracle independent of the prompt
or template being changed. Retain failed required cases and assistance counts.
Inspect sensitive inputs only within their existing authority and retention
bounds. Both retained bodies were read; the robot media, papers, dataset, prompt
libraries and supporting materials remain unread. No robot, model, library,
logging pipeline or production experiment was executed here.

### Treat the environment and its acceptance gate as experimental variables

Anthropic's [infrastructure-noise report](https://www.anthropic.com/engineering/infrastructure-noise)
compares six Terminal-Bench resource configurations with the stated model,
harness and tasks held constant. Reported infrastructure failures fall from
5.8% to 0.5% between strict and uncapped setups, while successful outcomes rise
by six percentage points. These are different measurements: preventing a crash
does not establish that the interrupted attempt would have solved the task.
More resources can also enable different solving strategies. Its SWE-bench
comparison reports a smaller effect, so the multiplier and effect size do not
transfer unchanged across workloads.

**Proposed transfer:** freeze and report resource reservation, enforced ceiling,
hardware, concurrency, wall-clock limits, model, harness, inputs and observation
window. Separate infrastructure errors from incorrect outcomes and record the
actual resource use. Predeclare an acceptable difference and evaluate it on
independent cases. A nonsignificant result such as the source's p=0.40 is not an
equivalence proof. Neither threefold headroom nor a three-point score gap is a
universal rule. Calibrating a research comparison does not authorize raising an
existing operational budget or discarding its required outcome. Time-of-day
effects in this source are anecdotal; raw trials and the figure remain unread.

Cursor's [autoinstall account](https://cursor.com/blog/bootstrapping-composer-with-autoinstall)
has one agent propose ten setup commands and expected results, then another try
three selected commands, with retries and eventual environment rejection. It
allows mocked files, services, tables and authentication. Passing those commands
can establish a useful mock environment; it cannot establish the real integration
or the ability to run an unseen task. A generator and checker using the same
description may share a mistake. **Proposed transfer:** preserve original tests,
declare every substituted dependency, independently check the required workflow,
and count rejected repositories, retries and assistance in the result. The later
Composer score is not a controlled estimate of autoinstall's contribution.
Both retained bodies were read; media, benchmark artifacts and repositories remain
open. No agent, setup command, benchmark, model or resource adjustment ran here.

### Separate a diagnostic signal from a comparable improvement

Shopify's [Ruby profiling and benchmarking guide](https://shopify.engineering/how-fix-slow-code-ruby)
separates sampled stacks, instrumented calls, CPU time, elapsed time and object
allocations. Its example assigns about 35% of a selected CPU-time section to GC;
that observation alone does not identify the allocations responsible or their
share of whole-request latency. Its reported cached-order speedup likewise does
not establish cold performance, correct invalidation or application-wide benefit.
The initial text extraction omitted the embedded scripts and outputs. A later
audit recovered their locators from the retained HTML, and eleven complete
current file contents were read. Their current gist contexts were subsequently
read and matched against those files. The separately cited unabridged script
was also read later; other sources remain unfinished. Extraction omissions are
not source absence.

**Proposed transfer:** use the profile to locate work, then compare behaviorally
equivalent paths on frozen inputs with the relevant runtime and observer overhead
recorded. Separate cold and warm state, CPU and waiting, allocations and retained
memory. Verify cache invalidation and changed inputs before counting a faster
repeated read as a gain. A warmup is a chosen workload condition, not permission
to omit a required cold-start case. No profiler, code or benchmark ran here.

Microsoft's [platform-engineering account](https://devblogs.microsoft.com/engineering-at-microsoft/building-paved-paths-the-journey-to-platform-engineering/)
recommends treating developers as customers and improving their existing tools
before building a new portal. Its study summaries, satisfaction measures, company
scale and adoption forecast are different evidence types. **Proposed transfer:**
measure workflow time, correctness, cost, adoption and satisfaction separately at
the existing owner. Do not infer causal productivity from reported feelings or
template usage. Bootstrap templates, ongoing checks and bringing old systems into
compliance have separate completion conditions. Both retained bodies were read;
their references, media and underlying studies remain open. No platform was built.

### Preserve missing observations when a model needs assumed negatives

Slack's [channel-recommendation account](https://slack.engineering/personalized-channel-recommendations-in-slack/)
uses read/write activity as a relevance proxy. It samples unobserved matrix cells
and assigns zero activity for an evaluation/modeling assumption. That is not an
observation of zero interest. Its pairwise activity transforms add an artificial
origin when only one shared user is available; the added point is a constraint,
not another independent user or proof of a unique real relationship.

**Proposed transfer:** retain observed, missing and assumed-negative labels in the
evidence even if training maps them to numeric values. Declare the proxy, sampling,
split and confidence assumptions. Test temporal and group separation, sparse and
cold-start cases, eligibility and unavailable inputs. Never export an imputed zero
as a verified operational fact. The reported 35% RMSE reduction and 22% click-through
rate measure different outcomes and populations. Serving, wording, triggers and
rollout also changed; no controlled productivity effect follows. The retained body
was read, while equations in figures, cited papers and experiment details remain
unread. No model, recommendation service or Slack operation was executed here.

### A falling violation count does not identify every permitted occurrence

Notion's [ESLint ratchet account](https://www.notion.com/blog/how-we-evolved-our-code-notions-ratcheting-system-using-custom-eslint-rules)
tracks an allowed count for each file/rule pair and gates excess violations in CI.
It automatically lowers counts after fixes and requires approval for increases.
That supports a nonincreasing-count invariant; it does not alone establish the
stronger claim that no new occurrence is introduced. Replacing one old violation
with a new one can preserve the count. This is a counterexample to the inference,
not a reproduced failure of their implementation.

**Proposed transfer:** specify whether the required property concerns counts or
occurrence identity. Pin rule/configuration versions and scanned-file coverage;
recompute against the trusted baseline and merged candidate. Test same-key edits,
renames, deletions, ignored files, checker failure and baseline increases. TSV
reduces conflicts between different keys without proving conflict freedom for
every edit. Monitoring mirrors do not own admission, and successful autofixing
does not prove semantic parity. The body was read; figures, repository and docs
remain open. No linter, hook, baseline, policy or code migration was changed here.

### A signed inventory still needs a completeness and expected-origin check

Microsoft's [historical SBOM account](https://devblogs.microsoft.com/engineering-at-microsoft/generating-software-bills-of-materials-sboms-with-spdx-at-microsoft/)
binds a manifest hash to build-session claims and validates listed file hashes
and a trusted signature before release. Those checks can detect changed listed
bytes under the signing trust assumptions. They do not establish absence of
unlisted files, complete dependency discovery or safe ingredients. The article
explicitly treats checking the expected build definition as future work.

**Proposed transfer:** independently compare the artifact's complete admitted
inventory with the manifest, then bind both to the expected source, build identity
and trusted producer. Test added unlisted files, omitted dependencies, substituted
listed bytes and a valid signature from the wrong build. Preserve format validity,
byte integrity, coverage, provenance and safety as separate evidence. The retained
body and table were read from a verified existing capture; figures and standards
remain unread. No signing service, build, SBOM validator or release was executed.

### Compare the complete agent setup under a matched task and resource budget

Anthropic's [multi-agent research account](https://www.anthropic.com/engineering/multi-agent-research-system)
reports a 90.2% internal evaluation improvement for a mixed-model lead/worker
system over a single-model baseline, without a matched-compute ablation here.
Its explained-variance and token-use observations do not isolate orchestration's
causal contribution. Consumption relative to chats is a different denominator
from cost relative to the single-agent comparator. **Proposed transfer:** preserve
the same required cases, model choices, tools, authority and total resource bounds
when measuring a workflow change; report mixed changes as confounded.

The source's durable artifact references can reduce repeated summarization, but a
summary or post-hoc citation stage does not prove full reading or claim support.
Verify exact artifacts and source locations. Evaluate the required end state
alongside authority, process and resource constraints; a correct final artifact
cannot undo an unauthorized intermediate action. The retained body and appendix
were read; figures, prompts and evaluation sources remain open. Its delegation
and self-editing instructions were not adopted. No agent, model or experiment ran.

### Validate the inferred result and the composed experience independently

Google's [in-silico labeling account](https://research.google/blog/seeing-more-with-in-silico-labeling-of-microscopy-images/)
predicts fluorescence from transmitted-light image stacks. A predicted channel is
not a measurement; an unacquired channel is not a measured zero. Its single-image
transfer example does not establish independent-donor coverage or arbitrary-label
generalization. **Proposed transfer:** preserve observed, unavailable and inferred
values and validate held-out entities, acquisition conditions and downstream uses
separately. Do not relabel a plausible derived output as authoritative evidence.

Spotify's [Encore accessibility account](https://engineering.atspotify.com/2023/3/encore-x-accessibility-a-balancing-act)
likewise shows why a valid component or attribute cannot certify the composed
interaction. **Proposed transfer:** test actual navigation, focus/order and input
modes at the consumer boundary with the relevant users or expertise. Attribute
counts, popularity and a passing automated scan do not replace that check. The
transcript is qualitative evidence, not a measured universal effect or current
conformance certificate. Both retained bodies were read; figures, reports, code
and scientific sources remain unread. No model or usability experiment ran here.

### Count accepted outcomes separately from intermediate commit throughput

Cursor's [self-driving-codebase account](https://cursor.com/blog/self-driving-codebases)
reports high commit throughput while deliberately accepting broken intermediate
states in a research browser. Models, roles, prompts, specifications and repository
structure changed across runs. Runnable research output and reported convergence
do not establish released correctness, unchanged-scope completion or a causal
gain from the orchestration architecture.

**Proposed transfer:** retain a fixed requirement-derived acceptance boundary and
report accepted features, unresolved defects, resource cost and recovery alongside
raw work counts. Experiments may investigate a different boundary only when that
change is explicitly admitted; they cannot silently weaken an existing gate. A
proposed final reconciliation branch is not evidence that it passed. The body was
read; figures and underlying artifacts remain open. Source instructions for agent
hierarchies and permissive commits were not adopted. No agent or commit ran here.

### Verify semantic state and its notification at the actual consumer

Microsoft's [Windows accessibility overview](https://devblogs.microsoft.com/engineering-at-microsoft/accessibility-insights-for-windows/)
separates captured UI Automation properties/patterns from the events that notify
assistive technology of a change. Visual focus and correct static metadata do
not establish that a screen reader received `FocusChanged`. Its [WPF tree fix](https://devblogs.microsoft.com/engineering-at-microsoft/implementing-an-accessible-checkable-wpf-tree-view/)
shows a related composition failure: a nested checkbox's toggle support did not
make the parent tree item expose toggle semantics. Putting checked state into a
name bypassed users' ordering, suppression and braille preferences.

**Proposed transfer:** test both the declared state interface and the actual
state-change path through generated containers, peers and consuming technology.
Retain the tree, state, triggering action and event interval with a failure.
A passing automated scan or visually correct control cannot certify the full
interaction. The source reports screen-reader verification; it was not reproduced.
Some linked API pages target UWP while the account describes WPF, so platform and
version identity must be checked before reuse. Diagrams, code, PR and specs remain
unread. No UI implementation, screen reader, build or application test ran here.

### Keep report resolution separate from independent defect detection

Cursor's [Bugbot account](https://cursor.com/blog/building-bugbot) measures whether
a model judges reported findings resolved by PR merge time. Reported resolution
rate and reports per run jointly describe acted-on reports; neither measures all
remaining defects, recall, false-positive harm or production correctness. Model,
prompts, category filters, tools and architecture changed across experiments.
Different diff orders and majority voting also share possible model blind spots.

**Proposed transfer:** preserve a frozen, independently labeled defect population,
unchanged categories, classifier version and acceptance boundary when comparing
review systems. Track missed defects and rejected findings alongside resolved
reports, and disclose cohort/selection changes and cost. Author spot-checks and a
higher optimization metric do not isolate orchestration's causal contribution.
The article treats executing code to verify findings as future work. Its figures,
BugBench identity, docs and underlying experiments remain pending. No scan, agent,
parallel review, autofix or source program was run here.

### Distinguish complete example contents from a complete application contract

Shopify's [Marketplace Kit account](https://shopify.engineering/shopify-api-build-latest-marketplace-kit)
embeds five gists through `script[data-sandbox-src]`; extracting visible prose
alone lost their code. All five retained file contents were read from unauthenticated
publisher-linked API representations, with exact file hashes and gist revisions.
They include an omitted redirect import/context, a literal ellipsis in setup code,
and session-context fragments that do not show downstream resolver authorization.
These are scoped examples, not standalone application or vulnerability proofs.

**Proposed transfer:** retain non-anchor material locators before removing scripts
from static prose, and verify which layer owns token validation, tenant binding,
credential use and failure rejection in the full caller/consumer path. A header
or decoded-token narrative does not establish authorization. The five current
gist contexts were subsequently read: displayed file lines and revision identity
match the API, and both representations show zero comments. Dependencies,
application behavior and historical identity remain open. No code, credential,
setup command or commerce operation was executed.

### Bind extracted observations to an explicit accuracy tolerance

Google's [Groundsource account](https://research.google/blog/introducing-groundsource-turning-news-reports-into-data-with-gemini/)
calls news-derived records verified ground truth while reporting 60% strict
location-and-time accuracy and 82% usefulness under broader tolerances. Matching
85–100% of severe events in a known archive is a different denominator from all
actual floods, including unreported, rural or short-lived events. The stated
2.6-million records/events do not independently establish unique physical events.

**Proposed transfer:** retain original reporting evidence, publication/event
clocks, translation/geocoding revisions, duplicate rules and exact tolerance at
the record owner. Validate precision, coverage and missing populations separately;
a model's confident extraction is not a new independent observation. A broader
location/time match must not silently replace a strict requirement. The body was
read; paper, dataset, eight images and validation samples remain pending. No
collector, forecast, model or disaster-response operation was run here.

### Keep seeded-memory gains separate from the memory actually deployed

Notion's [Lore account](https://www.notion.com/blog/building-shared-memory-for-ai-agents-in-notion)
reports 420/500 retrieval successes and paired task outcomes of 82/149 without
memory versus 102/149 with seeded memory: 27 gains and seven harms. The printed
counts and rounded Wilson/McNemar statistics are arithmetically consistent.
Its 45.76% recovery claim uses a hardest-task subset with an unspecified
denominator; it must not be substituted for 27/67, about 40.30%, across all paired
baseline failures. The live team vault was explicitly not benchmarked.

**Proposed transfer:** separate retrieval availability, correct selection,
application and final task success. Compare the actual maintained vault with the
same frozen tasks, models, tools and independent oracle, preserving harms, scope,
selection and cost. Expiry, reinforcement and conflict/supersession links help
maintenance but cannot establish truth or permission to write. Seeded relevant
notes do not prove a messy live collection helps. The body was read; SkillRet,
repo, pinned experiments and figure remain pending. No memory, skill, Notion,
agent hook or model experiment changed here.

### Preserve uncertainty in both the event and its observation pipeline

Cloudflare's [Korean Radar account](https://blog.cloudflare.com/ko-kr/traffic-anomalies-notifications-radar/)
shows an API example with `success: true` and an `UNVERIFIED` anomaly. Unverified
may mean a real event, a false positive or a flow-ingestion problem. Manual
confirmation checks other traffic datasets; multiple datasets can still share an
upstream failure. A delivered alert also does not establish the event's cause.

**Proposed transfer:** retain detector status, evidence coverage, confirmation,
measurement-pipeline health and notification delivery as separate facts. Verify
independence before treating agreement as corroboration, and preserve unavailable
or contradictory observations rather than converting them to zero or certainty.
Reuse an existing notification owner where appropriate, but bound filters and
fanout: this source's empty filters select all events. The retained body and
request examples were read; detector methods, APIs, IODA, routing sources, images
and four other editions remain pending. No account, notification, email, webhook,
authenticated request or integration was configured or sent.

### Match a certificate or comparison to the claim it can establish

| Source evidence | Transfer boundary |
|---|---|
| Spotify's [fixed-power account](https://engineering.atspotify.com/2024/5/fixed-power-designs-its-not-if-you-peek-its-what-you-peek-at) adapts stopping to estimated precision. | Consistency and asymptotic coverage are not finite-sample unbiasedness or exact coverage. Preserve the estimand, hypothetical effect, allocation and stated theorem conditions; do not substitute significance-based stopping. The [underlying paper](https://arxiv.org/html/2405.03487), §§3–4, gives asymptotic fixed-power guarantees for the specified alternative. Its conservative fixed-width construction also has an asymptotic coverage theorem under moment assumptions. The finite-sample comparisons are simulations. Exact finite-sample coverage for a target deployment remains open. |
| Anthropic's [application-harness account](https://www.anthropic.com/engineering/harness-design-long-running-apps) compares a $200/six-hour expanded build with a $9/twenty-minute solo build. | Scope, budget, prompts, models and tasks changed. A negotiated model contract, higher judge score or richer output does not isolate the harness's causal gain or prove all required behavior. The author reports approving real defects, later preferring middle iterations, and audio judgment limits. |
| Meta's [partially blind signature proposal](https://engineering.fb.com/2019/10/16/security/partially-blind-signatures/) seeks fraud resistance with less identifying data. | A valid issuance certificate does not prove an actual purchase, buyer consent or complete privacy. Timing, metadata, trusted client, signer admission, key context and replay-state lifetime still matter. A two-touchpoint destination example is not a formal arbitrary-journey proof. |

**Proposed transfer:** freeze the required claim and independent oracle before
optimizing a score or changing a stopping rule. Preserve harms, hidden populations,
all resource costs and the comparison's actual scope. A traffic/runtime cap that
prevents reaching precision leaves an inconclusive experiment, not a null effect.
An evaluator cannot silently expand the user's scope or waive its constraints.
For certificates, define what the issuer observed and what the verifier may infer;
bound replay state and key/expiry behavior before relying on it. These are qualified
source lessons, not verified local statistics or cryptographic implementations.
All three retained bodies were read; papers, specs, figures, videos and full
experiment artifacts remain pending. No model, signature, agent, forum message,
policy change or application run was performed.

### A faster repeated read needs the same object and a valid cached result

The recovered examples in Shopify's [Ruby guide](https://shopify.engineering/how-fix-slow-code-ruby)
include six script fragments and five output logs. The final log reports about
96,136 versus 1,797 iterations per second, a 53.50x ratio. The short fragment
obtains an order, adds four items and selects the cached subclass separately.
Its [unabridged script](https://gist.github.com/ShopifyEng/4f1d8159492bddc40537d160643f2eee),
now read in full, supplies the missing initial state: a fresh in-memory SQLite
database with one order, defined models and a MemoryStore cache. This resolves
the earlier possible multi-record selection and repeat-run append concerns for
that intended isolated fixture; those concerns applied to the fragment placed
inside an existing application. Neither version asserts equal returned prices
or exercises invalidation. Its cache key has no explicit line-item revision,
and Rails, SQLite and benchmark-ips dependencies are unpinned. Reading this
fixture establishes its supplied setup, not an executed correctness or speed
result. No script, gem installation or database operation ran here.

**Proposed transfer:** bind both paths to one explicit fixture identity and
assert equivalent outputs before timing. Change, delete and add dependencies,
then check invalidation, cold misses, recovery and concurrent updates. Separate
setup writes from measured reads and restore the fixture between trials. Record
the exact runtime, cache backend and selected warm state. A rounded zero spread
from five sleeping iterations does not prove zero uncertainty; CPU and elapsed
time remain different costs. The logs are historical source results, not a local
speedup or proof of whole-request improvement. The eleven current gist contexts
were subsequently read with file identity and zero-comment checks, as was the
separate full-script context. Historical versions and application behavior remain
open.

The directly cited [Ruby 2.7.1 Benchmark reference](https://ruby-doc.org/stdlib-2.7.1/libdoc/benchmark/rdoc/Benchmark.html)
adds a cost boundary: `bmbm` rehearses its jobs, then runs `GC.start` before each
measured job, outside that job's timing. The source explicitly disclaims complete
isolation from GC and other effects. Count these costs separately when the
required result includes them, and restore mutable fixtures between trials.
This standard-library behavior does not establish benchmark-ips's implementation
or explain its reported 53.50x result. The reference's examples and implementation
were read as inert historical source evidence, not run as a local experiment.

### Keep the measured quantity attached to a reported speedup

NVIDIA's [2021 Chinese KnowledgeVision case](https://developer.nvidia.cn/blog/knowledge-vision/)
uses over 100x data efficiency in its headline, 10x processing in its body, and
6–12 months reduced to within one month for a development cycle. Those are
different quantities with no supplied common workload, quality constraint or
reproducible baseline. Do not multiply the ratios or turn them into one measured
end-to-end gain. The full retained Chinese body and contextual illustration were
read; no benchmark, clinical result or local production benefit was established.
For a transfer experiment, freeze the quantity, denominator, workload, versions,
output-quality oracle and total cost before comparing configurations.

### A bounded coding attempt still needs a separate acceptance decision

Stripe's [Minions Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
combines agent steps with deterministic lint, push and CI steps. One or two CI
rounds bound the attempt before human scrutiny; ending that loop does not make
a failing branch successful. Reported human-reviewed merge volume does not
isolate productivity gain or prove every requested invariant. A ready devbox's
ten-second target also excludes work paid earlier by its warm pool.

**Proposed transfer:** preserve the required acceptance oracle independently of
the agent's generated checks, measure accepted outcomes and total warm/idle/run
cost, and make exhausted attempts explicit. Rule retrieval and curated tools
can reduce context cost without granting authority. The retained body was read;
figures, implementation and cited materials remain separate. No CI, push,
confirmation bypass or local agent experiment was authorized by this source.

### Query execution and metric correctness have different owners

Notion's [Data Scout account](https://www.notion.com/blog/how-we-built-a-personal-data-scientist-for-every-notion-employee)
separates metric definition, source routing, business interpretation and per-user
data access. Its reported request reduction and usage are not accuracy results.
A current-state snapshot, population denominator and complete comparison period
must remain attached to the answer; an executable query can still answer the
wrong question. Retrieval priority is not approval, and query entitlement does
not establish permission to publish into another channel.

**Proposed transfer:** compare owner-validated answers on frozen questions,
definitions, populations and dates, accounting for legitimate permission
differences. Trace metadata supports diagnosis, not truth. A SQL comment differs
from a native session tag; pooled sessions must replace or clear tags to avoid
misattribution. Separate evidence for a correction from permission to change its
definition. The body and tables were read; video, figures, guides and wrapper
implementation remain open. No query, external publication or context change ran.

### Preserve the actual variant, query set and units in a benchmark comparison

The detailed chart in ClickHouse's [Parquet account](https://clickhouse.com/ja/blog/clickhouse-and-parquet-a-foundation-for-fast-lakehouse-analytics-jp)
reports CSV at 1,588 seconds with unsorted ZSTD versus 1,630 with sorted ZSTD,
qualifying the prose's uniformly-fastest claim. Three printed processed-data
labels say GiB beside comparable TiB rows; retain the literal discrepancy until
raw results resolve it. Cold is the first run after one OS cache clear; hot is
the minimum of runs two and three. Those statistics are not tail latency under
concurrent production traffic. The linked cold/hot dashboard states also contain
43 versus 42 query-selection flags; their actual interpretation remains unread.

**Proposed transfer:** freeze variant selection, source/query revisions, included
cases, cache state and measurement units before comparing results. Preserve
per-query outcomes as well as a summed score; investigate exceptions instead of
selecting a chart that hides them. The article and all sixteen original figures
were read, with three embedded SQL examples inspected without execution. Raw
results, dashboard behavior and a locally matched experiment remain unfinished.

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
