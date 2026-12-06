# Creativity strategist (Claude plugin)

Turns Claude into your creative strategist, working from your Creativity data.

## What is inside

- **Nine creative strategy skills**, which Claude uses on its own when a question calls for them:
  Brand Intake, Creative Analysis, Review Audit, Creative Research, Creative Strategy Engine, Hook Writing,
  Hook Tactics, Creative Mechanics and Visual Formats. They are the Creativity edition of an
  MIT-licensed method (see `LICENSE`).
- **The Creativity connector skill**, which maps the method to your data and ends every analysis with
  three next steps you can pick.
- **Six commands**: `/strategy-run` (the whole method, one step at a time), `/audit`,
  `/daily-check`, `/weekly-review`, `/monthly-review` and `/research`.
- **The Creativity connector** (`.mcp.json`), which reads every workspace you own or administer: your Meta ad performance,
  your creatives with their images, AI tags, transcripts and comments, your saved reports and the help
  center and, where your workspace's Feed is open, competitor ads from Feed. Other competitor research runs on
  Claude's own web search. Nothing changes in Meta. It changes only your saved reports, and sends feedback to
  Creativity's team when you ask.

## Install

Plugins need a paid Claude plan. Install from this repository and the plugin stays up to date.

**Claude Code:**

```
/plugin marketplace add chalawdotcom/creativity-plugin
/plugin install creativity-strategist@creativity
```

Then turn on updates: `/plugin`, Marketplaces, creativity, Enable auto-update.

**Claude desktop, Cowork and claude.ai:** open Customize, then Plugins, press Add, then Add marketplace,
and enter `chalawdotcom/creativity-plugin`. Install Creativity strategist, and turn on Sync automatically.

When Claude asks, connect Creativity, sign in and press Allow. If you already added Creativity as a
connector, it keeps working as it is.

**Installed the file from Creativity before?** That copy does not update: remove it in Customize →
Plugins, then add the plugin as above.

## Start

Type `/strategy-run`, or give Claude your brand brief once per Project: the help article "Get the
most out of Creativity in Claude and ChatGPT" opens it in Claude; fill in the brackets
(https://www.creativity.run/help/ai-assistants/get-the-most-out-of-claude-and-chatgpt).

To work on another brand, name it in the chat: the connection reads every workspace you own or
administer.

Help: https://www.creativity.run/help

Made by getcreativity LLC for Creativity (https://www.creativity.run).
