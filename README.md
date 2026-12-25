# EZQR MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server for [EZQR](https://ez-qr.com), a QR code generator. It lets an AI assistant create QR codes, change where a printed dynamic code points, and read scan analytics, leads and digital business cards in your EZQR workspace.

There is nothing to install. The server is remote: you add one URL to your app and sign in.

```text
https://ez-qr.com/api/mcp
```

- Transport: Streamable HTTP, stateless
- Sign-in: OAuth 2.1 with PKCE, or a workspace key
- Plan: part of the EZQR Max plan ($20 a month, billed monthly)
- Full reference: [ez-qr.com/docs/api-reference/mcp](https://ez-qr.com/docs/api-reference/mcp)
- Setup guide: [ez-qr.com/docs/ai-assistants](https://ez-qr.com/docs/ai-assistants)

This repository holds the setup notes and config examples. The server itself is part of the EZQR product and is not open source.

## What you can ask for

- "Make a dynamic QR code for our spring menu and give me the scan link."
- "The flyer code points at the old booking page. Send it to the new one."
- "How many people scanned the trade show code in the last 30 days, and how many came back?"
- "Pause the code on the old packaging."
- "List the leads from this week's form."

A dynamic code keeps the same printed pattern when its destination changes, so the assistant edits the existing code instead of making a new one.

## Set up your app

### Claude

Open **Settings → Connectors → Add custom connector** and paste the URL.

### ChatGPT

Turn on developer mode in **Settings → Apps & Connectors**, then create a connector with the URL.

### Claude Code

```bash
claude mcp add --transport http ezqr https://ez-qr.com/api/mcp
```

Then run `/mcp` to sign in.

### Cursor

`.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "ezqr": {
      "url": "https://ez-qr.com/api/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "ezqr": {
      "type": "http",
      "url": "https://ez-qr.com/api/mcp"
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "ezqr": {
      "serverUrl": "https://ez-qr.com/api/mcp"
    }
  }
}
```

### Codex

`~/.codex/config.toml`, then run `codex mcp login ezqr`:

```toml
[mcp_servers.ezqr]
url = "https://ez-qr.com/api/mcp"
```

### Gemini CLI

`~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "ezqr": {
      "httpUrl": "https://ez-qr.com/api/mcp"
    }
  }
}
```

The first time an app connects, your browser opens an EZQR consent screen. It names the app, the workspace and account it will act in, and the permissions it asked for. Click **Allow Access** to connect. You can disconnect an app at any time in **Settings → AI Connections**.

## Tools

| Tool | Permission | What it does |
| --- | --- | --- |
| `get_workspace` | None | Shows the workspace, role, granted permissions and connection type |
| `list_qr_codes` | `qr:read` | Lists codes the connected person created, newest first |
| `get_qr_code` | `qr:read` | Gets one code, including its schedule, expiry and dashboard link |
| `create_qr_code` | `qr:write` | Creates a dynamic or static code from a link or other content |
| `update_qr_code` | `qr:write` | Renames a code, changes a dynamic code's destination, or pauses and resumes it |
| `get_qr_analytics` | `analytics:read` | Scans, unique scanners, returning share and bot scans for one code or the workspace |
| `list_leads` | `leads:read` | The newest 50 leads, filterable by search text, form, card or tag |
| `list_cards` | `cards:read` | Digital business cards with view, save and exchange counts |

`get_qr_analytics` takes a range from `today` to `all` (30 days by default) and an optional comparison period. Bot scans are reported separately and never counted as scans.

`update_qr_code` is marked destructive, because it changes where a printed code sends people. Well-behaved clients ask before running it.

## Permissions

Each tool needs a permission (an OAuth scope). An app only sees the tools its permissions allow.

| Scope | Allows |
| --- | --- |
| `qr:read` | See QR codes, destinations and their status |
| `qr:write` | Create QR codes and change where dynamic codes point |
| `analytics:read` | See scan analytics |
| `leads:read` | See leads and contacts |
| `cards:read` | See digital business cards |
| `offline_access` | Stay connected with a refresh token |

## Authorization details

| Detail | Value |
| --- | --- |
| Protected resource metadata | `https://ez-qr.com/.well-known/oauth-protected-resource/api/mcp` |
| Authorization server | `https://ez-qr.com` |
| Authorization server metadata | `https://ez-qr.com/.well-known/oauth-authorization-server` |
| Grant types | `authorization_code` with PKCE (`S256`), `refresh_token` |
| Client registration | Client ID Metadata Documents, or Dynamic Client Registration |
| Machine-readable summary | `https://ez-qr.com/.well-known/mcp.json` |

Access tokens last one hour. Apps that ask for `offline_access` also get a refresh token, valid for 30 days.

For apps that cannot sign in, a workspace owner or admin can generate one workspace MCP key in **Settings → AI Connections** and send it as `Authorization: Bearer <key>`. Keep that key out of shared documents and repositories, and rotate it if it leaks.

## Limits and errors

| Status | When |
| --- | --- |
| `401` | No token, or the token or key is invalid, expired or revoked |
| `403` | The workspace plan does not include API access |
| `429` | More than 120 requests a minute from one connection |

Plan limits still apply, so `create_qr_code` fails once the workspace reaches its dynamic code limit. Every change an assistant makes is recorded in the workspace audit log.

## Try it

```bash
npx @modelcontextprotocol/inspector
```

Enter `https://ez-qr.com/api/mcp` as the server URL and sign in when asked.

## About EZQR

EZQR makes QR codes for print. Static codes are free, need no account, carry no watermark and never expire. Dynamic codes can be repointed after printing: the free plan includes 3, and paid plans start at $5 a month on monthly billing. If a subscription lapses, every code keeps redirecting.

- Website: [ez-qr.com](https://ez-qr.com)
- Pricing: [ez-qr.com/pricing](https://ez-qr.com/pricing)
- REST API: [ez-qr.com/docs/api-reference](https://ez-qr.com/docs/api-reference)
- Support: support@ez-qr.com
