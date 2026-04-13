# Onboarding

No prior experience with the project required. This page builds the mental model first — what the thing actually is, how its pieces fit together — before pointing you at any commands.

---

## What World Monitor actually is

Think of it as a Bloomberg Terminal crossed with a military situation room, but open-source and built for anyone to run.

A Bloomberg Terminal aggregates financial data — prices, news, analyst reports — into a unified view that traders use to make decisions faster than anyone reading individual sources. A military situation room does the same for operational intelligence: radar tracks, signals intercepts, field reports all projected onto one picture so commanders can see the whole battlefield at once.

World Monitor does both, and more. It pulls from 65+ live data feeds — earthquake sensors, vessel transponders, flight trackers, conflict-event databases, stock exchanges, satellite wildfire detection, cybersecurity threat feeds — and fuses them into a single real-time picture of what is happening on Earth right now.

The key word is *fused*. It is not a list of RSS feeds. The system correlates across streams: if a country's currency is dropping, military movement is spiking, and conflict events are clustering in the same region, an AI layer surfaces that pattern as a single signal — so you see the developing situation, not three unconnected data points.

It is licensed under AGPL-3.0. You can run it on your laptop, self-host it on a server, or open [worldmonitor.app](https://worldmonitor.app) in a browser.

---

## The mental model

World Monitor has three layers. Understanding them makes everything else easier.

### Layer 1 — Data

Sixty-five upstream APIs feed raw information into the system: seismic sensors, military-event trackers, stock exchange feeds, AIS vessel transponders, aircraft squawk codes, climate satellites, and more. Seed scripts fetch this data and write it into a Redis cache. Vercel edge functions then serve the cached data to the app — so the dashboard loads fast anywhere in the world, even if an upstream API is slow or temporarily down.

### Layer 2 — App

The SPA (single-page application) is what you open in your browser. It is a vanilla TypeScript application — no React, no Vue — built with Vite. When it loads, it renders a set of panels based on which *variant* you have selected. Each variant is a different default layout and set of enabled data feeds. The underlying codebase is the same; only the configuration changes.

### Layer 3 — Intelligence

Raw data becomes insight through three mechanisms:

- **AI summarisation** — language models (cloud or local via Ollama) distil high-volume streams (hundreds of news items, dozens of conflict events) into brief, actionable summaries.
- **Cross-stream correlation** — the system watches for signals converging on the same geography, entity, or timeframe across multiple feeds and surfaces them as a unified alert.
- **Country risk scoring** — a composite score per country, updated continuously, synthesised from economic indicators, conflict density, political-event frequency, and infrastructure status. Displayed as a colour-coded map layer.

---

## What is a "variant"?

A variant is a named configuration of the dashboard — a different set of default panels and data feeds, tuned for a particular type of intelligence work.

| Variant | Default focus | URL |
|---------|--------------|-----|
| `full` | Geopolitics, military events, global crises | worldmonitor.app |
| `tech` | AI companies, startups, cybersecurity incidents | tech.worldmonitor.app |
| `finance` | Markets, trading flows, macro-economics | finance.worldmonitor.app |
| `commodity` | Energy prices, metals, agricultural markets | — |
| `happy` | Positive-news and good-news feeds | — |

Same codebase, same data infrastructure. Different defaults. You can switch variants at any time, and you can customise which panels appear regardless of the variant you started with.

---

## What is a "panel"?

Each box on the dashboard is a panel. A panel is a widget tied to a specific data stream.

- The **Earthquake panel** shows live seismic events from USGS, updated in real time.
- The **Markets panel** shows equity prices, indices, and currency rates.
- The **Conflict events panel** shows geolocated incidents from ACLED and other sources.
- The **AI Summary panel** condenses the top signals from multiple feeds into a paragraph.

Panels are composable. You can rearrange them, pin the ones you use most, and hide the ones irrelevant to your work. The layout persists across sessions.

---

## What is a "map layer"?

Behind the panels sits an interactive world map. The map has toggleable data layers — each one overlays a different data stream directly onto the geography.

Examples:

- **Military flights** — aircraft with military callsigns, pulled from ADS-B transponders, shown as moving icons with heading and altitude.
- **Earthquakes** — seismic events as scaled circles, colour-coded by magnitude.
- **Vessels** — commercial and naval ships from AIS data, with type, flag, and destination.
- **Wildfires** — active fire detections from NASA FIRMS satellites.
- **Country risk** — choropleth shading of composite risk scores.

Layers are independent. Turn on Military flights and Conflict events simultaneously to see operational and field-event data on the same map.

---

## Guided walkthrough

Here is a concrete scenario. Suppose you are tracking a developing geopolitical situation — a disputed election in a country with a history of instability.

**Open [worldmonitor.app](https://worldmonitor.app).** The `full` variant loads by default. You immediately see:

- A live world-news feed with headlines filtered for geopolitical relevance
- Conflict-event markers appearing on the map as they are reported
- Country risk scores colour-coding the map — the country you are interested in has moved from amber to red in the last 24 hours

**Click the country on the map.** A country intelligence card opens on the right side. It shows:

- Current risk score with 30-day trend
- Recent conflict events geolocated within the country
- Economic indicators: currency, equity index, bond yields
- Active sanctions and diplomatic events
- AI-generated summary of the last 48 hours

**Look at the Cross-stream correlation panel.** The AI has flagged that three independent data streams — a spike in conflict events, a 4% currency drop, and a cluster of international news stories — are all converging on the same country over the same 18-hour window. This is the pattern that gets missed when you read sources individually.

**Switch to the Finance variant.** Either navigate to [finance.worldmonitor.app](https://finance.worldmonitor.app) or press `Ctrl+K` (or `⌘K` on macOS) to open the Command Palette and type `switch finance`. The Finance variant replaces the conflict-event panels with market panels — you can now see whether equity markets in the region are pricing in the instability.

**Use the Command Palette** (`⌘K` / `Ctrl+K`) to search anything: a country name, a company ticker, a vessel name, a military unit designation. It searches across all active data streams simultaneously.

---

## Now run it yourself

Commands, expected output, and step-by-step setup are in [quickstart.md](./quickstart.md).

---

## Next steps

| I want to... | Go here |
|---|---|
| Run it locally | [quickstart.md](./quickstart.md) |
| Self-host on a server | [guides/self-hosting.md](../guides/self-hosting.md) |
| Add API keys for more data | [guides/configure-api-keys.md](../guides/configure-api-keys.md) |
| Use local AI (Ollama) | [guides/run-local-llm.md](../guides/run-local-llm.md) |
| Download the desktop app | [guides/desktop-app.md](../guides/desktop-app.md) |
| Add a new data source | [guides/add-a-data-source.md](../guides/add-a-data-source.md) |
| Understand the architecture | [architecture/system-design.md](../architecture/system-design.md) |
