# Readiness and Observability Contract

> A pattern where all data pipelines write structured status rows to a canonical status table, creating a unified health, readiness, and freshness contract consumed by APIs, dashboards, and alerting.

---

## Problem Statement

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
