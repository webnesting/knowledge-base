# Put a form on another website

**Last verified:** 2026-12-28 10:12am

You can show a form from your WebNesting site on any other website, such as your blog or a partner's page. The form keeps your site's look. Every answer arrives on the form's **Submissions** tab, the same as an answer sent on your own site.

## Before you start

- You need the **Forms** module on your site. See [Modules and features](modules-and-features.md#forms).
- The form must be published, and its **Status** must be **Active**. A draft does not show on another website. A **Paused** or **Closed** form shows a short message in place of its questions.
- You need a way to add HTML to the other website's page. Most site builders call this an "HTML", "Embed" or "Custom code" block.

## Steps

1. In your site menu, click **Forms**.
2. Open the form you want to share.
3. Click the **More actions** button (three dots) at the top right.
4. Click **Embed Externally**.
5. Under **How It Shows**, choose how the form appears:
   - **Inline** puts the form in the page.
   - **Popup** adds a button that opens the form over the page.
   - **Slide-In** adds a button that opens the form from the side of the page.
6. For **Popup** or **Slide-In**, check the words for the button in **Button Text**. The box starts with the words of the form's own opening button. You can type other words. The button on the other website takes only the words, not the look.
7. If your site has more than one language, choose the language of the form in **Form Language**. The codes and the direct link below then show your translated text.
8. Choose a code and click its **Copy** button. The code marked **Recommended** suits most websites.
   - For **Inline**, **HTML Embed (iframe)** works on any website. **JavaScript Embed** makes the form grow to fit, so it has no scroll bar of its own. Use it when the other website lets you add a script.
   - For **Popup** or **Slide-In**, **Popup Button (JavaScript)** or **Slide-In Button (JavaScript)** adds the button. If the other website does not allow a script, use **Link, Without JavaScript**. It is a link that opens the form in a new tab.
   - **Direct Link** opens the form on a page of its own, with your site's logo and name and the form's title. You can share it in an email or a post.
9. Paste the code into the other website's page, where you want the form.
10. Save or publish that page.

## Check it worked

1. Open the other website's page in your browser.
2. Fill in the form and send it.
3. On your site, open the form and click the **Submissions** tab.

The new answer is at the top. Its page is the address of the other website's page, so you can see where each answer came from.

## If something goes wrong

- **The dialog says "This form is not live yet."** Publish the form and set its **Status** to **Active**. The code then shows the form.
- **The page shows nothing where the form should be.** Check that the form is still published. Then check that you pasted the whole code.
- **The form has a scroll bar inside it.** The **HTML Embed (iframe)** code has a fixed height. Use the **JavaScript Embed** code, which grows to fit the form.
- **A visitor who sends the form leaves the other website.** The form's setting **How the Message Shows** is **On Another Page**, so visitors go to that page after they submit. That page opens in the whole browser tab, in place of the other website's page. To keep visitors on the other website, open the form's **Settings**, go to **After Sending** and pick another choice, such as **Under the Form**.
- **The message does not open in a popup or in the corner.** On another website, the popup and the small note show under the form. The visitor sees the message where the form is. To show only the message, pick **In Place of the Form** in the form's **Settings**, under **After Sending**.
- **The form shows in the wrong language.** Open **Embed Externally** again, choose the language in **Form Language** and copy the new code. A text that you did not translate shows in your site's main language.
- **The other website does not accept a script.** Use **HTML Embed (iframe)** for **Inline**, or **Link, Without JavaScript** for **Popup** and **Slide-In**.
