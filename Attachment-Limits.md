# Attachment Limits

## Sending

- Attachments up to **25 MB total** per message in compose.
- Attachment type warnings flag risky file types before sending.

## Receiving

- Inbound mail arrives through Cloudflare Email Routing, whose per-message size is about 25 MB.
- Attachments are stored in R2; the raw `.eml` is kept in R2 as well.
- Search indexes subject, sender, and body text (body capped at 100 KB per message for indexing). Attachment contents are not searched.

## Storage

At roughly 75 KB average raw mail plus attachments, the 10 GB free R2 allowance holds about 130,000 stored emails. Per-mailbox storage quotas can be set by an admin, with warnings at 80% and 100%; inbound mail is never bounced for quota.

## Related

- Project overview: https://meetblogging.tech/open-source/mailsuite/
- See also the Signatures and Attachments and Storage Quotas wiki pages.