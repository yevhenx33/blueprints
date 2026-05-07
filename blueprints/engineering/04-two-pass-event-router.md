# Two-Pass Event Router With Scoped Projections

> A pattern for indexing heterogeneous event streams where custom protocol events use topic-only filters (no address restriction) while generic events (ERC20 Transfer) use address-restricted filters — merged, deduped, and dispatched into entity-scoped projections.

---

## Problem Statement

Event-driven indexers that track custom smart contracts face a fundamental filtering dilemma:

1. **Custom protocol events** have unique topic signatures but can be emitted from dynamically-created contract addresses (e.g., factory-spawned accounts). Address-filtering would miss events from new contracts not yet registered.

2. **Generic events** like ERC20 `Transfer(address,address,uint256)` share the same topic0 across thousands of unrelated contracts. Topic-only filtering would return massive volumes of irrelevant data.

A single-pass filter must choose: broad (noisy, expensive) or narrow (misses dynamic addresses). The Two-Pass pattern eliminates this trade-off.

---

## Architecture

```
                    ┌──────────────────┐
                    │  Event Source     │
                    │  (RPC getLogs)    │
                    └────────┬─────────┘
                             │
               ┌─────────────┼─────────────┐
               ▼                           ▼
    ┌──────────────────┐        ┌──────────────────┐
    │   Pass 1          │        │   Pass 2          │
    │   Topic-Only      │        │   Address-Filtered │
    │                    │        │                    │
    │   topics: [        │        │   topics: [        │
    │     FundingApplied,│        │     Transfer       │
    │     StateUpdated,  │        │   ]                │
    │     OrderSubmitted,│        │   addresses: [     │
    │     Swap,          │        │     token_A,       │
    │     ...60 topics   │        │     token_B,       │
    │   ]                │        │     nft_manager    │
    │   addresses: null  │        │   ]                │
    └────────┬───────────┘        └────────┬───────────┘
             │                             │
             └──────────┬──────────────────┘
                        ▼
              ┌──────────────────┐
              │  Merge + Dedup   │
              │  Sort by (block, │
              │    logIndex)     │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │  Dispatch Loop   │
              │  topic0 → name   │
              │  name → handler  │
              └────────┬─────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ Handler A│ │ Handler B│ │ Handler C│     Entity-scoped
    │ (Market) │ │ (Account)│ │ (Pool)   │     projections
    └──────────┘ └──────────┘ └──────────┘
```

---

## Pass 1: Topic-Only Filter (Custom Events)

```python
CUSTOM_TOPICS = {
    keccak("FundingApplied(bytes32,uint256,uint256,int256,uint256)"): "FundingApplied",
    keccak("StateUpdated(bytes32,uint128,uint128)"): "StateUpdated",
    keccak("PositionModified(bytes32,address,int256,int256)"): "PositionModified",
    keccak("OrderSubmitted(bytes32,bytes32,address,uint256,...)"): "OrderSubmitted",
    keccak("Swap(bytes32,address,int128,int128,...)"): "Swap",
    # ... all custom protocol events
}

# No address filter — catches events from any contract
pass1_logs = eth_getLogs({
    fromBlock, toBlock,
    topics: [[*CUSTOM_TOPICS.keys()]],
    # address: NOT SET
})
```

**Why no address filter:** Protocol factories create new contracts (broker accounts, vaults) that emit events. If the indexer only watches pre-registered addresses, events from newly-created contracts are missed until a re-scan. Topic-only filtering is safe because custom event signatures are globally unique — collisions with unrelated contracts are cryptographically negligible.

---

## Pass 2: Address-Filtered (Generic Events)

```python
EXTERNAL_TOPICS = {
    keccak("Transfer(address,address,uint256)"): "ERC20Transfer",
}

# Build watch set from registered entities
async def build_watch_set(db):
    watched = set()
    for entity in await db.fetch("SELECT token_a, token_b FROM entities"):
        watched.add(entity["token_a"].lower())
        watched.add(entity["token_b"].lower())
    # Add NFT manager for ERC721 Transfers
    watched.add(config["nft_position_manager"].lower())
    return watched

pass2_logs = eth_getLogs({
    fromBlock, toBlock,
    topics: [[*EXTERNAL_TOPICS.keys()]],
    address: list(watch_set),  # Only from known contracts
})
```

**Why address-filtered:** `Transfer` fires on every ERC20/ERC721 contract on the network. Without address restriction, a single block could return thousands of irrelevant transfer logs.

---

## Merge, Dedup, Sort

```python
def merge_logs(pass1_logs, pass2_logs):
    seen = set()
    merged = []
    for log_entry in pass1_logs + pass2_logs:
        key = (log_entry["transactionHash"], log_entry["logIndex"])
        if key not in seen:
            seen.add(key)
            merged.append(log_entry)
    # Deterministic ordering
    merged.sort(key=lambda l: (l["blockNumber"], l["logIndex"]))
    return merged
```

**Why dedup is necessary:** A custom event emitted from a watched token address would appear in both Pass 1 and Pass 2. Dedup by `(txHash, logIndex)` eliminates doubles.

---

## Entity ID Resolution (3-Tier Routing)

The dispatcher must resolve each log to its owning entity. This uses a 3-tier priority system:

```python
# Tier 1: Indexed entity ID in topic1 (highest priority)
TOPIC1_ENTITY_ID_EVENTS = {"FundingApplied", "StateUpdated", "PositionModified"}

# Tier 2: Pool/market ID in topic1, requires DB lookup
TOPIC1_POOL_TO_ENTITY_EVENTS = {"Swap", "ModifyLiquidity", "OrderSubmitted"}

# Tier 3: Contract address → entity ID (fallback)
# Uses pre-built address_entity_map from DB

async def resolve_entity_id(log_entry, event_name, addr_map, db):
    topics = log_entry["topics"]
    contract = log_entry["address"].lower()

    # Tier 1: Direct entity ID from indexed topic
    if event_name in TOPIC1_ENTITY_ID_EVENTS and len(topics) > 1:
        return normalize_hex(topics[1])

    # Tier 2: Pool ID → entity ID via DB lookup
    if event_name in TOPIC1_POOL_TO_ENTITY_EVENTS and len(topics) > 1:
        pool_id = normalize_hex(topics[1])
        entity_id = await db.fetchval(
            "SELECT entity_id FROM entities WHERE pool_id = $1", pool_id
        )
        if entity_id:
            return entity_id

    # Tier 3: Emitting contract address → entity ID
    return addr_map.get(contract)
```

---

## Dispatch Loop

```python
async def dispatch(log_entry, db, addr_map, w3):
    topic0 = log_entry["topics"][0]
    event_name = ALL_TOPICS.get(topic0)
    if not event_name:
        return  # Unknown event, skip

    entity_id = await resolve_entity_id(log_entry, event_name, addr_map, db)

    # Record raw event (immutable audit trail)
    await db.execute("""
        INSERT INTO events (entity_id, block_number, tx_hash, log_index, event_name, data)
        VALUES ($1, $2, $3, $4, $5, $6)
        ON CONFLICT (tx_hash, log_index) DO NOTHING
    """, entity_id, log_entry["blockNumber"], ...)

    # Route to typed handler
    data_bytes = decode_hex(log_entry["data"])

    if event_name == "FundingApplied" and entity_id:
        decoded = w3.codec.decode(["uint256", "uint256", "int256", "uint256"], data_bytes)
        await market_handler.handle_funding(db, entity_id, decoded)

    elif event_name == "Swap" and entity_id:
        decoded = w3.codec.decode(["int128", "int128", "uint160", "uint128", "int24"], data_bytes)
        await pool_handler.handle_swap(db, entity_id, decoded)

    elif event_name == "ERC20Transfer":
        # Context-dependent routing (token type, NFT, etc.)
        await transfer_handler.handle(db, log_entry, entity_id, addr_map)
```

---

## Entity-Scoped Projections

Every handler writes to entity-scoped tables. This is the projection layer — raw events are transformed into queryable state.

```sql
-- One row per (entity_id, block_number), updated via UPSERT
CREATE TABLE block_states (
    entity_id    TEXT NOT NULL,
    block_number BIGINT NOT NULL,
    block_timestamp BIGINT,
    metric_a     DOUBLE PRECISION,
    metric_b     DOUBLE PRECISION,
    cumulative_c DOUBLE PRECISION,
    PRIMARY KEY (entity_id, block_number)
);

-- UPSERT pattern: each event updates the latest state for its block
INSERT INTO block_states (entity_id, block_number, block_timestamp, metric_a, ...)
VALUES ($1, $2, $3, $4, ...)
ON CONFLICT (entity_id, block_number) DO UPDATE SET
    metric_a = EXCLUDED.metric_a,
    metric_b = COALESCE(block_states.metric_b, EXCLUDED.metric_b);
```

**COALESCE pattern:** When multiple events fire in the same block, each handler updates only the fields it owns. `COALESCE(existing, new)` preserves values set by earlier events in the same block.

---

## Dynamic Watch Set Maintenance

The watch set for Pass 2 must grow as new entities are created:

```python
# On factory event (new entity created)
async def handle_entity_created(db, entity_id, token_a, token_b):
    await db.execute("INSERT INTO entities (...) VALUES (...)")
    # Rebuild watch set for next poll cycle
    global watch_set
    watch_set = await build_watch_set(db)
```

The address map (`contract_address → entity_id`) is similarly rebuilt after entity creation events.

---

## Invariants

1. **Pass 1 never restricts by address.** Custom events must be discoverable from any emitting contract.
2. **Pass 2 always restricts by address.** Generic events without address filtering are prohibitively expensive.
3. **Raw events are persisted before handler dispatch.** If a handler crashes, the event is recoverable.
4. **`ON CONFLICT DO NOTHING` on raw events.** Idempotent re-processing is always safe.
5. **COALESCE in UPSERT projections.** Multiple events in one block must compose, not overwrite.
6. **Entity ID resolution has a deterministic priority order.** Indexed topic > DB lookup > address map.

---

## When To Use

✅ **Good fit:**
- Smart contract indexers with factory-created sub-contracts
- Systems tracking both protocol-specific and generic (ERC20) events
- Indexers that must handle dynamic address sets without re-scanning

❌ **Over-engineered for:**
- Indexers tracking a fixed, known set of contracts (use address-only filter)
- Systems where all events have unique topic signatures (use single-pass topic filter)
- Off-chain event systems (Kafka, SQS) where address filtering doesn't apply
