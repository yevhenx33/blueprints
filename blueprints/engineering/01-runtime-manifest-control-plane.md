# Runtime Manifest Control Plane

> A pattern for normalizing deploy-time configuration into a single, schema-versioned runtime manifest that gates all frontend execution.

---

## Problem Statement

Modern applications deploy with dozens of configuration artifacts: contract addresses, feature flags, infrastructure endpoints, pool parameters, risk limits. These arrive in different formats (JSON files, environment variables, API responses) with inconsistent key names (`broker_factory` vs `brokerFactory`), optional fields, and version drift.

Without a normalization layer, every frontend component must independently:
1. Parse raw config and handle missing fields
2. Know which key aliases are valid
3. Determine whether the system is ready for execution
4. Gate user actions based on degraded state

This scatters safety logic across dozens of files and creates silent failures when config changes.

---

## Architecture

```
┌────────────────────────┐
│  Deploy-Time Artifacts  │
│  ─ deployment.json      │    One or more raw config sources
│  ─ env variables        │    with inconsistent schemas
│  ─ /api/config          │
└──────────┬─────────────┘
           │  HTTP fetch on app init
           ▼
┌────────────────────────┐
│  normalizeManifest()   │    Pure function, zero side effects
│  ─ Schema version gate │    Throws on incompatible version
│  ─ Key alias resolver  │    snake_case ↔ camelCase
│  ─ Type coercion       │    Strings → booleans, numbers
│  ─ Nested normalizers  │    Per-domain (market, pool, token)
│  ─ Feature flag derive │    Capabilities → flags
│  ─ Readiness compute   │    Ready + block reasons
└──────────┬─────────────┘
           │  Returns frozen manifest object
           ▼
┌────────────────────────┐
│  Runtime Manifest      │    Single source of truth
│  ─ schemaVersion: 1    │    for all frontend logic
│  ─ readiness { }       │
│  ─ markets { }         │
│  ─ contracts { }       │
│  ─ infrastructure { }  │
└──────────┬─────────────┘
           │
     ┌─────┼─────────────┐
     ▼     ▼             ▼
  Route   Execution    Feature
  Guard   Gate         Toggle
```

---

## Core Components

### 1. Schema Version Gate

```js
function normalizeManifest(raw) {
  if (!raw) return null;
  if (Number(raw.schemaVersion) !== 1) {
    throw new Error(`Unsupported manifest schema: ${raw.schemaVersion ?? "missing"}`);
  }
  // ... normalize
}
```

**Why:** Hard-fail on incompatible schemas. This prevents silent misinterpretation of config from a newer deployer version. The frontend binary and the manifest schema must be compatible — this is the compile-time check equivalent for runtime config.

### 2. Key Alias Resolution

```js
function normalizeContracts(source, fallback = {}) {
  return {
    brokerFactory: clean(source.brokerFactory || source.broker_factory || fallback.brokerFactory),
    depositAdapter: clean(source.depositAdapter || source.deposit_adapter || fallback.depositAdapter),
    // ... every field accepts both conventions
  };
}
```

**Why:** Deploy tooling (Python, Foundry, shell scripts) naturally produces snake_case. Frontend (React, TypeScript) expects camelCase. Rather than enforcing one convention across the entire stack, the manifest normalizer accepts both and outputs a canonical form.

### 3. Defensive Type Coercion

```js
function normalizeBoolean(value, defaultValue = false) {
  if (typeof value === "boolean") return value;
  if (value == null || value === "") return defaultValue;
  const text = String(value).trim().toLowerCase();
  if (["1", "true", "yes", "y", "on"].includes(text)) return true;
  if (["0", "false", "no", "n", "off"].includes(text)) return false;
  return defaultValue;
}

function normalizeNumber(value, defaultValue = 0) {
  const n = Number(value);
  return Number.isFinite(n) ? n : defaultValue;
}
```

**Why:** Config values arrive as strings from env vars, JSON numbers from API responses, or undefined from optional fields. Every coercion must be explicit and produce a safe default — never `NaN`, never `undefined`.

### 4. Capability-Derived Feature Flags

```js
const featureFlags = {
  bonds: source.featureFlags?.bonds === true || Boolean(contracts.bondFactory),
  coverage: source.featureFlags?.coverage === true || Boolean(contracts.coverageFactory),
  twamm: source.featureFlags?.twamm === true || twamm.enabled,
  liquidity: source.featureFlags?.liquidity === true || Boolean(source.positionManager),
};
```

**Why:** Feature availability is derived from deployed infrastructure, not from manual toggles. If `bondFactory` has a non-zero address, bonds are available. Explicit flag overrides allow force-enabling/disabling for testing.

### 5. Readiness Gate

```js
function normalizeReadiness(raw) {
  const reasons = Array.isArray(raw.reasons)
    ? raw.reasons.map(String).filter(Boolean)
    : [];
  return {
    ready: raw.ready === true && reasons.length === 0,
    status: clean(raw.status) || (raw.ready ? "ready" : "degraded"),
    reasons,
    lagBlocks: raw.lagBlocks == null ? null : Number(raw.lagBlocks),
    maxLagBlocks: raw.maxLagBlocks == null ? null : Number(raw.maxLagBlocks),
  };
}
```

**Invariant:** `ready` is `true` ONLY if explicitly `true` AND zero block reasons. This prevents a partially-ready system from accepting user transactions.

### 6. Execution Block Reason

```js
function executionBlockReason(manifest, marketKey) {
  const readiness = manifest?.readiness || DEFAULT_READINESS;
  if (!readiness.ready) {
    return readiness.reasons.length
      ? `Runtime not ready: ${readiness.reasons.join(", ")}`
      : "Runtime manifest is not ready";
  }
  if (!getMarket(manifest, marketKey)) {
    return `Market ${marketKey} is missing from runtime manifest`;
  }
  return null;  // null = execution allowed
}
```

**Usage pattern:** Every TX-submitting component calls this before showing the submit button:

```jsx
const blockReason = executionBlockReason(manifest, "perp");
<Button disabled={!!blockReason} title={blockReason || "Submit"}>
  {blockReason ? "Unavailable" : "Execute"}
</Button>
```

---

## Data Flow

```
1. App boots → fetches /api/runtime-manifest
2. normalizeManifest(raw) → frozen manifest object
3. Manifest stored in React context / global state
4. Route guards check manifest.readiness.ready
5. Market selectors use getMarket(manifest, key)
6. Execution components call executionBlockReason()
7. Feature toggles read manifest.markets[key].featureFlags
```

---

## Manifest Schema

```typescript
interface RuntimeManifest {
  schemaVersion: 1;
  deploymentId: string;
  chainId: number;
  rpcUrl: string;

  readiness: {
    ready: boolean;
    status: "ready" | "degraded" | "missing";
    reasons: string[];           // ["indexer_behind", "oracle_stale"]
    lagBlocks: number | null;
    maxLagBlocks: number | null;
  };

  markets: Record<string, Market>;
  contracts: Record<string, string>;  // Global shared contracts
}

interface Market {
  type: string;                      // "perp", "spot", "options"
  marketId: string;
  contracts: MarketContracts;
  execution: ExecutionConfig;
  pool: PoolConfig;
  featureFlags: FeatureFlags;
  riskParams: Record<string, any>;
}
```

---

## Invariants

1. **Schema version is non-negotiable.** If the manifest version doesn't match, the app crashes with a clear error rather than silently misinterpreting fields.

2. **Readiness requires explicit `true` AND zero reasons.** A manifest with `ready: true` but `reasons: ["indexer_stale"]` is NOT ready. Belt and suspenders.

3. **Feature flags are derived, not declared.** The presence of a deployed contract address IS the feature flag. Manual overrides exist for testing only.

4. **The normalizer is a pure function.** No side effects, no network calls, no state mutation. Input → output. This makes it trivially testable.

5. **Every field has a safe default.** No field in the normalized output can be `undefined`, `NaN`, or throw on access. Missing strings default to `""`, numbers to `0`, booleans to `false`.

6. **Execution is blocked by default.** Until the manifest loads AND readiness is confirmed AND the requested market exists, all transaction-submitting UI is disabled with a human-readable reason.

---

## When To Use This Pattern

✅ **Good fit:**
- Frontends that consume deploy-time configuration from multiple sources
- Applications where a single missing address can cause transaction failures
- Systems with multiple deployment environments (testnet, staging, mainnet)
- Applications with feature flags derived from infrastructure capabilities

❌ **Over-engineered for:**
- Single-config-file applications
- Purely server-side systems (use environment validation instead)
- Applications without transaction execution (read-only dashboards)
