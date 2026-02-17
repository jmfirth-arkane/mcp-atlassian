# MCP Atlassian (Arkane Digital Fork)

Model Context Protocol (MCP) server for Atlassian Confluence and Jira. This is [Arkane Digital's fork](https://github.com/arkanedigital/mcp-atlassian) of [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian), extended with HTTP transport, OAuth auto-discovery, and per-user authentication for multi-tenant deployments.

## Fork Additions

- **HTTP/Streamable HTTP transport** - the upstream only supports stdio; this fork adds `sse` and `streamable-http` transports for running as a network service
- **OAuth auto-discovery endpoints** - serves `.well-known/oauth-authorization-server` (RFC 8414) and `.well-known/oauth-protected-resource` (RFC 9728) so clients can auto-configure OAuth flows
- **Per-user OAuth token pass-through** - each request carries its own bearer token; no shared Atlassian credentials on the server
- **Header-based authentication** - supports `X-Atlassian-Cloud-Id` and `Authorization` headers for multi-tenant deployments
- **Graceful OAuth token validation** - skips `/rest/api/user/current` validation for OAuth tokens that lack the `read:me` scope

## How to Run

### Local Development (HTTP + OAuth)

```bash
cd mcp-atlassian
uv sync
source .venv/bin/activate

ATLASSIAN_OAUTH_ENABLE=true \
  mcp-atlassian --transport streamable-http --port 11000
```

The server starts on `http://localhost:11000/mcp`.

### Environment Variables

| Variable | Description |
|----------|-------------|
| `ATLASSIAN_OAUTH_ENABLE=true` | Required to enable OAuth discovery endpoints |
| `CONFLUENCE_URL` | Confluence base URL (only needed for fallback/global auth) |
| `CONFLUENCE_USERNAME` | Confluence username (only needed for fallback/global auth) |
| `CONFLUENCE_API_TOKEN` | Confluence API token (only needed for fallback/global auth) |
| `JIRA_URL` | Jira base URL (only needed for fallback/global auth) |
| `JIRA_USERNAME` | Jira username (only needed for fallback/global auth) |
| `JIRA_API_TOKEN` | Jira API token (only needed for fallback/global auth) |

When using per-user OAuth, the server does **not** need Atlassian credentials configured. Each MCP request carries its own bearer token via the `Authorization` header.

For fallback or global authentication (e.g., a shared service account), the original upstream environment variables still work.

### Transport Options

| Transport | Flag | Use Case |
|-----------|------|----------|
| `stdio` | `--transport stdio` | Default. For IDE integrations (Claude Desktop, Cursor) |
| `sse` | `--transport sse --port 11000` | Server-Sent Events transport |
| `streamable-http` | `--transport streamable-http --port 11000` | Raikoo and other HTTP clients |

## Atlassian OAuth Setup

Create an OAuth 2.0 (3LO) integration at [developer.atlassian.com](https://developer.atlassian.com/console/myapps/):

1. **Create a new app** and select "OAuth 2.0 integration"
2. Under **Authorization**, add **OAuth 2.0 (3LO)**
3. **Set the callback URL** to your Raikoo instance's OAuth callback:
   - Local: `http://localhost:3000/organization/{organizationId}/oauth/callback`
   - Production: `https://your-domain.com/organization/{organizationId}/oauth/callback`
4. Under **Permissions**, add the scopes you need:

   **Confluence scopes:**
   - `read:confluence-content.all`
   - `write:confluence-content`
   - `read:confluence-space.summary`
   - `search:confluence`

   **Jira scopes:**
   - `read:jira-work`
   - `write:jira-work`
   - `read:jira-user`

5. **Copy the Client ID and Client Secret**

### Important Notes

- **`offline_access`** is needed for refresh tokens. This scope is added to the authorization request URL, not configured in the app permissions panel.
- **Do NOT add `openid`** - Atlassian does not support OpenID Connect.
- The `audience=api.atlassian.com` parameter is automatically added by Raikoo when the authorization endpoint is `auth.atlassian.com`.
- Atlassian requires a **Cloud ID** to route API calls to the correct site. This is passed via the `X-Atlassian-Cloud-Id` header.

### Finding Your Cloud ID

```bash
curl https://your-site.atlassian.net/_edge/tenant_info
# Returns: {"cloudId":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",...}
```

## Raikoo Setup

1. In Raikoo, navigate to the **MCP Tool Wizard** (Project > Tools > Add Tool > MCP)
2. Enter the server URL: `http://localhost:11000/mcp` (or your deployed URL)
3. Select transport type: **HTTP**
4. Add custom header: `X-Atlassian-Cloud-Id: {your-cloud-id}`
5. The wizard auto-discovers OAuth endpoints from the server
6. Enter your Atlassian OAuth **Client ID** and **Client Secret**
7. Scopes auto-populate from the server's discovery endpoint
8. Click **Save & Authorize** to start the OAuth flow
9. After authorization, proceed to tool discovery to select which Confluence/Jira tools to enable

## Compatibility

| Product | Deployment | Support |
|---------|------------|---------|
| Confluence | Cloud | Fully supported |
| Confluence | Server/Data Center | Supported (v6.0+) |
| Jira | Cloud | Fully supported |
| Jira | Server/Data Center | Supported (v8.14+) |

## Key Tools

| Jira | Confluence |
|------|------------|
| `jira_search` - Search with JQL | `confluence_search` - Search with CQL |
| `jira_get_issue` - Get issue details | `confluence_get_page` - Get page content |
| `jira_create_issue` - Create issues | `confluence_create_page` - Create pages |
| `jira_update_issue` - Update issues | `confluence_update_page` - Update pages |
| `jira_transition_issue` - Change status | `confluence_add_comment` - Add comments |

See the upstream [Tools Reference](https://personal-1d37018d.mintlify.app/docs/tools-reference) for the complete list.

## Security

Never share API tokens or client secrets. Keep `.env` files out of version control. See [SECURITY.md](SECURITY.md).

## Upstream

This fork is based on [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian). Upstream documentation is available at [personal-1d37018d.mintlify.app](https://personal-1d37018d.mintlify.app).

## License

MIT - See [LICENSE](LICENSE). Not an official Atlassian product.
