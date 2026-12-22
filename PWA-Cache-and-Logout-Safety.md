# PWA Cache and Logout Safety

MailSuite is an installable PWA. Its service worker precaches the app shell, and mail lists and thread reads are network-first with a cache fallback, so previously loaded threads stay readable offline.

Some responses are never cached: the admin panel, secret-bearing API responses, and public booking pages. That keeps credentials and private settings out of the browser cache even on a shared machine.

Logging out clears the cache entirely. Offline compose queues messages in an on-device outbox that sends on reconnect, and offline archive/star actions replay on reconnect — both best-effort and per-device.

Project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)