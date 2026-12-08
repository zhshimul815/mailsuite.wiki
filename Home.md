# MailSuite

**Free, MIT-licensed, open-source, self-hosted business email and booking for small teams.** It runs entirely on your own Cloudflare account: custom-domain mailboxes with a three-pane inbox, shared mailboxes, team roles, delivery reporting and suppression, and public booking pages with availability, slots, .ics files, and cancel/reschedule links.

Inbound mail uses Cloudflare Email Routing. Outbound mail uses your choice of Resend, Amazon SES, or Cloudflare Email Sending. One instance serves one team/workspace. There is no telemetry, no pro tier, and no hosted version in this repository.

- **Project page:** https://meetblogging.tech/open-source/mailsuite/
- **Repository:** https://github.com/zhshimul815/mailsuite
- **License:** MIT

## What it does

- **Email** — custom-domain mailboxes with aliases and plus addressing, a three-pane inbox with threaded conversations, folders and labels, full-text search, rich-text compose with attachments up to 25 MB, per-mailbox signatures, and delivery reporting with suppression lists.
- **Booking** — public pages at /book/[username] with event types, availability schedules, slot generation, confirmation emails with .ics attachments, and HMAC-signed manage links for cancel/reschedule.
- **Admin** — a setup wizard that connects Cloudflare, adds a domain, enables Email Routing, writes MX/SPF/DKIM/DMARC records, and verifies DNS without opening the Cloudflare dashboard; plus domains, providers, team roles, branding, quotas, stats, and audit logs.
- **PWA** — an installable mailbox app with offline reading, an offline compose outbox, and Web Push for new mail and booking notifications.
- **Free-tier capacity** — roughly 3,000–5,000 inbound emails per day and similar outbound on Cloudflare's free tier, for about 10–40 active mailboxes.

## Wiki contents

- [[Installation]] — deploy your own instance on Cloudflare
- [[Configuration]] — secrets, bindings, providers, and admin settings
- [[Email setup]] — domains, routing, DNS, and first mailbox
- [[Booking setup]] — event types, availability, and public booking pages
- [[API Reference]] — JSON API, auth, webhooks, and personal tokens
- [[FAQ]] — cost, limits, and common questions

## Out of scope

No file drive, no full calendar app or two-way Google/Outlook sync, no IMAP/POP/SMTP-submission access, no native mobile apps (the PWA is the mobile surface), no AI features, no multi-workspace or hosted SaaS mode (one instance = one team), no email import, and no newsletters or bulk sending.