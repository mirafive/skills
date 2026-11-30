# MIRA FIVE skills

[MIRA FIVE](https://mirafive.io) shows which marketing makes money. This repository connects your AI assistant to it: one install adds the MIRA FIVE MCP server (`https://app.mirafive.io/mcp`), so the assistant can read your reports and, where you allow it, change your setup.

It also adds the skills below. A skill is a folder of instructions for one job, which the assistant loads only when your request calls for it: what to check first, which tool answers which question, and when to ask you.

## Skills

| Skill | What it does |
| --- | --- |
| `mirafive-analyze` | Answers questions about a business's marketing numbers from MIRA FIVE through its MCP tools. |
| `mirafive-campaign-links` | Makes campaign links whose visits MIRA FIVE can join to ad spend and put in the right channel. |
| `mirafive-configure` | Sets up what a MIRA FIVE project counts. |
| `mirafive-debug-tracking` | Finds out why MIRA FIVE tracking is wrong and names the fix. |
| `mirafive-funnels` | Builds and reads funnels in MIRA FIVE. |
| `mirafive-install` | Installs MIRA FIVE in a codebase, from nothing to the first verified event. |
| `mirafive-reviews` | Writes the recurring marketing reports from MIRA FIVE through its MCP tools, each with fixed steps and a fixed shape. |
| `mirafive-segments` | Builds groups of people in MIRA FIVE from rules and uses them as a filter. |
| `mirafive-sessions` | Finds where visitors struggle on a website or in a checkout and what that costs, from MIRA FIVE through its MCP tools. |
| `mirafive-track` | Adds tracking calls to code that already has the MIRA FIVE SDK. |

## Install

### Claude Code

1. Run `/plugin marketplace add mirafive/skills`.
2. Run `/plugin install mirafive@mirafive`.
3. Run `/mcp`, choose `plugin:mirafive:mira-five` and sign in to MIRA FIVE.

### Cursor

1. Open **Customize** and choose **From GitHub Repository**.
2. Enter `https://github.com/mirafive/skills` and install `mirafive`.
3. Sign in to MIRA FIVE when Cursor asks.

### Codex

1. Run `codex plugin marketplace add mirafive/skills`.
2. Run `/plugins` in Codex and install MIRA FIVE.
3. Start a new session and sign in to MIRA FIVE when Codex asks.

### Claude (claude.ai and the desktop app)

1. [Add MIRA FIVE as a connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MIRA%20FIVE&connectorUrl=https%3A%2F%2Fapp.mirafive.io%2Fmcp) and sign in.
2. Download the ZIP of each skill you want from [`zip/`](zip).
3. Open **Customize**, then **Skills**, and upload each ZIP.

### Other assistants

1. Run `npx skills add mirafive/skills` and pick the skills and your assistant.
2. Add the MCP server `https://app.mirafive.io/mcp` in your assistant's settings and sign in to MIRA FIVE.

## Access

When you sign in, you choose the projects the assistant may see. It can make changes only if your organization allows that and you tick it. You can revoke access at any time in MIRA FIVE under Settings → AI assistants.

## License

MIT
