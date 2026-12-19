# Clipulse

[简体中文](./README.md) · [繁體中文](./README.zh-TW.md) · English · [日本語](./README.ja.md) · [Русский](./README.ru.md) · [Español](./README.es.md) · [Français](./README.fr.md) · [한국어](./README.ko.md)

[![Beta Checks](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml/badge.svg)](https://github.com/Boulea7/Clipulse/actions/workflows/beta-checks.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e.svg)](./LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-1d4ed8.svg)](./pyproject.toml)
[![Node 22.12+](https://img.shields.io/badge/node-22.12%2B-111827.svg)](./package.json)

Clipulse collects hook and plugin events from coding agents in a SQLite database you host. Use the dashboard to compare active time, wait time, file changes, languages and models. You can share a README badge while keeping the dashboard private.

| Support | Agents | Sample configuration |
| --- | --- | --- |
| First-class support today | [`Claude Code`](./packages/adapter-claude/README.md) · [`Codex`](./packages/adapter-codex/README.md) | [Claude](./packages/adapter-claude/hooks/hooks.json) · [Codex](./packages/adapter-codex/examples/hooks.json) |
| Experimental adapters | [`Gemini CLI`](./packages/adapter-gemini/README.md) · [`OpenCode`](./packages/adapter-opencode/README.md) | [Gemini](./packages/adapter-gemini/examples/.gemini/settings.json) · [OpenCode](./packages/adapter-opencode/examples/clipulse.ts) |

By default, adapters send a hashed project root, host and model names, timestamps and aggregate counts. Raw local paths, source text, prompts and transcripts stay on your machine.

## Record your first session locally

Open two terminals at the repository root. You’ll need Node.js 22.12+, npm 10+, Python 3.12+ and uv.

<details>
<summary>Install with a coding agent</summary>

> Read README.en.md and docs/self-hosting-and-integration.md. Follow the local setup, migrate the database and verify the example session. Ask before changing the environment or starting services. Report redacted commands, outstanding variables and results. Do not create tags or releases.

</details>

In terminal A, build the stable adapters and start the API. Replace the three placeholders with distinct random secrets before running the commands.

```bash
npm run bootstrap:self-hosted:stable
export CLIPULSE_DATABASE_URL="sqlite+pysqlite:///$(pwd)/clipulse.sqlite3"
export CLIPULSE_STATE_DIR="$PWD/.clipulse-private/state"
export CLIPULSE_DASHBOARD_TOKEN="replace-with-a-random-dashboard-token"
export CLIPULSE_API_BEARER_TOKEN="replace-with-a-random-api-token"
export CLIPULSE_SESSION_SECRET="replace-with-a-long-random-session-secret"
uv run clipulse-migrate upgrade "$CLIPULSE_DATABASE_URL"
uv run clipulse-api --host 127.0.0.1 --port 8000
```

In terminal B, reuse the API bearer token from A. The health check should return 204. The example updates the fixture’s directory and timestamp in memory only.

```bash
export CLIPULSE_API_URL="http://127.0.0.1:8000"
export CLIPULSE_API_BEARER_TOKEN="reuse-the-token-from-terminal-a"
export CLIPULSE_STATE_DIR="$PWD/.clipulse-private/state"
export CLIPULSE_DATABASE_URL="sqlite+pysqlite:///$(pwd)/clipulse.sqlite3"
curl -i "$CLIPULSE_API_URL/healthz"
node -e '
  const event = require("./packages/adapter-codex/examples/smoke/session-start.json")
  event.cwd = process.cwd()
  event.event_time = new Date().toISOString()
  console.log(JSON.stringify(event))
' | node packages/adapter-codex/dist/cli.js
```

Open the [local dashboard](http://127.0.0.1:8000/), sign in with `CLIPULSE_DASHBOARD_TOKEN` and look for a Codex session. A start event alone may show zero elapsed time. To collect future events, configure your agent using the table above.

## Check delivery and read reports

`/healthz` only checks liveness. If the session is missing, check runtime settings at `/api/v1/status`, then inspect the collector and its queue from terminal B. The reports read the same SQLite database directly.

```bash
node packages/collector-core/dist/cli.js doctor
node packages/collector-core/dist/cli.js pending
uv run clipulse usage session
uv run clipulse usage daily --json
uv run clipulse usage weekly --compact
uv run clipulse usage monthly --since 2026-05-01 --until 2026-05-20
uv run clipulse usage blocks
uv run clipulse usage statusline
uv run clipulse sources status
```

`sources status` checks directories and counts files without reading conversation content. Events without token or cost data still contribute to time reports. The [reports and PWA guide](./docs/usage-reports-pwa-menubar.md) covers optional fields and caching. Only the static interface is cached offline. The [macOS menu bar app](./docs/menubar-macos-p0.md) defaults to loopback and shows `unknown` for quota risk until polling is available.

For dashboard diagnostics, compare the server response with [`/contracts/dashboard-compat.v1.json`](./contracts/dashboard-compat.v1.json). Run `npm run smoke:stable` for stable integrations. For experimental adapters, run `npm run build` before `npm run smoke:experimental`.

<details>
<summary>Build and verify release assets</summary>

```bash
npm run check:py-build
npm run check:package:stable
node scripts/release-assets.mjs manifest
node scripts/release-assets.mjs checksums
npm run check:release-assets:stable
```

</details>

## Example Output

When `CLIPULSE_ENABLE_PUBLIC_READS=1` and `CLIPULSE_PUBLIC_BASE_URL` are set, `/api/v1/public/readme/top-language` returns markdown you can paste straight into another project:

```md
![Clipulse Top Language](https://clipulse.example/api/v1/badges/top-language.svg)
```

The same public pattern also exists for `today-time` and `this-week-time`.

## Docs Map

- [Self-hosting and integration guide](./docs/self-hosting-and-integration.md): deployment modes, auth, reverse proxy, probes, and adapter wiring
- [Architecture overview](./docs/architecture.md): data flow, trust boundaries, and runtime surfaces
- [Usage reports, PWA, and menubar contracts](./docs/usage-reports-pwa-menubar.md): private usage-report APIs, the `clipulse usage` CLI, safe PWA shell assets, and menubar summary contracts
- [macOS Menubar Companion P0](./docs/menubar-macos-p0.md): SwiftUI menu bar companion build, run, privacy boundary, and packaging notes
- [Release and packaging overview](./docs/release-and-packaging.md): source checkout vs built Python artifacts
- [Clipulse Python Package](./README.package.md): installing a built `sdist` or `wheel`
- [Contributing](./CONTRIBUTING.md): contribution expectations and public-doc routing
- [Support](./SUPPORT.md): public help paths and what to include in a request
- [Security policy](./SECURITY.md): private reporting path for vulnerabilities and privacy leaks
- [Changelog](./CHANGELOG.md): release-facing history

## onWatch, ccusage, And tokscale References

The usage-report and local-app P0 work is implemented in Clipulse's own
FastAPI, SQLite, dashboard, and CLI code. onWatch is used only as a GPL-3.0
clean-room product reference. ccusage is MIT and informs local usage-report
concepts and CLI ergonomics with attribution. tokscale is MIT and informs local
source diagnostics and parser coverage planning with attribution.

<details>
<summary>Packaging and advanced operator notes</summary>

- Source checkout is still the shortest path for contributors and self-hosting operators.
- Built Python artifacts are covered in [docs/release-and-packaging.md](./docs/release-and-packaging.md) and [README.package.md](./README.package.md). They bundle the API runtime, dashboard assets, and `/contracts/*`.
- `npm run check:release:prep` is the stable release-ready preflight. `npm run check:release:prep:full` adds the experimental adapter lane.
- If you expose only the public read surface, publish `/api/v1/badges/*` and `/api/v1/public/readme/*`, then set `CLIPULSE_ENABLE_PUBLIC_READS=1` and `CLIPULSE_PUBLIC_BASE_URL`.
- Set `CLIPULSE_PUBLIC_PROBE_URL` only when the public outlet lives on a separate origin or proxy path and you want `npm run smoke:deployment` to probe it directly.
- Gemini baseline wiring starts from `packages/adapter-gemini/dist/cli.js` and the checked-in example lifecycle: `SessionStart`, `BeforeTool`, `AfterTool`, `BeforeAgent`, `AfterAgent`, `SessionEnd`.
- `BeforeAgent` and the compatibility alias `UserPromptSubmit` should not both stay wired in the same installation.
- `session.diff` stays opt-in for `OpenCode` behind `CLIPULSE_OPENCODE_ENABLE_SESSION_DIFF=1`.

</details>

## Support And Security

- Use [SUPPORT.md](./SUPPORT.md) for public, non-sensitive questions and troubleshooting context.
- Use [SECURITY.md](./SECURITY.md) for vulnerabilities, privacy leaks, and every report that should stay private.
- Use the [issue chooser](https://github.com/Boulea7/Clipulse/issues/new/choose) for public bugs or docs gaps.
