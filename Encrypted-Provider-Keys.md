# Encrypted Provider Keys

MailSuite stores sending-provider credentials — Resend and Amazon SES keys, plus the Cloudflare API token used by the setup wizard — encrypted at rest, never in plain text.

## How it works

- Keys are entered in the admin UI or the setup wizard.
- They are stored **AES-GCM-encrypted in D1**, using key material derived from the `APP_SECRET` Worker secret.
- Keys are **write-only in the UI**: once saved, a key can be replaced but is never displayed back.

`APP_SECRET` itself is a Worker secret set with Wrangler, alongside `SETUP_TOKEN`. Neither value belongs in the repository, in issues, or in chat logs.

## Why this matters

A database export or backup does not expose usable provider credentials without `APP_SECRET`. Rotating a provider key is an admin action in the UI; rotating `APP_SECRET` is an operator action covered in the deployment documentation.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also the wiki pages on Providers, Security, and Setup Wizard.