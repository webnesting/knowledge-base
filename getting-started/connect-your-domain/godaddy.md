# Connect a GoDaddy domain

**Last verified:** 2026-12-08 2:35pm

This guide shows how to point a domain you bought at GoDaddy to your WebNesting site. The domain stays at GoDaddy. You add records on its DNS page.

If you are not sure that GoDaddy holds your domain's DNS, read [Connect a domain from another registrar](../connect-a-domain-from-another-registrar.md) first. It explains the records in more detail.

GoDaddy does not offer an ALIAS record, and it does not allow a CNAME on the bare domain. For `example.com` you add an A record. The `www` version uses a CNAME.

## Before you start

- Your list of records for the site. It shows the **Type**, **Name** and **Value** of each record. Support sends you the same list.
- Your GoDaddy sign-in. Use the account that owns the domain.
- Your domain's name servers still end in `domaincontrol.com`. If you moved them to another company, add the records there instead.

## Open the DNS page

1. Sign in to GoDaddy and open your **Domain Portfolio**.
2. Select your domain. Its **Domain Settings** page opens.
3. Select the **DNS** tab.

## Add the records

For each record in the table, do this.

1. Select **Add New Record**.
2. Choose the **Type**.
3. Enter the **Name** and the **Value**.
4. Leave **TTL** on its default of 1 hour.
5. Select **Save**. To add several records at once, select **Add More Records**, then **Save All Records**.

| Type | Name | Value | Needed for |
|------|------|-------|------------|
| TXT | `_webnesting` | `webnesting-verify=` and your code, exactly as your list shows it | Every domain |
| CNAME | `www` | `custom-domains.webnesting.site` | A bare domain |
| A | `@` | The number your list shows | A bare domain |
| CNAME | The subdomain part, for example `shop` | `custom-domains.webnesting.site` | A subdomain |

For a bare domain, add the first three rows. For a subdomain, add the first row and the last row.

If GoDaddy already lists a record with the same **Type** and **Name**, edit that record instead of adding a second one. GoDaddy often creates an A record named `@` and a CNAME named `www` that point to a parked page. The **Name** of a CNAME can never be `@`.

Moving a site that is already live? Add the optional `_acme-challenge` CNAME from your list first. The [general guide](../connect-a-domain-from-another-registrar.md#moving-a-site-that-is-already-live) explains why. For a CAA record, choose **CAA** as the **Type** and follow [the general guide](../connect-a-domain-from-another-registrar.md#when-a-caa-record-blocks-you).

> **Important:** Do not change your name servers. Do not delete MX records. They send your email.

## Check it worked

1. Wait. Most changes finish in 5 to 30 minutes. Some take up to 48 hours.
2. In WebNesting, select **Check now** on the **Domains** screen.
3. Open your domain in a private window. You see your site with a padlock.

If it still fails after 48 hours, read the [troubleshooting steps](../connect-a-domain-from-another-registrar.md#if-something-goes-wrong) or email Support at support@webnesting.com.

<!-- Sources, read 2026-12-08:
- https://www.godaddy.com/help/add-a-cname-record-19236 (Domain Portfolio, Domain Settings, DNS tab, Add New Record, Name can't be @, TTL default 1 hour)
- https://www.godaddy.com/help/add-an-a-record-19238 (A record, Name @, Value, Save / Save All Records)
- https://www.godaddy.com/help/add-a-txt-record-19232 (TXT record, Name, Value, TTL)
- https://docs.aws.amazon.com/amplify/latest/userguide/to-add-a-custom-domain-managed-by-godaddy.html and https://ngrok.com/docs/using-ngrok-with/godaddy (no apex CNAME or ALIAS; GoDaddy's own pages do not mention ALIAS)
-->
