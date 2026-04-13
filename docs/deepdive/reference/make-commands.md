# Make commands

Complete reference for all Makefile targets. Run `make help` at any time to see a summary in the terminal.

---

## Prerequisites

| Tool | Version | Required for | Install |
|---|---|---|---|
| Go | 1.21+ | `install-buf`, `install-plugins`, `deps`, `generate`, `breaking` | [go.dev/dl](https://go.dev/dl/) |
| Node.js | 22+ | `install-npm`, `install-playwright`, all build/test targets | [nodejs.org](https://nodejs.org) |
| buf CLI | v1.64.0 | `generate`, `lint`, `breaking`, `format`, `deps` | Installed by `make install-buf` |
| sebuf protoc plugins | v0.7.0 | `generate` | Installed by `make install-plugins` |
| Playwright browsers | Latest | E2E tests | Installed by `make install-playwright` |

> **Note:** The buf CLI and sebuf plugins are installed into your Go binary path (`$(go env GOPATH)/bin`). Make sure `$GOPATH/bin` is in your `PATH` before running `make generate` or `make lint`.

---

## Targets

| Target | What it does | When to use it |
|---|---|---|
| `make install` | Installs all dependencies in one shot: buf CLI, sebuf protoc plugins, npm packages, Playwright browsers, and buf proto dependencies. Runs `install-buf`, `install-plugins`, `install-npm`, `install-playwright`, and `deps` in sequence. | Fresh checkout; setting up a new development machine. |
| `make install-buf` | Installs the buf CLI at the pinned version (`v1.64.0`) using `go install`. Skips installation if buf is already present at any version. | When Go is available but buf is missing or needs to be installed independently. |
| `make install-plugins` | Installs the three sebuf protoc generator plugins (`protoc-gen-ts-client`, `protoc-gen-ts-server`, `protoc-gen-openapiv3`) at the pinned version (`v0.7.0`) using `go install`. | When updating the sebuf framework version or setting up code generation on a new machine. |
| `make install-npm` | Runs `npm install` to install all Node.js dependencies from `package.json`. | When `node_modules` is missing or `package.json` has changed. Prefer `npm ci` in CI for reproducible installs. |
| `make install-playwright` | Installs the Playwright Chromium browser binary used for E2E tests. | First-time E2E setup, or after updating the Playwright version in `package.json`. |
| `make deps` | Runs `buf dep update` inside the `proto/` directory to refresh buf module dependencies defined in `buf.yaml`. | When proto dependencies change or the `buf.lock` file is out of date. |
| `make generate` | Regenerates all TypeScript client stubs, server stubs, and OpenAPI v3 specs from the proto definitions. Runs `make clean` first, then `buf generate` inside `proto/`, then prepends `// @ts-nocheck` to all generated files. | After modifying any `.proto` file; before submitting a PR that changes proto definitions. |
| `make lint` | Runs `buf lint` inside `proto/` to check proto files against the configured lint rules in `buf.yaml`. | Before committing proto changes; runs automatically in `proto-check.yml` CI. |
| `make breaking` | Checks for breaking API changes in the current proto files compared to the `main` branch using `buf breaking`. | Before merging proto changes that could break existing clients. |
| `make format` | Runs `buf format -w` inside `proto/` to auto-format all proto files in place. | Before committing proto changes to ensure consistent style. |
| `make check` | Runs `make lint` and `make generate` together. Verifies proto files are valid and that generated output is up to date. | Pre-commit verification; equivalent to what `proto-check.yml` CI does. |
| `make clean` | Deletes all generated output directories: `src/generated/client/`, `src/generated/server/`, and `docs/api/`. | Run automatically by `make generate`. Useful to force a clean state before troubleshooting generation issues. |
| `make help` | Prints a formatted list of all targets with their descriptions. | When you need a quick reminder of available targets. |

---

## Common workflows

### First-time setup

```bash
# Requires Go and Node.js 22+ to be installed
make install
```

### After editing a `.proto` file

```bash
# Regenerate TypeScript stubs and verify lint
make generate
make lint

# Or both in one step
make check
```

### Before pushing proto changes

```bash
# Check for breaking changes against main
make breaking

# Then regenerate to ensure committed output is fresh
make generate
```

### Verify generated code is up to date (CI equivalent)

```bash
make check
# Then verify no files changed:
git diff --exit-code src/generated/ docs/api/
```

> **Warning:** Never manually edit files under `src/generated/`. They are overwritten on every `make generate` run. TypeScript errors in generated files always indicate that `make generate` needs to be run, not that the generated file should be edited.

---

## CI integration

The `proto-check.yml` GitHub Actions workflow runs on pull requests that modify files in `proto/`. It:

1. Installs buf and sebuf plugins.
2. Runs `make generate`.
3. Fails if the committed generated output differs from freshly generated output.

This ensures generated TypeScript stubs always match the proto definitions on the main branch.
