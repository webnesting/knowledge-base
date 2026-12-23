# Connect a domain from another registrar

**Last verified:** 2026-12-23 1:20am

You own a domain, for example `example.com`, and you want your WebNesting site to open at that address. This guide works at any registrar or DNS provider. Your domain stays registered where you bought it. You add a few DNS records there.

If your domain is at one of these providers, use its own guide. It names the exact buttons and boxes you see.

- [GoDaddy](connect-your-domain/godaddy.md)
- [Namecheap](connect-your-domain/namecheap.md)
- [Cloudflare](connect-your-domain/cloudflare.md)
- [Squarespace Domains](connect-your-domain/squarespace-domains.md)
- [IONOS](connect-your-domain/ionos.md)
- [Porkbun](connect-your-domain/porkbun.md)

To start from the app, read [Connecting a custom domain](custom-domains.md) first.

## Before you start

- Your site is published, and you can open its **Domains** screen. [Connecting a custom domain](custom-domains.md) shows where it is.
- You can sign in to the website of the company that holds your domain's DNS. Use the account that owns the domain.
- You have added your domain on the **Domains** screen. It lists each record's **Type**, **Name** and **Value**. Never guess a value, because a wrong value can take your domain offline.
- You know whether your domain already runs a website or email. If it does, change only the records in this guide.

> **Tip:** Not sure who holds your domain's DNS? Search for your domain at [who.is](https://who.is). The result shows the name servers, and their names usually show the company. For example, `ns.cloudflare.com` means Cloudflare.

## What a DNS record is

DNS is the internet's address book. A DNS record is one line in that book. Each line has a **Type**, a **Name** and a **Value**. You add a few lines that send visitors to your WebNesting site.

- A CNAME record sends one name to another name.
- An A record sends a name to a number, called an IP address.
- An ALIAS record does the same job as a CNAME, and it also works for your bare domain, `example.com`. Not every provider has it.
- A TXT record holds a short piece of text. WebNesting uses one to check that you own the domain.
- A CAA record says which companies may issue a security certificate for your domain.

## Which address do you connect?

- A bare domain and its `www` version, for example `example.com` and `www.example.com`: add records 1, 2 and 3.
- A subdomain, for example `shop.example.com`: add records 1 and 4.

## The records

| # | Type | Name | Value | Needed for |
|---|------|------|-------|------------|
| 1 | TXT | `_webnesting` | `webnesting-verify=` and your code, exactly as your list shows it | Every domain. It proves you own the domain. |
| 2 | CNAME | `www` | `custom-domains.webnesting.site` | A bare domain. It covers the `www` version. |
| 3 | A | `@` | The number your list shows | A bare domain. `@` means the bare domain itself. |
| 4 | CNAME | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain. |

Record 3 is for the bare domain. Some providers offer an ALIAS record, or a CNAME that works on the bare domain. If yours does, you may use it instead of the A record. Choose **Type** ALIAS, **Name** `@` and **Value** `custom-domains.webnesting.site`. If your provider has neither, use the A record. A provider that does not allow a CNAME on the bare domain refuses it.

Some providers want only the first part of a name, for example `www`. Others want the full name, `www.example.com`. Enter what the provider's own example shows. If the full name ends up twice, as in `www.example.com.example.com`, remove the extra part.

> **Important:** Do not change your name servers. Do not delete MX records. MX records send your email, and changing them can stop it.

## Steps

1. Sign in at the company that holds your domain's DNS.
2. Open the DNS records of your domain. Providers call this page **DNS**, **DNS management**, **DNS records** or **Advanced DNS**.
3. Choose the button that adds a record. It is often named **Add record** or **Add new record**.
4. Add record 1. Choose **Type** TXT, then enter the **Name** and the **Value** from the table.
5. Save the record.
6. Add the next record from the table in the same way. Leave **TTL** on its default or on **Auto**.
7. If a record with the same **Type** and **Name** already exists, change it instead of adding a second one. A name can have only one CNAME. An existing record often points to a parked page.
8. Go back to your site and select **Check now** on the **Domains** screen.

## Moving a site that is already live

If visitors already use your domain at another host, they must not see a security warning. Add this optional record first, before records 2 and 3.

| Type | Name | Value |
|------|------|-------|
| CNAME | `_acme-challenge` for a bare domain, or `_acme-challenge.shop` for the subdomain `shop` | The value your list shows |

This record makes your security certificate ready before visitors move. Add the other records when your list shows the certificate is ready.

## When a CAA record blocks you

A CAA record limits who may issue a certificate for your domain. If your domain has one that blocks WebNesting, your list shows the records to add.

1. Open the DNS records of your domain.
2. Add each CAA record your list shows. Use the same **Name** as the CAA records you have (usually `@`). If your provider has a box for each part of the value, `0` is the **Flags**, `issue` is the **Tag**, and the text in quotes is the **Value**.
3. Keep the CAA records you already have. Other services may use them.

## Check it worked

1. Wait. Most changes finish in 5 to 30 minutes. Some take up to 48 hours.
2. Open your domain in a private or incognito window.
3. You see your WebNesting site. The address starts with `https://` and shows a padlock.

Your secure address turns on by itself once the domain points to your site. If your browser shows a security warning, wait a few minutes and try again.

## If something goes wrong

- The domain still shows the old site or an error. Wait longer, then check the records for typos in the name and the value.
- Your browser shows a security warning. The certificate may still be on its way. Wait up to an hour and try again.
- A different site appears. A record points somewhere else. Compare each value with your list.
- The address works with "www." but not without it, or the other way round. Add the records for both versions. Then open your site's **Site Settings** > **Site Settings** > **Site Configuration** and check **Should your address start with "www."?**.
- Your email stopped. An email record changed. Put the old MX records back, then email Support.

Still stuck after 48 hours? Email Support at support@webnesting.com. Include your domain name and a screenshot of your DNS records.

## Where to go next

- [Connecting a custom domain](custom-domains.md)
- [Site settings](../dashboard/site-settings.md)
- [Troubleshooting](troubleshooting.md)
