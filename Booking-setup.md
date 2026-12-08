# Booking setup

MailSuite includes public booking pages so a small team can take appointments without a separate scheduling tool. Full reference: docs/booking.md in the repository.

## Public pages

- Booking pages live at /book/[username] and /book/[username]/[eventSlug]. No login is required for visitors. Pages are rate-limited.
- Each event type has a public URL, a QR code, a copy button, an enable/disable switch, and a preview on the owner's booking-link page.

## Event types

Configure per event type: duration, buffer before/after, minimum notice, max bookings per day, location type (link, phone, in_person, custom), description, colour, public on/off, and custom questions (text, textarea, select).

## Availability

- Schedules are set in the host's IANA timezone (weekday, start/end as minutes after midnight), with date overrides for days off or custom hours.
- Slots are generated in UTC, displayed in the visitor's timezone on the public page and in the host's timezone in the owner calendar.
- Overlap is re-checked in a D1 transaction at write time; a conflict returns 409 SLOT_TAKEN.

## Emails and reminders

- Confirmation goes to the visitor; a notification goes into the staff member's MailSuite inbox.
- Reminders go out by default 24 h and 1 h before the booking.
- Cancellation and reschedule notices are sent to both sides. Confirmations include a .ics attachment and a Google Calendar link.

## Manage links

Visitors manage their booking at /book/manage/[signedToken] with an HMAC-signed token. Cancellation is two-step; reschedule re-enters the slot picker, marks the old booking rescheduled, and creates a new one.

## Owner side

Bookings appear in the calendar and in a bookings list (upcoming/past/cancelled), with cancel and mark-no-show actions. Reminders are dispatched by a Cron Trigger every 15 minutes; hourly retries/cleanup and daily rollups run on the same schedule.

Project page: https://meetblogging.tech/open-source/mailsuite/