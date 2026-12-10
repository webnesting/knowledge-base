# Connecting a custom domain

**Last verified:** 2026-12-09 7:52pm

A custom domain gives your website its own professional web address, like `www.example.com`, instead of the WebNesting address. This guide explains what you can do today, and where to go for the steps at your domain registrar.

> **This guide is for your WEBSITE domain only**: the address visitors type to reach your site. Setting up your domain for **email** (so support tickets arrive at `support@example.com` or marketing campaigns send from your domain) is a separate flow with different DNS records. See the [Email Setup section in the Helpdesk guide](../dashboard/helpdesk.md#connecting-your-email) for the email side. You can use the same domain for both. They don't conflict with each other.

---

## What Is a Custom Domain?

When you put a site on the web with **Go Live**, it gets an address like `yoursite.webnesting.site`. A custom domain replaces that with a web address you own, such as `www.example.com` or `example.org`.

Using your own domain makes your site look more professional, builds trust with visitors, and is easier for people to remember.

---

## What you can do today

- **Use the WebNesting address.** Every site gets one when you use **Go Live**. A site you are still building has no public address. Use **Preview** or **Share** until then.
- **Connect your domain after you create the site.** The **Create Site** form does not ask for a domain. Open the **Domains** screen of your site to connect one.
- **Choose how your address is written.** Open your site, then **Settings** > **Site Settings** > **Site Configuration**. Under **Web address**, **Always use a secure address?** decides whether anyone who types `http://` is sent to the secure address. **Should your address start with "www."?** decides whether visitors who type it the other way are sent to your choice. Both settings start on **Either works**. When you pick one, search engines are told the move is permanent, so they list only the address you chose.

![The two web address questions on the Site Configuration page, each with its choices ringed](../images/getting-started/custom-domains-web-address-settings.png)

- **Open the Domains screen.** Under **Web address** on the Site Configuration page, select **Connect your own domain**. You can also select **Connect Your Domain** on a live site's card on the **Sites** page, or search for "domain". Once the site has a live domain, the button reads **Manage Domain**. Members who can only browse the site do not see it. The screen lists your site's addresses and lets you choose the main one. A site on the Free plan shows a **Choose a Plan** button instead.

- Add a domain. On the **Domains** screen, select **Add Domain** and type your domain. For a root domain such as `example.com`, pick the address visitors see: `www.example.com` (recommended) or `example.com`. This pick is the same setting as **Should your address start with "www."?** in **Site Configuration**, so changing either one changes both. A subdomain such as `shop.example.com` needs no pick. When your site already has a main address, Add Domain asks no pick for any domain, and visitors who type the new domain go to your main address. A site on the Free plan needs a plan first.
- Add the records. A card lists each DNS record with its Type, Name and Value and a **Copy** button on each. It links to a step-by-step guide for your DNS provider.
- Check your progress. After you add the records, select **Check Now**. The card changes from waiting for your DNS change, to getting your security certificate, to live. It updates without a reload and says what is wrong when something is, such as a security rule at your DNS provider that blocks the certificate.
- Give it a minute after **Check Now**. The check starts within a minute, and the card updates by itself. Selecting it again is not needed.
- Try again after a failure. A domain that failed keeps its **Check Now** button. Fix the problem the card names, then select **Check Now** to start the checks again. A site on the Free plan needs a plan first.
- Remove a domain. Select **Remove Domain** and type the address to confirm. A slow removal shows **Being removed** in your address list and finishes by itself. Its row has no **Remove Domain** while it finishes. Until it is gone, you cannot add the same domain again. Try again afterward.
- Visitors reach your main address once it is live. Until then, visitors stay on the address they typed, and the list shows no **Main address** badge on the one still being set up.
- Bring back a paused domain. On a site with a paid plan, select **Check Now** on the paused card. A site with no paid plan shows **Choose a Plan** instead.
- Watch for a notice in the bell. We tell you when we stop checking a domain whose records did not show up in 14 days, and when a live domain did not point at WebNesting for 3 days in a row. The notice names the site and opens its **Domains** page. Fix the records there, then select **Check Now**.

> **Tip:** Add only the records the card shows. A wrong record can take your email or an existing website offline.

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

- **Check your DNS records.** Sign in at your registrar and confirm the record matches the card on the **Domains** screen, with no typos in the host name or the value.
- **Wait for DNS to update.** Changes can take up to 48 hours.
- **Try a private window.** Your browser may remember the old address. Open your domain in a private or incognito window.
- **Security warning in the browser.** The certificate may still be on its way. Wait and try again. It can only be issued once your domain points to WebNesting.
- **Wrong site appears.** The record may point to another host. Check the value against the card on the **Domains** screen.
- **Some visitors see another site.** Your domain may also have an IPv6 record (type `AAAA`) that points to another service. The card tells you when it finds one. Delete the `AAAA` record at your DNS provider.
- **"We're still moving … to this page."** Your site already showed at your own domain, and WebNesting is moving that domain onto the **Domains** screen. Wait a few minutes, then select **Add Domain** again.
- **Works without "www." but not with it, or the other way round.** Add a record for both versions, then check **Should your address start with "www."?** in **Site Configuration**. A subdomain such as `help.example.com` needs only its own record, with no "www." version.

Still not working after 48 hours? Email Support at support@webnesting.com. Include your domain name and a screenshot of your DNS settings so Support can help you quickly.

---

## Related Guides

- **[Connect a domain from another registrar](connect-a-domain-from-another-registrar.md)** -- Where to find DNS settings, what to add and what to leave alone
- **[Site settings](../dashboard/site-settings.md)**: Full overview of all site settings
- **[Troubleshooting](troubleshooting.md)** -- Solutions for other common issues
