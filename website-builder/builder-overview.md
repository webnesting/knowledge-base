# Builder overview

**Last verified:** 2026-12-26 2:36pm

The Website Builder is where you design and create your web pages. It is a visual editor, meaning you can see exactly how your page will look as you build it. No coding required.

---

## Opening the Website Builder

1. Log in and open the site you want to work on.
2. In the site menu on the left, click **Website Builder** (it sits at the bottom of the panel).

The builder opens full-screen, giving you a complete workspace to design in.

> **Tip:** The builder opens on your homepage by default. Use its **Pages** panel to jump to whichever page you actually want to work on.

### If you can view pages but not edit them

If a workspace owner has let you view a site's pages without letting you change them, the builder opens as a **View only** preview instead of the editing tools. You can read the page, click **Compare to published** to see the draft next to the live page, or click **Open in new tab**. **Close** takes you back to the site dashboard. To make changes, ask a workspace owner to give you edit access to the Website Builder.

---

## Tour of the interface

When the builder opens, you will see three main areas. Here is what each one does.

![The Website Builder interface showing the canvas, toolbar, and panel rail](../images/website-builder/builder-overview.png)

### The canvas (center)

The large area in the center of the screen is the **Canvas**. This is a live preview of your page, rendered with your real theme: your fonts, your colors, dark mode and all, so what you see is what your visitors get.

You can:

- Click on any element to select it
- Click on text to start editing it
- Drag components from the **Add** panel onto the Canvas

The Canvas updates instantly as you make changes.

When you pick a device width that is wider than the Canvas, the builder zooms out so the whole page fits. It zooms out again when you make the window narrower. The zoom box in the top toolbar shows the zoom. On a tablet or phone the zoom box moves into the **More tools** menu, and a small chip next to the screen sizes shows the zoom instead, such as "50%".

The builder opens ready to edit both your page **and** its shared header and footer, so you can fix a nav link or a footer address without switching anywhere else.

**Canvas View.** Click the canvas icon in the top toolbar to switch into Canvas View, where you can put several pages side by side as frames, pan between them, and zoom in and out. Edit any frame in place. Anything you change on a shared header or footer updates across every frame at once. Hold Cmd (Ctrl on Windows) and scroll to zoom; scroll normally to pan. **Zoom to fit** in the zoom menu shows every page of the canvas. To add a component to any page of the canvas, drag it from **Add** onto that page. To take a component from one page to another, copy it, click the other page, then paste it.

The **Canvases** menu lists your own canvas and the ones your team shares. **New Canvas** starts an empty one and keeps the one you had in the list.

### The top toolbar

The toolbar along the top of the screen holds your main controls:

![The top of the builder: edit mode, undo and redo, device buttons, save status, Preview, Save draft and Publish](../images/website-builder/builder-overview-toolbar.png)

**On the left:**
- **Edit mode**: Choose whether you are editing the **Page**, its **Layout** (the shared header/footer), or **Unlocked** (everything at once). In Page and Layout mode the other part is dimmed and locked. Click it to see which mode opens it
- **Undo and Redo**
- **Add section**: The button with the plus sign. It opens the **Add section** window, where you pick a designed section for your page (see [Add a Section](adding-components.md#add-a-section)). On a phone, it is in the **More** menu.
- **Language menu**: Shows on a site with more than one language. Pick the language of the page you want to edit.
- **Canvas View**: Toggle the multi-page pan-and-zoom canvas

**In the middle:**
- **View in Dark Mode** and **View in Light Mode** (a moon or a sun): shows the page you build in the other mode. This changes only your own view. Your visitors see no difference, and nothing is saved. You see this button when your site can be both light and dark. If your site always uses one mode, the button is not there
- **Preview motion**: Plays the animations that repeat, which the builder holds still while you edit (see [See it in the builder](animations-and-interactions.md#see-it-in-the-builder))
- **Device buttons**: Mobile, Tablet, Laptop, Desktop, and Auto, for previewing your page at different widths
- **Breakpoint picker** and a custom width box, for finer control

**On the right:**
- **Save status**: a small pill that reads Saved, Unsaved, Saving… or Save failed, so you always know where your work stands
- **Who else is here**: Avatars of any teammates editing the same page with you
- **Preview**: hides all the editing chrome so you can see the page as a visitor would. Click a link in the preview to open that page of your site in the preview too. Press **Escape** to close it
- **Save draft**: the disk icon. It saves your work as a draft
- **Publish**: Makes your changes live

The toolbar always stays on one line. When the builder has less room, some tools move into the **More** button (three dots), just left of **Publish**:

- **On a smaller laptop screen**, with side panels open, the save status shows only its cloud icon. Point at it to read the status. **Preview motion** and **Manage breakpoints** move into **More**.
- **On a tablet**, the device buttons become one button that shows the current device. Tap it to pick another. **Editing for** stays in the toolbar and shows its size in words, such as **Every screen size**. The light and dark button, **Preview motion**, **Manage breakpoints**, the width box and the zoom controls move into **More**. **Edit mode**, **Add section** and **Canvas View** stay in the toolbar. When space is tight, the edit mode becomes one button with a menu, and **Canvas View** moves into **More**.
- **On a phone**, the toolbar shows the edit mode (one button with a menu), **Undo**, **Redo**, the device button, **Editing for**, **Preview**, **More** and **Publish**.
  - **More** also holds the save status, **Save draft** and who is editing with you. If a save fails, a red dot appears on **More**.
  - When the row does not fit, **Preview** moves into **More**, and then the device button.
  - If it still does not fit, the words in **Editing for** end in "…". **Undo** and **Redo** always stay in the toolbar.
  - On a screen narrower than 480 pixels, the phone arrangement button and **Publish** show only their icons. Point at one to read its name.
  - While the panel at the bottom of a phone screen is open, the bar under the page and the panel rail hide.

Press **Esc** or tap outside **More** to close it.

### The panel rail (right)

Everything else lives in a single column of icon buttons down the **right** side of the screen. Each one opens a panel:

| Panel | What it is for |
|-------|---------------|
| **Pages** | Switch between pages, create new ones, and open a page's settings |
| **Add** | The component palette: search for a block or open a group, then drag it onto your page |
| **Settings** | Options for whatever you currently have selected |
| **Styles** | Colors, spacing, size, fonts, borders, shadows, and layout for the selected element |
| **Site design** | Change your whole site's look while you build. The panel opens on your theme, shown in its own fonts and colors. Click it to try another theme. Below it, change the colors, fonts, sizes and shapes, header and footer, and light or dark mode. Every change shows on the page at once. **Save Changes** and **Cancel** appear once you change something. Click **Save Changes** (**Use This Theme** after you pick a theme) to keep it, or **Cancel** to put the page back. Site design changes go live as soon as you save them, without **Publish** |
| **Layers** | A tree view of everything on the page, useful for selecting things buried inside other things. Drag a row to move that component. A group is named by what it holds, such as "2 buttons" or "Text and image" |
| **Site Audit** | Scores your page on performance, accessibility, best practices, and SEO before you publish |
| **Builder settings** | Your own preferences: canvas overlays, guide colors, default measurement unit |

![The panel rail on the right side of the builder, ringed](../images/website-builder/builder-overview-panel-rail.png)

Hover a rail button to peek at its panel; click it to pin the panel open so the canvas makes room for it. Click the pinned button again to go back to peeking. On a tablet, a panel you click opens beside the page. The page shrinks to fit, and grows back when you close the panel. You can click other elements on the page while the panel stays open. To close it, select the **×** at the top or click its button again. On a phone, the panel opens over the page. Select **×** or touch the page to close it.

On a window narrower than 1200px, such as a tablet, the workspace menu on the far left opens over the builder instead of pushing it aside. The page you build keeps its room. The menu is pinned again when you leave the builder or widen the window.

> **Tip:** **Settings** and **Styles** need something selected before they have anything to show. If they look grayed out, click an element on your page first.

---

## How the builder works

Building a page follows a simple pattern. Here is the basic workflow:

1. **Pick a ready-made section or a block.** A new, empty page opens on a list of [ready-made sections](adding-components.md#start-a-new-page): select one to add it. To add a section later, press **Add section** at the top of the builder, or use the **+** under a section ([Add a Section](adding-components.md#add-a-section)). For a single block, use the **Add** panel. Type a name or a plain word in **Search components** ("movie" finds Video), or open a group such as Layout, Text or Media (a text block, an image, a button, and so on).
2. **Drag a block onto your page.** Drop it wherever you want it to appear on the Canvas. A section needs no dragging: it goes in when you press **Add**.
3. **Click to select and edit.** Click on the component you just added. If it has text, click the text to start typing. If it is an image, click it to change the picture.
4. **Style it in the Styles panel.** With the component selected, open **Styles** to adjust colors, spacing, fonts, and other visual settings.
5. **Save and publish.** When you are happy with your changes, click **Save draft** to store your work. When you are ready for the world to see it, click **Publish**.

That is the entire process. Pick, place, edit, style, publish.

---

## Switching between pages

You do not need to leave the builder to work on a different page.

1. Click **Pages** in the panel rail on the right.
2. You will see every page on your site.
3. Click the page you want to switch to.

The builder will load that page so you can start editing it right away.

You can also create a page without leaving the builder: use the **New page** button at the top of the Pages panel, or the shortcuts on each page row to add a sub-page under it or open its settings (rename, layout, menus, SEO). Any unsaved canvas work is saved first, and after creating you land straight on the new page.

> **Tip:** In Canvas View you can skip switching altogether: add several pages as frames and edit them side by side.

---

## Saving vs. publishing

There is an important difference between saving and publishing:

### Saving (draft)

- When you click **Save draft**, your changes are stored safely but are **not visible to your website visitors**.
- Think of it as saving a draft. You can come back later, make more changes, and save again as many times as you like.
- The builder also saves for you: a couple of seconds after you stop editing, your work is saved automatically in the background. The save pill in the toolbar tells you where things stand. If you go to another page before that save, the builder saves first.
- Drafts belong to the site, not to you personally; teammates with builder access see the same draft, and can edit the same page alongside you.

### Publishing (live)

- When you click **Publish**, your changes go live. **Your visitors will see the updated page** on your website.
- Only publish when you are confident your page looks the way you want.
- You can save many times before you publish. Publishing takes everything you have saved and makes it visible to the world.

> **Tip:** Press Cmd+S (Ctrl+S on Windows) any time you want to save immediately rather than waiting for the automatic save.

---

## Working with teammates

You and your teammates can edit the same page at the same time. You see each other's typing and changes live, and everyone's changes merge without anyone overwriting anyone else. The element a teammate has selected gets a colored outline with their name on it. In Canvas View you also see each other's mouse pointers. Avatars in the top toolbar show who else is currently on the page.

Undo works in every language of your page. It only ever undoes **your own** changes; pressing Cmd+Z will never roll back a teammate's work.

Undo brings back a component you deleted until you publish. After you publish, the component is gone for good. If you press Undo then, the builder tells you which component it can't bring back. Press Undo again to take back the change before it.

### When the page was changed somewhere else

You can have the same page open in two browser tabs, or on two devices. Or you were offline while a teammate saved. The builder then never saves over the newer work.

It loads the newest version and puts your unsaved changes on it. If both of you changed the same component, you see a message with **Choose Version**. Nothing is saved until you choose.

1. Click **Choose Version**. The window shows both versions of each component.
2. For each component, pick the version that stays.
3. Click **Keep Chosen Versions**. The builder saves the page.

You can copy the text of the version you did not keep from the message that follows. If you click **Decide Later**, your changes stay in the open tab, and they are not saved yet. Keep the tab open until you choose.

If someone deleted a component that you were changing, it stays deleted. The builder shows you the text you typed, so you can copy it.

### When an AI tool edits the page

If you or a teammate [connected an AI tool](../dashboard/connecting-ai-tools.md), it can change a page while you have it open in the builder. You see its changes appear live, the same way you see a teammate's.

- **A chip in the top toolbar shows the AI.** It appears next to the teammate avatars and carries a magic-wand badge. Its name says whose AI it is and which model it uses, for example "Alex Rivera via Claude Opus 4". When the app does not say which model, the chip shows the app's name instead. A small "reported by the app" note marks a model name that came from the app, not from WebNesting.
- **The elements it is changing get an outline** while it works, so you can see where it is.
- **Click the chip to see what it did.** The panel shows which page it is working on, how many elements it changed, and when.
- **Revert its last change.** Click **Revert last change** in the panel. Everything that one change did goes back: text, settings, styles, added and removed elements. Edits that you and your teammates made to other elements stay as they are. Changed your mind? Press Cmd+Z (Ctrl+Z on Windows) to bring the change back.
- **Pause AI edits on a page.** Click **Pause AI on this page**.
  - Every AI tool then stops changing that page: its elements and their own styles, its text in every language, its settings (such as the title, address and search text), its custom code and the synced sections on it.
  - An AI tool also can't publish, delete or restore the page.
  - A synced section on a paused page is paused for AI tools everywhere it is used.
  - The layout (for example the header and footer), the theme and class styles stay open to AI tools, because other pages use them. Point at the button to see this.
  - Anyone else in the builder sees that it is paused and who paused it.
  - The AI is told the page is paused, so it can tell the person using it.
  - While the page is paused, the toolbar keeps a chip with a pause badge, even when no AI tool is working, so anyone who can edit the page can open it and click **Resume AI** to let AI tools edit the page again.
- **You can look it up.** Every AI change shows under **All** in the bell in the top bar, with a link back to the page, and in the **Activity Log**.

To revert or pause, you need permission to edit the page. If you can only view it, the panel tells you to ask a teammate who can edit it.

---

## Next steps

Now that you know your way around the builder, here are some good places to go next:

- **[Adding components](adding-components.md)**: Learn about all the different building blocks you can add to your pages
- **[Editing content](editing-content.md)**: Learn how to edit text, images, buttons, and other content on your page
