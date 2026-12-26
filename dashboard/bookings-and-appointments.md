# Bookings & Appointments

**Last verified:** 2026-12-26 5:15am

Let people book a time with you on your website. You say what they can book, who does it and when that person is free. Each booking shows in your workspace, where you can move or cancel it.

**What it costs.** Bookings has no price of its own in your workspace. On each website that takes bookings, the Bookings module takes 2 module slots. See [Module pricing](modules-and-features.md#module-pricing).

> **Bookings opens step by step.** If you do not see **Bookings** in **Settings** > **Products**, it is not open for your workspace yet.

---

## Turn on Bookings

You turn it on in two places: once for your workspace, and once for each website that takes bookings.

1. Go to **Settings** > **Products** in your workspace.
2. Find **Bookings** and select **Turn on** in its row. **Bookings** now shows in your workspace menu.
3. Open your website, then **Site Settings** > **Modules**.
4. Pick **Bookings** in the module list, select **Review Changes**, check the price and confirm.

Services, staff and appointments belong to your workspace. If you have more than one website, they share them.

---

## Add a service

A service is one thing people can book, such as a haircut, a first lesson or a call.

1. In the Bookings menu, open **Settings**, then the **Services** tab.
2. Select **+ Add Service**.
3. Enter a **Name** and the **Length in minutes**, from 5 minutes to 24 hours.
4. Enter a **Price** and choose the **Currency**. Enter 0 for a free service.
5. Add a **Description** if you like.
6. Leave **Deposit** empty, unless your website can take payments. See [Ask for a deposit](#ask-for-a-deposit).
7. Need time to prepare or clean up? Fill in **Minutes to keep free before** and **Minutes to keep free after**. Nobody can book that time.
8. Under **Who's doing this?**, check each person who gives the service. If your staff list is still empty, do this later.
9. Select **Save Service**.

To take a break from a service, switch off **People can book this**. Its appointments stay. A service you delete goes to **Services in the Trash**, where you can restore it.

---

## Add staff

Anyone who takes appointments must be a member of your workspace first. See [Team and permissions](team-and-permissions.md).

1. In the Bookings settings, open the **Staff** tab.
2. Select **+ Add Staff Member**. If you do the work yourself, start with you.
3. Choose the **Person**.
4. Write a sentence or two in **About this person** if you like.
5. Under **What do they do?**, check their services.
6. Select **Save Staff Member**.

For a break, switch off **Takes new bookings**. The appointments they have stay. You cannot delete a person who has appointments. Switch them off instead.

---

## Set their hours

People can only book a time inside the hours you save here.

1. Open the **Staff Hours** tab.
2. Under **Whose hours?**, choose the person.
3. Set the days and times under **When are you free?**. A new person starts with a suggestion: Monday to Friday, 9 to 5. **It counts only after you save it.**
4. Check the **Time zone**.
5. Select **Save Hours**.

**One day is different?** Under **Dates with their own hours**, select **Add Hours You're Free**. On that date, these hours take the place of the weekly ones.

**A whole day off?** You cannot close a date here yet. If the person's calendar is connected, add a busy entry for that day in it. You can also switch off **Takes new bookings** until they are back.

---

## Connect a calendar

This is optional and takes about 5 minutes. When a staff member's Google or Microsoft calendar is connected:

- Nobody can book a time when that calendar is busy.
- Each confirmed appointment goes into the calendar. It moves when you move the appointment, and goes away when you cancel it.

The calendar entry shows the name of the service and a link to your workspace. It does not show who the customer is.

1. Open the **Staff** tab and select a person you have saved.
2. Under **Connect a calendar**, select **Connect Google** or **Connect Microsoft**.
3. Sign in with the account that this person uses, and allow access to the calendar.

If you do not see a button for Google or Microsoft, that connection is not open yet. Bookings works without a calendar: people then book inside the staff hours. If the page says to ask the owner of your workspace, your role cannot connect accounts.

If the page says that the calendar does not answer any more, select **Connect Again**. Until you do, its busy times do not count. **Disconnect** ends the connection and leaves the appointments that are already in the calendar.

---

## Put it on your website

1. Open the page in the website builder.
2. Open the **Add** panel. In the group **Site modules**, choose **Book a Time**.
3. In the block's settings, pick the **Services** to show. Until you pick one, the block shows all of them.
4. Select **Publish**.

The block goes on a page. It cannot go in the header, the footer or a menu.

A service shows only when it is on and at least one person gives it. If the block shows no times, check that you saved the hours of that person.

### What your visitors do

1. They choose a service. If two or more people give it, they choose a person or **Any available person**.
2. They pick a day and a time, up to a year ahead. Times are in your website's time zone, and the block says so.
3. They enter their name and email, and a phone number or a note if they like.
4. They select **Book now**.

The page then says that the appointment is booked, with the day and time. Two people cannot book the same time with the same person. The visitor also becomes a [contact](contacts-management.md) in your workspace. This does not sign them up for your marketing emails.

> **No confirmation email yet.** Visitors read the confirmation on the page only, and your team gets no email about a new booking. Look at your **Calendar** page to see what is new.

---

## Ask for a deposit

A deposit is the part of the price that people pay when they book. You set it on the service, and it cannot be more than the price.

**A deposit needs a payment company that is connected for your website.** You cannot connect one yet. Until you can, a service with a deposit does not show on your website. Leave **Deposit** empty for now, and people can book the service without paying.

Once your website can take payments, it works like this:

- The visitor pays on the page of the payment company. Their time is kept for 30 minutes.
- If they do not pay, nothing is booked and the time is free again.
- If you cancel the appointment, the deposit goes back to the customer.

---

## See and change appointments

Open **Calendar** in the Bookings menu. It shows every appointment of your team, a month at a time. You can filter by person, by service, and by status: **Not confirmed yet**, **Confirmed** or **Cancelled**. "Not confirmed yet" means that the appointment waits for its deposit. The **Overview** lists the next ones.

Select an appointment to see the customer, the time, the deposit and any notes. Times on this page are in your own time zone.

**To move it:**

1. Select **Move Appointment**.
2. Choose a new day and a new time. You see only the times when the same person is free.
3. Confirm. The customer gets an email with the new time.

**To cancel it:**

1. Select **Cancel Appointment**.
2. Add a reason if you like. **The customer reads it in the email.**
3. Check what the window says will happen, then confirm. **Keep It** closes the window and changes nothing.

If a customer has no email address, the window says so. Tell them yourself.

---

## Reminders

WebNesting emails people before a confirmed appointment, so fewer forget it. The email is in your website's name and language.

1. In the Bookings settings, open the **Messages** tab.
2. Switch **24 hours before** and **1 hour before** on or off. Both are on when you start.
3. Select **Send Test** to get one yourself.
4. Save your changes.

Somebody who books less than 24 hours ahead gets only the reminder of 1 hour before. Somebody who books in the last hour gets none.

**Follow up on cancellations.** On the same tab, switch on **Create a ticket on cancellation**. Your team then gets a ticket each time an appointment is cancelled. This needs [Helpdesk](helpdesk.md).

---

## Turn off Bookings

- **On one website:** turn off the Bookings module. The site stops taking bookings and the 2 module slots are free again. Your services and appointments stay in your workspace.
- **For your whole workspace:** go to **Settings** > **Products** and select **Turn off**. No website takes bookings any more. Your services, staff hours and appointments are **permanently deleted after 30 days**, unless you turn it back on before then. See [Disabling a product](workspace-products.md#disabling-a-product).

---

## Where to go next

- **[Modules and features](modules-and-features.md)**: turn modules on and off, and see how slots work.
- **[Workspace products](workspace-products.md)**: the other products of your workspace.
- **[Contacts management](contacts-management.md)**: find the people who booked.
- **[Helpdesk](helpdesk.md)**: tickets for your team.
