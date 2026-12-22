# Search Operators

MailSuite search runs in two layers: indexed subject and sender search first, then FTS5 full-text search over subject, sender, and body text, with the indexed body capped at 100 KB per message.

Filters narrow results further: from:, to:, in:, has:attachment, before:, after:, and label:. For example, combining from: with has:attachment finds every file a sender has sent you, and before:/after: bound the date range.

Two limits are deliberate: attachment contents are not searched, and there is no fuzzy matching — results are exact, which keeps search fast on the Cloudflare Free Tier.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)