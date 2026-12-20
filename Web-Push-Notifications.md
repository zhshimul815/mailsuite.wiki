# Web Push Notifications

MailSuite is an installable PWA, and it can notify you about new mail and bookings even when the tab is closed, using Web Push with VAPID keys.

## What a notification contains
The payload carries the sender and a subject snippet only — not the message body. That keeps private mail content off push services while still telling you whether something needs attention. Settings are per user, so each team member chooses their own notifications.

## The PWA around it
- Manifest name, colours, and icons come from branding settings; shortcuts cover Compose, Bookings, and Search.
- The service worker precaches the app shell; mail lists and thread reads are network-first with cache fallback.
- The admin panel, secret-bearing API responses, and public booking pages are never cached, and the cache is cleared on logout.
- Offline, previously loaded threads stay readable; offline compose queues to an on-device outbox and sends on reconnect (best-effort, per device), and offline archive/star actions replay on reconnect.
- An app badge with the unread count is shown where the Badging API is supported.

## Booking notifications too
New bookings also notify: a notification lands in the staff member's MailSuite inbox, and push covers the same events for people away from their desk. Visitor-facing confirmation, reminder (default 24 h and 1 h before), cancellation, and reschedule emails are separate and go to the visitor.

Project overview: https://meetblogging.tech/open-source/mailsuite/