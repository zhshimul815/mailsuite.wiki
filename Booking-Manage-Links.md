Visitors manage their own bookings from a signed link — no account needed.

## The link
Manage links live at `/book/manage/[signedToken]` with an HMAC-signed token. The confirmation email includes the manage route, a `.ics` attachment, and a Google Calendar link.

## Cancel
Cancellation is a two-step flow from the manage page, so a stray click does not cancel a booking. Cancellation and reschedule notices are emailed.

## Reschedule
Rescheduling re-enters the slot picker, marks the old booking `rescheduled`, and creates a new one. Slot overlap is re-checked in a D1 transaction at write time; a conflict returns `409 SLOT_TAKEN`.

## Reminders
Reminder emails default to 24 hours and 1 hour before the booking. A notification also lands in the staff member's MailSuite inbox when a booking is made.

Project overview: https://meetblogging.tech/open-source/mailsuite/