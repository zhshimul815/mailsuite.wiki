# Installation

Deploy MailSuite on your own Cloudflare account. Prerequisites: Node.js, Wrangler, a Cloudflare account, and a domain on Cloudflare. Full steps: docs/deployment.md in the repository.

## One-click deploy

Use the **Deploy to Cloudflare** button in the repository README — it provisions the Worker, D1, R2, and Queues in your Cloudflare account. You still need to set the APP_SECRET and SETUP_TOKEN secrets and run the setup wizard (step 4 below). If you forked the repo, replace zhshimul815 in the button URL with your own GitHub user or organisation first.

## Manual install

```bash
git clone https://github.com/zhshimul815/mailsuite.git
cd mailsuite
npm install

# Create resources (names are fixed — the wizard, routing rules, and docs use them)
npx wrangler d1 create mailsuite-db
npx wrangler r2 bucket create mailsuite-files
npx wrangler queues create mailsuite-inbound
npx wrangler queues create mailsuite-outbound
npx wrangler queues create mailsuite-reminders
npx wrangler queues create mailsuite-dlq

# Secrets (use long random values; never commit them)
npx wrangler secret put APP_SECRET
npx wrangler secret put SETUP_TOKEN

# Migrations
npm run db:migrate:local    # local D1
npm run db:migrate:remote   # remote D1: wrangler d1 migrations apply mailsuite-db --remote

# Deploy (builds with OpenNext and deploys the App Worker; deploy the Email Worker too — see docs/deployment.md)
npm run deploy
```

Two Workers are deployed from this repo:

1. **App Worker** — the Next.js application, API, Queue consumers, and Cron handlers.
2. **Email Worker** — exports only an email() handler. It streams the raw message to R2, enqueues a job on the inbound Queue, and returns. Routing rules target this Worker by name; do not rename it after setup.

## First run

After deploy, open /setup on your Worker URL, enter the SETUP_TOKEN value once to create the owner account, then follow the wizard: connect Cloudflare, add a domain, verify DNS, choose a sending provider, send a test email, create the first mailbox. The token path closes permanently once the owner account exists.

## Local development

```bash
npm run dev
```

Local scripts in package.json: dev, build, lint, typecheck, test, test:core, test:email, test:booking, smoke:d1, preview:cf.

## Learn more

- Project page: https://meetblogging.tech/open-source/mailsuite/
- Repository: https://github.com/zhshimul815/mailsuite
- Next: [[Configuration]]