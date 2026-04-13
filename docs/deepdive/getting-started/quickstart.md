# Quickstart

World Monitor running locally in under 15 minutes. Follow the numbered steps — every command is copy-paste ready.

> **Note:** Complete [prerequisites.md](./prerequisites.md) first. You need Node.js 22+, npm, and Git.

---

## Local dev server

### 1. Clone the repository

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
```

```
Cloning into 'worldmonitor'...
remote: Enumerating objects: 12847, done.
remote: Counting objects: 100% (12847/12847), done.
Receiving objects: 100% (12847/12847), 38.42 MiB | 9.1 MiB/s, done.
```

### 2. Install dependencies

```bash
npm install
```

```
added 847 packages, and audited 848 packages in 23s

147 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

### 3. Start the dev server

```bash
npm run dev
```

```
  VITE v5.4.2  ready in 412 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### 4. Open the dashboard

Navigate to [http://localhost:5173](http://localhost:5173) in your browser. The dashboard loads immediately.

### 5. What you see on first load

The default `full` variant opens with:

- **World news** — aggregated headlines from public RSS feeds
- **Earthquake feed** — live seismic events from USGS (no key required)
- **Weather** — current conditions from open meteorological sources
- **Country risk map** — baseline risk scores rendered on the world map
- **Conflict events** — recent incidents from public datasets

Panels that require API keys show a placeholder with a "Configure key" prompt. Everything else is live data.

### 6. Switch dashboard variants

World Monitor ships with five variants — different default panel layouts and data feeds for different use cases.

| Variant | Command | Focus |
|---------|---------|-------|
| `full` (default) | `npm run dev` | Geopolitics, military, global events |
| `tech` | `npm run dev:tech` | AI companies, startups, cybersecurity |
| `finance` | `npm run dev:finance` | Markets, trading, macroeconomics |
| `commodity` | `npm run dev:commodity` | Energy, metals, agricultural markets |
| `happy` | `npm run dev:happy` | Positive news and good-news feeds |

Start the tech variant:

```bash
npm run dev:tech
```

```
  VITE v5.4.2  ready in 398 ms

  ➜  Local:   http://localhost:5173/
```

The same URL is used — the variant is determined by the script, not the port.

### 7. Add API keys for more data (optional)

Copy the example env file and add keys:

```bash
cp .env.example .env.local
```

Open `.env.local` in your editor and fill in any keys you have. The server hot-reloads when the file changes — no restart needed.

See [guides/configure-api-keys.md](../guides/configure-api-keys.md) for the full list of supported providers and their free tiers.

### 8. Enable local AI with Ollama (optional)

If Ollama is running (`ollama serve`) with at least one model pulled, World Monitor detects it automatically and routes AI summaries through it instead of cloud APIs.

See [guides/run-local-llm.md](../guides/run-local-llm.md) for model recommendations and configuration.

---

## What works without API keys

| Feature | Needs key? | Free key available? |
|---------|-----------|-------------------|
| Earthquake data | No | — |
| Weather | No | — |
| Public news | No | — |
| Market data | Yes | Yes (Finnhub, free tier) |
| Live flights | Yes | Yes (AviationStack, free) |
| Vessel tracking | Yes | Yes (AISStream, free) |
| AI summaries | Yes | Yes (Groq, free 14,400 req/day) |
| Wildfire data | Yes | Yes (NASA FIRMS, free) |
| Conflict data | Yes | Yes (ACLED, free for researchers) |
| Internet outages | Yes | No (Cloudflare Radar, paid) |

---

## Docker quick start (self-hosting)

Use this path if you want the full backend stack — Redis, seed scripts, and the production-like environment — rather than the lightweight Vite dev server.

> **Note:** Requires Docker 24+ and Docker Compose v2. See [prerequisites.md](./prerequisites.md).

**1. Clone the repository** (same as above if you haven't already):

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
```

**2. Install npm dependencies** (required even for Docker, for the seed scripts):

```bash
npm install
```

**3. Start all services:**

```bash
docker compose up -d
```

```
[+] Running 5/5
 ✔ Network worldmonitor_default  Created
 ✔ Container worldmonitor-redis  Started
 ✔ Container worldmonitor-api    Started
 ✔ Container worldmonitor-app    Started
 ✔ Container worldmonitor-nginx  Started
```

**4. Run the seed scripts** to populate initial data:

```bash
./scripts/run-seeders.sh
```

```
[seeders] Running earthquake seeder...    ✓
[seeders] Running weather seeder...       ✓
[seeders] Running news seeder...          ✓
[seeders] All seeders complete.
```

**5. Open the dashboard:**

Navigate to [http://localhost:3000](http://localhost:3000).

> **Tip:** To stop all containers: `docker compose down`. To stop and remove volumes (clears cached data): `docker compose down -v`.
