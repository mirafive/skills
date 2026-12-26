# MIRA FIVE skills

[MIRA FIVE](https://mirafive.io) shows which marketing makes money. This repository connects your AI assistant to it: one install adds the MIRA FIVE MCP server (`https://app.mirafive.io/mcp`), so the assistant can read your reports and, where you allow it, change your setup.

It also adds the skills below. A skill is a folder of instructions for one job, which the assistant loads only when your request calls for it: what to check first, which tool answers which question, and when to ask you.

## Skills

| Skill | What it does |
| --- | --- |
| `mirafive-analyze` | Answers a shop's marketing and revenue questions with MIRA FIVE reports. |
| `mirafive-campaign-links` | Builds and audits campaign URLs for MIRA FIVE and investigates why traffic lands in the wrong channel or cannot be matched to ad spend. |
| `mirafive-configure` | Reviews and configures a MIRA FIVE project through MCP, for a shop, a service, a subscription, an app or a site without revenue. |
| `mirafive-debug-tracking` | Diagnoses missing, delayed, rejected or duplicated tracking in MIRA FIVE. |
| `mirafive-experiments` | Runs A/B tests with MIRA FIVE from the idea to the clean-up, checking first whether the site has enough visitors, writing the variants into the site's code, starting the test after a person's yes and explaining the verdict. |
| `mirafive-funnels` | Builds and reads a shop's MIRA FIVE funnels, the sequence from product view through cart and checkout to the order. |
| `mirafive-install` | Installs MIRA FIVE on a website, shop or app, from nothing to the first verified event and a saved setup. |
| `mirafive-reviews` | Writes a shop's weekly marketing review, a client report for a shop, an explanation of a revenue change or a recommendation about an ad budget from MIRA FIVE. |
| `mirafive-segments` | Previews, saves and applies a shop's MIRA FIVE segments using event, visit, revenue, acquisition, trait and funnel conditions. |
| `mirafive-sessions` | Investigates what happened in visits to a shop's MIRA FIVE project, where shoppers struggled and what visits that ended in an order had in common. |
| `mirafive-track` | Adds tracking calls to a shop's code that already has the MIRA FIVE SDK. |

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
