# Prerequisites

Everything you need before running World Monitor — and a short list of what you explicitly do not need.

---

## Running the app locally (web dev)

| Tool | Minimum version | Check | Install |
|------|----------------|-------|---------|
| Node.js | 22.x | `node --version` | [nodejs.org](https://nodejs.org) |
| npm | 10.x (ships with Node 22) | `npm --version` | Bundled with Node.js |
| Git | Any recent | `git --version` | [git-scm.com](https://git-scm.com) |

Verify all three before continuing:

```bash
node --version
```

```
v22.11.0
```

```bash
npm --version
```

```
10.9.2
```

```bash
git --version
```

```
git version 2.47.1
```

> **Warning:** Node.js 18 and 20 are not supported. The app uses Node 22 APIs. If `node --version` returns anything below `v22`, install a newer release from [nodejs.org](https://nodejs.org) or use a version manager like [nvm](https://github.com/nvm-sh/nvm) (`nvm install 22 && nvm use 22`).

---

## Docker deployment (self-hosting)

If you want to run the full stack — including the backend seed scripts and Redis cache — use Docker Compose instead of the bare `npm run dev` path.

| Tool | Minimum version | Check |
|------|----------------|-------|
| Docker **or** Podman (rootless OK) | Docker 24+ / Podman 4+ | `docker --version` |
| Docker Compose | v2 (the `compose` subcommand, not the legacy `docker-compose` binary) | `docker compose version` |

```bash
docker --version
```

```
Docker version 27.3.1, build ce12230
```

```bash
docker compose version
```

```
Docker Compose version v2.30.3
```

> **Note:** Podman with the `podman-compose` or Docker-compatible socket works fine. Rootless mode is supported — no `sudo` required.

---

## Contributing (building protobuf stubs only)

You only need Go if you are regenerating the protobuf/gRPC stubs via `make install-buf` or `make install-plugins`. Regular development — running the app, adding panels, writing tests — does not require Go.

| Tool | Minimum version | Check | Install |
|------|----------------|-------|---------|
| Go | 1.21+ | `go version` | [go.dev/dl](https://go.dev/dl) |

```bash
go version
```

```
go version go1.22.5 linux/amd64
```

---

## What you do NOT need

- **No API keys** — the app runs on public data (earthquakes, weather, news) without any credentials. API keys unlock additional feeds but are never required to start the server.
- **No Rust or Cargo** — only needed if you are building the Tauri desktop app from source. Download the pre-built desktop app at [worldmonitor.app](https://worldmonitor.app) instead.
- **No database setup** — Redis is used internally and is managed automatically by Docker Compose. There is nothing to initialise for local dev.
- **No cloud account** — everything runs locally on your machine.

---

## Optional tools that improve the experience

### Ollama (local AI, no API key needed)

Ollama runs large language models on your own hardware. When running, World Monitor uses it for AI summaries without sending data to any cloud service.

```bash
ollama serve
```

Download from [ollama.com](https://ollama.com). Any model works; `llama3.2` is a good default:

```bash
ollama pull llama3.2
```

### Groq API key (free tier)

Groq provides a free API key with 14,400 requests per day — enough for continuous use during development. Sign up at [console.groq.com](https://console.groq.com).

Once you have a key, add it to `.env.local` (copied from `.env.example`):

```bash
cp .env.example .env.local
# Then open .env.local and set GROQ_API_KEY=your_key_here
```

See [guides/configure-api-keys.md](../guides/configure-api-keys.md) for a complete list of supported keys and their free tiers.
