# Inbound Pipeline

MailSuite receives mail through Cloudflare Email Routing. There is no IMAP/POP server to run.

## Flow

1. Sender delivers to Cloudflare Email Routing (MX records).
2. A routing rule sends the message to the lightweight Email Worker.
3. The Email Worker streams the raw message to R2 as a .eml file and enqueues a job on the inbound Queue.
4. The App Worker's Queue consumer fetches the raw mail, parses it with postal-mime, resolves the mailbox (exact address, alias, plus addressing, then catch-all), threads the conversation, stores the message in D1, puts attachments in R2, applies rules and spam scoring, and places it in a folder.
5. Unread counters and stats update, and a mail.received webhook can fire.

## Notes

- Two Workers are deployed: the App Worker and the Email Worker. Do not rename the Email Worker after setup, because routing rules target it by name.
- Raw mail stays in your own R2 bucket.

## Related

- Email Routing
- Architecture
- Webhooks

Project overview: https://meetblogging.tech/open-source/mailsuite/