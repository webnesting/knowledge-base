# What starts an automation

**Last verified:** 2026-12-28 8:00pm

Every automation starts with a **trigger**. A trigger waits for something, such as a new ticket, a date or a press on a button. When it happens, a **run** starts and goes through your blocks.

An automation can have more than one trigger. Any one of them starts it. When two triggers fit the same event, the automation still starts one time.

---

## Something happens to a record

Use the trigger **Record** for anything that your workspace keeps: tickets, contacts, tasks, orders, bookings, form answers, articles, your own collections and more.

1. Add the trigger **Record**.
2. In **Record**, pick the kind of record.
3. In **When It**, pick what has to happen.

| When it | Starts |
|---|---|
| **Is Created** | For each new one |
| **Is Changed** | When something on it changes |
| **Is Deleted** | When somebody deletes it |
| **Hasn’t Changed For** | When nothing changed for the time that you set, such as two days |
| **Has a Date Coming Up** | Before, on or after a date on the record, such as a due date |

**Sent Emails**, **Booking Hours**, **Carts** and **Order Events** offer only the last two. To start when somebody clicks a link in an email, use the trigger **Activity**. To start on a change of an order, pick **Orders**.

### Start only at some changes

With **Is Changed**, set **Watch** to **Some Fields** and pick them. For each field you can say what it changes from and what it changes to. For example, **Status** changes to **Resolved**.

### Dates

**Has a Date Coming Up** starts a number of days before or after a date, or on the day itself. Turn on **Every Year** for a birthday or another yearly date.

### One website or all of them

A record of a website has **Websites**. Leave it empty to start for each website and micro site. For form answers you also have **Form**. Leave it empty to start for each form. For the students of a course you also have **Course**.

### Changes by other automations

**Changes by Automations Count** decides if a change that an automation made starts this one too. An automation that would start itself in a circle is stopped, and you find it under **Needs Attention**.

### What the trigger gives you

The trigger hands the record to the next blocks. It also gives:

- **Before**: the record as it was before the change.
- **Who Did It**: the person who did it.
- **How It Happened**: by hand, from a form, an order, an import, an app and so on.

For form answers it also gives **Answers** and the **Contact** who sent them.

---

## At a set time

The trigger **Schedule** starts every day, week or month at the time that you set. It uses the time zone of your workspace. In a month that is shorter than the day you picked, it starts on the last day.

A schedule brings no record. Add **Get** after it to find the records to work with. See [Records in an automation](automation-records.md#find-records).

---

## By hand

The trigger **By Hand** starts when a person starts it.

- **Ask For**: the kind of record that the person picks. Leave it empty to ask for nothing.
- **For Several**: lets people pick several records. Each one gets its own run.

There are three places to start it, once the automation is on:

- **On a record:** open a ticket, a contact or a task. Open the **⋮** menu and choose **Start an Automation**.
- **In the list of contacts:** tick the contacts and choose **Start Automation**.
- **In the list of automations:** choose **Start Now** in the menu of the row. This is for an automation that asks for no record.

To start an automation by hand, your role must let you change automations.

---

## When an import is finished

Records that come from an import do not start the trigger **Record**. Thousands of rows would start thousands of runs. Use the trigger **Import** instead. It starts one time, when the import is finished.

It gives you the new records, the updated records, all of them, the rows that were skipped and the person who did the import. To do something for each record, add **For Each**. See [Do something for each record](automation-decisions-waits-and-loops.md#do-something-for-each-record).

---

## Something a contact does

The trigger **Activity** starts when a contact does something on your website or in an email:

- **Page Visited**
- **Video Watched**
- **File Downloaded**
- **Link Clicked**
- **Signed In**
- **Replied to an Email**

Two settings keep it calm:

- **Same Contact Again After**: how long to wait before the same contact can start it again.
- **Hold a Rush Above**: when more contacts than this do it at the same time, the runs wait. You then choose **Run All** or **Drop All**. After 30 days, a start that still waits is dropped.

> **Good to know:** On your website, only visitors who said yes to cookies count. Nothing starts on a website without the cookie banner. An opened email never starts an automation, because many mail apps open emails by themselves.

---

## Another app

The trigger **Another App** gives your automation an address of its own. An app outside WebNesting calls it to start a run. See [Let another app start an automation](connect-automations-to-other-apps.md#let-another-app-start-an-automation).

---

## When something fails

The trigger **When Anything Fails** goes on when a step fails and nothing is joined to its **If It Fails**. Use it to tell your team in one place. See [When a step fails](test-and-check-automation-runs.md#when-a-step-fails).

---

## Start only for some records

Each trigger has a point **Only If**. Join a check to it, and the automation starts only when the check is true. For example, start only when the priority of the ticket is urgent.

1. Drag a wire from **Only If** to an empty place on the canvas.
2. Pick a check from the list, such as **Priority Is**.
3. Set the value on the check.

The check runs before anything else. Only logic blocks fit there.

---

## When it is already running

A record can change again while the automation still works on it. **When It’s Already Running** says what happens then:

| Choice | What happens |
|---|---|
| **Run Each** | Every change gets its own run, side by side |
| **Stack** | The next run waits until the one before it is finished |
| **Skip** | The new change is ignored while a run goes on |
| **Replace** | The new run starts, and the old one stops |

**Match By** says which runs belong together. Join what has to be the same, such as the customer of a ticket. Without it, all runs of this trigger count.

The panel has a small drawing that shows how your choice looks.

> **Tip:** **Replace** is good for "nothing happened for two days". Each new change starts the wait again.

---

## Turn off one trigger

Click the trigger and set it to **Disabled**. The other triggers of the automation still work.

---

## Where to go next

- **[Automations](automations.md)**: make one, find one, and see how they do.
- **[Records in an automation](automation-records.md)**: find, make and change records.
- **[Test an automation and check its runs](test-and-check-automation-runs.md)**: try it before you turn it on.
