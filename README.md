# Portfolio Tracker

A full-stack investment portfolio tracker focused on reliable market-data retrieval, consistent portfolio snapshots and historical performance in USD and PLN.

**[Live demo](https://portfolio-tracker-iota-gray.vercel.app)** · GitHub sign-in required to access the dashboard.

**TypeScript · Next.js · React · PostgreSQL · Drizzle ORM · Upstash Redis · Recharts**

## Main dashboard

Portfolio performance across wallets, with USD/PLN display currency selection.

![Main dashboard with a monthly performance chart and USD and PLN wallets](docs/dashboard.png)

## Wallet dashboard

Individual wallet valuation, invested capital, profit and loss, performance history and holdings.

![Wallet dashboard with valuation metrics, a weekly performance chart and equity holdings](docs/wallet-dashboard.png)

## AI portfolio assistant

The assistant uses your wallet data to answer follow-up questions. In this example, it explains which wallet needs currency conversion when you switch the portfolio view from USD to PLN.

![Chat showing that the polska wallet needs conversion in the USD view and the USA wallet in the PLN view](docs/portfolio-assistant.png)

## Features

- Manage multiple wallets, record purchases and sales, and track holdings, cash and withdrawals.
- Value US and Warsaw-listed equities using Finnhub and Yahoo Finance.
- View wallet and aggregate portfolio history, with daily and intraday snapshots and USD/PLN conversion using NBP exchange rates.
- Track invested capital alongside portfolio value to distinguish contributions from investment gains.
- Sign in with GitHub through Better Auth.
- Ask an AI assistant about holdings, transactions and performance through tools scoped to the authenticated user, powered by the AI SDK and Groq.

## Architecture

```mermaid
flowchart TD
    UI[Next.js / React UI] --> API[Server Actions / Route Handlers]
    API --> DB[(PostgreSQL / Drizzle)]
    API --> Prices[Market-data service]
    Prices --> Cache[(Upstash Redis)]
    Prices --> Providers[Finnhub / Yahoo Finance]
    Scheduler[External scheduler / CLI] --> Snapshots[Snapshot pipeline]
    Snapshots --> DB
    Snapshots -->|Bypass Redis| Prices
    Snapshots --> FX[NBP exchange rates]
```

The application and backend share a Next.js codebase. Server Actions handle wallet operations, while Route Handlers expose chart data, authentication, chat and protected snapshot endpoints. PostgreSQL stores portfolios, transactions, exchange rates and valuation history; Redis shares cached quotes across server instances.

The UI uses TanStack Query, Recharts, Tailwind CSS and Radix UI. Zod validates user input and market-price payloads; typed results distinguish configuration failures from provider errors.

## Market-data reliability

Interactive price refreshes and historical recording use different policies:

| Policy | User price refresh | Snapshot run |
| --- | --- | --- |
| Shared Redis cache | Quotes are fresh for 60 seconds | Bypassed for reads and writes |
| Provider request timeout | 5 seconds | 15 seconds per attempt |
| Retry policy | One attempt | Up to 5 attempts with exponential backoff for transient failures |
| Provider failure | May serve a cached quote up to 5 minutes old | Abort valuation if any required price is unavailable |

Snapshot retries cover network failures, timeouts, rate limits and selected transient HTTP errors. Invalid price payloads fail validation. Yahoo quote requests are limited to two concurrent calls per batch.

Redis read failures fall through to the provider, and cache write failures do not discard a successfully fetched quote. Structured logs include operation IDs, cache outcomes, retry attempts, failures and batch duration.

See the [market-data service](src/server/services/market-data/get-prices.ts), [retry implementation](src/server/services/market-data/retry.ts) and [Redis architecture decision](docs/adr/0001-market-price-cache.md).

## Snapshot pipeline

Each daily or intraday run:

1. Reads wallets, positions and invested balances within a read-only PostgreSQL **repeatable-read transaction**, capturing a shared snapshot timestamp.
2. Deduplicates symbols across wallets and requests provider prices directly, bypassing the shared quote cache.
3. Checks provider failures and price completeness **before writing portfolio snapshots**. A missing price aborts the run instead of creating a partial valuation.
4. Calculates holdings plus cash, converts values into USD and PLN, and records invested capital alongside each valuation.
5. Writes the batch. Daily snapshots are upserted by wallet, date and currency; intraday snapshots are appended. Daily runs also remove intraday records older than 48 hours.

This separates a consistent database view from slower external requests, keeping network calls outside the read transaction. The [snapshot implementation](src/server/services/run-snapshot.ts) contains the full flow.

## Running locally

Requires Node.js **20.9+**, npm, a PostgreSQL database, an Upstash Redis database, a Finnhub API key and a GitHub OAuth app. A Groq API key is needed only for the AI assistant.

```bash
git clone https://github.com/anrunt/portfolio-tracker.git
cd portfolio-tracker
npm ci
```

Create `.env` in the project root with your own values:

```dotenv
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/portfolio_tracker

BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_SECRET=replace-with-a-random-secret
GITHUB_CLIENT_ID=your-github-oauth-client-id
GITHUB_CLIENT_SECRET=your-github-oauth-client-secret

FINNHUB_API_KEY=your-finnhub-api-key
UPSTASH_REDIS_REST_URL=https://your-database.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-upstash-rest-token

CRON_JOB_SECRET=replace-with-another-random-secret
# Optional: enables the AI assistant
GROQ_API_KEY=your-groq-api-key
```

Generate each secret separately with `openssl rand -base64 32`. In your GitHub OAuth app, set the homepage URL to `http://localhost:3000` and the callback URL to `http://localhost:3000/api/auth/callback/github`.

Apply the current Drizzle schema to a **fresh development database**, then start the app:

```bash
npx drizzle-kit push
npm run dev
```

Open [localhost:3000](http://localhost:3000), sign in with GitHub and create a wallet. Historical charts populate as snapshots are recorded; a new database has no preloaded portfolio history.

### Background snapshots

Run snapshots manually against the database configured in `.env`:

```bash
npm run cron:intraday
npm run cron:daily
```

For scheduled execution, configure an external scheduler to send `GET` requests to `/api/cron/intraday` and `/api/cron/daily` with an `Authorization: Bearer <CRON_JOB_SECRET>` header. Both endpoints process all wallets. Scheduling frequency is configured outside this repository; starting the web server alone does not schedule jobs.

### Development commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run Oxlint with zero warnings allowed |

## Design decisions and limitations

- **Availability versus historical completeness:** the UI can fall back to a recent cached quote, but snapshots require a complete set of provider prices. A provider outage can therefore leave a gap in recorded history.
- **Fresh requests are not synchronised market ticks:** bypassing Redis avoids application-cache staleness, but quotes arrive independently and remain subject to provider delays and market hours.
- **Defined market scope:** wallets currently support US equities in USD and Warsaw-listed equities in PLN. FX conversion uses NBP reference rates, not intraday FX quotes.
- **Recorded history:** performance charts use snapshots collected while the system runs. There is no automatic reconstruction of portfolio history before the first snapshot.

Architecture decisions are documented in [`docs/adr`](docs/adr).
