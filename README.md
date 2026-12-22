# AgentGuard AI

A demo dashboard that records heartbeat and failure signals from automated agents, turns repeated failures into one open incident, and keeps a trail of who acknowledged and resolved it.

**Live application:** https://bamaboy101.github.io/agentguard-ai/ (open it in any browser: no login, no installation, no local server).

[![CI](https://github.com/Bamaboy101/agentguard-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/Bamaboy101/agentguard-ai/actions/workflows/ci.yml)
[![Browser Acceptance](https://github.com/Bamaboy101/agentguard-ai/actions/workflows/e2e.yml/badge.svg)](https://github.com/Bamaboy101/agentguard-ai/actions/workflows/e2e.yml)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/architecture-dark.svg">
  <img src="docs/diagrams/architecture-light.svg" alt="Architecture diagram. GitHub Pages serves the dashboard, which calls a Cloudflare Worker over HTTPS. A request guard passes calls to the event routes and review routes, and both use Cloudflare D1.">
</picture>

## Contents

1. [What it does](#what-it-does)
2. [Quick start](#quick-start)
3. [How it works](#how-it-works)
4. [Security and data isolation](#security-and-data-isolation)
5. [Limitations and honest scope](#limitations-and-honest-scope)
6. [Tests](#tests)
7. [Project layout](#project-layout)
8. [Status and next steps](#status-and-next-steps)

## What it does

| Feature | Behaviour |
|---|---|
| Service registry | Lists services with their state and last seen time |
| Demo controls | Heartbeat, Stop and Fail buttons for the seeded demo services |
| Burst failure incident | Three failures within ten minutes open one `burst-failure` incident; no second one opens while it stays `open` |
| Human review | Acknowledge, then Resolve. Resolve stays available after acknowledgement |
| Audit trail | Each acknowledgement and resolution is stored and shown per visitor |

Built with React and Tailwind loaded from CDNs, a Cloudflare Worker (Hono) and Cloudflare D1.

## Quick start

### Use the live deployment

| Part | Address |
|---|---|
| Frontend | https://bamaboy101.github.io/agentguard-ai/ |
| Backend API base | `https://agentguard-api.marketmesh-api.workers.dev` |
| API health | https://agentguard-api.marketmesh-api.workers.dev/api/health |

### Test and serve locally

These commands were run in a fresh clone with Node 24 on macOS. CI uses Node 22.

```bash
git clone https://github.com/Bamaboy101/agentguard-ai.git
cd agentguard-ai/apps/api
npm ci
npm test            # 3 unit tests
npm run build       # typecheck
cd ../web
python3 -m http.server 5173 --bind 127.0.0.1
```

The page at http://127.0.0.1:5173 calls the **deployed** Worker, because `API_BASE` is fixed in `apps/web/index.html`. Keep port 5173: the Worker only accepts a short list of local origins.

### Run the API locally (not verified)

The Cloudflare local runtime did not start on the test machine (macOS 12), so these two commands are not verified. Create the tables before the first request.

```bash
cd agentguard-ai/apps/api
npx wrangler d1 execute agentguard-db --local --file=schema.sql
npx wrangler dev    # API on http://localhost:8787
```

To point the dashboard at this local API, change `API_BASE` in your copy of `apps/web/index.html`.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/diagrams/sequence-dark.svg">
  <img src="docs/diagrams/sequence-light.svg" alt="Sequence diagram. A reported failure passes the request guard, is stored in D1 and counted. Three or more within ten minutes create an incident if none is open. A person then acknowledges or resolves it, which adds an audit row.">
</picture>

A request without a valid session id is given a new one. Requests over the limits are rejected before any route runs. Database errors inside the routes are logged and the write routes still reply `ok`, so a reply does not prove that a record was stored.

<details>
<summary><b>Dashboard</b> (<code>apps/web/index.html</code>)</summary>

One HTML file with inline React code and **no build step**, so the committed file is exactly what is served. It refreshes services, incidents and actions every five seconds, and keeps the session id in `localStorage`.

</details>

<details>
<summary><b>Request guard</b> (<code>apps/api/src/guard.ts</code>)</summary>

Runs before every route. It resolves the session id, sets CORS and security headers, adds a `session_id` column to the tables when missing, rejects oversized bodies and throttles each session.

</details>

<details>
<summary><b>API routes</b> (<code>apps/api/src/index.ts</code>)</summary>

| Route | Purpose |
|---|---|
| `GET /api/health` | Status and time |
| `GET /api/services`, `GET /api/services/:id` | Read the shared services list |
| `POST /api/events`, `POST /api/events/failure` | Record a heartbeat or a failure |
| `POST /api/demo/heartbeat`, `/api/demo/stop`, `/api/demo/failure` | Actions behind the dashboard buttons |
| `GET /api/incidents`, `GET /api/actions` | Latest 50 records for your session |
| `POST /api/incidents/:id/ack`, `/resolve` | Change status and write an audit row |

The burst rule runs on both failure routes.

</details>

<details>
<summary><b>Data</b> (<code>apps/api/schema.sql</code>)</summary>

Four D1 tables: `services`, `events`, `incidents` and `actions`. The schema seeds `svc-demo-web` and `svc-demo-worker`.

</details>

<details>
<summary><b>Deployment</b> (<code>.github/workflows</code>)</summary>

| Workflow | Purpose |
|---|---|
| `pages.yml` | Publishes `apps/web/index.html` to GitHub Pages and verifies that the *published* HTML references the Worker |
| `ci.yml` | API typecheck (`tsc --noEmit`) and unit tests (`vitest`) with committed lockfiles |
| `e2e.yml` | Headless Chromium against the **live public URL**; uploads desktop and mobile screenshots, a Playwright report and network and console diagnostics |

Frontend deployment does not wait for the backend tests, so a failing test does not block or remove the public site. The Worker configuration is in `wrangler.toml`; no workflow deploys the Worker.

</details>

## Security and data isolation

See also [docs/security.md](docs/security.md).

1. **Anonymous sessions.** The Worker issues an opaque UUID session id; the browser stores it and sends it as `x-demo-session`. Events, incidents and audit actions are stamped with that id, and incidents and actions are read back filtered by it. The services list is shared by all visitors.
2. **No authentication.** Anyone who can reach the API can call the write routes.
3. **Rate limiting.** 120 requests per minute per session, then `429` with `Retry-After`. The counter lives in Worker memory and a request without a session id gets a new one, so treat it as a light brake, not a quota.
4. **Request size ceiling.** Bodies that declare more than 512 KiB are rejected with `413`.
5. **CORS allowlist.** Only the published GitHub Pages origin and a few local development origins receive `Access-Control-Allow-Origin`. CORS limits browsers only.
6. **Input validation.** Write routes require `service_id` or `actor` and return `400` with a JSON error when it is missing.
7. **No secrets in the frontend.** The published HTML contains no API keys, tokens or credentials.

## Limitations and honest scope

1. This is a demo. The seeded services are `svc-demo-web` and `svc-demo-worker`, but the Worker does not restrict `service_id` to them. No private or production infrastructure is reachable.
2. No remote shell, reboot or automatic remediation. Recovery is a human decision recorded in the audit log.
3. The demo runs no background scheduler, and the deployed Worker does **not** detect missed heartbeats. That rule exists only in `apps/api/src/engine.ts`, which the Worker does not import.
4. The Stop button marks a service as `warning` for every visitor until its next heartbeat.

## Tests

| Check | What it covers |
|---|---|
| `ci.yml` | Typecheck of the API and 3 unit tests. The unit tests exercise `engine.ts`, not the Worker routes or the guard |
| `pages.yml` | Publishes the frontend and checks the published HTML |
| `e2e.yml` | Desktop (1440×900) and mobile (Pixel 7) browser runs against the live URL: the incident flow, persistence after reload, and a second browser context that sees no incidents from the first. 14 screenshots are uploaded as Actions artifacts |

One recorded browser acceptance run: https://github.com/Bamaboy101/agentguard-ai/actions/runs/43515486863

All runs, Playwright HTML reports, screenshots and diagnostics: https://github.com/Bamaboy101/agentguard-ai/actions

### Run the browser tests (not verified)

Not run for this README, because the tests write records to the live deployment. Set both variables, since the built in defaults point elsewhere.

```bash
cd e2e
npm ci
npx playwright install chromium
APP_NAME=agentguard-ai WORKER_BASE=https://agentguard-api.marketmesh-api.workers.dev npx playwright test
```

Screenshots are written to `e2e/screenshots/`.

## Project layout

| Path | Contents |
|---|---|
| `apps/web/` | The dashboard |
| `apps/api/` | Worker source, schema and unit tests |
| `e2e/` | Playwright browser tests |
| `n8n/` | Two inactive workflow templates |
| `docs/` | Security notes and diagrams |
| `wrangler.toml` | Worker and D1 configuration |

## Status and next steps

The live demo covers the flow above. These parts are unfinished:

1. `docker-compose.yml` expects an `apps/web` Dockerfile that does not exist, and the API Dockerfile copies a `dist` folder that the build script does not produce.
2. The `n8n` heartbeat template calls an API on port 4001, which the current Worker setup does not use.
3. `.env.example` lists `EVENT_WRITE_TOKEN` and `N8N_WEBHOOK_URL`, which no code reads.
4. The `/api/events` routes do not validate `run_id` or `duration_ms`. D1 rejects undefined values, so leaving them out is expected to lose the event while the reply still says `ok`.
5. The check for an existing incident and the insert are separate steps, so simultaneous failures could create duplicates.

Possible next steps: report database errors to the caller, authenticate the write routes, detect missed heartbeats on a schedule, and test the Worker routes and guard directly.

## License

[MIT](LICENSE)
