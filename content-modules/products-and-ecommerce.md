# Products and e-commerce

**Last verified:** 2026-12-23 1:20am

The E-Commerce module turns your WebNesting website into an online store. You can list products, manage orders, and give your customers a place to browse and buy -- all from the same dashboard you use to manage the rest of your site.

---

## What the E-Commerce module includes

When you enable E-Commerce, you get two connected tools:

- **Products** -- Create product listings with titles, descriptions, prices, images, and inventory tracking.
- **Orders** -- Record and manage your orders.

The **Add** panel in the builder also gets **Product List** and **Product Detail** blocks, so you can show your products on your site.

---

## How to enable E-Commerce

Before you can start selling, you need to turn on the E-Commerce module.

1. Log in to your WebNesting dashboard.
2. In the site menu, open **Site Settings** and click **Modules**.
3. Find **Store** in the list of available modules and click **Turn on**.
4. A window shows what it costs before anything happens.
5. Click **Enable** to confirm. The module activates right away.

Once enabled, **Store** appears in your site menu, below **Pages**, with links to **Products** and **Orders**.

> **Tip:** Online checkout on product pages is not available yet, so visitors cannot pay through your site today. See "Taking Payments" below for what you can do now.

The Store module takes **4 module slots** in the site's plan. Each paid Websites plan includes slots: 2 on Starter, 5 on Growth, 10 on Pro and 15 on Business. An extra slot costs $8 a month. Every site has unlimited pages, so product pages never cost extra. See [Module slots and feature add-ons](../account/usage-and-billing.md#module-slots-and-feature-add-ons).

---

## Managing products

Products are the items you are selling. Each product gets its own listing with all the details your customers need.

### Creating a new product

1. In the site menu, open **Store**, then select **Products**.
2. Select **+ New Product** at the top of the page.
3. The editor opens with three tabs: **Product**, **Page** and **Content**. Fill in the product details on the **Product** tab.
4. To give the product its own page on your site, open the **Page** tab and turn on **Give this record its own page**. Fill in the page fields it shows.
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
The number of items you have in stock. This is optional but useful for tracking how many units are available.

**Stripe Product ID** and **Stripe Price ID**
Optional text fields for the matching IDs from your Stripe account. Leave them empty unless you already use Stripe.

**Image**
A photo of your product. This is what customers see when browsing your store.

1. Find **Image** on the **Product** tab.
2. Click **Add Image** to open the media picker.
3. Choose an image from **Files**, or upload a new one.

> **Tip:** Use clear, well-lit product photos. Show the product from its best angle. If possible, include multiple photos showing different views or the product in use.

### Editing a product

1. In the site menu, open **Store**, then select **Products**.
2. Find the product you want to update in the list.
3. Click on the product to open it in the editor.
4. Make your changes -- update the price, description, images, or any other field.
5. Select **Save Changes** to keep your changes as a draft, or **Publish Changes** to put them on your live website.

### Organizing products

Your products appear in a list in your dashboard. You can browse through them and narrow the list to find what you need.

1. In the site menu, open **Store**, then select **Products**.
2. Select **Filters** at the top right and set **Status** to **Published**, **Draft** or **Trash**.
3. Scroll through the list to browse all your products. The **Search** bar at the top of the dashboard also finds a product by name.

![The Products list with five published products](../images/content-modules/products-list.png)

### Product status (draft vs. published)

Like other content in WebNesting, products can be saved as drafts or published.

- **Draft** -- The product is saved in your dashboard but not visible to customers on your website.
- **Published** -- The product is live on your site and customers can see it.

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

![The New Order form with Status set to Processing and Payment Status set to Paid](../images/content-modules/store-order-editor.png)

Click on any order in the list to see its full details:

- **Title**: a reference name or number for the order.
- **Email**: the customer's email address.
- **Subtotal**, **Tax** and **Total**: the amounts for the order.
- **Currency**: the currency of the amounts.
- **Status**: the current state of the order (see below).
- **Payment Status**: whether the order is **Unpaid**, **Pending**, **Paid**, **Failed**, **Partly refunded** or **Refunded**.
- **Refunded**: how much of the payment went back to the customer.

The orders list shows each order's Total, Status, Payment Status and Refunded amount.

Once online checkout is available (see "Taking Payments" below), Stripe changes the Payment Status by itself. The order reads **Paid** when the money arrives, which for a bank transfer can be a few days later. If you refund part of the payment in Stripe, the order reads **Partly refunded** and the **Refunded** field shows the amount. It reads **Refunded** after you refund the whole payment.

### Order status tracking

Each order has a status that tells you where it is in the fulfillment process. A new order starts as **Pending**. These are the choices:

- **Pending** -- The order is recorded, but you have not started working on it yet.
- **Processing** -- You are preparing the order (packing, labeling, etc.).
- **Completed** -- The order has gone to the customer and everything is finalized.
- **Cancelled** -- The order was cancelled before it was fulfilled.
- **Refunded** -- The customer got their money back.

### Updating order status

As you work through each order, update its status to keep things organized and to communicate progress:

1. Click on the order to open its details.
2. Find the **Status** field.
3. Select the new status from the dropdown.
4. Save your changes.

Work through statuses in order: move from Pending to Processing when you start preparing the order, and then to Completed when everything is done. Use the **Payment Status** field the same way to record whether the customer has paid.

> **Tip:** Check your orders regularly so none are left waiting. Getting back to customers quickly builds trust and keeps them coming back.

### Payment information

Each order has a **Payment Status** field. You set it yourself, because your site does not collect payments yet (see "Taking Payments" below).

> **Tip:** Keep your own record of refunds and payment disputes in your payment service, and set the order's **Status** and **Payment Status** to match.

### Communicating with customers

Good communication keeps customers happy and reduces support requests:

- **Confirm receipt** -- When you record a new order, consider sending the customer an acknowledgment.
- **Provide updates** -- Let customers know when their order goes out, including any tracking information.
- **Handle issues promptly** -- If there is a problem with an order (out of stock, shipping delay), reach out to the customer right away rather than waiting.

> **Tip:** A quick, friendly message goes a long way. Customers appreciate knowing that a real person is handling their order.

---

## Taking payments

Product pages do not show a purchase button yet, and the dashboard has no place to enter payment keys. Visitors cannot pay through your site today.

Until online checkout is available, record each sale yourself as an order in **Orders**, and collect payment the way you do now, for example by invoice or in person.

---

## Displaying products on your site

To show your products to visitors, you add product components to your pages using the builder.

### Adding a product list to a page

A Product List shows a collection of your products -- perfect for a "Shop" or "Products" page.

1. Open the page where you want to display products in the **Website Builder**.
2. Open the **Add** panel.
3. Look for **Product List** in the **Site modules** group.

![The Add panel with the Product List and Product Detail components under Site modules](../images/content-modules/products-add-product-list.png)

4. Drag the Product List component onto your page.
5. The component will automatically display your published products.
6. Save your page.

Visitors will see your products laid out in a browsable format with titles, images, and key details.

### Adding a product detail to a page

A Product Detail component shows all the information for a single product. This is used on individual product pages -- the pages that open when a customer clicks on a product from the list.

1. Open the product's individual page in the **Website Builder**.
2. Open the **Add** panel.
3. Look for **Product Detail** in the **Site modules** group.
4. Drag the Product Detail component onto the page.
5. The component will display the full product title, description, price, and images.
6. Save your page.

> **Tip:** Your product list and product detail pages work together. The list gives customers an overview of what you sell, and each product links to its own detail page with the full information.

### How Google sees a product page

Each product's own page tells Google the product's name, description, photos, SKU and price in US dollars. It also says whether the product is in stock. Google may then show the price and stock under your page in search results. Google decides whether and when to show them.

- **Inventory** left empty counts as in stock.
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
