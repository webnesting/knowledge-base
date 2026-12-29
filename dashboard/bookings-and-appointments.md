# Bookings & Appointments

**Last verified:** 2026-12-29 11:45am

Let people book a time with you on your website. You say what they can book, who does it and when that person is free. Each booking shows in your workspace, where you can move or cancel it.

**What it costs.** Bookings has no price of its own in your workspace. On each website that takes bookings, the Bookings module takes 2 module slots. See [Module pricing](modules-and-features.md#module-pricing).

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
6. Need time to prepare or clean up? Fill in **Minutes to keep free before** and **Minutes to keep free after**. Nobody can book that time.
7. Under **Who's doing this?**, check each person who gives the service. If your staff list is still empty, do this later.
8. Select **Save Service**.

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

**A whole day off?** You cannot close a date here yet. Switch off **Takes new bookings** until the person is back.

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

The page then says that the appointment is booked, with the day and time. They also get an [email that confirms it](#emails-about-an-appointment). Two people cannot book the same time with the same person. The visitor also becomes a [contact](contacts-management.md) in your workspace. This does not sign them up for your marketing emails.

### What the form says about personal data

Above the button, the form says that your website uses the visitor's details to manage the booking, and it links to your privacy page. The link opens the same page as the **Privacy policy** link of your [cookie banner](site-settings.md#cookie-banner): the page you chose there, or your page at `/privacy` or `/privacy-policy`. If your site has no such page, the line has no link, and the builder shows a note to add one.

Under the note field, the form asks people not to write health details. Your visitors read both lines in the language of the page.

---

## See and change appointments

Open **Calendar** in the Bookings menu. It shows every appointment of your team, a month at a time. You can filter by person, by service, and by status, such as **Confirmed**, **Completed** or **Cancelled**. The **Overview** lists the next ones.

Select an appointment to see the customer, the time and any notes. Times on this page are in your own time zone.

**To move it:**

1. Select **Move Appointment**.
2. Choose a new day and a new time. You see only the times when the same person is free.
3. Confirm. The customer gets an email with the new time.

**To cancel it:**

1. Select **Cancel Appointment**.
2. Add a reason if you like. **The customer reads it in the email.**
3. Check what the window says will happen, then confirm. **Keep It** closes the window and changes nothing.

If a customer has no email address, the window says so. Tell them yourself.

**To say how it went:**

Once an appointment has started, select it and choose **Completed** or **Did Not Come**. Pressed the wrong one? Choose the other one, or **Put Back to Confirmed**. The customer gets no email about this.

The **Overview** also shows the last few appointments of the past week that have no mark yet, with the same two buttons.

---

## Emails about an appointment

These emails go out by themselves. They need no marketing consent, because the person booked with you.

| Email | Who gets it, and when |
|---|---|
| **Booking Confirmed** | The person who booked, right after they book or when their deposit is paid |
| **Booking Moved** | The person who booked, when your team or an automation gives the appointment a new time |
| **Booking Cancelled** | The person who booked, when your team or an automation cancels. Your team's reason goes with it |
| **24 hours before** | The person who booked, as a reminder |
| **1 hour before** | The person who booked, as a second reminder |
| **New Booking** | The team member who is booked |

The emails to the person who booked are in your website's name and time zone, in the language of the page they booked on. To change or cancel, they contact you, and you do it on the **Calendar** page.

The email to your team member has the customer's name, the service and the time, in their own time zone. If their role cannot open Bookings, the email leaves out the customer's name. A person who books a time with themselves gets none.

Somebody who books less than 24 hours ahead, or pays the deposit that late, gets only the reminder of 1 hour before. Somebody who books in the last hour gets none. When you move an appointment, the reminders follow the new time.

An email address that no longer works gets nothing.

### Turn an email on or off

1. In the Bookings settings, open the **Messages** tab.
2. Switch each email on or off. All of them are on when you start.
3. To see a reminder yourself, select **Send Test**.
4. Select **Save Changes**.

An email that you switch on counts from then on. Nobody gets an email late for the time that it was off.

**The switch says that no email goes out now?** Then the automation behind it cannot be made, and the reason stands there. Bookings still come in. We try again every few minutes, and the emails that wait then go out, for up to 14 days. An appointment that is over by then gets none. You can still switch the email off. Then nothing waits any more.

### Change the words or the time

Behind each switch is an [automation](automations.md). You need the right to use Automations to open it.

1. On the **Messages** tab, select **Open Automation** under the switch.
2. Click the block **Email the Person Who Booked**.
3. Write your own **Subject** and **Message**. You can write them in each of your languages. The details of the booking always stand under your words.
4. For another time, click the first block and change how long before the appointment it starts.
5. Click **Save**.

The switch then says that this one was changed in the builder. It still turns the email on and off.

### Send another email about a booking

In any automation, add the block **Email the Person Who Booked** and choose **Something Else**. Write the subject and the message yourself, for example how to find you or a thank-you after the visit.

This email is about the booking, so it needs no marketing consent. Each person gets it once for each booking, until 14 days after the appointment or its cancellation. Offers belong in a [marketing email](../content-modules/email-marketing.md).

### Let an automation move or cancel bookings

An automation can move a booking to a free time, or cancel it. It does up to 20 in 24 hours and then asks you. It never gives a deposit back. You get a notice, the customer reads that your team will look at it, and you decide with **Give the Deposit Back** on the booking. See [Change a booking](automation-records.md#change-a-booking).

### Follow up on cancellations

On the same tab, switch on **Create a ticket on cancellation**. Your team then gets a ticket each time an appointment is cancelled. This needs [Helpdesk](helpdesk.md).

---

## Turn off Bookings

- **On one website:** turn off the Bookings module. The site stops taking bookings and the 2 module slots are free again. Your services and appointments stay in your workspace.
- **For your whole workspace:** go to **Settings** > **Products** and select **Turn off**. No website takes bookings any more. Your services, staff hours and appointments are **permanently deleted after 30 days**, unless you turn it back on before then. See [Disabling a product](workspace-products.md#disabling-a-product).

---

## Where to go next

- **[Modules and features](modules-and-features.md)**: turn modules on and off, and see how slots work.
- **[Workspace products](workspace-products.md)**: the other products of your workspace.
- **[Contacts management](contacts-management.md)**: find the people who booked, or erase a person who asks for it.
- **[Helpdesk](helpdesk.md)**: tickets for your team.
