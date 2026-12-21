# Booking Custom Questions

Each MailSuite booking event type can ask visitors custom questions on the public booking page, so the host gets the details they need before the appointment instead of chasing them by email afterwards.

Question types:

- `text` — a short single-line answer
- `textarea` — a longer free-text answer
- `select` — a choice from options the host defines

Custom questions sit alongside the other event-type settings: duration, buffer before/after, minimum notice, max bookings per day, location type (`link`, `phone`, `in_person`, `custom`), description, colour, and public on/off.

Public pages live at `/book/[username]` and `/book/[username]/[eventSlug]`, need no visitor login, and are rate-limited. Slot times are generated in UTC and displayed in the visitor's timezone on the public page and the host's timezone in the owner calendar.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)