# Failed Jobs and Queue Depths

MailSuite does its background work through Cloudflare Queues, and the admin panel exposes that machinery instead of hiding it:

- Queues: `mailsuite-inbound` (inbound processing), `mailsuite-outbound` (sending), `mailsuite-reminders` (reminders and webhook delivery), plus `mailsuite-dlq` as the dead-letter queue.
- The admin overview shows queue depths and failed jobs, alongside the audit log, storage breakdown, and free-tier usage meters, so an operator can see which wall is approaching.
- Cron Triggers run reminder dispatch every 15 minutes, hourly retries and cleanup, and daily rollups and purges at 03:00 UTC.

Why this matters on the free tier: Queues operations (10,000/day free) are the first capacity wall, ahead of D1 writes (100,000/day) and Workers requests (100,000/day). Realistic free-tier capacity is about 3,000–5,000 inbound emails/day and similar outbound before those limits bind. Watching queue depth is how you see that wall coming.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)