# Contacts management

**Last verified:** 2026-12-24 2:07pm

Contacts are your audience database in WebNesting. Every person who submits a form on your website, signs up for your newsletter, or is imported from a spreadsheet becomes a contact. Use the Contacts system to keep track of who your audience is, organize them into lists, and connect them to your marketing, forms, and support tools.

![The Contacts list showing name, company, tags, status, stage, lead score and created date, with the Add Contact button ringed in orange](../images/dashboard/contacts-management-contact-list.png)

---

## What are contacts?

Think of Contacts as your digital address book for everyone who interacts with your business. Each contact record stores a person's name, email address, phone number, and any other details you want to track. Contacts are the foundation that ties together your forms, email marketing, and Helpdesk features.

Contacts live at the workspace level, which means they are shared across all the websites in your workspace. A customer who fills out a form on one of your sites and submits a support ticket on another is still one contact -- not two separate records.

---

## Adding contacts

You can create contacts one at a time directly from your workspace dashboard.

1. Go to the **Contacts** section in your workspace sidebar.
2. Click **+ Add Contact**.
3. Fill in the contact details:
   - **Email** (required) -- The contact's email address. This is the primary identifier for every contact, so each email address can only appear once.
   - **First Name** -- The contact's first name.
   - **Last Name** -- The contact's last name.
   - **Phone** -- A phone number.
   - **Company** -- The company this contact is associated with (if any).
4. If you use Marketing, answer **Can this person get marketing email?** This answer is required:
   - **Yes, they agreed** -- the contact is **Subscribed** and can get your workspace-wide campaigns.
   - **Not yet** -- the contact is **Pending** and gets no marketing email until they agree to it.
5. If you use Marketing and have lists, pick one in **Add to List** to put the contact on it right away. This is optional.
6. Set the contact's status:
   - **Active** -- The contact is current and engaged.
   - **Inactive** -- The contact is no longer active but you want to keep their record.
7. Save the contact.

> **Warning:** Choose **Yes, they agreed** only when the person asked to hear from you. Adding someone's address is not the same as them agreeing.

> **Tip:** You do not need to fill in every field. Only the email address is required, plus the marketing email answer when you use Marketing. You can always come back and add more details later.

---

## Importing contacts

If you have an existing list of contacts in a spreadsheet, you can import them all at once using a CSV file.

### How to import

![The Import contacts window with the Choose CSV File button ringed in orange](../images/dashboard/contacts-management-import-csv.png)

1. Go to the **Contacts** section in your workspace sidebar.
2. Click the **Import CSV** button.
3. Click **Choose CSV File** and pick your file.
4. Map your CSV columns to contact fields -- the system will show you the columns from your file and let you match each one to a contact field (email, first name, last name, phone, company, or any custom field you have created). The first row of your file must hold the column names, not a person.
5. Choose how to handle duplicates (contacts whose email address already exists in your database):
   - **Skip** -- Leave the existing contact unchanged and do not import the duplicate row.
   - **Update** -- Merge the new information into the existing contact record. Existing data is kept for any fields not included in the import.
   - **Overwrite** -- Replace the existing contact's data entirely with the imported data.
6. If you use Marketing, answer **Can these people get marketing email?** This answer is required, and it counts for everyone in the file:
   - **Yes, they all agreed** -- the contacts are **Subscribed** and can get your workspace-wide campaigns. A person who stopped your marketing email before stays unsubscribed.
   - **No, or I am not sure** -- new contacts are **Pending** and get no marketing email until they agree to it.
7. Click **Import** to start the process.

After the import finishes, you will see a summary showing how many contacts were created, updated, and skipped.

With **Update** or **Overwrite**, WebNesting keeps the old and the new values of each contact that changed for 90 days. You find them in the **Activity** tab of the contact and in the workspace's **Activity Log**. Only the workspace owner and admins see the values. Everyone else sees which fields changed. For a custom field, no value is kept.

### Preparing your CSV file

For the smoothest import experience:

- Make sure your file has a header row with column names (like "Email," "First Name," "Last Name").
- The email column is required -- rows without a valid email address will be skipped.
- Save your file in CSV format. Most spreadsheet applications (Excel, Google Sheets, Numbers) can export to CSV.
- For a custom **Date & Time** field, write each value as year-month-day and a 24-hour time, like `2026-09-24 14:30`. It's read in your own timezone. The preview tells you about any value it can't read, and those are left empty.

> **Tip:** Start with a small test import of five to ten contacts to make sure your column mapping is correct before importing your full list.

---

## Contact details

Click a contact in your list to open their page. It slides out over the list, so you keep your place. Use the arrows at the top to move to the previous or next contact in the list, and the link icon to copy a link to this contact.

![A contact's page showing their details, tabs and recent activity](../images/dashboard/contacts-management-contact-detail.png)

The page has two parts:

- **On the left:** who the person is (name, status, email, phone, company), a few numbers that sum them up, and tabs for their history and the records about them.
- **On the right:** their details, which you can change in place, and the settings for how you may contact them.

### At the top

Under the name you see the email address, the phone number and the company:

- Click the copy icon next to the email to copy the address.
- Click the phone number to call it from a device that can make calls.
- Click the company to open its page.

To email the person, open a ticket for them from the **Tickets** tab (see below). The email then goes out from your Helpdesk and the whole conversation stays on their page.

Below that, small boxes show the numbers that matter for this person, such as **Open tickets**, **Open tasks** and, when they have had campaign emails, the **Campaign emails** count and the open and click rates. A number with nothing to show is left out.

### Tabs

- **Activity** -- everything that happened with this person, newest first: notes your team wrote, what an import changed, forms they sent on your sites, sites and lists they joined, lists they left, when they agreed to get email and when they unsubscribed (with their reason, if they wrote one), campaign emails they were sent, opened or clicked, automations they entered and the emails those sent, bounces and spam reports, tickets they opened and tasks about them. Each entry links to the ticket or task where there is one. Use **Show** at the right of the tabs to see only one kind, for example only **Helpdesk**. Click **Load more** at the bottom to go further back.
- **Notes** -- notes your team keeps about this person. Write a note in the box and click **Add Note**. Type **@** to mention a teammate; they get a notification with a link to this contact. Only your team sees notes. You can edit or delete your own notes.
- **Tickets** (if you use the Helpdesk) -- this person's tickets with their status. Click **+ New Ticket** to write to them; the new ticket is already addressed to them.
- **Tasks** (if you use Tasks) -- tasks about this person. Click **+ New Task** to create one; it is already linked to them. A task linked to a contact shows the contact under **Contact** on the task, with a link back here.

### Changing their details

The right side shows when the contact was added, how (form submission, CSV import, site signup, and so on) and their last activity. Under that are their details:

- **Email**, **First Name**, **Last Name** and **Phone** -- click the field, type, then press Enter or click outside it to save. Press Esc to undo what you typed.
- **Company** -- pick a company, or **No company** to unlink it.
- **Status** -- Active or Inactive.
- Any **custom fields** your workspace has.

Each change saves as soon as you make it. There is no separate Edit or Save button.

### Can we contact them?

This section holds the settings that decide what you may send this person.

**Email marketing** (if you use Marketing):

- **Subscribed** -- the contact receives your workspace-wide marketing emails.
- **Unsubscribed** -- the contact opted out of marketing emails, or marked one of your emails as spam.
- **Bounced** -- the contact's email address is not deliverable.
- **Pending** -- the contact has not opted in to workspace-wide email. A contact you add by hand with **Not yet**, and a contact from a form, start here. The contact's page says so, in the same words as the **Add Contact** window.

Setting someone to **Subscribed** is what makes them reachable by workspace-wide campaigns, so only do it for people who have genuinely agreed to hear from you.

Setting someone to **Subscribed** does not put them back on a list they left. The **Lists** section shows such a list as **Left on** with the date, and campaigns to that list skip them. When they ask to join again, choose **Add Back** next to the list and confirm. Adding them from the picker or importing their address in a CSV keeps them off the list too, and tells you so. After you set a contact to **Subscribed**, the page says how many lists they stay off.

You can't pick **Bounced** yourself. WebNesting sets it when an email to the contact fails for good (the address does not exist), and campaigns then skip the contact. If the address was wrong and you have fixed it, you can set the status back to **Subscribed**. An email that fails only for now, for example because the mailbox is full, does not change the status.

When a contact marks one of your emails as spam, WebNesting sets them to **Unsubscribed** and unsubscribes them from your lists, the same as if they had used the unsubscribe link. Campaigns skip them. The **Lists** section on their page still names each list, marked **Unsubscribed**. Point at it to see when they unsubscribed. The campaign's **Marked as spam** count on its **Performance** tab goes up by one.

**Helpdesk automatic emails** (if you use the Helpdesk): set it to **Off** and that person stops getting the Helpdesk's automatic emails: the "we got your message" confirmation and the "your ticket is resolved" notice. Replies your team writes still reach them. The workspace-wide switches for these emails are in **Helpdesk > Settings > Email** (see [Helpdesk](helpdesk.md#automatic-emails)).

### Sites this person belongs to

When someone creates an account on one of your websites, they appear in your Contacts, and their page shows a **Sites** section: which sites they belong to, when they joined, when they last signed in, and whether they opted in to marketing email on each site. Site opt-ins are separate from the workspace-wide email marketing setting above -- a campaign sent to one site's audience reaches the people who opted in on that site.

- **Remove from this site** takes away their account on that one site and leaves the rest alone.
- Removing them from their **last** site erases the whole contact for good, the same as **Erase for Good** below. The window then names what goes and asks you to type their email first.

You can also filter your contact list by site. **Export CSV** always downloads exactly what the list is showing -- the same filters, search, and sort order -- and confirms what the file held ("Downloaded contacts.csv -- 23 contacts matching your filters"). The file includes each contact's email, name, phone, company, status, tags, sites, and when they were added -- in your own timezone (the one on your profile, or your workspace's), which the column heading names, for example **Created (America/New_York)**.

### Merging two records of the same person

Sometimes one person ends up as two contacts, for example after signing up with a second email address.

1. Open the contact you want to keep.
2. At the bottom of the right side, click **Merge with Another Contact**.
3. Search for the other record and pick it.
4. Where the two records disagree, for example on email or phone, choose which value to keep.
5. Click **Merge and Delete Duplicate**.

The kept contact gets the duplicate's tickets, campaign history, automations, notes, tasks, lists, tags, site memberships and form submissions, and then the duplicate is deleted. Custom table entries that name the duplicate in an Owner Contact column move to the kept contact too.

Form entries and those custom table entries move in the background, so they reach the kept contact within a few minutes. If either record unsubscribed from email or from a list, the kept contact stays unsubscribed.

A merge never makes anyone receive email they opted out of. If both records have their own password for the same website, WebNesting asks you to remove one of them from that site first.

When a person can sign in to your website and the merge drops the address they use for that, WebNesting sends that address one email about the change. Links in older emails to the dropped address, such as a password reset or a sign-up link, stop working.

### Downloading a person's data

Click **Download Their Data** at the bottom of the right side. You get everything the workspace holds about that one person, including their notes, tasks and Helpdesk tickets, for when they ask for a copy of it.

The file holds only the tasks and Helpdesk tickets you can open. Your role decides if you can open tasks or tickets at all, and team visibility can hide some of them. When the file leaves some out, the file and the page say that it is not complete and name what it left out. When this person asks for a copy of their data, ask the workspace owner to download the complete file.

### Deleting a contact

1. Open the contact.
2. At the bottom of the right side, click **Delete Contact**.
3. Confirm the deletion.

WebNesting moves a deleted contact to the trash. To bring one back, open **Filters** on the Contacts page, set **Show** to **Trash**, open the menu on the contact's row and click **Restore**. To restore several at once, select them first. The contact comes back with its details, lists and tags, and nobody is subscribed to email by it. You need permission to delete contacts to see the trash. After 30 days, WebNesting erases the contact for good, the same way as **Erase for Good** (below), and the form entries linked to the contact go too. A contact who comes back no longer has their old website password. They choose a new one with **Forgot password?** on your website, or by signing up there again.

### Erasing a contact for good

Use **Erase for Good** when a person asks you to remove their data. You cannot undo it, and the contact does not go to the trash. You need permission to delete contacts.

1. Open the contact.
2. At the bottom of the right side, click **Erase for Good**.
3. Read the list of what goes. It shows how many form entries the person sent on your sites.
4. Type the person's email address.
5. Click **Erase for Good**.

WebNesting deletes the person's contact record, website login, lists, tags, marketing history and your team's notes about them at once. Next it deletes the form entries linked to their contact on every site in your workspace, and the files sent with those entries. This usually takes a few minutes, and the **Contacts** page shows a note while it runs.

Some data stays after the erase:

- Helpdesk tickets no longer link to the contact, but their messages still show the person's name, email address and words. To delete them for good, email Support and name the tickets.
- A file that another form entry or a ticket reply also uses stays there.
- Form entries sent with the same email address but not linked to the contact stay.
- Tasks about the person stay. A custom table entry that named them as its Owner Contact shows **Deleted contact**.
- Activity log entries about the person stay, but WebNesting replaces their email address with **[erased]** in them. It also deletes the old and new values that the entries kept.
- Copies outside WebNesting stay, such as a CSV you exported or data an integration sent to another service.

[If a person asks you to remove them](../account/requesting-your-data.md#if-they-ask-you-to-remove-them) explains each of these and what to do.

If WebNesting cannot reach one of your sites, the note says the erase stopped, and some form entries or files are still there. Click **Try Again** on the note, or wait: WebNesting tries again each night. If it stops again, email Support.

---

## Seeing how your contacts grow

Add the **Contacts Growth** widget to your workspace dashboard with **+ Add Widget**. Click the calendar icon at its top to pick the period (the last 7, 14, 30 or 90 days). Open its settings to pick what it shows:

- **Totals** -- all your contacts, how many were added in the period (next to the period before), and how many are inactive.
- **New contacts per day** -- a chart of contacts added each day.
- **Where they came from** -- new contacts grouped by how they arrived: a form on your site, a CSV import, the Helpdesk, or added by hand.

The widget only appears for people who can view contacts.

---

## Contact lists

Lists help you organize your contacts into groups. You can use lists to keep track of different audiences, target specific people with email campaigns, or simply stay organized.

![The Lists page showing each list with its type and contact count, and the Add List button ringed in orange](../images/dashboard/contacts-management-lists.png)

There are two types of lists:

### Manual lists

A manual list is a straightforward group of contacts. You explicitly add and remove contacts from the list. A contact stays on a manual list until you remove them or they unsubscribe. A contact who unsubscribes (with the unsubscribe link, or by marking one of your emails as spam) still shows the list on their page, marked **Unsubscribed**, and campaigns to that list skip them.

Use manual lists when you want full control over who is in the group. For example:
- "VIP Customers"
- "Event Attendees 2026"
- "Newsletter Subscribers"

### Segments

A segment is a smart list that includes every contact who matches its rules. Nobody adds contacts to it by hand. Each segment on the Lists page shows its rules in words under its name, such as "Everyone with the tag VIP" or "Everyone who matches all of these: status is active; has the tag VIP". If a list has a description, it shows there too.

New segments can't be created from the Lists page yet, so new lists are always manual. A segment with no rules shows "No conditions yet, so this segment has no contacts."

### Creating a list

1. Go to **Contacts → Lists**.
2. Click **+ Add List**.
3. Fill in the list details:
   - **Title** (required) -- A descriptive name for the list, like "Monthly Newsletter" or "Product Launch Invites."
   - **Description** -- An internal note to help you remember what this list is for.
4. Click **Create List**.

### Finding, opening and copying a list

Type in **Search lists** to find a list by name. If nothing matches, click **Clear Search** to see all your lists again. Click the number in the **Contacts** column to see exactly those people.

Each list has its own name: WebNesting does not save a second list with a name you already use.

To copy a list, open the menu on its row and click **Duplicate**. The copy has the same people, or the same rules for a segment. Nobody is emailed, no automation starts, and nobody's email status changes.

> **Tip:** Lists and tags serve different purposes. Use **lists** to group contacts for a specific purpose, like sending an email campaign. Use **tags** for flexible labels that describe a characteristic, like "VIP" or "Attended Workshop." A contact can be on multiple lists and have multiple tags at the same time.

---

## Tags

Tags are color-coded labels you attach to contacts to categorize them in flexible ways. Unlike lists (which group contacts for a purpose), tags describe characteristics or qualities. A contact can have as many tags as you want.

Common tag examples: "VIP," "New Lead," "Attended Workshop," "Purchased," "Follow Up Needed."

![The Tags page showing color-coded tags with contact counts, and the Add Tag button ringed in orange](../images/dashboard/contacts-management-tags.png)

### Creating a tag

1. Go to **Contacts → Tags**.
2. Click **+ Add Tag**.
3. Fill in the tag details:
   - **Name** (required) -- A short, descriptive label like "VIP" or "Hot Lead."
   - **Color** (optional) -- It starts gray. Choose another color to make this tag easy to spot when viewing your contact list.
4. Click **Create Tag**.

### Applying tags to contacts

Tags are applied from the contact's page. Open a contact, click **Add tag...** in the **Tags** section on the right, and pick a tag. It is added at once. If your workspace has no tags yet, the section says so and links to the **Tags** page. To take a tag off, click the **×** on it. The tag stays in your workspace.

The **Lists** section works the same way: pick a list in **Add to a list...** to add the contact, and click the **×** on a list to take them off it. When there is no list left to add, the section says so and links to the **Lists** page. A list the contact unsubscribed from has no **×**. It stays so that campaigns to that list keep skipping them. Each tag shows how many contacts currently have it applied, so you can see at a glance how your audience breaks down.

> **Tip:** Use tag colors strategically. For example, use red for urgent follow-ups, green for completed actions, and blue for informational labels. This makes scanning your contact list much faster.

### Finding a tag

Type in **Search tags** to find a tag by name. Click the number in the **Contacts** column to see everyone who has that tag.

### Merging tags

If you end up with duplicate or overlapping tags (like "VIP" and "Vip"), you can combine them into one:

1. Go to the **Tags** area and click **Merge Tags**.
2. Choose the tags you want to combine.
3. Choose which tag to keep.
4. Click **Merge Tags**.

Every contact that had one of the merged tags keeps the tag you kept, and the other tags are deleted. A form that added a merged tag to its contacts now adds the tag you kept. The forms change in the background, so on a large account this can take a few minutes. A form entry sent in the meantime still gets the tag you kept. This can't be undone, so double-check your choice before merging.

---

## Companies

Companies let you associate contacts with the organizations they belong to. This is especially useful for B2B businesses where you work with multiple people at the same company.

![The Companies page showing each company with domain, industry and contact count, and the Add Company button ringed in orange](../images/dashboard/contacts-management-companies.png)

### Company information

Each company record can store:

- **Name** -- The company name.
- **Domain** -- The company's website domain (like "example.com").
- **Industry** -- The industry the company operates in.
- **Size** -- The approximate number of employees.
- **Phone** -- A company phone number.
- **Website** -- The company's web address, like example.com or https://example.com.
- **Address** -- The company's physical address.

### Creating a company

1. Go to the **Companies** area within your Contacts section.
2. Click **+ Add Company**.
3. Fill in the company details.
4. Click **Create Company**. The new company opens, so you can add the rest of its details.

### Linking contacts to companies

When you create or edit a contact, you can select a company from the **Company** field. Multiple contacts can be linked to the same company, which makes it easy to see all the people you work with at a given organization.

> **Tip:** If you work primarily with individual consumers rather than businesses, you may not need to use the Companies feature at all. It is entirely optional.

---

## Custom fields

Every contact has standard fields like name, email, and phone. Custom fields let you track additional information that is specific to your business.

For example, a real estate agent might add a "Property Interest" field. A fitness studio might add a "Membership Level" field. A nonprofit might add a "Donation Tier" field.

### Creating a custom field

1. Go to **Contacts → Custom Fields**.
2. Click **+ Add Field**.
3. Fill in the field details:
   - **Display Name** (required) -- The name people see on the form, like "Membership Level" or "Preferred Language."
   - **Code Name** (required) -- Fills itself in from the display name. It uses lowercase letters, numbers and underscores, like `membership_level` or `address_2`.
   - **Type** -- The kind of data this field stores, such as **Text**, **Number**, **Date**, **Checkbox** or **Dropdown**.
   - **Choices** (for **Dropdown** and **Radio Buttons**) -- The values to pick from. Write one on each line.
4. Click **Create Field**.

To change or delete a field later, click its row (or press Enter on it) to open it.

### How custom fields work

Once created, custom fields appear whenever you create or edit a contact. The data is stored on each contact record and can be used for filtering and organizing your contact list.

Custom fields also work with form integrations -- you can map a form field to a custom field so that the information flows directly into your contact records when visitors submit forms.

---

## How contacts connect to other features

Contacts are not just a standalone address book. They connect to several other features in your workspace, creating a unified view of every person who interacts with your business.

### Forms

A form on your website can add everyone who fills it in to your contacts. You turn this on for each form: on the form's **Routing** tab tick **Create a Contact**, and set the email field's **Marketing Field** to **Email**. Both are needed. See [Form Integration](../content-modules/email-marketing.md#form-integration) for the steps.

Form fields can be mapped to contact fields so that names, phone numbers, and custom information flow directly into the right places on the contact record. The contact's source shows the form they came from, so you can see exactly how they found you.

### Email Marketing

If you have the Marketing product enabled, your contacts become the audience for email campaigns. You can:

- Send campaigns to specific lists or segments of contacts.
- Track who opened your emails, clicked links, and engaged with your content.
- Manage subscription preferences -- subscribed, unsubscribed, bounced, and pending statuses.
- Set up automated emails triggered by contact actions.

Each person's engagement with your marketing is recorded on the contact record. The timeline lists the campaign emails from the last 13 months. The email totals on the contact page count every email ever sent.

### Helpdesk

If you have the Helpdesk product enabled, contacts are automatically linked to their support tickets. When a customer submits a ticket, you can see their full history -- previous tickets, form submissions, and marketing engagement -- all in one place.

---

## Searching and filtering

When your contact database grows, finding the right people is simple.

### Searching

1. Go to the **Contacts** section.
2. Enter a name or email address in the **Search** bar at the top of the screen.
3. Pick the person in the results.

If more people match than the results can show, a **View all** link stands under **Contacts**. Select it, and your contacts list shows only the matches.

### Filtering

Filters let you narrow down your contact list by specific criteria:

- **Status** -- Show only Active or Inactive contacts.
- **List** -- Show only contacts on a specific list or segment.
- **Tag** -- Show only contacts with a specific tag applied.
- **Company** -- Show only contacts associated with a specific company.
- **Date** -- Filter by when the contact was created or last updated.
- **Email Marketing** (if you use Marketing) -- Show only **Subscribed**, **Pending** or **Unsubscribed** contacts.
- **Stage**: show only contacts at one or more stages: Subscriber, Lead, Qualified or Customer.
- **Lead Score**: show only contacts with at least a chosen score.

The list also has **Stage** and **Lead Score** columns. Click a column title to sort by it.

You can combine multiple filters to get exactly the view you need. For example, you might filter for "Active contacts tagged as VIP who are on the Newsletter list."

> **Tip:** Do you use the same filters often? Open **Filters**, set them, then select **Save as View…**. The view keeps them for next time.

---

## Lead scores and stages

Every contact has a lead score. The score goes up when the person engages with you, so it shows who is most interested.

Each contact also has a stage: **Subscriber**, **Lead**, **Qualified** or **Customer**. A new contact is a Subscriber. The stage moves forward as the score grows, and it never moves back on its own.

To set the points:

1. Go to **Contacts** and open **Settings**.
2. Find **Lead Scoring**.
3. Enter the points for **Opens an Email**, **Clicks a Link** and **Fills in a Form**. A rule with 0 points is off.
4. Enter the score at which a Subscriber **Becomes a Lead** and the score at which a Lead **Becomes Qualified**.
5. Choose whether **A Paid Order Makes a Contact a Customer**.
6. Click **Save Scoring Rules**.

New rules apply from the next open, click or form entry. Old scores stay as they are. Each email's first open and first click count once, and each form entry counts once.

A paid store order moves a contact to **Customer** only when that email address is already a contact. An order never adds someone to your contacts.

---

## Tips

- **Keep email addresses clean.** Since the email address is the unique identifier for each contact, make sure email addresses are correct before importing. Typos create duplicate records that are hard to clean up later.

- **Use tags generously.** Tags are lightweight and flexible. Create tags for any characteristic that helps you understand your audience -- interests, lead quality, event attendance, purchase history, or anything else relevant to your business.

- **Start with a few manual lists.** Create lists for your most important groups first. Tags let you mark contacts in more flexible ways as you learn more about your audience.

- **Let forms do the work.** Instead of adding contacts manually, set up forms on your website that collect the information you need. Contacts are created automatically from form submissions, saving you time and reducing data entry errors.

- **Review your contacts regularly.** Periodically check for bounced emails, inactive contacts, and outdated information. A clean, up-to-date contact database leads to better email deliverability and more accurate reporting.

- **Use companies for B2B relationships.** If you work with businesses, linking contacts to companies helps you see the full picture -- all the people you interact with at each organization.

- **Define custom fields early.** Think about what information is important to your business and set up custom fields before you start collecting contacts. It is easier to collect the right data from the start than to go back and fill in missing information later.

> **Tip:** Quality matters more than quantity. A database of 200 engaged, well-organized contacts is more valuable than 5,000 outdated records with missing information.

---

## Contacts overview

Click **Contacts** in the left bar, then **Overview**. You see your total contacts, how many were added lately next to the period before, a chart of new contacts per day, where they came from, recent contacts (when Marketing is on) and recent workspace activity. You can add, remove and resize widgets, or pick another dashboard with **⋯ → Use as Contacts Overview**. See [Dashboards and Reports](dashboards-and-reports.md).

## Where to go next

- **[Email marketing](../content-modules/email-marketing.md)**: Learn how to send email campaigns to your contacts.
- **[Workspace products](workspace-products.md)**: Learn about enabling the Marketing, Helpdesk, and Tasks products.
- **[Team and permissions](team-and-permissions.md)**: Control who on your team can view and manage contacts.
