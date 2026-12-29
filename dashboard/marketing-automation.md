# Emails to your contacts with automations

**Last verified:** 2026-12-28 8:00pm

An automation can welcome a new contact, follow up after a few days and keep your lists and tags up to date. This page is about the emails and the contacts. How to build, pause and check an automation is in [Automations](automations.md).

Open **Automations** (the lightning icon) in the left rail.

**How automation emails count.** Each email that **Send Email** sends counts as a marketing email, with the same monthly allowance as campaign emails. When the allowance is used up, automation emails wait until you add credits or the month starts over. The **Usage** page counts them in **Marketing Emails Sent**. An email that fails to send is not counted. See [Usage and billing](../account/usage-and-billing.md#what-happens-at-a-limit).

---

## Make a welcome series

This one welcomes each person who joins your newsletter list.

1. Click **+ New Automation**, and pick **Empty**.
2. Add the trigger **Record**. Set **Record** to **Contact**, and **When It** to **Is Changed**.
3. Set **Watch** to **Some Fields**, and pick the lists of the contact. At **Added**, pick your list.
4. Drag a wire from the contact to an empty place, and pick **Send Email**. Choose the template of your welcome email.
5. Add **Wait**, and set it to 3 days.
6. Add a second **Send Email** with your best content. Join the contact to its **To**.
7. Join the steps in this order.
8. Click **Save**, then **Test**. Pick yourself as the contact. Nothing is sent.
9. Click **Turn On**.

Each person who joins the list from now on gets both emails. People who joined before get nothing.

> **Tip:** For a new customer, start with the ready-made **Welcome a New Customer**. Its blocks are joined already.

---

## What can start it for a contact

Use the trigger **Record** with **Contact**, and choose what has to happen:

| You want it to start when | Set |
|---|---|
| A new contact is added | **Is Created** |
| Somebody joins a list or gets a tag | **Is Changed**, watch the lists or the tags, and pick which one under **Added** |
| A lead becomes a customer | **Is Changed**, watch the lifecycle stage |
| A date comes up, such as a renewal | **Has a Date Coming Up**. **Every Year** repeats it for a birthday |

A new contact can come from a form, a ticket, an order or a teammate. To leave some of these out, use **How It Happened** with **Only If**. Contacts from an import start the trigger **Import** instead. See [What starts an automation](what-starts-an-automation.md).

Other records can start an email too: a paid order, a rated ticket, a booking or a finished course. Each one has a contact, and you join that contact to **To**.

**Ready-made for your store.** With the Store on in one of your sites, **All Automations** has the button **Add Store Automations**. You see it when your role may make automations that use the Store. It adds a thank-you email after a purchase, as a draft. Read it, change the wording, and turn it on when you are ready.

---

## Send Email

- **To** is the contact who gets the email. Join a contact to it.
- In **Email**, choose **From a Template** to pick an email template, or **Write It Here** to type the email in the automation.
- Type a **Subject**. With a template, you can leave it empty to use the subject of the template.
- To put a detail in the text, such as an order number, click **Add an Input** and join the value to it.
- Choose your default company, with its name and mailing address, in **Marketing > Settings > Email Footer** first. Anti-spam law requires them in every marketing email. Until both are there, the emails are on hold, and the automation stands under **Needs Attention**. They go out by themselves a few minutes after you save what is missing.
- If the email has a private file that nobody shared, the email waits. See [Private files in an email](../content-modules/email-marketing.md#private-files-in-an-email).

### Who gets the email

**Send Email** is a marketing email, so only a contact whose **Email Marketing** is **Subscribed** gets it. For a person who unsubscribed, the run goes on to the next step without the email. All other steps run for everyone: tickets, tasks, tags, lists and messages to your team.

When a contact still has to confirm the subscription, the run waits at the email, up to 14 days.

---

## Change the contact

- **Add Tag** and **Remove Tag**
- **Add to List** and **Remove from List**
- **Set Fields** changes any other value, such as a custom field "Onboarding Status".

Join **Save** after them. Nothing changes before that. See [Change a record](automation-records.md#change-a-record).

### Example: ask for missing details

1. **Send Email**: a welcome email.
2. **Wait**: 2 days.
3. **Get**: the same contact again, so you have what changed meanwhile.
4. **Company Is Empty**, joined to an **If**.
5. At **True**: **Send Email** that asks for the company name.
6. At **False**: **Add Tag** "Complete profile", then **Save**.

---

## Start an automation by hand

An automation with the trigger **By Hand** runs only for the contacts you pick. In the trigger, set **Ask For** to **Contact**, and turn the automation on.

1. Go to **Contacts**.
2. Tick the contacts you want, then choose **Start Automation**. On one contact's page, open the **⋮** menu and choose **Start an Automation** instead.
3. Pick the automation and choose **Start for These Contacts**.

A message tells you how many contacts started.

---

## While Marketing is turned off

Turning Marketing off from **Settings → Products** pauses everything it does in the background:

- **Runs that come to a Marketing step wait there.** Nobody is skipped or dropped. When you turn Marketing back on, they go on from the same step.
- **A campaign that was mid-send stops sending.** It's marked **Missed**, and the emails it already sent still count.
- **Scheduled campaigns don't send while Marketing is off.** When you turn Marketing back on, any campaign whose send time already passed is marked **Missed while Marketing was off** instead of going out all at once at a surprise time; open it to **send it now** or **reschedule** it for later.

Your contacts, lists, tags, and templates are all kept, see [Workspace products](workspace-products.md#disabling-a-product) for the full 30-day turn-off flow, including **Delete now** and **Download a copy**.

---

## Tips

- **Start simple.** A welcome email with one follow-up is a good first automation.
- **Name automations clearly**, such as "Welcome Series: Newsletter", so you find them easily later.
- **Leave time between emails.** A day or two is a good start.
- **Try it on yourself first.** Test it, then add a **By Hand** trigger and start it for your own contact.
- **One automation for one purpose.** Several small ones are easier to follow than one big one.

---

## Where to go next

- **[Automations](automations.md)**: make one, find one, and see how they do.
- **[Connect automations to other apps](connect-automations-to-other-apps.md)**: send contacts to your CRM or your own app.
- **[Email marketing](../content-modules/email-marketing.md)**: contacts, lists, tags and campaigns.
- **[Workspace products](workspace-products.md)**: turn products on and off.
