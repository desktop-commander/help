---
title: "What can Desktop Commander Remote do, and what can't it do?"
sidebarTitle: "What Remote can and can't do"
description: "Remote works with files and the terminal. It can't control your browser or screen, wake a computer or move large files itself. What to do instead."
order: 4
related:
  - /getting-started/what-can-i-do
  - /getting-started/compare-to-other-tools
  - /security-privacy/use-safely-limit-access
---

# What can Desktop Commander Remote do, and what can't it do?

Desktop Commander Remote lets your AI app work with files and run terminal commands on your computers. It doesn't show or control your screen, browser, mouse or keyboard, and it only reaches a computer that is on and running Desktop Commander.

## What can Desktop Commander Remote do?

These are its capabilities. The sections below cover its limitations and what to do instead.

On every computer you connect, the AI can:

- Read, write, edit, move and search files and folders, including Excel files, PDFs and images
- Run terminal commands and scripts, and keep long running processes going
- See and stop running programs and processes
- Fetch public web pages
- Work on several computers in one chat. Tell it which one, for example "Use my MacBook"

For examples and prompts, see [What can I do with Desktop Commander?](/getting-started/what-can-i-do)

## Can it control my Chrome browser or existing browser tabs?

No. Desktop Commander can't see or control the browser windows and tabs you already have open, and it can't use the sessions you are signed in to in Chrome, Edge or another browser. It has no tools for the browser's graphical interface.

The AI can start a program with a terminal command, for example open a page in a new Chrome tab, but it can't see the page or click in it. To read a public web page, ask the AI to fetch it instead.

## Can I see my screen or share it live?

No. Desktop Commander has no live screen sharing and no screen view. It has no mouse or keyboard control, and it can't click in the graphical interface (GUI) of apps on Windows, Mac or Linux. For work that means clicking through app windows, remote desktop tools are the better choice. See [How does Desktop Commander compare to other tools?](/getting-started/compare-to-other-tools)

The AI can sometimes take a single screenshot with a terminal command and then open the image file. On a Mac this needs the Screen Recording permission. See [Why does my Mac ask for Accessibility, Full Disk Access or Screen Recording?](#why-does-my-mac-ask-for-accessibility-full-disk-access-or-screen-recording)

## Can it transfer files between my devices?

Not with a built in transfer. When both computers are online, the AI can read a text file on one and write it on the other in the same chat. This works for scripts, notes and settings files.

For large or binary files, such as zip archives, videos, photos or installers, ask the AI to use something both computers can reach:

- A shared folder that syncs, such as a cloud drive folder on both computers
- A shared network folder
- `scp` or `rsync` over SSH, if one computer can reach the other

There is also no built in way to save a file you attached in the chat onto your computer. For anything bigger than a short text file, put the file in a synced folder, or ask the AI to download it on the computer from a link.

## Can it wake up a sleeping computer or use Wake on LAN?

No. Desktop Commander reaches a computer only while it is on, awake and running Desktop Commander. It can't wake a sleeping computer or turn on one that is off.

To keep a computer reachable:

- Set your power settings so it doesn't sleep. On a Mac, Desktop Commander keeps the computer awake while it runs
- Start Desktop Commander automatically. On Windows and Mac, [Launcher](/devices/launcher-faq) starts it when you sign in. On Linux, use a service, see [How do I connect a Linux server or headless machine?](/devices/connect-linux-server)

If your computer supports Wake on LAN, another computer on the same network that stays on can send the wake signal, and the AI can do that from the computer that is on. After it wakes, Desktop Commander must start on the sleeping computer again before the AI can reach it.

## Why does my Mac ask for Accessibility, Full Disk Access or Screen Recording?

Working with files in your home folder and running commands usually doesn't need these. macOS asks for them when the AI does more:

- **Full Disk Access:** for protected places, such as Mail and Messages data, Time Machine backups or some external drives
- **Accessibility:** for controlling other apps' windows, for example with AppleScript
- **Screen & System Audio Recording:** for taking screenshots

macOS gives these permissions to the app that runs Desktop Commander, not to Desktop Commander itself. If you started it in Terminal, give them to **Terminal** (or to iTerm, if you use that). If you use Launcher, give them to **Desktop Commander Launcher**.

1. Open **System Settings** and choose **Privacy & Security**.
2. Open **Full Disk Access**, **Accessibility** or **Screen & System Audio Recording**.
3. Turn on Terminal or Launcher. If it isn't in the list, click **+** and add it from Applications.
4. Quit Terminal completely (Cmd+Q), open it again and run the setup command again. With Launcher, quit it and open it again. The permission works only after the restart.

Only turn these on if you want the AI to do that work. Accessibility lets it control any app on your Mac.

## Can I rename a connected device?

The name in your device list is your computer's name. You can't change it in the dashboard. Change the computer's name, then start Desktop Commander again, and the device keeps its place in the list with the new name.

- **Windows:** **Settings** › **System** › **About** › **Rename this PC**, then restart the computer
- **Mac:** **System Settings** › **General** › **Sharing**, then change **Local hostname**
- **Linux:** run `sudo hostnamectl set-hostname new-name`

A phone connected with Termux shows up as `localhost`. See [How do I connect an Android phone?](/devices/connect-android-phone)
