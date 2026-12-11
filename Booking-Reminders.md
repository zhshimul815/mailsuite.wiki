# Booking Reminders

MailSuite combines a self-hosted email inbox with booking pages on your own domain. The project home is [meetblogging.tech/open-source/mailsuite](https://meetblogging.tech/open-source/mailsuite/). When someone books a meeting, MailSuite emails both parties a confirmation and then sends automatic reminders before the meeting starts — this page explains how those reminders are timed, configured, and delivered.

## Default reminder schedule

Out of the box, every confirmed booking gets two reminder emails:

- **24 hours before** the meeting starts
- **1 hour before** the meeting starts

Both the host and the guest receive reminders. The reminder includes the event name, the start time shown in each recipient's timezone context, the meeting location or video link if one is set, and links to reschedule or cancel.

## Configuring reminder timing

Reminder offsets are not hard-coded. They can be set:

1. **Globally**, as the workspace default that new event types inherit.
2. **Per event type**, when a particular kind of meeting needs different notice — for example a single 15-minute reminder for a short intro call, or 48-hour and 2-hour reminders for a workshop.

Offsets are expressed as time before the meeting start. If a booking is made inside a reminder window (for example, booked 30 minutes before the start), reminders whose time has already passed are skipped rather than sent late in a burst.

## How reminders are delivered

Reminders run on the same Cloudflare infrastructure as the rest of MailSuite:

1. A **cron trigger** wakes the Worker every 15 minutes and looks for bookings entering a reminder window.
2. Due reminders are placed on a **Cloudflare Queue** (`mailsuite-jobs`), so a busy quarter-hour does not block booking pages or the inbox.
3. The queue consumer sends each reminder through your configured outbound provider — Resend, Amazon SES, or Cloudflare Email Sending. See [[Providers]].
4. Each reminder is recorded against the booking, so the same offset is never sent twice for the same meeting, even if the cron runs again before delivery completes.

Because delivery goes through your own provider and domain, reminders benefit from the same SPF, DKIM, and DMARC setup as your regular mail. See [[Deliverability]] if reminders land in spam.

## Reschedules and cancellations

- **Rescheduling** a booking moves its reminders with it: pending reminders for the old time are discarded and new ones are computed from the new start time.
- **Cancelling** a booking stops all pending reminders and sends a cancellation email instead.
- Reminder and confirmation emails contain signed, expiring reschedule/cancel links, so guests do not need an account to manage their booking. See [[Security]] for how those links are protected.

## Timezones

Booking pages detect the visitor's timezone and show availability in it, while the host's availability rules are defined in the host's timezone. Reminder timing is computed from the absolute start instant, so a 1-hour reminder is 1 hour before the meeting for everyone, wherever they are. The email itself shows the meeting time in the recipient's timezone to avoid the classic "which timezone was that in?" confusion. See [[Booking setup]] for availability and timezone configuration.

## Troubleshooting reminders

- **No reminders at all:** check that the cron trigger and the `mailsuite-jobs` queue are present in your deployment, and that an outbound provider is configured. See [[Deployment]] and [[Troubleshooting]].
- **Reminders in spam:** verify SPF/DKIM/DMARC for the sending domain; see [[Deliverability]].
- **Reminder at the wrong local time:** confirm the host timezone in booking settings — availability and displayed times derive from it.

## Related pages

- [[Booking setup]] — event types, availability, and booking pages
- [[Providers]] — choosing Resend, SES, or Cloudflare Email Sending
- [[Webhooks]] — getting notified programmatically when bookings change
