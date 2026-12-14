One MailSuite instance serves one team/workspace, and its identity is configurable without a redeploy.

## Name and branding
`MailSuite` is a working name stored as a single config value, `APP_NAME`, plus admin branding settings — a rename is a config change. Admins can set app name, logo, favicon, accent colour, and default theme; the PWA manifest name, colours, and icons come from the same branding settings.

## Day-to-day settings
Email defaults, an enforced domain footer, quotas and retention, feature toggles, booking page branding, locale defaults, and scoped custom CSS are all changed in the admin settings UI.

## Secrets stay write-only
Provider keys (Resend, SES) and the Cloudflare API token are entered in the admin UI or setup wizard, stored AES-GCM-encrypted in D1, and are write-only in the UI. `APP_SECRET` is the Worker secret used as key material for that encryption.

Project overview: https://meetblogging.tech/open-source/mailsuite/