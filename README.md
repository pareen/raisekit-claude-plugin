# RaiseKit for Claude

RaiseKit is a fundraising CRM for founders raising a round, with a directory of venture funds and their partners. This plugin bundles the RaiseKit connector with five ready-made fundraising routines, so Claude can help you find investors, keep your pipeline current, prepare for meetings, wrap up after them and draft follow-ups. Claude can also write your company.md from what it already knows about your startup and match investors from it.

## What it includes

- **RaiseKit connector** (`https://raisekit.co/api/mcp`): a remote MCP server over Streamable HTTP. You sign in to your own RaiseKit account with OAuth the first time you connect.
- **Weekly raise standup**: reviews what moved, committed versus target, and which investors are overdue or stale, then ends with your top 3 actions for the week.
- **First meeting prep**: pulls the investor's RaiseKit dossier and fund profile and writes a one-page brief with thesis, portfolio, what they pass on, how to pitch them and likely questions.
- **Investor fit**: checks how well one investor or fund fits your company before any outreach and gives an honest verdict backed by the tool results.
- **After the meeting**: turns your notes from an investor meeting into a logged interaction, a next action and a follow-up draft for you to review.
- **Follow-up sweep**: finds investors who are overdue or have gone quiet and drafts a short follow-up for each, for you to edit and send yourself.

## Requirements

- Free to install and connect. You need a [RaiseKit](https://raisekit.co) account. The free account has usage limits, and term-sheet review needs a paid plan.
- For the Gmail and Calendar steps, your own Gmail and Google Calendar connectors in Claude. They are optional.

## What it reads, writes and sends

- The skills call only the RaiseKit connector, plus your Gmail or Calendar connector when you have connected them.
- RaiseKit reads your pipeline, contacts, uploaded decks and term sheets, and the investor directory. It writes pipeline changes, logged interactions and drafts to your RaiseKit workspace.
- Nothing is sent to investors automatically. Drafts wait for your approval, and you send from your own inbox.
- RaiseKit does not run an AI model of its own; Claude does the writing and review work.

## Setup

1. Install the plugin.
2. Open the plugin and connect **RaiseKit** under Connectors. Sign in to RaiseKit when prompted.
3. Ask Claude "Run my weekly raise standup" or "Prep me for my next investor meeting."

## Support

Questions or problems connecting: support@raisekit.co. Privacy: https://raisekit.co/privacy. Terms: https://raisekit.co/terms.

RaiseKit's output is general fundraising information and is not professional legal advice.
