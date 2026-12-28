# Emails to your contacts with automations

**Last verified:** 2026-12-27 11:58pm

An automation can welcome a new contact, follow up after a few days and keep your lists and tags up to date. This page is about the emails and the contacts. How to build, pause and check an automation is in [Automations](automations.md).

Open **Automations** (the lightning icon) in the left rail.

**How automation emails count.** Each email an automation sends counts as a marketing email, with the same monthly allowance as campaign emails. When the allowance is used up, automation emails wait until you add credits or the month starts over. The **Usage** page counts them in **Marketing Emails Sent**. An email that fails to send is not counted. See [Usage and billing](../account/usage-and-billing.md#what-happens-at-a-limit).

---

## Make a welcome series

1. Click **+ New Automation**.
2. Add the trigger **Added to List**, and pick your list.
3. Add **Send Email**, and pick the email template of your welcome email.
4. Add **Wait**, and set it to 3 days.
5. Add a second **Send Email** with your best content.
6. Join the components in this order, then click **Save**.
7. Turn it on.

Each person who joins the list from now on gets both emails. People who joined before get nothing.

---

## Triggers for contacts

- **Contact Created**: a new contact is added, by hand, by an import or by a form. Contacts that come from a Helpdesk ticket do not start it.
- **Added to List**: a contact joins the list that you pick.
- **Tag Added**: a contact gets the tag that you pick.
- **Date**: a date on the contact, such as a renewal date. Choose on the date, or a number of days before or after it. The year counts, so a date of birth does not start it on each birthday.
- **Added by Hand**: you choose who enters. See [Start an automation by hand](#start-an-automation-by-hand).
- **Order Paid**: a customer pays for a store order. Use it for a thank-you email, then ask for a review a week later.

Other products have triggers too: a form answer, a rated ticket, a booking, a finished course. See [What you can add](automations.md#what-you-can-add).

**Ready-made for your store.** With the Store on in one of your sites, **All Automations** has the button **Add Store Automations**. You see it when your role may make automations that use the Store. It adds a thank-you email after a purchase, as a draft. Read it, change the wording, and turn it on when you are ready. In a store email, put `{{ trigger.store_url }}` in a paragraph to insert a link to your store.

---

## Send Email

- Pick an email template. The automation cannot be turned on while the template has no design.
- Type a subject, or leave it empty to use the title of the template. **Insert Field** adds a person's name or another detail, such as the order number.
- The email goes to the contact who is in the automation.
- Choose your default company, with its name and mailing address, in **Marketing > Settings > Email Footer** first. Anti-spam law requires them in every marketing email. Until both are there, the emails are on hold, and the automation stands under **Needs Attention**. They go out by themselves a few minutes after you save what is missing.
- If the email has a private file that nobody shared, the automation can't start yet. See [Private files in an email](../content-modules/email-marketing.md#private-files-in-an-email).

### Who gets the email

**Send Email** is a marketing email, so only a contact whose **Email Marketing** is **Subscribed** gets it. A person who unsubscribed gets no email and goes on to the next step. All other steps run for everyone: tickets, tasks, tags, lists, webhooks and emails to your team.

A contact who still has to confirm the subscription waits at the email, up to 14 days.

---

## Change the contact

- **Add Tag** and **Remove Tag**
- **Add to List** and **Remove from List**
- **Update Contact**: changes a value on the contact, such as a custom field "Onboarding Status".

### Example: ask for missing details

1. **Send Email**: a welcome email.
2. **Wait**: 2 days.
3. **Get a Field**: the company of the contact. Join it to **Is Empty**, and **Is Empty** to **If**.
4. At **True**: **Send Email** that asks for the company name.
5. At **False**: **Add Tag** "Complete profile".

---

## Start an automation by hand

An automation with the trigger **Added by Hand** runs only for the contacts you pick. Turn it on first.

1. Go to **Contacts**.
2. Tick the contacts you want, then choose **Start Automation**. On one contact's page, choose **Start an Automation** instead.
3. Pick the automation and choose **Start for These Contacts**.

A message tells you how many contacts started. A contact who is already in that automation is skipped.

You can also start one person from the automation itself. Open it, open the panel **People**, and use **Start for a Person**.

---

## Send contacts to another service

The **Webhook** step sends the contact's details to another service, such as your CRM or your own app, when the contact reaches this step.

To set it up:

1. Add a **Webhook** step in the builder and select it.
2. Under **What to Send**, keep **The Person and What Happened**.
3. In **Address**, type the address the other service gave you. It starts with `https://`.
4. Under **Method**, keep **POST** unless the other service asks for **PUT** or **PATCH**.
5. Click **Save**.
6. Click **Send Test**. WebNesting sends a sample contact to the address, and the panel shows what the address answered.

### What each request holds

Each request has the contact's email, name, phone and custom fields. It also names the automation and the step, and it gives the details of the trigger that started the run, for example which form or list. A test request says it is a test and uses a sample contact.

### Check that a request came from your workspace

Each request has an `X-WN-Signature` header. Your service can use it to confirm that the request came from your workspace:

1. In the Webhook step's settings, under **Signing Key**, click **Show Key**, then **Copy**.
2. Give the key to the person or service that receives the requests.
3. The receiver makes an HMAC-SHA256 of the raw request body with the key. The header holds `sha256=` followed by that value.

Only people whose role lets them change automations can see and replace the key. A role that only lets a person look at automations does not show it. All webhook steps in your workspace use the same key. To make a new one, click **New Key**, then **Replace the Key**. The old key stops working at once, so update your receiver right away.

### When the address does not answer

If the address is busy or gives no answer within 10 seconds, WebNesting tries again after 1, 2, 5 and 10 minutes. After 5 failed tries, the contact goes on at the output **If It Fails**. This happens at once when the address answers with an error that another try cannot fix, such as "not found".

### See what was sent

Open the automation and click the **Webhook** step. Its settings list what it sent in the last 30 days, with the address, the result and any error. **Send Again** sends one again.

> **Good to know:** WebNesting sends webhooks only to addresses on the public internet. It refuses an address on a private network or on your own computer, such as `localhost`. An automation with such an address does not turn on, and **Checks** tells you why.

---

## While Marketing is turned off

Turning Marketing off from **Settings → Products** pauses everything it does in the background:

- **Every automation pauses exactly where each contact was.** Nobody is skipped ahead or dropped; when you turn Marketing back on, each contact simply continues from the step they were on.
- **A campaign that was mid-send stops sending.** It's marked **Missed**, and the emails it already sent still count.
- **Scheduled campaigns don't send while Marketing is off.** When you turn Marketing back on, any campaign whose send time already passed is marked **Missed while Marketing was off** instead of going out all at once at a surprise time; open it to **send it now** or **reschedule** it for later.

Your contacts, lists, tags, and templates are all kept, see [Workspace products](workspace-products.md#disabling-a-product) for the full 30-day turn-off flow, including **Delete now** and **Download a copy**.

---

## Tips

- **Start simple.** A welcome email with one follow-up is a good first automation.
- **Name automations clearly**, such as "Welcome Series: Newsletter", so you find them easily later.
- **Leave time between emails.** A day or two is a good start.
- **Try it on yourself first.** Make a copy with the trigger **Added by Hand**, turn it on, and start it for a test contact.
- **One automation for one purpose.** Several small ones are easier to follow than one big one.

---

## Where to go next

- **[Automations](automations.md)**: the builder, the list and the dashboard.
- **[Email marketing](../content-modules/email-marketing.md)**: contacts, lists, tags and campaigns.
- **[Workspace products](workspace-products.md)**: turn products on and off.
