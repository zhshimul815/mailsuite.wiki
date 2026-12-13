# Setup Wizard

After deploying, open `/setup` on your Worker URL and enter the `SETUP_TOKEN` value once to create the owner account. The wizard then walks through the rest:

1. Paste one scoped Cloudflare API token
2. Add a domain and enable Email Routing
3. Write the MX/SPF/DKIM/DMARC records and verify DNS
4. Choose a sending provider (Resend, Amazon SES, or Cloudflare Email Sending)
5. Send a test email
6. Create the first mailbox

The point of the wizard is that after the token step you do not need to open the Cloudflare dashboard to finish setup.

## Related

- MailSuite overview and showcase: https://meetblogging.tech/open-source/mailsuite/