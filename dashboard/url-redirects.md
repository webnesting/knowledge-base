# URL redirects

**Last verified:** 2026-12-20 1:53am

Sometimes you need to change a page's web address, or you want to point an old address to a new one. Redirects make sure that anyone who visits the old address is automatically sent to the right place -- no dead ends, no error pages.

---

## What Redirects Are and Why You Would Use Them

A redirect is like a forwarding address for a web page. When someone visits the old address, they are automatically sent to the new one. This happens instantly and silently -- the visitor may not even notice.

Here are some common reasons to use redirects:

- **You renamed or moved a page.** If you changed a page's URL from `example.com/services` to `example.com/what-we-do`, a redirect ensures visitors and search engines can still find it. For a published page, WebNesting adds this redirect for you.
- **You deleted a page but want to send visitors somewhere useful.** Instead of showing an error page, send them to a related page or your homepage.
- **You changed your site structure.** If you reorganized your pages, redirects keep all your old links working.
- **Someone linked to your site with the wrong URL.** If another website linked to a page that does not exist, you can redirect that address to the correct page.
- **You are protecting your search engine ranking.** Search engines remember your old page addresses. Redirects tell them "this page moved here" so you do not lose the ranking you built up.

---

## Viewing Existing Redirects

You can see all the redirects currently set up on your site. On a free site that is not live yet, the page says "Works once your site is live." You can add and save redirects now, and they start working when you go live.

1. Open your WebNesting dashboard.
2. In the site menu, open **Settings** and click **URLs and Redirects**. The page is titled **URL Redirects**. You can narrow the list with **Filters**, for **Type** and **Target**.

![The site menu with Settings open and URLs and Redirects ringed](../images/dashboard/url-redirects-site-menu.png)

![The URL Redirects page with a list of redirects, each with its input path, target and type](../images/dashboard/url-redirects.png)

3. You will see the **Active Redirects** list, showing:
   - **Input Path** -- The old address that visitors might try to visit.
   - **Target** -- Where they will be sent instead.
   - **Type** -- Whether the redirect is a silent alias, permanent, temporary, or gone. A rule that covers a whole section of your site also shows "and everything under it" below its path.

---

## Creating a New Redirect

Setting up a new redirect takes just a minute.

1. Open the **URL Redirects** page, as described above.
2. Click **+ New Redirect**.
3. Fill in the following fields:

![The New Redirect form with an input path, an output page and the Type list ringed](../images/dashboard/url-redirects-new-redirect.png)

### Setting the Input Path (Old Address)

This is the address you want to redirect away from -- the old or incorrect URL.

1. In the **Input Path** field, enter the path of the old page. You only need the part after your domain name. For example, if the full address was `example.com/old-page`, just enter `/old-page`.

> **Tip:** Always start the input path with a forward slash (`/`). For example: `/about-us`, `/services/consulting`, `/blog/old-post-title`. A path can be at most 255 characters long.

To cover a whole section at once, tick **Also match every address under this path**. For example, `/support` then also covers `/support/articles/1`, but not `/supportive`. Every address it covers goes to the same destination.

![A Gone rule for a whole section, with the Also match every address under this path box ringed and no Output menu](../images/dashboard/url-redirects-section-gone.png)

A rule for one exact address always wins over a rule that covers a whole section. Of two section rules, the more specific one wins.

### Setting the Output (Where It Goes)

This is where visitors will be sent when they visit the old address.

1. Open the **Output** menu. You can pick:
   - **A page on your site:** Choose it from the list -- your Homepage and every other page appears there by name.
   - **An external website:** Choose **External URL**, then enter the full web address, like `https://www.example.com/page`. The address must start with `https://` or `http://`, and it can be at most 255 characters long. WebNesting refuses an address such as `example.com/page` and tells you why.
   - **An address on this site:** Choose **An address on this site**, then type the path, like `/fr/menu`. Use it to send visitors to a page in one language, or to an address that is not a page. The path starts with `/` and keeps its own language prefix. This target needs a 301 or 302 redirect. WebNesting refuses a target that would loop back to the old address and asks you to choose another.

### Choosing the Redirect Type

WebNesting offers four types. Here is what each one means in plain terms:

- **Alias** -- The old address quietly shows the page in place, without sending the visitor anywhere. The web address in their browser stays exactly as they typed it. Use this when you want an old address to keep working indefinitely and don't want the URL to change on screen -- for example, keeping a memorable short address alive alongside the real page.

- **Permanent (301)** -- Use this when a page has moved for good and will not be coming back to the old address. The visitor's browser is sent to the new page, and this tells search engines to update their records and transfer the old page's search ranking to the new page. **This is the right choice most of the time when a page has genuinely moved.**

- **Temporary (302)** -- Use this when the change is only for a short while. For example, if you are redesigning a page and want to send visitors somewhere else during the update, a temporary redirect is appropriate. Search engines will keep the old address in their records.

- **Gone (410)** -- Use this when a page was removed on purpose and has no replacement. Visitors see your site's "Page Not Found" page, and search engines learn the page is gone for good, so they drop it sooner than they would after a plain "not found". A Gone rule has no destination, so the **Output** menu disappears when you choose it.

1. Select **Alias**, **301 - Permanently Moved**, **302 - Temporarily Moved**, or **410 - Gone (removed on purpose)**.

> **Note:** **Alias** works only for a page on your site. When you choose **External URL**, the type switches to **302 - Temporarily Moved**, and you can change it to **301 - Permanently Moved**.

### Saving the Redirect

1. After filling in all the fields, click **Create Redirect**.
2. The redirect takes effect immediately and appears at the top of your redirects list.

> **Tip:** After creating a redirect, test it by typing the old address into your browser. You should be automatically sent to the new destination. If the redirect does not appear to work right away, you may need to clear your browser cache or wait a few minutes before the redirect takes effect.

---

## Editing a Redirect

You can change any redirect at any time.

1. Open the **URL Redirects** page.
2. Find the redirect you want to change in the list.
3. Click on it, or open the **⋮** menu at the end of its row and choose **Edit**.

![The menu at the end of a redirect row with Edit and Delete](../images/dashboard/url-redirects-row-menu.png)

4. Update the source URL, destination, or redirect type as needed.
5. Click **Save Changes**.

The updated redirect takes effect immediately.

---

## Deleting a Redirect

If a redirect is no longer needed, you can remove it.

1. Open the **URL Redirects** page.
2. Find the redirect you want to remove.
3. Open the **⋮** menu at the end of its row and choose **Delete**.
4. Confirm that you want to delete it.

Once deleted, visitors who go to the old source URL will no longer be redirected. They will see your site's standard "Page Not Found" message instead.

> **Tip:** Before deleting a redirect, make sure no one is still using the old URL. Check your analytics to see if the old address is still getting visitors.

---

## Common Use Cases and Tips

### Renamed a Page

**Situation:** You changed your "About Us" page URL from `/about-us` to `/about`.

**What to do:** For a published page, WebNesting adds a permanent (301) redirect from `/about-us` to `/about` for you. It does the same when you move a page under another page, and it adds a redirect for each page under the moved one and for the page in your other languages. After the save, a note tells you the old address still works. The new rules appear in your redirects list, where you can edit or delete them.

A page cannot take an address that one of your redirects uses to send visitors somewhere else, because the redirect answers first and visitors would never see the page. If you try, the page's **Page URI** field says "This web address already sends visitors to another page. Remove that redirect on URL Redirects first, or pick another address." Delete that redirect here, or give the page another address. A redirect that sends visitors to the same page is removed for you when the page takes its address, so you can move a page back to its old address.

---

### Deleted a Page

**Situation:** You removed your "Promotions" page but do not want visitors to hit a dead end.

**What to do:** Create a permanent (301) redirect from `/promotions` to a related page, like `/services` or your homepage (`/`).

---

### Moved Content to a Different Website

**Situation:** Your blog now lives on a separate site at `https://blog.example.com`.

**What to do:** Create a permanent (301) redirect from `/blog` to `https://blog.example.com`.

---

### Temporary Maintenance

**Situation:** You are redesigning your "Services" page and want to send visitors to a temporary "Coming Soon" page.

**What to do:** Create a temporary (302) redirect from `/services` to `/coming-soon`. Remove or update the redirect once the new page is ready.

---

### Retired a Whole Section

**Situation:** You closed your old help center. Every address under `/support` is gone, and you do not want search engines to keep them.

**What to do:** Create a rule with Input Path `/support`, type **410 - Gone (removed on purpose)**, and tick **Also match every address under this path**. Every address under `/support` now shows your "Page Not Found" page and tells search engines the pages are gone.

---

### Keeping a Short Address Alive

**Situation:** You hand out `/welcome` on printed cards, but the real content lives on your homepage, and you want the short address to keep working without the URL changing when someone visits it.

**What to do:** Create an **Alias** from `/welcome` to your homepage. Visitors who type `/welcome` see the homepage in place, and the address stays `/welcome` in their browser.

---

### General Tips

- **Use permanent redirects unless you have a specific reason not to.** Permanent redirects are better for search engine ranking and are the correct choice in the vast majority of cases.
- **Do not create redirect chains.** A redirect chain is when URL A redirects to URL B, which redirects to URL C. This slows things down and can confuse search engines. Always point the source directly to the final destination.
- **Review your redirects periodically.** Over time, you may accumulate redirects that are no longer needed. Clean them up to keep things tidy.
- **Test after creating a redirect.** Open a new browser tab, type the old address, and confirm you end up in the right place.

> **Tip:** If you are ever unsure whether you need a redirect, the safe answer is yes. It is always better to redirect an old address than to leave visitors staring at a "Page Not Found" error.
