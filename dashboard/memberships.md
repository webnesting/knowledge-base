# Memberships

**Last verified:** 2026-12-28 9:49am

Let people join your website, for free or for money, and keep some pages for members only. You make the tiers, such as Silver and Gold. You choose which tier opens which page.

> **Memberships is coming soon.** It shows a gray **Coming soon** label at the end of the module list, and you cannot turn it on yet. This guide shows how it works once it opens.

**What it costs.** The Memberships module takes 2 module slots on each website that uses it. There is no price per member. See [Module pricing](modules-and-features.md#module-pricing). When a member pays, WebNesting takes 1% of the payment. Your payment provider takes its own fee too.

---

## Turn on Memberships

1. Go to **Site Settings** > **Modules** in your site menu.
2. Pick **Memberships** in the module list.
3. Select **Review Changes**, check the price and confirm.

**Memberships** now shows in your site menu, with **Member Tiers**, **Members** and **Membership Settings**.

**Member sign-in turns on too.** Members need an account on your website, so **Accounts** goes on with Memberships. Your site gets pages to sign in, to register and to reset a password. If somebody turns Accounts off later, **Membership Settings** says so and has a **Turn It On** button.

---

## Make your tiers

A tier is one kind of membership.

1. Open **Memberships** > **Member Tiers** and start a new one.
2. Enter a **Name**, such as Gold.
3. Add a **Description** if you like, and the **Perks**, one per line.
4. Enter a **Price** and choose the **Currency**. A price of 0 makes the tier free.
5. Under **Payment**, choose **Every month**, **Every year** or **One time**.
6. Save and publish the tier.

**Position** sets the order: the tier with the lowest number comes first. To stop new members, turn off **Open to new members**. The members you have keep the tier.

**When you change a price,** new members pay the new one. Members who already pay each month or year keep the price they joined at, and that is the price they see in **My Membership**.

### What you need to take payments

A free tier needs nothing more. For a paid tier, your website needs a payment provider. **You cannot connect one yet.** Until you can, use free tiers. The money of a paid tier goes to your own account.

**Only Stripe takes monthly and yearly payments.** With another provider alone, you can sell free and one-time tiers. **Every month** and **Every year** are gray, and nobody can join a tier that has one of them. To sell those, connect Stripe too. Select **Open Payments** under the message to go to the page for it. The link shows only if you may open that page.

**Members in the EU or the UK.** Buyers there have more rights, such as 14 days to change their mind. WebNesting does not do all of this for you yet. Check the rules before you sell there.

---

## Lock a page to a tier

1. Open the page's settings.
2. Under **Advanced**, find **Lock Page**. Each of your tiers is a box in that list.
3. Check each tier that can open the page.
4. Save and publish the page.

If you check more than one box, anyone who matches one of them can open the page. Check **Silver** and **Gold**, and members of both tiers can read it.

**Open a page some days after a member joins.** Enter a number in **Opens After (Days)**. With 7, a member can open the page one week after they joined. Until then, they see the date it opens. Use this to give new members something new each week.

### What other visitors see

- **Not signed in:** they go to your sign-in page first.
- **Signed in, without the tier:** they see a short message with an **Upgrade** button. They see nothing of the page itself.

Write that message in **Membership Settings**. To see it, select **Preview as Non-Member** under **Lock Page**.

---

## Let people join

Open your website in the builder and add two blocks:

- **Membership Tiers and Prices** shows your tiers with their prices and perks. A visitor signs in, picks a tier and pays. Put it on a page that everyone can open. The **Upgrade** button leads there.
- **My Membership** is the member's own page. It shows their tier, the next payment and what they paid. They can change to another tier or cancel there.

---

## When a member changes to another tier

- **A tier that costs more than they pay now:** the member pays the difference for the time that is left, right away. The next payment day stays the same. WebNesting takes its 1% of that payment too.
- **The payment does not go through:** the member keeps the tier they had and pays nothing.
- **A tier that costs less than they pay now:** the member keeps their tier until the next payment day. From then on they have the new tier and pay the lower price. No money is paid back.
- **From monthly to yearly:** a new year starts today. The member pays for it right away, less the rest of the month.

Before the member says yes, the page names the amount for today and the next payment.

A member can only change to a tier in the same currency that is paid monthly or yearly.

---

## See your members

Open **Memberships** > **Members**. Filter the list by contact, tier or status.

| Status | What it means |
|---|---|
| **Active** | The member can open the pages of their tier |
| **Payment overdue** | The last payment did not go through. The pages stay open for 7 days, while we try the card again |
| **Not paid** | The 7 days are over. The pages are closed until the member pays |
| **Paused** | The payments are on hold, and the pages are closed |
| **Canceled** | The membership ended, or it ends on the date under **Paid until** |
| **Waiting for payment** | They started to pay and did not finish. They have no access |

**A member who is on hold.** Your payment provider tells us each time a member pays. Sometimes that message does not come. The member then keeps the pages for 7 days after the time they paid for. After that, the pages close, and **My Membership** says that access is on hold. The next message from the provider opens them again. When you open such a member, a notice at the top says so. Look at the payment in your provider's account first. This is the same for monthly and yearly tiers. A membership that you gave for free does not depend on these messages.

**Give somebody a membership for free.** Start a new one in **Members**, choose the **Contact** and the **Tier**, and save. To end it, set **Status** to **Canceled**. Access ends at once, or on the date in **Paid until** if you enter one.

### Bring a list of members

You can add many members at once from a CSV file. Each person must be in your [contacts](contacts-management.md) first, and each tier must be there already.

1. Make a file with one row for each member. Give it a column with the **email address** of the contact and one with the name of the **tier**.
2. Open **Memberships** > **Members** and select **Import**.
3. Choose the file. Check that each column goes to the right field.
4. Read the message about automations, if there is one.
5. Select the **Import** button at the bottom.

**Your automations can start for these people.** If an automation starts when a membership starts, it runs for each person in the file. The window says how many automations start and for how many people, before you import. Check **Leave the automations out** if they should not run, for example so that long-time members get no welcome email.

A row with a mistake is not imported. The window says what is wrong, and **Download Failed Rows** gives you those rows. Correct them and import that file. The window keeps your choice about automations. Look at the box before you import the second file.

A person who already has the tier is not added again, so you can import a longer version of the same file later.

An imported membership is one you gave by hand. It takes no payment.

---

## Cancel a paid membership

You cannot edit a paid membership by hand, because it follows the payment.

1. Open the member in **Memberships** > **Members**.
2. Select **Cancel Membership** in the notice at the top.
3. Read until when the member keeps the tier, then confirm.

The member keeps the tier until the last day they paid for, and pays nothing after that. If their last payment did not go through, access ends right away. A cancel gives no money back.

**The member gets an email** that says you stopped their payment. When they cancel in **My Membership** themselves, they get an email that says so. Until the last paid day, they can select **Keep my membership** there to take it back, unless you deleted the tier.

**If the payment does not stop,** the window says so and the membership stays as it is. Wait a few minutes and try again. If it says that the payment account is not connected, connect that account again first.

The **Payments** page in your site menu lists these payments too, with the name of the member and the tier. So does the window that opens when you delete a website with running payments.

**Change Tier** in the same notice shows what a move to another tier costs. You can move a member to a tier that costs less. When a member would pay something today, or more than their next payment, they must agree to it themselves on **My Membership**. So you cannot undo a cheaper tier that the member chose. You can take back a cheaper change that you made yourself, while it waits and the old tier still has the same price.

**Before you erase a member for good,** cancel their paid membership first. [Erase for Good](contacts-management.md#erasing-a-contact-for-good) does not stop the payment, and the person can no longer sign in to cancel it. The window says how many payments still run.

A tier that was paid one time has nothing to cancel. Only a refund ends it. A full refund closes the pages at once.

---

## Turn off Memberships

Turn the module off in **Site Settings** > **Modules**. Your tiers and members stay stored. Locked pages stay locked, for everyone.

**You cannot turn Memberships off while a member still pays.** The window lists the members who pay each month or year.

1. Select **Stop All** and confirm. Each member gets an email that says you stopped their payment.
2. Wait until the window says that no member pays any more.
3. Turn the module off.

You need the right to stop payments. Without it, ask an owner or admin. If you make the change in the Cost Calculator, the same list shows there before you pay.

**A member may have paid until a later day.** While Memberships stays on, they keep their tier until that day. When you turn it off sooner, their pages close too. To let them use what they paid for, turn Memberships off after that day.

If **Stop All** leaves a payment in the list, try again in a few minutes. If its payment account is not connected any more, stop the payment in your provider's account. Then open the list of payments from the window and confirm it there.

Monthly orders of your store do not count here, and **Stop All** in this window does not touch them.

**Somebody may be paying right now.** Turning the module off also closes the payment pages that are open. If somebody has just paid, or can still pay with PayPal, Memberships stays on. Try again in some minutes, at most two hours.

If a payment still comes in after the turn-off, we stop it at the end of its paid time and send your team an email. The person who paid gets an email too. It says that the membership is not available now, and that your team decides about the money and will get in touch. We do not give the money back for you. Give it back in your account with the payment provider, or turn the module on again. Then write to the person.

**The same goes for Accounts.** Your members sign in with Accounts, so you cannot turn it off while a member still pays. The window is the same.
