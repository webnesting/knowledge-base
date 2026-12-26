# Custom fields of your workspace

**Last verified:** 2026-12-25 4:42am

**Settings → Custom Fields** is one place for the extra details you keep on your contacts, companies, tickets, internal docs, projects and tasks. In earlier versions this page was called **Database**. Old links and bookmarks still open the right page.

Two things happen on this page:

- **Add your own fields** to the records that came with your workspace, so they hold the information *your* business needs.
- **Create your own tables**, for information that does not fit anywhere else, and put related ones into groups.

This is different from the [Custom Fields](database-management.md) page inside a website. That one belongs to a single site and holds that site's content. This one belongs to your whole workspace and is shared by Marketing, Helpdesk and Tasks.

---

## What you will see

The list has one row for each kind of record in your workspace:

| Column | What it means |
|--------|---------------|
| **Used for** | The name, such as Contacts or Tasks, with a short line about what it holds |
| **Product** | Which product or group it belongs to, or a dash if it is not in one |
| **Fields** | How many of your own fields you have added |

![The workspace Custom Fields page listing Contacts, Helpdesk Tickets, Internal Docs, Projects and Tasks, with the New Table button circled in orange](../images/dashboard/workspace-data-tables-table-list.png)

Use **Filters** to narrow the list. **Product** comes first and offers only the products you have on. The others are **Has fields**, **Kind** (all tables, in a group, or not in a group) and **Group**.

**Contacts** and **Companies**, and the tables of each product you have on, such as **Helpdesk Tickets** and **Tasks**, came with your workspace. You can add your own fields to them, but you cannot rename or delete them; other parts of the product depend on them existing.

---

## Adding your own fields

Say you want to record which trade show a contact came from, or how urgent a ticket is on your own scale. You do that by adding a field.

1. Go to **Settings → Custom Fields**.
2. Click the kind of record you want to add to, for example **Contacts**. Its fields show.
3. Click **+ Add Field**. The **New Field** form opens.
4. Give it a **Name**, what you and your team will see on screen, like "Trade show".
5. Choose the **Type**: Text, Number, Date, Dropdown, Checkbox, and so on. For **Dropdown** and **Radio Buttons**, write your choices in the **Choices** box, one on each line.
6. Turn on what you need under **How it works**, for example **Required**.
7. Click **Create Field**.

You can leave **Where it goes** empty. **Tab** and **Group** decide where the field stands in the form, and the **Code name** is filled in for you. The [website page](database-management.md#field-settings) explains each setting.

![The New Field form for Contacts with the Name field circled in orange](../images/dashboard/workspace-data-tables-new-column.png)

The new field appears wherever that record is edited. A field added to Contacts shows up on every contact, one added to Companies on every company, and one added to Helpdesk Tickets on every ticket.

A field for just one project is not on this page. Open the project, click the **gear icon**, and choose the **Custom Fields** tab. See [Tasks and projects](tasks-and-projects.md#custom-fields).

To rename a field, click it in the same list, change its **Name** and click **Save Changes**. What is already saved in it stays with it.

To change the order of your fields, drag a field by the grip on its left and drop it on another field. With the keyboard, press Tab until the grip is selected, then press the up or down arrow.

To remove a field, open the **⋮** menu on its row and choose **Delete Field**. Deleting a field removes it and the information stored in it from every record, so check first that nobody is relying on it. A new field with the same name starts empty.

---

## Creating your own table

When the information you want to keep does not belong on a contact, a ticket or a task, make a table for it: a supplier list, a stock list, a register of equipment.

1. Go to **Settings → Custom Fields**.
2. Click **+ New Table**.
3. Enter a **Name**: what you will see in menus and lists, like "Suppliers".
4. Add a **Description** if it helps your team know what belongs in it.
5. Optionally pick a **Group** to keep it with related tables (see below).
6. Click **Create Table**.

Its page opens so that you can add fields.

To change a table's name, description or group later, open the table and click **Edit Table**, change what you need and click **Save Table**. You can also open the **⋮** menu on its row and choose **Table Settings**. To remove it, open the **⋮** menu on its row and choose **Delete**. Tables that came with your workspace offer neither; only the ones you created.

---

## Table groups

Once you have a few tables of your own, groups keep the related ones together. A group is just a label; it does not change what a table holds or who can see it.

**To make a group:**

1. Go to **Settings → Custom Fields** and scroll to **Table groups**.
2. Click **+ New Group**, beside the **Table groups** heading.
3. Give it a **Name**, and a **Description** if you want one.
4. Click **Create Group**.

![The Table groups section below the table list, with the New Group button circled in orange](../images/dashboard/workspace-data-tables-table-groups.png)

**To put a table in a group**, open the table's settings and choose the group from the **Group** list. To take it out again, click the small **x** on that field and save. To see just one group's tables, use **Filters** and pick the group under **Group**.

**To delete a group**, open the **⋮** menu on its row and choose **Delete**. **Delete** is off while the group has tables in it, so move or delete them first. Deleting a group never deletes the tables in it.

---

## Where products fit in

Marketing, Helpdesk, Tasks and Internal Docs are **products**, not groups. They are switched on and off under **Settings → Products**, and each brings its own tables with it. While a product is on, you will see its tables in the list here, with its name in the **Product** column. When a product is off, its tables are not shown. You manage the products themselves on the Products page.

---

## Common questions

**Will adding a field slow anything down?**
No. Fields you add are stored alongside the information already there.

**Can I add a field to only some contacts?**
A field belongs to the whole table, so it appears on every record in it. Leave it blank where it does not apply.

**What does "Starts with" do to the records I already have?**
Nothing. The value is filled in when someone makes a new record. An older record stays empty until someone fills in the field.

**Can a field hold more than one answer?**
Yes. Turn on **More than one answer** for a **Dropdown** or **Radio Buttons** field, and people can pick several choices. The answers you already have stay. To turn it off again, first leave one answer in each record. With several answers, **No two the same** is off.

**How do I find a record in a long list?**
A field that links to another record shows the first 100 by name. Start typing in the search box of the list, and WebNesting searches all of them. You can find a contact by name or by email.

**Why does a field say "This field links to a record that you don't have access to"?**
The field links to a kind of record that your role may not open, for example a project. The link stays as it is when you save. Ask an admin of your workspace if you need to see it.

**I deleted a group by mistake. Can I get it back?**
Make a new group with the same name and the old group comes back, with the name and description you type now.

**Who can change the fields?**
Everyone who can open workspace settings sees the list. To add, change or delete a field, your role needs the right to change workspace settings.

**Why can I not delete Contacts or Tickets?**
Those tables came with your workspace and other parts of the product read from them. You can add your own fields to them, but not remove the tables themselves.

**Is this the same as Custom Fields inside my website?**
No. Those belong to one website and hold that site's content, see [Custom fields of a website](database-management.md). The ones here belong to your workspace and are shared across your products.
