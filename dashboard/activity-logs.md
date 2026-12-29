# Activity logs

**Last verified:** 2026-12-28 2:15pm

Activity logs keep a record of everything that happens on your site. Every time someone makes a change, whether it is editing a page, updating settings, or managing team members, it is recorded in the activity log.

![The site dashboard with the Activity Log widget circled in orange, listing recent page changes with who made them and when](../images/dashboard/activity-log.png)

The Activity Log shows recent actions taken in your site's dashboard, including page edits, setting changes, and content updates.

---

## What activity logs track

Your activity log captures each change to your content and records, whoever makes it. This includes things like:

- Creating, editing, or deleting pages
- Uploading or removing media files
- Changing site settings
- Creating or editing articles, products, events, or other content
- Adding or removing team members
- Changing roles and permissions
- Enabling or disabling modules
- Orders, bookings, form entries and comments from your visitors
- Changes by an automation, a connected app or a payment provider

Each log entry includes what happened, who did it, and when it occurred. A change to content names the item by its own title, for example: Updated the "Summer Sale" Product. When you edit an item, the entry also lists the fields you changed, for example "Changed Price and Status". A change of a product's stock by hand has its own entry with the old and the new number, for example: Changed the stock of "Blue Mug" from 10 to 15.

When no team member made the change, the entry says who did: a visitor, an automation, or a service such as your payment provider. An entry about a contact made this way shows a number instead of the person's name.

When someone leaves your workspace, their entries keep their name. If they never saved a name, members see **Unknown**. The workspace owner and admins see that person's email address. The notification bell works the same way, and so do @-mentions in contact notes, tasks and tickets.

---

## Viewing your site's activity log

To view your site's activity log:

1. Open your site and go to its **Dashboard**.
2. Look for the **Activity Log** widget. It shows a timeline of recent actions on your site.
3. Each entry shows what was changed, who made the change, and how long ago it happened.

The most recent activity appears at the top, so you can quickly see what has been happening on your site.

> **Tip:** If the Activity Log widget is not on your dashboard, click **+ Add Widget** at the bottom of the page and select **Activity Log** from the list.

---

## Types of logs available

WebNesting tracks different types of activity across your site.

### Site activity

This is the main activity log that records content and configuration changes. It covers:

- Page creation, edits, and deletions
- Media uploads and removals
- Content changes (articles, products, events, etc.)
- Settings changes
- Team member and permission changes
- Module changes

This is the log you will use most often.

### Workspace activity

The workspace has its own activity log. It shows workspace-level changes and the activity of all your sites in one place. See [Workspace Activity Log](#workspace-activity-log) below.

---

## Searching and filtering logs

The Activity Log widget on your dashboard shows the most recent entries. You can adjust how many entries are shown:

1. Click the gear icon in the top right corner of the Activity Log widget.

   ![The gear icon on the Activity Log widget](../images/dashboard/activity-logs-widget-settings-icon.png)

2. In **Number of entries**, choose 10, 25 or 50 entries.
3. In **Filter by type**, choose **All activity**, **Page edits**, **Settings changes** or **User activity**.
4. Click **Save Settings**.

![The Activity Log Settings dialog with the Number of entries setting circled in orange, above Filter by type](../images/dashboard/activity-logs-widget-settings.png)

> **Tip:** If you are looking for a specific change, try filtering by type first. This narrows down the list and makes it easier to find what you need.

---

## Workspace activity log

If you manage multiple websites through a workspace, you have access to a workspace-level activity log that shows activity across all your sites and workspace-level changes in one place.

### What the workspace activity log tracks

The workspace activity log captures everything that happens at the workspace level, including:

- **Workspace settings**: each change to the workspace name, description, picture or time zone has its own entry with the old and the new value, for example: Changed the workspace name from "Harbor Studio" to "Harbor Studio Ltd". The log never shows a password or other secret
- **Connected AI apps**: when someone allows an AI app to act in the workspace, and when that connection ends. Anyone who can see **API Access** sees these entries
- **Logged time**: when someone logs, changes or deletes time on a task or a ticket. You see these entries only for people whose hours you can see in the [Time Report](tasks-and-projects.md#time-report)
- **Site management**: Creating new sites
- **Team changes**: Inviting members, removing members, updating member details
- **Invitation activity**: Revoking pending invitations
- **Role management**: Creating, updating, or deleting permission roles
- **Permission changes**: Updating role permissions, member role assignments, permission overrides
- **Product changes**: Enabling or disabling workspace products (Marketing, Helpdesk, Tasks)
- **Payments**: One line for each payment, with its amount, for example: Paid invoice #61. A payment that did not go through says that it was started and not finished
- **Contact lists and tags**: Adding a contact to a list or taking it off, and tagging or untagging a contact. Each entry names the contact and the list or tag

In addition to workspace-level events, the log also shows activity from all your individual sites, giving you a single view of everything happening across your workspace.

### Viewing the workspace activity log

![The workspace Activity Log page with the list of time, event, source and resource, and the Filters button circled in orange](../images/dashboard/activity-logs-workspace-page.png)

1. Go to your **Workspace** dashboard.
2. Click **Settings** at the bottom of the icon rail, then **Activity Log**.
3. You will see a chronological list of all activity across your workspace and sites.

Each entry shows:
- **Time** the action occurred
- **Event**: what happened, in plain language, and who did it. A change to content names the item by its title. When a person does the same thing several times in a minute, it is one line with the number of times
- **Source**: whether it was a workspace-level action or which site it occurred on
- **Resource**: the type of content or setting that was affected

Click any entry to open it. It shows:
- **What changed**: the old and the new value of each field. Older entries do not have this part. You see this part only when you may open the item. For a contact, and for your own tables and collections, only the workspace owner and admins see the old and the new value, for 90 days. Everyone else sees which fields changed
- Who did it, when, and from which browser and device
- A button that opens the item, such as a ticket

With the keyboard, press Tab until the entry's time is selected, then press Enter. Press Enter again to close it.

### Filtering the workspace activity log

The workspace activity log includes several filters to help you find specific activity:

- **Person**: See what one person did. The list also has the Support User and **The system**, for things that happen on their own
- **Source**: Filter by workspace-level activity or activity from a specific site
- **Resource**: Filter by the type of content (for example, only show page changes or only show permission changes)
- **When**: Choose **Any time**, **Today**, **Last 7 days**, **Last 30 days** or **Custom** (a start and an end date). The dates are your own days, in the timezone on your profile, the same days the list shows next to each entry.
- **Search**: Type keywords to search across all activity entries

To open the filters, click **Filters** at the top right of the page.

![The Filters panel open beside the list, with the Source, Resource and When choices](../images/dashboard/activity-logs-workspace-filters.png)

Filters apply the moment you pick them, so there is nothing to submit. If you use the same combination often, click **Save as View** in the filter panel to keep it as a named view you can return to with one click.

> **Tip:** Use the source filter to quickly see all changes made to a specific site, or set it to "Workspace" to see only workspace-level management activity.

### Real-time updates

The workspace activity log updates in real time. When a team member makes a change anywhere in your workspace, the new entry appears automatically; you do not need to refresh the page.

---

## Notification bell

Recent activity also appears in the notification bell at the top of your workspace dashboard. This gives you a quick glance at what has been happening without needing to open the full activity log.

Click the bell icon to see recent activity. It opens on **For You**, and the red number on the bell counts only the new notices there. **All** has its own number. **For You** lists what is meant for you: a ticket somebody assigned to you, a comment that mentions you, a task that is due today, the number of your late tasks, a form a visitor sent, or a payment that failed. When you read a line, it stays new for your teammates until they read it too. You get the line about a form only when your email address is on that form and your role can open its entries. A busy form gives you one line for the hour, not one for each message. Something in **For You** is not listed a second time as team activity. A change to content names the person and the item, for example **Ana** updated Summer Sale. The line under it says what the item is and on which site: Product · Shop. When the same thing happens more than once, it is one line with the number of times. Click a notification to open the item. If someone deleted the item, you go to its list instead.

The bell only shows what **other people** did (plus things that happen on their own, like an incoming ticket). Your own changes don't ring the bell: you get a confirmation right where you made them, but they are always in the full activity log. A teammate who opens an email or downloads a file of a ticket doesn't ring it either. Neither do visitors who sign in to your site.

While you edit a site in the builder, a pop-up shows only for activity on that site. Activity on your other sites and on the workspace still goes to the bell, where it counts as new, but it does not pop up over your work.

### Choose what the bell tells you

1. Click your avatar in the top right corner and choose **Manage Account**.
2. Click the **Notifications** card.
3. Turn each kind of notice on or off. Your choice is saved at once.

The choices are only yours and count in every workspace. You choose the emails there too: see [Notification settings](../account/notification-settings.md). Two kinds are off until you turn them on: **A new ticket has nobody assigned** and **A new task has nobody assigned**.

You only get notices that fit your role. If your role changes, or somebody stops sharing an item with you, the notices about it go away.

A notice opens the page it is about. If your role cannot open that page, the notice opens the closest page that you can open. If there is no such page, the notice is only text, and a click marks it as read. To do something about it, ask your workspace owner.

### Get a notice again later

1. Open the bell and click **Remind Me Later** on a notice.
2. Choose **Later Today** (in 3 hours), **Tomorrow**, **Next Week** or **Pick a Date**.

The notice leaves the bell and comes back as new at that time. Tomorrow, next week and a date come at 8:00 in the morning, in your time zone. Late in the evening, **Later Today** is not in the list.

A task and a ticket have the same button. If you ask again for the same task or ticket, the new time replaces the old one.

### Desktop notifications

WebNesting can also show a notice on your computer's desktop when something needs you, even while you work in another tab. To turn it on:

1. Click the bell icon.
2. Click **Turn On Desktop Notifications** at the bottom of the list.
3. Choose **Allow** in your browser's prompt.

The button shows until you choose **Allow** or **Block**. If your browser blocks notifications, the bell says so. To get them again, allow notifications for WebNesting in your browser's site settings.

> **Tip:** The notification bell shows activity from all sites you have permission to access. If you do not see activity from a particular site, check with your workspace owner about your permissions.

---

## Why logs are useful

Activity logs serve several important purposes:

### Tracking changes

When you or a team member makes a change to your site, the log records exactly what was done and when. This is helpful if you ever need to review what changes were made to a particular page or setting.

### Troubleshooting

If something on your site does not look right, the activity log can help you figure out what changed. Check the recent entries to see if a recent edit might be the cause.

### Accountability

When multiple people manage your site, the activity log shows who made each change. This makes it easy to follow up with the right person if you have questions about a particular update.

### Peace of mind

Even if you manage your site alone, the activity log gives you a clear history of everything you have done. If you ever wonder "Did I publish that page?" or "When did I change that setting?", the log has the answer.

---

## How long logs are kept

WebNesting keeps each workspace and site activity log entry for 1 year, then deletes it.

Entries about API access tokens in the workspace activity log go sooner: after 30 days, or 365 days on the Growth and Pro API plans.

When someone changes a contact, the entry keeps the old and the new value for 90 days. This covers the name, email, phone, company, status, source, sites and email choices. After 90 days, the entry only says which fields changed. Your own custom fields follow the same rule. So do the values in your own tables and collections. For a note, the entry only says that the notes changed.

An import has one entry with the number of contacts. Each new contact also has its own short entry. If you chose **Update** or **Overwrite**, each contact it changed also has its own entry with the old and the new values, under the same rules. The log shows these entries as one line, for example "Updated a contact with an import · 12 contacts". Open the line to see each contact and what changed. A large import has one such line on each page of the log.

When you erase a contact with **Erase for Good**, their entries stay. WebNesting replaces their email address with **[erased]** in them, and deletes the old and new values at once.

> **Tip:** Make it a habit to glance at your activity log when you log in. It takes just a few seconds and helps you stay on top of what is happening on your site, especially if you have team members making changes.
