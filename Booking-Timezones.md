# Booking Timezones

MailSuite booking pages handle three timezones at once: the host's, the visitor's, and UTC in storage. Getting this right is what stops a 10:00 call from landing at the wrong hour.

## How it works
- **Availability schedules** are defined in the host's IANA timezone, as weekday plus start/end minutes after midnight. Date overrides cover days off or custom hours.
- **Slot generation happens in UTC.** Candidate slots are computed once, in a single reference frame, so daylight-saving changes do not create duplicate or missing slots.
- **Display is local.** The public booking page shows slots in the visitor's timezone; the owner's calendar shows the same booking in the host's timezone.

## Event types
Each event type carries its own duration, buffer before/after, minimum notice, maximum bookings per day, location type (`link`, `phone`, `in_person`, or `custom`), description, colour, public on/off, and custom questions (`text`, `textarea`, `select`). Buffers and notice are applied when slots are generated, not after a visitor picks one.

## Visitor flow
Public pages live at `/book/[username]` and `/book/[username]/[eventSlug]` with no login for visitors, and they are rate-limited. Confirmation email includes an `.ics` attachment and a Google Calendar link, so the visitor's own calendar stores the correct instant.

Project overview: https://meetblogging.tech/open-source/mailsuite/