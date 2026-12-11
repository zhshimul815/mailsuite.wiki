# Local Development

This page is for contributors and self-hosters running MailSuite from source. MailSuite is a single Cloudflare Worker (Hono + TypeScript) with a React front end, using D1 for data, R2 for attachments and raw messages, a Queue for background jobs, and a 15-minute cron trigger. The project home is [meetblogging.tech/open-source/mailsuite](https://meetblogging.tech/open-source/mailsuite/).

## Prerequisites

- Node.js 20 or newer
- A Cloudflare account for deploying; local development works without one for most features
- Wrangler, installed as a dev dependency

## Clone and install

```bash
git clone https://github.com/zhshimul815/mailsuite.git
cd mailsuite
npm install
```

## Environment variables

Copy the example file and fill in local values:

```bash
cp .env.example .env
```

The important variables include `APP_URL`, `JWT_SECRET`, `ENCRYPTION_KEY`, and the initial admin credentials; provider keys (Resend, Amazon SES, or Cloudflare Email Sending) are added when you want to send real mail. In production these are set as Worker secrets with `wrangler secret put`, never committed. See [[Configuration]] for the full list and [[Security]] for how secrets and stored provider credentials are protected.

## Database migrations

Schema lives in numbered SQL files under `migrations/`:

```bash
npx wrangler d1 migrations apply mailsuite-db --local
npx wrangler d1 migrations apply mailsuite-db --remote
```

Apply local migrations before the first run. The seed data creates the initial admin/workspace state used by the setup flow; when you change the schema, add a new numbered migration instead of editing an applied one.

## Run it locally

```bash
npm run dev
```

Wrangler's local runtime simulates D1, R2, and the queue, so the inbox, booking pages, and admin area all work locally. Things that need the real internet — receiving mail through Cloudflare Email Routing, provider delivery webhooks, and sending through a provider — require a deployed instance on a real domain; see [[Deployment]] and [[Email Routing]]. For UI and API work, local mode is enough.

## Build and checks

```bash
npm run build       # build front end and Worker bundle
npm run typecheck   # TypeScript checks
npm run lint        # linting
npm test            # test suite
```

Run typecheck, lint, and tests before opening a pull request. The React app is built with Vite and served as static assets by the same Worker, so one deploy ships the whole product.

## Project layout

- `src/` — Worker entry point: API routes, inbound email handler, queue consumer, cron handler
- `web/` — React front end (inbox, booking pages, admin)
- `migrations/` — D1 schema migrations
- `docs/` — the Markdown guides mirrored by this wiki
- `wrangler.jsonc` — bindings for D1, R2, Queue, cron, and the Email Routing handler

## Deploying your build

```bash
npm run deploy
```

Before deploying an upgrade, export a backup and apply remote migrations first — see [[Backup and Export]] for the routine and [[Deployment]] for the production checklist.

## Related pages

- [[Installation]] — one-click and manual installs
- [[Configuration]] — every environment variable explained
- [[API Reference]] — endpoints to exercise while testing
- [[Extending]] — API keys, webhooks, and plugins
