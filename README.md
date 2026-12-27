# SEEN

Run customer conversations, contacts, campaigns, forms and automated flows in your SEEN workspace, just by asking your AI assistant.

## What you need

- A SEEN account that belongs to a workspace.
- A plan that includes MCP connections, or a Pay As You Go wallet with balance.
- A role that is allowed to create MCP connections. Workspace owners have it.
- At least one connected channel, if you want to read or send messages.

## Set up

1. Install the plugin.
2. Sign in to SEEN when your assistant asks. There is no key to copy.
3. Choose the workspace and the permissions to grant, then select **Allow & Connect**.

The server address is `https://mcp.seen.ninja/api/mcp/v1/seen` (Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration).

## Try it

- "Show me the customers waiting for a reply, longest wait first."
- "How did our last campaign perform?"
- "Create a booking form that asks for name, city and preferred date."

## What it can do

The server offers 44 tools: 24 only read, and 20 make changes. You see only the tools your permissions allow.

| Area | Read | Change |
| --- | --- | --- |
| Conversations | List, open, internal notes | Reply, assign, close, add a note |
| Contacts | List, open, tags | Create or update, add or remove tags |
| Campaigns and templates | List, results | Create a template or campaign, launch, pause, cancel |
| Forms | List, open, submissions | Create, update, publish |
| Flows | List, open, runs | Create, update, publish, pause, start for a customer |

Messages and launched campaigns reach real customers and cannot be recalled. Keep your assistant's confirmation on for these tools.

## Privacy and support

- [Setup guide](https://seen.ninja/en/docs/mcp-ai-integration)
- [Privacy policy](https://seen.ninja/en/privacy)
- [Terms of service](https://seen.ninja/en/terms)
- Support: support@seen.ninja

This repository holds the plugin's configuration only. The SEEN service itself is not open source.
