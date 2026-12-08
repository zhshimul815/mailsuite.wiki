# API Reference

Full reference: docs/api.md in the repository — JSON API: auth, mailboxes, messages, send, bookings, public endpoints, provider event webhooks, personal API tokens, and outbound webhooks (HMAC).

## Auth

- Passwordless session auth (6-digit OTP / magic link) for the dashboard.
- **Personal API tokens** for programmatic access — create them in the admin UI and pass them as a bearer token.
- The setup-token bootstrap (/setup) closes permanently once the owner account exists.

## Mail

- **Mailboxes** — list mailboxes and aliases, resolve addresses (exact, alias, plus, catch-all).
- **Messages** — list, read, and search messages; FTS5 full-text search with from:, to:, in:, has:attachment, before:, after:, and label: filters.
- **Send** — POST /api/messages/send creates the message row plus a job on the outbound Queue (with a 5-second undo window); the provider adapter sends it and a send_log entry records the outcome. Provider delivery events update delivery_status.

## Bookings

- Public slot and booking endpoints behind /book/[username] pages.
- Owner endpoints for event types, availability, and booking management (cancel, mark no-show).
- Manage links at /book/manage/[signedToken] use HMAC-signed tokens.

## Webhooks

- **Outbound webhooks (HMAC)** — subscribe to events such as mail.received; payloads are signed so your receiver can verify them. See docs/extending.md.
- **Provider event webhooks** — Resend/SES delivery events feed the per-message delivery timeline and the admin delivery report.

## Extending

docs/extending.md documents the SendingProvider interface (add a sending provider), webhook subscriptions, theming tokens, and API tokens. MailSuite is an original build — Mailflare was feature inspiration only; no code, copy, or assets from it are used (see THIRD_PARTY.md).

Project page: https://meetblogging.tech/open-source/mailsuite/