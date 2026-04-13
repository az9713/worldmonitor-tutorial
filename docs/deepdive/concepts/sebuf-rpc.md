# Sebuf RPC

Sebuf is a custom Proto-first HTTP RPC framework — a lightweight alternative to gRPC-Web that generates type-safe TypeScript clients and server stubs from `.proto` files while staying HTTP-native for CDN caching and edge deployment.

---

## Why Sebuf exists

gRPC-Web requires a proxy sidecar (Envoy or grpc-web), uses binary framing that CDNs cannot cache, and adds complexity to Vercel/edge deployments. REST APIs written by hand drift from their documentation and lack end-to-end type safety.

Sebuf sits between the two:

- **Proto-first**: the `.proto` file is the single source of truth for request/response shapes
- **HTTP-native**: RPCs map to plain HTTP GET/POST requests — CDN-cacheable, edge-compatible, inspectable with `curl`
- **Full type safety**: `buf generate` produces TypeScript types for both the browser client and the server handler, so a rename in the proto file fails compilation on both sides

---

## Code generation flow

```
proto/worldmonitor/{domain}/v1/service.proto
    ↓  buf generate  (make generate)
    ↓
src/generated/client/    ← TypeScript RPC clients
                             Import these in src/services/ to call the API
src/generated/server/    ← TypeScript server message types
                             Import these in server/worldmonitor/{domain}/v1/handler.ts
docs/api/                ← OpenAPI v3 specs (auto-generated, do not edit)
```

> **Warning:** Never edit files under `src/generated/` by hand. CI runs `make generate` and fails the build if the committed output differs from what `buf` produces. Hand edits will be overwritten and will break CI.

Run generation locally:

```bash
make generate
```

---

## Proto annotations

Sebuf reads three custom annotations to map proto RPCs onto HTTP endpoints.

| Annotation | Purpose | Example |
|------------|---------|---------|
| `(sebuf.http.config)` | Maps the RPC to an HTTP method and path | `{ path: "/v1/earthquakes", method: GET }` |
| `(sebuf.http.query)` | Marks a request field as a URL query parameter | Required on every field in a GET request message |
| `[(sebuf.http.int64_encoding) = INT64_ENCODING_NUMBER]` | Serializes an `int64` field as a JSON `number` instead of a `string` | Use on all Unix-millisecond timestamp fields |

Without `(sebuf.http.query)`, GET fields are silently ignored — the generated client will not include them in the request URL.

Without `INT64_ENCODING_NUMBER` on time fields, TypeScript receives timestamps as strings. Always add the encoding annotation to any field representing a Unix epoch value.

---

## Gateway pipeline

Every incoming HTTP request passes through a 10-stage pipeline before reaching a handler. Stages run in order; any stage can short-circuit with an error response.

| Stage | What it does |
|-------|-------------|
| 1. CORS | Sets `Access-Control-Allow-Origin` and related headers |
| 2. API key | Validates the `X-Api-Key` header against configured keys |
| 3. OPTIONS preflight | Returns 200 immediately for CORS preflight requests |
| 4. Rate limit | Enforces per-key and per-IP request quotas |
| 5. Route match | Matches the request path to a registered handler |
| 6. POST-to-GET compat | Allows POST requests to GET endpoints (body treated as query params) |
| 7. Handler | Calls the domain handler function; produces the response body |
| 8. ETag | Computes an FNV-1a hash of the response body; sets `ETag` header |
| 9. Cache headers | Sets `Cache-Control` based on handler-declared TTL |
| 10. Error boundary | Catches any unhandled exception; returns a structured error response |

The gateway is created in `server/gateway.ts`:

```ts
createDomainGateway(routes)
```

`routes` is an array of route registrations produced by each domain's handler module.

---

## Adding a new RPC

This walkthrough adds a `GetEarthquakeStats` RPC to the climate service.

### Step 1 — Define the RPC in the proto file

```proto
// proto/worldmonitor/climate/v1/climate.proto

message GetEarthquakeStatsRequest {
  int64 since_ms = 1 [
    (sebuf.http.query) = true,
    (sebuf.http.int64_encoding) = INT64_ENCODING_NUMBER
  ];
  float min_magnitude = 2 [(sebuf.http.query) = true];
}

message GetEarthquakeStatsResponse {
  int32 total_count = 1;
  float max_magnitude = 2;
  int64 latest_event_ms = 3 [
    (sebuf.http.int64_encoding) = INT64_ENCODING_NUMBER
  ];
}

service ClimateService {
  // ... existing RPCs ...

  rpc GetEarthquakeStats(GetEarthquakeStatsRequest)
      returns (GetEarthquakeStatsResponse) {
    option (sebuf.http.config) = {
      path: "/v1/earthquake-stats",
      method: GET
    };
  }
}
```

### Step 2 — Regenerate

```bash
make generate
```

This updates `src/generated/client/` and `src/generated/server/` with the new types and client stub.

### Step 3 — Implement the handler

```ts
// server/worldmonitor/climate/v1/handler.ts

import type { GetEarthquakeStatsRequest, GetEarthquakeStatsResponse }
  from '@generated/server/worldmonitor/climate/v1/climate';

export const getEarthquakeStats = async (
  req: GetEarthquakeStatsRequest,
): Promise<GetEarthquakeStatsResponse> => {
  const since = req.since_ms ?? Date.now() - 86_400_000;
  const minMag = req.min_magnitude ?? 0;

  // ... query your data source ...

  return {
    total_count: count,
    max_magnitude: maxMag,
    latest_event_ms: latestMs,
  };
};
```

Export the handler from the domain's handler map so the gateway registers the route automatically.

### Step 4 — Use from the client

```ts
import { ClimateServiceClient } from '@/generated/client/worldmonitor/climate/v1/climate';

const stats = await ClimateServiceClient.getEarthquakeStats({
  since_ms: Date.now() - 86_400_000,
  min_magnitude: 4.0,
});

console.log(stats.total_count); // number, fully typed
```

No manual `fetch` calls, no URL construction, no JSON parsing — the generated client handles all of that.

---

## Proto conventions

| Convention | Rule |
|------------|------|
| Time fields | Use `int64` (Unix epoch milliseconds), not `google.protobuf.Timestamp` |
| Time encoding | Always add `[(sebuf.http.int64_encoding) = INT64_ENCODING_NUMBER]` to time fields |
| `repeated string` fields | Call `parseStringArray(req.field)` in the handler — raw query params arrive as a single comma-joined string |
| `int64` default behavior | Maps to TypeScript `string` unless the encoding annotation is set |
| File naming | One service per file: `proto/worldmonitor/{domain}/v1/{domain}.proto` |
| Service naming | `{Domain}Service` — e.g., `ClimateService`, `MaritimeService` |
| Path prefix | All RPC paths start with `/v1/` |

> **Note:** The `repeated string` quirk exists because HTTP query strings encode repeated values as `?key=a&key=b`, but Sebuf's GET transport collapses them to `?key=a,b`. `parseStringArray()` splits on commas and handles both formats.

---

## Handler file locations

Handlers live under `server/worldmonitor/` organized by domain:

```
server/worldmonitor/
  aviation/v1/handler.ts
  climate/v1/handler.ts
  conflict/v1/handler.ts
  cyber/v1/handler.ts
  finance/v1/handler.ts
  maritime/v1/handler.ts
  space/v1/handler.ts
  ...
```

Each `handler.ts` exports an object whose keys are RPC method names (camelCase) and whose values are the async handler functions. The gateway imports these objects and registers one route per key.

---

## CI enforcement

`proto-check.yml` runs on every pull request:

```yaml
- run: make generate
- run: git diff --exit-code src/generated/ docs/api/
```

If the generated output differs from what is committed, the job fails. This guarantees that:

1. The proto files and generated code are always in sync
2. No one accidentally edits generated files by hand
3. Reviewers see proto changes (the source) in the diff, not generated file noise

If `proto-check` fails on your branch, run `make generate` locally, commit the updated `src/generated/` and `docs/api/` files, and push again.

---

## Service inventory

The project contains 22 Sebuf services derived from 92 proto definitions. The full OpenAPI v3 specification for each service is available in [`docs/api/`](../api/).
