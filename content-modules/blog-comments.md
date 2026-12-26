# Blog comments

**Last verified:** 2026-12-26 11:30am

Let visitors comment on your articles, and answer them as your site. You decide which comments show.

---

## What blog comments are

Comments show under an article. A visitor writes their name, their email address and a comment. You can also let people comment without a name, or only when they are signed in. Other visitors can answer it. There is one level of answers.

Comments are part of the **Article** module. They need no extra module slot. If you do not have the module yet, see [How to enable the articles module](articles.md#how-to-enable-the-articles-module).

By default comments are on, and a new comment waits until you approve it.

---

## Add comments to your article pages

The **Comments** block shows the comments and the form.

If you turn on the Articles module now, the page design for your articles has the block already. If you had the module before, add the block one time:

1. In the site menu, open **Pages** and click **Articles**.
2. Click **Settings** at the top of the list.
3. Click **Design Your Detail Page**. The page builder opens the design that your articles share.
4. Open the **Add** panel and find the **Site modules** group.
5. Drag **Comments** to the place where you want it, for example under the article.
6. Publish the design.

In the page builder you see example comments, so that you can style the block before the first real comment comes in.

---

## Choose who can comment and what shows

### For the whole site

1. In the site menu, open **Site Settings** and click **Site Settings**.
2. Click **Site Configuration**.
3. Find **Comments** and set what you want:
   - **Allow comments**: visitors can comment on your articles. When you turn this off, comments you already approved still show.
   - **Who can comment**:
     - **Anyone**: a name and an email address are optional. A comment without them always waits for you.
     - **People who give a name and email**: this is the default. The email address is never shown.
     - **Signed-in visitors only**: your website needs visitor accounts and a page to sign in.
   - **Approve before showing**: a new comment waits until you approve it.
   - **Only review a person's first comment**: after you approve one comment of a person, their next ones show at once. This is off by default. When it is on, it counts before **Approve before showing**. WebNesting knows a visitor who is not signed in by their email address only. If you need to be sure who writes, choose **Signed-in visitors only**.
   - **Close comments after (days)**: counted from the day the article is first published. Leave it empty to keep comments open.
   - **When you erase a contact for good**: **Delete their comments** or **Keep them as anonymous**. See [When you erase a contact](#when-you-erase-a-contact).
4. Click **Save Changes**.

### For one article

1. Open the article from **Pages** > **Articles**.
2. Find the **Comments** group in the form.
3. Set **Allow comments** to **Use the site setting**, **On** or **Off**.
4. Set **Approve before showing** to **Use the site setting**, **Required** or **Not required**.
5. Save and publish the article.

What you set on an article wins over the site settings:

- **Allow comments** on **On** keeps the comments of that article open, also after the number of days.
- **Approve before showing** on **Required** holds every comment on that article.
- With **Not required**, comments show at once. A comment without a name or an email address still waits.

> **Tip:** Keep **Approve before showing** on. Then nothing shows on your site before you read it.

---

## Approve, answer or remove a comment

1. In the site menu, open **Pages** and click **Articles**.
2. Click the **Comments** tab. The number on the tab is how many comments wait for you.
3. The tab opens on the comments that wait. Use **Show** to see **All comments**, **Waiting**, **Approved**, **Spam** or **Deleted**.
4. Open the three dots of a comment and pick one:
   - **Approve**: visitors see the comment.
   - **Mark as Spam**: the comment and its answers leave the page.
   - **Reply**: write **Your reply** and click **Send Reply**. It shows at once, with the name of your site. If the comment was still waiting, it is approved too.
   - **Delete**: the comment and its answers leave the page. You find the comment under **Deleted**, and you can approve it again.

You see the tab if you may edit articles.

### Emails about new comments

When a visitor writes a comment, the site owner and each team member who may edit the article get an email. **Open Comments** in the email takes you to the tab. You get no email for a comment that counts as spam. When very many comments come in within an hour, the emails stop for a while, and the comments still show in the tab.

---

## What your visitors see

- The form asks for **Name**, **Email** and **Comment**. The email address does not show on the page. If you let anyone comment, the name and the email are optional, and a comment without a name shows as **Anonymous**.
- If only signed-in visitors can comment, a visitor who is not signed in sees a link to sign in where the form was.
- A visitor who is signed in to your site comments under their own name.
- A visitor can tick **Email me replies**. It is off by default. They then get an email when someone answers in their thread, and each email has a link that stops these emails.
- If comments wait for approval, the visitor reads that the comment is waiting.
- When comments are off or closed, visitors still see the approved comments, with no form.

---

## How spam is stopped

WebNesting checks each comment before it shows:

- A comment that looks like it came from a robot goes to **Spam**.
- The same text from the same person within a day goes to **Spam**.
- A comment with more than 2 links always waits for you, even when approval is off.
- One visitor can send at most 5 comments in 10 minutes and 20 in a day.
- A comment can be at most 5,000 characters long.

Look at **Spam** now and then. If a real comment is there, click **Approve**.

---

## Export or delete one person's comments

A visitor can ask you for the data you have about them, or ask you to delete it.

1. Open the **Comments** tab.
2. Click **Export a Person's Comments** to get a file with all their comments. Click **Delete a Person's Data** to empty them.
3. Type the person's email address.
4. Click **Export** or **Continue**.

> **Warning:** **Delete a Person's Data** deletes the text, the name and the address of every comment of this person on the whole site. You cannot undo this. Answers from other people stay on the page. Above them, the page says "This comment was deleted."

Both buttons show only for a person who may edit every article of the whole site.

### When you erase a contact

When you use [**Erase for Good**](../dashboard/contacts-management.md#erasing-a-contact-for-good) on a contact, the window says how many comments the person wrote on each of your websites. You choose for each website:

- **Delete their comments**: the name, the email address and the text go. Choose this when the person asked for the erase.
- **Keep them as anonymous**: the name and the email address go. The text stays, and the page shows **Anonymous**. Read the comments in the window first: a text can still say who wrote it. Select **Delete this one** for a comment that must go.

The choice from your **Comments** settings is picked for you. A contact that you move to the trash keeps their comments. When WebNesting erases that contact after 90 days, your setting decides.

> **Note:** Comments of other people stay. They can say the person's name too, for example "@Anna". Check them yourself.

---

## Use an AI assistant

If you [connected an AI assistant](../dashboard/connecting-ai-tools.md), it can list your comments, approve them, mark them as spam, delete them and answer them. It asks you before it changes anything.
