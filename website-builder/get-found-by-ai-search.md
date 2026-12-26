# Get found by AI search

**Last verified:** 2026-12-26 2:36pm

AI assistants such as ChatGPT, Claude, Gemini and Perplexity answer questions by reading websites. This guide shows the settings that help them read yours, and the settings that keep a crawler out. No setting guarantees that an assistant names your site.

---

## Before you start

- Publish your site. Assistants and Google read only published pages.
- On the **SEO Defaults** page, set **Search engine listing** to **List my site**. While the site is hidden, every crawler stays out and the file below is not shown.
- Give each page a title and a description for search engines. Assistants read them first.

---

## Steps

1. Open **Site Settings**, then **SEO Defaults**.
2. Find **Publish an llms.txt file**, under **AI search**, and turn it on. It publishes a plain list of your pages for assistants.
3. Decide which AI crawlers may read your site. All five are allowed until you turn on a **Block** switch for one of them.
4. Under **Connect Google**, press **Connect Google Search Console** and sign in to Google. Google then learns your sitemap and shows you the searches that find you.
5. Press **Save Changes**.

For the details of each switch, see [Site Settings](../dashboard/site-settings.md).

---

## Questions and answers on a page

Assistants and Google quote clear questions with short answers. Add an accordion to a page, then turn on **Mark as FAQ for search engines**. WebNesting shares each title as a question and each body as its answer. Turn it on only when the items really are questions and answers. See [Editing content](editing-content.md).

WebNesting also adds page details for you. A product page shares its name and price. An event page shares its next showing. A blog post shares its author and date. You do not set these up.

---

## Check it worked

1. Open `example.com/llms.txt` in your browser, with your own address in place of `example.com`. You see your site name, then one line for each page.
2. Open `example.com/robots.txt` the same way. Each crawler you blocked has its own group with a line that says `Disallow: /`.
3. Return to **Connect Google**. The badge says **Connected**. New sites show their first searches after a few days.

---

## If something goes wrong

- **The llms.txt address says "not found."** The switch is off, **Search engine listing** is set to **Hide my whole site**, or a Coming soon page still replaces your site.
- **A blocked crawler still visits.** A crawler follows `robots.txt` by choice. Blocking is a request.
- **The badge says Needs attention.** Publish your site, then press **Check Again**.
- **Business Profile says Coming soon.** Google has not approved WebNesting yet. Type your business details by hand under **Your business in search results**.
