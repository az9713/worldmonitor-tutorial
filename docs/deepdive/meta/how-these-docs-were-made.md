# How these docs were made

This document explains the process used to produce the World Monitor documentation set: what was read, what was found, how the information architecture was designed, and what needs to stay in sync as the codebase evolves.

## The audit process

Four source files were read at the start of the audit: `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`, and `SELF_HOSTING.md`. A fifth file, `.env.example`, was referenced in the task brief for its environment variable inventory; the `SELF_HOSTING.md` docker-compose override block served as the practical equivalent since it enumerates all meaningful API keys with source URLs and free-tier notes.

What the audit found:

- **`README.md`** — a strong project overview, tech stack table, quick-start block, and feature list. Good as a repository landing page; not structured for onboarding a new user who wants to understand the system before touching code.
- **`ARCHITECTURE.md`** — the most detailed single document in the repo. Covers system overview, deployment topology, frontend architecture, API layer, proto/RPC contract system, data pipeline, desktop architecture, and security model with source-file cross-references throughout. Well-maintained (last-verified date and ownership rule at the top). Missing: a glossary, end-user mental model, and any explanation of the variant system for someone unfamiliar with the project.
- **`CONTRIBUTING.md`** — covers development setup, PR process, Sebuf/RPC workflow, adding data sources, and coding standards. Useful for contributors but assumes familiarity with the platform. Missing: onboarding narrative and a conceptual glossary.
- **`SELF_HOSTING.md`** — covers Docker/Podman setup, quick-start steps, API key injection via override file, and seed script invocation. Practical and specific. Missing: explanation of what the seed scripts do, what Railway is for, or how the three-tier cache works.

The gap analysis was clear: individual documents were good but scattered, there was no unified information architecture, no end-user onboarding path, and no glossary. Users arriving at the project for the first time had no single entry point that oriented them before pushing them into the technical details.

## Audience identification

Four distinct audiences were identified, each with different goals and entry points.

| Audience | Goal | Entry point |
|----------|------|------------|
| End users and analysts | Use the dashboard to monitor global events | Overview → key concepts → no code required |
| Self-hosters | Deploy the full stack on their own infrastructure | Getting started → self-hosting guide → env vars reference |
| Contributors | Add features, data sources, panels, map layers, or API endpoints | Architecture → guides → contributing → reference |
| Operators | Configure, monitor, and maintain a running deployment | Health endpoints → seed scripts → troubleshooting → deployment reference |

These audiences share some material but need different entry sequences. A self-hoster doesn't need to understand the Panel base class before running `docker compose up`; a contributor absolutely does before writing a new panel. The documentation structure was designed so each audience can find their path immediately from the index without reading material intended for another audience.

## Information architecture decisions

A multi-component platform IA was chosen — the same pattern used by Stripe, Vercel, and Linear — rather than a monolithic single-page wiki or a flat folder of topic pages. The rationale: World Monitor is not a library with a single API surface. It is a platform with multiple deployment modes, multiple audience types, multiple subsystems, and a CLI + GUI + web + desktop surface area. Flat wikis work for narrow tools; they fragment at this scale.

The resulting structure spans 23 files across 7 sections:

| Section | Files | Primary audience |
|---------|-------|-----------------|
| Overview | 2 | All audiences — establishes the mental model first |
| Getting started | 4 | End users, self-hosters — gets them running fast |
| Concepts | 5 | Contributors, operators — deep dives into subsystems |
| Guides | 5 | Contributors — step-by-step task walkthroughs |
| Reference | 4 | All technical audiences — authoritative lookup tables |
| Architecture | 2 | Contributors, operators — system design and topology |
| Troubleshooting | 1 | All audiences — diagnosis and fixes |

The overview section is placed first intentionally. Every audience benefits from a shared mental model before branching into their specific path. Key concepts is the second file because the rest of the documentation uses those terms freely; defining them once and linking back avoids repetition and inconsistency.

Relative links are used throughout (e.g., `../concepts/variant-system.md`) rather than absolute URLs, so the docs work in any hosting context — GitHub, Mintlify, a local clone, or a self-hosted docs site — without modification.

## Parallelisation strategy

Writing 23 documentation files sequentially would take disproportionate time and risk inconsistency between sections written hours apart. Instead, the work was divided across 6 agent groups that wrote concurrently, with dependencies resolved before parallel dispatch.

| Group | Files | Dependency |
|-------|-------|-----------|
| Group 1 | `index.md`, `overview/what-is-worldmonitor.md`, `overview/key-concepts.md`, `meta/how-these-docs-were-made.md` | None — written first to establish shared vocabulary |
| Group 2 | `getting-started/quickstart.md`, `getting-started/self-hosting.md`, `getting-started/desktop-app.md`, `getting-started/first-panel.md` | Depends on overview section for mental model |
| Group 3 | `concepts/variant-system.md`, `concepts/cache-tiers.md`, `concepts/smart-poll-loop.md` | Depends on key concepts glossary |
| Group 4 | `concepts/desktop-runtime.md`, `concepts/proto-rpc.md` | Depends on key concepts glossary |
| Group 5 | `guides/adding-a-panel.md`, `guides/adding-a-data-source.md`, `guides/adding-a-map-layer.md`, `guides/adding-an-api-endpoint.md`, `guides/configuring-variants.md` | Depends on concepts section |
| Group 6 | `reference/env-vars.md`, `reference/api-endpoints.md`, `architecture/system-overview.md`, `troubleshooting/common-errors.md` | Depends on architecture knowledge from ARCHITECTURE.md |

Groups 2–6 can run fully in parallel once Group 1 is committed. Within groups, files can also be parallelised. This structure delivers the full documentation set in three sequential rounds rather than 23 sequential writes.

## Style choices

The documentation style follows conventions from Stripe, Google, and Vercel developer docs, selected because they consistently score highest on comprehension benchmarks and user satisfaction surveys for technical documentation.

The core rules applied:

- **Lead with the answer**: every section opens with its conclusion. Readers scanning for a specific fact do not have to read introductory prose.
- **No stubs or placeholders**: every file is complete at time of writing. Partial documentation is worse than no documentation for a new user — it creates false confidence that something has been explained.
- **Tables over prose for structured data**: any information with two or more attributes is presented as a table. The cache tiers, deployment topology, variant audience mapping, and environment variable inventory are all tables.
- **Real, specific examples**: every concept definition ends with a concrete example using actual file names, endpoint paths, or data values from the codebase — not `<placeholder>` strings.
- **Fenced code blocks with language tags**: every command is in a `bash` block; every JSON snippet is in a `json` block. This enables syntax highlighting in all rendering contexts.
- **Callouts used sparingly**: `> **Warning:**` and `> **Note:**` are reserved for genuinely important caveats. Overusing callouts trains readers to ignore them.

## Quick wins emphasis

Every guide section is structured to deliver a working result within the first five minutes. The quickstart guide targets a complete local stack in under 15 minutes from a fresh clone. The self-hosting guide targets a running Docker deployment in under 20 minutes.

The onboarding sequence was deliberately designed to build the mental model before touching code. A user who reads overview → key concepts before running `npm install` will understand why `startSmartPollLoop()` is called and what `getHydratedData()` returns — which means their first debugging session, if any, will take minutes rather than hours of spelunking.

Guides include expected output snippets so users can verify they are on the right path at each step. Where a command's output is too long to include verbatim, the key indicator line is shown with context.

## What to maintain

These files need to be updated when specific parts of the codebase change. Treating this as living documentation rather than a snapshot requires explicit ownership rules.

| File | Update when |
|------|------------|
| `reference/env-vars.md` | `.env.example` or `docker-compose.yml` environment section changes — add, remove, or rename any variable |
| `reference/api-endpoints.md` | Any `proto/` service definition changes (`buf generate` output changes), or any new file added to `api/` |
| `architecture/system-overview.md` | Deployment topology changes: new service added, Railway → alternative migration, Redis provider swap, new Tauri platform target |
| `concepts/cache-tiers.md` | `server/gateway.ts` cache tier definitions change (new tier, renamed tier, s-maxage values change) |
| `overview/key-concepts.md` | Any new architectural primitive introduced that is used across more than two other docs |
| `getting-started/self-hosting.md` | `SELF_HOSTING.md` or `docker-compose.yml` changes |
| `overview/what-is-worldmonitor.md` | A new variant is added or an existing variant is retired |

The `ARCHITECTURE.md` file at the repo root already has a "Last verified" date and an ownership rule ("When deployment topology, API surface, desktop runtime, or bootstrap keys change, this document must be updated in the same PR"). The same discipline should apply to the files in this docs folder. The simplest enforcement mechanism is a PR checklist item: "If you changed X, did you update the corresponding docs file?"
