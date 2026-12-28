# Automations

**Last verified:** 2026-12-28 6:20am

An automation does work for you each time something happens. For example, it answers a new form, makes a ticket for your team, waits two days and sends a follow-up email. You build it once from components, and it runs by itself.

---

## Where to find your automations

Click **Automations** (the lightning icon) in the left rail. The menu next to it has:

- **Overview**: a dashboard with the numbers of your automations.
- **All**, **Active** and **Paused**: the list, all of it or a part.
- **Needs Attention**: automations with something for you to do. The number next to it says how many.
- **My Views**: the filters that you saved. This part shows once you save a view.

You see an automation only when you may open each product that it uses. See [Who can see and change automations](#who-can-see-and-change-automations).

---

## Make an automation

1. Click **+ New Automation**. The builder opens.
2. Add a **trigger**: what starts it, such as **Form Submitted**. An automation can have more than one trigger. Any one of them starts it.
3. Add **steps**: what it does, such as **Create Ticket** or **Send Email**.
4. Join them. Drag from the point at the end of one component to the point at the start of the next.
5. Click a component to open its settings.
6. Give the automation a name, and click **Save**. It is a draft and does nothing yet.
7. Turn it on when it is ready. If something is missing, **Checks** says what and where.

The panels on the right of the builder are **Automation** (name and rules for the whole automation), **Add**, **Settings**, **People** and **Checks**.

### What you can add

| Kind | What it is |
|---|---|
| **Triggers** | What starts the automation: a form answer, a new contact, a ticket, a finished task, a booking, a paid order and more |
| **Steps** | What it does: send an email, change a contact, make or update a ticket or a task, wait, tell a team member, send a webhook |
| **Logic** | How it decides: **If** goes on at **True** or **False**. Small components such as **Get a Field**, **Greater Than** and **Contains** give it the answer |

You see the triggers and steps of the products that are on in your workspace.

### Use what an earlier step made

A step hands on what it made. After **Create Ticket**, a later step can use the number, the subject or the person of that ticket. Click **Insert Field** in a text, and pick the field. The list is grouped by the step that each field comes from.

**Update Ticket** and **Update Task** change only the fields that you set. A field that you leave alone says **No change**.

### Start only when one thing changes

**Ticket Updated** starts at every change of a ticket. To start only at some changes, pick them in **What Changed**, for example **Priority**. To look at one inbox only, put an **If** after the trigger and compare the ticket's **Inbox**.

### Turn off one step

A step has three states:

- **On**: it does its work.
- **Pass Through**: people go on, and the step does nothing.
- **Disabled**: the path ends there.

### When a step fails

A step that fails is tried three times. After that, the person goes on at the output **If It Fails**, and only there. If nothing is joined to that output, the person stops at the step. The automation then stands under **Needs Attention**, and you get a message.

---

## Rules for the whole automation

These are in the **Automation** panel of the builder.

- **Can Start Again**: how often it may start for the same person. **The trigger decides** is the usual choice. A form or an order starts it every time. A new contact starts it one time.
- **Stop Early When**: what ends it for a person, wherever they are. For example, no more reminders after **Order Paid**.
- **Send Only at Set Hours**: the days and hours for emails, in the time zone of your workspace. An email outside them waits. All other steps run right away.

A person is never in the same automation two times at once.

---

## Find an automation in the list

**All** opens the page **All Automations**. Each row shows what starts it, the products it uses, its status, how many are in it now, how many finished or stopped, and its last run.

- Click **Filters** to search by name, trigger or step, or to filter by **Trigger**, **Step**, **Product**, **Status**, **Created** or **Needs Attention**.
- **Group by** puts the rows in groups, by the product that starts them or by status.
- Click the name of a column to sort by it.
- To keep your filters, save them as a view. The view then stands in the menu under **My Views**.

The menu at the end of a row has **Edit**, **Turn On** or **Pause**, **Duplicate** and **Delete**. When people are partway through or stopped at a step, **Turn On** first says what happens to them, and you choose what to do with those who stopped. A copy is a draft with nobody in it. **Delete** removes the automation and its list of runs. What it already did stays.

---

## See how your automations do

**Overview** is a dashboard. Pick **All Automations** at the top, or one automation. Each widget follows your choice.

| Widget | What it shows |
|---|---|
| **Automation Stats** | How many automations are active, and how many runs are in progress, completed and stopped |
| **Runs** | How many started and completed each day |
| **How Far People Get** | Each step, with the number of people who reached it |
| **Needs Attention** | What stopped or waits, and why. It names the step when all of these people stand at the same one |
| **What They Did** | Emails sent, tickets and tasks made, tags added and more |
| **Automations** | A short list with the status of each |

You can add, move and remove widgets as on any dashboard, and put these widgets on your other dashboards. See [Dashboards](dashboards-and-reports.md).

---

## When an automation needs you

Click **Needs Attention** in the menu. Each automation there says what is wrong:

- **People stopped at a step.** Open the automation, repair the step, then choose **Try Again** or **Remove** for these people.
- **People are on hold at a step.** Something is missing before an email can go out, such as your company address. They go on by themselves once it is there.
- **It is paused with people in it.** They wait until you turn it on again.
- **It would start itself again and again.** The start was stopped, so nothing runs in a circle. Change what starts it, or what it does.
- **A product that it uses is off.** Turn the product on again, or remove its triggers and steps.
- **No trigger is on.** Nobody new can start. Open the automation, set a trigger and turn it on. The people who are already in it go on. Only an active automation shows this here. For one that is paused or a draft, the builder says it. If a trigger says that it lost its old setting, choose what it needs. If it may start for everyone, clear its name.

---

## See who is in an automation

Open the automation, and then the panel **People**. It lists the people in it, with the step where each one is and when they go on.

- Click a person to see the path they took, step by step.
- **Try Again** runs the step again for a person who stopped there. If you removed that step, the person goes on at the next step, or finishes when there is none.
- **Remove** takes a person out. What the automation already did for them stays.
- To let one more person start, use an automation with the trigger **Added by Hand**. See [Start an automation by hand](marketing-automation.md#start-an-automation-by-hand).

---

## Change, pause or test an automation

- **Change it:** open it, change it and click **Save**. The people in it go on with the new version at their next step. If you remove a step where people wait, the builder tells you before it saves. People who wait go on at the next step, or finish when there is none. People who stopped there stay stopped until you choose **Try Again** or **Remove**.
- **Delete a step:** the steps before and after it are joined for you. A step with several ways in or out leaves a gap, so join the steps yourself. When steps after **If It Fails** lose their way in, the builder asks first. **Undo** brings the step and its lines back.
- **Pause it:** nobody new comes in, and the people in it wait where they are.
- **Test it:** open the panel **Checks**, and pick a record under **Test**. You see what the automation would do with it, step by step. Nothing is sent or changed.
- **Go back to an earlier version:** open the panel **Automation**, click **Versions**, then **Bring Back**. The earlier version opens in the builder. It counts once you click **Save**. You can open an earlier version only when you may see everything that was in it.

---

## Automations for forms

The **Automations** tab of a form has switches for the usual work: email your team, email the person, make a contact, make a ticket. The form builds one automation from its switches when you publish. It stands in your list like any other, and you can open it in the builder. See [What happens when somebody sends the form](../content-modules/forms.md#what-happens-when-somebody-sends-the-form).

---

## Emails to your customers

- **Send Email** is a marketing email. Only people who are subscribed get it. Everyone else goes on to the next step without it. A person who has not confirmed their subscription yet waits at this step for up to 14 days, and gets the email when they confirm. After a date or a left cart, they wait up to 2 days. See [Emails to your contacts](marketing-automation.md).
- **Send Saved Reply** answers a ticket with one of your [canned responses](helpdesk.md#canned-responses). It is an automatic email, so it is not always sent:
  - A message from a machine, such as an out-of-office reply, gets no answer.
  - A customer whose **Helpdesk Automatic Emails** is **Off** gets no answer. See [Turning off automatic emails for one person](helpdesk.md#turning-off-automatic-emails-for-one-person).
  - Your workspace sends up to 100 automatic answers a day.
- The "resolved" email follows the same rules when an automation closes the ticket. When a person on your team closes it, nothing changes.
- An automatic answer does not count as your first response. Your SLA target waits for a person.

---

## Who can see and change automations

Admins can do everything with automations. Members and Viewers can see them. To let other people change them, give their role more than **View** on the **Automations** row. They also need access to each product that the automation uses. An automation cannot do for a person what their role does not allow by hand:

- Who may not write replies and notes in tickets cannot save a step that does.
- Who can open only some of the tickets or tasks cannot use a ticket or task trigger, **Find Ticket** or **Find Task**. A step on a ticket or task that the same automation made is fine.
- To add a content entry, a membership or a course place, they need the right to add it on that website.
- Who may open neither **Contacts** nor **Marketing** cannot use the details of a contact. This holds for a field such as the customer's email address, for **Contact Matches**, and for a **Webhook** step that sends the contact.

A person who may use Marketing but not **Automations** sees no automations, also not the ones that work with contacts and emails.

**Simple automations.** Some products have built-in switches, such as the ones on a form's **Automations** tab. To use them, a person needs to be able to edit there, and **Edit** on the **Simple automations** row. They do not need the **Automations** row for it. See [Simple automations](team-and-permissions.md#simple-automations).

---

## Where to go next

- **[Emails to your contacts](marketing-automation.md)**: welcome series, consent and webhooks to other services.
- **[Helpdesk](helpdesk.md)**: tickets, SLA policies and canned responses.
- **[Tasks and projects](tasks-and-projects.md)**: projects, tasks and time.
- **[Dashboards](dashboards-and-reports.md)**: widgets, templates and sharing.
