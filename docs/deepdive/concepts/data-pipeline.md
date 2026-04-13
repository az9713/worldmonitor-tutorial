# Data pipeline

The data pipeline is the end-to-end system that transforms raw upstream API responses into the hydrated, cached, panel-ready data that World Monitor displays in real time.

## End-to-end flow

```
Upstream APIs (USGS, ACLED, Finnhub, CoinGecko, OpenSky, etc.)
    ↓
Seed scripts (scripts/seed-*.mjs)
or AIS Relay seed loops (Railway — primary)
    ↓
Redis (Upstash)
  keys:  "worldmonitor:<dataset>"          (cached response)
  meta:  "seed-meta:<dataset>"             (fetchedAt, recordCount)
    ↓
/api/bootstrap  — batch read, two concurrent tiers (fast 3s + slow 5s)
    ↓
SPA AppContext  — hydrated data, consumed by panels on first render
    ↓
Smart poll loop — exponential backoff, viewport-conditional, tab-aware
    ↓
Panel.setContent(html) — debounced 150ms, updates the visible tile
```

## Seed scripts and `atomicPublish()`

Seed scripts live in `scripts/seed-*.mjs`. Each script is responsible for one data domain — earthquakes, conflict events, market prices, aviation delays, and so on. Their job is to fetch from an upstream API, transform the response into the structure World Monitor expects, and write the result to Redis.

Writes go through `atomicPublish()`, which enforces correctness under concurrent execution:

1. **Acquire lock.** Issue a Redis `SET NX` (set if not exists) on a lock key. If another instance is already seeding the same key, this call fails and the script exits cleanly without writing partial data.
2. **Validate.** Check that the fetched data meets minimum record-count and schema requirements. A fetch that returns an empty array or a malformed response is rejected here — no stale data is overwritten with garbage.
3. **Write cache key.** Write the transformed data to `worldmonitor:<dataset>`.
4. **Write seed-meta.** Write `{ fetchedAt: <ISO timestamp>, recordCount: <n> }` to `seed-meta:<dataset>`. This metadata is what the health endpoint reads.
5. **Release lock.** Delete the lock key.

### Where seeds run

The **AIS Relay** (a Railway service) is the primary seeder. It runs continuous seed loops covering market data, aviation delays, positive events, GPSJAM interference data, risk scores, and UCDP conflict events. Because it runs continuously, its data is always fresh.

The standalone `seed-*.mjs` scripts on Railway cron are secondary — they serve as fallback and cover datasets that do not need sub-minute freshness.

## Bootstrap hydration

When the SPA first loads, it issues a single request to `/api/bootstrap` before any panel renders. Bootstrap reads all known Redis cache keys in one batch rather than issuing N individual requests.

To prevent slow upstream data from blocking fast data, bootstrap fetches in two concurrent tiers:

| Tier | Timeout | Contents |
|------|---------|----------|
| Fast | 3 s | High-frequency, user-visible data: market prices, live news, earthquake feed, flight positions |
| Slow | 5 s | Lower-frequency or larger payloads: conflict events, risk scores, country instability index, GDELT intelligence |

Both tiers run concurrently. The SPA receives the fast-tier response and begins rendering immediately. The slow-tier response arrives within 2 additional seconds and hydrates the remaining panels. This approach maximizes perceived load time without dropping completeness.

## Cache tiers

Every `/api/*` endpoint declares a cache tier that controls both the Redis TTL and the HTTP `Cache-Control` header:

| Tier | s-maxage (s) | Typical use cases |
|------|-------------|-------------------|
| `fast` | 300 | Market prices, flight positions, breaking news |
| `medium` | 600 | Earthquake feed, social sentiment, crypto prices |
| `slow` | 1 800 | Conflict events, aviation delays, port status |
| `static` | 7 200 | Country metadata, cable maps, military base locations |
| `daily` | 86 400 | Geopolitical risk baselines, CII scores, sanctions lists |
| `no-store` | 0 | User-specific responses, search queries |

Choosing the wrong tier has a user-visible cost: a `daily` tier on a market price feed means traders see yesterday's prices.

## Smart poll loop

After bootstrap, panels stay current through `startSmartPollLoop()`. It is not a naive `setInterval`. It applies four behavioral rules:

**1. Exponential backoff.** If a fetch returns an error or a `304 Not Modified`, the next interval is multiplied by 2 (up to a maximum of 4× the base interval). A recovering upstream does not get hammered by 40 panels retrying simultaneously.

**2. Viewport-conditional fetching.** A panel only fetches when it is at or near the visible viewport. A panel scrolled entirely off-screen skips its tick. This prevents the dashboard from wasting bandwidth on data the user cannot see.

**3. Tab pause.** When the browser tab is hidden (`document.visibilityState === 'hidden'`), all poll loops suspend. No fetches fire while the user is in another tab.

**4. Staggered flush on tab restore.** When the tab becomes visible again, all panels that missed ticks while hidden schedule their next fetch with 150 ms staggered delays between each panel. This prevents a simultaneous burst of N requests hitting the API layer at the moment the user returns.

## Health monitoring

`api/health.js` provides a per-key health report used by the operations dashboard and alerting. For each tracked dataset key it:

1. Reads `seed-meta:<key>` from Redis.
2. Computes `age = now - fetchedAt`.
3. Compares age against the key's configured `maxStaleMin` threshold.
4. Returns one of four statuses:

| Status | Meaning |
|--------|---------|
| `OK` | Data is fresh — age is under `maxStaleMin` |
| `WARN` | Data is aging — between `maxStaleMin` and `2× maxStaleMin` |
| `STALE` | Data has exceeded `2× maxStaleMin` |
| `EMPTY` | No `seed-meta` key exists — seed has never run for this key |

A health response of all `OK` means every seeded dataset is current. Any `STALE` or `EMPTY` entry warrants investigation before users report missing data.

## 4-layer cache hierarchy

Requests move through four cache layers, each faster than the last:

```
Layer 1 — Railway seed loops / cron
  Writes to Redis on a continuous or scheduled basis.
  This is the only layer that calls upstream APIs.
      ↓
Layer 2 — Per-instance in-memory cache
  Edge function instances cache responses in process memory.
  Eliminates Redis round-trips for hot keys within the same instance.
      ↓
Layer 3 — Redis (Upstash, cross-instance)
  Shared cache across all edge function instances.
  The canonical truth for all cached data.
      ↓
Layer 4 — Upstream API fetch (last resort)
  If Redis returns a miss (key expired or never written), the edge
  function calls the upstream API directly, then writes the result
  back to Redis before returning.
```

Layers 2 and 3 are read-only from the edge functions' perspective. Only seed scripts write to Redis (layer 3). Edge functions never write to upstream (layer 4) — they only read.

## ETag and 304 flow

Every `/api/*` response includes an `ETag` header computed as an FNV-1a hash of the response body. The SPA stores the ETag alongside the cached response.

On the next poll:

1. The panel sends `If-None-Match: <etag>` with its request.
2. The edge function computes the ETag of the current Redis value.
3. If the ETags match, it returns `304 Not Modified` with no body.
4. The panel skips re-rendering — no DOM write, no JSON parse.

For datasets that update infrequently (conflict events, CII scores), this eliminates the majority of downstream processing across all active panels.

## Cache key safety rule

> **Warning:** Every cache key **must** include all request-varying parameters. A key that omits a parameter shared across different logical requests will cause one user's data to be served to another.

Example of a correct key:

```
worldmonitor:stocks:AAPL:1d
worldmonitor:stocks:TSLA:1d
```

Example of a dangerous key:

```
worldmonitor:stocks:1d   ← omits the ticker; first user to request any ticker
                           populates this key; all subsequent users get that ticker's data
```

This is the most common source of data-leakage bugs in the pipeline. Review any new endpoint's cache key construction before deploying.

## Common failure modes

| Symptom | Likely cause | Resolution |
|---------|-------------|------------|
| Health check shows `EMPTY` for all keys | Seeders have never run, or Redis was flushed | Run `./scripts/run-seeders.sh` to populate all keys manually |
| Health check shows `STALE` for specific keys | The AIS relay seed loop for that dataset has stopped | Check Railway service logs for the relay; restart the service if the loop exited |
| Panels show data that is hours old | Seed loop running but writing to wrong Redis instance | Verify `REDIS_URL` env var on the Railway service matches the Upstash instance the SPA reads from |
| High API latency (>500 ms p95) | Redis miss — upstream API called on every request | Check Upstash metrics for key hit rate; verify seed loop is writing on schedule |
| Panel shows different data on reload | Cache key missing a request-varying parameter | Audit the cache key construction in the relevant `/api/*` handler |
| 304s never returned | ETag computation differs between write and read path | Check that the FNV-1a hash is computed on the same serialized form on both sides |
