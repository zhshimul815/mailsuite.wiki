# Deliverability

A condensed version of `docs/deliverability.md` in the MailSuite repository. Deliverability is about proving to receiving mail servers that your mail is legitimate — and keeping a good sending reputation.

## SPF

SPF (Sender Policy Framework) tells receivers which servers may send mail for your domain.

- Publish **one SPF TXT record** on your domain. Exactly one — multiple SPF records break validation.
- Include your sending provider, for example `include:_spf.resend.com` for Resend.
- SPF has a **10 DNS lookup limit**. Each `include:` counts toward it, and nested includes count too. If you exceed the limit, flatten the record.
- Use `~all` (soft fail) while testing. It marks unauthorised mail as suspicious without rejecting it outright.

## DKIM

DKIM (DomainKeys Identified Mail) adds a cryptographic signature to each message.

- Your sending provider signs outgoing mail with a private key.
- The matching public key is published in a DNS TXT record, so receivers can verify the signature.
- MailSuite's setup wizard configures the DKIM record for your chosen provider. Verify that the record is present in DNS before sending to real recipients.

## DMARC

DMARC (Domain-based Message Authentication, Reporting, and Conformance) tells receivers what to do when SPF or DKIM checks fail, and where to send reports.

Publish a TXT record at `_dmarc` on your domain:

```
v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com
```

- `v=DMARC1` — the DMARC version.
- `p=none` — start with no enforcement, so you can monitor reports without losing mail.
- `rua=mailto:dmarc@yourdomain.com` — the address that receives aggregate reports.
- **Tighten one step at a time:** move from `p=none` to `p=quarantine`, and only then to `p=reject`, checking the reports at each step. Jumping straight to `reject` can silently discard legitimate mail if your SPF or DKIM setup has a mistake.

## Reputation

Authentication gets your mail through the door; reputation decides whether it reaches the inbox.

- **Bounces hurt.** Keep your lists clean and remove addresses that bounce.
- **Complaints hurt more.** Only send mail people asked for, and make unsubscribing easy.
- Check the **suppression list** before sending — MailSuite will not send to suppressed addresses.
- MailSuite is **not a bulk sender**. It is built for transactional mail and modest volumes from your own domain.
- **Warm up gradually.** A new domain or provider should start with small volumes and grow over days and weeks, not send thousands of messages on day one.
- Watch the **admin delivery report** for bounces, complaints, and delivery failures, and act on what it shows.

## Checking a problem message

When a specific message does not arrive, or lands in spam, work through these in order:

1. **Sent timeline** — find the message in Sent and check its status and any error.
2. **Delivery report** — in the admin area, check the delivery report for the domain and time period.
3. **Suppression list** — confirm the recipient is not suppressed because of an earlier bounce or complaint.
4. **Authentication-Results headers** — in the recipient's mailbox (or in a test message sent to yourself), inspect the `Authentication-Results` header to see whether SPF, DKIM, and DMARC passed or failed, and for which domain.

A failing check in that header points directly at the DNS record or provider setting to fix.

## See also

- [Deployment](Deployment) — setup wizard, DNS, and provider configuration
- [Troubleshooting](Troubleshooting) — SPF fails, no mail arrives, and test-send failures

---

Project page: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)
