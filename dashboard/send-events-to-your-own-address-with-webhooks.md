# Send events to your own address with webhooks

**Last verified:** 2026-12-28 8:00pm

A webhook sends a message to a web address you own each time something happens in your workspace. Use it to tell your own system about a new contact, a paid invoice or a published page. The message is signed, so your system can check that it came from WebNesting.

## Before you start

- You need API Growth or Pro. On API Starter you can add webhooks alone: see [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes).
- You need the **API Access** permission. The same permission opens **Settings**, **API Access**.
- You need an address that starts with `https://` or `http://` and that the internet can reach. Use `https://` when you can: `http://` sends the data unprotected. Your developer or your tool's help page can give you one.
- You can have up to 25 webhooks in one workspace.

## Add a webhook

1. Open **Settings** and select **API Access**.
2. Select the **Webhooks** tab.
3. Select **Add Webhook**.
4. Type a **Name**. Everyone in the workspace who can see webhooks sees it.
5. Paste the **Address**.
6. Tick each event you want to send. Pick at least one.
7. Select **Add Webhook**.
8. Copy the signing secret. Store it in a password manager.
9. Select **I Have Saved My Secret**.

The secret appears once. Your system uses it to check the signature on each message. If you close the window before you copy it, make a new secret.

These are the events you can send:

| Event | When it is sent |
|---|---|
| A member joined the workspace | A person accepts an invitation. |
| A site was created | A new site is made. |
| A contact was created | A new contact is added by any route. |
| A Helpdesk ticket was created | A new ticket is opened. |
| An invoice was paid | An invoice is marked paid. |
| A campaign was sent | A campaign finishes sending. |
| A page was published | A page goes live. |
| A page was unpublished | A page goes offline. |

## Check that your address works

1. Find the webhook in the list.
2. Select **Send Test**.

A message appears with what your address answered. A test shows `"test": true` in its body. The **Deliveries** tab lists the test too, so you can look at it again.

## Change, pause or delete a webhook

Open the menu on the webhook's row.

- **Edit** changes the name, the address or the events.
- **Turn Off** pauses it. Events that happen during the pause are not sent later. **Turn On** starts it again.
- **Make a New Secret** replaces the secret. The old secret stops working at once, so give the new one to your system straight away.
- **Delete** removes the webhook and its delivery log.

Behind each webhook stands an automation. When somebody added more to it, such as another block, the menu also has **Edit Automation**. Change its events there.

## Do more with a webhook

A webhook sends every event that you ticked. To send only some of them, or to send your own data, make an automation with the block **Call an API**. For example, send only the tickets of one team. See [Connect automations to other apps](connect-automations-to-other-apps.md).

## See what was sent

Select the **Deliveries** tab. Each row shows the time, the event, the webhook, the status and the answer from your address.

| Status | What it means |
|---|---|
| Delivered | Your address answered with a success code. |
| Trying again | Your address did not answer well. We try again a few times, with longer waits between tries. |
| Failed | We stopped. Your address refused the message, or all tries ran out. |
| Blocked | We could not send to that address. It may not exist, or it may not be open to the internet. |

Use the **Status**, **Webhook** and **Event** filters to narrow the list. Select a row to see its details: the tries, the answer, what went wrong, and the request we sent.

The details hide secrets and personal data. Names, emails and phone numbers show as masked text. Your address received the full message.

We keep deliveries for 30 days.

## Send a delivery again

1. Open the delivery.
2. Select **Resend**.

We send the same message to the webhook's current address. This works even when the webhook is off. Your system receives the same delivery ID, so it can ignore a repeat.

## When your plan no longer has webhooks

We delete nothing. You can still see your webhooks and what was sent, turn a webhook off, and delete it. New events are not sent. When your plan has webhooks again, the ones that are on start to work again. Events from the time between are not sent later.

## If something goes wrong

- **The test says the address could not be found.** Check the address for typos. It must start with `https://` or `http://`.
- **Every delivery shows Blocked.** The address points to a place WebNesting does not send to, such as a private network. Use a public address.
- **Your system rejects the message.** Check that it uses the current secret. A new secret replaces the old one at once.
- **You lost the secret.** Open the row menu and select **Make a New Secret**.
