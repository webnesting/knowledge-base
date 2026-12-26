# Accessibility guide

**Last verified:** 2026-12-26 8:45am

Accessibility means making sure everyone can use your website, regardless of how they browse the web. Some visitors use screen readers, some navigate with a keyboard instead of a mouse, and some have difficulty seeing certain colors. This guide explains what accessibility is, why it matters, and how you can make your WebNesting site welcoming to all visitors.

---

## Check your page with Site Audit

The builder has a built-in **Site Audit** panel that checks the page you are working on and scores it in four categories: **Performance**, **Accessibility**, **Best Practices**, and **SEO**.

1. Open the page in the **Website Builder**.
2. Select the **Site Audit** icon in the column of icons on the right.
3. Select **Quick scan**. It tests the page as it is in the builder, including changes you have not saved.
4. Open **Accessibility** to see its findings. Each one points at the element it is about, so you can jump straight to the problem and fix it.

![The Site Audit panel beside the page, with the Quick scan button ringed](../images/website-builder/accessibility-audit-panel.png)

![The four scores after a quick scan, each 100, with one SEO note listed under them](../images/website-builder/accessibility-audit-results.png)

Select **Full report** for a slower test of your published page, the way a visitor loads it. The full report also saves your changes and checks your saved draft for text that is hard to read over a picture. It lists each one under Accessibility with the line "Checked saved draft at" and the time. Select a finding to jump to that text. If the check is busy, the report tells you how many minutes to wait. The rest of the report still shows. You have 10 full reports an hour, and each publish uses one.

Running the audit before you publish is the quickest way to catch issues while you can still do something about them, rather than discovering them later.

---

## What is accessibility and why does it matter?

Web accessibility means designing your website so that people with disabilities can use it effectively. This includes visitors who are blind or have low vision, people who are deaf or hard of hearing, people with motor disabilities who cannot use a mouse, and people with cognitive disabilities.

But accessibility does not only help people with disabilities. It makes your site easier to use for everyone -- older visitors, people on slow internet connections, and people browsing on small phone screens all benefit from a well-structured, accessible site.

Following these guidelines helps your site meet the Web Content Accessibility Guidelines (WCAG), the international standard for web accessibility.

There are also legal considerations. Many countries have laws requiring websites to be accessible, particularly for businesses and organizations that serve the public. Making your site accessible helps you meet these requirements.

You are responsible for your own site's accessibility, because you choose its words, pictures, colors and links. The tools in this guide help you find and fix problems.

Site Audit runs automatic checks, and automatic checks find only some problems. A score of 100 does not mean your site meets accessibility law. For a fuller check, try each page with only a keyboard and with a screen reader, or ask an accessibility specialist to test it.

> **Tip:** Think of accessibility as good design. The same practices that help a screen reader user also make your site clearer and easier to use for all your visitors.

---

## Adding alt text to images

Alt text (short for "alternative text") is a written description of an image. It serves two important purposes: screen readers read it aloud so visitors who cannot see the image know what it shows, and search engines use it to understand your images.

### How to add alt text

1. Open your page in the builder.
2. Click on the image you want to describe.
3. Find **Alt text** under **Picture details** in the image settings panel. It is where the cursor lands when you choose a picture.
4. Type a clear, brief description of what the image shows.
5. Save your changes.

A Gallery, a Lightbox gallery, a Logo strip and a Slideshow work the same way. Their **Picture details** (**Logo details** for a Logo strip) have an **Alt text** box for each picture. When you choose a picture, the cursor moves into its box.

An empty box uses the alt text of the picture's file in **Files**. The gray text in the box shows it.

For a detailed walkthrough of image settings, see **[Editing content](editing-content.md)**: the Working with Images section.

### When you choose a picture

When you choose a picture that has no alt text, **Files** asks for it. A short box shows under your files, above **Select**, with one line for each chosen picture that needs alt text.

- Type the alt text in the line. It saves when you press Enter or move on, and "Saved to this picture" shows under it.
- Tick **This image is decorative (no alt text needed)** for a picture that only adds looks (see below).
- You can skip it. **Select** adds the pictures either way.

**Files** asks once for each picture. If you skip a picture, it does not ask again. It asks again only if you later delete that picture's alt text. When you choose many pictures, the box shows up to three lines (fewer on a phone) and you scroll it for the rest.

### Finding pictures without alt text

In **Files**, choose **Missing Alt Text** in the file type list. It shows every picture in your files that has no alt text and is not marked decorative. Click a picture, type its alt text, then click the next one. The fixed picture leaves the list.

### Tips for writing good alt text

- **Describe what you see.** Write a short sentence or phrase that tells someone what the image shows. "A family sitting around a dinner table" is much better than "image1.jpg" or "photo."
- **Be specific but concise.** One or two sentences is usually enough. You do not need to describe every tiny detail.
- **Include important context.** If the image shows a product, mention the product name. If it shows a person, mention who they are if it is relevant.
- **Skip "image of" or "picture of."** Screen readers already announce that something is an image, so starting with "Image of..." is redundant.

### Decorative images

Some images are purely decorative -- they add visual interest but do not convey important information. For example, a swirling background pattern or a decorative border. For these, tick **This image is decorative (no alt text needed)** in the picture's details in **Files**, or in the box that asks when you choose it. Screen readers then skip the picture on every page that shows it, and **Missing Alt Text** no longer lists it.

To mark a picture decorative on one page only, select it in the builder and switch on **This picture is decorative** under **Picture details**. The picture keeps its alt text in **Files** and other pages still use it.

If the picture already has alt text, **Files** keeps it but does not use it while the box is ticked. If you type new alt text for a decorative picture, **Files** unticks the box for you.

---

## Using headings properly

Headings are not just a way to make text bigger. They create a structure for your page that helps all visitors understand how your content is organized. Screen readers use headings to let visitors jump between sections, much like a table of contents.

### Heading levels

Headings come in four levels, from Heading 1 (the largest and most important) to Heading 4 (the smallest). Here is how to use them:

- **Heading 1** -- The main title of the page. Use it once per page for the primary topic.
- **Heading 2** -- Major sections of the page. Use these to divide your content into big topics.
- **Heading 3** -- Subsections within a Heading 2 section. Use these for smaller topics within a larger section.
- **Heading 4** -- A further subsection, if needed. Most pages will not need to go beyond Heading 3.

### How to set heading levels

1. Click into a text block on your page.
2. Select the text you want to turn into a heading.
3. Open the **Block** dropdown in the text toolbar.
4. Choose the heading level you want (Heading 1, Heading 2, and so on).

For a full guide to the text toolbar, see **[Editing content](editing-content.md)**: the Block Type section.

### Common mistakes to avoid

- **Do not skip levels.** Going from Heading 1 directly to Heading 4 confuses the structure. Go in order: Heading 1, then Heading 2, then Heading 3.
- **Do not use headings just for visual size.** If you want text to look bigger but it is not actually a section title, use the font size controls instead of making it a heading. Headings should reflect the structure of your content, not just its appearance.

> **Tip:** Think of headings like an outline. If someone read only your headings, they should get a clear picture of what your page covers and how it is organized.

---

## Color contrast

Color contrast is the difference in brightness between your text and its background. When contrast is low -- like light gray text on a white background -- many visitors will struggle to read it, including people with low vision and people with color blindness.

### Why contrast matters

About one in twelve men and one in two hundred women have some form of color blindness. Many more people have low vision, especially older visitors. Even visitors with perfect eyesight will find low-contrast text harder to read in bright sunlight or on a dim screen.

### Best practices for readable colors

- **Dark text on light backgrounds** works well in most situations. Black or dark gray text on a white or light background is the easiest to read.
- **Light text on dark backgrounds** also works well, as long as the contrast is strong. White text on a dark blue or black background is clear and readable.
- **Avoid light text on light backgrounds** or dark text on dark backgrounds. These combinations are hard to read for everyone.
- **Be careful with color alone.** Do not use color as the only way to communicate something. For example, if you highlight required form fields in red, also add a text label like "required."

### Checking your colors

Use the responsive preview in the builder to view your site on different screen sizes and at different zoom levels. This can help you spot areas where text might be hard to read.

For details on changing colors and backgrounds, see **[Styling elements](styling-elements.md)**.

> **Tip:** When choosing colors for your site, try squinting at the screen. If you cannot read the text while squinting, the contrast may be too low for some of your visitors.

---

## Writing descriptive link text

Links are how visitors move between pages on your site and out to other websites. The text you use for a link matters more than you might think.

### Why link text matters

Screen readers can pull up a list of all the links on a page so visitors can jump directly to the one they need. If every link says "click here" or "read more," that list becomes useless -- the visitor has no idea where each link goes.

### Good vs. poor link text

- **Poor:** "Click here to see our services."
- **Good:** "View our full list of **services**."
- **Poor:** "Read more."
- **Good:** "Read our **guide to choosing the right plan**."

The key is that the link text itself should make sense even if you read it on its own, without the surrounding sentence.

### Tips for better links

- Make the link text describe where the link goes. "Download the pricing guide" is clear and helpful.
- Keep link text concise. A few words is ideal. Linking an entire paragraph makes it hard to tell what is clickable.
- Avoid generic phrases like "click here," "learn more," or "read more" on their own. Add enough context so the destination is clear.

---

## Keyboard navigation

Not every visitor uses a mouse. Some people navigate websites entirely with their keyboard, using the Tab key to move between interactive elements like links, buttons, and form fields. This includes people with motor disabilities, power users, and visitors who prefer keyboard shortcuts.

### What your site does for you

- **Skip link.** On every page, the first press of Tab shows a **Skip to main content** link. Keyboard visitors use it to go past the menu to the page's content.
- **Current page.** Your menus mark the page a visitor is on with a line under its name, and they tell screen readers which page it is.

### What you can do

- **Use proper components.** When you add a button from the component palette, it is automatically reachable by keyboard. The same goes for links created in the text toolbar. These built-in components are designed to work with keyboard navigation.
- **Avoid using styled text as a fake button.** If something looks like a button but is really just bold, colored text, keyboard users will not be able to reach it or click it. Always use a real Button component for clickable actions.
- **Pop-ups stay out of the way until you open them.** When a pop-up window is closed, the Tab key skips every link and button inside it. When it opens, the keyboard moves into it, and when it closes, the keyboard returns to the button that opened it. Its close button is a real button: a visitor can reach it with Tab and press Enter to close the pop-up, and a screen reader says "Close".
- **Test it yourself.** Open your published site in a browser and try pressing the Tab key repeatedly. You should be able to reach every link, button, and form field on the page. If you cannot, something may need to be adjusted.

> **Tip:** When you press Tab and move to an element, you should see a visible outline or highlight around it. This is called a focus indicator, and it shows keyboard users where they are on the page. Every built-in theme draws one in its primary color.

---

## Labels for screen readers (advanced)

Most blocks need nothing extra. When a block needs a label that only screen readers hear, use an **Element** block (see [Adding components](adding-components.md#layout)):

1. Add an **Element** from the Add panel and put your blocks inside it.
2. In its settings, pick the right **Element type**, for example **Navigation** for a group of links or **Quote** for a quotation.
3. Under **Custom attributes**, click **Add attribute**, then type a name such as `aria-label` and the words a screen reader should say.

The settings panel warns you about two common mistakes, and still saves your work:

- An `aria-labelledby` or `aria-describedby` that names an id no block on the page has. A screen reader then skips that label or description.
- A **Link** (or an element with `role` set to `button` or `link`) that has no text and no `aria-label`. A screen reader then says nothing for it.

---

## Motion and reduced motion

Some visitors feel dizzy or sick when parts of a page move as they scroll. Phones and computers have a setting for this, often called **Reduce motion**. Your site follows it for every visitor who turns it on, even while your page is already open:

- **Scrolling effects** (parallax) stop following the scroll and show their finished position.
- **Fade-ins** show at once, and never hide again.
- **Counters** show their final number instead of counting up.
- **Slideshows** stop changing slides on their own. Visitors can still use the arrows.

You don't need to turn anything on. To see what these visitors see, turn on **Reduce motion** on your own device (on a Mac: **System Settings → Accessibility → Display**; on Windows: **Settings → Accessibility → Visual effects → Animation effects** off; on an iPhone: **Settings → Accessibility → Motion**), then open your published site.

Every other visitor needs a way to stop motion that keeps going. Your site gives each loop and scrolling strip a pause button by default. You can pick one pause button for the whole page, or let a loop stop by itself after 5 seconds. The **Accessibility** score in **Site audit** checks for motion a visitor cannot stop. See [Choose How Visitors Stop Motion](animations-and-interactions.md#choose-how-visitors-stop-motion).

---

## Form accessibility

If your site includes forms, make sure every form field has a visible label. Placeholder text alone is not enough, as it disappears when visitors start typing. A visible label above or beside each field ensures that all visitors -- including those using screen readers -- can understand what information is being requested.

---

## Your accessibility statement

You can tell visitors how accessible your site is, and how to ask for help. Write it in **Site Settings**, **Legal**, **Policies**, in the **Accessibility statement** box. Then show it on a page with the **Legal text** component. See **[Add your terms and privacy policy](add-your-terms-and-privacy-policy.md#write-an-accessibility-statement)**.

WebNesting does not write, check or certify your statement. Some laws require one. Ask a lawyer which rules apply to you.

---

## Quick accessibility checklist

Use this checklist to review your site before publishing. It covers the most impactful things you can do to make your site accessible.

- Every image has descriptive alt text, or is marked decorative (**Missing Alt Text** in **Files** shows the ones left)
- Headings are used in proper order (Heading 1, then Heading 2, then Heading 3) without skipping levels
- Text has strong contrast against its background (dark on light or light on dark)
- All links have descriptive text that makes sense on its own
- Interactive elements (buttons, links, form fields) are reachable using the Tab key
- Color is not the only way information is communicated
- Your site is readable and usable on all screen sizes, including phones
- Page titles are clear and descriptive

Going through this checklist each time you publish an update will help you catch common issues before your visitors encounter them.

---

## Next steps

- **[Editing content](editing-content.md)**: Learn how to add alt text to images and set heading levels
- **[Styling elements](styling-elements.md)**: Adjust colors and contrast for better readability
- **[Responsive design](responsive-design.md)**: Ensure your site is usable on every screen size
- **[Site settings](../dashboard/site-settings.md)**: Configure SEO settings that overlap with accessibility best practices
