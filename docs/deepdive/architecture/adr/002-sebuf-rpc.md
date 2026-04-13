# ADR 002: Sebuf RPC for type-safe domain APIs

**Status**: Accepted

**Date**: 2024-Q2

**Deciders**: Core team

---

## Context

World Monitor's backend exposes data from 17 domain areas (aviation, conflict, finance, maritime, etc.). The frontend (TypeScript SPA) and backend (Vercel Edge Functions) need a contract for this data that satisfies several requirements:

1. **Type safety**: Request and response shapes must be checked at compile time, not discovered at runtime. The dashboard renders live data; a shape mismatch produces a broken panel, not a compile error, if contracts are untyped.
2. **Edge Function compatibility**: Vercel Edge Functions run in a V8 isolate environment, not a full Node.js runtime. Many frameworks that provide type-safe RPC rely on Node.js APIs that are unavailable in this environment.
3. **CDN caching**: Domain data responses must be cacheable at the CDN edge. Protocols that require POST requests or non-standard framing cannot be cached by standard CDN rules.
4. **Bandwidth efficiency**: 86 panels polling dozens of endpoints benefit from conditional requests (`ETag`/`If-None-Match`) to avoid re-transferring unchanged data.
5. **OpenAPI compatibility**: Some teams and integrations need a standard API description for documentation and external tooling.

We evaluated the following options:

| Option | Type safety | Edge compatible | CDN cacheable | Notes |
|---|---|---|---|---|
| Hand-written REST | No (manual OpenAPI) | Yes | Yes | Type drift as codebase grows |
| GraphQL | Schema-typed | Yes (with limitations) | No (POST body) | Complexity for fixed dashboard panels |
| gRPC-Web | Protobuf-typed | No | No | Requires Envoy proxy |
| tRPC | TypeScript-typed | No | No | Node.js only; no Edge runtime |
| Sebuf | Protobuf-typed | Yes | Yes | Custom framework; codegen required |

---

## Decision

Sebuf — a custom Proto-first HTTP RPC framework built on Protocol Buffers.

Proto definitions in `proto/worldmonitor/{domain}/` define the request and response types for each domain. The `make generate` command runs three code generators:

- `protoc-gen-ts-client`: Generates TypeScript client stubs in `src/generated/client/`
- `protoc-gen-ts-server`: Generates TypeScript server handler interfaces in `src/generated/server/`
- `protoc-gen-openapiv3`: Generates OpenAPI v3 specs in `docs/api/`

Server handlers in `server/worldmonitor/` implement the generated interfaces. The `server/gateway.ts` factory wires them together, adding ETag computation, CDN cache headers, and authentication checks.

RPC endpoints follow the pattern `/api/{domain}/v1/{rpc}` and use standard HTTP GET or POST with either protobuf or JSON bodies (negotiated via `Content-Type`).

---

## Rationale

### 1. gRPC-Web requires an Envoy proxy that Vercel cannot run

gRPC-Web is the standard way to use Protocol Buffers in a browser environment. However, gRPC-Web requires a proxy (typically Envoy) to translate between the gRPC-Web framing that browsers support and the HTTP/2 framing that gRPC servers use. Vercel Edge Functions cannot run a persistent proxy process — they are stateless, short-lived isolates. Deploying Envoy as a separate service introduces the same operational complexity as the Railway split, without the Railway use case (persistent connections) that justifies it.

Sebuf uses Protocol Buffers for type definition but HTTP semantics for transport, eliminating the proxy requirement entirely. A Sebuf endpoint is a standard HTTP handler that reads a protobuf body and writes a protobuf (or JSON) response — indistinguishable from a REST endpoint from the CDN's perspective.

### 2. Hand-written REST accumulates type drift

REST APIs with manual TypeScript types require parallel maintenance: update the handler, update the TypeScript interface, update the OpenAPI spec, update the client call site. In practice, these fall out of sync. A field renamed in the handler but not in the client type causes a silent runtime error. Over 17 domains with multiple RPCs each, the accumulation of type drift becomes a reliability problem.

Proto definitions are the single source of truth. The generated client stubs, server stubs, and OpenAPI specs are always in sync with the proto because they are regenerated together. The `proto-check.yml` CI workflow enforces this by failing if committed generated output doesn't match freshly generated output.

### 3. REST loses type safety; GraphQL adds complexity for fixed panels

GraphQL solves the over-fetching problem for flexible queries, which is valuable for user-driven dashboards where users construct their own queries. World Monitor's panels have fixed data requirements — each panel always needs exactly the same fields. The over-fetching problem does not apply, and the flexibility of GraphQL adds resolver complexity and caching difficulty without benefit. POST-based GraphQL queries cannot be cached by CDN edge nodes without custom cache key configuration.

### 4. tRPC is Node.js only

tRPC provides excellent TypeScript-to-TypeScript type safety without a schema language. However, tRPC is designed for Node.js environments and uses Node.js APIs that are not available in Vercel's V8 Edge runtime. Edge Functions are critical for low-latency global response times — moving domain APIs to Node.js serverless functions adds cold-start latency and loses the edge distribution benefit.

### 5. Sebuf provides HTTP semantics: CDN caching, ETag, standard auth

Because Sebuf endpoints use standard HTTP, they are cacheable with standard `Cache-Control` and `CDN-Cache-Control` headers. Cloudflare (when enabled) can serve cached responses from edge nodes, and the `ETag`/`If-None-Match` mechanism ensures clients skip payload transfer when data is unchanged.

Standard HTTP also means standard authentication mechanisms (bearer tokens, API key headers) work without protocol-specific middleware.

---

## Consequences

### Positive

- Proto definitions are the authoritative API contract. Frontend, backend, and documentation are generated from a single source.
- Generated client stubs give TypeScript callers compile-time type checking on request construction and response access.
- HTTP semantics enable CDN caching and ETag-based conditional requests that reduce bandwidth for polling clients.
- OpenAPI v3 specs (generated to `docs/api/`) provide standard documentation for external consumers.
- Edge Function compatible: no Node.js dependencies in the generated server stubs.

### Negative

- Custom framework to maintain. If sebuf stops being maintained, the team must either fork it or migrate to an alternative.
- Code generation step required. Contributors must install Go, buf CLI, and sebuf plugins before modifying proto files. First-time setup is more involved than a pure Node.js project.
- CI must verify generated code freshness (`proto-check.yml`). If this check is disabled or skipped, generated stubs can drift from proto definitions.
- Contributors need familiarity with Protocol Buffers syntax, which is not universally known.

---

## Rejected alternatives

### tRPC

tRPC would have provided excellent end-to-end type safety with less tooling overhead (no Go, no proto syntax). The blocking constraint was Vercel Edge Function compatibility. tRPC relies on Node.js APIs that are not available in the V8 isolate runtime. Deploying domain handlers as standard Node.js serverless functions (rather than Edge Functions) would have addressed this, but adds cold-start latency and loses the edge distribution advantage that keeps dashboard load times fast globally.

### gRPC-Web

gRPC-Web is the canonical protobuf-over-browser solution. The blocking constraint was the Envoy proxy requirement. Running Envoy as a sidecar on Railway was considered, but it would add a network hop for every API request (browser → Vercel → Railway Envoy → gRPC handler → Railway), compared to the current path (browser → Vercel Edge Function → Redis). The additional latency and operational complexity were not justified by the type-safety benefit, which Sebuf provides equally.

### Hand-written REST with OpenAPI

The primary concern was long-term type drift across 17 domains. Early in development, hand-written types and manual OpenAPI maintenance were used. By the time the third domain was added, the TypeScript interfaces and the actual response shapes had already diverged in two places. The pattern does not scale to 17 domains maintained by multiple contributors.
