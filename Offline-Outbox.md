## Overview

MailSuite is an installable PWA with offline support. Previously loaded threads remain readable offline, so you can keep reading mail you have already opened even without a connection.

## Sending while offline

If you compose mail while offline, the message queues to an on-device outbox and sends on reconnect. This is best-effort and per-device: the queued mail lives on that device until it can be sent.

Offline archive and star actions also replay on reconnect.

## Caching behavior

- The service worker precaches the app shell.
- Mail lists and thread reads are network-first, with a cache fallback.
- The admin panel, secret-bearing API responses, and public booking pages are never cached.
- The cache is cleared on logout.

## Learn more

See the MailSuite showcase page: https://meetblogging.tech/open-source/mailsuite/
