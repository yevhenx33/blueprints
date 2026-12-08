# Information Topology

> A blueprint for designing organizational architectures where information flows without filtering, decisions happen at the point of highest context, and structural hierarchy is replaced by broadcast topology — mirroring the GPU's shared-memory architecture where thousands of threads access the same data simultaneously.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like Jensen Huang, who runs a $3T company with 60 direct reports, no 1:1 meetings, and a "Top 5 Things" email system that routes unfiltered information from every employee to leadership — because organizational bottlenecks are memory bandwidth problems in disguise.

Trigger phrases:

- `information should travel at the speed of light, not at the speed of management`
- `every layer of hierarchy is a cache that can go stale`
- `60 direct reports, not 6 — flatten the information path`
- `broadcast, don't route — everyone gets the same data at the same time`
- `the org chart is a network topology — design it like one`

Recommended prompt seed:

```text
Use the information topology blueprint as a thinking lens. Map the path information takes from where it is generated (front lines, production systems, customer interactions) to where decisions are made (leadership, architecture reviews, incident response). How many hops does it take? At each hop, is information filtered, delayed, or distorted? What would it look like to reduce the hop count to 1?
```

---

## 2. Problem Shape

Organizations are information-processing systems. Their architecture determines how fast and accurately information flows from its source to its point of use:

1. **Hierarchical filtering destroys signal** — In a traditional hierarchy, information travels from individual contributor → team lead → director → VP → C-suite. At each layer, the manager summarizes, prioritizes, and filters. Each layer adds latency (days) and loses fidelity (nuance, context, weak signals). By the time a critical finding reaches the decision-maker, it has been delayed by weeks and compressed into a one-line bullet point. This is the organizational equivalent of the memory wall: the "compute" (decision-making) is fast, but the "data movement" (information flow through hierarchy) is the bottleneck.

2. **Information asymmetry creates misaligned decisions** — When different leaders receive different subsets of information (filtered by their respective reporting chains), they make locally rational but globally suboptimal decisions. Team A doesn't know what Team B knows. VP of Engineering and VP of Product have different data about the same customer problem. The coordination overhead to reconcile these asymmetries — meetings, syncs, status updates — is organizational bandwidth wasted on information alignment rather than decision-making.

3. **The hierarchy is designed for control, not for information** — Organizational hierarchies evolved to enable command-and-control: clear authority chains, span-of-control limits (5–7 direct reports), and information gatekeeping. This design optimizes for accountability and control. It does not optimize for information flow. In a world where the speed and quality of decisions determines competitive advantage, the control-optimized hierarchy is an anti-pattern for information flow.

---

## 3. Source Domain

- **Industry/domain:** NVIDIA organizational architecture (Jensen Huang's management system), with conceptual parallels to GPU shared-memory architecture, publish-subscribe messaging systems, and military "OODA loop" information doctrine.
- **Typical environment:** A technology company where the speed of strategic adaptation determines competitive survival. NVIDIA must detect market shifts (AI demand surge, new workload types, competitive threats), propagate that information to decision-makers, and act — faster than competitors who process the same information through more layers of hierarchy.
- **Stakes:** NVIDIA operates in a market where being 6 months late to a workload shift (training → inference, dense → sparse, transformer → mixture-of-experts) could cost tens of billions in revenue. The information topology must enable sub-week strategic response, not sub-quarter.

---

## 4. Core Principles

1. **Broadcast, Don't Route** — In a GPU, all threads in a warp execute the same instruction and can access the same shared memory simultaneously. There is no routing overhead — data is broadcast. Jensen's organizational equivalent: group meetings instead of 1:1 meetings. When a problem is discussed in a group, everyone hears the same information at the same time. There is no need for subsequent "sync" meetings to align different people's understanding. The information is broadcast, not routed through individual channels.

2. **Flatten the Hop Count** — Every layer of management between the information source and the decision-maker is a network hop that adds latency and reduces fidelity. Jensen's 60 direct reports eliminate at least one layer of management that would exist in a traditional structure. The T5T ("Top 5 Things") email system provides another channel: employees at any level can surface information directly to leadership without routing through their management chain. Target: 1–2 hops from source to decision-maker, not 4–6.

3. **No Privileged Information** — In a traditional hierarchy, each manager has "privileged" information that their team doesn't have (from their skip-level meetings, executive reviews, strategy sessions). This creates information asymmetry that leads to misaligned decisions. Jensen's principle: all leaders hear the same information at the same time in group settings. There is no privileged channel. This mirrors the GPU's uniform memory access model — every thread has the same view of shared memory.

4. **Eliminate the Middle-Management Cache** — A middle manager is an information cache: they store a compressed representation of their team's state and serve it to upper management on request. Like any cache, they can be stale (reporting last week's status), corrupted (adding their own interpretation), or cold (not having the answer when asked). Eliminating this cache layer and giving leadership direct access to the raw data (T5T emails, group discussions, direct observation) is equivalent to bypassing the L2 cache and reading directly from the source.

5. **Weak Signals Require High Bandwidth** — The most important strategic information is often a weak signal: a customer complaint, an engineer's observation, a performance anomaly. In a filtered hierarchy, weak signals are the first to be dropped — they don't seem important enough to include in the manager's summary. In a broadcast topology, weak signals reach leadership unfiltered. The T5T email system is explicitly designed for this: employees report what they observe, not what they think leadership wants to hear.

6. **The Organization Mirrors the Architecture** — Conway's Law states that systems mirror the communication structure of the organizations that build them. Jensen's insight is the inverse: the organization should mirror the architecture of the systems it builds. NVIDIA builds massively parallel systems with shared memory and broadcast communication. NVIDIA's organization is flat (massive parallelism), uses group meetings (broadcast), and T5T emails (shared memory). The organizational architecture and the product architecture are isomorphic.

---

## 5. Operating Model

```
┌────────────────────────────────────────────────────────────────────────┐
│         INFORMATION TOPOLOGY: HIERARCHY vs BROADCAST                   │
│                                                                         │
│  TRADITIONAL (Hierarchical / Routed)                                   │
│                                                                         │
│           CEO                                                          │
│          / | \        ← 4 hops, each filters and delays               │
│        VP  VP  VP                                                      │
│       /|   |   |\                                                      │
│      D  D  D  D  D                                                    │
│     /|  |  |  |  |\                                                    │
│    IC IC IC IC IC IC  ← Information originates here                   │
│                                                                         │
│  Latency: days–weeks                                                   │
│  Fidelity: low (filtered at each hop)                                  │
│  Weak signals: lost                                                    │
│                                                                         │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│                                                                         │
│  NVIDIA (Broadcast / Shared Memory)                                    │
│                                                                         │
│                    Jensen                                               │
│           ┌──┬──┬──┬──┼──┬──┬──┬──┐                                   │
│           ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼  ← 60 direct reports            │
│           L  L  L  L  L  L  L  L  L                                   │
│                   ▲ ▲ ▲ ▲ ▲                                            │
│                   T5T emails                                            │
│           IC IC IC IC IC IC IC IC IC  ← Unfiltered signal              │
│                                                                         │
│  + Group meetings (broadcast: everyone hears the same thing)          │
│  + No 1:1s (no privileged information channels)                       │
│  + T5T emails (weak signal detection, bypass hierarchy)               │
│                                                                         │
│  Latency: hours–days                                                   │
│  Fidelity: high (unfiltered)                                           │
│  Weak signals: preserved                                               │
└────────────────────────────────────────────────────────────────────────┘
```

### Metrics

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Information hop count | Layers between information origin and decision-maker | Lower = faster, higher fidelity. Target: 1–2 hops. |
| Decision latency | Time from new information to organizational response | Hours (broadcast topology) vs. weeks (hierarchical). |
| Information asymmetry index | Degree to which different decision-makers have different views of the same situation | Zero in broadcast topology. High in hierarchical. |
| Weak signal detection rate | Fraction of important but non-obvious signals that reach decision-makers | High in broadcast. Low in filtered hierarchy. |

---

### Technical transfer boundary: fewer dependency hops can cost more total work

The fully reviewed [Attention Is All You Need paper](https://arxiv.org/abs/1706.03762v7)
provides a concrete distinction between dependency depth and total work. A dense
self-attention layer connects positions through representations from the previous
layer, reducing sequential operations across positions. Its Table 1 also gives
O(n²d) work, compared with O(nd²) for a recurrent layer. The stated computational
comparison favors attention when sequence length n is smaller than representation
width d. Constant dependency depth does not mean constant work, memory, traffic
or end-to-end latency. Restricted connectivity changes the path-length tradeoff;
it is future work in this captured paper, not a demonstrated universal solution.

The distinction survives transfer beyond machine learning: removing a necessary
ordering edge changes the result, while replacing a chain with all-to-all access
can multiply work. First map which consumers need which facts, at which version,
and which dependencies are truly sequential. Make independent work concurrent
only within explicit fanout, bytes, memory, queue and cancellation bounds. Keep
the result owner and authority boundary intact. A shorter reporting path does
not make every recipient authorized, give everyone the same current state, or
ensure that a decision or external effect actually completed.

The paper also separates parallel training from autoregressive generation.
Known target positions can be processed together using shifted inputs and a
causal mask; generation still depends on previously produced outputs. Do not
use the training result to justify removing an application's actual causal
ordering. Likewise, a model's attention mask is not evidence that an unrelated
system enforces access permissions. The allowed information edges belong in
that system's existing contract and verifier.

A proposed check freezes the required result, input versions, access scope and
failure behavior. Compare the original path with the proposed topology on the
same workload, including a long dependency chain, many independent consumers,
a large fanout, one slow or failed consumer, and a consumer that lacks access.
Measure total work, transferred bytes, peak retained state and completion at
the required consumer, alongside critical-path latency. Hold the change if a
gain requires losing required information, weakening ordering, exceeding the
budget or admitting an unauthorized recipient. Preserve the original scoped
path until the changed topology passes its declared parity and recovery checks.

This source is arXiv v7, dated 2 August 2023, of the 2017 paper. All fifteen pages,
five figures, four tables, equations, visual appendix and bibliography were read;
its training and performance results were not reproduced. Its selected attention
plots do not prove general interpretability. The source's EN-FR result is 41.8
in its abstract/table and 41.0 in section 6.1; that discrepancy remains unresolved.
This evidence does not verify the organizational biographies, GPU analogies,
numerical targets or zero-asymmetry claims elsewhere in this blueprint. No
organization redesign, access change or RLD production transfer occurred here.

### Regularize physical batches while preserving logical boundaries

**Source evidence:** [Swin Transformer](https://arxiv.org/abs/2103.14030v2),
retained 17 August 2021 version, limits attention to fixed-size windows and
shifts the partition in successive layers to connect neighboring windows.
This changes the computation graph relative to global attention; useful task
accuracy is measured rather than established by exact equivalence. Its linear
cost in token count assumes fixed window size and feature width, and its stated
operation formulas omit softmax. It is not a bound on arbitrary growing shapes
or complete service latency.

A separate optimization preserves the intended shifted-window computation:
cyclically rearrange the feature map into regular batches, mask interactions
between nonadjacent pieces packed into the same batch, then reverse the shift.
Physical adjacency after packing must not create a logical dependency. This
avoids padding every partial boundary window to a full window. Table 5 reports
larger improvements in individual attention stages than in whole-model speed;
both the kernel implementation and complete task boundary matter.

**Proposed transfer:** keep logical membership and valid dependency edges
explicit when repacking irregular work for regular execution. Verify boundary
items, partial batches, small inputs and reversal of the mapping against an
independently specified result. Include rearrangement, masking, padding,
temporary storage and consumer work in the measurement. An exact repacking
needs parity; deleting dependencies needs a separately admitted quality contract.
Retain the original implementation until the relevant checks and recovery pass.

All 14 pages, four figures, ten tables, equations, appendix and bibliography
were read. Historical V100 results were not reproduced. The headline detection
system additionally uses pre-training, stronger augmentation, a longer schedule,
multi-scale testing and an extra global attention layer; it does not isolate
the window mechanism's gain or prove every complete system stays purely local.

The fully reviewed [ViViT paper](https://arxiv.org/abs/2103.15691v2), retained
1 November 2021 version, separates another choice: summarize each time slice
before combining slices, combine spatial and temporal interactions successively,
or assign different heads to each axis. These constructions have different
information bottlenecks and measured accuracy; they are not interchangeable
factorizations of one exact output. Its faster factorized encoder has more
parameters than the unfactorized model and trades accuracy differently across
the two studied datasets. Parameter count alone does not determine actual work.

For a proposed transfer, identify what information survives each intermediate
summary and which cross-axis interactions the consumer still needs. Include
every repeated slice in the cost: a spatial pass executed for each frame still
incurs that multiplicity. Measure the full set of views or windows required for
one completed result, including rearrangement and aggregation. Seeing the
temporal span with sampled frames does not establish that every event was seen.
The paper's observed nearly linear frame-cost regime is limited by its dominant
spatial work; it does not remove the temporal attention term at arbitrary scale.
All 14 pages, nine figures, seven tables and appendix were read. No video model,
source code, training run or benchmark was executed for this transfer.

The fully reviewed expanded [TokenLearner paper](https://arxiv.org/abs/2106.11297v4),
retained 3 April 2022 version, replaces many spatial tokens with a few learned,
input-dependent weighted aggregates. Placement matters: compressing before useful
context forms can reduce accuracy. Its tables include regressions despite broad
“no loss” prose; extra layers, a different backbone or additional views describe
different quality/cost choices. This is empirical information compression, not
an exact repacking of all original facts.

TokenFuser illustrates a second boundary: remapping small tokens to the original
spatial shape is not an inverse that proves lost information was recovered. Its
learned reconstruction also uses the original dense residual. Include that
retained representation, mask generation, mapping and repeated reconstruction
in memory and work accounting. For videos, eight tokens per frame still produce
eight times the frame count overall; vector attention can materialize a pairwise
tensor with a channel dimension. Temporal growth and required views remain.

**Proposed transfer:** declare what the compressed representation must preserve
for the actual consumer, with an independently specified quality or parity check.
Keep authoritative detail available wherever the task still requires it. Check
small or rare signals and inputs whose important content changes; selected
attention visualizations do not establish complete event coverage. Charge both
the compression and every downstream reconstruction, slice and view. Measure
the complete pipeline: the paper reports roughly halved FLOPs but throughput
from 1,400 to 2,000 images per second, with data loading among the bottlenecks.
Its per-module costs are not complete-model costs. All 16 pages, eleven figures,
fourteen tables, appendices and bibliography were read. No source model, code,
private data, training or benchmark was executed for this proposed transfer.

The fully reviewed [N-HiTS paper](https://arxiv.org/abs/2201.12886v6), retained
29 November 2022 version, adds a coarse-to-fine construction. Each block pools
its input at a chosen rate, predicts a small set of interpolation coefficients,
subtracts its backcast from the next block's input and adds its forecast to the
total. Earlier blocks model coarse structure; later blocks can model residual
detail. This can reduce head size and impose a useful empirical bias, but it is
not an exact factorization or a unique decomposition into real physical causes.

**Proposed transfer:** allocate different resolution and work to components only
after specifying which fine details the consumer still requires. Keep residuals
and their source identity until those checks pass. Pooling preserves neither
within-window order nor every event, and max pooling is not an exact spectral
low-pass filter. A later unpooled residual path may retain the missing detail;
verify the complete path instead of assuming either complete loss or recovery.
Test narrow bursts, abrupt changes, rare cases and cross-component dependencies
alongside smooth averages. A plotted seasonal decomposition is not independent
proof that all relevant causes or extremes were preserved.

Include the complete horizon's reconstruction, every residual block, input
processing, all series and tuning attempts in the budget. A finite set of learned
coefficients does not make materializing an arbitrary number of outputs free.
The paper's approximation theorem is an existence result under smoothness and
basis assumptions, not proof that a fixed trained model meets a resource or
forecast-quality target. Its ablations also contain exceptions to broad pooling
and ordering claims; benefits depend on the architecture and task condition.

All 18 pages, eleven figures, twelve tables, appendices and bibliography were
read. Printed metric pairs and duplicate-table entries conflict; several violate
the same-error MAE-squared versus MSE inequality. These remain unresolved, so
their aggregate gain claims are not independently verified. Historical training
speed and cloud costs also change when tuning is included. No source model,
repository, data, training or benchmark was executed for this proposed transfer.

### Share history across candidates without sharing candidate influence

**Source evidence:** [Actions Speak Louder than Words](https://arxiv.org/abs/2402.17152v3),
retained 6 May 2024 version, describes M-FALCON: append a microbatch of ranking
candidates to one user history, prevent distinct candidates from attending to
each other, and reuse history keys and values across microbatches. Each candidate
must see the same prefix and logical position/time biases as when scored alone.
Physical packing must preserve the whole dependency contract; an isolation mask
alone cannot establish equivalence if a candidate's position changes its result.

**Proposed transfer:** at the owner of repeated evaluations over one snapshot,
identify the computation independent of each candidate and share only that part.
Bind reuse to the history version, order and cutoff; model and embedding version;
position/bias/mask configuration; and access scope. Keep candidate tails out of
the reusable prefix. Invalidate when any determining input changes. A cache
entry is derived state, and a cold calculation remains the reference result.

Freeze a bounded case set and compare every candidate scored alone with the
batched result under a declared numerical tolerance. Reorder, duplicate and add
unrelated candidates; vary microbatch size and test a final partial batch. These
changes must preserve each mapped result. Change history, timestamps or model
version and compare cached execution with a fresh calculation. Exercise a miss,
eviction and interrupted rebuild. Hold the transfer on cross-candidate influence,
stale reuse, missing outputs, scope leakage or failed recovery; retain the original
evaluation path until parity and the complete resource budget pass.

Charge initial history encoding, every microbatch, retained per-layer cache,
lookup/transfer, invalidation and consumer work. An approximately quadratic
history-sized block still repeats over the candidate set. The paper's QPS counts
candidates scored, so its throughput gain does not establish completed-request
latency. Exact ragged packing is separate from its Stochastic Length technique,
which drops history during training and needs a separately admitted quality bound;
lower expected work does not remove rare full-length peak work. One improved
engagement metric cannot waive a required consumption or correctness condition.

All 26 pages, 13 figures, 16 tables, Algorithm 1, appendices and bibliography
were read. Private production and historical H100 results remain source reports;
no source model, code, training, benchmark or RLD runtime was executed. An invented
position-sensitive scalar example checked the mask-only limitation; it does not
establish a defect in M-FALCON. This is a proposed transfer, with no production
adoption or replacement of the existing RLD computation owner.

### Keep high-volume observations local without hiding replay and update costs

**Source evidence:** [Collective Robot Reinforcement Learning with Distributed
Asynchronous Guided Policy Search](https://arxiv.org/pdf/1610.00673), retained
v1 dated 3 October 2016, sections IV–V and figures 3–5. Each robot's machine
keeps its trajectory replay buffer and a global-policy worker locally; workers
send parameter updates to a central parameter server instead of transmitting
raw camera images and trajectories between machines. Local rollout and local
policy optimization remain sequential. The shared policy still couples workers.
The simulated asynchronous variants reach the target cost sooner with more
workers while using more samples. Lower elapsed time does not establish lower
total compute, energy or network cost. The paper does not specify general bounds
on replay retention, policy age or importance-weight variance.

**Proposed transfer:** place repeated processing near the large observations
when the smaller update preserves the consumer's required meaning. Measure the
actual update rate and size, not just its size relative to one observation.
Bound retained replay, aggregate producer work, shared-owner admission and the
oldest usable version. Define which version a result describes and how a late,
duplicated or incompatible update is handled. A sampled or learned update cannot
replace exact records when the consumer requires exact reconstruction.

Compare locality and synchronization choices at the same required outcome,
quality threshold and workload. Report elapsed time, total observations, total
worker time, bytes moved and peak retained state separately. Include a slow or
lost worker, stale replay, shared-owner saturation and recovery after a worker
restart. These are transfer checks; this paper did not test those failures or
our systems. Its heterogeneous public/private policy split is future work,
not evidence that arbitrary workers can safely share one policy or authority.

### Verify equivalent aggregation and measure its actual implementation

**Source evidence:** [Aggregated Residual Transformations for Deep Neural
Networks](https://arxiv.org/pdf/1611.05431), retained v2 dated 11 April 2017,
figures 1–4 and sections 3–5. ResNeXt repeats one branch topology with different
learned parameters and aggregates the branch outputs. Its summed branches,
early concatenation followed by projection, and grouped convolution can express
the same block when tensor layout, normalization and activation placement are
preserved. The paper explicitly limits this reformulation; arbitrary
heterogeneous branches need not admit it. Joint training also differs from
combining independently trained models.

The comparison keeps arithmetic and parameter counts approximately matched by
reducing each branch's width as branch count grows. Extra branches are not free.
Despite similar arithmetic counts, the reported implementation takes 0.95 rather
than 0.70 seconds per training batch on eight M40 GPUs. Faster specialized code
and lower CPU overhead are expectations, not measurements in this source.

**Proposed transfer:** before combining repeated paths, identify the exact
algebra, ordering and state that make the rewrite valid. Compare against an
independently specified output oracle, including boundary shapes and numerical
tolerances. Verify semantic parity before claiming a cost improvement. Measure
wall time, allocations, memory traffic and synchronization in the actual
implementation; an unchanged arithmetic count cannot prove unchanged latency.
This is evidence for checking a topology rewrite, not permission to reorder
side effects, merge ownership boundaries or launch more workers. No source
benchmark or production improvement was reproduced here.

### Preserve a declared property through the actual composition

**Source evidence:** Gottlieb, Shu and Tadmor's [Strong Stability-Preserving
High-Order Time Discretization Methods](https://doi.org/10.1137/S003614450036757X),
SIAM Review 43(1), 2001, sections 2–5. A higher-order time step can preserve a
norm bound when its stages are convex combinations of forward Euler steps that
already satisfy that bound. Nonnegative weights must sum to one, every effective
substep must stay within its permitted size, and the bound must hold in the same
norm. The resulting step limit depends on the smallest applicable coefficient
ratio. Stability of one component or linearized example is insufficient.

This result separates properties that are easy to conflate. A construction can
preserve the norm for a nonlinear operator while losing the high-order accuracy
proved for a linear operator. The paper also replaces negative-coefficient
terms with a separately suitable spatial discretization; it does not simply
reverse the original operation. Its implicit impossibility results concern
the stated unconditional convex-composition families, not every implicit method.

**Proposed transfer:** when a topology rewrite claims to preserve a property,
name that property, its domain and the composition rule that actually preserves
it. Check intermediate states and local limits as well as the final output.
Keep accuracy, bounded growth, nonincrease and cost as separate acceptance
criteria. If a required assumption fails, retain the original path until another
justification passes the independent consumer oracle. Convex mathematical
composition does not establish permissions, durable publication or the safety
of arbitrary side effects; those require their own contracts and evidence.

All 24 pages, equations, two figures, two tables and bibliography were reviewed.
Printed sign and intermediate-stage inconsistencies in section 3.2 remain
recorded in the source review; its time-dependent growth estimate is not used
as verified support here. No solver, source code or production system was run.

### Shorten the access path while preserving the relationships a task needs

**Source evidence:** [Access Overlays: Improving Non-Visual Access to Large
Touch Screens for Blind Users](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/10/access_overlays.pdf),
UIST 2011, compares three navigation techniques with an adapted VoiceOver
technique on a large tabletop. Edge proxies provide a compact scan path while
retaining a target's identity and spatial position. Nearest-target browsing
helps locate individual targets but is slow for counting the whole set. The
study measures completion time, correctness, spatial tasks and preferences
separately. No technique wins in every task or environment.

**Proposed transfer:** provide a compact access path over the existing facts
without discarding relationships required by the consumer. A list may support
enumeration while a map supports location and relative position; neither alone
proves the other task works. Bind each proxy to the original target and version,
keep mode changes deliberate and distinguish exploring from activating. Include
missed targets, overlapping targets, complete enumeration and returning to a
known target in the consumer checks.

The paper assumes stationary targets and does not notify users when they move.
Its study uses five targets with overlay-occupied cells excluded. A proposed
live view therefore needs separate checks for moving, removed or obscured
targets and for larger populations; stale guidance cannot establish that the
original target is still present. Keep source relationships available when
changing navigation. These are transfer checks, not an accessibility rollout,
current-product comparison or measured production improvement.

### Decouple different clocks at the measured bottleneck

**Source evidence:** [Deep Reinforcement Learning for Robotic Manipulation with
Asynchronous Off-Policy Updates](https://arxiv.org/pdf/1610.00633), retained
23 November 2016 version, separates robot control from a central training thread.
Collectors send transitions to shared replay and install policy weights at the
start of an episode. Unlike the collective-learning paper above, replay is
centralized. Adding collectors helps when experience is scarce relative to
training, but gains eventually saturate. The source reports different effects
across tasks; it does not establish unlimited scaling or lower total work.

**Proposed transfer:** identify the constrained rate before selecting local or
central processing. Keep time-critical consumption independent of slower updates
where the contract permits it, with an explicit version-install boundary. Bound
producer rate, retained history, queue size and acceptable age; define behavior
for an empty buffer, delayed update and lost producer. Those bounds and failure
checks are transfer requirements, not guarantees supplied by this experiment.

Compare elapsed time and total worker effort at the same outcome threshold.
The paper relaxes real reaching success from five to ten centimetres and keeps
the real door position fixed; those results cannot establish the original
simulation threshold or general door handling. Twenty consecutive door-opening
successes remain a finite test. Include reset and evaluation delays when
converting update counts to time. Off-policy learning may reuse older data;
that does not authorize stale exact records at another consumer boundary.

### Keep an observed dependency graph tied to its coverage and baseline

Stripe's [selective test execution account](https://stripe.dev/blog/selective-test-execution-at-stripe-fast-ci-for-a-50m-line-ruby-monorepo)
and all five figures were reviewed. Its interceptor records opened files by
test scope, including inherited root scope. An inverted bitmap then finds tests
associated with changed files, including generated files detected by hashes.
This records observed access; it does not prove that an unobserved dependency
cannot appear under different inputs, environment or control flow. The source
explicitly runs discovery/globbing tests unconditionally and reruns prior failures.

**Proposed transfer:** preserve the workload, instrumentation coverage, complete
file inventory and baseline identity with the graph. Missing or interrupted
tracing is unavailable evidence, not an empty dependency set. A partial run must
not replace unobserved scopes with zero edges; define their invalidation and
conservative rerun rule. Check new files, removed files, generated inputs,
directory discovery, changed configuration and subprocess attribution against
an independently required test set before allowing them to skip work.

The source orders revisions so ancestry implies an increasing identifier. That
implication alone does not establish that every smaller identifier is an ancestor;
branch admission needs its own rule. Its final diagram separates completed-build
metadata from the stored selection index. Bind both to the same retrievable,
validated baseline before publishing readiness, including any incremental merge.
The article does not establish those implementation details for every branch.
Reproducing a test selection also differs from reproducing test results.

The reported mean 5% selection, median 0.5% and reduced compute are efficiency
observations, not an independent bound on missed required tests. The weekly
chart shows aggregate selection percentages, not failure-detection coverage.
No interceptor, CI suite, benchmark or production change was executed here;
the linked implementation primers remain separate reading obligations.

### Keep sampling guidance distinct from the result it estimates

NVIDIA's [ReSTIR overview](https://developer.nvidia.com/blog/rendering-millions-of-dynamics-lights-in-realtime/)
describes reusing neighboring spatial/temporal information to filter sampling
probabilities, rather than filtering completed pixel colors. Its stated scope is
dynamic direct lighting and shadows, not global illumination. The up-to-65x
comparison lacks a fully reviewed paper, equal-quality denominator and local
replication here. A later AI-generated summary on the retained page is not
independent corroboration of the original 2020 account.

**Proposed transfer:** separate the state that chooses work from the state that
certifies its result. A reused proposal, sampling score or prior observation
must retain its age/domain and be checked against the required estimator or
consumer property. Better selection cannot alone establish complete coverage,
identical outputs or unbiased estimates. The body and captions were read;
paper, figures, scene assets and recording remain pending. No renderer,
sampling algorithm or production selection policy was changed or benchmarked.

### Preserve weights and coverage through every sampling stage

Cloudflare's [Traditional Chinese MNM account](https://blog.cloudflare.com/zh-tw/network-flow-monitoring-generally-available/)
describes sampling packets at routers, then sampling already weighted flow
records again inside the monitoring service. Long-tailed record weights produced
misleading peaks in its earlier estimates. The reported move to VarOpt addresses
that source problem; the short replacement narrative does not specify a complete
weighted estimator or prove that simple random sampling is inherently biased.

**Proposed transfer:** identify the measured population, coverage gaps, weight
meaning and inclusion rule at each stage. Preserve estimator inputs through
aggregation and expose uncertainty and missing exporters separately from zero
traffic. Validate the final estimate against the declared population rather than
only the reservoir's size or ingestion health. Detection, alert delivery and
permission to activate mitigation are separate consumer/action contracts. The
full selected text was read; VarOpt paper, router/spec docs, images and six other
editions remain pending. No estimator, packet exporter or mitigation was run.

### Separate stable service identity from its current maintainers

GitHub's [SERVICEOWNERS account](https://github.blog/engineering/architecture-optimization/how-we-organize-and-get-things-done-with-serviceowners/)
uses service-to-team mappings to generate CODEOWNERS, so a team reorganization
need not redefine a service or require two manually maintained authorities.
Its reported checks distinguish unassigned new files, stale patterns matching
nothing, duplicate definitions and ambiguous overlapping globs. A service can
span a monolith and several repositories without requiring separate processes.

**Proposed transfer:** keep a stable service identity and one authoritative
maintainer mapping; derive lookup and review-routing views from that owner.
Verify coverage against actual files and running dependencies, and verify on-call
reachability separately from catalog presence. Maintainership and routing metadata
do not grant deployment, access or operational authority. Source-reported reduced
incident time lacks a controlled quantitative comparison here. The retained body
was read; unlinked implementation, configs, figures and cited sources remain open.
No catalog, ownership file, chat operation or authorization policy changed.

### Price and placement can change the effective network topology

Cloudflare's [2023 German network-fee argument](https://blog.cloudflare.com/de-de/eu-network-usage-fees/)
distinguishes direct peering, transit and exchange paths, then illustrates local
caches avoiding repeated regional backhaul. The map reports TCP round-trip time,
not full application response time. The diagrams support a placement mechanism;
the forecast effects of proposed regulation remain the publisher's argument,
not a tested policy outcome or current law. Settlement-free peering describes
payments between parties, not zero equipment, operations or capacity cost.

**Proposed transfer:** map actual data paths, priced boundaries and shared failure
domains alongside the logical service graph. Compare end-to-end response,
congestion, cache fill/misses and total cost at the required consumer. Fewer
logical hops and geographic proximity do not guarantee those outcomes. A warm
cache illustration does not remove cold-fill or invalidation traffic. The full
German body, hero and four narrative figures were read; fine basemap text is
limited by source resolution. Reports, news, policies and alternate editions
remain open. No procurement, network change or consultation response occurred.

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| 60 direct reports (flat structure, no middle management filtering) | Reduce the layers between information source and decision-maker to minimize latency and signal loss | **Engineering org:** Replace team → manager → director → VP chain with a flatter structure where senior engineers report directly to the CTO on technical decisions. **Incident response:** During an incident, all responders are in one channel with the incident commander. No information routing through management. Direct access. |
| Group meetings instead of 1:1s (broadcast, not unicast) | When information is relevant to multiple people, broadcast it to all simultaneously instead of routing it individually | **All-hands with real content:** Replace status-update all-hands with problem-discussion sessions where all leaders hear the same problems at the same time. **Slack channels over DMs:** Default to public channels (broadcast). Use DMs (unicast) only for genuinely private matters. Information posted in a DM must be re-communicated to others; information in a channel is already broadcast. |
| T5T emails (unfiltered upward signal from any employee) | Create a direct channel for front-line observations to reach leadership without being filtered by intermediate management | **Skip-level listening systems:** Regular skip-level AMAs, anonymous feedback channels, or structured "what are you seeing?" surveys that bypass the management chain. **Production observability:** Unfiltered metrics dashboards accessible to leadership, not summarized weekly reports. The raw signal, not the manager's interpretation. **Customer feedback firehose:** Route raw customer feedback (support tickets, NPS comments) directly to product leadership, not summarized by a customer success manager. |
| GPU shared memory model (all threads access the same data, no routing) | Design information systems where all decision-makers have the same view of the same data, at the same time | **Single source of truth:** One dashboard, one metrics system, one data warehouse that all teams query. No team-specific "shadow" data sources. **Shared context documents:** Architecture decision records, incident reports, and strategy memos are visible to the entire engineering org, not locked in team-specific Confluence spaces. |
| Conway's Law inversion (org mirrors the system architecture) | If you want to build systems with shared-memory broadcast architecture, organize the team the same way | **Full-stack teams:** If the product has tightly coupled frontend, backend, and data layers (shared memory), the team should be cross-functional (organizational shared memory), not siloed by discipline. **Platform team as shared memory:** The platform team provides shared infrastructure that all product teams access uniformly — organizational equivalent of shared memory. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Information overload — broadcast topology floods decision-makers with noise | Leadership cannot process the volume of T5T emails; meetings run long because too many people present too many topics; signal-to-noise ratio drops | Apply structured filtering: T5T format constrains to 5 items. Group meetings have strict agendas. The structure imposes compression without the filtering loss of hierarchical routing. Jensen's system works because the T5T format forces conciseness. |
| Flat structure fails at scale — 60 direct reports works for Jensen but not for a typical executive | Decisions are delayed because the leader cannot attend to 60 streams; quality of attention drops | Flat information topology ≠ flat authority structure. The leader doesn't need to manage all 60 — they need to hear from all 60. The leader's role shifts from "managing people" to "processing signals and making resource allocation decisions." This requires a specific leadership skill set. |
| No 1:1s eliminates psychological safety channel | Employees who need to discuss sensitive issues (career concerns, interpersonal conflicts, ethical issues) have no private channel | Maintain limited private channels for genuinely private matters (HR issues, personnel concerns). The "no 1:1" principle applies to operational information flow, not to all communication. |
| Broadcast without action — everyone hears everything but nothing changes | Information reaches leadership but decisions are not made or communicated back; the broadcast is one-directional | Close the loop: every signal that reaches leadership must produce either a decision, a delegation, or an explicit "noted, no action." The information topology must support both upward signal and downward response. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The organization is too large for any individual to process the information volume.** At 100,000 employees, even structured broadcast overwhelms a single leader. At this scale, hierarchical filtering is necessary, but it should be designed with explicit attention to signal preservation (structured formats, automated summarization, exception-based reporting).
- **The information is genuinely sensitive and distribution must be restricted.** Classified information, personnel matters, and pre-announcement financial data require restricted distribution. Broadcast topology is for operational and strategic information, not for all information.
- **The culture cannot support transparency.** Broadcast topology requires psychological safety: people must be willing to share bad news, weak signals, and dissenting opinions publicly. In a culture that punishes the messenger, broadcast produces silence, not signal.

---

## 9. Bold-Idea Prompts

```text
Map the information topology of our organization. How many hops does a critical piece of information take from where it's generated (a developer, a customer-facing employee, a production alert) to where it's acted on? At each hop, what is lost?
```

```text
What is our version of T5T? How do front-line employees communicate observations directly to decision-makers without filtering through management layers? If no such channel exists, what weak signals are we missing?
```

```text
Where are we running "1:1 unicast" when we should be running "group broadcast"? Which meetings exist solely to re-communicate information that was already discussed in a different meeting with different people? What would it look like to have one broadcast meeting instead of five unicast meetings?
```

---

## 10. Example Applications

1. **Incident Response War Room** — During a production incident, all responders (SREs, backend engineers, database admins, product managers) join a single channel with the incident commander. Information is broadcast: everyone hears every update. There is no routing through management chains. The incident commander has direct access to the engineer at the keyboard. Decision latency is seconds, not hours. After the incident, the same broadcast model applies to the postmortem: the full timeline is visible to everyone, not filtered through a manager's summary.

2. **DeFi Protocol Governance Transparency** — A DeFi protocol applies information topology to governance: all research, all risk analysis, all parameter change proposals are published in a public forum visible to all token holders (broadcast, not unicast to large holders). The protocol's "T5T" equivalent: a weekly risk dashboard showing real-time exposure, utilization, and oracle health — unfiltered data, not a marketing summary. Weak signals (unusual liquidity patterns, oracle deviations) are surfaced automatically through alerting, not reported through a governance intermediary.

3. **Engineering Team Knowledge Sharing** — A software team replaces the traditional "manager summarizes team status in a weekly report" pattern with a broadcast model: all team members post a daily async standup in a public channel (visible to all teams, not just their manager). Architecture decisions are documented in publicly visible ADRs (Architectural Decision Records). Production metrics dashboards are accessible to everyone, not locked behind a team-specific Grafana. The information hop count from "engineer observes a problem" to "leadership knows about it" drops from 3 (engineer → manager → director → VP) to 1 (engineer's standup post is visible to all).

---

## 11. Summary

Information topology treats the organization as an information-processing system and designs its communication architecture for minimum latency, maximum fidelity, and zero information asymmetry — the same principles that drive GPU shared-memory design. Jensen Huang's NVIDIA operates with 60 direct reports (flat structure), no 1:1 meetings (broadcast instead of unicast), and T5T emails (unfiltered upward signal) because the speed and quality of strategic decisions is determined by how fast unfiltered information reaches decision-makers. The transferable insight: every layer of hierarchy is a cache that can go stale, every filtered summary is signal loss, and every private channel is information asymmetry. Design the information architecture for broadcast (everyone hears the same thing at the same time), minimize hop count (direct access from source to decision-maker), and create structured channels for weak signals (T5T emails, skip-level listening, raw production dashboards). The organization's information topology should mirror the system architecture it builds: if the system is parallel and shared-memory, the organization should be flat and broadcast.
