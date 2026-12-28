---
title: "How do I fix Desktop Commander installation and setup errors?"
sidebarTitle: "Install and setup errors"
description: "Fixes for Node.js too old, native WebSocket missing, npm errors, a stuck setup, fetch failed and expired sessions when you install Desktop Commander."
order: 9
related:
  - /devices/connect-computer
  - /devices/launcher-faq
  - /troubleshooting/remote-cant-find-computer
---

# How do I fix Desktop Commander installation and setup errors?

Most setup errors come from Node.js or npm on your computer, or from a network that blocks Desktop Commander. Find the error text below. Each section says what it means and what to try, in order.

**Using Launcher?** Launcher brings its own Node.js and npm, so the Node.js sections don't apply to you. See [Launcher errors](#npm-could-not-install-remote-dc) below. Launcher is in beta for Windows x64 and Apple Silicon Macs. If Node.js keeps getting in your way on one of those, installing Launcher is an alternative to the terminal setup. See the [Launcher beta FAQ](/devices/launcher-faq).

## "Your Node.js version is too old"

The setup command checks Node.js before it starts. Desktop Commander needs **Node.js 22.12 or newer**. Setup installs Node.js only when it is missing. It doesn't replace a version you already have.

1. Check your version. Paste this in your terminal (PowerShell on Windows):

   ```bash
   node --version
   ```

2. Install Node.js 24 from [nodejs.org](https://nodejs.org/en/download), or use the download link the setup command printed.
3. Open a **new** terminal window, so it finds the new version, and run the setup command again.

If you manage Node.js with nvm, switch to a newer version instead:

```bash
nvm install 24
nvm use 24
```

**Older Macs.** Node.js 24 needs macOS 13.5 or newer. On macOS 11 or 12, install Node.js 22 (22.12 or newer) instead. If Node.js can't run on your Mac at all, setup also shows "too old", even right after you installed a new version.

**Older Windows.** Node.js 24 needs Windows 10 or Windows Server 2016 or newer. Windows 7 and 8 are not supported.

## "Node.js 20 detected without native WebSocket support"

You may also see **native WebSocket not found**, or **Device startup failed** with a WebSocket message. Desktop Commander Remote connects to its servers with WebSocket, which is built into Node.js 22 and newer. You started it with an older Node.js, usually by running npx directly.

1. Run `node --version` in the same terminal. If it shows a version lower than 22.12, follow the steps in ["Your Node.js version is too old"](#your-node-js-version-is-too-old).
2. If you have several Node.js versions, make sure the terminal uses the new one. With nvm, run `nvm use 24` first.
3. Start Desktop Commander again in that terminal.

## Setup seems stuck

The first start downloads Desktop Commander and its parts, which can take several minutes on a slow connection or computer. Part of that is a browser that Desktop Commander uses to create PDFs.

1. Wait at least 10 minutes. If the terminal shows no error, the download is probably still running.
2. If it hasn't moved after that, press Ctrl+C and run the setup command again.
3. If it still hangs, see the npm errors below, or [contact support](/support/) with a screenshot of the terminal.

## npm errors: EACCES, ECOMPROMISED, Invalid Version

npm keeps downloads in a folder called the npm cache. These errors mean that folder is damaged, locked or owned by another user.

**`EACCES` or `EEXIST` under `~/.npm` (Mac or Linux).** Some files in the npm cache belong to the administrator account, usually because a command once ran with sudo. Give them back to your user, then run the setup command again:

```bash
sudo chown -R $(id -u):$(id -g) ~/.npm
```

**`ECOMPROMISED` "Lock compromised", "Invalid Version", or another npm error that comes back every time.** Start Desktop Commander with a new, empty npm cache. On Windows, paste this in PowerShell:

```powershell
$env:npm_config_cache = "$env:LOCALAPPDATA\dc-npm-cache"
npx.cmd @wonderwhy-er/desktop-commander@latest remote
```

On a Mac or Linux:

```bash
npm_config_cache="$HOME/.dc-npm-cache" npx @wonderwhy-er/desktop-commander@latest remote
```

Before you try, close every other window that runs Desktop Commander. The new cache applies only to that window.

**`EBUSY: resource busy or locked` on Windows.** See [Windows errors](/troubleshooting/windows-errors#ebusy-resource-busy-or-locked-rename).

## "npm could not install Remote DC"

Launcher shows this when it can't download the version of Desktop Commander it needs. The code at the end of the message, such as `ETARGET` or `EACCES`, says why.

1. Check that the computer is online, then open **Device** and choose **Restart**.
2. **`ETARGET`:** npm couldn't find that version. This usually means your npm settings point to a mirror instead of the public npm registry. Run `npm config get registry`. If it doesn't show `https://registry.npmjs.org/`, ask whoever set it up, or switch back with `npm config set registry https://registry.npmjs.org/`, then restart Launcher.
3. **`EACCES` on a Mac:** fix the npm cache owner with the command in [npm errors](#npm-errors-eacces-ecompromised-invalid-version), then restart Launcher.
4. If it still fails, open **Settings** and choose **Generate report**, then [contact support](/support/).

## Launcher installer fails (CheckSetupUser or error 1722)

The Windows installer can stop at a step called **CheckSetupUser**, with error 1722, or with a message that Desktop Commander needs a signed-in desktop with ordinary user privileges. Launcher installs for, and runs as, a normal signed-in user. It stops when the Windows desktop itself runs with administrator rights.

1. Sign in to your own Windows account, not the built-in Administrator account.
2. Check that User Account Control is on: open **Start**, type **UAC**, open **Change User Account Control settings**, and make sure the slider is not at **Never notify**. If you change it, restart the computer.
3. Double click the downloaded installer again from your normal desktop.

On Windows Server, or if you can't change these settings, use the [terminal setup](/devices/connect-computer) instead.

## "Failed to set session: fetch failed"

You may also see **Device startup failed: fetch failed**, or **fetch failed** right after **Requesting device code**. Desktop Commander started on your computer but couldn't reach its servers. Something on the network is in the way.

1. Check that the computer is online and can open [mcp.desktopcommander.app](https://mcp.desktopcommander.app/) in a browser.
2. Try another network, such as a phone hotspot. If it works there, your network, router or internet provider is blocking the connection.
3. Turn your VPN off, or on, and try again.
4. **On a work network** with a proxy, or with security software that inspects secure connections, Node.js may need to use your system settings. On Windows, paste this in PowerShell:

   ```powershell
   $env:NODE_USE_SYSTEM_CA = "1"
   $env:NODE_USE_ENV_PROXY = "1"
   npx.cmd @wonderwhy-er/desktop-commander@latest remote
   ```

   On a Mac or Linux:

   ```bash
   NODE_USE_SYSTEM_CA=1 NODE_USE_ENV_PROXY=1 npx @wonderwhy-er/desktop-commander@latest remote
   ```

   The first setting trusts the certificates your computer trusts. The second uses the proxy in your `HTTPS_PROXY` setting, if you have one. Both need a current Node.js 22 or 24. Ask your IT team if you are not sure.

5. Still failing? Send us a diagnostics report. Press Ctrl+C and run `npx @wonderwhy-er/desktop-commander@latest remote --report` (on Windows, `npx.cmd` instead of `npx`). It checks the connection, sends a report without your email or sign in details, and shows a report ID. Email that ID to [support@desktopcommander.app](mailto:support@desktopcommander.app).

## "Session token is expired"

There are two different messages.

**While you add Desktop Commander to your AI app.** The app's account linking timed out. Linking expires after a few minutes. Start adding the connector again from the beginning and finish the steps without long breaks. Your computer stays connected, so the second try is quick.

**In the terminal: "Remote session expired and could not be renewed."** You may also see messages with **InvalidJWTToken** or **token has expired**. Desktop Commander renews its sign in by itself. If the terminal then shows that it reconnected, you don't need to do anything. If it says the session could not be renewed, the computer goes offline:

1. Press Ctrl+C.
2. Run the setup command again.
3. If a browser page opens, check the code and click **Verify device**.

With Launcher, open **Device** and choose **Restart**, or **Connect** if it asks you to sign in again.

## If it didn't work

- [How do I connect a computer to Desktop Commander Remote?](/devices/connect-computer)
- [Why can't Desktop Commander Remote find my computer?](/troubleshooting/remote-cant-find-computer)
- [How do I fix Desktop Commander errors on Windows?](/troubleshooting/windows-errors)
