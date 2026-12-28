# Products and e-commerce

**Last verified:** 2026-12-27 9:30pm

The E-Commerce module turns your WebNesting website into an online store. You can list products, manage orders, and give your customers a place to browse them, all from the same dashboard you use to manage the rest of your site.

---

## What the E-Commerce module includes

When you enable E-Commerce, you get three connected tools:

- **Products**: Create product listings with titles, descriptions, prices, images, and inventory tracking. A product can come in variants, such as sizes and colors.
- **Orders**: Record and manage your orders.
- **Store Settings**: Set your store's name, currency, tax and order numbers in one place.

The **Add** panel in the builder also gets two blocks: **Product List** and **Product Detail**.

The cart and the checkout are not open yet. They open when you can connect a payment provider to your website. See [Taking payments](#taking-payments).

---

## How to enable E-Commerce

Before you can start selling, you need to turn on the E-Commerce module.

1. Log in to your WebNesting dashboard.
2. In the site menu, open **Site Settings** and click **Modules**.
3. Pick **Store** in the module list.
4. Select **Review Changes**.
5. Check the price in the window, then confirm. The module activates right away.

Once enabled, **Store** appears in your site menu, below **Pages**, with links to **Products**, **Orders** and **Store Settings**.

> **Good to know:** Visitors can see your products, but they cannot order or pay on your site yet. To take payments, your website needs a connected payment provider, and you cannot connect one yet. See [Taking payments](#taking-payments) for what you can do now.

The Store module takes **4 module slots** in the site's plan. Each paid Websites plan includes slots: 2 on Starter, 5 on Growth, 10 on Pro and 15 on Business. An extra slot costs $8 a month. Every site has unlimited pages, so product pages never cost extra. See [Module slots and feature add-ons](../account/usage-and-billing.md#module-slots-and-feature-add-ons).

---

## Store settings

Your store has one page of settings. It is there as soon as the module is on.

1. In the site menu, open **Store**, then select **Store Settings**.
2. Change what you need.
3. Select **Publish Changes** to use the new settings.

- **Store Name**: the name on order emails and receipts. Leave it empty to use the name of your site.
- **Store Status**: **Open** or **Closed**. Visitors can see your products in both states, but they can order only while the store is open. This starts to matter when the checkout opens.
- **Currency**: the currency of your prices, on every page of your store. Your prices keep their numbers when you change it. They are not converted.
- **Prices Include Tax**: pick **Yes** when the prices you type already include tax.
- **Order Number Prefix**: what stands before each order number. With `#`, your first order is #1001.
- **Checkout Without an Account**: pick **No** when shoppers must sign in before they can order. It is used when the checkout opens.
- **Weight Unit**: the unit for a product that names no unit of its own.

> **Warning:** Some currencies have no cents, such as the Japanese yen. In such a currency, use whole prices. Nobody can buy a product with a price such as 10.50 yen.

---

## Managing products

Products are the items you are selling. Each product gets its own listing with all the details your customers need.

### Creating a new product

1. In the site menu, open **Store**, then select **Products**.
2. Select **+ New Product** at the top of the page.
3. The editor opens with three tabs: **Product**, **Page** and **Content**. Fill in the product details on the **Product** tab.
4. To give the product its own page on your site, open the **Page** tab and turn on **Give this record its own page**. Fill in the page fields it shows. If you switch the page off later, you can switch it on again: it comes back with its address and design.
5. Select **Create & Publish** to show the product on your site, or **Create Draft** to keep it private for now.

![The product editor with pricing, stock, and image options](../images/content-modules/product-editor.png)

Here is what each field is for:

**Title** (required)
The name of your product. This is what customers will see. For example, "Handmade Ceramic Mug" or "Premium Yoga Mat."

**Description**
A detailed description of the product. Tell your customers what it is, what makes it special, what it is made of, dimensions, and any other relevant details. Use the text editor to format your description with headings, bullet points, and bold text.

**Price** (required)
The selling price of the product. Enter the amount in your currency. For example, enter `29.99` for a product that costs $29.99.

**SKU**
A unique product code for your own reference. SKU stands for "Stock Keeping Unit." This is optional but helpful if you have many products or need to track inventory in another system. For example, "MUG-BLUE-001."

**Inventory**
The number of items you have in stock. Leave it empty to not count the stock: the product then never runs out. A product with variants counts the stock of each variant instead. See [Stock](#stock).

**Image**
A photo of your product. This is what customers see when browsing your store.

1. Find **Image** on the **Product** tab.
2. Click **Add Image** to open the media picker.
3. Choose an image from **Files**, or upload a new one.

> **Tip:** Use clear, well-lit product photos. Show the product from its best angle. If possible, include multiple photos showing different views or the product in use.

**Compare-at Price**
The price before a sale. Your pages show it crossed out beside the price. Leave it empty when there is no sale.

**Details**

**Product Type**, **Vendor** and **Tags** help you sort your products. Separate tags with a comma. **Weight** is what a parcel with the product weighs. **Status** says whether the product is **For sale**, **Not ready** or **No longer sold**. Only a product that is **For sale** can be bought and shows in your product lists. The page of any other product says that it is not for sale. To take that page off your site too, use **Unpublish**.

### Options and variants

Use options when one product comes in different versions, such as a shirt in sizes and colors.

1. Open the product.
2. Under **Options**, add an option and name it, for example "Size".
3. Add its **Choices**, for example "Small" and "Large".
4. Add a second option if you need one, for example "Color" with "Red" and "Blue".
5. Save the product.

Saving makes one variant for each combination. Two sizes and two colors make four variants, such as "Small / Red". Each one starts at the product's price. Open the product again to give a variant its own price, SKU, image, weight and stock.

- **You do not sell a combination?** Delete that variant. It stays away when you save again.
- **You remove a choice?** Its variants go too.
- **You add a new option later?** Your variants keep their prices and stock, and get the first choice of the new option.
- **Stock:** turn on **Count the Stock** and fill in **In Stock**. **Sell When Out of Stock** keeps a variant for sale at 0.
- **Cost per Item:** what you pay for it. Only you and your team see it.

A product can have up to 100 variants.

On the product's page, shoppers pick from your options. The price, the stock and the picture change with the choice. A list shows the lowest price, such as "From $20.00".

### Stock

Your store counts the stock of a product when you fill in **Inventory**, or of a variant when **Count the Stock** is on.

Shoppers see one of these on the product's page:

- **In stock**: 10 or more are left.
- **Only 3 left**: fewer than 10 are left.
- **Out of stock**: nothing is left.
- **Backorder**: nothing is left, but **Sell When Out of Stock** is on.

The **Products** list has a **Stock** column with how many are left. For a product with variants, it counts all of them together. **Some sold out** means that only variants without a counted stock are left.

An order you add yourself does not lower the stock, so change the stock of the product then. When shoppers can pay on your site, a paid order lowers it by itself.

You can change the stock while your store sells. If something is sold while you have the product open, your change counts on what is left. For example, you open a product with 10 in stock and change it to 15. Before you save, 3 are sold. After you save, the stock is 12.

The [activity log](../dashboard/activity-logs.md) shows who changed the stock by hand, with the old and the new number.

While [content approval](content-approval.md) is on, a change of the stock by a team member waits for a site admin. Sales go on as usual.

### Editing a product

1. In the site menu, open **Store**, then select **Products**.
2. Find the product you want to update in the list.
3. Click on the product to open it in the editor.
4. Make your changes: update the price, description, images, or any other field.
5. Select **Save Changes** to keep your changes as a draft, or **Publish Changes** to put them on your live website.

### Organizing products

Your products appear in a list in your dashboard. You can browse through them and narrow the list to find what you need.

1. In the site menu, open **Store**, then select **Products**.
2. Select **Filters** at the top right and set **Status** to **Published**, **Draft** or **Trash**.
3. Scroll through the list to browse all your products. The **Search** bar at the top of the dashboard also finds a product by name.

![The Products list with five published products](../images/content-modules/products-list.png)

### Product status (draft vs. published)

Like other content in WebNesting, products can be saved as drafts or published.

- **Draft**: The product is saved in your dashboard but not visible to customers on your website.
- **Published**: The product is live on your site and customers can see it.

Use drafts when you are still working on a product listing. When it is ready, open the product and select **Publish**, or choose **Publish** from the ⋮ menu on its row in the list. **Unpublish** in the same menu takes it offline again.

> **Tip:** Before publishing a product, double-check that the price is correct, the description is complete, and the images look good. First impressions matter when selling online.

---

## Managing orders

You can view and manage your orders from your dashboard, and add an order yourself with **+ New Order**.

### Viewing incoming orders

1. In the site menu, open **Store**, then select **Orders**.
2. You will see a list of your orders.
3. Click an order to open it.

![The Orders list with one order](../images/content-modules/store-orders-list.png)

### Order details

Click any order in the list to see it. Your store gives each order its own number, such as **#1001**, when it is first saved. You choose what stands before the number in **Store Settings**, under **Order Number Prefix**.

The form holds the fields of the order:

- **Status**, **Payment** and **Fulfillment**: where the order stands (see below).
- **Contact**, **Email**, **First Name**, **Last Name** and **Phone**: who placed the order.
- **Subtotal**, **Discount**, **Shipping**, **Tax** and **Total**: what the order costs. The parts must add up to the total.
- **Currency** and **Refunded**: the currency of the amounts, and how much went back to the customer.
- **Notes** and **Tags**: what your team wants to remember. Customers do not see them.

Beside the form of a published order you see:

- **Items**: what the customer bought, at the price of that day.
- **Refunds**: each refund, with its amount and where it stands. You see this after the first refund.
- **Shopper**: the name, email, phone, shipping address and billing address. An address stays as it was when the order was placed.
- **Timeline**: what happened with the order, newest first.

The orders list shows each order's Status, Payment, Fulfillment, Email, Total and Refunded amount.

### Where an order stands

Three fields say where an order is. Each one changes without the others.

**Status** is the order itself:

- **Open**: You are still working on it. A new order starts here.
- **Archived**: You are done with it.
- **Canceled**: The order does not go ahead. Canceling an order does not refund it.

**Payment** is the money:

- **Not paid yet**: No money arrived.
- **Authorized**: The payment is approved, but not taken yet.
- **Paid**: You have the money.
- **Partly refunded** or **Refunded**: Some or all of the money went back.
- **Voided**: The payment was called off before it was taken.

**Fulfillment** is the goods:

- **Not fulfilled yet**: Nothing went out.
- **Partly fulfilled**: Some items went out.
- **Fulfilled**: The customer has everything they bought.

### Updating an order

1. Click the order to open it.
2. Choose the new **Status**, **Payment** or **Fulfillment**.
3. Save and publish your changes.

Each change gets a line on the timeline.

When a customer pays online, **Payment** changes by itself. Change it by hand only for an order you were paid for in another way.

> **Tip:** Check your orders regularly so none are left waiting. Getting back to customers quickly builds trust and keeps them coming back.

### Adding a note

1. Open the order and find the **Timeline**.
2. Type your note in **Add a note**.
3. Select **Add Note**.

Only your team sees it.

### Refunding an order

You can refund an order that a customer paid through the payment provider connected to your site. You need this once your website can take payments. See [Taking payments](#taking-payments).

1. Open the order and find **Items**.
2. Select **Refund**.
3. Enter the amount. You can refund all that is left, or a part of it.
4. Add a reason if you like. Your team sees it on the timeline.
5. Did the items come back to you? Turn on **Put the items back in stock** and enter how many of each.
6. Select **Refund** to confirm.

The money goes back the way the customer paid. You cannot undo a refund. The stock goes up when your payment provider confirms the refund.

The timeline says it when a refund does not go through. No money went back then, and you can try again.

An order that was paid in another way cannot be refunded here. Give the money back the way you received it. Then set **Payment** to match.

### How long an order keeps a name

A paid order is part of your books. It keeps the buyer's name, email, phone and address for 10 years after the end of the year of the sale. Then WebNesting clears them. The items, amounts, tax and dates stay. For example, an order from March 2027 loses the name on January 1, 2038.

Your country decides how long you must keep these details. Ask your accountant.

> **Warning:** A cleared name does not come back. When you choose a shorter time, older orders lose their names the next night.

1. Go to **Site Settings**, open **Your site**, and select **Site Configuration**.
2. Under **Paid Orders**, choose the years in **Keep names on paid orders for**. You can choose 3 to 12 years.
3. Save.

Is there an audit or a dispute? Turn on **Pause clearing** in the same place. No order loses its name while it is on. Turn it off when the case is closed.

Good to know:

- This counts for store orders and [event tickets](sell-tickets.md), on the main site and its micro sites.
- The years start at the latest of the payment, the delivery or the event, and the last refund.
- A paid order loses its name when its years are over, also when nobody marked it as **Fulfilled**.
- An order with a monthly payment that still runs keeps its name.
- A free order, or one that nobody paid, loses the name after 2 years.
- When you [erase a contact](../dashboard/contacts-management.md#erasing-a-contact-for-good), their paid orders keep the name and address until this time is over. The email address, phone number and notes go at once, so send open orders first. The same happens to orders placed without an account, when they have the same email address. The order says so at the top.

### What to say in your privacy policy

You can paste this in your [privacy policy](../website-builder/add-your-terms-and-privacy-policy.md). Change the number if you chose other years. Ask a lawyer if you are not sure.

> When you buy from us, we keep your name, contact details, address and order to deliver it and for our books. We keep the name and address on paid orders for 10 years after the end of the year of the sale, because tax law asks for it. If you start a checkout and do not pay, we delete your details after 30 days.

Do you have a list of cookies? Add this line when your cart is open:

> **wn_cart**: remembers what is in your cart. Set when you add a product. Lasts 30 days after you last change the cart.

### Communicating with customers

Good communication keeps customers happy and reduces support requests:

- **Confirm receipt**: Your store sends no email about an order by itself. Send the customer a message that you have it.
- **Provide updates**: Let customers know when their order goes out, including any tracking information.
- **Handle issues promptly**: If there is a problem with an order (out of stock, shipping delay), reach out to the customer right away rather than waiting.

> **Tip:** A quick, friendly message goes a long way. Customers appreciate knowing that a real person is handling their order.

---

## Taking payments

Your website needs a connected payment provider before shoppers can pay. **You cannot connect one yet.** Until you can, the cart and the checkout are not open:

- Your product pages and product lists have no **Add to Cart** and no **Buy Now** button.
- The header's **Settings** have no **Cart icon** switch.
- The **Add** panel does not have the **Cart Icon**, **Checkout Button** and **My Orders** blocks.

All of these come when you can connect a payment provider.

Do you want no orders then? Set **Store Status** to **Closed** in **Store Settings**. Your products still show, and a shopper who tries to buy one reads that the store is closed.

When a shopper pays, the money will go to your own account with the provider. WebNesting takes 1% of the payment, and your provider takes its own fee too.

**Shoppers in the EU or the UK.** Buyers there have more rights, such as 14 days to change their mind. WebNesting does not do all of this for you yet. Check the rules before you sell there.

Until your website can take payments, record each sale yourself as an order in **Orders**, and collect payment the way you do now, for example by invoice or in person.

---

## How shoppers buy

> **Good to know:** This part is not open yet. It opens when you can connect a payment provider to your website. See [Taking payments](#taking-payments).

This is what a shopper will see from the product to the order.

1. On a product's page, they pick their options and the quantity.
2. **Add to Cart** puts it in their cart. **Buy Now** goes straight to the checkout with only that product.
3. The cart icon opens the cart from the side. There they change how many, remove a product, or select **View Cart** or **Checkout**.
4. At the checkout, they fill in their details, and their address when something is sent to them.
5. They pay on the page of your payment provider.
6. They come back to a page that thanks them and shows the order number. The order is in **Orders**.

Good to know:

- When a shopper does not pay, the details they typed are deleted 30 days after their last change. The checkout says so.
- A guest's cart stays for 30 days after the last change. The cart of a signed-in shopper stays longer.
- While a shopper pays, the items are held for them for up to 40 minutes.
- The checkout reads your prices and stock again. When something changed, the shopper sees it before they pay.
- The checkout adds no shipping cost and no tax yet. The shopper pays the prices of the products.
- A shopper can pay for the same cart two times, for example in two browser tabs. You then get two orders. The timeline of the second one says so, so you can refund it.

### Add a cart icon

**In a standard header:** open the header's **Settings** in the builder and turn on **Cart icon**.

**In a header you made yourself, or on a page:** drag in the **Cart Icon** block from the **Site modules** group of the **Add** panel.

The icon shows how many items are in the cart.

### Add a checkout button

Drag in the **Checkout Button** block where you want it. It opens the checkout with what is in the shopper's cart.

### Show shoppers their orders

The **My Orders** block shows signed-in shoppers their own orders, with the items, the total and the status. Turn on **Accounts** for your site first, because shoppers must sign in to see it. The block fits well on the page with your account blocks.

---

## Displaying products on your site

To show your products to visitors, you add product components to your pages using the builder.

### Adding a product list to a page

A Product List shows a collection of your products, perfect for a "Shop" or "Products" page.

1. Open the page where you want to display products in the **Website Builder**.
2. Open the **Add** panel.
3. Look for **Product List** in the **Site modules** group.

![The Add panel with the Product List and Product Detail components under Site modules](../images/content-modules/products-add-product-list.png)

4. Drag the Product List component onto your page.
5. The component will automatically display your published products.
6. Save your page.

Visitors will see your products laid out in a browsable format with titles, images, and key details.

### Adding a product detail to a page

A Product Detail component shows all the information for a single product. This is used on individual product pages, the pages that open when a customer clicks on a product from the list.

1. Open the product's individual page in the **Website Builder**.
2. Open the **Add** panel.
3. Look for **Product Detail** in the **Site modules** group.
4. Drag the Product Detail component onto the page.
5. The component will display the full product title, description, price, and images.
6. Save your page.

> **Tip:** Your product list and product detail pages work together. The list gives customers an overview of what you sell, and each product links to its own detail page with the full information.

### How Google sees a product page

Each product's own page tells Google the product's name, description, photos, SKU and price in your store's currency. It also says whether the product is in stock. A product with variants tells the price and the stock of each one. Google may then show the price and stock under your page in search results. Google decides whether and when to show them.

- **Inventory** left empty counts as in stock.
- A variant that you sell when it is out of stock shows as a backorder.
- A product that is not **For sale** shows as out of stock.
- **Inventory** at 0 shows as out of stock. When a sale takes the last one, the page says so on its next load.

---

## Tips for running an online store

### Write detailed product descriptions

Do not just list the basics. Tell customers why they should buy your product. What problem does it solve? What makes it different? Include dimensions, materials, care instructions, and anything else that helps customers make a decision.

### Use high-quality product photos

Photos are the most important part of selling online. Customers cannot touch or try your products, so your images need to do the selling. Use clear, well-lit photos with a clean background. Show the product from multiple angles if possible.

### Price clearly

Make sure your prices are accurate and easy to understand. If there are additional costs (like shipping), mention them in the product description so customers know the full price before they order.

### Keep inventory up to date

If you track inventory, update it regularly. There is nothing more frustrating for a customer than ordering something that turns out to be out of stock.

### Respond to orders quickly

When an order comes in, process it as soon as you can. Fast fulfillment leads to happy customers, positive reviews, and repeat business.

### Organize your products

If you have many products, organize them with clear titles and descriptions so customers can find what they are looking for. Use the search feature in your dashboard to quickly locate specific products when you need to make updates.

### Test the customer experience

After setting up your store, visit your own website as if you were a customer. Browse the product list, click into a product detail page and check that the price and photos look right. Make sure everything looks right and works smoothly.

> **Tip:** Start with a small number of products and add more over time. It is better to have a few well-crafted product listings than many incomplete ones. You can always expand your catalog as you get comfortable with the tools.
