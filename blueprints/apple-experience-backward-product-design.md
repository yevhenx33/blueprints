# Experience-Backward Product Design

> Define the intended human experience first, then derive the smallest coherent product, technology, and operating model that can deliver it end to end.

---

## 1. Context Path Trigger

Use this blueprint when product work starts from available technology, inherited
features, competitor checklists, or organizational boundaries instead of the
experience the user should have.

Trigger phrases:

- `start with the experience and work backward`
- `make the technology disappear`
- `remove the manual, then remove the controls`
- `prototype the complete journey, not isolated screens`
- `quality must survive every seam`

Recommended prompt seed:

```text
Define the experience a user should have before discussing features or architecture. Work backward to the smallest complete product. Challenge inherited assumptions, remove interactions that do not serve the experience, expose material risk, and validate the whole journey with a working prototype.
```

---

## 2. Problem Shape

Products become collections of locally reasonable decisions. Teams begin with
their technologies, roadmaps, interfaces, and ownership boundaries; the user
inherits the seams. Feature requests add visible controls while hidden workflow
cost, recovery burden, and inconsistency accumulate. Static mockups can look
excellent while real timing, state changes, errors, and handoffs remain broken.

The governing inversion is to specify the human outcome first and treat the
implementation as a variable. Simplicity is not fewer visible elements by
itself. It is less user effort and ambiguity across the complete journey while
material state and risk remain legible.

---

## 3. Source Domain

- **Industry/domain:** Integrated consumer-product design, interaction design,
  industrial design, and prototype-led product development.
- **Source brief:** A user-provided image summarizing simplicity, assumption
  challenge, experience-first design, detail quality, integrated systems,
  omission, and working prototypes. The image's attribution to Steve Jobs was
  not independently verified; this blueprint treats it as a design brief, not
  as a primary-source quotation record.
- **Related library evidence:** [The Discipline of Omission](apple-discipline-of-omission.md),
  [The Taste Layer](apple-taste-layer.md), and [Rapid Iterative Hardware Development](aerospace-rapid-iteration.md).
- **Stakes:** Confusing products impose training, support, error, abandonment,
  and integration costs even when each component meets its local specification.

---

## 4. Core Principles

1. **Specify the experience before the mechanism** — Define the user's situation,
   outcome, feeling, and zero-explanation path before choosing features or technology.
2. **Treat the current design as hypotheses** — Separate true experience
   constraints from conventions, sunk costs, vendor boundaries, and internal structure.
3. **Subtract user work** — Remove unnecessary steps, choices, modes, and controls;
   do not merely move complexity into documentation.
4. **Own the consequential seams** — Integrate or redesign boundaries that visibly
   degrade the journey, while keeping commodity components external when their
   seams are already good enough.
5. **Prototype behavior, not appearance** — Test timing, state, transitions,
   errors, and recovery in a real end-to-end model.
6. **Make coherence the quality unit** — Judge details by whether they reinforce
   the same mental model across visible and invisible layers.
7. **Use research to discover truth, not delegate vision** — Observe behavior,
   constraints, and unmet outcomes; do not convert solution polling into a roadmap.

---

## 5. Operating Model

```text
experience contract
  -> journey and seam map
  -> assumptions split from constraints
  -> subtraction pass
  -> ownership and architecture decisions
  -> working end-to-end prototype
  -> uncoached observation
  -> critique of the largest break
  -> iterate until the gates pass
```

The product lead owns the experience contract. Design and engineering jointly
own the journey and seam map. One named decision-maker resolves conflicts between
local optimization and journey coherence. Research supplies observed evidence.
The prototype is the shared review artifact.

Gates:

- **Comprehension:** A new user can explain the product and start without guidance.
- **Completion:** The core outcome is achieved with minimal avoidable effort.
- **Legibility:** Money, permissions, destructive actions, and critical state are clear.
- **Recovery:** A material failure has an understandable, tested recovery path.
- **Coherence:** Interactions, language, timing, and system behavior share one model.
- **Viability:** The architecture, cost, accessibility, and operations can sustain the experience.

---

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|---|---|---|
| Start with experience, then technology | Hold the outcome fixed and vary implementation | Replace an admin dashboard full of service internals with one decision-oriented operating view while preserving drill-down evidence |
| No manual for the core path | Remove ambiguity at the point of action | Make an API's happy path discoverable through names, defaults, examples, and actionable errors |
| Integrate hardware and software | Resolve consequential seams across owners | Unify contract, indexer, API, and frontend semantics for one financial state instead of patching display exceptions |
| Working prototypes | Validate behavior under real constraints | Exercise onboarding, latency, failure, and recovery with a thin vertical slice before polishing screens |
| Quality through hidden parts | Preserve invariants beneath the interface | Make storage, rollback, accessibility, and error semantics as deliberate as the visible interaction |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|---|---|---|
| Minimal interface, displaced complexity | Support load or error rate rises after controls disappear | Trace total user work, restore progressive disclosure, and expose consequential state |
| Vision detached from evidence | Users admire the demo but cannot complete the real task | Test the complete journey without coaching and log observed failures |
| Indiscriminate vertical integration | Cost and maintenance expand without measurable experience gain | Own only seams that fail the experience contract; use explicit buy/build criteria |
| Endless perfection cycle | Restarts occur without new evidence or a changed governing constraint | Define gates and fix the largest measured break per iteration |
| Detail polish before structural coherence | Beautiful screens surround broken handoffs or recovery | Freeze micro-polish until the end-to-end prototype passes completion and recovery gates |

---

## 8. Anti-Patterns

Do not use this blueprint to:

- hide financial, safety, permission, or destructive state in pursuit of “magic”
- dismiss accessibility, expert workflows, documentation, or auditability
- ignore commodity components that already meet the experience contract
- treat taste or executive opinion as a substitute for observed behavior
- restart functioning work because it is not subjectively perfect

---

## 9. Bold-Idea Prompts

```text
If the user never saw our org chart, vendors, protocols, or internal data model, what would the natural journey be?
```

```text
Which controls exist only because the system cannot infer intent or maintain a trustworthy default?
```

```text
What is the smallest working journey that would reveal whether this product feels coherent under success, delay, error, and recovery?
```

---

## 10. Example Applications

1. **Financial operations console** — Start from the operator's decision and
   confidence requirement, then derive status, evidence, and escalation views
   across indexers and services. Preserve freshness and unavailability instead
   of flattening them into a reassuring top-level health badge.
2. **Developer API** — Start from the first successful integration, then design
   resource names, defaults, errors, examples, authentication, and retries as one
   journey. Internal service topology remains invisible unless it affects action.
3. **Physical-digital workflow** — Prototype setup, pairing, normal use, loss of
   connectivity, and recovery as one system. Change hardware, software, or service
   ownership only where a seam materially breaks that experience.

---

## 11. Summary

Experience-backward product design uses the intended human outcome as the
governing constraint. It questions inherited means, subtracts avoidable user
work, resolves consequential seams at their owning boundaries, and validates the
complete behavior through working prototypes. Its discipline is bounded: make
technology invisible when possible, but keep material state and risk legible;
own enough of the stack to ensure coherence, but no more; pursue detail quality
after the journey works; and use evidence to decide when refinement or restart
is warranted.
