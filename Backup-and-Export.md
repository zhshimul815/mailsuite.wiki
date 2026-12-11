# Backup and Export

MailSuite is self-hosted, so your mail and bookings live in infrastructure you control: a Cloudflare D1 database for structured data and an R2 bucket for attachments and raw messages. The project home is [meetblogging.tech/open-source/mailsuite](https://meetblogging.tech/open-source/mailsuite/). This page explains the built-in export, what it contains, and how to back up the underlying storage so you can restore or migrate.

## Built-in workspace export

Admins can export the workspace from the admin area. The export produces:

- A **JSON snapshot of the workspace** — settings, mailboxes, users, event types, bookings, and message metadata.
- The **raw messages and attachments** referenced by that snapshot, so the export is a complete copy rather than a summary.

Use the export before major changes (provider switch, domain change, upgrade), when migrating to a new Cloudflare account, or simply as a periodic archive you keep outside Cloudflare. Because the export contains full message content, store it somewhere access-controlled and treat it like the mailbox itself. See [[Security]].

## What lives where

Understanding the storage split matters for backup:

| Data | Storage |
| --- | --- |
| Users, mailboxes, settings, bookings, message metadata, threads | D1 (`mailsuite-db`) |
| Attachments and raw `.eml` message files | R2 (`mailsuite-attachments`) |
| In-flight jobs (reminders, webhook deliveries) | Cloudflare Queue (`mailsuite-jobs`) |

A backup that only copies D1 loses attachment bytes; a backup that only copies R2 loses the index that makes messages findable. Back up both, ideally at the same moment.

## Backing up D1

Wrangler can export the database to a SQL file:

```bash
npx wrangler d1 export mailsuite-db --remote --output=mailsuite-backup.sql
```

Keep dated copies. D1 also supports point-in-time recovery (Time Travel) on Cloudflare's side, which is useful for accidental deletions, but an export you hold yourself protects against account-level problems too. Restore by applying the SQL to a fresh database and pointing `wrangler.jsonc` at it; see [[Deployment]].

## Backing up R2

Copy the bucket contents with an S3-compatible tool using R2 API credentials, for example:

```bash
rclone sync r2:mailsuite-attachments ./mailsuite-attachments-backup
```

Attachments are content that rarely changes after arrival, so incremental syncs after the first copy are small.

## A sensible routine

1. **Before every upgrade:** run the workspace export and a D1 export; note the MailSuite version you are leaving.
2. **Weekly (or daily for busy mailboxes):** D1 export plus R2 sync to storage outside Cloudflare.
3. **Test restores occasionally:** restore into a scratch D1 database and confirm the inbox loads. An untested backup is a hope, not a backup.
4. **Protect the copies:** encrypt archives at rest and limit who can read them — they contain everyone's mail.

## Migrating to a new account or domain

1. Deploy MailSuite in the target account and apply migrations ([[Installation]]).
2. Import the D1 export and copy the R2 objects across.
3. Update `APP_URL` and provider/DNS configuration for the new domain ([[Configuration]], [[Email setup]]).
4. Re-verify SPF, DKIM, and DMARC before sending from the new setup ([[Deliverability]]).
5. Keep the old instance running read-only until inbound mail is confirmed flowing to the new one.

## Related pages

- [[Deployment]] — the resources a deployment consists of
- [[Configuration]] — environment variables that must match a restored instance
- [[Troubleshooting]] — diagnosing storage and delivery problems
