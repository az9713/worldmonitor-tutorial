# API endpoints

Complete reference for all HTTP endpoints exposed by World Monitor. All endpoints are served from the Vercel deployment unless otherwise noted.

For the type-safe RPC layer used by most domain data, see [Sebuf RPC pattern](#sebuf-rpc-domains) below and [concepts/sebuf-rpc.md](../concepts/sebuf-rpc.md).

---

## Authentication

Browser requests from trusted origins (production domains, Vercel preview deployments, `localhost`) are exempt from API key authentication. All other origins (scripts, desktop app cloud fallback, external integrations) must include a valid key via the header configured in `RELAY_AUTH_HEADER` (default: `x-relay-key`) or as `Authorization: Bearer <key>`.

Premium RPC paths always require a valid authenticated session regardless of origin.

---

## Bootstrap and health

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/health` | GET | No | None | Health check. Returns per-key freshness status for all seeded data keys. Reads `seed-meta:<key>` from Redis and compares `fetchedAt` against `maxStaleMin`. Returns per-key status: `OK`, `STALE`, `WARN`, or `EMPTY`. Used by monitoring and the header indicator. |
| `GET /api/bootstrap` | GET | No | Redis + in-memory | Batch data hydration endpoint. Returns all seed data needed for initial render in two tiers: fast (3s timeout) and slow (5s timeout). Minimizes waterfall requests on first load. |

---

## Geospatial

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/geo` | GET | No | Redis | Reverse geocode or country lookup. Accepts `lat`/`lng` query parameters. Returns country code, name, and region. |
| `GET /api/reverse-geocode` | GET | No | Redis | Coordinate-to-place-name lookup. More detailed than `/api/geo`; returns city, region, and country. |
| `GET /api/satellites` | GET | No | Redis | Satellite orbital data. Returns current TLE-derived positions for tracked satellites. |
| `GET /api/gpsjam` | GET | No | Redis | GPS interference data. Returns active GPS jamming and spoofing zones from GPSJAM.org. |

---

## Aviation

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/opensky` | GET | No | Redis | OpenSky Network aircraft position proxy. Returns current transponder data for tracked aircraft. Rate-limited per IP; authenticated OpenSky credentials (`OPENSKY_CLIENT_ID`/`OPENSKY_CLIENT_SECRET`) raise limits. |
| `GET /api/military-flights` | GET | No | Redis | Military aircraft tracking. Returns filtered flight data for known military, government, and special-mission aircraft. |
| `GET /api/oref-alerts` | GET | No | None (live) | OREF (Israel Home Front Command) rocket and missile alert feed. Returns active alerts in near-real-time. No caching applied; always fetches live. |

---

## Maritime

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/ais-snapshot` | GET | No | Redis | AIS vessel position snapshot. Returns the latest vessel positions aggregated by the Railway AIS relay from the AISStream WebSocket feed. |

---

## Conflict and intelligence

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/sanctions-entity-search` | GET | No | Redis | OFAC sanctions entity search. Accepts a `query` parameter and returns matching SDN list entities. |
| `GET /api/polymarket` | GET | No | Redis | Prediction market data from Polymarket. Returns current markets, prices, and volume for geopolitical and conflict-related events. |

---

## Cyber and infrastructure

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/rss-proxy` | GET | No | Redis | RSS feed proxy for CORS bypass. Accepts a `url` parameter, fetches the feed server-side, and returns parsed items. Supports a curated allowlist of trusted domains. |

---

## Finance

No standalone finance endpoints outside of Sebuf RPC. See the `finance` domain under [Sebuf RPC domains](#sebuf-rpc-domains).

---

## Intelligence and AI

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `POST /api/chat-analyst` | POST | Yes (premium) | None | AI analyst chat interface. Accepts a JSON body with `messages` array. Routes to Groq (primary) or OpenRouter (fallback) based on `FORECAST_LLM_PROVIDER_ORDER`. Streams responses. TypeScript implementation. |

---

## MCP

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/mcp` | GET | Yes | None | Model Context Protocol server endpoint. Exposes World Monitor data feeds as MCP-compatible resources and tools for LLM agents. TypeScript implementation. |
| `GET /api/mcp-proxy` | GET | Yes | None | MCP proxy endpoint. Routes MCP requests to the appropriate backend handler. |

---

## Infrastructure and downloads

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/download` | GET | No | None | Desktop app download redirect. Detects platform from `User-Agent` and redirects to the appropriate GHCR release asset (macOS, Windows, Linux). |

---

## Notifications and auth

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `GET /api/notification-channels` | GET | Yes | None | Returns configured notification channels (Telegram, email, Slack) for the authenticated user. |
| `POST /api/notify` | POST | Yes | None | Sends a notification through configured channels. Accepts JSON body with `type`, `title`, and `body` fields. Encrypts Slack webhook URLs using `NOTIFICATION_ENCRYPTION_KEY`. |

---

## Billing and commerce

| Endpoint | Method | Auth required? | Cache tier | Description |
|---|---|---|---|---|
| `POST /api/create-checkout` | POST | Yes | None | Creates a Dodo Payments checkout session. Returns a redirect URL to the hosted checkout page. Requires authenticated session. Signs checkout metadata with `DODO_IDENTITY_SIGNING_SECRET`. |
| `GET /api/product-catalog` | GET | No | In-memory | Returns available subscription plans and one-time products. Reads from the Dodo Payments product catalog filtered by `VITE_DODO_ENVIRONMENT`. |

---

## Sebuf RPC domains

Domain-specific data endpoints follow the pattern:

```
/api/{domain}/v1/{rpc}
```

All Sebuf RPC endpoints:
- Accept Protocol Buffer-encoded request bodies (or JSON with `Content-Type: application/json`)
- Return Protocol Buffer-encoded responses (or JSON)
- Support `ETag`/`If-None-Match` conditional requests for bandwidth efficiency
- Support `CDN-Cache-Control` for Cloudflare edge caching
- Are type-checked via generated stubs in `src/generated/`

For the full rationale behind Sebuf, see [ADR 002: Sebuf RPC](../architecture/adr/002-sebuf-rpc.md).

The following domains are available:

| Domain | Path prefix | Description |
|---|---|---|
| Aviation | `/api/aviation/v1/` | Flight delays, NOTAM data, international aviation status |
| Climate | `/api/climate/v1/` | Climate anomalies, natural disaster events, ReliefWeb humanitarian data |
| Conflict | `/api/conflict/v1/` | ACLED events, UCDP data, conflict zone overlays |
| Cyber | `/api/cyber/v1/` | Internet outage data (Cloudflare Radar), BGP routing anomalies |
| Energy | `/api/energy/v1/` | EIA energy data, pipeline status, energy price indicators |
| Finance | `/api/finance/v1/` | Stock quotes (Finnhub), FRED macroeconomic data, market indices |
| Geo | `/api/geo/v1/` | Geographic intelligence, country risk overlays, border events |
| Health | `/api/health/v1/` | Disease outbreak data, WHO alerts, health system stress indicators |
| Intelligence | `/api/intelligence/v1/` | Aggregated signals, risk scores, Country Instability Index |
| Market | `/api/market/v1/` | Commodity prices, crypto, stablecoins, ETF flows, sector performance |
| Maritime | `/api/maritime/v1/` | Vessel tracking, port status, maritime corridor risk |
| Military | `/api/military/v1/` | Military flight tracking, order of battle data, theater posture |
| News | `/api/news/v1/` | GDELT news events, RSS aggregation, breaking news detection |
| Sanctions | `/api/sanctions/v1/` | OFAC SDN list queries, sanctions entity lookups |
| Supply chain | `/api/supply-chain/v1/` | Corridor risk (CorridorRisk.io), freight indices, port congestion |
| Tech | `/api/tech/v1/` | Technology sector intelligence, semiconductor supply chain data |
| World news | `/api/worldnews/v1/` | Curated global news feeds, multi-source aggregation |

> **Note:** Generated TypeScript client stubs for all RPC methods live in `src/generated/client/`. Server-side handler stubs live in `src/generated/server/`. Never edit these files directly — run `make generate` to regenerate them from the proto definitions in `proto/`.

> **Tip:** To explore available RPC methods for a domain, inspect the `.proto` files in `proto/worldmonitor/{domain}/`. OpenAPI v3 specs are also generated into `docs/api/` by `make generate`.
