# Booking Availability

Public booking pages live at `/book/[username]` and `/book/[username]/[eventSlug]`. Visitors need no login, and the pages are rate-limited.

## Event types

Each event type sets its duration, buffer before/after, minimum notice, maximum bookings per day, location type (`link`, `phone`, `in_person`, or `custom`), description, colour, public on/off, and custom questions (`text`, `textarea`, `select`).

## Availability and slots

Availability schedules run in the host's IANA timezone (weekday, start/end as minutes after midnight), with date overrides for days off or custom hours. Slots are generated in UTC and displayed in the visitor's timezone on the public page and the host's timezone in the owner calendar. Overlap is re-checked in a D1 transaction at write time; a conflict returns `409 SLOT_TAKEN`, so double-booking the same slot fails cleanly.

## Related

- MailSuite overview and showcase: https://meetblogging.tech/open-source/mailsuite/