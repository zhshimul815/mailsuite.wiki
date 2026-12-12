# Search and Filters

MailSuite's three-pane inbox (folders and navigation, message list, reading pane) shows threaded conversations by default, with folders for Inbox, Sent, Drafts, Starred, Spam, Trash, and Archive.

## Search
Search runs over an indexed subject and sender first, then FTS5 full-text over subject, sender, and body text, with the body capped at 100 KB per message for indexing. Supported filters: from:, to:, in:, has:attachment, before:, after:, and label:. There is no attachment-content search and no fuzzy matching.

## Labels, rules, and lists
Labels are many-to-many per mailbox. Bulk actions, filters and rules, and block and allow lists help keep a shared mailbox organised; rules and spam scoring run in the inbound pipeline before a message is placed in its folder.

## Compose
The composer uses TipTap rich text (lazy-loaded) with a plain-text toggle, To/Cc/Bcc chips, address autocomplete, a From selector for accessible mailboxes and aliases, attachments up to 25 MB total, server-side drafts with autosave, per-mailbox signatures, and reply, reply-all, and forward with correct In-Reply-To and References headers.

## Safety
HTML mail is sanitised against an allowlist, remote images are blocked by default, mail rendering is sandboxed, and attachment types carry warnings.

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)