# The Memory Wall

> A blueprint for recognizing that the true bottleneck in most systems is not computation but data movement — and that architectural decisions must be driven by where data lives relative to where it is processed, not by how fast the processor runs.

---

## 1. Context Path Trigger

Use this blueprint when you want to make a model think like a GPU architect who knows that adding more FLOPS is useless if the data can't reach the compute units fast enough — and who designs the entire memory hierarchy, data layout, and algorithm structure around this reality.

Trigger phrases:

- `the bottleneck is not compute — it's data movement`
- `how many bytes per FLOP?`
- `are we compute-bound or memory-bound?`
- `the fastest computation is the one that doesn't move data`
- `optimize for the memory hierarchy, not the ALU`

Recommended prompt seed:

```text
Use the memory wall blueprint as a thinking lens. For our most critical operation, measure the ratio of computation to data movement. Is this operation compute-bound (the processor is the bottleneck) or memory-bound (data transfer is the bottleneck)? If memory-bound, no amount of faster processing will help — the improvement must come from reducing data movement, improving data locality, or restructuring the operation to increase arithmetic intensity.
```

---

## 2. Problem Shape

A persistent and widening gap between computation speed and data access speed determines the performance ceiling of most systems:

1. **The wall** — GPU compute has grown from ~10 TFLOPS (2016, P100) to ~5,000 TFLOPS (2024, B200 FP4) — a 500x increase. HBM bandwidth has grown from ~720 GB/s to ~8 TB/s — an 11x increase. Compute grew 45x faster than bandwidth. The result: for workloads with low arithmetic intensity (few operations per byte of data), the compute units sit idle, waiting for data. This is the "memory wall."

2. **The roofline** — The roofline model plots achievable performance against arithmetic intensity (FLOPs per byte of data accessed). Below a critical intensity, performance is limited by memory bandwidth (the "bandwidth roof"), not compute (the "compute roof"). Most LLM inference decode phases, attention mechanisms, and embedding lookups are memory-bound — their performance is determined by how fast data flows from HBM to the compute units, not by how many FLOPS the GPU can perform.

3. **Data movement dominates energy** — Moving a 64-bit float from HBM to a compute unit consumes ~200x more energy than the floating-point multiply-add operation itself. At data center scale, the energy cost of data movement dominates the energy cost of computation. Reducing data movement reduces both latency and power.

---

## 3. Source Domain

- **Industry/domain:** NVIDIA GPU architecture, HPC systems design, and the academic field of computer architecture (the "memory wall" was formally identified by Wulf and McKee in 1995).
- **Typical environment:** Any system where a fast processor operates on data stored in a slower memory. This is universal: CPU cache hierarchies, GPU HBM, distributed systems with network I/O, databases with disk I/O, and even organizational systems where decision-making (compute) is fast but gathering information (data movement) is slow.
- **Stakes:** NVIDIA's entire architecture is shaped by the memory wall. Tensor Cores, the GPU memory hierarchy (registers → shared memory → L2 cache → HBM), NVLink, and innovations like FlashAttention all exist because the memory wall is the binding constraint. A GPU architect who ignores the memory wall designs a chip with impressive FLOPS that achieves 30% utilization in practice.

---

## 4. Core Principles

1. **Classify Every Workload: Compute-Bound or Memory-Bound** — Before optimizing anything, measure the arithmetic intensity (FLOPs per byte accessed). If the workload is memory-bound, optimizing the computation (faster algorithm, more parallelism) is waste — the bottleneck is data delivery. If compute-bound, adding bandwidth is waste. The roofline model makes this classification rigorous. LLM decode (autoregressive token generation) is severely memory-bound: each token requires reading the entire model's weights from HBM while performing relatively little computation per weight. LLM prefill (processing the input prompt) is largely compute-bound: the batch matrix multiply has high arithmetic intensity.

2. **The Fastest Data Movement Is No Data Movement** — Every architectural decision should minimize data travel distance. FlashAttention (Dao et al., 2022) achieves 2–4x speedup on attention computation not by doing less computation but by restructuring the algorithm to keep data in fast on-chip SRAM instead of reading/writing HBM repeatedly. The computation is identical; the data movement is reduced by an order of magnitude. This is the memory wall equivalent of constraint reframing.

3. **Design the Data Layout for the Access Pattern** — Data in memory has a physical layout. If the algorithm accesses data in a pattern that matches the layout (sequential, coalesced), bandwidth utilization is high. If the access pattern mismatches the layout (random, scattered), effective bandwidth drops by 10–100x. NVIDIA's Tensor Cores require data in specific tile layouts; cuDNN automatically reformats data to match. The cost of reformatting once is amortized over many operations.

4. **The Memory Hierarchy Is the Architecture** — A modern GPU has 4+ levels of memory, each with different capacity and bandwidth: registers (~20 TB/s, KB-scale) → shared memory/L1 (~20 TB/s, 100s of KB) → L2 cache (~10 TB/s, MBs) → HBM (~3–8 TB/s, 10s–100s of GB). The art of GPU programming is keeping data in the fastest memory tier for as long as possible. The art of GPU architecture is making the memory hierarchy's sizes and bandwidths match the workload's access patterns.

5. **Bandwidth Is the New FLOPS** — For the AI workloads that drive NVIDIA's revenue, the chip's competitive position is determined more by memory bandwidth than by peak FLOPS. The H100's advantage over the A100 is not primarily in compute (3x) but in memory bandwidth (2x with HBM3) and the ratio of bandwidth to compute for memory-bound workloads. GPU marketing highlights TFLOPS; GPU architecture is designed around TB/s.

---

## 5. Operating Model

```
┌────────────────────────────────────────────────────────────────────────┐
│              THE ROOFLINE MODEL                                        │
│                                                                         │
│  Performance                                                           │
│  (GFLOPS)     ┌─────────────────── Compute Roof ──────────────         │
│               │                                                         │
│               │    ╱                                                    │
│               │   ╱                                                     │
│               │  ╱  Bandwidth Roof                                     │
│               │ ╱   (slope = memory bandwidth)                         │
│               │╱                                                        │
│               ┼─────────────────────────────────────                   │
│                   Arithmetic Intensity (FLOPs/byte)                    │
│                                                                         │
│  LEFT of intersection: MEMORY-BOUND                                    │
│    → Adding compute doesn't help                                       │
│    → Optimize data movement, locality, batch size                      │
│                                                                         │
│  RIGHT of intersection: COMPUTE-BOUND                                  │
│    → Adding bandwidth doesn't help                                     │
│    → Optimize algorithm, parallelism, precision                        │
│                                                                         │
│  CRITICAL INSIGHT: Most real AI workloads are LEFT of the             │
│  intersection — they are memory-bound.                                 │
└────────────────────────────────────────────────────────────────────────┘
```

### Metrics

| Metric | Definition | Interpretation |
|--------|-----------|----------------|
| Arithmetic intensity | FLOPs per byte of data accessed from main memory | Low (< 10) = memory-bound. High (> 100) = compute-bound. |
| MFU (Model FLOPS Utilization) | Achieved FLOPS / peak FLOPS | < 50% for most LLM training = memory wall is binding |
| Bandwidth utilization | Achieved bandwidth / peak bandwidth | For memory-bound workloads, this is the performance ceiling |
| Data movement ratio | Bytes moved / bytes actually computed on | Lower is better. FlashAttention reduces this 5–10x. |

---

### Evidence extension: instruction throughput and intermediate outputs

The [TPU-KNN paper](https://arxiv.org/abs/2206.14286) adds a third limiting
resource: coefficient-wise operations such as comparisons and selection. A
kernel can have enough matrix FLOPs and memory bandwidth while still waiting on
these operations. Classify the measured operation mix before selecting hardware
or a kernel; the binary compute/memory classification above is a starting model.

For a fixed workload, a useful lower-bound model is
`time >= max(matrix_work / sustained_matrix_rate, bytes / sustained_bandwidth,
coefficient_work / sustained_coefficient_rate)`. These are compatible units for
each term, not interchangeable FLOP counts. Dependencies, synchronization,
launches and transfers can make actual time longer. Use sustained rates for the
chosen precision, shape, batch and hardware rather than combining marketing peaks.

Include intermediate output bytes. Materializing a query-by-database distance
matrix can erase a fast matrix multiply's gain. TPU-KNN aggregates selection in
the kernel to avoid that full output, but its approximate selection changes the
recall contract. Do not present it as exact top-k or treat its idealized
singleton-occupancy bound as equality for actual recall.

The paper's complete v2 body and PDF figures/tables were reviewed during the
2026-10-18 technical-blog pilot. Its performance is source-reported; no hardware
benchmark was reproduced here. Historical hardware ratios and illustrative
examples elsewhere in this blueprint are not verified specifications for a new
deployment. A proposed transfer must freeze the input distribution, output and
error contract, measure end-to-end p99 and total CPU/memory/transfer cost, and
fail if required exactness, recall, freshness or resource bounds are lost.

### Evidence extension: temporary representations consume the budget too

Ramp's [Arrow data-loading account](https://builders.ramp.com/post/apache-arrow-ml-data-loading)
describes removing intermediate Python objects and SQLAlchemy rows from a
shared Snowflake-to-pandas read path. The retained compiled article and all
three diagrams' source, data and accessible labels were read as inert material;
its JavaScript was not executed and no benchmark was reproduced here.

The transferable mechanism is to map **simultaneously live representations**
from acquisition to the requested consumer. The final table's size does not
bound peak memory. Include decoded rows, adapters, buffers, conversions,
allocator retention and concurrent requests, then remove an intermediate form
at the shared owner when the consumer contract can still be preserved.

Keep the evidence units and intervals distinct. Ramp measured process RSS and
Python allocations separately, and reported peak RSS growth above a
post-connection baseline. Its cold Snowflake fetch and local Parquet read had
different work boundaries; their 88.8-versus-17.6 GiB difference was a diagnostic
clue, not a controlled before/after Arrow result. Its controlled query benchmarks
used separate processes, alternated order, disabled result reuse and checked
multiple shapes. Aggregate elapsed-time comparisons were mixed despite a
lower median. Neither a smaller allocation count nor a favorable median proves
an end-to-end latency gain for every workload.

The compatibility boundary is part of the optimization: preserve column order,
duplicate labels, identifier casing, integer widths, null representations and
requested read options. The source reports eight of nine query shapes matching
after normalization; the remaining nullable wide shape and unsupported options
retained the old path. That is a scoped eligibility rule, not universal parity.
Any temporary fallback needs an owner, observed usage and an explicit removal
condition; it must not silently retry a failed operation through another path.

Its final workflow chart doubles the data segment and models overhead using a
benchmark reduction; the workflow's own absolute after figures were not
recorded. Preserve that illustration as a model, separately from the reported
workflow outcome. For a proposed transfer, freeze one complete read workload,
measure peak live process memory and consumer equivalence at the same boundary,
include concurrency and temporary/build costs, and only then choose whether
freed capacity buys a larger useful workload or a smaller resource allocation.

### Evidence extension: selection masks do not establish avoided execution

**Source evidence:** [TabNet: Attentive Interpretable Tabular Learning](https://arxiv.org/abs/1908.07442v5),
retained 9 December 2020 version. Instance-dependent masks select different
features at successive decision steps. The architecture still presents the
feature vector to those steps and includes mask generation, normalization and
fully connected transformations. Parameter efficiency and sparse mask values
do not by themselves establish skipped reads, sparse kernel execution, lower
peak memory or end-to-end latency. The paper reports predictive quality and
model size, without a measured service-speed comparison for this claim.

**Proposed transfer:** distinguish an input being assigned zero weight from its
acquisition or processing being avoided. Account for the selector, intermediate
representations and sequential decisions. Check predictive quality on the same
task and input population, then measure actual bytes, operations, memory and
consumer latency before claiming a resource gain. Keep a learned importance
score separate from an eligibility or access rule; a low score does not permit
dropping a required fact. The paper's visualization models use 10 million
synthetic training samples rather than the 10,000 used for its accuracy table,
so their sharp masks do not establish the same behavior in the smaller regime.

All 13 pages, seven figures, eleven tables, appendix and bibliography were read.
Pre-training cost remains separate from later fine-tuning convergence. Printed
ablation-table arithmetic conflicts are retained in the source review. No
model, source code, training run or production change was executed here.

### Evidence extension: fewer live arrays can require more total work

The fully reviewed [strong stability-preserving time-discretization paper](https://doi.org/10.1137/S003614450036757X),
sections 4.1–4.2 and 5, provides a concrete memory/work tradeoff. Its low-storage
third-order method keeps two state arrays per ODE variable but permits a time
step only 0.32 times the forward Euler stability limit. The separate third-order
method permits a factor of one. At those limits and the same physical horizon,
the former needs roughly 3.125 times as many steps; that ratio alone is not an
end-to-end runtime comparison or equal-error guarantee. Other constructions
need extra operator evaluations, while multistep methods retain more history.

For a proposed transfer, compare complete useful work at the same required
accuracy and outcome, including intermediate evaluations, array traffic,
retained history, initialization and recovery. Record peak live memory and
total elapsed work separately. A smaller working set can be necessary to fit
the workload, but it does not by itself prove higher throughput. Preserve the
original path until both consumer correctness and the admitted resource limits
pass. These are proposed checks; no numerical benchmark was reproduced here.

### Evidence extension: parallelism and spilling change the live footprint

ClickHouse's [hash-join account](https://clickhouse.com/blog/clickhouse-fully-supports-joins-hash-joins-part2)
provides another representation boundary: a build-side table becomes one or more
hash tables, reserved buffers and deferred partitions. Its full retained article,
SQL examples, output tables and all fourteen published figures were reviewed.
Directly cited implementation files, datasets and videos remain separate open
obligations; no query or benchmark was executed here.

The source's historical parallel-hash example reduced elapsed time while more
than doubling reported peak memory. More workers create additional hash tables
and allocation slack, so dividing input bytes by worker count does not bound
process memory. Bound the maximum simultaneously live build state, worker
buffers, probe blocks, output buffers and concurrent queries. Track reserved
capacity separately from occupied payload and process RSS; compressed storage
size is not a sufficient sizing model for any of these quantities.

Grace hash partitions both inputs using the same key assignment and postpones
some partitions to disk. This can reduce the active in-memory working set while
increasing I/O and elapsed time. Dynamic repartitioning also means a previously
spilled row may need reassignment. Spilling moves a constraint: bound temporary
disk bytes, write amplification, disk bandwidth, skew, retained partition state
and cancellation cleanup, as well as memory. The article's description of a
non-memory-bound algorithm is not a guarantee of unlimited or zero memory use.

For a proposed transfer, freeze the logical result, dataset, key distribution,
join type and multiplicity, projected columns, software version and cache state.
Check algorithm eligibility and output parity before comparing resource costs;
a discarded-output benchmark alone does not verify the returned rows. Measure
single-query cost and the required concurrent consumer workload. Choose a
supported operating point within all required bounds, rather than maximizing
threads because cores are available.

The source's summary chart does not reconcile with its displayed run statistics,
and its claimed seventy-percent reduction from 3.72 to 2.10 GiB is about
forty-four percent. Retain these discrepancies; neither the chart nor those
percentages are portable capacity defaults or reproduced production evidence.

### Evidence extension: reject with a compact bound before loading full records

Cloudflare's [144-dimensional distance account](https://blog.cloudflare.com/computing-euclidean-distance-on-144-dimensions)
provides an exact filtering mechanism for a restricted query contract. For
nonnegative squared coordinate differences, a prefix sum cannot exceed the
complete sum. If that prefix already excludes a candidate under the requested
threshold or current best distance, the remaining coordinates need not be read.
This is a lower-bound rejection test, not an approximate replacement distance.
Surviving candidates still require the full calculation and declared tie rule.

The source separates compact prefixes from full records and transposes groups
of prefixes to match SIMD lanes. This trades extra retained representation and
one-time construction for fewer full-record reads during repeated queries.
Its straightforward prefix implementation uses thirty-two bytes; the transposed
implementations use twenty-four. Those sizes are choices for the captured
workload, not universal optima. A small filter that admits almost every candidate
can add memory traffic and computation without saving the later read.

The article, all seven substantive figures, and all seventeen files in its
[explicitly cited folder](https://github.com/cloudflare/cloudflare-blog/tree/725a86fd134e86df621b86fc89b5eee7119908e7/2020-12-mmdist)
were read. The pinned folder is a captured revision, not a verified reconstruction
of its original 2020 state. In its saturated sixteen-bit implementation, the
threshold is clamped to 65,534, and an added one expresses a strict comparison.
That implementation therefore does not provide unconstrained nearest-neighbor
search merely because another file does. It also requires a database size
divisible by sixteen. Preserve supported thresholds, dimensions, item tails,
ties and no-match results in the public contract before transferring the layout.

Keep correctness evidence separate from a fast generated benchmark. The supplied
query generator records the index of a randomly selected, mutated source point;
it does not independently scan the full database to establish the true nearest
point. Such cases can be useful fixtures without proving general exactness.
The loader ignores its hexadecimal parser's error return, and timing code divides
by the query count without handling zero queries. These are observed source
limitations, not suitable production defaults. Source build, installation and
benchmark instructions were not executed by this research.

For a proposed transfer, compare the complete filtered result with a separately
specified full calculation on the same frozen records and queries. Include
duplicates, distance ties, values exactly at the threshold, threshold extremes,
malformed records, partial batches and unsupported item tails. Verify both false
rejections and false admissions under the required output contract. A cheap
prefilter can admit extra work, but it cannot discard a required result. Bind
each prefix to the same record identity and version as its full data; stale
prefixes can otherwise make a mathematically valid bound exclude current data.

Measure filter bytes scanned, survivor fraction, full bytes loaded, construction
and update work, retained copies, cache state and end-to-end latency. Include a
workload where most candidates survive, since the source's mostly nonmatching
distribution may hide that cost. Count cold startup and amortization separately
from steady-state query time. Keep the existing full calculation available for a scoped
recovery while checking parity, with an explicit condition for removing any
temporary alternative. No speedup, correctness experiment or RLD production
transfer was performed here; other directly cited books and artifacts remain
unfinished reading obligations.

### Bound the working set while preserving its required context

The full [U-Net paper at arXivv1](https://arxiv.org/abs/1505.04597v1)
(direct material203938 for Google200400) describes overlap tiling: an input tile
contains context beyond the output region, and the model emits only the valid
interior. Its example maps572-by572 input pixels to388-by388 output pixels.
The difference is required context, not disposable wasted data. The source uses
mirroring at actual image boundaries; that is an explicit extrapolation choice,
not observation of the missing outside image. Cropped skip features and pooling
alignment are also part of the coordinate contract.

**Proposed transfer:** first establish the dependency radius and partition
alignment of the existing computation. Read each output region with the required
surrounding input, then emit every required output exactly once. Do not let
overlapping input become duplicate output or omit edge records. For a time-window
calculation, the surrounding input must include the required earlier state;
an arbitrary lookback is not proof of completeness. If dependencies are global,
unbounded or changed by tiling, stop this approach rather than quietly shortening
them. Mirroring images does not justify fabricating historical data.

Freeze inputs, boundary policy and output coordinates. Compare tiled results
against an independently specified small reference, including seams, corners,
odd dimensions, partial final tiles and a dependency crossing a seam. Specify
numerical tolerance where arithmetic order can differ. Count overlapping reads,
retained intermediate features, output assembly, peak memory and total work.
Smaller tiles can reduce peak memory while increasing repeated computation;
larger batches or parallel tiles can recreate the memory problem. Keep the prior
scoped computation available until parity and the admitted budget pass.

All8 pages,4 figures,2 tables, equations, bibliography and embedded image panels
were reviewed. Reported2015 challenge results and GPU timings were not reproduced
and do not establish current or clinical performance. The EM result averages
seven transformed inputs and wins the listed warping metric, not every reported
metric. Training augmentation does not create independent biological samples.
The printed weighted log-probability expression lacks the usual negative sign
for a loss being minimized; no training code or that expression was executed.
This addition proposes a bounded-context transfer, not a model implementation or
an RLD production application.

### Separate visible work from fetched and retained work

Notion's [custom-emoji article](https://www.notion.com/blog/how-we-built-custom-emoji)
(bulk primary200239) describes viewport virtualization after rendering every
image caused memory, request and interaction pressure. The launch still fetched
the workspace's complete custom-emoji metadata after critical boot requests,
under a500-emoji cap. These are different controls: fewer mounted images do not
establish that all metadata, requests, decoded images or retained caches are
bounded by the viewport. The later edge-cache design is described as a next
step, not an implementation verified by this research.

The same article represents an inline emoji using stable emoji and workspace
IDs within the existing rich-text annotation mechanism. This reuses the existing
rendering and collaboration owner instead of copying image contents into every
text occurrence. Stable references do not by themselves prove authorization,
deletion behavior, cache invalidation or cross-workspace consistency.

**Proposed transfer check:** freeze library size, image sizes, animation mix,
viewport, scroll path and update sequence. Measure metadata fetch and retention,
mounted nodes, image requests, decoded bytes, cache retention, cold boot and
picker latency separately. Include a library at the admitted cap and repeated
open/close/scroll cycles. Independently verify the visible IDs and live updates;
an empty picker is not a performance win. Stop if a gain depends on omitting
required results or on exceeding the declared memory or freshness budget.
Change only the measured owner and retain its previous scoped behavior for
recovery until parity passes; an edge service needs separate evidence and scope.

The retained article, four static figures, all four code expressions and every
one of the25 animation frames were reviewed. The animation shows animated assets
in a picker; it does not expose DOM virtualization, memory or request behavior.
The cumulative1.5million creation count is an adoption report, not a controlled
comparison of loading strategies or evidence of repeat use. No performance test,
implementation execution or production transfer occurred here.

### Reuse values while accounting for every consumer

The full [DenseNet paper](https://arxiv.org/abs/1608.06993v5) (direct paper 203942
for Google article 200400) preserves earlier features and adds a small new set per layer.
Within a block, consumers concatenate compatible earlier features rather than
summing them into one representation. This reduces relearning in the reported
models, but consumer inputs still grow. With L layers, initial width k0 and
constant growth k, unique feature width is k0 + Lk while summed input widths are
Lk0 + kL(L−1)/2. These are different counts at fixed spatial resolution.

**Proposed transfer:** reuse unchanged values under an explicit representation,
version and lifetime contract, then account separately for every read, copied
concatenation, retained intermediate and consumer workspace. Reuse does not
remove fanout. A smaller stored model does not prove smaller peak memory or
faster consumer responses. Measure the full workload before making that claim.
Limit consumers to the dependencies they actually need; dense neural connections
do not justify giving unrelated consumers access to all system state.

The paper explicitly warns that a naive implementation can be memory inefficient.
Its learned compression at transitions also changes information; an exact-record
system cannot adopt that loss solely because some average weights are small.
All 9 pages, 5 figures and 3 tables were reviewed. No model or separate memory
implementation report was run or verified here.

### Bound incremental state across entities and revisions

The full [Foundation Purchasing Model paper](https://arxiv.org/abs/2401.01641v2)
(direct paper 203538 for Shopify article 200373) updates a recurrent representation using
one new transaction and the previous entity state. This can avoid replaying an
entire prefix for every update. The state is a learned representation for
prediction, rather than a lossless substitute for the underlying records.
Its reconstruction-loss decay does not itself bound retained entities or history.

**Proposed transfer:** bind incremental state to the entity, the ordered applied
input frontier, preprocessing and model revision. Count total state as active
entities multiplied by bytes per entity, plus indexes, retained revisions,
replicas, checkpoints, replay buffers and model workspace. For scale intuition,
one hypothetical 1,024-component float32 vector for each of 61 million entities
alone occupies about 232.7 GiB. This arithmetic is not a measured source footprint.
A fixed state per entity can still exceed the system's total memory allowance.

Use the existing owner to specify initialization, duplicate delivery, missing or
late input, replay, revision changes and recovery before treating a cached state
as usable. Compare incremental output with independently specified replay cases
under the same input order and model identity. Learned prediction quality needs
a separate held-out task oracle; replay consistency cannot establish accuracy.
If required history cannot be reconstructed within the recovery budget, retain
that unresolved limit instead of advertising constant-cost recovery.

Preserve the task when pooling history. In this paper, averaging transaction
embeddings improves a stable-trait prediction but slightly worsens churn
prediction, where recent changes matter. A compact average and the latest state
are different information contracts. The fraud results also use amount-weighted
detection at a stated false-positive/true-positive count ratio, which differs
from false-positive rate or net profit. All 9 pages, 3 figures and 5 tables were
reviewed; no source model, bank data or production service was run here.

### Reuse item representations while bounding residual search and quality loss

**Source evidence:** [Sentence-BERT: Sentence Embeddings using Siamese
BERT-Networks](https://arxiv.org/pdf/1908.10084), retained v1 dated 27 August 2019,
sections 1 and 3–7. Instead of running an expensive joint encoder for every
sentence pair, SBERT encodes each sentence once and compares the vectors cheaply.
This changes the learned scoring function; it does not cache the exact original
cross-encoder result. Exact comparison of every pair still has a quadratic
number of cheap scores, and an index adds its own storage and retrieval contract.

Quality depends on the task and consumer. Raw BERT vectors perform poorly with
cosine similarity in the tested similarity tasks, yet work better as features
for a trained classifier. SBERT's average gains also coexist with losses on
individual tasks and a larger gap from the joint encoder on unseen argument
topics. A faster representation is not proof of the same ranking, factual
support or exhaustive source coverage. The reported sentence-encoding throughput
is separate from index construction, full search and end-to-end service latency.

**Proposed transfer:** factor expensive item work out of repeated combinations
when the resulting representation satisfies the consumer's independently tested
quality requirement. Bind it to the input content, preprocessing and model
version; define invalidation and bounded rebuilding when any changes. Include
vectors, indexes, temporary rebuilds and the remaining comparisons in the budget.
If approximate search is used, measure missed required results as well as speed.
Keep exact source records when needed for attribution or reconstruction. Test
new topics and changed inputs separately from an average on familiar data.
Length-based batching can reduce padding, but a live consumer also needs bounded
queue delay and restored result order. No embeddings, index, benchmark or
production flow was built or executed for this transfer.

The original [BERT paper](https://arxiv.org/pdf/1810.04805) supplies a further
boundary. It explicitly warns that the pretrained classification-token vector
is not a meaningful sentence representation without fine-tuning. Its frozen
feature experiment instead trains a task-specific head over contextual token
features. The reported 0.3-point gap from full fine-tuning is on the development
set for the matching base model; no frozen-feature test score is supplied.
A reusable artifact therefore needs a declared consumer objective and context,
not just an encoder name. Verify its quality before freezing it, and recheck
when preprocessing, context boundaries or the consumer changes. A common
checkpoint or architecture does not make independently fine-tuned outputs
interchangeable. All sixteen pages were read; no model was run here.

[Dense Passage Retrieval](https://arxiv.org/pdf/2004.04906), retained
30 September 2020 version, makes the build/query distinction concrete: its
21-million-passage corpus takes roughly 8.8 hours to encode on eight GPUs and
another 8.5 hours to index on one server. Its fast lookup result excludes the
claim that these costs disappear. Distinct query and passage encoders form a
compatible pair; changing the stored representation requires an index and
consumer transition that preserves that compatibility. Budget the vectors,
search graph, text, models and overlapping rebuild copies separately. Measure
query encoding, lookup, candidate reranking and final reading at the consumer.
A large batch having similar latency to one passage does not establish constant
work or unchanged throughput. The source's thirteen pages were reviewed;
its index and hardware results were not reproduced here.

The full [Que2Search paper](https://doi.org/10.1145/3447548.3467127) reports
1.5 ms p99 for query encoding; network calls, cached representations, index
updates, filtering and ranking remain separate work. It reports that enough product backfill is usually ready
for an experiment in less than a day, while query embeddings
may be cached for hours. This does not establish complete or compatible
artifact coverage. Declare cache inputs and model/index generations, then check
readiness where the combined result is consumed. Its query-length cap and
smaller encoder also require quality checks for the affected long inputs.

The paper's pagination strategy spends less on the first request and more on
later requests. Evaluate total work over the user's required outcome, including
later requests and abandonment. Lower request volume caused by a failed or
abandoned task is not the same gain as satisfying the user sooner. This source
supports conditional work placement; it cannot waive a required full traversal
or exhaustive reading obligation. No serving system was executed here.

### Account for materialized shortcuts, not only learned parameters

The full [residual-network paper](https://arxiv.org/pdf/1512.03385), retained
10 December 2015 version, uses an identity branch plus an element-wise addition.
Its lack of extra learned parameters does not eliminate the addition, input
lifetime or data movement. Shape changes use padding, subsampling or learned
projection and need their own contract. The residual branch still runs; a
shortcut in the graph is not conditional elimination of that work.

**Proposed transfer:** count operations, live values and representation changes
at the actual consumer. Preserve required shape and semantics before reusing a
value, and measure copies, workspace and elapsed time separately from parameter
counts. The paper's 152-layer model uses fewer multiply-adds than VGG-19, yet
more than its own 34-layer model. Depth alone orders neither cost nor latency.
Its crop, scale, proposal and ensemble settings add further work; keep those
settings fixed when testing a proposed saving. No hardware result was reproduced.

### Measure allocation boundaries and preserve each state's role

**Source evidence:** [Scaling Vision Transformers](https://arxiv.org/abs/2106.04560v1),
retained 8 June 2021 version, describes a TPU layout where 256 patch tokens fit
a dimension aligned to 128, while adding one class token crosses the next
allocation boundary. Replacing that token with a pooling head avoids the padding,
but changes the model's aggregation; its quality is compared empirically.
One fewer logical element can therefore save a much larger physical allocation,
without establishing either exact functional equivalence or a portable saving.

The source also reduces optimizer state selectively. Lower precision for the
first moment worked in its experiments; applying it to the second moment hurt
quality. Its successful Adafactor variant restores a first moment and disables
relative learning-rate scaling. Smaller state is not sufficient evidence for
preserving the update rule or downstream outcome.

**Proposed transfer:** at the allocation owner, freeze the logical contract,
state roles, runtime/compiler, shape, precision and workload. Probe dimensions
immediately below, at and above actual allocation boundaries. Measure allocated
bytes, workspaces, temporary copies and peak live state, alongside elapsed time.
If the operation remains the same, require output parity; if aggregation,
precision or an update rule changes, require the separately declared consumer
quality and failure bounds. Do not infer total savings from one tensor or from
an optimizer-overhead percentage with a different denominator.

Bound configuration probes and reject failures as failures. A few successful
steps establish feasibility for that probe, not full-duration behavior or useful
quality. Check the intended horizon, all required consumer conditions, state
serialization and restoration before replacing the original representation.
Keep the compatible baseline and restore its state if correctness, quality,
peak memory or recovery fails. Count search, failed probes and restore copies
in the budget; unused capacity is not a completed user outcome.

All 31 pages, eight figures, 21 tables, appendices and bibliography were read.
Only independent allocation-rounding and printed-number calculations were run.
No model, optimizer, compiler, TPU or benchmark was executed. The historical
memory and quality results remain source reports; no RLD adoption occurred.

### Bound the benefit of avoided copies and the cost of observing it

Microsoft's [copy-on-write performance article](https://devblogs.microsoft.com/engineering-at-microsoft/copy-on-write-performance-and-debugging/)
provides a storage counterpart. Its retained chart shows build-time reductions
across fifteen selected internal repositories, with a reported maximum of 43%
and much smaller benefits for several others. The comparison combines Dev Drive
and copy-on-write SDKs against NTFS on the same VM. It measures clean build phases
with warm caches, excluding restore and inline tests; the automatic Win32 path
was not available during testing. These results do not isolate CoW alone or
establish gains for cold recovery, another repository or local Rust builds.

The article attributes larger benefits to repeated assembly/layout copying and
smaller benefits to workloads with fewer copies or a long serial dependency tail.
Avoiding payload movement does not remove dependency work, clone bookkeeping or
the lifetime of shared blocks. Its historical per-block reference limit and
prerelease leaked-reference example also concern retained state, not just live
copy concurrency. No file-system repair or migration was performed here.

**Proposed transfer:** measure the actual removable copy work and the remaining
critical path, including metadata, write-after-clone behavior and recovery. Keep
shared reference lifetime and total retained clones inside the resource budget.
Freeze the observer state too: the source says an allowed FileInfo filter stays
attached and slows the volume after recording stops. Restore and verify the
original filter state before comparing runs; stopping a profiler is not proof
its overhead disappeared. Only the retained body and its full chart were read;
linked implementations, prior articles and private benchmark inputs remain open.
These are source-qualified transfer checks, not locally reproduced speedups.

### Evidence extension: private work can trade synchronization for memory

NVIDIA's [PRIMUS image-registration interview](https://developer.nvidia.com/blog/rapid-registraion-aerial-orbital-imagery)
and all three technical figures describe moving an NMI computation from a kernel
launch, to a block, to an individual thread. Every listed kernel reports 100%
occupancy, yet their throughputs differ substantially. The per-thread family
removes intermediate synchronization and atomics while increasing reported GPU
memory from 0.54 GB to 7.03 GB. Occupancy alone cannot select the faster design.

**Proposed transfer:** compare shared coordination against independently owned
working state at the required concurrency, including the resulting memory and
allocation limits. Preserve the valid-input predicate when skipping work; a
faster kernel on a different accepted population is a different comparison.
The printed table separates full-valid and half-valid inputs, and its unguarded
variant loses the guarded variants' advantage on the full-valid workload. Choose
the comparison column and population explicitly. The four-image timing plot also
shows that a registration-stage target and total pipeline latency are different
boundaries. These are historical K80 source results, not a reproduced benchmark
or a general recommendation to maximize private memory. The linked video and
other cited materials remain unread; no kernel or production workload ran here.

### Evidence extension: identify the caller and price the running path

Meta's [XHProfLive account](https://engineering.fb.com/2009/04/02/production-engineering/xhproflive-continuous-function-level-performance-stats-from-production/)
samples production requests, then records hierarchical function costs within each
sample. A shared callee's total cost does not identify the responsible caller.
Keep inclusive/exclusive time, CPU, memory and caller/callee context separate;
adding inclusive costs can count nested work repeatedly. All-functions coverage
inside sampled requests does not establish all-traffic coverage. The article
does not quantify observer overhead or establish an unbiased inclusion policy.

ClickHouse's [CostBench comparison](https://clickhouse.com/blog/real-time-analytics-cost-performance-snowflake-vs-clickhouse)
measures continuous ingest, maintenance, preaggregation and scheduled reads on a
narrow, ordered stock-quotes workload. Its reported 969× and 180× comparisons are
ratios of `(fresh-data-path cost + prorated query cost) × total query runtime`.
They are neither actual bill ratios nor speedups. Query cost assumes charging
only for execution seconds, while the article acknowledges idle/minimum billing.
Twenty-eight-hour cost, twenty-four-hour refresh and 31.4-hour storage observations
also cover different windows. Linear monthly storage growth is an assumption.

**Proposed transfer:** freeze the input population, arrival pattern, query mix,
concurrency, retained size, freshness requirement and measurement window. Report
latency, source-to-visible completeness, throughput and actual paid resources
separately before using a composite score. Include client, maintenance, reserved
or idle compute, minimum charges, storage, retries and recovery. Attribute cost
to the actual caller and owner; moving work off the query path does not remove it.
A lagging projection compensated with raw data at query time has a different
latency/visibility contract from a fast query returning an older projection.
Nominal CPU equality and fast individual reads do not prove equal resources or
end-to-end readiness. Only the two article bodies were read in this extension;
their figures, code, raw results, counterparty response and licensed benchmark
data remain unreviewed. No profiler, database query or performance experiment ran.

### Bound concurrent inputs and model copies independently

Shopify's [streaming embedding account](https://shopify.engineering/how-shopify-improved-consumer-search-intent-with-real-time-ml)
reports sixteen worker processes with twelve threads each. Reducing this to four
threads per process cut approximate concurrent inputs from 192 to 64 and observed
memory from about 104 GB to 40 GB. Throughput held because inference was already
GPU-bound. Sharing a model or forcing one process saved memory but reduced
throughput, so the team retained per-process model copies. These are different
controls: input working sets, model replication and useful parallelism.

A configured batch size did not create useful batches when runner bundles held
one element. Cross-bundle batching added latency and a shuffle; enough independent
model instances could still saturate the GPU. **Proposed transfer:** measure actual
batch sizes, queue age, decoded inputs, model copies, transfer bytes and consumer
freshness under the frozen arrival distribution. Reduce excess input concurrency
at the actual bottleneck before buying larger workers. Reject changes that miss
the latency or throughput contract; do not infer a universal CPU/GPU utilization
target or memory multiplier from this historical workload. Dual warehouse/topic
outputs need separate visibility and recovery checks. Only the article body was
read; figures, framework versions, documentation and video remain open. No model,
worker or performance experiment ran here.

### Attribute a UI gain to the changed work and keep regressions visible

Slack's [emoji-picker migration](https://slack.engineering/rebuilding-slacks-emoji-picker-in-react/)
compares a bounded feature across five interactions. First mount reportedly fell
from 318 to 48 ms, largely attributed to virtualization and fewer rendered nodes.
Many-result search worsened from 17 to 44 ms. That is a 27 ms or approximately
159% increase; the article's 259% label describes final time as a percentage of
baseline. Preserve that discrepancy and the slower scenario when assessing gains.
Framework choice, virtualization, adapter boundaries and build integration changed
together, so the comparison does not isolate a React-only effect.

**Proposed transfer:** freeze data, device, interaction and update sequences; report
cold mount, repeated mount and broad/narrow/reset search separately. Count fetched
metadata, retained state, decoded images and mounted nodes independently. Verify
visible results and later updates before claiming a speedup. The lightweight
legacy adapter isolates integration, but does not establish consumer parity or
whole-app performance. The historical function/PureComponent advice is not current
framework guidance. Figures and cited materials remain unread; no UI or build ran.

### Keep platform minimums separate from workload and resilience budgets

Google Cloud's [Japanese edge-profile account](https://cloud.google.com/blog/ja/topics/developers-practitioners/small-footprint-big-impact-running-cloud-connected-kubernetes-edge)
describes a historical one-node, two-vCPU, four-GB Ubuntu minimum that explicitly
excludes user workloads. Its high-availability example uses three nodes. The
reported move from two 32-GB nodes to one four-GB node also changes the topology;
the prose rounds that memory reduction to 90%, while the stated numbers give
93.75%. **Proposed transfer:** price application working sets, platform overhead,
replication, failure capacity and recovery separately before sizing a deployment.
A smaller platform minimum is not equivalent service or resilience capacity.
The Japanese body is an abridged translation; its English original, diagrams and
tutorial remain unread. No cluster, emulator or hardware sizing test ran here.

### Remove a write only after proving that its effect is unnecessary

GitHub's [historical workload-analysis account](https://github.blog/engineering/using-mysql-performance-schema-for-workload-analysis/)
uses normalized query counts to find repeated repository-health writes. The
authors report that fewer than 5% needed a changed value; the query's share of
all updates subsequently fell from over 25% to under 2%. That changing denominator
does not directly measure absolute write reduction, total load or latency.

**Proposed transfer:** measure absolute calls, changed records, CPU, I/O and
consumer latency at the owner before and after removing redundant work. First
decide whether each call must also record a probe, heartbeat or audit event.
Preserve that required effect. A cached read-before-write comparison is not an
atomic concurrency check; use the state owner's actual version/update contract
where races matter. The body and its inert Ruby/SQL snippets were read; figures,
historical MySQL documentation and the cited experiment library remain open.
No query, code, database or workload experiment was executed here.

### A local allocation setting does not bound the complete lifetime

ClickHouse's [Postgres memory-pressure account](https://clickhouse.com/blog/can-your-postgres-survive-a-bad-query)
shows how per-operation budgets, hash multipliers and parallel processes can
multiply a query's footprint. Its recursive UNION also keeps a lifetime-wide
deduplication set, unlike an aggregate that can partition new groups and process
them later. The output tuplestore can spill separately. Two structures in the
same query therefore need different growth and recovery models.

**Proposed transfer:** enumerate live operations, processes, replicated/shared
state, distinct keys, lifetimes, concurrency and temporary disk. Check the actual
whole-process/host peak rather than treating a sum of operator peaks, a spill-file
footprint or a per-node setting as that measurement. Include cache and OS needs,
and verify allowed failure at the owner. Raising an operator allowance can avoid
spilling while increasing aggregate memory. Source estimates and a stress-query
comparison do not establish a safe global configuration for another workload.
The retained body and inert SQL were read; figures, raw driver/results and direct
implementation evidence remain open. No query, memory limit or database changed.

### Keep the speedup denominator and the feasible problem size visible

NVIDIA's [Arm HPC testbed account](https://developer.nvidia.com/blog/evaluating-applications-using-the-nvidia-arm-hpc-development-kit/)
primarily studies application porting and testing across heterogeneous systems.
Its GPU-I-TASSER 13.3× result compares an A100 GPU with a POWER9 CPU, so it does
not isolate an Arm CPU improvement. Compilers, SIMD, GPUs, interconnects and problem
sizes vary elsewhere. The rounded MFC table gives about 1.79× from 0.50/0.28 while
the prose says 1.72×; raw precision is unknown. Another paragraph describes GPU
results above a table listing CPU/SIMD timings. Preserve these source limits.

For larger QMCPACK cases, the authors emphasize GPU memory capacity and keeping
data near the accelerator. **Proposed transfer:** distinguish whether a required
case fits from how quickly a fitting case runs. Pin the exact input, precision,
compiler/build, hardware and transfer boundary for comparisons. Unchanged
application source does not prove unchanged dependencies, build or operational
behavior. Verify outputs independently before claiming portability or a speedup.
The retained body and tables were read; original paper, architecture whitepaper,
plots and software artifacts remain unread. The generated summary is a separate
layer, not independent corroboration. No compiler, GPU, purchase or benchmark ran.

### Price the representation change against the same required outcome

NVIDIA's [MMseqs2-GPU account](https://developer.nvidia.com/blog/boost-alphafold2-protein-structure-prediction-with-gpu-accelerated-mmseqs2/)
replaces a k-mer index with a GPU-oriented gapless prefilter and candidate alignment.
Avoiding an index changes both retained state and performed work. Packed precision,
candidate filtering, profile searches and transfers still require output checks.
Its 177× alignment, 720× multi-GPU and 22× folding-workflow comparisons use different
boundaries and populations; the 70× cloud figure is an estimate. An aggregate LDDT
near 0.76 does not prove identical structures or every-input equivalence. The
40-minute/1.5-minute illustration also differs from the stated 22× ratio; raw
precision and figure context remain unread, so no corrected headline is inferred.

**Proposed transfer:** freeze inputs, valid-case population, quality tolerance,
precision, hardware and total pipeline scope. Count database/index preparation,
movement, intermediate state and later stages as well as kernel work. Report
quality and whole-pipeline cost independently of cell-update throughput. The body
was read; figures, papers, repositories and raw results remain open. No GPU,
protein prediction, benchmark or purchase was performed here.

### Retire state at the phase that no longer needs it

Meta's [2009 Chat account](https://engineering.fb.com/2009/06/15/web/chat-reaches-1-billion-messages-sent-per-day/)
describes suspended Erlang request processes retaining headers, including cookies,
after headers had already served routing. Explicitly dropping that state reduced
memory retained while waiting for a message. The source supplies no byte count,
concurrency denominator or controlled performance comparison.

**Proposed transfer:** name each field's final required consumer and lifetime.
Measure live retained bytes across waiting requests, then verify response,
authorization, recovery and permitted diagnostic behavior after retirement.
Deleting a reference before its last consumer would falsify the optimization;
allocator/GC behavior can also prevent a proportional resident-memory gain.
The primary body was read; legacy notes and images remain pending. No local
request lifetime, logging policy or service changed.

### Negotiate representation without assuming every edge is copy free

NVIDIA's [Chinese NITROS account](https://developer.nvidia.cn/blog/improve-perception-performance-for-ros-2-applications-with-nvidia-isaac-transport-for-ros/)
distinguishes adapting types to hardware from negotiating a compatible type
across participating nodes. Legacy nodes remain a compatibility boundary.
Its reported 3x Xavier and 7x Orin results use deliberately minimal-compute node
graphs to expose framework overhead; they do not establish those gains for an
arbitrary perception pipeline. The June 2022 preview was prospective in the
retained account. Translation, edition and separate specification checks remain.

**Proposed transfer:** map formats, buffer ownership, copies and conversions at
every producer/consumer edge. Validate mixed old/new consumers and the same final
result before claiming zero-copy execution or attributing a gain to hardware.
Include synchronization and buffer lifetime costs; a conversion at one legacy
edge may dominate. Full retained prose, tables and captions were read; REP-2007,
REP-2009, models and figures remain unread. No robotics or production test ran.

### Distinguish work skipped from work deferred behind startup

Notion's [Android startup account](https://www.notion.com/blog/notion-on-android-is-now-more-than-twice-as-fast-to-launch)
uses a user-visible P95 home-render boundary, cohort metadata and detailed traces.
It caches experiment/session state, buffers durable analytics, moves JSON work
off the main thread and checks a cheap migration version before parsing a large
bundle. Deferral changes when and where work runs; it need not reduce total work,
retained memory or background contention. Component spans and overall startup
speedups have different denominators and must not be added blindly.

**Proposed transfer:** bind each fast path to the state it is allowed to reuse.
A cached user/workspace may start rendering only under the required tenant,
permission and freshness contract; it cannot authorize stale access. Bind a cheap
version probe to the exact migration bundle and database state, treating missing
or invalid versions explicitly. Bound buffers, disk, workers, replay and update
ordering through the eventual consumer, not just initial paint. The same journey
trained the source's baseline profile and benchmark, so other paths/devices need
separate coverage. The body was read; figures and Android/implementation evidence
remain pending. No application, profile, migration or benchmark was run.

### A configuration hook is not a measured execution property

Five more embedded Shopify snippet files were read in full. The [real-time ML account](https://shopify.engineering/how-shopify-improved-consumer-search-intent-with-real-time-ml)
provides hooks requesting cross-process model sharing and batches of one to five;
those returns do not prove one resident model, an achieved batch size, bounded
queueing or preserved throughput. The cited framework/runner version and actual
bundles still own those behaviors. The companion Beam source, timestamp extractor
and five-minute-delay snippets likewise do not establish late-event or idle-source
completion. A five-line `KafkaSearchSource.java` fragment is a different artifact
from the previously reviewed 110-line file with the same name. Full file contents
are not standalone builds or runner proofs. No snippets, models or pipelines ran.

### Keep reuse and distributed speedups attached to their real costs

| Source evidence | Transfer boundary |
|---|---|
| ClickHouse's [25.3 release account](https://clickhouse.com/blog/clickhouse-release-25-03) reports 64.902 versus 16.689 seconds with ten nodes. | About 3.89x latency improvement is not tenfold scaling or a whole-cluster memory/cost reduction. Equal counts with tolerated parse errors do not prove identical complete input. Compression estimates depend on column, type and ordering, not just codec. |
| Anthropic's [Scion account](https://www.anthropic.com/engineering/redesigning-source-control) moves immutable-object and metadata work to shared server/cache tiers. | Its enormous, always-online workload differs from ordinary repositories. Tier-local hit rates and a 200x mirror-footprint claim do not measure all storage, cold-miss, network, token and failure-recovery costs. Changeset creation, derived indexes and ref publication are distinct facts. |
| Stripe's [Markdoc account](https://stripe.dev/blog/markdoc) caches an unresolved document AST before context resolution and rendering. | A reusable parsed representation is not interchangeable with user-resolved output containing keys or feature state. Stateless content syntax does not make custom callbacks, includes or renderers a sandbox or bounded computation. |

**Proposed transfer:** identify the immutable reusable object, its schema/version,
context-sensitive stages and actual consumer. Bound cold misses, total fanout,
cache fallback and retained state; removing client work can move it to a shared
owner. Preserve authorization and publication readiness separately from content
hash identity. For ClickHouse, apply `schema-json-when-to-use`,
`schema-pk-filter-on-orderby`, `query-index-skipping-indices` and
`schema-types-lowcardinality` against the actual types, layout and predicates;
`agent-query-safety` bounds scans separately from returned rows. No schema or
query was verified here. The two-array example does not settle all arities or
ordering semantics. The benchmark also cites 101 dataset objects whose full
collection/review cost is unmeasured. All three bodies were read; implementations,
figures, datasets and specification details remain pending. No SQL, catalog,
credential, clone/migration, loader, renderer or agent system was executed.

### Pruning and parallelism reduce different parts of a file query

ClickHouse's [Japanese Parquet account](https://clickhouse.com/ja/blog/clickhouse-and-parquet-a-foundation-for-fast-lakehouse-analytics-jp)
separates file streams, prefetch, parsing and execution lanes. Its 25.4.1 baseline
uses Arrow conversion; removal of that copy and finer native-reader work are
future changes in this source. Format projection and metadata pruning can avoid
work before decompression or execution, while more workers can overlap remaining
work. Neither removes preparation, buffers, metadata access or final merging.
Observed peak threads can exceed CPU cores; one stage's setting is not a global
resource bound. A query-log processed-byte label is not automatically physical
disk or network traffic.

**Proposed transfer:** preserve an equivalent result and explicit file/snapshot
set, then measure bytes at each boundary, parse/copy cost, buffer occupancy,
wall time and aggregate concurrency separately. Per `agent-query-safety`, a
returned-row LIMIT does not bound scanning, aggregation or sorting; admit scan,
memory and time limits before an experiment. Per `query-index-skipping-indices`
and `schema-pk-filter-on-orderby`, check the native baseline's layout and pruning
separately: a Parquet file does not inherit MergeTree's primary index. These rules
guide the proposed checks, not an index change or permission to execute SQL.
The body, three CLI examples, three embedded SQL literals and sixteen original
figures were read; docs, code, raw data/results and current-version behavior
remain open. No query, cache clear, benchmark or production change ran here.

### Price the representation, its lifetime and the required quality together

The complete [DLRM repository at its captured commit](https://github.com/facebookresearch/dlrm/tree/9bc1bc3602aea22afad3206910cec50f2dbe7364)
provides a concrete comparison of stored data, generated data and smaller model
representations. All 49 tracked paths / 46 unique Git blobs were read, including
both plots; the commit and directory tree were independently reconstructed from
captured objects. This establishes source-reading scope. It does not establish
working dependencies, successful training, reproducible benchmarks or recovery.
External datasets, weights, dependencies and repository history were not run or
recursively read. The observations below belong to that pinned public source.

#### Move the cost into an explicit owner

| Representation choice | Work or state that remains |
|---|---|
| Stored multi-hot sparse files | Generation, several TB of published output, paired dense/label files, storage bandwidth, mapping and batch assembly. |
| Multi-hot generated during training | One-hot input plus a category-to-multi-hot lookup table for every feature, generated batch values, offsets and conversion work. |
| Smaller embedding dimensions | Table storage plus projections, their parameters, intermediate activations and changed model quality. |
| Quotient/remainder embeddings | Two smaller tables plus composition, changed parameter sharing and the exact order of pooling. |
| More devices or overlapping pipeline stages | Replicas, communication buffers, pending outputs, optimizer state, placement skew and synchronization. |

The [multi-hot implementation](https://github.com/facebookresearch/dlrm/blob/9bc1bc3602aea22afad3206910cec50f2dbe7364/torchrec_dlrm/multi_hot.py)
retains an int32 lookup table with approximately `4 * sum(N_i * h_i)` payload
bytes, where `N_i` is feature cardinality and `h_i` its generated width. This is
one term, not total memory. It also allocates two default NumPy float64 frequency
arrays per category even when collection is disabled: another
`16 * sum(N_i)` payload bytes. Initial NumPy indices, concatenations, conversions,
model tables and batches can coexist with these values. Measure their actual
peak lifetime rather than adding unrelated allocation peaks or assuming the
disabled statistics flag eliminates their arrays.

The [materializer](https://github.com/facebookresearch/dlrm/blob/9bc1bc3602aea22afad3206910cec50f2dbe7364/torchrec_dlrm/scripts/materialize_synthetic_multihot_dataset.py)
maps input but collects a day's generated feature arrays before saving them.
Mapping input does not bound generated output memory. Dense/label copying is
optional and defaults off, while the loader expects those files beside sparse
data. A generated sparse file therefore does not establish a ready dataset.
The publisher's roughly 700 GB preprocessing RAM and 1–2 day preparation figures
are estimates for its recipe, not measurements or capacity defaults here.

**Proposed transfer:** map input, derived representation, intermediate workspace,
replicas and final consumer as one lifetime graph. For a repeated lookup, compare
stored versus generated forms using build time, runtime CPU, physical reads,
peak memory, temporary disk, invalidation, rebuild and recovery together. Bind
paired outputs to the same input/configuration generation and publish readiness
only when all required components are complete. Do not create a second owner
solely to hide work from the original request's measured span.

#### A smaller representation can change the answer

The [mixed-dimension helper](https://github.com/facebookresearch/dlrm/blob/9bc1bc3602aea22afad3206910cec50f2dbe7364/tricks/md_embedding_bag.py)
rounds proposed widths. In an independent scalar illustration with two one-row
tables, equal weights, alpha zero and nominal budget six, widths three and three
round to four and four under power-of-two rounding: eight table parameters,
before projection overhead. This qualifies the helper's budget interpretation;
it is not a measured overrun of the model's default configuration.

The [quotient/remainder helper](https://github.com/facebookresearch/dlrm/blob/9bc1bc3602aea22afad3206910cec50f2dbe7364/tricks/qr_embedding_bag.py)
pools its two bags before composing them. Nonlinear composition does not commute
with pooling: `(1 + 2) * (3 + 4) = 21`, whereas `1*3 + 2*4 = 11`. A single-item
bag or another intended model contract is a separate case. Fewer parameters do
not establish bitwise parity, arbitrary dense-table equivalence or equal quality.

For a required exact-record computation, preserve its independently specified
answer and ordering; reject a representation that changes them. For a predictive
model, declare the tolerated quality change and held-out population explicitly,
then evaluate them separately from memory and speed. Recompute hard limits after
rounding and projection. Include optimizer state and any overlapping old/new
representation needed for transition or rollback.

#### Keep coverage and attained quality attached to throughput

The [TorchRec README](https://github.com/facebookresearch/dlrm/blob/9bc1bc3602aea22afad3206910cec50f2dbe7364/torchrec_dlrm/README.MD)
reports about 204,800 samples/second with test AUROC 0.8030 for one SGD row,
versus about 925,696 with AUROC 0.7959 for a larger-batch Adagrad row. Other rows
also change the interaction model. These are publisher results with different
workload and quality conditions, not an isolated equal-quality speedup.
Its speed formula multiplies average iterations/second by local batch size and
GPU count. Startup, preprocessing, evaluation and skipped samples need separate
accounting before turning that formula into useful end-to-end throughput.

The two older framework models share a data adapter. Their wrapper compares
stdout without independently establishing successful numeric execution;
matching empty output from two failed commands can satisfy such a comparison.
Caffe2 rejects uneven device batches, while distributed PyTorch skips uneven
rank batches. The materialized TorchRec loader has a conditional small-tail
case where it tries to borrow a full collective batch even when none exists.
These are static source boundaries; no model or test was executed here.

**Proposed acceptance check:** freeze dataset generation, accepted population,
split identity, model, optimizer, precision, batch, device count and versions.
Count every required sample as processed, rejected, missing or duplicated.
Validate successful output against an independent expected result or declared
quality oracle before measuring useful throughput. Include partial final batches,
tiny inputs, all-skipped evaluation and a change in rank count. A faster empty
or narrower result cannot satisfy the unchanged required outcome.

#### Include unfinished work in the recovery footprint

The older PyTorch main model saves selected model/optimizer state, but its visible
resume loop can continue before advancing the epoch counter when loading a
positive saved epoch. Scheduler/RNG/data-generator state is not visibly restored.
The TorchRec example supplies no checkpoint recovery path. These conditional
source findings prevent inferring resume equivalence from a checkpoint filename;
they are not locally observed runtime failures.

A proposed transfer needs the scoped state and progress that reproduce the
required next result: compatible representation, input frontier, pending work,
consumer generation and any relevant scheduler/random state. Compare a bounded
interrupted/resumed case with an independently specified uninterrupted result,
including a partial batch and a generation change. Charge retained old artifacts,
restore copies and replay work. If correctness, quality, completeness, peak
resources or recovery fails, keep the original scoped owner available and report
the transfer unfinished. No RLD service or production adoption was tested here.

## 6. Transfer Map

| Source-domain element | Abstract principle | Transfer target examples |
|----------------------|--------------------|-----------------------------|
| GPU memory wall (compute is fast, data delivery is slow) | The bottleneck is usually data movement, not processing speed | **Database:** Query execution (compute) is fast; disk I/O and network transfer (data movement) are slow. Indexing, caching, and denormalization are "memory wall" solutions. **API latency:** The computation in your endpoint takes 5ms; the database round-trip takes 200ms. Optimizing the computation is wasted effort. **Blockchain:** Smart contract execution (compute) is cheap; on-chain storage reads/writes (data movement) are expensive (SLOAD = 2100 gas). Minimize storage access, not computation. |
| FlashAttention (same computation, less data movement → 2–4x speedup) | The fastest operation is one that doesn't move data; restructure algorithms to maximize data locality | **Batch database writes:** Instead of 1000 individual INSERTs (1000 round-trips), batch into one INSERT with 1000 rows (1 round-trip). Same computation, 1000x less data movement. **Materialized views:** Instead of joining 5 tables per query (moving data at read time), precompute the join (move data at write time). Same result, data movement happens once instead of per-query. **Smart contracts:** Store computed values instead of recomputing from raw state on every call. Trade storage gas for compute gas when the computation is repeated. |
| Roofline model (classify workload as compute-bound or memory-bound before optimizing) | Before optimizing, diagnose the bottleneck — optimizing the wrong resource is waste | **Performance profiling:** Before optimizing application code (compute), check if the bottleneck is database queries, network calls, or file I/O (data movement). `top` showing low CPU and high I/O wait = memory-bound system. **Organizational:** Before optimizing decision-making speed (compute), check if the bottleneck is information gathering (data movement). A leader who decides in 5 minutes but waits 3 days for the data to make the decision is memory-bound. |
| Memory hierarchy (registers → L1 → L2 → HBM, each tier slower but larger) | Design systems with a hierarchy of storage tiers matched to access frequency | **Caching layers:** Hot data in memory (L1), warm data in Redis (L2), cold data in database (HBM), archive in S3 (disk). The art is sizing each tier and choosing eviction policies. **CDN:** Static assets cached at the edge (L1), dynamic assets at regional PoP (L2), origin server (HBM). **DeFi:** Frequently accessed state (current prices, balances) in contract storage. Historical data in events (cheaper, L2). Full history in off-chain indexer (cheapest, HBM). |
| Data layout matching access pattern (coalesced vs. scattered memory access) | Structure data in memory to match how it will be read — misalignment between layout and access pattern destroys effective bandwidth | **Columnar vs. row storage:** Analytical queries (scan one column across many rows) are fast on columnar storage (Parquet, ClickHouse). Transactional queries (read all columns for one row) are fast on row storage (PostgreSQL). Mismatching layout to access pattern wastes bandwidth. **API response shaping:** Return only the fields the client needs (GraphQL, sparse fieldsets), not the entire entity. Over-fetching is data movement waste. |

---

## 7. Failure Modes and Mitigations

| Failure mode | Early warning signal | Mitigation |
|--------------|----------------------|------------|
| Optimizing compute when memory-bound | Adding more CPU/GPU cores doesn't improve throughput; CPU utilization is low but latency is high; profiler shows I/O wait | Use the roofline model: measure arithmetic intensity. If memory-bound, invest in bandwidth (faster storage, caching, batching), not compute. |
| Ignoring the memory hierarchy | All data treated equally regardless of access frequency; no caching layer; every read goes to the slowest tier | Implement tiered storage with promotion/eviction policies. Size each tier based on the working set at that access frequency. |
| Data layout mismatch | Effective bandwidth is 10–100x below theoretical bandwidth; random I/O patterns on sequential storage | Profile access patterns. Restructure data layout to match the dominant access pattern (columnar for scans, row for point lookups). |
| Premature data movement optimization | Optimizing data movement for a workload that is actually compute-bound; adding caching that doesn't improve latency | Always classify the workload first. If the profiler shows high CPU utilization and low I/O wait, the workload is compute-bound and data movement optimization is waste. |

---

## 8. Anti-Patterns

Do **not** use this blueprint when:

- **The workload is genuinely compute-bound.** If arithmetic intensity is high and the processor is the bottleneck, optimizing data movement won't help. Profile first.
- **The data set fits entirely in the fastest memory tier.** If all data is in L1 cache or in-memory, the memory wall doesn't apply to this workload.
- **The system is latency-sensitive for single operations, not throughput-sensitive for batch operations.** The memory wall is most relevant for throughput-oriented workloads. For single-request latency, other factors (network, serialization, lock contention) may dominate.

---

## 9. Bold-Idea Prompts

```text
For our slowest operation: what percentage of time is spent computing vs. moving data (reading from database, network calls, disk I/O)? If > 50% is data movement, we are memory-bound and compute optimization is waste.
```

```text
Apply FlashAttention to our system. Where are we reading the same data from a slow tier repeatedly? Can we restructure the operation to keep data in a fast tier (cache, memory) for the duration of the computation?
```

```text
Map our memory hierarchy. Where is our registers (fastest, smallest), our L1, our L2, our HBM, our disk? Is data placed in the right tier for its access frequency?
```

---

## 10. Example Applications

1. **Database Query Optimization** — A data team discovers that their analytical queries take 30 seconds despite the database server having idle CPU. Profiling reveals the bottleneck is disk I/O: the queries scan 50GB of data stored in row format. The team switches to columnar storage (ClickHouse). The same queries now read only the 2 columns needed (2GB instead of 50GB) — a 25x reduction in data movement. Query time drops to 1.2 seconds. The compute was never the bottleneck.

2. **Smart Contract Gas Optimization** — A DeFi protocol's core function costs 500K gas. Profiling shows that 400K gas (80%) is SLOAD operations (reading from storage). The team restructures: pack related variables into single storage slots (reduce SLOADs from 8 to 3), cache frequently-read values in memory variables within the function, and emit computed values as events instead of storing them. Gas drops to 180K. The "compute" (arithmetic) was never the expensive part.

3. **API Latency Reduction** — A backend endpoint takes 800ms. The team profiles: the business logic (compute) takes 15ms. The remaining 785ms is: 3 database queries (600ms), 2 external API calls (150ms), and response serialization (35ms). The team adds a cache for the most frequent database query (saves 400ms for cache hits), batches the 2 external API calls into parallel requests (saves 75ms), and switches to a binary serialization format (saves 25ms). Total latency drops to 300ms. The compute was already fast.

---

## 11. Summary

The memory wall is the reality that data movement — not computation — is the binding constraint in most systems. GPU compute has grown 45x faster than memory bandwidth over the last decade, meaning that for most real-world workloads, the processor sits idle, waiting for data. The roofline model provides the diagnostic tool: measure arithmetic intensity to determine whether your workload is compute-bound or memory-bound. If memory-bound, faster processing is waste; the improvement must come from reducing data movement (FlashAttention pattern), improving data locality (memory hierarchy design), or restructuring data layout to match access patterns (columnar vs. row). The transferable insight extends far beyond GPUs: in databases, APIs, smart contracts, and organizations, the "compute" (decision-making, business logic, arithmetic) is almost always fast enough — the bottleneck is "data movement" (I/O, network calls, information gathering).
