# Architecture

MailSuite is a Next.js 16 (App Router) and TypeScript application running on Cloudflare Workers via OpenNext, with D1 as the database and R2 for raw messages, attachments, large HTML bodies, branding assets, and exports. One instance serves one team or workspace; there is no telemetry, no pro tier, and no hosted version in the repository.

## Two Workers
1. **App Worker** — the Next.js application, API, Queue consumers, and Cron handlers.
2. **Email Worker** — exports only an email() handler. It streams the raw message to R2, enqueues a job on the inbound Queue, and returns. Cloudflare Email Routing rules target this Worker by name, so do not rename it after setup.

## Inbound flow
Sender, then Cloudflare Email Routing (MX), then the routing rule, then the Email Worker, which stores the raw message in R2 and enqueues a job. The Queue consumer in the App Worker fetches the raw message, parses it with postal-mime, resolves the mailbox (exact address, alias, plus addressing, or catch-all), threads the conversation, stores the message in D1 and attachments in R2, applies rules and spam scoring, places it in a folder, updates unread counters and stats, and fires webhooks.

## Outbound flow
Compose, then the send API creates a message row plus a job on the outbound Queue (with a 5-second undo window). A provider adapter sends through Resend, Amazon SES, or Cloudflare Email Sending, and provider delivery events update the message delivery status.

## Scheduled work
Cron Triggers dispatch booking reminders every 15 minutes, run hourly retries and cleanup, and daily rollups and purges at 03:00 UTC.

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)