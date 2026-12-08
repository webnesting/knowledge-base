# Connect a Squarespace Domains domain

**Last verified:** 2026-12-08 2:35pm

This guide shows how to point a domain you bought through Squarespace Domains to your WebNesting site. The domain stays at Squarespace. You add records in its DNS settings.

If you are not sure that Squarespace holds your domain's DNS, read [Connect a domain from another registrar](../connect-a-domain-from-another-registrar.md) first. It explains the records in more detail.

Squarespace offers an ALIAS record for the bare domain. For `example.com` you add an ALIAS record, and for `www` you add a CNAME.

## Before you start

- Your list of records for the site. It shows the **Type**, **Name** and **Value** of each record. Support sends you the same list.
- Your Squarespace sign-in and password. Squarespace asks for the password again before it saves a record. If you use two-factor sign-in, have your second step ready.
- Your domain uses Squarespace's default name servers. They end in `squarespacedns.com`, `googledomains.com`, `nsone.net` or `systemdns.com`. To see yours, select your domain, then **DNS**, then **Domain Nameservers**. If your domain uses other name servers, add the records at that company instead.

## Open the DNS page

1. Go to `account.squarespace.com/domains` and sign in.
2. Select your domain.
3. Select **DNS**, then **DNS Settings**.
4. Scroll down to **Custom Records**.

## Before an ALIAS record

Squarespace does not save an ALIAS record while DNSSEC is on.

1. Select **DNS**, then **DNSSEC**.
2. Make sure the switch beside **DNS Security Extensions** is off.

## Add the records

For each record in the table, do this.

1. Select **Add record**.
2. Enter your current password, or confirm with your two-factor method. Select **Continue**.
3. Choose the record from the **Type** menu.
4. Enter the **Name**. Then enter the value in the box for that type. It is named **Data** for a CNAME and an ALIAS.
5. Select **Save**.

| Type | Name | Data | Needed for |
|------|------|------|------------|
| TXT | `_webnesting` | `webnesting-verify=` and your code, exactly as your list shows it | Every domain |
| CNAME | `www` | `custom-domains.webnesting.site` | A bare domain |
| ALIAS | `@` | `custom-domains.webnesting.site` | A bare domain |
| CNAME | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain |

For a bare domain, add the first three rows. For a subdomain, add the first row and the last row.

The **Name** of a CNAME can never be `@`. Enter the value without slashes or colons. If Squarespace already lists a record with the same name, edit it with the pencil icon instead of adding a second one.

Moving a site that is already live? Add the optional `_acme-challenge` CNAME from your list first. The [general guide](../connect-a-domain-from-another-registrar.md#moving-a-site-that-is-already-live) explains why. For a CAA record, choose **CAA** as the **Type** and follow [the general guide](../connect-a-domain-from-another-registrar.md#when-a-caa-record-blocks-you).

> **Important:** Do not change your name servers. Do not delete MX records. They send your email.

## Check it worked

1. Wait. Squarespace says changes can take 24 to 48 hours. Many finish in 5 to 30 minutes.
2. In WebNesting, select **Check now** on the **Domains** screen.
3. Open your domain in a private window. You see your site with a padlock.

If it still fails after 48 hours, read the [troubleshooting steps](../connect-a-domain-from-another-registrar.md#if-something-goes-wrong) or email Support at support@webnesting.com.

<!-- Sources, read 2026-12-08:
- https://support.squarespace.com/hc/en-us/articles/31119879125645-DNS-records-for-web-hosting (DNS Settings, Custom Records, Add record, Type, Name, Data; ALIAS with Name @; DNSSEC must be off for ALIAS; CNAME Name cannot be @)
- https://support.squarespace.com/hc/en-us/articles/360002101888-Squarespace-domain-DNS-settings (account.squarespace.com/domains, DNS, pencil icon, password prompt, 24 to 48 hours, TXT listed under Text records)
- https://support.squarespace.com/hc/en-us/articles/4404183898125-Review-change-or-reset-your-domain-s-nameservers (default name servers end in .googledomains.com, .nsone.net, .squarespacedns.com, .systemdns.com; DNS, Domain Nameservers)
-->
