# Set up email on your own domain

**Last verified:** 2026-12-23 1:20am

This guide helps you choose how your Helpdesk and Marketing email work with your own domain, for example `support@example.com`. It lists the steps in order and says what to do when setup does not finish.

Your website domain is a separate job. See [Connecting a custom domain](custom-domains.md) for that. The two do not clash.

## Which setup fits you

| What you have | Pick | DNS needed |
|---------------|------|------------|
| You already have a support address, in Gmail or anywhere else | Forwarding: send its mail on to the address we give you | None |
| You want to try the Helpdesk now | Forwarding: give customers the address we give you, `support@yourworkspace.webnesting.email` | None |
| You want WebNesting to read your Google Workspace inbox itself | Gmail, when it is offered | None |
| You want a new support address with no link to your own mailbox | Your own subdomain, for example `help.example.com` | 1 MX record |
| You want replies and campaigns to come from your domain | Verified domain | Up to 8 records |
| You use another mail provider | Another mail server (IMAP) | None |

Outlook and Microsoft 365 sign-in is not available yet. Use your own subdomain, or your mail server (IMAP) with an app password.

You can combine these. A common setup uses a subdomain for support mail and a verified domain for sending.

## Before you start

- You can sign in to the company that holds your domain's DNS. If you are not sure who that is, search for your domain at [who.is](https://who.is).
- You have permission to manage email in the workspace.
- For a subdomain or a verified domain, you confirm that you control the domain's DNS. A domain you do not control cannot be verified.

## Steps

1. Open your workspace, then **Settings** > **Email**.
2. Select **+ Add Inbox**. The first time, the button reads **+ Add My First Inbox**. To keep the WebNesting address you already have, select **Set Up This Address** instead; the next steps are then not needed.

![The Email settings page the first time, with the Add My First Inbox button and three quick paths: Set Up This Address, Connect Gmail and Set Up Your Subdomain](../images/getting-started/email-for-your-domain-first-run.png)

3. Under **What is it for?**, pick **Helpdesk** for support mail. Pick **Marketing** for an address that only sends campaigns.
4. Type a **Display name**. Customers see it beside your address, for example "Acme Support".
5. Type the **Email address**. A Marketing address must be on a domain that you own. The form then shows the address your campaigns go out from, such as `news@mail.example.com`.

![The Add an inbox form with Helpdesk picked, a display name and an address](../images/getting-started/email-for-your-domain-add-inbox.png)

6. Under **How does mail arrive?**, pick one choice from the table above: **Forwarding**, **Gmail**, **Your own subdomain** or **Another mail server**. **Forwarding** is picked for you. You cannot change this choice later; to use another way, add another inbox. You may not see **Gmail** yet: it waits for Google's approval.
7. With **Forwarding** or **Another mail server**, the form asks **How do answers go out?** Pick **WebNesting address** or **Your own domain**. With **Forwarding** you may also see **Your own Gmail address**. It sends replies from your Google Workspace address, and WebNesting cannot read your mail. See [Reply from your own Gmail address](../dashboard/helpdesk.md#reply-from-your-own-gmail-address).

![The mail choices, with Your own subdomain picked, the Subdomain box and a note about the DNS record](../images/getting-started/email-for-your-domain-where-mail-arrives.png)

8. Select **Save Inbox**. A Marketing sender shows **Save Sender** instead.
9. If the screen shows **DNS records**, add them at your DNS provider. Copy each **Name** and **Value** from the list. Never type them from memory.
10. Select **Verify Now**. Most records show in 5 to 30 minutes. A banner counts the records "not yet published" until all are found.
11. Select **Send Test** on the inbox row. Then write to the address from another email account and check that a ticket appears.

A Marketing sender can share your domain with a Helpdesk inbox. Each one gets its own address.

[Helpdesk: Connecting your email](../dashboard/helpdesk.md#connecting-your-email) gives the detail of each option.

## The address must be yours

You can use your WebNesting address or a domain you verified in your workspace. An address on any other domain is refused with "Use your workspace address or a domain you've verified in Email settings". That rule stops anyone from sending mail that looks like it came from another company.

## What each record is for

[Website records and email records](dns-records-website-and-email.md) explains every record and which ones to keep.

Two rules keep your everyday mail safe:

- Leave the MX records on your bare domain (`example.com`) alone. They carry the mail you read now.
- If your domain already has an SPF record, add `include:amazonses.com` to it. Do not add a second one.

## If something goes wrong

- A record shows as missing after an hour. Compare its **Name** and **Value** with your list. Check that the name is not typed twice, as in `help.example.com.example.com`.
- The subdomain already receives mail in another workspace. One subdomain serves one workspace. If the domain is yours, use **Talk to a Person…** and give us the domain.
- Mail written to your address makes no ticket. Check that the inbox on **Settings** > **Email** is on and its records show as found. Gmail rules that archive mail or send it to spam also keep it from becoming tickets.
- Replies land in spam. Verify your domain and keep the SPF, DKIM and DMARC records found. See [Helpdesk](../dashboard/helpdesk.md#option-4-verified-domain-dkim-signed-outbound).
- You see a sending limit. The shared address allows 1,000 replies a month and 200 a day. See [Email sending limits](../dashboard/email-sending-limits.md).
- Your normal email stopped. An MX record on your bare domain changed. Put the old MX records back first, then write to Support.
- A new domain never finished. We remove an unfinished setup after 14 days and send a reminder on day 12. Start again when you have time to add the records.

## Still stuck

Select the **⋮** menu, then **Talk to a Person…**. Give your domain, the address you set up and what the screen shows. A screenshot of the **Email** screen and of your DNS records helps. A person sends the first answer within one business day. See [Getting help](../account/getting-help.md).

## Where to go next

- [Website records and email records](dns-records-website-and-email.md)
- [Helpdesk](../dashboard/helpdesk.md)
- [Email sending limits](../dashboard/email-sending-limits.md)
