# Micro sites

**Last verified:** 2026-12-23 1:20am

A micro site is a small site inside your main site. It has its own address and its own home page. Use one for a campaign or a branch office. This guide shows how to add, change and remove micro sites.

Turn on the Microsites feature first. See [Modules and features](modules-and-features.md).

---

## Add a micro site

1. Open **Site Settings**, then **Micro sites**.
2. Select **New Micro Site**.
3. Type a **Name**. The **Address** fills in from the name. You can change it. A line under the box shows the full web address.
4. If your site has its own domain, you can type a **Subdomain**.
5. Select **Save**.

If your site has its own domain connected (see [Connecting a custom domain](../getting-started/custom-domains.md)), a **Subdomain** such as `business` can give the micro site its own address, like `https://business.example.com`. To turn it on, add the record that **Domains** shows for it at your DNS provider. The address then takes a few minutes to get its security certificate. Until then, the micro site opens at its path, like `example.com/business`. After that, the path sends visitors to the subdomain. The micro site's menus, language links, search engine address and sitemap then use the subdomain too.

A new micro site uses the main site's theme. To pick another theme, open the micro site again and select the **Theme** row. It opens **Appearance**, then **Theme**, for that micro site. The row shows the name of the theme the micro site uses now.

The micro site gets a draft home page with its own header and footer. They start as a copy of the main site's. A short message confirms the micro site was added. Its page then shows a notice with a **Build Home Page** button. Select the button to open the builder on that micro site. The notice stays until you publish the home page.

If a save says an address or name is already in use, pick another one. When a micro site has it, the message names that micro site.

If a save says "Another address change is in progress for this site. Try again in a moment.", someone else is saving an address at the same time. Your change is not saved. Save again after a few seconds.

---

## Change the address

You can change the **Address** at any time. Each old address then sends visitors to the same page at the new address, and your redirects follow.

An address has 2 to 40 lowercase letters, numbers or dashes, like `business`. It cannot match a language code such as `fr` or `pt-br`, even for a language your site does not use yet. It also cannot match the address of a main site page, or a word your site already uses, such as `main` or `all`.

---

## Put the micro sites in order

Drag a row by its handle. The switch above your CMS pages shows the micro sites in this order.

---

## Open a micro site

Select **Open** on a row, or select its address in the list. The micro site opens in a new tab. **Open** and the address link appear once the home page is published. The **Status** column says **Draft** until then, and **Live** after.

---

## Show a main site page in a micro site

1. Pick the micro site in the switch at the top of the CMS.
2. Open **Pages**.
3. Select **Add a Main Site Page**.
4. Choose a page and select **Add Page**.

The page shows at the micro site's address, for example `/business/about`, with the micro site's look and menu. The list marks the row **From main site**. Languages carry over: `/business/fr/about` shows the French version. The page sits in the top level of the micro site's menu. Its own sub-pages do not show in the sub-navigation.

Search engines get the main site's address as the original. Select **Edit Main Site Page** in the row menu to change the page. It opens the main site page. Select **Remove from This Micro Site** to stop showing the page there. The main page stays.

You cannot add a page when the micro site already has a page at the same address. The page's address in the micro site can be at most 255 characters long. This limit also applies when you later rename the main site page.

When you rename or move the main site page, its micro site address changes with it. This also happens while the Microsites feature is off. A micro site in the trash gets the new addresses when you restore it, unless another page took an address in the meantime.

---

## Remove a micro site

1. Select the row menu, then **Remove**. The menu at the top of the micro site's page has **Remove** too. A box asks "Remove" with the micro site's name.
2. Pick what happens to its pages and entries:
   - **Keep its pages and entries.** They move to the main site. The home page keeps the micro site's address, such as `/business`, and each old address sends visitors to its page. If the main site already has a page with the same address, the moved page gets -2 at the end of its address.
   - **Delete its pages and entries.** They go to the trash, and the micro site's address and every address under it show Page Not Found. Redirects of your main site that lead there show it too, until you restore the micro site.
3. Select **Remove**. The button works after you pick one of the two choices.

Either way, the micro site's theme files are removed. Its settings, redirects and saved sections go too, along with its **Hidden here** choices. Restoring its pages and entries does not bring them back.

---

## Work in one micro site

A switch at the top of the CMS lists **Main site**, each micro site and **All sites**, after the label **Editing**. Pick one, and every list shows only what belongs to it.

The switch lists **Main site** and each micro site under **Edit in**. It lists **All sites** under **Browse only**. While you pick **All sites**, the label reads **Viewing**.

- **All sites** shows everything and adds a **Site** column with the owner of each item.
  - You cannot change or sort items under **All sites**, so the list has no checkboxes or drag handles.
  - **New** there makes the item in the main site, and a note above the list says so. Each row there has a **Sharing** label.
  - An item of the main site says **From main site**, **Changed in 1 micro site** or **Hidden in 1 micro site**.
  - A micro site's own version of an item says **Micro site version**.
  - An item made for one micro site says **Only in a micro site**. The **Sharing** filter has one choice for each label.
- Pages, entries and settings you add while a micro site is picked belong to that micro site.
- When you turn the Microsites feature off, your micro sites and their content stay stored. Your site shows the main site only, and turning the feature on again brings them back.

---

## Share entries with the main site

Modules with no pages of their own, such as Events, Testimonials and FAQs, can show main site entries in a micro site. Pick the micro site in the switch, then open the module. Each main site entry says **From main site**.

Use the row menu to change what the micro site shows:

- **Change for This Micro Site** makes a copy for this micro site.
  - The row says **Changed here** once the copy holds a change of your own, and **From main site** until then.
  - A field you leave empty keeps the main site's text. Select **Change Here** on a field to set your own. The page title also has a **Changed here** tag.
  - A changed field, or a changed link to another list, has a **Changed here** tag, a "Main site:" line with the main site's text, and a button named after the field, such as **Use the Main Site's Question**.
  - An empty text box has a "Main site:" line with the main site's text under it.
  - A rich text field such as an FAQ answer shows it the same way, under the editor, with **Show All** for a long text.
  - Select the button to go back to the main site's version.
- **Hide Here** hides the entry in this micro site, and the row says **Hidden here**. The main site keeps the entry. **Show Here** brings it back.
- **Go Back to Main Site** asks first, then moves your changed version to the Trash, and the micro site uses the main entry again. **Undo** in the message brings your version back. A changed entry has no **Delete**, so use this to remove your version.
- **Edit in Main Site** opens the main site entry in the main site. A change there shows on the main site and in every micro site. Publish the entry or take it offline in the main site too.

An entry you add while a micro site is picked says **Only here**, and the main site never shows it.

A micro site keeps its changed version and its **Hidden here** choice when the main site entry goes to the Trash, goes offline or is published again. While the main entry is offline, the micro site's pages do not show its changed version. When you empty the Trash, each changed version stays in its micro site as **Only here**, with the values it showed. A micro site holds one changed version of an entry at a time: to restore an older one from the Trash, select **Go Back to Main Site** on the current one first.

To show only the micro site's own entries in one module, open the module in the micro site and turn off the **Show main site entries in** switch in the box above the list.

The list then shows the entries made for the micro site and the main entries you changed for it. If the switch is off and the micro site has no entries of its own yet, the list says so. It offers **Show Main Site Entries** and a button to add a new entry.

A main entry you opened to change but left as it was goes back to the main site's version, because it holds no change. The switch changes your live micro site, and a line under it confirms each change.

An entry you hid shows **Hidden here** as its status. Turn it on again to show the main entries.

Pages and forms do not share this way. To show a main site page, use **Add a Main Site Page**. A form entry records the micro site its form was on.

---

## Settings and look in a micro site

A micro site uses the main site's settings until you change one. See [Settings in a micro site](site-settings.md#settings-in-a-micro-site). Settings that apply to the whole site, such as site status, are read only here.

With a micro site picked, open **Site Settings**, then **Appearance**, then **Theme**, and choose a theme. The micro site gets its own look, including its own header, footer and announcement bar. The main site keeps its theme.

A micro site with no theme of its own shows "Same as main site" on the Theme page. Change its colors or fonts under Color Mode or in the theme editor, and the micro site gets its own copy when you save. The main site stays as it is. Click "Use the Main Site's Theme" to put the micro site back on the main theme.

Settings has an Email page with a Sender name. A form notification comes from the name of the micro site the entry was sent to. If that micro site has no Sender name, the mail uses the main site's, then the name of the site itself. The sending address stays the same.

A micro site has its own **Code from Other Services**. Code you add there, in any language, runs only on that micro site's pages, and the main site's code does not run on them. The Security Policy mode (Report only or Enforce) is one setting for the whole site, which you switch in the main site.

---

## Let a role work in some micro sites only

Go to **Settings → Members & Permissions**, open the **Roles** tab, click a role, pick the site at the top right, then use **Where this role can work**. See [Team and permissions](team-and-permissions.md#limit-a-role-to-some-micro-sites).

A person with a limited role sees only their own micro sites in the Micro sites list and cannot rename or remove any other. Search and the all-sites dashboard leave out a site whose main site the role does not allow.

---

## Use an AI tool with micro sites

An AI tool can list your micro sites. Name a micro site, and the tool can read and change its pages, entries and settings. It can also change, hide or reset an entry for a micro site. See [Connecting an AI tool](connecting-ai-tools.md).
