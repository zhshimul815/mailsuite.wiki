MailSuite runs on the operator's own Cloudflare account. The product itself has no licence fee and no per-seat fee; costs, if any, are the operator's Cloudflare plan, domain, and sending-provider usage. Re-verify the limits below against Cloudflare's published limits — they change.

## Free-tier limits
| Resource | Free limit |
|---|---|
| Workers requests | 100,000 / day |
| Workers CPU | 10 ms / invocation (free) |
| D1 reads / writes | 5M rows read / 100k rows written per day; 5 GB total storage |
| R2 storage | 10 GB free; egress free |
| Queues | 10,000 operations / day (free) |
| Email Routing | Free; per-message size ~25 MB |

## Realistic capacity
- About 3,000–5,000 inbound emails/day and similar outbound before Queues operations and D1 writes bind.
- That volume suits roughly 10–40 active mailboxes at 50–150 mails/mailbox/day, plus dashboard and booking traffic inside 100,000 requests/day.
- At ~75 KB average raw + attachments per mail, 10 GB of R2 ≈ 130,000+ stored emails.
- Walls in order: Queues operations first, then D1 writes, then Workers requests.

## When paid plans enter
Workers Paid ($5/mo) is required only if you select Cloudflare Email Sending. Sending-provider limits are separate — for example Resend free is 3,000/month and 100/day, and a new Amazon SES account starts in the sandbox at 200/day to verified recipients only. The admin overview shows free-tier meters (Workers requests, D1 storage, R2 storage) so you can see which wall is approaching.

Project overview and showcase: https://meetblogging.tech/open-source/mailsuite/