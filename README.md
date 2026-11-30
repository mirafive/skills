# MIRA FIVE for AI assistants

[MIRA FIVE](https://mirafive.io) shows which marketing makes money. This repository connects your AI assistant to it: one install adds the MIRA FIVE MCP server (`https://app.mirafive.io/mcp`), so the assistant can read your reports and, where you allow it, change your setup.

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

## Access

When you sign in, you choose the projects the assistant may see. It can make changes only if your organization allows that and you tick it. You can revoke access at any time in MIRA FIVE under Settings → AI assistants.

## License

MIT
