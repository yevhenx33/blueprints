# Precomputed Snapshot Materialization

> A pattern where the indexer computes a full JSON snapshot at write-time, so every API read is a single-row SELECT with zero computation.

---

## Problem Statement

Real-time dashboards need to display derived metrics: health factors, funding rates, 24h volume, collateralization ratios, peg deviations. Computing these on every API request requires:

1. Scanning timeseries tables for 24h windows
2. Iterating all sub-entities for aggregate health
3. Cross-referencing configuration tables for parameters
4. Applying domain-specific math (annualization, weighted averages)

This turns every dashboard refresh into a multi-join, multi-scan query that degrades with data volume. The Precomputed Snapshot pattern moves all aggregation to the write path, making reads O(1).

---

## Architecture

```
┌─────────────────────────────────────────┐
│          Event Processing Loop           │
│                                          │
│  for each block_batch:                   │
│    1. Decode events → update projections │
│    2. Update sub-entity states           │
│    3. materialize_snapshot(entity_id)     │ ← Aggregation happens here
│    4. Commit transaction                 │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│       Snapshot Column (JSONB)             │
│                                          │
│  entities.snapshot = {                   │
│    "blockNumber": 12345,                 │
│    "state": { ... },                     │
│    "pool": { ... },                      │
│    "derived": {                          │
│      "healthStatus": "SAFE",             │
│      "volume24h": 1234567.89,            │
│      "fundingRateAnnPct": 3.45,          │
│      ...                                 │
│    },                                    │
│    "subEntities": [ ... ]                │
│  }                                       │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│           API Read Path                  │
│                                          │
│  SELECT snapshot                         │
│  FROM entities                           │
│  WHERE entity_id = $1                    │
│                                          │
│  → Zero computation, single row          │
│  → JSON already shaped for response      │
└─────────────────────────────────────────┘
```

---

## Materialization Function

```python
async def materialize_snapshot(db, entity_id):
    """Build and store the complete snapshot for a given entity.
    Called once per block-batch at the end of the indexer transaction."""

    # ── Latest state ──
    latest = await db.fetchrow("""
        SELECT block_number, block_timestamp, metric_a, metric_b,
               price, liquidity, balance_0, balance_1
        FROM block_states
        WHERE entity_id = $1
        ORDER BY block_number DESC LIMIT 1
    """, entity_id)
    if not latest:
        return

    # ── 24H aggregates ──
    cutoff = latest["block_timestamp"] - 86400
    vol_row = await db.fetchrow("""
        SELECT COALESCE(SUM(volume), 0) AS vol,
               COALESCE(SUM(trade_count), 0) AS cnt
        FROM block_states
        WHERE entity_id = $1 AND block_timestamp > $2
    """, entity_id, cutoff)

    # ── 24H price change ──
    # Only compute if there was trading activity (avoid phantom changes)
    if int(vol_row["cnt"]) > 0:
        old_row = await db.fetchrow("""
            SELECT price FROM block_states
            WHERE entity_id = $1 AND block_timestamp <= $2 AND price IS NOT NULL
            ORDER BY block_number DESC LIMIT 1
        """, entity_id, cutoff)
        old_price = float(old_row["price"]) if old_row else float(latest["price"])
        price_24h_pct = ((float(latest["price"]) - old_price) / old_price * 100
                         if old_price > 0 else 0)
    else:
        price_24h_pct = 0  # No trades → flat display

    # ── Sub-entity aggregation ──
    sub_entities = await db.fetch("""
        SELECT address, balance_a, balance_b, debt
        FROM sub_entities WHERE entity_id = $1
    """, entity_id)

    total_collateral = sum(float(s["balance_a"] or 0) for s in sub_entities)
    total_debt = sum(float(s["debt"] or 0) for s in sub_entities)
    collateral_ratio = (total_collateral / total_debt * 100) if total_debt > 0 else 0

    health_status = (
        "SAFE" if collateral_ratio > 200 else
        "WATCH" if collateral_ratio > 120 else
        "DANGER"
    )

    # ── Derived metrics ──
    config = await db.fetchrow(
        "SELECT funding_period, normalization_factor FROM entities WHERE entity_id = $1",
        entity_id
    )
    funding_period = int(config["funding_period"])
    nf = float(config["normalization_factor"])
    price = float(latest["price"])
    reference = float(latest["metric_a"])

    normalized_price = price / nf if nf > 0 else price
    peg_deviation = ((normalized_price - reference) / reference * 100
                     if reference > 0 else 0)
    funding_rate = (normalized_price - reference) / reference if reference > 0 else 0
    funding_ann_pct = funding_rate * (365 * 86400 / funding_period) * 100

    # ── Build JSON blob ──
    snapshot = {
        "blockNumber": latest["block_number"],
        "blockTimestamp": latest["block_timestamp"],
        "state": {
            "entityId": entity_id,
            "price": price,
            "reference": reference,
            "normalizationFactor": nf,
            "liquidity": str(latest["liquidity"]),
        },
        "derived": {
            "pegDeviationPct": round(peg_deviation, 4),
            "fundingRateAnnPct": round(funding_ann_pct, 4),
            "collateralRatioPct": round(collateral_ratio, 2),
            "totalCollateral": round(total_collateral, 2),
            "totalDebt": round(total_debt, 2),
            "volume24h": round(float(vol_row["vol"]), 2),
            "tradeCount24h": int(vol_row["cnt"]),
            "price24hChangePct": round(price_24h_pct, 4),
            "healthStatus": health_status,
        },
        "subEntities": [
            {
                "address": s["address"],
                "balanceA": float(s["balance_a"] or 0),
                "balanceB": float(s["balance_b"] or 0),
                "debt": float(s["debt"] or 0),
                "healthFactor": round(
                    float(s["balance_a"] or 0) / float(s["debt"] or 1)
                    if float(s["debt"] or 0) > 0 else 0, 4
                ),
            }
            for s in sub_entities
        ],
    }

    await db.execute(
        "UPDATE entities SET snapshot = $1 WHERE entity_id = $2",
        json.dumps(snapshot), entity_id
    )
```

---

## API Read Path

```python
@app.get("/api/latest")
async def get_latest(entity_id: str):
    row = await db.fetchrow(
        "SELECT snapshot FROM entities WHERE entity_id = $1",
        entity_id
    )
    if not row or not row["snapshot"]:
        return {"error": "not_found"}
    return json.loads(row["snapshot"])
```

**Performance:** Single row, single column, zero computation. Response time is independent of data volume.

---

## Design Decisions

### Why JSONB, Not Separate Columns?

1. **Schema evolution without migration.** Adding a new derived metric means updating the materialization function — no `ALTER TABLE` needed.
2. **Atomic read.** The entire snapshot is consistent because it's built in a single transaction.
3. **Frontend contract.** The JSON shape IS the API response shape. No intermediate serialization layer.

### Why Write-Path, Not Read-Path Cache?

1. **Consistency.** The snapshot is always consistent with the latest indexed block because it's materialized in the same transaction.
2. **No cache invalidation.** There's no TTL to tune, no stale reads, no thundering herd on cache miss.
3. **Observability.** The `blockNumber` inside the snapshot tells you exactly how fresh the data is.

### Price Change Guard

```python
if int(vol_row["cnt"]) > 0:
    # Compute 24h change from actual trades
else:
    price_24h_pct = 0  # Display flat — no phantom changes
```

Without this guard, inactive entities show random 24h changes from oracle price movements that didn't involve actual trading. The guard ensures the displayed change reflects real activity.

---

## Fallback Chain for Missing Data

```python
# Primary: latest block state
price = float(latest["price"])

# Fallback 1: historical non-null value
if price <= 0:
    historical = await db.fetchrow("""
        SELECT price FROM block_states
        WHERE entity_id = $1 AND price IS NOT NULL AND price > 0
        ORDER BY block_number DESC LIMIT 1
    """, entity_id)
    if historical:
        price = float(historical["price"])

# Fallback 2: deployment config
if price <= 0:
    price = load_deployment_config().get("initial_price", 0)
```

**Why:** Genesis deployments or system restarts may not have a price event yet. The fallback chain keeps the snapshot informative rather than showing zeros.

---

## Invariants

1. **Materialization runs inside the same DB transaction as event processing.** The snapshot is never stale relative to indexed events.
2. **The snapshot is the API response.** No transformation between storage and serving.
3. **Zero-activity entities show flat metrics.** No phantom changes from external price feeds.
4. **The fallback chain has a deterministic priority.** Latest state > historical > deployment config.
5. **All float values are rounded at write time.** The API never returns arbitrary precision.

---

## When To Use

✅ **Good fit:**
- Real-time dashboards with expensive derived metrics
- Systems where read QPS >> write QPS (10:1 or more)
- Entities with sub-entity aggregation (accounts, positions, allocations)
- APIs that must serve sub-100ms responses regardless of data volume

❌ **Not appropriate for:**
- Systems where every query has unique filter criteria (use materialized views)
- High-write, low-read systems (materialization cost exceeds read savings)
- Entities with >10,000 sub-entities (snapshot size becomes a concern)
