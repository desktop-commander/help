---
title: "Why does my computer show Online but not respond to the AI?"
sidebarTitle: "Online but not responding"
description: "For Desktop Commander Remote: your computer shows Online, but tool calls stay pending, time out or get no response from the device. How to fix it."
order: 7
related:
  - /troubleshooting/remote-cant-find-computer
  - /devices/connect-computer
  - /devices/launcher-faq
---

# Why does my computer show Online but not respond to the AI?

This article is for Desktop Commander Remote, which you use from ChatGPT, Claude on the web or another web app.

Desktop Commander on your computer has usually stopped listening, even though it still shows **Online**. Restarting Desktop Commander on the computer fixes most cases.

## Why it still says Online

Your computer checks in every 5 minutes. If it goes to sleep, loses its internet connection, freezes, or Desktop Commander stops without closing properly, it can't tell us it left. It then keeps showing **Online** for up to 15 minutes while it is actually unreachable, so requests from the AI reach no one.

To check, ask the AI "List my Desktop Commander devices" and look at **Last seen**, or look at the last seen time in [mcp.desktopcommander.app](https://mcp.desktopcommander.app/). If it was more than 5 minutes ago, your computer has stopped checking in.

## What the AI's message means

| The AI says | What it means |
| --- | --- |
| The tool "is still running" on your computer, with a call ID | It didn't finish within a few seconds. Ask the AI to check the result later. Don't send the same request again. |
| The call "is still pending" | Your computer hasn't picked up the request. Follow the steps below. |
| The call "is still executing" | Your computer picked it up and is working on it. Long tasks can take up to 30 minutes. If a quick request is stuck like this for minutes, follow the steps below. |
| "Timeout - no response from device" | Your computer didn't answer in time and the request was dropped. It may or may not have run, so check before repeating anything that changes files. Then follow the steps below. |
| "This Desktop Commander device is running an outdated version and can no longer receive commands" | Restart Desktop Commander (step 2). Restarting updates it. |
| "Desktop Commander's service is slow right now" | The delay is on our side and nothing on your computer needs fixing. Try again in a moment. |

Calls that fail because of a timeout don't count toward your monthly limit.

## Steps

Try these in order. Most people need only step 2.

1. **On Windows, check the terminal window.** If its title starts with **Select**, a click or text selection inside the window has paused Desktop Commander. Press **Esc**. Waiting requests continue right away.
2. **Restart Desktop Commander on the computer.**
   - Terminal: click the terminal window, press **Ctrl+C**, then run the same setup command again. On Windows, if you created the **Desktop Commander Remote** shortcut during setup, double click it instead. Wait until the terminal shows **Device ready**.
   - Launcher: open the tray or menu bar icon, open **Device** and choose **Restart**. Wait for the green indicator.
3. **Restart the computer** if Desktop Commander won't stop, the computer is slow or frozen, or step 2 didn't help. Then start Desktop Commander again. The terminal agent doesn't start by itself after a restart. Launcher does, once you sign in.
4. **Start a new chat** and try a simple request, such as "Use Desktop Commander to list the files in my Downloads folder."

## What you should see

The terminal shows **Device ready**, the last seen time is current, and the simple request returns a result. If the AI asks which computer to use, pick the one seen most recently.

## Keep it from happening again

- Keep the computer awake. On a Mac, Desktop Commander keeps it awake while it runs, but closing the lid still puts it to sleep. On Windows and Linux, set your power settings so the computer doesn't sleep.
- Keep the terminal window open. On Windows, don't click inside it while the AI is working.
- Run Desktop Commander only once on each computer. Don't run the terminal agent and Launcher at the same time, and close old terminal windows that still run it.
- If you use a VPN, or your connection changes often, try without the VPN or on another network.

## If it didn't work

- If your computer now shows **Offline**, see [Why can't Desktop Commander Remote find my computer?](/troubleshooting/remote-cant-find-computer)
- Send us a diagnostics report. Press Ctrl+C in the terminal and run `npx @wonderwhy-er/desktop-commander@latest remote --report` (on Windows, `npx.cmd` instead of `npx`). It shows a report ID. Email that ID to [support@desktopcommander.app](mailto:support@desktopcommander.app) and tell us what the AI said.
