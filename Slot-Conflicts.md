# Slot Conflicts

Two visitors can open the same booking page and pick the same slot at nearly the same moment. MailSuite treats the slot list as a snapshot, not a reservation, and decides the winner at write time.

## The rule
When a booking is submitted, overlap with existing bookings is re-checked inside a D1 transaction. If the slot was taken in the meantime, the write is rejected with `409 SLOT_TAKEN` instead of double-booking the host. The visitor can then pick another slot from a fresh list.

## What counts as overlap
The check uses the event type's duration plus its buffer before and after, against the host's availability schedule and date overrides. Minimum notice and the maximum bookings per day are also enforced during slot generation, so a slot that would break those rules is never offered.

## After a booking lands
- The visitor gets a confirmation email with an `.ics` attachment and a Google Calendar link.
- A notification arrives in the staff member's MailSuite inbox.
- Reminders go out by default 24 hours and 1 hour before.
- The manage link (`/book/manage/[signedToken]`, HMAC-signed) supports two-step cancel and reschedule; rescheduling marks the old booking `rescheduled` and creates a new one, which passes through the same conflict check.

Project overview: https://meetblogging.tech/open-source/mailsuite/