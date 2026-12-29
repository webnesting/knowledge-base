# Blocks and wires

**Last verified:** 2026-12-28 8:00pm

You build an automation on a canvas. Each block does one thing, and wires join the blocks. This page is about working on the canvas.

---

## The parts of the builder

- **At the top:** the name, **Undo** and **Redo**, **Add a Block**, the zoom, **Tidy Up**, **Select Several**, **Find**, **Test**, **Turn On** and **Save**.
- **At the right:** the panels **Automation**, **Add Block**, **Block Settings**, **Runs**, **Checks** and **Builder Settings**. One is open at a time. Click the same one again to close it.
- **At the bottom:** what you picked, how many runs there are, and how many checks are open.

Drag on an empty place to move around. Scroll works too. **Show All Blocks** brings everything into view.

---

## Add a block

Do one of these:

- Press **Add a Block**, and search or pick from **Triggers**, **Steps** or **Logic**.
- Right-click the canvas. The block lands where you clicked.
- Drag a wire from a point and let go on an empty place. The list shows only blocks that fit, and the new block is joined for you.

The third way is the fastest. From a ticket, for example, you get blocks that work with tickets.

---

## Steps and logic

- A **step** does something: it saves, sends, waits or asks. Steps run one after the other, along the **order wires**.
- **Logic** works something out: it reads a field, compares two values or writes a text. Logic has no order wire. It is worked out when a step needs it.

**Make It a Step**, in the menu of a logic block, puts it in the order. It then works out its value once, when its turn comes, and keeps it for the rest of the run. Use it when a value must not change after a wait. **Make It Logic Again** goes back.

---

## Points and wires

Each block has points. Inputs are on the left and outputs are on the right. A wire carries the order of the steps, or a value.

The color of a point tells you what goes through it:

| Color | What it carries |
|---|---|
| White or black, as the text | The order of the steps |
| Blue | Records |
| Yellow | Text and choices |
| Purple | True or false |
| Green | Numbers |
| Pink | Dates and times |
| Red | Errors |

A round point is a record, a square point is one value, and a stacked point is a list.

When a wire does not fit, a message at the pointer says why. Nothing is joined then.

### Type a value or use a wire

An input that has no wire has a field. You can type the value on the block or in the panel **Block Settings**. When you join a wire, the value comes from the wire. **Type It Here** in the panel takes the wire away.

### Show the fields of a record

Right-click the point of a record and choose **Break**. Its fields show as points of their own, right on the block. **Choose Fields** picks which ones you see. **Put Back Together** hides them again.

### Bend a wire

Drag a wire to bend it. Double-click a wire to add a point, and double-click the point to remove it. **Remove All Points** in its menu makes the wire straight again.

---

## Keep a large automation easy to read

- **Tidy Up** puts all blocks in order.
- **Groups:** select blocks and press **G**. Give the group a name and a color. **Fold Into One Block** makes it small, and **Open the Group** shows it again.
- **Notes:** right-click the canvas and choose **Add a Note**. A note does nothing in a run.
- **Find:** press Ctrl+F, or Cmd+F on a Mac. It finds blocks, fields and notes.

To select several blocks, hold Shift and drag a box around them, or press **Select Several** first. A bar shows what you can do: line them up, space them evenly, straighten the wires, group, duplicate or delete.

You can copy blocks and paste them in another automation. A saved key or a person may not come along. A message then says what to pick again.

---

## Make your own block

Do you use the same few blocks again and again? Make them one block.

1. Put the blocks in a group. A trigger, or **What Started It**, can't be in it.
2. Open the menu of the group and choose **Save as Your Own Block**.
3. Give it a name.

It is now under **Your Own Blocks** in the list, for all automations of your workspace.

To change it, open its menu and choose **Edit**. Then choose one of these:

- **Save as a New Version**: this automation gets it now. Other automations keep the version that they have until somebody takes the new one.
- **Save as a New Block**: the old block stays as it is.

**Checks** tells you when there is a newer version of a block. **Use the Newest Version** in the menu of the block takes it. When you delete your own block, automations that have it go on with it. Nobody can add or edit it any more.

---

## Turn off one block

Click the block, and look for **This Block Is** in its settings:

- **On**: it does its work.
- **Pass Through**: a run skips this block and goes on.
- **Disabled**: every run that gets here stops.

---

## How the canvas looks

Open **Builder Settings** to choose how wires look (**Curved**, **Squared** or **Angled**), their corners, a gap where wires cross, the grid and the map. Only you see these, and they are the same in every automation that you open.

---

## Work with the keyboard

| Key | What it does |
|---|---|
| Tab | Goes from block to block |
| Arrow keys | Move the block |
| Enter | Opens the settings, or what can go into a point |
| `[` and `]` | Go through the points of a block |
| Delete | Removes what you selected |
| Escape | Stops a drag, or closes a list |
| Shift+F10 | Opens the menu |

You can also join blocks without dragging. **Connections** in **Block Settings** lists what comes in and what goes out. To bend a wire, choose **Bend by Keyboard** there.

---

## Where to go next

- **[What starts an automation](what-starts-an-automation.md)**: all triggers.
- **[Records in an automation](automation-records.md)**: find, make and change records.
- **[Decisions, waits and loops](automation-decisions-waits-and-loops.md)**: go two ways, wait and repeat.
- **[Versions and working together](automation-versions-and-teamwork.md)**: edit with your team.
