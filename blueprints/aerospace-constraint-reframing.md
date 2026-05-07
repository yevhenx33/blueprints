# Constraint Reframing

> A blueprint for solving "impossible" engineering problems by mathematically reformulating the constraint rather than fighting it — the technique that enabled Falcon 9 propulsive landing, Starship chopstick catch, and the lossless convexification algorithm that makes real-time optimal guidance possible.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like Lars Blackmore's guidance team at SpaceX, who didn't solve the non-convex rocket landing problem — they reformulated it into a convex problem that is guaranteed to converge.

Trigger phrases:

- `don't solve the hard problem — reframe it into an easy one`
- `the constraint as stated is impossible — what if we change the constraint?`
- `lossless convexification — same answer, solvable problem`
- `the rocket can't hover, so we won't try`
- `turn a non-convex nightmare into a convex guarantee`

Recommended prompt seed:

```text
Use the constraint reframing blueprint as a thinking lens. Identify the constraint that makes this problem intractable. Instead of trying harder to satisfy the constraint as stated, ask: can we reformulate the problem so the constraint disappears, relaxes, or transforms into a tractable form? Is there a different formulation that produces the same outcome but is guaranteed to have a solution?
```

---

## 2. Problem Shape

Engineers regularly encounter problems that are intractable as stated:

1. **The constraint is correct but the formulation is wrong** — The Falcon 9 booster cannot hover: even with a single Merlin engine at minimum throttle, the thrust-to-weight ratio exceeds 1 during landing (because the booster is nearly empty). This means the landing burn must be timed so that the booster reaches zero velocity at exactly zero altitude — the "hoverslam" or "suicide burn." A standard trajectory optimization approach (find the fuel-optimal trajectory that satisfies thrust constraints) is non-convex because the thrust magnitude has both a lower bound (minimum throttle > 0) and an upper bound (maximum throttle). Non-convex problems have no guarantee of finding the global optimum and can converge to arbitrarily bad local optima. Lars Blackmore and Behçet Açıkmese solved this by proving that the non-convex thrust constraint can be reformulated ("losslessly convexified") into a higher-dimensional convex constraint that is guaranteed to produce the same optimal solution. The problem didn't change — the formulation did.

2. **The physical constraint seems immovable** — Landing a 70-metre, 250-tonne rocket stage by catching it mid-air with mechanical arms ("chopsticks") seems impossible. The constraint as stated: the booster must land with centimetre-level precision at a specific location. Traditional approach: give the booster its own landing gear (heavy, complex). Reframed: delete the landing gear from the booster entirely and put the catching mechanism on the ground infrastructure. The booster becomes simpler and lighter. The precision requirement moves from "the booster must self-land" to "the booster and the tower must coordinate in real-time" — a different problem that is solvable with modern guidance and the G-FOLD algorithm.

3. **The computational constraint seems absolute** — Solving optimal trajectory guidance on an onboard flight computer in real-time (millisecond timescale) seems impossible for the full nonlinear problem. Traditional approach: precompute trajectories on the ground and upload them before flight. Reframed: use convex optimization (specifically Second-Order Cone Programming, SOCP), which has polynomial-time guaranteed convergence, enabling real-time onboard computation. The G-FOLD (Guidance for Fuel-Optimal Large Diverts) algorithm produces fuel-optimal trajectories in real-time because the problem has been reformulated into a class that has guaranteed convergence properties.

---

## 3. Source Domain

- **Industry/domain:** SpaceX guidance, navigation, and control (GN&C), computational optimal control theory, convex optimization (research by Lars Blackmore, Behçet Açıkmese, Stanford/JPL/SpaceX lineage).
- **Typical environment:** Real-time onboard guidance for powered descent — the flight computer must solve for the optimal trajectory every guidance cycle (multiple times per second), accounting for current state, remaining fuel, wind, engine performance, and landing site constraints. There is no opportunity for ground-in-the-loop decision-making. The solution must be autonomous, optimal, and guaranteed to converge.
- **Stakes:** Vehicle loss ($60M+ booster), payload loss (if the mission profile depends on booster recovery), and program credibility. A landing guidance algorithm that occasionally fails to converge or converges to a bad solution is not acceptable.
- **Why the domain developed this practice:** Apollo-era powered descent guidance (designed by MIT for the Lunar Module) used a polynomial guidance law that was robust but not fuel-optimal and could not handle arbitrary constraints. The Mars landing problem and SpaceX's booster landing problem both required fuel-optimal guidance with complex constraints (glideslope, thrust bounds, pointing constraints). Direct solution of the nonlinear, non-convex problem was computationally intractable for onboard computers. Lossless convexification made the problem tractable by proving that a specific reformulation preserves optimality while enabling guaranteed-convergence solvers.

---

## 4. Core Principles

1. **Reformulate, Don't Brute-Force** — When a problem is intractable as stated, the first instinct is to try harder: more compute, better heuristics, approximate solutions. The reframing approach asks: is there a different formulation of the same problem that is tractable? The lossless convexification of powered descent guidance proves that the original non-convex problem and the reformulated convex problem have the same optimal solution — the reformulation is "lossless." You get the same answer from a solvable problem.

2. **Move the Constraint to Where It's Cheaper to Satisfy** — The booster landing gear constraint: the booster needs landing gear (weight, complexity, failure modes). Reframe: move the landing capability from the booster (expensive, weight-sensitive, mass-constrained) to the ground infrastructure (cheap, no weight constraint, maintainable). The chopstick catch deletes hardware from the most constrained system (the rocket) and adds it to the least constrained system (the ground tower). The total system is simpler even though one component (the tower) is more complex.

3. **Exploit Mathematical Structure** — Convex problems have a mathematical property that non-convex problems lack: every local optimum is a global optimum. This means any solver that finds a solution has found the best solution. SOCP (Second-Order Cone Programming) solvers have polynomial-time complexity — they are guaranteed to converge in bounded time. By reformulating a non-convex problem into SOCP form, you trade a problem with no convergence guarantee for one with guaranteed convergence in known time — essential for real-time onboard computation.

4. **The Hoverslam as Constraint Acceptance** — Sometimes the correct response to a constraint is not to fight it but to design around it. The Falcon 9 cannot hover. Rather than adding hover capability (heavier engines, deeper throttling, more fuel), SpaceX accepted the constraint and designed a landing burn profile that works within it: the single-engine landing burn is initiated at precisely the right altitude and timing so that the booster decelerates to zero velocity at zero altitude. The constraint (cannot hover) became a design parameter (must time the burn precisely), which was then solved with the G-FOLD guidance algorithm.

5. **Prove Equivalence Formally** — A reformulation is only valid if it produces the same answer as the original problem. "Lossless" convexification means the optimal solution of the convex problem is proven (mathematically, not just empirically) to be an optimal solution of the original non-convex problem. Without this proof, the reformulation might produce an easier problem with a different (worse) answer. In engineering terms: verify that your simplification doesn't change the outcome, or quantify exactly how much it changes.

---

## 5. Operating Model

```
┌────────────────────────────────────────────────────────────────────────┐
│              CONSTRAINT REFRAMING PROCESS                              │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │  1. IDENTIFY THE BINDING CONSTRAINT                           │     │
│  │     What makes this problem hard/intractable?                 │     │
│  │     ─ Non-convexity (thrust bounds in landing guidance)       │     │
│  │     ─ Physical impossibility (can't hover)                    │     │
│  │     ─ Computational intractability (NP-hard in real-time)     │     │
│  │     ─ Resource constraint (mass budget, cost ceiling)         │     │
│  └───────────────────────┬──────────────────────────────────────┘     │
│                          ▼                                             │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │  2. ASK: CAN THE CONSTRAINT BE REFORMULATED?                  │     │
│  │                                                                │     │
│  │  ─ Can it be moved to a different subsystem?                  │     │
│  │    (landing gear → ground tower)                               │     │
│  │  ─ Can it be relaxed without changing the outcome?            │     │
│  │    (non-convex thrust → convex slack variable)                │     │
│  │  ─ Can it be accepted and designed around?                    │     │
│  │    (can't hover → precise timing instead)                     │     │
│  │  ─ Can the problem class change?                              │     │
│  │    (NP-hard → polynomial via structure exploitation)          │     │
│  └───────────────────────┬──────────────────────────────────────┘     │
│                          ▼                                             │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │  3. PROVE EQUIVALENCE                                          │    │
│  │                                                                │     │
│  │  The reformulation must produce the same outcome:             │     │
│  │  ─ Lossless: mathematically proven equivalent                 │     │
│  │  ─ Bounded loss: quantified degradation (e.g., ≤ 2% fuel)   │     │
│  │  ─ Heuristic: no formal guarantee (acceptable only for        │     │
│  │    non-safety-critical applications)                          │     │
│  └───────────────────────┬──────────────────────────────────────┘     │
│                          ▼                                             │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │  4. IMPLEMENT AND VALIDATE                                     │    │
│  │                                                                │     │
│  │  ─ Implement the reformulated solution                        │     │
│  │  ─ Validate against the original problem's requirements       │     │
│  │  ─ Test at boundary conditions (where reformulation           │     │
│  │    assumptions are most stressed)                              │     │
│  └──────────────────────────────────────────────────────────────┘     │
└────────────────────────────────────────────────────────────────────────┘
```

### Metrics

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Solution guarantee | Does the reformulation guarantee convergence? | Convex → guaranteed. Non-convex → no guarantee. |
| Equivalence proof | Is the reformulation lossless, bounded-loss, or heuristic? | Safety-critical: must be lossless. Non-critical: bounded-loss acceptable. |
| Computation time | Time to solve the reformulated problem | Must be within the real-time budget (guidance cycle time) |
| Constraint reduction | How many constraints were eliminated or simplified by the reformulation? | Fewer constraints = simpler problem = more robust solution |

---

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| Lossless convexification (reformulate non-convex to convex with proven equivalence) | Transform an intractable problem into a tractable one by changing the formulation, not the solution method | **Algorithm design:** An NP-hard optimization problem may have a polynomial-time solution if reformulated with additional structure (LP relaxation, semidefinite relaxation). **Database query:** A slow query with nested subqueries may produce the same result when reformulated as a single JOIN — same answer, tractable execution plan. **Smart contract:** A gas-expensive iterative computation may produce the same result with a closed-form formula — same output, O(1) gas. |
| Move landing gear from booster to ground tower (move the constraint to where it's cheapest to satisfy) | When a constraint is expensive in one subsystem, move it to a subsystem where it's cheap | **Frontend/backend split:** Complex validation is expensive on mobile (battery, latency). Move it to the server (cheap compute, no battery concern). Same validation, cheaper location. **DeFi gas optimization:** Complex access control logic is expensive on-chain. Move it to an off-chain verifier that produces a proof consumed on-chain. Same security guarantee, cheaper execution. **DevOps:** Running tests is expensive in CI (slow pipeline). Move flaky integration tests to a separate nightly suite. Same coverage, faster CI. |
| Hoverslam (accept the constraint and design around it instead of fighting it) | If a physical or economic constraint is immovable, stop trying to remove it and design a system that works within it | **Rate limits:** If the API rate limit is 100 req/s and cannot be increased, redesign the client to batch requests. Don't fight the limit; design around it. **Blockchain finality:** If on-chain finality takes 12 seconds, don't wait for finality on every operation. Design an optimistic system that assumes finality and handles the rare revert. **Latency:** If the database query takes 500ms minimum (physics: disk I/O), don't try to make it 50ms. Cache the result and design the UX around stale reads. |
| G-FOLD real-time optimal guidance (exploiting mathematical structure for guaranteed convergence) | Choosing the right problem class can turn an impossible real-time computation into a routine one | **Scheduling:** A general job scheduling problem is NP-hard. But if jobs have specific structure (identical machines, known durations), greedy algorithms produce optimal solutions in linear time. **Routing:** General vehicle routing is intractable. But with specific constraints (Euclidean distances, time windows), polynomial-time approximations with bounded error exist. **ML training:** Full-batch gradient descent is expensive. But with convexity assumptions (convex loss landscape), SGD converges to the same optimum with much less computation per step. |
| Formal equivalence proof (proving the reformulation produces the same answer) | Any simplification of a safety-critical system must have a formal proof that the simplified version preserves the required properties | **Compiler optimization:** Compiler passes must prove that optimizations preserve program semantics (correctness-preserving transformations). **Smart contract upgrade:** A "simplified" contract must be formally verified to preserve all invariants of the original. "It looks equivalent" is not sufficient. **Protocol migration:** When migrating from Protocol v1 to Protocol v2, prove (with tests, formal verification, or mathematical argument) that v2 produces identical outputs for all valid inputs. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Lossy reformulation presented as lossless — the reformulation changes the answer but the team doesn't realize | Solutions from the reformulated problem differ from the original problem's solutions at boundary conditions; edge cases produce unexpected results | Formal equivalence proof for safety-critical applications. Extensive boundary-condition testing for non-safety-critical applications. Compare reformulated solutions against brute-force solutions on a test set. |
| Reformulation breaks at boundary conditions — the reformulation is valid in the interior of the operating envelope but fails at extremes | Solutions degrade or become infeasible near constraint boundaries; the reformulated problem returns "infeasible" for inputs that the original problem can handle | Test the reformulation at all boundary conditions. Characterize the feasible region of the reformulated problem and compare to the original. If the reformulated feasible region is smaller, understand and document the gap. |
| Over-simplification disguised as reframing — the team removes a constraint rather than reformulating it | The simplified system is easier to build but doesn't actually satisfy the original requirement; failures occur in scenarios the removed constraint was designed to prevent | Every reformulation must produce the same outcome (or a quantified approximation). Removing a constraint is not reformulating it — it is deleting a requirement, which is a separate decision (see deletion-first blueprint). |
| Reframing as procrastination — the team spends months searching for an elegant reformulation when a brute-force solution would have shipped | No solution implemented; theoretical elegance prioritized over operational delivery | Set a time-box for the reframing attempt. If no tractable reformulation is found within the time-box, implement the best available solution (heuristic, approximate) and continue searching for a reformulation in parallel. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The problem is already tractable.** If a brute-force solution runs in acceptable time and produces acceptable results, reformulation is unnecessary complexity.
- **No formal equivalence is possible and the domain is safety-critical.** In domains where an incorrect solution can kill people (flight guidance, medical devices), a reformulation without a formal proof of equivalence is unacceptable.
- **The constraint is a business decision, not a physical law.** If the constraint is "the PM wants feature X," the correct response is to challenge the requirement (deletion-first blueprint), not to mathematically reformulate around it.

Common bad implementations:

- **"We simplified the problem"** (but lost correctness) — Dropping constraints to make a problem solvable produces a solution to a different (easier) problem. Unless equivalence is proven, this is not reframing — it is wishful thinking.
- **Elegant reformulation, no implementation** — The reformulation is intellectually satisfying but never implemented because the team moves to the next theoretical challenge. Reformulations have value only when they produce working systems.
- **Reframing when deletion is the answer** — Sometimes the constraint shouldn't be reformulated or fought — it should be deleted because the requirement that created it is wrong (see deletion-first blueprint). Distinguish between constraints that are physical laws (reformulate) and constraints that are human decisions (challenge).

---

## 9. Bold-Idea Prompts

```text
Identify the constraint that makes our hardest problem intractable. Instead of trying harder to solve the problem as stated, can we reformulate it? Is there a different problem formulation that produces the same answer but belongs to a tractable problem class?
```

```text
Where are we fighting a constraint that we should be designing around? What is our "hoverslam" — a physical or economic constraint that is immovable, where the correct response is not to remove the constraint but to design a system that works elegantly within it?
```

```text
Where can we move a constraint from an expensive subsystem to a cheap one? What is our "landing gear on the tower" — functionality that currently lives in the most constrained part of the system (on-chain, on-device, on the critical path) and could be moved to a less constrained part (off-chain, server-side, background process)?
```

---

## 10. Example Applications

1. **ZK Proof as Constraint Reframing** — The problem: verify a complex computation on-chain (expensive, gas-limited). Brute force: execute the computation on-chain. Reframed: execute the computation off-chain, generate a zero-knowledge proof, and verify only the proof on-chain. The verification is O(1) regardless of computation complexity. The constraint (on-chain computation is expensive) wasn't removed — the computation was moved to where it's cheap (off-chain), and only the verification (cheap) stays on-chain. Equivalence: the ZK proof system has a formal soundness guarantee — the proof is valid if and only if the computation was performed correctly.

2. **Database Query Optimization** — The problem: a report query joins 6 tables with complex filters, taking 45 seconds. Brute force: add more indexes, upgrade hardware. Reframed: precompute the materialized view nightly. The query against the materialized view takes 200ms. The constraint (query must be fast) is satisfied by moving the computation from read-time (expensive, latency-sensitive) to write-time (cheap, latency-tolerant). The same result, different execution schedule.

3. **Optimistic Rollups** — The problem: execute and verify every transaction on a blockchain (slow, expensive). Brute force: build a faster blockchain. Reframed: execute transactions off-chain, post results on-chain, and assume results are correct unless challenged within a dispute window. The constraint (on-chain verification is expensive) is satisfied by moving verification from "verify everything" to "verify only disputed results." The fraud proof system provides a formal guarantee: if anyone can prove a result is incorrect, it is reverted. Same security guarantee, dramatically lower cost.

---

## 11. Summary

Constraint reframing solves "impossible" problems not by trying harder but by changing the formulation. Lossless convexification transforms a non-convex optimization (no convergence guarantee) into a convex optimization (guaranteed global optimum) with mathematical proof that the answers are identical. The hoverslam accepts an immovable physical constraint (cannot hover) and designs around it. The chopstick catch moves expensive functionality (landing gear) from a mass-constrained system (the rocket) to an unconstrained system (the ground tower). The transferable insight: when a problem is intractable, the formulation is usually wrong, not the solution method. Ask "can I reformulate this?" before asking "can I solve this harder?" — and when you reformulate, prove that the reformulation preserves the properties you need.
