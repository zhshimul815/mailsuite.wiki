# Enforced Domain Footer

Admins can set an HTML footer or disclaimer that is appended to all outbound mail on a domain.

## How it works

- The footer is configured per domain in the admin email defaults, with a per-domain on/off switch.
- It is appended at send time, below the sender's own signature.
- Staff cannot edit or remove it — that is the point of "enforced".
- A separate default signature/footer can be applied to new mailboxes, and a per-mailbox signature overrides that default. The enforced domain footer still applies underneath.

## When to use it

Legal disclaimers, company registration lines, or a standard sign-off that must appear on every message leaving the domain, whoever sends it.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)