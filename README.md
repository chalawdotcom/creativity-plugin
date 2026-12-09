<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.creativity.run/brand/plugin/logo-dark.png">
    <img alt="Creativity" src="https://www.creativity.run/brand/plugin/logo-light.png" width="200">
  </picture>

  <h1>Creativity strategist for Claude</h1>

  <p><strong>Your creative strategist, inside Claude. It reads your Meta ads through Creativity, names what wins and why, and writes the next tests.</strong></p>

  <p>
    <a href="CHANGELOG.md"><img alt="Version" src="https://img.shields.io/github/v/tag/chalawdotcom/creativity-plugin?label=version&style=flat-square&color=111111"></a>
    <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-111111?style=flat-square"></a>
    <img alt="Claude plugin" src="https://img.shields.io/badge/Claude-plugin-D97757?style=flat-square">
    <img alt="MCP connector" src="https://img.shields.io/badge/MCP-connector-6E56CF?style=flat-square">
  </p>

  <p>
    <a href="#install">Install</a> ·
    <a href="#what-you-can-ask">What you can ask</a> ·
    <a href="#skills-and-commands">Skills and commands</a> ·
    <a href="#how-it-works">How it works</a> ·
    <a href="#your-data">Your data</a>
  </p>
</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://www.creativity.run/brand/plugin/banner-dark.png">
  <img alt="Claude answering /weekly-review with a Creativity report: angles ranked, the bottleneck, the next tests" src="https://www.creativity.run/brand/plugin/banner-light.png" width="100%">
</picture>

https://github.com/user-attachments/assets/ff370dcf-7180-4b5a-a291-a825e090090e

<sub>Song: V. Christie - Exoskeleton · Music provided by NoCopyrightSounds · Free Download/Stream: [ncs.io/exoskeleton](https://ncs.io/exoskeleton/wuhzgf2)</sub>

## Install

You need a paid Claude plan and a Creativity account with your Meta ad account connected
([creativity.run](https://www.creativity.run)). Install from this repository and the plugin keeps itself up to date.

**Claude Code**

```
/plugin marketplace add chalawdotcom/creativity-plugin
/plugin install creativity-strategist@creativity
```

Then turn on updates: `/plugin`, Marketplaces, creativity, Enable auto-update.

**Claude desktop, Cowork and claude.ai**

1. Open Customize, then Plugins.
2. Press Add, then Add marketplace, and enter `chalawdotcom/creativity-plugin`.
3. Install Creativity strategist, and turn on Sync automatically.

When Claude asks, connect Creativity, sign in and press Allow. If you already added Creativity as a connector, it
keeps working as it is.

> **Installed the file from Creativity before?** That copy does not update. Remove it in Customize → Plugins, then
> add the plugin as above.

## What you can ask

Start with `/strategy-run`, or just ask:

```
Analyse my creatives from the last 15 days: what is working, and why?
```

```
Which angles are winning, which are disproven, and what should we test next?
```

```
Break down our best ad this month and write three variations on its angle.
```

```
Research what customers say about our product on Reddit and in reviews, and turn it into briefs.
```

```
Write ten hooks for our strongest angle, grouped by tactic.
```

To work on another brand, name it in the chat: the connection reads every workspace you own or administer. To give
Claude your brand brief once per Project, use the help article
[Get the most out of Creativity in Claude](https://www.creativity.run/help/ai-assistants/get-the-most-out-of-claude-and-chatgpt).

## Skills and commands

**Commands** you type:

| Command | What it does |
|---|---|
| `/strategy-run` | The whole method, one step at a time, with an artifact for each: brand intake, creative analysis, customer and market research, the strategy engine, hooks, mechanics, formats and the test plan. |
| `/audit` | A full audit of a running account: what has been tested, each angle classified, and what limits profitable growth. |
| `/daily-check` | A 30-second scan of the account's numbers for anything that moved. No decisions. |
| `/weekly-review` | The strongest creatives; winning, disproven and untested angles; the current bottleneck; the next hypotheses. |
| `/monthly-review` | The month's best concept, angle, offer, persona, format and proof, the biggest drop, marginal CPA and the profitable spend ceiling. |
| `/research` | Market research for a new cycle: competitors' ads, customers' own words, expert sources, turned into briefs. |

**Skills** Claude uses on its own when a question calls for them:

| Skill | What it does |
|---|---|
| Creativity Connector | Maps the method to your Creativity data, reads the numbers correctly, and ends each analysis with three next steps. |
| Brand Intake | Interviews you about the brand, then researches the web, into one brand context document. |
| Creative Analysis | Maps what was tested, reverse-engineers the winners, finds the bottleneck and writes hypothesis briefs. |
| Review Audit | Mines customer reviews for the words, objections and outcomes that make ad copy. |
| Creative Research | Customers, competitors and experts, read against your own ads, to start a creative cycle. |
| Creative Strategy Engine | Maps pains and personas to messaging angles by awareness stage. |
| Hook Writing | Writes hooks and opening lines for ads, Reels and organic posts. |
| Hook Tactics | A library of 33 hook and headline tactics, and when to use each. |
| Creative Mechanics | Structural ad mechanics that turn an angle into a concept. |
| Visual Formats | 45+ visual ad formats for Meta, with funnel stage and medium. |

## How it works

```mermaid
flowchart LR
    You(["You"]) -->|"/weekly-review"| Claude["Claude"]
    Claude --> Skills["Creativity strategist<br/>10 skills · 6 commands"]
    Claude -->|"reads"| Connector["Creativity connector"]
    Connector --> Data[("Your Creativity workspace<br/>Meta ads · creatives · AI tags<br/>comments · reports")]
    Claude -->|"answers with"| Out["Report artifacts<br/>and the next tests"]
```

The skills hold the method. The connector brings your numbers, creatives and AI tags from Creativity, so the
analysis starts from your account's real figures, and a missing figure stays missing instead of guessed.
Competitor research also uses Claude's own web search.

## Your data

- **Read-only on Meta.** Creativity's access to Meta is read-only: nothing in your ad account ever changes.
- **What it writes:** only your saved reports in Creativity, and the feedback you choose to send.
- **No credentials in the plugin.** You sign in to Creativity in your browser; Claude keeps the connection.
- **Creativity's own promotion.** Where the plugin promotes Creativity:
  - Four skills each carry a short note about Creativity with a link to [creativity.run](https://www.creativity.run):
    Creative Strategy Engine, Hook Tactics and Visual Formats on its AI tagging (Visual Formats also on Inspo, its
    library of ads to browse and save), Hook Writing on its hook tags and reports. Claude may pass a note on in an
    answer.
  - When a workspace's plan or trial doesn't include AI assistant access, the connector's answer says which plan
    does, its monthly price, and links Creativity's pricing page.
  - Answers and artifacts link to what they name in Creativity (your creatives, reports, tracked brands and ads, and other console pages),
    and to Creativity's help center and blog.
  - There are no affiliate links.
- Privacy policy: [creativity.run/legal/privacy](https://www.creativity.run/legal/privacy).

## Questions

**Does it update itself?** Yes, when installed from this repository with auto-update or Sync automatically on, or
from Claude's plugin directory. See [CHANGELOG.md](CHANGELOG.md).

**Can I contribute here?** This repository is published by Creativity's release pipeline, so changes made here are
replaced on the next release. Ideas and bugs: support@creativity.run, or the
[help center](https://www.creativity.run/help). Security reports: [SECURITY.md](SECURITY.md).

**Where do the skills come from?** Nine of the ten are the Creativity edition of an MIT-licensed creative strategy
method; see [LICENSE](LICENSE).

---

<div align="center">
  Made by getcreativity LLC for <a href="https://www.creativity.run">Creativity</a>.
</div>
