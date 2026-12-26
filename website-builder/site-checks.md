# Site checks

**Last verified:** 2026-12-26 8:42am

Site checks look at a page each time you save it. They find problems that hurt visitors or search ranking, such as a missing page title or a picture with no description. You choose how strict they are. At one end they say nothing. At the other they hold back a page that has a problem.

---

## Before you start

- Site checks read the saved draft of a page. A change you have not saved is not checked yet.
- One setting covers the whole site. A small site linked to your main site follows the main site.
- The site owner, a site admin or the workspace owner can change the level. Nobody else can.

---

## The three levels

Open **Site Settings**, then **SEO Defaults**, then **Site checks**. Pick one level.

| Level | When you save | When you publish |
|---|---|---|
| Off | No dot, unless the checks found an accessibility problem. | Never warns you and never stops you. |
| Standard (the default) | The dot shows what the checks found. | Serious problems show a warning. You may publish anyway. |
| Strict | The dot shows what the checks found. | A problem the checks count stops the publish until you fix it. |

Off still shows accessibility problems because they can keep real people from using your page. Choose Off for a design-only site.

At Standard, these are serious problems:

- The page has no title or no main heading.
- A picture has no description (alt text).
- A link points to a page that does not exist. The list names the link's words, and each such link counts.
- A page is hidden from search in one place and visible in another.

Strict also stops the publish for the smaller problems the checks find. A note marked as information never stops a publish at any level.

---

## What the dot and the list mean

After each save, a dot shows at the top of the builder.

| Dot | Meaning |
|---|---|
| Green | The checks found nothing to fix. |
| Amber | The checks found small problems. |
| Red | The checks found a serious problem. |
| Checking... | The checks are still running. This takes a few seconds. |
| Gray | The checks could not run this time. Save again in a moment: they then run again, also when you changed nothing. |

A count sits next to the dot. Select the dot to open **Site Audit**. The group **Checks on your saved page** lists each problem, the most serious first, and says "Checked saved draft at" with the time.

Site Audit also shows how fast the page loaded after your last publish, under "Speed after your last publish". When no measurement exists, it says why and what to do. Each publish and each **Full report** uses one of your 10 speed checks an hour. When none are left, it says at what time you can run the Full report again.

---

## Fix a problem

1. Select the dot to open **Site Audit**.
2. Find the problem under **Checks on your saved page**.
3. Select **Show on page**. The builder points at the part of the page the problem is about. When that part is in the header, the footer or a synced section, a message says so.
4. Change the page to fix it, then save.
5. Check the dot. It updates a few seconds after the save.

Each problem says what is wrong and how to fix it. Many take one edit, such as adding a title or describing a picture. To describe a picture, select it and fill in **Alt text**, or switch on **This picture is decorative** when it only adds looks.

### Sample words are still on the page

Ready-made sections come with sample words, such as a sample review or a sample phone number. This problem means that visitors still see some of them. It also finds "lorem ipsum" and addresses at example.com.

The problem names the words it found. Write your own words there, or remove that part of the page. At Standard this is a small problem, so it does not hold up a publish. At Strict it stops the publish.

The checks know only the most common sample words. Read the page yourself before you publish it for the first time.

---

## Publish a page that has problems

The publish window lists the problems. When you publish from the builder, each problem has a **Fix** button that takes you to it. The same window opens from the Pages list, without **Fix** buttons.

- At Standard, the window offers **Publish Anyway** and **Not Now**. Select **Publish Anyway** only when you accept the problems. WebNesting records that you did.
- At Strict, the window has an **OK** button only. Fix the problems, save, and publish again.
- While the checks run, the window says "Checks are still running. Try again in a few seconds." Wait, then publish again.
- If the checks cannot run, Standard lets you publish. Strict keeps the page back until the checks can run.

---

## When a check is wrong

A check can be wrong. Under each problem you see a box: **Notify WebNesting that this check is wrong**. A note marked as information has no box.

1. Tick **Notify WebNesting that this check is wrong** under the problem.

The report is sent at once, and the box says "Thanks. We'll email you when we have an answer." If it fails, the box unticks and says "We couldn't send that. Try again."

The report goes to the WebNesting team, and a person reads it. The problem stays in your list, because a report never hides it. At Strict, the page stays blocked until it passes the check or WebNesting fixes the check. When several people report the same check, WebNesting handles the reports together and answers each person.

If you must publish now at Strict, ask a site admin to set the level to Standard.

---

## When an AI assistant edits your site

An AI assistant you connect follows the same checks.

- After each edit, the AI receives the check results for that page.
- At Strict, the AI cannot finish an edit while a stopping problem is open.
- At Standard, the AI asks you before it saves: "Fix these 2 issues on Home before saving?" You answer **Fix** or **Keep as is**. The AI cannot answer for you. If your AI app cannot show the question, WebNesting sends it to your bell and shows it in the top bar of the page.
- To publish at Standard when serious problems exist, the AI asks: "Publish Home with 2 serious issues?" **Publish anyway** works once. It ends after the first use, after 10 minutes, or when the AI edits again. **Fix first** sends the AI back to fix the page.
- At Strict, the AI cannot publish a page that has a stopping problem, and nobody is asked.
- When an AI stops for 10 minutes without finishing a page, the top bar shows "An AI left 2 open issues on this page".
- An AI cannot change the site checks level.

To connect an assistant, see [Connecting AI tools](../dashboard/connecting-ai-tools.md).

---

## If something goes wrong

| What you see | What to do |
|---|---|
| A gray dot | Save again. If it stays gray, wait a minute and try once more. |
| Checking... for a long time | Reload the page, then save again. |
| A problem you cannot find on the page | Select **Show on page**. If a message says it is not on the page itself, look in the header, the footer or a synced section. Otherwise, report the check. |
| You cannot change the level | Ask the site owner, a site admin or the workspace owner. |
| A publish keeps stopping at Strict | Fix the listed problems. If a check is wrong, report it and ask a site admin to lower the level. |

---

## Related

- [Saving and publishing](saving-and-publishing.md)
- [Site Settings](../dashboard/site-settings.md)
- [Accessibility guide](accessibility-guide.md)
- [Connecting AI tools](../dashboard/connecting-ai-tools.md)
