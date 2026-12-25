# Website records and email records

**Last verified:** 2026-12-24 11:33pm

Your domain can hold records for a website and records for email. WebNesting asks you to add some of each. This guide says which records belong to which job, which ones you must keep, and how to fix the usual mistakes.

You do not need this guide to connect a domain. The steps are in [Connecting a custom domain](custom-domains.md). Read this guide when you wonder if a record is safe to change.

## Two jobs, two sets of records

| Job | Where WebNesting shows the records | What they do |
|-----|------------------------------------|--------------|
| Your website opens at your domain | The **Domains** screen of your site | Send visitors to your site and show that you own the domain. |
| Your email arrives and is trusted | **Settings** > **Email** | Send mail written to your address into your Helpdesk, and show that mail from your domain is really from you. |

The two sets do not clash, so one domain can do both jobs. Each set has its own list. Each list shows the **Type**, **Name** and **Value** of every record.

## Records for your website

| Type | Name | What it does |
|------|------|--------------|
| TXT | `_webnesting` | Shows that you own the domain. |
| CNAME | `www`, or your subdomain | Sends visitors to WebNesting. |
| A | `@` (your bare domain) | Sends visitors who type `example.com` to WebNesting. |
| CNAME | `_acme-challenge` | Optional. Gets your security certificate ready before you move a live site. |
| CAA | `@` | Only when your domain already limits who may issue certificates. |

The steps and the exact values are in [Connect a domain from another registrar](connect-a-domain-from-another-registrar.md).

## Records for your email

The list on **Settings** > **Email** shows only the records your setup needs.

| Type | Name | What it does | When you need it |
|------|------|--------------|------------------|
| TXT | A name your list shows | Shows that you own the domain. | Verifying a domain to send mail |
| CNAME (3 records) | `your-code._domainkey.example.com` | Signs your outgoing mail so inboxes trust it. This is called DKIM. | Verifying a domain to send mail |
| MX and TXT | `bounces.example.com` | Makes bounce notices name your domain, not ours. | Verifying a domain to send mail |
| TXT | `example.com` | Says which servers may send for your domain. This is called SPF. | Verifying a domain to send mail |
| TXT | `_dmarc.example.com` | Tells inboxes what to do with mail that fails the checks. This is called DMARC. | Recommended. Your list shows it. |
| MX | A subdomain such as `help.example.com` | Sends mail written to that subdomain into your Helpdesk. | Receiving support mail on your own subdomain |

Add the values exactly as your list shows them. When you select **Verify Now**, the list marks each record as found or missing.

## Records to keep

- MX records on your bare domain (`example.com`). They carry the mail you read every day, for example in Gmail or Microsoft 365. WebNesting never asks you to change them. If your mail stopped, an MX record changed. Put the old values back.
- Your name servers. A change moves every record to another provider.
- A record you did not add and do not recognize. Another service may use it. Ask the service first.

## Two common mistakes

### A second SPF record

A domain may hold only one SPF record. It is the TXT record whose value starts with `v=spf1`. Two of them break SPF. If you already use Google Workspace, Microsoft 365 or another sender, do not add a second one. Add `include:amazonses.com` inside the one you have, before the last part (`~all` or `-all`). Your **Email** screen counts any one SPF record as present.

### A name typed twice

Some providers add your domain to the end of the name for you. If you type `www.example.com`, they save `www.example.com.example.com`. Type only `www`, or remove the extra part.

## How long it takes

Most records show within 5 to 30 minutes. Some take up to 48 hours. Select **Verify Now** on the email list, or **Check Now** on the **Domains** screen of your site, to look again.

An email domain you start and do not finish is removed after 14 days. You get a reminder after 12 days. A domain whose records are all there stays, also when you added them late. A domain that was verified once stays when its records break. See [When the records are not finished](../dashboard/connecting-your-email.md#when-the-records-are-not-finished).

## If you are stuck

- Compare each record with your list, one character at a time.
- Open the guide for your provider: [GoDaddy](connect-your-domain/godaddy.md), [Namecheap](connect-your-domain/namecheap.md), [Cloudflare](connect-your-domain/cloudflare.md), [Squarespace Domains](connect-your-domain/squarespace-domains.md), [IONOS](connect-your-domain/ionos.md) or [Porkbun](connect-your-domain/porkbun.md).
- After 48 hours, select the **⋮** menu, then **Talk to a Person**. Give your domain and a screenshot of your DNS records. See [Getting help](../account/getting-help.md).

## Where to go next

- [Set up email on your own domain](email-for-your-domain.md)
- [Connecting a custom domain](custom-domains.md)
- [Troubleshooting](troubleshooting.md)
