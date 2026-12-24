# App Badge and Shortcuts

MailSuite is an installable PWA. Two platform features make it feel like a native mailbox app:

## App badge

The Badging API shows an unread count on the installed app's icon. Web Push (VAPID) notifications for new mail and bookings use per-user settings, and the payload contains only the sender and a subject snippet.

## Shortcuts

The installed app exposes shortcuts for **Compose**, **Bookings**, and **Search**, so common actions are one long-press or right-click away.

## Branding and caching

The manifest name, colours, and icons come from branding settings. The service worker precaches the app shell; mail lists and thread reads are network-first with cache fallback. The admin panel, secret-bearing API responses, and public booking pages are never cached, and the cache is cleared on logout.

## Related

- Project overview: https://meetblogging.tech/open-source/mailsuite/
- See also the PWA, PWA Cache and Logout Safety, and Web Push Notifications wiki pages.