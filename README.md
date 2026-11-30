# Kochava for Advertisers — MCP Server

[![MCP Badge](https://lobehub.com/badge/mcp/kochava-kochava-k4a-mcp-server)](https://lobehub.com/mcp/kochava-kochava-k4a-mcp-server)

Kochava for Advertisers is the Omnichannel measurement and attribution platform provided by Kochava, incorporating last-click attribution, incrementality, and MMM tools for brands and their agencies.

This MCP server lets any AI tool query live Kochava attribution data, manage campaigns, and create reports — with **no existing account required**. Connect, create a free account in-session, and start querying immediately.

## No Account? No Problem.

You don't need a Kochava account to get started. The server includes two **public tools** that work without any authentication:

1. **`kochava_free_app_analytics_get_tos`** — Review the Free App Analytics Terms of Service
2. **`kochava_free_app_analytics_create_acc_and_get_auth_key`** — Create a free account and receive your API key instantly, right in the conversation

Once you have your API key, send it in the `authentication-key` header (or `x-api-key` — see [Authentication](#authentication)) and the full suite of 50 tools becomes available.

## Connect

**Endpoint**: `https://analytics.mcp.kochava.com/mcp`
**Transport**: Streamable HTTP
**Authentication**: OAuth (recommended — sign in with your Kochava account via Claude's native connector support) or your API key in an `authentication-key` header (`x-api-key` is accepted as an alias — see [Authentication](#authentication))

### Claude Desktop

**Recommended: connect with OAuth — no config file needed.**

If you have a Kochava account, Claude Desktop can connect directly through Anthropic's Connector Directory:

1. Open **Settings → Connectors** in Claude Desktop.
2. Click **Browse connectors** (or **+ Add**) and search for **"Kochava for Advertisers"**.
3. Click **Connect** and sign in with your Kochava account (or SSO) when prompted.

Once connected, the full suite of 50 tools is available immediately — no API key to copy or config file to edit. Connectors you add in Desktop also show up on claude.ai and mobile, since they sync across every Claude surface tied to your account.

**Alternative: API key, Free App Analytics signup, or manual config.**

If you already have an API key, you can add it in-app as a custom connector — see [Claude custom connector (API key)](#claude-custom-connector-api-key). If you don't have a Kochava account yet, or prefer to configure the server by hand, edit the config file directly — there's no in-app "Edit Config" shortcut for this path:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- Linux (beta): `~/.config/claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "kochava": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://analytics.mcp.kochava.com/mcp",
        "--header", "authentication-key:YOUR_API_KEY"
      ]
    }
  }
}
```

Requires Node.js (for `npx`). Leave `authentication-key` empty or omit the `--header` argument entirely to start with FAA signup tools only. Fully quit and reopen Claude Desktop after saving for the change to take effect — the connector then shows up under **Customize → Connectors**, where you can review its tool permissions.

### Claude custom connector (API key)

To connect with an API key through Claude's **Add custom connector** flow (claude.ai or Claude Desktop), set:

- **URL**: `https://analytics.mcp.kochava.com/mcp`
- **Custom header name**: `x-api-key` — not `authentication-key`, which Claude rejects ("Custom header names need Anthropic approval")
- **Custom header value**: your Kochava API key

`x-api-key` is an alias for `authentication-key`, so no approval request is needed — see [Authentication](#authentication).

> **Organizations:** if an admin sets the header value on a connector shared across your organization, every member who uses it acts as that one Kochava account — including the write and delete tools. For per-user access, use the OAuth connector instead.

### Claude Code

```bash
claude mcp add --transport http kochava https://analytics.mcp.kochava.com/mcp --header "authentication-key: YOUR_API_KEY"
```

Omit the `--header` argument entirely to start with FAA signup tools only. Run `claude mcp get kochava` afterward to confirm — it should report `Status: ✔ Connected`.

This adds the server to the **current project only** (`claude mcp add` defaults to `-s local` scope). To use it from any directory, add `-s user` to the command instead.

### Cursor

**Customize** (left sidebar) → **MCPs** tab → **New MCP Server** → **Add a Custom MCP Server**, which opens `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) for editing:

```json
{
  "mcpServers": {
    "kochava": {
      "url": "https://analytics.mcp.kochava.com/mcp",
      "headers": {
        "authentication-key": "YOUR_API_KEY"
      }
    }
  }
}
```

Leave `authentication-key` empty or omit the `headers` block entirely to start with FAA signup tools only. No `type` field is needed — Cursor connects over Streamable HTTP without one, confirmed hands-on (shows up as **Connected** with all 50 tools enabled).

### VS Code / GitHub Copilot

**Per-project (recommended to start):** add to `.vscode/mcp.json` in your project root:

```json
{
  "servers": {
    "kochava": {
      "type": "http",
      "url": "https://analytics.mcp.kochava.com/mcp",
      "headers": {
        "authentication-key": "YOUR_API_KEY"
      }
    }
  }
}
```

A **Start** button appears above the `kochava` entry directly in the editor — click it to connect, then ask Copilot Chat (in **Agent** mode) something like "list my kochava campaigns" to confirm it's working.

**Available in every project (user-level):** add the same server to `~/.copilot/mcp-config.json` instead, using the `mcpServers` key:

```json
{
  "mcpServers": {
    "kochava": {
      "type": "http",
      "url": "https://analytics.mcp.kochava.com/mcp",
      "headers": {
        "authentication-key": "YOUR_API_KEY"
      }
    }
  }
}
```

This shows up under **User** when you run **Chat: Open Customizations → MCP Servers** from the Command Palette, separately from any per-project **Workspace** servers.

> **Note:** `.vscode/mcp.json`'s `servers` format is VS Code's older, editor-managed MCP support and still works today, but VS Code has marked it for removal in February 2027 in favor of the native `mcpServers` format shown above. Either works now; new setups can use either, but the `~/.copilot/mcp-config.json` form is the one VS Code is standardizing on.

## Tools

50 tools total: 31 read-only, 19 write or delete (create/update/delete operations, plus two backfill tools that re-ingest cost data over a date range).

If your account also has Kochava MMM access, MMM tools (networks, cost curves, and MMM metrics queries) are added to the tool list automatically, in addition to the 50 above — no separate connection needed.

### Free App Analytics (no auth required)

| Tool | Description |
|------|-------------|
| `kochava_free_app_analytics_get_tos` | Get the FAA Terms of Service link |
| `kochava_free_app_analytics_create_acc_and_get_auth_key` | Create a free account and get an API key in-session |

### Analytics & Reporting

| Tool | Description |
|------|-------------|
| `get_all_apps` | List all apps in your account |
| `get_app_dimensions` | Get dimensions available for an app |
| `run_search_query` | Run an analytics search query |
| `get_event_detail` | Get event-level detail data |
| `get_explorer_data` | Query the analytics explorer |
| `get_funnel_data` | Get funnel analysis data |
| `get_LTV_details` | Get lifetime value details |
| `get_retention_overlay` | Get retention overlay data |
| `get_currencies` | List supported currencies |

### Report Querying

| Tool | Description |
|------|-------------|
| `search_tables` | Search available report tables |
| `get_saved_queries` | List saved report queries |
| `execute_report_query` | Execute a report query |
| `get_query_results` | Get results from an executed query |

### App Management

| Tool | Description |
|------|-------------|
| `kochava_create_app` | Create a new app in your advertiser account |
| `kochava_get_app_settings` | Get an app's SDK key and session tracking settings |
| `kochava_update_app` | Update an existing app's settings |
| `kochava_get_app_group_memberships` | List the App Groups an app belongs to |
| `kochava_update_app_groups` | Change which App Groups an app belongs to |

### Campaign Management

| Tool | Description |
|------|-------------|
| `kochava_list_campaigns` | List all campaigns |
| `kochava_get_campaign` | Get campaign details |
| `kochava_create_campaign` | Create a new campaign |
| `kochava_update_campaign` | Update an existing campaign |

### Event Management

| Tool | Description |
|------|-------------|
| `kochava_create_event` | Create a new event |
| `kochava_update_event` | Update an event, or remap it |

### Tracker Management

| Tool | Description |
|------|-------------|
| `kochava_list_trackers` | List all trackers |
| `kochava_create_tracker` | Create a new tracker |
| `kochava_update_tracker` | Update an existing tracker |
| `kochava_delete_tracker` | Delete a tracker |
| `kochava_get_tracker_metrics` | Get tracker performance metrics |
| `kochava_get_all_media_partners` | List available media partners |
| `kochava_get_agency_networks` | List agency networks |
| `kochava_list_events_for_tracker_creation` | List events available for tracker setup |

### Segment Management

| Tool | Description |
|------|-------------|
| `kochava_list_segments` | List all segments |
| `kochava_create_segment` | Create a new segment |
| `kochava_update_segment` | Update an existing segment |

### Postback Configuration

| Tool | Description |
|------|-------------|
| `kochava_list_postback_templates` | List available postback templates for an app |
| `kochava_configure_postback` | Create or update a postback trigger for a network |
| `kochava_get_partner_configuration` | Get which events are shared with a partner network |

### Attribution Windows

| Tool | Description |
|------|-------------|
| `kochava_get_attribution_windows` | Get attribution reconciliation window settings |
| `kochava_set_attribution_windows` | Set attribution reconciliation window settings |

### SmartLinks

| Tool | Description |
|------|-------------|
| `kochava_list_app_groups` | List App Groups, or find the ones containing an app |
| `kochava_list_smartlink_networks` | List networks eligible for SmartLink use |
| `kochava_create_smartlink` | Create a SmartLink |

### Fraud

| Tool | Description |
|------|-------------|
| `kochava_get_fraud_config` | Get an account's fraud blacklist/whitelist entries |

### Cost Data

| Tool | Description |
|------|-------------|
| `kochava_list_cost_configurations` | List an account's configured cost data connectors |
| `kochava_trigger_cost_backfill` | Trigger a cost data backfill over a date range |
| `kochava_get_cost_backfill_status` | Get the latest cost data backfill status |
| `kochava_recover_cost_backfill` | Retry the unrecovered dates of a finished cost backfill |

## Authentication

**Without a key**: You can connect and use the two FAA signup tools to create a free account. Your API key is returned immediately in the conversation.

**With a key**: Send your Kochava API key in the `authentication-key` header. All 50 tools become available.

**`x-api-key` alias**: `x-api-key` is accepted as an identical alternative to `authentication-key`, for clients that restrict which header names you can set (such as Claude's custom connectors). Send only one credential: a non-empty `authentication-key` is used over `x-api-key`, and either API-key header overrides an OAuth token.

**OAuth**: The Kochava for Advertisers connector in Claude's Connector Directory signs you in with your Kochava account instead of an API key. Discovery metadata is published at `https://analytics.mcp.kochava.com/.well-known/oauth-protected-resource` (authorization server `https://iam.kochava.com/hydra/public`, required scope `k4a.mcp.access`). The authorization server doesn't support dynamic client registration, so other MCP clients should use an API key.

**Free App Analytics** gives you 30 days of data retention. Upgrade to Enterprise for unlimited retention — same API key, same MCP connection, zero migration.

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| 401 Unauthorized | No API key sent, or the OAuth sign-in couldn't be resolved (expired token, or no active Kochava account for that login) | Add your API key as the `authentication-key` (or `x-api-key`) header, or reconnect the OAuth connector; if it persists, contact support |
| 403 Invalid authorization token | API key not recognized | Verify your key at [console.kochava.com](https://console.kochava.com) |
| 403 Insufficient scope for this tool | OAuth grant is missing the `k4a.mcp.access` scope | Disconnect and reconnect the connector, approving access when prompted |
| 403 This API key does not have access to Kochava MMP tools | Key belongs to an MMM-only account | Use a Kochava for Advertisers (MMP) API key, or contact support |
| 503 Service unavailable | Authentication or entitlement service temporarily down | Retry in a few seconds |
| `Global rate limit exceeded` / `Rate limit exceeded` | Server-wide request limit reached (shared across all clients) | Wait a moment and retry |
| "Custom header names need Anthropic approval" (Claude) | Claude doesn't allow `authentication-key` as a custom header name | Use `x-api-key` instead — see [Claude custom connector](#claude-custom-connector-api-key) |
| `account_exists` | Company name already registered | Use a different company name or log in at [console.kochava.com](https://console.kochava.com) |

## Support

- **Email**: support@freeappanalytics.com
- **Console**: [console.kochava.com](https://console.kochava.com)


<!-- smithery-verification=96309c88075d1d87e141dfb766db8b75e736ac13f39824dc7a00a03eb4dadc6b -->