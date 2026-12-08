# Connect a Porkbun domain

**Last verified:** 2026-12-08 2:35pm

This guide shows how to point a domain you bought at Porkbun to your WebNesting site. The domain stays at Porkbun. You add records in its DNS settings.

If you are not sure that Porkbun holds your domain's DNS, read [Connect a domain from another registrar](../connect-a-domain-from-another-registrar.md) first. It explains the records in more detail.

Porkbun offers an ALIAS record for the bare domain. For `example.com` you add an ALIAS record, and for `www` you add a CNAME.

## Before you start

- Your list of records for the site. It shows the **Type**, **Name** and **Value** of each record. Support sends you the same list.
- Your Porkbun sign-in. Use the account that owns the domain.
- Your domain uses Porkbun's own name servers. They end in `ns.porkbun.com`. If your domain uses other name servers, add the records at that company instead.

## Open the DNS page

1. Sign in to Porkbun. You land on **Domain Management**. You can also select **ACCOUNT** at the top right, then **Domain Management**.
2. Find your domain and select the **DNS** button under its name.
3. The **Manage DNS Records** menu opens.

## Add the records

For each record in the table, do this.

1. Select **Add Record**.
2. Choose the **Type**.
3. Enter the **Host** and the **Answer**. For the bare domain, leave **Host** empty.
4. Leave **TTL** on its default.
5. Select **Add**. Then select **Back** to see your records.

| Type | Host | Answer | Needed for |
|------|------|--------|------------|
| TXT | `_webnesting` | `webnesting-verify=` and your code, exactly as your list shows it | Every domain |
| CNAME | `www` | `custom-domains.webnesting.site` | A bare domain |
| ALIAS | Empty | `custom-domains.webnesting.site` | A bare domain |
| CNAME | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain |

For a bare domain, add the first three rows. For a subdomain, add the first row and the last row.

Porkbun says an ALIAS record points to a host name like a CNAME does, and works for the bare domain. If Porkbun already lists a record for the same host, such as a parked page, edit or delete it first. A host can have only one CNAME.

Moving a site that is already live? Add the optional `_acme-challenge` CNAME from your list first. The [general guide](../connect-a-domain-from-another-registrar.md#moving-a-site-that-is-already-live) explains why. For a CAA record, choose **CAA** as the **Type** and follow [the general guide](../connect-a-domain-from-another-registrar.md#when-a-caa-record-blocks-you).

> **Important:** Do not change your name servers. Do not delete MX records. They send your email.

## Check it worked

1. Wait. Most changes finish in 5 to 30 minutes. Some take up to 48 hours.
2. In WebNesting, select **Check now** on the **Domains** screen.
3. Open your domain in a private window. You see your site with a padlock.

If it still fails after 48 hours, read the [troubleshooting steps](../connect-a-domain-from-another-registrar.md#if-something-goes-wrong) or email Support at support@webnesting.com.

<!-- Sources, read 2026-12-08:
- https://kb.porkbun.com/article/231-how-to-add-dns-records-on-porkbun (Domain Management, DNS button, Manage DNS Records, Add Record, Type, Host blank for root, Answer, TTL, Add, Back; ALIAS works on the root domain)
-->
