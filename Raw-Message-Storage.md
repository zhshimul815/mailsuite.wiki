# Raw Message Storage

MailSuite keeps the original raw message for every inbound email, stored as an `.eml` file in Cloudflare R2.

## Inbound path

1. Cloudflare Email Routing matches a routing rule and invokes the Email Worker.
2. The Email Worker streams the raw message to R2 at `raw/<domain>/<yyyy-mm>/<messageId>.eml`, enqueues a job on the inbound Queue, and returns.
3. The Queue consumer in the App Worker fetches the raw file from R2, parses it with `postal-mime`, resolves the mailbox (exact address, alias, plus addressing, then catch-all), threads the conversation, inserts the message into D1, stores attachments in R2, applies rules and spam scoring, and places the message in a folder.

## What lives where

- **R2** — raw `.eml` files, attachments, large HTML bodies, branding assets, exports.
- **D1** — message metadata, threads, folders, labels, and the search index (subject/sender plus FTS5 full-text, body capped at 100 KB per message for indexing).

At roughly 75 KB average raw size plus attachments per mail, the 10 GB free R2 tier holds on the order of 130,000 stored emails. Backup and export cover the workspace JSON plus raw mail export.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also the wiki pages on Inbound Pipeline, Architecture, and Backup and Export.