# Habanero

Habanero is a Cloudflare Worker that automatically syncs Fortnite hotfixes from the Epic Games API. It runs on a scheduled cron job to fetch the latest hotfix files and stores them in a D1 database and github repository for easy access and version tracking.

## Tracked Versions

The master branch is the default branch and contains the latest version of the hotfixes, so does the specific latest version branch.

- [version-38.10](https://github.com/simplyzetax/habanero/tree/version-38.10)
- [version-38.11](https://github.com/simplyzetax/habanero/tree/version-38.11)
- [version-39.00](https://github.com/simplyzetax/habanero/tree/version-39.00)
- [version-39.10](https://github.com/simplyzetax/habanero/tree/version-39.10)
- [version-39.11](https://github.com/simplyzetax/habanero/tree/version-39.11)
- [version-39.20](https://github.com/simplyzetax/habanero/tree/version-39.20)
- [version-39.30](https://github.com/simplyzetax/habanero/tree/version-39.30)
- [version-39.40](https://github.com/simplyzetax/habanero/tree/version-39.40)
- [version-39.50](https://github.com/simplyzetax/habanero/tree/version-39.50)
- [version-39.51](https://github.com/simplyzetax/habanero/tree/version-39.51)
- [version-40.00](https://github.com/simplyzetax/habanero/tree/version-40.00)
- [version-40.10](https://github.com/simplyzetax/habanero/tree/version-40.10)
- [version-40.20](https://github.com/simplyzetax/habanero/tree/version-40.20)
- [version-40.30](https://github.com/simplyzetax/habanero/tree/version-40.30)
- [version-40.40](https://github.com/simplyzetax/habanero/tree/version-40.40)
- [version-40.41](https://github.com/simplyzetax/habanero/tree/version-40.41)
- [version-41.00](https://github.com/simplyzetax/habanero/tree/version-41.00)
- [version-41.10](https://github.com/simplyzetax/habanero/tree/version-41.10)
- [version-41.20](https://github.com/simplyzetax/habanero/tree/version-41.20)
- [version-41.30](https://github.com/simplyzetax/habanero/tree/version-41.30)
- [version-42.00](https://github.com/simplyzetax/habanero/tree/version-42.00)
- [version-42.10](https://github.com/simplyzetax/habanero/tree/version-42.10)
- [version-42.20](https://github.com/simplyzetax/habanero/tree/version-42.20)
- [version-42.30](https://github.com/simplyzetax/habanero/tree/version-42.30)
- [version-42.40](https://github.com/simplyzetax/habanero/tree/version-42.40)
- [version-43.00](https://github.com/simplyzetax/habanero/tree/version-43.00)
- [version-43.10](https://github.com/simplyzetax/habanero/tree/version-43.10)
- [version-43.11](https://github.com/simplyzetax/habanero/tree/version-43.11)
- [version-44.00](https://github.com/simplyzetax/habanero/tree/version-44.00)
- [version-44.10](https://github.com/simplyzetax/habanero/tree/version-44.10)

## Features

- Automated hotfix synchronization via cron triggers
- Stores hotfix metadata and contents in D1 database
- Handles authentication with Epic Games API
- Batch processing to handle large datasets efficiently
- Conflict resolution for duplicate entries

## Web UI & API

The same Worker serves a web app and a public API on top of the stored hotfixes:

- **Explorer UI** (`/`): browse every file by version, full-text search, trace a single key's value across versions, diff two versions, and view aggregate analytics.
- **REST API** (`/api/*`): query versions, files, search, key history, diff, and stats as JSON.
- **OpenAPI docs** (`/api/`): interactive reference for the REST API.

## Architecture

- **Cloudflare Workers**: Serverless runtime for scheduled tasks and HTTP
- **Vite + React**: Single-page Explorer UI served as static assets
- **oRPC**: End-to-end type-safe API (typed RPC for the UI, REST + OpenAPI for everyone)
- **D1 Database**: SQLite database for storing hotfix data
- **Drizzle ORM**: Type-safe database queries and migrations
- **Workflows**: Long-running processes using Cloudflare Durable Objects

## Development

### Prerequisites

- Node.js 18 or later
- pnpm package manager
- Cloudflare account with Workers and D1 enabled

### Setup

1. Install dependencies:
   ```bash
   pnpm install
   ```

2. Configure your Cloudflare bindings in `wrangler.jsonc`:
   - KV namespace for caching credentials
   - D1 database for hotfix storage
   - Workflow bindings

3. Run database migrations:
   ```bash
   pnpm drizzle-kit migrate
   ```

4. Start the development server:
   ```bash
   pnpm dev
   ```

### Deployment

Deploy to Cloudflare Workers:
```bash
pnpm run deploy
```
## Cron Schedule

The worker runs on a 30-minute interval (`*/30 * * * *`) to check for new hotfixes and sync them to the database and git repository.