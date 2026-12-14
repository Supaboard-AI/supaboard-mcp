# Supaboard MCP Server

[![Supaboard MCP connector](https://glama.ai/mcp/connectors/ai.supaboard/supaboard/badges/score.svg)](https://glama.ai/mcp/connectors/ai.supaboard/supaboard)

Ask questions of your connected databases, and build dashboards, queries and automations in [Supaboard](https://supaboard.ai) from your AI assistant. Works with Claude, Cursor, VS Code, Cline and any MCP client.

The Supaboard MCP server puts your Supaboard workspace into the conversation. You can:

- ask your data questions in plain language and get answers from your connected databases;
- read and summarise dashboards and single widgets, re-queried live;
- write and edit saved queries, build whole dashboards and datasites;
- build, test and publish automations;
- teach a Supaboard agent new knowledge, memories, rules and skills.

It is a hosted (remote) server, so there is nothing to install or run.

| | |
|---|---|
| **Server URL** | `https://prod-api.supaboard.tech/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 with dynamic client registration |

## Sign in

You need a Supaboard account. Your client handles the OAuth flow; you only sign in once.

1. Add the server URL to your client (snippets below).
2. The client calls the server, gets a `401`, and reads the protected-resource metadata at `https://prod-api.supaboard.tech/.well-known/oauth-protected-resource`.
3. It registers itself at `https://prod-api.supaboard.tech/oauth/register` (dynamic client registration), so no client ID or secret is needed.
4. A browser window opens. Sign in to Supaboard, pick the workspace and agent to use, and approve access.
5. The client stores the token and refreshes it as needed.

Scopes:

| Scope | Grants |
|---|---|
| `supaboard:ask_ai` | Read tools: asking questions, reading dashboards, queries, automations, datasites and agents. Required. |
| `supaboard:write` | Tools that create or change things: dashboards, queries, datasites, automations and agent knowledge. Optional. |

A connection without `supaboard:write` only sees the read tools. You can switch workspace or agent at any time with `supaboard_set_context`; you don't need to reconnect.

## Setup

### Claude (claude.ai, Desktop, mobile)

**Settings → Connectors → Add custom connector**, name it `Supaboard`, and paste:

```
https://prod-api.supaboard.tech/mcp
```

Then click **Connect** and sign in.

### Claude Code

```bash
claude mcp add --transport http supaboard https://prod-api.supaboard.tech/mcp
```

Run `/mcp` in Claude Code and choose **Authenticate** to sign in.

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "supaboard": {
      "url": "https://prod-api.supaboard.tech/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "supaboard": {
      "type": "http",
      "url": "https://prod-api.supaboard.tech/mcp"
    }
  }
}
```

### Cline

**MCP Servers → Configure → Configure MCP Servers**, then add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "supaboard": {
      "type": "streamableHttp",
      "url": "https://prod-api.supaboard.tech/mcp"
    }
  }
}
```

## Tools

### Read (`supaboard:ask_ai`)

| Tool | What it does |
|---|---|
| `supaboard_list_namespaces` | List the namespaces (workspaces) you can access. |
| `supaboard_list_agents` | List the agents in a namespace. |
| `supaboard_get_context` | Show which workspace and agent questions currently run against. |
| `supaboard_set_context` | Switch the workspace and/or agent for later questions. |
| `supaboard_ask_ai` | Answer a question with Supaboard AI over your workspace data (and the web when needed). |
| `supaboard_list_dashboards` | List the dashboards in a workspace, grouped. |
| `supaboard_get_dashboard` | Read a dashboard's widgets and what they currently show, re-queried live. |
| `supaboard_summarize_dashboard` | Summarise a dashboard, or answer one question about it, from live data. |
| `supaboard_summarize_widget` | Summarise one chart, table or KPI from its freshly run query. |
| `supaboard_list_queries` | List or read saved queries, plus the resources and tables you can query. |
| `supaboard_list_automations` | List automations with their status, schedule and last run. |
| `supaboard_get_automation` | Read one automation: its nodes and how they are wired. |
| `supaboard_list_automation_node_types` | List every trigger and action an automation can use, with its fields. |
| `supaboard_view_datasite` | List datasites or open one: build progress, files and a preview link. |
| `supaboard_get_agent` | Read an agent's profile and what it has been taught. |

### Write (`supaboard:write`)

| Tool | What it does |
|---|---|
| `supaboard_generate_dashboard` | Build a full dashboard from one description, queried against real data. |
| `supaboard_write_query` | Write, run and save a new query (SQL, MongoDB or Python) from a description. |
| `supaboard_edit_query` | Change a saved query and re-run it. |
| `supaboard_create_datasite` | Build a datasite (pages, styling, live queries) from one description. |
| `supaboard_update_datasite` | Change a datasite, publish it, or both. |
| `supaboard_create_automation` | Build a draft automation (trigger plus actions) in one call. |
| `supaboard_update_automation` | Rename, reconfigure, rewire or extend an automation. |
| `supaboard_delete_automation` | Permanently delete an automation and its run history. |
| `supaboard_publish_automation` | Publish an automation so it runs on schedule, or unpublish it. |
| `supaboard_test_automation_node` | Run one automation node and show its output. |
| `supaboard_test_automation` | Run the whole automation once now, with real side effects. |
| `supaboard_teach_agent` | Add, change or remove an agent's knowledge, memories, rules or skills. |

Tools that delete, publish or send ask for confirmation before they act. In ChatGPT, automations can be listed and read but not built or changed.

## Example prompts

- "What was our revenue by region last quarter, and which region grew fastest?"
- "Summarise the Sales Pipeline dashboard and call out anything unusual this week."
- "Build a dashboard of weekly signups, activation rate and churn for the last 6 months."
- "Write a saved query for the top 20 customers by lifetime value and show it as a table."
- "Create an automation that emails me a summary of yesterday's orders every morning at 8am."
- "Teach the agent that revenue always excludes refunds."

## Support

Questions or problems: open an issue in this repository, or see [supaboard.ai](https://supaboard.ai). To report a security vulnerability, don't open a public issue: follow [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
