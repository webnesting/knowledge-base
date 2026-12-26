# Show your business info and counts

**Last verified:** 2026-12-26 9:01am

Type your phone number, email, address and opening hours once in **Site Settings**. Any page can then show them. When you change them in **Site Settings**, every page that shows them changes too.

## Before you start

Fill in your business details first.

1. Open **Site Settings** and choose **SEO Defaults**.
2. In **Your business in search results**, fill in the phone, email, address, **Opening hours**, **Hours note** and **Year founded** fields you want to show.
3. Save your changes.

## Show a detail in a text

1. Open a page in the builder and select a text.
2. Type `{{`. A list of values opens.
3. Pick a value from the **Business info** group.

The text shows your detail. A value you left blank shows nothing.

| Pick this | It shows |
|---|---|
| Business name | Your business name. With no business name set, your site name. |
| Business phone | Your phone number |
| Business email | Your email address |
| Street address, City, State or region, Postal code, Country | One part of your address each |
| City and region | Your city and your state or region together, such as `Raleigh, NC`. With one of them blank, only the other. |
| Full address (one line) | Your address on one line, such as `1 Main Street, Raleigh, NC, 27601, US` |
| Opening hours | One line of text. Days in a row with the same times share a part, and a semicolon separates the parts, such as `Mon–Fri 9:00 AM–12:00 PM, 1:00 PM–5:00 PM; Sat 10:00 AM–2:00 PM` |
| Hours note | The note you wrote, such as `Closed on public holidays` |
| Year founded | The year you started, such as `1998` |
| Years in business | The years from that year to this one. The number grows each year with no edit from you. |

## Use a detail in a page title

The same values work in the **SEO Title** and **SEO Description** of a page, and in **Title** and **Description** under **SEO Defaults**. Click **Insert Field** above the box and pick one.

Type `Plumber, {{ business.place }} | {{ business.name }}` and search results show `Plumber, Raleigh, NC | Acme Plumbing`. When a value is blank, the comma, dash or bar beside it goes too. With no city and no region, this one shows `Plumber | Acme Plumbing`.

## Show how many you have

A count updates itself. When you add a page, an event or a testimonial, every text that shows the count changes.

1. Open a page in the builder and select a text.
2. Type `{{`.
3. Pick a value from the **Counts** group, such as **Pages count** or **Upcoming events count**.

A text that says `We hold {{ count.event_upcoming }} events` shows `We hold 4 events`. An event leaves **Upcoming events count** when its start time passes. A part of your site that is switched off has no count.

A count in the builder leaves your drafts out, so it shows the same number as your live page. A list in the builder still shows each draft, with a note that says visitors do not see it yet. **Preview** counts your drafts, so its number can be higher.

## Show "Showing 6 of 23" on a list

A list can show only some of your records. A text inside that list can still say how many records match.

1. Select a text inside the list.
2. Type `Showing {{ source.total }} records`.

The number counts every record the list matches, including those past its limit. A text outside a list shows nothing for this value.

## What your visitors see

- A visitor reads the hours and any text you translated in the language of the page.
- The **Opening hours** block lists all seven days, Monday first. A day you did not switch on reads **Closed**.
- If you wrote a **Hours note**, the **Opening hours** block shows it under the seven days, in smaller gray text. With no note, nothing shows there.
- Today's row is shaded, has a colored bar at its start and the word **Today**, and its times are bold. Today is the day in your site's time zone, so a visitor in another country sees your day. To set the zone, open **Site Settings**, click **Site Configuration**, and scroll to **Timezone**. With no zone there, your workspace's zone applies.
- On a page, a phone, email or address block has a small label above it (**Phone**, **Email** or **Address**), in the language of the page. In a header or footer the value shows without a label.
- The **Opening hours** text value leaves closed days out.
- The **Phone bar** on phones dials the same number. See [Phone bar](../dashboard/themes-and-customization.md#phone-bar).
- A phone number with an extension, such as `+1 555 010 0123 ext. 2`, shows as you typed it, and a tap dials the main number. A number with capital letters, such as `1-800-FLOWERS`, dials too. Words beside a number, such as `0800 Hotline`, show with no link. The box keeps your phone number exactly as you typed it, up to 40 characters. A tap dials it when we can read the number for sure. If you type two numbers in one box, or a number we cannot read for sure, it shows as typed with no link.
- You pick the **Country** from a list in **Site Settings**, and pages show its two-letter code, such as `US`. A country saved as text, such as `United Kingdom`, shows as saved until you pick one.
- Neighboring days with the same times share one line, such as `Mon–Fri`.
- Your details show on the page even when **Show my business details in Google search** is off. That switch controls what search engines get.

## If something goes wrong

- **A value shows nothing.** The field is blank in **SEO Defaults**. Fill it in and save.
- **Opening hours show nothing.** Switch on at least one day under **Opening hours** and save.
- **The list has no Business info group.** Check that you typed `{{` inside a text. Fields that hold a link or a number do not open the list.
