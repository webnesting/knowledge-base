# Styling elements

**Last verified:** 2026-12-23 11:58am

Every element on your page -- text, images, buttons, sections -- can be customized to look exactly the way you want. This guide walks you through the styling tools in WebNesting's Website Builder.

---

## What is the Styles panel?

The **Styles** panel is the **Styles** panel, opened from the icon rail on the right side of the builder. It controls how things look -- colors, spacing, size, shadows, and more.

The top of the **Styles** panel has two tabs. Both change the same styles, so you can switch between them at any time:

- **Visual** -- every setting, in sections you can expand, such as Typography, Spacing, Border and Motion. The settings most people need also have one-tap choices from your theme. You do not need to know CSS. See [Choices From Your Theme](#choices-from-your-theme).
- **CSS** -- the element's CSS, as rules you can type in. It takes any CSS. See [The CSS Tab: Any CSS for One Element](#the-css-tab-any-css-for-one-element).

A style you set in one tab shows in the other. In a website's builder, the **Site stylesheet** button (the page icon) beside the tabs holds your own CSS for the whole site, a layout or a page. See [Your Own CSS](#your-own-css).

---

## How to open the Styles panel

1. Open your page in the builder.
2. Click on any element on your page (a heading, image, section, button, etc.).
3. Click **Styles** in the panel rail on the right.
4. The **Styles** panel opens on **Visual** the first time. After that, it opens on the tab you used last.
5. Click a section's name, like Spacing, Layout or Position, to open or close it. The **Styles** panel remembers which sections you keep open or closed, on every page and every element, until you change them.

![The Styles panel open for a selected heading, with a ring on the Visual and CSS tabs above the Effects, Layout and Position sections](../images/website-builder/styler-panel.png)

---

## Choices from your theme

On the **Visual** tab, the settings most people need have a row of one-tap choices above them. Each choice comes from your theme, so your pages stay consistent. When you change your theme, the elements you styled with these choices change with it.

1. Select an element, then open **Styles**.
2. Find the setting, for example **Font Size** in **Typography**.
3. Click a choice, for example **Large**. The page changes at once.
4. To take a choice away, click it again.

To set an exact value instead, use the setting under the choices.

![The Typography section with a ring on the Font Size row: the Small, Normal, Large and XL choices, with the menu arrow and an exact size box below](../images/website-builder/styling-elements-theme-choices.png)

Where the choices are:

- **Typography**: **Font Family** (**Body font** or **Heading font**), **Font Size** (from **Small** to **XL**, with more sizes in the menu at the end of the row) and **Color** (your theme's brand colors and [extra colors](../dashboard/themes-and-customization.md#extra-colors), each by its name, then its page and text colors). For the weight, use the **Font Weight** buttons.
- **Background**: **Color**, with the same colors from your theme. If the element has a photo behind it, **Overlay** under the layers puts a dark tint over the photo, so light text on top is easier to read. Click **Add overlay**, then pick **Light**, **Medium** or **Strong**. If your text is dark, click **Make the words light**: the text stays light in dark mode too. On a section or a box, this sets **Theme color** to **Dark** in **Settings**, so the small labels, buttons and links inside turn light with the text. To go back, clear **Theme color**. On one screen size, or on a single text, only the plain text turns light, and the panel says so. **Remove overlay** takes the tint away.
- **Spacing**: **Space inside** (the room between the element's edge and its content) and **Space around** (the room between the element and its neighbors), above the spacing diagram. Each sets all four sides. The numbers are the steps of your theme's spacing scale, from **0** (none) to **10**. The line under the row says the step's size, for example "Step 4 of 10 · 22px". Steps 6 to 10 are in the menu at the end of the row.
- **Border**: **Corners** has **None**, **Subtle**, **Rounded**, **Extra round** or **Pill**.
- **Box Shadow**: **None**, **Soft**, **Medium** or **Strong**.
- **Transition**: **Hover lift**, at the top of the section. **On** makes the element move up a little and get a shadow when the pointer is over it.

On a **Spacer**, **Height** has steps 1 to 10 of your theme's spacing scale.

The choices show in a website's builder. The email builder has none, because many email apps cannot show theme values.

### What the choices show

- A choice with a solid outline is the value set here.
- A choice with a dashed outline is a value set somewhere else that applies here too: on the **Default** look while you style **Hover**, **Focus** or **Pressed**, or at another screen size.
- No choice is lit when the value is not one of the choices, for example a size you typed. The setting under the row shows the value. The choices do not change it until you pick one.

**Space inside**, **Space around** and **Hover lift** also have a label next to their name:

- **Theme default** -- nothing is set here. The element looks the way your theme makes it.
- **Same as Default** -- on the **Hover**, **Focus** or **Pressed** look, nothing is set for that look, so it uses the **Default** look's choice.
- **From** and a screen size, such as **From Base** (Base means all screen sizes) -- the value is set for another screen size and applies at the size you are viewing too.
- **Custom** -- the value is not one of the choices, for example spacing that is different on each side. It is kept as written. Pick a choice to replace it.

When a setting shows a value from your theme, it says so. For example, a size picked from the choices is named "Large text" with "from your theme" after it, a shadow reads "Soft shadow · from your theme", and the spacing diagram shows the step number.

**Hover lift** is set on the **Default** look, so it plays when the pointer moves over the element and back out. On the **Hover** look the setting is shown but cannot be changed: click **Default** to change it.

> **Tip:** With nothing selected, Styles shows the page itself. See [The Whole Page](#the-whole-page). To style one element, click directly on it.

---

## The whole page

The page itself has settings and styles, like any element. Use them for the page's background, its text color and anything else you want on the whole page.

1. Open your page in the builder.
2. Click an empty spot on the page, or press **Escape**. Settings shows **Page**. A blue line just inside the edge outlines the page, and its name shows at the top.
3. Pick where the change applies with **Applies to** at the top of the panel.
4. Set the **Background** or the **Text color** in **Settings**, or open **Styles** for every other setting.

**Applies to** has three choices. The line under it says how far a change reaches.

- **This page** changes only the page you are editing.
- **This layout** changes every page that uses this page's layout. A page with a layout of its own does not show this choice.
- **Every page** changes every page of your site.

The switch starts on the choice that matches **Page**, **Layout** or **Unlocked** at the top of the builder. In Styles, the bar at the bottom names the place too, for example "body (This page)".

When two places set the same thing, this page wins over the layout, and the layout wins over every page. A setting for one page still applies after you rename the page or its layout.

### The page background

Many themes give the page a background of their own: a soft glow at the top, a pattern or a paper texture. It runs behind every section, from the top of the page to the bottom. A section with its own background shows on top of it.

**Background** in the page's **Settings** has two parts:

- **Color.** Leave it empty to keep the theme's page color. Pick a color from your theme to follow light and dark mode.
- **Images and gradients.** **Default** keeps what the theme or a wider choice gives, and the line under it says which. **None** shows only the color. **Custom** lets you add your own layers: a picture from your media, a gradient or a glow. Each layer has the same controls as in **Styles**, and the top layer shows over the ones under it.

Your layers take the place of the theme's for the choice in **Applies to**. To use the theme's background again, click **Reset background to default**.

If this page or its layout sets its own background, a note says so when you edit **Every page**. A change there then shows on your other pages, but not on this one.

### Behind the page

**Behind the page** is the area around your page. Its color shows only when **Styles** gives the page a width or space around it. To select it, open **Layers** and click **Behind the page** at the top. Its settings are:

- **Color around the page**.
- **Scroll smoothly to a section**, for a link that jumps to a section on the same page. It is on by default. A visitor who asked their device for less motion always jumps straight there.
- **Space above a linked section**, in pixels, so a bar that sticks to the top of the screen does not cover the section.

In Layers, **Page** sits inside **Behind the page**, and your page's blocks sit inside **Page**. You cannot move, copy or delete these two rows. On the page, the one you picked has the blue outline and its name, with no move, copy or delete buttons.

To reach them from the page, hold **Shift** and click a block. Each Shift-click selects the next element out. After the outermost block comes **Page**, then **Behind the page**. You can also right-click and pick **Select parent**, or press the left arrow, to climb the same way.

Two notes show under **Applies to** when they apply:

- A text size set on **Behind the page** changes the size of all text on your site, and text stops growing with the screen.
- A color you type stays the same in dark mode. Pick a color from your theme to follow light and dark mode.

---

## Placing an element freely

An element normally sits in the flow of its section. Free position puts it exactly where you want it.

1. Select the element. Save the page first if the element is new.
2. Click Free position on its toolbar. The button turns on.
3. Drag the element, or press an arrow key to move it 1 px. Hold Shift to move it 10 px.

While you drag, the element snaps to the edges and centers of nearby elements and to your ruler guides. Hold Alt to move without snapping. Press Esc to cancel the drag. A drag under 4 px counts as a click and only selects the element. One drag is one Undo.

**Messages** says which screen sizes the position applies to. Click Free position again to put the element back in the flow.

To free every child of a section at once, select the section and click the grid button (**Lay out on a grid**) on its toolbar. Each child keeps the place it has now, and the grid editor opens. To go back to the normal flow, click the grid button and then **Back to normal flow**. [Place things freely](place-things-freely.md) covers phones, overlap and AI assistants.

### Moving and sizing the items of a Free layout section

1. Drag an item to move it. It moves by whole cells, and the cell grid shows while you drag.
2. Drag a handle on an edge or a corner to make the item bigger or smaller, by whole cells.
3. To put one item over another, drag it onto the other. Then click **Layer order** on the toolbar and click **Bring forward** or **Send backward**.

Each move, resize or stack change is one Undo. The page's reading order follows what you see, top to bottom, so search engines and screen readers read the items in that order.

**Messages** names the screen sizes a change applies to.

On a phone, the section stacks its items for you, and the phone view shows "Arranged for you". After you move an item there, it shows "Your arrangement". To stack the items for you again, click **Use “Arranged for you”** in **Styles › Position**.

Both buttons stay off for a person who cannot edit site styles, and while the language lock is on.

### Editing a grid on the canvas

1. Select a grid, then click Edit grid on its toolbar. The canvas numbers each column and row, and draws the lines, the gaps and any named areas.
2. In the Edit grid box, press + or - to add or remove a column or a row. Type a length in a gap field, or drag a gap on the canvas.
3. Point at a gap to show its round handle. Drag the handle to resize the two columns or rows beside it.
4. Drag a child across cells to make it span them.
5. Drag over empty cells to select them. Type a name such as header under Name this area, and click Save name.
6. Click Done.

Under the box's title, a line names the screen sizes the change applies to. The Styles panel shows each change as the usual grid values, and one edit is one Undo. On a Free layout section the columns are equal and the rows grow with their content, so Rows and Name this area stay off. Adding a column there keeps every item in place.

---

## Fine-tuning values with your keyboard

Every number and text box in the **Styles** panel works like a design tool.

- **Type a value.** The page shows it after a short pause, so you see the result without it flickering on every key.
- **Press Enter** to apply the value. If the box is inside a small editor (like a spacing value), the editor stays open. Then press Tab to go on to the next setting, or Shift+Tab to go back to the one before. This works in every browser, Safari too. The up and down arrows still nudge the number after Enter.
- **Press Esc** to go back to the value you started with. You stay in the box, so you can type again. In a small editor, press Esc once to undo your typing and a second time to close the editor.
- **Press the up or down arrow** to nudge a number by one step (for example 1px, or 0.1 for rem).
- **Hold Shift** with the arrows for bigger steps (ten times as big), or **hold Alt** (Option on a Mac) for smaller steps (a tenth of a step).
- **Scroll with the mouse wheel** over a box you are typing in to nudge it the same way. Hold Shift for bigger steps.
- **Drag** a spacing value in the Spacing diagram, or a margin or padding handle on the page, to change it with your mouse. On a touch screen, hold the handle on the page for a moment, then drag. With the keyboard, use the boxes in the panel. Hold Shift or Alt while you drag for bigger or finer steps. Press Esc while you drag to cancel.

Each change is one step in your undo history. Press **Cmd+Z** (Ctrl+Z on Windows) once to undo the whole change, however you made it.

> **Tip:** Hover over the **?** next to a length or number setting to see these keys as a reminder.

> **Working with a teammate?** Esc only takes back your own change. If a teammate changes something while you type, their change stays.

---

## States: Hover, focus and pressed

An element can look different while a visitor points at it, while it has focus, or while it is clicked. A button can turn darker on hover, or a form field can get a colored ring while someone types in it.

1. Select the element, then open **Styles**.
2. At the top of **Visual**, click **Hover**. The page shows the element as it looks on hover, so you do not have to move your mouse over it.
3. Change any style, such as a color, a shadow or a border. The change applies only on hover.
4. Click **Default** to go back to the usual look.

![The four looks at the top of the Styles panel, ringed, with Hover lit](../images/website-builder/styling-elements-states.png)

The four looks:

- **Default** — how it looks most of the time.
- **Hover** — while the pointer is over it.
- **Focus** — while it has focus: a field someone types in, or a link or button reached with the keyboard.
- **Pressed** — while it is clicked or tapped.

While a look other than **Default** is on, a line under the element's toolbar reads, for example, "Showing the Hover look". It tells you the page shows a look you picked, not a change to the page. It goes when you click **Default** or select another element.

A dot on a look means it already has styles. When you select another element, the **Styles** panel goes back to **Default**. When you change the screen size, it stays on the look you picked, so you can style a hover look for phones only.

A change to spacing, size, display or text size can move the rest of the page when the look changes. The **Styles** panel says so under those settings: "Changes the layout on hover — the page can jump."

While a look other than **Default** is on, two shortcuts show under the row:

- **Choose how it animates** goes back to **Default** and opens **Transition**. Set the animation there, so the change animates both in and out. See [Animating a Change (Transition)](#animating-a-change-transition).
- **Focus ring** (on **Focus**) opens **Outline**, the usual way to show where keyboard focus is.

**More states.** In the bar under the page, the menu at the right of the element's own chip has more looks, such as **:focus-visible** (focus from the keyboard only), **:focus-within** (something inside has focus) or **:visited**. Picking one adds it as a fifth look in the row. The same menu on a parent chip styles this element while the parent is hovered: for example, a card's button changes when the visitor points anywhere on the card.

The **CSS** tab shows each look as its own block, such as the element's rule with `:hover`.

---

## Colors

You can change the background color and text color of most elements.

### Changing a background color

1. Select the element you want to change.
2. In the **Styles** panel, find the **Background** section and its **Color** field.
3. Click the color swatch (the small colored square).
4. A color picker will appear. Choose your color by clicking in the color area, or type in a specific color code.
5. The change appears instantly on your page.

### Changing text color

1. Select the text element.
2. In the **Styles** panel, find the **Typography** section.
3. Click the color swatch next to **Color**.
4. Pick your color from the color picker.

### Using your theme's colors

Next to each color swatch is a **Theme color** menu. It lists the colors your theme already has, each with a plain name such as **Primary color**, **Page background** or **Text on primary-color buttons**. The names sit in groups: **Main colors**, **Made from your main colors**, **Messages** and **Grays and neutrals**. Type in the search box to find one.

Pick a theme color instead of a color code. When you change the theme's colors later, every element that uses a theme color changes with it. A color a theme adds later shows up in the menu on its own.

### Color contrast

When choosing text colors, make sure your text is easy to read against its background. Dark text on a light background or light text on a dark background works best. Avoid putting light gray text on a white background, for example -- your visitors will struggle to read it.

> **Tip:** If your text seems hard to read, try increasing the contrast. Use very dark colors (close to black) on light backgrounds, or very light colors (close to white) on dark backgrounds.

---

## Backgrounds

An element's background can hold several images, gradients and colors, stacked on top of each other. In the **Styles** panel's **Background** section, they are the rows of the **Layers** list. The first layer is drawn on top. The **Color** field below the list paints under every layer.

### Adding a background image

1. Select the element.
2. In the **Background** section, click **Add a layer** and choose **Image**.
3. Click the Media button beside **File** to choose an image from **Files**, or paste an image's web address into **File**.
4. The image covers the element, once, from its center. Change that with **Size**, **Position** and **Repeat**.

A private file from Media cannot be used, because your visitors could not see it. Make it public in Media, then pick it again.

Once the layer has a file, a **Describe this picture** box shows under it. Type a short description, such as "Friends at a long table". People who use a screen reader hear these words. Leave the box empty if the picture only adds looks.

A picture from **Files** loads a smaller copy on a phone or other small screen, so the page opens faster. WebNesting makes the smaller copies when you save or publish.

### Adding a gradient

1. Click **Add a layer** and choose **Gradient**. It starts with your theme's primary and secondary colors.
2. Under **Kind**, choose **Linear** (a straight blend), **Radial** (rings out from a center) or **Conic** (a sweep around a center).
3. Under **Pattern**, choose **Repeat** to repeat the colors as stripes or rings.
4. Click a color's circle on the strip to pick it. Change its **Color**, drag it along the strip, or press the left and right arrow keys to move it.
5. Use **Add a color**, **Remove color** and **Reverse** to change the list of colors.

For a linear gradient, turn the **Direction** dial, or type the angle beside it. With the dial selected, the arrow keys turn it one degree at a time, and Shift jumps to the next 15 degrees. A conic gradient has a **Start** dial. A radial gradient has a **Shape** (circle or ellipse) and a **Size** (how far it reaches). Radial and conic gradients have a **Center**.

### Adding a color layer

Choose **Color** under **Add a layer**. A color layer covers every layer below it, so use a see-through color to tint an image under it.

![The Background section with a ring on the Add a layer button and its menu open, showing Gradient, Image and Color](../images/website-builder/styling-elements-background-layers.png)

### Layer options

Each image or gradient layer has its own settings:

- **Size** -- **Auto**, **Cover** (fill the element), **Contain** (show all of it), or a size you type, such as `200px` or `50% auto`.
- **Position** -- Drag the dot in the square pad, or pick one of the nine spots beside it, such as **Top right**.
- **Repeat** -- **Repeat**, **Across**, **Down** or **Once**.

Under **More layer options**:

- **Scrolling** -- **Scroll** moves with the element, **Fixed** stays still while the page scrolls, and **Local** scrolls with the element's own content.
- **Starts at** and **Painted to** -- Whether the layer starts at, and is painted up to, the element's **Border**, **Padding** or **Content**. **Painted to: Text** shows the layer only through the element's text.
- **Blend** -- How the layer mixes with the layers below it, such as **Multiply** or **Screen**.

### Working with several layers

The layer rows work like the shadow rows (see [Working With Several Shadows](#working-with-several-shadows)): drag a row to change the order, or use **Move up** and **Move down** in its **⋮** menu. Click the eye icon to hide a layer without removing it. Use **Duplicate** and **Remove** in the **⋮** menu. Each change is one step, so one **Undo** puts it back.

A layer written by hand in a form the settings cannot show says **Custom**. It is kept exactly as written, and you can edit its text.

---

## Text and fonts

Select a text element and open the **Typography** section in the **Styles** panel. It holds the font, size, weight, spacing and decoration of the text.

### Choosing fonts

**Font Family** is a list of fonts. A visitor's device shows the first font in the list that it has, so put the font you want first and the fallbacks after it.

1. Click **Add a font**.
2. Pick a font from the menu. **Your theme** lists your theme's fonts, **Safe on every device** lists fonts that nearly every computer and phone has, and **Last resort** lists kinds of font, such as **Any serif font**. To use a font by its name, pick **A font name you type**.
3. Drag a row by its grip to change the order, or use the row's **⋮** menu to **Move up**, **Move down** or **Remove** it.

Keep a **Last resort** kind at the end of the list, so a device without your fonts still shows the right kind of letters.

A theme font, such as **Heading font**, follows your theme: when you change the theme's fonts, the text changes with it. To add a new font to your site, click **Add a font to your theme** under a theme font. It opens the **Fonts** tab of your theme in a new tab. A font you type by name shows only if your site loads it.

### Size, weight and line height

- **Font Size** and **Letter Spacing** have a slider and a box for an exact value.
- **Font Weight** has a button for each common weight, from 300 (light) to 700 (bold). The arrow beside the buttons has the rest.
- **Line Height** is the space each line of text takes. Type a plain number, such as 1.5, and the unit shows "–". A plain number grows with the text size, so it is usually the best choice. You can also pick px, em or rem from the unit menu.

### Capitals and decoration

- **Text Transform** changes the capitals: **Aa** capitalizes each word, **AA** makes all capitals and **aa** makes all small letters.
- **Text Decoration** draws a line **Under**, **Over** or through (**Strike**) the text. Set the line's **Thickness**, **Style** (such as solid, dashed or wavy) and **Color**. For an underline, **Gap below the text** moves the line away from the letters.

### Limiting lines

**Limit Lines** cuts the text after a number of lines and ends it with "…". Use it for card text or summaries that must stay the same height. Clear the value to show all of the text again.

### Line breaks

**Line breaks** sets how lines of text break. **Normal** breaks wherever the text runs out of room. **Even** makes the lines about the same length, which suits a heading. **No orphan** avoids a single word alone on the last line. The arrow at the end of the row adds **One line, never wrap** and **Stable while you type**.

### More text options

Less-used settings are under **More text options** at the end of the section. They include how the text wraps (**White Space**, **Word Break**, **Overflow Wrap** and **Hyphens**), **Vertical Align**, **Font Variant** (small capitals), **Direction** (left to right or right to left) and **Writing Mode** (across or down). When one of them is set, the row starts open. When the row is closed, it says how many are set.

---

## Contain to width, form fields, list and content

**Contain to width** lets the blocks inside an element change with the element's own width, not the screen's. Set **Children follow its size** to **Width**, and give it a **Name** if more than one container is nested. Then write an `@container` rule in the **Site stylesheet**.

**Form fields** sets the **Tick and slider color** (checkboxes, radio buttons, sliders), the **Typing cursor color**, the **Look** (**Browser** or **Plain**) and **Visitor can resize**.

In **List**, pick the **Marker**, whether it sits **Outside** or **Inside**, and a **Marker image** from your **Media**.

To style a part added before or after a block, pick **::before** or **::after** in the selector bar at the bottom of the builder. A **Content** section then shows at the top of **Styles**. Choose **Text**, an opening or closing quote mark, **1.** for a counting number, or **Empty**, and set the **Quote marks** if you use quotes.

**Float** and **Clear** are in **Position**. **Width and height count** is in **Sizing**. **Blends inside** is in **Filter & Blend**. **Touch gestures** is in **Visibility**.

---

## Spacing

Spacing controls how much room an element has around and inside it. Think of it like the breathing room around your furniture in a room.

### Two types of spacing

- **Padding** is the space *inside* an element, between its edge and its content. Imagine the cushioning inside a picture frame -- it pushes the content away from the border.
- **Margin** is the space *outside* an element, between it and the things around it. Imagine the gap between two picture frames hanging on a wall.

### How to adjust spacing

1. Select the element you want to adjust.
2. In the **Styles** panel, find the **Spacing** section.
3. You will see a visual box diagram. The outer box represents the margin, and the inner box represents the padding.
4. Click on any value in the diagram (top, right, bottom, or left).
5. A small editor will appear where you can type a number, drag a slider, or choose a preset value.

![The Spacing section with a ring on the Space inside and Space around rows, each with the steps 0 to 5 and a menu arrow, above the margin and padding diagram](../images/website-builder/styling-elements-spacing-diagram.png)

### Quick preset values

When you click a spacing value, a small editor opens with a slider, a number box and preset buttons: 0px, 4px, 8px, 16px, 24px and 32px. For a margin there is also **auto**. These let you quickly set common spacing amounts without typing.

![The small spacing editor with a slider, a number box and preset buttons from 0px to 32px and auto, with 0px and 32px ringed](../images/website-builder/styling-elements-spacing-presets.png)

> **Tip:** Start with even, consistent spacing. Using the same spacing values throughout your page (like 16 for small gaps and 32 for large gaps) creates a clean, professional look.

---

## Size

Size controls how wide and tall an element is.

### Width and height

1. Select the element.
2. In the **Styles** panel, open the **Sizing** section. It has **Width** and **Height**, with **Min** and **Max** limits for each.
3. Type a number or drag the slider to set the size.
4. Choose your unit from the **Unit** button next to the number.

![The Sizing section with the Width Unit button ringed and its menu open, showing %, px, rem, em, vw and dvw](../images/website-builder/styling-elements-size-units.png)

### Understanding units

- **Pixels (px)** -- An exact, fixed size. Use pixels when you want something to be a specific size no matter what. For example, "200px" will always be 200 pixels wide.
- **Percent (%)** -- A size relative to the parent container. If you set something to "50%", it will take up half of its parent's width. Great for flexible, responsive layouts.
- **rem** and **em**: a size that grows with the text size. **rem** follows the page's base text size. **em** follows the text size of the element itself.
- **vw** and **dvw**: a share of the screen's width. **100vw** is the full width of the screen.
- **Auto**: the browser picks the size from the content. This is often the default and works well in most cases. Pick it with the **Keyword values** button next to the unit.

### When to use each unit

| Unit | Best For | Example |
|------|----------|---------|
| Pixels (px) | Icons, specific image sizes, exact spacing | A logo that should always be 150px wide |
| Percent (%) | Flexible layouts, columns, responsive elements | A sidebar that should always be 30% of the page width |
| Auto | Letting content determine the size naturally | A text block that grows with the amount of text |

> **Tip:** When in doubt, leave width and height on "auto." Elements usually size themselves correctly based on their content.

---

## Borders

The **Border** section of the **Styles** panel has two settings: **Line** and **Corners**.

**Line** draws a line around the element. Set its **Width**, its **Style** (**Solid**, **Dashed** or **Dotted**, with more styles behind the arrow) and its **Color**. If you set a width or a color first, the line is solid, so you see it at once.

- Choose **All sides** to set the line on all four sides together.
- Choose **Top**, **Right**, **Bottom** or **Left** to set that side on its own. For example, give a card a thicker line at the top.
- When the sides are not all the same, **All sides** shows **Mixed** and says "The sides differ. A change here sets all four." A change there sets all four sides to the new value.

**Corners** makes the corners round. Drag the slider or type a number to round all four corners the same. To set each corner on its own, select the link button. Four boxes then appear, each where its corner is: top left, top right, bottom left and bottom right. Select the link button again to round all four corners the same as the top left one.

If you wrote a border yourself in the **CSS** tab, such as `border: 2px dashed red`, the **Line** setting shows its width, style and color, and you can change them there. A border that the **Styles** panel cannot show as settings (for example, one that uses a CSS variable for the whole line) shows as **Custom**, with the CSS you wrote. The **Styles** panel keeps it as you wrote it.

### Outline

The **Outline** section draws a line outside the element's border. An outline takes up no space, so the content around it does not move. Its **Line** has the same **Width**, **Style** and **Color** as a border, and one more style, **Auto**, the browser's own focus style. **Gap from the edge** sets the space between the outline and the element. A negative number puts the outline inside the element.

---

## Effects

Effects change how an element looks without changing its content: how see-through it is, filters such as blur, and a shape to cut it to. They are in three sections of the **Styles** panel: **Visibility**, **Filter & Blend** and **Clip & Mask**.

### Opacity

**Opacity**, in the **Visibility** section, makes an element see-through. Drag the slider or type a number: 1 is solid and 0 is invisible. With the slider selected, the arrow keys change it in small steps.

### Filters

**Filters, in order**, in the **Filter & Blend** section, changes how the element looks, like a photo filter.

1. Select the element, for example an image.
2. Click **Add a filter** and choose one: **Blur**, **Brightness**, **Contrast**, **Saturate**, **Grayscale**, **Sepia**, **Hue rotate**, **Invert**, **Opacity** or **Drop shadow**.
3. Drag the filter's slider or type its amount.
4. Add more filters the same way.

The filters apply from the top row down, so the order changes the result. The rows work like the shadow rows (see [Working With Several Shadows](#working-with-several-shadows)): drag a row, or use **Move up** and **Move down** in its **⋮** menu. Click the eye icon to hide a filter without removing it.

A **Drop shadow** filter follows the element's shape, such as the outline of a logo with a see-through background. **Other filter CSS, like url()** lets you type a filter yourself. A filter the settings cannot show says **Custom** and is kept exactly as written.

### Frosted Glass (behind it)

**Behind it**, below the filters, filters what shows through the element, not the element itself. Use it for frosted glass:

1. Put a card or box over a photo, for example in a section with a background image.
2. Give the card a see-through background color.
3. Under **Behind it**, click **Add a filter** and choose **Blur**.

The photo behind the card is now blurred, and the card's own text stays sharp. Behind it shows only through a see-through background.

### Cutting to a shape

**Clip to a shape**, in the **Clip & Mask** section, cuts the element to a shape. Pick a tile: **None**, **Inset**, **Circle**, **Ellipse**, **Triangle**, **Diamond**, **Arrow**, **Hexagon** or **Custom**. Each tile shows its shape.

- **Inset** cuts in from each side. Set how far from the top, right, bottom and left, and **Round** to round the cut corners.
- **Circle** has a **Size**, and **Ellipse** a **Width** and a **Height**. Pick the shape's center on the nine-point grid.
- **Triangle**, **Diamond**, **Arrow** and **Hexagon** list their points. Change a point's across and down numbers to make your own shape.
- **Custom** lets you type the shape yourself.

To cut a picture into a circle, give it the same width and height, then pick **Circle**. With the tiles selected, the arrow keys move between them and Enter picks one.

### Masks

**Mask**, below **Clip to a shape**, hides parts of the element. Where the mask is solid, the element shows. Where it is clear, the element is hidden. Click **Add a mask** and choose:

- **Gradient fade** fades the element out at the bottom. Change the gradient as in [Adding a Gradient](#adding-a-gradient).
- **Image** uses a picture from **Files** as the mask, for example a logo shape.

Masks have **Size**, **Position** and **Repeat**, like background layers.

---

## Motion

Motion moves, turns and scales an element, animates a change such as a hover, and plays animations. It is in three sections of the **Styles** panel: **Transform**, **Transition** and **Motion**.

![The Motion section of the Styles panel with a ring on the Add motion button, above the Keep it moving menu](../images/website-builder/styling-elements-motion.png)

### Moving, turning and scaling (transform)

**Steps, in order**, in the **Transform** section, moves, turns, scales or skews the element.

1. Select the element, for example a card.
2. Click **Add a transform** and choose a step. **Flat** has **Move**, **Scale**, **Rotate** and **Skew**. **3D** has **Perspective**, **Move in depth**, **Tilt forward** and **Turn sideways**.
3. Set the step: drag the pad or type **X** and **Y** for **Move**, turn the dial or type the degrees for **Rotate**, or drag the slider for **Scale**.
4. Add more steps the same way.

Each step starts where the one above it ends, so the order changes the result. A card that turns, then moves, moves along its turned direction. A card that moves, then turns, moves straight across. Reorder the steps like the shadow rows (see [Working With Several Shadows](#working-with-several-shadows)): drag a row, or use **Move up** and **Move down** in its **⋮** menu. Click the eye icon to hide a step. **Another function, typed in CSS** lets you type a step yourself, and a step the settings cannot show says **Custom** and is kept as written.

For a 3D look, add **Perspective** first: the steps after it are seen from that far away.

### The turn point

**Turns around** sets the point the element turns and scales around. Pick one of the nine points on the grid, such as the top left corner, or type how far across (**X**) and down (**Y**). Until you pick one, the element turns around its center. With the grid selected, the arrow keys move between the points and Enter picks one.

### Move, turn and scale on their own

Open **Move, turn and scale on their own** at the end of the **Transform** section for three more settings: **Move**, **Turn** and **Scale**. They add to the steps above, and each one is easy to animate by itself. **3D view from** sets where a 3D element is seen from, and its **Depth** sets how deep its 3D steps look.

### Animating a change (transition)

**Animate changes**, in the **Transition** section, makes a change happen smoothly instead of at once. For example, a button can lift slowly when a visitor points at it:

1. Select the button.
2. At the top of the **Styles** panel, click **Hover**, then add a **Move** step in **Transform** with **Y** set to -4.
3. Click **Default** (or **Choose how it animates**, which goes back to Default and opens **Transition**).
4. In **Transition**, click **Animate a change**.
5. Under **Animate**, choose **Transform**. **Everything that changes** animates every change.
6. Under **Takes**, pick one of your theme's speeds or type a time, such as 0.2 (seconds).
7. Under **Curve**, choose how it moves, such as **Ease out · slows at the end**.

**Delay** waits before the change starts. Add more rows to animate more than one change.

### Playing an animation

The **Motion** section holds every effect on the element, such as a fade-in, one row each.

1. Select the element, for example a heading.
2. Click **Add motion**.
3. Under **Effect**, choose an animation. **Your keyframes** lists the animations you made for your site, and **Built in** lists the ones every site has.
4. Under **When it plays**, choose **Always**, **When it scrolls into view** or **On hover**.
5. For **Always** and **On hover**, set **Takes**, **Curve** and **Delay** as for a change. Under **Plays**, choose **Once**, **Twice** or **Forever**, or type a number.

**More ways it plays** has the rest. **Direction** plays it **Forward**, **Backward**, **Back and forth**, or **Back and forth, starting backward**. **Look** sets how the element looks before and after it plays: for a fade-in, **First look before, end look after** keeps it hidden until it starts and shown after it ends. **State** pauses it. For the scroll and hover effects, see [Animations and interactions](animations-and-interactions.md).

> **Tip:** A visitor who asks their device for less motion sees no animations and no animated changes: each one jumps to its end at once.

---

## Shadows

Shadows add depth to your elements, making them look like they are lifted off the page. This is great for cards, buttons, and images.

### Adding a shadow

1. Select the element.
2. In the **Styles** panel, find the **Box Shadow** section (or **Text Shadow** for the shadow behind text).
3. Click **Add Box Shadow**. The new shadow appears as a row in the list, and its settings open below the list.
4. Adjust the shadow settings:
   - **The square pad** -- Drag the dot to move the shadow. You can also click the pad and use the arrow keys; hold Shift to move 10 at a time.
   - **X** and **Y** -- How far the shadow moves left or right, and up or down.
   - **Blur** -- How soft or sharp the shadow edges are. Higher blur makes a softer shadow.
   - **Spread** -- How large the shadow is overall.
   - **Side** -- **Outset** puts the shadow outside the element; **Inset** puts it inside.
   - **Color** -- The color of the shadow (usually a semi-transparent black or gray).

### Working with several shadows

An element can have several shadows. Each one is a row in the list, with a small picture of the shadow and a short description.

- **Edit a shadow:** click its row. Its settings open below the list.
- **Change the order:** drag a row by its handle (the dots on the left). Or open the row's **⋮** menu and choose **Move up** or **Move down**. The first shadow in the list is drawn on top.
- **Hide a shadow:** click the eye icon. The shadow stays in the list but is not drawn. Click the eye again to show it. A hidden shadow is kept when you save and publish.
- **Copy a shadow:** open the row's **⋮** menu and choose **Duplicate**. The copy appears below the original.
- **Remove a shadow:** open the row's **⋮** menu and choose **Remove**.

Each of these changes is one step, so one **Undo** puts it back.

If a shadow was written by hand in a form the settings cannot show (for example, sizes in `rem`), its row says **Custom**. Click the row to edit its text directly. It is kept exactly as written.

### Shadow tips

- A subtle shadow (small offset, moderate blur, light color) looks professional. Try something like X: 0, Y: 2, Blur: 8 for a gentle lift effect.
- Avoid very dark or very large shadows unless you want a dramatic effect.
- Two soft shadows often look more natural than one: a small, tight shadow under a larger, softer one.

---

## Display and layout

The Display and Layout controls determine how an element arranges the items inside it. This is how you put things side by side, stack them vertically, or create grids.

### Display options

In the **Styles** panel, the **Layout** section shows display buttons:

- **Block** -- The element takes up the full width available and stacks on top of the next element. This is the default behavior for most elements.
- **Flex** -- Items inside the element can be arranged side by side or with flexible spacing. Great for navigation bars, card rows, and any horizontal layout.
- **Grid** -- Items inside the element are arranged in a structured grid of rows and columns. Perfect for image galleries, feature grids, and evenly spaced layouts.
- **None** -- Hides the element completely.

### Using flex layout

When you choose Flex, a gear icon appears. Click it to open additional layout options:

1. **Direction** -- Choose whether items flow left-to-right (row) or top-to-bottom (column).
2. **Wrap** -- Choose whether items wrap to the next line when they run out of space, or if they squeeze together.
3. **Justify** -- Controls how items are spread out along the main direction (start, center, end, space between, etc.).
4. **Align** -- Controls how items line up in the other direction (top, center, bottom, stretch).

### Using grid layout

When you choose Grid, a gear icon appears with grid-specific options:

1. Set the number of columns.
2. Set the number of rows (optional).
3. The items inside fill the grid one column each. On a Cards group, two columns put two cards side by side.

### Gap (spacing between items)

When using Flex or Grid, you can set the **Gap** -- the space between each item. This is different from margin because it only adds space between items, not around the outside.

1. Find the **Gap** control in the Layout section.
2. Drag the slider or type a number.
3. Click the link icon to set different gaps for horizontal and vertical spacing, or keep them the same.

On a phone, the space between side-by-side items in a grid row shrinks if it would make the row wider than the screen. The space above and below each item stays as you set it.

> **Tip:** Using Flex with "center" alignment and "space between" justification is a great way to create a navigation bar where the logo is on the left and the menu is on the right.

---

## Position

The Position controls determine where an element sits on the page.

### Position types

Most of the time, you will not need to change an element's position. The **Position** field uses the CSS values:

- **Static** is the default. The element sits in its place among the rest of the page content. Find it, with **Initial** and **Inherit**, under the arrow at the end of the row.
- **Relative** keeps the element's place and moves it a little up, down, left or right from there.
- **Absolute** takes the element out of the flow and sets it at a spot in its section, as **Free position** on the toolbar does. Use it for overlays and badges. See [Place things freely](place-things-freely.md).
- **Fixed** keeps the element in the same spot on the screen while the visitor scrolls. Use it for floating buttons. The element also goes in front of the rest of the page, so you can select it and drag it in any corner of the screen. A later section can still cover it when it sits in a **Page heading** or **Photo** section set to a dark or a theme color, in a **Video background**, or in the first section under a **Glass** header. **Z-index** shows its layer, and you can still change it. When you choose another position, that layer goes away again, unless you changed it.

With **Static**, offsets have no effect, and a short line says to set position to relative, absolute, fixed or sticky to use them. The offsets show whole pixels, such as **24 px**, and keep the exact value you set. An offset you have not set shows **Auto**.

A line under the field says where a change shows, in the words of **Editing for** in the top bar, such as "Changes show on every screen size." A free position says "Changes show on tablets and wider only." The builder arranges phones for you.

**Z-index** sets which of two overlapping elements shows on top: the higher number does. Type any number, or use **Bring forward** and **Send backward** under the field to change it by one. The toolbar's **Layer order** button has the same moves.

### Anchor

When you choose **Absolute**, **Fixed** or **Sticky**, a grid of nine anchor buttons shows above the offsets. Each button sits in the place it pins the element to. Point at a button to see its name:

- **Top left corner**, **Across the top**, **Top right corner**
- **Down the left side**, **Fill the section around it**, **Down the right side**
- **Bottom left corner**, **Across the bottom**, **Bottom right corner**

Select a button to set the offsets for that place. The button for the place in use is dark blue. It follows the offsets you set: with a top and a left offset, **Top left corner** is dark blue, whatever the numbers are.

### Sticky

Under the offsets, **Sticky** keeps an element on screen as visitors scroll. **Stick at the top** makes the element scroll normally until it reaches the top of the screen, or your header when that stays in view, then stay there while the section around it scrolls past. It is great for section headers that should remain visible. On a section, **Hold its content for 1, 1.5, 2 or 3 screens** keeps the section's first block on screen for that long. See [Stick While Scrolling](animations-and-interactions.md#stick-while-scrolling).

![The Position section with a ring on the Sticky menu, set to Off](../images/website-builder/styling-elements-position.png)

---

## Clearing and resetting styles

If you have made changes and want to start fresh, you can clear individual style properties.

### Clearing a single property

1. Find the property you want to reset in the **Styles** panel.
2. Look for a clear button (an "x" icon) next to the property value.
3. Click it to remove your custom value and return to the default.

### Clearing values from the spacing box

1. Click on the value you want to clear in the visual spacing diagram.
2. In the popover that appears, look for preset buttons.
3. Click the **0px** preset to remove spacing, or use the clear button to reset the value entirely.

> **Tip:** Clearing a style does not delete the element -- it just removes your customization, letting the default or theme style show through.

---

## Reusable styles

A **Style** is a look you can put on more than one element. Change the Style once, and every element that uses it changes, on every page.

### See what a change reaches

At the top of the Styles panel, a line tells you who your next change reaches:

- **This changes every element using Card Shadow.** You are editing a Style. The line under it says where it is used, for example "Used on 12 elements across 4 pages".
- **This changes every card on your site.** You are editing every element of that kind.
- **This only changes this card.** You are editing only the selected element.

When an element has a Style, the builder opens it on that Style. An element with no Style opens on itself.

### Make a style

1. Select the element whose look you want to reuse.
2. In the bar under the page, click the arrow on the left of the selected element's name.
3. Click **+ New style** at the bottom of the menu.
4. Type a name, such as "Card Shadow", and click **Create**.

The Style is now on the element, and the Styles panel edits it. Every change you make from now on is saved in the Style. A name can have up to 64 characters, and two Styles cannot have the same name.

### Put a style on another element

1. Select the other element, on any page.
2. Open the same menu in the bar under the page.
3. Under **Add a Style**, click the Style.

As you type a name in the **+ New style** field, the Styles you already have show above it, so you can add one instead of making a copy.

### Choose what you edit

The menu lists the element's Styles under **On this element**, with a tick on the one you are editing. Click another Style to edit it instead. Under **By selector**, pick the element's own `#id` (only this element) or a selector for every element of its kind.

To take a Style off an element, click **Remove** beside it. The Style stays on its other elements.

### Rename, delete and restore

Click **Styles** at the right end of the bar under the page to open your list of Styles. Each one says where it is used.

- **Rename:** click the pencil, type the new name and click **Save**. Only the name changes. Every element keeps its look.
- **Delete:** click the bin. The builder tells you where the Style is used before you confirm. The elements keep their other styles and lose this look.
- **Restore:** open **Recently deleted** and click **Restore**. The look comes back on every element that still has the Style. If another Style took the name in the meantime, it comes back with a number, such as "Card Shadow (2)".

### Make an existing class a style

An AI assistant you connect to WebNesting can style your site with its own class names. Those show under **Classes that aren't Styles yet**. Click **Make it a Style**, check the name and click **Make Style**. Every element with that class now uses the Style, and you can rename it or put it on other elements.

> **Tip:** Your AI assistant can list, make, rename and delete your Styles too. It asks for your yes before it deletes one.

---

## One-click effects

An **Effect** is a ready-made look you put on an element with one click. There are five:

- **Glass:** a frosted, see-through panel.
- **Gradient text:** text filled with a blend of your colors.
- **Aurora background:** a soft glow of your theme colors.
- **Soft card:** rounded corners and a gentle shadow.
- **Hover lift:** the element rises a little when someone points at it.

### Put an effect on an element

1. Select the element.
2. In the Styles panel, open **Effects** at the top. Each Effect shows a small picture on a sample card, in your theme, in light or dark. Effects are not shown while you style a part such as **::before**, because an Effect changes the whole element.
3. Click **Apply** under the one you want.

The row then says **Applied**, and the number beside **Effects** counts the Effects on the element. Glass shows best over a picture or a color, because it is see-through.

In a website's builder, **Hover lift** is not one of the pictures. It is the **Hover lift** setting at the top of the **Transition** section, and it gives the element the same lift.

### An effect is a style

When you apply an Effect, WebNesting makes a Style named for it, such as "Glass", and puts it on the element. The Styles panel then edits that Style. Click **Edit it in Styles** to change it: a change reaches every element that uses it. You can rename it and delete it like any other Style.

Apply the same Effect to another element, and it uses the same Style, so you never get two. If your site already has a Style named "Glass", the new one is named "Glass (2)".

> **Tip:** Your AI assistant can list the Effects and put one on an element for you.

---

## The CSS tab: Any CSS for one element

The **CSS** tab at the top of the **Styles** panel shows the CSS of the element you selected, as rules you can type in. It takes any CSS: properties the **Styles** panel has no control for, your own variables such as `--brand: #0af`, browser-prefixed properties, fallbacks and `!important`. Nothing you type is dropped or changed.

![The Styles panel on the CSS tab, ringed, showing the element's rule with Raw CSS, Add a condition and Add a state block](../images/website-builder/styling-elements-css-tab.png)

Each rule shows as a block. The block's first lines say when it applies, for example `@media only screen and (max-width: 1023px) { /* MD ≤ */`. Each row is a property and its value. Clear a row's checkbox to turn it off and keep its value. Click **×** on a row to remove it.

### Typing and pasting CSS

- Type a property, then `:`, then its value. Type `;` to go to the next row. A `;` inside quote marks or brackets stays part of the value, so an image written into the CSS, such as `url("data:image/svg+xml;utf8,…")`, types as one value.
- Paste several lines of CSS into a row, and the CSS tab splits them into rows. A rule for this element, such as `.card:hover { color: blue; }`, goes to its own block. A rule copied from a block, with its first lines, goes back to the same look, also for a part such as `.card:hover::before` or a list such as `.card:hover, .tile:hover`. After a paste, the block says what happened, for example "Added 3 rows. 1 piece went to Raw CSS."
- A rule for a different element is not added. Paste it into the **Site stylesheet** instead (see [Your Own CSS](#your-own-css)).

### Conditions and states

1. Click **Add a condition**.
2. Choose the kind: **When a visitor asks for less motion** (see [Less Motion](#less-motion)), **When the browser can do something**, **When a parent is a certain size**, **Any other media query** (such as print), **In a cascade layer**, **Only inside a part of the page**, **The look it animates in from**, or **Another @rule, typed in full**. Behind most kinds stands the CSS word for it, such as **@supports**.
3. Type the condition. The field shows an example. **When a visitor asks for less motion** needs no typing.
4. To use it at one screen size only, pick that breakpoint first and keep **Only at** checked.
5. Click **Add condition**. Type the rows into the new block.

To style a state or a part of the element, click **Add a state block** and pick one, such as **Hover**, **Keyboard focus**, **Before** or **Placeholder**. Or choose **Another pseudo-class or element** and type it, such as `:nth-child(2)`.

Click **×** at the top of a block to remove the block and all its rows. The main block of the element has no **×**.

A property you set under a condition says **Also set in the CSS tab** on the **Visual** tab, and names the condition. Visual shows the value without conditions. Change the condition's value in the CSS tab.

### Less motion

Some visitors turn on **Reduce motion** on their device. Give them a different look with **When a visitor asks for less motion**. Click **Add a condition**, pick it, and click **Add condition**. Type the rows into the new block. Only visitors who asked for less motion see them.

Use it for a look, such as a different color or size. It cannot slow an animation down for these visitors. Their device asks for less movement, so every animation on your site ends at once on its last look, and a duration you set here does not change that.

### Raw CSS

Some CSS does not fit in rows: the same property twice (a fallback such as `display: -webkit-box; display: flex;`), a nested rule such as `&:hover { … }`, or a comment. Click **+ Raw CSS** under a block and type it there. The raw CSS comes after the block's rows, as you typed it.

### When CSS is not saved

The CSS tab does not save CSS that would break the rest of your site. A brace, bracket, parenthesis, quote mark or comment that has no partner is not saved, and neither is the text `</style`. A message under the block says what is wrong, for example "Not saved: the closing brace "}" has no opening one." Your text stays in the field so you can fix it.

---

## Your own CSS

The **Styles** panel can do most things with its controls. For anything it cannot do yet, write your own CSS. In a website's builder, the top of the **Styles** panel has a **Site stylesheet** button (the page icon) beside **Visual** and **CSS**.

![The Styles panel on the Site stylesheet, with the Whole site, This layout and This page switch above the CSS editor](../images/website-builder/styler-stylesheet.png)

### Where your CSS applies

Pick where the CSS applies with the switch at the top:

- **Whole site** -- every page of your site.
- **This layout** -- every page that uses the same layout as the page you are editing. The line under the switch names the layout and counts its pages. If you delete a layout, its CSS and that CSS's history are deleted with it.
- **This page** -- only the page you are editing.

Your CSS comes after the **Styles** panel's own styles: first the whole site's, then the layout's, then the page's. So when two rules match the same element equally, the later one wins.

### Writing and publishing CSS

1. Open your page in the builder.
2. Click **Styles**, then click **Site stylesheet** at the top.
3. Choose **Whole site**, **This layout** or **This page**.
4. Type your CSS. The page in the builder shows it as you type.
5. Click **Publish** in the builder. Your CSS goes live on your site with the page.

What you type saves as a draft by itself. Visitors do not see it until you publish. The line under the editor says "Draft. Publish puts it on your live site." until you do.

> **Tip:** Publishing a page puts the drafts of all three places live: the whole site's, the layout's and the page's. A draft you saved on another page goes live with it too.

### What is removed

CSS that can load or run code is removed when it saves. This keeps your site safe. Under the editor, a list with a warning sign names each part removed and why. For example:

- `@import` -- it loads another style sheet from outside this field.
- `</style>` -- it would end the style sheet early and let what follows run as page code.
- `expression(`, `behavior:` and `-moz-binding:` -- they run script in old browsers.
- A `url(` that points somewhere other than a web address or an image.

Everything else stays exactly as you typed it.

### Version history

Click **History** under the editor to see earlier versions of that place's CSS, newest first. Click **Load into Editor** to put a version back in the editor. It saves as your draft, and it goes live when you publish.

### Who can change it

Only people with the **Custom Code** permission can change your CSS or publish it. Site owners and Admins have it. People who may only view it see the CSS read-only, with the line "Only people with the Custom Code permission can change this CSS. Ask your site owner." When they publish a page, their page changes go live, and your CSS drafts stay as they are. People without the permission see "Only people with the Custom Code permission can see your site's CSS." See [Team and permissions](../dashboard/team-and-permissions.md#builder-access).

### Code that also runs on the page

When your site or the page also loads code from other services, a line under the editor says so, for example "This page also loads code from `www.googletagmanager.com`." Its links open **Code from Other Services** or the page's **Custom Code**, where that code is changed.

---

## Breakpoint indicators

Some properties in the **Styles** panel show small colored dots or badges. These tell you that the property has different values set for different screen sizes (desktop, tablet, mobile). You will learn more about this in the Responsive Design guide.

---

## Site styles and micro site roles

The styles you set in the **Styles** panel are saved for the whole site, so they can change pages in every [micro site](../dashboard/micro-sites.md). Only a person who can edit pages on the **Main site** can change them. A person whose role is [limited to micro sites](../dashboard/team-and-permissions.md#limit-a-role-to-micro-sites) without the main site sees the **Styles** panel as read-only, with the words "Only people who can edit pages on the main site can change the site styles. Ask your site owner."

That person can still style an element they add or paste. Its styling is saved with the page, and they can keep changing it for 12 hours, until someone else changes it. If the styling cannot be saved, the builder says "Your new element's styling was not saved. Ask someone who can edit pages on the main site."

When that person publishes a page while the site styles have changes nobody published yet, the page goes live and the site styles stay as they are. A notice says the changes go live when someone who can edit pages on the main site publishes.

---

## Tips for professional-looking design

1. **Be consistent.** Use the same colors, spacing, and fonts throughout your site. Consistency is the single biggest factor in making a site look professional.

2. **Use whitespace generously.** Do not crowd elements together. Give your content room to breathe by adding padding and margin.

3. **Limit your color palette.** Pick 2-3 main colors and stick with them. Too many colors looks cluttered.

4. **Use subtle shadows.** A gentle shadow can make cards and buttons feel more interactive without being distracting.

5. **Align everything.** Elements that line up with each other look intentional and polished. Use consistent margins and the same column widths to keep things aligned.

6. **Less is more.** When in doubt, simplify. Remove decorations, reduce the number of different font sizes, and keep your layouts clean.
