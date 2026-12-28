# Team and permissions

**Last verified:** 2026-12-27 10:34am

WebNesting lets you invite other people to help manage your website. You control exactly what each person can see and do by assigning them roles with specific permissions.

![The Roles section of the Permissions page with the three built-in roles and a Create Role button](../images/dashboard/team-and-permissions-roles.png)

---

## Where team management lives

Team members, roles, and permissions are all managed **at the workspace level**, in one place, and apply across every site in that workspace.

To get there: open your workspace, point at **Settings** at the bottom of the icon rail, then select **Members & Permissions**. It has two tabs: **Members** and **Roles**.

![The Settings menu with Members & Permissions ringed](../images/dashboard/team-and-permissions-settings-menu.png)

---

## Inviting team members

1. Go to **Settings → Members & Permissions**.
2. Click **+ Invite Member**.
3. Enter the person's email address. If you leave the box with a typo, such as a missing @, a note appears under it and goes away once the address is right.
4. Optionally, pick one or more roles. Each role card explains what it lets the person do, and you can change roles later from their member page.
5. Optionally, add a personal message: it goes out in the invitation email, in your words.
6. Click **Send Invitation**.

![The Invite Member window with an example email address and the Viewer role ticked](../images/dashboard/team-and-permissions-invite.png)

The person receives an email that names your workspace and you. If your account has no name yet, it names only the workspace and does not show your email address. The invite link in it is valid for 7 days. After that the person can no longer join with it. To send the email again, open the ⋮ menu of the invitation and choose **Send Invitation Again**. The same link then works for 7 more days. You can send one invitation 3 times an hour. In one day you can send 25 invitations, from all your workspaces together. From a workspace with a saved payment method, a contract or a complimentary plan, you can send up to 250.

> **Tip:** The person you invite will need a WebNesting account. If they do not have one yet, they can create one when they accept your invitation.

---

## Viewing your current team members

1. Go to **Settings → Members & Permissions**.
2. The **Members** tab opens. **People in this workspace** shows everyone who has access, with their roles.
3. **Invited** shows the people who did not join yet. Point at the **Invited** label, or tap it, to see until when the invitation is valid. An invitation that ran out says so. Open the ⋮ menu of an invitation to send it again (**Send Invitation Again**) or to cancel it (**Cancel Invitation**).

---

## Removing team members

1. Go to **Settings → Members & Permissions**.
2. Find the person you want to remove.
3. Open the ⋮ menu at the end of their row and choose **Remove**.
4. If they still have open work, the window asks **Who takes over their work?** It shows each kind of work with its count, such as open tickets and open tasks. Pick a person for each, or keep **Leave unassigned**. The list holds only people who may open that work.
5. Click **Remove**.

Their access is removed immediately, on every site in the workspace. Their roles and any member-specific permissions are removed too. Closed tickets, finished tasks and comments keep their name.

If you invite the same person again later, they get only the roles in the new invitation, after they accept it.

To cancel a pending invitation that has not been accepted yet, find it under **Invited**, open its ⋮ menu and choose **Cancel Invitation**. The link in the email stops working, and the person cannot join unless you invite them again.

> **Tip:** Removing someone's access does not delete any content they created. All pages, articles, and other content remain on your site.

---

## Understanding roles

Roles determine what a team member can do on your site. Each role comes with a set of permissions that control access to different areas.

### Workspace owner

The workspace owner has full, unrestricted access to everything. This is the person who created the workspace. Owner access cannot be limited or revoked, and the owner does not need a role assigned; full access is always granted automatically.

What the owner can do:
- Access all content, settings, and features
- Manage team members and permissions
- View billing information
- Enable and disable modules
- Everything else on the site

### Built-in roles

Every workspace starts with three built-in roles. They are in the **Built-in roles** box on the **Roles** tab of the **Members & Permissions** page.

- **Admin**: Full access to the workspace and every site within it.
- **Member**: Full access to workspace content, but it cannot manage members, roles, settings, or billing. This is the role a person gets when you invite them without picking one.
- **Viewer**: Can look at all content, but change nothing.

Everyone in the workspace sees the names, photos and email addresses of the others. You can hide the addresses: see [Names and email addresses](#names-and-email-addresses).

### Executives

An executive is an admin who sees every team and the hours of everyone, and chooses the heads of every team, like the workspace owner. An executive does not have to head a team or be in one. An admin who is not an executive sees only their own hours, and those of the teams they lead.

To make somebody an executive:

1. Give the person the **Admin** role.
2. Go to **Settings → Members & Permissions**, open the **Members** tab and click their name.
3. Turn on **This person is an executive**.

Only the workspace owner or another executive can turn this on or off. If the switch is off and cannot be used, the line under it says what is missing. When the person loses the Admin role, they are no longer an executive. If you give the role back later, turn the switch on again.

### Custom roles

You can create your own roles with exactly the permissions you need. This is helpful when you want to give different team members different levels of access.

For example, you might create:
- An "Editor" role that can only add and edit content
- A "Content Manager" role that can manage articles but not site settings

---

## Creating custom roles

To create a new role:

1. Go to **Settings → Members & Permissions**.
2. Open the **Roles** tab and click **+ Create Role**.
3. Give your role a **Title** (for example, "Editor" or "Content Reviewer").
4. Add a **Description** so you remember what this role is for.
5. Click **Create Role**.

![The Create Role form with a title and a description filled in](../images/dashboard/team-and-permissions-create-role.png)

After creating the role, its page opens, where you set exactly what this role is allowed to do.

### Deleting a role

1. On the **Roles** tab, open the ⋮ menu of the role and choose **Delete**. A built-in role cannot be deleted.
2. The window names the people who have the role, the invited people included. Under **Which role do they get instead?**, pick another role, or keep **No role**.
3. Click **Delete**.

---

## Setting permissions for a role

Each row on a role's page is one area, such as Pages, Articles or Files. Each row has one switch with four choices:

| Choice | What the person can do |
|--------|------------------------|
| **None** | Nothing. They do not see the area at all. |
| **View** | Look at it, but change nothing. |
| **Edit** | Look, change and add. |
| **Full** | Everything, also delete. |

To set a right by itself, click the name of the row. Its five checkboxes open:

- **Browse**: see the list of items, such as all pages on your site. For website content, the list shows the name, the web address and the status of each item. The other details need **Read**.
- **Read**: open one item and read it.
- **Edit**: change an item that exists.
- **Add**: make a new item, such as a new blog post.
- **Delete**: remove an item, such as an uploaded file.

A row with another mix than the four choices says **Custom**.

If someone turns off the page of an event or a product, WebNesting deletes that page, so they need Delete permission on Pages. Anyone with Edit permission on Events can remove the dates and tickets inside an event.

### Simple automations

The **Simple automations** row lets people use the built-in switches in any product that has simple automations. An example is **Email Your Team** on a form. The row has two choices, **None** and **Edit**.

- The person also needs to be able to edit in that product. For a form's switches they also need to be able to read its submissions.
- Building or changing full automations needs the **Automations** row.
- Without either row, the person sees the switches but cannot use them, and a message says why.

Admins and Members have it, and Viewers do not. Each role of your own that could edit something got it when this row arrived. A role you create starts with it on. It does nothing until the role can also edit in a product. To take it away, pick **None**.

### How to set permissions

1. Go to **Settings → Members & Permissions**.
2. Open the **Roles** tab and click the role you want to change. (**Edit Name** in its ⋮ menu changes only its title and description.)
3. At the top right, pick the whole workspace or one site.

![The permissions page of the Member role, with None, View, Edit and Full for each row](../images/dashboard/team-and-permissions-edit-permissions.png)

4. Pick **None**, **View**, **Edit** or **Full** for each row. **Set all** at the top of a box sets every row in that box.
5. Click **Save Permissions** when you are finished.

> **Tip:** Start with fewer permissions and add more as needed. It is safer to give someone limited access and expand it later than to give them too much access from the start.

### Limit a role to some micro sites

A site with [micro sites](micro-sites.md) shows **Where this role can work** at the top of the role's page. Its help text names the site you picked.

1. Open the role's page and pick the site at the top right.
2. Open **Where this role can work**.
3. Clear each place this role should not work in: **Main site** or a micro site.
4. Click **Save Permissions**.

With every place picked, the role works across the whole site. You need at least one place picked. To keep a role off a site, turn off its permissions there.

---

## Assigning roles to team members

After you invite someone to your site, you can assign them one or more roles:

1. Go to **Settings → Members & Permissions**.
2. Find the team member on the **Members** tab.
3. Open the actions menu at the end of their row and select **Roles**.
4. The **Assign Roles** window lists all available roles. Check the roles you want to assign to this person.
5. Click **Save**.

A team member can have multiple roles. Their permissions are combined: they get all the permissions from every role assigned to them.

> **Tip:** If you do not pick a role when you invite someone, they get the **Member** role. You can change this at any time.

---

## Membership levels

Separately from the roles you create, every workspace member has one of three membership levels:

- **Owner**: The person who created the workspace. Has full, unrestricted access to everything. Cannot be removed or restricted.
- **Admin**: Can manage workspace settings and most features. Access can be customized with permission roles.
- **Member**: Standard team member. Access is controlled entirely by their assigned permission roles.

### Accepting or declining invitations

When you receive a workspace invitation:
- Click **Accept Invitation** in the email. The page says which workspace invites you.
- **New to WebNesting?** The link opens account creation with your email already filled in; the invitation is tied to that address, so leave it as it is. Enter your name and a password, then confirm your email from the message we send you. Once it's confirmed, you're in the workspace with the roles assigned to you.
- **Already have an account?** The page says **Join** and the name of the workspace. Select **Sign In** there. The invitation is waiting on your account page and in your workspaces list, where you can **Accept** or **Decline**.
- If you decline, the invitation is removed and you will not have access.
- **The link no longer works?** An invitation ends after 7 days, after you used it, or when somebody takes it back. The page then says that it ended. Ask the person who invited you to send it again.

### Pending invitations

Workspace owners and admins can see all pending invitations on the **Members** tab, under **Invited**. From there, you can:
- See which invitations are still waiting to be accepted
- **Send Invitation Again** when the email got lost or the invitation ran out
- **Cancel Invitation** if you change your mind before the person accepts

---

## Workspace and site permissions

### Site-specific permissions

Permissions can be set at two levels:

- **Workspace-wide**: Applies across all sites in your workspace (default)
- **Per-site**: Applies only to a specific site

When editing permissions for a role, use the list at the top right to switch between workspace-wide permissions and site-specific permissions. Workspace-wide, the rows stand in the boxes **Workspace**, **Workspace modules** and **Workspace data**. A product needs at least **View** in each box. A row that is on names the rows that are still missing. For one site, the boxes are **Admin sections**, **Content modules**, **Builder access** and **Reports**. This is useful when you want a team member to have full access to one site but limited access to another.

A person whose role is for one site only sees that site on the workspace home and in the **Sites** panel, and nothing else of the workspace.

### Limit a role to micro sites

When the site you pick has micro sites, a **Where this role can work** list shows at the top of the page. Use it to let a role work in some parts of the site only. See [Micro sites](micro-sites.md).

1. Pick the site in the list at the top right.
2. Open **Where this role can work**.
3. Pick **Main site**, the micro sites the role may work in, or both.
4. Select **Save Permissions**.

A role with every place picked has no limit, and every role starts that way. Save needs at least one place picked. To stop a role working on the site, set its permissions on that site to **None**.

A person with a limited role sees only the allowed micro sites in the switch above each CMS page. With one allowed place there is nothing to pick, so its name stands there as text. **Main site** shows only when it is ticked, and **All** shows only when no role limits the person. When a person has two roles, each role counts only in the micro sites it allows. The site owner has no limit. If the Micro Sites module is off, a role without **Main site** ticked cannot work on the site. A connected AI assistant follows the same limit as the person who connected it.

The list of sites tags a role that has a limit with **Limited to micro sites**. A ticked micro site in the Trash shows **(In the Trash)** after its name, and a removed one shows **Removed micro site**. When the Micro Sites module is off, the list says the role can still only work where it is ticked.

A person whose role allows only micro sites in the Trash or removed micro sites, or whose role needs the Micro Sites module while it is off, sees why on the site's card. The card asks them to contact a workspace owner. You can give them access again by restoring the micro site, turning the module back on, or changing the role.

The site styles apply to the whole site, so only a person who can edit pages on the **Main site** can change them in the builder. See [Styling elements](../website-builder/styling-elements.md#site-styles-and-micro-site-roles).

If two people change the same role at the same moment, the second person sees "Another change to this role is in progress. Try again in a moment." Save again after a few seconds.

A module that is turned off on a site is not on the page for that site. Its permissions are kept, and they are back when you turn the module on again.

### Builder Access

When you pick a site, the page has a **Builder access** box. It sets what a role can do in the website builder on that site:

| Row | What it controls |
|-----|------------------|
| Page Editor | Edit pages and layouts in the builder. The builder opens with **Read**; **Browse** alone does not open it. |
| Synced Sections | Make and edit synced sections. The row **Synced Sections (List)** under **Content modules** covers only their list. |
| Custom Code | Add or change code in an HTML component, in **Site Settings → Code from Other Services** and **Security Policy**, in a page's **Custom Code** group (**Edit Custom Code**), in **SEO Defaults → Code for every page's `<head>`**, and your own CSS in the builder (**Styles → Site stylesheet**), and publish that CSS. This code runs for every visitor to your site, so give it only to people you trust. With **Read** only, a person sees that code but cannot change it. |

![The Builder Access group with the Custom Code row ringed and unticked](../images/dashboard/team-and-permissions-builder-access.png)

Admins have **Custom Code** on every site. Members and new roles you create do not, until you pick **Edit** on the **Custom Code** row. Site owners always have it. To give one person Custom Code without changing their role, use a member override (below).

### Reports

When you pick a site, the page also has a **Reports** box. It sets who can see that site's analytics on the dashboard:

| Row | What it controls |
|-----|------------------|
| Analytics | See the site's visitor and traffic figures, Google Analytics ones included. Store sales and top products also need **Browse** on the **Order** row. Form conversions and the Signups column of Traffic Sources also need **Browse** on the **Submission** row. |

The built-in Admin, Member and Viewer roles have **Analytics** on every site. A role you create gets it when you pick **View** on the **Analytics** row. Every role you already had when this row arrived kept Analytics on each site it could open, so set it to **None** on any role that should not see the figures. If member overrides shut a person out of a site, the new row leaves them out of that site. If a person could open a site only through a member override, they still see its figures.

When a role leaves out a figure, the dashboard widget for it shows a lock and a line such as "Your role doesn't include this site's analytics." It also says that a workspace admin can turn it on under Roles.

The list of Google Analytics properties on a connected Google account is not part of Analytics. To see it, a person needs **Read** on the **Integrations** row of the workspace-wide permissions. The same **Read** shows the Google account's email and the name of the person who connected it. It also lets a widget show a property other than the site's own.

A change to a permission takes effect the next time the person does something on the site.

---

## Member permission overrides

Sometimes you need to give a specific person different access than their role allows. Permission overrides let you do this without creating a new role.

### How overrides work

The page looks like the page of a role. Each row has one switch with five choices:

- **Inherit**: The person has what their roles give them. Every row starts here.
- **None**: The person does not see it at all, even if their roles include it.
- **View**: The person can look at it, but change nothing.
- **Edit**: The person can look, change and add, but not delete.
- **Full**: The person can do everything, also delete.

Every choice except **Inherit** counts for this person, whatever their roles say.

To set each right by itself, select the name of the row. It opens **Browse**, **Read**, **Edit**, **Add** and **Delete**, and each one has three choices:

- **Inherit**: Use what their roles say.
- **Allow**: The person can do it, even if their roles do not include it.
- **Deny**: The person cannot do it, even if their roles include it.

A row with a mix that the switch has no word for shows **Custom**.

A member can open a site while at least one of their permissions on it is allowed. If you deny every permission their roles give on a site, the site drops off their Sites list and they cannot open it.

### Setting overrides for a member

1. Go to **Settings → Members & Permissions**.
2. Find the team member in the members list.
3. Open the actions menu at the end of their row and select **Overrides**. The **Permission Overrides** page opens.
4. For each row, pick **Inherit**, **None**, **View**, **Edit** or **Full**. **Set all** at the top of a box sets every row in that box.

![The Permission Overrides page with one switch for each row: Inherit, None, View, Edit and Full](../images/dashboard/team-and-permissions-overrides.png)

5. Select **Save Overrides**.

> **Tip:** Overrides are useful for temporary access changes. For example, you might temporarily allow a team member to manage billing during a transition, without changing the role for everyone.

Billing permission also decides who can agree to a charge. A member without it can still select **Turn on** on a paid product. The window's button then reads **Ask a Workspace Owner** and sends a request to the workspace owners. The window shows what you asked for and its monthly price, the same as the owners see it. The owners approve or decline it, and nothing is charged until they approve.

---

## Roles also control AI assistants

If someone on your team connects an AI assistant to your workspace, it signs in as **them** and works with **their** permissions, never its own. It can only do what that person can do.

So the role you give someone is also the limit on what their AI assistant can reach. A support role that covers Helpdesk and nothing else gives their assistant exactly that much, and nothing more.

It also means your changes take effect straight away. If you take a permission away, or remove the person from the workspace entirely, their assistant loses that access on its very next request. There is no separate list of AI connections to find and clean up.

> **Tip:** See [Connecting an AI tool](connecting-ai-tools.md) for how someone connects one, and what it can and cannot do.

---

## Organizing teams

Teams group teammates so work can be routed to the right people: a ticket or task assigned to a team shows up for everyone in it. Teams can sit inside other teams (for example, **Frontend** and **Backend** inside **Engineering**). Manage them from **Settings > Teams** in your workspace sidebar.

![The Teams page with a list of teams, their member counts and a menu on each row](../images/dashboard/team-and-permissions-teams.png)

- **Add a team**: click **+ Add Team**. To add one inside an existing team, open that team's **⋮** menu and choose **Add Sub-Team**.
- **See the sub-teams**: a team with teams inside it has a small button with their number after its name. Click it to open or close them.
- **Put teams in order**: drag a team by its grip (**⋮⋮** on the left of the row) up or down. The order you set is the order teams appear everywhere.
- **Move a team inside another**: drag it to the right to place it inside the team above it, or to the left to move it back out.
- **Prefer not to drag?** **Move Up** and **Move Down** in a team's **⋮** menu move it one place. On a keyboard, go to the grip and press the arrow keys: up and down change the place, right and left move the team inside another one or back out.
- **From a team's own page**: open a team and change its **Parent team**, then click **Save Changes**.

Every change saves right away. A team can't be placed inside itself or one of its own sub-teams.

### Heads of a team

The head of a team sees the hours of its members, and of the teams inside it. Open a team, then use **Make Head** or **Remove Head** in the **⋮** menu of a member.

**Who can choose the heads:**
- The workspace owner and [executives](#executives), for every team.
- A head, for the teams inside theirs. A head cannot change the heads of their own team.

For everybody else **Make Head** is off and says whom to ask. This is also so in a new team: create it without a head, then ask one of these people. A new team inside a team that you lead is one of your teams, so you can choose its heads.

When you move a team, the heads above it can change. Only a person who leads both places, the owner or an executive can make such a move. In **Parent team**, the places you cannot choose are off, and a line under the field says why.

### Who can add people to a team

Some teams show the hours of their people to somebody. A team is one of these when one of these is true:
- It has a head, or a team above it has one.
- It lets its members [see each other’s capacity or hours](#who-sees-each-others-capacity).

Only these people can add somebody to such a team, themselves included:
- The workspace owner and [executives](#executives), who can add anybody.
- A head of the team or of a team above it. A head can add only people whose hours they already see. For anybody else, they ask the owner or an executive.

For everybody else **Add member** is off and says whom to ask. They can still change the name and the other details, and take out a member who is not a head.

To any other team, everyone whose role allows them to edit teams can add people.

### Who can delete a team

A team can be deleted only by its head, a head of a team above it, an executive or the workspace owner when one of these is true for it, or for a team inside it:
- It has a head.
- It lets its members [see each other’s capacity or hours](#who-sees-each-others-capacity).

For everybody else **Delete** is off and says whom to ask. Any other team can be deleted by everyone whose role allows them to delete teams.

### Who sees each other's capacity

In [Capacity](tasks-and-projects.md#capacity) and in the [Time Report](tasks-and-projects.md#time-report), a member sees only their own hours. A team can let its members see each other. Open the team, tick one or both boxes and click **Save Changes**:
- **Everyone in this team can see each other’s capacity**
- **Everyone in this team can see each other’s hours in the Time Report**

Both are off for every team until somebody turns them on. The workspace owner, executives and the heads of a team see its members either way.

**Who can change this.** Only a head of the team, a head of a team above it, an executive or the workspace owner. For everybody else the boxes are off and say whom to ask.

A change to a team can never show you the hours of more people. If you see "This change would show you the capacity or the hours of more people", ask a workspace owner or an executive to make it.

---

## Names and email addresses

Everyone in your workspace sees the email addresses of the people they work with. Your customers and website visitors never see them here.

To change how people see each other:

1. Open **Settings → General** and find **Names and Email Addresses**. You need permission to edit the workspace settings.
2. Choose what you want:
   - **Hide email addresses**: only people whose role lets them see the member list (**Browse** on **Members**) still see the addresses. If you set up a webhook for the event **A member joined the workspace**, it still sends the address of the new member to the address you gave it.
   - **Word for a person without a name**: where the address is hidden, a person who saved no name shows as this word with a number, such as **User #12**. It shows in lists, comments, tickets, tasks and the activity log. Leave it empty to use "User".
   - **Require names**: the next time a person without a name signs in, a window over the pages of your workspace asks for it. Nobody is signed out, and people who are working at that moment are not stopped. The window is only in WebNesting itself: other apps connected to your workspace do not ask, so a person can still show without a name.
3. Select **Save Names and Emails**.

A first name is enough, and it needs at least one letter. The name belongs to the person's account, so it shows in every workspace they are in.

---

## Tips for managing team access securely

Here are some best practices for keeping your site safe when working with a team:

- **Give the minimum access needed.** Only grant permissions that a person actually needs to do their job. An editor who writes blog posts does not need access to billing or site settings.

- **Use custom roles.** Instead of giving everyone the Admin role, create specific roles for different responsibilities. This makes it clear who can do what.

- **Review your team regularly.** Check your team member list from time to time. Remove access for anyone who no longer needs it, such as former employees or contractors whose projects are complete.

- **Be careful with Delete permissions.** Most deleted content goes to the trash for 30 days, contacts for 90 days, and some things cannot be brought back. Only give Delete permissions to team members you trust to make those decisions.

- **Remove access promptly.** When someone leaves your team, revoke their access right away. Do not wait until later. This also covers any AI assistant they had connected; removing the person is what revokes it. They also leave all their teams. If you invite them again later, add them to their teams again, and choose them as head again if they should be one.

- **Use workspace-level roles for multi-site teams.** If your team works across multiple sites, set permissions at the workspace level so you only need to manage access in one place.

- **Use overrides sparingly.** Permission overrides are powerful but can make it harder to understand who has access to what. Prefer creating a role when multiple people need the same access.

> **Tip:** The activity log in your dashboard shows what changes each team member makes. This can help you keep track of who did what and when. See the [Activity logs](activity-logs.md) guide for more details.
