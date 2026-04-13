# Panel system

A panel is an independently rendered, data-driven UI tile that occupies a resizable cell in the dashboard grid — the fundamental building block of the World Monitor layout.

## The Panel base class

Every panel in the system extends `Panel` in `src/components/Panel.ts`. The base class handles concerns that would otherwise be duplicated across 86+ panel implementations:

### `setContent(html)`

Panels write their rendered output as an HTML string by calling `this.setContent(html)`. The base class debounces these calls with a 150 ms delay. Rapid successive updates (e.g., streaming data arriving faster than a render cycle) collapse into a single DOM write, preventing layout thrashing.

### Event delegation

Click and interaction handlers are attached once to `this.content` — the stable outer element that persists across renders. Handlers use `event.target.closest('[data-action]')` or equivalent selector matching to route events to the right handler. Because `setContent` replaces the inner HTML rather than the container, event listeners never need to be re-registered after a data refresh.

### Resize persistence

Users can drag panel borders to resize panels. The base class tracks `colSpan` and `rowSpan` values and writes them to `localStorage` under a key derived from the panel's ID. On reload, the panel restores its last known dimensions before the first render.

### Data loading lifecycle

The lifecycle follows this sequence:

1. **Init** — the panel is constructed, the container element is created, and the panel registers itself in the dashboard grid.
2. **Load** — `loadData()` is called, which calls the relevant service module in `src/services/`. The service fetches from `/api/*` (hitting the Redis cache or falling back to upstream).
3. **Render** — the panel formats the response and calls `this.setContent(html)`.
4. **Poll** — the smart poll loop schedules the next `loadData()` call according to the panel's refresh interval and the viewport/tab visibility rules described in [data-pipeline.md](./data-pipeline.md).

## Panel categories

| Category | Examples | Primary data sources |
|----------|----------|---------------------|
| News / Intelligence | NewsPanel, ThreatPanel, IntelligencePanel, GdeltPanel | RSS feeds, GDELT, AI synthesis |
| Market | MarketsPanel, CryptoPanel, CommoditiesPanel, HeatmapPanel | Finnhub, CoinGecko, TradingView |
| Geospatial | EarthquakePanel, ConflictPanel, FlightsPanel, AisPanel | USGS, ACLED, OpenSky, MarineTraffic |
| Analysis | CorrelationPanel, SentimentPanel, RiskPanel, CiiPanel | Web workers, AI API, UCDP |
| Infrastructure | OutagesPanel, GpsjamPanel, CablePanel | ATIS, GPSJAM feed, TeleGeography |
| Regional | UsPanel, EuropePanel, MiddleEastPanel, AfricaPanel, AsiaPanel | Variant-specific RSS feeds |

## How panels load data

Data flows through four layers before reaching a panel:

```
Panel.loadData()
    ↓ service module (src/services/<domain>.ts)
    ↓ /api/<endpoint> edge function
    ↓ Redis cache (Upstash) — or upstream API on cache miss
AppContext (hydrated at startup via /api/bootstrap)
```

At startup, `/api/bootstrap` pre-hydrates `AppContext` with the most-recently seeded data for all known keys in a single batch request. Panels that access `AppContext` on first render can display data immediately without issuing their own fetch. Panels that need fresher data or accept parameters (e.g., a specific ticker symbol) fetch directly from `/api/*` via their service module.

Service modules encapsulate URL construction, response parsing, and error normalization. Panels never call `fetch()` directly — they call typed service functions that return structured data.

## How panels are configured per variant

Each variant defines its default panel set in `src/config/` (the variant-specific file in `src/config/variants/`). The configuration is a `Record<string, PanelConfig>` that specifies:

- Which panel IDs are included
- Whether each panel is enabled by default
- The display priority (used to order panels in the grid)

Example (from `full.ts`):

```ts
export const DEFAULT_PANELS: Record<string, PanelConfig> = {
  map:      { name: 'Global Map',    enabled: true, priority: 1 },
  intel:    { name: 'Intel Feed',    enabled: true, priority: 1 },
  markets:  { name: 'Markets',       enabled: true, priority: 1 },
  crypto:   { name: 'Crypto',        enabled: true, priority: 2 },
  layoffs:  { name: 'Layoffs Tracker', enabled: false, priority: 2 },
  // ...
};
```

The `finance` variant enables `MarketsPanel`, `HeatmapPanel`, and `EtfFlowsPanel` at priority 1 and omits conflict or military panels entirely. The `happy` variant omits threat panels and prioritizes `PositiveEventsPanel` and `ClimateWinsPanel`.

User customizations are stored in `localStorage` on top of the variant defaults. A variant switch discards those customizations and restores the variant's configured defaults.

## Panel lifecycle in detail

```
construct(id, title, config)
    ↓ createElement — stable this.content div
    ↓ attachEventDelegation()
init()
    ↓ restoreSize() — read colSpan/rowSpan from localStorage
    ↓ loadData()   — first fetch
        ↓ service.fetch()
        ↓ this.setContent(html) ← debounced 150ms
startPollLoop()
    ↓ scheduleNext() — smart poll (backoff, viewport, tab-pause)
    ↓ loadData() on each tick
        ↓ this.setContent(html)
```

When a panel scrolls out of the viewport, `scheduleNext()` skips the tick rather than firing an invisible fetch. When the browser tab becomes hidden, the poll loop suspends entirely. On tab restore, pending refreshes flush with 150 ms staggered delays to avoid a thundering-herd of concurrent requests.

## How to resize and rearrange panels

**Resize:** Drag the right or bottom edge of any panel. The new dimensions snap to the grid and are saved to `localStorage` immediately.

**Reorder:** Panels can be dragged by their title bar to a new grid position. The order persists across page reloads.

**Toggle panels:** The panel selector (accessible from the toolbar) shows all panels available for the current variant. Toggle any panel on or off. The choice persists in `localStorage`.

**Reset layout:** The toolbar provides a "Reset layout" option that discards all `localStorage` customizations and restores the variant's default panel set and sizes.

## Architectural decision: `setContent(html)` + event delegation vs. a component framework

World Monitor renders panels as HTML strings written into a stable container element rather than using React, Vue, or another vDOM-based framework inside each panel.

The reasons:

**Performance.** The dashboard can have 20–40 panels active simultaneously, each polling on its own interval. A vDOM reconciler running across 40 component trees on every tick adds CPU overhead that compounds at scale. String HTML + a single `innerHTML` assignment is O(1) per panel per refresh.

**Stable DOM references.** The map, chart canvases, and WebGL contexts attached to panels must not be unmounted and remounted on data refresh. Because `setContent` replaces only the inner content of `this.content` — never the container element itself — imperative handles to canvas elements, Leaflet map instances, or TradingView widgets survive data updates without re-initialization.

**No framework lock-in for panel authors.** Panel authors write plain TypeScript that produces an HTML string. There is no JSX transform requirement, no hook rules, no component lifecycle to reason about beyond the four steps of the panel lifecycle above.

Event delegation compensates for the loss of per-element React event binding: one listener on `this.content` handles all interactions regardless of how many times the inner HTML is replaced.
