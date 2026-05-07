# Blueprint Title

> One-sentence summary of the pattern and the type of problem it helps solve.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like:

- `trigger phrase 1`
- `trigger phrase 2`
- `trigger phrase 3`

Recommended prompt seed:

```text
Use this blueprint as a thinking lens. Transfer the principles, not the surface implementation.
Show where the blueprint suggests a solution that the default industry answer would miss.
```

---

## 2. Problem Shape

Describe the recurring problem this blueprint addresses.

- What tension, constraint, or failure pattern appears repeatedly?
- What does the default/mean-reversion answer usually do?
- Why is that default answer insufficient?

---

## 3. Source Domain

Where did this pattern come from?

- Industry/domain:
- Typical environment:
- Stakes:
- Why the domain developed this practice:

---

## 4. Core Principles

List the non-negotiable principles. Each principle should be written as an action rule.

1. **Principle name** — Explanation and implication.
2. **Principle name** — Explanation and implication.
3. **Principle name** — Explanation and implication.

---

## 5. Operating Model

Explain how the blueprint runs in practice.

```text
Input → Step 1 → Step 2 → Decision point → Feedback loop → Output
```

Include:

- actors or roles
- handoffs
- controls and gates
- metrics
- escalation paths
- recovery loops

---

## 6. Transfer Map

How to translate the source-domain practice into other contexts.

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|--------------------------|
|                      |                    |                          |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
|              |                      |            |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- condition where it is overkill
- condition where it slows learning
- condition where incentives make it unsafe

Common bad implementations:

- cargo-culting the source domain's language
- adding process without changing decisions
- using the pattern to avoid accountability

---

## 9. Bold-Idea Prompts

Use these prompts to make an LLM generate less obvious applications:

```text
What would this blueprint recommend that a conventional operator in my industry would reject at first?
```

```text
Translate the control mechanism into my domain while preserving the same failure-prevention logic.
```

```text
Design the smallest safe-to-try experiment that tests whether this blueprint transfers.
```

---

## 10. Example Applications

1. **Application context** — How the blueprint changes the design.
2. **Application context** — How the blueprint changes the design.
3. **Application context** — How the blueprint changes the design.

---

## 11. Summary

One paragraph summarizing the reusable insight.
