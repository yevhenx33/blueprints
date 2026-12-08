# Virtual Time Driven by Events

> Test long workflows by advancing an isolated clock between consequential events, recomputing what comes next after each transition and proving that the resulting work has settled.

---

## 1. Context Path Trigger

Use this blueprint when a workflow spans hours or months but meaningful changes occur at a small number of times.

- `advance to the next consequential event`
- `recompute the event frontier after every transition`
- `separate clock position from settled business progress`
- `test the real transition logic under an isolated clock`

Recommended prompt seed:

```text
Map the existing clock reads, scheduled transitions, workers and external effects.
Design the smallest isolated virtual-time experiment using the existing business owner.
State the ordering contract, work limits, completion oracle and recovery boundary.
Show what evidence would make event skipping invalid.
```

---

## 2. Problem Shape

Billing renewals, expirations, retries and retention policies take too long to test by waiting for wall time. Sleeping less or changing the machine clock can leave dependent workers, databases and external services on different timelines. A separate simulation of the business rules can pass while the actual rules fail.

Advancing a fake clock by fixed increments also wastes work when no event is due. Conversely, jumping straight to the requested date can skip transitions that create other transitions. The initial event list is not necessarily the complete schedule.

The useful inversion is to let the next required state transition determine the next clock position. This works only where those transitions can be enumerated and the affected clock domain can be isolated. It does not accelerate actual network propagation, third-party clocks or blockchain production.

---

## 3. Source Domain

**Primary mechanism:** Stripe's [test-clock engineering article](https://stripe.dev/blog/test-clocks-how-we-made-it-easier-to-test-stripe-billing-integrations) describes advancing an object-associated clock through meaningful billing events while using existing business logic. Processing an event can introduce another event before a previously known one; the next event must therefore be found again. Ordinary time-driven processing excludes objects controlled by a test clock.

**Available companion material:** the directly cited [time falsehoods gist](https://gist.github.com/timvisee/fcda9bbdff88d45cc9061606b4b923ca) was read as its captured file, all 122 available public comments and all four inline images. Discussion claims about time zones and standards are not independently verified operating rules. A comment's purported model-generated summary recommends timestamp-based uniqueness despite the original list warning against that assumption; the attribution is unverified and the recommendation is not adopted here.

The cited Stripe documentation URL currently presents a short [Simulations overview](https://docs.stripe.com/billing/testing/test-clocks). Its available contents were read in full. That is not a claim to have read an entire technical manual or reconstructed the historical guide. The primary article's three diagrams were also reviewed.

**Evidence limit:** these are publisher descriptions and captured materials, not reproduced Stripe results. The stronger target-boundary, same-instant ordering, work-budget and recovery rules below are a proposed transfer contract. The article does not fully specify them. Its use of “hybrid logical clock” does not establish use of a distributed causal-clock protocol.

Research provenance: `technical-blog-blueprints-20261018/bulk-1`, primary response 200376; full companion-file/discussion record 203548 and current overview 203844. No production application has been tested.

---

## 4. Core Principles

1. **Keep one business owner.** Change how time reaches the existing transition logic. Do not build a second implementation of billing, expiry or retry semantics solely for the simulator.
2. **Isolate the clock domain.** Declare which objects and workers obey virtual time. Keep real schedulers from also processing those objects. Do not change the host's system clock.
3. **Recompute after every state change.** Newly created work can precede a previously discovered event. Never treat a once-read event list as authoritative for the entire advance.
4. **Specify boundaries before running.** Define events at the target, past-due events, equal timestamps, invalid backward requests and terminal states. A timestamp alone is not an event identity or ordering rule.
5. **Prove settlement separately.** Reaching the requested time does not prove that dependent work or effects completed. Expose partial, failed and unavailable states explicitly.
6. **Bound actual work.** A short virtual timeline can create an infinite same-instant chain or unbounded fanout. Limit events, scans, effects and wall time as well as virtual duration.

---

## 5. Operating Model

```text
Frozen scenario + isolated owned state + requested target
  → validate clock domain and ordering contract
  → find the earliest required transition
  → advance to its time and apply the owned transition
  → settle or explicitly track dependent work
  → recompute the next transition
  → repeat within work limits
  → advance to target when no due transition remains
  → verify final business state and effect disposition
```

### Declare the three positions

Record the **requested target**, **current virtual time**, and **settled progress** independently. Settled progress means the required transitions and effects covered by the scenario have reached their declared terminal disposition. A scheduled webhook or a queue acknowledgement alone is not delivery or consumer recovery.

Use explicit states such as pending, advancing, partial, failed and complete. A deadline or event-budget stop produces partial or failed output with the remaining work visible; it does not silently produce complete output because the clock moved.

### Define the proposed ordering contract

- Accept a target `T` only when `T >= current`. Reject a backward request unless a separately authorized reset creates a new scenario.
- Include every required event due at or before `T`. An event exactly at `T` is included under this proposed contract.
- If no event is due, move to `T` without inventing intermediate transitions.
- After each transition, query the authoritative next event again, including newly created events at the same instant.
- Specify how already overdue events are handled. Do not silently drop them or repeatedly move time backward.
- Resolve equal timestamps using the domain's dependency and conflict rules. A stable arbitrary identifier can break a tie only when that order is semantically valid.
- Keep event identity separate from timestamp precision. Higher precision does not guarantee uniqueness or causal order.

An illustrative fixture starts at time 0 with target 10 and known events at 3 and 9. The event at 3 creates an event at 5. The expected sequence is 3, 5, 9, then clock position 10. This is a proposed test fixture, not a reported Stripe execution.

### Keep asynchronous effects accountable

Declare whether advancing waits for an effect, records it for a controlled consumer, or stops with the effect unresolved. Use a sandbox for real external systems where one exists. If duplicate delivery is possible, retain an effect identity and use the existing owner's duplicate handling or reconciliation contract.

An uncertain acknowledgement is not permission to repeat an irreversible effect. Inspect the owning system or hold that branch for reconciliation. Virtual time does not make an outside service's clock, block height or settlement finality advance.

Use an existing ownership mechanism to prevent overlapping advances. Add a generation or fence only when resets, retries or overlapping workers actually require protection from stale work; it is not a prerequisite framework for every single-process fixture.

### Bound cost and retain enough recovery state

Set limits before the run for total transitions, transitions at one instant, emitted children, pending effects, retries, clock domains and retained state. Also cap next-event query scans and elapsed wall time. Skipping empty seconds can still be expensive if each next-event lookup scans the entire database.

Track actual wall latency, query work, peak memory, retained bytes, effect attempts, unresolved effects and the number of transitions processed. Compare these costs on the same scenario and final-state oracle. “Months simulated” is a coverage label, not a throughput measurement by itself.

For restart, retain only the scenario's owned state, clock/cursor, event identities and effect dispositions needed to resume safely. Define how to reconcile a crash between a business transition and its acknowledgement. Do not back up a whole shared database or VPS for an isolated clock experiment.

### Verify before adoption

Begin with a tiny frozen scenario whose expected event sequence and final business values are specified independently by a domain owner. Compare it with a bounded reference execution that visits every required transition. Sharing the same business code prevents drift but can also share bugs, so code reuse alone is not the correctness oracle.

Cover these material cases:

| Case | Required observation |
|------|----------------------|
| Event creates an earlier event | Newly created event runs before the old later event |
| Event exactly at target | Included according to the declared boundary |
| No events | Clock reaches target without invented business work |
| Equal-time dependent events | Domain order and final state match the fixture |
| Unbounded same-instant chain | Budget stops explicitly with work still visible |
| Backward target | Rejected without changing the scenario |
| Crash during transition | Owned state and effect disposition reconcile before resume |
| Stale worker after reset, if resets exist | Old work cannot mutate the new scenario |
| Asynchronous effect with uncertain acknowledgement | Remains unresolved until reconciled |
| Ordinary scheduler overlaps the scenario | Isolation prevents duplicate processing |

**Falsifier and stop:** if required transitions cannot be enumerated, clock reads cannot be isolated, real workers cannot be excluded, or external effects cannot be reconciled, stop dependent implementation. Resolve that owner boundary or choose another experiment explicitly; do not drop the required behavior to make the simulation pass.

---

### Evidence extension: stream event time is not the test scheduler's clock

Shopify's [Beam-for-search introduction](https://shopify.engineering/apache-beam-for-search-getting-started-by-hacking-time)
separates source event time, Kafka record creation time and processing time.
Historical replay can cross minutes of event time in milliseconds of execution;
a five-minute lateness example is not an instruction to sleep five wall minutes.
The article's Java documentation remains unread; its session-join diagram and
cited 110-line Kafka source were subsequently reviewed in full.

For a proposed stream test, advance the intended clock explicitly. Changing a
virtual execution clock does not itself advance source watermarks, deliver every
partition's data or finalize a join. A watermark is a progress estimate, not an
automatic sorter or proof that all earlier events have arrived. Specify source
partition/idleness behavior, window/trigger rules, permitted late arrivals and
what happens after the accepted lateness boundary. Do not silently narrow the
accepted event population to obtain a passing or faster replay.

Replay the same accepted events in different arrival orders and at different
execution speeds. Check the timestamp assignment and actual sink result, including
late updates, duplicate delivery, stalled partitions and restarted consumers.
Keep the required semantic result and its publication frontier separate from
elapsed test time. The retained article prose, session-join diagram and complete cited source were
read; exact runner behavior and the remaining documents are not verified. No
Beam job, clock, broker, timestamp or production pipeline was changed here.

The [cited source at its captured revision](https://gist.githubusercontent.com/geekigirl/738ead73033ae673483ab9690452f10f/raw/94b30f0591a91109b26269ab609bbd835a610660/KafkaSearchSource.java)
contains a placeholder deserializer: it leaves the query empty and assigns
`Instant.now()` instead of decoding the payload's original event time. A custom
timestamp getter cannot recover information the decoder discarded. Replaying
this illustrative code as written would therefore not preserve the event-time
history described in the article. It also concatenates CSV fields without
escaping and sets two timestamp-policy options whose exact version-dependent
precedence has not been verified. Treat it as a teaching skeleton, not a tested
replay implementation. Verify decoded values and sink representation against
frozen source records before interpreting time or throughput measurements.

### Evidence extension: calibrated simulation is a screening loop

NVIDIA's [Korean DynoSim article](https://developer.nvidia.com/ko-kr/blog/dynosim-simulating-the-pareto-frontier/)
describes a different use of event time: measured engine-pass durations feed a
model of scheduling, routing, worker startup and cache movement. The retained
prose and captions were read in full; figures, cited implementations, traces and
other language editions remain unread. No simulator or cluster was run here.

Keep this distinction explicit. A clock-controlled billing test can execute the
existing business transition owner. A serving simulator substitutes modeled
durations and resource behavior for hardware execution. Sharing an event queue
does not prove those substitutes cover every contention or failure mechanism.
Neither result supplies the other's correctness or performance evidence.

Preserve feedback when constructing the next event frontier. A fixed arrival
trace and a client that issues another request only after completion represent
different workloads. Routing changes cache placement and worker queues; startup
delays change when added capacity becomes usable. Advancing time without these
state dependencies can produce an optimistic result even with accurate atomic
engine timings. Pin backend, model, hardware, parallelism, worker count, policy,
cache state, trace and metric definitions before comparing candidates.

Use the simulation to reject poor candidates and choose bounded real-system
experiments. Retain an outer validation loop with independently measured outcomes
and calibration limits; a reused search trace is not a held-out validation set.
Report latency constraints and resource cost together: the article describes
cache-affine routing improving prefill while increasing decode pressure. Its
5–10-second scaling interval result assumes immediate startup; its cold-start
experiment changes that assumption. Neither is a universal production setting.

Virtual-time compression is also distinct from inference acceleration: the
reported 60.1 simulated minutes in 2.41 wall seconds measure simulator execution.
The article presents continuous production tuning as future work. A favorable
simulated score does not authorize configuration changes or prove live adoption.
Provenance: `technical-blog-blueprints-20261018/bulk-3`, response 400083; all
transfer requirements above remain proposed until tested at their target owner.

## 6. Transfer Map

| Source element | Reusable mechanism | Transfer target and limit |
|----------------|--------------------|---------------------------|
| Billing clock attached to test objects | Isolated time domain over existing state logic | Expiry or retention fixtures; all relevant clock reads must obey the domain |
| Next billing event | State-derived transition frontier | Retry workflows; newly emitted retries require a fresh frontier |
| Event creates another event | Recompute after mutation | Multi-stage eligibility or vesting; ordering must come from domain rules |
| Exclusion from ordinary scheduling | One active processing authority | Background cleanup tests; exclusion must cover every real worker |
| Advance to a requested date | Separate target from settled progress | Long scenario tests; external systems retain their actual timing |

Use [Phase-Based Orchestration](06-phase-based-orchestration.md) for dependent stage sequencing and [Readiness and Observability Contract](11-readiness-observability-contract.md) for what consumers can rely on. Their examples are reasoning aids, not verified implementation or recovery commands. Virtual-time control has its own event-frontier and isolation invariant.

---

## 7. Failure Modes and Mitigations

| Failure | Early signal | Mitigation |
|---------|--------------|------------|
| Newly created event skipped | Final balance looks plausible but transition history differs | Recompute from owned state after each transition; check the independent sequence |
| Real and virtual workers both run | Duplicate effects or nondeterministic state | Exclude clock-owned objects at the real scheduler boundary |
| Same-instant chain never ends | Virtual time stays fixed while work grows | Cap same-instant transitions and children; expose pending work |
| Timestamp used as identity | Events overwrite or deduplicate each other | Preserve domain event identity independently of time |
| Clock advances before effects settle | Target reached with pending deliveries | Separate virtual position, business progress and effect disposition |
| Recovery repeats an uncertain effect | External action occurred without local acknowledgement | Reconcile at the effect owner before retry |
| “Fast” simulation scans everything repeatedly | Low transition count but high database work | Bound and measure lookup work, then improve the existing next-event owner |
| Frozen source description mistaken for current behavior | Historical guide now resolves to another page | Retain representation identity and qualify available-version coverage |

---

## 8. Anti-Patterns

Do not use this pattern as proof of real-world timing, network propagation, timezone-law correctness or external finality. Avoid it when clock-dependent transitions cannot be identified or isolated. A direct fixture is simpler when the scenario contains one immediate transition and no meaningful time dependence.

Common bad implementations include changing the host clock, duplicating business rules, caching the initial schedule, advancing directly to the target without intermediate transitions, treating queue admission as completion, using finer timestamps as unique IDs, and retrying uncertain effects without checking their owner.

---

## 9. Bold-Idea Prompts

```text
Which long test spends most of its time waiting for nothing to happen?
Can its existing owner expose the next required event without another simulator?
```

```text
What new event could invalidate the schedule we computed before this transition?
What independently specified fixture would reveal that omission?
```

```text
If the clock is already at the target but the consumer is wrong, which progress
boundary did we confuse, and which owner can directly verify it?
```

---

## 10. Example Applications

1. **Subscription lifecycle:** exercise renewal, failed collection and retry eligibility through the existing billing transitions. Independently specify invoice and effect outcomes; do not infer settlement from the date alone.
2. **Retention workflow:** advance isolated records through eligibility, deletion scheduling and completion. Preserve the actual deletion owner's authorization and uncertain-effect handling. Virtual time itself grants no deletion authority.
3. **Retry policy:** compare two admitted policies on an identical bounded failure fixture. Count attempts, final outcomes, load and elapsed wall cost; faster virtual advancement does not establish a better policy.

These are proposed transfers. No RLD production owner, implementation, benchmark or adoption has been established. A concrete application requires its own owner, authority, budget, independent oracle and recovery boundary.

---

## 11. Summary

Replace waiting with state-derived event advancement when the workflow's time domain can be isolated. Reuse the existing transition owner, recompute after mutations, specify boundary ordering and measure actual work. Completion requires the declared business state and effect dispositions, in addition to reaching the requested time.
