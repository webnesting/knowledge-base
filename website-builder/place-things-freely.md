# Place things freely

**Last verified:** 2026-12-04 5:45pm

Put a picture, a box or a block of text exactly where you want it in a section, even on top of another one, and keep the page looking right on a phone. The builder gives you three ways to do it.

## Before you start

You need permission to change the site's styles. Without it, the **Free position**, **Free layout** and **Edit grid** buttons are turned off, and the reason shows when you point at one.

One drag, one resize or one button press is one **Undo** step.

## Choose a tool

| You want to | Use |
|---|---|
| Move one element to an exact place | **Free position** |
| Arrange every element in one section like a poster | **Free layout** |
| Change the columns and rows of a grid by hand | **Edit grid** |

## Move one element

1. Select the element.
2. Select **Free position** on its toolbar.
3. Drag the element where you want it. Or press an arrow key to move it 1 pixel, and hold Shift to move it 10 pixels.

The element snaps to the edges and centers of nearby elements and to your ruler guides. Hold Alt while you drag to move without snapping.

While you drag, a pink line joins the element to each element it lines up with. Numbers on short lines give the distance to the nearest element or to the edge of the box the element sits in. A small label just below the element shows its position in that box, such as "x 32 · y 140".

The button then reads **Free position ✓**. A note under the toolbar says which screen sizes the position covers, such as "**Free position** · On tablets and wider". Pick another screen size to give the element another position there. On a phone the toolbar has less room, so the button shows only its icon and the check mark. The actions you use less often move into the **⋯** menu.

Select **Free position** again to put the element back in the normal flow.

## Arrange a whole section

1. Select a section or a container.
2. Select **Free layout** on its toolbar.

The children of the section keep the place they have, so nothing jumps. A grid of cells shows while you drag. An outline marks the cells where the child lands, and a small label just below the child names them, such as "Columns 3 to 10 of 24 · row 8" or "Full width · row 2".

- To move a child, drag it. It lands in whole cells.
- To resize a child, drag a handle on its edge or corner. On a tablet or phone the handles are larger, so they are easy to drag with a finger.
- To overlap two children, let them share cells. Select **Bring forward** or **Send back** in the box under the toolbar to choose which one sits in front.

Select **Free layout** again to go back to the normal flow. The columns and rows the section had before come back.

An element you add to a free-layout section starts in the next free row at full width. Drag it where you want it.

### Search engines and screen readers

Search engines and screen readers read your page in the order of its content. When you move a child, the builder puts the content in the order you see, from top to bottom. The first thing a visitor sees is never last in the content.

## Phones

On a phone, a free-layout section stacks its children in one column for you. Select the section or anything in it, and the phone preview shows a switch at its top right: **Arranged for you | Your arrangement**. The filled side is the one the section uses now. Point at it to see what it means. Only sections and elements that use free placement get this. All other content keeps the normal phone layout.

To arrange a phone yourself, switch to a phone size and move a child. The switch then fills **Your arrangement**. To let the builder stack the children again, select **Arranged for you** on the switch, or **Use “Arranged for you”** in the box under the section's toolbar. One **Undo** brings your arrangement back.

An element with **Free position** returns to its place in the page on a phone, until you give it a phone position of its own. To do that, select a phone size and drag the element. While you edit any other size, the phone preview keeps it in its place in the page, and you cannot drag it freely there.

## Edit a grid by hand

1. Select a grid.
2. Select **Edit grid** on its toolbar.

The builder draws the column lines, the row lines, the gaps and any named areas on the page. You can add or remove columns and rows, set the gaps or drag one, drag an item across cells to make it wider, and drag over empty cells to name them as an area (for example "header"). In a free-layout section, a big column gap never makes the section wider than the page: the gaps stop growing when they fill the section.

On a tablet or phone, the Edit grid controls open in a panel at the bottom of the screen. On a phone the panel opens small, with the column and row counts and Done. Drag its handle up to see the gaps and the area name, or down to see more of the grid.

In a free-layout section you can change the columns only. Adding a column keeps every child where it is.

## Each screen size has its own values

A change applies to the screen size you have selected, such as "On every screen" or "On tablets and wider". The builder also makes it on the wider sizes it covers, so a change always shows.

A size can have its own setting that hides your change. The box under the toolbar then says so, for example "On tablets only: a different position", with a button such as **Edit for tablet**. Select the button to switch to that size, then make the change there.

An element that the Styles panel pinned to the screen shows "Pinned: stays in place while visitors scroll" in that box. To change it, select **Change in Styles › Position**.

## Warnings

The box under the toolbar warns you when text is covered by another element, when an element sits outside its section, and when text over a picture is hard to read. Each warning names the screens it shows on, such as "On tablets and wider"; point at those words to see the exact widths. A warning that does not show at the screen size you have open says "Not on this screen". Select **Show** to outline both elements in orange for a moment.

Site Audit lists the same warnings for the whole page. When the page has any, a "Layout · 2 issues" line sits above the scores; select it to jump to them. Select **Show on page** on a warning to see the elements on the page.

The page also marks covered text while you work. An orange dashed box goes around the text and the element over it, with a **!** at its corner. Select the **!** to select the element and read the warning. An element pinned to the screen, one that stays in place while visitors scroll, gets a pin at its corner. Change that in the Styler.

## Ask your AI assistant

A connected AI assistant can place an element, turn Free layout on or off for a section, and put a child in a cell by its column and row lines. Its changes show in the builder at once, and you can undo them. See [Connecting AI tools](../dashboard/connecting-ai-tools.md).

## If something goes wrong

- **The buttons are turned off.** You need permission to change the site's styles. Ask the owner of the workspace.
- **My change does not show on a phone.** A phone size can have its own setting. Select the phone size and make the change there.
- **My change does not show on one screen size.** The box under the toolbar names the size that overrides it. Switch to that size.
- **An element covers my text.** Select **Send back** on that element, or move it to other cells.

## Where to go next

- [Responsive design](responsive-design.md) explains each screen size.
- [Layouts and structure](layouts-and-structure.md) covers sections, columns and grids in the normal flow.
- [Styling elements](styling-elements.md) covers colors, spacing and size.
