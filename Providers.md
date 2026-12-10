# Sending Providers

Outbound mail is sent through one provider per domain. Inbound mail does not use these providers — it arrives through Cloudflare Email Routing (see the Email Routing page).

Providers are implementations of the `SendingProvider` interface (see the Extending page). All sends, successes, and failures are written to `send_log` (provider, message ID, status, error, latency). A provider rejection is surfaced in compose and in the send log with the provider's own error — sends never fail silently.

Deliverability baseline for every provider: SPF aligned, DKIM signing on, DMARC published. The wizard does not let a domain finish setup without a DMARC record; it can create one through the Cloudflare API.

## Comparison

|  | Resend | Amazon SES | Cloudflare Email Sending |
|---|---|---|---|
| Config | API key + verified domain in Resend | Access key ID + secret + region | No key — `send_email` binding on the App Worker |
| Wizard validation | Live API call with the key | SES `GetAccount` / `GetSendQuota` | Plan capability verified by a test send |
| DNS the wizard verifies | Resend-issued DKIM, SPF include, DMARC | SES DKIM CNAMEs (×3), SPF include `amazonses.com`, MAIL FROM (recommended), DMARC | Domain onboarded to Email Sending; DKIM/SPF records Cloudflare specifies |
| Limits surfaced in the UI | Free tier 3,000/month, 100/day; daily counter shown | Sandbox by default: 200/day, verified recipients only | Requires Workers Paid ($5/mo) |
| Delivery events | Webhooks to `/api/provider-events/resend` (Svix signature verified) | SNS notifications to `/api/provider-events/ses` (SNS signature verified) | Limited post-send events; where unavailable, status stays at `sent` and the UI says so |

## Resend

1. Create or sign in to a Resend account and verify your domain in Resend.
2. Create an API key in Resend.
3. In the wizard, select Resend for the domain and paste the key. The wizard validates it with a live API call.
4. The wizard writes the Resend-issued DKIM record(s) and merges the Resend SPF include into the domain's single SPF record through the Cloudflare API, and ensures DMARC exists.
5. Run the wizard's test send to an external address.

Limits: the Resend free tier is 3,000 emails/month with a 100/day cap. Delivery events: configure Resend webhooks for `email.sent`, `email.delivered`, `email.bounced`, `email.complained`, and `email.delivery_delayed` pointing at `https://<your-app-domain>/api/provider-events/resend`. The endpoint verifies the Svix signature. Note: transactional-mail positioning; sustained human mailbox sending may attract account review.

## Amazon SES

1. Create an IAM user or role with permission to send through SES in your chosen region, and create an access key.
2. Verify the domain identity in SES.
3. In the wizard, select Amazon SES and enter the access key ID, secret, and region. Credentials are validated via SES `GetAccount` / `GetSendQuota` and stored AES-GCM-encrypted.
4. The wizard writes the DNS through the Cloudflare API: 3 SES DKIM CNAMEs, the SPF include for `amazonses.com`, DMARC, and — recommended — a custom MAIL FROM subdomain `mail.<domain>` with its SES-issued MX and SPF records.
5. Complete the sandbox step below, then run the test send.

**SES sandbox:** new SES accounts start in the sandbox — 200 emails/day maximum, and you can only send to verified recipient addresses. The wizard detects sandbox status via `GetAccount` and shows a dedicated step with a link and checklist for requesting production access in the AWS console, and a re-check button. Production access approval is AWS's timeline (often about 24 hours, sometimes denied). Until production access is granted, expect test sends to unverified external addresses to be rejected by SES, and expect that rejection to appear verbatim in the test-send result and the send log.

**SES delivery notifications (SNS):** create an SNS topic in the same AWS region as the SES identity, configure the SES identity's notification settings to publish Bounce, Complaint, and Delivery notifications to that topic, and subscribe `https://<your-app-domain>/api/provider-events/ses` to the topic over HTTPS. The endpoint verifies SNS signatures and handles the subscription-confirmation message.

## Cloudflare Email Sending

1. Your Cloudflare account must be on Workers Paid ($5/mo). The wizard states this before you select the provider and hard-stops on a free plan with that explanation.
2. Onboard the domain to Cloudflare Email Sending. The wizard uses the stored Cloudflare API token where the API allows it.
3. The wizard verifies the DKIM/SPF records Cloudflare specifies for the domain.
4. Capability is verified by a real test send through the `send_email` binding. No API key is stored for this provider.

Beta note: Cloudflare Email Sending is in beta. Its API and sending restrictions may change, and the binding has destination restrictions. The wizard checks the current constraint against Cloudflare's documentation at setup time and shows the exact constraint to the operator rather than assuming it. Delivery events are limited: where no delivered/bounced event is available, the message status stays at `sent` and the UI states that delivery was not confirmed, rather than implying delivery.

## Delivery reporting and suppression (all providers)

A send being accepted by the provider is not delivery.

- Statuses on a message: `queued → sent → delivered | bounced | complained | delayed | failed`. Send-time provider rejection is a separate state from a post-send bounce, in both the UI and stats.
- Sent view: every message shows its delivery state; the reading pane shows the full event timeline with the provider's reason in plain language for a bounce.
- Admin → delivery report: per domain/provider/day — sent, delivered %, bounced %, complaints, top bounce reasons, top bouncing recipient domains.
- Suppression: hard bounces and complaints automatically add the recipient to a per-domain suppression list. Compose warns before sending to a suppressed address and blocks by default; an admin can override.
- Queue retries: the outbound Queue retries a failed send 3 times with backoff before the message is flagged as failed.

## Switching providers

Providers are selected per domain. Switching a domain's provider re-runs the DNS verification sub-wizard: the new provider's DKIM/SPF records are written and verified, credentials are validated live, and a test send is required before the domain is marked active on the new provider. Mail already sent through the old provider keeps its original `send_log` and delivery history.

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)
