# Connecting MIRA FIVE to the assistant, and the way by hand

MIRA FIVE's tools come from its MCP server. Connecting it is the person's step: it ends with them
signing in to MIRA FIVE and allowing access. Offer both ways below and let them choose; the way by
hand needs no connection at all.

## Connect the MCP server

The server's address is `https://app.mirafive.io/mcp` (Streamable HTTP, sign-in through OAuth).

| Client | How |
| --- | --- |
| Claude Code | `claude mcp add --transport http mira-five https://app.mirafive.io/mcp`, then `/mcp` in the session to sign in |
| Cursor | Settings, MCP, add a server with the address; or in `mcp.json`: `{ "mcpServers": { "mira-five": { "url": "https://app.mirafive.io/mcp" } } }`, then Connect next to `mira-five` |
| Claude (web and desktop) | Settings, Connectors, add a custom connector with the address; or open `https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MIRA%20FIVE&connectorUrl=https%3A%2F%2Fapp.mirafive.io%2Fmcp` |
| ChatGPT | Settings, add a custom connector (in newer versions: an app) with the address and OAuth as the authentication |
| Another client | Add a remote MCP server with the address; it signs in through OAuth |

The dashboard has the same steps with one-press links on the project's AI assistants page.

On the screen that asks what to allow, the person picks the organizations and, in each, every
project (new ones too) or the ones they choose, and ticks "Changes settings" if you should create
the source. Most clients list the new tools only
after a reconnect or in a new session: check with `list_projects` before you go on.

## When a tool is missing or refuses

Pass the tool's own sentence on to the person; it says what to change. The usual cases:

- **`create_source` is not in your list.** The connection reads only. Changing needs the
  organization to allow it (Settings, AI assistants, Organization rules, "Allow changes by AI
  assistants", set by an owner or admin; on the Free plan assistants read only), the person to
  tick "Changes settings" when connecting, and the "Set up projects" tools to be on for the
  connection (Settings, AI assistants).
- **It refuses because of the person's role.** Sources are created by owners and admins.
- **`list_projects` is empty.** The connection covers no project yet: the person adds one to it in
  Settings, AI assistants, or creates the project in the dashboard first.

None of these blocks the install. Go on by hand and come back to the tools for the check.

## By hand

1. The person opens the project in the dashboard, Sources, "Add website", and enters the site's
   production address.
2. The dashboard shows the script tag and the npm setup with the public key in them. The person
   pastes the public key (`mira_pk_…`) into the conversation, and the host if the setup shows one.
   The key is public: this is fine.
3. Go on with step 4 of the skill. For the check, the person watches Sources, where the source
   shows its first event, while you watch the browser's network panel.

A backend's secret key takes the same way in every case: Sources, "Add server", shown once, into
the server's environment by the person's hand, never into the conversation.
