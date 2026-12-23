---
title: "How do I connect Context Commander to ChatGPT, Claude or another AI app?"
sidebarTitle: "Connect Context Commander"
description: "Add Context Commander to ChatGPT, Claude or another AI app and sign in with your Desktop Commander account. Nothing to install on your computer."
order: 2
related:
  - /context-commander/what-is-context-commander
  - /context-commander/saved-projects-and-connected-apps
  - /account-billing/multiple-ai-accounts
---

# How do I connect Context Commander to ChatGPT, Claude or another AI app?

Context Commander keeps your ongoing projects, so a new chat or another AI app can continue them. To connect it, add it in your AI app and sign in with your Desktop Commander account. There is nothing to install and no computer to connect. It takes about 2 minutes.

## Before you start

- A Desktop Commander account. If you don't have one, you create it when you sign in.
- For Claude and other AI apps, the server URL: `https://mcp.desktopcommander.app/mcp/context`

**Already use Desktop Commander?** Context Commander is a separate connection. Add it even if Desktop Commander is already connected in the same AI app, and sign in with the same Desktop Commander account. Your Desktop Commander connection stays as it is.

## ChatGPT

1. Open [ChatGPT's Plugin Directory](https://chatgpt.com/plugins) and search for **Context Commander**.
2. Open Context Commander and connect it.
3. On the sign-in page, click **Continue with Google** or **Continue with email**. Use your Desktop Commander account. If you're new, create your account there and click **Continue to Context Commander**.
4. ChatGPT opens again with Context Commander connected.

You can manage it later in ChatGPT under Settings › Apps › Context Commander.

## Claude

Context Commander isn't in Claude's connector directory, so add it as a custom connector.

1. Open [Claude's connectors page](https://claude.ai/customize/connectors).
2. Click **+ Add**, then **Add custom connector**.
3. Paste `https://mcp.desktopcommander.app/mcp/context` and click **Continue**.
4. Name it Context Commander. Under **Sign-in method**, choose **OAuth**. You don't need a client ID, secret or API key.
5. Click **Add**. If Claude shows **Connect** next to Context Commander, click it.
6. On the sign-in page, click **Continue with Google** or **Continue with email** and use your Desktop Commander account.

In a chat, click **+**, then **Connectors**, and check that Context Commander is turned on.

On a Claude Team or Enterprise plan, an owner adds the connector under Organization settings › Connectors. Then you click **Connect** next to it on the connectors page.

## Other AI apps

Any AI app that supports remote MCP connectors with sign-in can use Context Commander.

1. Add a remote MCP connector, which some apps call a custom connector, with the URL `https://mcp.desktopcommander.app/mcp/context`. You don't need a client ID, secret or API key.
2. Sign in with your Desktop Commander account when asked.
3. If Desktop Commander asks whether to connect the app, check the app's name and click **Allow**.

The steps match the Desktop Commander guides for [Gemini](/getting-started/connect-to-gemini) and [Lovable](/getting-started/connect-to-lovable). Use the URL above, and skip the step that connects your computer.

## Try it

1. Tell the AI about work that will take more than one chat, and say: "Track this project with Context Commander."
2. When you stop, say: "Save where we stopped."
3. In a new chat, or in another AI app, say: "Continue the project I started in another chat."

To list what's saved, ask: "What projects am I still working on?"

ChatGPT uses Context Commander on its own more often when you mention that the work spans several chats. Asking for it by name always works.

## What you should see

- The AI confirms that it saved the project.
- At [mcp.desktopcommander.app](https://mcp.desktopcommander.app/), the **Context Commander** page lists the project under recent projects.
- Under **Settings** › **Connected AI apps**, your AI app is listed in the Context Commander section.

## If it didn't work

- **The AI doesn't use Context Commander.** Name it in your message, for example "Use Context Commander to save where we stopped." Check that it's connected: in ChatGPT under Settings › Apps › Context Commander, in Claude under **+** › **Connectors** in the chat.
- **The AI finds no projects, or not the ones you expect.** Your AI app may be signed in to a different Desktop Commander account. Sign in at [mcp.desktopcommander.app](https://mcp.desktopcommander.app/) and open **Context Commander**. If your projects are there, disconnect Context Commander in your AI app and connect it again in that browser, so it uses the same account.
- **Claude won't add another custom connector.** Claude's Free plan allows one custom connector. If you added Desktop Commander as a custom connector, remove it and connect [Remote Desktop Commander from Claude's directory](https://claude.ai/customize/connectors/directory/remote-desktop-commander) instead.
