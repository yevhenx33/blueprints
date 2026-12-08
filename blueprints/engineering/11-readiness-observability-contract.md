# Readiness and Observability Contract

> A pattern where all data pipelines write structured status rows to a canonical status table, creating a unified health, readiness, and freshness contract consumed by APIs, dashboards, and alerting.

---

## Problem Statement

### Evidence qualification before reusing the examples

The code and schemas below are illustrative, not a verified production recipe.
The reader currently reports ready for an empty source table, treats several
unknown fields as zero, and does not require a separately declared source set.
Its monotone block update cannot represent a legitimate rollback. A fresh status
write also does not establish that the underlying fact advanced. These are
unresolved limitations of the examples; copying them preserves those failures.

A transfer must declare the required source identities and producer-owned
freshness semantics, preserve missing/stale/invalid states, and distinguish
writer heartbeat, fact time, worker liveness and consumer progress. Version the
chain/source identity and recovery epoch when lower heights can be legitimate.

Distributed data systems have multiple independent pipelines: event indexers, price feeds, analytics processors, simulation runners. Each has its own notion of "current state": last processed block, last update time, error state, lag behind source.

Without a canonical status surface:
1. **APIs cannot gate readiness.** The `/readyz` endpoint has no authoritative source for whether data is fresh enough to serve.
2. **Dashboards poll each service separately.** Health monitoring requires per-service integration.
3. **Stale data is served silently.** Users see outdated metrics without warning.
4. **Root-cause diagnosis is slow.** When data is stale, operators must check each pipeline independently.

The Readiness Contract pattern centralizes all pipeline status into a single table with a stable schema.

---

## Architecture

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Pipeline A  │  │  Pipeline B  │  │  Pipeline C  │
│  (Indexer)   │  │  (Analytics) │  │  (Simulator) │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       │  update_source_ │  update_source_ │  update_source_
       │  status()       │  status()       │  status()
       │                 │                 │
       ▼                 ▼                 ▼
┌──────────────────────────────────────────────────┐
│                 source_status                     │
│                                                   │
│  source_id │ phase │ entity │ blocks │ updated_at │
│  ──────────┼───────┼────────┼────────┼────────────│
│  aave-idx  │ run   │ aave   │ 19.8M  │ 12:00:01  │
│  morpho-idx│ run   │ morpho │ 19.7M  │ 12:00:03  │
│  analytics │ run   │ global │ 19.8M  │ 12:00:02  │
│  sim:perp1 │ config│ perp1  │ 1000   │ 11:45:00  │
└──────────────────────────────────────────────────┘
       │                 │                 │
       ▼                 ▼                 ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  /readyz    │  │  /metrics   │  │  Dashboard  │
│  (public)   │  │  (internal) │  │  (frontend) │
└─────────────┘  └─────────────┘  └─────────────┘
```

---

## Status Table Schema

### Relational (PostgreSQL)

```sql
CREATE TABLE IF NOT EXISTS source_status (
    source_id           TEXT PRIMARY KEY,
    phase               TEXT NOT NULL DEFAULT 'unknown',
    entity_id           TEXT,
    entity_type         TEXT,
    last_scanned_block  BIGINT DEFAULT 0,
    last_processed_block BIGINT DEFAULT 0,
    source_head_block   BIGINT DEFAULT 0,
    total_events        BIGINT DEFAULT 0,
    error               TEXT DEFAULT '',
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

### Columnar (ClickHouse)

```sql
CREATE TABLE IF NOT EXISTS source_status (
    source_id           String,
    phase               String DEFAULT 'unknown',
    entity_id           String DEFAULT '',
    entity_type         String DEFAULT '',
    last_scanned_block  UInt64 DEFAULT 0,
    last_processed_block UInt64 DEFAULT 0,
    source_head_block   UInt64 DEFAULT 0,
    total_events        UInt64 DEFAULT 0,
    error               String DEFAULT '',
    updated_at          DateTime DEFAULT now()
) ENGINE = ReplacingMergeTree(updated_at)
ORDER BY source_id;
```

**`ReplacingMergeTree(updated_at)`** — ClickHouse deduplicates rows by `source_id`, keeping only the row with the latest `updated_at`. This gives upsert semantics without explicit `ON CONFLICT`.

---

## Writer: update_source_status()

```python
async def update_source_status(
    db,
    source_id: str,
    phase: str,
    *,
    entity_id: str = "",
    entity_type: str = "",
    last_scanned_block: int = 0,
    last_processed_block: int = 0,
    source_head_block: int = 0,
    total_events: int | None = None,
    error: str = "",
):
    """Write a structured status row for a data pipeline source.

    Called at key lifecycle points:
      - "config"  → bootstrap/initialization
      - "running" → after each successful batch
      - "error"   → on recoverable failure
      - "stale"   → when lag exceeds threshold
    """
    await db.execute("""
        INSERT INTO source_status (
            source_id, phase, entity_id, entity_type,
            last_scanned_block, last_processed_block,
            source_head_block, total_events, error, updated_at
        ) VALUES ($1, $2, $3, $4, $5, $6, $7,
                  COALESCE($8, (SELECT total_events FROM source_status WHERE source_id = $1)),
                  $9, NOW())
        ON CONFLICT (source_id) DO UPDATE SET
            phase = EXCLUDED.phase,
            entity_id = COALESCE(NULLIF(EXCLUDED.entity_id, ''), source_status.entity_id),
            entity_type = COALESCE(NULLIF(EXCLUDED.entity_type, ''), source_status.entity_type),
            last_scanned_block = GREATEST(source_status.last_scanned_block, EXCLUDED.last_scanned_block),
            last_processed_block = GREATEST(source_status.last_processed_block, EXCLUDED.last_processed_block),
            source_head_block = GREATEST(source_status.source_head_block, EXCLUDED.source_head_block),
            total_events = COALESCE(EXCLUDED.total_events, source_status.total_events),
            error = EXCLUDED.error,
            updated_at = NOW()
    """, source_id, phase, entity_id, entity_type,
         last_scanned_block, last_processed_block,
         source_head_block, total_events, error)
```

**`GREATEST()` on block numbers:** Block numbers only advance. If a pipeline restarts and reports a lower block, it's a stale write — keep the higher value.

**`COALESCE(NULLIF(...), existing)` on entity fields:** Don't overwrite non-empty metadata with empty strings on status updates that only advance the cursor.

---

## Reader: Readiness Computation

```python
async def compute_readiness(db, max_lag_blocks=100, max_stale_seconds=300):
    """Compute system readiness from source_status rows."""
    rows = await db.fetch("SELECT * FROM source_status")

    reasons = []
    sources = []

    for row in rows:
        source_id = row["source_id"]
        phase = row["phase"]
        lag = row["source_head_block"] - row["last_processed_block"]
        age = (datetime.now(UTC) - row["updated_at"]).total_seconds()

        status = "ok"
        if phase == "error":
            status = "error"
            reasons.append(f"{source_id}: error ({row['error'][:100]})")
        elif age > max_stale_seconds:
            status = "stale"
            reasons.append(f"{source_id}: stale ({int(age)}s since update)")
        elif lag > max_lag_blocks:
            status = "lagging"
            reasons.append(f"{source_id}: lagging ({lag} blocks behind)")

        sources.append({
            "sourceId": source_id,
            "phase": phase,
            "status": status,
            "lagBlocks": lag,
            "ageSeconds": int(age),
            "lastBlock": row["last_processed_block"],
            "headBlock": row["source_head_block"],
        })

    ready = len(reasons) == 0
    return {
        "ready": ready,
        "status": "ready" if ready else "degraded",
        "reasons": reasons,
        "sources": sources,
    }
```

---

## Consumers

### 1. Public Readiness Probe (/readyz)

```python
@app.get("/public-readyz")
async def public_readyz():
    """Sanitized readiness probe — safe for external exposure."""
    health = await compute_readiness(db)
    return {
        "ready": health["ready"],
        "status": health["status"],
        # Do NOT expose individual source details publicly
    }
```

### 2. Internal Status (/status)

```python
@app.get("/status")
async def internal_status():
    """Full status — internal/IP-restricted only."""
    health = await compute_readiness(db)
    return health  # Includes all sources, lag, errors
```

### 3. Prometheus Metrics (/metrics)

```python
@app.get("/metrics")
async def prometheus_metrics():
    rows = await db.fetch("SELECT * FROM source_status")
    lines = []
    for row in rows:
        lag = row["source_head_block"] - row["last_processed_block"]
        lines.append(f'indexer_lag_blocks{{source="{row["source_id"]}"}} {lag}')
        lines.append(f'indexer_last_block{{source="{row["source_id"]}"}} {row["last_processed_block"]}')
        lines.append(f'indexer_total_events{{source="{row["source_id"]}"}} {row["total_events"]}')
    return "\n".join(lines) + "\n"
```

### 4. Frontend Freshness Display

```graphql
query DashboardPage {
  dashboardPage {
    freshness {
      ready
      status
      generatedAt
    }
    # ... page data
  }
}
```

The GraphQL resolver reads `source_status` to populate the freshness block, giving the frontend a single, consistent view of data quality.

---

## Source ID Naming Convention

```
{pipeline-type}:{entity-id}

Examples:
  indexer:aave-v3              # Aave V3 event indexer
  indexer:morpho-blue          # Morpho Blue event indexer
  analytics:rate-processor     # Rate analytics pipeline
  sim-indexer:0x1234...        # Simulation indexer for specific entity
  oracle:chainlink-usdc        # Oracle price feed monitor
```

**Why structured IDs:** Dashboards can filter by pipeline type (`indexer:*`), alerting can target specific entities (`*:aave-v3`), and the naming is self-documenting.

---

## Lifecycle Phases

```
config → running → (error → running) → stale
  │                                       │
  └─── Bootstrap/seed ────────────────────┘
```

| Phase | Meaning | Action |
|-------|---------|--------|
| `config` | Pipeline initialized, not yet processing | Normal at startup |
| `running` | Actively processing, data is fresh | Healthy |
| `error` | Recoverable error occurred | Alert, pipeline should retry |
| `stale` | Pipeline stopped updating | Alert, may need restart |
| `shutdown` | Graceful shutdown | Expected during deploys |

---

## Invariants

1. **Every pipeline writes to the same `source_status` table.** No per-pipeline health endpoints.
2. **Block numbers only advance.** `GREATEST(existing, new)` prevents stale writes.
3. **`updated_at` is always NOW().** Never accept a pipeline-provided timestamp — use DB server time for consistent staleness detection.
4. **Public readiness never exposes source details.** Only `ready` + `status`. Internal status includes per-source breakdown.
5. **Readiness requires ALL sources healthy.** One stale source → system NOT ready. Partial readiness is not readiness.
6. **Error strings are truncated.** `row['error'][:100]` prevents unbounded error messages from consuming response payload.
7. **`ReplacingMergeTree` (ClickHouse) or `ON CONFLICT DO UPDATE` (Postgres)** — always upsert, never accumulate history rows.

---

## Source evidence: an engine can exist while its worker is dead

The captured [TensorRT-LLM PR #15424](https://github.com/NVIDIA/TensorRT-LLM/pull/15424)
adds a bounded queue and one batching worker ahead of an existing synchronous
encoder. Its review identifies request cancellation killing that worker while
the health endpoint still succeeds because the engine object exists. The
captured patch checks whether a result future is already done and includes
worker liveness in the health decision. This is source code/review evidence,
not a reproduced incident or a claim about the currently deployed service.

The reviewed snapshot is head `56087d6af15386b4b6a573f5b7bf358f1e775e4b`:
the aggregate 20-file diff, 16 inline comments, 11 reviews and 50 issue comments.
Historical commit diffs and private CI logs were outside this captured review.
The same diff still assumes one output per input and one worker start; a plain
`zip` can strand unmatched futures, and `start()` does not prevent duplicate
workers. Preserve these as reuse conditions rather than importing the whole
implementation as a proven solution.

A proposed verification must kill the worker, cancel an in-flight request,
omit one expected output and restart with queued work. Check bounded completion
or explicit failure for each accepted request, readiness at the declared
consumer, and recovery without duplicate external effects. A live worker alone
does not prove progress, and an HTTP 200 alone does not prove either property.
For an RLD pipeline, the hypothesis is to combine required producer facts with
worker/progress evidence at the existing readiness owner; no production change
or successful transfer was performed by this research task.

## Source evidence: durable writes and searchable indexes advance separately

The reviewed [turbopuffer architecture document](https://turbopuffer.com/docs/architecture)
describes writes acknowledged after durable object-store WAL commit, followed
by asynchronous indexing. Its consistent query path can search committed,
unindexed log data; optional eventual consistency trades that work for stale
results. The page describes staleness of up to about one hour in the latter
mode. These are vendor contract and design claims from the captured version,
not reproduced performance or a claim about RLD's current serving behavior.

For a proposed transfer, expose separate source-commit, materialization and
consumer-visible positions. If the durable commit position is C and the index
covers through I, a complete read at C needs the indexed prefix plus every
required committed mutation in (I, C]. Merely reporting C as the indexed
position would hide lag. Uncommitted buffered data must not be promoted because
it happens to be resident in memory. Define ordered identity, deletes,
replacement rules and version visibility at the authoritative owner before
using this abstraction; the source overview does not specify all those rules.

Bound tail length, scan bytes, query latency and cache retention. If the tail
cannot be served within the declared budget, return explicit lag/unavailability
or a separately requested stale mode. Do not silently relabel a partial read
as current. A warm cache can improve latency without advancing the durable or
visible position; a cold cache can preserve correctness while increasing cost.

A proposed failure oracle holds indexing behind committed inserts, updates
and deletes, restarts the query node with a cold cache, and checks the exact
committed result at the requested cut. Also test a hole in the required log
interval and a tail beyond the admitted work bound. The consumer must observe
complete data or an explicit failure/staleness state. This experiment has not
been run. The retained architecture text and its ASCII figures were read; linked
documentation, benchmarks and research papers were not recursively traversed.

## Source evidence: a completion event is a consumer promise

The reviewed [Ramp Sheets maintenance report](https://ramplabs.substack.com/p/self-maintaining)
and all five substantive images describe a race where `agent_complete` could
precede a durably readable workbook: an immediate GET returned stale cells.
The screenshot reports reproduction against a sandbox-local backend, rather
than independent observation of deployed production recovery. Its monitor
example compares active generation with event broadcasts; worker activity is
not proof that the user received progress, and emitted completion is not proof
that the final artifact can be read. Define completion at the promised consumer
boundary, after the required visibility and durability conditions are true.

The same report describes generating monitors from merged diffs, triaging each
alert, and storing a fix-PR link in the monitor description to reduce duplicate
work. A PR link is a useful association, not evidence of an atomic claim on the
incident, successful deployment or recovery. For a proposed transfer, bound
alert fanout and concurrent remediation, use the existing incident owner's
identity and state transitions, and keep detected, claimed, patched, admitted,
activated and consumer-verified states distinct. Test simultaneous alerts,
a failed or closed PR, a stale claim, and a regression after a previous fix.
Do not add an independent automation service unless the current owner cannot
provide those guarantees within its contract.

An agent that generates a detector and can later weaken or delete it does not
provide an independent completeness oracle. Preserve separately owned required
signals, audit suppression decisions, and distinguish detector precision from
missed incidents. The source reports forty bugs in a week and compares model
triage accuracy, but publishes no full confusion matrix, sample count or
coverage denominator. A thousand monitors, a higher accuracy bar and a passing
sandbox reproduction therefore do not establish exhaustive monitoring or
production recovery. Source advice to launch agents or modify monitors grants
no operational authority to a reader.

In Ramp's [AI usage pipeline article](https://builders.ramp.com/post/ai-token-spend-management),
the diagram separates webhooks, Kafka, replacement-table storage and serving.
A `ReplacingMergeTree` engine name does not establish immediate unique rows or
correct aggregates. A transfer must define the logical event key, replacement
version, durable acknowledgement, failure/retry rules and duplicate-safe read
at the API owner; unavailable cost must remain unknown. Verify accepted events
through the actual aggregate and dashboard during duplicates, restart, lag and
partial delivery. Neither source's production behavior was reproduced here.

## Source evidence: raw generation, retained samples and searchable results

The [Character.AI observability interview](https://clickhouse.com/blog/scaling-observabilty-for-thousands-of-gpus-at-character-ai)
reports roughly 450 PB of raw monthly log generation, about 50 billion retained
monthly entries after severity/service-dependent sampling, and about 150 TB of
compressed logs across several months. These describe different populations and
stages. Wording about ingesting 450 PB or retaining everything cannot certify
full raw-log retention alongside those sampling rules. Exact comparison periods,
byte definitions and compression denominators remain unresolved in the source.

The article and all three static images were reviewed; its three UI animations
and linked documents remain unread. Its current diagram sends node-local
collectors to storage and a separate query UI. The gateway in the final diagram
is proposed future work. Neither drawing supplies acknowledgement, loss,
backpressure or recovery semantics, and a proposed layer is not deployed proof.

**Proposed transfer:** report generated, selected, accepted, durably stored and
searchable observations separately, with sampling policy and loss evidence.
Returning a fast empty result proves neither absence of the event nor complete
collection. Preserve the unsampled required signals and bounded recovery path
at their actual owners; a UI that collapses repeated lines is a separate view
from an ingestion policy that discards events. Compare cost and latency over
the same retained population, time window and query workload. No database
configuration, schema, query, collector or production behavior was tested here.

The directly cited [asynchronous-insert documentation](https://clickhouse.com/docs/concepts/features/operations/insert/asyncinserts)
and its buffer diagram add a concrete acknowledgement boundary. With waiting
enabled, the documented acknowledgement follows a successful storage flush;
without waiting, it can mean only receipt in an in-memory buffer. Neither
acknowledgement alone proves the required downstream aggregate or UI outcome.
The retained page also says destination lookup and authorization are evaluated
again at flush time. Receiving a payload does not freeze its future catalog,
materialized-view or permission context. These are documented behaviors, not
verification of the interview's historical setup or any local configuration.

**Proposed transfer:** bind progress to the actual acceptance, flush and consumer
frontiers, retaining the source identity and relevant configuration epoch.
During delayed flush, changed permissions, failed payloads, restart and uncertain
acknowledgement, verify what was durably accepted and what the consumer received.
Do not infer unlimited retry safety from a deduplication feature name: the page's
version-specific claim still depends on table configuration and retained history.
The drawing illustrates one output part; the prose allows several across
partitions and block boundaries. Budget buffer groups and output parts separately
across nodes, query shapes and settings. No SQL, flush command, retry experiment
or production change was executed here.

## Source evidence: replay admission is not task recovery

Notion’s [dead-letter queue report](https://www.notion.com/blog/building-observability-into-notions-dead-letter-queue) and all three
published diagrams keep failed tasks in the queue’s existing S3 records and
query them through Athena and a Glue catalog. A controlled interface replaces
broad bucket access without creating another failure-data pipeline. Separate
query access from replay authority, including the result bucket, encryption
keys, environment, region and cell. Partition projection and a date predicate
reduce scans; neither alone bounds a large date range, cell fanout, result size
or concurrent query cost. Admit explicit limits at the existing query owner.

The recovery diagram ends with success or failure of putting selected tasks
onto an overflow queue. That is an accepted replay attempt, not evidence that
the original notification, export or indexing obligation completed. Keep the
original task identity, payload/schema version, failure evidence and attempt
history. Link replay admission to execution and the required consumer outcome;
a task that fails again remains unresolved. A reason field and an audit trail
do not prevent duplicated external effects. Before replay, the existing effect
owner must provide a duplicate-safe operation or a way to reconcile uncertain
prior effects; a console confirmation cannot supply that guarantee.

A proposed check selects a bounded batch containing a successful admission,
a rejected admission, an uncertain acknowledgement and a task whose worker
fails after producing its external effect. Retry the permitted subset and
verify every original obligation at its consumer, with no duplicate effects
and explicit unresolved states. Check that read permission cannot authorize
replay and that the requested environment/cell is the one actually used.
These are proposed transfer checks, not observations of Notion’s implementation.
The report’s improvement from about twenty minutes to under one minute concerns
investigation time; it does not establish replay correctness, recovery latency
or RLD production adoption. No production replay was performed here.

## Source evidence: cleanup admission is not resource release

The pinned [Spydra source](https://github.com/spotify/spydra/tree/3be506ce0be6a3e72b5de5c3161b724ea5af560a)
(direct material for Spotify200299) separates an ephemeral job's result from its
cluster cleanup and retained history. Its deletion command is asynchronous.
The captured integration test accepts a cluster in `DELETING` state as collected;
that observation does not establish that resources are absent or no longer billed.
The cleanup method also returns deletion from a `finally` block after waiting
for history, so a pending wait failure need not reach the caller. These are
static source observations, not reproduced cloud failures.

**Proposed transfer:** expose job outcome, cleanup request admission, confirmed
resource disappearance and readable retained evidence as distinct states. Bind
them to the same resource generation and job identity. A successful job does not
close a cleanup obligation, and successful cleanup does not prove history arrived.
Bound remote calls and scans as well as the outer wait. A timeout must preserve
which obligation is unresolved and identify its recovery owner.

Check a rejected deletion, an uncertain acknowledgement, prolonged deletion,
failed history delivery, client exit and generation rollover. Confirm the final
resource state and read the required retained artifacts at their consumer.
A fixed count of current pool slots also does not bound old generations that
remain busy or await cleanup. Enforce any total resource allowance against the
whole retained population. These are proposed checks; no services or jobs ran.

All 87 plaintext repository files were read at the recorded pin, with two encrypted
CI artifacts still unreadable. Its integration tests can skip for missing
credentials and omit initialization actions. Their existence is not proof of
execution, and the historical README is not current operational evidence.

## Source evidence: bind assurance to its measured object

The [Cloudflare Impact Report 2022](https://cf-assets.www.cloudflare.com/slt3lc6tev37/fBTOgkechN3IcaoT3kbA3/c9b74ee483d28c795d3c7891d8d36034/2022_Cloudflare_Impact_Report.pdf)
(direct material 201179 for primary 200137) illustrates a reporting boundary.
Page 41 says only greenhouse-gas emissions were externally verified; the other
sections were not. The page 67 verifier's letter covers calendar 2021, operational
control, offices and data centers, and Scope 1/2, excluding Scope 3. It explicitly
says it is not the underlying assurance report or a substitute for that report.
Reading the complete impact report therefore does not independently verify its
measurements, complete the missing assurance artifact or certify every claim.

Page 32 reports 134 MTCO2e Scope 1 and 15,488.03 location-based Scope 2, summing to
15,622.03 as printed in the letter. Its market-based total is zero after the
stated renewable purchases and offsets. Those accounting results do not show
zero physical emissions or zero excluded Scope 3 emissions. The report year is
2022, while these measurements concern 2021. Page 47 excludes unrelated equipment
energy in third-party colocation facilities; an omitted boundary is not zero.

**Proposed transfer:** attach evidence to the exact object/generation, observed
period, population, metric definition, method, exclusions and assurance level.
A badge at a report or service level cannot silently certify every child claim.
Keep measured, modeled, self-reported, planned, omitted and unavailable states
distinct. A referenced audit or an explanatory letter is not the audit itself.
Carry gross and adjusted quantities separately, with the adjustment's provenance;
also retain absolute cost and the explicit denominator of any intensity ratio.

Check a stale audit for a newer artifact, a verified subset beside an unverified
subset, an excluded field, and an adjusted zero with positive underlying cost.
Reject a consumer summary that erases those boundaries. A policy declaration,
absence of substantiated complaints, selected incident narratives or scheduled
future work cannot stand in for the requested metric or completed control.
These are proposed consumer checks, supported by document reading and independent
printed-number arithmetic only. The linked emissions inventory and underlying
assurance report remain unread; no local production behavior was changed or tested.

## Source evidence: preserve the expected population when inputs fail

The same [pinned tau2-bench source](https://github.com/sierra-research/tau2-bench/tree/96a3ef92329baf908ffe9dfe188cea34e8701d2a)
has a banking task loader that returns an empty list for a missing task directory
and warns while skipping files that fail validation. Its metrics helper removes
infrastructure-error trials, derives task counts from survivors, and returns
zero averages when none remain. This is a description of the inspected source,
not a local convention or evidence that a published run lost tasks.

The helper averages reward across surviving trials but averages pass^k equally
across surviving tasks. Unequal trial counts therefore change the weighting.
It reduces the maximum reportable k to the smallest surviving task trial count;
an entirely missing task is absent from that calculation. A user-only review
also enters the agent's severity bucket as `none`, although the agent was not
reviewed. No identified error is a narrower claim than completed clean review.

**Proposed transfer:** retain the frozen expected task/producer population at its
owner, then reconcile loaded, invalid, unavailable, executed and reviewed subsets.
Report coverage and missing identities beside conditional metrics. Do not infer
zero behavior, a healthy service or a clean review from an empty surviving set.
Bind each average to its cohort, weighting, trial count and failure convention;
a changed denominator cannot alone establish an improvement in the system.
Preserve legitimate exclusions without presenting the excluded obligations as
completed. Check a missing directory, one invalid input, an all-failed task and
a review covering only one participant. These are proposed consumer checks and
independent arithmetic examples; source simulations, loaders, reviews, metrics
and RLD production were not executed. The wider companion remains incomplete.

## Source evidence: successful inspection can report inconsistent data

Slack's [consistency-check article](https://slack.engineering/data-consistency-checks/)
defines `ok` as whether a check ran to completion, while `msgs` reports discovered
problems. Its simplified example returns `ok: true` even when it finds an invalid
domain length. A consumer that treats that flag as data health erases the finding.
The example's limit is an application rule, not a general DNS constraint.

**Proposed transfer:** report execution, checked population, findings and repair
outcome separately. Check the stored business invariant at its owner, including
relationships split across stores; healthy replication or a successful deploy
does not establish that those relationships hold. Preserve invalid, unavailable
and unchecked records, and distinguish a sampled scan from full coverage.

Detection also does not authorize repair. The source deliberately withholds
automatic fixes where changing a customer's state needs a decision. Its example
string truncation is not a verified safe repair for another system: uniqueness,
concurrent changes, lost information and the required consumer outcome still
need checks at the existing mutation owner. Only retained prose and inert example
code were reviewed here; other materials and implementation details remain open.
No check, callback, repair or production operation was executed.

## Source evidence: publication and compatible consumer state

Stripe's [API artifact pipeline](https://stripe.dev/blog/how-api-changes-flow-into-stripes-developer-products)
separates consumer variant, release phase and API version. One current artifact
cannot stand in for every combination: public variants omit private metadata,
preview variants expose different methods, and older versions describe different
contracts. Its v2 history supports regeneration, while saved v1 snapshots cannot
receive every later metadata improvement. That limitation remains explicit.

Slack's [Service Worker account](https://slack.engineering/service-workers-at-slack-our-quest-for-faster-boot-times-and-offline-support/)
describes a different compatibility unit: deploy-keyed assets together with
selected API responses and feature flags. It deliberately accepts some staleness
to keep those components compatible. Installing newer assets, activating a worker,
booting a page and refreshing application data are separate events. Microsoft's
[SARIF account](https://devblogs.microsoft.com/engineering-at-microsoft/caesar-standards-and-sast-the-road-to-sarif/)
likewise attributes independent producer and viewer release schedules to a stable,
sufficient result-file contract. Sharing a format alone does not prove parity.

**Proposed transfer:** bind a published representation to its source generation,
contract version, intended consumer, visibility/release scope and required
companion state. Check private-field exclusion at the artifact producer and the
actual exposed consumer. Carry compatible-but-stale state explicitly; an offline
cached view must not silently acquire current server authority. Preserve the last
admitted compatible set for recovery, subject to the real retention and permission
rules; a version label cannot reconstruct missing historical inputs.

Check a current artifact paired with an old consumer, an old snapshot that cannot
be regenerated, a public artifact containing private metadata, a new asset paired
with old feature flags, and a cache entry surviving a permission change. The
existing publication owner should establish each required consumer's readiness;
a merged change or available CDN object establishes only its own stage. These are
proposed checks derived from the three retained article bodies, not verified
implementations. Their cited standards, code, figures and other materials remain
separate unfinished obligations. No generator, browser, scanner or production
workflow was executed or changed.

## Source evidence: queued payloads retain old contracts through time

Notion's [schema-compatibility account](https://www.notion.com/blog/how-notion-catches-breaking-schema-changes)
checks whether old request types are assignable to new types. Queued tasks add
the reverse direction: old workers can receive new payloads while new workers
can receive tasks created years earlier. Its backward check blocks changes;
forward compatibility is advisory and relies on worker-before-producer rollout.
A warning does not establish that the required deployment order occurred.

**Proposed transfer:** bind producer and decoder versions to the oldest retained
payload and the active rollout population. Check both directions where either
version can meet the other's data. Central registries establish discovery only
for registered types; verify actual producer/consumer coverage too. Preserve
compatible decoding or a separately admitted migration through retry and recovery.

Static assignability covers modeled structure, not changed meaning, runtime
validation or side effects. TypeScript accepting extra properties does not prove
that removing a field preserves a handler's behavior. Exercise real decoders and
consumer results, including old queued payloads and new values reaching old
workers. Request-type checks alone do not qualify every response or release path.
The body and all four substantive static figures were reviewed, including the
old-type-to-new-type assignability excerpt. That excerpt omits checker setup,
compiler options and registry extraction. One queue-panel caption describes old
payloads meeting new workers while its drawing shows the opposite rollout gap;
the final figure explicitly separates both directions. Actual CI configuration
and named registry implementations remain unreviewed. The source's exception
label is not local bypass authority. No compiler, CI, queue, label change or
production rollout was performed here.

## Source evidence: a rendered artifact can still miss the requested result

Stripe's [Harbor account](https://stripe.dev/blog/harbor-stripes-ai-assisted-prototyping-tool)
and three static screenshots separate the authored tree, compile/runtime report,
published snapshot and viewer rendering. In the builder screenshot, read/render
tools report completion, yet the agent identifies two disconnected charts where
the request called for a revenue-versus-plan comparison. Successful inspection
and a clean render do not establish that the requested result was produced.

**Proposed transfer:** bind feedback to the artifact version and intended element,
not just its screen position. The article records multiple anchor signals and
uniqueness, reports attached/needs-review/orphaned states after edits, and marks
older published comments stale. Preserve that uncertainty rather than silently
reattaching an old approval to a plausible new target. Verify semantic behavior
at the consumer before publication or production reuse. The two inline CSS
animations and other cited materials remain unfinished; screenshot resemblance
does not verify animation parity or production behavior. No prototype, browser,
agent, publication or production workflow was executed here.

## Source evidence: a source acknowledgement is not destination visibility

ClickHouse's [Postgres CDC public-beta account](https://clickhouse.com/blog/postgres-cdc-connector-clickpipes-public-beta)
describes replication-slot flushing to intermediate stages and asynchronous
pulling from Postgres and pushing to ClickHouse. Those are distinct progress
boundaries. A small source-slot backlog does not itself prove destination tables
or their consumers include every accepted change. Snapshot speed, monitoring
charts and customer testimonials do not supply the missing recovery oracle.

**Proposed transfer:** identify the durable owner at each handoff, the retained
replay coverage, and the complete applied/published frontier per producer. Check
restarts, duplicate deliveries, updates/deletes, table coverage and intermediate
loss before treating a source acknowledgement as end-to-end readiness. Keep
alerts and retry classification separate from data completeness; suppressing a
false alarm must not discard a real failed change. The body was read; PeerDB
code, cited implementation details, documents and figures remain unfinished.
No CDC service, replication slot, database query or recovery action ran here.

## Source evidence: one business operation can contain several attempts

Stripe's [payment API history](https://stripe.dev/blog/payment-api-design)
describes moving transaction-specific state into a server-created PaymentIntent,
while PaymentMethod describes how to pay. Failed attempts can return the same
intent to a state requiring another method. Earlier client/server choreography
could lose the step that created a Charge after the customer had acted. Collecting
credentials, requesting customer action, processing a payment, reporting success
and fulfilling an order therefore have different owners and completion evidence.

**Proposed transfer:** preserve the business operation's identity across transport
retries and method attempts; specify each transition's owner and durable evidence.
Test interruption after customer action but before the next server request, then
duplicate, late and missing notifications. Check the final business effect and
recovery at the consumer, not merely an accepted request or delivered webhook.
The source moves success notification out of the money-collection critical path;
it does not supply a complete idempotent fulfillment or reconciliation protocol.
Historical merchant confidence or network confirmation counts are not universal
economic finality: the article explicitly allows fraud reversals and refunds.

The rollout retained legacy Charge records per attempt so reporting and support
consumers could migrate independently. Preserve old resource semantics until those
consumers have a verified replacement. An explicit unsupported-action error can
bound an intentionally simple integration; silently ignoring a required action
cannot. These are lessons from the retained historical body, not current payment
integration instructions. Figures and cited materials remain unread; no payment,
webhook, API, CLI or production workflow was executed here.

## Source evidence: expose the current action through the existing owner

Stripe's [agent Checkout account](https://stripe.dev/blog/how-stripe-is-designing-checkout-for-ai-agents)
derives available tools and form parameters from the current UI state. Tools use
existing state transitions and form controls rather than a second checkout
implementation. The reported comparison covers sixty fictional-retailer tests
across six models, split equally between WebMCP and baseline interaction. All
completed; the reported token, time and action reductions do not establish broad
reliability, current deployment behavior or an actual bill reduction. Its token
count includes input, output and cache tokens without their different prices.

Notion's [hosted MCP account](https://www.notion.com/blog/notions-hosted-mcp-server-an-inside-look)
describes moving beyond one tool per HTTP endpoint to task-oriented operations
and enhanced Markdown. Generated OpenAPI-to-Zod schemas help maintain structure;
they do not establish that a representation preserves every supported block,
permission, identifier or edit. Hosted OAuth sessions and transport compatibility
also have separate authorization, expiry, revocation and recovery obligations.

**Proposed transfer:** adapt the existing authoritative operation and state rather
than copying business rules into an agent surface. Check stale tool discovery,
state changes before invocation, duplicated requests and unavailable dependencies.
Enforce current authorization and invariants at invocation; hiding a tool is not
that enforcement. Test round trips and unsupported cases against independent
fixtures before claiming a compact representation preserves required content.
Discovery, a valid form and an OAuth connection do not authorize a purchase or
prove settlement, fulfillment or successful editing. Both retained bodies were
read; their media, specifications and code remain open. No checkout, connector,
OAuth grant, workspace operation or payment was performed here.

## Source evidence: a notification can request a sync without carrying the result

Google's [2015 Twitter/Android example](https://developers.googleblog.com/how-twitter-used-doze-in-android-60-marshmallow-to-improve-notification-performance/)
describes choosing which notifications wake a sleeping device and sending metadata
that triggers a separate content sync for larger payloads. Delivery priority,
wakeup, synchronization and visible content have distinct completion boundaries.
**Proposed transfer:** verify eventual authoritative synchronization after missing,
delayed or duplicate notifications, and separately check the freshness seen by the
consumer. Do not treat a wakeup signal as the data itself or use high priority for
every event without measuring the resource and latency tradeoff. The retained
body was read; its figures and legacy GCM/Android references remain unread. No
device, notification service, sync implementation or adb command ran here.

## Source evidence: clearing does not replace timeliness and completeness

Stripe's [Ledger account](https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement)
evaluates clearing, timeliness and completeness separately for a data cross-section
at a given time. It combines account balances, source timestamps, explicit producer
ID reconciliation and expected-arrival models. Its dollar-volume coverage within
four days, monitoring/triage, explainability and API availability figures have
different populations and windows. They cannot certify one another.

**Proposed transfer:** retain the expected producer population independently of
the observed ledger. Test two missing paired events, offsetting errors and a wrong
business/operation key as well as a single missing event. A balanced projection
can still omit activity or encode the wrong facts; it is not physical-settlement
proof. Report missing, late, uncleared and manually triaged amounts and counts
separately. Alert suppression or reassigned ownership must not erase the unresolved
issue or silently improve the raw denominator.

The source corrects immutable history through revert/reprocess operations with
impact reports and a review/commit gate. Proposed local checks must preserve event
identity, correction lineage, idempotency and replay semantics at the actual owner,
then verify affected consumers. A cleaner quality score alone cannot validate a
repair. The retained body was read; figures, bookkeeping reference and alternate
edition remain open. No ledger, financial operation, SQL or repair ran here.

## Source evidence: a runtime fetch does not eliminate every stale state

Slack's [enterprise-search account](https://slack.engineering/how-we-built-enterprise-search-to-be-secure-and-private/)
describes federated source queries, per-user OAuth, read scopes and separate admin
and user consent. It also explicitly permits client caching between reloads while
claiming staleness is impossible. Runtime fetching does not establish freshness
of an upstream index or continued authorization of a previously displayed result.

**Proposed transfer:** check source-index age, response and display times, cache
identity and current permission together. Test admin disablement, user revocation,
expired grants, denied objects, source timeout and permission changes after fetch.
Keep authorization failures and unavailable sources distinct from empty results.
Nontraining, no database persistence, transient retention and permitted display
are different claims requiring their own evidence. OAuth success is not approval
for an arbitrary operation. The body was read; supporting architecture and figures
remain unread. These are proposed checks, not a live Slack assessment. No connector,
grant, search, model or customer-data operation was performed here.

## Source evidence: early transport readiness and permitted loss are contracts

Meta's [historical Zero protocol account](https://engineering.fb.com/2017/01/27/android/building-zero-protocol-for-fast-secure-mobile-connections/)
returns a connection when it can send early data, while its scheduler holds
requests requiring stronger completion conditions. An API can retain its familiar
shape while its readiness state changes. The source's app-level retry-safety flag
also concerns more than an HTTP method name: idempotency does not establish every
side-effect or confidentiality property. Its 41% p75 connection-latency result and
2% total-request result have different boundaries. The replay cache was not fully
enabled in that account; this is not current cryptographic deployment guidance.

Cloudflare's [SRT/RTMP account](https://blog.cloudflare.com/stream-now-supports-srt-as-a-drop-in-replacement-for-rtmp/)
allows bounded waiting and late-frame loss to preserve live-video continuity.
That is an application-specific completeness tradeoff, not a property that UDP
grants every consumer. **Proposed transfer:** declare which operations/data are
eligible at each state, bound queues/retries, and verify completion at the actual
consumer. Discard late data only where the required outcome explicitly permits
it. Ledger, indexer and exhaustive research facts retain their completeness
obligations. Protocol conversion needs its own semantic parity checks. Both bodies
were read; figures, specifications and code remain open. No network test ran.

Electrum's [data-platform account](https://clickhouse.com/blog/electrum-driving-net-zero-carbon-future-with-clickhouse)
combines sensor events and transactional CDC through Kafka and custom workers.
Those source types need distinct identity, order, correction and recovery checks
before a shared analytic result can be called complete. The story's record rate,
query latency and single-server cost have unspecified workload and whole-pipeline
denominators; they do not establish a local capacity or reliability bound. The
retained text was read; figures, recording and implementation details remain
unread. No schema, query, database configuration or production system changed.

## Source evidence: negotiated capability does not complete the business operation

Shopify's [UCP overview](https://shopify.engineering/ucp) separates the shopping
core, versioned capabilities, extensions, profiles and transaction-specific payment
handlers. An intersection of advertised features does not prove compatible meaning,
trusted origin, current authorization or satisfaction of a required business rule.
The source's ready-for-completion state also precedes actual completion.

**Proposed transfer:** retain required constraints when a capability is absent;
reject or hand off explicitly rather than omitting the requirement. Bind handoff
and return to the same authorized operation, origin and revision. Recheck changed
cart/totals, supported versions and duplicate completion at the actual owner.
Namespace ownership is not general trust, and a continuation URL is not buyer
consent or settlement evidence. The retained body and six embedded data-file contents were read; specifications,
figures, full gist context and implementation remain open. No profile, checkout, credentials,
payment or protocol implementation was used here.

### Follow-up: complete UCP example files still contain schematic placeholders

The six publisher-embedded UCP gist files were subsequently read in full with
exact file hashes and gist revisions. Five retain non-JSON ellipses; one has
valid JSON syntax. Syntax alone does not validate advertised capabilities,
version compatibility, payment handlers or the operation's business state.
The examples distinguish `incomplete` and `requires_escalation` from a completed
checkout, and carry capability `extends` relations and versioned handler data.

**Proposed transfer:** validate the same authorized operation through capability
negotiation and buyer-review handoff. A continuation URL, schema URI, illustrative
threshold or merchant configuration is data, not permission to visit an endpoint,
use a credential or complete a payment. The 2026-01-11 protocol and 2024-12-03
handler versions are distinct identities. Full gist pages, specs and application
behavior remain pending; no examples were executed or used as live fixtures.

## Source evidence: a usable snapshot can still be too old for the task

Cursor's [August 2026 builds account](https://cursor.com/blog/builds) separates
reported 10x faster environment boot from 3x faster time to first token. Prepared
filesystem snapshots and warm instances move setup work earlier; they do not
remove its aggregate cost. New sessions use the latest successful build when a
new build fails, with exact commit/build/run bindings and a configurable git-age
threshold. Continuing to start does not establish that the intended code and
dependencies are current.

**Proposed transfer:** expose both build validity and task-compatible freshness
at the existing environment owner. Bind a run to the snapshot it actually used,
retain failed-build evidence, and define how old a fallback may be before the
requested task must wait. Keep snapshot preparation separate from live service
startup and session-only secrets. Validate failure and recovery without hiding
age behind a green startup indicator. Source speed claims and customer quotes
are not local comparative evidence. Only the primary static body was read;
linked docs and the page image remain pending. No cloud agent, build, dashboard,
secret or deployment action was performed.

## Source evidence: buffered streaming still needs a report-level frontier

ClickHouse's [AMP migration account](https://clickhouse.com/blog/amp-clickhouse-oss-to-clickhouse-cloud)
moves Shopify updates through EventBridge/Lambda and buffered delivery rather than
twice-daily full copies. Historical staleness and a 1.2-TB server are source claims;
the account does not give equivalent after-measurements isolating the effects of
streaming, provider, buffering and operational changes. Fast arrival alone does
not establish that the latest correct merchant report is visible.

**Proposed transfer:** bind freshness to the accepted source update, buffered
flush, durable publication and consumer-visible latest version. Per
`insert-mutation-avoid-update` and `insert-optimize-avoid-final`, background
replacement is separate from query-time latest-version semantics, and a forced
merge is not the acceptance oracle. Per `insert-async-small-batches`, acknowledge
buffer admission separately from flush; the case does not specify its wait mode.
Per `insert-batch-size`, the cited 1,000-row minimum differs from the 10K–100K
preferred range; measure part pressure and bounded report age for the actual
workload. No keys, versions, settings or queries were supplied for validation.
The body was read; recording, four images and engine/async documentation remain
pending. No database connection, query, insert, schema or production change ran.

## Source evidence: a connected client can still lack live subscriptions

Slack's [real-time messaging account](https://slack.engineering/real-time-messaging/)
sends an initial gateway message before asynchronously subscribing the gateway to
the user's channel servers. Connection acceptance is therefore distinct from
coverage of the required subscriptions. Ordinary message publication travels
through Webapp/admin/channel/gateway servers; nonpersisted typing events use a
different path. Visible-user presence subscriptions intentionally cover a subset.

**Proposed transfer:** declare the ready subscription set, the initial snapshot
frontier and the rules for updates arriving during setup, reconnect or owner
replacement. Verify permitted loss, ordering, replay, duplicate handling and
changed authorization at the client, rather than a green connection indicator.
The reported 500-ms delivery and under-20-second replacement do not specify all
percentiles, loads or recovery semantics. Sixteen million abstract channel IDs
per host is not sixteen million simultaneously active chat channels. The body was
read; ten images and implementation details remain pending. No websocket,
failover, messaging or production test was performed.

## Source evidence: component timing and a changed acceptance region

Microsoft's [PIVOT account](https://www.microsoft.com/en-us/research/blog/physics-matters-haptic-pivot-an-on-demand-controller-simulates-physical-forces-such-as-momentum-and-gravity/)
reports sub-millisecond polling inside a tracking/control/actuation/contact path;
that component bound is not end-to-end contact latency. Increasing collision
radius and using visuomotor illusion also change what counts as catching the
object. A 55.9-mph simulated catch is not a physical-projectile safety result.

**Proposed transfer:** bind each latency to its start/end events, units and
consumer predicate. Preserve the printed timing ambiguity: 190 degrees times
0.55 ms/degree gives 104.5 ms, unlike the stated 340 ms. A reversed unit would
roughly reconcile it, but peak/average motion or other assumptions remain unknown.
Do not repair a source by guessing its units or improve a score by broadening its
acceptance region. The body was read; paper, six images and recording remain
pending. No hardware, consent action, renderer or physical experiment ran here.

## Source evidence: a probe has its own state, validity window and cost

The directly cited historical [TracePoint reference](https://ruby-doc.org/core-2.6.5/TracePoint.html)
returns the previous enabled state from its non-block enable/disable operations;
that return value is not a report of the new state. Its scoped implementation
restores the previous state through an ensure path. Event accessors also depend
on the active callback, thread and event type; retaining a trace handle does not
make its event facts valid in a later asynchronous consumer.

The companion [ObjectSpace reference](https://ruby-doc.org/stdlib-2.6.5/libdoc/objspace/rdoc/ObjectSpace.html)
counts nested tracing starts and stops. One scoped stop releases one start;
clearing recorded allocations explicitly leaves the TracePoints alone. The
source warns of large tracing overhead. Its object-memory totals are incomplete,
especially for native data, and are not total malloc or process RSS. Missing
allocation information can return nil. Some count APIs overwrite a supplied
result hash to reduce the probe's own allocations.

**Proposed transfer:** declare observation scope and supported events, copy facts
while valid, and bind each published sample to an immutable observation window.
Distinguish missing measurements from zero. Restore the prior observation state
on failure; do not disable another caller's active probe. Stop instrumentation,
clear retained records and release outputs as separate lifecycle steps. Measure
observer overhead and bound retained data before an authorized run. All prose,
examples and embedded method source on both cited pages were read; their
publisher-labeled Ruby version is not a verified local runtime. No probe, heap
dump, callback, profiler or source program ran here.

## Source evidence: source offsets, window panes and durable output differ

The [Beam 2.5.0 KafkaIO reference](https://beam.apache.org/releases/javadoc/2.5.0/org/apache/beam/sdk/io/kafka/KafkaIO.html)
prioritizes a runner checkpoint, then a Kafka consumer offset when auto-commit is
enabled, then the latest offset by default. Starting without recovery state does
not automatically recover the beginning of the stream. Its default processing-time
timestamps and wall-time watermark are distinct from a configured event-time
policy. Broker-committed filtering, optional offset finalization and a supported
runner's exactly-once sink option do not certify arbitrary downstream effects.

The [Beam 2.0.0 Window reference](https://beam.apache.org/releases/javadoc/2.0.0/org/apache/beam/sdk/transforms/windowing/Window.html)
assigns existing elements to logical windows; subsequent key/window grouping
performs the grouping operation. Trigger firing, accumulating or discarding panes,
allowed lateness and output timestamp combination are separate choices. Lateness
and cleanup follow the system watermark, not a generic wall-clock TTL. Cleanup
may occur without an output pane marked last, depending on closing behavior.

**Proposed transfer:** declare the source timestamp policy, recovered offset set,
watermark, pane mode and consumer revision semantics independently. Verify missing
recovery state, late data, repeated panes, replay and sink publication at their
owners. Preserve source identity before dropping metadata needed for duplicate
handling. A fired pane or advanced consumer offset is not a completeness receipt.
Both API pages were read in full; their different historical versions and the
separately read unversioned execution model are not one qualified deployment.
No broker, SDK, pipeline, sink or production test was executed.

## Source evidence: bind a status to its operation, target and units

Fly's [September 2020 changelog](https://fly.io/blog/the-september-fly-changelog-new-names-and-easier-updates/)
describes `init --nowrite` creating an app while preserving local `fly.toml`.
The flag's local-file scope does not mean absence of remote mutation. Its
installer retained the `flyctl` binary behind a `fly` symlink; an actual binary
rename was future work. An allocation attempt could report failure even after
rollback. Bind the invoked binary, effective app, config and allowed side effects
to the operation; publish attempted change and recovered service as separate
outcomes. The body was read; release tags, forum and media audit remain open.
No CLI, update, app creation or rollback was executed.

Ramp's [internship account](https://builders.ramp.com/post/sat-fall-internship)
reports displaying requested and paid currencies separately and using an
OCR/LLM-derived merchant category. The complete published MDX component was read
statically, without execution, along with all three image assets; the JPEG/MPO
asset's two stored pictures were inspected separately. This is source recovery,
not rendered-page or backend proof. The reimbursement screenshot displays
760.44 km × $0.42 = $532.31 CAD, plus $370.33 USD. Direct multiplication gives
319.3848; the rate basis, conversion and reconciliation are unexplained. Preserve
the discrepancy without asserting a live money bug or inventing an FX rate.

**Proposed transfer:** carry original amount/unit, normalized amount, rate,
valuation time, rounding and settlement evidence as separate facts. Reconcile
displayed arithmetic with the owning calculation before treating a UI total as
verified. Keep predicted merchant category distinct from an authorized spending
rule; future-control language and an MFA prototype are not deployed controls.
Other cited material remains unread. No financial action, message, source
program or production change occurred.

## Source evidence: a displayed route does not identify the content owner

Google's [2017 AMP URL explanation](https://developers.googleblog.com/whats-in-an-amp-url/)
distinguishes publisher, cache and viewer URLs. A hidden iframe may already hold
content before activation; the viewer can update a same-origin history route
without a hard navigation. Its displayed origin therefore does not become the
publisher's origin. A header and canonical sharing link provide attribution,
not independent content integrity or permission to use the publisher's identity.

**Proposed transfer:** bind consumer status to content identity, owner and
visibility state as well as the transport/viewer route. Test activation, refresh,
canonical sharing and missing attribution separately. Count hidden preload work
when measuring total latency and cost; a cheap reveal does not mean zero earlier
network or CPU work. The body was read; four figures and cited specifications
remain open. Android sharing and Web Share plans in this historical source do
not establish current capability. No browser, share or cache action ran here.

## Source evidence: retention reasons and offline readiness have separate owners

Notion's [offline-storage account](https://www.notion.com/blog/how-we-made-notion-available-offline)
and all seven original figures separate a page's retained membership from the
independent reasons supporting it. `offline_action` records the origin, immediate
parent, affected page and reason; `offline_page` is the resulting retained set.
In the pictured example, removing database D's actions removes D and Y while
preserving X through its separate favorite action. Later descendants inherit
from the surviving origin X. A single boolean or anonymous reference count
cannot explain which support to remove when a particular origin changes.

**Proposed transfer:** retain independently identifiable support at the existing
retention owner, deriving membership from the remaining support set. Reconcile
only the affected origin/hierarchy against a versioned snapshot. Make support
changes, membership publication and eviction safe against concurrent additions;
removing one reason must not delete another reason's data. Bound origins, edges,
depth, descendants, retained bytes and reconciliation work. Declare root/self-edge
and cycle rules instead of copying the example as a generic traversal algorithm.
Use a simpler membership model when there is truly only one lifecycle owner.

Retention eligibility is separate from readiness: advertise offline availability
only after the required dependency set is durably usable under the intended
schema and permission contract. The source's current database view is bounded
to up to fifty pages; that is not complete coverage of every database row.
Its update figure annotates snapshot creation with `10m` debouncing, while the
reconnect figure returns `lastSnapshotAt`; the prose uses `lastUpdatedTime`.
These names and drawings do not prove an immediate freshness bound or define
comparable revision semantics. Notification, snapshot creation, local commit,
usable display and latest accepted server mutation remain separate frontiers.

Check removal of one of two reasons, concurrent reacquisition during eviction,
a moved descendant, root self-links, interrupted downloads, stale snapshots,
missed notifications and revoked access at the real consumer. Verify the exact
retained dependency set and its revision, not just a positive support count.
The figures use `toggle` where prose names `toggled`; enum and timestamp semantics
require the actual contract. These are proposed checks, not a reproduced SQLite,
CRDT, sync or RLD implementation. Other language editions and historical versions
remain unread; this reading does not establish current production behavior.

## Source evidence: requested controls can vanish before the consumer

GitHub's [historical SRI account](https://github.blog/security/subresource-integrity/)
links to [Sprockets Rails at revision 600f981](https://github.com/rails/sprockets-rails/tree/600f981fe79ff2d4179baf84bd18fac5acb58b5e).
The pinned helper removes `integrity` when its request is not SSL. With automatic
integrity requested, its ordinary path consults manifest or environment metadata;
missing metadata can produce a tag without the attribute. The debug path does not
perform the same automatic insertion. Requesting the control and returning HTML
therefore do not establish that the generated resource is covered.

The tests compare rendered tags and local asset responses, not a browser's
acceptance of correct bytes or rejection of altered bytes. Two debug-manifest
integrity test methods have empty bodies. Computed examples use `sha256-`, while
the README and manually seeded metadata use `sha-256-`. Preserve that historical
inconsistency; neither test existence nor a matching string proves current
browser support. The README's claim about absent precompile errors also differs
from the helper and tests that explicitly raise `AssetNotPrecompiled`.

GitHub's [normalized scripts repository at revision 2e68071](https://github.com/github/scripts-to-rule-them-all/tree/2e68071ef33c5c6f0d525db00997cd333ff93e8d)
shows the same boundary through a different interface. Stable names simplify
discovery, but `server` and a local `console` call an update that can migrate a
database; `test` can reset it. Its included CI workflow only invokes ShellCheck.
A familiar entry point or linting workflow does not establish a safe environment,
the requested test coverage or the application's required result.

**Proposed transfer:** retain requested policy, resolved inputs, generated output
and consumer enforcement as separate facts at the existing owners. Bind them to
the same artifact and release generation. Check the final emitted control after
transport, debug, cache, manifest and fallback branches. When the required control
cannot be established, preserve that unavailable state instead of reporting ready
because a configuration flag was set or a command returned normally.

Declare each command's target environment and actual state effects through its
composition path before execution. Reuse existing scripts and publication owners;
normalizing names does not authorize installation, reset, migration or release.
Bound generated resources, retained artifact generations, inspection work and
recovery. Keep the last admitted compatible artifact set under its real retention
contract rather than trusting a version label or deleting old assets blindly.

Falsify a transfer with independently specified absent or mismatched metadata,
changed debug/transport state, an old manifest paired with new bytes and a cleanup
that removes nothing. In the source cleanup test, the assertion that the old file
was removed is commented out; checking only that the new file exists misses that
failure. Require the intended consumer result and bounded recovery, including an
explicit unresolved result where evidence is missing. These checks were not run.

All 45 public tracked Rails files, including the PNG fixture, and all 11 scripts
repository files were read. The Rails CI notification's encrypted value remains
opaque; no secret was decrypted or used. Dependencies, browsers and source tests
were not executed. Other directly cited SRI works remain unread, so its parent
source group is incomplete. No RLD adoption is established. Research provenance:
`technical-blog-blueprints-20261018/bulk-7-continuation-12/`
`first-SRI-pinned-repository-full-file-pass/` and `bulk-7-continuation-11/`
`third-scripts-repository-full-work-pass/`.

## Source evidence: a hosted interface does not own the full ingest path

The directly cited [ClickStack Cloud account](https://clickhouse.com/blog/announcing-clickstack-in-clickhouse-cloud)
and its two static diagrams show HyperDX and ClickHouse inside the Cloud boundary,
while the OpenTelemetry collector remains self-managed. Its available text is
read; the inline animation remains unread. A newer beta banner coexists with
the body's historical private-preview description, so neither is silently
generalized into a current full-stack availability claim.

**Proposed check:** bind readiness to each actual responsibility: collector
input coverage and retry state, durable storage, query visibility, permitted
data access and the user's completed investigation. A working hosted UI cannot
close a failed producer or missing historical interval. When sharing storage
across separate compute endpoints, observe both ingestion and query pressure;
a diagram of separate replicas is not proof that every resource is isolated.
Keep this as an existing-owner check, with declared load and freshness bounds,
rather than creating another monitoring service. No local deployment or
mixed-workload qualification was performed.

The launch article's fully inspected SQL demo shows an edited query draft
while the displayed result population changes. **Proposed consumer check:**
bind rows and histograms to the accepted query version and data cursor; keep draft
input distinct from that accepted state. A changing count cannot establish that
the visible draft was executed. All 144 available frames were inspected, including
source-authored blur; this is source evidence, with no interaction test or local
implementation proof.

## Source evidence: deployment boundaries and metric labels need direct checks

The [Anthropic deployment account](https://clickhouse.com/blog/how-anthropic-is-using-clickhouse-to-scale-observability-for-ai-era)
and all three inline images were read. It describes internally operated control
and data planes, Kubernetes, one Keeper per availability zone, object storage,
Vector ingestion and Prometheus monitoring. Its qualitative operational benefits
and a pictured model recommendation do not establish quantified capacity or
verified isolation. **Proposed transfer:** trace telemetry, administrative
control, storage credentials and permitted egress through their real owners;
test recovery and usable investigations within that boundary. Internal hosting
does not remove ingestion, coordination or operator responsibilities. No local
deployment, security test or production adoption is established.

ClickStack's [August update](https://clickhouse.com/blog/whats-new-in-clickstack-august)
adds arbitrary-value aggregation, automatic reverse source connections, aliases
and configurable row limits. Its alias screenshot names a response-size
expression “response time”; the aggregation screenshot selects 99th percentile
with an alias “90_duration,” while the prose SQL uses 0.9. Preserve those source
differences. **Proposed consumer checks:** bind labels to expression, units,
percentile and grouping grain; validate them against the owning computation.
Use an arbitrary label only when its uniqueness is proven or its representative
meaning is explicit. It cannot identify the node responsible for every event
in a service aggregate. A reverse UI connection is correlation configuration,
with event identity, time coverage and access checks still required. Declare
truncated search/export populations separately from all matching records.
The article's full text and five static figures were read; two animations and
four live query-result widgets remain uninspected. No query was executed.

## When To Use

✅ **Good fit:**
- Systems with multiple independent data pipelines
- Applications that need a single `/readyz` endpoint across services
- Deployments with Prometheus-based monitoring
- Frontends that display data freshness warnings

❌ **Over-engineered for:**
- Single-pipeline applications (just check the pipeline directly)
- Systems where all data comes from a single database (use DB health checks)
- Stateless APIs without background processing
