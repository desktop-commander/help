---
title: "What is Context Commander?"
sidebarTitle: "What it is"
description: "Context Commander saves your ongoing projects, so a new chat or another AI app can continue them. It uses your Desktop Commander account and needs no computer."
order: 1
related:
  - /context-commander/connect-context-commander
  - /context-commander/saved-projects-and-connected-apps
  - /getting-started/what-is-desktop-commander
---

# What is Context Commander?

Context Commander keeps your ongoing projects, so you can continue them in a new chat or another AI app without explaining everything again. It is part of Desktop Commander and uses the same account.

## What it saves

For each project, Context Commander keeps:

- The project's name and goal
- Its tasks, each marked to do, in progress, blocked or done
- Checkpoints: what was finished, what was decided and why, what is blocked and what comes next

When you continue in a new chat, the AI loads the goal, the latest checkpoint, the open tasks and recent decisions. Then it picks up from there.

## When it saves

The AI saves to Context Commander only when you ask, or when it offers and you agree. It doesn't start tracking a project until you say yes.

You can ask at any time, for example "Save where we stopped." Good moments are when you made a decision, finished a piece of work or are about to stop for the day.

## How it works with Desktop Commander

Desktop Commander works on your computer. Context Commander remembers where your projects stand. You can use either one on its own, or both in the same chat.

|  | Desktop Commander Remote | Context Commander |
| --- | --- | --- |
| What it does | Reads and edits files, runs commands and searches on your computers | Saves your projects, tasks, decisions and next steps |
| Needs a computer connected | Yes | No |
| Can open your files or run commands | Yes | No |
| Server URL | `https://mcp.desktopcommander.app/mcp` | `https://mcp.desktopcommander.app/mcp/context` |
| Account | Your Desktop Commander account | The same account |

They are separate connections. Adding Desktop Commander to an AI app doesn't add Context Commander, and adding Context Commander doesn't add Desktop Commander. You approve each one on its own, and you can disconnect one without touching the other.

## Does it count toward my tool call limit?

No. Context Commander calls don't count toward your Desktop Commander [monthly tool call limit](/account-billing/plans-and-tool-call-limits).

## Which AI apps can use it?

- **ChatGPT.** Context Commander is in [ChatGPT's Plugin Directory](https://chatgpt.com/plugins/plugin_asdk_app_6b17f7e2dae8819196dbe5c1809802cc).
- **Claude.** Add it as a custom connector.
- **Other AI apps.** Any app that supports remote MCP connectors with sign-in.

For the steps, see [How do I connect Context Commander to ChatGPT, Claude or another AI app?](/context-commander/connect-context-commander)

To see, download or delete what it saved, and to read what we store, see [How do I manage my saved projects and connected AI apps?](/context-commander/saved-projects-and-connected-apps)
