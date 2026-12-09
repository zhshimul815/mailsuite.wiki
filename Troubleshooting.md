# Troubleshooting

A condensed version of `docs/troubleshooting.md` in the MailSuite repository. Start with the symptom that matches yours.

## /setup returns 404

Once an owner exists, `/setup` returns 404 by design. This means setup already finished.

- If you need to recover the owner account, use the recovery flow on the [Deployment](Deployment) page: set a new `SETUP_TOKEN` and `RECOVERY_MODE`, redeploy, and `/setup` re-opens for owner recovery only.
- Check that the `SETUP_TOKEN` secret is set correctly if you are running setup for the first time.

## OTP email never arrives

- MailSuite can only send the one-time code if a sending provider is configured and verified. The wizard's **Test Email** step should have passed before you finished setup.
- Check spam, and confirm the provider configuration and the domain's verification status.
- Codes expire in **10 minutes** and allow **5 attempts**. If a code expired or was used up, request a new one.
- For the owner login code, confirm the SMTP/API credentials on the **Admin > Providers** page.

## DNS verification stays pending

- The setup wizard polls DNS every **10 seconds**. DNS changes can take minutes to hours to propagate, so wait and keep the page open.
- The wizard's state is saved in `setup_pending`, so a refresh does not lose your progress.
- Double-check the records against the exact values the wizard shows: a typo in a record name or value is the most common cause.
- If a record has been correct for hours and still shows pending, re-check it with an external DNS checker.

## SPF fails

- You must have **exactly one SPF TXT record** on your domain. Multiple SPF records break validation.
- The record must include your sending provider (for example `include:_spf.resend.com` for Resend).
- SPF has a **maximum of 10 DNS lookups**. Each `include:` counts, and nested includes count too — flatten the record if you exceed the limit.
- Use `~all` (soft fail) rather than `-all` while you are still testing.

## No mail arrives at all

Work through this checklist:

1. Is the domain **Active** on the Admin dashboard?
2. Does the **Email Worker** exist under its original name, with the correct Cloudflare Account ID, Zone ID, and API Token? The setup wizard deploys it, and the routing depends on it.
3. Does the domain's **MX record resolve to `route1.mx.cloudflare.net`**, `route2.mx.cloudflare.net`, and `route3.mx.cloudflare.net`?
4. Are inbound routes enabled for the domain? In Cloudflare, check **Email > Email Routing > Routing rules**.

If the Email Worker is missing, redeploy it from the setup wizard's Email Worker step, or re-run setup.

## Test send fails

| Provider | Common cause | Fix |
|---|---|---|
| Resend | Domain not verified | Verify the domain in Resend and confirm the DNS records. |
| Resend | 100-per-day free limit | You have hit the free-tier limit; wait until the next day or upgrade. |
| Amazon SES | Sandbox mode | Sandbox accounts are limited to **200 emails per day** and can only send to verified recipients. Request production access in AWS. |
| Cloudflare Email Sending | Workers Paid required | Cloudflare Email Sending needs a **Workers Paid plan ($5/month)**. |

Also check that the API key or credentials are correct and that the **From** address uses your verified domain.

## Message status is send_failed

- The Queue retried the message **3 times with backoff** before marking it `send_failed`.
- Open the message in **Sent** and read the error. A provider error (for example, an unverified domain or invalid credentials) is the usual cause.
- Fix the provider configuration, then resend the message.

## No booking slots available

Check each of these:

- Booking is **enabled** for the mailbox.
- The staff member has a **schedule** set for the day you are checking.
- The **timezone** is correct — a slot that looks free in one timezone may be outside working hours in another.
- The **minimum notice** has not passed; bookings too close to now are not offered.
- The **maximum bookings per day** has not been reached.

## Still stuck?

File a bug report using the template in `.github/ISSUE_TEMPLATE/bug_report.md` in the repository. Include the steps to reproduce, what you expected, what happened, and the relevant logs. **Never include secrets** — no API keys, tokens, passwords, or private keys.

## See also

- [Deployment](Deployment) — prerequisites, resources, setup wizard, and recovery
- [Deliverability](Deliverability) — SPF, DKIM, DMARC, and reputation

---

Project page: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)
