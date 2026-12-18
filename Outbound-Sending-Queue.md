# Outbound Sending Queue

Sending in MailSuite is queued, not instant. That is deliberate.

## Flow

1. You compose and press send.
2. MailSuite writes the message row and puts a job on the outbound Queue, with a 5-second undo window.
3. After the window, the provider adapter sends through your chosen provider: Resend, Amazon SES, or Cloudflare Email Sending. Provider choice is per domain.
4. A send_log entry records the attempt, and provider delivery events update the delivery status.

## Why queued

- The undo window catches "sent to the wrong person" mistakes.
- Provider events (delivered, bounced, complained, delayed, failed) feed the per-message delivery timeline in Sent.
- Hard bounces and complaints add the recipient to the per-domain suppression list.

## Related

- Providers
- Delivery Reporting
- Suppression List

Project overview: https://meetblogging.tech/open-source/mailsuite/