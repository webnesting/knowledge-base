# Test an automation and check its runs

**Last verified:** 2026-12-29 10:55am

You can try an automation before you turn it on. Later you can see what each run did, step by step, and undo a run that went wrong.

---

## Checks

The panel **Checks** lists what is open, while you build:

- **Fix Before It Can Run**: something is missing or wrong, such as an empty field.
- **Good to Know**: it can run, but look at it. For example, nothing happens when a step fails.

Click a line to go to its place.

---

## Test it

1. Click **Test** at the top.
2. In **Start At**, pick the trigger or the step to start with.
3. In **With**, pick what to test with:
   - **A Record**: a real one from your workspace.
   - **Typed Values**: values that you type.
   - **The Caught Call**: a call that another app sent.
   - **Earlier Run**: what an earlier run had.
   - **Nothing**: for a trigger that brings nothing.
4. Click **Test**.

Nothing gets saved or sent. The canvas shows the way that the test took. Press a wire to see what went through it. Each step says what it would do.

You can test before you save, and while the automation is off.

- At a block with several ways out, **Goes On With** picks the way, for example the answer to a question.
- A loop goes through the first 20 items.
- **Really Make This Call** sends one call to the other app for real.

---

## Start a real run

**A Real Run** is in the panel **Runs**. It really does what the automation does, on the records that you pick. The automation must be saved and on.

The panel lists what no undo takes back, such as an email. Read it first. Then click **Run Now**.

---

## See what a run did

Open the panel **Runs**. Each line is one run, with what it was about, when it started and its status:

| Status | What it means |
|---|---|
| **Running** | It works now |
| **Waiting** | It waits for a time, an answer or something else |
| **Finished** | It did everything |
| **Stopped** | It ended early, because a step failed or somebody stopped it |

You can filter by status or by block, and search.

Click a run to see it on the canvas:

- The blocks that ran have a mark. The faded blocks didn't run.
- **Press a wire** to see what went through it. In a loop, **Earlier Round** and **Later Round** show the other rounds.
- The panel lists the steps in their order, with what each one did.

You see the version that the run used. A field that you may not see stays hidden. Runs stay here for 90 days.

---

## Stop a run

Click **Stop**. What the run did already stays, and the steps after this one don't run. To stop several, select them first, or use **Stop All**.

---

## When a step fails

Blocks that can fail have the point **If It Fails**.

- **Something is joined to it:** the run goes on there. **Error** says what was wrong.
- **Nothing is joined to it:** the trigger **When Anything Fails** takes over, if the automation has one.
- **Neither one:** the run stops. The automation then stands under **Needs Attention**, and you get a notice.

To go on with a run that stopped:

1. Open the panel **Runs**, and click the run. The step that failed says why.
2. Repair the reason, for example a field that is empty on the record.
3. Click **Try Again**. The run goes on at the step that failed. The steps before it don't run again.

**Try Again** uses the version that the run started with. The automation must be on. **Try All Again** does it for all runs that stopped at a block.

To let an automation try again by itself, use the block **Try Again**. See [When the call fails](connect-automations-to-other-apps.md#when-the-call-fails).

---

## Undo a run

When a run changed the wrong records, you can put the fields back.

1. Open the panel **Runs**, and click the run. It must be over.
2. Click **Undo This Run**.
3. Read the two lists. **Goes Back** says what is put back. **Can't Be Undone** says what stays, such as a sent email.
4. Click **Undo**.

A field that somebody changed after the run stays as it is now. On a website, the change goes back in the draft. Publish the draft to show it.

A booking that was moved goes back when its old time is still free, and the customer gets an email about it. A booking that was cancelled stays cancelled.

---

## Where to go next

- **[Automations](automations.md#when-an-automation-needs-you)**: what stands under Needs Attention.
- **[Versions and working together](automation-versions-and-teamwork.md)**: go back to an earlier version.
- **[Records in an automation](automation-records.md)**: find, make and change records.
