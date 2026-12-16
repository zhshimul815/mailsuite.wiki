# Suppression List

Hard bounces and complaints add the recipient to a per-domain suppression list. Once an address is suppressed for a domain, MailSuite treats it as an address you should not mail again from that domain.

## Sending to suppressed addresses

- Compose warns about suppressed addresses and blocks sending to them by default.
- An admin can override the block when there is a deliberate reason to send.

## Delivery reporting

Delivery reporting tracks events per message:

- delivered
- bounced
- complained
- delayed
- failed

## Why suppression matters

Repeatedly mailing addresses that hard-bounce or complain damages sender reputation, which can hurt deliverability for your legitimate mail. Suppressing those recipients protects your domain's reputation by stopping further sends to them by default.

Learn more on the meetBlogging showcase page: https://meetblogging.tech/open-source/mailsuite/
