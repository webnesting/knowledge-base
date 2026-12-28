# Approve content before it goes live

**Last verified:** 2026-12-27 9:21pm

Turn on content approval when a site admin should read each change before visitors see it. Team members write and save drafts as usual. A site admin then approves the draft or asks for changes, and only an approved draft can be published.

It covers every record that has a draft: blog posts, events, products, forms, FAQs, testimonials and more. A data table of your own waits only if its records have drafts. The page of a record, such as the page of a blog post, waits for the approval of that record. This is also true when you publish it from the website builder. Other pages are published in the website builder as usual. Only the code in their HTML components waits.

It also covers the code and the tracking on your site:

- the scripts you add to your site or to a page. See [Scripts wait too](#scripts-wait-too).
- the code in an HTML component. See [Code in HTML components waits too](#code-in-html-components-waits-too).
- Google Tag Manager, Google Analytics and your ad tracking. See [Tracking settings wait too](#tracking-settings-wait-too).

## Who does what

| Person | What they can do while approval is on |
|---|---|
| A team member who edits content | Save drafts, request a review, and publish a draft after a site admin approves it. |
| A site admin (the site owner, the workspace owner, or a member with the Admin role for this site) | Approve or reject a draft in review, and publish any record at any time. |

## Turn content approval on

Reviews are off until you turn them on. You can turn them on for all your websites, or for one website.

### For every website in your workspace

1. Open your workspace.
2. Select **Settings** at the bottom of the left icon rail, then **General**.
3. Under **Reviews**, pick **Admins approve first**.
4. Click **Save Reviews**.
5. Read how many websites change and how many reviews are deleted, with the admin notes in them. Then click **Turn On Reviews**.

This counts for each website that has no choice of its own, and for each website you add later. Only the workspace owner, or a workspace admin who is an admin of every website, can change it.

### For one website

1. In the site menu, open **Site Settings** and click **Site Configuration**.
2. Scroll to the **Publishing** section.
3. Pick one of these:
   - **Same as the workspace:** the **Reviews** setting of your workspace decides. A website starts with this choice.
   - **Anyone can publish:** no reviews on this website, also when your workspace has them on.
   - **Admins approve first:** reviews on this website, also when your workspace has them off.
4. Click **Save Changes**.

A website keeps its own choice when you change the workspace setting. Only a site admin can change it, so a team member cannot turn reviews off for a website.

An AI that works for you cannot change either setting.

> **Before you switch:** when reviews go on or off, every review of that website is deleted. This includes each approval that is not published yet, and each **Changes Requested** review with the admin's note. The drafts stay. Tell your team first. Changes to scripts, code and tracking settings that wait keep waiting for an answer.

## Ask for a review

1. Open the record and write your changes.
2. Click **Request Review** in the bar at the top of the editor. Your unsaved changes are saved first. The same button stands at the bottom of the form, and in the menu of the record in its list.

Each site admin gets an email and a message in the bell. The bar now says **In Review**. You can keep editing, and the admin reads your newest draft.

**Publish** comes back after an admin approves your draft. Until then, nothing you save goes live.

## Approve or reject a draft

The email and the bell message open the record. You can also open it from the list, where its status shows **In Review**.

1. Read the draft in the editor.
2. Click **Approve**, or click **Reject**.
3. If you reject, write a note that says what to change, then click **Reject** again in the window that opens. The note is optional.

The person who asked gets an email and a bell message with your answer and your note. After you approve, they can publish the record. You can also publish it yourself.

## What the status means

The list shows a status next to each record that is not a plain draft. The editor shows the same status in its bar.

| Status | What it means | What to do next |
|---|---|---|
| **In Review** | A site admin has not read it yet. | Wait, or keep improving the draft. |
| **Approved** | A site admin approved this exact draft. | Publish it. |
| **Changes Requested** | A site admin asked for changes. Their note shows in the editor. | Change the draft, then click **Request Review** again. |

An approval covers the draft the admin read. If the author changes the draft while the admin reads it, **Approve** does not approve it. A message asks the admin to reload the page and read the newest draft. If someone changes an approved draft, it needs a new review before it can go live. This includes a change to the fields of a form, the dates and tickets of an event, the options of a product, or the custom CSS of its page. Saving without changes keeps the approval, and so do visits and form submissions. A sale, a refund and a cancelled order keep the approval too, although they change the stock.

When someone changes the stock of a product by hand, that waits for approval like any other change. The new number counts on what is left. For example, you have 10 mugs and a team member changes the stock to 15. Before you approve it, 3 mugs are sold. After the change is published, your store has 12.

After a record is published, its next change starts again as a draft.

## Scripts wait too

This covers the scripts in **Code from Other Services** and in the **Custom Code** group of any page. When a team member adds, changes, moves, copies or deletes a script, or turns it on or off, the change waits. Your live site keeps the script as it was.

A team member asks for approval by saving the script. There is no **Request Review** button for scripts. Each site admin gets an email and a message in the bell.

To answer as a site admin:

1. Open the link in the email or the bell message. The script opens in a side panel.
2. Compare **On your site now** with **After a yes**. You see the settings and the code, old and new.
3. Click **Approve**, or click **Reject** and write an optional note.

An approved change goes live at once. A rejected change leaves your site as it is. The team member can change the script and save it again. To take back a change that waits, click **Withdraw Change** in the same panel.

A site admin needs the **Custom Code** permission to see and approve scripts. See [Team and permissions](../dashboard/team-and-permissions.md#builder-access).

## Code in HTML components waits too

A team member can publish a page that has an HTML component. The page goes live at once, but new or changed code in the component waits for a site admin.

- **Code that changed:** your live page keeps the old code until a site admin approves the new code.
- **A new HTML component:** it shows nothing on your live page until a site admin approves its code. A component that is copied, or moved to another page, counts as new.
- **All languages:** the whole code waits, in each language that changed.

After the publish, a message says how many components wait. The page keeps the status **Unpublished Changes** until the code is approved. Text, images and all other components go live as usual.

When a site admin publishes the page, the code goes live at once.

## Tracking settings wait too

When a team member changes one of these settings, the change waits:

- your Google Analytics ID, your Google Tag Manager container, and when Google's tracking starts
- everything on the **Ad Tracking** page
- **Code for every page's `<head>`** on the **SEO Defaults** page

Turning one of them off waits too, so nobody can stop your tracking without an admin who knows. Your live site keeps the old setting, and the settings page shows **Waits for approval** under the field. Your cookie banner settings never wait, because a visitor's privacy choice counts at once.

## Approve code or a tracking setting

1. Open the link in the email or the bell message. You can also open **Site Settings** and click **Code from Other Services**. The list **Waiting for Approval** stands at the top.
2. Click the change. Compare what is on your site now with what a yes changes.
3. Click **Approve**, or click **Reject** and write an optional note.

An approved change goes live at once. A rejected change leaves your site as it is. For a secret, such as an access token, you see that it changes but never the secret itself.

To take back a change that waits, click **Withdraw Change** in the same panel.

To answer for code, a site admin needs the **Custom Code** permission. To answer for a tracking setting, they need permission to edit Site Settings.

## Common questions

| Question | Answer |
|---|---|
| I do not see the approval bar. | Content approval is off for this site, or you are a site admin and the record is a plain draft. A site admin sees the bar once someone requests a review. |
| Does a new website have reviews? | It follows the **Reviews** setting of your workspace, which is off until you turn it on. |
| Can a site admin skip the review? | Yes. A site admin can publish any record at any time. |
| Does it stop unpublishing or deleting? | No. Those never put new content live, so they need no review. |
| Who gets the review emails? | Every site admin except the person who asked. |

## Related

- [Site settings](../dashboard/site-settings.md)
- [Site checks](../website-builder/site-checks.md)
- [FAQs](faqs.md)
