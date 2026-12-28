# Analytics and reports

**Last verified:** 2026-12-27 10:20pm

Analytics help you understand how people find and use your website. WebNesting includes built-in analytics so you can see how many visitors your site gets, which pages are most popular, and where your traffic comes from, all from your dashboard.

---

## What analytics are available

WebNesting gives you two ways to track your website traffic:

1. **Built-in analytics**: WebNesting's own tracking system, included with your site at no extra cost. This runs automatically and shows data right in your dashboard.

2. **Google Analytics integration**: If you already use Google Analytics, you can connect it to your dashboard and see that data alongside your WebNesting analytics.

![The Analytics widget on a dashboard, showing a traffic chart for all sites](../images/dashboard/analytics-traffic-chart.png)

---

## WebNesting's built-in analytics

WebNesting counts the visits to your website without cookies, and never follows your visitors to other websites. How it knows that two pages belong to one visit depends on your [cookie banner](site-settings.md#cookie-banner): see [How visits are counted](#how-visits-are-counted).

### How to enable built-in analytics

Built-in analytics are enabled by default for all sites. To check or change this setting:

1. In the site menu, open **Site Settings** > **Site Settings**, then **Site Configuration**.
2. Find **Analytics** and the **Enable first-party analytics** switch.
3. Make sure it is turned on, then select **Save Changes** if you changed it.

![The Enable first-party analytics switch in Site Configuration, turned on](../images/dashboard/analytics-enable-switch.png)

The **Site time zone** list under **Time Zone**, on the same page, sets the days your analytics, form reports and published dates count in. It uses your workspace timezone unless you pick another.

That is it. Once enabled, WebNesting automatically starts collecting visitor data. Data typically appears within a few hours of enabling analytics.

> **Tip:** A visitor whose browser sends "Do Not Track" is not counted.

### How visits are counted

**With the cookie banner off,** our visitor stats store nothing in your visitor's browser. Our server makes a scrambled code from the visitor's IP address, their browser type, your website and a random secret that changes every day. The IP address itself is not kept with your statistics. That has a few effects on your numbers:

- A visitor counts as new again each day. Somebody who comes on Monday and on Tuesday counts as two visitors.
- Two people behind one internet address with the same browser, such as in one office, count as one visitor.
- Somebody who comes back later on the same day still counts as the same visit. A day here starts at midnight UTC, so a visit that runs over that moment counts as two.
- **Devices** goes by the browser type, not by the size of the window. Some tablets, such as newer iPads, name themselves as a computer and count under **Desktop**.

You still see every number and every chart. WebNesting does not read the visitor's screen size or language while the banner is off, and no chart shows those.

**With the cookie banner on,** a visit counts once the visitor allows **Analytics**, or right away where the banner only tells visitors about cookies. The browser then keeps a small entry until the visitor closes the tab, and a visit ends after 30 minutes with no activity. A visitor who says no is not counted, and our visitor stats store nothing in that browser.

Write in your privacy policy how you count visits. Your lawyer can tell you which words you need.

### Dashboard overview

Your analytics dashboard shows key numbers about your website's performance. To view it:

1. Go to your **Dashboard** in the admin area.
2. Find the **Analytics** widget. If there is none, select **+ Add Widget** and choose **Analytics**. It opens on **Overview**.

![The Add a widget window with a search box and the first widgets in the list, from Site Stats to E-commerce Overview](../images/dashboard/analytics-add-widget.png)

3. Select the view button at the top of the widget to switch between **Overview**, **Traffic Chart**, **Top Pages**, **Traffic Sources**, **Devices**, **Geography** and **Real-Time**.

![The view menu of the Analytics widget open, listing the seven views](../images/dashboard/analytics-view-menu.png)

4. Select the calendar button at the top of the widget to pick the dates: last 7 days, 30 days, 90 days or 12 months. The line under the numbers says which dates they are for and when they were last updated. All views update together, about every five minutes.

> **Tip:** You can also type `analytics`, or the name of a report such as `Top pages`, in the search at the top. Select the result, and your dashboard opens with that report in view. If the widget is not on your dashboard yet, it is added for you.

Here is what each metric means:

**Pageviews**: The total number of pages viewed on your site. If one person visits three pages, that counts as three pageviews.

**Visitors**: The number of people who visited your site, as close as WebNesting can tell. If one person visits multiple pages, they are counted as one visitor. See [How visits are counted](#how-visits-are-counted).

**Sessions**: The number of individual visits to your site. If someone visits your site in the morning and again in the evening, that counts as two sessions. With your cookie banner off, it counts as one, because one day is one visit.

**Bounce Rate**: The percentage of visitors who left your site after viewing only one page. A lower bounce rate is generally better (see "Understanding Your Analytics" below).

**Avg. Duration**: How long visitors typically spend on your site per visit.

> **Very busy sites:** when your site records more than 600 events in one minute, WebNesting keeps every page of 1 visit in 10 for the rest of that minute and counts each kept visit 10 times. Your totals are then close estimates instead of exact counts, and every chart and widget stays in proportion. Above 12,000 events in one minute, which only a flood of fake traffic reaches, WebNesting records nothing more for the rest of that minute, so that minute counts low.

### Viewing traffic over time

The Traffic Chart widget shows your traffic as a visual graph over time. This makes it easy to spot trends and see how your traffic changes from day to day or week to week.

1. In the **Analytics** widget, switch the view to **Traffic Chart**.
2. The chart shows pageviews, visitors, average duration and bounce rate. Select the filter icon (**Metrics**) at the top of the widget to pick which numbers to show, such as visitors, new users or sessions.
3. Select the calendar button to look at a shorter or a longer time.

Every day of the period is on the chart, also a day with no visits. Average duration and bounce rate have no number on such a day, so their lines show a gap there. For 12 months, the chart shows one point for each month.

Numbers with different units have their own scale, for example visitors on the left and percent on the right. Point at a day to read every number for that day.

> **Tip:** Look for patterns in your traffic. Do you get more visitors on certain days of the week? Does traffic spike after you publish new content? These patterns can help you plan when to post new content.

### Top pages

The Top Pages widget shows which pages on your site get the most visits.

1. In the **Analytics** widget, switch the view to **Top Pages**.
2. You will see a list of your most-visited pages, ranked by number of pageviews.
3. Each page shows its pageviews, unique visitors, average time spent on the page, and bounce rate.

A page is one line, also when visitors come through a link with [tags](#tag-your-links-to-see-where-visitors-come-from) or an ad. The tags count in **Traffic Sources**.

This helps you understand what content your visitors find most interesting.

### Traffic sources

Traffic Sources shows where your visitors come from before they arrive at your site.

1. On your site's **Dashboard**, find the **Analytics** widget. If there is none, click **+ Add Widget** and choose **Analytics**.
2. At the top of the widget, click the view button (its tooltip shows the current view, such as "Overview").
3. Choose **Traffic Sources**.

The widget is a table. Each type of source has its share of all visits, with a bar, and its number of visits:
- **Direct**: People who typed your website address directly into their browser, or used a bookmark.
- **Organic Search**: People who found your site through Google, Bing, or another search engine.
- **Social**: People who clicked a link to your site from a social media platform.
- **Referral**: People who clicked a link to your site from another website.
- **Email** and **Paid**: People who came from an email or an ad, when your link says so (see [Tag Your Links](#tag-your-links-to-see-where-visitors-come-from)).
- **Unknown source**: Signups that belong to no visit in the table, for example from a visitor who blocks tracking. They have a number of signups only.

Under each type, you see each source by name and its number of visits, for example **facebook · social** or **google · search**. A **Campaigns** list at the bottom shows the visits for each campaign name you put on your links.

If your site has a form, each type, source and campaign also shows its **Signups** and its **Rate**. The rate is the share of the visits that signed up. A visit counts once, also when the person sends the form two times, so a rate is never more than 100%. A dash means there is nothing to work out a rate from: no visits, or signups that belong to no counted visit. These are the same sources you see on your form's **Analytics** page.

### Tag your links to see where visitors come from

Many apps hide where a click came from. A link in an Instagram story or an email often arrives as "Direct". To know for sure, add tags to the end of the links you share. These are called UTM tags.

1. Start with the address of the page you want people to open, for example `https://example.com/offer`.
2. Add `?utm_source=` and the name of the place you post the link, for example `facebook`, `reddit` or `newsletter`.
3. Add `&utm_medium=` and the kind of place: `social` for social media, `paid` for an ad, or `email` for an email.
4. Add `&utm_campaign=` and a short name for this campaign, for example `spring_sale`.
5. If the campaign has more than one ad, add `&utm_content=` and a short name for each ad, for example `ad_1`.
6. Share the full link.

The finished link looks like this:

`https://example.com/offer?utm_source=facebook&utm_medium=social&utm_campaign=spring_sale&utm_content=ad_1`

**Tips:**
- Use small letters and no spaces. Use `_` between words.
- Use the same names every time. "facebook" and "Facebook" read as the same source, but "fb_page" is a separate one.
- Give each campaign its own name, so you can compare them.

With your cookie banner on, WebNesting keeps the tags for the whole visit, once the visitor allows **Analytics**. If someone opens your link, then clicks to your signup page, the signup still counts for that link.

With the banner off, WebNesting does not store the tags in the browser, so they count only on the page the link opens. Link straight to the page with your form. Otherwise the signup reads **Direct**.

### See where your signups come from

The **Forms** widget on your dashboard shows which sources, campaigns and ads bring you signups.

To see one signup's source, open it from the **Submissions** tab. The **Where they came from** section shows its source, medium, campaign, ad, the site that sent the visitor, and the first page of the visit.

1. Add the **Forms** widget to a dashboard ([how to add it](#see-your-form-results-on-the-dashboard)).
2. Click the form icon at the top of the widget and pick your form.
3. Click the calendar icon and pick the dates.
4. Click the last icon and pick **Sources**, **Campaigns** or **Ads**.

**Sources** lists each source with its kind, for example **facebook · social**, and its number of submissions and share. **Campaigns** lists each campaign name from your links. **Ads** lists each ad name from your links with the source and campaign it came with, for example **ad_1 · facebook · spring_sale**. The same ad name on two sites is two lines, so you can compare the sites.

A submission marked as spam is not a signup. WebNesting marks a post as spam by itself when it comes from a script that never opened your page, so a bot cannot add signups. To mark one yourself, open the **Submissions** view of the widget and choose **Mark as Spam** in the menu of its row. It stays in that list, and the **Status** view still counts it, but every other number and the conversion rate leave it out. This includes **Conversions** and **Traffic Sources**.

What the names mean:
- A name from your link tag, such as **facebook**, comes first.
- With no tag, you see the site that sent the visitor, such as **google** or **reddit**.
- **Direct** means no tag and no sending site. With your cookie banner off, it can also be a visitor who first opened another page of your site.
- **Unknown** appears only on older signups, sent before WebNesting kept where each visit began, when the visitor first opened another page of your site.

### See your form results on the dashboard

The **Forms** widget shows the results of your forms and the submissions themselves.

1. On your site's **Dashboard**, or on your workspace dashboard, click **+ Add Widget**.
2. Choose **Forms**. On a workspace dashboard, click the globe icon at the top of the widget to pick a website, or keep **All sites**.
3. Click the form icon to pick one form, or keep **All forms**. With **All sites**, pick a website first.
4. Click the calendar icon to pick the dates, up to **All time**.
5. Click the last icon to pick what the widget shows.

| View | What you see |
|---|---|
| **Overview** | Submissions in your dates and today, views, conversion rate and the top source |
| **Submissions Over Time**, **By Hour** | A chart by day, or by hour of the day |
| **Sources**, **Campaigns**, **Ads** | Where the visitors came from |
| **Compare Forms** | Your forms side by side |
| **Status** | How many are new, read, archived or spam |
| **Submissions** | The submissions themselves |
| **Answers** | The answers to one question, counted |

Views and conversion rate count the whole life of the form. The other numbers count the dates you picked. The conversion rate shows a dash when a form has more submissions than views.

You can add the widget more than once. Each one keeps its own form, dates and view.

### Read and sort your submissions on the dashboard

1. In the **Forms** widget, pick the view **Submissions**.
2. Type in the search box, or pick a status, to find a submission.
3. Click a name to read all of its answers.

**Pick your own dates.** Click the calendar icon and pick **Custom range**. Two date fields appear beside the search. Fill in both, or only one: a first day alone shows everything since that day.

**Sort the list.** Click the head of a column, such as **Form**, **Status** or **Submitted**. Click it again to turn the order around. In a narrow widget the submissions are cards, and a **Sort by** menu above them does the same.

**Choose the columns and the page size.** The button at the top right of the list shows or hides columns. Under the list, pick 10, 25, 50 or 100 submissions a page.

Each widget keeps these choices, so two Forms widgets can show different lists.

The menu at the end of a row has **Mark as Read**, **Mark as Spam**, **Archive** and **Delete**. To do one of these for several submissions, tick them first and use the menu that appears under the list. **Export CSV** saves the submissions of your dates, status and search, all pages included, newest first.

A deleted submission is not gone. Pick the status **Deleted** to restore it, or to delete it for good. You see only the steps that your role allows.

### Count the answers to a question

1. In the **Forms** widget, pick one form.
2. Pick the view **Answers**.
3. Pick a **Question**.

For choices, stars and scales you see how many people gave each answer, and the share. For a question people answer in their own words you see the latest answers. Spam is not counted.

### See how each form converts

The **Conversions** widget lists every form on your site as a goal. You set up nothing. Each form shows its signups in the last 30 days and the share of your visits that signed up. A visit counts once in the share, also when the person signs up two times. A dash in place of the share means the signups belong to no counted visit. Goals you set up yourself also stay in the list.

### See your store orders

If your site has a store, add the **Orders** widget. It shows the paid orders and the revenue for the dates you pick with the calendar icon at the top, the average order, and your latest orders. It compares them with the period before. An order you refunded in part counts at the amount you kept, and the latest orders show it as **Partly refunded** with the amount that went back.

### Device breakdown

The Device Breakdown widget shows what kinds of devices your visitors use.

1. In the **Analytics** widget, switch the view to **Devices**.
2. The ring shows the split between desktop computers, tablets and mobile phones, with your total number of sessions in the middle.
3. The lists show the sessions and the share of each kind of device and of each browser.

This is useful for making sure your site looks good on the devices your visitors actually use.

> **Tip:** If a large percentage of your visitors use mobile phones, make sure your site looks great on small screens. Preview your pages on different screen sizes in the builder.

### Geographic data

The Geographic Breakdown widget shows where in the world your visitors are located.

1. In the **Analytics** widget, switch the view to **Geography**.
2. You will see a list of countries ranked by number of visitors.

This can help you understand your audience and tailor your content to the regions where most of your visitors live.

### Real-time visitors

The Real-Time Visitors widget shows who is on your site right now.

1. In the **Analytics** widget, switch the view to **Real-Time**.
2. You will see a count of currently active visitors.
3. The widget updates by itself. The top right says **Live**, or how often it updates.
4. Each line is a page that somebody opened. The icon shows the device. The columns show where the visitor **Came from**, the **Browser**, the **Country** and how long ago the page was **Seen**. A small widget shows fewer columns.

> **Tip:** Real-time data is great for checking the immediate impact of a new social media post or email campaign. Share a link and watch the visitors arrive.

---

## Google Analytics integration

If you use Google Analytics, you can connect it to your WebNesting dashboard to see your Google Analytics data without leaving your site's admin area.

### How to connect your Google Analytics account

Connecting a Google account adds it to your workspace's integrations, so only the workspace owner and people whose role can add integrations (the Admin role, by default) can do it. Everyone else sees "Ask a workspace admin to connect Google Analytics." in the widget settings instead of the button.

1. On your dashboard, look for the **Analytics** widget. If it is not on your dashboard yet, select **+ Add Widget** and choose **Analytics**.
2. Google Analytics reads one website at a time. If the widget has a globe icon at the top, click it and pick one website.
3. Open the widget's settings with the gear icon. Click the **Connect Google Analytics** button. The **Data Source** list above it switches the widget between **Internal Analytics** and Google Analytics.

4. A window will open asking you to sign in to your Google account and grant permission. Follow the prompts to authorize the connection.
5. Once connected, select which Google Analytics property you want to display.
6. Choose which metrics you would like to see (sessions, users, pageviews, bounce rate, or average duration).
7. Click **Save**.

### Viewing Google Analytics data in your dashboard

After connecting, the Google Analytics widget will display your selected metrics right on your dashboard. The data updates each time you load the dashboard. Google Analytics data may take 24-48 hours to appear after initial connection.

You can adjust which metrics are shown and which property is selected at any time through the widget settings.

To disconnect Google Analytics:

1. Open the **Analytics** widget's settings.
2. Click **Disconnect**.
3. The connection will be removed.

Only the person who connected the account can disconnect it, and their role must still be allowed to remove integrations.

### Count signups in Google Analytics or Google Tag Manager

Each time a visitor sends one of your forms, your site tells your tracking code about it. Nothing you type is shared, only which form was sent.

- **Google Analytics:** if you added your Google Analytics ID in your site's Google Settings, each send shows up in Google Analytics as a `generate_lead` event. You can mark that event as a key event to count signups.
- **Google Tag Manager:** each send adds a `wn_form_submit` event to the data layer, with the form's short name in `wn_form_slug`. To fire a tag on a signup:
  1. In Tag Manager, open **Triggers** and select **New**.
  2. Choose **Custom Event** and enter `wn_form_submit` as the event name.
  3. To count one form only, choose **Some Custom Events** and set `wn_form_slug` equals that form's short name.
  4. Attach the trigger to your tag. If it is an ad platform's tag, also make it [wait for marketing consent](count-signups-any-ad-platform.md#way-1-google-tag-manager).
  5. Publish the container.

  Each send also has `wn_event_id`, a random ID for that one signup. If you saved a server token on the **Ad Tracking** page, your server reports the same signup with this ID. When your Tag Manager tag sends Meta, Reddit, Google Ads or TikTok the signup itself, put `wn_event_id` in the tag's event ID field so the platform counts the signup once. See [Track signups from your ads](track-signups-from-your-ads.md).

This also works when a form sends visitors to a thank-you page. A form with a follow-up question counts as two forms, so pick the one you want by its short name.

---

## Understanding your analytics

Here is a deeper look at what the key metrics mean and how to use them.

### What "Bounce Rate" means

Your bounce rate is the percentage of visitors who arrive at your site and leave without visiting a second page.

- A **high bounce rate** (above 70%) might mean visitors are not finding what they expected, or that your pages are not encouraging them to explore further.
- A **low bounce rate** (below 40%) suggests visitors are engaged and exploring multiple pages.
- A **normal bounce rate** for most websites is between 40% and 60%.

Keep in mind that some pages naturally have higher bounce rates. A contact page or a specific answer page might satisfy the visitor in one view, which is perfectly fine.

### What "Session Duration" means

Session duration is the average amount of time a visitor spends on your site during a single visit.

- Longer sessions generally mean visitors find your content interesting and are spending time reading or exploring.
- Very short sessions (under 10 seconds) might mean visitors are not finding what they need.

### How to use analytics to improve your site

Here are some practical ways to use your analytics data:

1. **Find your best content.** Look at your Top Pages to see which content resonates with visitors. Create more content like your top performers.

2. **Fix underperforming pages.** If important pages have high bounce rates or low time-on-page, consider improving the content, making the page easier to read, or adding clearer next steps.

3. **Understand your audience.** Use geographic and device data to make sure your site works well for the people who actually visit it. If 60% of your visitors use mobile phones, your mobile experience needs to be excellent.

4. **Track the impact of changes.** After making updates to your site, check your analytics to see if traffic, time on page, or bounce rate improves.

5. **Discover traffic opportunities.** Look at your traffic sources. If most of your traffic comes from search engines, investing in search engine optimization (SEO) could bring even more visitors. If social media sends very little traffic, consider whether a more active social media presence could help.

---

## Tips for growing your traffic

- **Publish regularly.** Fresh content gives search engines new pages to find and gives visitors a reason to come back.

- **Share your content.** Post links to your new pages on social media, in newsletters, and anywhere else your audience spends time.

- **Use clear page titles.** Descriptive titles help search engines understand your content and help visitors decide to click.

- **Make your site fast.** Slow-loading pages cause visitors to leave. WebNesting optimizes your site's speed automatically, but large images can still slow things down. Use reasonably sized images.

- **Check your analytics weekly.** Spending a few minutes each week reviewing your numbers helps you spot trends early and make informed decisions.

> **Tip:** You do not need to become an analytics expert. Even checking your pageviews and top pages once a week will give you useful insights about how your site is performing.
