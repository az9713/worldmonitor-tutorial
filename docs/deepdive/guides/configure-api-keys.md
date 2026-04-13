# Configure API keys

Enable additional data sources by providing API keys. World Monitor works out of the box for a large set of free data sources — keys unlock feeds that require account registration or have usage quotas.

## What works without keys

The following data sources are active immediately with no configuration:

- Earthquakes (USGS)
- Weather alerts (NWS)
- Natural events (EONET)
- UNHCR displacement data
- Prediction markets
- Stablecoins and crypto prices
- Climate anomalies
- Submarine cables
- BIS financial data
- Cyber threats (CISA)

Everything else — AI summaries, financial data, live vessel and flight tracking, wildfires, conflict events, and internet outages — requires a key.

## For local development (.env.local)

Copy the example environment file:

```bash
cp .env.example .env.local
```

Then open `.env.local` in your editor and fill in the keys you need. Example with the five most-used keys:

```bash
# .env.local

# AI summaries and intelligence briefs
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx

# Financial market data
FINNHUB_API_KEY=xxxxxxxxxxxxxxxxxxxx

# US economic indicators
FRED_API_KEY=xxxxxxxxxxxxxxxxxxxx

# Energy price data
EIA_API_KEY=xxxxxxxxxxxxxxxxxxxx

# Wildfire satellite detection
NASA_FIRMS_API_KEY=xxxxxxxxxxxxxxxxxxxx
```

`.env.local` is gitignored. Never commit it.

Restart the development server after editing:

```bash
npm run dev
```

## For Docker deployments (docker-compose.override.yml)

Create a `docker-compose.override.yml` in the project root. This file is gitignored and is automatically merged with the base `docker-compose.yml` by Docker Compose.

```yaml
# docker-compose.override.yml
services:
  worldmonitor:
    environment:
      GROQ_API_KEY: "gsk_xxxxxxxxxxxxxxxxxxxx"
      FINNHUB_API_KEY: "xxxxxxxxxxxxxxxxxxxx"
      FRED_API_KEY: "xxxxxxxxxxxxxxxxxxxx"
      EIA_API_KEY: "xxxxxxxxxxxxxxxxxxxx"
      NASA_FIRMS_API_KEY: "xxxxxxxxxxxxxxxxxxxx"
      AVIATIONSTACK_API: "xxxxxxxxxxxxxxxxxxxx"
      ACLED_EMAIL: "you@example.com"
      ACLED_PASSWORD: "your-acled-password"
      OPENROUTER_API_KEY: "sk-or-xxxxxxxxxxxxxxxxxxxx"
  ais-relay:
    environment:
      AISSTREAM_API_KEY: "xxxxxxxxxxxxxxxxxxxx"
```

> **Warning:** `AISSTREAM_API_KEY` must be set under the `ais-relay` service, not `worldmonitor`. The vessel tracking relay container is the one that connects to AISStream.io.

Apply the changes by restarting the stack:

```bash
docker compose up -d
```

For a full self-hosting walkthrough see [Self-host World Monitor](./self-hosting.md).

## For Vercel deployments

1. Go to [vercel.com](https://vercel.com) and open your project.
2. Navigate to **Settings** → **Environment Variables**.
3. Add each key as a new entry. Set the environment scope to **Production**, **Preview**, and **Development** as appropriate.
4. Redeploy the project for changes to take effect: `vercel --prod` or trigger a new deployment from the Vercel dashboard.

> **Note:** Vercel environment variables are encrypted at rest. You do not need a `.env.local` file on Vercel — it only applies to local development.

## Complete API keys reference

| Key | What it unlocks | Where to get | Cost |
|---|---|---|---|
| `GROQ_API_KEY` | AI summaries, intelligence briefs | [console.groq.com](https://console.groq.com) | Free (14,400 req/day) |
| `OPENROUTER_API_KEY` | AI fallback when Groq quota is exceeded | [openrouter.ai](https://openrouter.ai) | Free (50 req/day) |
| `FINNHUB_API_KEY` | Stock quotes, company data, market news | [finnhub.io](https://finnhub.io) | Free tier |
| `FRED_API_KEY` | US economic indicators (GDP, CPI, unemployment) | [fred.stlouisfed.org](https://fred.stlouisfed.org/docs/api/api_key.html) | Free |
| `EIA_API_KEY` | Oil, gas, and energy price data | [eia.gov/opendata](https://www.eia.gov/opendata/) | Free |
| `NASA_FIRMS_API_KEY` | Wildfire and active fire detections | [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov/api/area/) | Free |
| `AISSTREAM_API_KEY` | Live vessel positions (AIS) | [aisstream.io](https://aisstream.io) | Free |
| `AVIATIONSTACK_API` | Live flight positions and status | [aviationstack.com](https://aviationstack.com) | Free tier (100 req/month) |
| `ACLED_EMAIL` + `ACLED_PASSWORD` | Conflict events, protests, and unrest | [acleddata.com](https://acleddata.com) | Free for researchers |
| `OPENAQ_API_KEY` | Air quality sensor readings worldwide | [docs.openaq.org](https://docs.openaq.org) | Free |
| `CLOUDFLARE_API_TOKEN` | Internet outage and BGP routing data | [dash.cloudflare.com](https://dash.cloudflare.com/profile/api-tokens) | Paid (Cloudflare Radar subscription) |

> **Note:** The `CLOUDFLARE_API_TOKEN` key requires a Cloudflare Radar subscription. All other keys in this table are free to obtain.

## Recommended setup by use case

### "I just want AI summaries"

The minimum useful configuration. AI summaries appear on events, country profiles, and the intelligence panel.

```bash
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
```

Optionally add `OPENROUTER_API_KEY` as a fallback for when the Groq daily quota is exhausted.

### "I want financial data"

```bash
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
FINNHUB_API_KEY=xxxxxxxxxxxxxxxxxxxx
FRED_API_KEY=xxxxxxxxxxxxxxxxxxxx
EIA_API_KEY=xxxxxxxxxxxxxxxxxxxx
```

This combination enables market data overlays, the economic indicators panel, and energy price feeds alongside AI-generated commentary.

### "I want military and conflict intelligence"

```bash
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
ACLED_EMAIL=you@example.com
ACLED_PASSWORD=your-acled-password
AISSTREAM_API_KEY=xxxxxxxxxxxxxxxxxxxx
```

ACLED provides geolocated conflict events; AISStream provides live vessel positions that can indicate naval activity. GROQ ties them together with intelligence summaries.

### Full free setup

Set every key in the free tier and get maximum coverage:

```bash
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
OPENROUTER_API_KEY=sk-or-xxxxxxxxxxxxxxxxxxxx
FINNHUB_API_KEY=xxxxxxxxxxxxxxxxxxxx
FRED_API_KEY=xxxxxxxxxxxxxxxxxxxx
EIA_API_KEY=xxxxxxxxxxxxxxxxxxxx
NASA_FIRMS_API_KEY=xxxxxxxxxxxxxxxxxxxx
AISSTREAM_API_KEY=xxxxxxxxxxxxxxxxxxxx
AVIATIONSTACK_API=xxxxxxxxxxxxxxxxxxxx
ACLED_EMAIL=you@example.com
ACLED_PASSWORD=your-acled-password
OPENAQ_API_KEY=xxxxxxxxxxxxxxxxxxxx
```

## How ACLED authentication works

ACLED does not issue a static bearer token through its normal public registration flow. Instead, World Monitor authenticates with ACLED using your email and password to obtain a short-lived session token, which is then used on each data request.

Set these two variables in your environment:

```bash
ACLED_EMAIL=you@example.com
ACLED_PASSWORD=your-acled-password
```

On each seeder run, the system exchanges your credentials for a fresh session token before fetching conflict events. You do not need to manually rotate or store the token — the seeder handles this automatically.

> **Note:** ACLED data access is provided free of charge for academic and research use. Review the [ACLED terms of use](https://acleddata.com/terms-of-use/) before using the data in commercial contexts.

If your ACLED credentials are incorrect or your account has not been approved, the conflict events layer will show no data and the seeder log will contain a `401 Unauthorized` error. Verify your credentials at [acleddata.com](https://acleddata.com) before debugging further.
