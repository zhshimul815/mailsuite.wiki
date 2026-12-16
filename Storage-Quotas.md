# Storage Quotas

Each mailbox has a per-mailbox quota set by an admin. Warnings appear at 80% and 100% of the quota.

Inbound mail is never bounced for quota, so a full mailbox does not cause incoming mail to be rejected for that reason.

## Where mail is stored

- Raw `.eml` files and attachments are stored in R2.
- Data is stored in D1.

## Free-tier context

R2 includes 10 GB free, which works out to roughly 130,000+ stored emails at an average of about 75 KB each.

Admin stats show mailbox storage against quota, along with free-tier meters, so operators can see usage before it becomes a problem.

Learn more on the meetBlogging showcase page: https://meetblogging.tech/open-source/mailsuite/
