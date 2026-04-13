# Environment variables

Complete reference for every environment variable accepted by World Monitor. Variables are organized by category matching `.env.example`.

For quick-start minimum required variables, see [Getting started](../getting-started.md). For self-hosted Docker setup, see [Self-hosting](../../SELF_HOSTING.md).

---

## AI

These variables control which LLM providers are used for intelligence assessments, forecast generation, and the chat analyst.

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `GROQ_API_KEY` | Recommended | — | Primary LLM provider. 14,400 free requests/day. Used for AI summaries, forecasts, and `/api/chat-analyst`. | [console.groq.com](https://console.groq.com) |
| `OPENROUTER_API_KEY` | Recommended | — | Fallback LLM provider. 50 free requests/day. Activated when Groq is unavailable or rate-limited. | [openrouter.ai](https://openrouter.ai) |
| `FORECAST_LLM_PROVIDER_ORDER` | No | `groq,openrouter` | Comma-separated provider order for the main forecast pipeline. Override to force a specific provider first. | Set manually |
| `FORECAST_LLM_MODEL_OPENROUTER` | No | Provider default | Model name to use when OpenRouter is the active provider for main forecasts. | [openrouter.ai/models](https://openrouter.ai/models) |
| `FORECAST_LLM_COMBINED_PROVIDER_ORDER` | No | `groq,openrouter` | Provider order override for the combined-signal forecast stage. | Set manually |
| `FORECAST_LLM_COMBINED_MODEL_OPENROUTER` | No | Provider default | OpenRouter model override for the combined-signal stage. | [openrouter.ai/models](https://openrouter.ai/models) |
| `FORECAST_LLM_CRITICAL_PROVIDER_ORDER` | No | `groq,openrouter` | Provider order override for the critical-signal extraction stage. | Set manually |
| `FORECAST_LLM_CRITICAL_MODEL_OPENROUTER` | No | Provider default | OpenRouter model override for critical-signal extraction. | [openrouter.ai/models](https://openrouter.ai/models) |
| `FORECAST_LLM_MARKET_IMPLICATIONS_PROVIDER_ORDER` | No | `groq,openrouter` | Provider order override for the market-implications stage. | Set manually |
| `FORECAST_LLM_MARKET_IMPLICATIONS_MODEL_OPENROUTER` | No | Provider default | OpenRouter model override for market-implications stage. | [openrouter.ai/models](https://openrouter.ai/models) |

> **Note:** At least one of `GROQ_API_KEY` or `OPENROUTER_API_KEY` must be set for AI features to work. Without both, the system has no fallback if one provider goes down.

---

## Cache (Redis)

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `UPSTASH_REDIS_REST_URL` | Yes (production) | — | Upstash Redis REST endpoint. Used to cache risk scores, deduplicate AI calls, store seed-meta freshness timestamps, and enforce rate limits across Vercel Edge instances. | [console.upstash.com](https://console.upstash.com) |
| `UPSTASH_REDIS_REST_TOKEN` | Yes (production) | — | Authentication token for the Upstash Redis REST API. Must match the token shown in the Upstash console for the same database. | [console.upstash.com](https://console.upstash.com) |

> **Note:** In Docker self-hosting, these point to the local `worldmonitor-redis-rest` container at `http://localhost:8079` with token `wm-local-token`. See [Self-hosting](../../SELF_HOSTING.md).

---

## Markets

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `FINNHUB_API_KEY` | No | — | Provides real-time stock quotes, company profiles, and market news via the Finnhub REST API. Free tier supports basic equity data. | [finnhub.io](https://finnhub.io) |

---

## Energy

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `EIA_API_KEY` | No | — | Fetches U.S. energy production, consumption, and pricing data from the Energy Information Administration open data API. Free with registration. | [eia.gov/opendata](https://www.eia.gov/opendata/) |

---

## Economics

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `FRED_API_KEY` | No | — | Queries the Federal Reserve Economic Data API for macroeconomic series (GDP, CPI, unemployment, yield curve, etc.). Free with registration. | [fred.stlouisfed.org](https://fred.stlouisfed.org/docs/api/api_key.html) |

---

## Air quality

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `OPENAQ_API_KEY` | No | — | Fetches air quality measurements from the OpenAQ v3 API (PM2.5, PM10, NO₂, O₃, CO). Free with account. | [docs.openaq.org](https://docs.openaq.org) |
| `WAQI_API_KEY` | No | — | Optional supplement to OpenAQ. Provides the World Air Quality Index data for additional city coverage. | [aqicn.org/data-platform/token](https://aqicn.org/data-platform/token/) |

---

## Aviation

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `AVIATIONSTACK_API` | No | — | Live global flight tracking data. Provides flight status, departure/arrival info, and airline schedules. Free tier available. | [aviationstack.com](https://aviationstack.com) |
| `ICAO_API_KEY` | No | — | NOTAM (Notice to Airmen) data and airport closure information. Optional; adds MENA coverage. | [applications.icao.int](https://applications.icao.int) |
| `TRAVELPAYOUTS_API_TOKEN` | No | — | Flight price search integration. Optional; demo token available for development. | [travelpayouts.com](https://www.travelpayouts.com) |
| `WINGBITS_API_KEY` | No | — | Aircraft enrichment data (operator, registration, aircraft type). Supplements ADS-B position data. | [wingbits.com](https://wingbits.com) |

---

## Conflict

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `ACLED_EMAIL` | Recommended | — | Email address for ACLED API authentication. Used with `ACLED_PASSWORD` for auto-refresh of conflict event data (tokens expire every 24 hours). | [acleddata.com](https://acleddata.com) |
| `ACLED_PASSWORD` | Recommended | — | Password for ACLED API. Required alongside `ACLED_EMAIL` to enable automatic token refresh. | [acleddata.com](https://acleddata.com) |
| `ACLED_ACCESS_TOKEN` | No | — | Legacy static ACLED API token. Used as fallback when email/password credentials are not set. Does not auto-refresh; expires after 24 hours. | [acleddata.com](https://acleddata.com) |
| `UCDP_ACCESS_TOKEN` | Yes (conflict data) | — | Uppsala Conflict Data Program API token. Required since 2025 for UCDP event data. | [ucdp.uu.se](https://ucdp.uu.se) |

> **Warning:** ACLED tokens expire every 24 hours. If only `ACLED_ACCESS_TOKEN` is set (without `ACLED_EMAIL`+`ACLED_PASSWORD`), conflict data will go stale daily. Set both credentials for production deployments.

---

## Internet outages

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `CLOUDFLARE_API_TOKEN` | No (paid) | — | Enables Cloudflare Radar internet outage detection. Requires a paid Radar-enabled Cloudflare account. | [dash.cloudflare.com](https://dash.cloudflare.com) |
| `CLOUDFLARE_R2_ACCOUNT_ID` | No | — | Cloudflare account ID for R2 object storage. Used to persist forecast traces and cached data. | [dash.cloudflare.com](https://dash.cloudflare.com) |
| `CLOUDFLARE_R2_BUCKET` | No | — | Name of the primary R2 bucket used for cached data storage. | [dash.cloudflare.com](https://dash.cloudflare.com) |
| `CLOUDFLARE_R2_TRACE_BUCKET` | No | — | Name of the R2 bucket for storing forecast trace data. | [dash.cloudflare.com](https://dash.cloudflare.com) |
| `CLOUDFLARE_R2_ACCESS_KEY_ID` | No | — | S3-compatible access key ID for R2 bucket authentication. | [dash.cloudflare.com](https://dash.cloudflare.com) |
| `CLOUDFLARE_R2_SECRET_ACCESS_KEY` | No | — | S3-compatible secret access key for R2 bucket authentication. | [dash.cloudflare.com](https://dash.cloudflare.com) |
| `CLOUDFLARE_R2_REGION` | No | `auto` | Region for R2 bucket. Cloudflare R2 uses `auto` for automatic region selection. | Set manually |
| `CLOUDFLARE_R2_TRACE_PREFIX` | No | — | Key prefix for forecast trace objects within the trace bucket. Allows multiple environments to share one bucket. | Set manually |

---

## Satellite fires

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `NASA_FIRMS_API_KEY` | No | — | NASA Fire Information for Resource Management System API. Provides near-real-time satellite wildfire detection (MODIS and VIIRS sensors). Free with registration. | [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov) |

---

## Climate

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `RELIEFWEB_APPNAME` | Yes (climate data) | — | Application name identifier for the ReliefWeb humanitarian data API. Pre-approved access; required for climate and disaster event feeds. | [reliefweb.int/api](https://reliefweb.int/api) |

---

## Railway relay

These variables apply to the Railway-hosted AIS relay service and related live data streams.

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `AISSTREAM_API_KEY` | No | — | WebSocket API key for AISStream live vessel position feed. Must be set in **both** the main app and the `ais-relay` service. | [aisstream.io](https://aisstream.io) |
| `OPENSKY_CLIENT_ID` | No | — | OpenSky Network client ID. Provides higher rate limits than anonymous access for aircraft position data. | [opensky-network.org](https://opensky-network.org) |
| `OPENSKY_CLIENT_SECRET` | No | — | OpenSky Network client secret. Used alongside `OPENSKY_CLIENT_ID` for authenticated requests. | [opensky-network.org](https://opensky-network.org) |
| `TELEGRAM_API_ID` | No | — | Telegram MTProto API ID. Required for the Telegram channel relay. Obtain from my.telegram.org/apps. | [my.telegram.org/apps](https://my.telegram.org/apps) |
| `TELEGRAM_API_HASH` | No | — | Telegram MTProto API hash. Must match the `TELEGRAM_API_ID` application. | [my.telegram.org/apps](https://my.telegram.org/apps) |
| `TELEGRAM_SESSION` | No | — | GramJS StringSession token. Persists a Telegram login session across restarts. Generate once, then reuse. | Set manually via GramJS |
| `TELEGRAM_CHANNEL_SET` | No | `full` | Controls which Telegram channels are monitored. Values: `full`, `tech`, `finance`. | Set manually |

---

## Self-hosted LLM

These variables allow replacing Groq/OpenRouter with a local or custom OpenAI-compatible LLM endpoint.

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `LLM_API_URL` | No | — | URL for any OpenAI-compatible chat completions endpoint (e.g., `http://localhost:11434/v1/chat/completions`). Takes precedence over `OLLAMA_API_URL`. | Set manually |
| `LLM_API_KEY` | No | — | API key for the self-hosted LLM endpoint. Leave blank for endpoints that don't require authentication (e.g., local Ollama). | Set manually |
| `LLM_MODEL` | No | — | Model name to request from the self-hosted endpoint (e.g., `llama3`, `mistral`). | Set manually |
| `OLLAMA_API_URL` | No | — | Ollama-specific base URL. Used as a fallback if `LLM_API_URL` is not set. | [ollama.com](https://ollama.com) |
| `OLLAMA_MODEL` | No | — | Model name for Ollama requests. Used when `OLLAMA_API_URL` is the active endpoint. | Set manually |

---

## Relay connection

These variables control the WebSocket relay authentication between Vercel Edge Functions and the Railway relay service.

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `WS_RELAY_URL` | Yes (live feeds) | — | Server-side WebSocket relay URL (used by Vercel Edge Functions to connect to Railway). Example: `wss://relay.up.railway.app`. | Railway project dashboard |
| `VITE_WS_RELAY_URL` | No | — | Client-side WebSocket relay URL. Used as a local/dev fallback when the server-side relay is unavailable. | Set manually |
| `RELAY_SHARED_SECRET` | Yes (live feeds) | — | Shared secret that must match on **both** Vercel and Railway. Used to authenticate relay connections. Generate with `openssl rand -hex 32`. | Set manually |
| `RELAY_AUTH_HEADER` | No | `x-relay-key` | HTTP header name used to pass the relay secret. Override only if the default conflicts with your infrastructure. | Set manually |
| `ALLOW_UNAUTHENTICATED_RELAY` | No | `false` | Emergency override to bypass relay authentication. **Leave false in all production deployments.** | Set manually |
| `RELAY_METRICS_WINDOW_SECONDS` | No | `60` | Rolling time window (in seconds) for `/metrics` endpoint statistics on the relay service. | Set manually |

---

## Supply chain

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `CORRIDOR_RISK_API_KEY` | No | — | Maritime corridor risk scoring API. Provides risk assessments for key shipping lanes (Strait of Hormuz, Red Sea, etc.). | [corridorrisk.io](https://corridorrisk.io) |

---

## Site config (VITE_*)

These variables are bundled into the frontend at build time. Changing them requires a rebuild.

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `VITE_VARIANT` | No | `full` | Dashboard variant to build. Values: `full`, `tech`, `finance`, `commodity`, `happy`. Controls which panels and map layers are enabled. | Set manually |
| `VITE_WS_API_URL` | No | — | API base URL shown in the web redirect page. Production value: `https://api.worldmonitor.app`. | Set manually |
| `VITE_SENTRY_DSN` | No | — | Sentry project DSN for frontend error reporting. Leave unset to disable Sentry. | [sentry.io](https://sentry.io) |
| `VITE_MAP_INTERACTION_MODE` | No | `3d` | Default map mode on first load. Values: `flat` (DeckGL 2D) or `3d` (Globe). Users can toggle at runtime. | Set manually |
| `VITE_PMTILES_URL` | No | — | URL for a self-hosted basemap PMTiles file. Falls back to OpenFreeMap CDN if unset. | Set manually |
| `VITE_PMTILES_URL_PUBLIC` | No | — | CORS-enabled public URL for the same PMTiles file, used by the desktop app. Required if `VITE_PMTILES_URL` is on a private network. | Set manually |

---

## Desktop cloud fallback

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `WORLDMONITOR_VALID_KEYS` | No | — | Comma-separated list of valid API keys for desktop cloud fallback authentication. Generate keys with: `openssl rand -hex 24 \| sed 's/^/wm_/'` | Set manually |

---

## Auth (Clerk)

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `VITE_CLERK_PUBLISHABLE_KEY` | Yes (auth) | — | Clerk publishable key for browser-side authentication. Safe to expose in client code. | [dashboard.clerk.com](https://dashboard.clerk.com) |
| `CLERK_SECRET_KEY` | Yes (auth) | — | Clerk secret key for server-side JWT verification. Never expose to the browser. | [dashboard.clerk.com](https://dashboard.clerk.com) |
| `CLERK_JWT_ISSUER_DOMAIN` | Yes (auth) | — | Clerk JWT issuer domain. Format: `https://your-clerk-app.clerk.accounts.dev`. Used for JWT validation. | [dashboard.clerk.com](https://dashboard.clerk.com) |
| `CLERK_PUBLISHABLE_KEY` | Yes (auth) | — | Server-side duplicate of the publishable key. Required by the gateway for JWT verification on Edge Functions. | [dashboard.clerk.com](https://dashboard.clerk.com) |

---

## Billing (Dodo Payments + Convex)

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `CONVEX_URL` | Yes (billing) | — | Convex deployment URL for server-side use. Format: `https://your-deployment.convex.cloud`. | [dashboard.convex.dev](https://dashboard.convex.dev) |
| `CONVEX_SITE_URL` | Yes (billing) | — | Convex HTTP actions base URL (`.convex.site` domain). Used for webhook delivery from Dodo Payments. | [dashboard.convex.dev](https://dashboard.convex.dev) |
| `CONVEX_SERVER_SHARED_SECRET` | Yes (billing) | — | Shared secret for authenticating requests from the Vercel gateway to Convex. Generate with `openssl rand -hex 32`. | Set manually |
| `VITE_CONVEX_URL` | Yes (billing) | — | Frontend Convex URL. Used by the browser client to connect to Convex for contact form and waitlist. | [dashboard.convex.dev](https://dashboard.convex.dev) |
| `DODO_API_KEY` | Yes (billing) | — | Dodo Payments API key for creating checkout sessions and querying subscription status. | [dodopayments.com](https://dodopayments.com) |
| `DODO_WEBHOOK_SECRET` | Yes (billing) | — | Webhook signing secret for verifying Dodo Payments event notifications. Set **both** `DODO_WEBHOOK_SECRET` and `DODO_PAYMENTS_WEBHOOK_SECRET` to the same value. | Dodo Payments dashboard |
| `DODO_PAYMENTS_WEBHOOK_SECRET` | Yes (billing) | — | Duplicate of `DODO_WEBHOOK_SECRET`. Required because two handler paths each read one of these variables. | Dodo Payments dashboard |
| `DODO_IDENTITY_SIGNING_SECRET` | Yes (billing) | — | HMAC key for signing checkout metadata (customer identity). Separate from the webhook secret. | Dodo Payments dashboard |
| `DODO_BUSINESS_ID` | Yes (billing) | — | Dodo Payments business account identifier. Included in checkout session creation requests. | Dodo Payments dashboard |
| `VITE_DODO_ENVIRONMENT` | No | `test_mode` | Dodo Payments environment. Values: `test_mode`, `live_mode`. Switch to `live_mode` for production payments. | Set manually |

---

## Notifications

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `TELEGRAM_BOT_TOKEN` | No | — | @WorldMonitorBot token from BotFather. Required for sending Telegram notifications to users. | [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_WEBHOOK_SECRET` | No | — | Random 256-character secret for verifying incoming Telegram webhook requests. Generate with `openssl rand -hex 128`. | Set manually |
| `NOTIFICATION_ENCRYPTION_KEY` | No | — | 32-byte base64-encoded AES-256-GCM key for encrypting user Slack webhook URLs at rest. Generate with `openssl rand -base64 32`. | Set manually |
| `RESEND_API_KEY` | No | — | Resend email delivery API key. Required for sending email alerts and notifications. | [resend.com](https://resend.com) |
| `RESEND_FROM_EMAIL` | No | — | From address for outgoing notification emails. Must be a verified sender domain in Resend. | [resend.com](https://resend.com) |

---

## Cloud prefs

| Variable | Required? | Default | What it does | Where to get |
|---|---|---|---|---|
| `VITE_CLOUD_PREFS_ENABLED` | No | `false` | Enables server-side user preferences synchronization. Intentionally disabled until Phase 2 QA is complete. Do not enable in production. | Set manually |
| `VITE_TELEGRAM_BOT_USERNAME` | No | — | Bot username (without `@`) used to generate deep links for Telegram notification setup. | Set manually |
