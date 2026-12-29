# Connect automations to other apps

**Last verified:** 2026-12-28 8:00pm

An automation can talk to an app outside WebNesting, in both directions. It can call the other app, and the other app can start it. You need the address and often a key from the other app. Its help page or your developer can tell you both.

---

## Call another app

Use the block **Call an API**.

1. Add **Call an API**. It is under **Steps**, in **Order of Steps**.
2. In **Address**, type the address that the other app gave you. It starts with `https://`.
3. In **Method**, pick what the other app asks for. **POST** sends data, and **GET** asks for data.
4. In **Saved Key**, pick the key for this app. See [Save keys for other services](save-keys-for-other-services.md).
5. Under **Data**, choose what to send. You can send a whole record or only some fields.

The block gives you the **Answer** of the other app and its **Status**. A status from 200 to 299 means that it worked.

> **Warning:** Never type a password or a key in the address, the headers or the data. Everybody who can open the automation can read it there. Use a saved key.

### Use the answer

The answer often has several fields, such as a number and a status.

1. Click **Test**, and choose **Really Make This Call** at the call. The call goes out one time, and you see the answer.
2. Add a **Break** block, and join **Answer** to it.
3. In **Fields**, type the names of the fields that you need, as they stand in the answer.

Each field is then a point that you can use in the next blocks.

### When the call fails

The run goes on at **If It Fails**. To call again, use the block **Try Again**. Join **If It Fails** to it, and join its way out **Try Again** back to the call. Set how many times and how long to wait first. After the last time it goes on at **Gave Up**.

When a call breaks off in the middle, nobody knows if it arrived. WebNesting does not make it a second time by itself, so an order is never sent twice.

---

## Let another app start an automation

Use the trigger **Another App**. The other app needs an API token of your workspace. See [Let another app start an automation](save-keys-for-other-services.md#let-another-app-start-an-automation) for how to create one.

1. Add the trigger **Another App**.
2. In **API Keys**, pick the token. Only the tokens that you pick can start this automation.
3. Click **Save**. The trigger then has an **Address**.
4. Click **Copy the Address**, and paste it in the other app. The other app also needs the token.
5. Click **Listen for a Call**, and send one call from the other app. Nothing runs. WebNesting only keeps the call as an example.
6. **What It Sends** now lists the fields of the call. You can use them in your blocks.
7. Turn on the automation.

It listens for 10 minutes, also while the automation is off. **Listen Again** starts it once more.
Each call counts as one request of your API plan.

### Send something back

**Answer Back** sends an answer to the app that called. Choose what to **Send**, and the **Status**.

The other app waits up to 10 seconds. After that it hears only that the run started. So put **Answer Back** before a long **Wait**. **Checks** tells you when a wait comes first.

---

## Webhooks

A webhook sends each event of one kind to your own address, such as every new contact. You don't build anything for it. You set it up in **Settings**, under **API Access**. See [Send events to your own address with webhooks](send-events-to-your-own-address-with-webhooks.md).

Use **Call an API** when you want to choose when something is sent, and what is in it.

---

## Where to go next

- **[Save keys for other services](save-keys-for-other-services.md)**: keep a key safe and use it by name.
- **[What starts an automation](what-starts-an-automation.md)**: all triggers.
- **[Test an automation and check its runs](test-and-check-automation-runs.md)**: see what was sent and what came back.
