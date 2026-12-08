# Asynchronous Event-Driven Data Indexing Architecture

## Collector → Processor → Pre-Aggregation Pipeline

> A generalized reference architecture for building scalable, fault-tolerant data indexing systems over append-only event sources (blockchains, message queues, CDC streams, IoT telemetry).

---

## 1. Problem Statement

Any system that must reconstruct live state from high-throughput event streams faces three fundamental tensions:

1. **Ingestion speed vs. decode complexity** — Raw event collection must keep pace with source throughput, but decoding events into domain-meaningful state requires expensive computation (lookups, math, cross-referencing).

2. **Write isolation vs. read unification** — Different event sources have incompatible schemas and failure modes. Combining them in a single table creates blast-radius problems. But downstream consumers need a single, unified read interface.

3. **Query latency vs. data freshness** — Analytical queries over raw timeseries are expensive at scale. Pre-aggregation solves latency but introduces staleness and schema coupling.

The Collector-Processor-Pre-Aggregation (CPP) pipeline resolves all three by physically separating concerns across three asynchronous tiers, each with independent failure domains, scaling characteristics, and operational concerns.

---

## 2. Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                       EVENT SOURCE                                   │
│     (Blockchain, Kafka, CDC Stream, Webhook, IoT Gateway)            │
└───────────────────────┬──────────────────────────────────────────────┘
                        │
           ┌────────────▼────────────┐
           │                         │
     ┌─────▼──────┐          ┌──────▼──────┐
     │ Collector A │          │ Collector B │        TIER 1: COLLECTION
     │ (Source α)  │          │ (Source β)  │        ─ Raw event capture
     └─────┬──────┘          └──────┬──────┘        ─ Zero decode logic
           │                        │               ─ Append-only writes
           │  INSERT raw            │  INSERT raw
           ▼                        ▼
     ┌────────────┐          ┌────────────┐
     │ raw_events │          │ raw_events │         MEMPOOL LAYER
     │   (α)      │          │   (β)      │         ─ Physically isolated
     └─────┬──────┘          └──────┬──────┘        ─ Source-specific schemas
           │                        │
     ┌─────▼──────┐          ┌──────▼──────┐
     │ Processor A │          │ Processor B │       TIER 2: PROCESSING
     │ (Decode α)  │          │ (Decode β)  │       ─ Stateful decode
     └─────┬──────┘          └──────┬──────┘       ─ Domain math
           │                        │               ─ Write to isolated tables
           │  INSERT decoded        │  INSERT decoded
           ▼                        ▼
     ┌────────────┐          ┌────────────┐
     │ timeseries │          │ timeseries │         PROTOCOL-ISOLATED
     │   (α)      │          │   (β)      │         SERVING TABLES
     └─────┬──────┘          └──────┬──────┘
           │                        │
           │  Mirror / Merge        │
           └────────┬───────────────┘
                    ▼
           ┌────────────────┐
           │   canonical    │                       CANONICAL TABLE
           │  serving_table │                       ─ Unified read layer
           └───────┬────────┘
                   │
          ┌────────▼─────────┐
          │  Materialized    │                      TIER 3: PRE-AGGREGATION
          │  Views / Rollups │                      ─ Hourly, daily, weekly
          └────────┬─────────┘                      ─ AggregatingMergeTree
                   │                                  or equivalent
                   ▼
          ┌────────────────┐
          │   API / Query  │                        SERVING LAYER
          │    Layer       │                        ─ GraphQL / REST
          └────────────────┘                        ─ Reads only from
                                                      pre-agg + canonical
```

---

## 3. Tier 1: Collection

### Responsibility
Capture raw events from external sources and persist them with zero transformation. The collector is a **dumb pipe** — it knows how to authenticate, paginate, and write, but never interprets the data.

### Design Principles

**3.1 Raw-In, Raw-Out**

The collector writes the exact bytes received from the source. No field renaming, no type casting, no filtering. This preserves the ability to replay and reprocess from the raw layer if decoder logic changes.

```
Raw Event Schema (generalized):
─────────────────────────────────
  sequence_id     UInt64          # Monotonic ordering key (block number, offset, sequence)
  source_timestamp DateTime      # Timestamp from the source, not ingestion time
  event_type      String          # Source-native event classifier
  payload         String/Bytes    # Raw event data (hex, JSON, protobuf)
  metadata_1..N   Nullable(*)     # Source-specific indexed fields (topics, keys, partitions)
```

**3.2 Idempotent Writes**

Collectors must be safely re-runnable under a declared source identity and replay contract. Eventual replacement or summation alone does not prove duplicate-safe hot reads or derived totals. Verify repeated accepted identities through every triggered projection before relying on cursor replay.

**3.3 Cursor Tracking**

Maintain a persistent cursor per source in a separate state table:

```
collector_state:
  source_id              String     # Unique source identifier
  last_collected_seq     UInt64     # Last successfully persisted sequence ID
  source_head_seq        UInt64     # Latest known sequence at the source
  updated_at             DateTime
```

The gap between `last_collected_seq` and `source_head_seq` is the **collector lag** — a primary health metric.

**3.4 Confirmation Depth**

For sources with reorg risk (blockchains) or eventual consistency (distributed logs), apply a confirmation buffer:

```
effective_head = source_head - CONFIRMATION_DEPTH
```

This sacrifices latency (typically 15–60 seconds) for correctness.

**3.5 Batch Sizing**

Bound each source's batch by rows, bytes and elapsed time, including concurrent
flushes and retained retry buffers. A row limit alone cannot bound memory when
event sizes vary. Measure part pressure and source-to-consumer age alongside
buffer usage. Crash loss depends on acknowledgement, durable publication and
replay coverage; it is not automatically limited to one batch.

### Failure Modes & Mitigations

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Source API timeout | Collection pauses | Exponential backoff + client rotation |
| Duplicate delivery | Phantom events or inflated projections | Identity-based acceptance/replay handling, verified through derived totals |
| Source reorg | Stale events | Confirmation depth buffer |
| Collector crash | Gap in raw data | Cursor-based recovery from last checkpoint |
| Storage full | Write rejection | Part count monitoring + TTL policies |

---

### Source evidence: receipt, durability and derived lookup coverage differ

ClickHouse's [historical traces account](https://clickhouse.com/blog/storing-traces-and-spans-open-telemetry-in-clickhouse)
reports SDK acknowledgement at collector receipt while in-memory batches can
still be lost. Its async-insert example disables waiting for flush. The full
primary text and six static figures are read; two animations and cited technical
documents remain unread. These are historical source limitations, with no local
runtime qualification.

**Proposed delivery check:** declare what each acknowledgement covers, where
replay survives a crash and when the durable cursor can advance. Bound queued and
in-flight bytes, retries and age together with batch size. Test a crash after
receipt but before publication; compare accepted source identities with durable
rows and the real consumer. Do not add a queue until the existing owner cannot
meet the required loss and recovery bounds.

The source's trace-time lookup is derived per inserted block, so repeated trace
IDs need min/max reconciliation across all blocks. **Proposed coverage check:**
a derived time bound must cover late spans and compatible retention before it
can restrict a base-table lookup. A service filter changes a complete trace into
a service subset. Preserve that scope. The source reports only moderate lookup
gains and untested attribute indices; neither justifies a universal optimization.
Its prose says sorting is right-to-left while describing leading-key benefits;
retain the discrepancy and verify the actual key semantics independently.

LinkedIn's [Espresso migration account](https://www.linkedin.com/blog/engineering/open-source/espresso-new-netty-framework)
and all seventeen technical figures separate async networking from a synchronous
JDBC store and move transient buffers into a direct-memory pool. **Proposed
transfer:** make buffer ownership and release explicit across callbacks, failure
and cancellation. Observe pooled bytes, active allocations, heap, process memory
and queue age together; reduced GC alone does not prove lower total memory or
absence of leaks. Compare capacity only within the same latency/error gates and
payload distribution. The source combines several interventions and finds
load-dependent gains; its roughly 40 KB sweet spot is not a universal batch size.
No local network, allocation, crash or load test was performed.

The fully read current [Collector configuration](https://opentelemetry.io/docs/collector/configuration/),
[traces overview](https://opentelemetry.io/docs/concepts/signals/traces/) and
[Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/) refine these
boundaries. Defining a component does not enable it; the service pipelines do,
and a processor referenced by several pipelines gets separate instances.
**Proposed check:** inspect the resolved graph, processor order and actual
instance count before budgeting buffers or claiming a configured control runs.

The overview describes Unset as successful, while the normative API defines it
as the default status. IsRecording means captured data, potentially only in
memory, and does not imply sampling or export. End does not end child spans or
remove the span from its context; custom event timestamps can lie outside the
span interval. **Proposed transfer:** preserve recording, span end, status,
durable export and complete consumer coverage as separate facts. Ok can override
Error under the API's rules, so a trace status is not an independent business
success oracle. Test the required operation at its real owner. The three
documents were read in full, including 43 examples and 3 tables; no SDK, Collector,
certificate command or configuration change was executed. Their current revision
does not establish compatibility with the older article's exporter.

The full pinned [batch-processor README](https://github.com/open-telemetry/opentelemetry-collector/blob/5d7b6a5267d340b2fef2ed87f4c879b3c6ea0ab4/processor/batchprocessor/README.md)
distinguishes a flush trigger from a maximum batch size. Metadata combinations
create additional process-lifetime batchers. **Proposed bound:** account for
pipeline instances times metadata groups, plus queued and in-flight bytes,
rather than treating one row threshold as the memory ceiling.

The pinned [ClickHouse exporter README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/4e192489e4aea756678cb4e46677afba29cfde42/exporter/clickhouseexporter/README.md)
recommends batching inside the sending queue and optional persistent storage.
Keep this current guidance separate from the historical collector setup.
**Proposed check:** verify queue units, overflow behavior, storage ownership,
retries, duplicate handling and the actual durability acknowledgement together.
Its text gives conflicting batch-sizer defaults and says schema-managed mode
sends only INSERTs while also describing startup DESC TABLE. Resolve effective
behavior before assigning capacity or database permissions; these docs alone
are not a runtime proof or an instruction to migrate.

The pinned [load-balancing README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/4e192489e4aea756678cb4e46677afba29cfde42/exporter/loadbalancingexporter/README.md)
makes affinity depend on routing keys and the exact endpoint set, with eventual
discovery and separate outer/per-endpoint retry layers. It does not observe
backend load. **Proposed transfer:** retain routing generation and state locality
through membership changes; bound every queue and retry layer. Test a backend
replacement, stale discovery, a hot key, and retries after membership changes.
Do not equate deterministic routing with healthy capacity or complete traces.
Its example declares file_storage/otc but enables file_storage, and its resource
routing support descriptions differ; preserve those unresolved source details.

The two fully read [EXPLAIN](https://gist.github.com/gingerwizard/8749e42fbe51509a4bea33017fdd4b4f)
and [dashboard query](https://gist.github.com/gingerwizard/dbc250063933d76462faf117b4d56b9a)
files reinforce a consumer check: a pruning plan is not measured latency or
result parity. The dashboard sums nested span durations, which can overlap,
and counts errors per time bucket without a request denominator. Name these
measures explicitly before using them as elapsed trace time or an error fraction.
All five exact documents, examples and tables were read; no surrounding
repository, query, SDK or deployment was executed.

The exact [historical Helm values](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/185ac3ab0b3b8c83de5f6b0fa14bc6eea2607d1e/charts/opentelemetry-demo/values.yaml)
and the article's [modified values](https://gist.github.com/gingerwizard/f63c1c809d895937fa5929ab6c7c654d/2bf0268107c7e73d0b71f57eb1b82ac4be6deff7)
show a concrete configuration boundary: the modified traces pipeline names only
batch, removing memory_limiter and spanmetrics from that pipeline's explicit
list while retaining the container memory limit. Its row setting is still a
flush trigger, and the file alone does not prove the final chart rendering.

The observed [current values](https://github.com/open-telemetry/opentelemetry-helm-charts/blob/499dfb9c4540cc12e84fdf4da8219dae73c19f6d/charts/opentelemetry-demo/values.yaml)
use a DaemonSet and a different pipeline, whereas the old values use a Deployment.
**Proposed transfer:** pin the values, chart dependencies, image, overrides and
mounted configuration as one effective configuration before estimating instance
count, memory, delivery or compatibility. Multiply per-instance bounds by the
actual topology. A declared component or container limit does not establish its
participation, retained delivery state or successful consumer behavior.

The observed [Compose file](https://github.com/ClickHouse/opentelemetry-demo/blob/d658416d6b36381126eba4416877b6518c320921/docker-compose.yml)
now describes a different telemetry stack; its Collector loads multiple config
paths, including image content and an environment-selected mount. A data volume
alone does not prove a persistent sending queue is enabled. Two article-linked
Collector config files return 404. Keep that missing evidence explicit rather
than borrowing current defaults to reconstruct a historical deployment. These
four bounded files were read in full; no Helm render, service or command ran.

The historical [tail-sampling account](https://opentelemetry.io/blog/2022/tail-sampling/)
and all four diagrams were read in full. Its pictures show a decision after
trace completion, while its limitations explain that a wait window can miss
late spans. **Proposed transfer:** a timer is a bounded observation window, not
proof of complete membership. Qualify retained traces by late arrivals, memory
evictions and routing changes; a policy cannot recover spans never received.

The source combines error retention with a random sample of other traces and
warns that incident spikes can increase export cost. Bound admission bytes,
decision-state memory and export capacity separately. Preserve policy version,
population and inclusion probability when estimating population metrics; one
global sampling percentage does not describe an error-biased mixture. Prefer a
separate unsampled metric owner for authoritative counts and rates. This is a
proposed measurement boundary, not proof that reweighting recovers every
percentile or missing trace. Treat its 2022 component-status claims as historical.

The fully read [cache-diagnosis scenario](https://opentelemetry.io/docs/demo/feature-flags/recommendation-cache/)
and three screenshots connect service metrics to a slow leaf operation using
request-level cache-hit and product-count attributes. The pictured request has
caching enabled but a cache miss; an enabled flag does not prove reuse. Its error
chart stays flat while tail latency rises. **Proposed transfer:** carry cache
outcome, work cardinality and owning operation into the trace, then compare hit
and miss cohorts under the same workload and revision. A successful response or
flat error chart does not establish bounded work or retained memory.

The source calls this a contrived scenario. Its screenshots support inspection
and a diagnosis hypothesis; they do not independently prove a production memory
leak, its cause or a verified repair. Preserve source-authored clipping and
truncated labels rather than inferring hidden results. No feature flag, workload,
dashboard query or service was activated during this reading.

The fully read [OTLP1.11.1 specification](https://opentelemetry.io/docs/specs/otlp/)
and five protocol diagrams make the acknowledgement boundary explicit: delivery
is between one client/server pair; multi-hop end-to-end delivery is outside its
guarantee. A success means server acceptance, including possible success for an
empty request. A lost acknowledgement followed by retransmission can duplicate
data. **Proposed receipt contract:** preserve accepted identities, signal,
destination, attempt and downstream durability separately; test disconnection
after acceptance and before the acknowledgement reaches the sender.

For OTLP/HTTP, both full and partial acceptance can return HTTP200. Inspect the
typed response, rejected counts and populated partial_success field: a warning
may carry zero rejections, and a partial-success response must not trigger retry
of the whole request. Error retryability depends on transport and details;
RESOURCE_EXHAUSTED without recoverable RetryInfo is not ordinary backpressure.
The specification also permits an unspecified acceptance outcome if a required
response cannot fit its limit. Preserve that uncertainty and reconcile at the
owning destination rather than assuming either zero accepted rows or safe replay.

The protocol bounds request and response sizes before compression at the sender
and after decompression at the receiver. Wire bytes alone cannot bound memory.
Its concurrency/roundtrip throughput equation is a capacity model, not a measured
speedup. **Proposed budget:** include decoded in-flight bytes, bounded retries,
queue age and per-destination progress. The source recommends independent
destination queues referencing shared immutable data. Slow destinations still
retain those shared payloads; count distinct retained bytes and reference
lifetimes as well as queue entries before choosing fanout or retirement limits.
These recommendations do not justify adding a queue without a demonstrated need.

The complete current [demo architecture](https://opentelemetry.io/docs/demo/architecture/)
includes three authored Mermaid definitions, all read as source diagrams.
It separates application calls, asynchronous Kafka consumers, telemetry export
and an OpAMP status path. A Collector reporting health, version or effective
configuration does not prove complete application instrumentation, every target's
accepted data, backend durability or the Grafana consumer result. Bind the actual
resolved topology and output frontiers to the deployment revision. The current
demo differs from the article's older stack; no SDK, load generator, Collector,
transport call, retry or live consumer was activated here.

The full current [custom-Collector guide](https://opentelemetry.io/docs/collector/extend/ocb/)
separates the compiled component set from the runtime pipeline: its binary
includes Batch and OTLP export, while its minimal runtime example exports only
to Debug. **Proposed capability check:** bind builder manifest, component
revisions, binary/container identity and effective runtime configuration together.
An included module is not an enabled control. The example's component families
also use different version number series; qualify compatibility rather than
requiring identical numbers or treating a mutable base-image tag as a build pin.

The complete [Docker](https://opentelemetry.io/docs/demo/docker-deployment/) and
[Kubernetes](https://opentelemetry.io/docs/demo/kubernetes-deployment/) deployment
guides make run mode and ordered configuration layers part of that same graph.
Objects merge but arrays replace: overriding exporters can remove a backend or
a required traces-to-metrics connector. Preserve required edges and verify each
signal's real destination after resolving all layers. The guides use different
component IDs; copying names between revisions is not a compatibility check.

A working store also does not prove browser spans reach an externally accessible
collector route. Check browser, service and backend populations separately.
Full versus minimal demo modes change service and resource populations; compare
like-for-like workloads before assigning a gain. The sources distinguish
telemetry sanity tests from frontend tests. Their commands and prerequisite
figures are examples, not local tests or a reason to launch the demo.

The complete current [load-generator document](https://opentelemetry.io/docs/demo/services/load-generator/)
separates propagated baggage from the telemetry attributes used for filtering.
Each service must copy the synthetic marker onto its own spans/logs, and the
example services use different attribute names. **Proposed cohort contract:**
carry an explicit test/run identity through the request path and reconcile its
materialized marker at each required telemetry consumer before comparing real
and synthetic traffic. A baggage entry alone is not proof of queryable labeling.

The example attaches user-session baggage outside a span's context manager so
that ending one span does not detach the session marker. Test context lifetime,
concurrent sessions and every participating service against the expected cohort.
Automatic Requests/URLLib3 spans and manual user-action spans also describe
different operations: span counts are not independent user-request counts.
System metrics in this page belong to the load-generator process, not the
system being tested. Keep those populations and work owners explicit.
These are source-backed mechanisms and proposed checks; no load generator,
instrumentation, SDK context mutation or benchmark was executed here.

The complete current [Grafana trace-panel](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/traces/)
and [Explore trace](https://grafana.com/docs/grafana/latest/visualizations/explore/trace-integration/)
documents, including their 24 static figures, distinguish a selected trace,
matched spans, the visible time range and linked signals. **Proposed coverage
check:** preserve trace/span identity, backend query scope, source coverage,
display filters and viewport separately. “Show all spans” removes a display
filter; it cannot restore spans never captured or retained by the source.
An expanded panel or a screenshot showing 35 spans does not prove every span
exists, is visible, or belongs to an independently complete source population.

A span-to-logs/profiles button expresses a configured correlation. Verify the
expanded destination query, selected resource, time bounds and returned identities
at that consumer. A link appearing or opening does not establish that the
intended records were retrieved. Resource attributes describe an emitting
resource, not necessarily every service participating in the same trace.
Preserve scope rather than copying a trace-wide interpretation from broad prose.

Trace-relative event offsets, span durations, epoch timestamps and profile
sample weights have different origins and units. Name the query's denominator
before comparing service-graph rates, error rates and per-trace timing. A node
graph screenshot contains negative self-time labels; their cause is not
established here. Do not silently clamp them or invent a diagnosis. Compare the
declared calculation, overlap and clock assumptions with underlying facts.

The critical-path highlight is a derived view of recorded spans. It can guide
investigation, but it does not prove an unmeasured intervention will reduce total
latency or account for uninstrumented waits. Preserve the selected trace and
workload when testing the hypothesis. The pages mix current prose with historical
screenshots and data-source-specific capabilities. No Grafana query, correlation,
profile workload or live performance experiment was executed.

The full [third-party client directory](https://clickhouse.com/docs/integrations/language-clients/third-party/client-libraries)
explicitly disclaims publisher maintenance and extensive quality testing for its
list. A directory entry is discovery evidence, not qualification of current
maintenance, transport features or the local adapter. **Proposed client check:**
pin the actual library revision and verify encoding, batching, acknowledgement,
error handling and retry behavior against the required storage/consumer contract.
No listed repository or dependency was inspected or installed.

### Source evidence: tags and acknowledgements determine collector pressure

The full body and seven static figures across ClickHouse's
[time-series article](https://clickhouse.com/blog/working-with-time-series-data-and-functions-ClickHouse)
and [log-ingestion article](https://clickhouse.com/blog/storing-log-data-in-clickhouse-fluent-bit-vector-open-telemetry)
were read, along with the complete dashboard-import animation.
The agent maturity and compatibility matrix describe January 2023, not the
currently deployed ecosystem. The directly cited [OpenTelemetry demo entry](https://opentelemetry.io/ecosystem/demo/)
is an integration-example description, not a production capacity or durability
qualification; its entire repository was not inspected.

In the logs example, Fluent Bit flushes chunks independently by tag, including
container-derived tags. A larger nominal batch interval can still produce many
small destination writes or synchronized bursts as tag/agent count grows.
**Proposed capacity check:** freeze active tags, agents, flush schedules and
destination grouping, then account for inserts/parts, merge capacity, source CPU,
buffer retention, recovery replay and freshness separately. Adding a gateway
moves enrichment and batching work; one gateway replica is also a distinct
failure/capacity boundary. The article did not benchmark agent resource overhead.

The article ties the agent's file-offset advance to the output acknowledgement.
Buffer acceptance and committed destination parts are different boundaries.
**Proposed failure check:** pin effective acknowledgement settings, including
resolved defaults, then interrupt the buffer/destination around acknowledgement
and compare accepted identities, offset position, published rows and replay.
An omitted wait_for_async_insert parameter does not independently establish its
effective value across versions. Retain source replay until that boundary passes.

A mixed agent/gateway pair can change field names, precision and attributes
even when it shares a transport protocol. Pre-created destination schemas and
skip-unknown-fields behavior can silently discard enrichment fields. Qualify
the exact pair/version/configuration and required values at the final consumer.
The source's Vector DDL and displayed row even differ on a node-label field;
a successful sample SELECT is not complete schema or delivery proof.

### Source evidence: a sink's health check and retry classifier have narrow scope

The directly cited [Vector ClickHouse HTTP sink file](https://github.com/vectordotdev/vector/blob/21d39317fb3268e5e26c81fdac41d9664e729251/src/sinks/clickhouse/http_sink.rs)
was read in full at its article-pinned revision. Its encoder transforms each log,
serializes JSON and appends a newline; the request selects JSONEachRow with nested
JSON import and optional skip-unknown-fields settings. Preserve the transformed
payload, parser settings and destination schema together when comparing results.

Its health check sends SELECT 1 and contains a TODO about table existence.
HTTP200 on that check does not establish the configured destination, required
write permissions, payload acceptance or publication. The retry logic also
distinguishes particular error-body prefixes for incorrect data/type mismatch
inside HTTP500 responses. **Proposed failure check:** distinguish transport,
schema rejection, retryable server failure and accepted-but-unconfirmed delivery;
test actual response formatting and retry behavior at the deployed version.

Batch buffering, request controls and generic retry logic are delegated outside
this exact file. Reading it supplies no complete retry/backoff, durable spool,
deduplication or exactly-once proof. Preserve ambiguous accepted identities for
reconciliation before replay. The URI builder's simple endpoint assumptions and
quoted-table tests likewise do not qualify every endpoint/query/identifier form.
No source tests, HTTP probes or local sink changes were executed.

The complete current [Vector sink reference](https://vector.dev/docs/reference/configuration/sinks/clickhouse/)
and its buffer/batch diagram keep buffering and batching inside each sink.
Its end-to-end acknowledgement contract can still wait for all connected sinks,
so separate buffers do not establish independent source progress. Batch byte
limits describe uncompressed events before serialization/compression. Keep event
memory, encoded/wire bytes, request concurrency and retained backlog separate.

The reference describes disk synchronization every 500ms, memory/disk choices,
block versus drop-newest policies and timeouts that can orphan accepted requests.
**Proposed delivery oracle:** reconcile accepted, synchronized, sent, published,
discarded and replayed identities through a crash or timeout. Bound cumulative
retry time/attempts separately from maximum inter-retry delay. A practically huge
retry-count default is not a bounded recovery plan. Current generic retry prose
also does not supersede the older pinned file's error-body special cases.

The full current [Fluent Bit HTTP](https://docs.fluentbit.io/manual/data-pipeline/outputs/http)
and [buffering](https://docs.fluentbit.io/manual/data-pipeline/buffering) chapters
required their advertised Markdown: captured HTML omits all literal examples
and an authored pipeline diagram. The HTTP body_key option changes fanout to
one request per record. A shared batch/chunk setting therefore does not bound
outbound request count. Receiver-side URI/tag/header rewriting and timestamp
serialization also belong in the final routing and value contract.

Buffering modes make different loss choices: memory ring mode discards oldest
chunks, memory-only mode can pause, and a filesystem output queue can also discard
oldest chunks when its configured size is reached. Corrupt chunks can be discarded.
An empty queue cannot distinguish successful delivery from loss. Preserve discard
counts/reasons and expected source coverage; bound memory, filesystem bytes and
each output's logical queue separately. Backpressure moves retention needs to the
edge and does not prove every upstream producer can pause without losing data.

The current rate gate combines byte/record limits with resume hysteresis and is
documented for Fluent Bit5.1+. It is not evidence that the read2.0.8 example has
that capability. All these are source-backed proposed checks, not a local crash,
throughput or delivery qualification; no example, API request or source-suggested
agent-query command was executed.

The complete bounded [Vector deployment chapter](https://vector.dev/docs/setup/going-to-prod/architecting/)
and its twelve diagrams separate raw archival delivery from processed analysis.
The source suggests large compressed archive batches, smaller low-latency analysis
batches and per-destination buffers. Treat these as purpose-dependent examples,
not universally safe settings. The diagram also sends two disk buffers to one
block-storage disk: separate logical queues can retain a common durability fault.

The chapter recommends both edge load shedding under backpressure and archiving
all raw data. These do not establish a lossless contract together. **Proposed
oracle:** assign an identity before sampling or transformation; reconcile source
acceptance, edge discard, durable spool, archive publication and analysis
publication separately. Decide which destinations gate acknowledgement. A sampled
analysis view cannot certify raw archive completeness; an archived event can
still be absent from the current analysis view. Large archival batch delays must
also fit producer timeouts, edge retention, recovery capacity and acknowledgement
coupling. Test disk-full, archive outage, analysis outage and restart boundaries.

Physical distribution is not fault independence. The diagrams combine node-local
agents, zone-local load balancers and remote aggregators with DNS/service discovery
and a central configuration plane. Name the shared disk, registry, load balancer,
credentials and configuration failure domains; verify remaining capacity and
source coverage after each required fault. A leaderless diagram or a rapid
forwarding arrow is not evidence of that behavior. These checks remain proposals;
no local durability, failover, throughput or comparative-agent result is claimed.

The full current [Fluent Bit routing chapter](https://docs.fluentbit.io/manual/data-pipeline/router)
separates tag routing of chunks from conditional routing of individual records.
Unmatched tags can delete data; one input record can also fan out to several
outputs. Reconcile expected identities and bytes per required destination, plus
unmatched/discarded and retained records. Summing routing counters can double-count
fanout and does not prove destination acceptance or durable publication.

A parsed configuration is not a supported data path. The captured chapter says
conditional routing is available from4.2 with YAML, but metrics/traces conditions
evaluate false and any evaluates only logs. It also lists per_record_routing as
false by default while examples describe per-record behavior without setting it.
**Proposed gate:** qualify exact version, syntax, enabled mode and signal type
with positive/negative/missing-field and overlapping/default-route cases before
claiming coverage. No configuration or local metrics endpoint was executed.

The full [pipeline](https://docs.fluentbit.io/manual/concepts/data-pipeline) and
[parser](https://docs.fluentbit.io/manual/data-pipeline/parsers) pages also disagree
on operation order: the overview diagram puts processors before the parser, while
the parser text says parsing precedes processors and filters. The pages differ
between the prose key parsers and literal example parser. Preserve these as source
ambiguities; derive the actual versioned plugin execution and configuration
contract before moving a transformation. Current replacement pages do not recover
the six historical concept URLs that returned404 in this pass.

The full [Fluent Bit architecture article](https://fluentbit.io/blog/2020/12/03/common-architecture-patterns-with-fluentd-and-fluent-bit/)
and its three diagrams move processing and backend configuration from many edge
forwarders to an independently scaled aggregator tier. Direct sidecars remove that
tier but put backpressure and fleet-wide configuration at the edge. Syslog
collection adds a different input protocol and black-box producer diagnosis.
These are resource and ownership tradeoffs, not measured throughput or delivery
wins. Name the actual transport, acceptance boundary, edge retention and shared
load-balancer dependency before carrying a topology into another system.

The complete served [version1.3 configuration chapter](https://docs.fluentbit.io/manual/1.3/configuration/file#config_section)
defines Flush in seconds, with default5. That timer alone does not bound accepted
record age or remote publication latency: retained queues, retries, scheduling and
destination availability still matter. The versioned redirect preserves the cited
Service anchor; modern5.1 settings do not follow from that historical contract.

The complete [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
and [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) chapters make a
controller's desired placement distinct from useful collection. A DaemonSet
targets eligible nodes; label/affinity changes alter that population, and automatic
tolerations can place agents on unhealthy or pressured nodes. **Proposed coverage
oracle:** freeze the expected source/node set and compare agent incarnation,
source offsets, last accepted events and destination publication for each member.
A scheduled or ready Pod alone cannot establish that every required source is read.

The complete [labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
and [annotations](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)
chapters distinguish selectable, non-unique grouping from arbitrary metadata.
Negative label selectors can include objects where the key is absent; an empty
selector's meaning depends on its owner. Test missing keys and controller-selector
overlap before declaring tenant or source isolation. An annotation containing a
revision, checkpoint or owner name is mutable metadata, not verified publication,
authorization or recovery evidence. Bound annotation keys and values as well as
their total encoded size; the captured API limit is256KiB per object.

The full [resource-management chapter](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
distinguishes requests used for placement from enforced limits and actual usage.
Budget against allocatable node resources, admitted defaults and all co-located
containers. Include tmpfs files in memory, rather than assuming they consume the
ephemeral-disk budget or are reclaimed by language garbage collection. CPU
throttling, reactive OOM handling, backlog bytes and time-to-drain require separate
observations. Unit spelling also changes meaning: memory m is millibytes, Mi is
mebibytes. These source contracts need exact runtime/version qualification; no
cluster probe, load test or resource mutation was performed.

The full pinned [Fluent Forward receiver README](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/4be375e49b4d0b46733447f58e1e7a3e731ae576/receiver/fluentforwardreceiver/README.md)
is a component-specific contract: beta logs support, chunk-option acknowledgements,
no TLS or Forward handshake support, and UDP heartbeat echoes alongside TCP.
An acknowledgement or heartbeat is not archive publication. A platform-wide
claim of logs/metrics/traces or TLS support does not qualify this receiver, signal,
transport or binary distribution. Test the exact client/receiver capabilities and
pipeline activation; merely declaring an endpoint does not activate a path.

Its conversion contract moves tags to fluent.tag and the event timestamp to the
log timestamp. If message and log both exist, whichever appears last in the
message stream supplies the body. Unsigned integers above the signed64 range
become strings; bytes become strings, nil becomes an empty attribute, and unknown
types use a string representation. **Proposed parity oracle:** preserve field
order and typed values through the actual encoder/receiver/consumer path, including
both body fields, boundary integers, binary data, nested containers and empty values.
Key sorting, successful decoding or unchanged field names cannot prove parity.
These current README claims were read, not tested against a local receiver.

The full served [Kubernetes attributes package reference](https://pkg.go.dev/github.com/open-telemetry/opentelemetry-collector-contrib/processor/k8sattributesprocessor@v1.2.0)
shows enrichment as a stateful temporal join, even though its cache is described
as rebuildable. Connection-IP association loses original-producer meaning across
a proxy/gateway and must run before components that remove connection context.
Pod names and IPs can be reused; a multi-container or restarted Pod needs the
appropriate container identity/restart context. **Proposed oracle:** test delayed
events after deletion, IP reuse, restart and cache rebuild against known Pod UIDs
and event-time ownership. Current API state alone cannot recover every historical
join; unavailable metadata must stay distinguishable from a confirmed attribution.

Startup readiness can precede cache synchronization by default. Waiting for
metadata trades unenriched early data for blocked/failed startup under the bounded
sync timeout. A deletion grace window retains late-event metadata only while the
cache still has it. Keep startup readiness, watch continuity, cache population and
enrichment coverage separate. The page's association prose and example comments
also differ on fallback when a present source attribute finds no Pod; qualify that
case before assuming a later UID rule rescues a stale IP.

Per-node/namespace filtering and explicit field extraction bound both memory and
API work. Some requested owner UIDs or labels activate additional informers and
RBAC dependencies; extra gateway replicas duplicate those caches and watches.
Name resource count, cached bytes, churn, periodic reprocessing, API QPS/burst and
per-event lookup work. Disabling a full-cache resync is a proposed efficiency
choice only after watch/reconnect correctness and the required coverage are
qualified. A name inferred from an owner's naming convention is a heuristic,
with documented truncation cases; API-resolved identity adds dependencies and cost.
The complete page was read at served modulev1.2.0, explicitly marked not latest;
none of these checks was executed against a cluster.

The full public [Fluent Bit crash thread](https://github.com/fluent/fluent-bit/issues/6512)
contains different outcomes under the same product/version label, different
coroutine stack sizes in the captured logs, and later crash reports after closure.
A smaller batch worked for one participant; a later report still failed with an
explicit smaller batch. Treat these as historical reports, not a measured cause
or universal fix. **Proposed reproduction contract:** pin exact binary, target
architecture/emulation, effective configuration, signal mix, payload shape, stack,
batch bytes/count and destination evidence. Preserve initial parser warnings that
may mean the intended test payload was replaced before the failing path ran.

Separate a changed symptom from a repaired invariant. Exercise empty, partial and
full batches, nested/binary/large values, mixed signals and error/retry paths against
accepted/decoded/published identities. A successful HTTP trace, one clean run or
a closed issue does not establish those branches or current deployment correctness.
No issue-supplied SQL, Docker command, configuration or reproduction was executed.

The full historical [input PR](https://github.com/fluent/fluent-bit/pull/5928),
its complete diff and the [exact head input handler](https://github.com/fluent/fluent-bit/blob/479b012706c9cedf5d186780096aa9588ea6dd0e/plugins/in_opentelemetry/opentelemetry_prot.c)
make parser-to-acknowledgement coupling explicit. In this revision, the logs path
calls append after decoding without gating it on the decoder result; the handler
then requests its configured success response before returning that result.
**Proposed acceptance oracle:** malformed, unsupported and late-failing records
must follow a declared atomic or partial-acceptance contract, with publication and
retry identities reconciled. An error return after requesting success cannot
substitute for that contract. No historical handler was compiled or executed.

The same file maps log bodies into local records with collection-time timestamps;
the shown conversion does not preserve every OTLP resource/scope/log field.
Its integer helper accepts C int before writing MessagePack int64, and the JSON
path uses fixed token storage and positional extraction. Qualify intermediate
widths, field order, nesting, missing content types, empty arrays and late decode
failures. A 64-bit output label or support for both JSON and protobuf is not
semantic parity. These are observations of an old source revision, not findings
about a current binary or an asserted cause of the separately read crash reports.

The complete [output PR diff](https://github.com/fluent/fluent-bit/pull/5747)
shows fixed-count arrays on the coroutine stack and conversion to a JSON string
body. Count limits do not bound stack bytes, encoded payload bytes or retained
allocations. Its unsigned remaining-count check also permits a zero-record final
flush. **Proposed workload:**0,1,N,N+1 and exact-multiple batches; large bodies;
mixed/interleaved signals; and a failure after an earlier batch was accepted.
Reconcile any replayed accepted prefix at the destination. Bind signal/type to
the queued chunk's identity rather than infer it from mutable instance state.
The historical patch and generated descriptors were read in full; runtime memory,
failure behavior and end-to-end delivery remain unmeasured.

The complete bounded [OTEL-to-Vector entry README](https://github.com/ClickHouse/examples/tree/5a510a4327bca58fd7d610e88e57e590c1c1e12d/blog-examples/building-an-o11y-solution/otel_to_vector)
shows sender retries and checkpoints alongside a receiver with acknowledgements
disabled. **Proposed transfer:** specify what each checkpoint, queue and response
actually commits, then reconcile stable event identities at the final destination
under receiver outage and sender restart. A retry setting and source checkpoint
cannot establish downstream durable publication.

The six related entry READMEs also preserve unsuccessful and inconsistent examples:
two directions are explicitly under development with historical crash traces;
the Fluent Bit-to-Vector example creates a table in default but checks vector;
several download literals point to a different repository path. Qualify chart and
binary revisions, expanded manifests, exact schema and producer/consumer endpoints
before treating an example as an executable recipe. Full document reading is
separate from a verified deployment. No chart, command or source SQL was executed.

The fully read text of [LinkedIn's data-access article](https://www.linkedin.com/blog/engineering/archive/stream-processing-hard-problems-part-ii-data-access)
separates partition ownership from data placement. A local read/write cache assumes
one writer for each exclusive key set; negative caching also protects the remote
owner from repeated absent-key reads. Cold restarts can shift the saved hot-path
work into a database overload. Co-partitioned adjunct state requires both matching
keys and matching partition assignments. **Proposed transfer:** budget steady-state
access, cache refill, task relocation and full reseeding separately; fence ownership
during moves and checkpoint only fully processed input. Its2016 benchmark and
framework comparisons do not establish current universal local-versus-remote gains.
Technical diagrams and cited documents remain separate unfinished reading.

The fully read [Slack logging article text](https://slack.engineering/creating-a-react-analytics-logging-library-2/)
shows a concrete value-loss boundary: its illustrative if(propValue) drops valid
zero, false and empty-string fields before shaping the payload. Its console.log
and live viewer record attempts, not durable warehouse delivery. **Proposed oracle:**
preserve missing versus valid falsy values, reconcile emitted and persisted event
identities, and bound the viewer's shared event history. Source productivity claims
and unread animations do not establish those guarantees; no example was executed.

The fully read text of [Shopify's memory-leak investigation](https://shopify.engineering/17488512-most-memory-leaks-are-good)
distinguishes bounded, long-lived state from allocations that accumulate per work
unit. A healthy-path Ruby heap dump did not reproduce or identify the native client
leak triggered by memcached failure; heavy profiling also changed response cost.
**Proposed oracle:** reproduce the relevant failure and measure managed heap,
native allocations, RSS, retained queues and observer overhead separately. A flat
object count or periodic restart does not prove the memory owner repaired.

The fully read [Samza evaluation text and tables](https://www.linkedin.com/blog/engineering/open-source/asynchronous-processing-and-multithreading-in-apache-samza-part0)
separate waiting-heavy I/O, local storage misses and short CPU tasks. Scheduling
overhead overwhelmed the microtask case while concurrency helped waiting work.
Match task granularity, state access, completion ordering and resource bounds;
a historical single-thread win is not a universal CPU-parallelism rule. Neither
the leak nor the benchmark was reproduced locally; figures and citations remain unread.

The fully read text and original plot of [NVIDIA's tail-effect example](https://developer.nvidia.com/blog/cuda-pro-tip-minimize-the-tail-effect)
show how a small grid underuses the last scheduling wave: 128 blocks on thirteen
SMs occupy 52 + 52 + 24 slots at four blocks per SM, versus 65 + 63 at five.
Occupancy and per-SM instruction balance are diagnostics, not the latency oracle.
Constraining registers can also increase spills or instructions; compare equal
results, whole runtime and resource use on the actual hardware/compiler.
The historical 4.535-to-3.825 ms run is about 1.19x faster; it was not reproduced here.

The fully read [Spotify Blend account](https://engineering.atspotify.com/2021/12/a-look-behind-blend-the-personalized-playlist-for-youand-you)
similarly attributes a large gain to avoiding expensive, frequently repeated work
through predicate order. **Proposed transfer:** measure invocation count and branch
selectivity before optimizing a rare path. Reordering short-circuited predicates
must preserve effects and errors, as well as boolean results. Freeze quality across
relevant cohorts; a faster recommendation can still change the selected output.
Its figures remain unread and its one-tenth latency report is not a local result.

The fully read text and four images of [LinkedIn's Data Health Monitor](https://www.linkedin.com/blog/engineering/data-management/towards-data-quality-management-at-linkedin)
separate metadata signals from semantic checks. Arrival, volume and schema trends
can expose anomalies without proving that every required identity is present or
that values are correct. A learned arrival schedule is a proposed default, not
authority to weaken a consumer's required cut or freshness bound. Its configuration
image disables schema-change alerts; silence cannot prove no schema change.
Reported alert precision does not measure missed incidents. Retain an independent
coverage/value oracle and explicit unavailable, late, partial and stale states.

The fully read directly cited [tus 1.0.0 protocol](https://tus.io/protocols/resumable-upload.html)
provides a concrete progress-owner mechanism: query the fresh, non-cacheable upload
offset, submit bytes at exactly that expected offset, and reject a mismatch without
mutation. Ordered concatenation publishes final offset/length equality only after
the specified partial uploads finish. Repeated partial identities are permitted by
the protocol, so intended composition must be explicit. An acknowledged count of
processed or stored bytes does not itself prove fsync durability or downstream
publication. Test a lost acknowledgement, stale offset, bad chunk checksum, length
change, expired resource and interrupted finalization. The final HEAD example omits
an offset required by the normative text; examples cannot weaken the contract.
No upload, deletion or protocol mutation was executed.

The fully read [CUDA module-lifetime account](https://developer.nvidia.com/blog/cuda-context-independent-module-loading)
moves per-context module tracking to the driver that observes context creation and
destruction. A reusable handle removes a second lifecycle map; it does not remove
the execution context selected by a stream or current-context state. **Proposed
transfer:** let the actual resource owner enforce lifetime, and test in-flight work,
unload, concurrent consumers and stale handles. Shared variable identity does not
supply synchronization. The published sketches contain spelling/scope omissions;
they were read as data and neither compiled nor executed.

The fully read [Shopify Kafka-producer text](https://shopify.engineering/kafka-producer-pipeline-for-ruby-on-rails)
uses a kernel-owned queue to let producer and application processes restart
independently. This is a process-lifetime boundary, not evidence of disk durability
or survival of a host failure. Its later TCP proxy crosses an IPC namespace
boundary; distinguish socket receipt, successful enqueue and broker persistence.
Test a full queue, producer outage, interrupted shutdown and host recovery against
the required loss budget. The reported two-hour buffer depends on event rate and
size, and the source's diagram and linked implementation entries remain unread.

The fully read text, two code examples and three images of [Spotify's recording pipeline](https://engineering.atspotify.com/2022/4/spotify-live-from-live-to-recording)
separate live room events, recorder identity, segment storage, finalization,
manifest reconciliation, conversion and delivery. All manifest-listed files being
present cannot prove that every speaker or time interval was captured. Preserve
gap/overlap and speaker coverage through restarts, bind room/recorder generations,
and test duplicate or reordered room events and callbacks. Corrupt-packet removal
and silence trimming intentionally transform content; successful conversion is
not proof of an exact recording. The creation diagram labels an arrow “Stop
Recording”; retain that source inconsistency rather than using it as an API oracle.
No queue, recorder, FFmpeg, storage or delivery operation was executed.

The fully read text, twenty literal blocks and three diagrams of [ClickHouse's 24.5 release](https://clickhouse.com/blog/clickhouse-release-24-05)
separate memory reduction from latency and disk cost. Its one-left-row CROSS JOIN
uses 19.06 GiB / 39.419 seconds without compression, versus 5.36 GiB / 69.311
seconds with compression; forced spilling reports 300.52 MiB / 58.823 seconds
without a temporary-I/O budget. These historical results do not characterize
general Cartesian growth. Hold output correctness fixed and measure CPU, memory,
temporary bytes, I/O, concurrency and latency together before accepting a gain.
FORMAT Null suppresses output; it cannot independently validate result values.
No source data, billion-row dataset, SQL or configuration was executed.

The release's numeric Dynamic example displays NULL for nonmatching subtype
projections, then applies assumeNotNull to those alternatives. Preserve that
qualification instead of treating its reported average as a general oracle.
Define missing/error/type/unit semantics before aggregating heterogeneous inputs,
including previously unseen types and incompatible numeric representations.

### Preserve the population before each filter

The fully read primary text of [Google's damage-assessment pipeline](https://research.google/blog/machine-learning-based-damage-assessment-for-disaster-relief/)
separates building detection from classification of before/after patches.
Accuracy over detected buildings can conceal missed buildings, registration
failures or unavailable imagery. Its same-event regional train/test results do
not establish transfer to a new disaster; AUROC does not establish calibration.

The fully read [CytoReason case-study text](https://developer.nvidia.cn/blog/curating-biological-findings-from-scientific-literature-with-nvidia-nim)
adds retrieval, eligibility filtering and evidence extraction. Of 101 manually
listed genes, 70 overlap the pipeline's 99; another 29 were checked separately.
An accurate returned item does not establish coverage of the required source
population. Its output figure remains partial because the miniature paper text
was not fully readable; the pipeline diagram was read in full.

**Proposed transfer:** account for retrieved, excluded-with-reason, unavailable,
eligible, extracted, conflicting and unresolved records at each stage. Keep
source identity/revision and the selection predicate with each output. Evaluate
coverage against an independent population, then conditional quality and
calibration separately. Similarity, confidence and a missing finding cannot
substitute for an explicit unknown state or authorize a downstream action.

### Version observations before ranking future work

The fully read [Shopify test-budget article](https://shopify.engineering/test-budget-time-constrained-ci-feedback)
and its exact embedded 16-line result example identify a schema version, source
commit, pipeline, test, result, retry flag and duration. The served sample lacks
its outer closing brace: preserve that defect rather than presenting executable
valid JSON. **Proposed event contract:** also define attempt identity, duration
units, final-result/retry precedence, duplicate handling and revision policy
before aggregating failure rates. A test never selected generates no fresh
observation; absence of a failure record is not evidence it can be removed.

The directly cited [damage-assessment paper, HTML v1](https://arxiv.org/html/1910.06444v1)
was then read in full, including appendix, tables, math and all nine static
figure files. It reports building-detector precision 0.64 and recall 0.75 at
threshold 0.5. Its generated negative labels are detected buildings minus the
manual damage annotations; that subtraction does not independently verify that
each remaining building is undamaged. Preserve annotation coverage, detector
errors and the severe/destroyed positive-class definition in downstream labels.

Its held-out-event results also qualify the blog's same-event summary:
Mexico/Indonesia AUC 0.79/0.86 becomes 0.62/0.63 when trained only on Haiti.
Adding 10 percent labelled target-region data raises AUC to 0.76/0.80, with a
different training requirement. **Proposed check:** report evaluation by source
domain and adaptation budget, and prevent overlapping image footprints or
shared upstream records crossing validation splits. Longitude-block folds
reduce one leakage path; their existence alone does not prove independence.
No training data, full imagery dataset or source model was executed or inspected.

### Keep a declared residual when reducing a distribution

The complete available [SDPO v2 paper](https://arxiv.org/html/2601.20802v2)
reduces student/teacher token distributions to the student's top-K entries plus
a residual probability bucket. Its configuration uses K=100 without rich
feedback and K=20 for code feedback and test-time adaptation. The residual
preserves aggregate mass; it cannot preserve distinctions between omitted
entries or prove parity with full-vocabulary gradients.

**Proposed transfer:** retain the selection policy, selected identities,
normalization and known residual mass when materializing a bounded projection.
Validate task outputs against the complete representation on a frozen sample,
especially when important entries are unlikely under the selector. Distinguish
an explicitly measured residual from unknown or missing state. Measure peak
working memory and intermediate allocations: a smaller retained projection
does not prove the producer avoided constructing the full representation.

### Budget the selector as well as its retained fanout

LinkedIn's [PASS article](https://www.linkedin.com/blog/engineering/open-source/open-sourcing-pass)
learns which graph neighbors improve a downstream task rather than treating all
neighbors as equally useful. Its accuracy figures remain source claims: the
cited paper and implementation have not been fully read in this pass.

**Proposed transfer:** compare random, fixed-rule and learned bounded selection
at equal end-to-end cost and output correctness. Count the work to score the
candidate neighborhood, retain selected identities and selector revision, and
measure recall-sensitive slices and drift. A cap on retained neighbors alone
does not bound discovery or scoring work. Keep exact paths for facts that the
consumer contract requires in full; a relevance selector does not authorize loss.

### Reduce representation overhead before discarding useful context

GitHub's [completed-task efficiency study](https://github.blog/ai-and-ml/github-copilot/how-we-make-ai-coding-more-cost-efficient-without-sacrificing-task-quality/)
found that shorter tool results could increase total task cost through recovery,
reruns and longer carried context. Its final policy preserves source/arbitrary
output, groups search results without dropping matches and selectively compacts
repetition while retaining the original. The directly cited [RTK overview](https://www.rtk-ai.app/docs/)
also distinguishes shell-output bytes from input tokens and the final bill.

**Proposed transfer:** identify a consumer-unused representation cost first.
Retain exact facts and provenance, expose a bounded original-recovery path, and
measure successful complete tasks, recovery frequency, reruns, latency, total
bytes and cost on the same workload. Rare recovery does not prove that omitted
information caused no unnoticed errors. The source's independent experiments
and different cost denominators must not be added into one projected saving.

### Cache local transforms while retaining global artifact dependencies

The fully read [StyleX article](https://engineering.fb.com/2025/11/11/web/stylex-a-styling-library-for-css-at-scale/)
separates per-file style extraction from collected metadata, shared-constant
resolution, direction variants and final priority ordering. Local authoring
constraints make file transforms cacheable; the final stylesheet still depends
on the relevant metadata across files. Dynamic values and cross-module merging
also retain explicit runtime work.

**Proposed transfer:** split a reusable local fact from its later composition.
Key cached output by actual input identity, compiler/configuration revision and
symbol-path semantics. Invalidate the final artifact when shared constants or
composition rules change, even if an importing file is unchanged. Measure both
stages and the remaining dynamic path; local cacheability alone does not prove
correct global invalidation or zero runtime cost.

### Attribute exposure to the configuration actually applied

Spotify's directly cited [platform introduction](https://engineering.atspotify.com/2020/10/29/spotifys-new-experimentation-platform-part-1/)
distinguishes configuration assignment from a client's application of it on
relaunch. Its text and diagrams were read; miniature identifier/date cells in
one illustrative UI image remain unread. **Proposed projection:** join assignment,
application and any required interaction by user, configuration/experiment
revision, client build and event identity before materializing exposure.
Exercise duplicate, delayed, reordered and missing events and repeated fetches.
An assigned value alone does not prove the user experienced it; a count of
joined rows does not prove the join attributed the right configuration.

### Source evidence: measure observation cost and processing fanout separately

Slack's [agent testing experiment](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/)
reports repeated transmission of browser state and history as a major cost.
The full available article, six tables and pyramid image were read. Its two
flows and model/tool setup do not establish a universal MCP-versus-CLI ranking:
generation used a different model, context reuse was not directly measured,
and the cost table extends beyond the main reliability experiment.

**Proposed transfer:** account for new observations, retained state, retransmitted
input, cache discounts, retries and completed outcomes separately. Combine an
action with its authoritative resulting state when this reduces redundant work,
but retain the state and failure evidence needed by the acceptance oracle.
Compare an adaptive route to a deterministic route only against the same required
journey or goal; an agent reaching a final state can miss a required intermediate
check. Amortize one-time generation over its actual reuse count and include failed
runs. Freeze workload, model, tool version, session and input representation before
attributing changes. No local browser experiment or cost reduction was reproduced.

NVIDIA's [DeepStream integration example](https://developer.nvidia.com/blog/fast-track-computer-vision-deployments-with-nvidia-deepstream-and-edge-impulse/)
adds a second growing dimension: primary detection produces a variable number of
objects for secondary classification. Its body, two literals and nine figures
were read; directly cited manuals and parsers remain pending. **Proposed bound:**
budget frames, sources, objects per frame, inference batches, queue age and bytes
crossing any remote inference boundary. Preserve source/frame/object identity
through metadata. A hardware-accelerated stage does not bound end-to-end latency
or prove that remote inference preserves freshness. No pipeline was executed.

### Source evidence: reuse immutable results without confusing them with live execution

Shopify's [Tangle article](https://shopify.engineering/tangle) distinguishes
component, configured task, execution and output artifact, and describes reusing
both completed and still-running computations. Its full available body and seven
figures were read. Three advertised component examples and a download command
are absent from the captured HTML and hydration body; they remain unresolved.
The source's savings and reproducibility claims were not locally reproduced.

**Proposed transfer:** hash the complete effective computation: component/code and
container revision, input bytes, parameters, dependencies, randomness and relevant
external-state snapshot. Equal output bytes can preserve downstream work after an
upstream change; they do not make a nondeterministic producer safe to skip. Bind
the consumer's schema and interpretation as well as content identity. Optional
type labels move validation to consumers; they do not eliminate parsing risk.

A shared running execution is a dependency, not a completed artifact. Identify
its owner, subscribers, resource budget, cancellation behavior, failure outcome
and publication fence. Publish immutable output only after complete persistence
and validation; do not let one subscriber's cancellation remove another's work.
Reuse authorization must cover the requesting tenant and artifact, not merely a
globally matching hash. YAML, containers and content addressing alone do not
provide purity, isolation or authority to run deployment or human-judgment tasks.

The [ORNL account](https://www.ornl.gov/news/ornl-adds-powerful-ai-appliances-computing-portfolio)
was also read in full with its integral hardware photograph. It describes smaller
experimental resources as an onramp to Summit and a home for poorly scaling or
long-running jobs. Planned shared scheduling of 32 GPUs is not demonstrated
availability or a measured speedup. **Proposed transfer:** qualify a workload's
correctness, scaling and resource envelope on an appropriate smaller resource,
then remeasure the changed communication and data movement at the target scale.

### Source evidence: completeness and correction order are different dimensions

The Japanese [Open Electricity case](https://clickhouse.com/ja/blog/openelectricity-australia-energy-transition-jp)
describes partial daily materializations replacing complete backfills, and encoding
coverage into a version to favor a complete day. Its available body and three
charts were read. The exact version expression, SQL, historical revisions and
independent output-parity evidence are absent; this is a failure mechanism, not a
ready-to-copy versioning design.

**Proposed contract:** identify aggregate grain, expected distinct source intervals,
source cutoff, correction revision and completeness separately. Count distinct
required intervals rather than rows: duplicates can inflate coverage, equal
counts can cover different intervals, and a later correction can retain the same
count. Admit a sealed aggregate only after validating its expected set and
publishing it atomically. Keep open-window partials separate from sealed history.
A completeness rank that always beats a lower rank can also freeze obsolete
data; define how a complete corrected generation supersedes its predecessor.

The directly cited [ReplacingMergeTree guide](https://clickhouse.com/docs/ja/reference/engines/table-engines/mergetree-family/replacingmergetree)
was read in full. Identity follows ORDER BY, background replacement is eventual,
version ties use insertion order, and cleanup can allow older rows to reappear.
Deduplicate at the serving boundary and design correction/replay behavior before
retiring tombstones or history. Replacing a base row does not establish that an
already emitted aggregate was repaired. No SQL, billion-row example, cleanup,
backfill or database command was executed.

The case's 313-second versus 3.4-second comparison uses different hardware; the
60-millisecond materialized result is a third execution path. Preserve the query,
source generation, deduplication, gap semantics and freshness when comparing.
Its three-day/20,000-row batches and twenty-plus views are source-local choices,
not general resource limits or permission to add materializations.

### Shared edge caches and asynchronous consumers need ordering contracts

Slack's [Flannel account](https://slack.engineering/flannel-an-application-level-edge-cache-to-make-slack-scale)
moves the full startup snapshot to a shared edge gateway and sends a smaller
snapshot to clients. Team and network-region affinity improve cache reuse;
on-demand queries and prefetching avoid sending every user record immediately.
The full available body and three static figures were read. Two animations
remain unread. Mobile deployment and broader message fanout were future work
in this publication; its historical throughput and 7x/44x cohort reductions
are source observations, not results for a local system.

**Proposed cache contract:** define snapshot generation, event cursor, object
version, authorization scope and freshness separately. A message referencing an
unseen user must either carry sufficient identity or wait for a bounded fetch;
a prefetch finishing after its dependent event does not establish correctness.
Preserve ordering and permission revocation through cache hits, reconnects,
cache eviction and gateway reassignment. Team affinity does not itself establish
per-user access control. Bound origin requests during cold starts and recovery,
deduplicate fetches, and expose unavailable state when the required generation
cannot be reconstructed.

NVIDIA's [multi-camera pipeline](https://developer.nvidia.cn/blog/implementing-real-time-multi-camera-pipelines-with-nvidia-jetson)
separates accelerated capture, preprocessing, batching, inference and application
logic. Its available body, twelve literal blocks and four static figures were
read; the demonstration video remains unread. Its separately accessed images
and detections do not prove an atomic frame/result pair. Carry camera identity,
frame sequence, capture time, shape, color format and model revision together;
bound skew, result age, copies, queueing and borrowed-buffer lifetime at every
handoff. Aggregate FPS and low CPU usage do not prove fresh end-to-end output.

The directly cited [GStreamer probe design](https://gstreamer.freedesktop.org/documentation/additional/design/probes.html?gi-language=c)
was read in full, including its code and flow diagrams. IDLE can call back
immediately in the registering thread; BLOCK waits for arriving data. Removing
one blocking probe unblocks only if no others remain, and PASS permits one item
before blocking again. **Proposed transfer:** name callback/thread ownership,
item lifetime, cancellation and remaining barriers; preserve buffered state
during a component swap. Quiescence and an empty queue are different claims.

The exact cited [153-line person-following example](https://github.com/NVIDIA-AI-IOT/jetson-multicamera-pipelines/blob/34ba883d1f2312e54f9d592c7e2b5bde451331ed/examples/example-person-following.py)
was read without execution or inspecting the repository. Largest bounding-box
area is a proxy for proximity, not a measured distance or safety guarantee.
The file uses np.array without importing np and relies on undocumented camera
ordering; these are static observations, not reproduced runtime failures.
Its cleanup block does not protect constructor failures before the try block.
Do not infer a complete control or recovery contract from an example.

### Parallel reads require semantic parity, and initialization changes sampling

ClickHouse's [23.5 release account](https://clickhouse.com/blog/clickhouse-release-23-05)
was read with all seven literal regions and its benchmark screenshot. The release
removed ordered Parquet reading by default and describes fewer synchronization
costs. Its 0.367-to-0.240-second example and separate benchmark rows are published
observations, not reproduced local gains. The screenshot includes queries where
other configurations win; an aggregate ranking does not establish every query.

**Proposed read contract:** distinguish file visitation order, row order,
aggregation semantics and explicit output ordering. Preserve a required order
with an actual ordering key rather than incidental parallel scheduling. Before
changing row-group sizing, concurrency or output format, compare required rows,
types, duplicate handling, freshness, resource peaks and downstream reader cost.
The release describes a fixed OUTFILE row-group issue; it does not justify
assuming every writer path produces equivalent files across versions.

The same release's Azure table function ran on the receiving node, while a
cluster version was still planned. Distinguish remote storage location from
compute distribution. A table-engine wrapper reduces query repetition but does
not by itself prove faster execution; its two Azure timings lack an isolated
cold/warm and matched-environment comparison. No dataset, SQL, exports or cluster
was operated.

Google's [visual transfer-learning account](https://research.google/blog/visual-transfer-learning-for-robotic-manipulation/)
was read at its full available text and table extents. It reports stronger
grasping exploration after transferring both backbone and localization head,
compared with backbone-only initialization. Its first-50-attempt table gives
9, 11, 15 and 23 successes for different initializations. Those observations,
training success and held-out-object performance describe different populations.

**Proposed transfer check:** freeze input/output geometry, task, action budget,
initialization, sensor/hardware configuration and held-out evaluation. A prior
that changes exploration also changes the examples collected; record selection,
coverage, failure labels and feedback order. Improved early reward or a more
balanced sample does not alone prove calibrated scores, general safety or
transfer to a different task. The cited papers, project material, animation and
summary recording remain unread; no model training, robot or dataset inspection
was performed.

### Decode physical records without confusing order, visibility and recovery

ClickHouse's [WalShadow announcement](https://clickhouse.com/blog/introducing-walshadow),
its bounded [README](https://github.com/ClickHouse/walshadow), and directly cited
[configuration guide](https://github.com/ClickHouse/walshadow/blob/main/docs/configuration.md)
were read in full. The design replays catalog WAL into a schema-only shadow,
decodes heap records in Rust, groups native ClickHouse blocks and inserts them
in parallel. It assigns source WAL positions to rows and describes barriers for
schema changes and truncation. Its architecture directory and implementation
were not inspected, so the following acceptance contract remains a proposal.

Track source system/epoch, relation incarnation, schema version, row identity,
transaction state and replay position separately. A heap record is not proof of
commit. Gate visibility on committed transactions, handle aborts and verify
cross-transaction ordering where required. Define ties and timeline changes;
a bare WAL position is not a universal identity across source replacements.
Before a DDL/truncate barrier advances, prove prior required writes durable.
Query-time latest-version semantics remain necessary while replacement merges
are pending; a source claim about eventual duplicate collapse is not hot-query
parity evidence.

The configuration guide binds restart cursors to durable WAL, shadow replay and
the oldest unacknowledged transaction. It records COPY progress only after
proven inserts and restarts a load when its filenode changes. **Proposed recovery
oracle:** interrupt each boundary, compare the committed source set and complete
destination state, and allow replay without skips or duplicate effects. Pin
source identity, backup, mappings and staging-table identities. Prefetched bytes
and completed reads must never advance a durable publication cursor.

Account for each memory pool and exceptional path. The guide separates payload
admission from sealed insert buffers, preserves permits across retries, and
documents additional archive/native-client costs and single-value overshoots.
Disabled/shadow TOAST modes or oversized values can produce NULL/defaults;
fallback COPY adds source load and can still leave unresolved values between
phases. Treat those outcomes as explicit fidelity limits with counters and a
chosen failure policy. Neither a nominal memory limit nor a successful insert
establishes lossless replication. No WAL, backfill, source or service was operated.

### Benchmark a reader's complete semantics, not just token parsing

NVIDIA's [JSON Lines reader comparison](https://developer.nvidia.cn/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf)
and the directly cited [format description](https://jsonlines.org/) were read.
The comparison times the third warm run on specified H100/CPU hardware, versions,
28 synthetic inputs and selected nested schemas. Its reported speedups do not
establish cold-I/O, transfer, peak-memory or downstream-operation performance.

**Proposed reader contract:** freeze UTF-8/framing, record boundaries, output
schema, null/missing values, numeric precision and malformed-record policy.
JSON Lines permits any JSON value, including null, but a blank line is invalid;
a dataframe adapter may impose additional shape constraints. Returning a
dataframe after replacing an entire bad row with null is a different result
from rejecting it. Compare retained values, error positions and recovery counts
before comparing throughput. Keep parsing, column construction, inference,
device transfer and consumer work separately measurable. No dataset or reader
benchmark was run.

### Prune only with complete, versioned evidence of impossibility

LinkedIn's [Pinot incubation account](https://www.linkedin.com/blog/engineering/open-source/pinot-joins-apache-incubator)
and its directly cited [partition-aware routing document](https://cwiki.apache.org/confluence/display/PINOT/Partition+Aware+Query+Routing)
were read. The routing document describes broker-side segment metadata,
partition validation during generation and fail-open behavior: absent,
incompatible or invalid metadata must leave the segment in the query. Its
proposal language and 2017 feature note do not establish the currently
deployed implementation. It explicitly does not notice segment refreshes.

**Proposed pruning contract:** bind predicate interpretation, partition function,
metadata schema, segment identity/incarnation and broker cache generation.
Skip a segment only when its metadata proves no qualifying row exists.
For AND, one impossible child can reject; for OR, every child must reject.
Unknown predicates or invalid metadata retain the segment. Compare complete
results against an unpruned execution through missing metadata, old/new segment
mixtures, refresh, replacement and assignment changes. Metadata read success
and lower fanout cannot establish result completeness. Bound cache size and
invalidation lag, and refresh or disable pruning before stale metadata can omit
data. Input validation does not repartition incorrectly partitioned input.

The blog also describes serialized mergeable T-digest aggregates and StarTree
preaggregation. Preserve aggregate algorithm/version, precision, grouping and
time-window coverage; merge compatible summaries rather than averaging
percentiles. Compare approximation error against the agreed raw-data oracle.
Account for preaggregation dimensions, retained state and controller/background
work. The reported latency/QPS figures apply to selected source workloads,
with different scopes; they were not reproduced locally. The old pluggable
storage URL returned 404 and its content remains unread.

### Precompute the invariant part of a constrained decision

Google Research's [ARMMAN account](https://research.google/blog/using-ml-to-boost-engagement-with-a-maternal-and-child-health-program-in-india/)
and directly cited [field-study paper, available v2 HTML](https://arxiv.org/html/2109.08075v2)
were read with equations, tables and figures. Clustering historical transition
behavior and predicting cluster membership from static features shares sparse
intervention evidence across new beneficiaries. Forty clusters and two states
reduce the described Whittle-index precomputation to eighty values. Constant
lookup cost is not constant end-to-end selection cost: eligibility, changing
state, ranking, budget and tie-breaking still require work.

**Proposed contract:** freeze state/reward definitions, transition estimator,
discount, missing-data imputation, cluster mapping, index revision and cooldown.
Invalidate precomputation when any dependency changes. Distinguish predicted
risk from incremental benefit of the permitted intervention. Test transport
across cohorts and capacity settings against a fixed baseline, including
non-recoverable and self-correcting states. A heuristic's conditional theory
does not prove indexability, global optimality or benefit for a new workload.
The paper does not fully specify imputation or the selected cooldown parameter.
No beneficiary data, scheduler or model was operated.

### Keep event ordering, snapshot freshness and delivery separate

Shopify's directly cited [buyer-signal pipeline account](https://shopify.engineering/real-time-buyer-signal-data-pipeline-shopify-inbox)
was read with six static illustrations; its cart animation remains unread.
The system filters transactional cart/checkout snapshots before keyed
aggregation, keeps cart, checkout and conversation state together, and publishes
events through Kafka to a messaging API and Inbox. Schema versions share a
topic. Its diagrams show fourteen-day cart/checkout timers and a seven-day
conversation timer in a global window.

**Proposed correctness contract:** bind tenant/shop, buyer identity, conversation
generation, source schema and event identity. Separate event time from arrival
and publication time, and define deterministic ties. Comparing a new snapshot's
timestamp with retained state can suppress stale snapshots, but does not by
itself establish cross-source causal ordering, detect gaps or prove every
intermediate event was delivered. Specify snapshot correction separately from
ordered action history. Fence checkout-driven cart clearing against older cart
updates; acknowledge and deduplicate publication at the actual consumer.
Verify restart/replay, duplicates, equal timestamps and delayed cross-source
events against the complete selected history.

Global windows do not bound retained state. Define per-key expiry, timer domain,
watermark progress, idle-source behavior, late-event handling and recovery.
An event-time timer needs the required clock/watermark progress to fire.
Bound keys, values and overdue timers, and make conversation expiry/tag reset
a generation-aware transition so delayed work cannot reclassify or resend the
wrong conversation's context. A successful sink write is distinct from an
ordered, visible update in Inbox. No pipeline or consumer was operated.

### Give a mergeable quantile sketch an explicit error contract

The bounded [t-digest README](https://github.com/tdunning/t-digest) was read with
its literals and CI badge. It describes stable sorting for repeated values,
tail-sensitive scale functions, singleton interpolation and two-level merging:
higher compression while accumulating, lower when storing/displaying. The
speed/accuracy tradeoff is workload-dependent. Size/invariant proofs mentioned
by a README are not independently read proofs, and the text explicitly says
strict GK/KLL-like guarantees remain research work.

**Proposed acceptance contract:** pin implementation/revision, scale function,
compression at each stage, interpolation, serialized form and merge topology.
Measure rank error separately from relative value error, with repeated values,
tails, insertion order and distributed merge depth. Count both accumulation
and serialization state, allocations and merge cost. Compare the end-to-end
consumer with exact quantiles on a frozen workload. Report source benchmark
figures as claims until reproduced. The page mixes a planned 4.0 release,
a stated current 3.3 dependency and legacy Travis text; its live Maven badge
says no status. None establishes the correct version or a passing build here.
No repository implementation, tests, package, dataset or linked paper was run
or recursively inspected.

### Attribute the shipped artifact before assigning a size budget

Spotify's [Ruler account](https://engineering.atspotify.com/2022/2/introducing-ruler-our-tool-for-measuring-android-app-size)
was read with its three illustrative reports. The directly cited
[Ruler README](https://github.com/spotify/ruler) body, seven literals and four
integral images were read; three badges remain held. Ruler derives a
device-specific APK from a bundle, measures the optimized packaged artifact,
then matches included files to build components and owners. Source file size
does not establish what a user downloads or installs.

**Proposed attribution contract:** freeze artifact/build identity, variant,
device ABI, locale, density, SDK and selected dynamic features. Keep download,
installed and uncompressed sizes distinct. Reconcile attributed contributions
with the complete artifact total, retaining unknown and overlapping ownership
explicitly. Version component/file identifiers, ownership rules and wildcard
precedence. R8 transformations, shared DEX information and compression make
per-class attribution approximate; an assigned share is not proof of the bytes
saved by removing that class. Measure the changed final artifact to prove a
saving. Threshold checks and comparisons require the same device/build cohort.

The account describes daily main-build history and per-PR feedback, and reports
a little over nine percent size reduction. Its report numbers are explicitly
illustrative, and no local build or reduction was reproduced. The current
README's beta version, Java/Gradle/Android compatibility and dynamic-feature
support do not establish historical parity. No APK, package, Gradle task,
dependency, test or repository implementation was inspected or executed.

### Bound expensive scoring after validating the candidate population

Meta's [News Feed ranking account](https://engineering.fb.com/2021/01/26/ml-applications/news-feed-ranking/)
was read with both diagrams; its recording and other cited works remain unread.
It separates inventory retrieval, integrity checks, a lightweight selection of
roughly five hundred candidates, independent richer scoring and a contextual
diversity pass. The cited average of more than a thousand posts per user is
not a worst-case fanout limit.

**Proposed staged-scoring contract:** bind eligible inventory, deletion/access
state, event/read history and feature/model revisions to the request. Define
what unseen or newly active items may re-enter the candidate set. Bound
inventory reads, predictor fanout, selected candidates, feature freshness and
the end-to-end deadline. A cheap stage must retain agreed recall on a frozen
population before it can replace more expensive evaluation. Record omissions
and unavailable inputs; do not quietly substitute zero. Source diagrams and
prose are descriptive, not proof of the actual runtime ordering.

Combining several predicted events into one score also needs an explicit
objective/weight revision and compatible prediction scales. Rare-event scores
are not necessarily negligible when weights differ. Separate a predicted
interaction from long-term user value, and keep contextual rules distinct from
per-item scores. Validate the complete returned list, freshness and serving
cost; neither high offline score nor successful model publication establishes
the requested user outcome. No ranking service or training pipeline was run.

### Bound replicated state and writers before adding workers

Shopify's [Flink optimization account](https://shopify.engineering/optimizing-apache-flink-applications-tips)
was read with its literal, three embedded Gists and six figures. It separates
backfill throughput from steady streaming latency and describes a FileSink
whose workers each maintained hundreds of active buckets. Routing by partition
reduced replicated open writers in that workload; adding slots alone would
not remove that dimension.

**Proposed resource contract:** count input partitions, parallel operators,
shuffle edges, active buckets per worker, open files/connections, network
buffers and checkpoint state separately. A partition-aligned shuffle must
preserve record identity, destination and replay behavior while bounding skew
and the added network cost. Compare backfill completion, current freshness,
flush delay, recovery and total resource use on the same input. The source's
ninety-percent bucket reduction and serialization gains were not reproduced.

Keep heap, native allocations, Metaspace, container RSS, RocksDB block cache
and OS page cache distinct. The source's native profile reports 6,743,323,999
bytes; its prose's 5.90 GB has a different or unspecified accounting basis.
Parent and child retained sizes in its MAT tree overlap and cannot be summed.
A warm task-manager failure can expose a restore memory peak absent at cold
startup. Include checkpoint download, state hydration, replay and cache warmup
in the admitted memory/latency envelope. Local SSD is working state, with a
separately verified durable checkpoint and replay owner. Disabling a block
cache or changing serializers needs workload, compatibility, precision and
restore evidence; the example factory does not prove deployment wiring.
Native jemalloc profiles and JVM heap dumps require their respective tools.

ClickHouse's [Musinsa account](https://clickhouse.com/ja/blog/musinsa-customer-data-platform-jp)
was read with three diagrams. Flattening users across audience memberships
produced roughly 1.1 billion rows; name that product dimension before assuming
compute scaling will solve it. Any factored representation remains a proposal
until membership, deletion, query and replay parity are established. The
storage/compute split and idle compute display do not make shared object
storage, metadata, transfer or cold starts free. The before/after diagrams
retain Kafka, its connector and S3; removing an external transformation stage
does not remove those producers. Both deployment diagrams carry the same
self-hosted label despite the prose's cloud migration, so topology identity
needs confirmation. Storage/TCO reductions remain source claims without a
matched local workload, price period or invoice comparison.

### Separate visibility, materialization and the cost of deferred work

ClickHouse's [update benchmarks](https://clickhouse.com/blog/updates-in-clickhouse-3-benchmarks)
were read with five SQL/output literals, two tables and eight figures. The
reported setup is ClickHouse 25.7, one roughly 600-million-row part, ten update/
query pairs and three-run averages. The phrase worst case means querying before
materialization with merges disabled in that experiment; it is not a universal
worst-case bound.

**Proposed update contract:** measure acknowledgement, visibility, durable
recovery and eventual materialization separately. Freeze version/settings,
data/part layout, predicates, row/version rules and the returned-result oracle.
A patch's small write does not remove row lookup, overlay work or future merge
cost. Bound patch count/bytes/age, query CPU/RSS, merge backlog, temporary disk
and concurrent updates. Include the path where a merge retires the referenced
part and the implementation uses a slower block-based join. Compare complete
cost through restart and convergence, with identical query results, before
selecting a representation.

Preserve per-query absolute and relative memory. The single-row figure shows
61 MiB versus 4.79 MiB for one patch-on-read query, exceeding the prose's stated
20–210-percent memory range; another ReplacingMergeTree row shows about
82,000-percent growth. Fast visibility is not proof of uniformly modest query
memory. The ten bulk examples touch at most about 215,000 of 600 million rows;
the suggested ten-percent crossover and two schematic curves are not a measured
threshold for every workload. Schematic horizontal labels omit thirty and
sixty percent, so their apparent slope is not quantitative evidence.
No benchmark scripts, SQL, settings, updates, merges or production data were run.

### Admit inference by the workload's constrained phase

Cursor's [historical Llama inference analysis](https://cursor.com/blog/llama-inference)
was read with its appendix table and three figures. Its distinction between
prefill compute and repeated decode reads is useful; its 2023 prices, model
comparisons and untested eight-GPU extrapolation are not current purchasing
guidance. Benchmark dashes mean unavailable comparisons.

**Proposed inference envelope:** pin weights/tokenizer, precision, KV format,
hardware/interconnect, scheduler and engine. Bound input/output lengths,
concurrent sequences, arrival burst, queue delay, prefill, inter-token delay,
GPU memory and idle/cold-start costs. Distinguish per-step batch bytes,
per-sequence bytes, per-output-token bytes, FLOPs and FLOPs per second.
Check dimensional arithmetic before fitting the model to observed timings.
Eight devices of 80 GB sum to 640 GB, while the source says 1.28 TB; its prose
also alternates KB/MB and GFLOPs/TFLOPs, and its appendix contains a literal
3015 time-to-first-token value. These require resolution, not silent repair.
Formatted KaTeX and unlocated numbered references remain open reading work.

The directly cited [llama-ssp README](https://github.com/dust-tt/llama-ssp) body,
four literals and tables were read; its integral animation remains unread.
Draft-and-verify decoding needs the actual acceptance/correction rule and
tokenizer identity to preserve the target distribution. Equal vocabulary size
alone is insufficient. [Leviathan et al., §2.3](https://proceedings.mlr.press/v202/leviathan23a/leviathan23a.pdf), recover target mass by combining accepted draft mass with a correction drawn from the normalized positive target-minus-draft residual. The [example code](https://github.com/dust-tt/llama-ssp/blob/main/lssp/ssp.py) follows this structure on its single-sequence path and uses row-zero indexing with an explicit batch-size caveat. Check actual token-ID correspondence and runtime sampling settings before transferring the guarantee. The code review leaves batched behavior and numerical parity open. Include draft memory/compute, acceptance rate and target verification
cost. The README's older quantized comparison includes a slowdown, and its
65B evaluation is TBD. No weights, packages, repository implementation or
generated commands were executed.

### Preserve downstream inputs when replacing a traversal with an index

GitHub's [Counting Objects](https://github.blog/open-source/git/counting-objects/)
was read with its literal and seven figures. Reachability bitmaps removed a
graph walk, but that walk had also collected metadata used to choose delta
bases. The initial complete pack-generation benchmark regressed from 57.111
to 79.011 seconds even while the indexed sub-operation became fast.

**Proposed optimization contract:** enumerate every downstream output of the
replaced stage, including incidental metadata, ordering and identity. Compare
the complete consumer result and resource envelope with the same input graph,
request set and representation. A faster lookup is insufficient when later
work must reload objects or search randomly for lost information. Intermediate
indexes need a pinned object universe, compatibility revision and valid fallback
for new or uncovered objects; storage, rebuild and invalidation costs remain
part of the comparison.

The fork-aware delta heuristic supplies another transferable invariant: every
recipient receiving a delta must already have, or also receive, its base.
The article represents fork membership as bit sets and constrains base choice
by membership containment. Its wording says strict superset; equality also
satisfies the abstract dependency implication, but the actual implementation
and format rules remain unread. Do not silently substitute an invented
implementation. Shared object storage does not grant permission to send every
stored object. The final figure's 1.636 seconds and the reported production
CPU reduction are source results, not a local reproduction.

The directly cited [Git repository-layout chapter](https://git-scm.com/docs/gitrepository-layout)
was read in full. Borrowed object stores remain dependencies: alternate paths
are relative to the object database, while common-directory and per-worktree
state have distinct owners. The article's fork-copy wording is not proof that
it uses the truncated-history semantics of a shallow clone. No clone, repack,
repository traversal, hook or garbage-collection operation was performed.

### Bound placement load and movement against the same workload

Google's [Consistent Hashing with Bounded Loads](https://research.google/blog/consistent-hashing-with-bounded-loads/)
was read with its three diagrams and declared static variants. Its construction
hashes unit balls and bins separately, orders balls by stable identity and
places each clockwise in the first bin with spare capacity. Capacity is rounded
from a slackened mean. Increasing slack reduces relocations while permitting
higher load; the plotted unit is normalized relocations per bin operation.
The article's mathematical update bound and the simulation's bin update are
different claims. The cited paper and implementation remain unread.

**Proposed placement contract:** pin the assignment generation, identity order,
hash, capacity rule and actual resource unit. Equal object counts do not bound
bytes, CPU, RPC demand or hot-key traffic. Account for moves in bytes and
service interruption as well as object count; include cold-cache recovery,
migration bandwidth and concurrent ownership. Reject an assignment that exceeds
an admitted resource bound even when a count-based simulation looks balanced.
A theoretical expectation is not a deterministic per-update deadline. The
Vimeo bandwidth result is a source report whose cited case remains unread.
The six-ball, three-bin illustration has capacity two and no spare count
capacity; it is not independent evidence for every positive-slack regime.

Cloudflare's [Linux networking account](https://blog.cloudflare.com/so-long-and-thanks-for-all-the-fish-how-to-escape-the-linux-networking-stack)
also distinguishes an explored optimization from the final choice: the team
retained TCP termination/proxying after examining direct IP forwarding. Its
CPU and softirq plots describe the reported test population and aggregates;
they do not establish universal throughput, latency or operational savings.
Evaluate the complete packet path and retained visibility/recovery behavior,
then keep the simpler owner when the measured benefit does not justify the
additional allocation, routing and lifecycle machinery. No local network
configuration, placement algorithm or production service was changed.

### Match accelerator efficiency to the complete serving workload

Meta's [MTIA v1 account](https://ai.meta.com/blog/meta-training-inference-accelerator-AI-MTIA/)
was read with the static architecture figures, software stack and workload
table. The design combines local and shared SRAM, off-chip memory, mesh
communication, firmware, compiler transformations and hand-tuned operators.
Its PyTorch interface preserves a familiar programming surface while execution
can span multiple cards. Interface familiarity does not make data movement,
synchronization, unsupported operators or deployment recovery disappear.

**Proposed acceleration contract:** freeze model shapes, precision, batch size,
arrival distribution, required output quality and latency/freshness limits.
Measure host preparation, transfers, scheduling, execution, communication and
the final consumer result. Report capacity, power and cost at their actual
boundaries. Chip TDP, board consumption, TFLOPS/W and total operating cost are
different measures. Maximum supported memory is not installed capacity.
Preserve results for each workload rather than averaging away a losing case.

The article's blanket efficiency conclusion needs qualification: its explicit
bar values give low-complexity model 1 a GPU result of 0.040 TFLOPS/W against
MTIA's 0.035, while model 2 favors MTIA. Missing platform/model values remain
missing. The high-complexity example favors the GPU; prospective software
improvements are not measured gains. The workload table also separates model
size from arithmetic per batch: high complexity is 725 GB and 0.450 GFLOPs
per batch, while medium-complexity model 1 is 120 GB and 0.140. Neither axis
alone identifies the memory, interconnect or latency bottleneck. These are
historical source results, not a local reproduction.

NVIDIA's [Aerial Research Cloud introduction](https://developer.nvidia.com/blog/introducing-aerial-research-cloud-for-innovations-in-5g-and-6g/)
describes a programmable path from simulation to an over-the-air testbed with
precision timing, radio, network stack and user equipment. Its multi-cell
GPU scheduler is a research opportunity; the described layer 2 runs on a CPU.
Bidirectional UDP is a stated setup check, not proof of every standards,
interference, overload or application requirement. The cited historical manual
redirects to a broader current product index and remains unresolved. No
containers, datasets, hardware, radio configuration or workloads were run.

### Preserve feature availability and the resource boundary in optimization claims

LinkedIn's [Feathr donation account](https://www.linkedin.com/blog/engineering/open-source/feathr-joins-lf-ai-data-foundation)
links an exact [point-in-time join example](https://github.com/feathr-ai/feathr/blob/main/docs/concepts/point-in-time-join.md).
Its label rows have individual observation times; the diagram and tables choose
past feature values, and the example distinguishes latest-value lookup from a
seven-day aggregate. A join against today's latest value can leak information
into a historical training observation.

**Proposed temporal contract:** bind entity, observation time, feature definition,
source version, event time and the time the value became available. Define
timezone, window endpoints, same-time ordering and late-correction behavior.
An event timestamp before an observation does not prove that the feature was
known then. Compare independent historical fixtures with an intentionally
future-dated feature and a late-arriving older event. Train/serve compatibility
also requires matching transformations and publication semantics.

The cited snippet defines `f_location_avg_fare` but requests `feature_X`; its
date examples do not specify year alignment or timezone. These omissions remain
source limitations, not silently repaired executable fixtures. Neither code nor
storage paths were run. The donation article's future ecosystem integrations
and pipeline-speed claims are not implementation or benchmark proof.

GitHub's [Codespaces VM account](https://github.blog/engineering/how-github-reduces-costs-with-upgraded-codespaces/)
illustrates why RAM per core can matter more than core count: a memory-bound
workspace may keep its RAM while using fewer billed cores. Its cited
[upgrade announcement](https://github.blog/changelog/2023-08-04-codespaces-gives-you-a-free-upgrade/)
excludes prebuild machines at that announcement's date. A later broader rollout
claim does not make the earlier exception disappear.

Auditzy's [ClickHouse case](https://clickhouse.com/blog/auditzy-33x-faster-clickhouse-vs-postgres)
reports median queries falling from ten seconds to 0.3, complex queries from
sixty to fifteen, and storage from 2.5 TB to 250 GB. Those are different workload
and resource measures: approximately 33x, 4x and 10x respectively. Preserve each
denominator. Freeze query set, correctness, ingestion freshness, concurrent load,
indexes, replicas, codecs, retention and hardware before comparing complete
cost or removing materializations. These source reports and the Codespaces
cost plot are not local parity tests, current prices or universal gains.

### Bound the complete investigation and inference workload

The [Japanese observability account](https://clickhouse.com/ja/blog/is-clickhouse-winning-the-observability-wars-jp)
distinguishes a storage/query engine from collection, schemas, investigation,
alerts and operational ownership. Column pruning and an inverted text index
can reduce the work needed to find candidate rows. High-cardinality grouping
still creates aggregation states; adding nodes still needs capacity planning
and, for a self-managed deployment, data rebalancing.

**Proposed query contract:** freeze the investigation, required evidence,
retention and unavailable states. Bound scanned bytes, aggregation states,
concurrent queries, retries, tool calls, returned rows and total elapsed cost.
Record which observations were sampled by a query separately from which raw
events were retained. A bounded Drain3 pattern tool can sample retained events
without proving that an absent pattern never occurred.

The article reports more than 60 percent agent-issued internal queries and
27 percent fewer tool calls, 2.7x consistency and roughly 20 percent evaluation
improvement. Its static figure says 18 percent more accurate. Preserve these
source measures and their unspecified denominators. Neither the diagram's
“no query throttling” wording nor fast queries grants an unlimited resource
budget. Its PromQL and TimeSeries discussion explicitly retains experimental
compatibility gaps; storage adoption is not drop-in dashboard/alert parity.

NVIDIA's [TAO/DeepStream inspection example](https://developer.nvidia.com/blog/build-a-real-time-visual-inspection-pipeline-with-nvidia-tao-6-and-nvidia-deepstream-8/)
illustrates a separate quality/resource tradeoff. Its ConvNeXt teacher plot
places the distilled ResNet34 above the undistilled ResNet34 baseline but below
the teacher in mAP. A smaller student improving its own baseline does not
preserve teacher accuracy automatically. Classification accuracy and detection
mAP also have different datasets and denominators.

Pin the accepted quality floor, defect classes, split and leakage controls,
model/precision, hardware, arrival rate and latency limit before accepting an
edge deployment. Measure decode, preprocessing, transfer, inference,
postprocessing and consumer output. Parameter count, generated service code
and an exposed endpoint do not prove real-time throughput or production
readiness. No dataset, model weights, training, inference or service was run.

### Share representation while specializing work at the constrained phase

Google's [on-device LLM account](https://developers.googleblog.com/large-language-models-on-device-with-mediapipe-and-tensorflow-lite/)
was read with three literal blocks and its model, measurement, performance and
execution figures. Prefill and decode share weights and KV state, while using
different dequantization strategies: prepare floating-point weights ahead of
compute-heavy prefill, but fuse unpacking with the memory-bound decode kernel.
Sharing representation can remove duplicated state while forfeiting some
per-operator layout optimization; the source explicitly required new kernels.
Its fixed maximum cache and skipped calculations do not make context unbounded.

**Proposed transfer:** identify the repeated bytes and each phase's limiting
resource before selecting a shared layout. Measure memory saved, conversion
work, queueing, first result, later results and quality under one frozen workload.
Keep precision, cache capacity and device restrictions explicit. The 2024
experimental API, premium-device charts and malformed typographic quotes in
examples are historical source evidence, not current compatibility or local
speed proof. Two demonstrations now resolve to single-frame PNGs: they provide
no complete moving demonstration or sustained latency measurement. The table's
maximum-tokens/prefill formula is its stated approximation, not a general
first-token identity independent of actual prompt length and overhead.

Google's [FELIX account](https://research.google/blog/introducing-felix-flexible-text-editing-through-tagging-and-insertion/)
adds a different work-deletion mechanism: retain and reorder reusable input,
then generate only missing spans with a masked model. Its three static figures
were read; integral animations and directly cited papers remain pending.
Transfer requires a representation that preserves identity and permits the
required transformations. Pin data size, quality, hardware and batch size:
the full-data autoregressive comparator wins quality in the displayed fusion
experiment, while its latency is higher. The reported ninety-fold speedup is
not proof that this decomposition wins arbitrary generation or local tasks.

### Idle compute only when deferred work and wake-up meet the contract

The Korean [Musinsa account](https://clickhouse.com/ko/blog/musinsa-customer-data-platform-ko)
and four directly cited ClickHouse manuals extend the earlier Japanese account.
The [idling manual](https://clickhouse.com/docs/products/cloud/features/autoscaling/idling)
states that paused compute still incurs storage and backup charges, may delay
or time out connections, and suspends refreshable views and S3Queue consumption.
Parts and ongoing merges can prevent idling; initialization-based idle thresholds
describe permission to pause, not a promised client wake-up latency.

**Proposed transfer:** separate interactive serving from intermittent analysis,
then bound freshness, queue retention, maintenance debt, wake-up delay and retries
before pausing an owner. Test the actual resumed consumer path. The
[scaling manual](https://clickhouse.com/docs/products/cloud/features/autoscaling/vertical)
limits automatic resizing by tier/profile and configured bounds; equal minimum
and maximum settings pin resources. The
[region manual](https://clickhouse.com/docs/products/cloud/reference/supported-regions)
adds private-region exceptions: no automatic scaling or idling. These are
captured current manual claims, not certification, provisioning or observed local
behavior. The [S3 guide](https://clickhouse.com/docs/guides/oss/deployment-and-scaling/separation-storage-compute)
describes a self-managed disk policy with node-local metadata and a separate
replication requirement. A shared object bucket alone does not establish
shared write authority, replication, metadata recovery or cloud-engine parity.
Its commands, example keys, XML and SQL stayed inert.

### Keep local protection independent of shared threat observations

Cloudflare's [7.3-Tbps attack account](https://blog.cloudflare.com/ja-jp/defending-the-internet-how-cloudflare-blocked-a-monumental-7-3-tbps-ddos)
describes anycast distributing traffic, local packet samples producing candidate
fingerprints, streaming counts selecting candidates and expiring eBPF rules
dropping matches. Gossip shares observations while each server retains its own
detection and mitigation path. Nine static figures were read; the system diagram
has obscured right-side labels and remains partial. Technical references remain
pending, and the Japanese prose mislabels AS3462 relative to its figure.

**Proposed transfer:** keep a bounded local response available when shared
intelligence is late. Bound candidate count, sample state, update rate, rule
lifetime and propagation cost; measure false positives and legitimate traffic
through each activation and expiry. Shared suspicion is evidence for a rule,
not permanent authorization to reject work. Source throughput and autonomous
mitigation claims do not establish local capacity or an acceptable error rate.

### Freeze search meaning before trading scan work for an inverted index

ClickHouse's [full-text search GA account](https://clickhouse.com/blog/full-text-search-ga-release)
was read with eleven SQL/output literals and nine static representations.
A token-to-row index removes much scanning but adds write and storage work.
Deterministic token lookup does not imply phrase positions, relevance ranking,
stemming or equivalent matching under a changed tokenizer/preprocessor.

**Proposed comparison:** freeze Unicode/case handling, punctuation, token
boundaries, AND/OR semantics, phrase behavior, nulls and the complete result
oracle. The source examples change predicate forms and use lower versus
lowerUTF8; equal result-row counts cannot establish identical grouped values.
Compare identical results through insertion, materialization, merges, restart,
cold storage and warm caches. Include index build/maintenance, insert throughput,
compressed bytes, temporary space and query tail latency, not just bytes skipped.

The GitHub example is the fastest of three runs with a hot filesystem cache
on a stated 32-core node. Separate it from the 50-TB/59-vCPU experiment.
That experiment's pictured insert rates 15.84M and 11.57M rows/s do not express
the prose's roughly 50-percent reduction; preserve the unexplained difference.
Its storage-size chart and the separate GitHub index-size SQL use different
datasets and units. The quoted storage price and GA/default claims are source
observations, not a local bill, current purchasing advice or deployment proof.
Two integral videos and directly cited index/cache manuals remain unread.

### Collect an attributable workload before inferring an optimization result

Spotify's [XCMetrics account](https://engineering.atspotify.com/2021/1/introducing-xcmetrics-our-all-in-one-tool-for-tracking-xcode-build-metrics)
was read with its architecture, plugin code image and illustrative dashboard.
The path is post-build log discovery, metadata capture, upload, optional object
storage and Redis parsing handoff, then daily-partitioned PostgreSQL and analysis.
A parser alone did not provide continuous collection or historical attribution.

**Proposed measurement contract:** identify the build, source revision, toolchain,
machine, dirty state, cache condition and captured log before comparing durations.
Name completed, failed, cancelled and uncollected builds; count collection coverage
separately from measured performance. Bound raw-log retention, queue age, parsing
cost, retries and ingestion deduplication. A missing thermal-limit field remains
unknown: the illustrated plugin returns an empty dictionary on missing data.
Its post-build shell observation does not prove thermal state during the build.
Dashboard percentiles are explicitly illustrative; one million collected builds
and ten terabytes of data do not establish a causal productivity improvement.
No Swift plugin, container, build hook, backend or source deployment was run.

GitHub's [historical filesystem sharding account](https://github.blog/news-insights/the-library/scaling-lesson-23742/)
adds a separate bounded-fanout mechanism: derive directory levels from a username
hash, with a distinct mount selector. Changing names or moving mounts requires
a stable identity/routing and migration contract. A collision is not resolved by
assuming a hash is unique; preserve the complete repository identity at the leaf.
The source's population-capacity remark is not an I/O, skew, inode or recovery
bound. Its literal paths are examples, and cited HTTP repository/filesystem
references remain unread. No shared drive, repository or mount was inspected.

### Stable coordinates and explicit sampling semantics (source enrichment)

**Evidence boundary.** NVIDIA's [Texture Space Shading article](https://developer.nvidia.com/blog/texture-space-shading),
its three complete static figures, and the [Padlet case](https://clickhouse.com/ja/blog/padlet-jp)
with its complete pipeline figure were read in continuation78.
The Turing white paper, related posts, SIGGRAPH recording and Padlet recording
remain unread. These are documented mechanisms and reported results, not local
GPU, engagement, ingest or query qualification.

**Reuse work by the identity of the computation.** Screen pixels change with
camera position, while a surface's texture coordinates can remain stable.
NVIDIA separates screen-space visibility from texture-space appearance samples:
find visible samples, request the needed texels at a chosen level of detail,
shade missing texels, then sample that result back into the screen.
Spatial, frame-to-frame and stereo reuse can amortize expensive shading.
An eye revealing previously hidden surface still needs new samples.

The transferable hypothesis is to choose a stable identity for expensive work
before adding a broader result cache. Its key must include every dependency
that can change the answer: surface/material, geometry, lighting, view dependence,
LOD and validity generation as applicable. Stable coordinates alone do not make
a changing computation reusable. Visibility sampling and approximation quality
remain independent constraints; reduced shading work is not lower total frame
time unless lookup, invalidation, memory and missing-sample work fit the budget.
Vary geometry, light, camera, occlusion and stereo disocclusion against a frozen
uncached image oracle before accepting reuse. Test error and worst-frame latency
alongside hit rate. The article supplies no universal speedup or invalidation
protocol for a different system.

**Make a heartbeat's meaning explicit.** Padlet reports one event per30seconds
of an active session, daily sums for views/engagement, and mergeable sketches
for distinct visitors. Its figure separates existing views/visitor ingestion
through Magic Hose from engagement through ClickPipes before the common store.
The30second interval bounds sampling resolution, not end-to-end freshness or
proof of attention. Define foreground/active status, event identity, timer gaps,
disconnects, retries, late arrival, overlapping sessions and interval ownership.
Otherwise duplicate heartbeats inflate time and missing heartbeats look like
inactivity. Keep measurement coverage alongside the estimate.

Do not sum finalized distinct counts across overlapping windows. The directly
cited [uniqCombined chapter](https://clickhouse.com/docs/sql-reference/aggregate-functions/reference/uniqcombined)
was read in full: it combines array/hash-table/HLL stages, is approximate,
and uses64bit hashes for Strings but32bit otherwise. Its default precision17
uses about96KiB per large sketch; the documented32bit collision limitation
matters at high cardinality. Bound group count times sketch memory and validate
error on representative identity types. A deterministic approximate result
is not an exact unique-person count. The article's45ms median/690msP99,
8billion monthly events and14requests/second describe its workload, not ours.
Current AggregatingMergeTree/partition DOM examples were also read, but integral
videos, serialized diagrams and client-only query blocks remain pending; those
documents are partial and their example outputs are not executed evidence.

**Proposed check.** At the existing collector/aggregate owner, replay bounded
heartbeats with duplicates, gaps, overlapping windows and late delivery.
Compare interval coverage and sketch error with a small exact oracle, then
measure ingest-to-visible freshness and query latency separately. Preserve the
raw identities needed for correction; neither a fast aggregate nor a heartbeat
alone proves complete, current or semantically accurate engagement.

### Separate lifetimes before changing compaction; measure queueing separately (source enrichment)

**Source boundary.** [Spotify's Cassandra personalization case](https://engineering.atspotify.com/2015/1/personalization-at-spotify-using-cassandra)
and its three current static figures were read in continuation79.
The three old storage.googleapis.com figure links returned404; their contents
were not recovered or assumed identical to the current figures. The cited
Cassandra/compaction manuals remain unread. This is a historical workload report,
not current advice to deploy DTCS, disable repair or set a grace period to zero.

The reported first compaction change disappointed because one table mixed
short-lived TTL rows with long-lived rows. Spotify separated those lifetimes,
then compared SSTables touched per read rather than assuming the new strategy
would fix latency. The reusable experiment is to partition the lifecycle of
data before selecting its compaction policy: enumerate expiration and update
patterns, observe read fanout, isolate a bounded cohort, and measure the
result under a matched workload. A lower fanout is a mechanism-level lead;
acceptance still needs equal required facts, freshness and end-to-end latency.

Keep the observation windows and population with a histogram. The initial
figure omits the text's10-SSTable bucket and starts its vertical axis at100,000;
the later text's1-to2 bucket ratio is about13.8, while the prose gives6–12
depending on host. Those are source differences, not matching controlled runs.
Normalize read counts or compare distributions over matched windows before
attributing improvement. Account for write amplification, tombstones, repair,
recovery and retained history as well as reads.

Spotify explicitly treated some lost profile data as replaceable within minutes.
That weaker durability contract cannot transfer to canonical balances, payments
or an acknowledged mutation log. Its batch and streaming paths also require
an owner for duplicate events and historical-versus-current overwrite semantics;
the diagram alone does not provide that reconciliation contract.

**Pull admission and backlog.** The [GitHub Unicorn article](https://github.blog/2009-10-09-unicorn)
describes ready workers accepting from a shared listening socket, with a master
that manages processes rather than handling requests. Preloading amortizes
initialization, but forked children must own fresh dependent connections;
the directly cited config explicitly reestablishes database/service sockets.
Inherited socket state and copied memory are different ownership questions.

Do not read a larger listen backlog as free capacity. GitHub's single-action,
eight-worker historical test reports different reply rates for1024and2048
backlogs; it does not establish p99 wait, overload fairness or safe memory.
Proposed verification must hold arrivals and service work constant, observe
queue depth and waiting time, and include worker loss and slow clients.
Bound admission and recovery work; a quickly respawned worker is not proof
that its interrupted request had no side effect or can be safely retried.

### Remove transfer boundaries without losing ownership (source enrichment)

**Evidence.** The [chDB introduction](https://clickhouse.com/blog/welcome-chdb-to-clickhouse),
four static figures and all nine code/output blocks were read in continuation80.
The raw DOM includes line-number gutters; the actual81code/output lines were
also read separately with only those gutters excluded. No package, dataset,
query, binding, UDF or remote SQL endpoint was executed or inspected in full.

The source contrasts spawning clickhouse-local per query and copying results
through pipes with exposing a native result buffer through a Python memoryview.
The useful hypothesis is to remove repeated process startup and unnecessary
serialization at the existing computation boundary. It is not a claim that
every query, conversion or DataFrame result is copy-free. Measure process setup,
parsing, encoding, buffer allocation, result materialization and reuse separately;
keep SQL semantics, result schema and failure behavior identical.

The directly cited [Python MemoryView chapter](https://docs.python.org/3/c-api/memoryview.html)
was read in full. GetContiguous can copy noncontiguous input into a bytes object.
GET_BASE can be null for views created from raw memory or a buffer structure,
and GET_BUFFER does not check its argument's type. Read/write behavior depends
on the exporter. A view therefore needs an explicit allocation owner, lifetime,
access mode, shape/strides and invalidation boundary. Null base is not evidence
that a buffer can be freed while consumers still use it; a readonly view is not
a guarantee that every other alias is immutable. Test destruction, reuse,
cancellation, errors, concurrency and noncontiguous inputs before accepting
copy removal. The captured Python3.15.1 documentation is not proof of a
historical chDB build or the local runtime's ABI.

**Advance discovery, then verify reuse.** The [Shopify font-preload case](https://shopify.engineering/how-17-lines-of-code-improved-shopify-com-loading-by-50)
moves discovery of needed fonts ahead of the CSS dependency chain.
Its code image specifies font destination, type and crossorigin. The reported
1.2second/50% text-paint change is from one synthetic desktop/cable profile;
it is not a whole-page, all-device or current-browser speed guarantee.
The accompanying recording remains unread.

The cited preload URL now declares a canonical move to the
[HTML links chapter](https://html.spec.whatwg.org/multipage/links.html#link-type-preload).
The entire current chapter, all19literal blocks and its module graph were read.
It defines reuse by URL, destination, request mode and credentials mode, with
integrity checks during consumption. A matching URL alone can still yield
another fetch; mismatched integrity metadata is an explicit example.
Preload fetches the entire body even if never consumed. Its error entry also
matters: discarding an integrity failure and refetching without validation can
change the security contract. Modulepreload uses the module map and different
processing; its load event does not prove every dependency is ready.
The standard itself flags a browser-behavior discrepancy, so these definitions
are not a tested claim about a particular browser.

Bound eager bytes and competing critical requests; verify actual consumption,
paint timing, font failures and layout behavior across the required profiles.
The directly cited FOIT and Font Face Observer documents were also read.
A prior-visit cookie does not prove that a font remains cached or that the same
font version, face and glyph set are available. Keep fallback text visible and
bind readiness to the required face/glyphs. The historical FOIT example uses
check(), while the observer homepage documents load(); do not silently mix APIs.
The Web Font Loader README DOM was read but its held build badge remains unread,
so that source unit remains partial. Its5second-versus3second timeout statements
also conflict. No browser script, font loader, CSS change or production test ran.

### Case: replace a custom aggregation pipeline only after defining the query and lifecycle cut

**Source evidence.** [Cisco Talos](https://clickhouse.com/blog/cisco) describes moving
from custom ingestion and preaggregation on a self-managed cluster to managed
ingestion and query-time aggregation. Its two diagrams show the removed custom
compute/orchestration stage and aggregate table; they do not prove every transport
leg uses PrivateLink. The reported storage, cost and operator savings are case
claims with different old/new representation and retention bases, not local results.

**Transfer mechanism.** Separate four decisions: the canonical input and replay
cut, physical column/sort/partition layout, ingestion ownership, and aggregation
time. Removing a materialized aggregate is useful only when the frozen query mix,
freshness and resource envelope still pass. Column storage saves unused-column
reads; it does not make every point lookup or row mutation cheap.

The directly cited [partition chapter](https://clickhouse.com/docs/partitions)
makes the physical boundary explicit: one insert can create a part for each
partition; sorting, sparse indexes and compression happen within those parts.
Merges do not cross partitions. Date predicates can prune partitions before a
primary index prunes granules. Without a matching partition predicate, a lookup
can fan out over more parts than an equivalent unpartitioned layout.
Treat partitioning chiefly as an independently owned lifecycle boundary, then
measure its query effect. Do not turn a documentation example's part counts or
milliseconds into a universal cardinality recommendation.

**Acceptance and failure.** Freeze the canonical cutoff, late-update/replay
behavior, representative keys, aggregate definitions, retained history, replica
factor and cold/warm cache conditions. Compare the actual API outputs and p95/p99
latency, scanned rows/bytes, part fanout, freshness, memory and total operating
cost. Cisco's more than 1,000 sampled hash comparisons support sampled parity;
the article's “100%” headline is not exhaustive equality at a sealed cut.
Keep a recoverable old representation until the required stronger parity and
tail/restart oracle passes. Reject the simplification if merge debt, omitted
updates, lifecycle behavior or worst-case lookup fanout breaks that contract.

The [storage/compute separation manual](https://clickhouse.com/docs/guides/separation-storage-compute)
also distinguishes self-managed S3 disks from managed SharedMergeTree.
Its sample declares a cache but points its volume at the underlying disk:
declaring a cache is not evidence that the read path uses it. External object
expiry can break tables whose engine owns those objects; lifecycle ownership
must follow the engine's durable representation.
These are source-backed design constraints, with no production migration,
configuration change, benchmark or adoption established by this research.

### Case: keep partner configuration authoritative while projecting an administration index

**Source evidence.** [Managing Slack Connect](https://slack.engineering/managing-slack-connect/)
describes directed source-team/target-team settings, an organization-level
fallback and code defaults. Source-team sharding keeps one organization's
configuration rows together; a Protobuf payload avoids adding SQL columns for
every preference. The source's Store owns database/cache access, validation,
events and audit logging. Per-preference wrappers isolate transformation and
hooks while the container coordinates them.

**Transfer mechanism.** Separate canonical configuration resolution from the
query representation used by an admin dashboard. Preserve whether an override
is absent or explicitly false, the directed partner identity, validation state
and generation. A blob does not remove schema/version ownership. The directly
cited [MySQL limits](https://dev.mysql.com/doc/refman/8.0/en/column-count-limit.html)
distinguish the 4,096 hard table-column ceiling from InnoDB's 1,017 limit and
independent row/page/encoding limits; moving fields to a blob changes the cost
and validation boundary rather than eliminating it.

Slack reports replacing unbounded multi-table application reads with a
denormalized Solr view for search, sorting, filtering and array fields.
It explicitly accepts about five seconds of indexing delay and needs both live
synchronization and an offline rebuild. That is a historical system choice,
not a universal MySQL-versus-Solr consistency comparison.

**Acceptance and failure.** Keep permission decisions on the authoritative
configuration path unless the contract expressly permits projection lag.
Bound list sizes, search cost, index lag and rebuild work separately.
Rebuild from a named source cut and reconcile updates/deletes arriving during
the rebuild before switching readers. Verify absent/default/explicit values,
opposite partner directions, cache invalidation, malformed preference isolation,
and dashboard behavior during stale or unavailable indexing.
Catching one preference's exception must not silently approve an invalid
security setting; the article does not specify that failure policy.
A cache hit is not evidence that an independent search projection is fresh.

The full article, its application sequence diagram and selected direct manuals
were read. The preceding preference diagram has an unresolved literal URL in
the captured page. No local Store, index, permission decision, rebuild or
production improvement was implemented or verified.

### Cited case: a cache can change which events exist

Google’s [Memcache migration article](https://developers.googleblog.com/how-to-use-app-engine-memcache-in-flask-apps-module-12/) and its directly cited [Module 12 codelab](https://codelabs.developers.google.com/codelabs/cloud-gae-python-migrate-12-memcache) move visit storage and the latest-ten query inside a cache-miss-or-different-latest-visitor branch. This reduces more than read cost: consecutive requests from the same derived visitor can stop creating canonical Visit entities.

The captured code uses one shared cache key, visits, and compares the newest cached row’s visitor with an IP-address/user-agent string. It does not provide an isolated cache per visitor. Another visitor or cache eviction can reopen the write path before the one-hour expiration. Expiration therefore does not guarantee one recorded visit per visitor per hour. Concurrent requests can race; IP/user-agent identity is not authenticated identity. The source’s headline claim of the same output does not prove the same canonical event history.

Transfer rule: before moving a cache in front of a producer, define whether the required fact is every request, a deduplicated event, or the displayed recent list. If every request must survive, keep canonical admission independent of the cached read response. If deduplication is intended, give it an explicit key, concurrency rule, window and owner; a volatile cache’s incidental retention cannot silently define them.

A proposed parity workload is the sequence A, A, B, A; then concurrent A requests, a cache eviction and expiration. Compare stored event identities and timestamps as well as the displayed list. A passing page response or lower database-query count cannot establish event-history parity. This is an inferred verification design, not an executed local benchmark.

The codelab also offers runtime modernization separately from cache-service migration. Its optional Python 3 port changes configuration, SDK dependency and WSGI wrapping; this does not establish that a service replacement is necessary. Current product support, pricing and deployment suitability remain unverified.

Evidence: continuation 84 of technical-blog-blueprints-20261018; primary text and pseudocode image, complete cited codelab text and raw examples, and all three image occurrences (two unique images) read. Tutorial deployment, account/billing actions, code execution, repository downloads and source cleanup commands were not performed. The article’s other directly cited documents and recording remain unfinished; production adoption and effectiveness are unverified.


### Ontology repair and match edges can change the derived fact

Google’s [AudioSet article](https://research.google/blog/announcing-audioset-a-dataset-for-audio-event-research/) reports an ontology defined before collecting labels. Initial quality checks found systematic category confusion, including ordinary words interpreted in different senses. Re-rating confusing categories together led to changed descriptions, merged classes and expanded coverage. Its check of ten examples for most classes is a bounded audit, not proof that every label or class is correct. The article’s tables are image captions; its example-count plot has a logarithmic axis and explicitly omits most classes.

Shopify’s [Global Catalogue account](https://shopify.engineering/leveraging-multimodal-llms) separates source product changes, inferred metadata, candidate matching and canonical reconciliation. Its graph diagram puts a discriminator pipeline before connected components and universal product IDs. The author identifies the failure boundary: one incorrect connection can combine otherwise distinct products into one cluster.

**Proposed transfer:** retain raw entity identity and source revision independently of inferred labels and grouping edges. Version the ontology, inference policy and accepted matching evidence. A category rename, class merge or corrected graph edge may require rebuilding derived records and checking affected consumers; it cannot silently rewrite the source history. A shared derived product ID is not independent proof of real-world identity.

A focused verification workload should contain synonym collisions, ambiguous labels, sparse categories, one deliberately false bridge between otherwise valid clusters and a later edge retraction. Verify cluster membership, downstream fact grain and recovery after correction, not just label accuracy or fewer duplicate-looking records. Test annotations also need an independent truth boundary; model suggestions shown to reviewers can bias acceptance.

Evidence: continuation 85 of technical-blog-blueprints-20261018; both complete article bodies and their available core taxonomy, count, entity, matching and infrastructure figures were read. Google’s dataset gallery illustration has unreadable tiny thumbnail labels; dataset videos were not inspected. The papers, taxonomy dataset/repository and talk remain separately unfinished or excluded at their declared extent. No local grouping/indexer/inference implementation or production gain is claimed.


## 4. Tier 2: Processing (Decode + State Reconstruction)

### Responsibility
Read from the raw mempool, decode events into domain-meaningful structures, reconstruct cumulative state, and write normalized timeseries to protocol-isolated output tables.

### Design Principles

**4.1 Physical Output Isolation**

Each source writes to its own physically disjoint output table. This is the single most important architectural decision in the pipeline. If source α has a bug requiring a data wipe, source β is physically untouchable.

```python
# Poka-Yoke routing table (mistake-proofing)
OUTPUT_TABLES = {
    "SOURCE_ALPHA": "alpha_timeseries",
    "SOURCE_BETA":  "beta_timeseries",
    "SOURCE_GAMMA": "gamma_timeseries",
}

class BaseProcessor:
    @property
    def output_table(self) -> str:
        return OUTPUT_TABLES[self.source_id]  # Hard route — no fallback
```

Log the routing decision before every write cycle:

```
[α-Processor] POKA-YOKE: Output table = alpha_timeseries
```

**4.2 Decode from Raw Hex / Bytes**

Do not depend on external ABI decoders or schema registries in the hot path. Decode directly from raw bytes using offset maps:

```
Event: Transfer(from, to, amount)
  from   = payload[0:64]     # First 32-byte word
  to     = payload[64:128]   # Second word
  amount = payload[128:192]  # Third word
```

This eliminates the web3/protobuf dependency in the critical path and provides 10,000x+ throughput improvement over reflection-based decoders.

**4.3 Stateful Accumulation**

Many domain models require cumulative state (running balances, index tracking, compounding). The processor maintains in-memory accumulators seeded from the database:

```
┌─────────────────────────────────────────┐
│  Accumulator State (per entity)         │
│  ─ total_supply = Σ(deposits) - Σ(withdrawals)
│  ─ total_borrow = Σ(borrows) - Σ(repayments)
│  ─ index = latest_index_update          │
│  ─ last_event_seq = cursor position     │
└─────────────────────────────────────────┘
```

**Genesis Anchoring:** For sources that launched with pre-existing state (migrations, protocol upgrades), do not initialize accumulators at zero. Query the source at a known "genesis anchor" sequence and seed from there.

**4.4 Processor Cursor Independence**

The processor maintains its own cursor, separate from the collector:

```
processor_state:
  source_id              String
  last_processed_seq     UInt64
  updated_at             DateTime
```

The gap between `collector.last_collected_seq` and `processor.last_processed_seq` is the **processing lag**. If processing lag grows unbounded, the processor is the bottleneck.

**4.5 Normalized Output Schema**

All source-specific processors emit rows conforming to a single canonical schema:

```
Normalized Timeseries Row:
──────────────────────────
  timestamp        DateTime
  source_id        String          # Which source produced this
  entity_id        String          # Unique entity within source
  metric_1         Float64         # Domain-specific metric
  metric_2         Float64
  ...
  inserted_at      DateTime        # Write timestamp for upsert resolution
```

### Source evidence: optimize the measured stage without changing its meaning

The fully read [Netflix logging account](https://clickhouse.com/blog/netflix-petabyte-scale-logging)
and its architecture figure describe three different interventions: generated
lexing for repeated log normalization, an encoder for ClickHouse's native
protocol, and hashing tag keys across 31 maps to reduce lookup scans. The source
reports 216 to 23 microseconds for fingerprinting and distinguishes filter-only
from filter-plus-projection results. Its encoder was described as roughly at
parity with RowBinary throughput, with CPU and allocation benefits and further
work remaining. Do not turn that account into one universal throughput gain.

**Proposed processor checks:** move repeated interpretation into a compiled
normalizer only when its token and fingerprint semantics match the original
on an independently specified workload. Preserve raw events at their existing
owner. Bound message length and malformed-input work; test unicode, escaping,
numeric boundaries and values that should share or retain distinct identities.
A faster fingerprint that groups unrelated incidents changes the product.

**Proposed storage checks:** bind a custom encoder to an explicit format/version
contract, round-trip boundary values through an independent decoder and inspect
accepted rows. Preserve timestamp units, nulls, arrays, maps and duplicate-key
semantics. Freeze batch shape, compression and server settings while measuring
CPU, allocation, network bytes and durable ingest. The source's brief format
description is not a wire specification. For map sharding, make the hash and
shard count a versioned write/read contract. Test every key, missing versus
empty values, collisions, and filter-plus-projection parity; bound added storage
and read fanout. Choose shard count from measured cardinality and skew rather
than copying 31. No local encoder, migration or performance test was run.

### Failure Modes & Mitigations

| Failure | Impact | Mitigation |
|---------|--------|------------|
| Decode error (malformed event) | Single event lost | Dead-letter queue + continue processing |
| State drift (missed event) | Cumulative metrics diverge | Periodic RPC/source audit at pinned sequences |
| Cross-source contamination | Wrong table receives data | Poka-Yoke routing table (compile-time enforcement preferred) |
| Processor crash mid-batch | Partial writes | Cursor advances only after full batch commit |

---

## 5. Read Unification Layer

### The Problem
Downstream consumers (APIs, dashboards) need a single table to query across all sources. But writing all sources to a shared table creates the blast-radius problem.

### Solution: Write Isolation + Read Unification

**Option A: Merge Engine View (ClickHouse)**

```sql
CREATE TABLE canonical_serving AS alpha_timeseries
ENGINE = Merge(currentDatabase(), '^(alpha|beta|gamma)_timeseries$')
```

The Merge engine creates a virtual table that dynamically `UNION ALL`s the underlying tables. Reads see a unified table; writes are physically impossible through the view.

**Option B: Mirror-on-Write**

Each processor writes to both its isolated table AND a canonical serving table:

```python
def merge(self, ch, decoded_rows):
    # 1. Write to isolated table (source of truth)
    write_to(self.output_table, rows)
    
    # 2. Mirror to canonical serving table
    write_to("canonical_serving", rows)
```

This adds write amplification but avoids query-time UNION overhead.

**Option C: Change Data Capture**

Use CDC (e.g., ClickHouse Materialized Views on isolated tables) to automatically propagate inserts to the canonical table:

```sql
CREATE MATERIALIZED VIEW mv_mirror_alpha TO canonical_serving
AS SELECT * FROM alpha_timeseries;
```

### Recommendation

Choose the unified read or derived-copy path from measured read cost, write fanout and recovery requirements. A mirrored copy needs explicit reconciliation and deletion semantics; its extra writes are not automatically negligible. Keep the isolated source authoritative for audits and supported replay.

---

### Source evidence: unify investigation while preserving workload boundaries

The directly cited [ClickStack launch](https://clickhouse.com/blog/clickstack-a-high-performance-oss-observability-stack-on-clickhouse)
and [Cloud integration account](https://clickhouse.com/blog/announcing-clickstack-in-clickhouse-cloud)
describe collection, storage and a purpose-built UI as separate responsibilities.
Their text and five static figures were read; three animations remain unfinished,
including one held by the exact response-size guard. These sources describe
wide events for contextual investigation and shared storage with separate compute
for observability and analytics. They do not establish local workload isolation.

**Proposed transfer:** keep stable event, request and entity identities available
for correlation through the existing read owner, with explicit grain, time and
authorization boundaries. Co-location does not merge schemas, ownership or access
rights. Bound join cardinality, scanned columns and bytes, concurrent queries
and impact on ingestion. Compare mixed-workload latency, freshness and backlogs
before and after any resource split; distinct endpoints alone do not prove
independent capacity. Retain the original pipeline and serving invariants.

### Source evidence: representation changes must reach every consumer

ClickStack's [July 2025 update](https://clickhouse.com/blog/whats-new-clickstack-july-2025)
describes Map-to-JSON support across the client, exporter, schema, query builder
and nested UI rendering. The new schema is incompatible with the old one; the
source offers a separate data source or migration. Its reported 9x query gain
reads fewer attribute bytes while processing the same rows. This is a selected
workload claim, with live query results and the CSV animation still uninspected.

**Proposed transfer:** bind producer encoding, stored schema, query expressions
and rendered values to a compatible generation. Verify dotted literal keys versus
nested objects, strings versus numbers, missing versus null, arrays and casts on
independently specified records before migration. Preserve an admitted old read
path and recovery data until consumer parity passes. An enabled collector flag
alone cannot establish end-to-end support. Measure scanned bytes, allocations,
ingest pressure and consumer latency separately; no local migration was run.

The [August update](https://clickhouse.com/blog/whats-new-in-clickstack-august)
aligns latest-result queries with a bucketed timestamp sorting key. Its generated
example uses the same name on every row; prose mentions a name sorting component
that the final SQL omits. **Proposed check:** prove the requested chronological
order, ties and pagination independently for varying intermediate key values
before accepting reduced scans. Freeze time filters, row limits and data snapshot
and compare ordered identities as well as bytes and latency. A smaller LIMIT or
a displayed row-count reduction does not establish correct latest results.
The article text and static figures were read; its animations and interactive
query results remain unfinished. Source SQL was read as data and never executed.

NVIDIA's [sequence-alignment example](https://developer.nvidia.com/blog/accelerated-sequence-alignment-for-protein-design-with-mmseqs2-and-nvidia-nim/)
reuses one alignment while changing the template input for two downstream
predictions. Both inline figures are now read; the code contains a truncated
sequence and was not executed. **Proposed transfer:** reuse expensive preparation
only under a key covering exact input, database revision, algorithm and options;
bind each downstream result to that artifact and its changed parameters.
A shared entity name cannot establish compatible inputs. Bound artifact size,
retention and fanout, and reject missing template slices explicitly. The picture
shows fewer models than its caption names; it does not validate a larger workflow
or the source's speed, cost and accuracy claims. Cited papers remain unread.

## 6. Tier 3: Pre-Aggregation

### Responsibility
Maintain materialized rollups at multiple time resolutions (hourly, daily, weekly) to bound analytical query work. A sub-100ms latency target needs qualification against the selected ranges, grain, parts, bytes, concurrency and freshness; rollups alone do not guarantee it.

### Design Principles

**6.1 Aggregation Tiers**

```
Raw timeseries  ──▶  Hourly rollup  ──▶  Daily rollup  ──▶  Weekly rollup
(~1M rows/day)      (~24K rows/day)     (~1K rows/day)     (~150 rows/day)
```

Each tier reduces cardinality by 10–100x. API queries route to the appropriate tier based on the requested time range.

**6.2 Materialized Views (Streaming Aggregation)**

Prefer streaming MVs that trigger on INSERT, not batch rebuilds:

```sql
CREATE MATERIALIZED VIEW mv_hourly_agg
TO hourly_agg_table
AS
SELECT
    source_id,
    entity_id,
    toStartOfHour(timestamp)          AS ts,
    avgState(metric_1)                AS metric_1_avg,
    maxState(metric_2)                AS metric_2_max,
    argMaxState(metric_3, timestamp)  AS metric_3_latest
FROM canonical_serving
GROUP BY source_id, entity_id, ts
```

**6.3 AggregatingMergeTree (ClickHouse-Specific)**

Use `AggregatingMergeTree` with `-State` / `-Merge` combinator functions for incremental aggregation. This allows multiple INSERTs to the same `(entity_id, ts)` bucket to be merged at query time without re-scanning raw data.

```sql
-- Writing (via MV):  avgState(metric) → stores intermediate state
-- Reading (in API):  avgMerge(metric_state) → produces final result

SELECT
    entity_id,
    ts,
    avgMerge(metric_1_avg) AS metric_1
FROM hourly_agg_table
WHERE ts >= '2025-01-01'
GROUP BY entity_id, ts
ORDER BY ts
```

**6.4 Fallback: Full Rebuild**

Rebuild into an isolated aggregate generation from source facts with verified coverage. Reconcile concurrent and late inserts before publishing it; retain the previous generation until recovery is checked. The following illustration assumes a disposable isolated target, not a live serving table. Use the [fenced migration owner](12-fenced-online-data-migration.md) for the cut and consumer transition:

```python
def rebuild_aggregates(ch):
    ch.command("TRUNCATE TABLE hourly_agg_table")
    ch.command("""
        INSERT INTO hourly_agg_table
        SELECT source_id, entity_id, toStartOfHour(timestamp) AS ts,
               avgState(metric_1), ...
        FROM canonical_serving
        GROUP BY source_id, entity_id, ts
    """)
```

**6.5 TTL Policies**

Apply data retention policies at each tier:

```
Raw timeseries:      6–12 months (highest storage cost)
Hourly rollups:      18–36 months
Daily/Weekly:        36–72 months (minimal storage)
```

---

### Source evidence: retention and insert-triggered projections have separate owners

The full [TTL account](https://clickhouse.com/blog/using-ttl-to-manage-data-lifecycles-in-clickhouse)
describes asynchronous expiry, eager copying into an independent history table,
grouped compaction, recompression and resetting expired columns to defaults.
A configured expiry is not proof that background processing has removed a row.
Its history example copies at insertion; it does not move rows only when old.
Creating that history table from the source schema can also copy its TTL.

**Proposed retention check:** distinguish eligibility, observed removal, serving
visibility, copied targets and recovery coverage. Define retention independently
for every required copy. Column expiry to a default must remain distinguishable
from an originally empty or zero value when consumers need that provenance.
Grouped compaction changes grain; an arbitrary retained timestamp is not an
event timestamp. Keep replay coverage before allowing raw-history retirement.
The source's timer, compression and storage suggestions are historical guidance,
not verified capacity or deletion deadlines for another deployment.

The full [materialized-view account](https://clickhouse.com/blog/using-materialized-views-in-clickhouse)
and all seven figures separate the insertion trigger from its stored target.
The JOIN example reacts to source inserts, not changes in the joined lookup.
The TTL account also shows that source expiry leaves its copied history intact.
**Proposed projection contract:** enumerate triggering writes, lookup revisions,
missed join rows, corrections and deletion propagation before calling a target
current. A Null source has no retained source rows for replay. Preserve a
separate admitted replay owner if recovery requires those inputs.

Mergeable aggregate states must be finalized at the requested query grain;
background merging alone does not make every stored row a complete aggregate.
Verify split batches, repeated delivery, weighted averages and integer width
against independently specified expected facts. Bound per-view insert CPU,
parts, bytes and recovery fanout rather than copying a suggested view count.
The source's 38-versus-32 printed output rows do not prove exhaustive parity.
Its transformation target omits hits while its SELECT includes it, and its
character-class filter does not state a whole-string validation contract.
Treat these examples as mechanism evidence, not verified executable templates.
No SQL, dataset scan, table creation, TTL or migration was executed here.

The current [SummingMergeTree document](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/summingmergetree)
was also read in full. It explicitly allows equal sorting keys in separate
parts, arbitrary values for unsummed non-key columns, and removal of rows whose
summed values are all zero during merges. Its FINAL behavior preserves such
zero rows, and nested-map behavior depends on selected columns. **Proposed
consumer check:** compare grouped facts and the expected entity population
before and after merges, including zero-valued rows, missing entities, tuples
and projected column subsets. Physical row presence is not a stable state oracle.

The full [Null-engine document](https://clickhouse.com/docs/reference/engines/table-engines/special/null)
confirms that the original input is discarded even when a view consumes it.
The [AggregatingMergeTree body](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/aggregatingmergetree)
was read completely, including its examples; an embedded technical recording
remains unread. It describes implementation-specific aggregate-state bytes and
an option that shifts per-row aggregation from insertion to later merging.
Bind stored states to their compatible representation and finalize them for the
consumer. Moving work to merges changes its owner and backlog; it does not remove
the work or provide a universal latency gain. The example's unique_users field
uses max in one tuple demonstration: names do not define an aggregation contract.
No OPTIMIZE, table write, code execution or local engine qualification was run.

The full current [any](https://clickhouse.com/docs/reference/functions/aggregate-functions/any),
[AggregateFunction type](https://clickhouse.com/docs/reference/data-types/aggregatefunction)
and [combinator](https://clickhouse.com/docs/reference/functions/aggregate-functions/combinators)
documents refine the same contract. any selects the first encountered value,
not necessarily the earliest event, skips nulls by default and can return a type
default on empty input. Conditional aggregates and OrDefault can also return
zero without qualifying rows. **Proposed check:** preserve expected coverage,
matching input count, null policy and the mathematical aggregate separately.
Choose explicit empty-input behavior; an OrNull result still does not explain
why required source data is absent.

The function, parameters, argument types and session input mode define stored
states; state, value and array input modes do not mean the same thing.
MapState ordering need not be invariant for equivalent input. Compare finalized
facts under a compatible schema rather than raw state bytes as the whole parity
or duplicate-detection oracle. Value-Distinct aggregation also cannot replace
source-identity deduplication: separate events can legitimately carry equal
values. Test array-wide versus per-position aggregation, tuple argument order,
duplicate map keys and half-open resampling boundaries before composing these
operators. These are proposed consumer and replay checks, not local SQL results.

The complete current [TTL guide](https://clickhouse.com/docs/concepts/features/operations/delete/ttl)
describes a minimum delay between TTL merges while also saying rules apply at
least every four hours. Preserve that wording conflict; neither a setting nor
this prose proves a deletion deadline. Its rollup keeps sum/max accumulator
columns initialized from raw hits. **Proposed check:** repeat compaction with
late arrivals and compare the accumulated sum/max to an independent raw-input
oracle before retiring detail. Disk and volume names also do not prove separate
devices or additive capacity; verify physical storage ownership when budgeting
movement, recompression and temporary copies.

The complete current [CREATE VIEW specification](https://clickhouse.com/docs/reference/statements/create/view)
separates insert-triggered, refreshable and temporary views. It describes
insert failures that can leave blocks in destination tables, and an
ignore-errors setting that can return success with incomplete downstream
delivery. **Proposed delivery check:** reconcile source and every required target
by accepted identity and generation after a failure or retry. Qualify actual
deduplication settings and retention windows; a source INSERT result alone does
not prove complete, duplicate-safe projections. Destination mapping uses column
names and can silently default missing fields, including non-nullable ones.
Verify explicit aliases, required fields and values at the consumer.

Refresh replacement, append and committed-row incremental refresh have different
publication semantics. The source says slow schedules skip timeslots and do not
build a backlog of missed refreshes; dependency completion is not exactly one
dependent run per upstream run. Bind visible generation, covered input frontier,
dependency readiness and publication time separately. Budget refresh execution
and retries, and test failure midway through appends and during server restart.
A scheduled job, completed refresh or recent next-refresh label is not a source
coverage oracle. Temporary namespace shadowing and stored SQL-security defaults
also belong to the resolved query contract. These are current captured source
claims and proposed checks; no SQL, grant, disk move or service change ran.

The complete current [CREATE DICTIONARY entry](https://clickhouse.com/docs/reference/statements/create/dictionary)
distinguishes cached from non-cached enumeration: SELECT over a cached dictionary
returns only cached data; non-cached enumeration returns all data stored there.
Neither result independently proves complete upstream reference coverage.
**Proposed enrichment contract:** retain source population/coverage, dictionary
generation, key presence, selected attribute value and refresh outcome separately.
A LIFETIME interval configures refresh; it does not prove a successful refresh
or a freshness deadline. Qualify missing-key and stale-reference behavior at the
actual consumer before materializing an enrichment into durable aggregates.

This is the publisher's current replacement for an older external-dictionary
link. The historical manual and its linked layout/source/lifetime chapters were
not recovered by reading this entry. Its general efficiency guidance is not a
measured local JOIN-versus-lookup result. No dictionary, grant or cloud action ran.

The full current [Map type](https://clickhouse.com/docs/reference/data-types/map)
and [Map function reference](https://clickhouse.com/docs/reference/functions/regular-functions/tuple-map-functions)
retain duplicate keys. A missing-key lookup returns a type default, and a
concatenated map exposes only the first duplicate through bracket lookup.
Pair-membership search considers all entries. **Proposed read contract:** keep
key existence, selected occurrence and key/value correlation explicit. Test a
repeated key with different values and a requested key/value that occur only in
different pairs; independent key and value filters cannot establish the pair.

Bucketed serialization and application-level map sharding move different work
and have different merge constraints. Compare single-key reads, full-map reads,
insert cost and merged versus fresh parts at the same correctness and freshness
gates. The current document's automatic bucketing, thresholds and versioned order
preservation do not establish the historical Netflix setup or a universal gain.
Its broad performance recommendations need the benchmark configuration before
they can justify a local choice.

The function reference also shows default-filled key ranges and partial sorting.
Bound expanded key range, output rows and bytes separately from input size;
generated zeroes are synthetic, not observations of previously missing history.
Preserve full versus prefix ordering in consumer checks. Log key/value extraction
also depends on escaping and unexpected-quote policy; a parser returning an empty
map is not proof that the original event had no attributes. Keep raw identity and
parsing disposition through normalization and verify malformed-input cases.
No parser, query, serialization change or local benchmark was executed.

### Source evidence: the access path bounds candidate work, not record identity

The complete [MergeTree reference](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/mergetree),
[FROM/FINAL reference](https://clickhouse.com/docs/reference/statements/select/from)
and [sparse-index guide](https://clickhouse.com/docs/guides/clickhouse/data-modelling/sparse-primary-indexes)
separate sorting, indexed prefixes, candidate granules, compressed reads and
query-time engine transformations. The guide's 23 diagrams were recovered from
its advertised Markdown representation; they are absent from captured HTML.
A complete representation check also recovered deprecated MergeTree syntax
omitted from HTML. Read all required representations before treating a text
extraction as the full technical document.

**Proposed physical-work contract:** record engine/version, sorting and primary
keys, partition expression, effective query settings, part population, granule
row/byte limits, selected columns and compressed bytes read. A primary key is not
a uniqueness constraint. An explicit shorter primary key must be a prefix of
the sorting key; equal keys can exist across parts, and parts in different
partitions do not merge. Preserve source identity and business grain separately
from either key. A query's starting part snapshot also does not prove that
required later ingestion was published.

Sparse marks select possible matching granules, then per-column marks locate
compressed blocks and offsets. Reading one granule can require a larger
compressed block. Adaptive granularity depends on both row and byte limits;
an oversized row can exceed the byte setting. Compare selected marks, actual
rows/bytes, decompression, index memory and total latency at the same output
and freshness oracle. A small returned result does not imply little source work.

The guide's binary-search and generic-exclusion examples show why a later key
column depends on preceding-key runs and cardinality. Lower-cardinality prefixes
can improve local ordering and compression for a particular workload; that is
not a universal key-order rule. A deterministic non-injective expression or
probabilistic skipping index may reject impossible ranges while admitting false
positives. Reapply the original predicate and verify results independently.
Expression monotonicity, predicate polarity, token/ngram length and correlated
values determine whether a proposed pruning mechanism is applicable. Keep
hash/fingerprint collision assumptions separate from event identity.

An additional table, insert-triggered materialized view and projection provide
different maintained access paths. Their write, merge, materialization, storage
and recovery costs remain real. Qualify actual plan selection, historical parts
and mutation/deletion behavior before relying on an alternate path. The current
MergeTree reference describes lightweight projections using part offsets and a
limitation with FINAL; the guide includes historical projection limitations.
Neither document establishes the other version's capability or a local result.
Measure the deployed combination before adopting either as an architecture rule.

FINAL applies engine-specific transformations while reading; it is not a unique
event constraint, durable compaction receipt or general business-grain oracle.
It can add primary-key reads, compute and memory. Bind query/session final
settings and max_final_threads to the comparison, then test split parts, duplicate
delivery, missing groups and zero-valued rows against expected consumer facts.
Do not substitute FINAL for the explicitly required aggregate finalization or
identity reconciliation.

The guide's runtime examples use ClickHouse22.2.1 on an M1Pro/16GB machine with
one-part and disabled adaptive-granularity/index-compression assumptions. Its
39x-versus-3x compression illustration concerns one column, not whole-system
cost. Some diagrams change literal hash/fingerprint values between tables,
reverse cardinality labels or place a URL under an integer column; they do not
prove exhaustive tuple parity. Preserve the useful mechanism and the source
limits. These are source-backed mechanisms and proposed checks; no SQL, dataset,
index change, OPTIMIZE or local performance experiment was executed.

The complete current [insert-strategy guide](https://clickhouse.com/docs/concepts/best-practices/selecting-an-insert-strategy)
and its two diagrams separate client batching, transport encoding/compression,
server parsing/sorting and part creation. Server-side batching moves the work
and retained memory; it does not eliminate them. Async buffers are per node and
query-shape/settings combination. **Proposed ingestion bound:** count the actual
buffer population, decoded bytes, flush triggers, in-flight requests, queue age
and all downstream view work before choosing a batch or concurrency setting.

A flush can create at least one part per affected partition and more parts
when block limits split the batch. The full
[part-limit troubleshooting guide](https://clickhouse.com/docs/resources/support-center/knowledge-base/troubleshooting/exception-too-many-parts)
distinguishes per-partition and table-wide active-part limits. Observe created
parts versus net removal by completed merges, partition fanout, free space and
merge contention. Larger batches cannot repair an unsuitable partition key,
and raising a part limit cannot create merge capacity. A cleared failure counter
or temporarily delayed exception is not recovery: verify stabilized backlog,
accepted-input coverage, freshness and the actual consumer result.

The strategy guide qualifies retry deduplication by engine, retained deduplication
log, settings, identical batch content/order and version. Its general earlier
idempotency wording is broader than those conditions. Current async behavior is
described for26.2 onward, including per-query deduplication inside a shared flush;
that does not prove the older article's behavior or an unqualified guarantee for
every view. Test replay after response loss, window expiry and split batching
against expected input identities and each required target.

Waiting for an async flush and returning after memory admission have different
receipts. Data is not queryable before flush, and parsing/type errors can reject
a whole buffered query later. Bind actual return mode, flush outcome and consumer
publication separately. An INSERT SELECT can also fall back to a synchronous
path when its async eligibility conditions fail. Qualify the route taken rather
than infer its latency or cancellation contract from a global async setting.
The guide's batch sizes, query rates and codec benchmarks are workload-specific
recommendations; no insert, flush, query or local performance test ran here.

The exact versioned [trace-data recipe](https://gist.github.com/gingerwizard/1b8755a86621fd492bbd28cfab84603c/raw/e018af3cc5e7639c9897464cc2ad9471df11c166/trace_data.md)
was read in full, with both SQL blocks matching its rendered file. It defines
a table and dataset import; it does not define the load generator's traffic mix.
Its optional secondary indices, codecs, partitioning, three-day TTL and ordering
expression belong in a frozen workload manifest before comparing ingest cost.
Nanosecond timestamp storage also does not make a seconds-resolution sorting
expression a unique or fully ordered event identity.

The literal recipe lacks a separator before its first INDEX declaration and
uses DateTime64(9) for the target timestamp but DateTime(9) in the import schema.
Preserve those source discrepancies and qualify the executable schema before
using it as a template. The integer Duration field likewise needs an explicit
unit at the consumer. No SQL parser/runtime result, table creation, dataset scan
or load-test performance was established by reading this file.

### Source evidence: temporal SQL examples require semantic oracles

The fully read [time-series article](https://clickhouse.com/blog/working-with-time-series-data-and-functions-ClickHouse)
uses any(value) for gauges and window functions for trends/cumulative totals.
An arbitrary encountered gauge value is not necessarily the latest observation.
The printed lag/cumulative windows have no ORDER BY inside OVER; an outer result
sort is not an explicit window-order contract. **Proposed check:** fix series
identity, event-time ordering, tie-breaking and initial-value policy, then test
shuffled input, equal timestamps, late arrivals and multiple series.

Its claimed 18:00-offset rolling-day example uses dateDiff('day', base, time);
the printed totals match the earlier calendar-day totals. This does not
establish elapsed 24-hour windows anchored at 18:00. Test values on both sides
of the intended boundary, midnight and daylight-saving transitions, with an
explicit timezone/origin. WITH FILL zeroes and interpolated values also need
observation provenance. The gauge example marks an 11:00 row filled despite
showing an actual 11:32 sample; equal displayed values cannot identify imputation.
These are source discrepancies and proposed checks, not executed SQL findings.

Its optimized table changes types, codecs and ordering together. The displayed
11.09-to-1.68 GiB comparison is about 6.6x, despite the prose saying ten times;
query changes are similarly confounded. The logs article also excludes sparse
labels/annotations from its compression comparison and explicitly rejects using
those results to rank agents. Freeze included fields, identities, type bounds,
workload, storage and resource settings before attributing a local gain.
A historical sample maximum does not bound future counter/aggregate growth.

The complete current [Date](https://clickhouse.com/docs/reference/data-types/date),
[DateTime](https://clickhouse.com/docs/reference/data-types/datetime) and
[DateTime64](https://clickhouse.com/docs/reference/data-types/datetime64) entries
make the wire parser part of the temporal contract. DateTime stores epoch seconds;
DateTime64 stores signed ticks whose scale follows precision. Timezone metadata
governs string parsing, display and calendar calculations, not a separate timezone
for each row. Preserve numeric instant, wire unit, precision, timezone and source
identity rather than treating a formatted local time as a unique event key.
The current specifications describe DST overlaps/gaps and historical timezone
limitations. Test repeated/nonexistent local times and precision-dependent
range edges against the actual deployed parser and timezone database.

DateTime64's printed inserted event 1 has a whole-second timestamp, but a later
fractional equality example returns it at .123 without showing another write.
Preserve that source inconsistency; the displayed results are not an independent
round-trip oracle. The Date entry also distinguishes a partial final year from
a fully supported year. A smaller type's benchmark advantage does not justify
discarding required time range, resolution or timezone semantics.

## 7. API Serving Layer

### Design Principles

**7.1 Query Routing by Time Range**

```python
def resolve_table(requested_range_hours: int) -> str:
    if requested_range_hours <= 48:
        return "canonical_serving"      # Raw resolution
    elif requested_range_hours <= 720:   # 30 days
        return "hourly_agg_table"
    elif requested_range_hours <= 8760:  # 1 year
        return "daily_agg_table"
    else:
        return "weekly_agg_table"
```

**7.2 Freshness Envelope**

Every API response includes a freshness metadata block:

```json
{
  "freshness": {
    "ready": true,
    "status": "ready",
    "generated_at": 1715087363,
    "source_lags": {
      "alpha": { "collector_lag": 3, "processing_lag": 0 },
      "beta":  { "collector_lag": 12, "processing_lag": 5 }
    }
  }
}
```

This allows clients to make informed decisions about data staleness.

**7.3 Latest-Snapshot Table**

For dashboard "current values" widgets, maintain a separate snapshot table with one row per entity, updated on every processing cycle:

```sql
CREATE TABLE entity_latest (
    source_id    String,
    entity_id    String,
    timestamp    DateTime,
    metric_1     Float64,
    ...
    inserted_at  DateTime DEFAULT now()
) ENGINE = ReplacingMergeTree(inserted_at)
ORDER BY (source_id, entity_id)
```

This avoids expensive `argMax` scans over the full timeseries for "what's the latest value?" queries.

---

## 8. Forward-Fill Strategy

### The Problem
Event-driven sources emit data only when state changes. Between events, the timeseries has gaps. Dashboards and charts expect contiguous hourly data.

### Solution: Gap-Aware Forward Fill

```
Physical events:     E₁ ──── gap ──── E₂ ──── gap ──── E₃
                     t=0    t=1..5    t=6    t=7..10   t=11

After forward-fill: E₁  F  F  F  F  F  E₂  F  F  F  F  E₃
                    t=0  1  2  3  4  5  t=6  7  8  9  10  11

Where F = forward-filled row (carries E's values, optionally with compounding)
```

### Implementation

```python
def forward_fill_hourly(df, source_id, compound=True):
    for entity_id in df["entity_id"].unique():
        entity_rows = df[df["entity_id"] == entity_id]
        
        # Build complete hourly range
        full_range = pd.date_range(
            start=entity_rows["timestamp"].min(),
            end=entity_rows["timestamp"].max(),
            freq="h",
        )
        
        # Merge actual data onto template
        template = pd.DataFrame({"timestamp": full_range})
        merged = template.merge(entity_rows, on="timestamp", how="left")
        
        # Forward-fill from last known values
        merged = merged.ffill()
        
        # Optional: compound interest during gaps
        if compound:
            is_gap = merged["is_physical_event"] == False
            merged.loc[is_gap, "balance"] *= (1 + merged.loc[is_gap, "apy"] / 8760)
```

### When to Skip Compounding

- **Physical accounting systems** (e.g., Morpho Blue) where interest is explicitly emitted as events — compounding would double-count.
- **Snapshot-based sources** where each event already reflects the complete state.

---

## 9. Operational Runbook

### Health Metrics

| Metric | Formula | Alert Threshold |
|--------|---------|-----------------|
| Collector lag | `source_head - last_collected_seq` | > 10 minutes of events |
| Processing lag | `last_collected_seq - last_processed_seq` | > 50K events |
| Part count (ClickHouse) | `SELECT count() FROM system.parts WHERE active` | > 3000 per table |
| Insert rate | Events per second sustained | < 50% of baseline |
| State drift | `abs(reconstructed_value - source_rpc_value)` | > 1% |

### Common Operations

**Reprocess a source from scratch:**
```sql
-- 1. Reset processor cursor
DELETE FROM processor_state WHERE source_id = 'alpha';

-- 2. Clear derived data (isolated — other sources unaffected)
TRUNCATE TABLE alpha_timeseries;

-- 3. Clear mirrored data for this source only
DELETE FROM canonical_serving WHERE source_id = 'alpha';

-- 4. Restart processor — it will replay from genesis
```

**Add a new source:**
```
1. Create raw_events_gamma table (copy schema from existing)
2. Create gamma_timeseries table (same schema as canonical_serving)
3. Implement GammaCollector (extends BaseCollector)
4. Implement GammaProcessor (extends BaseProcessor)
5. Add to OUTPUT_TABLES routing map
6. Register in daemon loop
7. If using Merge engine, update regex: '^(alpha|beta|gamma)_timeseries$'
```

**Verify state accuracy:**
```
1. Pick a random sequence checkpoint
2. Replay events from genesis to checkpoint in isolation
3. Compare reconstructed state against source's native query at that checkpoint
4. Acceptable drift: < 0.01% for financial data
```

---

## 10. Technology-Agnostic Mapping

This architecture is not ClickHouse-specific. Here's how the components map to other stacks:

| Concept | ClickHouse | PostgreSQL | Apache Kafka + Flink | AWS |
|---------|-----------|------------|---------------------|-----|
| Raw mempool | ReplacingMergeTree | Table + UPSERT | Kafka topic | Kinesis + S3 |
| Isolated timeseries | ReplacingMergeTree | Partitioned table | Keyed state | DynamoDB / Timestream |
| Merge view | Merge engine | UNION ALL view | — | Athena federated query |
| Pre-aggregation | AggregatingMergeTree + MV | Materialized view (pg_cron) | Flink windowed aggregation | Redshift MV |
| Latest snapshot | ReplacingMergeTree | Table + UPSERT | KTable | DynamoDB |
| Cursor state | ReplacingMergeTree | Table + UPSERT | Consumer group offsets | DynamoDB |

---

## 11. Decision Framework

### When to Use This Architecture

✅ **Good fit:**
- High-throughput append-only event sources (>10K events/sec)
- Multiple heterogeneous sources that must be queryable through a unified API
- Domain logic requires stateful reconstruction (running balances, indices)
- Read patterns span multiple time horizons (real-time + historical analytics)
- Sources have independent reliability characteristics and failure modes

❌ **Over-engineered for:**
- Single source with simple schema
- Sub-second latency requirements (use streaming / CQRS instead)
- Small data volumes (<1M events total)
- Sources that already provide pre-computed aggregates

### Scaling Vectors

| Bottleneck | Solution |
|-----------|----------|
| Collection throughput | Parallelize collectors per source (shard by contract/partition) |
| Processing throughput | Shard processors by entity_id range |
| Query latency | Add pre-aggregation tiers or caching (Redis, CDN) |
| Storage cost | Tiered TTL policies + cold storage offload |
| Source diversity | New source = new collector + processor + isolated table (zero impact on existing) |

---

## 12. Summary: The Three Laws

1. **Law of Separation:** Collectors never decode. Processors never fetch. The API never writes. Each tier has exactly one job.

2. **Law of Isolation:** A bug in source α can never corrupt source β's data. Physical table isolation is non-negotiable. The unified read layer is a mathematical abstraction over disjoint storage.

3. **Law of Replayability:** Any derived state can be reconstructed from the raw mempool. The raw layer is immutable and append-only. Processors are deterministic functions over raw events. Retire derived data only after parity and recovery checks; raw-data TTL must preserve the required replay and consumer coverage.
