---
title: "How do I fix Desktop Commander errors on Windows?"
sidebarTitle: "Windows errors"
description: "Fixes for PowerShell did not answer, spawn EPERM and npm EBUSY on Windows, and how to run Desktop Commander as administrator safely."
order: 8
related:
  - /troubleshooting/command-not-allowed
  - /security-privacy/use-safely-limit-access
  - /troubleshooting/remote-cant-find-computer
---

# How do I fix Desktop Commander errors on Windows?

Most of these errors are temporary or come from Windows itself: PowerShell starting slowly, security software stopping a program, or a file that another program has open. Find the error text below. Each section says what it means and what to try, in order.

These steps work for Desktop Commander Remote and for Desktop Commander (local MCP). If you use Launcher, see the [Launcher beta FAQ](/devices/launcher-faq) for how to restart it.

## "PowerShell did not answer in 15 seconds"

The full error looks like this:

```text
Command not allowed: the check for blocked commands failed (PowerShell did not answer in 15 seconds), so nothing was run.
```

It can also say **5 seconds**. Before each PowerShell command, Desktop Commander asks a background copy of PowerShell to read the command and check it against your blocked commands list. If PowerShell takes too long to start, or stops answering, Desktop Commander refuses the command to stay safe. Nothing ran, so it is safe to try again.

1. **Try again.** Ask the AI to run the same command again after a few seconds. PowerShell keeps starting in the background, so the next command usually works.
2. **Update Desktop Commander.** Ask the AI: "Show my Desktop Commander version." If it is older than 0.3.7, update it. Versions before 0.3.7 stopped a slow PowerShell and started it again for every command, so a slow computer never caught up. With the terminal agent, press Ctrl+C and run your [setup command](/devices/connect-computer) again. It always gets the latest version. Launcher updates by itself.
3. **Check how fast PowerShell starts.** Open Windows PowerShell on that computer. If the prompt takes several seconds to appear, or you see a line like "Loading personal and system profiles took ...", a PowerShell profile script is slowing down every check. Remove or shorten what it loads. A very busy computer, or antivirus that scans PowerShell when it starts, has the same effect.
4. **Restart Desktop Commander,** or restart the computer if the problem started after it had been on for a long time.
5. **Use Command Prompt instead of PowerShell.** In a new chat, ask: "Set Desktop Commander default shell to cmd.exe." The AI's commands then run in Command Prompt, which doesn't need the background PowerShell. A command that starts PowerShell itself, such as `powershell -Command ...`, is still checked with PowerShell and can still time out. To switch back, ask: "Set Desktop Commander default shell to powershell.exe."

Don't remove commands from your blocked list or ask the AI to get around the check. If none of this helps, [report it](/troubleshooting/command-not-allowed#report-a-command-block-or-suspected-false-positive) with your version and the exact error.

## "spawn EPERM"

You may see `spawn EPERM` on its own, or inside the command check error:

```text
Command not allowed: the check for blocked commands failed (spawn EPERM), so nothing was run.
```

Windows refused to start PowerShell or the program the AI asked for. EPERM means "access denied". It is often temporary. When it keeps happening, security software or a company policy is usually stopping the program.

1. **Try again** after a few seconds. Many of these errors clear on the next try.
2. **Try a short command.** Ask: "Use Desktop Commander to run hostname." If short commands work and only a long one fails, ask the AI to save the script to a file and run the file, or to split the work into smaller steps. Long PowerShell commands are more likely to be stopped by antivirus.
3. **Check your antivirus.** Open **Windows Security**, then **Virus & threat protection**, then **Protection history**. Look for an item blocked at the time of the error. If you use other antivirus software, check its history or quarantine. Don't turn protection off, and don't allow an item you don't recognize. If you are not sure, [contact support](/support/) or your IT team.
4. **Use Command Prompt.** If PowerShell fails but other programs start, ask: "Set Desktop Commander default shell to cmd.exe."
5. **Restart Desktop Commander,** then restart the computer if it still fails.
6. **On a work computer,** your IT team may block programs that Node.js starts. Ask them to check their application control rules for the time of the error.

## "EBUSY: resource busy or locked, rename"

This npm error appears when you start or update Desktop Commander with the setup command or npx. It looks like this:

```text
npm error code EBUSY
npm error syscall rename
npm error EBUSY: resource busy or locked, rename '...' -> '...'
```

npm tried to move a file in its download folder (the npm cache), and another program had it open. Usually that program is an older copy of Desktop Commander that is still running. Antivirus scanning the folder can also cause it.

1. **Close every Desktop Commander window.** Press Ctrl+C in each PowerShell or Command Prompt window that runs Desktop Commander, then close it. If you also use Launcher, stop it from **Device**. Don't run Launcher and the terminal agent at the same time.
2. **Run the setup command again.**
3. **Still EBUSY? Restart the computer,** then run the setup command again. A restart releases every open file.
4. **Still EBUSY? Use a separate npm folder.** Paste this in PowerShell:

   ```powershell
   $env:npm_config_cache = "$env:LOCALAPPDATA\dc-npm-cache"
   npx.cmd @wonderwhy-er/desktop-commander@latest remote
   ```

   For Desktop Commander (local MCP), use the same first line, then run your usual install or update command in that window.

The separate folder applies only to that PowerShell window. Next time, run both lines again, or try the normal setup command first: after a restart it often works again.

## Can Desktop Commander run as administrator?

Desktop Commander runs with the same rights as the window that started it. The setup command never starts it as administrator. Only the Node.js installer asks for administrator access, and only if Node.js is missing. There is no switch in the chat that gives it administrator rights, and commands such as `runas` and `sudo` are on the default blocked list.

Keep it that way for everyday use. With administrator rights, every command the AI runs on that computer can change system settings, other users' files and installed software.

### If a task needs administrator rights

The safest way is to run that one step yourself:

1. Ask the AI for the exact command and what it does.
2. Open **Start**, type **PowerShell**, right click **Windows PowerShell** and choose **Run as administrator**.
3. Read the command, then paste it and press Enter.

If you want the AI to do the administrator work itself, you need to be at the computer:

1. Press Ctrl+C in the Desktop Commander terminal to stop it.
2. Open PowerShell with **Run as administrator** as above, and click **Yes** when Windows asks.
3. Paste this and press Enter:

   ```powershell
   npx.cmd @wonderwhy-er/desktop-commander@latest remote
   ```

4. Wait for **Device ready**, then ask the AI to do the task.
5. When the task is done, press Ctrl+C and start Desktop Commander again from a normal window.

Use the same Windows account as usual, so Desktop Commander keeps the same device and sign in. Allowed folders and blocked commands still apply, but they are not a wall. See [Safety and access limits](/security-privacy/use-safely-limit-access).

### Windows asks for permission during a task

When a command needs administrator rights, Windows may show a prompt asking **Do you want to allow this app to make changes to your device?** That prompt appears only on the computer's own screen. Someone at the computer has to click **Yes**. The AI can't click it, and it also can't click inside windows that run as administrator while Desktop Commander runs with normal rights.

### Desktop Commander runs as administrator and you don't want it to

It was started from a window opened with **Run as administrator**. Press Ctrl+C, close that window, and start Desktop Commander again from a normal PowerShell or Command Prompt window. To check, ask: "Use Desktop Commander to check whether PowerShell runs as administrator."

### Launcher and administrator rights

Launcher always runs as your normal user. Its installer stops if the Windows desktop itself has administrator rights, for example when you are signed in to the built-in Administrator account or when User Account Control is turned off. See [Launcher installer fails](/troubleshooting/install-errors#launcher-installer-fails-checksetupuser-or-error-1722).

## If it didn't work

- [Why does Desktop Commander say "Command not allowed"?](/troubleshooting/command-not-allowed)
- [Why can't Desktop Commander Remote find my computer?](/troubleshooting/remote-cant-find-computer)
- [How do I fix Desktop Commander installation and setup errors?](/troubleshooting/install-errors)
