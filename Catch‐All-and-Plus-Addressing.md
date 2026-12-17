# Catch-All and Plus Addressing

MailSuite mailboxes support three kinds of addresses on your custom domain.

## Primary addresses and aliases

Each mailbox has a primary address and can have aliases — extra addresses that deliver into the same mailbox. The compose From selector lets you send from accessible mailboxes and aliases.

## Plus addressing

Addresses like `name+tag@domain` deliver to the `name@domain` mailbox. Use tags to see where an address was shared (`you+shop@domain`, `you+newsletter@domain`) and pair them with filters/rules to file mail automatically.

## Catch-all mailbox

A domain can optionally designate one mailbox as catch-all. Mail sent to any address at the domain that does not match a mailbox or alias lands in the catch-all instead of bouncing.

Use catch-all when:

- You publish role addresses casually and do not want to create each one
- You are migrating and want to catch mail to old addresses

Think twice when:

- The domain receives dictionary-attack spam — a catch-all accepts all of it
- You want unknown addresses to bounce so senders know they mistyped

Catch-all is per-domain and optional; it is configured in the admin domains area alongside aliases.

## Related

- Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/
- See also Mailboxes and Aliases and Email Routing.