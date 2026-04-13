# Variant system

A variant is a named configuration of World Monitor that targets a specific audience — one codebase, five products distinguished entirely by their configuration.

## The five variants

| Variant | Hostname | Audience | Focus areas | Default map layers |
|---------|----------|----------|-------------|-------------------|
| `full` | worldmonitor.app | Geopolitics and military analysts | Conflicts, infrastructure, intelligence, markets | Conflicts, hotspots, nuclear sites, sanctions, waterways, outages |
| `tech` | tech.worldmonitor.app | Startup, AI, and cloud teams | AI research, VC funding, tech company news, cloud infrastructure | Cloud regions, startup hubs, tech HQs, data centers |
| `finance` | finance.worldmonitor.app | Traders and financial analysts | Equities, FX, macro indicators, earnings, commodities | Stock exchanges, financial centers, central banks, commodity hubs |
| `commodity` | commodity.worldmonitor.app | Commodity traders | Energy, agriculture, metals, shipping routes | Commodity hubs, pipelines, ports, AIS shipping |
| `happy` | happy.worldmonitor.app | Positive news and wellness readers | Scientific breakthroughs, kindness, environmental wins | Positive events, species recovery, renewable installations |

## How variant detection works

On load, the application reads `window.location.hostname` and maps it to a variant name. The lookup is exact — `tech.worldmonitor.app` resolves to `tech`, `worldmonitor.app` resolves to `full`, and so on.

On desktop (Tauri), where there is no meaningful hostname, the active variant is stored in `localStorage` and read at startup. The user selects the variant once; subsequent launches restore the saved choice.

Detection order:

1. Read `window.location.hostname`.
2. If the hostname matches a known variant subdomain, use that variant.
3. Otherwise fall back to the `localStorage` value (desktop).
4. If neither is set, default to `full`.

## What changes between variants

Each variant independently controls the following:

| Setting | Effect |
|---------|--------|
| Default panels | Which panels are shown and in what order on first load |
| Map layers | Which overlay layers are enabled on the global map |
| RSS feeds | Which feed sources are loaded (tech feeds vs. finance feeds vs. geopolitical feeds) |
| Refresh intervals | How frequently each data category polls for updates |
| Theme | Color palette and accent colors (e.g., `finance` uses a trading-terminal green) |
| UI text | Labels, panel titles, and empty-state copy tuned to the audience |

None of these settings affect other variants — they are entirely isolated inside each variant config.

## Where variant config lives

All variant configurations are in `src/config/variants/`:

```
src/config/variants/
├── base.ts          # Shared defaults inherited by all variants
├── full.ts          # worldmonitor.app
├── tech.ts          # tech.worldmonitor.app
├── finance.ts       # finance.worldmonitor.app
├── commodity.ts     # commodity.worldmonitor.app
└── happy.ts         # happy.worldmonitor.app
```

`base.ts` defines the TypeScript interface `VariantConfig` and supplies defaults. Individual variant files override `DEFAULT_PANELS`, `DEFAULT_MAP_LAYERS`, `FEEDS`, and any other settings relevant to that audience.

## Running variants locally

Each variant has a dedicated dev script that sets the correct environment so the application boots in the right configuration:

```bash
# Full (geopolitical) — worldmonitor.app
npm run dev

# Tech — tech.worldmonitor.app
npm run dev:tech

# Finance — finance.worldmonitor.app
npm run dev:finance

# Commodity — commodity.worldmonitor.app
npm run dev:commodity

# Happy — happy.worldmonitor.app
npm run dev:happy
```

## Build commands

Production builds are per-variant:

```bash
npm run build           # full
npm run build:tech      # tech
npm run build:finance   # finance
```

> **Note:** Build commands for `commodity` and `happy` follow the same `build:<variant>` pattern. Check `package.json` for the current full list.

## How variant switching works

Changing the active variant (on desktop, via the variant selector) **resets all user settings to the defaults for the new variant**. This includes:

- Panel layout and which panels are open
- Map layer state
- Any custom refresh intervals
- Theme overrides

This is intentional. Each variant's defaults are tuned for its audience. Carrying over a geopolitical analyst's panel layout into the `happy` variant would produce a confusing and broken experience. When you switch, you get a clean slate calibrated for the new context.

> **Warning:** Variant switching is destructive to the current session's layout. Users who have heavily customized their panel arrangement should be aware that switching variants will discard those customizations.

## Architectural decision: one codebase, five products

All five variants share a single TypeScript/React codebase, a single deployment pipeline, and a single backend API layer. The configuration layer — `src/config/variants/` — is the only thing that varies.

This follows the DRY principle at a product level. Every improvement to the Panel base class, the data pipeline, the map engine, or the smart poll loop immediately benefits all five variants. There is no risk of the `finance` variant falling behind because a bug fix was only applied to `full`. There is no duplication of the AIS relay, the seed scripts, or the health monitoring system.

The alternative — five separate codebases — would require synchronizing security patches, API contract changes, and infrastructure upgrades across five repositories. Configuration-as-product eliminates that cost entirely.

## Adding a new variant

To introduce a sixth variant:

1. **Create the config file.** Add `src/config/variants/<name>.ts`. Export `DEFAULT_PANELS`, `DEFAULT_MAP_LAYERS`, `FEEDS`, and any audience-specific data configs. Extend `base.ts` for shared defaults.
2. **Register the hostname.** Add the new subdomain to the hostname-to-variant mapping in the detection logic (check `src/config/variants/base.ts` or the application bootstrap for where this map lives).
3. **Add the npm dev script.** In `package.json`, add `"dev:<name>": "..."` following the pattern of the existing variant scripts.
4. **Add the npm build script.** Add `"build:<name>": "..."` similarly.
5. **Provision the subdomain.** Point `<name>.worldmonitor.app` at the deployment. The same build artifact can serve multiple variants if the hostname detection is runtime-based.
6. **Seed variant-specific data (if needed).** If the new variant requires data sources not already seeded, add a seed script in `scripts/` and register it in the AIS relay seed loops.
