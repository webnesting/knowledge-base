# Connecting a custom domain

**Last verified:** 2026-12-24 10:10am

A custom domain gives your website its own professional web address, like `www.example.com`, instead of the WebNesting address. This guide explains what you can do today, and where to go for the steps at your domain registrar.

> **This guide is for your WEBSITE domain only**: the address visitors type to reach your site. Setting up your domain for **email** (so support tickets arrive at `support@example.com` or marketing campaigns send from your domain) is a separate flow with different DNS records. See the [Email Setup section in the Helpdesk guide](../dashboard/helpdesk.md#connecting-your-email) for the email side. You can use the same domain for both. They don't conflict with each other.

---

## What is a custom domain?

When you put a site on the web with **Go Live**, it gets an address like `yoursite.webnesting.site`. A custom domain replaces that with a web address you own, such as `www.example.com` or `example.org`.

Using your own domain makes your site look more professional, builds trust with visitors, and is easier for people to remember.

---

## What you can do today

- **Use the WebNesting address.** Every site gets one when you use **Go Live**. A site you are still building has no public address. Use **Preview** or **Share** until then.
- **Connect your domain after you create the site.** The **Create Site** form does not ask for a domain. Open the **Domains** screen of your site to connect one.
- **Choose how your address is written.** Open your site, then **Site Settings** > **Site Settings** > **Site Configuration**.
  - Under **Web address**, **Always use a secure address?** decides whether anyone who types `http://` is sent to the secure address.
  - **Should your address start with "www."?** decides whether visitors who type it the other way are sent to your choice. Both settings start on **Either works**.
  - When you pick one, search engines are told the move is permanent, so they list only the address you chose.
  - Once a domain is live, the page also names your **Main address** there. With your own domain, the "www." question and the main address on the **Domains** screen are the same choice, so changing one changes the other.

![The two web address questions on the Site Configuration page, each with its choices ringed](../images/getting-started/custom-domains-web-address-settings.png)

- **Open the Domains screen.** Under **Web address** on the Site Configuration page, select **Connect your own domain**. You can also select **Connect Your Domain** on a live site's card on the **Sites** page, or search for "domain". Once the site has a live domain, the button reads **Manage Domain**. Members who can only browse the site do not see it. The screen lists your site's addresses and lets you choose the main one. A site on the Free plan shows a **Choose a Plan** button instead.

![The Domains screen of a site with no domain yet, with the Add Domain button](../images/getting-started/connect-domain-domains-screen.png)

- Add a domain. On the **Domains** screen, select **Add Domain** and type your domain. The box asks **What's your domain?**.

![The Add Domain box with the question What's your domain?](../images/getting-started/connect-domain-add-domain.png)

- Pick the address visitors see. For a root domain such as `example.com`, pick the address visitors see: `www.example.com` (recommended) or `example.com`. This pick is the same setting as **Should your address start with "www."?** in **Site Configuration**, so changing either one changes both. A subdomain such as `shop.example.com` needs no pick. When your site already has a main address, Add Domain asks no pick for any domain, and visitors who type the new domain go to your main address. A site on the Free plan needs a plan first.
- Moving a site that is already live? Open **Is this domain already showing a live site? Start here** at the top of the card and add that record first. Your visitors then never see a security warning.
- Add the records. A card numbers the DNS records, with the Type, Name and Value of each and a **Copy** button beside the name and the value. It links to a step-by-step guide for your DNS provider.
- Check your progress. After you add the records, select **Check Now**. While we get your security certificate, there is nothing to do, and you can leave the page. The card changes from waiting for your DNS change, to getting your security certificate, to live. It updates without a reload and says what is wrong when something is, such as a security rule at your DNS provider that blocks the certificate.
- Give it a minute after **Check Now**. The check starts within a minute, and the card updates by itself. Selecting it again is not needed.
- Try again after a failure. A domain that failed keeps its **Check Now** button. Fix the problem the card names, then select **Check Now** to start the checks again. A site on the Free plan needs a plan first.
- Remove a domain. Select **Remove Domain** and type the address to confirm. The box names the addresses visitors lose and the address your site stays at. A slow removal shows **Being removed** in your address list and finishes by itself. Its row has no **Remove Domain** while it finishes. Until it is gone, you cannot add the same domain again. Try again afterward.
- Visitors reach your main address once it is live. Until then, visitors stay on the address they typed, and the list shows no **Main address** badge on the one still being set up.
- Bring back a paused domain. On a site with a paid plan, select **Bring It Back** on the paused card. A site with no paid plan shows **Choose a Plan** instead.
- Watch for a notice in the bell. The workspace owner gets it by email too. We tell you when we stop checking a domain whose records did not show up in 14 days, and when a live domain did not point at WebNesting for 3 days in a row. The notice names the site and opens its **Domains** page. Fix the records there, then select **Check Now**.

> **Tip:** Add only the records the card shows. A wrong record can take your email or an existing website offline.

---

## Before you start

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

## What the status on the Domains screen means

Each address in your list shows a status. The card under it says what to do.

| Status | What it means | What to do |
|--------|---------------|------------|
| Waiting for your DNS change | We cannot see your records yet. | Add the records from the card at your DNS provider. We keep checking. |
| Getting your security certificate | Your records are right. | Nothing. This takes 5 to 30 minutes. You can leave the page. |
| Ready, goes live when you publish | Your records are right. | Publish your site. |
| Live | Visitors reach your site at this address. | Nothing. |
| Needs your attention | A check failed. The card names the reason. | Fix the record the card names, then select **Check Now**. |
| Paused, needs a paid plan | The site has no paid plan. | Select **Choose a Plan**. |
| Being removed | The address is leaving the list. | Wait a few minutes. |

The reasons under **Needs your attention** are in plain words on the card. These are the common ones:

- "We cannot see the ownership record at your DNS provider yet." The TXT record is missing or has a typo. Copy it again from the card.
- "This address does not point to your site yet." The address record is missing. Add it.
- "This address still points to another service." An old record is still there. Change it to the value on the card.
- "A security rule at your DNS provider blocks our certificate." Add the CAA record the card shows. Keep the CAA records you already have.

## If your domain is not working

- **Check your DNS records.** Sign in at your registrar and confirm the record matches the card on the **Domains** screen, with no typos in the host name or the value.
- **Wait for DNS to update.** Changes can take up to 48 hours.
- **Try a private window.** Your browser may remember the old address. Open your domain in a private or incognito window.
- **Security warning in the browser.** The certificate may still be on its way. Wait and try again. It can only be issued once your domain points to WebNesting.
- **Wrong site appears.** The record may point to another host. Check the value against the card on the **Domains** screen.
- **Some visitors see another site.** Your domain may also have an IPv6 record (type `AAAA`) that points to another service. The card tells you when it finds one. Delete the `AAAA` record at your DNS provider.
- **Works without "www." but not with it, or the other way round.** Add a record for both versions, then check **Should your address start with "www."?** in **Site Configuration**. A subdomain such as `help.example.com` needs only its own record, with no "www." version.

Still not working after 48 hours? Email Support at support@webnesting.com. Include your domain name and a screenshot of your DNS settings so Support can help you quickly.

---

## Related guides

- **[Connect a domain from another registrar](connect-a-domain-from-another-registrar.md)**: Where to find DNS settings, what to add and what to leave alone
- **[Website records and email records](dns-records-website-and-email.md)**: Which records do which job, and which to keep
- **[Set up email on your own domain](email-for-your-domain.md)**: Support mail and campaigns from your own domain
- **[Site settings](../dashboard/site-settings.md)**: Full overview of all site settings
- **[Troubleshooting](troubleshooting.md)**: Solutions for other common issues
