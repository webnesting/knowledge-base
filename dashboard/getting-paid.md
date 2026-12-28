# Getting paid: connecting a payment provider

**Last verified:** 2026-12-27 9:30pm

Take payments on your websites with your own account at a payment provider, such as Stripe or PayPal. The money goes to your account with the provider. WebNesting never holds it.

> **You cannot connect a provider yet.** In the list of providers, each one says **Not yet available**, and selecting it connects nothing. This guide shows how it works once connecting opens.

---

## Before you start

- **You need a company of your own.** A payment account belongs to a company, and every website of that company uses it. Your own companies have an **Ours** label in **Contacts** > **Companies**. See [Your own companies](contacts-management.md#your-own-companies).
- **You need an account with a payment provider,** or the details to make one when you connect.
- **Pick the right provider.** Stripe takes one-time, monthly and yearly payments. All other providers take one-time payments only. To sell memberships or other monthly services, connect Stripe.
- **You need permission.** To add or change a payment account, you need **Payment methods**. To see payments, refund them or stop them, you need **Payments**. An admin of your workspace sets both.
- **You need access to every website of the company.** A change here changes how all of them take payments.
- **Customers in the EU or the UK.** Buyers there have more rights, such as 14 days to change their mind. WebNesting does not do all of this for you yet. Check the rules before you sell there.

## What it costs

WebNesting takes a fee of 1% of each payment your customers make through your connected provider, including each subscription renewal. Your provider takes it automatically, on top of its own fees. When you refund a payment, in full or in part, you get our fee back in proportion, whether you refund in WebNesting or in your provider account, while that account is connected to WebNesting. A dispute or chargeback does not give the fee back. Test payments carry no fee. We email you at least 30 days before the fee goes up.

## Connect your account

1. Go to **Contacts** > **Companies** and open your company.
2. Find **Payment methods** on its page.
3. Select **Add a Way to Get Paid**. If the company has one already, select **+ Add Another Way to Get Paid**.
4. Select **Stripe**, **PayPal** or **Square**.
5. Sign in at the provider and allow WebNesting to use the account. You then come back to WebNesting.

If your workspace has the account already, it is at the top of the list. Select **Use This Account**. Before it starts, a message says if it starts in **Live** or in **Test mode**.

### Square

> **Not yet available.** You cannot connect Square yet. This is how it works once it opens.

1. Select **Square**. You go to Square's own sign-in page.
2. Sign in with the Square account that gets the money, and allow WebNesting to use it.
3. You come back to WebNesting, and the account shows the name of your business.

- **Your Square account must be from the United States.** Accounts from other countries cannot connect yet.
- Square takes one-time payments only: cards, Apple Pay, Google Pay and Cash App Pay.
- Payments go to the **main location** of your Square account. Your prices must be in the currency of that location.
- **You cannot send a test payment** with a Square account that takes real money. Make a small real payment and refund it.
- **The Test message says that the account cannot take payments yet?** Finish the setup in your Square Dashboard, then test again.
- **You removed WebNesting in your Square Dashboard?** New payments stop, and refunds from WebNesting too. Connect the account again.

### Checkout.com

> **Not yet available.** You cannot connect Checkout.com yet. This is how it works once it opens.

Checkout.com sends you its forms by email, and checks your business before you can take payments.

1. Select **Checkout.com**. WebNesting gives Checkout.com your email address, and you stay in WebNesting. A message says what to do next.
2. Open the email from Checkout.com. Fill in the details of your business and your bank account.
3. Wait for the approval. The check can take some days.
4. Go to **Payment methods** on your company's page and select **Use This Account**.

Do you not see the account there? Go to **Settings** > **Integrations** and test the Checkout.com connection. The message says if the account can take payments.

- Checkout.com takes one-time payments only: cards, Apple Pay and Google Pay.
- When Checkout.com has approved you, WebNesting turns on a daily payout. Your money then goes to your bank account each day.
- After paying, customers select a button on the Checkout.com page to come back to your website.
- **Did you lose the email, or has its link ended?** Connect Checkout.com again with the same WebNesting login. You keep the same account, and Checkout.com sends the email again.
- **We could not start the connection?** Try again. If it still does not start, contact WebNesting support.
- **Refunds:** make them in WebNesting. Then our fee always goes back in proportion.

### Adyen

> **Not yet available.** You cannot connect Adyen yet. This is how it works once it opens.

Adyen checks your business before you can take payments.

1. Select **Adyen**. Under **About Your Business**, fill in the **Legal Name**, **Country**, **Industry** and **Website** of your business. WebNesting fills in what it already knows. Check it, because the country cannot be changed later.
2. Select **Continue to Adyen**. You go to Adyen's own pages. Fill in your details and your bank account, then come back to WebNesting.
3. Wait for the approval. The check can take some days.
4. Go to **Payment methods** on your company's page and select **Use This Account**.

Do you not see the account there? Go to **Settings** > **Integrations** and test the Adyen connection. The message says if the account can take payments.

- Adyen takes one-time payments only, with Visa and Mastercard.
- **Your business must be in a country that Adyen takes:** most of Europe, the United Kingdom, the United States, Canada, Australia, New Zealand, Hong Kong or Singapore.
- **Your industry is not in the list?** Contact WebNesting support before you go on.
- **Do you work under your own name?** Change the type of business on Adyen's pages. Adyen first treats every business as a company.
- **Do you have more than one company?** Each one can have its own Adyen account. When you add Adyen to another company, WebNesting asks what you want. **Use the Account of** your other company sends the money to that company's bank account. **Add Another Business** gives this company its own account and its own bank account.
- When Adyen has approved you, WebNesting turns on a daily payout. Your money then goes to your bank account each day.
- **You left a step open at Adyen?** Connect Adyen again, or select **Open Adyen Again** under **Settings** > **Integrations**. You go on with the same account.
- **Adyen stopped your account?** Customers can no longer pay with it, and refunds still work. Connect Adyen again to see what it needs.
- **Refunds:** make them in WebNesting. Then our fee always goes back in proportion.

## Choose how customers pay

Each account on the company's page has these choices:

| Choice | What it does |
|---|---|
| **Ways to pay** | What your customers can pick at checkout. Keep at least one on. |
| **Which payments it takes** | **Live** takes real payments. **Test mode** moves no real money. A website offers only the accounts in the same mode as your main one. |
| **Main way to get paid** | Your websites use this account unless the customer picks another one. |

Select **Save Changes** when you are done. If websites take payments with this account, a message names them first.

## Check it worked

1. Open one of the company's websites and select **Payments** in the site menu. The page names the company your payments go to.
2. Select **Send a Test Payment**. A $0.50 checkout opens in a new tab.
3. Pay with a test card.

The **Payments** page then says that the test payment worked. We refund it at once, and no real money moves.

**A website on the Free plan takes test payments only.** It takes real ones after you publish it.

## See your payments

The company's page shows the payments of all its websites. The **Payments** page of a website shows only its own.

- **Transactions** lists each payment and each refund. A payment that a customer disputed at their bank says so, and later how the dispute ended.
- **Monthly payments** lists the people who pay each month or year. To end one, select **Stop Monthly Payment** or **Stop Yearly Payment**. You cannot start it again: the person has to sign up again.

You cannot delete a website while people still pay it every month or year. Stop those payments first. See [Deleting a website](../account/managing-your-websites.md#deleting-a-website).

## Stop using an account

Select **Remove From This Company** on the account. The company's websites stop taking payments with it. The account stays connected to your workspace, so you can use it again later.

To disconnect the account from your whole workspace, go to **Settings** > **Integrations**. This stops new payments only. **Monthly and yearly payments that already run go on**, and WebNesting no longer hears about them. Stop them first, on the **Payments** page of each website.

## If something goes wrong

- **You do not see Payment methods on the company's page.** The part shows only for your own companies, and only if you have permission. Ask an admin of your workspace.
- **A message says that only a person with access to every website can change this.** Ask an admin, or somebody who can open all websites of the company.
- **An email says that a customer paid, but something went wrong.** The payment worked, but we could not finish the order, the ticket or the access. Select **Open Payments** and find the payment by its day and amount. Your account with the provider shows who paid. Give the customer what they paid for, or give the money back. The email goes to everybody who may see the payments of that website.
- **A message says that the account cannot take payments now.** Go to **Settings** > **Integrations** and test the connection, or connect the account again.
- **Customers do not see one of your accounts at checkout.** It is not in the same mode as your main account, and the **Payments** page of the website says so. Give both accounts the same mode on the company's page. You can still try the account with **Send a Test Payment**.
- **A message says that the access to an account ended.** Somebody took away WebNesting's access at the provider, so customers cannot pay with that account now. Go to **Settings** > **Integrations** and connect the account again.
- **A message says that Checkout.com stopped your account.** Customers cannot pay with it now, but you can still give money back. Sign in at Checkout.com or ask its support what it needs. Then test the connection under **Settings** > **Integrations**.
- **A message says that we turned off a provider.** New payments with it stop for now. Refunds still work, and customers who pay each month or year keep paying. You do not have to do anything. To take payments in the meantime, connect another provider.
- **The new tab for the test payment does not open.** Allow pop-ups for the page, then try again.
- **A membership tier shows Every month and Every year in gray.** The company has only providers that take one-time payments. Connect Stripe too.

Next, see how to [sell member tiers](memberships.md), [sell tickets](../content-modules/sell-tickets.md) or [sell products](../content-modules/products-and-ecommerce.md).
