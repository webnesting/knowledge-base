# Track signups from your ads

**Last verified:** 2026-12-21 4:55pm

Paste one ID per ad platform, and each platform learns which of its ad clicks became signups. The built-in page covers Meta, Reddit, Google Ads, TikTok, LinkedIn, Pinterest and Microsoft Advertising. For another platform, see [Count signups from any other ad platform](count-signups-any-ad-platform.md).

## Add your IDs

1. Open your site, then **Site Settings**, then **Ad tracking**.
2. Find the platform you use.
3. Paste its ID in the field. The table below says where to find it.
4. Select **Save Changes**.

On a free site that is not live yet, the page says "Works once your site is live." Save your IDs now, and counting starts when you go live. WebNesting refuses an ID in the wrong format. A short message under the field says what the ID should look like. To turn a platform off, clear its field and save.

| Platform | What to paste | Where to find it |
|---|---|---|
| Meta | Pixel ID (digits) | Meta Events Manager, Data sources, your pixel; the number under its name |
| Reddit | Pixel ID (starts with a2_ or t2_) | Reddit Ads, Events Manager, your pixel |
| Google Ads | Conversion ID (starts with AW-) and Conversion label | Google Ads, Goals, Conversions, your signup conversion, Tag setup, **Use Google Tag Manager** |
| TikTok | Pixel ID | TikTok Ads, Events, your pixel |
| LinkedIn | Partner ID and Conversion ID (digits) | LinkedIn Campaign Manager, Analyze, Insight Tag and Conversions |
| Pinterest | Tag ID (digits) | Pinterest Ads, Conversions, your tag |
| Microsoft Advertising | UET tag ID (digits) | Microsoft Advertising, Tools, UET tag |

Google Ads and LinkedIn count no signup until you fill in both of their values.

Meta gets only the visit and the signup. Its own automatic events, such as button clicks, are off, so your Meta reports do not show them.

### Turn on Meta's automatic events (optional)

With this on, Meta also collects the buttons visitors click and details of each page, such as its title. Do not use it on pages about health, money or other private subjects.

1. Save your Meta Pixel ID.
2. Turn on **Let Meta collect automatic events**.
3. Select **Save Changes**.
4. Copy the new privacy paragraph under the Meta fields into your privacy page.

## Send signups from your server too (optional)

An ad blocker or a strict browser can stop a tag in the visitor's browser. Meta, Reddit, Google Ads and TikTok can also hear of each signup straight from your site's server, which an ad blocker cannot reach. Each platform matches the two reports of one signup and counts it once.

After you save a platform's ID, more fields appear under it:

| Platform | What to paste | Where to find it |
|---|---|---|
| Meta | Conversions API access token | Meta Events Manager, your pixel, Settings, Conversions API, **Generate access token** |
| Reddit | Conversions API access token | Reddit Ads, Events Manager, Conversions API, **Generate access token** |
| TikTok | Events API access token | TikTok Events Manager, your pixel, Settings, Events API, **Generate Access Token** |
| Google Ads | Customer ID, signup conversion action ID, and a Google Cloud service account key | See the steps below |

For Google Ads:

1. Copy your **customer ID** from the top of Google Ads, beside your account name.
2. In Google Ads, open **Goals**, then **Conversions**, and click your signup conversion. The address in your browser has `ctId=` and a number. Paste that number as the **conversion action ID**. The conversion must be a website conversion.
3. In Google Cloud, turn on the **Data Manager API** and create a service account.
4. In Google Ads, add the service account's email address as a user of your account.
5. In Google Cloud, open the service account, then **Keys**, **Add key**, **JSON**. Paste the whole file into **Google Cloud service account key**.
6. If you reach this Google Ads account through a manager account, also fill in **Manager account ID**.

WebNesting stores every token and key encrypted. After you save one, the field says it is saved but never shows the value again. To replace it, paste the new one and save. A field you leave empty keeps the saved value. To stop the server send, select the bin icon beside the field and confirm.

The server send uses your main site's ID and token. A micro site with its own ID for a platform reports its signups from the visitor's browser only, so they never reach your main site's ad account.

## Send signups from the server only

You can count signups with no ad platform code or cookies on your site. Your server tells each platform about a signup, unless the visitor said no. It works with Meta, Reddit, Google Ads and TikTok.

**Before you start:** LinkedIn, Pinterest and Microsoft Advertising count nothing while this is on. A micro site with its own ID counts nothing either. A platform can match fewer signups to your ads, because it has no cookie to go by.

1. Save each platform's ID and its token or key. A platform with no token hears nothing.
2. Under **How signups are sent**, turn on **Send signups from the server only**.
3. Select **Save Changes**.
4. Copy the new privacy paragraph under each platform into your privacy page.

Google Analytics and Tag Manager are separate. To take them off too, clear their fields in [Google Settings](site-settings.md#google-settings). With no outside code left, you can also show the cookie banner only where the law asks for it: see [Cookie Banner](site-settings.md#cookie-banner).

## Check that it works

Each main ID has a **Send test signup** button. Save your settings, then select it. A new tab opens and sends one test signup to that platform. The tab tells you what happened: the test was sent, only a visit was sent because the signup ID is empty, or your browser stopped it. An ad blocker often stops it, so turn the blocker off for that tab. The test does not change your own signup numbers. You need permission to edit the site's settings to send one. The button is not there while signups go from the server only, because it tests the code on your pages. Look on the platform's events page after a real signup instead.

On a site with micro sites, the test uses the IDs of the micro site whose settings you have open.

The platform can take a few minutes to show the test. Look on its events or diagnostics page.

## What visitors see

Your tags start when advertising cookies are on for the visitor. In the EU, EEA and UK, the tags start only after the visitor allows marketing cookies. Switzerland, Gibraltar, the Channel Islands and the Isle of Man work the same way, and so does a site set to ask every visitor. Everywhere else the tags are on when the visitor arrives, and the cookie banner offers a Reject button. A visitor who says no is never sent to an ad platform. Their no holds on every page until they choose again, even after you ask everyone again. **Signups by ad** still counts their signup, because that count stays inside WebNesting.

When you save your first ID, WebNesting turns your cookie banner on, because a site with no banner never asks and the tags would never start. A line at the top of the page tells you, with a link to the banner settings. If one of your own scripts has no cookie type yet, the banner stays off, and your tags wait. The line says so. Click **Open Cookie Banner** to [choose the types](site-settings.md#choose-a-type-for-each-script) and turn the banner on. If you turn the banner off later, it stays off.

The tag in the browser tells the platform that a signup happened. The platform also sees the visitor's IP address, their browser and device type, and the address of the page. The tag never sends what the visitor typed, such as a name or an email address. Signups that WebNesting keeps as spam are not reported.

A form with a follow-up question (**After sending: ask one more question**) counts as one signup. The first form tells your ad platforms about it. The answer to the follow-up question stays in WebNesting.

When you save a server token, your server also sends that platform these details about each signup, so it can match the signup to an ad click:

- a scrambled (hashed) copy of the visitor's email address
- the time of the signup and a random ID for it
- the ID of the ad the visitor clicked
- for Meta, Reddit and TikTok, also the visitor's IP address, their browser and device type, the address of the page, and the ID the platform's cookie gave the browser (not sent while signups go from the server only)

Your server cuts the page address at the `?`, because the part after it can hold personal details. It sends all this only when advertising cookies are on for that visitor, and never for a browser with Global Privacy Control turned on. The plain email address stays in WebNesting.

## Add the privacy paragraph to your site

When an ID is saved, a ready-made paragraph appears under that platform's fields. It names your business and says what that platform learns from a visit. Its last lines say who your site asks before using these cookies: every visitor, or only those in the EU, the UK and the other places asked first, whichever your cookie banner is set to. When you also save a server token, one more sentence appears that names every detail your server sends. Select **Copy**, then paste the text into your privacy page. Read it first and change anything that does not match how you run your business.

## Related

- [Count signups from any other ad platform](count-signups-any-ad-platform.md)
- [Site settings](site-settings.md)
