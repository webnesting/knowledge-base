# Custom fields of a website

**Last verified:** 2026-12-25 4:42am

**Custom Fields** (in your site menu, under **Site Settings**) is where you add your own fields to the records of a website. It is also where you make your own tables. A table is like a spreadsheet: you choose which fields it has, what each field holds, and how tables link to each other.

This is different from the built-in content modules (like Articles or Events) that come ready to use. A table of your own holds a kind of content that no module has.

Your workspace has a **Custom Fields** page too, for contacts, tickets, tasks and more. See [Custom fields of your workspace](workspace-data-tables.md).

---

## When would you use this?

Most of the time, the built-in content modules will cover what you need. But sometimes your site requires a type of content that does not exist yet. Here are a few examples:

- A **team directory** with fields like department, phone number, and bio
- A **portfolio** with project descriptions, categories, and client names
- A **product catalog** with specifications, pricing tiers, and availability
- A **menu** with dishes, prices, and dietary notes
- A **FAQ list** with questions, answers, and categories

If you can imagine it as a spreadsheet with rows and columns, you can build it as a table of your own.

---

## Viewing your tables

1. Open your WebNesting dashboard.
2. In the site menu, open **Site Settings** and click **Custom Fields**.
3. You see the list. It shows the tables you created and the tables that came with your site.

Each row shows the name of the table, a short line about what it holds, and how many fields it has. Click a table, or its **Fields** button, to see its fields. **Filters** narrows the list.

![The Custom Fields page listing the site's tables with their descriptions and field counts, and the New Table button circled in orange](../images/dashboard/database-management-table-list.png)

> **Tip:** If you do not see **Custom Fields** in your menu, you may need to ask your site administrator to grant you permission.

---

## Creating a new table

Enter a name for the table first. Then add the fields that say what each record holds.

### Step 1 -- Name your table

1. Go to **Site Settings → Custom Fields** in your site menu.
2. Click **+ New Table**.
3. Fill in the following:
   - **Name**: what people see in lists and menus. For example, "Team Members" or "Client Projects."
   - **Description**: what you keep in the table. It is optional, and it shows in the list.
   - **Parent table**: use this when records belong under another table, for example "Chapters" under "Books". For most tables, leave it on **No parent table**. If you pick one and change your mind, click the small **x** on the field to clear it.
   - **Advanced → Internal name**: you can leave this alone. It is filled in for you, and the database and the API use it. It can only contain letters and numbers, and it can't be changed after the table is created. Renaming a table changes only its name, so the old internal name stays in use. If a new table would get that same internal name, WebNesting says which table uses it. Pick a different name for the new table.
4. Click **Create Table**.

![The New Table form with the Name field circled in orange, and the Description, Parent table and Advanced options below](../images/dashboard/database-management-create-table.png)

After you create the table, its page opens so that you can add fields.

> **Tip:** Choose a clear name. This name will appear in your dashboard menus, so "Team Members" is much better than "TM Data" or "Table 3."

---

## Adding fields

Fields say what each record of your table holds. For example, a "Team Members" table might have fields for Name, Job Title, Email, Photo, and Bio.

### How to add a field

1. Open your table from the **Custom Fields** list. You see all its fields.
2. Click **+ Add Field**. The **New Field** form opens.
3. Fill in the details of the field (described below).
4. Click **Create Field** when you are done.

![The New Field form with the Name field circled in orange, and the other settings below](../images/dashboard/database-management-new-column.png)

### Field settings

**The field** holds the main settings:

- **Name**: the label people see on the record. For example, "Job Title" or "Phone Number."
- **Type**: the kind of answer this field holds (see "Field types explained" below).
- **Choices**: shows for the types **Dropdown** and **Radio Buttons**. Write one choice on each line. A record keeps the words it was saved with, also when you change or remove that choice later.
- **Help text**: a short line that shows under the field.
- **Starts with**: a value that is filled in already on a new record. Records you already have stay as they are. Leave it empty if you do not need one. The value must fit the field, so a **Number** field takes no words here.

**How it works** holds the switches:

- **Required**: a record cannot be saved without this field. On contacts, tickets, tasks, projects and campaigns that are older than the field, the field stays empty until someone fills it in, and it does not stop you from changing other fields.
- **More than one answer**: a record can hold several values. For example, a **Dropdown** named "Sizes" lets you tick Small and Large. The list shows every answer, and a filter finds each record that has the answer you pick. You can turn it on or off later, and the answers you already have stay. If a record has more than one answer, leave one answer in it before you turn this off.
- **No two the same**: each record needs its own answer. Use it for things like employee IDs. You can turn it on later too. If two records already share a value, deleted records included, you are asked to change them first. A **Dropdown** or **Radio Buttons** field with **More than one answer** on does not have this setting.
- **Show in the record list**: adds the field as a column in the list of records. This switch is there for the fields of a website only.
- **Show as a filter**: shows for fields with something to pick from, such as a dropdown or a date. Turn it off to leave the field out of the **Filters** panel of the list.
- **Show as money**: shows for the type **Number**. The list and the form of a record show the value with its currency sign.

**Where it goes** holds the settings you can leave empty:

- **Tab** and **Group**: where the field stands in the form of a record. Left empty, it stands on the first tab with the other fields.
- **Code name**: the short name that templates, imports and the API use. It is filled in for you, with lowercase letters, numbers and underscores.

A Text, Long Text, Formatted Text or Markdown field can hold text in each of your site's languages. You do not turn this on. Pick a language in the **Language** switch to write that language's text.

### Field types explained

When you add a field, you choose the kind of answer it holds. Here is what each type means in plain terms:

**Text types:**

- **Text** -- A single line of text. Good for names, titles, short labels, and any brief piece of information.
- **Long Text** -- A larger text area for longer content. Good for descriptions, notes, or summaries.
- **Formatted Text** -- A rich text field with formatting options like bold, italic, links, and lists. Best for content that needs formatting, like bios or detailed descriptions.
- **Markdown** -- A text field that uses Markdown formatting. Similar to rich text, but uses a different writing style.
- **Email** -- An email address.

**Image:**

- **Image (Single)** -- Lets you attach one picture from your files. Perfect for profile photos, product images, or logos.
- **Image (Multiple)** -- Lets you attach several pictures, such as a gallery.

**Choice:**

- **Dropdown** -- Pick one value from a dropdown list. Turn on **More than one answer** to pick several.
- **Radio Buttons** -- Pick one value from a short list shown all at once. With **More than one answer** on, it shows as a dropdown list where you pick several.
- **Checkbox** -- A yes-or-no box.

**Date and time types:**

- **Date** -- A calendar date, like a birthday or event date.
- **Date & Time** -- A date and time together, like a meeting scheduled for a specific hour.
- **Timestamp** -- A precise moment in time. Useful for tracking when something happened.
- **Time** -- Just a time of day, without a date.
- **Year** -- Just a year, like 2025.

**Number:**

- **Number** -- A numeric value. Good for quantities, prices, ratings, or any countable item.

**Link:**

- **Link to Another Record** -- Links this field to another table. See "Linking tables" below for details.

> **Tip:** If you are unsure which type to choose, "Text" works for most simple fields. You can always adjust your table structure later.

---

## Changing the order of fields

Fields show in the order you add them. To change the order:

- **With the mouse:** drag a field by the grip on its left (the six dots) and drop it on another field.
- **With the keyboard:** press Tab until the grip of the field is selected, then press the up or down arrow. Each press moves the field one place.

The new order is saved at once.

---

## Changing a table and its fields

You can change your table's settings and its fields at any time.

### Changing the table's settings

1. Go to **Site Settings → Custom Fields** in your site menu.
2. Click the table you want to change. Its fields show.
3. Click **Edit Table**. (You can also open the **⋮** menu on the table's row and choose **Table Settings**.)
4. Change the name or the description.
5. Click **Save Table**.

The parent table is chosen when you create a table and cannot be changed afterwards -- entries already filed under it would be left without a home. If you need a different arrangement, create the table again with the parent you want.

### Changing a field

1. Go to **Site Settings → Custom Fields** in your site menu.
2. Click the table, then click the field you want to change. Its settings open.
3. Change what you need.
4. Click **Save Changes**.

If you change a field's code name, the values already saved move to the new name.

### Deleting a field

1. Open your table from the **Custom Fields** list.
2. Open the **⋮** menu on the field's row and choose **Delete Field**.
3. Click **Delete** to confirm.
4. The field and the values saved in it no longer show on your records. You cannot bring a deleted field back from this page.

If you later add a field with the same name, it starts empty: the deleted field's values do not come back. If you need them back, contact support.

---

## Table options

Each table has additional options that control how its entries are displayed and organized. To access these options:

1. Open your table from the **Custom Fields** list.
2. Click **Options** at the top of the page. A window titled with your table's name and "Options" opens.

You can set the following:

- **Name of a Record**: which field's value is the main label for entries in lists and dropdowns.
- **Search Field**: which field searches and filters use by default.
- **Records on One Page**: how many entries to show per page when browsing. Enter 0 to show all entries at once.
- **Group By**: puts entries into groups by a field's value. It can also group by a field of a linked entry. **Group → Name** puts each FAQ under its group's name.
- **Group Direction**: whether groups run ascending (A to Z) or descending (Z to A).
- **Sort By**: which field sorts the entries within each group.
- **Sort Direction**: whether entries sort ascending or descending.
- **Levels Below a Record**: if your table supports nested entries (parent and child), how many levels deep the nesting goes.

Each list offers the table's built-in fields, the fields you added, and the dates each entry was created and updated. **Manual order** sorts by the order you drag entries into.

Click **Save Options** to apply your changes.

> **Tip:** Setting a good **Name of a Record** is important. This is the value that shows up in dropdowns and lists throughout your site. For a "Team Members" table, you would want to set this to the "Name" field.

---

## Linking tables

A link connects one table to another. For example, you might want each blog article to be connected to an author from your "Team Members" table, or each product to belong to a category.

### How links work

A field with the type **Link to Another Record** links two tables. There are two directions a link can go:

- **Other records link to this one** -- This table contains items that belong to the related table. Think of it as "this table owns entries in the other table." For example, a "Category" table might "have" many products.
- **This links to another record** -- This table's entries are owned by entries in the related table. For example, a "Product" might "belong to" a category.

**More than one answer** decides whether a record links to one record or to several:

- **Other records link to this one** + **Single** -- This table has one related entry (for example, a page has one author).
- **Other records link to this one** + **Multiple** -- This table has many related entries (for example, a category has many products).
- **This links to another record** + **Single** -- This entry belongs to one item in the other table.
- **This links to another record** + **Multiple** -- This entry can belong to many items in the other table.

### Adding a link

1. Open your table from the **Custom Fields** list.
2. Add a new field or open an existing one.
3. Set the **Type** to **Link to Another Record**.
4. Choose **This links to another record** or **Other records link to this one** in **Direction**. The first one is set for you, and it is right for most links.
5. Choose the table you want to link to in **Links To**.
6. Turn on **More than one answer** if a record can link to several.
7. With **Other records link to this one** and **More than one answer** both on, turn on **Allow selecting existing records** if a form should offer an entry that already exists, as well as a new one.
8. Click **Create Field** (or **Save Changes** on an existing field).

A field with **Other records link to this one** shows an inline form when editing entries, letting you add related items directly. With **Allow selecting existing records** on, the form also has a search box beside **+ New**, so you can pick an entry that exists instead of making a new one.

A picked entry is one record used in several forms: a change to it shows in every form that uses it, and removing it from one form only unlinks it. The search box lists published entries only, and a line under it says so.

A field with **This links to another record** shows a dropdown selector where you pick from existing entries in the related table.

---

## Deleting a table

1. Go to **Site Settings → Custom Fields** in your site menu.
2. Find the table you want to delete.
3. Open the **⋮** menu on the table's row, choose **Delete**, then click **Delete** to confirm.
4. The table, its fields and its entries no longer show anywhere on your site or dashboard. The table moves to the trash.

Tables that are part of built-in modules cannot be deleted.

### Bringing a deleted table back

1. Go to **Site Settings → Custom Fields** in your site menu.
2. Open **Filters**. Under **Show**, choose **Trash**. The page title changes to **Custom Fields · Trash**, and the **+ New Table** button does not show there. <!-- qc-ignore: seeded-copy-tells until 2027-06-30 owner marketing — "Custom Fields · Trash" is the page title exactly as the app shows it -->
3. Find the table, open its **⋮** menu, and choose **Restore**.
4. The table returns with the fields that were deleted with it. Each role and member gets back the access they had. A message says "Table restored".

A field you deleted on its own, before you deleted the table, stays deleted.

To remove a table for good, open its **⋮** menu in the trash and choose **Permanently Delete**. You confirm with **Permanently Delete**. The table, its fields and every record in it are gone, and you cannot undo it. If the table has sub-tables, delete those first.

A table stays in the trash for 30 days. After that, WebNesting deletes it for good, with its fields and records. Each table in the trash shows the date, for example "Permanently deleted on 18 Jan 2027". Restore the table before that date to keep it.

A table in the trash keeps its name. To use the name again, restore the table or delete it permanently.

The trash lists only tables you may delete, so built-in tables never show there. If you cannot delete tables, you see no **Trash** and no delete action. If a micro site now uses the table's address, or a module now uses its name, **Restore** tells you and the table stays in the trash. Change the micro site, then restore the table.

---

## How your tables connect to content modules

Your tables and the content modules work together. A new table becomes a kind of content you can use on your whole site. Here is what that means:

- **Your table appears in the dashboard menu** -- Once created, you can manage entries for your table just like you manage pages, articles, or any other content.
- **You can display table data on your pages** -- Use the builder to add components that pull in and display data from your custom tables.
- **Links bring everything together** -- By connecting tables to each other (and to built-in modules), you create a web of related content that keeps your site organized and flexible.

An AI tool you connect to WebNesting can also create tables, add and change fields, and add entries for you. See [Connecting an AI tool](connecting-ai-tools.md).

In other words, **Custom Fields** is where you design the structure. The content modules are where you fill in the actual content. And the builder is where you display that content to your visitors.
