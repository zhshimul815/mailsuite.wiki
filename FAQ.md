# FAQ

## How much does MailSuite cost to run?

The product itself has no licence fee and no per-seat fee. Costs, if any, are the operator's Cloudflare plan, domain, and sending-provider usage. On Cloudflare's free tier, realistic capacity is about 3,000–5,000 inbound emails per day and similar outbound, for roughly 10–40 active mailboxes. Workers Paid ($5/mo) is required only if you select Cloudflare Email Sending as the provider.

## What are the free-tier walls?

The first wall is Queue operations (10,000/day free), the second is D1 writes (100,000/day), and the third is Workers requests (100,000/day). The admin overview shows free-tier meters (Workers requests, D1 storage, R2 storage) so the operator can see which wall is approaching. At about 75 KB average raw + attachments per mail, 10 GB of R2 is about 130,000+ stored emails.

## Which sending providers are supported?

Resend, Amazon SES, and Cloudflare Email Sending — selectable per domain. Resend free is 3,000/month and 100/day; a new Amazon SES account starts in the sandbox at 200/day to verified recipients only. See docs/providers.md.

## Does MailSuite replace Gmail / Outlook?

For a small team on its own domain, yes for day-to-day mail: custom-domain mailboxes, a three-pane inbox, search, labels, rules, shared mailboxes, and team roles. What it does not do: IMAP/POP/SMTP-submission access, email import, newsletters or bulk sending, a full calendar app, or two-way Google/Outlook sync.

## Is there a mobile app?

No native mobile apps — the PWA is the mobile surface. It is installable, precaches the app shell, lets you read previously loaded threads offline, queues offline compose to an on-device outbox that sends on reconnect, and supports an app badge with unread count plus Web Push for new mail and booking notifications. See docs/pwa.md.

## Can I rename MailSuite?

Yes. MailSuite is a working name stored as a single config value, APP_NAME, plus the admin branding settings — a rename is a config change, not a fork.

## How do I recover a locked-out instance?

See docs/deployment.md — it covers recovery/lockout, token rotation, and backup/restore. Backups export workspace JSON plus raw mail export from the admin panel.

## Is MailSuite really open source?

Yes — MIT licensed. The repository is https://github.com/zhshimul815/mailsuite and the project page is https://meetblogging.tech/open-source/mailsuite/.

## Where do I report a problem?

Open an issue using the templates in .github/ISSUE_TEMPLATE/, or a pull request using .github/pull_request_template.md. Keep changes scoped, run npm run lint, npm run typecheck, and npm test before submitting, and never include secrets, real API keys, or real mail content in issues, tests, or fixtures.