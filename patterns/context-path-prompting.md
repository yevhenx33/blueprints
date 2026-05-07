# Context Path Prompting

> A prompting pattern that steers an LLM through an intentionally selected domain lens before asking it to solve the target problem.

## Pattern

Instead of asking for "best practices" in the target domain, first inject a proven pattern from a different domain and require the model to extract principles before proposing solutions.

```text
Use [external-domain blueprint] as a thinking lens for [target problem].
First extract the transferable principles. Then generate solutions that preserve those principles without copying surface details.
```

## Why it works

Default prompts usually activate the most common examples in the model's training distribution. Context path prompting changes the activated neighborhood by providing a strong, specific analogy. This makes the model reason from a less common but still coherent pattern.

## Use When

- the default answer is too generic
- the team is stuck in industry orthodoxy
- you want non-obvious options while preserving operational rigor
- the problem has similar constraints to another industry: latency, safety, trust, coordination, scarcity, resilience, or high variance

## Guardrails

- Transfer principles, not vocabulary.
- Ask for failure modes before committing to an idea.
- Include at least one safe-to-try experiment.
- Compare the generated idea against the default industry solution.
