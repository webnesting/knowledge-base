# Memberships

**Last verified:** 2026-12-26 5:30pm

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

**PayPal takes one-time payments only.** With PayPal alone, you can sell free and one-time tiers. **Every month** and **Every year** are gray, and nobody can join a tier that has one of them. To sell those, connect Stripe too.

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

- **A tier that costs more than they pay now:** the member pays the difference for the time that is left, right away. If they have a credit, it is used first. WebNesting takes its 1% of that payment too.
- **The payment does not go through:** the member keeps the tier they had and pays nothing.
- **A tier that costs less than they pay now:** what is left counts toward the next bill.
- **From monthly to yearly:** the member pays for the new year right away, less the rest of the month.

The 1% can be lower from monthly to yearly, and when a member pays by bank debit.

A member can only change to a tier in the same currency that is paid monthly or yearly.

---

## See your members

Open **Memberships** > **Members**. Filter the list by contact, tier or status.

| Status | What it means |
|---|---|
| **Active** | The member can open the pages of their tier |
| **Payment overdue** | The last payment did not go through. The pages stay closed until it does |
| **Paused** | The payments are on hold, and the pages are closed |
| **Canceled** | The membership ended, or it ends on the date under **Paid until** |
| **Waiting for payment** | They started to pay and did not finish. They have no access |

**Give somebody a membership for free.** Start a new one in **Members**, choose the **Contact** and the **Tier**, and save. To end it, set **Status** to **Canceled**. Access ends at once, or on the date in **Paid until** if you enter one.

---

## Cancel a paid membership

You cannot edit a paid membership by hand, because it follows the payment.

1. Open the member in **Memberships** > **Members**.
2. Select **Cancel Membership** in the notice at the top.
3. Read until when the member keeps the tier, then confirm.

The member keeps the tier until the last day they paid for, and pays nothing after that. If their last payment did not go through, access ends right away. A cancel gives no money back.

**Change Tier** in the same notice moves the member to another tier. The member is charged as described above.

A tier that was paid one time has nothing to cancel. Only a refund ends it. A full refund closes the pages at once.

---

## Turn off Memberships

Turn the module off in **Site Settings** > **Modules**. Your tiers and members stay stored. Locked pages stay locked, for everyone.

> **Cancel the paid memberships first.** Turning the module off does not stop your members' payments.
