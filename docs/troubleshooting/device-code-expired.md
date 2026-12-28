---
title: "Why does device verification say the code has expired or is invalid?"
sidebarTitle: "Device code expired or invalid"
description: "The code that verifies a computer works for 15 minutes and only once. Run the setup command again to get a new code, then verify it right away."
order: 10
related:
  - /devices/connect-computer
  - /troubleshooting/remote-cant-find-computer
  - /devices/connect-linux-server
---

# Why does device verification say the code has expired or is invalid?

The verification code for a computer works for 15 minutes and only once. Run the setup command on the computer again to get a new code, then click **Verify device** on the page that opens within 15 minutes.

This article is for Desktop Commander Remote, which you use from ChatGPT, Claude on the web or another web app.

## Before you start

Look at the terminal on the computer first. If it shows **Device ready**, the computer is already connected and you can close the page with the error. To check, ask the AI: "List my Desktop Commander devices."

## "Device code has expired"

The verification page shows **Device code has expired** after you click **Verify device**, or the terminal stops with this line:

```text
Device startup failed: Authorization timeout - user did not authorize within the time limit
```

More than 15 minutes passed since the terminal showed the code. When the code expires, the terminal stops waiting, so you need a new code:

1. Go to the terminal on the computer. If it is still waiting, press Ctrl+C.
2. Run the same setup command again. On Windows, if you created the **Desktop Commander Remote** shortcut during setup, double click it instead.
3. A new page opens in your browser. Check that the code on the page matches the new code in the terminal.
4. Click **Verify device**. Do this within 15 minutes.
5. Wait until the terminal shows **Device ready**.

The setup commands are in [How do I connect a computer?](/devices/connect-computer)

## "Invalid or expired user code"

The verification page shows **Invalid or expired user code**. The code on the page is not waiting to be verified. Usually it is one of these:

- **The computer is already verified.** A code works once. Opening the link again, using a tab from earlier or clicking **Verify device** twice shows this error. Check the terminal for **Device ready**.
- **The page has an old code.** Each time you run the setup command, it shows a new code. Use the link and code from the last run only.
- **The code was typed or copied wrong.** The code has 8 letters and numbers, shown in the terminal under "Make sure the code matches". If you copy the link from the terminal, copy the whole link and nothing after it.

If the terminal doesn't show **Device ready**, press Ctrl+C, run the setup command again and verify the new code.

## Verify a computer that has no browser

The page doesn't have to open on the computer you are connecting. On a server or a computer you reach over SSH, copy the link the terminal shows under "Verify this device in your browser" and open it on your phone or laptop. Sign in with the email your AI app uses, check the code and click **Verify device**. See [How do I connect a Linux server or headless machine?](/devices/connect-linux-server)

## Verification worked, but the AI can't see the computer

You may have verified while signed in with a different email than your AI app uses. The verification page shows the email after "Signed in as", under the **Verify device** button. See ["No Desktop Commander devices are connected yet"](/troubleshooting/remote-cant-find-computer#no-desktop-commander-devices-are-connected-yet) to check both emails and fix it.

## If it didn't work

- **The page says "Connection timed out. Please try again."** Click **Verify device** again. If it keeps timing out, try without a VPN or on another network
- **You use Launcher.** Open the tray or menu bar icon, open **Device** and choose **Restart** to get a new code. See the [Launcher beta FAQ](/devices/launcher-faq)
- **Each new code expires too.** Send us a diagnostics report, as described in [Why can't Desktop Commander Remote find my computer?](/troubleshooting/remote-cant-find-computer)
