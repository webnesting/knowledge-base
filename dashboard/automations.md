# Automations: rules for tickets and tasks

**Last verified:** 2026-12-27 4:01pm

A rule does the same small job for you each time something happens. For example, it gives every urgent ticket to the right person, or makes the same task each Monday.

---

## What a rule is

A rule reads like one sentence with three parts:

1. **When**: what starts the rule, such as "A ticket is created".
2. **If**: what must be true. This part is optional. With no condition, the rule runs each time.
3. **Then**: what the rule does, such as "Assign to a person".

A rule works on tickets or on tasks. To send emails to your contacts over days or weeks, use the **Contacts** tab of the same page. See [Automations for contacts](marketing-automation.md).

**Which plan has rules.** Rules for tickets come with Helpdesk Growth and Pro. Rules for tasks and tasks that repeat come with Tasks Growth and Pro. On a smaller plan you can add each one alone. See [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes).

---

## Where to find your rules

- **All rules:** open **Automations** in the **Settings** group of your workspace menu. The page has two tabs: **Tickets and Tasks** and **Contacts**. You see the tabs when you may open both.
- **Rules for tickets only:** open **Settings** in the Helpdesk menu, then the **Automations** tab.
- **Rules for tasks only:** open the settings of Tasks and find **Automations**.

A rule is the same rule in each of these places.

---

## Make your first rule

1. Open **Automations**.
2. Start with a ready-made rule, or click **New Rule** to begin with an empty one.
3. Choose what the rule is for: tickets or tasks. You cannot change this later.
4. Give the rule a **Name**.
5. Under **When**, choose what starts it.
6. Under **If**, click **+ Add Condition** if the rule must not run each time. All conditions must be true.
7. Under **Then**, choose an action. You can add up to 10. The rule does them in order.
8. Click **Save as Draft** to go on later, or **Save and Turn On** to start it now.

A draft does nothing until you turn it on.

### The ready-made rules

| Rule | What it does |
|---|---|
| **Auto-Assign Urgent Tickets** | Gives each new urgent ticket to you. Choose another person if you like. |
| **Close Resolved Tickets After 3 Days** | Closes a ticket that has been resolved for 3 days. |
| **Notify Me on VIP Tickets** | Tells you when a ticket gets your "VIP" tag. If you have no such tag, it looks for the word VIP in the title of a new ticket. |

---

## Test a rule before you turn it on

Click **Test Rule** at the bottom of the rule. You see which of your newest records the rule fits, and what it would do with them. Nothing is changed or sent.

A test does not check waiting times. It also acts as if each change you ask for just happened.

---

## Rules that wait or repeat

Check **Advanced: Wait for a Time or Repeat** to see more choices under **When**.

| When | What it means |
|---|---|
| **An SLA target is about to be missed** | Runs one time for each target, up to 3 days before it is missed. |
| **Nobody has worked on a ticket for a while** | Counts from the last message, or the last change by a person. |
| **A ticket has been resolved for a while** | Counts from the moment the ticket was resolved. |
| **On a schedule** (tasks) | Makes a new task every day, on the days of the week you choose, or once a month. |

**When you turn on a rule that waits,** it leaves alone the tickets whose time was already up. So a new rule never closes or answers all your old tickets at once.

**A rule on a schedule** runs early in the day, in your workspace's time zone. If you choose day 31, a shorter month runs on its last day. If the rule could not run for some days, you get only the task of the latest day, not one for each day.

**To repeat one task that you already have,** use **Repeat** on the task. It does not show in this list. See [Tasks that repeat](tasks-and-projects.md#tasks-that-repeat-and-rules).

---

## Emails to your customers

A rule can answer a customer with one of your [canned responses](helpdesk.md#canned-responses). Such an answer is an automatic email, so it is not always sent:

- A message from a machine, such as an out-of-office reply, gets no answer.
- A customer whose **Helpdesk Automatic Emails** is **Off** gets no answer. See [Turning off automatic emails for one person](helpdesk.md#turning-off-automatic-emails-for-one-person).
- Your workspace sends up to 100 automatic answers a day.

The same goes for the "resolved" email when a rule closes a ticket. When a person on your team closes a ticket, nothing changes.

An answer from a rule does not count as your first response. Your SLA target waits for a person.

---

## See what a rule did

Open the rule and look at **Recent Runs**. Each line names the ticket or the task, and what each action did. If an action was not done, the line says why, for example "this person cannot work here anymore".

---

## Turn a rule off, or delete it

Open the menu of the rule and click **Turn Off**. The rule stays and you can turn it on again. **Delete** removes the rule and its runs. What it already did stays.

If you move to a plan without rules, your rules stop. You can still open them, turn them off and delete them.

---

## Rules never start each other

What a rule changes does not start another rule. This keeps two rules from working against each other without end. It does not start an automation for contacts either.

---

## Who can see and change rules

Admins can do everything with rules. Members and Viewers can see them. To let other people make rules, give their role more than **View** on the **Automations** row, and **Edit** on Helpdesk or Tasks. A rule that makes tasks also needs **Add** on Tasks. See [Setting permissions for a role](team-and-permissions.md#setting-permissions-for-a-role).

A person sees only the rules of the products they can open.

---

## Where to go next

- **[Helpdesk](helpdesk.md)**: tickets, SLA policies and canned responses.
- **[Tasks and projects](tasks-and-projects.md)**: projects, tasks and time.
- **[Automations for contacts](marketing-automation.md)**: emails to your contacts, in steps.
