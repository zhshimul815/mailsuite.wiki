MailSuite tracks what happened after you pressed send.

## Provider events
Sending providers report events for delivered, bounced, complained, delayed, and failed messages. Each sent message gets a per-message delivery timeline in Sent, so you can see its state without leaving the inbox.

## Bounce notices and admin report
A bounce sends a notification to the sender's mailbox. Admins also get a delivery report per domain, provider, and day, plus per-provider success/failure in the stats views.

## Suppression list
Hard bounces and complaints add the recipient to a per-domain suppression list. Compose warns about a suppressed recipient and blocks by default; an admin can override.

## Undo window
Outbound flow is compose, then `POST /api/messages/send`, which creates the message row plus a job on the outbound Queue with a 5-second undo window before the provider adapter sends.

Project overview: https://meetblogging.tech/open-source/mailsuite/