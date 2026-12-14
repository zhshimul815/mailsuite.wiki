MailSuite mailboxes live on your own custom domain, inside one team/workspace instance.

## Addresses
Each mailbox has a primary address, and can also have aliases and plus addressing (`name+tag@domain`). A domain can optionally have a catch-all mailbox, so mail to otherwise-unknown addresses on that domain still lands somewhere you control.

## Shared mailboxes and access
Mailboxes can be shared with the team. Access is controlled per member through the mailbox access matrix (`full` or `read_only`), alongside the owner / admin / staff roles.

## Inbound routing
Inbound mail arrives through Cloudflare Email Routing to the Email Worker, then raw `.eml` storage in R2, queue processing, parsing, threading, and folder placement. Resolution order includes exact address, alias, plus addressing, then catch-all.

## Quotas
Per-mailbox storage quotas are admin-set, with warnings at 80% and 100%. Inbound mail is never bounced for quota.

Project overview: https://meetblogging.tech/open-source/mailsuite/