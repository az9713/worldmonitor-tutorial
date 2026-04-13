# System design

This document covers the **why** behind World Monitor's architecture. For the **what** (directory layout, file-by-file breakdown), see [ARCHITECTURE.md](../../ARCHITECTURE.md).

---

## 1. System overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Browser / Desktop                        │
│  ┌──────────┐  ┌──────────┐  ┌────────────┐  ┌──────────────┐  │
│  │ DeckGLMap│  │ GlobeMap │  │  Panels    │  │  Workers     │  │
│  │(deck.gl) │  │(globe.gl)│  │(86 classes)│  │(ML, analysis)│  │
│  └────┬─────┘  └────┬─────┘  └─────┬──────┘  └──────────────┘  │
│       └──────────────┴──────────────┘                           │
│                         │ fetch /api/*                          │
└─────────────────────────┼───────────────────────────────────────┘
                          │
           ┌──────────────┼──────────────┐
           │              │              │
    ┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼──────┐
    │   Vercel    │ │  Railway  │ │   Tauri    │
    │ Edge Funcs  │ │ AIS Relay │ │  Sidecar   │
    │ + Middleware│ │ + Seeds   │ │ (Node.js)  │
    └──────┬──────┘ └─────┬─────┘ └─────┬──────┘
           │              │              │
           └──────────────┼──────────────┘
                          │
                   ┌──────▼──────┐
                   │   Upstash   │
                   │    Redis    │
                   └──────┬──────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
        ┌─────▼───┐ ┌─────▼───┐ ┌────▼────┐
        │ Finnhub │ │  GDELT  │ │ ACLED   │
        │ OpenSky │ │  Yahoo  │ │ UCDP    │
        │ CoinGeck│ │  FRED   │ │ FIRMS   │
        │   ...   │ │   ...   │ │   ...   │
        └─────────┘ └─────────┘ └─────────┘
              30+ upstream data sources
```

---

## 2. Deployment topology

| Service | Platform | Role | Source files |
|---|---|---|---|
| SPA + Edge Functions | Vercel | Static files for the SPA, 60+ edge functions at `/api/*`, `middleware.ts` for bot filtering and CSP. ETag/CDN headers for bandwidth efficiency. | `vercel.json`, `api/`, `middleware.ts` |
| WebSocket relay + seed loops | Railway | Persistent WebSocket relay (AIS vessel stream), primary seed loops (market data, aviation, GPSJAM, UCDP, risk scores, positive events), RSS proxy, OREF polling. | `scripts/ais-relay.cjs`, `scripts/seed-*.mjs` |
| Cross-instance cache | Upstash Redis | Shared cache across Vercel Edge instances, stampede protection, seed-meta freshness timestamps, rate limiting. | `server/_shared/redis.ts` |
| Backend functions | Convex | Contact form submissions, waitlist registrations, billing entitlements. | `convex/` |
| Documentation | Mintlify | Public documentation site, proxied through Vercel at `/docs`. | `docs/` |
| Desktop app | Tauri 2.x | macOS (ARM64, x64), Windows (x64), Linux (x64, ARM64). Bundles a Node.js sidecar for local API handling. | `src-tauri/` |
| Container image | GHCR | Multi-arch Docker image (linux/amd64, linux/arm64). nginx serves the built SPA and proxies `/api/*` to a local Node.js process. | `Dockerfile`, `docker/` |

---

## 3. Data flow: from upstream API to rendered panel

Understanding this flow is essential for diagnosing latency and staleness issues.

**Step 1 — Seed loop writes to Redis (Railway)**

A seed script on Railway (e.g., `scripts/seed-market.mjs`) fetches data from an upstream API (e.g., Finnhub). It writes the result to Upstash Redis and writes a `seed-meta:<key>` record with `{ fetchedAt, recordCount }`. This runs on a schedule (typically every 30–300 seconds depending on the feed).

**Step 2 — Browser requests `/api/bootstrap`**

On page load, the SPA calls `/api/bootstrap` which reads all seed keys from Redis in a single batched operation. Two tiers run concurrently: a fast tier (3s timeout) returns high-priority data, a slow tier (5s timeout) returns the rest. This eliminates the waterfall of 60+ individual API calls on first render.

**Step 3 — Vercel Edge Function serves the request**

The Edge Function checks: (1) in-memory instance cache, then (2) Redis. If Redis has a fresh value, it returns immediately and sets an `ETag` header. If the browser sends `If-None-Match` and the content hasn't changed, it returns `304 Not Modified` — no payload transferred.

**Step 4 — Panel renders**

The panel's `refresh()` method receives the data, calls `setContent(html)` (debounced 150ms to absorb burst updates), and updates the DOM. The panel subscribes to `AppContext` for shared state (e.g., selected country filter) and re-renders when relevant state changes.

**Step 5 — Smart poll loop re-fetches**

`startSmartPollLoop()` re-calls the appropriate endpoints on panel-specific intervals. It applies: exponential backoff (up to 4× normal interval on consecutive errors), viewport-conditional refresh (skips off-screen panels), and tab-pause (suspends all polling when the tab is hidden). On tab re-focus, a staggered flush re-syncs panels with 150ms delays between them to avoid request storms.

**Step 6 — Health endpoint monitors freshness**

`GET /api/health` reads every `seed-meta:<key>` and compares `fetchedAt` against `maxStaleMin`. If a seed loop on Railway has stopped, the health endpoint returns `STALE` for affected keys and the dashboard header indicator turns red.

---

## 4. Component responsibilities

### Vercel

- Hosts the static SPA bundle (built by Vite).
- Runs 60+ Edge Functions at `/api/*`. Edge Functions are deliberately self-contained (no `node:` imports, no cross-directory imports) so they can run in Vercel's V8 isolate environment.
- `middleware.ts` runs on every request: blocks known crawlers, allows social preview bots on story endpoints, enforces CSP headers.
- Computes `ETag` (FNV-1a hash) on response bodies. Returns `304 Not Modified` when content is unchanged, eliminating bandwidth cost for polling clients.
- Sets `CDN-Cache-Control` for Cloudflare edge caching with longer TTLs than browser `Cache-Control`.

### Railway

- Runs the AIS relay WebSocket server (`scripts/ais-relay.cjs`). Maintains a persistent connection to AISStream.io and fans vessel positions out to connected browser clients. Vercel Edge Functions cannot do this — they have no persistent connections.
- Runs primary seed loops that write data to Redis ahead of time (market data, aviation, GPSJAM, UCDP, risk scores, positive events). Seeding ahead prevents cache stampedes: when 100 users load the page simultaneously, they all read from Redis rather than all hitting upstream APIs at once.
- The relay authenticates connections using `RELAY_SHARED_SECRET`, checked against the header specified by `RELAY_AUTH_HEADER`.

### Upstash Redis

- Provides a cross-instance cache that survives Vercel's stateless Edge Function model (each invocation is a fresh process with no shared memory).
- `cachedFetchJson` coalesces concurrent cache misses: if 10 Edge Function instances simultaneously miss the cache for the same key, only one upstream fetch fires. The others wait and receive the result.
- Stores `seed-meta:<key>` freshness records that the health endpoint reads.
- Enforces per-IP rate limits via a sliding window algorithm.

### Tauri (desktop)

- Manages the app lifecycle (windows, system tray, auto-update).
- Stores API keys and secrets in the platform keyring (macOS Keychain, Windows Credential Manager, Linux Secret Service). Secrets are never written to disk in plaintext.
- Spawns the Node.js sidecar (`src-tauri/sidecar/local-api-server.mjs`), probes its port, and injects secrets from the keyring as environment variables.
- Issues 5-minute TTL bearer tokens to the renderer via IPC. The renderer's fetch patch (`installRuntimeFetchPatch`) sends these tokens with every sidecar request.
- Falls back to the cloud API if the sidecar is unreachable.

### Convex

- Handles contact form submissions and waitlist registrations outside the Vercel/Railway stack.
- Stores billing entitlements synced from Dodo Payments webhooks.
- The Vercel gateway authenticates requests to Convex using `CONVEX_SERVER_SHARED_SECRET`.

---

## 5. Security boundaries

### Browser to Vercel Edge

- Trusted browser origins (production domains, Vercel preview deployments, `localhost`) are exempt from API key requirements.
- All other origins must present a key via the `RELAY_AUTH_HEADER` header or `Authorization: Bearer`.
- Rate limiting enforced per IP via Upstash sliding window. Per-endpoint overrides for high-traffic paths.
- `middleware.ts` blocks automated traffic (scrapers, bots) on API and asset paths. Social preview bots (Twitter, Facebook, LinkedIn, Telegram, Discord) are allowed through on story/OG endpoints.

### Desktop to sidecar to cloud

- The sidecar runs on a dynamic local port. The renderer only discovers this port via Tauri IPC — it is not exposed externally.
- All renderer-to-sidecar requests carry a bearer token with a 5-minute TTL issued by the Tauri Rust core.
- If the sidecar is unreachable, the renderer falls back to the cloud API. Cloud fallback requires a key from `WORLDMONITOR_VALID_KEYS`.
- Secrets are stored in the platform keyring and injected into the sidecar process environment only when needed. The keyring injection uses an allowlist of permitted environment variable names.

### Content Security Policy (three locations)

CSP must be kept in sync across three sources, which override each other in priority order:

| Location | Applies when | Priority |
|---|---|---|
| `src-tauri/tauri.conf.json` | Desktop app | Highest — Tauri enforces its own CSP for desktop windows |
| `vercel.json` HTTP header | Production web | Medium — overrides the meta tag |
| `index.html` `<meta>` tag | Development, Tauri fallback | Lowest |

Updating CSP in one location without updating the others creates a split where the desktop and web apps have different policies. This is a known maintenance risk.

---

## 6. Performance decisions

### Smart poll loop

`startSmartPollLoop()` implements four optimizations:

1. **Exponential backoff**: On consecutive fetch errors, the interval grows up to 4× the normal rate. Prevents hammering a temporarily unavailable upstream.
2. **Viewport-conditional refresh**: Panels that are not near the viewport skip their refresh cycle. This reduces requests by 30–60% on smaller screens where most panels are scrolled out of view.
3. **Tab-pause**: All polling suspends when `document.visibilityState === 'hidden'`. A background tab generates zero requests.
4. **Staggered flush on focus**: When the tab regains focus, panels re-sync in sequence with 150ms delays between them. Without staggering, all panels fire simultaneously, creating a thundering herd of concurrent requests.

### Three-tier cache hierarchy

```
Bootstrap seed (Railway writes to Redis on schedule)
    ↓ on miss
In-memory cache (per Vercel instance, short TTL)
    ↓ on miss
Redis (Upstash, cross-instance, concurrent misses coalesced)
    ↓ on miss
Upstream API fetch (result written back to Redis + seed-meta)
```

The in-memory tier exists because Redis has ~50ms round-trip latency from Vercel Edge. For data refreshed every 30 seconds, paying 50ms per request on every Edge Function invocation is wasteful. The in-memory cache absorbs repeated calls within a single instance's lifetime.

### ETag and conditional requests

Every response from `server/gateway.ts` includes an `ETag` header (FNV-1a hash of the body). Clients send `If-None-Match` on subsequent requests. When content is unchanged, the server returns `304 Not Modified` with no body. For a polling client checking 30 endpoints every 60 seconds, this eliminates the majority of payload transfer.

### Viewport-conditional refresh

Panels that are not visible do not fetch data. This means a user focused on the map and a handful of visible panels generates load proportional to what they're actually looking at, not the full 86-panel suite.
