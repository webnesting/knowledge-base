# Show your business info and counts

**Last verified:** 2026-11-29 8:21pm

Type your phone number, email, address and opening hours once in **Site Settings**. Any page can then show them. When you change them in **Site Settings**, every page that shows them changes too.

## Before you start

Fill in your business details first.

1. Open **Site Settings** and choose **SEO Defaults**.
2. In **Your business in search results**, fill in the phone, email, address, **Opening hours**, **Hours note** and **Year founded** fields you want to show.
3. Save your changes.

## Show a detail in a text

1. Open a page in the builder and select a text.
2. Type `{{` and a space. A list of values opens.
3. Pick a value from the **Business info** group.

The text shows your detail. A value you left blank shows nothing.

| Pick this | It shows |
|---|---|
| Business name | Your business name. With no business name set, your site name. |
| Business phone | Your phone number |
| Business email | Your email address |
| Street address, City, State or region, Postal code, Country | One part of your address each |
| Full address (one line) | Your address on one line, such as `1 Main Street, Raleigh, NC, 27601, US` |
| Opening hours | One line for each run of days with the same times, such as `Mon–Fri 9:00 AM–12:00 PM, 1:00 PM–5:00 PM` |
| Hours note | The note you wrote, such as `Closed on public holidays` |
| Year founded | The year you started, such as `1998` |
| Years in business | The years from that year to this one. The number grows each year with no edit from you. |

## Show how many you have

A count updates itself. When you add a page, an event or a testimonial, every text that shows the count changes.

1. Open a page in the builder and select a text.
2. Type `{{` and a space.
3. Pick a value from the **Counts** group, such as **Pages count** or **Upcoming events count**.

A text that says `We hold {{ count.event_upcoming }} events` shows `We hold 4 events`. An event leaves **Upcoming events count** when its start time passes. A part of your site that is switched off has no count.

## Show "Showing 6 of 23" on a list

A list can show only some of your records. A text inside that list can still say how many records match.

1. Select a text inside the list.
2. Type `Showing {{ source.total }} records`.

The number counts every record the list matches, including those past its limit. A text outside a list shows nothing for this value.

## What your visitors see

- A visitor reads the hours and any text you translated in the language of the page.
- On the page, today's row in **Opening hours** is shaded and its times are bold, so a visitor sees today's hours at once.
- Days you are closed are left out of **Opening hours**.
- Neighboring days with the same times share one line, such as `Mon–Fri`.
- Your details show on the page even when **Show my business details in Google search** is off. That switch controls what search engines get.

## If something goes wrong

- **A value shows nothing.** The field is blank in **SEO Defaults**. Fill it in and save.
- **Opening hours show nothing.** Switch on at least one day under **Opening hours** and save.
- **The list has no Business info group.** Check that you typed `{{` and a space inside a text. Fields that hold a link or a number do not open the list.
