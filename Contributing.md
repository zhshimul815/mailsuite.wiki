MailSuite is open source. This page summarises how to contribute; the repository templates are canonical.

## Where to start
- Bugs and ideas: open an issue using the templates in `.github/ISSUE_TEMPLATE/`.
- Code: open a pull request using `.github/pull_request_template.md`.

## Before submitting
- Keep changes scoped to one thing.
- Run `npm run lint`, `npm run typecheck`, and `npm test`.
- Never include secrets, real API keys, or real mail content in issues, tests, or fixtures. MailSuite handles private team email — test data must be synthetic.

## Architecture in one paragraph
Next.js 16 (App Router) + TypeScript on Cloudflare Workers via OpenNext, D1 for data, R2 for raw messages and attachments, Queues for inbound/outbound processing, and a separate lightweight Email Worker receiving mail from Cloudflare Email Routing. Do not rename the Email Worker after deployment — routing rules target it by name.

Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/