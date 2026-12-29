# Helpdesk

**Last verified:** 2026-12-29 10:30am

The Helpdesk gives your workspace a complete customer support system. Use it to manage support tickets, organize your team, build a knowledge base for self-service, and track how quickly your team responds to customers, all from your WebNesting workspace.

---

## What is the Helpdesk?

Think of the Helpdesk as your team's support command center. When a customer needs help, a ticket is created. Your team can see all incoming requests in one place, assign them to the right people, and track every conversation until the issue is resolved.

The Helpdesk is a workspace product, which means it works across all your sites and is shared by your entire team. You enable it from your workspace settings, and it appears in your workspace sidebar right away.

Beyond ticket management, the Helpdesk includes a knowledge base where you can publish help articles so customers can find answers on their own, SLA policies to set response time goals, canned responses for common questions, and satisfaction ratings so you know how your team is doing.

> **Tip:** The Helpdesk is a workspace-level product. To enable it, see the [Workspace products](workspace-products.md) guide.

**Which plan has what.** Every plan has a ready-made inbox with a WebNesting address. It is always included and does not count. Starter adds 1 inbox of your own. Growth has 5 inboxes of your own, teams, SLA policies, time tracking and [rules](automations.md). Pro has no limit on inboxes, and it has satisfaction surveys and [your customers' tickets on your website](#your-customers-tickets-on-your-website) too. On a smaller plan you can add an extra inbox for $9 a month, or a feature alone for $18 a month ($26 for satisfaction surveys). An add-on adds no tickets: the plan sets those. See [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes). You can try Helpdesk free for 14 days, and cancel a plan any time: see [Usage and billing](../account/usage-and-billing.md#free-trial-of-helpdesk-and-marketing).

---

## Your Helpdesk inbox

The inbox is the main view of the Helpdesk. It shows all your support tickets in one place, like a shared email inbox for your whole team.

Click **Helpdesk** in your workspace sidebar. The Helpdesk menu has **Overview**, **All**, **Unclaimed**, **My tickets** and **Watching**, then your teams under **My Teams**, then **Settings**. **Overview** opens your **Helpdesk Overview** dashboard. Change its widgets, or use another dashboard instead (see [Dashboards and Reports](dashboards-and-reports.md#choose-the-helpdesk-tasks-and-marketing-overviews)). **All** opens the **Tickets** list with key details at a glance.

![The Helpdesk Overview dashboard with the Helpdesk menu on the left](../images/dashboard/helpdesk-overview.png)

The columns are:

- **Title**: What the ticket is about
- **#**: The ticket number
- **Status**: Where the ticket is in the support process (for example, Open or In Progress)
- **Priority**: How urgent the ticket is
- **Assigned To**: Which team member is handling it
- **Contact**: The customer who wrote in
- **Received**: When the ticket was submitted

![The Tickets list with the Open, Unclaimed, Closed and All tabs above it](../images/dashboard/helpdesk-ticket-list.png)

Under each ticket title, small gray text shows the first lines of the customer's email. A ticket that did not come from email has no text there.

The gear at the right end of the header row opens **Customize columns**. There you can remove a column, add others such as **Due** (on a plan with SLA policies), **Tags**, **Teams**, **Updated** or **Channel**, and use **Reset to Default** to go back. The menu stays open until you click outside it or press Esc.

You can sort and filter the list to find specific tickets. Use filters to show only tickets with a certain status, priority, channel, assignee, team, tag or date. Click **Filters** to open the filter panel. On a wide screen it opens beside the list. On a phone it opens over the list, and you close it by tapping the dimmed area, pressing Esc, or clicking the X.

The **Channel** filter shows the tickets that came by email, from any form on your website, or from one form. Type a form's name to find it. A form you deleted stays in the list as long as it has tickets. Under **Other** you find the tickets from the web, the emails your team started (**Outbound**), the tickets your team wrote by hand (**Manual**) and the ones an AI app made.

Above the list, quick tabs let you switch what you're looking at with one click:

- **Open**: Tickets still being worked
- **Unclaimed**: Open tickets that no one has picked up yet
- **Closed**: Resolved tickets
- **All**: Every ticket, regardless of status

When you open the Helpdesk, you land on **Open** so you see live work first.

**Unclaimed** is worth a daily look. A ticket is there when it is still **open** and **no one person** is assigned to it, with a team or without one. These tickets go quiet easily, because "the team" is not a person who replies.

The number beside **Unclaimed** in the menu is how many there are across the workspace, and each of your teams further down the menu carries its own count too. That lets a team lead see just their own pile without changing any filters. Assigning a ticket to someone takes it out of the list straight away, and every count drops at the same time.

### Saved views

If you find yourself applying the same filters often, you can save them as a view for quick access. For example, you might create a saved view for "My Open Tickets" or "Urgent Unassigned Tickets." Click **Filters**, set them, then click **Save as View**. Your saved views are in the side menu under **My tickets**, so you can switch between them with one click. A view also keeps the tab you saved it on, such as **Open** or **Closed**.

> **Tip:** Start your day by checking the inbox for any new or unassigned tickets. This helps you stay on top of incoming requests and make sure nothing falls through the cracks.

---

## Creating a ticket

There are several ways a ticket can be created:

- **From the inbox**: Click **+ New Ticket** at the top of the ticket list. You write the first message to a customer, and it opens a ticket.
- **By email**: When a customer emails one of your Helpdesk inboxes, a ticket opens in your list. See [Connecting your email](connecting-your-email.md).
- **From a form on your website**: A form on your site can open a ticket each time someone fills it in. See [Turning a Form on Your Site Into a Ticket](#turning-a-form-on-your-site-into-a-ticket).

### Ticket fields

When you click **+ New Ticket**, you fill in:

- **To**: The customer. Search for a contact, or type an email address. A new ticket goes to one person. You can copy other people when you reply
- **Subject**: A short summary of the issue
- **Message**: What you want to tell the customer
- **Internal note**: Tick this to save a note for your team only. The **To** line then says **Not emailed**

Click **Send** to email the customer, or **Save as Draft** to keep it for later. Any custom fields you added for tickets are in the sidebar, under **Tags**.

When the ticket is open, set these in its sidebar:

- **Status**: The current stage of the ticket (new tickets start as Open)
- **Priority**: How urgent the ticket is (Urgent, High, Normal, or Low)
- **Assigned To**: The team member responsible for resolving the ticket
- **Teams**: The team that should handle this ticket
- **Tags**: Labels to help organize and categorize tickets

---

## Managing tickets

Once a ticket is in the inbox, you and your team can manage it through its lifecycle.

### Ticket statuses

Every ticket has a status that shows where it is in the support process:

- **Open**: The ticket has been received but work has not started yet
- **In Progress**: A team member is actively working on the ticket
- **Pending**: The ticket is waiting on something (for example, a response from the customer or information from another team)
- **Resolved**: The issue has been addressed and the solution has been provided
- **Closed**: The ticket is complete and no further action is needed

To change a ticket's status, open the ticket and select the new status from the status dropdown. Update the status as you make progress so your team always knows where things stand.

### Customizing statuses and categories

Every status belongs to a **category**, and each category **counts as** one of three things: **Open** (still being worked on: shows in the Open tab and your team's counts), **Done** (resolved), or **Closed** (finished without being resolved, like a duplicate). Tickets whose status counts as Done or Closed appear in the **Closed** tab.

Tickets and tasks share one page for this: open **Settings > Statuses** in the menu of your workspace. The list shows each category with its statuses under it. To see only the statuses of the Helpdesk, click **Filters** and pick **Helpdesk** under **Product**.

- **Add a status**: click **+ Add Status** at the top, or **Add Status** beside a category. Name it (for example "Waiting on Customer"), pick its **Category**, and choose a color: one of the six dots, or the **+** for any other color.
- **Where it can be used**: turn on **Helpdesk**, **Tasks** or both. Turning a product off hides the status from its menus. Tickets and tasks that already have it keep it.
- **Reorder statuses**: drag a status up or down inside its category by the handle at the start of its row, or choose **Move Up** or **Move Down** in its menu. Statuses show in this order everywhere: the status menu on a ticket, the ticket list, and the **Tickets by Status** dashboard widget.
- **Choose where new tickets start**: open the menu on a status and choose **Start New Tickets Here**. The list marks it with **New tickets start here**. A status that counts as Done or Closed can't be the start, and the start can't move to such a category.
- **Merge two statuses with the same name**: for example an **In Progress** for tickets and another one for tasks. Edit the one you want to keep and turn on the other product. If its name is taken there, choose **Merge the Two**. A window says what moves to the status you keep. Automations, forms and SLA rules keep working. You can't undo a merge.
- **Edit a status**: open the menu on its row and choose **Edit**. Moving a status into a category that counts differently moves every ticket in it too. Two statuses can't have the same name.
- **Delete a status**: open the menu on its row and choose **Delete**. If tickets or tasks still have it, pick the status they go to first. Deleted tickets and tickets in **Filtered** count too. If no other status is used in the same products, the question says what to do first. The status marked **New tickets start here** can't be deleted.
- **Categories**: click **+ Add Category** to create one, give it a color, and choose what it **counts as**. Rename, recolor, or change an existing one from the menu on its row. A category that still has statuses can't be deleted. Drag categories by their handle to reorder them: their statuses move with them, in every menu.

![The Statuses page with each category and its statuses under it](../images/dashboard/helpdesk-settings-statuses.png)

### Setting priority

Priority tells your team how urgently a ticket needs attention:

- **Urgent**: Critical issue that needs immediate attention
- **High**: Important issue that should be addressed soon
- **Normal**: Standard request with no special urgency
- **Low**: Minor issue that can be handled when time allows

You can set or change the priority when creating a ticket or at any time while managing it.

### Assigning tickets

You can assign a ticket to a specific team member or to a team:

- **Individual assignment**: Assign the ticket to one person who will be responsible for resolving it
- **Team assignment**: Assign the ticket to a team (like "Billing Support" or "Technical Support") so anyone on that team can pick it up

To assign a ticket, open it and use the **Assigned To** and **Teams** fields in the sidebar.

If you move to a plan without teams, the teams already on your tickets stay there. You can take a team off a ticket, or off many ticked tickets at once, but not add a new one.

A teammate who is away has a yellow dot on their picture, in tickets, in tasks and in their lists. When you open a ticket of theirs, a yellow bar at the top says until which day they are away and who covers for them. Under **Assigned To** you can assign the ticket to that person with one click. Tasks have the same link there, but no bar. You set your own time away in your account menu, under **Set Out of Office**. You can also set your first day away and a short note. See [When you are away](../account/notification-settings.md#when-you-are-away).

### Tags

Tags are labels you can attach to tickets to categorize and organize them. For example, you might use tags like "Billing," "Bug Report," "Feature Request," or "Account Issue."

You make them in **Settings > Tags** in the menu of your workspace. Contacts, tickets and tasks share one set of tags, so a tag you make there can also go on a contact or a task. On the same page you rename, merge or delete a tag. Under **Where it can be used** you turn a tag off for a product: it is then gone from the menus there, and what already has it keeps it.

Tags make it easy to spot patterns. Add the **Tags** column to the ticket list to see them. To see only the tickets with a tag, click **Filters** and pick it under **Tags**. If you pick more than one, the list shows the tickets that have any of them. If you notice many tickets tagged "Billing," you might want to update your billing help articles in the knowledge base.

### Watchers

If you want to follow a ticket without being assigned to it, you can add yourself as a watcher with the **Watch** button on the ticket. It then reads **Watching**, and the ticket is listed under **Watching** in the Helpdesk menu. Watchers receive updates when the ticket changes: new comments, status changes, or reassignments, so they can stay informed without being responsible for resolving the ticket.

To come back to a ticket later, click **Remind Me Later** beside **Watch** and pick a time. The bell then reminds you, and only you. See [Get a notice again later](activity-logs.md#get-a-notice-again-later).

### Seeing who else has a ticket open

When a teammate has the same ticket open, their picture shows at the top of the ticket, next to the **Watch** button. A green dot means they are there now. Point at the picture to read their name. If more than three people have it open, the rest show as a number with a plus sign. If nobody else has it open, nothing shows, and you never see yourself, even with the ticket open in two tabs. This helps two people avoid sending the customer two replies.

> **Tip:** Use watchers when a manager wants to keep an eye on a high-priority ticket, or when a team member from another department has related context.

### Checking who sent an email

Each customer email in a ticket has a small mark after the sender's name. It shows whether the sender's email server proved that the email came from the address it shows. Point at the mark, or move to it with the Tab key, to read the details.

| Mark | What it means |
|---|---|
| Green check | The DMARC check passed, or every check passed. The note reads **Verified sender** and lists the other checks. |
| Red triangle | The DMARC check failed, or a check failed and DMARC gave no result. The email may not come from the address it shows. The note names the failed check. |
| Yellow mark | Some checks passed and the others gave no clear result. The note lists each check and its result. |
| Gray question mark | No trusted email server checked the email, so the Helpdesk cannot tell. |

The checks are SPF, DKIM and DMARC, the usual ways an email server proves who sent a message. DMARC decides when it has a result, because it checks the address you see. An email forwarded by the sender's own company can fail SPF and still pass DMARC.

The Helpdesk reads only the checks of the server that received the email for you: the WebNesting email service for your Helpdesk address, or the provider of your connected Gmail, Outlook or IMAP inbox. A sender can write fake check results into an email, so the Helpdesk ignores all other results. An email from an IMAP server the Helpdesk does not know, or from a mailbox import, gets the gray mark.

> **Warning:** Confirm a red-triangle request another way before you act on it. A fake sender often asks for a refund or for private account details.

Your team's replies and internal notes have no mark.

### Reading a customer's email

A customer's email shows in the ticket with the layout and pictures the sender gave it.

Pictures stored on the sender's server wait until you ask for them. A note above the email says how many there are, and **Load Images** shows them. Senders often hide a tiny tracking picture in an email to learn when you open it, so the Helpdesk waits for you. The next time you open the ticket, the pictures wait again. Pictures sent inside the email itself show at once.

When the customer's email program quoted earlier messages below the reply, the Helpdesk folds them away. Click **Show Quoted Text** to read them and **Hide Quoted Text** to fold them again. An email over 5 MB shows its size and a **Load Email** button, so the ticket opens quickly.

Every email and attachment gets a virus check when it arrives. While the check runs, you see the start of the email's text and a note, and the full email appears when the check is done. An email with a threat is quarantined. You can read the start of its text, but you cannot open or download it. A picture in the email that is quarantined or still being checked is listed by name above the email.

Your workspace takes in up to 2 GB of files a day from incoming email and form visitors together. After that, emails still become tickets, but their files are not kept until the next day. The ticket's activity says so, and everyone who manages billing gets one email that day. Ask the customer to send the files again.

The ticket's activity also names a file we could not keep for another reason, for example an empty file. When we cannot finish the virus check of an email after a week of tries, the email stays locked, and the ticket's activity says so. If it had files, ask the customer to send them again.

If an email cannot be shown, you still see the start of its text and a **Download Original** link, so you can open it in your own email program.

---

## Replying to tickets

Communication on a ticket happens through comments. There are two types:

### Replies

Replies are visible to the customer. Use these to respond to the customer's question, provide a solution, ask for more information, or share updates on progress.

### Internal notes

Internal notes are visible only to your team. The customer never sees them. Use internal notes to discuss the issue with teammates, share background information, leave instructions for the next person who works on the ticket, or document your troubleshooting steps.

To add a comment, open a ticket and type your message in the box under the conversation. Choose whether it is a reply (customer-visible) or an internal note (team-only) before sending. Tick **Internal note** at the bottom of the box to write a note. The button reads **Reply** for a reply and **Add Note** for an internal note. While it is ticked, the box says that only your team can see the note.

The **To** line at the top of the box shows everyone who gets the reply, with their name and email address. If it says **Nobody gets this reply yet**, the ticket has no customer. Click the line, search for a contact or type an email address, and press Enter.

To copy a colleague or another person on a reply, click **CC** at the end of the **To** line. Search for a contact or type an email address, and press Enter. You can also paste several addresses, separated by commas. Click the **×** on a person to take them off. A person you add on the **To** line of a ticket that already has a customer goes to **CC** too. Each person gets a copy, and the sent message lists them. You can copy up to 10 people. The customer is never copied on their own reply. If an address is not valid, the reply is not sent and a message names it.

![The reply box under a ticket's conversation, with the Internal note tick box ringed](../images/dashboard/helpdesk-ticket-reply-box.png)

> **Important:** Double-check whether you are writing a reply or an internal note before sending. Replies are visible to the customer, so make sure internal discussions stay in internal notes.

### When a reply was not sent

A reply can be saved in the conversation while its email does not leave. It then has a red **Not sent** label, and the reason is under it. For example, the workspace reached a sending limit, or the customer's address was not accepted.

1. Read the reason under the reply.
2. Fix what it names, such as a wrong email address.
3. Click **Send Again**.

The label goes away when the email leaves. If you click the button twice, the customer still gets one email. Your first-response time counts from the reply that was sent.

**Not confirmed** means the email service did not answer us, so the customer may already have the reply. Ask them first, because **Send Again** can give them a second copy.

A reply never leaves without a file you attached to it. When we cannot send one of its files, the reply shows **Not sent**, and the ticket's activity names the file. The reason under the reply tells you what to do:

- The virus check has not released the file yet. Wait for the check, then click **Send Again**.
- The file is not in your files any more. Delete the reply, write it again and attach the file.
- We could not read the file. Click **Send Again** in a few minutes.

### When a customer's reply opens a new ticket

An email to a ticket's reply address joins that ticket when it comes from the customer, from a person copied on the ticket, from someone who wrote on the ticket, or from a member of your workspace. Any other email to that address opens a new ticket, so a stranger never reads along on your customer's ticket. The same rule applies to an email that comes to your Helpdesk address or a connected mailbox and answers one of the ticket's emails. We keep the text and the files of the email in every case. A line in the new ticket's activity says why:

- The sender is not on the ticket, for example because the customer answered from a second address, or someone answered an email that was passed on to them. The line names the first ticket. Later emails from that address stay in the new ticket.
- The ticket is not here any more, because someone deleted it or the Helpdesk data was deleted. The line names the old ticket number. Ticket numbers go on after a deletion, so an old reply never reaches a new customer's ticket.
- The reply address was damaged on the way, so we cannot tell which ticket it answers.

An email that does not become a ticket at all, for example one with no sender address, gets a line in your workspace's activity log with its sender and subject.

### Editing and deleting your notes

To fix or remove an internal note you wrote, click the **⋮** menu on it and choose **Edit** or **Delete**. An edited note is marked **edited**, and anyone you newly @-mention while editing is notified. Deleting asks you to confirm and can't be undone.

Once a reply is sent, you can't edit or delete it, so the ticket always matches what's in the customer's inbox. Messages from the customer can't be changed either. You can edit or delete your own notes, and your own replies that show **Not sent**.

### Attaching files to a reply

You can send files with a reply, just like in Gmail or Outlook. Click **Attach** at the bottom of the box and choose:

- **From your computer**: upload files straight from your computer. They're kept private in your workspace's Files (in the Helpdesk folder) and emailed with your reply.
- **From Files**: pick files already in your workspace's [Files](media-library.md), including private ones.

Attached files appear in a row under your message, each with its size. Click the **×** on a file to remove it before sending. When you hit Reply, the files are emailed to the customer as real attachments and appear in the ticket conversation. A reply can even be attachments-only, with no text.

A few things to know:

- Files on one reply are limited to **7 MB in all**. A file that is too large stays in the row and says **Not attached**, with the reason. For bigger files, share a link instead.
- Once a reply is sent, its attachments can't be removed (the email has already left): though deleting the file from Files later removes the stored copy.
- Attachments start uploading the moment you add them, and each file shows how far it is. **Reply** waits until your files are ready.
- A reply you did not send stays on its own ticket. Open another ticket, or close this one, and your text and files are there when you come back. Select **Discard** above the box to remove them. A new ticket you did not finish is kept the same way.
- Your text is kept until you close the browser tab. The browser asks first. A message with files is also saved as a **draft** in the conversation: send, edit (from its **⋮** menu), or discard it there. Only the person who wrote a draft can send or discard it, since it goes out under their name.

### Ticket files (internal)

The ticket sidebar has a **Files** section for attaching workspace files to the ticket itself: reference material, logs, screenshots for your team. These are internal only and are **never emailed** to the customer. Remove one anytime with the **×** next to it.

### Change a ticket's title

Open the ticket and click its title at the top, or the pencil beside it. Press Enter or click somewhere else to save. Press Escape to keep the old title. You need permission to edit tickets.

The new title is for your team. Emails to the customer keep the subject they started with, so the conversation stays together in their inbox. **All activity** shows who changed the title.

### Link and merge tickets

Link tickets that belong together. Merge a duplicate into the ticket it repeats.

To link two tickets, open one, click **More actions**, and choose **Link Ticket**. Or click **Link** in the ticket and choose **Another Ticket**. Find the other ticket and say how they are linked. A related ticket is about the same thing. A child ticket is part of this one, and a ticket can also sit under a parent. A ticket has at most one parent, and a child cannot have children. The ticket lists its links below the first message, under headings such as **Child Tickets** and **Related Tickets**. To remove a link, open the menu on its row and choose **Remove Link**. Both tickets stay.

To merge a duplicate, open it, click **More actions**, and choose **Merge Into**. Pick the ticket to keep. A preview shows the messages, files, watchers and child tickets that move. It also tells you how many other people will get your replies, and it warns you when the ticket to keep is closed. Click **Merge** to confirm.

After a merge:

- The duplicate closes, and its messages show on the ticket you kept.
- A link to the old ticket opens the ticket you kept, with a "Merged from #N" note.
- Your replies on the kept ticket also go to the person who wrote the duplicate.
- A new email on the old thread lands on the kept ticket.
- Drafts and replies that were not sent stay on the old ticket.
- Merging sends no email.
- The old ticket takes no replies, status changes or close. Reply on the ticket you kept.
- A merge waits while a reply on the duplicate is still sending. Try again in a minute.

If you delete the ticket you kept, the merged tickets come back, and so do the tasks linked to them.

To act on many tickets at once, tick them in the list and choose **Merge** or **Make Children Of** in the bar that appears. Pick the target ticket. The tickets run one at a time and the dialog shows a result for each. A refused ticket stays ticked so you can see why.

The same bar changes the person, status, priority or teams of all ticked tickets, or deletes them. **Edit All Fields** opens a panel for the other fields too. **Mixed** means that the tickets differ, and only the fields you change are saved.

On a parent ticket, a public reply shows the box **Also send to the N reporters of its child tickets**. It starts ticked when a feature grouped the tickets, for example site check reports, and unticked when you linked them yourself. Each reporter gets the reply on their own ticket.

An address gets one mail, even when it has several tickets or is already on the ticket or its CC list. A ticket you may not open gets no mail. A reply can go to 25 child reporters at most.

If a reply would reach more, nothing is sent and you see a message: untick the box, or reply on the child tickets. The people who wrote in before a merge always get your reply, however many there are.

If a copy does not leave, you see how many. Send the reply again from that ticket.

If you link two tickets a second time, or unlink tickets that are not linked, you see no error. The result is what you asked for.

When a parent has open children, the box **Close the N child tickets too** appears under **Status**. Tick it before you close the parent. The child tickets then get the same status as the parent, also a status you made yourself.

### Linked tasks

If your workspace also has **Tasks**, you can turn a ticket into work for your team. Click **Link** in the ticket, choose **Create a Task**, pick a project, and click **Create**; the task is named after the ticket and linked to it. Linked tasks show in the ticket just like a task's subtasks: status, project, priority, assignee, and due date, which you can change right there, or tick the circle to complete the task. Click a task's name to open it.

If the task is there already, click **Link**, choose **Existing Task**, and find it by name. A task belongs to one ticket: the list says when another ticket has it. To undo a link, open the menu on the task's row and choose **Remove Link**. The task itself stays.

Linked tickets show first, and linked tasks under them. The **Link** button works for both, and stands at the top right.

### Time on tickets

The ticket sidebar has a **Time Tracked** section with the total at the right, so you can record how long a ticket took, handy for billing support hours or seeing where your team's time goes.

- Click **+ Log Time**. In the window, enter the hours and the day, optionally a note, tick **Billable** if it should be billed, and click **Log Time**.
- Or click **Start Timer** and work the ticket. The button shows the running clock. Click it again to stop; the Log Time window opens with the time filled in for you to save. The timer ends when you log its time or choose **Discard**.

The total counts everybody's time. Under it you see your own entries, and those of the people whose hours you may see, as in the [Time Report](tasks-and-projects.md#time-report). The last three show; **Show All** opens the rest. You can change or delete your own time; workspace admins can also change the entries of others that they see. Ticket time also appears in the [Time Report](tasks-and-projects.md#time-report), under **Reports** in the **Home** menu. The report of your ticket time comes with time tracking, on Helpdesk Growth and Pro: see [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes). With **Tasks** on, ticket time is its own **Helpdesk tickets** group there, and you can filter the report to tickets only. See [Tasks and projects](tasks-and-projects.md) for more on the timer and the report.

---

## Using teams

Teams let you organize your support staff into groups based on their specialties or responsibilities. For example, you might have a "Technical Support" team, a "Billing" team, and a "Sales" team.

### Why use teams

- **Route tickets to the right people**: Assign tickets to a team so the right group sees them
- **Shared responsibility**: Any member of a team can pick up tickets assigned to that team
- **Better organization**: Filter your inbox by team to see only the tickets relevant to your group

### Creating a team

1. In your workspace, open **Settings**, then **Teams**. Teams are shared by your whole workspace, so they are not in the Helpdesk settings.
2. Click **+ Add Team**.
3. Give the team a name (for example, "Technical Support").
4. Add team members.
5. Save the team.

Once created, you can assign tickets to the team. Any member of that team can view and work on the assigned tickets.

### Team widgets on your dashboard

Three widgets show a team's work on your workspace dashboard. Add them from **+ Add Widget**, then open the widget's settings and pick a **Team**. The list holds only the teams you can see, and **My team** is the default.

- **Team Workload**: the open tickets and tasks each teammate has. A product that you may not open, or that your workspace does not use, is left out.
- **Team Inbox**: tickets and tasks sent to the team that nobody has taken yet, and the ones you are watching. Each number opens the matching list.
- **Team Activity**: the latest ticket and task activity of the team, with a link to the full activity page.

---

## SLA policies

SLA stands for Service Level Agreement. In the Helpdesk, SLA policies let you set goals for how quickly your team should respond to and resolve tickets. Think of them as response time targets that help you keep your support quality consistent.

### What SLA policies track

Each SLA policy defines two types of time targets:

- **Response time**: How quickly your team should send the first reply to a new ticket. For example, you might set a goal of responding to all Urgent tickets within one hour.
- **Resolution time**: How quickly the ticket should be fully resolved. For example, Normal priority tickets might have a resolution target of 24 hours.

The right side of a ticket shows the time that counts now. Until someone answers, it is **First Answer Due**. After the first answer, it is **Resolution Due**. A time that has passed is red.

### Setting up SLA policies

1. Go to the **SLA Policies** tab in the Helpdesk settings.
2. Click **+ Add Policy**.
3. Under **The policy**, give it a name. **What is it for?** is an optional note only your team sees.
4. Under **When the clock runs**, turn on **Only count time while we're open** if you want the clock to pause outside your business hours. Then choose a schedule under **Which hours should it follow?**. Schedules are set up on the **Business Hours** tab; the field links straight to it.
5. Under **How fast should tickets be answered?**, set the first reply and resolve times in hours. To give a priority a tighter or looser time, fill in its column. Leave a priority blank and it uses the "Every ticket" times.
6. Read the line under the times. It shows what your times mean for a ticket that arrives on a Friday afternoon, and it changes as you type.
7. Click **Save Policy**.

Your workspace starts with a **Default SLA** policy that already gives the most pressing tickets tighter targets: Urgent tickets are due for a reply in 1 hour and a resolution in 4, and High tickets in 2 hours and 8.

![The SLA Policies tab with the Default SLA policy and its Edit Targets button](../images/dashboard/helpdesk-settings-sla-policies.png)

The list shows every time of each policy. A time in gray comes from the "Every ticket" column. To change the times without opening the full form, click **Edit Targets** beside a policy, change the hours, then click **Save Targets**. The first reply can't have more time than the resolution.

New tickets use the policy marked **Default**. To change which one that is, open the **⋮** menu of another policy and choose **Make Default**. Tickets that are open already keep the times they have.

**When your plan has no SLA policies.** Tickets then have no due time, and nothing is marked late or at risk. Starter has no SLA policies; Growth and Pro do, or you can add the feature alone. If you move to a smaller plan, we delete nothing. If your plan gets SLA policies again, every open ticket gets a due time that is still ahead, so no open ticket is late right after the change. The time without SLA policies never counts against you: a ticket that you closed in that time, or that you open again later, gets that time added to its due time. A closed ticket that was already late before the change still counts as late in your reports.

### Business hours

SLA targets can be counted in business hours rather than around the clock. This means if a ticket comes in at 5:00 PM on Friday and your office opens at 9:00 AM on Monday, the SLA clock does not count the weekend.

#### Setting up your hours

1. Go to the **Business Hours** tab in the Helpdesk settings.
2. Click **+ Add Schedule**.
3. Under **Schedule name**, name your schedule (e.g. "Standard support hours").
4. Under **Time zone**, pick the time zone these hours are in; the times you enter are read in that zone, wherever your customers happen to be. **Use the workspace time zone** (the default) follows your workspace's timezone, so the hours move with it if you change it.
5. Under **Opening hours**, toggle each day on or off and set the opening and closing times.
6. Under **Days you're closed**, pick a date, type a name such as Christmas Day, and click **Add**. Each date can be on the list once. A closed day pauses the clock the same way a weekend does.
7. Save the schedule.

As you edit, a note under the week shows what your hours mean in practice: on how many days the clock runs, and when a ticket that arrives on a Friday afternoon would be due.

The list shows the hours of each day, the time zone and the days you are closed. To change a schedule, click **Edit Hours**.

A schedule cannot be deleted while an SLA policy counts its time with it. Its row shows **In use**, and its **⋮** menu has no **Delete**. The info icon beside **In use** names the policies you need to point elsewhere first.

#### Connecting a schedule to an SLA policy

When you create or edit an SLA policy, turn on **Only count time while we're open** and choose which schedule the policy should follow from the dropdown. Every schedule you create on the Business Hours tab appears in that list.

If you leave **Only count time while we're open** switched off, the SLA clock runs around the clock, overnight, weekends and holidays included.

> **Tip:** Even if you do not enforce SLAs strictly, setting response time goals gives your team a clear benchmark and helps you spot when tickets are taking too long.

---

## Canned responses

Canned responses are pre-written replies you can save and reuse when responding to tickets. They save time on common questions and help your team give consistent answers.

### Creating a canned response

1. Go to the **Canned Responses** tab in the Helpdesk settings.
2. Click **+ Add Response**.
3. Under **The reply**, give it a **Name**. Only your team sees it.
4. Write the response text in **Message**. To add a placeholder, click **Insert Field** and pick one, or type `{{` in the text. A placeholder fills itself in when you use the response: the customer's first name, last name, full name, or email; the ticket number or subject; or your own name. For example, "Hi {{first_name}}, thanks for reaching out about #{{ticket_number}}." When you click outside the box, a placeholder shows its name in a small blue label, such as "First name", and your own name shows as it is. Click in the box to see the code again. The list of canned responses shows the same labels. If we don't know the customer's name, `{{first_name}}` becomes "there" for a customer who reads English. In any other language the name is left out, so "Hallo {{first_name}}," becomes "Hallo,". We use the main language of the website whose form opened the ticket. For any other ticket, we use the workspace owner's language. A placeholder that doesn't exist, such as a misspelled one, is named when you save, so a customer never sees it.
5. Under **Finding it**, you can add a **Shortcut**, a short keyword such as /thanks that helps you find the response in the Canned Responses menu. Each shortcut belongs to one response. You can also set a **Category**. Both are optional.
6. Click **Save Response**.

The list shows each response with the start of its text, its category, its shortcut and how many times it was used.

If your workspace lets members see only their own teams, you see, change and delete only the responses for everyone and for your teams.

### Changing or sharing a canned response

Click the name of a response. It opens beside the list, where you can change it and click **Save Changes**.

- The arrows at the top go to the response before or after it.
- The link icon copies the address of the response, so you can send it to a teammate. A teammate who may change the Helpdesk settings can open it.
- The **⋮** menu has **Delete**.
- To go back to the list, click the **X**, press Escape or use the Back button of your browser. If you have changes that are not saved, we ask first.

### Using a canned response

When replying to a ticket, open the **Canned Responses** menu at the bottom of the reply box and pick a response. Type in the menu's search box to find one by its name or its shortcut. The response text goes into your reply with any placeholders already filled in from that ticket: the customer's name, the ticket number, your name, so what you see is what will be sent. You can still edit it before sending.

> **Note:** Picking a canned response replaces whatever is already in the reply box, so choose the response first and add your own words after.

> **Tip:** Create canned responses for your most frequently asked questions. Common examples include password reset instructions, refund policies, shipping information, and "Thank you for contacting us" greetings.

---

## Knowledge base

The knowledge base holds the help articles that answer common questions. When customers can find answers on their own, they do not need to submit a ticket.

Knowledge base articles live on your websites. When Helpdesk is on, each of your sites gets a **Knowledge Base** module. Each article is a page of that site, so it has its own web address and can show in your site menus. An article page shows your site's header and footer, like your other pages, so visitors can get back to the rest of your site.

### Writing an article

1. Open your site in the workspace, then click **Pages** in the site menu and choose **Knowledge Base**.
2. Click **+ New Article**.
3. Write the article in **Content**. You can also set the **Author** and a **Featured Image**.
4. Open the **Page** tab and give the article a **Title**. The **Page URI**, the last part of its web address, fills itself in. You can also set the **Layout**, menu visibility and SEO settings there.
5. Click **Create Draft** to finish it later, or **Create & Publish** to put it on your site now.

The page of an article shows its title, its author, its featured image and its text. That is true for every layout you pick, so an article never loses its text when you change its layout.

After you create the article, its **Content** tab opens the page in the website builder. Use it to add sections around the article.

The **Knowledge Base** list shows each article with its **Updated** date and **Status**. When you change a published article or its page, the status says **Unpublished Changes** until you publish again.

### Organizing articles

Articles nest under other pages the way pages do. Use a parent page, such as a "Help Center" page, to group related articles.

> **Tip:** Write your knowledge base articles as if you are explaining something to a friend. Use plain language, break steps into numbered lists, and include examples where possible. The clearer your articles are, the fewer tickets your team will receive.

---

## Turning a form on your site into a ticket

A form on your website (a contact form, a support request form, a "get a quote" form) can open a Helpdesk ticket every time someone fills it in, instead of just sending you an email. The ticket's title is what the person typed as the subject, else the first line of their message, else their name. The ticket lists every answer the person gave, and follows the same SLA targets and business hours as a ticket that arrived any other way.

This is set per form, and it is off until you switch it on. Turning it on for your contact form does not affect your newsletter signup.

![The Automations tab of a form, with the four switches on. Create a Ticket is the last one](../images/dashboard/form-automations-tab.png)

1. In the site menu, open **Forms** and click **Forms**.
2. Open the form you want, or click **New Form**.
3. Open the **Automations** tab.
4. Switch on **Create a Ticket**. If you cannot, turn on Helpdesk in your workspace settings first.
5. Two more options appear: **Assign to Team**, so the ticket lands with the right group, and **Priority**, which sets how urgently it starts. Leaving both alone sends it to your default queue at normal priority.
6. Click **Publish Changes** (**Publish** on a form that is not live yet).

The switch counts from the moment you publish. The ticket is made by an automation that your form builds. You can open it in the builder to add more steps. See [What happens when somebody sends the form](../content-modules/forms.md#what-happens-when-somebody-sends-the-form).

**The ticket shows its form.** In the ticket's sidebar, the form's name stands under **Channel**. Click it to open the form. Tickets that came in before December 2026 show the name without a link.

**You can reply to the person who filled in the form.** Each ticket is linked to that person's contact, found by the email address they typed (or added, if they are new), the same way a customer who emails you becomes the ticket's contact. Your reply on the ticket goes to that address. If the form has no email box, or the person typed an address that is not valid, the ticket still opens, but it has no contact and a reply cannot be sent.

A contact made this way is not signed up for your marketing email. It counts toward your workspace contacts, like a contact from an email ticket.

> **Tip:** The switch above it, **Create a Contact**, is separate and can be used at the same time. It adds the person who submitted the form to your workspace contacts and signs them up for your marketing email (once they confirm, if you ask new subscribers to confirm by email), and lets you add them to a list or apply a tag. With both switches on, the ticket uses that same contact. For that to work, one of your form's fields needs its **Marketing Field** set to **Email**, so WebNesting knows which box holds the email address.

---

## Connecting your email

Your customers' email can come into the Helpdesk as tickets, and your answers go out by email. You set this up in **Settings > Email**. All the steps are in their own guide: [Connecting your email](connecting-your-email.md).

| You want to | Go to |
|---|---|
| Choose how your mail comes in | [Which way do I pick?](connecting-your-email.md#which-way-do-i-pick) |
| Forward the mail of an address you already have | [Forwarding](connecting-your-email.md#forwarding) |
| Connect a Gmail or Outlook account | [Gmail](connecting-your-email.md#gmail) and [Outlook](connecting-your-email.md#outlook) |
| Get mail at a part of your domain, such as `help.example.com` | [Subdomain](connecting-your-email.md#subdomain) |
| Connect another mail server | [Other Server](connecting-your-email.md#other-server) |
| Answer from your own address | [Send from your own domain](connecting-your-email.md#send-from-your-own-domain) |
| Change, add or remove an inbox | [Change an inbox](connecting-your-email.md#change-an-inbox) |

---

## Filtering email

Some email never needs a reply: newsletters, notices from a service you use, test messages and automatic replies. Email filters keep that mail out of your ticket list, so your team sees only the email that needs them. Filtered email waits in **Filtered** for 30 days, and one click brings any of it back.

### Adding an email filter

1. Click **Settings** in the Helpdesk menu.
2. Open the **Email Filters** tab.
3. Click **+ Add Filter**.
4. If you like, give the filter a name. Without one, the list shows its conditions.
5. Under **When all of these match**, choose what to check, how to compare it, and the value. For example: **Sender domain** **is** `example.com`.
6. To add another condition, click **+ Add Condition**. An email must match all the conditions.
7. Under **Then**, choose what happens to a matching email.
8. Click **Save Filter**.

To change a filter, click its name. It opens beside the list, with how many emails it matched at the top. The link icon copies its address for a teammate. To turn a filter off or delete it, open its **⋮** menu. A filter that is off stays in the list with the word **Off** beside its name.

You can check these parts of an email:

| Check | What it looks at |
|---|---|
| Sender address | The full address the email came from |
| Sender domain | The part after the @ in the sender's address |
| Sent to (To or Cc) | Every address the email went to, including addresses like support+test@ |
| Subject | The subject line |
| Is an automatic message | Whether a machine sent it, such as an auto-reply or a newsletter |

You can compare with **is**, **contains**, **starts with** or **ends with**. Upper and lower case are the same. A `*` matches any text, so `*.example.com` matches every address at a subdomain of example.com.

### What a filter can do

| Choice | What happens |
|---|---|
| **Move to Filtered** (the usual choice) | The email skips the ticket list, notifications and automations. It waits in Filtered for 30 days. |
| **Close quietly** | The email becomes a closed ticket that you can search. Nobody gets a notification and the customer gets no automatic reply. <!-- qc-ignore: seeded-copy-tells until 2027-05-07 owner marketing — "Close quietly" is the action's exact label in the app, and the guide names it as the reader sees it --> |
| **Delete** | The Helpdesk makes no ticket, and you cannot bring the email back. Only your activity log records it. |

> **Warning:** You cannot restore a deleted email. Use **Delete** only for mail you are sure nobody needs.

### The order of your filters

The Helpdesk checks each new email against your filters from the top of the list, and the first filter that matches decides. Drag a filter to change the order.

A reply to an existing ticket is never filtered, so a customer who answers your team always reaches that ticket.

### Test a filter

Click **Test a Filter** above your filters to see what would happen to an email before one arrives. Type a sender, an address it went to and a subject, then click **Test**. The box tells you whether the email becomes a normal ticket, goes to Filtered, or is closed or deleted, and which filter decides. The test sends and saves nothing. Under **Kind of email** you can choose an out-of-office reply, a newsletter or a notice that an email was not delivered, to see what happens to mail that no person wrote.

While you edit a filter, the same test email tells you whether it matches the filter you are editing.

### Never filter

Mail from a sender on the **Never filter** list always becomes a ticket, whatever your filters say. Add a customer or partner by address (name@example.com) or by domain (example.com). A domain also covers its subdomains. To take a sender off the list, click the **×** beside it.

### Built-in filters

The Helpdesk also catches common machine mail for you. Each built-in filter moves mail to Filtered and never deletes it. You can turn each one on or off.

| Built-in filter | Starts | Why |
|---|---|---|
| Mail system messages | On | Mail from mailer-daemon and postmaster addresses comes from mail servers. |
| Bounced emails | On | A notice that an email could not be delivered needs no answer. |
| Out-of-office replies | On | An "I am away" reply needs no answer either. |
| Mail from your own Helpdesk address | On | Mail from your own support address can start a loop of replies. |
| Bulk and automatic mail | Off | Newsletters carry the same marks as mail from some contact forms and customer tools. If you turn it on, check Filtered often for real messages. |

The Helpdesk checks your own filters first, then the built-in ones.

### The filtered list

Open **All** in the Helpdesk menu and click the **Filtered** tab. Each email shows its sender, its subject, the filter that caught it and when it arrived. Click an email to read all of it. A bar at the top of the email says which filter caught it and on which day it is deleted.

- **Restore** turns the email into a normal open ticket. Notifications, the automatic reply and automations run then, as if the email had just arrived.
- **Always Allow Sender** adds the sender to Never Filter and restores the email.
- **Delete Forever** deletes the email now, with its attached files and the saved copy of the email.

A ticket in Filtered can only be read. To answer it, edit it, link it, merge it or add a task to it, restore it first. If a teammate moves a ticket to Filtered while you type a reply, your reply is kept. It is back in the box when the ticket is restored.

The Helpdesk deletes each filtered email 30 days after it was filtered, with its attached files and the saved copy of the email. Filtered email stays out of your ticket counts, the sidebar numbers, reports and SLA times.

### Filter sender from a ticket

When a ticket does not belong in your list, open it and click **Filter Sender**. Then choose one:

- **This email only** moves this ticket to Filtered and adds no filter.
- **Everything from** the sender's address adds a filter for that address.
- **Everything from** the sender's domain adds a filter for the whole domain. Domains that many people share, such as gmail.com, do not have this choice.

If the sender has other open tickets, a checkbox offers to move those too, and says how many it moves. It stays off until you tick it.

> **Tip:** A ticket counts on your plan once a reply goes out for it. An email that a filter moves to Filtered, and that nobody answers, does not count. A ticket you delete stops counting. If the customer replies to it later, the reply opens a new ticket.

---

## Your customers' tickets on your website

Customers with an account on your website can see their own tickets there, answer you and write a new one. This comes with the Pro plan of Helpdesk.

### Turn it on

1. Click the **⋮** menu in the top bar and select **Workspace Settings**.
2. Find the **Client Portal** card and choose the **Website**. It is the same website where [clients follow your projects](client-portal.md).
3. Turn on **Clients can see their tickets**.
4. Click **Save Client Portal**.

Your website gets a page **My Tickets**, and you can change it in the builder. To show the tickets on another page, add the component **My Tickets** to it. The emails about a ticket get the link **See your tickets** for customers who have an account on that website.

### What a customer sees

| Customers see | Customers never see |
|---|---|
| The subject | Internal notes and drafts |
| If the ticket is open or closed | The name of its status, its priority and tags |
| Their own messages and your public replies | Who works on it: your team has the name of your website |
| The files of those messages | Tickets of other people |

If your team starts a ticket, the customer sees it once it has a message for them. If you give a ticket to another customer, that customer sees only the replies you send from then on.

### When a customer writes

- **A reply** works like a reply by email. It tells your team, and it opens a closed ticket again.
- **A new ticket** (**+ New Ticket**) comes into your Helpdesk like any other. Your [email filters](#filtering-email) count for it too.

On a plan without this, customers can't open the list any more. Their tickets stay in your Helpdesk.

---

## Automatic emails

Besides the replies your team writes, the Helpdesk sends a few emails on its own. You choose which ones in **Settings** in the Helpdesk menu, on the **Automatic Emails** tab, under **To customers** and **To your team**. Each is a switch that saves as soon as you flip it, and each shows the exact wording your customers will get. The exception is an email whose automation you changed: its words are then in the automation.

**To your customers:**

| Email | When it's sent | Never sent |
|---|---|---|
| **Confirm we got their email** | A customer emails you and a new ticket opens | For tickets your team starts, for form submissions (the form's own confirmation handles those), or to automated senders such as no-reply addresses, bounce messages, and out-of-office replies |
| **Tell them when their ticket is resolved** | A ticket is marked resolved | For conversations your team started. When an automation closes the ticket, it is also not sent if a machine wrote the last message |

**Each of these two emails has an automation behind it.** Click **Open Automation** under the switch to see it in the builder. There you can write your own words, wait before the email, or add steps, such as a task for your team. You see the link when your role allows you to open automations. "Confirm we got their email" has its own automation for each inbox.

- The switch and the automation always agree. When you pause or delete the automation, the switch goes off and the email stops. Turn the switch on to start it again.
- After you change the automation in the builder, the switch says **This one was changed in the builder. Edit it there.** The page then no longer shows the text of the email, because the text is in the automation. You can still turn it on and off.
- Each ticket gets one "we got your email", and one "resolved" email each time it is closed. That stays so when you copy the automation, or when several automations send the same email.
- These emails are about something that just happened. A ticket that came in, or was closed, more than 14 days ago gets none.
- Automatic senders never get "we got your email", whatever you change in the automation. They also get no "resolved" email when an automation closes the ticket.
- When an email is not sent, the history of the automation says why.
- Sometimes an automation cannot be made. The ticket still opens or closes, and its email waits. The switch and the ticket then say why, and the people who may open automations get a notification. We try again every few minutes, and the email goes out when it works, for up to 14 days. A ticket that was answered or opened again by then gets none. You can still turn the switch off. Then nothing waits any more.

See [Automations](automations.md).

**Answers your automations send.** An automation can answer a customer with a canned response. That is an automatic email too. You find your automations under **Automations** in the left rail. See [Automations](automations.md#emails-to-your-customers).

**To your team:**

| Email | Who gets it |
|---|---|
| **A ticket is assigned to someone** | The person it was assigned to (not when they assign it to themselves) |
| **A customer replies** | The person the ticket is assigned to |

Your team is also notified inside the app either way, so turning a team email off doesn't mean anyone misses anything.

**Up to 100 automatic replies a day per workspace.** After the 100th "Confirm we got their email" of the day, new tickets still open and your team still gets its emails, but customers get no automatic reply until the next day. The day follows your workspace's time zone. A real business rarely gets near 100; the limit stops a flood of spam emails from sending replies without end. Answers your automations send count toward the same 100. So does the "resolved" email when an automation closes the ticket, when you wrote your own words for it, or when its automation starts at something other than the closing. The standard "resolved" email after a person closes a ticket does not count. An automatic reply that is delivered counts its ticket on your plan, the same as a reply from your team. See [Usage and billing](../account/usage-and-billing.md#plans).

**When automatic emails come back.** If too many automatic emails from one inbox go to addresses that do not work, or get marked as spam, we pause the automatic emails of that inbox and email everyone who manages billing. New tickets still open. To start them again, open **Settings**, then **Email**, look at your latest tickets for made-up addresses, and click **Turn Back On** beside the inbox. An inbox connected to Gmail or Outlook is never paused this way.

**When an automatic email could not be sent.** We try it again a few times. If it still does not leave, the ticket says so, with the reason, and the automation shows it under **Needs Attention**. Open the ticket and look for the line in its activity. The customer did not get the email, so write a reply if they need to know.

**Your team's own replies ignore these switches.** Someone chose to send them, so turning an automatic email off never holds back a reply.

### Turning off automatic emails for one person

Sometimes one contact shouldn't get automatic emails: a partner who emails you often, a shared mailbox, or someone who asked you to stop. Open their contact (**Contacts**, then click their name) and find **Can we contact them?** in the sidebar and set **Helpdesk Automatic Emails** to **Off**. They stop getting the confirmation and "resolved" emails, and the answers your rules send. Your team's replies still reach them.

> **Tip:** Automatic emails also carry a standard "this is an automatic message" marker, so a customer's own out-of-office reply doesn't answer them and start a back-and-forth.

---

## Customer satisfaction

You can record how satisfied a customer was once a ticket is closed. This gives you feedback on how well your team handled the support request.

### Recording a satisfaction rating

1. Open a ticket whose status counts as closed.
2. In the ticket sidebar, find **Customer Satisfaction**.
3. Click one to five stars.
4. Add a comment if you like.
5. Click **Submit Rating**.

The sidebar then shows the rating as **Satisfaction**, for example 4/5, with the comment under it. The Helpdesk does not email customers to ask for a rating.

### Seeing your satisfaction score

The **Customer Satisfaction (CSAT)** widget adds up every rating on tickets closed in the period you choose. Add it to your workspace dashboard with **+ Add Widget**, then pick the period (the last 7, 14, 30 or 90 days) with the calendar icon at the top of the widget. Open its settings to choose what it shows:

- **Score and responses**: the average rating out of 5, how many customers rated, and the share who gave 4 or 5 stars, each next to the same figure for the period before.
- **Score trend**: a line of the average rating for each day.
- **Ratings by stars**: how many ratings each star level got.

With no ratings in the period, the widget says so instead of showing a score.

---

## Reports on your dashboard

Three Helpdesk widgets give you reports. Add any of them from **+ Add Widget** on your workspace dashboard or your Helpdesk Overview, and use the calendar icon at the top of the widget to choose the period.

- **Ticket Volume**: tickets opened and resolved each day, with the totals next to the period before. Choose **Split tickets by** to see the same tickets by channel, priority or team.
- **Response & Resolution Times**: the average time to a first reply, the average time to close a ticket, and, when your plan has SLA policies, the share of tickets that met their SLA. Tick only the figures you want.
- **Customer Satisfaction (CSAT)**: described above.

A figure shows a dash when no ticket in the period has the data yet, for example no reply sent. These widgets only appear if your workspace has the Helpdesk and you can view tickets.
