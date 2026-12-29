# Connecting your email

**Last verified:** 2026-12-28 8:59pm

This guide shows how to bring your customers' email into the Helpdesk, and how to send replies and campaigns from your own address. It starts with the choice of a way, then gives the steps for each one.

You find it all in **Settings > Email**. That page lists every address your workspace uses for email. **Used for** says whether an address belongs to Helpdesk or to Marketing.

- **An inbox** is an address your customers write to. Each email becomes a ticket, and your team answers it in the Helpdesk. The answer goes out by email, and your customer reads it in their own mail app.
- **A sender** is an address your campaigns and automations go out from. No mail arrives there.

Do you want to set up email on your own domain step by step? See [Set up email on your own domain](../getting-started/email-for-your-domain.md).

---

## Which way do I pick?

You can use a different way for each inbox. You cannot change later how mail arrives in an inbox. For another way, add another inbox. Your tickets stay.

| Your situation | Pick | DNS records |
|---|---|---|
| **I want to try the Helpdesk now** | [Forwarding](#forwarding), and give your customers the WebNesting address | None |
| **I already have a support address, in Gmail or anywhere else** | [Forwarding](#forwarding). Your `support@example.com` stays the address customers write to | None |
| **I want WebNesting to read my Google Workspace inbox itself** | [Gmail](#gmail), when it is offered | None |
| **I use Microsoft 365 or Outlook.com for support** | [Outlook](#outlook) | None |
| **I want a new support address on my own domain, with no mailbox to create** | [Subdomain](#subdomain), for example `help.example.com` | 1 record that brings your mail, and up to 8 to send from the subdomain |
| **I use another mail provider, or my own mail server** | [Other Server](#other-server) | None |
| **I want my replies or campaigns to come from my own domain** | [Your own domain](#send-from-your-own-domain), together with Forwarding or Other Server, or as a Marketing sender | Up to 8 records |

**Your address is always one of two things:** your WebNesting address, or an address on a domain you own and verify here. An address on any other domain is refused. This keeps anyone from sending mail that looks like it came from another company, WebNesting included.

> **Already using your own domain for your website?** That is a separate job. Your website domain decides where visitors browse. Your email setup decides where mail arrives and what it goes out from. See [Connecting a custom domain](../getting-started/custom-domains.md).

---

## Add an inbox

1. Open **Settings > Email**.
2. Click **+ Add Inbox**. The first time, the button reads **+ Add My First Inbox**. To keep the WebNesting address you already have, click **Set Up This Address** there instead.
3. Type the **Email address** your customers write to.
4. Type the **Name people see**. Customers see this name beside your address, for example "Acme Support". You can leave it empty.
5. Pick the **Team for new tickets**, or leave it empty for no team. The form asks this only when your workspace has teams.
6. Under **How mail gets here**, pick **Forwarding**, **Gmail**, **Outlook**, **Subdomain** or **Other Server**. The next parts of this guide explain each one.
7. With **Forwarding** and **Other Server**, the form also asks **What replies go out from**. See [What replies go out from](#what-replies-go-out-from).
8. Click **Save Inbox**.

The panel beside the form shows what your customers see. Under **After you save** it lists the steps that are left, such as turning on forwarding or adding a DNS record. The last step is always to send a test email.

A line in red under **Email address** means that the address cannot work with your choice. An example is "You don't own gmail.com. Use an address on your own domain."

---

## Forwarding

We recommend this one, and it is picked for you. Your workspace has a WebNesting address, such as `support@yourworkspace.webnesting.email`. Mail sent to it becomes a ticket at once. There is no DNS record and no account to connect.

**Already have a support address?** Keep it, and forward its mail:

1. Fill in **Email address** first. Then copy the address under **Forward your mail to** with **Copy**. After you save, **Edit Inbox** shows it again.
2. In the settings of your mail provider, forward the mail of `support@example.com` to that address.
3. Some providers, Gmail included, first send a code to the new address. That mail arrives in the Helpdesk as a ticket. Open the ticket to read the code.

**Is the WebNesting address in use by another inbox?** The form says so under **Email address** while you type. Write another word before the @, for example `sales@example.com`.

Customers go on writing to the address they know. You can also give the WebNesting address straight to your customers.

---

## Gmail

> **Gmail may not be offered yet.** It waits for Google's approval. If you do not see **Gmail** in the form, use **Forwarding**, **Subdomain**, or **Other Server** with a Google app password. A Gmail inbox you already connected keeps working.

New mail comes in by itself, and replies go out from the same account. You need a Google Workspace account with an address on your own domain. A free `@gmail.com` account cannot be connected.

1. Pick **Gmail** under **How mail gets here**, then click **Save Inbox**.
2. Google opens. Pick the account and let WebNesting read and send email for it.
3. WebNesting asks whether to bring in your older mail. See [Bring in older mail](#bring-in-older-mail).

Every email that reaches the inbox of that account becomes a ticket. Drafts, and mail that your Gmail filters archive or send to spam, do not become tickets.

**Is the account already connected to WebNesting?** The form then asks **Which account?** Pick it to skip the sign-in, or pick **Connect a new account**. Each account can work for one inbox.

**Connect again after you change your password.** The status of the inbox then says **Needs attention**. Click **Reconnect Gmail** on its row.

---

## Outlook

This works the same as Gmail, with Microsoft 365 and Outlook.com accounts.

1. Pick **Outlook** under **How mail gets here**, then click **Save Inbox**.
2. Microsoft opens. Pick the account and let WebNesting read and send email for it.

New mail in the account becomes tickets, and replies go out from the same account. After a password change, click **Reconnect Outlook** on the row of the inbox.

---

## Subdomain

Mail to a part of your domain comes straight to the Helpdesk. Your other email does not change. For example, you keep `you@example.com` where it is, and customers write to `support@help.example.com`.

1. Pick **Subdomain** under **How mail gets here**.
2. The **Subdomain** field is filled with `help.` and your domain. Change it if you like. Many people use `help`, `support` or `contact`. Use a part of your domain that has no email yet.
3. Tick **I can add DNS records for this domain**, then click **Save Inbox**.
4. The page shows your DNS records. Add every one at your domain provider, as in [Send from your own domain](#send-from-your-own-domain). The one that brings your mail is under **Where incoming mail goes**:
   ```
   help.example.com   MX 10 inbound-smtp.us-east-1.amazonaws.com
   ```
5. Click **Check Now**. Mail starts to arrive when we find that record, most often within 15 minutes. If we cannot switch it on, the page says why, and you can click **Check Now** again.

Every address at the subdomain then works, such as `support@`, `billing@` and `careers@`.

**Do not use your whole domain here.** If you type `example.com` without a part before it, the page warns you before it saves. All mail of that domain would come to WebNesting, and your other mailboxes there would get no more mail.

**One subdomain works in one workspace.** A second workspace that tries to use it reads "This domain already receives mail in another workspace. If the domain is yours, contact support." If another domain in your own workspace already receives that mail, the page says so. Turn incoming mail off there first.

---

## Other Server

Use this for Fastmail, iCloud, Yahoo, Zoho or your own mail server. It works with every account that has IMAP. We only read mail from your server. Your replies go out from your WebNesting address or your own domain.

1. Make an **app password** in the security settings of your mail account. Most providers refuse your normal password here.
2. Pick **Other Server** under **How mail gets here**, choose what replies go out from, then click **Save Inbox**.
3. Pick your **Mail provider**, and we fill in the server and the port. For a server of your own, type the **Server** and the **Port**.
4. Type your **Username** and your **App password**.
5. Click **Save and Connect**. The page says whether the connection works. **Finish Later** keeps the inbox, and you can add the details another time.

We look for new mail every minute. After an interruption we go on from the last email we saved, so mail that arrived in between still becomes tickets.

**When we cannot reach your server** or sign in to it for an hour, **Settings > Email** shows a message with the name of the inbox and the time the trouble began. Your new mail waits on your server until we can read it again. Click **Check Settings** to correct the server, the username or the password. The server needs a public address: we do not connect to an address on a private network.

**Very large emails.** We read an email up to 64 MB. A larger one does not become a ticket. We try it again for 7 days, then stop, and the email stays in your mailbox. An import counts it as **not read**. Most mail services refuse mail that large.

---

## What replies go out from

The form asks this for **Forwarding** and **Other Server**. With **Gmail** and **Outlook**, replies go out from the same account. With **Subdomain**, customers see the address you typed.

| Choice | What customers see | What you need |
|---|---|---|
| **WebNesting Address** | Your WebNesting address, such as `support@yourworkspace.webnesting.email` | Nothing |
| **Your Ready Address**, in place of WebNesting Address when a domain of yours is ready | The address on that domain | Nothing |
| **Your Own Domain** | Your own address | [DNS records](#send-from-your-own-domain) |
| **Your Gmail Address**, only with Forwarding | Your Google Workspace address | A Google Workspace account |

**While your own domain is not ready,** replies go out from another address: one on another domain of yours that is ready, or else your WebNesting address. This is so until we find your DNS records and finish our check. The page of the inbox shows the address customers see now, and the one they see later.

**When your workspace already has a domain of its own that is ready,** a new inbox can answer from the address on that domain at once. The form then shows **Your Ready Address** and names it. With more than one, it is the address you added last.

Replies from the WebNesting address have a limit of 1,000 a month and 200 a day. See [Email sending limits on the shared address](email-sending-limits.md).

### Reply from your Gmail address

> **This may not be offered yet.** It waits for Google's approval. If you do not see **Your Gmail Address**, use your own domain. An account you already connected keeps working.

Your mail arrives by forwarding, and your replies go out from your Google Workspace address. WebNesting can send, but cannot read your mail. A free `@gmail.com` account does not work.

1. Leave **Forwarding** picked, and pick **Your Gmail Address** under **What replies go out from**.
2. Click **Save Inbox**.
3. Google opens. Pick the account and let WebNesting send email for you. Leave that permission ticked.

For an inbox you already have, open it in **Settings > Email** and click **Connect Gmail for Sending**.

Keep the forwarding on. Customers answer to your own address, and forwarding brings their answers back into the ticket.

To stop, open the inbox and click **Disconnect**. New mail still arrives. Replies then go out from your own domain or your WebNesting address again. The same happens when Google ends the connection. The inbox tells you, and **Reconnect Gmail** puts it right.

---

## Send from your own domain

Your emails then carry your own address, and mail providers can check that they really come from you. This is the best choice for trust, and campaigns need it to go out from your own domain. You need access to the DNS records of your domain.

1. For replies, pick **Your Own Domain** under **What replies go out from**. For campaigns, [add a sender](#add-a-sender-for-campaigns).
2. Tick **I can add DNS records for this domain**, then save.
3. The page shows your **DNS Records**. Add each one at your domain provider. Use the **Copy** button in each box, and never type them from memory:
   - **Proof the domain is yours**: 1 TXT record. It shows us that you control the domain, also when it already sends mail from somewhere else.
   - **Email signature** (DKIM): 3 CNAME records.
   - **Address for undelivered mail** (MAIL FROM): 1 MX and 1 TXT record on `bounces.example.com`.
   - **Permission to send** (SPF): 1 TXT record. If your domain already has an SPF record, do not add a second one: add `include:amazonses.com` to the one you have.
   - **What to do with fake email** (DMARC): 1 TXT record on `_dmarc.example.com`.
4. Click **Check Now**. Most records are found within 15 minutes. Each one says **Found**, **Not found yet** or **Wrong value**.
5. When all records are found, your mail goes out from your own domain.

**Show Advanced** in the form opens **Address for undelivered mail**. Mail servers report emails that could not be delivered to this address on your domain. It starts with `bounces`, and most people leave it so.

**Is your DNS at Cloudflare?** Turn the orange cloud off (DNS only) for each of these records. With the cloud on, we cannot find them.

[Website records and email records](../getting-started/dns-records-website-and-email.md) explains each record, and which ones to keep.

### When the records are not finished

- The page counts the days until we remove an unfinished domain. You get a reminder email after 12 days, and we remove the domain after 14 days. This keeps typing mistakes and forgotten setups from staying for ever.
- To keep the domain, add the records and click **Check Now**. You can add them on any day before the domain is removed.
- When all records are found, the domain stays and the page stops counting. Our check can still run for a day or more. We check again by ourselves each night, so you do not need to do more.
- If you do not need the domain, click **Remove Domain** on the same page.
- We never remove a domain that was verified once. If its records break later, the domain and its addresses stay until you fix the records or remove the domain yourself.

### Show your logo beside your emails

With your own domain, some mail apps can show **your logo next to your emails**. This is called BIMI.

1. Open **Settings > Email** and click the inbox or sender that uses your domain. Its **DNS Records** have a part with the name **Your logo in the inbox**.
2. Click **Upload Logo (SVG)** and pick a square SVG logo (SVG Tiny PS format, 32 KB at most, no scripts).
3. Change your DMARC record at your domain provider so that it says `p=quarantine` or `p=reject`. Mail apps show the logo only then.
4. Add the last record that the page shows, then click **Check Now**.
5. Send a test email. Yahoo and La Poste should now show your logo.

Gmail and Apple Mail also ask for a **Verified Mark Certificate (VMC)** from Entrust or DigiCert. Add it with **Upload Certificate (.pem)**, in the same place.

| What you have | Cost | Where the logo shows |
|---|---|---|
| Logo only | Free | Yahoo, La Poste |
| Logo and certificate | About $1,500 to $3,000 a year for each domain | Yahoo, La Poste, **Gmail, Apple Mail** |

---

## Add a sender for campaigns

Campaigns go out from the shared WebNesting address until you add a sender on your own domain.

1. Open **Settings > Email** and click **+ Add Sender**. You see the button when your workspace has Marketing. In the **+ Add Inbox** form, the button **Marketing** opens the same form.
2. Type an **Email address** on a domain that you own, and the **Name people see**.
3. The form shows the address your emails go out from, such as `news@mail.example.com`. The part `mail.` keeps your campaigns apart from your everyday email.
4. Tick **I can add DNS records for this domain**, then click **Save Sender**.
5. Add the records, as in [Send from your own domain](#send-from-your-own-domain).

---

## What the status means

Each row in **Settings > Email** has one status. Click it to read what works, what does not, and what to do.

| Status | What it means | What to do |
|---|---|---|
| **Working** | Mail comes in and goes out. | Nothing. |
| **Checking** | We are reading the inbox for the first time. | Wait a few minutes. |
| **Not connected** | No mail account or mail server is set yet. | Click **Connect Gmail** or **Connect Outlook**, or open the inbox and fill in your mail server. |
| **Needs attention** | Something stops mail from coming in or going out. | Click the status and follow **To fix**. |
| **Paused** | Email from your whole workspace is paused, or this inbox sends from the shared WebNesting address and that is stopped. Mail still comes in. | Click the status. It tells you what to do. |

**A new inbox with Forwarding on your own domain** shows **Needs attention** until its first email comes in. Its status then names the address to forward your mail to. If you use a **Subdomain**, it asks for the DNS record in place of that.

**Send Test** sends a test email to the inbox, so you can check that it works. You can send 20 test emails an hour. An address that only sends asks where the test must go.

---

## Bring in older mail

A Gmail or IMAP inbox can bring in the email you already have. The emails become tickets in the background, and you can go on with your work.

- Just after you connect the account, click **Import the Last 30 Days** or **Choose Dates**. **Skip for Now** leaves it for later.
- Later, open the **⋮** menu on the row of the inbox and choose **Import Older Mail**.

An Outlook inbox cannot bring in older mail. New mail comes in from the moment you connect it.

An import is quiet. Nobody gets an email about the old messages, and they start no SLA timers or automations. Conversations older than the time you choose come in closed.

The window shows how many emails it could not read, as **not read**. Click **Import Again** to go through the same dates once more. Emails that are already here are not added twice.

---

## Change an inbox

Click the name of the inbox in **Settings > Email**, or open its **⋮** menu and choose **Edit Settings**. Here you change:

- The **Name people see**, the **Team for new tickets** and the **Signature** that goes under every answer.
- **Confirm we got their email**, the automatic reply to an email that opens a new ticket, and its **Message**. When it is on, **Open Automation** shows the automation that sends it. See [Automatic emails](helpdesk.md#automatic-emails).
- **Send a test email after a change**, so you notice a mistake at once.
- The connection of a Gmail or Outlook account, or the details of your mail server.

**Still to do**, beside the form, lists the steps that are left. Click **Save Changes** when you are done.

### Change the address

With your own verified domain, you can change the part of the address before the @, for example from `support@example.com` to `help@example.com`:

1. Open the inbox.
2. Under **Email address**, type the new first part. The domain stays the same.
3. Click **Save Changes**, then **Send Test**.

Customers answer to this address. Before you change it, make sure that mail to the new address reaches this inbox. For example, set up the same forwarding for it. The address of a Gmail, Outlook or IMAP inbox comes from that account and cannot be changed here. The address of a Marketing sender follows its domain.

### More than one inbox

Add an inbox for each address, such as `support@`, `billing@` and `careers@`. Each one has its own name, team, signature and automatic reply, and its own way that mail arrives.

Your plan sets how many inboxes you can add: 1 on Helpdesk Starter, 5 on Growth and no limit on Pro. The main inbox, which you get ready-made with a WebNesting address, is extra and does not count. If you have more inboxes than your plan holds, for example after a move to a smaller plan, they all stay. See [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes).

A ticket is always answered from the inbox it arrived in. A customer who wrote to `billing@` gets the automatic reply and the signature of that inbox, and the ticket goes to its team. Inboxes on the same domain share its DNS records, so you add those once.

### Remove an inbox

1. Open the **⋮** menu on the row of the inbox and choose **Remove Inbox**.
2. Confirm with **Remove Inbox**.

The tickets of the inbox stay, and you can still answer them. Your main inbox answers them from then on. You can add an inbox with the same address again later. The main inbox cannot be removed, because it catches all mail that no other inbox takes.

---

## Related guides

- [Helpdesk](helpdesk.md)
- [Set up email on your own domain](../getting-started/email-for-your-domain.md)
- [Email sending limits on the shared address](email-sending-limits.md)
- [Email marketing](../content-modules/email-marketing.md)
