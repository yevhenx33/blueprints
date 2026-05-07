# Page-Model GraphQL For Analytics Frontends

> A pattern where the backend owns page-level data shaping, returning pre-aggregated, pre-joined payloads that map 1:1 to frontend pages — eliminating client-side joins, waterfall fetches, and aggregation logic.

---

## Problem Statement

Analytics dashboards typically assemble data from multiple backend sources: timeseries tables, latest-state snapshots, configuration tables, and derived metrics. Two common anti-patterns emerge:

1. **Client-side join:** Frontend fetches 3–5 separate API calls, then joins and aggregates in `useMemo()`. This creates waterfall loading, inconsistent states (partial data from 3/5 calls), and duplicated business logic.

2. **Generic CRUD endpoints:** Backend exposes raw table-level queries (`/markets`, `/timeseries`, `/stats`), forcing the frontend to understand the data model and compose pages from primitives.

The Page-Model pattern inverts this: the backend exposes **one query per page**, returning exactly the shape the page needs, with all joins and aggregation performed server-side.

---

## Architecture

```
┌─────────────────────────────────────────┐
│            Frontend Page                 │
│                                          │
│  const { data } = useSWR(               │
│    queryKey,                             │
│    () => graphql("DashboardPage", {      │
│      query: DASHBOARD_QUERY,             │
│      variables: { displayUnit: "USD" }   │
│    })                                    │
│  );                                      │
│                                          │
│  // data.dashboardPage.stats             │
│  // data.dashboardPage.chartData         │
│  // data.dashboardPage.tableRows         │
│  // data.dashboardPage.freshness         │
└────────────────┬────────────────────────┘
                 │  Single GraphQL query
                 ▼
┌─────────────────────────────────────────┐
│         GraphQL Resolver                 │
│                                          │
│  @strawberry.type                        │
│  class Query:                            │
│    @strawberry.field                     │
│    def dashboard_page(                   │
│      self, display_in: str              │
│    ) -> DashboardPage:                   │
│      stats = compute_aggregate_stats()   │
│      chart = query_timeseries_rollup()   │
│      rows = query_market_latest()        │
│      return DashboardPage(               │
│        freshness=get_freshness(),        │
│        stats=stats,                      │
│        chart_data=chart,                 │
│        markets=rows,                     │
│      )                                   │
└────────────────┬────────────────────────┘
                 │  Reads from pre-aggregated tables
                 ▼
┌─────────────────────────────────────────┐
│          Database Layer                  │
│  ─ market_latest (snapshot table)        │
│  ─ hourly_rollup (pre-aggregated)        │
│  ─ source_status (freshness)             │
└─────────────────────────────────────────┘
```

---

## Core Principles

### 1. One Query Per Page

Every distinct frontend page has exactly one GraphQL query root. The query returns everything the page needs to render without additional fetches.

```graphql
# Landing dashboard
query DashboardPage($displayIn: String!) {
  dashboardPage(displayIn: $displayIn) {
    freshness { ready status generatedAt }
    stats { totalSupply totalBorrow avgApy marketCount }
    chartData { timestamp tvl avgApy }
    markets { id symbol supply borrow apy utilization }
  }
}

# Detail page
query DetailPage($id: String!, $chartLimit: Int!) {
  detailPage(id: $id, chartLimit: $chartLimit) {
    freshness { ready status generatedAt }
    entity { id symbol supply borrow apy }
    rateChart { timestamp supplyRate borrowRate }
    flowChart { timestamp inflow outflow net cumulative }
  }
}
```

### 2. Backend Owns Aggregation

Financial metrics (weighted averages, utilization ratios, annualized rates) are computed server-side. The frontend never divides `borrow / supply` to get utilization — it receives a pre-computed value.

```python
# Server-side
stats = {
    "averageApy": weighted_avg(markets, "apy", weight="supply"),
    "utilization": total_borrow / total_supply if total_supply > 0 else 0,
    "marketCount": len(active_markets),
}
```

**Why:** Financial aggregation has edge cases (division by zero, negative values from bad debt, NaN from unpriced assets). Centralizing this logic ensures consistent handling across all consumers.

### 3. Freshness Envelope

Every page-level response includes a freshness block:

```graphql
type Freshness {
  ready: Boolean!        # Is data current enough for display?
  status: String!        # "ready" | "stale" | "degraded"
  generatedAt: Int!      # Unix timestamp of response assembly
}
```

The frontend uses this to:
- Show/hide stale-data warnings
- Adjust refresh intervals (poll faster when degraded)
- Log data quality metrics

### 4. Deterministic Cache Keys

SWR (or React Query) keys are generated by a factory function with explicit versioning:

```js
export const queryKeys = {
  dashboardPage: (url, displayIn) =>
    [url, "api.dashboard.v1", { displayIn }],

  detailPage: (url, id, limit) =>
    [url, "api.detail.v1", { id, limit }],
};
```

**Key structure:** `[apiUrl, "api.{name}.v{version}", { ...variables }]`

- `apiUrl` — cache isolation between environments (staging vs prod)
- Version suffix — safe cache invalidation on schema changes (bump `v1` → `v2`)
- Variables object — SWR serializes this for identity comparison

### 5. No Simulation Polling on Analytics Routes

Analytics data refreshes on a slow cadence (30s). Real-time simulation data refreshes fast (2–3s). These must not share polling infrastructure:

```js
// Analytics pages
const SWR_CONFIG_ANALYTICS = {
  refreshInterval: 30_000,
  dedupingInterval: 5_000,
  revalidateOnFocus: false,
};

// Simulation pages
const SWR_CONFIG_SIMULATION = {
  refreshInterval: 2_000,
  dedupingInterval: 1_000,
  revalidateOnFocus: true,
};
```

---

## Implementation Pattern

### Backend (Python/Strawberry GraphQL)

```python
@strawberry.type
class DashboardPage:
    freshness: Freshness
    stats: DashboardStats
    chart_data: list[ChartPoint]
    markets: list[MarketRow]

@strawberry.type
class Query:
    @strawberry.field
    def dashboard_page(self, display_in: str = "USD") -> DashboardPage:
        freshness = self._compute_freshness()
        stats = self._aggregate_stats(display_in)
        chart = self._query_chart(display_in)
        markets = self._query_markets(display_in)
        return DashboardPage(
            freshness=freshness,
            stats=stats,
            chart_data=chart,
            markets=markets,
        )
```

### Frontend (React + SWR)

```jsx
function DashboardPage() {
  const { data, isLoading } = useSWR(
    queryKeys.dashboardPage(API_URL, "USD"),
    ([, , vars]) => graphql("DashboardPage", {
      query: DASHBOARD_QUERY,
      variables: vars,
    }),
    SWR_CONFIG_ANALYTICS,
  );

  const page = data?.dashboardPage;
  const stats = page?.stats;
  const markets = useMemo(() =>
    (page?.markets || []).map(m => ({
      ...m,
      supply: Math.max(0, Number(m.supply) || 0),
      apy: Math.max(0, Number(m.apy) || 0),
    })),
    [page],
  );

  // Render directly — no joins, no additional fetches
}
```

---

## Anti-Patterns This Prevents

| Anti-Pattern | Page-Model Solution |
|-------------|-------------------|
| 3 parallel fetches for one page | Single query returns everything |
| Client-side `useMemo` to join datasets | Backend pre-joins in resolver |
| `useEffect` waterfall (fetch A → then fetch B) | All data in one atomic response |
| Inconsistent aggregation across pages | Backend is single source of math |
| Manual cache key strings | Factory function with versioning |
| Stale data displayed without warning | Freshness envelope in every response |
| Fast polling on slow-changing data | Separate refresh configs per domain |

---

## When To Use

✅ **Good fit:**
- Analytics dashboards with pre-known page layouts
- Applications where the backend can pre-aggregate efficiently
- Teams where frontend developers should not write financial math
- GraphQL APIs serving React/SWR frontends

❌ **Not appropriate for:**
- Highly dynamic UIs where users build custom queries (use generic endpoints)
- Real-time streaming (use WebSockets/SSE instead)
- Simple CRUD applications (page-model adds unnecessary coupling)
