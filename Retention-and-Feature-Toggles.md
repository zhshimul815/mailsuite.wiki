# Retention and Feature Toggles

Admin settings are stored in the D1 `settings` table and take effect without a redeploy.

## Retention

- Trash auto-purge: 30 days by default.
- Spam retention days: admin-configurable.
- Draft cleanup days: admin-configurable; expired drafts are removed by the daily Cron job.
- The daily Cron (03:00 UTC) also runs the stats rollup, storage recalculation, trash/spam purge, and expired draft/OTP/invite/session cleanup.

## Feature toggles

- Booking off: hides all booking UI and disables public booking pages.
- Catch-all off (per domain): unmatched local parts are accepted-then-discarded with a stats counter instead of delivered to the catch-all mailbox.
- Shared mailboxes off: hides shared-mailbox affordances.
- Staff mailbox creation off: staff cannot self-serve mailbox creation (admins still can).
- Web push notifications off: disables Web Push for the workspace.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)