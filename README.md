# TradeOps

![TradeOps — Simulated market data and order execution. Personal project by Lucas Lebihan, Quantitative Engineer / Quant Developer](docs/assets/project-header.png)

TradeOps is a local trading simulation with synthetic market
data, order execution, authentication, persistent state, and a live React
dashboard. It generates prices, order books, and dealer quotes, publishes them
to Redis streams, and persists canonical state in Postgres.

**[Open the live demo →](https://tradeops.lucaslebihan.dev/)** — choose **Try the isolated demo**;
synthetic data, no real-money execution.

## Start reviewing here

Implemented workflow: seeded synthetic feeds → Redis streams and PostgreSQL →
authenticated order submission → simulated fills → persisted orders/cash/positions.
The React UI polls REST endpoints; a WebSocket gateway and portfolio/risk service
remain planned. This is an educational local stack, with no real-money execution.

- [Service boundaries and failure limits](docs/ARCHITECTURE.md).
- [Order orchestration](trading/services/order_service.py) and
  [full-stack order persistence test](tests/e2e/test_full_stack.py).
- Primary demo: choose **Try the isolated demo**, inspect EQ-ACME depth, execute
  one of four cases and reconcile fills/cash/holdings with persisted history.
  See [snapshot demo contracts, fixtures and verification](docs/DEMO.md).
- Existing registered/shared account login remains a secondary legacy workflow.

**Legacy-route limits:** concurrent submissions for one account may overwrite balance updates.
Execution publication occurs before the database transaction commits, so Redis
and PostgreSQL can disagree after a failure. There is no transactional outbox or
exactly-once guarantee. Do not use this demo to establish production consistency.

## Local development

```bash
make install
```

The `install` target does three things:

1. Configures git to use the repo’s custom hooks (`git config core.hooksPath .githooks`)
   and ensures they are executable.
2. Creates (or reuses) a local virtual environment in `./venv`.
3. Installs Python dependencies from `requirements.txt`.

Once installed, run tests with:

```bash
venv/bin/pytest
```

To build the docker stack and run the smoke suite locally, execute:

```bash
make smoke
```

### Docker stack

Run the market data agent with Redis and Postgres:

```bash
docker compose up --build market_data
```

Useful commands:

* Inspect Redis stream traffic: `docker compose exec redis redis-cli monitor`
* Inspect Postgres tables: `docker compose exec postgres psql -U postgres -d marketdata`

### Smoke test (compose required)

`make smoke` compiles the docker images, launches Redis/Postgres/market data,
runs `pytest -k smoke`, and tears the stack down automatically. To execute the
smoke suite manually:

```bash
export MARKET_DATA_SMOKE=1
export MARKET_DATA_REDIS_URL=redis://localhost:6379/0
export MARKET_DATA_POSTGRES_DSN=postgresql://postgres:postgres@localhost:5432/marketdata
pytest -k smoke
```

Stream names can be customised via the `REDIS_TICK_STREAM`,
`REDIS_ORDER_BOOK_STREAM` and `REDIS_DEALER_QUOTE_STREAM` environment variables.

## Git hooks

Custom hooks live in `.githooks`. Enable them once per clone:

```bash
git config core.hooksPath .githooks
```

Hook responsibilities:

* **pre-commit** – runs `pytest -m "not e2e"` and (when the frontend is
  present) `npm run build`. Set `SKIP_TEST_COMMIT=1 git commit ...` to bypass in
  emergencies (the hook warns when checks are skipped).
* **commit-msg** – enforces the standard commit message format:

  ```text
  verb: concise title
  
  thorough explanation covering design choices, wrapped at 80 chars
  ```

  `verb` must be one of: add/remove/refactor/change/revert/admin/fix. The detail
  section must start after a blank line, contain at least one non-empty line,
  and total at least 12 words. Every line (subject and body) must be ≤80 chars.
* **post-commit** – prints a short summary of the most recent commit and
  reminds you to push.

## Continuous integration / delivery

GitHub Actions workflows reside in `.github/workflows/`:

* **ci.yml** – runs on pushes and pull requests. It executes the Python
  unit/integration suite and frontend build, followed by separate Docker Compose
  smoke and end-to-end jobs. The full-stack tests require running services.
* **cd.yml** – runs on `release` / `release/**` pushes or manual dispatch. It
  requires an exact version tag, builds the image, and publishes only when registry
  credentials are configured. Unit and compose checks belong to CI.

## Operational API

The management FastAPI application (`market_data/management_api.py`) exposes
runtime diagnostics for the agent:

* `GET /health` – last emitted tick per instrument and current liquidity regime.
* `GET /metrics` – configured tick cadence/tick size plus registered scenario
  presets.

Mount this app alongside the streaming service when you need operational
visibility or integration with external monitoring.

## Commit message template

```text
verb: title

Detailed explanation with multiple sentences explaining the change,
covering design trade-offs, and future considerations. Wrap each line at
80 characters to retain readability in terminals and tooling.
```

Allowed verbs: `add`, `remove`, `refactor`, `change`, `revert`, `admin`, `fix`.

Remember to keep explanations thorough—describe the behaviour change, the reason
behind it, and notable testing decisions.

## Trading Agent

An asynchronous trading agent lives under `trading/`. It accepts authenticated
order requests, matches them against the latest simulated order book, persists
cash/position state, and publishes executions onto the configured Redis stream.

## Frontend UI (React + Vite)

A lightweight React single-page app lives in `frontend/`. It polls the market
data management API for the latest ticks and submits demo orders to the trading
agent. Both backends expose CORS-friendly endpoints by default so the UI can run
locally via Vite.

### Getting started

1. Start the docker stack so Redis, Postgres, market data, the trading agent,
   and the auth service are running. The services expose:
   * Market data management API – `http://localhost:8080`
   * Trading agent REST API – `http://localhost:8081`
   * Auth service – `http://localhost:8082`

   ```bash
   make stack-up        # or: docker compose up --build market_data trading_agent auth_service
   ```

2. Install frontend dependencies and launch the dev server:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

   Vite serves the UI on `http://localhost:5173` (configurable via
   `VITE_DEV_PORT`). The page displays live market snapshots and an order form.
3. To customise service endpoints, set the following environment variables
   before running the dev server:

   ```bash
   export VITE_MARKET_DATA_BASE_URL="http://localhost:8080"
   export VITE_TRADING_BASE_URL="http://localhost:8081"
   export VITE_AUTH_BASE_URL="http://localhost:8082"
   ```

4. Hit `http://localhost:5173` and use the sign-in form. Registration is wired
   through the auth agent; newly created users receive starting balances defined
   by `AUTH_STARTING_BALANCE`. A demo account (`demo@example.com` / `demo`) is
   seeded automatically for quick testing.

Select an instrument in **Market pulse** (or in the order form), choose a side
and quantity, then submit a simulated market or limit order. **Order activity**
shows the last ten server submission receipts, including actual filled quantity,
status and average fill price. It clears on refresh/logout and does not poll
historical or working orders. Portfolio/risk views remain planned. Identity comes
from the authenticated session; there is no editable user ID in the order form.

`npm run build` runs receipt unit tests and TypeScript checks before Vite. An
optional browser integration check uses mocked APIs to exercise instrument
selection, partial fills and logout reset; it requires Playwright and a running
Vite server configured with the same-origin `/api/market`, `/api/trading` and
empty auth bases:

```bash
node tests/dashboard.browser.cjs # run from frontend/
```

The frontend logging helper (`src/lib/logging.ts`) writes JSON entries with the
fields of `logging.schema.json`; the app shell, login view and auth context use it.

The built-in equity/futures GBM feeds use annual synthetic drift/volatility
(5%/20% and 1%/18%), converted to the simulator's seconds convention with a
365-day calendar year. They advance by their configured 0.5/0.25-second feed
steps. This prevents annual-sized shocks on each subsecond quote. Simulation
time advances per generated tick; scheduling delays do not imply exact elapsed
wall-clock time. Custom `MARKET_DATA_INSTRUMENTS` configurations and scenario
drift shifts keep the existing per-second drift and per-square-root-second
volatility convention; rate-feed parameters are also unchanged. These are
educational processes, not calibrated market forecasts or guaranteed price bounds.

## Structured Logging

All services emit JSON logs that follow `logging.schema.json`. The helper in
`common/logging.py` wires Python's logging subsystem to this schema, ensuring
messages stay human-readable while remaining easy to ingest elsewhere. The
frontend helper serializes the same field set (`timestamp`, `level`, `component`,
`event`, `message`, optional correlation identifiers, and a `context` object).

### Running the HTTP API

```bash
uvicorn trading.app:create_default_app --factory --reload
```

Configuration is sourced from the same environment variables used across the
stack (`TRADING_REDIS_URL`, `TRADING_POSTGRES_DSN`, `TRADING_MARKETDATA_STREAM`,
`TRADING_EXECUTION_STREAM`, `TRADING_ORDER_STREAM`). The bootstrap wiring opens
an asyncpg pool and a Redis client on startup; ensure the services from the
docker-compose stack are available before launching the API.

### Tests

We organise tests by scope using Pytest markers:

* `unit` – fast, isolated tests (default marker for many modules)
* `integration` – exercises multiple layers (database/redis/service wiring)
* `e2e` – full stack verification requiring the docker compose stack

Common commands:

```bash
# Run unit + integration tests locally
venv/bin/pytest -m "not e2e"

# Run only unit tests
venv/bin/pytest -m unit

# Run integration tests
venv/bin/pytest -m integration
```

End-to-end tests are gated behind an environment flag so they only run when the
stack is available (typically CI):

```bash
RUN_E2E_TESTS=1 \
E2E_MARKET_URL=http://localhost:8080 \
E2E_TRADING_URL=http://localhost:8081 \
E2E_AUTH_URL=http://localhost:8082 \
venv/bin/pytest -m e2e
```

The frontend also ships with `npm run build` for CI verification.

## Release process

* Release work happens on the `release` branch (or `release/*` branches).
* Each release commit must be tagged with the application version in the
  `x.y.z` or `x.y.z+flag` format (for example `1.2.0` or `1.2.0+hotfix`).
  tags are enforced by CI.
* The CD workflow builds the Docker image using the release tag as its version;
  registry publication requires configured credentials.

## Database initialization

The auth service prepares the shared users, accounts, positions and orders
schema before accepting logins. Preparation is idempotent: restarting the stack
keeps existing orders. The full-stack CI test submits an authenticated order,
repeats schema preparation and verifies that the order remains in PostgreSQL.
The market-data tables are initialized separately by `docker/init/`.

## Native homelab deployment

The prepared native manifest supports `sudo homelab project deploy tradeops`
alongside the existing Docker development workflow; `homelab` is the author's
private server tooling and is not part of this repository. A frozen `uv.lock` and
explicit setuptools package discovery support production-only wheel installs.
The service entry point is `.venv/bin/python deploy/homelab_run.py`: it starts
the existing auth, market-data and trading workers, binds them to loopback and
fails the whole service if any worker exits. Its `/health` response is ready
only after all three workers respond and each synthetic instrument has a tick.
Partial startup and termination are covered by lifecycle regression tests.

Caddy serves the static frontend and forwards `/api/market/*`,
`/api/trading/*` and `/auth/*` to their existing APIs. Build with
`VITE_MARKET_DATA_BASE_URL=/api/market`,
`VITE_TRADING_BASE_URL=/api/trading` and an empty `VITE_AUTH_BASE_URL` to keep
browser requests on the public origin. PostgreSQL/Redis connection settings
come from the service environment. Production uses Secure/HttpOnly cookies and
matching `AUTH_SESSION_COOKIE_NAME`/`TRADING_SESSION_COOKIE_NAME` values.

The guided demo uses guest-owned synthetic accounts, not real funds. Its new
snapshot route has scoped PostgreSQL locking, durable accounting receipts and
idempotent retries. The existing host retention job also removes only expired
guest evidence older than 24 hours. These changes do not establish a general
distributed event-delivery guarantee. See [demo limits and migration](docs/DEMO.md).
Local verification does not prove the currently deployed version has these features.

## License

Released under the [MIT License](LICENSE).
