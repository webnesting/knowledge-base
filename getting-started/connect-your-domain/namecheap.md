# Connect a Namecheap domain

**Last verified:** 2026-12-08 2:35pm

This guide shows how to point a domain you bought at Namecheap to your WebNesting site. The domain stays at Namecheap. You add records on its **Advanced DNS** tab.

If you are not sure that Namecheap holds your domain's DNS, read [Connect a domain from another registrar](../connect-a-domain-from-another-registrar.md) first. It explains the records in more detail.

Namecheap offers an ALIAS record for the bare domain. For `example.com` you add an ALIAS record, and for `www` you add a CNAME.

## Before you start

- Your list of records for the site. It shows the **Type**, **Name** and **Value** of each record. Support sends you the same list.
- Your Namecheap sign-in. Use the account that owns the domain.
- Your domain uses Namecheap's own DNS: BasicDNS, FreeDNS or PremiumDNS. Namecheap shows **Host Records** only for those. If your domain uses other name servers, add the records at that company instead.

## Open the DNS page

1. Sign in to Namecheap.
2. Select **Domain List** in the left sidebar.
3. Select **Manage** next to your domain.
4. Select the **Advanced DNS** tab.
5. Find the **Host Records** section.

## Add the records

For each record in the table, do this.

1. Select **Add New Record**.
2. Choose the **Type**.
3. Enter the **Host** and the **Value**. For **Host**, enter only the first part, such as `www`, never the full domain.
4. Leave **TTL** on **Automatic**. An ALIAS record offers 5 minutes or 1 minute. Either works.
5. Save the record. Select **Save All Changes** when you finish.

| Type | Host | Value | Needed for |
|------|------|-------|------------|
| TXT Record | `_webnesting` | `webnesting-verify=` and your code, exactly as your list shows it | Every domain |
| CNAME Record | `www` | `custom-domains.webnesting.site` | A bare domain |
| ALIAS Record | `@` | `custom-domains.webnesting.site` | A bare domain |
| CNAME Record | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain |

For a bare domain, add the first three rows. For a subdomain, add the first row and the last row.

Before you save the ALIAS record, remove any other record with **Host** `@` that is a CNAME, a URL Redirect, an A or an AAAA record. Namecheap says these can conflict with the ALIAS record. Namecheap often creates a URL Redirect record and a `www` CNAME that point to a parked page.

Moving a site that is already live? Add the optional `_acme-challenge` CNAME from your list first. The [general guide](../connect-a-domain-from-another-registrar.md#moving-a-site-that-is-already-live) explains why. For a CAA record, choose **CAA Record** as the **Type** and follow [the general guide](../connect-a-domain-from-another-registrar.md#when-a-caa-record-blocks-you).

> **Important:** Do not change your name servers. Do not delete MX records. They send your email.

## Check it worked

1. Wait. Namecheap says an ALIAS record takes about 30 minutes. Other changes take 5 to 30 minutes, and some take up to 48 hours.
2. In WebNesting, select **Check now** on the **Domains** screen.
3. Open your domain in a private window. You see your site with a padlock.

If it still fails after 48 hours, read the [troubleshooting steps](../connect-a-domain-from-another-registrar.md#if-something-goes-wrong) or email Support at support@webnesting.com.

<!-- Sources, read 2026-12-08:
- https://www.namecheap.com/support/knowledgebase/article.aspx/434/2237/how-do-i-set-up-host-records-for-a-domain/ (Domain List, Manage, Advanced DNS, Host Records, Add New Record, record types, BasicDNS/FreeDNS/PremiumDNS only)
- https://www.namecheap.com/support/knowledgebase/article.aspx/10128/2237/how-to-create-an-alias-record (ALIAS record, Host @, Value, TTL 5 or 1 minute, Save All Changes, about 30 minutes, remove conflicting records)
-->
