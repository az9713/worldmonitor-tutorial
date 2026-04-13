# What is World Monitor

World Monitor is a real-time global intelligence dashboard — a single-page application that unifies AI-powered news aggregation, geopolitical monitoring, financial market data, maritime tracking, aviation feeds, conflict reporting, and infrastructure surveillance into one continuously-updated operational picture.

## The problem it solves

Analysts and researchers who need situational awareness today must hold open a browser with dozens of tabs: a news aggregator, TradingView for markets, a flight tracker, a vessel tracker, a conflict events map, a weather radar, a cyber threat feed, and more. Each tool speaks its own language, updates on its own schedule, and never tells you when two signals converge. A spike in oil futures, a naval exercise, and a series of GPS jamming incidents might all be related — but no single tool surfaces that connection.

World Monitor was built to collapse those tabs into one interface. Instead of requiring the user to correlate manually, the platform continuously ingests all streams, runs cross-domain signal detection (military + economic + disaster + escalation), and surfaces convergences as alerts. The goal is not just aggregation but synthesis.

## Mental model: an intelligence workstation, not a news aggregator

Think of World Monitor less like Google News and more like the software a geopolitical analyst would build if they had full-stack engineering capacity. Each **panel** is a live instrument — a market quote panel behaves like a Bloomberg terminal widget; a conflict-events panel behaves like an ACLED map; an intelligence brief panel behaves like a daily briefing. The **map** is the shared canvas: all data layers — ships, aircraft, wildfires, conflict events, internet outages, GPS jamming — are rendered simultaneously at whatever zoom level is useful.

Users configure their workspace by choosing which panels to show, which map layers to enable, and which variant (audience profile) to apply. Settings persist in the URL, so a specific configuration can be bookmarked and shared. The dashboard is not a feed to scroll; it is a workspace to configure once and monitor continuously.

## Architecture overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Browser / Desktop                            │
│  ┌───────────┐  ┌───────────┐  ┌─────────────┐  ┌───────────────┐  │
│  │ DeckGLMap │  │ GlobeMap  │  │ 86+ Panels  │  │  Web Workers  │  │
│  │ (deck.gl) │  │(globe.gl) │  │             │  │ (ML, analysis)│  │
│  └─────┬─────┘  └─────┬─────┘  └──────┬──────┘  └───────────────┘  │
│        └──────────────┴───────────────┘                             │
│                          │  fetch /api/*                            │
└──────────────────────────┼──────────────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
   ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
   │   Vercel    │  │   Railway   │  │    Tauri    │
   │ Edge Funcs  │  │ AIS Relay + │  │   Sidecar   │
   │ (60+)       │  │ Seed Loops  │  │  (Node.js)  │
   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
          └────────────────┼────────────────┘
                           │
                    ┌──────▼──────┐
                    │   Upstash   │
                    │    Redis    │
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
     ┌─────▼─────┐   ┌─────▼─────┐   ┌────▼────┐
     │  Finnhub  │   │   GDELT   │   │  ACLED  │
     │  OpenSky  │   │   FRED    │   │  UCDP   │
     │ CoinGecko │   │  Yahoo    │   │  FIRMS  │
     │    ...    │   │    ...    │   │   ...   │
     └───────────┘   └───────────┘   └─────────┘
                  65+ upstream data sources
```

On the web, the browser talks exclusively to Vercel Edge Functions. On the desktop (Tauri 2), the same fetch calls are intercepted and routed to a local Node.js sidecar that runs the identical Edge Function handlers offline; if the sidecar is unavailable, requests fall back to the cloud API automatically.

## The 5 variants

One codebase produces five distinct deployments, each pre-configured for a different primary audience.

| Variant | URL | Primary audience | Default focus |
|---------|-----|-----------------|---------------|
| `full` | worldmonitor.app | General analysts, OSINT researchers | Geopolitics, military, conflicts, infrastructure |
| `tech` | tech.worldmonitor.app | Technology professionals | Startups, AI/ML, cloud outages, cybersecurity |
| `finance` | finance.worldmonitor.app | Traders, economists | Markets, central banks, commodities, macro |
| `commodity` | commodity.worldmonitor.app | Commodity traders, supply-chain analysts | Energy, agriculture, metals, shipping routes |
| `happy` | happy.worldmonitor.app | General public | Positive news, science breakthroughs, cultural events |

Variant is detected by hostname. On the desktop app, the user selects the variant in Settings. Changing the variant resets all panels and map layers to that variant's defaults.

## End-to-end data flow

A single piece of data — say, a new conflict event from ACLED — travels through several stages before it appears in a panel.

1. **Upstream source**: ACLED publishes a new event via its REST API.
2. **Railway seed loop**: The `ais-relay.cjs` process running on Railway calls the ACLED API on a scheduled interval, normalises the response, and writes it to Redis via `atomicPublish()` — which acquires a lock, validates the payload, writes the cache key, writes `seed-meta:acled` with a `fetchedAt` timestamp, and releases the lock.
3. **Redis cache**: The normalised payload lives in Upstash Redis with a TTL matching the `slow` cache tier (1800 s). Concurrent requests for the same key are coalesced — only one upstream fetch occurs regardless of how many edge function instances are handling requests simultaneously.
4. **`/api/bootstrap`**: On page load, the SPA sends two concurrent requests to `/api/bootstrap` (one fast, one slow tier) with separate abort controller timeouts of 3 s and 5 s. The bootstrap edge function reads all required keys from Redis in a single batch call and returns them as a single JSON payload.
5. **SPA hydration**: `getHydratedData('acled')` in `src/services/bootstrap.ts` returns the cached payload to whichever panel requests it. The conflicts panel consumes the data, renders markers on the map, and populates its event list.
6. **Smart poll loop**: `startSmartPollLoop()` periodically re-fetches stale keys using exponential backoff, skipping panels that are off-screen and pausing entirely when the browser tab is hidden.
