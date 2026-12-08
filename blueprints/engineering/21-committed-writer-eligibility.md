# Committed Writer Eligibility

> Separate the witnesses needed to write, recover and read; change writer eligibility through ordered, durable state that future owners can discover.

---

## 1. Context Path Trigger

- `writes continue but leader recovery is stuck`
- `which old writers can still complete an operation?`
- `health membership is not committed write eligibility`
- `smaller write quorums change failover availability`

Prompt seed: map every possible old and new write quorum, its durable promises, and the evidence a replacement owner must recover. State which failure placements permit writes, election, recovery and reads separately. Do not infer exclusion from a timeout.

## 2. Problem Shape

A system lowers the number of participants required on a frequent write path, but replacement leadership must still intersect every set that could have accepted an earlier value. Writes can remain available while a replacement leader cannot recover safely. A health catalogue alone cannot establish that an old leader stopped writing or that an unavailable node holds no relevant value.

The useful inversion is to make actual write eligibility explicit and durably discoverable, instead of permanently recovering against every configured participant. This needs protocol ordering and proof; deleting failed nodes from a list is insufficient.

## 3. Source Domain

Primary sources read in project `technical-blog-blueprints-20261018`, continuation 87:

- Meta's [LogDevice account](https://engineering.fb.com/2022/03/07/core-infra/augmenting-flexible-paxos-logdevice/): complete article and six figures. It reports persisting an active write set and using it during future elections. Its historical external membership path preserved write availability while sacrificing linearizable writes and blocking recovery-dependent reads.
- Howard, Malkhi and Spiegelman's [Flexible Paxos v1](https://arxiv.org/pdf/1608.06696v1.pdf): all 20 pages, four figures, bibliography and two-page TLA+ specification read. Its fixed-family safety proof requires cross-phase intersection. Section 7 suggests tracking actual prior quorums but explicitly leaves the announcement protocol outside scope.
- Lamport's [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf): all 14 PDF pages, including references. Stable promises, accepted values and unique proposal numbers survive restarts; intended responses are recorded before being sent.

**Evidence boundary:** these are primary-source mechanisms and proposed transfers. No model checker, protocol implementation, benchmark, failure injection or production change was run. The [DPaxos paper](https://www.nawab.me/Uploads/Nawab_DPaxos_SIGMOD2018.pdf), §4.3 and Algorithm 1, confirms two distinct requirements in Expanding Quorums. Initial election quorums intersect one another so a candidate can discover announced replication intents. The candidate then expands its election quorum to intersect each discovered replication quorum before proceeding. An unavailable required intersection holds the election. This verifies the published design distinction. Applying its safety argument to LogDevice still requires mapping LogDevice's intent persistence, retirement and crash recovery to the proof assumptions.

Meta reports no further stuck-recovery cases after rollout, without an observation interval or denominator. Its result figure explicitly says it is not to scale and is for discussion; it cannot establish a numerical availability improvement. One diagram labels phase two a majority despite illustrating four of twelve participants. The article's “former/later” wording about intersection is inconsistent; the directly read paper supplies the precise condition below.

## 4. Core Principles

1. **Name operation-specific witnesses.** A write acknowledgement, election, recovery, ordinary read and learned decision can require different evidence. State each guarantee and its assumptions.
2. **Preserve cross-phase intersection.** In fixed-family Flexible Paxos, every phase-one quorum intersects every phase-two quorum. Same-phase quorums need not intersect. For arbitrary subsets selected only by size, `|Q1| + |Q2| > N` suffices; the size rule does not replace proof for structured or changing families.
3. **Discover eligibility through durable consensus.** Future leaders must learn the authoritative set and its ordering context. Local health, cached membership and an external catalogue are not substitutes.
4. **Order contraction and expansion differently.** Meta stops using excluded acceptors before persisting the reduced write set; it persists an expanded set before using new acceptors. Preserve both directions.
5. **Account for delayed operations.** A correct adaptation must cover all still-possible old quorums, messages and accepted values across the transition. The source's high-level ordering is not a complete implementation specification for draining or fencing them.
6. **Separate safety from progress.** Losing a quorum can prevent progress without permitting contradictory values. A healthy existing leader may continue writes when replacement election is unavailable.
7. **Retain the admitted failure model.** The papers assume non-Byzantine participants and durable state under restart. Their results do not justify Byzantine, corruption, or arbitrary storage-loss guarantees.

## 5. Operating Model

```text
Define permitted quorum families and durable promises
  → current leader observes a candidate eligibility change
  → enforce direction-specific use/persist ordering
  → commit eligibility through the protocol
  → replacement recovers committed set and outstanding decisions
  → verify required read/write guarantees before serving
```

The replication owner controls eligibility and accepted values. The election/recovery owner consumes committed eligibility while retaining the protocol's promise and value-selection rules. A health observer can propose a change; it cannot authorize a smaller recovery set by itself.

| Transition | Source mechanism or required qualification |
|---|---|
| Remove acceptors | Stop using excluded nodes before committing the smaller set; establish that no omitted old operation can violate the recovery proof |
| Add acceptors | Commit a set containing them before first use; preserve old/new transition obligations |
| Replace leader | Start from the configured set, discover committed eligibility while gathering responses, and adjust only under the protocol's proof |
| Recover slots | Preserve the highest accepted proposal rule; finish required recovery before reads that depend on it |
| Execute ordered state | Do not skip unchosen holes; Lamport's example fills gaps with consensus-chosen no-ops |
| Quorum unavailable | Expose which operation cannot progress; do not declare missing state absent or manufacture success |

**Proposed verification before any implementation:** freeze replica identities, quorum families, persistence semantics, client acknowledgement rules and failure domains. Enumerate bounded old/new message schedules around every persistence/use boundary. Include delayed acknowledgements, concurrent candidates, process restart, stale eligibility, asymmetric reachability, and quorum loss simultaneous with leader failure. A counterexample with two chosen values, lost acknowledged data or an unauthorized read rejects the design; stop dependent implementation until the owner repairs the invariant.

Measure steady-state latency and total messages separately from election success, recovery time and read availability. Bound in-flight writes, transition frequency, persistent metadata, retransmission and recovery work. The paper's prototype changes both quorum size and message fanout; its single-VM timings are not a local estimate.

Recovery must restore compatible accepted values, promises, eligibility history and ballot uniqueness. Rolling back only a membership list can re-enable an unsafe participant. This blueprint does not authorize restarting, reconfiguring or deleting production state.

## 6. Transfer Map

Transfers are hypotheses requiring a domain-specific oracle.

| Source element | Reusable mechanism | Candidate application |
|---|---|---|
| Persistent write set | Make effect-producing eligibility discoverable by the next owner | Shard ownership, replicated ingestion, partitioned journals |
| Cross-phase intersection | A recovery witness must encounter every possible earlier decision | Versioned snapshots and checkpoint promotion, only with an explicit witness proof |
| Stop-before-shrink / persist-before-expand | Order capability use against authoritative membership differently by direction | Worker or signer admission and removal, with actual effect enforcement |
| Healthy leader with unavailable election | Separate current service from replacement recoverability | Operational panels and fault-tolerance tests |
| Grid quorum | Failure identity and placement determine availability | Rack/region placement planning rather than node-count claims |

This owner covers quorum relationships and durable writer eligibility. [Fenced Online Data Migration](12-fenced-online-data-migration.md) owns data cutover; [Intent, Attempts and Observed Effects](14-intent-attempt-and-effect-reconciliation.md) owns uncertain business effects. Neither a quorum nor a consensus log alone proves exactly-once external side effects.

## 7. Failure Modes and Mitigations

| Failure | Early evidence | Mitigation |
|---|---|---|
| Health mistaken for exclusion | Recovery discards a node because it timed out | Recover committed eligibility and satisfy the protocol proof |
| Shrink published before exclusion takes effect | Delayed writes still target omitted acceptors | Verify old-message schedules and enforcement at the effect owner |
| New nodes used before publication | Replacement cannot discover a possible write quorum | Persist expansion before use and test crash boundaries |
| Write success mistaken for recovery availability | Existing leader writes while replacements cannot elect | Monitor and test these guarantees separately |
| Failure counts hide placement | Same count passes one grid placement and fails another | Test relevant subsets and correlated failure domains |
| Memory-only promise survives only healthy runs | Restart accepts an older ballot | Persist required state before responses and verify restart behavior |
| External membership bypass masks uncertainty | Writes resume while old leader or reads remain unresolved | State the weakened guarantee explicitly; do not claim unchanged linearizability |

## 8. Anti-Patterns

- Do not shrink quorums by arithmetic alone across changing membership.
- Do not use this mechanism to excuse data loss, omit acknowledged writes, or treat old reads as irrelevant because they are rare.
- Do not infer Byzantine tolerance, exactly-once delivery or full read semantics from fixed-family Paxos safety.
- Do not implement a new consensus variant when an existing owner and established protocol already satisfy the required guarantees.
- Do not transfer a proposed dynamic-quorum enhancement as though the fixed-family proof covered it.

## 9. Bold-Idea Prompts

```text
Which rare recovery operation pays for a broad membership set that no active writer can still use? What durable evidence could safely narrow it?
```

```text
After each possible crash between use and persistence, what can the next owner prove about every earlier acknowledged or still-possible effect?
```

## 10. Example Applications

1. **LogDevice, source report:** the leader persists its changing active write set so future elections can avoid irrelevant unavailable acceptors. Simultaneous leader and quorum loss remains an availability risk.
2. **Simple Flexible Paxos, analytical example:** with ten acceptors, size-three write quorums require size-eight phase-one quorums when all subsets of those sizes are allowed. Seven responsive nodes may sustain writes through the established leader while being insufficient for a new phase one. This is a tradeoff under stated assumptions, not a fault-tolerance upgrade.
3. **Replicated ingestion, proposed:** display accepting current events, recovering prior epochs and serving committed reads as separate states. Adopt a changed eligibility mechanism only after protocol-level acknowledgement, crash and reader oracles pass; no such deployment is established here.

### Further source evidence: replacements, incarnations and warning signals

The directly cited [ZooKeeper on Twine account](https://engineering.fb.com/2020/08/31/developer-tools/zookeeper-twine/)
was fully read with its three diagrams. Its task controller can reject scheduler
operations that would endanger durability, permits one replacement at a time,
and requires successful replication between operations. It writes acknowledgements
to the affected ensemble, both persisting progress and detecting unreachability.
Faster rescheduling is not successful state restoration: the scheduler can delete
abandoned data, while the application owns replication. Atomic membership swaps
were preferred over separate removal/addition steps that could leave partial state.

The same task ID could exist on an old partitioned host and its replacement.
Counting their votes as one participant violated the required identity boundary.
The source combines task incarnation and committed membership history to assign
server identifiers. **Proposed transfer:** bind votes and effects to admitted
incarnations, not a reusable slot name. Its bounded eight-bit assignment is a
particular source mechanism, not a general collision-free identifier recipe.
Test stale participants, partial swaps, retries and restored durable state.

The account also separates continued container execution from unavailable
scheduling, and existing endpoints from unavailable discovery writes. Critical
recovery paths use prepackaged configuration, direct endpoint identities and
an independent package source; every candidate release is tested with those
dependencies unavailable. **Proposed transfer:** map recovery dependencies at the
operation level and verify the escape path under actual dependency deprivation.
A box-level cycle alone cannot establish that every operation is cyclic.

The fully read [Power Loss Siren account](https://engineering.fb.com/2021/12/16/data-center-engineering/power-loss-siren/)
and six figures describe a local rack warning that lets services drain requests
or prepare remote primary promotion while batteries still supply power. Its
90-second battery/45-second signaling timings are source design assumptions,
not universal guarantees. A physical warning can trigger preparation; it does
not replace safe writer handoff, replication or required acknowledgements.
The growth chart is explicitly illustrative. Deferred durability flushing is
described as preliminary future work; no production change or local benefit
is established by this reading.

## 11. Summary

Optimize the frequent write path only while preserving the evidence needed by its successor. Persist actual eligibility with correct use/persistence ordering, prove intersection across every still-possible prior decision, and report current progress, recovery and reads independently. The safe transfer is the ownership and ordering constraint; a new quorum protocol needs its own proof and consumer verification.
