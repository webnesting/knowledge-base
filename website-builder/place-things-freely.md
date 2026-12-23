# Place things freely

**Last verified:** 2026-12-22 10:25pm

Put a picture, a box or a block of text exactly where you want it in a section, even on top of another one, and keep the page looking right on a phone. The builder gives you three ways to do it.

## Before you start

You need permission to change the site's styles. Without it, the **Free position** and grid buttons are turned off, and the reason shows when you point at one.

One drag, one resize or one button press is one **Undo** step.

## Choose a tool

| You want to | Use |
|---|---|
| Move one element to an exact place | **Free position** |
| Arrange every element in one section like a poster | **Lay out on a grid** (the grid button) |
| Change the columns and rows of a grid by hand | **Edit grid** (the same button, once the section is a grid) |

## Move one element

1. Select the element.
2. Select **Free position** on its toolbar. The button gets a check mark, and the element stays where it was.
3. Drag the element where you want it.

The element now sits on top of the page, so the content below it moves up into the space it took. To stop that, see [Keep the space it took](#keep-the-space-it-took).

- **Move it a little.** Press an arrow key to move it 1 pixel. Hold Shift to move it 10 pixels.
- **Move it without snapping.** The element snaps to the edges and centers of nearby elements and to your ruler guides. Hold Alt while you drag to turn that off.
- **Put it back.** Select **Free position** again to return the element to its normal place.

On other screen sizes, text can wrap onto another line and make the element sit a little differently. If boxes then overlap, a warning says so.

### What you see while you drag

- **Pink lines** show which elements yours lines up with. The solid, thicker line is the one it snaps to.
- **Labels on the lines** give the distance to the nearest element or edge, such as "56 px gap".
- **The label below the element** gives its position, such as "20% from the section's left · 140 px from its top".

The other elements in the section fade, and the small round buttons hide until you let go.

### Keep the space it took

1. Select the element that is placed freely.
2. Select **Keep its space** on the toolbar.

The page keeps an empty space of the element's size, on every screen size, so the content below stays put. Visitors don't see the space, and screen readers skip it. While you select the element, a dashed outline shows the space.

Select **Keep its space** again to let the content move up. The space also goes when you turn off **Free position**, or delete or cut the element.

### Resize it

Select an element that is placed freely, then drag one of its handles. Text has a handle on each side. A picture or a box also has one on each corner.

- **Width:** drag the left or right handle. The opposite edge stays where it is.
- **Height of a picture or a box:** drag the top or bottom handle.
- **Height of text:** drag the top or bottom handle to set a minimum height. Text always keeps the height its words need, so the words never spill out.
- **Keep a picture's shape:** hold Shift while you drag a corner.
- **Resize without snapping:** hold Alt.
- **Back to the natural size:** double-click a handle.
- **Cancel a drag:** press Escape.

A resize applies to this element only, at the screen size you edit.

### Choose the unit and the corner

At first, the builder measures the element from the section's top-left corner: from the left in percent, and from the top in pixels. To change that:

1. Open **Styles**, then **Position**.
2. Select **Unit** and pick px, %, rem, em, vw or vh. The element stays where it is.
3. In the grid of nine buttons above the offsets, pick a corner or an edge, such as **Bottom right corner**. The element is then measured from there.

The builder keeps your unit and your corner when you drag the element again. An element that is pinned to both sides, such as with **Across the top**, keeps its width when you drag it.

### Place it differently on another screen size

1. Select the element.
2. Open **Styles › Position**. Each other screen size has a line that says what it shows.
3. Select the button on a line, such as **Edit for small and large phones**.
4. Drag the element where you want it at that size.

You can also pick the size in **Editing for**, the screen size picker in the top bar.

The canvas can be narrower than your screen, for example with side panels open. It then shows the layout for its own width, and the top bar says which one, such as "Showing: Tablets · 802 px". Your other positions don't change.

## Arrange a whole section

1. Select a section or a container.
2. Select the grid button (**Lay out on a grid**) on its toolbar.

The section turns into a grid of cells, and the grid editor opens. Everything in the section keeps its place, so nothing jumps.

- **Move an item:** drag it. It lands in whole cells. A blue tint marks the cells, and a label names them, such as "Column 5 of 24 · row 3".
- **Resize an item:** drag a handle on its edge or corner.
- **Overlap two items:** let them share cells. The item that you move lands in front. To change that, select **Layer order** on the toolbar and choose **Bring forward**, **Send backward**, **Bring to front** or **Send to back**.
- **Add an item:** a new element starts in the next free row at full width. Drag it where you want it.
- **Remove a button:** open its settings and select **Delete button**. Its small × hides while the handles show.

To go back to the normal flow, select the grid button (**Edit grid**), then **Back to normal flow**. The columns and rows the section had before come back.

### Search engines and screen readers

Search engines and screen readers read your page in the order of its content. When you move an item, the builder puts the content in the order you see, from top to bottom. You don't have to do anything.

## Phones

On a phone, the builder stacks a free-layout section in one column for you. This is called **Arranged for you**.

To arrange a phone yourself:

1. Pick a phone size in **Editing for**.
2. Drag an item in the section where you want it.

The section now uses **Your arrangement** on that phone size. Small and large phones stand alone: arrange one of them, and the other keeps **Arranged for you**. To arrange both at once, pick a size that covers both.

A button next to **Editing for** shows which of the two the section uses. Select it to see what each choice means.

To let the builder stack the section again, select that button, then **Arranged for you**. This removes your phone changes to the section. Select **Undo** in the message to get them back.

An element with **Free position** goes back to its normal place on a phone until you give it a phone position. To do that, pick a phone size and drag the element.

## Edit a grid by hand

1. Select a grid.
2. Select **Edit grid** on its toolbar.
3. Change the grid on the **Grid** tab or the **Areas** tab.
4. Select **Done**.

Your changes apply at the screen size the canvas shows. The line under the panel's title names the screens they show on. Select the **i** button next to the title for help and a key to the marks on the page.

### Change columns, rows and gaps

On the **Grid** tab:

- Select **−** or **+** to remove or add a column or a row, or enter how many you want.
- Set **Column gap** and **Row gap** the same way, in pixels. You can also drag a gap on the page.
- Drag an item across cells to make it wider.

A gap can come from your theme and change with the screen size. A line under the buttons says so. A gap you set in pixels stays the same on every screen size.

If a word breaks because its column is too narrow, a line names the column, such as "Column 2 is too narrow for its words on small phones." Use fewer columns, or let the item span more of them.

In a free-layout section you can change the columns only. Adding a column keeps every item where it is.

When the columns are too narrow to drag across one at a time, the builder joins them into groups. A drag then covers whole groups.

### Name an area

1. Open the **Areas** tab.
2. Drag across the grid to select cells.
3. Enter a name, such as "header".
4. Select **Save name**.

The tab lists each area. Select an area's name to select its cells on the page. Select **Rename** to change the name; the items in the area move with it. Select **Delete** to remove the area; its items keep their place.

### On a tablet or phone

The controls open in a short panel at the bottom of the screen, so you can see the grid above it. Drag the handle up to see every control, or down to leave only the handle.

## Each screen size has its own values

A change applies to the screen size you pick in **Editing for**, such as **Every screen size** or **Tablets and wider**. The builder has two phone sizes: **Small phones** (320 to 575 pixels) and **Large phones** (576 to 767 pixels).

To see where your change shows, select **Messages** at the bottom of the builder. **This element** says it in words, such as "Changes show on tablets only".

> **Check your phone page:** A change at **Every screen size** also moves the phone arrangement you made yourself. The same goes for any other size with its own position. To leave phones as they are, pick **Tablets and wider** in **Editing for** before you move something.

Another size can have its own setting that hides your change. To change that size too:

1. Open **Styles › Position**. Each size with its own setting has a line, such as "On tablets: your own position".
2. Select the button on that line, such as **Edit for tablets**.
3. Make the change there.

### Elements that stay on the screen

An element that is pinned to the screen stays in place while visitors scroll. It has a **Pinned** button on its toolbar. Select the button to change the pin in **Styles › Position**.

A pinned element can pass over your text. **Messages** then shows a warning that quotes the text, such as "“See what we do” is covered". Select **Show on page** to see the spot, or **Change in Styles › Position** to move the pin. A pin also shows on phones.

## Warnings

The **Messages** button, at the right end of the bar under the page, shows how many warnings the page has. The builder warns you when:

- another element covers text
- an element sits outside its section
- a word breaks in the middle
- text over a picture is hard to read

To fix a warning:

1. Select **Messages**.
2. Find the warning under **This element** or **This page**. It names the screens it shows on, such as "On tablets and wider".
3. Select **Show on page**. The canvas changes to a size that shows the warning, and marks the elements.
4. Move or resize one of the elements, or make the text smaller.

The builder checks every screen size after each change. A gray tag says whether the canvas shows the warning at the moment: "Showing now" or "Not in this view". **Notices** lists news that is no warning, such as "You're editing the shared layout." or that your page was published. News pops up above the **Messages** button by itself, so you do not have to open the box. An error stays until you close it.

The page marks covered text too, with an orange dashed box and a **Covered** label. Select the label to select the element and read the warning.

### Layout warnings in Site Audit

Site Audit lists the same warnings for the whole page, for every screen size. When a tile such as "5 layout warnings" shows among the scores, select **See warnings** to open the list.

Each warning has a word that says how serious it is: "Problem", "Check" or "Note". Start with the Problems; they come first. Select **Show on page**, or a button such as **Show on tablets**, to see the elements.

## Ask your AI assistant

A connected AI assistant can place an element and keep the space it took, turn Free layout on or off for a section, and put an item in a cell by its column and row lines. Its changes show in the builder at once, and you can undo them. See [Connecting AI tools](../dashboard/connecting-ai-tools.md).

## If something goes wrong

- **The buttons are turned off.** You need permission to change the site's styles. Ask the owner of the workspace.
- **My change doesn't show on one screen size.** That size can have a setting of its own. **Styles › Position** names it. Switch to that size and make the change there.
- **An element covers my text.** In a free-layout section, open **Layer order** and select **Send backward**, or move the element to other cells.
- **I can't find a tool on the toolbar.** On a narrow screen, some tools move into the **⋯** menu at the end of the toolbar.

## Where to go next

- [Responsive design](responsive-design.md) explains each screen size.
- [Layouts and structure](layouts-and-structure.md) covers sections, columns and grids in the normal flow.
- [Styling elements](styling-elements.md) covers colors, spacing and size.
