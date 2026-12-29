# Save keys for other services

**Last verified:** 2026-12-28 8:00pm

An automation can call another service, such as your order system. That service often asks for a key or a password. Save the key once under **Saved Keys**, and your automations sign in with it. Nobody can read the key again, and it never shows on an automation.

## Before you start

- You need the API Access product. See [Workspace products](workspace-products.md#api-access).
- You need the **API Access** permission. Your role decides if you can add, replace or delete keys.
- You need the key from the other service, and the web address that the service gives for its API. Its help page or your developer can tell you both.
- You can have up to 100 saved keys in one workspace.

## Save a key

1. Open **Settings** and select **API Access**.
2. Select the **Saved Keys** tab.
3. Select **Add Key**.
4. Type a **Name**. Your automations show this name.
5. Type the **Web address it belongs to**, for example `api.example.com`.
6. Choose how it signs in.
7. Paste the key. It has at least 4 characters.
8. Select **Save Key**.

| How it signs in | When to choose it |
|---|---|
| Bearer token | The usual way for an API key or an access token. |
| Header | The service names a header of its own, like `X-Api-Key`. |
| User name and password | The service gives you a user name and a password. |

The key is only sent to the address you typed, and only over a secure connection (`https`). `api.example.com` and `www.example.com` are two addresses, so each needs a key of its own.

## Use a key in an automation

In an automation, the [**Call an API**](connect-automations-to-other-apps.md#call-another-app) block has a list of your saved keys. Pick the key by its name. Do not type a key on the block itself:

- **In a header:** the block refuses a header whose name says that it holds a key, a token or a password.
- **In the address:** you get a warning when the address holds a key, for example `?api_key=`. Everybody who can open the automation can read it there. Use a saved key when the service allows it.

## Replace a key

Do this when the service gave you a new key, or when somebody saw the old one.

1. Open the menu on the key's row.
2. Select **Replace**.
3. Enter the key again. You can change the name and the address too.
4. Select **Replace Key**.

Every automation that uses it signs in with the new key at once.

## Delete a key

1. Open the menu on the key's row.
2. Select **Delete**.
3. Read which automations use the key, and how many waiting runs still use it.
4. Confirm.

Automations that use the key go to **Needs Attention** until somebody picks another key. An automation where that block is off stays as it is. A waiting run that still uses the key gets an error when it comes to the call. You cannot get a deleted key back.

## Let another app start an automation

This is the other direction: an app outside WebNesting starts your automation. It uses an API token, not a saved key.

1. In **API Access**, create a token.
2. Under **What can this token access?**, choose **Everything in this workspace** or **Customize access**.
3. Tick **Start automations**. With **Customize access** it can be the only thing you tick.
4. In your automation, use the trigger **Another App** and pick that token.

A token starts only the automations that pick it. The automation and its trigger must be on. Each start counts as one request of your API plan. For the address to call and the data to send, see [Connect automations to other apps](connect-automations-to-other-apps.md#let-another-app-start-an-automation).

## If something goes wrong

- **The address is refused.** Use the public address of the service. An address inside a private network does not work.
- **"We cannot find this address yet."** The key is saved, but the address leads nowhere now. Check it for a typing error.
- **The automation says the key belongs to another address.** The address in the block and the address of the key must be the same.
- **The service answers that you are not signed in.** Check with the service that the key still works, then replace it here.

## Where to go next

- **[Connect automations to other apps](connect-automations-to-other-apps.md)**: use a saved key, and let another app start an automation.
- **[Automations](automations.md)**: make your first automation.
