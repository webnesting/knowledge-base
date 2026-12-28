# How to launch a website

**Last verified:** 2026-12-28 12:21am

This guide takes you from the first idea to a website that has been live for a month. Read it from top to bottom once, then come back to the part you are working on. You don't need to do everything here. A small site for a hobby needs less than a shop.

If you're still setting up your site, start with [Create your site in a few minutes](create-your-site-in-a-few-minutes.md).

Do you want a list of tasks to check off, alone or with your team? WebNesting can make a project from the steps in this guide. See [Plan a website's launch](../dashboard/plan-a-website-launch.md).

---

## The plan

An hour here saves days of redoing pages later.

Start with one sentence that says what the site is for. "Book a portrait session." "Find our next club meetup." "Hire me as a designer." Every page you make should help that sentence come true. If a page doesn't, you can probably leave it out.

Then pick the one thing you want a visitor to do. It can be to call, book, buy, subscribe or send a message. A site can offer more than one of these, but choose one as the main action. Everything else supports it.

Picture the person who visits. What do they already know? What worries them? What do they need to see before they act? Write for that person, not for people in your own field.

Gather your material before you design anything. You'll want your logo, photos, text, prices or packages, contact details, and any reviews you have permission to use. A page goes together quickly when its words and pictures are ready.

## Domain and email

This part is about the address people type, and the email address that goes with it.

Register your domain in your own name. Choose one that is short and easy to spell. Keep it in an account that belongs to you, not in a designer's account or an old colleague's. Whoever holds the account holds the address.

Then connect the domain to your site, so people type your own name and not a WebNesting address. The **Domains** screen shows each step and tells you when it works. See [Connecting a custom domain](custom-domains.md).

Turn on automatic renewal where you bought the domain, and check that the card on file is still valid. When a domain runs out, your site and your email stop together.

Set up email on your domain too. An address such as you@example.com builds trust, and it stays yours if you change to another email provider later. See [Set up email on your own domain](email-for-your-domain.md).

Your email provider also gives you records to add to your domain, called SPF, DKIM and DMARC. They show other mail services that a message really comes from you. Without them, your messages are more likely to land in spam. [Website records and email records](dns-records-website-and-email.md) explains which record does which job.

## Pages and content

The words and pictures are the site. The design frames them.

Choose your colors and fonts early. Pick a theme and make its colors your own. Every page follows the theme, so the whole site looks like one piece. See [Making a theme your own](../dashboard/themes-and-customization.md#making-a-theme-your-own).

Add your logo next. A PNG or SVG file with a transparent background works best, because it looks right on any color. See [Setting your logo](../dashboard/site-settings.md#setting-your-logo).

Start with the pages you need and no more. Home, About, a page for what you offer, and Contact cover most sites. Add another page when you have something to say on it.

Look at the top of your home page, the part people see before they scroll. It should say what you offer, who it's for and what to do next. Many visitors decide there whether to stay.

Write headings that say something. "Wedding photography in Austin" tells a visitor more than "Welcome". People skim headings first, so your headings alone should tell the story.

Use your own photos where you can. Real work, real people and real places build trust in a way that stock pictures don't.

Someone will type a wrong address one day, so take a look at your "page not found" page. Your site already has one. Open it in the Website Builder, put it in your own words, and link to your home page and your main action. To test it on your live site, type an address that doesn't exist.

Read every page aloud once. You'll hear the clumsy sentences and the typos that your eyes skip.

Last, hunt for leftover sample text. "Lorem ipsum", "Your text here" and sample prices like to hide in footers and forms. The site checks help you find them. See [Sample words are still on the page](../website-builder/site-checks.md#sample-words-are-still-on-the-page).

## Contact and forms

A form that fails quietly loses people without telling you.

Put your contact details where people look for them: in the footer of every page, and on the Contact page. Include your email address and phone number, and your address and opening hours if people can visit.

Decide who answers each form, and how fast. Name one person for each form, and promise a reply time you can keep. In the form, open the **Automations** tab and switch on **Email Your Team** to send that person an email for each new message.

Say what happens after someone sends the form. "Thanks! We reply within one working day" is much better than a blank page. To write this message, select **After Sending** above the form. See [Type the button and the messages](../content-modules/forms.md#type-the-button-and-the-messages).

Ask only for what you need. Every extra field loses a few people. A name and an email address are often enough to start a conversation.

Link your privacy policy beside the send button. People can then see what you'll do with their details before they share them.

You'll test each form on launch day, because a form can only be sent once your site is live. Until then, **Try It** above the form shows you how it behaves.

## Search basics

This is how people find you, and how your link looks when someone shares it.

Give each page its own title. Keep it to about 60 characters, with the most important words first. It's the headline in search results and the name on the browser tab. See [Writing effective page titles](../website-builder/seo-best-practices.md#writing-effective-page-titles).

Write a short description for each page as well. About 150 characters is enough to make someone want to read more. Search engines often show it under the title, although they sometimes pick their own text.

Set a share picture. It's what people see when your link appears in a chat or on social media. Without one, your link may be a line of plain text. See [Choosing a page's share image](../website-builder/seo-best-practices.md#choosing-a-pages-share-image).

Add a favicon, the small icon on the browser tab and in bookmarks. Without your own icon, the tab looks unfinished. See [Setting your favicon](../dashboard/site-settings.md#setting-your-favicon).

Keep thank-you pages and other pages that only make sense after a step out of search. In the page's settings, set **Show on Search Engines** to **No**. The page then leaves your sitemap too. You don't need to do this for a draft you never published, because nobody can find it.

If your new site replaces an old one, send each old address to its new page with a permanent (301) redirect. Visitors with an old link then arrive in the right place, and search engines learn that the page moved. See [URL redirects](../dashboard/url-redirects.md).

Set up Google Search Console. It shows which pages Google has found and warns you about problems. When you connect it to WebNesting, your sitemap is sent for you. See [Connecting Google Search Console](../dashboard/site-settings.md#connecting-google-search-console). Bing Webmaster Tools does the same job for Bing.

Fill in your business details for search: what kind of business you are, and a phone number or an email address. Search engines can then show them with your site. See [Your business in search results](../dashboard/site-settings.md#your-business-in-search-results).

If you serve a local area, claim your Google Business Profile. It's how you appear on Google Maps and in local results. You do this at Google, and it's separate from your website.

## Accessibility

A site that everyone can use reaches more people. The usual yardstick is a standard called WCAG 2.2, at level AA. The [Accessibility guide](../website-builder/accessibility-guide.md) goes deeper into each of these points.

Start with what the site checks found. WebNesting checks a page each time you save it. Open the page in the Website Builder to see the list, and fix the serious issues first. See [Site checks](../website-builder/site-checks.md).

Describe every picture that carries meaning. This description is called alt text, and a screen reader says it aloud. Say what the picture shows, such as "Couple laughing under an oak tree". For a picture that is only there for looks, turn on the decorative option, and screen readers skip it.

Check that your text stands out from its background. Body text needs a contrast ratio of at least 4.5 to 1. Light gray on white often fails.

Try your pages with only a keyboard. Press Tab to move through the page. You should reach every link, button and field, and you should always see where you are.

Give every form field a label that stays visible. The gray sample text inside a field disappears as soon as someone types, so it can't be the only label.

Write link text that makes sense on its own. "See our prices" tells someone who uses a screen reader more than "click here".

Don't let color carry a meaning alone. Some people can't tell red from green. Add a word or an icon to a red error or a green "available".

If you use videos, give them captions, and don't let sound start by itself. Captions help people who can't hear, and everyone who watches with the sound off.

Zoom your page to 200% in your browser. The text should still fit, and nothing should be cut off or overlap.

## Phones and speed

Many of your visitors arrive on a phone, and some of them on a slow connection.

Open every page on a real phone. A narrow window on your computer isn't the same thing. Before your site is live, make a preview link: on the **Sites** page, open the **⋮** menu on your site's card and select **Share**. Then try your main action on the phone.

Make your buttons easy to tap. They should be big enough for a thumb, with space between them.

Check that you can read the text without zooming in. Look at it outdoors too, in bright light.

Then check the speed of your main pages. WebNesting measures a page after you publish it. Open the page in the Website Builder and select **Site Audit** to see the result. Fix the biggest problem first, then test again.

Go easy on extras. Every chat widget, tracking tag and embedded feed makes the page heavier. Keep the ones that earn their place.

Try a slow connection once. The developer tools in your browser can slow the network down for a test. Does the page still make sense while it loads?

## Legal pages

Policies protect you and show visitors that they can trust you.

> **Note:** General guidance, not legal advice. Ask a lawyer to review your policies.

WebNesting gives you a place for each policy, but it doesn't write them for you. [Add your terms and privacy policy](../website-builder/add-your-terms-and-privacy-policy.md) shows how to write a policy and put it on a page.

Publish a privacy policy. Say what you collect, why, who you share it with, how long you keep it, and how someone can ask to see or delete it. In many places, a contact form or analytics alone makes a privacy policy necessary.

Add terms of use. They hold the rules for using your site, and say how to reach you.

If you sell anything, add a refund or returns policy. Say when people can get their money back, and how to ask. In many places, online buyers also have refund rights that a policy can't take away.

Use the same page to say what delivery costs and whether your prices include tax. The checkout adds no delivery cost and no tax, so your page has to tell people.

If you sell to people in the EU or the UK, more rules apply:

- Most people who buy online there can change their mind for 14 days, without giving a reason. For goods, the days start at the delivery. Tell buyers about this right before they pay.
- The price you show to a consumer must already include tax.
- The EU also asks for a button on your site to withdraw from an order. WebNesting's store doesn't add that button, so check what you need before you sell there.

If your site keeps more than the essentials in a visitor's browser, add a cookie policy. Say what you keep there, what each item does and how long it lasts. Name WebNesting's own visit count too when your cookie banner is on: it uses no cookie, but after the visitor's yes it keeps a small entry in the browser until the visitor closes the tab. With the banner off, the visit count stores nothing in the browser. Say in your privacy policy how it counts either way. See [How visits are counted](../dashboard/analytics.md#how-visits-are-counted).

Show who runs the site. Across the EU and in the UK, a business site must show at least a name, an address and an email address. Many businesses must also show a registration number and a tax number. Germany and Austria call this page an "Impressum", France "mentions légales" and Spain "aviso legal". France also asks you to name the company that hosts your site. A missing page can lead to a fine, so publish it before you go live. Other countries have rules of their own.

Check that you may use every photo, font and line of text on your site. Keep the license for anything you didn't make yourself.

Link your policies from the footer of every page, because that's where people expect them. If your country asks for an accessibility statement, link it there too. See [Link to the page](../website-builder/add-your-terms-and-privacy-policy.md#link-to-the-page).

## Analytics and cookie consent

Decide what to measure before you launch, so the first week gives you answers.

You don't need Google Analytics to see your visits. WebNesting counts them for you. While your cookie banner is off, the count starts at once and stores nothing in your visitors' browsers. If you already use Google Analytics, you can connect it as well. Name it in your privacy policy and your cookie policy when you do. See [Analytics and reports](../dashboard/analytics.md).

Pick the one number that matters to you. It can be form messages, bookings, sales or sign-ups. Look at it every week, and let the other numbers explain it.

Ask before you track people where the law requires it. The rules depend on where your visitors are:

- **The EU and the EEA:** you generally need a visitor's yes before a site keeps anything in their browser that it doesn't strictly need. That covers most analytics and ad cookies. It can cover WebNesting's own visit count too while your cookie banner is on, because the count then keeps a small entry in the browser.
- **The UK:** the same, with an exception for simple statistics that you use to improve your own site. You must still tell visitors about them and let them say no.
- **Switzerland:** visitors must always be able to say no. Following people across websites for ads can need a yes first.
- **The US:** some states, such as California, require many businesses to honor a browser's Global Privacy Control signal.

Other places have rules of their own.

The cookie banner can ask for you. While it's on, WebNesting's visit count, Google Analytics and ad tags wait for a yes from visitors in the EU, the EEA, the UK and Switzerland. It also respects Global Privacy Control. On a new site the banner is off, and then nothing waits: WebNesting counts visits without storing anything in the browser, and all other tools start at once. If you expect visitors from these places, turn it on before you go live. See [Cookie banner](../dashboard/site-settings.md#cookie-banner).

If you run ads, connect conversion tracking. It tells each ad platform which visits became sign-ups or sales. Do it with the visitor's consent where the law asks for it. See [Track signups from your ads](../dashboard/track-signups-from-your-ads.md).

## Backups and access

Plan for a bad day while it's still a good one.

Keep your own copy of your content. Put your words, photos and logo in a folder you control, outside your website tool.

Now and then, download what your site collects, such as form messages and contacts. Select **Export CSV** on a form's **Submissions** tab and on the **Contacts** page. A mistake or a lost login then can't erase them. Keep the files somewhere safe, and delete the ones you no longer need.

Turn on two-step sign-in everywhere it's offered: where you bought your domain, for your email, for your analytics and for WebNesting. A stolen password alone is then not enough to get in. In WebNesting it's called two-factor authentication. See [Setting up two-factor authentication](../dashboard/account-security.md#setting-up-two-factor-authentication-2fa).

Give your important accounts a second person who can manage them. If you're away, or you leave, someone else can still renew the domain or fix the site.

Give each person their own login, and never share one password. When someone leaves, remove their access the same day. See [Team and permissions](../dashboard/team-and-permissions.md).

## The final test

Do this once, slowly, as if you were a stranger.

Try every link and button on your site. Include the menus, the footer, the social icons, and the links that start an email or a phone call.

Look at your site in at least two browsers and on two phones. Different screens find different problems.

Ask someone who has never seen the site to find your main action. Watch without helping, and note where they pause. Those pauses are your list for tomorrow.

Check names, numbers and places one more time. A wrong phone number is the costliest typo a site can have.

Then share a preview with a few people you trust. Send them the link from **Share** on your site's card. Ask them what's unclear, not whether they like it.

## Launch day

The work is done. Today you switch it on and tell people.

Pick a quiet day and time. A Friday evening and the day before a holiday are poor choices, because you want to be around to fix things.

When you're ready, select **Go Live** on your site's card and pick a plan. You see the price before you confirm. From then on, everyone can open your site.

Open the real address on a phone and on a computer. Look at the home page, one inner page and one page with a form.

Now send a test through every form, once from a phone and once from a computer. Check that each message arrives where you expect it.

For your most important form, do it the way a customer would. Write one real message, wait for it to arrive, and answer it. You then know that the whole way works, from the form to your reply.

Ask Google to index your home page. Paste your address into the search box at the top of Google Search Console, then choose **Request Indexing**. It can still take Google days or longer to show your site.

Tell people. Email the contacts who would want to know. Update your social profiles, your email signature and your Google Business Profile.

Keep the rest of the day clear. Something small will turn up. Fix it and move on.

## The first week

Watch what real visitors do, and fix what they trip over.

Read your form messages every day, and reply fast. Early replies set the tone.

Look in Google Search Console for errors. It lists the pages that Google couldn't reach or chose to skip. It needs a few days before it has something to show.

Open your analytics in the middle of the week. Where do your visitors come from? Which pages do they open most?

Fix broken links. Run a link checker, or go through the site again yourself.

Write down every question that people ask you. Each one is a line that's missing on your site.

Thank the people who helped you test, and ask what they'd change now that the site is live.

## The first month

A website is never finished. Now you know what to improve.

Compare your main number with what you hoped for. If few people take your main action, rework the top of your home page first.

Ask a few real customers what almost stopped them. One honest answer beats a month of guessing.

Add one useful page or post. The question you hear most is a good subject.

Look at the speed and the accessibility checks again. New photos and pages can slow a site down or add problems.

Review who has access to your site and your accounts. Remove anyone who no longer needs it.

Set a reminder for once a month. Check your links, update text that has aged, look at your renewal dates and reread your policies.

---

## What WebNesting does for you

You don't need to do any of these yourself:

- **The security certificate.** When you connect a domain, WebNesting gets its certificate, so your address starts with `https://`.
- **One main address.** With your own domain, you pick the address with or without "www." as the main one. WebNesting sends visitors who type the other one to it, once that one points to WebNesting too.
- **The sitemap.** WebNesting writes the list of pages for search engines from your published pages.
- **Smaller pictures.** WebNesting makes smaller copies of each picture you upload, so a phone doesn't load the large one.
- **Counting visits.** WebNesting counts visits from the day your site is live. When your cookie banner asks first, it waits for the visitor's yes.
- **A fair cookie banner.** When you turn the banner on, its Reject button looks the same as its Accept button.

## Where to go next

- [Saving and publishing](../website-builder/saving-and-publishing.md)
- [SEO best practices](../website-builder/seo-best-practices.md)
- [Managing your websites](../account/managing-your-websites.md)
