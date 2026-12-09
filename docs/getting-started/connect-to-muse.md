---
title: "How to connect Remote Desktop Commander to Muse (custom connector)"
section: "custom-connectors"
sidebarTitle: "Connecting to Muse"
description: "Connect Desktop Commander Remote to Meta Muse: ask Muse to add it as a custom connector, then sign in to Desktop Commander."
order: 100001
related:
  - /devices/connect-computer
  - /troubleshooting/remote-cant-find-computer
  - /getting-started/what-can-i-do
---

# How to connect Remote Desktop Commander to Muse (custom connector)

Add Remote Desktop Commander to Muse, Meta's AI agent, as a custom connector. Then Muse can read files, search and run commands on your own computer. Muse has no settings form for this: you ask for it in chat. Takes about 5 minutes; 10 if this is your first computer.

## Before you start

- A Muse account
- A computer to connect: macOS, Windows or Linux
- Server URL: `https://mcp.desktopcommander.app/mcp`

## Step 1. Ask Muse to add Desktop Commander

Start a new chat in Muse and paste this message:

```txt
Add Desktop Commander Remote as a custom connector. It is a remote MCP server over streamable HTTP at https://mcp.desktopcommander.app/mcp and signs in with OAuth. Docs: https://github.com/desktop-commander/remote-desktop-commander
```

You don't need an API key or token. If Muse asks for one, tell it the server signs in with OAuth. Never paste a password or key into the chat.

## Step 2. Sign in to Desktop Commander

Muse sends you a sign-in link. Open it, then click **Continue with Google** or **Continue with email**.

![Desktop Commander sign-in](/images/getting-started/gemini-08-dc-sign-in.png)

Already use Desktop Commander? Sign in with the same account you used on your computer, or Muse won't see it.

## Step 3. Connect your computer (first time only)

Skip this step if your Desktop Commander account already has a computer connected.

1. Pick your system (Windows, macOS or Linux) and click **Copy setup command**.
2. Paste it into PowerShell (Windows) or Terminal (macOS, Linux) and press Enter. Keep that window open.

![Connect this device page](/images/getting-started/gemini-09-connect-device.png)

Windows (PowerShell):

```powershell
irm -ErrorAction Stop https://mcp.desktopcommander.app/install/remote-windows.ps1 | iex
```

macOS:

```bash
curl -fsSL https://mcp.desktopcommander.app/install/remote-macos.sh | sh
```

Already have Node.js 22.12 or newer:

```bash
npx @wonderwhy-er/desktop-commander@latest remote
```

3. A new browser tab opens. Check that the code matches the one in your terminal, then click **Verify device**.

![Verify this device](/images/getting-started/gemini-11-verify-device.png)

4. You'll see **You're connected** with your computer shown as online.

![You're connected](/images/getting-started/gemini-12-connected.png)

## Step 4. Allow Muse

Go back to the sign-in tab. Desktop Commander asks you to allow Muse to connect. Click **Allow**.

Back in the chat, Muse confirms that Desktop Commander is connected.

## Step 5. Try it

Ask your question and name Desktop Commander in it, so Muse uses your computer and not one of its other tools.

Prompts to try first (read-only):

- Use Desktop Commander to list my connected devices and tell me which ones are online
- Use Desktop Commander to find the 5 largest files in my Downloads folder

## Good to know

- Muse remembers the connector, so you don't need to add it again in new chats.
- Keep the setup window running on your computer. If it closes, the device goes offline. Run the setup command again to bring it back.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Muse asks if the server is HTTP or stdio, or asks for an API key | It's a remote HTTP server (streamable HTTP) that signs in with OAuth. There is no key. |
| Muse says you have no devices | Sign in to Desktop Commander with the same account you used on your computer. |
| Muse answers without using Desktop Commander | Start the prompt with **Use Desktop Commander to**. |
| Muse says the device is offline | Run the setup command again and keep the window open. |
| Setup command fails with `EACCES` or `EEXIST` under `~/.npm` (macOS) | The npm cache has files owned by root. Run `sudo chown -R $(id -u):$(id -g) ~/.npm`, then run the setup command again. |
