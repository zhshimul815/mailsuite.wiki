# Per Domain Sending Providers

MailSuite does not force one outbound provider for the whole instance. The sending provider is chosen **per domain**.

## The three providers

- **Resend** — API-key based; free plan is 3,000 emails/month and 100/day.
- **Amazon SES** — a new SES account starts in the sandbox at 200/day to verified recipients only, until production access is granted.
- **Cloudflare Email Sending** — uses the `send_email` binding and requires Workers Paid.

## How selection works

Each domain in the admin UI carries its own provider choice and its own encrypted credentials, so a transactional domain can send through SES while a team domain sends through Resend, inside the same instance. Delivery reporting (delivered, bounced, complained, delayed, failed) is tracked per message, with an admin delivery report per domain, provider, and day. Hard bounces and complaints feed a per-domain suppression list.

Outbound flow: compose, then `POST /api/messages/send` creates the message row and a job on the outbound Queue (with a 5-second undo window), the provider adapter sends, a `send_log` entry is written, and provider delivery events update `delivery_status`.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also the wiki pages on Providers, Outbound Sending Queue, and Delivery Reporting.