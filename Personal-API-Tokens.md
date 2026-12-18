# Personal API Tokens

MailSuite has a JSON API for mailboxes, messages, send, and bookings. Scripts authenticate with a personal API token.

## Issuing a token

- Settings, then Developer, issues a personal token for the signed-in user.
- Send it as a bearer token in the Authorization header.
- A token grants access only to the token owner's mailboxes and bookings, at the same access level (full or read_only) the owner has.
- Revoke a token in the same settings screen. Revocation is immediate.

## Limits

This is the product's own app API, versioned by the release you deploy. There is no public developer platform, no OAuth app registry, and no multi-workspace API in v1: one instance serves one team.

Outbound webhooks are separate: their payloads carry identifiers and metadata you can fetch through the API with a personal token, and never provider keys or other secrets.

## Related

- API Reference
- Webhooks
- Security

Project overview: https://meetblogging.tech/open-source/mailsuite/