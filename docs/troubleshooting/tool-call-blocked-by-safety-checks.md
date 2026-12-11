---
title: "Why was my tool call blocked by OpenAI's safety checks?"
sidebarTitle: "Blocked by safety checks"
description: "For Desktop Commander Remote in ChatGPT: ChatGPT sometimes blocks legitimate tool calls before they reach your computer. What to try and how to report it."
order: 4
related:
  - /troubleshooting/chatgpt-doesnt-use-desktop-commander
  - /security-privacy/use-safely-limit-access
  - /troubleshooting/command-not-allowed
---

# Why was my tool call blocked by OpenAI's safety checks?

This article is for Desktop Commander Remote users in ChatGPT.

This message comes from ChatGPT, not from Desktop Commander. OpenAI checks tool calls before they are sent, and sometimes blocks legitimate work. A blocked call never reaches your computer, so nothing ran.

## What you see

> This tool call was blocked by OpenAI's safety checks. Please double check what you are sending.

It only happens in OpenAI apps, like ChatGPT. We've reported it to OpenAI; there is no date for a fix yet.

## Review and run the blocked call

After a block, the AI can open a Desktop Commander review panel that shows you the blocked call.

- The panel shows the exact call: the command, file or setting it uses.
- **Run** sends that call once. **Cancel** stops it, and nothing runs.
- After Run, the result goes back to the AI and it continues your task.
- If the panel says the call may or may not have run, check before running it again.

Check the call before you press Run. ChatGPT checks the call again when you press Run, so it can still be blocked. If it is, try the steps below.

## Other things to try

- **Explain the goal.** Tell the AI what you're trying to do and why, then ask it to try again
- **Go step by step.** Ask the AI to split the task into smaller steps
- **Start a new chat.** Blocks sometimes stay in one conversation
- **Keep secrets out of commands.** Don't put passwords, API keys or tokens directly in a command
- **Run that one step yourself.** If the same step keeps getting blocked, run it in your own terminal and paste the result into the chat

Don't ask the AI to disguise or encode commands to get past the check.

## Report it to OpenAI

If you think OpenAI’s safety checks blocked a legitimate tool call, you can report it directly to OpenAI.

1. In ChatGPT, give the blocked response a thumbs down and describe it as a “suspected false positive security block.” You can also contact OpenAI Support through the [Help Center](https://help.openai.com/en/articles/6614161-how-can-i-contact-support).
2. In Codex, use /feedback in the conversation where the block occurred.

You don’t need to repeat the blocked action to report it.

## Different messages

These come from Desktop Commander on your computer, not OpenAI:

- **"Command not allowed"**: the command matched your blocked commands list, or the command check failed
- **"Path not allowed"**: the file is outside your allowed folders

These can also appear after you press Run in the OpenAI-block review panel. Desktop Commander still checks the command on your computer. Eligible device-side blocklist matches may have a separate **Run once** review. See [Why does Desktop Commander say "Command not allowed"?](/troubleshooting/command-not-allowed).

See [How do I use Desktop Commander safely and limit its access?](/security-privacy/use-safely-limit-access) to change them.

A prompt asking "Allow ChatGPT to use …?" with Allow once, Always allow and Deny is not a block. It's ChatGPT asking for your OK. Choose Allow once to send that call.

## FAQs

**Can I recover or review a previously blocked tool call?**

If OpenAI blocked a tool call before it reached Desktop Commander, we cannot recover its original arguments or rejection details. The review panel works best right after the block, in the same conversation. Desktop Commander does not store review requests for later recovery.

**What information can Desktop Commander retrieve about a blocked call?**

When OpenAI blocks a tool call before it reaches Desktop Commander, we don’t keep the blocked call's details, and can't retrieve them later. We cannot retrieve its arguments, provide a request or correlation ID, determine why it was blocked, or link it to an OpenAI support case.

In some cases, our review-related records may indicate that OpenAI reported a safety block, but they do not provide further insight into the reason for the block or how to resolve it.

Local Desktop Commander logs may help establish whether a call reached your computer, but a missing log entry alone does not prove that OpenAI blocked it.

**Why is the review panel missing or unavailable?**

The review panel requires the AI to pass the original OpenAI safety error to Desktop Commander. Its visibility also depends on whether your AI client supports displaying interactive panels.

If the AI reports the panel has opened but you cannot see it, or if the panel disappears after refreshing or switching conversations, there is currently no supported way to restore a lost review panel. If you experience this, please let us know your:

- Browser and browser version, if applicable
- Operating system
- AI client (ChatGPT, Codex, etc.)
- Device type (desktop, mobile or tablet)
- Whether the panel never appeared or disappeared afterwards
- A screenshot, if available

If you are unsure whether a reviewed operation was executed, verify its outcome before attempting it again.

**Does a safety block restrict my entire project, account or future tool calls?**

A safety block does not create a permanent restriction in Desktop Commander on your account, device or project. However, we have observed that refusals can persist within the same AI conversation.

Starting a new conversation may help with continuing other legitimate work, but OpenAI's safety checks will still apply.

**Can Desktop Commander approve, unblock or whitelist my operation?**

No. OpenAI controls these safety checks. Desktop Commander cannot override them, pre-approve operations or provide a special authorization or maintenance mode to bypass them.

Even when you press Run in the review panel, OpenAI checks the tool call again.

**How can I tell whether OpenAI or Desktop Commander blocked my tool call?**

The original error message is the best indicator:

- **“This tool call was blocked by OpenAI's safety checks”** comes from OpenAI.
- **“Command not allowed”** comes from Desktop Commander's command security checks.
- **“Path not allowed”** comes from Desktop Commander's folder access restrictions.

If the AI only describes the error, ask it to provide the exact original error message, if available.

An AI refusal or an operating system permission error does not necessarily mean a tool call was blocked by OpenAI.

**How do I report a suspected false positive?**

Suspected false positives need to be [reported directly to OpenAI](https://desktopcommander.app/help/troubleshooting/tool-call-blocked-by-safety-checks#report-it-to-openai), as Desktop Commander cannot investigate or override OpenAI's safety decisions.

If available, include the original error message, date and time with your time zone, a brief description of the intended operation and the affected conversation link.

You don't need to repeat the blocked action to report it.
