# Progress-Aware Autoscaling

> Add workers when they can complete more useful work; isolate failed capacity and throttle dependency failures before a scaling loop amplifies them.

## 1. Context Path Trigger

Use when CPU rises while output stalls, a growing queue triggers repeated scale-outs, low-utilization broken workers mask overload, or supporting daemons dominate worker cost.

Triggers: `scaling without useful progress`, `retry-driven CPU`, `backpressure before scale-out`, `zombie workers distort averages`, `quota-limited recovery`.

Prompt seed:

```text
Map ingress, useful completions, retries, healthy worker capacity and downstream
limits separately. Show when another worker increases accepted output and when
it only multiplies failed attempts. Bound both recovery time and total fanout.
```

## 2. Problem Shape

A controller observes a proxy such as average CPU and adds workers. That policy assumes the proxy tracks useful throughput and that downstream services can accept the extra work. Dependency failures break both assumptions: workers burn CPU retrying, completion falls, and the controller adds more retrying workers.

The inverse failure also matters. An unusable worker can report near-zero CPU while its surviving peer is saturated. The fleet average looks acceptable although available capacity is inadequate. Scaling, worker repair and downstream admission are different decisions.

## 3. Source Domain

Spotify's [Autoscaling Pub/Sub Consumers](https://engineering.atspotify.com/2017/11/autoscaling-pub-sub-consumers) describes these failures in its 2017 event-delivery system. The complete article and its five authored illustrations were read. Each event type had a dedicated consumer group; CPU correlated with usage during normal operation. Provisioning failures, auxiliary daemons and failed exports broke that correlation.

The [Data Processing Pipelines chapter](https://sre.google/workbook/data-processing/) of Google's SRE Workbook corroborates the case with explicit maximum instance counts, restricted daemon CPU and throttling when no useful work is being done. Its entire text, two tables, ten figures and literal configuration example were read. These are historical operational accounts and guidance, not current cloud API specifications or a locally reproduced benchmark.

The source used exponential sleeping to suppress failed-work CPU and prevent runaway provisioning. It does not supply a universally stable controller, complete backoff parameters or a general guarantee that CPU is the right metric.


Spotify's [ELS part 1](https://engineering.atspotify.com/2015/12/els-part-1)
adds a request-routing example. The complete captured text and ten technical
native stills were read. A server that rejects work quickly can look attractive
to least-outstanding routing; several independently monitored proxies can all
lose an absolute success-rate threshold because they share one failed
backend. The directly linked [second part](https://labs.spotify.com/2015/12/09/els-part-2/)
was subsequently read in full with both native figures, through its retained
publisher redirect chain. Its own technical citations remain open. Missing
stated animations and unverified legacy image alternatives keep part 1's
full source group open.

The directly cited [C3 paper](https://www.usenix.org/system/files/conference/nsdi15/nsdi15-paper-suresh.pdf)
was read in full: all 16 PDF pages, including equations, two algorithms,
fifteen figures, table, footnotes and bibliography. Its Cassandra experiment
and separate simulation support distinguishing adaptive replica selection
from distributed rate control. The implementation used a Cassandra 2.0
development version, synthetic YCSB workloads and historical EC2 instances.
Reported tail and throughput improvements are source experiments, not local
measurements or promises for another service. Its focus is selecting one
replica under eventual consistency; strongly consistent reads are explicitly
left unresolved. No recursive outside bibliography was followed.

## 4. Core Principles

1. **Measure completed work at its owner.** Attempts, queue pulls and CPU consumption are not accepted durable output.
2. **Separate worker readiness from load.** Repair or exclude an unusable worker through an explicit health contract; do not interpret its low usage as spare capacity.
3. **Respect downstream admission.** Adding upstream workers cannot fix a saturated or unavailable shared destination.
4. **Bound every multiplier.** Cap workers, in-flight items, concurrent destination calls, retries, provisioning rate, backlog retention and shared quota use.
5. **Design recovery as well as steady state.** Useful drain capacity must exceed live ingress before a backlog can shrink.
6. **Keep efficiency separate from correctness.** Lower CPU or fewer machines is useful only if required work remains accounted for and meets its delivery contract.

## 5. Operating Model

```text
Observe ingress + accepted output + backlog age + healthy capacity
  -> identify compute shortage, failed worker or blocked dependency
  -> admit bounded work to the destination
  -> scale useful capacity or repair failed capacity
  -> verify output and quota behavior
  -> drain backlog within retained recovery coverage
```

**Owner.** Use the existing consumer and scaling owners. A new supervisory service is unnecessary unless those owners cannot enforce the contract. Keep the destination's acceptance facts authoritative; a scaler consumes them without inventing completion.

**Observation contract, proposed.** Bind input counts, output identities, failures and queue state to the same stream and observation interval. Track ready workers separately from allocated workers. Distinguish application CPU from daemon CPU, destination latency, rejected writes and retry amplification. Missing telemetry is unknown, not zero work or permission to scale without limit.

**Decision cases.** For healthy destinations and saturated ready workers, admit scale-out within the resource envelope. For unhealthy workers, repair capacity and inspect the provisioning chain. For blocked destinations, reduce admission and apply bounded retry/backoff through the existing consumer rather than multiplying pressure. Preserve queued data within its retention limit and report delayed delivery explicitly. These distinctions are proposed transfer rules, not implementation details established by the articles.

**Feedback controls.** Define observation windows, provisioning delay, maximum step size and scale-down rules before tuning. Add hysteresis or damping only where measured oscillation warrants it. Choose retry ownership so layers do not multiply retries independently. Bounded exponential backoff with jitter may be a candidate; it needs a deadline, cap and evidence for the local failure mode. Never use sleeping to conceal failed output or relabel a stalled pipeline healthy.

**Recovery budget.** With backlog B and approximately constant useful service rate mu above live ingress lambda, the ideal drain time is B/(mu-lambda), using matching units. If mu is no greater than lambda, that estimate has no finite drain. It excludes provisioning, throttling, skew and failures. Check oldest retained input, disk bytes and destination limits against measured recovery, not the ideal alone.

**Verification experiment.** Freeze an isolated input trace and independent expected output identities. Compare the current policy with a proposed policy at the same resource ceiling. Exercise a normal burst, unavailable sink, slow sink, zero-CPU unusable worker, CPU-heavy daemon, missing metrics and partial provisioning failure. Then restore the dependency while ingress continues. Require exact accepted/missing/rejected/duplicate accounting, bounded calls and workers, and backlog recovery within the agreed freshness and retention limits. Less CPU with incomplete output fails.

**Recovery of a bad policy.** Retain the prior controller configuration and worker artifact. Restore only the changed policy through its owner, preserve queued work and reconcile uncertain destination writes before replay. Reverting a threshold does not undo already written data or recover expired input.


### Routing, admission and provisioning have different owners

**Eligible work first.** Establish which replicas may answer a particular
request before ranking their speed. Preserve source identity, freshness,
authorization and required consistency. A fast stale or incorrect response is
not useful progress. A preference score cannot admit a replica that fails the
request contract. For writes, retries and speculative duplicates also require
a side-effect and idempotency contract; neither source proves that boundary.

**Rank without mistaking rejection for service.** ELS part 1 separates success
latency, failure latency, success rate and outstanding requests, and retains
positive probe traffic. This is evidence for keeping those observations
separate, not permission for unlimited probes or retries. Absolute circuit
breakers can remove all partially usable proxies during a shared dependency
failure. Relative quality can preserve degraded capacity, but it cannot prove
that any target is safe when the shared failure corrupts every answer.

**Account for invisible clients.** In C3, local outstanding work alone misses
requests from other clients. Server feedback carries queue length and service
time; a client combines their smoothed estimates with its instantaneous
outstanding count. The paper's estimate is `q_hat = 1 + outstanding * n +
q_bar`, with `n` set to the number of clients in its experiments. Its score is
`response_bar - 1 / mu_bar + q_hat^3 / mu_bar`. The convex queue penalty
reduces accumulation on a fast server. These are source-specific ranking
heuristics, not exact queue measurement, a latency guarantee, or defaults for
an unknown changing client population. Feedback can become stale within one
round trip; the paper's fastest-changing simulation shows diminished benefit.

**Admission bounds aggregate pressure.** C3 couples ranking to a token bucket
for each client/server pair, adapting sending rate to response rate. Cubic
increase, multiplicative decrease, hysteresis and a capped increase step
reduce synchronized overreaction in the evaluated workloads. Selection alone
cannot ensure that all clients together stay within one server's capacity.
Define a local aggregate limit and fairness policy; independently legal
client limits need not sum to an admissible destination load. Rate control
across existing capacity does not provision more capacity.

**Keep the waiting visible.** C3 parks a request when every eligible replica
has exhausted its sending allowance. Its per-replica-group actor mailboxes
provide isolation. A transferred design must additionally bound queued items,
bytes, age and scheduling work, enforce the caller's end-to-end deadline, and
cancel or reject explicitly when admission cannot occur. Moving server wait
into a client queue cannot count as lower user latency. Measure admission wait,
network/service time, all attempts and useful completion together.

**Test the coupled loop.** Extend the isolated experiment with a fast-failing
replica, heterogeneous service times, skewed client demand, a shared backend
failure, stale feedback, synchronized recovery and offered load beyond total
capacity. Freeze the same request identities, correctness oracle, resource
ceiling and arrival trace. Account for every rejection, timeout, cancellation,
duplicate and completion; compare full end-to-end tail latency and successful
throughput. Check bounded queue growth and per-tenant starvation. Restore the
previous routing/admission configuration without discarding accepted work.

**Do not add speculative load from a latency graph alone.** C3's speculative
retry trial made p99 worse by up to five times; the authors proposed increased
disk seeks as a cause and did not investigate further. ELS's benchmark changed
relative results after a hardware swap and left the cause unknown. Both are
boundaries on generalization. Any retry or hedge needs its own total-attempt,
side-effect, cancellation and capacity budget, with success measured at the
original caller. No local deployment or controller change has been performed.


### A retry-aware ranking estimate still needs a bounded request contract

ELS part 2 measures successful latency `l`, failed latency `f`, success
fraction `s` and local outstanding requests `q`. Its illustrative retry model
uses `L = l + (f + 800) * (1/s - 1)` in milliseconds, then `E = L * (q + 1)`
and inverse-`E` sampling weights. The 800 ms term is the source's deliberately
pessimistic client round-trip assumption, not a transferable default. The
geometric retry expectation assumes repeated independent trials with the same
success probability. Actual rerouting, correlated outages, deadlines and
changing probabilities can invalidate it. The expression is undefined at
`s = 0`; the captured article does not provide a complete cold-start,
zero-success or stale-sample policy. Define these states rather than silently
substituting zero latency or unbounded traffic.

The final queue-penalty expression in the captured HTML is literally
`1 / L / (q + 1)3`; its exponent typography is ambiguous in that migrated
representation. The prose attributes the stronger queue penalty to C3 and
reports better p99. Do not silently reconstruct a versioned implementation
from that typography. C3's independently read equations have an explicit
cubic penalty, with a different queue estimator and separate rate control.

The article omits client exponential backoff from the model and acknowledges
that downstream fanout fits the estimate poorly. Its statement that the
omission changes little is not a bound. For example, a small number of retries
can add seconds of policy-controlled waiting even when failure responses take
milliseconds. Set total attempts, total deadline and backoff caps at the
request owner, include those waits in caller latency, and test shared failures.
A lower score for a quick failure must never substitute for required success.

Its measurements use forward exponential decay. Short windows are noisy at
low traffic; long windows react slowly. A configurable desired sample count
adapts the time bias to traffic. Transfer the sample-count versus reaction-time
tradeoff, not a fixed one-minute window. Track observation age and minimum
sample evidence; a quiet endpoint's old score is not current proof of health.
The source tried dividing by observed parallelism and got worse performance,
with cause unknown. Do not assume a reported core count or an unvalidated
parallelism estimator improves routing. Its single-router observations also
omit other routers' outstanding work; test that blind spot before choosing
local simplicity over server feedback.

### Keep uncertain observations from destabilizing an established model

Fly's cluster article directly cites the [Vivaldi paper](https://sites.cs.ucsb.edu/~ravenben/classes/276/papers/vivaldi-sigcomm04.pdf).
All twelve pages and sixteen figures were read, including the algorithms and
evaluation qualifications. Its adaptive update weights a new sample using both
local and remote estimated error. A newly joined, uncertain node can learn
quickly from established nodes while those nodes move less in response to its
uncertain coordinates. Large fixed updates instead disrupt the existing model
and can oscillate. These are historical experimental results, not a local
performance or formal convergence result.

The sampling contract matters as much as the update. Nearby-only communication
can preserve local relationships while folding the global coordinate system.
The evaluation combines nearby and distant samples; some nearby selections use
the simulator's global network knowledge. Its real-network matrices are held
fixed during simulation, and reported results depend on the sampled hosts and
outlier filtering. The paper explicitly does not defend against malicious nodes.
Estimated or self-reported error is not an independently trusted confidence score.
Its simple-algorithm pseudocode also differs from the displayed update equation;
do not silently turn that illustration into a verified implementation.

**Proposed transfer:** when existing admission or routing uses an estimated model,
retain observation age, coverage and calibration error alongside the estimate.
Bound how far an uncertain sample can move an established model, while defining
the cold-start and missing/zero-error cases explicitly. Do not equate agreeing
local samples with global coverage. Compare fixed and adaptive update rules on
the same frozen workload, then inject uncertain entrants, biased sampling and
topology changes. Require the unchanged correctness gates, accepted progress,
recovery time and observation cost; calibration alone does not qualify a target
for service. No probes, coordinate algorithm or routing changes ran here.

### Budget replicated state and destination capacity together

Scio's [current FAQ](https://spotify.github.io/scio/FAQ.html), read in full,
retains a historical example where scaling Dataflow workers increased pressure
on Bigtable's write limit and could fail the job. It also distinguishes hash
joins that replicate a small right-hand side from joins that shuffle data, and
describes side-input cache fallback to disk or network. Its approximate memory
sizes and old SDK-specific settings are source context, not current defaults or
local recommendations. The current [framework comparison](https://spotify.github.io/scio/Scio,-Scalding-and-Spark.html)
was also read in full; it describes static planning and side inputs replacing
some driver/broadcast patterns.

**Proposed transfer:** account for replicated decoded state as well as input
bytes. If each worker process holds one copy, a baseline is worker count times
processes per worker times decoded side-input bytes, before object, index,
buffer and cache overhead. Verify the actual sharing boundary. Fleet RAM cannot
make a required per-process object fit, and fitting in heap does not establish
that it fits in the effective cache. More workers can multiply memory use and
fallback reads while the same shared destination remains quota limited.

Choose join placement, cache size, worker concurrency and destination admission
against the same useful-output contract. Treat the destination's accepted rate
as a bound; increasing attempted writes cannot raise it. Repeated rejections or
cache misses must not be counted as additional independent demand. Preserve
hot-key multiplicity, outer-join unmatched records and exact versus approximate
membership when comparing a cheaper execution strategy.

Extend the isolated experiment with a fixed destination quota, a right-hand
side whose decoded representation exceeds cache, skewed keys and concurrent
workers sharing that dependency. Compare accepted output identities, oldest
unfinished age, replicated memory, fallback traffic and total attempts at the
same resource ceiling. A throughput gain fails if it drops required join rows
or merely shifts waiting into an unmeasured cache, queue or provider. Restore
the prior planning/admission settings while retaining uncertain effects and
queued work. No cloud setting or running worker was changed for this research.

The directly cited [false-sharing article](https://mechanical-sympathy.blogspot.com/2011/07/false-sharing.html)
adds a physical boundary: independent counters may still contend for one cache
line. Its entire text, Java example, cache diagram and timing plot were read.
The author qualifies the 2011 four-core benchmark because separate objects'
actual allocation layout is not guaranteed. Its JVM layout and padding examples
are historical; no current layout, hardware result or source benchmark was run.
**Proposed transfer:** before multiplying workers, identify shared physical
resources as well as logical keys. Verify actual layout and contention on the
target configuration before changing it. Hold required work and semantics fixed
when comparing layouts, and include added memory and cache footprint in the cost.
Logical independence alone cannot establish independent scaling.

### Bound background work before increasing serving capacity

GitHub's directly cited [Stretching Spokes account](https://github.blog/engineering/infrastructure/stretching-spokes/)
and its proxy-to-fileserver diagram were read in full. Its historical reference
updates require four network round trips and roughly a third of a second each.
One user update can generate more than a hundred bookkeeping reference updates,
creating about thirty seconds of work. Coalescing some bookkeeping transactions
and prioritizing user updates addresses that induced work before adding replicas
or workers. These are publisher descriptions and historical timing examples,
with no local throughput or recovery experiment.

The same account keeps reference updates transactional by checking old values,
locking references and making replica results deterministic. Its incremental XOR
checksum summarizes reference names and values. A cheap summary check is useful
within its declared scope and hash assumptions; matching it is not independent
proof of missing-object absence, collision freedom or every consumer's state.
Nearest-replica routing requires an in-sync witness, rather than proximity alone.

**Proposed transfer:** measure required user work and the background work each
accepted update creates. Coalesce only updates whose intermediate states the
contract does not require. Bound background age and catch-up capacity as well as
interactive delay, so priority does not silently starve recovery. In an isolated
replay, vary induced fanout and replica latency while holding the user workload
fixed; require unchanged committed effects and eventual bounded bookkeeping.
More serving capacity is not a substitute for controlling write amplification.

Slack's [2019 Vitess case study](https://www.cncf.io/case-studies/slack/) adds the
placement constraint: hot workspace shards coexisted with many idle hosts, and
cross-workspace product features weakened the original placement assumption.
The whole case text was read; its office photographs and project logos add no
technical contract. Retaining MySQL semantics constrained the migration, while
changing storage, row representation and migration together added complexity.
The reported latency and query volumes are historical interview claims. Before
proposing repartitioning or a new storage layer, establish the actual hot-key and
cross-partition access pattern, existing query semantics and recovery boundary.
Fleet capacity alone cannot establish that an indivisible hot shard can progress.

Scio's [2017 adoption account](https://engineering.atspotify.com/2017/10/big-data-processing-at-spotify-the-road-to-scio-part-2/)
was read with its REPL, pipeline-count and resource-counter figures. Its resource
screenshot shows zero current allocations alongside nonzero accumulated resource
hours. Current load, peak capacity, time-integrated cost and accepted output are
different observations. The adoption chart's second series has no visible legend;
do not assign it a workload type or infer a streaming share from its color.
The REPL image shows a command and cache message, without its final results.

The directly cited [Sparkey Java README](https://github.com/spotify/sparkey-java)
was read in full with its benchmark table and literal result blocks. It reports
different lookup and append tradeoffs for compression: reducing disk traffic can
help disk-bound appends while adding work to lookups. Its current Java 22+ advice
and older measurements use different versions, cardinalities and workloads.
Reported operations per second also do not measure transferred bytes or accepted
application effects. These are source measurements, not a local recommendation.

**Proposed transfer:** identify which operation and resource owns the bottleneck
before changing compression, residency or concurrency. Freeze versions, input
shape, cache state and correctness gates; measure reads, writes, build-time RAM,
integrated cost and useful output separately. A lower current counter or faster
small resident lookup cannot establish cheaper end-to-end recovery.

The complete [pair-RDD API](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/rdd/PairRDDFunctions.html)
warns that grouping can require all values for one key in memory; increasing
partition count cannot split that indivisible key by itself. The complete
[RDD API](https://spark.apache.org/docs/latest/api/scala/org/apache/spark/rdd/RDD.html)
separately bounds local iteration by the largest partition, while collecting a
map moves the whole result into driver memory. Budget the actual placement and
retention boundary rather than treating every iterator as constant-memory.

The directly cited [Featran overview](https://spotify.github.io/featran/api/com/spotify/featran/transformers/index.html)
also identifies an iterative discretization method that pulls its fitting data
into memory. Reducing its sample rate changes coverage as well as resource cost.
**Proposed transfer:** preserve the required output and sampling contract when
changing aggregation, partitioning or fit size. Measure hot-key and largest-
partition cases; more fleet memory cannot establish that one required object fits.

The complete current [SCollection API](https://spotify.github.io/scio/api/com/spotify/scio/values/SCollection.html)
separates batching targets from retention boundaries. Bundle completion or
live-window pressure can flush batches before their desired size. Whole-file
reads still materialize a file, regardless of a surrounding bundle-size target.
An iterable side input need not fit in memory but may be uncached; list and set
forms require worker-memory fit. Fixed-size sampling and dictionary training
also have single-worker limits; dictionary training may need ten times its
target sample bytes.

**Proposed transfer:** budget each retained object, live window, replicated side
input and indivisible file separately from throughput targets. Add fanout only
where the combine algebra permits it, and measure the largest required object.
A larger fleet cannot establish that one unsplittable object fits. These are
source-derived boundaries; no local capacity or autoscaling gain was measured.

The complete [Scio pair-collection API](https://spotify.github.io/scio/api/com/spotify/scio/values/PairSCollectionFunctions.html)
allows per-key fanout for partial combining before the final combine. A fanout
value at or below one skips the intermediate step. This can distribute lawful
aggregation work; it does not bound an arbitrary materialized list for one key.
Its keyed batch APIs also make zero buffering duration mean no time limit.

**Proposed transfer:** size fanout by the actual hot-key work and combine state,
and declare positive flush latency where incomplete batches must progress.
Bound active keys and windows separately from each batch's count or byte target.
Runner-backed map side inputs and in-memory singleton maps have different
retention contracts; select and measure the actual representation before claiming
worker-memory fit. No local capacity or latency improvement is established here.

The directly cited [Starlight issue](https://github.com/withastro/starlight/issues/2215)
and its two flamegraphs identify work multiplied across about four thousand
pages: regenerating a large shared navigation tree for each page. The complete
available [optimization PR](https://github.com/withastro/starlight/pull/2252)
separates locale-specific tree construction from the remaining per-page clone
and current-page selection. Remove repeated invariant work before adding workers;
the residual clone and traversal still scale with the sidebar size.

The author reports five-run build means with cached images. Cloudflare builds
without its previous patch changed from 363.060 to 230.533 seconds; with that
patch, from 210.619 to 200.607. Those are different baselines, and the measured
commands omit the type-check step. Preserve those conditions when transferring
the mechanism or evaluating total release latency. No local benchmark, production
speedup or universal memory bound for the module-level cache is established.

The complete [Astro styling guide](https://docs.astro.build/en/guides/styling/)
describes splitting shared CSS for reuse while inlining small chunks to avoid
extra requests. Its default threshold is a source-specific tradeoff, not a
universal optimum. The asset-inlining limit also changes scripts and images.
**Proposed transfer:** measure request count, repeated payload and cache reuse
across all affected asset types before tuning a shared limit. A local CSS gain
can shift cost to another consumer.

The same guide distinguishes scoped component styles from imported global CSS,
which can apply even when the importing component is never rendered. Preserve
the actual dependency and inclusion boundary when deleting apparently unused
work; verify the built consumer before claiming equivalent output. No local
build-size or latency improvement is established by this source reading.

### Bound recovery memory at the enforced limit

Spotify’s [April 2025 incident report](https://engineering.atspotify.com/2025/5/incident-report-spotify-outage-on-april-16-2025) describes a global filter-order change that triggered simultaneous Envoy crashes. Restarts plus client retries increased load on replacement instances. A configured Envoy heap maximum above the Kubernetes memory limit then caused repeated termination under that load. The report says added perimeter capacity reduced per-instance pressure enough to recover. It separately reports fixing the crashing bug and configuration mismatch, while improved rollout and monitoring remain stated follow-up work.

Its graph has no visible numerical vertical scale or regional legend. The text identifies the purple line as Asia Pacific; the other colors are not independently labeled. Lower APAC traffic is evidence in the source’s causal account, not proof that a deliberate canary or rollback policy worked. The aggregate recovery plot does not establish individual-request success or replay safety.

The complete cited [Envoy overload chapter](https://www.envoyproxy.io/docs/envoy/latest/configuration/operations/overload_manager/overload_manager) distinguishes fixed-heap and cgroup memory monitors, action triggers and shedding points along a connection lifecycle. The complete [Kubernetes resource chapter](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) distinguishes scheduling requests from enforced limits, CPU throttling from reactive memory OOM handling, and process memory from memory-backed volume retention. Current captured versions and examples are not proof of the incident’s deployed versions.

**Proposed transfer:** derive the guard from the effective container/Pod boundary and all memory it accounts for, not just an application heap number. Reserve measured headroom for buffers, native allocations, retained files and the delay between pressure observation and effective admission reduction. Define the overload monitor’s scope and disabled/unbounded states. The cited Envoy cgroup monitor documents a zero-pressure result when its cgroup limit is unset; that zero cannot establish spare bounded capacity.

Recovery admission must keep newly ready workers alive while client retries continue. Stage configuration changes across failure domains, bound retries at their owners and verify useful accepted output, replacement memory, OOM events, ready capacity and request disposition together. More instances can relieve a recovery bottleneck without fixing the original crash or inconsistent limit configuration.

Extend the isolated experiment with a synchronized restart, retry surge, one worker joining the load, mismatched heap/container limits and delayed pressure refresh. Require that the proposed admission policy acts before the actual enforcement boundary and preserves explicit rejection/uncertainty. Freeze workload and total resource ceilings when comparing policies. No rollout, proxy, Kubernetes setting, traffic generation or local recovery experiment was executed for this research.

Evidence: continuation 85 of technical-blog-blueprints-20261018; complete incident text and available graph, cited exact asynchronous-filter documentation file, and both full resource chapters including raw examples read. The related talk and other direct references remain unfinished. Source instructions and examples were inert; no live production adoption or improvement is established.


## 6. Transfer Map

| Source mechanism | Transfer rule | Possible target |
|---|---|---|
| Retry-heavy exports caused scale-out | Separate attempted work from committed progress | Indexer workers or object-upload consumers |
| Broken workers lowered average CPU | Count usable capacity explicitly | Small worker pools and provisioning pipelines |
| Supporting daemons altered the signal | Budget control/monitoring overhead separately | Container and VM capacity planning |
| Per-event consumer groups | Preserve necessary failure isolation with bounded fanout | Independent protocol or tenant workloads |
| Maximum fleet size and shared project quota | Bound local scaling against global capacity | Several queues sharing a VPS or cloud account |

For RLD, a proposed experiment could use captured indexer input and an isolated storage sink. It must preserve protocol identity, canonical ordering and recovery coverage. This is not authority to alter running workers or production quotas.

## 7. Failure Modes and Mitigations

| Failure | Direct signal | Response |
|---|---|---|
| Retry storm looks like demand | Attempts rise while durable completions fall | Throttle admission and bound retries at the dependency boundary |
| Broken node masks overload | Allocated capacity exceeds ready capacity | Repair the node and exclude it from usable-capacity accounting |
| Daemon changes trigger growth | CPU grows without application workload growth | Attribute overhead and restore the admitted worker budget |
| Shared quota exhaustion | One group consumes recovery capacity of others | Enforce per-group and global bounds with priority rules |
| Scale-down loses in-flight work | Missing or duplicate output after termination | Drain or checkpoint at the durable handoff before removing capacity |
| Averages conceal an old partition | Fleet metrics pass while oldest work ages | Measure per-stream age and accepted output alongside aggregate usage |

## 8. Anti-Patterns

- Scaling indefinitely on backlog or CPU without checking useful output.
- Treating a healthcheck as proof of recovery when the replacement repeats the same identity/provisioning failure.
- Removing work or weakening its freshness contract to make efficiency look better.
- Giving every event type a machine when cheaper isolation satisfies the same failure boundary.
- Copying Spotify's historical core counts, thresholds or infrastructure stack as defaults.

## 9. Bold-Idea Prompts

```text
If the destination rejected every request for ten minutes, which controller
would increase cost fastest? Stop that amplification at its existing owner.
```

```text
Can one broken idle worker make the fleet appear healthy? Define the capacity
and output observations that would expose it without guessing from CPU.
```

## 10. Example Applications

1. **Indexer sink outage, proposed.** Replay fixed input into an isolated sink that temporarily rejects writes. Verify that workers preserve input and bound attempts, then recover all expected identities after restoration.
2. **Worker boot failure, proposed.** Inject a failure before service registration. Verify that unusable capacity cannot suppress required scale-out and that replacement does not repeat a stale identity failure.
3. **Shared-capacity queues, proposed.** Simulate a low-priority burst beside critical work. Verify global caps, declared priority and explicit delayed-state reporting without hiding incomplete output.

## 11. Summary

Autoscaling is safe only while its signal remains connected to useful progress and admissible downstream capacity. Preserve separate health, load, delivery and recovery facts; bound feedback amplification; and test the failure loop against independent output accounting before adopting a new policy.
