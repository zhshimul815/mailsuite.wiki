# Email setup

## Add a domain

The setup wizard does this without opening the Cloudflare dashboard after the token step: paste one scoped Cloudflare API token, add a domain, enable Email Routing, write MX/SPF/DKIM/DMARC records, verify DNS, choose a sending provider, send a test email, and create the first mailbox. See docs/email-routing.md for the token scopes, routing rules, catch-all, and DNS automation details.

## How inbound mail flows

```
Sender → Cloudflare Email Routing (MX) → routing rule → Email Worker email()
  → raw message to R2 (raw/<domain>/<yyyy-mm>/<messageId>.eml)
  → enqueue job on the inbound Queue
Queue consumer (App Worker):
  → fetch raw from R2 → postal-mime parse → resolve mailbox (exact, alias, plus, catch-all)
  → threading → insert message (D1) → attachments to R2 → rules/spam scoring → folder
  → unread counters + stats → webhooks (mail.received)
```

## Mailboxes

- **Custom-domain mailboxes:** primary addresses, aliases, plus addressing (name+tag@domain), and an optional per-domain catch-all mailbox.
- **Three-pane inbox** modelled on the shadcn/ui Mail example: folders/nav, message list, reading pane; threaded conversations by default.
- **Folders:** Inbox, Sent, Drafts, Starred (flag), Spam, Trash, Archive. Labels (many-to-many, per mailbox), bulk actions, filters/rules, block/allow lists.
- **Search:** indexed subject/sender search, then FTS5 full-text over subject, sender, and body text (body capped at 100 KB per message for indexing) with from:, to:, in:, has:attachment, before:, after:, and label: filters. No attachment-content search, no fuzzy matching.
- **Compose:** TipTap rich text (lazy-loaded) with plain-text toggle, To/Cc/Bcc chips, autocomplete, From selector for accessible mailboxes/aliases, attachments up to 25 MB total, server-side drafts with autosave, per-mailbox signatures, reply/reply-all/forward with correct In-Reply-To and References headers.

## Delivery reporting and suppression

Provider events for delivered, bounced, complained, delayed, and failed; a per-message delivery timeline in Sent; bounce notification to the sender's mailbox; and an admin delivery report per domain/provider/day. Hard bounces and complaints add the recipient to a per-domain suppression list — compose warns and blocks by default (admin-overridable).

## Rendering safety

HTML is sanitised against an allowlist, remote images are blocked by default, mail rendering is sandboxed, and attachment type warnings are shown.

## Deliverability

SPF, DKIM, and DMARC are explained in plain language in docs/deliverability.md. The wizard writes the records for you, but reputation still depends on sending behaviour — MailSuite never sends bulk mail or newsletters, which is by design.

Project page: https://meetblogging.tech/open-source/mailsuite/