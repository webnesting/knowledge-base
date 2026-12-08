# Connecting a custom domain

**Last verified:** 2026-12-08 4:04pm

A custom domain gives your website its own professional web address, like `www.example.com`, instead of the WebNesting address. This guide explains what you can do today, and where to go for the steps at your domain registrar.

> **This guide is for your WEBSITE domain only**: the address visitors type to reach your site. Setting up your domain for **email** (so support tickets arrive at `support@example.com` or marketing campaigns send from your domain) is a separate flow with different DNS records. See the [Email Setup section in the Helpdesk guide](../dashboard/helpdesk.md#connecting-your-email) for the email side. You can use the same domain for both. They don't conflict with each other.

---

## What Is a Custom Domain?

When you put a site on the web with **Go Live**, it gets an address like `yoursite.webnesting.site`. A custom domain replaces that with a web address you own, such as `www.example.com` or `example.org`.

Using your own domain makes your site look more professional, builds trust with visitors, and is easier for people to remember.

---

## What you can do today

- **Use the WebNesting address.** Every site gets one when you use **Go Live**. A site you are still building has no public address. Use **Preview** or **Share** until then.
- **Enter your domain when you create a site.** The **Create Site** form has a **Custom Domain (optional)** box. Leave it blank to use the WebNesting address. A site that already has a domain keeps it, and the domain starts working when you use **Go Live**.
- **Choose how your address is written.** Open your site, then **Settings** > **Site Settings** > **Site Configuration**. Under **Web address**, **Always use a secure address?** decides whether anyone who types `http://` is sent to the secure address. **Should your address start with "www."?** decides whether visitors who type it the other way are sent to your choice. Both settings start on **Either works**. When you pick one, search engines are told the move is permanent, so they list only the address you chose.

![The two web address questions on the Site Configuration page, each with its choices ringed](../images/getting-started/custom-domains-web-address-settings.png)

- **Open the Domains screen.** Under **Web address** on the Site Configuration page, select **Connect your own domain**. You can also select **Connect Your Domain** on a live site's card on the **Sites** page, or search for "domain". The screen lists your site's addresses and lets you choose the main one. A site on the Free plan shows a **Choose a Plan** button instead.

A screen in the app where you connect, check and change a domain later is not available yet. Until it is, email Support at support@webnesting.com with your site name and your domain name. Support tells you what to do next.

> **Tip:** Do not change anything at your registrar before Support answers. A wrong record can take your email or an existing website offline.

---

## Before You Start

To connect a custom domain, you will need:

- **A registered domain name.** You can buy one from any domain registrar, such as GoDaddy, Namecheap, Cloudflare or Squarespace Domains.
- **Access to your domain registrar's DNS settings.** This is the control panel where you manage your domain. You will need to sign in to your registrar's website to make changes.

> **Tip:** If you are not sure who your domain registrar is, search for your domain at [who.is](https://who.is) -- it shows where the domain is registered.

The steps at the registrar are in [Connect a domain from another registrar](connect-a-domain-from-another-registrar.md). Step-by-step guides with the exact buttons: [GoDaddy](connect-your-domain/godaddy.md), [Namecheap](connect-your-domain/namecheap.md), [Cloudflare](connect-your-domain/cloudflare.md), [Squarespace Domains](connect-your-domain/squarespace-domains.md), [IONOS](connect-your-domain/ionos.md) and [Porkbun](connect-your-domain/porkbun.md).

---

## What happens after the records are added

- **Wait for DNS to update.** Most changes finish within an hour. Some take up to 48 hours. Your domain may work on and off while it spreads. That is normal.
- **Your secure address turns on by itself.** WebNesting issues a security certificate once your domain points to your site, so the address starts with `https://` and visitors see a padlock. There is nothing to set up. Certificates usually finish in a few minutes after your domain points to WebNesting, and can take up to an hour. If your browser shows a security warning in that time, wait a few minutes and try again.

---

## If your domain is not working

- **Check your DNS records.** Sign in at your registrar and confirm the record matches what Support gave you, with no typos in the host name or the value.
- **Wait for DNS to update.** Changes can take up to 48 hours.
- **Try a private window.** Your browser may remember the old address. Open your domain in a private or incognito window.
- **Security warning in the browser.** The certificate may still be on its way. Wait and try again. It can only be issued once your domain points to WebNesting.
- **Wrong site appears.** The record may point to another host. Check the value against what Support gave you.
- **Works without "www." but not with it, or the other way round.** Add a record for both versions, then check **Should your address start with "www."?** in **Site Configuration**. A subdomain such as `help.example.com` needs only its own record, with no "www." version.

Still not working after 48 hours? Email Support at support@webnesting.com. Include your domain name and a screenshot of your DNS settings so Support can help you quickly.

---

## Related Guides

- **[Connect a domain from another registrar](connect-a-domain-from-another-registrar.md)** -- Where to find DNS settings, what to add and what to leave alone
- **[Site settings](../dashboard/site-settings.md)**: Full overview of all site settings
- **[Troubleshooting](troubleshooting.md)** -- Solutions for other common issues
