# Self-host World Monitor

Run the full World Monitor stack on your own server using Docker. You get complete control over data, API keys, and update cadence — no dependency on worldmonitor.app.

## When to self-host vs use worldmonitor.app

| Reason | Self-host | worldmonitor.app |
|---|---|---|
| Full control over API keys and data retention | Yes | No — keys stay in Vercel |
| Air-gapped or private network environments | Yes | No |
| Adding custom data sources | Yes | No |
| Zero infrastructure setup | No | Yes |
| Automatic updates | No — pull and rebuild manually | Yes |
| Collaborative team access | Requires your own auth layer | Built-in |

Self-hosting is the right choice if you need to keep sensitive API credentials off third-party infrastructure, integrate proprietary data feeds, or run in a network-isolated environment.

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Docker | 24+ | Or Podman with `podman-compose` |
| Docker Compose | v2 (plugin) | `docker compose` — note no hyphen |
| Node.js | 22+ | Required for running seed scripts on the host |
| Git | Any | To clone the repository |

To verify your versions:

```bash
docker --version
docker compose version
node --version
git --version
```

## Quick start

**1. Clone the repository**

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
```

**2. Install Node.js dependencies** (needed by the seed scripts)

```bash
npm install
```

**3. Start the Docker stack**

```bash
docker compose up -d
```

Expected output:

```
[+] Running 4/4
 ✔ Container worldmonitor-redis          Started
 ✔ Container worldmonitor-redis-rest     Started
 ✔ Container worldmonitor-ais-relay      Started
 ✔ worldmonitor                          Started
```

The four containers and their roles:

| Container | Purpose | Port |
|---|---|---|
| `worldmonitor` | nginx + Node.js API (supervisord) | 3000 → 8080 |
| `worldmonitor-redis` | Data store | 6379 (internal) |
| `worldmonitor-redis-rest` | Upstash-compatible REST proxy | 8079 (internal) |
| `worldmonitor-ais-relay` | Live vessel tracking WebSocket | 3004 (internal) |

**4. Seed initial data into Redis**

```bash
./scripts/run-seeders.sh
```

This populates the cache with the first batch of data for all enabled sources. The health endpoint (see [Verification](#verification)) shows `0/55 OK` until seeders have run at least once.

**5. Open the dashboard**

```bash
open http://localhost:3000
```

The dashboard loads with all free data sources active: earthquakes, weather, natural events, UNHCR displacement data, prediction markets, stablecoins, crypto, climate anomalies, submarine cables, BIS data, and cyber threats.

## Adding API keys

API keys are injected via environment variables. Never put secrets in `docker-compose.yml` — that file is tracked by git. Instead, create a `docker-compose.override.yml` in the project root. This file is gitignored.

```yaml
# docker-compose.override.yml
services:
  worldmonitor:
    environment:
      GROQ_API_KEY: "your-groq-key"
      FINNHUB_API_KEY: "your-finnhub-key"
      FRED_API_KEY: "your-fred-key"
      EIA_API_KEY: "your-eia-key"
      NASA_FIRMS_API_KEY: "your-firms-key"
      AVIATIONSTACK_API: "your-aviationstack-key"
      ACLED_EMAIL: "your-acled-email"
      ACLED_PASSWORD: "your-acled-password"
      OPENROUTER_API_KEY: "your-openrouter-key"
  ais-relay:
    environment:
      AISSTREAM_API_KEY: "your-aisstream-key"
```

> **Note:** `AISSTREAM_API_KEY` must be set on the `ais-relay` service, not `worldmonitor`. Vessel tracking data comes through the relay container.

After editing the override file, restart the affected containers:

```bash
docker compose up -d
```

Docker Compose automatically merges `docker-compose.override.yml` with the base file — no extra flags needed.

For a full reference of every available key and what each one unlocks, see [Configure API keys](./configure-api-keys.md).

## Free vs paid keys

| Key | Data unlocked | Cost |
|---|---|---|
| `GROQ_API_KEY` | AI intelligence summaries | Free (14,400 req/day) |
| `OPENROUTER_API_KEY` | AI fallback | Free (50 req/day) |
| `FINNHUB_API_KEY` | Stock quotes, company data | Free tier |
| `FRED_API_KEY` | Economic indicators (US) | Free |
| `EIA_API_KEY` | Oil and gas price data | Free |
| `NASA_FIRMS_API_KEY` | Wildfire detection | Free |
| `AISSTREAM_API_KEY` | Live vessel positions | Free |
| `AVIATIONSTACK_API` | Live flight tracking | Free tier |
| `ACLED_EMAIL` + `ACLED_PASSWORD` | Conflict event data | Free for researchers |
| `OPENAQ_API_KEY` | Air quality readings | Free |
| `CLOUDFLARE_API_TOKEN` | Internet outage data | Paid (Cloudflare Radar) |

No data source required for core operation is behind a paid wall. The Cloudflare Radar integration is the only paid item in the list.

## Seeding data

Seed scripts fetch data from upstream APIs and write it into Redis. The dashboard reads exclusively from Redis — it never calls upstream APIs directly from the browser.

**Run seeders manually:**

```bash
./scripts/run-seeders.sh
```

**Automate with cron** (recommended for a production server):

```bash
crontab -e
```

Add the following line to re-seed every 30 minutes:

```
*/30 * * * * cd /path/to/worldmonitor && ./scripts/run-seeders.sh >> /tmp/wm-seeders.log 2>&1
```

Replace `/path/to/worldmonitor` with your actual clone path.

To check seeder output:

```bash
tail -f /tmp/wm-seeders.log
```

> **Note:** Seeders require the Docker stack to be running. If you run `./scripts/run-seeders.sh` before `docker compose up -d`, you will see "Missing UPSTASH_REDIS_REST_URL" errors.

## Building from source

The `docker compose up -d` command uses a pre-built image from the registry. To build the image yourself from the local source:

```bash
docker build -t worldmonitor:latest -f Dockerfile .
```

Then update your `docker-compose.override.yml` to use the local image:

```yaml
services:
  worldmonitor:
    image: worldmonitor:latest
```

Building from source is useful when you have made local code changes to handlers, the UI, or proto definitions.

> **Tip:** If `npm ci` fails during the Docker build with a lockfile mismatch, regenerate the lockfile first:
> ```bash
> docker run --rm -v $(pwd):/app -w /app node:22-alpine npm install --package-lock-only
> ```

## Connecting to external infrastructure

### Shared Redis

If you already run a Redis instance (for example, across multiple services), point World Monitor at it instead of the bundled container. In `docker-compose.override.yml`:

```yaml
services:
  worldmonitor:
    environment:
      UPSTASH_REDIS_REST_URL: "http://your-redis-rest-proxy:8079"
      UPSTASH_REDIS_REST_TOKEN: "your-token"
  worldmonitor-redis:
    profiles: ["disabled"]
  worldmonitor-redis-rest:
    profiles: ["disabled"]
```

### Self-hosted LLM (Ollama or compatible)

To route AI features to a local model instead of Groq or OpenRouter, add the LLM endpoint variables:

```yaml
services:
  worldmonitor:
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      LLM_API_URL: "http://host.docker.internal:11434/v1/chat/completions"
      LLM_MODEL: "llama3.2"
      LLM_API_KEY: "ollama"
```

`extra_hosts` is required on Linux hosts so that the container can resolve `host.docker.internal` to the Docker bridge gateway. macOS and Windows Docker Desktop handle this automatically.

For a step-by-step guide to setting up Ollama, see [Run a local LLM](./run-local-llm.md).

## Verification

Check the health endpoint to confirm all services are running and data is populated:

```bash
curl http://localhost:3000/api/health
```

A healthy response looks like:

```json
{
  "status": "ok",
  "checks": "55/55 OK",
  "uptime": 3821
}
```

`55/55 OK` means all 55 data source health checks are passing. Each check verifies that the Redis key for that data source is present and non-empty.

Common states:

| Response | Meaning |
|---|---|
| `55/55 OK` | All data sources healthy |
| `0/55 OK` | Seeders have not run yet |
| `42/55 OK` | Some sources healthy; the rest need API keys or are temporarily unavailable |

You can also open `http://localhost:3000` in a browser and verify that the map loads with event markers visible on it.

## Troubleshooting

| Issue | Fix |
|---|---|
| `0/55 OK` on health endpoint | Seeders have not run. Run `./scripts/run-seeders.sh`. |
| nginx container exits immediately | Run `podman logs worldmonitor` — the `gettext` Alpine package may be missing from your image build. Rebuild with `docker build -t worldmonitor:latest -f Dockerfile .`. |
| Seeders print "Missing UPSTASH_REDIS_REST_URL" | The Docker stack is not running. Start it with `docker compose up -d` before running seeders. |
| `npm ci` fails during Docker build | Lockfile mismatch. Regenerate: `docker run --rm -v $(pwd):/app -w /app node:22-alpine npm install --package-lock-only` |
| No vessel data on the map | Set `AISSTREAM_API_KEY` in the `ais-relay` service (not `worldmonitor`) in your override file. |
| No wildfire markers | Set `NASA_FIRMS_API_KEY` in the `worldmonitor` service in your override file. |
| Port 3000 already in use | Change the host port in a `docker-compose.override.yml`: `ports: ["3001:8080"]` |
| Container starts then immediately exits | Check logs: `docker compose logs worldmonitor`. Often caused by a syntax error in the override file. |
