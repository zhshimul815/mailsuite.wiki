# Booking Event Types

A booking page is built from event types — the kinds of meetings visitors can book.

## Event type settings

- Duration
- Buffer before and after the meeting
- Minimum notice before a booking can start
- Maximum bookings per day
- Location type: `link`, `phone`, `in_person`, or `custom`
- Description and colour
- Public on/off
- Custom questions (`text`, `textarea`, `select`) asked during booking

## Public pages

Event types appear at `/book/[username]` and `/book/[username]/[eventSlug]`. Visitors need no login; the pages are rate-limited.

## How slots stay correct

Availability schedules use the host's IANA timezone, with date overrides for days off or custom hours. Slots are generated in UTC, shown in the visitor's timezone on the public page and the host's timezone in the owner calendar. Overlap is re-checked in a D1 transaction at write time — a conflict returns `409 SLOT_TAKEN` instead of double-booking.

Confirmation email includes an `.ics` attachment and a Google Calendar link; reminders default to 24 hours and 1 hour before.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also Booking Availability and Booking Reminders.