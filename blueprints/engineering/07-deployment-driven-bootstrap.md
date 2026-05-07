# Deployment-Driven Bootstrap With Oracle Anchoring

> A pattern where the deployer writes a deployment manifest, the indexer reads it on first boot, and runtime parameters (oracle prices, risk limits) are anchored to live upstream data — not hardcoded defaults.

---

## Problem Statement

In systems with an upstream data oracle (price feeds, rate feeds, market data), the deployer and the indexer face a coordination problem:

1. **The deployer** creates contracts parameterized with oracle values (e.g., initial price, interest rate). These values must come from a live, verified source — not stale defaults.

2. **The indexer** must bootstrap with the same values to avoid showing zeros or stale data before the first on-chain event arrives.

3. **The two components share state** via a deployment manifest file, but the contract between them (which fields exist, which are required, which have changed format) drifts over time.

Without a formal handshake, you get: deployer writes `rate_oracle`, indexer reads `mock_oracle`, value is always empty, dashboard shows $0.

---

## Architecture

```
┌────────────────────────────────────────────────────┐
│                   Deploy Phase                      │
│                                                     │
│  1. Fetch live rate from upstream oracle API         │
│  2. Validate freshness (age < MAX_RATE_AGE_SEC)     │
│  3. Deploy contracts with anchored parameters       │
│  4. Write deployment.json with all addresses         │
│  5. POST /admin/reset to indexer                    │
└────────────────────────┬───────────────────────────┘
                         │  deployment.json + HTTP signal
                         ▼
┌────────────────────────────────────────────────────┐
│                   Bootstrap Phase                   │
│                                                     │
│  1. Read deployment.json                            │
│  2. Normalize key aliases (snake ↔ camel)           │
│  3. Validate required fields (fail fast)            │
│  4. Seed entity tables with deployment config       │
│  5. Seed initial block_state with oracle price      │
│  6. Initialize cursor to fork_block                 │
│  7. Write source_status for observability           │
└────────────────────────────────────────────────────┘
```

---

## Component 1: Rate Client (Upstream Oracle Fetch)

```python
@dataclass
class RateSample:
    rate_fraction: Decimal     # Raw rate (e.g., 0.0523 for 5.23%)
    timestamp: int             # Unix timestamp of sample
    source: str                # "api_live" | "api_cached" | "fallback"

class FreshnessPolicy:
    max_age_seconds: int       # Maximum acceptable staleness
    min_rate: Decimal           # Lower bound (reject negative/zero)
    max_rate: Decimal           # Upper bound (reject clearly erroneous)

def fetch_valid_rate_sample(
    api_url: str | None,
    timeout_seconds: float,
    policy: FreshnessPolicy,
    logger: Any = None,
) -> RateSample | None:
    """Fetch and validate a rate sample from the upstream oracle API.

    Returns None if the API is unreachable or the sample fails validation.
    Never raises — callers decide how to handle None (fatal vs fallback).
    """
    if not api_url:
        return None

    try:
        payload = http_get_json(f"{api_url}/api/v1/rate", timeout=timeout_seconds)
    except Exception as e:
        log(logger, "warning", "Rate API unreachable: %s", e)
        return None

    rate = parse_rate(payload.get("rate"))
    if rate is None:
        log(logger, "warning", "Rate API returned unparseable rate: %s", payload)
        return None

    timestamp = parse_timestamp(payload.get("timestamp"))

    # Freshness check
    if timestamp is not None:
        age = int(time.time()) - timestamp
        if age > policy.max_age_seconds:
            log(logger, "warning", "Rate sample stale: age=%ds > max=%ds", age, policy.max_age_seconds)
            return None

    # Bounds check
    if rate < policy.min_rate or rate > policy.max_rate:
        log(logger, "warning", "Rate out of bounds: %s (bounds=[%s, %s])",
            rate, policy.min_rate, policy.max_rate)
        return None

    return RateSample(rate_fraction=rate, timestamp=timestamp or 0, source="api_live")
```

**Never raises.** The rate client returns `None` for any failure — the caller decides whether a missing rate is fatal (`REQUIRE_LIVE_RATE=1`) or acceptable (fallback to default).

---

## Component 2: Deployment Manifest Writer

```python
def write_deployment_manifest(deployed_contracts, config, oracle_state):
    """Write deployment.json — the handshake artifact between deployer and indexer."""
    manifest = {
        # Versioning
        "fork_block": config["fork_block"],
        "deploy_block": latest_block_number,
        "deploy_timestamp": latest_block_timestamp,
        "chain_id": config["chain_id"],

        # Contract addresses
        "core": deployed_contracts["core"],
        "factory": deployed_contracts["factory"],
        "router": deployed_contracts["router"],
        # ... all deployed addresses

        # Per-market config
        "markets": {
            "perp": {
                "type": "perp",
                "market_id": computed_market_id,
                "pool_id": computed_pool_id,
                "collateral_token": deployed_contracts["collateral"],
                "position_token": deployed_contracts["position_token"],
                "oracle_index_price_wad": str(oracle_state.index_price_wad),
                "pool_spot_price_wad": str(oracle_state.spot_price_wad),
                # Risk parameters
                "min_col_ratio": "1200000000000000000",
                "funding_period_sec": 2592000,
            }
        }
    }
    path = Path(config["deployment_json_out"])
    path.write_text(json.dumps(manifest, indent=2) + "\n")
```

---

## Component 3: Bootstrap Reader (Indexer Side)

```python
def load_deployment_json():
    """Load and normalize deployment config.

    Handles key aliases between deployer versions:
      pool_manager ↔ v4_pool_manager
      position_manager ↔ v4_position_manager
    """
    cfg = json.loads(Path(deployment_path).read_text())

    # Key alias normalization
    ALIASES = {
        "pool_manager": "v4_pool_manager",
        "position_manager": "v4_position_manager",
        "quoter": "v4_quoter",
    }
    for old, new in ALIASES.items():
        if old in cfg and new not in cfg:
            cfg[new] = cfg[old]

    # Required field validation — fail fast
    REQUIRED = {"core", "v4_pool_manager", "v4_position_manager"}
    missing = REQUIRED - cfg.keys()
    if missing:
        raise ValueError(f"deployment.json missing: {missing}")

    # Derived defaults
    cfg["session_start_block"] = cfg.get("fork_block") or cfg.get("session_start_block", 0)
    cfg.setdefault("deploy_block", cfg["session_start_block"])
    cfg.setdefault("chain_id", 1)

    return cfg
```

### Entity Seeding

```python
async def bootstrap_entities(db, cfg):
    """Seed entity tables from deployment config."""
    for entry in normalize_entries(cfg):
        entity_id = entry["entity_id"]

        # 1. Upsert entity row
        await db.execute("""
            INSERT INTO entities (entity_id, config, deploy_block, ...)
            VALUES ($1, $2, $3, ...)
            ON CONFLICT (entity_id) DO UPDATE SET
                config = COALESCE(NULLIF(EXCLUDED.config, ''), entities.config),
                ...
        """, entity_id, ...)

        # 2. Seed initial state from oracle price
        oracle_price_wad = entry.get("oracle_index_price_wad")
        if oracle_price_wad and int(oracle_price_wad) > 0:
            initial_price = int(oracle_price_wad) / 1e18
            await db.execute("""
                INSERT INTO block_states (entity_id, block_number, price, normalization_factor)
                VALUES ($1, $2, $3, 1.0)
                ON CONFLICT (entity_id, block_number) DO UPDATE SET
                    price = COALESCE(block_states.price, EXCLUDED.price)
            """, entity_id, entry["deploy_block"], initial_price)

        # 3. Initialize cursor
        await db.execute("""
            INSERT INTO indexer_state (entity_id, last_indexed_block)
            VALUES ($1, $2)
            ON CONFLICT (entity_id) DO NOTHING
        """, entity_id, entry["session_start_block"])

        # 4. Write initial observability record
        await update_source_status(db, f"indexer:{entity_id}", "config",
            entity_id=entity_id,
            last_processed_block=entry["session_start_block"],
        )
```

---

## Component 4: Deploy-Time Handshake

```
Deployer                           Indexer
   │                                  │
   │  1. Deploy contracts             │
   │  2. Compute derived IDs          │
   │  3. Verify on-chain state        │
   │  4. Write deployment.json        │
   │                                  │
   │──── POST /admin/reset ──────────▶│
   │                                  │  5. Read deployment.json
   │                                  │  6. TRUNCATE indexed data
   │                                  │  7. Seed entities from config
   │                                  │  8. Seed initial block_state
   │                                  │  9. Initialize cursors
   │◀── HTTP 200 ─────────────────────│
   │                                  │
   │  10. Save genesis snapshot       │
   │  11. Start services              │  12. Begin polling from cursor
```

---

## COALESCE-On-Update Upsert Pattern

The bootstrap uses `COALESCE(NULLIF(EXCLUDED.x, ''), entities.x)` extensively:

```sql
ON CONFLICT (entity_id) DO UPDATE SET
    token_a = COALESCE(NULLIF(EXCLUDED.token_a, ''), entities.token_a),
    token_b = COALESCE(NULLIF(EXCLUDED.token_b, ''), entities.token_b),
```

**Why:** When redeploying, some addresses may change while others stay the same. If the new deployment config omits a field (empty string), preserve the existing value rather than overwriting with empty. `NULLIF('', '')` converts empty strings to NULL, then `COALESCE` picks the existing non-null value.

---

## Invariants

1. **Rate samples are validated for freshness AND bounds.** A stale rate or a clearly erroneous rate (negative, > 100x expected) is rejected.
2. **The rate client never raises.** It returns `None`; the caller decides whether `None` is fatal.
3. **`REQUIRE_LIVE_RATE=1` makes rate validation non-negotiable.** Production deployments should never use default rates.
4. **Key alias normalization runs before required-field validation.** Old deployer formats don't trigger false "missing field" errors.
5. **Initial block_state uses `COALESCE(existing, seeded)`.** If the indexer already has a price from event processing, the seeded value does not overwrite it.
6. **The deployer signals the indexer explicitly** (`POST /admin/reset`). The indexer does not poll for config changes.
7. **Genesis snapshots are saved AFTER successful bootstrap.** The snapshot includes the seeded state.

---

## When To Use

✅ **Good fit:**
- Systems where deployer and indexer are separate processes/containers
- Environments with oracle-dependent initialization (prices, rates, parameters)
- Systems that need repeatable reset-and-redeploy cycles (staging, simulation)
- Multi-version deployment formats that drift over time

❌ **Over-engineered for:**
- Single-process applications (embed config directly)
- Systems without oracle dependencies (use static config files)
- Immutable deployments (no re-deploy/reset cycle)
