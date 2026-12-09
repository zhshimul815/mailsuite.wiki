# Deployment

A condensed version of `docs/deployment.md` in the MailSuite repository. MailSuite is a self-hosted email and booking workspace that runs entirely in your own Cloudflare account.

## Prerequisites

- A **Cloudflare account** (free)
- A **domain on Cloudflare**
- **Node.js and npm**
- **Wrangler** (Cloudflare's CLI)
- A sending provider: **Resend**, **Amazon SES**, or **Cloudflare Email Sending**

## Cloudflare resources

MailSuite uses fixed resource names. Create them exactly as named:

| Resource | Name | Type |
|---|---|---|
| Database | `mailsuite-db` | D1 |
| File storage | `mailsuite-files` | R2 |
| Inbound queue | `mailsuite-inbound` | Queue |
| Outbound queue | `mailsuite-outbound` | Queue |
| Reminders queue | `mailsuite-reminders` | Queue |

## 1. Clone and install

```bash
git clone https://github.com/zhshimul815/mailsuite.git
cd mailsuite
npm install
```

## 2. Log in to Cloudflare

```bash
npx wrangler login
```

## 3. Create the resources

```bash
npx wrangler d1 create mailsuite-db
npx wrangler r2 bucket create mailsuite-files
npx wrangler queues create mailsuite-inbound
npx wrangler queues create mailsuite-outbound
npx wrangler queues create mailsuite-reminders
```

## 4. Set secrets — never commit them

```bash
npx wrangler secret put APP_SECRET
npx wrangler secret put SETUP_TOKEN
```

- `APP_SECRET` — a long random secret for signing sessions.
- `SETUP_TOKEN` — the token that gates the `/setup` wizard. Keep it secret; anyone with it can run setup while no owner exists.

## 5. Migrate the database and deploy

```bash
npm run db:migrate:remote
npm run deploy
```

Then deploy the Email Worker as well — it handles inbound mail via Cloudflare Email Routing. The setup wizard guides this step.

## 6. Run the setup wizard

Open your install and go to `/setup`:

1. Enter your **SETUP_TOKEN**.
2. Enter your **Cloudflare API token**, Account ID, and Zone ID.
3. Choose your **domain**.
4. Set up **routing and DNS** — the wizard creates the MX records and routing rules, and deploys the Email Worker.
5. Choose a **sending provider** (Resend, SES, or Cloudflare Email Sending) and enter its credentials.
6. Run the **test send** to confirm outbound mail works.
7. Create the **first mailbox** and owner account.

The wizard polls DNS every 10 seconds during verification, and its state is saved in `setup_pending`, so refreshing the page does not lose progress.

## Recovery flow

If you lose access to the owner account, `/setup` returns 404 once an owner exists — that is by design. To recover:

1. Set a new `SETUP_TOKEN` secret.
2. Set `RECOVERY_MODE` (as a secret or variable, as documented in `docs/deployment.md`).
3. Redeploy.
4. Open `/setup` again — it re-opens for **owner recovery only**.
5. Complete the recovery steps, then remove `RECOVERY_MODE` and redeploy.

## See also

- [Troubleshooting](Troubleshooting) — /setup 404, OTP mail, DNS, and test-send failures
- [Deliverability](Deliverability) — SPF, DKIM, DMARC, and reputation

---

Project page: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)
