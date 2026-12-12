# Admin and Stats

The admin overview shows how the instance is running and how close it is to Cloudflare free-tier limits, so an operator can see which wall is approaching.

## Statistics
Inbound and outbound charts over 7, 30, and 90 days, a per-domain split, per-provider success and failure, mailbox storage against quota, booking counts, and free-tier usage meters for Workers requests, D1 storage, and R2 storage.

## Delivery reporting
Provider events for delivered, bounced, complained, delayed, and failed messages feed a per-message delivery timeline in Sent, a bounce notification to the sender's mailbox, and an admin delivery report per domain, provider, and day. Hard bounces and complaints add the recipient to a per-domain suppression list; compose warns and blocks sending to suppressed addresses by default, and an admin can override.

## Quotas
Per-mailbox storage quotas are set by an admin, with warnings at 80% and 100%. Inbound mail is never bounced because of quota.

## Operations
The admin area also shows the audit log, queue depths and failed jobs, and a storage breakdown. Backup and export cover a workspace JSON export plus raw mail export. A danger zone offers purge trash and wipe instance.

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)