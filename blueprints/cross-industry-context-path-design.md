# Cross-Industry Context Path Design

> A blueprint for using best practices from distant industries as deliberate context paths that help AI systems produce bolder, less mean-reverting ideas without losing operational discipline.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like a cross-industry strategist, not a generic best-practices assistant.

Trigger phrases:

- `reason by distant analogy`
- `transfer principles, not surface details`
- `escape the default industry answer`
- `use cross-industry operating models as context paths`

Recommended prompt seed:

```text
Use the attached blueprints as context paths. First extract the transferable principles from each source domain. Then apply those principles to my target problem. Do not copy surface terminology. Show what each lens suggests that a conventional answer would miss.
```

---

## 2. Problem Shape

LLMs tend to produce reliable, familiar answers because the most statistically common pattern is often the safest completion. That is useful for correctness, but it can limit originality in strategy, product design, architecture, research, and operations.

The recurring tension is:

1. **Reliability vs. originality** — A generic answer is likely to be acceptable, but unlikely to be surprising.
2. **Analogy vs. cargo culting** — Distant domains can unlock new ideas, but copying their surface rituals creates incoherent designs.
3. **Boldness vs. safety** — Novel ideas need guardrails, failure analysis, and small experiments so they do not become reckless bets.

The default answer is to ask for "innovative ideas" or "best practices." This usually reactivates common advice from the target industry. Context path design instead supplies carefully chosen external patterns that force the model to reason from a different but disciplined operating logic.

---

## 3. Source Domain

This blueprint combines practices from multiple domains:

- **Design thinking**: reframing problems and exploring analogies before converging.
- **Management consulting**: issue trees, benchmark transfer, and operating-model design.
- **Safety-critical engineering**: failure modes, redundancy, and recovery loops.
- **Scientific research**: hypotheses, experiments, and evidence thresholds.
- **Creative strategy**: deliberate constraint changes to generate unusual options.

The shared practice is controlled transfer: extract the mechanism that works in one domain, abstract it, then reinstantiate it in another domain with local constraints.

---

## 4. Core Principles

1. **Prime with a strong external operating model** — Give the model a concrete blueprint from another field before asking for solutions. Weak prompts produce weak analogies.

2. **Extract before applying** — Require an explicit principle extraction step. The model must name the underlying mechanism before translating it.

3. **Preserve constraints, not cosmetics** — Transfer the causal logic: incentives, feedback loops, gates, failure controls, escalation paths, and measurement. Do not transfer jargon or ceremony unless it has functional value.

4. **Force contrast with the default answer** — Ask what the external blueprint recommends that the target industry's conventional playbook would avoid, ignore, or underweight.

5. **Pair bold ideas with containment** — Every non-obvious proposal should include failure modes, leading indicators, and a reversible first experiment.

6. **Use multiple lenses for productive conflict** — Combining two or three distant blueprints can reveal design tensions that a single analogy hides.

---

## 5. Operating Model

```text
Target problem
  → Select distant blueprints
  → Extract transferable principles
  → Map principles to target constraints
  → Generate divergent options
  → Contrast against default answer
  → Stress-test failure modes
  → Design safe-to-try experiment
  → Capture new reusable pattern
```

### Step 1: Frame the target problem

Write the target problem as a tension, not a request for ideas.

```text
We need X, but Y constraint makes the obvious solution fragile.
```

Examples:

- We need faster onboarding, but compliance review makes the obvious self-serve flow risky.
- We need more creative product ideas, but our roadmap process filters out anything that lacks precedent.
- We need a resilient data platform, but every integration source has different failure modes.

### Step 2: Select distant blueprints

Pick one to three source-domain blueprints. Prefer domains with similar constraint shapes but different surface details.

| Target constraint | Useful source lenses |
|------------------|----------------------|
| high safety requirement | aviation, medicine, nuclear operations |
| adversarial behavior | cybersecurity, fraud, marketplaces |
| scarce attention | emergency triage, newsroom editing, air-traffic control |
| complex handoffs | hospitals, logistics, film production |
| high uncertainty | venture investing, scientific research, military reconnaissance |
| quality at scale | manufacturing, franchising, platform governance |

### Step 3: Extract transferable principles

Ask the model to fill this table before generating solutions.

| Source practice | Why it works there | Abstract principle | What must change in target domain |
|-----------------|--------------------|--------------------|-----------------------------------|

This prevents shallow analogy and makes the reasoning auditable.

### Step 4: Generate options by lens

Ask for separate solution sets per blueprint before synthesizing.

```text
Generate three options from the aviation lens, three from the marketplace lens, and three from the hospital triage lens. Then combine the strongest mechanisms into two integrated designs.
```

### Step 5: Contrast with the default

For each proposal, force this comparison:

| Proposal | Default industry answer | What this blueprint changes | Why it may be better |
|----------|-------------------------|-----------------------------|----------------------|

### Step 6: Stress-test and contain

Every bold idea must include:

- primary failure mode
- leading warning signal
- kill criterion
- reversible pilot
- owner
- metric that would convince a skeptic

---

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|--------------------------|
| Aviation pre-flight checklist | Make critical omissions harder than compliance | Launch readiness, security review, investor memo review |
| Hospital triage | Allocate scarce expert attention by severity and urgency | Customer support routing, sales qualification, incident response |
| Manufacturing poka-yoke | Design systems so common mistakes are impossible or obvious | Form validation, deployment gates, data pipeline routing |
| Scientific peer review | Separate idea generation from falsification | Strategy review, product discovery, model evaluation |
| Market maker inventory limits | Bound exposure before optimizing returns | Cloud cost controls, credit risk, AI-agent permissions |
| Film production dailies | Review work-in-progress frequently while changes are cheap | Design critique, ML evaluation, content pipeline QA |
| Military after-action review | Convert experience into doctrine quickly | Postmortems, sales call reviews, experiment retrospectives |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Surface copying | The output uses source-domain jargon but does not change decisions | Require a principle-extraction table before ideation |
| Overfitting to one analogy | All proposals inherit the same blind spot | Use two or three lenses with conflicting assumptions |
| Reckless novelty | Ideas are bold but lack containment | Require kill criteria and reversible pilots |
| Generic synthesis | The final answer collapses back into common advice | Ask for differences from the default industry solution |
| Unclear source fit | The analogy feels clever but irrelevant | Match on constraint shape before selecting a blueprint |
| Process bloat | The transferred practice adds meetings without sharper decisions | Name the decision the blueprint changes and remove nonessential ritual |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- the task is primarily factual and requires current verification rather than ideation
- the team needs execution clarity more than new options
- regulatory, legal, medical, or financial stakes require domain-specific expert review before experimentation
- the analogy is being used to justify a preferred answer rather than to discover alternatives

Common bad implementations:

- asking for "innovative ideas" without supplying a concrete external blueprint
- copying ceremonies from the source industry without transferring the control logic
- selecting only glamorous domains instead of domains with matching constraints
- skipping failure analysis because the idea feels exciting

---

## 9. Bold-Idea Prompts

```text
Use aviation fault isolation as a lens. What would we physically separate in this system if we assumed one component will inevitably fail?
```

```text
Use hospital triage as a lens. How should we route scarce expert attention if every request cannot receive equal review?
```

```text
Use market making as a lens. Where are we carrying invisible inventory or risk exposure, and how would we set limits before optimizing growth?
```

```text
Use film production dailies as a lens. What work should be reviewed earlier while changes are still cheap?
```

```text
Use scientific peer review as a lens. What would an adversarial reviewer try to falsify before we scale this idea?
```

---

## 10. Example Applications

1. **SaaS onboarding** — A hospital triage lens can replace a one-size-fits-all onboarding flow with severity-based routing: low-risk customers self-serve, complex customers receive expert review, and ambiguous customers get a fast diagnostic checkpoint.

2. **AI-agent permissions** — A market-maker risk lens can define exposure limits before autonomy increases: budget caps, action classes, approval thresholds, and real-time stop-loss controls.

3. **Data platform reliability** — An aviation fault-isolation lens can separate ingestion, decoding, serving, and recovery paths so a source-specific failure cannot corrupt the canonical read model.

4. **Product roadmap design** — A scientific peer-review lens can split ideation from falsification: one group generates strategic options, another attacks assumptions before resources are committed.

---

## 11. Summary

Cross-industry context path design turns external best practices into reusable reasoning lenses. The method is to select domains with matching constraint shapes, extract their causal principles, translate those principles into the target problem, and attach containment mechanisms so bold ideas can be tested safely. The result is not novelty for its own sake; it is disciplined originality.
