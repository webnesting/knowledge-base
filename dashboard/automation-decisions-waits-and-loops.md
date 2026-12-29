# Decisions, waits and loops

**Last verified:** 2026-12-28 8:00pm

The steps of an automation run one after the other. The blocks on this page change that. They go one way or another, wait, or do something several times. You find them under **Steps**, in **Order of Steps**.

---

## Go two ways

**If** goes on at **True** or at **False**. Join a check to its **Condition**.

For example: is the priority of the ticket urgent?

1. Drag a wire from the ticket to an empty place on the canvas.
2. Pick **Priority Is** from the list, and choose **Urgent** on it.
3. Drag from **True or False** of that block to **Condition** of the **If**.
4. Join the next steps to **True** and to **False**. You can leave one of them empty.

**Switch** has more than two ways. Type the **Values**, and each one gets a way out. All others go on at **Anything Else**.

---

## Check something

You find the checks under **Logic**, in **Checks**.

| Block | It is true when |
|---|---|
| **Equals**, **Not Equal** | Two values are the same, or not. Capital letters make no difference |
| **Greater Than**, **Less Than**, **Between** | A number or a date is more, less or between two others |
| **Contains**, **Starts or Ends With** | A text has these words in it. **Contains** works for lists too |
| **Is One Of** | A value is one of several |
| **Is Empty** | There is nothing in it |
| **Is a Number**, **Is a Date**, **Is a Kind Of** | The value can be read as a number or a date, or the record is of this kind |

Join several checks with **And** (all are true) or **Or** (at least one is true). **Not** turns the answer around.

**This or That** gives one of two values. **Use If Empty** gives another value when the first one is empty.

### Work with text, numbers, dates and lists

Logic also has blocks that work something out:

- **Text**: join, split or replace text.
- **Numbers**: add, subtract, multiply, divide and round.
- **Dates**: the date now, a date some time later, or the time between two dates.
- **Lists**: filter, sort, count, add up, or take the first one.
- **Convert**: turn a text into a number or a date, or the other way.

When a block can't work something out, such as a number divided by zero, it gives an empty value.

---

## Wait

| Block | Goes on |
|---|---|
| **Wait** | After some time, or at a date |
| **Wait Until** | As soon as something is true. **At Most** says how long it waits. It then goes on at **In Time** or **Too Late** |
| **Wait for Open Hours** | When you are open. Set the days and the hours |
| **Ask Someone** | When a person of your team answers. See [Ask someone](ask-someone-in-an-automation.md) |
| **Wait for All** | When every wire into it has arrived |

**Wait Until** is good for reminders. For example, wait until the order is paid, but not longer than seven days. At **Too Late**, send the reminder.

**Wait Until** looks again each time something that it reads is changed. A few figures that WebNesting keeps by itself, such as the last activity of a contact, start no new look. They count when something else on that record changes, or when the time of **At Most** is over.

A run can wait for days or months. It goes on also when nobody has the automation open.

---

## Do something for each record

**For Each** goes through a list and does the same steps for each item.

1. Join a list to it, such as **All Tickets** from a **Get**.
2. Join the steps for one item to **Each One**. **Item** is the record of this round, and **Number** is its place in the list.
3. Join what comes after the last one to **Done**.

**At Once** says if the items go **One After Another** or **Side by Side**. When a step fails for one item, the other items go on. **Failed Items** lists the ones that failed.

A list can have up to 10,000 items.

---

## Repeat until something is true

**Repeat Until** does the steps at **Each Time** again and again, until its condition is true. **At Most** stops it after a number of rounds, 100 unless you change it. The highest is 1,000. Put a **Wait** in it when it has to look again later.

You can also join a step back to an earlier one. Such a circle needs a **Wait** in it. **Checks** tells you when it has none.

---

## Do something only a few times

- **Do Once** goes on at **First Time** the first time, and at **Not the First Time** after that. Use it for a gift that a customer gets one time.
- **Do a Few Times** lets a number through, such as three in the last day.

For both, **Match By** says what to count for, such as the customer.

---

## Try two versions

**A/B Split** sends runs different ways by chance. Set the share of each way. Together the shares are 100. For example, half of your new contacts get one email, and half get another.

---

## Start or stop other runs

- **Run Automation** starts another automation and hands it data. One automation can start the next, up to 10 in a row.
- **Stop Runs** ends other runs that still go on. For example, a customer pays, and the reminders for this customer stop.
- **End Automation** ends this run.
- **Stop the Run** stops this run with a message that you write. You read it later in the history.

---

## Remember a value

**Set a Value** keeps a value under a name, for the rest of the run. **Use a Value** reads it anywhere later.

**What Started It** stands for what the trigger brought, such as the ticket. With it, you don't need a long wire back to the trigger.

### Use the same value in many automations

**Workspace Value** gives a value that is saved for the whole workspace, such as your opening hours or a discount. Change it once, and every automation that uses it takes the new value.

1. Add the block **Workspace Value** and open its settings.
2. Under **Value**, select **Add a Value**.
3. Type a name, pick the type, and fill in the value. The type is Text, Number, True or False, Date or Time Span.
4. Select **Add a Value**. The block now uses it.

In another automation, add the same block and pick the value from the list. **Edit Value** changes the name or the value. The type stays. For another type, add a new value.

Before **Delete Value** deletes it, you see which automations use it. There it is empty until you pick another value.

Don't keep a password or a key here. Use [Saved Keys](save-keys-for-other-services.md) for those.

---

## Limits

- An automation can have up to 1,000 blocks.
- A run can do up to 5,000 steps.

---

## Where to go next

- **[Records in an automation](automation-records.md)**: find the records for a loop.
- **[Ask someone](ask-someone-in-an-automation.md)**: wait for an answer from your team.
- **[Test an automation and check its runs](test-and-check-automation-runs.md)**: see each round of a loop.
