# Connect a Cloudflare domain

**Last verified:** 2026-12-08 2:35pm

This guide shows how to point a domain whose DNS is at Cloudflare to your WebNesting site. This covers domains bought at Cloudflare and domains that use Cloudflare's name servers.

If you are not sure that Cloudflare holds your domain's DNS, read [Connect a domain from another registrar](../connect-a-domain-from-another-registrar.md) first. It explains the records in more detail.

Cloudflare supports a CNAME on the bare domain. It turns the record into an address automatically, which Cloudflare calls CNAME flattening. For `example.com` you add a CNAME with the **Name** `@`. You do not need an A record.

## Before you start

- Your list of records for the site. It shows the **Type**, **Name** and **Value** of each record. Support sends you the same list.
- Your Cloudflare sign-in. Use the account that owns the domain.

## Open the DNS page

1. Sign in to the Cloudflare dashboard.
2. Select your domain.
3. Select **DNS**, then **Records**.

## Add the records

For each record in the table, do this.

1. Select **Add record**.
2. Choose the **Type**.
3. Enter the **Name** and the value. The value box is named **Target** for a CNAME and **Content** for a TXT record.
4. For a CNAME, set **Proxy status** to **DNS only**. The cloud icon turns grey.
5. Leave **TTL** on **Auto**.
6. Select **Save**.

| Type | Name | Target or content | Needed for |
|------|------|-------------------|------------|
| TXT | `_webnesting` | `webnesting-verify=` and your code, exactly as your list shows it | Every domain |
| CNAME | `www` | `custom-domains.webnesting.site` | A bare domain |
| CNAME | `@` | `custom-domains.webnesting.site` | A bare domain |
| CNAME | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain |

For a bare domain, add the first three rows. For a subdomain, add the first row and the last row.

Keep **Proxy status** on **DNS only** (grey cloud). With **Proxied** (orange cloud), Cloudflare answers for your domain with its own addresses, so WebNesting cannot check the record or issue your security certificate. If Cloudflare already lists a record with the same name, edit that record instead of adding a second one.

Moving a site that is already live? Add the optional `_acme-challenge` CNAME from your list first. Set its **Proxy status** to **DNS only**. The [general guide](../connect-a-domain-from-another-registrar.md#moving-a-site-that-is-already-live) explains why. For a CAA record, choose **CAA** as the **Type** and follow [the general guide](../connect-a-domain-from-another-registrar.md#when-a-caa-record-blocks-you).

> **Important:** Do not change your name servers. Do not delete MX records. They send your email.

## Check it worked

1. Wait. Cloudflare changes are often quick. Allow 5 to 30 minutes, and up to 48 hours.
2. In WebNesting, select **Check now** on the **Domains** screen.
3. Open your domain in a private window. You see your site with a padlock.

If it still fails after 48 hours, read the [troubleshooting steps](../connect-a-domain-from-another-registrar.md#if-something-goes-wrong) or email Support at support@webnesting.com.

<!-- Sources, read 2026-12-08:
- https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/ (DNS Records page, Add record, Type, Proxy status, TTL, Save)
- https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-zone-apex/ (CNAME with Name @ and Target at the zone apex works because of CNAME flattening)
- https://developers.cloudflare.com/dns/cname-flattening/set-up-cname-flattening/ (flattening on by default for all plans for a CNAME at the zone apex)
- https://developers.cloudflare.com/dns/manage-dns-records/reference/proxied-dns-records/ (Proxied orange cloud, DNS only grey cloud)
Not stated on those pages, so check on first use: the sidebar path DNS > Records, and the label Content for a TXT value.
-->
