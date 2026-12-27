# Automations for contacts

**Last verified:** 2026-12-26 4:40pm

Automations for contacts let you create set-it-and-forget-it workflows that send emails, update contacts, and perform actions automatically when something happens. Instead of manually sending a welcome email every time someone signs up, or remembering to tag contacts after an event, you build the workflow once and let it run on its own.

---

## What are automations for contacts?

An automation is a sequence of steps that runs automatically when a specific event occurs. You define a **trigger** (what starts the automation) and then add **steps** (what happens next). Once you activate the automation, it works in the background without any effort on your part.

For example, you could create a welcome series that sends a thank-you email immediately when someone joins your mailing list, waits three days, and then sends a follow-up email with your best content. Every new subscriber goes through the same experience automatically.

All automations of your workspace are on one page. Open **Automations** in the **Settings** group of your workspace menu, then the **Contacts** tab. Automations for contacts come with the Marketing product. The tab **Tickets and Tasks** next to it has the rules for your team's work: see [Automations: rules for tickets and tasks](automations.md).

**What automation emails cost.** Each email an automation sends counts as a marketing email, with the same monthly allowance as campaign emails. When the allowance is used up, automation emails wait until you add credits or the month starts over. The **Usage** page counts them in **Marketing Emails Sent**. An email that fails to send is not counted. See [Usage and billing](../account/usage-and-billing.md#what-happens-at-a-limit).

**Which plan has automations.** Automations come with the Marketing Growth plan and the Pro plan. On Starter you can add them alone for $21 a month. Webhook steps come with Pro. On a smaller plan they cost $21 a month and need automations to be on. An add-on adds no emails. See [What each plan includes](../account/usage-and-billing.md#what-each-plan-includes).

---

## How automations work

Every automation follows the same pattern:

1. **A trigger fires**: Something happens that starts the automation, like a form submission or a new contact being added.
2. **The contact enters the automation**: The person connected to that event is enrolled in the workflow.
3. **Steps run in order**: Each step in the automation runs one after another. Steps can send emails, wait for a set time, check conditions, or update the contact's information.
4. **The contact reaches the end**: Once all steps have been completed, the contact exits the automation.

Each contact can only be in an automation once at a time. If the same trigger fires again for a contact who is already enrolled, it will not create a duplicate enrollment.

---

## Creating an automation

To create a new automation:

1. Open **Automations** in the **Settings** group of your workspace menu, then the **Contacts** tab.
2. Click **+ New Automation**.

   ![The Automations list with the + New Automation button](../images/dashboard/marketing-automation-list.png)

3. Give your automation a title, something descriptive like "Welcome Series" or "Post-Purchase Follow-Up."
4. Choose a **Trigger Type** (the event that starts the automation).
5. Click **Create Automation**. The new automation opens.
6. Add your steps (emails, delays, conditions, and actions) on its **Workflow** tab. Click an action in the **Actions** list, or press Enter on it, to add it after the selected step. You can also drag an action onto the canvas.
7. Save the automation.

Your automation starts as a **Draft**. It does not run until you click **Activate**.

---

## Choosing a trigger

The trigger is what kicks off the automation. When the trigger event happens, the associated contact enters the workflow. You choose one trigger per automation. When you choose one, a sentence at **Trigger Type** says when it starts the automation.

### Available triggers

- **Form Submitted**: Runs when a visitor submits a form on your website that sends its answers to Marketing. Choose one form, or keep "Any form" to run it for every such form. If you have more than one site, the list shows the site next to each form. Great for sending a thank-you email after someone fills out a contact form, registration form, or survey.

- **Contact Created**: Runs when a new contact is added to your marketing database, regardless of how they were added (form signup, import, manual entry). Use this for universal welcome messages.

- **Added to List**: Runs when a contact is added to a specific mailing list. Ideal for list-specific welcome sequences, for example, a different welcome series for your "Newsletter" list versus your "VIP Customers" list. It does not start when another automation adds the contact to the list.

- **Tagged**: Runs when a specific tag is applied to a contact. Useful for actions that should happen whenever a contact reaches a certain status, like getting tagged as "VIP" or "Interested in Product X." A tag that another automation adds does not start it.

- **Date Field**: Runs on a date stored in a contact's profile, like a renewal date or the end of a trial. Pick the date field. Under **Start**, choose **On the date**, **Before the date** or **After the date**. For the last two, type how many **Days**. The year counts: the automation starts once for each date and does not repeat every year. So a date of birth does not start it on each birthday.

- **Manual Enrollment**: no automatic trigger. You choose who enters, whenever you like. Useful for one-off workflows or situations where you want full control over who enters. See [Starting an automation by hand](#starting-an-automation-by-hand).

- **Ticket Created**: Runs when a Helpdesk ticket is created. This trigger is available when the Helpdesk product is enabled in your workspace. Use it to send a confirmation email to the customer or notify your team.

- **Ticket Resolved**: Runs when a Helpdesk ticket is resolved. Available when the Helpdesk product is enabled. Great for sending satisfaction surveys or follow-up messages after a support issue is closed.

- **Ticket Rated**: runs when a customer rates a Helpdesk ticket, or your team records a rating when closing one. Available when the Helpdesk product is enabled. The **Rating** choice picks which ratings start it: any rating, 1 or 2 stars, 3 stars, or 4 or 5 stars. Use it to reach out after a low rating or to ask a happy customer for a review.

- **Order Paid**: runs when a customer pays for a store order. Use it for a thank-you email, then a review request a week later. It starts only for people who are already contacts, and the email still waits for their consent.

- **Cart Abandoned**: runs when a customer starts a store checkout and leaves without paying. Use it to send a reminder with a link back to your store. If the person pays later, the reminder stops. This trigger does not run yet. It starts to work with the store's new checkout.

- **Task Completed**: Runs when a linked task is completed. Available when the Tasks product is enabled in your workspace. Use it to notify stakeholders or trigger next steps when a piece of work is finished.

> **Ready-made store automations:** Turn on the Store in one of your sites first. The store triggers and these automations need it. Then, on the **Contacts** tab of the **Automations** page, click **Add Store Automations**. WebNesting adds two drafts, **Abandoned Cart Recovery** and **Post-Purchase Thank You**, with their emails. Read them, change the wording, and activate them when you are ready. In a store email, put `{{ trigger.store_url }}` in a paragraph to insert a link to your store.

> **Tip:** Start with a simple trigger like "Contact Created" or "Added to List" for your first automation. You can always create more automations with different triggers later.

> **Good to know:** Steps run only for contacts whose **Email Marketing** is **Subscribed**. A contact you add yourself starts as **Pending**, so set them to **Subscribed** on their contact page. Until then, the contact waits in the automation and gets nothing. When you set them to **Subscribed**, the automation continues for them. A contact who still waits after 14 days leaves the automation (2 days for an abandoned cart or a date trigger). The automation's page shows how many people wait. The "Contact created" trigger covers contacts you add, import or collect with a form. Contacts that come from a Helpdesk ticket do not start it.

---

## Adding steps

After choosing your trigger, you build out what happens by adding steps. Steps run in the order you add them, one after another.

![The Workflow Builder with the Actions list on the left and the steps on the canvas](../images/dashboard/marketing-automation-workflow-builder.png)

A line joins one step to the next. To join two steps yourself, drag from the dot under one step to the dot on top of the other. To remove a line, click it, then click **Remove Line** or press Delete.

### Send email

Sends an email to the contact using one of your saved email templates.

- Choose which email template to send.
- Type a subject in **Subject Override**, or leave it empty to use the template's title. **Insert Field** adds a person's name or another detail, such as the order number in an automation that starts on an order.
- Click outside the subject to see an example, such as "Hi Jane". **Without Data** shows what a person with no name gets.
- The email goes to the contact who is currently in the automation.
- Make sure you have created the email template before adding this step. The automation does not start while the template has no design.
- Choose your default company, with its name and mailing address, in **Marketing > Settings > Email Footer** first. Anti-spam law requires them in every marketing email.

If either one is missing, automation emails are on hold. The automation page says so and names what is missing, with an **Open Marketing settings** link. You also get one notification a day about it. A contact on a **Send Email** step waits on that step; the email is never skipped. It goes out a few minutes after you save what is missing, and the automation goes on from there.

### Wait

Pauses the automation for a set amount of time before moving to the next step.

- Choose the **Delay** and its **Unit**: minutes, hours, days, or weeks.
- Use delays between emails to avoid overwhelming contacts with too many messages at once.
- For example, wait 3 days between a welcome email and a follow-up.
- Automations run every five minutes, so a wait of a few minutes can end up to five minutes later.

### Condition

Creates a branch in your automation based on whether something is true or false. Contacts who meet the condition follow one path, and contacts who do not follow a different path.

A Condition step checks the contact's own details. In the step's settings:

1. Under **Match**, choose **All conditions (AND)** or **Any condition (OR)**.
2. Click **+ Add Condition**.
3. Pick a contact field, a test, and a value. The tests are is, is not, contains, is more than, is less than, is empty and is not empty. The last two need no value.

The step has two outputs, **Yes** and **No**. Connect the steps for each answer to its output. The **Yes** line is green, and the **No** line is red and dashed. A step you add from **Yes** goes to the left, and one from **No** goes to the right. For example, you can send a reminder only to contacts whose **Company** is empty.

A contact who matches the rules goes down **Yes**, and anyone else goes down **No**. If an output has nothing connected to it, the automation ends there for contacts with that answer. You cannot save a Condition step that has no rules, or a rule with no field or test.

Capital letters make no difference: "hello" matches "HELLO". For a date field, pick a day and use **is before**, **is** or **is after**.

#### See how contacts answered

Open the automation and find **Condition Results** on the **Workflow** tab. It lists the latest 50 checks with the contact, the step and the answer.

### Add tag

Applies a tag to the contact. Use this to mark contacts who have reached a certain point in the automation, like "Completed Welcome Series" or "Engaged."

### Remove tag

Removes a tag from the contact. Useful for cleaning up temporary tags or moving contacts between categories as they progress through the workflow.

### Add to list

Adds the contact to a mailing list. For example, after someone completes a welcome series, you could add them to your main "Active Subscribers" list.

### Remove from list

Removes the contact from a mailing list. Useful when you want to move contacts from one list to another as part of the workflow.

### Update field

Changes a value on the contact's profile. For example, you could update a custom field like "Onboarding Status" to "Complete" when a contact finishes a series of steps.

### Webhook

Sends the contact's details to another service, such as your CRM or your own app, when the contact reaches this step.

To set it up:

1. Add a **Webhook** step to the workflow and select it.
2. In **Send to (web address)**, type the address the other service gave you. It must start with `https://` or `http://`.
3. Under **Method**, keep **POST** unless the other service asks for **PUT** or **PATCH**.
4. Click **Send test**. WebNesting sends a sample contact to the address, and the panel shows what the address answered.
5. Save the automation.

#### What each request holds

Each request has the contact's email, name, phone and custom fields. It also names the automation and the step, and it gives the details of the trigger that started the run, for example which form or list. A test request says it is a test and uses a sample contact.

#### Check that a request came from your workspace

Each request has an `X-WN-Signature` header. Your service can use it to confirm that the request came from your workspace:

1. In the Webhook step's settings, under **Signing key**, click **Copy**. You do not have to show the key first.
2. Give the key to the person or service that receives the requests.
3. The receiver makes an HMAC-SHA256 of the raw request body with the key. The header holds `sha256=` followed by that value.

All webhook steps in your workspace use the same key. To make a new one, click **New key**, then **Replace the key**. The old key stops working at once, so update your receiver right away.

#### When the address does not answer

If the address is busy or gives no answer within 10 seconds, WebNesting tries again after 1, 2, 5 and 10 minutes. After 5 failed tries, the automation stops for that contact. It stops at once when the address answers with an error that another try cannot fix, such as "not found".

#### When your plan has no webhook steps

If you move to a plan without webhook steps, an automation that has one takes no new contacts. The contacts already in it finish every step, the webhook included. The automation's page tells you so. New contacts come in again when you upgrade or add webhook steps to your plan, or when you delete the **Webhook** step from the automation.

#### See what was sent

Open the automation and find **Webhook Calls** on the **Workflow** tab. It lists the latest 50 tries with the contact, the address, the result and any error.

> **Good to know:** WebNesting sends webhooks only to addresses on the public internet. It refuses an address on a private network or on your own computer, such as `localhost`.

> **Tip:** A good starting automation might be: **Send Email** (welcome message) then **Wait** (3 days) then **Send Email** (follow-up with your best content). Keep it simple and build from there.

---

## Using conditions to branch

Conditions are what make automations truly powerful. Instead of sending every contact down the same path, you can create branches that respond to each contact's behavior and profile.

### How branching works

When a contact reaches a condition step, the automation checks whether the condition is true or false:

- **If true**: The contact follows the "yes" path and runs the steps you have placed there.
- **If false**: The contact follows the "no" path and runs those steps instead.

### Example: Ask contacts for missing details

1. **Send Email**: send a welcome email.
2. **Wait**: wait 2 days.
3. **Condition**: is **Company** empty?
   - **Yes path**: send an email that asks for their company name.
   - **No path**: add the tag "Complete profile."

> **Tip:** Do not over-complicate your first automations. Start with one or two conditions at most. You can always add more branches later as you learn what works.

---

## Managing automations

### Activating an automation

When you are ready for an automation to start running:

1. Open the automation.
2. Click **Activate**.
3. If a step is not finished, a message names it, for example a **Send Email** step with no template. Finish the step, then click **Activate** again.
4. The automation will start processing new trigger events immediately.

Automations run every five minutes, and each run moves a person one step forward. So a flow of three steps with no wait takes up to 15 minutes. While an automation is **Active**, you cannot save a change that leaves a step unfinished. Pause it first, or finish the step.

Contacts who triggered the event before the automation was activated will not be enrolled retroactively; only new trigger events are processed.

If an email in the automation has a private file that nobody shared, the automation can't start yet. The message names the step. See [Private files in an email](../content-modules/email-marketing.md#private-files-in-an-email).

An automation with a **Send Email** step sends nothing until your default company has a name and a mailing address in **Marketing > Settings > Email Footer** (see [Send Email](#send-email)).

### Starting an automation by hand

An automation with the **Manual Enrollment** trigger runs only for the contacts you pick. Turn it on first.

1. Go to **Contacts**.
2. Tick the contacts you want, then choose **Start Automation**. On one contact's page, choose **Start an Automation** instead.
3. Pick the automation and choose **Start for These Contacts**.

A message tells you how many contacts started. A contact who is already in that automation is skipped. A contact who is not subscribed to email marketing still enters, but waits at the first step and gets nothing until they are **Subscribed**, for up to 14 days (2 days for an abandoned cart or a date trigger). You can start up to 500 contacts at a time.

### Pausing an automation

If you need to stop an automation temporarily:

1. Open the automation.
2. Click **Pause**.
3. New trigger events will no longer enroll contacts.

Contacts who are already in the automation will remain where they are. They will not continue to the next step until you reactivate the automation. In the list under **People**, their state says **Waits: automation is paused**.

What happens when you activate it again depends on the time of a person's next step:

- **The time is still to come**: the person goes on at that time, by themselves.
- **The time passed during the pause**: the person is stopped at that step, and you choose what happens to them. See [People who stopped part way](#people-who-stopped-part-way).

### People who stopped part way

A person stops part way when the automation was paused, an email step has no template, a step failed three times, or a webhook did not answer. They stay stopped until you choose what happens to them.

When you activate the automation and people are waiting, a window shows how many there are and since when the first one waits. You pick one of two choices. **Continue them (recommended)** puts each person back on the step where they stopped. **Take them out** ends their run, so they get no more steps from this automation.

While people wait, the automation page shows a notice with how many, at which step and why. **Try Again** puts them back on their step. **Remove Them** takes them out. Fix the cause first, for example the missing template.

Each email still checks consent and your sending limits when its step runs. A person who unsubscribed in the meantime gets nothing, and the notice does not count them.

### Duplicating an automation

On the **Contacts** tab of the **Automations** page, open the menu on a row and click **Duplicate**. The copy has the same trigger and steps, with nobody in it. It is a draft, so it sends nothing until you turn it on.

### Editing an automation

You can edit an automation at any time: add steps, remove steps, change the trigger, or update email templates. If the automation is active, consider pausing it first to avoid unexpected behavior while you make changes.

1. Click on the automation you want to edit. It opens showing its details, with a **Details** tab and a **Workflow** tab. The **Workflow** tab lists each step with the email template, tag or list it uses, by name. If that template, tag or list was deleted, the step says so.

   ![The Workflow tab listing each step, with the Edit Workflow button](../images/dashboard/marketing-automation-workflow-steps.png)

2. Click **Edit**. The fields become editable in place.
3. Make your changes: rename it or update its description on the **Details** tab; add, remove, or reorder steps on the **Workflow** tab.
4. Click **Save** (or **Cancel** to discard).

> **Important:** If you change the trigger on an active automation, only new trigger events will use the updated trigger. Contacts already enrolled will continue through their remaining steps.

---

## Viewing enrollments

You can see how many contacts are in an automation and how many have finished.

1. Open the automation you want to check.
2. Look at **People** on the **Details** tab, which shows:
   - **In Progress**: people who are going through the automation now.
   - **Completed**: people who have finished all the steps.
   - **Left Early**: people who left before the last step.

Below the numbers, a list shows each person in progress: their **Step**, their **State** and their **Next Step**, the time it runs. **State** says **Goes on**, **Waits for email allowance**, **Waits for consent** or **Stopped**. While the automation is paused, **Goes on** becomes **Waits: automation is paused**, and no time shows.

![The People section with In Progress, Completed and Left Early, and the list of people in progress](../images/dashboard/marketing-automation-enrollment-summary.png)

A draft automation shows no **People** section until you turn it on.

> **Tip:** Check your enrollments regularly when you first launch an automation. This helps you spot any issues early, like contacts getting stuck on a step or not entering the automation as expected.

---

## Cross-product automations

If your workspace has the **Helpdesk** or **Tasks** products enabled, you can create automations that respond to events from those products. This lets you connect your marketing, support, and project management workflows.

### Helpdesk triggers

- **Ticket created**: Automatically send a confirmation email when a customer submits a support request. You could also tag the contact as "Support Customer" for future reference.
- **Ticket resolved**: Send a satisfaction survey after a ticket is closed, or add the contact to a "Recent Support" list for follow-up.
- **Ticket rated**: tag a contact who gave 1 or 2 stars so your team calls them, or thank a contact who gave 4 or 5 stars.

### Tasks triggers

- **Task completed**: Notify stakeholders when a task is finished, or trigger the next step in a multi-phase project. For example, when a "Design Review" task is completed, the automation could notify the client that their design is ready.

These triggers only appear when the corresponding product is enabled in your workspace. If you disable a product, automations using its triggers will stop processing new enrollments.

> **Tip:** Cross-product automations are a great way to make sure nothing falls through the cracks. For example, you could automatically send a thank-you email every time a support ticket is resolved, without anyone having to remember to do it manually.

---

## While Marketing is turned off

Turning Marketing off from **Settings → Products** pauses everything it does in the background:

- **Every automation pauses exactly where each contact was.** Nobody is skipped ahead or dropped; when you turn Marketing back on, each contact simply continues from the step they were on.
- **A campaign that was mid-send stops sending.** It's marked **Missed**, and the emails it already sent still count.
- **Scheduled campaigns don't send while Marketing is off.** When you turn Marketing back on, any campaign whose send time already passed is marked **Missed while Marketing was off** instead of going out all at once at a surprise time; open it to **send it now** or **reschedule** it for later.

Your contacts, lists, tags, and templates are all kept, see [Workspace products](workspace-products.md#disabling-a-product) for the full 30-day turn-off flow, including **Delete now** and **Download a copy**.

---

## Tips

- **Start simple.** Your first automation should be straightforward: a welcome email with a follow-up delay is a great starting point. Add complexity as you get comfortable.
- **Name automations clearly.** Use descriptive names like "Welcome Series - Newsletter" or "Post-Purchase Follow-Up" so you can find them easily later.
- **Use delays between emails.** Sending multiple emails in quick succession overwhelms contacts. Space them out by at least a day or two.
- **Test before activating.** Make a copy with the **Manual Enrollment** trigger, turn it on, and start it for a test contact. Check that it does what you expect before you turn on the real one.
- **Review enrollments regularly.** Check how contacts are moving through your automations, especially in the first few days after activation.
- **One automation per purpose.** It is better to have several focused automations than one giant automation trying to do everything. Keep each workflow focused on a single goal.
- **Pause before editing.** If you need to make significant changes to an active automation, pause it first to avoid unexpected behavior.
- **Combine with tags and lists.** Use tag and list steps within automations to organize contacts as they progress. You can then send a campaign to the people with those tags.

---

## Where to go next

- **[Email marketing](../content-modules/email-marketing.md)**: Learn how to manage contacts, mailing lists, tags, and email campaigns.
- **[Workspace products](workspace-products.md)**: Enable and manage workspace products like Marketing, Helpdesk, and Tasks.
- **[Modules and features](modules-and-features.md)**: Explore other modules you can add to your website.
