# Precomputed Snapshot Materialization

> Compute a bounded response snapshot on the write path so reads avoid repeated domain aggregation, while exposing the source cut and publication state.

The code below is an illustrative historical sketch, not a production account
contract. Its default zeros, fallback values and floating-point examples do not
establish source availability, complete history, financial correctness or a
verified implementation.

---

## Problem Statement

Real-time dashboards need to display derived metrics: health factors, funding rates, 24h volume, collateralization ratios, peg deviations. Computing these on every API request requires:

1. Scanning timeseries tables for 24h windows
2. Iterating all sub-entities for aggregate health
3. Cross-referencing configuration tables for parameters
4. Applying domain-specific math (annualization, weighted averages)

This turns every dashboard refresh into a multi-join, multi-scan query that degrades with data volume. The Precomputed Snapshot pattern moves repeated aggregation to the write path. A bounded snapshot and indexed lookup can bound read work; an unbounded JSON payload or sub-entity list cannot be described as constant-cost serving.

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
│  → No repeated aggregation on read      │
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

**Performance boundary:** One row avoids recomputing its domain aggregates. Lookup, I/O, JSON decoding and response transfer still cost work. Bound payload size and measure latency at the consumer; this example does not prove response time independent of all data volume.

---

## Design Decisions

### Why JSONB, Not Separate Columns?

1. **Schema evolution without migration.** Adding a new derived metric means updating the materialization function — no `ALTER TABLE` needed.
2. **Atomic publication.** Publish one snapshot only after its inputs share the required source cut and concurrent materializers have a defined owner/order. A transaction alone does not prove that separately read inputs used one consistent version.
3. **Frontend contract.** The JSON shape IS the API response shape. No intermediate serialization layer.

### Why Write-Path, Not Read-Path Cache?

1. **Consistency at a cut.** Materializing with the owning write can preserve an indexed version when input isolation, ordering and publication are enforced. It does not prove the indexer has caught up with the source.
2. **A different refresh obligation.** Serving the owned snapshot can remove a separate read-through cache. Time windows, quiet periods, source corrections, reorgs and failed publication still need explicit refresh/recovery behavior.
3. **Observability.** The snapshot's block identity and timestamp describe its cut. Compare them with the required canonical source and consumer freshness contract; a block number alone is insufficient.

### Distinguish durable materialization from a disposable cache

Shopify's [Shop app caching account](https://shopify.engineering/shop-app-custom-caching-solution),
read with all three diagrams, describes a mutable feed cache beside an
authoritative database. Writers mark the user's cache invalid before a database
write, update its contents afterward and use a pending-write count to keep
overlapping updates from prematurely marking it valid. A short-expiry marker is
used when deciding whether an abandoned count can be recovered. The source
reports about 15% less database load and 20% lower overall GraphQL latency after
a write-only rollout and then database/cache shadow comparisons.

Those observations do not establish a universal never-stale guarantee. The
article does not specify the bound or fence that prevents a paused writer from
outliving the expiry marker and committing after a rewarm. Expiry establishes
elapsed time, not the writer's inability to make another accepted mutation.
Counter initialization/eviction, failed decrements, an interrupted fill and
concurrent recovery also need an explicit contract before copying this protocol.

The directly cited [IdentityCache README](https://github.com/Shopify/identity_cache),
read completely as an entry document, explicitly accepts lost invalidations and
restricts use to places where inconsistency is tolerated. It names crashes
between commit and invalidation, network failures, cache flushes interrupting
invalidation, and namespace rollouts as failure cases. It also warns against
using a cached value as the basis of a database transaction. Neither the Shop
article nor this README proves that arbitrary cache reads can own financial
facts. No entire repository was inspected.

**Proposed transfer:** choose whether a stored value is an owned materialized
fact or a disposable acceleration copy. Preserve that choice through its write
path and API. A disposable copy needs source identity/version, bounded retention,
eligibility for serving and a fallback to the owner. An owned materialization
needs durable replay inputs, completeness checks and an ordered publication cut.
Do not silently switch from one to the other on an error or a timeout.

For overlapping writes, name the record, write attempt, source generation and
current publication owner. Before rewarming or releasing a validity gate, prove
that older writes have settled or cannot publish into the new generation. Keep
an unknown writer or unavailable validity record explicit. If such proof is
absent, fall back to the authoritative read or report unavailable rather than
promoting the cache because its timer expired.

Compare equivalent versions during shadowing. A live database value sampled
after a cache read can change legitimately in between; equal counts or a quiet
dashboard do not prove identity/content/order parity. Exercise an interruption
before commit, after commit, before cache publication and during recovery; also
pause a writer past the proposed expiry. Record missed comparisons, stale
responses, fallback load, write amplification, cache bytes and consumer latency.
Fail the transfer if an accepted old write can invalidate a supposedly current
published snapshot. No cache protocol, ORM integration or runtime was changed
or independently benchmarked here.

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

**Boundary:** A historical or configured fallback may be displayed only with its actual provenance and availability state. It does not become a current price, complete history or a measured zero because the primary source is missing. The illustrative snippet above does not encode those required distinctions.

---

## Invariants

1. **Materialization shares the owning event cut and publication order.** The transaction must preserve input consistency and exclude late publication by an older materializer; source freshness remains a separate check.
2. **The snapshot has a versioned serving shape.** Avoid repeated domain aggregation; any presentation formatter remains a separately checked consumer.
3. **Zero-activity entities show flat metrics.** No phantom changes from external price feeds.
4. **The fallback chain has a deterministic priority.** Latest state > historical > deployment config.
5. **All float values are rounded at write time.** The API never returns arbitrary precision.

---

## When To Use

✅ **Good fit:**
- Real-time dashboards with expensive derived metrics
- Systems where read QPS >> write QPS (10:1 or more)
- Entities with sub-entity aggregation (accounts, positions, allocations)
- APIs with measured latency targets and bounded response payloads

❌ **Not appropriate for:**
- Systems where every query has unique filter criteria (use materialized views)
- High-write, low-read systems (materialization cost exceeds read savings)
- Entities with >10,000 sub-entities (snapshot size becomes a concern)
