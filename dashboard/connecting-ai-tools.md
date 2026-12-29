# Connecting an AI tool

**Last verified:** 2026-12-28 8:00pm

You can connect an AI assistant, like Claude Desktop, Claude Code, or Cursor, directly to your WebNesting workspace. Once connected, you can ask the AI to look things up and make changes for you in plain language: "list my draft articles," "create a new event for next Friday," "what's my current usage this month." The AI works **as you**, with **your** permissions, and never sees your password.

This is free. Using an AI assistant does not put you on the paid API plan.

WebNesting has no AI of its own, and we do not train AI on your content. Your AI app reads what you ask it to read, and that app's own terms cover what it does with it.

---

## What you'll need

- An AI app that supports connectors (Claude Desktop, Claude Code, Cursor, the Claude Code VS Code extension, or any MCP-compatible client).
- Your WebNesting sign-in.
- Your WebNesting connection address:

  **`https://webnesting.app/mcp`**

---

## Connecting

The exact button labels vary by app, but the flow is always the same:

1. In your AI app, open its **Connectors** (sometimes called "MCP servers" or "Integrations") settings and choose to **add a connector**.
2. Paste the WebNesting address: `https://webnesting.app/mcp`.
3. Your browser opens to **WebNesting**. Sign in the way you normally do (your browser may already have you signed in).
4. You'll see a short approval screen titled **Connect {your AI app}**. It says the app wants to connect and act as you, with your account and your permissions. Check the web address beside the name: that is where your approval goes, and any app can choose its own name. An app on your own computer says so. Pick **which workspaces** the AI may access. Tick one or several. If you only have one workspace, it's selected for you.
5. Click **Connect {your AI app}**. A page says **You're connected**, and you can return to your AI app, which is now linked. That's it: no token to copy, nothing to keep secret.

![The approval screen, with its list of workspaces and the Example workspace ticked in orange](../images/dashboard/connecting-ai-tools-approval-screen.png)

Changed your mind, or don't recognize the app asking? Click **Cancel** instead. You're sent back to the AI app, nothing is connected, and the app is told you said no.

> **Tip:** start a new conversation in your AI app and ask "what can you do in WebNesting?"; it will tell you which workspaces and sites it can reach and what it's allowed to do.

---

## What "Acts as You" means

The AI is signed in as **your** WebNesting account, so:

- **It can only do what you can do.** If you can't edit a site, neither can the AI. If your access changes later, the AI's access changes with it, instantly.
- **It meets the same account and billing checks as you.** Your email address must be verified, as it must be for the dashboard. If a product's plan goes on hold for an unpaid invoice, the AI can still read that product but cannot change it, and it gives you the link to the **Billing** page.
- **It only touches the workspaces you picked** when connecting, or later on **Connected Apps**. It can never reach a workspace you didn't select, and never one you're not a member of. You can also limit it to some of a workspace's sites.
- **Your changes are labeled.** Anything the AI does shows up in your **Activity Log** marked with the app that made it and its address, for example "via Claude (claude.ai)", right next to changes you made yourself in the browser.
- **Teammates in the builder see the AI work.** When the AI changes a page someone has open in the builder, they see the change live, with a chip that names the AI. They can revert its last change or pause AI edits on that page. See [When an AI Tool Edits the Page](../website-builder/builder-overview.md#when-an-ai-tool-edits-the-page).

---

## What an AI tool can and can't do

**It can:**

- Read your content, sites, contacts, usage, and billing summary. It is told your timezone and each site's, so when it tells you when something happened, it can say it in your time.
- Tell you where your website bandwidth went this month, with the same numbers as the **Usage** page: the GB your sites sent so far, the GB for each site and the 10 files that sent the most. With an Enterprise contract, it also tells you the free GB you have left. It also tells you when video playback on your sites is paused for billing, and why. You need permission to view billing information, the same as for the Billing page.
- Create and update content: pages, articles, events, products, and other module records. It needs your yes first when a change would delete or unlink items inside a record, such as some of an event's dates or a page's sub-pages, or would send a form's answers to a new email address or web address. It changes records of another module, such as the pages that use a layout, one at a time.
- Turn on a content module for a site, but only after it shows you the monthly price and you say yes.
- Delete a record, but only after it describes what will be removed and you confirm. If the record changes after you said yes, the AI has to show it to you again.
- Work with your contacts, companies, lists and tags; your Marketing campaigns, automations and templates; your Helpdesk tickets and settings; your Tasks projects, tasks and time; and your Internal Docs: the same things you can do on those pages.
- Change an element on a page, a layout, a synced section or an email that is built in the builder: its text, its settings, or its HTML. Anyone with that page open in the builder sees the change as it happens. They can revert it or pause AI edits on that page. While a page is paused, the AI can't change its elements and their styles, its text in any language, its settings, its custom code or the synced sections on it, and it tells you so.
- Add, move, copy, group, ungroup and remove elements on a page, a layout, a synced section or an email built in the builder, one at a time, the way you do with the Add panel, by dragging, or with **Duplicate**, **Group**, **Ungroup** and **Delete**. A new element comes with the same starting content as one you drop in yourself. Removing an element needs your yes first, after the AI tells you what goes. Anyone with the page open sees each change at once and can revert it.
- Fill a synced section and place it on your pages, even before the synced section's first publish. A placed synced section shows what you last published in it, and a change to the synced section shows everywhere it is placed. A synced section has one content for every place it is used.
- Add a ready-made section to a page, a layout or a synced section in one step, such as **Customer reviews**: a heading and three reviews in a grid. It lists the sections WebNesting offers on every site, the ones your theme brings and the ones your team saved, and adds the one you pick with its designed content. Then it changes the words and pictures to yours. Anyone with that page open in the builder sees the section arrive and can revert it.
- Read a whole page, layout, synced section or email built in the builder, rewrite it, and save it back as a draft, but only after it lists what it will add, change and remove, and you say yes. Anyone with it open in the builder sees the change at once and can revert it. Something a teammate adds after the AI showed you its plan stays, unless you approve a new plan that removes it.
- Read your site's styles (what the builder's Style panel sets, such as colors, text sizes, spacing and borders, and the values for each screen size) and change them, but only after it lists how many settings it will add, change and remove, and you say yes.
  - It changes only the styles it names, and it tells you when a change can affect other pages too. It cannot change the styles of an element on a page someone paused; a class style, which other pages share, can still change.
  - Anyone with the builder open sees the new look at once and can revert it. This is how an AI can copy a page's design from one of your sites to another.
- List the animations your elements can use and the three moments they can play (**Always**, **When it scrolls into view** and **On hover**, the same choices as the **Motion** section in the **Styles** panel), and see where each of your own animations (your **Keyframes**) is used: on which element, on which page, and whether it plays as an entrance effect or from a style.
  - It can give an element an effect and a moment, and you see the same row in its **Motion** section. It can rename one of your keyframes, and every element and style that uses it follows the new name, so nothing stops moving.
  - Anyone with the builder open sees the new name at once.
  - If some elements could not follow, the AI tells you how many, and asking it again finishes them.
- Look at a page. It takes a picture of the page at desktop, tablet or phone width, as your draft or as published, and sees what your visitors would see.
  - It can look at the page in light or dark mode, so it can check a theme's dark colors without changing what your visitors see.
  - A long page comes as several pictures, from top to bottom.
  - Code from an HTML component shows as a placeholder until the page is published.
  - It can also check the page, as the builder's **Full report** does, see which parts of the page fail a check and why (for example, which text is too light on its background), and list the colors and sizes set as fixed values instead of your theme's settings, so it can fix them.
  - Each answer has a link to the page in the builder. Each person can run 10 checks an hour, shared with the **Full report** button, and the AI can take 120 pictures an hour.
- Check a page. When it changes a page, its answer includes the site checks for that page, set by your site's level (Off, Standard or Strict). A change that applies to the whole site, such as a redirect, checks your home page and says so. It can also check any page when asked, as a draft or as published. If the checks are still running, it asks again a few seconds later. Your change stays saved whatever the checks find.
- Finish its work on a page only after the checks. When it is done with a page, the checks run on your draft:
  - No issues, or site checks **Off**: its work on the page is finished.
  - **Strict**, with a serious issue open: it cannot finish. It fixes the issues first, even on a draft.
  - Any other issue: the AI asks you, and only you can answer. You see "Fix these 2 issues on Home before saving?" with **Fix** and **Keep as is**. Fix sends the AI back to fix them. Keep as is finishes its work, and the Activity Log records that you kept the issues.
  - Your AI app asks the question if it can. If it cannot, or you close its question, WebNesting asks you in two places. A notification comes to your bell, and to your phone or computer when you are away. The builder's top bar on that page shows "An AI asks: fix these 2 issues before saving?" with **Keep as is** and **Fix**. On a phone it is in the **More** menu.
  - If your AI stops for 10 minutes without finishing a page, the top bar shows "An AI left 2 open issues on this page" with **Keep as is**. The line goes when the issues are fixed or you choose Keep as is. If the AI comes back and finishes, the checks decide again.
  - The question shows only to the person the AI works for. Your teammates do not see it.
- Publish a page, layout, synced section or email, after it tells you what goes live and where it shows. Publishing a page also publishes your site's styles, as the **Publish** button does, and takes any elements the AI removed off your live page.
  - At **Standard**, your AI cannot publish a page that has serious site-check issues until you say so. You see "Publish Home with 2 serious issues?" with **Publish anyway** and **Fix first**. Your AI app asks you if it can. If it cannot, WebNesting asks in the bell and in the top bar of that page in the builder.
  - **Publish anyway** lets your AI publish that page once, within 10 minutes. If your AI changes the page after you answer, you are asked again. **Fix first** publishes nothing and sends your AI back to fix the issues.
  - At **Strict**, your AI cannot publish a page with serious issues and no one is asked. To publish a layout, synced section or email, press **Publish** in the builder yourself.
- Read your site's theme, make a custom theme from it with your own colors, and switch your site to a theme, after it tells you that the whole site's look changes and you say yes.
- Do what the buttons on those pages do: add a contact to a list, assign or close a ticket, add an internal note, mark a task done, start a timer, copy a campaign, and more.
- Send a campaign's test email, always to your own email address, never to anyone else.
- Send a campaign, schedule it, pick an A/B test's winning version, email a ticket reply, merge two tags, or remove a contact from a site, but only after it shows you exactly what will happen (who gets the email, what it says, what is removed) and you say yes. If the email or its list of people changes before it goes out, the AI shows you the new version and asks again.
- Make an automation, or change one that is off. Only a person can turn an automation on, start it, or stop its runs.
- Change a campaign that is scheduled or sending. This also needs your yes. While a campaign is scheduled or an automation is on, the AI also asks before it changes an email template, a list's rules, the sender or the Helpdesk's automatic reply. It cannot edit the design of an email that a scheduled campaign or a running automation sends. It tells you to unschedule the campaign or turn the automation off first.
- Set a contact who unsubscribed, or who never agreed, back to **Subscribed**, but only after it shows you when and why they left and you confirm that they asked to join again. It also asks before it marks a ticket solved when that emails the customer, and before it changes double opt-in or the address in your emails.
- Read your Helpdesk, Tasks and campaign reports, and your Activity Log. A change the AI makes shows in the Activity Log with the name of the AI app and its address, for example "via Claude (claude.ai)".
- Read and change your Site Settings: your social links, search and sharing text, Google tracking IDs, site messages, and your site's time zone. It sees the same settings you see in **Settings** and changes them one at a time by name. A secret, such as an ad platform token, is never shown to it. Plain words, such as your business name and your search title and description, change at once. Any other setting, such as a tracking ID, your site's status, the cookie banner or the time zone, needs your yes first. The AI shows you each setting's value now and its new value.
- List the [comments on your blog posts](../content-modules/blog-comments.md), and approve, answer, delete or mark one as spam, but only after it shows you the comment and you say yes.
- List the [ticket orders](../content-modules/sell-tickets.md) of an event and check in a ticket. It can also refund an order or a ticket, send tickets again and cancel a showing, but only after it shows you who and how much, and you say yes.
- See how far the students of an [online course](../content-modules/sell-an-online-course.md) are. It can also enrol a student or refund a purchase, but only after it shows you who and how much, and you say yes.
- Add, change and list your **URLs and Redirects**: send an old address to a new page, show a page at a second address, or send visitors to another website. It checks that the page exists and that an outside address is a full web address, so a redirect never silently does nothing. It asks for your yes first when a redirect sends visitors to another website, takes addresses offline, or hides a live page.
- Add or remove a language of your site, or change its main language, after it shows you what changes and you say yes.
- Work in a micro site. Name the micro site and the AI reads and changes that micro site's pages, entries, settings, redirects, custom code, theme and Builder content.
  - Leave the micro site out and it works in the main site. It can list your micro sites.
  - It can also change a main site entry for one micro site, hide it there, show it again, or go back to the main site's version, like the row menu in a micro site's list.
  - It can also show you a picture of a micro site's page with that micro site's look, search one micro site, and copy the theme a micro site wears.
  - If your role works in only some micro sites, the AI works in only those.
- Remove a redirect, but only after it shows you the rule and you say yes. A removed redirect cannot be brought back, but the AI can add it again.
- Build your own collections on a site's **Custom Fields** page, such as "Menu Items" or "Team Members": create one, rename it, choose how its records list, and add or change its fields. Then it can add records to it, each with its own photo, and build a page that lists them, such as a menu page that shows every dish with its photo and price. When you change a record later, the page shows the change with no new publish.
- Add fields of your own to contacts, companies, campaigns, Helpdesk tickets, internal docs, projects and tasks, and fill them in on those records. This needs the workspace **Settings** permission, the same as the workspace **Custom Fields** page.
- Remove a field or delete a whole collection, but only after it shows you what goes, and how many records the collection holds, and you say yes. A removed field does not come back. A deleted collection stays in the trash of the **Custom Fields** page for 30 days. A collection that belongs to a module, and the built-in workspace tables such as Contacts, cannot be deleted.
- Create a new site, after it shows you the name and address and you say yes. Setting the site up takes a few minutes.
- Add a picture to your **Files** from its web address. Ask for this only for a picture you have the right to use. The AI can give it alt text and put it in one of your folders or in one site's files. The same picture added twice is kept once.
- Find the pictures in your **Files** that still need alt text, and change a picture: its alt text, title, description (the caption shown with it on your site), link (the page it opens), whether it is decorative (screen readers skip it) and where it crops from. The change shows on your site within a few seconds. It needs your permission to edit files, the same as changing them yourself.
- Turn on a workspace product, such as Helpdesk or Tasks, but only after it shows you the monthly price and you say yes.
- Tell WebNesting when the builder could not do what you asked. When your AI adds its own style rules, a Style or an HTML component, or cannot do something at all, it sends us a short report and tells you it did. The report names you, your site and your AI app, and goes only to WebNesting's support team. See [Telling us what the builder can't do](../website-builder/telling-us-what-the-builder-cannot-do.md).

**It can't** (these always stay in your hands):

- Delete a site.
- Change members, roles, or permissions.
- Change billing or payment details.
- Turn off a module or a workspace product.
- Disconnect an AI tool from your account.

For any of those, the AI won't act: it will hand you a direct link to the right page in WebNesting so you can do it yourself.

---

## Ready-made requests

WebNesting gives your AI app a few ready-made requests. Each one tells your AI, step by step, how to do a job well in WebNesting. Your AI does the work, and nothing happens until you start one.

- **Build a website.** Describe your business in a sentence or two.
  - Your AI plans the pages and what goes on each, builds them with the builder's own elements and writes the words, then makes your look (colors, spacing, text sizes), and checks every page at desktop and phone width.
  - For photos, it uses your own pictures in **Files** first.
  - If none fit, it can add a photo from a web address that you have the right to use, and it gives every picture a description. It does not make up facts you did not give, such as opening hours, prices or a phone number. It marks them for you to fill in.
  - It publishes nothing until you say so.
- **Add a section to a page.** Say what the section is for and where it goes. If a ready-made section fits, your AI starts from it; else it builds the section. Either way it matches the rest of the page.
- **Fill in missing alt text.** Your AI finds every picture in your **Files** with no alt text, looks at each one and writes its alt text. A picture that only adds looks, such as a texture or a divider, it marks decorative instead, and it tells you which ones. Name a folder to do only that folder.
- **Restyle a page.** Say how you want it to look, for example "warmer and more rustic". Your AI changes only the look, never your words or the page's layout. A new theme changes every page of your site, so your AI tells you first.
- **Write a page in another language.** Name the page and the language, for example French. Your AI saves the translated text in the same page, in that language. The page keeps its sections and look. It tells you which phrases a native speaker should check. It publishes nothing: you review the text and publish the page. You can also ask it to mark a language version as up to date after the main text changed.

**Where to find them:** in your AI app's list of commands or prompts. In Claude Code they are slash commands, such as `/mcp__webnesting__build_site` (the middle part is the name you gave the connection). If your app takes one word for each box, type your full description anyway: your AI reads everything you typed.

You do not have to use them. If you just ask your AI to build you a site, it follows the same order: first the pages and their words, then the look, then a check of every page.

At the end of **Build a website**, **Add a section** and **Restyle a page**, your AI reports to WebNesting anything it built with its own code, and anything it could not do. It tells you when it sends a report.

Your AI can also read your theme's settings list (the colors, spacing, text sizes, corners, shadows and fonts a theme sets). With it, your AI styles pages with your theme's values instead of fixed ones, so your pages follow when you change your theme.

---

## Using an AI app that only supports local connectors

Some older AI apps can only connect to tools running on your own computer (a "stdio" connector) and can't add a web address directly. For those, a small free open-source helper called **`mcp-remote`** bridges the gap: it runs locally and forwards to `https://webnesting.app/mcp`, handling the sign-in for you. Most current apps (Claude Desktop, Claude Code, Cursor) support web connectors directly and don't need it.

---

## Connecting the WebNesting CLI with a code

The WebNesting CLI (a program you run in a terminal) signs in with a code instead of a browser window.

> **Warning:** Approve only a code from a program you started yourself. Someone who sends you a code can get access to your account.

1. Start the sign-in in the CLI. It shows an 8-letter code and a web address.
2. Open the address in your browser, and sign in to WebNesting if asked.
3. Type the code in **Code**, then select **Continue**. Capitals, spaces and the dash do not matter.
4. Check the program name and the country the request came from.
5. Choose the workspaces the CLI may use.
6. Select **Approve**. To connect nothing, select **Deny**.

The CLI connects within a few seconds. A code works once, for 10 minutes. If the page says the code does not work, start the sign-in again in the CLI to get a new code.

WebNesting emails you after each approval, as for any AI tool. The CLI shows in **Connected Apps**, and you disconnect it there. If the CLI never uses a code you approved, that connection ends on its own after the code runs out.

---

## Changing which workspaces and sites an app can reach

You can add or remove workspaces, and choose sites, without connecting the app again.

1. Click your avatar in the top-right corner of any page and choose **Manage Account**.
2. Select **Connected Apps**.
3. Open the menu at the end of the app's row and choose **Change Access**.
4. Tick each workspace the app may use. Keep at least one.
5. For a workspace with sites, choose **All sites, including new ones** or **Only the sites I choose**.
6. If you limit the sites, tick each site the app may work in.
7. Select **Save**.

The app uses its new access on its next request. On the Connected Apps page, a workspace with a site limit shows "(some sites)" after its name. The Activity Log of each workspace you changed records it, for example: Changed which sites of this workspace the app "Claude" can reach.

With no site ticked, the app can still use the workspace's other tools, such as contacts, but no site. If the app makes a new site for you in a workspace with a site limit, that site is added to its sites. If the app does not show its site tools after a change, start a new chat in the app.

---

## Disconnecting

Your account has a **Connected Apps** page with every AI tool you connected. It shows the web address each one connected from, the workspaces it can reach, when it was last used and when you connected it. The name is the one you approved. If the app gives itself another name later, that name stands beside it. To give an app less access without ending it, use **Change Access** (see above). Nobody else in your workspace sees your list, and you don't see theirs.

1. Click your avatar in the top-right corner of any page and choose **Manage Account**.
2. Select **Connected Apps**.
3. Open the menu at the end of the app's row and choose **Disconnect**.
4. Select **Disconnect** again to confirm.

The Activity Log of each workspace the app could reach records the end of the connection, for example: Disconnected the app "Claude". The app stops working on its next request. Your other connections and your own sign-in stay as they are. If you have two or more apps, **Disconnect All** cuts them all at once.

![The Connected Apps page with two AI tools, the workspaces each can reach and when each was last used](../images/dashboard/connecting-ai-tools-connected-apps.png)

### The email after each new connection

Each time someone approves an AI tool from your account, WebNesting emails you. The email gives the name the tool uses, the web address it connected from, the time, and a button to **Connected Apps**. Any tool can choose its own name, so check the address too. A tool that runs on a computer shows `localhost` or `127.0.0.1` as its address.

If you did not approve the tool, use the link in the email to reset your password. A reset signs you out on every device and disconnects every AI tool.

### Good to know

- The **Last used** time can be up to an hour behind.
- Signing out leaves your AI tools connected, on one device or everywhere. If you lost a laptop or stopped trusting a tool, disconnect it on this page.
- Resetting a forgotten password disconnects every AI tool. When you change your password on the **Security** page, you choose: the box **Also disconnect my AI tools** is on until you turn it off. You can connect each tool again later.
- Some AI apps cancel the connection when you remove the connector inside the app, and some don't. If the app is still in your list afterwards, disconnect it here.
- A connection nobody uses for 30 days stops working, and it leaves this list. To use the app again, connect it and approve it again.

---

## Frequently asked

**Is this the same as the API plan?**
No. Connecting an AI tool this way is free. The paid **API Access** plan is a separate product for developers who paste an access token into their own code.

**Can a teammate's AI tool act as me?**
No. Each connection is signed in as the person who approved it, acting only as themselves. There's no way to connect an AI tool "as" someone else.

**What if I leave the workspace?**
The connection stops working; it only ever had your access, so when your access ends, so does the AI's.
