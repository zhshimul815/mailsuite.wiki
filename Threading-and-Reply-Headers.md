# Threading and Reply Headers

MailSuite shows threaded conversations by default in its three-pane inbox (folders/nav, message list, reading pane).

How threading stays correct:

- Inbound mail is parsed with `postal-mime` in the Queue consumer, then threaded before folder placement, so replies land in the existing conversation instead of starting a new one.
- Compose supports reply, reply-all, and forward with correct `In-Reply-To` and `References` headers, so other mail clients thread MailSuite's replies properly too.
- Compose itself is a TipTap rich-text editor (lazy-loaded) with a plain-text toggle, To/Cc/Bcc chips, autocomplete, a From selector for accessible mailboxes and aliases, attachments up to 25 MB total, server-side drafts with autosave, and per-mailbox signatures.

Thread assignment builds on the same model: a thread can be assigned to a team member, and a heartbeat flag shows when another member is viewing or replying (best-effort, not a lock).

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)