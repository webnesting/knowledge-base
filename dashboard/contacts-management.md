# Contacts management

**Last verified:** 2026-12-28 2:15pm

Contacts are your audience database in WebNesting. Every person who submits a form on your website, signs up for your newsletter, or is imported from a spreadsheet becomes a contact. Use the Contacts system to keep track of who your audience is, organize them into lists, and connect them to your marketing, forms, and support tools.

![The Contacts list showing name, company, tags, status, stage, lead score and created date, with the Add Contact button ringed in orange](../images/dashboard/contacts-management-contact-list.png)

---

## What are contacts?

Think of Contacts as your digital address book for everyone who interacts with your business. Each contact record stores a person's name, email address, phone number, and any other details you want to track. Contacts are the foundation that ties together your forms, email marketing, and Helpdesk features.

Contacts live at the workspace level, which means they are shared across all the websites in your workspace. A customer who fills out a form on one of your sites and submits a support ticket on another is still one contact, not two separate records.

---

## Adding contacts

You can create contacts one at a time directly from your workspace dashboard.

1. Go to the **Contacts** section in your workspace sidebar.
2. Click **+ Add Contact**.
3. Fill in the contact details:
   - **Email** (required): The contact's email address. This is the primary identifier for every contact, so each email address can only appear once.
   - **First Name**: The contact's first name.
   - **Last Name**: The contact's last name.
   - **Phone**: A phone number, as you would write it. An extension or a country code is fine. It needs at least three digits.
   - **Company**: The company this contact is associated with (if any).
4. If you use Marketing, answer **Can this person get marketing email?** This answer is required:
   - **Yes, they agreed**: the contact is **Subscribed** and can get your workspace-wide campaigns.
   - **Not yet**: the contact is **Pending** and gets no marketing email until they agree to it.
5. If you use Marketing and have lists, pick one in **Add to List** to put the contact on it right away. This is optional. When you came from a list, that list is already picked.
6. Set the contact's status:
   - **Active**: The contact is current and engaged.
   - **Inactive**: The contact is no longer active but you want to keep their record.
7. Save the contact, or press Enter in one of the text fields.

> **Warning:** Choose **Yes, they agreed** only when the person asked to hear from you. Adding someone's address is not the same as them agreeing.

> **Tip:** You do not need to fill in every field. Only the email address is required, plus the marketing email answer when you use Marketing. You can always come back and add more details later.

---

## Importing contacts

If you have an existing list of contacts in a spreadsheet, you can import them all at once using a CSV file.

### How to import

![The Import contacts window with the Choose CSV File button ringed in orange](../images/dashboard/contacts-management-import-csv.png)

1. Go to the **Contacts** section in your workspace sidebar.
2. Click the **Import CSV** button.
3. Click **Choose CSV File** and pick your file. The first row of your file must hold the column names, not a person. The rest is on one page. To take another file, click **Change**.
4. Look at the **Columns** line. WebNesting matches your columns to contact fields: email, first name, last name, phone, company and your custom fields. When all of them match, click **Check** to see them. When one does not match, the columns open by themselves. Pick a field for it, or leave it on **Do not import**.
5. If you use Marketing, answer **Can these people get marketing email?** This answer is required, and it counts for everyone in the file:
   - **Yes, they all agreed**: the contacts are **Subscribed** and can get your workspace-wide campaigns. A person who stopped your marketing email before stays unsubscribed.
   - **No, or I am not sure**: new contacts are **Pending** and get no marketing email until they agree to it.
6. Choose what happens **if someone is already in your contacts**, by their email address:
   - **Skip**: their contact stays as it is.
   - **Update**: new details are added. Fields that are not in your file stay as they are.
   - **Overwrite**: their details are replaced with the ones in your file.
7. To put everyone on a list or give them tags, pick those too. Both are optional. You cannot pick a segment, because its rules decide who is in it.
8. Click **Import**. The button says how many contacts it imports.

After the import finishes, you will see a summary showing how many contacts were created, updated, and skipped.

With **Update** or **Overwrite**, WebNesting keeps the old and the new values of each contact that changed for 90 days. You find them in the **Activity** tab of the contact and in the workspace's **Activity Log**. Only the workspace owner and admins see the values. Everyone else sees which fields changed. Your own custom fields follow the same rule.

### Preparing your CSV file

For the smoothest import experience:

- Make sure your file has a header row with column names (like "Email," "First Name," "Last Name").
- The email column is required: rows without a valid email address will be skipped.
- Save your file in CSV format. Most spreadsheet applications (Excel, Google Sheets, Numbers) can export to CSV.
- For a custom **Date & Time** field, write each value as year-month-day and a 24-hour time, like `2026-09-24 14:30`. It's read in your own timezone. The window tells you how many values it can't read, and those are left empty.
- For a custom choice field with **More than one answer**, put a comma between the answers, like `Small, Large`.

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

- Click **Copy** beside the email to copy the address.
- Click the phone number to call it from a device that can make calls.
- Click the company to open its page.

To email the person, open a ticket for them from the **Tickets** tab (see below). The email then goes out from your Helpdesk and the whole conversation stays on their page.

Below that, small boxes show the numbers that matter for this person, such as **Open tickets**, **Open tasks** and, when they have had campaign emails, the **Campaign emails** count and the open and click rates. A number with nothing to show is left out.

### Tabs

- **Activity**: everything that happened with this person, newest first: notes your team wrote, what an import changed, forms they sent on your sites, sites and lists they joined, lists they left, when they agreed to get email and when they unsubscribed (with their reason, if they wrote one), campaign emails they were sent, opened or clicked, automations they entered and the emails those sent, bounces and spam reports, tickets they opened and tasks about them. Each entry links to the ticket or task where there is one. Use **Show** at the right of the tabs to see only one kind, for example only **Helpdesk**. Click **Load more** at the bottom to go further back.
- **Notes**: notes your team keeps about this person. Write a note in the box and click **Add Note**. Type **@** to mention a teammate; they get a notification with a link to this contact. Only your team sees notes. You can edit or delete your own notes.
- **Tickets** (if you use the Helpdesk): this person's tickets with their status. Click **+ New Ticket** to write to them; the new ticket is already addressed to them.
- **Tasks** (if you use Tasks): tasks about this person. Click **+ New Task** to create one; it is already linked to them. A task linked to a contact shows the contact under **Contact** on the task, with a link back here.

### Changing their details

The right side shows when the contact was added, how (added by hand, form submission, CSV import, site signup, and so on) and their last activity. Under that are their details:

- **Email**, **First Name**, **Last Name** and **Phone**: click the field, type, then press Enter or click outside it to save. Press Esc to undo what you typed.
- **Company**: pick a company, or **No company** to unlink it.
- **Status**: Active or Inactive.
- Any **custom fields** your workspace has.

Each change saves as soon as you make it. There is no separate Edit or Save button.

### Can we contact them?

This section holds the settings that decide what you may send this person.

**Email Marketing** (if you use Marketing):

- **Subscribed**: the contact receives your workspace-wide marketing emails.
- **Unsubscribed**: the contact opted out of marketing emails, or marked one of your emails as spam.
- **Bounced**: the contact's email address is not deliverable.
- **Pending**: the contact has not opted in to workspace-wide email. A contact you add by hand with **Not yet**, and a contact from a form, start here. The contact's page says so in one short line.

One short line under each choice says what it means. Point at the info icon beside the name to read more.

Setting someone to **Subscribed** is what makes them reachable by workspace-wide campaigns, so only do it for people who have genuinely agreed to hear from you.

Setting someone to **Subscribed** does not put them back on a list they left. The **Lists** section shows such a list as **Left on** with the date, and campaigns to that list skip them. When they ask to join again, choose **Add Back** next to the list and confirm. Adding them from the picker or importing their address in a CSV keeps them off the list too, and tells you so. After you set a contact to **Subscribed**, the page says how many lists they stay off.

A person who unsubscribed can also come back without you. They fill in a signup form on your site, open the page from the email they get, and click **Yes, Email Me Again**. That is a yes for that one site only, so their status becomes **Pending** and not **Subscribed**. See [When someone who unsubscribed signs up again](../content-modules/email-marketing.md#when-someone-who-unsubscribed-signs-up-again).

You can't pick **Bounced** yourself. WebNesting sets it when an email to the contact fails for good (the address does not exist), and campaigns then skip the contact. If the address was wrong and you have fixed it, you can set the status back to **Subscribed**. An email that fails only for now, for example because the mailbox is full, does not change the status.

When a contact marks one of your emails as spam, WebNesting sets them to **Unsubscribed** and unsubscribes them from your lists, the same as if they had used the unsubscribe link. Campaigns skip them. The **Lists** section on their page still names each list, marked **Unsubscribed**. Point at it to see when they unsubscribed. The campaign's **Marked as spam** count on its **Performance** tab goes up by one.

**Helpdesk Automatic Emails** (if you use the Helpdesk): set it to **Off** and that person stops getting the Helpdesk's automatic emails: the "we got your message" confirmation and the "your ticket is resolved" notice. Replies your team writes still reach them. The workspace-wide switches for these emails are in **Helpdesk > Settings > Automatic Emails** (see [Helpdesk](helpdesk.md#automatic-emails)).

### Sites this person belongs to

When someone creates an account on one of your websites, they appear in your Contacts, and their page shows a **Sites** section: which sites they belong to, when they joined, when they last signed in, and whether they opted in to marketing email on each site. Site opt-ins are separate from the workspace-wide email marketing setting above: a campaign sent to one site's audience reaches the people who opted in on that site.

- **Remove from This Site** takes away their account on that one site and leaves the rest alone.
- Removing them from their **last** site erases the whole contact for good, the same as **Erase for Good** below. The window then names what goes and asks you to type their email first.

You can also filter your contact list by site. **Export CSV** always downloads exactly what the list is showing: the same filters, search, and sort order, and confirms what the file held ("Downloaded contacts.csv: 23 contacts matching your filters"). The file includes each contact's email, name, phone, company, status, tags, sites, and when they were added, in your own timezone (the one on your profile, or your workspace's), which the column heading names, for example **Created (America/New_York)**.

### Merging two records of the same person

Sometimes one person ends up as two contacts, for example after signing up with a second email address.

1. Open the contact you want to keep.
2. At the top, open the three-dot menu and click **Merge with Another Contact**.
3. Search for the other record and pick it. To pick a different one later, click **Change**.
4. A table shows each detail that is different, for example the email or the phone. Choose which one to keep.
5. Click **Merge and Delete Duplicate**.

The kept contact gets the duplicate's tickets, campaign history, automations, notes, tasks, lists, tags, site memberships and form submissions, and then the duplicate is deleted. Custom table entries that name the duplicate in an Owner Contact column move to the kept contact too.

Form entries and those custom table entries move in the background, so they reach the kept contact within a few minutes. If either record unsubscribed from email or from a list, the kept contact stays unsubscribed.

A merge never makes anyone receive email they opted out of. If both records have their own password for the same website, WebNesting asks you to remove one of them from that site first.

When a person can sign in to your website and the merge drops the address they use for that, WebNesting sends that address one email about the change. Links in older emails to the dropped address, such as a password reset or a sign-up link, stop working.

### Downloading a person's data

Open the three-dot menu at the top of the contact and click **Download Their Data**. You get everything the workspace holds about that one person, including their notes, tasks, Helpdesk tickets, course records, store orders, event tickets, form entries, blog comments and the automations they went through, for when they ask for a copy of it.

The file holds only the tasks, Helpdesk tickets, course records, orders, form entries, blog comments and automations you can open. Your role decides if you can open them at all, and team visibility can hide some tasks and tickets. When the file leaves some out, the file and the page say that it is not complete and name what it left out. When this person asks for a copy of their data, ask the workspace owner to download the complete file.

Read the file before you send it. It has your team's notes on their orders. An order or a blog comment that is not linked to the contact is in the file when it has the same email address, and it says `found_by_email_only`. Every form entry says it too, because a form does not check who typed the email address. Two people can share an address, so take out what is not theirs.

The file does not show the IP address, browser, page or visit source of a form entry, because they may belong to another person. You see the IP address, the page and the source when you open the entry in the form's **Submissions** tab.

A file sent with a form is listed by its name only. To send them the file itself, open the entry in the form's **Submissions** tab and download it. The file holds the form entries that are linked to the contact. If the person may have used a form that does not save contacts, look in that form's **Submissions** tab too.

For each automation the person went through, the file gives its name, when they were in it and what they got from it, such as each email. It does not show the steps or how the automation is set up. An automation you deleted is still listed by its name. When an automation ended more than 90 days ago, its start and end dates are gone, but the emails it sent stay in the list. Automations that only send data to another service are not listed.

### Changing several contacts at once

1. On the **Contacts** page, tick the contacts.
2. In the bar at the bottom, click **Edit All Fields**.
3. Change the fields you want. **Mixed** means that the contacts differ. You can also add or remove tags and lists.
4. Click **Save Changes**. Only the fields you changed are saved.

You can't set **Subscribed** for several contacts at once, because each person must agree to marketing email. A contact who left a list can't be put back on it here either.

### Deleting a contact

1. Open the contact.
2. At the top, open the three-dot menu and click **Delete Contact**.
3. Confirm the deletion.

WebNesting moves a deleted contact to the trash. To bring one back, open **Filters** on the Contacts page and set **Show** to **Trash**. The page is now **Contacts in the Trash**, and the **Deleted for Good** column says the day each contact goes. Open the menu on the contact's row and click **Restore**. To restore several at once, select them first. The contact comes back with its details, lists and tags, and nobody is subscribed to email by it. You need permission to delete contacts to see the trash. After 90 days, WebNesting erases the contact for good, the same way as **Erase for Good** (below), and the form entries linked to the contact go too. A contact who comes back no longer has their old website password. They choose a new one with **Forgot password?** on your website, or by signing up there again.

### Erasing a contact for good

Use **Erase for Good** when a person asks you to remove their data. You cannot undo it, and the contact does not go to the trash. You need permission to delete contacts.

1. Open the contact.
2. At the top, open the three-dot menu and click **Erase for Good**.
3. Read the list of what goes. It shows how many form entries the person sent on your sites. If the window says that it could not check everything, click **Try Again**. You can erase only after the check worked.
4. If the person wrote [blog comments](../content-modules/blog-comments.md#when-you-erase-a-contact), choose **Delete their comments** or **Keep them as anonymous** for each website. You can read the comments first.
5. Type the person's email address.
6. Click **Erase for Good**.

WebNesting deletes the person's contact record, website login, lists, tags, marketing history and your team's notes about them at once. Duplicates you merged into the contact go at the same time. Next it deletes the form entries linked to their contact on every site in your workspace, and the files sent with those entries. This usually takes a few minutes, and the **Contacts** page shows a note while it runs.

Some data stays after the erase:

- Helpdesk tickets no longer link to the contact, but their messages still show the person's name, email address and words. To remove them, delete them in the Helpdesk. WebNesting deletes a deleted ticket for good after 30 days. If they must go sooner, email Support and name the tickets.
- A file that another form entry or a ticket reply also uses stays there.
- Form entries sent with the same email address but not linked to the contact stay.
- Blog comments you keep as anonymous stay, without the name and the email address. Comments of other people stay too, and can say the person's name.
- Tasks about the person stay, and their history says **a deleted contact** in place of the name. If another contact has the same name, some lines can keep it. A custom table entry that named them as its Owner Contact shows **Deleted contact**.
- Activity log entries about the person stay, but WebNesting replaces their email address with **[erased]** in them, and the address of each merged duplicate too. If a teammate or another contact uses that address today, entries about them keep it. It also deletes the old and new values that the entries kept.
- Paid orders and paid tickets stay in your books with the person's name and address, because tax law can ask for them. Their email address, their phone number and your notes on the order go. The window says how many orders stay and until when. Send or refund open orders first, and stop monthly payments: after the erase, no email about an order can reach the person. An order that nobody paid keeps no name. This includes orders placed without an account, when they have the same email address and are not linked to another contact. See [How long an order keeps a name](../content-modules/products-and-ecommerce.md#how-long-an-order-keeps-a-name).
- Appointments in Bookings keep only the service, the staff member and the time. The person's name, their notes and the link to them go. If an appointment is still to come, the window says so: cancel it first, or the time stays taken without a name.
- Memberships stay in your members list without a name, and their payments stay in your payment records. If the person still pays every month or year, the window says so. [Stop these payments first](memberships.md#cancel-a-paid-membership): the erase does not stop them, and the person can no longer sign in to cancel.
- On sites with Courses, their certificates and questions are deleted. Finished lessons and quiz results stay without a name, so your student numbers stay right.
- Copies outside WebNesting stay, such as a CSV you exported or data an integration sent to another service.

[If a person asks you to remove them](../account/requesting-your-data.md#if-they-ask-you-to-remove-them) explains each of these and what to do.

If WebNesting cannot reach one of your sites, the note says the erase stopped, and some form entries or files are still there. Click **Try Again** on the note, or wait: WebNesting tries again each night. If it stops again, email Support.

---

## Seeing how your contacts grow

Add the **Contacts Growth** widget to your workspace dashboard with **+ Add Widget**. Click the calendar icon at its top to pick the period (the last 7, 14, 30 or 90 days). Open its settings to pick what it shows:

- **Totals**: all your contacts, how many were added in the period (next to the period before), and how many are inactive.
- **New contacts per day**: a chart of contacts added each day.
- **Where they came from**: new contacts grouped by how they arrived: a form on your site, a CSV import, the Helpdesk, or added by hand.

The widget only appears for people who can view contacts.

---

## Contact lists

Lists help you organize your contacts into groups. You can use lists to keep track of different audiences, target specific people with email campaigns, or simply stay organized.

![The Lists page showing each list with its type and contact count, and the Add List button ringed in orange](../images/dashboard/contacts-management-lists.png)

### Manual lists

Every list you make is a manual list: you add contacts to it and remove them. A contact stays on it until you remove them or they unsubscribe. A contact who unsubscribes (with the unsubscribe link, or by marking one of your emails as spam) still shows the list on their page, marked **Unsubscribed**, and campaigns to that list skip them.

Use manual lists when you want full control over who is in the group. For example:
- "VIP Customers"
- "Event Attendees 2026"
- "Newsletter Subscribers"

### Older lists that fill themselves

You may have an older list with the type **Segment**. It is a list that includes every contact who matches its rules. Nobody adds contacts to it by hand. Each segment on the Lists page shows its rules in words under its name, such as "Everyone with the tag VIP" or "Everyone who matches all of these: status is active; has the tag VIP". If a list has a description, it shows there too.

A segment you have still works, and you can still send a campaign to it. There is no page to make a new one. To write to people by what they have in common, give them a tag and send the campaign to that tag: see [Choosing who gets the email](../content-modules/email-marketing.md#choosing-who-gets-the-email). A segment with no rules shows "No conditions yet, so this segment has no contacts."

### Creating a list

1. Go to **Contacts → Lists**.
2. Click **+ Add List**.
3. Fill in the list details:
   - **Title** (required): A descriptive name for the list, like "Monthly Newsletter" or "Product Launch Invites."
   - **Description**: An internal note to help you remember what this list is for.
4. Click **Create List**.

### Finding, opening and copying a list

Type in **Search lists** to find a list by name. If nothing matches, click **Clear Search** to see all your lists again. Click the number in the **Contacts** column to see exactly those people.

Each list has its own name: WebNesting does not save a second list with a name you already use.

To copy a list, open the menu on its row and click **Duplicate**. The copy has the same people, or the same rules for a segment. Nobody is emailed, no automation starts, and nobody's email status changes.

> **Tip:** A campaign can go to lists or to tags. Use a **list** for people who sign up for something, like "Newsletter Subscribers." Use **tags** for what people have in common, like "VIP" or "Attended Workshop." A contact can be on multiple lists and have multiple tags at the same time.

---

## Tags

Tags are color-coded labels you attach to contacts to categorize them in flexible ways. They describe what people have in common, and an email campaign can go to the people who have them. A contact can have as many tags as you want.

Common tag examples: "VIP," "New Lead," "Attended Workshop," "Purchased," "Follow Up Needed."

![The Tags page showing color-coded tags, where each can be used and what has it](../images/dashboard/contacts-management-tags.png)

### Creating a tag

1. Go to **Settings > Tags** in the menu of your workspace.
2. Click **+ Add Tag**.
3. Fill in the tag details:
   - **Name** (required): A short, descriptive label like "VIP" or "Hot Lead."
   - **Color** (optional): It starts gray. Pick one of the six dots, or the **+** for any other color, to make this tag easy to spot when viewing your contact list.
   - **Where it can be used**: Every product is on. Turn one off to hide the tag from its menus. Anything that already has the tag keeps it.
4. Click **Create Tag**.

Two tags can't have the same name.

### Applying tags to contacts

Tags are applied from the contact's page. Open a contact, click **Add tag...** in the **Tags** section on the right, and pick a tag. It is added at once. If your workspace has no tags yet, the section says so and links to the **Tags** page. To take a tag off, click the **×** on it. The tag stays in your workspace.

The **Lists** section works the same way: pick a list in **Add to a list...** to add the contact, and click the **×** on a list to take them off it. When there is no list left to add, the section says so and links to the **Lists** page. A list the contact unsubscribed from has no **×**. It stays so that campaigns to that list keep skipping them. Each tag shows how many contacts currently have it applied, so you can see at a glance how your audience breaks down.

> **Tip:** Use tag colors strategically. For example, use red for urgent follow-ups, green for completed actions, and blue for informational labels. This makes scanning your contact list much faster.

### Finding a tag

Type in **Search tags** to find a tag by name. The **Used on** column says how many contacts, companies, tickets and tasks have the tag. Click the number of contacts to see them. If your role can't open everything that has the tag, the column says that it is also used in places you can't see. To see only the tags of one product, click **Filters** and pick it under **Product**.

### Merging tags

If you end up with duplicate or overlapping tags (like "VIP" and "Vip"), you can combine them into one:

1. Go to **Settings > Tags** and click **Merge Tags**.
2. Choose the tags you want to combine.
3. Choose which tag to keep.
4. Click **Merge Tags**.

Every contact, company, ticket and task that had one of the merged tags gets the tag you kept, and the other tags are deleted. A form that added a merged tag to its contacts now adds the tag you kept. The forms change in the background, so on a large account this can take a few minutes. A form entry sent in the meantime still gets the tag you kept. This can't be undone, so double-check your choice before merging.

If two of your older tags have the same name, the page says so at the top and offers to merge them. It never merges them by itself.

---

## Companies

Companies let you associate contacts with the organizations they belong to. This is especially useful for B2B businesses where you work with multiple people at the same company.

![The Companies page showing each company with domain, industry and contact count, and the Add Company button ringed in orange](../images/dashboard/contacts-management-companies.png)

### Company information

Each company record can store:

- **Name**: The company name.
- **Mailing address**: The company's physical address.
- **Website**: The company's web address, like example.com or https://example.com.
- **Domain**: The company's website domain (like "example.com").
- **Phone**: A company phone number.
- **Industry**: The industry the company operates in.
- **Size**: The approximate number of employees.
- **Notes**: Anything your team should know.

### Creating a company

1. Go to the **Companies** area within your Contacts section.
2. Click **+ Add Company**.
3. Fill in the company details. Only the name is required.
4. Click **Save Company**.

To change a company later, open it and click **Edit**. To delete it, use the **⋮** menu at the top of its page, or its row in the list.

### Finding a company

Type in **Search companies** above the list. It looks at the name, domain, industry, phone number, mailing address, websites, lists and tags.

### Your own companies

Turn on **This is one of our companies** for a business or brand of your own. You can then use its name and address at the end of your marketing emails.

Your own company can have several **Websites**, and also **Lists** and **Tags**. Pick one of your WebNesting websites or type any other address. Campaigns to its lists, or from its websites, end with its name and address. A website and a list can belong to only one of your companies. See [Email Footer](../content-modules/email-marketing.md#email-footer) for the order.

- In the list, your own companies have an **Ours** label. The filters show only your companies, or the companies with one tag or website.
- The page of a company says where it is used.
- Your default company cannot be deleted. Choose another default in **Marketing > Settings > Email Footer** first.
- To change what your emails show, you also need permission to edit Marketing.

### Linking contacts to companies

When you create or edit a contact, you can select a company from the **Company** field. Multiple contacts can be linked to the same company, which makes it easy to see all the people you work with at a given organization.

> **Tip:** If you work primarily with individual consumers rather than businesses, you may not need to use the Companies feature at all. It is entirely optional.

---

## Custom fields

Every contact has standard fields like name, email, and phone. Custom fields let you track additional information that is specific to your business.

For example, a real estate agent might add a "Property Interest" field. A fitness studio might add a "Membership Level" field. A nonprofit might add a "Donation Tier" field.

### Creating a custom field

1. Go to **Settings → Custom Fields** and click **Contacts**.
2. Click **+ Add Field**.
3. Fill in the field:
   - **Name** (required): What people see on the contact, like "Membership Level" or "Preferred Language."
   - **Type**: The kind of answer this field holds, such as **Text**, **Number**, **Date**, **Checkbox** or **Dropdown**.
   - **Choices** (for **Dropdown** and **Radio Buttons**): The values to pick from. Write one on each line.
   - **Required**: Turn it on when a contact cannot be saved without this field.
4. Click **Create Field**.

To change a field later, click it. To delete it, open the **⋮** menu on its row and choose **Delete Field**.

Companies have custom fields too. Click **Companies** in the same list to add one. See [Custom fields of your workspace](workspace-data-tables.md) for every setting.

### How custom fields work

Once created, custom fields appear whenever you create or edit a contact. The data is stored on each contact record and can be used for filtering and organizing your contact list.

Custom fields also work with form integrations; you can map a form field to a custom field so that the information flows directly into your contact records when visitors submit forms.

---

## How contacts connect to other features

Contacts are not just a standalone address book. They connect to several other features in your workspace, creating a unified view of every person who interacts with your business.

### Forms

A form on your website can add everyone who fills it in to your contacts. You turn this on for each form: on the form's **Automations** tab switch on **Create a Contact**, and set the email field's **Marketing Field** to **Email**. Both are needed. See [Form Integration](../content-modules/email-marketing.md#form-integration) for the steps.

Form fields can be mapped to contact fields so that names, phone numbers, and custom information flow directly into the right places on the contact record. The contact's source shows the form they came from, so you can see exactly how they found you.

### Email Marketing

If you have the Marketing product enabled, your contacts become the audience for email campaigns. You can:

- Send campaigns to everyone, to a list, or to people with the tags you pick.
- Track who opened your emails, clicked links, and engaged with your content.
- Manage subscription preferences: subscribed, unsubscribed, bounced, and pending statuses.
- Set up automated emails triggered by contact actions.

Each person's engagement with your marketing is recorded on the contact record. The timeline lists the campaign emails from the last 13 months. The email totals on the contact page count every email ever sent.

### Helpdesk

If you have the Helpdesk product enabled, contacts are automatically linked to their support tickets. When a customer submits a ticket, you can see their full history: previous tickets, form submissions, and marketing engagement, all in one place.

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

- **Status**: Show only Active or Inactive contacts.
- **List**: Show only contacts on a specific list or segment.
- **Tag**: Show only contacts with a specific tag applied.
- **Company**: Show only contacts associated with a specific company.
- **Date**: Filter by when the contact was created or last updated.
- **Email Marketing** (if you use Marketing): Show only **Subscribed**, **Pending** or **Unsubscribed** contacts.
- **Stage**: show only contacts at one or more stages: Subscriber, Lead, Qualified or Customer.
- **Lead Score**: show only contacts with at least a chosen score.

The list also has **Stage** and **Lead Score** columns. Click a column title to sort by it.

You can combine multiple filters to get exactly the view you need. For example, you might filter for "Active contacts tagged as VIP who are on the Newsletter list."

> **Tip:** Do you use the same filters often? Open **Filters**, set them, then select **Save as View**. The view keeps them for next time.

---

## Lead scores and stages

Every contact has a lead score. The score goes up when the person engages with you, so it shows who is most interested.

Each contact also has a stage: **Subscriber**, **Lead**, **Qualified** or **Customer**. A new contact is a Subscriber. The stage moves forward as the score grows, and it never moves back on its own.

To set the points:

1. Go to **Contacts → Lead Scoring**.
2. Enter the points for **Opens an Email**, **Clicks a Link** and **Fills in a Form**. A rule with 0 points is off.
3. Enter the score at which a Subscriber **Becomes a Lead** and the score at which a Lead **Becomes Qualified**.
4. Choose whether **A Paid Order Makes a Contact a Customer**.
5. Click **Save Scoring Rules**.

New rules apply from the next open, click or form entry. Old scores stay as they are. Each email's first open and first click count once, and each form entry counts once.

A paid store order moves a contact to **Customer** only when that email address is already a contact. An order never adds someone to your contacts.

---

## Tips

- **Keep email addresses clean.** Since the email address is the unique identifier for each contact, make sure email addresses are correct before importing. Typos create duplicate records that are hard to clean up later.

- **Use tags generously.** Tags are lightweight and flexible. Create tags for any characteristic that helps you understand your audience: interests, lead quality, event attendance, purchase history, or anything else relevant to your business.

- **Start with a few manual lists.** Create lists for your most important groups first. Tags let you mark contacts in more flexible ways as you learn more about your audience.

- **Let forms do the work.** Instead of adding contacts manually, set up forms on your website that collect the information you need. Contacts are created automatically from form submissions, saving you time and reducing data entry errors.

- **Review your contacts regularly.** Periodically check for bounced emails, inactive contacts, and outdated information. A clean, up-to-date contact database leads to better email deliverability and more accurate reporting.

- **Use companies for B2B relationships.** If you work with businesses, linking contacts to companies helps you see the full picture: all the people you interact with at each organization.

- **Define custom fields early.** Think about what information is important to your business and set up custom fields before you start collecting contacts. It is easier to collect the right data from the start than to go back and fill in missing information later.

> **Tip:** Quality matters more than quantity. A database of 200 engaged, well-organized contacts is more valuable than 5,000 outdated records with missing information.

---

## Contacts overview

Click **Contacts** in the left bar, then **Overview**. You see your total contacts, how many were added lately next to the period before, a chart of new contacts per day, where they came from, recent contacts (when Marketing is on) and recent workspace activity. You can add, remove and resize widgets, or pick another dashboard with **⋮ → Use as Contacts Overview**. See [Dashboards and Reports](dashboards-and-reports.md).

## Where to go next

- **[Email marketing](../content-modules/email-marketing.md)**: Learn how to send email campaigns to your contacts.
- **[Workspace products](workspace-products.md)**: Learn about enabling the Marketing, Helpdesk, and Tasks products.
- **[Team and permissions](team-and-permissions.md)**: Control who on your team can view and manage contacts.
