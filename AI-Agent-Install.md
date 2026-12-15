MailSuite can be installed by an AI coding agent (for example Claude Code, Codex, or Cursor) running in a clone of the repository. The README carries the full copy-paste prompt; this page explains the rules that prompt enforces, so you can check an agent's work.

## Rules the install must follow
1. Read README.md and docs/deployment.md first and follow them exactly. Do not invent resource names, binding names, or secret names.
2. Secrets only through secret input. The agent asks for your Cloudflare account ID, any API token, and the values of APP_SECRET and SETUP_TOKEN through secret input — never pasted into chat, never printed, logged, committed, or echoed back. If the secrets do not exist yet, it generates long random values, sets them as Worker secrets, and tells you where they are stored without showing the values.
3. Create the Cloudflare resources with their exact names if missing: D1 database `mailsuite-db`, R2 bucket `mailsuite-files`, Queues `mailsuite-inbound`, `mailsuite-outbound`, `mailsuite-reminders`. The returned IDs go into the Wrangler configuration for both Workers.
4. Run the D1 migrations against the remote database and report how many applied.
5. Deploy both Workers — the main app Worker and the Email Worker. Do not rename the Email Worker after deployment; Email Routing rules target it by name.
6. On success the agent returns the app URL, confirmation that APP_SECRET and SETUP_TOKEN are set (not their values), and the next step: open `<app URL>/setup` and enter your SETUP_TOKEN once to create the owner account, then follow the wizard.
7. If any step fails, the agent stops, shows the exact error and which step failed, and does not retry a failed deploy or migration in a loop.

Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/