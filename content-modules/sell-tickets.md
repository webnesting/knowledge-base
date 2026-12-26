# Sell tickets

**Last verified:** 2026-12-26 10:10am

Sell tickets on the page of your own event, or let people register for free. Buyers get their tickets by email, and you check them in at the door with your phone.

**What it costs.** Tickets come with the Events module, with no price per ticket. When a buyer pays, WebNesting takes 1% of the payment. You choose if you pay that fee or if [the buyer pays it](#choose-who-pays-the-fee). Your payment provider takes its own fee too. A free ticket costs you nothing.

This guide starts with an event that has no tickets yet. To make the event first, see [Events](events.md).

---

## Before you start

- **Turn on the Events module.** See [How to enable the events module](events.md#how-to-enable-the-events-module).
- **Paid tickets need the Payments and donations module.** It is coming soon, so for now you can only give out free tickets. You can already enter a price, and visitors then see **Not sold online**. When the module is here, you turn it on and connect your payment provider. The money goes to your own account.
- **Give the event its own page.** The tickets are sold there. Open the event's **Page** tab and turn on **Give this record its own page**.

---

## Add a date and a place

People buy tickets for a showing. A showing is one date of your event.

1. In the site menu, select **Events** and open your event.
2. On the **Event** tab, select **+ Add Showing**.
3. Fill in **Date & Time** and **End Date & Time**. You enter the times on your website's clock.
4. Fill in **Venue Name** and **Venue Address**. For an event on the internet, set **Online Event** to **Yes** and fill in **Online Link**.
5. In **Capacity**, enter the most people for this showing, over all its ticket types. Leave it empty for no limit.

The online link is never on your website. Only people with a ticket get it, in their email.

---

## Add your tickets

1. Find **Tickets** in the showing and select **+ Add Ticket**. A ticket that is the same for every showing goes in the event's **Primary Ticket** tab.
2. Give the ticket a **Title**, for example "Adult".
3. Set **Where people get it** to **Sell on my site**.
4. Enter the **Price**. Enter 0 for a free ticket.
5. In **Quantity**, enter how many of this ticket you can sell. Leave it empty for no limit.
6. If you want limits, fill in **Fewest per Order** and **Most per Order**.
7. If you want to sell only between two dates, fill in **On Sale Start** and **On Sale End**.
8. Publish the event.

> **Tip:** A ticket with an empty price is not for sale. Use it while you still decide on the price.

The event's own ticket, in **Primary Ticket**, is sold only for a showing that has no ticket of its own.

If another website sells a ticket for you, set **Where people get it** to **Link to another seller** and fill in **Link**.

### What visitors see

The event's page now has a part where visitors pick a date, choose their tickets and see the total. They fill in a name and an email address and select **Buy tickets**. For a free ticket, the button says **Register**.

- Under 10 tickets left, visitors see how many there are.
- When a buyer goes on to pay, the tickets are kept for 30 minutes. After that, other people can buy them again.
- If somebody pays too late and the tickets are gone, all the money goes back by itself. The buyer gets an email about it.

To put the tickets in another place on the page, drag the **Event tickets** block there in the **Website Builder**.

---

## Set the sales tax and your refund policy

One tax rate counts for all tickets of the event. It does not change with the address of the buyer.

1. Open the event and find **Tickets**.
2. Fill in **Tax Name**, for example "Sales tax", and **Tax Rate (%)**. Leave the rate empty for no tax.
3. Set **Tax Included in the Price** to **Yes** if your prices already hold the tax. Set it to **No** to add the tax to the price. Buyers then see "plus tax" beside each price.
4. In **Refund Policy**, say when a buyer can get the money back. Buyers get this text with their tickets.
5. Publish the event.

If you are not sure which tax you must charge, ask a tax adviser.

---

## Choose who pays the fee

WebNesting takes 1% of each payment for a ticket. You choose for each event who pays it.

1. Open the event and find **Tickets**.
2. In **Who Pays WebNesting's Fee**, choose **You pay it** or **The buyer pays it**.
3. Publish the event.

| You choose | A ticket of $20.00 | You see on your page |
|------------|--------------------|----------------------|
| **You pay it** | The buyer pays $20.00 | $20.00 |
| **The buyer pays it** | The buyer pays $20.20 | $20.20, with "includes $0.20 ticket platform fee" under it |

Buyers see the full price from the start, so the fee never comes as a surprise at the end. A promo code and the sales tax count on that full price. If you refund a ticket, the fee goes back to the buyer too.

The fee of your payment provider is separate, and you always pay it.

---

## Give a discount with a promo code

1. Open the event and find **Promo codes** under **Tickets**.
2. Select **+ Add Promo Code** and type the **Code**, for example "EARLY10".
3. In **Discount type**, choose **Percent off** or **Amount off**, and enter how much.
4. In **Works for**, choose all ticket types or only some of them.
5. If you want limits, fill in **Most uses**, **Starts on** and **Ends on**.
6. Save the code. It works at once, with no publish.

An amount comes off the whole order one time, not off each ticket. A code that takes the total to 0 lets the buyer finish with no payment.

If you delete a code, nobody can use it any more. Orders that used it keep their discount.

---

## See who bought tickets

Open the event. Two tabs show your sales:

- **Orders** has each order with its buyer, tickets, total and state. Search by name, email or order number.
- **Attendees** has each person with a ticket, and shows who is in. Select **Export CSV** to download the list.

Each buyer gets an email with the order, a PDF with a code for each ticket, and a calendar file. An order of more than 10 tickets gets one PDF with a page for each ticket. Buyers also become [contacts](../dashboard/contacts-management.md) in your workspace. They get no marketing emails unless they agree to them.

An order that nobody paid is hidden from the list. To see those, choose **Not completed** in **Order status**.

A paid order keeps the buyer's name and email for your books, 10 years to start with. A free one keeps them for 2 years. Then they go, and the order stays. When you [erase a contact](../dashboard/contacts-management.md#erasing-a-contact-for-good), the email goes at once and the name stays, also on orders that are not linked to a contact and have the same email address. You can then no longer send those tickets again, but they still work at the door. You choose the years in [Paid Orders](products-and-ecommerce.md#how-long-an-order-keeps-a-name).

### Send the tickets again

1. Open the order in the **Orders** tab.
2. Select **Resend Tickets**.
3. If the address was wrong, correct it. Later emails about this order go to the new address.
4. Confirm. Under **Emails** you see if the email went out.

---

## Refund an order or a ticket

> **Warning:** You cannot undo a refund. The refunded tickets stop working at the door, and other people can buy them.

1. Open the order in the **Orders** tab.
2. Select **Refund Order** to give all the money back. For one ticket, select **Refund Ticket** in the row of that ticket.
3. Check the amount and confirm.

The money goes back the way the buyer paid. The buyer gets no email from your website about a refund that you make here, so tell them yourself.

**If a refund fails,** the order says **Refund failed**. Open it and select **Try Refund Again**. If it fails again, give the money back in your account with the payment provider.

**To end a free registration,** open the order and select **Cancel Registration**. The buyer gets no email.

---

## Cancel or move a showing

### Cancel a showing

> **Warning:** You cannot undo this. All buyers of this showing get their money back.

1. Open the event and find **Published showings** on the **Event** tab.
2. Select **Cancel Showing** in the row of the date.
3. Check how many orders end and how much money goes back.
4. Confirm.

Each buyer gets an email. The date stays on your page with the word **Canceled**, so people see why it is gone. It counts at once, with no publish.

After some minutes, look in the **Orders** tab for orders that say **Refund failed**, and try those again.

### Move a showing

Change **Date & Time** or **End Date & Time** and publish the event. Each buyer gets an email with the new time and a new calendar file. The tickets stay valid. If somebody cannot come at the new time, refund that order.

### Remove a showing that has orders

Removing a showing gives no money back and tells nobody. The question before it says how many orders there are. Cancel the showing first to pay the buyers back.

Did you remove it already? The date stays under **Published showings** with the word **Removed**. You can still select **Cancel Showing** there. Its orders stay in the **Orders** tab.

---

## Check people in

1. On your phone, open the event and choose the **Check in** tab. It opens on the date that is nearest to now.
2. If the **Showing** is not the right one, choose another.
3. Select **Scan with the Camera** and hold the code of the ticket in front of it. You can also type the code that is on the ticket and select **Check In**.

The first time, your phone asks if the website may use the camera. Select **Allow**. If the tab says that the camera does not work, type the code.

| You see | It means |
|---------|----------|
| **Checked in** | The ticket is good. Let the person in. |
| **Already checked in at** a time | Somebody came in with this ticket before. |
| **Not a ticket for this showing** | The code is wrong, or the ticket is for another date. |
| **Refunded** | The buyer got the money back. |
| **Not valid any more** | The registration was canceled. |

The people at your door need the right to read events and to edit issued tickets. See [Team and permissions](../dashboard/team-and-permissions.md).

### Check in with no signal

The tab keeps a list of the tickets on your phone, so the door can go on when the signal is gone.

1. Open the **Check in** tab while you still have a signal, and choose the showing. Do this on each phone.
2. Leave the tab open. Without a signal you cannot open it again.
3. When the signal goes, you see **Offline, check-ins will sync**. Go on as before.
4. When the signal is back, your check-ins are sent by themselves. You can also select **Sync Now**.

Without a signal, two phones do not know about each other. If both let in the same ticket, you read about it when they sync: **Also checked in on another device**. A ticket that was sold after the list was loaded shows **Not on the ticket list of this device**.

The list on your phone holds no names, no email addresses and no ticket codes.

---

## Use an AI assistant

If you [connected an AI assistant](../dashboard/connecting-ai-tools.md), it can list your ticket orders, refund an order or a ticket, send tickets again, cancel a showing and check in a ticket. It asks you before it gives money back, cancels a showing or emails a buyer.
