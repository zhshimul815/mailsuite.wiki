# Rendering Safety

Email HTML is untrusted input. MailSuite renders messages defensively.

## Protections

- **HTML sanitisation** — message HTML is sanitised against an allowlist before display.
- **Remote images blocked by default** — tracking pixels and remote content do not load until the reader allows them.
- **Sandboxed rendering** — mail is rendered in a sandbox so message markup cannot reach the app around it.
- **Attachment warnings** — risky attachment types are flagged before download.

## Why remote images are blocked

A remote image tells the sender when and where a message was opened. Blocking by default keeps reading private; loading images for a trusted sender is the reader's choice.

## What this does not do

Rendering safety is not spam filtering and not antivirus. Folders, filters/rules and block/allow lists handle unwanted mail organisation; attachments should still be treated with normal caution.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also Security and Search and Filters.