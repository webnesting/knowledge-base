# Email sending limits on the shared address

**Last verified:** 2026-12-16 5:35pm

If your helpdesk sends email from the WebNesting shared address (`@webnesting.email`), the address has a sending limit. This guide shows where to read your use and how to remove the limit.

## Where to see your use

1. Open **Settings**, then **Email**.
2. Find the **Emails this month** bar above your inboxes.

The page shows two bars. **Emails this month** counts the replies you sent this month, against a limit of 1,000. **Emails today** counts the replies and marketing emails you sent today, against a limit of 200. Every person on an email counts as one, so a reply with two people in CC counts as three.

You see the bars while your replies use the shared address. They go away when you verify your own domain for Helpdesk.

## What the colours mean

| Colour | Meaning |
|---|---|
| Green | You are under 80% of the limit. |
| Amber | You are at 80% or more. Plan to verify your domain. |
| Red | You reached the limit. |

## What happens at the limit

A reply you send is refused before it is saved, so you keep the text in the box. The message names the limit and the date the count starts again. The monthly count starts again on the first day of the month, and the daily count starts again each day.

Account emails, such as password reset and security mail, are never blocked.

## What the reply box shows

The same message shows above the reply box under a ticket and above the new-ticket form. People who reply to tickets see it, even without access to Settings. A red message means nothing was sent and your text is still in the box. It has a button, "Verify Your Domain to Send Without a Limit".

- Monthly limit: "You have used all 1,000 of this month's emails on the shared address. Verify your domain to keep replying." It also gives the date the count starts again.
- Daily limit: "You have sent all 200 of today's emails on the shared address. You can reply again tomorrow, or verify your domain now."
- At 80% of the month or the day, an amber message shows the same figures before you reach the limit.
- When WebNesting pauses all email for a short time, an amber message says "Email is paused for a short time. Your reply is not sent. Try again later." Your text stays in the box, so send it again later.

## Emails when you near the limit

The owner of the workspace gets two emails each month:

- At 90% of the month's 1,000 replies, an email says how many you have left and when the count starts again.
- When you reach 1,000, an email says you cannot send new replies until the count starts again.

Each email has a **Verify Your Domain** button. Account emails, such as password reset and security mail, still go out.

## When too many emails bounce or are marked as spam

The shared address is only as good as the mail sent through it. WebNesting looks at the last 7 days of your sends every 15 minutes. It checks only a workspace with more than 100 sends in that time.

| What it sees | What happens |
|---|---|
| More than 3% bounce, or more than 0.05% marked as spam | You get a warning email. Sending continues. |
| More than 5% bounce, or more than 0.1% marked as spam | Sending from the shared address slows to 10 emails an hour. |
| More than 8% bounce, or more than 0.3% marked as spam | Sending from the shared address stops. |

The spam levels also need a minimum number of complaints: 1 for the warning, 2 for the slowdown and 3 for the stop. One person who marks a message as spam never stops your sending.

The owner gets one email at each level. A banner shows on the **Email** tab and above the reply box and the new-ticket form while sending is slowed or stopped. A reply you cannot send stays in the box. A slowdown ends by itself when the rates fall. A stop ends when you verify your own domain, or when our support team lifts it after a review. With your own domain, these rules no longer apply to you.

## Where you see the reminder

- After your first test email in the add-inbox steps, a blue message says the shared address has a monthly limit and offers **Verify Your Domain**.
- On the **Email** tab, the same kind of message shows once you have used half of the month's limit.
- The **Email Deliverability** dashboard widget shows both bars and the same reminder. When sending from the shared address has stopped because too many emails bounced or were marked as spam, the widget tells you and has the same button to verify your domain. Add it from the widget list on the workspace dashboard.
- The welcome email you get after setting up email mentions it as one of the next steps.

Select the X on a blue message to hide it. A workspace with its own verified domain sees none of these. The widget then shows how your own domain is doing.

## Send without a limit

Verify your own domain. Your emails then leave from your own address, and the limit no longer applies.

1. Open **Settings**, then **Email**.
2. Open **Why this limit**.
3. Select **Verify Your Domain to Send Without a Limit**.
4. Follow the add-inbox steps.

The shared address serves many workspaces, so the limit protects the sending reputation they all share.
