# ADR 001: Vanilla TypeScript with custom panel rendering

**Status**: Accepted

**Date**: 2024-Q1

**Deciders**: Core team

---

## Context

World Monitor is a real-time global intelligence dashboard with:

- 86+ panel classes, each rendering independently on its own data refresh schedule
- 45 map layers rendered via WebGL (deck.gl and globe.gl)
- Web Workers for ML inference (ONNX models), vector similarity search, sentiment analysis, and text summarization
- Continuous data updates: dozens of feeds refreshing every 30–300 seconds
- A dual-map system (flat DeckGL and 3D globe) that must update without re-mounting

We evaluated the following options for the frontend rendering model:

| Option | Key characteristic |
|---|---|
| React | Virtual DOM, component tree, hooks ecosystem |
| Vue 3 | Composition API, reactive system, SFC |
| Svelte | Compile-time reactivity, no runtime overhead |
| Vanilla TypeScript | Direct DOM manipulation, explicit update control |

---

## Decision

Vanilla TypeScript with a custom `Panel` base class and `setContent(html)` rendering pattern with event delegation.

All panels extend `Panel`. Data updates call `this.setContent(html)` which is debounced at 150ms to absorb burst updates. All event listeners attach to the stable `this.content` container element using event delegation, so the element never needs to be removed and re-added.

State shared across panels lives in `AppContext`, a single mutable object with explicit per-panel subscriptions.

---

## Rationale

### 1. Direct DOM control eliminates vDOM overhead for high-frequency updates

React's virtual DOM diffing adds overhead that is unnecessary when updates are driven by external data at known intervals rather than user interactions. For a panel receiving new data every 30 seconds, the vDOM diff adds latency and CPU cost for zero benefit — the entire panel content changes, so there is nothing to diff.

The `setContent` debounce at 150ms handles the case where multiple data sources update the same panel in a burst. Without debouncing, each intermediate state would trigger a render. With debouncing, only the final state renders.

### 2. Eighty-six panels on independent schedules cause excessive re-renders in React

In a React application with a shared data store, a state update to any key triggers re-evaluation of every component that subscribes to that store — even components that don't use the updated key, unless every component is carefully memoized. With 86 panels refreshing on different schedules, the re-render surface is enormous.

Explicit subscriptions per panel (each panel subscribes only to the `AppContext` keys it uses) means a market data update triggers only the finance-related panels, not the aviation or conflict panels.

### 3. Web Worker communication has no framework boundary

Web Workers communicate via `postMessage` with structured-clone serialized data. There is no React component hierarchy, no hook lifecycle, and no reactive dependency graph that spans the Worker boundary. Vanilla TypeScript with explicit message handlers is a natural fit. Framework abstractions add indirection without benefit here.

### 4. Smaller bundle, no framework runtime

No framework runtime means the initial JS bundle is smaller. For a dashboard that loads on potentially slow connections in field conditions, every kilobyte removed from the critical path has value.

### 5. `setContent` debouncing handles burst updates cleanly

Some events (e.g., a batch of ACLED conflict events arriving at once) cause multiple panels to receive updates within milliseconds of each other. The 150ms debounce on `setContent` ensures these bursts produce a single DOM update per panel rather than a series of intermediate renders that the user never sees.

---

## Consequences

### Positive

- Predictable performance characteristics: DOM updates happen when explicitly called, not as a side effect of reactive graph propagation.
- No framework version lock-in or upgrade treadmill.
- Worker communication is straightforward — no abstraction layer between the main thread and Worker threads.

### Negative

- No component ecosystem (no React hooks, no component libraries, no React DevTools profiling).
- Custom patterns must be maintained for: state management (`AppContext`), rendering (`setContent`), routing (`urlState.ts`), and component lifecycle.
- Higher discipline required to avoid memory leaks. Event delegation on `this.content` mitigates the most common source (adding listeners inside `setContent` calls), but the pattern requires that contributors understand why delegation is used.
- No hot module replacement for panel component state during development. Editing a panel class requires a full page reload to see changes.

---

## Rejected alternatives

### React

The primary concern was re-render cascades. A real-time dashboard with 86 panels and dozens of data feeds would require aggressive memoization (`React.memo`, `useMemo`, `useCallback`) on nearly every component to prevent unnecessary re-renders. This memoization is fragile — a missed dependency array or an inadvertent object identity change can silently break optimizations. The operational risk of subtle performance regressions during fast iteration outweighed the ecosystem benefits.

vDOM diffing also adds latency for full-content panel updates. When a panel replaces its entire content (the common case for data-driven panels), React diffs the old and new virtual trees before committing to the DOM — work that produces no benefit.

### Vue 3

Vue's reactivity system is more granular than React's and composition API is cleaner than hooks for this use case. However, the same fundamental issue applies: a reactive system that spans 86 panels and dozens of shared data keys creates a large dependency graph. Fine-grained reactivity helps but does not eliminate the overhead of tracking which panels depend on which data keys.

### Svelte

Svelte's compile-time reactivity is appealing because it eliminates the runtime overhead of a reactive framework. The compiler generates update functions that patch the DOM directly. This is closer in philosophy to the chosen approach.

The deciding factor against Svelte was the lack of fine-grained update control for Worker-driven data. Svelte's component model works well when reactivity flows from stores, but the Workers in World Monitor send typed messages that need to update specific parts of specific panels without triggering full component re-renders. Implementing this cleanly in Svelte would have required escape hatches that effectively replicate the manual DOM update pattern of the chosen approach.
