---
title: "How do the Free and Pro plans and tool call limits work?"
sidebarTitle: "Plans and limits"
description: "Compare Free and Pro, check your monthly usage on Free, and find out why the Usage page is missing on Pro."
order: 1
related:
  - /troubleshooting/usage-limit-after-upgrading
  - /account-billing/renewals-cancellations-refunds
  - /account-billing/invoices-receipts-taxes-payments
---

# How do the Free and Pro plans and tool call limits work?

Desktop Commander Remote has a Free plan and a Pro plan.

|  | Free | Pro |
| --- | --- | --- |
| Price | $0 | $20 a month plus tax |
| Tool calls | Monthly limit | Unlimited |
| AI apps | ChatGPT, Claude and any MCP client | ChatGPT, Claude and any MCP client |
| Support | Community | Priority support, including chat |

Your Desktop Commander plan is separate from your ChatGPT or Claude subscription. You keep using your AI app as usual, and Desktop Commander handles the connection to your computer.

## What counts as a tool call

Every time the AI does something on your computer, such as reading a file, running a command or searching a folder, that is one tool call. A big task can take hundreds of them.

- A call counts when it reaches your computer and finishes, even if the command itself returns an error
- Calls that fail because of a lost connection or a timeout don't count
- A few small tools don't count, such as checking your usage or stopping a process

## How the monthly limit works

Only Free accounts with a monthly limit see **Usage**. Sign in at [mcp.desktopcommander.app](https://mcp.desktopcommander.app/) and open **Usage**. The page and the sidebar show the percentage of your limit you've used. The dashboard doesn't show exact tool call counts.

You can also ask in chat, "How much Desktop Commander usage do I have left?"

- You'll see a warning in chat when you've used 80% of your monthly limit
- At the limit, tool calls pause until the next reset or until you upgrade
- Your usage resets on the 1st of every month at 00:00 UTC

## Why can't I see Usage in my dashboard on the Pro plan? {#where-did-usage-go-on-pro}

Pro includes unlimited tool calls, so the dashboard no longer shows the **Usage** page or the tool call counter in the sidebar. An old link to **Usage** opens **Devices**. You can confirm your plan under [Plan & Billing](https://mcp.desktopcommander.app/billing).

If you used the counter to check on a chat, **Online** in **Devices** means your computer is connected. It doesn't tell you whether the chat is still sending tool calls.

## Upgrade to Pro

1. Sign in at [mcp.desktopcommander.app](https://mcp.desktopcommander.app/) with the email you use in ChatGPT or Claude.
2. Open [Plan & Billing](https://mcp.desktopcommander.app/billing) and choose Pro.
3. Complete checkout. Tax is calculated from your billing details.

Pro applies only to the account you upgrade. If you still see the limit after paying, see [Why do I still see the usage limit after upgrading to Pro?](/troubleshooting/usage-limit-after-upgrading)

## Cancel Pro

Open [Plan & Billing](https://mcp.desktopcommander.app/billing) and click **Cancel subscription**. You keep Pro until the end of the period you paid for, then your account moves to the Free plan.
