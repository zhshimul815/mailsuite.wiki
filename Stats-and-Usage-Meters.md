# Stats and Usage Meters

The admin panel shows how the instance is used, so free-tier limits are visible before they bite.

## What is shown

- Inbound and outbound charts over 7, 30 and 90 days
- Per-domain split of mail volume
- Per-provider success and failure counts
- Mailbox storage against quota
- Booking counts
- Free-tier usage meters for the underlying Cloudflare resources
- Queue depths and failed jobs
- Storage breakdown

## Reading the meters

- Storage near quota: check the largest mailboxes first; quota warnings appear at 80% and 100%, and inbound mail is never bounced for quota.
- Provider failures rising: check the delivery report per domain/provider/day and the suppression list before changing providers.
- Queue depth growing: look at failed jobs for a repeating error rather than retrying blindly.

Stats sit alongside the audit log in the admin area, so usage changes can be matched to who changed what.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also Admin and Stats, Cost and Capacity, and Audit Log.