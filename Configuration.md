# Configuration

Full reference: docs/configuration.md in the repository.

## Secrets and bindings

| Item | Where |
|---|---|
| APP_NAME | Single config value for the working name; admin branding can override the displayed name |
| APP_SECRET | Worker secret. Key material for AES-GCM encryption of stored provider keys and the Cloudflare API token |
| SETUP_TOKEN | Worker secret. One-time bootstrap token for /setup; the token path closes permanently once the owner account exists |
| D1 binding | Database mailsuite-db |
| R2 binding | Bucket mailsuite-files |
| Queue bindings | mailsuite-inbound, mailsuite-outbound, mailsuite-reminders |
| send_email binding | Optional; only for the Cloudflare Email Sending provider; requires Workers Paid |

Provider keys (Resend, SES) and the Cloudflare API token are entered in the admin UI / setup wizard, stored AES-GCM-encrypted in D1, and write-only in the UI.

## Sending providers

Outbound mail uses your choice of provider, selectable per domain:

- **Resend** — free plan is 3,000/month and 100/day.
- **Amazon SES** — a new account starts in the sandbox at 200/day to verified recipients only.
- **Cloudflare Email Sending** — uses the send_email binding; requires Workers Paid ($5/mo).

See docs/providers.md for setup, DNS records, and deliverability notes for each provider.

## Day-to-day settings

Branding, quotas, retention, feature toggles, booking page branding, locale defaults, and scoped custom CSS are changed in the admin settings UI without a redeploy. App name, logo, favicon, accent colour, default theme, email defaults, enforced domain footer, and storage quotas all live there.

## Team and access

Auth is passwordless: 6-digit OTP and magic link by email, plus the setup-token bootstrap for first run. Roles are owner / admin / staff, with a per-mailbox access matrix (full / read_only). Staff are invited by the owner; mailboxes can be shared, threads can be assigned to a member, and a heartbeat flag shows when another member is viewing or replying.

## Storage and retention

Raw .eml files, attachments, large HTML bodies, branding assets, and exports live in R2. Per-mailbox storage quotas are admin-set, with warnings at 80% and 100% — inbound mail is never bounced for quota. Retention and purge rules are set in admin settings.

## Learn more

- Project page: https://meetblogging.tech/open-source/mailsuite/
- Next: [[Email setup]]