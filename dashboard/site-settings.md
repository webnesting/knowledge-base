# Site settings

**Last verified:** 2026-12-28 8:42am

Site Settings is where you control the behind-the-scenes details of your website: things like your logo, search engine preferences, analytics, and social media links. Most of these are "set it and forget it" options that you configure once when you build your site.

---

## Where to find Site Settings

1. Open your WebNesting dashboard.
2. In the site menu, open **Site Settings** and click **Site Settings**.
3. The page groups its settings in cards: **Your site**, **Legal**, **Appearance**, **Content**, **Connections** and **Advanced**. Click a card to open that page.

![The site menu with Site Settings open and Site Settings ringed](../images/dashboard/site-settings-site-menu.png)

![The Site Settings page with its cards for Site Configuration, SEO Defaults, Policies, Theme and more](../images/dashboard/site-settings.png)

Each page has its own **Save Changes** button. A **Site Settings** link at the top of each page takes you back to this list.

Most settings have one short line of help. Where there is more to know, an info icon stands beside the name of the setting. Point at it, tap it, or reach it with the **Tab** key to read all of it.

---

## Site timezone

Your site's timezone decides which days this site counts in: the days its analytics, form reports and published dates use, and it is the clock your pages show dates and times in, like a post's publish date. To change it, open **Site Settings**, click **Site Configuration**, and scroll to the **Time Zone** section.

- **Use the workspace time zone** (the default for every new site): the site follows your workspace's timezone, and changes with it.
- **A specific time zone**: pick one when this site serves customers somewhere else, for example a client's site in another country.

Click **Save Changes** to apply it. Team members who haven't set a timezone on their own profile also see this site's times in it.

---

## Clear cache

Your site updates by itself after each save, so you do not need to clear anything. Use **Clear Cache** only when a page still looks out of date.

1. Open **Site Settings**.
2. Scroll to **Clear Cache** at the bottom of the page.
3. Click **Clear Cache**.
4. Wait up to about 30 seconds. The page shows "Clearing, this takes up to about 30 seconds".

To clear one page, open **Pages**, click the three dots on its row and choose **Clear Page Cache**. The choice shows only for published pages.

You can clear the whole site once a minute. If you try again sooner, WebNesting asks you to wait. You see these buttons only if you can edit pages.

---

## Languages

Your site can be written in one language or in several. Any language can be the main language, and you can add as many other languages as you want.

**Site language**

The **Site language** is the language your site is written in. You choose it when you create the site. Open **Site Settings**, then **Site Configuration**, to see it. Browsers, screen readers and search engines read your pages in this language. While your site has one language, you can change it there. With more languages, use **Make Main Language** on the Languages list (see below).

**More languages**

To add more languages, turn on the **Languages** module. It is off by default. It takes no module slot. Your plan sets how many extra languages a site can have; see [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes). Open **Site Settings**, then **Modules**, and turn on **Languages**.

Then open **Languages** in the site menu. The list shows each language, with a **Main language** column. Click **+ New Language**, pick a language, and click **Create**. Each language other than the main one gets its own address, like `/fr`. The **Language** switch at the top then lists every language.

![The Languages list with English as the main language, and Spanish added](../images/dashboard/site-settings-languages.png)

If the module is off, your site has one language. Adding a language then says **Turn on Languages to add more languages.**

Each language you add gets its own address. Your main language stays at the root (`/about`), and a second language sits under its code (`/fr/about` for French). Adding a language never changes your existing addresses.

**What visitors see in a language**

- A page you have written in that language shows that text at the language address.
- A page with no text in that language shows your main language text at the language address, so a visitor never lands on "page not found". The header, menus and footer are in the visitor's language. Search engines are told that the main language page is the one to list.
- Your menus, breadcrumbs and lists of articles show each page in the visitor's language where text exists. Where it does not, they show the main language text.
- When you are signed in and open a page that has no text in that language, a small bar at the top says so. Visitors never see it.

**Change the main language**

1. Open **Languages** in the site menu.
2. On the language you want, click **Make Main Language**.
3. Read the count. If texts are missing, the window lists where they are: pages, the header and footer, forms, settings. Click a place to open it, or close the window with the **X**.
4. Write the missing texts in that language, then click **Make Main Language** again.
5. Read what changes, then click **Make Main Language** to confirm.

Every page, article, setting and piece of code keeps its text in each language. Only which language is the main one changes. The layout stays the same. The main language moves to the root address (`/about`), and the old main language moves under its code (`/en/about`). Each old address sends visitors to its new one, so links and search results keep working.

Your redirects to a page that moved point at its new address. While the change runs, the builder closes and opens again with the new text. A page you save during the change says "Your site is being updated, so nothing was changed. Try again in a minute." An entry or setting you save during the change keeps your text, and the change moves it too.

If the change fails, your site stays as it was.

**Things to know**

- Removing a language keeps its text. The language stops showing, and its addresses show "page not found", until you add the language back.
- Turning the **Languages** module off gives your site one language. Addresses such as `/fr/about` show "page not found". Your text stays stored. Turn the module on again to get it back.
- Your site does not switch language by itself from the visitor's browser. Visitors choose their language, or search engines send them to it.

**Multiple languages in your settings**

With more than one language, these settings have a **Language** menu at the top of the page. Pick a language to write its words:

- **Site Messages:** the maintenance message.
- **SEO Settings:** the title and description search engines show.

A box you leave empty shows your main language's words. They stand in the box in gray, as a hint, until you enter your own. The line beside **Save Changes** names the language you save in, for example **Saving in German**. Empty link words show "Learn more" in the visitor's language. Removing a language keeps what you wrote for it.

The header and footer each language shows are picked in the builder, with their words and the announcement bar. See [Your own header and footer](../website-builder/your-own-header-and-footer.md#show-another-header-in-another-language).

To write pages in another language, see [Publishing Your Site in More Than One Language](managing-pages.md#publishing-your-site-in-more-than-one-language).

---

## SEO settings

SEO stands for Search Engine Optimization. These settings help search engines like Google understand your site and display it correctly in search results.

All of these live on the **SEO Defaults** page: go to **Site Settings** and click **SEO Defaults**.

On a free site that is not live yet, this page says "Works once your site is live." You can fill it in and save it now. It starts working when you go live.

![The SEO Defaults page with the Title, Description and Image fields and a preview of the search result](../images/dashboard/site-settings-seo-defaults.png)

### Title

This is the name that appears in browser tabs and in search engine results for pages that do not have their own **SEO Title**.

- With `{{ page.title }}` in it, every page uses it, and each page shows its own name there.
- Without `{{ page.title }}`, only your homepage uses it. Every other page shows its title and your site name, for example "About Us | Smith & Co. Accounting".
- While you leave this title and the name of your homepage as a new site starts with them, your homepage shows your site name and your city and region, for example "Smith & Co. Accounting | Portland, OR". With no city and no region filled in, it shows your homepage's name and your site name, for example "Homepage | Smith & Co. Accounting". A title or a homepage name you wrote yourself always stays.

1. On the **SEO Defaults** page, find the **Title** field.
2. Enter a clear, descriptive title for your website. For example: "Smith & Co. Accounting - Tax Services in Portland."
3. Save your changes.

You can insert your site's name, the current page's title or a detail of your business automatically. Click **Insert Field** above the box and pick one, or type its code, such as `{{ site.name }}` or `{{ page.title }}`. When you click outside the box, you see the real words in place of the code. A detail that you have not filled in yet shows its name in a small blue label. For example, `{{ page.title }} | {{ site.name }}` shows as "About Us | Smith & Co. Accounting" on your About Us page. A new site starts with this one. To name your service and your place, type `Tax Services, {{ business.place }} | {{ site.name }}`. It shows as "Tax Services, Portland, OR | Smith & Co. Accounting". When a value is blank, the comma, dash or bar beside it goes too, so with no city and no region this one shows as "Tax Services | Smith & Co. Accounting".

A title or description shows the same words to every visitor. `{{ user.first_name or "friend" }}` shows "friend" here, in search results too.

> **Tip:** Keep your title under 60 characters so it does not get cut off in search results.

### Description

This is the short summary that appears below your site's title in search engine results. It helps visitors decide whether to click through to your site. Every page with no **SEO Description** of its own shows this one, your homepage included until you write one for it.

1. On the **SEO Defaults** page, find the **Description** field.
2. Write a brief, compelling description of your website (one to two sentences). The same `{{ site.name }}` and `{{ page.title }}` shortcuts work here.
3. Save your changes.

> **Tip:** Write a description between 120 and 160 characters. Include your most important keywords naturally; do not stuff keywords in unnaturally.

### Previewing how you appear in search

Under the Title, Description and Image fields, **How it looks in search results** shows your site the way it appears in a search engine's results: the web address, the title as a blue link, and the description underneath. It updates as you type, with `{{ site.name }}` and `{{ page.title }}` already filled in with their real values.

- Use **Preview for** to see a different page. Type a part of its name to find it. The title changes with each page's name wherever you used `{{ page.title }}`.
- If a page has its own SEO title or description, the preview shows that instead, and says so; the defaults only apply to pages without their own.
- Titles longer than 60 characters and descriptions longer than 155 are cut off with "…", as search results usually do.

Search engines sometimes shorten or rewrite what they show, so treat the preview as a close guide rather than an exact promise.

### Image (social sharing image)

When someone shares a link to your site on social media (Facebook, LinkedIn, X, etc.), this image appears alongside the link for any page that has no image of its own. It is sometimes called an OG image (Open Graph image).

1. On the **SEO Defaults** page, find the **Image** setting.
2. Click to choose an image from **Files**, or upload a new one.
3. Save your changes.

To use a different picture for one page, open that page and choose a **Share Image** in its **SEO** group. An article, event or product page with no Share Image shows its own picture. Every other page shows the default image above. If you set no default image, a shared link shows text only.

> **Tip:** Use an image that is at least 1200 x 630 pixels for the best results across all platforms.

### Your business in search results

Your homepage can tell search engines who you are, so Google can show your business name, logo and contact details beside your result. WebNesting builds this from settings you already have and the few fields below.

1. On the **SEO Defaults** page, find the **Your business in search results** section.
2. Leave **Show my business details in Google search** on. Turn it off to share nothing from this section with search engines.
3. Under **Kind of business**, choose the kind that fits you. The list has 42 kinds, such as **Restaurant or cafe**, **Dentist**, **Electrician**, **Lawyer or law firm**, **Real estate agent**, **Shop or store** and **Online shop**. Type in the list to find yours. Choose **Local business** if customers visit you or you serve your area and no other kind fits.
4. Add your **Logo**. Without one, search engines use your site logo, then your site icon. A square picture at least 112 pixels wide works best.
5. Fill in your **Phone number**, **Email address** and address. Your site shows them, and search engines get them too. Pick your **Country** from the list, which shows country names in your language. Leave a field blank to share nothing for it.
6. Under **Opening hours**, switch on each day you are open and set the times.
   - Your site shows these hours, and search engines get them too.
   - On a narrow screen, **Add Hours** sits under the day's last set of times.
   - Click **Add Hours** for a second set of times on the same day, such as after a lunch break.
   - The new set starts when the day's last set ends and lasts one hour, so you only change the times.
   - To remove a second or later set, click the trash can beside it.
   - **Add Hours** turns gray when the day already runs to midnight (11:59 PM).
   - A set of times cannot run past midnight, so split it into two days.
   - If two sets overlap or a time is empty, **Save Changes** shows the problem in red under that day and marks only the times to fix.
7. Add an optional **Hours note**, such as "Closed on public holidays". Enter **Year founded** as a four digit year from 1800 to this year. Your site shows it as "Since 2009". Leave it blank to hide it.
8. Under **Link your social profiles**, choose **Yes, link them** to share the profiles from **Social**, or **No, keep them out**.
9. Save your changes.

Your business name is your **Site name** from Site Configuration. This information appears on your homepage only. Search engines decide whether and when to show it.

### Hiding your site from search engines

If your site is not ready for the public yet (for example, if you are still building it), you can tell search engines not to list any of its pages.

1. On the **SEO Defaults** page, find **Search engine listing**.
2. Click the **Hide my whole site** card. Because this affects every page, WebNesting asks you to confirm before it takes effect.
3. Save your changes.

While it is on, the setting shows a warning reminding you that the site is hidden, and every page of your site carries a "noindex" instruction. Search engines read it on their next visit and take the page out of their results. That can take some weeks. Your `robots.txt` file asks AI crawlers to stay away and closes your files. Visitors can still open the site by typing its address.

![The Search engines choice with List my site and Hide my whole site ringed, above the AI search settings](../images/dashboard/site-settings-hide-from-search.png)

**Important:** Remember to switch this back to **List my site** when your site is ready to launch. If you leave it on, people will not be able to find your site through Google or other search engines.

> **Tip:** This is a request that search engines honor, not a lock. Most major search engines respect it, but it is not a guarantee, and pages already listed can take a while to drop out of results.

### Sitemap address preferences

A sitemap is a file that lists all the pages on your site (at `example.com/sitemap.xml`). Search engines use it to find and index your content more efficiently. WebNesting generates it for you automatically and keeps it up to date whenever you add, change, or remove pages.

Two on/off switches control how the addresses inside it are written:

- **Use https links in your sitemap**: leave this on if your site uses a secure `https://` address (almost all do).
- **Start sitemap links with "www."**: turn this on only if your site's address includes `www.`

Pick the form that matches how visitors reach your site so search engines see one consistent address for every page. These two switches only apply while **Always use a secure address?** or **Should your address start with "www."?** on the **Site Configuration** page is set to **Either works**. Otherwise the sitemap follows that choice.

### Publishing a list of your pages for AI assistants (llms.txt)

AI assistants such as ChatGPT, Claude and Gemini can read a short, plain list of your pages. The file is called `llms.txt` and lives at `example.com/llms.txt`. It is off until you turn it on.

1. On the **SEO Defaults** page, find **Publish an llms.txt file**, under **AI search**.
2. Turn it on.
3. Save your changes.

The file holds your site name and description, then one line for each page with its title, its address and the description you wrote for search engines. Pages that belong to a collection, such as blog posts, sit under the collection's name. It lists the same pages as your sitemap, so a page you left out of the sitemap or locked behind a login is not listed. It follows your changes as you publish them.

Visitors see "not found" at that address while the setting is off, while **Search engine listing** is set to **Hide my whole site**, and while a Coming soon page replaces your site.

> **Tip:** Open `example.com/llms.txt` in your browser to see what AI assistants read.

### Choosing which AI crawlers may read your site

AI companies run robots, called crawlers, that read public websites to train their AI. All five crawlers below are allowed until you block them.

1. On the **SEO Defaults** page, find the five "Block" switches under **AI search**.
2. Turn on the switch for each crawler you want to keep out. Block OpenAI (ChatGPT) stops GPTBot. Block Anthropic (Claude) stops ClaudeBot. Block Perplexity stops PerplexityBot. Block Common Crawl stops CCBot, whose public archive many AI companies use.
3. Block Google's AI products (Gemini and Vertex AI) stops Google-Extended. This does not change how your site appears in Google Search.
4. Save your changes.

Your site's `robots.txt` file then asks each blocked crawler to stay away from the whole site. A crawler follows this file by choice, so the file works as a request. While **Search engine listing** is set to **Hide my whole site**, every AI crawler in this list is asked to stay away, and these switches have no effect.

### Connecting Google Search Console

Google Search Console tells Google your site exists and sends it your sitemap. It also shows you the searches that find your site.

1. On the **SEO Defaults** page, find **Connect Google**.
2. Next to **Google Search Console**, press **Connect Google Search Console**.
3. Sign in to Google in the window that opens, and allow access.
4. Wait for the window to close. The badge changes from **Connecting** to **Connected**.

Once connected, the group shows who verified the site and when. It also shows how many pages are in your sitemap and how many Google has indexed, then a table of the top searches of the last 28 days. Each search has its clicks, the times it was shown and its average position. A new site has no searches yet.

If the badge says **Needs attention**, Google could not check your site, and the message says why. A site that is not published yet is a common cause. Publish it, then press **Check Again** to ask Google for fresh numbers. **Turn Off** disconnects your site after you confirm. Your pages stay in Google's results.

**Google Business Profile** sits below it. It will fill in your business name, address, phone and opening hours from your Google listing. It shows **Coming soon** and has no button until Google approves WebNesting. Until then, type these details under **Your business in search results**.

### Site checks

WebNesting checks your pages for common problems, such as a picture with no description or a link to a page that is gone. The **Site checks** choice sets how strict those checks are.

1. On the **SEO Defaults** page, find **Site checks**.
2. Click **Off**, **Standard** or **Strict**. Each card says what it does.
3. Save your changes.

A site starts at **Standard**. Your drafts always save, whichever you choose.

The checks run each time a page goes live: from the Pages list, the page form, the API or an AI assistant. They also run when you restore a deleted page or widget. When the checks stop a restore, the page comes back as a draft only, and the message names what to fix.

While the checks are on, WebNesting refuses two changes that would rewrite live pages with no draft to check:

- Changing one field on many live pages at once. Edit each page and publish it instead.
- Applying a starter template to a site you have already edited. To use a template on that site, set **Site checks** to **Off** first.

- **Strict**: a page that fails a check stays a draft. The message names what to fix.
- **Standard**: a serious issue opens a warning that names it, and you may publish anyway.
- **Off**: no publish warnings. Accessibility issues still show as a dot. For a design-only site. The page goes live with no check and no window.

When you click **Publish** in the builder or on a page's form, a window lists the issues the checks found. At **Standard**, click **Publish Anyway** to publish with the issues, or **Not Now** to keep your changes as a draft.

At **Strict**, the window lists what to fix before the page can go live, and it has only an **OK** button. In the builder, **Fix** next to each issue takes you to the element.

If the checks have not finished, the window says "Checks are still running. Try again in a few seconds." The builder saves your changes in every case. The same window, without **Fix** buttons, opens when you publish or restore from the Pages list or publish many pages at once.

In the builder, a small dot in the top bar shows the result of your last save: green for no issues, amber for small ones, red for serious ones. Click it to open **Site Audit** and read them. At **Off**, only accessibility issues show as a dot.

Site checks find common problems. Passing them does not mean your site meets accessibility law. At Off, accessibility issues still show as a dot, because in many places the law asks site owners to make their sites accessible.

Only the site owner or a site admin can change this choice. Other people see it read-only, with the line "Only the site owner or a site admin can change the Site checks level." An AI assistant or an API key cannot change it either. The activity log records each change, with the old and the new choice.

### Keywords

The **Keywords** box, under **Advanced**, takes comma-separated words that describe your site. Google and Bing ignore them today, so most sites leave it blank.

### Extra code for every page's head

Services such as Google Search Console, Pinterest and Bing give you a verification tag to prove the site is yours. It goes in **Code for every page's `<head>`**.

1. On the **SEO Defaults** page, under **Advanced**, find **Code for every page's `<head>`**.
2. Paste the tag the service gave you, such as `<meta name="google-site-verification" content="…">`.
3. Click **Save Changes**.

WebNesting adds this code to every page exactly as typed. It runs on your published pages only, never while you edit your site.

Only people with the **Custom Code** permission can change this field, because its code runs for every visitor. Site owners and Admins have it. Other people see the field read-only, with the line "Only people with the Custom Code permission can change this code. Ask your site owner." They can still change and save the other SEO settings. To give the permission, see [Team and permissions](team-and-permissions.md#builder-access).

With [content approval](../content-modules/content-approval.md#tracking-settings-wait-too) on, a change to this code by a team member waits until a site admin approves it.

---

## Cookie banner

The **Cookie Banner** page tells visitors about your site's cookies and lets them choose which ones they allow. In the EU, EEA and UK, tracking stays off until a visitor chooses. The same goes for Switzerland, Gibraltar, the Channel Islands and the Isle of Man. Everywhere else it is on until the visitor says no, unless you pick **Every visitor**. Open it from the **Your site** card on the Site Settings page. On a free site that is not live yet, the page says "Works once your site is live." Set it up and save it now, and it starts working when you go live.

1. Turn on **Show a cookie banner on this site**. It is off until you turn it on. If your site has scripts, a window asks what each one is for (see [Choose a type for each script](#choose-a-type-for-each-script)).
2. Under **Who do you ask before using cookies?**, pick one:
   - **Visitors in the EU, EEA and UK.** These visitors must say yes first. So must visitors in Switzerland, Gibraltar, the Channel Islands and the Isle of Man. Everyone else is told about cookies and can say no. This is the default.
   - **Visitors in the EU, EEA and UK, with no banner for anyone else.** The same visitors must say yes first. Everyone else sees no banner, and can say no from the links in your footer. A page that loads an outside service still shows everyone else the notice: Google Analytics, Tag Manager, an ad platform tag, a map, a 3D scene, a booking form, a social post, a video or a document from another website, or Disqus comments. If you pasted your own tracking code, keep the first choice.
   - **Every visitor.** Every visitor must say yes first, wherever they are.
3. Click **Save Changes**.

The defaults work as they are, so for most sites the switch is the only step. The banner goes on as soon as you turn it on. To turn it off, turn the switch off and click **Save Changes**.

While the banner is off, a yellow warning under the switch says what that means for your visitors.

### Choose a type for each script

Your site may have scripts from other services, on every page or on a single page. Each one needs a cookie type before the banner can go on, so the banner knows which ones must wait. The window **Turn On Cookie Banner** shows them one by one.

1. Read the name and the code of the script.
2. Under **What is it for?**, choose **Necessary**, **Analytics** or **Marketing** ([what they mean](#cookie-types)). WebNesting suggests a type when it knows the service. Check it, and change it if it is wrong.
3. Under **Where**, check the place. A script that waits can't use **Top of Head**, so WebNesting moves it to **Bottom of Head**.
4. Click **Next**. Your choice is saved.
5. The last step lists every script. Click a name to change it.
6. Click **Turn On Banner**. The banner goes on now, not before.

You can stop at any time. The banner then stays off, your choices are kept, and the page says how many scripts are done. Click **Continue Setup** to go on.

If you change a script's code while the banner is off, its type is cleared, because you chose it for the old code. The window asks for it again.

If you can't change a script, the window says so. Ask somebody with the **Custom Code** permission to choose its type.

### See the banner before you publish

Under **How it looks to visitors**, the page shows the banner your visitors see, with your words. It changes as you type. Choose **EU, EEA and UK visitors** or **Everyone else** to see what each group sees. Click **Manage preferences** in the preview to see the choices behind it. To see the banner on your real site as a first-time visitor, click **Open My Site and See the Banner**. Save first, so your site has your latest changes.

### Customize the banner

Click **Customize the banner** to change the banner message, the button words, the privacy page link and the banner position. The message can include a link. The Reject button always looks the same as the Accept button. Under **Privacy page link**, choose the page the **Privacy policy** link opens. With nothing chosen, the link opens your page at `/privacy` or `/privacy-policy`. If your site has no such page, the banner shows no link and the preview tells you. The banner sits as a bar along the bottom or as a card in the corner. Your theme sets its colors and fonts.

### What your visitors see

A visitor who has not chosen yet sees the banner at the bottom of the page. It sits on top of the page, so nothing on the page moves.

- A visitor in one of the places asked first gets a question. Tracking stays off until they say yes, with **Accept all** or in **Manage preferences**. The same applies when WebNesting cannot tell the visitor's country, when the visitor's browser sends the Global Privacy Control signal, or when the browser blocks the storage that remembers their choice.
- A visitor anywhere else gets a notice. Analytics and Marketing run, and the visitor can click **Reject non-essential** to stop them. If you picked **with no banner for anyone else**, this visitor sees no notice and uses the footer links instead. That includes a visitor whose browser sends Global Privacy Control: their Marketing stays off.
- **Manage preferences** opens one switch for Analytics and one for Marketing, each with a sentence about what it does. Necessary cookies stay on because the site needs them.
- The banner stays away on later visits. It comes back a year after the visitor chose, after you click **Ask everyone again**, or after the visitor clears their browser data. When the banner comes back, whatever a visitor turned off before stays off until they choose.
- Every page has a **Cookie settings** link in the footer. It opens the choices so a visitor can change their mind. A page with no footer shows the link at the end of the page.
- A visitor using the keyboard stays inside the choices until they close them. The **Escape** key closes them.

### Your privacy choices

California law asks a site that shares visits with ad platforms for a **Your privacy choices** link. Your footer shows this link next to **Cookie settings** once you add an ad tag on the **Ad Tracking** page, or turn on a script of the type **Marketing** in [Code from Other Services](#code-from-other-services). A Marketing script of a single page brings the link to that page only. It opens the choices with the keyboard focus on the **Marketing** switch.

- A visitor who turns Marketing off sees "Your opt-out is on." If your ads already started, the page reloads once to stop them. They stay off on later visits.
- Some browsers send a Global Privacy Control signal. For those visitors, Marketing stays off with no click, even after **Accept all**, and the banner says why.

A site with no ad tag and no Marketing script shows only the **Cookie settings** link.

### Ask everyone again

After you change what your site does with cookies, click **Ask everyone again** and confirm. Everyone who already chose sees the banner on their next visit.

If you use Google Analytics or Tag Manager, your cookie banner decides when that tracking starts. [Google Settings](#google-settings) links to this page. The first time you save a Google Analytics ID or a Tag Manager container, WebNesting turns the banner on and tells you. Adding your first ad tag does the same. If one of your scripts has no cookie type yet, the banner stays off and the page says so. Click **Open Cookie Banner** there to choose the types. If you turn the banner off later, it stays off. A site that had a Google Analytics ID or a Tag Manager container before you ever set up the banner also has the banner on, for visitors in the EU and UK.

### What waits for the visitor's choice

With the banner on, WebNesting's built-in analytics and Google Analytics start after a visitor accepts **Analytics**. Your Google Tag Manager container and your ad tags start after a visitor accepts **Marketing**. So do maps, 3D scenes, booking forms, social posts, videos, music players, calendars and Google documents from other websites, Facebook's buttons and comments, share buttons from other companies, and Disqus comments. Until then, a card tells the visitor what will load.

Tag Manager waits for **Marketing** because a container can hold ad tags. If you only need Google Analytics, use the **Google Analytics ID** field instead of Tag Manager. It waits for **Analytics**, which more visitors may accept.

A visitor can allow **Marketing** and refuse **Analytics**. Your container then starts. Google's own tags in it keep to the refusal, but other visit trackers in it, such as Hotjar or Matomo, run. To make such a tracker wait for **Analytics**, take it out of the container. Add it in [Code from Other Services](#code-from-other-services) with the type **Analytics**.

The scripts you add in [Code from Other Services](#code-from-other-services), and those of a single page, wait too. Each one has a cookie type: a script of the type Analytics or Marketing waits for a yes where the banner asks first. Everywhere else it runs until the visitor says no. The banner can't be turned on while a script has no type. With the banner off, everything loads at once, and WebNesting's built-in analytics counts visits without storing anything in the visitor's browser ([how it counts](analytics.md#how-visits-are-counted)).

### Videos from other websites

A video from YouTube, Vimeo or another website can set cookies on your visitors. This applies to a video in a text, in an HTML component and in a social post.

- **Banner on, and the visitor is asked first.** A box stands in the place of the video until the visitor says yes to Marketing. It has a button, **Allow marketing cookies and play**, and a link to the video on its own website. After a yes, all these videos on the page are ready, with no reload.
- **Banner on, and the visitor is only told about cookies.** The videos show at once, and wait again after the visitor says no. To ask everyone first, pick **Every visitor** under **Who do you ask before using cookies?**
- **Banner off.** The videos show and play at once.
- **Your own videos.** A video you uploaded to **My Media** sets no cookies, so it never waits.

In **Manage preferences**, the Marketing switch names the video websites your site uses, such as YouTube and Vimeo. A new one is in the list after about 15 minutes.

A visitor whose browser sends Global Privacy Control sees **Play this video only**. It plays that one video, and Marketing stays off.

Pages you published before follow the banner too. You don't need to publish them again.

### Maps, music players, calendars, posts and documents from other websites

These follow the banner in the same way as videos, when you paste their code into an HTML component:

- **Maps**, such as Google Maps, OpenStreetMap, Apple Maps and Bing Maps.
- **Music players and podcasts**, such as Spotify, SoundCloud and Apple Music.
- **Calendars and booking pages**, such as Google Calendar and Calendly.
- **Files from Google Drive**, and pages from **Google Docs, Sheets and Slides**.
- **Posts** from Facebook, Instagram, Threads, X, LinkedIn, Pinterest, Reddit, Bluesky, Tumblr and Mastodon. When the code you pasted holds the words of the post, visitors can read them at once. The box stands under them.
- **Facebook's Like and Share buttons and its comments.** Paste Facebook's script in the same HTML component as the button. In another component, no box shows the visitor what waits. This holds for **Facebook's login button** too: beside the script it works at once, but in another component the login waits, and no box says so.
- **Share buttons** from ShareThis, AddThis and AddToAny. Paste the script in the same HTML component as the buttons, so the box shows there.

The box says what will load, for example **Allow marketing cookies and show the map**. In **Manage preferences**, the Marketing switch names these websites too. A visitor whose browser sends Global Privacy Control sees **Show this map only**.

A picture of a map is only a picture, so it shows at once. This is a map image that you add by its web address, one that visitors can't move or zoom.

A form that only suggests addresses from Google while a visitor types also works at once, with no box. Its code must stand in the HTML component itself, not in a file.

If your code uses scripts of your own beside a map or a player:

- A script that draws the map and also does something else, such as opening your menu, waits as a whole. Put the other part in a script of its own.
- When your map code is in a file, the scripts after the map company's script can wait too, such as the script of a menu. Put those scripts before the map, or in another HTML component.

WebNesting's own bookings and forms never wait. Google Forms and chat widgets that you paste show at once too, because a visitor came to use them. Code from a website that WebNesting does not know shows at once. If that website sets cookies, add its code in [Code from Other Services](#code-from-other-services) and give it a type.

---

## Legal policies

The **Legal** card on the Site Settings page holds one page, **Policies**. You write your own terms of use, privacy policy, cookie policy, refund policy and accessibility statement there. WebNesting does not write them for you, so all five boxes start empty. If you are unsure what a policy should say, ask a lawyer.

1. Open **Site Settings**, then click **Policies** under **Legal**.
2. Type your text in the box for each policy you need. The toolbar has paragraph or heading, bold, italic, links, bulleted and numbered lists, and clear formatting.
3. Click **Save Changes**.

A policy shows on your site only where you place it. Add the **Legal text** component to a page and pick which policy it shows. A policy you leave empty shows nothing to visitors. If your site has more than one language, switch language at the top of the page and write each policy in that language.

---

## Google settings

**Google Settings** (under **Connections** on the Settings page) adds Google's tracking code to your site. It has one section, **Visitor tracking**.

![The Google Settings page with the Google Analytics ID and Google Tag Manager container boxes, and the switch to wait for the visitor](../images/dashboard/site-settings-google.png)

### Google Analytics and Tag Manager (Visitor tracking)

On a free site that is not live yet, this section says "Works once your site is live." Save your IDs now, and tracking starts when you go live.

- **Google Analytics ID**: your GA4 measurement ID, from Google Analytics → **Admin** → **Data streams**. Type the part after `G-`; the box already shows the `G-`. WebNesting adds Google's tracking code to every page.
- **Google Tag Manager container**: your container ID, shown next to the container's name in Tag Manager. Type the part after `GTM-`. Click **Check** to ask Google whether that container exists and is published, and read the answer under the box: an unpublished container does nothing on your site.
- **Wait for the visitor before starting Google's tracking**: makes your pages load faster. Google's tracking starts when the visitor scrolls, taps or presses a key, or after 10 seconds. Google does not count someone who leaves sooner. WebNesting's own analytics still does, while it is on.

If you set a Tag Manager container, the Google Analytics ID is not used, so your visitors aren't counted twice. If you need only Google Analytics, use its ID and leave the container empty. With the cookie banner on, a container waits for a yes to **Marketing**, and the ID waits for a yes to **Analytics** ([why](#what-waits-for-the-visitors-choice)).

With [content approval](../content-modules/content-approval.md#tracking-settings-wait-too) on, a change to these settings by a team member waits until a site admin approves it. The page then shows **Waits for approval** under the setting, and your site keeps the old one.

To see Google Analytics numbers inside WebNesting, connect Google Analytics under **Workspace Settings → Integrations** (see [Integrations](integrations.md)). That is separate from the tracking code on this page.

> **Tip:** It can take 24 to 48 hours for data to start appearing in Google Analytics after you first add your ID.

### Spam protection for forms

Forms need no Google keys. Every form has a hidden trap field and a quick check that runs in the visitor's browser, with no Google service. A post that fails the check stays in **Submissions** as spam, so you can still find it.

### WebNesting's built-in analytics

WebNesting also has its own visitor stats: no Google account needed. They set no cookie, and with your cookie banner off they store nothing in the visitor's browser. They are on from the start. To turn them off or on again, use the **Enable first-party analytics** switch in **Site Configuration**, under **Analytics**. You can use it alongside Google Analytics; they work independently.

---

## Code from other services

**Code from Other Services** adds code that other services give you to your live site: a verification tag from Google Search Console, Pinterest or Bing, an analytics or ad pixel, or a chat or booking widget. To open it, go to **Site Settings**, find **Connections**, and click **Code from Other Services**.

The code never runs while you edit your site. It runs on your published pages only. To see it run before it goes live, use **Preview with Code**.

### The list of scripts

![The Code from Other Services page with a list of scripts, each with its place, its cookie type and a switch](../images/dashboard/site-settings-code-from-other-services.png)

Each script has a name, a place on the page and a switch. While your [cookie banner](#cookie-banner) is on, each script has a cookie type too.

To add a script:

1. Open **Site Settings → Code from Other Services**.
2. Click **+ New Script**.
3. Type a **Name**. Only your team sees it.
4. While your cookie banner is on, choose the **Cookies** type (see below).
5. Choose **Where** the script runs (see below).
6. Paste the code the service gave you under **Code**. Lines under it say in plain words what the code loads and sends. Nothing runs while you paste.
7. Optional: click **Preview** to see your Homepage run the script in a safe preview.
8. Click **Save Changes**. A new script starts switched off.
9. Turn on the script's switch in the list. It now runs on your live site.

A script has no draft. When it is on, **Save Changes** puts your change on your live site at once. If [content approval](../content-modules/content-approval.md#scripts-wait-too) is on and you are not a site admin, your change waits for approval first. Each script can hold up to 256 KB of code, and a list can hold 50 scripts.

To see all your scripts together, click **Preview with Code** (see [below](#preview-your-scripts)). It runs every script that is on.

The three dots of a script hold **Edit**, **Preview**, **Duplicate**, **Move Up**, **Move Down** and **Delete**. A copy starts switched off. To stop a script for a while, turn off its switch. **Delete** removes its code and its history for good.

### Preview your scripts

A preview shows your Homepage, or the page the script belongs to, with your scripts running. It changes nothing on your site.

- **Preview with Code** runs every script that is on.
- **Preview** in the three dots of a script runs that script only, on or off.
- **Preview** in the side panel runs the script as it stands there, with changes you did not save.

A list beside the page says what each script did:

| Status | Meaning |
|---|---|
| **Loading** | The script has started, or its turn comes next |
| **Waiting** | It waits for a yes in the cookie banner |
| **Loaded** | All of its code has run |
| **Not Allowed** | You answered no in the banner, so it does not run |
| **Error** | Something in it did not work |

Click a script to see when it started, the cookies it sets, the files it loads and its messages. **Log** shows everything in order. **Reload** starts over, and **Scripts** at the top hides or shows the list.

While your cookie banner is on, it always shows in the preview. Click **Accept all** to see your waiting scripts start. While it is off, no banner shows and every script runs at once.

Good to know:

- Your forms, your visitor statistics and your cookie records get nothing from a preview.
- A script of another service really runs, so that service may count a visit.
- Some services refuse to run outside your own address. They can show **Error** here and still work on your live site.
- A script that never ends can freeze the tab. Save your changes before you preview new code.
- If the page says **The page does not answer**, a script may be running without an end. Close the preview and check its code. In Firefox and Safari the whole tab can stop. Close that tab, and open the page again.

### Where a script runs

| Where | Use it for |
|---|---|
| **Top of Head** | Verification tags, and code that must run before everything else |
| **Bottom of Head** | Analytics and ad pixels. A service may call this "before `</head>`" |
| **Top of Body** | Code that a service wants "right after `<body>`" |
| **Bottom of Body** | Chat and booking widgets. A service may call this "before `</body>`" |

Scripts in the same place run from top to bottom, as the list shows them. **Move Up** and **Move Down** change that order.

A verification tag works in the head only, because services look for it there. In a place in the body, WebNesting refuses it when you save.

Code in **SEO Defaults → Code for every page's `<head>`** (see [above](#extra-code-for-every-pages-head)) runs before the scripts in Top of Head.

### Cookie types

While your cookie banner is on, each script needs a type:

- **Necessary** runs for everyone, always. Choose it only for a script your site can't work without.
- **Analytics** waits for a yes where the banner asks first. Scripts that count visits belong here.
- **Marketing** waits for a yes where the banner asks first. Ads, and anything that follows visitors to other sites, belong here.

A script that waits can't use **Top of Head**. WebNesting moves it to **Bottom of Head** for you.

If you change a script's code, choose its type again. You chose the old type for the old code.

Code that holds only data, such as search data (JSON-LD), never runs. It needs no type, and the list says **Only data, needs no type**.

Before the list, this page had one box for the top and one for the bottom of every page. Your code from those boxes is in the list as a script, and it runs as before. **Not chosen** in the Cookies column means that nobody has chosen a type for it yet. Until you choose one, the script runs for every visitor.

While your cookie banner is on, a warning above the list counts these scripts: **3 scripts run before visitors say yes.** Click **Choose Cookie Types** to choose a type for each one. Each choice changes your live site at once.

An AI assistant can change a script's code too. If it sends no type with the new code, the old type is cleared. The script then waits for a yes, as a Marketing script does, until you choose a type.

Some of that code may have a tag that its author made wait for a cookie banner. While your banner is off, such a script does not run, as before. Its row says **This script does not run until you save it once.** To run it, open the script and click **Save Changes**.

**While your cookie banner is off**, every script runs as soon as a page opens, and the list shows a warning. The banner can't be turned on while a script has no type. The [Cookie Banner](#choose-a-type-for-each-script) page takes you through them.

### Scripts in more than one language

When your site has more than one language, pick a language in the **Language** switch, then open a script. On a German site with French open, it says **Runs the German code. Type here to use other code in French.** Type code to use other code in that language. Click **Use the German code** to go back. The name, the place, the type and the switch are the same in every language. A script that you make while another language is open runs in that language only.

> **Tip:** Showing a form? Use the **Form** component in the **Site modules** group of the builder instead. It needs no code. For a map, paste your map service's embed code into an **HTML** component in the builder.

If you leave a script with changes you did not save, it asks first.

A page may be shared with some people only. Then nobody else sees or changes the scripts of that page, also with the **Custom Code** permission.

### For developers: open a modal from your code

A published page loads a Sandframe component only when the page uses that component. When your script needs one, ask for it first. This example loads the modal:

```js
window.sandframe.use('modal').then(() => {
    // window.sandframeModals is ready here
});
```

You can call `window.sandframe.use()` before the page has finished loading. The call waits until Sandframe is ready.

### Version history

Each script keeps the last 50 versions of its code. Open the script, then click **History** at the top of its side panel to see them, newest first.

- A **Live** tag marks the version your live site runs.
- Click a version to see what it did, who did it and when, the lines it changed, and its code.
- **The code before history started** is the code a script held before its first recorded change. It has no author.
- After 50 versions, each new change deletes the oldest one kept.
- Code from the two old boxes brought its history along.

To bring an earlier version back:

1. Open the script, then click **History**.
2. Click the version.
3. Click **Load into Editor**, read the review, then click **Load into Editor** again.
4. The code is in the editor. Nothing is saved yet.
5. Click **Preview** to check it, then click **Save Changes**.

If you have typed changes that you did not save, save them or undo them first. **Load into Editor** stays off until you do.

### Code for one page only

A page can have its own scripts too. Open the page in **Pages**, then scroll to its **Custom Code** group after **SEO**. The scripts for every page run first, then the page's own. See [Managing pages](managing-pages.md#custom-code-for-one-page).

### Who can change this code

Only people with the **Custom Code** permission can add or change this code. Site owners and Admins have it. People who may only view it see the code and can preview it, but cannot change it. The page says: "Only people with the Custom Code permission can change this code. Ask your site owner." People without the permission do not see **Code from Other Services** in Site Settings. To give the permission, see [Team and permissions](team-and-permissions.md#builder-access).

---

## Security policy

Your live site has a security policy. It says which scripts may run on your pages. Scripts you add in **Code from Other Services**, and the scripts WebNesting adds, are allowed. The policy does not allow code inside an HTML attribute, such as `onclick`, code that builds more code from text, or a script added to a page some other way.

To open it, go to **Site Settings**, find **Advanced**, and click **Security Policy**. Most sites never need to change it.

![The Security Policy page in Report only mode, with Switch to Enforce and See Details](../images/dashboard/site-settings-security-policy.png)

### What the page says

The first line says what the policy would block, in plain words:

- "Nothing on your site would be blocked."
- "3 things on your site would be blocked if you turned on Enforce."
- With Enforce on: "Enforce is on. 2 things were blocked in the last 7 days."

Under it, **Now** shows the mode: **Report only** (nothing is blocked; visitors' browsers tell you what would be blocked) or **Enforce** (scripts the policy doesn't allow are blocked on your live site). At first the mode is **Report only**.

### Seeing the details

Click **See Details**. Each line says what would be blocked and on which page, such as "Code inside an onclick attribute on /contact", where it came from, and how often. The list shows the last 7 days and keeps the 200 most recent reports. Some reports are noise: a browser extension can cause one.

Click a line to see how to fix it. The technical names a developer needs are at the bottom, under **For a developer**.

**Fix code inside an attribute.** Move the code into a script, and give the element an `id`. For example, change this:

```html
<button type="button" onclick="location.hash = 'preorder-form'">Pre-order a loaf</button>
```

to this:

```html
<button type="button" id="preorder-button">Pre-order a loaf</button>
<script>
  document.getElementById('preorder-button').addEventListener('click', () => {
    location.hash = 'preorder-form';
  });
</script>
```

### Switching to Enforce

1. Click **See Details** and look at what would be blocked. **Switch to Enforce** is offered after that.
2. Click **Switch to Enforce**.
3. Read the list of scripts that will stop running, grouped by page.
4. Click **Switch to Enforce**.

After the switch, a report seen while Enforce is on shows **Blocked**.

**Go back.** Click **Switch Back to Report Only**. It takes one click and needs no confirm. Nothing is blocked after that.

Click **History** beside **Now** to see each switch: who made it and when.

Only people with the **Custom Code** permission can switch the mode. People who may only view it see the page, and the switch is off with the reason beside it. People without the permission do not see **Security Policy** in Site Settings.

---

## Social media profiles

Add your social media links so they can appear in your site's header, footer, or anywhere you use social media components.

### Adding your social media links

![The Social Settings page with a box for each network and Add another network](../images/dashboard/site-settings-social.png)

1. Go to **Site Settings** and open the **Connections** section, then click **Social Settings**.
2. You will see fields for each supported platform.
3. For each platform, enter your handle (like `@yourcompany`) or paste the link to your profile (like `https://www.instagram.com/yourcompany`). Either works. Other text is refused, so your site never shows a link that leads nowhere.
4. Save your changes.

### Default platforms

WebNesting includes fields for the following social media platforms by default:

- Facebook
- X (formerly Twitter)
- YouTube
- Instagram
- Pinterest

You can also add more platforms yourself: open **Add another network** at the bottom of the Social Settings page, and enter the network name and your handle or profile link, then click **Add** (or just **Save Changes**; it saves the new network along with your other changes). Each network name can only be used once. You only need to fill in the platforms you use. Leave the rest blank.

> **Tip:** A link works with or without the `https://` part, and a handle works with or without the `@`. Your site turns each one into a link to your profile.

> **LinkedIn:** a name such as `yourcompany` links to your company page (`linkedin.com/company/yourcompany`). For a personal profile, type `in/yourname`, or paste the whole link. On a **Team member** card, a LinkedIn name links to that person's profile (`linkedin.com/in/…`).

---

## Site images

These are the key images that represent your brand across your website. They live on the **Site Images** page, under **Content** in Site Settings. Each image on the page says where it appears, and the pictures are shown two to a row.

![The Site Images page with Fallback image, Logo and Favicon, and Add your own image](../images/dashboard/site-settings-site-images.png)

### Setting your logo

Your logo appears in your site's header and anywhere else your theme displays it.

On a phone, the header shows your logo picture by itself. If your site has no logo picture, the phone header shows your site's name instead. A new site starts with no logo picture, so its header and footer show the site's name until you choose a logo.

The header and the footer each choose whether they show the picture, your site's name, or both: click the header or the footer in the builder and open **Settings → Logo**. One logo picture serves both.

1. Go to **Site Settings**, open **Content**, and click **Site Images**.
2. Find **Logo**.
3. Click to choose an image from **Files**, or upload a new one.
4. Save your changes.

No logo yet? Click **Make a Logo** under **Logo**. Type your business name, pick a font, an icon if you like, and colors. Your logo changes as you pick. Click **Use This Logo** to save it to **Files** and set it as your Logo. It also sets your **Favicon** to match.

The icons come from Lucide and the fonts from Google Fonts. Both are free for anyone, for any use, including in a logo. You own the logo you make, but not the icon or the font in it. Before you register it as a trademark, ask a trademark adviser.

> **Tip:** Upload your logo as a PNG file with a transparent background. This ensures it looks good on any background color. SVG format also works well for logos.

### Setting a logo for dark mode

A dark logo is hard to see on a dark page. If your site can show in dark mode, or has dark sections, add a second logo that is easy to see there. A light or white version of the same logo works best.

1. On the **Site Images** page, find **Logo for dark mode**. It is next to **Logo**.
2. Click to choose an image from **Files**, or upload a new one.
3. Save your changes.

Your header, your footer and a logo on a page now show this picture in dark mode and on dark sections. Everywhere else they show your normal logo. If you gave your header or footer a color of its own, it shows the logo that fits that color. Emails, search results and printed pages always use your normal logo.

Leave **Logo for dark mode** empty to show your normal logo everywhere. You need a **Logo** first: a logo for dark mode does not show by itself.

> **Tip:** Make both pictures the same shape and size, so your header looks the same in both modes.

### Setting your favicon

A favicon is the tiny icon that appears in browser tabs next to your page title. It also shows up in bookmark lists and on mobile home screens.

1. On the **Site Images** page, find **Favicon**.
2. Click to choose an image from **Files**, or upload a new one.
3. Save your changes.

> **Tip:** Favicons should be square and simple. A good size is 512 x 512 pixels. Complex images will be hard to see at such a small size, so use a simple icon or the first letter of your brand name.

### Setting the fallback image

The **Fallback image** is used wherever something has no picture of its own, an empty slideshow or gallery slot, for example.

1. On the **Site Images** page, find **Fallback image**.
2. Click to choose an image from **Files**, or upload a new one.
3. Save your changes.

The image that appears when someone shares a link to your site on social media is a separate setting: see **Image** under [SEO Settings](#seo-settings) above.

You can also add your own named images here with **Add** at the bottom of the page; your theme and content can then use them by name.

---

## Site configuration

These settings control foundational aspects of how your website works: its name, description, business name, visibility, and web address. They live on the **Site Configuration** page, under **Your site** in Site Settings.

### Launching your site (visibility)

A new website starts in **Coming soon** mode: visitors see a "Coming Soon" page instead of your site, while you keep building. When you are ready for people to see it:

1. Go to **Site Settings**, open **Your site**, and click **Site Configuration**.
2. Under **Visibility**, click the **Live** card.
3. Save your changes.

![The Visibility choice on Site Configuration with the Live and Coming soon cards ringed](../images/dashboard/site-settings-visibility.png)

To take the site off the web and end its plan, select **Take Whole Site Offline** under the same choice. See [Managing Your Websites](../account/managing-your-websites.md).

To show your Coming Soon page again later, choose **Coming soon** and save. You still see your real site: click **Open Site** at the top right of any page of your site, or **View Site**. This lasts one hour, then click it again. Open your address in a private browser window to see what visitors see.

While your site is in **Coming soon** mode, only your home address shows the Coming Soon page as a normal page. Any other address shows the same Coming Soon page, marked as "page not found", so search engines do not list those addresses. Your sitemap lists only your home address until you go live.

### Business name

**Business name** appears in the copyright line at the bottom of every page ("Copyright © 2026 Your Business"). Leave it blank to use your **Site name** instead. To show a different name in one footer, use **Name in the copyright line** in that footer's settings.

### Choosing a theme

Your theme has its own page now. The **Design** section of Site Configuration links to it: click **Change your theme in Appearance → Theme**. You can also open it from Site Settings: under **Appearance**, click **Theme**. There you can switch themes and make a theme's colors your own (see [Themes and customization](themes-and-customization.md)). Under **Appearance**, **Color Mode** picks light or dark mode for your site and turns on a light / dark switch for your visitors (see [Light and Dark Mode](themes-and-customization.md#light-and-dark-mode)).

### Secure (HTTPS) addresses

A secure address starts with `https://` instead of `http://`, and visitors see a lock icon in their browser.

1. Go to **Site Settings**, open **Your site**, and click **Site Configuration**.
2. Find **Always use a secure address?**
3. Click the **Always secure** card once your domain's certificate is active; anyone who types `http://` is sent to `https://`. **Either works** leaves both forms reachable.
4. Save your changes.

> **Tip:** Once your certificate is active, always redirect to https. It protects your visitors, builds trust, and is favored by search engines.

### WWW preferences

You can choose whether your site address starts with "www." or not.

- **With "www.":** `www.example.com`
- **Without "www.":** `example.com`
- **Either works:** both versions work as typed

Most modern sites use the non-www version. Choose whichever you prefer and stick with it, so search engines do not see them as two different sites.

1. On the **Site Configuration** page, find **Should your address start with "www."?**
2. Click one of the three cards.
3. Save your changes.

If you choose **With "www."** or **Without "www."**, WebNesting automatically redirects visitors who type the other form, so no one lands on the wrong one.

If your own domain is connected, this choice also sets its main address on the **Domains** screen. Picking the main address on the **Domains** screen changes this choice too. If the version you pick is still being set up, WebNesting does not save the change and tells you which address to wait for.

### Make your site installable

Visitors can add your site to their phone's home screen or their computer, then open it like an app, with your icon and your name.

1. Go to **Site Settings**, open **Your site**, and click **Site Configuration**.
2. Under **App install**, turn on **Make this site installable**.
3. Click **Save Changes**.

Next to the switch, a preview shows the install prompt a visitor sees and the screen your site opens with on a phone. It uses your site name, your favicon and your theme colors. When you type a new site name, the preview changes as you type.

Phones need a square favicon to use it as the app icon. Until yours is square and large enough, phones show the WebNesting icon, and a note under the preview says so. A square image of 512 x 512 pixels works best (see [Setting Your Favicon](#setting-your-favicon)).

If a visitor who installed your site loses their connection, they see a short page in your colors with your site name and a **Try again** button, instead of the browser's error. Your pages always come fresh from your site, so a visitor never sees an old version of a page after you publish.

To stop, turn the switch off and save. Your site stops offering the install. The next time a visitor opens it, their browser removes what it kept for the offline page.

The switch covers the whole site. A micro site uses the main site's choice.

### Who can publish

Under **Publishing** you choose whether a site admin approves changes before they go live. A website starts with **Same as the workspace**, which follows the **Reviews** setting of your workspace. See [Approve content before it goes live](../content-modules/content-approval.md#turn-content-approval-on).

### Paid orders

Under **Paid Orders** you choose how many years a paid order or ticket keeps the buyer's name: 10 to start with. **Pause clearing** stops this for an audit or a dispute. See [How long an order keeps a name](../content-modules/products-and-ecommerce.md#how-long-an-order-keeps-a-name).

### Site messages and HTML blocks

**Site Messages** (under **Content**) holds your maintenance message. Your header and footer words are on the header and footer themselves: click them in the builder and open **Settings** (see [Choosing what your header and footer show](../website-builder/layouts-and-structure.md#choosing-what-your-header-and-footer-show)). **HTML Blocks** (under **Advanced**) holds named blocks of formatted text that your theme shows by name. Both keep your formatting: headings, bold and italic text, lists, tables, links, images and embedded videos or maps.

Code does not run there. If you paste a script, or a tag with code inside it, WebNesting removes the code when you save, and your visitors never run it. To add code from another service, such as a chat widget or a tracking tag, use **Code from Other Services**.

### Site image groups

**Site Image Groups**, under **Advanced**, manages named collections of pictures that galleries and sliders on your pages can show.

### All Settings (power-user view)

**All Settings**, under **Advanced**, lists every raw setting on your site in one place. Values there are saved as typed. Two kinds are not: a wrong tracking ID or social link is refused, and code in site messages and HTML blocks is removed, so if a setting has its own page (SEO Defaults, Site Images, Social, Google), edit it there instead. Use All Settings for the custom values you have added yourself: the **Add your own setting** form at the bottom of the page is where you add them.

> **Tip:** After making changes to any settings, visit your live site in a new browser tab to confirm everything looks the way you expect.

---

## Settings in a micro site

If your site has micro sites, pick one in the switch above the page, then open Settings. A micro site uses the main site's settings until you change one.

A text setting has an empty box with a "Main site:" line under it that shows the main site's text. Type your own text to change it for this micro site. Clear the box to use the main site's text again.

A switch, choice or list says "Same as main site" and shows the main value. Click **Change Here** to set your own, and **Use the Main Site's Version** to undo it. In a micro site, a text box you change has a **Changed here** tag, a "Main site:" line and a **Use the Main Site's Version** button under it. A blank box uses the main site's text, or says "The main site has nothing here yet." The Design card names the theme the micro site uses. The save bar says "Saving to" and the micro site's name.

A logo, icon or share image shows the main picture. Click **Change Here** to pick another.

Some settings apply to the whole site, such as site status and secure addresses. In a micro site they show only their value, with the note "Set on the main site for every micro site." You can read them there but not change them. To change one, click **Edit in Main Site** in the note. The site switch moves to the main site.

A micro site can have its own theme. Open **Appearance**, then **Theme**, with the micro site picked, and choose one. The micro site gets its own copy, and the main site keeps its theme. Colors and fonts work the same way: saving a change gives the micro site its own copy. See [Micro sites](micro-sites.md#settings-and-look-in-a-micro-site).

The Email page has a Sender name. A form notification comes from that name, so a micro site can send in its own name. If you leave it empty, the mail comes from the name of your site.

Click **Save Changes** to keep your changes. Saving in a micro site never changes the main site.

## Custom domain

When you go live, your website is available on a WebNesting address. A custom domain is a web address you own, like `www.example.com`.

You connect a domain from the **Domains** screen. To open it, select **Connect your own domain** under **Web address** on the **Site Configuration** page. **Site Configuration** also decides how the address is written (see **Always use a secure address?** and **Should your address start with "www."?** above). The steps, and what to expect at your domain registrar, are in [Connecting a custom domain](../getting-started/custom-domains.md).

## Sites overview

Click **Sites** in the left bar, then **Overview**. It shows visits, where visitors come from and which sources bring signups, form results, orders, site health and storage. With more than one site, each widget asks you to pick a site. A form or orders widget tells you when that site does not use forms or a store. Change the overview with **⋮ → Use as Sites Overview** on any dashboard. See [Dashboards and Reports](dashboards-and-reports.md).
