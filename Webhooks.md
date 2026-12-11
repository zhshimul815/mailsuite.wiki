# Webhooks

MailSuite can notify your own systems when things happen — a booking is created, an email arrives, a message bounces — by POSTing a signed JSON payload to a URL you control. The project home is [meetblogging.tech/open-source/mailsuite](https://meetblogging.tech/open-source/mailsuite/). This page covers configuring endpoints, verifying signatures, and handling deliveries reliably.

## Two kinds of webhooks

It helps to distinguish the two directions:

1. **Outbound webhooks (MailSuite → you).** You register an endpoint in the admin area and choose which events it receives. MailSuite signs each delivery so you can verify it really came from your instance.
2. **Provider event webhooks (provider → MailSuite).** Resend, Amazon SES (via SNS), and Cloudflare Email Sending report delivery outcomes — delivered, bounced, complained — to MailSuite endpoints such as `/api/webhooks/resend`. These drive bounce/complaint suppression and message status in the inbox; see [[Providers]] and [[Deliverability]]. You configure these in the provider's dashboard, pointing at your MailSuite domain.

The rest of this page is about outbound webhooks.

## Registering an endpoint

1. Sign in as an admin and open the webhooks section of the admin area.
2. Add an endpoint URL (HTTPS strongly recommended) and select the events it should receive, such as booking created/rescheduled/cancelled and inbound email received.
3. Copy the signing secret shown for the endpoint and store it in your receiver's configuration. Treat it like a password.
4. Send a test delivery from the admin area and confirm your receiver returns a 2xx response.

## Payload and signature

Each delivery is a JSON POST describing the event, with a signature header computed as an HMAC of the raw request body using your endpoint secret. Verify before trusting the payload:

```js
import { createHmac, timingSafeEqual } from 'node:crypto';

function verify(rawBody, signatureHeader, secret) {
  const expected = createHmac('sha256', secret).update(rawBody).digest('hex');
  const a = Buffer.from(expected);
  const b = Buffer.from(signatureHeader ?? '');
  return a.length === b.length && timingSafeEqual(a, b);
}
```

Always verify against the **raw** body bytes, not a re-serialized JSON object — key ordering and whitespace changes would break the HMAC. Reject deliveries whose signature does not match, and use a constant-time comparison as above. See [[Security]] for the broader model.

## Delivery, retries, and ordering

- Deliveries are sent through the `mailsuite-jobs` Cloudflare Queue, so a slow receiver never blocks a booking or an inbound email.
- If your endpoint returns a non-2xx status or times out, delivery is retried with backoff. Make your handler **idempotent**: the same event may arrive more than once, so key your processing on the event/booking/message ID in the payload.
- Respond quickly (2xx as soon as you have stored the event) and do slow work asynchronously in your own system.
- Events are not guaranteed to arrive in strict order. Use the timestamps and IDs in the payload rather than arrival order when reconciling state.

## Typical uses

- Create a CRM contact or ticket when a booking is made.
- Post to a chat channel when an email arrives in a shared mailbox.
- Sync cancellations and reschedules into an external calendar or billing system.
- Feed bounce and complaint events into your own suppression list.

For request/response integrations instead of events — listing mailboxes, sending mail, querying bookings — use the REST API with a scoped API key; see [[API Reference]]. Webhooks and the API complement each other: the webhook tells you something changed, the API lets you fetch the full current state.

## Troubleshooting

- **No deliveries:** confirm the endpoint is enabled, the event type is selected, and your URL is publicly reachable over HTTPS.
- **Signature failures:** check you are verifying the raw body with the current secret; rotating the secret in the admin area invalidates the old one immediately.
- **Duplicate processing:** add idempotency on the event ID — retries are expected behaviour, not an error.
- **Provider events not updating status:** verify the provider-side webhook points at your MailSuite domain and that the provider secret/token matches your configuration; see [[Troubleshooting]].

## Related pages

- [[Extending]] — the wider extension points: API keys, webhooks, and plugins
- [[API Reference]] — REST endpoints and authentication
- [[Booking Reminders]] — the reminder pipeline that shares the same queue
