# Email sending limits on the shared address

**Last verified:** 2026-12-25 2:39pm

If your Helpdesk sends email from the WebNesting shared address (`@webnesting.email`), the address has a sending limit. This guide shows where to read your use and how to remove the limit.

## Where to see your use

1. Open **Settings**, then **Email**.
2. Find **Sending limits** under the list of your addresses.

The page shows two bars. **Replies this month** counts the replies you sent this month, against a limit of 1,000. **All emails today** counts the replies and marketing emails you sent today, against a limit of 200. With Marketing on, a third bar, **Marketing emails today**, counts only your marketing emails. Every person on an email counts as one, so a reply with two people in CC counts as three.

The limits are one total for your whole workspace, not one for each inbox. Two inboxes on the shared address share the same 1,000 and 200.

You see the bars while any of your email uses the shared address. This includes email from your site when your main inbox is Gmail or Outlook. The first two bars go away when you verify your own domain for each product that sends email.

You can also set a daily limit of your own for marketing emails. Click **Set Your Own Marketing Limit**.

## What the colors mean

| Color | Meaning |
|---|---|
| Green | You are under 80% of the limit. |
| Amber | You are at 80% or more. Plan to verify your domain. |
| Red | You reached the limit. |

## What happens at the limit

A reply you send is refused before it is saved, so you keep the text in the box. The message names the limit and the date the count starts again. The monthly count starts again on the first day of the month, and the daily count starts again each day.

If a reply is already in the conversation when its email is refused, the reply shows **Not sent** with the reason. Click **Send Again** when you can send. See [When a Reply Was Not Sent](helpdesk.md#when-a-reply-was-not-sent).

Automatic emails to an address someone typed into your form or wrote from, such as "we got your message", can use at most half of each limit: 500 a month and 100 a day. The rest stays free for the replies your team writes.

Account emails, such as password reset and security mail, are never blocked. The same is true for the people who sign in on your site. Their password reset and sign-in change emails still go out at the limit, and also while your sending is slowed or stopped.

## Sign-up emails from your site

Anyone can type any address into a sign-up page, so sign-up emails have their own limits. These are the emails that confirm a new account, let a person join another of your sites, or confirm a newsletter sign-up.

- Your workspace sends at most 200 of them a day from the shared address.
- One email address gets at most one account email a minute and 3 a day.
- One email address gets a newsletter confirmation at most once an hour and 3 times a day for each site.

When the day's 200 are used, a visitor who signs up reads "We cannot send sign-up emails right now. Please try again tomorrow." The page never says whether an account exists. Everyone who manages billing gets one email that day, and our support team is told. A newsletter confirmation also waits while your sending is slowed or stopped. With your own domain, the limit of 200 a day does not apply.

## What the reply box shows

The same message shows above the reply box under a ticket and above the new-ticket form. People who reply to tickets see it, even without access to Settings. A red message means nothing was sent. Your text is still in the box, or the reply is in the conversation with a **Not sent** label. It has a button, "Verify Your Domain to Send Without a Limit".

- Monthly limit: "You have used all 1,000 of this month's emails on the shared address. Verify your domain to keep replying." It also gives the date the count starts again.
- Daily limit: "You have sent all 200 of today's emails on the shared address. You can reply again tomorrow, or verify your domain now."
- At 80% of the month or the day, an amber message shows the same figures before you reach the limit.
- When WebNesting pauses all email for a short time, an amber message says "Email is paused for a short time. Your reply is not sent. Try again later." Your text stays in the box, so send it again later.

## Emails when you near the limit

Everyone who manages billing gets two emails each month:

- At 90% of the month's 1,000 replies, an email says how many you have left and when the count starts again.
- When you reach 1,000, an email says you cannot send new replies until the count starts again.

Each email has a **Verify Your Domain** button. Account emails, such as password reset and security mail, still go out.

## When too many emails bounce or are marked as spam

The shared address is only as good as the mail sent through it. WebNesting looks at the last 7 days of your sends every 15 minutes. It checks only a workspace with more than 100 sends in that time.

| What it sees | What happens |
|---|---|
| More than 3% bounce, or more than 0.05% marked as spam | You get a warning email, and an amber message shows on the **Email** page, in the dashboard widget and above the reply box. Sending continues. |
| More than 5% bounce, or more than 0.1% marked as spam | Sending from the shared address slows to 10 emails an hour. |
| More than 8% bounce, or more than 0.3% marked as spam | Sending from the shared address stops. |

The spam levels also need a minimum number of complaints: 1 for the warning, 2 for the slowdown and 3 for the stop. One person who marks a message as spam never stops your sending.

Automatic emails to an address that someone typed do not count here, because anyone can type an address that does not exist. If too many of them come back, only the automatic emails of that form or inbox are paused. Everyone who manages billing gets an email, and you turn them back on in the form or on the **Email** page. See [Forms](modules-and-features.md#forms) and [Automatic Emails](helpdesk.md#automatic-emails).

Everyone who manages billing gets one email at each level. A banner shows on the **Email** page and above the reply box and the new-ticket form while sending is slowed or stopped. A reply you cannot send stays in the box.

A slowdown ends by itself when the rates fall. A stop does not end by itself. It ends when you verify your own domain, or when our support team lifts it after a review.

After support lifts it, only the emails you send from then on count toward the rates. With your own domain, these rules no longer apply to you. If your domain later stops working, your emails go out from the shared address again and count again.

A stop that ended through your domain then starts again.

While sending is stopped, the email for each new form submission stops too. Your forms keep every submission. Once a day, from 8 am in your workspace's time zone, everyone who manages billing gets one email with the number of new submissions for each form and a link to it. The email comes only on a day with new submissions. It holds no details of the people who filled in the forms. These emails end when the stop ends.

## Where you see the reminder

- After your first test email in the add-inbox steps, a blue message says the shared address has a monthly limit and offers **Verify Your Domain**.
- On the **Email** page, the same kind of message shows once you have used half of the month's limit.
- The **Email Deliverability** dashboard widget shows both bars and the same reminder. When sending from the shared address has stopped because too many emails bounced or were marked as spam, the widget tells you and has the same button to verify your domain. Add it from the widget list on the workspace dashboard. If your replies go out from your own mailbox (Gmail or Outlook) or your own domain, but form emails or campaigns still use the shared address, the widget says so and still shows their limits.
- The welcome email you get after setting up email mentions it as one of the next steps.

Select the X on a blue message to hide it. A workspace with its own verified domain sees none of these. The widget then shows how your own domain is doing.

## Send without a limit

Verify your own domain. Your emails then leave from your own address, and the limit no longer applies.

1. Open **Settings**, then **Email**.
2. Under **Sending limits**, click **Why This Limit**.
3. Select **Verify Your Domain to Send Without a Limit**.
4. Follow the add-inbox steps.

The shared address serves many workspaces, so the limit protects the sending reputation they all share.
