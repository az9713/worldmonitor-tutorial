# Add a new data source

Add a new data layer to the World Monitor map by integrating an upstream API, wiring it through the proto-based RPC layer, and registering it as a toggleable map layer.

This guide walks through a complete example: adding a "Volcano eruptions" layer that fetches active eruption alerts from a public API.

## When to use Sebuf RPC vs a standalone Edge Function

World Monitor uses two integration patterns depending on the upstream data format:

| Scenario | Pattern |
|---|---|
| Upstream API returns JSON | Sebuf RPC (proto definition + generated TypeScript handler) |
| Upstream API returns XML, binary, HTML, or RSS | Standalone Edge Function in `api/` |

Use the Sebuf RPC path for the vast majority of integrations. Use a standalone Edge Function when the upstream format requires custom parsing before the data can reach the client (for example, an XML feed or a binary protocol).

This guide covers the Sebuf RPC path. For RSS feeds specifically, see the standalone edge function pattern described in [the RSS section](#for-rss-and-non-json-data).

## Prerequisites

| Requirement | Notes |
|---|---|
| Node.js 22+ | For running the dev server and code generation |
| Go toolchain | Required by `make generate` to run the proto compiler |
| `protoc` and Sebuf plugin | Installed by `make generate` on first run if missing |
| Familiarity with proto3 syntax | See [proto3 language guide](https://protobuf.dev/programming-guides/proto3/) |

Verify your Go installation:

```bash
go version
```

## Complete walkthrough: adding a volcano eruptions layer

### Step 1: Create the proto definition

Proto files live in `proto/worldmonitor/{domain}/v1/`. Because volcanos are a climate-adjacent natural phenomenon, this example extends the existing `climate` domain. You could also create a new domain directory if the data doesn't fit an existing one.

Create the message file:

```bash
# proto/worldmonitor/climate/v1/list_volcano_eruptions.proto
```

```proto
syntax = "proto3";

package worldmonitor.climate.v1;

import "sebuf/http/annotations.proto";

// ListVolcanoEruptionsRequest specifies filters for retrieving volcano eruption data.
message ListVolcanoEruptionsRequest {
  // Optional filter: return only eruptions at or above this alert level.
  string min_alert_level = 1 [(sebuf.http.query) = { name: "min_alert_level" }];
}

// VolcanoEruption describes a single active eruption event.
message VolcanoEruption {
  // Name of the volcano.
  string volcano_name = 1;
  // Latitude in decimal degrees.
  double latitude = 2;
  // Longitude in decimal degrees.
  double longitude = 3;
  // UTC timestamp of the eruption event in milliseconds.
  int64 eruption_time_ms = 4 [(sebuf.http.int64_encoding) = INT64_ENCODING_NUMBER];
  // Alert level: "green", "yellow", "orange", or "red".
  string alert_level = 5;
  // Country where the volcano is located.
  string country = 6;
}

// ListVolcanoEruptionsResponse contains the list of active eruption events.
message ListVolcanoEruptionsResponse {
  // Active eruption events.
  repeated VolcanoEruption eruptions = 1;
}
```

Then register the new messages in the climate service definition. Open `proto/worldmonitor/climate/v1/service.proto` and add:

```proto
import "worldmonitor/climate/v1/list_volcano_eruptions.proto";

// Inside service ClimateService { ... }

// ListVolcanoEruptions retrieves currently active volcano eruption events.
rpc ListVolcanoEruptions(ListVolcanoEruptionsRequest) returns (ListVolcanoEruptionsResponse) {
  option (sebuf.http.config) = {path: "/list-volcano-eruptions", method: HTTP_METHOD_GET};
}
```

### Step 2: Generate TypeScript stubs

Run the code generator. This reads all proto files and produces TypeScript client and server stubs in `src/generated/`:

```bash
make generate
```

Expected output (truncated):

```
protoc --plugin=... --sebuf_out=... proto/worldmonitor/climate/v1/service.proto
generated: src/generated/client/worldmonitor/climate/v1/service_client.ts
generated: src/generated/server/worldmonitor/climate/v1/service_server.ts
```

After generation, the new types appear in:
- `src/generated/server/worldmonitor/climate/v1/service_server.ts` — server-side handler interface
- `src/generated/client/worldmonitor/climate/v1/service_client.ts` — client-side RPC caller

### Step 3: Implement the handler

Create the handler function file. The handler reads from Redis (where seed scripts write data) and returns it as the response type:

```typescript
// server/worldmonitor/climate/v1/list-volcano-eruptions.ts

import type {
  ClimateServiceHandler,
  ServerContext,
  ListVolcanoEruptionsRequest,
  ListVolcanoEruptionsResponse,
} from '../../../../src/generated/server/worldmonitor/climate/v1/service_server';

import { getCachedJson } from '../../../_shared/redis';

const VOLCANO_ERUPTIONS_KEY = 'volcano:eruptions:v1';

export const listVolcanoEruptions: ClimateServiceHandler['listVolcanoEruptions'] = async (
  _ctx: ServerContext,
  req: ListVolcanoEruptionsRequest,
): Promise<ListVolcanoEruptionsResponse> => {
  try {
    const result = await getCachedJson(VOLCANO_ERUPTIONS_KEY, true) as ListVolcanoEruptionsResponse | null;
    let eruptions = result?.eruptions ?? [];

    if (req.minAlertLevel) {
      const levelOrder = ['green', 'yellow', 'orange', 'red'];
      const minIdx = levelOrder.indexOf(req.minAlertLevel.toLowerCase());
      if (minIdx >= 0) {
        eruptions = eruptions.filter(e => levelOrder.indexOf(e.alertLevel.toLowerCase()) >= minIdx);
      }
    }

    return { eruptions };
  } catch {
    return { eruptions: [] };
  }
};
```

Then register it in the climate handler barrel file:

```typescript
// server/worldmonitor/climate/v1/handler.ts  (add to existing file)

import { listVolcanoEruptions } from './list-volcano-eruptions';

export const climateHandler: ClimateServiceHandler = {
  // ... existing handlers ...
  listVolcanoEruptions,
};
```

### Step 4: Register in vite.config.ts

The Vite development server uses an in-process plugin to serve RPC routes. The climate domain is already registered, so if you added the RPC to an existing domain's service file, no changes to `vite.config.ts` are needed — the plugin picks up the new route automatically from the regenerated service module.

If you created a **new domain** (for example, `proto/worldmonitor/volcanic/v1/`), you would add a new import pair and route registration to the `buildRouter()` function in `vite.config.ts`:

```typescript
// In buildRouter() — add to the parallel Promise.all import array:
import('./src/generated/server/worldmonitor/volcanic/v1/service_server'),
import('./server/worldmonitor/volcanic/v1/handler'),

// And add to the allRoutes spread:
...volcanicServerMod.createVolcanicServiceRoutes(volcanicHandlerMod.volcanicHandler, serverOptions),
```

> **Note:** The Vercel Edge Functions equivalent lives in `api/[domain]/v1/[rpc].ts`. See the existing `api/climate/v1/` directory for the pattern.

### Step 5: Create the service module

The service module is the client-side wrapper that the map renderer calls. It imports the generated client and handles error cases:

```typescript
// src/services/climate/volcano-eruptions.ts

import { getRpcBaseUrl } from '@/services/rpc-client';
import {
  ClimateServiceClient,
  type VolcanoEruption as ProtoVolcanoEruption,
} from '@/generated/client/worldmonitor/climate/v1/service_client';

export interface VolcanoEruption {
  volcanoName: string;
  lat: number;
  lon: number;
  eruptionTimeMs: number;
  alertLevel: string;
  country: string;
}

function toDisplayEruption(p: ProtoVolcanoEruption): VolcanoEruption {
  return {
    volcanoName: p.volcanoName,
    lat: p.latitude,
    lon: p.longitude,
    eruptionTimeMs: p.eruptionTimeMs,
    alertLevel: p.alertLevel,
    country: p.country,
  };
}

export async function fetchVolcanoEruptions(): Promise<VolcanoEruption[]> {
  try {
    const client = new ClimateServiceClient(getRpcBaseUrl());
    const response = await client.listVolcanoEruptions({});
    return (response.eruptions ?? []).map(toDisplayEruption);
  } catch (err) {
    console.warn('[volcano-eruptions] fetch failed:', err);
    return [];
  }
}
```

Export it from the climate service index:

```typescript
// src/services/climate/index.ts  (add export)
export { fetchVolcanoEruptions, type VolcanoEruption } from './volcano-eruptions';
```

### Step 6: Add the layer definition

Open `src/config/map-layer-definitions.ts` and add an entry to the `LAYER_REGISTRY` object. You also need to add the key to the `MapLayers` type (defined in `src/types/`):

```typescript
// In LAYER_REGISTRY (map-layer-definitions.ts):
volcanoEruptions: def('volcanoEruptions', '&#127755;', 'volcanoEruptions', 'Volcano Eruptions'),
```

Add the corresponding key to the `MapLayers` interface in `src/types/map-layers.ts` (or wherever it is defined in the project):

```typescript
volcanoEruptions: boolean;
```

The `def()` helper accepts: layer key, HTML entity icon, i18n key suffix, fallback label, and optionally renderer targets (`['flat', 'globe']`) and a premium flag.

### Step 7: Implement the map renderer

Create the renderer component. The following example uses a `ScatterplotLayer` from deck.gl, which is already used by other point-based layers in the project:

```typescript
// src/layers/VolcanoEruptionsLayer.tsx  (create new file)

import { ScatterplotLayer } from '@deck.gl/layers';
import type { VolcanoEruption } from '@/services/climate';

const ALERT_COLORS: Record<string, [number, number, number, number]> = {
  red:    [220,  38,  38, 220],
  orange: [249, 115,  22, 200],
  yellow: [234, 179,   8, 180],
  green:  [ 34, 197,  94, 160],
};

export function createVolcanoEruptionsLayer(eruptions: VolcanoEruption[]) {
  return new ScatterplotLayer<VolcanoEruption>({
    id: 'volcano-eruptions',
    data: eruptions,
    getPosition: d => [d.lon, d.lat],
    getRadius: 40000,
    getFillColor: d => ALERT_COLORS[d.alertLevel.toLowerCase()] ?? [150, 150, 150, 180],
    pickable: true,
    radiusUnits: 'meters',
  });
}
```

Then call `createVolcanoEruptionsLayer` from wherever the map layers are assembled in the application (typically a central `useLayers` hook or similar) when the `volcanoEruptions` layer toggle is active.

### Step 8: Test

Start the development server:

```bash
npm run dev
```

Open `http://localhost:5173` (or whichever port Vite reports), open the layer toggles panel, and enable "Volcano Eruptions". The layer should appear in the list. Because the Redis cache is empty until you write a seeder, the layer will render with no data points initially — this is expected.

To see the layer render with real data, write a seed script in `scripts/seeders/` that fetches from your upstream API and writes to the `volcano:eruptions:v1` Redis key, then run `./scripts/run-seeders.sh`.

## Data source requirements checklist

Before committing a new data source, verify it meets these requirements:

- [ ] Freely accessible — no paid-only API tier for the core data
- [ ] Permissive license — public government data, Creative Commons, or explicit open-data license
- [ ] Updated at least daily — stale data misleads users
- [ ] Has geographic coordinates — latitude/longitude, or geo-locatable by country/region
- [ ] Stable API contract — the endpoint should not break on every upstream update

## For RSS and non-JSON data

When your upstream source returns XML, HTML, or a binary format, skip the proto layer entirely and write a standalone Edge Function.

Place the function in `api/` with a descriptive path, for example `api/volcano-rss.ts`. Parse the upstream format within the function and return clean JSON to the client. The client service module then calls this endpoint directly instead of a generated RPC client.

The RSS proxy pattern already used by news feeds (`api/rss-proxy.js`) is a useful reference.

## Verification

After completing all steps, confirm the following:

1. The layer key appears in the layer toggle panel in the UI.
2. Enabling the toggle adds the layer to the map without a JavaScript error in the browser console.
3. Running `curl http://localhost:5173/api/climate/v1/list-volcano-eruptions` (adjusting the port) returns `{"eruptions":[]}` — an empty array, not a 404 or 500.
4. After running the seeder, the same curl returns populated data and markers appear on the map.

If the curl returns a 404, the route was not registered. Check that `make generate` ran successfully and that the handler is exported from `handler.ts`.

If the curl returns a 500, check the handler for TypeScript type errors: `npx tsc --noEmit`.
