MailSuite is deliberately narrow: team email plus booking on your own Cloudflare account. Knowing what it will not do helps you decide if it fits before you deploy.

## Not included, by design
- No file drive.
- No full calendar app, and no two-way Google/Outlook calendar sync. (Booking pages with availability and reminders are included; a general calendar is not.)
- No IMAP/POP/SMTP-submission access — the web app and PWA are the mail clients.
- No native mobile apps — the PWA is the mobile surface.
- No AI features.
- No multi-workspace or hosted SaaS mode — one instance is one team.
- No email import.
- No newsletters or bulk sending — outbound is transactional/team mail through your chosen provider (Resend, Amazon SES, or Cloudflare Email Sending).

If you need one of the above, MailSuite is the wrong tool and a hosted suite will serve you better. If you want your team's mail and bookings in infrastructure you control, the narrow scope is what keeps it inside Cloudflare's free tier for small teams.

Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/