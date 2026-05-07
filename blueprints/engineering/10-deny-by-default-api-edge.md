# Deny-By-Default API Edge

> A pattern where the public-facing reverse proxy explicitly allowlists every routable path, denies everything else, and maintains physically separate public vs internal route surfaces.

---

## Problem Statement

Backend services expose operational endpoints (`/admin/reset`, `/config`, `/metrics`, `/healthz`, `/status`) alongside public API endpoints (`/graphql`, `/api/data`). In development, all endpoints are accessible. In production, exposing operational endpoints creates:

1. **State corruption:** `/admin/reset` truncates all data. One misconfigured client can wipe production.
2. **Information leakage:** `/metrics` exposes internal timing, queue depths, error rates. `/status` reveals database topology.
3. **Unauthorized access:** `/config` may expose deployment secrets or internal parameters.

The Deny-By-Default pattern ensures that only explicitly listed paths are routable from the public internet.

---

## Architecture

```
                          ┌─────────────────┐
                          │   Public Internet │
                          └────────┬─────────┘
                                   │
                                   ▼
                    ┌───────────────────────────────┐
                    │    Reverse Proxy (nginx)       │
                    │                                │
                    │  LAYER 1: Deny Internal Routes │
                    │    /admin/*    → 404            │
                    │    /config     → 404            │
                    │    /healthz    → 404            │
                    │                                │
                    │  LAYER 2: Public Allowlist      │
                    │    /graphql   → backend:5000    │
                    │    /api/data  → backend:5000    │
                    │    /api/status → backend:5000   │
                    │    /readyz    → backend:5000    │
                    │                                │
                    │  LAYER 3: Catch-All Deny        │
                    │    /api/*     → 404             │
                    │                                │
                    │  LAYER 4: Internal-Only (IP)    │
                    │    /metrics   → allow 172.16/12 │
                    │    /status    → allow 127.0.0.1 │
                    │               deny all          │
                    │                                │
                    │  LAYER 5: Static + SPA Fallback │
                    │    /assets/*  → static files    │
                    │    /*         → index.html      │
                    └───────────────────────────────┘
```

---

## Implementation (nginx)

### Layer 1: Block Internal Routes First

```nginx
# Never expose internal control-plane routes at the edge.
# These MUST come before any proxy_pass rules.
location ~ ^/(admin/reset|config|healthz|livez|readyz-internal)$ {
    return 404;
}
```

**Why first:** nginx evaluates `location` blocks in a specific order. Explicit deny blocks must be declared before proxy rules to prevent a more general rule from accidentally matching.

### Layer 2: Explicit Public Allowlist

```nginx
# Resolve backend via Docker's embedded DNS
resolver 127.0.0.11 valid=10s ipv6=off;

# GraphQL endpoint → backend container
location /graphql {
    set $backend http://backend:5000;
    proxy_pass $backend;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Request-ID $request_id;
    client_max_body_size 256k;
}

# Public readiness probe (safe to expose)
location /readyz {
    set $backend http://backend:5000;
    proxy_pass $backend/public-readyz;    # Note: rewrites to internal path
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}

# REST API — explicit path allowlist only
location ~ ^/api/(data|manifest|status|events|history)/?$ {
    set $backend http://backend:8080;
    proxy_pass $backend;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

**Path rewriting for readiness:** The public-facing `/readyz` maps to the internal `/public-readyz` endpoint, which returns a sanitized subset of health information. The full `/readyz-internal` (which may include DB connection strings) is blocked by Layer 1.

### Layer 3: Catch-All API Deny

```nginx
# Deny any other /api/* paths by default
location /api/ {
    return 404;
}
```

**This is the critical line.** Without it, adding a new `/api/debug` endpoint to the backend would automatically become public. With the catch-all deny, new endpoints are private by default — you must explicitly add them to the allowlist.

### Layer 4: Internal-Only Routes (IP Restricted)

```nginx
# Metrics — only from internal Docker network and localhost
location /metrics {
    allow 127.0.0.1;
    allow 172.16.0.0/12;    # Docker default bridge CIDR
    deny all;
    set $backend http://backend:5000;
    proxy_pass $backend/metrics;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}

# Full status — internal only
location /internal/status {
    allow 127.0.0.1;
    allow 172.16.0.0/12;
    deny all;
    set $backend http://backend:5000;
    proxy_pass $backend/status;
}
```

### Layer 5: Static Assets + SPA Fallback

```nginx
# Cache static assets (hashed filenames — safe to cache forever)
location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# Font files (content-hashed, cache 1y)
location /fonts/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

# fonts.css — NOT immutable (content may change across deploys)
location = /fonts.css {
    expires 1h;
    add_header Cache-Control "public, must-revalidate";
}

# SPA fallback — must be LAST
location / {
    try_files $uri $uri/ /index.html;
}
```

### Security Headers

```nginx
# Block sensitive files (dotfiles)
location ~ /\.(git|env|htaccess) {
    deny all;
    return 404;
}

# Security headers on ALL responses
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Hide server version
server_tokens off;
```

### CORS Pinning

```nginx
# In backend service or proxy:
Access-Control-Allow-Origin: https://app.example.com
# NOT: Access-Control-Allow-Origin: *
```

Wildcard CORS (`*`) is acceptable for fully public APIs but dangerous for authenticated or state-mutating endpoints. Pin to the exact frontend origin.

---

## Route Surface Audit Table

| Path Pattern | Public? | IP Restricted? | Purpose |
|-------------|---------|---------------|---------|
| `/graphql` | ✅ | No | Primary data API |
| `/api/data` | ✅ | No | REST data endpoints |
| `/api/manifest` | ✅ | No | Runtime config |
| `/readyz` | ✅ | No | Public health check |
| `/api/*` (catch-all) | ❌ 404 | — | Deny by default |
| `/admin/*` | ❌ 404 | — | Control plane |
| `/config` | ❌ 404 | — | Internal config |
| `/healthz` | ❌ 404 | — | Internal liveness |
| `/metrics` | ❌ | Docker + localhost | Prometheus scrape |
| `/internal/status` | ❌ | Docker + localhost | Ops dashboard |
| `/assets/*` | ✅ | No | Static (immutable cache) |
| `/*` | ✅ | No | SPA fallback |

---

## DNS Resolution for Docker Networks

```nginx
# Required for variable-based proxy_pass in Docker
resolver 127.0.0.11 valid=10s ipv6=off;

# Use $variable in proxy_pass to force DNS re-resolution
set $backend http://backend:5000;
proxy_pass $backend;

# WARNING: Direct proxy_pass does NOT re-resolve DNS
# proxy_pass http://backend:5000;  ← Resolves ONCE at nginx start
```

**Why:** In Docker Compose, container IPs change on restart. Variable-based `proxy_pass` forces nginx to re-resolve the service name via Docker's embedded DNS on every request.

**Exception:** For hosts resolved via `/etc/hosts` (like `host.docker.internal`), direct `proxy_pass` is required because Docker's embedded DNS (127.0.0.11) cannot resolve `/etc/hosts` entries.

---

## Invariants

1. **Deny before allow.** Internal routes are blocked before public routes are defined.
2. **Catch-all `/api/*` returns 404.** New backend endpoints are private by default.
3. **IP-restricted routes use both `allow` and `deny all`.** Missing `deny all` makes `allow` meaningless.
4. **CORS is pinned to specific origins.** Never `*` for state-mutating endpoints.
5. **`server_tokens off`.** Never reveal nginx version.
6. **Dotfiles are blocked.** `.git`, `.env`, `.htaccess` return 404.
7. **Static assets use content-hash caching.** `immutable` for hashed filenames, `must-revalidate` for un-hashed files.
8. **SPA fallback is last.** `try_files $uri $uri/ /index.html` is the final location block.

---

## When To Use

✅ **Good fit:**
- Any public-facing web application with a backend API
- Docker Compose deployments where services share a network
- Systems with operational endpoints that must never be public
- SPAs with API proxying through the same domain

❌ **Not necessary for:**
- Purely internal services (no public exposure)
- Applications behind a cloud WAF/API gateway that handles routing
- Development environments (use permissive config locally)
