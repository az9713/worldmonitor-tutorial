# Common issues

Symptom-first troubleshooting guide for World Monitor. Each entry gives the symptom, the most likely cause, and the exact fix.

For environment variable reference, see [environment-variables.md](../reference/environment-variables.md). For Docker-specific setup, see [SELF_HOSTING.md](../../SELF_HOSTING.md).

---

## 1. Development setup issues

### `npm install` fails with peer dependency errors

**Symptom**: `npm install` exits with `ERESOLVE` or peer dependency conflict errors.

**Cause**: Node.js version is older than 22, or npm version is incompatible.

**Fix**:

```bash
node --version   # must be 22.x or newer
npm --version    # 10.x or newer recommended
```

If Node.js is older than 22, install it via [nodejs.org](https://nodejs.org) or a version manager (nvm, fnm). Then retry:

```bash
npm install
```

---

### Port 5173 already in use

**Symptom**: `npm run dev` fails immediately with `Error: listen EADDRINUSE: address already in use :::5173`.

**Cause**: A previous Vite dev server process did not terminate cleanly, or another process is using port 5173.

**Fix**:

```bash
# Kill whatever is on port 5173
lsof -ti:5173 | xargs kill
npm run dev
```

On Windows (PowerShell):

```powershell
Get-Process -Id (Get-NetTCPConnection -LocalPort 5173).OwningProcess | Stop-Process
npm run dev
```

---

### TypeScript errors in `src/generated/`

**Symptom**: `tsc` reports errors inside `src/generated/client/` or `src/generated/server/`. Files reference types that don't exist.

**Cause**: The generated TypeScript stubs are out of date relative to the current proto definitions. This happens after pulling changes that modify `.proto` files without running codegen.

**Fix**:

```bash
make generate
```

> **Warning:** Never edit files under `src/generated/` by hand. They are fully overwritten on every `make generate` run. Any manual edits will be lost.

---

### Proto stubs out of date (CI failure)

**Symptom**: The `proto-check.yml` CI workflow fails with a message indicating generated files don't match committed output.

**Cause**: A `.proto` file was modified and committed without regenerating the TypeScript stubs.

**Fix**:

```bash
make generate
git add src/generated/ docs/api/
git commit -m "chore: regenerate proto stubs"
```

Then push again. Make sure `buf` and the sebuf plugins are installed first:

```bash
make install-buf
make install-plugins
```

---

### `buf: command not found` when running `make generate`

**Symptom**: `make generate` or `make lint` fails with `buf: command not found`.

**Cause**: Go is not installed, or `$GOPATH/bin` is not in `PATH`.

**Fix**:

```bash
# Install Go if missing: https://go.dev/dl/
go version

# Install buf
make install-buf

# Add GOPATH/bin to PATH (add to your shell profile for persistence)
export PATH="$(go env GOPATH)/bin:$PATH"

# Verify
buf --version
```

---

### CORS error in development

**Symptom**: Browser console shows `CORS error` or `blocked by CORS policy` when the dev server calls an API endpoint.

**Cause**: A new API endpoint was added but the Vite dev server proxy in `vite.config.ts` does not yet include it.

**Fix**: Add the new endpoint path to the proxy configuration in `vite.config.ts`:

```typescript
// vite.config.ts
proxy: {
  '/api/your-new-endpoint': {
    target: 'http://localhost:3000',
    changeOrigin: true,
  }
}
```

Then restart the dev server.

---

## 2. Data and feeds issues

### Panel shows no data / spinner indefinitely

**Symptom**: A panel shows a loading spinner or "No data" state indefinitely after page load.

**Cause (most likely)**: The seed loop for this panel's data source has not run, or the required API key is missing.

**Fix**:

1. Check `GET /api/health` — look for the relevant key with status `EMPTY` or `STALE`.
2. Check that the required environment variable for this data source is set (see [environment-variables.md](../reference/environment-variables.md)).
3. If self-hosting, run the seeders:

```bash
./scripts/run-seeders.sh
```

4. If on Railway, check Railway logs for the seed service and restart if needed.

---

### Panel shows stale data

**Symptom**: A panel is showing data that is several hours old. The timestamp in the panel header is not updating.

**Cause**: The seed loop on Railway has stopped. The in-memory and Redis caches are serving the last known-good value, but it is not being refreshed.

**Fix**:

1. Check Railway logs for the seed service:

```
railway logs --service seed
```

2. Look for errors (API key expiry, upstream rate limits, network issues).
3. Restart the seed service in the Railway dashboard or via CLI:

```
railway restart --service seed
```

4. Verify recovery by watching `GET /api/health` — the affected key should transition from `STALE` to `OK` within 1–2 minutes.

---

### AI summaries not working

**Symptom**: AI intelligence summaries, forecasts, or the chat analyst return errors or empty responses.

**Cause (most likely)**: `GROQ_API_KEY` or `OPENROUTER_API_KEY` is not set, or one provider has hit its rate limit (Groq: 14,400/day; OpenRouter: 50/day free).

**Fix**:

1. Verify the keys are set in your deployment environment.
2. Check rate limit usage in the provider dashboards:
   - [console.groq.com](https://console.groq.com)
   - [openrouter.ai/activity](https://openrouter.ai/activity)
3. If the primary provider (Groq by default) is exhausted, confirm the fallback order is correct:

```bash
# Check FORECAST_LLM_PROVIDER_ORDER is set or defaults to groq,openrouter
echo $FORECAST_LLM_PROVIDER_ORDER
```

4. If both are exhausted, either wait for the daily reset or configure a self-hosted LLM via `LLM_API_URL`.

---

### ACLED conflict data missing or stale

**Symptom**: The conflict panel shows no data, or shows data that is more than 24 hours old.

**Cause**: ACLED tokens expire every 24 hours. If only `ACLED_ACCESS_TOKEN` is set (static token), it has expired.

**Fix**: Set `ACLED_EMAIL` and `ACLED_PASSWORD` for automatic token refresh:

```bash
ACLED_EMAIL=your@email.com
ACLED_PASSWORD=your-password
```

With these set, the seed script refreshes the token automatically before each fetch. The static `ACLED_ACCESS_TOKEN` can be left unset or used as an additional fallback.

---

### UCDP conflict data missing

**Symptom**: UCDP conflict events are missing or the seed script logs a 401 or 403 error.

**Cause**: `UCDP_ACCESS_TOKEN` is not set. UCDP required authentication starting in 2025.

**Fix**: Register at [ucdp.uu.se](https://ucdp.uu.se) to obtain a token, then set:

```bash
UCDP_ACCESS_TOKEN=your-token
```

---

### No vessel tracking data

**Symptom**: The maritime panel shows no vessels, or the AIS layer on the map is empty.

**Cause**: `AISSTREAM_API_KEY` is not set in one or both services. Both the main app and the AIS relay service need the key.

**Fix**: Set `AISSTREAM_API_KEY` in **both** environments:

- In the main Vercel/Node.js environment
- In the Railway AIS relay service (or the `ais-relay` Docker container)

Verify the relay is connected by checking its logs for `Connected to AISStream`.

---

### No wildfire data

**Symptom**: The satellite fires layer is empty.

**Cause**: `NASA_FIRMS_API_KEY` is not set.

**Fix**: Register for a free key at [firms.modaps.eosdis.nasa.gov](https://firms.modaps.eosdis.nasa.gov) and set:

```bash
NASA_FIRMS_API_KEY=your-key
```

---

### No internet outage data

**Symptom**: The internet outages panel is empty or shows an error.

**Cause**: `CLOUDFLARE_API_TOKEN` is not set, or the token does not have Cloudflare Radar access. Radar access is a paid feature.

**Fix**: This requires a paid Cloudflare account with Radar permissions. If you do not have this, the panel will remain empty — there is no free alternative for this data source.

---

### Redis connection refused

**Symptom**: Seed scripts fail with `ECONNREFUSED` or API responses log `Redis connection error`.

**Cause**: `UPSTASH_REDIS_REST_URL` points to an incorrect URL, the token is wrong, or the Redis service is not running.

**Fix**:

```bash
# Test the connection directly
curl -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN" \
  "$UPSTASH_REDIS_REST_URL/ping"
# Expected response: {"result":"PONG"}
```

If self-hosting, make sure the Docker stack is running before running seeders:

```bash
docker compose ps
# worldmonitor-redis-rest should be "Up"
```

---

## 3. Map issues

### Map tiles not loading

**Symptom**: The map shows a blank background or a "Tiles failed to load" error. No basemap is visible.

**Cause**: Either `VITE_PMTILES_URL` points to an unreachable file, or OpenFreeMap CDN (the fallback) is not reachable.

**Fix**:

1. If `VITE_PMTILES_URL` is set, verify the URL is reachable:

```bash
curl -I "$VITE_PMTILES_URL"
# Should return HTTP 200 or 206
```

2. If the URL is a private internal address, make sure `VITE_PMTILES_URL_PUBLIC` is also set to a CORS-accessible URL for the desktop app.

3. If you are relying on the OpenFreeMap CDN fallback, check that `https://tiles.openfreemap.org` is reachable from your network.

4. This variable is baked in at build time (`VITE_*`). Changes require a rebuild:

```bash
npm run build
```

---

### Map layers not appearing

**Symptom**: A specific map layer toggle is enabled but nothing appears on the map.

**Cause (most likely)**: The data feed for that layer has no data (check the panel for the same source), or the layer requires a premium subscription.

**Fix**:

1. Open the corresponding panel — if it also shows no data, the data feed is the issue (see [Panel shows no data](#panel-shows-no-data--spinner-indefinitely)).
2. Check `src/config/map-layer-definitions.ts` to verify the layer's `premium` flag — premium layers require a valid subscription.
3. Check the layer's `variant` filter — some layers only appear in specific variants (e.g., `finance`, `tech`). Verify `VITE_VARIANT` matches.

---

## 4. Docker / self-hosting issues

### Health check shows `0/55 OK`

**Symptom**: `GET /api/health` returns all keys as `EMPTY` or `STALE` immediately after starting the Docker stack.

**Cause**: Seeders have not run yet. Docker starts the application but does not auto-run seeders.

**Fix**:

```bash
./scripts/run-seeders.sh
```

Wait for the script to complete, then re-check `/api/health`.

---

### nginx won't start in Docker

**Symptom**: `docker logs worldmonitor` shows nginx configuration errors or the container exits immediately.

**Cause**: The `gettext` package (required for `envsubst` in the nginx entrypoint) is missing in a custom image build, or there is a configuration syntax error.

**Fix**: Check the full log output:

```bash
docker logs worldmonitor 2>&1 | head -50
```

If the error mentions `envsubst`, rebuild the image using the provided Dockerfile which includes `gettext`:

```bash
docker compose down
docker compose build --no-cache
docker compose up -d
```

---

### `npm ci` fails in Docker build with lockfile mismatch

**Symptom**: `docker build` fails during the `npm ci` step with `npm ERR! cipm can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync`.

**Cause**: `package-lock.json` is out of date relative to `package.json`, or was generated on a different Node.js version.

**Fix**: Regenerate the lockfile using the same Node.js version as the Dockerfile:

```bash
docker run --rm -v $(pwd):/app -w /app node:22-alpine npm install --package-lock-only
git add package-lock.json
git commit -m "chore: regenerate lockfile"
```

Then rebuild:

```bash
docker compose build --no-cache
```

---

### Seeder says "Missing UPSTASH_REDIS_REST_URL"

**Symptom**: Running `node scripts/seed-*.mjs` directly fails with an environment variable error.

**Cause**: The Docker stack is not running, so the Redis REST proxy is not available. Or the script was run without the environment variables that `run-seeders.sh` sets automatically.

**Fix**: Use the provided wrapper script, which auto-reads credentials from `docker-compose.override.yml`:

```bash
./scripts/run-seeders.sh
```

If you need to run seeders individually, set the variables manually:

```bash
export UPSTASH_REDIS_REST_URL=http://localhost:8079
export UPSTASH_REDIS_REST_TOKEN=wm-local-token
node scripts/seed-earthquakes.mjs
```

---

## 5. Desktop app issues

### Desktop sidecar not starting

**Symptom**: The desktop app loads but all data panels show errors. Help → Show Logs shows sidecar startup failures.

**Cause**: The Node.js sidecar process failed to start. Common causes: port conflict, missing environment variables, or the sidecar binary is missing from the app bundle.

**Fix**:

1. Open Help → Show Logs to see the full sidecar error.
2. Restart the app — Tauri will attempt to re-spawn the sidecar.
3. If the error mentions a port conflict, close any other processes that might be using the sidecar's port.
4. If the sidecar binary is missing, reinstall the app from a fresh download at [worldmonitor.app/download](https://worldmonitor.app/download).

---

### macOS Gatekeeper blocks app

**Symptom**: On macOS, opening the app shows "World Monitor cannot be opened because it is from an unidentified developer" or "World Monitor is damaged and can't be opened."

**Cause**: The app was downloaded via a browser and has a macOS quarantine attribute set, or Gatekeeper is requiring notarization.

**Fix**:

```bash
# Remove the quarantine attribute
xattr -d com.apple.quarantine /Applications/World\ Monitor.app

# Or allow via System Settings → Privacy & Security → Open Anyway
```

Official release builds are notarized. If you downloaded from GitHub Releases, this should not occur. If it does, verify the download is complete and not corrupted.

---

### Desktop app shows keyring error

**Symptom**: Help → Show Logs shows `keyring error: no suitable keyring found` (Linux) or similar.

**Cause**: On Linux, no keyring backend is available. The Tauri keyring integration requires libsecret or a compatible provider.

**Fix** (Linux):

```bash
# Install libsecret
sudo apt install libsecret-1-0      # Debian/Ubuntu
sudo dnf install libsecret          # Fedora

# Ensure a keyring daemon is running (GNOME Keyring or KWallet)
# For headless/server environments, use the environment variable fallback:
export WORLDMONITOR_VALID_KEYS=wm_your_key_here
```

---

## 6. CI/CD issues

### Edge function import error in CI

**Symptom**: CI fails with an error like `Cannot import from '../src/' in an Edge Function` or the `tests/edge-functions.test.mjs` test fails.

**Cause**: A new or modified edge function in `api/` imports from `../src/` or `../server/`. Edge Functions run in a V8 isolate and cannot import from these directories — all dependencies must be bundled inline.

**Fix**: Move shared logic into `api/_helpers.js` or inline it directly in the edge function. Remove the cross-directory import.

Run the check locally before pushing:

```bash
node tests/edge-functions.test.mjs
```

---

### Build desktop fails in CI

**Symptom**: The `build-desktop.yml` workflow fails for one or more platforms (macOS, Windows, Linux).

**Cause (most likely)**: A Rust dependency failed to compile, or the Node.js sidecar bundle has a platform-specific issue.

**Fix**:

1. Check the specific platform's job log for the error.
2. For macOS code signing failures: verify that `APPLE_SIGNING_IDENTITY`, `APPLE_CERTIFICATE`, and `APPLE_CERTIFICATE_PASSWORD` secrets are set correctly in GitHub repository settings.
3. For Linux AppImage issues: check that the library stripping step completed without error (see the workflow step "Strip AppImage libraries").
4. Run the Tauri build locally for the failing platform to reproduce:

```bash
npm run tauri build
```

---

### Proto check failure in CI

**Symptom**: `proto-check.yml` CI workflow fails with "Generated files differ from committed files."

**Cause**: A `.proto` file was changed and pushed without running `make generate`.

**Fix**:

```bash
make install-buf install-plugins   # if not already installed
make generate
git add src/generated/ docs/api/
git commit -m "chore: regenerate proto stubs"
git push
```

---

## 7. Performance issues

### Slow initial load

**Symptom**: The dashboard takes more than 5–10 seconds to show data after the page loads.

**Cause (most likely)**: The Redis seed cache is empty (no data pre-seeded), so every bootstrap request falls through to upstream APIs. This is especially noticeable in Docker self-hosting after first deployment.

**Fix**:

1. Run the seeders to pre-populate Redis:

```bash
./scripts/run-seeders.sh
```

2. After seeding, reload the page. Bootstrap should now read from Redis in under 200ms.

3. If on Railway, verify that seed loops are running and `GET /api/health` shows `OK` for most keys.

---

### High memory usage over time

**Symptom**: Browser tab memory usage grows continuously over hours of use. Performance degrades.

**Cause (most likely)**: A panel is adding event listeners inside its render function (`setContent`) rather than using event delegation on the stable `this.content` element. Each render attaches new listeners without removing the old ones.

**Fix**: This is a code-level issue. Identify the leaking panel (Chrome DevTools → Memory → take heap snapshots and compare) and refactor it to use event delegation:

```typescript
// Wrong: listeners added on every render
setContent(html) {
  this.content.innerHTML = html;
  this.content.querySelector('.btn')?.addEventListener('click', handler); // leaks!
}

// Correct: single delegated listener, attached once in constructor
constructor() {
  this.content.addEventListener('click', (e) => {
    if ((e.target as Element).closest('.btn')) handler(e);
  });
}
```

---

### Web Worker not responding

**Symptom**: ML-powered features (AI summaries in offline mode, sentiment scores, vector similarity search) stop updating. Console shows `Worker timeout` errors.

**Cause**: The Web Worker process has crashed or hung, typically due to an uncaught exception in ONNX model inference.

**Fix**: The Worker has an automatic restart policy. If it does not recover within 30 seconds:

1. Hard-reload the page (`Ctrl+Shift+R` / `Cmd+Shift+R`) to restart all Workers.
2. Check the browser console for the Worker's error message before reloading.
3. If the error mentions model loading failure, verify that the ONNX model files in `public/` are intact and not corrupted.

---

### `0/N OK` health keys after `docker compose down -v`

**Symptom**: After running `docker compose down -v` (which removes volumes), all health keys return `EMPTY`.

**Cause**: The `-v` flag removes the `redis-data` volume, deleting all cached data. This is expected behavior — the volume is how data persists across container restarts.

**Fix**:

```bash
docker compose up -d
./scripts/run-seeders.sh
```

> **Tip:** Use `docker compose down` (without `-v`) to stop the stack while preserving cached data. Only use `-v` when you explicitly want to reset to a clean state.
