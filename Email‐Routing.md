# Email Routing and the Cloudflare Connection

Inbound mail reaches MailSuite through Cloudflare Email Routing. The setup wizard automates routing and DNS through the Cloudflare API after the operator pastes one scoped API token. After that step, the operator does not need to open the Cloudflare dashboard for routine domain, mailbox, or DNS work.

## The one manual step: a scoped API token

Create a Cloudflare API token with exactly these scopes. The wizard shows this list with a copy-paste walkthrough.

| Scope | Permission | Why |
|---|---|---|
| Account · Workers Scripts | Edit | Verify the app and Email Worker are deployed; read plan capability |
| Account · D1 | Read | Health checks |
| Account · Email Sending | Edit | Onboard domains for Cloudflare Email Sending (only if that provider is chosen) |
| Zone · DNS | Edit | Create/verify MX, SPF, DKIM, DMARC records |
| Zone · Email Routing Rules | Edit | Enable routing; create per-mailbox and catch-all rules |
| Zone · Email Routing Addresses | Edit | Required by the Email Routing APIs |
| Zone · Zone | Read | List zones; match domains to zones |

Token handling: stored AES-GCM-encrypted in D1 (key material from the `APP_SECRET` Worker secret), never logged, never sent to the client after save (the UI shows only the last 4 characters and a status). On save, the app runs a permission self-test — list zones, read one zone's DNS, read routing settings — and reports pass/fail per capability; a failure names the exact permission to add.

## What enabling routing writes

When you add a domain and click "Set up automatically" (wizard steps 3–4), the app, through the API:

1. Enables Email Routing for the zone.
2. Writes the MX records: `route1.mx.cloudflare.net`, `route2.mx.cloudflare.net`, `route3.mx.cloudflare.net` (priorities per Cloudflare).
3. Writes or merges the SPF record: `v=spf1 include:_spf.mx.cloudflare.net include:<provider include> ~all`. If an SPF record already exists, the wizard merges it and shows a diff before writing. There is only one SPF record per domain; the 10-lookup limit is checked.
4. Leaves the catch-all off by default.
5. Verifies each record with a live checklist (MX ×3, SPF, routing status), polling DNS and the Cloudflare API until green. The domain stays in `setup_pending` until verification passes; the wizard is resumable.

Warning: if the domain already has MX records pointing elsewhere (for example Google Workspace or Microsoft 365), the wizard warns that existing mail delivery will break and requires explicit confirmation before replacing them. Replacing MX is the migration — mailbox content import is out of scope.

Later wizard steps add the sending provider's DKIM records and the DMARC record. Records and rules the product creates are tracked in `dns_records_managed`. Removing a domain deletes exactly those records and its routing rules, after a typed confirmation.

## Routing rules

| Rule | Created when | Target |
|---|---|---|
| Per-mailbox rule | A mailbox is created (wizard step 7, or later in Admin → Mailboxes) | That address → the Email Worker |
| Catch-all rule | Catch-all is enabled for the domain and a catch-all mailbox is designated | All unmatched local parts on the domain → the Email Worker |

The Email Worker name is fixed at deploy time. Routing rules target it by name; renaming the Email Worker after setup breaks routing. The admin health check verifies the target Worker exists.

## Catch-all behaviour

- One mailbox per domain may be flagged catch-all, designated on the domain.
- With catch-all on: unmatched local parts deliver to the catch-all mailbox.
- With catch-all off: the Email Worker still accepts mail routed to it, and unknown recipients are accepted-then-discarded with a stats counter. This avoids backscatter; the product does not generate bounce messages for unknown local parts.
- Toggle: Admin → Settings (feature toggle, per domain) and Admin → Domains (catch-all designation).

## Addressing resolved by the consumer

Routing gets mail to the Email Worker. The inbound Queue consumer then resolves the recipient in this order:

1. Exact mailbox address.
2. Alias → its target mailbox. Aliases are also selectable as From in compose if the user has access to the target mailbox.
3. Plus addressing: `name+tag@domain` delivers to `name@domain` automatically; the tag is stored on the message for filtering. No configuration is needed.
4. Catch-all mailbox, if the domain has one designated and enabled.

Then: threading, attachment storage in R2, spam scoring and user filters, folder placement (Inbox or Spam), unread counters, stats, and `mail.received` webhooks.

Size limit: Cloudflare Email Routing rejects messages above ~25 MB upstream, before the Email Worker runs.

## Spam handling before the app

Cloudflare Email Routing performs upstream spam and virus checks; messages Cloudflare rejects never reach the Email Worker. Inside the app, a lightweight scorer applies blocklist/allowlist and basic heuristics for initial folder placement. This is basic filtering, not a trained classifier. Per-mailbox user rules are documented in the product settings.

## Troubleshooting routing

- DNS checks stuck on pending: propagation delay. The wizard keeps polling; use "Re-check now". Confirm the zone is in the same Cloudflare account the token belongs to.
- A capability fails the token self-test: the error names the missing scope. Add it to the token in Cloudflare, or replace the token in Admin → Cloudflare connection.
- Mail arrives for some addresses but not a new mailbox: confirm the mailbox was created in the admin UI (which creates its routing rule) and check the rule list in Admin → Cloudflare connection.
- All inbound mail stopped after a rename or redeploy: check that the Email Worker still exists under its original name.

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)
