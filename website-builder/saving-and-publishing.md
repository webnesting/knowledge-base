# Saving and publishing

**Last verified:** 2026-12-27 4:10pm

All your hard work designing and building your site leads to this: getting it live for the world to see. This guide explains the difference between saving and publishing, how to use undo and redo, and all the keyboard shortcuts that make your workflow faster.

---

## Saving vs. publishing: What is the difference?

These two actions do very different things:

- **Save draft** stores your changes as a draft. Only you and your team can see your saved work. Your visitors will not see any changes until you publish.
- **Publish** takes your saved work and makes it live on your website. Once you publish, anyone who visits your site will see the updated version.

Think of it like writing a letter. Saving is like putting the letter in your desk drawer: it is safe, but nobody else can see it. Publishing is like putting the letter in the mailbox; now everyone can read it.

---

![The top right of the builder with the Save draft and Publish buttons ringed, beside the Saved pill](../images/website-builder/save-publish.png)

## How to save your work

You have three ways to save your work in the builder.

### Option 1: Click Save draft

1. Look at the top right of the builder's toolbar.
2. Select **Save draft** (the disk icon, left of **Publish**).
3. The save pill beside it changes to **Saved**.

### Option 2: Use a keyboard shortcut

This is the fastest way to save.

- **On Windows:** Press **Ctrl + S**
- **On Mac:** Press **Cmd + S**

Your work saves instantly without needing to click anything.

### Option 3: Auto-save

WebNesting automatically saves your work as you go. About two and a half seconds after you stop editing, the builder saves your progress in the background. If you keep editing without pausing, it saves anyway at least every ten seconds.

The save pill in the top toolbar shows the current state: **Unsaved**, **Saving…**, **Saved** or **Save failed**. If a change takes a moment to appear on the page, the pill says **Updating…** and your mouse pointer shows that the builder is working.

You can keep editing while it finishes. When it says **Save failed**, the builder tries again on its own, and you can press the pill to try at once. When only your site design has changes that are not saved, the pill says so and opens **Site design**.

Text you are still typing is saved too, so you do not need to click out of it first.

If someone deletes the page while you have it open, the builder tells you that your changes can't be saved. Leave the tab open, open **Pages** in another tab, choose the status **Trash** and restore the page. Then save again.

Auto-save is a safety net. It protects you from losing work if your internet connection drops or if you accidentally close the browser. But you should still save manually before important milestones, just to be safe.

If your internet connection drops while editing, the builder will try to save your changes when the connection is restored. Your most recent changes are preserved locally until the save completes.

> **Tip:** Get in the habit of pressing Ctrl+S (or Cmd+S) frequently while working. It takes less than a second and gives you peace of mind.

---

## How to publish your site

When you are happy with your changes and ready for visitors to see them, it is time to publish.

1. Look at the top right of the builder's toolbar.
2. Select the blue **Publish** button.
3. Your changes are saved to your site within moments. The button's status shows **Checking…** while the site checks read the page, then **Publishing…**.
4. If the site checks find serious issues, a window lists them. Select **Fix** next to an issue to go to it in the builder, **Publish Anyway** to publish with them, or **Not Now** to keep your changes as a draft.

A small dot beside the toolbar shows how your last save went: green, amber or red. Select it to read the issues. At the **Strict** level the window has an **OK** button only, and you fix the issues before you publish. If it says "Checks are still running. Try again in a few seconds.", wait and select **Publish** again. The builder saves your changes in every case. [Site settings](../dashboard/site-settings.md) explains the levels.

Site checks find common problems. Passing them does not mean your site meets accessibility law. At Off, accessibility issues still show as a dot, because in many places the law asks site owners to make their sites accessible.

After you publish, WebNesting measures how fast the page loads on a phone. It runs in the background, so your publish takes no longer and is never held up. Open **Site Audit** and find **Speed after your last publish** to see the scores. The dot beside the toolbar turns amber when a score is under 90 and nothing more serious is open. When the panel says "Speed not checked", it gives the reason, such as when you can run a check again. The **Full report** button measures the page whenever you ask.

If you think a check is wrong, tick **Notify WebNesting that this check is wrong** under the issue. The box is in the window and in the **Site Audit** panel. We receive the check, the part of the page it named, the page address and your site's level, and we reply by email to your account address.

If other people report the same check, we read their reports with yours and send our answer to each of you. The issue stays on the list, and at Strict the page stays held until the check passes.

If the report does not go, the box unticks and says "We couldn't send that. Try again."

> **Note:** **Publish** here is not **Go Live**. **Publish** saves your pages to your site. **Go Live** puts the whole site on the web and starts its plan. You find **Go Live** on the site's card or dashboard. Until the site is live, visitors cannot see it, and you check your changes with **Preview** or **Share**.

Publishing saves and promotes everything at once: your page and its shared header/footer are published together. You can also publish from an item's edit page, or from a list, one item or many at once. The saved design goes live with the item. If your role does not let you edit that design, the item goes live, the design stays a draft, and a message tells you.

To have a page go live by itself at a later time, see [Schedule a page or a post to go live later](../content-modules/schedule-publishing.md).

### When other pages have saved style changes

All pages of your site share one set of styles. When you publish one page, saved style changes of your other pages go live too. If there are any, a window tells you before anything goes live:

- It names the pages, up to five, and says how many more there are. A header, a footer, a layout or a synced section is named too.
- It tells you when a style that every page can use has changed. Custom CSS for the whole site or for the page's layout counts too.
- Select **Publish** to put them all live, or **Cancel** to change nothing.

If you see "We could not check if this also publishes saved style changes of other pages.", you can still publish. To check first, select **Cancel** and try again.

When you set a time for a page to go live, the **Schedule** window names the other pages with saved style changes. Changes saved after that go live at that time too. A message in the bell then names the pages that changed.

### What happens when you publish

- Your saved draft becomes the current version of your site.
- On a live site, anyone who visits your site's web address sees the updated content.
- The published version replaces the previously published version.

Before publishing, you can preview your site using the responsive preview controls in the builder to see how it will look on different devices.

> **Tip:** Before publishing, do a quick review. Switch through the different device views (desktop, tablet, mobile) to make sure everything looks good at all sizes. Check your text for typos. Click through your links to make sure they work.

---

## Undo and redo

Made a mistake? No problem. The builder keeps a history of your recent actions so you can step backward and forward through your changes.

### Undoing a mistake

To undo your last action:
- **On Windows:** Press **Ctrl + Z**
- **On Mac:** Press **Cmd + Z**

Each time you press the shortcut, you go back one step. You can keep pressing it to undo multiple actions in a row.

### Redoing something you undid

Changed your mind about undoing? You can redo to bring the change back:
- **On Windows:** Press **Ctrl + Y** or **Ctrl + Shift + Z**
- **On Mac:** Press **Cmd + Y** or **Cmd + Shift + Z**

### How much can you undo?

The builder keeps your full editing history for the current session, so you can keep stepping back through the changes you have made since opening the page.

Rapid changes are grouped sensibly: typing a sentence or dragging a slider counts as one undo step rather than dozens of tiny ones.

**When teammates are editing with you, undo only affects your own changes.** Pressing Cmd+Z will never roll back something a teammate did.

> **Tip:** Undo history resets when you close the builder or navigate to a different page. If you are about to make a big change and are not sure about it, save your work first. That way, if you change your mind later, you can always go back.

---

## Keyboard shortcuts

Keyboard shortcuts let you work faster by using key combinations instead of clicking buttons. Here are all the shortcuts available in the builder.

### Essential shortcuts

| Action | Windows | Mac |
|--------|---------|-----|
| Save draft | Ctrl + S | Cmd + S |
| Publish | Ctrl + Shift + S | Cmd + Shift + S |
| Undo | Ctrl + Z | Cmd + Z |
| Redo | Ctrl + Y or Ctrl + Shift + Z | Cmd + Y or Cmd + Shift + Z |

Save and Publish work even while you are typing, so you never have to click away first.

### Editing shortcuts

| Action | Windows | Mac |
|--------|---------|-----|
| Copy | Ctrl + C | Cmd + C |
| Cut | Ctrl + X | Cmd + X |
| Paste | Ctrl + V | Cmd + V |
| Duplicate | Ctrl + D | Cmd + D |
| Delete | Delete or Backspace | Delete or Backspace |
| Move up/down among siblings | Alt + ↑ / ↓ | Option + ↑ / ↓ |

### Selection and navigation shortcuts

| Action | Windows | Mac |
|--------|---------|-----|
| Deselect (while you type in a text block, the first press stops the typing and keeps the block selected) | Escape | Escape |
| Next / previous element | Tab / Shift + Tab | Tab / Shift + Tab |
| Move selection to a sibling, parent, or child | Arrow keys | Arrow keys |
| Zoom the canvas | Ctrl + scroll | Cmd + scroll |

### How copy, cut, and paste work

- **Copy** puts the currently selected element on the clipboard, ready to be pasted.
- **Duplicate** makes a copy right away, without needing to paste.
- **Cut** removes the currently selected element from the page and stores it for pasting. This is like copying and deleting in one step.
- **Paste** places the copied or cut element at the current position.
- **Delete** removes the currently selected element from the page permanently. Unlike cut, it does not store the element for pasting.

> **Tip:** Copy and paste is a great way to duplicate components you have already styled. Instead of creating a new component and styling it from scratch, copy one that already looks right and just change the content.

---

## Tips for a good publishing workflow

### 1. Save early, save often

Do not wait until you are "finished" to save. Save after every meaningful change. This protects you from losing work and gives you a checkpoint to undo back to if something goes wrong.

### 2. Review before publishing

Before hitting publish, do a final check:

- **Read through your text.** Look for typos, missing words, and awkward phrasing.
- **Check all device sizes.** Switch through the Desktop, Tablet, and Mobile buttons in the top toolbar.
- **Click your links.** Make sure every button and link goes to the right place.
- **Check your images.** Make sure images load and look correct at all sizes.

### 3. Publish when ready, not when perfect

Your site does not have to be perfect to publish. You can always make updates and publish again later. A live site that is good enough is better than a draft that never goes live.

### 4. Use drafts for big redesigns

If you are making major changes to a live page, save them as a draft while you work. Your visitors keep seeing the published page until you select **Publish**, so they never see a half-finished page.

### 5. Keep a checklist

Before each publish, run through a quick mental checklist:

- Is all the text accurate and current?
- Do all links and buttons work?
- Does the page look good on phones?
- Are images loading properly?
- Is the page title and URL correct?

Before the whole site goes live for the first time, read [How to launch a website](../getting-started/website-launch-guide.md). WebNesting can also make a project with these things as tasks. When you select **Go Live**, you then see which of them are still open. See [Plan a website's launch](../dashboard/plan-a-website-launch.md).

---

## Common questions

### What if I publish and then notice a mistake?

Fix the mistake in the builder, select **Save draft**, and publish again. The updated version will replace the previous one immediately.

### Can I unpublish a page?

Yes. In the site menu, open **Pages**, then **Pages**. Open the ⋮ menu on the page's row and choose **Unpublish**. The page goes back to **Draft**, and visitors can no longer see it. You can also choose **Unpublish** from the ⋮ menu at the top right of the page's settings.

### Does saving affect my live site?

No. Saving only stores your draft. Your live site is not affected until you click Publish.

### What if my internet goes out while I am working?

The auto-save feature saves your work periodically, so you should not lose much progress. When your internet returns, your saved work will be waiting for you. If the builder is still open, you can continue working and save again once your connection is back.

### What does "Your site is being updated" mean?

WebNesting sometimes updates the content of your site while you work, for example when a new version of the builder needs your pages in a new shape. Your changes stay in the builder the whole time, and you can keep working.

If the message says "Your site is being updated. Your changes are kept and saved in a moment.", the update is running now. The builder saves your changes a few seconds after it ends. This also covers text you type in another language, on the page, in the Texts panel or in an element's settings.

If the message says "Your site was updated. The editor reloads the updated page and keeps your changes.", the update changed the page you have open. The builder loads the updated page, puts your changes back on it, and saves them.

The email designer does the same for email templates and campaigns. The builder on a content item's edit page (for example a blog post) does the same too.

An import, a change to the code of an HTML component in any language, and a copy of a page in another language wait for the update. If you start one during the update, the message says "Your site is being updated, so nothing was changed. Try again in a minute." Nothing is lost: do it again after a minute. Any other change to your pages, styles or texts that does not come from the open builder, for example one an AI assistant makes, gets the same message during the update.

A change to your emails or email templates while WebNesting updates your workspace says "Your workspace is being updated, so nothing was changed. Try again in a minute." A copy of an email or a campaign that you start during an update is not made at all, so doing it again gives you one copy. A page copy that an update stops part way can show in your page list for a short time. WebNesting removes it shortly after the update ends, unless you changed it.

### Can other people see my draft changes?

Your **visitors** cannot; they continue to see the last published version until you publish again.

Your **teammates** can. The draft belongs to the site, so anyone on your team with builder access opens the same draft you saved. If you are both in the builder on the same page at the same time, you see each other's edits live.
