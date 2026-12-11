---
title: "Why can ChatGPT read my files but not edit them or run commands?"
sidebarTitle: "Can't edit or run commands"
description: "For Desktop Commander Remote in ChatGPT: ChatGPT can read files but says the write, edit or terminal tools are missing. How to get them back."
order: 5
related:
  - /troubleshooting/chatgpt-doesnt-use-desktop-commander
  - /troubleshooting/tool-call-blocked-by-safety-checks
  - /security-privacy/use-safely-limit-access
---

# Why can ChatGPT read my files but not edit them or run commands?

This article is for Desktop Commander Remote users in ChatGPT.

Sometimes ChatGPT gives a chat only the Desktop Commander tools that read. It can list folders and read files, but it can't create or edit files or run terminal commands. Your computer and your Desktop Commander account are fine: this happens inside one ChatGPT chat. Selecting Remote Desktop Commander in the chat usually brings the tools back.

## What you see

- ChatGPT says the write, edit or terminal tools are missing, or that it only has read-only tools
- It can list folders and read files, but won't create, edit or move files, or run commands
- It says tools like `start_process`, `write_file` or `edit_block` aren't available
- It works in some chats but not in this one

## Fix: select Remote Desktop Commander in the chat

1. In the message box, pick **Remote Desktop Commander** from the apps or tools menu: click the **+** button next to the message box or type **@**, then find and select **Remote Desktop Commander**. If neither option is available in your ChatGPT, name the app at the start of your message: “Use Remote Desktop Commander to …”
2. Send a small test that writes, for example: "Use Remote Desktop Commander to create a file called dc-test.txt in my Downloads folder with the text hello, then delete it."
3. If ChatGPT asks whether to allow the action, choose **Allow**.

If the test works, continue your task in the same chat.

## If the tools are still missing

1. **Start a new chat** and select Remote Desktop Commander before your first message. One chat can lose the write tools while others keep them.
2. **Try the other ChatGPT app.** If you use the website, try the desktop app, or the other way around.
3. **Check the connection.** Your computer shows **Online** at [mcp.desktopcommander.app](https://mcp.desktopcommander.app/), and Desktop Commander is connected in ChatGPT under Settings › Apps › Remote Desktop Commander. If your computer is offline, see [Why can't Desktop Commander Remote find my computer?](/troubleshooting/remote-cant-find-computer)

Asking again in the same chat rarely helps. If ChatGPT keeps saying the tools are missing, move to a new chat.

## Good to know

- **Updating Desktop Commander doesn't change this.** It happens on every version, including the latest, so it isn't fixed by an update or a reinstall.
- **It isn't a Desktop Commander setting.** Your own limits show different messages: "Path not allowed" means the file is outside your allowed folders, and "Command not allowed" means Desktop Commander refused a terminal command during its command check. See [Command not allowed](/troubleshooting/command-not-allowed) and [Safety and access limits](/security-privacy/use-safely-limit-access)
- **Screen, mouse and browser control aren't part of Desktop Commander.** It works with files and the terminal. If ChatGPT says screenshot, mouse, keyboard or browser tools are missing, that's expected.
- If ChatGPT doesn't use Desktop Commander at all, see [Why doesn't ChatGPT use Desktop Commander?](/troubleshooting/chatgpt-doesnt-use-desktop-commander). If a tool call was blocked, see [Why was my tool call blocked by OpenAI's safety checks?](/troubleshooting/tool-call-blocked-by-safety-checks)
