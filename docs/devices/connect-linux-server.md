---
title: "How do I connect a Linux server or headless machine?"
sidebarTitle: "Connect a Linux server"
description: "Connect a Linux server, VPS or Raspberry Pi over SSH, verify it from your phone or laptop, and keep it running after you log out or reboot."
order: 3
related:
  - /devices/connect-computer
  - /troubleshooting/device-code-expired
  - /security-privacy/use-safely-limit-access
---

# How do I connect a Linux server or headless machine?

Run the Linux setup command over SSH, open the verification link on your phone or laptop, then run Desktop Commander as a systemd service so it keeps running after you log out or restart the server.

This article is for Desktop Commander Remote on a Linux machine without a desktop: a cloud server or VPS, a homelab server or a Raspberry Pi, with Ubuntu, Debian or another Linux system. For a Linux computer with a desktop, [Connect a computer](/devices/connect-computer) is enough.

## Before you start

- Desktop Commander Remote is added to your AI app. See [What is Desktop Commander and how do I install it?](/getting-started/what-is-desktop-commander)
- SSH access to the server as a normal user, not root. See [Run it as a normal user, not root](#run-it-as-a-normal-user-not-root)
- Node.js 22.12 or newer. If Node.js is missing, setup can install Node.js 24 on 64 bit x64 and ARM machines, including a Raspberry Pi with a 64 bit system. For that it needs `sudo`, `curl`, `tar` and `sha256sum`. On other machines, install Node.js yourself first
- A phone or computer with a browser, where you can sign in with the email your AI app uses

## Step 1. Install and start Desktop Commander over SSH

This installs the Desktop Commander Remote agent and starts it, on Ubuntu, Debian or any other Linux system. Connect to the server over SSH and paste this:

```bash
curl -fsSL https://raw.githubusercontent.com/wonderwhy-er/DesktopCommanderMCP/main/scripts/remote/remote-linux.sh | sh
```

If Node.js is missing, setup asks whether to install it. Type Yes or press Enter.

If Node.js 22.12 or newer is already installed, you can run this instead:

```bash
npx @wonderwhy-er/desktop-commander@latest remote
```

## Step 2. Verify the server from another device

The server has no browser, so the terminal shows a link and a code. A message that the browser could not open is expected; ignore it.

1. Copy the link under "Verify this device in your browser".
2. Open it on your phone or laptop and sign in with the email your AI app uses.
3. Check that the code on the page matches the code in the terminal.
4. Click **Verify device**. The code works for 15 minutes. If it expires, see [Device code expired or invalid](/troubleshooting/device-code-expired).

The terminal shows **Device ready**. Check that the **User:** line shows the email your AI app uses.

The server saves its sign in in `~/.desktop-commander-device/device.json`, so it doesn't need to be verified again when Desktop Commander restarts.

## Step 3. Keep it running in the background after you log out or reboot

Desktop Commander stops when you close the SSH session, and it doesn't start again by itself after a reboot. Launcher, which does this on Windows and Mac, isn't available for Linux yet. On Linux, run it as a systemd user service, so it keeps a persistent connection and starts automatically.

1. Press Ctrl+C to stop the copy you started in Step 1. Run only one copy at a time.
2. Find where `npx` is installed:

   ```bash
   command -v npx
   ```

   Setup installs it in `/usr/local/bin`. If yours is somewhere else, use that folder in the next step.

3. Create the service file:

   ```bash
   mkdir -p ~/.config/systemd/user
   nano ~/.config/systemd/user/desktop-commander.service
   ```

4. Paste this, change `/usr/local/bin` in both lines if your `npx` is elsewhere, and save:

   ```ini
   [Unit]
   Description=Desktop Commander Remote
   StartLimitIntervalSec=0

   [Service]
   Environment=PATH=/usr/local/bin:/usr/bin:/bin
   ExecStart=/usr/local/bin/npx --yes @wonderwhy-er/desktop-commander@latest remote
   Restart=on-failure
   RestartSec=10

   [Install]
   WantedBy=default.target
   ```

5. Start the service and turn on automatic start:

   ```bash
   systemctl --user daemon-reload
   systemctl --user enable --now desktop-commander
   ```

6. Let it run when you are logged out and start when the server boots:

   ```bash
   sudo loginctl enable-linger "$USER"
   ```

Good to know:

- `@latest` makes each restart use the current version, so the server stays compatible with Desktop Commander's servers
- `Restart=on-failure` restarts Desktop Commander if it crashes or can't connect at boot. If you ask the AI to disconnect the server, it stays stopped until you start it again
- Instead of a service, you can run the command inside `tmux` or `screen`. It then keeps running after you close SSH, but not after a restart

## What you should see

Check the service:

```bash
systemctl --user status desktop-commander
```

It shows **active (running)**. To see what Desktop Commander prints, including **Device ready**:

```bash
journalctl --user -u desktop-commander -n 50
```

Then ask your AI app: "Use Desktop Commander on my Linux server to show free disk space." When more than one computer is online, name the server, or ask "List my Desktop Commander devices" to see the names.

## Run it as a normal user, not root

Desktop Commander runs as the user who starts it, and the AI can do whatever that user can. Started as root or with administrator privileges, the AI can change anything on the server, and blocking `sudo` no longer limits it. Use your normal user, or create a separate user with access to only the folders the AI needs. See [How do I use Desktop Commander safely and limit its access?](/security-privacy/use-safely-limit-access)

## The service asks for verification again

If the log shows a new link and code under "Verify this device in your browser", the saved sign in is no longer valid. This can happen after the device was removed in the dashboard, or when two copies ran at the same time.

1. Make sure only the service is running. Stop any copy you started by hand in a terminal or in `tmux`.
2. Show the latest link:

   ```bash
   journalctl --user -u desktop-commander -n 30
   ```

3. Open the link on your phone or laptop and click **Verify device** within 15 minutes. If the code expired, the service starts again and shows a new one.

## Stop or remove

- **Stop:** `systemctl --user stop desktop-commander`
- **Turn off automatic start:** `systemctl --user disable --now desktop-commander`
- **Sign out and remove the server:** stop the service, then run `npx @wonderwhy-er/desktop-commander@latest remote --logout`

## If it didn't work

| What you see | What to do |
| --- | --- |
| "Your Node.js version is too old" | Install Node.js 22.12 or newer from [nodejs.org](https://nodejs.org/en/download), then run the setup command again |
| "We could not install Node.js automatically" | Setup needs `sudo` to install Node.js. Install Node.js yourself, then use the `npx` command |
| The server shows Offline | See [Why can't Desktop Commander Remote find my computer?](/troubleshooting/remote-cant-find-computer) |
| The code expired or is invalid | See [Device code expired or invalid](/troubleshooting/device-code-expired) |
