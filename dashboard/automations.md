# Automations

**Last verified:** 2026-12-29 11:45am

An automation does work for you each time something happens. For example, a customer writes a ticket. The automation makes it urgent, tells your team, waits two days and sends a follow-up email. You build it once from blocks, and it runs by itself.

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

1. Click **+ New Automation**.
2. Pick a ready-made one, or pick **Empty**. The builder opens.
3. Set up the **trigger**: what starts the automation.
4. Add the **steps**: what it does. Press **Add a Block** at the top, or right-click the canvas.
5. Join them with wires. Drag from a point on one block to a point on the next.
6. Click a block to change its settings in the panel at the right.
7. Give the automation a name, and click **Save**. It is a draft and does nothing yet.
8. Click **Test** to try it. A test saves nothing and sends nothing.
9. Click **Turn On**.

When something is still open, the builder says it before the automation turns on. The panel **Checks** lists each point, and a press on one goes to its place.

### Start with a ready-made one

| Ready-made | What it does |
|---|---|
| **Follow Up on a Quote** | Somebody sends a form. Two days later they get an email |
| **Welcome a New Customer** | A lead becomes a customer. They get a welcome, and a check-in after a week |
| **Ticket Waiting Too Long** | An open ticket has no change for two days. It gets urgent, and its team hears about it |
| **Booking Reminder** | The customer gets a reminder the day before a booking. Bookings makes one of its own too, so turn off one of the two |
| **Weekly Task List** | Every Monday morning, a team gets its open tasks in one message |
| **Tell Another App** | A paid order goes to your accounting or shipping app |

You see the ones for the products that you use. Each one opens with its blocks already joined. The panel lists what you still have to choose, such as the form or the email. You can change everything else too.

### What you can add

| Kind | What it is | Read more |
|---|---|---|
| **Triggers** | What starts the automation | [What starts an automation](what-starts-an-automation.md) |
| **Steps** | What it does: get and save records, send emails, wait, ask someone, call another app | [Records in an automation](automation-records.md) and [Decisions, waits and loops](automation-decisions-waits-and-loops.md) |
| **Logic** | How it decides and works things out: checks, lists, text, numbers and dates | [Decisions, waits and loops](automation-decisions-waits-and-loops.md#check-something) |

A block of a product that is not in your plan has a lock.

---

## Find an automation in the list

**All** opens the page **All Automations**. Each row shows what starts it, the products it uses, its status, how many runs are in it now, how many completed or are stuck, and its last run.

- Click **Filters** to search by name, trigger or step, or to filter by **Trigger**, **Step**, **Product**, **Status**, **Created**, **Made By** or **Needs Attention**.
- Some automations stand behind a switch of a form or a product, such as an automatic email of Helpdesk. The list says so under the name, for example **Made by Helpdesk**. To see only the ones that people made, set **Made By** to **A person**.
- **Group by** puts the rows in groups, by the product that starts them or by status.
- Click the name of a column to sort by it.
- To keep your filters, save them as a view. The view then stands in the menu under **My Views**.

The menu at the end of a row has **Edit**, **Turn On** or **Pause**, **Duplicate** and **Delete**. A copy is paused and has no runs. **Turn On** asks you first when the automation can move or cancel bookings, or change the email address of a contact. **Delete** removes the automation and its list of runs. What it already did stays.

---

## See how your automations do

**Overview** is a dashboard. Pick **All Automations** at the top, or one automation. Each widget follows your choice.

| Widget | What it shows |
|---|---|
| **Automation Stats** | How many automations are active, how many runs are in progress or stuck now, and how many completed since the start |
| **Runs** | How many started and completed each day |
| **How Far Runs Get** | How many runs started, and how many of them came to each step |
| **Needs Attention** | What stopped or waits, and why. It names the step when all of these runs stopped at the same one |
| **What They Did** | Emails sent, tickets and tasks created, tags added and more |
| **Automations** | A short list with the status of each |

Each widget says which days it counts, or **Now**. To change the days, click them at the top of the widget.

You can add, move and remove widgets as on any dashboard, and put these widgets on your other dashboards. See [Dashboards](dashboards-and-reports.md).

---

## When an automation needs you

You get a notice when an automation fails. It goes to the workspace owner, to the person under **Looked After By** in the panel **Automation**, and to the Teams picked in the Marketing settings.

Click **Needs Attention** in the menu. Each automation there says what is wrong. The usual reasons:

- **A run stopped at a step.** Open the automation, and then the panel **Runs**. Repair what is wrong, then choose **Try Again** or **Stop**. See [When a step fails](test-and-check-automation-runs.md#when-a-step-fails).
- **Runs are on hold at an email.** Something is missing before the email can go out, such as your company address. They go on by themselves once it is there.
- **It changed 20 bookings in 24 hours.** The rest waits for you. Click its **Save** block and choose **Run All** or **Drop All**. See [Change a booking](automation-records.md#change-a-booking).
- **It is paused with runs in it.** They wait until you turn it on again.
- **It would start itself again and again.** The start was stopped, so nothing runs in a circle. Change what starts it, or what it does.
- **A product that it uses is off.** Turn the product on again, or remove its blocks.
- **No trigger is on.** Nothing new can start. Open the automation and set its trigger.

---

## Pause, copy or delete an automation

- **Pause:** click **Pause** at the top of the builder. Nothing new starts, and the runs in it wait where they are.
- **Copy:** open the panel **Automation** and click **Duplicate**. The copy is paused and has no runs.
- **Delete:** open the panel **Automation** and click **Delete**. The message says how many runs still wait in it. Those runs end. What the automation already did stays.

The same choices are in the menu at the end of a row in the list.

---

## Emails to your customers

- **Send Email** is a marketing email. Only people who are subscribed get it. For everyone else, the run goes on to the next step without it. When a person has not confirmed their subscription yet, the run waits at this step for up to 14 days. The email goes out when they confirm. After a date or a left cart, it waits up to 2 days. See [Emails to your contacts](marketing-automation.md).
- **Send Saved Reply** answers a ticket with one of your [canned responses](helpdesk.md#canned-responses). It is an automatic email, so it is not always sent:
  - A message from a machine, such as an out-of-office reply, gets no answer.
  - A customer whose **Helpdesk Automatic Emails** is **Off** gets no answer. See [Turning off automatic emails for one person](helpdesk.md#turning-off-automatic-emails-for-one-person).
  - Your workspace sends up to 100 automatic answers a day.
- The "resolved" email follows the same rules when an automation closes the ticket. When a person on your team closes it, nothing changes.
- An automatic answer does not count as your first response. Your SLA target waits for a person.
- **Email the Person** and **Email Your Team** work with the answers of a form. They are not marketing emails, so they need no subscription.

---

## Automations for forms

The **Automations** tab of a form has switches for the usual work: email your team, email the person, create a contact, create a ticket. The form builds one automation from its switches when you publish. It stands in your list like any other, and you can open it in the builder. See [What happens when somebody sends the form](../content-modules/forms.md#what-happens-when-somebody-sends-the-form).

---

## Who can see and change automations

Admins can do everything with automations. Members and Viewers can see them. To let other people change them, give their role more than **View** on the **Automations** row.

An automation cannot do for a person what their role does not allow by hand:

- To turn an automation on, a person needs the right for each thing that its blocks do. For example, a step that archives tickets needs the right to delete tickets.
- A block with something that you may not see is locked. You can look at it, and not change it.
- An automation can never change settings, other automations, keys or permissions.
- To pick a saved key, you need the **API Access** permission.

A person who may use Marketing but not **Automations** sees no automations, also not the ones that work with contacts and emails.

**Simple automations.** Some products have built-in switches, such as the ones on a form's **Automations** tab. To use them, a person needs to be able to edit there, and **Edit** on the **Simple automations** row. They do not need the **Automations** row for it. See [Simple automations](team-and-permissions.md#simple-automations).

---

## Where to go next

- **[What starts an automation](what-starts-an-automation.md)**: records, dates, schedules, imports, visits and other apps.
- **[Blocks and wires](automation-blocks-and-wires.md)**: work on the canvas, groups and your own blocks.
- **[Records in an automation](automation-records.md)**: find, make and change anything in your workspace.
- **[Decisions, waits and loops](automation-decisions-waits-and-loops.md)**: go two ways, wait, or do something for each record.
- **[Ask someone](ask-someone-in-an-automation.md)**: wait for a yes or a no from your team.
- **[Connect automations to other apps](connect-automations-to-other-apps.md)**: call an API, or let an app start an automation.
- **[Test an automation and check its runs](test-and-check-automation-runs.md)**: try it first, see what it did, and undo a run.
- **[Versions and working together](automation-versions-and-teamwork.md)**: go back to an earlier version, and edit with your team.
- **[Emails to your contacts](marketing-automation.md)**: welcome series and consent.
