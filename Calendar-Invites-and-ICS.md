# Calendar Invites and ICS

When a visitor books through a MailSuite public booking page, the confirmation email includes an `.ics` calendar attachment and a Google Calendar link, so the visitor can add the appointment to their own calendar in one click.

The full email set around a booking:

- Confirmation to the visitor (with the `.ics` attachment and Google Calendar link)
- Notification into the staff member's MailSuite inbox
- Reminders, by default 24 hours and 1 hour before
- Cancellation and reschedule notices when the booking changes

Visitors manage their booking through `/book/manage/[signedToken]`, an HMAC-signed link: cancel is a two-step action, and rescheduling re-enters the slot picker, marks the old booking `rescheduled`, and creates a new one. No visitor login is needed at any point, and the public pages are rate-limited.

Note the scope boundary: MailSuite is not a full calendar app and does not do two-way Google/Outlook calendar sync. The `.ics` file and calendar link are how bookings reach the visitor's calendar.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)