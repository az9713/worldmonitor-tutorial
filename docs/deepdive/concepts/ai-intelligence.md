# AI intelligence

World Monitor's AI layer turns raw data streams into actionable intelligence by combining on-device ML models running in browser web workers with cloud and local LLMs — no API key is required to get started, and all intelligence features can run fully offline with a local model.

---

## Three AI tiers

The system is layered so that each tier handles what it does most efficiently. Tiers compose: browser ML pre-processes and clusters data, then cloud or local LLMs synthesize cluster output into readable intelligence.

### Tier 1 — Browser ML (no API key, always available)

Models run entirely in the browser via [Transformers.js](https://huggingface.co/docs/transformers.js) using ONNX Runtime. Inference runs inside a dedicated web worker (`ml.worker.ts`) so the main UI thread is never blocked.

Models loaded:

| Model | Task |
|-------|------|
| MiniLM-L6 | Sentence embeddings for semantic similarity |
| Sentiment classifier | Positive / negative / neutral classification per headline |
| Summarization model | Abstractive summarization of short text clusters |
| NER model | Named-entity recognition (persons, orgs, locations) |

A secondary worker, `analysis.worker.ts`, handles news clustering via Jaccard similarity and cross-domain signal correlation. It receives pre-computed embeddings from `ml.worker.ts` and groups related headlines into clusters without any LLM call.

Embedding vectors are persisted in an IndexedDB-backed vector store (`vector-db.ts`). This enables semantic recall across sessions — for example, surfacing events from three months ago that are semantically similar to a current breaking story.

### Tier 2 — Cloud LLM (Groq and OpenRouter)

Cloud LLMs handle tasks that require language generation: intelligence briefs, country assessments, and natural-language summaries of correlated signals. Both providers offer free tiers:

| Provider | Free tier | Configuration |
|----------|-----------|---------------|
| Groq | 14,400 requests/day | `GROQ_API_KEY` |
| OpenRouter | 50 requests/day | `OPENROUTER_API_KEY` |

Groq is tried first by default. OpenRouter is the fallback. Set both keys to maximize uptime on the free tiers.

### Tier 3 — Local LLM (fully private, zero cost)

Any OpenAI-compatible endpoint can substitute for Groq/OpenRouter. This includes Ollama running on localhost, a self-hosted vLLM instance, or any other compatible inference server. No data leaves the machine.

```bash
LLM_API_URL=http://localhost:11434/v1/chat/completions
LLM_MODEL=llama3.2
LLM_API_KEY=ollama   # Ollama ignores this; set it anyway for compatibility
```

When these variables are set, all LLM-dependent intelligence features route to the local endpoint instead of Groq/OpenRouter.

---

## AI use cases

| Feature | What it does | Tier |
|---------|-------------|------|
| News clustering | Groups related headlines by Jaccard similarity of token sets | Browser (`analysis.worker.ts`) |
| Headline sentiment | Classifies each story as positive, negative, or neutral | Browser (`ml.worker.ts`) |
| Semantic search | Finds past events semantically similar to a current event | Browser (`vector-db.ts`) |
| Intelligence brief | Synthesizes a headline cluster into a 2–3 sentence summary | Cloud / local LLM |
| Cross-stream correlation | Detects when military, economic, and disaster signals converge in the same region | Browser + cloud/local LLM |
| Country Intelligence Index (CII) | Composite risk assessment across 12 signal categories | Cloud / local LLM |
| Breaking news detection | Flags escalation spikes and anomalous signal bursts | Browser (`analysis.worker.ts`) |

### Cross-stream correlation

The correlation engine monitors signals across domains simultaneously. When military activity, economic indicators, and a natural disaster or disease outbreak all spike in the same geographic region within a configurable time window, the system flags a potential convergence and queues an LLM synthesis request. The LLM receives the correlated signals as structured context and returns a natural-language assessment of whether the convergence is coincidental or indicative of a developing situation.

### Country Intelligence Index

The CII aggregates 12 signal categories (conflict intensity, cyber activity, economic stress, disease burden, environmental hazards, and others) into a composite risk score per country. Scores feed the CII instability choropleth layer on the flat map. Country intelligence briefs request a deeper LLM assessment on demand, citing the specific signals driving the score.

---

## LLM routing configuration

Provider priority and per-task model overrides are controlled through environment variables.

### Provider order

```bash
# Comma-separated list of provider names in priority order
FORECAST_LLM_PROVIDER_ORDER=groq,openrouter
```

The system tries each provider left to right. On quota exhaustion or error it advances to the next. If all providers fail, the intelligence feature degrades gracefully — the UI shows the raw cluster without an LLM summary.

### Task-specific overrides

Some tasks are more demanding than others. Combined-stage analysis (correlating signals across multiple domains) and critical-signal alerts can use different models than routine summarization.

| Variable | Purpose |
|----------|---------|
| `FORECAST_LLM_COMBINED_PROVIDER_ORDER` | Provider order for combined-stage correlation tasks |
| `FORECAST_LLM_COMBINED_MODEL_OPENROUTER` | OpenRouter model ID to use for combined-stage tasks |
| `FORECAST_LLM_CRITICAL_PROVIDER_ORDER` | Provider order when a critical escalation signal is detected |
| `FORECAST_LLM_CRITICAL_MODEL_OPENROUTER` | OpenRouter model ID for critical-signal analysis |

If these variables are unset, `FORECAST_LLM_PROVIDER_ORDER` applies to all tasks.

---

## Running fully local (zero API keys)

All intelligence features work without any cloud API keys when Ollama is running locally.

```bash
# 1. Install Ollama and pull a model
ollama pull llama3.2

# 2. Configure World Monitor to use the local endpoint
LLM_API_URL=http://localhost:11434/v1/chat/completions
LLM_MODEL=llama3.2
LLM_API_KEY=ollama
```

Browser ML (Tier 1) runs regardless — no configuration needed. With the local LLM configured, intelligence briefs, country assessments, and correlation summaries all generate on-device. No data is sent to Groq, OpenRouter, or any external service.

> **Tip:** Larger models produce better intelligence briefs but have higher latency. `llama3.2` (3B) is fast enough for interactive use. `llama3.1:8b` or `mistral:7b` produce noticeably better assessments for country intelligence briefs where depth matters more than speed.

---

## Web worker architecture

All ML inference and signal analysis runs in web workers, never on the main thread. This keeps the map, UI animations, and user interactions responsive even when a 300MB ONNX model is processing a batch of 200 headlines.

### Worker communication

Workers communicate with the main thread via `postMessage`. Each worker defines a message protocol:

- Main thread sends a request message with a `type` discriminator and payload
- Worker responds with a result message carrying the same `type` and the computed output

```ts
// Main thread → ml.worker.ts
worker.postMessage({ type: 'embed', texts: ['Explosion reported...', 'Ceasefire declared...'] });

// ml.worker.ts → main thread
self.postMessage({ type: 'embed', vectors: [[0.12, -0.34, ...], [0.56, 0.78, ...]] });
```

Because workers have no access to the DOM, all rendering decisions (color, icon, severity badge) happen back on the main thread after the worker returns results.

---

## Vector store and semantic recall

`vector-db.ts` wraps IndexedDB with a simple vector similarity API. Each indexed record stores:

- The original headline text
- Its MiniLM-L6 embedding vector (384 dimensions)
- Metadata: timestamp, source, geographic bounding box, entity mentions

On a new event, the system computes its embedding and queries the vector store for the nearest neighbors by cosine similarity. Matches above a configurable threshold surface as "similar past events" in the intelligence panel.

This gives World Monitor a persistent memory across sessions. A civil unrest event today can be automatically linked to a protest cluster from three months ago in the same city, even if the two headlines share no exact words — only semantic meaning.

> **Note:** IndexedDB storage is per-browser-origin and persists until the user clears site data. The vector store automatically evicts records older than a configurable retention window (default: 90 days) to bound storage usage.
