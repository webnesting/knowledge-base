# Billing and usage

**Last verified:** 2026-12-27 3:07pm

WebNesting bills with plans and prepaid credits. You pick a plan for each part of WebNesting you use and pay for it on the 1st of the month. If you use more than a plan includes, prepaid credits pay for the extra. This page explains the details: what is included, what happens at a limit, and how to see and pay your bills. For the plan prices, how credits work and how a failed payment is handled, see [Usage and billing](../account/usage-and-billing.md).

---

## Understanding your bill

Your bill has two kinds of charges:

1. **Plans and add-ons.** A flat monthly price for each plan you have (Websites for each site, Marketing, Helpdesk, Tasks, API) and each feature add-on or extra module slot. They are all charged together on the 1st. A free trial of Helpdesk or Marketing charges nothing until its last day: see [Free trial of Helpdesk and Marketing](../account/usage-and-billing.md#free-trial-of-helpdesk-and-marketing).
2. **Credits.** Money you add to your workspace to pay for use past your plans. You buy credits when you choose, or with auto top-up. Each purchase has its own invoice.

You pay your plans in advance. Use past what a plan includes comes from your credits first. Use that your credits do not cover goes on your next bill.

---

## What is included

Each plan includes an amount that starts over on the 1st of every month. It is your **included amount**. The **Usage** page shows it under **What you have used**: what you used and what your plan includes, and **Past included amount** when you are past it. When nothing is left, the row says **Used up**. Credits you bought never add to the included amount. They only pay once the included amount is gone.

A new site has no plan while you build it, and that costs $0. It has unlimited pages, 500 MB of storage and 500 MB of bandwidth each month, used only by **Preview** and **Share** links. You pick a plan when you use **Go Live**. Contacts, team members and API tokens are unlimited on every plan. The full table of plans and prices: [Usage and billing](../account/usage-and-billing.md#plans). A paid site can save 5% on its plan by showing a "Powered by WebNesting" link in its footer: [Save 5% with a "Powered by WebNesting" link](../account/usage-and-billing.md#save-5-with-a-powered-by-webnesting-link).

A member who cannot manage billing can ask to use **Go Live**. The people who manage billing get a bell notification and an email. A window opens over the page they are on and shows who asked, what for, the site and the price. **Approve** lets the member go ahead. **Decline** turns the request down and charges nothing. **Not now** hides the window until another request comes. The member sees the answer in their bell and by email, with a link to try again.

---

## What counts as usage

### Pages

Every site has unlimited pages, one you are still building free too. Pages never use credits.

If a site's paid Websites plan is not renewed, a new page, a duplicate or a deleted page brought back is refused until you renew. WebNesting says "The site plan is not paid, so you cannot add new pages. Renew it to add more." and makes nothing. Your existing pages stay.

### Storage

All your storage is one pool for the whole workspace. It is the storage of each Websites plan, plus 2 GB for each paid Marketing, Helpdesk, Tasks or API plan. It covers your own uploads (images, videos, documents), Helpdesk ticket attachments, and files visitors upload through your forms. A workspace with no paid plan has 500 MB for each site you are still building.

A workspace with no paid plan cannot use credits for storage. When its pool is full, uploads are refused, and the Usage page says "Your free storage is full. Go live to get more storage." With a paid plan, credits pay for more storage when the pool is full. When the credits are gone too, uploads, imports and site publishing that add files are refused, and the message tells you what is used. Helpdesk attachments and form uploads are still stored and paid with credits.

Files belonging to a product you have turned off still count while they are kept, and stop counting once they are deleted.

> **Tip:** You can see and manage every stored file in **Files**, in the top bar. Helpdesk attachments live in the managed **Helpdesk** folder and visitor uploads in **Form Uploads**. Deleting files you no longer need frees room in the pool.

### Website bandwidth

Website bandwidth is the data one site sends to its visitors: its pages, pictures, videos and files. **Each site has its own bandwidth,** set by its Websites plan: 2 GB on Starter, 15 GB on Growth, 38 GB on Pro and 85 GB on Business each month. The line is named **Website Bandwidth** on the **Usage** page.

- **What is not counted.** Visits to your WebNesting dashboard and the website builder, and API calls (those are API data). A request that fails, such as a page not found, is not counted. If a visitor stops a video partway, only about the part that was sent is counted.
- **It updates within a few minutes.** Each visit is counted a few minutes after it happens. On the **Usage** page, open the **Website Bandwidth** row to see the date the count runs through.
- **Past the included bandwidth,** each extra GB is paid from your credits.
- **With an Enterprise contract,** the first 10 GB of website bandwidth each month are free across your workspace. Each GB past that is billed after the month. A workspace on plans does not get these 10 GB.

**Emails about a site's bandwidth.** Everyone who manages billing gets an email for each of these, once for each site and month:

| Email | When |
|---|---|
| **80% used** | The site has used 80% of its included bandwidth. |
| **All used** | The site has used all of its included bandwidth. The email tells you the credit price of an extra GB and your credit balance. |
| **The site is unavailable** | The site is held (see below). |
| **Unavailable for 30 days** | The site has been held for 30 days. |

**When a site is held.** When the bandwidth and the credits are used up, the site is held. A site you are still building free is held right away: its share link shows the unavailable page until the 1st or until the site goes live. A paid site keeps working for a further 15% of its plan's bandwidth, and is held after that. That 15% is not free: credits you buy later pay for it first, and the rest is [extra usage on your next bill](../account/usage-and-billing.md#extra-usage-on-your-next-bill). A held site's pages show a page that says the site is **temporarily unavailable**. Your site, its pages and its files are safe, and you can keep editing in your dashboard. The hold ends when you buy credits, move the site to a bigger plan, or the month starts over and the plan's bandwidth starts again. Search engines can lower a site that stays unavailable for a long time, which is why we email you after 30 days.

While a site is held, its pages do not open. Its pictures, videos and other files are not touched: they keep loading, in **Files**, in the builder and anywhere else they are linked, and they still count toward bandwidth. Your other sites keep working. When the hold ends, the site's pages come back within a few minutes. See [Website bandwidth for each site](../account/usage-and-billing.md#website-bandwidth-for-each-site).

**See where it went.** On the **Usage** page, click the **Website Bandwidth** row. It shows the GB each website sent (bytes that belong to no site show as **Workspace media library**), and **Files that sent the most**: your top 5 files, each with a small picture, its type and where it is.

**Moving a live site to a smaller plan.** When you choose a plan for a live site that includes less bandwidth than the site uses, **Review Changes** warns you before you agree. The site's row has a warning icon and says that the site can go offline. Select the icon for the details: how much the site uses in an average month, how much the new plan includes, the amount after which the site goes offline until you buy extra usage, and about what that extra usage costs each month. The average comes from the last 3 full months, or from the full months the site has been live if fewer. A site with no full month yet shows no warning. The warning never stops you from saving. It also shows when a live site moves to Free.

**Ways to lower it:**

- Look at **Files that sent the most**. If a video is at the top, use a shorter or smaller version of it.
- **Leave Play on its own off** for a long video. A video that plays by itself is sent to every visitor who reaches it.
- A visitor loads a video only when they press play. A video no one watches sends almost nothing.

When you upload a video over 50 MB in **Files**, a note reminds you that videos use website bandwidth.

### Emails, tickets, open tasks and API

Each of these has an included amount in its plan, and credits pay for more. What happens when both are used up is in [Usage and billing](../account/usage-and-billing.md#what-happens-at-a-limit). In short:

- **Marketing emails.** A new campaign does not start. Automation emails wait.
- **Helpdesk tickets.** Nothing stops. Tickets keep arriving and replies never lock. A ticket counts once, when it is answered. Past your plan, credits pay for each extra ticket, and then the extra tickets go on your next bill.
- **Open tasks.** You cannot create, reopen or restore a task. On the Free plan, you can have 20 open tasks at once and 1 project.
- **API requests.** They are refused with a "usage limit" message.
- **API data.** When your API data goes past your plan and your credits cannot pay for the extra, API calls stop with the same message. Buying credits lets them work again.

Buying credits, moving to a bigger plan, or the 1st of the month lifts each limit at once.

### People who sign up on your site

**No extra charge.** When someone creates an account on your site, they become one of your contacts. Contacts are unlimited on every plan, and there is no per-person fee for letting people sign in. Your team members are not charged either.

---

## Module pricing

Each paid Websites plan includes module slots: 2 on Starter, 5 on Growth, 10 on Pro and 15 on Business. A module takes slots on the site that uses it. An extra slot costs $8 a month.

| Module | Slots it takes | What it does |
|--------|----------------|--------------|
| Blog (the Articles module) | 1 | Adds a blog/news section to your site |
| Bookings | 2 | Lets visitors book a time on your site |
| Events | 1 | Adds event listings with dates and details |
| Forms | 1 | Build custom forms for contact, surveys, and registrations |
| Store | 4 | Adds an online store with products and orders |
| Memberships (coming soon) | 2 | Lets people join your site and opens pages for members only. No price per member |

Marketing, Helpdesk, Tasks and API are workspace plans, not site modules. See [Workspace products](workspace-products.md) and the [plan table](../account/usage-and-billing.md#plans).

> **Tip:** Slots cost the same every month, however much you use a module. A Blog takes 1 slot whether you have 2 articles or 200. A site on a paid plan has unlimited pages, so articles, events and products never cost extra.

---

## How billing works

### Monthly billing cycle

Your billing month is the calendar month. Every plan and add-on renews in one charge on the 1st, to your saved card. Bills are paid through your WebNesting account using a credit or debit card.

### Pro-rated charges

You are never charged for time you did not use. A new plan or add-on is charged for the time left in the month, down to the second, and you get the matching share of what it includes.

**Example:** If you add an extra module slot halfway through a 30-day month, you pay about $4 instead of the full $8.

- **A bigger plan** starts right away. You pay the difference for the rest of the month.
- **A smaller plan** starts when the time you already paid for ends. That is normally the next 1st. You keep the bigger plan until then. Until that day, the **Keep** button beside the change calls it off.
- **A part-month charge under $0.50** is not sent to your card. It is added to your next renewal.

If you turn a site module off, it becomes read-only and frees its slots. Nothing deletes its records on a timer. See [Modules and features](modules-and-features.md#how-to-disable-a-module). A workspace product gives you a choice when you turn it off: see [Workspace products](workspace-products.md#disabling-a-product).

### Cancel a plan and where we sell

To stop a Marketing, Helpdesk, Tasks or API plan, select **Cancel Plan** on its row under **Your Plans** on the **Billing** page. The plan runs to the end of the month you paid for. Until then, select **Keep Plan** to undo the cancel. See [Cancel a plan](../account/usage-and-billing.md#cancel-a-plan). To end every plan, live website and trial at once, select **Cancel Everything** under **Your Plans**. See [Cancel everything](../account/usage-and-billing.md#cancel-everything).

Paid plans, free trials and credits are for billing addresses in the United States for now. See [Where paid plans are available](../account/usage-and-billing.md#where-paid-plans-are-available).

### Payment processing

The card fee is part of the price, so new invoices have no separate processing fee line. An older invoice that was sent with a processing fee still shows it, and you pay the total that invoice was sent with.

### Late payments

If your card does not pay on the 1st, everything keeps working for 7 days. We try the card again on days 1, 3, 5 and 7 and email you each time. You can pay the invoice yourself at any time. After day 7, your paid plans go on hold and your site shows a "not available" page. Your sites and Tasks keep everything. Marketing and Helpdesk turn off, and we delete their data 30 days later. We email the workspace owner 7 days before that. Paying the invoice brings everything back at once. An unpaid renewal invoice is cancelled on the next 1st. After that, picking a plan again on the site's plan card brings the site back. To save your Marketing or Helpdesk data, pick a plan for that product again before the 30 days end. The details, and what a lapsed site shows, are in [Usage and billing](../account/usage-and-billing.md#if-a-renewal-payment-fails).

### When something is off because of a payment or a limit

A red notice says what is off, why, and how to bring it back. You see it on **Home**, **Sites**, **Usage**, **Products** and **Billing**, and on the Dashboard of the site that is off. On the **Sites** page, that site comes first, and its card says **Off for visitors** and why.

- **An unpaid invoice.** Select **Pay Invoice**. Everything that invoice stopped comes back at once.
- **A plan that was not paid before the next 1st.** That invoice is cancelled. Choose a plan again to bring the site back.
- **Bandwidth used up.** Select **Buy Credits**, or move the site to a bigger plan. If you do nothing, the site comes back on the 1st.

If you cannot pay for the workspace, the notice tells you to ask someone who manages billing.

### Paused sites and videos

WebNesting can pause part of your workspace for billing. The **Billing** page always says what is paused and how to turn it back on.

- **Your videos, for a review.** WebNesting can pause your videos while it reviews your workspace. Your sites stay on. The Billing page then says "Video playback on your sites is paused while we review this workspace." Add a payment method with **Add Payment Method**, and the videos come back within a few minutes. If you already have a saved card, contact Support or add another payment method.

A pause deletes nothing. During a pause you can still sign in and work in your dashboard. Each paused video shows a pause badge in **Files**. A site held at its bandwidth limit is a different stop: its pages do not open, but its files stay as they are, see [Website bandwidth](#website-bandwidth).

---

## Viewing your billing

To see your current and past bills:

1. Open the workspace you want to look at.
2. Select **Settings** at the bottom of the left icon rail, then **Plans & Billing** under **Billing**. (You can also reach it from the **⋮** menu in the top bar → **Billing**.)
3. The **Billing** page has five tabs: **Current Period**, **Invoice History**, **Payment Methods**, **Settings** and **Cost Calculator**. Each tab is described in [Usage and billing](../account/usage-and-billing.md#viewing-your-bills). The **Settings** tab also lists your **Approved charges**.

![The Billing page, Current Period tab, with Credits, Your Plans and Current Billing Period](../images/dashboard/billing-and-usage-billing-page.png)

4. **Current Period** starts with boxes for your credit balance, the monthly total of your plans, your next renewal and the estimated total of this month. Below them it shows your **Credits**, **Your Plans** with the price and the date each one renews (and, when a plan's price goes up, the new price and the date of your first bill at it, at least 30 days after you are told), and the **Next Renewal**: what will be charged on the 1st, with each discount, special price, complimentary period or product credit as its own line. **Credits**, **Your Plans** and **Next Renewal** show only when the workspace has them. The **Current Billing Period** charges, **Invoice History**, **Payment Methods** and the **Cost Calculator** are always there.
5. Past invoices are on **Invoice History**: select one to open it, or **Download PDF** for a copy. An open invoice shows its total at the top, then each charge under the workspace, the website or **From WebNesting**, with a subtotal for each group. Anything outstanding appears in a banner at the top. **Pay Now** pays a single invoice on the spot.
6. There is one invoice for each plan purchase or renewal and one for each credit purchase.

To see how much you have used, open the **Usage** page. **What you have used** shows each part of your plans (API requests and API data too) and how much of it you used. The **Credits** card shows your credit balance, with **Buy Credits**.

![The Usage page with the list of what you have used, and the Credits card with Buy Credits](../images/dashboard/billing-and-usage-included.png)

When you use more than your plan includes and your credits did not pay for it, the **Usage** page also shows **Extra Usage on Your Next Bill**. It lists each kind of use, and each site, with the amount so far this month and a total. Credits you buy before the 1st pay for this first, so the total drops. The amount goes on your renewal invoice on the 1st as one **Extra usage** line for each kind of use and each site, with its month, units and price. The invoice email names the same lines. With no paid plan, the section is called **Extra Usage Carried Into Next Month** and shows no dollars: the use comes off next month's included amount. The section does not show when you owe nothing. More: [Extra usage on your next bill](../account/usage-and-billing.md#extra-usage-on-your-next-bill).

### What WebNesting gives you

Sometimes WebNesting gives your workspace something extra. It is never mixed silently into your plan prices: your plans cost the same, and what you are given is a separate thing you can see. Prepaid credits you buy yourself are in [Usage and billing](../account/usage-and-billing.md#credits).

**Bonus units.** Extra units on top of your plan's included amount, for example 5,000 bonus emails a month. They are added to what your plan includes, so you reach a limit later. They are used after the plan's own amount and before credits.

- **Every month.** A monthly bonus is given again each month. Unused units either end with the month or carry over until the bonus ends; the email you get says which.
- **All at once.** A one-time bonus is given in full the day it starts. It is used month by month until it runs out or ends.
- **Things you have a number of.** A bonus on pages, storage, open tasks or API tokens is a fixed extra amount every month. It always ends with the month.
- **Waiting.** If a bonus is for a product you do not have a plan for, nothing is used.

### Your price

WebNesting can set a lower credit price for your workspace, for one meter or one site. Where a message names the price of one more unit, such as the message when a limit is reached, it shows your price. A price can have an end date. After it, the list price applies again.

WebNesting can also set your own price for one plan, such as Marketing Growth, or for an add-on, on every site or on one site. Your plan invoice then lists the plan at its normal price and a separate **Your price** line under it, for example "Your price: Marketing Growth plan" with "$49.00 / month in place of $59.00 / month". You pay the difference less. If your price starts or ends during a month, that month's line takes off only its part of the month. On the **Billing** page, **Your Plans** shows your price beside the list price, which is struck out. The **Next Renewal** shows your price too, and so does the amount charged when you change a plan. When you choose a plan, the plan picker shows the price the 1st renews at, beside the list price.

**A later end date.** If WebNesting moves the end of your price to a later date, and you already paid a plan invoice for those days, the difference is added to your credit balance as prepaid credits. If that plan invoice is not paid yet, its total goes down instead. If the end then moves earlier again, only the credits for the days it no longer covers come off.

### Complimentary

WebNesting can make your whole account complimentary for a period. During a complimentary month, your limits are not applied and nothing is drawn from your credits. Your plans still renew on the 1st: the invoice lists each plan and a **Complimentary account** line that takes it to $0, and nothing is charged to your card. While your account is also complimentary next month, **Settings** > **Products** shows $0.00 for your plans, whatever you pick. The **Cost Calculator** shows the list prices, with a line that says nothing is charged for these plans.

WebNesting can also make one product complimentary, such as Marketing, from a date. Your plan invoice then shows a **Complimentary Marketing** line for the days it covers, and you pay only for the rest. While the product is also complimentary next month, **Settings** > **Products** says **Complimentary** beside its plan, and the monthly total does not count it. You need no card when the complimentary period has no end date and covers every paid plan and add-on you have after the order. If it has an end date, or if you also have a paid plan or add-on that it does not cover, we ask for a card, also when $0.00 is due today. In a month when your whole account is complimentary from the 1st to the last day, you need no card.

### Discounts

WebNesting can give your workspace a discount, as a percent or a fixed amount, for a set time. It can be for one product, for one product's monthly plan price only, for one site, or for the whole bill. On a plan invoice, the discount is its own line under the plans it is for. A discount comes off before a promotion and before product credit.

**The founding discount.** Every workspace you make before our alpha ends gets 30% off its whole WebNesting bill, from the day you make it until one year after the alpha ends. A workspace you make after the alpha ends does not get it, even if you signed up earlier. It is on your plans, site plans, add-ons and extra usage. It is not on credits you buy, and not on a contract plan (Enterprise): a contract names its own final price. Extra usage counts by the month you used it: if any day of that month is in the discount time, the whole month's extra usage is 30% off, even when we bill it later. You need no code. Invoices and the **Cost Calculator** show it as its own line. A yearly renewal in that time gets it too. We email you the date when the alpha ends, and from then on the **Billing** page shows your last day. If you close your workspace, its discount ends. For example, a $59.00 monthly plan costs $41.30 before tax.

With two or more paid plans, you also get the multi-product discount: your highest-priced plan is full price, and every other plan is 5% off with two plans and 10% off with three or more. It comes off after your price and before any other discount. See [The multi-product discount](../account/usage-and-billing.md#the-multi-product-discount).

### Credits from WebNesting

- **Product credit** is a dollar amount for one product, such as $20 for Marketing. It pays that product's plan on your next invoices until it is used up or ends. It pays only for that product.
- **Account credit** from WebNesting is added to your credit balance as prepaid credits. It works like credits you buy: it pays for use past your plans and it never expires. You see it on the **Billing** page with your balance, and everyone who manages billing gets an email that says how many credits were added.

**Given for days you already paid for.** WebNesting can give something from a date in the past, such as a complimentary period from the 16th. If you already paid a plan invoice for those days, the part you paid for them is added to your credit balance as prepaid credits. Nothing goes back to your card. If that plan invoice is not paid yet, its total goes down instead. If WebNesting then ends it early, the credits for the days it no longer covers come off your balance, as a line that starts "Ended early". Credits you already spent are not taken back.

### Where you see it

The **Billing** page has a **From WebNesting** section on the **Current Period** tab. It has one line for each free period, discount, special price, bonus and credit, with the reason and the date it starts, ends or was added. **Your unused days** is money you paid for an add-on that a bigger plan now includes; it comes off your next bill. When a bill used a part of a credit, its line says how much is left. A credit that is used up leaves the list. A promotion that ended this month stays until the month closes. If you have an Enterprise contract, it also says when the contract starts or ends, which plans it includes and which of your products it does not. **Your Plans** names a free period or a discount beside the plan it is for.

The **Usage** page has a card **Extras from WebNesting**. It lists the bonuses and discounts you have now, and when they end. For bonus units it says how many you used. A link such as **Show 2 ended** opens the ones that ended this month. WebNesting emails everyone who manages billing when something is given, and 7 days before it ends.

Apart from your credits, the Usage page shows counts, not prices.

### Refund policy

**What is refunded.** WebNesting refunds a charge it billed in error in full. An error is a bug, a duplicate charge or a wrong figure.

**What is not refunded.** A plan that was billed correctly is not refundable. Credits you bought are not refundable either, with one exception. When you close your account and ask before the closing date, Support refunds the credits you bought and did not use, to the card that paid. A refund you took as credits, or as credit for one product, counts as credits you bought. Credits we gave you at no charge are not refunded.

**How long you have.** Ask within 30 days of the invoice date.

**How to ask.** Select the **⋮** menu in the top bar, then **Talk to a Person**, or email support@webnesting.com. WebNesting approves each refund, and Support tells you the result. Step by step: [Asking for a refund](../account/asking-for-a-refund.md). A person answers within one business day: see [Getting help](../account/getting-help.md).

**When you cancel.** You can cancel any plan at any time on the Billing page. **Cancel Plan** ends one plan. **Cancel Everything** ends every plan, site plan and trial at once. Each plan keeps working until the end of the month you already paid for, and ends on the 1st. We do not refund part of a month. A plan whose renewal is unpaid ends at once, and you do not pay for that month. No bill comes after you cancel everything, and it turns auto top-up off, so we do not charge your card again. If you cancel plans one by one, turn auto top-up off yourself. Extra usage from your last month is paid from your credits. What credits do not cover comes off what your workspace includes the next month, and we bill it only if you buy a plan again. Your credits stay on your account and never expire. A plan that went up in price less than 14 days ago ends at once when you cancel, and we refund the unused part to your card. See [Cancel everything](../account/usage-and-billing.md#cancel-everything).

### How a refund reaches you

An approved refund goes back to the card that paid the invoice, or WebNesting can add it to your credit balance as prepaid credits. If you close your account before you use those credits, Support refunds what is left to the card that paid that invoice. Your bank can take a few days to show a card refund. The earlier invoice does not change. Open it to see each refund with its day and where the money went, and the **Total after refunds**. A refund can never be more than the invoice came to.

- **A plan invoice refunded in full** ends those plans on the next 1st. You keep them until then. A live website whose plan ends goes offline on that 1st. To keep it live, pick a plan for it again before then.
- **A credit purchase refunded** takes back the credits you have not spent first.
- **A card refund the bank sends back.** Sometimes a bank cannot put a refund on the card, for example when the card is closed. The invoice then shows that amount as not refunded. We email you and contact you to send the money another way.

Your activity log records each refund.

### Promotion codes

A promotion code is a code from WebNesting that gives your workspace an offer, such as bonus units.

To use a code on a workspace you already have:

1. Open the workspace, then **Settings** → **Plans & Billing**.
2. On the **Billing** page, find **Promotion code** under **From WebNesting** and click **Have a code?**
![The Promotion code section with the Code box and Check Code button](../images/dashboard/billing-and-usage-promotion-code.png)

3. Type the code and click **Check Code**. You see what the code gives you, for example "5,000 bonus Marketing emails a month for 3 months". Nothing is applied yet.
4. Click **Apply to This Workspace**. To try another code, click **Use a Different Code**.

The code stays named under **Promotion code** while it gives you something, and your next renewal names it beside its discount.

After you apply it, bonus units show on your **Usage** page. If the offer is a discount, it shows as its own line on your next plan invoice, after any discount from WebNesting. If the offer is account credit, it is added to your credit balance at once. When two offers apply to the same plan, you get the better one, unless the offer says it adds to others.

You can also enter a code when you sign up or when you create a workspace. See [Creating your account](../account/creating-your-account.md).

If a code is refused, the page says why:

- **"That code is not valid. Check the spelling and try again."** The code does not exist, or it is for a different place. A sign-up code works only on the sign-up page.
- **"… ended on …"** The offer or the code is over.
- **"… is already applied to this workspace. A code works once for each workspace."** You already used it here.
- **"This code has been fully used."** The offer had a limited number of uses and they are gone.
- **"This code isn't available for this workspace."** The offer is for other workspaces, for example new ones only.
- **"Too many tries. You can try again in … minutes."** After five wrong codes in 10 minutes, code entry is locked for a short time. Wait the number of minutes the message names, then try again.

You need permission to manage billing in the workspace to see the **Promotion code** section.

---

## Tips for managing costs

### Use what your plans include

Your included amounts start over on the 1st, and unused included amounts do not carry over. Credits do. Check **What you have used** on the **Usage** page now and then to see whether a smaller or bigger plan would fit.

### Only turn on add-ons you need

Each feature add-on and each extra module slot adds to your monthly bill. If you are not using one, turn it off.

> **Note:** Turning off a module makes it read-only and frees its slots. Its records stay until you choose **Delete records**. Turn the module back on to work in it again. See [Modules and features](modules-and-features.md#how-to-disable-a-module).

### Keep website bandwidth low

To keep a site under its included bandwidth, keep your videos short and upload them at 1080 lines or fewer. Check **Files that sent the most** on the **Usage** page now and then. See [Website bandwidth](#website-bandwidth).

### Manage your files

Storage can fill up if you upload large files. To keep room in your pool:

- Delete images and files you are no longer using on your site. Click **Files** in the top bar to browse everything your workspace stores.
- Resize large images before uploading. Photos straight from a camera can be 5-10 MB each, but a web-optimized version at 200-500 KB looks just as good on screen.
- Remove duplicate files.

### Turn on auto top-up

With auto top-up, a site that uses all its bandwidth or a campaign that uses all its emails keeps going, because we add credits to your balance when it runs out. See [Credits](../account/usage-and-billing.md#credits).

---

## Where to go next

- **[Modules and features](modules-and-features.md)**: Learn more about each module and how to enable or disable them.
- **[Files](media-library.md)**: Learn how to manage your uploaded files and keep storage under control.
- **[Managing pages](managing-pages.md)**: Learn how to create, edit, and organize your site's pages.
- **[Team and permissions](team-and-permissions.md)**: Learn how to manage admin users and team access.
