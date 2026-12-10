# PWA — the Mailbox App

The mailbox owner app (inbox, compose, calendar, booking, settings) ships as an installable Progressive Web App. It is the product's mobile answer — there are no native apps. The admin panel and the public booking pages are not part of the PWA.

## Install

| Platform | How |
|---|---|
| Android / desktop Chromium | In-app "Install app" item (Settings, plus a dismissible banner for staff on mobile) using `beforeinstallprompt`. |
| iOS Safari | Share → Add to Home Screen. The in-app install item shows these manual instructions because iOS does not provide `beforeinstallprompt`. |

Manifest properties come from the admin branding settings: name and short name from the app name, `display: standalone`, theme and background colours from the active theme tokens, and icons (192, 512, and maskable) generated from the workspace logo with a product-default fallback. Change the logo or name in Admin → Settings & branding and the manifest follows.

Manifest shortcuts: Compose (`/app/inbox?compose=1`), Bookings (`/app/bookings`), Search (search view in the owner app).

## Service worker strategy

| Content | Strategy |
|---|---|
| App shell (JS/CSS, icons, offline page) | Precached on install. Versioned caches; old versions are cleaned up on activate. |
| Mail data (message lists, thread reads) | Runtime cache, network-first: fresh data when online, cache fallback when offline. |
| Admin panel | Never cached. |
| API responses containing secrets or settings | Never cached. |
| Public booking pages | Never cached — they must always show live availability. |

Cached mail is the signed-in user's own mailbox data on their own device. The cache is cleared on logout, and Settings shows the cache size with a "Clear offline data" button.

## Offline behaviour

Available offline, with the limits stated in the product UI:

- **Reading**: threads already loaded — list pages visited and threads opened — are readable offline, badged "You're offline — showing saved mail". Attachments are available offline only if previously downloaded; there is no bulk attachment prefetch.
- **Compose**: composing works offline. On Send, the message is stored in an on-device outbox (IndexedDB) and sent automatically on reconnect, using BackgroundSync where supported, otherwise on the next app open / online event. The compose UI states "Will send when you're back online".
- **Actions**: archive and star performed offline are queued and replayed on reconnect. Conflicts resolve last-write-wins.
- **Drafts**: autosave works locally offline and merges to server drafts on reconnect. On conflict the server copy wins and the local copy is kept as a recovered draft — no silent loss.

Stated limits (also shown in-product): offline send is best-effort — if the user never reopens the app, the message never sends. The outbox is per-device and does not sync between devices.

## Badge and notifications

### App badge

The unread count is set through the Badging API (`navigator.setAppBadge`) wherever the in-app unread badge updates, and cleared on read-all. Platforms without the Badging API degrade silently — no badge, no error.

### Web Push

New-mail and booking push uses Web Push with VAPID, following the same implementation pattern as PushKit (RFC 8291/8292 encryption, a service-worker `push` handler, subscriptions stored per user/device in `push_subscriptions`).

- Payload: sender and subject snippet only — no message body. Clicking the notification opens the thread.
- Per-user setting: off / shared mailboxes only / all mail. Booking notifications (new booking, cancellation) use the same channel.
- An OS-level or browser-level denial is respected; the app does not re-prompt around it.
- Workspace-level switch: Admin → Settings can turn web push off for the instance.

## Desktop vs mobile

|  | Mobile | Desktop |
|---|---|---|
| Layout | Single-pane list; a thread is a pushed view with back gesture/button; compose is a full-screen sheet | Three-pane inbox; compose is a window anchored bottom-right |
| Input | Swipe actions (right = archive, left = trash), pull-to-refresh | Hover actions, keyboard shortcuts, drag & drop to folders/labels |
| Install prompt | Banner + Settings item | Settings item only |
| Push | Primary new-mail channel | Optional; badge and the in-app new-mail pill usually suffice |

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)
