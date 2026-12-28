# Managing pages

**Last verified:** 2026-12-27 11:05am

Pages are the foundation of your website. Each page on your site has its own web address (URL) and contains the content your visitors see. This guide walks you through everything you need to know about creating, organizing, and managing your pages in WebNesting.

---

## Viewing all your pages

When you log in to your WebNesting dashboard, you can see all of your pages in one place.

1. Open your WebNesting dashboard and open your site.
2. In the site menu, open **Pages**, then select **Pages**.
3. You will see a list of all your pages with their titles and current status.

![The site menu open on Pages, with the Pages item ringed](../images/dashboard/managing-pages-site-menu.png)

![The Pages list with each page's last update and its Draft or Published status](../images/dashboard/pages-list.png)

Each page in the list shows:

- **Page**: the name of the page. Click it to open the page settings. Your home page has a small house beside its name. A micro site's home page has the same house when that micro site is picked.
- **Layout**: the layout the page uses.
- **Status**: **Draft**, **Published** or **Unpublished Changes**.
- **Updated**: the date and time of the last change.
- **Published**: the date and time the page last went live. **Never** means that visitors cannot see it. **Not recorded** means that the page is live and the moment is not known: it came with your site, or it went live before we stored this moment with each page. Publish the page again, and the list shows the new moment.

Point at a row to see two small buttons beside the name. On a phone or tablet they always show.

- **Open in Web Builder** opens the page in the builder.
- **Open Live Page** opens the page as visitors see it. For a page with changes that are not live yet, it is **Open Draft Preview**. While your site is not live, it is **View Page**, which only you and your team can open.

You can change two things without opening the page:

- Click the **Layout** of a page and pick another one. On a published page, the new layout goes live when you publish the page again.
- Click the **Status** of a page and choose **Publish** or **Unpublish**.

A page with pages under it has a small button, such as **2 sub-pages**. Click it to show or hide them.

Each row also has a ⋮ menu with **Edit**, **Duplicate**, **Add Sub-Page**, **Publish** or **Unpublish**, and **Delete**. The gear at the end of the header row lets you choose which columns show. It offers every setting of a page, such as **Page URI**. Other lists, such as articles or your own tables, work the same way. When your site has more than one language, a **Language** switch appears above the page title. See [Publishing Your Site in More Than One Language](#publishing-your-site-in-more-than-one-language).

![A page's ⋮ menu open, with Publish ringed](../images/dashboard/managing-pages-row-menu.png)

> **Tip:** If you have many pages, use the **Search** bar at the very top of the dashboard to find the one you need.

---

## Creating a new page

Adding a new page to your site takes just a few steps.

1. In the site menu, open **Pages**, then select **Pages**.
2. Click **+ New Page**.
3. Enter a **Title**. This is the name visitors will see at the top of the page and in their browser tab.
4. Set the **Page URI**. This is the part of the web address that comes after your domain name. For example, if your domain is `example.com` and the **Page URI** is `about`, the page address will be `example.com/about`. It fills in from the title, and you can change it.
5. Choose a **Layout**. Layouts control the overall structure of your page, such as whether it has a sidebar, a full-width design, or a specific header and footer style.
6. If you want, build the page now on the **Content** tab. You do not have to save it first: what you build is saved with the page.
7. Select **Create & Publish** to put the page on your site at once. Select **Create Draft** to keep it out of sight until you publish it.

Every page needs its own **Page URI**. If you enter one that another page already uses, you'll see a message under the field and can pick a different one.

> **Tip:** Keep your **Page URI** short and descriptive. Use lowercase letters and hyphens instead of spaces. For example, `our-team` is better than `Our Team Page 2024`. Avoid special characters, spaces, or very long addresses.

---

## Editing a page

You can update any page's basic information at any time.

1. In the site menu, open **Pages**, then select **Pages**.
2. Find the page you want to edit in the list.
3. Click on the page name, or open the ⋮ menu on its row and choose **Edit**.
4. Update the title, **Page URI**, layout, menu settings, search settings, or any other settings.
5. Click **Save Changes** to keep your changes as a draft, or **Publish Changes** to put them on your live site.

![The page settings for the About page, with the Page URI field ringed](../images/dashboard/managing-pages-page-settings.png)

The settings are in groups: **Page Settings**, **Navigation**, **Advanced** and **SEO**. Under **Navigation**, **Menu Description** is one short line, up to 80 characters, that shows under the page's name in drop-down and mega menus. Under **Advanced**, **Page Icon** is the small picture shown with it. **Lock Page** set to **Site Admin** shows the page only to people who can edit your site.

To edit the actual content of the page (text, images, sections), you will use the builder. Click **Open in Builder** at the top of the page settings, or see the "Opening a Page in the Website Builder" section below. The **Content** tab next to the **Page** tab holds the builder inside the page settings, so you can change the content without leaving.

### Changing a page's web address

You can give a published page a new **Page URI**, or move it under another page, and its old address keeps working. WebNesting adds a permanent (301) redirect from the old address to the new one, so old links and search results still reach the page. Each page under it gets one too, in every language your site uses. A blog post or another item with its own page works the same way.

On a published page, the **Page URI** field says "Changing this keeps the old address working." The redirect is added when you click **Publish**. A plain **Save draft** or **Save Changes** keeps the change in the draft and moves no live address. After the publish, a note tells you the old address still works, and the new redirects appear on the [URL Redirects](url-redirects.md) page.

A page cannot take an address that one of your redirects uses to send visitors somewhere else. The **Page URI** field then says "This web address already sends visitors to another page. Remove that redirect on URLs and Redirects first, or pick another address." Delete that redirect on the URL Redirects page, or pick another address. A redirect that sends visitors to this same page is removed for you, so moving a page back to its old address works.

### Custom code for one page

A page can hold scripts that should run on that page only, such as a booking widget on your Contact page. Most pages need none. The page's settings show a **Custom Code** group, after **SEO**, when you have the **Custom Code** permission. It holds the same list of scripts as [Code from Other Services](site-settings.md#code-from-other-services), for this page only. An article, or another item that has its own page such as a Knowledge Base article, has the same group on its **Page** tab. The scripts run on that item's own page. Save a new item first, because its page does not exist before that.

1. In the site menu, open **Pages**, then select **Pages**.
2. Click the page name to open it.
3. Scroll to the **Custom Code** group, after **SEO**.
4. Click **+ New Script**. A side panel opens.

![The Custom Code group of a page, with its list of scripts](../images/dashboard/managing-pages-custom-code-group.png)

5. Fill in the name, choose where the script runs, and paste the code. [Where a script runs](site-settings.md#where-a-script-runs) and [Cookie types](site-settings.md#cookie-types) explain the choices.
6. Optional: click **Preview** to see the page run the script in a [safe preview](site-settings.md#preview-your-scripts).
7. Click **Save Changes**, then turn on the script's switch in the list.

A script has no draft. The switch and **Save Changes** change your live site at once. If [content approval](../content-modules/content-approval.md#scripts-wait-too) is on and you are not a site admin, your change waits for approval first. The page's own **Save** and **Publish** don't change its scripts, and a script doesn't publish the page.

The scripts for every page run first, then the page's own. Verification tags prove the whole site is yours, so they belong in Code from Other Services, not on one page.

Each script has a **History** with its earlier versions. See [Version history](site-settings.md#version-history). Without permission to change the code, you can see the scripts and preview them, but not change them.

When you duplicate a page, the copy gets its scripts too if you have the **Custom Code** permission.

---

## Draft vs. published pages

Every page has a status that controls whether your visitors can see it.

- **Draft**: The page is only visible to you in the dashboard. Visitors to your website cannot see it. Use drafts when you are still working on a page and it is not ready yet.
- **Published**: The page is live on your website and anyone can visit it.

### How to change a page's status

To publish a draft:

1. In the site menu, open **Pages**, then select **Pages**.
2. Open the ⋮ menu on the page's row and choose **Publish**. Or open the page and click **Publish**.

To take a published page offline:

1. Open the page.
2. Open the ⋮ menu at the top right and choose **Unpublish**. You can also choose **Unpublish** from the ⋮ menu on the page's row in the list.

> **Keep a page off your site until launch:** unpublish it. The page keeps its draft, shows "page not found" to visitors, and stays out of your menus and sitemap. Publish it when you are ready, and it stays published.

> **Tip:** You can make big changes to a live page without taking it offline. Your visitors keep seeing the published version until you select **Publish** again.

---

## Organizing pages with parent and child hierarchy

As your website grows, you may want to group related pages together. WebNesting lets you create a parent-child structure, which means you can nest pages under other pages. You set this up in the builder's **Pages** panel.

For example, you might have a top-level page called "Services" with child pages for each service you offer:

- Services
  - Web Design
  - SEO
  - Consulting

Child pages appear beneath their parent page in your site's navigation and in the page list.

### How to add a child page

1. Open the **Website Builder** and click **Pages** in the icon rail on the right.
2. Point at the parent page's row and click **New sub-page under** that page (the arrow at the end of the row).
3. Fill in the form and create the page.

You can also start from the **Pages** list: open the ⋮ menu on the parent page's row and choose **Add Sub-Page**.

The new page appears indented under its parent. See [Managing pages in the builder](../website-builder/page-management.md#creating-a-child-page-sub-page) for the full steps.

The child page's URL will update to reflect the hierarchy. For example, the "Web Design" page might have the address `example.com/services/web-design`.

### Publishing a child page

A child page can go live only when its parent page is live. If the parent was never published, WebNesting tells you its name. Your changes to the child page are saved as a draft.

1. Publish the parent page.
2. Publish the child page.

To publish both at once, check them in the **Pages** list and choose **Publish**. The order does not matter.

It works the same way back. Before you unpublish a parent page, unpublish the live pages under it or move them. The message names them.

### Giving a section its own header menu

A group of pages can act like a small site inside your site, with its own header menu. Use the **Sub-Menu** setting for this.

1. In the site menu, open **Pages**, then select **Pages**.
2. Open the parent page of the group.
3. Under **Page Settings**, set **Sub-Menu** to **Children**.
4. Click **Publish**.

On that page, and on every page under it, your menus now show only that page's own pages. This covers the header menu, the second header menu, the footer menu and the second footer menu. Pages under it keep their dropdowns. Every other page on your site keeps your normal menus. Your legal links (such as Privacy and Terms) stay the same everywhere.

For example, say you have an "Events" page with "Schedule" and "Tickets" under it. Set "Events" to **Children**. A visitor on "Events", "Schedule" or "Tickets" then sees a header menu and a footer menu with "Schedule" and "Tickets". A visitor on your home page still sees your normal menu, such as "About", "Events" and "Contact".

A few things to know:

- Each menu shows the pages under it that have that menu checked in **Menu Visibility**: **Header**, **Header Secondary**, **Footer** or **Footer Secondary**. If none do for a menu, that menu keeps your normal list.
- A group inside a group works too. The nearest page set to **Children** decides the menu.
- Your site logo still links to your home page. To give visitors a way back to the group's first page, add a link to it in the group's own header.
- Your legal links and the sitemap don't change.

---

## Making a page a menu link

A page can link your menus to another address, such as your shop or a booking page. Open the page and type the address in **Menu Link**, under **Navigation**. Menus then link straight there, and a visitor who opens the page goes there too. For the steps, see [Site navigation](../website-builder/site-navigation.md#linking-a-menu-item-to-another-address).

---

## Reordering pages

You can control the order in which your pages appear in navigation menus and the page list.

1. In the site menu, open **Pages**, then select **Pages**.
2. Drag the grip (the dotted handle at the start of a row) to move a page to a new place in the list.
3. Your new order is saved automatically. The **Updated** date of the page stays the same.

> **Tip:** The order you set here is often used in your site's navigation menu. Check your live site after reordering to make sure everything looks right.

---

## Searching and filtering pages

When you have many pages, searching and filtering makes it easy to find exactly what you need.

### Searching

Type a word from the page title into the **Search** bar at the very top of the dashboard.

### Filtering

1. In the **Pages** list, click **Filters** at the top right.
2. Next to **Status**, choose **Published**, **Draft** or **Trash**.
3. The list updates as you pick. Click **Clear** to see every page again.

![The Filters panel with the Status choices Any status, Published, Draft and Trash](../images/dashboard/managing-pages-filters.png)

To see only the pages in one menu, pick that menu under **Menu Visibility**, such as **Header** or **Footer**.

You can also filter by the settings of a page, such as **Layout** or **Lock Page**, and by the date it was updated or published. Pick more than one choice in a filter to see the pages that have at least one of them.

---

## Duplicating a page

Duplicate a page when you want a new page that starts from one you already have.

1. In the site menu, open **Pages**, then select **Pages**.
2. Open the ⋮ menu on the page's row and choose **Duplicate**.
3. Check the address shown, then choose **Duplicate**.

The copy has the same sections, look, search settings and custom code as the page when you last saved it. It has "(Copy)" added to its title and the address ends in **-copy**. It is a draft, so visitors do not see it until you publish it. Change the title and address in the page settings.

> **Tip:** The copy starts from the last saved version of the page. Save the page in the builder first if you just changed it.

---

## Publishing your site in more than one language

A page is one page in every language. It has one layout, and each language has its own text. You turn on more languages with the **Languages** module and add them in **Languages** in the site menu. See [Site settings](site-settings.md#languages).

### Choose the language you work in

When your site has more than one language, a **Language** switch sits above the page title in the **Pages** list. Pick a language to see your pages in that language.

> **Tip:** Examples in this guide use German as the main language, with English and French added. Your languages can be any you choose.

In a language that is not your main language, each page can show a badge:

- **No French version yet** means nobody has written this page in French.
- **Out of date: the German changed** means the German text changed after the French version was saved.

The **Filters** panel has a **Translation** group. Choose **Missing in French** or **Out of date** to list only those pages.

### Write a page in another language

1. Pick the language in the **Language** switch.
2. Open the page.
3. Type your text in the page settings.
4. Save the page.

Each empty box shows the main language text in gray. The gray text is a hint. It is not saved. The page keeps showing the main language text in that language until you type your own.

The first save makes the language version. If you typed no text, the save makes nothing. The page then has an address in that language, for example **/fr/about**. The save line says **Saving in French**.

### Move between languages in the builder

The language menu in the builder top bar has the heading **This page in**. Each row shows the language and its state: **Main language**, **No version yet**, **Up to date** or, for example, **2 out of date**. Pick a row to open that version.

In another language, the layout is locked. A note says **Layout changes are made in German and show in every language.** You cannot add, remove or move components there.

The settings panel shows that language's text. A box that has no text yet shows **Shown from German**. A setting that is the same in every language, such as a size, is read only and says **Same in every language**. Each row of a list shows its own text.

In another language you can also:

- Choose **Hide in French** to hide a component in that language only.
- Choose **Use a different image in French**, and choose **Use the German image** to go back.
- Choose **Use a different link in French** to point a link elsewhere.
- Open **Picture details** to give a picture its own alt text, title, caption and link in French, in this place only.
- Fill in **Image text in French** in **Files** to change them everywhere the picture shows in French.

To change the layout, switch to your main language.

### Publish all languages

A publish sends every language of the page live. The window names the languages: **This publishes every language: English, French and German.** In the builder it also names the languages this page has no version in yet. Visitors read your main language there.

### Write a page in another language with your own AI assistant

You can connect your own AI assistant to WebNesting and ask it to write a page in another language. See [Connecting an AI tool](connecting-ai-tools.md).

1. Add the language in **Languages** in the site menu.
2. Ask your assistant to write the page in that language.
3. The assistant saves the text in the same page, in that language. It makes no copy.
4. Open the page in that language. Check the text.
5. Publish when you are happy with it.

### When the main language text changes

When you change the main language text of a page, its other versions show, for example, **Out of date: the German changed**. Check each version and save it again. The badge then goes away. Your AI assistant can also mark a version as up to date when you ask it to.

> **Tip:** A language version has no page of its own to publish. It goes live with the page.

---

## Deleting a page

If you no longer need a page, you can delete it.

1. In the site menu, open **Pages**, then select **Pages**.
2. Find the page you want to delete.
3. Open the ⋮ menu on its row and choose **Delete**. You can also choose **Delete** from the ⋮ menu at the top right of the page settings.
4. Confirm that you want to delete the page. The question also says that you can restore it from the Trash for 30 days.

If the page cannot be deleted, the question stays open and says why. Try again, or choose **Cancel**.

The page will be removed from your page list and will no longer be visible on your site.

When the page is published, the confirmation also asks **Send visitors to:**. Your home page is chosen. Pick another page from the list to send visitors there. Anyone who opens the page's old address, in any language, goes to that page by a permanent (301) redirect, so old links and search results keep working. The new redirects show on the [URL Redirects](url-redirects.md) page. Choose **Nowhere (page not found)** and the old address shows the page not found message. A page you never published asks nothing. When you bring a deleted page back from the Trash, its redirects are removed and the page answers at its own address again.

When your site has more than one language, the confirmation has two choices, for example **French version** and **All versions**. **French version** removes only the French text. The page then shows the main language text in that language. **All versions** deletes the page. In your main language, only **All versions** is offered. When the French version had an address of its own, the confirmation also asks **Send visitors to:** for that address.

A page in the Trash keeps its address. If you give that address to another page, a message names the page in the Trash. Restore it, delete it for good, or choose another address.

### Pages that cannot be deleted or moved

Some pages are essential to your site working properly: your homepage, your "page not found" page, and other built-in pages. These are protected: you will not be able to delete or unpublish them, so they cannot be removed by accident.

Your **Page Not Found** page shows when someone opens an address that does not exist. It starts with your header and footer, a short message and a button to your home page. You can edit it in the builder like any other page.

A part of your site with its own header and footer can have its own Page Not Found page. Add a page under that part's top page, and make its address the top page's address plus `-404`. For example, a page at `personal` gets its own with a child page at `personal-404`. Visitors who open a missing address in that part of your site then see this page, with that part's header and footer. Set **Show on Search Engines** to **No** on it.

Their web address is fixed as well. When you open one of these pages, the **Page URI** field shows its current value with a note that it can't be changed, and you can't nest the page under another page (which would change its address). Everything else about the page (its title, layout, content, and search settings) can still be edited as usual.

### Restoring a deleted page

Accidentally deleted a page? You may be able to bring it back.

1. In the **Pages** list, click **Filters** and set **Status** to **Trash**. The page title changes to **Pages · Trash**. <!-- qc-ignore: seeded-copy-tells until 2027-06-30 owner marketing — "Pages · Trash" is the page title exactly as the app shows it -->
2. Find the page you want to restore.
3. Open the ⋮ menu on its row and choose **Restore**.
4. The page returns to your page list.

Under each page in the Trash you see **Was live** or **Was a draft**. A page that was live goes live again. A page that was a draft comes back as a draft. If the [site checks](../website-builder/site-checks.md) find a serious issue on a page that was live, it comes back as a draft and a window asks what to do.

A child page keeps its web address while its parent is in the Trash. For example, `/services/seo` stays `/services/seo` after you delete Services, so links to it keep working. Restoring Services changes no address.

To remove a page from the Trash for good, choose **Permanently Delete** in the same menu instead. This cannot be undone.

A page stays in the Trash for 30 days. After that, WebNesting deletes it permanently. Each page in the Trash shows the date, for example "Permanently deleted on 18 Jan 2027". Restore the page before that date to keep it. Articles, events and every other kind of entry in a Trash follow the same 30 days.

> **Tip:** If you are unsure about deleting a page, choose **Unpublish** instead. Visitors no longer see it, and it stays in your normal page list with no end date.

---

## Opening a page in the Website Builder

The builder is where you design and edit the actual content of your pages: adding text, images, buttons, sections, and more.

1. In the site menu on the left, click **Website Builder** (at the bottom of the panel).
2. Once the builder opens, click **Pages** in the icon rail on the right.
3. Click the page you want to design.
4. The page loads on the canvas, ready to edit.

From the builder, you can visually add and arrange content. When you are finished, save your work.

> **Tip:** You never need to come back here to switch pages: the builder's Pages panel lets you jump between pages, and create new ones, without leaving it.
