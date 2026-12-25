# Site navigation

**Last verified:** 2026-11-27 2:48pm

Navigation is how visitors find their way around your website. Good navigation helps people quickly get to the pages they need, whether they are browsing on a desktop or a phone. This guide covers how navigation works in WebNesting, how to control which pages appear in your menus, and tips for creating a clear, easy-to-use navigation structure.

---

## How navigation works

Your site's navigation menus are built automatically from your pages. You do not need to create menus by hand or type out lists of links. Instead, WebNesting looks at each page's menu visibility settings and includes it in the appropriate menus.

Every page has checkboxes that control which menus it appears in. When you check a box, that page shows up in that menu. When you uncheck it, the page is hidden from that menu. The order pages appear in your navigation follows the same order they are listed in the **Pages** list in your site menu.

For full details on how to find and change menu visibility settings for a page, see **[Managing pages in the builder](page-management.md)**: specifically the Menu Visibility section.

---

## Setting up header navigation

The header navigation is the main menu at the top of your site. It is usually the first thing visitors look at when they want to find a page, so it is the most important menu to get right.

### How to add a page to the header menu

1. Open the **Website Builder** and click **Pages** in the panel rail on the right.
2. Point at the page's row and click the **gear icon** (**Page settings for** that page).
3. In the page properties, find the **Menu Visibility** checkboxes.
4. Check the **Header** box.
5. Click **Save**.

![The page settings window scrolled to Menu Visibility, with the Header checkbox ringed](../images/website-builder/site-navigation-menu-visibility.png)

That page will now appear in the main navigation at the top of your site. **Header Secondary** is a second header menu, for layouts that show one.

> **Shortcut:** In the builder, click your header (or footer) and open **Settings**. Under **Which menu**, click **Edit this menu's pages**. Your Pages list opens showing only the pages in that menu.

### Controlling the order of pages

The order of items in your header navigation matches the order of pages in your pages list. The first page in the list appears first in the menu, and so on.

To change the navigation order:

1. Close the builder and open your site's dashboard. In the site menu, click **Pages**.
2. Rearrange your pages by dragging them into the order you want.
3. The header navigation will update to match the new order.

> **Tip:** Put your most important pages first in the list. Visitors tend to pay more attention to the first few items in a menu.

---

## Footer navigation

The footer is the section at the bottom of every page on your site. It is a great place for links that visitors might need but that do not belong in the main header menu.

### Footer menu visibility options

WebNesting gives you three footer-related checkboxes in the menu visibility settings:

- **Footer**: the main footer navigation area. Use this for general links visitors might look for at the bottom of the page.
- **Footer Secondary**: a second footer menu. It shows as a row of small links under the first menu.
- **Footer Important**: the legal row at the very bottom, beside the copyright line. Use it for links such as your privacy policy and terms.

### Footer menu headings

Footer headings come from your pages. A page with pages under it heads a column, and its pages list below it. A page with no pages under it is a plain link.

To make a column with a heading, such as **Company**:

1. In the **Pages** panel, place your pages (for example **About** and **Contact**) under a **Company** page. See [Creating Child Pages](#creating-child-pages).
2. Check **Footer** in the menu visibility of the **Company** page and of each page under it.
3. Click your footer, open **Settings**, and set **Levels shown** to **2** or more.
4. Save and publish.

A footer menu with no headings spreads its links into even columns. The second footer menu and the **Simple** footer show only your top pages, in one row.

### Starting a menu at one page

Your header and footer menus start at your top pages. To show only the pages under one page, such as the groups under **Products**:

1. Click your header or footer and open **Settings**.
2. Under **Menu starts at**, pick the page.
3. In the footer, set **Levels shown** to **2** so each page under it heads a column.
4. Save and publish.

To go back, pick **Top pages**. A section of your site with its own menu still shows its own pages.

### Adding a page to the footer

1. Open the page properties by clicking the **gear icon** on the page's row in the **Pages** panel.
2. Find the **Menu Visibility** checkboxes.
3. Check the footer option you want -- **Footer**, **Footer Secondary**, or **Footer Important**.
4. Save your changes.

### What belongs in the footer

Footer navigation is best for pages that visitors may need but that do not deserve top billing in the main menu. Common footer links include:

- Contact information and contact form pages
- Legal pages like privacy policy and terms of service
- About us or company information
- Sitemap or help pages

> **Tip:** You can include the same page in both the header and footer navigation by checking both boxes. This is common for important pages like "Contact Us."

---

## Linking a menu item to another address

A menu can link to a place outside your site, such as your online shop, a booking page or a sign-in page.

1. Add a page and give it the name visitors should see in the menu, such as **Book a table**.
2. Check the menus it should show in under **Menu Visibility**.
3. In **Menu Link**, type the address, such as `https://shop.example.com`. You can also type a page address like `/sale`, or an email (`mailto:`) or phone (`tel:`) link.
4. Save the page.

The menu now links straight to that address. A visitor who opens the page's own address goes there too. The page is left out of your sitemap. To make it a normal page again, empty **Menu Link**.

---

## Linking a menu item to a section

A menu item or a button can jump to one section of a page, such as **Our work** on your home page.

1. Open the page in the builder. Click the section and give it an **Anchor name**, such as `work`. See [Giving a Section a Link Name](layouts-and-structure.md#giving-a-section-a-link-name).
2. Save the page.
3. For a menu item, add a page as in the steps above and type `/#work` in **Menu Link**. For a button, type `/#work` as its link.

A visitor who clicks it lands on that section, just below your sticky header. For a section on another page, type that page's address first, such as `/about#team`.

---

## Dropdown menus via parent and child pages

If your site has pages organized into parent and child relationships, your navigation will automatically create dropdown menus. When a visitor hovers over or clicks a parent page in the header, its child pages appear in a dropdown beneath it.

### How it works

When you create a child page under a parent, and both the parent and child pages have their **Header** menu visibility checked, the child pages will appear as a dropdown under the parent in the header navigation.

For example, if you have a "Services" page with child pages called "Web Design," "Branding," and "Consulting," visitors will see "Services" in the header menu. When they hover over it, a dropdown will show the three child pages.

To show a parent's child pages as the whole header menu, on the parent and on every page under it, set the parent's **Sub-Menu** to **Children**. See [Giving a Section Its Own Header Menu](../dashboard/managing-pages.md#giving-a-section-its-own-header-menu).

Where the dropdown opens follows your header's layout. With **Menu in the middle**, **Menu split around the logo** or **Logo above menu**, it opens centered under its menu item. With the other layouts it opens from the item's left edge. If a dropdown would run off the side of the screen, it opens the other way, or moves back onto the screen.

Keyboard visitors press Tab to move through the menu. On a menu item that has a third-level menu, Tab also stops on its arrow: press Space to open or close that menu. A closed menu is skipped by Tab.

### Creating child pages

To create a child page:

1. Open the **Pages** panel in the builder.
2. Find the page you want to be the parent.
3. Point at the page's row and click **New sub-page under** that page (the arrow icon at the end of the row).
4. Fill in the page details and select **Create**.

![The Pages panel with the New sub-page arrow ringed on the Services row](../images/website-builder/site-navigation-new-sub-page.png)

For a full walkthrough, see **[Managing pages in the builder](page-management.md)**: the section on creating child pages.

### Best practices for dropdown menus

- Keep dropdowns to one or two levels deep. A dropdown inside a dropdown inside another dropdown is confusing and hard to use, especially on phones.
- Limit the number of items in each dropdown. Five to seven items is a comfortable maximum.
- Make sure the parent page itself has useful content. Visitors will click on it directly, not just hover over it.

---

## Mega menus

A mega menu opens a wide panel below your header instead of a short list. It suits a site with many pages: the panel shows an item's pages side by side in columns, with the pages under each one listed below it. You can also fill a panel with your own components, such as a picture, a short text and a button.

### Turn on a mega menu

A mega menu is a style of the **Site menu** component, the menu in your own header (see [Your own header and footer](your-own-header-and-footer.md) for how to make your own header).

1. Open your header in the **Website Builder**.
2. Click your **Site menu**.
3. On the menu's bar, under **Submenu style**, click **Mega menu**.
4. Click **Settings** and set **Levels shown** to **3** to list the pages under each column. With **2**, a panel shows only the columns.
5. Publish your header.

Each top item that has pages under it now opens a panel. An item with no pages under it stays a plain link.

### Choose what a panel shows

On the menu's bar, click an item under **Open on the page**. The builder opens that item's panel, and **What opens** shows what the panel holds:

- **Its pages**: the item's pages, in columns. This is where every item starts. A page whose **Menu Look** is **Promo card in a mega menu** shows as a card beside the columns ([Layouts and structure](layouts-and-structure.md)).
- **A menu panel**: one of your menu panels. Pick it in **What opens**, and the menu shows that panel instead of the pages. Only menu panels are listed here. A synced section is not.
- **+ New Panel**: makes a new menu panel named after the item (for example "Services menu panel") with three columns, picks it for the item, and opens it. In the menu panel's **Settings**, **Columns** picks two, three or four columns.

### Change a panel on your page

Click **Edit Panel** on the menu's bar. The panel opens under its item. The rest of the page is dimmed and locked while you work on it.

1. Drag components from the **Add** panel into the panel's columns. Each column is a drop area.
2. Click a component in the panel to change it.
3. Click **Done** to keep your changes as a draft, or **Publish** to show them to visitors.

A menu panel shows on your site once you publish it. Until then, the menu shows the item's pages.

In a header of your own, **Edit Panel** opens the menu panel on its own page in the builder instead. Drag your components into its columns there, publish it, then go back to your page. The panel opens on your page only for a **Site menu** you placed on the page itself.

### How visitors use it

- **With a mouse** -- Point at an item for a moment and its panel opens. Moving the pointer into the panel keeps it open. Move away, click somewhere else on the page or press Escape to close it.
- **With a keyboard** -- Press Tab to reach the arrow beside an item, then press Enter or Space to open its panel. The Down arrow moves into the panel and the Up arrow moves back. The Left and Right arrows move between the top items. Escape closes the panel and puts you back on the arrow.
- **On a phone** -- The panel opens as a section under its item inside the phone menu, one column wide. Tap the arrow beside an item to open or close its section.

With **Menu in the middle**, **Menu split around the logo** or **Logo above menu**, the panel's columns sit in the middle of the panel, under your centered menu. With the other layouts they start at the left, under your logo.

Visitors who turn on reduced motion on their device see the panel appear without its slide.

---

## Using breadcrumbs and sitemap components

Beyond your header and footer menus, WebNesting offers two components that help visitors navigate your site.

### Breadcrumbs

Breadcrumbs are a trail of links that show visitors where they are on your site. They look something like this: Home > Services > Web Design. Each part is a clickable link, so visitors can jump back to any level.

Breadcrumbs are especially helpful on sites with many pages or deep page hierarchies. They give visitors a sense of where they are and an easy way to go back.

To add breadcrumbs to a page:

1. Open the page in the builder.
2. Open the **Add** panel and drag a **Breadcrumbs** component from the **Site modules** group onto the page.
3. Place it near the top of the content area, below the header.

The breadcrumbs will automatically generate based on the page's position in your site hierarchy. For details on adding components, see **[Adding components](adding-components.md)**.

### Sitemap component

The Site Map component displays a list of the pages on your site. It is useful for creating a dedicated sitemap page that helps visitors find what they are looking for and helps search engines discover all your content.

To add a sitemap:

1. Open the page where you want the sitemap to appear.
2. Open the **Add** panel and drag a **Site Map** component from the **Site modules** group onto the page.
3. The component lists all your pages. Your home page sits beside your other top-level pages, and a page you placed under another page is indented below it. Pages are in the same order as in your Pages list, so moving a page there moves it in the sitemap. It leaves out a page whose **Include on Sitemap** box is not checked.

To list only part of your site, for example one small site inside your site:

1. Select the Site Map component and open **Settings**.
2. Next to **Pages to list**, choose **One page and the pages below it**.
3. Choose the page in the **Page** list. The sitemap then lists that page beside the pages directly under it, the same way your home page sits beside your top-level pages. A small site's home page shows as **Home** until you give it a title of your own.

Until you pick a page, the sitemap lists the whole site. Choose **Whole site** to go back to the full list.

To show every page in one plain list, with none indented, turn on **One list, no levels** in the component's **Settings**. It works with both choices of **Pages to list**.

To change how many columns the list uses, open the component's **Settings** and pick a number in **Columns**. A short list looks tidier in fewer columns. On a phone the list always shows one column.

> **Tip:** A dedicated sitemap page is a nice touch for larger websites. Link to it from your footer so visitors always have a way to see everything your site offers.

---

## Tips for effective navigation

Good navigation can make or break a visitor's experience. Here are some guidelines to keep your site easy to use.

### Keep it simple

Aim for seven items or fewer in your main header navigation. When there are too many options, visitors feel overwhelmed and have a harder time finding what they need. If you have more pages, group related ones under parent pages to create tidy dropdowns.

### Use clear, descriptive page names

Page names like "Services," "About Us," and "Contact" tell visitors exactly what they will find. Avoid clever or vague names that might confuse people. "Our Story" is fine, but "The Journey" might leave visitors guessing.

### Put the most important pages first

Visitors tend to notice and click on the first and last items in a navigation menu more than the ones in the middle. Put your highest-priority pages at the beginning of the list.

### Mobile navigation

On mobile devices, your navigation menu automatically collapses into a hamburger menu (three horizontal lines). Visitors tap the icon to open the menu. Keyboard visitors press Tab to reach the icon, which shows an outline, and press Space to open the menu. On a phone, a menu item with child pages has a small arrow beside it. Tap it to show the child pages, or reach it with Tab and press Space. Use the responsive preview in the builder to check that your menus are easy to open and read on all screen sizes.

### Active page highlighting

The current page has a line under its name in the header menu, the phone menu and the footer menu, so visitors always know where they are on your site. When a visitor is on a page under a menu item, that item has the line too. The line uses the color of the menu's words, so it fits every theme. There is nothing to set up.

### Do not hide important pages

If a page is important to your visitors or your business, make sure it is visible in at least one navigation menu. A page that exists but cannot be found from any menu is essentially invisible to most visitors.

### Check the Include on sitemap setting

For search engine visibility, make sure your important pages have the **Include on Sitemap** checkbox checked in their menu visibility settings. This helps search engines discover and index your content.

---

## Next steps

- **[Managing pages in the builder](page-management.md)**: Learn how to create pages, set properties, and control menu visibility
- **[Adding components](adding-components.md)**: Add breadcrumbs, sitemaps, and other navigation components
- **[Layouts and structure](layouts-and-structure.md)**: Understand how layouts define your header and footer areas
- **[Responsive design](responsive-design.md)**: Make sure your navigation works well on all screen sizes
