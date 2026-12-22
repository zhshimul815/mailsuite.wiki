# Booking Date Overrides

Each host's availability is a weekly schedule in their IANA timezone: weekday plus start and end times stored as minutes after midnight. Date overrides sit on top of that schedule for specific days — a day off, or custom hours for one date only.

Slots are generated in UTC and displayed in the visitor's timezone on the public booking page, and in the host's timezone in the owner calendar. When a booking is written, overlap is re-checked in a D1 transaction, so an override or a race between two visitors cannot double-book a slot; a conflict returns 409 SLOT_TAKEN.

Overrides change availability only. Event types still control duration, buffers, minimum notice, and maximum bookings per day.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)