# Reply All and Forwarding

MailSuite's compose supports reply, reply-all, and forward from any thread.

## Correct threading headers

Replies carry correct `In-Reply-To` and `References` headers, so other mail clients thread the conversation properly. Inbound threading uses the same headers when messages arrive.

## Compose basics

- TipTap rich text editor (lazy-loaded) with a plain-text toggle.
- To / Cc / Bcc recipient chips with autocomplete.
- From selector for the mailboxes and aliases you can access.
- Server-side drafts with autosave, and per-mailbox signatures.

## Sending

Sending goes through your chosen provider (Resend, Amazon SES, or Cloudflare Email Sending) via the outbound Queue, with a 5-second undo-send window. Delivery events (delivered, bounced, complained, delayed, failed) appear on the message's delivery timeline in Sent.

## Related

- Project overview: https://meetblogging.tech/open-source/mailsuite/
- See also the Compose and Drafts and Threading and Reply Headers wiki pages.