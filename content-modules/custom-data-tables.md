# Custom data tables

**Last verified:** 2026-12-25 4:42am

Custom data tables let you store and organize any kind of information on your website. Think of them like spreadsheets -- you create a table, set up fields for the information you want to track, and then add rows of data. That data can then be displayed on your website however you like.

This is one of the most flexible features in WebNesting. While modules like Articles and Events give you ready-made tools for specific content types, custom data tables let you create your own content types for anything you can imagine.

---

## What are custom data tables?

Imagine you need a "Team Members" section on your website. You want to show each person's name, photo, job title, and a short bio. A custom data table lets you create exactly that:

- You create a table called "Team Member."
- You add fields for Name, Photo, Job Title, and Bio.
- You add a row for each person on your team.
- You display the data on your website using the builder.

That is it. No coding, no complicated setup. Just a simple table of information that shows up on your site.

Custom data tables work the same way for any type of structured information -- testimonials, FAQs, portfolio items, partner logos, service descriptions, and more.

---

## When would you use a custom data table?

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

## Creating a new data table

Here is how to set up a custom data table from scratch.

### Step 1 -- Go to Custom Fields

1. Log in to your WebNesting dashboard.
2. In the site menu, open **Site Settings** and click **Custom Fields**.
3. You will see a list of all existing data tables.

### Step 2 -- Create a new table

1. Select **+ New Table**.
2. Enter a **Name**. This is what people see in lists and menus. Use a clear, descriptive name like "Team Members," "Testimonials," or "FAQ."
3. Optionally add a **Description**. Leave **Parent table** on **No parent table** unless the table belongs under another one.
4. Select **Advanced** to see the **Internal name**. It is filled in for you and uses letters and numbers only. You cannot change it after you create the table.
5. Select **Create Table**.

![The New Table form with Name, Description, Parent table and the Advanced section](../images/content-modules/custom-table-create.png)

> **Tip:** Use a singular name for your table (like "Team Member" instead of "Team Members"). WebNesting will handle the plural form automatically where needed.

### Step 3 -- Add fields

Fields say what each entry in your table holds. Think of fields as the headers in a spreadsheet: they describe what goes in each cell.

1. After you select **Create Table**, the page of the table opens, with the buttons **Options**, **Edit Table** and **+ Add Field**.
2. Select **+ Add Field**. The **New Field** form opens.
3. For each field, fill in:
   - **Name**: The label you see when you add or edit entries. For example, "Full Name" or "Job Title."
   - **Type**: What kind of answer this field holds (see the section below for details).
   - **Choices**: Shows for the types **Dropdown** and **Radio Buttons**. Write one choice on each line.
   - **Help text**: A short line that shows under the field.
   - **Starts with**: A value that is filled in already on a new entry. Entries you already have stay as they are. Leave it empty if you do not need one. The value must fit the field, so a **Number** field takes no words here.
4. Under **How it works**, turn on what you need:
   - **Required**: An entry cannot be saved without this field.
   - **More than one answer**: One entry can hold several values in this field. In a **Dropdown** or **Radio Buttons** field you then pick several choices, and your website shows them with commas between, such as "Small, Large". You can turn it on or off later, and the answers you already have stay. If an entry has more than one answer, leave one answer in it before you turn this off.
   - **No two the same**: Each entry needs its own answer (for example, an email address). WebNesting blocks an entry that repeats a value. A **Dropdown** or **Radio Buttons** field with **More than one answer** on does not have this setting.
   - **Show in the record list**: This field is a column in the list of your entries from the start. You can add any other column with the gear of the list.
   - **Show as a filter**: Shows for fields with something to pick from, such as a dropdown, a date or a yes or no. It is on for a new field. Turn it off to leave the field out of the **Filters** panel of the list.
5. Leave **Where it goes** empty if you are not sure:
   - **Tab** and **Group**: Where the field stands in the entry form.
   - **Code name**: The short name that templates, imports and the API use. It is filled in for you. It uses lowercase letters, numbers and underscores (like `full_name` or `address_2`), and never starts with a number.
6. Select **Create Field**. The field shows in the list.
7. Repeat for each field you need.

A Text, Long Text, Formatted Text or Markdown field can hold text in each of your site's languages. You do not turn this on. With more than one language, pick a language in the **Language** switch to write that language's text for the entry. A visitor reads the text in the language of the page. A language you leave empty shows your main language's text.

![The New Field form with two switches on](../images/content-modules/custom-table-new-column.png)

A line under the name of each field says its type and settings, such as **Text** and **Required**.

![The page of a Team Member table with four fields](../images/content-modules/custom-table-columns.png)

---

## Field types explained

When you add a field to your table, you choose a type that tells WebNesting what kind of information it will hold. Here is what each type means, in plain language:

### Text types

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

### Date and time types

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

### Choice types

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
For one photo or graphic. When you add an entry, you will be able to pick an image from **Files**.

**Image (Multiple)**
For several pictures in one field, such as a gallery.

*Use them for:* Team member photos, product images, portfolio thumbnails, logos.

### Link to another record

**Link to Another Record**
For connecting entries in one table to entries in another table. This is how you link related information together.

For example, if you have a "Team Member" table and a "Department" table, you could add a **Link to Another Record** field to Team Member that points to Department. Then each team member could be assigned to a department.

*Use it for:* Connecting entries across different tables (team members to departments, products to categories, articles to authors).

When you choose this type, you will also select:
- **Links To** -- the table to connect to.
- **Direction** -- which side holds the link:
  - **This links to another record** is set for you, and it is right for most links. For example, each team member links to one department.
  - **Other records link to this one** is the other side. For example, a department shows the team members that link to it.

> **Tip:** You do not need to use relationships right away. Start with simple fields like text, number, and image. You can always add relationship fields later as your content grows more complex.

### Owner contact

**Owner Contact**
Links each entry to one person from your Contacts, for example the member who owns a listing.

*Use it for:* A member's directory listing, or the client a project is for.

- When you add or edit an entry, type part of a name or email address and pick the person from the list.
- Under the field, **View contact** opens that person's contact page.
- The list of entries shows the person's name in this field.
- To remove the person, clear the field and save the entry.
- An Owner Contact field holds one person, so it has no **Starts with** or **More than one answer** setting.
- If you delete the contact, the entry keeps its other details. The field shows "Deleted contact" until you pick someone else.
- If you merge two contacts, the entries move to the contact you keep. The merge window counts them before you confirm.
- Turn on **No two the same** to allow one entry per person, for example one member profile each. Entries with no contact are always allowed. If you pick a person who already has an entry, the field says so and WebNesting does not save the entry. When you merge two contacts who each have an entry in a **No two the same** field, the kept contact keeps its own entry. The other entry stays, and its field shows "Deleted contact".
- A team member who cannot see Contacts sees a contact number in place of the name, and cannot change the field.
- To show each signed-in visitor only their own entries on a page, use the data source condition **Belongs to this visitor** on this field. See [Show each visitor only their own entries](../website-builder/synced-sections.md#show-each-visitor-only-their-own-entries).

You can add an Owner Contact field to a site's custom tables. Workspace tables do not have it.

---

## Adding entries to your table

Once your table and fields are set up, you can start adding data. Each entry is like a row in your spreadsheet.

1. In the site menu, select your table. (After you create a table, it appears in the site menu under its plural name, for example **Team Members**.)

![The site menu with the Team Members table](../images/content-modules/custom-table-list.png)

2. Select the **+ New** button with your table's name (for example, **+ New Team Member**).
3. Fill in the fields you set up. For example, if your table has fields for Name, Photo, and Bio, you will see a form with fields for each one.
4. Select **Create**.

![The New Team Member form with the fields of the table](../images/content-modules/custom-table-new-entry.png)

Repeat this for each item you want to add. The entries list shows the fields with **Show in the record list** turned on.

![The Team Member entries list with three entries](../images/content-modules/custom-table-entries.png)

> **Tip:** You do not have to fill in every field right away. Required fields must be completed, but optional fields can be left blank and filled in later.

---

## Editing and deleting entries

### Editing an entry

1. In the site menu, select your table.
2. Find the entry you want to update in the list.
3. Click on it to open the editor.
4. Make your changes.
5. Select **Save**.

### Deleting an entry

1. In the site menu, select your table.
2. Find the entry you want to remove.
3. Open the ⋮ menu on its row and choose **Delete**.
4. Confirm that you want to delete it.

### Restoring a deleted entry

1. In your table's list, select **Filters** and set **Status** to **Trash**.
2. Find the entry you want to recover.
3. Open the ⋮ menu on its row and choose **Restore**.
4. The entry returns to your list.

> **Tip:** Deleting an entry removes it from your website. If the entry is currently displayed on a page, it will disappear from that page. Double-check before deleting.

---

## Displaying your custom data on your site

After you have added entries to your table, you can display them on any page of your website using the builder.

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

## Tips and real-world examples

Here are some practical examples of how to set up common custom data tables. Use these as a starting point and adjust them to fit your needs.

### Team members table

Display your team on an "About Us" or "Our Team" page.

**Fields to create:**
- **Name** (Text) -- The person's full name.
- **Photo** (Image (Single)) -- A professional headshot.
- **Job Title** (Text) -- Their role at the company.
- **Bio** (Rich Text (WYSIWYG)) -- A short paragraph about them.

**How to use it:** Add an entry for each team member. Display the table on your "About" page so visitors can see who they will be working with.

---

### Testimonials table

Show quotes from happy customers to build trust with new visitors.

**Fields to create:**
- **Quote** (Textarea) -- What the customer said.
- **Author** (Text) -- The customer's name.
- **Rating** (Number) -- A star rating from 1 to 5.

**How to use it:** Add an entry for each testimonial you have received. Display them on your homepage, a dedicated "Testimonials" page, or alongside relevant product or service pages.

> **Tip:** Ask your best customers for a testimonial. Most people are happy to give one if you ask -- especially if you have done good work for them.

---

### FAQ table

Answer common questions so visitors can find answers without contacting you.

**Fields to create:**
- **Question** (Text) -- The question people often ask.
- **Answer** (Rich Text (WYSIWYG)) -- A clear, helpful answer.

**How to use it:** Add your most frequently asked questions as entries. Display them on a "FAQ" page or at the bottom of relevant service pages. This saves you time answering the same questions over and over.

---

### Portfolio table

Showcase your best work to impress potential clients.

**Fields to create:**
- **Image** (Image (Single)) -- A photo or screenshot of the project.
- **Title** (Text) -- The name of the project.
- **Description** (Rich Text (WYSIWYG)) -- What the project was about and what you did.
- **Link** (Text) -- A web address where people can see the project (optional).

**How to use it:** Add an entry for each project you want to highlight. Display them on a "Portfolio" or "Our Work" page with a grid or card layout.

---

### Services table

List all the services you offer in one organized place.

**Fields to create:**
- **Service Name** (Text) -- The name of the service.
- **Description** (Rich Text (WYSIWYG)) -- What the service includes.
- **Price** (Number) -- The cost of the service (optional).

**How to use it:** Add an entry for each service. Display them on your "Services" page so visitors can quickly see everything you offer and how much it costs.

---

## Getting the most out of custom data tables

Here are a few final tips to help you use custom data tables effectively.

### Start simple

You do not need to create every field you can think of right away. Start with the essential information and add more fields later if needed.

### Use clear names

Give your tables and fields names that make sense to anyone on your team. "Team Member" is better than "TM_Data." "Job Title" is better than "Field_3."

### Keep data consistent

When entering data, try to be consistent. If one team member's title is "Marketing Manager" and another's is "marketing manager," they will not group or sort the same way. Pick a format and stick with it.

### Review before publishing

After adding entries and placing them on a page, preview the page to make sure everything looks right. Check that images appear correctly, text is not cut off, and the layout looks good on both desktop and mobile.

> **Tip:** Custom data tables are one of the most powerful features in WebNesting. Once you get comfortable with them, you will find they can replace many different tools and plugins. Any time you need a structured collection of information on your site, a custom data table is the answer.
