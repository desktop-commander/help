---
title: 'Why does Desktop Commander say "Command not allowed"?'
sidebarTitle: "Command not allowed"
description: "Find out why a command was blocked, when you can run it once, and how to report a command-check error without changing your security settings."
order: 6
related:
  - /security-privacy/use-safely-limit-access
  - /troubleshooting/tool-call-blocked-by-safety-checks
  - /devices/connect-computer
---

# Why does Desktop Commander say "Command not allowed"?

Desktop Commander stopped the terminal command on your computer before running it. Either the command matches your blocked commands list, or Desktop Commander could not finish checking it. This is different from a safety block in ChatGPT or an operating system permission error.

You do not need to turn off your security settings to investigate the error. For an eligible command that matches your own blocked commands list, you may be able to review it and allow it once.

## What does the error mean?

Ask your AI to show the original Desktop Commander error, not just its summary.

| What you see | What it means |
| --- | --- |
| `Command not allowed: "sudo" is in the blockedCommands setting.` | Desktop Commander identified a command on your blocked commands list. |
| `Command not allowed: the check for blocked commands failed (...), so nothing was run.` | Desktop Commander could not finish validating the command. No command was started. |
| `Not run yet: this command is waiting for the user to confirm it` | A command was blocked and a one-time review may be available. |
| `Command not allowed` or `INVALID_ARGUMENT — Command not allowed` | Older versions or some AI clients may show a shorter error without the matched rule or the reason. |
| `Path not allowed` | A file or folder is outside your allowed directories. |
| `This tool call was blocked by OpenAI's safety checks` | OpenAI stopped the request before it reached Desktop Commander. See [the separate article about OpenAI safety checks](/troubleshooting/tool-call-blocked-by-safety-checks). |

A device can be online and file reads can work normally even when a terminal command is refused. If the original response says nothing ran, a device name or an "executed on device" note at the end of the response does not by itself mean the command executed.

## Check your version and settings

Ask the AI:

> Show my Desktop Commander version, operating system, default shell and blocked commands list. Do not change any settings or retry the command.

If you use Remote, specify the computer where the error occurred. The blocked commands list is saved separately on each computer.

Update to the latest version before investigating a suspected false positive. One-time command review requires Desktop Commander **0.3.6 or newer**, an AI client that supports interactive review panels, and the feature to be available for your connection.

- **Remote:** update the agent on the affected computer using your usual [setup method](/devices/connect-computer). If you start it with the latest package, stop it when no work is running and start it again. If you have a version-pinned service or manual installation, update that installation too; restarting a pinned old version will not update it.
- **Local MCP:** restart the AI app if your installation updates automatically. For a manually installed or pinned copy, follow the update instructions for your [installation method](/local-mcp/install-claude-desktop-cowork-claude-code).

If you have more than one agent running on the same computer, make sure your intended installation is the one handling requests. An older copy can cause intermittent errors even after you have updated another copy. Check how the computer starts Desktop Commander and avoid running duplicate agents.

## Review and run an eligible blocked command once

One-time review lets you decide whether to allow a specific command that matches your own Desktop Commander blocklist, without removing that command from the list.

This feature is not available for every connection yet. Remote availability also depends on the rollout and your AI app. A newer agent alone does not guarantee that the panel will appear.

1. When a supported command is blocked, the AI may open a review panel. If it says the command is waiting for your confirmation but you see no panel, ask it to show the Desktop Commander review for that command, if available.
2. Read the command and expand its details. Make sure it is exactly what you intend to run on the intended computer.
3. If you understand and accept what the command does, choose **Run once** (Remote) or **Allow once & Run** (local MCP). Otherwise choose **Cancel**.
4. Check the result in the panel. Your AI app may ask you to send a follow-up message before the assistant sees the result.

![Example Remote review panel showing a blocked command, Run once and Cancel](/images/troubleshooting/command-review-remote.png)

*Example of the Remote review panel using an illustrative command. Your AI app may style it differently.*

The blocked commands list stays unchanged. A new ordinary request for the same blocked command is checked against that list again.

This is not a permanent approval, a change to your operating system privileges, or permission to ignore an AI provider's safety checks. It is not available for a command whose validation failed or a file outside your allowed folders.

If the panel is missing, disabled or expired, do not ask the AI to work around the block. Check the version and whether your client supports the feature. If an approval expired, ask for a fresh review when appropriate. If the result is uncertain, check whether the command ran before taking any further action.

A past refusal is not an approval request. If the original review is gone, use the original error and relevant local activity records to diagnose it. A review cannot recover lost call arguments.

## What if I want to change my blocked commands?

In local MCP, the review panel may offer **Edit blocked commands**. You can also ask to inspect your Desktop Commander settings.

Changing the list affects future commands on that computer, not just the current operation. Keep the entries you want to remain blocked. See [Safety and access limits](/security-privacy/use-safely-limit-access) for how to manage those settings.

## What if a harmless command is blocked?

Sometimes a command checker can misinterpret part of a script as a command, or fail to read otherwise valid syntax. We have received reports involving quoted Python code in Bash, PowerShell scripts, Windows Subsystem for Linux (WSL), and PowerShell validation timeouts.

A matched rule does not always prove that the named executable was actually going to run. A failed check is a different situation: Desktop Commander could not complete its validation, so it leaves the command blocked.

Newer versions improved shell parsing, including some false positives in earlier versions. Updating may resolve your problem, but not every reported parser issue is fixed. Update Desktop Commander and report the issue if it persists. Do not remove a blocked command just to fix a suspected parser error, or disguise the command to get around the check. We need the original error and a safe example to investigate.

## Report a command block or suspected false positive

See [how to contact Desktop Commander support](/support/). Include:

- Your Desktop Commander version, Local MCP or Remote, AI app, operating system and shell.
- The affected computer (for Remote), and the date, time and time zone of the refusal.
- The exact original error, including any named blocked rule or validation error.
- What you were trying to do, and a short, non-sensitive example that illustrates the problem, preserving relevant quotes and line breaks.
- Whether a review panel appeared, which buttons were available and what happened when you used it. A screenshot is helpful.

You can ask the AI to show the relevant recent Desktop Commander tool call or inspect the local activity log described in [Safety and access limits](/security-privacy/use-safely-limit-access#see-what-the-ai-did). Older releases may not contain the full error or matched rule. We cannot always reconstruct an old rejection from our servers.

Never post passwords, API keys, access tokens, private project files or complete unredacted logs in a public GitHub issue or Discord message. If needed, support can discuss a safe way to share more details privately.

You do not need to retry a potentially harmful command to report a problem.
