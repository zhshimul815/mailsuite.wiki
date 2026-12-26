# Setup Token Bootstrap

A fresh MailSuite install has no accounts. The first owner account is created through a one-time bootstrap token, not a public registration page.

## The flow

1. The operator sets two Worker secrets with Wrangler: `APP_SECRET` and `SETUP_TOKEN` (long random values, never committed).
2. After deploying both Workers, the operator opens `/setup` on the Worker URL.
3. Entering the `SETUP_TOKEN` value once creates the owner account.
4. The setup wizard then walks through connecting Cloudflare, adding a domain, enabling Email Routing, writing MX/SPF/DKIM/DMARC records, verifying DNS, choosing a sending provider, sending a test email, and creating the first mailbox.

## After bootstrap

The token path **closes permanently once the owner account exists**. Day-to-day sign-in is passwordless — a 6-digit OTP or magic link by email. Team members join by invite, with owner / admin / staff roles.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also the wiki pages on Setup Wizard, Installation, and Team and Roles.