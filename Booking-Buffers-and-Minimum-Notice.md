# Booking Buffers and Minimum Notice

Each MailSuite booking event type can protect the host's time with three settings:

- **Buffer before / after:** padding around every booking, so back-to-back meetings cannot collide with travel or prep time.
- **Minimum notice:** how far ahead a visitor must book; slots sooner than that are not offered.
- **Max bookings per day:** a cap on how many bookings of that type one day can hold.

## How slots are generated

Availability schedules are kept in the host's IANA timezone. Slots are generated in UTC, shown in the visitor's timezone on the public page and the host's timezone in the owner calendar. Overlap is re-checked in a D1 transaction at write time; a conflict returns `409 SLOT_TAKEN`.

Date overrides handle days off and custom hours on top of the weekly schedule.

## Related

- Project overview: https://meetblogging.tech/open-source/mailsuite/
- See also the Booking Event Types, Booking Availability, and Slot Conflicts wiki pages.