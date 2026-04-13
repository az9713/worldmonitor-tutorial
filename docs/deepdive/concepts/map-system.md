# Map system

The World Monitor map system is a dual-renderer geospatial engine that combines a flat WebGL map (deck.gl + MapLibre GL) with a 3D globe (globe.gl + Three.js) to display 45 real-time data layers across aviation, maritime, conflict, climate, cyber, finance, and space domains.

---

## Dual map architecture

Two renderers serve different user needs. Neither is a fallback for the other — they coexist and the user can switch between them at any time.

| Renderer | Technology stack | Best for |
|----------|-----------------|----------|
| DeckGLMap (flat) | MapLibre GL basemap + deck.gl WebGL overlay | Precision data analysis, density heatmaps, choropleth fills, layers that require pixel-accurate interaction |
| GlobeMap (3D) | globe.gl + Three.js | Geospatial context, arc paths between locations, orbital data, dramatic situational awareness view |

The architectural separation means each renderer gets only the layers it can display well. Layer definitions declare which renderers they support via the `renderers` field — `['flat']`, `['globe']`, or `['flat', 'globe']`.

---

## DeckGLMap

### Architecture

MapLibre GL handles basemap tile rendering (raster/vector tiles from PMTiles). deck.gl renders all data layers as WebGL overlays on top of the basemap canvas. The two share the same viewport — deck.gl syncs its camera to MapLibre's camera state.

This separation of concerns is deliberate: MapLibre is optimized for tile streaming and label rendering; deck.gl is optimized for large-scale data visualization. Using both avoids forcing either library to do what it does poorly.

### Layer types

| Layer type | Typical use in World Monitor |
|------------|------------------------------|
| `ScatterplotLayer` | Point events: earthquakes, conflict events, disease outbreaks |
| `GeoJsonLayer` | Country boundaries, territorial control polygons |
| `PathLayer` | Undersea cables, pipelines, trade routes |
| `IconLayer` | Military flights, vessels, satellites (icon sprites) |
| `PolygonLayer` | Filled areas: GPS jamming zones, sanctions regions |
| `ArcLayer` | Origin-destination arcs: displacement flows, launch trajectories |
| `HeatmapLayer` | Density visualization: wildfire intensity, conflict density |
| `H3HexagonLayer` | Hexagonal binning: CII instability choropleth |

### Marker clustering

Point layers that can produce thousands of markers (vessels, flights, conflict events) use [Supercluster](https://github.com/mapbox/supercluster) for client-side clustering. Supercluster builds a spatial index at load time and returns cluster aggregates for the current viewport zoom level. As the user zooms in, clusters expand into individual markers with no additional server requests.

---

## GlobeMap

### Architecture

GlobeMap uses [globe.gl](https://globe.gl) (a Three.js wrapper) to render an interactive 3D sphere. The Earth surface uses a high-resolution texture; an atmosphere shader provides the outer glow effect.

All visual elements on the globe — markers, arcs, labels, HTML overlays — are merged into a single `htmlElementsData` array before being passed to globe.gl. Each element carries a `_kind` discriminator string (`'earthquake'`, `'vessel'`, `'satellite'`, etc.) so the rendering pipeline can apply the correct icon, color, and click handler without separate data arrays per layer.

```ts
// Discriminated union pattern
type GlobeElement =
  | { _kind: 'earthquake'; magnitude: number; lat: number; lng: number }
  | { _kind: 'vessel'; mmsi: string; lat: number; lng: number }
  | { _kind: 'satellite'; name: string; lat: number; lng: number };
```

### Auto-rotate

When the user stops interacting with the globe, it resumes auto-rotation after a configurable idle timeout. Interaction (pointer down, scroll) cancels rotation immediately.

---

## Layer definitions

All 45 layers are declared in `src/config/map-layer-definitions.ts`. Each definition is a `LayerDefinition` object:

```ts
interface LayerDefinition {
  key: keyof MapLayers;     // Unique layer key, matches MapLayers type
  icon: string;             // HTML entity for the layer icon in the UI
  i18nSuffix: string;       // Key suffix for i18n lookup
  fallbackLabel: string;    // Display name if i18n key is missing
  renderers: MapRenderer[]; // Which renderers support this layer
  premium?: 'locked' | 'enhanced'; // Access gating
}
```

### Field reference

| Field | Values | Effect |
|-------|--------|--------|
| `renderers` | `['flat']`, `['globe']`, `['flat', 'globe']` | Layer only appears in the layer panel on supported renderers |
| `premium` | `'locked'` | Layer is visible in the panel but requires upgrade to enable |
| `premium` | `'enhanced'` | Layer is available but shows richer data on upgrade |
| `premium` | `undefined` | Free, no gating |
| `i18nSuffix` | String | Combined with a namespace prefix to look up translated label/description |

Layers with `renderers: ['flat']` include CII instability choropleth and Day/Night overlay — these use MapLibre-specific fill operations that have no globe equivalent. Layers with `renderers: ['globe']` are rare; most support both.

---

## Layer categories

| Category | Layers | Data source |
|----------|--------|-------------|
| Aviation | Military flights, OpenSky civil traffic | OpenSky Network, Wingbits |
| Maritime | Vessel tracking (AIS), Trade routes | AISStream |
| Conflict | Active conflicts, Territorial control, UCDP events, Iran attacks | ACLED, UCDP |
| Climate | Wildfires, Earthquakes, Natural events, Climate anomalies, Weather alerts | NASA FIRMS, USGS, NOAA |
| Cyber | GPS jamming, Internet outages, Cyber threats | GPSJAM, Cloudflare Radar |
| Finance | Prediction markets, Sanctions entities, Financial centers, Stock exchanges | Polymarket, OFAC, public data |
| Space | Satellites, Spaceports | CelesTrak |
| Infrastructure | Undersea cables, Pipelines, Data centers, Cloud regions | Public datasets |
| Intelligence | Intel hotspots, CII instability, Resilience scores | Derived / composite |
| Social | Protests, Displacement flows, Disease outbreaks | ACLED, UNHCR |
| Positive | Positive events, Acts of kindness, World happiness, Species recovery, Clean energy | Public datasets |
| Commodity | Critical minerals, Mining sites, Processing plants, Commodity ports/hubs | Public datasets |

---

## Basemap tiles

### Default: OpenFreeMap (free, no key required)

By default, DeckGLMap loads vector tiles from [OpenFreeMap](https://openfreemap.org) using the PMTiles protocol. No API key or registration is required. Tiles are fetched directly from OpenFreeMap's CDN.

### Self-hosted PMTiles

To use your own tile server (for air-gapped deployments, higher availability, or custom styling), set:

```bash
VITE_PMTILES_URL=https://your-tile-server.example.com/basemap.pmtiles
```

The PMTiles protocol (`pmtiles://`) is registered at app startup via the `pmtiles` JavaScript package, which intercepts `pmtiles://` URLs and translates them to HTTP range requests. No tile server daemon is required — a static file host (S3, R2, Nginx) is sufficient.

---

## Country boundaries

Country boundary polygons are loaded from `public/data/countries.geojson`. This file ships with the repository and contains simplified Natural Earth boundaries suitable for most zoom levels.

### High-resolution override

For zoomed-in views where simplified boundaries are too coarse, the app can fetch higher-resolution boundary data from a Cloudflare R2 CDN. These files are derived from Natural Earth 1:10m data. The override is fetched on demand — the base `countries.geojson` always loads first as a fallback.

To update the base boundaries with a new Natural Earth export, replace `public/data/countries.geojson` with a valid GeoJSON FeatureCollection where each Feature has at minimum:
- `geometry` — Polygon or MultiPolygon
- `properties.ISO_A2` — ISO 3166-1 alpha-2 country code

---

## Switching between flat and globe

### User-facing

A toggle in the map toolbar switches between the flat and 3D globe views. The toggle is always visible. The currently active layers transfer to the new renderer, with layers unsupported by the target renderer automatically hidden.

### `VITE_MAP_INTERACTION_MODE` environment variable

This variable controls the interaction capabilities of the flat map:

| Value | Effect |
|-------|--------|
| `3d` (default) | Pitch and rotation enabled on the flat map — the map can be tilted and rotated |
| `flat` | Pitch and rotation disabled — strict 2D top-down view |

Set `VITE_MAP_INTERACTION_MODE=flat` when embedding the map in a dashboard context where accidental tilt would confuse users or break layout.

```bash
VITE_MAP_INTERACTION_MODE=flat   # strict 2D
VITE_MAP_INTERACTION_MODE=3d     # allow pitch/rotation (default)
```

---

## Key design decisions

### Why deck.gl + MapLibre instead of a single library?

deck.gl excels at rendering large datasets as WebGL layers but has limited support for vector tile basemaps and text label rendering. MapLibre GL excels at tile streaming, label placement, and basemap styling but is not designed for custom data visualization at scale.

Using both in tandem gives each library its area of strength:

- MapLibre renders the basemap (tiles, roads, labels, country names)
- deck.gl renders all data layers (earthquakes, vessels, flights, etc.)

The two share a synchronized viewport. This means developers add new data layers entirely in deck.gl without touching MapLibre's style spec, and basemap changes (tile source, color scheme) happen in MapLibre without touching any data layer code.

### Why a single `htmlElementsData` array with `_kind` on the globe?

globe.gl expects a single data array for each element type (HTML overlays, arcs, points). Merging all World Monitor elements into one array with a discriminator field avoids managing multiple globe.gl data bindings that must stay in sync. The rendering function receives each element and switches on `_kind` to produce the correct HTML or Three.js object. Adding a new globe layer type means adding a new `_kind` branch — no new top-level globe.gl bindings needed.
