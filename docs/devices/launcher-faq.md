---
title: "Desktop Commander Launcher: frequently asked questions"
sidebarTitle: "Launcher FAQ"
description: "Install Launcher, switch from the terminal agent without losing your device ID, switch back safely, and understand startup, updates and compatibility."
order: 2
related:
  - /devices/connect-computer
  - /troubleshooting/remote-cant-find-computer
  - /security-privacy/use-safely-limit-access
---

# Desktop Commander Launcher: frequently asked questions

Launcher runs Desktop Commander Remote in the background, without an open terminal window. It gives you a Windows tray icon or a macOS menu bar icon, starts at operating system sign-in, and manages connection and updates.

::: info Early access
This guide describes the v0.1.31 beta. Some behavior may change before general availability. Test on a machine you can access independently, especially if you rely on Desktop Commander for remote access or long-running work.
:::

## Where do I download Launcher? Which systems are supported?

The initial beta includes:

- [Windows x64 MSI](https://github.com/desktop-commander/dc-launcher-public-releases/releases/latest/download/Desktop-Commander-Setup-x64.msi)
- [macOS Apple Silicon PKG](https://github.com/desktop-commander/dc-launcher-public-releases/releases/latest/download/Desktop-Commander-arm64.pkg)

Download only from the official [release page](https://github.com/desktop-commander/dc-launcher-public-releases/releases). Keep your normal antivirus and other security protections enabled.

Install on Windows in the ordinary signed-in user's desktop session. On macOS, use the authorized installation process for your account.

**Linux:** We have an amd64 Debian/Ubuntu build, but it needs more testing before broader distribution.

**Intel Mac:** Support needs further testing. The Apple Silicon package is not the Intel package.

**Windows 7 or XP:** The current beta does not support these systems. Supporting them would require additional development and testing.

There are no committed release dates for these additional platforms.

## Can I switch from the terminal agent without losing my device ID or login?

Yes. Launcher uses the existing device profile and login when running under the same operating system user as your existing Remote agent. With a valid saved session, you do not need to register or pair the device again.

Your separate computers, NAS devices and servers do not need to change just because you install Launcher on one machine.

To migrate:

1. Finish any important work running through the old agent.
2. Make sure you have independent access to the computer if its remote connection drops.
3. Stop the existing terminal agent with Ctrl+C. If you have configured a custom service, scheduled task or LaunchAgent to start it, disable that automatic startup configuration as well.
4. Install and start Launcher under the same OS user.
5. Open **Device** in the tray or menu bar and wait for the connected status. Check that the existing device appears online in the [device dashboard](https://mcp.desktopcommander.app/).
6. Test a simple read-only request from your AI app, such as listing the files in your Downloads folder.

Do not run the old terminal agent and Launcher-managed agent at the same time. If you are switching remotely, do not stop the only way you have to access the machine without arranging another way to reconnect.

## Can I switch back to the terminal agent?

Yes. Stop Desktop Commander from Launcher's **Device** panel or tray menu. Quit Launcher if you no longer want it running in the background, then start your usual terminal agent using the same OS user and a supported Remote MCP version.

See [Connect a computer](/devices/connect-computer) for terminal setup commands.

If you intend to return to terminal-only operation, also check whether Launcher is configured to start at your next OS sign-in. Avoid allowing both agents to start automatically.

Do not choose **Revoke device** or log out just to switch between the two methods. Revoking removes the pairing; stopping does not.

Switching back to the terminal is not the same as downgrading to an arbitrary older Remote MCP version. Compatibility with old versions and their authentication state is not guaranteed.

## How can I tell that Launcher is managing the connection?

Open the tray or menu bar icon and check **Device**. A green indicator means Launcher has reported a connected device. Check the device ID in the dashboard and try a harmless command through your AI app.

If an old terminal agent is still running, a successful command alone does not prove which agent handled it. Stop the old agent safely, then verify that Launcher remains connected and the command still works. Advanced users can also inspect the running agent's process ancestry locally.

## Will Desktop Commander reconnect after a restart?

Launcher starts automatically when you sign into Windows or macOS, including after a computer restart. It reuses a valid saved Desktop Commander session, so signing into your operating system does not normally mean you must sign into Desktop Commander again.

The current desktop Launcher does **not** provide supported startup before an operating system user signs in. Pre-login service mode is not currently on the roadmap, but we will investigate it. This matters for unattended servers and recovery after a power outage.

Automatic startup and reconnection are distinct from keeping a computer awake. Configure power settings as appropriate for your remote workflows.

## What if my internet connection is not ready when Launcher starts?

Launcher needs network connectivity to check the required Remote MCP version and connect. During the beta, delayed network availability at sign-in can cause startup to fail before the local agent starts.

Once the network is available, open **Device** and choose **Restart** if Launcher has failed or has not recovered. If it still cannot connect, check the device dashboard and follow [Computer offline or missing](/troubleshooting/remote-cant-find-computer).

If you can reproduce this behavior, please send us the time, versions and sanitized diagnostic report. We are investigating recovery in this situation.

## Will automatic updates interrupt my work? Can I pause updates?

Launcher manages updates so users can stay on stable, supported versions. We plan to deprecate older Remote MCP versions once newer versions are stable, rather than maintain many older versions indefinitely.

The current beta can stop the managed agent during an update, which may interrupt an active command. There is not a supported pause or version-pinning control that we recommend for this beta.

Our goal is for updates to have no impact on ongoing work. We plan to defer updates until active work finishes or queue incoming requests during an update and resume them after reconnecting. This protection is planned; it is not guaranteed by the current beta.

For important long-running jobs, use a test machine where an unexpected interruption is acceptable. **About** shows the Launcher and Remote MCP versions. **Settings** offers **Check for updates**.

## Why does Launcher show up before the device connects?

Starting the tray or menu bar application is separate from preparing and connecting Remote MCP. First startup may need to resolve the required agent version and install its runtime package. Allow the connection to finish before sending commands. A yellow indicator means it is connecting; green means connected; red means stopped or failed.

If the connection does not complete, check that internet access is available and use **Device** to restart it. For persistent failures, generate a report.

## What should I test during the beta?

Use a non-critical computer or a disposable test environment with independent access.

- Installation with normal security protections enabled.
- Migration from the terminal and preserved device ID and login.
- Remote file and terminal operations with only Launcher managing the agent.
- Computer restart followed by OS sign-in, automatic startup and reconnection.
- Recovery after a temporary network interruption or sleep and resume.
- Automatic update and reconnection when a newer release becomes available.
- Connection stability during normal work.

A short report about what worked and what did not is useful. For failures, include your operating system, Launcher and Remote MCP versions, approximate time, reproduction steps and relevant sanitized logs.

## How do I report a problem?

Open Launcher **Settings** and choose **Generate report**. You can save the diagnostic report or send it to support. Review any information you share and remove sensitive details.

Contact [support@desktopcommander.app](mailto:support@desktopcommander.app) or reply to your beta invitation.

If a command is blocked by a security restriction, keep the restriction enabled. Share a sanitized reproduction and the Remote MCP version rather than disabling protection. See [Tool call blocked by safety checks](/troubleshooting/tool-call-blocked-by-safety-checks).
