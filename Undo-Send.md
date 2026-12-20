# Undo Send

Hitting send on the wrong email is common; MailSuite builds a short undo window into the outbound path instead of sending instantly.

## How it works
When you compose and send, MailSuite writes the message row and enqueues a job on the outbound Queue with a 5-second undo window. During that window the message has not left your instance, so undoing simply stops the queued job. After the window, the provider adapter sends the mail and a `send_log` entry records the attempt.

## What happens after sending
Delivery reporting takes over: provider events for delivered, bounced, complained, delayed, and failed update the message's `delivery_status`, and the per-message timeline is visible in Sent. A bounce also sends a notification to the sender's mailbox. Hard bounces and complaints add the recipient to the per-domain suppression list, and compose warns and blocks sending to suppressed addresses by default (an admin can override).

## Providers
Outbound mail uses your choice of Resend, Amazon SES, or Cloudflare Email Sending, selected per domain. The undo window works the same regardless of provider because it sits in the queue before any provider is called.

## Related compose safety
Compose supports To/Cc/Bcc chips, autocomplete, a From selector for accessible mailboxes and aliases, attachments up to 25 MB total, server-side drafts with autosave, per-mailbox signatures, and reply/reply-all/forward with correct `In-Reply-To` and `References` headers.

Project overview: https://meetblogging.tech/open-source/mailsuite/