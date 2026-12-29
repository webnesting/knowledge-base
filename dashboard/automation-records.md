# Records in an automation

**Last verified:** 2026-12-29 11:45am

A **record** is one thing in your workspace: a contact, a ticket, a task, an order, a booking, an article or an entry of your own collection. An automation can find, read, make, change and archive them. The same few blocks work for every kind.

---

## Find records

The trigger often gives you the record already. To find other ones, use **Get**.

1. Add **Get**.
2. In **Record**, pick the kind. For a kind that belongs to a website, pick the **Website** too.
3. Under **Conditions**, choose **Add a Condition**. For example, **Status** **Is** **Open**.
4. Choose **All of These** or **Any of These** when you have more than one. **Add a Group** puts some of them together.
5. In **Sort By**, choose the order.
6. In **Up To**, set how many you want at most.

**Try It** shows how many records fit right now.

A value in a condition can also come from a wire. Click **Add an Input** on the block, and join the value to it.

| What Get gives you | What it is |
|---|---|
| **First …** | The first record it found |
| **All …** | All of them, as a list |
| **How Many** | The number |
| **Found Any** | True when there is at least one |

> **Tip:** Join **Found Any** to an **If** when it can happen that nothing is found.

One **Get** gives you up to 10,000 records.

---

## Read a field

- Right-click the point of a record and choose **Break**. Each field gets a point of its own.
- Use **One Field** when you need only one.
- Use **Get Linked Records** for what belongs to a record, such as the tickets of a contact.

---

## Change a record

1. Add **Set Fields**, and join the record to it.
2. Choose the fields to change. All other fields stay as they are.
3. For each field, choose **Set To**, **Add**, **Remove** or **Clear**. **Add** and **Remove** are for lists, such as tags.
4. Add **Save**, and join it after **Set Fields**.

Nothing changes until **Save**. When you forget it, **Checks** tells you.

For contacts you also find **Add Tag**, **Remove Tag**, **Add to List** and **Remove from List** in the list of blocks. Each one is a **Set Fields** that is filled in for you.

---

## Make a new record

1. Add **Make**, and pick the kind of record.
2. Fill in its fields. You can type them, or join a wire to them.
3. Add **Save**, and join it after **Make**.

### Do not make the same one twice

**Match By** on **Save** looks for a record with the same value first. When there is one, it is changed. When there is none, a new one is created. For example, match a contact by its email address.

- Some fields are good for this because only one record can have the value. The list shows them first.
- When a field is shared by several records and more than one fits, nothing is saved. The run goes on at **If It Fails**.
- **Only Fill Empty Fields** keeps what the record already has.

**Is New** tells the next blocks if the record was just created.

### Things on your website

An article or another entry of a website stays a draft until **Publish** is on. Then the change shows on your website at once.

---

## Change a booking

An automation can move a booking or cancel it.

- **Move:** set **Starts** to the new time. The end follows by itself. It works only when the same person is free then.
- **Cancel:** set **Status** to **Cancelled**.

The customer gets the same email as when your team does it, as long as **Booking Moved** or **Booking Cancelled** is on in the [Bookings settings](bookings-and-appointments.md#turn-an-email-on-or-off).

**At most 20 in 24 hours.** One automation can move and cancel up to 20 bookings in 24 hours, together. The rest waits, and you get a notice. Click the **Save** block and choose:

- **Run All**: those that wait go on, and up to 20 more in the next 24 hours. Each one checks again that the time is still free.
- **Drop All**: the bookings stay as they are, and the runs that wait end.

**A deposit does not go back by itself.** When an automation cancels a booking with a paid deposit, you get a notice, at most one a day for each automation. This also holds for a deposit that is paid after the booking was cancelled. The customer reads that your team will look at the deposit. Open the booking in Bookings and select **Give the Deposit Back**.

---

## Change an email address

An automation can give a contact another email address, when no other contact has it. A contact in the trash counts too.

Sometimes a visitor is behind the change. A visitor started the automation, for example with a form, or the automation reads what visitors wrote, such as tickets. Then it cannot change the address of somebody who has an account, a membership, a course, an order, a booking, a ticket or a project with you. Only your team can. This keeps strangers out of your customers' accounts.

---

## What an automation can only read

Orders, refunds, payments, invoices, tickets for events, memberships and course enrollments. An automation can read them and never change them. It can write a note on an order, and fill in fields that you added yourself.

---

## Put a record away

**Archive** puts a record away. You can bring it back later from the trash of that product.

---

## When it does not work

**Get**, **Save** and **Archive** have the point **If It Fails**. Join it to what should happen then, such as a message to your team. **Error** says what was wrong, for example a required field that is empty. See [When a step fails](test-and-check-automation-runs.md#when-a-step-fails).

An automation can do only what the person who turned it on may do. It can never change settings, other automations, keys or permissions.

---

## Where to go next

- **[Decisions, waits and loops](automation-decisions-waits-and-loops.md)**: do something for each record that you found.
- **[Blocks and wires](automation-blocks-and-wires.md)**: points, wires and groups.
- **[Test an automation and check its runs](test-and-check-automation-runs.md)**: see what it would change, before it does.
