# Run a local LLM

Use a locally-running language model for all AI features in World Monitor — intelligence briefs, event summaries, country risk assessments — without sending data to any cloud service.

## Why use a local LLM

- **Privacy:** event data and queries never leave your machine or network.
- **No rate limits:** cloud providers (Groq, OpenRouter) enforce daily quotas. A local model has none.
- **Offline operation:** the AI features work in air-gapped environments with no internet access.
- **Cost:** no API fees regardless of usage volume.

The trade-off is local compute. A 3B parameter model runs comfortably on 8 GB of RAM; 7B models need 16 GB. Response quality improves with model size.

## Prerequisites

| Requirement | Minimum | Recommended |
|---|---|---|
| RAM | 8 GB | 16 GB |
| Disk space | 5 GB free | 10 GB free |
| Ollama | Installed | Installed |

Ollama runs on macOS, Windows, and Linux. Download it from [ollama.ai](https://ollama.ai).

## Setting up Ollama

### Step 1: Install Ollama

Download and run the installer for your platform from [ollama.ai](https://ollama.ai):

- **macOS:** download the `.dmg`, drag to Applications, and launch.
- **Windows:** run the `.exe` installer.
- **Linux:** run the official install script:
  ```bash
  curl -fsSL https://ollama.ai/install.sh | sh
  ```

Verify the installation:

```bash
ollama --version
```

### Step 2: Pull a model

Choose a model based on your available RAM:

| Model | Size on disk | RAM needed | Quality | Pull command |
|---|---|---|---|---|
| `llama3.2` | 3.8 GB | 8 GB | Good | `ollama pull llama3.2` |
| `mistral` | 4.1 GB | 8 GB | Good | `ollama pull mistral` |
| `llama3.1:8b` | 4.7 GB | 8 GB | Better | `ollama pull llama3.1:8b` |
| `gemma2:9b` | 5.5 GB | 16 GB | Best for intelligence tasks | `ollama pull gemma2:9b` |

For most users starting out, `llama3.2` is the right choice:

```bash
ollama pull llama3.2
```

Expected output:

```
pulling manifest
pulling 966de95ca8a6... 100% 3.8 GB
pulling 1b1c3a3f36b0...  100%   44 B
verifying sha256 digest
writing manifest
success
```

### Step 3: Start the Ollama server

```bash
ollama serve
```

Ollama listens on `http://localhost:11434` by default. Leave this terminal open, or run Ollama as a background service (the macOS and Windows installers configure this automatically).

Verify it is responding:

```bash
curl http://localhost:11434/v1/models
```

Expected output (truncated):

```json
{
  "object": "list",
  "data": [
    { "id": "llama3.2:latest", "object": "model" }
  ]
}
```

### Step 4: Configure World Monitor to use the local model

**For local development**, add these lines to `.env.local`:

```bash
LLM_API_URL=http://localhost:11434/v1/chat/completions
LLM_MODEL=llama3.2
LLM_API_KEY=ollama
```

`LLM_API_KEY=ollama` is a required placeholder — Ollama does not check the key value, but the application requires the variable to be set.

### Step 5: Restart the development server

```bash
npm run dev
```

AI summaries in the dashboard now use your local model.

## Using other OpenAI-compatible endpoints

Any server that implements the OpenAI `/v1/chat/completions` API works as a drop-in replacement. Set the same three variables, adjusting the URL and model name for your server:

**LM Studio** (default port 1234):

```bash
LLM_API_URL=http://localhost:1234/v1/chat/completions
LLM_MODEL=your-loaded-model-name
LLM_API_KEY=lm-studio
```

**llama.cpp server** (default port 8080):

```bash
LLM_API_URL=http://localhost:8080/v1/chat/completions
LLM_MODEL=local
LLM_API_KEY=none
```

**vLLM** (default port 8000):

```bash
LLM_API_URL=http://localhost:8000/v1/chat/completions
LLM_MODEL=mistralai/Mistral-7B-Instruct-v0.2
LLM_API_KEY=your-vllm-token
```

The model name must match whatever the server reports when you call its `/v1/models` endpoint.

## For Docker deployments

Containers run in an isolated network and cannot reach `localhost` on the host directly. Use `host.docker.internal` as the hostname and add `extra_hosts` to resolve it.

In `docker-compose.override.yml`:

```yaml
services:
  worldmonitor:
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      LLM_API_URL: "http://host.docker.internal:11434/v1/chat/completions"
      LLM_MODEL: "llama3.2"
      LLM_API_KEY: "ollama"
```

> **Note:** `host-gateway` is a special Docker value that resolves to the host machine's IP on the Docker bridge network. It is supported on Docker Engine 20.10+ on Linux. On macOS and Windows, `host.docker.internal` resolves automatically without needing `extra_hosts`.

Apply the change:

```bash
docker compose up -d
```

## For Vercel deployments

Set the three LLM variables in your Vercel project's environment variables (Settings → Environment Variables):

| Variable | Value |
|---|---|
| `LLM_API_URL` | The public URL of your LLM server |
| `LLM_MODEL` | Model identifier |
| `LLM_API_KEY` | API key or placeholder |

> **Warning:** Vercel edge functions run in a serverless cloud environment. They cannot reach a model running on your local machine. For Vercel deployments, your LLM server must have a publicly reachable HTTPS URL (for example, running on a VPS or using an Ollama tunnel).

## Verification

After restarting, open the dashboard and click any event marker on the map. The detail panel should show an AI-generated summary. The footer of the summary panel displays the model source. When a local model is active, it reads:

```
AI summary powered by llama3.2 (local)
```

If it reads "powered by Groq" or "powered by OpenRouter", the local LLM environment variables are not being picked up. Double-check your `.env.local` or override file.

## Troubleshooting

| Issue | Fix |
|---|---|
| AI summaries are missing entirely | Check that `LLM_API_URL` is reachable: `curl http://localhost:11434/v1/models`. If the curl fails, run `ollama serve`. |
| Summaries still show Groq as source | The env var is not loaded. Confirm `.env.local` exists in the project root and restart the dev server. |
| Slow responses (30+ seconds) | Switch to a smaller model. Replace `llama3.2` with `llama3.2:1b` (`ollama pull llama3.2:1b`, 1.3 GB, runs on 4 GB RAM). |
| Docker container cannot reach Ollama | Add `extra_hosts: ["host.docker.internal:host-gateway"]` to the `worldmonitor` service in your override file. |
| "connection refused" from Docker | Confirm Ollama is running on the host: `curl http://localhost:11434/v1/models`. |
| Model not found error | The `LLM_MODEL` value doesn't match a pulled model. List pulled models with `ollama list`. |
| Out-of-memory crash | The model requires more RAM than is available. Use `llama3.2` (8 GB) or `llama3.2:1b` (4 GB). |
