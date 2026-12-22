# Custom data tables

**Last verified:** 2026-11-22 9:40pm

Custom data tables let you store and organize any kind of information on your website. Think of them like spreadsheets -- you create a table, set up columns for the information you want to track, and then add rows of data. That data can then be displayed on your website however you like.

This is one of the most flexible features in WebNesting. While modules like Articles and Events give you ready-made tools for specific content types, custom data tables let you create your own content types for anything you can imagine.

---

## What Are Custom Data Tables?

Imagine you need a "Team Members" section on your website. You want to show each person's name, photo, job title, and a short bio. A custom data table lets you create exactly that:

- You create a table called "Team Member."
- You add columns for Name, Photo, Job Title, and Bio.
- You add a row for each person on your team.
- You display the data on your website using the builder.

That is it. No coding, no complicated setup. Just a simple table of information that shows up on your site.

Custom data tables work the same way for any type of structured information -- testimonials, FAQs, portfolio items, partner logos, service descriptions, and more.

---

## When Would You Use a Custom Data Table?

Use a custom data table whenever you have a collection of similar items that you want to display on your website. Here are some common examples:

- **Team members** -- Name, photo, job title, bio
- **Testimonials** -- Customer quote, customer name, star rating
- **Frequently asked questions** -- Question, answer
- **Portfolio items** -- Project image, title, description, link
- **Partner or client logos** -- Logo image, company name, website link
- **Service listings** -- Service name, description, price
- **Locations** -- Location name, address, phone number, hours
- **Awards or certifications** -- Award name, date, description, image

If your content fits a repeating pattern (the same set of details for each item), a custom data table is the right tool.

> **Tip:** Ask yourself: "Do I have a list of things that all share the same type of information?" If yes, that is a great candidate for a custom data table.

---

## Creating a New Data Table

Here is how to set up a custom data table from scratch.

### Step 1 -- Go to the Database Section

1. Log in to your WebNesting dashboard.
2. In the site menu, open **Settings** and click **Database Tables**.
3. You will see a list of all existing data tables.

### Step 2 -- Create a New Table

1. Select **+ Create Table**.
2. Enter a **Display Name**. This is the name that appears in menus and lists. Use a clear, descriptive name like "Team Members," "Testimonials," or "FAQ."
3. Optionally add a **Description**. Leave **Parent table** on **None** unless the table belongs under another one.
4. Select **Advanced** to see the **Internal name**. It comes from the display name and uses letters and numbers only. You cannot change it after you create the table.
5. Select **Create Table**.

![The Create Table form with Display Name, Description, Parent table and the Advanced section](../images/content-modules/custom-table-create.png)

> **Tip:** Use a singular name for your table (like "Team Member" instead of "Team Members"). WebNesting will handle the plural form automatically where needed.

### Step 3 -- Add Columns

Columns define what information each entry in your table will hold. Think of columns as the headers in a spreadsheet -- they describe what goes in each cell.

1. After you select **Create Table**, the table's **Columns** page opens, with the buttons **Options**, **Edit Table** and **+ Add Column**. It says "No custom columns yet."
2. Select **+ Add Column**. The **New Column** form opens.
3. For each column, fill in:
   - **Display Name**: The label for this column. You see it when you add or edit entries. For example, "Full Name" or "Job Title."
   - **Code Name**: The short name that templates, imports and the API use. It comes from the display name. It uses lowercase letters, numbers and underscores (like `full_name` or `address_2`), and never starts with a number.
   - **Type**: What kind of information this column holds (see the section below for details).
   - **Choices**: Shows for the types **Dropdown** and **Radio Buttons**. Write one choice on each line.
   - **Default Value**: A value that fills in for each new entry. Leave it empty if you do not need one.
   - **Tab** and **Group**: Where the field sits in the entry form. Leave both empty to keep the default place.
   - **Description**: Help text that shows under the field when you add or edit an entry.
4. You can also set some optional settings for each column:
   - **Multiple**: Check this if one entry can hold several values in this column.
   - **Required**: Check this if every entry must have a value in this column.
   - **Unique**: Check this if no two entries can have the same value in this column (for example, an email address). WebNesting blocks an entry that repeats a value.
   - **Show in List**: Check this if you want this column in the list view of your entries.
   - A Text, Long Text, Formatted Text or Markdown column can hold text in each of your site's languages. You do not turn this on. With more than one language, pick a language in the **Language** switch to write that language's text for the entry. A visitor reads the text in the language of the page. A language you leave empty shows your main language's text.
5. Select **Create Column**. The column shows in the list.
6. Repeat for each column you need.

![The New Column form with Required and Show in List selected](../images/content-modules/custom-table-new-column.png)

Each column row shows badges for its type and settings, such as **Text**, **Required** and **In List**.

![The Columns page of a Team Member table with four columns](../images/content-modules/custom-table-columns.png)

---

## Column Types Explained

When you add a column to your table, you choose a type that tells WebNesting what kind of information it will hold. Here is what each type means, in plain language:

### Text Types

**Text**
For short pieces of text like a name, title, email address, or phone number. This gives you a single line of text to type in.

*Use it for:* Names, job titles, phone numbers, short labels, URLs.

**Long Text**
For longer text that might be several lines, but does not need fancy formatting. This gives you a bigger text box.

*Use it for:* Short descriptions, notes, addresses.

**Formatted Text**
For rich, formatted text. This gives you a full text editor with formatting tools -- bold, italics, headings, bullet points, links, and more.

*Use it for:* Biographies, detailed descriptions, article content, answers to FAQ questions.

**Markdown**
For text written in Markdown format. This is a lightweight way to format text using simple symbols.

*Use it for:* Technical content, documentation-style entries.

**Email**
For an email address.

*Use it for:* Contact emails for team members or partners.

### Number

**Number**
For any numeric value -- quantities, prices, ratings, years, percentages, or any other number. A number can have up to 4 decimal places, so a price of 14.99 or a rating of 4.5 is kept exactly as you type it. A whole number shows without decimals: 5 shows as 5, not 5.0000.

A Number field holds up to 11 digits before the decimal point (up to 99,999,999,999.9999). If you enter a number with more than 4 decimal places, or a larger number, the record is not saved and the field tells you why. Nothing is rounded without telling you.

*Use it for:* Prices, star ratings, order numbers, quantities, years of experience.

### Date and Time Types

**Date**
For a calendar date (without a specific time).

*Use it for:* Birth dates, anniversary dates, project deadlines.

**Date & Time**
For a date that includes a specific time.

*Use it for:* Event start times, appointment times, publication dates with times.

**Time**
For a time of day without a date.

*Use it for:* Opening hours, class times.

**Timestamp**
For a precise moment in time.

*Use it for:* Recording when something happened.

**Year**
For just a year.

*Use it for:* Founding year, graduation year.

### Choice Types

**Dropdown**
Lets the person pick one value from a dropdown list. You write the choices in the **Choices** box, one on each line.

**Radio Buttons**
Lets the person pick one value from a short list shown all at once. You write the choices in the **Choices** box, one on each line.

An entry keeps the words it was saved with, also when you change or remove that choice later.

**Checkbox**
A yes-or-no box.

*Use them for:* A category, a size, or "Featured" yes or no.

### Image

**Image (Single)**
For one photo or graphic. When you add an entry, you will be able to pick an image from your File Manager.

**Image (Multiple)**
For several pictures in one column, such as a gallery.

*Use them for:* Team member photos, product images, portfolio thumbnails, logos.

### Link to Another Record

**Link to Another Record**
For connecting entries in one table to entries in another table. This is how you link related information together.

For example, if you have a "Team Member" table and a "Department" table, you could add a **Link to Another Record** column to Team Member that points to Department. Then each team member could be assigned to a department.

*Use it for:* Connecting entries across different tables (team members to departments, products to categories, articles to authors).

When you choose this type, you will also select:
- **Links To** -- the table to connect to.
- **Direction** -- which side holds the link:
  - **This links to another record** is set for you, and it is right for most links. For example, each team member links to one department.
  - **Other records link to this one** is the other side. For example, a department shows the team members that link to it.

> **Tip:** You do not need to use relationships right away. Start with simple columns like text, number, and image. You can always add relationship columns later as your content grows more complex.

### Owner Contact

**Owner Contact**
Links each entry to one person from your Contacts, for example the member who owns a listing.

*Use it for:* A member's directory listing, or the client a project is for.

- When you add or edit an entry, type part of a name or email address and pick the person from the list.
- Under the field, **View contact** opens that person's contact page.
- The list of entries shows the person's name in this column.
- To remove the person, clear the field and save the entry.
- An Owner Contact column holds one person, so it has no **Default Value** or **Multiple** setting.
- If you delete the contact, the entry keeps its other details. The field shows "Deleted contact" until you pick someone else.
- If you merge two contacts, the entries move to the contact you keep. The merge window counts them before you confirm.
- Turn on **Unique** to allow one entry per person, for example one member profile each. Entries with no contact are always allowed. If you pick a person who already has an entry, the field says so and WebNesting does not save the entry. When you merge two contacts who each have an entry in a Unique column, the kept contact keeps its own entry. The other entry stays, and its field shows "Deleted contact".
- A team member who cannot see Contacts sees a contact number in place of the name, and cannot change the field.
- To show each signed-in visitor only their own entries on a page, use the data source condition **Belongs to this visitor** on this column. See [Show each visitor only their own entries](../website-builder/synced-sections.md#show-each-visitor-only-their-own-entries).

You can add an Owner Contact column to a site's custom tables. Workspace tables do not have it.

---

## Adding Entries to Your Table

Once your table and columns are set up, you can start adding data. Each entry is like a row in your spreadsheet.

1. In the site menu, select your table. (After you create a table, it appears in the site menu under its plural name, for example **Team Members**.)

![The site menu with the Team Members table](../images/content-modules/custom-table-list.png)

2. Select the **+ New** button with your table's name (for example, **+ New Team Member**).
3. Fill in the fields for each column you set up. For example, if your table has columns for Name, Photo, and Bio, you will see a form with fields for each one.
4. Select **Create**.

![The New Team Member form with the fields from the table's columns](../images/content-modules/custom-table-new-entry.png)

Repeat this for each item you want to add. The entries list shows the columns you marked **Show in List**.

![The Team Member entries list with three entries](../images/content-modules/custom-table-entries.png)

> **Tip:** You do not have to fill in every field right away. Required fields must be completed, but optional fields can be left blank and filled in later.

---

## Editing and Deleting Entries

### Editing an Entry

1. In the site menu, select your table.
2. Find the entry you want to update in the list.
3. Click on it to open the editor.
4. Make your changes.
5. Select **Save**.

### Deleting an Entry

1. In the site menu, select your table.
2. Find the entry you want to remove.
3. Open the ⋮ menu on its row and choose **Delete**.
4. Confirm that you want to delete it.

### Restoring a Deleted Entry

1. In your table's list, select **Filters** and set **Status** to **Trashed**.
2. Find the entry you want to recover.
3. Open the ⋮ menu on its row and choose **Restore**.
4. The entry returns to your list.

> **Tip:** Deleting an entry removes it from your website. If the entry is currently displayed on a page, it will disappear from that page. Double-check before deleting.

---

## Displaying Your Custom Data on Your Site

After you have added entries to your table, you can display them on any page of your website using the Website Builder.

1. Open the page where you want to show your custom data in the **Website Builder**.
2. Add or select the list or group of cards that should show your entries.
3. Select **Data source** in its small toolbar.
4. Under **Where does this content come from?**, choose **Module**, then pick your custom data table under **Module**.
5. Under **How many records?**, choose **First (one record)**, **All (a list)** or **Paginated**, and set **Limit**.
6. Save your page.

The list shows the entries from your table and updates when you add or change entries.

To show the same list on many pages, save it as a synced section with **Keep in sync everywhere**.

> **Tip:** See [Synced sections](../website-builder/synced-sections.md#show-your-own-data) for the full steps.

---

## Tips and Real-World Examples

Here are some practical examples of how to set up common custom data tables. Use these as a starting point and adjust them to fit your needs.

### Team Members Table

Display your team on an "About Us" or "Our Team" page.

**Columns to create:**
- **Name** (Text) -- The person's full name.
- **Photo** (Image (Single)) -- A professional headshot.
- **Job Title** (Text) -- Their role at the company.
- **Bio** (Rich Text (WYSIWYG)) -- A short paragraph about them.

**How to use it:** Add an entry for each team member. Display the table on your "About" page so visitors can see who they will be working with.

---

### Testimonials Table

Show quotes from happy customers to build trust with new visitors.

**Columns to create:**
- **Quote** (Textarea) -- What the customer said.
- **Author** (Text) -- The customer's name.
- **Rating** (Number) -- A star rating from 1 to 5.

**How to use it:** Add an entry for each testimonial you have received. Display them on your homepage, a dedicated "Testimonials" page, or alongside relevant product or service pages.

> **Tip:** Ask your best customers for a testimonial. Most people are happy to give one if you ask -- especially if you have done good work for them.

---

### FAQ Table

Answer common questions so visitors can find answers without contacting you.

**Columns to create:**
- **Question** (Text) -- The question people often ask.
- **Answer** (Rich Text (WYSIWYG)) -- A clear, helpful answer.

**How to use it:** Add your most frequently asked questions as entries. Display them on a "FAQ" page or at the bottom of relevant service pages. This saves you time answering the same questions over and over.

---

### Portfolio Table

Showcase your best work to impress potential clients.

**Columns to create:**
- **Image** (Image (Single)) -- A photo or screenshot of the project.
- **Title** (Text) -- The name of the project.
- **Description** (Rich Text (WYSIWYG)) -- What the project was about and what you did.
- **Link** (Text) -- A web address where people can see the project (optional).

**How to use it:** Add an entry for each project you want to highlight. Display them on a "Portfolio" or "Our Work" page with a grid or card layout.

---

### Services Table

List all the services you offer in one organized place.

**Columns to create:**
- **Service Name** (Text) -- The name of the service.
- **Description** (Rich Text (WYSIWYG)) -- What the service includes.
- **Price** (Number) -- The cost of the service (optional).

**How to use it:** Add an entry for each service. Display them on your "Services" page so visitors can quickly see everything you offer and how much it costs.

---

## Getting the Most Out of Custom Data Tables

Here are a few final tips to help you use custom data tables effectively.

### Start Simple

You do not need to create every column you can think of right away. Start with the essential information and add more columns later if needed.

### Use Clear Names

Give your tables and columns names that make sense to anyone on your team. "Team Member" is better than "TM_Data." "Job Title" is better than "Field_3."

### Keep Data Consistent

When entering data, try to be consistent. If one team member's title is "Marketing Manager" and another's is "marketing manager," they will not group or sort the same way. Pick a format and stick with it.

### Review Before Publishing

After adding entries and placing them on a page, preview the page to make sure everything looks right. Check that images appear correctly, text is not cut off, and the layout looks good on both desktop and mobile.

> **Tip:** Custom data tables are one of the most powerful features in WebNesting. Once you get comfortable with them, you will find they can replace many different tools and plugins. Any time you need a structured collection of information on your site, a custom data table is the answer.
