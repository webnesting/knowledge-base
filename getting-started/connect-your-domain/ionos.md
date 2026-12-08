# Connect an IONOS domain

**Last verified:** 2026-12-08 2:35pm

This guide shows how to point a domain you bought at IONOS to your WebNesting site. The domain stays at IONOS. You add records in its DNS settings.

If you are not sure that IONOS holds your domain's DNS, read [Connect a domain from another registrar](../connect-a-domain-from-another-registrar.md) first. It explains the records in more detail.

IONOS's domain DNS settings have no ALIAS record, and IONOS advises against a CNAME on the bare domain. For `example.com` you add an A record. The `www` version uses a CNAME.

## Before you start

- Your list of records for the site. It shows the **Type**, **Name** and **Value** of each record. Support sends you the same list.
- Your IONOS sign-in. Use the account that owns the domain.
- Your domain uses the IONOS name servers. A CNAME works only with them. If your domain uses other name servers, add the records at that company instead.

## Open the DNS page

1. Sign in to IONOS and open **Domains & SSL**.
2. Next to your domain, select the gear icon under **Actions**.
3. Select **DNS**.

## Add the TXT record and the A record

1. Select **Add record**.
2. Choose the type, **TXT** or **A**.
3. Enter the **Host name** and the value.
4. Leave **TTL** on its default.
5. Select **Save**.

| Type | Host name | Value box | Value | Needed for |
|------|-----------|-----------|-------|------------|
| TXT | `_webnesting` | **Value** | `webnesting-verify=` and your code, exactly as your list shows it | Every domain |
| A | `@` | **Points to** | The number your list shows | A bare domain |

Check first whether the domain already has an A record for `@`. If it does, edit it with the pencil icon instead of adding a second one. IONOS advises one A record for each host. IONOS also lets you leave the **Host name** empty for the bare domain, and `@` does the same.

## Add the CNAME records

IONOS adds a CNAME from the subdomain's own DNS page.

1. On the **Domains & SSL** page, select the gear icon under **Actions** next to your domain.
2. Select **Manage Subdomains**.
3. Next to the subdomain, select the gear icon under **Actions**, then **DNS**. For the `www` version, use the subdomain `www`. If it does not exist yet, create it first.
4. Select **ADD RECORD**, then **CNAME**.
5. Enter the **Hostname** and the value in **Point to**.
6. Select **Save**.

| Type | Hostname | Point to | Needed for |
|------|----------|----------|------------|
| CNAME | `www` | `custom-domains.webnesting.site` | A bare domain |
| CNAME | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain |

For a bare domain, add the TXT record, the A record and the `www` CNAME. For a subdomain, add the TXT record and the subdomain's CNAME.

Enter the value without `http://` or `https://`. IONOS warns that once a subdomain has a CNAME, it no longer accepts other settings. Email and IONOS products on that subdomain stop working. Use a subdomain you do not need for email.

Moving a site that is already live? Add the optional `_acme-challenge` CNAME from your list first. The [general guide](../connect-a-domain-from-another-registrar.md#moving-a-site-that-is-already-live) explains why. For a CAA record, choose **CAA** as the type and follow [the general guide](../connect-a-domain-from-another-registrar.md#when-a-caa-record-blocks-you).

> **Important:** Do not change your name servers. Do not delete MX records. They send your email.

## Check it worked

1. Wait. IONOS says changes can take up to an hour to reach everyone. Some take up to 48 hours.
2. In WebNesting, select **Check now** on the **Domains** screen.
3. Open your domain in a private window. You see your site with a padlock.

If it still fails after 48 hours, read the [troubleshooting steps](../connect-a-domain-from-another-registrar.md#if-something-goes-wrong) or email Support at support@webnesting.com.

<!-- Sources, read 2026-12-08:
- https://www.ionos.com/help/domains/configuring-txt-and-srv-records/managing-txt-records/ (gear under Actions, DNS, Add Record, TXT, Host name, Value, TTL, Save)
- https://www.ionos.com/help/index.php?id=408 (Domains & SSL, Actions, DNS, Add record, A, Host name @ or empty, Points to, one A record per host)
- https://www.ionos.com/help/domains/configuring-cname-records-for-subdomains/configuring-a-cname-record-for-a-subdomain/ (Manage Subdomains, DNS, ADD RECORD, CNAME, Hostname, Point to; IONOS name servers needed; CNAME on the root domain advised against)
- https://www.ionos.com/help/domains/dns-settings/ (record types in the domain DNS settings: A/AAAA, CNAME, MX, TXT, SRV, CAA, NS; no ALIAS listed)
- https://www.ionos.com/help/domains/general-information-about-dns-settings/default-dns-settings-for-11-ionos-domains (name servers nsNNNN.ui-dns.com, .de, .biz, .org)
IONOS's ALIAS record exists only in its separate Cloud DNS product (https://docs.ionos.com/cli-ionosctl/subcommands/dns/record/create), not in the Domains & SSL DNS settings, so supports_root_alias stays false.
-->
