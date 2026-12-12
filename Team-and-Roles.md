# Team and Roles

MailSuite is built for small teams sharing custom-domain mailboxes on their own Cloudflare account. Authentication is passwordless: a 6-digit one-time code and magic link by email, with a setup-token bootstrap for the first run.

## Roles
Team members are invited and can be deactivated by an admin. Roles are owner, admin, and staff.

## Mailbox access
A mailbox access matrix controls who can use which mailbox, with full or read_only access per member. Mailboxes support primary addresses, aliases, plus addressing (name+tag@domain), and an optional per-domain catch-all mailbox.

## Shared inbox work
A thread can be assigned to a team member. A heartbeat flag shows when another member is viewing or replying to the same thread — this is best-effort presence, not a lock.

## Admin controls
Admins manage domains, sending providers and their encrypted keys, aliases, and the catch-all designation. Branding and settings cover the app name, logo, favicon, accent colour, default theme, email defaults, an enforced domain footer, quotas and retention, feature toggles, booking page branding, locale defaults, and scoped custom CSS. An audit log records admin activity.

Full project overview: [MailSuite on meetBlogging](https://meetblogging.tech/open-source/mailsuite/)