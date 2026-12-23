# Integrations

**Last verified:** 2026-12-23 1:55am

Integrations connect WebNesting to the other tools you already use — your Google or Microsoft account for email and analytics, and GitHub for content. Everything lives on one page: **Settings** > **Integrations** in your workspace (the **⋮** menu in the top bar also opens **Workspace Settings**). You can also reach the same page from a site's settings, where it shows just the connections that power that site.

---

## What you can connect

| App | What it powers |
|-----|----------------|
| **Google** | A Gmail inbox for your Helpdesk, Helpdesk replies from your own Gmail address, and Google Analytics reports for your sites |
| **Microsoft** | An Outlook / Microsoft 365 inbox for your Helpdesk (shows **Not yet available** for now) |
| **GitHub** | Content for your workspace's Internal Docs or a site's Knowledge Base, kept in a repository |

> **Google may not be offered yet.** Reading Gmail, sending through Gmail, Google Analytics and Google Search Console each wait for Google's approval. Until then, the Google card may leave one of them out, or show **Not yet available**. An account you have already connected keeps working.

Each connection shows which products it powers, when it was last used, and whether it's healthy. More apps are on the way.

---

## Connecting an app

1. Open **Settings** > **Integrations** in your workspace.
2. Find the app under **Browse apps** and click it. A panel opens showing exactly what the app will be able to access, in plain English.

   ![The Integrations page with the Google, Microsoft and GitHub cards under Browse apps, and Microsoft marked Not yet available](../images/dashboard/integrations-browse-apps.png)

3. Click **Connect Google** or **Connect GitHub**, at the top right of the panel. You'll be taken to the provider to approve. For Google that is the familiar account-consent screen (Microsoft will work the same way when it is available). For GitHub it is the app-install screen, which takes about 30 seconds (see below).
4. You land back on the Integrations page with your new connection ready to set up.

![The Google panel before connecting, with the features it turns on and the access it asks for](../images/dashboard/integrations-connect-google.png)

You can connect more than one account from the same provider — for example one Google account for your support inbox and another for Analytics. Connected apps show a **Connect another account** option.

---

## Connecting GitHub

GitHub works a little differently from Google and Microsoft — instead of signing in with your account, you install the **WebNesting app** on your GitHub organization or personal account:

1. Click **GitHub** on the Integrations page, then **Connect GitHub**.

   ![The GitHub panel before connecting, with Content Sync and the access it asks for](../images/dashboard/integrations-connect-github.png)

2. GitHub asks where to install the WebNesting app and which repositories to grant. Pick only the repositories you want WebNesting to use — you can change this any time from your GitHub settings.
3. Approve.
4. GitHub may ask you to sign in or to authorize the WebNesting app. GitHub uses this to show WebNesting that your account manages the place where you installed the app. Approve, and you're back in WebNesting with the connection set up.

If WebNesting says it could not confirm your GitHub account, nothing was connected. Sign in to GitHub as an owner of the organization or personal account where you installed the app, then click **Connect GitHub** again.

Once connected, open the connection's **Content Sync** feature to choose what each repository powers:

- **Workspace Internal Docs** — your team's internal documentation
- **A site's Knowledge Base** — the help articles on one of your sites

Each row picks a repository, a branch, and optionally a folder within the repository. One GitHub connection can power several destinations.

Syncing runs both ways automatically: push a Markdown file to your repository and the matching article updates within seconds — even while you're reading it — and saving an article in WebNesting commits the change back to your repository. Synced articles show a **Synced from GitHub · last synced …** line at the top so you can always see how fresh the content is. On a Knowledge Base article the line is over the form where you edit it, and it reminds you that a save also changes the file in your repository.

**Pictures in Knowledge Base articles.** Put the picture file in the folder that you sync, and link to it from the article. WebNesting copies it to your site's **Files**, in the **Guide pictures** folder, and your visitors load it from there. The copy is public, like the article, and it counts toward your storage. When you change the picture in GitHub, the article shows the new one after the next sync. When you delete the picture in GitHub or disconnect the repository, the article shows the picture's description instead, and the file in **Files** becomes private. If you also use a file from **Guide pictures** on a page of your own, it goes from that page too when the picture changes or is removed. For your own pages, upload the picture to **Files** yourself.

Each synced Knowledge Base article also gets a search description: the short summary search engines show under its title, and the line under its card in a list of pages. It comes from the first paragraph of the article. To choose it yourself, add a `description:` line to the top of the file. If you type a description in the page's SEO settings, a sync keeps it.

To bring everything up to date at once, click **Sync now** on the connection. It reads the whole repository again: new and changed files come in, and an Internal Docs article whose file you deleted or moved in the repository is removed, so your Internal Docs always match the repository.

If you remove a repository from the app's access in GitHub, any setup rows using it pause automatically and show that access was revoked — re-grant the repository in GitHub to resume.

---

## Testing a connection

Every connection has a **Test** button that performs a real round-trip — sending a test email to the connected inbox, reading your Analytics account, or checking which repositories WebNesting can reach. If something is wrong, the connection shows **Needs attention** with a **Reconnect** button; your settings are kept while you reconnect.

---

## Disconnecting

Open the connection and click **Disconnect** at the bottom of the panel. Anything the connection powers stops working until you connect again — WebNesting keeps your setup so reconnecting the same account picks up where you left off.

When another of your workspaces uses the same Google account, that workspace keeps working. Only this workspace is disconnected.
