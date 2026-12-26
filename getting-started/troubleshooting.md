# Troubleshooting

**Last verified:** 2026-12-25 3:57pm

Every website owner runs into the occasional hiccup. The good news is that most issues have simple fixes. This guide walks you through the most common problems you might encounter and how to solve them quickly.

---

## Can't log in

If you are having trouble signing in to your WebNesting dashboard, try these steps in order.

### Wrong password

1. On the sign-in page, select **Forgot password?**.
2. Enter the email address you used to create your account.
3. Check your email for a password reset link. The page shows the same confirmation for every address, so if no email arrives, check that you entered the address you signed up with.
4. Click the link and create a new password.

### Account not verified

When you first create your account, WebNesting sends a verification email. If you have not verified your account yet, you will not be able to log in.

1. Check your email inbox for a verification message from WebNesting.
2. If you do not see it, check your spam or junk folder -- it sometimes ends up there.
3. Click the verification link in the email.
4. Try logging in again.

> **Tip:** If the verification email has expired or you cannot find it, sign in and select **Resend Verification Email** on your account portal to get a fresh one.

Sign-up refuses throwaway addresses, such as those from Mailinator or Guerrilla Mail. If the form says it cannot use your address, sign up with one you keep.

### Two-factor authentication issues

If you have two-factor authentication enabled and your authentication app is not working:

1. Try using one of the **recovery codes** you were given when you first set up two-factor authentication.
2. If you have lost your recovery codes too, Support can give your account back after you prove that it is yours. This takes at least two days. See [If You Are Locked Out, or Somebody Took Your Account](../dashboard/account-security.md#if-you-are-locked-out-or-somebody-took-your-account).

### Browser cache problems

Sometimes your browser holds onto old login information that causes issues.

1. Clear your browser's cookies and cache.
2. Close and reopen your browser.
3. Try logging in again.
4. If that does not work, try opening a **private** or **incognito** window and logging in from there.

---

## Changes not appearing on the live site

You made updates, but your visitors are still seeing the old version of your site. Here is what to check.

### Changes not published yet

In WebNesting, **saving** and **publishing** are two different things. Saving stores your work as a draft that only you can see. Publishing makes it live for your visitors.

1. Open the page in the **Website Builder**.
2. Click the **Publish** button at the top right of the toolbar. There is no extra confirmation step.

Your changes should now be live. For more details, see [Saving and publishing](../website-builder/saving-and-publishing.md).

### Your browser is showing a cached version

Your browser sometimes stores a copy of your site to load it faster. After publishing changes, you might need to tell your browser to fetch the latest version.

If changes are not appearing, try a hard refresh to clear your browser's cache:

1. On the page that looks outdated, do a hard refresh:
   - **On Windows:** Hold **Ctrl + Shift** and press **R**
   - **On Mac:** Hold **Cmd + Shift** and press **R**
2. The page should reload with your latest published changes.

### CDN cache is still updating

Your site uses a content delivery network that stores copies of your pages in different locations around the world. Every time you publish a page or save something your visitors see (a blog post, a product, a site setting, your theme), we clear those copies, so your changes usually show everywhere within about 20 seconds.

1. Wait half a minute after saving.
2. Refresh the page.
3. Your updated content should now appear.

If a page still looks out of date after a minute, you can clear it yourself. A normal save never needs this.

1. To clear one page, open **Pages**, click the three dots on its row and choose **Clear Page Cache**.
2. To clear the whole site, open **Site Settings**, scroll to **Clear Cache** and click **Clear Cache**.

[Site settings](../dashboard/site-settings.md#clear-cache) has more about both.

> **Tip:** If changes still are not showing, try the hard refresh method described above, or open the page in a private browsing window.

---

## Images not loading

If images on your site appear broken or are not showing up, here are the most common causes.

### File is too large

Every site has a maximum file size for uploads. If your image exceeds that limit, it will not upload or display properly.

1. Each file can be up to 100 MB. A larger file is stopped before it uploads, with the message "That file is larger than 100 MB."
2. If your image is too large, resize it using an image editor before uploading it again.

### Unsupported file format

Images work best as **JPG**, **PNG**, **GIF**, **SVG**, or **WebP**. Other formats, such as HEIC from some phones, may upload but not show in a browser.

1. Check the file extension of your image.
2. If it is not one of the supported formats, convert it to JPG or PNG using any image editing tool or free online converter.
3. Upload the converted image to your **Files**.

### Image was deleted from Files

If you (or a team member) deleted an image from **Files**, any page that used that image will show a broken image.

1. Select **Files** in the top bar and search for the image.
2. If it is no longer there, upload the image again.
3. Open the affected page in the **Website Builder**.
4. Select the broken image element and replace it with the newly uploaded file.

> **Tip:** Before deleting files from **Files**, check if they are being used on any pages. Deleting a file that is in use will break those pages. For more on managing your files, see [Files](../dashboard/media-library.md).

---

## Page looks broken on mobile

Your page looks great on a computer but something is off on a phone or tablet. Here is how to fix it.

### Responsive styles not set

If you designed your page on a desktop view and did not check how it looks on smaller screens, some elements may not fit properly.

1. Open the page in the **Website Builder**.
2. Use the device buttons (**Mobile**, **Tablet**, **Laptop** and **Desktop**) at the top of the builder to switch between views.
3. At each size, look for elements that are too wide, overlapping, or hard to read.
4. Adjust the styles for each breakpoint until the page looks right at every size.

For a full walkthrough, see [Responsive design](../website-builder/responsive-design.md).

### Content is too wide for the screen

Images, containers, or other elements set to a fixed width may overflow on narrow screens.

1. Switch to the mobile view in the builder.
2. Select the element that is too wide.
3. In the **Styles** panel, change its width to a percentage (like 100%) instead of a fixed pixel value.
4. Check that the element now fits within the screen at all sizes.

### Always preview at every screen size

The builder's responsive preview is the best way to catch mobile issues before they go live.

1. Design your page on the desktop view first.
2. Switch to tablet view and adjust anything that looks off.
3. Switch to mobile view and make final adjustments.
4. Publish only after you are happy with how the page looks at every size.

> **Tip:** For the most accurate check, open your published site on an actual phone or tablet. The builder preview is very close, but testing on a real device gives you the full picture.

---

## Can't find a module or feature

You are looking for a feature -- like a blog, events calendar, or online store -- but it does not appear in your dashboard.

### Module not enabled

Many features in WebNesting are provided by modules that you need to turn on.

1. Open your site menu, open **Site Settings**, and select **Modules**.
2. Browse the list of available modules.
3. Find the one you need and select **Turn on**, then **Enable**.
4. Once enabled, the module's item will appear in your site menu, and its blocks will become available in the builder.
For more details, see [Modules and features](../dashboard/modules-and-features.md).

### Feature requires a different module

Some features are part of a specific module. For example, product listings require the Store module, and blog posts require the Article module.

1. If you are not sure which module provides the feature you need, browse the **Modules** section and read the description of each one.
2. Enable the module that matches the feature you are looking for.
3. The new feature will appear in your dashboard and builder after the module is activated.

---

## Custom domain not working

You have connected a custom domain to your site, but it is not loading properly.

### DNS changes are still propagating

When you update your domain's DNS records, the changes can take time to spread across the internet. This is completely normal.

1. After making DNS changes, wait up to 48 hours for full propagation.
2. During this time, your site may work on some networks but not others.
3. Be patient -- this is a one-time wait. Once DNS propagation is complete, your domain will work reliably.

### DNS records may be incorrect

If your domain is still not working after 48 hours, double-check that your DNS records are set up correctly.

1. Log in to your domain registrar (the company where you purchased your domain).
2. Open the **Domains** screen of your site. It lists the records to add.
3. Compare each record at your registrar with that list. The type, name and value must match exactly.
4. Save any corrections. Select **Check now** on the **Domains** screen, then allow time for the changes to take effect.

Step-by-step guides: [Connect a domain from another registrar](connect-a-domain-from-another-registrar.md), with a guide for GoDaddy, Namecheap, Cloudflare, Squarespace Domains, IONOS and Porkbun.

### SSL certificate is still being set up

After your DNS connects successfully, WebNesting automatically sets up an SSL certificate so your site loads securely. This process may take a few minutes.

1. Wait five to ten minutes after your DNS connects for the first time.
2. Refresh the page.
3. If you see a security warning, wait a bit longer and try again.

> **Tip:** If your SSL certificate has not appeared after an hour, contact our support team. There may be a DNS configuration that needs adjusting.

---

## Something cannot be deleted

When a delete does not work, the question stays open and says why. If the connection was lost, the item may be deleted already. It is safe to press **Delete** again.

1. Read the reason in the question.
2. Fix what it names, or wait a moment if the connection was lost.
3. Press **Delete** again, or choose **Cancel** to keep the item.

When you delete several items at once and some cannot be deleted, the question names them. The others are deleted.

If the question says that we could not find an item, somebody else may have deleted it, or you no longer have access to it. Reload the page to see if it is still in your list.

---

## Accidentally deleted something

We have all been there. Here is what you can do depending on the situation.

### Just happened in the builder

If you just deleted something and are still in the builder, undo it right away.

1. Press **Ctrl + Z** on Windows or **Cmd + Z** on Mac.
2. The deleted element will reappear.
3. You can press undo multiple times to go back several steps.

### Already saved or published

If you saved or published after deleting something and can no longer undo it:

1. If you deleted a page, article, event or other item, open its list in the site menu, select **Filters**, and set **Status** to **Trash**. Open the ⋮ menu on its row and choose **Restore**.
2. If it is not there, contact our support team as soon as possible (see [How to Contact Support](#how-to-contact-support) below).
3. Let us know your site URL and what was deleted.
4. We can check our backups and help you restore the content.

> **Tip:** Save your work frequently while you are building. The more often you save, the more checkpoints you create. This makes it much easier to recover if something goes wrong.

---

## "This Is Being Updated Right Now" message

We are restoring your site or workspace data from a backup, for example after you asked support to bring back deleted content. A restore takes a few minutes, and the message names the seconds left.

1. Wait the number of seconds the message names.
2. Save, send or reload the page again.

What you tried during the restore was not saved, so do it again after the wait. A link in one of your emails opens by itself when the wait ends. Emails and form entries sent to your site during the restore are kept, and they arrive after it ends.

---

## Builder loading slowly

The builder feels sluggish or takes a long time to load. Here is how to speed things up.

### Use a supported browser

The builder works best on the latest version of these browsers:

- **Google Chrome**
- **Mozilla Firefox**
- **Apple Safari**
- **Microsoft Edge**

If you are using an older browser or one not listed here, updating or switching may solve the problem.

### Optimize your images

Pages with many large images take longer to load in the builder.

1. Give WebNesting a few moments after an upload: it makes smaller copies of each picture, and the builder and your site then load the copy that fits the screen instead of the full file. A picture wider than 2560 pixels gains nothing, so there is no need to upload a 5000-pixel-wide photo.
2. Use compressed image formats like JPG or WebP for photographs.
3. Use PNG only when you need transparency.

For more on managing images, see [Files](../dashboard/media-library.md).

### Clear your browser cache

Old cached files can sometimes slow things down.

1. Clear your browser's cache and cookies.
2. Close the browser completely.
3. Reopen it and load the builder again.

### Check your internet connection

A slow or unstable internet connection will affect how quickly the builder responds.

1. Try loading other websites to see if they are also slow.
2. If your whole internet feels sluggish, try restarting your router or switching to a more stable connection.
3. If possible, use a wired connection instead of Wi-Fi for the most reliable experience.

> **Tip:** If the builder is still slow after trying all of the above, contact our support team. We can check if there is anything on our end that might be affecting performance.

---

## How to contact support

If you have tried the steps in this guide and are still stuck, our support team is here to help.

### What to include in your support request

When reaching out, the more information you provide, the faster we can help.

1. **Your site URL** -- so we can look at your specific site.
2. **A description of the issue** -- what is happening and what you expected to happen.
3. **Screenshots** -- a picture is worth a thousand words. Capture what you see on your screen.
4. **Steps you have already tried** -- let us know what you have done so far so we do not repeat the same troubleshooting.

### How to reach us

Select the **⋮** menu in the top bar, then **Talk to a Person**, or email support@webnesting.com. A person sends the first answer within one business day. See [Getting help](../account/getting-help.md) for the hours and what to write.

> **Tip:** The more details you include upfront, the fewer back-and-forth messages it takes to solve the problem. A screenshot and a brief description of what happened go a long way.

---

## Next steps

Now that you know how to handle the most common issues, here are some guides that can help you avoid problems in the first place:

- [Saving and publishing](../website-builder/saving-and-publishing.md): Understand the difference between saving and publishing so your changes always go live when you want them to.
- [Responsive design](../website-builder/responsive-design.md): Learn how to design for every screen size so your pages never look broken on mobile.
- [Files](../dashboard/media-library.md): Manage your images and files effectively to avoid broken images and slow load times.
- [Modules and features](../dashboard/modules-and-features.md): Explore all the features available for your site and learn how to enable them.
